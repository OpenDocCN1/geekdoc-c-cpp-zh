# MonoTouch 和 .NET／C# iPhone 编程高级指南














## 关于作者

![](img/8b5a616556444d23bb432b7d662a9d57_8_0.png)

**WALLACE B. (WALLY) MCCLURE** 于 1990 年从乔治亚理工学院（Georgia Tech）获得电气工程理学学士学位。他继续在那里深造，于 1991 年获得同一领域的硕士学位。从那时起，他曾为 The 和 Lucent Technologies 等公司进行咨询和开发。产品和服务包括使用 ASP、ADO、XML 和 SQL Server 以及 Microsoft .NET Framework 中的众多应用程序。Wally 撰写过关于架构、ADO.NET 和 SQL Server、AJAX 以及使用 Mono/MonoTouch 进行 iPhone 编程的书籍。Wally 专注于构建拥有大量用户和大量数据的应用程序。他是 Microsoft MVP 和 ASPInsider，也是 Scalable Development, Inc. 的合伙人。您可以在 www.morewally.com 阅读 Wally 的博客。Wally 已婚并有两个孩子。不编写软件时，他打高尔夫球、锻炼身体并与家人共度时光。

![](img/8b5a616556444d23bb432b7d662a9d57_8_1.png)

**MARTIN BOWLING** 是 27 Creative 的创始人/总裁，该公司位于西弗吉尼亚州查尔斯顿，是一家互联网营销和移动开发咨询公司。Martin 因其互联网营销才华而受到认可，为许多财富 500 强公司和美国一些顶尖教育机构提供咨询。Martin 作为演讲者、研讨会领导者和顾问备受追捧，涉及的主题从社交媒体营销到应用程序开发不等。他目前专注于几个项目，将他众多的热情结合起来，与领先的社交媒体营销和 SEO 公司 Search & Social 合作，构建一个平台，为中小型企业提供可扩展的 SEO 和社交媒体营销。他的项目 Tweetaching.com 将移动开发、社交媒体和户外活动结合在一起，让地理缓存爱好者在外出时可以轻松地与朋友和家人分享他们的发现。Martin 继续寻找新的方法，将社交媒体与移动开发相结合，为用户提供丰富的体验，并为他合作的公司带来最大的投资回报率。他与妻子住在西弗吉尼亚州查尔斯顿。他的黑色拉布拉多犬 Brewski 在他编程时陪伴着他。Martin 喜欢美食和精酿啤酒。可以通过 www.martinbowling.com 联系他，他偶尔会在那里写博客。如需更近距离地了解 Martin，请在 Twitter 上关注他 http://twitter.com/MartinBowling。

![](img/8b5a616556444d23bb432b7d662a9d57_8_2.png)

**CRAIG DUNN** 自 2001 年起一直在澳大利亚和加拿大使用 .NET Framework 进行开发，项目涵盖从互联网银行到仓库自动化系统（包括构建多语言网站的一段时间）。他自 2009 年 8 月 MonoTouch 早期测试版起就参与其中，在 http://conceptdev.blogspot.com 上发布教程，并制作了 MIX10 iPhone 会议日程应用程序（与 Chris Hardy 合作），用于微软在拉斯维加斯举办的 2010 年 MIX 会议。Craig 也是排队购买 iPad 的第 15 个人。




![](img/8b5a616556444d23bb432b7d662a9d57_9_0.png)

CHRIS HARDY 是微软 ASPInsider，在英国曼彻斯特的一家名为 Great Fridays 的数字代理公司工作，为彼得·加布里埃尔和艾玛·沃森等客户开发 ASP.NET 解决方案。自 MonoTouch 处于测试版以来，克里斯·哈迪一直在开发和宣传 MonoTouch，并且是最早将 MonoTouch 应用程序上架到 App Store 的用户之一。克里斯·哈迪在世界各地的会议上就此主题发表演讲，一直是社区的关键成员，并通过为 MonoTouch 图书做出贡献来扩展这一角色。

![](img/8b5a616556444d23bb432b7d662a9d57_9_1.png)

RORY BLYTH 在软件开发行业工作了近十年。他最初作为独立承包商开始职业生涯，随后共同主持了流行的 .Net Rocks 播客，担任微软的公开演讲者，加入微软的 Channel9，并为其他公司/会议就包括使用 Objective-C 和 MonoTouch 进行 iPhone 开发在内的多种主题发表了许多演讲。他在 Spotlight Mobile 工作了一年期间学习了 iPhone 开发——Spotlight Mobile 是一家开发公司，Style.com 和巴诺书店（Barnes and Noble Bookstore）等热门 iPhone 应用均由该公司开发。

## ABOUT THE TECHNICAL EDITORS

ALEX YORK 是英国曼彻斯特大学的计算机科学专业毕业生。毕业后，他一直从事软件解决方案开发——几乎完全使用 C# 和 .NET Framework。毕业后，亚历克斯·约克在曼彻斯特的一家移动游戏公司工作，日常使用 ASP.NET 和 WCF。他于 2008 年移居挪威，开始为 Bennet 工作，使用 C# 和 ASP.NET 为知名的挪威品牌构建客户解决方案。在业余时间，他是使用 MonoTouch 进行 iPhone 开发的早期采用者，也是社区的活跃成员。他目前在特隆赫姆为 Capgemini 担任技术顾问。

JOHN MANDIA 在伦敦长大，自 1999 年从市场营销转行开发以来一直从事开发工作。在此期间，他曾为增值经销商（VAR）、一家通信公司、门户网站、设计公司、咨询公司工作，目前正在一家领先的全球投资银行任职。他自 .NET 处于测试版时就开始使用 .NET，并在多年间一直是名为 Rainbow Portal（2002–2005）的开源项目的主要贡献者，该项目下载量超过 130,000 次。他目前的兴趣之一是移动开发，并且自 MonoTouch 处于测试版以来一直在关注 MonoTouch，当时他建立了 MonoTouch 社区网站 http://monotouch.info 和 Twitter 账号 @monotouchinfo，以帮助那些决定将 .NET 技能应用于 iPhone/iPad 开发的人。

JIM ZIMMERMAN 是 ASP.NET MVP，也是佛罗里达州坦帕市 Thuzu 和 TeamZoneSports 的 CTO。去年，他决定学习 Objective-C，以便为他的四个孩子和他的公司创建 iPhone 应用程序。从那以后，他深信 MonoTouch 是正确的选择，这使他能够将 C# 技能带过去，获得更快速的开发体验。他期待着那一天的到来，届时至少 90% 的相同代码可以在所有相关移动设备上运行。

## CREDITS

- **EXECUTIVE EDITOR** Bob Elliott
- **SENIOR PROJECT EDITOR** Kevin Kent
- **DEVELOPMENT EDITOR** Jeff Riley
- **TECHNICAL EDITORS** Alex York, John Mandia, Jim Zimmerman
- **SENIOR PRODUCTION EDITOR** Debra Banninger
- **COPY EDITOR** Kim Cofer
- **EDITORIAL DIRECTOR** Robyn B. Siesky
- **EDITORIAL MANAGER** Mary Beth Wakefield
- **MARKETING MANAGER** Ashley Zurcher
- **PRODUCTION MANAGER** Tim Tate
- **VICE PRESIDENT AND EXECUTIVE GROUP PUBLISHER** Richard Swadley
- **VICE PRESIDENT AND EXECUTIVE PUBLISHER** Barry Pruett
- **ASSOCIATE PUBLISHER** Jim Minatel
- **PROJECT COORDINATOR, COVER** Lynsey Stanford
- **COMPOSITOR** Jeffrey Lytle, Happenstance Type-O-Rama
- **PROOFREADER** Nancy Carrasco
- **INDEXER** Robert Swanson
- **COVER DESIGNER** Michael E. Trent
- **COVER IMAGE** ©Marilyn Nieves/istockphoto

## ACKNOWLEDGMENTS

我一直对移动开发感兴趣。直到 2009 年夏天，Wrox 和我才能就创建一个移动开发/iPhone 项目达成一致。该项目是 Wrox Blox 系列的一部分，是本书的第一个版本，于 2009 年 11 月出版。该项目发布两周后，副出版人 Jim Minatel 对电子书的销售情况感到满意，并考虑出版一本关于 MonoTouch 的更大型印刷书。由于我的日程安排，我需要找几位其他作者。我最初想到了 Craig Dunn、Chris Hardy 和 Martin Bowling。我在写第一本书时与他们每个人都交谈过，所以与他们讨论合著印刷书很合理。有一天下午，我在 Novell 与 Joseph Hill 交谈，他也推荐了他们。在最初选择进行一些协调后，我与每个人交谈，他们都接受了。我非常高兴。Rory Blyth 在我们写书不久后加入了我们。感谢 Jim Minatel 允许我开始撰写 MonoTouch 内容。感谢 Bob Elliott 让我们保持目标，并特别感谢 Kevin Kent 为我们完成了让我们保持任务的艰苦工作。

鉴于我的合著者分布在不同的大陆和半球，我想感谢他们出色的工作。Craig 和 Chris 出色地完成了工作，非常注重细节，并且始终掌握着进展情况。

我想感谢我的家人。他们很好地支持了我，让我既能写书，也能为客户工作。我欠他们一个巨大的“谢谢”。

最后，感谢您购买本书。我们希望您喜欢这本书，就像我们享受编写它一样。

—WALLACE B. MCCLURE

SPECIAL THANKS TO my wonderful wife Mandi Rae. Without her I don’t know where I would be. Thanks to my mom, CK, Sarah, and all those who have supported me over the years. And thanks to Brewski Firkins for keeping me company while I code.

特别感谢我可爱的妻子 Mandi Rae。没有她，我不知道自己会在哪里。感谢我的妈妈 CK、Sarah，以及多年来所有支持过我的人。还要感谢 Brewski Firkins 在我编程时陪伴我。

—MARTIN BOWLING

THANKS TO Karl, Mike, and Chris for inspiration, and to Mum for everything. To Jack, Lilliana, Will, Sam, and Marcus — always do your best.

感谢 Karl、Mike 和 Chris 的启发，感谢妈妈的一切。Jack、Lilliana、Will、Sam 和 Marcus —— 始终尽力而为。

—CRAIG DUNN

THANKS TO my wife, Cara, for putting up with the long nights and to my parents, Hazel and Bob.

感谢我的妻子 Cara 熬夜陪伴，以及我的父母 Hazel 和 Bob。

—CHRIS HARDY


## 前言

MonoTouch 是两个迷人且极其有趣的世界的融合：C# 语言和 iPhone。我们设计 MonoTouch 旨在将这两个宇宙融合在一起，我们通过利用多年设计和实现语言、API 和绑定的经验来实现这一点。

我们对 iPhone 的热情很容易解释：和其他人一样，我们被精美的用户界面、经过深思熟虑的设计和强大的开发平台所吸引。这种组合很难抗拒。

我们对 C# 的热爱可以追溯到 2000 年，当时 Microsoft 向世界展示了他们的新语言。就像 C# 摇撼了 Windows 世界一样，它也摇撼了我们的世界。到 2000 年，我们已经在 Linux 上开发 GNOME 桌面和 Evolution 邮件客户端几年了，并在开发桌面应用程序方面学到了不少经验。

我们在竞争激烈的领域开发软件，需要用更少的开发人员更快地生产软件。一个选择是更努力地工作、工作更多小时。相反，我们选择提高编程水平：我们保留用 C 编写的对性能敏感的代码，并为开发人员可以利用的高级语言生成绑定。

当 Microsoft 宣布 C# 和 .NET Framework 时，该语言立即带来了改进，提高了编程水平。另一方面，.NET 语言确保我们的手不会被绑定在单一语言上，同时也确保我们可以继续重用任何用 C 或 C++ 编写的现有代码。C# 使我们和世界更加高效。

多年来，Mono 向各个方向发展。它离开了起源的桌面舒适区，被用于从嵌入式控制器、MP3 播放器、服务器、视频游戏到工业控制的一切。

iPhone 上的 Mono 是出于用户需求而创建的。在 2008 年和 2009 年，我们的 mono@novell.com 电子邮件地址收到了大量要求将 Mono 带到 iPhone 的请求，到 2009 年夏天，我们已准备好完整的堆栈产品，并于 9 月发布。

本书的作者是 MonoTouch 的早期 Beta 测试人员之一：他们在 MonoTouch 推出的头几天就在场，他们与我们一起探索了原始 API 设计，他们帮助我们塑造了最终产品，并且他们继续帮助我们确定对针对 iPhone 的开发人员最重要的事情。

您可能已经认识一些作者。Wally 以创纪录的速度推出了第一本关于 MonoTouch 的电子书，它帮助数百名程序员在产品发布后几个月内就开始使用 MonoTouch。

Chris 和 Rory 在 Windows/ASP.NET 世界中都很有名，是 MonoTouch 社区非常活跃的成员：在我们的 IRC 聊天室、Stackoverflow 和我们的论坛上，他们回答了新开发人员的问题，并帮助开发人员制作更好的应用程序。





Chris 带着只有曼彻斯特摇滚歌手才能展现的热情投身于 MonoTouch，并启动了开源的 Scott Hanselman “Hanselminutes” MonoTouch iPhone 应用程序。

Rory 对世界有着独特的看法；他广泛使用过 .NET 和 Objective-C。他在 .NET 界是名人，但他也是 Barnes and Noble iPhone 应用程序的幕后功臣，正是这种经受过实战检验的知识被他带入了 MonoTouch 社区。在这段旅程中，你再也找不到比他更好的精神导师了。

你可能通过 Craig 出色的博客系列而认识他，这些博客不仅帮助新手入门 MonoTouch，还成为了我解决自己 iPhone 应用程序问题时的参考。Craig 提出了 iPhone 应用程序中最有用的想法之一：会议应用程序。他曾在博客上探索什么样的会议应用程序才有用，并制作了两个开源会议应用程序：MonoSpace 应用和 PDC 应用。

在 Mix 2010 会议期间，Craig 和 Chris 制作了 MIX2010 应用程序，供 MIX 与会者使用。当你在每次会议前看到人们在手机上使用该应用程序时，你就知道这是个好主意。

Martin 自 MonoTouch 推出以来一直是早期采用者。他为社交网站 DailyBooth 开发了第一个 iPhone 应用程序，并为各种开源 MonoTouch 项目做出贡献。

使用 C# 和 iPhone 开发应用程序是两全其美的选择。你可以使用一种强类型、类型安全、垃圾回收的语言，配合移动应用程序最热门的 API，同时还可以同时使用为 iPhone 在 Objective-C 中创建的最佳库和为 C# 在 .NET 中创建的最佳库。

我将你托付给 Wally、Martin、Craig、Chris 和 Rory 的妥善照料。

—MIGUEL DE ICAZA
VP 开发者平台
Novell

## INTRODUCTION

**iPhone 是当前移动设备市场上最令人兴奋的智能手机**。在短短 3 年的时间里，它从零安装基数增长到 8000 万台设备的安装基数。伴随着这种增长，对在设备上原生运行的应用程序编写的兴趣也在增长。当 Apple 最初推出 iPhone 时，它没有允许在设备上运行自定义编写应用程序的功能。Apple 倾听了开发者市场的声音，增加了在设备上运行原生应用程序的功能。最初，这些应用程序是用 Objective-C 编写的。随着时间的推移，已创建了其他框架，允许不精通 Objective-C 的开发者面向 iPhone 开发。

自 2007 年 1 月 .NET Framework 发布以来，其增长令人印象深刻。目前，.NET Framework 是当今最流行的开发框架。由于 .NET Framework 的流行，Ximian（后被 Novell 收购）宣布了 Mono 项目。Mono 项目构建了一个在多个非 Windows 平台上运行的 .NET Framework 实现。2009 年夏季，Novell 宣布了 MonoTouch。MonoTouch 允许 .NET 开发者（主要是编写 C# 应用程序的开发者）创建在 iPhone 上原生运行的应用程序。

对于 .NET 开发者来说，能够编写在 iPhone 上原生运行的应用程序是一件令人惊叹和兴奋的事情，因为这为他们及其技能打开了 iPhone 的大门。.NET 开发者不需要投入时间和精力去学习 Objective-C。我们很高兴能够使用 .NET/C# 为 iPhone 编写原生应用程序。这为许多开发者打开了一个全新的世界。

## WHO THIS BOOK IS FOR

本书面向有兴趣使用 .NET/C# 创建原生 iPhone 应用程序的 .NET 开发者。这些开发者希望使用他们现有的知识。虽然 .NET 开发者始终对学习感兴趣，但他们也认识到学习 Objective-C 和 iPhone 的具体细节可能会让人感到不知所措。对 MonoTouch 感兴趣的开发者将认识到，MonoTouch 的成本很容易通过使用他们已经熟悉的语言快速面向 iPhone 开发的能力来弥补。

本书专为希望面向 iPhone 开发的 .NET 开发者而设计。它旨在帮助你快速掌握 iPhone 开发，而不是真正教你 .NET Framework 或 C# 语言，我们假设你已经具备这些知识。

本书在第 1 章至第 4 章中包含入门材料。你应该按顺序阅读第 1 章至第 4 章。这些章节介绍了 MonoTouch 产品、使用 MonoTouch 和 MonoDevelop 进行开发的基础知识，最后介绍了如何使用屏幕和数据控件向用户展示数据以及如何为 iPhone 开发用户界面的基础知识。一旦你对这些概念感到熟悉，通常可以从一章跳到另一章，而不一定需要按顺序阅读各章。

## WHAT THIS BOOK COVERS

本书涵盖使用 MonoTouch 进行 .NET/C# 开发。MonoTouch 面向 iPhone、iPod touch 和 iPad。iPhone 和 iPod touch 的覆盖内容相同，除非特别注明。iPad 在第 13 章中专门介绍。

## HOW THIS BOOK IS STRUCTURED

如前所述，本书基本分为两部分。本书的第一部分包含第 1 章至第 4 章。这一部分是对 iPhone 开发体验和 MonoDevelop IDE 的介绍。这一部分从头到尾阅读很有意义。一旦你对第一部分感到熟悉，就可以进入本书的第二部分，其中包含独立的章节，你可以根据需要自行选择阅读。

## WHAT YOU NEED TO USE THIS BOOK

读者需要以下几样东西才能有效地使用本书：

- 一部 iPhone、iPod 或 iPad。
- Apple Macintosh：你需要一台 Apple Macintosh 来在 iPhone 设备上构建和部署应用程序。
- Apple iPhone SDK：你需要下载并安装 Apple iPhone SDK。iPhone SDK 仅在 Apple Macintosh 上运行。
- Mono Framework：你需要下载并安装适用于 Apple Macintosh 的 Mono Framework。Mono Framework 可从 Mono 网站 www.mono-project.com/ 下载。
- MonoTouch：MonoTouch 可从 MonoTouch 网站 http://monotouch.net/ 下载。MonoTouch 的免费版本允许开发者创建应用程序、构建应用程序并在模拟器中运行应用程序。要部署到设备，开发者必须购买 MonoTouch 的 Professional 或 Enterprise 版本。
- MonoDevelop：MonoDevelop IDE 可从 MonoDevelop 网站 http://monodevelop.com/ 下载。

> 请注意，本书使用 MonoTouch 在 iPhone SDK 3.X 许可条款下开发应用程序，用于部署到 App Store 和企业。使用 MonoTouch 开发的 iPhone SDK 4 应用程序可以在企业中部署。在 SDK 4 下将 MonoTouch 应用程序部署到 App Store 可能会受到 Apple 开发者计划许可协议的限制。

## CONVENTIONS

为了帮助你从文本中获得最大收获并跟踪正在发生的事情，我们在全书中使用了一系列约定。

> 带有警告图标的方框（如本例）包含与周围文本直接相关的重要、不可遗忘的信息。

> 铅笔图标表示当前讨论的注释、提示、技巧、窍门和旁白。

关于文本中的样式：

- 我们在介绍新术语和重要单词时会加以突出显示。
- 我们这样显示键盘按键：Ctrl+A。
- 我们在文本中这样显示文件名、URL 和代码：persistence.properties。
- 我们以两种不同的方式呈现代码：

我们对大多数代码示例使用无高亮显示的等宽字体。

我们使用粗体来强调在当前上下文中特别重要的代码，或显示与先前代码片段的更改。

## SOURCE CODE

在学习本书中的示例时，你可以选择手动输入所有代码，也可以使用随书提供的源代码文件。本书中使用的所有源代码均可在 www.wrox.com 下载。进入网站后，只需找到本书的标题（使用搜索框或标题列表之一），然后在书籍详情页点击“下载代码”链接，即可获取本书的所有源代码。网站上包含的代码由以下图标突出显示：

![](img/8b5a616556444d23bb432b7d662a9d57_26_0.png)

清单通常在标题中包含文件名。如果文件名不在清单标题中，或者代码只是一个代码片段，你会在类似这样的代码注释中找到文件名：

```
Code snippet filename
```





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





.NET 层位于 iPhone OS 上存在的原生 iPhone 编程层之上，称为 Cocoa Touch。Cocoa Touch 基于 Mac OS X 中的 Cocoa 层，可在 iPhone、iPod Touch 和 iPad 上使用。MonoTouch 不提供交叉编译 Windows Forms 应用程序的机制，但允许开发者构建在 iPhone 上原生运行的应用程序。

总体而言，MonoTouch SDK 暴露的应用程序编程接口（API）是 .NET 2.0 框架的核心功能、Silverlight 2.0 API 和 iPhone API 的组合。MonoTouch 在基于 Objective-C 的 iPhone 原生 API 与 C# 开发者习惯的 .NET 世界中的 C 基础 API 之间提供了一个桥梁（互操作性）。

### MonoTouch 组件

MonoTouch 由以下四个组件组成：

- MonoTouch.dll 是一个 C# 程序集，提供了通往 iPhone 原生 API 的绑定 API。
- 一个命令行工具，用于编译 C# 和公共中间语言（CIL）代码。编译后的代码随后可以在模拟器或实际 iPhone 上运行。
- MonoDevelop 的一个插件，允许进行 iPhone 开发，并使用 Interface Builder 创建图形应用程序。
- Mono 运行时的商业许可证，允许将 Mono 运行时与开发的代码进行静态链接。

### 命名空间和类

MonoTouch 提供了一组丰富的命名空间和类，以支持为 iPhone 构建应用程序。一些最常用的命名空间和类如下：

- MonoTouch.ObjCRuntime：此命名空间在 .NET/C# 世界与 iPhone 的 Objective-C 世界之间提供互操作性/桥梁。
- MonoTouch.Foundation：此命名空间提供与 iPhone 的 Objective-C 世界通信所需的数据类型支持。大多数类型都直接映射。例如，NSObject Objective-C 基类映射到 C# 中的 MonoTouch.Foundation.NSObject 类。某些类不直接映射，而是映射到其原生 .NET 类型。例如，NSString 映射到基本字符串类型，NSArray 映射到强类型数组。
- MonoTouch.UIKit：此命名空间在 Cocoa Touch 中的 UI 组件之间提供直接映射。映射是通过为每个 UI 组件提供 .NET 类来完成的，这也是开发者可能花费大部分时间使用的命名空间。对于 .NET 开发者，Cocoa Touch 是构建在 iPhone 上运行的程序的抽象层或 API。Cocoa Touch 基于用于构建在 Mac OS X 操作系统上运行的程序的 Cocoa API。Cocoa Touch 可以被视为针对基于触摸的 iPhone 操作系统调整的 Cocoa。
- OpenTK：此命名空间是 OpenTK API 的修改版本。OpenTK 是 OpenGL（即 Open Graphics Library）的面向对象绑定。OpenGL 是用于使用三维图形的 API。OpenTK 是用于执行 OpenGL、OpenAL 和 OpenCL 的库。它使用 C# 编写，可在 Windows、Mac OS X 和 Linux 上运行。iPhone 上的 OpenTK 实现已更新为使用 CoreGraphics，并且仅公开 iPhone 上可用的功能。

此外，MonoTouch 还提供了一组可能对你很重要的其他命名空间。这些包括：

- MonoTouch.AddressBook
- MonoTouch.CoreGraphics
- MonoTouch.AddressBookUI
- MonoTouch.AudioToolbox
- MonoTouch.MapKit
- MonoTouch.MediaPlayer
- MonoTouch.AVFoundation
- MonoTouch.MediaPlayer
- MonoTouch.CoreAnimation
- MonoTouch.SystemConfiguration

这些命名空间的功能相当自解释，且特定于 iPhone。

### MonoDevelop

MonoDevelop 是一个用于 Mono 开发的免费 IDE，是 SharpDevelop IDE 的早期分支。最初，MonoDevelop 仅在 Linux 上运行，但从 2.2 版本开始，MonoDevelop 开始在 Mac 上运行。Mac 上的 MonoDevelop 允许创建和管理 iPhone 项目，以及调试和部署到模拟器和设备进行测试。

### iPhone

毫无疑问，自 2001 年首款 iPod 推出以来，苹果已改变了移动设备市场。虽然 iPod 不是第一款播放 mp3 文件的设备，但它是第一款既能播放 mp3 文件、使用简便，又提供易于使用的市场来购买音频文件的产品。iPod 确实导致 mp3 设备市场迅速扩张。

2007 年 1 月，苹果在正式宣布第一代 iPhone 时颠覆了智能手机市场。iPhone 的设计旨在提供网页浏览、电子邮件和多媒体功能的智能手机。第一代 iPhone 连接到无线网络，应用程序通过 Safari 的移动版交付给用户。

为 iPhone 编写基于 Web 的应用程序相当简单。Safari 网页浏览器是一个出色的工具——它能将基于 Web 的应用程序很好地缩放以在 iPhone 大小的屏幕上运行。它在运行高度依赖 JavaScript 的应用程序方面也表现良好。升级 iPhone 基于 Web 的应用程序也很简单，只需将应用程序的新版本部署到 Web 服务器即可。许多应用程序都采用了这种方法。

> 不幸的是，Web 应用程序并不适合所有应用程序——需要后台处理、访问本地资源、必须在无网络连接时工作，以及某些其他类型的应用程序在这种模式下表现不佳。

那么，问题就变成了如何编写适合 iPhone 的应用程序？

第一代 iPhone 不支持用户在设备上加载应用程序。对少数用户来说，这是不可接受的，他们开始越狱自己的 iPhone，越狱是指用户在设备上运行苹果未批准的软件的过程。

越狱存在几个问题：

- 技术问题：越狱需要 iPhone 所有者自行执行操作，许多 iPhone 用户技术水平不足以完成此操作。
- 合法性：撰写本文时，越狱的合法性尚不明确。尚不清楚越狱属于《数字千年版权法》的哪个范畴。电子前哨基金会已请求美国版权局承认 DMCA 的一项例外，允许 iPhone 所有者越狱其设备。苹果作为回应认为，越狱 iPhone 属于侵犯版权。
- 未知因素：它伴随着一系列未知因素。越狱的 iPhone 能多好地升级到新版本的 iPhone 操作系统（OS）？越狱 iPhone 是否会使其面临安全问题？

2008 年，苹果推出了第二代 iPhone，称为 iPhone 3G。随着这一代及新版本的 iPhone OS 的推出，苹果发布了许多增强功能，包括在设备上原生运行应用程序的能力。除此之外，苹果还构建了一个生态系统，用户可以在其中查找并安装应用程序到其 iPhone 设备，该生态系统称为 App Store。

这些原生应用程序相较于基于 Web 的应用程序有了很大改进，后者在设备上能做的事情受到限制。从根本上说，基于 Web 的应用程序需要通过 Web 加载，无法访问所有设备功能。原生应用程序通常对设备功能（如加速度计、文件系统、相机、跨域 Web 服务以及 HTML 和 JavaScript 中不可用的其他功能）提供更多支持。此外，原生应用程序加载不依赖无线网络，而 Web 应用程序加载依赖无线网络。

2009 年，苹果推出了 iPhone 3GS 和 iPhone 操作系统第 3 版。iPhone 3GS 是 iPhone 3G 的改进版，支持比 iPhone 3G 更高的数据速率、改进的相机、更新的 CPU 和语音控制。

2010 年，苹果宣布并发布了 iPad。iPad 是一款平板设备，其屏幕比 iPhone 更大。另一个重要点是，它随附的 iPhone 操作系统与 iPhone 根本不同。

随着每款新 iPhone 的发布，苹果还推出了新款 iPod touch。iPod touch 可以被视为没有电话、相机和 3G 数据服务支持的 iPhone；不过，iPod touch 支持使用 WiFi 进行无线网络连接。

自三年前推出以来，苹果已发货超过 6000 万部 iPhone。预计 iPad 在其首年可用期将发货数百万台，这可能会使 iPad 成为 2010 年最受欢迎的平板电脑。

不幸的是，对于开发者来说，在设备上运行时必须考虑三个问题：

- iPhone 操作系统不允许以任何方式使用解释或动态编译的软件代码。
- 苹果对 SDK 和 iPhone 开发的许可不允许应用程序包含解释或动态编译的代码。
- 苹果对 iPhone 应用程序有广泛的验证流程。应用程序的一些自动化测试会检查动态编译和解释的代码。

开发者需要了解这些问题和许可，它们在一定程度上限制了开发者为在 iPhone 上运行而编写应用程序的选择。

### 移动开发

使用 MonoTouch 在 iPhone 上构建应用程序时，开发者需要知道几件事：

- iPhone 有一个启动计时器。如果应用程序启动时间超过 20 秒，iPhone OS 会将其终止。
- iPhone OS 会终止任何在运行期间无响应超过 20 秒的应用程序。为解决此问题，你需要执行某种异步操作。
- 处理 FinishedLaunching() 事件所花费的时间会计入启动计时器。因此，你不希望在 FinishedLaunching() 事件中进行任何长期同步处理。
- iPhone 模拟器适合初步测试；然而，它不一定适用于所有测试。仅因为某事在模拟器中能正常工作，并不意味着它会在 iPhone 上以相同方式运行。最终测试应在 iPhone 上完成。





使用 .NET 时，可执行文件体积相当小。每个应用程序都共享 .NET Framework，因此应用程序不带有框架的自己的副本。MonoTouch 未内置于 iPhone，其应用程序必须自带框架副本；MonoTouch 会被编译到你的应用程序中。结果是，MonoTouch 应用程序在磁盘上占用的空间比可比拟的 Objective-C 应用程序更大。

虽然 MonoTouch 是商业授权产品，但它仍是一个持续开发中的产品，MonoTouch 可能不支持特定的命名空间或程序集。针对这种情况，你有两种选择：

- 等待 MonoTouch 产品实现该程序集。
- 将必要的代码或程序集拉入你的项目。如果应用程序需要使用 System.Web.* 命名空间中的代码，这种情况相当常见。

除了为 iPhone 构建应用程序的技术问题外，开发者还应了解的一些设计问题包括：

- 不要为桌面环境设计应用程序，并认为它可以缩小到 iPhone 或任何移动设备上运行。iPhone 不具备桌面计算机的显示屏、硬件或存储空间。iPhone 和移动设备应用程序非常适合小型、特定用途的功能，但不应该执行桌面应用程序的所有操作。

- iPhone 模拟器是一个很好的工具，但不要将测试局限于 iPhone 模拟器。模拟器终究只是模拟器。iPhone 模拟器配有键盘和鼠标。要真正测试复杂的设计，应用程序必须在实体 iPhone 上进行测试。

### APPLE IPHONE SDK 工具

iPhone 最初发布时，你无法在设备上直接运行第三方原生应用程序——直到 2008 年 3 月 6 日，Apple 发布了 SDK 的第一个测试版。iPhone SDK 允许第三方编写应用程序并在设备上原生运行。从那时起，iPhone SDK 的更新测试版和正式版源源不断。最初，iPhone SDK 同时支持 iPhone 和 iPod Touch。随着 iPhone SDK 3.2 版测试版的发布，Apple 增加了对 iPad 平板设备的支持。

### 工具

Apple SDK 包含一系列对 MonoTouch 开发者很重要的工具。这些工具包括：

- Xcode：用于在 Apple 环境中进行开发的一套工具，主要工具是 IDE。虽然 MonoTouch 不直接使用 Xcode IDE，但它可以帮助你创建要部署到设备上的简单应用程序。你也可以使用它来验证关联设备上的证书和配置信息是否正常工作。

- Interface Builder：Interface Builder (IB) 允许以图形方式创建用户界面。MonoDevelop IDE 与 IB 集成，并将 IB 中创建的界面转换为可由 MonoTouch 调用的用户界面。

- 模拟器：允许模拟 iPhone、iPod Touch 和 iPad。请注意，模拟器不运行 ARM 代码。它运行 x86 代码。

- 针对设备所需的库：这包括 Cocoa Touch、音频、视频、网络、SQLite、线程、电源管理以及通用 OS X 内核的库。

### 许可

SDK 是免费下载的。不幸的是，要为 iPhone 发布软件，开发者必须加入 iPhone 开发者计划。撰写本文时，加入费用为每年 99 美元。加入费用因国家而异。将应用程序分发到设备的能力取决于是否拥有必要的开发证书。开发者加入 iPhone 开发者计划后，即可通过 Apple 开发者网站获取这些证书。

### 摘要

本章介绍了市场上的以下项目：

- iPhone、其许可及其操作系统
- .NET Framework 和 Mono
- MonoTouch，允许 .NET 开发者面向 iPhone 进行开发
- MonoDevelop，允许开发者拥有一个良好的构建 IDE 来使用 MonoTouch 编写代码

你现在应该熟悉使用 .NET/C# 为 iPhone 构建原生应用程序所需的工具。下一章将探讨使用 MonoDevelop 构建 MonoTouch 应用程序的具体内容。第 3 章和第 4 章描述了如何使用用户控件进行用户输入以及以标准外形向用户展示数据。本书的其他章节将探讨 iPhone 的特定部分，例如地图、加速度计和 iPad。

## MonoTouch 简介

### 本章内容

- MonoTouch 入门
- 将 MonoDevelop 与 MonoTouch 配合使用
- MonoTouch 与 Interface Builder
- 调试和部署

什么是 MonoTouch？如果你购买了这本书，你可能至少有一些基本概念，但本章旨在为你提供这个问题的要点，以便你有一个坚实的基础来尝试并将你的开发技能应用于 iPhone 应用程序开发。

简单来说，MonoTouch 是一组工具，允许开发者在 Mac 上利用现有的 .NET Framework 知识构建 iPhone 和 iPod Touch 应用程序。MonoTouch 应用程序编程接口 (API) 提供了核心 .NET 3.5 Framework 功能与 iPhone SDK 提供的核心 API 的组合。为了实现这一点，.NET Framework 被编译为 ARM 代码，以便在 iPhone 设备上运行；而 iPhone 原生 API（使用 Objective-C 和 C 编写的 API）则通过 C# 与原生 API 本身之间的互操作性公开。这使开发者能够以熟悉的方式、以及基于其 C# 知识感到舒适的方式来针对这些外部 API 进行编码。

### 开发前

我要先做一个假设，即你拥有一台 Intel Mac。原因在于 Apple iPhone SDK 仅支持这类机器进行开发。由于 MonoTouch 使用 iPhone SDK，你也需要遵守 Apple 施加的开发限制。要让你的第一个 MonoTouch 应用程序运行起来，你需要做几件事：

- 1. 确保你的 Intel Mac 运行的版本至少为 10.5.7。
- 2. 下载并安装 Mono 框架：www.go-mono.com/mono-downloads/download.html。
- 3. 下载并安装 MonoTouch：http://monotouch.net/。
- 4. 下载并安装 MonoDevelop：http://monodevelop.com/Download。
- 5. 下载并安装 iPhone SDK：www.apple.com/downloads/macosx/development_tools/iphonesdk.html。

> 安装顺序很重要，因为 MonoTouch 和 MonoDevelop 依赖于 Mono 框架。请确保按上述编号列表中所述的顺序安装这些项目。

现在你已经安装了所有组件，可以深入了解 MonoTouch 了。首先，我们希望你了解 MonoTouch 包含的内容。

### MonoTouch 的组件

MonoTouch 的四个组件如下：

- monotouch.dll，这是一个 C# 程序集，提供了通往 iPhone 原生 API 的绑定 API。（可绑定 API 的完整列表可在本章后面的表 2-2 中找到。）

- mtouch，这是一个命令行 SDK，会将代码编译为 C# 和公共中间语言 (CIL) 代码。然后，这些编译后的代码可以在模拟器或实际 iPhone 上运行。

- 一个用于 iPhone 开发的 MonoDevelop 插件，允许 MonoDevelop 使用命令行工具 mtouch，并支持与 Interface Builder 和 iPhone 模拟器集成。它还支持部署到设备，并构建用于分发到 App Store 和临时发布。

- Mono 运行时的商业许可，允许将 Mono 运行时与开发的代码进行静态链接，以便在 App Store 中销售。

### 什么是 Mono？

MonoTouch 的核心是 Mono。Mono（西班牙语意为“猴子”）是 .NET Framework 的开源实现。它由 Novell 创建，旨在实现跨平台版本的 .NET Framework。这意味着该框架可以在许多不同的平台上运行，例如 Apple OS X、Linux、Nintendo 的 Wii、Sony PlayStation 3 以及许多其他平台，包括


Windows。由于 Mono 是开源的，这使得任何人都可以根据自己的需求使用和修改该框架，如果你想针对限制性平台进行开发，这非常有用。考虑到这一点，MonoTouch 使用经过修改的 Mono 框架版本进行开发，然后对应用程序代码（以及框架）运行链接器，以减小应用程序中整体代码的大小。链接器的概念将在本章后面的“了解链接器”部分进一步解释。

### MonoTouch 的命名空间和类

本节进一步讨论 MonoTouch 中包含的核心命名空间和类。MonoTouch 使用 Silverlight .NET 程序集的超集，这意味着在 MonoTouch 中向 Silverlight .NET 程序集添加了其他功能。表 2-1 列出了可用的 .NET 程序集。

| 程序集 | API 兼容性 |
|---|---|
| Mono.CompilerServices.SymbolWriter.dll | 面向编译器编写者 |
| Mono.Data.Sqlite.dll | SQLite 的 ADO.NET 提供程序；由于 iPhone OS SQLite 版本存在一些限制 |
| Mono.Data.Tds.dll | TDS 协议支持；用于 System.Data 中的 System.Data.SqlClient 支持 |
| Mono.Security.dll | 加密 API |
| mscorlib.dll | Silverlight |
| System.dll | Silverlight，加上以下命名空间中的类型：System.Collections.Specialized System.ComponentModel System.ComponentModel.Design System.Diagnostics System.IO.Compression System.Net System.Net.Cache System.Net.Mail System.Net.Mime System.Net.NetworkInformation System.Net.Security System.Net.Sockets System.Security.Authentication System.Security.Cryptography System.Timers |
| System.Core.dll | Silverlight |
| System.Data.dll | .NET 3.5，已移除 System.CodeDom、XML 配置支持、OleDb、Odbc 等功能 |
| System.Json.dll | Silverlight |
| System.ServiceModel.dll | Silverlight 中存在的 WCF 堆栈 |
| System.Transactions.dll | .NET 3.5；System.Data 支持的一部分 |
| System.Web.Services.dll | .NET 3.5 配置文件中的基本 Web 服务，已移除服务器功能 |
| System.Xml.dll | .NET 3.5 |
| System.Xml.Linq.dll | .NET 3.5 |
| System.Linq | .NET 3.5 |

摘自 www.MonoTouch.Net/Documentation/Assemblies

MonoTouch 产品随每个版本的发布而不断增长，因此自撰写以来可能会包含额外功能。值得检查表格的来源，以了解任何其他更改和更新。

除了 .NET 程序集之外，MonoTouch 还提供 monotouch.dll 程序集，该程序集包含与 Objective-C 和 C 语言 API 绑定的 API。该程序集中的关键命名空间如下：

- MonoTouch.ObjCRuntime：此命名空间在 .NET/C# 世界与 iPhone 的 Objective-C 世界之间提供互操作/桥接。第 11 章将进一步讨论此内容。
- MonoTouch.Foundation：此命名空间提供与 iPhone 的 Objective-C 世界通信所需的数据类型支持。大多数类型都直接映射。例如，NSObject Objective-C 基类映射到 C# 中的 MonoTouch.Foundation.NSObject 类。某些类并未直接映射到其 Objective-C 类名（如 NSArray）。相反，如果数组包含 UIViewController 集合，则 NSArray 映射到强类型数组（如 UIViewController[]）。
- MonoTouch.UIKit：此命名空间在 Cocoa Touch 中的 UIKit 组件之间提供直接绑定。此绑定是通过为每个可用的 UIKit 组件提供 .NET 类来完成的。这是开发者花费大部分时间使用的命名空间。

> 对于 .NET 开发者，Cocoa Touch 是用于构建在 iPhone 上运行的程序的抽象层或 API。Cocoa 是用于构建在 Mac OS X 操作系统上运行的程序的 API。Cocoa Touch 可以被视为针对基于触摸的 iPhone 操作系统调优的 Cocoa。有关 Cocoa 的更多信息，请参阅第 14 章。

OpenTK：此命名空间是 OpenTK API 的修改版本。OpenTK 是 OpenGL（Open Graphics Library 的缩写）的面向对象绑定。OpenGL 是用于使用三维图形的 API。OpenTK 是用于执行 OpenGL、OpenAL 和 OpenCL 的库。它使用 C# 编写，可在 Windows、Mac OS X 和 Linux 上运行。iPhone 上的 OpenTK 实现已更新为使用 Core Graphics，并且仅公开 iPhone 上可用的功能。

在 `monotouch.dll` 中从 Objective-C 绑定的其他命名空间列于表 2-2。你会注意到排除了 `MonoTouch.CoreData`，它应该从 Objective-C `CoreData` 类绑定。由于它与 Objective-C 的工作方式以及用于处理持久存储的相关工具存在紧密耦合，因此被排除在外。相反，应使用 `Mono.Data.Sqlite` 作为替代方案。

### 表 2-2：从 Objective-C 绑定的 .NET 程序集

| 命名空间 | 描述 |
| :--- | :--- |
| MonoTouch.AddressBook | 提供对 iPhone 通讯录的访问 |
| MonoTouch.AddressBookUI | 用于访问 iPhone 通讯录的用户界面组件 |
| MonoTouch.AudioToolbox | 包含用于自定义播放和录制的低级音频功能 |
| MonoTouch.AVFoundation | 通用音频播放和录制 |
| MonoTouch.CoreAnimation | 提供创建动画的功能 |
| MonoTouch.CoreFoundation | Cocoa Touch 中低级 C API 的绑定 |
| MonoTouch.CoreGraphics | Quartz 2D 图形 API 的绑定 |
| MonoTouch.CoreLocation | 提供位置服务 |
| MonoTouch.GameKit | 允许提供游戏功能，例如 P2P 通信 |
| MonoTouch.MapKit | 提供丰富映射功能的 API |
| MonoTouch.MediaPlayer | 提供音频和视频功能以及与 iPod 库的链接 |
| MonoTouch.MessageUI | 用于在应用内发送邮件的用户界面组件 |
| MonoTouch.OpenGLES | 提供将 Open GL 嵌入到应用程序中的功能 |
| MonoTouch.StoreKit | 包含用于处理应用内支付的 API |
| MonoTouch.SystemConfiguration | 提供网络可达性功能 |

### 使用 MonoDevelop

MonoDevelop 是一个开源的集成开发环境（IDE），在本书中你将使用此工具编写和开发示例应用程序。MonoDevelop 是一个跨平台 IDE，这意味着它可以在 Linux、Mac 和 Windows 平台上运行。该 IDE 与 Visual Studio 有很多相似之处，Visual Studio 仅面向 Windows 用户。因此，MonoDevelop 允许在 Windows、Mac OS X 和 Linux 机器上开发桌面应用程序、Web 应用程序（ASP.NET）和 Moonlight（Mono 对 Silverlight 的实现）等许多其他应用程序。考虑到这一点，在开始编码之前了解 MonoDevelop 以及了解 MonoDevelop MonoTouch 项目的结构是很有价值的。

初次启动 MonoDevelop 时，你会看到一个屏幕，它与打开 Visual Studio 时出现的屏幕非常相似。有关主屏幕的屏幕截图，请参见图 2-1。该屏幕很有用，因为它列出了你所有的最近项目，这在项目之间切换时非常方便。

![](img/8b5a616556444d23bb432b7d662a9d57_45_0.png)

图 2-1

要创建新的 MonoTouch 项目，你可以单击屏幕顶部菜单栏中的“文件” > “新建” > “解决方案”，也可以直接单击主屏幕“常用操作”下的“开始新建解决方案”按钮。这将带你进入如图 2-2 所示的新建解决方案文件对话框。

![](img/8b5a616556444d23bb432b7d662a9d57_46_0.png)

### 图 2-2

表 2-3 列出了你可以创建的不同项目类型。

### 表 2-3：MonoTouch 项目类型模板

| 项目类型 | 描述 |
| :--- | :--- |
| iPhone 窗口式项目 | 创建一个窗口，供你开始加载视图和其他样板代码。 |
| iPhone OpenGL 项目 | 为旋转正方形创建 Open GL 样板代码。 |
| iPhone 导航式项目 | 创建默认配置了导航视图的项目。 |
| iPhone 实用程序项目 | 实用程序项目是一个简单的双视图项目，你可以翻转视图以显示“关于”信息。 |
| MonoTouch 库项目 | 用于封装库代码以在 MonoTouch 中使用的项目。 |
| 空 MonoTouch 项目 | 一个完全空的 MonoTouch 项目。 |

对于此示例，你只需选择 iPhone 窗口式项目，因为这是 MonoTouch 项目最常见的布局。为项目命名，然后单击“下一步”。

接下来出现的屏幕是项目功能屏幕，如图 2-3 所示。你不需要使用其中的任何功能，因为它们更多用于其他类型的 Mono 项目（例如桌面应用程序），因此可以跳过该屏幕并直接单击“确定”。




![](img/8b5a616556444d23bb432b7d662a9d57_47_0.png)

图 2-3

仔细查看 MonoTouch 项目布局，你会注意到一些不同之处。图 2-4 显示了默认基于 Windows 的项目的项目结构。你的解决方案文件包含一个项目——一个 MonoTouch 项目。使用的任何其他库项目也都需要是 MonoTouch 项目。

- 引用文件夹是一个熟悉的景象；不过请注意，MonoTouch.dll 已自动作为引用包含。
- 名为 Main.cs 的 .cs 文件是 MonoTouch 使用的默认启动模板，其中包含 Main 方法。Main 方法是 iPhone 应用程序的启动点，它还会启动应用程序的事件循环，以处理 iPhone 与应用程序之间的交互。

![](img/8b5a616556444d23bb432b7d662a9d57_47_1.png)

图 2-4

- 名为 MainWindow.xib 的 XIB 文件（基于 XML 的界面构建器文件）是包含应用程序用户界面的文件。此文件通常通过使用界面构建器进行修改。界面构建器中有一些有趣的概念，将在下一节中探讨。
- MainWindow.xib.designer.cs 文件包含用户界面中存在的视图、控件、出口和操作的定义。（视图、出口和操作将在本章后面解释。）每次通过界面构建器更新用户界面时，都会更新此文件。不应手动更新此文件。

现在你已经掌握了 MonoDevelop 和 MonoTouch 项目的基础知识，可以深入使用界面构建器，开始创建“Hello World”应用程序了。

### 使用界面构建器

界面构建器工具包含在 iPhone SDK 中。该工具通常用于 Mac OS X 开发和 iPhone 应用程序开发。界面构建器为开发人员提供了一个拖放界面，用于在屏幕上布置控件。使用界面构建器是一件很受争议的事情，尤其是对于来自 Visual Studio 背景的人来说；它与 Visual Studio 内的设计器有很多相似之处，但其工作方式以及允许设置控件的方式却非常不同。

> 使用界面构建器完全是可选的，所有控件都可以直接从代码使用，但它是创建布局的有用工具。

界面构建器已直接集成到 MonoDevelop 中，双击任何 .xib 文件都会自动为你打开选定的 .xib 文件的界面构建器。

当你打开界面构建器时，会看到如图 2-5 所示的几个不同窗口。

![](img/8b5a616556444d23bb432b7d662a9d57_48_0.png)

- 库：此窗口包含对象、类和媒体选项卡。这些选项卡包含你可以单击并拖动到视图上的控件。
- 视图：此窗口是你可以单击并拖动不同控件到其上的视图。这使你能够以所见即所得的方式布局用户界面。
- 连接：此选项卡是你在其中设置控件之间连接并使其能以编程方式修改的地方。如你所见，这是三个其他选项卡之一。另外三个选项卡是属性、大小和标识，它们都会修改控件的详细信息。统称为检查器。
- 第四个窗口，即图 2-5 中的“无标题”，是界面构建器的主菜单。它提供了视图上所有控件的层次视图。

接下来的几个节将讨论你可以使用界面构建器和仅在代码中使用控件时可用的控件类型。

#### 使用库控件

库窗口包含一组可在界面构建器中使用的控件。这些控件在代码中也可用；括号表示控件的类。

- 控制器 (UIViewController)：控制器是一组控制某种活动的控制器。
- 数据视图：数据视图通常向用户展示某种信息。所展示的控件有：
- 表格视图 (UITableView)：表格视图以表格列表格式向用户展示数据。用户可以滚动查看数据。通常，表格视图中的单个单元格是一整行（称为表格视图单元格）。
- 表格单元格视图 (UITableViewCell)：表格视图单元格允许在表格视图中定义和应用单元格的自定义外观、属性和行为。
- 图像视图 (UIImageView)：图像视图向用户显示图像或动画。在动画的情况下，此内容定义为 UIImage 数组。
- Web 视图 (UIWebView)：Web 视图在应用程序中向用户显示 Web 内容。
- 地图视图 (MKMapView)：地图视图在应用程序中向用户显示地图内容。
- 文本视图 (UITextView)：文本视图显示多行可编辑文本。
- 滚动视图 (UIScrollView)：滚动视图提供了一种方式，用于显示无法完全适应单个窗口视图的内容。

- 选择器视图 (UIPickerView)：选择器视图显示老虎机样式的旋转滚轮。对于初次接触 MonoTouch 的 .NET 开发人员，此控件在概念上类似于下拉列表框。
- 日期选择器 (UIDatePicker)：日期选择器是一组旋转滚轮，允许选择日期和时间。
- 输入与值：输入与值提供一组专为用户输入设计的 UI 控件。这些控件包括：
- 分段控件 (UISegmentedControl)：分段控件可以被视为一个按钮，其中按钮的不同段/部分作为单独的控件工作。
- 标签 (UILabel)：标签是用于显示文本的控件。
- 圆角矩形按钮 (UIButton)：圆角矩形按钮控件实现触摸事件。触摸事件类似于 .NET 中的“单击”事件。这相当于 .NET 中的按钮。
- 文本字段 (UITextField)：文本字段控件允许用户通过虚拟键盘添加文本或数据。
- 开关 (UISwitch)：开关控件允许用户在用户界面中切换值。从概念上讲，这类似于复选框。
- 滑块 (UISlider)：滑块控件允许用户从一系列值中输入单个值。
- 进度视图 (UIProgressView)：进度视图控件允许显示正在运行的任务的进度。通常，进度视图用于长时间运行的任务，以向用户提供反馈。
- 活动指示器视图 (UIActivityIndicatorView)：活动指示器视图控件提供任务当前正在运行的反馈。没有任务状态的指示，仅指示任务正在运行。
- 页面控件 (UIPageControl)：页面控件向用户提供应用程序中有其他页面的信息。
- 窗口、视图和栏：这些是界面构建器和代码中可用的窗口、视图和栏。
- 窗口 (UIWindow)：窗口包含多个视图，并且是屏幕上首先显示的内容。由于所有视图都将位于窗口中，你只能有一个窗口实例。
- 视图 (UIView)：视图控件是一个矩形区域，用于放置控件和处理事件。

- 搜索栏 (UISearchBar)：搜索栏控件是一个带有圆角和搜索图标的文本字段。其 UI 外观旨在向用户显示该字段将用于搜索。
- 搜索栏和搜索显示控制器 (UISearchDisplayController)：搜索栏和搜索显示控制器包括搜索栏控件、书签按钮、取消按钮以及显示搜索结果的表格视图。
- 导航栏 (UINavigationBar)：导航栏是一种支持以层次方式导航内容的 UI 控件。
- 导航项 (UINavigationItem)：导航项控件包含导航栏中所含导航项的信息。
- 工具栏 (UIToolbar)：工具栏控件在屏幕底部显示一个工具栏。它支持工具栏中的工具栏项。
- 栏按钮项 (UIBarButtonItem)：栏按钮项控件表示工具栏控件或导航栏中的一项。
- 灵活空间栏按钮 (UIBarButtonItem)：灵活空间栏按钮控件表示工具栏中的空间量。
- 选项卡栏 (UITabBar)：选项卡栏控件允许在屏幕底部显示一个选项卡栏。选项卡栏控件允许选择选项卡栏项。
- 选项卡栏项 (UITabBarItem)：选项卡栏项控件是选项卡栏控件中的一项。

### 设置出口

要启用你拖放到界面构建器视图上的控件的使用，需要为每个控件创建一个出口。在 MonoTouch 中，出口是你在界面构建器中定义的、分配给控件的类上的实例变量。实例变量使你能以编程方式访问控件。为了演示这一点，你将使用基于 iPhone 窗口的项目，并在界面构建器中打开 MainWindow.xib 文件。

> 大多数时候，你不希望直接在窗口上使用控件，而是希望使用添加为窗口子视图的视图来关联你的控件。这是因为在实际应用程序中，你只是使用窗口来添加视图，而不是显示控件。

- 首先，从库对象选项卡将一个圆角矩形按钮拖动到窗口上。你可以通过双击按钮中间并输入文本来设置按钮的文本。你应该得到类似图 2-6 的效果。
- 尽管按钮控件位于你的窗口上，但如果不为其创建出口，就无法在代码中使用此控件。在库中，选择类选项卡，然后选择 AppDelegate（这是你希望能够访问新创建按钮的类）。





![](img/8b5a616556444d23bb432b7d662a9d57_52_0.png)

FIGURE 2-6

- 3. 库窗口底部现在列出了四个选项卡：Inheritance、Definitions、Outlets 和 Actions。目前，你需要选择 Outlets 选项卡并单击 + 按钮来添加新的出口。将出口命名为 myButton 并按 Enter 保存。你可以选择输入类型，也可以将此类型保留为 “id”。你应该会看到类似图 2-7 的内容。

- 4. 你可能已经注意到，你尚未告诉你的出口需要关联哪个按钮。为此，你使用检查器（图 2-8 中最右侧的窗口）在 AppDelegate 类的出口与窗口上的实际按钮之间创建连接。首先从主 Interface Builder 窗口（从左数第三个窗口）中选择 AppDelegate。然后，在检查器中选择 Connections 选项卡（带有白色箭头的蓝色图标的选项卡）。你的出口将在此显示；然后你需要从检查器的出口单击并拖动（以创建连接）到窗口上的实际按钮。图 2-8 展示了此过程。

现在你已创建此连接，出口已设置并可在代码中使用。参见本章后面的“使用 Interface Builder 的 Hello World”部分，了解其工作原理。

![](img/8b5a616556444d23bb432b7d662a9d57_52_1.png)

FIGURE 2-7

![](img/8b5a616556444d23bb432b7d662a9d57_53_0.png)

FIGURE 2-8

### 设置动作

当发生某个事件时，_动作_ 就是发出的一条消息。这与 .NET 中的事件概念非常相似。MonoTouch 所做的是将这些动作作为强类型分部方法从触发事件的控件中公开。你可以在下一部分中阅读更多相关内容。

动作的设置方式与出口的设置类似，即使用库类部分创建新动作，然后将此动作连接到按钮上的方法。

- 1. 就像创建出口时所做的那样，你创建一个新动作并为其命名。
- 2. 同样，以与出口相同的方式操作，你选择 Actions 选项卡并单击 + 按钮来添加新动作。你应该将此动作命名为 buttonPressed 以与示例图片保持一致。Interface Builder 会自动在方法末尾添加一个冒号。这用于表示该方法是 Objective-C 中的方法，但在使用 MonoTouch 时保留它也无害。
- 3. 你应该会在 AppDelegate 检查器 Connections 选项卡中注意到一个名为 Received Actions 的新部分，其中包含新动作。将此新动作单击并拖动到按钮上。这次，当你释放时，你应该会注意到按钮上弹出一个可用动作列表。有关示例，请参见图 2-9。

你可能希望与按钮关联的动作是 TouchUpInside 方法。这意味着用户触摸了按钮并刚刚松开。

![](img/8b5a616556444d23bb432b7d662a9d57_54_0.png)

FIGURE 2-9

在 Interface Builder 中关联动作只需这些步骤。参见下一部分，了解如何使用此动作。

### 使用 Interface Builder 的 Hello World

现在你已很好地了解出口和动作的相关内容，本部分展示了如何在 MonoTouch 中使用这些出口和动作来做一些简单的事情，例如当有人单击按钮时更改按钮文本。如果你未阅读出口和动作部分，我建议你先阅读，因为本部分解释了如何在 MonoTouch 中使用它们。

一旦你保存了先前创建的 MainWindow.xib 文件，打开 MainWindow.xib.designer.cs 文件并查看自动创建的内容。你的设计器文件应类似于清单 2-1。

#### 清单 2-4: MonoTouch 生成的 AppDelegate 设计器文件

```
[MonoTouch.Foundation.Register("AppDelegate")]
public partial class AppDelegate {
	private MonoTouch.UIKit.UIWindow __mt_window;
	private MonoTouch.UIKit.UIButton __mt_myButton;
	#pragma warning disable 0169
	[MonoTouch.Foundation.Export("buttonPressed:")]
	partial void buttonPressed (MonoTouch.UIKit.UIButton sender);
	[MonoTouch.Foundation.Connect ("window")]
	private MonoTouch.UIKit.UIWindow window {
		get {
			this.__mt_window =
				((MonoTouch.UIKit.UIWindow)(this.GetNativeField("window")));
			return this.__mt_window;
		}
		set {
			this.__mt_window = value;
			this.SetNativeField("window", value);
		}
	}
	[MonoTouch.Foundation.Connect ("myButton")]
	private MonoTouch.UIKit.UIButton myButton {
		get {
			this.__mt_myButton =
				((MonoTouch.UIKit.UIButton)(this.GetNativeField("myButton")));
			return this.__mt_myButton;
		}
		set {
			this.__mt_myButton = value;
			this.SetNativeField("myButton", value);
		}
	}
}
```

> 不应编辑设计器文件，因为每次在 Interface Builder 中编辑 .xib 时，此文件都会自动生成。

从这个设计器文件可以看出，它创建了一个分部类，与 Main.cs 文件中的 AppDelegate 类配合使用。你还可以看到有一个名为 buttonPressed 的分部方法，它表示你创建的动作。你还有一个名为 myButton 的实例变量，它表示你为按钮创建的出口。

如果你转到 Main.cs 文件中另一个分部 AppDelegate 类所在的位置，就可以开始针对 myButton 变量编写代码。由于你知道它是 UIButton 类型，因此可以获得完整的 IntelliSense。因为你是通过 Interface Builder 添加按钮的，所以不需要添加任何额外代码来初始化按钮——这会自动完成。

要捕获按钮被按下的事实，你需要创建一个分部 buttonPressed 方法，并通过运行自己的代码来处理该动作。对于此示例，只需使用 SetTitle 方法将按钮文本更改为 Clicked，其中传入按钮标题和应显示的控件状态——此示例中只需使用 Normal。你的 Main.cs 应最终类似于清单 2-2。

#### 清单 2-2: 使用 Interface Builder 控件

```
// The name AppDelegate is referenced in the MainWindow.xib file.
public partial class AppDelegate : UIApplicationDelegate
{
    public override bool FinishedLaunching (UIApplication app,
        NSDictionary options)
    {
        // If you have defined a view, add it here:
        // window.AddSubview (navigationController.View);

        window.MakeKeyAndVisible ();
    }
    return true;
}

partial void buttonPressed (UIButton sender)
{
    myButton.SetTitle("Clicked", UIControlState.Normal);
}

// This method is required in iPhone OS 3.0
public override void OnActivated (UIApplication application)
{
}
}
```

要运行代码，你可以单击 MonoDevelop 中的齿轮图标（如图 2-10 所示）。键盘快捷键爱好者可以使用 Alt+Cmd+Enter 执行相同操作。这将编译你的应用程序，自动打开 iPhone 模拟器，将你的应用程序安装到模拟器中，并启动你的应用程序。

![](img/8b5a616556444d23bb432b7d662a9d57_56_0.png)

如果一切顺利，你应该会看到类似图 2-11 的屏幕。当你单击按钮时，文本应更改为 Clicked，应用程序最终将类似图 2-12 的样子。

![](img/8b5a616556444d23bb432b7d662a9d57_57_0.png)

![](img/8b5a616556444d23bb432b7d662a9d57_57_1.png)

### 纯代码中的 Hello World

因为使用 Interface Builder 开发完全是可选的，本部分展示了如何使用代码构建与前一部分相同的应用程序。

要开始，你再次创建一个新的 iPhone 窗口式项目。这会自动创建 MainWindow.xib 和设计器文件，但这次你不会使用它们。相反，你将在 FinishedLaunching 方法中编写所有代码。

> > 如果 FinishedLaunching 方法在 10 秒内未返回，iPhone OS 会终止你的应用程序。管理此问题的最佳方法是创建一个作为主窗口子视图的新视图，并将要执行的任何任务添加到该视图中，而不是直接添加到 FinishedLaunching 方法中。由于这是一个简单示例，这无关紧要。





首先，在屏幕上创建一个新按钮。为此，你只需通过调用 UIButton 类上的静态方法 FromType 来创建按钮的新实例。使用 UIButtonType 枚举中的 RoundedRect 按钮类型，以便它与你在上一个示例中使用的按钮匹配。

由于按钮是以编程方式创建的，因此其在 UIWindow 中的位置也必须以编程方式设置。为此，你需要设置按钮的 Frame。你可以创建一个新的 System.Drawing.RectangleF 并将其传递给按钮的 Frame 属性。为了使示例更加一致，你还希望使用 SetTitle 方法将按钮的初始文本设置为 My Button。

如果你决定立即运行代码，你实际上根本看不到按钮被显示出来。这是因为你需要将其添加到窗口中。你可以通过在窗口上调用 AddSubview 并传入你刚刚创建的按钮来简单地完成此操作。以编程方式添加按钮的代码应该如清单 2-3 所示，并且应位于 FinishedLaunching 方法中。

```
LISTING 2-3: Adding a button programmatically

var button = UIButton.FromType(UIButtonType.RoundedRect);
var frame = new System.Drawing.RectangleF(35f, 30f, 250f, 40f);
button.Frame = frame;
button.SetTitle("My Button", UIControlState.Normal);
window.AddSubview(button);
```

现在运行应用时，按钮会出现，但当有人单击按钮时，什么也不会发生。这时你需要处理 TouchUpInside 事件。幸运的是，你不需要深入研究任何操作即可使其工作；你可以像在 .NET 中一样简单地处理该事件。按钮实例公开了你之前使用 Interface Builder 时看到的按钮可用的所有事件。当你为 TouchUpInside 添加事件时，你的代码应该类似于清单 2-4。显然，这取决于你如何实现该事件，但无论以何种方式，你都应该得到相同的结果。此示例使用 lambda 来创建匿名委托。

```
LISTING 2-4: Adding a touch event to a button programmatically

var button = UIButton.FromType(UIButtonType.RoundedRect);
var frame = new System.Drawing.RectangleF(35f, 30f, 250f, 40f);
button.Frame = frame;
button.SetTitle("My Button", UIControlState.Normal);
button.TouchUpInside += (sender, e) => {
    button.SetTitle("Clicked", UIControlState.Normal);
};
window.AddSubview(button);
```

相比之下，你会发现使用 Interface Builder 需要编写的代码非常少。然而，你可以看到，使用代码创建新对象比让 .xib 文件为你完成此操作要明确得多。

### 调试

MonoTouch 支持在 iPhone 模拟器和设备上进行调试。正如你所料，调试过程与通过 Visual Studio 进行调试非常相似，并支持使用断点、捕获点、检查、监视、即时/表达式求值器、调用堆栈和逐行执行代码进行调试。

#### 在模拟器上

你可能注意到 MonoDevelop 中“运行”齿轮旁边有一个类似的图标；不过，这个图标上方带有一个绿色的错误图标（参见图 2-13）。这是你用于以调试模式运行应用程序的图标。如果你想使用键盘来执行此操作，可以按 Cmd+Enter。

![](img/8b5a616556444d23bb432b7d662a9d57_59_0.png)

你在 MonoDevelop 中设置断点的方式与在 Visual Studio 中相同——即单击要调试的行左侧。当应用程序运行时，它会命中断点并将该行高亮显示为黄色。然后，你可以像在调试时所期望的那样，将鼠标悬停在变量上以检查单个属性。你可以在图 2-14 中看到这一点。

![](img/8b5a616556444d23bb432b7d662a9d57_59_1.png)

#### 在设备上

在设备上调试与在模拟器上调试类似。当你在 MonoDevelop 中选择 Debug|iPhone 配置文件（如图 2-15 所示）时，只会剩下可点击的调试图标。当你点击此图标时，应用程序会以调试模式编译并上传到已插入的设备。它会弹出一个调试窗口（如图 2-16 所示），指示设备应指向的 IP 地址和端口。这是因为你将通过 Wi-Fi 调试设备，因此你需要确保设备与你的计算机在同一网络上。

![](img/8b5a616556444d23bb432b7d662a9d57_60_0.png)

图 2-15

![](img/8b5a616556444d23bb432b7d662a9d57_60_1.png)

图 2-16

启用调试的应用程序在配置中具有额外的启用设置。你可以通过点击“设置”然后点击你的应用程序名称来查看这些设置。你应该会看到类似图 2-17 的屏幕。你需要确保计算机上调试窗口中弹出的 IP 地址与设备调试设置中显示的 IP 地址匹配。

![](img/8b5a616556444d23bb432b7d662a9d57_60_2.png)

图 2-17

当应用程序处于调试模式时，设备可能会振动。这是 MonoTouch 告诉你存在问题的一种方式，具体问题取决于你收到的振动次数：

- 一次振动：应用程序无法连接到正在等待设备连接的计算机。
- 两次振动：应用程序无法解析配置的主机地址。
- 三次振动：无法设置标准流（stdout 和 stderr）。

> 若要在设备上启用调试，你需要安装完整版的 MonoTouch 和正确的证书。有关更多信息，请参见本章后面的“部署你的应用程序”。

### 了解链接器

由于你无法在 iPhone 上重复使用库，因此每次将 MonoTouch 应用程序的某个版本放到设备或 App Store 上时，你也在安装 Mono 框架。你可能认为，为每个应用程序在设备上拥有相同的 Mono 框架是一种浪费，如果情况真是这样，那确实如此。MonoTouch 实际上使用一个链接器工具来遍历 Mono 框架程序集并删除应用程序中未使用的代码。这意味着每个应用程序都使用其自己独特的精简版 Mono 框架，因此当新版本的 MonoTouch 发布时，你不需要升级每个使用 MonoTouch 的应用程序来支持最新版本或测试可能出现的任何回归问题。每个应用程序将继续运行其自己的框架版本。

链接器还有助于减小应用程序的大小，这在移动设备上尤为重要。如果你的应用程序小于 20 兆字节，Apple 允许你通过 Edge/3G 下载它；如果应用程序超过此限制，则需要连接到 WiFi 才能下载该应用程序。因为如果你在应用程序中未使用整个基类库和 Mono 框架的核心组件，就不会在应用程序中使用未使用的代码占用空间。

链接器已集成到 MonoTouch 和 MonoDevelop 中，因此启用它无需额外工作。默认情况下，MonoDevelop 会将 iPhone 模拟器配置文件（Debug|iPhone Simulator 和 Release|iPhone Simulator）设置为不使用链接器，而对于设备配置文件（Debug|iPhone 和 Release|iPhone），它会选择“仅链接 SDK 程序集”配置。这意味着链接器会遍历 SDK 并删除未使用的代码，但不会链接你创建的程序集。另一种配置是“链接所有程序集”，它会遍历 SDK 和你创建的程序集。如果代码中未静态调用涉及 Web 服务、反射或序列化的代码，这通常会导致问题。你可能希望在可能被链接器删除的成员上使用 [Preserve] 特性，或在定义这些成员的类型上使用 [Preserve (AllMembers=true)]。

### 部署你的应用程序

你已完成 Hello World 应用程序，现在是时候通过将应用程序部署到 iPhone 来向世界展示该应用程序有多棒（或者 MonoTouch 有多棒）了。请按照以下步骤，以便将应用程序上传到设备：

1. 你需要成为 Apple iPhone 开发者计划的成员。撰写本文时，该计划的费用为每年 99 美元。注册位置可以在本节末尾的项目符号列表中找到。

2. 请求并安装通过 iPhone 开发者计划成员资格从 Apple 获得的开发者证书。此证书应可见于开发 Mac 的钥匙串访问实用工具中，该实用工具位于 /Applications/Utilities/Keychain Access.app。

3. 请求并安装通过 iPhone 开发者计划成员资格从 Apple 获得的部署证书。此证书应可见于开发 Mac 的钥匙串安全实用工具中。

4. iPhone 必须正确配置。这意味着 iPhone 已启用运行非从 App Store 下载的调试或测试应用程序。幸运的是，Apple 通过其开发者网站提供一个向导实用工具，以帮助设置和配置 iPhone。

5. 一旦开发系统设置完成，MonoDevelop 项目必须设置为在开发者选择部署到设备选项时将应用程序部署到 iPhone。这是通过设置项目选项来完成的。要打开此屏幕，请右键单击 iPhone 项目并选择选项。当项目窗口打开时，选择 iPhone 包签名。默认情况下，它使用找到的第一个开发者证书。参见图 2-18。





![](img/8b5a616556444d23bb432b7d662a9d57_62_0.png)

图 2-18

Apple 为 Mac 开发者提供了几个用于设置密钥和部署的优秀资源。要访问这些资源，您需要成为 Apple iPhone 开发者计划的成员（并且要查看最后两个资源，您需要登录）：

- [iPhone 开发者计划网站](http://developer.apple.com/iphone/program)
- [iPhone 开发者计划的预配置网站](http://developer.apple.com/iphone/manage/overview/index.action)
- [一份详细描述证书流程的 Apple PDF 文档](http://developer.apple.com/iphone/download.action?path=/iphone/iphone_developer_program_user_guide/iphone_developer_program_user_guide_standard_program_v2.5_final.pdf)

### 摘要

本章向您展示了如何设置 MonoTouch 和 MonoDevelop，并表明使用 MonoTouch 非常简单，可以让您相当快速地开始编写 iPhone 应用程序。MonoDevelop 与现有的 Apple 工具集成良好，使用起来与 Visual Studio 很相似，让您能够快速上手开发工具。

## 3

## 规划您的应用界面：探索屏幕控件

### 本章内容

- 创建 iPhone(y) 界面
- 探索界面构建器中的输入与值对象

在本章中，您将学习如何创建应用程序的界面，特别是 iPhone 上的界面与您之前可能创建过的界面有何不同。您还将探索界面构建器对象库中的输入与值对象。

图 3-1 显示了界面构建器中的输入与值对象。我们将在本章后面讨论这些对象。不过，首先，您需要熟悉 iPhone 界面的一般外观及其通常遵循的交互模式。

#### 创建 iPhone 界面和应用程序交互模式

对于 iPhone 应用程序开发来说，用户界面是最重要的方面之一。这是因为对于大多数用户而言，界面即应用程序。设计师和开发人员花费大量时间来决定常见界面元素的外观以及交互应如何进行。幸运的是，MonoTouch 团队已将

![](img/8b5a616556444d23bb432b7d662a9d57_64_0.png)

图 3-1

所有 CocoaTouch 类进行了移植，以便您的应用程序看起来和感觉上就像 CocoaTouch 应用程序一样。除了探索这些类之外，作者还建议您查看 Apple 的人机界面指南；它为开发人员提供了常见问题交互模式的描述。

Apple 在 iPhone SDK 文档中提供了 iPhone OS 的视图控制器编程指南。该文档探讨了用户交互的几种高级设计模式。Apple 已为描述应用程序中给定屏幕或一组屏幕的整体交互风格创建了语义——几乎所有应用程序都实现了可以根据此词汇描述的设计。了解这些常见模式后，您可以根据用户需求规划用户界面。

#### 命令界面

命令界面是指向用户展示一个包含一个或多个按钮的工具栏，这些按钮代表用户可以执行的操作。命令界面通常不使用视图控制器，而是直接将按钮的操作连接到其他对象。您可以向应用程序添加 UIToolbar 来实现命令界面。

如果以下情况属实，命令界面可能适合您的应用程序：

- 您的用户可以执行的操作范围非常小且有限。
- 您正在向用户展示一个可编辑的视图，也许类似于绘图画布，并且您想提供一组工具或操作。
- 您有一个主屏幕，用户从该屏幕执行应用程序的所有操作。

图 3-2 显示了命令界面的示例。

![](img/8b5a616556444d23bb432b7d662a9d57_65_0.png)

图 3-2

#### 单选界面

单选界面展示一组按钮，当用户点击时它们会在视图之间切换。这些按钮显示在窗口底部的标签栏上，每次点击都会切换到不同的视图，而不会在视图之间进行动画过渡。这种类型的界面非常适合显示非层级数据。您可以使用 UITabBar 创建单选界面。

如果以下情况属实，单选界面可能适合您的应用程序：

- 您有一组相关但各异的屏幕。如果您的屏幕在性质上不相关，您应该考虑构建多个应用程序以遵循协作式单任务的概念。
- 您的视图是兄弟视图。也就是说，它们不代表数据层次结构的不同级别，而是对可能重叠也可能不重叠的数据的各种视图。
- 您有一小组紧密相关的功能子集，可以按任何顺序访问。本质上，每个视图都需要一个单独的主视图控制器，因此功能划分应考虑架构。

图 3-3 显示了单选界面的示例。

![](img/8b5a616556444d23bb432b7d662a9d57_66_0.png)

#### 导航界面

导航界面显示对象的层次结构。用户点击控件以移动到更具体的层级。UINavigationController 类通常用于导航 UIViewController 实例的层次结构。在视图之间切换时，会将更具体的视图从右侧动画显示出来，而不太具体的视图则向左移出。沿层次结构向上移动时，会以相反方向动画显示视图。

如果您有一组希望允许用户遍历的层级数据或功能，导航界面可能适合您的应用程序。如果您的数据符合任何树状数据结构，导航界面可能很合适，并遵循 Apple 作为 Cocoa Touch 平台一部分建立的标准。

![](img/8b5a616556444d23bb432b7d662a9d57_67_0.png)

图 3-4 显示了导航界面的示例。

#### 模态界面

模态界面在视图之上显示一个补充视图。这在显示次要屏幕（例如编辑屏幕）时最有用。模态界面与导航界面类似，因为它们会在视图之间动画过渡。导航界面通过水平动画在 UIViewController 堆栈之间进行过渡。模态界面的不同之处在于，它们通过垂直动画将新视图过渡到堆栈顶部。模态界面的一个绝佳示例是 UITableView，它与许多不同类型的界面混合在一起。

如果您需要提供以下内容，模态界面可能适合您的应用程序：

- 用于分多个步骤处理数据的工作流。
- 用于屏幕视图的可编辑界面。
- 一组次要功能，用户可以在保持当前视图上下文的同时选择性地参与。例如，如果您想触发相机拍照或从通讯录中选择联系人，然后将结果数据提供给当前视图，可以使用模态界面。

图 3-5 显示了模态界面的示例。

#### 组合界面

您应始终牢记，单选、导航和模态界面不必相互排斥。事实上，各种类型的界面通常被组合在一起，为用户提供一个展示多组层级数据以供导航的界面。如果您熟悉任何流行的应用程序，您会发现组合界面的使用非常普遍。导航和模态界面很容易组合，以创建一个可以在多个层级数据集之一中导航的应用程序。您可以通过屏幕底部的标签栏来识别模态-导航界面，该标签栏在屏幕顶部的表格视图之间切换。

如果以下情况属实，组合界面可能适合您的应用程序：

- 您有复杂的数据或功能，使用不同的用户界面会有所帮助。
- 您的用户将使用针对同一数据集的不同模式与您的应用程序进行交互。





![](img/8b5a616556444d23bb432b7d662a9d57_68_0.png)

图 3-6 展示了组合界面的示例。

![](img/8b5a616556444d23bb432b7d662a9d57_68_1.png)

### UILABEL

现在你已经了解 iPhone 应用程序常用的交互模式，准备好熟悉 Interface Builder 中作为 Input & Value 对象提供的控件了。本章从库中最基本的控件开始介绍：UILabel。UILabel 表示一个只读文本视图。UILabel 可以包含不同数量的文本，并可能根据边界矩形的大小和你设置的属性来收缩、换行或截断文本。通过其属性，你可以控制标签中文本的字体、文本颜色、对齐方式、高亮显示和阴影。具体步骤如下：

- 1. 打开 Interface Builder。
- 2. 导航到 Input & Value 对象，并选择一个 UILabel。将其拖动到你的窗口/视图中并放置。
- 3. 为此 UILabel 创建一个 outlet，以便你可以从代码中访问此对象。

在 UILabel 中你将最频繁使用的成员如下：

- Text: 标签要显示的实际文本。
- TextAlignment: 使用 UITextAlignment 枚举选择 Left、Center 或 Right。
- TextColor: 分配一个命名颜色（例如 UIColor.Blue）或系统颜色（例如 UIColor.DarkTextColor），或使用 from 方法来使用任何其他颜色。
- Font: 设置文本的字体类型和大小。
- Lines: 用于渲染文本的最大行数。

图 3-7 显示了 Interface Builder 中的 UILabel 选项。

![](img/8b5a616556444d23bb432b7d662a9d57_69_0.png)

### 图 3-7

你不仅可以在 Interface Builder 内设置这些属性，还可以在代码中设置它们。UILabel 用于显示只读信息，没有任何事件来响应点击或触摸事件。这是一个非常静态的控件，最可能作为其他控件的子视图用于显示你的数据。以下是在代码中使用这些基本属性的示例：

```
// UILabel outlet is named Label
Label.Font = UIFont.FromName("Times New Roman", 17f);
Label.TextAlignment = UITextAlignment.Left;
Label.TextColor = UIColor.Red;
Label.Lines = 3;
Label.Text = "It's a UILabel from inside code with MonoTouch";
```

### UIBUTTON

UIButton 是你用来收集用户触摸输入的控件。UIButton 的用例很像网页或 Windows Forms 应用程序中的按钮，你希望用户执行某个操作。UIButton 类可以通过显示属性或专用绘图代码进行自定义。在讨论这些之前，你应该了解 Interface Builder 中的一些基本属性：

- Title: 按钮上显示的实际文本。
- Image: 按钮上显示的图像。
- Background: 用作按钮背景的图像。
- TextColor: 分配一个命名颜色（例如 UIColor.Blue）或系统颜色（例如 UIColor.DarkTextColor），或使用 From 方法来使用任何其他颜色。
- Shadow: 分配一个命名颜色（例如 UIColor.Blue）或系统颜色（例如 UIColor.DarkTextColor），或使用 From 方法来使用任何其他颜色。

图 3-8 显示了 Interface Builder 中的 UIButton 选项。

每个属性都可以针对 UIButton 的不同状态进行设置；这些状态在 UIControlState 枚举中定义，可选择 Normal、Selected、Highlighted 或 Disabled。在 Interface Builder 中，你可以选择这些状态并相应地设置属性；在代码中，你将为相应的属性使用 SetXxx 方法。

你可以创建多种类型的按钮：

- UIButtonTypeCustom: 没有按钮样式。相反，应定义自定义 drawRect: 方法。
- UIButtonTypeRoundedRect: 一个带有圆角和居中标题的矩形按钮。用于所有通用按钮。
- UIButtonTypeDetailDisclosure: 一个带有居中箭头 (>) 的圆形按钮。用于显示关联对象或记录的详细信息。
- UIButtonTypeInfoLight: 一个浅色的圆形按钮，带有斜体小写 "i" 字符。用于翻转视图以显示设置或其他信息。
- UIButtonTypeInfoDark: 一个深色的圆形按钮，带有斜体小写 "i" 字符。用于翻转视图以显示设置或其他信息。
- UIButtonTypeContactAdd: 一个带有圆角和居中标题的矩形按钮。用于显示联系人列表或添加新联系人的表单。

以下是设置一些 UIButton 属性并响应点击事件（对于 UIButton 来说是 TouchUpInside 事件）的示例：

```
// UIButton outlet is named button
UIImage bgImage = UIImage.FromFile("buttonBackground.png");
button.SetBackgroundImage(bgImage, UIControlState.Normal);
button.SetTitle("Click Me", UIControlState.Normal);
button.SetTitleColor(UIColor.White, UIControlState.Normal);
button.TouchUpInside += delegate(object sender, EventArgs e) {
    Label.Text = "Button Was Clicked!";
    Label.TextColor = UIColor.Brown;
};
```

![](img/8b5a616556444d23bb432b7d662a9d57_70_0.png)

### UITEXTFIELD

UITextField 类为你提供单行编辑功能，并内置支持编辑密码或其他敏感数据等安全数据。当用户点击文本字段时，键盘会出现；当用户在键盘上点击 Return 时，键盘会消失，文本字段可以以应用程序特定的方式处理输入。UITextField 支持覆盖视图以显示其他信息，例如书签图标。UITextField 还提供一个清除文本控件，用户点击它可以擦除文本字段的内容。通过 UITextField 的属性，你可以控制文本的字体、样式、颜色和对齐方式。

以下是 UITextField 类的一些属性：

- Text: 文本框显示的实际文本。
- Placeholder: 用户未输入实际文本时显示的文本。你可以将其作为视觉提示，告知用户你期望什么数据。
- TextAlignment: 使用 UITextAlignment 枚举选择 Left、Center 或 Right。
- TextColor: 分配一个命名颜色（例如 UIColor.Blue）或系统颜色（例如 UIColor.DarkTextColor），或使用 From 方法来使用任何其他颜色。
- SecureTextEntry: 确定是否使用掩码来隐藏显示的文本。
- AutocapitalizationType: 确定何时自动使用 Shift 键（例如，开始输入和新句子时）。默认值为 None。
- AutocorrectionType: 显示输入期间是否启用自动更正。默认值为启用更正。
- ReturnKeyType: 请注意，UITextView 不支持与 UITextField 相同的 Done 编辑行为。
- KeyboardType: 允许控件显示适合你期望的数据类型的键盘，例如纯文本、电子邮件地址或数值数据。

使用这些属性的代码如下所示：

```
// UITextField outlet is named TextField
TextField.Font = UIFont.FromName("Times New Roman", 17f);
TextField.TextAlignment = UITextAlignment.Left;
TextField.TextColor = UIColor.Black;
TextField.SecureTextEntry = false;
```

图 3-9 显示了 Interface Builder 中的 UITextField 选项。

如前所述，当用户点击文本字段时，UITextField 会做出响应，键盘会出现；当用户在键盘上点击 Return 时，键盘会消失。但是，应该注意的是，如果 UITextField 出现在模态键盘视图出现位置的下方，除非你滚动视图将 UITextField 移动到可视区域，否则 UITextField 本身会被隐藏。也就是说，通常的公认做法是 UITextField 不应在 UITableView 之外使用。当你在 UITableView 内使用 UITextField 时，UITableView 会完成所有繁重的工作，以确保 UITextField 处于用户可见的位置。

### UISWITCH

UISwitch 是一个相当简单的控件，用于显示一个元素并向用户显示给定值的布尔状态。点击该控件会切换状态。除非子类化并基于 UISwitch 创建自己的控件，否则你只能在控件上显示 On 或 Off。UISwitch 的属性也非常少；你最可能使用的是 State 属性，它告诉你它是表示 On 还是 Off。

图 3-10 显示了 Interface Builder 中的 UISwitch 选项。

![](img/8b5a616556444d23bb432b7d662a9d57_72_0.png)

![](img/8b5a616556444d23bb432b7d662a9d57_72_1.png)





### UISlider

UISlider 显示一条水平条，称为轨道，表示有限范围的值。当前值由指示器（或拇指）的位置显示。用户通过沿轨道滑动拇指来选择值。您可以自定义轨道和拇指的外观：

- MinValue：控件将显示的最小值。
- MaxValue：控件将显示的最大值。
- MinValueImage：包含绘制在滑块一侧、表示最小值的图像。
- MaxValueImage：包含绘制在滑块一侧、表示最大值的图像。

图 3-11 显示了 Interface Builder 中的 UISlider 选项。

以下显示了使用这些属性并在值更新时创建委托的代码：

```swift
// UISlider outlet is named slider
slider.MinValue = 0.0f;
slider.MaxValue = 10.0f;
slider.SetValue(10.0f, false);
slider.ValueChanged += delegate(object sender, EventArgs e) {
    Console.WriteLine("New Value: " + slider.Value);
};
```

### UIActivityIndicatorView

UIActivityIndicatorView 显示一个元素，用于对持续时间未知的任务或进程的进度提供用户反馈（若要显示持续时间已知的任务的进度，请改用 UIProgressView）。只要任务或进程继续，活动指示器就会旋转。用户不会与活动指示器进行交互。以下是与 UIActivityIndicatorView 最常用的属性列表。

- HidesWhenStopped：一个布尔值，用于确定控件在未动画时是否显示。
- ActivityIndicatorViewStyle：使用 UIActivityIndicatorViewStyle 枚举选择 Gray、White 或 WhiteLarge。

图 3-12 显示了 Interface Builder 中的 UIActivityIndicatorView 选项。

以下代码使用这些属性来启动和停止动画：

```swift
// UIActivityIndicatorView outlet is named activity
activity.ActivityIndicatorViewStyle = UIActivityIndicatorViewStyle.WhiteLarge;
activity.HidesWhenStopped = true;
activity.StartAnimating();
// Do Something
activity.StopAnimating();
```

### UISegmentedControl

UISegmentedControl 提供一个紧凑的、持久的按钮分组，用于在视图之间切换。根据移动 HIG，分段控件应通过交换视图或以其他适当方式更新 UI 来向用户提供反馈。反馈应立即发生，避免动画效果。话虽如此，然而，您可以使用分段控件进行更复杂的视图管理也是可以想象的。它显示一个由多个段组成的元素，每个段都充当一个独立的按钮。每个段可以显示文本或图像，但不能同时显示两者。UISegmentedControl 确保每个段的宽度与段的总数成比例，除非您设置特定宽度。

- NumberOfSegments：这是代码内的只读属性；但使用 Interface Builder 时，您可以使用它来设置要显示的段数。

- ControlStyle：使用 UISegmentedControlStyle 枚举选择 Plain、Bordered 或 Bar。

图 3-13 显示了 Interface Builder 中的 UISegmentedControl 选项。

![](img/8b5a616556444d23bb432b7d662a9d57_74_0.png)
![](img/8b5a616556444d23bb432b7d662a9d57_74_1.png)
![](img/8b5a616556444d23bb432b7d662a9d57_74_2.png)

图 3-11
图 3-12
图 3-13

以下代码使用这些属性和委托来响应值的更改：

```csharp
// UISegmentedControl outlet is named segmentedControl
segmentedControl.InsertSegment("First", 0, false);
segmentedControl.InsertSegment("Second", 1, false);
segmentedControl.InsertSegment("Third", 2, false);
segmentedControl.SelectedSegment = 0;
segmentedControl.ControlStyle = UISegmentedControlStyle.Plain;

segmentedControl.ValueChanged += delegate ()
{
    if (segmentedControl.SelectedSegment == 0)
    Console.WriteLine("First Selected");
    // Show Your View

    else if (segmentedControl.SelectedSegment == 1)
    Console.WriteLine("Second Selected");
    // Show Your View

    else if (segmentedControl.SelectedSegment == 2)
    Console.WriteLine("Third Selected");
    // Show Your View
};
```

### UIPageControl

UIPageControl 通过为每个打开的页面显示一个点来指示应用程序中打开的页面数量。与当前查看的页面对应的点会被高亮显示。UIPageControl 支持通过在用户点击当前高亮点左侧或右侧时向委托发送事件来进行导航。此控件通常与 UIScrollView 一起使用。（UIScrollView 在第 4 章中介绍。）

图 3-14 显示了 Interface Builder 中的 UIPageControl 选项。

## Summary

本章介绍了 Apple 建议的各种界面模式：

- 命令界面最适合用于功能有限的情况。
- 单选界面使用 UITabBar 来提供对相关视图的访问。
- 导航界面使用 UINavigationController 来提供您希望用户遍历的层次结构数据或功能。

![](img/8b5a616556444d23bb432b7d662a9d57_75_0.png)

- 模态界面使用 UIViewController 来提供一组次要功能，用户可以在保持当前视图上下文的同时选择性地使用这些功能。

- 组合界面适用于您拥有复杂数据或功能，并且可以从使用不同用户界面中受益的情况。

您还了解了 Interface Builder 对象库中的输入和值对象，这为您将用于创建用户界面的一些控件提供了很好的介绍。本章结合第 4 章应能为您提供构建出色 UI 所需的所有工具，使用 MonoTouch。

## Data Controls

### 本章包含什么？

- 了解窗口、视图和控制器
- 显示数据和编辑控件
- 使用工具栏
- 使用标签页进行导航

Interface Builder 对象库将 Cocoa Touch 控件分为四组：控制器；数据视图；输入和值；以及窗口、视图和栏。输入和值对象在第 3 章中介绍，表格、地图和图像相关控件等其他一些对象出现在第 6、7 和 10 章中。

以下是您将在本章中了解的其余类：

- 控制器
  - UIViewController
  - UINavigationController
  - UITabBarController
  - UIToolbarController

- 数据视图
  - UIWebView
  - UITextView
  - UIScrollView
  - UIPickerView
  - UIDatePicker

- 窗口、视图和栏
  - UIWindow
  - UIView
  - UINavigationBar
  - UINavigationItem
  - UIToolbar
  - UIBarButtonItem
  - UITabBar
  - UITabBarItem

图 4-1 显示了这些类在 Interface Builder 中的显示方式，因此您知道在哪里可以找到它们。

![](img/8b5a616556444d23bb432b7d662a9d57_79_0.png)

### Windows and Views

窗口和视图构成了所有 iPhone OS 应用程序的基础。它们是布局系统的基础，并捕获和处理用户输入。iPhone OS 中的 UIWindow 类相对简单，不需要大量自定义，而 UIView 及其子类构成了用户界面每个部分的基础。

### UIWindow

iPhone OS 应用程序通常只有一个窗口——它提供了显示其余用户界面的背景。与桌面操作系统中的窗口不同，`UIWindow` 类没有“chrome”（无标题栏；无调整大小句柄；无边框；无最小化、最大化或关闭按钮）并且必须始终填充整个屏幕。唯一的装饰是窗口顶部的状态栏，您可以选择显示或隐藏它。

当您在 MonoDevelop 中创建新应用程序解决方案时，它会自动将 `MainWindow.xib` 添加到您的项目中，其中包含名为 `window` 的 `UIWindow` 实例。它还添加了 `AppDelegate.FinishedLaunching` 方法，其中包含行 `window.MakeKeyAndVisible()`，用于显示窗口。

可以直接在代码中创建窗口。清单 4-1 显示了最简单的 MonoTouch 应用程序，不需要任何 Interface Builder 文件即可在屏幕上显示一些文本。本书中的大多数示例 _确实_ 使用 Interface Builder，但值得记住的是，您始终可以通过在代码中构建 `UIView` 对象来实现相同的效果。

![](img/8b5a616556444d23bb432b7d662a9d57_80_0.png)

```csharp
// Listing 4-1: Creating UIWindow in code (Window01/AppController.cs)
using System;
using MonoTouch.Foundation;
using MonoTouch.UIKit;
namespace Window01
{
	[Register("AppController")]
	public class AppController : UIApplicationDelegate
	{
		UIWindow window;
		public override void FinishedLaunching (UIApplication app)
		{
			window = new UIWindow (UIScreen.MainScreen.Bounds)
			{
				new UILabel (new System.Drawing.RectangleF (50,150,230,100))
				{
					Text = "Hello world"
				};
				window.MakeKeyAndVisible();
			};
		}
	}
	class HelloWorld
	{
		static void Main (string[] args)
		{
			UIApplication.Main (args, null, "AppController");
		}
	}
}
```

UIWindow 应始终填充整个屏幕，因此使用 `UIScreen.MainScreen.Bounds` 来调整窗口大小。





### UIView

Although not an exact parallel, the `UIView` class has some similar characteristics to the User Control concept in ASP.NET, WinForms, and WPF.

`UIView` is the base class of every other control in the UIKit framework — it is responsible for both rendering content to the screen and responding to touch events within its bounds. A `UIView` can also contain other `UIView` instances — which are referred to as sub-views — as in a deep hierarchy as required. The parent (or supervisor) manages its sub-views’ sizes and positions and may also respond to events that are not handled by a sub-view.

In *very simple* applications (such as many of the control-specific examples in this book) a `UIView` (or subclass) may be added directly to the `window` for display and user interaction. Most applications require more complex view handling, which is done by `UIViewController`s such as the `UINavigationController` covered in this chapter and the `UITabBarViewController` covered in Chapter 6. `UIViewController` orchestrates all the different views in your application: showing and hiding them as appropriate and resizing them when the device’s orientation changes.

As mentioned previously, an application should have only one `UIWindow`; the remainder of the views you add to your project will be a `UIView`, a `UIViewController`, or one of their subclasses. The key members to know on `UIView` are:

- **Bounds**: Location and size of the view in the view’s coordinate system within its frame rectangle; that is, the default origin is (0, 0) at the top left of the screen.
- **Frame**: Position and size of the view in the coordinate system of its containing supervisor.
- `UIView(frame:)`: Constructor for `UIView` that requires a `RectangleF` to set its size.
- `AddSubview`: Adds the supplied `UIView` instance as a sub-view to the current view. The new view is displayed on top of any existing sub-views and is positioned according to its `Frame` or `Bounds` property.

> The `Bounds` and `Frame` properties are of type `System.Drawing.RectangleF` in MonoTouch, not `CGRect` from the CoreGraphics framework (which is what the underlying Objective-C methods accept). This is one of many examples where MonoTouch makes iPhone development more familiar to .NET developers by using familiar classes wherever possible.

### DATA VIEW CONTROLS

The Interface Builder Data Views library category contains a number of different types of views, including some important classes that deserve their own chapters: `UITableView` (Chapter 6), `UIMapView` (Chapter 8), and `UIImageView`, which is covered in Chapter 10. The rest are discussed in this section.

### UIWebView

The `UIWebView` control allows you to embed web content in your application: Internet-based web sites, HTML files distributed in your application, or dynamically generated HTML strings. It is a very similar concept to the .NET WebBrowser control in Windows Forms and WPF, and for all intents and purposes is like having an instance of Safari inside your application.

#### Web-based Content

The most obvious use of the UIWebView is to display a web page in your application. There aren't many members on the control; the main ones are:

- LoadRequest(): This method passes a URL (in an NSUrlRequest object) to load that address from the Internet. In the following example this method is called from the Go button.
- ScalesPageToFit: This property controls whether the content is automatically scaled to fit (with zooming allowed) or whether it is forced to always be displayed “actual size.” The default is false, which means web pages aren’t scaled down for you. Users familiar with Mobile Safari will expect to be able to zoom in and out of web pages, so for web content you should usually set this to true, or check the Scales Page To Fit option in Interface Builder.
- LoadStarted: This event is triggered whenever new content is loaded by the web browser. The following example shows the Network Activity animation to give some visual feedback that something is happening.
- LoadFinished: This event is triggered when content has finished loading (the entire page and all its content, including images and scripts). Useful to hide the Network Activity animation.
- LoadError: This event is triggered when a page cannot be loaded. The following example stops the Network Activity animation and displays the error message to the user. In a real application you might filter out some of these errors or display a more user-friendly message.

To demonstrate loading a web page, one sample in this chapter's download — WebView01 — has three controls placed on a window in Interface Builder: UIWebView, UITextField, and a UIButton. This code added to FinishedLaunching() makes it work:

![](img/8b5a616556444d23bb432b7d662a9d57_82_0.png)

```
{
GoButton.TouchUpInside += delegate
{
WebBrowser.LoadRequest(new NSUrlRequest(new NSUrl(UrlInput.Text)));
};
WebBrowser.LoadStarted += delegate
{
UIApplication.SharedApplication.NetworkActivityIndicatorVisible = true;
};
WebBrowser.LoadFinished += delegate
{
UIApplication.SharedApplication.NetworkActivityIndicatorVisible = false;
};
WebBrowser.LoadError += delegate(object sender, UIWebErrorArgs e)
{
UIApplication.SharedApplication.NetworkActivityIndicatorVisible = false;
using (var alert = new UIAlertView("WebView Error",
e.Error.LocalizedDescription, null, "OK", null))
alert.Show();
};
};
```

The result is shown in Figure 4-2. Try navigating to an invalid URL (for example, http://wrox.co) or testing it with no network connectivity to trigger the LoadError delegate.

> If you read through Apple's documentation for UIWebView you will notice the events such as LoadStarted, LoadFinished, and LoadError are actually methods in another class — UIWebViewDelegate. This is an example of how MonoTouch makes the Objective-C APIs more familiar for .NET developers by exposing delegate methods as events on the object itself (in this case UIWebView).
>
> Although it is possible to subclass and use Delegate classes provided by the iPhone OS, throughout this book we use the MonoTouch events/delegates where they have been provided.

To make this example work more like a real web browser you can use more UIWebView members to implement Back and Forward behavior and keep the address bar in-sync with the displayed web page. Using Interface Builder, add two UIButtons (labeled Back and Forward) that use these members:

- CanGoBack: Whether there is a previous address in the navigation history to show.
- CanGoForward: Whether there is a previously visited address to return to.
- GoBack(:): Show the previous address in the navigation history.
- GoForward(): Return to an address that has previously been visited and “go back” from.

Listing 4-2 shows the code required in FinishedLaunching and provided in the chapter download WebView02. The updated example with Back/Forward buttons is shown in Figure 4-3.

![](img/8b5a616556444d23bb432b7d662a9d57_83_0.png)

FIGURE 4-2

![](img/8b5a616556444d23bb432b7d662a9d57_83_1.png)

FIGURE 4-3

```
LISTING 4-2: Mini Web Browser (WebView02/Main.cs)
GoButton.TouchUpInside += delegate
{
    WebBrowser.LoadRequest(new NSUrlRequest(new NSUrl(UrlInput.Text)));
};
WebBrowser.LoadStarted += delegate
{
    UIApplication.SharedApplication.NetworkActivityIndicatorVisible = true;
    if (!String.IsNullOrEmpty(WebBrowser.Request.Url.AbsoluteString))
        UrlInput.Text = WebBrowser.Request.Url.AbsoluteString;
};
WebBrowser.LoadFinished += delegate
{
    UIApplication.SharedApplication.NetworkActivityIndicatorVisible = false;
    UrlInput.Text = WebBrowser.Request.Url.AbsoluteString;
    BackButton.Enabled = WebBrowser.CanGoBack;
    ForwardButton.Enabled = WebBrowser.CanGoForward;
};
WebBrowser.LoadError += delegate(object sender, UIWebErrorArgs e)
{
    UIApplication.SharedApplication.NetworkActivityIndicatorVisible = false;
    BackButton.Enabled = WebBrowser.CanGoBack;
    ForwardButton.Enabled = WebBrowser.CanGoBack;
    using (var alert = new UIAlertView("WebView Error",
        e.Error.LocalizedDescription, null, "OK", null))
    {
        alert.Show();
    }
};
BackButton.TouchUpInside += delegate
{
    WebBrowser.GoBack();
    UrlInput.Text = WebBrowser.Request.Url.AbsoluteString;
};
ForwardButton.TouchUpInside += delegate
{
    WebBrowser.GoForward();
    UrlInput.Text = WebBrowser.Request.Url.AbsoluteString;
};
```

### Local HTML Content

Another great use of the UIWebView control is to display HTML-formatted text and images. The simplest way to do this is add an HTML file to your project (don't forget to set the Build Action: Content) and load it into a UIWebView control. When you are writing HTML specifically for display on iPhone OS devices it is a good idea to target the exact width of the display and set ScalesPageToFit to false.

```
NSURL localFile = NSUrl.FromFilename ("MyContent.html");
NSUrlRequest request = new NSUrlRequest(localFile);
WebBrowser.LoadRequest(request);
**WebBrowser.ScalesPageToFit = false;**
```





下载 WebView03 的 HTML 源代码片段及其生成的输出如图 4-4 所示。

![](img/8b5a616556444d23bb432b7d662a9d57_85_0.png)

### 图 4-4

使用 HTML 文件仍然存在一些限制。你可能希望在代码中动态生成 HTML，或引用图片和样式表等本地文件。为了让 UIWebView 找到本地文件，需要传入所有文件引用所基于的基目录。

> 你的 MonoTouch 项目中标记为生成操作：内容的任何文件（例如 HTML 和图片）在部署到模拟器或设备时都将成为应用程序包的一部分。你可以使用静态属性 NSBundle.MainBundle.BundlePath 发现完整路径（包括包名称）。
>
> 该位置对于显示嵌入在应用程序中的数据文件很有用；但是，你不应在应用程序包中保存文件。如果你的代码将用户数据保存到文件，则应使用不同的路径，例如 Environment.GetFolderPath (Environment.SpecialFolder.Personal，对应文档文件夹 — 此数据将由 iTunes 备份，如果应用程序升级到较新版本，数据不会丢失。)

下载中的下一个示例 — WebView04 — 演示了如何显示动态生成的 HTML 并在 HTML 中引用本地文件。代码执行以下操作：

- 确定应用程序包位置。
- 在代码中生成 HTML 字符串（打印示例中显示的完整 HTML 字符串已被截断）。
- 创建指向基目录的 NSUrl，并将其连同动态生成的 HTML 字符串一起传递给 UIWebView。以这种方式设置基 URL 会告诉 UIWebView 将该位置添加到 HTML 中的所有相对地址前面，这意味着它随后可以解析应用程序包中的图像位置、样式表，甚至指向其他 HTML 页面的链接。
- 将 ScalesPageToFit 设置为 false，因为动态生成的 HTML 旨在以 iPhone 屏幕上的正常缩放查看，且不应由用户调整大小。

```
baseDir = NSBundle.MainBundle.BundlePath; // .app bundle
string name = "Reader"; // example of custom content
string html = @"<html><head>
<link rel='stylesheet' type='text/css'
href='Styles/default.css' /></head>
<body>Dear " + name + ", possible</i> with
<p>Styled text <b>bold</b>...</p>
<img src='Images/Background.png' height='40'...' /> // truncated
WebBrowser.LoadHtmlString(html, new NSUrl(baseDir, true));
WebBrowser.ScalesPageToFit = false;
```

图 4-5 显示了在屏幕上的效果。

![](img/8b5a616556444d23bb432b7d662a9d57_86_0.png)

### 图 4-5

UIWebView 控件还有一个值得学习的有用功能：能够拦截“导航事件”，并在浏览器打开链接之前或代替打开链接时执行其他行为。ShouldStartLoad 需要一个带有三个参数的委托方法：

- UIWebView：触发导航事件的控件。
- NSURLRequest：用户请求的 URL。
- UIWebViewNavigationType：用户触发的导航类型，如表 4-1 所示。

如果 ShouldStartLoad 返回 true，则允许请求的导航；如果返回 false，则取消导航。你的代码可以执行一些替代操作，例如显示另一个视图或向用户显示警报。

```
WebBrowser.ShouldStartLoad = delegate (UIWebView webView,
NSUrlRequest request, UIWebViewNavigationType navigationType)
{
    if (navigationType == UIWebViewNavigationType.LinkClicked)
    { // open links in Safari rather than in the UIWebView
        UIApplication.SharedApplication.OpenUrl(request.Url);
        return false; // already handled
    }
    return true; // show everything else *in* the UIWebView
}
```

请注意，由于委托必须有返回值，因此应使用等号 (=) 将其分配给 ShouldStartLoad，而不是使用 += 附加。
委托的返回类型必须与其分配的类型匹配（在此示例中，WebBrowser.ShouldStartLoad 是 bool，与委托方法的返回类型匹配）。

你可以从 request 参数中查询目标位置，并使用 navigationType 参数了解请求的导航类型，以便对它们进行不同处理（例如，在 Safari 中打开链接但允许表单提交在 UIWebView 中继续）。navigationType 的可能值如表 4-1 所示。

### 表 4-1: UIWebViewNavigationType

| 值 | 描述 |
|---|---|
| LinkClicked | 已点击链接。 |
| FormSubmitted | 已提交 HTML 表单。 |
| BackForward | 已触发 GoBack() 或 GoForward() 方法。 |
| Reload | 当前显示的内容正在重新加载。 |
| FormResubmitted | 表单已重新提交。 |
| Other | 发生了其他导航操作。 |

### 其他内容

UIWebView 还可以用于显示其他内容。使用与加载本地 HTML 文件相同的 C# 代码，你可以显示：

- 你的应用程序可能包含或从 Internet 下载的 PDF 文档
- 图片（你也可以使用 UIImageView 和 UIScrollView 显示图片，后面将介绍）

### UIScrollView

UIScrollView 允许你显示和导航大于控件本身（通常调整为整个设备屏幕大小）的内容。它提供内置支持，用于滑动以在内容中移动以及捏合缩放（取决于 UIScrollView 的类型）。它也是其他需要滚动大于其显示 Frame 的内容的控件的基类，例如 UITableView 和 UITextView。

### 图像滚动

内置的照片应用程序是 UIScrollView 界面最常用的示例。清单 4-3 显示了将大图像加载到 UIScrollView 并允许用户在其中平移和缩放所需的代码。

- Bounces：如果为 true，滚动到图像边缘时会在停止前“弹跳”超出图像边缘。
- BouncesZoom：如果为 true，当你缩放到最小或最大尺寸时，内容会暂时超出限制，然后再动画到正确尺寸。
- ContentSize：正在显示的内容的实际大小。UIScrollView 需要知道此大小，以便计算滚动指示器的大小和位置。
- IndicatorStyle：使用 UIScrollViewIndicatorStyle 枚举选择黑色或白色滚动条（或保留为默认值）。
- MaximumZoomScale：可应用于内容的最大缩放因子。以下示例允许将内容扩展到其原始大小的四倍。
- MinimumZoomScale：可应用于内容的最小缩放因子。以下示例允许将内容缩小到其原始大小的四分之一。
- ContentOffset：内容视图左上角相对于 UIScrollView 的当前位置，表示为 System.Drawing.PointF。
- ZoomScale：应用于内容的当前缩放（默认值为 1.0）。清单 4-3 最初以实际大小的 80% 显示图像。

MaximumZoomScale 和 MinimumZoomScale 的默认值为 1.0，这意味着如果两者均未设置，则缩放实际上被禁用。

```
LISTING 4-3: Image Viewing with UIScrollView (ScrollView01/Main.cs)
UIImage image = UIImage.FromFile("GoldenGate.jpg");
UIImageView imageView = new UIImageView(image);
MyScrollView.AddSubview(imageView);
MyScrollView.ContentSize = image.Frame.Size;
MyScrollView.MaximumZoomScale = 4f; // four times
MyScrollView.MinimumZoomScale = 0.25f; // one quarter size
MyScrollView.BouncesZoom = false;
MyScrollView.Bounces = false;
MyScrollView.IndicatorStyle = UIScrollViewIndicatorStyle.White;
MyScrollView.ViewForZoomingInScrollView = delegate (UIScrollView sender)
{ // could use a higher resolution copy here
    return imageView;
};
MyScrollView.ContentOffset = new System.Drawing.PointF(250, 20);
MyScrollView.ZoomScale = 0.8f; // after assigning delegate
```

图 4-6 显示了设备显示与 UIScrollView 内容被裁剪以适应之间的关系。

![](img/8b5a616556444d23bb432b7d662a9d57_89_0.png)

### 图 4-6

### 分页

使用 UIScrollView 进行分页可提供类似于 iPhone OS 主屏幕和天气应用程序，或第三方图书阅读应用程序（如 Stanza 和 Kindle）的行为。与之前示例中允许在图像周围自由滚动不同，UIScrollView 可以跳转到视图中定义的“页面”（这些页面是视图 Bounds 的倍数）。

本示例与清单 4-4 之间最重要的区别在于设置 PagingEnabled = true（可以在代码中或使用 Interface Builder 中的复选框完成）。图 4-7 显示了三个 Frame 与 UIScrollView 和 iPhone 屏幕的关系。

### 清单 4-4: 使用 UIScrollView 进行分页 (ScrollView02/Main.cs)

```
RectangleF scrollFrame = MyScrollView.Frame;
scrollFrame.Width = scrollFrame.Width * 3; // 3 pages
MyScrollView.PagingEnabled = true;
MyScrollView.ContentSize = scrollFrame.Size;
MyScrollView.ShowsHorizontalScrollIndicator = false;

RectangleF frame = MyScrollView.Frame;
frame.X = 0; // left-most 'page'
UITextView textView = new UITextView (frame);
```





textView.Editable = false;
textView.Text = "This is page one";
MyScrollView.AddSubview(textView);

frame.X = frame.Width + 1 ; // middle-most 'page'
textView = new UITextView (frame);
textView.Editable = false;
textView.Text = "This is page two";
MyScrollView.AddSubview(textView);

frame.X = frame.Width * 2 + 1 ; // right-most 'page'
textView = new UITextView (frame);
textView.Editable = false;
textView.Text = "This is page three";
MyScrollView.AddSubview(textView);

![](img/8b5a616556444d23bb432b7d662a9d57_90_0.png)

图 4-7

### UITextView

UITextView 类与 WPF 程序员熟悉的文本框（TextBox）类似——它提供可编辑（或只读）的可滚动多行文本显示。您可以为视图中的所有文本指定字体、样式、颜色和对齐方式；但是，您无法对单个单词或字符进行样式设置。要显示带样式的文本，您需要使用 UIWebView。不幸的是，没有用于编辑带样式文本（即混合字体、颜色或大小的文本）的内置控件。

#### 只读文本视图

要显示多行文本，您可以直接在 Interface Builder 中将 UITextView 拖到窗口或视图上，并在属性窗口中输入文本。您也可以在代码中创建 UITextView，并使用 Add 或 AddSubview 方法将其分别添加到窗口或视图。以下属性在代码下载 TextView01 中有演示。

有些属性在 Interface Builder 中只需勾选复选框即可轻松设置，例如：

- 检测电话号码：勾选后，UITextView 会自动将文本中的电话号码转换为超链接，如果视图不可编辑，则触摸时会发起呼叫。识别的格式包括 1-800-555-1234 和 555-1234。

- 检测链接：勾选后，文本中的任何 URL 都将显示为超链接，并在触摸时在 Safari 中打开。识别的格式包括 http://wrox.com 和 www.wrox.com。

以下属性可以通过 Interface Builder 或在代码中设置：

- 可编辑：默认值为 true，表示文本可编辑，触摸时会显示键盘。将其设置为 false 可使文本为只读。

- 文本对齐：使用 UITextAlignment 枚举选择左对齐、居中或右对齐。

- 文本颜色：分配一个命名颜色（例如 UIColor_Blue）或系统颜色（例如 UIColor_DarkTextColor），或使用“From”方法来使用任何其他颜色（UIColor 有多种方法，例如 FromRGB 和 FromHSB，可根据红/绿/蓝或色相/饱和度/亮度值创建特定颜色）。

- 滚动至顶部：启用“快捷方式”，即触摸状态栏（如果显示）会自动将 UITextView 滚动到内容顶部。如果文本视图是屏幕上的主控件，应将其设置为 true。

- 指示器样式：因为 UITextView 继承自 UIScrollView，您可以使用 UIScrollViewIndicatorStyle 将滚动条颜色设置为黑色或白色，以便无论您选择什么背景颜色，它都易于查看。

在代码中，您还可以修改：

- 字体：设置文本的字体类型和大小。

使用这些属性的代码如下：

```
// UITextView outlet is named TextBox
TextBox.Font = UIFont.FromName("Times New Roman", 24f);
TextBox.TextAlignment = UITextAlignment.Left;
TextBox.TextColor = UIColor.White;
TextBox.BackgroundColor = UIColor.DarkGray;
TextBox.ScrollsToTop = true;
TextBox.IndicatorStyle = UIScrollViewIndicatorStyle.White;
```

图 4-8 显示了 Interface Builder 中的 UITextView 选项以及显示电话号码和链接的示例。请回顾第 2 章，了解如何使用 Interface Builder 创建出口（outlet）。

![](img/8b5a616556444d23bb432b7d662a9d57_92_0.png)

图 4-8

#### 可编辑文本视图

要使 UITextView 可编辑，只需在 Interface Builder 中勾选“可编辑”复选框，或设置 Editable = true。首次显示视图时，它只显示可滚动内容，不会立即接受输入。触摸视图会启用编辑，iPhone OS 会显示键盘（根据所选的 KeyboardType），准备开始输入。清单 4-5 演示了如何使用通知来响应键盘事件，并动态调整输入大小，以免部分内容被键盘遮挡。

清单 4-5: TextView02/Main.cs

```
NSObject observer1, observer2; // for notifications
public override bool FinishedLaunching (UIApplication app, NSDictionary options)
{
    TextBox.Font = UIFont.FromName ("Helvetica", 24f);
    TextBox.ScrollsToTop = true;
    DoneButton.Enabled = false; // set in notification
    DoneButton.TouchUpInside += delegate
    {
        TextBox.ResignFirstResponder (); // similar to 'losing focus' in .NET
    };
    // usually created in ViewWillAppear
    // on a ViewController, rather than AppDelegate
```

清单 4-5（续）

```
observer1 = NSNotificationCenter.DefaultCenter.AddObserver
    (UIKeyboard.WillShowNotification, delegate (NSNotification n)
    {
        var kbdRect = UIKeyboard.BoundsFromNotification (n);
        var frame = TextBox.Frame;
        frame.Height = kbdRect.Height;
        TextBox.Frame = frame;
        DoneButton.Enabled = true;
    });
    observer2 = NSNotificationCenter.DefaultCenter.AddObserver
    (UIKeyboard.WillHideNotification, delegate (NSNotification n)
    {
        var kbdRect = UIKeyboard.BoundsFromNotification (n);
        var frame = TextBox.Frame;
        frame.Height += kbdRect.Height;
        TextBox.Frame = frame;
        DoneButton.Enabled = false;
    });
    window.MakeKeyAndVisible ();
    return true;
}

public override void WillTerminate (UIApplication application)
{
    // usually removed in ViewWillDisappear
    NSNotificationCenter.DefaultCenter.RemoveObserver (observer1);
    NSNotificationCenter.DefaultCenter.RemoveObserver (observer2);
}
```

> 当控件在 iPhone OS 中具有第一响应者状态（即 IsFirstResponder = true）时，其行为类似于“具有焦点”的 .NET 控件。它是任何用户输入的第一个接收者。
>
> 当 UITextView 变为可编辑时，它会成为 FirstResponder，并自动导致键盘出现。要使键盘消失，必须调用 ResignFirstResponder()，这类似于 .NET 控件“失去焦点”。

图 4-9 显示了 UITextView 的读取和编辑模式。

UITextView 与第 3 章中的 UITextField 共享一些功能：

- 自动大写类型：确定何时自动使用 Shift 键（例如，在开始输入和新句子时）。默认值为 None。

- 自动更正类型：输入期间是否启用自动更正。默认值为启用更正。

- 返回键类型：请注意，UITextView 不支持与 UITextField 相同的完成编辑行为。

- 键盘类型：允许控件显示适合您期望的数据类型的键盘，例如纯文本、电子邮件地址或数字数据。

![](img/8b5a616556444d23bb432b7d662a9d57_94_0.png)

它还与 UIWebView 共享一些以相同方式工作的属性：

- 检测电话号码
- 检测 URL

### UIPickerView

UIPickerView 类似于 Windows Forms 或 WPF 中的下拉列表框，或 ASP.NET 中的 <asp:DropDownList> 元素；iPhone OS 只是具有独特的显示样式。它为用户提供一组固定选项以供滚动，并且仅支持从该列表中进行单选——即当前显示在选择器中心的行。图 4-10 显示了 Safari 中的一个选择器示例，网页使用 <select> 元素来捕获用户输入。

![](img/8b5a616556444d23bb432b7d662a9d57_94_1.png)

#### 单组件选择器

UIPickerView 实例应始终位于窗口边缘（通常是底部）并占据整个屏幕宽度。它只有两个重要成员需要讨论：

- 显示选择指示器：是否在控件的中心行上显示半透明蓝色指南。

- 模型：需要一个委托类，为选择器提供显示和响应用户选择所需的所有信息。模型必须包含或引用您要用于选择器的数据。





Model 必须是 UIPickerViewModel 的子类，并实现以下方法：

- GetComponentCount: 控件中要显示的轮子数量。以下示例显示单个轮子，因此硬编码返回 1。
- GetRowsInComponent: 要在轮子中显示的数据项数量。
- GetTitle: 返回每行要显示的文本。
- Selected: 当用户更改行时调用。

清单 4-6 显示了本章代码下载中 PickerView01 示例的代码。它需要使用 Interface Builder 在窗口上放置一个 UIPickerView 和一个 UITextBox。

### 清单 4-6: PickerView01Main.cs

```
public override bool FinishedLaunching (UIApplication app, NSDictionary options)
{
    ListBox.Model = new ListBoxModel (this);
    ListBox.ShowSelectionIndicator = true;
    window.MakeKeyAndVisible ();
    return true;
}

class ListBoxModel : UIPickerViewModel
{
    AppDelegate app;
    List<string> data;
    public ListBoxModel (AppDelegate appDelegate)
    {
        app = appDelegate;
        data = new List<string> {"Cirrus","Stratus","Cumulus","Fog"};
    }

    public override int GetComponentCount (UIPickerView picker)
    {
        return 1;
    }

    public override int GetRowsInComponent (UIPickerView picker, int component)
    {
        return data.Count;
    }

    public override string GetTitle (UIPickerView picker, int row, int component)
    {
        return data[row];
    }

    public override void Selected (UIPickerView picker, int row, int component)
    {
        app.DisplayText.Text = "You selected " + data[row];
    }
}
```

图 4-11 显示了前面的单组件选择器以及多组件选择器的示例（在以下部分中解释）。

![](img/8b5a616556444d23bb432b7d662a9d57_96_0.png)

### 多组件选择器

UIPickers 也可以显示多个组件，这些组件可以是独立的，也可以是相关的。

多组件选择器使用与之前相同的方法，只是返回值必须根据传入的组件而变化。还有一个额外的方法 GetComponentWidth，用于设置每个组件的宽度。

清单 4-7 显示了启用图 4-11 中三轮示例所需的代码。

### 清单 4-7: PickerView02\Main.cs

```
class ListBoxModel : UIPickerViewModel
{
    AppDelegate app;
    List<List<string>> data;
    public ListBoxModel(AppDelegate appDelegate)
    {
        app = appDelegate;
        data = new List<List<string>>();
        data.Add(new List<string> { "Coffee", "Tea", "Chocolate" });
        data.Add(new List<string> { "Black", "Milk", "Skinny", "Soy" });
        data.Add(new List<string> { "straight", "1 sugar", "2 sugars", "3 sugars" });
    }
    public override int GetComponentCount (UIPickerView picker)
    {
        return data.Count;
    }
    public override int GetRowsInComponent (UIPickerView picker, int component)
    {
        return data[component].Count;
    }
    public override string GetTitle (UIPickerView picker, int row, int component)
    {
        return data[component][row];
    }
    public override float GetComponentWidth (UIPickerView picker, int component)
    {
        switch (component)
        {
            case 0: return 110;
            case 1: return 80;
            default: return 100; // 3rd wheel
        }
    }
    public override void Selected (UIPickerView picker, int row, int component)
    {
        app.DisplayText.Text = "You selected "
        + data[0][picker.SelectedRowInComponent(0)] + " "
        + data[1][picker.SelectedRowInComponent(1)] + " "
        + data[2][picker.SelectedRowInComponent(2)];
    }
}
```

如果你的组件相互依赖，你可能会在 Selected 方法实现中调用以下两个方法：

- ReloadComponent: 如果一个组件中的选择会影响其他组件中显示的内容，请对每个组件调用此方法。
- Select: 强制选择组件中的特定行。如果你使用 ReloadComponent，你可能还想将该组件的选定行重置为第一项，或者你可以跟踪之前的选择并使用该信息。

清单 4-8 显示了如何在 UIPickerView 中实现两级层次结构，其中第二个组件中的不同选项取决于第一个组件中的选择，如图 4-12 所示。

### 清单 4-8: PickerView03/Main.cs

![](img/8b5a616556444d23bb432b7d662a9d57_97_0.png)

```
class ListBoxModel : UIPickerViewModel
{
    AppDelegate app;
    List<string> data1;
    List<List<string>> data2;
    public ListBoxModel (AppDelegate appDelegate)
    {
        app = appDelegate;
        // separate data for each component
        data1 = new List<string> {"Coffee", "Tea"};
        data2 = new List<List<string>> ();
        data2.Add (new List<string> {"Espresso", "Latte", "Cappuccino", "Macchiato"});
        data2.Add (new List<string> {"Black", "Green", "Peppermint", "Chai"});
    }
    public override int GetComponentCount (UIPickerView picker)
    {
        return 2;
    }
    public override int GetRowsInComponent (UIPickerView picker, int component)
    {
        if (component == 0)
            return data1.Count;
        else // which data to use depends on what's selected in component 0
            return data2[picker.SelectedRowInComponent(0)].Count;
    }
    public override string GetTitle (UIPickerView picker, int row, int component)
    {
        if (component == 0)
            return data1[row];
        else // which data to use depends on what's selected in component 0
            return data2[picker.SelectedRowInComponent(0)][row];
    }
    public override float GetComponentWidth (UIPickerView picker, int component)
    {
        switch (component)
        {
        case 0:
            return 110;
        case 1:
            return 200;
        }
        return 0;
    }
    public override void Selected (UIPickerView picker, int row, int component)
    {
        if (component == 0)
        {
            // whenever the first wheel is changed, reload the second
            picker.ReloadComponent (1);
            picker.Select (0, 1, true); // and select the top row
        }
        app.DisplayText.Text = "You selected " +
            data1[picker.SelectedRowInComponent(0)] + " " +
            data2[picker.SelectedRowInComponent(0)]
            [picker.SelectedRowInComponent (1)];
    }
}
```

![](img/8b5a616556444d23bb432b7d662a9d57_98_0.png)

图 4-12

### UIDatePicker

UIDatePicker 控件是 UIPickerView 的专用版本，但使用起来简单得多，因为不需要 Model 类——数据源仅由日期和时间组成。iPhone OS 用户在日历和时钟内置应用程序中会看到此视图。

图 4-13 显示了 UIDatePicker 的四种不同类型：时钟中的倒计时计时器、日期视图、日历中使用的日期和时间视图，以及时钟中也使用的时间视图。

![](img/8b5a616556444d23bb432b7d662a9d57_99_0.png)

图 4-13

你将在 UIDatePicker 控件上使用的关键成员如下：

- Date: 此属性默认为当前日期/时间。
- SetDate(): 用于设置控件的日期/时间的方法，可选地指定过渡应该是动画的（即，轮子“旋转”到新值）还是即时的（轮子只是设置为新值）。
- MinuteInterval: 最小值为 1，最大值为 30，默认值为 5。
- MinimumDate: 最早可选择的日期。如果今天的日期早于此日期，控件仍默认为“今天”，但列表中早于此日期的所有值都会变灰。尝试选择早于最小日期的日期会自动选择最小日期。
- MaximumDate: 最晚可选择的日期。滚动超过此日期会将选择重置为此日期，并且超过此日期的所有值都会以灰色呈现。
- Mode: 表 4-2 中显示的 UIDatePickerMode 值之一。

| 枚举 | 描述 |
| :--- | :--- |
| CountDownTimer | 选择小时和分钟。适用于选择与一天中的时间不直接相关的 TimeSpan。 |
| Date | 显示月份、日期和年份（但不显示星期）。用于选择生日、节假日或其他年份有意义的日期。 |
| DateAndTime | (默认) 显示星期、月份和日期、小时、分钟以及 am/pm 选择。不显示年份。适用于设置约会和提醒。 |
| Time | 选择小时、分钟和 am/pm。适用于设置闹钟或时间。 |

章节下载中的示例 DatePicker01 演示了一个基本的“约会选择器”，类似于日历应用程序，你可以在其中使用相同的


UIDatePicker. 在 Interface Builder 中，你需要在窗口上放置两个按钮、两个标签和一个日期选择器，并在 FinishedLaunching 中使用以下代码：

```
DateSelection.MinuteInterval = 6; // default 5
DateSelection.MinimumDate = new DateTime(2010,05,01);
DateSelection.MaximumDate = new DateTime(2011,01,01);
DateSelection.Mode = UIDatePickerMode.DateAndTime;
FromDate.Text = DateTime.Now.ToString("ddd dd MMM yyyy h:mm tt");
ToDate.Text = DateTime.Now.AddHours(1).ToString("ddd dd MMM yyyy h:mm tt");
FromButton.TouchUpInside += delegate
{
    // edit the start time
    editingStart = true;
    DateSelection.Date = DateTime.Parse(FromDate.Text);
};
ToButton.TouchUpInside += delegate
{
    // edit the finish time
    editingStart = false;
    DateSelection.SetDate(DateTime.Parse(ToDate.Text), false);
};
DateSelection.ValueChanged += delegate(object sender, EventArgs e)
{
    // update the display
    var ctrl = (UIDatePicker)sender;
    var dateString = DateTime.Parse(ctrl.Date.ToString())
        .ToString("ddd dd MMM yyyy h:mm tt");
    if (editingStart) FromDate.Text = dateString;
    else ToDate.Text = dateString;
};
```

结果如图 4-14 所示 — 触摸任一日期即可使用 UIDatePicker 进行编辑。

![](img/8b5a616556444d23bb432b7d662a9d57_100_0.png)

### 控制器与栏

![](img/8b5a616556444d23bb432b7d662a9d57_100_1.png)

与章节开头提到的 Window 和 View 类一起，UIViewController 及其子类构成了所有 iPhone OS 应用程序的基础。UIViewController 类本身用于呈现单个全屏视图（及子视图）。自定义子类是重用应用程序中常见视图相关代码的好方法。

本节中的另外两个类 — UITabBarController 和 UINavigationController — 用于在应用程序中协调多个不同的视图。选项卡栏的目的与 WPF 或 Windows Forms 中的 TabControl 相同：允许用户在不同视图之间前后导航。导航控制器本质上是分层的，允许用户“钻取”并支持“后退”按钮。两者都使用许多支持类来提供其功能，例如 UITabBarItem 和 UINavigationBar 及 UINavigationItem。

UIToolbar 略有不同 — 它旨在使用 UIBarButtonItem 和固定及灵活间距选项，呈现适用于单个视图的选项。

### UIViewController

UIViewController 最常用的方法和属性如下：

- ViewDidLoad: 加载任何关联视图后调用。此方法通常用于放置初始化代码，例如连接事件委托。它在对象生命周期中只调用一次。

- ViewWillAppear: 执行与呈现视图相关的任何其他任务。此方法在 ViewDidLoad 之后立即调用，并在每次重新显示视图时再次调用。在实现中始终调用 base.ViewWillAppear()。

- ViewWillDisappear: 视图即将隐藏的通知。你可以使用此方法提交编辑更改，因为你不知道视图是否会重新显示。在实现中始终调用 base.ViewWillDisappear()。在视图控制器的生命周期中，ViewWillDisappear 和 ViewWillAppear 可能会被多次调用。

- Title: 用于表示视图的属性（参见本章后面清单 4-13 中的 UINavigationController 示例）。

> 如果你重写了框架类中的方法，不确定是否需要在代码中调用基类方法，请查看 Apple 或 MonoTouch 文档。
> http://developer.apple.com/iphone/library/
> http://go-mono.org/docs/
> Apple 关于 ViewWillAppear 和 ViewWillDisappear 的文档明确指出：“如果你重写此方法，必须在实现的某个点调用 super”。super 是 Objective-C 中 C# base 的等价物。

其他属性仅在视图控制器与本章后面讨论的其他类关联时才会设置（和使用）。这里简要描述了它们，但你应该阅读后面的章节以充分理解其目的。

- NavigationController: 除非此控制器已在导航堆栈中，否则为 null。

- NavigationItem: 对表示此控制器的 UINavigationItem 的只读引用，假设它已被推入导航堆栈。

- TabBarController: 除非此控制器已添加到选项卡栏，否则为 null。

- TabBarItem: 如果是选项卡栏的一部分，此引用指向表示控制器的 UITabBarItem（即显示文本和图像）。

- ToolbarItems: 如果此控制器由 UINavigationController 使用，则包含 UIToolbarItem 数组。

### UIToolbar

工具栏的一个好示例是 Safari 中的导航按钮。为了演示 UIToolbar 的用法，你将向本章前面的 UIWebView 示例（代码下载中的 Toolbar01）添加工具栏按钮。图 4-15 左侧显示 Safari，右侧显示我们的示例。

![](img/8b5a616556444d23bb432b7d662a9d57_102_0.png)

图 4-15

从 WebView02 示例代码开始，删除后退和前进按钮，并将 UIToolbar 控件拖放到窗口上。然后添加四个 UIBarButtonItem 和间距项，以匹配图 4-16。

![](img/8b5a616556444d23bb432b7d662a9d57_102_1.png)

图 4-16

在 Interface Builder 中按以下方式更新项目：

- > 后退和前进按钮可以连接到示例代码中的现有出口。这些按钮使用 Bordered 样式，并将其标题设置为文本。
- > 为重载和停止按钮创建两个额外的出口。它们应更新为使用 Plain 样式，并选择内置标识符（分别为 Refresh 和 Stop）而不是显示文本。其他样式选项在表 4-3 中列出。
- > 使用固定和灵活间距控件将图标排列在所需的位置。

#### 表 4-3: UIBarButtonItemStyle 选项

| 值 | 说明 |
| :--- | :--- |
| Bordered | 带有圆角矩形边框的按钮。 |
| Plain | 无边框按钮，点击时会发光。 |
| Done | 类似于 Bordered 样式，但带有蓝色背景。仅在点击时会关闭视图时使用。 |

表 4-4 显示了工具栏按钮的可用系统值 — 如果你的应用程序执行的功能与这些选项描述的类似，则应使用系统图标以遵循 Apple 一致的用户界面。相反，你不应为与内置功能不等价的功能使用系统图标 — 这会让用户感到困惑，而应改用自定义图标或文本。

#### 表 4-4: UIBarButtonSystemItem 选项

| 值 | 图像 | 说明 |
| :--- | :--- | :--- |
| Add | [加号图标] | 包含加号（+）的图标 |
| Edit | | 本地化文本 |
| Done | | 本地化文本 |
| Cancel | | 本地化文本 |
| Save | | 本地化文本 |
| Undo | [撤销按钮] | 文本 "Undo" |
| Redo | [重做按钮] | 文本 "Redo" |
| Compose | [铅笔图标] | 带有铅笔的记事本图标（用于邮件应用） |
| Reply | [图标] | 左指弯曲箭头图标（用于邮件应用） |
| Action | [图标] | 正方形内右指弯曲箭头图标（用于照片） |
| Organize | [图标] | 带有向下箭头的文件夹图标（用于邮件应用） |
| Trash | [图标] | 垃圾桶（用于邮件应用） |
| Bookmarks | [图标] | 打开的书本图标（用于 Safari） |
| Search | [图标] | 放大镜图标 |
| Refresh | [图标] | 圆形箭头图标（用于 Safari） |
| Stop | [图标] | 包含 X 的图标 |
| Camera | [图标] | 相机图标 |
| Play | [图标] | 右指三角形图标（用于 iPod 应用） |
| Pause | [图标] | 带有两个垂直条的图标（用于 iPod 应用） |
| Rewind | [图标] | 带有两个左指三角形的图标（用于 iPod 应用） |
| FastForward | [图标] | 带有两个右指三角形的图标（用于 iPod 应用） |

必须将以下代码添加到 FinishedLaunching 以使按钮正常工作 — 请注意，UIBarButtonItem 具有 Clicked 事件，而不是 TouchUpInside。这些方法是对 UIWebView 的 Reload 和 StopLoading 函数的简单调用，说明性较强。

```
BackButton.Clicked += delegate
{
    WebBrowser.GoBack();
    UrlInput.Text = WebBrowser.Request.Url.AbsoluteString;
};
ForwardButton.Clicked += delegate
{
    WebBrowser.GoForward();
    UrlInput.Text = WebBrowser.Request.Url.AbsoluteString;
};
RefreshButton.Clicked += delegate
{

```

![](img/8b5a616556444d23bb432b7d662a9d57_104_0.png)





WebBrowser.Reload();
};
StopButton.Clicked += delegate
{
    WebBrowser.StopLoading();
};

### UITabBarController

选项卡栏最明显的示例是 iPod 应用程序（如图 4-17 所示），其中包含面向 Artists、Albums、Videos 等更多内容的选项卡。

回顾前面提到的 UIViewController 的 ViewWillAppear 和 ViewWillDisappear 方法——每次用户点按一个选项卡时，当前选项卡的 ViewWillDisappear 方法会被调用，然后所选选项卡的 ViewWillAppear 方法会被调用。当用户在选项卡视图之间导航时，会调用这两个方法，以便你的视图可以响应隐藏和显示。

### 简单选项卡栏

第一个 UITabBarController 示例使用 Interface Builder 构建选项卡及其内容。这是构建用户界面的简便方法，但需要小心，因为每个选项卡的 XIB 文件名都会输入到属性检查器中，因此必须确保它们与实际文件匹配。另一个问题是，Interface Builder 目前不会在设计图面上显示自定义选项卡图像。

代码下载中 TabBar01 的 MonoDevelop 解决方案和 Interface Builder 的 MainWindow.xib 如图 4-18 所示。

![](img/8b5a616556444d23bb432b7d662a9d57_105_0.png)

![](img/8b5a616556444d23bb432b7d662a9d57_105_1.png)

创建此项目需要以下步骤：

- MainWindow.xib 作为 MonoDevelop 解决方案的一部分创建，并在 Interface Builder 中打开。
- 将 UITabBarController（库窗口中橙色圆圈图标）拖放到 MainWindow.xib 窗口（而非“窗口”设计图面）上。这会自动创建图 4-18 所示的选项卡栏和两个选项卡栏项目层次结构。
- 在 MonoDevelop 中，添加两个带控制器的视图界面定义 XIB：MyScrollViewController 和 MyTextViewController。
- 回到 Interface Builder，将选项卡连接到新的 XIB 文件。对于每个选项卡：
- 单击一次选项卡，分别在属性检查器和标识检查器中设置 XIB 名称和类名称，如图 4-19 所示。

![](img/8b5a616556444d23bb432b7d662a9d57_106_0.png)

#### 图 4-19

双击选项卡，在属性检查器中选择其标题和图像。图 4-20 显示了两种不同的选项卡设置。第一个选项卡使用内置标识符，用于设置特定的图像和标题——完整列表如表 4-5 所示。第二个选项卡具有自定义标题和图像——图像文件必须以“生成操作：内容”添加到 MonoDevelop 解决方案中。该图像不会出现在 Interface Builder 设计图面上，但应用程序运行时会显示。

![](img/8b5a616556444d23bb432b7d662a9d57_106_1.png)

#### 图 4-20

> 为 UITabBarItem 制作自定义图像可能比较棘手。图像应为 PNG 格式，大小为 30x30 像素。它们不能包含任何颜色或灰度效果——只能使用黑色或不同程度的透明度来创建阴影效果。iPhone OS 会自动在工具栏中将其呈现为黑底蓝图，在“更多”列表中（如果显示）呈现为白底黑图。

一旦选项卡已“连接”到特定的 ViewController，你就可以实现任何喜欢的行为。此示例使用本章前面介绍的 UIScrollView 和 UITextView 示例代码作为选项卡；图 4-21 显示了结果。

![](img/8b5a616556444d23bb432b7d662a9d57_107_0.png)

| 值 | 图像 | 描述 |
| :--- | :--- | :--- |
| 更多 | ... | 省略号样式图标（三个点），通常由系统用于指示还有其他隐藏选项卡。 |
| 收藏 | ★ | 星形图标。 |
| 精选 | ⭐ | 两个聚光灯，用于 App Store。 |
| 最高评分 | ★ | 星形图标（与收藏相同，但文本不同）。 |
| 最近 | 🕒 | 时钟图标，用于电话应用。 |
| 联系人 | 👤 | 头像图标，用于电话应用。 |
| 历史记录 | 🕒 | 时钟图标（与最近相同，但文本不同）。 |
| 书签 | 📖 | 打开的书本图标。 |
| 搜索 | 🔍 | 放大镜图标，用于 App Store。 |
| 下载 | ![icon] | 圆圈内的向下箭头，用于 iTunes。 |
| 最近项目 | ![icon] | 正方形内的加号。 |
| 最多浏览 | ![icon] | 三个头像图标。 |

### 可编辑选项卡栏

iPhone 屏幕足够宽，可支持多达五个选项卡，如 iPod 应用程序在图 4-22 中所示。当向 UITabBarController 添加六个或更多选项卡时，它会自动添加“更多”选项卡，并以列表形式显示其余选项。它还可以（可选）添加一个“编辑”按钮，允许用户更改选项卡顺序。

![](img/8b5a616556444d23bb432b7d662a9d57_108_0.png)

图 4-22

演示可编辑选项卡栏需要多个视图控制器和相关代码。为了保持示例简单，并引入另一个新概念，未使用任何 Interface Builder 文件。由于缺乏用于定义用户界面的 XIB 文件，完整的类列表在清单 4-9 至 4-12 中显示。

清单 4-9 显示了应用程序的核心——它创建 UITabWindow、UITabBarController 和委托，将选项卡视图添加到窗口，并在屏幕上显示。UITabBarControllerDelegate（清单 4-11）也被创建并分配。

#### 清单 4-9: TabBar02/Main.cs

```
public class Application
{
    static void Main (string[] args)
    {
        UIApplication.Main (args, "TabBar02", "AppDelegate");
    }
}
[Register ("TabBar02")]
public partial class TabBar02 : UIApplication ()
{
    [Register ("AppDelegate")]
    public partial class AppDelegate : UIApplicationDelegate
    {
        UIWindow window;
        MyTabBarController tabBarController;
    }
}

public override bool FinishedLaunching (UIApplication app, NSDictionary options)
{
    window = new UIWindow (UIScreen.MainScreen.Bounds);
    tabBarController = new MyTabBarController ();
    tabBarController.Delegate = new MyTabBarControllerDelegate ();
    window.AddSubview (tabBarController.View);
    window.MakeKeyAndVisible ();
    return true;
}
// This method is required in iPhoneOS 3.0
public override void OnActivated (UIApplication application)
{
}
```

清单 4-10 显示 UITabBarController 设置六个视图。在此示例中，它们都是显示不同照片的图像视图（为了清晰起见，所有六个的初始化已在清单中隐藏）。方法的后半部分尝试从 NSUserDefaults（在清单 4-10 中设置）中提取自定义选项卡顺序，并在显示前重新排序选项卡。有关使用 NSUserDefaults 存储设置的更多信息，请参阅第 8 章。

#### 清单 4-10: TabBar02/MyTabBarController.cs

```
public class MyTabBarController : UITabBarController
{
    MyImageViewController imgController1,imgController2,imgController3,
    imgController4,imgController5,imgController6;

    public MyTabBarController () : base()
    {
    }

    public override void ViewDidLoad ()
    {
        imgController1 = new MyImageViewController("GoldenGate.jpg");
        imgController1.Title = "Golden Gate";
        imgController1.TabBarItem = new UITabBarItem(UITabBarSystemItem.Bookmarks, 0);
        #region imgControllerX repeated 5 more times (repeated code not shown)

        // source array
        var tablist = new UIViewController[]
        {
            imgController1, imgController2, imgController3
            , imgController4, imgController5, imgController6
        };
        // this.ViewControllers = tablist; // if no customization req'd

        // sort the array according to edited preferences
        var tabOrder = new UIViewController[tablist.Length];
        var tabPrefs = NSUserDefaults.StandardUserDefaults.StringArrayForKey
        ("TabPreferences");
        if (tabPrefs == null)
        {
            tabOrder = tablist; // no sort saved
        }
        else
        {
            for (int i = 0; i < tabPrefs.Length; i++)
            {
                int index = Convert.ToInt32(tabPrefs[i]);
                tabOrder[i] = tablist[index];
            }
        }
        this.SelectedIndex = 0; // ensures the first icon is 'blue'
        this.ViewControllers = tabOrder;
    }
}
```

如果你希望禁用选项卡顺序编辑（并自动隐藏“编辑”按钮），请按如下方式传递空数组：

```
this.CustomizableViewControllers = new UIViewController[]{};
```

或者，你可以仅用 *部分* UIViewController 填充该数组，只有这些控制器在选项卡控制器处于编辑模式时才可移动。

清单 4-11 显示了委托的实现，用于跟踪编辑后的选项卡顺序并将其保存到 NSUserDefaults。我们使用控制器上的 Tag 值作为其数组位置的引用，并将该列表存储为逗号分隔的字符串。你的实现可能有所不同——这只是持久化更改的一种方法。

![](img/8b5a616556444d23bb432b7d662a9d57_110_0.png)

#### 清单 4-11: TabBar02/MyTabBarControllerDelegate.cs

```
public class MyTabBarControllerDelegate : UITabBarControllerDelegate
{
    public MyTabBarControllerDelegate() : base() { }

    public override void FinishedCustomizingViewControllers
    (UITabBarController tabBarController,
    UIViewController[] viewControllers, bool changed)
    {
        if (changed)
        {
            var tabOrderList = new List<string>();
            foreach (var item in viewControllers)
            {
                tabOrderList.Add(item.TabBarItem.Tag.ToString());
            }
            NSArray array = NSArray.FromStrings(tabOrderList.ToArray());
            NSUserDefaults.StandardUserDefaults["TabPreferences"] = array;
        }
    }
}



清单 4-12 显示了用于每个选项卡的类。它与 UIScrollView 示例非常相似，只不过我们放弃了 XIB，完全使用 C# 代码创建了视图。

```
public class MyImageViewController : UIViewController
{
    UIScrollView ViewPort;
    string ImageName;
    public MyImageViewController (string imageName)
    {
        ImageName = imageName;
    }
    public override void ViewDidLoad ()
    {
        ViewPort = new UIScrollView(this.View.Bounds);
        UIImage image = UIImage.FromFile(ImageName);
        UIImageView imageView = new UIImageView(image);
        ViewPort.PagingEnabled = false; // freeform scrolling
        ViewPort.AddSubview(imageView);
        ViewPort.ContentSize = imageView.Frame.Size;
        ViewPort.ViewForZoomingInScrollView = delegate (UIScrollView sender)
        { // could use a higher resolution copy here
            return imageView;
        };
        ViewPort.ZoomScale = 0.8f; // after assigning delegate
        this.View.AddSubview(ViewPort);
    }
}
```

### UINavigationController

UINavigationController 用于管理相关的多个视图（例如，在 iPod 应用程序的“艺术家 > 专辑 > 歌曲”导航中可以看到钻取相关信息的操作）。控制器会跟踪这些视图，仿佛它们位于一个“堆栈”中——当你做出选择时，该视图会被“压入”堆栈顶部，但你始终可以将其“弹出”并返回到上一个视图。

下载示例 NavigationController01 基于 MonoDevelop 针对导航式应用程序的应用程序模板。创建解决方案时，它预先填充了两个 XIB 文件：

- MainWindow.xib 已经包含 UINavigationController 的实例及其关联对象（UINavigationBar 和 UINavigationItem）
- RootViewController.xib 最初包含一个 UITableViewController。但是，它们在第 6 章中介绍，因此此示例改用普通 UIViewController 上的一些 UIButtons。

它还包含三个带控制器类的视图接口定义（View1Controller、View2Controller 和 View3Controller）。在这些控制器的视图上，我们需要一些标签来标识视图，以及按钮来在它们之间导航，使用 MainWindow.xib 中的 UINavigationController。图 4-23 显示了最终的导航序列。

![](img/8b5a616556444d23bb432b7d662a9d57_112_0.png)

### FIGURE 4-23

图 4-24 显示了自动创建的 MainWindow.xib 视图层次结构。要使导航控制器工作，你只需在 RootController.xib 中添加两个按钮并将它们连接起来。代码如清单 4-13 所示：每个按钮创建另一个视图控制器并将其压入导航堆栈。

![](img/8b5a616556444d23bb432b7d662a9d57_112_1.png)

### FIGURE 4-24

### 清单 4-13: NavigationController01RootViewController.xib.cs

```
public override void ViewDidLoad ()
{
    this.Title = "Nav Example"; // shown top of screen, and 'back' button
    View1Button.TouchUpInside += delegate
    {
        var vc1 = new View1Controller ();
        vc1.Title = "View1"; // shown top of screen, and 'back' button
        this.NavigationController.PushViewController (vc1, true);
    };
    View2Button.TouchUpInside += delegate
    {
        var vc2 = new View2Controller ();
        vc2.Title = "View2"; // shown top of screen, and 'back' button
        this.NavigationController.PushViewController (vc2, true);
    };
}
```

请注意，当视图被压入堆栈时，屏幕顶部的 UINavigationBar 会显示该视图的 Title，而充当“后退”按钮的 UINavigationItem 会显示上一个视图控制器的 Title。

以下清单显示了也是此导航堆栈一部分的两个视图控制器。清单 4-14 中的代码创建另一个视图控制器并将其压入导航堆栈。

### 清单 4-14: NavigationController01View1Controller.xib.cs

```
public override void ViewDidLoad ()
{
    View3Button.TouchUpInside += delegate
    {
        var vc3 = new View3Controller ();
        vc3.Title = "View3"; // shown top of screen, and 'back' button
        this.NavigationController.PushViewController (vc3, true);
    };
}
```

清单 4-15 演示了“返回起始”方法 PopToRootViewController。如果你的导航堆栈特别深，你可能希望为用户提供一个重新开始的选项，而无需多次点击导航栏中的“后退”按钮。

如果你希望模仿导航栏中自动提供的“后退”按钮的行为，PopViewControllerAnimated 方法会将用户带回先前显示的视图。

### 清单 4-15: NavigationController01View3Controller.xib.cs

```
public override void ViewDidLoad ()
{
    PopViewButton.TouchUpInside += delegate
    { // back to the 'base' view
        this.NavigationController.PopToRootViewController(true);
    };
    PopOneButton.TouchUpInside += delegate
    { // pop one view - same behavior as 'back' button
        this.NavigationController.PopViewControllerAnimated(true);
    };
}
```

导航控制器是一个特别强大的类，可让你轻松创建用户友好的信息层次结构。它们在内置应用程序中广泛使用。UINavigationController 在第 6 章中再次介绍，因为它经常与 UITableView 配合使用，其中表格行用于显示导航选项列表。

### 摘要

本章介绍了 iPhone OS 应用程序的一些基本构建块：

- UIWindow、UIView 和 UIViewController 是操作系统呈现你的代码的底层元素。
- UITabBarController 和 UINavigationController 构成了大多数多视图应用程序的基础。

其余的类补充了第 3章中的类。这两章共同介绍了构建出色 iPhone OS 应用程序所需的几乎所有用户界面元素。

## 在 iPhone 上使用数据

### 本章内容

- 使用 ADO.NET 处理 SQLite 数据库引擎
- 使用基于 SOAP 的 Web 服务处理远程数据
- 使用 XML 和 JSON 处理 REST 风格的 Web 服务
- 存储数据

数据是应用程序的命脉。该应用程序可能是用于与 Twitter 交互的应用、即时通讯应用，或是你自己的个人通讯录。本章将探讨 SQLite 数据库引擎，以及通过 SOAP 和 REST 在中央服务器上存储数据而不占用用户界面的策略。

> 本章不是对 ADO.NET、SOAP 或 REST 的概述。本章的目标是展示基本功能可用，并帮助解决 iPhone 特有的领域问题。

### 使用 SQLite

SQLite 是在 iPhone 上运行的嵌入式数据引擎，也是 iPhone 的本机数据库。它不同于客户端-服务器风格的数据库，例如 SQL Server、Oracle 和 DB/2。对于客户端风格的数据库，查询或操作会被发送到数据库引擎，执行操作，然后将结果发送回客户端。对于这种类型的数据库引擎，数据库在单独的进程中运行，通常在单独的机器上。SQLite 不在单独的机器上运行；它在同一台机器（即 iPhone）上运行，并与应用程序在同一进程中运行。SQLite 嵌入在应用程序中，并在编译过程中与应用程序链接。对 SQLite 的调用不是通过网络进行的，而是留在物理设备上。SQLite 使用 SQL（结构化查询语言）与之交互。SQLite 的另一个优点是它 100% 免费。

本章不打算介绍 SQL 语言、数据库、表、列、数据类型、外键、行或任何其他类型的数据库功能。读者应理解这些概念。

#### 使用 Mono.Data.Sqlite

SQLite 的数据提供程序包含在 Mono.Data.Sqlite 程序集中。该程序集提供对 SQLite 版本 3 的支持。该程序集面向 ADO.NET 2.0，在使用 MonoTouch 编写应用程序时这不是问题。出于本章的目的，我们使用连接字符串 Data Source=filename.db3。

> SQLite 数据库示例的代码取自 Sqlite MonoDevelop 项目，该项目可作为本章下载的一部分从 www.wrox.com 获得。
> 此示例针对 Twitter 进行身份验证。因此，你需要更改 Main.cs 文件中的私有变量 TwitterUserId 和 TwitterPassword。

#### 设置数据库

让应用程序使用 SQLite 的第一步是设置数据库。对于基于服务器的数据库，这由 DBA 只执行一次。对于 SQLite，数据库的创建必须在应用程序在设备上首次运行时完成，并且必须在应用程序运行的每个设备上完成。因为应用程序必须在最终用户的设备上运行，数据库设置过程必须在无需用户干预的情况下工作，并且必须在设备的时间限制内运行。请看一些创建数据库的代码：

```
string DatabaseName = "TwitterData.db3";
string documents = Environment.GetFolderPath(Environment.SpecialFolder.Personal);
string db = Path.Combine(documents, DatabaseName);
bool exists = File.Exists(db);
if (!exists)
    SqliteConnection.CreateFile(db);
```

位于下载文件的 Sqlite/Main.cs 文件中

此代码通过以下步骤创建数据库：

1. 确定 iPhone 上个人文件夹的文件夹名称字符串。
2. 创建包含完整路径加文件名的数据库字符串。
3. 如果文件不存在，则通过调用 SqliteConnection 对象的 CreateFile() 静态方法创建数据库。





### 设置表格

现在您的数据库已创建，下一步是设置表、索引、触发器以及所需的任何其他特定数据库对象。清单 5-1 显示了一些创建表、触发器和索引的代码：

#### 清单 5-1：创建表和其他对象

```
string DatabaseName = "TwitterData.db3";
string documents = Environment.GetFolderPath(Environment.SpecialFolder.Personal);
string db = Path.Combine(documents, DatabaseName);
var conn = new SQLiteConnection("Data Source=" + db);
var commands = new string[] {
    "DROP TABLE IF EXISTS TWITTERDATA",
    "DROP TRIGGER IF EXISTS TWITTERDATA_INSERT",
    "CREATE TABLE TWITTERDATA (STATUSID BIGINT PRIMARY KEY, " +
    "TWITTERID VARCHAR(20), STATUS VARCHAR(140), TWEETDATE DATETIME, " +
    "ENTERTEDATE DATETIME)",
    "CREATE TRIGGER TWITTERDATA_INSERT INSERT ON TWITTERDATA " +
    "BEGIN UPDATE TWITTERDATA SET ENTERTEDATE=datetime('now') " +
    "WHERE STATUSID=NEW.STATUSID); END;",
    "CREATE INDEX IDX_TWITTERID ON TWITTERDATA (TWITTERID)",
    "CREATE INDEX IDX_DATENTERED ON TWITTERDATA (DATENTERED)",
    "CREATE INDEX IDX_TWEETDATE ON TWITTERDATA (TWEETDATE)"
};
foreach (var cmd in commands)
using (var sqlitecmd = conn.CreateCommand()) {
    sqlitecmd.CommandText = cmd;
    sqlitecmd.CommandType = CommandType.Text;
    conn.Open();
    sqlitecmd.ExecuteNonQuery();
    conn.Close();
}
```

在下载的 Sqlite/Main.cs 文件中找到

此代码创建一组数据库对象。具体如下：

- 创建了一个 SQLiteConnection 对象。
- 将一系列 SQL 命令放置在字符串数组中。数组中的每个字符串都是一个数据库命令。
- 这些命令会在表存在时删除表，创建表，创建触发器，然后创建一组索引。
- 使用 foreach 迭代遍历命令并执行字符串数组中的每个命令。

您会注意到的一件事是，SQLite 中没有用于创建文件的 GUI 工具。此外，开发人员不应指望用户能够按照一系列命令来创建数据库、表以及应用程序所需的其他对象。

### 使用 SQL 语句

创建、修改和删除数据库对象很有趣。但是，CRUD（创建、读取、更新、删除）是数据库应用程序的命脉。通过 SQL 选择、插入、更新和删除数据的能力是应用程序的核心。

#### 使用 Read/Select 读取数据

读取数据是应用程序非常重要的操作。从数据库表中读取数据是应用程序中 95% 以上时间执行的操作。.NET Framework 为我们提供了数据读取器、连接以及一系列允许访问数据库表的对象。MonoTouch 为 iPhone 提供了这些 .NET 方法的实现。清单 5-2 显示了一些展示如何从表中读取数据的代码：

```
LISTING 5-2: Reading data from a table

string documents = Environment.GetFolderPath(Environment.SpecialFolder.Personal);
string db = Path.Combine(documents, "DatabaseName");
string strSql = "select Max(TweetDate) as MaxTweetDate, Count(Status) " +
    "as StatusCount from TwitterData;";
string output = String.Empty;
var conn = new SqliteConnection("Data Source=" + db);
SqliteDataReader dr;
var cmd = new SqliteCommand(strSql, conn);
conn.Open();
dr = cmd.ExecuteReader();
if (dr.HasRows == true) {
    while(dr.Read()) {
        output = "Number of records: " + Convert.ToString(dr["StatusCount"]) +
        " Most recent post date: " + Convert.ToString(dr["MaxTweetDate"]);
    }
} else {
    output = "No records found.";
}
conn.Close();
Status.Text = output;
```

在下载的 Sqlite/Main.cs 文件中找到

如您所见，可以使用您熟悉和理解的对象。您可以创建一个连接对象 SqliteConnection，然后创建一个 datareader。使用 datareader，您可以遍历返回的记录，并像在 .NET 应用程序中一样使用记录。

> 撰写本文时，SqliteDataAdapter 在调用 .Fill() 和 DataTable 时存在一个错误。此错误已被记录并提交到 MonoTouch bugzilla 系统，但尚未确定修复此错误的预计时间。

### 使用 SQL 语句获取数据

现在您知道如何从数据库表中读取数据，下一个显而易见的问题是“我如何将数据放入表中？”您的第一步是去获取一些数据。请按照以下步骤操作，并查看清单 5-3：

- 1. 调用 Twitter.com API 通过 XML 获取数据。
- 2. 使用 LINQ to XML 将数据转换为一组对象。使用这些对象，代码可以相对容易地处理数据。
- 3. 创建查询后，下一步是遍历结果。请记住，使用 LINQ 时，查询在需要数据之前不会执行。
- 4. 下一步是保存数据。这是在自定义编写的 SaveData 方法中完成的。

```
LISTING 5-3: Getting data from Twitter and saving it to SQLite

string url = "http://twitter.com/statuses/friends_timeline.xml";
HttpWebRequest request = (HttpWebRequest)HttpWebRequest.Create(url);
request.Method = "GET";
NetworkCredential credentials = new NetworkCredential(TwitterUserID, TwitterPassword);
WebResponse response = request.GetResponse();
StreamReader reader = new StreamReader(response.GetResponseStream());
string responseString = reader.ReadToEnd();
reader.Close();
XDocument document = XDocument.Parse(responseString);
var query = from e in document.Root.Descendants()
where e.Element("user") != null
select new UserStatusSvc
{
    StatusId = Convert.ToInt64(e.Element("id").Value),
    UserName = e.Element("user").Element("screen_name").Value,
    ProfileImage = e.Element("user").Element("profile_image_url").Value,
    Status = e.Element("text").Value,
    StatusDate = e.Value.ParseDateTime().ToString()
};
foreach(UserStatusSvc uss in query)
{
    SaveData(uss);
}
```

在下载的 SQLite/Main.cs 文件中找到

SaveData 方法执行简单检查以验证记录是否已存在。如果记录不存在，则将该记录插入表中。插入操作使用预处理语句和一组参数执行。请参见清单 5-4。如果记录已在本地存在，则不执行任何操作。

```
LISTING 5-4: Inserting data into SQLite

private void SaveData(UserStatusSvc uss)
{
    var documents = Environment.GetFolderPath(Environment.SpecialFolder.Personal);
    string db = Path.Combine(documents, DatabaseName);
    var conn = new SqliteConnection("Data Source=" + db);
    var sql = "SELECT COUNT(*) FROM TWITTERDATA WHERE STATUSID=" + uss.StatusId;
    var cmd = new SqliteCommand(sql, conn);
    try{
        conn.Open();
        var Count = Convert.ToInt32(cmd.ExecuteScalar());
        if (Count == 0) {
            var sqlStatusId = new SqliteParameter("@StatusId", uss.StatusId);
            cmd.Parameters.Add(sqlStatusId);
            var sqlTwitterId = new SqliteParameter("@TwitterId", uss.UserName);
            cmd.Parameters.Add(sqlTwitterId);
            var sqlStatus = new SqliteParameter("@Status", uss.Status);
            cmd.Parameters.Add(sqlStatus);
            var sqlTweetDate = new SqliteParameter("@TweetDate", uss.StatusDate);
            cmd.Parameters.Add(sqlTweetDate);
            sql = " insert into twitterdata (STATUSID, TWITTERID, STATUS, TWEETDATE) VALUES (" + "@StatusId, @TwitterId, @Status, @TweetDate)";
            cmd.CommandText = sql;
            cmd.ExecuteNonQuery();
        }
    }
    finally{
        if (conn.State != ConnectionState.Closed) {
            conn.Close();
        }
        conn.Dispose();
    }
    cmd.Dispose();
}
```

在下载的 SQLite/Main.cs 文件中找到

现在您能够将数据插入表中，处理其他操作也类似。更新和删除操作可以通过 SQLite 的命令对象轻松处理。命令可以是直接的 SQL 语句或预处理语句。两者都可行。警告：如果您选择使用简单的 SQL 语句，请不要让代码暴露于 SQL 注入攻击。

图 5-1 显示应用程序报告数据存在于您的 SQLite 数据库中。

### 升级策略

对于 Web 应用程序，通常只有一个需要管理的数据库实例。对于安装在 iPhone 上并使用 SQLite 的应用程序，数据库实例的数量与应用程序的安装数量相同。随着应用程序的新版本，很可能会有新版本



为了支持升级后应用程序中的新功能而对数据库架构进行调整。有哪些策略可以插入到应用程序中，以处理升级已部署的数据库？

### 原地升级

对于现有应用程序的数据库，一种策略是在表中跟踪应用程序的版本。通过跟踪数据库架构版本，应用程序可以在启动时检查版本。如果版本不是当前版本，可以通过针对数据库执行一系列 SQLite 命令来升级架构。此策略要求在每次启动应用程序时进行检查。此策略适用于复杂的数据库架构。

### 复制数据

原地升级方案要求每次启动应用程序时都进行检查。另一种选择是在启动时检查，如果架构不是正确的版本，则创建数据库的新实例并复制必要的数据。然后可以假设架构是正确的。此策略需要执行大量命令，并可能移动大量数据。必须执行的命令越多，移动的数据越多，出错的机会就越多。此选项适用于需要进行大量更改的应用程序。

![](img/8b5a616556444d23bb432b7d662a9d57_122_0.png)

图 5-1 必须执行的命令越多，移动的数据越多，出错的机会就越多。此选项适用于需要进行大量更改的应用程序。

### 远程存储数据

提到的两种选项——而且很可能还有其他选项——都会导致数据存储在应用程序中。两者都没有考虑到如果设备丢失或损坏会发生什么。存储数据问题的另一种选择是远程存储数据。下一节将重点介绍远程存储数据所需的 Web 服务支持。

### 使用远程数据

应用程序不再作为孤立的数据小岛存在。万物互联，或者将会互联。能够连接远程数据不仅是锦上添花，更是当今应用程序的必备要求。当我拿到第一部手机时，有各种各样的地方会丢失连接或没有信号。那些日子已经一去不复返了。在我经常去的所有地方都有信号连接，尽管当我被金属包围时（例如在健身房更衣室里）我仍会遇到问题。通常，远程数据问题被视为已解决的问题。本节将探讨通过 Internet 连接到数据服务的两种主要方式：SOAP 和 REST。两者都通过 HTTP 和端口 80 运行。存在其他用于交换数据的机制，但本节仅探讨这两种。

在编写本节时，我遇到的一个问题是使用我熟悉的代码创建示例。我最初的想法是使用 Twitter.com API 创建一系列示例。不幸的是，Twitter.com API 基于 REST，没有基于 SOAP 的 API。因此，没有针对 Twitter 的 ASMX 或 WCF 原生解决方案。我决定使用一些简单的 Web 服务来说明这些问题。ASMX Web 服务示例是通过 MonoTouch 网站及其示例找到的。WCF Web 服务示例也是基于通过 MonoTouch 网站找到的示例构建的；但是，WCF 服务在网络中的另一台计算机上运行。与许多其他开发人员交谈后，我发现大量新开发工作正在使用 WCF 进行；但是，目前有大量基于 ASMX 的 Web 服务在生产环境中使用，因此我决定添加一小节关于基于 ASMX 的 Web 服务的内容非常重要。

### 使用 SOAP

SOAP 是简单对象访问协议的缩写，是一种通过计算机网络以 Web 服务形式交换信息的机制。SOAP 高度依赖 XML。由于这种对 Web 标准和 XML 的依赖，SOAP 是一种自然工具，可以轻松地让不同系统进行通信。例如，基于 Windows 的系统可以轻松地与 UNIX 或大型机系统进行 HTTP 通信，而不需要通常与此类通信相关的沉重访问软件层。SOAP 的一个巨大优势是，开发人员熟悉在 Visual Studio 中创建和使用基于 SOAP 的 Web 服务。使用 .NET，有基于 ASMX 和 WCF 的 Web 服务支持 SOAP。

### 使用 ASMX Web 服务

ASMX Web 服务是 ASP.NET 中构建 Web 服务的第一种机制。ASMX Web 服务使用 Web 服务描述语言 (WSDL) 和 SOAP。在 MonoTouch 中使用 ASMX Web 服务的概念与在 MonoTouch 中运行 WCF Web 服务类似。

我手头没有可用的 ASMX Web 服务。与其创建一个并可能用示例应用程序对我的某个服务发起自己的 DDoS 攻击，不如使用一个允许将摄氏度转换为华氏度及其反向转换的简单 Web 服务。

下一个示例将介绍如何使用 MonoTouch 调用基于 ASMX 的 Web 服务。步骤如下：

- 1. 将 System.Web.Services.dll 程序集添加到您的项目中。
- 2. 在项目中添加对 Web 服务 WSDL 的引用。方法是右键单击项目并添加 URL 的位置。URL 是 http://www.w3schools.com/WebServices/TempConvert.asmx。添加 Web 引用对话框如图 5-2 所示。
- 3. 现在代码的引用已创建，可以针对该 API 进行编程。图 5-3 显示了针对 Web 服务公开的 API 进行编程。

![](img/8b5a616556444d23bb432b7d662a9d57_124_0.png)

图 5-2

![](img/8b5a616556444d23bb432b7d662a9d57_124_1.png)

图 5-3

设置完成后，请查看清单 5-5。

```
LISTING 5-5: Calling an ASMX service

public override bool FinishedLaunching (UIApplication app, NSDictionary options)
{
    Calculate.TouchUpInside += delegate(object sender, EventArgs e) {
        string TempC = TempInC.Text;
        www.w3schools.com.TempConvert tc = new www.w3schools.com.TempConvert();
        AsyncCallback ac = new AsyncCallback (FarenheitCallback);
        tc.BeginCelsiusToFahrenheit (TempC, ac, tc);
    };
    TempInC.EditingDidEndOnExit += delegate(object sender, EventArgs e) {
        TempInC.ResignFirstResponder();
    };
    window.MakeKeyAndVisible ();
    return true;
}

private void FarenheitCallback (IAsyncResult iar)
{
    www.w3schools.com.TempConvert tc = (www.w3schools.com.TempConvert)iar.AsyncState;
    string fahren = tc.EndCelsiusToFahrenheit (iar);
    InvokeOnMainThread (delegate {
        TempInf.Text = fahren;
    });
    Console.WriteLine("Temp: " + fahren);
}

Found in the ConsumeASMXWebService/Main.cs file of the download
```

请注意清单 5-5 中的以下几点：

- 在 FinishedLaunching 方法中，创建了一个委托来处理 Calculate 按钮的触摸。
- 在委托中，创建了一个表示 Web 服务的类并进行异步调用。异步 Web 服务调用的调用序列为 Method( param1, param2, ..., paramN, callback, state)。
- 第一组参数是传递给调用方法的参数。
- 下一个参数是方法完成时将被调用的方法。
- 最后一个参数是传递给回调的对象。
- 设置 EditingDidEndOnExit 事件并调用 ResignFirstResponder() 会在输入完成后隐藏键盘。
- 回调方法 FarenheitCallback 接受一个 IAsyncResult 参数。此参数用于获取传入的异步状态。
- 调用 EndCelsiusToFahrenheit 方法允许程序检索 Web 服务调用的结果。
- 最后的问题是如何将值返回到用户界面，以便数据可供用户使用。这是通过 InvokeOnMainThread 方法完成的。必须使用 InvokeOnMainThread 的原因是，Web 服务的响应在与主线程不同的线程中处理。要写入用户界面，命令必须写入主线程。
- 最后一行会将调试信息发送到连接的计算机。

![](img/8b5a616556444d23bb432b7d662a9d57_125_0.png)

图 5-4 显示了对 Web 服务进行异步调用的输出。

图 5-4

### 使用 Windows Communication Foundation (WCF)

本节探讨基于 WCF 的 Web 服务。WCF 随 .NET 3.5 发布，是一种用于构建面向服务的应用程序的 API。

Visual Studio 向开发人员隐藏了基于 SOAP 的 Web 服务的许多复杂性。其中一种复杂性是创建和生成 Web 服务代理。这些代理



允许开发人员生成和使用这些 Web 服务，就像它们是计算机上的本地库一样。不幸的是，iPhone 不允许在运行时动态生成代码。这给应用程序带来了一个问题，因为通常，我们现在必须手动生成代理。生成代理并使其运行的步骤如下：

- 1. 手动生成运行时代理。Silverlight 版本 3 随附一个用于生成代理的实用程序。该实用程序可在安装了 Silverlight 版本 3 的 Windows 系统上使用，并通过 C:\Program Files\Microsoft SDKs\Silverlight\v3.0\Tools\SLsvcUtil.exe /noConfig http://example.com/service.svc?wsdl 调用。结果是一个可在 MonoTouch 应用程序中使用的代理。生成的文件可以导入到 MonoDevelop 项目中。

- 2. 将生成的代理添加到您的项目中。

- 3. 向项目添加对 System.Runtime.Serialization、System.ServiceModel 和 System.ServiceModel.Web 的引用。

- 4. 针对该服务发出请求。方法的构造函数应使用 BasicHttpBinding 类型和终结点地址。

- 5. 在 Main.cs 文件（或任何调用代理类中代码的文件）中添加 System.ServiceModel 命名空间。

Listing 5-6 显示了用于调用在 WCF 中托管的远程方法的 MonoTouch 代码。

![](img/8b5a616556444d23bb432b7d662a9d57_126_0.png)

> 在下载的 WCFTestService/Main.cs 文件中找到。下载中的 WebServices 目录包含被调用的 WCF Web 服务。

请注意 Listing 5-6 中的以下内容：

- 在简单的按钮触摸释放事件上，会调用代码。

- 创建 AddNumberServiceClient 类。实例化该类时，BasicHttpBinding 作为绑定传递，并创建 EndPointAddress 并连同指向 WCF 服务的 URI 一起传递。

- 由于 WCF 服务是异步的，因此设置了完成事件。在此示例中，它正在调用一个定义的方法；不过，同样可以轻松地调用一个委托。

- 在回调中，通过传入的事件参数接收结果。

- 最后一步是对结果执行某些操作。在此示例中，代码将仅向用户显示数据。结果是调用 InvokeOnMainThread 以将数据放回 UI 中。

图 5-5 显示了对测试 WCF 服务的调用输出。

![](img/8b5a616556444d23bb432b7d662a9d57_127_0.png)

图 5-5

### 使用基于 REST 的 Web 服务

REST 代表表述性状态转移，是分布式系统（例如万维网）的通用架构。REST 架构由客户端和服务器组成。服务器处理来自客户端的请求。

基于 REST 的 Web 服务是运行在 HTTP 上并实现比 SOAP 更易读（且更简单）接口的 Web 服务。使用 REST 时，不需要代理或其他使 SOAP 有些复杂的东西。

基于 REST 的 Web 服务通常具有以下三个特性：

- 1. 资源的可寻址性。部分数据可通过 URL 获得。

- 2. 数据通过各种 HTTP 动词发送，例如 POST、GET、PUT 和 DELETE。这些动词通常用作：

  > GET：GET 操作会通过 URL 发送输入数据。这被视为数据请求。

  > POST：POST 操作会在请求正文中发送输入数据。POST 用于添加/插入数据。

  > PUT：PUT 操作会在请求正文中发送输入数据。PUT 用于更新数据。

  > DELETE：DELETE 操作会在请求正文中发送所有数据。DELETE 用于删除数据。

- 3. 数据可以以各种格式编码发送，例如文本、XML 和任何其他有效数据类型。官方上，这称为 MIME 类型。

> 虽然有些纯粹主义者会对此提出异议，但使用不同的 HTTP 动词执行 REST 风格操作可能有正当理由。此外，某些操作系统和设备不支持所有 HTTP 动词。此处的示例对操作使用 GET 和 POST 动词。

### 使用 JavaScript 对象表示法 (JSON)

大多数开发人员都熟悉用于数据交换的可扩展标记语言 (XML)。JSON 是一种类似技术；它是一种基于 JavaScript 脚本语言的数据交换格式。JSON 格式使用一系列大多数使用 C 系列语言的程序员都熟悉的约定。JSON 建立在两个概念之上：

- 数据作为一系列名称-值对传输。值可以是单个值或一系列值，例如数组。

- 数据存储在可以视为序列的结构中。

由于这些概念被广泛接受，因此几乎所有现代编程语言都可用这些概念。因此，几乎所有编程语言都对 JSON 有一定的支持。在 .NET 中，Microsoft 通过随 2007 年发布的 ASP.NET 2 AJAX 库一起提供的支持引入了对 JSON 的支持。现在，得益于 WCF、流行的 JSON.NET 库以及各种其他库，程序员在 .NET 中有多种 JSON 选项。

以下是 JSON 数据包的示例：

```
{
    "id": {
        "UserName": "tiger",
        "PassWord": "scott",
        "AppKey": "blah"
    },
    "TwitterId": "wbm",
    "PageIndex": "1"
}
```

在此示例中，显示了三个参数：

- id：此对象内部有三个属性：
  - UserName：UserName 属性的值为 tiger。
  - PassWord：PassWord 属性的值为 scott。
  - AppKey：AppKey 属性的值为 blah。
- TwitterId：TwitterId 属性的值为 wbm。
- PageIndex：PageIndex 属性的值为 1。

### 检索数据

本节介绍如何使用 Twitter 搜索 API 从 Twitter 获取数据。

### 使用 LINQ to XML

语言集成查询 (LINQ) 是一组方法、操作、规则和类型，允许在 Visual Basic 或 C# 等 .NET 语言中查询数据。LINQ 随 .NET 3.5 Framework 一起发布，Mono 项目中存在对多个数据提供程序的 LINQ 支持。

LINQ to XML 是一种技术，允许将 XML 文档转换为 XElement 对象，根据某些条件进行查询，并转换为对象集合。查询在本地执行引擎中执行。

Listing 5-7 显示了从 Twitter 查询数据的简单示例：

```
LISTING 5-7: Retrieving data from Twitter

private Dictionary<int, TCController> controllers;
private String[] str;
public void SearchByTerm(string SearchTerm)
{
    string strUrl = "http://search.twitter.com/search.atom?q=";
    SearchTwitterResult sr = new SearchTwitterResult();
    if ( controllers == null )
    {
        controllers = new Dictionary<int, TCController>();
    }
    List<SearchTwitterResult> strl = new List<SearchTwitterResult>();
    if ( (!String.IsNullOrEmpty(SearchTerm)) )
    {
        strUrl += SearchTerm;
        XDocument xdoc = XDocument.Load(strUrl);
        Console.WriteLine("Document Loaded.");
        XNamespace atomNS = "http://www.w3.org/2005/Atom";
        XNamespace google = "http://base.google.com/ns/1.0";
        var query = from tweet in xdoc.Descendants(atomNS + "entry")
        where tweet != null
        select new SearchTwitterResult
        {
            TwitterUri = tweet.Element(atomNS + "author").Element(atomNS + "uri").Value,
            TwitterName = tweet.Element(atomNS + "author").Element(atomNS + "name").Value,
            StatusDate = Convert.ToDateTime(tweet.Element(atomNS + "published").Value),
            Status = tweet.Element(atomNS + "title").Value,
        });
        Console.WriteLine("Query formed.");
        strl = query.ToList();
        Console.WriteLine("Query Completed.");
        Console.WriteLine("Records stored: " + strl.Count);
        str = strl.ToArray();
    }
}
public class SearchTwitterResult
{
    public string TwitterName { get; set; }
    public string TwitterUri { get; set; }
    public string Location { get; set; }
    public string Status { get; set; }
    public DateTime StatusDate { get; set; }
    public string Source { get; set; }
    public double? Latitude { get; set; }
    public double? Longitude { get; set; }
}
```

在下载的 RemoteData/Main.cs 和 RemoteData/UserStatusSrc.cs 文件中找到。

在此示例中，根据特定术语对 Twitter 搜索 API 进行查询。该术语通过用户界面输入，数据传递到 Twitter 搜索 API。以编程方式的步骤如下：

- 1. 通过调用 XDocument.Load(...) 加载数据。XDocument.Load() 方法是同步方法。

- 2. 针对 XDocument 形成查询。执行查询时，数据从 XML 格式转换为对象集合。

- 3. 在枚举结果时执行 LINQ 查询。调用 .ToList() 方法以导致检索数据。

此列表中的几段代码可能看起来奇怪或不合时宜，但它们存在是有原因的。这些对象和代码行如下：

- > if (controllers == null) 部分：对于 UITableView，应缓存 UITableCells 的控制器。controllers 对象是一个包含 UITableCells 控制器的 Dictionary。

- > 执行检查以验证是否传入了字符串。在示例代码中，这其实并非必要。

- > 结果如图 5-6 所示。

您可能已经注意到，上述代码以同步方式发出请求。执行同步操作有一个缺点。在无线网络上执行同步操作可能不是一种可靠的机制。如果连接不可靠，应用程序可能会冻结超过 iPhone 自行设定的 20 秒限制。结果将是 iPhone 检测到超时并关闭应用程序。绕过此问题的最简单方法是异步执行操作。以下是 MonoTouch 中异步操作的一些示例。

![](img/8b5a616556444d23bb432b7d662a9d57_130_0.png)

图 5-6





### 使用异步数据检索

执行对基于 REST 的 Web 服务的异步调用是可行的。尽管 iPhone 在多任务处理第三方应用程序方面受到限制，但可以通过 MonoTouch 进行异步调用。以异步方式调用基于 REST 的 Web 服务，是绕过 iPhone 在应用程序中执行代码时 20 秒时间限制的简便方法。另一个优点是，这通过与 .NET 中完全相同的 API 来完成。开发者很可能熟悉 .NET 的异步编程方法，即调用 BeginXXX/EndXXX。

```
LISTING 5-8: Calling a REST web service asynchronously

void HandleGetDataTouchUpInside (object sender, EventArgs e)
{
    string Url = "http://www.twtmstr.com/WebServices/RemoteAPI.svc/GetUserTimeLine";
    string Body = "{\"id\":{\"UserName\":\"<userid>\",\"Password\":\"<pwd>\",\"AppKey\":\"<blah>\",\"TwitterId\":\"<twm>\",\"PageIndex\":\"<i>\"}}";
    Byte[] byteData = UTF8Encoding.UTF8.GetBytes(Body);
    try
    {
        // Create the web request
        HttpWebRequest request = WebRequest.Create(Url) as HttpWebRequest;
        request.ContentLength = Body.Length;
        // Set type to POST
        request.Method = "POST";
        request.ContentType = "text/json";
        // Write the parameters
        StreamWriter stOut = new StreamWriter(request.GetRequestStream(),
        System.Text.Encoding.ASCII);
        stOut.Write(Body);
        stOut.Close();
        request.BeginGetResponse(new AsyncCallback(ProcessHttpResponse), request);
    }
    catch (WebException we)
    {
        Console.Error.WriteLine("Exception: " + we.Message);
    }
}
```

位于下载包的 RemoteData/Main.cs 文件中。

以下是此代码的具体内容：

- 设置要调用的 URL。此 URL 指向基于 REST 的 WCF 服务。此方法将返回一组用户状态，并具有以下签名：

```
[OperationContract]
UserStatusSvc GetUserTimeLine(LoginData id, string TwitterId, int PageIndex);
```

- 由于需要向应用程序提供用户 ID/密码信息，因此确定这是一个安全漏洞。结果，需要使用 POST。

- 设置一个正文以传递信息。此正文包含传递给方法的内容。

- 正文是手动设置的。另一种处理方法是使用可序列化/反序列化 JSON 的库。

- HTTP 请求设置为 JSON MIME 类型。

- HTTP 请求以异步方式发出。设置了一个回调，以便当 Web 服务返回数据时，调用一个方法来处理返回的数据。

- ProcessHttpResponse 方法获取从 Web 服务返回的结果。

- 在 ProcessHttpResponse 回调方法（清单 5-9）中有两点需要注意：
  - JSON 序列化通过与 ASP.NET 2 AJAX 兼容的 Mono JavaScript 序列化程序执行。使用此序列化程序时，属性名称必须匹配，以便属性能够传递。也可以使用其他 JSON 序列化程序。
  - 在检索数据后，关闭 HttpWebResponse 很重要。

![](img/8b5a616556444d23bb432b7d662a9d57_132_0.png)

#### 清单 5-9：处理从异步调用的 Web 服务返回的回调

```
private void ProcessHttpResponse(IAsyncResult iar)
{
    HttpWebRequest request = (HttpWebRequest)iar.AsyncState;
    HttpWebResponse response = (HttpWebResponse)request.EndGetResponse(iar);
    Console.Error.WriteLine("Get response.");
    System.IO.StreamReader strm = new System.IO.StreamReader(response.GetResponseStream());
    string responseString = strm.ReadToEnd();
    responseString = responseString.Replace("(\"GetUserTimeLineResult\":*", String.Empty);
    responseString = responseString.Substring(0, responseString.Length - 1);
    response.Close();
    Console.Error.WriteLine("response: * " + responseString);
    JavaScriptSerializer ser = new JavaScriptSerializer();
    List<TwitterStatusVc> usr = ser.Deserialize<List<TwitterStatusVc>>(responseString);
    Console.Error.WriteLine("Count: * " + usr.Count.ToString());
}
```

位于下载包的 RemoteData/Main.cs 文件中。

现在回调已处理，您有一组可以使用的对象。尽管此代码只会向 Mono 调试器输出已返回一组对象，但可以将数据保存为其他格式，例如 SQLite，在 UITableView 中向用户呈现，或以任何一组方式进行处理。

### 使用 POST 发布数据

现在您已了解如何从服务获取数据，需要更仔细地了解如何将数据发布到服务。在此示例中，您将了解如何使用 JSON 将数据发布到服务。

首先了解服务的背景：TwtMstr 是一项为使用 Twitter 作为社交媒体工作一部分的企业提供多种增强功能的服务。TwtMstr 公开了一组基于 REST 的 JSON Web 服务，允许第三方应用程序与其集成。TwtMstr 提供的一项功能是能够安排推文在未来的某个时间发布到 Twitter。

清单 5-10 显示了一些示例代码，用于安排将来发布一条帖子。该代码将安排在一小时后发布一条帖子。

```
LISTING 5-10: Posting data asynchronously

void HandleTweetTouchUpInside (object sender, EventArgs e)
{
    string Url = "http://www.twtmstr.com/WebServices/RemoteAPI.svc/ScheduleMessage";
    string DateToPost = DateTime.Now.AddHours (1).ToString ("MM/dd/yyyy");
    string TimeToPost = DateTime.Now.AddHours (1).ToString ("HH:mm");
    string Body = "{\"Id\":\"1\",\"UserName\":\"\\xxxx\",\"Password\":\"yyyyyy\","
    + "\"TwitterId\":\"zzzzzz\","
    + "\"ReplyStatusId\":\"\\\\\\\", \"DateToPost\":\"\\\" + DateToPost + "\\\","
    + "\"TimeToPost\":\"\\\" + TimeToPost + "\\\", \"TweetText\":\"\\\" + TweetText.Text + "\\\" \"}";
    Byte[] ByteData = UTF8Encoding.UTF8.GetBytes (Body);
    // Create the web request
    HttpWebRequest request = WebRequest.Create(Url) as HttpWebRequest;
    request.ContentLength = Body.Length;
    // Set the method
    request.Method = "POST";
    request.ContentType = "text/json";
    // Write the parameters
    StreamWriter stOut = new StreamWriter(request.GetRequestStream(),
    System.Text.Encoding.ASCII);
    stOut.Write(Body);
    stOut.Close();
    request.BeginGetResponse(new AsyncCallback(ProcessHttpResponseAndForget), request);
}
```

位于下载包的 RemoteData/Main.cs 中。

请注意代码中的以下内容：

- 您创建用于调用此方法的 URL。这存储在 `url` 变量中。
- 代码创建要发布的日期和时间。在此简单示例中，日期和时间是单独的控件，并分别传递给方法。
- 创建方法的正文。理想情况下，这应使用将被序列化的自定义对象来完成。此处展示它仅是为了显示内容。正文被放入字节数组中。

- 创建了一个 HttpWebRequest，并设置了多个属性。关键是 Method 和 ContentType。Method 设置为 POST，ContentType 设置为 JSON 数据包。

- 最后，调用 BeginGetResponse()。这会导致以异步方式发出 Web 请求。

- 当响应返回时，会调用 ProcessHttpResponseAndForget() 方法。该方法处理回调事件。

- ProcessHttpResponseAndForget() 方法（如下面的代码块所示）除了在请求完成时关闭 Web 请求外，不做其他事情。

```
private void ProcessHttpResponseAndForget(IAsyncResult iar)
{
    HttpWebRequest request = (HttpWebRequest)iar.AsyncState;
    HttpWebResponse response;
    response = (HttpWebResponse)request.EndGetResponse(iar);
    Console.Error.WriteLine("get response.");
    System.IO.StreamReader strm = new System.IO.StreamReader(
    response.GetResponseStream());
    string responseString = strm.ReadToEnd();
    response.Close();
}
```

图 5-7 显示，为提供的用户 ID 已成功将记录插入 TwtMstr。

![](img/8b5a616556444d23bb432b7d662a9d57_134_0.png)





### 负责任地使用 Web 服务

现在你已经学习了如何在 MonoTouch 中以各种形式使用 Web 服务，让我们来看看一些问题。Web 服务是很好的工具，用于：

- 构建在 Internet 上运行的应用程序。因为它们通过端口 80 运行，通信被阻塞的可能性非常小。
- 保持信息集中。
- 轻松允许不同系统进行通信。

与此同时，Web 服务也有其缺点。通过无线使用 Web 服务的一些缺点是：

- Web 服务往往较慢。以文本格式（如 JSON 或 XML）发送信息，可能比通过二进制/压缩协议发送相同信息更慢。
- 无线通信往往不可靠。
- 在众多网络（即 Internet）上发送数据往往不可靠。

因此，请记住以负责任的方式使用 Web 服务非常重要：

- 在发送到 Web 服务以及发回 iPhone 的数据量上要高效。没有理由让 iPhone 或与 Web 服务的连接过度负担。
- iPhone 等待用户代码执行完成的时间限制为 20 秒。20 秒后，正在执行的代码将终止。因此，调用 Web 服务时，异步调用或在另一个线程中调用 Web 服务是合理的。

### 摘要

本章介绍了 iPhone 上的数据策略。通过使用这些技术，开发者可以构建在没有网络连接时也能运行的原生应用程序。你已经学习了如何：

- 在 iPhone 上设置 SQLite 本地数据库
- 在 iPhone 上针对 SQLite 数据库运行命令
- 在 iPhone 上使用基于 SOAP 的 Web 服务
- 在 iPhone 上使用基于 REST 的 Web 服务

当他们添加调用 Web 服务的功能时，iPhone 开发者及其应用程序可以与中央数据存储集成。这允许应用程序的用户与其他用户进行交互。例如，iPhone 上的 Twitter 用户可以与其他 Twitter 用户交互，而无需访问 Twitter.com 网站。通过利用 iPhone 的功能，开发者可以创建为用户提供更多功能，并且在连接 Internet 及其数据源时更能抵御问题的应用程序。

## 使用表格显示数据

### 本章内容

- 在表格中显示信息
- 使用表格进行导航
- 利用 UITableView 的内置编辑功能
- 向表格添加搜索栏

大多数程序员将“表格”可视化为网格：一组用于显示类似电子表格的结构化信息的行和列。C#/.NET 开发者可能会想到他们专业领域（WinForms、ASP.NET 或 WPF）中的 DataGrid 或 GridView 控件。

iPhone 上的表格更像是 ASP.NET 中的 Repeater 控件，带有几乎无限灵活的 ItemTemplate。两个关键类是 UITableView 和 UITableViewCell。两者都提供了有用的默认功能，并可以通过 Interface Builder 或代码进行高度自定义，以生成你所能想象的几乎任何结构化内容显示。配合 UINavigationController 来帮助管理多级导航，UITableView 构成了你熟悉的许多 iPhone OS UI 的基础。表格以及你在 iPhone OS 中如何使用和管理它们，就是本章的全部内容。

![](img/8b5a616556444d23bb432b7d662a9d57_137_0.png)

### 图 6-1

创建这些用户界面所需的主要类是 UITableView 及其关联的 UITableViewSource 委托。在超出内置选项自定义显示时，也会使用 UITableViewCell，而 UISearchBar 和 Search Display Controller 提供了一种简单的方法来设置带有表格中结果的搜索功能。UITableView 还可以与 NavigationController 结合使用，以便在带有内置“后退”功能的选项层次结构中进行导航。

### 在表格中显示数据

最简单的表格形式使用内置单元格样式在屏幕上渲染数据列表。在 MonoDevelop 中创建一个名为 Tables01 的新解决方案，使用 Interface Builder 将一个 UITableView 拖到主窗口，并为其创建一个名为 Table 的出口。将清单 6-1 中的代码添加到 Main.cs 以创建一个基本表格。代码的关键方面是：

- 创建一些要显示的数据，在此示例中是一个名为 colors 的简单字符串数组。表格的数据可以来自任何地方——硬编码列表、数据库查询或 Web 服务调用。
- 将 UITableView.Source 属性设置为自定义 UITableViewSource 子类的实例，传递对正在显示的数据的引用。这是委托模式的关键——UITableView 实例“询问” UITableViewSource 它渲染所需的信息，包括行数以及每个单元格中要显示的视图对象。
- 在 UITableViewSource 子类中实现两个必需的方法：
  - RowsInSection：告诉表格显示整个数据集需要多少行。
  - GetCell：表格在渲染用户界面时调用。在这里，你每次只需创建一个新的 UITableViewCell 并将数据分配给 TextLabel。请注意，你将重用标识符“mycell”传递给构造函数——它在此代码中未在其他地方使用，但在本章后面的较大表格中变得非常重要。

```
LISTING 6-1: Basic table display (Tables01/Main.cs)
using System;
using System.Collections.Generic;
using System.Linq;
using MonoTouch.Foundation;
using MonoTouch.UIKit;
namespace Tables01
{
    public class Application
    {
        static void Main(string[] args)
        {
            UIApplication.Main(args);
        }
    }
    public partial class AppDelegate : UIApplicationDelegate
    {
        // This method is required in iPhoneOS 3.0
        public override void FinishedLaunching(UIApplication app, NSDictionary options) {}
        private List<string> colors;
        public override bool FinishedLaunching
        (UIApplication app, NSDictionary options)
        {
            colors = new List<string>
            {"Red","Orange","Yellow","Green","Blue","Indigo","Violet"};
            Table.Source = new MyTableViewSource (colors);
            window.MakeKeyAndVisible ();
            return true;
        }
        // Replaces/combines UITableViewDataSource and UITableViewDelegate
        private class MyTableViewSource : UITableViewSource
        {
        private List<string> rows;
        public MyTableViewSource (List<string> list)
        { // store the data in this class
        rows = list;
        }
        public override int RowsInSection (UITableView tableview, int section)
        { // tell the table how many rows will be needed
        return rows.Count;
        }
        public override UITableViewCell GetCell
        (UITableView tableView, NSIndexPath indexPath)
        { // we will learn what "mycell" is for later...
        UITableViewCell cell = new
        UITableViewCell(UITableViewCellStyle.Default,"mycell");
        cell.TextLabel.Text = rows[indexPath.Row];
        return cell;
        }
        }
    }
```

你的数据“格式”（例如，你使用的底层类或集合类型）并不重要，因为你负责确定行数，并通过 getCell 方法指示表格如何显示每一行。这个非常简单的代码的结果如图 6-2 所示。

![](img/8b5a616556444d23bb432b7d662a9d57_139_0.png)

### 图 6-2

> 如果你正在转换 Objective-C 示例或阅读 Apple 的文档，你会发现对 UITableView 的 Delegate 和 DataSource 属性的引用。在 Objective-C 中，UITableViewDelegate 和 UITableViewDataSource 是可以由同一类实现的协议，但在 C# 中它们被公开为抽象类，这意味着你必须为每个表格实现两个子类。
> 
> 在 MonoTouch 中，这两个类的属性和方法已“合并”到 UITableViewSource 中，以方便 C# 开发者。MonoTouch 允许你使用任一方法：仅实现 UITableViewSource 或同时实现 UITableViewDelegate 和 UITableViewDataSource。功能上没有区别——在本章中仅使用了 UITableViewSource 方法，因为它涉及的输入较少。

### 选择单元格

UITableView 提供了大量默认功能，几乎不需要额外编码——该示例已经通过继承默认字体和文本设置并支持平滑滚动而表现得像 iPhone OS 应用程序。响应用户触摸单元格只需几行代码——首先在 UITableViewSource 子类中创建这个辅助方法以弹出消息：

```
public void ShowAlert (string title, string message)
{
    using(var alert=new UIAlertView(title,message,null,"OK",null))
    {
        alert.Show();
    }
}
```

然后在 UITableViewSource 子类中实现 RowSelected 方法。NSIndexPath 对象包含所选行的信息——Row 属性告诉你用于从 rows 数组中检索值的索引：

```
public override void RowSelected
    (UITableView tableView, NSIndexPath indexPath)
{
    ShowAlert("RowSelected", "You selected *" + rows[indexPath.Row]);
}
```

> NSIndexPath 的实例包含足够的信息来识别 UITableView 中的特定行。在这些简单示例中仅使用了 Row 属性，但当使用分组时（本章后面），还需要 Section 属性。

当表格单元格被触摸时，你可以采取许多操作：向单元格添加标记、打开新视图、在应用程序中导航到其他位置，或者你能想到的任何其他操作。本章后面将介绍其中一些其他操作。





UITableView 提供的另一种“行选择”类型是 DetailDisclosureButton，最常见于电话应用程序。此用户界面元素具有特殊含义：它表示触摸单元格的主体部分可以执行一个操作（例如，发起电话呼叫），而触摸蓝色圆圈箭头则执行不同的操作（例如，打开联系人详细信息）。要使用此功能，请在 GetCell 方法中设置单元格的 Accessory 属性。

```
cell.Accessory = UITableViewCellAccessory.DetailDisclosureButton;
```

并在 UITableViewSource 子类中实现此方法：

```
public override void AccessoryButtonTapped
(UITableView tableView, NSIndexPath indexPath)
{
    app.Alert ("AccessoryButton", "You tapped "+indexPath.Row);
}
```

图 6-3 展示了 RowSelected 和 AccessoryButtonTapped 方法的实际效果——触摸行会调用 RowSelected，触摸 DetailDisclosureButton 会调用 AccessoryButtonTapped，因此你可以响应行的两个不同操作。

![](img/8b5a616556444d23bb432b7d662a9d57_141_0.png)

FIGURE 6-3

除了特殊的 DetailDisclosureButton 之外，如表 6-1 所示，cell.Accessory 还有另外两个可能的值，每个值在 iPhone 人机界面指南中都有特定用途。

TABLE 6-1: UITableViewCellAccessory 选项

| 类型 | 说明 |
| :--- | :--- |
| None | 默认值 — 不显示任何附件。此单元格要么是只读数据，要么响应触摸。 |
| Checkmark | 用于指示表格中的单选或多选。不要使用蓝色选中状态——它仅旨在作为单元格已被触摸的可视指示器。 |
| Disclosure | 简单的灰色 > 箭头，通常用于指示触摸此单元格会导致某种导航。 |
| DetailDisclosure | 带有小白色 > 箭头的蓝色圆圈，表示触摸此附件的行为与触摸单元格其余部分有 *不同行为*。 |

### 更改单元格布局

如果无法在每个单元格中包含一些额外文本或图像，表格将相当乏味。有四种预定义布局可用（参见表 6-2），内置应用程序使用这些布局。

TABLE 6-2: UITableViewCellStyle 选项

| 样式 | 说明 |
| :--- | :--- |
| Default | 显示单个黑色 TextLabel 和文本左侧的可选图像。不支持 DetailTextLabel。此样式用于 iPod 应用程序。 |
| Subtitle | 显示两个左对齐字段：TextLabel 使用较大的黑色文本；DetailTextLabel 使用较小的灰色文本。可选地在两个标签左侧添加图像。此样式用于 iPod 应用程序。 |
| Value1 | TextLabel 比 Default 更小，右对齐且为蓝色。DetailTextLabel 左对齐且为黑色。不支持图像。此样式用于联系人列表。 |
| Value2 | TextLabel 为左对齐黑色文本。DetailTextLabel 为右对齐蓝色文本。不支持图像。此样式用于设置应用程序。 |

> 使用这些样式时，请勿尝试设置不支持的属性（例如，Default 不支持 DetailTextLabel；Value1 不支持 ImageView），因为这会导致 null 引用异常。

本章代码下载文件夹 Tables02 包含七张 PNG 图像（每种颜色一张），并且 Color 类中添加了一个额外的 Hex 属性来演示不同的样式。在 GetCell 方法中更改每个 UITableViewCell 的实例化，以使用不同的样式，如下所示：

```
var cell = new UITableViewCell (UITableViewCellStyle.Subtitle,
                                "mycell");
MyColor display = sectionColors[indexPath.Section][indexPath.Row];
cell.TextLabel.Text = displayName;
cell.DetailTextLabel.Text = display.Hex;
cell.ImageView.Image = UIImage.FromFile(display.Name + ".png");
```

图 6-4 展示了使用上述代码的四种不同单元格样式选项，以及内置应用程序中每种样式的示例。

![](img/8b5a616556444d23bb432b7d662a9d57_143_0.png)

FIGURE 6-4

内置视图的视觉样式（如文本字体大小和颜色）也可以在 GetCell 中更改，如下所示：

```
cell.DetailTextLabel.Font = UIFont.SystemFontOfSize(20);
cell.DetailTextLabel.TextColor = new UIColor(0, 0, 255, 255); //blue
```

### 呈现分组数据

像前面示例中使用的七种颜色这样的短列表易于导航且不太可能导致性能问题。但是，当您需要显示数十、数百或数千行（例如，iPod 应用程序中的歌曲列表）时，需要编写更多代码以确保您的应用程序响应迅速并遵循 iPhone 人机界面指南。为解决这些问题，您需要：

- 在表格中实现可重用的单元格对象
- 使用分组和可能的索引来使表格更易于导航

每当有新行滚动到视图中时，就会调用 GetCell 方法，因此清单 6-1 中显示的代码会为每个进入视图的行返回一个新的 UITableViewCell 对象。在 iPhone 尺寸屏幕上，使用默认布局和单元格大小的表格仅显示大约 10 行，但如果不重用单元格对象，滚动非常长的列表时可能会创建数百（或数千）个对象——您的应用程序将变慢并可能耗尽内存。

iPhone OS 为这个问题提供了一个巧妙的解决方案，类似于 .NET/WPF 开发者熟悉的 VirtualizingStackPanel。当一行移出屏幕时，该行的视图对象会被放入重用队列中，UITableView 提供一个方法在创建新对象之前先在此队列中查找对象。下面的代码展示了使用此方法的改进版 GetCell 方法：

```
public override UITableViewCell GetCell
(UITableView tableView, NSIndexPath indexPath)
{
    UITableViewCell cell = tableView.DequeueReusableCell("mycell");
    if (cell == null)
    {
        // none to re-use, create a new object
        cell = new UITableViewCell (UITableViewCellStyle.Value1,"mycell");
    }
    Element display = sectionElements[indexPath.Section][indexPath.Row];
    cell.TextLabel.Text = display.Symbol;
    return cell;
}
```

DequeueReusableCell 方法会询问表格是否有任何可重用的闲置 UITableViewCell 对象，如果没有可用对象则返回 null。在这种情况下，您的代码会创建一个新的 UITableViewCell 对象并在方法末尾返回它（如果滚出屏幕，最终会放回队列中）。

"mycell" 参数用于区分可以互换重用的单元格布局。由于此示例只有一个单元格布局，您将相同的字符串传递给 UITableViewCell 构造函数和 DequeueReusableCell。Messages 应用程序使用表格显示每个对话，带有灰色和绿色的“气泡”单元格，这些单元格需要不同的标识符，因为当您需要灰色单元格时，显然无法重用绿色单元格。在这种情况下，您可能会先检查 indexPath 的内容以确定所需的单元格类型，并可能使用 "greycell" 或 "greencell" 标识符出队或实例化不同的 UITableViewCell 实现。您选择的实际字符串并不重要；重要的是不同的单元格布局具有不同的标识符。

为了演示 DequeueReusableCell 和分组/索引，接下来的几个示例使用一个 Elements 集合（此处太长，无法重印），该集合包含在本章的代码下载中（文件夹 Tables03）。集合的初始化如下所示：

```
elements = new List<Element>(){
    new Element(Name="hydrogen", Number="1", Symbol="H", Family="Hydrogen"),
    new Element(Name="helium", Number="2", Symbol="He", Family="Noble gas"),
    // etc...
}
```

在大多数情况下，您在表格中呈现的数据将是像此 Elements 列表这样的单一扁平结构。使用 UITableView 的分组功能需要您重新组织数据，以便您的 UITableViewSource 委托可以告诉表格要显示多少个组以及每个组中有多少个项目。

图 6-5 展示了用于普通表格和分组表格的数据结构之间的差异。对于前面的示例，简单的数组足以显示表格，因为有一个


“隐式”单一部分和行索引足以标识每个单元格。当使用分组时，UITableView 使用 Section 和 Row 来标识每个单元格（NSIndexPath 的两个属性），因此二维数组类型的结构效果更好。

![](img/8b5a616556444d23bb432b7d662a9d57_145_0.png)

图 6-5

清单 6-2 包含一个使用 LINQ 创建符合 Section-Row 层次结构的 SortedDictionary 的 UITableViewSource 实现示例，从而轻松显示分组：

- 在 MyTableViewSource 的构造函数中，Element 对象列表被转换为两级层次结构：
  - 首先，它使用 Distinct LINQ 查询和 Sort() 方法提取每个组的条件，以创建每个 Element 首字母的数组。这将创建部分标题列表，用于填充索引栏，并在下一步中帮助将 Element 分组。
  - 然后，它遍历 Element 以创建一个 SortedDictionary，其中键是起始字母的整数位置，元素是要在该组中显示的 Element 对象集合。

结果是两个集合，可以使用整数参数轻松引用部分号和行号。

- NumberOfSections: 要显示的组数。
- TitleForHeader: 组的显示名称，在此情况下为字母表中的一个字母。
- RowsInSection: 返回指定组中的项目数。
- RowSelected: 之前的简单示例仅检查 indexPath.Row 来确定触摸了哪个单元格。现在您的单元格已分组，您还需要检查 indexPath.Section 值。
- GetCell: 与 RowSelected 方法类似，您现在需要检查 IndexPath 的 Row 和 Section 属性。

#### 清单 6-2: 分组数据表 (Tables03\Main.cs)

```csharp
private class MyTableViewSource : UITableViewSource
{
    private AppDelegate app;
    private List<string> sectionTitles;
    private SortedDictionary<string, List<Element>> sectionElements
        = new SortedDictionary<string, List<Element>>();

    public MyTableViewSource (AppDelegate appDelegate, List<Element> list)
    {
        sectionTitles = (from c in list
                         select c.StartsWith).Distinct().ToList();
        sectionTitles.Sort();

        foreach (var c in list)
        {
            // 'group' elements together into alphabet
            // int sectionNum = sectionTitles.IndexOf(c.StartsWith);
            if (sectionElements.ContainsKey(sectionNum))
                sectionElements[sectionNum].Add(c);
            else
                sectionElements.Add(sectionNum, new List<Element> (c));
        }

        app = appDelegate;
    }

    public override int NumberOfSections (UITableView tableView)
    {
        // ie. 26 if you were using the English alphabet
        return sectionTitles.Count;
    }

    public override string TitleForHeader (UITableView tableView, int section)
    {
        // ie. "A", "B", "C", etc if you were using the alphabet,
        // but could also be a word/heading
        return sectionTitles[section];
    }

    public override int RowsInSection (UITableView tableview, int section)
    {
        return sectionElements[section].Count;
    }

    public override void RowSelected (UITableView tableView, NSIndexPath indexPath)
    {
        Element display = sectionElements[indexPath.Section][indexPath.Row];
        app.ShowAlert ("RowSelected", "You selected " + display.Name);
    }

    public override UITableViewCell GetCell (UITableView tableView, NSIndexPath indexPath)
    {
        UITableViewCell cell = tableView.DequeueReusableCell ("mycell");
        if (cell == null)
        {
            cell = new UITableViewCell (UITableViewCellStyle.Value2, "mycell");
        }

        Element display = sectionElements[indexPath.Section][indexPath.Row];
        cell.TextLabel.Text = display.Symbol;
        cell.DetailTextLabel.Text = display.Name;

        return cell;
    }
}
```

### 添加索引

添加索引（表格右侧的字母列表，可让您直接跳转到表格的任何部分）与实现一个方法一样简单，用于描述每个部分应显示哪些值：SectionIndexTitles。您有责任确保此数组中的元素数量与数据中的组数相同。

```csharp
public override string[] SectionIndexTitles (UITableView tableView)
{
    // for the right-vertical index: preferably only one character
    // i.e. "A", "B", "C", etc. if you were using the alphabet
    return sectionTitles.ToArray();
}
```

在 iPhone 尺寸的设备上，索引的垂直空间有限，因此请仔细选择索引策略——索引最常用于显示字母表（例如在“联系人”和“iPod”应用程序中）。项目太少会显得稀疏且用户不熟悉；项目太多则会拥挤且无法使用。图 6-6 显示了带有和不带索引的表格——使用索引可以更轻松地快速滚动到“Z”。

![](img/8b5a616556444d23bb432b7d662a9d57_147_0.png)

> 要显示内置应用程序在其索引中使用的搜索放大镜，请将 “(search)” 作为 SectionIndexTitles 数组的一个元素返回。这相当于在 Objective-C 中使用常量 UITableViewIndexSearch。

### 分组表格样式

在 Interface Builder 中放置 UITableView 时，它默认为之前示例中显示的 Plain 样式。还有另一种样式——Grouped——它在分组元素之间提供了更直观的关联。Grouped 样式可用于长列表，但也常用于显示包含短列表的表格（这些列表可能包含不相关的信息，例如在“设置”应用程序中）。

由于表格的样式在其初始化期间设置，因此 Style 属性为只读，无法在 FinishedLaunching 中更改。除非您在代码中创建 UITableView（超出了本章的范围），否则应在设计窗口时在 Interface Builder 中选择样式（如图 6-7 所示）。

![](img/8b5a616556444d23bb432b7d662a9d57_148_0.png)

图 6-7

UITableView 还允许在每个部分的末尾显示页脚。它可以在 Plain 和 Grouped 样式中添加，尽管与 Grouped 表格搭配效果更好。您可以使用委托类中的另一个方法轻松向表格添加页脚：TitleForFooter。

```csharp
public override string TitleForFooter (UITableView tableView, int section)
{
    int count = sectionElements[section].Count;
    return String.Format("{0} elements start with {1}*",
        count, sectionTitles[section]);
}
```

分组表格通常不用于字母分组，而更多用于显示较小的数据集或表格用于显示表单的情况。《iPhone 人机界面指南》指出，您不应与分组表格样式一起使用索引（即实现 SectionIndexTitles）。

### 自定义单元格布局

除了图 6-4 中显示的四个内置单元格布局之外，还有许多其他示例（内置和第三方）的表格具有更复杂的单元格布局。这些布局可以通过创建自定义 UITableViewCell 并在 Interface Builder 中设计，然后在 UITableViewSource.GetCell 方法中动态加载。这需要仔细使用 Interface Builder 以确保您的 XIB 正确设置为通过 MonoTouch 访问。

要构建带有自定义单元格的表格，请使用 MonoDevelop 创建一个名为 Tables04 的新 iPhone 窗口式项目，并将全屏 UITableView 添加到 MainWindow.xib 中（或在本章的代码下载中查找）。在 MonoDevelop 中，右键单击项目，选择“添加新文件”，选择“视图界面定义”，并将其命名为 MyTableViewCell.xib。

在 Interface Builder 中执行以下步骤，部分步骤如图 6-8 所示：

- 1. 从 XIB 中删除默认的 UITableView —— 需要一个更具体的视图类。
- 2. 从对象库中将一个 UITableViewCell 拖入 MyTableViewCell.xib。打开它，并从对象库中拖入四个 UILabelCells；根据需要定位和格式化它们。
  - 在标识检查器中将类设置为 MyTableViewCell（与文件名匹配）。
  - 在属性检查器中将标识符设置为 MyCellIdentifier。这是在 DequeueReusableCell() 中引用的重用标识符。
  - 在类库中选择 MyTableViewCell 并为每个标签创建出口（Number、Symbol、Name、Family）。
  - 在连接检查器中将出口“连接”到四个标签。
- 3. 对文件所有者进行以下更改：
  - 在标识检查器中将类设置为 MyTableViewController。
  - 在库中从类列表选择 MyTableViewController 并添加一个名为 Cell 的出口。
  - 在连接检查器中将 Cell 出口“连接”到 MyTableViewCell。

![](img/8b5a616556444d23bb432b7d662a9d57_149_0.png)

图 6-8




在 Interface Builder 中保存 XIB 并返回到 MonoDevelop 后，`designer.cs` 文件包含两个部分类定义：`MyTableViewController` 应该具有一个 `cell` 属性，而 `MyTableCellView` 包含四个标签。`designer.cs` 永远不应编辑；但是，请注意 MonoTouch 为每个类添加了以下有用注释：

```
// Base type probably should be MonoTouch.UIKit.UIViewController or subclass
[MonoTouch.Foundation.Register("*MyTableViewController*")]
public partial class MyTableViewController {
```

和

```
// Base type probably should be MonoTouch.UIKit.UITableViewCell or subclass
[MonoTouch.Foundation.Register("*MyTableViewCell*")]
public partial class MyTableViewCell {
```

这些生成的注释为如何完成类定义提供了指导。清单 6-3 显示了你需要完成部分类的代码，分别继承自 `UITableViewController` 和 `UITableViewCell`。你还需要为私有定义的出口添加四个公共属性，以及从 XIB 加载 `MyTableViewCell` 所需的两个构造函数（最重要的是它们调用基类构造函数）。

LISTING 6-3: Tables04.MyTableViewCell.xib.cs

```
public partial class MyTableViewCell : UITableViewCell
{
    // The IntPtr and NSCoder constructors are required for controllers that need
    // to be able to be created from a xib rather than from managed code
    public MyTableViewCell (IntPtr handle) : base(handle)
    {
        Initialize ();
    }
    [Export("initWithCoder:")]
    public MyTableViewCell (NSCoder coder) : base(coder)
    {
        Initialize ();
    }
    void Initialize ()
    {
    }
    public string ElementNumber
    {
        get { return Name.Text; }
        set { Name.Text = value; }
    }
    #region Other properties: ElementSymbol, ElementNumber, ElementFamily
}
```

要完成实现，`Main.cs` 中只需要进行少量小修改。AppDelegate 需要一个用于通过 Interface Builder“创建”的 `UITableViewController` 的字段

```
MyTableViewController myTVC = new MyTableViewController();
```

并且 GetCell 方法使用该字段通过 LoadNib() 加载 XIB。在这种情况下，控制器实际上并未连接到表，其唯一目的是从 XIB 加载其 MyCell 属性。

```
public override UITableViewCell GetCell
    (UITableView tableView, NSIndexPath indexPath)
{
    UITableViewCell cell = tableView.DequeueReusableCell
        ("MyCellIdentifier"); // set in XIB

    MyTableViewCell mycell = null;
    if (cell == null)
    {
        // no re-usable cell found, load new object (from XIB file)
        NSBundle.MainBundle.LoadNib("MyTableViewCell", app.myTVC, null);
        mycell = app.myTVC.MyCell;
        app.myTVC.MyCell = null;
    }
    else
    {
        mycell = (MyTableViewCell)cell;
    }

    // now we have a cell, set the display properties
    Element display = sectionElements[indexPath.Section][indexPath.Row];
    mycell.ElementName = display.Name;
    mycell.ElementSymbol = display.Symbol;
    mycell.ElementNumber = display.Number;
    mycell.ElementFamily = display.Family;

    return mycell;
}
```

带有自定义单元格的完成表格如图 6-9 所示。

![](img/8b5a616556444d23bb432b7d662a9d57_151_0.png)

图 6-9

### 使用表格进行导航

许多 iPhone OS 应用程序使用表格来浏览层次结构数据，例如 iPod 艺术家列表，它会带你进入专辑列表，然后是歌曲列表。本章之前的示例中，UITableView 是窗口的唯一视图。要使用表格进行导航，你需要引入一个新类 — UINavigationController — 它管理一组作为子视图的 UITableView，根据需要显示和隐藏它们。图 6-10 显示了两级表格导航，最终导向一个作为“详细视图”使用的静态表。

![](img/8b5a616556444d23bb432b7d662a9d57_152_0.png)

#### 使用 UINavigationController

此示例使用一个小列表以保持简单 — 本章前面示例中的七种颜色。你从三个颜色组列表开始，钻取到颜色子集，然后显示“颜色详细信息”视图。

要创建示例表格导航，请创建一个名为 Tables05 的新 MonoDevelop “iPhone 导航应用程序”（你可以在本章的下载中找到它）。

新解决方案将已包含一些所需的类，如图 6-11 所示。

MainWindow.xib 已经包含 UINavigationController、UINavigationBar、一个名为 RootViewController 的类以及 UINavigationItem，如图 6-12 所示。这些类在 Interface Builder 中都不需要任何更改 — 如果你单击导航控制器，设计器将显示窗口顶部的导航栏以及带有消息“已从‘RootViewController’加载”的内容区域（如图 6-12 所示）。

![](img/8b5a616556444d23bb432b7d662a9d57_153_0.png)

图 6-11

![](img/8b5a616556444d23bb432b7d662a9d57_153_1.png)

图 6-12

图 6-12 还显示，如果你单击 App Delegate，连接检查器中已定义两个出口：window 和 navigationController。这两个对象在 FinishedLaunching 中已被引用，允许窗口引用导航控制器，并且 — 如果你现在启动/调试应用程序 — 显示一个空表。

```
public override bool FinishedLaunching
    (UIApplication app, NSDictionary options)
{
    window.AddSubview (navigationController.View);
    window.MakeKeyAndVisible ();
    return true;
}
```

要使第一个表格视图正常工作，你需要“完成”模板提供的 RootViewController。Interface Builder 中不需要编辑任何内容 — RootViewController.xib 已经包含一个 UITableView — 但你需要提供 UITableViewSource 实现，以便它有数据可显示。代码如清单 6-4 所示，应该非常熟悉。唯一的新代码是 Title = "Colors";，它出现在屏幕顶部的导航栏中。

LISTING 6-4: Tables05/RootViewController.xib.cs

```
partial class RootViewController : UITableViewController
{
    // constructor required to create class
    public RootViewController (IntPtr handle) : base (handle) { }

    public override void ViewDidLoad ()
    {
        Title = "Colors"; // appears at top of screen
        colors = new List<MyColor> ()
        {
            new MyColor(Name="Red", Hex="#FF0000", Group="Primary"),
            // etc...

        };
        groups = (from c in colors
                  select c.Group).Distinct().ToList();
        this.TableView.Source = new DataSource (this, groups);
    }

    private List<MyColor> colors;
    private List<string> groups;

    class DataSource : UITableViewSource
    {
        RootViewController controller;
        List<string> rows;

        public DataSource (RootViewController controller, List<string> data)
        {
            this.controller = controller;

            rows = data;
        }

        public override int RowsInSection (UITableView tableview, int section)
        {
            return rows.Count;
        }

        public override UITableViewCell GetCell
        (UITableView tableView, MonoTouch.Foundation.NSIndexPath indexPath)
        {
            string cellIdentifier = "Cell";
            var cell = tableView.DequeueReusableCell (cellIdentifier);
            if (cell == null)
            {
                cell = new UITableViewCell
                (UITableViewCellStyle.Default, cellIdentifier);
            }

            cell.TextLabel.Text = rows[indexPath.Row];
            return cell;
        }
        // TODO: Add RowSelected method after creating 2nd level
    }
}
```

应用程序现在将在表中显示颜色组列表，但请注意，在 RowSelected 方法应该存在的地方有一个 // TODO: 占位符。首先，你需要创建导航层次结构的下一级。

#### 实现第二级导航

在 MonoDevelop 中选择添加新文件，并选择“带控制器的视图接口定义”以添加 ColorsTableViewController。然后双击在 Interface Builder 中打开它。

- 从 XIB 中删除 UITableView。
- 从对象库中将 UITableView 拖入 XIB。
- 将 File's Owner 的 view 出口连接到 UITableView。请注意 File's Owner 已经是 ColorsTableViewController 类型。

关闭 Interface Builder，在 MonoDevelop 中打开 ColorsTableViewController.xib.cs，以便你完成通过将 Interface Builder XIB 文件配对而创建的部分类。完整的类应该与清单 6-4 非常相似，使用清单 6-5 中显示的构造函数替换构造函数和 ViewDidLoad 方法。

LISTING 6-5: Tables05/ColorsTableViewController.xib.cs

```
public partial class ColorsTableViewController : UITableViewController
{ // constructors: base reference XIB filename to load from
  public ColorsTableViewController() : base("ColorsTableViewController", null) {}
  public ColorsTableViewController (List<MyColor> data, string key) :
    base("ColorsTableViewController", null) { // find the colors that match the group key
    colors = (from c in data
              where c.Group == key
              select c).ToList();
    this.TableView.Source = new DataSource (this, colors);
  }
  private List<MyColor> colors;
} // TODO: insert DataSource from Listing 6-4 (without RowSelected)
```

既然你有了要显示的表，请在清单 6-4 的 RootViewController.xib.cs 中实现此 RowSelected 方法。当选择一行时，你会创建新 ColorsTableViewController 的实例，并将其传递数据引用（controller.colors）和所选行的值（rows[indexPath.Row]），以便它可以显示正确的数据子集。它还设置 Title 属性，该属性显示在表格的导航区域中，然后调用 PushViewController，这会告诉 UINavigationController 将该视图放在“堆栈顶部”并显示它。

// Listing 6-4 RootViewController.xib.cs
public override void RowSelected
(UITableView tableView, MonoTouch.Foundation.NSIndexPath indexPath)
{
  var colorsViewController = new ColorsTableViewController
  (controller.colors, rows[indexPath.Row]);
  colorsViewController.Title = rows[indexPath.Row];
  controller.NavigationController.PushViewController


{ colorsViewController, true);
tableView.DeselectRow(indexPath, true);
}

> DeselectRow() 用于从该表中移除蓝色选择指示器。如果未调用 DeselectRow，且用户使用导航控制器的“返回”功能返回到此表，该行仍会显示为选中状态——这不是 iPhone OS 应用程序预期的行为。

运行应用程序现在将显示一个两级层次结构，您可以通过触摸行和导航控制器提供的“返回”按钮轻松导航。

### 创建静态行内容

本示例的最后一步是一种不同的表格——使用表格单元格的“详细视图”——用于层次结构的第三级。在 MonoDevelop 中创建另一个新文件，并选择“带控制器的视图接口定义”以添加 ColorsTableViewController。然后双击在 Interface Builder 中打开它。这些将是本章中最复杂的 Interface Builder 步骤——快照如图 6-13 所示，详细说明如下。目标是在单个 XIB 文件中创建表格及其将使用的单元格，并在 GetCell 方法中使用对您创建的出口的硬编码引用将其连接起来。

![](img/8b5a616556444d23bb432b7d662a9d57_156_0.png)

```
public partial class SingleColorTableViewController : UITableViewController
{
    public SingleColorTableViewController() : base ()
    {
        public SingleColorTableViewController(MyColor data)
        {
            // loads from XIB via base, then sets DataSource
            this.TableView.Source = new DataSource(this, data);
            this.TableView.AllowsSelection = false;
        }
        class DataSource : UITableViewSource
        {
            public DataSource
            (SingleColorTableViewController controller, MyColor data)
            {
                this.controller = controller;
                row = data;
            }
            SingleColorTableViewController controller;
            MyColor row;
            public override int NumberOfSections (UITableView tableView)
            {

```

要创建此表格及其单元格：

- 1. 从 XIB 中删除 `UITableView`。
- 2. 将 `UITableView` 从对象库拖入 XIB。
- 3. 单击表格视图，在属性检查器中将其样式更改为 `Grouped`。
- 4. 将三个 `UITableViewCells` 从对象库拖入 XIB。单击每个并为其命名（`CellGroup`、`CellHex` 和 `CellName`）。
- 5. 打开所有三个单元格，并将一个 `UILabel` 拖入每个单元格。对每个单元格应用一些格式（例如，斜体或灰色）以将其区分开来。
- 6. 在类库中选择 `SingleColorTableViewController` 并添加以下出口：`CellGroup`、`CellHex`、`CellName`、`LabelGroup`、`LabelHex`、`LabelName`。
- 7. 在 XIB 中选择 `File's Owner`，并在连接检查器中连接单元格和标签出口。

此表格的代码如清单 6-6 所示。它与之前的 `UITableViewController` 具有相同的结构；但是，有一个重要区别：大多数 `UITableViewSource` 方法都经过硬编码，以反映特定的单元格和数据布局。`NumberOfSections` 和 `RowsInSection` 都返回数字以显示非常特定的设计。`GetCell` 更为不寻常——没有对象实例化，也没有 `DequeueReusableCell` 调用。相反，您通过出口直接从 XIB 引用标签和单元格。在之前的示例中，您使用 `UITableView` 来呈现数据列表，其中每个单元格使用相同的布局来显示一行数据。此代码正好相反：每个单元格可以有完全不同的布局——它们可以在 Interface Builder 中独立设计，并可以显示不同的数据片段。

```
LISTING 6-6: Tables05/SingleColorTableViewController.xib.cs

public partial class SingleColorTableViewController : UITableViewController
{
    public SingleColorTableViewController() : base ()
    {
        public SingleColorTableViewController(MyColor data)
        {
            // loads from XIB via base, then sets DataSource
            this.TableView.Source = new DataSource(this, data);
            this.TableView.AllowsSelection = false;
        }
        class DataSource : UITableViewSource
        {
            public DataSource
            (SingleColorTableViewController controller, MyColor data)
            {
                this.controller = controller;
                row = data;
            }
            SingleColorTableViewController controller;
            MyColor row;
            public override int NumberOfSections (UITableView tableView)
            {
                return 2; // yes, hardcoding to reflect the layout we want
            }
            public override int RowsInSection (UITableView tableview, int section)
            {
                // more hardcoding to break the cells into sections
                if (section == 0)
                    return 1;
                else
                    return 2;
            }
            public override UITableViewCell GetCell
                (UITableView tableView, NSIndexPath indexPath)
            {
                // even more hardcoding to layout correctly
                // (indexPath.Section == 0)
                {
                    controller.LabelName.Text = row.Name;
                    return controller.CellName;
                }
                else // Section == 1
                {
                    if (indexPath.Row == 0)
                    {
                        controller.LabelHex.Text = row.Hex;
                        return controller.CellHex;
                    }
                    else
                    {
                        controller.LabelGroup.Text = row.Group;
                        return controller.CellGroup;
                    }
                }
            }
```

从 Wow! eBook 下载 <www.wowebook.com>

现在您可以在 ColorsTableViewController.xib.cs 中实现最终的 RowSelected 方法（来自清单 6-5）。当选中一行时，您会创建“单色视图”的实例，传入要显示的对象（rows[indexPath.Row]）——将对象属性连接到 UILabels 的所有工作都在 GetCell 中完成。下一行设置标题，然后推送视图（将其显示出来）并取消选中该行。

```
// for Listing 6-5 ColorsViewController.xib.cs
public override void RowSelected (UITableView tableView, NSIndexPath indexPath)
{
    var single = new SingleColorTableViewController (rows[indexPath.Row]);
    single.Title = rows[indexPath.Row].Name;
    controller.NavigationController.PushViewController (single, true);
    tableView.DeselectRow (indexPath, true);
}
```

现在您有一个由 UINavigationController 管理的完整三级导航层次结构（请参阅图 6-10）。使用内置导航控制器提供了一种在视图之间前后导航的简单方法，它像堆栈一样运行，新窗口被推送到顶部，而后退时则被弹出。本示例对每个导航操作都使用表格和 RowSelected。但是，NavigationController.PushViewController 也可以根据您的要求从 UIButton.TouchDown 事件或其他控件中调用。

### 编辑表格行

UITableView 的另一个功能是内置编辑；删除单元格、重新排序单元格以及提供一致的用户界面来添加新行。可以通过在 UITableViewSource 委托类中实现方法，单独启用这些元素中的每一个。

再次以本示例的 Colors 列表为起点。Tables06 的代码位于本章的下载中。

#### 添加滑动删除

最简单的可实现的编辑功能是 *_滑动删除_*。表格上没有任何视觉指示器表明已启用编辑功能，但如果用户在行上滑动，将出现一个“删除”按钮。触摸该按钮会立即删除该行。以下三个方法由 `UITableViewSource` 子类用于启用此功能：

- CanEditRow：在呈现表格时调用此方法，以便它可以响应“编辑输入”（例如滑动）。`indexPath` 是一个参数，因此可以为每个行更改响应。但是，对于本示例，它被硬编码为 `true`。表格中的每一行都将响应滑动手势并显示“删除”按钮。

- CommitEditingStyle：在进行“编辑”时调用。由于在本简单示例中只有 Delete 功能可用，代码仅显示 Delete 的工作原理。首先从底层数据结构中删除数据（在此情况下调用 `rows.RemoveAt`），然后在表格上调用 `DeleteRows` 以从表格中移除相应的单元格。

- TitleForDeleteConfirmation：按钮文本的可选自定义。

```
public override int RowsInSection (UITableView tableview, int section)
{
    return rows.Count;
}
public override bool CanEditRow (UITableView tableView,
    MonoTouch.Foundation.NSIndexPath indexPath)
{
    return true;
}
// Override to support editing the table view.
public override void CommitEditingStyle (UITableView tableView,
    UITableViewCellEditingStyle editingStyle, NSIndexPath indexPath)
{
    rows.RemoveAt(indexPath.Row);
    tableView.DeleteRows (
    new NSIndexPath[] { indexPath }, UITableViewRowAnimation.Fade);
}
public override string TitleForDeleteConfirmation
    (UITableView tableView, NSIndexPath indexPath)
{
    // // OPTIONAL: (Defaults to "Delete")
    return "Trash this";
}
```

`DeleteRows` 接受一个 indexPaths 数组，以便知道要从表格中动画移除哪些可视表示（单元格）；它还接受一个参数来选择删除的动画方式。动画选项在表 6-3 中列出，并适用于行插入，这将在本章后面介绍。




| 动画 | 行为（插入和删除） |
| :--- | :--- |
| 无 | 无动画 |
| 淡入淡出 | 单元格淡入或淡出 |
| 右侧 | 从右侧滑入或滑出至右侧 |
| 左侧 | 从左侧滑入或滑出至左侧 |
| 顶部 | 从顶部向下滑入或向上滑出至顶部 |
| 底部 | 从底部向上滑入或向下滑出至底部 |

### 启用编辑“模式”

UITableView 还提供了更明显的编辑 UI，可通过 SetEditing 方法启用。此模式在每一行中使用红色停止标志开关，从而导致 Delete 按钮出现。大多数应用程序提供一个 Edit 按钮来显示这些开关，而 UINavigationController 使添加按钮变得容易，如以下代码所示。ViewDidLoad 创建两个外观略有不同的按钮，而 clicked 切换 Editing 模式并显示相应的按钮。

```
public override void ViewDidLoad ()
{
    // ... initialization code here ...
    editButton = new UIBarButtonItem
    ("Edit", UIBarButtonItemStyle.Bordered, clicked);
    doneButton = new UIBarButtonItem
    ("Done", UIBarButtonItemStyle.Done, clicked);
    NavigationItem.RightBarButtonItem = editButton;
    TableView.Source = new DataSource (this, colors);
}
void clicked (object sender, EventArgs ea)
{
    if (TableView.Editing)
    {
        // toggle off, show edit
        TableView.SetEditing (false, true);
        NavigationItem.RightBarButtonItem = editButton;
    }
    else
    {
        // toggle on, show done
        TableView.SetEditing (true, true);
        NavigationItem.RightBarButtonItem = doneButton;
    }
}
```

调用 SetEditing 后，表格通常会同时显示删除和移动的可视提示。系统会为每一行调用 CanMoveRow 来确定其是否可移动——如果你不希望支持重新排序（如图 6-14 所示），则返回 false。

```
class DataSource : UITableViewSource
{
    // ... other methods here ...
    public override bool CanMoveRow
    (UITableView tableView, NSIndexPath indexPath)
    {
        return false; // can't move (yet)
    }
}
```

![](img/8b5a616556444d23bb432b7d662a9d57_161_0.png)

### 重新排序单元格

某些表格确实需要重新排序（例如股票应用），这需要以下两个方法：

- CanMoveRow：为每一行返回 true，导致显示移动指示器并使行可移动。
- MoveRow：接收两个参数，分别表示行的旧位置和新位置，从而轻松更新底层数据。`UITableView` 不会被更新，因为它已经知道移动情况并已在用户界面中反映出来（这与 `DeleteRows` 方法不同，后者是从 `CommitEditingStyle` 在表格上调用的）。

```
public override bool CanMoveRow
(UITableView tableView, NSIndexPath indexPath)
{
    // all rows are movable, always return true
    return true;
}

public override void MoveRow (UITableView tableView,
    NSIndexPath sourceIndexPath, NSIndexPath destinationIndexPath)
{
    var tempRow = rows[sourceIndexPath.Row];
    rows.Remove(tempRow); // remove it from here
    int targetRowIndex = destinationIndexPath.Row;
    rows.Insert(targetRowIndex, tempRow); // and put it here
}
```

图 6-15 显示正在移动的行。

![](img/8b5a616556444d23bb432b7d662a9d57_161_1.png)

在模拟器中移动行可能有点棘手——移动指示器（三条水平栏）设计为由手指激活，而微小的单像素鼠标指针有时难以“抓取”它。在设备上测试要容易得多。

### 创建插入图标

UITableView 支持的最后一项编辑功能是添加新行。联系人应用程序使用绿色加号（+）图标来添加新项目，因此你将在表格末尾放置一个类似的选项。实现（+）行需要对 `UITableViewSource` 中的几乎每个方法进行更改，因为除了显示数据外，你还必须跟踪新的非数据相关单元格。每个方法现在都包含一个 `if-else` 子句，用于检查它是为数据显示行还是（+）行调用的。更改如下所述，并如清单 6-7 所示：

- GetCell：创建两种不同的单元格样式——`Subtitle` 用于数据，`Value2` 用于“添加新”行。
- EditingStyleForRow：在所有数据行上设置 `Delete` 样式，在最后一行上设置 `Insert` 样式。
- RowSelected：如果触摸数据行，将显示警报。但是，如果触摸（+）行，将调用 `AddNewRows`。在实际应用程序中，这可能改为打开一个新视图用于数据输入，但对于此示例，你只需插入一些硬编码数据。
- CommitEditingStyle：触发编辑操作时调用——无论是触摸 Delete 按钮还是（+）图标。方法参数包含在特定行上请求了哪个操作。

#### 清单 6-7: Tables06/RootViewController.xib.cs

```
public override UITableViewCell GetCell
(UITableView tableView, NSIndexPath indexPath)
{
    UITableViewCell cell = null;
    if (indexPath.Row < rows.Count)
    {
        // normal data
        cell = tableView.DequeueReusableCell ("Cell1");
        if (cell == null)
        {
            cell = new UITableViewCell
            (UITableViewCellStyle.Subtitle, "Cell1");
        }
        cell.TextLabel.Text = rows[indexPath.Row].Name;
        cell.DetailTextLabel.Text = rows[indexPath.Row].Hex;
    }
    else
    {
        // the ‘(+)’ add new cell
        cell = tableView.DequeueReusableCell ("Cell2");
        if (cell == null)
        {
            cell = new UITableViewCell
                (UITableViewCellStyle.Value2, "Cell2");
            cell.TextLabel.Text = "add new color";
            return cell;
        }
    }
}
public override UITableViewCellEditingStyle EditingStyleForRow
    (UITableView tableView, NSIndexPath indexPath)
{
    if (indexPath.Row < rows.Count) // data row
        return UITableViewCellEditingStyle.Delete;
    else // (+) add new row
        return UITableViewCellEditingStyle.Insert;
}
public override void RowSelected
    (UITableView tableView, NSIndexPath indexPath)
{
    if (indexPath.Row < rows.Count)
    { // a data row was touched
        DisplayText = rows[indexPath.Row].Name;
        ShowAlert ("RowSelected", "You selected " + displayText);
    }
    else
    { // the (+) add new row was touched
        //AddNewRows (tableView, indexPath); // or show data-entry view
    }
    tableView.DeselectRow(indexPath, true);
}
public override void CommitEditingStyle (UITableView tableView,
    UITableViewCellEditingStyle editingStyle, NSIndexPath indexPath)
{
    if (editingStyle == UITableViewCellEditingStyle.Delete)
    { // the delete button was touched on this row
        rows.RemoveAt(indexPath.Row);
        tableView.DeleteRows
        (new NSIndexPath[] { indexPath }, UITableViewRowAnimation.Fade);
    }
    else if (editingStyle == UITableViewCellEditingStyle.Insert)
    { // the insert icon (+) was touched on this row
        AddNewRows (tableView, indexPath);
    }
}
```

图 6-16 显示了一个带有插入（+）图标的最终单元格的表格。在你的代码中，RowSelected 方法可能会显示一个新的数据输入视图，而不是像示例中那样直接插入数据。

### 添加新行

InsertRows 方法允许你向表格添加多行，并利用内置动画更新表格的外观。如果你正在创建可编辑表格（例如联系人应用程序的用户界面，动画发生在查看和编辑联系人之间，如图 6-17 所示），或者你的底层数据源正在外部更新（例如新电子邮件或推文出现在收件箱顶部或 Twitter 客户端中），则可能需要添加多行。

![](img/8b5a616556444d23bb432b7d662a9d57_164_0.png)

图 6-16 图 6-17

下面所示的 AddNewRows 方法演示了如何使用 InsertRows。此方法的最重要方面如下：

- 在对表格和数据进行修改时，调用 BeginUpdates 和 EndUpdates。
- 创建并传递 NSIndexPath 实例，以告知表格要插入哪些行。在这里，你从被触摸行的索引开始向表格添加三行，因此数组包含传入的 indexPath 以及偏移 1 和 2 的两个额外 NSIndexPath。
- 确保向数据中添加的行数与传递给 InsertRows 的行数相同，以便在表格动画显示这些行时，它们已经存在于集合中并可供 GetCell 访问。在此示例中，你使用 rows.Add() 将对象添加到集合末尾，但如果你使用 NSIndexPath 数组指定了不同位置，则应确保数据也插入到那些确切位置。
- 选择要使用的动画类型。

```
void AddNewRows (UITableView tableView, NSIndexPath indexPath)
{
    tableView.BeginUpdates(); // data for rows being inserted
    rows.Add(new MyColor(Name="Puce",
        Group="Other", Hex="#C899FF"));
    rows.Add(new MyColor(Name="Avocado",
        Group="Other", Hex="#99A814"));
    rows.Add(new MyColor(Name="Periwinkle",
        Group="Other", Hex="#FF99FF"));
    rows.Add(new MyColor(Name="Jade",
        Group="Other", Hex="#00A86B"));
    NSIndexPath indexPath1 = NSIndexPath.FromRowSection(1, indexPath.Row); // index of row being inserted
    NSIndexPath indexPath2 = NSIndexPath.FromRowSection(indexPath.Row + 2, 0);
```





controller.TableView_InsertRows(
    new NSIndexPath[] { (indexPath, indexPath1, indexPath2),
    UITableViewRowAnimation.Fade);
} EndUpdates();

此示例展示了插入三个硬编码对象的操作，并不十分现实。大多数应用程序会使用插入图标来显示用于数据输入的新视图，更新表格的数据，并在导航返回此视图时调用 ReloadData。当表格数据的大部分发生变化，或者您不想显示动画时，也应使用 ReloadData 而非 InsertRows。

本章中您实现的编辑命令确保底层数据结构（在此示例中为行 List<）会随着用户与应用程序的交互而被修改。但是，您必须记住还要提供保存/持久化更改的机制。您可以选择在 MoveRow 和 CommitEditingStyle 方法中持久化更改，或者将其保留在内存中并在应用程序生命周期的稍后阶段（例如 willTerminate）保存。

### 向表格添加搜索栏

内置应用程序中的许多表格都包含搜索栏，以便更轻松地浏览长列表，包括邮件收件箱和 iPod 应用程序中的所有选项卡。触摸这些表格中的搜索输入时，底层行会“变灰”并显示键盘。在搜索框中输入内容时，会在显示在原始数据之上的新 UITableView 中仅生成匹配的行。

搜索栏示例基于本章前面 Tables03 示例中使用的 Elements 数据。您可以使用 Interface Builder 库中的“搜索栏”和“搜索显示控制器”添加搜索功能，该库作为示例 Tables07 包含在代码下载中。图 6-18 显示了如何将控制器拖动到表格上。请务必选择“搜索栏和搜索显示控制器”类（而不是常规的“搜索栏”）。

![](img/8b5a616556444d23bb432b7d662a9d57_165_0.png)

图 6-18

请注意，应将对象拖动到 UITableView 本身（而不是视图中的其他位置）；这样做会导致 Interface Builder 自动连接多个出口，包括 UISearchDisplayController。图 6-19 显示了为 App Delegate、Table View Controller 和 Search Display Controller 自动生成的所有出口。您需要定义的只有两个出口已圈出：MyTableView 和 MySearchDisplayController。

![](img/8b5a616556444d23bb432b7d662a9d57_166_0.png)

#### 启用搜索栏

将控件拖动到表格视图后，必须添加以下三项内容以启用搜索栏：

- 用于保存与搜索条件匹配的结果的集合。每次搜索条件更改时，都会更新此集合。
- 由搜索控制器创建的 UITableView 使用的 UITableViewSource 子类。该类负责显示结果行。
- 可响应 UISearchBar 控制器事件的 UISearchDisplayDelegate 子类。您必须使用此类上的方法来响应搜索事件，例如更新结果集合，以便 UITableView 可以显示它们。

首先，向 AppDelegate 添加一个 FilteredElements 属性，用于存储搜索结果。这将由搜索控制器填充，然后由搜索控制器的表格视图显示。

```
List<Element> FilteredElements { get; set; }
```

然后，您必须实现一个使用 FilteredElements 集合作为其数据的 UITableViewSource，如清单 6-8 所示。要访问该集合，可以将 AppDelegate 传递给类并引用 FilteredElements 属性。

```
LISTING 6-8: UITableViewSource to support searching (Tables07\Main.cs)
class MySearchResultsSource : UITableViewSource
{
    AppDelegate _appd;
    public MySearchResultsSource (AppDelegate appd)
    {
```

#### 清单 6-8（续）

```
_appd = appd; // to access FilteredElements for display
}
public override int RowsInSection(UITableView tableview, int section)
{
    return _appd.FilteredElements.Count;
}
public override UITableViewCell GetCell
(UITableView tableView, NSIndexPath indexPath)
{
    string KCellIdentifier = "myCell";
    UITableViewCell cell = tableView.DequeueReusableCell(KCellIdentifier);
    if (cell == null)
    {
        // No re-usable cell found, create a new one
        cell = new UITableViewCell(UITableViewCellStyle.Default, KCellIdentifier);
    }
    Element display = _appd.FilteredElements[indexPath.Row];
    cell.TextLabel.Text = display.Name;
    return cell;
}
public override void RowSelected
(UITableView tableView, NSIndexPath indexPath)
{
    Element display = _appd.FilteredElements[indexPath.Row];
    ShowAlert("RowSelected", "You selected " + display.Name);
    tableView.DeselectRow(indexPath,true);
}
public void ShowAlert (string title, string message)
{
    using (var alert = new UIAlertView(title,message,null,"OK",null))
    {
        alert.Show();
    }
}
}
```

下一步是创建响应搜索栏输入并设置 FilteredElements 属性的 UISearchDisplayDelegate，如清单 6-9 所示。您必须重写 ShouldReloadForSearchString() 方法，以针对源数据（Elements 集合）执行实际搜索并填充 FilteredElements 搜索结果。该方法随后必须返回 true，这会指示搜索控制器在 UITableView 上为您调用 ReloadData()，从而获取更新后的 FilteredElements 集合并显示搜索结果。

#### 清单 6-9. 自定义 UISearchDisplayDelegate 类 (Tables07/Main.cs)

```
class MySearchDisplayDelegate : UISearchDisplayDelegate
{
    AppDelegate _appd;
    public MySearchDisplayDelegate(AppDelegate appd)
    {
        _appd = appd;
    }
    public override bool ShouldReloadForSearchString
    (UISearchDisplayController controller, string forSearchString)
    {
        // updated the filtered list on the AppDelegate
        _appd.FilteredElements = _appd.Elements.Where(
            r => r.Name.ToLower().StartsWith(forSearchString.ToLower()))
        .ToList();
        // sort the filtered list
        _appd.FilteredElements.Sort(delegate(Element e1, Element e2)
        {
            return e1.Name.CompareTo(e2.Name);
        });
        return true; // tells the controller to call ReloadData()
    }
}
```

最后，将以下行添加到 FinishedLaunching 以连接这些新类（以及 Tables03 示例中的现有 MyTableViewSource）。

```
MyTableView.Source = new MyTableViewSource(Elements); // existing class
MySearchDisplayController.Delegate = new MySearchDisplayDelegate(this); // pass reference to AppDelegate
MySearchDisplayController.SearchResultsSource = new MySearchResultsSource(this); // pass reference to AppDelegate
```

图 6-20 显示了带有原始表格、空搜索和应用了一些筛选的示例。

![](img/8b5a616556444d23bb432b7d662a9d57_168_0.png)

图 6-20

#### 自定义搜索外观

UISearchBar 上有许多属性可用于自定义搜索的外观和行为。这些属性包括：

- Placeholder：搜索框为空时出现的“水印”灰色文本。
- Prompt：搜索框使用时出现在其上方的说明性文本。
- Text：允许您将搜索文本预设为特定值。
- KeyboardType：用于指定键入搜索文本时出现的键盘（例如，如果您正在搜索特定数据类型，则为 EmailAddress、NumberPad 或 PhonePad）。
- AutocorrectionType：是否应自动更正搜索输入文本。
- AutocapitalizationType：是否应自动大写搜索输入文本。无论此设置如何，您都应考虑使搜索代码不区分大小写，因为大多数用户不会期望搜索因大小写不同而失败。
- BarStyle：搜索栏的颜色（默认或黑色）。

以下是在 FinishedLaunching 中设置这些属性的示例；在此示例中，代码在搜索输入为空时设置水印文本：

```
MySearchDisplayController.SearchBar.Placeholder = "Begin typing element...";
```

您可以根据需要设置其他属性，以反映代码正在搜索的数据类型。

### 摘要

本章介绍了 iPhone OS 中的一个关键用户界面元素：表格。表格在操作系统和内置应用程序中广泛使用。本章介绍了使用 UITableView 和相关类的基本知识，以便：

- 在表格中显示简单的数据列表
- 使用内置设计或在 Interface Builder 中创建自定义布局来更改表格单元格的外观
- 使用分组和索引使表格更易于阅读和使用
- 实现 DequeueReusableCell 以提高性能
- 添加编辑表格内容的功能
- 在表格中实现搜索功能

在此过程中，您使用了 MonoTouch 的特殊 UITableViewSource 类，而非 Apple 的 UITableViewDataSource 和 UITableViewDelegate，并使用了 UINavigationController 来创建分层菜单用户界面。




## 映射

## 本章内容

- 了解 CoreLocation 和 MapKit
- 使用位置服务
- 向应用程序添加地图和地理编码

显示包括地图、地址和兴趣点在内的特定位置信息，是 iPhone 和 iPod Touch 等移动设备的自然功能。在桌面端，除了某些利基市场外，此功能从未取得巨大成功，主要原因是桌面电脑通常固定在一个位置。相比之下，移动设备会随用户走到哪里就被带到哪里；随着 GPS 技术变得更小、更便宜，它已进入手机市场。

当 iPhone 首次推出时，其地图应用程序（如图 7-1 所示）是关键卖点之一——iPhone 多点触控用户界面的完美示例。此前，没有其他移动设备能像 iPhone 大屏幕上的地图那样，通过捏合缩放、滑动平移的操作，让地图导航变得如此优雅。本章将向你展示如何将相同的用户体验融入到你自己的 MonoTouch 应用程序中。

![](img/8b5a616556444d23bb432b7d662a9d57_170_0.png)

图 7-1

### 地图基础

在开始探索 iPhone OS 和 MonoTouch 的映射功能之前，以下是本章中使用的一些映射术语：

- 纬度：位置的 Y 值（90 到 -90 度，南北方向）。
- 经度：位置的 X 值（180 到 -180 度，东西方向）。
- 方位角：以度数表示的罗盘方向（0–360）。
- GPS：全球定位系统。一组使用无线电信号的卫星，使地球上的接收器能够以高精度确定其位置。
- 地理编码：将搜索字符串（例如地址、企业或地标名称）解析为地理位置（纬度/经度）。
- 逆地理编码：查找特定纬度/经度位置的“人类可读”地址。

iPhone SDK 提供了两个框架，用于在应用程序中启用映射相关功能：

- MapKit：提供一个用于显示地图图像的控件，允许你添加标记（图钉）并对位置进行逆地理编码。
- CoreLocation：使用设备支持的任何功能来确定用户的位置和方位角（如果可能）。

两者结合使用，使你能够向 iPhone 应用程序添加地图和基于位置的服务，而 MonoTouch 则提供了对其所有功能的便捷访问。

#### 介绍 MapKit

MapKit 框架使用 Google Maps 图像和数据提供地理信息的可视化表示。用户可以访问与基于 Web 的映射应用程序中熟悉的相同道路、卫星和混合地图；你还可以查找给定纬度/经度位置的最近“真实”地址。地图使用与 iPhone OS 中相同的拖动和捏合手势进行导航，无需任何额外代码。

MapKit 框架通过 MonoTouch.MapKit 命名空间在 MonoTouch 中公开。

#### 介绍 CoreLocation

CoreLocation 在多种 iPhone OS 设备上工作，使用多种技术来确定位置，并使用较新设备的内置罗盘提供设备指向的方位角。使用这些信息，你可以确定用户所在的位置以及设备面向的方向，并通过监控这些数据的变化来了解他们移动的速度和行进的距离。

CoreLocation 框架通过 MonoTouch.CoreLocation 命名空间在 MonoTouch 中公开，并处理两种类型的信息：

- 位置
- 方位角

#### 位置

设备的位置以纬度和经度表示，通常由 GPS 设备确定。消费级 GPS 设备之前仅限于笨重的汽车导航系统，但现在已经小到可以放入手机中！

没有 GPS 功能的设备（例如，原始 iPhone 和 iPod Touch 系列）仍然可以使用基站三角定位和 Wi-Fi 网络查找的组合来计算位置信息。这意味着大部分 iPhone OS 设备都具备*某种*位置服务功能，你可以针对其进行编程。

由于 CoreLocation 使用这些不同的技术来确定设备位置，数据的可用性和准确性可能差异很大。在合适条件下（通常是在户外且天空视野清晰），具有 GPS 功能的设备可以确定非常准确的纬度/经度位置。当没有 GPS 可用且使用基站或无线网络信息时，数据的准确性要低得多。每种不同的数据源提供不同级别的准确性：从几英尺到几公里。启用位置的应用程序应考虑其接收到的数据的准确性，以确保不会提供误导性信息。CoreLocation 在每次读取时都提供一个准确性估计值——即位置信息的“误差范围”（以米为单位）——在你的代码中应予以考虑。

有时 CoreLocation 将无法提供数据——这可能是由于多种原因：

- 无法获取 GPS 读数（用户在室内或以其他方式超出 GPS 信号范围）。
- 无法访问其他位置提供程序（例如，基站或 Wi-Fi 网络信息）。
- 用户已阻止 CoreLocation 向你的应用程序提供数据。为了防止应用程序在用户不知情的情况下访问其位置，操作系统会在将数据发送到你的应用程序之前请求其许可。图 7-2 所示的警告将在应用程序使用的最初几次显示；之后，操作系统会记住用户的偏好。

![](img/8b5a616556444d23bb432b7d662a9d57_172_0.png)

图 7-2

- 用户已禁用位置服务。出于隐私或省电原因，位置服务可以在“设置”中关闭。你应始终检查位置服务是否可用以及是否存在任何错误条件（包括用户拒绝访问），然后再在代码中使用位置数据。使用 CLLocationManager 类的布尔型 LocationServicesEnabled 属性来确定位置服务是否可用。如果已关闭位置服务且你的应用程序尝试访问位置数据，将显示图 7-3 中的消息，提示用户重新打开位置服务。

![](img/8b5a616556444d23bb432b7d662a9d57_173_0.png)

应用程序代码应优雅地处理没有位置信息可用的情况。如果你的应用程序在没有位置服务的情况下无法运行，可以在 Info.plist 中添加一个条目，以防止其在设备上不具备正确功能时安装或运行。表 7-1 描述了你可以包含的条目以控制此行为。有关如何配置 Info.plist 的详细信息，请参阅第 8 章。

| 键 | 说明 |
| :--- | :--- |
| location-services | 设备必须支持位置服务，并且必须在“设置”中启用，应用程序才能运行。 |
| gps | 设备必须专门支持 GPS 硬件，应用程序才能安装或运行。 |
| magnetometer | 设备必须专门支持罗盘硬件，应用程序才能安装或运行。 |

#### 方位角

只有较新的 iPhone OS 设备（例如，3GS）具有内置罗盘来提供方位角信息。你应使用 CLLocationManager 类的 HeadingAvailable 属性来确定是否可以访问方位角数据，以确保你的应用程序在没有罗盘的设备上显示相关信息。

> 与在真实设备上测试相比，模拟器存在许多限制。在模拟器中测试位置服务时，位置将始终是 37.331689, -122.030731，即加利福尼亚州库比蒂诺的 Apple 总部。地址将始终返回 103.27 度。
> 
> 这意味着某些映射和位置功能（例如，跟踪用户移动以测量速度或距离）只能在设备上进行测试。





### 使用 CoreLocation

图 7-4 显示了主要的 CoreLocation 类。

![](img/8b5a616556444d23bb432b7d662a9d57_174_0.png)

#### 图 7-4

CLLocationManager 是负责与硬件交互的类，需要 CLLocationManagerDelegate 的子类来接收来自它的“事件”。

iPhone SDK 中的委托类和方法与 .NET 中的事件处理程序执行类似的功能。委托子类实现某些方法，然后将其分配给负责与硬件交互的框架类。当硬件中的数据可用时，会在你的子类上调用委托方法，你的应用程序可以做出响应。

检索位置信息需要一些时间（可能是几秒钟），因此使用委托类允许你的 FinishedLaunching“启动代码”调用 StartUpdatingLocation() 然后继续运行，知道当数据可用时会为你调用委托方法来处理它。

### 确定设备位置

本章的第一个示例使用 CLLocationManager 和自定义委托类来构建一个应用程序，该应用程序在屏幕上显示纬度、经度、方向和最近地址。CoreLocation 没有任何可视化类，因此要开始使用它，你需要使用 Interface Builder 创建一些常规按钮和标签。在 MonoDevelop 中创建一个名为 Mapping01 的新 MonoTouch iPhone 应用程序，并将控件拖动到窗口上，如图 7-5 所示（确保将出口链接到正确的控件）。

![](img/8b5a616556444d23bb432b7d662a9d57_175_0.png)

#### 图 7-5

一旦在 Interface Builder 中构建了 MainWindow.xib，你就需要将清单 7-1 中的代码添加到 Main.cs。

首先显示自定义子类 MyLocationManagerDelegate。它通过重写的 UpdatedLocation 和 UpdatedHeading 方法接收更新数据的通知，并使用 UILabel 控件显示数据。然后每个方法都使用 StopUpdatingLocation() 和 StopUpdatingHeading() 方法告诉 CLLocationManager 不要再发送任何通知。

Failed 方法将 NSError.Code 与 CLError 枚举进行比较以决定采取什么操作。如果值为 Denied，则应始终停止位置管理器尝试进一步更新，但其他错误可以忽略，因为操作系统将继续尝试获取读数。

#### 清单 7-1: CLLocationManagerDelegate 子类 (Mapping01/Main.cs)

```csharp
private class MyLocationManagerDelegate : CLLocationManagerDelegate
{
    public AppDelegate app;
    public MyLocationManagerDelegate (AppDelegate appd):base()
    {
        app = appd;
    }
    public override void UpdatedLocation (CLLocationManager locationMgr,
        CLLocation newLocation, CLLocation oldLocation)
    {
        app.LocationLabel.Text = newLocation.Coordinate.Latitude
            + ", " + newLocation.Coordinate.Longitude;
        app.AccuracyLabel.Text = newLocation.HorizontalAccuracy.ToString();
        app.TimestampLabel.Text = newLocation.Timestamp.ToString();
        locationMgr.StopUpdatingLocation (); // stop updating after the first time
        app.ActivityIndicator.StopAnimating();
        app.AddressButton.Hidden = false;
    }
    public override void UpdatedHeading (CLLocationManager locationMgr, CLHeading h)
    {
        app.HeadingLabel.Text = h.TrueHeading.ToString();
        locationMgr.StopUpdatingHeading();
        app.ActivityIndicator2.StopAnimating();
    }
    public override void Failed (CLLocationManager locationMgr, NSError e)
    {
        switch (e.Code)
        {
            case (int)CLError.LocationUnknown:
                app.LocationLabel.Text = "Failed to get location, still trying";
            break;
            case (int)CLError.Denied:
                locationMgr.StopUpdatingHeading ();
                app.ActivityIndicator.StopAnimating ();
                app.LocationLabel.Text = "Access to location denied. Stop trying.";
            break;
            case (int)CLError.Network:
                app.LocationLabel.Text = "Failed to get location, still trying";
            break;
            case (int)CLError.HeadingFailure:
                app.LocationLabel.Text =
                    "Heading could not be determined (magnetic interference)";
            break;
        }
    }
}
```

如果不将此委托类分配给 CLLocationManager 并调用 StartUpdatingLocation() 和 StartUpdatingHeading() 方法，则它无法工作。清单 7-2 演示了如何执行此操作——在 //TODO: 注释指示的位置上方添加委托代码。

#### 清单 7-2: 显示设备位置 (Mapping01/Main.cs)

```csharp
public partial class AppDelegate : UIApplicationDelegate
{
    public override void OnActivated (UIApplication application) ()
    {
        CLLocationManager locationMgr;
        public override bool FinishedLaunching (UIApplication a, NSDictionary o)
        {
            locationMgr = new CLLocationManager ();
            locationMgr.Delegate = new MyLocationManagerDelegate (this);

            WhereButton.TouchUpInside += delegate
            {
                // if (locationMgr.LocationServicesEnabled)
                if (locationMgr.LocationServicesEnabled)
                {
                    ActivityIndicator.Hidden = false;
                    ActivityIndicator.StartAnimating ();
                    locationMgr.StartUpdatingLocation ();
                }
                else ShowAlert ("Not Supported", "LocationServicesEnabled=false");
            };

            HeadingButton.TouchUpInside += delegate
            {
                // compass direction
                if (locationMgr.HeadingAvailable)
                {
                    ActivityIndicator2.Hidden = false;
                    ActivityIndicator2.StartAnimating ();
                    locationMgr.StartUpdatingHeading ();
                }
                else ShowAlert ("Not Supported", "HeadingAvailable=false");
            };
            window.MakeKeyAndVisible ();
            return true;
        }

        private void ShowAlert (string title, string message)
        {
            using (var alert = new UIAlertView(title,
            message, null, "OK", null))
            {
                alert.Show ();
            }
        }
        //TODO: Delegate implementation go here
    }
}
```

WhereButton.TouchUpInside 委托首先检查是否打开了位置服务，然后调用 StartUpdatingLocation。HeadingButton.TouchUpInside 为指南针执行类似的工作。两者都要求 CLLocationManager 变量在 AppDelegate 级别声明。当设备计算出该信息时，会在委托类上调用 Updated 方法，然后将其显示在屏幕上。

运行应用程序应该在几秒钟后显示位置和方向（模拟器会说它在库比蒂诺！）。

### 反向地理编码

在使用 CoreLocation 确定纬度和经度后，可以使用 MapKit 的反向地理编码功能确定“真实”地址。图 7-6 显示了所需的类。

需要对 Main.cs 进行以下更改（以及确保 Interface Builder 中有 AddressLabel）。首先，必须添加 MapKit 命名空间：

```csharp
using MonoTouch.MapKit;
```

然后在 AppDelegate 类中声明一个实例变量：

```csharp
MKReverseGeocoder geocoder;
```

在 FinishedLaunching 方法中添加以下代码：

```csharp
AddressButton.TouchUpInside += delegate
{
    // reverse geocode
    geocoder = new MKReverseGeocoder (locationMgr.Location.Coordinate);
    geocoder.Delegate = new MyGeocoderDelegate (this);
    geocoder.Start();
};
```

并在 AppDelegate 中声明此委托子类：

```csharp
private class MyGeocoderDelegate : MKReverseGeocoderDelegate
{
    AppDelegate app;

    public MyGeocoderDelegate (AppDelegate appd)
    {
        app = appd;
    }

    public override void FoundWithPlacemark
    (MKReverseGeocoder geocoder, MKPlacemark place)
    {
        app.AddressLabel.Text = place.SubThoroughfare + " "
            + place.Thoroughfare + " " + place.Locality + " "
            + place.AdministrativeArea + " " + place.Country;
    }

    public override void FailedWithError (MKReverseGeocoder geocoder, NSError e)
    {
        app.AddressLabel.Text = "Geocode error: " + e.LocalizedDescription;
    }
}
```

![](img/8b5a616556444d23bb432b7d662a9d57_178_0.png)

#### 图 7-6





当触摸 `AddressButton` 时，它会调用 `MKReverseGeocoder` 的 `start()` 方法，该方法会发起一个 Web 服务请求来反向地理编码纬度/经度。该 Web 服务由框架管理，并使用 Google Maps 数据来确定地址。当 Web 服务返回时，它会调用 `foundWithPlacemark` 委托方法，该方法在屏幕上显示信息。

完成的应用程序如图 7-7 所示，显示了模拟器始终返回的硬编码位置信息。

### 跟踪设备移动

CoreLocation 不仅提供单次位置读取 — 它可以配置为在设备移动时，持续向您的应用程序提供位置更新流。您可以通过在 `CLLocationManager` 上设置以下属性来影响这些更新的频率：

- DistanceFilter：设备必须移动的米数，之后才会生成更新的位置事件。默认值是接收所有事件的通知。

- HeadingFilter：设备需要转动的度数，之后才会生成更新的罗盘读数。默认值是接收所有事件的通知。

- DesiredAccuracy：您的应用程序所需的位置数据精度级别。如果您只是试图确定用户的城市或国家，则 `ThreeKilometers` 应该足够；如果您试图确定街道地址，则需要 `Best` 可用精度。默认值是要求最佳可用精度，否则请使用以下 `enum` 选择一个值：

```
enum CLLocationAccuracy
{
    Best = -1
    , NearestTenMeters = 10
    , HundredMeters = 100
    , Kilometer = 1000
    , ThreeKilometers = 3000
}
```

![](img/8b5a616556444d23bb432b7d662a9d57_179_0.png)

图 7-7

> 之所以将 MyLocationManagerDelegate 和 MyGeocoderDelegate 作为“嵌套类型”实现在 AppDelegate 类中，是有充分理由的。因为在 Interface Builder 中创建的按钮和标签，其引用会由 MonoTouch 在 MainWindow.xib.designer.cs 中自动生成为私有属性，定义在 AppDelegate 之外的类无法访问它们。嵌套类可以访问其包含类的私有属性。（例如，app.locationLabel 和 app.AddressLabel），这就是为什么 MonoTouch 中的委托子类通常声明在使用它们的类内部。

要了解此工作原理，请创建一个新的 MonoTouch iPhone 应用程序 Mapping02，并在 Interface Builder 中创建一个如图 7-8 所示的窗口。

![](img/8b5a616556444d23bb432b7d662a9d57_180_0.png)

与前面的示例一样，需要一个委托子类来处理记录的位置数据。在此示例中，我们将 UpdatedLocation 方法更改为将每次读取追加到 UITextView，以便在设备移动时屏幕上持续更新。已应用四舍五入，以便在 iPhone 设备有限的屏幕空间上轻松阅读。新的委托类如清单 7-3 所示。

```
LISTING 7-3: Tracking position with CLLocationManagerDelegate (Mapping02Main.cs)
private class MyLocationManagerDelegate : CLLocationManagerDelegate
{
    private AppDelegate app;
    int updateCount = 0;
    public LocationManagerDelegate(AppDelegate appd):base() {
        app = appd;
    }
    public override void UpdatedLocation (CLLocationManager locManager,
        CLLocation newLocation, CLLocation oldLocation)
{
    var latLong = Math.Round(newLocation.Coordinate.Latitude, 4)
    + ", " + Math.Round(newLocation.Coordinate.Longitude, 4);
    app.AccuracyLabel.Text = latLong;
    app.AccuracyLabel.Text = newLocation.HorizontalAccuracy.ToString();
    app.TimestampLabel.Text = newLocation.Timestamp.ToString();
    var dist = 0.0;
    if (oldLocation != null)
    {
        dist = Math.Round(newLocation.DistanceFrom(oldLocation), 1);
    }
    var text = "Location: " + latLong + Environment.NewLine;
    text += "Accuracy: " + newLocation.HorizontalAccuracy
        + Environment.NewLine;
    text += dist + "m from last reading " + Environment.NewLine;
    text += newLocation.Timestamp + Environment.NewLine;
    text += "------ " + Environment.NewLine;
    app.HistoryView.Text += text;
}
public override void UpdatedHeading (CLLocationManager locManager, CLHeading newHeading)
{
    app.HeadingLabel.Text = newHeading.TrueHeading.ToString();
    app.AccuracyLabel2.Text = Math.Round
        (newHeading.HeadingAccuracy, 2).ToString();
}
public override void Failed (CLLocationManager locManager, NSError e)
{
    switch (e.Code)
    {
    case (int)CLError.LocationUnknown:
        app.LocationLabel.Text = "Failed to get location, still trying*";
        break;
    case (int)CLError.Denied:
        locationMgr.StopUpdatingHeading();
        app.ActivityIndicator.StopAnimating();
        app.LocationLabel.Text = "Access to location denied. Stop trying.*";
        break;
    case (int)CLError.Network:
        app.LocationLabel.Text = "Failed to get location, still trying*";
        break;
    case (int)CLError.HeadingFailure:
        app.LocationLabel.Text =
            "Heading could not be determined (magnetic interference)";
        break;
    }
}
```

AppDelegate 类的代码如清单 7-4 所示；除了可用于启动和停止位置更新的按钮 TouchUpInside 处理程序外，还有设置 DesiredAccuracy、DistanceFilter 和 HeadingFilter 属性的其他行。

#### 清单 7-4：启动和停止位置更新 (Mapping02/Main.cs)

```
public partial class AppDelegate : UIApplicationDelegate
{
    public override void OnActivated (UIApplicationDelegate
    CLLocationManager locationMgr;
    public override bool FinishedLaunching (UIApplication a, NSDictionary o)
    {
        StartButton.TouchUpInside += delegate
        {
            locationMgr.StartUpdatingLocation();
            if (locationMgr.HeadingAvailable)
            {
                locationMgr.StartUpdatingHeading();
            }
            StopButton.Hidden = false; StartButton.Hidden = true;
        };
        StopButton.TouchUpInside += delegate
        {
            locationMgr.StopUpdatingLocation();
            if (locationMgr.HeadingAvailable)
            {
                locationMgr.StopUpdatingHeading();
            }
            StopButton.Hidden = true; StartButton.Hidden = false;
        };
        locationMgr = new CLLocationManager();
        locationMgr.DesiredAccuracy = 10;
        locationMgr.DistanceFilter = 10;
        locationMgr.ReadingFilter = 1;
        locationMgr.Delegate = new MyLocationManagerDelegate(this);
        window.MakeKeyAndVisible ();
        return true;
    } // Delegate goes here
}
```

模拟器中的输出如图 7-9 所示。由于模拟器只返回相同的位置数据，此示例在真实设备上效果好得多。尝试更改 DesiredAccuracy 和 DistanceFilter 的值，以查看数据的频率和精度如何受到影响。

此示例突出了使用位置数据的一个问题——读数精度各异以及您的应用程序将如何解释它们。请注意使用 newLocation.DistanceFrom(oldLocation) 报告距离的代码，它计算并显示此位置与上次记录位置之间的米数距离。直觉上，这听起来似乎是在您的应用程序运行期间跟踪用户行进距离（例如，他们走了或开了多远）的一种简单方法。

![](img/8b5a616556444d23bb432b7d662a9d57_182_0.png)

图 7-9

然而事情并非如此简单！在 GPS 设备上测试此示例时，即使 *设备完全静止*，最初的几次读取也可能如表 7-2 所示。

表 7-2：Mapping02 示例输出

| 位置（四舍五入） | 精度 | 距离上次读取（四舍五入） |
|---|---|---|
| -33.8898,151.249 | 2917 | 0 |
| -33.8909,151.251 | 2283 | 227.2 |
| -33.8907,151.2486 | 162 | 223.9 |
| -33.8911,151.2488 | 76 | 43.9 |
| -33.8911,151.2497 | 17 | 7.4 |

发生了什么？代码正在接收具有不同精度级别的多个通知，这会影响报告的位置。随着精度的提高，位置（可能）更接近设备的实际位置。即使设备没有移动，报告的位置也在移动。除非您的代码具备处理不同精度的某种智能，否则它可能会在这种情况下告诉用户他行进了 502.4 米，而他实际上一英寸也没动！

解决此问题的策略包括：

- 将距离和精度过滤器设置为您需要的详细级别。
- 评估位置数据的精度，以查看是否满足您的要求：如果您需要高精度，可能会忽略不准确的读数。
- 将位置数据与最近的历史报告进行比较，以确定它们是否在合理范围内（特别是对于经过的时间段）。
- 向用户传达误差范围（例如，内置地图应用程序中当前位置标记周围显示的蓝色“不确定性光晕”）。
- 检查位置报告上的时间戳：通常，首次返回的位置会缓存自之前的 CoreLocation 请求。如果用户刚下飞机后打开手机，而缓存的位置数据来自另一个城市或国家，这可能会导致明显的“bug”！

### 使用 MapKit

MapKit 框架由 MKMapView 可视化控件以及若干用于操作和标注地图显示的支持类组成。图 7-10 显示了最常用的 MapKit 类。





![](img/8b5a616556444d23bb432b7d662a9d57_184_0.png)

### 图 7-10

> 由于 MapKit 使用的数据（包括图像和反向地理编码服务）由 Google 提供，因此在您的应用程序中使用该数据必须遵守某些条款。Apple 的开发者网站包含以下消息：
>
> **重要：** MapKit 框架使用 Google 服务来提供地图数据。使用此类及相关接口即表示您同意 Google Maps/Google Earth API 服务条款。您可以在 http://code.google.com/apis/maps/iphone/terms.html 找到这些服务条款。

### 显示地图

MKMapView 控件提供了一个复杂的用户界面，用于在设备上呈现映射数据，无需额外编码。一旦在 Interface Builder 中将 MKMapView 控件放置在窗口上，您的应用程序即可立即显示、平移和缩放 Google Maps 图像，并显示设备的当前位置（当然使用 CoreLocation）。

唯一的注意事项是，由于地图图像是从 Internet 下载的，使用 MKMapView 需要网络连接（无论是蜂窝数据还是无线网络）。客户端本身会缓存图像，因此当设备离线时，它将显示最近查看位置的地图数据，但无法下载新的地图数据。这对于 iPod Touch 上的应用程序尤其重要，因为这些应用程序不太可能始终连接到网络。

MKMapView 具有许多属性，用于控制用户如何与其交互。

- UserInteractionEnabled：当设置为 false 时，地图不响应任何用户输入；它无法滚动或缩放，并且图钉（包括当前用户位置）在触摸时不会显示其呼出。此属性会替代 ZoomEnabled 和 ScrollEnabled。

- ZoomEnabled：当为 false 时，用户无法捏合缩放地图，尽管滚动和图钉呼出仍然有效。

- ScrollEnabled：当为 false 时，用户无法在地图周围滚动（即，无法更改代码中设置的中心点）。缩放和图钉呼出仍然有效。

- ShowUserLocation：这是一个简单的属性，如果可以确定设备位置，会导致地图显示蓝色点（以及“精度光晕”）。地图也将居中并缩放到该位置。它可以通过 Interface Builder 中的复选框设置，或在 MKMapView 实例上以编程方式设置。

- MapType：这是一个枚举，定义了可用于显示的地图图像类型；与 Internet 用户使用 Google Maps 时熟悉的相同三个选项：

  - Standard：道路地图

  - Satellite：航空摄影图像

  - Hybrid：叠加了道路和地名的航空图像

以下 MapKit 示例演示了这些属性。创建一个新的 MonoTouch 应用程序 Mapping03，并使用 Interface Builder 将 MKMapView 和 UISegmentedControl 拖动到窗口上，如图 7-11 所示。

然后将清单 7-5 中的代码添加到 Main.cs，以连接地图类型选择并设置刚才描述的属性。

```
LISTING 7-5: Simple map display (Mapping03.Main.cs)
public partial class AppDelegate : UIApplicationDelegate
{
    public override void OnActivated (UIApplication application)
    {
    }
    public override bool FinishedLaunching (UIApplication a, NSDictionary o)
    {
        MapType.ValueChanged += delegate
        {
            if (MapType.SelectedSegment == 0)
                Map.MapType = MKMapType.Standard;
            else if (MapType.SelectedSegment == 1)
                Map.MapType = MKMapType.Satellite;
            else if (MapType.SelectedSegment == 2)
                Map.MapType = MKMapType.Hybrid;
        };

        Map.ShowsUserLocation = true;
        Map.MapType = MonoTouch.MapKit.MKMapType.Standard; // Hybrid | Satellite
        Map.Region = new MKCoordinateRegion (
            new CLLocationCoordinate2D(37.331689, -122.030731)
            , new MKCoordinateSpan(0.5, 0.5));

        Map.ZoomEnabled = true; // false cannot zoom
        Map.ScrollEnabled = true; // false cannot scroll
        Map.UserInteractionEnabled = true; // false cannot even click on pin
        window.MakeKeyAndVisible ();
        return true;
    }
}
```

![](img/8b5a616556444d23bb432b7d662a9d57_186_0.png)

图 7-11

### 标注地图

向地图添加图钉标记需要创建并添加 MKAnnotations 到 MKMapView。当从 Objective-C 使用 MapKit 框架时，MKAnnotation 是一个协议——类似于 C# 中接口的概念，但协议可以有可选成员。在 MonoTouch 中，像 MKAnnotation 这样的协议被建模为抽象类，以便在您的应用程序中实现。在 MKAnnotation 的情况下，需要三个属性：Coordinate、Title 和 Subtitle。清单 7-6 中的子类添加了私有支持变量和一个构造函数来设置它们；但是，其他实现可能会有所不同。

```
LISTING 7-6: MKAnnotation subclass (Mapping04/Main.cs)
public class MyAnnotation : MKAnnotation
{
    private CLLocationCoordinate2D coordinate;
    private string title, subtitle;
    public override CLLocationCoordinate2D Coordinate
    {
        get { return coordinate; }
    }
    public override string Title
    {
        get { return title; }
    }
    public override string Subtitle
    {
        get { return subtitle; }
    }
    public MyAnnotation (CLLocationCoordinate2D l, string t, string s)
    {
        coordinate = l;
        title = t;
        subtitle = s;
    }
}
```

要试用 MyAnnotation，请创建一个新的 MonoTouch 应用程序 Mapping04（已为此用途更新），使用 Interface Builder 绘制图 7-12 中的控件，并连接 MKMapView 和两个 UIButton 的出口。

将清单 7-7 中的代码添加到 Main.cs，并在 // TODO: 注释指示的位置包含 MyAnnotation 类。代码的关键元素是：

- > 应用程序中硬编码了一组 MyAnnotation 对象列表。此列表可能是 Web 服务调用的结果、应用程序中的自定义数据集，或您能找到的任何其他位置数据源。

- > AddButton_TouchUpInside 调用 Map.AddAnnotationObject()，这会导致图钉出现在地图上。

- > CenterButton_TouchUpInside 调用 Map.SetCenterCoordinate()，这会将地图移动以将图钉显示在中心。第二个参数导致更改动画化；如果设置为 false，地图只是在新位置重新绘制。

Map_GetViewForAnnotation 允许在地图上出现之前自定义图钉和关联的呼出。请注意，此委托是用等号分配的，而不是像按钮委托那样用加等号附加。这是一个重要的区别：GetViewForAnnotation 是 MKMapView 类的属性，而不是事件。

两个 UserLocation 属性已被自定义，更改了触摸蓝色当前位置标记时出现的文本。

![](img/8b5a616556444d23bb432b7d662a9d57_188_0.png)

### 清单 7-7（续）

```
LISTING 7-7: Annotating the map (Mapping04/Main.cs)
public partial class AppDelegate : UIApplicationDelegate
{
    // This method is required in iPhoneOS 3.0
    public override void OnActivated (UIApplication application) {
        List<MyAnnotation> pins = new List<MyAnnotation>();
    }
    public override bool FinishedLaunching (UIApplication a, NSDictionary o)
    {
        MapType.ValueChanged += delegate
        {
            if (MapType.SelectedSegment == 0)
            {
                Map.MapType = MKMapType.Standard;
            }
            else if (MapType.SelectedSegment == 1)
            {
                Map.MapType = MKMapType.Satellite;
            }
            else if (MapType.SelectedSegment == 2)
            {
                Map.MapType = MKMapType.Hybrid;
            }
        };
        int pinCount=0;
        // initialize pins collection
        pins.Add(new MyAnnotation(new CLLocationCoordinate2D(37.2, -122.4)
            , "Annotation #1", "Red pin"));
        pins.Add(new MyAnnotation(new CLLocationCoordinate2D(37.6, -122.2)
            , "Annotation #2", "Red pin"));
        pins.Add(new MyAnnotation(new CLLocationCoordinate2D(37.4, -122.0)
            , "Annotation #3", "Red pin"));
        AddButton.TouchUpInside += delegate
        {
            // Add a pin
            if (pinCount < pins.Count)
            {
                Map.AddAnnotationObject(pins[pinCount++]);
            }
        };
        CenterButton.TouchUpInside += delegate
        {
            // navigate to pin location
            if (pinCount > 0)
            {
                Map.SetCenterCoordinate(pins[pinCount-1].Coordinate, true);
            }
        };
        Map.GetViewForAnnotation = delegate
            (MKMapView mapView, NSObject annotation)
        {
            if (annotation is MKUserLocation) return null; // line 1
            var mapAnnotation = (MyAnnotation)annotation; // line 2
            var pinView = new MKPinAnnotationView(mapAnnotation,"mypin"); // line 3
            pinView.AnimatesDrop = true; // line 4
            pinView.CanShowCallout = true;
            //TODO: add callouts later here
            //TODO: add pin color customisation here later
            return pinView; // line 8
        };
        Map.Region = new MKCoordinateRegion(
            new CLLocationCoordinate2D(37.331689, -122.0307311)
            , new MKCoordinateSpan (0.5, 0.5));
        Map.UserLocation.Title = "You are here.";
        Map.UserLocation.Subtitle = "Location of your device";
        window.MakeKeyAndVisible ();
        return true;
    }
}
//TODO: MyAnnotation class goes here (Listing 7-6)
```





标注（或气泡）是通过调用 Map.AddAnnotationObject() 添加的。Map.GetViewForAnnotation 通常在随后被调用——每当标注在地图上变为可见时都会执行，以便获取相关的 View 对象，从而将标注放置在其中。以下是 GetViewForAnnotation 方法的一些重要特性，供您审阅：

- 第 1 行如果 annotation 参数的类型是 MKUserLocation，则立即返回。这是因为该方法会为添加到地图的每个标注调用，包括当前位置标记，而您不希望对其进行自定义。
- 第 2 行将 annotation 参数转换为 MKAnnotation 的子类。这一点很重要，因为参数的类型是 NSObject，不允许您访问自定义大头针所需的任何 MKAnnotation 属性。
- 第 3 行创建 MKPinAnnotationView 的新实例，并传递 MyAnnotation 类以提供气泡文本和位置信息。第二个参数 "mypin" 用于重用对象以节省内存，本章后面将详细讨论。
- AnimatesDrop 决定大头针是从屏幕顶部“掉落”到地图上，还是直接就地出现。
- CanShowCallout 决定触摸大头针时是否显示气泡。如果此值为 false，即使已创建气泡，也不会显示。
- 第 8 行返回 MKPinAnnotationView 以添加到 MKMapView。

图 7-13 中的完成应用程序显示了带有已显示气泡的标注。

![](img/8b5a616556444d23bb432b7d662a9d57_190_0.png)

### 图 7-13

> > Objective-C 没有与 .NET 相同的事件概念，这就是 iPhone SDK 使用委托类模式的原因，以提供一种机制将代码“回调”到您的代码中。委托模式在本章中已多次用于 CoreLocation 功能。
> > MonoTouch 的早期版本也要求 MKMapKit 使用 MKMapViewDelegate 的子类来处理 GetViewForAnnotation 和 RegionDidChange 等方法；然而，这种模式对 C# 程序员来说很陌生。MonoTouch 团队正在逐渐通过公开 .NET 事件和属性来替代委托类，使 Objective-C API 更像 .NET。
> > 结果就是本示例中的 GetViewForAnnotation 委托——使用起来更加简单，因为不需要额外的类。MKMapView.Delegate = MKMapViewDelegate 子类方法仍然有效，但相比于更简洁的 C# 语法，没有任何优势。
> > 随着时间推移，iPhone SDK 中使用委托的其他领域很可能会在 MonoTouch 中通过添加 C# 事件而得到类似的“改进”。

### 缩放级别

前面代码中设置 `Region` 使用 `MKCoordinateSpan` 结构，相当于设置“缩放级别”。传递给 `MKCoordinateSpan` 的单位是 *纬度和经度的度数* —— 在赤道附近，纬度或经一度约为 111 千米/70 英里。当您接近两极时，经度度数会汇聚，它们之间的距离减小，而纬度度数之间的距离基本保持不变。您不会为屏幕计算确切的正确宽高比，因为地图控件会自动尝试容纳您请求的跨度，并将其匹配到最接近的可用“实际”缩放级别。例如，清单 7-5 中的代码使用 `MKCoordinateSpanMake(0.5, 0.5)`；但是，在地图绘制后查询 `Map.Region.Span.LatitudeDelta` 和 `LongitudeDelta` 显示实际值为 0.88447、0.87890。这大约是 95 千米/61 英里的可见地形，与您在屏幕上看到的非常接近。

换一种方式来看，流行的基于 Web 的映射工具通常将其“最缩小”显示视为级别 1，并且每缩放一级就将视口大小 *减半*。表 7-3 显示了这些级别与您可以传递给 `MKCoordinateSpan` 的度数之间的粗略比较——请注意，级别 13 与前面描述的地图分辨率 (0.5, 0.5) 非常接近。

| 缩放级别 | 度数 | 缩放级别 | 度数 |
| :--- | :--- | :--- | :--- |
| 1 | 360（世界） | 10 | 0.70313 |
| 2 | 180 | 11 | 0.35156（城市） |
| 3 | 90 | 12 | 0.17578 |
| 4 | 45（国家） | 13 | 0.08789 |
| 5 | 22.5 | 14 | 0.04395 |
| 6 | 11.25 | 15 | 0.02197（郊区） |
| 7 | 5.625（州） | 16 | 0.01099 |
| 8 | 2.8125 | 17 | 0.00549 |
| 9 | 1.40625 | 18 | 0.00275（街道） |

图 7-14 显示了使用这些参数的地图：(180, 180)、(10, 10)、(0.5, 0.5)、(0.02, 0.02) 和 (0.00275, 0.00275)。

![](img/8b5a616556444d23bb432b7d662a9d57_192_0.png)

### 图 7-14

您可以使用前面的表格选择适当的缩放级别来显示单个点，或者如果您有一组位置，可以计算适当的 Span。使用以下代码替换 CenterButton.TouchUpInside 委托，以计算包含地图上所有当前标注的适当 Span：

```
// Centering on a group of locations
CenterButton.TouchUpInside += delegate
{
    // expects at least one Annotation;
    var userWasVisible = Map.ShowUserLocation;
    Map.ShowUserLocation = false; // ignoring the blue blip
    // start with the widest possible viewport
    var tl = new MapKit.MKMapRect(0,-180,90,180); // top left
    var br = new CLLocationCoordinate2D(90,-180); // bottom right
    foreach (var an in Map.Annotations)
    {
        // narrow the viewport bit-by-bit
        tl.Longitude = Math.Min(tl.Longitude, an.Coordinate.Longitude);
        tl.Latitude = Math.Max(tl.Latitude, an.Coordinate.Latitude);
        br.Longitude = Math.Max(br.Longitude, an.Coordinate.Longitude);
        br.Latitude = Math.Min(br.Latitude, an.Coordinate.Latitude);
    }
    var center = new CLLocationCoordinate2D
    (
        // divide the range by two to get the center
        Latitude = tl.Latitude - (tl.Latitude - br.Latitude) * 0.5
        Longitude = tl.Longitude + (br.Longitude - tl.Longitude) * 0.5
    );
    var span = new MKCoordinateSpan
    (
        // calculate the span, with 20% margin so pins aren't on the edge
        LatitudeDelta = Math.Abs(tl.Latitude - br.Latitude) * 1.2
        LongitudeDelta = Math.Abs(br.Longitude - tl.Longitude) * 1.2
    );
    var region = new MKCoordinateRegion( Center : center, Span : span);
    region = Map.RegionThatFits(region); // adjusts zoom level too
    Map.SetRegion(region, true); // animated transition
    Map.ShowUserLocation = userWasVisible;
}
Mapping04aMain.cs
```

数学相当不言自明——最后，您计算出了一个中心点和由最外层标注界定的矩形（加上 20% 的缓冲，以免大头针被遮挡）。RegionThatFits 方法获取这些信息并对其进行调整，以返回适合地图视图的 Region，然后将其提供给 SetRegion，并附带参数以动画化更改后的视图。

> 用于查找适当缩放级别和边界框的算法灵感来自此网站上的 Objective-C 示例：http://codisalc.com/blog/zoom-mkmapview-to-fit-annotations

### 功能性标注

默认大头针气泡功能不够强大——在地图应用程序中，气泡文本的两侧有一个图标和一个展开按钮。在清单 7-7 标注 //TODO: 的位置添加清单 7-8 中的代码（不要忘记在 MonoTouch 解决方案中也包含 wrox.png 图像文件，并将其生成操作设置为 Content），以改善气泡的外观和功能。图像文件和完整代码位于章节下载文件夹 Mapping05 中。

```
LISTING 7-8: Setting accessory views (Mapping05Main.cs)
// Left callout image
UIImage img = UIImage.FromFile("wrox.png");
UIImageView imageView = new UIImageView();
imageView.Image = img;
pinView.LeftCalloutAccessoryView = imgView;
// Right callout button
UIButton rightCallout = UIButton.FromType(UIButtonType.DetailDisclosure);
rightCallout.Frame = new System.Drawing.RectangleF(250, 8, 25, 25);
rightCallout.TouchUpInside += delegate
{
    NSUrl url = new NSUrl("http://wrox.com/");
    UIApplication.SharedApplication.OpenUrl(url);
};
pinView.RightCalloutAccessoryView = rightCallout;
```

新气泡如图 7-15 所示。单击展开按钮将打开 Safari 并导航到 Wrox 网站！

![](img/8b5a616556444d23bb432b7d662a9d57_194_0.png)

在清单 7-8 的 rightCallout 声明中，显式创建了一个委托并将其附加到 TouchUpInside 方法以使其功能化。MKMapView 上还有一个名为 CalloutAccessoryControlTapped 的事件，当地图上的任何标注被触摸时，该事件会被调用，并通过单个事件提供类似的功能。

要测试 CalloutAccessoryControlTapped 事件，请将清单 7-8 中的 LeftCalloutAccessoryView 更改为 UIButton，而不是 UIImageView：

```
// left callout image
UIButton leftCallout = UIButton.FromType(UIButtonType.InfoLight);
pinView.LeftCalloutAccessoryView = leftCallout;
```

并将此事件处理程序添加到 MKMapView 实例中：

```
Map.AccessoryControlTapped += delegate
(object sender, MKMapViewAccessoryTappedEventArgs e)
{
    var tapped = e.View.Annotation as MyAnnotation;
    using (var alert = new UIAlertView(tapped.Title,
        tapped.Subtitle + " clicked", null, "OK", null))
    {
        alert.Show();
    }
}
```

结果如图 7-16 所示——您不需要为每个大头针添加 TouchUpInside 处理程序，而是可以在此单一方法中集中行为。使用 CalloutAccessoryControlTapped 的唯一限制是您指定的视图必须是 UIControl 的子类——这不包括 UIImage。

![](img/8b5a616556444d23bb432b7d662a9d57_194_1.png)





### 彩色标注

与 MKAnnotation 关联的图钉颜色也可以通过对代码进行三处小更新来自定义。首先，使用以下代码向 MKAnnotation 子类添加 Color 属性：

```csharp
public class MyAnnotation : MKAnnotation
{
    private MKPinAnnotationColor color;
    public override MKPinAnnotationColor Color
    {
        get { return color; }
    }
    public MyAnnotation (CLLocationCoordinate2D l, string t, string s,
        MKPinAnnotationColor c)
    {
        coordinate = l;
        title = t;
        subtitle = s;
        color = c;
    }
}
```

然后使用颜色值初始化示例图钉 — 目前 MKPinAnnotationColor 枚举仅支持三种颜色：Purple、Green 和 Red。

```csharp
pins.Add(new MyAnnotation(new CLLocationCoordinate2D(37.2, -122.4),
    "Annotation #1", "Purple pin", MKPinAnnotationColor.Purple));
pins.Add(new MyAnnotation(new CLLocationCoordinate2D(37.6, -122.2),
    "Annotation #2", "Green pin", MKPinAnnotationColor.Green));
pins.Add(new MyAnnotation(new CLLocationCoordinate2D(37.4, -122.0),
    "Annotation #3", "Red pin", MKPinAnnotationColor.Red));
```

最后，在 GetViewForAnnotation 委托中设置颜色，代码现在应在地图上显示三种不同颜色的图钉。

```csharp
pinView.PinColor = mapAnnotation.Color;
```

### 性能更佳的标注

前面的示例仅向地图添加了三个标注，因此不太可能导致内存压力或性能问题。但是，某些应用程序会使用几十个或几百个标注，在这些情况下，如果任何一时刻只有少数标注出现在屏幕上，你就不希望创建那么多视图。

MapKit 通过仅在需要标注出现在屏幕上时才调用 Map.GetViewForAnnotation 来实现此功能。如果你的数据包含大量标注，可以安全地将它们全部添加到 MKMapView 中 — 它只会在需要时尝试渲染它们（即，它们的 Coordinate 落在当前 MKMapRegion 内）。在地图平移和缩放时，一些标注会移出视图，而另一些会进入视图 — MapKit 还提供了一种重用 MKPinAnnotationViews 的机制（方式与第 6 章中 UITableView 重用表格单元格非常相似；也类似于 Windows Presentation Foundation 中的虚拟化列表控件）。

清单 7-9 中更新的 GetViewForAnnotation 代码展示了此工作原理。

![](img/8b5a616556444d23bb432b7d662a9d57_196_0.png)

#### 清单 7-9：GetViewForAnnotation 中的可重用标注 (Mapping05/Main.cs)

```csharp
Map.GetViewForAnnotation = delegate
    {
    if (annotation is MKUserLocation) return null; // line 1
    MyAnnotation ma = annotation as MyAnnotation; // line 2
    var pinView=mapView.DequeueReusableAnnotation("mypin"); // line 3
    if (pinView == null) // line 4
    { // new object with same identifier, passing in the annotation
    pinView = new MKPinAnnotationView(ma, "mypin"); // line 5
    }
    else
    { // re-use MKPinAnnotationView with 'mypin' identifier
    pinView.Annotation = annotation; // line 7
    }
    pinView.AnimatesDrop = true; // line 8
    pinView.CanShowCallout = true;
    pinView.PinColor = ma.Color;
    return pinView;
    };
```

与之前的 GetViewForAnnotation 实现相比，更改如下：

- 第 3 行显示 DequeueReusableAnnotation 使用标识符“mypin”从 MKMapView 的未使用对象队列中请求现有的 MKPinAnnotationView。
- 第 5 行显示如果返回 null（意味着没有可重用的对象）则创建新对象。reuseIdentifier“mypin”被传递给新对象：这就是 MKMapView 在未使用对象队列中区分不同类型视图的方式。
- 第 7 行显示将要显示的标注被分配给重用的视图对象。
- 第 8、9 和 10 行在视图返回到地图进行显示之前为其设置属性。

为了符合 Apple 的人机接口指南，大多数映射应用程序使用标准 MKPinAnnotationView 来放置标记，这意味着你可以使用单个重用标识符从队列中检索这些对象。如果你创建自己的 MKAnnotationView 子类，应该为每种不同类型的视图使用不同的 reuseIdentifier 字符串，否则可能会得到意外结果。代码将检查标注的某个属性以查看需要什么视图，然后在尝试创建对象之前使用正确的 reuseIdentifier 调用 DequeueReusableAnnotation。

### 使用地理编码功能

地理编码功能并非由任何内置框架直接提供，但它是位置感知型应用程序非常有用的功能。MonoTouch 的巨大优势之一是可以将大量现有的 .NET 代码和示例带到 iPhone OS。清单 7-9 中的简单 Geocoder 类使用了多个熟悉的 .NET 库，例如 System.Xml、System.IO 和 System.Net。

要实现地理编码示例，请创建一个新的 MonoTouch iPhone 应用程序 Mapping06，并将清单 7-10 中的代码添加到新的 C# 文件 Geocoder.cs 中。

#### 清单 7-10：使用 Google Maps API 对地址进行地理编码 (Mapping06Geocoder.cs)

```csharp
/// <summary>
// Documentation for the service
// http://code.google.com/apis/maps/documentation/geocoding/
// </summary>
public class Geocoder
{
    /// <summary>
    // Sign up for a Google Maps key to pass in
    // http://code.google.com/apis/maps/signup.html
    // </summary>
    public string GeocoderKey
    {
        set { _GoogleMapsKey = value; }
    }

    private string _GoogleMapsKey = "";
    private string xmlString = "";
    public bool LocateGoogle(string query, out CLLocationCoordinate2D result)
    {
        string url = "http://maps.google.com/maps/geo?q={0}&output=xml&key="
            + _GoogleMapsKey;
        url = String.Format(url, query);
        XmlNodeList coords = null;
        result = new CLLocationCoordinate2D(0, 0);
        try
        {
            xmlString = GetUrl(url);
            XmlDocument xd = new XmlDocument();
            xd.LoadXml(xmlString);
            XmlNamespaceManager nsm = new XmlNamespaceManager(xd.NameTable);
            coords = xd.GetElementsByTagName("coordinates")[0];
        }
        catch { }
        string gl = "";
        if (coords != null)
        {
            string[] coordinateArray = coords.InnerText.Split(',');
            if (coordinateArray.Length > 2)
            {
                result = new CLLocationCoordinate2D(
                    Convert.ToDouble(coordinateArray[1].ToString()),
                    Convert.ToDouble(coordinateArray[0].ToString()));
                return true;
            }
        }
        return false;
    }
    private static string GetUrl(string url)
    {
        string result = string.Empty;
        System.Net.WebClient Client = new WebClient();
        using (Stream stm = Client.OpenRead(url))
        {
            StreamReader sr = new StreamReader(stm);
            result = sr.ReadToEnd();
        }
        return result;
    }
}
```

要构建用户界面，请使用 Interface Builder 将 UISearchBar 和 MKMapView 添加到 MainWindow.xib（参见图 7-17）并创建必要的出口。

![](img/8b5a616556444d23bb432b7d662a9d57_198_0.png)

#### 图 7-17

与 CLLocationManager 类似，搜索栏需要一个委托子类来处理其生成的事件。清单 7-11 并非 UISearchBarDelegate 的完整实现，但它实现了启用地图搜索所需的行为。它使用自定义 Geocoder（清单 7-10）从 Google 的 Web 服务中检索纬度/经度，并使用清单 7-6 中的 MyAnnotation 子类将位置添加到地图。一旦 Geocoder 类返回位置，你就将地图居中于该位置并添加一个标注来标记该位置。

![](img/8b5a616556444d23bb432b7d662a9d57_199_0.png)

#### 清单 7-11：基本 UISearchBarDelegate (Mapping06/Main.cs)

```csharp
public class MySearchBarDelegate : UISearchBarDelegate
{
    private AppDelegate app;
    private MyAnnotation lastResult;
    public MySearchBarDelegate (AppDelegate a)
    {
        app = a;
    }
    public override void SearchButtonClicked (UISearchBar searchBar)
    {
        var g = new Geocoder(GoogleMapsKey);
        CLLocationCoordinate2D location;
        if (g.LocateGoogle(searchBar.Text, out location))
        {
            if (lastResult != null)
            {
                app.Map.RemoveAnnotation(lastResult);
                app.Map.SetCenterCoordinate(location,true);
                var pin = new MyAnnotation(
                    location
                    , searchBar.Text
                    , location.Latitude + "," + location.Longitude
                    );
                app.Map.AddAnnotationObject(pin);
                lastResult = pin;
            }
            else
            {
                using (var alert = new UIAlertView("Not found",
                    "No match found for " + searchBar.Text, null, "OK", null))
                {
                    alert.Show();
                }
            }
        }
    }
}
```

将清单 7-12 键入 Main.cs。请注意，必须在 http://code.google.com/apis/maps/signup.html 注册 Google Maps 密钥才能使用此类。收到密钥后，将其粘贴到代码中的相应位置。





### 清单 7-12：地理编码 (Mapping06/Main.cs)

```
public partial class AppDelegate : UIApplicationDelegate
{
// This method is required in iPhoneOS 3.0
public override void OnActivated (UIApplication application) {}
// http://code.google.com/apis/maps/signup.html
public static string GoogleMapsKey = "YOU_MUST_OBTAIN_A_KEY_TO_PASTE_HERE";
public override bool FinishedLaunching (UIApplication a, NSDictionary o)
{
MapType.ViewChanged += delegate
{
if (MapType.SelectedSegment == 0)
Map.MapType = MKMapType.Standard;
else if (MapType.SelectedSegment == 1)
Map.MapType = MKMapType.Satellite;
else if (MapType.SelectedSegment == 2)
Map.MapType = MKMapType.Hybrid;
};
Map.MapType = MonoTouch.MapKit.MKMapType.Standard; // Hybrid | Satellite
Map.Region = new MKCoordinateRegion(
new CLLocationCoordinate2D(37.331689, -122.030731),
new MKCoordinateSpan(0.5,0.5));
Map.GetViewForAnnotation = delegate
(MKMapView mapView, NSObject annotation)
{
if (annotation is MKUserLocation) return null;
var mapAnnotation = (MyAnnotation)annotation;
var pinView = mapView.DequeueReusableAnnotation ("search");
if (pinView == null)
{ // create new view
pinView = new MKPinAnnotationView(mapAnnotation, "search");
}
else
{ // re-use view, with new annotation
pinView.Annotation = annotation;
}
pinView.AnimatesDrop = true;
pinView.PinColor = MKPinAnnotationColor.Red;
pinView.CanShowCallout = true;
return pinView;
};
SearchDelegate = new MySearchBarDelegate(this);
window.MakeKeyAndVisible ();
return true;
}
// MKAnnotation from Listing 7-6
// SearchBarDelegate from Listing 7-11...
}
```

图 7-18 展示了地理编码器的工作情况。它应该能够成功定位您原本会在 Google 地图中输入的任何搜索字符串。

### 摘要

在本章中，您了解了为 iPhone OS 设备提供基于位置的服务和映射功能的两个不同框架：CoreLocation 和 MapKit。

您构建了示例来：

- 确定设备的当前位置、其朝向以及该位置最近的地址。
- 以不同精度级别跟踪移动。
- 显示地图并将图像从道路视图更改为混合视图或卫星摄影。
- 向地图添加图钉标记。
- 自定义图钉标记以显示信息文本、图像和按钮，并为这些按钮添加功能。
- 使用标准 .NET Framework 类，利用 Google Web 服务和 MKMapKit 构建简单的地理编码器。

在此过程中，您了解了 MonoTouch 对 MapKit 实现的一些独特问题（例如向 MKMapKit 类添加 .NET 事件），以及处理应用程序中位置数据精度不一的策略。

![](img/8b5a616556444d23bb432b7d662a9d57_201_0.png)

图 7-18

## 应用程序设置

#### 本章内容

- 探索 Info.plist
- 查看设置包
- 读取和更新您的设置

本章专注于应用程序设置，并探讨了 MonoTouch 应用程序设置的两个方面：Info.plist 和您的设置包。

- Info.plist 包含有关您的应用程序及其外观和行为的一些基本信息。
- 您的设置包是用于存储需要在会话之间持久保留的数据的地方。

本章探讨了您可能希望在 Info.plist 中设置哪些设置以及原因，然后探讨了读取和使用您在设置包中保存的设置所需的代码。

本章还将带您构建社交媒体类应用程序中可能包含的设置。逐步操作过程中，您将在属性列表编辑器中检查 Root.plist，并查看由此生成的设置对话框。

#### 探索 Info.plist

Info.plist 是信息属性列表的缩写，是一个包含应用程序基本配置信息的结构化文本文件。该文件本身使用 Unicode UTF-8 编码，内容使用 XML 结构化。根 XML 节点名为 "<plist>"，其中包含字典节点 "<dict>"，其内容是一组描述应用程序包不同方面的键和值。iPhone OS 使用这些键和值来获取有关您的应用程序及其配置的信息，并通过确定加载哪个 XIB 来初始显示用户界面。Info.plist 名称区分大小写，必须以大写字母 I 开头。在 iPhone 应用程序中，该文件位于包目录的顶层。

典型的 Info.plist 文件内容向系统传达以下信息：

- 要为应用程序显示的用户可见名称
- 用于在运行时定位包的唯一标识符字符串（通常采用 com.yourcompany.appname 形式）
- 版本信息
- 关于应用程序最初如何呈现内容的信息

在大多数情况下，您不需要真正编辑此文件或操作这些值。MonoDevelop 在 iPhone 应用程序设置选项对话框中处理这些任务，如图 8-1 所示，可以通过右键单击 iPhone 项目并选择“选项”，然后选择“iPhone 应用程序设置”来找到它。

![](img/8b5a616556444d23bb432b7d662a9d57_203_0.png)

以下各部分将探讨您可能需要编辑的一些值及其作用。

#### UIStatusBarHidden

这是一个布尔值，设置为 true 时，应用程序将隐藏状态栏启动。另一种方法是在应用程序委托的 FinishedLaunching 事件下执行此操作。在此方法中，您可以添加以下行：

```
// Hide the Status Bar
UIApplication.SharedApplication.StatusBarHidden = true;
```

这会隐藏状态栏，但仅在应用程序（嗯）完成启动后才生效。因此，您的启动屏幕在大部分显示期间都会带有状态栏。但是，如果您使用 `Info.plist` 设置，状态栏将始终隐藏。

#### UIInterfaceOrientation

这是一个带有字符串值的键。可用选项是 iPhone 的方向选项。如果您希望应用程序以横向模式启动，需要设置此键。此处的默认值为标准纵向。

如果您希望应用程序以横向模式启动，请使用 `UIInterfaceOrientationLandscapeLeft` 或 `UIInterfaceOrientationLandscapeRight`。

您也可以使用 `UIInterfaceOrientationPortraitUpsideDown` 以倒置模式启动。

这些值是整个应用程序中手机的可用方向。

#### UIRequiresPersistentWiFi

这是一个布尔键，设置为 `true` 时，应用程序启动时将操作 Wi-Fi 连接。如果您的应用程序没有 Wi-Fi 无法工作，请使用此项。在没有 Wi-Fi 可用时向用户显示错误时，这尤其有帮助。

> Apple 希望您在 Wi-Fi 不可用时通知用户（换句话说，如果您不这样做，他们会拒绝您的应用程序），并且由于此键在启动时打开连接，它会为您处理用户通知。

如果此值设置为 `false`（即默认值），操作系统将在 30 分钟后关闭任何活动连接。

#### UIPrerenderedIcon

当您将 57x57 图标放入应用程序时，您会注意到当它出现在主屏幕上时，它带有添加的光泽效果并看起来有光泽。嗯，有时您不想要那样。如果您希望图标按照您设计的方式显示，没有光泽和光泽效果，请将此布尔键设置为 `true`，它将关闭渲染效果。

#### 查看设置包

用户习惯于所有程序和网站都提供一个首选项窗口，用户可以在其中设置应用程序特定的选项。iPhone OS 为用户提供了一个名为“设置”的专用应用程序，允许用户控制其 iPhone 及其上安装的各个应用程序的首选项。本节将向您展示如何将应用程序的设置添加到“设置”应用程序，并向您展示如何从应用程序内部访问这些设置。





### 设置应用程序

设置应用程序允许用户输入和更改任何带有设置包的应用程序的偏好设置。设置包是构建到应用程序包中的一组文件，用于告诉设置应用程序该应用程序希望从用户那里收集哪些偏好设置。

图 8-2 显示了打开的设置应用程序，用户可以在其中为其 iPhone 或特定应用程序设置偏好设置。

设置应用程序充当 iPhone 用户默认值机制的通用用户界面。用户默认值是应用程序偏好设置的一部分，用于存储和检索偏好设置，并由 NSUserDefaults 类实现。您的应用程序使用 NSUserDefaults 通过键值读取和存储偏好数据，就像您从 NSDictionary 访问键控数据一样。区别在于 NSUserDefaults 数据被持久化到文件系统，而不是存储在内存中的对象实例中。

如果您在应用中使用设置包，您可以免费从设置应用程序获得用户界面。您创建一个定义应用程序可用设置的属性列表，设置应用程序会为您创建界面。

然而，使用设置应用程序也有其局限性。用户在应用程序运行时可能需要更改的任何偏好设置都不应仅限于设置应用程序。如果您构建了一个沉浸式应用程序，通常希望从应用程序内部提供一个偏好设置视图，以便用户无需退出即可进行更改。这一点在游戏中尤其正确；但是，即使是实用程序和生产力应用程序，有时也可能有用户应该能够在不离开应用程序的情况下更改的偏好设置。本章后面您将学习如何直接在应用程序中从用户那里收集偏好设置，并将其存储在 iPhone 的用户默认值中。

![](img/8b5a616556444d23bb432b7d662a9d57_205_0.png)

图 8-2 因为您的用户默认值已更新，设置发生更改。

### 将您的应用添加到设置应用程序

您要做的第一件事是实现一个设置包，以便当用户启动设置应用程序时，他或她可以找到您应用程序的条目。一旦进入设置应用程序，如果用户选择您的应用程序，他或她将钻取到一个仅显示与您的应用相关的偏好设置的视图中。设置应用程序可以使用大量来自 iPhone 的 UI 元素来从用户那里收集输入。

### 使用设置包

设置应用程序根据给定应用程序内部设置包的内容来显示该应用程序的偏好设置。每个设置包都必须有一个名为 Root.plist 的属性列表，用于定义根级偏好设置视图。此属性列表必须遵循非常精确的格式。当设置应用程序找到带有适当 Root.plist 文件的设置包时，设置应用程序会根据属性列表的内容为您的应用程序构建设置视图。如果您希望偏好设置包含任何子视图，则必须向包中添加其他属性列表，并为每个子视图向 Root.plist 添加一个条目。本章后面将详细介绍此内容。

### 将设置包添加到您的项目中

目前在 MonoDevelop 中添加设置包是一个两步过程：

- 1. 首先您必须创建 Settings.bundle。为此，您需要右键单击 Project ➤ Add ➤ New Folder，然后将此文件夹命名为 Settings.bundle
- 2. 然后右键单击 Settings.bundle，选择 Add ➤ New File ➤ XML ➤ Empty XML File，并将其命名为 Root.plist。

图 8-3 显示了 iPhone 主屏幕上的新建 XML 文件对话框。

![](img/8b5a616556444d23bb432b7d662a9d57_206_0.png)

图 8-3

### 设置您的属性列表

如果双击 Root.plist，将打开属性列表编辑器。在此处，您可以编辑文件并确保其格式正确，以便设置应用程序能够读取。在深入了解格式细节之前，最好先回顾一下属性列表的一些基础知识。所有属性列表都有一个节点类型为 Dictionary 的根节点。这意味着该节点使用键/值对存储项目，就像 NSDictionary 一样。Dictionary 节点的所有子节点都必须同时具有键和值。要成为有效的属性列表，您的 Root.plist 必须只有一个根节点，所有其他节点都必须位于其下。

可以将几种不同类型的节点放入属性列表中。除了允许存储子节点的 Dictionary 节点外，还有存储其他节点有序列表的 Array 节点，类似于 NSArray。Dictionary 和 Array 类型是唯一可以包含其他节点的属性列表节点类型。还有许多其他专门用于存储数据的节点类型。数据节点类型包括 Boolean、Data（Base64 编码的数据，例如 NSData）、Date、Number 和 String。

根节点下的第一个项目需要是 PreferenceSpecifiers，并且它是一个数组。此数组节点旨在保存一组字典节点，每个字典节点代表用户可以输入的单个偏好设置，或用户可以钻取的单个子视图。

在使用属性列表编辑器编辑 Root.plist 之前，您必须在文本编辑器中打开此文件以设置基础内容。以下代码显示了拥有有效 Root.plist 所需的所有内容。将此代码就位后，您可以保存文件。如前所述，双击 Root.plist 时，它将打开属性列表编辑器，您的应用程序设置基础已准备就绪。

```
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/
PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
	<key>Title</key>
	<string>App Settings</string>
	<key>StringsTable</key>
	<string>Root</string>
	<key>PreferenceSpecifiers</key>
	<array>
	<dict>
		<key>Type</key>
		<string>PSGroupSpecifier</string>
		<key>Title</key>
		<string>Optional Title</string>
	</dict>
	</array>
</dict>
</plist>
```

图 8-4 显示了带有 Root.plist 基础的属性列表编辑器。

![](img/8b5a616556444d23bb432b7d662a9d57_207_0.png)

您现在需要向 PreferenceSpecifiers 节点添加一个子项目。

- 1. 突出显示 PreferenceSpecifiers 节点，然后单击左上角的“添加子项”按钮。
- 2. 属性列表编辑器将为您创建一个名为 Item 0 的项目。您需要确保它的类型是 Dictionary。
- 3. 您需要告诉设置应用程序此项目将是什么类型，因此需要突出显示此新创建的项目，并再次单击“添加子项”按钮。此项目的键将是 Type，类型将是 String，值将是 PSGroupSpecifier。

PSGroupSpecifier 用于指示新组的开始。此项目之后的每个项目都属于同一组，直到找到下一个 PSGroupSpecifier。设置应用程序使用分组的 UITableView 来显示设置，PSGroupSpecifier 项目的 Title 键用作 UITableView 分区标题文本。但是，Title 键是可选的，不是必需的。

> 您需要确保 PreferenceSpecifiers 节点中的第一个项目始终是 PSGroupSpecifier 项目，因为每个有效的 Root.plist 都至少需要一个 PSGroupSpecifier 项目。

图 8-5 显示了带有 PSGroupSpecifier 项目基础的属性列表编辑器。

![](img/8b5a616556444d23bb432b7d662a9d57_208_0.png)

图 8-5

### 添加文本字段

现在您已经处理完 Root.plist 的所有基础内容，可以继续添加一些字段来收集输入。您可以从最简单、最常用的项目开始，即文本字段。

- 1. 您需要向 PreferenceSpecifiers 节点添加另一个子项；但是，您不能简单地选择 PreferenceSpecifiers 节点并单击“添加子项”，因为这会将新项目插入到 PSGroupSpecifier 项目之上，这会使您的 Root.plist 无效



因为该项必须位于一个组中。为处理此问题，您需要确保 `PSGroupSpecifier` 项已关闭。您可以通过单击该项旁边的披露指示器来完成此操作。突出显示该项，您应该会在最右侧看到一个加号图标。单击此图标会在适当位置添加新项。

图 8-6 显示了属性列表编辑器，其中 `PSGroupSpecifier` 项已关闭并突出显示，以便您可以在适当位置添加新项。

![](img/8b5a616556444d23bb432b7d662a9d57_209_0.png)

#### 图 8-6

- 2. 默认情况下，此新节点的类型为 `String`，但这不是您想要的。`PreferenceSpecifiers` 数组中的每个项都必须是 `Dictionary` 类型。您可以通过单击 `Type` 下方的单词 `String` 并将其更改为 `Dictionary` 来更改此类型。

- 3. 现在您需要展开此新项，以便可以向其添加适当的子节点，让设置应用程序知道此字段应如何显示和操作。单击该项旁边的披露图标，使其向下指。它目前不会显示任何内容，因为您没有任何子节点，但这会启用“添加子节点”按钮。单击该按钮，新节点将出现在您的项下方。此新节点的类型为 `String`，而这一次这正是您想要的。将键更改为 `Type`，将值更改为 `PSTextFieldSpecifier`，这是告诉设置应用程序您希望用户如何编辑设置的方式——使用文本字段。

- 4. 您需要定义要显示在文本字段旁边的标签。单击行右侧带有加号图标的按钮，向字典中添加另一项。此节点的键应为 `Title`。您可以将此项的类型保留为 `String`。移动到值列并将其设置为 `Username`。

- 5. 现在单击行末尾的加号按钮，向字典中添加另一项。同样，您要做的第一件事是更改此新条目的键。此条目的键是 `key`。这是您将与 `NSUserDefaults` 类一起用于检索和设置此设置值的键。因此，您还需要为键赋予一个值；对于此示例，请使用 `username`。

- 6. 还有两件事您需要对这个文本字段做。因为它是用于用户名，所以关闭自动大写和自动更正。正如您所知，用户名通常区分大小写，或者是 iPhone 可能会尝试自动更正的单词/短语。您希望防止这两种情况发生，以免让用户感到沮丧。

- 向您的 PSTextFieldSpecifier 项添加另一个子行。此项需要一个键为 AutocapitalizationType，值为 none 的项。这是防止 iPhone 尝试自动大写在此文本字段中输入的任何内容的项。

- 最后，此字段需要的最后一项需要一个键为 AutocorrectionType，值为 no 的项。这项可防止 iPhone 尝试自动更正可能出现在此文本字段中的任何单词或短语。

图 8-7 显示了带有 PSTextFieldSpecifier 的属性列表编辑器，它在设置应用程序中创建带有标签“Username”的文本字段。图 8-8 显示了可视结果。

![](img/8b5a616556444d23bb432b7d662a9d57_210_0.png)

#### 图 8-7

### 添加安全文本字段

您已了解为设置应用程序创建文本字段所需的基础知识。常规文本字段和安全字段之间只有一个区别，因此幸运的是，您可以复制并粘贴刚才创建的项。突出显示该项并按 Command-C，然后按 Command-V 将其粘贴进去。您将看到已创建了一个新项，它具有刚才创建的文本字段项的所有子节点。首先，您需要将标题值更改为 Password，将键值更改为 password。

要使其成为安全文本字段，您需要为此字段添加一个额外的子节点。它需要具有键 isSecure。您需要将其类型从 String 更改为 Boolean。请注意，值不是字符串，而是一个复选标记：选中表示 true，未选中表示 false。

![](img/8b5a616556444d23bb432b7d662a9d57_210_1.png)

#### 图 8-8

图 8-9 显示了带有 PSTextFieldSpecifier 的属性列表编辑器，它将在设置应用程序中创建带有标签“Password”的安全文本字段。图 8-10 显示了可视结果。

![](img/8b5a616556444d23bb432b7d662a9d57_211_0.png)

#### 图 8-9

![](img/8b5a616556444d23bb432b7d662a9d57_211_1.png)

#### 图 8-10

### 添加多值字段

多值字段允许用户从一组预定义的选择中进行选择。它显示带有披露指示器的行，该指示器指向可用的选择。

- 1. 您开始时与其他元素一样，向 PreferenceSpecifiers 节点添加一个子行。单击刚创建的最后一项的披露按钮使其关闭，然后单击行末尾的加号按钮。新创建的子行需要具有键 Type 和值 PSSMultiValueSpecifier。

- 2. 添加第二行，键为 Title，值为 Service。

- 3. 创建第三行，键为 Key，值为 service。

- 4. 现在您来到了实际建立要显示和存储的值的部分。这是通过两个不同的数组来完成的：一个包含显示给用户的值，另一个包含实际存储的值。这样您可以向用户提供非常友好的文本，同时在幕后存储一个数字或内部 ID，这些可能不太适合显示。好消息是，如果您希望标题和值相同，您可以只创建一个数组并复制粘贴！向当前项添加另一个子项。此项需要具有键 Values 和类型 Array。在此项下，您需要创建节点来保存实际值。对于此示例，所有节点都将是 String，并且它们将具有值 Twitter、Facebook 和 Email。因为您希望向用户显示与存储相同的值，您可以复制此项，粘贴它，并将其键名更改为 Titles。

- 5. 多值字段必须且只能有一个值，因此您需要为此字段做的最后一件事是，如果未选择任何值，则设置默认值。为此，您向 PSSMultiValueSpecifier 项添加一个新子项，并为其赋予键 DefaultValue 和值 Twitter。您在 DefaultValue 中给出的值必须是 Values 数组中的有效值（如果它们不同，则不是 Titles 数组）。

图 8-11 显示了带有 PSSMultiValueSpecifier 的属性列表编辑器，它创建了用户可选择的共享服务（Twitter、Facebook、Email）列表。图 8-12 和 8-13 显示了可视结果。

![](img/8b5a616556444d23bb432b7d662a9d57_212_0.png)

#### 图 8-11

![](img/8b5a616556444d23bb432b7d662a9d57_212_1.png)

![](img/8b5a616556444d23bb432b7d662a9d57_212_2.png)

#### 图 8-12

#### 图 8-13

### 添加切换开关

您需要从用户那里获取的下一项是一个布尔值，用于指示应用程序是否与朋友共享。要在偏好设置中捕获布尔值，您将告诉设置应用程序使用 UISwitch，方法是向 PreferenceSpecifiers 数组添加另一项，其类型为 PSToggleSwitchSpecifier。

- 1. 创建一个新子项，并将其类型更改为字典。
- 2. 然后向新创建的项添加一个子项。为子行赋予键 Type，值为 PSToggleSwitchSpecifier。
- 3. 添加另一子行，键为 Title，值为 Share With Friends。
- 4. 接下来，添加一子行，键为 Key，值为 share。
    默认情况下，切换开关会将布尔值 true 或 false 保存到用户默认值中。您可以通过指定可选键 TrueValue 和 FalseValue 来覆盖此行为，并为开启和关闭位置分配不同的值。您可以将字符串、日期或数字分配给开启位置（TrueValue）或关闭位置（FalseValue），以便设置应用程序存储您指定的字符串，而不仅仅是存储 true 或 false。将开启位置设置为保存字符串 Enabled，将关闭位置设置为存储 Disabled。
- 5. 您需要为此项添加两个子项：一个具有键 TrueValue 和值 Enabled，另一个具有键 FalseValue 和值 Disabled。
- 6. 此字典中还有一个必需项，即默认值。如果您未提供可选的 FalseValue 和 TrueValue 项，您将创建一行，键为 DefaultValue，并将类型从字符串更改为布尔值。但是，因为您确实添加了这两个项，所以您放在 DefaultValue 中的值必须与 TrueValue 中传递的值或 FalseValue 中传递的值之一匹配。
- 7. 大多数 iPhone 用户都是社交媒体成瘾者，因此默认启用共享。创建最后一个子项，为其赋予键 DefaultValue 和值 Enabled。请注意，字符串 Enabled 是将存储在用户默认值中的内容，但 UISwitch 仍然显示 On/Off。

图 8-14 显示了带有 PSToggleSwitchSpecifier 的属性列表编辑器，它允许用户开启或关闭共享。图 8-15 显示了可视结果。

![](img/8b5a616556444d23bb432b7d662a9d57_213_0.png)

#### 图 8-14





### 添加滑块

你的最后一项类型是滑块，类似于 iPod 音量控制中的滑块。

- 1. 滑块确实允许你在滑块的开头和结尾放置一个小图形，但不能放置标签，因此通常最佳做法是将滑块放在其自己的 PSGroupSpecifier 中，并使用 Title 键向用户说明他们正在更改什么设置。为了节省一点时间，你可以直接复制粘贴之前创建的 PSGroupSpecifier 项。现在你只需要更改 Title；在此示例中，将其更改为 Refresh Rate。

- 2. 你现在需要为新创建的 PSGroupSpecifier 添加一个同级行。确保它已关闭，然后单击行末尾的加号按钮。与所有保存你的说明符的项目一样，你需要将类型更改为 Dictionary。

- 3. 然后向此项添加一个子项，将其键设置为 Type，将值设置为 PSSliderSpecifier。这会让 Settings 应用程序知道它需要使用 UISlider 来收集用户对此设置的输入。

- 4. 你还需要添加另一个带有 Key 键的子项，以便以后可以检索和更新值。将其值设置为 refreshRate。

- 5. 你可以允许用户在你指定的值范围内选择一个值。在此示例中，允许用户选择 1 到 10 之间的值。PSSliderSpecifier 还需要一个默认值。所有这些值都需要存储为数字而不是字符串。因此，你需要三行额外的行来处理所有这些值。为第一个项指定键 DefaultValue 和值 6。为第二个项指定键 MinimumValue 和值 1，为最后一个项指定键 MaximumValue 和值 10。

- 6. 如前所述，你还可以对 PSSliderSpecifier 进行另一项自定义：为 MinimumValue 和 MaximumValue 提供图片。你需要两行额外的子项：一行 MinimumValueImage，另一行 MaximumValueImage。对于它们的键，填入图片名称。你需要将这些图片文件与 Root.plist 一起复制到 Settings.bundle 目录中。

![](img/8b5a616556444d23bb432b7d662a9d57_214_0.png)

图 8-15

图 8-16 显示了带有 PSGroupSpecifier 的属性列表编辑器，该说明符为 PSSliderSpecifier 显示标签“Refresh Rate”，允许用户选择其数据刷新速率。图 8-17 显示了可视化结果。

![](img/8b5a616556444d23bb432b7d662a9d57_215_0.png)

图 8-16

![](img/8b5a616556444d23bb432b7d662a9d57_215_1.png)

图 8-17

现在你已经完成了所有设置，请查看最终的 XML。

```
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/
PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
<key>Title</key>
<string>AppSettings</string>
<key>StringsTable</key>
<string>Root</string>
<key>PreferenceSpecifiers</key>
<array>
<dict>
<key>Type</key>
<string>PSGroupSpecifier</string>
<key>Title</key>
<string>Optional Title</string>
</dict>
<dict>
<key>Type</key>
<string>PSTextFieldSpecifier</string>
<key>Title</key>
<string>Username</string>
<key>Key</key>
<string>username</string>
<key>AutocapitalizationType</key>
<string>None</string>
<key>AutocorrectionType</key>
<string>No</string>
</dict>
<dict>
<key>Type</key>
<string>PSTextFieldSpecifier</string>
<key>Title</key>
<string>Password</string>
<key>Key</key>
<string>password</string>
<key>IsSecure</key>
<true/>
</dict>
<dict>
<key>Type</key>
<string>PSMultiValueSpecifier</string>
<key>Title</key>
<string>Service</string>
<key>Key</key>
<string>service</string>
<key>DefaultValue</key>
<string>Twitter</string>
<key>Titles</key>
<array>
<string>Twitter</string>
<string>Facebook</string>
<string>Email</string>
</array>
<key>Values</key>
<array>
<string>Twitter</string>
<string>Facebook</string>
<string>Email</string>
</array>
<key>Titles</key>
</array>
<string>Twitter</string>
<string>Facebook</string>
<string>Email</string>
</array>
</dict>
<dict>
<key>Type</key>
<string>PSToggleSwitchSpecifier</string>
<key>Title</key>
<string>Share With Friends</string>
<key>Key</key>
<string>share</string>
<key>DefaultValue</key>
<true/>
<key>Key</key>
<string>enabled</string>
<key>DefaultValue</key>
<false/>
<key>Key</key>
<string>Enabled</string>
</dict>
<dict>
<key>Type</key>
<string>PSGroupSpecifier</string>
<key>Title</key>
<string>Refresh Rate</string>
</dict>
<dict>
<key>Type</key>
<string>PSSliderSpecifier</string>
<key>Key</key>
<string>rate</string>
<key>DefaultValue</key>
<string>1</string>
<key>DefaultValue</key>
<integer>6</integer>
<key>MinimumValue</key>
<integer>1</integer>
<key>MaximumValue</key>
<integer>10</integer>
</dict>
</array>
</dict>
</plist>
```

### 读取你的设置

现在你已经设置好了所有说明符，用户可以通过设置应用程序访问你的设置，你需要一种在自己的应用程序中访问这些设置的方法。事实证明，这非常容易实现。

- 1. 首先，你需要确保已引用 MonoTouch.Foundation。这与引用任何其他类的方式相同：

```
using MonoTouch.Foundation;
```

- 2. （可选）你将使用类 `NSUserDefaults` 来处理与保存的偏好设置的通信，因此你需要创建对该类的引用：

`var prefs = NSUserDefaults.standardUserDefaults();`

- 3. 拥有 `NSUserDefaults` 实例后，你可以进行一些非常简单的调用来获取所需键的值。你将读取在本章前一节中创建的设置；请注意，对于你可能需要的每种变量类型都有一个方法：`StringForKey`、`IntForKey`、`BoolForKey`、`FloatForKey`、`DoubleForKey`、`DictionaryForKey` 和 `ArrayForKey`。你只需使用与你预期的变量类型对应的方法即可：

```
string username = prefs.StringForKey("username");
string password = prefs.StringForKey("password");
string sharingService = prefs.StringForKey("share");
string shareEnabled = prefs.StringForKey("share");
int refreshRate = prefs.IntForKey("refreshRate");
```

### 更新你的设置

你现在知道如何读取设置，但如果需要从应用程序内部进行更改怎么办？

- 1. （可选）同样，你需要确保已引用 `MonoTouch.Foundation`。这使你可以访问 `NSUserDefaults` 类，它为你完成所有繁重的工作。与之前一样，你需要创建对该类的引用：

`var prefs = NSUserDefaults.StandardUserDefaults;`

- 2. 拥有 `NSUserDefaults` 实例后，你只需使用设置的键来设置值，并调用 `Synchronize` 方法，如下所示：

```
prefs["username"] = new NSString(username.ToString());
prefs["password"] = new NSString(password.ToString());
prefs["share"] = new NSString(sharingService.ToString());
prefs["shareEnabled"] = new NSString(shareEnabled.ToString());
prefs["refreshRate"] = prefs.IntForKey("refreshRate");
prefs.Synchronize();
```

你可以将这些知识与你在前几章中学到的屏幕控件知识相结合，为用户可能需要在应用程序内调整的设置创建一个应用内设置视图。

### 摘要

本章向你介绍了 `NSUserDefaults` 类和 `Settings.bundle`，以便你可以允许用户轻松更改应用程序的偏好设置。你还学习了如何从自己的应用程序内轻松读取和更改这些设置。结合你在其他章节中学到的概念和代码，你可以同时提供一个应用内设置视图和设置应用程序内的设置视图。

## 使用设备硬件进行编程

#### 本章内容

- 编程加速度计、设备方向和接近检测支持
- 支持网络
- 以电池寿命为中心进行开发

iPhone 设备内部拥有大量令人兴奋的硬件。虽然这些硬件本身并不引起用户的兴趣，但当应用程序以用户能够理解的方式呈现信息时，就会产生兴奋感。对于构建应用程序的开发者来说，这种硬件非常有趣；它允许应用程序基于此硬件提供非凡的功能。本章将介绍加速度计、设备方向、接近检测、网络和电池。这种硬件的一些示例用途如下：

- 程序可以测试任何连接（WiFi、3G 或 EDGE）上的网络连接是否可用。如果不存在连接，则在尝试上传信息时不显示错误消息，而是可以通知用户没有连接到服务。
- 加速度计可用于从数据源中提取随机数据。当设备被摇晃时，应用程序可以通过从数据源读取随机数据来响应。
- 当用户将设备从竖屏模式切换到横屏模式时，应用程序可以更改向用户显示内容的方式。

大部分设备支持来自 MonoTouch.UIKit.UIDevice 类。UIDevice 类公开了 CurrentDevice 实例，该实例代表当前设备。CurrentDevice 是 UIDevice 类的静态只读成员。UIDevice 类允许开发者获取有关当前设备的信息，例如其唯一 ID（用于



用于唯一标识 iPhone 的内容，包括分配的名称、设备型号、操作系统名称、操作系统版本及其物理设备特征。这些物理设备特征包括设备方向、电池状态和接近传感器。iPhone 的其他组件也提供支持，例如网络栈允许程序测试地址是否可达，以及加速度计，它可以让程序知道设备是否正在被摇晃。

### 响应加速度

加速度计是 iPhone 最有趣的功能之一。UrbanSpoon.com 的 iPhone 应用是 iPhone 最初的原生应用之一，是利用加速度返回随机餐厅数据的绝佳示例。使用该应用时，你只需摇晃 iPhone，应用就会为你找到附近的一家好餐厅。加速度计通常与用户界面元素（例如 UIPicker）一起使用，以随机检索数据。通过编程让 iPhone 响应加速度事件，你可以在用户摇晃 iPhone 时刷新显示给用户的数据。

### 加速度计

一般来说，加速度计测量设备相对于自由落体的实际加速度。iPhone 中的加速度计提供 XYZ 轴的变化，从而允许程序检测设备的方向和移动。由于变化是以 XYZ 轴提供的，因此可以将加速度计算为向量。

MonoTouch 框架通过 MonoTouch.UIKit 命名空间轻松访问加速度计，该命名空间公开了 UIAccelerometer.SharedAccelerometer 成员。该类的实例作为 UIAccelerometer 类的静态只读成员进行访问。

### 使用 XYZ 坐标系

了解加速度计返回数据的方式非常重要。可以使用多个坐标系。最终，Apple 实现了 XYZ 坐标系来提供加速度信息。图 9-1 显示了坐标系中的 iPhone。

假设用户沿 Z 轴方向，如果将 iPhone 朝向用户或远离用户移动，则沿 Z 轴发生加速度。如果将 iPhone 左右移动，则沿 X 轴发生加速度。如果将 iPhone 上下移动，则沿 Y 轴发生加速度。可以确定每个轴上的加速度值。在知道每个轴上的每个值并借助一些数学知识的情况下，还可以计算加速度的总大小以及任何给定时间的加速度方向。

![](img/8b5a616556444d23bb432b7d662a9d57_221_0.png)

### 使用加速度计进行编程

加速度计允许程序读取 iPhone 何时移动并返回有关设备移动的数据。iPhone OS 和 MonoTouch 提供了一种软件解决方案，用于与加速度计集成并处理加速度事件。SharedAccelerometer 是一个共享的 C# 对象，用于访问设备上的加速度硬件。清单 9-1 展示了如何处理加速度事件并将该信息显示给用户。

```
LISTING 9-1: Reading the accelerometer

// The name AppDelegate is referenced in the MainWindow.xib file.
public partial class AppDelegate : UIApplicationDelegate
{
    // This method is invoked when the application has loaded its
    // UI and is ready to run.
    public override bool FinishedLaunching (UIApplication app, NSDictionary options)
    {
        // If you have defined a view, add it here:
        // window.AddSubview (navigationController.View);
        window.MakeKeyAndVisible ();

        //Accelerometer does not work in the Simulator.
        UIAccelerometer.SharedAccelerometer.UpdateInterval = 1 / 10;
        dataLabel.Text = String.Empty;
        UIAccelerometer.SharedAccelerometer.Acceleration += delegate(object sender,
            UIAccelerometerEventArgs e) {
            UIAcceleration acc = e.Acceleration;
            double thresholdValue = 2.0;
            double Velocity = Math.Sqrt(Math.Pow(acc.X, 2) +
                Math.Pow(acc.Y, 2) +
                Math.Pow(acc.Z, 2));
            string statusText = System.Environment.NewLine;
            if (Velocity > thresholdValue) {
                dataLabel.Text = "Velocity: " +
                Velocity.ToString() + strReturn +
                "* X: " + acc.X.ToString() + strReturn +
                "* Y: " + acc.Y.ToString() + strReturn +
                "* Z: " + acc.Z.ToString();
            }
        });
        return true;
    }
}
```

- 加速度计返回 X、Y 和 Z 方向的变化。由开发者执行数学计算来返回加速度的大小和方向。加速度的大小是通过将 X、Y 和 Z 方向的加速度平方相加，然后对总和开平方根来计算的。
- 加速度计在 iPhone 模拟器中不可用。只能在实际设备上进行测试。
- 在此示例中，用户只需摇晃设备，即可在 X、Y、Z 方向以及加速度大小中显示结果。
- 直接设置 UpdateInterval 会影响设备。处理加速度事件的次数越多，设备电池消耗越大。
- UpdateInterval 只能在设备的硬件分辨率范围内。如果每秒请求的更新次数超过硬件支持的次数，则执行硬件支持的最大更新次数。如果 UpdateInterval 对运行应用程序的硬件来说太快，不会发生错误。
- 除非 iPhone 完全静止，否则它很可能正在经历一定程度的加速度。测量的加速度可能显著，也可能不显著。最好设置某种阈值，以便仅在实际需要时才使用加速度。
- 加速度与速度不同。从技术上讲，加速度是单位时间内速度的变化率，因此两者相关。加速度计测量加速度，并可从加速度中确定速度。（该数学讨论超出了本书的范围。）得益于一些基本的微积分，将加速度值与初始位置结合起来，然后计算 iPhone 移动过程中的位置相当容易，即使没有无线连接也可以。

### 使用加速度进行 UI 输入

如前所述，加速度计可用于用户输入。UrbanSpoon 应用拥有本地区域餐厅数据库，使用加速度计在某个区域内对餐厅进行随机搜索。当 iPhone 被摇晃时，会显示随机餐厅类型。然后用户可以更改值并执行搜索。

清单 9-2 显示了一个带有旋转值的 UIPicker。这些图像被加载并在 UIImagePicker 中显示。在此示例中，显示了九张图像，这些图像通过 UIImages 数组加载。

```
LISTING 9-2: Using acceleration to create the UrbanSpoon UI effect

//setting the Animation duration smaller makes the animation tend
//to run quicker.
imageViewPicker.AnimationDuration = .1;
imageViewPicker.Hidden = true;
//Load the images into the UIImageView []
UIImagePickerAnimationImages = new UIImage[] {
    UIImage.FromFile ("images/blur01.png"),
    UIImage.FromFile ("images/blur02.png"),
    UIImage.FromFile ("images/blur03.png"),
    UIImage.FromFile ("images/blur04.png"),
    UIImage.FromFile ("images/blur05.png"),
    UIImage.FromFile ("images/blur06.png"),
    UIImage.FromFile ("images/blur07.png"),
    UIImage.FromFile ("images/blur08.png"),
    UIImage.FromFile ("images/blur09.png")
};
UIAccelerometer.SharedAccelerometer.UpdateInterval = 1/10;
UIAccelerometer.SharedAccelerometer.Acceleration +=
```



delegate(object sender, UIAccelerometerEventArgs e) {
    double Threshold = 1.5;
    double magnitude;
    UIAcceleration acc = e.Acceleration;
    magnitude = Math.Sqrt(Math.Pow(acc.X, 2) + Math.Pow(acc.Y, 2) +
        Math.Pow(acc.Z, 2));
    if (magnitude > Threshold) {
        if (PreviousRun == false)
        {
        // Show the imageViewPicker & Start the Animation
        imageViewPicker.Hidden = false;
        imageViewPicker.StartAnimating ();
        PreviousRun = true;
        }
    }
    else{
        if (PreviousRun == true ){
        System.Threading.Thread.Sleep(150);
        // Hide the imageViewPicker & Stop the Animation
        imageViewPicker.Hidden = true;
        imageViewPicker.StopAnimating ();
        // Get a random number
        int r = new Random(pickerChoices.RowsInComponent(0));
        // Lets select our random index and set the animation
        // to true so that it looks "cool" :
        pickerChoices.Select(n,0,true);
        PreviousRun = false;
        }
    }
};

在下载的 UrbanSpoon.Main.cs 文件中找到

代码中需要注意的几点包括：

- 使用阈值来衡量加速度的幅度。通过设置该值，可以忽略 iPhone 的小幅度移动。

- 有一个名为 PreviousRun 的布尔值。它用于确定加速度调用的最后状态。如果没有它，iPhone 的最轻微移动都会触发加速度事件，这会导致显示不同的值。

- 当前运行的线程会休眠几毫秒。通过让 UI 线程短暂休眠，在用户停止摇晃 iPhone 后，UIAccelerometer 看起来会旋转一小段时间。

![](img/8b5a616556444d23bb432b7d662a9d57_224_0.png)

图 9-2

图 9-2 显示了旋转的 UIPicker。

> UIPicker 旋转示例最初由 Martin Bowling 开始。随后对代码进行了修改，以提供加速度计支持。

### 确定设备方向

在编写桌面应用程序时，很少有屏幕以任何可感知方式旋转或移动的情况。移动设备并非如此，它具有多种方向。iPhone 的七个方向（六个加 Unknown）如下：

- Unknown：设备方向未知。

- Portrait：设备方向为竖屏模式。设备垂直握持，主页按钮在底部。

- PortraitUpsideDown：设备方向为竖屏模式。设备倒置握持，主页按钮在设备顶部。

- LandscapeLeft：设备处于横屏模式。设备垂直握持，主页按钮在设备右侧。

- LandscapeRight：设备处于横屏模式。设备垂直握持，主页按钮在设备左侧。

- FaceUp：设备屏幕朝上，并与地面平行。

- FaceDown：设备屏幕朝下，并与地面平行。

### 开始通知

获取设备方向信息的第一步是打开设备通知。您可以通过调用以下方法实现：

```
UIDevice.CurrentDevice.BeginGeneratingDeviceOrientationNotifications();
```

调用此方法后，方向通知信息将可供调用应用使用。除了打开此信息外，在不需要时关闭通知也很重要。您可以通过调用以下方法实现：

```
UIDevice.CurrentDevice.EndGeneratingDeviceOrientationNotifications();
```

> 设备方向通知在通知启动后不是立即可用，而是在很短的延迟后可用。
> BeginGeneratingDeviceOrientationNotifications() 与启动通知不同步。

### 确定静态设备方向

虽然这不是最常见的场景，但开发者有时需要获取设备方向。先学习静态情况，再学习动态情况，会更简单。获取设备方向有两个步骤。第一步是确定方向通知是否已打开。如果方向未打开，则返回 Unknown 值。请参见清单 9-3。

### 清单 9-3：确定设备方向

```
void HandleOrientationTouchUpInside (object sender, EventArgs e)
{
    if ( UIDevice.CurrentDevice.GeneratesDeviceOrientationNotifications == true )
    {
        OrientationLabel.Text = UIDevice.CurrentDevice.
            GeneratesDeviceOrientationNotifications.ToString() +
            ": " + UIDevice.CurrentDevice.Orientation.ToString();
    }
}
```

在下载的 DeviceSupportMain.cs 文件中找到

一旦确定设备方向通知已打开，就会获取当前设备方向。在此示例中，它会显示给用户。

### 确定基于事件的方向

更有趣的情况是设备方向变更通知已打开。一旦方向变更通知打开，应用程序就可以通过 UIDeviceOrientationDidChangeNotification 监控事件。请参见清单 9-4。

### 清单 9-4：处理方向变更通知

```
NSNotificationCenter.DefaultCenter.
    AddObserver ( "UIDeviceOrientationDidChangeNotification",
    delegate (
        OrientationLabel.Text =
        UIDevice.CurrentDevice.Orientation.ToString(); ));
```

在下载的 DeviceSupportMain.cs 文件中找到

在这个简短的代码示例中，每当发生设备方向变化时，都会在标签上显示一条消息，以便将变化传达给用户。图 9-3 显示了基于事件的方向的输出。

此过程的下一步是在应用程序中实际对这种变化采取一些操作。当 iPhone 的方向发生变化时，应用程序可能需要进行相应调整。这是通过重写 ShouldAutorotateToInterfaceOrientation 方法并返回 true 来实现的。此方法在显示当前数据的视图控制器上被重写。

```
public override bool ShouldAutorotateToInterfaceOrientation
    (UIInterfaceOrientation toInterfaceOrientation)
{
    return(true);
}
```

![](img/8b5a616556444d23bb432b7d662a9d57_226_0.png)

此代码需要放置在视图控制器中。此代码指示视图控制器是否支持指定的方向。默认情况下，此方法对 Portrait 方向返回 true。如果应用程序需要支持其他方向，则应重写该方法。

### 读取近距离传感器

用户将 iPhone 视为 iPod、网页浏览器、应用设备，有时也是一部电话。对于软件开发人员来说，电话功能可能是 iPhone 中最不被重视的功能。iPhone 具有一个近距离传感器，iPhone OS 在用户将 iPhone 举到用户的汽车以打电话时使用它来关闭屏幕和显示。

当应用程序运行时，可能会出现需要执行相同类型操作的情况。iPhone 的近距离传感器通过 UIDevice 类向开发人员公开。可以在近距离传感器上设置通知，如清单 9-5 所示。

### 清单 9-5：读取近距离传感器

```
UIDevice.CurrentDevice.ProximityMonitoringEnabled = true;
NSNotificationCenter.DefaultCenter.AddObserver(
    "UIDeviceProximityStateDidChangeNotification",
    delegate (
    ProximityLabel.Text = UIDevice.CurrentDevice.ProximityState.ToString();
    ));
```

在下载的 DeviceSupport/Main.cs 文件中找到

并非所有 iPhone 都具备近距离传感器。要对其进行测试，以下代码将启用近距离传感器。

```
UIDevice.CurrentDevice.ProximityMonitoringEnabled = true;
if ( UIDevice.CurrentDevice.ProximityMonitoringEnabled == true ) {
    // Place code here.
    // This code will test for the proximity sensor.
    // If the code detects the proximity sensor, the
    // code within the if statement is executed.
}
```

启用近距离传感器后，如果 ProximityState 的值仍为 false，则设备上不具备近距离传感器。图 9-4 显示了近距离传感器在远离用户面部后的裁剪输出。

![](img/8b5a616556444d23bb432b7d662a9d57_227_0.png)

> ProximityState 返回一个布尔值。如果值为 true，则设备靠近用户的面部。如果 ProximityState 的值为 false，则设备不靠近用户的面部。





### NETWORKING

虽然大部分与 iPhone 设备集成的工作是通过 UIDevice.CurrentDevice 类完成的，但网络操作是通过 NetworkReachability 类完成的。该类用于检查连接并返回一组标志。请参见清单 9-6。用于检查网络连接的标志并非互斥。

#### 清单 9-6：确定与网站的连接

```csharp
void HandleNetworkingTouchUpInside (object sender, EventArgs e)
{
    NetworkReachability nr = new NetworkReachability("www.apple.com");
    NetworkReachabilityFlags flags = new NetworkReachabilityFlags();
    nr.TryGetFlags(out flags);
    NetworkingLabel.Text = String.Empty;
    if ( (flags & NetworkReachabilityFlags.IsWWAN) == NetworkReachabilityFlags.IsWWAN )
    {
        NetworkingLabel.Text += "IsWWAN";
    }
    NetworkingLabel.Text += " Network Flag: " + flags.ToString();
}
```

位于下载包的 DeviceSupportMain.cs 文件中

网络可达性标志如下：

- ConnectionAutomatic：连接会自动发生。该标志的值是 ConnectionOnTraffic 的别名。
- ConnectionOnDemand：当发起连接时会发生连接。当建立套接字连接时，将发生连接。
- ConnectionOnTraffic：主机可达。一旦请求流量，即会建立连接。
- ConnectionRequired：主机可达；但是，必须建立连接。
- InterventionRequired：与主机的连接将需要用户干预。
- IsDirect：连接是直接的，不会经过网关。
- IsLocalAddress：连接是指向本地设备的。
- IsWWAN：连接是通过蜂窝连接建立的，例如 EDGE 或 3G。
- Reachable：主机可达。
- TransientConnection：主机通过临时连接可达，例如 PPP。

测试连接可能会有些令人困惑。为此，Miguel de Icaza 在网站 http://github.com/migueldeicaza/monotouch-samples/tree/master/reachability 上放置了一些代码以供参考。该代码允许轻松测试主机是否可通过 WiFi 或无线电话网络访问，这是大多数开发者所需要的。图 9-5 显示了通过 WiFi 连接检查主机 www.apple.com 时的输出。

### 考虑电池续航

电池是移动设备的重要组成部分。与笔记本电脑不同，笔记本电脑通常只会在短时间内（1–2 小时）断开电源，而移动设备可能会连续数天断开电源。因此，有几点需要牢记：

- 应用程序不应持续使用那些在不给用户带来任何好处的情况下会耗尽电池的功能。这些功能包括网络、监视加速度计、设备方向或任何其他使用额外电力的设备功能。一个很好的问题是：“用户或应用程序是否真的需要始终使用此功能，还是仅在某个特定时间点使用？”

- 应用程序了解在特定时间点电池的状态非常重要。

#### 确定静态电池状态

确定电池当前状态的一种方法是专门请求相关信息。这通过以下代码所示的两步过程完成。在此代码（清单 9-7）中，电池监控被打开，一旦监控被打开，即可确定电池的电量和状态。

电池电量是一个介于 0.0（完全放电）和 1.0（完全充电）之间的浮点数。

电池状态是 `BatteryState` 枚举中的四个值之一。这些值为：

- Unknown：电池状态未知。当 `UIDevice.CurrentDevice.BatteryMonitoringEnabled` 设置为 `false` 时，通常会出现此值。`BatteryMonitoringEnabled` 的默认状态为 `false`。

- Unplugged：这是用户正在积极使用 iPhone 且未连接充电器时的状态。

- Charging：这是 iPhone 连接充电器时的电池状态。

- Full：这是 iPhone 充电 100% 时的电池状态。

#### 清单 9-7：读取电池电量

```csharp
void HandleBatteryTouchUpInside (object sender, EventArgs e)
{
    try
    {
        UIDevice.CurrentDevice.BatteryMonitoringEnabled = true;
        BatteryLabel.Text = "Battery: " +
            UIDevice.CurrentDevice.BatteryLevel.ToString() + " * " +
            "Battery Status: " +
            UIDevice.CurrentDevice.BatteryState.ToString();
    }
    finally
    {
        UIDevice.CurrentDevice.BatteryMonitoringEnabled = false;
    }
}
```

位于下载包的 DeviceSupportMain.cs 文件中

#### 使用电池变更事件

与处理 iPhone 硬件的其他部分类似，一些事件基于 iPhone 电池的变化。当电池变化时，会触发一个事件。清单 9-8 显示了如何监听电池状态变更事件。

在此代码中，UIDevice.BatteryStateDidChangeEventNotification 被挂钩，以便在发生电池状态变化时，开发者可以收到变化通知。以下代码显示了跟踪电池状态变化的过程。

#### 清单 9-8：处理电池变更通知

```csharp
NSNotificationCenter.DefaultCenter.AddObserver
("UIDevice.BatteryStateDidChangeNotification",
delegate {
BatteryLabel.Text = UIDevice.CurrentDevice.BatteryLevel.ToString() +
", " + UIDevice.CurrentDevice.BatteryState.ToString(); });
```

位于下载包的 DeviceSupportMain.cs 文件中

图 9-6 和 图 9-7 分别显示了在 iPhone 插电和拔电时电池状态变更通知的输出。

![](img/8b5a616556444d23bb432b7d662a9d57_230_0.png)

图 9-6

图 9-7

### 访问系统信息

UIDevice 类提供了访问当前设备信息的途径，超出了设备本身的功能。UIDevice.CurrentDevice 类公开了一组属性，允许确定系统级信息。这些属性为：

- LocalizedModel：本地化型号属性是一个表示特定型号信息的本地化字符串。
- Model：型号属性返回包含特定型号信息的字符串。
- Name：名称属性返回包含设备名称的字符串。这是“通用 > 关于”设置中的值。
- SystemName：系统名称是当前在 iPhone 上运行的操作系统的名称。
- SystemVersion：系统版本是当前在 iPhone 上运行的操作系统的版本。
- UniqueIdentifier：唯一标识符是基于硬件值的唯一字符串。

#### 清单 9-9：读取系统信息

```csharp
string Output = String.Empty;
Output += "System Name: " + UIDevice.CurrentDevice.SystemName + Environment.NewLine;
Output += "System Version: " + UIDevice.CurrentDevice.SystemVersion + Environment.NewLine;
Output += "Unique ID: " + UIDevice.CurrentDevice.UniqueIdentifier + Environment.NewLine;
Output += "Localized Model: " + UIDevice.CurrentDevice.LocalizedModel + Environment.NewLine;
Output += "Name: " + UIDevice.CurrentDevice.Name + Environment.NewLine;
SystemInformationText.Text = Output;
```

位于下载包的 DeviceSupport/Main.cs 文件中

图 9-8 显示了此代码在模拟器中运行时的输出。

![](img/8b5a616556444d23bb432b7d662a9d57_231_0.png)

### 移动开发

为 iPhone 或任何其他移动设备开发时，有几点重要事项需要牢记：

- iPhone 是一款移动设备，资源有限。持续监控通知会耗尽电池。
- 通知与提供用户界面价值的设备资源使用之间存在权衡。不要开启不需要的功能。
- iPhone 模拟器允许开发者构建应用程序；但是，它不具备完整的功能集，例如电池和设备方向。

### 摘要

iPhone 设备具有许多有趣的硬件功能。这些功能通过 MonoTouch.UIKit.UIDevice.CurrentDevice 和 NetworkReachability 类公开。这些类允许开发者与加速度计、设备方向、电池、网络和系统信息进行交互。虽然用户不关心这些功能，但它们对开发者很重要。开发者可以利用这些功能为最终用户构建精彩的应用程序。





## 使用多媒体进行编程

#### 本章内容

- 集成图像和图像选择器
- 观看和录制视频
- 播放和录制音频
- 使用动画

多媒体涵盖现实世界中广泛的项目。在 iPhone 环境中，多媒体涵盖图像、音频、视频和动画。iPhone 创造了一种消费多媒体的创新方式，这一点在大众媒体中也未被忽视。iPhone API 提供了一种与设备多媒体功能交互的简便方法。我们将在本章中讨论每个多媒体项目。

#### 图像

本节介绍在应用程序中使用图像，无论您是想显示图像、选择图像，甚至创建自己的图像。

#### 显示图像

要在视图中使用和显示图像，可以使用 UIImageView 控件。UIImageView 是一个简单的控件，允许两个基本操作：查看图像的能力和带动画查看多个图像的能力。

要查看图像，可以使用 Interface Builder 将 UIImageView 拖入设计视图，也可以在代码中创建 UIImageView。在本示例中，您将在代码中创建 UIImageView。

首先，您要获取可能来自应用程序的图像。可以通过使用 UIImage 类上的静态方法 FromFile 来实现，传入文件路径。

> 确保已将图像包含在项目中，并将图像的生成操作设置为 Content；否则图像将不会显示。您可以通过右键单击图像，转到生成操作，然后选择 Content 来完成此操作。

接下来，将图像传递给 UIImageView 构造函数。创建新的图像视图后，为图像设置帧大小。可以使用图像的实际宽度和高度来确保其正确适配。然后，只需将图像视图作为主窗口的子视图添加，即可在屏幕上显示它。图 10-1 显示了屏幕上图像视图中的图像，清单 10-1 显示了代码。

#### 清单 10-1：在代码中添加简单的 UIImageView

```
public override bool FinishedLaunching (UIApplication app, NSDictionary options)
{
    var image = UIImage.FromFile("image.png");
    var imageView = new UIImageView(image);
    imageView.Frame = new RectangleF(0f, 20f, image.Size.Width,
        image.Size.Height);
    window.AddSubview(imageView);
    window.MakeKeyAndVisible ();
    return true;
}
```

除了能够使用图像视图显示一张图像外，还可以允许图像视图通过一系列图像进行动画。为此，您需要传入一个 UIImage 对象数组，并使用 StartAnimating 和 StopAnimating 方法来控制图像何时进行动画。您可以设置其他属性来确定动画的长度和动画重复的次数。当图像不进行动画时，它只显示默认图像。这个默认图像是您传递给构造函数的那个；如果您希望它出现在动画中，需要在 UIImage 数组中重用该图像对象。清单 10-2 显示了如何创建 UIImage 对象列表并开始为 UIImageView 启动动画。

![](img/8b5a616556444d23bb432b7d662a9d57_233_0.png)

#### 图 10-1

#### 清单 10-2：使用 UIImageView 进行动画

```
public override bool FinishedLaunching (UIApplication app, NSDictionary options)
{
    var image = UIImage.FromFile("image.png");
    var image2 = UIImage.FromFile("image2.png");
    var image3 = UIImage.FromFile("image3.png");

    var imageViewRectangle = new RectangleF(0f, 20f, image.Size.Width,
        image.Size.Height);
    var imageView = new UIImageView(image);
    imageView.Frame = imageViewRectangle;
    imageView.AnimationImages = new [] {image, image2, image3};
    imageView.AnimationDuration = 4;
    imageView.AnimationRepeatCount = 2;

    imageView.StartAnimating();

    window.AddSubview(imageView);
    window.MakeKeyAndVisible ();

    return true;
}
```

UIImageView 类还提供了一种使用 Highlighted 属性为设置的图像显示高亮图像的方法。通常，当用户触摸图像时，您会希望提供高亮图像。为此，您可以创建自己的 UIImageView 类，并重写 TouchesBegan 和 TouchesEnded 方法，分别将属性设置为 true 和 false。必须将 UserInteractionEnabled 属性设置为 true，以便它监听触摸。清单 10-3 显示了使用以 UIImageView 为基类的 MyImageView 创建新 MyImageView 的初始设置。

#### 清单 10-3：重写默认的 UIImageView 方法

```
public override bool FinishedLaunching (UIApplication app, NSDictionary options)
{
    var image = UIImage.FromFile("image.png");
    var imageHighlighted = UIImage.FromFile("image2.png");

    var imageView = new MyImageView(image, imageHighlighted);
    imageView.Frame = new RectangleF(0f, 20f, image.Size.Width, image.Size.Height);
    imageView.UserInteractionEnabled = true;

    window.AddSubview(imageView);
    window.MakeKeyAndVisible ();

    return true;
}

public class MyImageView : UIImageView
{
    public MyImageView(UIImage image, UIImage imageHighlighted) :
        base(image, imageHighlighted)
    {
    }

    public override void TouchesBegan (NSSet touches, UIEvent evt)
    {
        Console.WriteLine ("Touches began");
        this.Highlighted = true;
    }

    public override void TouchesEnded (NSSet touches, UIEvent evt)
    {
        Console.WriteLine ("Touches ended");
        this.Highlighted = false;
    }
}
```

#### 选择图像

在许多应用程序中，上传图像的功能经常被使用。您希望允许用户上传其相册中已有的现有照片。UIImagePickerController 用作模态视图；这意味着用户只有选择图像或取消图像选择控制器的选项。

创建 UIImagePickerController 时，您需要定义自己的委托方法，该方法将继承 UIImagePickerControllerDelegate 类。这样，您可以根据需要重写类上的方法，以重写方法的默认操作。UIImagePickerControllerDelegate 提供了两个可重写的有用方法和一个已弃用的方法。

您想要重写的两个方法是 Canceled 和 FinishedPickingMedia。Canceled 方法返回调用该方法的选择器。FinishedPickingMedia 方法返回调用该方法的选择器以及一个包含信息的字典。该字典包含关于所选图像的键值对信息，您将使用这些信息来处理所选图像。FinishedPickingImage 方法是已弃用的方法；FinishedPickingMedia 方法已接管选择图像和视频的功能。

清单 10-4 显示了如何使用 UIImagePickerController 和 UIImagePickerControllerDelegate 显示相册中的所有照片。

#### 清单 10-4：开始使用 UIImagePickerController

```
public partial class MainViewController : UIViewController
{
    public override void ViewDidLoad ()
    {
        base.ViewDidLoad ();
        UIButton button = UIButton.FromType (UIButtonType.RoundedRect);
        button.Frame = new RectangleF (0f, 30f, 320, 40f);
        button.SetTitle ("Select Image", UIControlState.Normal);
        button.TouchUpInside += delegate (object sender, EventArgs e) {
            UIImagePickerController picker = new UIImagePickerController ();
            picker.Delegate = new MyImagePickerDelegate (this);
            this.PresentModalViewController (picker, true);
        }
        this.View.AddSubview (button);
    }
}

public class MyImagePickerDelegate : UIImagePickerControllerDelegate
{
    MainViewController _mvc;
    public MyImagePickerDelegate (MainViewController mvc)
    {
        _mvc = mvc;
    }
    public override void Canceled (UIImagePickerController picker)
    {
        _mvc.DismissModalViewControllerAnimated (true);
        Console.WriteLine ("Cancelled picking an image");
    }
    public override void FinishedPickingMedia (UIImagePickerController picker, NSDictionary info)
    {
        _mvc.DismissModalViewControllerAnimated (true);
        foreach (var key in info.Keys)
            Console.WriteLine (key + " = " + info [key]);
    }
}
```

清单 10-4 使用按钮显示图像选择器；然而，这可以附加到任何类型的控件。您可能会注意到，自定义图像选择器委托将当前视图控制器传递给委托构造函数方法。这样，当图像选择器被取消或选择了图像时，您可以修改当前视图以反映此情况，例如从屏幕上移除图像选择器控制器并显示所选图像。要在触发事件后移除图像选择器，只需使用您传入的视图控制器上的 DismissModalViewControllerAnimated 方法。图 10-2 显示了默认的 UIImagePickerController 的外观。

![](img/8b5a616556444d23bb432b7d662a9d57_236_0.png)





### 图像选择与模拟器

模拟器默认不包含任何图像。这会导致你无法从图像选择器中选择图像。要添加图像，可以使用内置的 Safari 应用程序选择图像并将其保存到模拟器。保存的图像随后会在模拟器中显示。

### 处理所选图像

选定图像后，你希望从 info 字典中获取信息并处理所选图像的后续操作。该字典使用的键包括 UIImagePickerControllerMediaType、UIImagePickerControllerOriginalImage、UIImagePickerControllerEditedImage、UIImagePickerControllerCropRect 和 UIImagePickerControllerMediaURL。字典并不包含所有列出的键，因此在使用前需要检查它们是否存在。这些键是否存在取决于图像是否经过编辑以及图像是否实际为视频。

目前你只会使用 UIImagePickerControllerMediaType 和 UIImagePickerControllerOriginalImage 键，因为从相册选择图像时只会提供这些信息。在 info 字典上使用 UIImagePickerControllerOriginalImage 键会返回一个 NSObject。你需要将键创建为 Objective-C 风格的对象，因此必须使用 NSString 而不是普通的 String，因为你是直接与 Objective-C 绑定进行交互。由于你知道这是一个 UIImage 对象，可以将其转换为该类型。为了显示这是所选图像，清单 10-5 还将新选定的图像放入图像视图中。

```
LISTING 10-5: Handle a picked image

public override void FinishedPickingMedia (UIImagePickerController picker,
    NSDictionary info)
{
    var originalImage = new NSString("UIImagePickerControllerOriginalImage");
    UIImage image = (UIImage) info[originalImage];
    UIImageView imageView = new UIImageView(new RectangleF(0f, 0f,
        320f, 460f));

    imageView.Image = image;
    _mvc.View.AddSubview(imageView);

    _mvc.DismissModalViewControllerAnimated(true);
    Console.WriteLine ("Did finish picking media");
}
```

有时，你可能希望限制用户从图像选择器获取图像的来源。三种不同的源类型在 UIImagePickerControllerSourceType 枚举中定义为 SavedPhotosAlbum、PhotoLibrary 和 Camera。

- SavedPhotosAlbum 是从外部来源（例如 Safari 或其他应用程序）保存的图像列表，这些图像并非由相机拍摄。
- PhotoLibrary 包含使用相机拍摄的所有照片，以及可能同步到设备的所有照片。
- Camera 源会触发图像来源为直接从相机拍摄的照片。

> 通过应用程序使用相机拍摄的图像不会保存在其他照片库中，因此最好保存原始图像。

### 从相机创建图像

使用相机拍摄图像是按需从用户那里获取即时图像的绝佳方式。由于 iPod Touch 设备不包含相机，你需要检查用户是否可以在应用程序中使用相机功能。UIImagePickerController 提供了以编程方式执行此操作的功能，以便你可以处理这种情况。

> iPhone 模拟器不支持相机功能；因此，你需要在实际设备上进行任何相机测试。

要以编程方式检查此功能，请使用静态方法 IsSourceTypeAvailable 并传入要确定是否可用的源类型。在此示例中，你从 UIImagePickerControllerSourceType 枚举中传入源类型 Camera。一旦成功确定相机存在，只需将 UIImagePickerController 的源类型设置为 Camera。如果相机不存在，只需显示一条错误消息。清单 10-6 展示了验证相机存在并显示的一种方法。

### 清单 10-6: 从相机选取图像

```
var cameraType = UIImagePickerControllerSourceType.Camera;
if (UIImagePickerController.IsSourceTypeAvailable(cameraType))
{
    UIImagePickerController picker = new UIImagePickerController();
    picker.SourceType = cameraType;
    picker.Delegate = new MyImagePickerDelegate(this);
    this.PresentModalViewController(picker, true);
}
else
{
    using (var alert = new UIAlertView("Whoops", "No Camera found",
    null, "Ok!", null))
    {
     alert.Show();
    }
}
```

图 10-3 显示此代码在模拟器上运行，其中未找到相机。

图 10-4 显示相同代码在实际设备上运行，其中将显示带有相机的图像选择器。

### 编辑图像

图像选择器提供简单功能，允许用户在选取图像后对其进行裁剪和编辑。图像可以是预先存在的图像，也可以是从相机拍摄的图像。矩形形状会放置在图像选择器中选定图像的上方，并提供裁剪图像的裁切点。尽管用户可以裁剪其选定的图像，但原始图像也会保留，以便你按需进行操作。

要允许用户裁剪和编辑照片，需要将 AllowsEditing 属性设置为 true。还有一个 AllowsImageEditing 属性；但是，自添加编辑和裁剪视频的功能以来，该属性已被 AllowsEditing 属性取代。编辑和裁剪视频将在本章后面的“Video”部分进一步讨论。

与清单 10-5 类似，你使用 info 字典和键来获取新编辑图像的 info 字典中的图像引用以及编辑矩形形状的大小。添加到字典中的两个额外键是 UIImagePickerControllerEditedImage 和 UIImagePickerControllerCropRect。尽管提供了编辑后的图像，但原始图像对象也可用。这允许你在需要时手动更新或存储原始图像。API 提供的实际编辑功能相当有限，但提供了用于裁剪和编辑的简单功能。图 10-5 显示允许编辑时的矩形。

![](img/8b5a616556444d23bb432b7d662a9d57_239_0.png)

![](img/8b5a616556444d23bb432b7d662a9d57_239_1.png)

![](img/8b5a616556444d23bb432b7d662a9d57_239_2.png)

### 自定义相机

在设备上使用相机时，自定义相机的外观和工作方式有几种不同的选项。本节解释了使用相机时可以进行哪些自定义。

你可以自定义的相机事项之一是默认在屏幕上显示的相机“控件”。这些控件与 iPhone 相机应用程序中使用的默认控件相同。大多数情况下，默认控件就足够了，但你也可以覆盖它们并构建自己的界面。属性 ShowsCameraControls 可以选择设置为 false，以便控件不可见。

一旦控件不在屏幕上，请注意你无法拍照。要拍照，需要在相机视图上叠加一个或两个控件以引发事件，从而可以以编程方式拍照。CameraOverlayView 允许你提供一个视图以叠加在相机视图之上。在此示例中，你使用清单 10-7 中显示的自定义视图。

```
LISTING 10-7: Overlaying a view in while using the camera

var cameraType = UIImagePickerControllerSourceType.Camera;
picker = new UIImagePickerController();
picker.SourceType = cameraType;
picker.ShowsCameraControls = false;
picker.CameraOverlayView = new MyOverlayView(this);
picker.Delegate = new MyImagePickerDelegate(this);
this.PresentModalViewController(picker, true);

public class MyOverlayView : UIView
{
    public MyOverlayView (MainViewController mvc)
    {
        this.Frame = new RectangleF(0f, 0f, 320f, 480f);
        UIButton button = UIButton.FromType(UIButtonType.RoundedRect);
        button.SetTitle("Take a photo", UIControlState.Normal);
        button.Frame = new RectangleF(0f, 420f, 320f, 40f);
        button.TouchUpInside += delegate(object sender, EventArgs e) {
            mvc.picker.TakePicture();
            Console.WriteLine ("Took a picture!");
        };
        this.AddSubview(button);
    }
}
```

清单 10-7 使用从 UIView 基类继承的简单自定义视图。要将自定义视图设置为相机叠加层，请创建叠加视图的新实例并将其传递给 CameraOverlayView 属性。在构造函数中，传入你正在其中使用选择器控件的视图。这样你就可以调用当前控制器并使用 TakePicture 方法以编程方式拍照。这在清单 10-7 的粗体行中显示。图 10-6 显示叠加按钮图像。





UIImagePickerController 还提供了 CameraViewTransform 属性。这允许你使用 CGAffineTransform 方法（如 MakeScale 和 MakeRotate）传入一个变换。你可能已经注意到，移除相机控件会在屏幕底部留下一个黑色条。这是因为相机与屏幕的宽高比不同。你可以使用 CameraViewTransform 属性将相机视图缩放，使相机填满整个屏幕，使用如下代码片段。不过，这可能会轻微拉伸图像。MakeScale 方法的第一个参数是缩放 x 坐标的比例，第二个参数是缩放 y 坐标的比例。要让相机填满屏幕，你只需将 y 坐标按 1.13 的比例缩放。

```
picker.CameraViewTransform = CGAffineTransform.MakeScale(1f, 1.13f);
```

使用此变换的结果如图 10-7 所示。

![](img/8b5a616556444d23bb432b7d662a9d57_241_0.png)

![](img/8b5a616556444d23bb432b7d662a9d57_241_1.png)

图 10-6

图 10-7

### 将图像保存到照片库

要将图像保存到你的图片库中，首先需要实例化一个新的 UIImage 对象。在 UIImage 类中有一个名为 SaveToPhotoAlbum 的方法。照片库有一个特殊文件夹，专门用于保存从外部来源（例如 Safari 或通过应用程序）保存的图像，而不是从内置相机拍摄的图像。

SaveToPhotosAlbum 方法接受一个委托，以便在保存图像时返回保存的图像或一个 NSError 对象（如果发生错误）。你可以检查 NSError 是否为 null；如果是这种情况，则表示图像已成功保存。清单 10-8 展示了如何将项目中的静态文件保存到照片库。

> 确保图像已包含在项目中，并且其生成操作设置为 Content。

图 10-8 显示了没有任何照片的图像选择器。使用清单 10-8 中的代码保存一张照片后，你可以看到图 10-9 显示了带有新添加照片的同一图像选择器。

![](img/8b5a616556444d23bb432b7d662a9d57_242_0.png)

清单 10-8：将图像保存到照片库

```
UIImage *imageFile = UIImage.FromFile("image.png");
imageFile.SaveToPhotosAlbum(delegate (UIImage image, NSError error) {
    Console.WriteLine("Saved to photo album");
});
```

### 视频

视频功能因设备而异。所有设备都允许视频播放，但只有 iPhone 3GS 设备允许录制视频。API 允许你检测每个设备支持或不支持的功能，从而为所有使用视频功能的用户创造出色的体验。本节讨论如何将视频集成到你的应用程序中，以及如何使用某些设备录制视频。

#### 播放视频

iPhone SDK 提供了一个简单的控制器来在你的应用程序中播放视频。MPMoviePlayerController 类隐藏在 MonoTouch.MediaPlayer 命名空间中，提供播放电影、准备播放电影和停止电影的功能。清单 10-9 展示了如何开始播放视频。第一行显示了实例化一个新的电影播放器对象，并在构造函数中传递视频内容文件路径，第二行简单地调用 Play 方法，该方法显示电影播放器并开始播放视频。

清单 10-9：从文件播放视频

```csharp
var player = new MPMoviePlayerController(NSURL.FromFilename("video.mp4"));
player.Play();
```

如果你更愿意使用外部视频并逐步下载视频，而不是直接从设备播放，则使用 NSUrl 方法 FromString 而不是 FromFilename，并传入视频的 URL 位置。当然，你需要将 URL 字符串替换为你自己的外部视频。

```csharp
var videoUrl = NSUrl.FromString("http://example.com/video.mp4");
var player = new MPMoviePlayerController(videoUrl);
player.Play();
```

你可能已经注意到，在视频开始播放前有一段短暂的缓冲期。这被称为预加载。你可以在视频播放器上设置通知，当视频预加载完成时会发送一条消息，这样你可以先显示加载屏幕，然后在预加载完成时显示视频。你也可以使用通知，在视频播放完毕以及用户更改视频缩放时接收消息。

你使用 NSNotificationCenter 类的 DefaultCenter 属性来添加观察者，以便在发生通知时触发你的消息。你可以将观察者视为一种在特定操作上添加事件的方式，使用字符串来创建这些事件，而不是使用你在 C# 中可能习惯的强类型事件。在本示例中，你只需使用通知 MPMoviePlayerContentPreloadDidFinishNotification 和 MPMoviePlayerPlaybackDidFinishNotification。另一个通知名为 MPMoviePlayerScalingModeDidChangeNotification。你可以添加两个 NSObject 类型的类变量，它们可以是你的预加载和播放完成观察者。使用 AddObserver 方法，为每个观察者传入一个操作方法，当通知被调用时该方法会运行。你可以使用 lambda 表达式将此代码内联。当预加载通知触发时，你只需开始播放视频，因此在 MPMoviePlayerController 上调用 Play；当播放通知触发时，你希望移除观察者并清理电影播放器实例。你可以使用活动指示器，确保用户在应用程序启动时知道你正在预加载视频。清单 10-10 显示了实现此功能的示例代码。同样，你需要确保将第八行的 URL 更改为指向你选择的外部视频。

清单 10-10：使用电影播放器观察者

```csharp
MPMoviePlayerController moviePlayer;
NSObject didFinishPreload, didFinishPlayback;

public override void ViewDidLoad()
{
    base.ViewDidLoad ();

    var videoUrl = NSUrl.FromString("http://example.com/video.mp4");
    moviePlayer = new MPMoviePlayerController(videoUrl);

    activityIndicator.StartAnimating();

    var centre = NSNotificationCenter.DefaultCenter;
    var preloadFinished = "MPMoviePlayerContentPreloadDidFinishNotification";
    didFinishPreload = centre.AddObserver (preloadFinished,
        (notify) => {
            Console.WriteLine ("Start playing movie");
            activityIndicator.StopAnimating();
            moviePlayer.Play();
        });

    var playbackFinished = "MPMoviePlayerPlaybackDidFinishNotification";
    didFinishPlayback = centre.AddObserver (playbackFinished,
        (notify) => {
            Console.WriteLine ("Movie finished, Clean up");

            centre.RemoveObserver(didFinishPreload);
            centre.RemoveObserver(didFinishPlayback);

            activityIndicator.Hidden = true;

            moviePlayer.Dispose();
            moviePlayer = null;
        });
}
```

### 自定义视频播放器

电影播放器提供的功能相当有限，只允许调整两个属性以满足你的需求。这些属性是 ScalingMode 和 MovieControlMode。

缩放模式设置正在播放的视频的宽高比。可用选项有 Fill、AspectFill、AspectFit 和 None。

- Fill，顾名思义，用你的视频填满屏幕，使视频的两个边缘都适应屏幕，但宽高比可能不会保持不变。
- AspectFill 在填满屏幕的同时不会拉伸你的视频，但它会裁剪视频，使视频完全适应屏幕且没有空隙。
- AspectFit 保持视频的相同宽高比，并尽可能地将其适应屏幕的一个边缘，但如果视频不能完全适应，可能会暴露背景视图。
- None 根本不尝试适应视频，而是以其原生大小播放。

使用 MPMovieScalingMode 枚举，你可以将 ScalingMode 设置为列表中的任何选项。有关每种缩放模式的示例，请参见图 10-10 至 10-13。播放器的背景设置为蓝色（在你查看的图表的印刷版本中显示为较浅的灰色），以便你可以看到视频大小和播放器大小之间的区别。请注意，在此示例中，Aspect Fit 和 Fill 视频是相同的。这是因为视频的比例允许视频的边缘适应屏幕，而无需更改宽高比。

![](img/8b5a616556444d23bb432b7d662a9d57_245_0.png)

![](img/8b5a616556444d23bb432b7d662a9d57_245_1.png)

![](img/8b5a616556444d23bb432b7d662a9d57_245_2.png)

![](img/8b5a616556444d23bb432b7d662a9d57_245_3.png)

你可以修改的视频播放器的另一个属性是 MovieControlMode 属性。使用 MPMovieControlMode 枚举，你可以将控制模式设置为 Default、Hidden 或 VolumeOnly。图 10-14 和 10-15 显示了 Default 和 VolumeOnly 控制模式。Hidden 隐藏屏幕上的所有默认操作；如果你想在视频上方提供自己的用户界面，这很有用。

电影播放器以关键窗口的形式呈现在屏幕上。要在电影播放器的关键窗口上方添加自定义界面，你可以从应用程序的窗口列表中获取其引用。（关键窗口本质上是窗口框架内可用的最顶层可见视图。）然后，你可以简单地将子视图添加到电影播放器关键窗口。由于电影播放器以横向模式呈现，你需要转换你的叠加视图以匹配。清单 10-11 展示了如何在代码中实现本段中提到的所有内容。





![](img/8b5a616556444d23bb432b7d662a9d57_246_0.png)

![](img/8b5a616556444d23bb432b7d662a9d57_246_1.png)

### LISTING 10-11: 在视频播放器上叠加视图

```
public MPMoviePlayerController mplayer;

public override void ViewDidLoad ()
{
    base.ViewDidLoad ();

    var button = UIButton.FromType(UIButtonType.RoundedRect);
    button.Frame = new RectangleF(0f, 20f, 320f, 40f);
    button.SetTitle("Play Video", UIControlState.Normal);
    button.TouchUpInside += delegate(object sender, EventArgs e)
    {
        PlayMovie ();
    };

    var windows = UIApplication.SharedApplication.Windows;
    if (windows.Count () > 1)
    {
        var moviePlayerWindow = UIApplication.SharedApplication.KeyWindow;
        var customView = new MyOverlayView(this);
        moviePlayerWindow.AddSubview(customView);
    }

    this.View.AddSubview(button);
}

void playMovie ()
{
    var url = NSUrl.FromFilename("video.mp4");
    mplayer = new MPMoviePlayerController(url);
    mplayer.Play ();
}

...

public class MyOverlayView : UIView
{
    public MyOverlayView (MainViewController mvc)
    {
        this.Frame = new RectangleF(0f, 0f, 320f, 480f);
        this.Transform = CGAffineTransform.MakeRotation((float)(Math.PI / 2));

        UIButton button = UIButton.FromType(UIButtonType.RoundedRect);
        button.SetTitle("Pause", UIControlState.Normal);
        button.Frame = new RectangleF(65f, 360f, 190f, 32f);
        button.TouchUpInside += delegate(object sender, EventArgs e) {
            Console.WriteLine("Paused the video");
            mplayer.Pause();
        };

        this.AddSubview(button);
    }
}
```

图 10-16 显示了在清单 10-11 中创建的叠加视图。

![](img/8b5a616556444d23bb432b7d662a9d57_247_0.png)

### 选择视频

要允许用户从设备上存储的视频列表中选择，你可以使用前面章节中已熟悉的 UIImagePickerController。由于 iPhone 的视频功能与相机功能非常相似，因此视频功能是 UIImagePickerController 类的一部分，这并不令人惊讶。

在清单 10-6 中，你使用了 IsSourceTypeAvailable 方法来确定设备是否有相机。由于视频功能仅限于 iPhone 3GS 型号，仅仅知道是否有相机是不够的。这时，UIImagePickerController 类上的静态方法 AvailableMediaTypes 就派上用场了。

AvailableMediaTypes 方法接受一个源类型，并返回设备可用的媒体类型数组。图像的媒体类型是 public.image，视频的类型是 public.movie。如果该方法返回 public.movie 类型，你可以将 UIImagePickerController 实例的 MediaTypes 属性设置为仅包含 public.movie 媒体类型。清单 10-12 展示了以这种方式设置选择器。

### LISTING 10-12: 使用图像选择器选择视频

```
if (HasVideoSupport())
{
    UIImagePickerController picker = new UIImagePickerController();
    picker.SourceType = UIImagePickerControllerSourceType.PhotoLibrary;
    picker.MediaTypes = new [] {"public.movie"};
    picker.Delegate = new MyImagePickerDelegate(this);
    this.PresentModalViewController(picker, true);
}
else
{
    using (var alert = new UIAlertView("Whoops", "No video support found",
        null, "Ok", null))
    alert.Show();
}
...
```

```
bool HasVideoSupport()
{
    var cameraType = UIImagePickerControllerSourceType.Camera;
    var cameraSupport =
        UIImagePickerController.IsSourceTypeAvailable(cameraType);
    return (!cameraSupport) ? false :
        UIImagePickerController.AvailableMediaTypes(cameraType)
        .Contains("public.movie");
}
```

显示选择器时，请注意你只能看到视频，因为它们是你可以选择的唯一媒体类型。图 10-17 展示了如何显示仅限视频的选择器。

选择视频时，它使用与图像选择器相同的回调：FinishedPickingMedia。NSDictionary 被填充了两个键：UIImagePickerControllerMediaURL 和 UIImagePickerControllerMediaType。媒体 URL 包含一个指向所选视频临时位置的 NSUrl 对象。这就是你可以处理视频的地方——要么将其移动到 Documents 目录，要么以其他方式使用它。临时视频存储在应用程序的 tmp 目录中，并由操作系统在其认为合适的时间清理。

![](img/8b5a616556444d23bb432b7d662a9d57_248_0.png)

图 10-17

### 录制视频

使用 iPhone 录制视频与使用 iPhone 拍照非常相似。从前面的示例中，你只需将源类型设置为相机，而不是默认的照片库，即可开始录制视频而不是拍照。当然，前提是你已使用 AvailableMediaTypes 方法检查过设备可以录制视频。请注意，相机控件会发生变化，以反映你正在录制视频而不是拍照。你可以选择通过将 ShowsCameraControls 设置为 false 来隐藏相机控件；然而，在撰写本文时，没有不使用默认相机控件以编程方式录制视频的方法。清单 10-13 是设置 UIImagePickerController 以录制视频的示例。图 10-18 显示了视频录制屏幕。

![](img/8b5a616556444d23bb432b7d662a9d57_249_0.png)

### LISTING 10-13: 录制视频

```
public override void ViewDidLoad ()
{
    base.ViewDidLoad ();

    UIButton button = UIButton.FromType (UIButtonType.RoundedRect);
    button.Frame = new RectangleF (0f, 30f, 320f, 40f);
    button.SetTitle ("Record Video", UIControlState.Normal);
    button.TouchUpInside += delegate (object sender, EventArgs e) {
    var cameraType = UIImagePickerControllerSourceType.Camera;
    if (HasVideoSupport ()) {
    UIImagePickerController picker = new UIImagePickerController ();
    picker.SourceType = cameraType;
    picker.MediaTypes = new [] { "public.movie" };
    picker.Delegate = new MyImagePickerDelegate (this);
    this.PresentModalViewController (picker, true);
    }
    else {
    using (var alert = new UIAlertView ("Whoops",
    "No video support found", null, "Ok!", null))
    {
    alert.Show ();
    }
    }
    });
    this.View.AddSubview (button);
}
```

```
bool HasVideoSupport ()
{
    var cameraType = UIImagePickerControllerSourceType.Camera;
    var cameraSupport =
    UIImagePickerController.IsSourceTypeAvailable (cameraType);
    return (!cameraSupport) ? false :
    UIImagePickerController.AvailableMediaTypes (cameraType)
    .Contains ("public.movie");
}
```

录制视频时，你还可以设置视频录制质量。质量越低，生成的视频文件大小越小。你可以使用 UIImagePickerControllerQualityType 枚举在图像选择器上设置 VideoQuality 属性，如下所示：

```
picker.VideoQuality = UIImagePickerControllerQualityType.Low;
```

![](img/8b5a616556444d23bb432b7d662a9d57_250_0.png)

图 10-18

### 编辑视频

与通过 UIImagePickerController 允许编辑图像的方式相同，你也可以在录制或选择视频时将 AllowEditing 属性设置为 true。这为你提供了一个界面，以便在从图像选择器中选择视频后裁剪视频。与编辑图像不同，编辑完成后，你只能在视频被选择或录制后可用的 NSDictionary 中获得带有 UIImagePickerControllerMediaURL 键的临时裁剪或编辑后的视频——而不是原始视频。临时创建的视频最终会由设备自动清理，因此你希望将视频保存到其他位置。UIImagePickerControllerMediaURL 对象的类型是 NSUrl，你需要将该对象转换为 NSUrl 以提取定位文件所需的 Path 属性。图 10-19 显示了图像选择器视频编辑器的外观。

![](img/8b5a616556444d23bb432b7d662a9d57_250_1.png)

图 10-19

但是，视频选择器不是编辑视频最推荐的方式。对于编辑，你最好使用专门的类 UIVideoEditorController。视频编辑控制器为你提供了一个与图像选择器中使用的类似的编辑窗口。但是，请注意用户有两个选项可供选择：取消和保存。你在 UIViewVideoEditorController 类上会遇到三个不同的事件：

- UserCancelled：处理用户单击取消时的情况。
- Saved：处理用户单击保存时的情况。
- Failed：在发生意外错误时触发，例如视频格式不正确无法编辑。

Saved 事件返回编辑后的视频文件路径，Failed 事件返回一个 NSError 对象，而 UserCancelled 事件不返回任何额外信息。如果你需要获取原始文件路径，可以始终将 sender 转换为 UIViewVideoEditorController 对象并使用 VideoPath 属性。





视频编辑器仅可在竖屏模式下使用。

使用视频编辑器，您可以通过分别设置 VideoQuality 和 VideoMaximumDuration 来将编辑后的视频设置为较低质量，并强制编辑后的视频达到设定的最大时长。

创建视频编辑屏幕非常简单。您需实例化一个新的 UIVideoEditorController，将 VideoPath 属性设置为要编辑的视频路径，然后以模态视图的形式呈现视频编辑器。由于您无法确定运行该应用程序的 iPhone 是否支持视频编辑，因此需要使用视频编辑器的静态方法 CanEditVideoAtPath。传入视频路径后，如果视频可编辑，则返回 true。清单 10-14 展示了创建专用视频编辑屏幕的示例，图 10-20 展示了 UIVideoEditorController 屏幕的外观。

![](img/8b5a616556444d23bb432b7d662a9d57_251_0.png)

```
LISTING 10-14: Using a dedicated video editor screen

if (UIVideoEditorController.CanEditVideoAtPath(ChosenVideoPath))
{
    var videoEditor = new UIVideoEditorController();
    videoEditor.VideoPath = ChosenVideoPath;
    videoEditor.Saved += delegate(object sender, UIPathEventArgs e) {
        this.DismissModalViewControllerAnimated(true);
    }; // Handle edited video with e.Path
    videoEditor.Failed += delegate(object sender, NSErrorEventArgs e) {
        this.DismissModalViewControllerAnimated(true);
        // Handle error here with e.Error
    };
    videoEditor.UserCancelled += delegate(object sender, EventArgs e) {
        this.DismissModalViewControllerAnimated(true);
        // Handle cancel
    };
    this.PresentModalViewController(videoEditor, true);
}
```

### 将视频保存到已保存照片相册

将图像保存到已保存照片相册时，您会使用 UIImage 类上的静态方法来保存文件。由于对视频文件的所有引用都使用路径而非内存中的对象，`UIVideo` 静态类提供了将视频保存到照片相册所需的方法。如您所知，视频功能仅限于特定设备，因此在将视频保存到照片相册之前，您需要检查设备是否确实可以将视频保存到其照片相册中。静态方法 `IsCompatibleWithSavedPhotosAlbum` 提供了此功能，如果传入可保存到照片相册的视频路径，则返回 `true`。

要将视频保存到照片相册，在确认设备确实可以保存视频后，请使用 `UIVideo` 类上的 `SaveToPhotosAlbum` 静态方法。传入要保存的视频路径以及视频保存完成时触发的回调。清单 10-15 展示了实现此功能的代码。

#### 清单 10-15：将视频保存到照片相册

```
var videoPath = videoSavePath;
if (UIVideo.IsCompatibleWithSavedPhotosAlbum(videoPath))
{
    UIVideo.SaveToPhotosAlbum(videoPath, delegate (string path,
        NSError errors)
    {
        using (var alert = new UIAlertView("Success", "video saved!",
            null, "Ok*", null))
        {
            alert.Show();
        }
    });
}
```

### 音频

iPhone 提供了多种在设备上播放音频的方式，无论是短音频片段还是完整的播客节目。本节将讨论通过 iPhone 播放音频的不同方式、如何处理音频监听，以及如何录制音频。

#### 播放音频

在应用程序中使用音频，您可以播放简短的系统声音（提供快速且有限的音频体验），也可以利用 `AVAudioPlayer` 类播放更长的声音。接下来的几个小节将介绍这两种方式的音频使用方法。

#### 短音频

使用 `AudioToolbox` 中的 `SystemSound` 功能是播放短音频片段的最佳方式。`SystemSound` 方法仅可用于播放时长短于 30 秒的音频。这是因为 `SystemSound` 类使用低级 C 接口来播放简短的系统声音。本章后面将讨论播放更长时长音频的方法。

要使用 SystemSound，您需要实例化一个新的 SystemSound 对象，向构造函数传入包含要播放音频文件路径的 NSUrl。SystemSound 对象随后会暴露两个方法来播放声音。

- 您可以使用 PlayAlertSound 方法播放提醒声音。提醒声音的行为取决于设备上的用户设置（例如播放声音时震动）以及设备类型（例如 iPod Touch 与 iPhone 的区别）。

- 暴露给您的另一个方法是 PlaySystemSound，这很可能是您用于播放短音频片段时最常用的方法。

清单 10-16 展示了如何创建 SystemSound 对象并播放音频文件。PlaySystemSound 和 PlayAlertSound 方法是异步的，因此不会阻塞线程，也不会阻塞 UI 线程。

> 请记住，音频文件需要包含在您的项目中，并且生成操作需设置为 Content 才能正常工作。不支持 MP3 等压缩音频文件，因此您需要使用 AVAudioPlayer 类（本章后面将讨论）来播放压缩音频文件，或使用未压缩的文件类型，例如 CAF（Core Audio Format）。

#### 清单 10-16：播放未压缩音频

```
using MonoTouch.AudioToolbox;

...

var audioFile = NSUrl.FromFilename("audio.caf");
SystemSound sound = SystemSound.FromFile(audioFile);
sound.PlaySystemSound();
```

#### 震动

您可能会认为这里位置不对；震动既不是声音也不是音频。不过，要使设备震动，您需要在名为 Vibrate 的特殊字段上使用 PlaySystemSound 方法。您可以直接在此字段上调用播放方法来使设备震动。请注意，震动仅在真机上有效，在模拟器中不会有任何反应。

```
SystemSound.Vibrate.PlaySystemSound();
```

#### 长音频

很可能您希望在应用程序中播放压缩音频，或播放时长超过 30 秒的音频。AVAudioPlayer 类提供了播放不同类型文件和更长音频文件的功能。

AVAudioPlayer 上可用的方法如表 10-1 所示。

#### 表 10-4：AVAudioPlayer 方法

| 方法 | 说明 |
| :--- | :--- |
| AveragePower(uint channel) | 传入通道的平均功率（以分贝为单位）。调用此方法前必须先运行 UpdateMeters()。 |
| Pause() | 暂停音频播放。 |
| PeakPower(uint channel) | 传入通道的峰值功率（以分贝为单位）。调用此方法前必须先运行 UpdateMeters()。 |
| Play() | 开始音频播放。如果之前已暂停，则从暂停位置继续播放。 |
| PrepareToPlay() | 准备播放音频。如果未显式调用此方法，Play() 方法会调用它。 |
| Stop() | 停止音频播放，并需要再次调用 PrepareToPlay()。 |
| UpdateMeters() | 更新 AveragePower 和 PeakPower 的值。需要将 MeteringEnabled 设置为 true。 |

要播放一段简单的音轨，您可以从静态方法 FromUrl 实例化一个新的 AVAudioPlayer。使用此方法时，传入要播放的音频文件位置，方式与使用 SystemSound 类类似。您也可以选择使用 FromData 方法传入音频数据的 NSData 对象。实例化类后，只需调用 Play 方法，该方法会先调用 PrepareToPlay 方法来开始播放音频。使用 FinishedPlaying 委托在音频文件播放完成后清理音频播放器。清单 10-17 展示了播放长音频文件的方法。

#### 清单 10-17：播放更长音频

```
var audioFile = NSUrl.FromFilename("audio.caf");
var audioPlayer = AVAudioPlayer.FromUrl(audioFile);
audioPlayer.Play();
audioPlayer.FinishedPlaying += delegate(object sender, AVStatusEventArgs e)
{
    audioPlayer.Dispose();
};
```

#### 录制音频

要在应用程序中启用录制功能，您需要使用 AVAudioRecorder 类。要创建新的音频录制器，请使用静态方法 ToUrl，它需要路径



用于保存录制音频的位置，一个包含录制设置的 NSDictionary，以及一个 NSError 对象。

首先，你构建两个 NSObject 数组。第一个对象数组包含表示设置值的 NSNumber 对象，第二个表示设置键。使用 NSDictionary 的静态方法 FromObjectsAndKeys，传入这两个数组，从而填充 settings NSDictionary。

设置字典后，你需要为要录制的音频文件设置位置。因为 iPhone 备份时会保存 Documents 文件夹，所以在此示例中将其保存在那里。你可以使用 Environment.GetFolderPath 方法获取 Documents 文件夹，然后使用 Path.Combine 方法将 Documents 文件夹与要保存的音频文件名称连接起来。

设置好 AVAudioRecorder 后，可以调用 Record 开始录制，再调用 Stop 停止录制；或者使用 RecordFor 方法并传入要录制的秒数。你可以使用 FinishedRecording 事件来得知录制何时结束，以便清理创建的 AVAudioRecorder。你还可以检查刚录制的音频文件是否存在，并创建一个按钮来播放录制的文件。清单 10-18 展示了如何录制 5 秒音频。

#### 清单 10-18：在代码中录制音频

```
var values = new NSObject[]
{
    NSNumber.FromFloat(44100.0f),
    NSNumber.FromInt32((int)AudioFileType.WAVE),
    NSNumber.FromInt32(12),
    NSNumber.FromInt32((int)AVAudioQuality.Max)
};

var keys = new NSObject[]
{
    AVAudioSettings.AVSampleRateKey,
    AVAudioSettings.AVFormatKey,
    AVAudioSettings.AVNumberOfChannelsKey,
    AVAudioSettings.AVEncoderAudioQualityKey
};

var settings = NSDictionary.FromObjectsAndKeys(values, keys);

var documentsFolder =
    Environment.GetFolderPath(Environment.SpecialFolder.Personal);
var audioUrl =
    NSUrl.FromFilename(Path.Combine(documentsFolder, "audio.wav"));

var error = new NSError();
var recorder = AVAudioRecorder.ToUrl(audioUrl, settings, out error);
recorder.FinishedRecording += delegate
{
using (var alert = new UIAlertView("Success", "Finished recording!",
 null,"Ok", null))
{
 alert.Show();
}

if(File.Exists(audioUrl.Path))
{
 var button = UIButton.FromType(UIButtonType.RoundedRect);
 button.Frame = new RectangleF(0f, 30f, 320f, 32f);
 button.SetTitle("Play recorded audio", UIControlState.Normal);
 button.TouchUpInside += delegate(object s, EventArgs e) {
 var audioPlayer = AVAudioPlayer.FromUrl(audioUrl);
 audioPlayer.Play();
 audioPlayer.FinishedPlaying += delegate(object sender,
 AVStatusEventArgs e)
 {
 audioPlayer.Dispose();
 });
 this.View.AddSubview(button);
 }
 recorder.Dispose();
};
recorder.RecordFor(5f);
```

### 动画

iPhone 上的动画是一个庞大的主题，足以单独成书。本章介绍了动画的几个关键点，帮助你入门。以下示例展示了如何为单个控件制作动画，以及如何使用视图制作动画。

#### 创建基本动画

作为一个简单的动画示例，你将创建一个新的文本标签，并将其从屏幕顶部动画移动到底部。

要执行此类基本动画，你需要熟悉一些重要概念：

- 键路径：映射到控件上某个图层属性的路径。你可以将其视为使用字符串路径而非强类型属性来访问属性。
- CALayer：图层包含对象上的通用属性，如位置、框架和不透明度。这允许你通过图层属性更改视图上的属性（例如设置不透明度）。
- CABasicAnimation：用于为对象上的属性制作动画的类，例如文本标签的不透明度或其 Y 位置。

开始之前，你需要从特定键路径创建一个 `CABasicAnimation` 对象。键路径是一个表示 `CALayer` 属性的字符串（创建动画时，你实际上是在为对象的 `Layer` 属性制作动画）。键路径的示例包括 `position.y`、`transform.translation.x` 和 `opacity`。以下是可从 `CALayer` 制作动画的可能属性列表。

- anchorPoint
- backgroundColor
- borderColor
- borderWidth
- bounds
- contents
- contentsRect
- cornerRadius
- doubleSided
- hidden
- masksToBounds
- opacity
- position
- sublayers
- sublayerTransform
- transform
- zPosition

为图层制作动画时，你使用键路径，并使用 `From`、`To` 和 `By` 属性来设置动画。

因为你想将标签从屏幕顶部动画移动到底部，所以首先应创建标签并将其放置在视图上。要将标签从视图顶部动画移动到底部，你需要将标签在 Y 轴上平移到 420（这接近 iPhone 的底部）。创建 `CABasicAnimation` 对象时，使用静态方法 `FromKeyPath` 并传入 `transform.translation.y` 作为要使用的键路径。将 `To` 属性设置为 420 允许你在 Y 轴上转换标签 420 像素（在设备上将标签向下移动 420 像素）。因为 `From` 属性期望一个 `NSNumber`，你可以使用 `float` 配合 `NSNumber.FromFloat` 方法来实现这一点。

所有动画都持续一个明确的时间，因此你需要设置 `Duration` 属性。在此示例中，将为 3 秒。你可能不希望标签留在屏幕底部，因此可以将 `AutoReverses` 属性设置为 `true`，以便动画结束后返回顶部。

动画创建完成后，你可以将其应用到先前创建的标签上。每个 `UIView` 对象都有一个 `Layer` 属性，允许你为任何想要的 `UIView` 对象制作动画。在此示例中，你将使用 `Layer` 属性上的 `AddAnimation` 方法，传入新创建的动画和动画的唯一键。将动画添加到图层后，动画会立即开始。

你可能希望在动画开始或结束时触发事件。可以通过创建自己的 `CAAnimationDelegate` 类，并将其用作所创建动画的代理来实现。你需要重写 `AnimationStarted` 和 `AnimationStopped` 两个方法，以更新标签文本以反映动画状态。

#### 清单 10-19：简单动画

```
public override void ViewDidLoad ()
{
    base.ViewDidLoad ();

    var label = new UILabel (new RectangleF (0f, 20f, 320f, 40f));
    label.TextAlignment = UITextAlignment.Center;
    label.Text = "Example Label";
    this.View.AddSubview (label);

    var animation = CABasicAnimation.FromKeyPath ("transform.translation.y");
    animation.To = NSNumber.FromFloat (420f);
    animation.Duration = 3;
    animation.AutoReverses = true;
    animation.Delegate = new MyAnimationDelegate (label);
    label.Layer.AddAnimation (animation, "moveToBottomAndBack");
}

...

public class MyAnimationDelegate : CAAnimationDelegate
{
    public UILabel Label { get; set; }

    public MyAnimationDelegate (UILabel label)
    {
        Label = label;
    }

    public override void AnimationStarted (CAAnimation anim)
    {
        Console.WriteLine ("Animation Started");
        Label.Text = "Animation Started";
    }

    public override void AnimationStopped (CAAnimation anim, bool finished)
    {
        Console.WriteLine ("Animation stopped.");
        Label.Text = "Animation Stopped";
    }
}
```

#### 使用 UIView 动画

使用基本动画类是为 UIView 上的属性提供简单动画的好方法。但是，为要修改的每个属性创建单独的动画可能会相当冗长。使用 UIView 类上的静态方法，你可以在一个动画中为一组控件和属性制作动画。





### LISTING 10-20: 使用 UIViews 的动画

```
UILabel label;
UIButton hiddenButton;
public override void ViewDidLoad ()
{
    base.ViewDidLoad ();
    label = new UILabel (new RectangleF (0f, 20f, 320f, 40f));
    label.TextAlignment = UITextAlignment.Center;
    label.Text = @"Example Label";
    this.View.AddSubview (label);
    hiddenButton = UIButton.FromType (UIButtonType.RoundedRect);
    hiddenButton.Frame = new RectangleF (0f, 60f, 320f, 50f);
    hiddenButton.SetTitle (@"Surprise!", UIControlState.Normal);
    hiddenButton.Layer.Opacity = 0;
    this.View.AddSubview (hiddenButton);
    UIView.BeginAnimations ("AnimateLabel");
    UIView.SetAnimationDuration (1);
    UIView.SetAnimationDidStopSelector (new Selector
        ("didFinishAnimation:"));
    UIView.SetAnimationDelegate (this);
    label.Layer.Opacity = 0;
    hiddenButton.Layer.Opacity = 1;
    label.Transform = CGAffineTransform.MakeRotation ((float) (Math.PI));
    UIView.CommitAnimations ();
}
[Export ("didFinishAnimation:")]
void DidFinishAnimation ()
{
    label.Dispose ();
    Console.WriteLine ("Did finish animation");
}
```

Listing 10-20 首先创建一个 UILabel 和一个 UIButton；你在 ViewDidLoad 方法中初始化控件。请注意，你将 hiddenButton 的不透明度设置为 0。这样你就可以稍后对不透明度进行动画处理以显示按钮。要创建动画，你使用 UIView 上的静态方法 BeginAnimations 来启动动画块。一旦你完成了对象的动画处理，你就使用 CommitAnimations 来提交动画块并启动动画。

在动画块中，你要做两件事。第一是在动画块上设置其他参数。在此示例中，你将动画持续时间设置为一秒，创建一个新的选择器，以便在动画完成时触发，并将代理设置为你所在的类，以便能找到该选择器。因为选择器需要从 Objective-C 触发，所以你在 `DidFinishAnimation` 方法上使用 `Export` 方法来公开此功能。（`selector` 只是 Objective-C 中方法的名称。）当动画完成时，你的标签的不透明度将设置为 0 且不可见。在你的 `DidFinishAnimation` 方法中，你可以释放该标签。

在动画块中，你要做的第二件事是对实际对象进行动画处理。你在对象上设置最终属性，以指定动画发生后它们应呈现的状态，而 `CoreAnimation` 会处理两种状态之间的转换。默认情况下，标签的不透明度设置为 1。因为你希望它隐藏，所以将不透明度设置为 0，以便它执行淡出动画。你希望 `hiddenButton` 出现，因此你对标签做相反的操作并将不透明度设置为 1，并且为了创建旋转效果，你在标签上应用一个变换将其旋转倒置。

### 摘要

从本章你可以看出，在 iPhone 的多媒体方面你有大量的可能性；然而，明智的做法是检查设备是否支持丰富的功能，例如视频录制，甚至是否配备摄像头。添加此功能的能力使你的应用程序不仅能消费多媒体，还能创建多媒体。

## 与其他应用程序通信

#### 本章内容

- 使用 OpenURL 方法让 MonoTouch 与其他应用程序通信
- 使你的应用程序与第三方应用程序集成
- 访问 iPhone 通讯录或 iPod 音乐库
- 使用 Objective-C 和 .NET 与第三方库集成

本章讨论了你可以使用 MonoTouch 与 iPhone 上其他应用程序通信的方式，包括 Apple 内置的应用程序和从 App Store 下载的应用程序。它还提供了访问 iPhone 通讯录和 iPod 音乐库的有用方法。

与设备上任何应用程序交互的秘诀在于当前 UIApplication 上的 OpenURL 方法，可通过 UIApplication.SharedApplication 访问。当你传入一个 NSURL 对象供其解析时，此方法处理打开何处和打开什么。调用该方法时，应用程序以正常方式关闭，在关闭时调用 WillTerminate 方法，并根据传入的 URL 执行相应操作。

#### 集成 Apple 应用程序

本节展示了如何将 Apple 构建的应用程序集成到你自己的应用程序中。

#### 打开 Safari

打开 Safari 是一个相当直接的起点。你关闭应用程序并打开 Safari 的最可能原因是你希望显示一个网站。网站 URL 是你传入 OpenURL 方法的 NSURL 对象：

```
var url = NSURL.FromString("http://wrox.com");
UIApplication.SharedApplication.OpenURL(url);
```

> 你可能会注意到，我们在这里使用 NSURL.FromString()，而不是简单地使用 new NSURL()。这是因为如果出现错误，使用构造函数会抛出异常，而 FromString 将返回 null。

你可以通过使用 UIWebView 来实现类似的解决方案，直接在应用程序中包含网站，而无需关闭应用程序。本书在第 4 章中已介绍过此内容。

#### 打开电子邮件

打开电子邮件与使用 mailto: 协议的预期工作方式非常相似：

```
var url = NSURL.FromString("mailto:chris@example.com");
UIApplication.SharedApplication.OpenURL(url);
```

> 哎呀。此代码在模拟器中无法运行。模拟器没有邮件功能，因此你需要在设备上测试此代码。你会发现，拨打电话、发送短信以及使用其他应用程序（包括可能未安装在设备上的第三方应用）也是如此。OpenURL 方法返回一个布尔值，告诉你该方法是否成功运行。当运行不成功时，你应该使用此信息显示适当的错误消息。

如 mailto: 协议所述，你还可以传入其他命令：bcc、cc、subject 和 body。这将填充标准邮件模板中的必要字段。通常与 mailto: 协议一起使用的 from 命令会被 iPhone SDK 忽略，因此无效。以下是使用这些额外命令的示例：

```
var url = NSURL.FromString("mailto:chris@example.com?cc=other@example.com
&subject=Wrox&body=MonoTouch");
UIApplication.SharedApplication.OpenURL(url);
```

#### 拨打电话

使用 tel: 协议，你可以通过以下 NSURL 示例使用 iPhone 的内置电话功能。此示例显示号码中的连字符，必要时会自动将其删除。

```
var url = NSURL.FromString("tel:+1-408-867-5309");
UIApplication.SharedApplication.OpenURL(url);
```

#### 发送短信/SMS 消息

sms: 协议使你能够打开“信息”应用程序，并向指定号码打开一条新消息。没有选项可以将预定义消息传入新短信。第一个代码示例展示了如何仅在设备上打开短信列表：

```
var url = NSURL.FromString("sms:");
UIApplication.SharedApplication.OpenURL(url);
```

下一个示例展示了如何使用传入的号码打开一条新短信：

```
var url = NSURL.FromString("sms:1-408-573-6309");
UIApplication.SharedApplication.OpenURL(url);
```

#### 在地图应用程序中打开位置

要从原生 iPhone 应用程序中加载“地图”应用程序，你只需使用指向 Google Maps 的普通网站链接。在创建 Google Maps URL 时，可以使用一些查询字符串参数，例如搜索查询，以及 saddr 和 daddr 分别用于源地址和目标地址。此示例加载英国曼彻斯特的地图：

```
var url = NSURL.FromString("http://maps.google.com/maps?q=Manchester, UK*");
UIApplication.SharedApplication.OpenURL(url);
```

![](img/8b5a616556444d23bb432b7d662a9d57_264_0.png)

使用 MapKit API，你还可以在不关闭应用程序的情况下在自己的应用程序中拥有网站。你可以在第 7 章中查看如何使用此功能。

#### 打开 YouTube 视频

如你之前在“地图”示例中所见，你只需使用普通 URL 即可打开“地图”应用程序；当你想要播放 YouTube 视频时，原理也是一样的。你可以使用以下示例代码中的两个 YouTube URL 之一。你需要使用视频标识符来播放视频。以下代码片段中的两个变量 — youtubeUrl1 和 youtubeUrl2 — 展示了可以打开 YouTube 视频的两种不同类型的 URL 示例。

```
var videoId = "QhYOnWxIRM";
var youtubeUrl1 =
    String.Format("http://youtube.com/watch?v={0}", videoId);
var youtubeUrl2 =
    String.Format("http://youtube.com/v/{0}", videoId);
var url = NSURL.FromString(youtubeUrl2);
UIApplication.SharedApplication.OpenURL(url);
```





> 与上一节中 Google Maps 示例的情况一样，在模拟器中，本示例中的链接会打开 Safari 并通过其播放视频，而在设备上，它会打开 YouTube 应用程序。

### 打开 iTunes Store 和 App Store

要在应用程序中打开 iTunes Store 和 App Store，您使用的 URL 与在桌面上使用 iTunes 或 App Store 时预期使用的 URL 相同。使用此代码，您无需告诉应用程序打开哪个商店；设备会根据其使用的 URL 自行决定。

```
// This appStoreUrl will open up the App Store.
var appStoreString =
    @"http://itunes.apple.com/gb/app/linked-app/id342467961?mt=8";
var appStoreUrl = NSURL.FromString(appStoreString);

// This iTunesUrl will open up the iTunes Store.
var iTunesString = @"http://itunes.apple.com/gb/album/efloresce/id27518899";
var iTunesUrl = NSURL.FromString(iTunesString);
UIApplication.SharedApplication.OpenUrl(iTunesUrl);
```

### 第三方应用程序集成

除了从自己的应用中打开原生 Apple 应用程序外，您还可以打开由第三方公司编写的应用程序。这些第三方应用程序需要可选地公开一个协议，以允许与其他应用程序进行此类交互（此方法将在下一节中解释）。由于应用程序可以自行选择如何实现协议，它们还需要提供有关如何使用其协议的文档。

查找特定应用程序的网站，然后了解如何实现其协议可能非常困难。幸运的是，一个名为 www.handleopenurl.com 的网站为此提供了绝佳资源。这是一个社区驱动的网站，您可以轻松搜索可能想要与之交互的应用程序。以下示例展示了如何与 App Store 中提供的两个免费应用程序进行交互。

### 与 Google Earth 的简单集成

iPhone 上的 Google Earth 是您可能已经熟悉的桌面版 Google Earth 程序的一个版本。使用 www.handleopenurl.com 上找到的信息，您可以看到，要打开 Google Earth 应用程序，必须使用 comgoogearth:// 协议。由于您无法依赖用户已安装该应用程序，甚至无法依赖其拥有允许您调用它的版本，因此可以使用 CanOpenUrl 方法来确定这一点。当您希望在上下文中显示打开应用程序的链接，但仅在知道该应用程序存在于设备上时才显示，这个当前 UIApplication 实例上的静态方法会很有用。以下代码展示了如何使用它：

```
var application = UIApplication.SharedApplication;
var url = NSURL.FromString("comgooglemaps:");
if (application.CanOpenUrl(url))
{
    // Show button to open Google Earth app.
}
```

由于您之前在本章中已经了解过 Apple 应用程序协议，加载 Google Earth 的工作方式与您预期的一致，您可以使用以下示例来调用它：

```
var url = NSURL.FromString("comgooglemaps:");
UIApplication.SharedApplication.OpenUrl(url);
```

### 与 Skype 的进一步集成

与 Google Earth 应用程序不同，当您想在 iPhone 上打开应用程序时，Skype 应用程序提供几个不同的选项供您选择。Skype 开发者区域发布了一份 Windows 版 Skype 将处理的 URL 列表（有关完整列表，请参见 `http://bit.ly/skypeopenurl`），但它没有提及 iPhone 上处理的任何 URL。经过一些尝试和错误，该列表中可在 iPhone 应用中完成正确操作的 URL 显示在表 11-1 中。任何以 `skype:` 开头的 URL 都将无论何种情况都打开该应用。

### 表 11-1：Skype iPhone URL

| URL | 操作 |
| :--- | :--- |
| skype: | 打开 Skype 应用程序 |
| skype:echo123?call | 呼叫用户 echo123 |
| skype:echo123?chat | 与用户 echo123 开始聊天 |

由于没有官方声明说明 Skype iPhone 应用在 URL 结构方面支持什么，这可能会随时更改且不另行通知。可能会添加支持更多功能的额外 URL，因此最好不要过度依赖这些现有 URL。

### 接受来自其他应用程序的调用

让您的应用程序能够打开其他应用程序非常有用；但是，允许您的应用程序被其他应用程序打开可以创造许多其他有用的情况。

### 配置您的 Info.plist 文件

要允许其他应用程序打开您的应用程序，您需要更新 Info.plist 文件。.plist 文件本质上是一个由描述应用程序信息的键值对组成的 XML 文件。第 8 章对此进行了更详细的介绍。MonoDevelop 在您构建和运行应用程序时会为您生成此文件，但如果您想添加自定义设置，则需要从头开始创建。为此，右键单击您的项目，然后转到“添加 > 新建文件”，如图 11-1 所示。

此时将出现“新建文件”模板对话框。选择 iPhone 应用程序清单模板图标（见图 11-2）。您会注意到它已经命名为 Info.plist。

双击 Info.plist 文件会弹出 Apple 的属性列表编辑器。该程序有助于向 .plist 文件添加父级和子级 XML 节点。为了确保您的应用程序能正确响应来自其他应用程序的传入调用，您需要向 .plist 文件添加 URL 类型的父节点。您还需要添加一个 URL 标识符字符串。当您调用其打开 URL 方案时，此值会发送到应用程序——本章后面将对此作更清晰的说明。通常，您会为 URL 标识符值使用反向域名键（例如，com.christnr.myapp）。除了添加 URL 标识符外，您还需要在 URL 方案中添加一个节点。URL 方案是其他应用程序在寻址您的应用程序时调用的协议，例如 skype 或 comgooglemaps。对于本示例，方案是 myapp:。由于 myapp 可能不是一个非常唯一的方案，最好也将您的 URL 标识符用作备用方案，以防发生冲突。图 11-3 显示了您的 .plist 文件应有的外观。

![](img/8b5a616556444d23bb432b7d662a9d57_267_0.png)

图 11-1

![](img/8b5a616556444d23bb432b7d662a9d57_267_1.png)

图 11-2

![](img/8b5a616556444d23bb432b7d662a9d57_268_0.png)

图 11-3

我常常发现属性列表编辑器有点难以使用，而且很难让它完全按照我的意愿工作。幸运的是，plist 文件只是简单的 XML 文件——如果您在普通文本编辑器中打开文件，可以轻松以这种方式修改文件。清单 11-1 是先前所示的 Info.plist 文件的原始文本示例。

### 清单 11-1：原始 Info.plist 文件

```
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN"
"http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
    <key>CFBundleURLTypes</key>
    <array>
        <dict>
            <key>CFBundleURLName</key>
            <string>com.chrisrt.myApp</string>
            <key>CFBundleURLSchemes</key>
            <array>
                <string>com.christry.myapp</string>
                <string>myapp:string</string>
            </array>
        </dict>
    </array>
</dict>
</plist>
```

您可以在下载的清单 11-2 文件夹中的文件中找到此 Info.plist 文件。

在 XML 中，您可以看到可以定义键、字典和数组。在此示例中，您可以看到两个键 CFBundleURLName 和 CFBundleURLSchemes 被包装在 CFBundleURLTypes 数组中。这会设置应用程序以监听提供的 URL 方案的请求，并且由于 CFBundleURLSchemes 值是一个数组，您可以为应用程序设置多个 URL 方案以供其监听。设置完成后，保存文件，然后您就可以在代码中监听它了。

### 实现 OpenURL 方案

如果您已经摆弄过 UIApplication.SharedApplication 对象，可能已经注意到公开了 HandleOpenURL 事件。在 iPhone SDK 的第二个版本中，此方法是处理带有打开 URL 方案的传入请求的推荐方式。在最新版本的 iPhone SDK（撰写时为版本 3.1.3）中，HandleOpenURL 方法已被带有 NSDictionary 参数 options 的 FinishedLaunching 方法所取代。此方法被引入作为处理应用程序启动、处理打开 URL 和处理 Apple 推送通知服务 (APNS) 请求的事实标准。此方法是 MonoDevelop iPhone 模板中使用的默认 FinishedLaunching 方法，因此您不需要更改任何代码来添加它。

当一个应用程序调用您的应用程序时，options 字典包含两个键值对：UIApplicationLaunchOptionsURLKey 和 UIApplicationLaunchOptionsSourceApplicationKey。清单 11-2 展示了如何提取用于调用您的应用程序的 URL，以及如何确定调用源。

```
LISTING 11-2: Extract open URL information
public override bool FinishedLaunching (UIApplication app, NSDictionary options)
{
    if (options != null)
    {
        var urlOptionKey = new NSString("UIApplicationLaunchOptionsURLKey");
        var urlSourceKey = new NSString("UIApplicationLaunchOptionsSourceApplicationKey");
        var url = (NSURL) options[urlOptionKey];
        var source = (options[urlSourceKey]).ToString();
        // Grab information from NSURL object.
        Console.WriteLine ("URL = " + url.AbsoluteString);
        // The URL Identifier from the app that called this app.
        Console.WriteLine ("Source = " + source);
    }
    ...
}
```

您收回的 URL 可以通过提取相关信息来解析，以便在您的应用程序中启用深度链接。要测试此功能是否正常工作以及您的应用程序是否按预期打开，可以在模拟器中使用 Safari 作为调用 URL 的方式。为此，您需要在 Safari 应用的地址栏中输入 URL，这将关闭 Safari 并打开您的应用程序。这适用于先前提到的所有 URL 和协议。

### 与通讯录集成

通讯录是现有 iPhone 功能的关键部分。这是用户可能在手机上存储的所有联系人所在的位置。在您的应用程序中访问此信息可能非常有用。例如，您可能希望允许用户查看他们的朋友列表，以便他们可以向您的应用程序发送链接。





要访问通讯录，需要创建一个新的 ABAddressBook 对象。此对象类型公开了几种不同的方法来从通讯录中收集数据。这些方法在清单 11-3 中以粗体显示。

#### 清单 11-3：访问通讯录对象

```
using MonoTouch.AddressBook;

...

ABAddressBook adBook = new ABAddressBook();

// Groups can define a section of contacts
// Used if you've synced contacts from another machine.
ABGroup[] allGroups = adBook.GetGroups();
Console.WriteLine ("Group Count: " + allGroups.Count());

// Gets an array of ABPerson objects
ABPerson[] allPeople = adBook.GetPeople();
Console.WriteLine ("People Count: " + allPeople.Count());

// Gets People with First or Last Name "Fred"
ABPerson[] allFreds = adBook.GetPeopleWithName ("Fred");
Console.WriteLine ("Fred Count: " + allFreds.Count());

// If you already know the Id, you can get an individual person
int personRecordId = 57;
ABPerson person = adBook.GetPerson(personRecordId);
```

> 刚开始进行 iPhone 开发时，iPhone 模拟器的通讯录将为空。为确保清单 11-3 中的代码可用，你需要添加一个名为 "Fred" 的联系人。很可能你没有某个特定人员的 ID，因此也可能需要将此代码注释掉。

查看创建的人员对象时，你会看到许多预期的属性，例如 FirstName、LastName 和 Birthday；不过，还要注意没有 TelephoneNo 属性。这是因为电子邮件地址、电话号码和 URL 等属性的数据以类型化的 ABMultiValue 对象形式提供。你可以根据需要调用一些方法来提取这些信息。清单 11-4 展示了在已有人员数组的情况下，如何获取电话号码和电子邮件地址列表的示例。

#### 清单 11-4：访问电话和电子邮件信息

```
foreach(var person in allPeople)
{
    var phones = person.GetPhones();

    if (phones.Count > 0)
    {
        foreach(var phone in phones)
        {
            Console.WriteLine("Phone Type " + phone.Label);
            Console.WriteLine("Phone Number " + phone.Value);
        }
    }

    var emails = person.GetEmails();
    if (emails.Count > 0)
    {
        foreach(var email in emails)
        {
            Console.WriteLine("E-Mail Type " + email.Label);
            Console.WriteLine("E-Mail Address " + email.Value);
        }
    }
}
```

在运行示例时，你会注意到标签返回为 "Mobile" 或 "Home"，这适用于所有标签，除了自定义标签或 iPhone 标签。这是因为标签可以本地化到设备的当前区域设置。要以编程方式访问此功能，你需要在 ABAddressBook 上使用静态方法 LocalizedLabel。通过传入从原始标签获取的标签，你将得到本地化的字符串标签。

以编程方式访问通讯录大多很有用，但如果你只想要用户从 iPhone 期望的默认行为，在此基础上构建 iOS 组件需要花费很长时间。幸运的是，MonoTouch.AddressBookUI 已经涵盖了这一点，并提供了一些有用的视图控制器来简化此交互。

提供此功能的四个类是 ABPersonViewController、ABPeoplePickerNavigationController、ABNewPersonViewController 和 ABUnknownPersonViewController。

> 除了 ABPeoplePickerNavigationController 之外，所有视图都需要与导航控制器一起使用；否则它们将无法正常工作。

### ABPersonViewController

ABPersonViewController 是一个视图控制器，用于显示和编辑单个通讯录联系人。图 11-4 显示了默认人员视图的外观，图 11-5 显示了编辑视图。默认情况下，编辑未启用，但你可以通过将 AllowEditing 设置为 true 来启用它。DisplayedPerson 属性需要一个 ABPerson 变量，并将视图控制器设置为显示此人员。清单 11-5 展示了如何使用此视图控制器。确保有一个姓名中包含 "Example" 的人员，以便示例正常工作。

![](img/8b5a616556444d23bb432b7d662a9d57_272_0.png)

![](img/8b5a616556444d23bb432b7d662a9d57_272_1.png)

图 11-4

图 11-5

#### 清单 11-5：添加人员视图控制器

```
var adBook = new ABAddressBook();
var personvc = new ABPersonViewController();
personvc.DisplayedPerson = adBook.GetPeopleWithName("Example")[0];
personvc.AllowsEditing = true;
navigationController.PushViewController(personvc, true);
```

> 通讯录对象仅用于填充显示的人员，使用人员视图控制器时不需要它。确保添加一个名为 "Example" 的联系人，以便示例正常工作。

### ABPeoplePickerNavigationController

要允许用户从其所有联系人列表中选择特定人员，请使用 ABPeoplePickerNavigationController。选择器通常作为模态视图使用，而不会推送到导航控制器。加载视图时，你会看到所有用户的列表，类似于联系人应用程序中显示的列表（参见图 11-6）。在处理用户选择联系人时，使用选择器有两种选项。

- 如果要以自动方式处理选择器并继续进入人员视图控制器，请在 SelectPerson 事件回调中将事件参数 Continue 设置为 true。
- 默认情况下，Continue 设置为 false，选择人员后将由你来处理该操作。

Person 事件参数将填充所选人员。如果用户选择取消，将触发 Cancelled 事件。有关如何实例化选择器控制器以及如何处理上述事件的示例，请参见清单 11-6。

#### 清单 11-6：使用人员选择器导航控制器

```
var pppc = new ABPeoplePickerNavigationController();
pppc.Cancelled += delegate(object sender, EventArgs e) {
    Console.WriteLine("Picker cancelled");
    navigationController.DismissModalViewControllerAnimated(true);
};

pppc.SelectPerson += delegate(object sender,
    ABPeoplePickerSelectPersonEventArgs e) {
    // Uncomment to allow Picker
    // e.Continue = true; to show Person View Controller
    Console.WriteLine("Selected * " + e.Person.FirstName);
    if (e.Continue)
        navigationController.DismissModalViewControllerAnimated(true);
};

navigationController.PresentModalViewController(pppc, true);
```

在清单 11-6 中，你首先创建 ABPeoplePickerNavigationController 的新实例。这会创建你的视图控制器，然后可以使用导航控制器将其呈现（参见最后一行）。由于你想处理取消事件或选择人员事件的发生方式，你会在事件上创建委托方法。取消事件只是使用导航控制器并关闭你最初传递给它的视图控制器。这表现得好像选择器已关闭。选择人员事件会在关闭选择器之前想要处理所选人员，因此你会再次为其创建委托方法来处理此事件。

### ABNewPersonViewController

正如你从视图控制器名称所期望的那样，如果你希望用户创建新人员并添加到通讯录中，则会使用 ABNewPersonViewController。该视图控制器提供与你在联系人应用中看到的相同视图（参见图 11-7）。

由于使用新人员视图控制器只能添加新人员，因此只有一个名为 NewPersonComplete 的事件。在事件参数中，它通过 Completed 属性返回是否添加了人员。如果 Completed 为 true，Person 属性将填充刚刚添加到通讯录中的人员。清单 11-7 展示了如何使用新人员视图控制器的示例。

#### 清单 11-7：使用新人员视图控制器

```
var pvc = new ABNewPersonViewController();
pvc.NewPersonComplete += delegate(object sender,
    ABNewPersonCompleteEventArgs e) {
    if (e.Completed)
```





Console.WriteLine ("Added new person " + e.Person.ToString());
else
    Console.WriteLine ("Cancelled View");
navigationController.PopViewControllerAnimated(true);
}
navigationController.PushViewController(pvc, true);

![](img/8b5a616556444d23bb432b7d662a9d57_274_0.png)

![](img/8b5a616556444d23bb432b7d662a9d57_274_1.png)

### ABUnknownPersonViewController

当某人可能存在但你并未从通讯录中检索其信息时，使用 ABUnknownPersonViewController。例如，当你接到一个未知号码的电话，但可能希望使用该号码创建新联系人或将号码添加到现有联系人时，就会使用这个未知人员视图控制器。你想要创建一个新的 ABPerson 对象来填写你所知道的关于某人的信息。如果你没有该人的姓名，AlternativeName 属性会显示为姓名占位符，但在创建新联系人或添加到现有联系人时不会被使用。如果你只有一个属性，最好将其用作替代标题。清单 11-8 展示了如何实例化和使用未知人员视图控制器。

```
LISTING 11-8: Using the unknown person view controller

var upvc = new ABUnknownPersonViewController();

// Create a new person
upvc.DisplayedPerson = new ABPerson();

// Set the phone number as Alternate name and
// the pre-defined person property.
var phoneNumber = "0123456789";
upvc.AlternateName = phoneNumber;
var numberProperty = new ABMutableStringMultiValue();
numberProperty.Add(phoneNumber, ABLabel.Home);
upvc.DisplayedPerson.SetPhones(numberProperty);

// Allow Actions and Adding to Address Book
upvc.AllowsActions = true;
upvc.AllowsAddingToAddressBook = true;

// Handle Person Created Event Callback
upvc.PersonCreated += delegate(object sender,
    ABUnknownPersonCreatedEventArgs e) {
    if(e.Person != null)
    {
        Console.WriteLine("Person Created");
        upvc.ModalViewController.DismissModalViewControllerAnimated(true);
        // Optionally close view controller after creating a person
    }
    else
    {
        Console.WriteLine("Cancelled");
        upvc.ModalViewController.DismissModalViewControllerAnimated(true);
    }
};

this.NavigationController.PushViewController(upvc, true);
```

在清单 11-8 中，你首先实例化一个新的未知人员视图控制器。这个视图控制器将用于显示可用的人员已知详细信息。要显示一个人，你需要先创建一个新的人员对象来设置值；这个人员将是 DisplayedPerson。首先，你创建一个新的 ABPerson 对象并将其分配给 DisplayedPerson 属性。在实际情况中，你可能只有一个电话号码而没有其他信息。在这个示例中，你只使用电话号码作为已知信息。由于设备不知道该人的姓名，你可以设置一个替代名称来显示。为此，你将 AlternativeName 属性设置为已知的电话号码。要为这个人设置电话号码，你首先创建一个空的 ABMutableStringMultiValue 对象。这允许你输入多个电话号码，但在这个示例中你只是添加一个。你只需将带有标签属性的电话号码添加到新的 ABMutableStringMultiValue 对象中，然后将此对象传递给 DisplayedPerson 属性上的 SetPhones 方法。

![](img/8b5a616556444d23bb432b7d662a9d57_275_0.png)

图 11-8

将 AllowsActions 和 AllowsAddingToAddressBook 设置为 true 可启用视图控制器底部的上下文按钮（见图 11-8）可见。默认情况下，这两者都设置为 false。由于创建人员或取消创建人员会呈现一个模态视图控制器，当用户决定取消创建或继续创建人员时，在处理完他们的选择后，你希望关闭模态视图控制器，以便它返回到未知人员视图控制器。

### 处理属性的选择

在最近几个代码示例的大多数视图中，请注意某些属性（例如电话号码或电子邮件地址）是可选择的，但选择后不会发生任何事情。这是因为你需要决定属性的默认操作（例如，选择电话号码会开始拨号）是否应该发生。在允许你处理此操作的视图控制器上，你会看到一个 PerformDefaultAction 事件。此事件的事件参数包含一个名为 ShouldPerformDefaultAction 的属性。要允许默认操作发生，只需将该属性设置为 true。除了事件参数中的其他一些属性外，所选属性也会被传入。这意味着你可以选择仅允许特定类型的属性执行其默认操作。例如，如果你不希望应用程序因有人点击电话号码而退出，但希望提供应用内邮件功能，这很有用。清单 11-9 展示了实现此目的的示例。

```
LISTING 11-9: Handling default actions
// Example for ABPersonViewController
personvc.PerformDefaultAction += delegate(object sender,
    ABPersonViewPerformDefaultActionEventArgs e) {
    // Only allow E-mails to be clickable
    if(e.Property == ABPersonProperty.Email) {
        if (MFMailComposeViewController.CanSendMail) {
            var email = e.Person.GetEmails()[e.Identifier.Value];
            var mail = new MFMailComposeViewController();
            mail.SetToRecipients(new [] { email.Value });
            mail.Finished += delegate {
                personvc.DismissModalViewControllerAnimated(true);
            };
            personvc.PresentModalViewController(mail, true);
        } else
            e.ShouldPerformDefaultAction = true;
    }
}
```

> 确保你的通讯录中有一个名为“Example”的联系人，并且该联系人也有电子邮件地址，以便此示例可以正常工作。

清单 11-9 展示了在人员视图控制器上点击属性时如何创建默认操作。ABPersonViewPerformDefaultActionEventArgs 事件参数具有一个名为 Property 的属性。这是 ABPersonProperty 类型，因此你可以在处理默认操作之前检查类型。在这个示例中，请注意它处理点击电子邮件属性时的操作。使用 MFMailComposeViewController 上的 CanSendMail 方法，你可以检查设备是否可以发送电子邮件，如果可以，你可以提供 MFMailComposeViewController 以允许用户在你的应用程序内发送电子邮件。如果用户无法在应用程序内发送电子邮件，你希望将 ShouldPerformDefaultAction 设置为 true。这意味着设备会按其认为必要的方式处理点击——对于电子邮件字段，这意味着应用程序关闭并打开电子邮件应用程序。

### 与 iPod 音乐集合集成

在你的应用程序中使用用户的 iPod 音乐是提供额外功能的好方法，尤其是当你可能将其作为付费功能添加时。类似于通讯录允许你针对其中存储的数据进行编程编码的方式，iPod 音乐集合提供了同样的能力，并且还提供了两种不同的方式来播放此内容。你还可以访问通常从音乐播放器期望的方法，例如 Play、Pause、Stop、SkipToBeginning、SkipToPreviousItem、SkipToNextItem、BeginSeekingForward 和 BeginSeekingBackward，以及 CurrentPlaybackTime 属性，你可以设置该属性以跳转到当前曲目的该时间点，或者读取该值以便使用此信息在滑块上设置值以指示当前曲目位置。

> iPod 集成仅允许播放音频内容，不会播放视频内容。

MPMusicPlayerController 具有两个音乐播放器属性：ApplicationMusicPlayer 和 iPodMusicPlayer。

- 应用程序音乐播放器是自包含在你的应用程序中的。这意味着如果你退出应用程序，音乐也会停止。
- 然而，iPod 音乐播放器会使用内置的 iPod 功能开始播放，当你的应用程序退出时，音乐会继续播放。

清单 11-10 和 11-11 展示了如何创建这两种类型的音乐播放器并开始播放设备上所有歌曲的队列。

> 由于模拟器没有 iPod 功能或任何音乐，你只能在设备上测试和开发具有 iPod 集成功能的应用程序。为此，你需要安装完整版的 MonoTouch 并获取 Apple 提供的正确证书。你还需要设备上至少有一首歌曲。





#### 清单 11-10：创建应用程序音乐播放器

```
var musicPlayer = MPMusicPlayerController.ApplicationMusicPlayer;
musicPlayer.SetQueue(MPMediaQuery.songsQuery);
musicPlayer.Play();
```

#### 清单 11-11：创建 iPod 音乐播放器

```
var musicPlayer = MPMusicPlayerController.iPodMusicPlayer;
musicPlayer.SetQueue(MPMediaQuery.songsQuery);
musicPlayer.Play();
```

NowPlayingItem 属性提供当前正在播放项目的信息。你可以使用此属性在屏幕上显示信息。为此，你使用 ValueForProperty 方法并传入一个 MPMediaItemProperty 属性：

```
MusicPlayer.NowPlayingItem.ValueForProperty(MPMediaItemProperty.Title);
```

这将返回一个 NSObject，因此你可能需要将其强制转换为适当的类型，例如用于专辑标题的 NSString 或用于专辑封面的 MPMediaItemArtwork。要显示当前播放项目的封面，你需要创建一个 UIImageView 来容纳封面。在本示例中，我的 UIImageView 名为 albumArtworkView。它可以在 Interface Builder 中创建，也可以在代码中创建。一旦图像视图就位，你就可以从 NowPlayingItem 中的封面媒体项目提取图像，并将你 UIImageView 的 Image 属性设置为新创建的封面。清单 11-12 演示了如何在代码中设置专辑封面。

#### 清单 11-12：设置专辑封面图片

```
var albumArtwork = (MPMediaItemArtwork)
MusicPlayer.NowPlayingItem.ValueForProperty(MPMediaItemProperty.Artwork);
if(albumArtwork != null)
{
var imageSize = new PointF(albumArtworkView.Frame.Width,
albumArtworkView.Frame.Height);
UIImage albumArtworkImage = albumArtwork.ImageWithSize(imageSize);
albumArtworkView.Image = albumArtworkImage;
}
else
{
// No artwork so use a placeholder image.
// Make sure the file is included in the project and
// the build action is set to "Content"
albumArtworkView.Image = UIImage.FromFile("emptyArtwork.png");
}
```

你可能会意识到，当新歌曲开始播放时，UI 仍然显示旧的曲目信息且不会更新。为解决此问题，你可以使用通知，在播放器状态更改时（例如从播放切换到暂停）以及有新歌曲播放时向你提供信息，以便你更新曲目信息。这样，你可以在需要时随时更新 UI。你可以将 NSObject 观察者（这些观察者监听来自音乐播放器的某些通知）声明为类变量；这样可以更轻松地添加和移除它们，因此你不会多次监听同一通知。清单 11-13 演示了如何添加观察者来监听这些通知。

![](img/8b5a616556444d23bb432b7d662a9d57_279_0.png)

#### 清单 11-13：将通知与音乐播放器配合使用

```
NSObject NowPlayingItemChanged, PlaybackStateChanged;
MPMusicPlayerController MusicPlayer;

public override void ViewDidLoad()
{
    base.ViewDidLoad();

    var center = NSNotificationCenter.DefaultCenter;

    var nowPlayingNotification =
        "MPMusicPlayerControllerNowPlayingItemDidChangeNotification";
    NowPlayingItemChanged = center.AddObserver(nowPlayingNotification,
        (notification) =>
        {
            Console.WriteLine("Update UI with Now Playing Info");
        });

    var playbackStateNotification =
        "MPMusicPlayerControllerPlaybackStateDidChangeNotification";
    PlaybackStateChanged = center.AddObserver(playbackStateNotification,
        (notification) =>
        {
            Console.WriteLine("Update UI with Playback State: " +
                MusicPlayer.PlaybackState);
        });

    MusicPlayer = MPMusicPlayerController.iPodMusicPlayer;
    MusicPlayer.SetQueue(MPMediaQuery.songsQuery);
    MusicPlayer.BeginGeneratingPlaybackNotifications();
    MusicPlayer.Play();
}

public override void ViewWillDisappear (bool animated)
{
    base.ViewWillDisappear(animated);

    NSNotificationCenter.DefaultCenter.RemoveObserver(NowPlayingItemChanged);
    NSNotificationCenter.DefaultCenter.RemoveObserver(PlaybackStateChanged);

    MusicPlayer.EndGeneratingPlaybackNotifications();
    MusicPlayer.Dispose();
}
```

希望到现在你已经熟悉使用通知，而将通知与 MPMusicPlayerController 配合使用与其他通知的工作方式非常相似。你在前一个清单中可能注意到的一个区别是，你需要显式地开始和结束通知，而其他通知在添加和移除观察者时会自动开始。第 27 行显示正在调用 BeginGeneratingPlaybackNotifications，第 39 行显示正在调用 EndGeneratingPlaybackNotifications 以防止观察者被调用。

目前你仍然只是在播放设备上的所有歌曲。这并不十分有用，因此你希望以编程方式筛选正在播放的音乐。你应该注意，除了歌曲查询之外，还有其他方便的预定义媒体查询可供使用。为此，你将使用 MPMediaPropertyPredicate 筛选器创建自己的 MPMediaQuery。因为并非所有媒体项目属性都允许用作筛选条件，你还应检查正在筛选的媒体项目是否实际上可以被筛选。例如，你不能针对封面媒体项目属性进行筛选。清单 11-14 演示了如何按媒体项目属性筛选 iPod 音乐集合。

#### 清单 11-14：创建媒体查询

```
var musicPlayer = MPMusicPlayerController.iPodMusicPlayer;
var mediaQuery = new MPMediaQuery();
if (MPMediaItem.CanFilterByProperty(MPMediaItemProperty.Artist))
{
    var artistFilter = MPMediaPropertyPredicate.CreateWithValue(
        new NSString("Mew"), MPMediaItemProperty.Artist);
    mediaQuery.AddFilterPredicate(artistFilter);
}
if (MPMediaItem.CanFilterByProperty(MPMediaItemProperty.AlbumTitle))
{
    var albumFilter = MPMediaPropertyPredicate.CreateWithValue(
        new NSString("Prengers"), MPMediaItemProperty.AlbumTitle);
    mediaQuery.AddFilterPredicate(albumFilter);
}
musicPlayer.SetQueue(mediaQuery);
musicPlayer.Play();
```

清单 11-14 演示了如何使用 AddFilterPredicate 方法筛选 iTunes 库中所有歌曲的 MediaQuery。你可能希望将艺术家“Mew”和专辑名“Prengers”更改为你 iTunes 集合中拥有的艺术家和专辑。要筛选 MediaQuery，我们首先通过提供要筛选的值（在第一个谓词中，示例使用“Mew”）和媒体的属性类型（在此例中，MPMediaItemProperty 为 Artist）来创建一个 MPMediaPropertyPredicate。在 MPMediaPropertyPredicate 填充后，你再使用 AddFilterPredicate 将谓词添加到 MediaQuery，并像以前一样继续使用 MediaQuery。这样你就能得到筛选后的媒体项目列表。

如你在通讯录功能中所见，有一个有用的选择器控件，允许使用熟悉的界面轻松选择一个人。在 iPod 功能中，有一个媒体选择器，允许你提供 iPod 音频选择的默认用户界面。清单 11-15 演示了如何创建选择器。

```
using (MPMediaPickerController mediaPicker = new MPMediaPickerController())
{
    mediaPicker.AllowsPickingMultipleItems = true;
    mediaPicker.ItemsPicked += delegate(object sender,
        ItemsPickedEventArgs e)
    {
        if(e.MediaItemCollection != null)
        {
            foreach(var item in e.MediaItemCollection.Items)
            {
                Console.WriteLine ("Title: " +
                    item.ValueForProperty(MPMediaItemProperty.Title));
            }
        }
        mPlayer.SetQueue(MPMediaQuery.songsQuery);
        mPlayer.Play();
        Console.WriteLine ("Hiding media picker.");
        this.NavigationController.DismissModalViewControllerAnimated(true);
    });
    Console.WriteLine ("Presenting media picker");
    this.NavigationController.PresentModalViewController(mediaPicker, true);
}
```

使用 ItemsPicked 回调允许你获取用户选定的歌曲集合列表。在这里，我们能够将其直接发送到音乐播放器进行播放；不过，你也可以存储此信息并稍后重复使用。

### 与 Objective-C 交互

尽管你可以使用 C# 和 .NET 通过 MonoTouch 编写 iPhone 应用程序，但有许多 Objective-C 第三方库你可能希望在应用程序中使用。要更好地了解 Objective-C 和使用 MonoTouch，请阅读第 14 章，这应该能帮助你完成本节。然而，在直接了解如何在应用程序中使用 Objective-C 库之前，你需要查看使你能够做到这一点的命名空间。本节中的示例将使用分析库“Flurry™（“Flurry”）”。

#### MonoTouch.Foundation

MonoTouch.Foundation 命名空间包含 Cocoa API 中核心 Objective-C 类型的所有重要绑定。最熟悉的类型是 NSObject 类型，几乎所有非 .NET 对象都将其用作基类。本章中大量使用的另一个示例是


是 NSUrl 类。这些类和类型通过使用 MonoTouch.ObjCRuntime 命名空间中找到的类来工作，而这正是实际与 Objective-C 运行时通信的内容。

### MonoTouch.ObjCRuntime

当您想要与任何 Objective-C 代码通信时，MonoTouch.ObjCRuntime 命名空间及其中的类是起点。您最可能使用的关键类是 Runtime、Selector 和 Messaging。

- Runtime 类允许您从 Objective-C 世界收集信息，例如 NSObjects。
- Selector 类允许您从 C# 使用选择器（请记住，选择器本质上是 Objective-C 中的方法）。
- Messaging 是这两个类之间的粘合剂，使它们能够通信并协同工作。

在下一节中，您可以看到使用名为 btouch 的工具对 Flurry 分析进行非常简单的绑定，该工具由 MonoTouch 团队创建，用于实现创建 Objective-C 绑定的简单自动化方式。这样可以省去手动创建绑定的麻烦。

### 使用 btouch 自动绑定到 Objective-C

使用 btouch 是在 MonoTouch 应用程序中使用第三方 Objective-C 库的绝佳方式。要实现这一点，首先必须下载要绑定的第三方库。示例使用名为“Flurry”的分析库。本示例使用 Flurry 的 1.4 版本，因此使用不同版本可能会有所差异。使用此库时，下载的文件包含几个不同的文件。

- FlurryLib：不包含位置功能的 Flurry 库文件夹。
  - FlurryLib.h：Flurry 库的头文件。
  - libFlurry.a：静态编译的库文件。
- FlurryLibWithLocation：
  - FlurryLib.h：添加了特定位置方法的 Flurry 库头文件。
  - libFlurryWithLocation.a：包含位置功能的静态编译库文件。
- ProjectApiKey.txt：此文本文件包含使用该库所需的 API 密钥。
- README.md：关于如何使用该库的 ReadMe 文件；由于它专注于 Objective-C 代码，因此不需要。
- RELEASE_NOTES.txt：说明自以前版本以来有哪些更改的发行说明。

由于本示例相当简单，因此它使用第一个“FlurryLib”文件夹，该文件夹不包含位置功能。

接下来，您需要创建一个 C# 接口，btouch 使用该接口自动生成 Objective-C 绑定。为了让 btouch 知道绑定什么，您需要使用定义绑定的不同特性来装饰接口。您需要查看随静态编译库附带的头文件，以了解如何将其翻译为 C#。Objective-C 中的头文件本质上是一种允许您针对静态库进行编码的方式，因此在尝试对其进行绑定时也很有用。清单 11-16 显示了 Flurry 1.4 SDK 中的 Flurry 头文件。

### 清单 11-16：Flurry Objective-C 头文件

```
// FlurryAPI.h
//
// Flurry iPhone Analytics Agent
//
// Copyright 2009 Flurry, Inc. All rights reserved.
//
#import <UIKit/UIKit.h>

@class CLLocationManager;
@class CLLocation;

@interface FlurryAPI : NSObject {
}

+ (void)startSession: (NSString *)apiKey;
+ (void)logEvent: (NSString *)eventName;
+ (void)logEvent: (NSString *)eventName
    parameters: (NSDictionary *)parameters;
+ (void)logError: (NSString *)errorID
    messageException: (NSException *)exception;
+ (void)setUserID: (NSString *)userID;
+ (void)setEventLoggingEnabled: (BOOL)value;
+ (void)setServerURL: (NSString *)url;
+ (void)setSessionReportsOnCloseEnabled: (BOOL)sendSessionReportsOnClose;
@end
```

关于此头文件有几点需要注意，在为其创建 C# 接口文件时还需要考虑一些事项。这些事项如下：

- 使用了 UIKit 命名空间。
- @class CLLocationManager 和 CLLocation 实际上不会被使用，因此不需要它们。
- FlurryAPI 的基类是 NSObject。
- 所有方法都是静态的。

> 还需要注意的一点是方法名称；如果方法没有参数，则方法名称将如“methodName”所示。如果方法有一个参数，则只需在末尾添加一个分号，方法名称为“methodName:”。最后，如果方法有多个参数，则方法名称将为“methodName:secondParameter:”。您需要将导出的 Objective-C 方法名称更正为 C# 方法，因此最好记住这一点。

现在您已经浏览完头文件，可以去创建 C# 接口了。清单 11-17 显示了我们将与 btouch 一起使用的完成的接口文件。

### 清单 11-17：Flurry C# 接口

```
//
// Binding to the FlurryAPI Analytics SDK from Flurry
//
// MIT X11 licensed
//
// Copyright 2009 ChrisNTR
//
using System;
using MonoTouch.Foundation;
using MonoTouch.UIKit;

namespace MonoTouch.Binding
{
	[Static] [BaseType (typeof (NSObject))]
	interface FlurryAPI
	{
		[Static][Export ("startSession:")]
		void StartSession(string apiKey);

		[Static] [Export ("logEvent:")]
		void LogEvent(string eventName);

		[Static] [Export ("logEvent:withParameters:")]
		void LogEvent(string eventName, NSDictionary parameters);

		[Static] [Export ("logEvent:message:")]
		void LogEvent(string errorId, string message);

		[Static] [Export ("setUserID:")]
		void SetUserId(string userId);

		[Static] [Export ("setEventLoggingEnabled:")]
		void SetEventLoggingEnabled(bool enabled);

		[Static] [Export ("setServerURL:")]
		void SetServerUrl(string url);

		[Static][Export ("setSessionReportsOnCloseEnabled:")]
		void SetSessionReportsOnCloseEnabled(bool enabled);

	}
}
```

从接口文件中有几点需要注意。您看到的大部分内容在参考 Objective-C 头文件后应该都能理解。由于 Objective-C 没有命名空间，您可以看到已添加了一个命名空间。由于 Flurry API 是一个完全静态的类，因此所有方法都已装饰了 [Static] 特性，这样当 btouch 遍历接口创建绑定时，它会将此类和相应方法创建为静态。由于 API 的基类型也是 NSObject，您只需添加 [BaseType()] 特性并传入 NSObject 类型。唯一需要添加的其他特性是 [Export ()] 特性。根据本节前面提到的方法名称说明，您可以在清单 11-17 中看到这些方法是如何翻译的。

现在 C# 接口文件已创建，您需要针对它运行 btouch 工具。为此，您需要使用终端，它类似于 Windows 上的命令行窗口。导航到保存接口文件的位置；在本示例中，接口文件名为 Flurry.cs。您需要运行的行如下所示

```
/Developer/MonoTouch/usr/bin/btouch Flurry.cs
```

其中 Flurry.cs 是 C# 接口文件，/Developer/MonoTouch/usr/bin/btouch 是要运行的 btouch 应用程序的位置。您不会看到确认消息，但如果查看目录，应该会看到名为 Flurry.dll 的 dll。这将是 API 的 Objective-C 绑定程序集。

现在您可以在项目中引用新的 dll 以便在 C# 中针对该库进行编码。除了添加引用外，您还需要将 Flurry 1.4 SDK 中的静态库 libFlurry.a 添加到与项目相同的文件夹中，但无需将其包含到项目中。当向项目添加额外参数时，将使用它。您需要向项目添加的额外参数使 MonoTouch 能够生成项目以允许绑定到第三方库。这些额外参数如下所示：

```
-gcc_flags "-L$(ProjectDir) -lFlurry -ObjC"
```

并且需要将其添加到项目设置的 iPhone 生成部分中。您应该注意，不需要包含库 libFlurry.a 的完整名称。您只需添加一个连字符和小写字母 l，然后直接跟上去掉扩展名并预置 "lib" 的库名。

要针对新的 Objective-C 绑定进行编码，由于命名空间是 MonoTouch.Binding，您可以键入 MonoTouch.Binding.FlurryAPI.StartSession ("YourAPIKey") 以开始在 iPhone 上使用分析。消化所有这些内容的最佳方法是将 API 与真实的 iPhone 项目一起使用。清单 11-18


展示了正在使用的API，下载材料中包含添加到静态库中的项目的额外参数。

#### LISTING 11-18: 在项目中使用创建的Flurry API

![](img/8b5a616556444d23bb432b7d662a9d57_286_0.png)

```
using MonoTouch.Binding;
using MonoTouch.Foundation;
using MonoTouch.UIKit;
...
public override bool FinishedLaunching (UIApplication app,
NSDictionary options)
{
// API Key from ProjectAPIKey.txt
var apiKey = "Your API Key here";
// Call the Flurry API to start the session.
FlurryAPI.StartSession(apiKey);
window.MakeKeyAndVisible ();
return true;
}
```

尽管这展示了如何使用btouch绑定到第三方Objective-C库，但本书仍有许多内容无法涵盖，您可以在MonoTouch网站上找到，http://bit.ly/objc-binding。希望本示例能帮助您开始为MonoTouch转换第三方库。

#### 摘要

允许应用程序相互通信是让原生Apple应用程序之间进行通信、保持一致且直观的用户体验的好方法。允许访问用户的通讯录和音乐收藏可以实现独特的应用体验，并让您的应用程序与用户建立更个人化的联系。

## 12 面向国际受众的本地化

#### 本章内容

- 定义国际化和本地化
- 显示翻译后的文本和图像
- 格式化日期、时间和数字
- 提取文本以供翻译

本地化和国际化听起来相似；然而，它们描述的是多语言软件开发过程的不同部分。

国际化是指编写支持多种语言和显示格式的软件。这通常由软件架构师和开发人员承担，并影响应用程序存储和表示其用户界面及数据的方式。

国际化代码的属性包括：

- 所有显示文本都与代码分开存储，以便于更新。
- 图像、视频、颜色和图标易于更新。
- 列表排序对语言敏感。
- 日期和时间格式（及度量）以及时间计算会考虑当前用户的设置。
- 数字和货币格式（符号、逗号和小数点）对用户来说灵活且合适。
- 度量（温度、重量、距离）可以用不同单位表示。
- 地址、电话号码和政府身份证号码的适当输入和显示。

一旦国际化应用程序已本地化，就可以在许多不同的国家/语言中发布。

本地化是将文本翻译成目标语言、更新图像和其他文化引用的过程。这通常由目标语言区域的翻译人员和/或母语人士执行。本地化的重要方面包括：

- 将文本翻译成目标语言。
- 使用适当的文化引用（颜色、图像、写作风格）。
- 为本地化要求（如税率和适用性）提供参数/指导（假设应用程序的国际化过程使其足够灵活以应对此类本地化业务规则）。

全球化是另一个有时用来描述国际化和本地化的术语。在.NET Framework中，System.Globalization命名空间包含用于创建多语言应用程序的类。

图12-1显示了带有不同语言和区域设置的一些内置应用程序。本章将向您展示如何为您的应用程序实现类似结果，大大扩展您的iPhone OS应用程序的市场！

![](img/8b5a616556444d23bb432b7d662a9d57_289_0.png)

图12-1

> 国际化和本地化这两个术语通常分别缩写为i18n和L10n——数字指的是每个单词首尾字母之间的字符数。

#### 国际化应用程序

要国际化应用程序，您必须能够：

- 检测用户想要查看的语言。
- 检测用户选择的区域设置（也称为语言环境）。
- 根据这些设置显示所有文本、数字、日期、图像、颜色等。
- 接受并验证用户首选语言的输入。

iPhone OS和.NET SDK提供了可协助您完成所有这些任务的框架，只要您构建代码以利用它们即可。本章重点介绍MonoTouch公开/支持的内置iPhone OS国际化和本地化功能，并在相关地方提及.NET System.Globalization类。

#### 更改语言和区域设置

您可以通过“设置” > “通用” > “国际化”屏幕配置iPhone的语言和区域信息。

在iPhone上更改语言会导致操作系统显示主屏幕，所有文本都翻译成所选语言。支持该语言的应用程序也将以该语言显示内容。

> 选择一种语言并不意味着任何特定的区域/语言环境设置。

在iPhone上启用键盘允许输入不同语言（及其对应的字符）。

在iPhone上更改区域格式会影响日期、数字和日历的格式。

在编写使用这些设置的代码之前，图12-2向您展示了如何在模拟器上更改它们（真实设备上存在更多不相关的选项）。在更改语言之前先设置区域格式更容易，因为语言更改会导致操作系统重新加载主屏幕（需要一两秒钟）。

在将手机或模拟器更改为您无法阅读的语言之前，请记住这些选项的位置，否则将它们更改回您的母语可能会很棘手。如果您忘记了，可以随时使用模拟器中的“重置内容和设置”菜单选项。

![](img/8b5a616556444d23bb432b7d662a9d57_291_0.png)

图12-2

您在这些屏幕上所做的选择会影响iPhone原生类和.NET显示内容的方式，两者都使用相同的标准来识别语言和区域。该标准包含两个部分：

- 语言代码：两个字母的ISO 639-1代码是识别语言的首选方法。常见示例包括en表示英语，ja表示日语，es表示西班牙语，fr表示法语，de表示德语。
- 区域代码：两个字符的ISO 3166-1代码，用于识别说某种语言的区域或语言环境（例如，us表示美国，fr表示法国，es表示西班牙）。

这两个值组合起来构成一个语言环境。有时区域代码与语言代码相同，例如fr-FR表示在法国使用的法语，es-ES表示在西班牙使用的西班牙语。相比之下，一些iPhone用户会使用fr-CA（在加拿大使用的法语）或es-US（在美国使用的西班牙语）。英语的常见区域代码包括en-US、en-GB、en-CA、en-AU和en-NZ（分别代表美国、英国、加拿大、澳大利亚和新西兰）。

除了由语言和区域代码定义的语言环境外，还有一些自定义语言环境标记，例如zh-Hans（简体中文脚本）和zh-Hant（繁体中文脚本），它们不与特定区域相关联。

> 前文中的语言环境标识符使用了.NET格式，用短语（-）分隔语言和区域。iPhone OS方法改用下划线（_）。
> 
> 本章同时使用这两种格式，因为一些示例使用调用iPhone框架的MonoTouch方法，而其他示例使用.NET类库（在System.Globalization命名空间中）。
> 
> 两者都遵循语言代码小写、区域代码大写的约定。

#### 显示多种语言

不考虑其他语言构建应用程序的开发人员经常将文本“硬编码”到应用程序中——在iPhone上，文本可能位于常量或变量中，直接分配给UIKit对象

```
var greeting = "Hello world";
MyLabel.Text = "First name";
```

甚至嵌入在定义视图的XIB文件中。图像、音频和视频资源也可能以类似方式“硬编码”。这样的应用程序未经过国际化，因此无法本地化（除非开发人员进入代码并将每个特定于语言的部分替换为另一种语言的等效项）。

国际化过程要求将文本、图像等与代码分离，以便您可以为每个语言环境创建该内容的不同版本。分离内容后，您只需根据用户的语言和语言环境设置加载正确的值即可。

iPhone OS通过以下功能促进国际化：

- 特定语言（.lproj）文件夹：您可以将某些内容（如图像和.strings文件，后者稍后详述）放在这些文件夹中，操作系统在调用以下两种方法时将知道在哪里查找它们。文件夹按其内容的两个字符语言代码命名，例如en.lproj、fr.lproj和es.lproj。
- .strings文件：特殊格式的文本文件，包含单个字符串片段的翻译。每个特定语言文件夹中的默认文件称为Localizable.strings。





- LocalizedString() 方法：从 .strings 文件加载本地化字符串。
- PathForResource() 方法：解析特定语言文件夹中本地化图像或其他文件类型的路径。

图 12-3 显示了特定语言文件夹和 .strings 文件的结构。以下各节描述了它们的工作方式。

.strings 文件格式是一组允许注释的键值对。清单 12-1 显示了“标准”格式的示例——请注意键和值都带有引号，且行以分号结尾。文件中允许使用 C 风格注释，以向翻译人员提供说明或解释，翻译人员应仅编辑加粗的文本。Apple 建议将这些文件保存为 UTF-16 编码（尽管 UTF-8 编码也可用）。

![](img/8b5a616556444d23bb432b7d662a9d57_293_0.png)

### 清单 12-1: .strings 标准文件格式

```
/* comment to aid translation */
/* text to translate (key) = "translation (value)";
/* this text has a newline */
/* text with escaped\nnewline = "translation with escaped\nnewline";
/* this text has quotes */
/* text with escaped \"quotes\" = "translation with escaped \"quotes\"";
/* text with greater-than and less-than */
/* text with angles = "this text has < angle brackets >";
```

.strings 文件也可以使用属性列表 (.plist) 格式，但仍应使用相同的 .strings 文件扩展名。清单 12-2 以属性列表 XML 格式显示了相同的数据——请注意，使用此格式时，不同字符需要进行“转义”：允许使用引号和换行符，但大于号/小于号必须进行 XML 实体编码。此类文件使用 UTF-8 编码保存（如 XML 中指定）。

### 清单 12-2: 使用 XML plist 格式的 strings 文件

```
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN"
"http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
<!-- comment to aid translation -->
<key>text to translate (key)</key>
<string>translation (value)</string>
<key>this text has a newline</key>
<string>this text has escaped
newline</string>
<key>text with escaped quotes</key>
<string>translation with escaped
newline</string>
<!-- this text has quotes -->
<key>text with escaped "quotes"</key>
<string>translation with escaped "quotes"</string>
<!-- this text has greater and less than -->
<key>text with angles</key>
<string>this text has &lt; angle brackets &gt; </string>
</plist>
```

Apple 提供的大多数示例都使用标准格式，但两种格式在 MonoTouch/MonoDevelop 中都能正常工作。使用属性列表编辑器应用程序时，请记住以正确的文件类型（在此例中为 XML）另存为。

> Apple 的 SDK 参考文档明确指出：“在 iPhone OS 中，查找本地化资源时，包接口不会考虑方言或脚本信息；仅考虑语言标识符代码。因此，如果您的项目包含同时带有语言和地区标识符的特定语言项目目录，则会忽略这些目录。”
>
> 这意味着您应仅针对两个字符的语言代码（例如 en、es、fr、ja 等）创建特定语言的目录。虽然 MacOS 支持特定地区的 .lproj 文件夹（例如 fr-CA），但 iPhone OS 不支持。

### 显示翻译后的文本

章节下载中的第一个示例 — Localization01 — 会根据用户设置以不同语言显示一些简单字符串。

首先，向新的 iPhone MonoTouch 项目的 MainWindow 添加两个标签，并添加以下两行代码以设置它们的 Text 属性：

```
LocaleLabel.Text = NSLocale.CurrentLocale.LocaleIdentifier;
LanguageLabel.Text = NSLocale.PreferredLanguages[0];
```

这些方法允许您的代码检索用户设置：

- NSLocale: 提供有关设备当前语言和区域设置信息的类。
- CurrentLocale: 提供用户所选区域的信息。LocaleIdentifier 返回先前讨论的格式的代码，例如 en_US。
- PreferredLanguages: 提供将按顺序搜索的语言代码列表。它是一个双字母语言代码数组，第一个元素反映用户的语言选择。

图 12-4 显示了针对英语、西班牙语和法语设置填充数据的这两个字段。

![](img/8b5a616556444d23bb432b7d662a9d57_295_0.png)

### 图 12-4

现在在视图上放置更多标签和一个分段控件（带有三个分段）。

其次，在 FinishedLoading 中按如下所示使用 LocalizedString 设置显示属性：

```
HelloLabel.Text =
    NSBundle.MainBundle.LocalizedString("Hello", "A greeting");
GoodbyeLabel.Text =
    NSBundle.MainBundle.LocalizedString("Goodbye", "Say bye bye");
Segments.SetTitle(
    NSBundle.MainBundle.LocalizedString("One", "Number one"), 0);
Segments.SetTitle(
    NSBundle.MainBundle.LocalizedString("Two", "Number two"), 1);
Segments.SetTitle(
    NSBundle.MainBundle.LocalizedString("Three", "Number three"), 2);
```

LocalizedString 的参数如下：

- > **key:** 用于在默认 .strings 文件中查找翻译的字符串（同时也用作回退显示值）。此字符串 _不_ 应包含扩展 ASCII 字符，例如带重音的字母（如 é）。
- > **comment:** 描述文本以帮助翻译人员的注释。将此注释存储在使用字符串的代码中很有用。注释不会在应用程序中显示。

该方法的工作原理如下：

- 1. 在特定语言目录的默认 Localizable.strings 文件中查找匹配的键。
- 2. 如果未找到匹配项，则使用传递给 LocalizedString 方法的键作为显示文本。

由于操作系统会在多个位置查找，然后默认使用传递给方法的键字符串，因此在没有任何 .strings 文件的情况下运行应用程序时，它仍然可用。出于此原因，Apple 的开发文档建议始终将可显示文本用作键——如果找不到合适的翻译，至少会显示正确的英语。

LocalizedString 方法还有另外两个重载：

当传递三个参数时，它们是：

- > **key:** 用于在默认 .strings 文件中查找翻译的字符串。
- > **value:** 如果在任何 .strings 文件中未找到翻译，则使用的回退值。使用此重载时，键永远不会显示给用户。此参数允许使用扩展 ASCII（包括带重音的字符，如 é）。
- > table: 允许您指定要使用的不同 .strings 文件，或传递空字符串以指示该项位于默认 Localizable.strings 文件中。您应指定不带 .strings 扩展名的文件名。例如，如果您调用了

```
HelloLabel.Text =
NSBundle.MainBundle.LocalizedString("Hello", "Hi there", "More");
```

操作系统将在 More_strings 而不是 Localizable.strings 中搜索 "Hello" 的翻译，如果未找到任何内容，HelloLabel 将显示 "Hi there"。这使您可以创建多个较小的文件来帮助管理翻译。

当传递四个参数时，它们是：

- > key: 用于在默认 .strings 文件中查找翻译的字符串。
- > value: 如果在任何 .strings 文件中未找到翻译，则使用的回退值。使用此重载时，键永远不会显示给用户。此参数允许使用扩展 ASCII（包括带重音的字符，如 é）。
- > table: 允许您指定要使用的不同 .strings 文件。您应指定不带 .strings 扩展名的文件名。
- > comment: 描述文本以帮助翻译人员的注释。

> 请注意，LocalizedString 的 key 和 table 参数区分大小写。您还应尽可能使用 comment 参数为翻译人员提供上下文，以确保为您的应用程序选择最合适的词语或短语。

为示例提供翻译，请创建特定语言文件夹 es.lproj 和 fr.lproj，然后在每个文件夹中创建一个名为 Localizable.strings 的新文本文件（文件夹结构已在图 12-3 中显示）。按表 12-1 所示为这些字符串提供翻译。

### 表 12-1: 本地化字符串文件

| ES.LPROJ/LOCALIZABLE.STRINGS | FR.LPROJ/LOCALIZABLE.STRINGS |
|---|---|
| "Hello" = "Hola"; | "Hello" = "Bonjour"; |
| "Goodbye" = "Adiós"; | "Goodbye" = "Au revoir"; |
| "OK" = "Sí"; | "OK" = "Oui"; |
| "Cancel" = "Cancelar"; | "Cancel" = "Annuler"; |
| "One" = "Uno"; | "One" = "Un"; |
| "Two" = "Dos"; | "Two" = "Deux"; |
| "Three" = "Tres"; | "Three" = "Trois"; |




图 12-5 显示了应用程序在英语、西班牙语和法语下运行的情况。请注意“Bonjour”已被重新调整大小——元素大小调整是国际化软件的重要部分，因为等效文本所需的空间量可能差异很大。英语中的一个单词（例如“Hello”）可能翻译成另一种语言中更长的单词（例如法语中的“Bonjour”），如果你将 UILabel 的大小调整为刚好适合英语文本，其他语言可能会被重新调整大小甚至截断。没有“魔法规则”可以修复这个问题；你需要意识到文本大小调整问题，并尝试设计视图布局以容纳你打算支持的所有语言。

![](img/8b5a616556444d23bb432b7d662a9d57_297_0.png)

图 12-5

### 翻译按钮

翻译 UIButton 与你预期的略有不同，因为设置按钮 Title 属性的常见方法不如你所期望的那样工作——它只设置按钮一种可能显示状态的文本值。如果你像这样国际化按钮的文本：

```
OKButton.TitleLabel.Text =
    NSBundle.MainBundle.LocalizedString("OK", "Affirmative");
```

翻译最初会显示，但当按钮被触摸/启用/禁用或应用任何其他状态更改时，它会恢复为英语（或基础语言）。

按钮有六种状态（由 UIControlState 枚举定义：Normal、Disabled、Highlighted、Selected、Application 和 Reserved），每种状态都可以有自己的文本。要正确本地化按钮，请使用 SetTitle() 方法，以便所有状态都反映本地化文本：

```
OKButton.SetTitle(
    NSBundle.MainBundle.LocalizedString("OK", "Affirmative button"),
    UIControlState.Normal);
CancelButton.SetTitle(
    NSBundle.MainBundle.LocalizedString("Cancel", "Negative button"),
    UIControlState.Normal);
```

或者，你可以显式设置其他状态的标题，每种状态可能使用不同的文本（但要小心，不要通过这样做让用户界面更加令人困惑）：

```
OKButton.SetTitle(
    NSBundle.MainBundle.LocalizedString(
        "OK", "Affirmative button"),
    UIControlState.Normal);
OKButton.SetTitle(
    NSBundle.MainBundle.LocalizedString(
        "OK", "unavailable"),
    UIControlState.Disabled);
```

图 12-6 显示了带有标签、分段控件和按钮的完整示例。

![](img/8b5a616556444d23bb432b7d662a9d57_298_0.png)

图 12-6

有时你需要显示部分由代码生成的文本（例如，关于有多少封电子邮件到达的消息）。在未国际化的代码中，开发人员通常会编写这样的代码：

```
var message = "You have " + count + " new emails";
```

然而，这既难以本地化，又易用性差。更好的方法是为所有可能的情况提供三个字符串，并在运行时选择正确的消息：

```
var messageN = NSBundle.MainBundle.LocalizedString
    ("You have no new messages.", "no messages");
var message1 = NSBundle.MainBundle.LocalizedString
    ("You have 1 new message.", "1 message");
var messageN = NSBundle.MainBundle.LocalizedString
    ("You have {0} new messages.", "n messages");
// choose the correct message to show, if the last one, apply format
messageN = String.Format (messageN, count);
```

这类消息更容易准确翻译，并在所有语言中提供最佳用户体验。

> 始终优先使用占位符，而不是拼接字符串。
> 如果在 Localizable.strings 文件中包含占位符（例如 {0} 或 {1}），请务必指示翻译人员如何处理它们。请注意，翻译人员可能需要更改占位符在翻译字符串中出现的顺序。

### 显示图像

章节下载中的第二个代码示例——Localization02——展示了如何处理图像。图像通常通过路径加载，因此要国际化图像引用，你需要使用 PathForResource 方法获取本地化图像路径。

在以下示例中，我们创建了三个图像（分别用于英语、西班牙语和法语），并将它们放在相应的语言文件夹（en.lproj、es.lproj、fr.lproj）中，名称均相同：MyImage.jpg。然后我们使用 PathForResource() 方法提供要显示的正确本地化图像的路径。

```
var imageName = NSBundle.MainBundle.PathForResource("MyImage", "*.jpg");
UIImage image = UIImage.FromFile(imageName);
MyImage.Image = image;
```

图 12-7 显示了结果。

![](img/8b5a616556444d23bb432b7d662a9d57_299_0.png)

图 12-7

这种方法的缺点是，你 *必须* 在 *每个* 语言特定目录中提供本地化图像——否则会导致 ArgumentNullException 引用。PathForResource 仅根据语言设置确定正确路径；它不会验证图像是否存在。

如果某个图像仅需要为少数支持的语言进行本地化，你可以考虑将图像的路径作为可本地化字符串；例如，将图像放在 en.lproj 文件夹中，并在 Localizable.strings 中引用其完整路径：

```
/* Path to image that isn't usually localized */
"en.lproj/CommonImage.jpg" = "en.lproj/CommonImage.jpg";
```

然后在代码中这样创建图像：

```
var imageName = NSBundle.MainBundle.LocalizedString
    ("en.lproj/CommonImage.jpg",
     "Path to image that isn't usually localized");
UIImage image = UIImage.FromFile(imageName);
MyImage.Image = image;
```

这意味着对于未为该键赋值的任何语言，都会自动显示英语图像。对于确实需要自定义图像的语言（例如本示例中的日语，将本地化的 CommonImage.jpg 放在 ja.lproj 文件夹中，并将此键值对添加到 ja.lproj/Localizable.strings：

```
/* Path to image that isn't usually localized */
"en.lproj/CommonImage.jpg" = "ja.lproj/CommonImage.jpg";
```

如果在 Localizable.strings 文件中包含图像路径，请务必指示翻译人员如何处理它们，以免他们尝试将字符串作为短语进行翻译。如果你的翻译人员也在翻译并提供更新的图像，请务必事先就正确的尺寸、文件格式、字体、样式和颜色达成一致，以确保翻译后的图像能够无缝融入你的应用程序。

### 本地化应用图标和名称

本地化应用程序图标并非总是必要——由于在 iPhone 上渲染时尺寸较小，图标很少包含文本——但是，你可能仍希望根据用户的语言显示不同的图标。

只需将本地化图标放在相关语言特定目录中，命名为 icon .png。本地化图标已添加到章节下载中的 Localization02 示例中。

应用程序名称通常在 MonoDevelop 项目属性中设置，或在手动添加的 Info.plist 文件中设置（如第 8 章所述）。可以通过将特别命名的 InfoPlist.strings 文件添加到语言特定目录来本地化 Info.plist 文件中的条目。

表 12-2 显示了添加到项目以提供本地化应用程序名称的两个额外文件。

| ES.LPROJ/InfoPlist.strings | FR.LPROJ/InfoPlist.strings |
|---|---|
| *CFBundleDisplayName* = *L10n-es*; | *CFBundleDisplayName* = *L10n-fr*; |

图 12-8 显示了包含 InfoPlist 和图标文件的目录结构，以及本地化图标和应用程序名称的最终结果。iPhone OS 会缓存图标图像，因此在测试过程中切换时如果不总是看到更新的图像，请完全删除应用程序并重新安装。

### 显示“双字节”字符

术语“双字节字符集”常用于指代中文、日文和韩文等文字，因为从历史上看，它们需要两个字节来存储大多数字符，而大多数西方语言只需要一个字节。随着 Unicode 及其各种编码（UTF-8 是最常见的）被广泛接受，“双字节”区别已变得无关紧要——iPhone 支持包括日文、韩文和中文在内的多种复杂文字。

不幸的是，MonoDevelop（版本 2.2）似乎不喜欢编辑包含某些这些字符的 .strings 文件。该

![](img/8b5a616556444d23bb432b7d662a9d57_300_0.png)


解决方案是使用 Xcode —— 图 12-9 显示了 Xcode 代码下载中的 ja.lproj/Localizable.strings 文件以及在 iPhone 模拟器上的输出结果。

![](img/8b5a616556444d23bb432b7d662a9d57_301_0.png)

图 12-9

### 格式化日期、时间、数字和货币

另一个需要根据用户偏好进行自定义的重要事项是用于显示日期、时间和数字的格式。当数据的含义可能因格式而完全不同时，这一点尤其关键；例如，显示为 3/12 的日期在美国表示 3 月 12 日，但在许多其他国家表示 12 月 3 日。

由于 MonoTouch C# 代码通常会使用 .NET Framework 类来处理字符串和日期/时间，因此这些方法需要尊重用户设置的偏好。`System.Globalization` 中的 `CultureInfo` 类是 .NET 中 `NSLocale` 的“等效物”。`CurrentCulture` 和 `CurrentUICulture` 这两个属性告诉我们 .NET Framework 在格式化输出时将使用哪个区域。

代码下载中的第三个示例 — Localization03 — 添加了更多显示标签，以展示本地化格式的工作原理。首先，它使用两个标签来显示当前正在使用的 `CultureInfo` 设置。这些值通常（但不总是）与您之前了解的 `LocaleIdentifier` 相同 — .NET 和 iPhone OS 支持的区域设置集并不相同，这就是它们有时会不同的原因（例如，es-US 可以在 iPhone 上选择，但 .NET 不支持）。

```csharp
MonoCultureLabel.Text =
    System.Globalization.CultureInfo.CurrentCulture.ToString();
MonoCultureLabel.Text =
    System.Globalization.CultureInfo.CurrentUICulture.ToString();
```

在验证 .NET Framework 确实反映了 iPhone 的区域设置后，以下代码行显示了输出区域感知日期和时间的最简单方法：

```csharp
DateLabel.Text = "LongDate" + DateTime.Now.ToLongDateString();
DateLabel2.Text = "ShortDate" + DateTime.Now.ToShortDateString();
DateLabel3.Text = "LongTime " + DateTime.Now.ToLongTimeString();
DateLabel4.Text = "ShortTime " + DateTime.Now.ToShortTimeString();
```

许多未经国际化的应用程序使用自定义格式字符串来实现特定输出（例如 `ToString("dd-MMM-yyyy")`，其输出为 03-Mar-2010）。尽管该输出在英语中可能很理想，但可能无法满足其他语言用户的期望。使用区域感知的内置格式是实现所有用户都能理解的用户界面的最佳方式。

同样的考虑也适用于显示货币和数字。未经国际化的代码可能使用 "$" + someValue 来显示价格，但许多国家有不同的货币符号，在某些地方，习惯将符号放在价格末尾（而不是前面）。小数点和千位分隔符在不同文化中也有所不同 — 例如，有时小数点是逗号，分隔符是空格。以下两行代码展示了显示货币和格式化数字的语法：

```csharp
NumberLabel.Text = "Currency " + String.Format("{0:c}", 5432.11);
NumberLabel2.Text = "Thousands " + String.Format("{0:n}", 123456789.01);
```

这些示例的本地化输出如图 12-10 所示。

> 显示不同货币时，请记住，由您的代码负责执行任何转换，以确保显示正确的金额。

![](img/8b5a616556444d23bb432b7d662a9d57_302_0.png)

图 12-10

### 管理实际应用程序中的 LOCALIZABLE.STRINGS

在类似于章节下载中的示例应用程序中，您只会发现少量对 LocalizedString 的调用，这使得使用所有已用密钥保持 Localizable.strings 文件的最新状态相对容易。

然而，在大型应用程序中，跟踪所有需要翻译的字符串会更加困难，因为对 LocalizedString 的调用会分布在整个代码库中。每次添加、删除或更改可本地化字符串时，都需要记住更新 .strings 文件以反映代码中的更改。提取所有密钥和注释以创建要发送翻译的基础 .strings 文件可能会变成一项非常耗时的手动任务。

#### genstrings

为了帮助 Objective-C 程序员从代码中提取所有可本地化字符串，Apple 提供了一个名为 genstrings 的工具。开发人员使用 genstrings 来解析源代码，查找对 LocalizedString 方法的调用，提取参数并创建要翻译的 Localizable.strings 文件（或多个文件）。

不幸的是，genstrings 工具只能解析 C、Objective-C 和 Java 代码，因此无法与 MonoTouch 一起使用。

#### ngenstrings

本章下载中包含一个名为 ngenstrings 的项目，它执行与 Apple 工具相同的功能，但针对 MonoTouch 项目。它的工作方式略有不同 — 它不是解析源代码，而是解析由 MonoDevelop 编译的 .NET 程序集 — 但输出是相同的：您可以翻译然后包含在应用程序中的 .strings 文件。

ngenstrings 不仅从代码中提取密钥和默认值，还提取每个 LocalizedString() 方法重载中包含的任何注释。这有助于翻译人员了解每段文本的上下文（假设您的注释写得好），并最终提高其翻译质量，从而提升本地化应用程序的质量。

#### 使用 ngenstrings

在章节下载中找到 ngenstrings.exe 和 lib.dll，并将其保存到 Mac 的应用程序文件夹中。然后，您可以按照以下步骤从国际化应用程序自动生成 .strings 文件：

- 1. 在调试模式下为 iPhone 模拟器编译您的应用程序。（发布模式也可以，但步骤 3 中指定的文件夹会不同。）
- 2. 使用 MonoDevelop 上下文菜单查找应用程序文件的位置，如图 12-11 所示。该目录将包含一个 /bin/ 文件夹；.NET 程序集位于 /bin/iPhoneSimulator/Debug/。

![](img/8b5a616556444d23bb432b7d662a9d57_303_0.png)

图 12-11

- 3. 将 .NET 程序集复制到保存 ngenstrings.exe 的应用程序文件夹中。
- 4. 从实用工具文件夹打开 macOS 终端应用程序（图标如图 12-12 所示）。

![](img/8b5a616556444d23bb432b7d662a9d57_304_0.png)

图 12-12

- 5. 在终端应用程序中导航到 ngenstrings 应用程序文件夹。
- 6. 使用 Mono 执行 ngenstrings，将您的 .NET 程序集作为参数传递，如下所示：

```
mono ngenstrings.exe <yourapplication>.exe
```

或使用本章中的示例：

```
mono ngenstrings.exe Localization03.exe
```

终端输出将类似于图 12-13（每个字符串在处理时都会写入终端），生成的 Localizable.strings 文件如图 12-14 所示。

![](img/8b5a616556444d23bb432b7d662a9d57_304_1.png)

图 12-13

![](img/8b5a616556444d23bb432b7d662a9d57_304_2.png)

图 12-14

然后，您可以为希望支持的每种语言将 .strings 文件提供给翻译人员。当他们提供完成的翻译时，只需将文件放在 MonoDevelop 项目中的正确 .lproj 文件夹内，然后重新生成应用程序即可。

.strings 文件的内容按密钥字母顺序排序，因此您可以使用文件比较工具轻松查看随时间的变化、添加和删除。

#### ngenstrings 的局限性

ngenstrings 的工作原理是检查已编译的代码中对 LocalizedString 方法的调用，然后从方法中提取参数以构建 .strings 输出文件。

因此，您应始终将实际字符串嵌入方法调用中，如下所示：

```
NSBundle.MainBundle.LocalizedString ("First name:*", "Label for firstname");
NSBundle.MainBundle.LocalizedString ("*Greeting,*Hi {0}.*");
NSBundle.MainBundle.LocalizedString ("One,*1,*Nums",*The number one");
```

您不应将变量传递给此方法，因为 ngenstrings 工具无法解析它们。以下本地化字符串将无法成功提取：

```
var key = "Firstname";
var product = "iPad";
NSBundle.MainBundle.LocalizedString (key,"Label for firstname");
NSBundle.MainBundle.LocalizedString ("*Product,*The * + product,*");
```

Apple 的 genstrings 工具也有同样的限制。

> ngenstrings 是一个使用 C# 和 Mono 编写的开源工具。您可以自由修改下载中提供的源代码，或从 http://github.com/conceptdev/ngenstrings 在线获取最新版本。

### 摘要

App Store 在 70 多个国家/地区提供，这意味着针对本地语言的应用程序拥有巨大的市场。如果您从一开始就花时间对代码进行国际化 — 使用 .strings 文件，并使用 MainBundle 上的方法检索文本和图像 — 翻译人员将其本地化会容易得多。

您还了解了开源工具 ngenstrings，它可以帮助您管理本地化字符串，无论项目的大小和所需的翻译量如何。

发布经过精心本地化格式并使用符合文化习惯的图像和概念的翻译应用程序，将使您获得最大的成功机会。理想情况下，外语用户将无法将您的本地化应用程序与专门为其市场创建的应用程序区分开来。在大量语言中实现这种熟悉程度可能很困难，但使用 MonoTouch 的 iPhone 为您提供了实现此目标所需的工具。





## 为 iPad 编程

#### 本章内容

- iPad 简史
- 了解 iPad 与 iPhone 的区别
- 使用一些新控件
- 构建通用应用程序

2010 年 1 月 27 日，Apple 宣布了备受期待的运行 iPhone OS 的 iPad 平板电脑，并于 4 月 3 日开始发售。iPad 处于笔记本电脑和手机之间的类别。它是 Apple 推出的第一款运行 iPhone 操作系统的大屏幕设备，屏幕面积大约是 iPhone 和 iPod Touch 的四倍。

在本章中，你将了解该设备的功能，可以在 iPad 特定应用程序中使用的新 API 和控件，以及如何构建同时在 iPad 和 iPhone 设备上运行的应用程序。

#### iPad 设备

iPad 是一款运行 iPhone 操作系统的平板电脑。它配备 9.7 英寸 LED 背光多点触控显示屏，由 Apple 设计的 1 吉赫兹 ARM 处理器（称为 A4）提供动力。通过 30 针标准 iPhone 连接器、Bluetooth 2.1 支持和 802.11n Wi-Fi 网络支持连接。单独的型号增加了对 3G 网络连接的支持。图 13-1 展示了 iPad 与 iPhone 并排的情况，演示了屏幕和屏幕键盘尺寸的差异。

![](img/8b5a616556444d23bb432b7d662a9d57_307_0.png)

图 13-1

iPad 最大的变化是其 1024x768 的屏幕分辨率。这比 iPhone 和 iPod Touch 的 480x320 屏幕分辨率有所提升。开发者面临的问题是：“我该如何利用额外的屏幕空间？”对于游戏应用程序，策略很可能涉及在应用程序中提供更多视觉细节、向用户展示更多控件，以及在游戏中提供更多状态信息。对于生产力应用程序，你可以利用一些新控件和 API。

iPad 为 iPhone OS 平台带来了多种新的硬件和用户界面功能，例如：

- 分割视图允许两个自定义视图并排显示。这些可以与主从视图和基于导航的界面一起使用。
- 弹出视图允许以临时方式在现有视图之上显示数据。弹出视图对菜单和调色板很有用。
- 模态显示的视图可用新的演示样式。
- 工具栏现在可以放置在视图的顶部和底部，并且由于屏幕尺寸增大，可以包含更多信息。
- 手势识别现在是 UIKit 框架的一部分，使你可以轻松在应用程序中支持捏合、平移、点击、旋转和长按。
- 现在支持自定义输入视图。当视图成为第一响应者时（如屏幕键盘所示），自定义输入视图会从屏幕底部滑上来。以前，文本字段和文本视图仅支持键盘作为输入视图，但在 iPad 上，你可以提供自己的自定义输入方法。
- 还提供自定义输入辅助视图。输入辅助视图是附加到输入视图顶部的视图（例如在 Safari 中在 Web 表单上输入数据时附加到键盘的“上一个”和“下一个”按钮）。当对象成为第一响应者时，它会随输入视图一起滑入。这允许你在虚拟键盘顶部添加自定义工具栏。
- 现在支持文本显示和输入：
  - Core Text 框架中添加了复杂的文本显示和布局。
  - UIKit 框架包括增强功能，以支持自定义视图、用于拼写检查的新 UITextChecker 类，以及编辑菜单中新自定义命令的支持。
- 可以检测外部显示器和投影仪，并可以在第二屏幕上显示内容。
- 提供对文件和文档的支持。这是生产力风格应用程序所需要的。
- UIKit 框架已增强，以支持从应用程序创建 PDF 内容。

#### 什么构成 iPad 应用程序？

iPhone OS 应用程序通过 `Info.plist` 配置文件中的 `UIDeviceFamily` 条目将自身标识为 iPad 应用程序。数字“1”表示 iPhone/iPod Touch 支持，数字“2”表示 iPad 支持，提供两者意味着应用程序在所有 iPhone OS 设备上运行。

```xml
<key>UIDeviceFamily</key>
<array>
    <string>1</string>
    <string>2</string>
</array>
```

在 MonoTouch 中创建 iPad 应用程序时，此文件和条目会自动为你创建。你可以通过项目选项选择支持 iPhone、iPad 或两者，如图 13-2 所示，`Info.plist` 条目会自动调整。除非另有说明，本章下载中的示例均仅针对 iPad。

![](img/8b5a616556444d23bb432b7d662a9d57_308_0.png)

如果在编写良好的现有 iPhone 应用程序（已具有灵活的用户界面布局）中更改此设置，它应该在无需进一步更改的情况下以全 iPad 分辨率运行。此配置条目是 iPhone 和 iPad 应用程序之间最小的可能差异。

当然，你希望你的 iPad 应用程序针对设备进行优化——本章的其余部分将向你展示如何做到这一点。

#### 设备方向支持

*iPad 人机界面指南*的一个重要功能是，所有 iPad 应用程序必须在任何设备方向下运行。虽然一些 iPhone 应用程序已经支持竖屏和横屏方向（内置应用程序如 Mail 和 Safari 是很好的示例），但它们也仅支持三种视图：竖屏、横向右和横向左。为了符合 Apple 的指南，iPad 应用程序还应支持倒置竖屏位置。

当你的应用程序旋转时，你必须确保你的视图会适当调整大小，这取决于你如何构建用户界面，可能简单也可能复杂。在开发 iPhone 应用程序时，你通常可以直接创建和使用 `UIViewController` 对象；但是，要为 iPad 应用程序重写自动旋转行为，你始终需要创建子类，如清单 13-1 所示。

```
LISTING 13-1: Overriding ShouldAutorotateToInterfaceOrientation (iPad01\MyViewController.cs)

[Register("MyViewController")]
public class MyViewController : UIViewController
{
    public MyViewController () { }

    public override bool ShouldAutorotateToInterfaceOrientation
        (UIInterfaceOrientation toInterfaceOrientation)
    {
        return true;
    }
}
```

要查看此效果，你需要在此 `UIViewController` 上放置一些控件并将其添加到窗口中。对于每个控件，你需要设置 `AutoresizingMask` 属性，以指示设备旋转时控件的形状和位置应如何更改。清单 13-2 包含两个自动调整大小的示例：

- 一个具有灵活左、上、右和下边距的 `UITextView`。这意味着控件保持相同的高度和宽度，但位置会按其在窗口中的原始位置比例变化。
- 一个具有灵活高度和宽度的 `UIScrollView`，这意味着边距是“固定”的，并且无论方向如何，都将保持“锚定”在窗口边缘。

```
LISTING 13-2: FinishedLaunching (iPad01\Main.cs)

text = new UITextView();
text.Text = "Golden Gate Bridge,\nSan Francisco";
text.Font = UIFont.FromName("Helvetica", 36f);
text.Frame = new System.Drawing.RectangleF(200, 40, 400, 100);
text.AutoresizingMask = UIViewAutoresizing.FlexibleLeftMargin
    | UIViewAutoresizing.FlexibleTopMargin
    | UIViewAutoresizing.FlexibleRightMargin
    | UIViewAutoresizing.FlexibleBottomMargin;
text.ScrollEnabled = false;
text.Editable = false;
// create image
UIImage image = UIImage.FromFile("GoldenGate.jpg");
UIImageView imageView = new UIImageView(image);
// assign image to image view
imageView.Image = new UIImageView(image);
// assign to scrollview
customScrollView = new UIScrollView(this.window.Bounds);
customScrollView.AutoresizingMask = UIViewAutoresizing.FlexibleHeight
| UIViewAutoresizing.FlexibleWidth;
customScrollView.AddSubview(imageView);
customScrollView.ContentSize = imageView.Frame.Size;
customScrollView.ViewForZoomingInScrollView = delegate (UIScrollView sender)
{
    return imageView;
});
customViewController = new MyViewController();
customViewController.Add(customScrollView);
customViewController.Title(text);
window.AddSubview (customViewController.View);
```

图 13-3 显示图像和文本旋转并重新居中以匹配设备方向。

![](img/8b5a616556444d23bb432b7d662a9d57_310_0.png)

图 13-3

你可以使用任何组合的 `UIViewAutoresizing` 值来创建所需的布局行为，如果这不能提供足够的控制，你可以订阅方向变更事件的通知，并编写自定义代码手动调整大小和重新布局你的类。





> 你的 FinishedLaunching 代码不应在构建原始布局之前尝试确定设备的方向。相反，你应该为单一方向构建用户界面（无论是在代码中还是在 MainWindow.xib 文件中）——一旦应用程序加载完成，操作系统就会通知你的应用设备当前的方向，并在首次显示前适当地更改布局。

### 启动图片

既然你的应用程序支持所有可用方向，你应该确保启动图片同样适应屏幕。图片应填满屏幕，顶部留出 20 像素给状态栏。

提供此支持需要两个要素：首先，使用 Info.plist 文件告知操作系统你的应用程序支持哪些方向，然后向项目中添加专门命名的图片，以便为每个方向显示。

你的 Info.plist 文件应包含以下键和值数组：

```
<key>UISupportedInterfaceOrientations</key>
<array>
    <string>UIInterfaceOrientationPortrait</string>
    <string>UIInterfaceOrientationLandscapeLeft</string>
    <string>UIInterfaceOrientationLandscapeRight</string>
    <string>UIInterfaceOrientationPortraitUpsideDown</string>
</array>
```

你的 MonoDevelop 项目应包含表 13-1 中描述的专门命名的图片（其生成操作设置为 Content）。

### 表 13-1：特定方向的启动图片

| 键 | 描述 |
|---|---|
| Default.png | iPhone OS 在 iPad 发布之前用于标识启动图片的文件名。你不应为 iPad 应用程序使用此文件名，但如果你构建了同时在两种设备上运行的通用应用程序，应提供一个 320x460 像素的图片；此图片将在 iPhone 和 iPod Touch 上使用。对于 iPad 应用程序，你应至少提供两张图片：Default-Portrait.png 和 Default-Landscape.png，如下文所述。 |
| Default-Portrait.png | 当设备垂直放置时（即主页按钮在顶部或底部）显示的 768x1004 像素图片，除非也提供了 Default-PortraitUpsideDown.png，在这种情况下，当主页按钮在顶部时将使用该图片。 |
| Default-PortraitUpsideDown.png | 当设备倒置时（即主页按钮在顶部）显示的 768x1004 像素图片。此图片取代也提供的 Default-Portrait.png，并在主页按钮在顶部时使用。 |
| Default-Landscape.png | 当设备横放在任一侧时显示的 1024x748 像素图片。你可以选择仅提供这一张图片，或根据主页按钮在设备左侧还是右侧来创建以下两张图片。 |
| Default-LandscapeLeft.png | 取代 Default-Landscape.png 的 1024x748 像素图片。 |
| Default-LandscapeRight.png | 取代 Default-Landscape.png 的 1024x748 像素图片。 |

章节下载中的示例 iPad02 使用特定方向的文件名来演示这些图片的工作原理。图 13-4 展示了使用 Default-Portrait.png 和 Default-Landscape.png 图片的四种可能方向中的两种。

![](img/8b5a616556444d23bb432b7d662a9d57_312_0.png)

#### 图 13-4

### 新 iPad 功能

除了第 3 章和第 4 章介绍的控件之外，iPad 还支持一些新的用户界面控件，这些控件利用更大的屏幕和“任意方向”用户界面。图 13-5 展示了 iPad 邮件应用程序使用新的方向感知分割视图控件。在 iPhone 上，你必须在收件箱和消息之间来回切换；然而，iPad 允许你在横向模式下并排查看两者，而在纵向模式下，收件箱可通过新的弹出视图控件使用。

![](img/8b5a616556444d23bb432b7d662a9d57_313_0.png)

#### 图 13-5

### 使用 UISplitViewController

分割视图管理另外两个视图控制器，并根据设备的方向显示其中一个或两个。在横向模式下，第一个视图具有固定宽度 320 像素（即 iPhone 屏幕的宽度），第二个视图占据其余显示区域。在纵向模式下，宽 320 像素的视图默认隐藏，但可通过弹出控件访问。

要使用 UISplitViewController 类，你只需告诉它要使用哪些视图控制器；然后它会检测设备的方向，并根据需要显示或隐藏第一个视图。清单 13-3 展示了设置分割视图是多么简单（UISplitViewController 在 Interface Builder 中被拖放到窗口上，并为其他控件创建了出口）。

另外两个视图控制器的唯一要求是它们支持任何方向，如清单 13-1 所示。

### 清单 13-3：创建分割视图 (iPad03/Main.cs)

```
public override void FinishedLaunching (UIApplication app, NSDictionary options)
{
    DetailViewController = new MyDetailViewController ();
    MasterViewController = new MyMasterViewController (this);
    SplitViewController = new UISplitViewController ();
    SplitViewController.ViewControllers = new UIViewController[]
    {
        new UINavigationController (MasterViewController, DetailViewController);
    };
    window.AddSubview (SplitViewController.View);
    window.MakeKeyAndVisible ();
    return true;
}
```

你可以在章节下载的 iPad03 文件 MyMasterViewController.cs 和 MyDetailViewController.cs 中找到这两个视图控制器的完整代码。两者都没有包含任何新内容：详细视图控制器使用清单 13-1 和 13-2 中的代码合并为一个类，而主视图控制器包含第 6 章介绍的简单 UITableView。

该示例如图 13-6 所示，表格在横向模式下显示但在纵向模式下隐藏。请注意，在纵向模式下，目前无法访问包含照片列表的弹出窗口。

![](img/8b5a616556444d23bb432b7d662a9d57_314_0.png)

#### 图 13-6

虽然默认未实现，但建议在第一个视图控制器隐藏时（在纵向模式下），在剩余视图上提供一个按钮，以在弹出窗口中显示隐藏的视图控制器（例如，如图 13-4 所示的邮件应用程序）。

代码下载中的示例 iPad4 展示了如何实现该按钮并利用自动弹出窗口支持。

- 1. 首先，你必须向包含滚动图片的视图添加一个工具栏（也可以使用导航栏），以便有地方放置按钮。
- 2. 其次，你必须实现并分配一个 UISplitViewControllerDelegate 来管理按钮的显示和隐藏。将此行代码放在 FinishedLaunching 方法中，然后实现委托。
- SplitViewController.Delegate = new MySplitViewDelegate(this);

清单 13-4 展示了如何实现委托类。要使其工作，你不需要知道任何关于 UIPopover 控件的信息；只需将传递到 WillHideViewController 方法的按钮放在工具栏上，其他一切都会自动连接。

### 清单 13-4：UISplitViewDelegate (iPad04\Main.cs)

```
class MySplitViewDelegate : UISplitViewControllerDelegate
{
    AppDelegate appd;
    public MySplitViewDelegate(AppDelegate app)
    {
        appd = app; // passed in so we can access the toolbar
    }
    public override void WillHideViewController (UISplitViewController svc,
        UIViewController aViewController,
        UIBarButtonItem barButtonItem,
        UIPopoverController pc)
    {
        // show the button when the view is otherwise hidden
        appd.Toolbar.SetItems (new UIBarButtonItem[] {barButtonItem},false);
    }
    public override void WillShowViewController (UISplitViewController svc,
        UIViewController aViewController,
        UIBarButtonItem button)
    {
        // remove ALL buttons with empty array when the view is being shown
        // you could use the passed in one to remove from array
        appd.Toolbar.SetItems(new UIBarButtonItem[0],false);
    }
}
```

图 13-7 展示了 UISplitView 的实际效果：在横向方向下，工具栏为空，表格和图片均可见。在纵向模式下，表格视图被隐藏，并通过添加到工具栏的按钮访问（弹出窗口默认高度为 1100 像素，刚好填满屏幕）。

你可以通过在分割视图委托类上实现 WillPresentViewController 方法来获得对弹出窗口的更多控制。在清单 13-5 中，该方法用于设置弹出窗口的大小


将弹出窗口设置为 140 像素高。但是，在视图在弹出窗口中显示之前，你可以执行任何其他所需的操作。

![](img/8b5a616556444d23bb432b7d662a9d57_316_0.png)

#### 图 13-7

#### 清单 13-5: UISplitViewDelegate (iPad05/Main.cs)

```csharp
class MySplitViewDelegate : UISplitViewControllerDelegate
{
    AppDelegate appd;
    public MySplitViewDelegate(AppDelegate app)
    {
        appd = app;
    }
    // ...WillHideViewController implementation...
    // ...WillShowViewController implementation...
    public override void WillPresentViewController (
        UISplitViewController svc,
        UIViewController pc)
    {
        // Set the size, otherwise it defaults to 320x110;
        pc.SetPopoverContentSize(new System.Drawing.SizeF(320, 140));
    }
}
```

### 创建自定义 UIPopover

UISplitViewController 会自动为其一个视图创建弹出窗口，但 UIPopover 控件在 iPad 的内置应用程序中用于各种其他目的（其中一些在图 13-8 中显示）：

- 当触摸对象时显示弹出窗口，以显示屏幕上某个项目的信息（类似于地图应用中的注释）
- 显示可对特定对象执行的操作（类似于上下文相关菜单）
- 充当输入助手（例如联系人应用中的生日字段，它在 UIPopover 中显示 UIDatePicker）

![](img/8b5a616556444d23bb432b7d662a9d57_317_0.png)

#### 图 13-8

iPad05 章节示例在工具栏中添加了一个按钮，用于显示自定义弹出窗口。清单 13-5 演示了如何创建按钮、将其添加到工具栏，以及分配一个显示弹出窗口的委托（稍后定义）。该委托将弹出窗口分配给 AppDelegate 类上的一个公共字段，声明如下：

```csharp
public UIPopoverController CustomPopover;
```

以便其他代码可以引用它（例如，用于关闭它）。

清单 13-6 中的高亮代码的工作原理如下：

- 创建一个要在弹出窗口中显示的 UIViewController 实例。此视图控制器可以简单到只包含几个按钮（例如邮件回复/转发弹出窗口），也可以包含复杂的 UINavigationController 层次结构（例如邮件收件箱）。
- 创建一个 UIPopoverController 实例，传入要显示的视图控制器。
- 调用 PresentFromBarButtonItem 方法，传入按钮和方向，以便弹出窗口知道在哪里绘制自身。通常应将方向保留为 Any，并让弹出窗口自行决定如何最佳呈现。

#### 清单 13-6: Creating a popover (iPad05/Main.cs)

```csharp
barButton = new UIBarButtonItem();
barButton.Title = "Popover";
barButton.Style = UIBarButtonItemStyle.Bordered;
barButton.Clicked += delegate(object sender, EventArgs e)
{
    MyCustomPopoverViewController content =
        new MyCustomPopoverViewController(this);
    CustomPopover = new UIPopoverController(content);
    CustomPopover.PresentFromBarButtonItem(
        (UIBarButtonItem)sender,
        UIBarButtonArrowDirection.Any, true);
};
ToolBarItems = new UIBarButtonItem[] { barButton };
customToolbar.Items = ToolBarItems;
```

清单 13-7 显示了弹出窗口视图控制器的实现。在大多数方面，它是一个常规视图控制器——在此示例中包含三个按钮——但设置了 ContentSizeForViewInPopover 属性以控制弹出窗口的大小。按钮引用 AppDelegate 上的 customPopover 字段来调用 Dismiss() 方法并隐藏弹出窗口。

#### 清单 13-7: iPad05\MyCustomPopoverViewController.cs

```csharp
[Register("MyCustomPopoverViewController")]
public partial class MyCustomPopoverViewController : UIViewController
{
    AppDelegate appd;
    public MyCustomPopoverViewController(AppDelegate app)
    {
        appd = app;
    }
    readonly UIButton button1 = UIButton.FromType(UIButtonType.RoundedRect);
    readonly UIButton button2 = UIButton.FromType(UIButtonType.RoundedRect);
    readonly UIButton button3 = UIButton.FromType(UIButtonType.RoundedRect);
    public override void ViewDidLoad()
    {
        ContentSizeForViewInPopover = new SizeF(320, 110);
        button1.SetTitle("PageSheet", UIControlState.Normal);
        button1.Frame = new RectangleF(10, 10, 144, 40);
        button1.TouchUpInside += delegate
        {
            Console.WriteLine("Button1 touched");
            appd.CustomPopover.Dismiss(true);
        };
        // ... repeat for two more buttons, button2 and button3...
        View.AddSubview(button1);
        View.AddSubview(button2);
        View.AddSubview(button3);
    }
}
```

请注意，如果保持弹出窗口打开是合理的（例如，用户正在输入多个数据片段或可以在弹出窗口中做出多个选择），则您的代码不必关闭弹出窗口。如果用户触摸弹出窗口外部，它会自动关闭。图 13-9 显示了弹出窗口在屏幕上的外观。

![](img/8b5a616556444d23bb432b7d662a9d57_319_0.png)

弹出窗口还可以由 UIBarButtonItem 以外的其他控件触发（例如，响应点击图像或其他视图）。您不会调用 UIPopover.PresentFromBarButtonItem() 方法，而是会调用 PresentFromRect，并传入以下参数：

- rect: 弹出窗口将在其中起源的视图中的 RectangleF 区域
- view: 包含指定 rect 的视图
- arrowDirections: 弹出窗口可用于显示自身的箭头方向
- animated: 是否对弹出窗口的显示进行动画处理，还是立即显示

### 显示模态视图

在早期版本的 iPhone OS 中，模态视图占据窗口的整个可见区域。UIViewController 现在具有一个 ModalPresentationStyle 属性，允许您选择是填充整个屏幕还是仅填充部分屏幕。显示模态视图时，底层视图的可见部分会变暗。表 13-2 列出了可用样式。

#### 表 13-2: ModalPresentationStyle 选项

| 样式 | 描述 |
| --- | --- |
| PageSheet | 纵向的完整高度和宽度（因此在纵向模式下显示为全屏，但在横向模式下，背景视图在两侧可见） |
| FormSheet | 小型居中视图 |
| FullScreen | 全屏（与早期 iPhone OS 版本相同） |
| CurrentContext | 继承父视图控制器使用的相同样式 |

您还可以从四种不同的动画样式中选择，用于显示模态视图，如表 13-3 所示。

#### 表 13-3: ModalTransitionStyle 选项

| 样式 | 描述 |
| --- | --- |
| CoverVertical | 从屏幕底部滑上，完成后再滑回下方。 |
| FlipHorizontal | 水平从右向左翻转，以在前一个视图的“背面”显示模态视图。完成后动画会反转。 |
| CrossDissolve | 旧视图淡出，同时模态视图淡入。 |
| PartialCurl | 当前视图的一个角卷起，以揭示下方的模态视图。仅当父视图控制器为全屏时才能使用此转换，并且使用此样式时不能显示任何其他模态视图。 |

清单 13-8 包含两个新方法，供您的 AppDelegate 使用，以使用不同的转换样式显示和隐藏模态视图，使用 UIViewController 上的 PresentModalViewController() 和 DismissModalViewController() 方法。

#### 清单 13-8: Showing a modal view (iPadOS5/Main.cs)

```csharp
public void ShowModal(int buttonId)
{
    switch (buttonId)
    {
        case 1:
            modalView = new MyModalViewController(this, "PageSheet", 0);
            modalView.ModalTransitionStyle = UIModalTransitionStyle.CrossDissolve;
            modalView.ModalPresentationStyle = UIModalPresentationStyle.PageSheet;
            break;
        case 2:
            modalView = new MyModalViewController(this, "FormSheet", 0);
            modalView.ModalTransitionStyle = UIModalTransitionStyle.CoverVertical;
            modalView.ModalPresentationStyle = UIModalPresentationStyle.FormSheet;
            break;
        case 3:
            modalView = new MyModalViewController(this, "FullScreen", 500);
            modalView.ModalTransitionStyle = UIModalTransitionStyle.PartialCurl;
            modalView.ModalPresentationStyle = UIModalPresentationStyle.FullScreen;
            break;
    }

    this.SplitViewController.PresentModalViewController(modalView, true);
}

public void HideModal()
{
    this.SplitViewController.DismissModalViewControllerAnimated(true);
}
```

然后将以下行添加到每个按钮 TouchUpInside 委托中（在清单 13-6 中）以测试每种模态样式：

```csharp
_appd.ShowModal(1); // or 2 or 3
```

图 13-10 显示了生成的 PageSheet、FormSheet 和 FullScreen 模态呈现样式。

![](img/8b5a616556444d23bb432b7d662a9d57_321_0.png)

### 识别手势

触摸手势是 iPhone 和 iPad 用户界面的重要组成部分；但是，早期版本的 iPhone OS 需要进行一些编程才能响应手势。iPhone OS 3.2 引入了表 13-4 中显示的六种手势，以简化响应这类用户交互所需的代码。




| CLASS | GESTURE |
|---|---|
| UITapGestureRecognizer | 点按可配置次数 |
| UIPinchGestureRecognizer | 将手指捏在一起或分开（用于缩放） |
| UIPanGestureRecognizer | 通过将手指拖过屏幕进行平移 |
| UISwipeGestureRecognizer | 向任何方向滑动 |
| UIRotationGestureRecognizer | 使用向相反方向移动的手指进行旋转 |
| UILongPressGestureRecognizer | 按住手指 |

清单 13-9 演示了如何使用 UITapGestureRecognizer 来检测并响应双击。重要代码行如下：

- 创建 UITapGestureRecognizer 的实例以监视此类手势。
- 将 NumberOfTapsRequired 属性设置为 2 以检测双击。您也可以选择响应“三击”或“四击”。
- 调用 AddTarget() 方法，告知识别器在检测到手势时调用哪个方法。通常您会将其指定为类，并创建一个新的 Selector 来指示要调用的方法。
- 使用 AddGestureRecognizer() 方法将手势识别器“注册”到您希望可双击的 UIView 上。请注意，UIImageView 还需要 UserInteractionEnabled=true。
- 声明处理双击的方法，并使用传递给 AddTarget() 的相同 Selector 字符串，通过导出属性对其进行标记。（只要导出字符串和选择器字符串匹配，C# 方法名并不重要。）
- 在该方法中，您可以从 UIGestureRecognizer sender 捕获双击事件的详细信息，例如点击发生的位置。您必须传入希望坐标相对于的 UIView——在大多数情况下，这将是检测到事件的视图（在示例代码中为 UIImageView）。然后，您的代码可以使用这些坐标来响应双击。

```
LISTING 13-9: DoubleTap Gesture (iPad06/MyViewController.cs)
[Register("MyViewController")]
public class MyViewController : UIViewController
{
    AppDelegate app;
    UIImage image;
    public MyViewController (AppDelegate app)
```

### LISTING 13-9（续）

```
{
    appDelegate = app;
    image = UIImage.FromFile("GoldenGate.jpg");
    appDelegate.Image = image;
    appDelegate.Image.UserInteractionEnabled = true;

    UITapGestureRecognizer doubletap = new UITapGestureRecognizer();
    doubletap.NumberOfTapsRequired = 2;
    doubletap.AddTarget(this,
    new ObjCRuntime.Selector("DoubleTapSelector"));
    appDelegate.Image.AddGestureRecognizer(doubletap);
}

[Export("DoubleTapSelector")]
public void DoubleTap (UIGestureRecognizer sender)
{
    var locInView = sender.LocationInView(sender.View);
    appDelegate.Text += "\n[DoubleTap] " + sender.State +
    " Location: " + locInView.X + ", " + locInView.Y;
}

public override bool ShouldAutorotateToInterfaceOrientation
(UIInterfaceOrientation toInterfaceOrientation)
{
    return true;
}
}
```

当您在图像中的任何位置双击时，DoubleTap() 方法会被调用一次，且坐标将添加到滚动文本区域。这称为 *离散手势*。UILongPressGestureRecognizer 也表示一种离散手势，它只向 Selector 生成一条消息。

类似的代码可用于响应其他手势，例如捏合和平移。清单 13-10 和 13-11 分别展示了如何响应捏合和平移。UITapGestureRecognizer 与 UIPinchGestureRecognizer 和 UIPanGestureRecognizer 之间存在一个非常重要的区别：后者这些手势是随时间进行的，在手势进行过程中会向 Selector 发送多个操作消息。这些称为 *连续手势*，它们需要更复杂的 Selector 代码来检查 state 属性，以帮助决定如何处理每条消息，并检测手势何时完成（无论成功还是失败）。

### LISTING 13-10：捏合手势（iPad06/MyViewController.cs）

```
public Initialize ()
{
    // ... image setup code ...
    UIPinchGestureRecognizer pinch = new UIPinchGestureRecognizer();
    pinch.AddTarget(this, new MonoTouch.ObjCRuntime.Selector("PinchSelector"));
    appDelegate.Image.AddGestureRecognizer(pinch);
}

[Export("PinchSelector")]
public void Pinch (UIGestureRecognizer sender)
```

```
{
    UIPinchGestureRecognizer pgr = (UIPinchGestureRecognizer)sender;
    var locInView = sender.LocationInView(sender.View);
    switch (sender.State)
    {
    case UIGestureRecognizerState.Began:
        appDelegate.Text += "\n(Pinch) Begin-store the start value";
        break;
    case UIGestureRecognizerState.Changed:
        appDelegate.Text += "\n(Pinch) " + sender.State +
        " Scale: " + pgr.Scale +
        "\n\tLocation: " + locInView.X + "," + locInView.Y;
        break;
    case UIGestureRecognizerState.Cancelled: // revert
        break;
    case UIGestureRecognizerState.Recognized:
        appDelegate.Text += "\n(Pinch) Recognized";
        break;
    }
}
```

UIGestureRecognizerState 的值列于表 13-5 中。所有手势都从 Possible 状态开始。离散手势随后仅带 Recognized 状态发送一条消息（如果失败则不发送消息）。连续手势会经历多个状态并生成多条消息。

| STATE | GESTURE |
| :--- | :--- |
| Possible | 默认状态——手势尚未被识别。 |
| Began | 表示手势已被识别。您应该在此状态下捕获手势所影响属性的起始值。 |
| Changed | 消息包含更新后的手势数据（例如位置、缩放、平移、速度），具体取决于手势类型。这些数据不是自上一条消息以来的增量值，而是自手势 Began 以来的变化量。 |
| Ended | 执行与手势相关的任何最终操作，例如在滑动手势 Ended 后执行页面动画。 |
| Recognized | 对于多点触控手势（例如由捏合但非平移生成的手势），与 Ended 同义。 |
| Failed | 识别失败。此状态不会发送操作消息。 |
| Cancelled | 识别已取消。您的代码应丢弃手势期间应用的任何属性更改（例如，将更新的可视对象恢复到其先前的大小/位置）。 |

清单 13-11 中的平移手势代码又略有不同：除了位置外，它还具有 Translation 和 Velocity 属性。

### LISTING 13-11：平移手势（iPad06/MyViewController.cs）

```
public Initialize ()
{
    // ... image setup code ...

    UIPanGestureRecognizer pan = new UIPanGestureRecognizer();
    pan.AddTarget(this, new MonoTouch.ObjCRuntime.Selector("PanSelector"));
    appDelegate.Image.AddGestureRecognizer(pan);
}

[Export("PanSelector")]
public void Pan(UIGestureRecognizer sender)
{
    UIPanGestureRecognizer pan = (UIPanGestureRecognizer)sender;
    var locInView = sender.LocationInView(sender.View);
    System.Drawing.PointF translation = pan.Translation;
    switch (sender.State)
    {
    case UIGestureRecognizerState.Began:
        appDelegate.Text += "\n[Pan] Began-store the start value";
        break;
    case UIGestureRecognizerState.Changed:
        appDelegate.Text += "\n[Pan] " + sender.State +
            "\nt:Translate: " + translation.X + "," + translation.Y +
            "\nt:Velocity: " + pan.Velocity +
            "\nt:Location: " + locInView.X + "," + locInView.Y;
        break;
    case UIGestureRecognizerState.Cancelled: // revert
        break;
    case UIGestureRecognizerState.Recognized:
        appDelegate.Text += "\n[Pan] Recognized-now do pan content ";
        break;
    }
}
```

这些手势识别器的输出如图 13-11 所示。您的代码应针对每个手势采取相应操作，而不仅仅是将变化的属性值输出到屏幕。

### 构建通用应用

通用应用可在 iPad 和 iPhone 类设备上运行。通用应用的关键要素如下：

- 在 `Info.plist` 文件中通知 App Store 和操作系统支持两个平台（使用 MonoDevelop 项目选项窗口选择“iPhone 和 iPad”，如图 13-2 所示）。
- 指定每个平台支持的方向（如果未指定，则默认为竖屏（Portrait））。
- 提供可在两个平台上运行的自动调整大小的视图 _或_ 在检查所使用设备后使用不同的视图布局。





![](img/8b5a616556444d23bb432b7d662a9d57_326_0.png)

手势：
已添加 DoubleTap 手势
已添加 Pinch 手势
已添加 Pan 手势

```
[DoubleTap] Recognized Location: 93,71
[DoubleTap] Recognize Translate: 0.0 Velocity: {X=-20.8808, Y=0} Location: 411,153
[Pan] Changed Translate: -1.0 Velocity: {X=-17.22397, Y=0} Location: 410,153
[Pan] Changed Translate: -2.0 Velocity: {X=-12.55192, Y=0} Location: 409,153
[Pan] Changed Translate: -3.0 Velocity: {X=-31.30035, Y=0} Location: 408,153
[Pan] Recognized Translate: -3.0 Velocity: {X=-31.30035, Y=0} Location: NaN,NaN
[Pinch] Began - how do pan gesture
[Pinch] Began - store the base value you are going to manipulate
[Pinch] Began Scale: 1.01599 Location: 847,113
[Pinch] Changed Scale: 1.03077 Location: 848,112
[Pinch] Changed Scale: 1.046415 Location: 847,112
[Pinch] Changed Scale: 1.056216 Location: 848,112
[Pinch] Changed Scale: 1.064311 Location: 847,112
[Pinch] Recognized Scale: 1.084311 Location: 847,114
```

### 图 13-11

还应从表 13-1 列出的选项中提供至少三个启动图像：

- Default.png，将在 iPhone 和 iPod Touch 设备上显示
- Default-Portrait.png 和 Default-Landscape.png，将由 iPad 使用（取决于其方向）

您还可以在 Info.plist 中设置应用程序图标。CFBundleIconFiles 键可以包含图标文件名数组，以便在 iPhone 和 iPad 上显示不同的图标。只需创建两个图标图像并将其添加到 MonoDevelop 项目中：一个 57x57 像素的图像用于 iPhone，一个 72x72 像素的图像用于 iPad。然后在 CFBundleIconFiles 数组中添加这两个文件名（如清单 13-12 所示）。iPhone OS 将根据其尺寸自动选择正确的图像。

### 清单 13-12：iPhone 和 iPad 图标设置 (iPad07/Info.plist)

```
<key>CFBundleIconFiles</key>
<array>
<string>Icon.png</string>
<string>IconiPad.png</string>
</array>
```

使用 AutoresizingMask 和 ShouldAutorotateToInterfaceOrientation 可确保控件在每个设备上填充屏幕。要使章节下载示例 iPad07 在 iPhone 和 iPad 上运行，它呈现与本章其他示例相同的两个视图控制器，但使用 UINavigationController 代替 UISplitView。代码如清单 13-13 所示。

### 清单 13-13：通用 FinishedLaunching (iPad07/AppDelegate.cs)

```
public override bool FinishedLaunching (UIApplication app, NSDictionary options)
{
    tv = new UITableView();
    tv.Source = new MyTableViewSources(this);
    TableViewController = new MyTableViewController();
    TableViewController.TableView = tv;

    navigationController = new UINavigationController();
    navigationController.PushViewController(TableViewController, false);
    navigationController.TopViewController.Title = "My Photos";

    window = new UIWindow (UIScreen.MainScreen.Bounds);
    window.AddSubview(navigationController.View);
    window.MakeKeyAndVisible ();
}
```

要在多种设备类型上测试通用应用，需要定位到正确的 SDK 版本（即在所有这些设备上运行的 SDK）。编写时，iPhone 的最新版本为 3.1.3，iPad 运行的是 3.2。因此，在项目选项中应选择 3.1.3，如图 13-12 所示。

![](img/8b5a616556444d23bb432b7d662a9d57_327_0.png)

### 图 13-12

选择特定 SDK 后，MonoDevelop 的运行菜单将提供模拟器选项供您测试。同时选择 iPhone Simulator 3.1.3 和 iPad Simulator 3.2（如图 13-13 所示），以便在两种设备类型上测试代码。

![](img/8b5a616556444d23bb432b7d662a9d57_327_1.png)

### 图 13-13

图 13-14 和 13-15 分别显示了应用程序（章节下载中的示例 iPad07）在 iPhone 和 iPad 上运行。

iPad 版本显然浪费了大量屏幕空间——尽管两种设备上运行的是相同的代码，但它没有充分利用 iPad 的更大屏幕。

![](img/8b5a616556444d23bb432b7d662a9d57_328_0.png)

![](img/8b5a616556444d23bb432b7d662a9d57_328_1.png)

真正的“通用应用”应在适当的地方适应 iPad 的功能。如果要为每个平台构建自定义布局，以下任一行代码都可以帮助您确定设备是否为 iPad，以便优化用户界面：

```
bool IsiPad = UIDevice.CurrentDevice.Model.ToLower().Contains("ipad");
```

或

```
bool IsiPad = (UIScreen.MainScreen.Bounds == new RectangleF(0, 0, 768, 1024));
```

章节下载中的示例 iPad08 执行设备检查，以提供特定于 iPad 的用户界面，同时继续在 iPhone 上工作。清单 13-14 中的代码展示了其工作原理：

- 首先，无论设备类型如何，都会创建表格视图和控制器。在 iPhone 上，表格是最初显示的唯一视图；在 iPad 上，表格被纳入分割视图中。
- 然后，通过比较 `MainScreen.Bounds` 属性来检测设备类型。768x1024 表示设备是 iPad。
- 如果设备是 iPhone（或 iPod Touch），则会创建 `UINavigationController` 并将其添加到 `window`。这将表格和图像作为常规 iPhone 应用程序呈现。
- 如果设备是 iPad，代码会创建一个工具栏以添加到 `DetailViewController`，然后创建并分配 `DetailViewController` 和 `SplitViewViewController`，再将分割视图添加到窗口中。

### 清单 13-14：优化的 FinishedLaunching (iPad08/AppDelegate.cs)

```
public override bool FinishedLaunching (UIApplication app, NSDictionary options)
{
    window = new UIWindow (UIScreen.MainScreen.Bounds);
    // when the table view is used regardless of which device is targetted
    tv = new UITableView ();
    tvs = new MyTableViewSource (this);
    TableView = tvs;
    TableViewController = new MyTableViewController (tv);
    TableViewController.Title = "My Photos";
    IsiPad = (UIScreen.MainScreen.Bounds == new RectangleF (0, 0, 768, 1024));
    if (!IsiPad)
    {
        // iPhone - use a navigation controller
        navigationController = new UINavigationController ();
        navigationController.PushViewController (TableViewController, false);
        navigationController.TopViewController.Title = "My Photos";
        window.AddSubview (navigationController.View);
    }
    else
    {
        // iPad - use a splitview, and add a toolbar to the image view controller
        Toolbar = new UIToolbar ();
        Toolbar.Frame = new RectangleF(0,0,UIScreen.MainScreen.Bounds.Width,40);
        DetailViewController = new MyDetailViewController (Toolbar);
        ViewPort = DetailViewController.ViewPort; // for RowSelected
        SplitViewController = new UISplitViewController ();
        SplitViewController.Delegate = new MySplitViewDelegate (this);
        SplitViewController.ViewControllers = new UIViewController[]
            { TableViewController, DetailViewController };
        window.AddSubview (SplitViewController.View);
    }
    window.MakeKeyAndVisible ();
    return true;
}
```

表格的 RowSelected 方法是唯一另一个需要根据设备进行自定义的方法。在 iPhone 上，选择一行时，需要将新的图像视图推送到导航控制器堆栈中（有关使用表格进行导航的更多信息，请参阅第 4 章和第 6 章）。对于 iPad，图像视图已在分割视图的另一半中创建，因此每次选择一行时只需重置图像文件即可。

清单 13-15 演示了两种不同的方法。特定于 iPad 的代码使用 AppDelegate 上的 ViewPort 公共字段，以允许从此方法访问分割视图的另一半。

### 清单 13-15：RowSelected (iPad08/AppDelegate.cs)

```
public override void RowSelected (UITableView tableView, NSIndexPath indexPath)
{
    if (!appd.IsiPad)
    {
        // iPhone, need to create and push new view controller
        var ivc = new MyDetailViewController (imagePath[indexPath.Row]);
        appd.navigationController.PushViewController (ivc, true);
    }
    else
    {
        // just create and set the image in the Split View
        image = UIImage.FromFile (imagePath[indexPath.Row]);
        imageView = (UIImageView)appd.ViewPort.Subviews[0];
        imageView.Image = image;
    }
    tableView.DeselectRow (indexPath, true);
}
```

优化后的通用应用在 iPhone 上使用时看起来就像图 13-14 一样；但是，添加分割视图（如图 13-16 所示）比图 13-15 提供了更好的 iPad 用户界面。





![](img/8b5a616556444d23bb432b7d662a9d57_331_0.png)

图 13-16

通过精心规划，您通常可以在通用应用中同时为 iPhone 和 iPad 显示复用视图。UISplitViewController 和 UIPopover 都有助于以可用的方式在较大的 iPad 屏幕上呈现 iPhone 格式的（即 320 像素宽）视图，同时允许它们在 iPhone 上也能正常工作。

### 摘要

本章向您介绍了 iPad 以及在 3.2 版中引入的一些新 iPhone OS 功能，以充分利用设备的大屏幕。本章涵盖了：

- iPad 硬件概述
- iPhone OS 3.2 的新功能列表
- 主要新用户界面元素示例：UISplitView 和 UIPopover
- 如何利用新的 UIGestureRecognizer
- 一个可从单个二进制文件在 iPhone 和 iPad 平台上运行的示例通用应用程序

iPad 的推出为 iPhone OS 引入了许多新功能，本章提供了使用 MonoTouch 构建引人注目的 iPad 应用程序所需的最重要元素的可运行示例。

## 只需掌握 Objective-C

### 本章内容

- 了解 Objective-C 和 Cocoa
- 学术方法与务实方法的对比
- 学习基本语法和概念
- 有用的速查表

MonoTouch 之所以具有吸引力，有很多原因。如果您已经是 .NET 开发人员，其效用显而易见。如果您习惯于编写托管代码（Java、Python 等），无论您对 .NET 的经验水平如何，MonoTouch 都是一个明智的选择。无论您是 Java 开发人员、Python 开发人员还是 VB 开发人员，您都习惯于使用为您完成大量繁重工作的工具和语言。

就面向对象的 C 语言版本而言，Objective-C 是一种相当简单、直接的实现。然而，与其他更现代的 C 风格语言相比，Objective-C 可能显得晦涩、冗长且笨拙。它绝非糟糕的语言，但您选择 MonoTouch 是有原因的。

那么，为什么一本 MonoTouch 书中会有一章关于 Objective-C 的内容呢？尤其是考虑到您选择 MonoTouch 部分原因可能是为了避免学习 Objective-C？

如果那些选择 MonoTouch 而非原生开发栈的人能把所有时间都花在 C#、MonoTouch 绑定及其随附的 .NET Framework 子集的舒适区里，那将是件好事，但现实是，您在 iPhone MonoTouch 开发中越深入，就越可能遇到只有具备至少基础的 Objective-C 理解才能解决的问题或难题。

Novell 为 iPhone 创建 .NET 开发平台做得非常出色，以至于人们很容易忘记 MonoTouch 应用最终会编译为原生二进制文件。当您最终遇到存在于 Objective-C 运行时而非 MonoTouch 中的问题时，您会发现自己在翻阅 Apple 的文档而非 Novell 的文档。显然，该文档不会以 MonoTouch 和 C# 的术语来呈现。到那时，一切都将是 Objective-C。

尽管 MonoTouch 越来越流行，Apple 的开发工具是且将继续是 iPhone 应用开发的标准。因此，如果您想利用大多数 iPhone 应用示例代码（无论是为了学习还是将其融入自己的工作），即使您自己从不打算编写一行 Objective-C，能够在脑海中解析 Objective-C 并将其翻译成 C# 也是一项有用的技能。

许多第三方 iPhone 库将仅以 Objective-C 提供。为这些库中最流行的库找到 MonoTouch 绑定很容易，但不可避免的是，如果您最终需要使用第三方库，您最终会发现至少有一个库，其文档和示例代码中 Objective-C 将是唯一的语言。

能够理解 Objective-C 是一项非常实用的技能。本章的目标是为您提供 Objective-C 的参考和介绍，帮助您获得这种理解。

### 如何使用本章

您不需要彻底学习 Objective-C 就能阅读并理解它。如果您熟悉 OOP 概念和 C 风格语言（如果您使用 MonoTouch，很可能如此），那么您需要投入的时间出人意料地少。话虽如此，学习新事物时保持现实也很重要。相应地设定期望有助于您不至于气馁。

保持现实，以下是一些需要牢记的事项，以及如何最好地利用本章信息的指导。

许多 Objective-C 教程和书籍不断强调 Objective-C 有多简单。这有一定道理：

- 您已经了解 C。不仅是类 C 语言，而是 C 本身。
- 您熟悉 Smalltalk（Objective-C 受 Smalltalk 影响，并具有 Smalltalk 风格的消息传递）。

对于从 C# 过来的开发人员，Objective-C 确实看起来有点奇怪。用来描述该语言的一些术语会显得陌生。Objective-C 运行时、Objective-C 约定等方面，可能会暂时让您感觉自己在重新学习编程。

如果您一生都在使用 Objective-C 工作，那么它与（例如）C# 的工作方式之间存在非常真实的差异，学习这些差异对您有益。然而，语法、术语、运行时等，大部分在 C# 中都有对应物。就像西班牙语使用者可以凭借阅读葡萄牙语应付自如一样，C# 开发人员在稍加帮助下也可以阅读 Objective-C。

如果您有兴趣了解 Objective-C 不仅仅是如何阅读，您可以从头到尾阅读本章。

如果您赶时间并试图赶截止日期，而赶截止日期的一部分涉及理解 Objective-C，那么您的第一站应该是本章末尾的“速查表”。在那里，您会发现按关键字、语法、概念等组织的“翻译表”。这些表中的信息可能足以让您应付过去。如果您需要更多信息，每个表在本章中都有对应的章节，会更详细地介绍。

最终，无论您选择哪条路，都不要因要学习一门对您来说是新的且可能与您习惯的不同的语言而感到过于畏缩。做好迎接挑战的准备。但是，您是一名程序员，程序员的工作就是使用大多数人永远不会看到或理解的工具。您完全可以掌握陌生的语法和约定。C# 曾经对您来说也很陌生（如果不是 C#，那就是您开始使用的其他语言）。

请记住：您不需要能够编写 Objective-C；您只需要能够阅读它。带着一本不错的短语手册和多语言词典，您足以在外国旅行。如果您要移居到另一个国家，精通该语言会很有帮助。但是，当您只是来访时，没有必要深入学习。

因此，请将本章当作旅游指南来使用。

### 简要了解 Objective-C 和 Cocoa

在学习阅读/理解 Objective-C 和 Cocoa 之前，了解它们是什么很有帮助。从其名称就可以清楚地看出，Objective-C 是 C 的面向对象版本。

具体来说，Objective-C 是 C，但在其之上构建了一个面向对象层。因此，您可能会预期 Objective-C 的外观和行为会与 C 本身非常相似。虽然这是一个合理的假设，但当您深入了解时，您最初会惊讶地发现它们之间有多么不同。

C 是一种简单（尽管笨拙）的语言。它可能感觉僵硬、古板且固执；它可能无情且不宽容。某人初次接触 C 会让他或她了解 C 的简洁性，但也会发现它就像一栋设计成对新生儿危险的房子。电源插座触手可及，炉灶开着，你偶尔会遇到一支枪，可以用它射中自己的脚。它通过充当您的教官并给您很少的余地来教您写好代码。

Objective-C（如本章后面将更详细地介绍）是一种强大的语言，对于大多数开发人员来说，比纯 C 编写应用程序更快、更容易。您仍然可能不小心射中自己的脚或烫伤自己，但它部分设计目的是通过更宽容来实现这种提高生产力。它带有 C 的潜在危险，iPhone 的一些 API 严格是 C 的（没有相应的 Objective-C 框架），但典型 iPhone 应用的大部分源代码将是 C 和 Objective-C 的组合，后者从前者借用以提供构建基础（基本数据类型如整数、if/for 块等），而后者则创建了一种更开发者友好的方式来利用该基础。

与 C 甚至 C# 相比，Objective-C 在某些事情的做法上也宽松得多。在 C# 中，许多功能由编译器强制执行。在 Objective-C 中，许多事情不是受严格规则约束，而是遵循约定。构造函数是这种差异的绝佳例证。在 C# 中，创建构造函数有一种单一的正式方式。在 Objective-C 中，由


按照惯例，人们在 _初始化器_ 中实现等效功能。与通过构造函数调用过程来创建对象不同，Objective-C 对象在开发人员的少量协助下（Objective-C 中的内存管理简单，但不是自动的）被创建，然后 _然后_ 开发人员显式调用新创建对象上的一个方法——即其初始化器之一——该方法执行 C# 开发人员通常会放在适当构造函数中的职责。

如此多的事情都由惯例完成，如果你习惯于一个按照规则运行的世界，这是 Objective-C 中较棘手的方面之一。这种灵活性可以让你对代码拥有更多控制权，但也带来了很多责任。它让开发人员负责那些在更正式的环境中由语法和编译器管理的事情。

至于 Cocoa，从它的名字并不那么清楚它是什么。你可能已经知道的一件事是，无论你在 Objective-C 的世界里走到哪里，几乎都肯定会遇到 Cocoa。两者之间存在一种联系，很容易让你把它们混淆。

为什么？如果 Objective-C 是语言，那么 Cocoa 是什么？

幸运的是，既然你已经学过 C#（或类似 Java 这样的语言），你就熟悉语言（C#）与其框架（.NET）的分离。C# 的外人往往认为 C# 和 .NET Framework 是同一回事。当然，.NET Framework 是为你的应用程序承担繁重工作的库集合，而 C# 是你可以用来针对该框架编写代码的语言之一。

Objective-C 和 Cocoa 有着类似的关系。Objective-C 是语言，而 Cocoa 基本上是 Objective-C 开发人员编写其应用程序的框架。

Cocoa 对于 Objective-C 就像 .NET Framework 对于 C# 一样。

在 Objective-C 术语中，框架被称为 _工具包_。当你探索各种 iPhone 框架（UIKit、Game Kit、Map Kit）时，你会很快学会并记住这一点。

Cocoa 这个名称也被用作统称，用来指代核心框架以及提供额外功能的框架。就像 C# 开发人员可能会将 ASP.NET 项目简单称为 .NET 项目一样，Objective-C 开发人员可能会提到 Cocoa，而不是他或她正在使用的特定工具包。

为了稍微增加一些混淆，iPhone 上的 Cocoa 实际上被称为 _Cocoa Touch_。Cocoa Touch 是专门围绕 iPhone、iPod 以及更近期的 iPad 的外形规格和功能设计的 Cocoa 版本。大部分核心功能保持不变，但设计上存在差异，改变了依赖关系，并且 Cocoa 的各种工具包的桌面版本在 iPhone 上有名称非常不同的等效项（例如 AppKit，它为桌面上的应用程序开发提供了大部分核心支持，在 iPhone 上有一个名为 UIKit 的等效项）。

除此之外，将 Cocoa Touch 简单称为 Cocoa 是完全可以接受的。对话的上下文清楚地表明，讨论的不是桌面版本的 Cocoa。

纯粹主义者可能不喜欢以技术上不正确的方式使用某些术语，这将我们带到了本章的下一节。

### 学术方法与实用方法

MonoTouch 是一个有趣的地方。

虽然 Objective-C 是建立在普通的旧 C 之上的，但使其与众不同的是，它是一个在消息传递、动态范式中实现的面向对象层。使用 Objective-C，你基本上可以拿起电话，给一个对象打电话，想对它说什么就说什么，它要么回答，要么不回答。

另一方面，C# 最初是一种静态类型语言。你不能拿起电话在运行时给 C# 对象打电话，想对它说什么就说什么，然后期望它表现得如何。在大多数情况下，如果你能给 C# 对象打个电话，你就必须“按 1 下单，按 2 查询订单状态，按 3 取消订单，如果想做其他事情，请给另一个对象打电话。”功能是在编译时固化的。

Objective-C 建立在 C 之上，并非纯粹动态。C# 多年来一直在获取动态特性，不再是纯粹静态。每种都是方法论的混合体，融合了一点这个，一点那个。

中间是 MonoTouch。

你现在可以编写静态类型的代码，从而获得编译时错误检查的好处。一些开发人员认为这是一种阻碍，而另一些人则喜欢在应用程序交到客户手中之前捕捉由于拼写错误导致的简单错误的想法。

虽然 MonoTouch 远不如 Apple 的原生开发栈广为人知，但 Objective-C 开发人员倾向于在论坛、演讲、读者来信以及你可能发现两个世界重叠的任何其他地方与 C#/MonoTouch 开发人员发生冲突。

当情感和品牌忠诚度从争论中剥离后，通常就没什么剩下了。然而，在讨论技术栈及其实际技术细节的情况下，它们可以进一步简化。

最终，硬核 Objective-C 开发人员倾向于不喜欢用不属于基于消息的语言领域（Smalltalk 是 Objective-C 的灵感来源，就是其中一种语言）的术语来谈论 Objective-C。这完全公平。Objective-C 的工作方式与 C# 的工作方式存在显著差异。

引起争议的差异的一个常见例子是，当 C# 开发人员说类似“我有一个 NSString 对象，我正在尝试调用其 intValue 方法，但我收到一个错误……”这样的话时。

在 Objective-C 中，人们并不“调用方法”。相反，“消息”被“发送”到一个对象。在运行时，如果对象所属的类具有可由所发送消息到达的方法实现，则对象实例将处理它并完成其工作。如果对象或“接收者”不“响应”消息，意味着它没有相应的方法实现，则该消息可能会被忽略。

如果你习惯于像 C# 这样的语言，并且那段话对你来说不太容易理解，那你并不孤单。开发人员可能会争论哪种范式的优势，但开发人员也以将观点当作事实来呈现而闻名。

哪个系统更好最终并不重要。大概，你是一名 C# 开发人员，想要使用 C# 为 iPhone 编写应用程序。考虑到这一点，这里的目标不是教你用 Objective-C 编码，而是教你足够多的知识，以便你能够在脑海中解析 Objective-C 代码，并在阅读文档时将相关术语“翻译”成你熟悉的术语。

因此，这里的方法是实用的而非学术的。你有工作要做。如果你选择出于这里所呈现的原因之外的原因继续学习这门语言，Objective-C 背后的哲学和更深入的解释是可用的。

在这种情况下，实用方法的一个方面是尝试在两种语言、它们的运行时和框架之间映射最接近的概念和术语。回到之前的例子，尽管发送消息与调用方法可能大不相同，但对应用程序开发人员来说，发送消息和调用方法基本上是同一件事。

### 基本语法和概念

如前所述，Objective-C 是建立在 C 之上的一组面向对象功能。因此，Objective-C 应用程序中的大部分代码，尽管看起来可能非常不同，实际上是 C。

在这些情况下，C#、Java、Python 或其他许多语言已经让你熟悉变量创建、流程控制和其他编码核心细节。Objective-C 中的 if 块会立即被识别。

最可能让你绊倒的 Objective-C 方面是：

- 初始化器与构造函数
- 发送消息与调用方法
- 引用计数与垃圾回收

MonoTouch 很棒的地方在于，它在大部分情况下让你像往常一样编写 C#，抽象掉不熟悉的部分，并以一种如此自然的方式呈现给你，以至于你可能从未意识到 Objective-C 中做事有多么不同：

- 初始化器被实现为构造函数。
- 你像往常一样调用方法，不必担心“发送消息”是什么意思（有关更多信息，请参见第 11 章）。
- 引用计数对你是隐藏的。

要阅读 Objective-C，你仍需了解一点这一切的含义以及如何在脑海中解析它。

此时，代码是展示差异以及 Objective-C 概念如何映射到 C# 的最简单方式。

清单 14-1 显示了一段 Objective-C 代码。看看它，允许自己感到困惑，并在脑海中产生疑问。这将使你为快速学习如何将这段代码视为 C# 做好准备。




### LISTING 14-1: Objective-C 中的对象创建和初始化

```
// Create and initialize our objects
NSString *aString = @"Hello, World!";
UILabel *aLabel = [[UILabel alloc] init];
// "Send a message", accompanied by an argument, to "aLabel"
[aLabel setTextAlignment:UITextAlignmentLeft];
// Assign a string value to the label's "text" property
aLabel.text = aString;
// Print formatted output to the console consisting of
// the string we assigned to the label's "text" property
NSLog(@"The label's text: %@", aLabel.text);
```

就示例代码而言，情况有时就是这样，这段代码功能不多，但它确实介绍了 Objective-C 的一些特性。

在我解释这里发生了什么之前，请先看看 C#（使用 MonoTouch）中的等效代码，即清单 14-2。

### LISTING 14-2: C# 中的对象创建和初始化

```
// Create our objects using constructors
string aString = "Hello, World!";
UILabel aLabel = new UILabel();
// Assign a value to a property that wraps
// the Objective-C "message"
aLabel.TextAlignment = UITextAlignment.Left;
// Assign a string value to the label's "text" property
aLabel.Text = aString;
// Print formatted output to the console consisting of
// the string we assigned to the label's "text" property
Console.WriteLine("The label's text: {0}", aLabel.Text);
```

这些示例非常简单，没有展示 MonoTouch 的许多优势，但它们足以让你建立基础，以便在脑中解析 Objective-C。

### 初始化

清单 14-1 中的这一行是 Objective-C 中的字符串初始化：

```
NSString *aString = @"Hello, World!";
```

以下是清单 14-2 中的 C# 版本：

```
string aString = "Hello, World";
```

数据类型 NSString 和 string（“string”是指 System.String 的 C# 快捷方式）在功能上是等价的。在对象构造方面，它们也都受到特殊待遇，原因是字符串在应用中使用频繁。

在 Objective-C 版本中，你声明变量的类型（NSString），然后为其赋予字符串值。不需要手动分配内存，也不需要调用构造函数，这与 C# 相同。

在 Objective-C 中，字符串字面量始终采用 @"String value goes here." 的格式。@ 符号表示这是一个编译器指令，所有此类指令都以 @ 符号开头。这些指令的目的是通知编译器需要为你做一些工作。在此示例中，该工作是处理字符串字面量的便捷快捷方式。@ 符号并非专门为此目的使用，正如你将在将字符串值输出到控制台的那一行的字符串格式部分中看到的那样，但在字符串字面量之外，单词前的 @ 符号表示编译器需要介入并提供帮助。大多数情况下，它是为你处理琐碎工作（没人想一遍又一遍地手动创建字符串对象）。

* 表示你创建的变量是指向存储对象的内存位置的指针。从功能上讲，你可以将其视为 C# 中的日常对象。从未使用过指针的开发人员往往会害怕指针，但因为你是在阅读这段代码而不是编写它，所以不要让 * 吓到你。

在 C# 版本中，引号本身充当快捷方式。C# 编译器“知道”在这里该怎么做。你也不需要添加 *，因为你不需要告诉 C# 你的变量最终是指向存储对象的内存位置的引用。这只是默认理解的。

下一行（在以下代码片段中重复）让你立即进入构造函数和初始化器之间的差异。它还展示了“发送消息”和“调用方法”之间的语法差异。

```
UILabel *aLabel = [[UILabel alloc] init];
```

Objective-C 中到处都是这样的代码。

你声明变量及其类型，方式与 C# 中类似。显著不同之处在于赋值运算符 (=) 另一侧的代码。

你没有使用 new 来创建对象。内存分配和对象创建发生在你向 UILabel 类“发送”alloc“消息”时。在 Objective-C 运行时的某个环节，它会为你的对象预留内存并返回指向该对象空间的指针。

由于 Objective-C 的语法（稍后将予以说明），此刻这可能令人困惑，但在你收到新创建对象的指针后，你向其发送 init 消息。如前所述，init 是 Objective-C 的惯例，用于执行你通常在 C# 构造函数中处理的职责。一个 Objective-C 类可能有多个初始化器，它们的名称取决于每个初始化器可能包含的特殊集。在 C# 中，你会创建多个构造函数，每个构造函数包含一组不同的参数来完成相同的工作。示例可能如下所示。

如果你定义了一个如下所示的 C# 构造函数：

```
public MyClass(string theString)
```

那么在 Objective-C 中它将如下所示：

```
-(id)initWithString: (NSString *)theString;
```

对于带有额外变量的 C# 构造函数，它将如下所示：

```
public MyClass(string theString, DateTime theDate)
```

在 Objective-C 中，它将如下所示：

```
-(id)initWithStringAndDate: (NSString *)theString date: (NSDate *)theDate;
```

### 消息和方法

要回到 Objective-C 语法中可能对你来说最陌生的部分，请看看方括号（“[...]”）。

因为 Objective-C 是建立在 C 之上的，而且点表示法（在 C# 中用于各种目的，包括访问对象的成员）已被 C 用于访问结构体的值，因此需要做些什么来告诉编译器你正在使用 Objective-C 对象，并且需要它执行某个操作。

方括号正是区分该代码的东西。一般格式为

```
[variableName messageToSend];
```

当编译器看到方括号时，它知道你正在进入 Objective-C 领域；具体来说，你正在向对象实例发送消息。

在继续之前，让我们讨论一下什么是“消息发送”。

从实用角度来看（参见本章前面的“学术方法与实用方法”），向对象“发送消息”基本上与在 C# 对象上调用方法是同一件事。是的，纯粹主义者会想指出技术基础有多么不同，但就你的目的而言，完全可以说发送消息类似于调用方法。

在阅读文档、书籍、帖子等时，你可能还会遇到术语“接收器”。同样，从实用角度来看，你可以简单地将“接收器”视为你的对象实例。

总而言之，在讨论 Objective-C 时，如果写或说，例如，“你正在向其接收器发送 init 消息”，你可以将其读作，“你正在调用对象的 init 方法。”如果你大声说出来，会被踢出 Objective-C 俱乐部，但至少你会用 C# 术语理解所说的内容。

现在，你可能还注意到该行包含嵌套方括号。在 C# 中，这将类似于使用点表示法链接方法。

要翻译，你将取这段 Objective-C 代码：

```
[[variableName messageToSend] anotherMessageToSend]
```

并将其翻译成 C#，如下所示：

```
someVariable.SomeMethod().AnotherMethod();
```

最初几次查看 Objective-C 语法时，你可能会觉得头快要爆炸了。它当然与 C# 不同，但随着你对 Objective-C 越来越熟悉，担心头爆炸的顾虑会随时间消除。

需要花更多时间适应的是 Objective-C 中传递参数的方式。考虑清单 14-1 示例中的以下代码：

```
// 'Send a message', accompanied by an argument, to 'aLabel'
//[aLabel setTextAlignment:UITextAlignmentLeft];
```

再次，你看到的是方括号，它们表示你正在向接收器（从现在开始，为了让你熟悉，讨论 Objective-C 时使用 Objective-C 术语，前提是这些术语已经解释过）发送消息。

不同之处在于，你正在随要发送的消息一起传递一个参数。

你已经确定，消息可以被视为 C# 方法。在此代码片段中，你向接收器（aLabel）发送的消息是 setTextAlignment:。注意消息末尾的冒号。冒号表示后面跟着一个参数。在 C# 中，你会调用等效方法，然后，而不是在参数后面追加冒号，你会将参数放在括号内。

在此示例中，你传递的参数是一个值，它告诉你的标签你希望所有文本都左对齐。

以下是 C# 中的等效代码（虽然 MonoTouch 绑定将 setTextAlignment 消息包装在属性中，但为了此示例，你将假设它被绑定为方法）：

```
// Call the SetTextAlignment method on the 'aLabel' object with an argument
//aLabel.SetTextAlignment(UITextAlignment.Left);
```

一个重要的区别是，在 Objective-C 中，参数前面的冒号是消息名称的一部分。如果 Objective-C 消息可以接受参数，那么在键入消息名称时，必须包含冒号。Objective-C 的一些动态功能允许你在运行时选择要向接收器发送的消息。如果你利用此动态功能的方式要求你首先向运行时通知消息名称（通常作为字符串值），如果消息接受参数，你必须追加冒号。因此，冒号是签名的一部分。

> Objective-C 运行时如果没有冒号，就不会知道你调用的消息接受参数，结果通常是一个难以追踪的错误。很容易忘记这条规则，所以请尽力将其牢记在心。

接下来，Objective-C 中为属性赋值和检索值的语法与 C# 足够相似，不需要解释。这是 Objective-C 中使用点表示法的唯一位置，因此很容易识别。唯一需要注意的操作是



问题是关于 Objective-C 对象还是 C 结构体。通常，这不代表多大的问题，因为从上下文中很清楚它是什么。例如，如果你正在访问标签的 `text` 属性，那你显然是在使用 Objective-C 对象。C 结构体严格作为数据模型；它们 _不_ 有方法。在示例代码中，`aLabel` 被发送了一条消息，所以你可以看出它不是结构体。在 Objective-C 2.0 中，添加了属性值的点表示法，因此不再需要

```
[label setText:aString];
```

你现在可以直接写

```
label.text = aString;
```

另一个线索是，因为标签是常见的 UI 组件，而且大多数 iPhone 应用 UI 是使用基于 Objective-C 的 UIKit 的成员创建的，你可以推断 `aLabel` 是一个 Objective-C 对象。

Objective-C 示例的最后一行展示了 C 和 Objective-C 可以混合的地方。`NSLog` 将其参数放在括号内，所以它是一个普通的旧式 C 函数。但是，因为它是专门为 Objective-C 编写的函数，它“知道”如何处理传递给它的 Objective-C 对象和值。作为正在学习阅读 Objective-C 的 MonoTouch 开发者，你不需要担心 _如何_ 这是如何完成的。不过，了解 Objective-C 和 C 如何像这样共存也无妨。简单来说，Objective-C 运行时是一个用 C 编写的库。你可以用 Objective-C 语法做的任何事情，也可以通过直接针对 Objective-C 运行时库编码来完成。这很乏味且麻烦，是很少有应用开发者需要做的事情，但这就是他们会做的方式。

### 内存管理

Objective-C 中最初最可能让你困惑的最后一个方面是它的内存管理。

基于引用计数，Objective-C 的内存管理方法让开发者在对象何时创建和何时销毁方面拥有大量控制权和责任。在桌面端，Objective-C 支持垃圾回收（从 Objective-C 2.0 开始）。然而，在 iPhone 上不可用。这是 MonoTouch 为我们做的许多事情之一。虽然与其他非 GC 内存管理方法相比，引用计数简单得微不足道，但它仍然要求开发者在用 Objective-C 编写 iPhone 应用时谨慎且极其有条理。

如果你曾经使用过一个 iPhone 应用几分钟，然后它就崩溃了，那很可能是开发者没有足够关注内存管理，导致泄漏耗尽了系统资源。这种情况会促使操作系统在应用占用 _一切_ 并使设备停止工作（可能需要重新启动）之前将其关闭。因此，就会崩溃。

作为 MonoTouch 开发者，你很幸运，因为通常可以安全地忽略你在阅读的 Objective-C 源代码中发现的任何引用计数。

以下是涉及引用计数的消息列表：

- retain
- release
- autorelease

当你看到这些消息时，在心理翻译为 C# 时可以随意丢弃它们。

就实现而言，引用计数并不会因为 MonoTouch 而消失，但因为 MonoTouch 为你处理了它，你可以跳过那三条消息，继续无忧无虑地进行心理解析。

并非不可想象，有时你 *确实* 需要意识到特定 Objective-C 代码块中内存是如何处理的，但目前，为负担几乎已从你肩上卸下而感到高兴吧。

顺便说一句，由于 MonoTouch 为你所做的，你的应用中的错误数量，以及进而用户可能遇到的崩溃数量，都会大幅减少。即使是经验丰富的专家级 Objective-C 开发者，在内存管理方面也经常会犯错。

当你属于一个以连续几天不睡觉、喝加仑含咖啡因的饮料来保持警觉、每分钟变得更加粗心、并不断“快要完成这个功能”而闻名的人群时，拥有像 MonoTouch 这样的工具的好处无论如何强调都不为过。

一旦你对本节中探讨的语法和概念问题感到自如，你就应该对 Objective-C 有足够的了解，足以相当准确地判断发生了什么。

至于其余部分，下一节中的“速查表”应该能帮助你解决沿途遇到的较小问题（术语、编译器指令等）。

### 速查表

本节由一系列快速参考翻译表组成，按 Objective-C 的方面及其对应的 C# 类似物进行组织：

- 术语
- 编译器指令
- 数据类型

这些表按这些类别组织，然后按术语/数据类型等的字母顺序排列。

有时某个项目没有 C# 等价物。在这些情况下，将给出最接近概念的解释，以及是否需要担心。有些东西可以简单地忽略。

重要的是要记住，这些表旨在快速找到 *Objective-C 某方面最接近的 C# 版本。技术基础可能差异很大，但为了了解大致情况，这些表将有所帮助。

#### 术语

在法语中，“sensible” 与英语单词 “sensible” 具有相同的含义，而单词 “sensible” 与英语单词 “sensitive” 具有相同的含义。这两种语言有许多共同点，这通常有帮助，但有时这些共同点是混淆的根源。

对于任何真正的编程语言也是如此，但在这种情况下更甚。Objective-C 和 C# 都是面向对象的语言，但它们的实现方式有足够的不同，以至于要正确谈论其中任何一种，都需要独立的行话集。

表 14-1 包含你可能在 Objective-C 文档或出版物中遇到的术语，以及在讨论类似概念时，如何将这些术语翻译成你可能在 C# 文档中找到的内容。

#### 表 14-1：Objective-C 和 C# 中的术语

| 在 Objective-C 中... | 在 C# 中... | 注释 |
| :--- | :--- | :--- |
| 属性 | N/A | 在 C# 中，特性用于提供关于类的元数据。在 Objective-C 中，特性专门应用于属性。它们向编译器提供如何生成属性的信息（例如它是否应被视为值类型、引用类型等）。 |
| 类别 | 扩展方法 | 用法几乎相同。你也可能会遇到“类别方法”这一术语。在 Objective-C 中，“类别”通常指一组“类别方法”。还要注意，约定是类别定义在遵循 ExtendedType+CategoryName.h/.m 命名约定的文件中。因此，对于 NSString，你可能会看到 NSString+JSONParsing.h/.m。“+”后面跟着一个简短名称，描述类别方法的用途。在这种情况下，你应该期望该类别为 NSString 添加用于解析 JSON 的方法。不过，这并不总是那么清晰，因为有些开发者在描述性命名方面比其他人更擅长。 |
| “符合...” | “实现接口...” | 在 C# 中，我们说一个类实现了一个接口。在 Objective-C 中，接口称为协议，类被认为“符合”一个协议。因此，如果一个 Objective-C 类“符合 XYZ 协议”，基本上等同于说一个 C# 类“实现了 XYZ 接口。” |
| 委托 | 事件 | 许多 Objective-C 类型都有一个名为“委托”的属性，将协议（C# 中的接口）实现分配给它。该实现可以存在于当前类中（someObject.delegate = self）或完全在另一个对象中。从功能上讲，Objective-C 委托实现了在 C# 中将是事件的方法。在合理的情况下，一些 Objective-C 委托已在 MonoTouch 中绑定为 C# 事件，使 C# 开发者的体验更加自然。 |





| OBJECTIVE-C 中... | C# 中... | 注释 |
| :--- | :--- | :--- |
| 接口 | 类定义 | 在 Objective-C 中，接口（请参阅表 14-2 中的 `@interface`）指定类名、超类、其实现的哪些协议（C# 中的接口）、其局部实例变量、方法定义和属性。它位于类的头文件中。在 C# 中，类定义及其实现是相同的。 |
| 消息 | 方法 | 无论在哪里讨论“消息”，都可以安全地将其视为 C# 方法。虽然存在差异，但为了阅读 Objective-C，你通常可以不用考虑这些差异。 |
| 属性 | 属性 | 虽然 Objective-C 和 C# 中的属性相似，但其用途可能大不相同。在 Objective-C 中，属性不仅为局部实例变量生成 getter 和 setter，还可以处理 Objective-C 中的一些重复性琐事，例如引用计数。因为 C# 是垃圾回收的，而且 MonoTouch 为我们处理了引用计数，所以 Objective-C 属性实现的具体细节对 C# 开发者来说不太重要。需要记住的一件事是，Objective-C 属性始终通过“self”（相当于 C# 中的“this”）来访问。这也是 Objective-C 使用点表示法的唯一位置（`self.propertyName == someVariable`）。 |
| 协议 | 接口 | Objective-C 协议与 C# 接口非常相似，但有一个重要例外：Objective-C 协议可以部分实现。使用 Objective-C 2.0，开发者现在可以指定某个方法是必需的（请参阅表 14-2 中的 `@optional` 和 `@required`）。但是，传统上，Objective-C 协议不要求完全实现。 |
| 接收者 | 对象实例 | 在 Objective-C 中，你“发送消息”，这些消息发送给一个“接收者”。在 C# 中，你在一个“对象”上“调用方法”。 |
| 选择器 | 方法 | 与消息类似，C# 开发者可以安全地将选择器视为方法。当使用 Objective-C 运行时时，这种区别变得重要。有关更多信息，请参阅第 11 章，关于创建 MonoTouch 绑定。 |

### 编译器指令

如“基本语法和概念”部分所讨论，编译器指令（由“@”符号前置）告诉编译器有工作要做。

有时，编译器指令旨在替换代码，这些代码如果由开发者编写，无论编写什么应用，都或多或少是相同的。列出的第一个指令——即字符串字面量的指令——就是一个很好的例子。字符串在应用开发中经常使用，开发者不应该不得不编写代码来手动实例化字符串（除非有特定理由这样做，而对于字符串来说，这通常*并非*情况）。因此，“@”指令使开发者免于编写这种重复代码。

在其他情况下，编译器指令可以提供元数据。它们可以代表编写起来会很繁琐但编译器可以安全地为你生成的代码。

无论它们执行什么功能，它们都是在编译时服务于特定目的的指令。表 14-2 包含了这些编译器指令。

### 表 14-2：Objective-C 和 C# 中的编译器指令

| OBJECTIVE-C | 适用于... | C# | 描述 |
| :--- | :--- | :--- | :--- |
| @"string" | 数据类型 | "string" | Objective-C 字符串字面量与 C# 字符串字面量之间唯一显著的区别是 Objective-C 中字面量前面的“@”符号。除此之外，两者可以被视为相等。 |
| @catch() | 异常处理 | catch | 功能等效。 |
| @class | 数据类型 | using | 在 Objective-C 中，当引用当前类所引用的任何头文件中未定义的数据类型时，使用 @class。这是一种告诉编译器数据类型存在，但在运行时解析它的方式。 |
| @dynamic | 属性 | 无 | 在 Objective-C 中声明属性时，编译器期望在类主体中找到相应的实现。有时属性实现是在运行时创建的。@dynamic 告诉编译器不要为指定的属性查找实现。 |
| @end | 类/接口/扩展/方法 | } | @end 允许编译器识别 Objective-C 定义的结束。翻译成 C# 只需将其替换为右花括号即可。 |
| @finally | 异常处理 | finally | 功能等效。 |

### 表 14-2（续）

| OBJECTIVE-C | 适用于... | C# | 描述 |
| :--- | :--- | :--- | :--- |
| @implementation | 类 | 类定义 | Objective-C 将类定义及其实现分割到两个文件中（".h" 和 ".m"）。C# 将它们合并在同一文件中。C# 中的等价项是类定义的开始。 |
| @interface | 类 | 无 | 不要与 C# 的 interface 关键字混淆。@interface 开始一个 Objective-C 类定义（位于类实现的头文件中）。C# 基本上将 @interface 和 @implementation 合并在一行中（public class ClassName...）。 |
| @optional | 接口 | 无 | 指示 Objective-C 协议（类似于 C# 接口）中指定的方法不必实现。C# 中没有等价项。 |
| @private | 作用域 | private | 功能等效。 |
| @property | 属性 | property | Objective-C 属性由定义和实现组成。@property 指令位于类的头文件中。它指定属性的属性（在括号中）、数据类型和名称。其实现要么自动生成（请参阅 @synthesize），要么在运行时生成（请参阅 @dynamic）。 |
| @protected | 作用域 | protected | 功能等效。 |
| @protocol | 接口 | interface | Objective-C 协议大致与 C# 接口相同，可以这样处理。主要区别是 Objective-C 支持接口 |
| @public | 作用域 | public | 功能等效。 |
| @required | 接口 | 无 | 指示 Objective-C 协议（类似于 C# 接口）中指定的方法必须实现。C# 中没有等价项。 |

| OBJECTIVE-C | 适用于... | C# | 描述 |
|---|---|---|---|
| @synthesize | 属性 | 无 | 位于类实现文件中，@synthesize 告诉编译器自动为属性生成 getter 和 setter。在 C# 中，这是逐个属性完成的（propertyName { get; set; }）。 |
| @throw | 异常处理 | throw | 功能等效。 |
| @try | 异常处理 | try | 功能等效。 |

### 数据类型

在大多数情况下，Objective-C 应用程序中数据类型的 C# 等价项要么通过名称，要么通过上下文就很明显。Objective-C 实际上在 C 的基础上很少添加内容。大部分差异都在 Cocoa 中，确定这些类型的 C# 等价项也相当容易（NSArray 可以表示为 List，NSDictionary 可以表示为 Dictionary，等等）。

让人困惑的是，当你遇到一个没有 C# 对应项的 Objective-C 类型，或者 C 似乎已经有了一个完美的数据类型的类型时。

表 14-3 正是为此而准备的。

| OBJECTIVE-C | C# | 说明（如有需要） |
|---|---|---|
| BOOL | bool | |
| IBAction | 无 | Interface Builder 用于将 UI 组件“事件”连接到 Objective-C 方法。 |
| IBOutlet | 无 | Interface Builder 用于将 UI 组件连接到 Objective-C 类中的局部实例变量。 |
| id | var, object | 通用指针，可随处使用、可执行任何操作。 |
| nil | null | |
| NO | false | |
| YES | true | |

### 摘要

Objective-C 对于阅读和学习各种 Objective-C 文章和书籍都很有用。虽然完全没有必要学习 Objective-C，但它是理解基于 Objective-C 的 iPhone SDK 以及 Apple 提供的 SDK 的所有文档的关键。这使你能够快速了解如何将 Objective-C 示例代码转换为 C#。





## App Store：提交和推广您的应用

#### 本章内容

- 准备提交您的应用
- 提交您的应用
- 推广并从您的应用中获利

在进行数小时的线框图设计、界面设计、开发和测试后，您终于准备好将应用分享给世界了。本章讨论与 App Store 相关的所有事宜。首先，它介绍在准备提交之前需要经历的流程——这包括使用 Ad-Hoc 构建进行最终测试和提交前检查清单。接着，它讲解如何实际提交到 App Store，最后介绍应用上架后该做什么。本章还涉及替代性变现策略，例如广告或应用内购买。

### 使用 Ad-Hoc 构建进行提交前测试

在直接进入 App Store 提交和推广之前，您需要确保几项事项已妥当处理。Apple 的审核流程以极其严格著称，其会在各种硬件和各种条件下测试您的应用。因此，在我提交应用之前，我喜欢让应用经历类似的流程。

如今，大多数人并没有全套 iDevices 设备可用。这时 Ad-Hoc 构建就派上用场了。进行 Ad-Hoc 构建允许您将应用发送给最多 100 人，让他们在自己的设备上安装。如果可能，请尽量在多种设备上测试您的应用，至少要在 iPhone 和 iPod Touch 上测试；但如果您能接触到更多的人，请尽量获取当前已发布的每一代 iDevices 中至少一台设备。

当我寻找用户来测试我的 Ad-Hoc 构建时，我首先会去 Twitter 或 Facebook 好友那里找。如果您在这些服务中的任何一个上拥有相当规模的人脉网络，那么很可能在那些人中找到几种类型的 iDevices。因此，我通常会发送一条消息，招募志愿者帮助测试。人们通常非常乐于助人；他们喜欢在软件上架 App Store 之前就能使用的想法，这让他们感到特别。此外，可以去一些 iPhone 开发者论坛，我最喜欢的是 http://iphonedevsdk.com/forum/。这些论坛中的许多都有专门的板块，人们可以在那里申请或志愿成为 Ad-Hoc 测试人员。如果您在寻找可以当面见面并提供反馈的本地人士，可以尝试 Craigslist。寻找本地测试人员的另一个绝佳资源是 Tweetups。这些是在 Twitter 上组织的 Meetup 活动。它们通常充满了精通技术的人，他们非常乐意加入项目提供帮助。

不过，在让某人测试您的应用之前，您需要他们的 UDID（唯一设备标识符）。每部 iPhone 或 iPod Touch 都有一串独特于每台设备的字母和数字序列。示例 UDID 可能如下所示：7bkls09fqeg3674lp974xxkp42d4k301nf523jh7。我相信您在想为什么安装程序需要 UDID——这是因为 Apple 要求只有经过 App Store 批准的应用才能安装在 iPhone/iPod Touch 上。通过提供 UDID，Apple 可以授予应用在特定设备上运行的权限。这是 Apple 允许进行 beta 测试而无需批准应用每个版本的方式。

### 从测试人员处获取 UDID

您可以通过两种方式轻松从测试人员处获取 UDID。

最简单的方法是引导他们使用 Erica Sudan 的免费 Ad Hoc Helper App（http://appsto.re/adchoelper）。您的测试人员可以安装此应用，一旦运行，就会显示一个撰写邮件对话框，其中包含其 UDID 在邮件正文中。为他们提供一个发送 UDID 的电子邮件地址，他们就完成了。

获取 UDID 的另一种方法涉及使用 iTunes。

- 1. 指示您的测试人员打开 iTunes 并连接他们的手机（参见图 15-1）。
- 2. 引导他们前往右侧窗格中的“Summary”选项卡。该选项卡包含有关其手机的信息，例如名称、容量、软件版本、序列号和电话号码。
- 3. 当他们点击序列号时，将显示其设备的 UDID（参见图 15-2）。
- 4. 他们现在可以通过选择 Edit ➞ Copy 将 UDID 复制到剪贴板（参见图 15-3）。
- 5. 现在他们可以将其粘贴到电子邮件中，或使用联系表单将 UDID 发送给您。

![](img/8b5a616556444d23bb432b7d662a9d57_352_0.png)

#### 图 15-1

![](img/8b5a616556444d23bb432b7d662a9d57_352_1.png)

#### 图 15-2

![](img/8b5a616556444d23bb432b7d662a9d57_353_0.png)

#### 图 15-3

### 创建 Ad-Hoc 预配置文件

现在您已从用户处收集了 UDID，需要登录 iPhone Dev Center（http://developer.apple.com/iphone）。到达后，导航到 Devices 并选择 Add Device。参见图 15-4。

![](img/8b5a616556444d23bb432b7d662a9d57_353_1.png)

#### 图 15-4

在 Device Name 下添加您的测试人员姓名（这仅供您个人参考）。在 Device ID 下输入该用户的 UDID。如果需要添加更多用户，请点击绿色加号；否则，如果已完成，可以点击 Submit。

创建可安装在测试人员设备上的 Ad-Hoc 构建的最后一步是创建预配置文件。在 iPhone Developer Program Portal 中导航到 Provisioning > Distribution，点击 New Profile，然后为 Distribution Method 选择 Ad-Hoc。在 Profile Name 中输入您的应用程序名称（即 `monotouchapp`）。在 App Id 中选择您的应用名称。选择您希望此代码运行的所有设备，完成后点击 Submit。您需要至少点击一次 Refresh（有时 Apple 的服务器可能会延迟，您可能需要多次点击）；然后您将看到下载按钮。现在下载预配置文件。我将其保存在 MonoTouch 的 `/bin` 目录中，以便可以将所有文件放在一起；但您可以将其放在任何想要的位置。将预配置文件保存在 `/bin` 目录中，以后打包 Ad-Hoc 构建时会更方便。

### 构建应用的 Ad-Hoc 版本

您需要制作应用的特殊构建，以便与您创建的 Ad-Hoc 预配置文件配合使用，这样您的测试人员就可以在他们的设备上使用您的应用。

#### 为 Ad-Hoc 添加新配置

在制作 Ad-Hoc 构建之前，您需要为 MonoDevelop 添加一个用于分发的新配置。您必须对解决方案和解决方案中的每个项目都执行此操作。

从菜单中选择 Project > Solution Options，将显示 Solution Options 对话框。选择 Configurations 面板并单击 Add 按钮。在 New Configuration 对话框中为配置选择一个名称，例如 `AdHoc`，并确保 Platform 字段设置为 iPhone。

> 为了省去为解决方案中的每个项目执行此操作的步骤，只需勾选 Create configurations for all solution items 复选框。

#### 更改配置的签名选项

在 Project Options 对话框中，选择 iPhone Bundle Signing 面板，并使用面板顶部的下拉菜单，选择您希望编辑签名设置的配置。这应该是您在上一步中创建的配置，在此例中为 `AdHoc`。您需要对解决方案中的每个项目重复此过程。

为签名应用程序选择一个身份。这应该是您在创建分发证书时从 Apple 的 iPhone Developer 门户获得的分发身份。如果您希望 MonoDevelop 自动选择正确的身份，请选择 Distribution (Automatic)。

选择您为应用程序创建的、从 Apple 的 iPhone Developer 门户获得的 Ad-Hoc 预配置文件。MonoDevelop 仅列出与您选择的身份关联的预配置文件。

#### 自定义 Entitlements.plist

Ad-Hoc 构建与 App Store 构建的一个区别在于需要 Entitlements.plist 文件。通过选择 File ➤ New ➤ File ➤ iPhone ➤ iPhone Entitlements 向项目添加新的 Entitlements.plist 文件。然后您需要打开 Entitlements.plist 并禁用 get-task-allow 权利。这可以防止调试器附加到您的应用程序，这是 Ad-Hoc 分发所必需的。

#### 审查捆绑设置

在实际构建此应用之前，您需要审查捆绑设置以确保它们对此应用正确。为此：

- 1. 选择 iPhone Application 窗格。
- 2. 在这里，您要确保已设置显示名称和版本号，并且捆绑标识符与预配置文件中的捆绑标识符匹配。您还在此屏幕上指定 57x57 应用图标。
- 3. 现在您需要切换到 iPhone Build Signing 窗格，并将上一步中创建的 Entitlements.plist 文件添加到代码签名选项中的 Custom Entitlements 字段。请确保仅为 Ad-Hoc 分发配置执行此操作。

#### 构建项目

完成上述步骤后，您现在可以继续制作 Ad-Hoc 构建。在 MonoDevelop 中启动构建过程之前，将活动构建配置切换到您之前设置的新配置文件（AdHoc）。

然后构建项目。然后可以通过转到项目文件夹 /bin（默认位置）或您为 Ad-Hoc 配置指定的输出位置来找到构建捆绑包。这将在 MonoDevelop 的 Output 窗格中显示。您需要将应用和您创建的 Ad-Hoc 预配置文件都发送给任何您希望测试此应用的人。

#### 打包您的 Ad-Hoc 构建

您的 Ad-Hoc 构建已准备就绪；现在您需要将其实际交付给测试人员。您的测试人员需要应用和您的 Ad-Hoc 预配置文件。您有两种选择：可以为应用制作 .ipa，由 iTunes 处理解压，也可以为应用制作 .zip。

> > 如果您的测试人员使用 Windows 机器，则包含 .ipa 是首选方法，因为 iTunes 处理解压。





### The .zip Method

如果你选择了 .zip 方法，你需要向测试者发送以下内容：压缩在 .zip 文件中的 YourApp.app，以及文件 YourApp_AdHoc_Provisioning_Profile.mobileprovision。

我通常通过电子邮件将这两个文件发送给测试者。但是请注意，某些电子邮件提供商可能不允许你发送 AppName.zip，因为它包含二进制文件。如果是这种情况，请将文件上传到 FTP 服务器，并向测试者发送链接。安装 Ad-Hoc 构建版本与安装普通 iPhone 应用类似。

- 1. 如果你在电子邮件中有 .zip 和 .mobileprovision 文件，请将它们保存到方便的位置，例如桌面。
- 2. 将 .mobileprovision 文件拖放到 iTunes 中的 Library > Applications。在 Mac 上，你可以直接将其拖到程序坞中的 iTunes 图标（图 15-5 显示了 Windows 下的情况）。
- 3. 提取 .zip 文件。为此，右键单击 .zip 文件并选择 Extract All...（参见图 15-6）。逐步完成向导，通过单击 Next 接受默认值。Windows Vista 用户：内置的 Extract All... 命令会损坏应用程序，使其无法安装。你应该尝试使用其他 zip 程序（如 WinZip 或 WinRar）来提取 zip 文件。
- 4. 找到 .app 文件夹（通常是 AppName.app）（参见图 15-7）。

![](img/8b5a616556444d23bb432b7d662a9d57_356_0.png)

![](img/8b5a616556444d23bb432b7d662a9d57_356_1.png)

![](img/8b5a616556444d23bb432b7d662a9d57_356_2.png)

- 5. 将整个 .app 文件夹拖放到 iTunes 中的 Library > Applications。在 Mac 上，你可以直接将其拖到程序坞中的 iTunes 图标（参见图 15-5）。
- 6. 验证应用程序是否出现在 Library > Applications 中。请注意，它不会显示其正常图标（参见图 15-8）。

![](img/8b5a616556444d23bb432b7d662a9d57_357_0.png)

图 15-8

- 7. 在 iTunes 中，在 Devices 下选择你的设备，选择 Application 选项卡，并确保新应用程序已勾选（参见图 15-9）。

![](img/8b5a616556444d23bb432b7d662a9d57_357_1.png)

图 15-9

- 8. 现在像平常一样同步你的 iPhone/iPod Touch。同步完成后，新的 Ad-Hoc 应用将作为设备上的常规应用程序出现。

### The .ipa Method

要创建 .ipa，将你的 AppName.app 目录移动到名为 Payload 的新目录中，然后压缩 Payload 文件夹并将文件扩展名更改为 .ipa。

- 1. 如果你在电子邮件中有 .ipa 和 .mobileprovision 文件，请将它们保存到方便的位置，例如桌面。
- 2. 将 .ipa 和 .mobileprovision 文件拖放到 iTunes 中的 Library > Applications（参见图 15-5）。在 Mac 上，你可以直接将它们拖到程序坞中的 iTunes 图标。
- 3. 验证应用程序是否出现在 Library > Applications 中。请注意，它不会显示其正常图标（参见图 15-8）。
- 4. 在 iTunes 中，在 Devices 下选择你的设备，选择 Application 选项卡，并确保新应用程序已勾选（参见图 15-9）。
- 5. 同步你的设备并试用新应用！

### PREPPING FOR SUBMISSION

在你能将付费应用发布到 App Store 之前，必须采取几个步骤。首先，你必须同意所有付费应用合同，并提交你的税务和银行路由信息。为了获得最佳效果，你应该在开始开发应用之前就完成这些操作。这些合同有一个必须经过的审批流程，有时需要几周时间才能获得 Apple 的批准。

#### Building a Distribution Version of Your App

MonoTouch 团队在使 MonoDevelop 中构建分发版本的过程与 Xcode 中的过程紧密模仿方面做得非常出色，以便你可以遵循 Apple 关于构建分发版本的说明。

> 请注意，你也可以使用 Run > Debug in Xcode 命令将项目导出到 Xcode，并遵循 Xcode 中关于分发代码签名的 Apple 说明。

#### Adding a New Configuration for Distribution

在你可以制作分发构建版本之前，需要为 MonoDevelop 添加一个用于分发的新配置。你必须为解决方案和解决方案中的每个项目执行此操作。

从菜单中选择 Project > Solution Options，你将看到 Solution Options 对话框。

选择 Configurations 面板并单击 Add 按钮。在 New Configuration 对话框中为配置选择一个名称，例如 Distribution，并确保 Platform 字段设置为 iPhone。

> 再次提醒，为了省去为解决方案中的每个项目执行此操作的步骤，只需勾选 Create configurations for all solution items 复选框。

与你的解决方案一样，你将选择 Configurations 面板并单击 Add 按钮。在 New Configuration 对话框中使用与解决方案中相同的配置名称，例如 Distribution，并确保 Platform 字段设置为 iPhone，就像在解决方案中一样。

#### Changing the Signing Options for the Configuration

在 Project Options 对话框中，选择 iPhone Bundle Signing 面板，并使用面板顶部的下拉菜单，选择你希望编辑签名设置的配置。这应该是你在上一步中创建的配置，在此例中为 _Distribution_。

为你的应用程序选择签名身份。这应该是你在创建分发证书时从 Apple 的 iPhone Developer 门户获得的分发身份。如果你希望 MonoDevelop 自动选择正确的身份，请选择 Distribution (Automatic)。

选择你为应用程序创建的分发配置文件，该配置文件是你从 Apple 的 iPhone Developer 门户获得的。MonoDevelop 只列出与你选择的身份关联的配置文件。

#### Reviewing Bundle Settings

在实际构建应用程序之前，你需要审查包设置以确保它们对该应用程序是正确的。为此，选择 iPhone Application 窗格。在此过程中，确保你已设置显示名称和版本号，并且包标识符与配置文件中的包标识符匹配。你还需要在此屏幕上指定你的 57x57 应用程序图标。

#### Building the Project

完成上述步骤后，你现在可以继续制作分发构建版本。在 MonoDevelop 中启动构建过程之前，将活动构建配置切换到你之前设置的新配置文件（_Distribution_）。

然后构建项目。你可以通过进入项目文件夹 /bin 来找到构建包。你需要提交给 Apple 的全部内容是压缩在 .zip 文件中的应用程序。

> > 再次提醒，应用程序可能不在 /bin 文件夹中：它将位于你在项目选项的 Output 窗格中决定放置的任何位置。

#### Presubmission Checklist

以下清单涵盖了在提交应用程序之前需要处理的基本步骤。

- 1. 完成所有 Ad-Hoc 测试。
- 2. 在 Xcode 应用程序中，这是你需要确保更新应用程序中的 `Info.plist` 文件的地方。幸运的是，MonoDevelop 为你处理了所有这些，使用你在 Application Bundle 和 Application Signing 窗格中填写的信息。
- 3. 设置包标识符（如果你尚未设置）为 YourAppName。标识符不应包含空格或特殊字符 — 字母数字字符和连字符是可以的。
- 4. 如果你希望应用程序在实际设备上的名称与其在 MonoDevelop 中的名称不同，请也更改 Bundle Display Name。
- 5. 更新包版本。如果这是你第一次提交此应用程序，版本号可能应该是 1.0。
- 6. 确保已设置图标文件（这应该是一个 57x57 .png 文件）。
- 7. 为你的应用程序为 App Store 编写描述。应用程序上传页面说描述应该是 700 个字符或更少，但该限制似乎没有强制执行。
- 8. 为你的应用程序选择一个数字 SKU。这不能留空，并且必须是每个应用程序的唯一数字。（我通常使用 YYMM，例如 0902，但你可以使用任何你想要的数字，只要它是数字。）
- 9. 准备你的屏幕截图。你至少需要一个主屏幕截图，以及最多四个次要屏幕截图。确保它们的尺寸正确（竖屏为 320x480，横屏为 320x460）。
- 10. 准备你的 iTunes 艺术作品。这是一个 512x512 像素、72dpi 的 JPEG。它应该尽可能与你的图标艺术作品匹配 — 如果这两张图片不相似，应用程序有时会被拒绝。

### Submitting via iTunes Connect

现在你已经完成了提交前清单并处理了所有这些事项，你已准备好通过 iTunes Connect 提交应用程序。当你登录 developer.apple.com/iphone 时，右侧有一个指向 iTunes Connect 的链接。登录到 iTunes Connect 后，单击 Manage Your Applications，然后单击 Add New Application。

应用程序信息页面要求你提供应用程序名称、描述、版权信息、版本号、SKU、应用程序 URL 和支持 URL，以及支持电子邮件地址（所有这些都是必填项）。你输入的 URL 转换如下：

| ITUNES CONNECT 称其为： | 在你的应用程序 iTunes 页面上显示的内容： |
|---|---|
| Application URL | 公司名称网站 |
| Support URL | Appname 支持 |

如果这是你第一次将应用程序上传到 App Store，并且你以个人开发者身份注册，你将被问及是否要设置公司名称。请仔细考虑这一点 — 一旦设置，你将无法在不致电 Apple 并经过其电话支持线路的情况下更改它。如果你设置了公司名称，你的所有应用程序都将显示它。

应用程序上传页面是你上传内容的地方：你的应用程序（编译后的二进制文件的 .zip 文件）、iTunes 艺术作品 JPG，以及你的主屏幕截图和次要屏幕截图。上传次要屏幕截图时，你应该按照你希望它们在 App Store 中出现顺序的相反顺序上传。例如，如果你有名为 ss1.jpg、ss2.jpg、ss3.jpg 和 ss4.jpg 的屏幕截图，你将把 ss1.jpg 作为主屏幕截图，然后逐个添加 ss4.jpg、ss3.jpg 和 ss2.jpg 到次要屏幕截图字段。





你还需要在上传页面提供以下信息：

- 评级：系统会要求你为应用评级，表明其是否包含任何冒犯性材料。
- 定价与可用性：这是你设置应用价格和发布日期的地方。选择定价等级后，你会有机会审核这些信息。页面应该显示指向定价等级的链接，但如果一开始没有显示，就随便设置一个价格并让它刷新。链接应该就会出现。Apple 提供的定价等级如下：
  - 免费
  - 等级 1 — 0.99
  - 等级 2 — 1.99
  - 等级 3 — 2.99
  - 等级 4 — 3.99
  - 等级 5 — 4.99
  - 等级 6 — 5.99
  - 以此类推。
- 发布日期：默认为当天，但如果你愿意，可以将其设置为未来的某个日期。

> 当你的应用获批后，重新登录 iTunes Connect 并将发布日期重置为批准日期；这样你的应用就会出现在其类别新发布板块的顶部。如果你不这样做，当你的应用获批后，它会出现在几页之后的深处——这并不理想。

> 不过，如果你提交的是应用更新，在收到更新已获批的消息之前，不应该动动发布日期。如果你将更新的发布日期改为未来的某个时间，你当前的应用将从 App Store 中消失！

最后你会进入摘要页面，在提交应用审核之前可以审核应用的所有信息。检查确保一切看起来没问题，然后点击提交。

现在你只需要等待。Apple 的审核流程可能是个谜；你的应用可能在一周、一个月，或者永远都获不了批。他们通常会给你发邮件告知你的应用何时可以上架。（他们还会给你发那封令人畏惧的“审核时间更长”邮件，这意味着你的应用可能还要在审核中待上几周或几个月。）

### 推广你的应用

哇，经历了这一切，你的应用终于在 App Store 中了，但你的工作才只完成了一半。即使是很棒的应用，通常也不会自动畅销。在 App Store 中引起注意本身就是一项工作。本节将回顾一些方法，帮助你的应用从众多应用中脱颖而出。

#### 支持你的应用推广

当你推出应用时，需要立即准备一些支持项目：

- 网站和博客
- Twitter 账户
- Facebook 粉丝页面
- YouTube 频道

接下来的章节将简要讨论如何以最有效的方式设置这些支持，为你管理应用推广提供最佳平台。

#### 你的网站和博客

尽管你在 App Store 中有应用描述，但为每个应用至少拥有一个单页网站，真的能帮助你在潜在买家心中建立良好印象。

如果这是一个你计划持续添加新功能或继续开发的项目，我也鼓励你为此写博客。这不仅能让更多关于你的应用的内容被搜索引擎收录，还能让用户和潜在买家了解你和你的应用，让他们感觉自己是这个过程的一部分。

你的网站不仅应包含 App Store 描述中出现的截图，还应包含任何对应用重要但未能入选的额外屏幕。iPhone 应用的外观和手感是一个重要卖点，所以要突出任何能让你的应用区别于竞争对手的地方。

> 使用 Atebits 出品的优秀 SimFinger 实用工具（http://bit.ly/SimFinger）来制作展示你的应用使用情况的屏幕录像。你不仅可以将其发布在自己的网站上，还可以将其分发到视频分享网站。这可以增加你的曝光度，也有助于搜索引擎排名。

#### 你的 Twitter 账户

与用户保持可及性，对于获得好评和口碑推荐至关重要。如今大规模沟通的首选武器似乎是 Twitter，所以请确保在你的网站上醒目位置展示你的 Twitter 账户。使用你的 Twitter 账户来收集用户反馈、让用户了解最新动态、举办竞赛，以及单纯地玩得开心。你不希望你的 Twitter 账户仅仅是你博客的信息流；你需要与用户互动并参与对话。如果你没有关于自己、你的应用或接下来可能发生的事情可以分享，就寻找可能与你的应用相关或符合你的应用所聚焦细分领域的内容。通过提供这些内容，你很可能会吸引新关注者，他们可能会变成新客户。你应该尽量阅读，并在可能的情况下回复任何与你的应用相关的推文。做到这一点，不仅要查看 Twitter 上的提及标签页，还要利用 Twitter 搜索来查找你的应用名称、你自己的名字、你的公司，或任何可能与你的应用相关的内容。

> 你可能会遇到一些负面评论，也可能会遇到一些建设性批评。如果发生这种情况，不要失去冷静；尝试缓解局势，并尽你所能为反对者解决问题。这可能看起来有些过度，但一个不满意的客户很快就可能变成几条推文、一篇博客文章、几个 YouTube 视频、一些差评的 App Store 评价，而你还没意识到，这些事情就可能影响你的销售，并最终影响你的品牌。

#### 你的应用的 Facebook 页面

除了 Twitter，Facebook 也是另一个广受欢迎的社交媒体平台，许多人不仅用它与朋友和家人沟通，也用它与他们喜爱的品牌沟通。为你的应用设置一个 Facebook 粉丝页面。鼓励你的 Twitter 关注者也成为粉丝。你会发现，你会像使用 Twitter 账户一样使用粉丝页面。记住，这不仅仅是关于推送你的内容——利用这个平台与你的用户和潜在客户打开沟通渠道。

#### YouTube 频道

继续你的应用社交媒体必备之路，前往 YouTube 并为你的应用设置一个官方 YouTube 频道。用它来发布教程视频、功能演示和即将推出的版本的抢先预览。你的 YouTube 频道不像 Facebook 和 Twitter 那样侧重于与用户的双向沟通，但它同样重要，因为它可以作为你的应用的活销售页面。随着 Google 和其他搜索引擎适应了互联网用户日益增加的视频消费量，它们开始将视频作为搜索引擎结果页面的一部分，因此，带有你的应用名称和其他相关关键词的视频很可能在这些搜索查询中排名靠前。用户也很可能会去 YouTube 寻找关于某事如何工作的视频。为你的应用制作教程视频可以帮助减少支持邮件、推文、电话或论坛帖子。

#### 关键应用推广技巧

现在你已经了解了为应用搭建支持结构所需的基础知识，本节将讨论一些具体的应用推广技巧。

#### 举办竞赛

每个版本的应用你都会收到 50 个促销代码。这将允许你给予促销代码的任何人在 App Store 上兑换你的应用免费副本。所以我建议的第一件事是留出五个促销代码，并在 Twitter 上举办一个竞赛，一个简单的竞赛，用户只需要关注你并转发一条推广竞赛的消息即可。竞赛结束时，你将促销代码颁发给随机关注者或随机转发者。网站 twitRand（http://twitrand.com）是选择关注者或转发者的一种简单便捷的方式。你也可以将其改编为一个获取更多 Facebook 粉丝的竞赛。

在你赠送完所有 50 个促销代码之前，你需要留出一些并将其提交给应用评测网站：

- http://gizmodo.com
- http://arstechnica.com/apple/iphone/apps/
- http://www.macworld.com/appguide/index.html
- http://toucharcade.com
- http://appsafari.com
- http://148apps.com
- http://appadvice.com
- http://appcraver.com
- http://iphoneapplicationlist.com
- http://iphonealley.com/reviews/apps/
- http://applehoneschool.com/
- http://appvee.com
- http://apptism.com
- http://appstoreapps.com
- http://whatsoniphone.com/
- http://krapps.com/
- http://iphoneappreviews.net/
- http://dailyappshow.com
- http://freshapps.com/
- http://theiphoneappreview.com/
- http://reviewmyiphoneapp.com/





- http://appshouter.com/
- http://nativeiphoneapps.com
- http://slapapp.com/
- http://www.imedicalapps.com/
- http://apptheater.com
- http://tapcritic.com/
- http://iphoneblog.de
- http://alliphoneappsreview.com
- http://app-reciationreviews.blogspot.com
- http://ifanzone.blogspot.com/
- http://www.iusethisapp.com/
- http://www.applesauceblog.com/
- http://www.macworld.com/appguide/index.html

### 启动公关活动

许多开发者忽略的一件事是为自己的应用开展一场良好的公关活动。有几个公关网站，你可以在上面撰写新闻稿，并一键将其推送到数百或数千个网站。博客、杂志、报纸——它们都需要内容来撰写，以试图吸引读者访问自己的网站，所以请让它们轻松地撰写关于你的应用的文章。在你的公关稿中包含指向你网站的链接，以及指向媒体资料包的直接链接，在那里你可以提供应用徽标和截图的网页和打印就绪的艺术作品。不要忽视你当地的媒体渠道。当地新闻机构可能会报道你的故事；这可能不会带来大量下载，但可以增加曝光度，并为你提供可在网站上引用的内容。

### 使用应用内广告

应用内广告也可以是推广应用的好方法。许多移动广告网络提供精准的受众定向，包括年龄、性别、地理位置、类别、运营商、设备和手机型号。定价模型包括按点击付费和按互动付费。转化跟踪和报告是标准提供项。通过使用受众定向，你可以确保触达更有可能查看你的应用的人。大多数提供商还允许你选择每次点击费用或每次互动费用。做一些研究，找到能触达你目标人群并符合你预算的网络。

### 通过社交媒体网站进行营销

你不仅可以自己使用社交媒体来推广应用，还可以利用它来众筹应用的营销和推广。关于或设置视图中的“告诉朋友”功能可能是最好的销售工具。当有人向朋友或家人推荐产品时，他们购买该商品的可能性，比看到广告或商业广告时更大。我喜欢为用户提供多种方式来分享这些信息。首先，我实现电子邮件和短信分享给朋友；这让我可以利用他们的联系人，让他们立即分享自己新喜欢的应用。你让他们越容易，他们就越有可能使用它。接下来：社交媒体的大佬——没错，你猜到了——Facebook 和 Twitter。包含一些预先撰写好的简短文案和指向 App Store 中你应用的缩短链接，或者为他们留出撰写自己内容的空间。

### 总结

本章探讨了让你的应用在最终用户手机上运行的最终过程。请记住在各种真实设备上进行测试的重要性；这将帮助你避免任何技术拒绝。如果应用在真实设备上表现不正常，Apple 会迅速拒绝你的应用。

推广是你应用的关键，请确保你使用社交媒体和评测网站来最大限度地提高曝光度。在应用内包含用户联系的方式，他们越容易告诉朋友，就越有可能这么做。免费应用也可以变现；广告甚至赞助都是变现免费应用的好方法。

### 索引

#### 符号

- @（at 符号）, Objective-C, 310, 316–319
- :（冒号）, Objective-C, 312
- -（破折号）, 区域设置, 263
- +（加号）, 联系人应用程序, 133
- []（方括号）, Objective-C, 311
- _（下划线）, 区域设置, 263

#### A

- ABAddressBook, 241
- ABMutableStringMultiValue, 246
- ABNewPersonViewController, 244–245
- ABPeoplePickerNavigationController, 243–244
- ABPersonViewPerformDefaultActionEventArgs, 247–248
- ABUnknownPersonViewController, 245–247
- 加速度计, 192–195
- 准确性, 112
- AccessoryButtonTapped, 112
- 操作, 75
- 操作, MonoTouch, 24–25
- 活动指示器视图, 21
- ActivityIndicatorViewStyle, 44
- Ad Hoc 助手应用, 322
- 添加, 62, 74
- 添加子项按钮, 179
- AddAnimation, 228
- AddChild 按钮, 158
- AddButton.TouchInside, 158
- AddFilterPredicate, 251
- AddNewRows, 134–136
- AddNumberServiceClient, 97
- 通讯录, 15, 240–248
- AddressButton, 150
- AddressLabel, 149
- AddSubview, 52, 62
- AddTarget(), 293
- Ad-Hoc 构建
  - 打包, 326–329
  - 权限清单, 330–331
  - 权限测试, 321–329
  - 预配文件, 324–325
- ADO.NET, 13, 88
- AllowEditing, 221, 242
- AllowsActions, 246
- AllowsAddingToAddressBook, 246
- AllowsEditing, 210
- AllowsImageEditing, 210
- AlternativeName, 245
- 动画的, 290
- AnimatesDrop, 161
- 动画, 15, 227–231
  - UIImageView, 204–205
- AnimationStarted, 228
- AnimationStopped, 228
- 注释, GetViewForAnnotation, 161
- 注释, MapKit, 158–167
- AOT 技术, 3
- API. 参见 应用程序编程接口
- 应用广告, App Store 推广, 336
- App Store, 236, 321–337
  - MonoTouch, 12
- AppDelegate, 148, 288
  - Dismiss(), 289
  - 反向地理编码, 149

#### AppDelegate（续）

- 搜索栏, 137
- 通用应用, 301
- 应用程序, UIKit 按钮, 268
- 应用程序编程接口 (API)
  - Cocoa Touch, 14
  - 加密 API, MonoTouch, 13
  - MonoTouch, 4, 11
- ApplicationMusicPlayer, 248
- 应用程序
  - 电池寿命, 200–201
  - 集成, 233–257
  - 国际化, 261
  - 设置, 173–189
  - 第三方, 236–327
- AppName.app, 328
- ArgumentNullException, 270
- 数组, 182
- 数组节点, 属性列表编辑器, 177
- arrowDirections, 290
- ASMX Web 服务, 94–96
- AspectFill, 215
- AspectFit, 215
- ASP.NET, 16, 107
- 异步调用
  - ASMX Web 服务, 96
  - 数据, 102–105
- 属性, Objective-C, 315
- 属性检查器, 128
- 音频, 15
  - 编程, 223–227
- AutocapitalizationType, 64, 140
- AutocorrectionType, 42, 64, 140
- autorelease, 313
- AutoresizingMask, 280, 298
- AvailableMediaTypes, 218, 219
- AVAudioPlayer, 223, 224–225
- AVAudioRecorder, 226
- AveragePower (uint channel), 225
- BarStyle, 140
- 基类库, 2
- 电池寿命, 应用程序, 200–201
- BatteryState, 200–201
- bcc, mailto:, 234
- Begin, UIGestureRecognizerStates, 295
- BeginGeneratingPlaybackNotification, 251
- BeginGenerationDeviceOrientation, 196
- BeginUpdates, AddNewRows, 135
- 博客, App Store 推广, 333
- body, mailto:, 234
- 书签, UIBarButtonSystemItem, 75
- BOOL, Objective-C, 319
- bool, C#, 319
- Bordered, UIBarButtonItemStyle, 74
- Bottom, UITableViewRowAnimation, 131
- Bounces, UIScrollView, 59
- BouncesZoom, UIScrollView, 59
- 边界框, UIScreen, 52
- Bowling, Martin, 195
- btouch, Objective-C, 253–257
- 生成操作, 164
- 生成操作: 内容, 55–56

#### B

- BackForward, 58
- 背景, 41
- 栏按钮项, 22

#### C

- C#
  - 数据类型, 319
  - Objective-C, 254, 304
  - SharedAccelerometer, 193
  - UITableViewSource, 111
- CAAnimationDelegate, 228
- CABasicAnimation, 227
- CAF. 参见 核心音频格式
- CALayer, 227–228
- CalloutAccessoryControlTapped, 165
- 相机
  - 自定义, 211–212
  - UIBarButtonSystemItem, 75
  - UIImagePickerController, 209–210
- CameraOverlayView, 211
- CameraViewTransform, 212
- 取消, UIBarButtonSystemItem, 74
- 已取消, UIImagePickerController, 206
- 已取消, UIGestureRecognizerStates, 295
- CanEditRow, 130
- canEditVideoAtPath, 222
- CanGoBack, 54
- CanGoForward, 54
- CanMoveRow, 131, 132
- CanOpenURL, Google Earth, 236
- CanSendMail, 248
- CanShowCallout, 161
- 大小写敏感, localizedString, 267
- @catch(), 317
- 类别, Objective-C, 315
- cc, mailto:, 234
- 单元格, 表格, 111–114
  - 自定义, 120–122
  - 重新排序, 132–133
- CenterButton, TouchUpInside, 158
- CF. 参见 紧凑框架
- CGAffineTransform, 212
- 已更改, UIGestureRecognizerStates, 295
- 检查中, BatteryState, 200–201
- 选中标记, UITableViewCellAccessory, 112
- CIL. 参见 公共中间语言
- @class, 317
- @class CLLocationManager, 254
- 类
  - C#, 316
  - MonoTouch, 4–5, 13–15
- CLError, 146
- 已单击, UIBarButtonItems, 75
- CLLocation, 254
- CLLocationManager, 144, 150–154
- CLLocationManagerDelegate, 145, 147
- CLR. 参见 公共语言运行时
- CLS. 参见 公共语言运行时规范
- Cocoa, Objective-C, 305–306
- Cocoa Touch, 4, 14, 306
- 多彩注释, 166
- ColorsTableViewController, 126
- 组合界面, 38–39
- com.google.earth, 236
- 命令界面, 36
- 注释, localizedString, 266–267
- CommitAnimations, 230
- CommitEditingStyle, 130, 132, 133, 135
- 公共中间语言 (CIL), 4, 12
- 公共语言基础结构, 2
- 公共语言运行时 (CLR), 2
- 公共语言规范 (CLS), 2
- 公共类型系统 (CTS), 2
- 紧凑框架 (CF), 2
- 编译器指令, 310, 316–319
- 撰写, UIBarButtonSystemItem, 74
- ConnectionAutomatic, 199
- ConnectionOnDemand, 199
- ConnectionOnTraffic, 199
- ConnectionRequired, 199
- 连接选项卡, IB, 20
- 构造函数, Objective-C, 308
- 联系人应用程序, 133
- 内容, 生成操作, 164
- ContentOffset, 59
- ContentSize, 59
- contentType, 105
- 比赛, App Store 推广, 335–336
- Continue, ABPeoplePickerNavigationController, 243
- 连续手势, 294
- 控制器, IB 库, 20
- ControlStyle, 45
- 核心音频格式 (CAF), 224
- CoreData, 15
- CoreLocation, 142–154
- CountDownTimer, 70
- CoverVertical, 291
- 创建, 读取, 更新, 删除 (CRUD), 90
- CrossDissolve, 291
- CRUD. 参见 创建, 读取, 更新, 删除
- 加密 API, MonoTouch, 13
- .cs, 18
- CTS. 参见 公共类型系统
- 货币, 本地化, 272–273
- CurrentContent, 291
- CurrentContent, 272
- CurrentLocale, 265
- CurrentUICulture, 272
- customPopover, 289





### D

- 数据, 87–106
  - 异步调用, 102–105
  - 控件, 49–85
  - 分组, 114–117
  - 索引, 118
  - 移除, 93–106
  - 检索, 99–103
  - 表格, 107–140
  - 类型
    - C#, 319
    - Objective-C, 319
- Data Views 库, 20, 52–71
- DataSource, 111
- DataTable, 90
- Date, 70
- 日期, 本地化, 272–273
- 日期选择器, 21
- DateAndTime, 70
- 调试, MonoTouch, 30–31
- 调试 | iPhone, 32
- 调试 | iPhone 模拟器, 32
- 默认
  - MovieControlMode, 216
  - UITableViewCellStyle, 113
- DefaultCenter, MPMoviePlayerController, 214
- Default-LandscapeLeft.png, 283
- Default-Landscape.png, 283, 297
- Default-LandscapeRight.png, 283
- Default.png, 282, 297
- Default-Portrait.png, 283, 297
- Default-PortraitUpsideDown.png, 283
- 委托, UITableView, 111
- 委托, Objective-C, 315
- DELETE, REST, 98
- 删除
  - EditingStyleForRow, 133
  - SQLite, 92
- DeleteRows, 130, 132
- DequeueReusableAnnotation, 167
- DequeueReusableCell, 115
- DeselectRow(), 127
- DesiredAccuracy, 150
- DetailDisclosure, 113
- DetailDisclosureButton, 112
- DetailTextLabel, 113
- DetailViewController, 300
- 设备硬件, 编程, 191–202
- Dictionary 节点, 177, 180
- 数字千年版权法 (DMCA), 6
- Disabled, UIButton, 268
- Disclosure, UITableViewCellAccessory, 113
- 离散手势, 294
- Dismiss(), AppDelegate, 289
- DisplayedPerson, 246
- DistanceFilter, 150
- Distinct, LINQ, 116
- DMCA. 见 数字千年版权法
- 完成, 74
- 双字节字符, 271–272
- drawRect, 41
- @dynamic, 317

### E

- 编辑, UIBarButtonSystemItem, 74
- 编辑按钮, UITableViewController, 79
- 可编辑复选框, UITableView, 63–65
- EditingDidEndOnExit, 96
- EditingStyleForRow, 133
- 电子邮件, 234
- 空 MonoTouch 项目, MonoTouch 项目模板, 17
- End, 317
- Ended, UIGestureRecognizerStates, 295
- EndPointAddress, 97
- EndUpdates, AddNewRows, 135
- Entitlements.plist, 326
- Environment.GetFolderPath, 226
- 事件, Objective-C, 161
- 事件, C#, 315
- 基于事件的方向, 197–198
- 可扩展标记语言 (XML), 99, 239
- 扩展方法, C#, 315

### F

- Facebook, 334, 337
- FaceDown, 196
- FaceUp, 196
- Fade, 131
- Failed, UIGestureRecognizerStates, 295
- false, C#, 319
- FastForward, 75
- 文件, 所有者, 128
- Fill, ScrollingMode, 215
- .fill(), SQLiteDataAdapter, 90
- FilteredElements, 137–138
- @finally, 317
- FinishedLaunching, 7, 28, 119, 240, 300–301
  - ASMX Web 服务, 96
  - iPad, 280–281
  - UINavigationController, 124
- FinishedLoading, 266
- FinishedPickingMedia, 206
- FinishedPlaying, 225
- 灵活空格按钮, 22
- FlipHorizontal, 291
- FlurryAPI, 254
- FlurryLib, 253–257
- FlurryLibWithLocation, 253
- 字体, 40, 62
- 页脚, 119
- foreach, SQLite, 89
- FormSheet, 291
- FormSubmitted, 58
- 帧, 52
- FromFile, 204
- FromObjectAndKeys, 226
- FromString, 214, 234
- FromUrl, 225
- Full, BatteryState, 200–201
- FullScreen, 291
- 功能性标注, MapKit, 164–165

### G

- 游戏, 15
- genstrings, 274
- 地理编码, 142, 167–172
- 手势
  - 连续, 294
  - 离散, 294
  - iPad, 292–296
- GET, REST, 98
- GetCell, 116, 133
  - Accessory, 112
  - AddNewRows, 135
  - UITableViewCell, 114
  - UITableViewSource, 108
- GetComponentCount, 66
- GetRowsInComponent, 66
- GetTitle, 66
- GetViewForAnnotation, 158, 161, 167
- 全球定位系统 (GPS), 142–144
- 全球化, 260
- GoBack(), 54
- GoForward(), 54
- Google, 155
- Google Earth, 236–237
- GPS. 见 全球定位系统
- 分组
  - 属性检查器, 128
  - 表格, 119
- 分组数据, 114–117

### H

- 方位, 142, 144
- HeadingAvailable, 144
- HeadingFilter, 130
- Hidden, MovieControlMode, 216
- hiddenButton, UITableView, 230
- HideWhenStopped, 44
- Highlighted, 268
- HTML, 55–58
- HTTP, 98
- HttpWebRequest, 105
- Hybrid, MapType, 156

### I

- IB. 见 Interface Builder
- IBAction, 319
- IBOutlet, 319
- 米格尔·德·伊卡萨, 3
- id, 319
- IDE. 见 集成开发环境
- 图像, 41
- 图像
  - 编辑, 210
- Info.plist, 282
  - 本地化, 269–271
  - 照片相册, 212–213
  - 编程, 203–213
  - UITabBarItems, 77
- 图像视图, IB 库, 20
- @Implementation, 318
- 索引, 数据, 118
- indexPath, 130, 135
- IndicatorStyle, 59
- Info.plist, 144, 173–175
  - 配置, 238–239
  - 图像, 282
  - UIDeviceFamily, 279
- init, Objective-C, 310
- 初始化器, Objective-C, 308–311
- 输入与值, IB 库, 21
- 插入, EditingStyleForRow, 133
- 插入图标, 表格, 133–134
- InsertRows, 134–136
- 集成开发环境 (IDE), MonoDevelop, 16
- @interface, 318
- 接口. 另请参见 用户界面
  - C#, 316
  - 导航, 37–38
  - Objective-C, 316
- Interface Builder (IB), 8, 19–25
  - Data Views 库, 52–71
  - MonoDevelop, 19
  - UITabBarController, 76
  - UITableView, 119
  - .xib, 19
- 国际化, 259–276
- InterventionRequired, 199
- InvokeOnMainThread, 98
- .ipa, 328–329
- iPad
  - 手势, 292–296
  - 模态视图, 291–292
  - 方向, 280–282
  - 弹出视图, 284
  - 编程, 277–302
  - 启动图像, 282–283
  - UIKit, 278–279
  - UIPopover, 288–290
  - UISplitViewController, 284–287
  - UITextChecker, 279
- iPhone
  - 包签名, 325–326
  - 开发者计划, 9, 33
  - 导航式项目, 17
  - OpenGL 项目, 17
  - SDK, 8–9, 12
  - 3G, 6–7
  - 实用工具项目, 17
  - 窗口式项目, 17
- iPod 音乐集合, 248–252
- iPodMusicPlayer, 248
- IsCompatibleWithSavedPhotosAlbum, 223
- IsDirect, 199
- IsFirstResponder, 64
- IsLocalAddress, 199
- IsWWAN, 199
- ItemsPicked, 252
- ItemTemplate, 107
- iTunes, 236
  - 连接, 331

### J

- 越狱, 6
- JavaScript, 6
- JavaScript 对象表示法 (JSON), 99
- JSON. 见 JavaScript 对象表示法
- 即时编译, 2

### K

- 键, LocalizedString, 266–267
- 键路径, 动画, 227
- 关键窗口, 216
- 键盘类型
  - UISearchBar, 140
  - UITextField, 42
  - UITextView, 64

### L

- 标签, IB 库, 21
- LandscapeLeft, 196, 280
- LandscapeRight, 196, 280
- 语言, 设置, 261–263
- 语言
  - 代码, 262
  - 显示多种, 263–265
  - 翻译, 265–269
- 语言集成查询 (LINQ)
  - Distinct, 116
  - UITableViewSource, 116
  - 到 XML, 100–101
- 纬度, 142, 162
- 图层, 228
- Left, UITableViewRowAnimation, 131
- 库
  - MonoTouch 库项目, 17
  - OpenGL, 15, 17
- 库
  - 基类库, 2
  - Data Views 库, 20, 52–71
  - iPhone SDK, 9
  - MonoTouch 项目模板, 17
  - PhotoLibrary, 209
- 库窗口, IB, 20–22
- 许可证
  - iPhone SDK, 9
  - Mono 运行时, 12
- 行, UILabel, 40
- LinkClicked, 58
- 链接器, MonoTouch, 31–32
- LINQ. 见 语言集成查询
- LoadError, 53
- LoadFinished, 53
- LoadRequest(), 53
- LoadStarted, 53
- LocaleIdentifier, 265, 272
- 区域设置, 263
- Localizable.strings, 271
- 本地化
  - 应用程序图标, 271
  - 应用程序名称, 271
  - 货币, 272–273
  - 日期, 272–273
  - 图像, 269–271
  - 数字, 272–273
  - 时间, 272–273
- LocalizedDialer, 241
- LocalizedModel, 201
- LocalizedString(), 264
- LocalizedString, 266–267
- Localized.strings, 274–276
- LocationManagerDelegate, 146
- 经度, 142, 162
- .lproj, 263

### M

- mailto:, 234
- Main, 18
- 主菜单, IB, 20
- Main.cs, 18, 149
- MainScreen.Bounds, 300
- MainWindow.xib, 18, 28, 77, 169, 282
  - CoreLocation, 146
  - UINavigationController, 82, 124
- MainWindow.xib_designer.cs, 18
- MakeScale, 212
- 地图视图, 20
- Map.AddAnnotationObject(), 158
- Map.GetViewForAnnotation, 158
- MapKit, 142, 154–172
  - 标注, 158–167
  - 地理编码, 167–172
  - GetViewForAnnotation, 161
  - 反向地理编码, 149
- 映射, 15, 141–172
  - 缩放级别, 162–163
- 地图应用程序, 235
- Map_SetCenterCoordinate(), 158
- MapType, 156
- MaximumDate, 70
- MaxValue, 44
- MaxValueImage, 44
- MediaQuery, 251
- 内存管理, Objective-C, 313–314
- 消息, Objective-C, 311–313, 316
- Messaging, 253
- 方法, 105
- methodName, 255
- 方法, 311–313, 316
- MFMailComposeViewController, 248
- MinimumDate, 70
- MinimumZoomScale, 59
- MinuteInterval, 70
- MinValue, 44
- MinValueImage, 44
- MKAnnotation, 158, 161
- MKCoordinateSpan, 162
- MKMapKit, MonoTouch, 161
- MKMapView, 20, 156
  - CalloutAccessoryControlTapped, 165
  - GetViewForAnnotation, 158
  - MainWindow.xib, 169
  - MKAnnotations, 158
  - MKPinAnnotationView, 161
  - MKMapViewDelegate, 161
  - MKPinAnnotationView, 161, 167
  - MKPinViewAnnotation, 166
  - MKReverseGeocoder, 150
  - MKUserLocation, 161
- 移动开发, 7–8, 202
- 模态界面, 38
- 模态视图, iPad, 291–292
- ModalPresentationStyle, 291–292
- ModalTransitionStyle, 291
- Model, UIDatePicker, 70
- Model, 65, 201
- Mono, 2–3, 12–13
- Mono.CompilerServices.SymbolWriter.dll, 13
- Mono.Data.Sqlite, 88
- Mono.Data.Sqlite.dll, 13
- Mono.Data.Tds.dll, 13
- MonoDevelop, 3, 5, 16–19
  - IB, 19
  - MonoTouch, 12
  - 设置包, 177
  - UITableView, 108
- Mono.Security.dll, 13
- MonoTouch, 3–5
  - 加速度计, 192
  - 动作, 24–25
  - 类, 4–5, 13–15
  - 组件, 4
  - 调试, 30–31
  - 简介, 11–33
  - 库项目, 17
  - 链接器, 31–32
  - MKMapKit, 161
  - Mono, 12–13
  - 命名空间, 4–5, 13–15
  - 出口, 22–24
  - 项目模板, 17
- MonoTouch.AddressBook, 15
- MonoTouch.AddressBookUI, 15, 241
- MonoTouch.AudioToolbox, 15
- MonoTouch.AVFoundation, 15
- MonoTouch.CoreAnimation, 15
- MonoTouch.CoreFoundation, 15
- MonoTouch.CoreGraphics, 15
- MonoTouch.dll, 4
- MonoTouch.dll, 12, 14, 18
- MonoTouch.Foundation, 4, 14, 188–189, 252–253
- MonoTouch.GameKit, 15
- MonoTouch.MediaPlayer, 15, 213–215
- MonoTouch.MessageUI, 15
- MonoTouch.ObjCRuntime, 4, 253
- MonoTouch.OpenGLES, 15
- MonoTouch.StoreKit, 15
- MonoTouch.SystemConfiguration, 15
- MonoTouch.UIKit, 4, 14
- Moonlight, 16
- 更多标签, UITabBarController, 79
- MoveRow, 132, 135
- MovieControlMode, 215–218





- MPMediaPickerController, 252
- MPMediaProperty, 249
- MPMediaPropertyPredicate, 251
- MPMediaQuery, 251
- MPMoviePlayerController, 213–215
- MPMusicPlayerController, 248, 251
- mscorlib.dll, 13
- MSIL, 2
- mtouch, 12
- 多媒体, 编程, 203–231
- MultiValue, 182–183
- MyAnnotation, 158–159
- myCell, 115
- MyDetailViewController.cs, 285
- MyGeocoderDelegate, 150
- MyLocationManagerDelegate, 150
- MyMasterViewController.cs, 285
- MyScrollViewController, 77
- MyTableViewSource, 116
- MyTextViewController, 77

### N

- Name, UIDevice.CurrentDevice, 201
- 命名空间, 4–5, 13–15
- 导航
  - 接口, 37–38
  - MonoTouch 项目模板, 17
  - 表格, 123–129
- 导航栏, IB 库, 22
- NavigationController:null, 72
- NavigationController
  - .PushViewController, 129
- NavigationItem, 72
- .NET Framework, 2
  - C#, 306
  - Mono, 12–13
  - Objective-C, 15
- 网络, 199
- 新配置, Ad-Hoc 构建, 329
- NewPersonComplete, 244
- ngstrings, 274–276
- nil, Objective-C, 319
- NO, Objective-C, 319
- 无
  - ScalingMode, 215
  - UITableViewCellAccessory, 112
  - UITableViewRowAnimation, 131
- 正常, UIButton, 268
- NowPlayingItem, 249
- NSArray, 14
- NSBundle.MainBundle.BundlePath, 55–56
- NSDictionary, 226, 240
- NSError
  - AVAudioRecorder, 226
  - SaveToPhotosAlbum, 212
  - UIImageEditorController, 221
  - NSError.Code, 146
- NSIndexPath, 111, 135
- NSLocale, 265
- NSNotificationCenter, 214
- NSObject
  - AVAudioRecorder, 226
  - FlurryAPI, 254
  - iPod, 249
  - MonoTouch.Foundation, 14, 252
- NSString, 310
- NSURL
  - MonoTouch.Foundation, 253
  - MPMoviePlayerController, 214
  - Safari, 233–234
  - SystemSound, 224
  - UITextView, 57
- NSURLRequest, 57
- NSUserDefaults, 180
- null, C#, 319
- NumberOfSections, 116
- NumberOfSegments, 45
- NumberOfTabsRequired, 293
- 数字, 本地化, 272–273

### O

- 对象实例, C#, 316
- Objective-C, 111, 118, 252–257, 303–320
  - btouch, 253–257
  - C#, 254, 304
  - Cocoa, 305–306
  - 编译器指令, 316–319
  - CoreData, 15
  - 事件, 161
  - 初始化器, 308–311
  - 内存管理, 313–314
  - 消息, 311–313, 316
  - 方法, 311–313
  - MonoTouch, 11
  - MonoTouch.Foundation, 252–253
  - MonoTouch.ObjCRuntime, 253
  - .NET Framework, 15
  - 引用计数, 313–314
- 开放图形库 (OpenGL), 15, 17
- OpenGL. 参见 开放图形库
- OpenTK, 5, 15
- OpenURL, 233
- @optional, 318
- 整理, UIBarButtonSystemItem, 75
- 方向, 196–198
  - 基于事件, 197–198
  - iPad, 280–282
  - 静态, 196–197
- 其他, UIWebViewNavigationType, 58
- 所有者, 文件, 128

### P

- 页面控件, IB 库, 21
- PageSheet, 291
- 分页, UIScrollView, 60–61
- PartialCurl, 291
- 密码, 181
- 密码, 181
- PathForResource(), 264
- PathForResource, 269–270
- Pause(), 225
- 暂停, UIBarButtonSystemItem, 75
- 峰值功率 (单位声道), 225
- PerformDefaultAction, 247
- 人物, ABPeoplePickerNavigationController, 244
- 照片集, 212–213, 222–223
- PhotoLibrary, 209
- 选择器视图, 21
- 占位符, 42, 140
- 普通, 74, 119
- 播放, 75, 213–215
- Play(), 225
- PlayAlertSound, 224
- PlaySystemSound, 224
- plist, 239
- 弹出视图, 288, 289
  - iPad, 284
  - PresentFromRect, 290
- 竖屏, 196, 280
- PortraitUpsideDown, 196, 280
- 可能, UIGestureRecognizerStates, 295
- POST, 98, 104–105
- PR 活动, App Store 推广, 336
- PreferenceSpecifiers, 178, 179, 184
- PreferredLanguages, 265
- PrepareToPlay(), 225
- PresentFromBarButtonItem, 289
- PresentFromRect, 290
- PreviousRun, 195
- @private, 318
- ProcessHttpResponseAndForget(), 105
- 进度视图, 21
- 项目选项, iPhone 包签名, 325–326
- ProjectApiKey.txt, 253
- 提示, UISearchBar, 140
- 属性, ABPersonViewPerformDefaultActionEventArgs, 247–248
- @property, 318
- 属性列表编辑器, 177–179
  - MultiValue, 182–183
  - PSTextFieldSpecifier, 181
  - 另存为, 265
- @protected, 318
- @protocol, 318
- 协议, Objective-C, 316
- 接近传感器, 198
- ProximityState, 198
- PSGroupSpecifier, 179
- PSTextFieldSpecifier, 181
- PSToggleSwitchSpecifier, 184
- @public, 318
- PushViewController, 126
- PUT, REST, 98

### Q

- 石英 2D 图形, 15

### R

- 无线电接口, 37
- Reachable, 199
- README.txt, 253
- 接收者, Objective-C, 316
- 已识别, UIGestureRecognizerStates, 295
- 矩形, PresentFromRect, 290
- 重做, UIBarButtonSystemItem, 74
- 引用计数, Objective-C, 313–314
- 引用文件夹, 18
- 刷新, UIBarButtonSystemItem, 75
- 区域, 162, 164
- 区域代码, 262
- 区域格式, 设置, 261–263
- RegionDidChange, 161
- RegionThatFits, 164
- 释放, Objective-C 引用计数, 313
- Release |iPhone, 32
- release |iPhone Simulator, 32
- RELEASE_NOTES.txt, 253
- 重新加载, 58, 75
- ReloadComponent, 68
- ReloadData, 135
- 远程数据, 93–106
- Repeater, 107
- 回复, UIBarButtonSystemItem, 75
- 表述性状态转移 (REST), 98–99, 102–103
- @required, 318
- 必需, 268
- ResignFirstResponder(), 64, 96
- REST. 参见 表述性状态转移
- 保留, 313
- ReturnKey, 42
- ReturnKeyType, 64
- 返回, 161
- reuseIdentifier "mypin", 167
- 反向地理编码, 142, 149–150
- 倒带, 75
- 右, UITableViewRowAnimation, 131
- Root.plist, 178
- RootViewController.xib, 82, 124, 126
- 圆角矩形按钮, 21
- 行, 111, 116
- 行, 表格, 130–136
- rows.Add(), AddNewRows, 135
- RowSelected, 112, 116, 125, 133, 301
- RowsInSection, 108, 116
- 运行时, Objective-C, 253

### S

- Safari, 6, 233–234
- 卫星, MapType, 156
- 保存, UIBarButtonSystemItem, 74
- 另存为, 属性列表编辑器, 265
- 已保存, UIImageEditorController, 221
- SavedData, SQLite, 91
- SavedPhotosAlbum, 209
- SaveToPhotosAlbum, 212–213, 223
- ScalesPageToFit, 53, 57
- ScalingMode, 215–218
- 滚动视图, 20
- ScrollsToTop, 62
- 搜索, UIBarButtonSystemItem, 75
- 搜索栏
  - IB 库, 22
  - 表格, 136–140
- 搜索栏和搜索显示控制器, IB 库, 22
- 搜索显示控制器, 108
- 节, 111, 116
- SectionIndexTitles, 118
- sectionTitles, 116
- 安全字段, 设置, 181–182
- SecureTextEntry, 42
- 分段控件, 21
- 已选中, 66, 68, 268
- Selector, 253, 293, 294
- 选择器, Objective-C, 316
- SelectPerson, 243
- SetDate(), 70
- SetEditing, 131–132
- 设置, 175–189
  - 应用程序, 176–188
  - 语言, 261–263
  - MonoTouch.Foundation, 188–189
  - 属性列表编辑器, 177–179
  - 读取, 188–189
  - 区域格式, 261–263
  - 安全字段, 181–182
  - 滑块, 185–188
  - 切换开关, 183–184
  - 更新, 189
- 阴影, 41
- SharedAccelerometer, 193
- SharpDevelop, 3
- ShouldAutorotateToInterfaceOrientation, 197, 280, 298
- ShouldPerformDefaultAction, 247
- ShouldReloadForSearchString(), 138
- ShouldStartLoad, 57
- ShowCameraControls, 211, 219
- ShowSelectionIndicator, 65
- ShowUserLocation, 156
- Silverlight, 13–14, 16
- SimFinger, 333
- 简单对象访问协议 (SOAP), 94–98
- 模拟器, 9
- Skype, 237
- 滑块, IB 库, 21
- 滑块, 设置, 185–188
- sms:, 235
- SOAP. 参见 简单对象访问协议
- 社交媒体网站, App Store 推广, 336–337
- Sort(), 116
- SortedDictionary, 116
- SplitViewController, 300
- SQLite, 87–93
  - MonoTouch, 13
  - SQL 语句, 90–92
  - 表格, 89
  - 升级, 92–93
- SQLiteConnection, 90
- SQLiteDataAdapter, 90
- 标准, MapType, 156
- Start(), MKReverseGeocoder, 150
- StartAnimation, 204
- StartUpdatingLocation(), 145
- StartUpdatingLocation, HeadingButton.TouchUpInside, 148
- 静态电池状态, 200–201
- 静态方向, 196–197
- 静态行内容, 表格, 127–129
- Stop(), AVAudioPlayer, 225
- 停止, UIBarButtonSystemItem, 75
- StopAnimating, 204
- StopLoading, 75
- StopUpdatingHeading(), 146
- 字符串, 字典节点, 180
- 字符串, Objective-C, 310
- @string, 317
- .strings, 264
- 样式, FinishedLaunching(), 119
- 主题,mailto:, 234
- 副标题, 113, 133
- 苏丹, 埃丽卡, 322
- 滑动, 表格, 130–131
- 开关, IB 库, 21
- @synthesize, 319
- 系统信息, 201–202
- System.Core.dll, 13
- System.Data.dll, 14
- System.dll, 13
- System.Globalization, 260, 261
- System.Json.dll, 14
- System.Linq, 14
- SystemName, 201
- System.ServiceModel.dll, 14
- SystemSound, 223–224
- System.String, 310
- System.Transactions.dll, 14
- SystemVersion, 202
- System.Web, 8
- System.Web.Services.dll, 14, 94





- System.Xml.dll, 14
- System.Xml.Linq.dll, 14

### T

- 标签栏, 22
- 标签栏项目, 22
- TabBarController:null, 72
- TabBarItem, 72
- table, LocalizedString, 267
#### 表格
- AddNewRows, 134-136
- cells, 111-114
- 自定义, 120-122
- 重新排序, 132-133
- 数据, 107-140
- 删除, 130-131
- 编辑模式, 131-132
- 分组式, 119
- 插入图标, 133-134
- 导航, 123-129
- 普通式, 119
- 行, 130-136
- 搜索栏, 136-140
- SQLite, 89
- 静态行内容, 127-129
- 滑动, 130-131
- UINavigationController, 123-125
- 表格视图, 20
- 表格视图单元格, 20
- TakePicture, 211
- TDS 协议, 13
- tel:, 234
- TelephoneNo, 241
#### 文本
- UILabel, 40
- UISearchBar, 140
- UITextField, 42
- text, Objective-C, 313
- 文本字段, IB 库, 21
- 短信, 235
- 文本视图, IB 库, 20
- TextAlignment, 40, 42, 62
- TextColor, 40, 41, 42, 62
- TextLabel, 113
- 第三方应用程序, 236-237
- @throw, 319
- 时间, UIDatePicker, 70
- 时间, 本地化, 272-273
- Timestamp, CoreLocation, 154
#### 标题
- PSGroupSpecifier, 179
- UIViewController, 41
- UIViewController, 72
- TitleForDeleteConfirmation, 130
- TitleForFooter, 119
- TitleForHeader, 116
- TODO, 125, 158
- 切换开关, 设置, 183-184
- .toList(), LINQ, 101
- 工具栏, 300
- ToolbarItems, 72
- Top, UITableViewRowAnimation, 131
- TouchUpInside, 292
- TransientConnection, 199
- 翻译, 语言, 265-269
- Translation, UIPanGestureRecognizer, 295
- Trash, UIBarButtonSystemItem, 75
- true, C#, 319
- @try, 319
- Twitter, App Store 推广, 333-334, 337

### U

- UDID。参见 唯一设备标识符
- UI。参见 用户界面
- UIActivityIndicatorView, 21, 22, 44
- UIAlertView, 38
- UIApplication, 237
- UIApplicationLaunchOptionsSourceApplicationKey, 240
- UIApplicationLaunchOptionsURLKey, 240
- UIApplication.SharedApplication, 240
- UIBarButtonItem, 22
- UIBarButtonItem, Clicked, 75
- UIBarButtonItem.Style, 74
- UIBarButtonSystemItem, 74-75
- UIButton, 21, 40-42, 54, 230, 268-269
- UIButton.TouchDown, 129
- UIControl, 165
- UIControlState, 268
- UIDatePicker, 21, 69–71
- UIDatePickerMode, 70
- UIDevice, 201–202
- UIDeviceBatteryStateDidChangeNotification, 201
- UIDevice.CurrentDevice, 199, 201–202
- UIDeviceFamily, 279
- UIDeviceOrientationDidChangeNotification, 197
- UIGestureRecognizer, 293
- UIGestureRecognizerStates, 295
- UIImage, 204, 212–213
- UIImagePicker, 194–195
- UIImagePickerController, 206–208, 218–219
- AllowEditing, 221
- Camera, 209–210
- CameraViewWTransform, 212
- UIImagePickerControllerCropRect, 208
- UIImagePickerControllerEditedImage, 208, 210
- UIImagePickerControllerMediaType, 208, 219
- UIImagePickerControllerMediaURL, 208, 219
- UIImagePickerControllerOriginalImage, 208
- UIImagePickerControllerSourceType, 209
- UIImageView, 20, 203–206, 249
- UIInterfaceOrientation, 175
- UIKit, 254, 278–279, 313
- UILabel, 21, 39–40, 128, 230, 310
- UILongPressGestureRecognizer, 293, 294
- UINavigationBar, 22
- UINavigationController, 37, 82–85, 123–125, 298, 300
- UINavigationItem, 22
- UIPageControl, 21, 46
- UIPanGestureRecognizer, 293, 295
- UIPicker, 192, 194–195
- UIPickerView, 21, 65–69
- UIPickerViewModel, 66, 68
- UIPinchGestureRecognizer, 293–295
- UIPopover, 288–290
- UIPrerenderedIcon, 175
- UIProgressView, 21
- UIRequiredDeviceCapabilities, 144
- UIRequiresPersistentWiFi, 175
- UIRotationGestureRecognizer, 293
- UIScrollView, 20, 58–61, 280
- UISearchBar, 22, 108, 140, 169
- UISearchBarController, 137
- UISearchBarDelegate, 170
- UISearchDisplayController, 22, 137
- UISearchDisplayDelegate, 138–139
- UISegmentedControl, 21, 45–46
- UISlider, 21, 44
- UISplitViewController, 284–288
- UISplitViewControllerDelegate, 286–287
- UIStatusBarHidden, 174–175
- UISwipeGestureRecognizer, 293
- UISwitch, 21, 43, 184
- UITabBar, 22, 37
- UITabBarController, 76–82
- UITabBarItem, 22, 50
- UITabBarSystemItem, 78–79
- UITabController, 79
- UITableCell, 101
#### UITableView, 20, 107–108
- DetailDisclosureButton, 112
- IB, 119
- LINQ, 101
- MonoDevelop, 108
- Objective-C, 111
- PSGroupSpecifier, 179
- Row, 116
- 搜索栏, 137
- Section, 116
- SetEditing, 131–132
- UITableViewSource, 115
- UITableViewCell, 20, 107, 114
- UITableViewCellAccessory, 112–113
- UITableViewCellStyle, 113
- UITableViewIndexSearch, 118
- UITableViewRowAnimation, 131
- UITableViewSource, 108, 130
- C#, 111
- LINQ, 116
- 搜索栏, 137
- UITableView, 115
- UITableViewSource, 108
- UITapGestureRecognizer, 293
- UITextChecker, 279
- UITextField, 21, 42–43
- UITextView, 20, 61–65, 151, 280
- UIToolbar, 22, 36, 73–76
- UIVideo, 223
#### UIVideoEditorController, 221–223
#### UIView, 21, 52
- 动画, 229–231
- Layer, 228
- UIView (frame), 52
- UIViewAutoresizing, 281
- UIViewController, 20, 37, 72, 280
- MonoTouch.Foundation, 14
- 弹出视图, 289
- UIWebView, 20, 52–58, 75
- UIWebViewNavigationType, UIWebView, 57–58
- UIWindow, 21, 51
- Undo, UIBarButtonSystemItem, 74
- 唯一设备标识符 (UDID), 322
- UniqueIdentifier, 202
- 通用应用, 296–302
#### 未知
- BatteryState, 200–201
- 方向, 196
- Unplugged, BatteryState, 200–201
- 更新, SQLite, 92
- UpdatedHeading, 146
- UpdatedLocation, 146, 151
- UpdateInterval, 194
- UpdateMeters(), 225
- UrbanSpoon, 194–195
- Url, 104
#### 用户界面 (UI), 35–47
- Acceleration, 194–195
- 组合界面, 38–39
- 命令界面, 36
- 模态界面, 38
- 导航界面, 37–38
- 单选按钮界面, 37
- UserCancelled, 221
- UserInteractionEnabled, 156
- UserLocation, 158
- UTF-8, 173

### V

- value, LocalizedString, 266–267
- Value1, UITableViewCellStyle, 113
#### Value2
- GetCell, 133
- UITableViewCellStyle, 113
- ValueForProperty, 249
- Values, Array, 182
- var/object, C#, 319
- Velocity, UIPanGestureRecognizer, 295
- VES。参见 虚拟执行系统
- vibration, PlaySystemSound, 224
#### 视频, 15
- 编辑, 221–223
- 照片库, 222–223
- 选择, 218–219
- 播放器自定义, 215–218
- 编程, 213–223
- 录制, 219–221
- VideoMaximumDuration, 222
- VideoPath, 221
- VideoQuality, 222
- 视图, 50–52
- view, PresentFromRect, 290
- 视图接口定义, 83, 126
- 视图窗口, 20, 21
- ViewDidLoad, 72, 131, 230
- ViewPort, 301
- ViewWillAppear, 72
- ViewWillDisappear, 72
- 虚拟执行系统 (VES), 2
- 虚拟机, .NET Framework, 2
- VisualizingStackPanel, 115
- Visual Basic, 2
- Visual Studio, 16
- Visual Studio .NET, 2
- VolumeOnly, 216

### W

- WCF。参见 Windows Communication Foundation
- Web 服务, MonoTouch, 14
- Web 服务描述语言 (WSDL), 94
- Web 视图, 20
- WhereButton.TouchUpInside, 148
- 窗口, IB 库, 21
- 窗口, 50–52
- window, UINavigationController, 300
- Windows Communication Foundation (WCF), 14, 96–98
- 窗口、视图和栏, IB 库, 21
- WSDL。参见 Web 服务描述语言

### X

- XDocument.Load(), 101
- XElement, 100
- XIB。参见 基于 XML 的 Interface Builder
- .xib, 19
- XML。参见 可扩展标记语言
- 基于 XML 的 Interface Builder (XIB), 18
- XYZ 坐标系, 加速度, 192
- XBOX, 2
- Xcode, 8, 272

### Y

- YES, Objective-C, 319
- YouTube, 235–236, 334

### Z

- .zip, 327–328
- 缩放级别, 映射, 162–163
- ZoomEnabled, 156
- ZoomScale, 59

