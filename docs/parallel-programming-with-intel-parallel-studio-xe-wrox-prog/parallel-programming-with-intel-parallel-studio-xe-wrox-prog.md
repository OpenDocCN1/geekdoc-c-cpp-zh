# Intel Parallel Studio XE 并行编程





## 关于作者

**斯蒂芬·布莱尔-查佩尔**在过去 15 年一直在英特尔软件与服务部（SSG）工作。在英特尔任职期间，斯蒂芬曾作为开发人员在编译器团队工作，最近则担任技术咨询工程师，帮助用户充分利用英特尔软件工具。在加入英特尔之前，斯蒂芬是总部位于德国的编译器和调试器公司 CAD-UL 英国办事处的总经理。在 CAD-UL 期间，斯蒂芬主要负责英国的技术支持。他在此期间参与的项目包括图形化链接器的设计与规范；为程序员开发和讲授保护模式编程课程；以及为电信、汽车和嵌入式等多个行业的众多公司提供支持。

斯蒂芬最初在 Matthew Boulton 技术学院学习电子技术，后来在伯明翰城市大学（BCU）学习应用软件工程，并最终在那里任教。工作之余，斯蒂芬是当地教堂伯明翰公牛环广场圣马丁教堂（St Martin in the Bull Ring, Birmingham）的常驻贡献者，在那里他弹管风琴、布道，并偶尔主持礼拜。

**安德鲁·斯托克斯**是英国伯明翰城市大学（BCU）软件与电子学退休讲师。任教之前，安德鲁在研究和商业领域担任软件开发人员。他最初在 20 世纪 80 年代于剑桥大学工程实验室开始软件开发工作，在那里他开发了用于扫描电子显微镜的软件。这些软件开发工作在商业领域继续进行，他在那里开发了支持有限元分析软件包的图形程序。

在 BCU 任职期间，安德鲁开发了许多软件仿真工具，包括用于人工神经网络仿真、CPU 仿真、处理器设计、代码开发工具和 PROLOG 专家系统的程序。退休后，安德鲁继续关注这些软件领域，对游戏编程（例如 3-D 国际象棋，其中并行编程至关重要）有着浓厚的兴趣。除了计算机，安德鲁是一位热心园丁，尤其喜爱典型英式花园的鲜艳色彩。

## 关于技术编辑

**基图尔·加内什**是英特尔高级技术咨询工程师，过去 7 年多来一直为针对英特尔架构的各种软件产品提供咨询、支持和培训。此前，他在英特尔工作了 6 多年，主要设计和开发用于英特尔芯片设计数据破碎的软件。在 13 多年前加入英特尔之前，基图尔在 EDA 行业开发商业软件超过 10 年。基图尔拥有计算机科学硕士（M.S.）、工业工程硕士（M.S.）和机械工程学士（B.S.）学位。

**巴勃罗·哈尔珀恩**是英特尔公司高级软件工程师，在并行运行时库团队工作。他是 C++ 标准委员会成员，并参与制定了最近的 C++11 标准修订版。巴勃罗是广受好评的书籍 *从零开始学 C++ 标准库* 的作者，也是论文 *归约器与其他 Cilk++ 超对象* 的合著者，该论文荣获 2009 年 ACM SPAA 最佳论文奖。他在软件行业拥有三十多年的经验，精通 C++、语言和编译器设计、大规模开发与测试以及网络管理协议。在此期间，他开发并讲授了面向初学者和高级学员的 C++ 编程课程。他目前与妻子和两个孩子居住在新罕布什尔州。





## CREDITS

**获取编辑**
保罗·里斯

**项目编辑**
约翰·斯利夫

**技术编辑**
基图尔·加内什
巴勃罗·哈尔珀恩

**制作编辑**
丹尼尔·斯克里布纳

**文案编辑**
金·科弗

**编辑经理**
玛丽·贝丝·韦克菲尔德

**自由职业编辑经理**
罗斯玛丽·格雷厄姆

**市场部副总监**
大卫·梅休

**市场经理**
阿什莉·祖彻

**业务经理**
艾米·奈斯

**制作经理**
蒂姆·泰特

**副总裁兼执行集团出版人**
理查德·斯瓦德利

**副总裁兼执行出版人**
尼尔·埃德

**副出版人**
吉姆·米纳特尔

**封面项目协调员**
凯蒂·克罗克

**校对员**
马克·史蒂文·朗

**索引编制员**
罗伯特·斯旺森

**封面设计师**
莱安德拉·杨

**封面图像**
© 奥兰多·罗苏 / iStockPhoto

## ACKNOWLEDGMENTS

首先，我们要感谢我们的家人和朋友在我们撰写本书期间给予支持和耐心。

我们要感谢 Wrox 的每一个人给予我们这个机会。感谢获取编辑保罗·里斯，他最初要求我们撰写本书；致谢项目编辑约翰·斯利瓦，没有他的帮助和指导，本书将无法完成；致谢文案编辑金·科弗；致谢技术编辑基图尔·加内什和巴勃罗·哈尔珀恩，他们及时的建议帮助很大；以及加松·希拉，他通过提供进一步的技术审阅予以协助；以及图形部门的所有人员，感谢你们对所有图表的工作。

我们要特别感谢为本书做出贡献的人，特别是马克·戴维斯，他撰写了第 10 章“并行顾问驱动设计”；以及弗雷德·泰德斯基，他撰写了第 11 章“调试并行应用程序”。

我们还要感谢那些允许我们在案例研究中撰写他们经验的人。感谢拉尔斯·彼得斯·恩德森和哈瓦德·格拉夫在第 13 章“世界上第一个数独‘三十九’”中的工作；致谢扬·戈兰斯基博士，他为第 14 章“并行编程天堂的九个技巧”提供了意见；以及汉斯·帕布特，他为第 15 章“CERN 碰撞器中的并行轨道拟合”提供了帮助。

我们的感谢也送给来自 Intel 的众多同事，他们不辞辛劳地审阅了不同章节——特别是勒文特·阿基尔、伯恩特·安德松、朱利安·霍恩、马丁·科登、马克西姆·德米特琴科、马克斯·多梅卡、休伯特·哈伯斯托克、马库斯·梅茨格、马克·萨巴希和托马斯·齐皮利斯。

最后，感谢詹姆斯·赖因德斯，他鼓励撰写本书，并慷慨提供了前言。

— 斯蒂芬·布莱尔-查佩尔 安德鲁·斯托克斯

## 前言

从真实示例中学习可以过滤理论干扰，并注入不那么光鲜的现实。真实的经验和示例帮助我们看到什么最重要。

在这本书中，我很高兴 Stephen 分享了他从访谈中获得的技巧，以了解如何真正使用工具并开发并行代码。结果是一本书，其价值并不单纯从浏览目录中就能看出。

例如，我知道数据布局对并行处理数据的能力有至关重要的影响，但我喜欢通过真实示例来获得说服力。数据布局的话题，例如需要使用“结构化数组”（SOA）而不是“结构数组”（AOS）（SOA vs. AOS），由 Stephen 在“CERN 对撞机中的平行轨道拟合”访谈（第 15 章）中提出挑衅性问题“如果你重新做这个项目，你会有什么不同的做法吗？”而被提到前所未有的高度。作为回应，受访开发者强调了数据模型对获得高效并行程序的重要性。“世界上第一个数独‘三十九’”（第 13 章）强调，“花费的大部分时间都用于重构代码，以便不同运行任务之间减少数据共享。”

并行性的无处不在影响着当今编程的方方面面。Stephen 的工作让我受到鼓舞，它逐方面讲解，而不仅仅是编码。涵盖发现、调试和调优问题对于理解并行编程的挑战至关重要。我希望这本书能激励所有阅读它的人。

> “思考并行。”

-JAMES REINDERS
Intel 并行布道师，总监
俄勒冈州波特兰，
2012 年 3 月

## 简介

当今销售的几乎所有计算机都配备多核处理器，但只有少数应用程序是为利用额外核心而编写的。大多数程序员都在赶进度。最近与一组高级编程工程师的咨询揭示了采用并行性的三大障碍：旧版代码移植的挑战、教育的缺乏以及合适的编程工具的缺乏。本书有助于解决其中一些障碍。

本书旨在帮助你使用 Intel Parallel Studio XE 编写利用多核 CPU 最新特性的程序。借助本书，你应该能够编写出快速、安全且并行的代码。除了帮助你编写并行代码外，一些章节还涵盖了你可以在代码开发中使用的其他优化主题，无论你是否在开发并行代码。大多数章节都包含实践活动，可帮助你应用所解释的技术。

## 本书适合人群

如果你正在编写并行代码或有兴趣编写并行代码，本书适合你。目标读者包括：

- > 正在为其代码添加并行性的 C 和 C++ 开发人员。所需技术技能为“中级”到“高级”。C 编程知识是先决条件。
- > 寻求获得使代码并行化实践经验的学生和学者。
- > Intel Parallel Studio XE 的所有者和用户。

## 本书涵盖内容

本书使用 Parallel Studio XE 2011 编写，展示了如何对代码进行性能分析、优化和并行化。通过阅读本书，你将学习如何：

- > 分析应用程序以确定实现并行性的最佳位置。
- > 使用多种语言扩展/标准实现并行性。
- > 检测并纠正难以发现的并行错误。
- > 调优并行程序。
- > 编写更安全的代码。
- > 使用编译器开关创建利用最新 CPU 扩展的优化代码。

## 本书结构

本书包含以下部分：

- - 第一部分：并行性简介
- - 第二部分：使用 Parallel Studio XE
- - 第三部分：案例研究

除前两章外，本书中的每一章都提供实践活动。这些活动是本书的重要组成部分，尽管你可以在不完成它们的情况下阅读本书。

第 6 章至第 9 章旨在按顺序使用，展示了如何使用经过充分验证的四步方法（分析、实现、错误检查和调优）向代码添加并行性。并行性示例使用 Cilk Plus、OpenMP 和 Threading Building Blocks 提供。

案例研究基于较大的项目，并展示了如何使用 Parallel Studio XE 对其进行并行化。

## 使用本书所需条件

使用本书需要以下内容：

- Intel Parallel Studio XE。你可以从 Intel 软件评估中心下载评估版 (http://software.intel.com/en-us/articles/intel-software-evaluation-center/)。
- 如果你使用 Windows：
  - Visual Studio（非 Express 版）2005、2008 或 2010 版本
  - Windows XP、Windows 2008 或 Windows 7
- 如果你使用 Linux：
  - GNU GCC 编译器开发工具的安装
  - Debian® 6.0；Red Hat Enterprise Linux® 4（已弃用）、5、6；SUSE Linux Enterprise Server® 10、11 SP1；或 Ubuntu® 10.04
- 基于 IA-32 或 Intel 64 架构处理器的 PC，需支持 Intel Streaming SIMD Extensions 2（Intel SSE2）指令（Intel Pentium 4 处理器或更高版本），或兼容的非 Intel 处理器。如果你使用非 Intel 处理器，将无法执行第 12 章“使用 VTune Amplifier XE 进行基于事件的分析”中的活动。




## CONVENTIONS

## 约定

To help you get the most from the text and keep track of what's happening, we've used a number of conventions throughout the book.

为了帮助您充分利用本书内容并跟踪正在发生的事情，我们在全书中使用了一系列约定。

> Boxes with a warning icon like this one hold important, not-to-be-forgotten information that is directly relevant to the surrounding text.

> 带有警告图标的方框（如本示例）包含与周围文本直接相关的重要、不可遗忘的信息。

> The pencil icon indicates notes, tips, hints, tricks, and asides to the current discussion.

> 铅笔图标表示与当前讨论相关的注释、提示、技巧和旁白。

As for styles in the text:

关于文本中的样式：

- We italicize new terms and important words when we introduce them.

- 引入新术语和重要词汇时，我们会将其以斜体显示。

- We show keyboard strokes like this: Ctrl+A.

- 我们这样显示键盘按键：Ctrl+A。

- We show filenames, URLs, and code within the text like so: persistence.properties.

- 我们在文本中这样显示文件名、URL 和代码：persistence.properties。

- We present code in two different ways:

- 我们以两种不同的方式呈现代码：

```
We use a monofont type with no highlighting for most code examples.
We use bold to emphasize code that is particularly important in the present context or to show changes from a previous code snippet.
```

## SOURCE CODE

## 源代码

As you work through the examples in this book, you may choose either to type in all the code manually, or to use the source code files that accompany the book. All the source code used in this book is available for download at www.wrox.com. When at the site, simply locate the book's title (use the Search box or one of the title lists) and click the Download Code link on the book's detail page to obtain all the source code for the book. Code that is included on the Web site is highlighted by the following icon:

在学习本书中的示例时，您可以选择手动输入所有代码，或使用随书提供的源代码文件。本书中使用的所有源代码均可在 www.wrox.com 下载。进入网站后，只需找到本书的标题（使用搜索框或标题列表之一），然后在图书详情页单击“下载代码”链接，即可获取本书的所有源代码。网站上包含的代码由以下图标突出显示：

![](img/6cf231bd95f5ddb5207149d4a602ff55_30_0.png)

Listings include the filename in the title. If it is just a code snippet, you'll find the filename in a code note such as this:

清单在标题中包含文件名。如果只是代码片段，您会在类似这样的代码注释中找到文件名：

```
Code snippet filename
```

Because many books have similar titles, you may find it easiest to search by ISBN; this book's ISBN is 978-0-470-89165-0.

由于许多书籍的标题相似，按 ISBN 搜索可能最为方便；本书的 ISBN 是 978-0-470-89165-0。

Once you download the code, just decompress it with your favorite compression tool. Alternately, you can go to the main Wrox code download page at www.wrox.com/dynamic/books/download.aspx to see the code available for this book and all other Wrox books.

下载代码后，只需使用您喜欢的压缩工具将其解压缩。或者，您可以访问 Wrox 代码下载主页 www.wrox.com/dynamic/books/download.aspx，查看本书及所有其他 Wrox 图书提供的代码。

## ERRATA

## 勘误

We make every effort to ensure that there are no errors in the text or in the code. However, no one is perfect, and mistakes do occur. If you find an error in one of our books, like a spelling mistake or faulty piece of code, we would be very grateful for your feedback. By sending in errata, you may save another reader hours of frustration, and at the same time, you will be helping us provide even higher-quality information.

我们会尽全力确保文本和代码中没有错误。然而，没有人是完美的，错误确实会发生。如果您在我们的某本书中发现错误（例如拼写错误或有缺陷的代码片段），我们将不胜感激地接收您的反馈。通过提交勘误，您可能会为其他读者节省数小时的沮丧时间，同时，您也将帮助我们提供更高质量的信息。

To find the errata page for this book, go to www.wrox.com and locate the title using the Search box or one of the title lists. Then, on the book details page, click the Book Errata link. On this page, you can view all errata that have been submitted for this book and posted by Wrox editors. A complete book list, including links to each book's errata, is also available at www.wrox.com/misc-pages/booklist.shtml.

要查找本书的勘误页面，请访问 www.wrox.com，并使用搜索框或标题列表之一查找书名。然后，在图书详情页上，单击“图书勘误”链接。在此页面上，您可以查看已提交并由 Wrox 编辑发布的本书所有勘误。包含每本书勘误链接的完整图书列表也可在 www.wrox.com/misc-pages/booklist.shtml 上查阅。

If you don't spot “your” error on the Book Errata page, go to www.wrox.com/contact/techsupport.shtml and complete the form there to send us the error you have found. We'll check the information and, if appropriate, post a message to the book's errata page and fix the problem in subsequent editions of the book.

如果您在“图书勘误”页面上未发现“您的”错误，请访问 www.wrox.com/contact/techsupport.shtml 并填写表格，将您发现的错误发送给我们。我们会检查信息，如果合适，会在本书的勘误页面发布消息，并在后续版本中修复该问题。

## P2P.WROX.COM

## P2P.WROX.COM

For author and peer discussion, join the P2P forums at p2p.wrox.com. The forums are a web-based system for you to post messages relating to Wrox books and related technologies and interact with other readers and technology users. The forums offer a subscription feature to e-mail you topics of interest of your choosing when new posts are made to the forums. Wrox authors, editors, other industry experts, and your fellow readers are present on these forums.

如需参与作者和同行讨论，请加入 p2p.wrox.com 上的 P2P 论坛。论坛是一个基于 Web 的系统，您可以在其中发布与 Wrox 图书及相关技术相关的消息，并与其他读者和技术用户互动。论坛提供订阅功能，可在论坛上有新帖子时，将您感兴趣的主题通过电子邮件发送给您。Wrox 作者、编辑、其他行业专家以及您的读者同伴都活跃在这些论坛上。

At http://p2p.wrox.com, you will find a number of different forums that will help you, not only as you read this book, but also as you develop your own applications. To join the forums, just follow these steps:

在 http://p2p.wrox.com 上，您会发现许多不同的论坛，它们不仅能帮助您阅读本书，还能帮助您开发自己的应用程序。要加入论坛，请执行以下步骤：

- 1. Go to p2p.wrox.com and click the Register link.

- 1. 访问 p2p.wrox.com 并单击“注册”链接。

- 2. Read the terms of use and click Agree.

- 2. 阅读使用条款并单击“同意”。

- 3. Complete the required information to join, as well as any optional information you wish to provide, and click Submit.

- 3. 填写加入所需的信息，以及您希望提供的任何可选信息，然后单击“提交”。

- 4. You will receive an e-mail with information describing how to verify your account and complete the joining process.

- 4. 您将收到一封电子邮件，其中包含有关如何验证帐户并完成加入流程的信息。

> You can read messages in the forums without joining P2P, but in order to post your own messages, you must join.

> 您可以在不加入 P2P 的情况下阅读论坛中的消息，但若要发布自己的消息，则必须加入。

Once you join, you can post new messages and respond to messages other users post. You can read messages at any time on the web. If you would like to have new messages from a particular forum e-mailed to you, click the Subscribe to this Forum icon by the forum name in the forum listing.

加入后，您可以发布新消息并回复其他用户发布的消息。您可以随时在 Web 上阅读消息。如果您希望特定论坛的新消息通过电子邮件发送给您，请在论坛列表中单击论坛名称旁的“订阅此论坛”图标。

For more information about how to use the Wrox P2P, be sure to read the P2P FAQs for answers to questions about how the forum software works, as well as many common questions specific to P2P and Wrox books. To read the FAQs, click the FAQ link on any P2P page.

有关如何使用 Wrox P2P 的更多信息，请务必阅读 P2P 常见问题解答，以了解论坛软件的工作原理，以及许多特定于 P2P 和 Wrox 图书的常见问题。要阅读常见问题解答，请单击任何 P2P 页面上的“常见问题”链接。

# PART I

# 第一部分

## An Introduction to Parallelism

## 并行性简介

- CHAPTER 1: Parallelism Today

- 第 1 章：当今的并行性

- CHAPTER 2: An Overview of Parallel Studio XE

- 第 2 章：Parallel Studio XE 概览

- CHAPTER 3: Parallel Studio XE for the Impatient

- 第 3 章：Parallel Studio XE 快速入门

## Parallelism Today

## 当今的并行性

### WHAT'S IN THIS CHAPTER?

### 本章内容

- How parallelism arrived and why parallel programming is feared

- 并行性的到来及为何人们畏惧并行编程

- Different parallel models that you can use, along with some potential pitfalls this new type of programming introduces

- 您可以使用的不同并行模型，以及这种新型编程引入的一些潜在陷阱

- How to predict the behavior of parallel programs

- 如何预测并行程序的行为

The introduction of multi-core processors brings a new set of challenges for the programmer. After a brief discussion on the power density race, this chapter looks at the top six parallel programming challenges. Finally, the chapter presents a number of different programming models that you can use to add parallelism to your code.

多核处理器的引入为程序员带来了一系列新挑战。在简要讨论功率密度竞赛后，本章将探讨六大并行编程挑战。最后，本章介绍了多种不同的编程模型，您可以使用这些模型向代码中添加并行性。

### THE ARRIVAL OF PARALLELISM

### 并行性的到来

Parallelism is not new; indeed, parallel computer architectures were available in the 1950s. What is new is that parallelism is ubiquitous, available to everyone, and now in every computer.

并行性并非新事物；事实上，并行计算机架构在 20 世纪 50 年代就已可用。新的是，并行性无处不在，人人可用，并且现在每台计算机中都有。

### The Power Density Race

### 功率密度竞赛

Over the recent decades, computer CPUs have become faster and more powerful; the clock speed of CPUs doubled almost every 18 months. This rise in speed led to a dramatic rise in the power density. Figure 1-1 shows the power density of different generations of processors. Power density is a measure of how much heat is generated by the CPU, and is usually dissipated by a heat sink and cooling system. If the trend of the 1990s were to continue into the twenty-first century, the heat needing to be dissipated would be comparable to that of the surface of the sun — we would be at meltdown! A tongue-in-cheek cartoon competition appeared on an x86 user-forum website in the early 1990s. The challenge was to design an alternative use of the Intel Pentium Processor. The winner suggested a high-tech oven hot plate design using four CPUs side-by-side.

在过去几十年中，计算机 CPU 变得越来越快、越来越强大；CPU 时钟速度几乎每 18 个月翻一番。这种速度的提升导致功率密度急剧上升。图 1-1 显示了不同处理器代的功率密度。功率密度是衡量 CPU 产生多少热量的指标，通常由散热片和冷却系统散热。如果 20 世纪 90 年代的趋势延续到 21 世纪，则需要散热的热量将可比拟于太阳表面的热量——我们将面临熔毁！20 世纪 90 年代初，一个 x86 用户论坛网站上出现了一个不太认真的漫画比赛。挑战是设计 Intel Pentium 处理器的替代用途。获胜者建议使用四个并排的 CPU 设计高科技烤箱加热板。

![](img/6cf231bd95f5ddb5207149d4a602ff55_37_0.png)

FIGURE 1-1: The power density race

图 1-1：功率密度竞赛

Increasing CPU clock speed to get better software performance is well established. Computer game players use overclocking to get their games running faster. Overclocking involves increasing the CPU clock speed so that instructions are executed faster. Processors often are run at speeds above what the manufacturer specifies. One downside to overclocking is that it produces extra heat, which needs dissipating. Increasing the speed of a CPU by just a fraction can result in a chip that runs much hotter. So, for example, increasing a CPU clock speed by just over 20 percent causes the power consumption to be almost doubled.

提高 CPU 时钟速度以获得更好的软件性能是一个成熟的做法。计算机游戏玩家使用超频来让游戏运行得更快。超频涉及提高 CPU 时钟速度，以便指令执行得更快。处理器通常以高于制造商规定的速度运行。超频的一个缺点是它会产生额外热量，需要散热。CPU 速度仅提高一点点，就会导致芯片运行温度高得多。例如，将 CPU 时钟速度提高 20% 以上，会导致功耗几乎翻倍。

Increasing clock speed was an important tool for the silicon manufacturer. Many of the performance claims and marketing messages were based purely on the clock speed. Intel and AMD typically were leapfrogging over each other to produce faster and faster chips — all of great benefit to the computer user. Eventually, as the physical limitations of the silicon were reached, further increases in CPU speed gave diminishing returns.

提高时钟速度曾是硅片制造商的重要工具。许多性能声明和营销信息纯粹基于时钟速度。Intel 和 AMD 通常互相竞争，生产出越来越快的芯片——这对计算机用户大有裨益。最终，当硅片的物理限制达到时，进一步提高 CPU 速度的收益递减。

Even though the speed of the CPU is no longer growing rapidly, the number of transistors used in CPU design is still growing, with the new transistors used to supply added functionality and performance. Most of the recent performance gains in CPUs are because of improved connections to external memory, improved transistor design, extra parallel execution units, wider data registers and buses, and placing multiple cores on one die. The 3D-transistor, announced in May 2011, which exhibits reduced current leakage and improved switching times while lowering power consumption, will contribute to future microarchitecture improvements.

尽管 CPU 速度不再快速增长，但 CPU 设计中使用的晶体管数量仍在增长，新晶体管用于提供额外的功能和性能。CPU 最近的大部分性能提升都归功于与外部内存的改进连接、改进的晶体管设计、额外的并行执行单元、更宽的数据寄存器和总线，以及在单个芯片上放置多个核心。2011 年 5 月宣布的 3D 晶体管，具有降低电流泄漏、改进开关时间并降低功耗的特点，将有助于未来微架构的改进。

### The Emergence of Multi-Core and Many-Core Computing

### 多核和多核计算的出现

Hidden in the power density race is the secret to why multi-core CPUs have become today's solution to the limits on performance.

功率密度竞赛中隐藏着多核 CPU 成为当今性能极限解决方案的秘密。





与其超频CPU，不如将其降频20%，这样功耗将几乎降至原值的一半。通过将两个这样的降频CPU放在同一片晶圆上，总性能可提升70%以上，而功耗与原始单核处理器大致相同。最初的多核器件由同一芯片上的两个降频CPU组成。降低功耗是成功设计多核器件的关键要素之一。

戈登·E·摩尔观察到，可集成到集成电路中的晶体管数量大约每两年翻一番——这闻名遐迩地被称为摩尔定律。今天，这些晶体管被用来增加更多核心。当前趋势是，CPU中的核心数量大约每18个月翻一番。未来的器件可能拥有几十个核心，被称为多核器件。

已经可以购买支持多个硬件线程的普通PC机器。例如，本书用于测试一些示例程序的工作站可以通过以下方式支持24条并行执行路径：

- 双插槽主板
- 六核Xeon CPU
- 超线程技术，其中核心的一些内部电子元件被复制，以将可支持的硬件线程数量翻倍

Intel早期的多核器件之一是Intel Teraflop研究芯片。这款源自Intel研究设施的处理器拥有80个核心，每秒可执行一万亿次浮点运算（即1 teraflop）。2007年，该器件向公众展示。如图1-2所示，其散热器相当小——这表明尽管其处理能力强大，但能效很高。

![](img/6cf231bd95f5ddb5207149d4a602ff55_38_0.png)

### 图1-2：80核Teraflop研究芯片

低时钟频率与高时钟频率之间的功耗存在巨大差异；表1-1提供了示例值。在1 teraflop性能（每秒1 × 10^12次浮点运算）下，功耗为62瓦；要获得1.81 teraflops的性能，功耗将增大四倍。

### 表1-1：Teraflop研究芯片的功耗与性能关系

| 速度 (GHz) | 功耗 (瓦) | 性能 (Teraflops) |
|---|---|---|
| 3.16 | 62 | 1.01 |
| 5.1 | 175 | 1.63 |
| 5.7 | 265 | 1.81 |

Intel多核集成架构（MIC）概括了Intel当前多核战略的核心（参见图1-3）。每个核心都通过内部网络相互连接。此类器件的32核预生产版本已经可用。

![](img/6cf231bd95f5ddb5207149d4a602ff55_39_0.png)

### 图1-3：Intel的多核架构

许多程序员仍然以单核计算思维运作，尚未抓住多核编程带来的机遇。

对一些程序员来说，硬件可用性与软件实际运行之间的差距正在缩小；而对另一些人来说，差距正在扩大。

向程序中添加并行性需要新的技能、知识以及合适的软件开发工具。本书介绍了Intel Parallel Studio XE，这是一款帮助C/C++和Fortran程序员从串行程序员过渡到并行程序员的软件套件。Parallel Studio XE旨在帮助程序员在并行代码开发的所有阶段。

开发者面临的挑战（也是机遇）在于了解如何通过并行性获取性能提升的红利。

## 前六大挑战

在法国尼斯最近举行的一次公开论坛上，一组软件程序员和项目经理被问到：“是什么阻止你采用并行性？”引用了许多原因，但在汇总评论后，开始浮现出一些普遍存在的原因的图景。

参与此次练习的人来自欧洲软件行业的一些关键参与者，代表了既有的软件公司和较新的高科技初创公司。他们表达的观点基于商业和技术顾虑——无论是理性的还是非理性的。

本书旨在展示一些可用于应对这些挑战的实用并行编程技术。

## 旧代码

向现有代码添加并行性听起来并不奇怪。程序员从串行代码开始并逐步引入并行性是很常见的。事实上，本书描述的方法侧重于如何分析串行程序、找出引入并行性的最佳位置，然后调试和调优并行应用程序。

一些开发者提到需要维护数百万行代码。部分代码有30或40年历史，原始设计师已不再为公司工作。面对如此庞大的代码库，并不总是容易理解代码的工作原理。旧代码的风格并不总是便于轻松划分以进行并行化。信息隐藏、模块化及其他标准软件工程实践的概念在旧代码中并不总是存在。

几年前，在参观一家大型电信公司时，我在一些C代码中发现了以下注释：“如果有人知道这段代码的作用，请拨分机1234联系我。”这段代码是手工编写操作系统的启动代码，是大约20年前编写的庞大单体代码库的一部分。理解旧代码并非新近才出现的问题。在向旧代码添加并行性时，重要的是要充分理解旧代码。

> 第16章，“并行化旧代码”，将向你展示如何并行化旧C代码。

## 工具

尼斯会议上几乎所有开发者都表示希望拥有更好的工具来创建和调试并行代码。理想的场景是拥有能够自动完成所有并行性的工具，但论坛上大多数与会者认识到，这种解决方案近期内不太可能实现。

工具应使实现并行性更容易，而不是更困难。它们应无缝集成到当前开发者的环境中，以支持交互式和脚本驱动的开发。

程序员需要良好的线程感知工具来调试并行应用程序。使用`printf()`调试串行应用程序相当常见；事实上，有些开发者完全使用`printf()`进行调试，声称这比使用调试器要容易得多。然而，在调试并行程序时，仅使用`printf()`是不切实际的。有时有必要能够调试程序中的每个线程，检查每个堆栈的内容，并在特定线程中单步执行或中断。

## 教育

与会代表担心教育两类不同的人：程序员和客户。

一些与会者表示，他们的公司只有一位并行专家。每当要向代码中引入任何并行性时，工作都会交给这位专家。这种编程被视为一个利基话题，普通程序员难以实现。

一些参与者认为，有必要向客户普及并行性知识。其目的是设定预期。开发者担心，最终用户在迁移到多核机器时会期望无法实现的性能提升。

## 对多核计算的恐惧

针对两个或四个核心的编程似乎在大多数项目的范围内，但针对80个核心的编程看起来令人望而生畏。确保当今多核机器上编写的程序能在未来的多核机器上运行，被认为是一项艰巨的任务。

这一担忧有两个方面。首先，担心核心数量可能表明开发者的思维需要发生转变。如同面向对象编程一样，信息隐藏和数据封装的概念是核心；因此，在当今的并行编程实践中，程序员不应关心有多少个核心可用。在进行并行编程时，不应提出“有多少个核心？”这个问题。

这一恐惧的第二个方面是可扩展性问题。如果程序在4个核心上运行良好，是否可以检查它是否也能在24核心机器上运行良好？在迁移到拥有更多核心的架构时，是否会有相应的加速比？

## 可维护性

程序员希望代码易于维护。对一些人来说，首要的是避免在程序中放入低级的、特定于机器的代码。并行性应使用高级抽象来表达，这些抽象在项目的不同代际中保持相关性。其他开发者则寻求在跟踪正确性和调试应用程序方面的帮助。

Parallel Studio提供高级并行语言支持，使代码更易于理解和调试。Amplifier、Inspector和Parallel Debugger Extension有助于维护正在开发的代码。Amplifier和Inspector的命令行版本是添加到回归测试中的理想工具。比较这些工具不同运行结果的能力有助于发现潜在问题。





## 投资回报率

一些程序员担心，将程序并行化所花费的精力可能不会有回报。这些努力是否会带来性能更好的代码？并行化的程序是否会带来产品销量的增加？直接购买更快的机器不是更好吗？

你可以使用 Parallel Studio 找出代码中哪部分是最佳优化位置。然后，你可以利用这些信息来判断所需的精力是巨大还是容易。

Parallel Studio 可以帮助确定添加并行性的性能收益。使用 Parallel Advisor，你可以在实现之前对代码中的并行性进行建模，提出诸如“我能获得多少加速比？”和“我的程序有多可扩展？”等问题。

## 并行性与程序员

目前没有一种“灵丹妙药”能自动将串行程序变为并行程序。作为程序员，你必须决定使用哪种并行性，以及在哪种编程语言模型中实现并行性。

## 并行性类型

你可以通过多种方式实现并行性，包括：

- 分布式并行性 — 完整的应用程序被分配到计算机集群的不同节点上。消息传递接口（MPI），一种发送/接收消息传递协议，用于分发和管理应用程序。
- 虚拟化 — 这种技术涉及在一个 CPU 上运行多个操作系统。虚拟化通常由 CPU 直接支持。例如，一台 2 核机器可以托管两个虚拟机，每个核上一个。每个虚拟机托管其自己的操作系统，拥有专用资源，如 I/O 和内存。某些资源是共享的。虚拟机监控程序有助于管理虚拟机和资源。
- 任务级并行性 — 关注的是工作或任务，而不是线程。任务数量可能远多于线程数量，每个任务由运行时调度器调度。
- 线程级并行性 — 这种并行性在程序内部实现，每个并行部分在独立的线程上运行。在多核环境中，每个线程在独立的核上运行。
- 指令级并行性 — 大多数 CPU 拥有多个执行单元；指令级并行性通过执行单元并行执行来实现。这通常由 CPU 自动完成，但也可能受程序代码布局的影响。
- 数据级并行性 — 这种并行性依赖于 CPU 支持单指令多数据（SIMD）操作，例如各种流式 SIMD 扩展（SSE）。在这种模式下，一条指令作用于宽寄存器，该寄存器可以容纳多个变量。例如，可以用一条指令计算四个 32 位加法，结果保存在一个 128 位宽的寄存器中。第 2 代 Intel Core 架构支持 Intel 高级向量扩展（AVX），将寄存器大小增加到 256 位宽寄存器，并引入三操作数指令，而不是 SSE2 中的两操作数指令。

你可以同时使用所有这些类型的并行性。在本书中，我们使用任务级、线程级、数据级和指令级并行性的示例。

## Intel 的并行模型家族

Intel 的并行模型家族包括 Cilk Plus、线程构建块（TBB）、领域特定库、既定标准以及一些研发产品（参见图 1-4）。

| Intel Cilk Plus | Intel 线程构建块 | 领域特定库 | 既定标准 | 研发产品 |
| :--- | :--- | :--- | :--- | :--- |
| 用于简化并行性的 C/C++ 语言扩展 | 广泛使用的用于并行性的 C++ 模板库 | Intel 集成性能原语 | 消息传递接口（MPI） | Intel 并发集合 |
| 开源 | 开源 | Intel 数学核心库 | OpenMP* | Intel 数组构建块 |
| 也在 Intel 产品上 | 也是 Intel 产品 | | Coarray Fortran | Intel SPMD 并行编译器 |
| | | | OpenCL* | |

图 1-4：Intel 的并行模型家族

## Cilk Plus 和线程构建块

Cilk Plus 和 TBB 设计为可无缝协同工作。

- Intel Cilk Plus 是一种 C/C++ 语言扩展，提供用于描述并行性的新关键字以及对数组执行并行计算的新表示法。这些语言扩展简化了任务和向量并行性，由关键字/归约器、数组表示法、元素函数以及新的 pragma（#pragma simd）组成，可用于强制编译器对代码进行向量化。使用 Cilk Plus 是使程序并行化的最简单方法之一。
- Intel 线程构建块（TBB）是一个 C++ 模板库，提供任务、并行算法和容器。

TBB 是一个库，而 Cilk Plus 是在 Intel 编译器中实现的一组 C/C++ 语言扩展。

## 领域特定库

固定功能库中的所有函数都是线程安全的，可以在并行程序中使用。某些函数已经是多线程的，可以用于为程序添加并行性。

- Intel 集成性能原语（IPP）是一个跨多个领域的大型函数集合，包括密码学、压缩、信号处理和多媒体。
- Intel 数学核心库（MKL）是高性能计算（HPC）社区使用的数学函数集合。该库包括 BLAS、LAPACK、ScaLAPACK、稀疏求解器、快速傅里叶变换和向量数学功能。

## 既定标准

以下标准可用于使程序并行化：

- Intel 消息传递接口（MPI）是一个成熟的标准，使用发送/接收协议在工作站集群上并行运行程序。
- Open Multi-Processing（OpenMP）是一种基于 pragma 的语言扩展，用于逐步向 C、C++ 和 Fortran 代码添加并行性。
- Coarray Fortran 是 Fortran 2008 标准的一部分，为在 Fortran 中进行并行处理提供了一种标准化方法。
- Open Computing Language（OpenCL）是一种用于异构计算环境的标准。该语言基于 C99。

## 研发

以下并行模型是实验性的，仅供研究使用——也就是说，不用于生产商业产品。它们位于 whatif.intel.com 网站上。

- Intel 并发集合（CnC）是一种并行编程模型，使程序员能够编写并行程序而无需关注低级细节。基于 C++，CnC 也可用于 Haskell。
- Intel 数组构建块（ArBB）是一个库，用于对数组提供以数据为中心的并行化。运行时涉及即时（JIT）编译器。
- Intel SPMD 并行编译器是一个用于单指令多数据（SPMD）程序的开源编译器。在运行时，多个程序实例在 CPU 的 SIMD 执行单元上并行执行。

## 选择合适的并行构造

编写并行程序时，不必坚持使用某一特定的构造集；你可以混合使用各种构造。这并非新现象，但对不熟悉并行编程的人来说，混合使用的理念可能是新的。多年来，HPC 社区一直在混合使用 OpenMP 和 MPI 构造；Windows 程序员也经常在其 OpenMP 程序中使用 Win32 API InterlockedIncrement 函数，而不是 #pragma omp critical 构造。

并行构造具有不同的抽象级别。有些构造主要关注数据操作，而其他构造则面向任务（参见图 1-5）。

| 抽象数据并行性 | 抽象任务并行性 |
| :--- | :--- |
| 低级数据并行性 | 低级任务并行性 |

图 1-5：不同的抽象级别

## 高级与低级构造

较高的抽象级别用于表达意图，并向并行运行时或编译器指示希望某些代码被并行化。使用最高级别的抽象并不能保证代码会并行运行；该决定委托给运行时。

较低级别的构造对并行性施加更直接的控制。使用最低级别的构造有时会破坏并行性并需要专家知识。例如，在并行代码中不慎使用锁可能导致整个执行环境停滞，无法向完成任何任务取得进展。低级构造通常与特定的核心数量绑定，并在多核架构中不会自动扩展。

## 数据并行性与通用并行性

数据并行性主要关注对数据数组的操作。某些类型的数据并行性，例如 SIMD，由 CPU 硬件直接支持。其他技术，例如数组操作，由库和语言扩展支持。在多核计算时代，数据并行性具有特殊意义，单芯片设备上可用大量核心。编写数据并行代码可生成可扩展且能够从核心数量增加趋势中受益的代码。

通用并行性是分别并行执行独立任务。非数值代码通常使用任务并行算法而非数据并行算法实现。

## 混合使用并行构造的示例

以下两个部分描述了混合使用并行构造的示例。Intel 的并行模型家族旨在一起使用，因此在 Parallel Studio 中预期并支持混合使用构造。

## Cilk Plus 和 TBB

清单 1-1 中的代码在 cilk_for 循环中使用了 TBB 可扩展分配器。cilk_for 循环的每次迭代都会为 char 指针数组动态分配内存。循环迭代在可用工作线程之间平衡并行运行。

清单 1-1：使用 Cilk Plus 和 TBB 的示例

```cpp
#include <cstdio.h>
#include <time.h>
#include <cilk/cilk.h>
#include <tbb/tbb.h>
```





```c
#define MALLOC_SIZE 1
#define ARRAY_SIZE 10000000
#include "tbb/scalable_allocator.h"

char * array[ARRAY_SIZE];

int main(int argc, char* argv[])
{
    clock_t start, stop;

    // get the start time
    start = clock();

    // load balance scalable malloc between available workers
    cilk_for(int i = 0; i < ARRAY_SIZE; i++)
    {
        array[i] = (char*)scalable_malloc(MALLOC_SIZE);
    }

    // free the blocks of memory
    cilk_for(int i = 0; i < ARRAY_SIZE; i++)
    {
        scalable_free(array[i]);
    }

    // get the stop time
    stop = clock();

    // display the time taken
    printf("The time was %f seconds\n", (double)(stop - start)/1000.0);

    return 0;
}
```

代码片段 ChapterN-1.cpp

在双核 PC（Intel Mobile Core 2 Duo T7300）上使用可扩展内存分配器，代码完成耗时 1.8 秒。当使用普通的 malloc 和 free 内存分配函数时，代码完成耗时 12.6 秒。这种加速是通过将 Cilk Plus 并行性与 TBB 可扩展分配器相结合实现的。普通 malloc 函数通过在其部分内部代码周围加锁来确保线程安全。锁使代码线程安全，但也会减慢代码速度。scalable_malloc 函数没有锁，这意味着并行代码运行速度快得多。

## Cilk 关键字和数组表示法

清单 1-2 展示了使用 Cilk Plus 不同功能的示例。代码利用了 CPU 核心和向量单元提供的并行性。在第 2 行和第 3 行声明的函数将两个参数 x 和 y 相加并返回新值。__declspec(vector) 关键字导致编译器为函数 ef_add 生成短向量版本。然后将此元素函数应用于第 12 行、第 18 行和第 24 行中的数组的每个元素。

## 清单 1-2：使用 Cilk 关键字和数组表示法的示例

```
1: #include <cilk/cilk.h>
2: __declspec (vector) double ef_add (double x, double y) (
3: return x + y;
4: }
5: int main ()
6: {
7: double a[5];
8: double b[] = {1,2,3,4,5};
9: double c[] = {6,7,8,9,10};
10:
11: // apply function to whole array
12: a[:] = ef_add(b[:], c[:]);
13:
14: a[:] = 0;
15: int n = 2;
16: int s = 1;
17: // apply function to a sub range
18: a[0:n:s] = ef_add(b[0:n:s], c[0:n:s]);
19:
20: a[:] = 0;
21: // apply function in parallel
22: cilk_for (int j = 0; j < n; ++j)
23: {
24: a[j] = ef_add(b[j], c[j]);
25: }
26: }
```

代码片段 Chapter1/v1-2.cpp

三个数组（a、b 和 c），在该代码片段之外声明，都是 double 类型的数组。ef_add 函数以三种不同的方式应用于数组 a：

- 对整个数组 — 第 12 行是将函数 ef_add 应用于完整数组的示例。数组 b 的每个元素与数组 c 的每个元素相加，结果写入数组 a 的每个元素。
  ```
  a[:] = ef_add(b[:], c[:]);
  ```

- 对数组的一部分 — 第 18 行是将函数 ef_add 应用于数组一部分的示例。计算应用于数组的子范围，其中 n 为操作长度，s 为步长值：
  ```
  a[0:n:s] = ef_add(b[0:n:s], c[0:n:s]);
  ```

- 并行 — 第 22 行到第 25 行展示了基于循环的并行性示例。cilk_for 构造在可用的工作线程之间负载平衡循环迭代。第 14 行和第 20 行将数组 a 中的所有值设置为零。
  ```
  cilk_for (int j = 0; j < n; ++j)
  {
  a[j] = ef_add(b[j], c[j]);
  }
  ```

第 12 行和第 18 行的代码会导致编译器生成调用向量函数的串行代码。第 22 行到第 25 行的示例会生成调用向量函数的并行代码。

> 有关数组表示法语法的更多详细信息，请参见第 2 章，“Parallel Studio XE 概述”，和第 4 章，“生成优化代码。”

## 并行编程错误

向代码添加并行性会使开发人员面临新类别的编程错误。某些错误可以通过代码检查或通过将代码运行过静态分析工具（例如 lint）来发现。其他错误则难以发现得多，只能在运行时使用动态分析工具检测。以下线程问题是最常见的。

### 数据竞赛

当两个或多个并行运行的线程访问同一内存位置，并且至少有一个线程尝试在不使用任何同步机制的情况下写入该内存位置时，就会发生数据竞赛。

您可以通过以下方式避免数据竞赛：

- 将全局数据设为每个任务或线程的局部数据。
- 通过使用栈变量或自动变量来降低变量的作用域。
- 使用原子操作。
- 作为最后手段，使用锁和互斥量来保护共享资源。锁和互斥量是低级同步原语，可有效地将对共享资源的访问串行化。

检测数据竞赛的最简单方法是使用正确性工具，例如 Intel Parallel Inspector XE（参见第 8 章，“检查错误”）。

### 确定性竞赛

当程序仅在并行部分按特定顺序执行时才能产生正确结果时，就会发生确定性竞赛。

假设您有一个监控燃气炉温度上升的程序：

1. 它获取当前温度。
2. 它等待四秒。
3. 它获取新温度。
4. 如果新温度比第一个温度高 10 度或更多，程序会减少气体流量。

每个步骤都必须按正确顺序执行；否则，程序的逻辑将被破坏。让步骤 1–3 并行运行将是一个错误，因为无法保证哪个步骤会先运行。

### 死锁

当两个线程无休止地互相等待，都无法完成时，就会发生死锁。请考虑以下两个代码示例。乍看之下它们似乎相同；事实上，它们本应相同。然而，仔细检查后，您会发现关键区域 l1 和 l2 在两个代码片段中的使用顺序不同。关键区域使用 Win32 同步对象来控制对代码行的访问，并充当守门人。

Win32 API 调用 EnterCriticalSection 和 LeaveCriticalSection 充当封闭代码的守门人。这些调用之间的代码只能在一个线程上执行。

逐行查看两组代码可以发现问题。假设一个线程正在执行以下代码：

```
DWORD WINAPI threadA(LPVOID arg)
{
    EnterCriticalSection(&l1);
    EnterCriticalSection(&l2);
    processA(data1, data2);
    LeaveCriticalSection(&l2);
    LeaveCriticalSection(&l1);
    return(0);
}
```

同时，第二个线程正在执行以下代码：

```
DWORD WINAPI threadB(LPVOID arg)
{
    EnterCriticalSection(&l2);
    EnterCriticalSection(&l1);
    processB(data2, data1);
    LeaveCriticalSection(&l1);
    LeaveCriticalSection(&l2);
    return(0);
}
```

当第一个线程遇到 EnterCriticalSection(&l1) 行时，它会为自己独占该代码的使用权，受关键区域对象 l1 的保护。

同时，当第二个线程遇到 EnterCriticalSection(&l2) 行时，它会为自己独占该代码的使用权，受关键区域对象 l2 的保护。

现在回到第一个线程。它尝试执行下一行 EnterCriticalSection(&l2)，但必须等待，因为关键区域对象 l2 已被第二个线程使用。

同样，第二个线程无法执行下一行 EnterCriticalSection(&l1)，因为关键区域 l1 已被第一个线程使用。

因此，我们发生了死锁——第一个线程在等待第二个线程释放 l2，而第二个线程在等待第一个线程释放 l1。

大多数死锁可以通过使用一致的锁获取顺序来避免。与数据竞赛一样，检测死锁的最简单方法是使用正确性工具，例如 Intel Parallel Inspector XE。





## 负载均衡不佳

负载均衡是指确保所有线程都同样努力工作，充分利用 CPU 上所有可用内核的行为。理想情况下，并行程序中的所有线程都应承担相等的工作量——即负载均衡良好。负载均衡不佳会导致某些线程处于空闲状态，构成资源浪费。

负载均衡不佳最常见的原因是分配给每个任务的工作粒度过粗。可以通过减少每个任务可执行的工作量，并使每个工作块的大小相似来解决此问题。检测负载均衡不佳的最简单方法是使用线程感知的分析工具，例如 Intel Parallel Amplifier XE。

## 线程/任务开销

启动线程会消耗一些处理器时间，因此很重要，即线程应有足够的工作量，使得这种开销相对于线程正在执行的工作来说微不足道。如果线程执行的工作量较低，线程开销可能会主导应用程序。这种开销通常是由工作粒度过细引起的。可以通过增加每个工作块执行的工作量来解决此问题。

线程执行的工作量、对线程开销的影响以及可实现的负载均衡之间存在权衡。在获得最佳结果之前，可能需要一些实验来确定每个线程的适当工作量。

## 同步开销

同步开销来自使用过多的锁、屏障、互斥量或其他同步原语。如果不小心，你可能会在经常重复的代码（如循环或递归函数）中使用过多原语，从而无意中使用了过多原语。在这种情况下，你应该尝试使用开销较小的同步构造，或重构代码以减少构造的使用次数。一些程序员尝试通过设计仅使用原子操作的软件来完全避免使用锁。大多数无锁编程依赖于比较-交换原子操作，或使用 CPU 提供的原子指令进行读-修改-写操作。

检测同步开销的最简单方法是使用同步感知的分析工具。例如，Intel Parallel Amplifier XE 能够对锁和等待进行分析。

## 内存错误

当将串行程序并行化时，任何已存在的内存分配错误都可能导致程序不再正常工作。并行编程还带来了两种新的内存错误类型：伪共享和真共享。

### 内存分配错误

内存泄漏——即动态分配内存而不将内存返回给内存管理器——可能导致内存消耗过多。症状将包括内存不足消息以及过度的磁盘抖动，因为虚拟内存由内存管理器交换进出。

依赖 C 运行时库从堆中分配内存的内存管理器并行性能较差。一个示例是函数 malloc，它使用一个称为堆的单个内存块。为确保对 malloc 的线程调用不会损坏堆指针，malloc 使用一个锁。这个锁的效果是将任何并行使用 malloc 的操作串行化，导致并行程序运行缓慢。

可使用可扩展且无锁的分配函数来解决此问题——例如，TBB 提供的 scalable_malloc。

可以通过代码的静态分析检测出某些内存分配问题，而其他问题只能在运行时检测出来。

### 伪共享

伪共享是一个相当底层的概念，但值得了解，因为它可能会严重影响运行中的程序。

从内存读取和写入速度较慢，因此 CPU 具有称为缓存的本地片上内存，用于存储来自外部内存的代码和数据副本。每个缓存都组织为连续内存的缓存行。

大多数 CPU 有两个或三个缓存级别。例如，我的笔记本电脑（Intel Mobile Core 2 Duo）具有 L1 和 L2 缓存，L2 缓存在 CPU 核心之间共享。L2 缓存最靠近外部内存；L1 缓存最靠近 CPU。最靠近外部内存的缓存称为最后一级缓存。共享最后一级缓存可能会引入伪共享。

图 1-6 显示了伪共享的示例。变量 Var A 和 Var B 已经从外部内存加载到 L2 缓存行中；反过来，每个核心在其 L1 缓存中也持有自己的副本。

![](img/6cf231bd95f5ddb5207149d4a602ff55_51_0.png)

这两个变量在两个核心之间不共享；变量 Var A 仅由 Core 1 访问，Var B 仅由 Core 2 访问。由于两个变量在内存中位置相近，它们最终位于同一缓存行中。

当 Core 2 更改 Var B 的值时，处理器会发现 Core 1 也持有该缓存行的副本，并将 Core 1 的缓存行标记为无效。

当 Core 1 随后修改 Var A 的值时，CPU 会先刷新其无效的 L1 缓存行，然后从 L2 重新加载缓存行。如果 Core 1 修改 Var A 然后 Core 2 修改 Var B 反复循环，这将导致缓存行不断被刷新和更新。缓存行的刷新和更新会增加读取变量所需的时间，增加额外的周期。

虽然变量在两个核心之间不在逻辑上共享，但由于两个变量位于同一缓存行上，它们实际上是由 CPU 用于保持缓存行值正确的机制所共享的。

检测伪共享很困难，但可以使用 VTune Amplifier XE 等工具使其更容易，该工具允许你对运行中的程序进行架构分析。第 12 章“使用 VTune Amplifier XE 进行基于事件的分析”描述了如何执行此操作。

### 真共享

真共享是伪共享的一种变体。区别在于两个线程共享同一个变量。两个核心不断读写同一内存位置会导致类似的缓存抖动并损害性能。

## 加速比和可扩展性

并行编程的挑战之一是编写在拥有更多核心的处理器上运行时性能更好的程序。编写良好的并行软件应在增加核心数量时显示出性能改进，并且应对可用核心数量不敏感。

### 计算加速比

能够计算程序并行化后能提升多少速度是有用的。这个过程并不难理解，但仍然值得详细说明。

### 加速比

以下代码片段包含对函数 work() 的三次调用。在运行时，该函数将被调用六次，其中四次调用来自 for 循环内部。如果将 for 循环并行化——例如，通过使用 Cilk Plus 或 OpenMP——可以计算预期的加速比和可扩展性。

```
1: work(1);
2: for(int i = 0; i < 4; i++)
3: {
4:     work(i+2);
5: }
6: work(6);
```

图 1-7 显示了在不同数量的核心上可能实现的并行性。

如果每次 work() 调用消耗 500 个步骤，则代码的串行执行将需要 3,000 个步骤——请参见行 (p)，列 (a)。

图 1-7 的列 (b) 显示了如果将 for 循环并行化并在 2 核机器上运行会发生什么。加速比将为 1.5，计算方法是将原始步骤数除以新步骤数。

> 加速比 = 原始步骤数 / 新步骤数
>
> 3000 / 2000 = 1.5

在列 (c) 中，核心数增加到 4，因此新的加速比为 2。

![](img/6cf231bd95f5ddb5207149d4a602ff55_53_0.png)

| | (a) | (b) | (c) | (d) |
|---|---|---|---|---|
| (p) 总步骤数 | 3000 | 2000 | 1500 | 2100 |
| | 1 | 1.5 | 2 | 1.43 |
| (q) 总步骤数 | 60 | 40 | 30 | 140 |
| | 1 | 1.5 | 2 | 0.43 |

图 1-7：计算加速比

### 并行开销

在实践中，实现并行性会带来开销。图 1-7 列 (d) 中的两个方块代表这种开销。如果假设本示例中的开销在并行代码的开始和结束处引入了 50 个额外步骤，则执行的总步骤数为 2,100，加速比变为 1.43。在本示例中，开销对加速比产生了轻微的负面影响。

在将代码并行化时，重要的是代码的并行部分应有足够的工作量；否则，线程开销将主导性能。在图 1-7 的行 (q) 中，执行与行 (p) 相同的计算，但函数 `work()` 现在更改为仅消耗 10 个步骤。在这种情况下，包括线程开销在内的代码加速比仅为 0.43——即代码运行速度仅为原始串行代码的一半。

### Amdahl 定律和 Gustafson 观点

在计算预期加速比时，经常引用两条定律：Amdahl 定律和 Gustafson 对 Amdahl 定律的评论（参见图 1-8）。

> Amdahl 说：“……除非在几乎相同数量级的串行处理速率方面取得成就，否则致力于实现高并行处理速率的努力将是徒劳的。” [Amdahl, Gene M., “Validity of the single processor approach to achieving large scale computing capabilities.” AFIPS Spring Joint Computer Conference, 1967]





| S = 1 / ((1-P) + P/N) | S(P) = P - α(P - 1) |
|---|---|
| S 是加速比 | S 是加速比 |
| P 是将要并行化的代码部分 | P 是处理器数量 |
| N 是处理器数量 | α 是程序中非并行化部分 |
| **阿姆达尔定律** | **古斯塔フソ定律** |

图 1-8：计算加速比的两条定律

Gustafson 表示：“……加速比应通过根据处理器数量调整问题规模来衡量，而不是通过固定问题规模来衡量。”[Gustafson, John L., "Reevaluating Amdahl's Law." Communications of the ACM, Volume 31, 1988]

阿姆达尔关注的是在给定问题规模下可获得的最佳加速比。另一方面，古斯塔フソ认为，问题规模会增长以匹配可用资源。

阿姆达尔定律有时被用来描绘并行性的悲观图景。古斯塔フソ则乐观得多，认识到程序会增长以占用所有可用资源。无论你使用古斯塔フソ定律还是阿姆达尔定律，以下两点是正确的：

- 你从串行部分移除并并行化的代码越多，在现代多核架构上执行代码时获得的加速比就越好。
- 最佳的并行方法通过解决更大的问题来实现扩展。

## 预测可扩展性

可扩展性是指随着核心数量增加而观察到的程序加速比。可扩展程序是指对核心数量增加反应良好的程序。完全可扩展的程序在 4 核机器上的运行速度是 2 核机器的两倍，在 8 核机器上是四倍。在实践中，很难实现完全可扩展性。

你可以通过在加速比计算中增加核心数量并绘制趋势来预测代码的可扩展性。图 1-9 显示了与前一节相同的代码，并针对 1 到 6 个核心进行了计算。零核心处的读数代表原始串行代码。

“无开销工作”行表示未将开销元素加入方程的加速比值。

“大工作量带开销”和“小工作量带开销”行表示考虑同步开销的加速比值。

如“无开销工作”行所示，当核心数量达到四个或更多时，加速比会趋于平缓。原因是，当 `for` 循环并行化时，循环次数会在可用核心之间共享。由于代码中只有四个循环，最多只能并行调用四个 `work()` 函数。

![](img/6cf231bd95f5ddb5207149d4a602ff55_55_0.png)

此处需要注意的关键点是，并行代码的设计引入了可实现并行性的上限。

当将并行开销添加到图表中时，你可以看到，在工作量较大的情况下，加速比仅受轻微影响。

当 work() 仅消耗十个步骤时，会发生两件事：代码的并行版本运行速度比原始串行代码慢，并且随着添加更多核心，加速比不会改善。

使用 Cilk Plus 或 TBB 等语言模型，你应该能够编写在硅从多核发展到大规模多核时能够良好扩展的程序。这些模型中的工作窃取调度器将帮助你生成自动负载均衡的软件，具有正确的工作负载与开销比例，这种软件可以被视为“面向未来”。

## 并行性与实时系统

并行性为使用实时或嵌入式系统的人员带来了一些令人兴奋的机遇。挑战之一是在不丢失程序所需的确定性的前提下，尽可能将程序保持在高抽象级别。将实时需求在硬实时和软实时之间划分可能会对你有所帮助。

### 硬实时与软实时

实时系统的时序要求可以分为软实时和硬实时。在硬实时中，对某些事件（如外部中断和定时器事件）的响应速率需要在保证的时间内发生，通常在微秒级别或在一定数量的 CPU 时钟周期内。在软实时中，要求的决定性较差，响应速率以毫秒级别来衡量。

本书中描述的高级并行实现未在硬实时环境中进行验证。硬实时的一些要求，如确定性行为、抢占式调度和保证的执行时间，并未设计在底层运行时库中。

## 使用 RTX 的硬实时示例

IntervalZero 的 RTX 是在实时系统中使用高级并行模型的一个示例。RTX 是 Windows 的运行时扩展，提供了缺失的硬实时行为。如图 1-10 所示，系统上可用的核心数量在 Win32 侧（运行 Windows）和 RTX 侧（实时扩展）之间划分。RTX 侧的任何并行性都使用 Windows API 提供的低级线程构造进行编程。Win32 侧的并行性使用更高级的构造（如 Cilk Plus 或 OpenMP）进行编程。任何需要硬实时响应的线程代码都在 RTX 空间中运行。两个域之间的通信通过进程间通信 (IPC) 或使用共享内存进行。

![](img/6cf231bd95f5ddb5207149d4a602ff55_56_0.png)

## 给实时程序员的建议

本章中关于并行性的所有内容对实时编程与对非实时编程同样相关。

如果你的程序具有实时特性，你应该：

- 尽可能保持在较高的抽象级别。这将帮助你生成可扩展且负载均衡良好的应用程序。
- 注意数据竞争。使用静态分析和动态分析来检测它们。
- 不要害怕从不同的并行模型中“借用”部分内容。
- 对硬实时要求要非常保守。大多数通用并行库未针对实时进行验证。

## 摘要

最新一代 CPU 上可用的多核为程序员优化代码带来了新的机遇。你可以使用各种不同的并行编程模型为程序添加并行性。

编写代码时，要特别注意避免将并行编程错误引入新并行化的程序中。目标是编写具有良好加速比、良好负载均衡且可扩展的并行程序。

接下来的两章介绍了 Intel Parallel Studio XE，旨在帮助并行代码开发的所有阶段。第 2 章“Parallel Studio XE 概述”介绍了 Parallel Studio；第 3 章“面向不耐烦用户的 Parallel Studio XE”是一个实操环节，用于让你熟悉不同的工具。

## Parallel Studio XE 概述

### 本章内容

- Parallel Studio XE 概述
- Advisor XE 概述
- Composer XE 概述
- Amplifier XE 概述
- Inspector XE 概述

本章介绍了 Intel Parallel Studio XE，重点介绍了每个工具的主要功能。

Parallel Studio XE 使你能够在 Linux 和 Windows 上开发、调试、优化和调整线程和非线程应用程序。在 Windows 上，Parallel Studio XE 集成到 Visual Studio；在 Linux 上，它与 GNU 编译器集合 (GCC) 一起工作。

开发者以多种不同的方式使用 Parallel Studio XE。本章最后讨论了你可能希望使用 Parallel Studio XE 的三种不同方式。

### 为什么选择 Parallel Studio XE?

在第 1 章“当今的并行性”中，工具位列六大挑战之首。程序员需要协同工作良好并有助于提高生产力的工具。Intel Parallel Studio XE 是一套全面的工具集，旨在帮助你开发并行应用程序。





程序员和开发者喜欢遵循自己的工作方式。并非所有人都遵循相同的方法论——有些人喜欢自顶向下，其他人喜欢自底向上，还有些人混合使用各种方法论。有些开发者更喜欢使用带有图形用户界面的工具，而另一些人则发现使用命令行要高效得多。有些经验丰富的程序员会直接在代码中添加并行性，且只需最少的指导，而另一些人则希望获得尽可能多的帮助。Parallel Studio XE旨在帮助开发者向现有代码添加并行性，并开发全新代码，无论其方法和经验如何。

## Parallel Studio XE 中包含什么？

Parallel Studio 是两个版本：

- Intel Parallel Studio XE — 适用于 Windows 和 Linux
- Intel Parallel Studio — 仅适用于 Windows 的产品

本书基于 Parallel Studio XE 编写，但您也可以在非 XE 版本中使用大部分概念。

## Intel Parallel Studio XE

Parallel Studio XE 是一套软件工具，包含以下内容：

- Intel Parallel Advisor — 并行顾问会就如何向程序添加并行性提供建议。顾问可让您在确定最终实现之前模拟并行性的效果。
- Intel Parallel Composer XE — Composer XE 包含用于创建优化和并行代码的编译器和库。在 Composer 中还包含并行调试器扩展 (PDE)，用于调试多线程代码。独立调试器 — 英特尔调试器 (IDB) — 可随工具的 Linux 版本提供。
- Intel Parallel Inspector XE — Inspector XE 用于检查运行中的程序是否存在常见的并行类型错误，例如死锁和数据竞争，以及内存错误，例如并行和串行程序中的内存和资源泄漏。
- Intel VTune Amplifier XE — Amplifier XE 用于对应用程序进行性能分析，以识别程序热点和瓶颈。它还分析并行程序，以显示其并行程度和效率。您还可以使用 Amplifier XE 显示应用程序中 CPU 的使用情况，帮助您识别任何潜在问题。

在 Windows 上，Parallel Studio XE 与 Microsoft Visual Studio 一起安装，并与 Microsoft 工具兼容。Composer XE 中的 C/C++ 编译器是 Microsoft 编译器的即插即用替代品。

在 Linux 上，Parallel Studio XE 与 GNU 软件开发工具一起安装，并与 GCC 兼容。Composer XE 中的 C/C++ 编译器是 Linux 上 GCC 的即插即用替代品。

Parallel Studio XE 支持 C/C++ 和 Fortran 程序开发。表 2-1 列出了 Parallel Studio XE 及非 XE 版本中包含的功能。

## 表 2-1：Parallel Studio XE 的主要功能

| COMPOSER | NON-XE | XE |
| :--- | :--- | :--- |
| C/C++ 编译器 | X | X |
| Fortran 编译器 | | X |
| 基于配置文件的优化 | | X |
| 并行调试器扩展 | X | X |
| 英特尔调试器 (仅限 Linux) | | X |
| 多线程性能库 | X | X |
| 多线程数学库 | | X |
| 检查器 | | |
| 内存和线程分析 | X | X |
| 高级内存和线程分析 | X | X |
| 静态安全分析 | | X |
| 放大器 | | |
| 热点、并发性和锁与等待分析 | X | X |
| 时间线 | | X |
| 帧分析 | | X |
| 基于事件的采样 | | X |
| 源代码视图 | X | X |
| 汇编视图 | | X |
| 顾问 | | |
| 串行应用程序的线程化建议 | X | X |
| 用户界面 | | |
| Visual Studio 集成 | X | X |
| 独立图形界面 | | X |
| 命令行 | 基础 | 高级 |
| 操作系统 | | |
| Windows | X | X |
| Linux | | X |

## Intel Parallel Advisor

英特尔并行顾问为代码中的并行性建模提供了一种方法论。五步模型为正在开发的应用程序中建模并行性提供了一种与实现无关的手段。顾问引导程序员完成模型的每个步骤，无需在建模的最后一步之前承诺特定的并行程序实现。

### 顾问工作流

英特尔并行顾问会引导您完成一系列步骤，以帮助您尝试向代码添加并行性（参见图 2-1）。在实践中，程序员通常会在某些步骤之间来回切换，直到取得良好结果。您可以从顾问工作流选项卡（在解决方案资源管理器中）或从顾问工具栏/菜单启动每个步骤。

![](img/6cf231bd95f5ddb5207149d4a602ff55_61_0.png)

图 2-1：五步顾问工作流

### 勘察现场

顾问工作流的第一步是勘察现场，以查找任何热点——即应用程序中 CPU 活动显著的代码。运行调查后，顾问会在屏幕上报告执行程序各部分所花费的时间。每个函数调用和循环的耗时会在调查报告中显示。setQueen 的耗时被识别为主要热点。

![](img/6cf231bd95f5ddb5207149d4a602ff55_61_1.png)

图 2-2：顾问中的调查报告

### 标注代码

在识别代码中的热点后，下一步是添加 *标注* 以标记并行区域。您可以手动将标注插入代码，也可以通过上下文相关菜单插入它们。顾问建模引擎使用这些标记来预测添加并行性的效果。以下是代码标注示例：

```
#include "advisor-annotate.h"
void solve()
{
    int * queens = new int[size];
    ANNOTATE_SITE_BEGIN(solve)
    for(int i=0; i < size; i++) {
    // try all positions in first row
    ANNOTATE_TASK_BEGIN(setQueen)
    setQueen(queens, 0, 1);
    ANNOTATE_TASK_END(setQueen)
    }
    ANNOTATE_SITE_END(solve)
}
```

在使用标注宏之前，需要包含头文件 advisor-annotate.h。

宏 ANNOTATE_SITE_BEGIN 和 ANNOTATE_SITE_END 标记将包含一个或多个任务的代码区域。任务本身——即将并行运行的代码块——由宏 ANNOTATE_TASK_BEGIN 和 ANNOTATE_TASK_END 标记。

请注意，代码中故意包含了一个错误。每个任务都访问动态分配的数组 queens。这将导致数据竞争，但当顾问执行正确性建模时会检测到它。

标注并不实际实现并行性；相反，它们帮助您回答“如果我在此处插入并行性会发生什么？”的问题。当顾问运行代码时，代码仍以串行方式运行，顾问使用标注来预测并行行为将如何。

标注 ANNOTATE_LOCK_ACQUIRE 和 ANNOTATE_LOCK_RELEASE 用于保护共享变量。对共享变量的操作在这两个标注内执行：

```
ANNOTATE_LOCK_ACQUIRE(0);
shared_variable++;
ANNOTATE_LOCK_RELEASE(0);
```

通常，您应该仅在运行正确性工具并发现未受保护的数据共享情况后才添加锁标注。

### 检查适用性

在向代码添加标注后，您可以使用顾问生成 *适用性报告*。适用性报告显示并行性的效果以及可能实现的扩展性。

适用性报告的“所有站点”窗格以表格形式显示每个站点的加速比（参见图 2-3）。您可以建模 CPU 数量，以查看每个站点对不同 CPU 数量的响应。

![](img/6cf231bd95f5ddb5207149d4a602ff55_63_0.png)

图 2-3：在适用性报告中建模加速比

“选定站点”窗格显示加速比的图形摘要。顾问知道并行性开销对运行程序的影响。您可以使用此窗格来推测降低开销的好处。

### 检查正确性

在创建适用性报告后，您可以使用顾问检查任何潜在的数据共享问题。您可以通过选择顾问工具栏上的“正确性分析”按钮来启动正确性检查。顾问会在正确性报告中列出所有检测到的错误（参见图 2-4）。

![](img/6cf231bd95f5ddb5207149d4a602ff55_63_1.png)

图 2-4：顾问中的正确性报告





## 替换注解

一旦您对适用性和正确性报告的结果感到满意，最后一步就是将源代码中的注解更改为真正的并行编程构造。您可以从 Parallel Composer 支持的并行模型系列中选择这些构造，如第 7 章“实现并行性”中所述。此过程不是自动的；您需要亲自进行更改并修复报告中识别出的潜在正确性问题。

> 您可以在第 10 章“并行顾问驱动设计”中找到有关 Advisor 的更多详细信息。

## INTEL PARALLEL COMPOSER XE

Intel Parallel Composer XE 包含以下内容：

- 优化的 C/C++ 和 Fortran 编译器
- 一组线程和优化库
  - Threading Building Blocks (TBB)
  - Integrated Performance Primitives (IPP)
  - Math Kernel Library (MKL)
- 调试工具
  - 适用于 Windows 的 Parallel Debugger Extension (PDE)
  - 适用于 Linux 的 Intel Debugger (IDB)

## Intel C/C++ 优化编译器

C/C++ 编译器是 Microsoft 编译器和 GNU GCC 编译器的直接替代品，用于创建优化代码。编译器和库共同支持 Intel 的并行模型系列，如第 1 章中所述。

表 2-2 列出了编译器的一些关键功能（详细内容分别在第 4 章“生成优化代码”、第 5 章“编写安全代码”和第 7 章“实现并行性”中讨论）。

## 表 2-2：Intel C/C++ 编译器的关键功能

| 优化 | 描述 |
|---|---|
| 自动优化 | 为速度或大小优化应用程序。使用 /O1 选项优化大小，/O2 优化速度，/O3 进行更激进的速度优化。 |
| 过程间优化 (IPO) | 执行跨文件优化（有时称为 _全局优化_）。 |
| 配置文件引导优化 (PGO) | 应用程序的初始运行驱动编译器选项。 |
| 自动向量化 | 将循环内的计算转换为使用 SSE 指令。使用此选项通常可以实现显著的性能改进。 |
| 浮点性能 | 控制浮点运算的精度和速度。对于某些应用程序，可以降低浮点计算的精度（使用编译器开关）以获得更快的结果。 |
| 内置函数 | 插入 SSE、数据预取和其他优化例程。 |
| 并行化 | |
| Cilk Plus | 提供并行化程序的最简单方法。 |
| OpenMP | 提供对 OpenMP 3.0 的支持。 |
| 自动并行化 | 提供以循环为中心的自动并行性。 |
| 工具和报告 | |
| 引导式自动并行化 (GAP) | 建议满足自动并行化和自动向量化所需的代码更改。 |
| 优化报告 | 提供所有优化阶段的详细报告。 |
| 静态安全分析 (SSA) | 检查可能危及正在开发的应用程序的安全问题。 |

## 配置文件引导优化

在 PGO 中，您通过运行正在开发的实际应用程序来创建一组统计信息或配置文件，然后将此信息反馈到程序的编译阶段，使用配置文件自动影响编译器的行为。PGO 分为三个阶段（参见图 2-5）：

1. 使用编译器选项 `/Qprof-gen` 构建应用程序的插桩版本。您使用插桩来捕获有关应用程序行为的运行时信息。

2. 执行插桩应用程序 `my_app.exe`。程序运行时，插桩会生成一个 `.dyn` 文件，其中包含程序执行的信息。

在阶段 2 中使用适当的测试数据非常重要。如果应用程序在不同类型的测试数据下表现截然不同，则多次运行阶段 2 可能很有价值。

3. 使用编译器选项 `/Qprof-use`，这会导致编译器使用 `.dyn` 文件生成优化后的应用程序。

阶段 1. 构建应用程序的插桩版本。

阶段 2. 运行插桩应用程序。此步骤可以使用不同的测试数据重复，生成多个 .dyn 文件。

阶段 3. 构建应用程序的优化版本。

![](img/6cf231bd95f5ddb5207149d4a602ff55_66_0.png)

图 2-5：PGO 的三个阶段

PGO 通过以下方式改善应用程序性能：

- 重新组织代码布局
- 减少指令缓存问题
- 缩小代码大小
- 减少分支误预测

## Cilk Plus

Cilk Plus 是 C/C++ 的扩展，用于支持并行性。仅使用三个新关键字，Cilk Plus 就是向程序添加并行性的最简单方法之一。使用 Cilk Plus，您表达并行意图，而非并行控制。

Cilk Plus 具有以下关键特性：

- 关键字
- 归约器
- 数组表示法
- 元函数
- SIMD pragma

Cilk Plus 调度器在运行时决定是否并行运行代码。调度器会自动处理负载均衡。您可以使用以下关键字、环境变量和 API 来影响 Cilk Plus 程序：

- 关键字
  - cilk_spawn
  - cilk_sync
  - cilk_for
- 环境变量
  - CILK_NWORKERS
- API
  - __cilkrts_set_param("nworkers", "4")
  - __cilk_get_nworkers()
  - __cilkrts_get_total_workers()
  - __cilkrts_getworker_number()

运行 Cilk Plus 程序时，会创建若干工作线程，通常数量与主机系统上的核心数相同。您可以使用 Cilk Plus API 覆盖默认的工作线程数量。您也可以使用环境变量 CILK_NWORKERS 设置工作线程数量。

清单 2-1 展示了使用 cilk_spawn 和 cilk_sync 的示例。该程序计算斐波那契数列的第 40 个值。

![](img/6cf231bd95f5ddb5207149d4a602ff55_67_0.png)

```
LISTING 2-1: A simple Cilk program

#include <stdio.h>
#include <cilk/cilk.h>

long fibonacci(long n)
{
    long x, y;
    if (n < 2) return n;
    // find the n-1 number
    x = cilk_spawn fibonacci(n-1);
    // find the n-2 number
    y = fibonacci(n-2);
    // workers wait here until all have finished
    cilk_sync;
}

return (x*y);
}

int main()
{
    // work out the 40th value in fibonacci series
    long fib = fibonacci(40);
    // display the results
    printf("Fibonacci 50: %d\n",fib);
}
```

cilk_spawn 语句之后的行（即从 y = .. 开始）直到 cilk_sync 语句之前的部分称为延续。cilk_spawn 关键字允许运行时将 fibonacci(n-1) 与延续代码并行运行。在运行时，如果有空闲工作线程，调度器会从第一个工作线程窃取延续代码并将其分配给第二个工作线程。同时，第一个工作线程继续执行对 fibonacci(n-2) 的调用。

Cilk Plus 归约器用于通过替代非局部变量来防止数据竞争。在清单 2-2 中，原本为整数的变量 j 已更改为归约器。此更改可防止发生数据竞争。在运行时，每个工作线程都会获得归约器的自己的视图。

![](img/6cf231bd95f5ddb5207149d4a602ff55_68_0.png)

## 清单 2-2：使用 Cilk Plus 归约器的示例

```
#include <cilk/cilk.h>
#include <cilk/reducer_opadd.h>
#include <stdio.h>

int main()
{
    cilk::reducer_opadd<int> j;

    cilk_for(int i = 0; i < 100; i++)
    {
        j += i;
    }
    printf("J is %d",j.get_value());
}
```

当并行线程汇合时，各个视图的值会重新合并在一起。您可以在 printf 语句中通过调用归约器函数 get_value() 来检索合并后的值。用于合并值的操作特定于所使用的归约器类型。在此示例中，归约器类型为 reducer_opadd，因此视图是通过将值相加来合并的。表 2-3 列出了其他可用的 Cilk Plus 归约器。您也可以编写自己的归约器。





## 表 2-3: Cilk Plus 规约器

| 规约器 | 描述 |
| :--- | :--- |
| reducer_list_append | 将项添加到列表末尾 |
| reducer_list_prepend | 将项添加到列表开头 |
| reducer_max | 查找一组值中的最大值 |
| reducer_max_index | 查找一组值中最大值的索引 |
| reducer_min | 查找一组值中的最小值 |
| reducer_min_index | 查找一组值中最小值的索引 |
| reducer_opadd | 执行求和 |
| reducer_ostream | 提供可并行写入的输出流 |
| reducer_basic_string | 使用 append 或 += 操作创建字符串 |

> Cilk Plus 是向程序添加并行性的最简单方法之一。

数组表示法为数组提供数据并行性。元素函数是可应用于数组和标量以实现数据并行性的函数。SIMD pragma 用于强制向量化。如果编译器未能对代码进行向量化，则会发出警告。

清单 2-3 是使用数组表示法和元素函数的示例。a[] 和 b[] 中的每个数组元素相加，将结果放入 c[] 中。以下行执行相同的计算：

```
int sum = _sec_reduce_add(c[:]);
for(int i=0; i<4; i++) c[i] = a[i] + b[i];
```

## 清单 2-3: 数组表示法简单示例

```
int main()
{
int a[] = {1,2,3,4};
int b[] = {2,4,6,8};
int c[] = {0,0,0,0};
c[:]=a[0:4] + b[0:4]; // 3,6,9,12
int sum = _sec_reduce_add(c[:]); // 30
return sum;
}
```

## OpenMP

OpenMP 是并行编程的成熟标准。Intel Parallel Composer 支持 OpenMP 3.0 版本。OpenMP 由可用于逐步向代码添加并行性的 pragma、API 和环境变量组成。

清单 2-4 中的 OpenMP 任务示例展示了如何使用任务。要使用 Intel 编译器成功构建代码，必须使用 /Qopenmp 选项。

## 清单 2-4: OpenMP 任务简单示例

```
#include <stdio.h>
#include <conio.h>
int main()
{
    int j = 0;
    // create a parallel region
    #pragma omp parallel
    {
        // this task will run on just one thread
        #pragma omp single nowait
        #pragma omp task
        {
            for (int i = 0; i < 10; i++)
            {
                // every time loop iteration hits this next line
                // an omp task will be created and will
                // be run the moment a thread is available
                #pragma omp task firstprivate(i)
                {
                    #pragma omp atomic
                    j++;
                    printf("i: %d thread:%d\n",i,omp_get_thread_num());
                } // end #pragma omp task
            } // end for ...
        } // end #pragma omp single nowait
    } // end #pragma omp parallel
    return 0;
}
```

在 #pragma omp parallel 开始时，会提供一个线程池。#pragma omp single 语句确保以下代码块仅由一个线程执行。

在单个运行线程中有一个循环，该循环导致 #pragma omp task 语句创建十个任务。任务创建后，可由第一个可用的空闲线程执行。

当单个线程创建完所有任务后，运行该线程的线程即可供 OpenMP 运行时使用——nowait 子句确保线程立即释放。

在 #pragma omp parallel 块末尾存在一个隐式屏障：在所有线程完成工作之前，没有线程可以越过此点。

变量 j 可能导致数据竞争，因此在原子操作中对其递增。

## Intel Threading Building Blocks

Intel Threading Building Blocks (TBB) 是用于并行化 C++ 程序的 C++ 模板库。只有当你使用 C++ 编写程序并且熟悉模板、重载和继承等概念时，使用 TBB 为程序添加并行性才有意义。

TBB 已获得广泛采用，许多商业软件产品的并行性在底层由 TBB 提供。

该库根据 GNU 公共许可证 (GPL) 和非 GPL 开发提供。随 Parallel Studio 附带的版本为非 GPL 版本。

TBB 包含以下组件：

- 并行算法
- 任务调度器
- 并发容器
- 线程局部存储和可扩展内存分配器
- 低级同步原语

工作的主要单元是任务，由工作窃取调度器进行调度。调度器将任务分配给线程，并将其保存在队列中。当某个线程的任务队列为空时，调度器会从另一个线程的队列中窃取一个任务，从而使所有线程保持忙碌。

可以将 TBB 与其他并行语言构造混合使用。例如，可以使用 Cilk Plus 编写并行程序，并使用 TBB 提供内存分配和同步。表 2-4 列出了 TBB 中可用的一些模板。

## 表 2-4: 一些 TBB 模板

| 算法 | 描述 |
|------------|-------------|
| parallel_for | 对一组值执行并行迭代 |
| parallel_reduce | 对一组范围计算归约 |
| parallel_scan | 计算并行前缀 |
| parallel_do | 并行处理工作项 |
| parallel_for_each | 提供 std::for_each 的并行变体 |
| parallel_pipeline | 执行流水线执行 |
| parallel_sort | 对序列进行排序 |
| parallel_invoke | 并行求值多个函数 |
| 容器 | |
| concurrent_hash_map | 提供支持并发访问的关联容器 |
| concurrent_queue | 提供支持并发操作的队列 |
| concurrent_bounded_queue | 提供支持并发操作的有界双端队列 |
| concurrent_vector | 提供可并行增长和访问的向量类 |
| concurrent_unordered_map | 提供支持并发插入和遍历的容器 |
| 原语 | |
| mutex | 提供线程对代码段的互斥访问 |
| atomic | 用于原子操作 |
| 分配器 | |
| tbb_allocator | 分配内存（可能不可扩展） |
| scalable_allocator | 提供可扩展内存分配 |
| zero_allocator | 分配已清零的内存空间 |
| aligned_space | 分配未初始化的内存空间 |

清单 2-5 展示了使用 parallel_for 算法打印循环变量值的示例。

## 清单 2-5: TBB parallel_for 算法简单示例

可在 Wrox.com 上下载

```
#include "tbb/tbb.h"
#include <stdio.h>
using namespace tbb;

int main()
{
    parallel_for( size_t(0), size_t(20), size_t(1),
   [=] (size_t n) {
        std::printf("%d ", n);
     }
});
    return 0;
}
```

parallel_for 的前三个参数是循环起始值、循环结束值和循环增量值。

第 8 到 10 行定义了一个 lambda 函数，该函数由 C++0x 标准支持。必须将选项 /Qstd=c++0x 与 Intel 编译器一起使用，才能成功构建清单 2-5 中所示的代码。该参数不必是 lambda 函数；也可以使用普通 C 函数。

第 8 行中的参数 n 是当前循环计数器。调度器通过此变量传入当前循环次数。

第 9 到 10 行是 lambda 函数的主体，每次迭代执行一次。

TBB 调度器在不同的 TBB 任务之间负载均衡循环迭代，执行顺序不确定。

## Intel Integrated Performance Primitives

Intel 集成性能原语 (IPP) 库是一个涵盖音频、视频、语音、数据压缩、信号处理和密码学的庞大函数集合（参见表 2-5）。在编写自己的库和算法之前，应考虑改用 IPP。此库可能会让你免于“重复造轮子”，并大幅缩短开发时间。

| 库 | 领域 |
|---|---|
| ippAC | 音频编码 |
| ippCC | 颜色转换 |
| ippCH | 字符串操作 |
| ippCP | 密码学 |
| ippCV | 计算机视觉 |
| ippDC | 数据压缩 |
| ippDI | 数据完整性 |
| ippGEN | 生成的函数 |





| Function | Description |
| :--- | :--- |
| `ippIP` | 图像处理 |
| `ippJP` | 图像压缩 |
| `ippMX` | 小型矩阵运算 |
| `ippRR` | 渲染和 3D |
| `ippSC` | 语音编码 |
| `ippSP` | 信号处理 |
| `ippSR` | 语音识别 |
| `ippVC` | 视频编码 |
| `ippVM` | 向量数学 |

IPP 中的函数针对不同架构进行了优化。一个顶层的、与架构无关的函数在运行时确定主机支持哪个指令集，然后调用相应的架构特定的低级函数。这种技术称为 *软件分发*，在运行时自动完成。在不需要分发的地方，可以直接链接到较低级别的优化库。您可以将应用程序与 IPP 库静态或动态链接。

## 应用程序示例

图 2-6 给出了 IPP 库中快速傅里叶变换（FFT）函数用于声音流实时处理的示例。

![](img/6cf231bd95f5ddb5207149d4a602ff55_74_0.png)

图 2-6：实时声音处理

该设计是一个程序的一部分，该程序在播放波形文件时更改其特征。声音的读取和播放使用 Windows DirectSound，并实时应用 FFT。

从波形文件读取一个数据块 Block Stream。读取每个块时，播放和写入指针作为循环缓冲区维护。

将循环缓冲区的地址传递给 FFT 函数，之后使用操作块修改声音；最后，修改后的声音数据进行逆 FFT 并写回循环缓冲区。

清单 2-6 显示了如何调用 IPP FFT 函数。代码不完整，但展示了如何使用 IPP 实现 FFT。FFT 函数 ippsFFTFwd_RToPerm_32f 执行实际的 FFT。初始化使用 ippsFFTInitAlloc_R_32f 和 ippsZero_32fc 函数进行。

```
// Function that will call IPP FFT
int FFT(float in[], const float out[], int len)
{
    int power = 12;
    Ipp32f* pFilterCCS;
    IppsFFTSpec_R_32f *pFFTSpec;
    // allocate space for FFT
    pFilterCCS = (Ipp32f*)ippsMalloc_32f(len+2);
    // FFT configure
    Ipp32fc one = (1.0, 0.0);
    // zero initialize the FFT space
    ippsZero_32fc( pFilterCCS, len/2+1 );
    // initialize the FFT
    ippsFFTInitAlloc_R_32f( &pFFTSpec,
        power, IPP_FFT_DIV_BY_SQRTN, ippAlgHintFast );
    // do the FFT
    ippsFFTFwd_RToPerm_32f(in, (Ipp32f*)out, pFFTSpec, 0 );
    // free up the FFT space
    ippsFree(pFFTSpec);
    return 0;
}
```

## IPP 与多线程

某些库函数已经并行化。还提供了非并行化版本的库。您可以通过查看 IPP 安装目录文档目录中的文件 ThreadedFunctionsLists.txt 来找到线程化函数列表。

IPP 中的所有函数都是线程安全的，这意味着您可以安全地在并行代码中使用它们，知道这些函数不会出现竞争条件。

IPP 库为每个应用领域提供了一系列性能测试。

> 在多线程或并行应用程序中使用任何库时，使用线程安全的库非常重要。所有 IPP 库都是线程安全的。

## Intel Parallel Debugger Extension

Intel Parallel Debugger Extension (PDE) 提供：

- 线程数据共享分析
- Cilk Plus 和 OpenMP 感知
- SSE 寄存器查看/调试

PDE 与标准 Visual Studio 调试器协同工作，并提供额外功能以帮助调试并行应用程序。图 2-7 显示了 PDE 窗口的一些示例。

![](img/6cf231bd95f5ddb5207149d4a602ff55_76_0.png)

图 2-7：并行调试器扩展中的一些窗口

> 您可以在第 11 章“调试并行应用程序”中找到有关 PDE 的更多详细信息。

## Intel Debugger

Intel Debugger (IDB) 是 Linux 平台上可用的独立调试器。它具有您期望的调试器的所有功能，包括断点、监视点、单步执行、源代码和反汇编视图。

IDB 具有自己的图形用户界面以及命令行界面。上一节中提到的所有并行调试功能在 IDB 中均可用。

## Math Kernel Library

Math Kernel Library (MKL) 是一组用于科学、工程和金融应用程序的数学例程。该库经过良好优化，通常比手工编写的代码或其他可比库提供更出色的结果。MKL 中的库和函数在 HPC 社区中广为人知，因此此处不再进一步描述。

MKL 提供以下功能：

- 密集线性代数
  - 基本线性代数子程序 (BLAS)
  - 线性代数软件包 (LAPACK)
  - 信任域求解器
- 稀疏线性代数
  - 稀疏 BLAS
  - 稀疏格式转换器
- 稀疏求解器
  - PARDISO 直接稀疏求解器
  - 迭代稀疏求解器
  - 预处理器
- 快速傅里叶变换
- 优化的 LINPACK 基准
- 向量数学库
- 向量随机数生成器
- 集群支持
  - 可扩展 LAPACK (ScaLAPACK)
  - 集群 FFT

您可以在 Fortran 或 C/C++ 代码中使用库函数。某些函数具有内部实现并行性的变体。所有函数都是线程安全的。

清单 2-7 显示了如何使用 MKL 执行矩阵乘法。两个矩阵 A 和 B 被填充随机数。函数 cblas_sgemm 用于乘以 A 和 B 并将结果写入 c。

```
LISTING 2-7: Using the MKL to perform a matrix multiplication
#include <stdlib.h>
#include <time.h>
#include "mkl_blas.h"
#define MATRIX_SIZE 100
#define BUFFER_SIZE MATRIX_SIZE * MATRIX_SIZE
int main(void)
{
    float A[BUFFER_SIZE];
    float B[BUFFER_SIZE];
    float C[BUFFER_SIZE];

    // seed the random number generator
    srand( (unsigned)time( NULL ) );

    // initialize the matrices with random values
    for (int i = 0; i < BUFFER_SIZE; i++)
    {
        A[i] = rand();
        B[i] = rand();
        C[i] = 0;
    }

    // matrix multiply using MKL
    cblas_sgemm(
        CblasRowMajor,
        CblasNoTrans,
        CblasNoTrans,
        MATRIX_SIZE, MATRIX_SIZE, MATRIX_SIZE, 1.0,
        A, MATRIX_SIZE,
        B, MATRIX_SIZE, 0.0,
        C, MATRIX_SIZE
    );
}
```

代码片段 Chapter2\2-7.cpp

由于 MKL 设计为与多种编译器和操作系统组合配合使用，因此 Parallel Studio XE 随附多个库变体。您可以使用 [在线向导](http://software.intel.com/en-us/articles/intel-mkl-link-line-advisor/) 来帮助决定使用哪个 MKL 库。

## VTUNE AMPLIFIER XE

VTune Amplifier XE 是一个用于查找应用程序瓶颈的分析工具。您可以在算法级别进行分析，重点关注代码，也可以在更高级别进行分析，考虑代码在处理器微架构上的性能：

- 算法分析
  - 热点
  - 并发性
  - 锁和等待
- 高级分析
  - 常规探索
  - 内存访问
  - 带宽
  - 周期和 uOps
  - 前端调查

分析结果以图形方式显示。可以并排显示多个结果的比较。

高级别分析依赖于 _基于事件的采样_，它使用处理器中的计数器来衡量代码的执行情况。有关详细信息，请阅读第 12 章“使用 VTune Amplifier XE 进行基于事件的分析”。

四步调优方法的第一阶段（参见第 3 章）使用 Amplifier 查找代码热点。在最终调优步骤中，Amplifier 检测任何并行开销并确定代码的并行程度。

所有分析都应在应用程序的优化版本上进行。

> 在应用程序的优化版本上使用 Amplifier。

## 热点分析

热点分析用于查找消耗最多 CPU 活动的代码部分。热点是并行运行的主要候选者（参见图 2-8）。窗口的顶部给出热点摘要，列表顶部是最大的热点。最右侧是突出显示的热点的调用堆栈。窗口底部是时间线视图。

## 并发性分析

并发性分析给出应用程序运行并行程度的摘要。_并发性_ 是衡量有多少线程并行运行的指标。彩色条是每个函数耗时的摘要，条的颜色指示并发性的程度。您可以按模块、线程、处理器和利用率过滤图表中的信息（参见图 2-9）。

## 锁和等待分析

锁和等待分析显示程序正在等待同步的位置。支持两组同步对象：用于线程间同步的对象，以及用于 I/O 操作等待的对象。





![](img/6cf231bd95f5ddb5207149d4a602ff55_80_0.png)

图 2-8: 使用 Amplifier 进行热点分析

![](img/6cf231bd95f5ddb5207149d4a602ff55_80_1.png)

图 2-9: 使用 Amplifier 进行并发分析

在图 2-10 中，最长的红色条形指示正在导致最长等待时间的同步对象。您应优先修复这些对象。

您也可以从命令行启动 Amplifier XE。当您从命令行执行性能分析时，结果将以文本形式显示。您也可以在 Amplifier XE 的图形版本中查看从命令行生成的结果。

![](img/6cf231bd95f5ddb5207149d4a602ff55_81_0.png)

图 2-10: 使用 Amplifier 进行锁和等待分析

### 反汇编源代码视图

您可以使用 Amplifier XE 下钻到代码的反汇编视图。您可以选择显示汇编代码、源代码，或交错的汇编代码和源代码。

## PARALLEL INSPECTOR XE

Intel Parallel Inspector XE 用于检查线程和内存分配错误。Inspector XE 在运行时检测这些错误，通常针对待测程序的未优化版本进行工作。会检测数据竞争和死锁，并定位其位置。

### 预定义的分析类型

Inspector XE 是一种动态分析工具，在应用程序运行时对其进行观察。当 Inspector XE 启动应用程序时，它会先对二进制文件进行插桩，然后开始捕获运行时信息。提供多种预定义的分析类型（参见图 2-11）。

当 Inspector XE 执行代码时，即使错误在运行时并未实际导致问题，也会将其标记为错误。例如，如果您运行的代码存在潜在死锁但死锁并未实际发生，Inspector XE 仍会识别出潜在问题并报告它。

![](img/6cf231bd95f5ddb5207149d4a602ff55_82_0.png)

图 2-11: 控制分析深度

### 错误和警告

Inspector XE 会报告以下类型的错误和警告：

- 线程错误
  - 数据竞争
  - 死锁
  - 锁层次结构违规
  - 潜在的隐私侵犯
  - 其他线程信息
- 内存错误
  - GDI 资源泄漏
  - 不正确的 memcpy 调用
  - 无效的释放操作
  - 无效的内存访问
  - 无效的部分内存访问
  - 内核资源泄漏
  - 内存泄漏
  - 未初始化的内存访问
  - 未初始化的部分内存访问

图 2-12 和 2-13 展示了结果的显示方式。

![](img/6cf231bd95f5ddb5207149d4a602ff55_83_0.png)

图 2-12: Inspector XE 中的线程错误报告

Inspector XE 报告的一些错误可能是误报——也就是说，它们并非真正的错误，但工具认为它们是错误。此类错误可以添加到抑制文件中，并在后续运行中被忽略。

除了 Inspector XE 的图形界面版本外，还提供命令行版本的 Inspector，结果以文本形式显示。您也可以在工具的图形版本中查看从命令行生成的结果。

> 您可以在第 8 章“检查错误”中阅读有关 Inspector XE 的更多内容。

![](img/6cf231bd95f5ddb5207149d4a602ff55_84_0.png)

图 2-13: Inspector XE 中的内存错误报告

## 静态安全分析

SSA 的主要目标是增强应用程序抵御安全攻击的能力；它也可用于检测某些编程错误。SSA 依赖于 Composer XE 和 Inspector XE。编译器执行分析，Inspector XE 显示结果。

分析会检查以下内容：

- 缓冲区溢出
- 指针和堆存储的误用
- C/C++ 语言和库的不安全或不正确使用
- Fortran 语言和库的不安全或不正确使用
- OpenMP 的误用
- Cilk Plus 的误用

当编译器执行 SSA 时，不会生成可运行的可执行文件；但是，它会生成包含额外信息的中间目标文件，这些信息会在链接阶段进行分析。

> 有各种脚本可帮助准备分析。有关更详细的描述，请参见第 5 章“编写安全代码”。

## 使用 PARALLEL STUDIO XE 的不同方法

Parallel Studio XE 包含许多不同的组件，可帮助您编写并行代码，并支持多种使用模式。并非所有开发人员都坚持采用某一种特定的做法。使用 Parallel Studio XE 时，请花点时间考虑哪种 Parallel Studio 使用方法可能适合您。以下是一些可能有所帮助的建议：

- 如果您希望获得尽可能多的指导 — 使用 Parallel Advisor，它提供开发并行性的高级方法论。Advisor 使用底层工具的技术，但不依赖您启动单个工具。这种方法论并不适合所有人。如果您希望在实现之前找到一种有助于建模并行性的技术，并保持对所做工作的全局视图，那么这可能适合您。第 10 章和第 18 章专门介绍使用 Advisor 驱动的方法论开发代码。

- 如果您希望控制单个分析和开发步骤 — 使用 Parallel Studio XE 中的单个工具，直接从工具栏启动工具（而不是依赖 Advisor）。您可以将 Parallel Studio XE 中的工具（Amplifier XE、Composer XE 和 Inspector XE）作为流行的四步开发周期的一部分来使用。第 3 章介绍了四步开发周期：分析、实现、错误检查和调优。

- 如果您厌恶图形用户界面或偏好脚本驱动的开发 — 使用以编译器为中心的方法，所有开发工作都仅使用命令行工具从代码核心部分进行。您可以从命令行驱动编译器、库、Amplifier XE 和 Inspector XE。

## 摘要

Parallel Studio XE 包含您编写和调试简单及复杂并行应用程序所需的大部分工具。

Composer XE 包含 C/C++ 和 Fortran 编译器以及一组经过优化的线程安全库，可用于编写经过优化/并行化的代码。Amplifier XE 和 Inspector XE 用于对应用程序进行性能分析和错误检查。Parallel Advisor 使您能够在承诺特定实现之前，对将并行性引入代码所产生的影响进行建模。

下一章将为您提供机会，通过动手示例尝试使用 Parallel Studio。

## Parallel Studio XE 给不耐烦者

### 本章包含什么？

- 添加并行性的四步方法论概述
- 使用 Cilk Plus 添加并行性
- 使用 OpenMP 添加并行性

上一章介绍了使用 Intel Parallel Studio XE 的三种方式：Advisor 驱动的设计、以编译器为中心的开发以及四步方法论。

本章介绍了将串行程序转换为并行程序的四步方法论。本章的实践内容将指导您完成创建完全并行化程序的步骤。

在本章的示例中，您将使用两种并行模型（Intel Cilk Plus 和 OpenMP）向串行代码添加并行性。Cilk Plus 被认为是向程序添加并行性的最简单方法之一。OpenMP 是一个公认的标准，许多并行程序员传统上一直在使用它。

您将使用 Intel Parallel Studio XE 的各种关键组件来实现并行化。本章介绍了如何使用 Intel VTune Amplifier XE 2011（一款易于使用且功能强大的性能分析工具）来识别串行应用程序中的热点，以及分析并行程序的同步性、效率和负载均衡。

您将使用 Composer XE 构建新并行化的应用程序，然后使用 Intel Inspector XE 2011 揭示线程和内存错误。最后，您将返回 Amplifier XE 以检查线程并发性并进行微调。





## 四步法方法论

起初，将串行程序并行化可能看起来相当简单，用户只需遵循一组简单的规则并运用常识。但这并不总能实现运行速度符合预期的最高效并行程序。事实上，错误的并行化尝试可能会导致程序运行速度比原始串行版本更慢，即使所有并行核心都在运行。

如图 3-1 所示的四步法，是向程序添加并行性的一种经过验证的方法。

![](img/6cf231bd95f5ddb5207149d4a602ff55_87_0.png)

- 1. 分析串行程序以寻找并行化机会。这可能是最重要的一步；在此做出的决策将影响最终的并行化程序。
- 2. 使用您选择采用的并行模型中的构造来实现并行性。
- 3. 调试或检查是否引入了任何并行类型错误。程序是否运行正确？是否存在线程或内存错误？
- 4. 调优并行应用程序。所有线程是否都在做等量的工作？由于添加并行性，程序中是否引入了过多的开销？

除了调试步骤之外，您应该在应用程序的优化版本上执行这些步骤。

## 示例 1：使用 Cilk Plus

在此示例中，您将使用 Cilk Plus 向串行程序添加并行性。随后，您将使用 OpenMP 对同一段串行代码进行并行化。

## 获取合适的串行程序

并非所有串行程序都适合进行并行化。并行化本身会带来开销，在考虑程序是否会从并行化中受益时，必须将其考虑在内。您必须通过运行并行程序并使用分析工具，对其进行广泛测试，以确保其结果与串行版本相同。

清单 3-1 显示了您将使用四步法进行并行化的简单串行程序。这是一个人为构造的程序，用于展示并行化问题。

该程序包含两个循环：一个外层循环和一个内层工作循环。外层循环设计为多次运行计时的内层循环；这可以揭示由计算机执行的其他后台任务引起的计时变化。工作循环运行所花费的时间会被捕获并报告。工作循环本身会迭代多次，每次迭代包含两个进一步嵌套的循环，用于计算等差数列的和。两个数列中的项数由工作循环的循环计数决定。也就是说，随着工作循环迭代计数的增加，数列中的项数增加，这意味着计算每个数列所需的工作量更多。

然后，将每个数列的平方根的倒数加到一个运行总数中；这在工作循环结束时输出。这可以防止编译器将所有计算出的值优化掉。此外，每次工作循环结束后的输出会揭示工作循环迭代的次数以及其运行所花费的时间。

![](img/6cf231bd95f5ddb5207149d4a602ff55_88_0.png)

清单 3-1：起始串行程序

```c
// Example Chapter 3 Serial Program
#include <stdio.h>
#include <windows.h>
#include <mmsystem.h>
#include <math.h>

const long int VERYBIG = 100000;
// *********************************************
int main( void )
{
    int i;
    long int j, k, sum;
    double sumx, sumy, total;
    DWORD starttime, elapsedtime;
// ------------------------------------------------
// Output a start message
printf( "Non Parallel Timings for %d iterations\n\n", VERYBIG );

// repeat experiment several times
for ( i=0; i<6; i++ )
{
    // get starting time
    starttime = timeGetTime();
// reset check sum & running total
sum = 0;
total = 0.0;
// Work Loop, do some work by looping VERYBIG times
for( j=0; j<VERYBIG; j++ )
{
  // increment check sum
  sum++ ;
  // Calculate first arithmetic series
  sumx = 0.0;
  for( k=0; k<j; k++ )
    sumx = sumx + (double)k;
  // Calculate second arithmetic series
  sumy = 0.0;
  for( k=j; k>0; k-- )
    sumy = sumy + (double)k;
  if( sumx > 0.0 ) total = total + 1.0 / sqrt( sumx );
  if( sumy > 0.0 ) total = total + 1.0 / sqrt( sumy );
}
// get ending time and use it to determine elapsed time
elapsedtime = timeGetTime() - starttime;
// report elapsed time
printf("Time Elapsed %ld mSecs Total=%lf Check Sum = %ld\n",
       (int)elapsedtime, total, sum );
}
// return integer as required by function header
return 0;
// ***********************************************************************
```

代码片段 Chapter3\3-1.cpp

即使是初学者 C 程序员也应该能够理解此程序的大部分内容；然而，它确实包含几行值得解释的代码。该程序调用 Windows API 函数 `timeGetTime()`，该函数以毫秒为单位返回当前系统时间。通过在主工作循环之前和之后调用此函数，您可以确定执行循环所涉及的时间。该函数以 `DWORD` 类型变量返回时间。查看程序代码的开头，您可以看到进行了许多声明：

- #include <stdio.h>，以便以通常方式启用程序的输入和输出。
- #include <windows.h>，以便启用 `DWORD` 变量类型的声明。
- #include <mmsystem.h>，因为它包含库函数 timeGetTime() 的原型。
- const long int VERYBIG = 100000，它设置了一个常量，用于控制主工作循环重复的次数。这是控制变量，您可以更改它以改变要执行的工作量，从而改变所花费的时间。这显示为 100000。

## 运行串行示例程序

在进行任何并行化之前，构建并运行现有串行版本的程序是个好主意。这为应用程序提供了基准，并显示输出应该是什么样子。并行化后，您应始终检查程序的输出是否与串行版本保持相同。

## 创建项目

要在 Microsoft Visual Studio 中创建新项目，请执行以下步骤：

- 1. 在 Microsoft Visual Studio 中创建新项目；它应为无预编译头的空控制台应用程序项目。添加新的 C++ 代码文件并粘贴清单 3-1 中的代码。
- 2. 在屏幕顶部的下拉框中选择项目的 Release 版本（图 3-2）。
- 3. 添加额外的库，以便可以使用 timeGetTime()。选择项目属性，并将库名 winmm.lib 添加到链接器输入类别的其他依赖项字段中（图 3-3）。
- 4. 选择项目属性，并确保优化设置为最大速度（图 3-4）。

> 为避免在本章后面使用 Cilk Plus reducer 时产生编译错误，重要的是文件扩展名为 .cpp，而非 .c。

![](img/6cf231bd95f5ddb5207149d4a602ff55_90_0.png)

图 3-2：选择 Release 配置

![](img/6cf231bd95f5ddb5207149d4a602ff55_91_0.png)

图 3-3：将 winmm.lib 添加到链接器选项

![](img/6cf231bd95f5ddb5207149d4a602ff55_91_1.png)

图 3-4：针对速度进行优化

## 运行代码的串行版本

您将构建应用程序的两个串行版本；第一个版本使用 Microsoft 编译器，然后第二个版本使用 Intel 编译器。

## 使用 Microsoft 编译器

您现在已准备好构建和运行串行示例。示例程序可以以通常方式使用 Microsoft 编译器构建。您可以通过按 Ctrl+F5 在 Visual Studio 中启动程序。图 3-5 显示了输出，使用初始控制常量 VERYBIG 设置为 100000。由于计算机系统之间的差异，您的输出计时可能会有所不同。






![](img/6cf231bd95f5ddb5207149d4a602ff55_92_0.png)

图 3-5: 使用 Microsoft 编译器进行 100,000 次迭代的串行计时

## 使用 Intel 编译器

程序的第一个版本是使用 Microsoft 编译器构建的。要更改为使用 Intel 编译器，请在 Microsoft Visual Studio 环境中执行以下步骤：

- 1. 选择 Project → Intel C++ Composer XE → Use Intel C++。

将弹出一个对话框，询问您是否希望重新配置项目以使用 Intel C++ 编译器。单击 OK。明智的做法是检查项目属性是否保持不变。

- 2. 生成并运行程序，比较结果。请记住使用 Ctrl+F5 运行。

您应该会发现可执行文件运行快得多，如图 3-6 所示。这是因为 Intel 编译器优化器在删除和重构冗余或昂贵的计算方面更聪明。

![](img/6cf231bd95f5ddb5207149d4a602ff55_92_1.png)

图 3-6: 使用 Intel 编译器构建的 100,000 次迭代的串行计时

check_sum 值是一个常量 100000，与内部或工作循环的迭代次数相同。Total 值是内部循环中涉及的算术计算的结果。如果要减少运行程序所需的时间，请将 VERYBIG 的值设得更小。图 3-7 显示了值为 10000 时的运行输出。

![](img/6cf231bd95f5ddb5207149d4a602ff55_92_2.png)

图 3-7: 10,000 次迭代的串行计时

## 步骤 1: 分析串行程序

此步骤的目的是找到在程序中添加并行性的最佳位置。在简单的程序中，您应该能够发现可能应用并行性的明显位置。但是，对于任何即使只是中等复杂度的程序，使用分析工具（例如 Intel Parallel Amplifier XE）是必不可少的。虽然这是一个相当简单的编程示例，但您可以将这些步骤应用于更复杂的程序。

## 使用 Intel Parallel Amplifier XE 进行热点分析

当 Intel Parallel Studio XE 安装到 Microsoft Visual Studio 中时，它设置了许多额外的工具栏，其中一个是用于 Intel Parallel Amplifier XE（在第 2 章中介绍）。Amplifier 是一个分析工具，在程序运行时收集和分析数据。

此示例使用 Amplifier XE 查找使用最多 CPU 时间的代码部分；这些部分被称为 *热点*，是并行化的首选候选项。

因为 Amplifier XE 会显著减慢程序的执行速度，所以建议您使用减少的数据运行应用程序。在可能的情况下，提供数据输入并减少循环迭代次数，以缩短运行时间。

对于此示例，外部循环减少到 1。这不会阻止 Amplifier 找到热点，因为外部循环只是多次运行相同的工作循环。在工作循环的第一次迭代中找到的热点，在任何后续迭代中都将相同。另外，保持 `VERYBIG` 设置为 10000。在使用 Amplifier 之前，您需要使用这些新设置重新生成。

> Amplifier XE 在第 6 章“在哪里进行并行化”中有更详细的描述。

## 开始分析

要开始分析，请执行以下步骤：

- 1. 从工具栏的 Amplifier XE 部分选择新建分析，如图 3-8 所示。这将打开启动页面。

![](img/6cf231bd95f5ddb5207149d4a602ff55_93_0.png)

图 3-8: 选择新的 Amplifier 分析

- 2. 选择分析类型 Hotspots，如图 3-9 所示。热点分析查找消耗最多 CPU 活动的代码。

![](img/6cf231bd95f5ddb5207149d4a602ff55_94_0.png)

图 3-9: Amplifier XE 的启动页面

- 3. 单击 Start 按钮。Amplifier 将对您的程序运行热点分析。因为您的程序结束时没有暂停，Amplifier 将自行启动并完成您的程序。

图 3-10 显示了结果。

![](img/6cf231bd95f5ddb5207149d4a602ff55_94_1.png)

图 3-10: 使用 Amplifier XE 进行热点分析

## 深入源代码

图 3-10 显示了每个函数花费了多少 CPU 时间。在此示例中，因为只有一个函数 main，所以只存在这一个条目。要检查热点的源代码，请双击函数 main 的条目。这将显示程序代码，热点显示为其右侧的条形，长度与每行花费的 CPU 时间成正比（图 3-11）。请注意，代码窗格已在 Amplifier 窗口中展开，并且 Parallel Studio 中的行号已打开。

在所示代码中，Amplifier 自动定位到消耗最多 CPU 时间的代码行——在此示例中为第 43 行。两组三行代码使用了大部分 CPU 时间；这些涉及计算两个等差数列的循环。与之相比，其余代码行消耗的 CPU 时间很少，因此不显示任何内容。这些算术循环是程序中的热点。您自己的计算机系统可能会给出不同的时间，但应遵循类似的模式。

您还应该注意，此运行的 Amplifier 结果放置在项目位置下的 Amplifier XE 文件夹中。您可以在屏幕左侧看到这一点。

![](img/6cf231bd95f5ddb5207149d4a602ff55_95_0.png)

图 3-11: 使用 Amplifier XE 进行热点分析，显示热点

并行化旨在将热点放置在并行区域内。您可以尝试对每个算术循环进行并行化。但是，如果尽可能多的代码位于并行区域内，并行化效果最好。将工作循环并行化会将两组热点放置在同一个循环中。

## 步骤 2: 使用 Cilk Plus 实现并行性

在识别代码中的热点后，您的下一步是以一种方式并行化代码，以便将热点包含在并行区域内。

要使代码并行，请执行以下步骤：

- 1. 将以下包含添加到程序顶部：

```cpp
#include <cilk/cilk.h>
```

- 2. 通过将 C++ for 循环更改为 cilk_for 循环来添加 cilk_for 循环。请注意，必须在循环控制括号内声明循环计数器：

```cpp
// Work Loop, do some work by looping VERYBIG times
cilk_for (int j=0; j<VERYBIG; j++)
```

- 3. 为完整起见，更改输出启动消息：

```cpp
/* Output a start message
printf("Cilk Plus Parallel Timings for %d iterations \\n\\n",VERYBIG );
```

就是这样！简单，不是吗？

嗯，不完全是。您还有几个问题需要克服。您应该使用 VERYBIG 设置为 10000 重新生成程序的 Release 版本，但将外部循环计数更改回原始的 6。

当您的程序现在运行时，它会创建一个线程池，线程数通常与核心数相同。这些线程已准备好在并行区域内可用。当到达并行区域（例如 cilk_for 循环）时，线程会动态地在它们之间分配执行循环的工作。理论上，这应该加快执行时间。

事实上，当您现在运行程序时，您会发现执行时间不仅没有减少，反而大幅增加。图 3-12 显示了使用 4 核安装的新计时。将这些计时与图 3-7 所示的串行版本进行比较；并行化版本要慢得多。请记住，所有 4 个核心都在运行，因此实际上比数字所暗示的慢四倍。另外，请注意 Total 和 Check Sum 的值不正确。

![](img/6cf231bd95f5ddb5207149d4a602ff55_96_0.png)

图 3-12: 初始 Cilk Plus 并行化程序的计时

显然，有问题。问题是，通过引入并行性，您也引入了由并发执行引起的问题。在接下来的几个步骤中，您将调查如何通过提高应用程序的速度和性能来修复这些问题。

## 步骤 3: 调试并检查错误

将并行性引入程序后，程序不再正确运行。此步骤检查程序，以查看是否存在任何并行类型的错误，例如死锁和数据竞争，




它们会导致程序变慢。这些错误是由多个线程同时读写同一数据变量引起的——这始终是潜在的麻烦根源。

## 检查错误

使用 Intel Parallel Inspector XE 可以查找数据竞争和死锁。建议在程序的调试版本上进行任何错误检查，而不是 Release 版本。在 Release 版本中构建会执行优化（包括内联），这可能会意外隐藏错误。使用调试构建还意味着 Inspector 报告的信息更精确，更贴近实际编写的代码。

运行 Inspector 分析比正常运行程序慢得多。与 Amplifier 类似，你应该通过减少循环次数和使用小数据集来缩短运行时间。

要检查错误，请执行以下步骤：

- 1. 将解决方案配置更改为调试版本，但暂时不要重新生成。

- 2. 由于 Inspector 运行缓慢，请将 VERYBIG 重置为仅 1000，并将外层循环减少到仅 1：

```
// repeat experiment several times
for(int i = 0; i++; )
```

循环第一次迭代中发现的错误会在后续循环中重复出现，因此没有必要设置更多循环。

- 3. 将依赖项 winmm.lib 添加到链接器中，与 Release 版本一样，并将其设置为不优化。当然，对于调试构建，任何优化都会被忽略，即使其选项已设置。

- 4. 重新生成应用程序。

- 5. 从工具栏启动 Inspector XE，并选择新分析（图 3-13）。

![](img/6cf231bd95f5ddb5207149d4a602ff55_97_0.png)

图 3-13：选择新的 Inspector 分析

- 6. 在 Inspector 的配置窗口中，选择分析类型“查找死锁和数据竞争”（图 3-14）。

![](img/6cf231bd95f5ddb5207149d4a602ff55_98_0.png)

图 3-14：选择查找死锁和数据竞争

- 7. 单击开始按钮。Inspector 运行你的程序，并在运行过程中进行分析。Inspector 将分析目标定为查找死锁和数据竞争，结果如图 3-15 所示。

Inspector 窗口左上角窗格汇总了问题。左下角窗格显示与任何选定问题相关的事件。尝试单击各个问题。在图 3-15 中，问题 P3（一个数据竞争）被选中；其关联事件列在下方窗格中。总共显示了五个问题（P2 到 P6），均显示为数据竞争。这些问题标记为红色圆圈中的 x。另一个问题“跨线程栈访问”实际上只是信息，由其关联的黄色三角形指示，可以忽略。

- 8. 双击 P3 问题以显示与其关联的代码（图 3-16）。

显示了两个代码片段，每个片段中都有一个事件的位置。顶部代码窗格“聚焦代码位置”显示在写入事件期间检测到数据竞争的位置。两个代码片段中的下方片段“相关代码位置”显示参与数据竞争的读取事件。

![](img/6cf231bd95f5ddb5207149d4a602ff55_99_0.png)

图 3-15：Inspector XE 分析检测到的线程错误摘要

![](img/6cf231bd95f5ddb5207149d4a602ff55_99_1.png)

图 3-16：源代码中暴露的数据竞争

从这两个代码片段可以确定，变量 `sumx` 是问题所在。聚焦代码位置窗格显示变量正在被更改（写入），位于代码第 37 行。相关代码位置窗格显示变量正在被读取，位于代码第 39 行。当多个线程运行时，存在一个线程更改 `sumx` 的值（重置为 0），而另一个并发运行的线程仍在使用它的危险，这会导致第二个线程获得错误的值。这被称为数据竞争。

检查其他数据竞争问题，你应该能够确定它们涉及哪些变量。导致数据竞争的变量完整列表是 `sum`、`total`、`sumx`、`sumy` 和 `k`。这五个变量均在函数开始时创建，其作用域为函数作用域。但是，无论这些变量是全局还是静态，后续的参数都将相同。在并行执行期间，所有线程都在竞争读取和写入这些函数作用域变量。这些被称为 `shared variables`，它们由并发执行的线程共享。为便于今后参考，它们将被称为 `nonlocal variables`。

> Inspector XE 在第 8 章“检查错误”中有更详细的描述。

## 缩小共享变量的作用域

查看变量 `k`、`sumx` 和 `sumy`，你可以看到它们完全在并行区域内设置和使用；它们在外部未被使用。解决此问题的一个方法是在并行区域内声明它们。当每个线程独立运行并行区域的代码时，它会创建这些变量的私有副本。它们将是每个线程的局部变量。

事实上，当声明 Cilk Plus 版本的 `for` 循环时，情况正是如此：其循环变量 `j` 在循环控制括号内声明。它是每个线程私有的局部变量。

你可以修改工作循环的前几行，如清单 3-2 所示。如果愿意，可以从程序顶部删除这些变量的原始声明。删除它们可以清理程序，并使其他程序员更容易理解，但是，如果你不从程序顶部删除这些变量，编译器只是创建局部作用域变量来覆盖程序顶部的变量。这也适用于循环计数器 `j`，它已在循环控制括号内重新声明。

```
LISTING 3-2: Amendments to beginning of the work loop for Cilk Plus implementation

// Work loop, do some work by looping VERYBIG times
cilk_for( int j=0; j<VERYBIG; j++ )
{
    long int k;
    double sumx, sumy;
    {
    // increment check sum
    sum += 1;
```

将工作循环控制变量 `VERYBIG` 设置为 100000，并将外层循环迭代值改回 6。然后重新生成应用程序的 Release 版本并重新运行。图 3-17 显示了在 4 核机器上此次新运行的计时。请记住，你的实际值可能因计算机而异。

![](img/6cf231bd95f5ddb5207149d4a602ff55_101_0.png)

图 3-17：使用循环局部变量的 Cilk Plus 并行化程序的计时

请注意，Total 和校验和值不正确，且在各次运行之间不一致。这些错误也是由数据竞争引起的，但在循环内局部制作有问题变量 `total` 和 `sum` 的线程私有副本在这种情况下没有帮助，因为这些变量必须在所有线程之间共享。

图 3-18 说明了当多个线程尝试在代码行中递增校验和时会发生什么：

```
sum += 1;
```

如图 3-18 所示，如果 `sum` 的初始值为 12，在两个线程都递增后，结果为 13，而不是预期的 14。

![](img/6cf231bd95f5ddb5207149d4a602ff55_101_1.png)

图 3-18：对全局变量的有问题访问

处理此类变量的一种解决方案是使用同步对象或原语，例如锁。这确保了同一时间只有一个线程可以访问它。同时需要访问的其他线程必须等待变量释放。但是，此解决方案的缺点是会减慢执行时间。或者，Cilk Plus 提供了一种称为归纳变量的特殊变量形式，将在下一节中讨论。

## 添加 Cilk Plus 归纳器

Cilk Plus 归纳器是解决并行代码中使用共享变量需求的对象。从概念上讲，归纳器可以被视为共享变量。但是，在运行时，每个



线程可以访问变量的私有副本（或视图），并且仅操作该副本。当并行线程结束时，它们对变量的视图会异步合并到单个共享变量中。这消除了数据竞争的可能性，而无需耗时的锁。

Cilk Plus 归约器用于替代普通非局部共享变量的定义。请记住，这里的非局部是指自动变量和静态函数变量以及程序全局变量。Cilk Plus 归约器必须在其将要使用的并行代码段作用域之外定义。

要将 Cilk Plus 归约器添加到代码中，请执行以下步骤：

- 1. 添加额外的头文件声明：

  `#include <cilk/reducer_opadd.h>`

- 2. 删除程序顶部中 sum 和 total 的声明。

- 3. 将变量 sum 和 total 重新声明为 Cilk Plus 归约器。归约器会隐式地将变量重置为 0，但明确说明你想要什么始终是个好主意。这能让你更好地控制。

  cilk::reducer_opadd<long int> sum(0);
  cilk::reducer_opadd<double> total(0.0);

将这些放在外层循环中，替换以下语句：

```
sum = 0;
total = 0.0;
```

这样可以确保在外层循环的每次迭代中，sum 和 total 都会被重置为零。

- 4. 修改 printf 语句以使用归约器函数 get_value()，它可提供归约器变量的合并值：

  printf("Time Elapsed %10d mSecs Total=%lf Check Sum = %ld\n",
         (int)elapsedtime, total.get_value(), sum.get_value() );

- 5. 生成并重新运行程序，以确保结果正确。

清单 3-3 给出了最终的 Cilk Plus 程序。

## 清单 3-3：并行化 Cilk Plus 程序的最终版本

```cpp
// Example Chapter 3 Cilk Plus Program
#include <stdio.h>
#include <windows.h>
#include <mmsystem.h>
#include <math.h>
#include <cilk/cilk.h>
#include <cilk/reducer_opadd.h>

const long int VERYBIG = 100000;

// ************************************************************************
int main( void )
{
    int i;

    DWORD starttime, elapsedtime;

    // -----------------------------------------------------------
    // Output a start message
    printf( "Cilk Plus Parallel Timings \n\n" );

    // repeat experiment several times
    for (i=0; i<6; i++)
    {
        // get starting time
        starttime = timeGetTime();

        // define check sum and total as reduction variables
        cilk::reducer_opadd<long int> sum(0);
        cilk::reducer_opadd<double> total(0.0);

        // Work Loop, do some work by looping VERYBIG times
        cilk_for( int j=0; j<VERYBIG; j++ )
        {
            // define loop local variables
            long int k;
            double sumx, sumy;

            // increment check sum
            sum += 1;

            sumx = 0.0;
            for (k=0; k<j; k++ )
                sumx = sumx + (double)k;

            sumy = 0.0;
            for (k=j; k>0; k-- )
                sumy = sumy + (double)k;

            if ( sumx > 0.0 ) total = total + 1.0 / sqrt( sumx );
            if ( sumy > 0.0 ) total = total + 1.0 / sqrt( sumy );
        }

        // get ending time and use it to determine elapsed time
        elapsedtime = timeGetTime() - starttime;

        // report elapsed time
        printf("Time Elapsed %10d mSecs Total=%lf Check Sum = %ld\n",
               (int)elapsedtime, total.get_value(), sum.get_value() );
    }

    // return integer as required by function header
    return 0;
}
// ************************************************************************
```

## 运行修正后的应用程序

图 3-19 显示了在修复所有错误并重新生成新的 Release 版本后，该应用程序在 4 核机器上的新计时。同样，这些计时是在 4 核计算机系统上生成的，可能与你的计时不同，具体取决于你运行的系统。

![](img/6cf231bd95f5ddb5207149d4a602ff55_104_0.png)

图 3-19：添加了归约器的 Cilk Plus 并行化程序的计时

与图 3-6 所示的速度相比，实现了约 3.74 的加速比。Check Sum 和 Total 值现在是正确的，与程序的串行版本相同。再次运行 Intel Parallel Inspector 显示数据竞争问题已解决。

需要注意的是，使用带有 Cilk Plus 并行化的 Intel C++ 编译器使该过程的速度大约比图 3-5 中所示的默认 Microsoft C++ 编译器获得的计时快了 13 倍。

## 步骤 4：调整 Cilk Plus 程序

Cilk Plus 通过允许各个并行线程动态地在彼此之间分配工作来工作。在大多数情况下，这会导致一个平衡良好的解决方案；也就是说，每个线程总体上都在做等量的工作。要使用 Intel Parallel Amplifier XE 检查这种并发性和效率，请执行以下步骤：

- 1. 与之前一样，从 Parallel Studio 菜单栏启动新分析。

- 2. 从分析类型列表中选择 Concurrency。

- 3. 单击其 Start 按钮运行 Amplifier 进行并发分析。Amplifier 现在将运行你的程序并生成新的结果输出。

- 4. 单击下拉按钮（图 3-20）以获取显示信息的替代方式列表，并选择 /Thread/Function/Call Stack。图 3-21 显示了结果。你的实际结果可能与所示不同，具体取决于你的机器有多少个核心。

图 3-21 的顶部窗格按使用顺序显示线程及其利用率。高亮显示的线程 mainCRTStartup 是管理线程，它执行程序的串行部分并创建四个 Cilk Plus 工作线程（针对 4 核机器）。这些线程在并行执行期间在 4 个核心上并发运行。另外两个线程由操作系统创建，不是 Cilk Plus 工作线程；它们不执行任何工作，可以忽略。

按利用率划分的 CPU 时间列通过条形图显示每个线程的使用情况。条形图采用颜色编码，以指示其时间利用率的效率；目标是尽可能大部分显示为 Ideal。所有线程在大部分时间都显示为理想利用率。还要注意，条形图的长度指示每个线程被使用的时间；它们几乎相同，显示执行平衡良好。与之前一样，请注意显示的时间在你的计算机系统上可能不同。

![](img/6cf231bd95f5ddb5207149d4a602ff55_105_0.png)

图 3-20：按线程并发性选择以查看并发信息

![](img/6cf231bd95f5ddb5207149d4a602ff55_105_1.png)

图 3-21：Amplifier 针对 Cilk Plus 程序的并发分析

图 3-21 的底部窗格显示这些线程在执行期间的使用情况。它显示线程的分析时间线。你可能需要移动到上下窗格之间的边界，并移动显示的部分以获得相同的视图，或者只需使用滚动按钮进行查看。

前五个时间线显示主（串行）线程 mainCRTStartup 和四个 Cilk Plus 工作线程的活动。请注意，主线程进行六次工作突发，这对应于程序外层循环的迭代，执行一些工作，然后进入并行区域。尝试将外层循环的迭代次数更改为 4 并看看会发生什么。

下一个时间线 CPU Usage 显示使用率几乎始终为 100%。最后一个时间线 Thread Concurrency 显示近 100% 的线程并发使用率。确实，当并发使用率百分比下降时，它与主线程串行执行工作同时发生。

- 5. 目前最后，选择 Amplifier 顶部的 Summary 选项卡以获取摘要信息。向下滚动直到看到图 3-22 所示的视图。这显示了在 0、1、2、3 和 4 个线程并发运行时所花费的时间。大部分时间，四个线程都在并发运行，这导致总体平均并发度为 3.74——即通过并行化串行程序实现的加速比。

![](img/6cf231bd95f5ddb5207149d4a602ff55_106_0.png)

图 3-22：显示 Cilk Plus 程序线程并发性的 Amplifier 信息

所有这些 Amplifier 信息都表明 Cilk Plus 程序高效且并发。因此，不需要进一步调整。

## 示例 2：使用 OpenMP

以下各节假设你使用的是 Intel C++ 编译器。但是，请注意，Microsoft Visual C++ 编译器也支持 OpenMP，以防你想使用它。





## 第 1 步：分析串行程序

分析步骤与您之前为 Cilk Plus 示例执行的步骤相同，因此无需再做其他操作。如果您未运行第一次分析，请转到示例 1，并从清单 3-1 开始，完成以下各节中概述的步骤：

- 1. 获取合适的串行程序
- 2. 运行串行示例程序
- 3. 第 1 步。分析串行程序

完成这些操作后，您即可开始下一节。

## 第 2 步：使用 OpenMP 实现并行

OpenMP 在现有 C++ 代码中使用 pragma 指令来设置并行性。您可以使用子句修改这些指令。

要为清单 3-1 中的原始串行程序添加并行性，请执行以下步骤：

- 1. 在项目属性页上启用 OpenMP（图 3-23）。
- 2. 在要并行化的循环前立即添加 OpenMP 指令。请记住，在本章开头进行 Amplifier 分析后，已决定将并行性应用于工作循环：

```
// Work loop, do some work by looping VERYBIG times
#pragma omp parallel for
for (int j=0; j<VERYBIG; j++)
{
```

- 3. 添加其他包含文件：

```
#include <omp.h>
```

- 4. 生成并运行程序的 Release 版本，外层循环计数设为 6，VERYBIG 设为 100000。

遇到 OpenMP 指令时，将进入并行区域并创建线程池。线程池中的线程数通常与核心数匹配。随后的 for 循环执行将被并行化，其执行在线程之间共享。

图 3-24 显示了 4 核处理器的计时结果。与图 3-6 给出的串行计时结果相比，这些计时结果不太理想。而且，再次出现 Total 和 Check Sum 值不正确的情况。与 Cilk Plus 情况一样，问题出在数据竞争上。请记住，您的计时结果可能与这里显示的不同。

![](img/6cf231bd95f5ddb5207149d4a602ff55_108_0.png)

图 3-23：在编译器中启用 OpenMP

![](img/6cf231bd95f5ddb5207149d4a602ff55_108_1.png)

图 3-24：OpenMP 并行化程序的初始阶段计时结果

## 第 3 步：调试并检查错误

使用 Intel Parallel Inspector 检查线程错误时，显示出与 Cilk Plus 示例中揭示的相同的数据竞争问题（请参阅图 3-15）。提醒您限制程序的活动并生成调试版本。应用于消除揭示的数据竞争的解决方案与 Cilk Plus 下应用的解决方案相似，但工作方式有细微差别。与之前一样，数据竞争分为两类：可以通过使用私有变量来解决的，以及需要使用归纳变量的。OpenMP 可以处理这两种类型，但其方式与 Cilk Plus 不同，即通过在其指令上使用子句。

### 将共享变量设为私有

您可以通过为每个线程创建私有变量来修复由变量 sumx、sumy 和 k 引起的数据竞争，方法是在并行 pragma 指令中添加 private 子句，如下所示：

```
#pragma omp parallel for \
private( sumx, sumy, k ) \
```

反斜杠 (\) 用作延续标记，其在第一行后的使用仅表示指令延续到下一行。在 OpenMP 并行化的 for 循环中，其循环计数器默认始终设为私有，这就是为什么它在检查中未显示为额外数据竞争的原因。列表中的变量必须已经作为声明的非局部变量存在——即作为自动、静态或全局变量。

创建工作线程时，它们会自动为 private 列表中的所有变量生成私有版本。在执行期间，每个线程使用其自身的变量私有副本，因此不会发生冲突，并解决了与这些变量相关的数据竞争。

### 添加归纳子句

与 Cilk Plus 解决方案一样，对于循环中必须由线程共享的变量，需要采用不同的方法；它们不能设为私有。OpenMP 通过在 OpenMP 指令中添加归纳子句来处理此问题：

```
#pragma omp parallel for \
private( sumx, sumy, k ) \
reduction(+: sum, total) \
```

到达并行区域时，每个参与线程都会创建并使用列出的归纳变量的私有副本或版本。当并行区域结束时，线程的私有变量版本将根据归纳括号内的运算符进行操作——在此示例中，它们会相加。然后将结果值合并回原始非局部变量以供将来使用。其他运算符（如乘法和减法，但不包括除法）也是允许的。请注意，程序员有责任确保循环体内对变量的操作与归纳子句的运算符匹配。在此示例中，sum 和 total 在工作循环的每次迭代中都会相加，这与归纳运算符 + 匹配。

重新生成并运行 Release 版本后，您应该会看到 4 核机器上的计时结果（图 3-25）。这修正了 Check Sum 和 Total 值，但平均时间仅比图 3-6 增加了 2.28 倍。还需要进一步调优。请记住，您的计时结果可能会有所不同，具体取决于您运行的系统。

![](img/6cf231bd95f5ddb5207149d4a602ff55_109_0.png)

图 3-25：带有私有变量和归纳变量的 OpenMP 并行化程序计时结果

## 第 4 步：调优 OpenMP 程序

要使用 Intel Parallel Amplifier XE 检查 OpenMP 程序中的并发性和效率，请执行以下步骤：

- 1. 与之前一样，从 Parallel Studio 菜单栏启动新分析。
- 2. 从分析类型列表中选择 Concurrency。
- 3. 单击其 Start 按钮运行 Amplifier 进行并发性分析。Amplifier 将运行您的程序并生成新的结果输出。
- 4. 单击下拉按钮以获取显示信息的替代方式列表，并选择 /Thread/Function/Call Stack。结果应如图 3-26 所示。与 Cilk Plus 并发性分析一样（请参阅图 3-21），各个窗格的边框已移动以生成所示的显示效果。您的实际结果可能与所示结果不同，具体取决于您的机器拥有的核心数量。

![](img/6cf231bd95f5ddb5207149d4a602ff55_110_0.png)

图 3-26：显示负载不平衡的并发性信息

结果与 Cilk Plus 所示结果截然不同。顶部窗格显示 mainCRTStartup 线程，与 Cilk Plus 模型一样，但现在只有另外三个 OMP Worker Threads，编号为 1 到 3——因为主（串行）线程也用作并行线程之一。这与 Cilk Plus 不同。操作系统创建的另外两个线程不参与并行操作且不执行任何工作，因此您可以忽略它们。

顶部窗格显示每个线程的 CPU 利用率时间，清楚地表明线程之间存在不平衡，mainCRTStartup 线程完成的工作量不到 OMP Worker Thread 3 的三分之一。

这种不平衡在下部窗格中也有体现，该窗格给出了每个并行线程的时间线。当线程正在执行工作时显示棕色，当线程处于空闲状态时显示绿色。您可以清楚地看到，与 OMP Worker Thread 3 相比，mainCRTStartup 线程几乎没有做什么工作。还要注意，由外层循环运行六次引起的工作存在相同的六倍模式。

CPU 使用率和线程并发性时间线都显示性能不佳。图 3-27 演示了这一点，可以通过单击 Summary 按钮获得。这显示了 0、1、2、3 和 4 个线程并发运行所花费的时间。只有很小一部分时间是四个线程同时运行，超过四分之一的时间只运行一个线程。总体而言，平均有 2.26 个线程并发运行，这与速度提升几乎完全一致。

![](img/6cf231bd95f5ddb5207149d4a602ff55_111_0.png)

图 3-27：调优前 OpenMP 程序的 Amplifier 线程并发性显示

问题出现的原因是，随着工作循环迭代次数的增加，等差级数需要更多项。随着工作循环计数器的增加，计算等差级数所需的工作量也随之增加。但是，与 Cilk Plus 不同，OpenMP 的默认调度操作是以简单直接的方式将工作循环的执行划分给可用线程。每个线程都会被分配固定次数的工作循环迭代任务，这被称为 _块大小_。例如，在 4 核机器上，迭代次数为 100,000 时，OpenMP 只是将循环的迭代划分为四个相等范围：

- 一个线程分配到循环计数器 0 到 24,999 的迭代。
- 下一个线程分配到循环计数器 25,000 到 49,999 的迭代。
- 下一个线程分配到循环计数器 50,000 到 74,999 的迭代。
- 最后一个线程分配到循环计数器 75,000 到 99,999 的迭代。

对于大多数用途，这将是一个平衡的工作负载，每个线程完成相同数量的工作。但本例并非如此。处理较高值迭代的线程会遇到项数更多的等差级数，项数取决于迭代值。这意味着处理较高迭代的线程必须完成更多工作，从而导致线程负载不平衡。

图 3-28 演示了负载不平衡的简化问题。在此示例中，串行程序进入一个计数为 12 的循环，其中每次循环迭代执行的工作执行时间更长。这由顶部栏上标记为 1 到 12 的块指示，标记为



单线程（78 时间单位）。此条形图表示串行程序的运行情况，其中每个块的宽度是执行 12 个循环中每个循环所需的时间。在此示例中，第一个循环耗时 1 个时间单位，第二个循环耗时 2 个时间单位，依此类推，最后一个循环耗时 12 个时间单位——运行串行程序的总时间为 78 个时间单位。

### 单线程（78 时间单位）

| 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 线程 1 | 1 | 2 | 3 | 空闲 | 空闲 |
| 线程 2 | 4 | 7 | 5 | 6 | 空闲 |
| 线程 3 | 4 | 10 | 8 | 11 | 9 | 空闲 |
| 线程 4 | 10 | 12 |

使用默认调度的多线程，迭代一次性平均分配。线程 1 拥有迭代 1 到 3，线程 2 拥有迭代 4 到 6，线程 3 拥有迭代 7 到 9，线程 4 拥有迭代 10 到 12。负载不平衡（33 时间单位）

| 线程 1 | 1 | 2 | 9 | 10 | 空闲 |
|---|---|---|---|---|---|
| 线程 2 | 3 | 4 | 11 | 10 | 12 |
| 线程 3 | 5 | 6 | 11 | 空闲 |
| 线程 4 | 7 | 8 | 空闲 |

每次向每个空闲线程动态调度 2 个迭代的多线程（30 时间单位）

| 线程 1 | 1 | 5 | 9 | 空闲 |
|---|---|---|---|---|
| 线程 2 | 2 | 6 | 10 | 空闲 |
| 线程 3 | 3 | 7 | 11 | 空闲 |
| 线程 4 | 4 | 8 | 11 | 12 |

每次向每个空闲线程动态调度 1 个迭代的多线程（20 时间单位）

### 图 3-28：演示负载不平衡的示例

理想情况下，在 4 核机器上运行相同循环的并行时间应为 78/4 = 19.5 时间单位；然而，情况并非如此简单。

OpenMP 的默认调度行为是将循环平均分配给所有可用线程——在此示例中，如下所示：

- 线程 1 分配到迭代 1 到 3。
- 线程 2 分配到迭代 4 到 6。
- 线程 3 分配到迭代 7 到 9。
- 线程 4 分配到迭代 10 到 12。

在默认条件下运行并行程序时，结果由图 3-28 的第二个块显示。线程 4 拥有所有高迭代，这些迭代耗时更长。线程 4 的运行时间为 10+11+12=33 时间单位，如图所示。并行运行的线程 3 仅需 7+8+9=24 时间单位即可执行其分配的工作。线程 2 耗时 15 时间单位，线程 1 仅耗时 6 时间单位。由于所有线程必须在并行循环结束时同步后才能继续，这意味着线程 1 到 3 必须等待线程 4 完成。大量本可利用的时间被浪费了。

可以通过使用调度子句来更改 OpenMP 的调度偏好。该子句允许您设置每个线程将分配到多少个偏好——称为块大小。每个线程将执行其分配的循环迭代，然后再返回调度器获取更多工作。

图 3-28 的第三个块显示了使用新调度偏好 2 时会发生什么。在循环开始时，每个可用线程接收两个迭代，如下所示：

- 线程 1 分配到迭代 1 和 2。
- 线程 2 分配到迭代 3 和 4。
- 线程 3 分配到迭代 5 和 6。
- 线程 4 分配到迭代 7 和 8。

在此示例中，线程 1 迅速执行其分配的 2 个迭代，仅耗时 3 个时间单位。然后它返回调度器获取更多工作，并被分配迭代 9 和 10 执行。线程 2 也完成其分配的工作，耗时 7 个时间单位，然后返回调度器，获取迭代 11 和 12 执行。

当线程 3 和 4 完成时，它们也返回调度器，但由于没有更多迭代可执行，它们不再分配到工作。这些线程必须空闲，直到其他线程完成工作。第一个线程也必须空闲一段时间，因为其分配的迭代执行在第二个线程之前完成。这一切都由图 3-28 的第三个块清楚地显示，其中第二个线程决定了总执行时间——在此示例中，为 30 个时间单位。

图 3-28 的第四个块演示了如果将调度器的块大小减小到仅 1 时会发生什么。总执行时间由第四个线程决定，减少到仅 20 个时间单位，且空闲时间极少。

调度块需要时间，因此存在开销；块大小过小最终可能对操作产生不利影响。只有尝试各种值，才能为您的特定程序找到正确的块大小。

## 改进负载平衡

要获得平衡负载，您需要覆盖默认调度行为。在此示例中，循环迭代 100,000 次，因此作为第一次尝试，请使用块大小，例如 2000。您可以通过在指令上使用 `schedule` 子句来覆盖 `for` 循环的默认调度算法：

```
#pragma omp parallel for \
private( sumx, sumy, k ) \
reduction( +: sum, total ) \
schedule( dynamic, 2000 )
```

这会导致 OpenMP 指令使用括号中给出的固定块大小——在此示例中，为 2000。每个线程完成其块工作（2,000 次迭代）后，会返回获取更多工作。这使工作分配更均匀。调整块大小可进一步微调解决方案。Cilk Plus 不会出现负载不平衡问题，因为其划分工作的方法不同。

使用这些更改重新生成解决方案后，再次运行 Parallel Amplifier 以检查并发性。再次选择线程/函数/调用堆栈。图 3-29 显示了结果。

![](img/6cf231bd95f5ddb5207149d4a602ff55_114_0.png)

### 图 3-29：显示平衡（但仍非理想）负载的并发性

该图显示负载相当平衡，但负载条主要显示 Ok（橙色），而非 Ideal（绿色）。图 3-30 显示了线程并发直方图，并发运行的平均线程数仍仅为 2.76。

![](img/6cf231bd95f5ddb5207149d4a602ff55_114_1.png)

### 图 3-30：首次调整尝试后的并发信息

您可以尝试将块大小更改为 1000 以进一步调整。图 3-31 显示了并发结果；显然，所有四个线程都处于 Ideal 状态（绿色）。这在线程并发直方图（图 3-32）中得到验证，该图显示平均并发度为 3.75——与图 3-33 相比所示的加速比一致，图 3-33 给出了与图 3-6 中的串行时间相比的结果。

![](img/6cf231bd95f5ddb5207149d4a602ff55_115_0.png)

### 图 3-31：显示平衡和理想负载的并发性

![](img/6cf231bd95f5ddb5207149d4a602ff55_115_1.png)

### 图 3-32：最终调整后的并发线程信息

![](img/6cf231bd95f5ddb5207149d4a602ff55_115_2.png)

### 图 3-33：OpenMP 并行化的最终计时

清单 3-4 给出了最终的 OpenMP 程序。其性能与使用 Cilk Plus 并行化方法所取得的性能相比非常出色。

## 清单 3-4：OpenMP 程序的最终版本

```
// Example Chapter 3 OpenMP Program
#include <stdio.h>
#include <windows.h>
#include <mysystem.h>
#include <mm_malloc.h>
#include <math.h>
#include <omp.h>

const long int VERYBIG = 100000;
/*************************************************
int main( void )
{
    int i;
    long int j, k, sum;
    double sumx, sumy, total, z;
    DWORD starttime, elapsedtime;
    // Output a start message
    printf( "OpenMP Parallel Timings for %d iterations \\n\\n", VERYBIG );
    // repeat experiment several times
    for( i=0; i<6; i++ )
    {
        // get starting time
        starttime = timeGetTime();
        // reset check sum and total
        sum = 0;
        total = 0.0;
        // Work loop, do some work by looping VERYBIG times
        #pragma omp parallel for \\
        private( sumx, sumy, k ) \\
        reduction( +: sum, total ) \\
        schedule( dynamic, 1000 )
        for( int j=0; j<VERYBIG; j++ )
        {
            // increment check sum
            sum += 1;
            // Calculate first arithmetic series
            sumx = 0.0;
            for( k=0; k<j; k++ )
                sumx = sumx + (double)k;
            // Calculate second arithmetic series
            sumy = 0.0;
            for( k=j; k>0; k-- )
                sumy = sumy * (double)k;
```



```
if( sumx > 0.0 ) total = total + 1.0 / sqrt( sumx );
if( sumy > 0.0 ) total = total + 1.0 / sqrt( sumy );
}

// get ending time and use it to determine elapsed time
elapsedtime = timeGetTime() - starttime;

// report elapsed time
printf("Time Elapsed %ld mSecs Total=%lf Check Sum = %ld\n",
(int)elapsedtime, total, sum );
}

// return integer as required by function header
return 0;
}
//********************************************************************

## 摘要

四步法（分析、实现、调试和调优）用于利用 Intel Parallel Studio XE 的工具将串行程序转换为并行程序。该技术可用于小型或大型程序。

本章介绍了如何同时使用 Intel Cilk Plus 和 OpenMP 将串行程序并行化。使用 Intel Parallel Studio XE 可以使从串行到并行的转换既高效又有效。这些工具还能检测线程和内存错误，并让你检查程序的并发性。

还有其他并行编程技术可用，并在本书后续章节中介绍。使用哪种并行化方法最好，仍由程序员决定。该决策可能受到许多因素的影响，包括正在解决的问题类型、可用的软件工具，或者程序员觉得舒适的工具。

第二部分“使用 Parallel Studio XE”对这四个步骤进行了更详细的探讨。更深入了解并行化过程中可能出现的陷阱，将让你更有信心处理大型和复杂的程序，从而充分获益于并行计算。第二部分按顺序介绍每个步骤，揭示使你能够进行高效且，更重要的是，安全并行的详细细微差别。

# 第二部分

### 使用 Parallel Studio XE

- 第 4 章：生成优化代码
- 第 5 章：编写安全代码
- 第 6 章：在哪里进行并行化
- 第 7 章：实现并行
- 第 8 章：检查错误
- 第 9 章：调优并行应用程序
- 第 10 章：基于 Parallel Advisor 的设计
- 第 11 章：调试并行应用程序
- 第 12 章：使用 VTune Amplifier XE 进行基于事件的分析

## 生成优化代码

### 本章内容？

- 七步优化流程
- 使用不同的编译器选项优化代码
- 使用自动向量化将 C/应用程序调优到不同的 CPU

本章讨论如何使用 Intel C/C++ 编译器生成优化代码。你首先使用 /O2 编译器选项（针对速度优化）构建应用程序，然后添加其他编译器标志，从而实现超过 300% 的加速比。

你使用的不同编译器选项包括粗粒度的常规选项，接着是自动向量化、过程间优化（IPO）和基于配置文件的优化（PGO）。本章最后简要介绍如何使用引导式自动并行化（GAP）功能来获取关于调优自动向量化的额外建议。

本章中的步骤将帮助你从 Intel 编译器中获得最大性能。

> > 本章大部分文本使用编译器选项的 Windows 版本。你可以使用选项映射工具查找等效的 Linux 选项。以下示例用于查找 /Oy 的 Linux 等效选项：-
> >
> > map_opts -t1 -lc -opts /oy-
> > Intel(R) Compiler option mapping tool
> > 将 Windows 选项映射到 Linux 的 C++
> > '-Oy-' Windows 选项映射到
> > --> Linux 上的 '-fomit-frame-pointer' 选项
> > --> Linux 上的 '-fno-omit-frame-pointer' 选项
> > --> Linux 上的 '-fp' 选项
> > -t 选项用于设置目标操作系统，可以是 1（或 linux）和 w（或 windows）。
> > -l 选项用于设置语言，可以是 c 或 f（或 fortran）。-opts 选项后的所有文本都视为应转换的选项。选项映射工具不会编译任何代码；它只打印映射后的选项。
> > 要使用选项映射工具，请确保 Intel 编译器在你的路径中。

### 简介

购买新产品时——无论是必备的厨房小工具、新电脑，还是你最喜欢的软件的最新版本——你很可能不会查看用户手册。我们大多数人只是打开新设备看看它能做什么，只有在设备无法正常工作时才参考手册。

产品制造商投入巨大精力，确保这种首次开箱体验良好。软件开发人员，尤其是编译器供应商，也不例外；他们也希望客户有良好的首次体验。

当你首次尝试 Intel 编译器时，它应该能无缝集成到你当前的开发环境中，并生成性能出色的代码。然而，许多开发人员只是直接使用编译器的默认设置，而不考虑其他编译器选项。下面的故事说明了这一点。

一家专门为石油勘探行业提供分析软件的公司是 Intel 编译器的热情用户。就在即将发布新版本软件之前，开发人员决定尝试一个新版本的 Intel 编译器。令他们惊讶的是，新编译器使其应用程序提速了 40%。通常，他们不会在软件发布日期临近时考虑更换编译器，但由于性能提升如此显著，他们认为升级是值得的。那么，提速的原因是什么？答案是编译器中的自动向量化器。

在早期版本的 Intel 编译器中，用户必须显式开启自动向量化；它默认未启用。因此，许多开发人员未能享受到这一出色功能的好处。较新版本的编译器改变了这种行为，使自动向量化默认开启。当该公司使用较新编译器构建其代码时，代码默认被自动向量化，从而实现了 40% 的提速。

开发人员意识到新编译器带来的性能改进在旧编译器中也可用后，他们将额外选项添加到当前构建环境中，获得了提速。他们还在当前软件发布完成后安排了编译器升级。

这个故事的寓意是：不要依赖编译器的默认选项，因为你可能会无意中错过性能优势。

### 示例应用程序

本章的示例应用程序复用了第 2 章中的一些代码，但还包含一个额外的矩阵乘法。完整的源代码分为几个较小的文件，位于本章末尾的清单 4-5 中。表 4-1 列出了涉及的文件。

### 表 4-1：示例应用程序文件

| 文件 | 描述 |
|---|---|
| chapter4.c | 动态创建三个矩阵，然后用数值系列初始化其中两个并将它们相乘。此过程重复六次，每次都将计时结果打印到屏幕上。 |
| work.c | 包含用于初始化其中一个矩阵的 work() 函数。它从 main() 调用，包含一个大循环，调用 series1() 和 series2()。 |
| series.c | 包含 series1() 和 series2() 函数，用于计算两个数值系列。 |
| addy.c | 包含 AddY()，它从 Series2() 调用，用于添加两个值。 |
| wtime.c | 包含用于测量程序各部分运行时间的代码。 |
| chapter4.h | 包含函数原型和定义。 |
| Makefile | 用于构建应用程序的 makefile。 |

示例应用程序相当人为，并不解决任何特定问题。其唯一目的是提供一些代码，让你在执行每个优化步骤时可以对其进行优化并看到性能改进。图 4-1 显示了程序的输出。如你所见，输出与第 3 章中使用的应用程序非常相似——主要区别在于显示的 Total 和 Check sum 是该章中的不同值。

![](img/6cf231bd95f5ddb5207149d4a602ff55_122_0.png)

### 图 4-1：示例应用程序的输出

除了使用清单 4-5 中的代码示例外，你还可以尝试将七步优化应用到你自己的代码或案例研究（第 13 章至第 18 章）中的代码上。你可能会发现，某些优化步骤能带来显著的性能改进，而其他步骤反而可能会减慢你的应用程序。




本章所示结果来自三台不同的机器：

- Core 2 笔记本电脑 — Lenovo T66, Intel Core 2 Duo CPU, T7300 @ 2.00 GHz, 2GB RAM。
- Sandy Bridge 笔记本电脑 — Lenovo W520, Intel Core i7-2820QM @ 2.30 GHz, 8GB RAM。此机器用于提供两组结果，一组启用 Intel Turbo Boost Technology 2.0，另一组未启用。
- Xeon 工作站 — OEM, Intel Xeon CPU, X5680 @ 3.33 GHz（2 个处理器，12GB RAM）。

> "Intel Turbo Boost Technology 2.0 自动允许处理器核心在低于功耗、电流和温度规范限制时，以高于基础工作频率的速度运行。"
> — www.intel.com/content/www/us/en/architecture-and-technology/turbo-boost/turbo-boost-technology.html

## 七步优化代码

图 4-2 显示了本章遵循的步骤，这些步骤基于优化快速参考指南（可在 http://software.intel.com/sites/products/ collateral/hpc/compilers/compiler_grg12.pdf 找到）。

| 步骤 | 操作 | Windows | Linux |
| :--- | :--- | :--- | :--- |
| 步骤 1 | 禁用优化进行构建 | /Od | -O0 |
| 步骤 2 | 使用常规优化 | /O1,/O2,/O3 | -O1, -O2, -O3 |
| 步骤 3 | 使用处理器特定选项 | /QxSSE4.2, /QxHOST | -xsse4.2, -xhost |
| 步骤 4 | 添加过程间优化 | /Qipo | -ipo |
| 步骤 5 | 使用反馈引导优化 | /Qprof-gen /Qprof-use | -prof-gen, -prof-use |
| 步骤 6 | 调整自动向量化 | /Qguide | -guide |
| 步骤 7 | 实现并行或使用自动并行 | 使用 Intel 并行模型系列 /Qparallel | -parallel |

图 4-2：七个优化步骤

在第一步中，您不进行任何优化就构建应用程序。这样做是为了确保您的程序按预期工作。有时优化步骤可能会导致应用程序出错，因此从未优化的应用程序开始是明智的。一旦您确信程序中不存在错误，就可以进入下一步。

图 4-2 显示了本章中使用的选项的 Windows 和 Linux 版本。在本章的其余大部分内容中，使用选项的 Windows 版本，但可以用 Linux 选项替代。

> 本章不涵盖步骤 7（实现并行）；该内容由第 6–9 章介绍。

## 使用编译器的报告功能

对于每个优化步骤，Intel 编译器都可以生成一份报告，这有助于了解编译器执行了哪些优化：

- 优化报告 — 使用 /Qopt-report 选项，如“步骤 2：使用常规优化”部分中所述。
- 自动向量化报告 — 使用 /Qvec-report 选项，如“步骤 3：使用处理器特定优化”部分中所述。
- 自动并行化报告 — 使用 /Qpar-report 选项，如第 6 章“在哪里进行并行化”中所述。
- 引导式自动并行化报告 — 使用 /Qguide 选项，如“步骤 6：调整自动向量化”部分中所述。

## 步骤 1：禁用优化进行构建

在进行任何优化之前，您应确保代码的未优化版本能正常工作。在极少数情况下，优化可能会更改应用程序的预期行为，因此最好始终从已知能正确构建和运行的程序开始。

/Od (-O0) 选项会主动阻止任何优化发生。它通常在应用程序开发和错误检查期间使用。使用调试器单步调试代码时，使用 /Od 构建的程序要容易得多。即使您最终需要查看编译器生成的汇编代码，理解 /Od 的输出也比理解其他选项的输出要容易得多。

表 4-2 显示了使用 /Od 选项以及默认构建（/O2）禁用优化构建应用程序的结果。该程序有一个循环执行六次，打印每次迭代所用的时间。表格记录了最低值。

## 表 4-2：运行 /Od 和 /O2 构建的结果

| 构建机器 | /Od | /O2 |
|---|---|---|
| Core 2 笔记本电脑 | 3.041 | 0.474 |
| Sandy Bridge | 2.164 | 0.293 |
| Sandy Bridge（启用 Turbo Boost） | 1.588 | 0.211 |
| Xeon 工作站 | 1.325 | 0.238 |

如果您在支持 Turbo Boost Technology 的机器上进行基准测试，最好在继续之前在计算机 BIOS 中禁用它。当 Turbo Boost Technology 开启时，CPU 的时钟速度会根据 CPU 的繁忙程度动态变化，这可能会扭曲结果。当然，您应该在结束时重新开启它。

另一种可能导致基准测试结果不一致的技术是 Intel Hyper-Threading Technology。启用超线程后，处理器看起来好像拥有比实际多两倍的核心。这是通过共享执行单元并使用额外电子元件来保存各种 CPU 寄存器状态来实现的。使用超线程的一个副作用是，由于不同的超线程争夺执行单元的资源，您的基准测试结果可能会被扭曲。

许多优化实践者选择同时关闭 Turbo Boost Technology 和 Hyper-Threading Technology，以便在调试的不同阶段获得更一致的结果。您应该能够在 PC 的 BIOS 中禁用这两种技术。有关说明，请参阅 PC 的手册。

Intel 编译器假设您正在为支持 SSE2 指令的计算机构建代码。如果您正在为非常旧的 PC（例如 Pentium 3）构建，则需要添加选项 /arch:IA32（Windows）或 -mia32（Linux），以便代码成功运行。架构特定选项将在“步骤 3：使用处理器特定优化”部分中更详细地讨论。

您可以在活动 4-1 中亲自尝试此第一步。

## 活动 4-1：构建示例应用程序的未优化版本

在此活动中，您将构建示例应用程序的未优化版本。

### 设置构建环境

1. 将清单 4-5 的内容复制到单独的源文件中。
2. 从清单 4-6 复制 makefile。如果您使用 Linux，则需要注释掉 makefile 开头的 Windows 特定变量，并取消注释 Linux 变量。

3. 打开命令提示符或 shell：
> 在 Windows 上，打开 Intel 编译器命令提示符。命令提示符的路径将类似于以下内容。（确切的名称和菜单项会因您安装的 Parallel Studio 和 Visual Studio 版本而异。）
开始 → 所有程序 → Intel Parallel Studio XE 2011 → 命令提示符 → Intel64 Visual Studio 模式
> 在 Linux 上，确保编译器变量已加载：
$ source /opt/intel/bin/compilervars.sh intel64
如果您运行的是 32 位操作系统，传递给 compilervars.sh 文件的参数应为 ia32。

### 构建和运行程序

4. 使用 Intel 编译器构建应用程序 intel.noopt.exe：
> Linux
make clean
make TARGET=intel.noopt CFLAGS= -O0（注意：这是大写字母 'O' 后跟零）
> Windows
nmake clean
nmake TARGET=intel.noopt CFLAGS=/Od

5. 运行程序 intel.noopt.exe 并记录结果。使用最短时间作为基准值。
请注意，如果您的 CPU 支持 Turbo Boost Technology 模式，您可能希望在 BIOS 中禁用它。有关说明，请参阅 PC 的手册。

## 步骤 2：使用常规优化

表 4-3 描述了四个粗粒度优化开关：/O1、/O2、/O3 和 /Ox。这些开关是优化代码的良好起点。每个选项应用的优化程度逐步更加激进。选项 /O1 生成的代码比其他选项更小。当您不带任何开关调用编译器时，编译器默认使用 /O2。

> 值得尝试所有常规选项。有时 /O2 生成的代码比 /O3 更快，偶尔甚至 /O1 生成的代码最快。




### 表 4-3: 常规优化开关

| 选项 | 描述 |
| :--- | :--- |
| /O1 (~O1) | 针对速度和大小进行优化。此选项与 /O2 非常相似，只是省略了倾向于增加目标代码大小的优化，例如函数内联。当由于代码大小过大导致内存分页成为问题时，此选项通常很有用，例如服务器和数据库应用程序。请注意，/O1 不会启用自动向量化，即使是通过其细粒度开关 /Qvec 单独调用也是如此。但是，在 /O1 中，与数组表示法相关的向量化已启用。 |
| /O2 (~O2) | 针对最大速度进行优化。在大多数情况下，此选项会生成更快的代码。优化包括标量优化；同一源文件中函数/子程序之间的内联和一些其他过程间优化；向量化；以及有助于向量化的少数其他循环优化的有限版本，例如循环版本化和展开。 |
| /O3 (~O3) | 针对进一步提高速度进行优化。这包括所有 /O2 优化，以及其他高级别优化，包括更激进的策略，例如标量替换、数据预取和循环优化等。 |
| /Ox (仅限 Windows) | 全优化。此选项生成快速代码，但不采用 /O2 所采用的一些细粒度选项策略。 |

## 在示例应用程序中使用常规选项

图 4-3 显示了在四个目标平台上运行示例应用程序的结果。

- 选项 /O1（旨在生成更小代码的选项）的运行速度比其他选项慢。
- /O2 选项与更激进的 /O3 或 /Ox 选项之间的性能没有差异。

不能保证更激进的优化选项会使您的应用程序运行得更快。就示例应用程序而言，/O2 似乎是最佳选择。

![](img/6cf231bd95f5ddb5207149d4a602ff55_127_0.png)

图 4-3: 运行示例应用程序的结果

## 使用 /Qopt-report 生成优化报告

编译器可以生成有关已执行哪些优化的报告。默认情况下，这些报告处于禁用状态。启用报告有时可以帮助您识别一段代码是否已被优化。请注意，您使用的粗粒度和细粒度选项决定了应用哪些优化，包括自动向量化。如果通过 /Qparallel 也启用了自动并行化，则还会包含关于循环自动并行化的消息。您可以在第 6 章“在哪里进行并行化”中阅读有关自动并行性和 /Qparallel 选项的更多信息。

### 减小报告大小

单独使用 /Qopt-report 可能会生成相当大的报告。要减小报告大小，您可以：

- 使用 /Qopt-report:n 控制详细程度，其中 n 是 0 到 3 之间的数字。
  - 0 — 不生成报告。
  - 1 — 告诉编译器生成最低详细程度的报告。
  - 2 — 告诉编译器生成中等详细程度的报告。当命令行中未包含此选项时，这是默认的报告级别。
  - 3 — 告诉编译器生成最高详细程度的报告。

- 使用 /Qopt-report-phase 选项选择要生成报告的阶段。

- 使用 /Qopt-report-routine:<string> 选项将报告限制在特定函数中。

表 4-4 显示了与 /Qopt-report-phase 选项一起使用的不同阶段。

### 表 4-4: 报告生成中使用的阶段名称

| 阶段 | 描述 |
|---|---|
| ipo_inl | 来自过程间优化器的内联报告 |
| hlo | 有关高级别优化 (HLO) 的报告，包括循环和内存优化 |
| hpo | 有关高性能优化 (HPO) 的报告，包括自动向量化和自动并行化优化 |
| pgo | 有关基于配置文件的优化的报告 |

### 创建聚焦报告

表 4-4 中的每个阶段都是更小报告的集合——数量太多，无法在此详细说明。如果您只对某个特定阶段感兴趣，可以使用选项 /Qopt-report-phase 生成其中一个较小的报告。按如下运行选项 /Qopt-report-help 将列出所有可用阶段：

```
icl /Qopt-report-help
Intel(R) C++ Intel(R) 64 Compiler XE for applications running on Intel(R) 64,
Version 12.0.3.175 Build 20110309 Copyright (c) 1985-2011 Intel Corporation. All rights reserved.

Intel(R) Compiler Optimization Report Phases usage: -Qopt_report_phase <phase>

ipo, ipo_inl, ipo_cp, ipo_align, ipo_merdref, ipo_lipt, ipo_subset, ipo_ratt, ipo_vaddr, ipo_pdce, ipo_dp, ipo_oprel, ipo_merge, ipo_dstat, ipo_fps, ipo_ppi, ipo_unref, ipo_wp, ipo_di, ipo_peplit, illo_ipo_argprefetching, illo_lowering, illo_strength_reduction, illo_reassociation, illo_copy_propagation, illo_convert_insertion, illo_convert_removal, illo_tail_recursion, hlo_ho_fusion, hlo_distribution, hlo_scalar_replacement, hlo_unroll, hlo_prefetch, hlo_loadalign, hlo_linear_trans, hlo_opt_pred, hlo_data_trans, hlo_string_shift_replace, hlo_ftae, hlo_reroll, hlo_array_contraction, hlo_scalar_expansion, hlo_gen_matmul, hlo_loop_collapsing, hpo, hpo_analysis, hpo_openmp, hpo_threadization, hpo_vectorization, pgo, tcollect, offload, all
```

使用常规优化后，下一步是尝试处理器特定的优化。但是，在此之前，请先通过完成活动 4-2 来尝试常规优化。

## 活动 4-2: 使用常规优化选项构建示例应用程序

在此活动中，您将使用常规优化选项构建清单 4-5 中的代码。

1. 使用 Intel 编译器构建活动 4-1 中的应用程序：

   Linux
   make clean
   make CFLAGS="-O1" TARGET="intel_01"

   Windows
   nmake clean
   nmake CFLAGS="/O1" TARGET="intel_01"

2. 运行程序 intel_01.exe 并记录结果。

3. 使用选项 /O2、/O3 和 /Ox（仅限 Windows）重复步骤 1 和 2。

要查看已执行哪些优化，请使用 /Qopt-report（Windows）或 -opt-report（Linux）选项打开优化报告。

## 步骤 3: 使用处理器特定优化

自动向量化是 Intel 编译器为获得真正快速代码所做出的最重要贡献之一。需要立即说明四点：

- 当您开箱即用（即默认行为）使用编译器时，自动向量化已启用，支持 SSE2 指令。这在所有但非常旧的 Intel 和非 Intel 设备上都是安全的。

- > 您可以通过显式使用一些其他选项来增强自动向量化的优化，超出默认行为。在以下示例中，示例应用程序被重新构建以支持 AVX 指令，当在 Sandy Bridge 笔记本电脑上运行该应用程序时，性能提升了 10%。

- > 如果您在不支持构建时所选自动向量化级别的 CPU 上运行应用程序，程序将无法启动。将显示以下错误消息：`This program was not built to run on the processor in your system.`

- > 您可以让编译器在代码中添加多个路径，以便您的代码可以在低端和高端 CPU 上运行，从而避免出现错误消息或程序中止的风险。本章后面将在“在多种 CPU 类型上运行的应用程序构建”中介绍此主题。

### 什么是自动向量化？

自动向量化利用处理器中的 SIMD（单指令多数据）指令来加快执行时间。最初的 SIMD 指令 MMX（多媒体扩展）是为处理器中驻留的特殊 64 位寄存器编写的。这已被 SSE（流式 SIMD 扩展）取代，SSE 最初于 1999 年引入，并操作 128 位浮点寄存器。图 4-4 显示了从那时起至今 SIMD 的创新。

| 1999 | 2000 | 2004 | 2006 | 2007 | 2008 | 2009 | 2010/11 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| SSE | SSE2 | SSE3 | SSSE3 | SSE4.1 | SSE4.2 | AES-NI | AVX |
| 70 条指令 单精度浮点向量 流式操作 | 144 条指令 双精度向量 8/16/32 64/128 位向量整数 | 13 条指令 复杂数据 | 32 条指令 解码 | 47 条指令 视频 图形 游戏块 高级向量指令 | 8 条指令 字符串/XML 文本处理 压缩比较 CRC | 7 条指令 加密 解密 密钥生成 | 160 条新指令 ~300 条旧版 SSE 指令 整数指令 256 位向量 3 和 4 操作数指令 |

**图 4-4:** SIMD 时间轴

SIMD 指令使用额外宽的 SIMD 寄存器在一条指令中对多个数据元素进行操作。Intel 编译器使用这些 SIMD 指令将自动向量化应用于循环代码。请考虑以下代码片段：

```
#define MAX 1024
float x[MAX];
float y[MAX];
float z[MAX];
for(i = 0; i <= MAX; i++)
z[i] = x[i] + y[i];
```





Without auto-vectorization, the compiler produces a separate set of instructions that does the following for each iteration of the loop:

- Reads x[i] and y[i] for the current loop iteration
- Adds them together
- Writes the results in z[i] for the current loop iteration

Array z would be updated 1,024 times. The compiler might even use SSE scalar instructions — that is, instructions that operate on one data item at a time.

If auto-vectorization is enabled, the compiler will use SSE packed instructions rather than scalar instructions. Figure 4-5 shows a scalar and a packed instruction. The first instruction, addss, is a scalar instruction that adds x1 to y1. One calculation is performed on one data item.

![](img/6cf231bd95f5ddb5207149d4a602ff55_131_0.png)

FIGURE 4-5: An example of scalar and packed SSE instructions

The second instruction, addps, is a packed (or vector) instruction that adds x1, x2, x3, and x4 to y1, y2, y3, and y4. One calculation is performed simultaneously on four data items.

By applying the auto-vectorizer to the preceding code snippet, the compiler can reduce the loop count by a factor of four, so only 256 iterations of the loop need be performed, rather than the original 1,024.

## Auto-Vectorization Guidelines

To be amenable to auto-vectorization, any loops must follow the following guidelines:

- The loop trip count must be known runtime at loop entry and remain the same for the duration of the loop.
- The loop counter may be a variable as long as that variable is set before the loop starts and remains unchanged during the loop run.
- The loop cannot be terminated within itself or by some data dependency within the loop, because this would imply an inconstant loop count. By the same considerations, the loop must be a single entry-and-exit loop.
- There must be no backward dependencies between iterations of the loop. If the compiler cannot determine that there are no dependencies, it will assume there are and subsequently not vectorize the loop.
- Loops involving overlapping arrays cannot be vectorized because loop dependencies may occur. Usually the compiler can easily determine if declared arrays overlap, because their addresses are constants. The compiler will assume overlapping arrays have loop dependencies unless told otherwise by the programmer. In simple cases, the compiler can test for overlapping arrays at run time.
- There must be no function calls in a loop. However, inlined functions and elemental functions (as used in array notation) will not cause a problem.

## Turning On Auto-Vectorization

Auto-vectorization is included implicitly within some of the general optimization options, and implicitly switched off by others. It can be further controlled by the auto-vectorization option /Qvec. Normally, the only reason you would use the /Qvec option would be to disable auto-vectorization (that is, /Qvec-) for the purposes of testing.

Here's the default behavior of the general options:

- The general options /o2, /o3, and /ox turn on auto-vectorization. You can override these options by placing the negative option /Qvec- directly on the compiler's command line.
- The general options /od and /o1 turn off auto-vectorization, even if it is specifically set on the compiler's command line by using the /Qvec option.

## Enhancing Auto-Vectorization

When auto-vectorization is enabled, the compiler uses the SSE2 instructions, which were introduced in 2000. If your target CPU is more recent, you can get better performance by using the /Qx<architecture> option, where <architecture> can be one of SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, or AVX.

Table 4-5 shows the speed of the example application on the Sandy Bridge laptop with Turbo Boost Technology disabled. Turning on AVX gives a performance boost of a further 9 percent, compared to using the default auto-vectorization.

TABLE 4-5: Auto-Vectorization Speedup

| SETTING | TIME | SPEEDUP |
|---|---|---|
| SSE2 | 0.293 | 1 |
| AVX | 0.270 | 1.09 |

Using the /Qx option to enhance auto-vectorization causes two potential problems. The moment you build an application using the /Qx option, it will not run on a non-Intel CPU. For example, any application built with /Qx will not run on an AMD device. To solve this, you should use the /arch options rather than the /Qx options, described in the following section.

If you run the optimized application on a generation of Intel CPU that does not support the option you used, the application will fail to run. For example, an application built with /QxAVX will not run on a first-generation Intel Core 2 CPU.

Figure 4-6 shows an example of a message you will get if you run an application on hardware that does not support the level of auto-vectorization you have chosen.

![](img/6cf231bd95f5ddb5207149d4a602ff55_133_0.png)

FIGURE 4-6: Running a mismatched application

## Building for Non-Intel CPUs

If you intend to run code on Intel and non-Intel devices, you should use the /arch:architecture option, where architecture can be ia32, SSE2, SSE3, SSSE3, or SSE4.1.

For example, using the option /arch:SSE4.1 produces an application that will run on any CPU that supports SSE4.1, whether it is an Intel CPU or not.

> If you intend your code to run on a non-Intel processor, do not use the /Qx option; instead, use the /arch: option.

## Determining That Auto-Vectorization Has Happened

You can get a detailed report from the vectorizer by using the /Qvec-report option. The /Qvec-reportn option reports on auto-vectorization, where n can be set from 0 to 5 to specify the level of detail required in the report, as follows:

- n = 0 — No diagnostic information (default if n omitted).
- n = 1 — Reports only loops successfully vectorized.
- n = 2 — Reports which loops were vectorized and which were not (and why not).
- n = 3 — Same as 2 but adds the dependency information that caused the failure to vectorize.
- n = 4 — Reports only loops not vectorized.
- n = 5 — Reports only loops not vectorized and adds dependency information.

When you build the example application with the /Qvec-report1 option, the compiler reports the following:

```
chapter4.c(64) : (col. 5) remark: PERMUTED LOOP WAS VECTORIZED.
series.c(7) : (col. 5) remark: LOOP WAS VECTORIZED.
```

Building with the /Qvec-report4 option gives a list of loops that are not vectorized. Here's a cut-down version of the output:

```
chapter4.c(54): (col. 5) remark: loop was not vectorized: not inner loop.
... lots more like this
chapter4.c(45): (col. 3) remark: loop was not vectorized: nonstandard loop is not a vectorization candidate.
chapter4.c(11): (col. 7) remark: loop was not vectorized: existence of vector dependence.
```

For a further discussion on these types of failures to vectorize, see the next section, “When Auto-Vectorization Fails.” There’s a further development of the auto-vectorized code after IPO has been applied — see the section “The Impact of Interprocedural Optimization on Auto-Vectorization.”

## When Auto-Vectorization Fails

The auto-vectorizer has a number of rules that must be fulfilled before vectorization can happen. When the compiler is unable to vectorize a piece of code, the vectorization report will tell you which rules were broken (provided you have turned on the right level of reporting detail — refer to the section “Determining That Auto-Vectorization Has Happened” earlier in this chapter).

## Error Messages

Following are some of the main report messages associated with non-vectorization of a loop:

- Low trip count — The loop does not have sufficient iterations for vectorization to be worthwhile.
- Not an inner loop — Only the inner loop of a nested loop may be vectorized, unless some previous optimization has produced a reduced nest level. On some occasions the compiler can vectorize an outer loop, but obviously this message will not then be generated.
- Nonstandard loop is not a vectorization candidate — The loop has an incorrect structure. For example, it may have a trip count that is modified within the loop, or it may contain one or more breakouts.
- Vector dependency — The compiler discovers, or suspects, a dependency between successive iterations of the loop. You can invite the compiler to ignore its suspicions by using the #pragma ivdep directive, provided you know that any vectorization would be safe.
- Vectorization possible but seems inefficient — The compiler has concluded that vectorizing the loop would not improve performance. You can override this by placing #pragma vector always before the loop in question.
- Statement cannot be vectorized — Certain statements, such as those involving switch and printk, cannot be vectorized.
- Subscript too complex — An array subscript may be too complicated for the compiler to handle. You should always try to use simplified subscript expressions.





## 组织数据以辅助自动向量化

有时自动向量化会失败，因为在可向量化循环中对数据的访问不是连续的。

你可以在单条128位SSE指令中直接从内存加载四个连续的32位数据项。如果访问不是连续的，则需要重新排序代码以实现自动向量化。

在处理包含大量无意义数据项的旧版代码时，一些程序员会编写包装函数并使用中间数据结构，以使自动向量化成为可能。

### 非单位步长

考虑以下矩阵乘法示例。嵌套循环导致对数组c的访问不是连续的（即非单位步长）：

```cpp
double a[4][4], b[4][4], c[4][4];
for (int j = 0; j < 4; j++)
    for (int i = 0; i < 4; i++)
        c[i][j] = a[i][j]+b[i][j];
```

该示例按行循环，这意味着向量指令中的数据项不会相邻。编译器报告如下：

```
elem2.cpp(15) : (col. 3) remark: loop was not vectorized: not inner loop.
elem2.cpp(16) : (col. 4) remark: loop was not vectorized: vectorization possible but seems inefficient.
```

但是，可以通过更改数据存储顺序，从而更改循环顺序，使代码可向量化：

```cpp
double a[4][4], b[4][4], c[4][4];
for (int j = 0; j < 4; j++)
    for (int i = 0; i < 4; i++)
        c[j][i] = a[j][i]+b[j][i];
```

编译器现在将报告成功：

```
elem2.cpp(15) : (col. 1) remark: loop was not vectorized: not inner loop.
elem2.cpp(16) : (col. 2) remark: LOOP WAS VECTORIZED.
```

请注意，数组a和b仍然按行访问，因此具有非单位步长。

图4-7展示了二维数组的列在内存中是连续存储的，但其行元素在内存中是带有间隔（或步长）存储的。通过按列而非按行遍历此类数组，向量化成为可能。

### 数组结构 vs 结构数组

目前使用的最简单的数据结构是数组，它包含可通过序数索引访问的连续数据项集合，因此非常适合向量化。作为数组结构（SOA）组织的数据也是向量化的理想候选者，因为它仍然在数组级别进行。但是，作为结构数组（AOS）组织的数据，虽然是封装数据的绝佳格式，却是向量编程的不理想候选者。

![](img/6cf231bd95f5ddb5207149d4a602ff55_136_0.png)

图4-7：访问二维数组时的步长值

### 帮助编译器进行向量化

为确保正确的代码生成，编译器将任何假定的依赖视为已证明的依赖，从而阻止向量化。编译器总是在无法证明不存在依赖的地方假定存在依赖。但是，如果你确定某个循环可以安全地向量化并且可以忽略任何依赖，可以通过以下方式告知编译器。

### 使用#pragma ivdep

告知编译器循环内不存在依赖的一种方法是在循环前紧跟放置#pragma ivdep。该pragma仅适用于紧随其后的单个循环，而不适用于所有后续循环。请注意，编译器只会忽略假定的依赖；它不会忽略任何可以证明的依赖。只有在你知道假定的循环依赖可以安全地忽略时，才使用#pragma ivdep。

如果k的值未知，则以下示例在没有ivdep关键字的情况下不会向量化，因为它可能是负数：

```cpp
#pragma ivdep
for (int i = 0; i < m; i++)
    a[i] = a[i + k] * c;
```

### 使用restrict关键字

重写有关重叠数组假设的另一种方法是在声明指针时对指针使用restrict关键字。在指针声明中使用restrict关键字会告知编译器，它可以假设在指针的生命周期内，只有这个单一指针可以访问它所寻址的数据——也就是说，没有其他指针或数组会使用相同的数据空间。通常，只需限制与任何赋值语句左侧相关联的指针即可，如以下代码示例所示。没有restrict关键字，代码将不会向量化。

```cpp
void f(int n, float *x, float *y, float *restrict z, float *d1, float *d2)
{
    for (int i = 0; i < n; i++)
    {
        z[i] = x[i] + y[i]-(d1[i]*d2[i]);
    }
}
```

restrict关键字是C99标准的一部分，因此你需要在编译器中启用C99（使用/Qstd=c99）或使用/Qrestrict选项来强制编译器识别restrict关键字。

### 使用#pragma vector always

如果编译器认为向量化没有优势，则不会向量化，并发出以下消息：

```
C:\Multiplicity.CPP(11): (col. 5) remark: loop was not vectorized: vectorization possible but seems inefficient.
```

如果你想强制编译器向量化循环，请在程序中紧随其后的循环之前立即放置#pragma vector always，如以下代码所示：

```cpp
void vec_always(int *a, int *b, int m)
{
    #pragma vector always
    for(int i = 0; i <= m; i++)
        a[32*i] = b[99*i];
}
```

同样，它仅适用于紧随其后的循环；其用法指示编译器向量化紧随其后的循环，前提是这样做是安全的。你可以使用#pragma vector always来覆盖在决定是否向量化时的任何效率启发式，并向量化非单位步长或未对齐的内存访问。只有在安全的情况下，循环才会被向量化。即使在嵌套循环之前放置了#pragma vector always，外层循环也不会被向量化。

### 使用#pragma simd

你可以使用#pragma simd告诉编译器向量化紧随其后的单个循环。此选项比其他向量化pragma更危险，因为它强制编译器向量化循环，即使这样做不安全。这补充了但不取代完全自动的方法。你可以将#pragma simd与一系列子句一起使用，包括：

- vectorlength (n1[,n2]...)，其中n是向量长度，必须是值为2、4、8或16的整数。如果指定了多个整数，编译器将从中选择。
- private (var1[,var2]...)，其中var必须是标量变量。循环的每次迭代中都使用每个变量的私有副本。每个副本在进入循环前都会采用变量可能具有的任何初始值。循环最后一次迭代中使用的变量副本的值会被复制回原始变量。多个子句将作为并集合并。
- linear (var:step1[ ,var2:step2 ] ...)，其中var是标量变量，step是编译时正整数常量表达式。对于标量循环的每次迭代，var1按step1递增，var2按step2递增，以此类推。多个子句将作为并集合并。
- reduction (oper:var1[ ,var2 ] ...)，其中oper是归约运算符，如+、-或*，var是标量变量。编译器以类似于OpenMP归约子句的方式，将oper指示的向量归约应用于列出的变量。
- [no]assert，指示编译器在向量化失败时断言（或不断言）。默认值为noassert。请注意，使用assert会将向量化失败从警告变为错误。

有关OpenMP的更多信息，请参见第8章。

以下是使用#pragma simd的示例：

```cpp
#pragma simd private(b)
for (i=0; i<MAXIMUS; i++ )
{
    if (a[i] > 0 )
    {
    b = a[i];
    a[i] = 1.0/a[i];
    }
    if (a[i] > 1 )a[i] += b;
}
```

编译器将报告成功，并显示以下消息：

```
C:Multicore/cpp (42): (col. 4) remark: SIMD LOOP WAS VECTORIZED.
```

在编译器命令行上放置负选项/Qsimd-将禁用代码中的任何#pragma simd语句。

### 使用#pragma vector [unaligned]

如果使用对齐数据（对于IA-32处理器从32位边界开始，对于64位处理器从64位边界开始），编译器也可以编写更高效的代码。如果编译器无法确定数据对象是否对齐，它将始终假设其未对齐。针对未对齐数据的编码比针对对齐数据的编码效率低。你可以始终通过使用以下两个pragma来覆盖编译器的保守倾向：

- #pragma vector aligned— 在向量化时，指示编译器对所有数组引用使用对齐数据移动指令。
- #pragma vector unaligned— 在向量化时，指示编译器对所有数组引用使用未对齐数据移动指令。





在使用 #pragma vector aligned 之后的所有代码都被假设为已对齐；同样，在使用 #pragma vector unaligned 之后的所有代码都被假设为未对齐。通过使用这些 pragma，您可以告诉编译器，代码的不同部分可以被假设为使用对齐或未对齐的数据。如果在未对齐的 SSE 数据访问上使用 aligned pragma，很可能导致失败。对于 AVX 则不是这种情况。

您可以通过使用 __declspec(align) 或 _mm_malloc() SSE 内置函数来对齐数据，如下所示：

```
// align data to 32-byte address
__declspec(align(32)) double data[15];

// allocate 100 bytes of memory; the start address is aligned to 16 bytes
double *pdata = (double *)_mm_malloc(100,16);

// free the memory
_mm_free(pdata);
```

对 _mm_malloc() 的调用会分配 100 字节的内存，该内存对齐到 16 字节地址，随后使用 _mm_free() 函数释放。

## 活动 4-3：使用自动矢量化选项构建示例应用程序

在本活动中，您将使用自动矢量化选项构建清单 4-5 中的示例应用程序。

### 控制默认自动矢量化选项

- 1. 构建并运行清单 4-5 中的应用程序，除了 TARGET 名称外不使用任何选项：

- Linux

```
make clean
make TARGET=default
.\default.exe
```

- Windows

```
nmake clean
nmake TARGET=default
default.exe
```

- 2. 重复步骤 1，添加 CFLAG 选项 /Qvec-（Windows）或 -vec-（Linux）以禁用自动矢量化（注意选项末尾的减号）。

- Linux

```
make clean
make CFLAGS="-vec-" TARGET=novec
.\novec.exe
```

- Windows

```
nmake clean
nmake CFLAGS="/Qvec-" TARGET=novec
novec.exe
```

步骤 1 和 2 生成的两个可执行文件运行速度应不同。

- 3. 通过为两个构建生成矢量化报告来调查矢量化的差异。为此，将选项 /Qvec-report2（Linux: -vec-report=2）添加到 CFLAGS。

### 增强自动矢量化选项

- 4. 使用不同的 /Qx（Linux: -x）选项（SSE2、SSE3、SSE3、SSE4.1、SSE4.2、AVX）多次构建并运行应用程序。例如：

- Linux

```
make clean
make CFLAGS="-xSSE2" TARGET=intel.SSE2
.intel.SSE2.exe
```

- Windows

```
nmake clean
nmake CFLAGS="/QxSSE2" TARGET=intel.SSE2
intel.SSE2.exe
```

请注意，如果您没有 Intel 处理器，请改用 /arch:（Linux: -m）选项。

### 创建可移植应用程序

- 5. 使用 /QaxAVX（Linux: -xAVX）选项重新构建：

- Linux

```
make clean
make CFLAGS="-axAVX" TARGET=intel.axAVX
.intel.axAVX.exe
```

- Windows

```
nmake clean
nmake CFLAGS="/QaxAVX" TARGET=intel.axAVX
intel.axAVX.exe
```

- 6. 运行程序。即使您的 CPU 不支持 AVX，程序也应该能正常运行。

## 步骤 4：添加过程间优化

过程间优化（IPO）对应用程序执行静态拓扑分析。使用 /Qip 选项，分析范围涵盖命令行中列出的所有源文件。IPO 分析整个程序，对于包含许多短小和中等长度的频繁使用函数的程序尤其有效。IPO 减少或消除重复计算和低效的内存使用，并简化循环。

其他执行的优化包括别名分析、死函数消除、未引用变量删除以及跨源文件的函数内联。IPO 可以重新排序函数以获得更好的内存布局和局部性。在某些情况下，使用 IPO 会显著增加编译时间和代码大小。

图 4-8 显示了编译器如何执行 IPO。首先，单独编译每个源文件，并生成一个目标文件。目标文件包含在第二次编译文件时使用的额外信息。在此第二次编译中，所有目标文件一起读取，并执行跨文件优化。此遍的输出是一个或多个常规目标文件。然后使用链接器将常规目标文件与所需的任何库合并，生成最终优化的应用程序。

![](img/6cf231bd95f5ddb5207149d4a602ff55_141_0.png)

图 4-8：过程间优化

在构建期间，您可以使用 /Qipc<n> 选项控制从多个源文件创建的目标文件数量，其中 n 是要创建的目标文件数量。如果 n 为零或被省略（默认情况），则由编译器决定创建多少个目标文件。对于大型程序，可能会创建多个目标文件；否则，只创建一个。可创建的目标文件最大数量为每个源文件一个。

### 将过程间优化添加到示例应用程序

表 4-6 的第四列给出了在示例应用程序上使用 IPO 的结果。如您所见，在将 /O2 构建与 /Qipo 构建进行比较时，三个平台上的加速比均超过 60%。

| 平台 | O2 | IPO | QX | O2 到 IPO 的加速比 | O2 到 QX 的加速比 |
|---|---|---|---|---|---|
| Core 2 笔记本电脑 | 0.474 | 0.272 | 0.266 | 1.74 | 1.78 |
| 未启用 Turbo Boost 的 SNB | 0.293 | 0.181 | 0.171 | 1.62 | 1.71 |
| 启用 Turbo Boost 的 SNB | 0.211 | 0.132 | 0.124 | 1.60 | 1.70 |
| Xeon 工作站 | 0.239 | 0.211 | 0.209 | 1.13 | 1.14 |

如果您使用的是 Microsoft Visual Studio 而不是命令行，您会发现 /Qipo 已在项目的发布版本中启用。

### 过程间优化对自动矢量化的影响

《优化快速参考指南》建议在使用任何处理器特定选项后执行 IPO。事实是，在许多情况下，应用 IPO 后自动矢量化会带来更好的结果。然而，经验表明，使用 IPO 有时难以实现，因此出于实际考虑，IPO 被放置在优化周期的较后阶段。在本书中，我们有幸能花更多篇幅解释这些问题——因此，图 4-2 中引入了额外的反馈箭头。

IPO 为构建过程引入了额外的时间和复杂性。偶尔，编译器可能会内存不足或运行缓慢到令人沮丧的程度，导致开发人员失去耐心并放弃 IPO。在一些大型项目中，无法成功完成 IPO 会话。由于这些潜在困难，IPO 在优化步骤中被放置在一些较易处理的优化之后。这样做的一个缺点是，呈现给自动矢量化器的代码无法获得 IPO 的好处，尤其是跨文件函数内联。

如果在您的构建环境中使用 /Qipo 选项不切实际，请尝试使用 /Qip，它仅在单个文件内执行 IPO。

### IPO 改善示例应用程序的自动矢量化结果

如果您发现项目可以成功运行 IPO，那么重新应用自动矢量化选项是值得的，尤其是如果您已经排除了某些更高规格的选项，因为您未看到性能差异。表 4-6 的第六列显示了在使用增强自动矢量化时，IPO 对示例应用程序的影响。对于每个构建，都使用了 CPU 可能支持的最高 SIMD 指令集。

### IPO 带来新的自动矢量化机会

值得重新生成矢量化报告，以了解出现了哪些新情况。在上一步中，生成矢量化报告时，报告是在编译时为每个单独文件生成的。一旦使用 /Qipo，报告生成将推迟到最终的跨文件编译。

使用 /Qvec-report3 选项构建会列出未矢量化的循环。有趣的是，第 51 行同时报告了新的失败和新的成功：

```
chapter4.c(51): (col. 11) remark: LOOP WAS VECTORIZED.
...
chapter4.c(51): (col. 11) remark: loop was not vectorized: not inner loop.
chapter4.c(51): (col. 11) remark: loop was not vectorized: not inner loop.
chapter4.c(51): (col. 11) remark: loop was not vectorized: existence of vector dependence.
```

在单行上报告多个矢量化活动的原因是，使用 /Qipo 导致多个函数被内联。您实际上在第 51 行有一个三重嵌套循环。该行包含对 work() 函数的调用。以下代码片段显示了 work() 函数中调用 Series1() 和 Series2() 函数的嵌套循环：

```
for (i=0;i<N;i++){
    for (j=0;j<N;j++) {
        sum = 1;
        // Calculate first Arithmetic series
        sum= Series1(j);
        // Calculate second Arithmetic series
        sum= Series2(j);
        // initialize the array
        if( sumx > 0.0 )*total = *total + 1.0 / sqrt( sumx );
        if( sumy > 0.0 )*total = *total + 1.0 / sqrt( sumy );
        a[N*i+j] = *total;
    }
}
```

/Qipo 内联的效果是，与第 51 行关联的最深层嵌套循环来自 Series1() 和 Series2()：

```
double Series1(int j)
{
    int k;
    double sumx = 0.0;
    for( k=0; k<j; k++ )
        sumx = sumx + (double)k;
    return sumx;
}
```

```
double Series2(int j)
{
    int k;
    double sumy = 0.0;
    for( k=j; k>0; k--,sumy++ )
        sumy = jAddY( sumy, k);
    return sumy;
}
```

关于循环不是内层循环的两条消息是指 work.c 中的两个循环，由于内联，它们已变为外层循环。问题是，什么是循环依赖



消息指的是什么？找出哪条消息指向哪个循环的一种方法是依次注释掉对 Series1() 和 Series2() 的调用，看向量化报告中哪些消息消失了。经过实验，很明显，对 Series2() 的调用是向量依赖消息的原因。通过注释掉循环中的 sumy++ 和 AddY() 函数中的 sumy--，即可移除依赖，如清单 4-1 所示。

```
LISTING 4-1: Modifications to the AddY function

series.c
double Series2(int j)
{
    int k;
    double sumy = 0.0;
    for( k=j; k>0; k--)
    {
        // sumy++;
        sumy = AddY( sumy, k);
    }
    return sumy;
}

addy.c
double AddY( double sumy, int k )
{
    // sumy--;
    sumy = sumy + (double)k;
    return sumy;
}

code snippet Chapter4\\4-1\\series.c and addy.c
```

做出上述更改对性能有积极影响，性能进一步提高了 20%。

你可以在活动 4-4 中亲自尝试 IPO。

### 活动 4-4：使用过程间优化选项构建示例应用程序

在本活动中，你将使用 IPO 选项构建清单 4-5 中的代码。

1. 使用 /Qipo 选项构建并运行应用程序：
   - Linux
     ```
     make clean
     make CFLAGS='-ipo' TARGET='intel_ipo.exe'
     .\\intel_ipo.exe
     ```
   - Windows
     ```
     nmake clean
     nmake CFLAGS=/Qipo TARGET="intel_ipo.exe"
     intel_ipo.exe
     ```

2. 重复测试 1，添加适用于你平台的最高级自动向量化（SSE2、SSE3、SSSE3、SSE4.1、SSE4.2、AVX）。例如，Sandy Bridge 将使用以下选项：
   - Linux
     ```
     make clean
     make CFLAGS="-ipo -xAVX" TARGET="intel_ipo.avx.exe"
     .\intel_ipo.avx.exe
     ```
   - Windows
     ```
     nmake clean
     nmake CFLAGS=/Qipo /QxAVX TARGET="intel_ipo.avx.exe"
     intel_ipo.avx.exe
     ```

## 步骤 5：使用反馈引导优化

到目前为止，所述的所有优化方法都是静态的——也就是说，它们在不运行代码的情况下分析代码。静态分析很好，但它留下了许多未解的问题，包括：

- 变量 x 大于变量 y 的频率是多少？
- 循环迭代多少次？
- 运行代码的哪一部分，运行频率是多少？

### 反馈引导优化的优势

PGO 采用动态方法。使用典型数据对未优化代码进行一次或多次运行，每次都会收集配置文件信息。然后将这些配置文件信息与优化设置一起用于创建最终可执行文件。

PGO 的一些优势包括：

- 更准确的分支预测
- 移动基本代码块以改进指令缓存行为
- 对内联函数做出更好的决策
- 可优化函数顺序
- Switch 语句优化器
- 更好的向量化决策

### 反馈引导优化步骤

执行 PGO 包含三个步骤，如图 4-9 所示。

![](img/6cf231bd95f5ddb5207149d4a602ff55_146_0.png)

1. 使用 PGO 编译未优化的代码：
   - Windows — icl /Qprof-gen prog.c
   - Linux — icc -prof-gen prog.c

这会对代码进行插桩，以便在运行时收集配置文件信息。如果某些优化被意外留开，此步骤会自动禁用它们。

2. 使用不同的典型数据输入集进行多次运行；每次运行都会自动生成一个动态信息（.dyn）文件。

每个 .dyn 文件都会被赋予不同的名称，默认位于项目的发布目录中。

示例运行中的测试数据必须能代表典型的使用场景；否则，反馈引导可能会损害最终可执行文件的整体性能。在最终构建之前，直接删除未合并的文件非常重要；否则，代表错误数据集的运行会被平均并纳入优化所使用的最终反馈信息中。例如，如果你在测试运行期间更改了代码，则需要在使用新代码创建其他文件之前删除任何现有的 .dyn 文件。

3. 最后，打开所有所需的优化，并使用 PGO 进行反馈编译以生成最终的 PGO 可执行文件：
   - Windows — icl /Qprof-use prog.c
   - Linux — icc -prof-use prog.c

PGO 使用插桩程序的测试运行结果，在构建可执行文件时帮助应用最终优化。例如，编译器可以使用配置文件反馈信息来确定函数被调用的频率，从而决定一个函数是否值得内联。

各个 .dyn 文件会被平均以生成一个单一版本，然后使用该版本。步骤 3 完成后，这些文件会被删除。

### 表 4-7：PGO 编译器选项

| Linux | Windows | 描述 |
| :--- | :--- | :--- |
| -prof-gen | /Qprof-gen | 添加 PGO 插桩，每次运行插桩应用程序时都会创建一个 .dyn 文件 |
| -prof-use | /Qprof-use | 使用从所有 .dyn 文件中收集的反馈来创建最终优化的应用程序 |
| -prof-gen=srcpos | /Qprof-gen:srcpos | 为 Intel 代码覆盖率工具创建额外信息 |
| -opt-report-phase=pgo | /Qopt-report-phase:pgo | 创建 PGO 报告 |

### 表 4-8：使用 PGO 的结果

| 平台 | IPO | PGO | 加速比 |
| :--- | :--- | :--- | :--- |
| Core 2 笔记本电脑 | 0.370 | 0.261 | 1.42 |
| 未启用 Turbo Boost 的 SNB | 0.264 | 0.198 | 1.33 |
| 启用 Turbo Boost 的 SNB | 0.189 | 0.141 | 1.34 |
| Xeon 工作站 | 0.211 | 0.131 | 1.61 |

### 活动 4-5：使用反馈引导优化选项构建示例应用程序

在本活动中，你将使用常规优化选项构建清单 4-5 中的代码。

1. 构建清单 4-5 中的应用程序，启用 PGO 生成：
   - Linux
     ```
     make reallyclean
     make CFLAGS="-prof-gen" TARGET="intel.pgo.gen.exe"
     ```
   - Windows
     ```
     nmake reallyclean
     nmake CFLAGS="/Qprof-gen" TARGET="intel.pgo.gen.exe"
     ```

请注意 reallyclean 目标，它会删除可能存在的任何中间 PGO 文件。

2. 运行程序 intel.pgo.gen.exe。

查看运行程序的目录。应该已创建一个 .dyn 文件。

3. 重新构建应用程序，指示编译器使用你刚刚生成的动态信息：
   - Linux
     ```
     make clean
     make CFLAGS="-prof-use" TARGET="intel.pgo.exe"
     ```
   - Windows
     ```
     nmake clean
     nmake CFLAGS="/Qprof-use" TARGET="intel.pgo.exe"
     ```

4. 运行程序 intel.pgo.exe。你应该会看到性能的显著提升。

PGO 对示例代码进行的主要优化之一是更改初始化矩阵 b 时生成的指令，特别是在使用变量 denominator 的地方：

```
// initialize matrix b;
for (i = 0; i < N; i++) {
 for (j=0; j<N; j++) {
 for (k=0;k<DENOM_LOOP;k++) {
 sum += m / denominator;
 }
 }
 b[N*i + j] = sum;
}
```

尝试确认情况确实如此。提示：使用 /Qopt-report-phase:pgo（Linux: -opt-report-phase=pgo）生成优化报告。此外，使用 /S（Linux: -s）选项生成汇编文件，以查看编译器生成了哪些不同的指令。之后请务必删除或重命名汇编文件，因为 make 的默认规则会在下次构建时尝试将它们构建到你的应用程序中。

### 结果

图 4-10 显示了对清单 4-5 中示例应用程序应用的各个步骤的结果。该应用程序在 Sandy Bridge 笔记本电脑上运行。在每个步骤中，新的优化都会逐步添加到编译器选项中。标记为“Fix”的结果是修改了 series2.c 中的代码的位置。

![](img/6cf231bd95f5ddb5207149d4a602ff55_149_0.png)

如果仅使用默认选项构建应用程序，则应用程序将在 /O2 设置下运行，运行时间为 0.211 秒。在 PGO 步骤中，最终速度为 0.064 秒，实现了令人印象深刻的 3.3 倍加速。

图 4-10：应用所有优化步骤可实现超过 300% 的加速。

## 步骤 6：调整自动向量化

Intel 编译器中的自动向量化器对代码有一定的标准要求。你可以使用编译器的报告功能，了解编译器何时无法进行自动向量化。章节“当自动向量化失败时”涵盖了许多规则和错误消息，可帮助你了解编译器正在执行的操作。除了编译器的报告功能外，你还可以使用 GAP 选项来获取额外建议。表 4-9 列出了 GAP 和向量化器报告之间的一些差异。

### 表 4-9：GAP 与向量化器报告之间的差异

| 功能 | 向量化器报告 | GAP |
|---|---|---|
| 生成可执行文件或可用对象 | Y | N |
| 执行应用程序范围分析 | N | Y |
| 检测向量化规则违规 | Y | Y |
| 提供应对建议 | N | Y |

最好不要同时使用 /Qguide 和 /Qvec-report，因为这可能会导致混淆；相反，应按顺序依次使用它们。不要被诱惑跳过其中任何一份报告，因为经验表明，有时向量化器会发出消息，但 GAP 选项不会给出任何具体建议。

GAP 对自动向量化和自动并行化提供建议。本节仅考虑调整自动向量化；第 6 章“在哪里并行化”讨论了使用 GAP 进行自动并行化。

### 激活引导式自动并行化

你可以使用以下选项开关激活 GAP：

```
/Qguide=n
```





n 的取值范围为 1 到 4，具体如下：
- n = 1 — 生成简单诊断。
- n = 2 — 生成中度诊断。
- n = 3 — 生成最大诊断。
- n = 4 — 生成极端诊断（如果未设置 n，则为默认值）。

n 的值越高，分析越深入，耗时越长。

在设置 GAP 选项期间，编译器不会生成可执行文件；它仅以顾问模式运行，生成诊断消息，告诉你如何改进代码。在对代码进行任何你满意的更改后，需要在不使用 /Qguide 选项的情况下重新编译应用程序，以生成可执行文件。

> GAP 要求常规优化级别为 /O2 或更高；否则，编译器将简单地忽略 /Qguide 选项。

## 示例会话

清单 4-2 是一个同时使用 /Qguide 和 /Qvec-report 选项的示例会话。

```cpp
**LISTING 4-2: Sample code suitable for vectorization**
void f(int n, float *x, float *y, float *z, float *d1, float *d2)
{
   for (int i = 0; i < n; i++)
      z[i] = x[i] + y[i] - (d1[i]*d2[i]);
}
```
代码片段 ChapterA4-2.cpp

以下步骤显示在编译清单 4-2 时，自动向量化器和 GAP 生成的输出：

- 1. 编译代码，请求自动向量化器生成报告：
  - icl /c test.cpp /Qvec-report2 /c
  - C:\dv\guide\test.cpp(3) : (col. 3) remark: loop was not vectorized: existence of vector dependence.
  - 从生成的消息中注意到循环未被向量化，但没有给出关于下一步该做什么的真正提示。

- 2. 使用 GAP 查看是否可以提供其他有用建议：
  - icl /c test.cpp /Qguide /c
  - test.cpp

```
GAP REPORT LOG OPENED ON Thu Aug 25 18:33:06 2011

remark #30761: Add -Qparallel option if you want the compiler to generate
recommendations for improving auto-parallelization.
```

```
C:\dv\guide\test.cpp(3): remark #30536: (LOOP) Add -Qno-alias-args option for better
type-based disambiguation analysis by the compiler, if appropriate (the option will
apply for the entire compilation). This will improve optimizations such as vectorization
for the loop at line 3. (VERIFY) Make sure that the semantics of this option is to be
obeyed for the entire compilation unit. Alternatively, you may add the restrict keyword
to the "restrict" keyword, enable pointer-type formal parameter of the routine "f".
This allows optimizations such as vectorization to be applied to the loop at line 3.
[VERIFY] Make sure that semantics of the "restrict" pointer qualifier is satisfied
in the routine, all data accessed through the pointer must not be accessed through
any other pointer. Number of advice-messages emitted for this compilation session: 1.
END OF GAP REPORT LOG
```

编译器不知道指针是否重叠，并建议你使用 -Qno-alias-args 或 restrict 关键字。

- 3. 按照 GAP 的建议，使用命令行选项 /Qno-alias-args 帮助编译器成功向量化代码：

```
icl /c test.cpp /Qguide /Qno-alias-args
```

test.cpp

```
GAP REPORT LOG OPENED ON Thu Aug 25 19:01:29 2011

remark #30761: Add -Qparallel option if you want the compiler to generate
recommendations for improving auto-parallelization.

Number of advice-messages emitted for this compilation session: 0.
END OF GAP REPORT LOG
```

现在建议消息已消失。

- 4. 编译代码，请求报告：

```
icl /c test.cpp /Qvec-report2 /Qno-alias-args
```

test.cpp

```
C:\dv\guide\test.cpp(3): (col. 3) remark: LOOP WAS VECTORIZED.
```

搞定，你已经得到了一个向量化循环！

## 关于自动向量化的更多内容

有两个与向量化相关的额外主题值得审视：

- 构建可在不同 CPU 上安全运行的应用程序
- 将向量化插入代码的其他方式

## 构建可在多种 CPU 上运行的应用程序

首先，温馨提醒：如果你构建应用程序且仅使用常规选项，或根本不使用任何选项，那么任何向量化代码都将在支持 SSE2 的所有 CPU 上运行。默认构建是安全的！

一旦你开始增强自动向量化，编译器就会将 CPU 特定代码添加到你的应用程序中——即无法在每个 CPU 上运行的代码。

CPU 调度（有时称为多路径自动向量化）是一种向代码中添加多个共存专用路径的方法。图 4-11 说明了这一概念。当你使用 /Qax 选项而不是 /Qx 选项时，编译器会生成专用路径。（注意多出的 a。）

![](img/6cf231bd95f5ddb5207149d4a602ff55_152_0.png)

图 4-11：多路径自动向量化

运行代码时，首先使用 CPUID 指令识别 CPU。然后根据 CPU 支持的指令集选择最合适的代码路径。当你使用 /Qax 选项时，编译器会生成一条默认路径和一条或多条专用路径。

你可以使用 /arch 选项或 /Qx 选项设置默认路径的规范。如果你认为你的代码可能会在非 Intel CPU 上运行，则不得使用 /Qx 选项创建默认路径，而应使用 /arch 选项。对于非 Intel 设备，始终采用默认路径。

表 4-10 给出了使用 /Qax 选项的一些示例。

## 表 4-10：多路径向量化示例

| 示例 | 默认 Intel | 默认非 Intel | 专用 Intel | 专用非 Intel |
|---|---|---|---|---|
| 1 /QaxSSE2 | SSE2 | SSE2 | SSE2 | N/A |
| 2 /QaxSSE3 | SSE2 | SSE2 | SSE3 | N/A |
| 3 /QaxAVX /arch:SSE3 | SSE3 | SSE3 | AVX | N/A |
| 4 /QaxAVX,SSE4.1 | SSE2 | SSE2 | AVX 和 SSE4.1 | N/A |
| 5 /QaxAVX /QxSSE3 | SSE3 | 错误 | AVX | 错误 |

示例 1 到 4 可在 Intel 和非 Intel 设备上运行。示例 5 仅在 Intel 设备上运行，因为默认路径是使用 /Qx 选项设置的。

示例 3 稍微复杂一些。如果代码在以下设备上运行：

- 支持 AVX 的 Intel 设备，将使用 AVX 专用路径。
- 不支持 AVX 但仍支持 SSE3 的旧 Intel 设备，将使用默认路径。
- 仅支持 SSE2（或更低）的旧 Intel 设备，程序将无法运行。
- 能够支持 SSE3（或更高）的非 Intel 设备，将在默认路径上运行。
- 仅支持 SSE2（或更低）的旧非 Intel 设备，程序将无法运行。

> 为了获得最佳可移植性和卓越优化，请使用 /Qax (~ax) 选项或其变体之一。

## 插入向量化的其他方式

除了使用自动向量化外，你还可以通过其他方式在代码中插入向量化。图 4-12 中提到的方式范围从完全自动向量化到底层汇编编写。图中位置越低，实现难度越大。

![](img/6cf231bd95f5ddb5207149d4a602ff55_153_0.png)

图 4-12：插入向量化代码的其他方式

请注意以下几点：

- 向量内置函数不仅由 Intel 编译器支持，也由其他编译器支持。
- SIMD 内置类是由 Intel 编译器提供的 C++ 类。你可以在第 13 章“The World’s First Sudoku “Thirty-Niner.”中看到 SIMD 内置类的示例。
- 用户强制向量化和自动向量化提示在“当自动向量化失败时”部分中讨论。
- Cilk Plus 数组表示法和手动 CPU 调度分别在以下部分中讨论。

## 使用 Cilk Plus 数组表示法

数组扩展是向应用程序添加向量化代码的一种非常便捷的方式。在优化级别 /O1 或更高的情况下构建应用程序时，编译器会将数组表示法替换为向量化代码。如果不进行优化（/Od）构建，编译器会生成非向量化代码。

编译器在使用哪个指令集方面，采用与自动向量化完全相同的规则。默认情况下，编译器使用 SSE2 指令。你可以通过使用 /arch、/Qx 或 /Qax 选项来覆盖此行为。

## 切片运算符

Cilk Plus 数组表示法是对常规 C/C++ 数组表示法的扩展，并受 Intel 编译器支持。提供了一个节运算符 (:)，使你能够对数组中的多个元素表达数据并行操作。节运算符的格式为数组[下界 : 长度 : 步长]。以下是一些示例：

```
A[:] // All of array A
B[4:7] // Elements 4 to 10 of array B
C[:][3] // Column 3 of matrix C
D[0:13:2] // Elements 0,2,4 of array D
```

第一个示例访问数组 a[] 的所有元素。其他三个示例分别以范围、列和步长的方式访问数组 B[]、C[] 和 D[] 的部分内容。

## C/C++ 运算符

大多数 C/C++ 运算符可用于数组节。每个操作都会隐式映射到数组的每个元素。以下是使用运算符的两个示例：

```
z[:] = x[:] * y[:]; // element-wise multiplication
c[3:2][3:2] = a[3:2][3:2] + b[5:2][5:2]; // 2x2 matrix addition
```

在第一个示例中，x[] 的每个元素都与 y[] 中对应的元素相乘，结果写入 z[] 中对应的元素。

第二个示例显示访问并相加两个子矩阵，并将结果放入另一个子矩阵。该代码等效于以下内容：

```
c[3][3] = a[3][3] + b[5][5];
c[3][4] = a[3][4] + b[5][6];
```


c[4][3] = a[4][3] + b[6][5];
c[4][4] = a[4][4] + b[6][6];

## 赋值运算符

赋值运算符 (=) 将右侧的每个元素并行应用到左侧的每个元素。例如：

```
a[:][:] = b[:][2][:] + c;
e[:] = d;
```

第一个示例的等效代码如下（假设数组声明为 a[3][3] 和 b[3][3][3]）：

```
a[0][0] = b[0][2][0] + c;
a[0][1] = b[0][2][1] + c;
a[0][2] = b[0][2][2] + c;
a[1][0] = b[1][2][0] + c;
a[1][1] = b[1][2][1] + c;
a[1][2] = b[1][2][2] + c;
a[2][0] = b[2][2][0] + c;
a[2][1] = b[2][2][1] + c;
a[2][2] = b[2][2][2] + c;
```

在第二个示例中，d 的值被赋给数组 e[] 的每个元素。

## 归约器

归约器使用九个归约函数之一（或者使用您自己定义的用户函数）来累积数组中的所有值。提供的九个归约函数如下：

- __sec_reduce_add— 对值求和
- __sec_reduce_mul— 对值求积
- __sec_reduce_all_zero — 测试所有元素是否为零
- __sec_reduce_all_nonzero — 测试所有元素是否都非零
- __sec_reduce_any_nonzero — 测试是否有任何元素非零
- __sec_reduce_max— 确定最大值
- __sec_reduce_min— 确定最小值
- __sec_reduce_max_ind — 确定具有最大值的元素的索引
- __sec_reduce_min_ind— 确定具有最小值的元素的索引

以下是使用 __sec_reduce_add 归约器的示例：

```
// add all elements using a reducer
int sum = __sec_reduce_add(c[:]);
```

```
// add all elements using a loop
int sum = 0; for(int i = 0;i < sizeof(c);i++){ sum += c[i]; }
```

在第一行代码中，c[] 的每个元素使用归约器 __sec_reduce_add 相加。在第二行中，使用循环执行相同的操作。

## 元素函数

元素函数是用户定义的函数，可用于对数组的每个元素进行操作。编写函数的三个步骤如下：

- 1. 使用标量操作编写函数。对可包含的代码类型存在限制。具体而言，您不得包含循环、switch 语句、goto、setjmp、longjmp、函数调用（除其他元素函数或数学库内置函数外）、对结构体的操作（选择除外）、cilk_spawn、数组表示法或 C++ 异常。
- 2. 使用 __declspec(vector) 装饰函数名。顺便说一句，您可以通过使用 processor(cpuid) 子句使函数特定。
- 3. 使用向量参数调用函数。

在以下代码片段中，mult2 函数应用于数组 A 的每个元素。在优化级别 /O1 及以上时，编译器为该示例生成向量化代码。

```
int __declspec(vector) mult2(int i) { return i * 2; }

int main()
{
    int A[100];
    A[i] = 1;
    for (int i = 0 ; i < 100; i++)
        mult2(A[i]);
}
```

## 在示例应用程序中使用数组表示法

使用数组表示法最明显的地方是在第 4.c 章中的矩阵乘法。清单 4-3 首先显示原始代码，然后显示新版本。

## 清单 4-3：在矩阵乘法中使用数组表示法

```
ORIGINAL VERSION
void MatrixMul(double A[N][N], double b[N][N], double c[N][N])
{
    int i,j,k;
    for (i=0; i<N; i++ )
    for (j=0; j<N; j++ )
    for (k=0; k<N; k++ )
    c[i][j] += a[i][k] * b[k][j];
}
```

## 清单 4-3（续）

使用数组表示法的版本

```
void MatrixMul(double a[N][N], double b[N][N], double c[N][N])
{
    int i, j;
    for (i=0; i<N; i++) {
        for (j=0; j<N; j++) {
            c[i][j] += a[i][j] * b[i][j];
        }
    }
}
```

代码片段 Chapter4+v4.3.c

使用 /S 选项构建应用程序，您可以查看汇编代码并确认代码已被向量化。以下代码片段中高亮的行使用打包双精度乘法和打包双精度加法指令（由指令名称中的 p 和 d 指示）。请记住，打包指令正在执行 SIMD 操作。

```
movsd   xmm0, QWORD PTR [r14+r13*8]    ;14.31
movsd   xmm0, QWORD PTR [r8]           ;14.10
movhpd  xmm0, QWORD PTR [r8+8]         ;14.10
unpcklpd xmm1, xmm0                    ;14.31
mulpd   xmm1, xmm0                     ;14.31
mulpd   xmm2, QWORD PTR [rdi+r9*8]     ;14.10
movhpd  xmm2, QWORD PTR [r8+di+r9*8]   ;14.10
addpd   xmm2, xmm1                     ;14.10
```

## 手动 CPU 调度：编写您自己的 CPU 特定代码

偶尔，开发者希望编写可以手动调度的自己的 CPU 特定代码。Intel 编译器提供两个函数来实现此目的：

- __declspec(cpu_dispatch(cpuid, cpuid))
- __declspec(cpu_specific(cpuid))

清单 4-4 给出了一个示例。首先，您应该声明一个空函数（第 3 行和第 4 行），其中必须列出 __declspec 语句中要使用的所有不同 CPUID。表 4-11 显示了有效的 CPUID。

## 表 4-11：手动调度的 CPUID 参数

| 参数 | 架构 |
| :--- | :--- |
| core_2nd_gen_avx | Intel AVX |
| core_aes_pclmulqdq | AES |
| core_i7_sse4_2 | SSE4.2 |
| atom | Intel Atom 处理器 |
| core_2_duo_sse4_1 | SSE4.1 |
| core_2_duo_sse3 | SSE3 |
| pentium_4_sse3 | SSE3 |
| pentium_4 | Pentium 4 |
| pentium_m | Pentium M |
| pentium_iii | Pentium III |
| generic | 其他 IA-32 或 Intel 64（Intel 和非 Intel） |

空函数列表中声明的每个 CPUID 都需要有自己的 CPU 特定函数，如第 7 行和第 10 行所示。如果函数具有返回类型而不是 void 函数，代码也可以工作。请注意，除了 generic 之外，所有 CPUID 都是 Intel 特定的。

```
LISTING 4-4: Example of manual dispatching

1: #include <stdio.h>
2: // need to create specific function versions
3: __declspec(cpu_dispatch(generic, future_cpu_16))
4: void dispatch_func();
5:
6: __declspec(cpu_specific(generic))
7: void dispatch_func() { printf("Generic \n"); }
8:
9: __declspec(cpu_specific(future_cpu_16))
10: void dispatch_func() { printf("AVX\n"); }
11:
12: int main()
13: {
14:    dispatch_func();
15:    return 0;
16: }
```

## 源代码

清单 4-5 包含本章中使用的示例应用程序的源代码。代码的编写方式使得本章中使用的不同编译器优化“产生影响”。如前所述，该代码不是编写优秀优化代码的示例；事实上，部分代码相当刻意和人为。

## 清单 4-5：示例应用程序
chapter4.c

```c
// Example Chapter 4 example program
// include <stdio.h>
// include <stdlib.h>
// include "chapter4.h"

void MatrixMul(double a[N][N], double b[N][N], double c[N][N])
{
    int i,j,k;
    for (i=0; i<N; i++) {
        for (j=0; j<N; j++) {
            for (k=0; k<N; k++) {
                c[i][j] += a[i][k] * b[k][j];
            }
        }
    }
}

// *********************************************************************
int main(int argc, char * argv[] )
{
    int i,j,k,l,m;
    long int sum;
    double ret, total;
    int denominator = 2;
    double starttime, elapsedtime;
    double *a,*b,*c;

// ----------------------------------------------------------------
    m = 2;

    if(argc == 2)
        denominator = atoi(argv[1]);

    // allocate memory for the matrices
    a = (double *)malloc(sizeof (double) * N * N);
    if(!a) { printf("malloc a failed!\n"); exit(999); }

    b = (double *)malloc(sizeof (double) * N * N);
    if(!b) { printf("malloc b failed!\n"); exit(999); }

    c = (double *)malloc(sizeof (double) * N * N);
    if(!c) { printf("malloc c failed!\n"); exit(999); }

    // repeat experiment six times
    for (l=0; l<6; l++) {
        // get starting time
        starttime = wtime();

        // initialize matrix a

```




```c
sum = Work(total,a);
// initialize matrix b;
for (i = 0; i < N; i++) {
    for (j=0; j<N; j++) {
        for (k=0;k<DENOM_LOOP;k++) {
            sum += m/denominator;
        }
        b[N*i + j] = sum;
    }
}
// do the matrix multiply
MatrixMul( (double (*)[N])a, (double (*)[N])b, (double (*)[N])c);
// get ending and use it to determine elapsed time
elapsedtime = wtime() - starttime;
// report elapsed time
printf("Time Elapsed %03f Secs Total=%lf\n Check Sum = %ld\n",
    elapsedtime, total, sum );
// return a value from matrix c
// just here to make sure matrix calc doesn't get optimized away.
return (int)c[100];
}
//**************************************************************
```

work.c

### 清单 4-5（续）

```c
#include "chapter4.h"
#include <math.h>
long int Work(double *total,double a[])
{
    long int i,j,sum;
    double sumx, sumy;
    sum = 0;
    *total = 0.0;
    for (i=0;i<N;i++) {
        for (j=0;j<N;j++) {
            sum += 1;
            // Calculate first Arithmetic series
            sumx= Series1(j);
            // Calculate second Arithmetic series
            sumy= Series2(j);
            // initialize the array
            if (sumx > 0.0 )*total = *total + 1.0 / sqrt( sumx );
            if ( sumy > 0.0 )*total = *total + 1.0 / sqrt( sumy );
            a[N*i+j] = *total;
        }
    }
    return sum;
}
```

### series.c

```c
extern double AddY( double sumy, int k );

double Series1(int j)
{
  int k;
  double sumx = 0.0;
  for( k=0; k<j; k++ )
    sumx = sumx + (double)k;
  return sumx;
}

double Series2(int j)
{
  int k;
  double sumy = 0.0;
  for( k=j; k>0; k--,sumy++ )
    sumy = AddY(sumy, k);
  return sumy;
}
```

### addy.c

```c
double AddY( double sumy, int k )
{
  sumy = sumy + (double)k -1;
  return sumy;
}
```

### wtime.c

```c
#ifdef _WIN32
#include <windows.h>
double wtime()
{
  LARGE_INTEGER ticks;
  LARGE_INTEGER frequency;
  QueryPerformanceCounter( &ticks );
  QueryPerformanceFrequency( &frequency );
  return (double)(ticks.QuadPart/(double)frequency.QuadPart);
}
#else
#include <sys/time.h>
#include <sys/resource.h>
double wtime()
{
    struct timeval time;
    struct timezone zone;
    gettimeofday(&time, &zone);
    return time.tv_sec + time.tv_usec*1e-6;
}
#endif
```

### chapter4.h

```c
#pragma once
#define N 400
#define DENOM_LOOP 1000
// prototypes
double wtime();
long int Work(double *total,double a[]);
double Series1(int j);
double Series2(int j);
double Series3(double sum, int k);
double ADD(double sumy, int k);
```

代码片段 Chapter4-V5\chapter4.c, work.c, series.c, addy.c, wtime.c, 和 chapter4.h

清单 4-6 是用于构建应用程序的 makefile。如果您使用的是 Linux，则需要注释掉文件的前三行（设置 CC、DEL 和 OBJ 的位置），并取消注释其下方的等效行。

![](img/6cf231bd95f5ddb5207149d4a602ff55_162_0.png)

### 清单 4-6：makefile

```makefile
## TODO: EDIT next set of lines according to OS
## WINDOWS OS specific vars.
CC=icl
DEL=del
OBJ=obj

## LINUX SPECIFIC, uncomment these for LINUX
# CC=icc
# DEL=rm -rf
# OBJ=o

## --------------------------------- DO NOT EDIT BELOW THIS LINE ---------------------------------
LD=$(CC)
CFLAGS =
LFLAGS =

OBJS = addy.$(OBJ) chapter4.$(OBJ) series.$(OBJ) work.$(OBJ) wtime.$(OBJ)
TARGET = main
.c.$(OBJ):
	$(CC) -c $(CFLAGS) $<
```

### 清单 4-6（续）

```makefile
$(TARGET).exe:$(OBJS) chapter4.h Makefile
	$(LD) $(LDFLAGS) $(OBJS) $(LIBS) -o $@

clean:
	$(DEL) $(OBJS)
	$(DEL) $(TARGET).exe

reallyclean:
	$(DEL) *.OBJS
	$(DEL) *.exe
	$(DEL) *.pdb
	$(DEL) *.idb
	$(DEL) *.exp
	$(DEL) *.ilk
	$(DEL) *.lock
	$(DEL) *.asm
	$(DEL) *.s
```

代码片段 Chapter4-6\Makefile

## 摘要

您应将本章中的七个优化步骤作为所有优化工作的起点。大多数优化只需添加一个额外的编译器选项即可启用。虽然优化开关似乎没有区别，但您可以使用编译器的报告功能来帮助您了解可能阻止编译器做得更好的因素。

在所有可用的优化选项中，自动矢量化是开发者中最受欢迎的选项之一。当您将此功能与可进行的一些手动代码调优相结合时，您可能会获得惊人的结果。

使用 Intel 编译器的不同优化选项可以带来巨大的性能改进。本章表明，不应仅接受出厂默认设置非常重要。本章中采取的步骤是进一步优化工作的基础。

下一章将探讨如何编写安全代码——即不易受到黑客攻击和恶意攻击的代码。

## 5

## 编写安全代码

### 本章内容？

- 运行静态安全分析
- 跟踪项目生命周期中安全问题的状态
- 了解可能使代码易受攻击的编程实践

许多安全威胁利用 C 或 C++ 程序中引入的弱点。弱类型检查以及能够直接访问内存和硬件的程序编写能力，使得编写不安全的程序变得容易。大多数攻击分为以下两类之一：

- 会使应用程序崩溃或压垮应用程序的威胁
- 通过插入外来代码劫持代码路径的威胁

Intel 编译器的静态安全分析可检测许多此类代码弱点，并在 Intel Inspector XE 中显示结果。以下类别中检测到 250 多种不同的错误：

- 缓冲区溢出和边界违规
- 未初始化的变量和对象
- 内存泄漏
- 指针和动态分配内存的不正确用法
- 未经检查的输入的危险用法
- 算术溢出和除以零

- 死代码或冗余代码
- 字符串、内存和格式化库例程的误用
- 不同程序单元中对象声明不一致
- OpenMP 和 Intel Cilk Plus 的不正确用法
- 容易出错的 C++ 和 Fortran 语言用法

本章讨论如何使用 Intel Parallel Studio XE 对代码执行静态安全分析。静态安全分析的主要目标是加固应用程序以抵御安全攻击，但它也有助于检测某些编程错误。

### 简单安全缺陷示例

清单 5-1 包含可能被用于攻击的安全错误。攻击者可以利用未经检查的用户输入来创建缓冲区溢出。

### 清单 5-1：包含多个安全错误的程序

```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

// user functions
int NotePad() { printf(" USER: here we launch notepad\n\n"); return 0; }
int Exit() { exit(0); }

// system functions
int Dir() { printf(" SYSTEM: here we launch dir\n\n"); return 0; }
int Delete() { printf(" SYSTEM: here we launch Del\n\n"); return 0; }
int ReturnToMain() { return -1; }

int SystemMenu();
int MainMenu();

int (*user_table[])() = (NotePad, SystemMenu, Exit);
int (*system_table[])(void) = (Dir, Delete, ReturnToMain);

int SystemMenu()
{
    char password[20];
    int id;
    int ret = 0;
    printf("System Menu\n");
    printf("Enter the Password before continuing!...\n");
    scanf("%s", password);
    if (strcmp(password, "PASSWORD") == 0)
    {
        while (ret != -1)
        {
            printf("Enter a number:\n");
            printf("1: dir\n");
            printf("2: delete everything\n");
            printf("3: back to main menu\n");
            scanf("%d",&id);
            ret = system_table[id-1]();
        }
    }
    else
    {
        printf("Invalid Password!\n");
        return 0;
    }
    return 0;
}
int MainMenu()
{
    int id;
    printf("What would you like to do?\n");
    printf("1: run Notepad\n");
    printf("2: go to system menu\n");
    printf("3: quit\n");
    scanf("%d",&id);
    return user_table[id-1]();
}
int main ()
{
    int ret = 0;
    while ( ret != -1)
        ret = MainMenu();
    return ret;
}
```

该程序包含两个菜单：用户菜单和系统菜单。当程序首次启动时，MainMenu() 函数为用户提供三个选择：

您想做什么？
输入一个数字：
1: 运行记事本
2: 转到系统菜单
3: 退出

用户输入使用 scanf() 捕获，结果存储在 id 中。id 的值（减 1）用作数组 user_table 的索引，该数组是函数指针数组。

选择 1 将调用 NotePad 函数，选择 2 会导致 SystemMenu() 函数显示系统菜单；选择 3 通过 Exit() 函数退出程序。





SystemMenu() 函数的工作方式与 MainMenu() 类似，使用数组 system_table 跳转到 Dir()、Delete() 和 ReturnToMain() 函数。在启动系统菜单之前，系统会提示用户输入密码 (PASSWORD)。如果密码错误，将显示一条消息，并将控制权返回到 MainMenu() 调用函数，该函数又会向 main() 中的 while 循环返回零。

从用户菜单中选择 2 将显示受密码控制的系统菜单。输入正确密码后，菜单如下所示：

```
System Menu
Enter the password before continuing!...
PASSWORD
Enter a number:
1: dir
2: delete everything
3: back to main menu
```

## 了解静态安全分析

很难预测攻击者将如何攻击程序。攻击者狡猾且阴险，会利用代码中的任何弱点。编写一系列运行时测试或调试应用程序无法帮助发现许多弱点。最多，使用此类方法，您只能测试实际执行的内容，而某些类型的威胁无法进行测试。

静态安全分析与标准调试不同，因为它在不执行代码的情况下分析代码。会检查每条可能的代码路径，包括您的任何测试都从未执行过的路径。

对清单 5-1 运行静态安全分析会报告以下错误消息。该问题可能被用作安全攻击的载体。

- main.c(28): 错误 #12329 — 在格式说明符中指定字段宽度，以避免在调用 scanf 时对参数 2 发生缓冲区溢出。
- main.c(38): 错误 #12305 — 从对外部函数的调用中接收未经验证的值（位于 file:main.c line:37），该值可用于 system_table 的索引表达式。
- main.c(59): 错误 #12305 — 从对外部函数的调用中接收未经验证的值（位于 file:main.c line:58），该值可用于 user_table 的索引表达式。

有人可能会按以下方式攻击代码：

- 通过使用无效用户输入绕过系统菜单密码 — 如果在用户菜单中输入大于 3 的数字，将执行系统菜单中的函数。甚至不会要求输入密码！

```
What would you like to do?
Enter a number:
1: run Notepad
2: go to system menu
3: quit
5
SYSTEM: here we would launch Del
```

之所以会发生这种情况，是因为数组 user_table 和 system_table 在内存中相邻。user_table 数组有三个条目。使用索引 4 意味着将从数组末尾之外的内存构造一个函数指针，读取 system_table 数组中的第一个条目。

- 通过使用无效用户或系统输入导致程序崩溃或执行随机代码 — 如果为菜单选择输入一个非常大的数字，程序将开始执行不来自这两个数组的地址上的代码。如果运气好，代码将是无害的或仅导致崩溃。在最坏的情况下，您可能会开始执行某些有效且危险的代码。

- 通过传入一个非常长的密码导致应用程序崩溃 — 变量 password 可以容纳 20 个字符。以下示例使用一个长得多的密码。调用 scanf 时，额外的字符会损坏堆栈，导致程序崩溃。

```
What would you like to do?
Enter a number:
1: run Notepad
2: go to system menu
3: quit
2
System Menu
Enter the Password before continuing!...
A_VERY_LONG_PASSWORD
Invalid Password!
. . . (program crashes after this)
```

## 假阳性

静态安全分析报告的并非所有威胁都是真正的问题——这些被称为假阳性。

在以下代码中，静态安全分析器不够智能，无法知道第一个 if 语句的 false 部分和第二个 if 语句的 true 部分永远不会同时执行：

```
int y;
if ((x & 1) == 0) {
    y = 0;
}
if (x == ((x >> 1) << 1)) {
    z = y; // is y always zero here, or can it be uninitialized?
}
```

第一个 if 语句检查变量 x 中的位 0 是否设置为 1。如果不是，y 将被初始化为零。

第二个 if 语句将变量 x 与 y 的值进行比较，y 的值先向右移一位，再向左移一位。这种移位的效果是清除最低位。

因此，如果 x 的值为 0，第一个测试将求值为 true，y 将被初始化为 0；第二个测试也将求值为 true，并将执行行 z = y。

如果 x 的值为 1，第一个和第二个测试都将求值为 false，因此代码 y=0 和 z=0 不会被执行。

尽管如此，分析仍会报告"可能的未初始化变量"，这是一个假阳性。

## 静态安全分析工作流

使用静态安全分析结果时的核心活动是调查报告的潜在安全问题，并决定是否需要修复。您将调查结果作为附加到诊断的状态信息进行记录。通常，您会将真实错误标记为"Confirmed"，将假阳性标记为"Not a problem"。您应在通常使用的任何错误跟踪系统中记录确认的问题，以便日后更正。

静态安全分析针对整个程序进行工作。这意味着程序中的每个文件都会一起分析。由于运行整个程序分析需要花费时间，每次修复问题后都运行分析并不是一种实用的方法，除非程序很小。相反，最好定期运行静态安全分析。

## 执行静态安全分析

Intel 编译器以特殊模式运行以执行静态安全分析。在此模式下，编译器跳过生成任何指令（参见图 5-1）。编译器首先处理源文件，生成一组包含分析信息的伪目标文件。在链接时，这些伪目标模块被合并并执行分析。在此最终分析步骤中，将检测跨越函数和文件边界的错误。结果以 XML 格式存储，可以由 Inspector XE 查看和操作。在 Inspector XE 中查看结果时，其引擎（图中由 `inspxe` 表示）会更新新结果的状态。

![](img/6cf231bd95f5ddb5207149d4a602ff55_169_0.png)

图 5-1：静态安全分析的工作原理

如果希望库的源代码成为分析的一部分，必须先对库源代码执行分析，并从生成的伪目标模块构建库。例如，在图 5-1 中，lib-a 的内容将完全参与错误分析，但 lib-b（可能是第三方库或其他未分析源代码的库）将不参与。

可以使用 Inspector XE 的 GUI 版本或命令行版本来查看或管理结果。

使用 Inspector XE 调查结果时，通过向诊断分配状态信息来记录您的结论。您可以将问题标记为 Confirmed，表示它是需要修复的真实问题，或标记为 Not a problem，表示诊断中描述的问题不需要修复。当新结果首次加载到 Inspector XE 中时，此状态信息会自动从先前的结果中继承。

加载新结果时，Inspector XE 会在旧结果和新结果之间构建一一对应的问题映射。对应引擎非常智能，能够匹配旧结果和新结果之间的问题，即使源代码已被移动。得益于对应引擎，随着代码的增长和变化，您不必重新调查旧问题。

执行静态安全分析的步骤如下：

### 如果在 Visual Studio 内构建

- 1. 选择要分析的项目或解决方案。
- 2. 调用生成菜单中名为"为 Intel 静态安全分析生成解决方案"的菜单项。

首次执行此操作时，将创建一个名为 Intel_SSA 的新生成配置。分析会话随后通过生成此配置来开始。

### 如果不使用 Visual Studio

- 1. 创建专门用于分析的新生成配置。这应基于调试生成。
- 2. 调整新配置的设置，添加启用静态安全分析的编译器和链接器选项（参见表 5-1）。

### 表 5-1：启用静态安全分析的选项

| 选项 | 说明 |
|---|---|
| /Qdiag-enable:sc([1|2|3]) (linux -diag-enable:sc ..) | 启用静态安全分析。数字指定报告的诊断严重级别，如下所示：1 — 仅关键错误 2 — 所有错误 3 — 所有错误和警告 |
| /Qdiag-enable:sc-include (linux -diag-enable:sc-include) | 分析包含文件以及源文件。默认情况下，不报告包含文件中的明显错误。 |





- 构建项目的 Intel_SSA 配置。这将导致分析运行。

可以使用 Inspector XE 的 GUI 版本查看结果，命令为 inspxe-gui -directory where result is。如果分析是从 Visual Studio 运行的，Inspector XE 将自动启动。图 5-2 显示了摘要屏幕。

![](img/6cf231bd95f5ddb5207149d4a602ff55_171_0.png)

图 5-2：摘要屏幕

## 分析结果的调查

获得问题列表后，下一步是调查每个问题并分配状态：

- 选择一个问题并进行调查。检查与问题关联的源位置。当你理解了问题的影响后，相应地更改其状态。你应该使用正常的错误跟踪流程来处理已确认的问题。你可以通过上下文菜单操作状态（参见图 5-3）。要显示菜单，请突出显示一条消息并单击鼠标右键。下一节将更详细地描述每个状态的意义。

- 继续处理问题（即重复步骤 1）。你可以使用筛选器来减少显示的错误数量，或专注于特定类型的问题。可以根据 Severity、Problem、Source、State、Category 等筛选入或筛选出问题（参见图 5-4）。一个特别有用的选择是筛选到“未调查”的问题，这样在你调查过问题后，问题就会消失。

图 5-4 的左侧部分显示未应用任何筛选器的视图，右侧部分显示按源文件筛选的内容。摘要窗口中显示的问题集会相应减少。

![](img/6cf231bd95f5ddb5207149d4a602ff55_172_0.png)

图 5-3：更改问题的状态

![](img/6cf231bd95f5ddb5207149d4a602ff55_172_1.png)

图 5-4：一键筛选器

- 如果你不理解问题的含义，请使用上下文菜单阅读说明（参见图 5-5 和 5-6）。

- 到了某个时候，你会想要停止分析结果，开始修改应用程序源代码以修复发现的问题（或分析较新的源代码版本）。返回步骤 3 并分析更新后的源代码。

- 重新执行你刚刚完成的所有步骤，从上一节“进行静态安全分析”的步骤 3 开始，直到没有剩余问题需要调查。

![](img/6cf231bd95f5ddb5207149d4a602ff55_173_0.png)

图 5-5：从上下文菜单中选择“解释问题”

### 参数数量不匹配

调用时实际参数的数量与形式参数的数量不匹配。

当运行时约定规定由被调用者将参数弹出堆栈时（这通常是情况），此错误可能导致堆栈损坏。

请注意，当调用类型为子程序的 FORTRAN 虚拟参数时，也可能发生同一种错误。也就是说，通过虚拟参数调用的子程序可能会出现与直接调用中可能发生的相同问题。这种错误可能难以诊断，因为错误可能在子程序使用错误参数之前不会显现出来。在这种情况下，会有一个额外的观察结果，用于标识传递子程序参数的调用位置。

| ID | 观察 | 描述 |
|---|---|---|
| 1 | 调用位置 | 传递的实际参数 |
| 2 | 定义 | 函数的定义 |

### 示例：

```
file1.c:
extern int f(int x, int y); // incorrect declaration
int main(int argc, char *argv[])
{
    return (f1, argc)); // bad call site passes two actual arguments
}
```

```
file2.c:
// definition shows one formal parameter
int f(int a)
{
    return a;
}
```

版权所有 © 2011，Intel Corporation。保留所有权利。

图 5-6：示例说明

你可以在活动 5-1 中亲自尝试这些步骤。

### 使用问题状态

问题将处于六种状态之一（参见图 5-7）。

典型的工作流程如下：

- 该工具将初始状态设置为 New
- 你决定：是否需要修复？
- 否：将状态设置为 Not a problem
- 是：将状态设置为 Confirmed
- 当你修复一个 Confirmed 问题时，将状态设置为 Fixed
- 如果工具再次看到 New 问题，状态 = Not fixed
- 这意味着它仍未调查，只是不再是新问题。
- 如果工具再次看到 Fixed 问题，状态 = Regression
- 这意味着你的修复没有起作用。
- 每个问题要么是已调查，要么是未调查。
- 你永远不会遇到没有问题的情况。例如，总会有你标记为 Not a problem 的误报。
- 目标是让所有问题都处于 Investigated 状态。
- 在 Inspector XE 中查看结果时，最好筛选结果，使仅显示 Not investigated 的问题。

![](img/6cf231bd95f5ddb5207149d4a602ff55_174_0.png)

图 5-7：跟踪调查状态

表 5-2 描述了每个状态。

### 表 5-2：问题状态

| 状态 | 描述 | 分类 |
|---|---|---|
| New | 新问题。此状态由分析工具设置，而非用户。 | 未调查 |
| Not fixed | 来自之前分析的问题，可以是 New 或 Not fixed。此状态由分析工具设置，而非用户。 | 未调查 |
| Not a problem | 问题并非真正的问题（例如，可能是误报）。此状态由用户设置。 | 已调查 |
| Fixed | 问题已修复。此状态由用户设置。 | 已调查 |
| Confirmed | 问题已被确认为问题。此状态由用户设置。 | 已调查 |
| Regression | 之前标记为 Fixed 的问题仍然存在。此状态由分析工具设置，而非用户。 | 未调查 |

### 活动 5-1：运行静态安全分析

在此活动中，你可以从 Visual Studio 内部或命令行运行静态安全分析会话。命令行版本可以在 Windows 或 Linux 上运行。

选择要使用的环境，然后跳转到相应部分：

- 对于 Visual Studio IDE，从步骤 1 开始。
- 对于命令提示符，从步骤 9 开始。

### 创建项目 (Visual Studio)

首先执行以下步骤：

- 打开 Visual Studio。
- 创建一个新的控制台应用程序。
- 确保项目为空且不使用预编译标头（仅为作者的个人偏好）。
- 将两个新文件 main.c 和 test.c 添加到项目中。
- 将清单 5-2 和 5-3（章末）中的源代码复制到这两个空文件中。

### 创建专用生成并运行分析 (Visual Studio)

执行静态安全分析时，你应始终创建专门用于分析活动的特定生成配置。这将使伪对象与常规生成对象分开。

- 突出显示项目并选择“生成” > “为 Intel 静态安全分析生成解决方案”。

随即出现的对话框请求权限以准备项目，以便 Intel 编译器可以生成配置。请注意，如果你使用的是 Visual Studio 2010，此对话框不会出现。

- 单击“准备项目并继续”按钮。

随即出现的对话框显示将用于静态安全分析的设置，并提供创建生成配置。接受默认设置。

- 选择“为 SSA 创建配置并生成”按钮。

将创建并生成名为 Intel_SSA 的配置文件。分析完成后，Inspector XE 将自动打开结果分析。

Visual Studio 用户现在应跳转到步骤 14 以继续活动。

### 创建项目 (命令提示符)

首先执行以下步骤：

- 将清单 5-2 和清单 5-3 的内容复制到单独的源文件中。
- 从清单 5-4 复制 Makefile。如果你使用的是 Linux，则需要注释掉 Makefile 开头的 Windows 特定变量并取消注释 Linux 变量。
- 打开命令提示符或 shell：
  - 在 Windows 上，打开 Intel 编译器命令提示符。命令提示符的路径将类似于以下内容。（确切的名称和菜单项会因你安装的 Parallel Studio 和 Visual Studio 版本而异。）

```
Start ➤ All Programs ➤ Intel Parallel Studio XE 2011 ➤ Command Prompt ➤ Intel®64 Visual Studio Mode
```

  - 在 Linux 上，确保已 source 编译器变量：

```
$ source /opt/intel/bin/compilervars.sh intel64
```

如果你运行的是 32 位操作系统，则传递给 compilervars.sh 文件的参数应为 ia32。

### 创建专用生成并运行分析 (命令提示符)

执行静态安全分析时，你应始终创建专门用于分析活动的特定生成配置。这将使伪对象与常规生成对象分开。





- 12. 构建启用静态安全分析的应用程序：
  - Linux
    - make clean
    - make CFLAGS="-diag-enable sc3" LFLAGS="-diag-enable sc3"
  - Windows
    - nmake clean
    - nmake CFLAGS=/Qdiag-enable:sc3 LFLAGS=/Qdiag-enable:sc3

结果将放置在当前工作目录中名为 `r000sc` 的文件夹中。

- 13. 启动 Inspector 的 GUI 版本以查看结果：

  inspxe-gui r000sc

请记住，每次运行分析会话时，编译器都会生成一个名为 `rxxxsc` 的文件夹用于存放结果，并且每次分析都会递增名称中的 `xxx` 部分。如果你运行过多次分析，则使用的文件夹名称会有所不同。

## 修复错误

- 14. 针对每个报告的问题：
  - a. 判断错误是否真实，而非误报。
  - b. 将任何误报标记为 Not a problem。
  - c. 将确认为错误的问题标记为 Confirmed。

- 15. 设置筛选器，仅显示状态为 Confirmed 的问题。

- 16. 针对每个 Confirmed 问题：
  - a. 在源代码中实现解决方案。
  - b. 将每个诊断标记为 Fixed。

- 17. 使用步骤 6（Visual Studio）或步骤 12（命令提示符）再次运行分析。

- 18. 像以前一样查看新结果。这次结果文件夹将是 `r0001sc`：

  inspxe-gui r000sc

  这次你修复的问题不应出现。如果任何修复未能修复问题，这些诊断将以 Regression 状态出现。

## 活动 5-1 总结

在此次活动中，你将运行两次静态安全分析——第一次用于发现任何问题，第二次用于确认问题已被修复。在两次运行之间，你会在调查和修复每个问题的过程中修改其状态。

你本可以在每次修复后运行分析，但更好的方法是先调查若干问题，修复这些问题，然后再重新运行分析。

尽管示例代码中的编程错误相当琐碎且明显，但在实际程序中，这类错误很容易被忽略并成为安全风险。

有些错误是真正的编程错误，而另一些从编程角度来看是正确的。这两类错误都会带来安全风险。

## 面向 Visual Studio 用户的说明

你还可以通过修改 Intel® SSA 配置的属性来更改静态安全分析的选项。为此，可以使用以下属性页：

- C/C++ > 诊断 > 静态安全分析级别
- C/C++ > 诊断 > 分析包含文件
- C/C++ > 诊断 > 分析结果容器（默认位置是项目根目录中的 My Inspector XE Results-<产品名称> 目录。）

## 生成规范

进行静态安全分析的推荐第一步是创建一个仅用于分析的新生成配置。如果你不在 Visual Studio 下生成，且生成环境使得创建新生成配置变得困难，则可以创建一个生成规范文件。

生成规范文件包含执行静态安全分析生成所需的所有命令，并可以从命令行实用程序启动。

可以通过两种方式创建生成规范文件：注入和包装。这两种方法都由随 Intel 编译器提供的实用程序支持。

使用注入时，实用程序 inspxe-inject 会启动你的常规生成，并捕获编译、管理器或链接步骤的历史记录。此信息存储在生成规范文件中。

包装涉及在生成脚本中的每个编译、管理器或链接步骤周围手动插入对实用程序 inspxe-wrap 的调用。当你运行经插桩的生成脚本时，wrap 实用程序会执行被包装的命令，然后将它们添加到生成规范文件中。

## 通过注入创建生成规范文件

inspxe-inject 实用程序会自动识别 Intel C++ 编译器、Intel Fortran 编译器、Microsoft C 编译器和 GNU GCC 编译器。图 5-8 显示了注入的工作原理。

inspxe-inject 实用程序会启动一个生成。每次调用编译器、链接器或管理器都会记录在生成规范文件中。

创建生成规范文件后，可以使用它来运行分析。通过调用实用程序 inspxe-runc 来启动分析。这会重播生成规范文件中的每个操作，但使用 Intel 编译器并添加选项以启用静态安全分析。这样做的好处是，你的主生成可以使用另一个编译器（例如 GCC），但 Intel 编译器仍将用于执行静态安全分析。结果将放置在命令行指定的文件夹中（本示例为 test1）。

![](img/6cf231bd95f5ddb5207149d4a602ff55_179_0.png)

你可以从 Inspector XE 的 GUI 版本查看结果，也可以从 Inspector XE 的命令行版本查询结果。当结果首次加载到 Inspector XE 时，每个发现的问题都会被赋予一个状态。

以下是对 inspxe-inject 实用程序的示例调用。-- 之后的所有选项都是生成命令。在此示例中，调用 make 来执行生成：

```
inspxe-inject -save-spec myfile.spec -- make
```

创建规范文件后，使用 inspxe-runc 启动分析：

```
inspxe-runc -spec-file myfile.spec -r test1
```

## 实用程序选项

表 5-3 显示了与 inspxe-inject 实用程序一起可用的命令行选项。

| 选项 | 说明 |
|---|---|
| -?, -h, -help | 显示简要工具描述和用法 |
| -V, -version | 显示版本信息 |
| -option-file=<string> | 指定包含工具选项列表的文件 |
| -tmp-dir=<string> | 使用指定目录存储临时文件 |
| --log-dir=<string> | 使用指定目录存储日志文件 |
| -v, -verbose | 打印其他信息 |
| -q, -quiet | 抑制非必要消息 |
| --save-spec=<string> | 指定用于存储生成规范的文件 |

## 结果的目录结构

图 5-9 显示了结果的存储方式。每次运行分析会话时，编译器都会生成一个名为 `rxxxxsc` 的文件夹用于存放结果，并且每次分析都会递增名称中的 `xxx` 部分。

![](img/6cf231bd95f5ddb5207149d4a602ff55_180_0.png)

图 5-9：结果的目录结构

无论在 Windows 还是 Linux 上运行，文件夹结构都相同，以便在 Linux 机器上生成的结果可以在 Windows 平台上读取，反之亦然。

当你将新结果集加载到 Inspector XE 时，Inspector 会查看之前的结果集，并为当前集中发现的所有问题分配一个状态。最高级目录（test3）由用户定义；My Inspector XE Results 文件夹由 inspxe-runc 实用程序定义，它将可执行文件的名称（main.exe）添加到文件夹名中。

## 活动 5-2：使用生成配置

在此次活动中，你将使用 inspxe-inject 实用程序创建一个生成配置文件。此次活动旨在从命令提示符或 shell 运行。

## 生成程序

开始：

- 1. 将清单 5-2 到 5-4（来自章节末尾）复制到一个新目录中。
- 2. 调用 make 以确保程序生成成功
  - Linux
    - make clean
    - make
  - Windows

    ```
    nmake clean
    nmake
    ```

- 3. 运行程序。尽管代码生成正常，但由于编程错误，程序在运行时很可能会中止。

在 Linux 上，你的运行时错误消息可能如下所示：

```
[sblairch@localhost hsa]$ ./main
Start of application
*** glibc detected *** ./main: double free or corruption (top):
0x0000000007078010 ***
```

在 Windows 上，应用程序将运行异常长的时间。

## 使用注入创建生成规范

执行以下操作：

- 4. 清理生成并使用 inspxe-inject 实用程序调用 make 文件：
  - Linux

    ```
    make clean
    inspxe-inject -save-spec myspec01.spec -v -- make
    ```

  - Windows

    ```
    nmake clean
    inspxe-inject -save-spec myspec01.spec -v -- nmake
    ```

添加 -v（详细）选项，以便你可以查看正在执行哪些操作。

- 5. 使用文本编辑器打开规范文件 myspec01.spec，看看是否能理解其内容。

- 6. 使用规范文件运行静态安全分析：

  ```
  inspxe-runc -spec-file myspec01.spec -r test1
  ```

该实用程序将报告结果的存储位置。你应复制此位置以供下一步使用。

- 7. 在 Inspector XE 的 GUI 版本中打开结果：

  ```
  inspxe-gui "<path to the results folder from step 7>"
  ```

- 8. 探索结果，然后关闭 Inspector XE。





## 其他活动

如果你希望：

- 9. 纠正所有报告的错误。
- 10. 重新运行分析。

## 活动 5-2 总结

你使用注入方法创建了一个构建规范文件。注入方法相当自动，只需要对构建环境进行很少或无需更改。但是，每次项目更改时（例如，添加新源文件时），你都需要重新生成构建规范文件。

偶尔，注入方法可能会捕获执行分析不需要的命令。在首次运行静态安全分析会话时，明智的做法是检查规范文件的内容，以确保其包含预期内容。你可以使用文本编辑器删除文件中不需要的命令。

## 在 QA 环境中使用静态安全分析

一些开发人员和经理使用静态安全分析进行回归测试和指标跟踪，通常在自动化或脚本化环境中。

## 回归测试

回归测试的主要目标是跟踪项目状态，以确保在向应用程序添加代码更改时不会引入新问题。步骤可能如下：

- 1. 分析应用程序（基线）。
- 2. 进行一些源代码更改/更新。
- 3. 重新分析应用程序。这可能是每日构建的一部分。
- 4. 查找出现的新问题。

步骤 1 和 2 由开发人员作为其常规日程的一部分执行；步骤 3 和 4 用于使用 Inspector XE 的命令行版本进行回归测试，可由开发人员或质量保证工程师执行。当发现新错误时，步骤 3（重新分析等）的输出将类似于以下内容：

```
inspxe-cl -user-data-dir -dir "QA1/My Inspector XE Results - main" -report problems \
-filter-include state=New
```

示例输出：

```
Problem PI: New Error: Double free
main.cpp(14): error #12294: memory pointed by "pGlobal" was already deallocated at
(file:main.cpp line:13)
X1: Deallocation site: main.cpp(13): Function main
X2: Deallocation site: main.cpp(14): Function main: Variable Name pGlobal
```

该命令假设来自先前分析的一组结果已经可用。结果的位置会随每次分析而更改，并采用 `rxxxse` 形式，其中 `xxx` 是每次运行分析时递增的数字。`-user-data-dir` 开关将最高编号（最新）结果作为输入选择。

你可以通过过滤报告来检测新问题，以便仅报告状态为“新”的问题。然后可以轻松地将结果发送给最近更改的作者。

## 指标跟踪

项目经理可以使用指标来跟踪团队在调查分析结果方面的进度。例如，你可以跟踪一段时间内已调查或修复的问题百分比。

- 1. 开发人员使用 GUI 分析代码，在调查过程中更改检测到的问题的状态（类似于活动 5-1）。
- 2. 开发人员进行源代码更改。
- 3. 开发人员重复步骤 1 和 2。
- 4. 项目经理以比开发人员低的频率运行 Inspector XE 的命令行版本以捕获状态。
- 5. 一段时间后，经理重复步骤 4 并记录状态。他可能会使用已调查问题与未调查问题的比率作为“已调查百分比”指标。

你可以使用以下命令查找每个问题的状态：

```
inspxe-cl -r "*DEV/My Inspector XE Results - main/r001se" -report status
```

结果可能如下所示：

```
196 problem(s) found
2 Investigated
194 Not investigated
Breakdown by state:
1 Confirmed
1 Fixed
194 New
```

你可以使用 Perl 脚本或 Shell 脚本来解析结果。

活动 5-3 介绍了如何在回归测试和指标跟踪中使用静态安全分析的示例。

## 活动 5-3：回归测试

在此活动中，你将从命令行运行静态安全分析会话并跟踪结果。此活动对那些希望将静态安全分析纳入其 QA 或回归测试的人特别有用，在这些测试中，半自动化、批量驱动的测试是常态。

## 构建程序并运行分析

如果你尚未执行：

- 1. 执行活动 5-2。

- 2. 运行 Inspector 的命令行版本，请求错误报告：

```
> Linux
inspxe-cl -r "test1/My Inspector XE Results - main/r000sc"
-report problems -filter-include state=New
```

```
> Windows
inspxe-cl -r "test1/My Inspector XE Results - main\r000sc"
-report problems -filter-include state=New
```

## 隐式更改状态

- 3. 重新运行规范文件：

```
inspxe-runsc -spec-file myspec03.spec -r test3
```

这应导致所有新文件变为“未修复”。

- 4. 再次查看结果：

```
> Linux
inspxe-cl -r "test1/My Inspector XE Results - main/r001sc"
-report problems -filter-include state=New
```

```
> Windows
inspxe-cl -r "test1/My Inspector XE Results - main\r001sc"
-report problems -filter-include state=New
```

不应报告新问题。

## 添加新错误

- 5. 编辑 test.c 文件以引入新错误：

```
void test (int num)
{
    int i;
    pBuff[0] = num/i;
}
```

- 6. 清理应用程序，然后运行规范文件（Windows 用户使用 nmake）：
  make clean
  inspxe-runsc -spec-file myspec03.spec -r test3

- 7. 运行 Inspector 的命令行版本，请求检测到的问题报告：
  inspxe-cl -r 'test1/My Inspector XE Results - main/r002sc' \
  -report problems -filter-include state=New

你现在将看到“新”问题和“未修复”问题的混合。

## 活动 5-3 总结

所进行的分析是从命令行运行的，结果经过过滤，因此仅报告新问题。每次将一组结果加载到 Inspector XE 时，问题都会被分配一个状态。在第一次分析中，所有问题都被报告为新问题。当分析重新运行并重新加载到 Inspector XE 时，先前发现的问题的状态已更改为“未修复”。在回归测试中，感兴趣的是“新”问题。

## 源代码

在动手活动中使用了两个文件，main.c 和 test.c。每个源文件都有一些愚蠢且明显的错误。清单 5-4 中的 Makefile 用于活动 5-2 和活动 5-3。

## 清单 5-2：main.c

```
#include <stdio.h>
#include <stdlib.h>
extern test();
char *pBuff;
int main()
{
    int not_used;
    printf("Start of application\n");
    pBuff = malloc(100);
    test();
    free (pBuff);
    free (pBuff);
    return (int)pBuff;
}
```

![](img/6cf231bd95f5ddb5207149d4a602ff55_185_0.png)

代码片段 Chapter5\main.c

## 清单 5-3：test.c

```
#include <stdlib.h>
void test(int num);
extern int *pBuff;
void test(int num)
{
    pBuff[0] = num;
}
```

代码片段 Chapter5\test.c

## 清单 5-4：Makefile

```
## TODO: EDIT next set of lines according to OS
## WINDOWS OS specific vars.
CC=icl
DEL=del
OBJ=.obj
# LINUX SPECIFIC, uncomment these for LINUX
# CC=icc
# DEL=rm -Rf
# OBJ=.o
## ------- DO NOT EDIT BELOW THIS LINE -------
CPFLAGS =
LFLAGS =
OBJS = main.$(OBJ) test.$(OBJ)
TARGET = main
.c.$(OBJ) :
    .c.$(CC) -c $(CPFLAGS) $<
$(TARGET).exe:$(OBJS) Makefile
    $(LD) $(LFLAGS) $(OBJS) $(LIBS) -o $@
clean:
    $(DEL) $(OBJS)
    $(DEL) $(TARGET).exe
```

代码片段 Chapter5\Makefile

## 总结

编写安全且不易受到攻击的代码非常重要。通过对源代码执行静态安全分析，你可以识别并修复许多潜在问题。许多漏洞是由常见的编程错误或标准库的误用引起的。将 Intel 编译器与 Inspector XE 结合使用是识别这些漏洞的有效方法。

第 6 章，“Where to Parallelize”，介绍了使代码并行的四步流程中的第一步。本章展示了如何识别适合并行化的代码区域。





## 在哪里进行并行化

### 本章内容

- 使用 Intel 编译器进行热点分析
- 使用自动并行化器进行热点分析
- 使用 Amplifier XE 进行热点分析

并行化的目的是提高应用程序的性能。性能可以通过程序运行所需时间或程序每秒能完成的工作量来衡量。在程序中，应该并行化的是繁忙部分，即 _热点_。热点对程序总运行时间的贡献越大，通过并行化它们获得的性能改进就越好。

热点分析是并行化过程中的重要第一步。本章展示了使用 Parallel Studio XE 在代码中识别热点的三种不同方法。如果不进行热点分析，存在这样一种危险：你最终可能对程序性能几乎没有或完全没有改进。章节“使用自动并行化器进行热点分析”包含一些关于如何帮助自动并行化器更好地完成工作的提示。

### 给 Linux 用户的注意事项

本章大部分内容使用的是编译器选项的 Windows 版本。可以使用选项映射工具查找等效的 Linux 选项。以下示例查找 /Oy- 的 Linux 等效选项：

```
map_opts -tl -lc -opts /Oy-
Intel(R) Compiler parallel mapping tool

mapping Windows options to Linux for C++

'-Oy-' Windows option maps to
continued
--> '-fomit-frame-pointer' option on Linux
--> '-fno-omit-frame-pointer' option on Linux
--> '-fp' option on Linux
```

-t 选项设置目标操作系统，可以是 1（或 linux）或 w（或 windows）。
-l 选项设置语言，可以是 c 或 f（或 fortran）。-opts 选项后的所有文本都被视为应转换的选项。选项映射工具不编译任何代码；它只打印映射后的选项。
要使用选项映射工具，请确保 Intel 编译器在您的路径中。

### 不同的分析方式

您已经熟悉并行化的四个步骤（在第 3 章“面向不耐烦用户的 Parallel Studio XE”中描述）：分析、实现、调试和调优。现在是执行第一个步骤的时候了，即分析代码中的热点。

本书描述了四种进行热点分析的方法，其中前三种在本章中介绍：

- 使用 Intel 编译器的循环分析器及其相关的分析查看器
- 让 Intel 编译器的自动并行化器帮助您找到热点
- 使用 Amplifier XE
- 使用 Advisor 进行调查（在第 10 章“基于 Advisor 的并行设计”中介绍）

每种方法都有其优点，您可能会逐渐喜欢上某一种。您不应该做的是猜测热点在哪里！如果这样做，您可能会浪费精力将代码并行化，而投入的时间几乎或完全没有回报。

### 循环并非并行化的唯一位置

本章中的所有热点示例都使用循环并行性。大多数时候，您会发现将在循环级别实现并行化工作。但是，其他编程结构也适合并行化，例如顺序代码段、递归代码、链表和流水线。这类示例在第 7 章“实现并行性”中进行了探讨。

本章重点介绍循环并行性，但热点分析技术也可用于其他编程模式。

### 示例应用程序

本章末尾清单 6-1 中的代码生成一幅 Mandelbrot 分形的黑白图片。图片存储为 PPM 文件，可以使用任何 PPM 查看器查看。如果没有查看器，可以尝试 IrfanView (www.irfanview.com)。

清单 6-1 分为以下文件：

- main.cpp — 程序的入口点
- mandelbrot.cpp — 计算分形
- mandelbrot.h — 包含若干定义和原型
- ppm.cpp — 将分形打印到 PPM 文件
- wtime.c — 用于测量应用程序运行时间的实用程序

运行示例应用程序时，屏幕上会显示以下简单文本：

```
calculating...
printing.
Time to calc ... 3.707
Time to print ... 7.548
Time (Total) ... 11.25
```

图 6-1 显示了运行应用程序生成并使用 IrfanView 查看的默认 .ppm 文件。

![](img/6cf231bd95f5ddb5207149d4a602ff55_190_0.png)

图 6-1：Mandelbrot 应用程序的输出

表 6-1 显示了使用 Intel 编译器并选用 /O2（优化速度）和 /Qipo（启用过程间优化）选项构建的程序的运行结果。结果是五次运行中的最佳结果，运行在配备 Intel Xeon CPU X5680 @ 3.33 GHz（两个处理器，总共支持 24 个硬件线程）的 Intel Xeon 工作站上。

表 6-1：运行示例应用程序所需时间

| 函数 | 时间 |
|---|---|
| 计算 | 3.433 |
| 打印 | 2.206 |
| 总计 | 5.638 |

### 活动 6-1：构建示例应用程序

在本活动中，您将构建并运行 Mandelbrot 程序。

- 1. 复制清单 6-1 中的源代码，并将每个脚本放在单独的文件中。
- 2. 打开 Intel Parallel Studio XE 命令提示符。
- 3. 使用以下命令构建程序：
  icl /O2 /Qipo wtime.c main.cpp mandelbrot.cpp ppm.cpp -o 6-1.exe
- 4. 运行刚刚创建的程序并记录所需时间。
  6-1.exe
- 5. 使用 PPM 查看器检查生成的 default.ppm 文件。

### 给 Linux 用户的说明

本章的所有活动都可以在 Linux 平台上进行，但需要使用 Linux 编译器 icc 而不是 icl。还需要按照“给 Linux 用户的注意事项”部分中的说明查找等效的 Linux 编译器选项。

### 加载编译器和 Amplifier XE

要使 Parallel Studio XE 工具在 shell 中可用，请加载以下脚本（或将命令添加到 .bash_profile 中）：

```
source /opt/intel/composerxe/bin/compilervars.sh intel64
source /opt/intel/vtune_amplifier_xe/amplxe-vars.sh
source /opt/intel/inspector_xe/inspxe-vars.sh
```

这假设您已将 Parallel Studio XE 安装在默认位置。

### 查看 PPM 文件

您的 Linux 系统应已安装默认 PPM 查看器，例如 gthumb、eog 或 gwenview。

### 使用 Intel 编译器进行热点分析

一个鲜为人知的秘密是，Intel 编译器拥有自己的分析器和查看器。这些与 Amplifier XE 是不同的产品，依赖于编译器对代码进行插桩。

使用分析器和查看器，您可以：

- 分析函数
- 分析循环
- 在独立查看器中查看输出
- 从文本文件读取结果

### 分析步骤

图 6-2 显示了分析应用程序的步骤：

- 1. 使用 `/Qprofile-functions` 和 `/Qprofile-loops` 选项编译源代码。编译器会为每个循环和每个函数添加额外代码进行插桩，以跟踪它们每次被使用时的情况。
- 2. 运行程序。这会为每个分析生成一个文本文件（扩展名为 `.dmp`）和一个 XML 文件。
- 3. 使用命令 `loopprofileviewer` 查看结果，并将其传递给刚刚生成的 XML 文件名。

![](img/6cf231bd95f5ddb5207149d4a602ff55_192_0.png)

图 6-2：使用 Intel 编译器查找热点

如果不想使用分析查看器或 XML，可以从 .dump 文件读取结果。可以通过将 `INTEL_LOOP_PROF_XML_DUMP` 环境变量设置为零来禁用 XML 文件的生成。表 6-2 列出了控制分析的选项。

### 表 6-2：分析选项及其参数

| 选项 | 参数 |
|---|---|
| /Qprofile-functions | 无 |
| /Qprofile-loops:<arg> | 内层、外层、全部 |
| /Qprofile-loops-report:<arg> | 1 或 2（时间，或时间和计数） |

### 内联：我的符号在哪里？

在启用过程间优化 (IPO) 或内联进行热点分析时，有些函数会被内联，在热点分析中不可见。以下是可用于获得更好可见性的三种不同策略：

- 不要使用 IPO。可以使用编译器选项 /Qipo- 禁用它。
- 使用 /Ob0 或 /Ob1 选项禁用内联。
- 使用 /Qopt-report-phase ipso_inl 选项获取内联函数列表，以便手动重建调用树。

请注意，前两个选项可以提高可见性，但可能会对性能产生不利影响。

### 示例会话

以您现在应该已经熟悉的 Mandelbrot 程序为例，以下是分析步骤和生成的输出说明。您可以在活动 6-2 中亲自尝试。

- 1. 程序使用优化级别 /O2 编译：

```
icl /Qi /O2 /Qipo wtime.c main.cpp mandelbrot.cpp ppm.cpp -o m1.exe \
/Qprofile-functions /Qprofile-loops:all /Qprofile-loops-report:2
```

/Qprofile-functions 选项告诉编译器分析函数。/Qprofile-loops:all 选项告诉编译器分析内层和外层循环。/Qprofile-loops-report 选项选择报告应包含的详细级别；指定 2 告诉编译器报告循环时间和迭代次数。

- 2. 运行程序会给出通常的输出：

```
C:\>m1.exe
calculating...
printing...
Time to calc ... 3.707
Time to print ... 7.548
Time (Total) ... 11.25
```

程序运行结束后，目录中将包含以下文件：

```
C:\Dir\CH6>dir /b
default.ppm
```





loop_prof_1317923290.xml
loop_prof_funccs_1317923290.dump
loop_prof_loops_1317923290.dump
m1.exe
m1.ilk
m1.pdb
main.cpp
main.obj
mandelbrot.cpp
mandelbrot.h
mandelbrot.obj
mandelbrot_obj
ppn.cpp
ppn.obj
vc90.pdb

XML 和 dump 文件的名称附加了时间戳。

- 3. 要调用查看器，需传入 XML 文件的名称：

```
loopprofileviewer loop_prof_1317923290.xml
```

(Linux 用户：loopprofileviewer.sh 或 loopprofileviewer.csh)

图 6-3 显示了查看器中显示的结果。顶部的一组结果是函数概要，底部的一组是循环概要。您可以单击列顶部对结果进行排序。还可以按阈值过滤显示的内容。例如，您可以选择仅显示前 10% 的热点。

![](img/6cf231bd95f5ddb5207149d4a602ff55_194_0.png)

图 6-3：独立的循环分析查看器

表 6-3：启用内联的循环分析结果

| 函数 | 循环 | 时间百分比 | 自身时间百分比 | 循环进入次数 | 最小迭代次数 | 平均迭代次数 | 最大迭代次数 |
|---|---|---|---|---|---|---|---|
| main | mandelbrot.cpp:19 | 54.80 | 54.80 | 16,777,216 | 3 | 53 | 501 |
| WriteMandelbrot | ppmt.cpp:12 | 43.80 | 2.60 | 4,096 | 4,096 | 4,096 | 4,096 |
| std::operator<< | ostream:810 | 53.30 | 1.40 | 50,331,648 | 1 | 1 | 1 |
| main | mandelbrot.cpp:32 | 1.10 | 1.00 | 4,096 | 4,096 | 4,096 | 4,096 |

表 6-4：禁用内联的循环分析结果

| 函数 | 循环 | 时间百分比 | 自身时间百分比 | 循环进入次数 | 最小迭代次数 | 平均迭代次数 | 最大迭代次数 |
|---|---|---|---|---|---|---|---|
| CalcMandelbrot | mandelbrot.cpp:19 | 28.30 | 28.80 | 16,777,216 | 3 | 53 | 501 |
| WriteMandelbrot | ppmt.cpp:12 | 69.10 | 1.20 | 4,096 | 4,096 | 4,096 | 4,096 |
| Mandelbrot | mandelbrot.cpp:32 | 30.70 | 0.90 | 4,096 | 4,096 | 4,096 | 4,096 |
| std::operator<< | ostream:810 | 0.60 | 0.70 | 50,331,648 | 1 | 1 | 1 |

表 6-3 显示了在启用内联的情况下对 Mandelbrot 程序 m1.exe 进行分析的结果。表中最大的热点是位于顶部的三个循环。时间是指循环所花费的时间（包括任何函数调用）。自身时间是指循环所花费的时间（不包括任何被调用的函数）。

mandelbrot.cpp:19 处的第一个循环被报告为位于 main 函数中，但这并不正确。出现此明显错误的原因是，循环所在的函数已被内联。使用选项 /Qopt-report-phase ipo_inl 和 /Qopt-report-routine:main 显示，对 CalcMandelbrot()、SetZ() 和 Mandelbrot() 的嵌套函数调用均已被内联：

```
-> INLINE: Mandelbrot@YAAXX(2905) (isz = 71) (sz = 74 (31+43))
   -> INLINE: ?SetZ@YAXHHM@Z(2906) (isz = 51) (sz = 62 (19+43))
   -> INLINE: ?CalcMandelbrot@YAXMM@Z(2907) (isz = 26) (sz = 36 (17+19))
```

- 4. 使用禁用内联（/Ob0 选项）重新生成应用程序可提高可见性，但对 WriteMandelbrot() 函数产生巨大影响。它原本只需不到 4 秒即可完成，现在却需要超过 40 秒。表 6-4 显示了禁用内联的循环分析结果。

- 5. 接下来需要决定哪个循环应并行化。两个标准很重要：
  - 循环应有相当数量的迭代。
  - 各个循环应完成合理数量的工作。

如表 6-4 所示，两个循环的迭代次数较多，即 ppmt.cpp:12 和 mandelbrot.cpp:32。两者的自身时间均约为 1%，即大约三分之一秒——这足以考虑并行化。您可以在 loopprofileviewer 中查看确切值。

在实现并行化时，还需考虑其他因素，例如循环依赖。然而，在此阶段，唯一的任务是识别热点。

## 分析引入的开销

使用编译器的分析选项会增加运行时开销。表 6-5 记录了每种分析类型所需的时间。在 Mandelbrot 程序中，启用所有分析选项后，程序运行速度比不进行分析时慢一倍。

| 分析类型 | 时间 | 加速比 |
| :--- | :--- | :--- |
| 无分析 | 5.638 | 1 |
| 函数 | 7.953 | 0.71 |
| 函数和外层循环（时间） | 10.68 | 0.53 |
| 函数和外层循环（时间和计数） | 10.86 | 0.52 |
| 函数和所有循环（时间） | 10.98 | 0.51 |
| 函数和所有循环（时间和计数） | 11.25 | 0.50 |

## 使用 Intel 编译器进行分析的优缺点

- 优点
  - 易于使用
  - 编译器提供了您所需的一切，包括独立的查看器
  - 既分析循环也分析函数
- 缺点
  - 功能非常基础
  - 要求对代码进行插桩，引入编译时和运行时开销，开销可能很大
  - 没有调用树，因此您需要手动构建调用堆栈
  - 没有比较功能

## 活动 6-2：使用编译器的循环分析器

在此活动中，您将使用 Intel 编译器对 Mandelbrot 程序进行插桩，然后使用 loopprofileviewer 找出最繁忙的热点。

- 1. 确保已完成活动 6-1。
- 2. 重新生成应用程序，添加 /Zi 选项以生成调试信息，并添加 /Qprofile 选项，以便编译器对代码进行插桩：
    ```
    icl /Zi /Q2 /Qopt_wtime c:main.cpp mandelbrot.cpp ppm.cpp -o 6-2.exe \
    /Qprofile-functions:/Qprofile-loops:all /Qprofile-loops-report:2 \
    ```
- 3. 运行刚刚创建的程序并记录所需时间：
    6-2.exe
- 4. 从命令行启动 loopprofileviewer，并浏览到刚刚生成的 XML 文件。

## 应对符号可见性不足的问题

对优化后的应用程序进行分析的困难之一是，编译器会内联某些函数调用。

- 5. 重复步骤 2 到 4，在生成选项末尾添加 /Ob0 选项。
- 6. 再次重复步骤 2 到 4，但这次使用以下选项：
    ```
    icl /Zi /Q2 /Qopt_wtime c:main.cpp mandelbrot.cpp ppm.cpp -o 6-2.exe \
    /Qprofile-functions:/Qprofile-loops:all \
    /Qprofile-loops-report:2 /Qopt-report-phase ipa_inl \
    /Qopt-report-routine:main
    ```
- 7. 查看编译器打印到屏幕上的报告。这应该能帮助您识别哪些函数已被内联。

### Linux 用户说明

在执行此活动之前，请参阅活动 6-1 中的“Linux 用户说明”部分。

## 使用自动并行化器进行热点分析

Intel 编译器具有一个自动并行化器，可自动向循环添加并行性。默认情况下，自动并行化器处于禁用状态，但您可以使用 /Qparallel 选项启用它。一些开发人员使用此功能来提示代码中最佳的并行化位置。

自动并行化器执行四项操作：

- 查找可能适合并行化的循环
- 决定是否有足够的工作量来证明并行化的合理性
- 检查是否不存在循环依赖
- 在并行化代码之间适当地划分数据

## 分析步骤

图 6-4 显示了在自动并行化器的帮助下进行分析的步骤：

- 1. 使用 /Qparallel 选项编译源代码。要获得更好的结果，最好始终启用过程间优化 (/Qipo)。选项 /Qpar-report2 指示编译器生成并行化报告，列出哪些循环已被并行化。
- 2. 查看编译器的结果，并记下任何成功并行化的行。
- 3. 向识别出的循环添加您自己的并行结构。
- 4. 不使用 /Qparallel 选项重新生成应用程序。

您可能会问：“为什么不直接接受并行化器的结果呢？”以下是两个常见原因：

- 自动并行化器（撰写时）使用 OpenMP。许多开发人员更喜欢使用更具可组合性的并行性，例如 Cilk Plus 或 Threading Building Blocks 提供的并行性。在此语境下，“可组合性”是指并行模型与其他模型混合使用的程度。
- 一些开发人员不喜欢依赖自动化功能。他们更喜欢对线程实现的位置和时机有更多控制。





- 1. 编译，启用自动并行化和报告

```
icl /O2 /Qipo /Qpar-report /Qpar-report2 prog.c
```

结果

```
(20) remark: loop was auto-parallelized
(67) remark: loop was not parallelized: existence of parallel dependence
```

- 你还可以查看那些可能无法并行化但如果性能是高优先级则值得修复的循环。添加 /Qguide 选项可能会提供额外信息。

```
20: cilk_for(int i=0;i<100;i++)
21: {
22: // etc
45: }
```

- 4. 不启用自动并行化重新生成

```
icl /O2 /Qipo /prog.c
```

图 6-4：使用自动并行化器查找热点

## 示例会话

下面是使用自动并行化器查找热点的示例会话。你可以在活动 6-3 中自行尝试。

- 1. 运行代码的串行版本，以便你有可供比较的结果：

```
C:\>serial.exe
calculating...
Time to calc ... 3.667
Time to print ... 2.311
Time (Total) ... 5.978
```

- 2. 然后在启用自动并行化（/Qparallel）的情况下构建 Mandelbrot 应用程序。优化级别必须至少为 /O1 才能启用自动并行化器：

```
icl /Zi /O2 wtime.c main.cpp mandelbrot.cpp ppm.cpp -o m1.exe \
/Qparallel /Qipo /Qpar-report2
```

编译器会报告其发现的每个循环，包括头文件，因此屏幕将充满消息。以下是与源代码相关的消息：

```
main.cpp(14): (col.3) remark: LOOP WAS AUTO-PARALLELIZED
main.cpp(14): (col.3) remark: loop was not parallelized: insufficient inner loop
main.cpp(14): (col.3) remark: loop was not parallelized: existence of parallel dependence
.
.
ppm.cpp(11): (col.3) remark: loop was not parallelized: existence of parallel dependence
ppm.cpp(12): (col.5) remark: loop was not parallelized: existence of parallel dependence
```

作为实验，运行并行化的代码显示，计算所需的时间远好于之前未使用并行化时达到的 3.667 秒：

```
C:\>parallel.exe
calculating...
printing...
Time to calc ... 0.596
Time to print ... 2.272
Time (Total) ... 2.868
```

- 3. 正在检查 main.cpp 第 14 行报告的并行化循环。你首先会发现，那里没有循环，而是对 Mandelbrot() 的调用！

```
main.cpp 12: std::cout << "calculating..." << std::endl;
main.cpp 13: double start = wtime();
main.cpp 14: Mandelbrot();
main.cpp 15: double mid = wtime();
```

问题所在的循环位于 Mandelbrot.cpp 中的 Mandelbrot() 函数中，但它已通过使用 /Qipo 选项被内联：

```
mandelbrot.cpp 27: void Mandelbrot ()
mandelbrot.cpp 28: {
mandelbrot.cpp 29: float xinc = (float)deltaX/(maxX-1);
mandelbrot.cpp 30: float yinc = (float)deltaY/(maxY-1);
mandelbrot.cpp 31: for (int i=0; i<maxY; i++) {
mandelbrot.cpp 32: for (int j=0; j<maxX; j++) {
mandelbrot.cpp 33: SetZ(i, j, xinc, yinc);
mandelbrot.cpp 34:
mandelbrot.cpp 35: }
mandelbrot.cpp 36: }
```

要使用 Cilk Plus 方法使代码并行，请将外部 for( .. ) 替换为 cilk_for( )，并将 Cilk 包含文件添加到 Mandelbrot.cpp 文件顶部：

```
mandelbrot.cpp 0: #include "mandelbrot.h"
mandelbrot.cpp 1: #include <cilk/cilk.h>
mandelbrot.cpp 30: float yinc = (float)deltaY/(maxY-1);
mandelbrot.cpp 31: cilk_for (int i=0; i<maxY; i++) {
mandelbrot.cpp 32: for (int j=0; j<maxX; j++) {
```

- 4. 构建和运行程序所带来的性能改进优于自动并行化：

```
icl /Zi /O2 wtime.c main.cpp mandelbrot.cpp ppm.cpp -o myparallel.exe /Qipo
```

```
C:\>myparallel.exe
calculating...
printing...
Time to calc ... 0.2475
Time to print ... 2.178
Time (Total) ... 2.426
```

## 自动并行化编程指南

虽然本章是关于使用自动并行化器查找热点，但现在是提及如何帮助自动并行化器更好地完成工作的好时机。要使自动并行化成功，必须遵循某些指南：

- > 循环必须在编译时可计数。尽可能使用常量。
- > 循环迭代之间不得存在数据依赖关系。
- > 避免在循环体中放置结构（例如，函数调用、对全局变量具有模糊间接性的指针等）。
- > 不要单独使用 /Od（或 /zi）选项。自动并行化仅在优化级别 /O1 或更高时才有效。
- > 使用 IPO (/qipo)。IPO 在自动并行化之前应用，可以提高代码被并行化的机会。
- > 尝试通过使用 #pragma parallel 选项帮助编译器。（请参阅“使用 #pragma parallel”部分。）

## 其他选项

表 6-6 列出了你可以使用的其他选项。有关更多信息，请参阅编译器帮助。

表 6-6：一些自动并行化器选项

| OPTION | DESCRIPTION |
| :--- | :--- |
| Qpar-affinity | 指定线程亲和性 |
| Qpar-num-threads | 指定在并行区域中使用的线程数 |
| Qpar-report | 控制自动并行化器报告的诊断信息 |
| Qpar-runtime-control | 生成代码以对具有符号循环边界的循环执行运行时检查 |
| Qpar-schedule | 为循环迭代指定调度算法或调整方法 |
| Qpar-threshold | 为循环的自动并行化设置阈值 |
| Qparallel | 告诉自动并行化器为可以安全并行执行的循环生成多线程代码 |
| Qparallel-source-info | 在生成 OpenMP 或自动并行化代码时启用或禁用源位置发射 |
| Qpar-adjust-stack | 告诉编译器生成代码以调整基于纤程的主线程的堆栈大小 |

## 帮助编译器进行自动并行化

为确保正确的代码生成，编译器将任何假定的依赖视为已证明的依赖，这将阻止任何自动并行化。编译器始终会假定存在依赖，除非它能证明不存在依赖。但是，如果程序员确定循环可以安全地自动并行化且任何依赖可以忽略，则可以通过多种方式告知编译器。

### 使用 #pragma parallel

在循环前立即使用，#pragma parallel 选项指示编译器忽略任何会阻止正确自动并行化的假定循环依赖。它补充但不替代完全自动的方法；如果编译器能证明存在任何依赖，循环仍然不会被并行化。

任何被并行化的循环都必须符合 OpenMP 工作共享构造的 for 循环样式。该 pragma 可以单独使用，也可以与一组子句（例如 private）结合使用，其作用方式类似于 OpenMP 方法中使用的子句。

目前，子句包括以下内容：

- always assert()，它会替换编译器用于确定并行化循环是否会提高性能的启发式规则。使用此子句会强制编译器在可能时进行并行化，即使它认为这样做可能无法提高性能。添加 assert 会导致编译器在认为循环无法向量化时生成错误。

- private(var[:expr1][,var2[:expr2]] ...)，其中 var 是标量或数组变量。在并行化循环时，为每个线程创建每个变量的私有副本。expr 是用于数组或指针变量的可选表达式，其计算结果为一个整数，给出数组元素的数量。如果 expr 缺失，则规则与 OpenMP 方法中使用的规则相同，所有数组元素都会被私有化。如果 expr 存在，则仅私有化该数量的数组元素。多个 private 子句会合并为并集。

- lastprivate(var1[:expr1][,var2[:expr2]] ...)，其中 var 和 expr 与 private 相同。由并行化创建的每个线程内使用每个变量的私有副本，如 private 子句所示；但是，当离开并行区域时，循环最后一次迭代中副本的值会复制回变量。

以下是使用 #pragma parallel 的示例：

```
(41) #pragma parallel private(b)
(42) for( i=0; i<MAXNUMS; i++ )
(43) {
(44) if( a[i] > 0 )
(45) {
(46) b = a[i];
(47) a[i] = 1.0/a[i];
(48) }
(49) if( a[i] > 1 )a[i] += b;
(50) }
```




这会导致循环既被向量化又被并行化，并显示以下消息：
C:\Test.cpp(42) : (col. 4) remark: LOOP WAS AUTO-PARALLELIZED.
C:\Test.cpp(42) : (col. 4) remark: LOOP WAS VECTORIZED.

## 使用 #pragma noparallel

您可以在循环前立即使用 #pragma noparallel 选项来阻止其自动并行化。

请注意，除非设置了 /Qparallel 选项，否则 #pragma parallel 和 #pragma noparallel 都会被忽略。

## 使用自动并行化器进行性能分析的优缺点

### 优点
- 易于实施
- 可快速帮助您找到应并行化的位置
- 自动并行化的循环可与您自己手动实现的并行性进行比较

### 缺点
- 容易被非平凡代码干扰
- 启用 IPO 时难以识别循环

## 活动 6-3：使用自动并行化器帮助查找热点

在本活动中，您将启用 Intel 编译器的自动并行化器，并使用成功并行化的循环位置来添加您自己的并行代码。

1. 确保您已完成活动 6-1。您需要运行应用程序的结果，以便与本活动中的结果进行比较。

2. 重新生成应用程序，添加 /Qparallel 选项以启用自动并行性，并添加 /Qpar-report2 选项以指示编译器生成报告：
   ```
   icl /Zi /O2 /Qipo ttime.c main.cpp mandelbrot.cpp ppm.cpp -o 6-3.exe \
   /Qparallel /Qpar-report2
   ```

3. 检查编译器的消息。您应该会发现其中一个循环已被自动并行化。

4. 运行 6-3.exe。计算与您在活动 6-1 中创建的 6-1.exe 相比的加速比。应用程序应该更快。

您可以使用以下公式计算加速比。新时间是 6-3.exe 所用的时间，原始时间是 6-1.exe 所用的时间。

speedup = new time / original time

5. 将 cilk_for 和一个 include 添加到自动并行化器识别的循环中：

```
#include <cilk/cilk.h>
.
.
.
cilk_for (... etc ) {
.
.
.
```

6. 使用以下选项重新生成应用程序。请注意，不再启用自动并行性。

```
icl /Zi /O2 /Qipo wtime.c main.cpp mandelbrot.cpp ppm.cpp -o 6-3b.exe
```

7. 运行程序并计算加速比。

## Linux 用户说明

在执行本活动之前，请参阅活动 6-1 中的“Linux 用户说明”部分。

## 使用 Amplifier XE 进行热点分析

Amplifier XE 中使用的热点分析可帮助您识别最耗时的源代码。热点分析还会收集堆栈和调用树信息。该分析可用于启动应用程序/进程或附加到正在运行的程序/进程。

## 执行默认分析

使用 Amplifier XE 执行热点分析的步骤已在第 3 章中描述。

要在 Amplifier XE 中获得应用程序的最佳视图，最好使用 /Ob0 或 /Ob1 编译器选项禁用内联。/Ob0 选项禁用所有内联，而 /Ob1 仅内联标记有关键字 inline、__inline、__forceinline、__inline 或在类声明中定义的成员函数的代码。（有关这些关键字的更多信息，请参阅联机帮助。）图 6-5 显示了两个热点分析会话的摘要页面：一个启用了内联 (a)，另一个未启用 (b)。您可以看到，当禁用内联时，不同函数的符号名称将变得可用。

| 指标 | 值 |
|---|---|
| 已用时间 | 5.762s |
| 总线程数 | 1 |
| CPU 时间 | 5.54s |
| 暂停时间 | 0s |

### 热点前列
该部分列出了应用程序性能中最活跃的函数。

| 函数 | CPU 时间 |
|---|---|
| __intel_new_memcpy | 3.394s |
| writeMemleakDet | 1.225s |
| write_nolock | 0.586s |
| gettid_pthread | 0.088s |
| spinlock | 0.088s |
| (其他) | 0.082s |

| 指标 | 值 |
|---|---|
| 已用时间 | 5.703s |
| 总线程数 | 1 |
| CPU 时间 | 5.524s |
| 暂停时间 | 0s |

### 热点前列
该部分列出了应用程序性能中最活跃的函数。

| 函数 | CPU 时间 |
|---|---|
| CallMemleakDet | 3.904s |
| WriteMemleakDet | 1.334s |
| gettid_pthread | 0.416s |
| Setjmp | 0.266s |
| write_nolock | 0.205s |
| (其他) | 0.108s |

图 6-5：启用和禁用内联的分析摘要

## 找到要并行化的正确循环

撰写本文时，Amplifier XE 没有循环分析器，因此您需要手动向上遍历热点的调用堆栈，以找到添加并行性的最佳位置。图 6-6 到 6-9 显示了执行此类遍历的屏幕截图。单击图 6-6 中的热点将显示热点的源代码视图（图 6-7）。

![](img/6cf231bd95f5ddb5207149d4a602ff55_205_0.png)

图 6-6：热点的自底向上视图

![](img/6cf231bd95f5ddb5207149d4a602ff55_205_1.png)

图 6-7：热点的源代码视图

通过双击右侧的堆栈窗格（参见图 6-7 和 6-8），可以向上遍历调用堆栈，直到找到添加并行性的合适位置，如图 6-9 所示。

![](img/6cf231bd95f5ddb5207149d4a602ff55_206_0.png)

图 6-8：源代码视图，向上一个堆栈

![](img/6cf231bd95f5ddb5207149d4a602ff55_206_1.png)

图 6-9：源代码视图，向上两个堆栈

## 活动 6-4：使用 Amplifier XE 执行热点分析

在本活动中，您将使用 Amplifier XE 对 Mandelbrot 程序执行热点分析。

1. 确保您已完成活动 6-1。

2. 重新生成应用程序，添加 /Zi 标志以生成调试信息：
   `icl /O2 /Qipo /Zi ttime.c main.cpp mandelbrot.cpp ppm.cpp -o 6-4.exe`

3. 从命令行启动 Amplifier XE GUI：
   `amplxe-gui`

4. 创建名为“第 6 章”的新项目。
   a. 选择“文件” > “新建” > “项目”。
   b. 在“项目属性”对话框中，确保“应用程序”字段指向您的 Mandelbrot 应用程序。

5. 通过选择“文件” > “新建” > “热点分析”来执行热点分析。

## 处理符号可见性不足的问题

您在之前的活动中已经看到，由于编译器内联，函数会消失。向生成过程添加 /Qbi 选项可改善可见性。

6. 重复步骤 2 到 5，使用以下编译器选项。您应该会注意到所见内容有所改善。

```
icl -O2 /Qipo /Zi /Qbi wtime.c main.cpp mandelbrot.cpp ppm.cpp \
-o 6-4.exe
```

## 向上遍历调用堆栈

7. 从自底向上视图中，双击最大的热点。应显示源代码视图。

8. 在堆栈窗格（源代码视图右侧）中，手动向上追踪调用堆栈（通过双击调用堆栈条目），直到找到包含循环的代码。

通过执行此手动堆栈遍历，您应该能够找到添加并行性的最佳位置。

## Linux 用户说明

请参阅活动 6-1 中的“Linux 用户说明”部分。

## 大型或长时间运行的应用程序

在非常大型或长时间运行的项目中，收集的数据量可能会增长到无法管理的程度。对收集的数据进行后处理（最终化）以及打开和查看非常大的数据集可能会变得非常缓慢，几乎无法使用。

## 减少收集的数据量

减少收集数据量的一些策略包括：

- 调整持续时间估计。Amplifier XE 在非常长的运行期间会减少收集的样本量。您还可以将持续时间估计从“1 分钟以下”更改为“3 小时以上”，并有一些中间值。
- 短时间后自动停止收集（例如，30 秒）。
- 修改数据收集限制。默认值为 100MB。
- 使用暂停和恢复 API 来限制收集数据的时间。

列表中的前三项都可以从“项目属性”对话框中配置（参见图 6-10），您可以从 Amplifier XE 菜单“文件” > “属性”访问该对话框。

![](img/6cf231bd95f5ddb5207149d4a602ff55_208_0.png)

图 6-10：项目属性页面

## 使用暂停和恢复 API

您可以在应用程序中插入对暂停和恢复 API 的调用，分别用于暂停和恢复数据收集。通过这样做，您可以减少收集的数据量。使用这些 API 时必须谨慎，尤其是在分析多线程代码时，因为可能会错过重要事件，导致分析结果无意义。

以下代码片段展示了如何在 Mandelbrot 程序中使用 __itt_pause() 和 __itt_resume() 函数：

```
#include "ittnotify.h"
```



int main()
{
    .
    .
    std::cout << "calculating..." << std::endl;
    double start = wtime();
    __itt_resume();
    Mandelbrot();
    double mid = wtime();
    std::cout << "printing..." << std::endl;
    WriteMandelbrot();
    __itt_pause();
    double end = wtime();
    .
    .
}

插入此代码后，任何热点分析都应通过单击“开始暂停”按钮而非“开始”按钮来启动。

要使用这些 API，请包含 ittnotify.h 头文件。如果在链接时出现未解析的符号，可能需要添加 libittnotify.lib 库，该库位于 Amplifier XE\lib32 或 Amplifier XE\lib64 文件夹中。如果构建的是 64 位应用程序，请使用 lib64 版本；否则，请使用 lib32 版本。

表 6-7 显示了执行常规热点分析与执行带有暂停和等待的热点分析时所收集数据大小的差异。如您所见，收集的数据量有显著节省。

### 表 6-7: 使用和不使用暂停和恢复 API 进行分析时收集的数据量

| 方法 | 数据大小 |
|---|---|
| 不带暂停/恢复 | 253.9k |
| 带暂停/恢复 | 172.0k |

## 使用 Amplifier XE 进行分析的优缺点

- 优点
  - 分析开销非常小
  - 轻松遍历调用堆栈
  - 无需特殊构建，只需提供调试符号
  - 提供多种采集和查看选项
  - 结果可进行比较

- 缺点
  - 无循环分析器
  - 无调用图（但请参阅“找到要并行化的正确循环”部分中关于手动调用堆栈遍历的注释）

## 源代码

清单 6-1 中的源代码由多个文件组成，用于动手实践活动。

### 清单 6-1: main.cpp

```cpp
#include <fstream>
#include <iostream>
#include <iomanip>
#include "mandelbrot.h"

float zr[maxI][maxJ], zi[maxI][maxJ];
float zcolor[maxI][maxJ];
extern "C" double wtime();

int main()
{
    std::cout << "calculating..." << std::endl;
    double start = wtime();
    Mandelbrot();
    double mid = wtime();

    std::cout << "printing..." << std::endl;
    WriteMandelbrot();
    double end = wtime();

    std::cout << "Time to calc :..." << std::setprecision(4) \
    << mid-start << std::endl;
    std::cout << "Time to print :..." << end-mid <<std::endl;
    std::cout << "Time (Total) :..." << end-start <<std::endl;
}
```

### mandelbrot.cpp

```cpp
#include "mandelbrot.h"

float CalcMandelbrot(float r,float i)
{
    float zi = 0.0;
    float zr = 0.0;
```

### 清单 6-1（续）

```cpp
int intercount = 0;

float maxtix = (float)maxIteration;
while(1) {
    intercount++;
    float temp = zr * zi;
    float zr2 = zr * zr;
    float zi2 = zi * zi;
    zr = zr2 - zi2 + r;
    zi = temp + temp + i;

    if ((zi2 + zr2) > maxthreshold)
        if (intercount > 256*intercount/maxtix;
        if (intercount > maxIteration)
            return (float)1.0;

    return 1;
}
```

```cpp
void Set2( int i, int j, float xinc, float yinc )
{
    zr[i][j] = (float) -1.0*deltaX/2.0 + xinc * i;
    zi[i][j] = (float) 1.0*deltaY/2.0 - yinc * j;
    zcolor[i][j] = CalcMandelbrot( zr[i][j], zi[i][j] ) / 1.0001;
}
```

```cpp
void Mandelbrot()
{
    float xinc = (float)deltaX/(maxX-1);
    float yinc = (float)deltaY/(maxY-1);

    for (int i=0; i<maxX; i++)
        for (int j=0; j<maxY; j++) {
            Set2(i, j, xinc, yinc);
        }
}
```

### mandelbrot.h

```cpp
#ifndef _MANDLE_H_
#define _MANDLE_H_

const int factor = 8;
const int maxThreshold = 96;
const int maxIteration = 500;
const int maxI = 1024 * factor;
const int maxXI = 1024 * factor;
const float deltaX = 4.0;
const float deltaY = 4.0;

extern float zr[maxi][maxj], zi[maxi][maxj];
extern float zcolor[maxi][maxj];

void Mandelbrot ();
void WriteMandelbrot();
#endif
```

代码片段 Chapter6\\mandelbrot.h

### ppm.cpp

```cpp
#include <fstream>
// Include "mandelbrot.h".

// write to a PPM file.
void WriteMandelbrot()
{
    std::ofstream ppm_file("default.ppm");
    ppm_file << "P6 " << maxi << " " << maxj << " " << 255 << std::endl;

    unsigned char red, green, blue; // BLUE - did minimal work
    for (int i = 0; i < maxi; i++) {
        for (int j = 0; j < maxj; j++) {
            float color = (float)zcolor[i][j] ;
            float temp = color;
            if (color >= .999999) {
                red = 255 ; green = 255; blue = 255;
            }
            else
            {
                red = 0 ; green = 0; blue = 0;
            }
            // write to PPM file
            ppm_file << red << green << blue;
        }
    }
}
```

代码片段 Chapter6\\ppm.cpp

### wtime.c

```cpp
#ifdef _WIN32
#include <windows.h>
double wtime()
{
    LARGE_INTEGER ticks;
    LARGE_INTEGER frequency;
    QueryPerformanceCounter(&ticks);
    QueryPerformanceFrequency(&frequency);
    return (double)(ticks.QuadPart/(double)frequency.QuadPart);
}
#else
#include <sys/time.h>
#include <sys/resource.h>
double wtime()
{
    struct timeval time;
    struct timezone zone;
    gettimeofday(&time, &zone);
    return time.tv_sec + time.tv_usec*1e-6;
}
#endif
```

代码片段 Chapter6/wtime.c

## 总结

本章介绍了在应用程序中查找热点的几种方法。在实际操作中，您可能希望结合使用这些方法以获得最佳结果。如果您希望避免在尝试对现有代码进行并行化时浪费精力，则识别热点至关重要。

在代码中看到的每个机会（例如每个循环）应用并行性都非常容易。但是，其中许多循环可能调用次数不够频繁，或者工作量不足，以至于并行化的努力不值得。一些看似诱人的可并行化循环可能对总运行时间贡献不大。

查找代码中的并行化机会是热点分析的目标。这是向代码添加并行性的关键第一步。如果不了解您的程序，您可能会在看不到任何性能改进的情况下使代码并行化。

找到热点后，下一步是实现并行性、检查错误，最后调整线程化应用程序。下一章将展示如何使用不同的编程模型来实现并行性。

## 实现并行性

### 本章内容

- 并行化循环
- 并行化部分和函数
- 并行化递归函数
- 并行化流水线应用程序
- 并行化链表

向程序添加并行性有多种不同的方法，图 7-1 展示了如何使用 Intel Parallel Studio XE 通过以下方式使代码并行化：

- 库，例如 Math Kernel Library (MKL) 和 Integrated Performance Primitives (IPP) 库。
- 自动并行化，要求编译器使用 `/Qparallel` 选项自动并行化代码；您还可以使用编译器的引导式自动并行化（通过 `/Qguide` 选项启用）来帮助调整第 6 章“在哪里进行并行化”中的自动并行化。
- 编程式并行化，使用 Cilk Plus、OpenMP、线程构建块 (TBB) 或本机线程 (POSIX 或 WIN32) 向代码添加并行构造。

| 组件 | 详细信息 |
|---|---|
| 库 | MKL, IPP |
| 自动 | 使用 /Qparallel 和 /Qguide 选项 |
| 编程式 | Cilk Plus, OpenMP, TBB, 本机线程 |

图 7-1：使用 Intel Parallel Studio XE 添加并行性

本章展示了如何向五种更常见的串行代码模式添加并行性：循环、顺序代码、递归函数、流水线应用程序和链表。对于每种模式，均展示了使用 Cilk Plus、OpenMP 和 TBB 的示例。未讨论 MKL、IPP 和本机线程示例。

> 您已从阅读第 1 章“当今的并行性”中了解到，向旧版或现有代码添加并行性是软件行业面临的最大挑战之一。与这一挑战保持一致，本章中的示例假设您已经编写了一些代码并希望将其并行化。未涵盖的内容是如何从头开始设计新的并行程序。

## C 还是 C++，这是一个问题

一个实现细节可能会对您决定使用的并行构造产生重大影响——是 C 还是 C++。

Cilk Plus 和 TBB 非常适合 C++，而 OpenMP 则不然。表 7-1 根据代码的 C++ 特性程度，提供了应使用哪些并行模型的建议。

### 表 7-1: 并行模型建议

| 源代码特征 | CILK PLUS | TBB | OPENMP |
|---|---|---|---|
| .c | Y | N | Y |
| .cpp，但代码实际上是 C | Y | Y | Y |
| .cpp 文件，使用 C++ 特性 | Y | Y | N |

可能影响您选择模式的其他因素包括：

- 在 .c 文件中使用 Cilk Plus 时，Cilk 归约器使用起来很别扭，需要使用许多 C 宏。
- 在同一系统上运行的多个 OpenMP 程序并不总能很好地共享线程资源，并可能导致过度订阅。
- TBB 高度面向 C++。只有在您熟悉类、模板和运算符重载等概念时才使用 TBB。话虽如此，即使您对 C++ 不太熟悉，也能轻松理解本章中大多数 TBB 示例。




## 采用简单方法

本章使用的三种编程模型——Cilk Plus、OpenMP 和 TBB——都支持不同的复杂度和抽象级别。本章的意图是尽可能保持较高的抽象级别，方法如下：

- 以任务而非线程思考。所有编程示例都专注于需要完成什么工作，而不关心线程。重点在于工作共享和依赖自动调度。不会提出“我有多少个线程？”这个问题。

- 使用 lambda 函数而非主体对象（TBB 特有）。TBB 最初发布时，并行代码片段必须嵌入到新的 C++ 类中，进而用于创建主体对象。自 C++11 标准引入以来，现在可以对许多 TBB 模板使用 lambda 函数来代替。这减少了需要编写的样板代码量，从而产生更简单的代码。

- 保持简单。本章不尝试描述复杂的解决方案。所有示例都使用高级抽象，避免任何复杂的内容。如果您的并行编程需要精细控制，或者需要使用不同类型的调度，示例中使用的高级并行抽象可能不适合您的需求。

- 代码示例类似于 ANSI C，而非完整的 C++。如果您热衷于编写优秀的 C++ 程序，这无疑会让您恼火。这样做的原因是让代码对非 C++ 程序员也可访问。此处的代码示例相当容易分类（如同编写 C++ 代码）。

本章不打算教您关于 Cilk Plus、OpenMP 或 TBB 的所有内容。您可以在第 8 章“检查错误”中了解更多关于如何处理数据竞争的内容，以及在第 9 章“调优并行应用程序”中了解更多关于调度和调优的内容。

## Lambda 函数的优雅之处

Lambda 函数包含在 C++11 标准中（以前称为 C++0x），并提供一种就地声明函数主体的方法。它们有时被称为匿名函数或函子。

图 7-2 显示了 lambda 函数的语法。在函数体内，您可以引用外部变量；capture_mode 选项定义这些变量如何获取其值。

```
[capture_mode](formal_parameters) => return_type (body)
```

![](img/6cf231bd95f5ddb5207149d4a602ff55_216_0.png)

图 7-2：Lambda 函数的语法

清单 7-1 展示了将 lambda 函数与标准模板库（STL）for_each 方法结合使用的示例。该程序检查 Message 字符串中的每个字符，并计算有多少个空格。

### 清单 7-1：使用 lambda 函数

```
#include <iostream>
#include <algorithm>
using namespace std;
int main()
{
    int Spaces = 0;
    char Message[]="The Beauty of Lambda!";
    for_each
    (
        Message,
        Message + sizeof(Message), // end of string
        // The lambda function
        [&Spaces] (char c) { if (c == ' ') Spaces++;} // end of for_each
    );
    cout << "<" << Message << ">" << " has " << Spaces << " spaces" << endl;
}
```

第 14 行包含 lambda 函数，它接受 c 参数并检查它是否为空格。如果是，该函数会递增 Spaces 变量，该变量已通过引用显式捕获到 lambda 函数中。您不必显式捕获变量；可以依赖编译器自动为您捕获它们。例如，您可以使用以下代码替换第 14 行：

```
[&] (char c) { if (c == ' ') Spaces++; }
```

在并行性上下文中，lambda 函数的优雅之处在于，您可以将现有代码包装在 lambda 函数中，然后在并行策略中使用包装后的函数。这在并行化代码时会减少代码更改，并可以简化某些并行构造的使用。

> 请务必在编译器中启用 lambda 支持！在 Intel 编译器中，使用 /Qstd=c++0x 选项。

## 并行化循环

循环是添加并行性最自然的位置之一。在循环可以有效并行化之前，需要满足以下两个要求：

- 每个循环中必须有足够的工作量。任何被并行化的循环都应该是热点。请参阅第 6 章“在哪里并行化”，以了解有关代码中热点的更多信息。

- 每个循环迭代必须独立于任何其他迭代。例如，迭代 n 不能依赖于迭代 n-1 才能正确执行。

循环执行的顺序并不重要。

本章考虑了两种循环构造：for 循环和 while 循环，以及两种变体：嵌套 for 循环和归约 for 循环。

### for 循环

您可以使用 Cilk Plus 的 cilk_for、OpenMP 的 #pragma omp for 和 TBB 的 parallel_for 来并行化 C/C++ for 循环。

### Cilk Plus cilk_for 循环

Cilk Plus 有其自身的串行 for 循环等价物。通过用 cilk_for 循环替换标准 for 循环，循环内的迭代会在可用的工作线程之间共享。以下代码显示了一个简单的 cilk_for 循环：

```
#include <cilk/cilk.h>
cilk_for (int i=0; i < 100;i++)
{
work(i);
}
```

以下是使用 STL 向量和迭代器的 cilk_for 循环示例：

```
cilk_for (T::iterator i(vec.begin()); i != vec.end(); ++i)
{
Work(i);
}
```

cilk_for 循环必须遵循以下准则：

- 循环变量可以在 C 中预先声明，但在 C++ 中不行。

- 必须只有一个循环控制变量。

- 循环控制不得在循环体中修改。

- 循环开始后，不应更改终止条件。

- 循环体中不允许使用 break 或 return 语句。

- 您可以使用 goto，只要目标在循环体内。

- 循环不能环绕。

- 不允许无限循环。

负载平衡由 Cilk Plus 运行时自动执行。`cilk_for` 循环使用分治策略。循环会被反复分割成块，直到达到最小大小，称为 _粒度_。然后将每个块在可用的工作线程之间共享。

您可以通过更改粒度和工作线程数量来影响循环的性能。

#### 粒度

粒度用于控制每个块可以包含的最大循环数。通常，您不需要担心设置粒度值；Cilk Plus 运行时会自动设置该值。您可以使用 `cilk_grainsize` pragma 指定粒度：

```
#pragma cilk_grainsize = 1
```

增大粒度会减少并行化开销，但可能导致并行性变差。

默认粒度值在 8 到 512 之间，并使用以下公式计算：

Grain size = min (512, number-of-loops / (8 * number-of-workers))

#### 工作线程数量

您可以使用环境变量 `CILK_NWORKERS` 或使用 Cilk Plus API 命令 `__cilkrts()` 来设置工作线程数量。此命令将工作线程数量设置为 20：

```
__cilkrts("nworkers", "20");
```

#### 循环控制变量

您可以使用不同的类型（包括您自己的自定义类型）作为循环控制变量。无论使用哪种类型，它都必须具有：

- 确定循环范围大小的方法

- 用于计算两个此类变量之间差值的运算符

- 用于递增或递减变量的运算符

有关此主题的更多信息，请参阅 Intel Composer XE 在线帮助。

### OpenMP for 循环

#pragma omp for 语句是一个工作共享构造，它导致循环由线程池并行执行。在以下代码示例中，线程池由 #pragma omp parallel 语句创建。然后，for 语句的循环由不同的线程并行执行。

```
#pragma omp parallel
{
    #pragma omp for
    for (int i=0; i < 100;i++)
    {
        work(i);
    }
} // end of parallel region
```

此代码中的两个 pragma 可以合并为一个 pragma，#pragma omp parallel for。

在循环结束处，有一个隐式屏障，所有线程都会等待直到最后一个线程完成。如果向 #pragma omp for 语句添加 nowait 子句，则不会有屏障，线程将可以自由继续执行下一部分代码。

#### 影响调度

您可以使用 schedule 子句修改 for 循环的运行时行为。以下是三种最常用的子句：

- #pragma omp for schedule (static, chunk_size) — 线程数量被分成 chunk_size，并在线程池中以轮询方式调度。当未指定 chunk_size 时，块数与线程数量相同。

- #pragma omp for schedule (dynamic, chunk_size) — 块由线程请求。当线程空闲时，它会请求一个新块。当未指定 chunk_size 时，chunk_size 为 1。

- #pragma omp for schedule (guided, chunk_size) — 每个线程被分配一个大于 chunk_size 的工作块。当每个线程请求新块时，块的大小会减小，直到变为 chunk_size。当未指定 chunk_size 时，chunk_size 为 1。

#### 线程数量

您可以使用环境变量 OMP_NUM_THREADS 或 API 调用 omp_set_num_threads(num) 来设置线程数量。如果构建包含以下代码的应用程序，然后将环境变量设置为两个（set OMP_NUM_THREADS=2），则第一个循环将在两个线程之间共享，第二个循环将在五个线程之间共享。

```
void do_work()
{
    #pragma omp parallel for
    for (int i=0; i < 100;i++)
    {
        work(i);
    }
}
```





## 循环控制变量

循环控制变量可以是有符号/无符号整数、C++ 迭代器或指针类型。例如，以下代码使用指针作为控制变量：

```c
#include <stdio.h>
int main()
{
char mem[10] = { 'a', 'b', 'c', 'd', 'e', 'f', 'g', 'h', 'i', 'j'};
#pragma omp parallel for
for (char * p = &mem[0]; p < &mem[10]; p++)
{
printf("%x%p:%c\n",p,*p);
}
return 0;
}
```

## TBB for 循环

以下示例使用 `parallel_for` 构造的紧凑版本，可遍历整数范围。要执行的代码封装在 lambda 函数中。

```cpp
#include <tbb.h>
.
.
parallel_for( size_t(0), 100, [=](size_t i) {
work(i);
} // end of lambda code
); // end of parallel_for
```

## 嵌套 for 循环

当你并行化嵌套循环时，通常只并行化外层循环。但是，在某些情况下，你应该考虑同时并行化内层循环，或者只并行化内层循环而不并行化外层循环。

例如，请考虑以下代码：

```cpp
for(int i = 0; i<5;++i)
for (int j = 0; j < 100; j++)
{
Work(i*100 + j);
}
```

你可以看到：

- 外层循环的迭代次数较少，远低于内层循环。
- 外层循环的迭代次数可能远少于硬件支持的线程数量。

如果在 24 核 PC 上运行此代码，仅通过并行化外层循环所能获得的最大加速比只有 5，尽管硬件可支持最高 24 的加速比。

此示例的一种变体是内层和外层循环的迭代次数都较少：

```cpp
for(int i = 0; i<5;i++)
    for(int j = 0; j < 5; j++)
    {
        Work(i*5 + j);
    }
```

要更好地并行化此类嵌套循环，应执行以下操作之一：

- 并行化内层循环而非外层循环。
- 并行化内层和外层循环。
- 重写循环，使内层和外层循环互换，然后并行化新的外层循环。

在 OpenMP 中，可以使用 COLLAPSE 子句将循环合并在一起。在以下代码示例中，外层两个 `for` 语句被合并在一起：

```cpp
#pragma omp parallel for collapse(2)
for (int i=0; i < 2;i++)
    for (int j=0; j < 10;j++)
        for (int k=0; k < 100;k++)
        {
            Work(k);
        }
```

只要内层循环执行的工作量足够大，在 Cilk Plus 和 TBB 中使用嵌套并行性不应造成问题。各自调度程序执行的工作窃取操作将自动负载平衡工作。

在 OpenMP 中，情况稍微复杂一些。如果启用了嵌套并行性，则为每个并行区域创建一个新的线程池。嵌套并行性可能导致超额订阅，即运行的线程数超过硬件支持的数量。

默认情况下，嵌套并行性被禁用。如果需要，可以使用 `omp_set_nested()` API 命令或环境变量 `OMP_NESTED` 启用嵌套并行性。同样，可以使用 `omp_get_nested()` API 命令检查是否启用了嵌套并行性。

有关此功能及其他 OpenMP 特性的更多信息，请参阅 OpenMP 标准，可从 www.openmp.org 下载。

## 带归约的 for 循环

在某些情况下，你会希望合并多个并行计算的结果——这种技术称为 _归约_。在循环归约中，每个并行线程操作自己的归约变量，并在并行区域结束时将它们合并。

例如，请参考图 7-3 中的循环。这里将循环分成三个块并行执行。当每个并行线程完成后，每个 r 的值将使用加法运算符合并在一起。你可以使用除加法运算符以外的不同运算符执行归约。Cilk Plus、OpenMP 和 TBB 均支持归约。

![](img/6cf231bd95f5ddb5207149d4a602ff55_223_0.png)

## Cilk Plus 归约

Cilk Plus 提供名为归约器的特殊对象来支持归约。你可以在第 2 章（表 2-3）中找到归约器列表，以及清单 2-2“使用 Cilk Plus 归约器的示例”中的代码示例。

## OpenMP 归约

以下代码展示了归约示例：

```cpp
int r = 0;
#pragma omp parallel for reduction(+:r)
for (i=0; i < 29; i++)
{
    r++;
}
```

归约子句导致每个线程拥有 r 变量的私有副本。每个私有副本的值在 for 循环结束时使用 + 运算符合并在一起。你可以将以下运算符与归约子句一起使用：+、*、-、&、|、^、&&、||、max 和 min。

## TBB 归约

TBB 提供 parallel_reduce 模板来支持归约。清单 7-2 展示了如何将其与 lambda 函数一起使用。你必须提供两个 lambda 函数：一个用于要在循环中执行的代码，另一个用于提供归约运算符。

### 清单 7-2：使用 TBB 进行并行归约

```cpp
#include "tbb/parallel_reduce.h"
#include "tbb/blocked_range.h"
using namespace tbb;
float ParallelSum( float array[], size_t n )
{
    return parallel_reduce(
        // range
        blocked_range<float*>( array, array+n ),
        // identity
        0.f,
        // lambda function
        []( const blocked_range<float*>& r, float init )->float
        {
            const float* a=r.begin(); float x=init;
            for( int i=0; i!=r.size(); ++i )
                init += a[i];
            return init;
        },
        // lambda function providing the reduction operator
        []( float x, float y )->float
        {
            return x+y;
        }
    );
}
```

`Chapter7\2.cpp`

## while 循环

你可以使用 Cilk Plus cilk_spawn、OpenMP #pragma omp task 和 TBB parallel_do 来并行化 C/C++ while 循环。

### Cilk Plus

使 while 循环并行化的最简单方法是在每次迭代中使用 cilk_spawn 关键字。但是，如果循环中完成的工作量较少，你可能会发现程序运行速度比原始串行版本更慢。在以下代码中，Prime 函数被 cilk_spawn 了 100 次：

```cpp
int j = 0;
while ( j < 100 )
{
    cilk_spawn Prime( Pri );
    j++;
}
```

如果你的 while 循环具有可预计算的迭代次数（如前面的示例所示），可以考虑将其转换为 cilk_for 循环，后者采用分治工作窃取算法。

在某些情况下，由于循环依赖关系，while 循环的部分需要保持串行，只有部分 while 循环可以并行运行。在以下示例中，链表遍历必须是串行的，但在遍历每个链接时，可以使用 cilk_spawn 并行化 Work() 的调用：

```cpp
#include <cilk/cilk.h>
// linked list iteration
void RunThroughLinkedList()
{
    node *pHead = Head;
    while(pHead != NULL)
    {
        cilk_spawn Work(pHead);
        pHead = pHead->next;
    }
}
```

### OpenMP

在 OpenMP 3.0 之前，while 循环很难并行化，要求程序员要么将循环转换为标准 for 循环，要么编写一些手工制作的代码。以下代码使用在 OpenMP 3.0 中引入的 OpenMP 任务。粗体行显示了为使 while 循环并行而添加的额外代码位置。

- #pragma omp parallel 形成一个线程团队并启动并行执行。
- 在并行区域内，标记为 #pragma omp single 的代码仅在一个线程上运行。
- 在 while 循环的每次迭代中（在一个线程上运行），#pragma omp task 语句会导致创建一个 OpenMP 任务。任务一旦创建即可开始执行。每个任务都有自己的计数器变量初始化副本。
- 当单个线程完成创建所有任务后，该线程即可供 OpenMP 运行时使用。这仅由于 nowait 子句而发生。
- 并行区域末尾存在一个隐式屏障。所有线程完成后，代码执行可以继续超出并行区域的末尾。

```cpp
#pragma omp parallel
{
#pragma omp single nowait
{
    int counter = 0;
    while(counter < 10)
    {
        counter++;
    #pragma omp task firstprivate(counter)
```



{
   work(counter);
   }
 } // implicit barrier
```

使用相同的技术，也可以将 do-while 循环并行化。

## TBB

您可以使用 parallel_do 模板执行 TBB 手册中描述的“持续处理直到完成”算法。当您不知道需要处理多少数据时，可以使用此方法。parallel_do 从列表中创建 TBB 任务，在列表为空且所有任务都完成执行时结束。

清单 7-3 展示了 parallel_do 如何遍历 vector s 中的项目并调用 Work() 函数。parallel_do 的前两个参数是描述 vector 开头和结尾的 STL 迭代器。第三个参数是在循环中执行的代码——在此例中，是一个 lambda 函数。

## 清单 7-3：TBB parallel_do

```
#include <tbb/tbb.h>
#include <vector>

void Work(int Val) { // do some work here
}

int main()
{
    std::vector<int> s;
    s.push_back(0);
    s.push_back(1);
    s.push_back(2);
    s.push_back(3);
    tbb::parallel_do(s.begin(), s.end(),
    [](int Val) { Work(Val); });
}
```

代码片段 Chapter7/7-3.cpp

## 并行化代码段和函数

您可以使用 Cilk Plus、OpenMP 或 TBB 来并行化代码段或一系列函数调用。只要每个代码块满足以下条件，一段代码就可以并行化：

- 与任何其他代码块独立
- 执行足够的工作量

这种并行性不可扩展——也就是说，一旦核心数与并行线程数匹配，程序性能就不会继续提升。它仍然值得考虑，尤其是当您有两个或多个消耗大量时间的代码块时。在本节中，一短串函数调用以两种不同的方式并行化，如图 7-4 所示。

图 7-4 (a) 展示了串行程序的布局，以及两种并行模式。在图 7-4 (b) 中，所有三个函数都并行运行。图 7-4 (c) 假设 Work1() 和 Work2() 存在依赖关系，因此必须通过在同一并行线程中运行它们来保持其执行顺序。

每种解决方案的潜在加速比受程序中并行线程数量的限制。例如，图 7-4 (c) 只有两个并行线程，其最大潜在加速比在 2 核 CPU 上实现。如果在 3 核 CPU 上运行代码，它不会运行得更快。同样，图 7-4 (b) 的最大加速比将在 3 核 CPU 上实现。

在并行化代码段的末尾，存在一个屏障，只有在所有线程都完成各自线程的执行后才能跨越。

![](img/6cf231bd95f5ddb5207149d4a602ff55_227_0.png)

### 串行版本

清单 7-4 包含代码的串行版本，包含三个函数：Work1()、Work2() 和 Work3()。每个函数在入口和出口处打印一条消息。Delay() 函数通过遍历一个大循环来减慢执行时间。

如果您决定构建本节中的任何示例，请使用 /Od（Windows）或 -O0（Linux）编译器标志进行未优化构建；否则，编译器会“优化掉”大部分代码。

## 清单 7-4：代码的串行版本

```
#include <stdio.h>

void Delay() {for (int i=0; i < 100000000; i++);}
void Work1() {printf("Start 1\n");Delay();printf("End 1\n");}
void Work2() {printf("Start 2\n");Delay();printf("End 2\n");}
void Work3() {printf("Start 3\n");Delay();printf("End 3\n");}

int main()
{
    Work1();
    Work2();
    Work3();
}
```

### Cilk Plus

您可以使用 cilk_spawn 关键字来并行化代码段。清单 7-5 和 7-6 分别展示了两个版本 (b) 和 (c)。在两个示例的末尾，都使用 cilk_sync 关键字来放置一个屏障，如图 7-4 所示。在这个特定示例中，cilk_sync 其实并不需要，因为编译器会在包含 cilk_spawn 的每个函数末尾自动插入一个隐式 cilk_sync。

在第一个示例中，所有三个函数都并行执行，前提是有足够的工作线程可用。

在第二个示例中，您可以看到 lambda 函数有多有用，它们将 Work1() 和 Work2() 包装在一起，使它们在同一线程内串行执行，而该线程又与 Work3() 并行执行。

## 清单 7-5：Cilk Plus 功能并行版本 (b)

```
#include <cilk/cilk.h>

int main()
{
    cilk_spawn Work1();
    cilk_spawn Work2();
    Work3();
    cilk_sync; // not really needed, because there is an implicit sync here
}
```

## 清单 7-6：Cilk Plus 功能并行版本 (c)

```
#include <cilk/cilk.h>

int main()
{
    cilk_spawn [&]() {
        Work1();
        Work2();
    }();
    Work3();
    cilk_sync; // not really needed, because there is an implicit sync here
}
```

代码片段 Chapter7/7-6.cpp

### OpenMP

在 OpenMP 中，您可以使用 sections 构造来划分和执行代码块，如清单 7-7 和 7-8 所示。sections 构造必须位于并行区域中。在以下示例中，parallel 和 section 构造被连接在一起形成一个语句。

在第一个示例中，Work1()、Work2() 和 Work3() 并行执行。在第二个示例中，包含 Work1() 和 Work2() 的第一个代码块与 Work3() 并行运行。

## 清单 7-7：OpenMP 功能并行版本 (b)

```
int main()
{
#pragma omp parallel sections
{
#pragma omp section
Work1();
#pragma omp section
Work2();
#pragma omp section
Work3();
}
}
```

代码片段 Chapter7/7-7.cpp

## 清单 7-8：OpenMP 功能并行版本 (c)

```
int main()
{
#pragma omp parallel sections
{
#pragma omp section
Work1();
Work2();
#pragma omp section
Work3();
}
}
```

代码片段 Chapter7/7-8.cpp

### TBB

清单 7-9 和 7-10 展示了如何使用 TBB parallel_invoke 模板并行运行这三个函数。撰写时，您可以传递给 parallel_invoke 的参数最大数量为十个。

## 清单 7-9：TBB 功能并行版本 (b)

```
#include <tbb/tbb.h>

int main()
{
    tbb::parallel_invoke(
    {
        [&]{ Work1(); },
        [&]{ Work2(); },
        [&]{ Work3(); }
    });
}
```

代码片段 Chapter7/7-9.cpp

## 清单 7-10：TBB 功能并行版本 (c)

```
#include <tbb/tbb.h>

int main()
{
    tbb::parallel_invoke(
    {
        []{ Work1(); Work2(); },
        [&]{ Work3(); }
    });
}
```

代码片段 Chapter7/7-10.cpp

同样，您可以看到 lambda 函数在简化 parallel_invoke 调用方面有多有用。

## 并行化递归函数

递归是许多程序中非常常见的模式，并且相对容易并行化。图 7-5 展示了一个递归函数 `Work()`。

![](img/6cf231bd95f5ddb5207149d4a602ff55_231_0.png)

**图 7-5：** 递归构造

递归函数有三个特征：

- 函数会调用自身。
- 最终会达到一个退出条件。
- 与任何 C 函数一样，每个被调用的函数都有自己的栈，保存其自身的变量和参数。

与任何要进行多线程处理的代码一样，您的递归函数主体应该执行相当数量的工作；否则，您可能只是在减慢代码速度。如果您的递归函数主体不做太多工作，您可能会发现将递归代码转换为面向循环的代码，然后使用已经讨论过的并行循环结构之一会更好。

### 串行版本

清单 7-11 展示了一个递归函数 `Work()`。当函数首次被调用时，它会传递已初始化为零的 `i` 参数。每次 `Work()` 调用自身时，都会传入值 `i + 1`。

进入函数时，会检查退出条件 `if (i>4)`。如果测试满足，函数返回；否则，它将继续进行递归调用。`Work()` 在递归调用之前和之后打印一条消息。

在此示例中，递归将嵌套四层深后才返回，并在通过递归调用返回时展开其栈。





## 清单 7-11：串行递归函数

```cpp
#include <stdio.h>
void Delay() { for (int i=0; i < 100000000; i++); }
void Work(int i)
{
    if(i > 4)
        return;
    printf("(%d\n",i);
    Work(i + 1);
    Delay();
    printf("E %d\n",i);
}
int main()
{
    int i = 0;
    Work(i);
}
```

## Cilk Plus

你可以使用 cilk_spawn 关键字来并行化递归函数。在清单 7-12 中，对串行版本的唯一修改是在递归调用 Work() 前添加 cilk_spawn。

## 清单 7-12：Cilk Plus 递归函数

```cpp
#include <cilk/cilk.h>
void Delay() { for (int i=0; i < 100000000; i++); }
void Work(int i)
{
    if(i > 4)
        return;
    printf("(%d\n",i);
    cilk_spawn Work(i + 1);
    Delay();
    printf("E %d\n",i);
}
int main()
{
    int i = 0;
    Work(i);
}
```

## OpenMP

清单 7-13 中的递归 OpenMP 示例使用任务。在 main() 函数中，声明了一个包含单线程大括号的并行区域。在任务中，调用 Work() 函数。

Work() 中的递归调用被封装在一个 OpenMP 任务中。任务创建的那一刻，它就可以开始执行。每个递归调用都会创建一个新任务，该任务可以与任何现有任务并行运行。

```cpp
void Work(int i)
{
    if(i > 4)
        return;
    #pragma omp task firstprivate(i)
    {
        printf("%d\n",i);
        Work(i + 1);
        Delay();
        printf("%d\n",i);
    }
}

int main()
{
    int i = 0;
    #pragma omp parallel
    #pragma omp single
    {
        Work(i);
    }
}
```

## TBB

清单 7-14 中的递归程序使用 TBB 任务。代码分三步并行化：

- 声明 task_group 变量 g。
- 将 Work() 函数的主体封装在 lambda 函数中，然后使用 g.run() 方法将其生成为新任务。
- 在 main() 中调用 Work() 后添加 g.wait() 屏障。

```cpp
#include <tbb.h>
#include <tbb/tbb.h>
void Delay() {for (int i=0; i < 100000000; i++);}
tbb::task_group g;

void Work(int i)
{
    if(i > 4)
        return;
    g.run(
    []{
        // spawned a task
        printf("%d\n", i);
        Work(i + 1);
        Delay();
        printf("%d\n", i);
    });
}

int main()
{
    int i = 0;
    Work(i);
    g.wait(); // wait for tasks to complete
}
```

代码片段 Chapter7/7-14.cpp

## 并行化流水线应用程序

软件流水线模式模仿工厂中常见的装配线。在制造过程中，正在制作的对象从一个工作站传递到下一个工作站，每个工作站负责执行特定任务。

图 7-6 (a) 显示了一个流水线应用程序。完整的流水线从文件 Test_data 读取一组数字，计算这些数字的平方根，然后将结果存储在第二个文件 Root_data 中。

流水线由三个阶段或步骤组成，如图 7-6 (b) 所示。在第一阶段，GetLine 从输入文件读取一行数字。在第二步，SqRoot 计算该行中所有数字的平方根。最后，PutLine 将结果写入输出文件。

![](img/6cf231bd95f5ddb5207149d4a602ff55_234_0.png)

图 7-6：递归构造

## 并行流水线模式

每个流水线阶段之间的关系是生产者/消费者。第一阶段 GetLine 生成数据，由第二阶段 SqRoot 消费。这个第二阶段随后成为最后阶段 PutLine 将要消费的数据的生产者。

要使流水线并行，你将每个流水线工作站分配给单独的线程。你应该只考虑并行化粗粒度流水线应用程序，其中每个流水线阶段执行合理数量的工作。

在特定的流水线阶段内，你也可能能够引入并行性。在本章使用的示例中，阶段 1 和 3 使用文件 I/O，因此保持串行。然而，中间阶段执行的计算彼此独立，因此可以在此处添加并行性。图 7-7 和 7-8 显示了你可以采用的两种不同方法来并行化中间阶段：

- 在图 7-7 中，单个消费者/生产者是线程化的，因此当前行的内容是并行处理的。
- 在图 7-8 中，生成了多个消费者/生产者，因此可以同时处理多行。

两个图中的线程 ID 并不重要；它们仅表明不同的流水线阶段在不同的线程或并行链上运行。

在并行化流水线应用程序时，你必须注意如何在不同阶段之间传递数据。在串行版本中（参见清单 7-15），使用一个数组来保存当前行。一旦流水线并行化，可能需要排队或存储多行，以便它们可以并行处理而不会导致数据竞争。

![](img/6cf231bd95f5ddb5207149d4a602ff55_235_0.png)

![](img/6cf231bd95f5ddb5207149d4a602ff55_236_0.png)

图 7-8：使用多个消费者/生产者

本章中的并行示例只是将 LineIn 和 LineOut 数组变为二维数组，以便每行都有自己的存储区域。存储沿流水线传递的数据的另一种方法是在读取每行时为其动态分配单独的变量。数据被消费后，变量可以被释放或传回第一个流水线以供重用。

两个并行示例基于 OpenMP 和 TBB。没有 Cilk Plus 示例，但你可以在 http://software.intel.com/en-us/articles/a-parallel-bzip2/ 找到流水线应用程序的示例。

## 串行版本

清单 7-15 显示了流水线应用程序的串行版本。main() 中的外部 for 循环一次一行地应用三个流水线阶段。

- 在第一阶段，读取文件 Test.data 的一行，并将数据放入数组 LineIn。
- 流水线的第二阶段计算 LineIn 中存储的所有整数的平方根。而不是使用库调用来计算平方根，使用较慢的手写 sqroot() 函数。使用这个较慢的函数有助于为流水线提供足够的工作量，这对于演示目的很有帮助。平方根操作的结果作为浮点数存储在 LineOut 中。
- 流水线的最后阶段将 LineOut 中保存的结果写入文件 Root.data。

## 清单 7-15：串行流水线应用程序

```cpp
#include <stdio.h>
#include <stdlib.h>

#define LINE_LENGTH 8000
#define NUM_LINES 100
#define NUM_ENTRIES LINE_LENGTH * NUM_LINES

int LineIn[LINE_LENGTH];
float LineOut[LINE_LENGTH];

float sqroot(int n)
{
    float i, x2;
    float x1 = 2;
    while (i*i<=n )
    x1=0.1;
    i = x1;
    for(int j=0; j<10; j++)
    {
    x2 = n;
    x2 = x2/x1;
    x2 = x2+x1;
    x2 = x2/2;
    x1 = x2;
    }
    return x2;
}

int main()
{
    FILE *pFile = fopen("..\\Test.Data","r");
    if(!pFile) { printf("Couldn't open Test.Data"); exit(999); }
    FILE *pOutputFile = fopen("Squared.Data","w");
    if(!pOutputFile) { printf("Couldn't open Squared.Data"); exit(999); }

    // for every line in file ...
    for (int i = 0; i < NUM_LINES; i++)
    {
    // Pipeline STAGE 1
    for (int j = 0; j < LINE_LENGTH; j++)
        fscanf(pFile, "%d", &LineIn[j]);
    // Pipeline Stage 2
    for (int j = 0; j < LINE_LENGTH; j++)
    LineOut[j]=sqroot((float)LineIn[j]);

    // Pipeline Stage 3
    for (int j = 0; j < LINE_LENGTH; j++)
    fprintf(pOutputFile,"%f ",LineOut[j]);
    fprintf(pOutputFile,"\n");
    }

    fclose(pFile);
    fclose(pOutputFile);
    return 0;
}
```

## OpenMP

清单 7-16 使用 OpenMP 实现流水线。你会看到

- 流水线的第一和第三阶段需要在单线程上运行，因为文件 I/O 操作本质上是串行的。
- 流水线的第二阶段使用单个消费者/生产者。LineIn 数组中单个数字的处理使用 #pragma omp for 构造并行执行。
- 第一和第三阶段中的 nowait 子句是为了提高性能而添加的。
- 用于在不同流水线阶段之间传递数据的数组 LineIn 和 LineOut 被转换为二维数组，以便每行都可以在不导致数据竞争的情况下进行处理。
- 在并行区域开始之前读取文件的第一行，随后的读取获取行号 i + 1。

![](img/6cf231bd95f5ddb5207149d4a602ff55_238_0.png)

## 清单 7-16：OpenMP 流水线应用程序

```cpp
int main()
{
    FILE *pFile = fopen("..\\Test.Data", "r+");
    if (!pFile) { printf("Couldn't open Test.Data"); exit(999); }

    FILE *pOutputFile = fopen("OpenMP_Squared.Data", "w");
    if (!pOutputFile) { printf("Couldn't open OpenMP_Squared.Data"); exit(999); }

    // preload line 0
    for (int j = 0; j < LINE_LENGTH; j++)
        fscanf(pFile, "%d", &LineIn[0][j]);

#pragma omp parallel
{
    for (int i = 0; i < NUM_LINES; i++)
    {
        // Pipeline STAGE 1
#pragma omp single nowait
        {
            // start reading the next line
            // Don't read beyond end
        }
    }
}
```





清单 7-16（续）

if(i < NUM_LINES-1)
{
    for (int j = 0; j < LINE_LENGTH; j++)
        fscanf( pFile, "%d ", &LineIn[i+1][j]);
}

// 流水线 STAGE 2
#pragma omp for schedule(dynamic)
for (int j = 0; j < LINE_LENGTH; j++)
    LineOut[i][j] = sqrt((float)LineIn[i][j]);

// 流水线 STAGE 3
#pragma omp single nowait
{
    for (int j = 0; j < LINE_LENGTH; j++)
    {
        fprintf(pOutputFile, "%f ", LineOut[i][j]);
        fprintf(pOutputFile, "\n");
    }
}
fclose(pFile);
fclose(pOutputFile);
return 0;
}

代码片段 Chapter7\\7-16.cpp

> OpenMP 版本的流水线基于 T. G. Mattson 和 B. Chapman 在 ACM/IEEE 超级计算会议（2005）上的教程“OpenMP in Action”中的想法。您可以从 http://openmp.org/wp/presos/omp-in-action-SC05.pdf 获取幻灯片副本。

## TBB

您可以使用 TBB parallel_pipeline 模板来并行化流水线代码，如清单 7-17 所示。不同的流水线阶段由过滤器处理，过滤器可以串行或并行运行。

要使用 TBB 构建流水线，您应该

- 1. 实例化流水线类。示例中使用 `parallel_pipeline` 模板来完成此操作。
- 2. 添加过滤器。清单 7-17 使用 Lambda 函数来提供过滤器代码。
- 3. 运行流水线。使用 `parallel_pipeline` 模板时，此操作会自动完成。

请注意，原始串行代码中的外部循环不再存在。通过在流水线的第一阶段递增变量 i 来控制对 Test_data 文件的迭代。

您可以在过滤器之间传递令牌。在此示例中，变量 i 的值在不同的过滤器之间传入和传出。

ntoken 参数控制并行级别。在清单 7-17 中，所有过滤器均为 filter::serial_in_order 类型，因此 ntoken 的值没有影响。

清单 7-18 显示了一个替代的中间过滤器，其类型为 filter::parallel。这样做会更改设计，使中间流水线阶段使用多个消费者/生产者，如图 7-8 所示。使用此过滤器时，过滤器可以处理多个令牌。在这种情况下，ntoken 参数限制了任一时刻可处于飞行状态的令牌数量。

flow_control fc 对象用于控制流水线，并向调度器指示流水线何时应停止。

与 OpenMP 版本一样，LineIn 和 LineOut 数组被提升为二维数组。

![](img/6cf231bd95f5ddb5207149d4a602ff55_240_0.png)

## 清单 7-17：使用 TBB 的流水线应用程序

```
using namespace tbb;

int main()
{
    int i = 0;
    int ntokens = 24;
    FILE *pFile = fopen(".\Test_Data","r");
    if (!pFile) {printf("Couldn't open Test.Data");exit(999);}

    FILE *pOutputFile = fopen("TBB_Squared.Data","w");
    if (!pOutputFile) {printf("Couldn't open TBB_Squared.Data");exit(999);}

    parallel_pipeline(
        ntokens,
        tbb::make_filter<void,int>(
            filter::serial_in_order, [&i,&pFile](flow_control& fc)->int {
                if (i < NUM_LINES)
                {
                    for (int j = 0; j < LINE_LENGTH; j++)
                    fscanf (pFile, "%d ",&LineIn[i][j]);
                    return i++;
                }
                else
                fc.stop();
                return -1;
            }) &
        tbb::make_filter<int,int>(
            filter::serial_in_order, [](int i)->int {
            parallel_for (size_t(0), (size_t)LINE_LENGTH, [&](size_t j) {
```

## 清单 7-17（续）

```
LineOut[i][j] = sqrt((float)LineIn[i][j]);
    });
    return i;
}) &
tbb::make_filter<int, void>(
    filter::serial_in_order, [&pOutputFile](int i) {
        for (int j = 0; j < LINE_LENGTH; j++)
            fprintf(pOutputFile, "%f ", LineOut[i][j]);
        fprintf(pOutputFile, "\n");
    })
)
```

代码片段 Chapter7\\7-17.cpp

![](img/6cf231bd95f5ddb5207149d4a602ff55_241_0.png)

## 清单 7-18：使用替代 TBB 过滤器

```
tbb::make_filter<int, int>(
    filter::parallel, [](int i) -> int {
        for (int j = 0; j < LINE_LENGTH; j++)
            LineOut[i][j] = sqrt((float)LineIn[i][j]);
        return i;
    })
)
```

代码片段 Chapter7\\7-18.cpp

## 并行化链表

链表由许多通过指针链接在一起的数据节点组成，如图 7-9 所示。迭代空间的结束位置事先未知，必须通过查找 Next 指针中的 NULL 值来检测。链表可以动态插入或删除节点。

![](img/6cf231bd95f5ddb5207149d4a602ff55_241_1.png)

图 7-9：链表结构

清单 7-19 摘录自本章末尾的清单 7-23、7-24 和 7-25，它遍历链表，直到指针 pHead 的值为 NULL。

并行版本使用本章前面描述过的技术。

### 链表的串行迭代

清单 7-19 显示了遍历链表的串行代码。完整版本可在本章末尾的源代码中找到。

```
LISTING 7-19: Serial iteration of linked list

// linked list iteration
void RunThroughLinkedList()
{
    node *pHead = Head;
    while(pHead != NULL)
    {
        Work(pHead);
        pHead = pHead->next;
    }
}

code snippet Chapter7/7-19.cpp
```

### 链表的并行迭代

清单 7-20、7-21 和 7-22 分别展示了如何使用 Cilk Plus、OpenMP 和 TBB 并行化链表迭代。这三个清单遵循相同的策略：

- 链表的迭代是串行执行的。
- 每访问一个节点，就会启动一个运行 Work() 函数的任务。
- 任务可以并行运行。

### 清单 7-20：使用 Cilk Plus 的链表迭代

```
#include <cilk/cilk.h>
// linked list iteration
void RunThroughLinkedList()
{
    node *pHead = Head;
    while(pHead != NULL)
    {
        cilk_spawn Work(pHead);
        pHead = pHead->next;
    }
}

code snippet Chapter7/7-20.cpp
```

### 清单 7-21：使用 OpenMP 的链表迭代

```
// linked list iteration
void RunThroughLinkedList()
{
#pragma omp parallel
{
#pragma omp single
{
    node *pHead = Head;
    while(pHead != NULL)
    {
    #pragma omp task firstprivate(pHead)
    {
        Work(pHead);
    }
    pHead = pHead->next;
    }
}
}
```

代码片段 Chapter7/7-21.cpp

### 清单 7-22：使用 TBB 的链表迭代

```
void RunThroughLinkedList()
{
    tbb::task_group g;
    node *pHead = Head;
    printf("Starting Linked List\n");
    while(pHead != NULL)
    {
        g.run([=] { Work(pHead); });
        pHead = pHead->next;
    }
    g.wait();
}
```

代码片段 Chapter7/7-22.cpp

## 活动 7-1：并行化示例应用程序

在本活动中，您将使用本章描述的一些技术并行化清单 7-23、7-24 和 7-25 中的源代码。

### 构建程序

如果您尚未执行以下操作：

- 1. 将章末的三个文件复制到一个目录中。
- 2. 检查程序是否构建成功：
  icl /O2 main.cpp prime.cpp wtime.c
  (LINUX: icc -O2 main.cpp prime.cpp wtime.c)
- 3. 运行程序并记录程序各阶段之间所花费的时间：

  [ablairch@localhost ssa]$ ./main
  Start of application
  *** glibc detected *** ./main: double free or corruption (top): 0x0000000007078010 ***

### 实现并行性

- 4. 选择一种编程模型，可以是 Cilk Plus、OpenMP 或 TBB。
- 5. 识别程序中的循环，并为每个循环实现并行解决方案。

提示：您可能希望运行 Amplifier XE 进行热点分析，以找出程序中最繁忙的部分。

### 进入下一个模型

- 6. 学习其他编程模型，重复并行化步骤。

## 源代码

使用本章强调的技术，您应该能够加速清单 7-23、7-24 和 7-25 中的源代码。源代码分为三个文件：main.cpp、wtime.cpp 和 prime.c。

代码有些人为，因为它没有做任何特别有用的事情。其唯一目的是为您提供一个“游乐场”来尝试并行化。

使用源代码，您会发现可以使用 Cilk Plus、OpenMP 和 TBB 并行化的循环和链表。活动 7-1 为您提供了一些可尝试的建议。

### 清单 7-23：示例应用程序的串行版本

```
#include <stdio.h>
#include "memory.h"

extern int Prime(int end);
extern int PrimeRecursive(int end);
extern "C" double wtime();

#define PRIME_NUMS 1000000
#define PRIME_NUMS_RECURSE 20000
#define NUM_NODES 5

enum Op { OpPrime,OpPrimeRecursive};
```

![](img/6cf231bd95f5ddb5207149d4a602ff55_244_0.png)





## LISTING 7-23（续）

```cpp
struct node
{
    int ValueIn;
    Op Operation;
    int NumPrimes;
    double Start; // time
    double End; // time
    node *next; // the reference to the next node
    void Init(int v, Op o, node* n) {ValueIn = v; Operation = o; next = n;}
    node() {Start = 0; End = 0; next = NULL;}
};

node List[NUM_NODES];
node * Head;

void Init()
{
    memset(List, '\0', sizeof(List));
    // set up the link
    List[0].Init(PRIME_NUMS, OpPrime, &List[4]);
    List[1].Init(PRIME_NUMS_RECURSE, OpPrimeRecursive, &List[2]);
    List[2].Init(PRIME_NUMS, OpPrime, NULL);
    List[3].Init(PRIME_NUMS_RECURSE, OpPrimeRecursive, &List[1]);
    List[4].Init(PRIME_NUMS, OpPrime, &List[3]);
    Head = &List[0];
}

void Work( node * pHead )
{
    pHead->Start = wtime();
    switch(pHead->Operation)
    {
    case OpPrime:
        pHead->NumPrimes = Prime(pHead->ValueIn);
        break;
    case OpPrimeRecursive:
        pHead->NumPrimes = PrimeRecursive(pHead->ValueIn);
        break;
    };
    pHead->End = wtime();
    printf("Work Time %7.2f\n", pHead->End - pHead->Start);
}

// linked list iteration
void RunThroughLinkedList()
{
    node *pHead = Head;
    while(pHead != NULL)
    {
        Work(pHead);
        pHead = pHead->next;
    }
}

// manual iterations
void RunExplicit()
{
    Work(&List[0]);
    Work(&List[1]);
    Work(&List[2]);
    Work(&List[3]);
    Work(&List[4]);
}

int main()
{
    Init();
    double start = wtime();
    double start_linked_list = wtime();
    RunThroughLinkedList();
    double end_linked_list = wtime();
    RunThroughExplicit();
    RunExplicit();
    double end_explicit = wtime();
    double end = wtime();

    printf("Time through Linked List %7.2f\n"
           "Time through explicit   %7.2f\n"
           "Total Time taken %7.2f\n",
           end_linked_list - start_linked_list,
           end_explicit - start_explicit,
           end - start
          );
}
```

## LISTING 7-24：用于测量耗时的实用程序

```cpp
#ifdef _WIN32
#include <windows.h>
double wtime()
{
    LARGE_INTEGER ticks;
    LARGE_INTEGER frequency;
    QueryPerformanceCounter(&ticks);
    QueryPerformanceFrequency(&frequency);
    return (double) (ticks.QuadPart / (double)frequency.QuadPart);
}
#else
#include <sys/time.h>
#include <sys/resource.h>
double wtime()
{
    struct timeval time;
    struct timezone zone;
    gettimeofday(&time, &zone);
    return time.tv_sec + time.tv_usec*1e-6;
}
#endif
```

![](img/6cf231bd95f5ddb5207149d4a602ff55_246_0.png)

## LISTING 7-25：检查数字是否为质数的代码

```cpp
#include <math.h>
long gPrimes[1000000];

bool isPrimeRecurse(int p, int i=2)
{
    if (i==p) return 1; /*or better if (i*i>p) return 1;
    if (p%i == 0 || p == 1) return 0;
    return isPrimeRecurse (p, i+1);
}

bool isPrime(int val)
{
    int limit, factor = 3;
    limit = (long)(sqrtf((float)val)+0.5f);
    while( (factor <= limit) && (val % factor))
        factor ++ ;
    return (factor > limit);
}

int Prime(int Num)
{
    int NumPrimes = 0;
    for (int i = 3; i <= Num; i += 2 )
    {
        if (isPrime(i))
        gPrimes[NumPrimes++] = i;
    }
    return NumPrimes;
}

int PrimeRecursive(int Num)
{
    int NumPrimes = 0;
    for (int i = 3; i <= Num; i += 2 )
    {
        if ( isPrimeRecurse(i) )
        gPrimes[NumPrimes++] = i;
    }
    return NumPrimes;
}
```

## 摘要

本章展示了，使代码并行并不像最初看起来那么困难。Cilk Plus、OpenMP 和 TBB 都提供了并行化循环、递归调用、代码块和流水线应用程序的方法。

请注意，本章未涉及数据竞争及其处理共享变量的棘手问题。

在前面的章节中，您了解了如何使用 Cilk Plus 中的归约器（reducers）以及 OpenMP 中的私有变量和共享变量来防止数据竞争。下一章将展示如何使用 Intel Parallel Inspector XE 检测内存和线程错误，以及如何在 Cilk Plus、OpenMP 和 TBB 中修复此类错误。

## 检查错误

### 本章内容

- 检测线程错误
- 修复数据竞争
- 检测内存错误
- 控制适当的详细程度
- 创建自定义分析

使用共享内存的多线程很容易导致并行类型错误，例如数据竞争和死锁。解决这些错误往往令人沮丧且耗时，因此在开发早期阶段检测它们至关重要。

您可以使用 Parallel Studio XE 中的几种不同工具来帮助调试并行程序：

- **并行顾问** — Advisor 指导开发者在现有 C/C++ 程序中添加并行性。但是，您需要添加 Advisor 标注来识别可能的并行区域。有关详细信息，请参见第 10 章，“基于 Advisor 的驱动设计”。
- **并行调试器扩展** — 此扩展将用于开发多线程应用程序的并行工具与调试扩展相结合，以允许在调试器中使用并行功能。有关详细信息，请参见第 11 章，“调试并行应用程序”。
- **静态安全分析** — 静态安全分析由编译器执行，通过对源代码的深度分析来识别编码错误和安全漏洞。但是，不会生成最终可执行文件。有关详细信息，请参见第 5 章，“编写安全代码”。

本章描述了 Intel Parallel Inspector XE 的操作，您可以在尝试并行化后使用它来查找线程和内存错误。创建并行程序会引入与并发线程相关的新类型错误的可能性。这些错误可能对并行程序的效率和正确性产生严重后果。如果没有 Inspector XE 之类的工具，这些线程错误可能臭名昭著地难以查找。您还可以使用 Inspector XE 查找多种类型的内存错误。

您已在第 3 章“面向不耐烦用户的 Parallel Studio XE”中使用过 Inspector XE。如果您尚未阅读该章节或尝试过其中的动手活动，现在是个不错的时机。

## 并行 Inspector XE 分析类型

第 3 章描述了使代码并行的四个步骤：分析、实现、调试和调优。在调试步骤中，您必须检查是否已将任何并行类型错误引入程序。这就是可以使用 Inspector XE 的地方。

Inspector XE 具有预定义的分析类型来帮助您（请参见图 8-1）。这些类型分为三类：

- 内存错误分析 — 检测并定位内存泄漏，并查找其他内存问题
- 线程错误分析 — 检测并定位数据竞争和死锁
- 自定义分析类型 — 存储您自己的分析类型

![](img/6cf231bd95f5ddb5207149d4a602ff55_251_0.png)

图 8-1：Inspector XE 的配置分析类型窗口

每种分析类型执行不同范围的分析；范围越广，分析对被测程序运行时间的影响越大。表 8-1 描述了每种范围的可能影响。描述直接摘自“配置分析类型”窗口。

## 表 8-1：每种分析类型的范围

| 范围 | 分析类型 | 对被测程序的影响 |
| :--- | :--- | :--- |
| 最窄 | 检测泄漏<br>检测死锁 | 最大限度地减少系统负载。最大限度地减少执行分析所需的时间。提高分析成功完成的可能性，尤其是在大型应用程序/大型数据集上。 |
| 中等 | 检测内存问题<br>检测死锁和数据竞争 | 增加系统负载。增加执行分析所需的时间。增加分析失败的可能性，因为系统可能会耗尽资源。 |
| 最广 | 定位内存问题<br>定位死锁和数据竞争 | 最大限度地增加系统负载。最大限度地增加执行分析所需的时间。最大限度地增加分析失败的可能性，因为系统可能会耗尽资源。 |

您可以在本章后面的“创建自定义分析”部分中找有关每种分析类型使用的确切选项的更多详细信息。

如果您正在处理非常大的应用程序，最好先使用最窄范围级别进行第一次分析，然后在修复一个范围级别的所有问题后，再进入下一级别。

## 检测线程错误

您已经知道如何运行线程分析会话；您在第 3 章中已经这样做过。使用 Listing 8-4（位于本章末尾），本节提醒您如何查找线程错误。您可以在活动 8-1 和活动 8-2 中亲自尝试此分析。

## 线程问题的类型

Inspector XE 可以报告以下类型的问题：

- 线程信息
- 潜在的隐私侵犯
- 数据竞争
- 死锁

## 线程信息

Inspector XE 提供程序执行期间创建的线程位置和数量的信息；这并不意味着存在问题。通常在并行程序中，一个线程池



创建的线程数量基于机器中的核心数量或用户指定的数量。如果 Inspector XE 报告只创建了一个线程，您可能正在运行串行程序或在单核机器上执行。对于某些并行模型，例如 OpenMP，您还需要专门启用正确的编译器选项以启用并行性。

## 潜在的隐私侵犯

当一个线程访问另一个线程的栈内存时，可能会发生隐私侵犯。Inspector XE 在检测到一个线程的变量被另一个线程访问时会报告潜在问题。这实际上只是一个备注，给出一条建议消息，表明可能存在一些潜在问题；在许多情况下这可能无关紧要。如果没有协议来确保安全访问，访问跨栈数据可能会导致意外行为，包括崩溃。

涉及数据竞争的变量可能是隐私侵犯的原因。在可能的情况下，最好不要允许线程共享栈上的变量。

## 数据竞争

当多个线程试图在没有适当同步的情况下访问同一内存位置时，就会发生数据竞争——例如，当一个或多个线程正在读取变量而另一个线程正在并发写入它时。在写入线程更新变量之前读取该变量的线程将获得与更新后读取该变量的任何线程不同的值。

## 死锁

死锁是一种情况：一个线程正在等待另一个线程释放互斥资源，而与此同时，该线程正在等待第一个线程释放其互斥资源。两个线程都无法完成；因此，发生了死锁。

死锁是多处理中的常见问题，尤其棘手，因为没有通用解决方案来避免它们。

## 涉及死锁的示例应用程序

清单 8-4 中的代码使用近似积分来计算 pi 的值。图 8-2 显示了所使用的原理。通过累加曲线下每个柱子的面积，计算出 pi 的近似值。

该代码使用 OpenMP sections 指令进行并行化；但它包含错误。该代码不旨在展示如何编写良好的多线程代码；相反，它是为了帮助演示您可以在 Inspector XE 中检测到的不同多线程错误。清单 8-4 中的以下行提供了并行性：

- 行 32 — for 循环负责遍历每个柱子。在循环的每次迭代中，计算四个柱子的面积。
- 行 35-63 — OpenMP sections 指令包含两个 section 指令。每个 section 并行运行并计算两个柱子的面积。每个 section 的计算结果通过调用 SafeAdd() 函数来存储。
- 行 10-18 — SafeAdd() 函数将参数 sum1 和 sum2 中的值分别添加到全局变量 gsum1 和 gsum2 中。使用两个 OpenMP 锁 lock1 和 lock2 来保护对这两个全局变量的访问。

我们知道：

```
\int_{0}^{1} \frac{4.0}{(1+x^2)} dx = \pi
```

我们可以将积分近似为矩形之和：

```
\sum_{i=0}^{N} F(x_i)\Delta x = \pi
```

其中每个矩形的宽度为 \(\Delta x\)，高度为区间 i 中点处的 F(x_i)。

![](img/6cf231bd95f5ddb5207149d4a602ff55_254_0.png)

**图 8-2：计算 pi**

由于代码中的编程错误，程序无法正确运行。图 8-3 显示了在您纠正所有错误后程序的输出。

![](img/6cf231bd95f5ddb5207149d4a602ff55_254_1.png)

**图 8-3：应用程序的输出窗口**

## 检测死锁

使用 Inspector XE 检测死锁非常简单。即使死锁没有实际发生，您也应该能够检测到它——也就是说，只要您执行了死锁所在的代码路径。

当您运行清单 8-4 中的 pi 程序时，您会看到日志报告了一个死锁，如图 8-4 所示。

摘要窗口更详细地显示了在清单 8-4 的代码上运行检测死锁分析的结果（参见图 8-5）。报告的两个问题 P1 和 P2 相关。P2 是一个死锁，由问题 P1 中报告的锁层次结构违规引起。代码位置窗格中的代码片段显示了 P2 死锁问题的源。总共检测到六个与死锁相关的观察结果，并标记为 X7 到 X12。

有时您会发现查看时间线视图很有用（参见图 8-6）。您可以通过单击代码位置窗格右上角的时间线选项卡来访问时间线视图。

![](img/6cf231bd95f5ddb5207149d4a602ff55_255_0.png)

**图 8-4：Inspector XE 的日志报告**

![](img/6cf231bd95f5ddb5207149d4a602ff55_255_1.png)

**图 8-5：与 P2 死锁相关的代码片段**

![](img/6cf231bd95f5ddb5207149d4a602ff55_256_0.png)

两个水平条是正在运行的两个线程。四个菱形标记显示六个事件（X7 到 X12）发生的时间。事件 X9 和 X10 位于第一个菱形处。如果将鼠标悬停在菱形标记上，将显示事件名称。如果随后通过查看代码位置窗格中显示的代码（如图 8-5 所示）来检查与这六个事件相关的锁，事件序列如下：

- 第一个事件，X9，线程 0：分配站点 - lock1
- 第二个事件，X10，线程 0：分配站点 - lock2
- 第三个事件，X7，线程 0：锁拥有 - lock1
- 第四个事件，X11，线程 1：锁拥有 - lock1
- 第五个事件，X12，线程 0：锁请求 - lock2
- 第六个事件，X8，线程 1：锁请求 - lock2

您立即应该对所看到的内容产生怀疑：

- 显然两个线程都拥有 lock1（在事件 X7 和 X11 处）。这是不可能的；两个线程不能同时拥有同一个锁。
- 没有线程拥有 lock2，但锁在 X12 和 X8 处被请求。

程序肯定出了严重问题。经过进一步调查，您会发现问题的原因是调用 SafeAdd() 函数时使用锁的顺序。清单 8-4 的行 48 和 61 中锁的顺序被意外交换了：

```
48: SafeAdd(sum1, sum2, lock1, lock2);
61: SafeAdd(sum1, sum2, lock2, lock1);
```

您可以相对轻松地解决死锁问题。如果两个线程以相同的顺序使用相同的锁，则不会发生死锁。通过更改参数 lock1 和 lock2 的顺序，使两次 SafeAdd() 调用都使用相同的顺序，您可以修复死锁：

```
48: SafeAdd(sum1, sum2, lock1, lock2);
61: SafeAdd(sum1, sum2, lock1, lock2);
```

这是一个相对简单的案例。但是，如果没有合适的工具，死锁可能非常难以检测，而 Inspector XE 的使用正是派上用场的地方。

## 活动 8-1：检测和修复死锁

在此活动中，您将使用 Inspector XE 来检测和修复死锁。您可以在 Linux 或 Windows 上运行此活动。

### 生成和运行程序

- 1. 将清单 8-4 中的源代码复制到名为 pi.cpp 的文件中。
- 2. 打开 Intel Parallel Studio XE 命令提示符。
- 3. 使用以下命令生成程序：

### WINDOWS

```
icl /Od /Qopenmp /Zi pi.cpp -o 8-1.exe
```

### LINUX

```
icc -O0 -qopenmp -g pi.cpp -o 8-1.exe
```

- 4. 运行程序：
- 8-1.exe

您应该会看到程序会挂起。

### 检测和修复死锁

- 5. 从命令行启动 Inspector XE GUI：
- inspxe-gui
- 6. 创建名为 Chapter 8 的新项目：
  > 选择 文件 > 新建 > 项目。
  > 在项目属性对话框中，填写应用程序详细信息。
- 7. 执行检测死锁分析：
  > 选择 文件 > 新建 > 分析。
  > 高亮显示 检测死锁 分析。
  > 确保已选择 在死锁时终止 复选框。
  > 单击 开始 按钮。
- 8. 分析显示后，查看报告的问题以确保您理解该问题。
- 9. 通过编辑 pi.cpp 的行 48 和 61 来修复死锁问题，使其如下所示：
- 48:    SafeAdd(sum1, sum2, lock1, lock2);
- 61:    SafeAdd(sum1, sum2, lock1, lock2);
- 10. 重新生成应用程序（参见步骤 3 和步骤 4），然后运行程序。程序应该运行完成而不挂起。
- 11. 重新运行死锁分析（参见步骤 7）。不应报告任何错误。

在此活动中，您使用了检测死锁分析来查找死锁。该程序还存在数据竞争，但未检测到。在活动 8-2 中，您将使用 Inspector XE 来检测和修复数据竞争。





## 检测数据竞争

一旦修复了清单 8-4 中的死锁，就可以通过运行“检测死锁和数据竞争”分析来查找任何数据竞争了。步骤与运行“检测死锁”分析时相同，只是选择不同的预构建分析类型。

### 运行多线程程序

在运行分析之前，应多次运行程序以查看结果是否确定。表 8-2 显示了程序十次运行的圆周率值。在前五次运行中，程序并行运行；在最后五次运行中，通过设置 OMP_NUM_THREADS=1 环境变量仅提供了一个线程。可以看到，当程序使用多个线程运行时，圆周率的值会有所变化。

| 尝试次数 | 值 | OMP_NUM_THREADS |
|---|---|---|
| 1 | 3.1454168877924147000000 | 未设置 |
| 2 | 3.1416167711046907000000 | 未设置 |
| 3 | 3.1415926556670666500000 | 未设置 |
| 4 | 3.1423460759561679000000 | 未设置 |
| 5 | 3.1422475513571029000000 | 未设置 |
| 6 | 3.1415926536418599000000 | 1 |
| 7 | 3.1415926536418599000000 | 1 |
| 8 | 3.1415926536418599000000 | 1 |
| 9 | 3.1415926536418599000000 | 1 |
| 10 | 3.1415926536418599000000 | 1 |

### 分析的初步结果

运行“检测死锁和数据竞争”分析后，应得到与图 8-7 类似的结果。检测到三个数据竞争：P1、P2 和 P3。在突出显示 P1 错误时，可以看到问题与同时读取和写入变量 x1 有关。同样，P2 和 P3 与变量 x2、sum1 和 sum2 有关。

可以通过修改第 35 行来修复这些数据竞争，使每个线程都有 x1、x2、sum1 和 sum2 的私有副本：

```
35: #pragma omp parallel sections private(x1,x2,sum1,sum2)
```

修复问题后，再次运行程序时，您会看到：

- 多次运行程序时，圆周率的值保持不变。
- 重新运行 Inspector XE 分析会给出“未发现问题”的结果。

![](img/6cf231bd95f5ddb5207149d4a602ff55_259_0.png)

图 8-7：解决死锁后揭示了三个数据竞争问题

您可以在活动 8-2 中亲自尝试这些步骤。

## 活动 8-2：检测和修复数据竞争

在本活动中，您将使用 Inspector XE 来帮助检测和修复数据竞争。您可以在 Linux 或 Windows 上运行此活动。

### 构建和运行程序

- 1. 继续使用清单 8-4 的修改版本。此步骤假设您已修复在活动 8-1 中识别的死锁。
- 2. 使用以下命令构建程序 8-2.exe：

### WINDOWS

```
icl /Od /Qopenmp /Zi pi.cpp -o 8-2.exe
```

### LINUX

```
icc -O0 -openmp -g pi.cpp -o 8-2.exe
```

- 3. 多次运行程序以确保其正常工作：

```
8-2.exe
```

- 4. 使用 OMP_NUM_THREADS 环境变量将线程数设置为 1，然后多次运行程序并注意其行为：

### WINDOWS

```
set OMP_NUM_THREADS=1
8-2.exe
```

### LINUX

```
export OMP_NUM_THREADS=1
./8-2.exe
```

### 检测和修复数据竞争

- 5. 在 Inspector XE 中执行“检测死锁和数据竞争”分析（在活动 8-1 中创建的 Inspector 项目中）：
  - 选择“文件” -> “新建” -> “分析”。
  - 突出显示“检测死锁和数据竞争”分析。
  - 单击“开始”按钮。
- 6. 分析结果显示后，查看报告的问题。确保您理解这些问题。
- 7. 通过编辑 pi.cpp 的第 35 行来修复数据竞争，使其如下所示：

```
35: #pragma omp parallel sections private(x1,x2,sum1,sum2)
```

- 8. 重复步骤 2 至 5 以确认已修复数据竞争。

### 控制适当的详细程度

圆周率程序非常小，只有少数几个数据竞争。您的程序中可能有更多错误。分析代码时，需要避免两个极端：

- 未测试所有代码路径
- 收集和/或显示过多信息

### 测试所有代码路径

执行分析时，选择合适的测试数据非常重要，以便执行所有代码路径。您可能会发现测试某些代码相当困难，尤其是当代码位于通常不执行的路径中时（例如，错误处理代码）。为帮助克服这一问题，您可以：

- 在调试模式下构建程序并禁用优化 — 这确保没有任何代码路径被优化掉，所有函数和符号都可用于分析结果。例如，不会发生函数内联。
- 编写测试用例来练习代码中不太明显的路径 — 也就是说，操纵数据以强制程序运行通过代码中晦涩的路径。不要假设某条路径在一般操作中永远不会发生；它们总会发生。
- 执行静态安全分析 — 如第 5 章，“编写安全代码”中所述，这种分析测试代码中的所有路径，尽管它无法检测每种线程问题。只有在实际运行程序时，才能检测出某些问题。

### 避免被数据量压垮

收集的信息越多，分析会话运行的速度就越慢。如果生成的数据过多，分析甚至可能无法完成。可用于减少数据量的策略包括：

- 使用最小测试集。例如，涉及循环时，将循环次数减少到最少。
- 不要使用比需要更高的分析深度。更深层的调查耗时更长并生成更多数据。在预定义分析窗格中，列表中的第一项是开销最低的项目。有关每种分析类型包含的内容的更多信息，请参阅“创建自定义分析”部分。
- 使用一键筛选器显示结果的子集。您可以根据严重性、问题类型、源文件、模块、状态和抑制模式筛选结果。有关一键筛选的更多信息，请参阅第 5 章中的“调查分析结果”部分。
- 在存在大量问题的情况下使用抑制文件，以帮助将信息减少到可管理的部分。

### 使用抑制文件

本章中使用的线程示例相当简单，只产生几个易于管理的错误。在其他更复杂、更广泛的情况下，问题和观察结果的大量数量可能会让您不知所措并感到困惑。您还可能知道某些错误是误报，可以忽略。

### 创建抑制文件

您可以在 Inspector XE 中使用抑制规则来抑制问题和观察结果。实际上，这些规则可以清理问题及其观察事件的概览，使您更容易专注于报告问题的子集。您可以通过使用活动 8-1 的输出来尝试抑制规则（请参阅图 8-7）。

假设您想要抑制第一个数据竞争 P1 的结果。为此，请执行以下步骤：

- 1. 在“问题”窗格中单击数据竞争 P1。
- 2. 在“代码位置”窗格中右键单击第一个观察事件 (x15)，并从下拉菜单中选择“抑制”。
  在“创建专用抑制”窗口（图 8-8）中，已选中三个相关观察结果。仅当所有选定的观察结果都存在时，规则才会生效。您可以选择性地选择是选中所有条目还是仅选中一个条目。
- 3. 注意正在使用的默认文件，default.sup。如果需要，可以将其更改为您自己的文件。
- 4. 单击“创建”按钮。

创建此新抑制规则后，摘要显示将发生更改，如图 8-9 所示。请注意，P1 及其关联的观察结果已被划掉。

![](img/6cf231bd95f5ddb5207149d4a602ff55_262_0.png)

图 8-8：创建专用抑制的弹出窗口

![](img/6cf231bd95f5ddb5207149d4a602ff55_262_1.png)

图 8-9：对第一个数据竞争进行简单抑制

### 删除抑制文件

要删除刚刚创建的专用抑制规则：

- 1. 如前所述，右键单击一个观察结果。
- 2. 在下拉菜单中，选择“不抑制”。
- 3. 在弹出窗口中，选中文件名旁边的复选框并单击“删除”按钮。

删除此抑制规则后，请注意问题 P1 及其关联的观察结果不再被划掉。





## 按类型而非实例抑制

你还可以选择抑制不仅某个类型问题的单次出现，而是该类型的所有出现：

- 1. 在 Problems 窗格中单击第一个数据竞争 (p1)。
- 2. 在 Code Locations 窗格中右键单击第一个观察事件 (x15)，并从下拉菜单中选择 Suppression。
- 3. 在 Create Private Suppression 窗口中，单击行号并选择 * (任意)（参见图 8-10）。
- 4. 单击 Create 按钮。

![](img/6cf231bd95f5ddb5207149d4a602ff55_263_0.png)

图 8-10：抑制所有数据竞争

将创建一条抑制所有数据竞争的新抑制规则。你应当注意，现在所有三个数据竞争问题都已被划掉。创建抑制规则后，下次运行分析时，所有被抑制的问题都将被忽略。

## 更改抑制模式

你可以使用 Project Properties 窗口更改抑制规则的使用方式（参见图 8-11）。Suppression mode 下拉菜单中提供三个选项：

- Do not use suppressions — 如果你想忽略所有抑制，请使用此选项。
- Mark problems — 显示问题及其关联事件，每个项目都会被划掉。
- Delete problems — 这是默认行为。任何与抑制规则匹配的事件都不会显示。不会有任何提示表明它们已被抑制！

> 当使用抑制文件且使用 Delete problems 抑制模式时，几乎无法从任何分析结果中看出某些错误已被删除。强烈建议，作为一项合理性检查，你应始终以 Do not use suppressions 或 Mark problems 为抑制模式运行最终分析。

![](img/6cf231bd95f5ddb5207149d4a602ff55_264_0.png)

图 8-11：更改抑制筛选器的使用方式

抑制已知问题有助于开发。如果你已经知道某些问题，可以抑制它们，这样你就可以专注于并修复那些你未知晓的问题。本章末尾讨论了在 Cilk Plus、OpenMP 和 TBB 中修复数据竞争的不同方法。

本章下一节展示了如何检测内存错误。不过，在阅读之前，你可以使用 Activity 8-3 来尝试抑制文件。

## 活动 8-3：使用抑制筛选器

### 创建抑制规则

- 1. 重复活动 8-1。
- 2. 抑制数据竞争问题 p1：
  - 在 Code Locations 窗格中右键单击其一个观察项。
  - 从下拉菜单中选择 Suppression 选项。
  - 在 Create Private Suppression 窗口中，单击 Create 按钮。

现在第一个数据竞争问题 (p1) 及其观察项应当已被划掉。

*继续*

- 3. 运行新分析：
  - 选择 File > New > Analysis。
  - 高亮显示 Detect Deadlocks and Data Races 分析。
  - 单击 Start 按钮。

你应当注意，之前的所有错误都不再显示。

### 删除抑制规则

- 4. 启动新分析，但在单击 Start 按钮之前，在 Project Properties 窗口中修改抑制模式：
  - 选择 File > New > Analysis。
  - 高亮显示 Detect Deadlocks and Data Races 分析。
  - 单击 Project Properties 按钮。
  - 在 Project Properties 对话框的 Advanced 部分中，将抑制模式设置为 Mark problems，然后单击 OK。
  - 单击 Start 按钮。

- 5. 在新分析中：
  - 在 Code Locations 窗格中右键单击其一个观察项。
  - 从下拉菜单中选择 Do Not Suppress 选项。
  - 在 Delete Private Suppressions 窗口中，选中文件名（位于窗口上半部分）的复选框。
  - 单击 Remove 按钮。

第一个数据竞争问题 (p1) 及其观察项不再被划掉。

- 6. 运行新分析。
  你应当看到 p1 问题现在已显示。

### 按类型抑制

- 7. 删除所有抑制规则（如步骤 4 至 6 所示）。
- 8. 运行新分析，但在单击 Start 之前，请确保 Project Properties 窗口中已选择 Delete problems。
- 9. 抑制所有数据竞争：
  - 选择 p1 数据竞争问题。
  - 在 Code Locations 窗格中右键单击其一个观察项。
  - 从下拉菜单中选择 Suppress 选项。
  - 在 Create Private Suppression 窗口中，单击第一个条目的行号列。这将使你能够访问一个下拉菜单，在其中应选择 * (任意)。
  - 对其余行重复此操作。
  - 单击 Create 按钮。

现在所有数据竞争问题都显示为已划掉。请注意，p1 问题的 Read 观察项未被划掉。这是因为创建抑制规则时，所有行都具有 Write 描述。

- 10. 如果需要，你可以重新创建抑制规则并将 Write 条目更改为 * (任意)，如步骤 9 所示。现在所有观察项都将被抑制。

## 修复数据竞争

在程序中检测到死锁或数据竞争后，你需要修复它们。Cilk Plus、OpenMP 和 TBB 各自都有有助于此的构造。不要忘记，你可以从一个并行模型借用构造并在另一个模型中使用（参见第 1 章中的“选择正确的并行构造”部分）。

你可以使用以下策略来处理数据竞争：

- 使用局部变量而非共享变量。
- 重构代码或更改算法。
- 使用设计为可安全跨线程共享的对象。
- 使用原子操作。
- 使用锁或其他同步构造来强制实现互斥。

在决定使用某个构造之前，你应先看看是否可以通过使用局部变量或重构代码来修复数据竞争问题。

### 使用 Cilk Plus

你可以使用三种不同的 Cilk Plus 对象来处理共享数据：

- Reducers
- Holders
- 自定义 Reducers

本书未介绍自定义 Reducers。有关更多信息，可在随 Intel 编译器分发的在线帮助中查找。

Cilk Plus 没有可用的锁，但你可以使用来自 TBB 的同步对象或操作系统提供的系统锁。

#### Cilk Plus Reducers

Cilk Plus Reducers 是用于解决在并行代码中使用共享变量需求的对象。从概念上讲，Reducer 可以被视为共享变量。但是，在运行时，每个线程都可以访问该变量的自己的私有副本（即 _视图_），并且仅对此副本进行操作。当并行线程结束时，它们对变量的视图结果会异步合并到单个共享变量中。这消除了数据竞争的可能性，而无需耗时的锁。

第 3 章中的清单 3-3 使用 `cilk::reducer_opadd` 来解决由 `sum` 和 `total` 共享变量引起的数据竞争。每种 Reducer 都有自己的默认初始化值，但你可以在声明时自行初始化它们。在清单 3-3 中，这些值被显式设置为零（这也恰好是 `reducer_opadd` 的默认值）：

```
// define check sum and total as reduction variables
cilk::reducer_opadd<long int> sum(0);
cilk::reducer_opadd<double> total(0.0);
```

每种 Cilk Plus Reducer 都有自己的应包含的头文件。对于 `reducer_opadd`，此头文件为：

```
#include <cilk/reducer_opadd.h>
```

要获取归约变量的最终合并值，请使用 `get_value()` 方法：

```
printf("Time Elapsed %10d Msecs Totals%f Check Sum = %1d\n",
(int)elapsedtime, total.get_value(), sum.get_value());
```

如果 Cilk Plus Reducer 库中可用的任何 Reducer 都不符合你的需求，你可以编写自己的 Reducer。有关编写自定义 Reducer 的示例，可在随 Intel 编译器分发的在线帮助中查找。

#### Cilk Plus Holders

Holders 与 Cilk Plus Reducers 类似，可用于提供可在并行代码中使用的变量。但是，Cilk Plus Holders 不会在并行线程之外保留所有视图。将根据 Holder 策略维护一个视图，该策略可以是 `holder_keep_indeterminate`、`include_holder_keep_last`、`holder_keep_last_copy`、`holder_keep_last_swap` 或 `holder_keep_last_move` 之一。有关这些策略的更多信息，请参阅 Intel 编译器在线帮助。模板定义中的默认策略是 `holder_keep_indeterminate`：

```
template <typename Type,
holder_policy Policy = holder_keep_indeterminate,
typename Allocator = std::allocator<Type> >
class holder
{
//etc.
};
```

你可以使用 Holders 来提供线程本地存储的等效功能。你甚至可以用自己的类封装 Holders，以减少需要进行的代码编辑量。第 16 章“并行化旧版代码”中包含定义自己的封装器的示例。





清单 8-1 展示了如何使用 Cilk Plus 持有器以及如何创建自己的包装器。

### 清单 8-1：使用 Cilk Plus 持有器

可在 Wrox.com 上下载

```
1: #include <cilk/holder.h>
2: 
3: cilk::holder<int> g;
4: 
5: // code that uses Cilk Plus holder
6: void test1()
7: {
8:     int i;
9:     g() = 8;
10:    cilk_spawn
11:    {
12:        g()=100;
13:        i = g();
14:    }
15:    g() = 37;
16:    cilk_sync;
17: }
18: 
19: // template for wrapper
20: template <typename T>
21: class myholder
22: {
23:     private:
24:        cilk::holder<T> m_holder;
25:     public:
26:        myholder<T>& operator=(const T &rhs)
27:        {
28:            m_holder() = rhs; return *this;
29:        }
30:        operator T&() { return m_holder(); }
31:     };
32: 
33: // code that uses the wrapper
34: myholder<int> h;
35: void test2()
36: {
37:     int i;
38:     h = 8;
39:     cilk_spawn
40:     {
41:        h=100;
42:        i = h;
43:     }
44:     h = 37;
45:     cilk_sync;
46: }
```

第 3 行声明了一个 cilk::holder，它在 cilk_spawn/cilk_sync 并行代码（第 10–16 行）中使用。请注意，要访问 g 变量的值，必须使用函数运算符：

```
12: g()=100;
13: i = g();
```

在第 34 行，h 变量使用了一个包装器模板，该包装器在第 20–31 行中定义。你会立即注意到，访问 h 变量不需要使用函数运算符：

```
41: h = 100;
42: i = h;
```

cilk::holder 和 myholder 模板都提供了可在并行代码中安全使用的变量。每个并行线程都将这些变量视为其自身的私有变量，不会发生任何数据竞争。

## 使用 OpenMP

OpenMP 提供了多种可用于实现互斥的结构，包括锁、临界区、原子操作和归约子句。

### 使用锁

你在本章前面已经了解过如何使用 OpenMP 锁来强制实现互斥。使用锁时要小心；很容易忘记释放锁。许多程序员更倾向于在代码中不使用任何锁。如果可能，请避免使用锁。

### 使用临界区

以下代码展示了如何使用 #pragma omp critical 构造来保护共享变量。你可以使用此代码替换清单 8-3 中第 10–17 行的现有代码。在此示例中，临界构造已被赋予名称（你可以使用任何名称）。

```
#pragma omp critical(gsum1)
gsum1 += sum1;

#pragma omp critical(gsum2)
gsum2 += sum2;
```

任何没有名称的 #pragma omp critical 语句都会被赋予相同的匿名名称。

### 使用原子操作

以下代码展示了如何使用原子操作来强制实现互斥。你可以使用原子操作来保护内存更新。例如，在变量 gsum1 之前放置 #pragma omp atomic 指令可确保没有数据竞争：

```
#pragma omp atomic
gsum1 += sum1;

#pragma omp critical
gsum2 += sum2;
```

原子操作比使用锁或临界区高效得多。

### 使用归约子句

有关使用 OpenMP 归约子句的示例，请参见第 7 章“实现并行性”中的“并行化循环”部分。

### 使用 TBB

通过使用 TBB 中的算法，你应该能够避免并发访问。TBB 还提供了多种可用于避免数据竞争的并发容器。这些容器与 STL 容器非常相似。

清单 8-2 是使用 tbb::concurrent_queue 的示例。队列首先使用 queue.push() 填充 0 到 99 的值。然后，两个 while 循环（每个循环都嵌入在其自己的 Lambda 函数中）使用 parallel_invoke 并行执行。每个并行线程从队列中弹出值，直到队列为空。如果从队列中返回了一个项目，try_pop() 函数返回 true；否则，返回 false。

### 清单 8-2：使用 TBB 容器

```
1: #include <tbb/tbb.h>
2: #include <stdio.h>
3:
4: int main()
5: {
6:     int a,b;
7:     tbb::concurrent_queue<int> queue;
8:     for (int i = 0; i< 100; i++)
9:         queue.push(i);
10:    tbb::parallel_invoke(
11:    [&] {
12:        while(queue.try_pop(a)) {
13:            printf("%d ",a);
14:        }
15:    },
16:    [&] {
17:        while(queue.try_pop(b)) {
18:            printf("%d ",b);
19:        }
20:    });
21: }
```

在极少数情况下，你可能希望在代码中引入互斥，以防止某些竞争条件或强制执行某些确定性行为。你可以使用 TBB 互斥量和原子操作来强制实现互斥。互斥量的变体包括 spin_mutex、queuing_mutex、spin_rw_mutex 和 queuing_rw_mutex。与所有 C++ 变量一样，互斥量在其声明的作用域内工作。一旦互斥量超出作用域，其析构函数将被调用，从而释放锁。

atomic<> 模板类对单个变量提供单个原子操作。方法包括 read、write、fetch-and-add、fetch-and-store 和 compare-and-swap。

清单 8-3 展示了 tbb::mutex 和 tbb::atomic 的用法。在 cilk_for 循环中，三个变量（a、b 和 c）被递增。变量 a 受 TBB 互斥量 m.lock() 和 m.unlock() 方法的保护；变量 b 被声明为 tbb::atomic 操作；变量 c 没有针对数据竞争的保护。当代码构建并运行时，递增变量的值将打印到屏幕上。所有值都递增 1,000 次，但由于数据竞争，c 的值几乎肯定是错误的。

### 清单 8-3：使用 TBB 锁

```
1: #include <cilk/cilk.h>
2: #include <tbb/mutex.h>
3: #include <stdio.h>
4: int main()
5: {
6:   int a = 0;
7:   tbb::atomic<int> b;
8:   b = 0;
9:   int c = 0;
10: tbb::mutex m;
11:
12: cilk_for(int i =0; i< 10000; i++)
13: {
14:   m.lock();
15:   a++;
16:   m.unlock();
17:   b++;
18:   c++;
19: }
20: printf("a:%d, b:%d, c:%d\n",a,b,c);
21: }
```

## 检测内存错误

Inspector XE 有三种专门用于查找内存错误的预定义分析类型（请参阅图 8-1）：

- 检测泄漏 — 使用此选项可检测分配但从未释放的内存或资源。这是分析范围最窄的类型，对代码的影响最小。对于大型应用程序，最好先使用此类型开始分析。

- 检测内存问题 — 使用此选项可检测内存泄漏（如上一要点所述）以及对内存的无效或未初始化访问。

- 定位内存问题 — 使用此选项可执行最详细的分析。除了检测内存问题外，该分析还对悬空指针（在释放后仍被使用的指针）进行了增强检查，并启用保护区。Inspector XE 在分配的内存末尾添加保护区，以测试任何超出内存块末尾的内存访问。在三种分析类型中，此分析对应用程序的影响最大。对于大型应用程序，由于资源不足，分析可能会失败。

### 内存错误类型

你可以使用 Inspector XE 在并行和非并行代码中检测内存错误。并行程序对内存错误的敏感度可能远高于串行程序。内存错误通常会引入不可预测的行为；当你运行带有内存错误的程序时，问题并不总是显而易见。重要的是，不要忘记对代码运行内存分析。

你可以检测多种类型的内存错误，包括以下几种：

- GDI 资源泄漏 — 当创建图形设备接口 (GDI) 对象但从未删除时会发生这种情况。

- 错误的 memcpy 调用 — 如果使用 `memcpy` 函数和两个重叠的指针，则会发生这种情况。此错误仅在 Linux 系统上检查；在 Windows 上，`memcpy` 指针的重叠被视为安全。

- 无效释放 — 当尝试使用指向未动态分配内存的地址调用释放函数时会发生这种情况。

- 无效内存访问 — 当读取或写入指令引用无效内存时会发生这种情况。例如，当你使用过时或悬空指针时可能会发生这种情况。悬空指针是指已被释放但未设置为 `NULL` 值的指针。

- 无效部分内存访问 — 当访问部分无效的内存块时会发生这种情况。此类错误的原因通常是在动态分配对象之前错误计算了对象的大小。

- 内核资源泄漏 — 当创建内核对象句柄但从未关闭时会发生这种情况。

- 内存增长 — 当在应用程序执行期间分配内存但未释放时会发生这种情况。例如，在循环中持续分配内存而不释放内存会导致内存增长。

- 内存泄漏 — 当分配内存块但从未释放时会发生这种情况。

- 分配/释放不匹配 — 例如，当你尝试使用 `delete` 函数释放使用 `malloc` 函数分配的内存时会发生这种情况。

- 缺少分配 — 当你尝试释放先前已释放的内存块，或释放从未分配过的内存块时会发生这种情况。





- 未初始化的内存访问 — 当你读取未初始化的内存时会发生这种情况（例如，当你动态创建一块内存并在首先初始化其值之前开始从中读取时）。

- 未初始化的部分内存访问 — 当你读取仅部分初始化的内存时会发生这种情况（例如，如果你动态创建一个结构体但仅初始化了部分成员，并开始从其中一个未初始化成员读取）。

## 内存分析示例应用程序

第 8-5 清单（位于章节末尾）展示了一个揭示多种内存错误类型的示例程序。每个潜在的内存错误都已在示例程序中明确注释。该程序包含一个外部循环，其中发生以下操作：

- 第 23 行 — 创建了一个绘图对象，但从未删除。这会造成 GDI 资源泄漏，其中外部循环的每次迭代都会消耗更多用于图形目的的分配资源。最终，这些资源的限制将被耗尽，程序将停止。这类内存错误臭名昭著地难以检测，因为它们不影响程序的正确运行；只有在程序运行一段时间后，图形分配限制才会达到，程序才会停止运行。仅在 Windows 下构建时才包含此代码。

- 第 26 行 — 通过对 calloc 的动态分配调用在堆空间中保留了一块内存区域，并将其用作临时数组以保存后续计算的数据。但是，该空间从未被释放。外部循环的每次迭代都会保留一块新的堆区域而不释放前一个区域。这是一个内存泄漏。除非纠正，否则最终所有堆空间都将被耗尽。同样，此类错误不会影响程序的立即运行；只有在所有堆空间都被耗尽后，程序才会无法继续运行。

- 第 35 行 — 保留了第二块堆空间，并将其用作另一个临时数组。但是，程序使用超出其限制的索引访问该数组（第 40-43 行）。这是一个无效内存访问错误。编译器不会捕获此类指针操作。

- 第 42 行和第 45 行 — 然后释放了这块保留的空间；但是，释放的指针随后被用来访问内存。这是另一个无效内存访问错误。

- 第 47 行 — 然后尝试再次释放第二块保留的空间，这会造成缺失分配错误。虽然这不会影响程序的结果或停止其运行，但它确实会浪费宝贵的执行时间。

- 第 48 行 — 然后使用未初始化的指针来分配内存。这是另一个无效内存访问错误。

由于这些活动位于循环内，任何未得到正确控制的活动都将被检查发现——例如，分配堆空间而没有相应释放该空间。

与之前的线程错误示例一样，检查时建议使用小型代表性数据集。为此，示例程序已被修改为仅运行一次其外部循环。

使用 Inspector XE 的“查找内存问题”分析对示例程序运行新的检查，这是针对内存错误可能进行的最完整、最全面的分析（参见活动 8-4）。

分析成功后，将出现图 8-12 所示的输出。所有六种可能的内存错误都已被记录，在 Inspector XE 输出的“问题”窗格中标记为问题 P1 到 P6。单击每个问题，将在“代码位置”窗格（左下窗格）中显示该问题的相应关联观察事件数据。

![](img/6cf231bd95f5ddb5207149d4a602ff55_274_0.png)

图 8-12：内存错误示例的 Inspector XE 输出

“筛选器”窗格显示问题摘要，包括每种问题的数量。要按类型筛选问题，只需单击其中一种问题类型即可。例如，单击“无效内存访问”将出现图 8-13，该图仅显示无效内存访问错误。这样筛选可以将注意力集中在特定错误类型上，然后再处理其余问题。单击“全部”按钮将重新显示所有内存问题。

![](img/6cf231bd95f5ddb5207149d4a602ff55_274_1.png)

图 8-13：筛选后的内存错误观察

单击“代码位置”窗格中任何事件左侧的方框之一，将显示导致该观察的代码片段。图 8-14 为问题 P4 演示了此过程，其中已选择事件 X4、X6 和 X7。右侧的摘要信息已关闭，以便更好地查看代码。

![](img/6cf231bd95f5ddb5207149d4a602ff55_275_0.png)

图 8-14：与问题 P4 的事件关联的代码片段

或者，你可以通过在“问题”窗格中双击问题本身来揭示相同的代码片段，如图 8-15 所示，其中已选择问题 P1。在此示例中，当尝试释放内存时会出现问题 X2。还显示了执行原始释放的关联事件 X1。显然，你不能释放已经被释放的内存地址。你可以通过删除第二次释放来简单地解决 P1 问题。

P2 问题是一个 GDI 资源泄漏，由 hDefPen（参见第 8-5 清单的第 23 行）反复创建但从未删除引起。由于每次循环迭代都会不断创建新的画笔，图形资源最终可能被耗尽，导致程序失败。此类问题臭名昭著地难以预测。

在此示例中，虽然仅有一个用于测试目的的外部循环，因此泄漏不会导致程序失败，因为关闭应用程序会自动释放其使用的任何资源，但 Inspector XE 仍会将其标记为潜在问题。

图 8-16 显示了与 P2 问题关联的代码片段，清楚地表明画笔创建存在问题。你可以通过在每次循环迭代结束时删除画笔来解决此问题。

![](img/6cf231bd95f5ddb5207149d4a602ff55_276_0.png)

图 8-15：揭示导致 P1 问题的有问题的代码

![](img/6cf231bd95f5ddb5207149d4a602ff55_276_1.png)

图 8-16：揭示导致 P2 问题的有问题的代码

内存泄漏问题同样是由在堆空间中不断保留空间而不释放任何空间引起的。同样，最终所有堆空间都将被耗尽，应用程序将失败。图 8-17 所示的代码片段清楚地显示了问题 P6 的此情况。

![](img/6cf231bd95f5ddb5207149d4a602ff55_277_0.png)

图 8-17：揭示导致 P6 问题的有问题的代码

## 活动 8-4：检测内存错误

在此活动中，你将使用 Inspector XE 来检测和分析一些内存错误。

### 构建和运行程序

- 1. 将第 8-5 清单中的源代码复制到名为 MemoryErrors.cpp 的文件中。
- 2. 打开 Intel Parallel Studio XE 命令提示符。
- 3. 使用以下命令构建程序：
  - WINDOWS
  - icl /Od /Zi MemoryErrors.cpp -D_WINDOWS_ gdi32.lib -o 8-4.exe
  - LINUX
  - icc -O0 -g MemoryErrors.cpp -o 8-4.exe
- 4. 运行程序以确保其正常工作：
  - 8-4.exe
- 5. 从命令行启动 Inspector XE GUI：
  - inspxe-gui
- 6. 创建名为 Chapter 8-memory 的新项目：
  - > 选择“文件” > “新建” > “项目”。
  - > 在“项目属性”对话框中，填写应用程序详细信息。
- 7. 执行“检测内存问题”分析：
  - > 选择“文件” > “新建” > “分析”。
  - > 突出显示“检测内存问题”分析。
  - > 单击“开始”按钮。
  - 结果如图 8-12 所示。
- 8. 显示分析结果后，查看报告的问题。确保你理解这些问题。
- 9. 逐个处理每个问题并在代码中修复它们。在修复问题时，在“摘要”页面上更改其状态：
  - > 突出显示你已修复的问题。
  - > 右键单击并从上下文菜单中选择“更改状态”。
  - > 将状态更改为“已修复”。
- 10. 修复所有问题后，重新构建应用程序（参见步骤 3），并运行新的分析（参见步骤 7）。

## 创建自定义分析

当你为 Inspector XE 选择新分析时，将出现“配置分析类型”窗口。此窗口使你能够选择分析类型并根据自己的要求进行配置。提供了六种分析类型；但是，你也可以创建自己的自定义分析。

要创建自定义分析类型，请在“配置分析类型”窗口中右键单击“自定义分析类型”（参见图 8-18）。

![](img/6cf231bd95f5ddb5207149d4a602ff55_278_0.png)

图 8-18：创建自定义分析类型

你可以选择新的“内存错误”分析或新的“线程错误”分析，也可以复制当前选定的分析。创建新分析时，可以配置多个选项。以下描述直接取自 Inspector XE“自定义分析”对话框中的工具提示：



## 内存错误分析选项

- 检测内存泄漏 — 检测分配了内存块但从未释放的问题。开销极低，尤其是仅选择“删除重复项”时。
- 检测资源泄漏 — 检测创建了内核对象句柄但从未关闭，或创建了GDI对象但从未删除的问题。在分析Windows GUI应用程序时很有用。开销低。
- 检测无效/未初始化访问 — 检测读或写指令引用在逻辑或物理上无效的内存，或读指令访问未初始化内存位置的问题。中等开销。
- 分析栈访问 — 分析线程栈上的无效和未初始化访问。高开销。
- 启用增强的悬空指针检查 — 检测应用程序是否尝试在内存在逻辑上被释放后访问它。中到高开销。
- 重新分配前的字节限制 — 设置Inspector XE推迟返回到可用内存池的内存量。
- 启用保护区 — 如果Inspector XE检测到在分配块末尾之后使用内存，则显示偏移信息。当应用程序出现意外行为或需要更多关于堆分配的上下文来解释无效内存访问问题时很有用。开销低。
- 栈帧深度 — 在分析高度面向对象的应用程序时，高设置很有用。较高的数字不会显著增加开销。
- 删除重复项 — 当未选中时，在时间轴上报告检测到的所有错误实例。开销低。

## 线程错误分析选项

- 检测锁层次违规和死锁 — 当应用程序具有复杂的同步且难以验证正确性，或怀疑存在尚未显现的死锁问题时很有用。除非应用程序有大量锁，否则开销低。
- 死锁时终止 — 如果Inspector XE检测到死锁，则停止分析和应用程序执行。开销低。
- 跨线程栈访问检测 — 为线程访问另一线程栈内存时设置警报机制。开销低。
- 栈帧深度 — 在分析高度面向对象的应用程序时，高设置很有用。数字越高，开销越高。
- 检测数据竞争 — 检测多个线程在没有适当同步的情况下访问同一内存位置，且至少有一次访问是写入的问题。高开销。
- 内存访问字节粒度 — 设置Inspector XE应检测数据竞争的最小内存块的字节大小。
- 检测栈访问上的数据竞争 — 检测栈上变量的数据竞争。
- 删除重复项 — 当未选中时，在时间轴上报告检测到的所有错误实例。开销低。
- 推迟内存检查 — 直到第二个线程访问才为给定块分配影子内存。
- 首次访问时保存栈 — 尽可能报告涉及数据竞争的所有线程的信息。高开销。
- 分配时保存栈 — 识别涉及数据竞争的动态分配内存对象的分配站点。中等开销。

## 源代码

清单8-4包含带有线程错误的程序，用于活动8-1、8-2和8-3。清单8-5包含带有内存错误的程序，用于活动8-4。

```
LISTING 8-4: A program with threading errors
1: #include <stdio.h>
2: #include <omp.h>
3: static long num_steps = 10000 * 4;
4: double step;
5: double gsum1;
6: double gsum2;
7: double gsum3;
8: void SafeAdd(double sum1, double sum2, omp_lock_t &lock1,omp_lock_t &lock2 )
9: {
10:// lock gsum1 and update
11: omp_set_lock( &lock1 );
12: gsum1 += sum1;
13:// lock gsum2 and update
14: omp_set_lock( &lock2 );
15: gsum2 += sum2;
16: omp_unset_lock( &lock2 );
17: omp_unset_lock( &lock1 );
18: }
19:
20:int main()
21:{
22: int i;
23: double x1,x2;
24: omp_lock_t lock1, lock2;
25: gsum1=0.0;
26: gsum2=0.0;
27:
28: omp_init_lock(&lock1);
29: omp_init_lock(&lock2);
30: printf("Calculating PI ...\n");
31: step = 1.0/(double) num_steps;
32: for (i=0;i< num_steps; i+=4)
33: {
34: double sum1,sum2;
35: #pragma omp parallel sections
36: {
37: #pragma omp section
38: {
39:// calculate first bar
40: x1 = (i + 0.5)*step;
41: x1*=x1;
42: sum1 = 4.0/(1.0+x1);
43: }
44:// calculate second bar
45: x2 = (i + 1.5)*step;
46: x2*=x2;
47: sum2 = 4.0/(1.0+x2);
48: SafeAdd(sum1,sum2,lock1,lock2);
49: }
50: #pragma omp section
51: {
52:// calculate third bar
53: x1 = (i + 2.5)*step;
54: x1*=x1;
55: sum1 = 4.0/(1.0+x1);
56: }
57:// calculate fourth bar
58: x2 = (i + 3.5)*step;
59: x2*=x2;
60: sum2 = 4.0/(1.0+x2);
61: SafeAdd(sum1,sum2,lock2,lock1);
62: }
63: }
64: }
65:// calc value of pi
66: double pi = step * (gsum1+gsum2);
67: printf("pi: %2.11f\n",pi);
68: omp_destroy_lock( &lock1 );
69: omp_destroy_lock( &lock2 );
70: }
71: }
```

```
LISTING 8-5: A program with memory errors
1: #include <stdio.h>
2: #include <stdlib.h>
3: #ifdef __WINDOWS__
4: #include <windows.h>
5: #endif
6: #include <omp.h>
7:
8: #define STORESIZE 1000
9: int main( void )
10: {
11:   int i, j;
12:   int * ptr_begin_space;
13:   int * ptr_another_space;
14:   int * ptr = NULL;
15:   #ifdef _WINDOWS_
16:   _HGDIOBJ hDefPen;
17:   #endif
18:
19:   printf( "Detecting Memory Errors >\n" );
20:   for ( i=0; i<1; i++ )
21:   {
22:     #ifdef _WINDOWS__
23:     hDefPen = CreatePen( PS_SOLID, 1, RGB( 255, 255, 255 ) );
24:     #endif
25:
26:     ptr_begin_space = (int *)calloc( STORESIZE, sizeof(int) );
27:     if( ptr_begin_space == NULL )
28:     printf( "Unable to allocate space on iteration %d\n", i );
29:     else
30:     {
31:       for ( j=0; j<STORESIZE; j++ )
32:       *(ptr_begin_space+j) = j;
33:     }
34:
35:     ptr_another_space = (int *)calloc( STORESIZE, sizeof(int) );
36:     if( ptr_begin_space == NULL )
37:     printf( "Unable to allocate space on iteration %d\n", i );
38:     else
39:     {
40:       for ( j=0; j<STORESIZE+1; j++ )
41:       {
42:       ptr_another_space[j] = j;
43:       }
44:     }
45:     free( ptr_another_space );
46:     *ptr_another_space = 7;
47:     free( ptr_another_space );
48:     *ptr = 5;
49:     }
50:   return 0;
51: }
```

## 摘要

消除程序中的死锁和数据竞争等并行类型错误一直是一个主要问题。随着程序变得越来越复杂，查找和消除此类问题的能力变得更加困难。此外，运行并行并发代码时可能产生的所有额外问题也必须克服。解决这些问题的最大障碍是首先找到它们。许多问题在操作上可能很微妙，仅在理想情况下才会出现。能够查找所有这些类型错误的软件工具变得非常宝贵。

Intel Parallel Inspector XE是一个复杂且多功能的工具，能够查找并行和串行程序中广泛的潜在问题。其灵活性和结果呈现方式使其成为开发人员的强大工具。本章展示了Inspector XE的部分功能。第三部分的案例研究将进一步扩展这些功能。

下一章展示如何使用Amplifier XE来调整程序中的并行性。

## 调整并行应用程序

### 本章内容？

- 使用Amplifier XE对并行程序进行性能分析
- 五个调整步骤
- 使用Intel Software Autotuning工具

第6–8章介绍了使代码并行化的前三个步骤——分析、实现和调试。本章讨论了最终挑战——调整并行应用程序，使其负载均衡并高效运行。

本章首先介绍如何使用Amplifier XE检查并行程序的并发性，然后展示如何检测和调整任何同步问题。本章最后介绍了实验性的Intel Software Autotuning工具（ISAT）。

请注意，本章中的所有屏幕截图和说明均基于Windows XE；但是，您也可以在Linux上运行动手活动。

### 简介

Amplifier XE提供两种预定义的分析类型，以帮助调整并行应用程序：

- 并发分析 — 使用此功能来查找正在使用哪些逻辑CPU，发现并行性在何处产生同步开销，并确定进一步并行化的潜在候选项。
- 锁和等待分析 — 使用此功能来识别应用程序在何处等待同步对象或I/O操作，并发现这些等待如何影响程序性能。





In this chapter, you use the Concurrency analysis as the main vehicle for parallel tuning. If your program has a lot of synchronization events, you may find the Locks and Waits analysis useful. Because both of these analysis types run in user mode, you can use them on both Intel and non-Intel processors.

Figure 9-1 shows the different tuning steps carried out in this chapter. You should have already fixed any data races and deadlocks (refer to Chapter 8, “Checking for Errors”) before starting to tune your parallel application.

![](img/6cf231bd95f5ddb5207149d4a602ff55_285_0.png)

## 定义基准

The first step to undertake for any performance tuning is to create a baseline to compare against. Ideally, the baseline test should give the same results each time you run it; otherwise, it would be very difficult to be certain that an improvement in performance is not just due to some random behavior of your program or system.

### 确保一致性

If the program you are testing gives wildly different results, try the following:

- Turn off Turbo Boost, speed-step, and hyper-threading in the BIOS of your computer (but do not turn off multi-core support). These options can cause huge variations from one run to the next of your program. For more discussion on this point, see Chapter 4, “Producing Optimized Code.” Once you have finished performance tuning, you should remember to turn these features back on.
- If possible, disable any antivirus software. If this is not possible, run your program twice after each rebuild. Often the antivirus software will kick in only on the first run of a program.
- Run the program more than once, and take an average result of any timing values.

## 测量性能改进

When tuning parallel programs you need to keep an eye on two things:

- The total time the program runs (assuming time taken is the key performance measure).
- Performance improvements of the parallel part of the program within your code.

In the prime numbers example used in this chapter (ParallelPrime.cpp, from Listing 9-4 at the end of the chapter), three different timing values are available:

- The time it takes to calculate the prime numbers, as printed out in the program.
- The elapsed time, as recorded by Amplifier XE.
- The time taken to execute the parallel region, as recorded by Amplifier XE.

Most of the time you should concentrate on performance improvements of the parallel region, but remember to keep an eye on the other figures as well.

### 使用 Amplifier XE 命令行测量基准

You can use the command-line version of Amplifier XE to profile your code and produce a report. If you like, you can then look at the results generated from the command line with the GUI version of Amplifier XE.

In Activity 9-1 you build and test a program that calculates prime numbers. The program has been parallelized using the OpenMP method. Once the test program has been built, the following command produces a concurrency report, which in this case is the result of running the application on a 12-core machine. Your report may be different.

```
amplxe-cl -collect concurrency ./9-1.exe
100%
Found   13851 primes in   7.7281 secs
Using result path 'C:\CH9\r000cc'
Executing actions  75 % Generating a report
```

| Metric | Value |
|--------|-------|
| Average Concurrency | 0.975 |
| Elapsed Time | 8.028 |
| CPU Time | 55.051 |
| Wait Time | 85.423 |

```
Executing actions 100 % done
```

You can see that:

- The Average Concurrency — the measure of how many threads were running in parallel — is very poor. In fact, the program has effectively been serialized.
- The Elapsed Time — the total time for the program to run — was just over eight seconds. This includes a slight overhead introduced by the act of profiling.

The program has more Wait Time than CPU Time. Wait Time is the amount of time the threads are waiting for a resource. CPU Time is the sum of the time each core has spent executing code.

You can use the Amplifier XE command-line interface to generate a hotspot report. The example shown in Figure 9-2 generates a hotspot report, with the results grouped by openmp-task. This is a convenient way of seeing how much time the parallel for loop (in lines 51-60 of ParallelPrime.cpp) took.

```
amplxe-cl -report hotspots -group-by openmp-task
Using result path `C:\CBPrj000c`
Executing actions 75 % Generating a report
```

| OpenMP Regions | CPU Time | Idle:CPU Time | Poor:CPU Time | Ok:CPU Time | Ideal:CPU Time | Over:CPU Time |
|----------------|----------|---------------|---------------|-------------|----------------|---------------|
| GetPrimes:51-60 | 54.901 | 15.739 | 39.162 | 0 | 0 | 0 |
| [Outside] | 0.150 | 0.150 | 0 | 0 | 0 | 0 |

```
Executing actions 100 % done
```

FIGURE 9-2: A command line hotspot report

Notice that no results folder is passed to Amplifier XE, which causes Amplifier XE to use the most recently generated results.

From the results, you can see the following:

- The parallel region consumes most of the execution time of the program. This is good; it means that any improvement you make in the parallel section of the code will positively impact the performance of the whole program.
- The concurrency rate of the parallel region is Poor. A well-tuned parallel program should have a concurrency of at least Ok.
- For 20 percent of the time, the parallel region is Idle. A well-tuned parallel program ideally should have no Idle time.

## ACTIVITY 9-1: DEFINING A BASELINE

In this activity you build the code from Listings 9-4 and 9-5 and use Amplifier XE to look at how parallel the resulting program is. You can run this activity on Linux or Windows.

### Building and Running the Program

1. Copy the source code in Listing 9-4 into a file named ParallelPrime.cpp, and the source code in Listing 9-5 into a file named wtime.c.
2. Build the program with the following command:

### WINDOWS

```
icl /O2 /Zi /Qopenmp /Obl ParallelPrime.cpp wtime.c -o 9-1.exe
```

### LINUX

```
icc -O2 -g -openmp -inline-level=1 ParallelPrime.cpp wtime.c -o 9-1.exe
```

3. Run the program and record the time taken:

```
9-1.exe
```

4. If the program does not run for about two to three seconds, edit the value in the #define LAST statement in ParallelPrime.cpp and rebuild and run the program until it runs for about two seconds.

```
#define LAST 300000
```

### Using the Command-Line Version of Amplifier XE to Get a Timestamp

5. Start the command-line version of Amplifier XE, and record the elapsed time and average concurrency:

```
amplxe-cl -collect concurrency ../9-1.exe
```

Make a note of the results directory (for example, r000cc). You will need this for Activity 9-2.

6. Generate a report and record the amount of time that is spent in the OpenMP parallel region:

```
amplxe-cl -report hotspots -group-by openmp-task
```

## IDENTIFYING CONCURRENCY HOTSPOTS

Having created a baseline of your parallel application, you can start looking at the performance in more detail by examining how well the program is using the CPU cores. You can try this out for yourself in Activity 9-2.

### Thread Concurrency and CPU Usage

Thread concurrency and CPU usage will help you get a good feel for how parallel your program is.

- Thread concurrency is a measure of how many threads are running in parallel. Ideally, the number of threads running in parallel should be the same as the number of logical cores your processor can support.
- CPU usage measures how many logical cores are running simultaneously.

Figure 9-3 shows the thread concurrency of the application when it is run on a 12-core Windows-based workstation. As you can see, it runs with a low concurrency, with most of the time no threads running concurrently. The concurrency information is split into four regions — Poor, OK, Ideal, and Over — and are colored red, orange, green, and blue, respectively (albeit not shown in the figure).

You can change the crossover point between each region by highlighting and dragging the triangular shaped cursors that are positioned just below the horizontal bar.

![](img/6cf231bd95f5ddb5207149d4a602ff55_289_0.png)

FIGURE 9-3: Concurrency of the Windows application

Figure 9-4 shows the CPU usage of the baseline program on Windows. It shows the length of time when various numbers of CPUs were running concurrently. For example, for almost a second no CPUs were running, and for approximately 1.3 seconds two CPUs were running concurrently. Ideally, there would be a single entry showing 12 CPUs running all the time. In this case you can see that not all the CPUs were in use all the time. The dotted vertical line indicates that the average concurrent CPU usage is almost 7.

![](img/6cf231bd95f5ddb5207149d4a602ff55_289_1.png)

FIGURE 9-4: CPU usage of the Windows application

### Identifying Hotspots in the Code

The Bottom-up view of the analysis shows the main hotspots in the system (see Figure 9-5).

The largest hotspot is the PrintProgress function, with most of the bar colored red. When you tune any parallel code, your goal is to get the colored bar to be green, indicating that the concurrency is ideal.





双击热点将打开热点的源代码视图（参见图 9-6）。

![](img/6cf231bd95f5ddb5207149d4a602ff55_290_0.png)

图 9-5：CPU 使用情况的源代码视图

![](img/6cf231bd95f5ddb5207149d4a602ff55_290_1.png)

图 9-6：代码中最大的热点

请注意以下几点：

- PrintProgress 函数有三个热点，分别位于第 18、19 和 22 行。第 18 行是最大的热点，CPU 时间略超过 46 秒。

- 第 18 行和第 22 行有大量的按利用率计算的等待时间。这将在“分析时间线”一节中详细讨论。

- 右侧的堆栈窗格报告了五个堆栈，当前堆栈对热点的贡献率为 80.2%。如果通过单击箭头（“1 of 5”旁边）在五个堆栈之间切换，则其他堆栈的贡献率分别报告为 10.1%、7.6%、2.0% 和 0.1%。在此程序中，调用堆栈信息对于调优不是必需的，但在分析其他程序时可能会派上用场。

## 活动 9-2：识别并发热点

在此活动中，你将使用 Amplifier XE 的 GUI 版本来查看活动 9-1 的结果。你可以在 Linux 或 Windows 上运行此活动。

- 1. 打开 Amplifier XE 的 GUI 版本，使用你在活动 9-1 的第 5 步中记下的结果目录：
  `amplxe-gui @00cc`
- 2. 在摘要页面查看线程并发直方图和 CPU 使用率直方图。（此页面将在此活动的第 1 步中自动显示。）
- 3. 单击“自底向上”按钮显示自底向上页面，并记下最大的热点。你会发现大多数情况下，热点被识别为 差。（水平条将显示为红色。）
- 4. 查看时间线视图。注意有许多转换线。
  - 突出显示时间线的一小部分。
  - 右键单击并选择“缩放所选内容”。
  - 重复这些步骤，直到可以看到大约十几个转换。
  - 将鼠标悬停在某些转换线上，识别正在发生的转换类型。
- 5. 双击主热点（在顶部窗格中），找出是哪一行代码导致了热点。
- 6. 单击箭头在不同堆栈之间切换，查看其他堆栈对热点的贡献百分比。

## 分析时间线

你可以使用分析的时间线来更好地了解程序的运行情况。图 9-7 显示了基准应用程序的时间线。你可以从显示区域的四个不同部分获取关于程序的更多信息：

- 在线程列表（左侧）中有十二个 OpenMP 工作线程加一个主线程。并非所有工作线程都显示，但你可以通过向下滚动或调整时间线窗格大小来查看它们。
- 每个水平条提供了关于每个线程 *运行时行为* 的更多信息。你可以看到线程何时运行或等待。运行中的线程显示为深绿色，等待中的线程显示为浅绿色。你还可以看到线程之间的转换。转换非常多，以至于整个时间线看起来像一个实心的黄色块。你可以随时通过取消右侧的复选框来关闭转换。
- CPU 使用率图表显示大多数 CPU 始终在使用，但有九个相当有趣的下降点，CPU 使用率在这些点会急剧下降。
- 线程并发条为空（即没有并发）。看来大多数时间，程序是串行运行的——这一事实你已经从摘要分析中知道了。

![](img/6cf231bd95f5ddb5207149d4a602ff55_292_0.png)

### 需要回答的问题

根据时间线中的信息，你需要回答三个问题：

- 为什么有这么多转换线？
- 为什么并发性能这么差？
- CPU 使用率下降的原因是什么？

最后一个问题在“分析算法”一节中得到解答。

当你分析自己的程序时，可能会看到其他需要进一步探索的模式。重要的是，你要确保理解所看到的所有模式。

可以通过放大的时间线视图（参见图 9-8）推断出并发性能差以及大量转换线的原因。任何时候只有一个线程在运行；其他线程都在等待。每个线程之间都有一条转换线。如果将鼠标悬停在转换线上，将显示该转换的详细信息（如图所示），表明涉及一个临界区。

![](img/6cf231bd95f5ddb5207149d4a602ff55_292_1.png)

## 修复临界区热点

如果双击转换线，将显示对象的源代码（即你在图 9-6 中已经看到的相同源代码）。

#pragma omp critical 构造用于保护正在递增的 gProgress 共享变量的读取和写入。如果没有临界区，将会发生数据竞争。使用原子操作可以更高效地递增变量。

以下代码展示了如何使用 #pragma omp atomic 构造来保护 gProgress 的递增。第 19 行读取 gProgress 不需要保护，因为只有在存在不同步的读取和写入时才会发生数据竞争。读取共享变量不会导致数据竞争。

```
// old code
16: #pragma omp critical
17: {
18:     gProgress++;
19:     Percent = (int) ((float)gProgress/(float)Range * 200.0f + 0.5f);
20: }

// new code
16: #pragma omp atomic
17:     gProgress++;
18:
19:     Percent = (int) ((float)gProgress/(float)Range * 200.0f + 0.5f);
20:
```

应用修复后，运行新的分析显示出改进，如表 9-1 所示。该程序现在的耗时大大缩短，代码并行部分使用的 CPU 时间减少了近八倍。你可以尝试活动 9-3 亲自查看这些结果。通常，解决涉及程序众多代码行中仅几行的简单问题，就能带来运行效率的大幅提升。

### 表 9-1：将临界区替换为原子操作的结果

| 指标 | 原始 | 使用原子操作 |
| :--- | :--- | :--- |
| 平均并发度 | 0.975 | 0.715 |
| 耗时 | 8.028 | 2.777 |
| CPU 时间 | 55.051 | 7.441 |
| 等待时间 | 85.423 | 28.418 |
| 并行区域 CPU 时间 | 54.901 | 7.090 |
| 并行区域空闲时间 | 15.739 | 3.432 |

## 活动 9-3：分析时间线

在此活动中，你将使用 Amplifier XE 的 GUI 版本来查看活动 9-1 的时间线，并修复已识别的同步问题。你可以在 Linux 或 Windows 上运行此活动。

- 1. 如果 Amplifier XE 的 GUI 版本尚未打开，请使用你在活动 9-1 的第 5 步中记下的结果目录打开它：`amplxe-gui -r 000cc`
- 2. 单击“自底向上”按钮显示自底向上页面。
- 3. 在时间线窗格中，不断扩展视图，直到能够清晰地看到各个转换线。你应该看到任何时候只有一个线程在运行。
- 4. 将鼠标悬停在转换线上并读取显示的信息。
- 5. 双击转换线，这将带你到达源代码行。
- 6. 在 ParallelPrime.cpp 中，编辑第 16 到 20 行，使其如下所示：
  ```
  #pragma omp atomic
  gProgress++;
  
  Percent = (int) ((float)gProgress / (float)Range * 200.0f + 0.5f);
  
  ```
- 7. 重新生成并运行修改后的程序（参见活动 9-1 的步骤 2–6）。记下结果目录的名称，你将在活动 9-4 中用到它。
- 8. 将活动 9-1 的结果与你的新结果进行比较。你的结果应与表 9-1 类似。

在下一步中，你将探索 CPU 使用率的下降点，这些下降点看起来可能是由程序算法中的缺陷引起的。

## 分析算法

在图 9-7 中，你看到了 CPU 使用率中的九个明显下降点。在添加 #pragma omp atomic 修复数据竞争后，这些下降点不那么明显，但仍然清晰可见（参见图 9-9）。

要查看下降点的原因，请放大并过滤时间线（参见图 9-10）。请注意，右下角的调用堆栈模式已设置为 user + 1，因此也会显示调用热点的函数。你可以看到热点是 printf 函数，它具有较高的按利用率计算的等待时间。请注意，所有线程大多显示为浅绿色，表明它们处于等待状态，只有 OMP 工作线程 #4 在时间线中间显示出一些活动。





![](img/6cf231bd95f5ddb5207149d4a602ff55_295_0.png)

### 图 9-9: 引入原子操作后的时间轴

![](img/6cf231bd95f5ddb5207149d4a602ff55_295_1.png)

### 图 9-10: 检查 CPU 使用率下降

查看 PrintProgress 函数中调用 printf 的代码，你可以看到，每当百分比值是 10 的倍数时，就会调用 printf：

```
21:     if ( Percent % 10 == 0 )
22:         printf( "%s%d%s", CursorBack, Percent );
```

其意图是在工作每增加 10 个百分点后在屏幕上显示进度。

查看时间轴的长度，你可以看到它大约有 0.13 秒长——执行一次 printf 竟然需要这么长时间！你应该怀疑这段代码有问题，并且导致了 CPU 使用率中的九个下降点。

当你发现一段可能导致问题的代码时，可以尝试的一个快速测试是将其注释掉，看看会有什么不同。图 9-11 显示了注释掉第 21 行和第 22 行后的应用程序时间轴。你可以看到 CPU 使用率的下降点已经消失，证实了第 21 行和第 22 行是原因。

![](img/6cf231bd95f5ddb5207149d4a602ff55_296_0.png)

### 图 9-11: 移除 printf 后的应用程序时间轴

Amplifier XE 不会告诉你如何修复程序算法中的问题，但它会让你观察任何异常行为。

在第 21 行和第 22 行中，问题的原因是 printf 不仅在首次达到能被 10 整除的百分比值时被调用，而且会反复调用，直到 Percent % 10 == 0 的求值结果为 false。

通过将代码修改为清单 9-1 的样子（你将在活动 9-4 中执行此操作），printf 应该在每个 10 个百分点的增量时只被调用一次；代码更改已高亮显示：

```
LISTING 9-1: The modified PrintProgress function

12: // Display progress
13: void PrintProgress(int Range)
14: {
15: static int Percent = 0;
16: static int lastPercentile = 0;
17: #pragma omp atomic
18: gProgress++;
19: Percent = (int) ((float)gProgress/(float)Range * 200.0f + 0.5f);
20: if ( Percent % 10 == 0 )
21: {
22: // we should only call this if the value is new!
23: if(lastPercentile < Percent / 10)
24: {
25: printf("%s%d%s", CursorBack, Percent);
26: lastPercentile++;
27: }
28: }
29: }
```

## 活动 9-4: 分析算法

在此活动中，你将使用 Amplifier XE 的 GUI 版本来检查活动 9-1 的时间轴，并修复已识别的同步问题。你可以在 Linux 或 Windows 上运行此活动。

### 检查 CPU 使用率下降

- 1. 打开 Amplifier XE 的 GUI 版本，使用你在活动 9-3 的步骤 8 中记下的结果目录。（你应该将 `r000cc` 替换为你的结果目录名称。）
  `amplxe-gui r000cc`

- 2. 单击 Bottom-up 按钮显示 Bottom-up 页面。

- 3. 在 Timeline 窗格中：
  - 选择 CPU 使用率中的一个下降点。
  - 右键单击并选择 Zoom in and Filter by Selection。
  - 将调用堆栈模式（见屏幕右下角）更改为用户 "functions + 1"。
  
  你应该会发现，所选时间轴中涉及的函数是 `printf`，大多数线程处于等待状态。

- 4. （可选）如果你愿意，可以通过注释掉 `ParallelPrime.cpp` 的第 21 行和第 22 行，然后重新生成并重新运行分析来证明 `printf` 函数是问题所在。

### 纠正问题

- 5. 在 `ParallelPrime.cpp` 中编辑 `PrintProgress` 函数，使其与清单 9-1 相同。

- 6. 重新生成并运行修改后的程序（参见活动 9-1 的步骤 2–6）。

- 7. 打开 Amplifier XE 的 GUI 版本，使用你在步骤 6 中记下的结果目录。（你应该将 `r000cc` 替换为你的结果目录名称。）
  `amplxe-gui r000cc`

- 8. 单击 Bottom-up 按钮显示 Bottom-up 页面。查看时间轴。CPU 使用率的下降点应该已经消失。

## 进行进一步分析和调优

你已经对代码进行了一些分析并修复了两个编程问题。在修复了 `PrintProgress` 中的两个问题后，新的并发分析将揭示代码的另一部分 `GetPrimes$omp$parallel_for@85` 作为最大的并发热点（参见图 9-12）。

![](img/6cf231bd95f5ddb5207149d4a602ff55_298_0.png)

### 图 9-12: 新的并发热点

在 Bottom-up 页面中双击热点 `GetPrimes$omp$parallel_for@57` 会发现，该热点位于函数 `GetPrimes` 的临界区中，如图 9-13 所示。请注意，由于前面各节所做的更改，图中的行号不再与清单 9-4 的行号匹配。`GetPrimes` 函数在 `Start` 值和 `End` 值之间的每个偶数上递增，并通过调用 `IsPrime` 函数来测试每个数字是否为素数。

![](img/6cf231bd95f5ddb5207149d4a602ff55_298_1.png)

### 图 9-13: 新并发热点的源代码

临界区应用于第 57 行，其中全局变量 `gNumPrimes` 被递增，然后用作索引，以便将当前素数（保存在变量 `i` 中）存储到全局数组 `gPrimes` 中。

到现在你应该知道如何修复这个问题了——使用原子指令而不是 `#pragma omp critical`。通过将该行拆分为两行，你可以将 `#pragma omp critical` 应用于 `gNumPrimes` 的递增：

```
// old code
56:         #pragma omp critical
57:             gPrimes[gNumPrimes++] = i;

// new code
56:         #pragma omp atomic
57:     gNumPrimes++;
58:     gPrimes[gNumPrimes] = i;
```

实现此代码后，新的分析显示性能有进一步提升。表 9-2 显示了过去三次代码更改中并行区域的性能改进情况。

### 表 9-2: 性能改进

| 版本 | 并行区域耗时（秒） | 注释 |
| :--- | :--- | :--- |
| 原始 | 8.308 | |
| #1 | 2.847 | 在 `PrintProgress` 中将 `critical` 替换为 `atomic` |
| #2 | 0.403 | 重写 `PrintProgress` |
| #3 | 0.015 | 在 `GetPrimes` 中将 `critical` 替换为 `atomic` |

图 9-14 显示了并行区域的时间轴。水平条中较深的部分表示线程运行的时间。线程的每个起点和终点都错开；当你看到这种模式时，可能意味着还有进一步调优的空间。

![](img/6cf231bd95f5ddb5207149d4a602ff55_299_0.png)

### 图 9-14: 调优前的并行区域时间轴

你可以将 `schedule` 子句与 `#pragma parallel for` 一起使用，以尝试改进负载平衡。（`schedule` 子句在第 7 章“实现并行性”中已讨论。）

大多数开发人员会尝试不同的 `schedule` 子句，并保留产生最佳结果的那个。清单 9-2 显示了 `GetPrimes` 函数的新列表，其中包含之前的更改和添加的 `schedule` 子句。使用 ISAT 工具来找到调度类型和块大小的最佳组合。你将在本章后面阅读更多关于 ISAT 的内容。

### 清单 9-2: 带有 schedule 子句的 GetPrimes 函数

```
void GetPrimes(int Start, int End)
{
    // Make Start to always be an even number
    Start += Start % 2;

    // If Start is 2 or less, then just record it
    if (Start <= 2) gPrimes[gNumPrimes++] = 2;

    #pragma omp parallel for schedule(guided, 512) num_threads(12)
    for (int i = Start; i < End; i += 2)
    {
        if (IsPrime(i))
        {
            #pragma omp atomic
            gNumPrimes++;
            gPrimes[gNumPrimes] = i;
        }
        PrintProgress(End-Start);
    }
}
code snippet Chapter9-9-2.cpp
```

图 9-15 显示了 schedule 子句的结果。请注意以下几点：

- 所有线程在大约同一时间停止运行。
- 并行区域的长度现在更短了（0.010 秒，而之前为 0.015 秒）。
- 线程的启动仍然是错开的。每个线程启动之间大约有 1ms 的延迟（0.001 秒）。这可能是 OpenMP 运行时的一个特性，无法更改。

![](img/6cf231bd95f5ddb5207149d4a602ff55_300_0.png)

### 图 9-15: 调优后的并行区域时间轴





## 使用其他视角

迄今为止，您使用的唯一分析类型是并发分析。在此分析中，您可以更改视角，以不同的侧重点查看捕获的信息。

图 9-16 显示了可用的视角：

- 热点
- 按 CPU 使用率划分的热点
- 按线程并发性划分的热点
- 锁和等待

您可以通过单击旋转器图标来访问此菜单。在您的 Amplifier XE 版本中，可能还有其他视角可用。

![](img/6cf231bd95f5ddb5207149d4a602ff55_301_0.png)

图 9-16：切换视角的菜单

## 使用锁和等待分析

除了更改视角外，您还可以使用其他分析类型。使用锁和等待分析将比并发分析中可用的锁和等待视角提供稍多一点的信息。

以下是从命令行运行锁和等待分析的示例：

```
amplxe-cl -collect locksandwaits ./9-1.exe
1008
Found 13851 primes in 7.6617 secs
Using result path 'C:\dv\CH9\Release\r0011w'
Executing actions 0 % Finalizing results
Executing actions 75 % Generating a report
-------
Summary

Average Concurrency: 0.912
Elapsed Time: 7.940
CPU Time: 53.586
Wait Time: 85.153
Executing actions 100 % done
```

运行锁和等待分析后，您可以使用 Amplifier XE 的 GUI 版本查看结果：

```
amplxe-gui r0011w
```

图 9-17 显示了使用锁和等待分析对清单 9-4 中的应用程序（不包括您之前所做的所有更正）进行的分析。此分析与并发分析之间的一个区别在于，热点是使用同步对象呈现的。列出的前两个同步对象都是临界区。请注意，前四个对象的自旋时间被着色。自旋线程是指在紧密循环中执行代码、等待某些资源可用的线程。在线程自旋期间，它会消耗 CPU 时间，但不会执行任何有用的工作。Amplifier XE 会对这些值着色，以警告您这些值过高。

![](img/6cf231bd95f5ddb5207149d4a602ff55_302_0.png)

图 9-17：锁和等待分析的热点

## 其他分析类型

您还可以使用其他分析类型来帮助调优应用程序。除了本章中提到的用户分析类型外，您还可以使用热点分析（在第 6 章“在哪里并行化”中描述）和基于事件的采样（在第 12 章“使用 VTune Amplifier XE 进行基于事件的分析”中描述）。

## 活动 9-5：进一步分析和调优

在此活动中，您将修复代码中的同步开销，然后调优 OpenMP 并行循环。

### 分析新热点

- 1. 使用您已打开的 Amplifier XE 并发分析（来自活动 9-4），单击“自底向上”按钮并检查热点。
- 2. 双击最大的热点并确认它位于 GetPrimes 函数中。
- 3. 在 ParallelPrime.cpp 中，编辑 GetPrimes 函数，使其如下所示。（您的行号可能不同。）

```
// old code
56: #pragma omp critical
57: gPrimes[gNumPrimes++] = i;

// new code
56: #pragma omp atomic
57: gNumPrimes++;
58: gPrimes[gNumPrimes] = i;
```

- 4. 重新生成并运行修改后的程序（参见活动 9-1 的步骤 2–6）。Amplifier XE 会自动创建一个新的结果文件夹——请记下其名称。
- 5. 打开 Amplifier XE 的 GUI 版本，使用您在步骤 4 中记下的结果目录。（您应将 `r000cc` 替换为您的结果目录名称。）
  amplxe-gui r001cc
- 6. 通过单击“自底向上”按钮显示“自底向上”页面。查看并行区域所花费的时间。它应该比活动 9-4 的结果短大约 20 倍。

### 调优 OpenMP 并行循环

- 7. 展开时间线，仅显示并行区域。请注意，线程的开始和结束位置是错开的。
- 8. 在 ParallelPrime.cpp 中，编辑 GetPrimes 函数，向 `#pragma omp parallel for` 循环添加 `schedule` 子句（使其与清单 9-2 相同）。
- 9. 重新生成并运行修改后的程序。（参见活动 9-1 的步骤 2–6。）
- 10. 打开 Amplifier XE 的 GUI 版本，使用您在步骤 9 中记下的结果目录。（您应将 `r000cc` 替换为您的结果目录名称。）
  amplxe-gui r002cc
- 11. 通过单击“自底向上”按钮显示“自底向上”页面。展开时间线，仅显示并行区域。您应该注意以下几点：
  - 运行的线程大约在同一时间完成。
  - 并行部分的执行时间比您在步骤 7 中看到的更短。

## 使用 Intel 软件自动调优工具

Intel 软件自动调优工具 (ISAT) 是一种实验性工具，您可以使用它自动调优 Cilk、OpenMP 和 TBB 并行代码。您可以从 http://software.intel.com/en-us/articles/intel-software-autotuning-tool 下载该工具。撰写本文时，ISAT 仅可在 Linux 环境中使用，尽管它最终也可能适用于 Windows。

ISAT 通过自动搜索对并行性能有重大影响的程序参数的最优值来工作。参数包括 OpenMP 方法中的调度策略和粒度、TBB 方法中的任务粒度以及矩阵密集型应用程序中的缓存阻塞因子。

您可以通过在现有代码中插入 pragma 形式的指令来控制应调优哪些代码。

ISAT 生成两个输出：

- 自动添加最佳调度参数的源代码
- 所有结果的图表（参见图 9-18）

![](img/6cf231bd95f5ddb5207149d4a602ff55_304_0.png)

图 9-18：ISAT 结果的可视化

来源：INTEL

清单 9-3 显示了添加到 ParallelPrime.cpp 代码中的 ISAT 分析 pragma。第一个 pragma，#pragma isat tuning scope...，告诉 ISAT 要调优的代码的开始和结束名称（分别为 M_begin 和 M_end）。pragma 中的三个变量设置了用于调度类型、块大小和线程数的值范围。有关更多信息，请参阅随 ISAT 分发的帮助。

### 清单 9-3：添加了 ISAT 宏的代码

```
// NOTE: this pragma is written on ONE line
#pragma isat tuning scope(M_begin, M_end) measure(M_begin, M_end)
variable($omp_schedule_type, {static,dynamic,guided})
variable($omp_schedule_chunk, range(5, 10, 1, pow2))
variable($omp_num_threads, range(1, $NUM_CPU_THREADS, 1)) search(dependent)

// go through all numbers in range and see which are primes
void GetPrimes(int Start, int End)
{
    // Make Start to always be an even number
    Start += Start & 2;

    int Range = End - Start;
    // if start is 2 or less, then just record it
    if(Start<=2) gPrimes[gNumPrimes++]=2;

#pragma isat marker M_begin
#pragma omp parallel for
    for (int i = Start; i <= End; i += 2 )
    {
        if( IsPrime(i) )
        {
            #pragma omp atomic
            gNumPrimes++;
        }
        gPrimes[gNumPrimes] = i;
    }
    PrintProgress(Range);
}
#pragma isat marker M_end

code snippet Chapter9/9-3.cpp
```

## 源代码

清单 9-4 是一个调优不佳的并行程序实现，用于计算两个值 FIRST 和 LAST 之间的素数个数。在计算值的过程中，程序会打印状态消息。该消息以 10% 的间隔更新。清单 9-5 是一个计时实用程序，用于测量程序运行时间。

### 清单 9-4：计算素数的并行程序

```c
1: #include <stdio.h>
2: #include <math.h>
3: extern "C" double htime();
4: #define FIRST 30000
5: #define LAST 500000
6: #define CursorBack \b\b\b\b
7: // globals
8: int gProgress = 0;
9: int gNumPrimes = 0;
10: int gPrimes[10000000];
11:
12: // Display progress
13: void PrintProgress(int Range )
14: {
15: int Percent = 0;
16: #pragma omp critical
17: {
18: gProgress++;
19: Percent = (int)(((float)gProgress/(float)Range * 200.0f + 0.5f);
20: }
21: if (Percent % 10 == 0 )
22: printf("%s%3d%%", CursorBack,Percent);
23: }
24:
25: // Test to see if a number is a prime
26: bool IsPrime(int CurrentValue)
27: {
28:
29: int Limit, Factor = 3;
30: if (CurrentValue == 1 )
31: return false;
32: else if (CurrentValue == 2 )
33: return true;
34:
35: Limit = (long)(sqrtf((float)CurrentValue)+0.5f);
36: while ((Factor <= Limit) && (CurrentValue % Factor))
37: Factor++;
38:
39: return (Factor > Limit);
40: }
41:
42: // Go through all numbers in range and see which are primes
43: void GetPrimes(int Start, int End)
44: {
45: // Make Start to always be an even number
46: Start += Start %2;
47:
48: // If start is 2 or less, then just record it
49: if(Start<=2) gPrimes[gNumPrimes++]=2;
50:
```





## 清单 9-4（续）

```
51: #pragma omp parallel for
52: for ( int i = Start; i <= End; i += 2 )
53: {
54: if ( IsPrime(i) )
55: {
56: #pragma omp critical
57: gPrimes[gNumPrimes++] = i;
58: }
59: PrintProgress(End-Start);
60: }
61: }
62: 
63: int main()
64: {
65: double StartTime = wtime();
66: GetPrimes(FIRST, LAST);
67: double EndTime = wtime();
68: 
69: printf("\nFound %d primes in %7.4f secs\n",
70: gNumPrimes,EndTime - StartTime);
71: }
```

代码片段 Chapter9\\ParallelPrime.cpp

## 清单 9-5：查找当前时间的函数

```
#ifdef _WIN32
#include <windows.h>
double wtime()
{
LARGE_INTEGER ticks;
LARGE_INTEGER frequency;
QueryPerformanceCounter(&ticks);
QueryPerformanceFrequency(&frequency);
return (double) (ticks.QuadPart/(double) frequency.QuadPart);
}
#else
#include <sys/time.h>
#include <sys/resource.h>
double wtime()
{
struct timeval time;
struct timezone zone;
gettimeofday(&time, &zone);
return time.tv_sec + time.tv_usec*1e-6;
}
#endif
```

代码片段 Chapter9\\wtime.c

## 摘要

本章展示了如何使用 Amplifier XE 来帮助调优并行程序。使用 Amplifier XE 的预定义分析类型，你可以快速了解程序展现出的并发程度，并观察任何同步对象的性能表现。

本章中的示例使用了 OpenMP，但你也可以使用 Amplifier XE 对 Cilk Plus、TBB 和原生线程代码进行性能分析。

下一章展示了如何使用 Intel Parallel Advisor 在代码中建模并行性。

## 10

## 基于 Parallel Advisor 的设计

## 本章内容

- 使用 Parallel Advisor
- 调查应用程序
- 添加注释
- 评估适用性
- 检查正确性
- 从注释转向并行实现

本章介绍了一种使用 Intel Parallel Advisor 的并行开发周期。Advisor 通过在程序员实际在代码中实现并行性之前，对该行为进行建模（模拟）来揭示并行性的潜在成本和收益，从而帮助程序员提高生产力。

## 使用 Parallel Advisor

Advisor 帮助你解决的问题是将现有的 C/C++ 程序并行化，以获得并行加速比。Advisor 的价值在于提高生产力；它使你能够快速且轻松地尝试在哪里添加并行性，以便生成的程序既正确又能展示出有效的性能改进。这些实验是通过建模并行性的效果来执行的，而无需添加实际的构造。

Advisor 是一种经过时间验证的成功并行化代码的方法论，并附带一组用于提供程序信息的工具。Advisor 有几个相关角色：

- 一种设计工具，协助你做出良好决策，将串行算法转换为使用多核硬件
- 一种并行建模工具，使用串行代码中的 Advisor 注释来计算如果按照用户插入的注释指定，该代码并行执行时可能会发生什么
- 一种方法论和工作流程，用于教育用户使用并行编程的有效方法

并行化的目标是在你的串行程序中发现潜伏的并行程序。并行性可能隐藏起来，是因为串行程序过于受限——例如，具有读写全局变量，这些变量对串行代码没有问题，但会阻碍并行性。

Advisor 不是自动并行化工具。它面向的代码比简单的循环嵌套更大、更杂乱。相反，它会引导你完成必须做出的一系列决策，并在每个步骤提供关于程序的数据。总之，Advisor 提供了一种轻量级的方法论，让你能够轻松地在不同位置尝试并行性。

你在 Advisor 中的并行实验可能全部失败，但这可能是一种因祸得福——你可以避免浪费时间试图并行化本质上是串行的算法。你可能需要调查可以并行化的替代算法，或者只是让程序保持串行并调查串行优化。

## 谁可以使用 Advisor？

- 架构师——设计在哪里引入并行性可以提供最佳投资回报率（ROI）：以合理的开发成本获得性能改进。
- 开发人员——发现并行化机会并修改程序，使其具备并行就绪能力。当预测存在并行加速比且不存在预测的数据共享（正确性）问题时，程序即具备并行就绪能力。

Advisor 中的关键技术是使用串行程序的并行建模。你并没有实际向代码中添加并行性——你只需指示想要在哪里添加它，Advisor 工具就会建模该并行代码的行为。与必须立即添加并行构造相比，这是一个巨大的优势。你的仍然是串行的程序不会因为错误且可能是非确定性的并行执行（例如任务间未受保护的数据共享）而崩溃或产生错误结果。测试套件会生成相同的结果，因为你的串行程序不会显示由于并行性导致程序部分以不同顺序运行而引起的非确定性。这还使你能够在程序仍为串行时，对其进行重构以消除数据共享错误并使其具备并行就绪能力。

与直接立即添加并行构造相比，Advisor 确实存在一些缺点：

- 你必须添加注释来描述想要在哪里尝试并行性。稍后，你将它们转换为并行构造。
- 分析（建模）假任务对共享内存的使用的正确性可能比程序的正常执行时间慢得多。你不仅使用 Debug 构建，而且 Correctness 工具还必须在程序运行时对每个加载和存储进行插装和跟踪，以检测这类错误。但它的优势在于能够相对快速地发现使用传统调试技术难以发现的问题。
- > 工具分析你正在运行的程序，因此它们只告诉你程序实际执行的部分。但是，如果你尝试立即引入并行性，也会遇到同样的限制。

## 了解 Advisor 工作流程

Intel Parallel Advisor 会引导你完成一系列步骤（参见图 10-1）。在实践中，程序员通常会在某些步骤之间来回切换，直到取得良好结果。

![](img/6cf231bd95f5ddb5207149d4a602ff55_312_0.png)

图 10-1：五步 Advisor 工作流程

Advisor 工作流程选项卡会引导你完成这些步骤，并以蓝色突出显示当前步骤（参见图 10-2）。Start 按钮用于启动每个分析，Update 按钮用于重新运行分析工具。你可以按蓝色右箭头按钮查看结果。

以下五个基本步骤可帮助你发现隐藏的并行程序：

1. 使用 Survey 工具确定程序花费大部分时间的位置。
2. 将 Advisor 注释插入源代码，以向 Advisor 工具指示你可能希望在哪里使用并行性。
3. 使用 Suitability 工具确定这些位置是否会提供合适的并行加速比。
4. 使用 Correctness 工具发现这种并行性会出现哪些数据依赖和共享数据问题，然后修复它们。你能否正确地从串行程序中“拆分”出并行程序？如果你修改了注释或源代码，需要重新运行 Suitability 和 Correctness 工具。
5. 通过用并行构造替换注释，将串行程序转换为并行程序。

现在你有了并行程序，可以应用 Parallel Studio 的其余部分。

![](img/6cf231bd95f5ddb5207149d4a602ff55_312_1.png)

图 10-2：Advisor 工作流程选项卡





你可以遵循多种策略来调查多个并行区域（站点）机会：

- > 深度优先 — 在选择另一个区域之前，先让一个区域经过所有步骤；你可以专注于一个代码区域的行为。
- > 广度优先 — 让所有区域一起经过这些步骤；你可以专注于每个工具提供的目的和信息。
- > 修改后的深度优先 — 让每个区域经过最终正确性检查步骤，然后将所有区域一起转换为并行构造；你的程序尽可能长时间保持串行，从而保留相同测试套件结果的优势。

## 查找文档

Advisor 提供大量文档，你可以通过以下任一方式访问：

- > 帮助 ➤ Intel Parallel Studio 2011 ➤ 并行工作室帮助 ➤ Advisor 帮助
- > 帮助 ➤ Intel Parallel Studio 2011 ➤ 入门 ➤ Advisor 教程
- > Workflow 选项卡及其指向 Advisor 帮助的热链接
- > Visual Studio 上下文相关的 F1 帮助
- > 在任何 Advisor 报告中右键单击，并选择“下一步我该做什么？”

## NQueens 示例程序入门

本章使用随 Advisor 附带的 NQueens 示例程序来演示 Advisor 的工作原理。清单 10-1 显示了两个函数，setQueen() 和 solve()，它们是分析的重点。

```
LISTING 10-1: The setQueen() and solve() functions

void setQueen(int queens[], int row, int col)
{
    int i = 0;

    for (i=0; i<row; i++) {
        // vertical attacks
        if (queens[i]==col)
            return;
        // diagonal attacks
        if (abs(queens[i]-col) == (row-i) )
            return;
    }

    // column is ok, set the queen
    queens[row]=col;

    if (row==g_nsize-1)
    {
nroOfSolutions ++;

} else {
    // try to fill next row
    for (i=0; i<q_nsize; i++)
        setQueen(queens, row+1, i);
    }
}
}

void solve(int size)
{
    q_nsize = size;

    for(int i=0; i<q_nsize; i++)
    {
        // create separate array for each recursion
        int* pNQ = new int[q_nsize];

        // try all positions in first row
        setQueen(pNQ, 0, i);

        delete pNQ;
    }
}
```

NQueens 程序计算在 n×n 棋盘上放置 n 个皇后且互不攻击的方法数。它会打印结果和已用时间。该程序中 n 的默认值为 13。NQueens 算法按以下方式进行。solve() 函数中的循环在第一行的每一列放置一个皇后，然后调用 setQueen() 函数在剩余行中放置皇后。setQueen() 函数尝试在下一行的每一列放置一个皇后。如果“不合适”，setQueen() 会转到下一列。如果还有更多行，它会在下一行上递归调用自身；否则，已找到一个解，全局变量 nroOfSolutions 加 1——在这些情况下，setQueen() 也会转到下一列。

你可以在 Parallel Studio 2011 安装文件夹（通常为 C:\Program Files\Intel\Parallel Studio 2011）的 Samples\<locale> 文件夹中找到随 Advisor 附带的 nqueens_Advisor.zip 文件。将文件解压到可写文件夹。启动 Visual Studio 2005、2008 或 2010，打开该文件夹中的解决方案文件 nqueens_Advisor\nqueens_Advisor.sln；对于 VS 2008 或 2010，.sln 文件将被转换——遵循向导的说明。

图 10-3 显示了 Advisor 工具栏，它出现在 Visual Studio 工具栏区域。它是调用 Advisor 和 Advisor 工具的几种方式之一。

你应该从打开 Workflow 选项卡开始。除了使用工具栏外，你还可以从 Workflow 选项卡启动三个分析工具，方法是单击相应的按钮，或选择 VS Tools ▶ Intel Parallel Advisor 2011。

![](img/6cf231bd95f5ddb5207149d4a602ff55_314_0.png)

## 调查站点

回顾第 1 章“当今的并行”中关于 Amdahl's Law 的讨论，该定律指出并行加速度受程序保持串行部分的执行时间限制。显而易见的结论是，你需要发现串行程序花费最多时间的地方，并将重点放在那里，以找到最有效的并行加速度。

这就是调查工具帮助你完成的工作：它运行并分析程序，以显示程序花费时间的位置。

在这一步中，你的目标是找到候选并行区域。你来做决定——调查工具提供计时信息，并帮助你浏览程序。你可能已经心中有了候选区域，但无论如何都要运行 Survey 分析，以便获得关于程序各部分花费时间的定量数据。

如果你正在进行串行优化，你会找到具有最高自身时间的热点，并减少那里的时间（即，通过减少执行的指令数量）。查看其他位置对串行执行时间没有帮助！

相比之下，在进行并行优化时，你不需要只关注热点——你还可以沿着从应用程序入口点到热点的循环和函数调用链，寻找具有高总时间的候选并行区域，即在那里及在被调用函数中（包括热点）花费的时间。这是因为并行优化的目标是将执行时间（执行的指令）*分布*到尽可能多的任务/核心上。并行程序通常比串行程序执行更多的指令（由于任务开销），但它消耗的*已用时间*更少，因为工作在多个核心上同时分布在多个任务中。

## 运行 Survey 分析

要运行 Survey 分析，首先构建程序的发布配置。为了获得最佳结果，打开调试信息，以便调查工具可以访问符号，并关闭内联，以便源级调用链中的所有函数都出现在 Survey 报告中。Survey 分析开销很低——它允许程序以接近全速执行——因此请使用按正常方式使用程序的数据集。使用 Advisor 工具栏、Workflow 选项卡或 Tools Intel Parallel Advisor 2011 菜单启动 Survey 分析。

## Survey 报告

NQueens 的 Survey 报告有几个列（参见图 10-4）：

- **函数调用站点和循环** — 从主入口点开始的调用/循环链（左上角）。所有不同的链都会出现，按总时间最高排序在顶部。你可以使用 [+] 或 [-] 分别打开/关闭调用链。
- **总时间百分比（和总时间）** — 分别表示在函数或循环及从此位置调用的所有函数中花费的已用时间百分比和实际时间（用于估计并行区域可能覆盖的时间）。
- **自身时间** — 仅在函数或循环中花费的已用时间（用于查找热点）。
- **源位置** — 函数或循环的文件名和行号。

![](img/6cf231bd95f5ddb5207149d4a602ff55_316_0.png)

**图 10-4：** NQueens 的 Survey 报告

### 查找候选并行区域

基本策略是沿着“函数调用站点和循环”列中的热点调用/循环链，从左上角向右下角查找候选并行区域：

- > 数据并行性 — 循环可能是有希望的并行区域，因为如果循环体的每个实例都可以是一个任务，那么你自然会创建大量任务（每次迭代一个任务）来分布执行。这就是为什么 Survey 报告同时显示循环和调用。
- > 任务并行性 — 或者（或在同一调用/循环链上作为候选循环的补充），查找一个具有高总时间的函数 F，它直接调用几个也具有高总时间的函数 G 和 H——例如，F: 60%，G: 40%，H: 20%。对 G 和 H 的调用可以放在两个不同的任务中并行执行，假设 G 和 H 是“独立”的。这可以提供似乎仅限于 2 个核心的扩展（但请参见以下“嵌套并行性”要点）。
- > 嵌套并行性 — 同一调用链上有几个候选区域；内部并行区域“嵌套”在外部并行区域中。例如：
  - >> 几个直接嵌套的循环。如果你选择外层的 m 次迭代和内层的 n 次迭代作为任务，将会有 m*n 个并行任务执行内层循环的主体。
  - >> 递归函数中的任务并行性。例如：
    ```
    Qsort (array) {
        Partition array into [less_eq_array, "center" element, greater_array];
        Qsort(less_eq_array);
        Qsort(greater_array);
    }
    ```

使用任务并行性时，两个递归 Qsort 调用发生在不同的任务中。在递归的每个级别，你会得到 2、4、8、16、... 个并行任务。因此，使用这种递归



分解并不限于固定数量的任务，即使您在源代码中只看到两个任务。

- 容易情况和困难情况 — 如果您能找到覆盖总时间 90% 的候选并行区域，情况可能不错。相比之下，如果您有十个各覆盖 10% 时间的候选项，您可能需要更加努力才能获得完整的并行加速比。

## 调查源代码窗口

在调查报告中双击循环或函数调用将打开调查源代码窗口，该窗口显示源代码以帮助您确定这是否是一个良好的并行站点（参见图 10-5）。显示的信息包括：

- 总时间 — 显示在函数中花费的总时间。值仅出现在某些语句上。
- 循环时间 — 表示循环中所有语句的总时间。该值出现在循环中的某个语句上，通常是循环标题。
- 带循环的调用堆栈 — 显示使用的调用链。您可以通过单击相应的堆栈条目，导航到堆栈中不同位置的源代码。

![](img/6cf231bd95f5ddb5207149d4a602ff55_317_0.png)

图 10-5：调查源代码窗口

在调查源代码窗口中双击以打开相应文件的 Visual Studio 编辑器。从编辑器返回到调查报告，请选择当前 Visual Studio 项目的 My Advisor Results 选项卡，或单击 Workflow 选项卡中“1. Survey Target”部分的箭头图标。要从调查源代码返回到调查报告，请单击调查报告按钮或箭头图标。

## 调查分析的工作原理

启动调查分析时，它会运行当前程序。它会偶尔对程序执行位置进行采样，计算调用链，并记录链上位于循环中的位置。程序完成后，分析会对样本进行缩放以确定自时间和总时间，按最高总时间对调用/循环链进行排序，并显示调查报告。由于调查报告采用粗粒度采样，因此程序通常几乎没有减速。粗粒度采样已足够，因为调查报告试图识别高频事件：热点和热调用链。

## 活动 10-1：调查 NQueens 应用程序

在本活动中，您将在 NQueens 应用程序的串行版本上运行调查分析，并检查生成的报告。

- 1. 解压缩并打开随 Parallel Studio 2011 提供的 NQueens 示例的副本。您应该在 `C:\Program Files (x86)\Intel\Parallel Studio 2011\Samples\en_US\nqueens_Advisor.zip` 或 `C:\Program Files\Intel\Parallel Studio 2011\Samples\en_US\nqueens_Advisor.zip` 中找到该项目。请注意，该解决方案包含三个项目：1_nqueens_serial、2_nqueens_annotated 和 3_nqueens_cilk。
- 2. 将 1_nqueens_serial 项目设置为启动项目，并生成其发布配置。
- 3. 不调试运行项目：窗口显示 13 个皇后的结果，并告知经过的执行时间。
- 4. 在程序上运行调查分析。
- 5. 探索调查报告。
  - a. 打开和关闭调用/循环链。
  - b. 转到调查源代码窗口，然后返回。
  - c. 转到调查源代码窗口和编辑器，然后返回。
- 6. 在 nqueens_serial.cpp 文件中选择一些候选并行区域，并粗略估算在 4 个核心上的并行加速比。例如，如果您选择一个总时间占 40% 的循环，假设完美缩放，则在 4 个核心上将耗时 10%，加上剩余串行部分的 60%，即 (100%)/(10%+60%) = 1.4x)。
- 7. 额外加分：查找潜在（递归）嵌套并行的情况。

## 注释您的代码

您通过在程序中添加*注释*来向 Advisor 传达您想要尝试候选并行区域的位置。本节描述注释模拟的并行模型、常见注释及其可表示的并行构造，以及如何将它们添加到程序中。请记住，Advisor 是在不同位置尝试并行性的一种廉价方法。注释成本低廉 — 随意尝试！

Advisor 的适用性和正确性工具会运行您的串行程序，并*模拟*如果按照注释指定并行运行时的行为 — 也就是说，它们假装程序正在并行运行。

### 站点注释

Advisor 工具通过以下 Advisor 注释模拟分叉-合并并行性：

- **ANNOTATE_SITE_BEGIN(<same site name>);** — 执行此注释后，随后创建的任务属于此站点，并假装与该站点的其他任务并行运行。这类似于假想的“分叉”点，但任务在执行 ANNOTATE_TASK_BEGIN 之前不会被创建。
- **ANNOTATE_SITE_END(<same site name>);** — 执行 SITE_END 是此站点中创建的所有任务的“合并”点；执行假装在此处等待，直到所有拥有的任务都已完成 — 也就是说，任务*不*与 SITE_END 之后相同语法级别的代码并行运行。请注意，如果站点（动态地）嵌套在另一个站点中，嵌套站点的任务可能与属于父站点的其他任务并行运行。
- **ANNOTATE_TASK_BEGIN(<task name>);** — 执行 TASK_BEGIN 假装从这里到匹配的 ANNOTATE_SITE_END(<same task name>); 执行的代码与属于拥有站点的其他“任务”并行执行。
- **ANNOTATE_TASK_END(<same task name>);** — 执行 TASK_END 模拟相应命名任务的执行完成。

分叉-合并并行性足以模拟 Intel Cilk Plus、OpenMP 以及 Intel 线程构建块 (TBB) 中的大多数并行算法。以下是并行区域的一些 Advisor 注释示例：

- **循环并行性** — 要模拟循环所有迭代的循环体可能并行执行（也称为*数据并行性*）：

```
ANNOTATE_SITE_BEGIN(big_loop);
for (i = 0; i < n; ++) {
    ANNOTATE_TASK_BEGIN(loop);
    Statement1;
    ...
    Statementk;
    ANNOTATE_TASK_END(loop);
}
ANNOTATE_SITE_END(big_loop);
```

- **任务并行性** — 要模拟两个 Qsort 调用可能并行执行。请注意，此示例也使用递归：

```
// Qsort sorts the array a in place, and uses modeled recursive parallelism
void Qsort(array a) {
    if (a is small enough, sort it directly and return.
    // Otherwise, pick an element e from array a.
    // Rearrange the elements such that it is partitioned in 3 parts
    //   L = array elements e; elements > e]
    // Let array less_eq_qsort be a reference to the first partition of a
    // Let array greater_qsort be a reference to the last partition of a
    // Recursively apply Qsort to each of these array references, in parallel.
    ANNOTATE_SITE_BEGIN(qsort);
        ANNOTATE_TASK_BEGIN(qsort_low);
            Qsort(less_eq_qsort);
        ANNOTATE_TASK_END(qsort_low);
        ANNOTATE_TASK_BEGIN(qsort_high);
            Qsort(greater_qsort);
        ANNOTATE_TASK_END(qsort_high);
    ANNOTATE_SITE_END(qsort);
}
```

- **嵌套并行性** — 此示例摘录自随 Advisor 提供的 Tachyon 光线跟踪示例：

```
// Inner loop nest (simplified) from Ray Tracing sample program tachyon_Advisor.
// Two nested loops on y and x, each inner iteration renders
// one pixel in a rectangular grid.
// Processing one pixel is independent of every other pixel, so they
// can all be done in parallel. This is modeled using nested parallelism.
ANNOTATE_SITE_BEGIN(allRows);
    for (int y = 0; y < stopY; y++){
        ANNOTATE_TASK_BEGIN(eachRow);
        ANNOTATE_SITE_BEGIN(allColumns);
            for (int x = startX; x < stopX; x++) {
                ANNOTATE_TASK_BEGIN(eachColumn);
                color_t c = render_one_pixel (x, y, .);
                put_pixel(c);
            ANNOTATE_TASK_END(eachColumn);
            }
        ANNOTATE_SITE_END(allColumns);
        ANNOTATE_TASK_END(eachRow);
    }
ANNOTATE_SITE_END(allRows);
```

## 锁注释

锁注释可用于假装保护多个任务对共享数据的访问。请注意，通常只有在运行正确性工具并发现需要修复的未受保护的数据共享情况后，才会添加锁注释。





> ANNOTATE_LOCK_ACQUIRE (<address>) ; — 任务执行此注释后，建模假装没有其他任务可以进入由相同地址的 LOCK_ACQUIRE 保护的区域——也就是说，同一时间只能有一个任务执行任何受保护的区域。

> ANNOTATE_LOCK_RELEASE (<address>) ; — 执行此注释结束对应于 <address> 的锁定区域——也就是说，建模可以假装另一个“等待”任务可以进入受保护的区域。

The following example shows how to protect the incrementing of a shared variable inside a task using lock annotations:

以下示例展示了如何在任务内部使用锁注释来保护共享变量的递增：

```
ANNOTATE_LOCK_ACQUIRE(0); // zero is a convenient address
shared_variable ++;
ANNOTATE_LOCK_RELEASE(0);
```

Although the preceding examples show paired site and task annotations that match statically in the source code, the paired annotations actually must match at execution time, because they have their parallel modeling effect at run time. So, if multiple execution paths are exiting such a region, it is necessary to have multiple “closing” annotations (two lock-releases in this case):

虽然前面的示例显示源代码中静态匹配的成对站点和任务注释，但成对注释实际上必须在执行时匹配，因为它们在运行时具有并行建模效果。因此，如果有多个执行路径退出此类区域，则需要有多个“关闭”注释（在此例中为两个锁释放）：

```
static int my_lock;
ANNOTATE_LOCK_ACQUIRE(&my_lock);
if (shared_variable == 0) {
    ANNOTATE_LOCK_RELEASE(&my_lock);
    return;
}
shared_variable++;
ANNOTATE_LOCK_RELEASE(&my_lock);
```

Some other special-purpose annotations are explained in the Advisor documentation.

Advisor 文档中解释了其他一些特殊用途的注释。

## Adding Annotations

## 添加注释

Advisor has some features to simplify adding annotations to your code in the editor. Note that you make the decisions about parallel regions; Advisor helps you generate the correct syntax. To add annotations, follow these steps:

Advisor 在编辑器中提供了一些功能，以简化向代码添加注释。请注意，您负责决定并行区域；Advisor 帮助您生成正确的语法。要添加注释，请执行以下步骤：

1. Navigate to the location in the source file where you want to insert annotations: for example, double-click a line in the call-loop chain in the Survey Report to see the Survey Source window, and double-click again to reach the editor.

1. 导航到源文件中要插入注释的位置：例如，双击 Survey Report 中调用-循环链中的一行以查看 Survey Source 窗口，然后再次双击以到达编辑器。

2. Use the mouse (left-click and drag) to select a code region to be surrounded by an annotation pair.

2. 使用鼠标（左键单击并拖动）选择要由注释对包围的代码区域。

3. Right-click and select Intel Parallel Advisor 2011.

3. 右键单击并选择 Intel Parallel Advisor 2011。

4. You can select one of the annotation types displayed in Figure 10-6. This will cause the annotation pair to be entered into the source around the selected code, with a unique name chosen as the argument.

4. 您可以选择图 10-6 中显示的一种注释类型。这将导致注释对被插入到所选代码周围的源代码中，参数为所选的唯一名称。

![](img/6cf231bd95f5ddb5207149d4a602ff55_321_0.png)

FIGURE 10-6: The Annotation menu in the editor

图 10-6：编辑器中的注释菜单

Alternatively, select Annotation Wizard, which guides you through several steps for selecting annotation kinds and argument names. It also explains the semantics of the selected annotation kind. Figure 10-7 shows the Annotation Wizard, where Annotate Task has been selected as the annotation type from the pull-down menu. The two panes show what the code will look like near the ANNOTATE_TASK_BEGIN and ANNOTATE_TASK_END annotations.

或者，选择注释向导，它将引导您完成几个步骤以选择注释类型和参数名称。它还解释了所选注释类型的语义。图 10-7 显示了注释向导，其中从下拉菜单中选择了“Annotate Task”作为注释类型。两个窗格显示了 ANNOTATE_TASK_BEGIN 和 ANNOTATE_TASK_END 注释附近的代码外观。

![](img/6cf231bd95f5ddb5207149d4a602ff55_322_0.png)

### FIGURE 10-7: The Annotation Wizard window

### 图 10-7：注释向导窗口

Recall that if the flow of control can leave a region by different paths (for example, a return), it may be necessary to have multiple ending annotations. The Annotation Wizard does not handle this case, so you will need to recognize this situation and insert the additional *END annotation by hand.

请记住，如果控制流可以通过不同路径（例如 return）离开区域，则可能需要多个结束注释。注释向导不处理此情况，因此您需要识别此情况并手动插入额外的 *END 注释。

Annotations are actually C/C++ macros that expand into calls to null functions with special names; the Advisor tools recognize the names and model the corresponding behavior. And because annotations are just macros, you can employ any C/C++ compiler to build your annotated program.

注释实际上是 C/C++ 宏，会展开为带有特殊名称的空函数调用；Advisor 工具识别这些名称并建模相应的行为。由于注释只是宏，您可以使用任何 C/C++ 编译器来构建带注释的程序。

Every source file using annotations needs to include the file advisor-annotate.h, which defines the annotation macros:

每个使用注释的源文件都需要包含文件 advisor-annotate.h，该文件定义了注释宏：

```
#include "advisor-annotate.h"
```

The Annotation Wizard in the editor can help with this step. This include file is located in the directory $(ADVISOR_2011_DIR)/include, so you also need to add this include path to the Additional Include Directories in Build Configurations under Properties > C/C++ > General for all projects and configurations using annotations.

编辑器中的注释向导可以帮助完成此步骤。此包含文件位于目录 $(ADVISOR_2011_DIR)/include 中，因此您还需要为所有使用注释的项目和配置，将此包含路径添加到“属性” > “C/C++” > “常规”下的“生成配置”中的“附加包含目录”。

## ACTIVITY 10-2: ADDING ANNOTATIONS TO NQUEENS

## 活动 10-2：向 NQueens 添加注释

In this activity you add annotations to the NQueens application.

在此活动中，您将向 NQueens 应用程序添加注释。

1. In the `1_nqueens_serial` project, enter the VS editor on a source file and use the Annotation Wizard to add several annotation kinds. Use the editor's Undo command to remove them.

1. 在 `1_nqueens_serial` 项目中，在源文件上打开 VS 编辑器，并使用注释向导添加几种注释类型。使用编辑器的“撤销”命令将其删除。

2. In the same project, add site and task annotations for all the candidate parallel regions you selected in Activity 10-1. Add the `include` file to the source file(s). Also add the include path to the build configurations. Build the program and correct any compilation errors.

2. 在同一项目中，为您在活动 10-1 中选择的所有候选并行区域添加站点和任务注释。将 `include` 文件添加到源文件中。还要将包含路径添加到生成配置。构建程序并更正任何编译错误。

3. One way of parallelizing NQueens is to select the loop in the `solve()` function as a parallel site. It covers 100 percent of the Total Time, so it has the potential for being a good site. The source file `nqueens_serial.cpp` in project `1_nqueens_serial` contains commented-out annotations at this loop, as well as a commented out `#include` of `advisor-annotate.h`. Uncomment this code, add the include path to the build configurations, and then rebuild the project.

3. 并行化 NQueens 的一种方法是将 `solve()` 函数中的循环选为并行站点。它覆盖了 100% 的总时间，因此有可能成为一个好的站点。项目 `1_nqueens_serial` 中的源文件 `nqueens_serial.cpp` 在此循环处包含被注释掉的注释，以及被注释掉的 `advisor-annotate.h` 的 `#include`。取消注释此代码，将包含路径添加到生成配置，然后重新生成项目。

4. Alternatively, move to the `2_nqueens_annotated` project, which already has annotations added at this site (see the `nqueens_annotated.cpp` file). Set this as the startup project and build it. This project is used in the next two sections.

4. 或者，移动到 `2_nqueens_annotated` 项目，该项目已在此站点添加了注释（请参阅 `nqueens_annotated.cpp` 文件）。将其设置为启动项目并生成它。此项目将在接下来的两个部分中使用。

### CHECKING SUITABILITY

### 检查适用性

Suitability analysis provides coarse-grained speedup estimates for the annotated code. The purpose of the performance information is to guide your decisions about these sites:

适用性分析为带注释的代码提供粗粒度加速度估计。性能信息的目的是指导您对这些站点的决策：

- If the estimate is good, keep going with this site.
- If the estimate is bad, either adjust the site or abandon the experiment.

- 如果估计良好，请继续使用此站点。
- 如果估计不佳，请调整站点或放弃实验。

In either case, you have made progress with a small expenditure of effort because you are using modeling.

无论哪种情况，您都已使用建模，以较小的精力投入取得了进展。

You can answer other questions. Does the performance match your expectations from the Survey Report? Are there parallelization-related performance issues (for example, overhead items)?

您可以回答其他问题。性能是否符合您从 Survey Report 中的预期？是否存在与并行化相关的性能问题（例如开销项）？

If you have fixed correctness issues by adding locks or restructuring the code (on the previous iteration through the Advisor workflow), the projected parallel performance may have changed since the last time you ran the Suitability analysis. So, you need to run it again after modifying your annotations or your code.

如果您通过添加锁或重构代码（在之前的 Advisor 工作流迭代中）修复了正确性问题，那么自上次运行适用性分析以来，预计的并行性能可能已发生变化。因此，在修改注释或代码后，您需要再次运行它。

### Running a Suitability Analysis

### 运行适用性分析

To run a Suitability analysis, begin by building a release configuration of your program (similar to a Survey analysis, but the program now has annotations) and use the same data set. Start the Suitability analysis from the Advisor toolbar, Workflow tab, or from the Tools menu. The Suitability tool runs the program, analyzing what its performance characteristics might be. There is typically less than a 10 percent slowdown compared to normal program execution. However, if many task instances have a small number of executed instructions, the modeling overhead could be higher and the accuracy of the estimates may suffer. For example, if the average time for tasks is less than 0.0001 seconds (displayed in the Selected Site pane), the instrumentation overhead in the Suitability tool may cause the predicted speedups to be too small.

要运行适用性分析，首先构建程序的发布配置（类似于 Survey 分析，但程序现在带有注释）并使用相同的数据集。从 Advisor 工具栏、工作流选项卡或“工具”菜单启动适用性分析。适用性工具运行程序，分析其性能特征可能是什么。与正常程序执行相比，通常减速不到 10%。但是，如果许多任务实例的已执行指令数量较少，建模开销可能更高，估计的准确性可能会受到影响。例如，如果任务的平均时间小于 0.0001 秒（在“所选站点”窗格中显示），适用性工具中的插桩开销可能导致预测的加速度过小。

### The Suitability Report

### 适用性报告

The Suitability Report for NQueens appears in Figure 10-8. It displays the following panes of information. All performance data consists of modeled estimates about how the program might behave if it were parallel.

NQueens 的适用性报告显示在图 10-8 中。它显示了以下窗格的信息。所有性能数据都由关于程序如果并行化后可能表现的建模估计组成。

- **All Sites** — Summarizes performance information about parallel sites and the whole program and contains:

- **所有站点** — 总结关于并行站点和整个程序的性能信息，并包含：

- **Maximum Program Gain For All Sites** — The speedup of the whole program due to all sites, for the current Target CPU Number.

- **所有站点的最大程序增益** — 由于所有站点而带来的整个程序的加速度，针对当前目标 CPU 数量。

- A list of each site with their individual Maximum Site Gain (speedup), contribution to Maximum Total Gain of the program, Average Instance Time, and Total Time.

- 每个站点的列表，包含其各自的最大站点增益（加速度）、对程序最大总增益的贡献、平均实例时间和总时间。

- **Model parameters** — Drop-down lists for changing the Target CPU Number and Threading Model. You can select different values to see how the results behave.

- **模型参数** — 用于更改目标 CPU 数量和线程模型的下拉列表。您可以选择不同的值以查看结果的变化情况。

- **Selected Site** — Shows details about the currently selected site in the All Sites pane. The information includes:

- **所选站点** — 显示“所有站点”窗格中当前所选站点的详细信息。信息包括：

- **Scalability of Maximum Site Gain graph** — A log-log graph of the site's maximum gain versus the number of CPUs. Each vertical bar shows the range of values for that number of cores, and the ball on the bar shows the estimate with the current set of model parameters and parallel choices.

- **最大站点增益可扩展性图** — 站点最大增益与 CPU 数量的对数-对数图。每个垂直栏显示该核心数量的值范围，栏上的球显示当前模型参数和并行选择下的估计值。

- **Green area** — Good speedup (linear, or close to linear scaling)!

- **绿色区域** — 良好的加速度（线性或接近线性缩放）！

- **Yellow area** — Some speedup but there may be opportunities for improvement.

- **黄色区域** — 有一些加速度，但可能存在改进机会。

- **Red area** — No (or negative) speedup; may need significant effort to improve, or perhaps this site should be abandoned.

- **红色区域** — 无（或负）加速度；可能需要大量努力来改进，或者也许应该放弃此站点。

- A list of tasks and locks associated with the current site along with performance information such as maximum, average, and minimum times.

- 与当前站点关联的任务和锁列表，以及最大值、平均值和最小值等性能信息。

- **Changes I will make to this site to improve performance.** Lists five parallel choices you make about sites, tasks, and locks. This area of the pane indicates if any of these items impact performance, and if so, Advisor may recommend how to reduce the impact and what speedup might be achieved. You can change a choice by clicking in the corresponding box. (Click the underlined name for additional documentation.)

- **我将对该站点进行的更改以改进性能。** 列出您关于站点、任务和锁所做的五个并行选择。窗格的此区域指示这些项目中的任何一项是否影响性能，如果是，Advisor 可能会建议如何减少影响以及可能实现的加速度。您可以通过单击相应的框来更改选择。（单击下划线名称以查看其他文档。）

- **Reduce Site Overhead** — The time to create and complete a parallel site.

- **减少站点开销** — 创建和完成并行站点的时间。

- **Reduce Task Overhead** — The time to start and stop a task.

- **减少任务开销** — 启动和停止任务的时间。

- **Reduce Lock Overhead** — The time to acquire and release a lock.

- **减少锁开销** — 获取和释放锁的时间。





- 减少锁竞争 — 一个任务在等待另一个任务释放锁时所花费的时间。

- 启用任务分块 — 将多个任务合并为一个任务，以减少任务开销（例如，在并行化循环中，在一个任务内执行多个连续的迭代）。几个并行框架，例如 Intel Cilk Plus、Intel TBB 和 OpenMP，默认执行任务分块。

![](img/6cf231bd95f5ddb5207149d4a602ff55_325_0.png)

图 10-8: NQueens 的适用性报告

双击站点或任务名称，将在适用性源代码窗口中显示相应的源代码。单击适用性报告可返回适用性报告。

摘要报告中提供了所有注释的摘要。这在后面的章节“替换注释”中有说明。示例见图 10-13。

## 并行选择

本节描述了适用性报告中所选站点窗格的并行选择框的含义和效果。

图 10-9 显示了带有锁注释的程序的所选站点窗格。在可扩展性图中，表示当前估计收益的球位于红色区域，意味着没有加速比。但是，条形图延伸到绿色区域，并表明性能取决于右侧列出的并行选择，存在一定范围。特别是，Advisor 显示，如果选择减少锁竞争，可以实现 5.35x 的加速比，并且还建议你这样做。

图 10-10 显示了单击减少锁竞争框后的结果。图中的球现在位于绿色区域，表示非常好的加速比。通过单击该框，您已同意在转换为实际并行构造时采取一些行动来减少锁竞争。请注意，Advisor 只预测减少锁竞争的效果——您有责任在以后添加并行代码时实施该决定。

![](img/6cf231bd95f5ddb5207149d4a602ff55_326_0.png)

图 10-9: 在做出并行选择之前的所选站点窗格

![](img/6cf231bd95f5ddb5207149d4a602ff55_326_1.png)

图 10-10: 在做出并行选择之后的所选站点窗格

## 使用适用性报告

您有多种方法可以使用适用性报告来确定程序可能具有的并行性能，以及可以更改什么以实现改进。首先查看最大程序收益，然后对每个站点检查可扩展性图和并行选择。程序收益是否符合您的预期？更改 CPU 数量以检查可扩展性或使其与目标平台上的 CPU 数量匹配。对每个站点的收益回答相同的问题，并研究每个站点的可扩展性图。

如果某个站点的加速比较低，请单击它并检查其所选站点窗格：

- > 结果位于可扩展性图的哪个区域（绿色、黄色、红色）？
- > 是否有针对并行实现选择的推荐更改？如果是，请尝试单击相应的框。
- > 每个站点实例有多少个任务实例？太少可能会限制可扩展性。
- > 如果有大量平均时间非常短的任务，您可能已经有减少任务开销和/或启用任务分块的建议。任务时间小于 0.0001 秒可能会导致适用性工具的插桩开销降低加速比估计的准确性。
- 比较任务的总时间与站点的总时间。请回顾，如果任务仅覆盖站点时间的 50%，则根据阿姆达尔定律，加速比上限为 2x。
- 如果任务数量较少且时间偏差较大，可能存在负载均衡问题（参见第 9 章“调优并行应用程序”）。大任务继续运行，而某些任务提前完成且没有其他任务可运行，因此某些 CPU 将处于空闲状态。尝试使每个任务中的工作量相似，或者至少让大任务先开始执行。
- 锁定实例的数量是否很大？这可能也会在减少锁开销中体现出来。
- 锁中的总时间是否与任务中的总时间相似？这也可能表现为减少锁竞争的建议。

您还可以通过更改模型参数和并行选择来试验性能的敏感性，查找结果中的显著变化。这种敏感性分析速度很快，因为所有结果都已预计算——适用性分析不会重新运行。

## 适用性分析的工作原理

当您启动适用性分析时，它会运行当前程序，跟踪站点、任务和锁注释以及每个注释所花费的时间。然后，它会模拟如果按照注释指定的方式并行运行程序，以及所有建模参数和并行选择的组合时的性能。然后，它在适用性报告中显示粗粒度估计。

以下是适用性分析的更详细描述：

- 数据收集 — 在程序运行期间，适用性工具会收集每个站点、任务和锁区域的开始和结束时间戳，并计算经过时间。（请回顾，注释宏会展开为对特殊命名的空函数的调用；工具通过函数名称识别注释的类型。）数据收集会生成一个程序跟踪，作为有序时间流和关于区域的信息。它还会压缩数据。例如，如果 100 个连续的 task(foo) 实例相似，每个的经过时间均为约 3 秒，则可以将其表示为“100 * task(foo) 总计 300 秒”。
- 构建任务执行树 — 下一步是从数据收集提供的有序流中构建一个有序树，表示站点及其包含的任务（以及嵌套站点及其任务）。在每个任务的树节点下，还包含在该任务中执行的锁定区域实例。树中的顺序表示区域的串行执行顺序。为了保持树占用的内存量合理，树被限制为固定数量的节点。这是通过采用另一种压缩方式来实现的：如果达到大小限制且数据仍在继续到达，树构建过程会将节点的叶节点的效果汇总到该节点中，然后删除叶节点。例如，属于某个站点的任务的时间可以求和并存储在站点的树节点中，然后再删除任务的节点。
- 建模 — 创建树的目的是为根据注释表示的程序并行执行的性能特征建模提供结构。建模通过在固定数量的模拟核心上模拟程序的并行执行来执行，其中模拟的操作仅包括站点和任务的开始与结束，以及锁的获取和释放。时间是通过为每个核心使用模拟时钟来估计的。当任务在某个核心上“运行”时，该核心的时钟会增加数据收集运行期间该任务所花费的时间（存储在树中）。

并行建模的一个关键组件是任务调度器。它有一个准备“执行”的任务队列。调度器会在核心完成其他任务时将任务分配给核心。模拟器会跟踪站点、任务和锁的模拟经过时间。请注意，模拟不考虑不同核心上运行的任务的缓存或内存影响。任务间的唯一性能影响来自锁。

模拟会针对 CPU 数量、线程模型和五个并行选择的每种组合运行，然后保存结果。当您更改适用性报告中的某个值时，新结果会立即显示，因为它已预计算。构建执行树的原因是它会在模拟中多次使用。

目标 CPU 数量会影响调度器可用于分配给任务的核心数量。线程模型会影响单个站点、任务和锁操作的开销。并行选择有不同的影响。例如，“修复任务开销”选项是通过让模拟器将任务开销设为零来建模的。对于“修复锁竞争”选项，模拟器永远不会让任务等待锁。（通常，模拟器会导致任务等待锁释放，并记录该任务的额外模拟经过时间。）

## 活动 10-3：在 NQueens 上运行适用性分析

在此活动中，您将在已注释的 NQueens 应用程序上运行适用性分析，并探索选择不同建模参数的效果。

- 1. 在带有来自活动 10-2 的注释的程序上运行适用性分析，或使用 `2_nqueens_annotated` 项目。
- 2. 检查适用性报告的不同部分。
- 3. 更改 CPU 数量和线程模型参数。是否有任何并行选择建议可供选择？

## 检查正确性

您已经运行了适用性分析，并且感觉良好，因为您发现了一些预计能提供并行加速比的站点。现在是时候进行现实检查了；如果您在这些位置并行化程序，是否会出现数据共享问题或死锁，导致并行程序不正确？检查正确性的目的是预测这些问题是否会发生。





正确性建模不仅能告诉你是否存在错误，还能帮助你定位参与数据共享错误或死锁的所有源代码位置。你需要这些信息来修复问题。

或者，你可能会认为正确性错误太难修复，或者相对于并行站点预计的加速比，修复所需的开发时间太长。因此，如果投资回报率（ROI）太小，请放弃该站点并移除其标注。你已经能够快速地在这个站点上进行实验，现在可以转到其他站点了。

## 运行正确性分析

要运行正确性分析，首先要为你的程序构建调试配置，并确保生成配置使用动态运行时库（配置属性 > C/C++ > 代码生成 > 运行时库 为 /MD 或 /MDd）。正确性分析需要关闭优化，以便生成的代码中保留所有内存引用，并保持其原始程序顺序，因为建模会跟踪所有加载和存储操作。正确性建模会导致程序显著减速，例如慢 100 倍。因此，你应该使用缩减的输入数据集来最小化运行时间。但是，缩减的数据集应导致程序遍历站点内的所有路径。例如，如果“调查”或“适用性”输入数据集导致“并行”循环执行一百万次迭代，那么如果缩减的数据集导致循环仅执行几次迭代，对于正确性建模来说可能就足够了。使用 Advisor 工具栏、工作流选项卡或工具 > Intel Parallel Advisor 2011 菜单启动正确性分析。

如前所述，执行正确性分析可能会导致执行时间显著增加。因此，当正确性工具运行你的程序时，它会在程序运行时显示每个“观察结果”。如果发生了足够多的错误观察结果，你可以单击 Advisor 工具栏上的红色停止按钮，或关闭程序窗口来停止程序。即使程序未运行完成，也会为这些观察结果创建正确性报告。

## 正确性报告

NQueens 的正确性报告显示多个信息窗格（参见图 10-11）：

- 问题和消息 — 正确性将多个“观察结果”合并为单个“问题”；例如，如果在一百万次迭代循环的每次迭代中，数组当前索引元素上都发生错误，你将看到一个问题，而不必在数组的各个元素上筛选一百万个观察结果。

- 内存重用：观察结果 — 对于当前选定的问题（例如图 10-11 中的 P1），此部分显示与问题相关的不同观察结果（例如 X4、X5）的高亮源代码行和周围源代码“片段”。单击观察结果的 [–] 会消除源代码行并将其缩减为描述观察结果的单行；单击 [+] 会重新显示源代码片段。

- 筛选器 — 按不同类别列出若干问题和消息。单击一行以仅显示左上角窗格中满足该筛选类别的问题和消息。例如，你可以仅显示特定文件中的问题，或仅显示错误（省略警告和备注）。

![](img/6cf231bd95f5ddb5207149d4a602ff55_330_0.png)

图 10-11：NQueens 的正确性报告

## 正确性源代码窗口

你可以通过双击正确性报告中的相应行来导航到正确性源代码窗口。图 10-12 显示了 P1 内存重用的正确性源代码窗口。将出现以下信息窗格：

- 问题中两个观察结果的源代码片段（左上角窗格）— 显示的代码行比正确性报告窗口更多。双击一行可导航到 VS 编辑器。
- 两个源代码片段的调用堆栈（右上角窗格）— 显示到达所显示源代码观察结果的调用堆栈。单击堆栈中的函数会显示堆栈中该级别的相应源代码。
- 内存重用：观察结果（左下角窗格）— 为问题中的每个观察结果显示一行。双击观察结果会在上方窗格中打开相应的源代码视图。
- 关系图（右下角窗格）— 显示问题中关键观察结果之间的依赖关系。这可以识别重要的观察结果及其相互关系，从而帮助你理解问题。

在正确性源代码窗口中双击片段以进入相应文件的 Visual Studio 编辑器。从编辑器返回正确性报告，请选择当前 VS 项目的“我的 Advisor 结果”选项卡，或单击工作流选项卡中“4. 检查正确性”部分的箭头。要从正确性源代码窗口返回正确性报告，请单击正确性报告按钮或箭头。

![](img/6cf231bd95f5ddb5207149d4a602ff55_331_0.png)

图 10-12：NQueens 的正确性源代码窗口

## 了解常见问题

正确性分析发现了以下四类你需要理解和修复（或放弃站点）的问题类别。正确性报告的组件试图帮助你解读问题的原因。

- 内存重用 — 多个任务引用共享对象，并且在串行程序中，一些向对象写入的任务在读取之前执行写入。由于多个任务正在读取和写入该对象，如果程序实际是并行的，这将导致数据共享问题。但是，值不会从一个任务流向另一个任务——它们只是“重用”相同的内存。这称为偶然共享。任务正在共享对象但不需要共享；相反，每个任务都可以使用对象的自己的副本。私有化——为每个任务提供私有对象——正是修复此问题的方法。

请参阅图 10-11 中的问题 P1，它是内存重用的一个实例。以下程序片段显示了另一个实例，其中在并行站点外部声明的 temp 变量用于临时保存数组元素的值：

```
static int temp;
__ANNOTATE_SITE_BEGIN(big_loop);
for (i = 0; i < n; i++) {
ANNOTATE_TASK_BEGIN(loop);
temp = a[i];
b[i] = temp;
ANNOTATE_TASK_END(loop);
}
ANNOTATE_SITE_END(big_loop);
```

当循环体成为任务时，所有任务实例都可能同时使用单个 `temp`。按以下方式更改程序，在循环内部声明 `temp` 自动变量，会导致每个任务都有自己的 `temp` 副本——问题解决！

```
ANNOTATE_SITE_BEGIN(big_loop);
    for (i = 0; i < n; i++) {
        ANNOTATE_TASK_BEGIN(loop);
            int temp;
            temp = a[i];
            b[i] = temp;
        ANNOTATE_TASK_END(loop);
    }
ANNOTATE_SITE_END(big_loop);
```

- **数据通信** — 多个任务引用共享对象，其中至少有一个任务执行写入操作。在串行程序中，值从一个任务的写入流向另一个任务的读取。这是数据共享问题的另一个实例，但可能比内存重用更难解决。在解决此类问题时，你需要确定数据值是否相互独立：

- **独立更新** — 这是一种任务正在更新对象且最终结果不取决于任务更新对象的顺序的情况。例如，每个任务都在向计数器添加一个值；更新的顺序无关紧要，只要多个任务不同时间访问该对象即可。你可以通过使用锁来解决此问题，锁将强制一次只允许一个任务更新对象。

图 10-10 中的问题 P2 是数据通信错误，实际上是 `nrofsolutions` 变量独立更新的一个案例。（你将在活动 10-4 中调查并修复此错误。）以下程序片段显示了另一个实例，其中每个任务（迭代）都会递增 `counter`：

```
static int counter = 0;
...
ANNOTATE_SITE_BEGIN(big_loop);
    for (i = 0; i < n; i++) {
        ANNOTATE_TASK_BEGIN(loop);
            ...
            counter++;
            ...
        ANNOTATE_TASK_END(loop);
    }
ANNOTATE_SITE_END(big_loop);
```

递增发生的顺序无关紧要——它们只需一次发生一个。以下片段显示了添加了锁标注的修正示例：

```
static int counter = 0;
static int my_lock;
...
ANNOTATE_SITE_BEGIN(big_loop);
    for (i = 0; i < n; i++) {
        ANNOTATE_TASK_BEGIN(loop);
```



...

```
ANNOTATE_LOCK_ACQUIRE(&my_lock);
counter++;
ANNOTATE_LOCK_RELEASE(&my_lock);
...
ANNOTATE_TASK_END(loop);
ANNOTATE_SITE_END(big_loop);
```

- 真依赖 — 如果必须保留对对象的串行访问顺序才能获得正确答案，那么问题就更难修复。可能需要移动任务边界，或将多个任务合并为一个任务（例如，使多个引用位于同一个任务中），或者可能需要完全放弃该站点。

- 锁使用不一致 — 共享对象在代码的一个位置由一个锁保护，而在代码的另一个位置引用时由另一个锁（或未受保护）保护。你的目标是保护该对象免受数据通信错误，因为至少在一个位置使用了锁。但是，因为每次都不使用相同的锁，仍然可能存在共享问题。通常的修复方法是在所有引用点始终使用相同的锁。以下示例演示了锁使用不一致：

```
ANNOTATE_LOCK_ACQUIRE(&lock1);
counter++;
...
ANNOTATE_LOCK_RELEASE(&lock1);
...
ANNOTATE_LOCK_ACQUIRE(&lock2);
// protected by different lock
counter++;
ANNOTATE_LOCK_RELEASE(&lock2);
...
// not protected by any lock
counter++;
```

在前面的代码中，counter 变量在第一次使用时由 lock1 不一致地保护，在第二次使用时由 lock2 保护，在第三次使用时未受保护。

- 锁层次违规 — 这是一种情况：两个任务具有嵌套的锁定区域，并且在两个区域中以不同的顺序获取锁。这可能导致死锁，如第 8 章“检查错误”中所述。以下示例演示了锁层次违规：

```
//Region 1
ANNOTATE_LOCK_ACQUIRE(&lock1);
ANNOTATE_LOCK_ACQUIRE(&lock2);
...
ANNOTATE_LOCK_RELEASE(&lock2);
ANNOTATE_LOCK_RELEASE(&lock1);
...
// Region 2
ANNOTATE_LOCK_ACQUIRE(&lock2);
ANNOTATE_LOCK_ACQUIRE(&lock1);
ANNOTATE_LOCK_RELEASE(&lock1);
ANNOTATE_LOCK_RELEASE(&lock2);
```

想象两个任务执行上面的代码片段。假设任务 1 即将执行区域 1，任务 2 即将同时执行区域 2。任务 1 获取 lock1，任务 2 获取 lock2。为了获取 lock2，任务 1 必须等待任务 2 完成区域 2 并释放 lock2。但是，为了获取 lock1，任务 2 必须等待任务 1 完成区域 1 并释放 lock1。两个任务将永远等待——这就是死锁。

修复方法是让所有获取多个锁的任务以相同的顺序获取它们。换句话说，它们必须使用相同的锁层次结构。

## 使用正确性报告

有几种方法可以使用正确性报告和正确性源窗口来查找、理解和修复如果程序并行化时会发生的共享问题。

通过探索相应的源位置和调用堆栈，详细诊断导致每个问题的原因。正确性报告中的问题说明和观察代码片段可能足以发现错误。例如，如果你正在递增全局计数器，则需要一个锁。

在其他情况下，正确性源窗口提供了更多关于导致问题发生的详细信息。一个复杂之处在于，你需要理解两个任务可能同时执行的不同代码，这可能导致干扰。另一个是，被共享的对象可能是一个参数，因此在两个任务中可能有不同的名称。这时调用堆栈就很有用；它使你可以检查堆栈不同级别的源代码，从而跟踪对象如何通过多个函数调用传递。

决定是否为该站点存在太多难以修复的问题，如果是，你可以更改站点和任务的位置，或者完全放弃该站点。否则，通过运用你对每个问题的理解、选择修复策略，并使用源位置进入编辑器的适当位置进行所需的源代码更改来修复问题。

重新生成修改后的程序并运行新的正确性分析，以验证你的更改确实修复了已识别的问题且没有引入新问题。（在将程序转换为并行构造后，使用 Intel Parallel Inspector XE 确定是否存在其他类别的内存共享问题。）现在返回到适用性分析步骤，以查看这些更改可能对性能产生的影响。

## 正确性分析限制

存在一种潜在的数据共享问题，正确性分析无法将其与局部变量的安全用法区分开来。不报告该潜在错误是因为它也会在安全情况下报告错误，从而导致误报。这就是为什么你在添加并行构造后应始终运行 Intel Parallel Inspector XE 的原因之一——Inspector 可以区分这两种情况。

以下代码片段演示了数据共享问题和安全用法：

```
void foo(...) {
    int relatively_global = 0;
    ...
    #ANNOTATE_SITE_BEGIN(big_loop);
    for (i = 0; i < n; i++) {
        #ANNOTATE_TASK_BEGIN(loop);
        int relatively_local = 0;
        ...
        relatively_local++; //safe
        relatively_global++; //unprotected sharing!
        ...
        #ANNOTATE_TASK_END(loop);
    }
    #ANNOTATE_SITE_END(big_loop);
}
```

relatively_global 变量在 foo 函数中是局部的，但相对于循环中的任务来说是全局的。所有任务共享该对象，因此在并行程序的任务中对其递增时，会发生数据通信错误。相比之下，relatively_local 变量在任务内部声明，当程序并行化时，每个任务都有自己的副本。因此，递增 relatively_local 不会导致共享问题。

问题在于，在串行程序中，编译器将两个变量都创建为 foo 函数的局部栈变量。因此，正确性工具无法区分这两种不同情况。设计选择是要么将两者都报告为错误，要么都不报告。做出此决定是为了避免烦人的误报，并依赖 Inspector 来捕获任何真实的共享错误。请注意，这种情况仅发生在任务位于某个函数中且变量声明（例如 relatively_global）出现在同一函数或调用函数中时。

## 正确性分析的工作原理

当你启动正确性分析时，它会运行当前程序，跟踪发生的所有内存引用和注释。它会建模如果程序并行运行，对同一对象的哪些引用可能在不同任务中同时发生，同时考虑哪些任务可以同时运行以及锁区域的约束。然后它将相关观察结果合并为问题，并在正确性报告中显示它们。

以下是正确性分析的更详细描述：

- 数据收集 — 在程序运行期间，正确性数据收集会捕获每个对象的加载和存储操作，并跟踪每个站点、任务和锁区域的开始和结束。

- 构建任务执行树 — 正确性工具构建一个有序树，表示站点及其包含的任务（以及嵌套站点及其任务）。该树用于回答以下问题：如果两个任务引用同一对象，它们在并行程序中是否可以同时执行？这是数据共享问题发生的必要条件之一。为了效率，树是即时构建和销毁的。例如，如果一个并行站点未嵌套在任何其他站点中，当它执行完毕时，它及其任务可以从树中移除，因为它们永远无法与后续任务并行执行。因此，如果任务之一不在树中，问题的答案将是否定的。





### Locksets
任务在某一执行时刻持有的锁集（lockset）是指所有已获取但尚未释放的锁。如果两个任务引用同一个对象，则这些任务可以并行执行（来自树的答案），并且其中一个引用是写操作，那么可能会发生数据共享错误。如果在两个引用发生时，任务持有一个共同的锁（lockset(task1) & lockset(task2) != NULL），则该锁将阻止它们在同一时刻执行这些引用——因此，不会出现错误。但是，如果锁集的交集为 NULL（即锁不相交），则在并行执行中可能会发生数据共享问题。

### Modeling
当串行程序运行时，对于每个加载或存储操作，Correctness 工具会将以下信息存储到与对象地址关联的模型数据库中：

- 对象的地址和大小
- 它是读操作还是写操作
- 当前任务标识
- 任务的锁集

Correctness 建模器随后会检查数据库中对同一对象的其他引用，寻找满足以下条件的其他任务：

- 可以与当前任务同时执行。
- 具有不相交的锁集。
- 至少有一个引用是写操作。

如果满足这些条件，则此数据共享错误观察将被传递到 Correctness Report。实际上，对于每个对象，数据库中只需保留少量条目；仍然会发现数据共享错误。尽管有此优化，但需要处理的大量加载和存储操作可能导致 Correctness 建模所需时间比原程序长多达 100 倍。

### Correctness Report
Correctness Report 处理会将相似的观察合并为显示的单个问题。例如，可能存在多个观察，它们具有不同的对象地址和任务实例，但引用指令的行号相同。这可能是“并行”循环遍历数据结构的情况——你希望仅通过单个问题来报告并修复它。

### References
第一篇论文描述了 Intel Thread Checker，这是一种类似于 Advisor 的 Correctness 分析的工具，它在执行串行程序时对并行性进行建模。它使用编译器插件插入插桩代码，而 Correctness 在程序运行时对其进行插桩。第二篇论文描述了使用锁集来查找竞争条件。

- P. Petersen 和 S. Shah. OpenMP Support in the Intel Thread Checker. Proceedings of WOMPAT 2003, LNCS Springer Lecture Notes in Computer Science, 2716:1–12, 2003.
- S. Savage, M. Burrows, G. Nelson, P. Sobalvarro, 和 T. Anderson. Eraser: A Dynamic Race Detector for Multithreaded Programs. ACM Transactions on Computer Systems (TOCS), 15(4): 391–411, November 1997.

## ACTIVITY 10-4: 在 NQUEENS 上运行 Correctness 分析

在此活动中，你将在标注的 NQueens 应用程序上运行 Correctness 分析，然后修复检测到的错误。

- 1. 为 2_nqueens_annotated 项目构建调试配置，并运行 Correctness 分析。调试配置会解决较小的问题以减少执行时间：n 为 8，而不是 13（发布配置中使用的是 13）。
- 2. 在 Correctness Report 中，单击每个问题并滚动查看相应的观察。
- 3. 探索 Filter 窗格。单击不同的项目以查看显示的问题，并通过单击 All 返回到所有问题。
- 4. 从 Correctness Report 通过单击问题或观察来导航到 Correctness Source 窗口。单击调用堆栈的不同级别以查看相应的源代码，然后返回到 Correctness Report。
- 5. 从 Correctness Report 导航到 VS 编辑器中对应于问题或观察的源代码，然后返回到 Correctness Report。
- 6. 修复每个问题，然后重新生成并重新运行 Correctness 分析。所有问题都消失了吗？
- 7. 生成发布版本并运行 Suitability 分析。预计的性能是否仍然良好？

在 2_nqueens_annotated 项目的 nqueens_annotated.cpp 源文件中，solve() 和 setQueen() 函数中的注释和被注释掉的代码分别描述了如何修复内存重用和数据通信错误。取消注释代码并重新生成。再次运行 Correctness 工具以确保问题已修复。

## 替换标注

当你有一个或多个具有良好预测性能的站点，并且正确性问题已解决时，你可以将并行就绪程序转换为真正的并行程序。首先，选择一个并行编程模型，例如 Intel Parallel Building Blocks 中的某个模型，或其他方法。（有关并行模型及其使用方法的描述，请参见第 7 章，“实现并行性”。）然后用相应的并行构造替换每个 Advisor 标注。本节展示了其中一些映射；Advisor 文档包含针对 Intel Threading Building Blocks 和 Intel Cilk Plus 的更完整的映射集。

## 摘要报告

图 10-13 显示了摘要报告，你可以通过单击 Advisor 窗口顶部的 Summary 按钮，或单击 Workflow 选项卡中“5. Add Parallel Framework”步骤的箭头图标来显示它。

![](img/6cf231bd95f5ddb5207149d4a602ff55_338_0.png)

图 10-13：NQueens 的摘要报告

摘要报告提供了程序中站点、适用性和正确性进度的高级概览。它显示程序中每个标注的类型和位置。对于每个站点，报告显示该站点和整个程序（如果已运行 Suitability 分析）的预计加速比，以及正确性问题的数量（如果已运行 Correctness 分析）。图 10-13 显示了在修复数据共享问题之前 NQueens 的摘要报告（仍有两个错误）。报告底部显示了使用的建模假设（例如，八个 CPU），你可以将其与加速比进行比较。

可以从摘要报告执行 ROI 比较。对于具有大量并行站点的程序，你可以使用摘要报告来权衡加速比与修复站点正确性问题所需的开发工作量，然后相互比较站点，以确定预期 ROI 最佳的站点。

当你转向并行构造时，摘要报告也是自然的起点，因为程序中的所有标注都在此列出。导航到每个标注，以便将其替换为并行构造，双击摘要报告中标注的行以进入 Visual Studio 编辑器中包含该标注的文件的相应行，然后插入相应的并行构造。

## 常见映射

本节展示了表示循环并行性和任务并行性的标注到 Intel Threading Building Blocks (Intel TBB) 和 Intel Cilk Plus 的简单映射。它还演示了如何使用 Intel TBB spin_mutex 替换循环标注，适用于 Intel TBB 和 Intel Cilk Plus。

### 循环并行性

```
ANNOTATE_SITE_BEGIN(big_loop);
for (i = 0; i < n; ++i) {
    ANNOTATE_TASK_BEGIN(loop);
    Statement;
    ANNOTATE_TASK_END(loop);
}
ANNOTATE_SITE_END(big_loop);
```

### Intel TBB（使用 lambda 表达式）

```
#include <tbb/tbb.h>
tbb::parallel_for(0, n,
 [&](int i) { statement();
 });
```

### Intel Cilk Plus

```
#include <cilk/cilk.h>
 ...
 cilk_for (i = 0; i < n; i++) {
 Statement;
 }
```

### 任务并行性

```
ANNOTATE_SITE_BEGIN(qsort);
 ANNOTATE_TASK_BEGIN(qsort_low);
 Qsort(less_eq_array);
 ANNOTATE_TASK_END(qsort_low);
 ANNOTATE_TASK_BEGIN(qsort_high);
 Qsort(greater_array);
 ANNOTATE_TASK_END(qsort_high);
 ANNOTATE_SITE_END(qsort);
```

### Intel TBB（使用 lambda 表达式）

```
#include <tbb/tbb.h>
 ...
 tbb::parallel_invoke(
 [&] { qsort(less_eq_array); },
 [&] { qsort(greater_array); }
 );
```

### Intel Cilk Plus

```
#include <cilk/cilk.h>
 ...
 // version 1 for function calls
 cilk_spawn Qsort(less_eq_array);
 Qsort(greater_array);
 cilk_sync;

 // version 2 for general statements wrapped in lambda expressions
 cilk_spawn [i] (statement-1)();
 statement-2
 cilk_sync;
```

第一个版本很简单，因为这两个语句是函数调用。请注意，在 cilk_sync 之前的最后一个任务不需要 cilk_spawn。第二个版本假设任意语句，因此使用 lambda 表达式为除最后一个语句外的所有语句创建函数。

### Intel TBB 和 Intel Cilk Plus 的锁

```
static int my_lock;
 ...
```





```cpp
ANNOTATE_LOCK_ACQUIRE(&my_lock);
shared_variable++;
ANNOTATE_LOCK_RELEASE(&my_lock);
```

以下 Intel TBB spin_mutex 对于低竞争锁的开销很低，可同时用于 Intel TBB 和 Intel Cilk Plus。Intel TBB 的其他互斥量类型的使用方式相同。

```cpp
#include "tbb/spin_mutex.h"

static tbb::spin_mutex my_mutex;

...
{ // Declare my_lock in its own scope; on scope exit
  // the destructor will unlock it.
  tbb::spin_mutex::scoped_lock my_lock(my_mutex);

  shared_variable++;
}
```

您可以通过将 shared_variable 声明为 Cilk Plus reducer 来完全避免使用锁。如果查看 3_nqueens_cilk 项目，您将了解如何执行此操作。

## ACTIVITY 10-5：在 NQUEENS 中实现并行性

在此活动中，您将把带注释的 NQueens 应用程序转换为并行程序，先使用 TBB，再使用 Cilk Plus。

- 1. 探索 2_nqueens_annotated 项目的摘要报告。转到每个注释的编辑器。

- 2. 将 nqueens_annotated.cpp 中的注释转换为 Intel TBB。将当前项目设置为 3_nqueens_tbb 并检查 nqueens_tbb.cpp 文件，将其与您在 nqueens_annotated.cpp 中所做的更改进行比较。将配置更改为 Release_TBB，该配置包含包含文件、库文件和共享库文件的目录路径。在多核机器上构建并运行 Intel TBB 版本。它比原始串行版本快吗？

- 3. 将 nqueens_annotated.cpp 中的注释转换为 Intel Cilk Plus。将当前项目设置为 3_nqueens_cilk 并检查 nqueens_cilk.cpp 文件，将其与您在 nqueens_annotated.cpp 中所做的更改进行比较。（请注意，此项目使用支持 Intel Cilk Plus 扩展的 Intel Parallel Composer 编译器。）您也可以使用同样支持 Intel Cilk Plus 的 Intel Composer XE。）将配置更改为 Release_Cilk，该配置包含包含文件、库文件和共享库文件的目录路径。在多核机器上构建并运行此版本。它比原始串行版本快吗？

## 摘要

Intel Parallel Advisor 是一款独特的工具，可帮助您向程序添加并行性。本章已演示如何有效地使用 Advisor：

- 建模提供有关您并行实验的信息。
- Advisor 的方法论会引导您完成必要的步骤，但您始终掌控局面；Advisor 不会自动更改您的程序。
- 您会逐步将串行程序重构为并行解决方案。

您现在应了解并行建模的价值：

- 建模保持原始应用程序的语义和行为。
- 您可以快速在不同区域尝试并行性，并将预测最有希望的区域转换为并行就绪状态。

## 调试并行应用程序

### 本章包含的内容

- 介绍 Intel Debugger 及其工作流
- 检测数据竞赛
- 观察多线程程序的运行时行为

本章展示了如何在并行或多线程应用程序上使用 Intel Debugger 的并行调试功能。并行编程中最大的挑战之一是追踪数据竞赛。在本章中，您将在调试时使用调试器检测数据竞赛。

与其他章节中介绍的查错技术不同，使用调试器可以单步进入代码并检查并行应用程序，以确认程序按预期运行。您可以，可以说，坐在程序内部观察周围发生的情况。

### Intel Debugger 简介

您可能正在阅读本章，因为您正在开发或调试并行程序。与纯串行软件相比，并行程序会引入额外问题，这些问题可能产生难以追踪和调试的故障。最常见的错误是数据竞赛，即一个线程尝试读取另一个线程正在写入的数据。程序员通过在代码中插入同步原语来解决数据竞赛，以便同一时间只有一个线程可以访问共享数据。添加这些原语可能会解决数据竞赛问题，但可能会无意中引入死锁，即两个线程相互等待释放共享资源。

除了引入数据竞赛和死锁的风险外，使程序并行化可能会破坏其完整性，导致程序不再按预期工作。新并行化的程序需要正确，且不存在编程和算法错误。

调试器帮助开发人员通过跟踪、检查和修改程序的运行时执行来实时解决此类软件问题。Intel Parallel Studio XE 拥有一个专门用于调试程序并行功能的调试器。调试器有两个变体：

- Intel Parallel Debugger Extension (PDE) — Windows 版 Visual Studio 插件
- Intel Debugger (IDB) — 基于 Linux Eclipse 的独立调试器

> 本章使用“Intel Debugger”（或简称“调试器”）一词来指代 Windows 版和 Linux 版。当注释特指某个版本时，本章使用 PDE-Windows 和 IDB-Linux 这两个术语。

调试器使您能够：

- 识别 Cilk、OpenMP 和本机（WIN32 和 POSIX）多线程程序中的数据竞赛。
- 通过检查并行化版本的运行方式与串行版本是否相同，来调查程序的并行行为。
- 过滤掉无关的数据竞赛事件。
- 从定义的“焦点”区域检测事件。
- 将多线程区域串行化，以比较串行和并行执行。
- 显示 OpenMP 任务、锁和屏障、调用堆栈以及任务层次结构。
- 显示 Cilk Plus 调用堆栈（仅限 PDE-Windows）。

此外，IDB-Linux 版是一款功能齐全的符号调试器，可帮助程序员：

- 调试程序。
- 反汇编并检查机器代码以及检查机器寄存器值。
- 调试带有共享库的程序。
- 调试多线程应用程序。

本章主要介绍 PDE-Windows 和 IDB-Linux 共有的并行调试功能。

> 要在 Intel Debugger 中使用数据竞赛检测功能，需要使用 Intel 编译器并添加 `-debug parallel` 选项重新构建应用程序。

### 并行调试器工作流

您可以以两种方式使用调试器：

- 治疗性 — 用于修复错误和问题
- 预防性 — 用于确保程序按预期运行

图 11-1 显示了这两种方法的建议工作流。您应该在运行时修复并行问题，使用简短的重复调试周期，在识别和修复问题之间花费很少时间。

起点假设您在正在开发的并行程序中观察到了一些奇怪的行为，因此您运行 Intel Debugger 来尝试查找问题。

通常，最好在继续下一个问题之前一次性识别并修复一个问题。（本章采用这种方法。）但是，一些开发人员更喜欢在修复之前先识别一整套问题。

第一步是通过关闭多线程来串行化代码。串行化仅适用于 Cilk 和 OpenMP 代码。如果重新运行程序后问题仍然存在，则应在串行模式下调试程序并修复它。

如果串行化使问题消失，则问题是由代码中的并行性引起的。在继续之前，您应关闭串行化，从而重新启用并行性。

![](img/6cf231bd95f5ddb5207149d4a602ff55_344_0.png)

> 要在 Intel Debugger 中使用数据竞赛检测功能，需要使用 Intel 编译器并添加 `-debug parallel` 选项重新构建应用程序。

对于每个问题，使用调试器定位错误源，查找数据竞赛或意外行为。每次修复问题后，都应重新构建并测试。如果您愿意，在修复每个错误后，可以返回到串行化阶段（请参阅图 11-1 中的虚线）。

### 使用 Intel Debugger 检测数据竞赛

本章中的大多数活动都使用随 Composer XE 附带的 Tachyon 光线追踪应用程序。Tachyon 示例相当大——远大于简单的“hello world”程序，更像是一个真实世界的示例。

在光线追踪中，模拟图像中光线的路径，显示将发生的阴影和反射。示例程序绘制一组彩色球体及其阴影。在程序的并行版本中，图像上有一些由数据竞赛引起的瑕疵。





该程序包含一个光线追踪器，其中一个非常繁忙的循环计算每个像素的值。为简化起见，主要关注该循环的并行化，而不讨论程序的其余部分。目的是提高执行性能。

执行以下步骤以检测程序中的数据竞争：

- 1. 构建并运行串行程序。
- 2. 添加并行性。
- 3. 通过查看图片观察结果。
- 4. 使用调试器发现任何故障，尤其是数据竞争。
- 5. 修复数据竞争。

## 构建串行程序

Tachyon 示例包含多个项目：

- Build_serial — 程序的非并行版本
- Build_with_cilk — 使用 Cilk Plus
- Build_with_openmp — OpenMP 版本
- Build_with_tbb — 使用 Threading Building Blocks
- Tachyon_common — 在所有其他项目之间共享

可以通过完成活动 11-1 来构建 Tachyon 程序的串行版本。

### 活动 11-1：构建和运行串行版本

在本活动中，你将构建并运行 Tachyon 光线追踪程序的串行版本。如果使用 Windows，请使用步骤 1–5；如果使用 Linux，请使用步骤 6–10。

### PDE-Windows

- 1. 将 Tachyon 示例解压缩到你具有读/写权限的目录（通常位于 \\Parallel Studio XE 安装目录>\\Samples\\en_US\\C++\\tachyon_compiler.zip）。
- 2. 打开 tachyon_compiler.sln 项目，你可以在 vc8 文件夹中找到它。（将进行 Visual Studio 转换。）
- 3. 确保在解决方案资源管理器中选择 build_serial 并选择“项目”->“设为启动项目”，将其设置为启动项目。
- 4. 通过选择“生成”->“生成 build_serial”来构建程序。
- 5. 按 Ctrl+F5 运行程序。

### IDB-Linux

- 6. 将 Tachyon 示例解压缩到你具有读/写权限的目录：
  tar xvzf /opt/intel/composerxe/Samples/en_US/C++/tachyon.tar.gz ./
- 7. 构建 build_serial (Debug) 解决方案：
  make build_serial_debug
- 8. 运行程序：
  ./tachyon.serial dat/balls.dat &

## 添加并行性

示例代码使用 OpenMP 来添加并行性。该解决方案故意简单；其目的是展示如何使用调试器，而不是如何编写完美的并行代码。

清单 11-1 是 build_with_openmp.cpp 中 draw_task 函数的修改版本。（你将在活动 11-1 中使用此清单。）该函数在屏幕上绘制光线追踪图像。#pragma omp parallel for 语句导致循环迭代在可用线程之间共享。

### 清单 11-1：不完美的并行化代码

```
static void draw_task (void)
{
    unsigned int serial = 1;
    int ison=1;
    unsigned int mboxsize = sizeof(unsigned int)*(max_objectid() + 20);
    unsigned int * local_mbox = (unsigned int *) alloca(mboxsize);
    memset(local_mbox, 0, mboxsize);
    // Add parallelism - NOTE THIS WILL INTRODUCE DATA RACES!
    #pragma omp parallel for
    // each iteration will draw a raster
    for(int y = starty; y < stopy; y++) {
        if (ison) {
            drawing_area(startx, totaly-y, stopx-startx, 1);
        }
        // draw the individual line
        for (int x = startx; x < stopx; x++) {
            // work out the right color
            color_t c = render_one_pixel (x, y, local_mbox, serial,
                                              startx, stopx, starty, stopy);
            // draw the pixel
            drawing_put_pixel(c);
        }
    }
}
```

清单 11-4（续）

```
ison = video->next_frame();
    }
}
```

当并行程序运行时，每个线程将一系列光栅写入屏幕。图 11-2 左侧的图片显示程序在具有两个 6 核 CPU 且支持同时多线程（提供 24 个硬件线程支持）的机器上运行。快照是在绘制图片过程中拍摄的。

![](img/6cf231bd95f5ddb5207149d4a602ff55_347_0.png)

图 11-2：并行程序生成的噪点图像

图 11-2 中间的图片是完整的。虽然看起来几乎正确，但仔细观察会发现生成的图像中存在一些“噪点”。右侧图片放大了中间图片的顶部角落。你可以清楚地看到背景并不十分干净。

### 活动 11-2：构建 OpenMP 版本

在本活动中，你将使用 OpenMP 使光线追踪程序并行化。运行并行化程序时，显示的图像将不完美。如果使用 Windows，请使用步骤 1–9；如果使用 Linux，请使用步骤 10–14。

### PDE-Windows

- 1. 如果尚未打开，请打开 tachyon_compiler.sln 项目。
- 2. 确保 build_with_openmp 是启动项目：
  - a. 突出显示 build_with_openmp 项目。
  - b. 右键单击并从下拉菜单中选择“设为启动项目”。
- 3. 打开 build_with_openmp.cpp 文件。
- 4. 使用清单 11-1 中的代码替换 draw_task 函数。
- 5. 确保从解决方案配置中选择了调试版本。
- 6. 通过选择“项目”>“属性”>“C/C++”>“语言”>“OpenMP 支持”，确保已在项目属性中启用 OpenMP。
- 7. 从菜单“生成”>“生成 build_with_openmp”构建调试版本。
- 8. 按 Ctrl+F5 运行程序。
- 9. 将图片与活动 11-1 中的图片进行比较。你应该会注意到质量下降。

### IDB-Linux

- 10. 打开 src/build_with_openmp/build_with_openmp.cpp 文件。
- 11. 使用清单 11-1 中的代码替换 draw_task 函数。
- 12. 构建调试版本：
  make build_openmp_debug
- 13. 运行程序：
  ./tachyon_serial dat/balls.dat &
- 14. 将图片与活动 11-1 中的图片进行比较。你应该会注意到质量下降。

将前面的假设案例作为现实生活中的调试器问题，你接下来应该使用调试器调查该问题。很明显，非常粗糙的并行化代码会引入许多错误。更仔细地观察图片，你可以看到与相邻像素的差异非常大。是时候开始数据竞争分析了。

## 观察结果

假设你刚刚从质量保证团队收到一份缺陷报告，指出了噪点图像，但你不确定问题的原因。可能是算法实现不正确，也可能是算法并行化出现了错误。如果底层算法本身有问题，无论代码是并行运行还是串行运行，缺陷都应该可观察到。第一步是关闭并行性运行代码——即将应用程序串行化。

## 串行化并行代码

使用调试器，你可以单击“串行化”按钮来串行化并行应用程序。处理 Cilk 代码时，调试器会阻止 Cilk 调度器窃取工作；对于 OpenMP 代码，调试器会将并行区域中可用的线程数设置为 1。

可以通过三种不同的方式串行化并行应用程序：

- 单击调试器工具栏上的“串行化”按钮
- 选择“调试”>“Intel 并行调试器扩展”>“串行化执行”
- 使用命令（仅限 IDB-Linux）在控制窗口中执行 idb set openmp-serialization on 和 idb set cilk-serialization on

图 11-3 显示了 PDE-Windows 工具栏，其中从左数第六个按钮（串行化按钮）被按下。图标周围的深色线条表示串行化处于活动状态。IDB-Linux 也有一个外观相似的工具栏。

![](img/6cf231bd95f5ddb5207149d4a602ff55_349_0.png)

图 11-3：按下串行化按钮的并行调试扩展工具栏

对于 Tachyon 程序，当你单击串行化按钮并执行程序时，图像会完全干净。这意味着两点：程序算法没问题，代码的并行部分存在问题。在活动 11-3 中亲自尝试串行化。

### 活动 11-3：启用串行化

在本活动中，你将使用 PDE 串行化按钮串行化并行程序，以确认使用单个线程时程序运行正常。如果使用 Windows，请使用步骤 1–4；如果使用 Linux，请使用步骤 5–7。

### PDE-Windows

- 1. 修改 tachyon_compiler 解决方案以使用 Intel 编译器解决方案。确保转换整个解决方案，该解决方案包含五个项目：
  - a. 在解决方案资源管理器中突出显示 tachyon_compiler 解决方案。
  - b. 右键单击并从下拉菜单中选择“Intel C++ Composer XE 2011”>“使用 Intel C++”。
- 2. 通过选择“生成”>“生成 build_with_openmp”来构建 build_with_openmp 项目的调试版本。
- 3. 单击工具栏上的串行化按钮。这将 OpenMP 线程数设置为 1。
- 4. 按 F5 开始调试程序。（注意不要按 Ctrl。）将图片与活动 11-1 中的图片进行比较。图片质量应该相同。

### IDB-Linux

- 5. 启动调试器：
  idb -args tachyon_with_openmp dat/balls.dat
- 6. 选择“并行”>“串行化执行”以启用串行化。
- 7. 按 F5 开始调试。将图片与活动 11-1 中的图片进行比较。图片质量应该相同。





## 检测数据竞争

一旦你怀疑代码中包含数据竞争（无论是因为看到结果不一致还是其他原因），就该开始进行数据共享分析了。

在进行数据共享分析之前，需要启用两个功能：

- **启用并行调试检查（在编译器中）** — 此选项向应用程序添加额外的辅助或插桩代码，以便调试器能够恰当地处理并行代码。将此选项应用于你感兴趣的所有代码非常重要。在 Tachyon 示例中，该选项应应用于所有代码；否则，存在遗漏某些数据竞争的风险。图 11-4 显示在项目属性页的编译器选项卡中启用并行调试检查。这相当于使用编译器选项 `/debug:parallel`（在 Linux 中，使用 `-debug-parallel`）。

- **并行调试环境（仅在 PDE-Windows 中需要）** — 图 11-5 显示在项目属性页中启用并行调试环境。

![](img/6cf231bd95f5ddb5207149d4a602ff55_350_0.png)

**图 11-4：** 在编译器中启用并行调试检查

要开始数据共享分析，请执行以下步骤：

- 1. 单击数据共享分析按钮——工具栏中从左数第二个（见图 11-6）。在 IDB-Linux 中，你也可以在控制台窗口中使用 `idb_sharing on` 命令。

你也可以通过菜单 **调试** ▸ **PDE** ▸ **线程数据共享检测** ▸ **启用检测** 来启用数据共享分析。

![](img/6cf231bd95f5ddb5207149d4a602ff55_351_0.png)

**图 11-5：** 在 Visual Studio 中启用并行调试环境

- 2. 通过单步执行代码或在调试器中运行程序来开始调试代码。你可以使用这些功能键：

  - PDE-Windows
    - 单步执行：<F10>
    - 调试运行：<F5>
  - IDB-Linux
    - 单步执行：<F11>
    - 调试运行：<F5>

![](img/6cf231bd95f5ddb5207149d4a602ff55_351_1.png)

**图 11-6：** 正在执行分析时工具栏的数据共享分析按钮

当你执行涉及数据竞争的代码时，调试器会显示一个事件列表，显示操作（读/写）、涉及的代码位置或数据以及执行该操作的线程（见图 11-7）。

检测到事件后，你需要检查代码以确定问题是真实的还是仅为误报。你可能会发现存在数据竞争，但决定它是无害的。如果要忽略某个事件，可以应用过滤器以防止该事件出现在事件列表中。

![](img/6cf231bd95f5ddb5207149d4a602ff55_352_0.png)

**图 11-7：** 数据共享事件列表

## 使用过滤器

过滤事件是数据共享分析的一个非常重要的步骤。过滤器使你能够找到当前问题的根源，并减少分析本身造成的性能损耗。

过滤器以两种不同的模式运行：

- 抑制
  - 抑制过滤器会丢弃事件。
  - 抑制过滤器通过排除来工作。
- 焦点
  - 焦点过滤器会锁定你指定的代码或数据范围。
  - 焦点过滤器通过包含来工作。

在同一分析会话中同时使用这两种过滤器，并在缩小问题范围时在过滤器集之间切换，这是非常正常的。以下示例使用两种不同的过滤器使用方法。在第一个示例中，检测到错误后，你应用抑制过滤器，然后搜索下一个数据竞争。第二个示例假设你清楚知道代码的哪个部分导致了问题。然后你设置焦点过滤器来锁定该区域。

## 使用抑制过滤器丢弃不需要的事件

build_with_openmp 程序中有几个已识别的数据竞争。单击数据共享分析按钮并启动调试会话会导致调试器在第一个数据竞争事件处停止。调试器显示数据竞争所在的代码区域。

> 数据竞争发生的顺序没有保证，因此此处显示的事件在每次运行时可能出现在不同的位置。

调试器在发生数据共享问题的源位置处停止（见图 11-8）。`serial` 变量似乎是问题的根源。

如图 11-9 所示，捕获了三个线程。三个线程正在访问同一个 `serial` 变量。其中两个线程正在尝试从 `serial` 变量读取并写入，另一个线程正在从中读取。两个线程在第 101 行递增 `serial` 变量，一个线程在第 102 行读取 `serial`（primary.serial = serial）。

![](img/6cf231bd95f5ddb5207149d4a602ff55_353_0.png)

**图 11-8：** 检测到数据共享问题的源位置

检测到问题后，你应该调查变量的来源以及哪些其他函数正在使用它。查看调用堆栈会有所帮助。`serial` 变量在 `draw_task` 函数中实例化，并通过引用传递给 `render_one_pixel` 函数。

![](img/6cf231bd95f5ddb5207149d4a602ff55_353_1.png)

**图 11-9：** 线程数据共享事件窗口，显示并记录已检测到的事件

`render_one_pixel` 例程不是线程安全的例程，因为它会更改传递给它的参数。`serial` 变量在所有线程之间共享，需要使其线程安全（你将在活动 11-5 中执行此操作）。

## 创建过滤器

此时你可以使用调试器：

- 尝试解决问题，重新编译程序，并再次运行分析。

- 在代码中再单步执行一小段，以帮助你的调查。这里你正在“单步执行”导致数据竞争条件的代码。

抑制此检测并查找下一个错误。

你可能会发现采用第二种方法更有趣——也就是说，继续调查以获得由变量共享造成的损害的更全面概述。

要过滤来自 `serial` 变量的问题，请在线程数据共享事件窗口中右键单击其中一个事件并选择“添加过滤器”。选项“添加过滤器” ▸ “针对此数据对象”会抑制所有来自 `serial` 变量的事件（见图 11-10）。创建过滤器后，它将列在线程数据共享过滤器窗口中（见图 11-11）。

![](img/6cf231bd95f5ddb5207149d4a602ff55_354_0.png)

**图 11-10：** 从线程数据共享事件窗口插入过滤器

![](img/6cf231bd95f5ddb5207149d4a602ff55_354_1.png)

**图 11-11：** 抑制过滤器

为 `serial` 插入过滤器后，你可以继续调试。你会发现大多数数据竞争涉及从 `draw_task` 通过参数传递给每个线程的数据。

你会发现其中一个数据竞争值得特别提及。`mbox` 变量是一个数组（见图 11-12）。为数组创建过滤器后，你可以调整过滤器的范围，使其覆盖数组的地址空间。这意味着对 `mbox` 变量的任何元素的任何数据竞争都将被过滤。

![](img/6cf231bd95f5ddb5207149d4a602ff55_355_0.png)

**图 11-12：** 源自 mbox 变量的数据竞争

## 活动 11-4：检测和过滤数据竞争

在此活动中，你将使用 Intel 编译器构建代码，添加特殊选项以支持并行调试。将检测到一个数据竞争，你将创建一个过滤器，以便忽略数据竞争事件。如果你使用 Windows，请使用步骤 1–7；如果你使用 Linux，请使用步骤 8–14。

### PDE-Windows

- 1. 突出显示两个项目，build_with_openmp 和 tachyon_commun。按 Alt+F7 打开项目属性页，并确保设置了以下选项：Intel 调试 ▸ 并行调试环境：自动 C/C++ ▸ 调试 ▸ 启用并行调试检查：是

- 2. 使用菜单 生成 ▸ 生成 build_with_openmp 重新生成调试版本。




- 3. 确保未选择序列化按钮！
- 4. 单击数据共享分析按钮。
- 5. 按 F5 开始调试程序。程序应在数据竞争处停止（可能在 `render_one_pixel` 的 `serial++` 函数中）。再次按 F5。
- 6. 在线程数据共享事件窗口中，突出显示该事件，并从上下文菜单中选择添加筛选器 ▶ 到此数据对象。
- 7. 按 F5。程序将忽略与步骤 6 中标识的对象相关的所有事件，并在下一个数据竞争处停止。

### IDB-Linux

- 8. 重新生成调试版本（注意额外的命令）：
  ```
  export CXXFLAGS="-debug parallel"
  make clean
  make build_openmp_debug
  ```
- 9. 启动调试器：
  ```
  idb -args tachyon.with_openmp dat/balls.dat &
  ```
- 10. 确保未选择序列化按钮。
- 11. 选择并行 ▶ 启用检测以启用数据竞争检测。
- 12. 按 F5 开始调试程序。程序应在数据竞争处停止（可能在 `render_one_pixel` 的 `serial++` 函数中）。再次按 F5。
- 13. 在线程数据共享事件窗口中，突出显示该事件，并从上下文菜单中选择添加筛选器 ▶ 到此数据对象。
- 14. 按 F5。程序将忽略与步骤 6 中标识的对象相关的所有事件，并在下一个数据竞争处停止。

## 修复数据竞争

在识别出数据竞争后，您现在需要提出一个解决方案。清单 11-2 提供了一种可能性。如果在 `ison`、`serial`、`mboxsize` 和 `local_mbox` 的声明之前，使用 `#pragma omp parallel` 构造放置并行区域的开始，则每个变量都将变为线程局部。

### 清单 11-2：通过移动并行区域来修复数据竞争

```
static void draw_task( void)
{
// Start a parallel region
#pragma omp parallel
{
    // Each thread will have its own copy of these variables
    int ison = 1;
    unsigned int serial = 1;
    unsigned int mboxsize = sizeof(unsigned int)*(max_objectid() + 20);
    unsigned int * local_mbox = (unsigned int *) alloc(mboxsize);
    memset(local_mbox, 0, mboxsize);
    // Workshare the loops between the threads
    #pragma omp for
    for(int y = starty; y < stopy; y++) {
        if (ison) {
            drawing_area drawing(startx, totaly - y, stopx-startx, 1);
            for (int x = startx; x < stopx; x++) {
                color_t c = render_one_pixel (x, y, local_mbox, serial, startx,
                stopx, starty, stopy);
                drawing_put_pixel(c);
            }
            ison = (video->next_frame()? 1 : 0);
        }
    }
}
return;
}
```

重新编译并重新运行应用程序后，图像应该完全干净。如果您再次运行数据共享分析，仍会检测到一些问题。这些问题主要与图像显示相关，在实际中与图像生成无关，因此此处不予解决。

## 活动 11-5：修复 OpenMP 数据竞争

在此活动中，您将修复数据竞争。不过，经过仔细检查，图像仍有瑕疵。如果您使用 Windows，请使用步骤 1–5；如果您使用 Linux，请使用步骤 6–10。

### PDE-Windows

- 1. 打开 build_with_openmp.cpp 文件，并使用清单 11-2 中的代码替换 draw_task 函数。
- 2. 从菜单生成 ▶ 生成 build_with_openmp 生成调试版本。
- 3. 按 Ctrl+F5 运行程序。
- 4. 将图像与活动 11-1 中的图像进行比较。您应注意到质量下降。
- 5. 使用 PDE 查看是否仍存在数据竞争。（参见活动 11-4 的步骤 2–5。）

### IDB-Linux

- 6. 打开 build_with_openmp.cpp 文件，并使用清单 11-2 中的代码替换 draw_task 函数。
- 7. 生成调试版本：
  ```
  export CXXFLAGS="-debug parallel"
  make build_openmp_debug
  ```
- 8. 运行程序：
  ```
  ./tachyon.with_openmp dat/balls.dat
  ```
- 9. 将图像与活动 11-1 中的图像进行比较。您应注意到质量下降。
- 10. 使用调试器查看是否仍存在数据竞争。（参见活动 11-4 的步骤 2–5。）

使用抑制筛选器可呈现一种检测和查找代码中数据竞争的直观模型。但是，此模式有一个副作用：由于每个文件都参与数据共享检测，因此会有较高的性能开销。更高效的方法是使用焦点筛选器。

## 使用焦点筛选器检查选定的代码部分

使用更复杂的示例时，专注于特定区域可能是一种更高效的工作方式。在抑制模式下，数据竞争检测应用于使用 Intel 编译器插桩的每个文件。这可能会生成大量需要检查的事件。如果您正在处理由多个开发者编写的大型项目，您可能希望仅关注您自己编写的代码。您可以在调试器中将其设置为焦点模式来实现此目的。

要启用焦点模式，请在线程数据共享事件窗口中选择使用筛选器集 (焦点) ▶ 焦点（参见图 11-13）。

在添加和创建任何筛选器之前，您可以修改代码示例以修复您已知的一些数据竞争。在清单 11-3 中，serial 和 ison 栈变量在 #pragma omp 语句中被声明为 firstprivate。这样，每个线程都会获得这些变量的自己的初始化副本。

![](img/6cf231bd95f5ddb5207149d4a602ff55_359_0.png)

### 图 11-13：将筛选器模式设置为焦点

### 清单 11-3：Tachyon 示例生成的图像

```
// This code fixes some of the data races but not all of them!
// WARNING: THERE ARE STILL SOME DATARACES IN HERE
static void draw_task( void )
{
    unsigned int serial = 1;
    int ison = 1;
    unsigned int mboxsize = sizeof(unsigned int)*(max_objectid() + 20);
    unsigned int * local_mbox = (unsigned int *) alloca(mboxsize);
    memset(local_mbox, 0, mboxsize);

    // Each thread has its own initialized copy of serial and ison
    #pragma omp parallel for firstprivate(serial, ison)
    for(int y = starty; y < stopy; y++) {
        if(ison) {
            drawing_area drawing(startx, totaly - y, stopx-startx, 1);
            for(int x = startx; x < stopx; x++) {
                color_t c = render_one_pixel( x, y, local_mbox, serial,
                    startx, stopx, starty, stopy);
                drawing.put_pixel(c);
            }
            ison = video->next_frame();
        }
    }
    return;
}
```

请注意，现在运行程序会生成近乎完美的图像。但是，如果您放大图像，将看到一些像素仍有错误的颜色，如图 11-14 所示。

![](img/6cf231bd95f5ddb5207149d4a602ff55_360_0.png)

### 图 11-14：仔细检查显示某些像素有误

### 创建筛选器

在运行数据共享分析之前，您必须定义感兴趣的区域。为此练习，local_mbox 栈变量未被声明为 firstprivate，因此所有线程仍在共享它。任何称职的程序员现在都应该已经修复了这一点，但它被忽略了；因此，数据共享错误仍然存在。

在插入任何类型的筛选器之前，您应该识别使用 local_mbox 的函数链。该变量首先在 render_one_pixel 函数中使用，该函数反过来将引用传递给 trace、intersect_object 和 grid_intersect 函数。

要插入筛选器：

- 1. 右键单击线程数据共享筛选器窗口，并选择新建代码范围筛选器。
- 2. 指定函数 (,,build_with_openmp.exe)function_name。

为 trace、intersect_object、grid_intersect 和 render_one_pixel 中的每个函数执行此操作后，窗口将类似于图 11-15。

![](img/6cf231bd95f5ddb5207149d4a602ff55_360_1.png)

### 图 11-15：线程数据共享筛选器窗口

首次创建筛选器时，其状态将标记为挂起。一旦启动调试会话，筛选器的状态将更改为活动。

启用数据竞争分析和调试后，检测到的第一个问题是 grid.cpp 中的 grid_intersect 函数中的问题。变量 ry->mbox 最初源自前面提到的 local_mbox 栈变量：


```
static void grid_intersect(grid * g, ray * ry)
{
// .
// code omitted
// .
while (1) {
if (tmax.x < tmax.y && tmax.x < tmax.z) {
cur = g->cells[voxindex];
// iterate through a linked list
while (cur != NULL) {
if (ry->box(cur->obj->id) != ry->serial) {
// THIS CODE CAUSES A DATA RACE!
ry->mbox(cur->obj->id) = ry->serial;
cur->obj->methods->intersect(cur->obj, ry);
}
// go to next link in the list
cur = cur->next;
}
}
// code omitted
// .
}
```

## 活动 11-6：使用聚焦过滤器

在此活动中，您将修复一些数据竞争。您将创建一个过滤器，以专注于捕获四个函数中的数据竞争。如果您使用 Windows，请使用步骤 1–6；如果您使用 Linux，请使用步骤 7–12。

### PDE-Windows

- 1. 打开 build_with_openmp.cpp 文件，并使用清单 11-3 中的代码替换 draw_task 函数。
- 2. 从菜单 Build ➤ Build_build_with_openmp 构建调试版本。
- 3. 右键单击“线程数据共享事件”窗口，并选择“使用筛选器集（聚焦）➤ 聚焦”。
- 4. 右键单击“线程数据共享筛选器”窗口，并选择“新建代码范围筛选器”。在“整个函数”字段中，添加文本 {,,build_with_openmp.exe}render_one_pixel，然后单击“确定”。
- 5. 使用以下函数名称重复步骤 4：
  - {,,build_with_openmp.exe}trace
  - {,,build_with_openmp.exe}intersect_objects
  - {,,build_with_openmp.exe}grid_intersect
- 6. 按 F5 调试程序。

### IDB-Linux

- 7. 打开 build_with_openmp.cpp 文件，并使用清单 11-3 中的代码替换 draw_task 函数。
- 8. 构建调试版本：
  ```
  export CXXFLAGS="-debug parallel"
  make build_openmp_debug
  ```
- 9. 右键单击“线程数据共享事件”窗口，并选择“使用筛选器集（抑制）➤ 聚焦”。
- 10. 右键单击“线程数据共享筛选器”窗口，并选择“新建代码范围筛选器”。在“整个函数”字段中，添加文本 {,build_with_openmp.exe}render_one_pixel。
- 11. 使用以下函数名称重复步骤 4：
  - {,build_with_openmp.exe}trace
  - {,build_with_openmp.exe}intersect_objects
  - {,build_with_openmp.exe}grid_intersect
- 12. 按 F5 调试程序。

## 修正 mbox 数据竞争

此时，您必须决定在哪里进行修复——是在并行化循环中，还是在检测到问题的函数中。

修复错误的一种方法是在数据竞争之前立即插入 #pragma critical 语句。共享变量被使用了两次，因此添加一个名为 localID 的局部变量将起作用：

```
#pragma critical
int localID = cur->obj_id;
if (ry->mbox[localID] == ry->serial) {
    ry->mbox[localID] = ry->serial;
}
```

代码现在是线程安全的，但在代码中插入临界区会引入性能惩罚，因为任何时候只有一个线程可以访问此代码；所有其他线程都必须等待。一个更好的解决方案是为每个线程创建一个独立的缓冲区。清单 11-4 正是这样做的。

清单 11-4 中的代码定义了一个新的 ParameterForRendering 类，其成员项 _ison、_serial、_mboxsize 和 _local_mbox 用于替换原始堆栈变量。_local_mbox 的初始化代码已从其原始位置移至构造函数 ParameterForRendering(unsigned int box_size)。

ParameterForRendering (const ParameterForRendering& input) 拷贝构造函数也已实现，因为编译器将在第一个 private 子句中隐式调用它。

原始堆栈变量已被 ParameterForRendering pars(mboxsize) 对象的实例化所替换。反过来，该对象在 #pragma omp for 循环中被声明为 firstprivate，为每个线程创建一个对象。

向 OpenMP 循环添加了 schedule (dynamic) 调度子句。当使用此调度循环运行代码时，您将看到每个光栅在相等的时间内绘制完成。在原始程序中，有些光栅完成得比其他光栅早得多。

## 清单 11-4：使用对象传递参数

```
// A new class used to hold the former stack variables
class ParameterForRendering {
public:
    int _ison;
    unsigned int _serial;
    unsigned int _mboxsize;
    unsigned int *_local_mbox;

public:
    // constructor
    ParameterForRendering(unsigned int box_size) :
        _ison(1),
        _serial(),
        _mboxsize(box_size),
        _local_mbox(NULL) {
        _local_mbox = (unsigned int *) malloc(_mboxsize);
        memset(_local_mbox, 0, _mboxsize);
    }

    // copy constructor
    ParameterForRendering(const ParameterForRendering &input) :
        _ison(input._ison),
        _serial(input._serial),
        _mboxsize(input._mboxsize),
        _local_mbox(NULL) {
        _local_mbox = (unsigned int *) malloc(_mboxsize);
        memset(_local_mbox, 0, _mboxsize);
    }

    // destructor
    ~ParameterForRendering() {
        free(_local_mbox);
    }
};

static void draw_task(void)
{
    unsigned int mboxsize = sizeof(unsigned int)*(max_objectid() + 20);

    // instantiate class object
    ParameterForRendering pars(mboxsize);

    // share loop iterations between threads
    // each thread gets its own initialized copy of 'pars'
#pragma omp parallel for firstprivate (pars) schedule (dynamic)
for(int y = starty; y < stopy; y++) {
    if (pars._ison) {
        drawing_area drawing(startx, stopy-y, stopx-startx, 1);
        for (int x = startx; x < stopx; x++) {
            color_t c = render_one_pixel (x, y, pars._local_mbox, pars._serial,
                startx, stopx, starty, stopy);
            drawing_put_pixel(c);
        }
        pars._ison = (video->next_frame()? 1 : 0);
    }
    return;
}
```

代码片段 Chapter11/11-4.cpp

在实现上述修改后，生成的图像没有任何缺陷。您可以在活动 11-7 中亲自尝试。一项有趣的任务是将此解决方案的性能与使用临界区的版本进行比较。

显示例程中仍然存在数据竞争问题，但此处不予处理。

## 活动 11-7：修复数据竞争

在此活动中，您将修复剩余的数据竞争。如果您使用 Windows，请使用步骤 1–3；如果您使用 Linux，请使用步骤 4–6。

### PDE-Windows

- 1. 打开 build_with_openmp.cpp 文件，并使用清单 11-4 中的代码替换 draw_task 函数。请注意，该清单还添加了一个新的 ParameterForRendering 类，该类将用于传递参数。
- 2. 从菜单 Build ➤ Build_build_with_openmp 构建调试版本。
- 3. 按 F5 调试程序。在被监控的四个函数中不应检测到任何数据竞争。

### IDB-Linux

- 4. 打开 build_with_openmp.cpp 文件，并使用清单 11-4 中的代码替换 draw_task 函数。请注意，该清单还添加了一个新的 ParameterForRendering 类，该类将用于传递参数。
- 5. 构建调试版本。
- 6. 按 F5 调试程序。在被监控的四个函数中不应检测到任何数据竞争。

## 关于过滤器的更多信息

过滤器是调试器的重要组成部分。它们可以帮助您在分析代码中的数据竞争时确定调查的位置和内容。如您已所见，存在两种不同类型的过滤器：抑制过滤器和聚焦过滤器。您不必将过滤器应用于所有代码；相反，您可以将过滤器应用于代码中的特定范围。表 11-1 显示如何将过滤器应用于不同范围。

### 表 11-1：指定过滤器范围

| 范围 | 用途 | 输入 |
| :--- | :--- | :--- |
| 整个函数 | 当您对来自特定函数的检测不感兴趣/感兴趣时使用。 | (function[,source][,module] ) |
| 整个源文件 | 当您对来自特定源文件的检测不感兴趣/感兴趣时使用。 | {.source[,module] } |
| 地址范围 | 用于过滤（排除/包含）翻译单元的完整地址范围。可以通过行范围或地址范围设置。 | {.source[,module] }@line |
| 数据范围/过滤器 | 用于过滤（排除/包含）来自任何特定数据的事件。 | 符号名称或地址。如果引用数组，还必须声明其大小。 |

您可以通过两种方式插入过滤器：要么直接从“线程数据共享事件”窗口中的某个事件插入，要么右键单击“线程数据共享筛选器”窗口。插入过滤器后，您可以在对话框中修改其属性（参见图 11-16 和 11-17），方法是右键单击“线程筛选器”窗口中的筛选器名称。

![](img/6cf231bd95f5ddb5207149d4a602ff55_365_0.png)

### 图 11-16：修改数据范围筛选器对话框





![](img/6cf231bd95f5ddb5207149d4a602ff55_366_0.png)

图 11-17：修改代码范围筛选器对话框

## 运行时调查：查看应用程序的状态

如表 11-2 所示，调试器提供多个专用窗口，帮助您调查应用程序及其线程的当前状态。

### 表 11-2：Intel 调试器窗口

| 窗口 | 描述 | 模型 |
| :--- | :--- | :--- |
| 任务 | 显示任务的状态、父任务以及生成的任务数量。 | OpenMP |
| 生成树 | 显示生成任务的树；未生成任何内容的任务显示为叶节点。 | OpenMP |
| 锁 | 显示锁的状态、锁的类型、持有锁的线程数量以及对锁的引用。 | OpenMP |
| 屏障 | 显示屏障的状态、已到达屏障的线程数量以及屏障的位置。 | OpenMP |
| 团队 | 显示支持并行区域的线程团队。 | OpenMP |
| 任务等待 | 显示 taskwait 的状态、taskwait 正在等待的任务数量以及 taskwait 的位置。 | OpenMP |
| Cilk 线程堆栈 | 显示工作线程的调用堆栈。 | Cilk Plus |

OpenMP 窗口提供关于团队层次结构以及任务与源代码之间关系的信息。这将帮助您识别线程正在执行的代码。

您可以通过单击工具栏上的相应按钮（参见图 11-18）或选择 Debug ➤ Intel Parallel Debugger Extension ➤ OpenMP ➤ [窗口]（参见图 11-19）来访问 OpenMP 窗口。

![](img/6cf231bd95f5ddb5207149d4a602ff55_367_0.png)

![](img/6cf231bd95f5ddb5207149d4a602ff55_367_1.png)

## 使用 OpenMP 任务窗口调查并行区域内的变量

使用清单 11-3 中的 Tachyon 解决方案，您可以使用 OpenMP 窗口调查在 #pragma omp parallel 区域内创建的变量发生了什么。但是，起初，要找出特定 OpenMP 任务使用了什么代码（和线程）似乎并不明显。

您可以使用任务窗口和生成树窗口的信息，将并行任务与特定线程关联起来。然后，您可以检查该线程的调用堆栈（及其局部变量），一直到并行区域内首次创建线程的位置。

图 11-20 显示了将 OpenMP 任务映射到正确调用堆栈所需的窗口。您可以按以下方式检查 OpenMP 任务的调用堆栈内容：

- 1. 在 OpenMP 的任务窗口中获取任务的线程 ID。在示例中，任务 47 的线程 ID 为 3400。
- 2. 在线程窗口中双击线程 3400。
- 3. 检查局部变量窗口以查看堆栈变量。在示例中，这些变量是线程特定的。
- 4. 检查调用堆栈窗口以查看函数层次结构。

![](img/6cf231bd95f5ddb5207149d4a602ff55_368_0.png)

图 11-20：检查 OpenMP 任务状态

## 使用 OpenMP 生成树窗口查看并行代码的行为

您可以使用 OpenMP 生成树窗口来确认您的 OpenMP 并行性按预期工作。例如，考虑斐波那契数计算器。斐波那契数是遵循 0、1、1、2、3、5、8、13 等序列的整数。每个斐波那契数都是序列中前两个数字之和。序列中的前两个数字始终是 0 和 1。清单 11-5 包含一个并行版本。加粗的代码使程序并行。如果删除该代码，您将得到原始串行版本。

清单 11-5：斐波那契计算器的简单实现

```
// This code has an ERROR in it which will cause a SEGMENTATION fault!
//#include <stdio.h>
long long int fibonacci(int n) {
    if (n > 1) {
        long long int r_1, r_2;
        // create a task to calculate the n-1 number
        #pragma omp task default(none) shared(r_1,n)
        {
            // recursive call
            r_1 = fibonacci(n - 1);
        }
        // create a task to calculate the n-2 number
        #pragma omp task default(none) shared(r_2,n)
        {
            // recursive call
            r_2 = fibonacci(n - 2);
        }
    } else {
        // exit point for the recursion
        // this seeds the first two numbers in the sequence
        // ie 0 and 1
        if (n==0) return 0;
        return 1;
    }
}

int main() {
    int i = 50;
    long long int t = 0 ;
    // create a parallel region
    #pragma omp parallel
    {
        // run as a single thread
        #pragma omp single
        // calculate the 50th number in the fibonacci sequence
        t = fibonacci(i);
    }
    printf("%d\n", t);
    return 0;
}
```

两个独立的 OpenMP 任务用于向 fibonacci 函数添加并行性。第一个任务计算 fibonacci (n-1)，第二个任务计算 fibonacci (n-2)。这应该生成一个生成任务树，每次执行 fibonacci 函数时分叉两次。

如果编译并执行代码，将发生段错误。图 11-21 显示了故障发生时的 OpenMP 生成树。虽然您可以看到从任务 55 生成了两个任务，但显示了一种奇怪的模式，与任务层次结构的预期行为不匹配。

![](img/6cf231bd95f5ddb5207149d4a602ff55_370_0.png)

图 11-21：斐波那契示例中错误并行化建议的生成树

问题的原因是缺少 taskwait 子句（参见清单 11-6 中的加粗代码）。缺少此语句会导致每个任务重叠，损坏堆栈并导致段错误和生成任务上的混乱。在 fibonacci 函数中在 return 语句之前插入 #pragma omp taskwait 语句应消除此效果。添加此内容后，两个任务都将运行完成。

清单 11-6 显示了带有 taskwait 子句的修改代码，图 11-22 显示了修正代码的生成树。

清单 11-6：斐波那契示例的正确并行化

```
#include <stdio.h>
long long int fibonacci(int n) {
    if (n > 1) {
        long long int r_1, r_2;

        // create a task to calculate the n-1 number
        #pragma omp task default(none) shared(r_1,n)
        {
            r_1 = fibonacci(n - 1);
        }

        // create a task to calculate the n-2 number
        #pragma omp task default(none) shared(r_2,n)
        {
            r_2 = fibonacci(n - 2);
        }
        // wait here until both tasks have finished running.
        #pragma omp taskwait

        return r_1 + r_2;
    } else {
        // exit point for the recursion
        // this seeds the first two numbers in the sequence
        if (n==0) return 0;
        return 1;
    }
}

int main() {
    int i = 50;
    long long int t = 0 ;

    // create a parallel region
    #pragma omp parallel
    {
        // run as a single thread
        #pragma omp single
        // calculate the 50th number in the fibonacci sequence
        t = fibonacci(i);
    }
    printf("%d\n",t);
    return 0;
}
```

![](img/6cf231bd95f5ddb5207149d4a602ff55_372_0.png)

图 11-22：修正并行斐波那契示例后的生成树

## 摘要

在程序运行时查看并行程序与其他章节中描述的错误检测技术是非常不同的体验。查找数据竞争和观察程序行为变成了一个动态过程，而不是批处理驱动的过程。

使用 Intel 调试器检测数据竞争在调试时带来了新的可见性和信心。在本章中，您使用调试器修复了 Tachyon 光线跟踪程序中的数据竞争，并纠正了斐波那契计算器中的执行顺序。您可以在第 14 章“九条并行编程天堂之路”中看到使用调试器的另一个示例，您将在其中使用它来检测 Cilk Plus 程序中的数据竞争。

第 12 章“基于事件的 VTune Amplifier XE 分析”展示了如何使用 Amplifier XE 查看您的程序使用 CPU 架构的情况。





## 基于事件的VTune Amplifier XE分析

### 本章内容

- 使用每条退役指令周期数（CPI）指标发现潜在的不健康程序
- 使用Amplifier XE的常规探索分析识别程序中的性能问题
- 深入分析架构热点
- 使用Amplifier XE的API控制数据收集

当我们生病时，大多数人都知道如何检查明显的症状。我们发烧了吗？身体哪里疼吗？脉搏正常吗？如果有一种简单的方法来衡量程序的健康状况，那该多好？好消息是，一些等效指标可以用来监控应用程序的健康状况，Amplifier XE可以用来获取这些测量值。

本章展示了如何使用Amplifier XE的架构分析类型来检查应用程序的健康状况。从对系统的全局视图开始，你将学习如何观察不同程序的运行情况。

### 目标架构

本章描述的原理可应用于任何CPU架构。但是，Amplifier XE的架构分析功能专门针对Intel设备。你无法在非Intel设备上执行本章中的活动。

## 测试应用程序的健康状况

在检查应用程序的健康状况时，需要确定几个事实。就像人一样，每个软件都有其独特的特征。即使两个程序做同样的事情——例如，预测天气——它们在内部运作方式也可能截然不同。这些内部差异通常直接影响程序运行的速度以及软件利用CPU的效率。编写良好的“健康”程序将高效运行，而编写不佳的“生病”程序可能运行缓慢并浪费CPU资源。

优化软件时需要询问的基本问题如下：

- 程序运行多久？
- 程序完成了多少工作？
- 程序是否存在低效问题？

幸运的是，所有Intel CPU都内置了可测量众多参数和统计信息的电子电路。两个基本参数（时钟周期和退役指令数）以及相关比率（每条退役指令周期数）可用于快速发现不健康的软件。

- 时钟周期显示程序消耗了多少个CPU周期。它们是时间度量。根据运行的处理器，时钟周期可能按每个逻辑核心或每个CPU来测量。
- 退役指令数衡量已经完全通过CPU流水线且未在途中被放弃的指令数量。退役指令代表程序正在完成的实际工作。
- 每条退役指令周期数（CPI）给出了每条执行指令平均耗时的周期数。公式如下：

```
CPI = clock ticks / instructions retired
```

你可以使用这个比率来衡量程序的效率。CPI值越低，程序效率越高。低是好，高是坏。

## 导致高CPI的原因是什么？

在现代CPU中，理论上每个周期可以退役四条指令，从而得到0.25的CPI；然而，如此低的数值很少实现。如果你的应用程序CPI低于1，说明运行得相当不错。在动手实践中，你将看到CPI值从26（糟糕）到约0.4（优秀）不等。

如果你分析程序的每个周期，会发现每个周期可以分为三种方式之一（参见图12-1）。

- 指令被执行并有效利用的周期（A）
- CPU无所事事的周期（B）
- 指令被读取并可能被执行，但随后被放弃或“丢弃”的周期（C）

![](img/6cf231bd95f5ddb5207149d4a602ff55_376_0.png)

总消耗周期数 = A + B + C

**图12-1：** CPU消耗的每个周期都可以根据其指令使用方式进行分类

健康的程序B和C类周期非常少，大多数周期都在被执行和使用。不健康的程序会有大量没有做任何有用工作的周期。B或C类周期越多，CPI越差。（请注意，A、B和C术语没有特殊含义；它们仅用于帮助识别图12-1中的各个部分。）

你可能会发现你的应用程序主要由其中一个部分主导。你可以使用Amplifier XE通过查找代码中的热点来检测这些不同的周期。

### 仅凭CPI是否足以作为健康度量？

虽然CPI可以用来指示某些程序浪费了周期，从而存在优化机会，但仅使用CPI有时可能会产生误导。

在本章后面的活动12-3和12-4中，你将看到矩阵乘法程序的速度有所提高，但CPI却变差了。

在进行任何优化工作时，始终要关注最基本的度量——即程序运行了多长时间；否则，你可能会花费大量无效时间来改善CPI，却最终得到一个运行更慢的程序。

### 进行系统范围分析

有时，在PC上使用Amplifier XE进行系统范围分析很有教育意义，可以查看哪些程序的CPI最好，哪些最差。要执行系统范围分析，首先将项目属性设置为Profile System，如图12-2所示，然后启动Lightweight Hotspots分析。这种热点分析使用CPU的性能监控功能，对运行中的程序影响非常小，并且能够对PC上运行的所有内容进行采样。

![](img/6cf231bd95f5ddb5207149d4a602ff55_377_0.png)

图12-2：编辑项目属性以启用系统范围分析

运行一次分析会话后，你可能会对结果着迷。图12-3显示了在双核笔记本电脑（即撰写本章所用的那台）上进行分析的结果。请注意，autochk.exe的CPU占用率高达近36。巧合的是，这个值是预期的。autochk.exe是Windows的一部分，设计为非CPU密集型，在后台运行执行一些维护活动。Amplifier XE会突出显示CPI值，以提醒你关注需要进一步调查的数值。

![](img/6cf231bd95f5ddb5207149d4a602ff55_377_1.png)

图12-3：系统范围分析揭示了每个程序的CPI值

查看不同程序的CPI很有趣，但这项练习也有严肃的一面。除了发现CPI外，你还可以使用相同的系统范围分析来查看是否有某个特定程序独占了所有CPU时间，如下面的故事所示。

在大学最近的一次代码优化培训中，一名学生抱怨他“优化过”的应用程序运行速度出乎意料地慢。通过使用Amplifier XE运行系统范围分析，变慢的原因变得显而易见。另一名用户登录到同一节点并运行了一个MP3播放器；该播放器已经运行了五天！经过进一步探索，MP3软件的用户被确认为大学IT部门的某人。一旦MP3播放器被终止，应用程序就按预期运行了。

> 在集群或其他高性能计算（HPC）环境中安装Amplifier XE时，请确保你的管理员了解Amplifier XE的功能。

## 活动12-1：进行系统范围分析

在本活动中，你将执行系统范围分析，以查看机器上程序的运行情况。你可以在Linux或Windows上运行此活动。

- 1. 从命令行启动Amplifier XE GUI：amplxe-gui
- 2. 通过选择File > New > Project创建一个新的第12章项目。在项目属性对话框中，从目标选项卡中选择Profile System。
- 3. 通过选择File > New > Analysis... > Algorithm Analysis > Lightweight Hotspots执行热点分析。
- 4. 约十秒后停止数据收集器。
- 5. 探索结果并找到以下内容：
  > CPI最大的应用程序
  > 任何以粉色突出显示的字段

## 执行热点分析

一旦确定某人身体不适，就需要进行更详细的诊断，医生会进行触诊、检查并提出适当的问题。医生需要找出问题所在，以便决定最佳治疗方案。有人抱怨感到发热


和有胃痛的人应该与疑似腿部骨折的人采取截然不同的处理方式。了解任何不适或疼痛的位置和性质对于正确诊断至关重要。

同样，一旦你通过查看CPU和程序运行时间确定程序运行不佳，就应该进行热点分析，以找出代码中的瓶颈所在。在识别出热点后，你还需要找出热点的原因并采取适当的补救措施。

## 热点分析类型

Amplifier XE 有两种热点分析类型：

- 轻量级热点分析 — 这使用基于硬件事件的采样，并对系统上运行的所有进程进行采样。这种收集类型的开销非常低。这种分析类型不会收集堆栈信息。轻量级热点分析可以应用于单个应用程序或整个系统，具体取决于你在项目属性中选择“分析系统”还是“启动应用程序”。如果你选择“启动应用程序”，则只会显示有关应用程序的信息；其余部分将被过滤掉。

- 热点分析 — 这采用用户模式采样，并且与轻量级热点不同，会收集堆栈和调用树信息。你不能使用这种分析来进行系统范围的分析；它用于分析单个应用程序或进程。有关此类分析的更多信息，请参见第6章，“在哪里进行并行化”。

> 为了减少对“轻量级热点分析”和“热点分析”这两个术语的混淆，本章余下部分将后者称为用户模式热点分析。

## 用户模式热点与轻量级热点

花几分钟了解两种分析类型之间的差异是值得的。本节中的屏幕截图使用第12章末尾清单12-3中的matrix.cpp代码。所使用的机器配备第二代Intel Core架构（又称Intel Sandy Bridge）3.0 GHz处理器，8GB内存，运行Centos 5（64位2.6.18内核）。CPU有4个核心并支持超线程，总共提供8个逻辑CPU。

## 结果选项卡

Amplifier XE在不同的选项卡中显示热点分析收集的数据（参见图12-4）。请注意，用户模式热点分析有五个选项卡，而轻量级热点分析只有四个选项卡。额外的选项卡“自上而下树”仅在用户模式热点分析中可用，因为只有这种分析收集堆栈和调用图信息。

![](img/6cf231bd95f5ddb5207149d4a602ff55_380_0.png)

(a) 轻量级热点

![](img/6cf231bd95f5ddb5207149d4a602ff55_380_1.png)

(b) 用户模式热点

图12-4：结果选项卡

### 摘要选项卡

当你选择摘要选项卡时，轻量级热点分析会提供两条额外信息：已退休指令和CPI速率（参见图12-5）。请注意，轻量级热点分析列出了两个似乎与操作系统相关的函数：vmlinux和_dl_relocate_object。暂停时间记录了分析在采集器暂停状态下运行的时间量。

![](img/6cf231bd95f5ddb5207149d4a602ff55_380_2.png)

(a) 轻量级

![](img/6cf231bd95f5ddb5207149d4a602ff55_380_3.png)

(b) 用户模式

图12-5：显示两种热点分析类型的摘要页面

### 自下而上选项卡

你可以在自下而上选项卡中根据不同对象（如进程、模块、线程等）对结果进行分组和显示。表12-1列出了两种热点分析类型中使用的不同对象。大多数术语你可能已经熟悉，或将在后面解释；然而，以下两个术语需要现在快速解释：

- Package指物理CPU。双CPU系统有两个Package。
- H/W context指逻辑CPU。

| 对象 | 轻量级 | 用户模式 |
| :--- | :--- | :--- |
| 进程 | Y | N |
| 模块 | Y | Y |
| 线程 | Y | Y |
| 源文件 | Y | Y |
| 函数 | Y | Y |
| 基本块 | Y | N |
| 代码位置 | Y | N |
| 类 | Y | Y |
| 硬件上下文 | Y | N |
| 封装 | Y | N |
| 帧 | Y | Y |
| 调用栈 | N | Y |
| OpenMP 区域 | N | Y |
| 任务类型 | N | Y |

图12-6显示了按模块/函数分组的轻量级热点示例。

![](img/6cf231bd95f5ddb5207149d4a602ff55_381_0.png)

图12-6：按模块/函数分组的轻量级热点

### 自上而下树选项卡

只有用户模式热点分析具有自上而下视图。该视图显示调用堆栈和时间线视图，如图12-7所示。

![](img/6cf231bd95f5ddb5207149d4a602ff55_382_0.png)

图12-7：用户模式热点分析的自上而下树选项卡

### 视图

所有分析类型都有默认视图。你可以通过单击分析标题旁边的旋转器来更改视图（参见图12-8）。轻量级热点分析有四个视图，而用户模式热点分析只有两个视图。视图只是呈现收集数据的不同方式。由于用户模式热点分析不收集任何硬件事件，因此只有两个视图可用。

![](img/6cf231bd95f5ddb5207149d4a602ff55_382_1.png)

(a) 轻量级热点

![](img/6cf231bd95f5ddb5207149d4a602ff55_382_2.png)

(b) 用户模式热点

图12-8：两种分析类型的不同视图

总而言之，两种热点分析类型之间的主要区别如下：

- 轻量级热点分析是系统范围的，但不收集调用堆栈信息。它收集CPU事件，因此可以显示CPI等指标。
- 用户模式热点分析不是系统范围的，但提供调用堆栈信息。这种分析主要关注程序各部分所花费的时间。它无法显示事件或CPI。

## 在代码中查找热点

回到手头的任务。进行热点分析的目的是确定代码的健康状况并了解任何瓶颈的性质。对于这种分析，你需要使用轻量级热点分析，而不是用户模式热点分析。

如图12-6所示，ijk_gcc.exe中最大的轻量级热点是main()函数，它使用了略超过7.5秒的CPU时间。这是每个单独硬件线程所用时间的总和。CPI为2.293，表明可能存在问题。通过单击热点，你可以深入到源代码（参见图12-9）。

![](img/6cf231bd95f5ddb5207149d4a602ff55_383_0.png)

图12-9：源代码视图

查看热点的C代码，你可以看到访问了三个数组（a、b和c）：

```c
for (i = 0; i < N; i++) {
    for (j=0; j<N; j++) {
        for (k=0; k<N; k++) {
            c[N*i+j] += a[N*i+k] * b[N*k+j];
        }
    }
}
// printf("%p, %p\n", &c[N*i+j], &a[N*i+k], &b[N*k+j]);
} } }
```

图12-9中源代码视图的右侧显示反汇编窗口（在表12-2中重复）。耗时最多的指令是`addsd`和`movsd`。

表12-2：汇编行

| 地址 | 行 | 汇编 | CPU 时间 |
|---|---|---|---|
| 0x400970 | 44 | cdqe | |
| 0x400972 | 44 | movsd (%r11,%rax,8), %xmm0 | 0.002s |
| 0x400978 | 44 | mulsd (%r10,%rdx,8), %xmm0 | 0.309s |
| 0x40097e | 44 | addsd (%rsi), %xmm0 | 5.314s |
| 0x400982 | 44 | movsd %xmm0, (%rsi) | 1.323s |
| 0x400986 | 43 | jne 0x400960 <Block 16> | 0.298s |

`addsd`和`movsd`指令都访问内存，因此根本问题可能与内存有关。如果你不是汇编指令专家，可以使用上下文相关的在线帮助来显示指令描述，如图12-10所示。

![](img/6cf231bd95f5ddb5207149d4a602ff55_384_0.png)

图12-10：在线指令帮助

该代码使用GNU GCC版本4.1.2构建为64位应用程序。如果你构建了32位应用程序或使用了不同的编译器，可能会得到不同的汇编指令。已捕获的事件尚未确切说明CPU中发生了什么，尽管根据你的性能分析经验，你可能能够猜测根本原因。

使用活动12-2中的说明亲自尝试轻量级热点分析。




## 活动 12-2: 进行轻量级热点分析

在此活动中，你将查找应用程序 memory.exe 中的热点。你可以在 Linux 或 Windows 上运行此活动。

- 1. 从清单 12-3（本章末尾）构建 matrix.cpp 应用程序：

# LINUX

```
g++ matrix.cpp -g -O2 -o matrix.exe
```

# WINDOWS

```
cl matrix.cpp /Zi /O2 -o matrix.exe
```

- 2. 在你已打开的 Amplifier 项目中（来自活动 12-1），启动新的 Amplifier 分析并选择轻量级热点（文件 ➤ 新建 ➤ 新建分析... ➤ 算法分析 ➤ 轻量级热点）。

- 3. 在项目属性目标选项卡中，选择启动应用程序。

- 4. 按下开始按钮启动分析。

- 5. 分析完成后，从自底向上选项卡中找出最大的热点。

- 6. 双击热点，并在源代码中查找以下内容：
  > 耗时最多的 C 语言行

  > 耗时最多的汇编指令

  > 瓶颈的 CPI 速率

- 7. 在摘要窗口中查看，并确认你发现的热点与摘要页面中提到的相同。（图 12-4 显示了可用于显示摘要页面的摘要按钮。）

## 进行常规探索分析

一位好医生会找出疾病的根本原因。有时原因显而易见，有时找出确切原因会很困难。检查软件时，你面临着同样的挑战。

你已经知道瓶颈在哪里，因此现在需要深入挖掘以找出热点的原因。Amplifier XE 的常规探索分析旨在帮助你完成此任务。常规探索分析查找可能导致问题的硬件问题。Amplifier XE 有多个版本的此分析类型，专用于不同的 CPU。本章使用针对 Intel 微架构代号 Sandy Bridge 的版本。如果你使用不同的版本（因为你的系统来自不同的 CPU 家族），结果可能会以不同方式分类。

分析完成后，将显示自底向上窗口，如图 12-11 所示。多个字段被高亮显示，以引起你对潜在问题的注意。

![](img/6cf231bd95f5ddb5207149d4a602ff55_386_0.png)

图 12-11：每个问题都被高亮显示的自底向上窗口

如图 12-12 所示，摘要页面识别出四个硬件问题：CPI 速率、后端受限流水线插槽、LLC 未命中和 DTLB 开销。图 12-12 仅显示摘要页面的顶部；列表下方还有更多条目，但没有一个被高亮显示。

![](img/6cf231bd95f5ddb5207149d4a602ff55_386_1.png)

图 12-12：常规探索分析的摘要

> 当你将鼠标悬停在每个高亮字段上时，将显示问题描述和阈值公式。当比率超过阈值时，Amplifier 会将字段高亮显示为粉色。

除 CPI 之外，每个比率的值都在 0 到 1 之间。值越接近 0，性能越好。在进一步探索这些条目的含义之前，请尝试活动 12-3。

## 活动 12-3: 进行常规探索分析

在此活动中，你将在 matrix.cpp 上运行常规探索分析并发现根本硬件问题。你可以在 Linux 或 Windows 上运行此活动。

- 1. 如果你尚未这样做，请从清单 12-3 构建 matrix.cpp 应用程序：

# LINUX

```
g++ matrix.cpp -g -O2 -o matrix.exe
```

# WINDOWS

```
cl matrix.cpp /Zi /O2 -o matrix.exe
```

- 2. 启动新的 Amplifier 分析并选择常规探索。
  - 文件 > 新建分析...

- 3. 在项目属性目标选项卡中，选择启动应用程序，并确保要启动的应用程序是 matrix.exe。

- 4. 在预构建分析类型列表中，选择 < CPU 架构 > > 常规探索，其中 CPU 架构将是以下之一：
  - 高级 Intel Core 2 处理器系列分析
  - 高级 Intel 微架构代号 Nehalem 分析
  - 高级 Intel 微架构代号 Sandy Bridge 分析
  - 高级 Intel Atom 处理器分析

Amplifier XE 只允许你选择适合你 CPU 的分析类型。如果你选择无效选项，将显示消息“此分析类型仅适用于基于...的处理器”，并且开始按钮将被禁用。

- 5. 选择开始按钮启动分析。

- 6. 分析完成后，查看摘要页面。你应该会看到一些字段被高亮显示为粉色。

- 7. 浏览自底向上视图并找出最大的热点。

- 8. 通过双击热点导航到源代码，并确定哪个源代码行导致了问题。

### 速成解剖学课

优化代码最令人生畏的方面之一是理解 CPU 的内部工作原理。幸运的是，Amplifier XE 通过提供预定义的分析类型以及屏幕上的有用说明来提供帮助。以下是附加到 CPI 比率的说明示例：

> > 每条退役指令周期数，或 CPI，是一项基本性能指标，指示每条执行的指令大约花费了多少时间（以周期为单位）。现代超标量处理器每个周期可发射多达四条指令，表明理论上最佳 CPI 为 0.25。但各种影响（长延迟内存、浮点或 SIMD 操作；由于分支预测错误而未退役的指令；等等）往往会提高 CPI。CPI 为 1 通常被认为对 HPC 应用程序是可接受的，但不同应用领域会有非常不同的预期值。尽管如此，CPI 是判断应用程序性能调优整体潜力的绝佳指标。

### CPU 内部结构

正如在向医生描述疼痛时知道身体各部分的名称很有帮助一样，了解一些术语来帮助描述瓶颈也很有帮助。

图 12-13 显示了典型处理器的高级视图，分为两个部分：前端和后端。

![](img/6cf231bd95f5ddb5207149d4a602ff55_388_0.png)

图 12-13：CPU 的基本模块

前端负责以下内容：

- 从内存获取指令。
- 将指令解码为微操作，这是 CPU 理解的格式。
- 预测分支指令的方向，并在实际需要之前预取这些指令。

后端负责以下内容：

- 执行微操作。多个执行引擎可以并行运行，从而提供指令级并行性。某些引擎专用于特定类型的指令。
- 退役指令。
- 保留退役指令的顺序布局。某些微操作将乱序执行。重排序机制确保所有退役指令将以它们在原始源代码中出现的相同顺序退役。

前端和后端之间的缓冲区有助于缓解称为*停顿*的延迟。只要微操作存储在缓冲区中，即使前端出现停顿，后端仍可从缓冲区获取微操作。这减少了前端停顿导致后端停顿的可能性。事实上，CPU 中许多缓冲区未在图 12-13 中显示。

### 执行行为类别

如前所述（在“什么导致高 CPI？”部分中），程序的周期可以分为有用工作周期和无用工作周期。不同的周期类别由代码在 CPU 上的执行方式引起。执行类别可分为以下四种类型，所有这些类型都可能表明存在可进行调优优化的空间：

- 退役主导执行
- 前端受限执行
- 后端受限执行
- 取消主导执行

在以下每个图表（图 12-14 至 12-17）中，指令通过 CPU 的流程由箭头显示。箭头的粗细表示吞吐量。图表中的某些块有阴影，表示大量活动（或瓶颈），而其他块没有阴影，表示这些块几乎没有活动。

你的程序可能在程序的不同部分显示所有这些特征，也可能由一种特定类型的行为主导。

### 退役主导执行

在退役主导执行中，CPU 的所有不同阶段都在高效工作，没有显著停顿（参见图 12-14）。通常，CPI 会较低（例如小于 0.4），CPU 利用率将接近 100%。优化的主要机会在于减少需要执行的代码量。

![](img/6cf231bd95f5ddb5207149d4a602ff55_389_0.png)

图 12-14：退役主导执行

### 前端受限执行

如图 12-15 所示，前端受限代码无法为后端提供足够的微操作。前端问题通常由以下原因引起：

- 获取代码时的延迟——例如，由于指令缓存未命中
- 解码指令所需的时间



## 后端受限执行

后端受限代码无法接受来自前端的微操作。前端提供的微操作数量超过了后端能够处理的数量，导致后端的内部队列已满。这通常是由于后端的数据结构被等待缓存中数据的微操作所占用引起的。

图 12-16 中的空心箭头旨在表明，前端有能力提供许多指令，但由于后端繁忙而无法做到。

![](img/6cf231bd95f5ddb5207149d4a602ff55_390_1.png)

## 取消主导执行

在取消主导执行中，许多微操作被取消或“丢弃”（参见图 12-17）。出现这种行为的最常见原因是前端错误预测了分支指令。你经常在数据库应用程序或进行大量指针追逐的代码中看到这种行为，例如在链表中。

![](img/6cf231bd95f5ddb5207149d4a602ff55_390_2.png)

## 修复硬件问题

经验丰富的医生会考虑他已知的事实，过滤掉不重要的数据，并根据他的知识和经验做出诊断。理想情况下，在做出正确诊断后，医生会开出正确的处方。

你已经看到，Amplifier XE 在收集事实和过滤不重要数据方面做得非常出色，最终得出了四个问题的列表。你可能没有注意到，但你执行的常规探索分析捕获了30多种不同类型的事件，并根据至少26条不同的规则检查了每个热点。

该过程的下一步是修复已识别的问题。听起来很简单，不是吗？问题是，应该先修复哪个问题？以下是一些可以帮助你的指导原则：

- 始终一次只修复一个问题。即使你知道如何一次修复多个问题，也始终只专注于一个。修复一个问题通常会对其他问题产生根本性影响；因此，最好一步一步来，在每次修复之间进行新的分析。

- 你可以按照修复比例最高的问题的顺序来选择修复问题的顺序，也可以使用表 12-3，该表按可能性的大致顺序列出了最常见的问题。

表 12-3: 建议的问题修复顺序

| 优先级 | 问题 | 特征 |
| :--- | :--- | :--- |
| 1 | 缓存未命中 | 后端受限 |
| 2 | 竞争访问 | 后端受限 |
| 3 | 其他数据访问问题 | 后端受限 |
| 4 | 分配停顿 | 后端受限 |
| 5 | 微辅助 | 退役主导 |
| 6 | 分支错误预测和机器清除 | 取消主导 |
| 7 | 前端停顿 | 前端受限 |

如前图 12-12 所示，Amplifier XE 识别的四个问题如下：

- CPI 比率 — 高 CPI 比率是其他硬件问题的结果。一旦这些问题得到修复，CPI 将下降。

- 后端受限流水线插槽 — 在运行这些测试的机器上（Sandy Bridge），前端每个周期最多可向后端提供4个微操作。后端受限意味着后端无法接受足够的操作来匹配前端提供它们的速率。

- LLC 未命中 — LLC 未命中是性能不佳的最常见原因之一。

DTLB 开销 — 数据转换后备缓冲区用于支持内存访问。此表的部分副本通常保存在缓存中。如果程序访问的内存地址未被缓存中的 DTLB 引用，则必须从外部内存加载新的 DTLB 条目，从而导致高开销。

以表 12-3 为指南，首先解决 LLC 未命中问题。

## 减少缓存未命中

用于矩阵乘法的代码 matrix.cpp 以缓存低效的方式访问内存。图 12-18 显示两个 4x4 矩阵 a 和 b 相乘，结果存储在矩阵 c 中。在图 12-18(a) 中，嵌套循环使用变量 i、j 和 k，最外层循环使用 i，最内层循环使用 k。图示显示每个矩阵都位于 L1 缓存中并占用两个缓存行。

![](img/6cf231bd95f5ddb5207149d4a602ff55_392_0.png)

```
for (i = 0; i < 4; i++) {
  for (j=0; j < 4; j++) {
    for (k=0; k < 4; k++) {
      c[4*i+j] += a[4*i+k] * b[4*k+j];
    }
  }
}
```

```
for (i = 0; i < 4; i++) {
  for (k=0; k < 4; k++) {
    for (j=0; j < 4; j++) {
      c[4*i+j] += a[4*i+k] * b[4*k+j];
    }
  }
}
```

![](img/6cf231bd95f5ddb5207149d4a602ff55_392_1.png)

## 图 12-18: 缓存低效和缓存友好的访问

单元格内的数字用于显示嵌套循环的每次迭代中访问哪个单元格。带下划线的数字表示对同一单元格的四次连续访问序列。

在图 12-18(a) 中，你可以看到以下内容：

- 矩阵 a 在每次迭代中按顺序访问。
- 矩阵 c 的第一个单元格在循环 0 到 3 中被访问，第二个单元格在循环 4 到 7 中被访问。
- 矩阵 b 单元格的访问不是顺序的，缓存行边界在交替循环之间被遍历。

虽然此图仅显示 4 x 4 矩阵，但你可以想象，在非常大的矩阵中，图 12-18(a) 的代码会导致每次读取矩阵 b 之间访问的地址出现巨大间隙，并导致一直到最后一级缓存的缓存未命中。

你可以通过更改循环顺序来交换 i 和 j 来解决缓存未命中问题。这使得对每个单元格的访问变得顺序，如图 12-18(b) 所示。

使用此修改重新运行代码会使应用程序运行得快得多。

表 12-4 显示了对修改后的应用程序进行常规探索分析的结果。你可以看到以下内容：

- 应用程序运行速度提高了五倍多。
- CPI 比率大幅改善。
- 缓存未命中（LLC）减少了10倍。
- DTLB 开销也大幅降低。
- 后端受限流水线插槽减少了5倍。
- 前端受限流水线插槽增加了。

表 12-4: 原始代码与循环交换代码的比较

| 问题 | 原始 | 交换后 |
|---|---|---|
| 已用时间 | 7.801 | 1.535 |
| CPI 比率 | 2.303 | 0.410 |
| 后端受限流水线插槽 | 0.84 | 0.159 |
| LLC 未命中 | 0.687 | 0.073 |
| DTLB 开销 | 0.625 | 0.010 |
| 前端受限流水线插槽 | 0.040 | 0.163 |

在修复了第一个问题后，是时候转向下一个问题了。尽管后端受限流水线插槽已大幅减少，但它们仍然存在，需要进一步解决。

## 使用更高效的指令

在应用程序的汇编视图中，你可能已经注意到乘法是使用 mulsd 指令执行的。该指令是标量 SSE 指令——也就是说，它一次只对一个值进行操作。提高性能的一种方法是改用打包 SSE 指令。你可以通过指令名称中是否存在字母 s 和 p 来判断指令是标量还是打包。以下代码片段显示在内层循环中使用了打包 SSE 指令：

```
for (j=0; j <N; j++) {
 res = _mm_mul_pd(*pA,pB[j]);
 res = _mm_hadd_pd (res, res);
 _mm_store_sd(&c[N*i+j], res);
}
```

使用打包指令，速度应该提高约两倍，因为打包 SSE 指令可以在一条指令中计算两个双精度浮点值。

列表 12-4（在章节末尾）中 `main()` 函数的新版本将打包 SSE 指令插入了代码。对代码进行了三项主要更改：

- 使用 `__mm_malloc` 函数将动态分配的内存对齐到 16 字节边界；然后使用 `__mm_free` 函数释放它。
- 使用两个指针 `pA` 和 `pB`（类型为 `__m128d`）分别指向矩阵 `a` 和 `b`。
- 计算使用 SSE 指令进行。`__mm_hadd` 函数执行水平加法，将向量化乘法的结果相加。

表 12-5 给出了新结果，将其与已交换循环的版本进行比较。已用时间减少，但请再次注意 CPI 已增加。两个加粗的项目在 Amplifier XE 中以粉色突出显示，表明需要进一步调查。

| 问题 | 循环交换后 | SSE |
|---|---|---|
| 已用时间 | 1.535 | 0.960 |
| CPI 比率 | 0.410 | 0.591 |
| 后端受限流水线插槽 | 0.159 | **0.233** |
| LLC 未命中 | 0.073 | 0.178 |
| DTLB 开销 | 0.010 | 0.016 |
| 前端受限流水线插槽 | 0.163 | 0.144 |
| 机器清除 | 0 | **0.027** |

显然，你仍有更多机会优化代码，但与其在代码中使用 SSE 内置函数，不如尝试不同的策略，使用 Intel 编译器自动执行优化。

## 使用 Intel 编译器

在本章迄今为止，代码一直使用 GNU GCC 构建。如果你使用 Intel 编译器，你会发现它既自动进行循环交换，又使用 SSE 指令。图 12-19 显示了使用 Intel 编译器构建列表 12-3 的结果。首先要注意的是，速度再次提高，尽管 CPI 变差了。





![](img/6cf231bd95f5ddb5207149d4a602ff55_395_0.png)

图 12-19: 使用 Intel 编译器的结果

Amplifier XE 已识别出仍有更多优化工作可以探索。由于本章主要关于使用 Amplifier XE，此处将不再继续优化工作。如果您想考虑一些更多优化技术，请参阅第 4 章，“生成优化代码。”

## 活动 12-4：优化应用程序

在此活动中，您将修复活动 12-3 中识别的硬件问题。在前两部分中，通过修改代码实现优化。在最后一部分，通过使用 Intel 编译器自动实现优化。您可以在 Linux 或 Windows 上运行此活动。

### 实现循环交换

- 1. 将清单 12-3 的内容复制到名为 swapped.cpp 的文件中。
- 2. 交换三个嵌套循环，使顺序如下：

```
// do the matrix calculation c = a * b
for (i = 0; i < N; i++) {
    for (k=0; k<N; k++) {
        for (j=0; j<N; j++) {
            c[N*i+j] += a[N*i+k] * b[N*k+j];
        }
    }
}
```

- 3. 生成 swapped.cpp:

### LINUX

```
g++ swapped.cpp -g -O2 -o swapped.exe
```

### WINDOWS

```
cl swapped.cpp /Zi /O2 -o swapped.exe
```

- 4. 确保“项目属性”页面指向 swapped.exe。
- 5. 启动新的 Amplifier XE 分析并选择“常规勘探”（遵循与活动 12-3 第 4 步相同的说明）。
- 6. 按“开始”按钮启动分析。
- 7. 分析完成后，查看摘要窗口。应有粉色高亮的字段。（结果可能会有所不同，具体取决于您运行的 PC。您甚至可能发现结果中没有高亮字段。）
- 8. 浏览到“自底向上”视图并找到最大热点。
- 9. 通过双击热点导航到源代码，并确认摘要页面中的硬件问题与该行相关联。

### 使用 SSE 指令加速代码

- 10. 将清单 12-3 的内容复制到名为 sse.cpp 的文件中。
- 11. 使用清单 12-4 中的代码替换 main 函数。
- 12. 生成 sse.cpp:

### LINUX

```
g++ sse.cpp -msse3 -g -O2 -o sse.exe
```

### WINDOWS

```
cl sse.cpp /Zi /O2 -o sse.exe
```

- 13. 重复步骤 4 至 9，查看 sse.exe。

### 使用 Intel 编译器

- 14. 使用 Intel 编译器重新生成原始 matrix.cpp（您在此活动第 1 步中创建的文件）:

### LINUX

```
icc matrix.cpp -g -O2 -o intel.exe
```

### WINDOWS

```
icl matrix.cpp /Zi /O2 -o intel.exe
```

- 15. 重复步骤 4 至 9，查看 intel.exe。

## 使用 Amplifier XE 的其他工具

像所有优秀的医生一样，您会希望使用一系列仪器来帮助诊断不健康的应用程序。Amplifier XE 的仪器包包括：

- 预定义分析类型
- 视图点
- APIs
- 命令行界面
- 上下文相关的帮助和基于 Internet 的资源

### 使用预定义分析类型

您已经看到，可以从轻量级热点分析中收集时钟滴答、已退休指令数和 CPI。您还使用常规勘探分析来发现代码中的问题。要对程序进行更详细的检查，可以使用其他预定义分析类型之一。

CPU 可以生成数百种不同类型的事件。使用 Amplifier XE 的预定义分析类型可以免去选择正确事件的麻烦。表 12-6 显示了可用的分析类型。

表 12-6：用于 CPU 架构级分析的预定义分析类型

| 分析 | 描述 |
|---|---|
| 常规勘探 | 作为高级分析的起点，识别并定位影响性能的最重要的硬件问题 |
| 内存访问 | 识别内存访问问题影响性能的位置 |
| 周期和微操作 | 识别微操作流问题影响性能的位置 |
| 带宽 | 识别内存带宽问题影响性能的位置 |
| 带宽细分 | 识别内存带宽问题影响性能的位置；事务被细分为读取和写回 |
| 前端调查 | 识别前端问题影响性能的位置 |
| 自定义设计 | 使您能够基于任何预定义类型创建自己的分析类型 |

### 使用视图点

Amplifier XE 有多种不同的视图点，表示分析结果。当前视图点的名称显示在结果选项卡中，紧跟在分析类型名称之后。图 12-20 显示了视图点菜单，您可以通过单击扳手图标来访问。

![](img/6cf231bd95f5ddb5207149d4a602ff55_398_0.png)

### 图 12-20：更改视图点

有时在不同视图点之间切换是有价值的。例如，在常规勘探视图点中，您可能希望通过切换到硬件事件计数视图点来查看实际事件计数。图 12-21 显示了此类视图点的摘要页面。在不同视图点中，Amplifier XE 使用现有数据但以不同布局呈现。在切换视图点时，不会丢失数据也不需要重新采样。

![](img/6cf231bd95f5ddb5207149d4a602ff55_398_1.png)

### 图 12-21：硬件事件计数视图点

### 使用 APIs

Amplifier XE 有多个 API，您可以将其插入程序以控制分析。表 12-7 列出了在进行基于事件的分析时常用的一些 API。还有一些其他用户模式 API 可用，它们已在前面的章节中描述过。

表 12-7：支持的 APIs

| 暂停/恢复 API | 描述 |
|---|---|
| __itt_pause | 插入暂停命令，使应用程序继续运行但不收集分析信息。 |
| __itt_resume | 插入恢复命令，使应用程序继续运行并收集分析信息。 |
| 帧 API | |
| __itt_domain_create | 创建一个域以保存帧数据。您可以创建多个域，以帮助在 GUI 中将数据分离到不同的分组中。 |
| __itt_frame_begin_v3 | 标记帧的开始。 |
| __itt_frame_end_v3 | 标记帧的结束。 |

> 撰写本文时，某些 API 名称正在更名。如果在使用 API 示例时出现未解析的外部符号，请查看头文件 <Amplifier XE install dir>/include/ittnotify.h 或查看在线文档。

您可以使用暂停和恢复 API 分别从被测试应用程序内部打开和关闭数据收集。帧 API 用于测量两个标记（或帧）之间的时间。当您想要获取源代码中两个位置之间的准确计时信息时，请使用帧 API。

### 暂停和恢复 API

清单 12-1 使用 __itt_pause() 和 __itt_resume() 函数分别暂停和恢复数据收集。代码由两个函数 LoopOne() 和 LoopTwo() 组成。这些函数的内容不重要；它们只是添加以使示例在分析时运行足够长。__ITT_PAUSE 和 __ITT_RESUME 用户定义宏用于根据是否定义 USE_API 宏来包含和排除代码中的 API。

### 清单 12-1：使用暂停和恢复 API 的示例

```
#include <stdio.h>
#define USE_API
#ifdef USE_API
#include "ittnotify.h"
#define ITT_PAUSE __itt_pause()
#define ITT_RESUME __itt_resume()
#else
#define ITT_PAUSE
#define ITT_RESUME
#endif
int LoopTwo()
{
    int i;
    for (i = 0; i < 10000000; i++);
    return i;
}
int LoopOne(int i)
{
    i++;
    if (i > 50)
        return i;
    for (int j = 0; j < 10000000; j++);
    return LoopOne(i);
}
int main(int argc, char * argv[])
{
    int a,b;
    ITT_PAUSE; // start paused
    a = LoopOne(0);
    printf("LoopOne Returns %d\n",a);
    ITT_RESUME; // collect data
    b = LoopTwo();
    printf("LoopTwo Returns %d\n",b);
    ITT_PAUSE; // pause data collection
    return a + b;
}
```

如果您尝试生成此代码，必须添加 libittnotify.lib，您可以在 Amplifier\lib32 或 Amplifier\lib64 文件夹中找到它。如果您正在生成 64 位应用程序，请使用 lib64 版本；否则，请使用 lib32 版本。

您可以使用暂停和恢复 API 来减少收集的数据量。表 12-8 显示了使用和不使用暂停/恢复时收集的数据总大小。





| 方法 | 数据大小 |
|---|---|
| 无暂停 | 92.2k |
| 带暂停/恢复 | 42.0k |

## 帧 API

帧率分析已添加到 Amplifier XE 中，以帮助游戏程序员分析每秒显示多少帧或图片。尽管最初是面向游戏程序员开发的，但帧 API 可以应用于任何代码。清单 12-2 显示了一个迭代 100,000 次的循环——这就是本示例中的帧。在循环中，插入了两个延迟以模拟耗时不同的帧。

![](img/6cf231bd95f5ddb5207149d4a602ff55_401_0.png)

## 清单 12-2：使用帧 API 的示例

```
#include <ittnotify.h>

int main()
{
    __itt_domain* pd = __itt_domain_create( "Time" );
    pd->flags = 1; // enable domain

    for(int i = 0; i < 100000; i++)
    {
        // mark the beginning of the frame
        __itt_frame_begin_v3( pd,NULL);

        // simulate frames with different timings
        if(i%3)
        for(int j = 0; j < 30000; j++); // a delay
        else
        for(int j = 0; j < 11200; j++); // another delay

        // mark the end of the frame
        __itt_frame_end_v3( pd,NULL);
    }

    return 0;
}
```

代码片段 Chapter12\12-2.cpp

在 Windows 上，可以使用以下命令构建程序：

```
cl /Od /Zi main.cpp -I"%VTUNE_AMPLIFIER_XE_2011_DIR%\include"
"%VTUNE_AMPLIFIER_XE_2011_DIR%\lib64\libittnotify.lib"
```

图 12-22 显示了分析的放大视图。在时间线视图中，有一个额外的栏显示帧率。在时间线顶部，每个帧都用蓝色线标记。底向上窗格按帧域/帧类型/帧函数组织。请注意，Amplifier XE 将帧分为快帧和慢帧。

![](img/6cf231bd95f5ddb5207149d4a602ff55_402_0.png)

## 图 12-22：帧分析示例

> 第 15 章，“CERN 对撞机中的平行轨道拟合”，包含使用帧 API 的另一个示例。

## 从命令行使用 Amplifier XE

可以使用 Amplifier 的命令行界面 (CLI) 来收集、比较和查看分析数据。该工具使用与 GUI 版本相同的数据收集器，因此收集的数据具有与从 GUI 启动的分析相同的详细程度。CLI 的设计目的是使 Amplifier 可用于脚本和自动化测试环境。

可以通过在“分析类型”窗口中单击“获取命令行”按钮，从现有项目生成命令行（参见图 12-23）。

![](img/6cf231bd95f5ddb5207149d4a602ff55_403_0.png)

## 图 12-23：带有“获取命令行”按钮的“分析类型”窗口

以下是命令行语法：

```
ampl-cl <action-option> [modifier-options] [--] <target> [target-options]
```

- <action-option> 是 Amplifier XE 执行的操作 — 例如，收集数据或生成性能报告。
- [modifier-options] 是定义操作的各种命令行选项。
- <target> 是要分析的应用程序。
- [target options] 是分析应用程序的选项。

例如：

```
$ ampl-cl -collect hotspots -r r001hs -- C:\test\example.exe
```

- -collect 是一个操作。
- hotspots 是操作选项的参数。
- -r 是一个修饰符选项。
- r001hs 是修饰符选项的参数。
- C:\test\example.exe 是目标。
- 如果已正确安装 Parallel Studio XE，则命令 ampl-xe 应可从 Parallel Studio XE 命令提示符 (Windows) 和命令 shell (Linux) 中使用。

## 查找更多信息

以下是一些您可能会发现有用的资源：

- 随 Amplifier XE 提供的在线帮助
- Intel 64 和 IA-32 架构软件开发人员手册 (www.intel.com/products/processor/manuals)
- 《软件优化食谱，第二版：IA-32 平台的高性能配方》，Richard Gerber 等作者 (www.intel.com/intelpress)
- 《VTune 性能分析器精要：软件开发人员的测量与调优技术》，James Reinders 作者 (www.intel.com/intelpress)
- 用户论坛，例如 http://software.intel.com/en-us/forums/intel-vtune-performance-analyzer

## 示例应用程序

![](img/6cf231bd95f5ddb5207149d4a602ff55_404_0.png)

## 清单 12-3：matrix.cpp

```
//Naive matrix multiply
//Warning, this implementation is SLOW!
#include <stdio.h>
#include <time.h>
#include <stdlib.h>

#define DEFAULT_SIZE 1000

// pointers for matrices
double *a, *b, *c;
int N; // stores width of matrix(if N = 2, then matrix will be 2 * 2)

// function prototypes
void init_arr(double a[]);
void print_arr(char* name, double array[]);
void zero_arr(double a[]);
int main(int argc, char* argv[])
{
    clock_t start, stop;
    int i,j,k;

    // if user does not input matrix size, DEFAULT_SIZE is used
    if(argc == 2)
    {
        N = atoi(argv[1]);
    }
    else
        N = DEFAULT_SIZE;

    // allocate memory for the matrices
    a = (double *)malloc(sizeof (double) * N * N);
    if(!a) {printf("malloc failed!\n");exit(999);}

    b = (double *)malloc(sizeof (double) * N * N);
    if(!b) {printf("malloc b failed!\n");exit(999);}

    c = (double *)malloc(sizeof (double) * N * N);
    if(!c) {printf("malloc c failed!\n");exit(999);}

    init_arr(a);
    init_arr(b);
    zero_arr(c);

    start = clock();

    // do the matrix calculation c = a * b
    for (i = 0; i < N; i++) {
        for(j=0; j<N; j++) {
            for (k=0; k<K; k++) {
                c[N*i+j] += a[N*i+k] * b[N*k+j];
            }
        }
    }

    stop = clock();

    // print how long program took.
    printf("%-6g ", ((double)(stop - start)) / CLOCKS_PER_SEC);

    // free dynamically allocated memory
    free(a);
    free(b);
    free(c);
}

// print out a matrix
void print_arr(char * name, double array[])
{
    int i,j;
    printf("\n%s\n",name);
    for (i=0;i<N;i++) {
        for (j=0;j<N;j++) {
            printf("%9g\t",array[N*i+j]);
        }
        printf("\n");
    }
}

// initialize array to values between 0 and 9
// this is just to make the printout look better
void init_arr(double a[])
{
    int i,j;
    for (i=0; i<N; i++) {
        for (j=0; j<N;j++) {
            a[i*N+j] = (i+j+1)%10;
        }
    }
}

// initialize array entries to zero
void zero_arr(double a[])
{
    int i,j;
    for (i=0; i< N;i++ )
    for (j=0; j<N;j++ )
    a[i*N+j] = 0;
}
```

代码片段 Chapter12\\matrix.cpp

## 清单 12-4：使用 SSE 指令优化计算

```
// This code should be used to replace the function main()
// from Listing 12-3.
// NOTE: this is not the BEST solution! The best solution is
// simply to build the original code with the Intel Compiler.

// We need some additional headers
#ifdef _WIN32
#include <intrin.h>
#else
#ifdef __INTEL_COMPILER
#include <pmmintrin.h>
#else
#include <xmmintrin.h>
#endif
#endif

int main(int argc, char* argv[])
{
    clock_t start, stop;
    int i, j,k;

    if(argc == 2)
    {
    N = atoi(argv[1]);
    }
    else
    N = DEFAULT_SIZE;

    // printf("Using Size %d\\n", N);
    a = (double *)_mm_malloc(sizeof( double) * N * N,16);
    if(!a) {printf("malloc a failed!\n");exit(999);}

    b = (double *)_mm_malloc(sizeof( double) * N * N,16);
    if(!b) {printf("malloc b failed!\n");exit(999);}

    c = (double *)_mm_malloc(sizeof ( double) * N * N,16);
    if(!c) {printf("malloc c failed!\n");exit(999);}

    init_arr(a);
    init_arr(b);
    zero_arr(c);

    __m128d *pA;
    __m128d *pB;
    start = clock();

    for (i = 0; i < N; i++) {
        for (k=0; k<N; k+=2) {
            pA=(__m128d *)a+N*(i*k);
            pB = (__m128d *)&b[N*k];
            _mm_load_pd2(&pA[N*i]);
            _mm_store_pd(&c[N*i],zero_pd);
            for (j=0; res = _mm_mul_pd(*pA,pB[j]));
            res = _mm_hadd_pd ( res, res );
            _mm_store_sd(&c[N*i+j],res);
        }
    }

    stop = clock();
    printf("%-6g ", ((double) (stop - start)) / CLOCKS_PER_SEC);

    _mm_free(a);
    _mm_free(b);
    _mm_free(c);
}
```

## 摘要

检测程序的健康状况并不容易。Amplifier XE 是一个非常强大的工具，您可以使用它来了解程序使用 CPU 的情况。

通过先在 PC 上运行系统范围的分析，您可以了解程序与其环境的交互情况。可以使用 CPI 速率作为程序健康状况的首个指标。CPU 速率较差的程序可能是优化的良好候选对象。

执行热点分析将显示瓶颈所在。然后，您可以使用 Amplifier XE 的一些预定义分析类型来获取有关已发现瓶颈的更详细信息。

Amplifier XE 的预定义分析类型可帮助您发现不健康的代码。通过了解代码中各种瓶颈背后的底层硬件问题，您可以开始解决这些问题。

第 13 章，“世界上第一个数独‘三十九’”，是五个案例研究中的第一个，展示了 Intel Parallel Studio XE 在不同项目中应用的示例。




## 第三部分

### 案例研究

- 第13章：世界上第一个数独“三十九数”
- 第14章：并行编程九大妙招
- 第15章：CERN对撞机中的并行轨道拟合
- 第16章：旧代码并行化

## 13

## 世界上第一个数独“三十九数”

### 本章内容？

- 来自奥斯陆的两位才华横溢的工程师Lars Peters Endresen和Håvard Graff，分享了他们如何创建出可能是世界上第一个包含39个线索的数独谜题

- 一个模仿他们所使用编程技术的动手练习

本案例研究解决了一个引人入胜的问题：利用最新的硬件进步，寻找一个包含39个线索的数独谜题。多个执行单元与多个内核相结合，使现代程序员能够解决过去仅在超级计算机上才能完成的工程问题。

本案例研究以一种巧妙的方式使用了流式SIMD扩展（SSE）寄存器和指令。此处使用的技巧可以轻松应用于其他项目。代码首先针对单个内核进行优化，然后引入并行性，使代码能够在多个内核上运行。

### 数独优化挑战

数独是一种数字放置谜题，使用一个9×9的方格网格，其中放置数字1到9。网格进一步细分为3×3的方框，每个方框内包含3×3个单元格。谜题从一个几乎为空的网格开始，其中一些单元格已经填入数字。谜题的目标是填满网格，使得每一行、每一列和每个3×3方框都包含数字1到9。这隐含地意味着没有任何一行、列或方框内可以有重复的数字（参见图13-1）。

![](img/6cf231bd95f5ddb5207149d4a602ff55_411_0.png)

图13-1：典型数独谜题的起始网格和已解网格

Endresen和Graff面临的挑战是如何生成一个包含39个线索的谜题——此前其他人已经生成了包含38个线索的谜题。使用软件生成数独谜题看似是一个简单的练习，需要以下步骤：

- 1. 编写一个求解器，使用某种嵌套循环来遍历谜题的网格，编写逻辑来测试它们是否符合某些规则。

- 2. 编写一个生成器，用线索填充谜题，并使用求解器验证正在生成的谜题。

然而，如果你遵循这种方法，你很快就会发现，需要处理的谜题总数使得这项任务几乎不可能完成，因为遍历每个可能解所需的时间太长。

### 挑战的本质

存在超过6×10²¹个不同的有效数独棋盘。如果开发人员使用暴力法尝试所有数字组合，这个编程练习将相当容易。然而，该算法将需要程序员的一生才能完成计算。据估计，使用暴力法生成一个有效的“三十九数”大约需要150年才能完成。通过应用多种策略来生成优化版本的生成器，这个时间可以缩短到接近一个月。

使用四种策略来缩短执行时间：

- 使用一种算法，通过从部分构建的棋盘开始，在暴力法中寻找捷径。

- 修改代码，以利用当今大多数CPU中可用的增强执行单元。

- 向代码添加并行性。

- 使生成器能够分发到机器集群中。

以下各部分将深入探讨第一种策略。虽然应用于数独，但这些相同的策略可以以类似的方式应用于程序员自己的复杂算法。在此学到的技术将使程序员能够生成快速、优化的代码。

在内部使用了许多其他编程和算法“技巧”——例如检查冗余线索——但此处不予解释，因为它们与我们的实际目标无关。代码的开发历时两年，大部分工作是在开发人员的业余时间完成的。图13-2展示了被发现的第一批39线索谜题之一，是一个困难数独谜题的示例。

只有当谜题具有一个唯一解时，它才是有效的。如果存在多个解，则不能将其归类为数独谜题。*最小解*是指每个线索对解都是必不可少的——也就是说，谜题中没有*冗余线索*。在这样的谜题中，移除任何一个线索都会导致出现多个解的谜题。如今，世界上最小的数独谜题有17个线索，最大的谜题有39个线索。寻找包含40个线索的谜题的竞赛正在进行中。

| | | | 3 | | | | 1 |
| | 3 | 6 | | 7 | | 3 | | 1 |
| 6 | | 4 | 9 | | 1 | 3 | | 7 |
| 5 | | | | | 3 | | 2 | 4 |
| 7 | 4 | | | 6 | 2 | 5 | | 3 |
| | | 2 | | | | 5 | 7 | 1 |
| 2 | | 5 | 7 | 1 | 6 | 4 | | |
| 4 | 6 | | 2 | 9 | | 1 | 7 | 5 |
| | | | | | | | | 2 |

图13-2：被发现的第一批39线索谜题之一

### 高层设计

所使用的数独程序设计由两个组件组成：*生成器*和*求解器*。为了减少所需的计算次数并提高成功率，生成器从一个现有的谜题开始。然后从谜题中移除一两个线索。接着添加新线索，并使用暴力迭代过程调用求解器，以确定新谜题是否存在任何有效解。此过程对原始谜题中的每个线索重复进行。

图13-3展示了如何创建一个新的17线索谜题。生成器从一个18线索谜题中移除两个线索，添加一个新线索，然后使用求解器搜索任何有效解。

![](img/6cf231bd95f5ddb5207149d4a602ff55_412_0.png)

图13-3：生成器和求解器

如图13-4所示，首先从左侧谜题的第一列中移除线索3和9。然后生成器用有效选项列表填充每个未占用的单元格（参见中间谜题）。灰色值是单元格只能容纳一个值的值。然后求解器递归地修剪选项以找到一个有效谜题，并注意不存在冗余线索（参见右侧谜题）。灰色数字6是已添加的新线索。

![](img/6cf231bd95f5ddb5207149d4a602ff55_413_0.png)

图13-4：创建一个17线索数独谜题

创建新谜题的这种方法被称为减二加一算法。寻找“三十九数”使用了类似的技术。从一个现有的“三十八数”开始，移除一个线索并添加两个新线索——换句话说，就是减一加二算法。

### 使用SSE内置函数优化求解器

现代CPU具有可以同时处理多个数据项的指令——即单指令多数据（SIMD）指令。此类指令的示例包括MMX以及各种流式SIMD扩展（SSE、SSE2等）。由于这些指令一次处理多个数据元素，因此生成的代码被称为向量化代码。向量化在第4章“生成优化代码”中有详细介绍。向量化代码的运行速度远快于未向量化的代码。

SSE内置函数是编译器生成的汇编编码函数，可以从C/C++代码中调用，无需使用内联汇编即可提供对SIMD功能的低级访问。与使用内联汇编相比，内置函数可以提高代码可读性，协助指令调度，并有助于减少调试工作。内置函数提供了对无法使用C和C++语言的标准结构生成的指令的访问。

英特尔编译器支持广泛的架构扩展，从早期的MMX指令到最新一代的SSE指令。通过使用这些SIMD指令，可以对谜题数据进行相当有创意的操作。SSE2（及更高版本）支持128位寄存器，这些寄存器的各个位可以用于保存数独谜题中的所有数据。请注意，只需使用前81位即可表示数独棋盘上的所有单元格。128位数组值中的每个位都对应一个单元格位置。BinNum[0]中的128位值记录包含1的任何单元格。BinNum[1]记录包含2的任何单元格，以此类推。图13-5给出了这种情况的示例。

以下代码展示了图13-5中的值将如何存储在BinNum数组中：

```cpp
__m128i BinNum[9];    // Declare array of 128-bit values

BinNum[0] = 0x400100;   // 1's in cells 9 and 23
BinNum[1] = 0x800000000; // 2's in cell 36
.
.
BinNum[8] = 0x80088000; // 9's in cells 16, 20 and 32
```


![](img/6cf231bd95f5ddb5207149d4a602ff55_414_0.png)

### 图 13-5: 将数字存储到 128 位变量中的典型数独谜题

要检测谜题是否包含特定值，使用预定义掩码。这些掩码同样存储在 128 位 SSE 变量的数组中：

```
_m128i BinBox[9]; // holds binary mask of all boxes
_m128i BinRow[9]; // holds binary mask of all rows
_m128i BinColumn[9]; // holds binary mask of all columns
```

这些掩码存储表示整行、整列或整个方框的二进制位图，如图 13-6 所示：BinRow[0] 表示第一行；BinRow[1] 表示第二行；以此类推。

例如：

```
BinRow[1] = 0x3FE00; // mask for row 2
BinBox[0] = 0x1FE00; // mask for box 1
```

要检查第 2 行是否包含 3，只需将第 2 行的掩码与数字 3 的变量进行 AND 运算，如下所示：

```
Result = BinRow[1] & BinNum[2];
```

如果第 1 行包含 3，结果将非零；否则，结果将为零。

数独生成器的第一个版本未使用 SSE 指令或内置函数。将第一个版本的代码重构为使用 SSE2 寄存器花费了大量时间。使用 SSE2 寄存器并添加 SSE 内置函数，在相同硬件上实现了数百倍的加速。

使用 SSE 内置函数确实有缺点，因为可能会将实现锁定到特定的架构代际。此外，SSE 函数的长名称会使 C++ 代码几乎无法阅读，程序员需要克服显著的学习曲线。只有经验才能决定何时使用内置函数有利。然而，在数独生成器的例子中，性能提升远远超过了所需的额外工作量。

![](img/6cf231bd95f5ddb5207149d4a602ff55_414_1.png)

### 图 13-6: 数独网格的行、列和方框由寄存器数组表示

如果要更详细地查看代码，请下载实践部分中使用的代码。

## 向生成器添加并行性

Intel VTune 性能分析器应用于数独生成器，从而在代码中识别出热点。在生成器顶层找到的最大热点随后使用 OpenMP 任务进行了并行化。

OpenMP 任务在 OpenMP 3.0 中引入，可用于为循环、链表和递归调用添加并行性。OpenMP 任务擅长产生平衡的负载，尤其是当每个循环之间的工作量可能不均匀时；链表和递归调用也是如此。

> OpenMP 任务和负载平衡在第 7 章“实现并行性”和第 9 章“调优并行应用程序”中有所描述。

清单 13-1 展示了如何在单线程循环中创建多个任务。每个任务随后由 OpenMP 运行时调度和运行。当一个线程完成一个任务的执行后，它会获得另一个任务来执行。

```
LISTING 13-1: Using OpenMP tasks to add parallelism to the generator

1: int node;
2: #pragma omp parallel shared(omp_log, node)
3: {
4: #pragma omp single nowait
5: {
6: for(node = 0; node < Num_SudokuNode ; node++)
7: {
8: #pragma omp task firstprivate(omp_log, node)
9: {
10: int result = AddClues(SudokuNode[node], omp_log);
11: }
12: }
13: }
14: }
```

该代码是减一加二算法的一部分。SudokuNode[] 数组包含若干已经移除一个线索的数独谜题。例如，在查找新的“三十九数独”时，该数组将包含 38 份“三十八数独”的副本，每个谜题中已按顺序移除了一个线索。然后通过调用 `addClues()` 为每个谜题填充两个额外线索，返回成功生成的谜题数量。`omp_log` 变量指向一个用于存储每个新生成的“三十九数独”的文件。

在第 2 行，OpenMP 运行时创建一个线程池（如第 7 章所述）。默认情况下，线程数与环境可支持的硬件线程数相同，尽管程序员可以覆盖此设置。

第 4 到 13 行之间的代码仅在一个线程上运行。封闭的循环负责创建若干将并行运行的任务，每个线程一次运行一个任务。在第 8 行，循环的每次迭代都会创建一个 OpenMP 任务。任务可以立即开始执行。由第一对花括号定义的并行区域外部的变量，默认对所有线程可见。要使线程拥有此类变量的私有实例，需使用 `private` 或 `firstprivate` 关键字。在第 2 行，`shared` 关键字是多余的，因为 OpenMP 的默认行为是所有数据都是共享的。此处添加 `shared` 关键字是为了提醒程序员，变量 `omp_log` 和 `node` 可被所有线程访问。

在第 8 行添加 `firstprivate` 会导致 OpenMP 运行时为每个创建的任务生成变量 `omp_log` 和 `node` 的私有副本。`firstprivate` 变量与 `private` 变量的区别在于，`firstprivate` 变量会自动用共享变量的值进行初始化，而 `private` 变量未初始化。

第 13 行存在一个隐式屏障：`omp single` 线程的结束。为了允许单线程可用于执行部分新创建的 OpenMP 任务，在第 4 行添加了 `nowait` 关键字。如果没有此知识，单线程在完成 OpenMP 任务的创建后，将在第 13 行等待，直到所有其他线程完成执行。通过添加 `nowait`，使单线程可用于参与执行任务，从而提高了多线程执行的效率。

## 结果

一旦将并行代码添加到项目中，看到在支持超线程的四核机器上（可支持 12 个硬件线程），所有 12 个硬件线程都保持忙碌，这很有成就感。图 13-7 显示，在代码中实现并行性后，每个硬件线程都以 100% 运行。然而，此处应强调，目标是减少总时间，而不仅仅是提高 CPU 利用率。

添加 OpenMP 最困难的方面之一是理解变量的处理方式。大部分时间都用于重构代码，以减少不同运行任务之间共享数据的需求。还花费了一些精力来减少循环之间的依赖，以便它们可以轻松并行化。添加并行性大约花了两周的工作时间，当时感觉付出很多，但相对于项目的长度，这段时间相当短。

由于所做的工作，发现了三个新的“三十九数独”，如图 13-8 所示。

![](img/6cf231bd95f5ddb5207149d4a602ff55_417_0.png)

### 图 13-7: 完全利用的 CPU

![](img/6cf231bd95f5ddb5207149d4a602ff55_417_1.png)

### 图 13-8: 使用减一加二搜索找到的三个 39 线索最小解

## 实践示例：优化数独生成器

本实践部分使用的代码展示了如何通过使用导致第一个“三十九数独”的项目中相同的技术来优化数独生成器。示例代码不检查冗余线索或正确记录结果。还忽略了一些错误检查。这样做是为了使示例更简单、更易于理解，并减少所需的计算时间。

代码由求解器和生成器组成。求解器使用蛮力递归算法求解部分填充的谜题。生成器创建一个部分填充谜题的堆栈，并将其传递给求解器。生成器中使用的算法是减二加一搜索。





## 关于代码

动手实践活动的代码可作为 Visual Studio 项目下载（Chapter13\sudoku.zip）。在进行活动过程中，系统会要求您切换到不同的配置，名称如 STEP_1、STEP_2 等等（使用 Visual Studio 中的下拉配置菜单）。切换配置时，不同的预处理器宏会自动添加到项目的生成参数中。

该项目关联了多个头文件。值得注意的是 Config.h，它包含用于控制不同优化功能包含的宏。各源文件如下：

- `File.cpp` 包含相当基础的代码，用于读取包含部分完成的数独谜题的单行文本文件。
- `Generator.cpp` 包含减二加一算法的代码。
- `Main.cpp` 包含求解器代码的主体部分。
- `Print.cpp` 包含将提示和谜题打印到屏幕的代码。

图 13-9 显示了在 Visual Studio 中看到的项目结构。

![](img/6cf231bd95f5ddb5207149d4a602ff55_418_0.png)

图 13-9：代码由多个源文件和一个用户可编辑的 Config.h 组成

在本动手实践部分，无需更改任何代码。选择正确的生成配置时，所有所需更改都会自动添加。图 13-10 显示了本动手实践部分的七项活动。活动 13-1 使用 Microsoft 编译器，然后切换到 Intel 编译器。

![](img/6cf231bd95f5ddb5207149d4a602ff55_418_1.png)

图 13-10：首先对求解器进行优化，然后向生成器添加并行性

使用 Microsoft 编译器然后切换到 Intel 编译器的原因如下：

- 原始数独项目最初使用 Microsoft 编译器。
- 演示 Intel VTune Amplifier XE 可以与 Microsoft 编译器一起使用。（Inspector 和 Advisor 也是如此。）
- 演示如何切换到 Intel 编译器。
- 利用 Intel 编译器生成的优化代码。
- Intel 编译器支持 OpenMP 任务，而 Microsoft 编译器目前不支持。

运行的程序接受单行文件作为输入，其中每个单元格由一个数字表示。没有提示的地方用零代替。动手实践练习中使用 test.txt 文件，包含以下内容：

```
00074005020010700000800209000625060070008053200010400090000030060090200407000
```

> 此处使用的代码与“thirty-niner”项目中使用的代码不同。要生成“thirty-niner”，需要向代码添加一些重要功能，例如过滤掉非冗余提示以及某些“内部”算法技巧。

## 求解器

图 13-11 说明了求解器的递归回溯算法。

求解器首先接收一个部分完成的谜题（表 A）。为简化起见，仅显示谜题的左上角。求解器从第一个空单元格 Idx1（第 1 行，第 2 列）开始，该单元格可以分配值 4、7 或 9（由同一行、同一列和同一宫中的提示确定）。求解器递归调用两次，分别处理单元格 Idx2（第 1 行，第 3 列）和 Idx 20（第 3 行，第 3 列）。表现在如表 B 所示。因为 Idx 20 无法合法填入任何值，求解器返回，沿途移除单元格内容。求解器返回到 Idx 1，在 Idx1 中放置下一个可用提示（7），并进行新的递归调用。求解器随后用最低潜在提示（4）填充下一个空单元格（Idx 2）。接着进行另一次递归调用，其中 Idx 20 被填入值 9。谜题现在如表 C 所示。此递归过程持续进行，直到谜题求解完成。

清单 13-2 显示了求解器中使用的结构。SUDOKU 结构包含 81 个 NODE 结构的数组。

```
LISTING 13-2: Structures used in the solver
1: typedef struct NODE
2: {
3: int cell;
4:   int number;
5:   int TempCellsLeft;
6:   }NODE;
7:
8:   typedef struct SUDOKU
9:   {
10:      NODE Nodes[NUM_NODES];
11:   }SUDOKU;
```

代码片段 Chapter13/13-2.cpp

![](img/6cf231bd95f5ddb5207149d4a602ff55_420_0.png)

图 13-11：求解器使用递归回溯算法求解谜题

清单 13-3 显示了求解器的递归算法。首次调用求解器时，传入 pPuzzle（当前谜题的指针）和 NodeIdx（当前正在考虑的单元格索引）。

## 清单 13-3：求解器的递归代码

```
bool Solve(SUDOKU *puzzle, int PuzzleIdx, int NodeIdx, int &NumRecursions)
{
   NumRecursions++;
   if (NodeIdx >= NUM_NODES)
      return true;
   if (!(FillPossibilities(puzzle, NodeIdx)))
      return false;
   NODE BackupNode;
   for (int i = 1; i <= MAX_NUM; i++)
   {
      if (Allowed(puzzle, NodeIdx, i))
      {
         StoreNumber(puzzle, NodeIdx, BackupNode, NumRecursions, i);
         int NewIdx = GetNextIdx(puzzle, NodeIdx);
         if (!Solve(puzzle, PuzzleIdx, NewIdx, NumRecursions))
            ClearNumber(puzzle, NodeIdx, BackupNode, i);
      }
   }
   return false;
}
```

在第 7 行，求解器首先用所有有效可能性的列表填充部分填充谜题的空单元格。第 11 行的循环（从 1 迭代到 9）以及对 Allowed 的调用，用于驱动第 18 行对 Solve 的下一次递归调用。

如果 Solve 失败，则返回 false；否则返回 true——一旦访问了谜题中的所有节点（第 8 行）。每次调用 Solve 时，NewIdx（第 16 行）都会递增以指向谜题中的下一个空单元格。

## 在求解器中查找热点

关于使用 Intel Parallel Amplifier 的详细信息在第 6 章“在哪里并行化”中介绍，此处不再赘述。不过，活动 13-1 列出了使用 Amplifier 查找代码中热点的步骤。如第 6 章所述，最佳实践是在将任何代码并行化之前先优化串行代码。消耗程序总运行时间大量时间的代码是优化的理想候选对象。运行 Amplifier 后，您可以看到 CPU 时间的最大消耗者是 NumInRow 函数，紧随其后的是 NumInColumn（参见图 13-12）。

在 Parallel Amplifier 中检查第一个热点的代码显示，消耗的大部分时间归因于两件事：节点数组的迭代和除法计算（参见图 13-13）。

![](img/6cf231bd95f5ddb5207149d4a602ff55_422_0.png)

图 13-12：Intel Parallel Amplifier 显示求解器代码中的热点

![](img/6cf231bd95f5ddb5207149d4a602ff55_422_1.png)

图 13-13：求解器热点的代码

## 活动 13-1：查找热点

在本活动中，您将使用 Microsoft 编译器构建求解器的串行版本，然后是 Intel 编译器。您将使用 Amplifier XE 分析代码中的热点。

- 1. 打开 sudoku_c.sln 项目。
- 2. 生成 STEP_1 配置。
- 3. 按 Ctrl+F5 运行程序，并记录所用时间。
- 4. 切换到 Intel 编译器。
- 5. 重复步骤 2 和 3。
- 6. 使用 Parallel Amplifier 检查热点。

## 使用 SSE 内置函数优化代码

本案例研究第一部分中所述，STEP_2 版本项目的代码已更改为使用 SSE 内置函数。以下 SSEHasNumber 函数用于检查行、列或宫中是否存在某个数字：

```
1: bool SSEHasNumber(SUDOKU *puzzle, __m128i BinArray[], int i, int j)
2: {
3: __m128i Tmp1 = _mm_and_si128(puzzle->BinNum[j-1], BinArray[i]);
4: __m128i Tmp2 = _mm_setzero_si128();
5:
6: Tmp2 = _mm_cmpeq_epi32(Tmp2, Tmp1);
7: }
```

一旦将新代码包含在生成中（通过在 Visual Studio 中选择 STEP_2 生成配置），总执行时间将显著降低，与串行版本使用相同硬件时可获得 12 倍的加速比（参见表 13-1）。

## 表 13-1：使用和不使用 SSE 内置函数的加速比

| | 时间（秒） | 加速比 |
|---|---|---|
| 不使用 SSE | 1.78 | 1 |
| 使用 SSE | 0.14 | 12 |

> ## 活动 13-2：添加 SSE 内置函数
> 
> 在本活动中，您将构建包含 SSE 内置函数的代码版本。
> 
> - 1. 生成 STEP_2 配置。
> - 2. 按 Ctrl+F5 运行程序，并记录所用时间。

## 生成器

生成器使用减二加一搜索算法从现有谜题中移除两个提示，然后遍历谜题，用新提示填充每个空方格，再将部分完成的谜题传递给求解器。

代码由四个嵌套循环组成：

- 最外层循环移除第一个提示并创建谜题的副本。
- 第二个嵌套循环负责移除第二个提示。
- 第三个嵌套循环遍历每个空单元格，使用最内层循环（第四个循环）尝试当前单元格中的所有新潜在提示。





总而言之，最外层循环和第二层嵌套循环负责搜索中的减二部分，而另外两个循环负责加一部分。

## 在生成器中查找热点

在并行化热点时，通常的经验法则是并行化的不是热点本身，而是在调用序列中更高层添加并行性。活动 13-3 展示了在生成器代码上运行 Intel Parallel Amplifier 以揭示热点所涉及的步骤。

活动 13-3 揭示，主要热点是 SSEHasNumber，它由 Solve 调用，而 Solve 又由 GenDoWork 调用。GenDoWork 函数从生成器代码的最外层循环中调用。图 13-14 显示了这些关系。

![](img/6cf231bd95f5ddb5207149d4a602ff55_424_0.png)

图 13-14：使用 Amplifier 查找生成器热点和调用序列

### 活动 13-3：在生成器中查找热点

在此活动中，你将构建生成器的串行版本并分析其热点。

- 构建 STEP_3 配置。
- 按 Ctrl+F5 运行程序，并记录所用时间。
- 使用 Parallel Amplifier 检查热点。

## 使用 OpenMP 为生成器添加并行性

在使用内置函数和向量化（SSE 指令）后，通过添加并行性可以进一步提升速度。这是通过在生成器调用层次结构中较高位置的代码添加 OpenMP 任务来实现的。在清单 13-4 中，OpenMP 特定代码被添加到第 5、8 和 14 行。此代码的工作方式与清单 13-1 类似。

```
LISTING 13-4: Adding OpenMP tasks to the generator

1: SUDOKU Puzzles[NUM_NODES];
2:
3: int Generate(SUDOKU *pPuzzle)
4: {
5:     #pragma omp parallel
6:     for(int i = 0 ; i < NUM_NODES -1; i++ )
7:     {
8:         #pragma omp single nowait
9:         {
10:            NODE NodeI = pPuzzle->Nodes[i];
11:           if(NodeI.number > 0)
12: {
13: memcpy(&Puzzles[i],pPuzzle,sizeof(SUDOKU));
14: #pragma omp task firstprivate(i)
15: GenDoWork(&Puzzles[i],i);
16: }
17: }
18: }
19: return gNumCalls; //global incremented on each call to solver
20: }
```
代码片段 Chapter13\\13-4.cpp

使用与非并行代码相同的架构，该应用程序在拥有 12 个线程的机器上运行速度快了近 7 倍（参见表 13-2）。

表 13-2：使用和不使用 OpenMP 的加速比

| | 时间（秒） | 加速比 |
|---|---|---|
| 不使用 OpenMP | 213 | 1 |
| 使用 OpenMP | 32 | 6.7 |

### 活动 13-4：添加 OpenMP 代码

在此活动中，你将构建并运行生成器的并行版本。

- 构建 STEP_4 配置。
- 按 Ctrl+F5 运行程序，并记录所用时间。
- 计算加速比（并与活动 13-3 进行比较）。

## 检查生成器的正确性

在将并行性引入代码时，检查数据竞争和其他类似问题至关重要。活动 13-5 涉及运行 Intel Parallel Inspector 以查找并行化代码时可能出现的问题。结果显示有几个需要解决的数据竞争（参见图 13-15）。

### 活动 13-5：检查并行化问题

在此活动中，你将检查新并行化的代码，看是否存在任何错误。

- 构建 STEP_5 配置。
- 使用 Parallel Inspector 检查数据竞争。

![](img/6cf231bd95f5ddb5207149d4a602ff55_426_0.png)

图 13-15：检查器揭示了几个数据竞争

## 修复生成器的正确性

数据竞争由以下三个原因引起：

- 在没有适当同步的情况下读取/写入全局变量 gNumSolutions
- 在没有适当同步的情况下读取/写入全局变量 gNumCalls
- 调用 std::map 函数

要解决数据竞争，你需要通过添加同步指令来保护对全局变量的访问。第 8 章和第 9 章介绍了各种 OpenMP 指令。要修复 gNumSolutions 和 gNumCalls 数据竞争，可以使用 atomic 指令，如下所示：

```
#pragma omp atomic
gNumSolutions++;
```

```
#pragma omp atomic
gNumCalls++;
```

要修复由调用 std::map 函数引起的数据竞争，请使用 #pragma omp critical 指令将对 StoreSolution 的调用包装在临界区中：

```
// StoreSolution returns true if solution is unique
#pragma omp critical
{
    res = StoreSolution(pPuzzle,PuzzleIdx);
}
```

## 活动 13-6：修复正确性

在此活动中，活动 13-5 中识别的数据竞争已得到纠正。

- 构建 STEP_6 配置。
- 使用 Inspector XE 检查数据竞争。

## 调优性能

在纠正并行代码中的错误后，下一步是针对并行性调优应用程序。通常，你需要解决以下问题：

- 并行开销
- 负载均衡
- 可扩展性

在活动 13-7 中，你将使用 Intel Parallel Amplifier XE 解决负载均衡问题（有关更多详细信息，请参阅第 9 章）。使用 Amplifier 分析代码显示新并行代码表现良好。Amplifier 报告所有 12 个逻辑 CPU 均已充分利用（参见图 13-16）。刻度的颜色指示并发性有多好。刻度的颜色指示并发性有多好。在此示例中，理想部分中的大直方图块（在你的 PC 上显示为绿色）显示出出色的 CPU 使用率。

![](img/6cf231bd95f5ddb5207149d4a602ff55_427_0.png)

图 13-16：显然所有核心都在使用，这掩盖了一个潜在问题

经过更仔细的检查，你可以看到，尽管 CPU 使用率很高，但同时运行的线程数量很差（参见图 13-17）。

![](img/6cf231bd95f5ddb5207149d4a602ff55_427_1.png)

图 13-17：程序以非常差的并发性运行

查看时间线时，你可以看到大量垂直过渡线（参见图 13-18）。健康的程序不应由这些过渡线主导。

![](img/6cf231bd95f5ddb5207149d4a602ff55_428_0.png)

图 13-18：时间线由垂直过渡线主导

查看瓶颈的源代码视图，很明显，位置不当的 #pragma omp critical 指令是问题的原因（参见图 13-19）。

![](img/6cf231bd95f5ddb5207149d4a602ff55_428_1.png)

图 13-19：并发性差的原因是临界区

删除 #pragma omp critical 指令可改善并发性（参见图 13-20）。

![](img/6cf231bd95f5ddb5207149d4a602ff55_428_2.png)

图 13-20：删除临界区可改善并发性

## 活动 13-7：调优并行性

在此活动中，你将分析生成器的并发性。

- 构建 STEP_7 配置。
- 使用 Amplifier XE 检查并发性。
- 构建 STEP_8 配置。（这将删除临界区。）
- 检查并发性以查看其改善情况。

尽管程序具有合理的并发性级别，但并非所有线程都在做相同数量的工作。如图 13-21 所示，有些线程比其他线程早得多完成工作。尽管可以进行一些进一步的工作来尝试改善平衡，但性能已经相当充足。

![](img/6cf231bd95f5ddb5207149d4a602ff55_429_0.png)

图 13-21：并非所有线程都在做相同数量的工作

## 摘要

数独谜题案例研究为使用 SSE 内置函数精心编写的代码如何相对于非 SSE 代码带来显著性能提升提供了有趣的见解。使用 OpenMP 任务进行并行化可以产生平衡良好的并行应用程序。

本章中用于生成数独谜题解决方案的技能可以轻松应用于许多应用程序，以生成高效且优化的代码。

第 14 章，“并行编程天堂的九个技巧”，探讨了使用 Intel Cilk Plus 进行并行化的另一种方法。在那里学到的技术也可以应用于这个数独问题。





## 并行编程九大妙招

## 本章内容

- 改进应用程序启发式
- 进行架构分析
- 添加并行性

本章就像一部电视节目，有三条交织并行的情节。它包括以下内容：

- 一系列关于如何编写成功并行程序的技巧，基于对约克大学 Yann Golanski 博士的采访。
- 对 Golanski 博士研究恒星形成的 n-body 研究项目的描述。
- 一系列动手练习。请注意，代码并非 Golanski 博士使用的同一套代码，而是为了展示他工作中的一些关键元素而编写的。

## 挑战：模拟恒星形成

原始研究项目探讨了如何通过向星际介质（ISM）添加冷却剂来诱导介质坍缩，从而增加恒星形成的可能性。这个问题可能是一个经典的 n-body 模拟问题，其中计算粒子之间如何相互作用。随着新粒子被添加到模型中，所需计算数量按 N² 增加，其中 N 是模型中的粒子数量。由于这种 N² 关系，任何规模适中的模型都需要执行的计算数量会扩大到几乎无法管理的程度。

使用暴力法计算粒子之间的相互作用对于少量粒子是可行的，但对于大量粒子集合，执行所有计算所需的时间会太长而无法实用。Golanski 博士是这样说的：

> 对 12 个粒子的模拟运行良好；对 100 个粒子也运行良好。
> 如果你尝试使用 1,000 个粒子，需要很长时间；如果你尝试使用 10,000 个粒子，
> 别想了！如果你尝试使用 100K 或一百万个粒子，那简直是个笑话。

你可以采用以下策略来克服“数量级”问题：

- 1. 修改 n-body 计算的算法，使所需计算数量变为 N-log-N 关系，而不是 N²。
- 2. 使用 VTune Amplifier XE 分析代码中的瓶颈。
- 3. 使用 VTune Amplifier XE 找到代码中的热点，然后将其并行化，以利用多核工作站。

模拟代码是用 C 编写的，基于 Barnes-Hut 力计算，其中要模拟的整个环境被分割成一组分层的盒子或立方体。

在原始研究项目中，代码开发最初是在单核机器上进行的，程序是用单线程编写的。在模型充分开发后，代码被迁移到 8 核工作站并进行了并行化。开发的最后一步是使应用程序能够在机器集群上运行。集群中不同节点之间的同步进程通信处理了消息传递接口（MPI）API。

## 恒星的形成

认为恒星是由星际介质（ISM）形成的，这是一个主要充满氢和氦粒子的区域。在 ISM 中有稠密的云团。这些云团通常处于平衡状态，但可能会被各种事件触发而坍缩。

在 Golanski 博士的研究工作中，模型通过从超新星中播种冷却剂来模拟 ISM 的坍缩——冷却剂是除氢（H）和氦（He）以外的原子和分子，特别是气态水（H₂O）、一氧化碳（CO）、分子氧（O₂）和原子碳（C）。

这个坍缩的云团被称为原星云，它继续坍缩直到达到平衡。原星云进一步收缩和聚变，最终形成一颗恒星。图 14-1 显示了哈勃望远镜拍摄的一张星际云图片。

![](img/6cf231bd95f5ddb5207149d4a602ff55_431_0.png)

图 14-1：冷星际气体云
照片来源：NASA、ESA 以及
M. Livio 和哈勃 20 周年
团队（STScI）

## 动手活动

n-body 项目包含以下文件：

- main.cpp 和 main.h — 包含驱动模拟的顶层函数 main()。
- hash.cpp 和 hash.h — 包含哈希八叉树模拟代码。
- n-bodies.cpp 和 n-bodies.h — 包含初始化体粒子数组并执行串行模拟的代码。
- octree.cpp 和 octree.h — 包含八叉树模拟代码。
- Makefile — 用于构建应用程序。有七个目标，14-1 到 14-7，分别对应七个动手活动。
- print.cpp 和 print.h — 用于打印体的位置（仅用于调试目的）。

Makefile 用于构建 n-body 项目，可在 Windows 或 Linux 上使用。以下是每个动手活动使用的不同目标。请注意，步骤 6 使用 Debug 构建——以便在追踪数据竞争时提供最大量的信息。在每个步骤中，所有必需的代码更改已包含在源代码中，并由一系列 #defines 控制。

- 14-1 — n-body 应用程序的串行版本，启用优化构建。使用它与 Amplifier XE 进行热点分析。
- 14-2 — 使用八叉树启发式。
- 14-3 — 使用哈希八叉树启发式
- 14-4 — 与 14-3 相同，但使用优化的除法代码。
- 14-5 — 与 14-4 相同，但带有 Cilk Plus 并行性。你必须为此目标及以下目标使用 Intel 编译器。此版本包含数据竞争。
- 14-6a — 14-5 的调试版本，但使用较小的数据集。使用此版本与 Inspector XE 进行数据竞争分析。
- 14-6b — 与 14-6a 相同，但使用 cilk::reducer_opadd 归约器修复了数据竞争。
- 14-7 — 与 14-6b 相同，但使用全尺寸数据集。这是 n-body 的最终版本。

要使用动手活动中的 Cilk Plus 部分（活动 14-5 到 14-7），必须使用 Intel 编译器构建项目，因为 Microsoft 编译器目前不支持 Cilk Plus。你可以使用 Intel 或 Microsoft 编译器（Linux 上的 GCC）构建所有其他步骤。

> 本案例研究中的所有屏幕截图和源代码均来自动手活动，而非原始研究项目。

## 性能调优

原始项目使用 Intel VTune 性能分析器对应用程序进行性能分析。Intel Parallel Studio 的 XE 版本包含最新版本的 VTune，称为 Amplifier XE。Amplifier XE 在应用程序运行时通过“监听”各种性能计数器来工作。工作流程包括以下步骤：

- 1. 构建应用程序的发布版本。
- 2. 使用 Amplifier XE 运行热点分析。
- 3. 检查结果，然后对代码或环境进行更改以提高代码性能。
- 4. 继续重复步骤 1–3，每次迭代修复一个性能问题。

使用上述步骤优化应用程序时，最好在三个不同的范围或级别上进行调优：

- 系统级 — 首先，查看应用程序如何与系统交互。
- 应用程序级 — 一旦纠正了任何系统级问题，尝试改进任何应用程序启发式。
- 架构级 — 最后，在完成系统级和应用程序级调优后，关注任何架构瓶颈。

本案例研究专注于应用程序启发式和架构瓶颈。改进这两个领域后，程序将被并行化。

## 应用程序启发式

通常可以使用直觉判断来减少解决问题所需的计算工作量。使用牛顿万有引力定律计算每个粒子受力的暴力方法会导致不可接受的解决方案。在合理数量的粒子上计算此类解决方案所需的时间可能比程序员的生命周期还要长。必须应用其他更实验性的方法。许多宇宙学家尝试过各种减少计算工作量的方法，大多使用某种平均函数。本案例研究使用了这种方法的一种变体。

## 查找热点

任何优化工作都应集中在 CPU 活动最剧烈的代码部分。图 14-2 显示了 Amplifier XE 热点分析会话的结果。消耗大部分 CPU 活动的主要热点是 `addacc()` 函数。你可以在活动 14-1 中亲自尝试。

n-body 模拟的根本问题是需要执行的计算数量。

通过查看 n-body 代码的串行版本，你可以轻松看出所需计算数量如何迅速增长。模拟中的所有天体都保存在数组 `body` 中。数组的大小



数组 BODYMAX 的大小与你正在模拟的物体数量相同。数组 body 的每个元素都保存一个 BODYTYPE 结构体，用于存储物体的位置、速度、加速度和质量：

```
struct BODYTYPE {
    double pos[NUMDIMENSIONS];
    double vel[NUMDIMENSIONS];
    double acc[NUMDIMENSIONS];
    double mass;
    // ...
};

BODYTYPE body[BODYMAX];
```

![](img/6cf231bd95f5ddb5207149d4a602ff55_434_0.png)

图 14-2：Amplifier XE 中显示的热点分析

要执行暴力模拟，每个物体之间的交互作用都在函数 runSerialBodies 的三重嵌套循环中计算。在循环的最内层，函数 addAcc 会合并两个物体的加速度。计算完所有加速度后，函数 ApplyAccelerationsAndAdvanceBodies 会将新的加速度应用到模拟中的每个物体上：

```
void runSerialBodies(int n)
{
    // Run the simulation over a fixed range of time steps
    for (double s = 0.; s < STEPLIMIT; s += TIMESTEP)
    {
        int i, j;
        // Compute the accelerations of the bodies
        for (i = 0; i < n - 1; ++i)
            for (j = i + 1; j < n; ++j)
                addAcc(i, j);
        // Add new accelerations
        ApplyAccelerationsAndAdvanceBodies(n);
    }
}
```

在 Golanski 博士的工作中，通过使用基于修改版 Barnes-Hut 算法的哈希树式 n-体模拟，缩短了模拟时间。¹

## ACTIVITY 14-1：进行热点分析

在此活动中，你将查找 n-体应用程序中的热点。你可以在 Linux 或 Windows 上运行此活动。

### 设置生成环境

- 1. 从 Wrox 网站下载源文件。
- 2. 编辑 Makefile。如果你使用的是 Linux，需要注释掉 Makefile 开头的 include windows.inc，并取消注释 include linux.inc：

```
## TODO: EDIT next set of lines according to OS
#include windows.inc
#include linux.inc
```

- 3. 按如下方式打开命令提示符或 shell：

### WINDOWS

打开 Intel 编译器命令提示符。命令提示符的路径将类似于以下内容。（确切的名称和菜单项会因你安装的 Parallel Studio 和 Visual Studio 版本而异。）

开始 → 所有程序 → Intel Parallel Studio XE 2011 → 命令提示符 → Intel64 Visual Studio 模式

### LINUX

确保已加载编译器变量：

```
$ source /opt/intel/bin/compilervars.sh intel64
```

如果你运行的是 32 位操作系统，传递给 compilervars.sh 文件的参数应为 ia32。

### 生成并运行程序

- 4. 调用 make 生成应用程序 14-1.exe：

### LINUX

```
make clean
make 14-1
```

### WINDOWS

```
nmake clean
nmake 14-1
```

- 5. 运行程序 14-1.exe 并记录结果。

请注意屏幕上的消息会告知你，你正在运行带有 1024 个物体的串行版本 Release 生成版本。程序运行时，首先会用随机值初始化物体，然后运行模拟。在串行版本中，初始化物体所花费的时间不显著。

```
Running with 1024 bodies
Running Serial Release version
Body initialization took 0.0000 seconds
Simulation took 19.218 seconds
Number of calculations: 524299776
```

### 执行热点分析

- 6. 从命令行启动 Amplifier XE GUI：

```
amplxe-gui
```

- 7. 创建名为 Chapter 14 的新项目。
  - 选择 File > New > Project。
  - 在 Project Properties 对话框中，确保 Application 字段指向你的 14-1.exe 应用程序。
- 8. 通过选择 File > New > Hotspots Analysis 执行热点分析。你应该会发现主要热点是对 addAcc() 的调用。

### 使用基于树的 N-体模拟

Barnes-Hut 算法的诀窍是将粒子簇分组并将其视为单个物体。在计算此类组对附近粒子的影响时，首先会检查粒子到组的距离。如果组距离超过一定距离，则使用组的总质量，而不是组内各个粒子的质量。由于这种分组，计算粒子之间相互影响所需的时间大大缩短。

构建模拟模型的第一阶段是创建一个代表整个环境空间的单个立方体。随着模型被填充，该立方体会被划分为更小的立方体。每个立方体最多只能包含一个粒子，因此当两个粒子会占据同一个立方体时，立方体会被分割为子立方体，以便每个粒子都有自己的立方体。图 14-3 展示了这种立方体分割过程：

- 第一个粒子被放入单个立方体中。这由八叉树中的头节点表示。
- 引入第二个粒子会导致头单元分裂为八个，两个粒子现在存储在树的第二级中。
- 其他粒子被放入新的叶节点中。当两个粒子最终位于同一个立方体时，立方体会进一步分裂为八个长方体。
- 构建完成的树由节点和叶节点组成。只有叶节点可以包含粒子。

嵌套立方体的集合存储在八叉树中。八叉树的工作方式与二叉树相同，区别在于每个节点有八个子节点，而不是通常的两个。八叉树使用标准链表技术进行递归遍历。树中每个节点的质量和质心都会被计算。

以下代码片段展示了用于存储八叉树的三个结构体——NODE、NODES 和 TREE。八叉树的宽度由 TREE_WIDTH 决定，其定义值为 8。

```
struct NODE
{
    int ID;
    BODYTYPE * pCell;
    NODES * pNodes;
    MINMAX MinMax;
    NODE * pNext; // used in linked list to all siblings
    NODE * pChild; // used in linked list to all children
    double CentreOfMass[NUMDIMENSIONS];
    double Mass;
};

struct NODES
{
    NODE Nodes[TREE_WIDTH];
};

struct TREE
{
    int NumNodes; // this includes number of leafs
    int NumLeafs;
    NODE Head;
}
```

![](img/6cf231bd95f5ddb5207149d4a602ff55_437_0.png)

图 14-3：要模拟的整个环境表示为一组立方体，并存储为八叉树

## ACTIVITY 14-2：构建八叉树解决方案

在此活动中，你将构建并运行 n-体模拟的八叉树版本。你可以在 Linux 或 Windows 上运行此活动。

- 1. 重复 Activity 14-1 中的步骤 4 到 6，但为 Makefile 使用目标 14-2。此目标与前一目标的主要区别在于选项 -DOCTREE，这相当于在源代码中使用 #define OCTREE。
- 2. 运行新的可执行文件 14-2.exe。它应该比串行版本快得多。
- 3. 执行热点分析并确认热点的名称（通过重复 Activity 14-1 中的步骤 8，但不要忘记在项目属性窗口中将应用程序名称更改为 14-2.exe）。
- 4. 通过双击 Bottom-up 窗口中的热点来浏览源代码。找出哪些行耗时最多。
- 5. 可选。在源文件中搜索预处理器宏 OCTREE 的所有出现位置，并查看定义此宏时构建中包含了哪些新源文件。

### 使用哈希八叉树

实现八叉树的一种方法是使用链表，其中链表的每个节点指向八个子节点。使用链表进行树遍历开销很大。使用指针追逐技术的算法通常会因内存使用效率低下而导致性能不佳。通过使用基于哈希的算法而不是链表来存储树，树的遍历和操作将大大减少。

Golanski 博士使用了一种基于哈希的算法，其中粒子的 xyz 坐标用于创建哈希键，如 Warren 和 Salmon 所述。当两个不同粒子的哈希键计算结果相同时，值会在同一键下链接在一起。例如，在图 14-4(a) 中，底部哈希表条目有两个额外条目（Bin 1 和 Bin 2），它们链式连接到 #2249 哈希。

在 n-体模拟代码中，HASHTABLE 结构体用于保存哈希表。哈希表的每个条目都存储在 Data 数组中，数组的大小由 MAXKEYS 控制：

```
struct HASHTABLE
{
    unsigned int NumNodes;
};
```

-M. Warren 和 J. Salmon。1993 年。一种并行哈希八叉树 N-体算法。Supercomputing '93 论文集。12–21





```c
unsigned int NumLeafs;
unsigned int NumChainedLeafs;
QUEUE SortedList;
NODE Data[MAXKEYS];
};
```

![](img/6cf231bd95f5ddb5207149d4a602ff55_439_0.png)

图 14-4：树遍历与哈希生成

使用哈希八叉树实现模拟，在使用相同硬件的情况下，进一步缩短了每次模拟所需的时间。图 14-5 展示了 n-body 算法的变化如何影响模拟时间。在传统的 n-body 解决方案中，随着新天体的加入，模拟所需时间会急剧上升。最有利的算法是哈希八叉树，它能产生非常可控的上升速率。

![](img/6cf231bd95f5ddb5207149d4a602ff55_439_1.png)

图 14-5：通过更改应用程序的启发式策略，可以实现显著的性能改进

## 活动 14-3：构建哈希八叉树解决方案

在本活动中，你将构建并运行 n-body 模拟的哈希八叉树版本。你可以在 Linux 或 Windows 上运行此活动。

- 1. 使用 Makefile 的目标 14-3 构建应用程序。此目标与前一目标的主要区别在于选项 -DHASTREE。
- 2. 运行新的可执行文件 14-3.exe。它的运行速度应该比你在活动 14-2 中运行的八叉树版本更快。
- 3. 执行热点分析并确认热点的名称（通过重复活动 14-1 的步骤 8，但不要忘记在项目属性窗口中将应用程序名称更改为 14-3.exe）。
- 4. 可选。在源文件中搜索预处理器宏 HASTREE 的所有出现位置，并查看定义该宏时构建中包含了哪些新源文件。

## 架构调优

在对应用程序的启发式策略进行适当调优后，是时候将注意力转向架构瓶颈了。Amplifier XE 用于执行架构分析。架构分析可用多种预定义的分析类型，包括以下面向 Intel 微架构的基于事件的类型（有关更多详细信息，请参见第 12 章“使用 VTune Amplifier XE 进行基于事件的分析”）：

- 轻量级热点 — 基于事件的采样，用于捕获你在代码不同部分花费的时间量。这与你在活动 14-1、14-2 和 14-3 中已使用的热点分析不同，因为它不收集任何堆栈信息。
- 常规探索 — 提供广泛硬件相关性能指标的基于事件的采集
- 内存访问 — 基于事件的分析，帮助你了解内存访问问题在何处影响应用程序的性能
- 带宽 — 基于事件的分析，帮助你了解带宽问题在何处影响应用程序的性能
- 周期和微操作 — 基于事件的分析，帮助你了解微操作流问题在何处影响应用程序的性能

随着你在架构分析方面经验的积累，有时可以猜测可能的瓶颈是什么。在 n-body 代码中，算术运算（例如除法）的效率以及内存的使用方式，都是你应调查的首要嫌疑对象。

在已识别的热点函数中，包含多个除法的代码如下：

```
// compute the unit vector from j to i
double ud[3];
ud[0] = dx/dist;
ud[1] = dy/dist;
ud[2] = dz/dist;
```

这段代码可以重写为使用倒数，从而使编译器生成速度快得多的代码：

```
// compute the unit vector from j to i
double ud[3];
double dd=1.0/dist;
ud[0] = dx * dd;
ud[1] = dy * dd;
ud[2] = dz * dd;
```

表 14-1 显示了在使用相同硬件对不同启发式策略进行此类代码更改后的结果。代码使用 Microsoft 编译器构建。使用的粒子数量为 1024。请记住，最好在完成任何启发式优化后再查看架构瓶颈，而不是之前。在哈希树解决方案中——即启发式策略最优化的代码——在 1K 粒子集上的加速比为 13%，在 10K 粒子集上的加速比为 11%。

## 表 14-1：优化多个除法的结果

| 启发式策略 | 除法 | 倒数 | 加速比 |
|---|---|---|---|
| 串行 | 22.56 | 17.28 | 30% |
| 树 | 19.64 | 19.58 | 0.3% |
| 哈希树 (1K 节点) | 2.23 | 1.97 | 13% |
| 哈希树 (10K 节点) | 638 | 570 | 11% |

你通常可以通过查看计算方式来使代码（尤其是数值计算密集型代码）更高效。通过简单重新排列方程，可以减少计算工作量。前面的除法示例就是减少工作量的一种方法。在此示例中，计算了一个临时变量并使用了三次。可以通过预先计算方程的部分内容并将结果向后传递来进一步发展这一想法。当出现多个方程时，请确保不会多次计算各个方程的某些部分；同样，使用临时变量。通常，数组计算可以分解为几个部分；这也增加了成功向量化的机会。在考虑其他方法之前，所有这些方法都可以减少时间。

## 活动 14-4：优化除法

在本活动中，你将构建并运行一个具有优化除法代码的 n-body 模拟版本，并比较其在启用和未启用此优化时的 CPI 率。你可以在 Linux 或 Windows 上运行此活动。

- 1. 对在活动 14-3 中构建的应用程序执行轻量级热点分析：
  > 选择“文件” > “新建” > “轻量级热点分析”。请注意，我们使用的是轻量级热点！
  > 在“项目属性”对话框中，确保“应用程序”字段指向你的 14-3.exe 应用程序。
  > 开始分析。
- 2. 检查结果并记录以下内容：
  > 程序的耗时
  > 最大热点的函数名和 CPU 时间
  > 最大热点的 CPI（有关 CPI 的复习，请参见第 12 章“使用 VTune Amplifier XE 进行基于事件的分析”）

  你应该会看到一个热点的 CPI 非常糟糕（良好的 CPI 值应小于 1）。
- 3. 使用目标 14-4 构建新应用程序。此目标与前一目标的主要区别在于选项 -D_USE_RECIPROCAL_DIVIDE。
- 4. 使用 14-4.exe 为 Makefile 运行新的轻量级热点分析。
- 5. 新的可执行文件 14-4.exe 的耗时应比 14-3.exe 更短。使用以下公式计算加速比：
  speedup = old time / new time
- 6. 比较 14-3.exe 中热点的 CPI 率和 CPU 时间与 14-4.exe 中相同源代码行的数据。在新的可执行文件中，CPI 应该更低，耗时也更短。
- 7. 可选。在源文件中搜索预处理器宏 USE_RECIPROCAL_DIVIDE 的所有出现位置，并查看定义该宏时构建中包含了哪些新源文件。

## 添加并行性

当代码的串行版本经过充分优化后，是时候着手使代码并行化了。在原始研究中，并行算法基于 Warren 和 Salmon 的建议。通过将排序后的粒子列表分成组，这些组可以并行模拟。一旦排序后的粒子被分成组，就会为每个不相交的组创建一棵树——称为 _局部树_。使用排序列表意味着每组粒子位于立方体的空间不同部分。如果粒子可能位于相邻局部树的节点中，则该节点的副本会同时保存在两棵树中。

### 识别热点并发现调用序列

在模拟中，环境中的粒子会重复数千次相同的计算。使用 Amplifier XE 识别代码中的热点显示，大部分时间都花在将加速度添加到移动粒子上（请参阅图 14-2）。

尽管原始研究使用 MPI 实现并行性，但添加并行性所采取的步骤与所使用的任何语言实现都是通用的。

采取的步骤如下：

- 1. 识别热点。
- 2. 发现调用序列和函数调用次数。
- 3. 识别任何依赖项。
- 4. 实现并行性。
- 5. 检查并行化引入的任何错误，例如数据竞争，并纠正它们。
- 6. 调优并行应用程序。

代码中最显著的热点位于 HashAdvance 函数中。通常，在应用并行性时，通常会将并行构造添加到热点的某个父函数中。如图 14-6 所示，Step 函数看起来是一个理想的候选者。该函数控制了 99.5% 的 CPU 时间。

### 实现并行性

如前所述，原始实现是使用 MPI 完成的。Intel Parallel Composer 提供了多种实现并行性的方式，包括 OpenMP、Cilk Plus 和 Threading Building Blocks。Cilk Plus 非常适合这类对负载平衡至关重要的问题。Cilk Plus 的任务窃取调度器在负载平衡方面表现出色，并具有直观的编程方法。清单 14-1 展示了如何将 Cilk Plus 应用于此问题。

清单 14-1 展示了如何通过在第 7 行使用 cilk_for 关键字轻松并行化 for 循环。该代码片段基于 Hash.cpp 中找到的 Step() 函数。对代码的唯一其他添加是在文件顶部包含语句 #include <cilk/cilk.h>。





![](img/6cf231bd95f5ddb5207149d4a602ff55_444_0.png)

图 14-6: 识别热点和调用堆栈

可在 Wrox.com 上下载

## 清单 14-1: 通过将第 7 行的 for 循环替换为 cilk_for 来引入并行性

```
// This code has known data race bugs and is used as an example
// to explain how to detect parallelization problems.
unsigned int stepcount;
// void Step()
{
// parallelize following loop using cilk_for in place of C for
cilk_for(int i = 0; i < theTable.SortedList.Cursor; i++)
{
// declare and set hash table value
unsigned int Hash = theTable.SortedList.List[i];
if (Hash != 0)
{
// declare pointers to first & next nodes
NODE *pNode = GetNode(Hash);
NODE *pChain = pNode->pNext;
// advance to next node and increment stepcount
HashAdvance(pNode, GetNode(0));
stepcount++;
}
// while not end of list
LISTING 14-1 (continued)

20:         while(pChain)
21:         {
22:             // advance to next node
23:             HashAdvance(pChain, GetNode(0));
24:             pChain = pChain->pNext;
25:             stepCount++;
26:         }
27:     }
28: }
29: }

code snippet chapter14\\14-1.cpp
```

## 活动 14-5: 使用 Cilk Plus 并行化代码

在此活动中，您将使用 Cilk Plus 使 n-body 程序并行化。您可以在 Linux 或 Windows 上运行此活动。

- 1. 使用 Makefile 的目标 14-5 构建应用程序。此目标与前一目标的主要区别在于选项 -DUSE_CILK。
- 2. 运行新的可执行文件 14-5.exe，并将输出消息与运行 14-4.exe 得到的消息进行比较。

  您应该注意到程序运行得更快（因为它是并行运行的），但 14-5.exe 中报告的计算次数与 14-4.exe 不同。这些差异几乎肯定是由数据竞争引起的，您将在活动 14-6 中检测并修复它。
- 3. 可选。在源文件中搜索预处理器宏 USE_CILK 的所有出现位置，并查看定义此宏时构建中包含哪些新源文件。

## 检测数据竞争和其他潜在错误

一旦引入并行性，总是存在意外引入数据竞争或其他并行类型错误的风险。线程代码中对任何全局变量的访问都会引起问题。可以使用诸如 Intel Parallel Inspector（参见第 8 章，“检查错误”）之类的工具来检测这些问题。

对清单 14-1 的目视检查显示，第 18 行和第 25 行对 stepcount 变量的递增很可能会导致数据竞争。该变量未声明为并行化循环的作用域，因此可能同时被两个或多个工作线程访问。使用 Intel Parallel Inspector XE 也会显示任何问题。

Intel Parallel Debug Extension (PDE) 是检测数据竞争的另一种好方法。图 14-7 显示了 PDE 检测数据竞争的情况。有关如何使用 PDE 检测数据竞争的更多信息，请参见第 11 章，“调试并行应用程序”。

![](img/6cf231bd95f5ddb5207149d4a602ff55_446_0.png)

图 14-7: 使用并行调试扩展检测数据竞争

## 纠正数据竞争

Cilk Plus 提供了多种不同的方法来修复数据竞争。最明显的方法是重构代码，使其不再需要全局变量。如果无法重构代码，请保护对变量的访问，以便任何时候只有一个线程可以修改它。通过将 stepcount 变量声明为 cilk::reducer_opadd<int>，Cilk Plus 运行时会自动确保不发生数据竞争。Cilk Plus 缩减器通过在并行区域内创建变量的私有副本或视图，然后在离开并行区域时将私有副本相加（缩减结果）来实现这一点。

## 活动 14-6: 检测和修复数据竞争

在此活动中，您将使用 Inspector XE 查找并修复在活动 14-5 中构建的应用程序中的任何数据竞争。您可以在 Linux 或 Windows 上运行此活动。

### 执行数据竞争分析

- 1. 使用 Makefile 的目标 14-6a 构建应用程序。此目标与前一目标的主要区别在于选项 -DUSE_256_WORLD（将物体数量减少到 256）以及构建调试版本所需的标志。
- 2. 从命令行启动 Inspector XE GUI：inspxe-gui continued
- 3. 创建名为“第 14 章”的新项目。
  > 选择“文件” > “新建” > “项目”。
  > 在“项目属性”对话框中，确保“应用程序”字段指向 14-6a.debug.exe 应用程序。
- 4. 通过选择“文件” > “新建” > “查找死锁和数据竞争”来执行数据竞争分析。您应该会发现有两个数据竞争。

### 修复数据竞争

- 5. 使用 Makefile 的目标 14-6b 构建应用程序。此目标与 14-6a 的主要区别在于选项 -DUSE_CILK_REDUCER，该选项向代码中引入了两个 cilk::reducer_opadd reducer。
- 6. 执行数据竞争分析，确保“项目属性”对话框中的“应用程序”字段指向 14-6b.debug.exe。现在应该已修复两个数据竞争。
- 7. 可选。在源文件中搜索预处理器宏 USE_CILK_REDUCER 的所有出现位置，并查看定义此宏时构建中包含哪些新源文件。

## 负载平衡

一旦 n-body 程序正确运行，请验证所有线程是否都被有效利用。并发级别是衡量程序在其生命周期内运行并行程度的指标。图 14-8 显示了在 Parallel Amplifier XE 中显示的并发视图。该应用程序大部分时间都在运行所有八个可用内核。

![](img/6cf231bd95f5ddb5207149d4a602ff55_447_0.png)

图 14-8: Parallel Amplifier XE 显示该应用程序具有理想的线程并发性

## 活动 14-7: 检查负载平衡

在此活动中，您将运行并发分析以查看程序是否负载平衡。您可以在 Linux 或 Windows 上运行此活动。

- 1. 使用 Makefile 的目标 14-7 构建应用程序。
- 2. 运行新的可执行文件 14-7.exe。它应该与 14-5.exe 运行速度几乎一样快，并与 14-4.exe 具有相同的输出消息。
- 3. 使用 Amplifier XE 执行并发分析。（不要忘记将“应用程序”字段更改为 14-7.exe。）
- 4. 查看结果，通过观察底部向上窗口的时间线视图中每个线程的开始和结束时间，确认每个线程所做的工作量相同。

## 结果

原始研究工作表明，向星际介质中添加冷却剂可能会导致介质足够好以开始恒星形成。您可以在 Golanski 和 Woolfolk 的论文中找到更详细的结果描述。图 14-9 是原始模拟的快照，显示引入冷却剂如何导致两个原恒星云的形成，这些云最终形成致密冷云——恒星形成的前身。轮廓表示密度；阴影表示温度；箭头表示速度和方向。

![](img/6cf231bd95f5ddb5207149d4a602ff55_448_0.png)

图 14-9: 原始模拟的快照

## 通往并行天堂的九条建议

以下建议是在约克市的一顿愉快的泰国餐中记录下来。在不同菜肴的干扰之间，Golanski 博士谈到了他会给刚开始并行化应用程序的人什么建议。餐毕，餐馆老板询问是否可以提及餐馆。好吧，就说说吧：如果您在约克市中心，请在 Goodramgate 寻找 Siam House。

- 购买更快的机器——首先，看看使程序并行化需要多少成本。如果需要，比如说，两个月的编码时间，请考虑一台能为您提供所需加速比的更快机器。当然，一旦达到机器速度的极限，您将不得不进行一些并行化。
- 从小处着手——不要试图一次性使所有内容并行化；只需处理小段代码。
- 使用别人的轮子——如果您是从头开始，请先看看其他人做了什么。向他人学习。不要重复造轮子。
- 找到记录和/或调试应用程序的方法——确保您有追踪应用程序正在做什么的方法。如果有必要，购买一些能够完成这项工作的软件工具。单独使用 `printf` 可能没有帮助。
- 查看代码吃力的地方——检查应用程序的运行时行为。使用 Intel VTune Performance Analyzer 对代码进行性能分析。您找到的热点应该是需要并行化的地方。
- 编写算法的并行版本——尝试重写算法，使其适合并行化。
- 在足够好时停止——当您认为足够好时，停止！后退一步，去喝一品脱啤酒。设定目标——当您实现目标时，就完成了。
- 小心谨慎——小心处理并行代码。一些无害的错误可能会导致程序崩溃。使用好的工具检查任何数据竞争和其他并行错误。
- 正确处理负载平衡——一旦使代码并行化，请确保所有线程都在做等量的工作。

## 摘要

本章展示了如何查看程序的启发式规则以提高其效率——即减少时间。在许多情况下，仅仅更改代码即可带来即时的加速比。





通过移除（尽可能）架构瓶颈，性能得到了进一步提升。使用了 Intel VTune Amplifier XE 来帮助识别和理解低级瓶颈。

在此案例研究中，随后采用了 Intel Cilk Plus 并行化方法来引入应用程序的并行执行。由于 Cilk 易于使用且能够生成负载均衡代码，因此在此案例中非常理想。

第 15 章，“CERN 碰撞器中的并行轨道拟合”，包含一个示例，展示如何使用 Intel Array Building Blocks (ArBB) 在一组工作站上实现并行性。ArBB 带来了一种灵活的并行方法，其中运行时引擎与即时编译器（JIT）协同工作以生成优化代码，从而使软件能够适应新一代硅芯片的问世。

## CERN 碰撞器中的并行轨道拟合

### 本章内容？

- 粒子轨道拟合简介
- Intel Array Building Blocks 简介
- 使用 Intel Array Building Blocks 并行化程序

本章探讨了在高能物理实验中确定粒子轨迹的代码并行化。这代表了在德国达姆施塔特的 CERN GSI 机构完成的一部分工作。该小组因发现 bohrium、hassium、meitnerium、darmstadtium、roentgenium 和 copernicium 元素而闻名。

Intel Array Building Blocks (ArBB) 是一个研究项目，由一个 C++ 模板库组成，提供高级数据并行编程解决方案。通过使用 ArBB 并行化软件，可以生成线程安全且面向未来的应用程序。六个动手实践活动让你尝试使用 ArBB 并行化串行轨道查找程序。

### 案例研究

压缩巴里昂物质（CBM）项目旨在通过使用粒子加速器将带电粒子与固定靶标碰撞，来探索超致密核物质的性质。

项目标题中的 *巴里昂的* 一词指的是 *巴里昂*，即由三个夸克组成的大粒子——夸克是构成所有物质的基本粒子。夸克既不单独存在，也不孤立存在。

CBM 实验的目标之一是寻找巴里昂向夸克和胶子（将夸克结合在一起的粒子）的转变。CBM 项目在德国达姆施塔特的 GSI（重离子研究中心）及其毗邻的 FAIR（反质子和离子研究设施）开展。来自世界各地的研究人员使用该设施进行实验，使用独特的大规模重离子加速器。有关 CBM 的更多信息，请访问 www.gsi.de/forschung/fair_experiments/CBM/index_e.html。

### 采访问题

本章中分散着几个向程序开发人员提出的问题。他们的答案旨在引出他们使用 ArBB 的经验。

### 高能物理实验的阶段

通常，高能物理实验经历八个阶段，如图 15-1 所示。

![](img/6cf231bd95f5ddb5207149d4a602ff55_453_0.png)

图 15-1：高能物理实验的阶段

- 在前两个步骤中，*加速* 和 *碰撞*，粒子被加速到接近光速，然后与固定靶标或其他加速粒子碰撞。
- 在接下来的两个步骤中，*检测* 和 *数据采集*，粒子在穿过探测器平面时被检测到。在 CBM 实验的情况下，有七个这样的平面，称为 *站点*。每个站记录穿过它们的粒子的位置——这些是粒子 *命中点*。然后使用收集的数据来确定实际发生了什么。
- *轨道查找* 和 *轨道拟合* 阶段用于重建粒子所走的路径。轨道查找确定各个站中的哪些命中点属于哪条轨道。轨道拟合用于考虑探测系统的不准确性。站数据及其提取存在噪声，导致命中坐标不准确。尝试消除这些不准确性并细化粒子轨迹。该方法涉及使用 *卡尔曼滤波器*，是本案例研究的主题。
- 在 *顶点* 阶段，对轨道应用各种约束。例如，特定粒子可能沿其轨道衰变并产生许多其他轨道，所有这些轨道都必须起源于同一点。这是试图寻找轨道之间的相关性。
- 最后，捕获的数据用于 *离线数据分析* 和事件的物理解释。

### 轨道重建阶段

CBM 实验研究重离子碰撞中发射的强子、电子和光子。一旦检测到每个粒子，就必须计算正确的路径或轨迹，然后使用数据来帮助解释发生了什么。

每个事件（碰撞）都会产生成千上万条穿过探测器的潜在轨迹。这些事件每秒可以重复成千上万次，需要极高的数据处理速率。现代高能物理实验通常每秒需要处理太字节级的输入数据。轨道重建阶段是分析中最耗时的部分；因此，任何轨道确定算法的速度在总处理时间中变得非常重要。

若不是由于探测器噪声导致的不准确性以及由于电荷、能量损失、非均匀磁场等引起的散射等并发症，轨道确定将是微不足道的。

图 15-2 显示了一个典型问题，即多个平面位于粒子轨迹的不同 z 位置上。每个平面记录粒子穿过时的 x 和 y 位置（称为 *命中点*）。问题随后变为通过使用粒子在每个探测器上的位置来重建各种粒子的路径。

清单 15-1 显示了用于存储站信息的结构。代码已大幅精简；如果要查看原始代码，请查看动手实践项目中的 `class.h` 文件（参见活动 15-1）。请注意，该类包含 15 个不同的指针（例如 `*z`）。每个指针在 `init` 方法中分配动态内存，该方法由 `Stations` 构造函数调用。

还要注意，当在 `init()` 函数中使用 `malloc` 时，它会为所有站点创建足够的空间。这适用于您可以看到的所有 15 个指针。

![](img/6cf231bd95f5ddb5207149d4a602ff55_455_0.png)

图 15-2：轨迹沿线站点的典型命中点

### 清单 15-1：串行代码版本中的 Stations 类

```
// NOTE: See class.h for complete listing.
// The listing here is not intended to be compiled.

class Stations{
public:
    int nStations;

    ftype *z, *thick, *zhit, *RL, *RadThick,*logRadThick,*Sigma,*Sigma2,*Sy;
    ftype (**mapX), (**mapY), (**mapZ); // polynomial coef.

    void initMap( int i, ftype *x, ftype *y, ftype *z ) { // init code }
    Stations( int ns ) { init( ns ); }
    void init( int ns )
    {
        // allocate memory all 7 stations are together
        nStations = ns;
        z = (ftype*)malloc(ns*sizeof(ftype));
        // ... repeat for thick zhit RL RadThick logRadThick Sigma
        // Sigma2 Sy mapX mapY mapZ mapXPool mapYPool mapZPool
    }

    ~Stations() { // free dynamically allocated memory }

private:
    // pointers to private pool
    ftype *mapXPool, *mapYPool, *mapZPool;
};
```

### 轨道查找

轨道查找涉及确定每个平面上的哪些命中点是由同一粒子产生的，从而指示其通过探测器的路径。这很耗时，涉及使用一个平面上粒子的属性（空间、速度、质量、电荷）来预测其在下一个平面上的命中位置。一旦做出预测，就会搜索最近的命中点。

为了使事情更有趣，整个探测器嵌入磁场中，因此任何带电粒子都会相应响应（参见图 15-3）。任何轨迹曲率的方向和半径取决于带电粒子的强度和极性。

![](img/6cf231bd95f5ddb5207149d4a602ff55_456_0.png)

图 15-3：嵌入磁场中的探测器站点

大量轨道查找可以与模式识别相关联，这是人类特别擅长而计算机不擅长的事情。图 15-4 显示了在使用前两个命中点拟合预测曲线弧后，最后一个平面上的预测命中点。然后取最近的测量命中点。

![](img/6cf231bd95f5ddb5207149d4a602ff55_456_1.png)

图 15-4：使用预测确定下一个命中点





清单 15-2 展示了用于保存所有轨道信息的 Tracks 类。在运行时，该类的实例中保存了超过 20,000 个轨道详细信息。再次注意，与先前讨论过的 Stations 类一样，多个指针用于保存动态分配的内存。当将 ArBB 添加到代码时，首先要解决的问题之一是使用 ArBB 容器替换动态分配的结构。

![](img/6cf231bd95f5ddb5207149d4a602ff55_457_0.png)

## 清单 15-2：串行版本代码中的 Tracks 类

```
// NOTE: See class.h for complete listing.
// The listing here is not intended to be compiled.

class Tracks
{
public:
    unsigned int nStations;
    unsigned int nTracks;

    ftype *MC_x, *MC_y, *MC_z, *MC_px, *MC_py, *MC_pz, *MC_q;
    int *nHits, *NDF;
    ftype **hitsX, **hitsY;
    ftype **hitsX2, **hitsY2;
    int **hitsIsta;

    void init( int ns, int nt )
    {
        nTracks = nt;

        MC_x = ( ftype* ) malloc( sizeof( ftype ) * nt );
        // repeat for : MC_y MC_z MC_px MC_py MC_pz MC_q NHits
        // NDF hitsX hitsY hitsIsta

        memXPool = ( ftype* ) malloc( sizeof( ftype ) * nt * nStations );
        // repeat for : memYPool memIstaPool hitsX2 hitsY2
    }

    ~Tracks() { }

    void setHits( int i, int *iSta, ftype *hx, ftype *hy )
    {
        // record hits
    }

private:
    ftype *memXPool, *memYPool;
    int *memIstaPool;
};
```

## 访谈 Q1：在轨道拟合代码中使用 ArBB 最困难的部分是什么？

原始代码的开发并未考虑“并行编程”，也没有遵循特定的编程模型。在项目过程中，我们有过各种贡献者。当专注于“最小更改”时，显然的编程模型选择是通过 pragma 或指令来增强代码，以实现 SIMD 向量化，并利用多线程收获跨核并行。使用 ArBB 促使我们思考并行算子以及“做什么”，而不是“怎么做”。我们不再使用（嵌套）循环，而是必须将数据收集到“密集容器”（数组）中并修改我们的数据模型。另一方面，这也帮助我们更好地理解自己的代码。总之，我们必须仔细考虑工作负载，而不是向现有代码应用提示。我们期待一种更具数学风格的表述，以便坚持使用算法描述来描述我们的工作，并且因为使用了 Intel ArBB，未来能拥有更具描述性/表现力的代码。

## 轨道拟合

通过连续平面命中确定轨道后，随后会应用轨道拟合算法来平滑路径沿途不准确所导致的任何轨道不规则性。这构成了本案例研究的主要工作。

特定轨道的连续站点命中可能不会遵循高度准确确定的轨道，因为存在噪声和其他不准确因素。轨道拟合用于尽量减少测量命中与特定拟合假设下所假定值之间的接近程度。通过使用粒子在某一站点的位置、该站点与下一站点之间的环境，以及粒子的物理特性，可以预测粒子将击中下一站点的位置。然后在记录的命中位置和预测命中位置之间取加权平均值，以确定实际粒子位置。

## 卡尔曼滤波器概述

卡尔曼滤波器是一种旨在滤除随时间观察到的测量值中噪声和其他不准确因素的数学方法。它几乎用于所有高能物理实验来进行轨道拟合。卡尔曼滤波器使用传入的测量值和数学过程模型，递归地随时间计算测量真实值的估计。

确定轨道需要两件事：

- 近似轨道轨迹的模型
- 对探测器物理特性的理解

卡尔曼滤波器在这方面非常出色，因为它可以确定假定路径，并能从容应对不规则拓扑（无论是物理探测器还是非线性磁场）的所有复杂性。

图 15-5 展示了基于卡尔曼滤波器的轨道拟合。随着更多轨道命中被纠正，对轨道的置信度增加，预测精度也变得更高。这在插图中通过预测箭头厚度的减小来体现。应用了各种滤波效果，以得出最终轨道的轨迹位置。

![](img/6cf231bd95f5ddb5207149d4a602ff55_459_0.png)

图 15-5：使用卡尔曼滤波器获取准确路径

## 卡尔曼滤波器步骤

图 15-6 展示了卡尔曼滤波器的步骤。符号 x 是每个平面上粒子的状态向量（位置和速度），C 是协方差（置信度）矩阵。其他符号代表磁场和系统的各种状态：

- 初始近似步骤为向量 x0 和协方差矩阵 C0 设置近似值。
- 预测步骤描述向量随时间到相邻站点的确定性变化。
- 过程噪声步骤描述由于噪声（qk）等导致的向量概率性偏差。
- 最终步骤过滤实际值 Mk、Hk 和 Vk，同时考虑前三个步骤。

GSI 的 CBM 团队为其高能粒子分析中的轨道拟合阶段实现了一个快速卡尔曼滤波器。对于每条轨道，维护两个数组——一个用于粒子状态（位置、速度和动量），另一个用于确定轨迹置信度的协方差值。该滤波器沿轨迹在每个站点依次应用于每条轨道，以平滑不准确和错误，并用于推导修正后的轨道位置。

![](img/6cf231bd95f5ddb5207149d4a602ff55_460_0.png)

图 15-6：卡尔曼滤波器操作

该滤波器已使用单精度浮点计算实现。（传统的卡尔曼滤波器使用双精度。）已进行额外研究，以确保使用单精度能给出足够准确的结果。使用单精度而非双精度可将存储数据所需的空间减半，并实现更快的计算。

> **访谈 Q2：使用 ArBB 最简单的部分是什么？**
>
> 一旦我们退后一步，从原始数据设计中抽离出来并审视全局，我们就发现原始代码的向量处理风格和面向循环的代码可以轻松修改为使用 ArBB 的 map 算子和元素函数。这似乎是一个非常自然的契合。

## 什么是阵列构建模块？

ArBB 是 C++ 模板库，提供高级数据并行编程解决方案，旨在使开发人员摆脱对低级并行机制和硬件架构的依赖。

ArBB 旨在利用多核处理器、众核处理器和 GPU。在正常使用下，ArBB 应用程序自动避免数据竞争和死锁。其主要特性如下：

- 拥有自己的嵌入式语言
- 使用带有即时（JIT）编译器的动态编译
- 为计算密集型数学提供隐式并行
- 在多个核心和不同 SIMD 宽度之间工作
- 提供无数据竞争的结构化数据并行（模式）
- 使用独立内存空间，无指针
- 不需要同步原语

ArBB 的本质是集合（容器）及其关联算子。集合旨在用于数组。数组可以是任何大小和维度，规则或不规则形状。容器要么绑定到现有 C/C++ 数据并采用绑定数据的大小和形状，要么可以独立构建而无需任何绑定。ArBB 范围用于将数据从 ArBB 代码传输到 C/C++ 代码。

一旦一组容器绑定到现有数据实体，您就可以像处理单个变量一样处理它们。例如，如果容器 a、b 和 c 已声明并绑定到三个独立的 C/C++ 数组（任何维度），则可以像处理普通单个变量一样对它们进行处理：

```
A += (B * C);
```

ArBB 将生成可执行代码，充分利用任何可用的 SIMD 指令和多个核心来执行操作。此过程无需程序员进一步干预。

一般来说，当容器同时出现在表达式的左侧和右侧时，ArBB 会生成一个结果，仿佛在写入任何输出之前先读取所有输入。在实践中，必须将此表达式放在函数中，并使用调用操作调用该函数。

ArBB 作为库提供，提供数据集合、用于数据处理的算子以及关联语法。

如图 15-7 所示，应用程序代码使用 C/C++ 编写，看起来像相当标准的非多线程代码。您使用 C++ API 添加 ArBB 代码。

![](img/6cf231bd95f5ddb5207149d4a602ff55_461_0.png)

图 15-7：ArBB 平台





ArBB 运行时使用虚拟机（VM）并采用即时（JIT）编译器。VM 在运行时根据对硬件平台的了解，计算出最佳性能路径。通过将 ArBB 代码的最终编译推迟到代码位于目标平台上时，JIT 编译器可以生成特定于架构的优化代码。

清单 15-3 是一个显示简单 ArBB 程序的程序。sum_of_differences 函数将在运行时编译和执行；main 函数是一个普通的 C++ 函数，以通常的方式编译。

main 函数有两个密集容器，a 和 b，类似于 STL 的 std::vector，其大小设置为 1024。

第一次运行应用程序时，ArBB 调用运算符会导致 JIT 编译器编译 sum_of_differences。然后执行 ArBB 代码。如果对函数 sum_of_differences 有进一步的调用，则不需要重新编译。

![](img/6cf231bd95f5ddb5207149d4a602ff55_462_0.png)

### 清单 15-3：ArBB 程序框架

```cpp
#include <arbb.hpp>
#include <cstdio>

void sum_of_differences(dense<f32> a, dense<f32> b, f64& result)
{
    result = add_reduce((a - b) * (a - b));
}

int main()
{
    std::size_t size = 1024;
    dense<f32> a(size), b(size);
    f64 result;
    range<f32> data_a = a.read_write_range();
    range<f32> data_b = b.read_write_range();

    for (std::size_t i = 0; i != size; ++i) {
        data_a[i] = static_cast<float>(i);
        data_b[i] = static_cast<float>(i + 1);
    }

    call(sum_of_differences)(a, b, result);
    std::cout << "Result: " << value(result) << '\n';

    return 0;
}
```

ArBB 的最大优势在于 JIT 编译器执行的优化。由于 ArBB 代码在运行时编译，您可以优化代码以利用其运行所在的硬件。当将相同代码引入新一代 CPU 时，代码将针对 CPU 中可用的新功能进行优化。

## 并行化轨道拟合代码

在案例研究中，使用 ArBB 将轨道拟合基准的串行版本并行化了。

### 将数组构建块添加到现有代码中

图 15-8 显示了将串行程序转换为并行 ArBB 程序的步骤：

- 1. 建立 ArBB 代码入口点的内核签名（即函数原型）。图中的代码已精简，但您可以看到函数的参数具有新类型。
- 2. 定义 ArBB 容器和变量。其中一些需要与共存 C++ 代码中存在的变量和结构体关联。关联可以通过 `arb::bind(...)` 完成，也可以使用 ArBB 范围。
- 3. 将步骤 1 中构建的内核签名的调用插入到源代码的适当位置。内核使用 `arb::call(...)` 调用。
- 4. 将内核的内容转换为 ArBB。

![](img/6cf231bd95f5ddb5207149d4a602ff55_463_0.png)

图 15-8：将串行程序转换为并行 ArBB 程序

在本章后面的“实践项目”部分中，您将这些步骤应用于筛选器驱动程序代码。

## 面试 Q3：代码中是否有您认为巧妙或值得详细阐述的特殊技巧？

没有技巧！我们学会了坚持使用最自然的表达方式。我们期待看到与技巧性变体无关的强健性能。

### 代码重构

在执行上述四个步骤之前，部分原始代码需要进行更多的重构：

- 删除了对全局变量的任何引用，以便通过函数调用传递的参数进行访问。
- 在调用堆栈中插入了一个包装函数，以帮助封送参数和数据结构。
- 将要并行化的代码更改为内联函数。这样做是为了方便更改代码中的数据类型大小。
- 将一些局部变量移动到更高级别的函数中，并传入地址。
- 将每个结构数组（AoS）更改为数组结构（SoA）。

### 类更改示例

清单 15-4 显示了 StationsArBB 类的精简版本。这是清单 15-1 中所示 Stations 类的 ArBB 替代品。请注意，所有变量现在都是密集容器，并且没有动态内存分配。

### 清单 15-4：Stations 类的 ArBB 版本

```cpp
// define stations (SoA)
// NOTE: See arbb_classes.h for complete listing.
// The listing here is not intended to be compiled.

template<typename U>
class StationsArBB
{
public:
    dense<U> z, thick, zhit, RL, RadThick, logRadThick, Sigma, Sigma2, Sy;
    dense<U, 2> mapx, mapy2; // polynomial coeff.

StationsArBB(){}
void field(const usize i, const dense<U> &x,
           const dense<U> &y, dense<U> H[3] )
    {
```

### 清单 15-4（续）

```cpp
dense<U> x2 = x*x;
// etc ...
}
});
```

### 内核代码更改示例

清单 15-5 显示了对卡尔曼滤波器主循环所做的更改。您可以看到 ArBB 代码的结构与原始串行代码相似：

- C for 循环被 ArBB_for 循环替换。
- 调用的函数顺序和名称相同。
- 使用一些新的 ArBB 类型替代 C 类型。

如果您想亲自比较更改，可以在文件 serial_KF.cpp 中找到卡尔曼滤波器的原始源代码，转换后的代码在 parallel_KF.cpp 中。

### 清单 15-5：卡尔曼滤波器中的循环示例（ArBB 和串行代码）

![](img/6cf231bd95f5ddb5207149d4a602ff55_465_0.png)

```cpp
// NOTE THIS CODE IS INCOMPLETE AND WILL NOT COMPILE!
// IT IS INCLUDED HERE FOR COMPARISON PURPOSES ONLY
SERIAL VERSION
for( --i; i>=0; i-- ) {
    // h = &t->vHits[i];
    z0 = vStations.z[i];
    dz = zi-z0;
    dStation.field(i,T[0]-T[2]*dz,T[1]-T[3]*dz,H0);
    vStations.field(i,vTracks.hitsX(iTrack)[i],vTracks.hitsY(iTrack)[i], H1);
    combine( HH, h0, H0 );
    f.set( H0, z0, H1, z1, H2, z2);
    extrapolateAight( T, C, vStations.zhit[i], qP0, f );
    addMaterial( iTrack, i, qP0, T, C );
    filter( iTrack, xInfo, vTracks.hitsX(iTrack)[i], h_w, T, C );
    filter( iTrack, yInfo, vTracks.hitsY(iTrack)[i], h_w, T, C );
    memcpy( H2, H1, sizeof(ftype) * 3 );
    memcpy( H1, H0, sizeof(ftype) * 3 );
    z2 = z1;
    z1 = z0;
}
```

### ARBB 版本

```cpp
// Note 'U' is a template parameter and becomes an ARBB floating point type
//for ( i = 1, i != 0, i-- ) {
U z0 = ss.z[i];
double z1;
ss.field( i, T[0] - T[2] * dZ, T[1] - T[3] * dZ, H0 );
ss.field( i, i0.hitsX2.row( i ), ts.hitsY2.row( i ), HH );
combineARBB<U> ( HH, w, H0 );
//! note: FieldRegionArBB f sets values here, needn't pass parameters
f.set( H0, z0, H1, z1, H2, z2 );
extrapolateAlightArBB2<U> ( T, C, ss.zhit[ i ], qp0, f );
addMaterialARBB ( ts, ss, i, qp0, T, C );
filterARBB ( ts, ss, xInfo, ts.hitsX2.row( i ), w, T, C );
filterARBB ( ts, ss, yInfo, ts.hitsY2.row( i ), w, T, C );
for ( int j = 0; j < 3; j ++ ) {
H2[j] = H1[j];
H1[j] = H0[j];
}
z2 = z1;
z1 = z0;
}_end_for;
```

### 更改为数组结构

项目中所做的更改之一是数据结构的使用方式。在原始项目中，有多个地方将数据结构作为结构数组（AoS）保存；这些已更改为数组结构（SoA）。实际上，ArBB 会自动将每个 AoS 转换为 SoA，但依赖自动转换会带来一些相关的代价：

- 在宽松安全模型中，主机指针不能被别名化。
- 需要发生去交错/交错（“复制入”、“复制出”）显式/隐式操作。
- 通常必须对内存“镜像空间”的传输和控制进行显式控制。

图 15-9 显示，使用 SoA 而不是 AoS 时，内存中数据元素的布局是连续的。用户定义的类型 `whatever_udt` 有两个成员项，`m_index` 和 `m_value`。如果使用类 `whatever_udt` 声明 ARBB 密集容器，它看起来像一个 AoS——密集容器数据相当于一个数组，而类 `whatever_udt` 相当于一个结构。如果查看内存中的布局，您会发现，要访问一系列（例如三个）`m_index` 值，地址位置并不相邻。

为了获得最佳性能，将类重构为类似数组结构的形式要好得多。




在面向对象编程中，一些程序员会自然而然地像第一个示例（SoA）那样编写代码，但从性能角度来看，更好的方式是像第二个示例（AoS）那样编写代码。第一个示例并不错误；它只是带来了更高的开销。

## 数组结构（AoS）

```
// class definition
class whatever_udt (
public:
private:
use m_index;
f32 m_value;
}
// object instantiation - AoS
dense<whatever_udt> data;
```

![](img/6cf231bd95f5ddb5207149d4a602ff55_467_0.png)

## 结构数组（SoA）

```
class whatever {
public:
private:
dense<usize> m_indices;
dense<f32> m_values;
};
// object instantiation - SoA
whatever data;
```

![](img/6cf231bd95f5ddb5207149d4a602ff55_467_1.png)

图 15-9：使用 SoA 有助于保持内存访问连续

> 访谈 Q4：您认为在项目中使用 ArBB（相较于，比如说，OpenMP）的最大优势是什么？
> 
> 在项目中使用 ArBB 只是首次尝试，旨在评估一种更具算子风格（函数式）的表述。我们的主要重点是应用源于物理领域研究的算法改进。使用 ArBB 为我们提供了一种更具可移植性和前瞻性扩展的编程语言，这应该能保护我们工作的价值。

## 结果

为了使轨迹拟合软件并行版本的结果有任何价值，程序必须产生正确的结果并且快速产生。让我们考虑以下几个方面：

- 正确性
- 加速比和可扩展性
- 并行性和并发性

### 正确性

编写了一个特殊版本的轨迹拟合软件来比较串行版本和并行版本。该版本首先运行串行代码，获取五次尝试中的最短时间，与之前一样。然后运行并行版本，同样获取五次尝试中的最短时间。将并行运行的结果与串行运行的结果进行比较，以确保不存在错误。

图 15-10 显示了运行特殊版本的结果，显示没有错误，加速比超过 43 倍。所使用的机器拥有一个双插槽主板，包含两个 Intel Xeon X5680（3.33GHz）处理器，12 GB 内存，运行 Microsoft Windows 7（64 位）。每个 CPU 有 6 个核心并支持超线程，总共可用 24 个硬件线程。请记住，您的计时可能会有所不同。

![](img/6cf231bd95f5ddb5207149d4a602ff55_468_0.png)

图 15-10：结果显示在无错误的情况下实现了巨大的加速

图 15-11 显示了残差和拉普值的图表。残差显示模拟值与估计值之间的偏差。拉普值是误差传播正确性的度量。图表中的 _reco_ 和 _mc_ 标签分别指重构值和真实蒙特卡洛值。

这些结果与串行版本（未显示）相同，证明 ArBB 版本和原始版本具有相同的轨迹质量。

### 加速比和可扩展性

图 15-12 显示了并行程序对不同数量硬件线程的响应情况。如您所见，使用所有可用的 24 个硬件线程时，加速比接近 11 倍，相当可观。加速比的基准是程序运行一个线程时所需的时间（不要与串行版本混淆）。加速比的计算方法如下：

```
speedup = parallel speed / speed with one thread
```

![](img/6cf231bd95f5ddb5207149d4a602ff55_469_0.png)

![](img/6cf231bd95f5ddb5207149d4a602ff55_469_1.png)

![](img/6cf231bd95f5ddb5207149d4a602ff55_469_2.png)

![](img/6cf231bd95f5ddb5207149d4a602ff55_469_3.png)

![](img/6cf231bd95f5ddb5207149d4a602ff55_469_4.png)

![](img/6cf231bd95f5ddb5207149d4a602ff55_469_5.png)

图 15-11：并行结果显示估计轨迹参数的残差和拉普值

![](img/6cf231bd95f5ddb5207149d4a602ff55_470_0.png)

图 15-12：ArBB 版本的可扩展性和效率

使用较少数量的线程时，并行程序运行效率最高；随着线程数量增加，效率会下降。图中的两条虚线分别标记了 ArBB 线程数等于物理核心数和逻辑核心数（即硬件线程数）的点。每个 12 个物理核心都支持超线程，总共提供 24 个逻辑核心。

一旦 ArBB 线程数超过测试机器所能支持的硬件线程数，加速比就会开始下降——这很可能是由于操作系统必须执行的额外上下文切换造成的。

图 15-12 中的效率数值是衡量 CPU 资源利用情况的指标。如果程序使用了所有可用的 CPU 周期，则被认为是 100% 高效。效率的计算方法如下：

```
efficiency = (total CPU time / (duration * num cores)) * 100
```

使用的周期数是通过 Amplifier XE 的 Lightweight Hotspots 分析测量的。为了测量程序的可扩展性和效率，对程序进行了两项修改：

- > Amplifier XE 的 Frame API 用于在代码的测量点开始和结束处插入标记：

```
#include "itnotify.h" // to use Amplifier XE API
_itt_domain* p = __itt_domain_create( "TrackFitter" );
pD->flags = 1; // enable domain
for(i=0; i<NUM_RUNS;i++)
{
  // create time variable
  double time;
  {
    // start ArBB scoped timer which will measure
    // time within its scoped lifetime
    // start a frame for vtune
    __itt_frame_begin_v3(pD, NULL);
    const arbb::scoped_timer timer(time);
    // call main parallel track-fitting function
    fitTracksArBB( T1, CI, nT, nS );
  }
  // scoped time ends here, var time holds its value
  // reset Timing to minimum time so far
  Timing = std::min(Timing, time);
  _itt_frame_end_v3(pD, NULL);
}
```

ArBB API 用于控制 ArBB 内核可以使用的 ArBB 线程的最大数量：

```
#include "arbb.hpp" // to access the ArBB libraries
...
int main(int argc, char* argv[])
{
...
int num_threads = 0;
if(argc==2)
{
num_threads=atoi(argv[1]);
arbb::num_threads(num_threads);
printf("WARNING: Max threads set to: %d\n",num_threads);
}
...
```

### 并行性和并发性

图 15-13 显示了 Amplifier XE 并发性分析的屏幕截图。屏幕下半部分的时间线视图显示了两个线程、一条 CPU 使用率线、一条线程并发性线和一条帧率线。

![](img/6cf231bd95f5ddb5207149d4a602ff55_471_0.png)

图 15-13：应用程序的 ArBB 版本具有高度并行性

请注意以下几点：

- > 在程序的大部分时间里，似乎只有一个线程在运行。这是因为程序的早期部分用于读取数据文件和进行 JIT 编译。
- > 在程序结束时会出现一小段活动高峰。线程并发性条和 CPU 使用率条都显示存在显著的并行活动。这就是进行主轨迹拟合的时候。

放大查看密集活动区域可以更好地了解正在发生的情况（参见图 15-14）。时间线显示了五个不同的活动周期——因此，CPU 使用率条上出现了凸起。

![](img/6cf231bd95f5ddb5207149d4a602ff55_472_0.png)

图 15-14：CPU 使用率条证实所有 24 个硬件线程都在使用中

每个活动周期开始处都有一个垂直条。这个条是线程转换/同步点。当您将鼠标悬停在其中一条转换线上时，会弹出一个灰色框，显示关于同步对象的信息。它是 Threading Building Blocks (TBB) 调度器中的一个临界区。ARBB 通过在底层使用 TBB 来依赖其并行性实现。

屏幕上半部分有一个条，指示程序这部分的并行程度——即并发性：

- > 条的第一十分之一是红色的。（抱歉，您在图表的打印版中看不到颜色。）这意味着有 10% 的时间并发性较差。
- > 条的接下来十分之七是橙色的，意味着有 70% 的时间并行程度尚可。
- > 条的最后十分之二是绿色的，意味着有 20% 的时间并发性完美，运行的线程数等于系统所能支持的硬件线程数。




## 面试问题 5：如果重新做这个项目，你有什么会做得不同的地方吗？

我会先查看数据模型（从自然/合适的表示角度），并从那里开始表达算法。原始串行代码完全以面向对象的方式分解。并非说 OOP 与 ArBB 不搭，但原始分解代码由于分散的存储模型而相对复杂。花了很长时间才发现，这在数据并行性（局部访问、对齐等）方面通常并不理想。

## 实践项目

本节将引导你完成将串行版本的轨迹拟合代码更改为使用 ArBB 的步骤。两个模块，驱动程序 driver.cpp 和滤波器 serial_RF.cpp，将转换为使用 ArBB。这个例子走了一条重要的捷径：滤波器的 ArBB 版本是“现成”的。你仍然有机会经历添加 ArBB 的四个步骤，因为滤波器驱动程序代码必须进行“ArBB 化”。

## 活动

图 15-15 显示了要执行的步骤。你从串行版本的代码开始，逐步将程序转换为使用 ArBB。实践中最重要的部分在活动 15-3 到活动 15-6。你在这里采取的步骤是向任何项目添加 ArBB 时可以采取的典型步骤。

![](img/6cf231bd95f5ddb5207149d4a602ff55_473_0.png)

图 15-15：实践活动的步骤

## 项目

此案例研究提供了以下三个项目：

- serial_track_fit — 包含轨迹拟合软件的串行版本。这是你将要复制和修改的版本。
- ArBB_track_fit — 这是解决方案。完成实践活动后，你的版本应该类似于此。
- combined_track_fit — 此版本同时运行串行版本和并行版本，并相互检查其准确性并比较运行时间。此版本不用于实践，但提供出来以防你有兴趣了解如何验证结果。（图 15-10 显示了输出示例。）

## 构建和运行串行版本

图 15-16 显示了轨迹拟合软件串行版本中包含的文件：

- main.cpp — 包含程序的主函数。
- ReadFiles.cpp — 包含函数 readInput，该函数读取两个数据文件 Geo.dat 和 Tracks.dat。该函数创建动态数组并将信息放入其中。这些数组的地址存储在头文件 classes.h 中定义的三个类的指针数据中。
- driver.cpp — 包含串行卡尔曼滤波器的驱动函数 fitTracks。
- serial_KF.cpp — 包含卡尔曼滤波器的串行版本。
- classes.h — 包含三个类，分别用于磁场、站点和轨迹。它们的数据由指针组成，这些指针加载了在 ReadFiles.cpp 中创建和加载的动态分配数组的起始地址。
- fit_util.h — 包含一组常量值。

## 串行轨迹拟合代码

轨迹拟合代码首先将卡尔曼滤波器应用于所有 20,000 条轨迹，然后重复此过程 100 次，获得执行所需时间。然后重复五次，取五次结果中的最小值作为最终基准时间。

以下是 main.cpp 中主函数核心的主循环，它调用卡尔曼滤波器驱动程序 fitTracks 五次。每次迭代所用时间被测量并存储在 Elapsed 变量中。记录最小时间值的迭代被接受为基准计时。在 Windows 上，串行版本使用 timeGetTime() 记录时间戳。

```
for(i=0; i<NUM_RUNS;i++)
{
 // start time
 StartTime = timeGetTime();
 // call main serial track-fitting function
 fitTracks( TI, CI, nT, nS );
 // determine elapsed time
 Elapsed = (int) (timeGetTime() - StartTime);
// get minimum time so far
Timing = std::min(Timing, Elapsed);
}
```

图 15-16：串行基准程序的配置

TI 参数是指向保存轨迹信息的数组的指针；CI 参数指向协方差矩阵；nT 和 nS 参数分别用于存储轨迹数和站点数。

清单 15-6 显示了 driver.cpp 文件，该文件包含从 main() 调用的驱动函数 fitTracks。卡尔曼滤波器轨迹拟合器 fit( i, T[i], C[i] ) 依次应用于每条轨迹。然后重复 100 次以获得总体平均性能。完成此操作后，每条轨迹的状态和协方差数据矩阵将被外推回其起点。在此实践中，最重要的代码编辑将在 driver.cpp 中进行。

清单 15-6：driver.cpp 的串行版本

```
#include <math.h>
#include "fit_util.h" // set of constants
#include "classes.h" // Main Kalman filter classes
typedef float ftype; // set ftype to be single precision data
using namespace std;
extern FieldRegion magField;
extern Stations vStations;
extern Tracks vTracks;

// ------------ fitTrack ------------ Prototypes
void fit (int iFtrack, ftype T[6], ftype C[15] ) ;
void extrapolateALight ( ftype T[], ftype C[], const ftype zOut, ftype qp0,
    FieldRegion &F ) ;

// ***** Driver of Serial Version of Kalman Filter Track Fitter *****
void fitTracks ( ftype (*T)[6], ftype (*C)[15], int nf, int nS )
{
    // Repeat the Kalman filtering 100 times
    for ( int times=0; times<Ntimes; times++ )
    {
        // take each track in turn and process
        for ( unsigned int i=0; i<nf; i++ )
        {
            // apply Kalman filter to track
            fit ( i, T[i], C[i], nf, nS ) ;
        }
    } // extrapolate all tracks back to start
    for ( unsigned int i=0; i<nf; i++ )
        extrapolateALight ( T[i], C[i], vTracks.MC_z[i], T[i][4], magField ) ;
}
code snippet Chapter15\15-6.cpp
```

## 应用程序输出

图 15-17 显示了程序的输出。在显示涉及磁场以及站点和轨迹数量的一些设置信息后，会给出计时信息。在此示例中，显示的时间略低于三秒。不过，你需要耐心，因为这是五次尝试中的最佳结果；实际运行时间超过 15 秒。你可以在活动 15-1 中自行构建和运行程序的串行版本。

![](img/6cf231bd95f5ddb5207149d4a602ff55_476_0.png)

图 15-17：运行串行版本轨迹拟合软件的结果

所使用的机器配备双插槽主板，包含两个 Intel Xeon X5680 (3.33GHz) 处理器，12 GB 内存，运行 Microsoft Windows 7 (64 位)。每个 CPU 有 6 个核心，并支持超线程，总共可用 24 个硬件线程。请记住，你的计时可能会有所不同。

## 活动 15-1：构建和运行串行版本

在此活动中，你将构建和运行轨迹拟合程序的串行版本。

### 构建程序

- 1. 将 TrackFitter.zip 文件解压到你具有读写权限的目录。
- 2. 打开 Parallel Studio Composer 命令提示符，并导航到 serial_track_fit 文件夹。
- 3. 使用 nmake 清理然后构建 build_serial 解决方案：
  - nmake -f Makefile-WIN32 clean
  - nmake -f Makefile-WIN32

### 运行程序

- 4. 通过调用程序来运行它：
  - serial-intel64.exe

  请注意，如果你构建的是 32 位应用程序，名称将是 serial-ia32.exe。请记住，程序中的主循环运行五次，因此尽管程序可能报告最短耗时（例如五秒），但运行程序的时间至少是该时间的五倍。

### 其他活动

- 5. 检查 makefile Makefile-WIN32。构建程序使用了哪个编译器？（提示：查看变量 CPP。）
- 6. 替换 CPP 宏以使用 Microsoft 编译器：
  - CPP=cl
- 7. 重新构建并运行程序，然后比较时间。你会发现使用 Intel 编译器构建的程序更快。
- 8. 通过撤销步骤 6 中的编辑，切换回 Intel 编译器。

## 并行化轨迹拟合代码

如前所述，卡尔曼滤波器已为你提供完整的 ArBB 代码；然而，你仍然需要修改驱动程序代码。

## 配置 Array Building Blocks 构建环境

某些文件需要修改，其他文件需要替换。（你可以在活动 15-2 中自行尝试。）





- 主函数应调用新的并行驱动程序 fitTracksArBB。

- 用于动态内存分配和释放的 ArBB 对齐函数已添加到文件 classes.h 和 ReadFiles.cpp 中。

将 C 结构体绑定到 ArBB 容器时，如果 C 结构体已对齐，则可获得性能提升。ArBB 容器会自动对齐。

在串行代码中，多个 C 构造使用 malloc 进行动态分配。通过使用 ArBB 函数 arbb::aligned_malloc，可实现所需的对齐。以下代码片段展示了如何动态分配然后释放对齐结构体的示例：

```cpp
int nNHits = 100;
int *Lista = (int*)arbb::aligned_malloc(nNHits*sizeof(int));
// some code to use
// Lista
// ...
// now free the dynamic structure
arbb::aligned_free( Lista );
```

- 新的并行卡尔曼滤波器 parallel_KF 取代了串行版本 serial_KF.cpp。

新滤波器已预先构建提供。其开发采用与驱动程序相同的方法论——即，识别内核、绑定和分配、添加调用、实现内核。

图 15-18 显示了并行版本的新配置。新文件周围有双线；需要编辑的原始文件周围有虚线框；原始文件周围有单线框。

![](img/6cf231bd95f5ddb5207149d4a602ff55_478_0.png)

图 15-18：并行基准程序的配置

## ACTIVITY 15-2：准备 ARBB 环境

在本活动中，您将准备轨迹拟合程序的并行版本。

请确保已在计算机上安装 ArBB。撰写本文时，ArBB 作为单独产品提供，可从 www.intel.com/go/arbb/ 下载。

### 复制文件和修改 Makefile

- 1. 将 serial_track_fit 的内容复制到新文件夹中。

- 2. 将 arbb_classes.h 和 parallel_KF.cpp 文件从 ArBB_track_fit 文件夹复制到新文件夹中。

- 3. 编辑 Makefile-WIN32（在您的新文件夹中）：

- 将以下行添加到文件顶部，确保路径 ARBB_ROOT 指向您安装 ArBB 的位置：

```
ARBB_ROOT = c:\PROGRA~2\Intel\arbb\Beta5-1
ARBB_INCS= "$(ARBB_ROOT)\include"
ARBB_LIBS= "$(ARBB_ROOT)\lib\$(TARGET_ARCH)"
```

- 更改以下行：

```
EXE=serial-$(TARGET_ARCH).exe
serial_build: driver.obj main.obj ReadFiles.obj serial_KF.obj
$(CPP) /o $(EXE) $** winmm.lib
to:
EXE=parallel-$(TARGET_ARCH).exe
build: driver.obj main.obj ReadFiles.obj parallel_KF.obj
$(CPP) /o $(EXE) $** lib /link /LIBPATH:$(ARBB_LIBS) arbb.lib
```

- 保存您的更改。

### 修改 main.cpp

驱动程序函数名应修改为 fitTracksArBB。scoped_timer 函数用于测量其作用域内的时间持续时间——因此需要额外的大括号。这消除了一对包含，但需要新的 ArBB 库包含。

- 4. 编辑 main.cpp：

- 添加一个额外的包含：

```
#include <limits> // for data limits
#include "arbb.hpp" // to access the ArBB libraries
#include "fit_util.h" // a set of constants
```

- 注释掉以下包含：

```
// #include <mmsystem.h> // for timeGetTime() function
```

- 将原型 fitTracks 的名称更改为 fitTracksArBB：

```cpp
void fitTracksArBB( ftype (*T)[6], ftype (*C)[15], int mT, int nS );
```

- 注释掉 main 开头处的 StartTime 声明：

```cpp
int main(int /*argc*/, char **argv) {
```

- 将 main 中的循环替换为如下形式：

```cpp
for (i= 0; i<NUM_RUNS;i++) {
    // create time variable
    double time;
    {
    // start ArBB scoped timer which will measure
    // time within its scoped lifetime
    const arbb::scoped_timer timer(time);
    // call main parallel track-fitting function
    fitTracksArBB( T1, C1, nT, nS );
    }
    // scoped time ends here, var time holds its value
    // reset timing to minimum time so far
    Timing = std::min(Timing, time);
}
```

- 保存您的更改。

### 修改 ReadFiles.cpp 和 classes.h

您需要修改 ReadFiles.cpp 和 classes.h 中对 malloc 和 free 的调用，以使用对齐的 ARBB 调用。

- 5. 在 ReadFiles.cpp 和 classes.h 中：

- 将所有 malloc 调用替换为 arbb::aligned_malloc。

- 将所有 free 调用替换为 arbb::aligned_free。

- 在文件顶部包含头文件 arbb.hpp：

```cpp
#include <arbb.hpp>
```

- 保存您的更改。

### 编辑 driver.cpp

- 6. 在 driver.cpp 中：

- 将 fitTracks 函数的名称更改为 fitTracksArBB：

```cpp
void fitTracksArBB( ftype (*T)[6], ftype (*C)[15], int mT, int nS )
```

继续

- 将 extrapolateALight 函数的名称更改为 extrapolateALightArBB：

```
extrapolateALightArBB
```

- 保存您的更改。

### 构建文件

- 7. 构建新文件：

```
nmake -f Makefile-WIN32
```

您将收到两个关于未解析外部符号的链接器错误。您将在活动 15-3 中处理这些错误。

### 编写并行驱动程序

图 15-19 显示了原始代码和新并行版本的调用序列。为了进行参数封送，您应在并行序列中添加一个额外的 fitTracksArBBEntry 函数。

![](img/6cf231bd95f5ddb5207149d4a602ff55_481_0.png)

图 15-19：添加 ArBB 前后的调用序列

并行版本的底部框包含卡尔曼滤波器，并已提供已实现的 ArBB 代码。您将在活动 15-3 至 15-6 中添加所有前面的块。

如前所述（请参阅图 15-8 和相关文本），您应分四步应用 ArBB：

- 1. 在驱动程序中识别内核。

- 2. 分配新的 ArBB 容器并将其绑定到现有数据结构。

- 3. 调用内核。

- 4. 实现内核。

> 如果在尝试这四个步骤时感到困惑，您可以随时查看串行版本和并行版本的源代码，它们分别在清单 15-6 和 15-7 中。

### 在驱动程序中识别内核

由调用运算符调用的内核包含串行驱动程序的全部内容。

### 新原型

内核原型有五个参数，前三个基于原始 C 代码，后两个是新引入的 ArBB 容器 vtT 和 vtC 的地址：

```
void fitTracksArBBEntry( i32 vSize, TracksArBB<FTYPE>& vTracksArBB,
                             StationsArBB<FTYPE> vStationsArBB,
                             dense< array<FTYPE, 6> >& vtT,
                             dense< array<FTYPE, 15> >& vtC
                           )
```

### 新类

classes.h 中定义的磁场、站点和轨迹类需要替换为 ArBB 等效类。两个新类 StationsArBB 和 TracksArBB 以及一个结构体 FieldRegionArBB 已在 classes_arbb.h 中为您提供，并与原始类具有相同的成员项。但是，它们不是指针，而是 ArBB 容器。例如，原始类 Tracks 具有公共成员：

```
class Tracks
{
public:
    float *MC_x, *MC_y, *MC_z, *MC_px, *MC_py, *MC_pz, *MC_q;
    int *nHits, *NDF;
    float **hitsX, **hitsY;
    float **hitsX2, **hitsY2;
    int **hitsLista;

    Tracks() { };
}
```

新类 TracksArBB 将这些成员反映为容器：

```
class TracksArBB
{
public:
    dense<f32> MC_x, MC_y, MC_z, MC_px, MC_py, MC_pz, MC_q;
    dense<i32> nHits, NDF;
    dense<f32, 2> hitsX, hitsY;
    dense<f32, 2> hitsX2, hitsY2;
    dense<i32, 2> hitsLista;

    TracksArBB() { };
}
```

请注意，在所有项目文件中，已使用以下类型定义：

```
typedef float ftype; // set ftype to be single precision data
typedef f32 FTYPE; // set FTYPE to be ArBB single precision data
```

## ACTIVITY 15-3：识别内核

在本活动中，您将调整驱动程序代码以使用 ArBB。首先完成活动 15-2 非常重要。

- 1. 打开 driver.cpp 文件。

- 2. 将 fitTracks 重命名为 fitTracksArBB。

- 3. 使用 #if 0 禁用新 fitTracksArBB 函数的内容：

```
void fitTracksArBBEntry(...)
{
... #if 0
...
#endif
}
```

- 4. 创建新的 fitTracksArBBEntry 函数：

```
void fitTracksArBBEntry( i32 vSize, TracksArBB<FTYPE> vTracksArBB,
StationsArBB<FTYPE> vStationsArBB,
dense< array<FTYPE, 6> > vtT,
dense< array<FTYPE, 15> > vtC )
{ }
```

- 5. 将 driver.cpp 中的函数原型替换为清单 15-7 第 10–29 行中的函数原型。

- 6. 将 fitTracksArBB 的内容移动到 fitTracksArBBEntry（即步骤 2 中禁用的所有内容，包括 #if 0 ... #endif 语句）。

- 7. 添加两个新头文件：

```
#include "classes.h" // Main Kalman filter classes
#include "arbb_classes.h" // Added classes for parallel driver
#include "arbb.hpp" // Added for ArBB namespace data
```

- 8. 构建项目：

```
nmake -f Makefile-WIN32
```

不应有错误。您应该能够运行可执行文件，但它将只打印介绍性信息。

### 分配和绑定

现在需要实例化每个新的 ArBB 类，并将原始数据绑定到此新实例。此绑定在 driver.cpp 的 fitTracksArBB 函数中执行。您可以在活动 15-4 中自行尝试分配和绑定。





## 绑定 TracksArBB 和 StationsArBB

ReadFiles.cpp 中已存在旧 Tracks 类的一个实例，名为 vTracks。该类的成员项包含从数据文件加载的所有轨道信息。现在必须将这些成员项与新类 TracksArBB 中的容器绑定，例如：

```
TracksArBB<FTYPE> vTracksArBB; // create new instance of new class
// bind with existing information from
// instance of old class Tracks
bind(vTracksArBB.MC_x, vTracks.MC_x, nT );
bind(vTracksArBB.MC_y, vTracks.MC_y, nT );
... ... ... ... etc
```

同样，必须创建新类 StationsArBB 的一个实例，并将其与旧 Stations 类实例中的现有信息绑定：

```
StationsArBB<FTYPE> vStationsArBB; // create new instance of new class
// bind with existing information from
// instance of old class Stations
bind(vStationsArBB.z, vStations.z, nS ); //
bind(vStationsArBB.thick, vStations.thick, nS );
... ... ... etc
```

## 交换轨道顺序

原始轨道命中信息存储在成员 hitsX 和 hitsY 中。这些是二维数组，轨道编号在前，站号在后。为了 ArBB 并行化（旨在同时处理轨道），应按相反顺序存储此信息，轨道编号在后。为便于此操作，创建两个新数组 X2hits 和 Y2hits，将命中信息按正确顺序传输到其中。在以下示例代码中，nT 和 nS 分别是轨道数和站数。

```
ARBB_CPP_ALIGN(ftype * X2hits);
ARBB_CPP_ALIGN(ftype * Y2hits);
// reserve array space
X2hits = ( ftype * ) arbb::aligned_malloc( sizeof( ftype ) * nS * nT );
Y2hits = ( ftype * ) arbb::aligned_malloc( sizeof( ftype ) * nS * nT );
// load hit data in reverse order
for(int ix = 0; ix < nT; ix ++)
{
for(int jx = 0; jx < nS; jx ++)
{
X2hits[jx * nT + ix] = vTracks.hitsX[ix][jx];
Y2hits[jx * nT + ix] = vTracks.hitsY[ix][jx];
}
}
```

请注意 ArBB 对齐宏和函数的用法。可以将这些新数组绑定到新 TracksArBB 类实例 vTracksArBB 的成员，如下所示：

```
bind(vTracksArBB.hitsX, X2hits, nT, nS);
bind(vTracksArBB.hitsY, Y2hits, nT, nS);
```

## 交换状态矩阵和协方差矩阵的顺序

二维状态矩阵和协方差矩阵 T 和 C 的顺序也需要交换。
此时这些是空数组，因此无需传输实际数据。但是，应创建正确顺序的新矩阵并将其绑定到相应的 ArBB 容器。例如，T 状态矩阵有一个新矩阵 TBuf，它绑定到容器 vtT：

```
// define a state array of 6 pointers
ARBB_CPP_ALIGN(ftype *Tbuf[6]);
// reserve array space for each, size number of tracks
for(int i = 0; i < 6; i++ )
{
    Tbuf[i] = (ftype * )arbb::aligned_malloc( sizeof( ftype ) * nT );
}
// define array of 6 dense containers for state matrix
dense_array<FTYPE, 6> > vtT;
// bind to state matrix
bind(vtT, Tbuf[0], Tbuf[1], Tbuf[2], Tbuf[3], Tbuf[4], Tbuf[5]);
```

应对 15 分量的协方差矩阵 C 重复此操作，其中需要创建新矩阵 CBuf，并将其与新容器 vtC 绑定。

## 活动 15-4：分配和绑定

在此活动中，您将调整驱动程序代码以使用 ArBB。重要的是，您首先已完成活动 15-3。

- 1. 在 driver.cpp 文件中，将轨道和站变量与其 ArBB 等效项绑定，方法是将清单 15-7 的第 91 到 126 行复制到 fitTracksArBB 函数中。
- 2. 要交换协方差矩阵和状态矩阵的顺序，请将清单 15-7 的第 62 到 90 行复制到 fitTracksArBB 函数的开头。
- 3. 要交换轨道数据的顺序，请将清单 15-7 的第 40 到 61 行复制到 fitTracksArBB 函数的开头。
- 4. 生成项目：
  nmake -f Makefile-WIN32

不应有错误。您应该能够运行可执行文件，尽管它只会打印介绍性信息。

## 调用内核

内核通过调用操作调用。此新函数传递 ArBB 风格的数据容器，如下所示：

```cpp
// set number of tracks in ArBB data type
i32 vSize = nT;
// Invoke Kalman filter track fitter by call operator
call (fitTracksArBBEntry) (vSize, vTracksArBB, vStationsArBB, vtT, vtC);
```

此时，您可以通过调用操作调用内核函数，如活动 15-5 的步骤 3 所示。

在从 fitTracksArBB 函数返回之前，必须将矩阵 TBuf 和 CBuf 的内容存储到原先传递的矩阵 T 和 c 中，并释放它们的空间。还需要释放 X2hits 和 Y2hits 矩阵所用的空间。以下代码片段以 TBuf 为例：

```cpp
// Store TBuf data into T matrix in desired order
for ( int i = 0; i < nT; i ++ )
{
    for ( int j = 0; j < 6; j ++ )
    {
        T[i][j] = TBuf[j][i];
    }
}
// Release memory of TBuf matrix
for ( int i = 0; i < 6; i ++ )
{
    arbb::aligned_free( TBuf[i] );
}
```

## 活动 15-5：调用内核

在此活动中，您将调整驱动程序代码以使用 ArBB。重要的是，您首先已完成活动 15-4。

- 1. 在 driver.cpp 文件中，通过将清单 15-7 的第 127 到 133 行复制到 fitTracksArBB 函数末尾来调用驱动程序内核的调用。
- 2. 通过将清单 15-7 的第 134 到 132 行复制到 fitTracksArBB 函数末尾，将结果添加回协方差矩阵和状态矩阵。
- 3. 通过将清单 15-7 的第 153 到 167 行复制到 fitTracksArBB 函数末尾来释放动态分配的内存。
- 4. 生成项目：
   nmake -f Makefile-WIN32

不应有错误。您应该能够运行可执行文件，但它只会打印介绍性信息。

## 实现内核

将程序转换为使用 ArBB 的最后一步是实现 fitTracksArBBentry 内核函数的内容。

### 调用并行卡尔曼滤波器

新代码与原始串行代码具有相同的启发式方法，对 20,000 条轨迹应用卡尔曼滤波器，在循环 100 次的 for 循环中，然后外推轨迹的起点。

第一部分使用 ArBB 类型的 _for 循环：

```
_for( j = (usize)0, j < Ntimes, j ++ )
{
    fitArBB( vTracksArBB, vStationsArBB, magFieldArBB, vtT, vtC );
}_end_for;
```

其中 usize 是用于索引的 ArBB 数据类型。

最后，轨迹的外推要求您使用局部状态矩阵和协方差矩阵 T 和 c，必须用容器 vtT 和 vtC 中的当前值加载它们。以下示例使用 T 状态矩阵：

```
// define local matrices of dense containers
dense<FTYPE> T[6];
dense<FTYPE> C[15];

// load T with contents of vtT
T[0] = vtT.get<FTYPE, 0>();
T[1] = vtT.get<FTYPE, 1>();
T[2] = vtT.get<FTYPE, 2>();
T[3] = vtT.get<FTYPE, 3>();
T[4] = vtT.get<FTYPE, 4>();
T[5] = vtT.get<FTYPE, 5>();
```

然后调用外推函数的并行版本：

```
// Call extrapolation function
extrapolateLightArBB( T, C, vTracksArBB.MC_x, T[4], magFieldArBB );
```

### 将新值重新加载到 C 结构中

最后的操作是将新的 T 和 C 值分别重新加载到容器 vtT 和 vtC 中：

```
// Reload vtT with the new contents of T
vtT.set<0>(T[0]);
vtT.set<1>(T[1]);
vtT.set<2>(T[2]);
vtT.set<3>(T[3]);
vtT.set<4>(T[4]);
vtT.set<5>(T[5]);
```

## 活动 15-6：实现内核

在此活动中，您将调整驱动程序代码以使用 ArBB。重要的是，您首先已完成活动 15-5。请注意，您现在正在编辑 fitTracksArBBEntry 函数。

- 1. 在 driver.cpp 文件中，添加对卡尔曼滤波器的调用：
  > 删除 fitTracksArBBEntry 函数中的 #if 0 ... #endif 子句（及其内容）。
  > 将清单 15-7 的第 174 到 187 行复制到 fitTracksArBBEntry 函数末尾。
- 2. 通过将清单 15-7 的第 188 到 217 行复制到 fitTracksArBBEntry 函数末尾来外推轨迹起点。
- 3. 通过将清单 15-7 的第 218 到 244 行复制到 fitTracksArBBEntry 函数末尾，将新值重新加载到 C 结构中。
- 4. 生成项目：
   nmake -f Makefile-WIN32

不应有错误，一切都应该运行。恭喜！

您现在可以构建和运行应用程序，它应该生成图 15-20 所示的输出。

![](img/6cf231bd95f5ddb5207149d4a602ff55_488_0.png)

图 15-20：运行 ArBB 版本轨迹拟合软件的结果

与之前一样，在输出涉及磁场以及站数和轨迹数的一些设置信息后，虚线之间给出了计时信息。与串行计时相比（请参阅图 15-17），ArBB 版本快 42 倍。





## 清单 15-7: 卡尔曼滤波器轨道拟合器并行版本的并行驱动程序

```
#include "fit_util.h" // a set of constants
#include "classes.h" // Main Kalman filter classes
#include "arb_classes.h" // Added classes for parallel driver
#include "arb.hpp" // added for arb namespace data

typedef float ftype;
typedef f32 FTYPE; // Added for parallel driver

using namespace std;
using namespace arbb; // Access to arbb

// ------------ Prototypes

void fitTracksArbEntry( i32 vSize, TracksArBB<FTYPE> *vTracksArBB,
StationsArBB<FTYPE> *vStationsArBB,
dense< array<FTYPE, 6> > &kvTT,
dense< array<FTYPE, 15> > &kvTC );

void fitArBB( TracksArBB<FTYPE> *&ts, StationsArBB<FTYPE> &ss,
FieldRegionArBB<FTYPE> &f,
dense< array<FTYPE, 6> > &kvTT,
dense< array<FTYPE, 15> > &kvTC );

void extrapolateLightArBB( dense<FTYPE> *T, dense<FTYPE> *C,
dense<FTYPE> *&out,dense<FTYPE>& qp0,
FieldRegionArBB<FTYPE>& f);

// ------------ Global data, instances of classes

extern FieldRegion magField;
extern Stations vStations;
extern Tracks vTracks;

/*** *** Driving ArBB Parallel Version of Kalman Filter Track Fitter *** */

void fitTracksArBB( ftype (*P)[6], ftype (*C)[15], int nP, int nS )
{
int ix, jx;

// ------------
// Create new arrays to hold track hits and load with track hit data.
// The new data is transposed so the last index is track number,
// rather than first
// Create two pointers for track hit data
ARBB_CPP_ALIGN(ftype * X2hits);
ARBB_CPP_ALIGN(ftype * Y2hits);
// reserve array space
X2hits = ( ftype * ) arbb::aligned_malloc( sizeof(ftype) * nS * nP );
Y2hits = ( ftype * ) arbb::aligned_malloc( sizeof(ftype) * nS * nP );
// Output data in reverse order
for( int ix = 0; ix < nS; ix ++ )
{

55: for(jx = 0; jx < nS; jx ++)
56: {
57: X2hits[jx * nT + ix] = vTracks.hitsX[ix][jx];
58: Y2hits[jx * nT + ix] = vTracks.hitsY[ix][jx];
59: }
60: }
61: //---------------------------------------------------------------
62: // Create new temporary set of arrays for state
63: // and covariance matrix data.
64: // The passed T & C matrices are 2D in the wrong order,
65: // with track number as the first index.
66: // Define a state array of 6 pointers
67: ARBB_CPP_ALIGN( ftype *Tbuf[6] );
68: // reserve array space for each, size number of tracks
69: for( int i = 0; i < 6; i ++ )
70: {
71: Tbuf[i] = ( ftype * ) arbb::aligned_malloc( sizeof( ftype ) * nT );
72: }
73: // define a covariance array of 15 pointers
74: ARBB_CPP_ALIGN( ftype *Cbuf[15] );
75: // reserve array space for each
76: for( int i = 0; i < 15; i ++ )
77: {
78: Cbuf[i] = ( ftype * ) arbb::aligned_malloc( sizeof( ftype ) * nT );
79: }
80: // define array of 6 dense containers for state matrix
81: dense< array<FTYPE, 6> > vtT;
82: // bind to state matrix
83: bind(vtT, nT, Tbuf[0], Tbuf[1], Tbuf[2], Tbuf[3], Tbuf[4], Tbuf[5]);
84: // define array of 15 dense containers for covariance matrix
85: dense< array<FTYPE, 15> > vtC;
86: // bind to covariance matrix
87: bind(vtC, nT, Cbuf[0], Cbuf[1], Cbuf[2], Cbuf[3], Cbuf[4], Cbuf[5],
88: Cbuf[6], Cbuf[7], Cbuf[8], Cbuf[9], Cbuf[10], Cbuf[11],
89: Cbuf[12], Cbuf[13], Cbuf[14]);
90: // Create and bind new instances of TrackArBB and StationArBB data
91: // create new instance of new class
92: TrackArBB<FTYPE> vTracksArBB;
93: // bind with existing information from
94: // instance of old class Tracks
95: bind(vTracksArBB.MC_x, vTracks.MC_x, nT );
96: bind(vTracksArBB.MC_y, vTracks.MC_y, nT );
97: bind(vTracksArBB.MC_z, vTracks.MC_z, nT );
98: bind(vTracksArBB.MC_px, vTracks.MC_px, nT );
99: bind(vTracksArBB.MC_py, vTracks.MC_py, nT );
100: bind(vTracksArBB.MC_pz, vTracks.MC_pz, nT );
101: bind(vTracksArBB.MC_vtx, vTracks.MC_vtx, nT );
102: bind(vTracksArBB.MC_vty, vTracks.MC_vty, nT );
103: bind(vTracksArBB.MC_hits, vTracks.hits, nT );
104: bind(vTracksArBB.NDF, vTracks.NDF, nT );
105: bind(vTracksArBB.hitsX, vTracks.hitsX[0], nS, nT );
106: bind(vTracksArBB.hitsY, vTracks.hitsY[0], nS, nT );
107: bind(vTracksArBB.hitsX2, X2hits, nT, nS);
108: bind(vTracksArBB.hitsY2, Y2hits, nT, nS);
109: bind(vTracksArBB.hitsY2, Y2hits, nT, nS);
```

## 清单 15-7（续）

```
110: bind(vTracksArBB.hitsIsta, vTracks.hitsIsta[0], nS, nT );
111: // create new instance of new class
112: StationsArBB<FTYPE> vStationsArBB;
113: // with existing information from
114: // instance of old class
115: bind(vStationsArBB.z, vStations.z, nS );
116: bind(vStationsArBB.thick, vStations.thick, nS );
117: bind(vStationsArBB.zhit, vStations.zhit, nS );
118: bind(vStationsArBB.RL, vStations.RL, nS );
119: bind(vStationsArBB.RadThick, vStations.RadThick, nS );
120: bind(vStationsArBB.logRadThick, vStations.logRadThick, nS );
121: bind(vStationsArBB.Sigma, vStations.Sigma, nS );
122: bind(vStationsArBB.Sy, vStations.Sy, nS );
123: bind(vStationsArBB.Sy, vStations.Sy, nS );
124: bind(vStationsArBB.mapX, vStations.mapX[0], 10, nS );
125: bind(vStationsArBB.mapY, vStations.mapY[0], 10, nS );
126: bind(vStationsArBB.mapZ, vStations.mapZ[0], 10, nS );
```

```
127: // ------------------------------------------------
128: // Invoke call to track fitter by a call operation
129: // set number of tracks in ArBB data type
130: vSize = nT;
131: // Invoke track fitter by call operator
132: call(fitTracksArBBEntry)(vSize,vTracksArBB,vStationsArBB,vtT,vTC);
133: // copy container to C buffers
134: vtT.read_only_range();
135: vtC.read_only_range();
136: // ------------------------------------------------
```

```
137: // Pack temporary array data back into T & C arrays, transposing
138: // order of storage back to the original with track number being the
139: // first index
140: for( int i = 0; i < nT; i ++ )
141: {
142: for( int j = 0; j < 6; j ++ )
143: {
144: T[i][j] = Tbuf[j][i];
145: }
146: for( int j = 0; j < 15; j ++ )
147: {
148: C[i][j] = Cbuf[j][i];
149: }
150: }
151: // ------------------------------------------------
```

```
152: // Release memory of TBuf and CBuf matrices
153: for( int i = 0; i < 6; i ++ )
154: {
155: arbb::aligned_free( Tbuf[i] );
156: }
157: for( int i = 0; i < 15; i ++ )
158: {
159: arbb::aligned_free( Cbuf[i] );
160: }
```

```
162: }
163: 
164: arbb::aligned_free( X2hits );
165: arbb::aligned_free( Y2hits );
166: }
167:
168: *********************************************************************************
169: void fitTracksArBBEntry( i32 vSize, TracksArBB<FTYPE> *vTracksArBB,
170: StationsArBB<FTYPE> *vStationsArBB,
171: dense<array<FTYPE, 6> > vtT,
172: dense<array<FTYPE, 15> > vtC )
173: {
174: // create a FieldRegion class instance
175: FieldRegionArBB<FTYPE> magFieldArBB( vSize );
176: // create an ArBB index type
177: usize j;
178:
179: // ========================================================================
180: // Repeat 100 times the call to the
181: // Kalman filter Track filter
182: // Using ArBB type for loop
183: // for( j = (usize)0, j < Ntimes, j ++ )
184: {
185: fitArBB( vTracksArBB, vStationsArBB, magFieldArBB, vtT, vtC );
186: } //end_for;
187:
188: // ========================================================================
189: // Extrapolate to start of tracks as in serial version
190: // define local matrices of dense containers
191: dense<FTYPE> T[6];
192: dense<FTYPE> C[15];
193: // load T with contents of vtT
194: T[0] = vtT.get<FTYPE, 0>() ;
195: T[1] = vtT.get<FTYPE, 1>() ;
196: T[2] = vtT.get<FTYPE, 2>() ;
197: T[3] = vtT.get<FTYPE, 3>() ;
198: T[4] = vtT.get<FTYPE, 4>() ;
199: T[5] = vtT.get<FTYPE, 5>() ;
200: // load C with contents of vtC
201: C[0] = vtC.get<FTYPE, 0>() ;
202: C[1] = vtC.get<FTYPE, 1>() ;
203: C[2] = vtC.get<FTYPE, 2>() ;
204: C[3] = vtC.get<FTYPE, 3>() ;
205: C[4] = vtC.get<FTYPE, 4>() ;
206: C[5] = vtC.get<FTYPE, 5>() ;
207: C[6] = vtC.get<FTYPE, 6>() ;
208: C[7] = vtC.get<FTYPE, 7>() ;
209: C[8] = vtC.get<FTYPE, 8>() ;
210: C[9] = vtC.get<FTYPE, 9>() ;
211: C[10] = vtC.get<FTYPE, 10>() ;
212: C[11] = vtC.get<FTYPE, 11>() ;
213: C[12] = vtC.get<FTYPE, 12>() ;
214: C[13] = vtC.get<FTYPE, 13>() ;
215: C[14] = vtC.get<FTYPE, 14>() ;





## 清单 15-7（续）

```
217: // Call extrapolation function within the filter
218: extrapolateLightArBB( T, c_vTracksArBB_MC.x, T[4], magFieldArBB );
219: // Reload vT with new contents of T
220: vtT.set<0>(T[0]);
221: vtT.set<1>(T[1]);
222: vtT.set<2>(T[2]);
223: vtT.set<3>(T[3]);
224: vtT.set<4>(T[4]);
225: vtT.set<5>(T[5]);
226: // Reload vtC with new contents of C
227: vtC.set<0>(C[0]);
228: vtC.set<1>(C[1]);
229: vtC.set<2>(C[2]);
230: vtC.set<3>(C[3]);
231: vtC.set<4>(C[4]);
232: vtC.set<5>(C[5]);
233: vtC.set<6>(C[6]);
234: vtC.set<7>(C[7]);
235: vtC.set<8>(C[8]);
236: vtC.set<9>(C[9]);
237: vtC.set<10>(C[10]);
238: vtC.set<11>(C[11]);
239: vtC.set<12>(C[12]);
240: vtC.set<13>(C[13]);
241: vtC.set<14>(C[14]);
242: })
```

代码片段 Chapter15V5-7.cpp

## 摘要

本案例研究用作 ArBB 的入门。从轨道拟合应用程序的串行版本开始，程序经过多个步骤的修改，最终生成了并行版本。

ArBB 是面向高度数据中心程序的出色并行性工具。其容器（可绑定到现有 C/C++ 数据的伪数据对象）允许通过它们之间的简单数学运算符进行计算。ArBB 库将数组和矩阵（即使大小不同）之间的复杂操作叠加，就像它们是单个变量一样。

作为程序员，您在 ArBB 中无需明确负责任何并行化。这意味着由于并行化可能发生的数据竞争和其他此类问题被消除。ArBB 的方法还确保并行程序线程之间的负载平衡。

由于 JIT 编译器，ArBB 使您的应用程序“面向未来”，能够适应新的 CPU 架构。首次调用 ArBB 函数时，JIT 编译器会生成针对其运行时环境调优的代码。

第 16 章“并行化旧代码”探讨了并行化旧代码时可能面临的一些问题。使用 Dhrystone 基准，代码通过 OpenMP 和 Cilk Plus 实现并行化。

## 并行化旧代码

## 本章内容

- 介绍 Dhrystone 基准
- 并行化 C 版本
- 并行化 C++ 版本

程序员面临的最大挑战之一是使现有代码并行化。代码越旧、越大，任务就越困难。成功的并行化应在无需对代码进行大规模更改的情况下，带来性能和可扩展性的提升。

旧代码代表了程序员投入的大量时间和精力。对大多数程序员来说，维护和修改旧代码是一个巨大的头痛问题，因为它通常包含以下特征：

- 大型、单体代码库
- 未知或被误解的内容
- 旧式编程
- 普遍使用全局变量

本案例研究首先介绍 Dhrystone 基准，然后探讨使用 OpenMP 和 Cilk Plus 为代码添加并行性。动手活动让您有机会尝试不同的方法。您将探索为基准添加并行性的以下方式：

- 同步共享变量访问
- 复制全局变量
- 将应用程序封装在 C++ 类中
- 使用 Cilk Plus 持有者

以 Dhrystone 基准的原始串行版本为起点，前三次并行化尝试使用 OpenMP，最后一次尝试使用 Cilk Plus。在所有这些尝试中，都解决了以下问题：

- 添加并行性是否会提高代码性能？
- 添加并行性是否无需投入过多编程精力？

## 介绍 Dhrystone 基准

Dhrystone 基准是 20 世纪 80 年代编写的代码的典型示例，有 C、Pascal 和 Ada 版本可用。其意图是反映当时的良好编程实践，并设计为易于使用的整数基准，可用于比较不同 CPU 和编译器的性能。

当我最初尝试使基准并行化时，花了大量时间研究代码以了解其功能。幸运的是，作者的意图在几份白皮书中有详细记录。基准本身在源代码中还包含五页注释。在这方面，基准并不代表您可能需要处理的典型代码。

该基准使用旧式 K&R 编程，具有过时的调用约定、缺少函数原型以及函数定义中缺少返回类型。K&R C 之所以得名，是源于 Brian Kernighan 和 Dennis Ritchie 于 1978 年出版的 *C 程序设计语言* 第 1 版。尽管该语言已被 ANSI C 取代，但包括 Intel 编译器在内的许多编译器仍可支持 K&R C 代码。本案例研究的一部分涉及使用 C++ 文件而非 C 文件，这意味着在代码成功编译之前，必须处理 K&R 风格编程中的许多怪癖。

## 代码结构

Dhrystone 基准代码并不庞大；它分布在两个文件中的 12 个函数中（参见图 16-1）。主文件 `dhrry_1.c` 包含许多全局变量、`main()` 函数和一组测试例程。第二个文件 `dhrry_2.c` 包含从 `main()` 的测试循环中调用的许多测试函数。循环的每次迭代都被视为一个 Dhrystone。循环外执行的任何代码都不会对基准结果做出贡献。

基准运行后，结果将打印到屏幕上。包含打印例程的主要原因*不是*为了验证结果——那是次要要求。添加此代码的真正原因是确保使用基准结果。如果未使用结果，编译器的优化阶段可能会将基准视为“未使用”或“死”代码，并继续将其优化掉。

## 全局变量和共享变量

该基准包含全局变量和局部变量的混合。在 `main()` 函数中，有一个中央 `for` 循环，它将成为并行化工作的目标。如图 16-1 所示，全局变量和局部变量都在此循环外声明。这意味着所有这些变量都将在并行化循环之间共享，并可能导致数据竞争。这些共享变量将成为需要克服的最大问题。

![](img/6cf231bd95f5ddb5207149d4a602ff55_498_0.png)

### 图 16-1：Dhrystone 基准的结构

/Qdiag-enable:thread Intel 编译器选项会生成与线程相关的诊断消息，包括有关全局变量的信息。编译器报告称，12 个全局变量被访问超过 50 次（参见表 16-1）。需要保护对这些变量和共享局部变量的访问，以便任何时候只有一个线程可以访问它们。

### 表 16-1：/Qdiag-enable:thread 报告的全局变量

| 变量 | 访问次数 |
| :--- | :--- |
| Arr_2_Glob | 2 |
| Begin_Time | 2 |
| Bool_Glob | 3 |
| Ch_1_Glob | 4 |
| Ch_2_Glob | 3 |
| Dhrystones_Per_Second | 2 |
| End_Time | 2 |
| Int_Glob | 5 |
| Microseconds | 2 |
| Next_Ptr_Glob | 7 |
| Ptr_Glob | 17 |
| User_Time | 4 |

## 动手项目

本案例研究关联六个项目（参见表 16-2）。您可以在活动 16-1 至 16-6 中自行重建每个项目。前三个活动使用 C，从原始 C 代码开始，最后三个活动使用 C++。以下各部分描述了实现不同方法所采取的步骤。每个部分末尾，动手活动提供了构建新版本的说明。所有代码更改均已包含在项目文件中；您只需导航到正确的目录并遵循构建说明即可。

### 表 16-2：不同的方法

| 活动 | 模型 | 方法 | 类型 | 项目名称 |
| :--- | :--- | :--- | :--- | :--- |
| 16-1 | 串行 | 原始代码 | C | 16-1-ORGFILES |
| 16-2 | OpenMP | 同步共享变量访问 | C | 16-2-OMP-C |
| 16-3 | OpenMP | 复制全局变量 | C | 16-3-OMP-DUP |
| 16-4 | 串行 | 转换为 C++ | C++ | 16-4-CPPFILES |
| 16-5 | OpenMP | 应用程序封装 | C++ | 16-5-WRAPEVERYTHING |
| 16-6 | Cilk Plus | 使用 Cilk Plus 持有者 | C++ | 16-6-CILKHOLDER |

## 构建项目

每个项目文件夹中都有一个 Makefile。您需要按如下方式编辑此文件，以便使用正确的特定于操作系统的包含文件：

```
## TODO: EDIT next set of lines according to OS
include ../CONFIG/windows.inc
#include ../CONFIG/linux.inc
```

要构建项目，只需在 Windows 上调用 nmake，或在 Linux 上调用 make。

## 项目目标

Makefile 有多个不同的目标可构建（参见表 16-3）。

构建任何 hotspot、concurrency 或 datarace 目标后，可以使用 Amplifier XE（用于 hotspot 和 concurrency）或 Inspector XE（用于 datarace）查看结果。有关更多信息，请参见“查看结果”部分。





| 目标 | 说明 |
| :--- | :--- |
| <no target> | 构建可执行文件 main.exe。<br>要更改名称，请使用 `TARGET` 标志（例如，`make TARGET=test` 生成文件 `test.exe`）。 |
| benchmark | 调用基准测试。 |
| hotspot | 调用 Amplifier XE 的命令行版本以执行热点分析。 |
| concurrency | 调用 Amplifier XE 的命令行版本以执行并发分析。 |
| datarace | 调用 Inspector XE 的命令行版本以查找数据竞争和死锁。 |
| clean | 删除对象文件和 .exe。 |

## 示例构建

在进行任何构建之前，请务必先调用 `make clean`（对于 Windows，请使用 `nmake clean`）。以下是在 Windows 平台上创建并运行基准测试的示例：

```
>cd 16-1-ORGFILES
>nmake clean
>make benchmark
<... output from compiler here ... (deleted for brevity)>
    main.exe 10000000

Dhrystone Benchmark, Version 2.1 (Language: C)

Program compiled without 'register' attribute

Execution starts, 10000000 runs through Dhrystone
Execution ends

Final values of the variables used in the benchmark:

Int_Glob:                5
  should be:            5
Bool_Glob:              1
  should be:            1
Ch_1_Glob:              A
  should be:            A
Ch_2_Glob:              B
  should be:            B
Arr_1_Glob[8]:          7
  should be:            7
Arr_2_Glob[8][7]:       10000010
should be: Number_Of_Runs + 10
Ptr_Glob->
Ptr_Comp: 5991072
should be: (implementation-dependent)
Discr: 0
should be: 0
Enum_Comp: 2
should be: 2
Int_Comp: 17
should be: 17
Str_Comp: DHRYSTONE PROGRAM, SOME STRING
should be: DHRYSTONE PROGRAM, SOME STRING
Next_Ptr_Glob->
Ptr_Comp: 5991072
should be: (implementation-dependent), same as above
Discr: 0
should be: 0
Enum_Comp: 1
should be: 1
Int_Comp: 18
should be: 18
Str_Comp: DHRYSTONE PROGRAM, SOME STRING
should be: DHRYSTONE PROGRAM, SOME STRING
Int_1_Loc: 5
should be: 5
Int_2_Loc: 13
should be: 13
Int_3_Loc: 7
should be: 7
Enum_Loc: 1
should be: 1
Str_1_Loc: DHRYSTONE PROGRAM, 1'ST STRING
should be: DHRYSTONE PROGRAM, 1'ST STRING
Str_2_Loc: DHRYSTONE PROGRAM, 2'ND STRING
should be: DHRYSTONE PROGRAM, 2'ND STRING
Microseconds for one run through Dhrystone: 0.040
Dhrystones per Second: 25000000.0
```

调用 `nmake benchmark` 完成了两件事：它构建了基准测试，然后运行了基准测试，传入值 100000000，该值用于控制基准测试运行的迭代次数。

基准测试运行后，它会检查各个变量中保存的值是否正确，并打印消息确认其值。显示的最后一条信息是每秒达到了多少个 Dhrystone。

## 向 Dhrystone 循环添加 Amplifier XE API 以添加时间戳

为了更准确地测量基准测试的持续时间，已在活动 16-2 到 16-6 的 `for` 循环中添加了 Amplifier XE API 调用。这使得 Amplifier XE 的数据收集器可以记录两点之间的时间。

```
main()
{
// initialize Amplifier XE frame domain
__itt_domain* pd = __itt_domain_create( " My Domain " );
    pd->flags = 1; // enable domain
    .
    .
    .
    __itt_frame_begin_v3( pd, NULL); // record start
    for( ... )
    { // body of loop
    }
    __itt_frame_end_v3( pd, NULL); // record end
}
```

如果您使用 Windows，以管理员模式运行应用程序可从 Amplifier XE 的收集器获得更准确的计时结果。为此，请以管理员模式打开编译器命令提示符（通过 开始 ▶ 所有程序 ▶ Intel Parallel Studio XE ▶ 命令提示符），如图 16-2 所示。

![](img/6cf231bd95f5ddb5207149d4a602ff55_502_0.png)

图 16-2: 在 Windows 中以管理员身份打开命令提示符

## 查看结果

要查看热点或并发目标的结果，请使用 Amplifier XE 的 GUI 版本打开结果文件。要查看 datarace 目标的结果，请使用 Inspector XE。您也可以使用命令行版本生成报告。例如，要构建 WRAPEVERYTHING 项目并运行并发分析：

```
>cd 16-5-WRAPEVERYTHING
>nmake concurrency
<... output from compiler here ... (deleted for brevity)>
<
Microsoft (R) Program Maintenance Utility Version 9.00.30729.01
Copyright (C) Microsoft Corporation. All rights reserved.

amplxe-cl -collect concurrency -knob collect-signals=true -follow-child
-mrtc-mode=auto -target-duration-type=short -no-allow-multiple-runs -no-analyze
-system -data-limit=100 -slow-frames-threshold=40 -fast-frames-threshold=100 --
./main.exe 100000000 SILENT
0.9300 Elapsed Secs
Using result path 'C:\dv\CH16\16-5-WRAPEVERYTHING\r000cc'
Executing actions 75 % Generating a report
---
```

| 指标 | 值 |
|---|---|
| 平均并发度 | 12.710 |
| 已用时间 | 1.308 |
| CPU 时间 | 15.551 |
| 等待时间 | 6.228 |
| 正在执行操作 | 100% 已完成 |

请注意，命令行收集器会报告结果存储在哪个目录中：

```
Using result path 'C:\dv\CH16\16-5-WRAPEVERYTHING\r000cc'
```

您可以通过从命令行调用 Amplifier XE 的 GUI 版本来查看结果：

```
amplxe-gui ./r000cc
```

在结果的自底向上视图中，如果按帧域、帧类型、函数或调用堆栈（可从“分组”下拉菜单中选择）对结果进行分组，则可以读取帧时间，如图 16-3 所示。

![](img/6cf231bd95f5ddb5207149d4a602ff55_503_0.png)

图 16-3: 通过查看帧时间来查看基准测试的时间戳

## 活动 16-1：构建串行版本

在此活动中，您将执行系统范围的分析，以查看程序在您的机器上运行得如何。您可以在 Linux 或 Windows 上运行此活动。

### 构建项目

- 1. 如果您尚未这样做，请下载一份项目文件并导航到 `16-1\ORGFILES` 文件夹：
  
  cd 16-1\ORGFILES

- 2. 编辑 Makefile 以使用正确的包含文件。

### Windows

```
include ..\CONFIG\windows.inc
```

### Linux

```
include ../CONFIG/linux.inc
```

- 3. 构建串行项目：

### Windows

通过选择 开始 ▶ 所有程序 ▶ Intel Parallel Studio XE 2011 ▶ 命令提示符 ▶ Parallel Studio XE ▶ 命令提示符 ▶ <命令提示符> 打开 Parallel Studio XE 命令提示符。确切位置可能会有所不同，具体取决于您安装的 Parallel Studio XE 版本。

```
nmake clean
nmake
```

### Linux

```
make clean
make
```

如果出现构建错误，请编辑步骤 2 中提到的 *.inc 文件，使变量 VTUNEDIR 正确指向您的 Amplifier XE 安装目录。

### 测量性能

- 4. 运行程序并记录达到了多少个 Dhrystone：

### Windows

```
nmake benchmark
```

### Linux

```
make benchmark
```

如果您看到消息“Measured time too small to obtain meaningful results Please increase number of runs”，请编辑 Makefile 并增加分配给变量 LOOPCOUNT 的值。

## 并行化 C 版本

在本节中，基准测试的原始 C 代码使用 OpenMP 进行并行化。您可以在活动 16-2 和 16-3 中构建完成的版本。进行了两次并行化尝试：

- 第一次尝试着重于同步对共享变量的所有访问。
- 第二次尝试复制全局变量，以便每个运行线程都有自己的线程特定副本。

在深入研究每次尝试之前，最好先找出需要修复多少个数据竞争。您可以通过使用 `#pragma omp parallel for` 构造将基准测试的 `for` 循环并行化，然后运行 Inspector XE 来找出存在多少个数据竞争。

图 16-4 显示了使用这种简单的并行化步骤生成的数据竞争列表。该程序有 18 个数据竞争，还有一个未处理的异常。对于如此小的程序来说，似乎有相当多的工作要做！

![](img/6cf231bd95f5ddb5207149d4a602ff55_505_0.png)

图 16-4: Inspector XE 显示要修复的数据竞争

### 尝试一：同步共享变量访问

在第一次尝试中，基准测试分三步变为并行，如图 16-5 所示。您可以在活动 16-1 中查看这些代码更改的结果。

- 1. 通过添加 `#pragma omp parallel for` 循环使主循环并行化。





- 2. 每个共享变量要么被设为 `private`，要么在无法做到这一点时，对其访问进行同步。

- 3. 显示结果。通过向 `for` 循环添加 `lastprivate` 子句，将线程区域中局部变量的值传播回程序的主体部分。

![](img/6cf231bd95f5ddb5207149d4a602ff55_506_0.png)

图 16-5：使用 OpenMP 进行并行化的步骤

以下代码片段显示了用于并行化循环的 OpenMP 构造。每个标记为 `lastprivate` 的变量都会将其最终值复制回原始共享变量。

```c
#pragma omp parallel for lastprivate(Int_1_Loc,Int_2_Loc,Int_3_Loc, \
Enum_Loc,Str_1_Loc,Str_2_Loc) private(Ch_Index,tmp_glob)
for (Run_Index = 1; Run_Index <= Number_Of_Runs; ++Run_Index)
{
    .
    .
    .
}
```

无法设为私有的共享变量的任何访问都被声明为临界区。这允许任何时候只有一个线程对变量进行操作：

```c
#pragma omp critical
Int_Glob = Run_Index;
```

添加这些临界区既困难又有时很乏味。在某个阶段，由于基准测试中的函数嵌套，意外引入了死锁。幸运的是，Inspector XE 检测到了这一点。

## 结果

新的并行程序运行非常缓慢，每个 Dhrystone 完成需要超过 300 微秒：

```
Microseconds for one run through Dhrystone: 300.0
Dhrystones per Second: 3333.3
```

Amplifier XE 数据收集器生成了大量数据，因此发出了以下警告：

> 警告：结果包含大量原始数据。最终化可能需要很长时间才能完成。

将循环次数从 1,000,000 改为 1,000，将生成的数据量减少到可管理的大小。

图 16-6 显示了不同线程数下达到的每秒 Dhrystone 数。线程数通过 OMP_NUM_THREADS 环境变量更改。

请注意，一旦使用超过一个线程，每秒 Dhrystone 数字就会跌至远低于 10,000。

![](img/6cf231bd95f5ddb5207149d4a602ff55_507_0.png)

图 16-6：OpenMP 版本的性能

锁和等待分析的摘要页面显示了问题所在。（首次进行分析时会打开摘要页面；您也可以单击“摘要”按钮进入。）如图 16-7 所示，自旋时间过长。查看顶级等待对象列表，您可以看到 OMP Critical 同步对象是性能不佳的原因。

![](img/6cf231bd95f5ddb5207149d4a602ff55_507_1.png)

图 16-7：自旋时间是最大问题

时间轴的扩展视图显示，一次只有一个线程在运行，并且它花费的等待时间多于运行时间（参见图 16-8）。水平条上的深色区域表示线程正在运行；浅色区域表示线程正在等待。

尽管有 24 个线程可用，但这部分代码一次只在一个线程上运行，所有其他线程都处于等待状态。

![](img/6cf231bd95f5ddb5207149d4a602ff55_508_0.png)

图 16-8：扩展的时间轴视图

## 是否成功？

简而言之，不是！同步众多共享变量似乎不是一个好的解决方案。代码最终运行速度比串行版本慢得多。

从编辑角度来看，基准测试的几乎每个函数都必须修改。在更大的项目上复制这项工作将是一项痛苦的任务。

这种方法似乎帮助不大。下一次并行化尝试试图通过复制共享变量来消除同步的需求。

## 活动 16-2：使用 OpenMP 进行同步

在此活动中，您将执行系统范围的分析，以查看程序在您的机器上运行得如何。您可以在 Linux 或 Windows 上运行此活动。

- 1. 导航到 16-2-OMP-C 文件夹：
  cd 16-2-OMP-C

- 2. 重复活动 16-1 的步骤 2 到 6。

## 尝试二：复制全局变量

第一次尝试并行化代码未成功，并行程序运行速度远慢于非线程版本。第二次尝试复制所有全局变量，因此无需使用临界区来保护对它们的访问。步骤如下（参见图 16-9）：

- 1. 主 for 循环使用 `#pragma omp for` 构造进行并行化。与之前的尝试一样，局部变量被声明为 `private` 或 `lastprivate`。
- 2. 全局变量在结构体数组中被复制。
- 3. 对全局变量的每个引用都被编辑。
- 4. 结果仅从一个线程显示。

![](img/6cf231bd95f5ddb5207149d4a602ff55_509_0.png)

**图 16-9：** 复制共享变量

以下代码显示了如何将全局变量更改为结构体并放置在 `dhry.h` 中。高亮部分是原始全局变量的完全副本，从 `dhrry_1.c` 复制而来。

```c
// Structure to duplicate globals (declared in dhry.h)
typedef struct _globals
{
    Rec_Pointer    Ptr_Glob, Next_Ptr_Glob;
    int            Int_Glob;
    Boolean        Bool_Glob;
    char           Ch_1_Glob, Ch_2_Glob;
    int            Arr_1_Glob [50];
    int            Arr_2_Glob [50] [50];
} GLOB_STRUCT;
```

新指针 `Ptr_Glob_Arr` 用于指向 `struct _globals` 的数组。使用 OpenMP API 调用 `omp_set_max_threads()` 和 `omp_set_num_threads()` 动态分配内存，以确保分配了正确的空间大小：

```c
// Allocating enough space for each thread
num_threads = omp_get_max_threads();
omp_set_num_threads(num_threads);
Ptr_Glob_Arr = malloc(sizeof(GLOB_STRUCT) * num_threads);
```

## 初始化和访问全局变量

每个 OpenMP 线程中都必须初始化全局变量的每个副本（参见以下高亮代码）。在源代码中引用全局变量的每个位置，都会添加一个新的间接层级，以便每个线程可以访问变量的自己的副本。使用 omp_get_thread_num() 函数获取当前线程的索引。

```c
#pragma omp parallel private (id)
{
    // set pointer to current globals
    id = omp_get_thread_num();

    Ptr_Glob_Arr[id].Next_Ptr_Glob = (Rec_Pointer) malloc (sizeof (Rec_Type));
    Ptr_Glob_Arr[id].Ptr_Glob = (Rec_Pointer) malloc (sizeof (Rec_Type));

#pragma omp barrier

#pragma omp for private(Run_Index) firstprivate(Str_1_Loc,Number_Of_Runs)
    lastprivate(Int_1_Loc,Int_2_Loc,Int_3_Loc,Ch_Index,Enum_Loc,Str_1_Loc,Str_2_Loc)
    for (Run_Index = 1; Run_Index <= Number_Of_Runs; ++Run_Index)
    {
        // other code here
    }
    .
    .
    .
} // end parallel region
```

## 结果

新构建的应用程序运行效果比第一次尝试的应用程序好得多，并且具有良好的可扩展性。这种方法的最大缺点是修改文件所花费的时间。图 16-10 显示了在支持 24 个核心的工作站上运行测试的结果。

![](img/6cf231bd95f5ddb5207149d4a602ff55_510_0.png)

图 16-10：复制变量版本的性能

图 16-11 显示了 Amplifier XE 的摘要页面。同时运行的线程数量是理想的，大多数时间有 20 到 24 个线程同时运行，平均并发量略低于 18。

![](img/6cf231bd95f5ddb5207149d4a602ff55_511_0.png)

图 16-11：复制变量版本的并发量

## 是否成功？

是的，也不是！复制共享变量效果很好，与尝试 1 相比有巨大的改进。但是，从编辑角度来看，不仅基准测试的几乎每个函数都必须修改，几乎每一行也都必须修改。（稍微有点夸张，但感觉就是这样。）编辑任务感觉比尝试 1 要繁重得多。

这种方法似乎比第一次尝试更有帮助，但编辑工作量相当大。在下一次并行化尝试中，基准测试将转换为 C++，然后封装到 C++ 类中。

> **活动 16-3：使用 OpenMP 和复制变量**
> 
> 在此活动中，您将执行系统范围的分析，以查看程序在您的机器上运行得如何。您可以在 Linux 或 Windows 上运行此活动。
> 
> - 1. 导航到 16-3-OMP-DUP 文件夹：
>   cd 16-3-OMP-DUP
> 
> - 2. 重复活动 16-1 的步骤 2 到 6。

## 并行化 C++ 版本

原始基准测试使用 C 文件编写；将文件重命名为带有 C++ 扩展名将使尝试其他线程模型以及利用一些 C++ 特定功能（例如类和自动变量）变得更加容易。

在修改旧代码时，如果只需将文件扩展名更改为 .cpp 就好了。对于一些旧代码，这是可能的；不幸的是，Dhrystone 基准测试并非如此简单。该基准测试使用旧式 K&R 编程，带有其过时的调用约定，



lack of function prototypes, and missing return types in the function definitions. All of these problems have to be fixed before the code can be successfully compiled.

In the next two parallelization attempts, the C++ version of the benchmark is used, first using OpenMP and then using Cilk Plus.

## ACTIVITY 16-4：构建 DHRYSTONE 的 C++ 版本

In this activity you perform a system-wide analysis to see how well the programs are running on your machine. You can run this activity on Linux or Windows.

- 1. Navigate to the 16-4-CPPFILES folder:
  cd 16-4-CPPFILES

- 2. Repeat steps 2 to 6 of Activity 16-1.

### 尝试三：将应用程序封装在 C++ 类中

Moving to C++ means that it becomes relatively easy to wrap the whole Dhrystone application in a single class and then instantiate multiple instances of the class in its own thread. By doing this, fewer code changes should be needed. The steps are as follows (see Figure 16-12):

- 1. A class is declared in dhrry_1.cpp that encapsulates the complete source code.

- 2. dhrry_2.cpp is incorporated into dhrry_1.cpp by way of an #include statement.

- 3. A new file, driver.cpp, is written that pulls in dhrry_1.cpp via an #include statement.

- 4. Within an OpenMP for loop, multiple instances of the new class are created. The loop is designed to iterate the same amount of times as the number of threads available.

- 5. The dhrystone::main() method is called with each iteration of the loop.

![](img/6cf231bd95f5ddb5207149d4a602ff55_512_0.png)

图 16-12 封装应用程序的步骤

Using the #include statement to pull in the different source files is quite a nice trick, but it has one negative side effect for the benchmark. If you remember, the Dhrystone benchmark is intentionally split across two files so that inter-module access can be tested. The build instructions that come with Dhrystone say that the compiler must not do any cross-file inlining. By using the #include statements, all such inter-module access is removed, thus breaking one of the design goals of the benchmark.

### 调度并行运行

In good parallel programming, you should not be asking how many threads you have; good parallel programs should be agnostic about the number of threads available. The following code iterates through each loop, with each loop running on a separate thread. The number of iterations can be overridden by a command-line parameter, read from argv[3]. The schedule(static,1) clause instructs the OpenMP run time to schedule each loop to a separate thread.

```cpp
int main(int argc, char * argv[])
{
    int NumCalls = omp_get_max_threads();
    int NumDhrystoneLoops = 1000001;
    bool bSilent = false;
    .
    .
    .
    if (argc == 4)
    {
        NumCalls = atoi(argv[3]);
        double start = wtime();
    }
    #pragma omp parallel for schedule(static,1)
    for (int i = 1; i <= NumCalls; i++)
    {
        int num = NumDhrystoneLoops / NumCalls;
        if (i == NumCalls)
            num += NumDhrystoneLoops % NumCalls;
        dhrystone MyTest;
        printf("running with %d\n", num);
        MyTest.main(num, bSilent);
    }
    double stop = wtime();
    printf("%4.4f Elapsed Secs\n", stop - start);
}
```

The number of Dhrystone loops each parallel test does is calculated by dividing the number of Dhrystone tests stored in NumDhrystoneLoops by the number of iterations that will be performed.

### 静默输出

One of the consequences of wrapping the whole of the original main() function in a new class is that the code to print out the results is also run multiple times. To minimize the clutter on the output, an extra Boolean flag is added to the code to control whether the results are printed to the screen:

```cpp
class
{
    void main (int num, _itt_event & Event, bool bSilent)
    {
        .
        .
        .
        // compiler will not optimize this away, because it cannot know at compiler time
        // what the value of bSilent will be.
        if (!bSilent)
        {
            printf("etc\n");
        }
        .
        .
    }
}
```

If you remember, one of the reasons for having the output printed to the screen is to stop any optimizing compiler from removing what it considers to be unused code. Without the `printf`s, the compiler will see that some of the results of the benchmark are not used and optimize away most of the code. By using a Boolean variable that is initialized at run time using a `scanf`, the compiler will not strip away most of the code, because it cannot know at compile time whether or not the `printf`s are being used.

### 结果

Figure 16-13 shows the results running with different threads on a 24-core machine. There is still a measure of scalability, but the performance is poorer than the previous attempt. The spike at 16 threads is probably an anomaly. Running the tests several times gave results that varied by more than 20 percent.

![](img/6cf231bd95f5ddb5207149d4a602ff55_514_0.png)

图 16-13：封装应用程序的结果

Figure 16-14 is a timeline view of the application. If you look at the thread concurrency bar (the one next to the bottom bar), you will notice that concurrency is not uniform. In the first and last quarters of the time period, concurrency is low. It looks like many of the threads do not start straight-away or finish together.

![](img/6cf231bd95f5ddb5207149d4a602ff55_515_0.png)

图 16-14：封装应用程序的时间线视图

### 它成功了吗？

Well, sort of. The application displayed scalability, but the rate of change is much poorer than the previous attempt. And the editing effort required was moderate and required less effort than the previous two attempts.

Some more work needs to be done on this project. If the threading can be tuned so that it has a much punchier start and finish, the performance would improve.

## ACTIVITY 16-5：将应用程序封装在 C++ 类中

In this activity you perform a system-wide analysis to see how well the programs are running on your machine. You can run this activity on Linux or Windows.

- 1. Navigate to the 16-5-WRAPEVERYTHING folder:
  cd 16-5-WRAPEVERYTHING

- 2. Repeat steps 2 to 6 of Activity 16-1.

### 尝试四：使用 Cilk Plus 持有器

One of the main concerns when adding a new feature to a piece of code is the amount of time it takes and the extent of the code changes. The less code has to be changed, the less likely the risk of introducing errors.

The Cilk Plus parallelization of the Dhrystone benchmark is a good example of where the simplicity of Cilk Plus can be combined with the powerfulness of the C++ language (such as templates and overloading) to add parallelism to legacy code with very few changes required in the original code.

The steps to introduce Cilk Plus holders into the benchmark are as follows (see Figure 16-15):

- 1. The main loop is parallelized using the keyword cilk_for.

- 2. A set of wrapper classes is written that act as the interface between a cilk::holder and the shared variables.

- 3. Each shared variable is declared to be one of the new myholder wrappers.

![](img/6cf231bd95f5ddb5207149d4a602ff55_516_0.png)

图 16-15：将 Cilk Plus 持有器引入应用程序的步骤

### 开发包装器

In the three previous examples of parallelizing the benchmark, the shared variables were either reduced in scope, their access locked, or the variables duplicated. For the purpose of the benchmark, duplicating the variables is a legitimate approach and has proved to be the best performing solution.

### Cilk Plus 超对象

Cilk Plus's hyperobjects are designed to help fix data race problems associated with shared variables. In the case of the Dhrystone benchmark, the cilk::holder objects can be used to provide local variables for each worker (that is, each thread). Holders are discussed in Chapter 6, “To Parallelize.”

Listing 16-1 shows how a wrapper can be placed around a cilk::holder object to provide almost transparent local storage. It is transparent in the sense that very little of the legacy code needs to be changed to use the wrapper class.

Without these wrappers, every access to the global variables would have to be modified to call the function operator. As you can see, however, the use of the function operator is hidden in the overloaded operators of the class myholder. For example, operator-> calls the m_holder() function operator in the implementation code.





## LISTING 16-1：Cilk Plus holder 的包装器代码

```
#include <cilk/holder.h>
#include "dryr.h"
template <typename T>
class my_holder
{
private:
    cilk::holder<T> m_holder;
public:
    T & operator--() { return m_holder(); }
    my_holder<T> & operator=(const T &rhs) { m_holder() = rhs; return *this; }
    my_holder<T>& operator+=(const T &rhs) { m_holder() += rhs; return *this; }
    T * operator->() { return &m_holder(); }
    operator T () { return m_holder(); }
    void operator **() { m_holder() **; }
};
```

在基准代码中，唯一需要做的更改是更改共享变量的声明。例如，在以下代码片段中，原始全局变量被同名的 holder 包装器所替换：

```
#if 0
    // original globals
    Rec_Pointer
    Int
    Bool
    Count
#else
    my_holder<Rec_Pointer>
    my_holder<Int>
    my_holder<Bool>
    my_holder<Count>
#endif
    Ptr_Glob, Next_Ptr_Glob;
    Int_Glob;
    Bool_Glob;
    Ch1_Glob, Ch2_Glob;
    Int_Loc;
    // ...
    Ptr_Glob, Next_Ptr_Glob;
    Int_Glob;
    Bool_Glob;
    Ch1_Glob, Ch2_Glob;
```

数组需要稍微复杂一些的处理，因为在 C/C++ 中无法返回数组。cilk::holder 类的一些派生类期望返回对象，因此数组需要被封装。

清单 16-2 展示了如何处理一维数组。对于二维数组也需要构建类似的 holder（请参阅示例项目中的 holder.h）。

## LISTING 16-2：数组 holder

```
template <typename T, int SZ>
struct CArrayOneDimension
{
    T Data[SZ];
};

template <typename T, int S2>
class array_holder
{
private:
    cilk::holder<CArrayOneDimension<T, S2>> m_holder;
public:
    operator T* () { return m_holder().Data(); }
};
```

清单 16-3 显示了原始全局变量 Arr_1_Glob 的声明，下方是新的 holder 版本：

## LISTING 16-3：二维数组 holder

![](img/6cf231bd95f5ddb5207149d4a602ff55_518_0.png)

// int Arr_1_Glob [50];
array_holder<int, 50> Arr_1_Glob;
template <typename T, int S21, int S22>
struct CArrayTwoDimension
{
    T Data[S21][S22];
};
template <typename T, int S21, int S22>
class array_2_holder
{
private:
    cilk::holder<CArrayTwoDimension<T, S21, S22>> m_holder;
public:
    operator Arr_2_Dim &() { return m_holder().Data(); }
    T* operator[](const T x) { return m_holder().Data[x]; }
};

## 初始化全局变量

全局变量的原始初始化代码位于主 for 循环之外。为了使初始化按线程基础进行，该代码被移至新的并行循环内部（请参阅以下代码片段）。在循环外引入了一个新的 holder 变量 my_holder<bool> bInitialized。在实例化时，该变量的所有不同工作线程视图将自动初始化为 false。当每个新的 Cilk Plus 工作线程第一次进入循环时，它会看到 bInitialized 为 false，因此执行初始化代码。在同一工作线程的后续循环迭代中，初始化代码不会运行，因为其对 bInitialized 的视图已被设置为 true。

在同一代码片段中，可以看到局部变量已从 main() 函数顶部移至 cilk_for 循环内部。这产生了预期的效果，使变量成为线程特定的。

```
my_holder<bool> bInitialized;
cilk_for(int Run_Index = 1; Run_Index < Number_OfRuns+1; ++Run_Index)
{
    // locals moved from beginning of main
    One_Fifty Int_1_Loc;
    REG One_Fifty Int_2_Loc;
    //... etc
    // move initialization into loop
    if(!bInitialized)
    {
        Next_Ptr_Glob = (Rec_Pointer) malloc (sizeof (Rec_Type));
        Ptr_Glob = (Rec_Pointer) malloc (sizeof (Rec_Type));
        // ... etc
        bInitialized = true;
    }
    // ... rest of for loop
}
```

## 结果

图 16-16 显示了 Cilk Plus 版本的结果。性能下降，因为线程数与所用工作站上可用的核心数相同。

![](img/6cf231bd95f5ddb5207149d4a602ff55_519_0.png)

图 16-16：使用 Cilk Plus 的性能

## 它成功了吗？

用一个词来说，是的（好吧，几乎是的）。性能仍然不如串行版本，但编程是可扩展的，变化率适中；对原始源文件的编辑工作量很小；并且共享变量引用保持完全不变（您只更改变量的声明）这一事实使该解决方案极具吸引力。

## 活动 16-6：使用 Cilk Plus 包装器

在此活动中，您将执行系统范围的分析，以查看程序在您的机器上运行得如何。您可以在 Linux 或 Windows 上运行此活动。

- 1. 导航到 16-6-CILKHOLDER 文件夹：
  - cd 16-6-CILKHOLDER

- 2. 重复活动 16-1 的步骤 2 至 6。

## 结果概览

对不同并行化工作结果的主要关注点是性能和编辑工作量。理想情况下，应该在不完全重写原始源代码的情况下实现性能改进。

## 性能

您可以使用两个指标——加速比和可扩展性——来衡量应用程序的性能。加速比指标以每秒执行的 Dhrystone 数量表示。可扩展性可以通过绘制线程数增加时速度提升的图表来观察。

图 16-17 显示了基准程序主 for 循环中每秒执行了多少个 Dhrystone；数值越大，性能越好。您可以看到以下内容：

![](img/6cf231bd95f5ddb5207149d4a602ff55_520_0.png)

图 16-17：并行化基准的 Dhrystone 结果

- 串行版本（图表中的顶部线）运行得比任何并行版本都好。其根本原因是 Dhrystone 测试中执行的工作不足，加上过度使用共享变量。

- 性能最好的并行版本是使用 Cilk Plus holders 的版本。

- > 两个最具可扩展性的解决方案是 Cilk Plus holders 和 OpenMP 复制变量。

- > 使用同步的 OpenMP 版本不可扩展且性能糟糕。

## 编辑工作量

此练习的目标之一是将代码更改降至最低。基准程序相当小，因此总的编码工作量也很小。表 16-4 显示了添加并行性时更改的单词数量。由于主要衡量标准应为原始代码被更改的程度，因此新添加的文件未包含在 Changes 列中。

| 构建 | 单词数 | 更改数 | 新文件 |
|---|---|---|---|
| ORG | 48000 | 0 | 0 |
| HOLDER* | 49334 | 105 | 149 |
| WRAPEVERYTHING* | 4979 | 112 | 159 |
| OMP | 4894 | 114 | 0 |
| CPP | 4871 | 171 | 0 |
| OMP-DUP | 4938 | 302 | 0 |

*与 CPP 文件相比

您可以看到以下内容：

- > 如果忽略将基准转换为 C++ 文件的工作量，HOLDER 项目是对原始旧版代码更改最少的解决方案。

- > OMP-DUP 的更改数量最多。

- > 如果考虑将项目转换为 C++ 的成本，则需要更改最少的项目是 WRAPEVERYTHING 和 OMP。

## 总结

为旧版代码添加并行性并不容易；事实上，您在本案例研究中看到的示例表明这有多么困难。在工作负载充足的情况下，应该可以逐步并行化您的旧代码，使用 Amplifier XE 和 Inspector XE 等工具来帮助验证并行性是否正确且最佳。Cilk Plus holders 作为一种处理全局变量的有趣方式脱颖而出，无需对原始源代码进行太多更改。

下一章的案例研究将向您展示如何使用 Intel Parallel Advisor XE 并行化查找重复代码块的程序。





# INDEX

### 符号和数字
- -?, SSA 注入, 146
- * (星号), reduction(), 105
- \ (反斜杠), 续行标记, 76
- = (等号), 赋值运算符, 122
- - (减号)
  - 调用链, 282
  - reduction(), 105
- + (加号)
  - 调用链, 282
  - reduction(), 105
- 第 2 代 Intel Core
  - 架构, 10
- 128 位 SSE 变量, 380–381

### A
- a, wait(), 200
- 抽象, 11
- 高能物理加速
  - 实验, 421
- addAcc, 400–401
- addps, 98
- addssq, 351
- addss, 98
- AddY(), 89, 111
- addy.c, 89, 128
- 高级矢量扩展 (AVX), 10
  - 自动矢量化, 97
  - Intel, 120
- Sandy Bridge 笔记本电脑, 97
- 加速比, 99
- Advisor, 27–31
  - 注释, 279, 286–290
  - 替换, 304–307
- C/C++, 277
- 正确性, 278–279, 295–304
  - 设计, 277–308
  - 缺点, 278–279
  - 文档, 280
  - 错误, 217
  - 锁注释, 287–288
  - 映射, 305–307
- NQueens 示例程序, 280–281
- ROI, 278
- 串行代码, 278
- 站点注释, 286–287
- 适用性, 279, 290–295
- 摘要报告, 304–305
- 调查, 282–285
- 工作流, 279–280
- aligned_space, 39
- always_assert(), 169
- AMD, 99
- 阿姆达尔定律, 20–21, 282
- Amplifier XE, 8, 19, 26, 45–48, 251–271
  - 算法分析, 261–264
  - 分析类型, 364
  - 带宽, 364
  - 带宽分解, 364
  - 基线, 252–255
  - 缓存未命中, 359–360
  - 调用栈, 174
  - CLI, 253–255, 369–370
  - 编译器, 361–363, 386
  - 并发分析, 71–73, 251–252, 414–415, 438–440
  - 热点, 270
  - CPI, 341–345, 353–354
  - CPU, 355–357
  - CPU 使用率, 255–256
  - 自定义设计, 364
  - 周期和微操作, 364
  - 数据收集, 468, 474
  - 基于事件的分析, 341–374
  - 帧率分析, 368–369
  - 前端调查, 364
  - 常规探索分析, 352–357, 364
  - 硬件, 358–363
  - 健康度, 342–345
  - 热点, 254, 256–258
  - 热点分析, 171–177, 345–352, 400, 467
  - __it_pause(), 366–368
  - 锁和等待分析, 46–48, 251, 268–269, 474–475
  - 循环, 172–174
  - 循环分析器, 172
  - 内存访问, 364
  - n-body 模拟, 400
  - OpenMP, 76–77, 270–271
  - 数量级问题, 398
  - 预定义分析类型, 364
  - 结果选项卡, 346–347
  - 源代码, 173
  - SSE, 360–361
  - 数独, 394–396
  - 线程并发, 255–256
  - 时间轴, 258–261
  - 视图, 268, 349–350, 364–365
- APIs, 366–369
  - for, 468
  - 时间戳, 468–469
- 分析类型, 218–219. 另请参阅 特定分析类型
  - 自定义, 218, 245–247
  - 预定义, Amplifier XE, 364
- ANNOTATE_LOCK_ACQUIRE(), 288
- ANNOTATE_LOCK_RELEASE(), 288
- ANNOTATE_SITE_BEGIN(), 286
- ANNOTATE_SITE_END(), 286
- ANNOTATE_TASK_BEGIN(), 286
- ANNOTATE_TASK_END(), 286
- 注释, 29
  - Advisor, 279, 286–290
  - 锁, 287–288
  - 替换, 304–307
  - C/C++ 编译器, 289
  - Composer XE, 30–31
  - NQueens, 290
  - 注释向导, 289
- 匿名函数。另请参阅 Lambda 函数
- 类 ANSI C 代码, 183
- 防病毒软件, 252
- AOS。另请参阅 结构体数组
- APIs, Amplifier XE, 366–369
  - for, 468
  - 时间戳, 468–469
- ApplyAccelerationAndAdvancedBodies, 401
- ArBB。另请参阅 数组构建块
- arbb::bind(...), 430
- ArBB_track_fit(), 441
- /arch, 99–100
- /arch32, 92
- /arch:SSE4.1, 100
- argv[3], 480
- 算术溢出, 131
- Arr_2_Glob, 465
- 数组构建块 (ArBB), 11, 427–429
  - for, 432
  - 绑定, 450–452
  - classes.h, 449–450
- 并发分析, 438–440
- 正确性, 435
- 收敛矩阵, 452
- 卡尔曼滤波器, 432
- 内核, 452–460
- 轻量级热点分析, 437
- 可扩展性, 435–438
- 串行代码, 435
- 加速比, 435–438
- TBB, 439
- 轨迹拟合, 425, 430–440, 444–460
- 数组表示法, Cilk Plus, 33, 36
  - 元素函数, 123
  - 关键字, 13–15
  - 矢量化, 121–124
- 结构体数组 (AOS), 102, 431
- 赋值运算符, 122
- 原子, 125
- 原子, 39
- 原子操作, 236–237
- 自动并行。另请参阅 引导
  - 自动并行化
  - C/C++ 编译器, 32
  - 编程指南, 168
  - /guide, 181
  - /parallel, 181
  - 报告, 91
- 自动并行化器
  - 热点, 156
  - 热点分析, 165–171
  - OpenMP, 165
  - 分析, 165–168
- 自动矢量化, 87
- AVX, 97
  - 编译器, 99, 103–107
  - 增强, 99–100
  - 错误消息, 101
  - 失败, 101–103
  - GAP, 116–118
  - 指南, 98–99
  - IPO, 109–111
  - 循环代码, 97
  - MMX, 97
  - 多线程, 118–120
  - 优化代码, 116–118
  - 数据组织, 102–103
  - 处理器特定优化, 96–107
  - /Qx, 99
  - 报告, 91, 100–101
  - SIMD, 97
  - 加速比, 99
  - SSE, 32, 96, 97, 99
  - 开启, 99
- 平均并发, 253
- AVX。另请参阅 高级矢量扩展

### B
- 后端, 355–356
- 后端受限流水线插槽, 358
- 后端受限执行, 357
- 带宽, Amplifier XE, 364, 407
- 带宽分解, Amplifier XE, 364
- Barnes-Hut 算法, 403
- 屏障, IDB, 333
- 巴里昂, 419
- 基线, Amplifier XE, 252–255
- .bash_profile, 158
- 基础线性代数子程序 (BLAS), 44
- Begin_Time, 465
- 基准测试, 467
- 基准测试, 92
- 绑定, ArBB, 450–452
- BinNum, SSE 内置函数, 380–381
- BinRow, SSE 内置函数, 381
- BIOS, Turbo Boost 技术, 93
- BLAS。另请参阅 基础线性代数子程序
- 体, 401
- BODYMAX, 401
- Bool_Glob, 465
- 自底向上选项卡, 用户模式热点, 347–348
- 边界违规, SSA, 131
- 缓冲区溢出, 51, 131
- 构建规范, SSA, 145–149
- Build_serial, 312
- Build_with_cilk, 312
- Build_with_openmp, 312–313
- Build_with_tbb, 312

### C
- 另请参阅 C/C++
- Dhrystone 基准测试, 472–478
- 全局变量, 476–478
- 热点, 350–351
- 旧版代码, 472–478
- 共享变量, 472–475

### C++
- 另请参阅 C/C++
- Cilk Plus, 482–487
- 类, 479–482
- 编译器, OpenMP, 73
- Dhrystone 基准测试, 478–487
- 异常, 元素函数, 123
- 旧版代码, 478–487
- SIMD, 121
- SSA, 132
- TBB, 10, 38, 182
- C 程序设计语言 (Kernighan 和 Ritchie), 464
- C 运行时库, 17
- C99, 104
- 缓存, 18
- 缓存未命中, 359–360
- 调用
  - ArBB, 429
  - 内核, 449–450, 452–453
- 调用链, 282
- 调用栈, Amplifier XE, 174
- 带循环的调用栈, 284
- 两个源代码片段的调用栈, 297
- 调用序列, n-body 模拟, 410
- 取消主导执行, 357
- 候选并行区域, 283
- capture_mode, 183
- 类别, SSA, 138
- CBM。另请参阅 压缩巴里昂物质
- C/C++, 182
  - Advisor, 277
  - ArBB, 428
  - Cilk Plus, 10, 121–122
  - cilk_for, 185
  - 编译器, 31–37
    - 注释, 289
    - 优化代码, 87–130
  - Composer XE, 26
  - Parallel Studio XE, 27
  - SSA, 51
  - SSE 内置函数, 380
- Cilk Plus
  - for, 67, 185–186
  - reduction, 190
  - 注释, 305–307
  - 数组表示法
    - 元素函数, 123
    - 矩阵乘法, 123–124
    - 矢量化, 121–124
  - 赋值运算符, 122
  - C++, 482–487
  - C/C++, 121–122, 182
  - 编译器, 32, 33–37
  - 并发分析, 71–73
  - 数据竞争, 233–236
  - Dhrystone 基准测试, 482–487
  - 元素函数, 123
  - 四步方法, 54–73
  - 全局变量, 485–486
  - 持有者, 数据竞争, 234–236
  - 超对象, 483–485
  - IDB, 333–334
  - Intel, 10
  - ISAT, 271
  - 关键字, 数组表示法, 13–15
  - 旧版代码, 482–487
  - 链表, 209
  - n-body 模拟, 399, 410
  - 嵌套 for 循环, 189
  - PDE, 43
  - 递归函数, 199
  - 归约器, 33, 35, 68–70, 122–123, 190
    - 编译错误, 57
    - 数据竞争, 234
    - 部分, 195–196
    - 串行程序
      - 分析, 60–62
      - 调试, 63–71
      - 错误, 63–71
      - 实现, 62–63
      - 调优, 71–73
    - 共享变量, 67–68
    - SSA, 51, 132
    - Tachyon, 312
    - TBB, 11–12, 38
    - while, 191–192
    - 包装器, 483–486
- Cilk 线程栈, 333
- cilk_for, 11, 14, 34, 185–186, 238
  - for, 63, 410
- cilk_grainsize, 186
- cilk::holder, 236
  - 包装器, 483
- CILK_NWORKERS, 34
- cilk::reducer_opadd, 234, 413–414
- cilk_spawn, 34–35, 236
  - 元素函数, 123
  - 递归函数, 199
  - 部分, 195–196
  - while, 191–192
- cilk_sync, 34, 236
- 类, C++, 479–482
- classes.h, 441, 447
  - ArBB, 449–450
- class.h, 421
- clean, 467
- CLI。另请参阅 命令行界面
- 时钟速度
  - CPU, 3–4, 5
  - Turbo Boost 技术, 92
- cdqe, 351
- CERN 对撞机。另请参阅 轨迹拟合
- Ch_1_Glob, 465
- Ch_2_Glob, 465
- chapter4.h, 89, 128–129
- 校验和, 68, 74, 89
- 校验和, 59
- 块大小, 78, 79





## C

- 时钟周期，342
- CnC。参见并发集合
- 共享数组 Fortran，11
- 集合，ArbB，428
- 碰撞，高能物理实验，421
- combined_track_fit，441
- 命令行界面 (CLI)
  - Amplifier XE，253–255，369–370
  - 基线，253–255
  - 通信
    - 数据通信，正确性，299–300
    - IPC，23
- 比较总时间，294
- 编译错误，Cilk Plus 归约，57
- 编译器，59
  - Amplifier XE，361–363，386
  - 自动向量化，99，103–107
  - C++，OpenMP，73
  - C/C++，31–37
    - 注释，289
    - 优化代码，87–130
  - Dhrystone 基准测试，465
  - 函数调用，164–165
  - 热点分析，158–165
  - intel_noopt.exe，93
  - JIT，427，429
  - Lambda 函数，184
  - 循环分析器，156
  - N 体模拟，399
  - PGO，113–114
  - -qno-alias-args，118
  - 报告，91
  - restrict，103–104，118
  - SIMD，97
  - SSE，92，380
- 数独，386
- compilervars.sh，93
- Composer XE 注释，30–31
- C/C++，26
- 压缩巴里昂物质 (CBM)，419–461
- 并发性，467，469
- 并发性分析 Amplifier XE，46，47，71–73，251–252，414–415，438–440
  - 热点，270
  - ArBB，438–440
  - Cilk Plus，71–73
  - N 体模拟，415
  - OpenMP，76–80
- 并发集合 (CnC)，11
- concurrent_bounded_queue，39
- concurrent_hash_map，39
- concurrent_queue，39
- concurrent_unordered_map，39
- concurrent_vector，39
- 配置分析类型，245
- 已确认，SSA 问题状态，137，141，142
- 一致性，基线，252
- const long int VERYBIG 100000，57
- 常量，自动并行化，168
- 继续，35
- 继续标记，76
- 控制，33
- Core 2 笔记本电脑，90
  - IPO，109
  - 优化代码，常规选项，94
  - PGO，114
  - /QxAVX，100
- core_2_duo_sse4_1，125
- core_2_duo_sse3，125
- core_2nd_gen_avx，124
- core_aes_pclmulqdq，124
- core_it_sse2_42，124
- 纠错分析，30
  - Advisor，278–279，295–304
    - ArBB，435
    - 数据收集，302
    - 数据通信，299–300
    - 死锁，300
    - 调试，296
    - 局限性，301–302
    - 锁注释，287
    - 锁，300–301
    - 锁集，303
    - 内存，298–299
    - 建模，303
    - N 皇后，304
    - 问题，298–301
    - 参考文献，303
    - 串行代码，302
    - 数独生成器，392–393
    - 任务执行树，302
    - 轨道拟合，435
  - 正确性报告，303
    - N 皇后，296–297
  - 正确性源窗口，297–298
- 协方差矩阵，ArBB，452
- CPI。参见每指令周期数
- CPU
  - addAcc()，400
  - Amplifier XE，355–357
    - 后端，355–356
    - 后端受限执行，357
    - 取消主导执行，357
    - 时钟频率，3–4，5
    - 调度，119
    - 执行行为，356–357
    - 前端，355–356
    - 前端受限执行，356–357
    - 优化代码，124–125
  - 功率密度，3–4
  - 退役主导执行，356
  - SIMD，380
  - Turbo Boost Technology，92
- 按利用率划分的 CPU 时间，71–72
- CPU 时间.等待时间，254
- CPU 使用率，78
  - Amplifier XE，255–256
    - 时间轴，259
    - 轨道拟合，439
- CPUID，124–125
- 临界区
  - 热点，260–261
  - OpenMP，数据竞争，236
- 自定义分析类型，218，245–247
- 自定义设计，Amplifier XE，364
- 周期和微操作，Amplifier XE，364，407
- 每指令周期数 (CPI)，341
  - Amplifier XE，341–345，353–354
  - 硬件，358

## D

- 数据采集，高能物理实验，421
- 数据收集
  - Amplifier XE，468，474
  - 正确性，302
  - 限制，175
  - 适用性，294
- 数据通信，正确性，299–300
- 数据并行，11，283，286
  - ArBB，428
- 数据竞争，15
  - ArBB，427
  - Cilk Plus，233–236
  - 检测，225–233
  - 修复，233–238，323–331
  - IDB，311–331
    - 修复，325
  - Inspector XE，49，64，66，67，225–233，467
  - Linux，227，323
    - 修复，325
  - mbox，329–331
  - N 体模拟，412–414
  - OpenMP，236–237
    - 修复，324–325
    - 并行区域，324
  - PDE，412–413
    - 修复，324–325
  - #pragma omp atomic，261
  - SSA，227
  - 抑制过滤器，228–233，319–323
  - TBB，237–238
  - 多线程，220
  - Windows，227，322–233
    - 修复，324–325
- 死锁，220–221
- 调试，227，309
- 数据转换后备缓冲区 (DTLB)，359
- 数据级并行，9–10
- 数据竞争，467
- 死代码，SSA，132
- 死锁，16
  - ArBB，427
  - 正确性，300
  - 数据竞争，220–221
  - 调试，309
  - 检测，221–225
  - Inspector XE，49，64，221–225
- 死锁，239
- 调试，309–339。另参见 Intel 调试器；并行调试器扩展
  - Cilk Plus 串行程序，63–71
  - 正确性，296
  - 数据竞争，227，309
  - 死锁，309
  - 过滤器，332–333
  - /Qd，91
  - OpenMP 串行程序，75–76
  - Parallel Studio XE，310
  - printf()，8
  - 运行时，333–339
  - 串行代码，311，315–316
  - Visual Studio，PDE，43
  - 工作流，310–311
- __declspec(align)，106
- __declspec，124
- __declspec(vector)，13，123
- default.sup，228
- #define LAST，255
- #defines，399
- 去交错，433
- Delete()，134
- 依赖关系
  - 自动并行化，168
  - 循环，110–111
  - 向量，101
- 检测死锁分析，221–225
- 检测死锁和数据竞争分析，225–233
- 检测泄漏，238
- 检测内存问题，238
- 检测，高能物理实验，421
- 确定性竞争，15–16
- dhry_1.c，476
- dhry_1.cpp，479
- dhry_2.c，464
- dhry.h，476
- dhry_1.c，464
- dhry_1.cpp，479
- Dhrystone 基准测试
  - C，472–478
  - C++，478–487
  - Cilk Plus，482–487
  - 全局变量，464–465，476–478
  - 旧版代码，464–465
  - Makefile，466
  - 串行代码，471–472
  - 共享变量，464–465，472–475
- dhrystone : main()，479
- Dhrystones_Per_Second，465
- Dir()，134
- 反汇编源代码视图，48
- 分布式并行，9
- 除以零，131
- _dl_relocate_object，347
- 文档，Advisor，280
- 领域特定库，11
- draw_task，313
  - 串行，320
- driver.cpp，441，447–448
- dhr_1.cpp，479
- fitTracks，442
- DTLB。参见数据转换后备缓冲区
- 持续时间估计，174
- DWORD，56
- .dyn，114
- /qprof-use，32
- 动态分配内存，131

## E

- 教育，8
- ef_add，13–14
- 已用时间，253
- 元素函数，Cilk Plus，33，36，123
- 启用并行调试检查，317
- 启用任务分块，292
- End_Time，465
- EnterCriticalSection，16
- eog，158
- 错误，15–19，217–250
  - Advisor，217
  - 自动向量化，101
  - Cilk Plus 串行程序，63–71
  - 编译错误，Cilk Plus 归约，57
  - Inspector XE，49–51
  - 内存
    - Inspector XE，49–50，238–245
    - 类型，239–240
  - 内存错误分析，218
    - 自定义分析类型，246
  - N 体模拟，412–414
  - PDE，217
  - SSA，134，217
  - 多线程，Inspector XE，49–50，66
  - 线程错误分析，218，219–221
    - 自定义分析类型，246–247
- 基于事件的采样，46
- 执行行为，356–357
- Exit()，133

## F

- 抗质子和离子研究设施
  - (FAIR)，420
- 假阳性，135–136
- 伪共享，18–19
- 快速傅里叶变换 (FFT)，41–42
  - MKL，44
- File.cpp，385
- 过滤器
  - 正确性报告，296
  - 调试，332–333
  - 焦点，325–328
  - 卡尔曼滤波器，445
    - ArBB，432
  - fitTracks，441
  - for，454
  - 高能物理实验，421，425–427
  - 抑制过滤器，数据竞争，228–233，319–323
  - 过滤器步骤，卡尔曼滤波器，426
- filter::serial_in_order，ntoken，207
- firstprivate，325
  - local_mbox，327
  - 多线程，383
- fitTracks
  - driver.cpp，442
  - 卡尔曼滤波器，441
  - main()，442
- fitTracksArBB，main，445
- fitTracksArBBEntry，448
- fit_util.h，441
- 已修复，SSA 问题状态，141，142
- 浮点性能，32
- flow_control fc，207
- 焦点代码位置，65
- 焦点过滤器，325–328
- foo，302
- for，185–188
  - Amplifier XE APIs，468
  - ArBB，432
  - Cilk Plus，67，185–186
    - cilk_for，63，410
  - 死锁，220
  - 热点分析，254
  - 卡尔曼滤波器，454
  - lastprivate，473
  - main()，464
  - 嵌套循环，188–189
  - OpenMP，187–188
  - 归约，190
- #pragma omp for，476
- #pragma omp parallel，472
- 归约，189–191
- 调度，187
- 加速比，19
- TBB，188
  - 归约，191
- __forceinline，171
- for_each，184
- 分叉-合并并行，286
- for-loop，169
- Fortran
  - Parallel Studio XE，27
  - SSA，51，132
- 帧率分析，Amplifier XE，368–369
- free，13
- 前端调查，Amplifier XE，364
- 前端，355–356
- 前端受限执行，356–357
- 函数，193–197
  - 元素，Cilk Plus，33，36，123
  - Lambda，183–184
    - 编译器，184
    - TBB，183
  - 递归，198–201
    - Cilk Plus，199
    - OpenMP，200
    - 串行代码，198–199
    - TBB，200–201
  - TBB，197
- 函数调用
  - 自动并行化，168
  - 编译器，164–165
- 函数调用点和循环，283
- 函数对象。参见 Lambda 函数

## G

- GAP。参见导引式自动并行化
- GCC。参见 GNU 编译器套件
- GDI。参见 图形设备接口





- 常规探索分析
- Amplifier XE, 352–357, 364, 407
- n-对象模拟, 407–409
- 常规选项，优化后的代码, 93–96
- 常规并行性, 11
- 生成器
  - OpenMP, 382–383
  - Sudoku, 379–380
  - 优化, 384–396
- Generator.cpp, 385
- 泛型, 125
- Geo.dat, 441
- GetLine, 201–202
- GetPrimes, 266–267, 270
- get_value(), 234
- 归约器, 35
- 全局优化, 31
- 全局变量
  - C, 476–478
  - Cilk Plus, 485–486
  - Dhrystone 基准测试, 464–465, 476–478
  - 旧版代码, 476–478
  - OpenMP, 477
  - 包装器, 483
- GNU 编译器套件 (GCC), 25, 26, 399
- GNU 通用公共许可证 (GPL), 38
- gNumPrimes, 265
- goto, 123, 186
- GPL。另请参见 GNU 通用公共许可证
- gProgress, 260
- 图形设备接口 (GDI), 49, 239
- gthumb, 158
- 引导式自动并行化 (GAP), 32
  - 自动向量化, 116–118
  - 报告, 91
- Gustavson 的观察, 20–21
- gwenview, 158

## H

- 硬实时, 22–23
- 硬件
  - Amplifier XE, 358–363
  - CPI, 358
- HashAdvance, 410
- Hash.cpp, 410
- 哈希八叉树, 405–407
- HASHTABLE, 405
- 运行状况, Amplifier XE, 342–345
- 堆, 18
- 高能物理实验, 420–427
  - 加速, 421
  - 碰撞, 421
  - 数据采集, 421
  - 检测, 421
  - 卡尔曼滤波器, 421, 425–427
  - 串行代码, 422
  - 轨迹重建阶段, 421–427
  - 轨迹查找, 421, 423–425
  - 轨迹拟合, 421, 425–427, 430–440
  - 顶点重建, 421
- 高级构造, 11
- 高级优化 (HLO), 95
- 高性能计算 (HPC), 11
- 高性能优化 (HPO), 95
- 命中, 421
- hitsX, 451
- hitsY, 451
- HLO。另请参见 高级优化
- hlo, 95
- 持有者, Cilk Plus, 数据竞争, 234–236
- 热点, 467, 469
- 热点, 155。另请参见 用户模式
- 热点
- 热点
  - Amplifier XE, 254, 256–258
  - 并发分析, 270
  - 自动并行化器, 156
- 热点 (续)
  - C, 350-351
  - 临界区, 260-261
  - printf, 261
  - PrintProgress, 256-257
  - Sudoku
    - 生成器, 391
    - 求解器, 388-389
- 热点分析。另请参见 轻量级热点分析
  - Amplifier XE, 46, 60-61, 171-177, 345-352, 400, 467
  - 自动并行化器, 165-171
  - 编译器, 158-165
  - 内联, 160
  - IPO, 160
  - 循环, 156
  - 八叉树, 405
- HPC。另请参见 高性能计算
- HPO。另请参见 高性能优化
- hpo, 95
- 超对象, 483-485
- 超线程, 5
  - 基准线, 252
  - 基准测试, 92
  - 禁用, 92
- 虚拟化监控程序, 虚拟化, 9
- ia32, 93
- id, 133
- IDB。另请参见 Intel 调试器
- idb openmp-serialization on, 316
- idb set cilk-serialization on, 316
- idb sharing on, 317
- if, 135
- *.inc, 471
- 偶发共享, 298
- #include, 63, 74, 480
  - dhry_1.cpp, 479
  - Makefile, 466
  - SSA, 137
  - #include <cilk/cilk.h>, 410
  - #include <mmsystem.h>, 57
  - #include <stdio.h>, 56
  - #include <windows.h>, 56
- 独立更新, 299
- init(), 422
- 初始近似步骤, 卡尔曼滤波器, 426
- 注入, SSA, 146-147
- 内联, 171
- __inline, 171
- __inline__, 171
- 内联, 160, 162, 171
- inpxe-runs, 146
- Inspector XE, 8, 26, 48-51
  - 自定义分析类型, 245-247
  - 数据竞争, 64, 66, 67, 225-233, 467
  - 死锁, 64, 221-225
  - 内存错误, 238-245
  - SSA, 131-132
  - 状态信息, 137
  - 线程错误, 66
  - 线程错误分析, 219
  - XML, 136
- inspxe, 136
- inspxe-gui, 138
- inspxe-inject, 146-149
- 指令级并行性, 9
- 指令退役, 342
- 集成性能原语 (IPP), 11, 31, 40-43, 181
- Intel。另请参见 特定主题
  - AVX, 120
  - Cilk Plus, 10
  - 领域特定库, 11
  - MIC, 6
  - 多路径自动向量化, 119
  - Parallel Studio XE, 6
  - 研发, 11
  - 标准, 11
  - 万亿次研究芯片, 5–6
- Intel 编译器。另请参见 编译器
- Intel 调试器 (IDB), 43, 310, 317
  - 屏障, 333
  - Cilk Plus, 333–334
  - 数据竞争, 311–331
  - 修复, 325
  - 焦点过滤器, 329
  - Linux, 26, 31, 316
  - 锁, 333
  - OpenMP, 333–339
  - 串行代码, 315–316
  - 生成树, 333, 336–339
  - 任务, 333
  - 并行区域, 334–335
  - 任务等待, 333
  - 团队, 333
  - 窗口, 333–334
- Intel 软件自动调优工具 (ISAT), 251, 271–272
- INTEL_LOOP_PROF_XML_DUMP, 159
- intel_noopt.exe, 93
- Intel_SSA, 138
- 意图, 33
- 交错, 433
- InterlockedIncrement, 11
- 过程间优化 (IPO), 31, 87, 108–112
  - 自动并行化, 168
  - 自动向量化, 109–111
  - 热点分析, 160
  - /Qipo-, 160
- 进程间通信 (IPC), 23
- 星际介质 (ISM), 397, 398
- IntervalZero, 23
- Int_Glob, 466
- 内置函数, SSE, 380–382, 390
- 无效释放, 239
- 无效内存访问, 239
- 无效部分内存访问, 239
- 无效用户, SSA, 134–135
- 已调查, SSA 问题状态, 141–142
- I/O
  - 锁和等待分析, 46
  - 虚拟化, 9
- IPC。另请参见 进程间通信
- IPO。另请参见 过程间优化
- ipo_inlnl, 95
- IPP。另请参见 集成性能原语
- ippAC, 40
- ippCC, 40
- ippCH, 40
- ippCP, 40
- ippCV, 40
- ippDC, 40
- ippDL, 40
- ippGE, 40
- ippIJ, 41
- ippJP, 41
- ippMX, 41
- ippRR, 41
- ippSC, 41
- ippSP, 41
- ippSR, 41
- ippVC, 41
- ippVM, 41
- irfanview.com, 157
- ISAT。另请参见 Intel 软件自动调优工具
- ISM。另请参见 星际介质
- ison, 325
- 迭代, 209–211
- __itt_pause(), 366–368
- ittnotify.h, 176
- ITT_PAUSE, 366
- __itt_pause(), 175–176
- ITT_RESUME, 366
- __itt_resume(), 175–176

## J

- jnle, 351
- 即时编译 (JIT), 427, 429

## K

- 卡尔曼滤波器, 445
  - for, 454
  - ArBB, 432
  - fitTracks, 441
  - 高能物理实验, 421, 425–427
- __kcilkrt(), 186
- 内核
  - ArBB, 452–460
  - 调用, 449–450, 452–453
  - 资源泄漏, 239
  - 轨迹拟合, 449–450
- Kernighan, Brian, 464
- 关键字, Cilk Plus, 33–34
  - 数组表示法, 13–15
- K&R C 代码, 464

## L

- L1 缓存, 18
- L2 缓存, 18
- Lambda 函数, 183–184
  - 编译器, 184
  - TBB, 183
- LAPACK。另请参见 线性代数扩展包
- 带开销的大工作量, 21
- 最后一级缓存, 18
- lastprivate, 169, 473, 476
- 启动应用程序, 346
- LeaveCriticalSection, 16
- 旧版代码, 7, 463–488
  - C, 472–478
  - C++, 478–487
  - Cilk Plus, 482–487
  - Dhrystone 基准测试, 464–487
  - 全局变量, 476–478
  - 共享变量, 472–475
- liba, 137
- libittnotify.lib, 176
- 轻量级热点分析, 346–352
  - ArBB, 437
  - n-对象模拟, 407–409
  - 轨迹拟合, 437
- linear(), 105
- 线性代数扩展包 (LAPACK), 44
- LineIn, 203, 205, 207
- LineOut, 203, 205, 207
- 链表, 208–211
  - Cilk Plus, 209
  - OpenMP, 210
  - 并行迭代, 209–211
  - 串行迭代, 209
  - TBB, 210
- Linux
  - Amplifier XE 基准线, 255
  - 编译器, 363
  - 数据竞争, 227, 323
  - 修复, 325
  - Dhrystone 基准测试, 471
  - 焦点过滤器, 329
  - GCC, 26
  - 常规探索分析, 354
  - IDB, 26, 31, 310, 316
  - ISAT, 271
  - 循环交换, 362
  - Makefile, 92
  - n-体模拟, 399
    - 热点分析, 402–403
  - 选项映射, 155–156
    - /Oy-, 155–156
  - PGO, 114
  - PPM, 158
  - SSE 加速, 363
  - Tachyon, 313, 316
- LLC 未命中, 358
- 负载均衡, 17
  - cilk_for, 186
  - n-体模拟, 414–415
  - OpenMP, 79–84, 382
- 局部树, 410
- local_mbox, 327
- 定位内存问题, 239, 240
- 锁
  - 注释, Advisor, 287–288
  - 正确性, 300–301
  - IDB, 333
  - OpenMP, 数据竞争, 236
  - 适用性报告, 292
  - TBB, 238
- 锁和等待分析, 46–48, 251, 268–269, 474–475
- 锁集, 303
- longjmp, 123
- 循环, 185–193。另请参见 for; while
  - Amplifier XE, 172–174
  - 自动向量化, 98–99
  - 控制变量
    - cilk_for, 186
    - OpenMP, 188
  - 计数器, 98, 474
  - 元素函数, 123
  - 热点分析, 156
  - OpenMP, 382, 473
    - 交换, 360–363
  - work.c, 110
- 循环并行性。另请参见 数据并行性
- 循环分析器
  - Amplifier XE, 172
  - 编译器, 156
  - 内联, 162
- 循环时间, 284
- 循环行程数, 98
- LOOPCOUNT, 471
- 循环依赖性, 110–111
- LoopOne(), 366
- loopprofileviewer, 159, 164
- LoopTwo(), 366
- 循环密集型代码, 97
- 低循环行程数, 101
- 低级构造, 11

## M

- main, 62, 429, 445
  - main(), 89, 480
  - for, 464
  - fitTracks(), 442
  - g, a wait(), 200
  - n-体模拟, 399
  - OpenMP, 200
  - 压缩 SSE 指令, 361
- main.c, 152–153
- main.c(28) : error #12329, 134
- main.c(38) : error #12305, 134
- main.c(59) : error #12305, 134





- Main.cpp，385
- main.cpp，157, 399, 441, 446-447
- mainCRTStartup，71, 73, 77
- main.h，399
- MainMenu()，133, 134
- 可维护性，8
- make clean，467, 471
- Makefile，89, 129-130, 153, 399
  - include，466
  - 旧版代码，466
- Linux，92
- n-body 模拟
  - 哈希八叉树，405
  - 八叉树，405
- malloc，13
- init()，422
- 内存，17-18
  - 错误，239
  - 串行代码，445
- mandelbrot.cpp，157
- mandelbrot.h，157
- 手动 CPU 调度，124-125
- 多核集成架构 (MIC)，6
- 多核心计算，4-6, 8
- 映射，Advisor，305-307
- 数学内核库 (MKL)，11, 31, 44-45, 181
- 矩阵乘法，123-124
- 所有站点的最大程序收益，291
- 最大站点收益，291
- MAXKEYS，405
- mbox，329-331
- memcpy，49, 239
- 内存
  - ArBB，428
  - 正确性，298-299
  - 错误，17-19
  - Inspector XE，49-50, 238-245
  - 类型，239-240
  - 增长，239
  - 泄漏，17, 238, 239
  - Inspector XE，50
  - SSA，131
  - OpenMP，476
  - SoA，433
  - 虚拟化，9
- 内存访问，Amplifier XE，364, 407
- 内存错误分析，218, 246
- 内存重用：观察，296, 297
- 消息传递接口 (MPI)，9, 11, 410
- 指标跟踪，145-151
- m_holder()，483
- -mia32，92
- MIC。参见 Many Integrated Core Architecture
- 微秒，465
- Microsoft 编译器，58-59
- m_index，433
- 最小解，379
- 减一加二算法，380
- 减二加一算法，380, 390-391
- 镜像空间，433
- 分配/释放不匹配，239
- 缺失分配，239
- MKL。参见 Math Kernel Library
- _mn_hadd，361
- _mn_malloc()，106
- MMX。参见 Multi Media eXtensions
- 模型参数，291
- 模型估计，适用性报告，291
- 建模
  - 正确性，303
  - 适用性，295

## N

- Moore, Gordon E.，5
- 摩尔定律，5
- movsdq，351
- MPI。参见 Message Passing Interface
- mulsd，360
- mulsdq，351
- 多核计算，4–6
- 多媒体扩展指令集 (MMX)，97
- 多路自动向量化，118–120
- multwo，123
- 互斥量，39
- 互斥量，237–238
- m_value，433
- myholder，236, 483

- n-body 模拟，399–400
  - 调用序列，410
  - 并发分析，415
  - 数据竞争，412–414
  - 错误，412–414
  - 哈希八叉树，405–407
  - 热点分析，400–403
  - Linux，热点分析，402–403
  - 负载均衡，414–415
  - 八叉树，403–405
  - PDE，412–413
  - Windows，热点分析，402–403
- n-bodies.cpp，399
- n-bodies.h，399
- 嵌套循环，188–189
- 嵌套并行，283, 287
- 新建，SSA 问题状态，141

- NewIdx，388
- Next_Ptr_Glob，465
- make benchmark，468, 471
- <no target>，467
- [no]assert，105
- NODE，403
- NodeIdx，387
- NODES，403

- 非 Intel 处理器
  - AMD，99
  - 多路向量化，119
- 非标准循环不是向量化候选项，101
- 非单位步长，102
- 不是问题，SSA 问题状态，137, 141, 142
- 不是内层循环，101
- 未修复，SSA 问题状态，141
- 未调查，SSA 问题状态，141–142

- NotePad，133
- nowait，192, 205
- NQueens
  - Advisor，280–281
  - 注释，290, 307
  - 正确性分析，304
  - 正确性报告，296–297
  - 适用性分析，295
  - 适用性报告，291–292
  - 摘要报告，305
  - 调查报告，282–283
- nrOfSolutions，299
- ntoken，207
- NULL，239
- NumInColumn，388
- NumInRow，388

## O

- /o1，93–94, 168
- /o2，91–94, 108–109
- /o3，93–94
- /Ob1，171, 174
- /obo，171
- /od，91–92
- 对象声明，132
- 八叉树，403–405
- OCTREE，405
- octree.cpp，399
- octree.h，399
- 自动并行化，168
- 调试，91
- 离线数据分析，421
- omp_single，383
- OMP 工作线程 3，77
- omp_get_max_threads()，476
- omp_get_nested()，189
- OMP_NESTED，189
- OMP_NUM_THREADS=1，225
- OMP_NUM_THREADS，187–188
- omp_set_nested(expression)，189
- omp_set_num_threads()，187–188, 476
- 开放多处理 (OpenMP)，11, 37–38
  - for，187–188
  - reduction，190
  - Amplifier XE，76–77, 270–271
  - 原子操作，数据竞争，236–237
  - 自动并行化器，165
  - C++ 编译器，73
  - C/C++，182
  - 编译器，32
  - 并发分析，76–80
  - 临界区，数据竞争，236
  - 数据竞争，236–237
    - 修复，324–325
  - for 循环，169
  - 四步法，73–84
  - 生成器，382–383
  - 全局变量，477
  - IDB，333–339
  - ISAT，271
  - 链表，210
  - 负载均衡，79–84, 382
  - 锁，数据竞争，236
  - 循环，382, 473
  - 循环控制变量，188
  - main()，200
  - 内存，476
  - n-body 模拟，410
  - 嵌套 for 循环，189
  - PDE，43
  - 流水线，205–206
  - #pragma omp critical，11
  - 递归函数，200
  - reduction 子句，76, 105, 190
    - 数据竞争，237
  - sections，196–197
    - 死锁，220
  - 串行程序
    - 分析，74
    - 调试，75–76
    - 实现，74–75
    - 调优，76–84
    - 共享变量，75–76
  - SSA，51, 132
  - Sudoku，382
    - 生成器，391–392
  - Tachyon，312, 314–315
  - 任务，382
  - 线程化，182
  - while，192–193

- oper，105
- operator->，483
- 运算符
  - ArBB，428
  - 赋值，122
  - 优化报告，32, 91
  - /Qopt-report，95–96
- 优化后的代码
  - 自动向量化，116–118
  - C/C++ 编译器，87–130
  - CPU，124–125
  - 禁用，91–93
  - 示例应用程序，89–90
    - 自动向量化，106–107
    - Cilk Plus 数组表示法，123–124
    - 常规选项，94, 96
    - IPO，108–109, 111–112
    - PGO，114–116
    - 未优化版本，92–93
  - 常规选项，93–96
  - IPO，108–112
  - PGO，112–116
  - 处理器特定优化，96–107
  - 生成，87–130
  - 七个步骤，90–125
  - 源代码，125–130
- 选项映射，155–156
- -opt-report-phase=pgo，114
- -opts，156
- 量级问题，398
- 超频，4
- 溢出
  - 算术，131
  - 缓冲区，51, 131
- 开销，20, 21
- 性能分析，163–165
- 适用性报告，291

- 同步，17
- 线程化，17
- /Ox，93–94
- /Oy-，155–156

## P

- 压缩指令
  - SIMD，124
  - SSE，98, 360–361
- Parallel Advisor。参见 Advisor
- 并行选择，适用性报告，292–293, 295
- 并行调试环境，317
- 并行调试器扩展 (PDE)，8, 26, 31, 43, 310
  - 数据竞争，412–413
  - 修复，324–325
  - 错误，217
  - 焦点过滤器，328
  - n-body 模拟，412–413
  - Tachyon，312, 316
- Parallel Inspector XE。参见 Inspector XE
- 并行迭代，209–211
- 并行开销，20
- 并行区域
  - 数据竞争，324
  - IDB 任务，334–335
- Parallel Studio XE，181
  - ./bash_profile，158
  - C/C++，27
  - 调试，310
  - 错误，217–250
  - Fortran，27
  - n-body 模拟，400
  - 未优化版本，92
- parallel_do，39
  - Work()，193

- parallel_for，38, 39–40, 188
- parallel_for_each，39
- parallel_invoke，39, 197, 237
- parallel_kf，445
- parallel_KF_cpp，432
- parallel_pipeline，39, 206–208
- ParallelPrime.cpp，255, 264, 270
- parallel_reduce，38, 191
- parallel_scan，38
- parallel_sort，39
- PARDISO，44
- PASSWORD，134
- 密码，SSA，134–135
- Pause API，175–176
- 暂停时间，347
- PDE。参见 Parallel Debugger Extension
- pentium_4，125
- pentium_4_sse3，125
- pentium_iii，125
- pentium_m，125
- 性能分析器
  - n-body 模拟，400
  - Sudoku，382
- PGO。参见 profile-guided optimization
- pgo，95
- 流水线，201–208
  - OpenMP，205–206
  - 阶段，201
  - 串行代码，203–205
  - TBB，206–208
  - 线程化，202
- 指针
  - ArBB，428
  - 自动并行化，168
  - 全局变量，476
  - 高能物理实验，421–422
  - SoA，433
  - SSA，131

- POSIX，181
- 功率密度，3–4
- PPM，157, 158
- ppm.cpp，157
- pPuzzle，387
- pragma，OpenMP，37
- #pragma omp，325
- #pragma omp atomic，260, 261
- #pragma omp critical，236–237
- qNumPrimes，265
- gProgress，260
- OpenMP，11
- #pragma omp for，187–188, 205, 476
- #pragma omp for schedule()，187
- #pragma omp parallel，38, 187–188, 192, 313, 472
- #pragma omp single，38
- #pragma omp task，38, 192
- #pragma parallel，168, 169–170
- #pragma parallel for，266
- #pragma simd，104–105
- #pragma vector aligned，105–106
- #pragma vector always，101, 104
- #pragma vector unaligned，105–106
- 预定义分析类型，Amplifier XE，364
- 预测步骤，卡尔曼滤波器，426
- Print.cpp，385
- print.cpp，399
- printf，8, 101, 481
  - 热点，261
- PrintProgress，262
  - 归约器，35
- print.h，399
- PrintProgress
  - 热点，256–257
  - ParallelPrime.cpp，264
  - printf，262





- 隐私
  - Inspector XE, 49
  - 线程, 220
- 私有, 476
  - 共享变量, 75-76, 473
  - 线程, 383
- private()
- #pragma parallel, 169
- #pragma simd, 104-105
- 问题状态, SSA, 140-142
- 问题和消息, 296
- 过程噪声步, 卡尔曼滤波器, 426
- 处理器特定优化, 96-107
- -prof-gen, 114
- -prof-gen=srcpos, 114
- 配置文件系统, 344, 346
- 配置文件引导优化 (PGO), 31-33, 87, 112-116
  - 编译器, 113-114
- /Qopt-report-phase, 95
- 分析, 156. 另见 循环分析器
  - 自动并行化器, 165-168
  - 带编译器的热点分析, 158-165
  - 开销, 163-165
- -prof-use, 114
- 项目属性, 抑制筛选器, 230
- 原星云, 398
- Ptr_Glob, 465
- Ptr_Glob_Arr, 476
- PutLine, 201-202
- GAP, 116-117
- /Qvec-report, 116
- /qguide=n, 116
- /qipo, 109-110, 165, 168
- /qipo-, 160
- /qipo=, 108
- -Qno-alias-args, 118
- /Qopenmp, 37
- /Qopt-report, 91, 95-96
- /Qopt-report-phase, 95
- /Qopt-report-phase:pgo, 114, 115
- Qpar-adjust-stack, 168
- Qpar-affinity, 168
- Qparallel, 168
- /Qparallel, 165, 181
- Qparallel-source-info, 168
- Qpar-num-threads, 168
- Qpar-report, 168
- /Qpar-report, 91, 165
- Qpar-runtime-control, 168
- Qpar-schedule, 168
- Qpar-threshold, 168
- /Qprof-gen, 114
- /Qprof-gen=srcpos, 114
- /Qprofile-functions, 159, 160
- /Qprofile-loops, 159
- /Qprofile-loops=:arg>, 160
- /Qprofile-loops-report=:arg>, 160
- /Qprof-use, 32, 114
- Qsort, 287
- /Qstd.c99, 104
- 夸克, 419
- queueing_mutex, 238
- queueing_rw_mutex, 238
- 优化快速参考指南, 90, 109
- /Qvec-report, 91, 100-101, 116
- /Qvec-report3, 110
- /Qved, 99

## Q

- QA 环境, 149-151
- /Qax, 119
- /Qdiag-enable:thread, 464
- /Qguide, 91
  - 自动并行, 181
- /Qx
  - AMD, 99
  - 自动向量化, 99
  - 非 Intel 处理器, 100
- /QxAVX, 100

## R

- 范围, ArBB, 428
- 光线追踪。参见 Tachyon
- ReadFiles.cpp, 441, 447
- readInput, 441
- 真实共享, 19
- 实时系统, 22-24
- 递归回溯算法, 386-387
- 递归分解, 283-285
- 递归函数, 198-201
  - Cilk Plus, 199
  - OpenMP, 200
  - 串行代码, 198-199
  - TBB, 200-201
- 减少锁竞争, 292-293
- 减少锁开销, 291
- 减少站点开销, 291
- 减少任务开销, 291
- 归约器
  - Cilk Plus, 33, 35, 68-70, 122-123, 190
  - 编译错误, 57
  - 数据竞争, 234
  - 视图, 234
  - reducer_basic_string, 36
  - reducer_list_append, 36
  - reducer_list_prepend, 36
  - reducer_max, 36
  - reducer_max_index, 36
  - reducer_min, 36
  - reducer_min_index, 36
  - reducer_opadd, 35, 36
  - reducer_ostream, 36
- 归约, for, 189-191
- reduction (), 105
- 归约子句, OpenMP, 76, 105, 190
  - 数据竞争, 237
- 归约变量, 68
- 冗余子句, 379
- 冗余代码, SSA, 132
- 引用, 正确性, 303
- 回归, SSA 问题状态, 142
- 回归测试, 149-152
- 相关代码位置, 65
- 关系图, 297
- relatively_global, 302
- render_one_pixel, 320
- 报告
  - 自动并行, 91
  - 自动向量化, 91, 100-101
  - 编译器, 91
  - GAP, 91
- 研究与开发, 11
- restrict, 103-104, 118
- 结果选项卡, Amplifier XE, 346-347
- __resume_(), 366-368
- 请求 API, 175-176
- 退役主导执行, 356
- 投资回报率 (ROI), 9
  - Advisor, 278
  - 摘要报告, 305
- ReturnToMain(), 134
- Ritchie, Dennis, 464
- ROI. 参见 投资回报率
- RTX, 23
- runSerialBodies, 401
- 运行时
  - C 运行时库, 17
  - 调试, 333-339
  - 线程, 258

## S

- SafeAdd(), 220
- Sandy Bridge 笔记本电脑, 90
  - AVX, 97
  - /Od 和 /O2, 92
- 可扩展性, 19-22
  - ArBB, 435-438
  - 最大站点收益, 291
  - 轨道拟合, 435-438
- 可扩展 LAPACK (ScaLAPACK), 44
- scalable_allocator, 39
- scalable_malloc, 13, 18
- ScaLAPACK. 参见 可扩展 LAPACK
- 标量指令, SSE, 98, 360
- scanf(), 133
- 调度, 80
  - for, 187
  - GetPrimes, 266-267, 270
  - #pragma parallel for, 266
- schedule(static, 1), 480
- scoped_timer, 446
- 第 2 代 Intel Core 架构, 10
- _sec_reduce_add, 122
- _sec_reduce_all_nonzero, 122
- _sec_reduce_all_zero, 122
- _sec_reduce_any_nonzero, 122
- _sec_reduce_max, 122
- _sec_reduce_max_ind, 122
- _sec_reduce_min, 122
- _sec_reduce_min_ind, 122
- _sec_reduce_mul, 122
- 分段, 193-197
  - Cilk Plus, 195-196
  - 分段, OpenMP, 196-197, 220
- 安全。另见 静态安全分析
  - 威胁, 131
- 自身时间, 163, 282
- 串行
  - draw_task, 320
  - #pragma omp, 325
- 串行代码, 7
  - Advisor, 278
  - ArBB, 435
  - 正确性, 302
  - 调试, 311, 315-316
  - Dhystone 基准测试, 471-472
  - 高能物理实验, 422
  - IDB, 315-316
  - malloc, 445
  - 流水线, 203-205
  - 递归函数, 198-199
  - 分段, 194-195
  - 轨道拟合, 435, 441-443
- 串行迭代, 链表, 209
- 串行程序
  - Cilk Plus, 55-73
    - 分析, 60-62
    - 调试, 63-71
    - 实现, 62-63
  - OpenMP
    - 分析, 74
    - 调试, 75-76
    - 实现, 74-75
    - 调优, 76-84
- serial_KF_cpp, 432, 441, 445
- serial_track_fit, 441
- Series1()
  - 循环, 111
  - /Qipo, 110
- series1(), 89
- series.c, 89, 128
- setjmp, 123
- setQueen(), 280-281
- 共享变量
  - C, 472-475
  - Cilk Plus, 67-68
  - Dhrystone 基准测试, 464-465, 472-475
  - 旧版代码, 472-475
  - OpenMP, 75-76
  - 私有, 75-76, 473
- SIMD. 参见 单指令流多数据流
- SIMD pragma, Cilk Plus, 33, 36
- 模拟内核, 295
- 模拟。另见 n-bodies 模拟
  - 恒星形成, 397-398
- 同时多线程, 314
- 单入口单出口循环, 98
- 单指令流多数据流 (SIMD), 9-10, 97. 另见 流式 SIMD 扩展指令集
  - ArBB, 427
  - C++, 121
  - CPU, 380
  - 压缩指令, 124
  - 时间线, 97
  - 向量化, 425
- 单程序多数据 (SPMD), 11
- 站点注释, Advisor, 286-287
- 带开销的小工作, 21
- SNB
  - IPO, 109
  - 优化代码, 常规选项, 94
  - PGO, 114
- SOA. 参见 数组结构
- 软实时, 22-23
- Solve, 388
- solve(), 280-281
- 求解器, 数独, 379-380, 386-390
- 源代码, 211-214
  - Amplifier XE, 173
  - ISAT, 271
  - 优化代码, 125-130
  - 安全威胁, 131
  - SSA, 131-132, 152-153
  - 编写, 131-154
- 空格, 184
- 生成树, 333, 336-339
- 加速比, 19-22, 194, 282
  - ArBB, 435-438
  - 自动向量化, 99
  - SSE, 363
- 适用性报告, 291
  - 轨道拟合, 435-438
- 自旋时间, 474-475
- spin_mutex, 238, 305
- 自旋线程, 269
- spin_rw_mutex, 238
- SPMD. 参见 单程序多数据
- SqRoot, 201-202
- sqrt(), 203
- SSA. 参见 静态安全分析
- SSE. 参见 流式 SIMD 扩展指令集
- SSEHasNumber, 390
- 标准模板库 (STL), 184, 185
- 标准, 11
- 恒星形成, 397-398
- 状态, SSA, 138
- 状态信息, Inspector XE, 137
- 语句无法向量化, 101
- 静态安全分析 (SSA), 32, 51-52
  - 基础, 134-145
  - 构建规范, 145-149
  - 执行, 136-145
  - 数据竞争, 227
  - 启用, 137
  - 错误, 134, 217
  - 误报, 135-136
  - 包含, 137
  - 注入, 146-147
  - Inspector XE, 131-132
  - 无效用户, 134-135
  - 指标跟踪, 145-151
  - 密码, 134-135
  - 问题状态, 140-142
  - QA 环境, 149-151
  - 回归测试, 149-152
  - 结果, 138-140
    - 目录结构, 147
  - 源代码, 131-132, 152-153
  - Visual Studio, 142-145
  - 工作流, 136
- StationsArBB, 431, 449-450, 451
- Step, 410
- STL. 参见 标准模板库
- 流式 SIMD 扩展指令集 (SSE), 9-10, 97
  - Amplifier XE, 360-361
  - 自动向量化, 32, 96, 99
  - 编译器, 92
  - 内置函数, 数独, 380-382, 390
  - 多路径自动向量化, 119
  - 压缩指令, 98, 360-361
  - PDE, 43
  - 标量指令, 98, 360
  - 加速比, 99, 363
  - 数独, 377
  - 步长值, 102-103
- 结构体
  - 元素函数, 123
  - 内存错误, 240
- struct_globals, 476
- 数组结构 (SOA), 102, 431, 433-434
- 下标过于复杂, 101
- 数独, 377-396
  - Amplifier XE, 394-396
  - BinNum, 380-381
  - 挑战, 378-379
  - 编译器, 386
  - 生成器, 379-380
  - 正确性, 392-393
  - 热点, 391
  - 减二加一算法, 390-391
  - OpenMP, 391-392
  - 优化, 384-396
    - 高层设计, 379-380
    - 减一加二算法, 380
    - 减二加一算法, 380
    - OpenMP, 382
    - 性能分析器, 382
  - 求解器, 379-380, 386-390
    - 热点, 388-389
  - SSE, 377
    - 内置函数, 380-382, 390
  - Visual Studio, 385
- 适用性分析, 279, 290-295
  - 数据收集, 294
  - 建模, 295
  - NQueens, 295
  - 任务执行树, 294
  - 时间戳, 294
- 适用性报告, 29-30, 291-294
  - NQueens, 291-292
  - 并行选择, 292-293, 295
- 求和, 68
  - 归约子句, 76
- 摘要报告, Advisor, 304-305





sum_of_differences, 429

sumx, 67

sumy++, 111

sumy--, 111

suppression filters, data races, 228–233, 319–323

Survey analysis, 282–285

Survey Report, 282–283

Survey Source window, 284

switch, 101, 123

### synchronization
- overhead, 17
- primitives, ARBB, 428

### SystemMenu(), 133, 134

### system_table, 134, 135

## T

### Tachyon ray-tracing application, 311–331
- Linux, 313, 316
- OpenMP, 314–315
- PDE, 316
- Windows, 312, 316

### Tachyon_common, 312

### Target CPU Number, 291, 295

### tasks
- IDB, 333
- parallel regions, 334–335
- OpenMP, 382
- TBB, 38
- threading, 183
- task chunking, 292
- task execution tree
  - Correctness, 302
  - Suitability, 294
- task parallelism, 9, 283
- Qsort, 287

### task scheduler, 295

### task_group, 200

### Taskwaits, 333

### TBB. See Threading Building Blocks

### tbb_allocator, 39

### tbb::atomic, 238

### tbb::concurrent_queue, 237

### tbb::mutex, 238

### Tbbf, 452

### Teams, IDB, 333

### temp, 298–299

### templates
- STL, 184, 185
- TBB, 38–39
- wrappers, 236

### Teraflop Research Chip, Intel, 5–6

### test.c, 152

### This program was not built to run on the processor in your system, 97

### Thread Concurrency, 78
- Amplifier XE, 255–256
- Histogram, 81–82
- timeline, 259

### track-fitting, 439

### Thread Data Sharing Events, 320, 325, 327
- filters, 332

### threading
- chunk size, 78, 79
- data races, 220
- errors, Inspector XE, 49–50, 66
- firstprivate, 383
- Hyper-Threading, 5
  - baselines, 252
  - benchmarking, 92
  - disabling, 92
  - information, 219–220
- IPP, 42–43
- OpenMP, 182
- overhead, 17
- pipelines, 202
- privacy, 220
- runtime, 258
- Simultaneous Multi Threading, 314
- spinning threads, 269
- tasks, 183
- views, 69

### Threading Building Blocks (TBB), 10, 31, 38–40, 181
- for, 188
- reduction, 191
- annotations, 305–307
- ArBB, 439
- C++, 182
- Cilk Plus, 11–12
- data races, 237–238
- functions, 197
- ISAT, 271
- lambda functions, 183
- linked lists, 210
- locks, 238
- mutexes, 237–238
- n-bodies simulation, 410
- nested for loops, 189
- parallel_invoke, 197
- parallel_pipeline, 206–208
- parallel_reduce, 191
- pipelines, 206–208
- recursive functions, 200–201
- spin_mutex, 305
- Tachyon, 312
- templates, 38–39
- while, 193, 237

### Threading Error analysis, 218, 219–221
- custom analysis types, 246–247

### Threading Model, 295

### thread-level parallelism, 9

### thread-safe, 42

### MKL, 44

### timeGetTime(), 56, 57, 441

### timeline, Amplifier XE, 258–261

### timestamps
- Amplifier XE APIs, 468–469
- Suitability, 294

### tools, 7–8

### Top-down Tree tab, User Mode Hotspots, 348–349

### Total, 59, 68, 74, 89

### total, 68

### reduction clause, 76

### Total Time, 284, 294

### track-finding, 421, 423–425

### track-fitting, 419–461
- ArBB, 430–440, 444–460
- Correctness, 435
- CPU Usage, 439
- high-energy physics experiment, 421, 425–427, 430–440
- kernel, 449–450
- Lightweight Hotspots analysis, 437
- scalability, 435–438
- serial code, 435, 441–443
- speedup, 435–438
- Thread Concurrency, 439
- TracksArBB, 449–450

### binding, 451

### Tracks.dat, 441

### TREE, 403

### trees
- hashed octree, 405–407
- local, 410
- octree, n-bodies simulation, 403–405
- Spawn Tree, 333, 336–339

### trees (continued)
- task execution tree
  - Correctness, 302
  - Suitability, 294
- Top-down Tree tab, User Mode Hotspots, 348–349

### TRUE_WIDTH, 403

### true dependence, 300

### Trust Region Solver, 44

### try_pop(), 237

### Turbo Boost Technology, 90
- baselines, 252
- benchmarking, 92
- BIOS, 93
- disabling, 92
- IPO, 109
- optimized code, general options, 94
- PGO, 114

## U

### unchecked input, SSA, 131

### underclocking, 5

### uninitialized memory access, 240

### uninitialized partial memory access, 240

### uninitialized variables and objects, 131

### USE_API, 366

### USE_CILK, 399

### USE_CILK_REDUCER, 414

### User Mode Hotspots, 346–350
- Bottom-up tab, 347–348
- Top-down Tree tab, 348–349
- viewpoints, 349–350

### user_table, 133

### system_table, 135

### User_Time, 465

### usize, 454

## V

### var, 105

### variables
- global
  - C, 476–478
  - Cilk Plus, 485–486
  - Dhrystone benchmark, 464–465, 476–478
  - legacy code, 476–478
  - OpenMP, 477
  - wrappers, 483
- loop control
  - cilk_for, 186
  - OpenMP, 188
  - reduction, Cilk Plus, 68
- shared
  - C, 472–475
  - Cilk Plus, 67–68
  - Dhrystone benchmark, 464–465, 472–475
  - legacy code, 472–475
  - OpenMP, 75–76
  - private, 75–76, 473
  - uninitialized, SSA, 131

### vector dependency, 101

### vectorization. See also auto-vectorization
- alternative means, 120–125
- Cilk Plus array notation, 121–124
- SIMD, 425
- SSE intrinsics, 380
- Vectorization possible but seems inefficient, 101

### vectorlength(), 104

### -verbose, 147

### -version, 146

### vertexing, 421

### VERYBIG, 58, 63, 68

### views
- reducers, 35, 234
- threading, 69

### viewpoints
- Amplifier XE, 268, 349–350, 364–365
- User Mode Hotspots, 349–350

### virtual machine (VM), 428–429

### virtualization, 9

### visibility, 174

### Visual Studio, 26
- compiler, 59
- debugging, PDE, 43
- SSA, 142–145
- Sudo, 385
- unoptimized version, 92

### VM. See virtual machine

### vmlinux, 347

### vt_c, 449, 454

### vt_r, 449, 454

### VTUNEDIR, 471

## W

### Wait Time, 254

### Wait Time by Utilization, 261

### weight, 138

### whatever_udt, 433

### while, 191–193
- Cilk Plus, 191–192
- OpenMP, 192–193
- TBB, 193, 237

### Win32
- EnterCriticalSection, 16
- InterlockedIncrement, 11
- LeaveCriticalSection, 16

### win32, 181

### Windows
- Amplifier XE baseline, 254
- compiler, 363
- data races, 227, 322–323
- fixing, 324–325
- Dhrystone benchmark, 471
- focus filters, 328
- General Exploration analysis, 354
- ISAT, 271
- loop swapping, 363
- n-bodies simulation, hotspot analysis, 402–403
- PGO, 114
- SSE speedup, 363
- Tachyon, 312, 316
- wimm.lib, 57, 64

### Work(), 198
- lambda functions, 200
- parallel_do, 193

### work(), 19, 21–22, 89

### Work with no overhead, 21

### work.c, 127–128
- loops, 110

### workflows
- Advisor, 279–280
- debugging, 310–311
- SSA, 136

### WRAPEVERYTHING, 469–470

### wrappers
- Cilk Plus, 483–486
- cilk::holder, 483
- global variables, 483
- templates, 236

### wtime.c, 89, 128–129, 157

## X

### X2hits, 451

### Xeon workstations, 90
- IPO, 109
- /Od and /O2, 92
- optimized code, general options, 94

### PGO, 114

### x[i], 98

### XML, 136

## Y

### Y2hits, 451

### y[i], 98

## Z

### zero_allocator, 39

### /Zi, 168

## 免费试用 Safari Books Online 15 天 + 最多 12 个月 15% 折扣*

通过此 15 天试用优惠，免费在线阅读本书，以及成千上万的其他书籍。

使用 Safari Books Online，您可以体验来自数十家领先出版商的数千本技术、数字媒体和专业发展书籍及视频的可搜索、无限访问。以一项低廉的月度或年度订阅价格，您将获得：

- 数百个由专家主讲的关于当今热门主题的教学视频。
- 示例代码，帮助加速各种软件项目。
- 包括收藏夹、高亮显示、标签、笔记、混搭等在内的强大组织功能。
- 使用任何带有浏览器的设备进行移动访问。
- 预出版手稿的粗剪版

## 立即开始您的免费试用！

访问 www.safaribooksonline.com/wrox42 开始使用。

## 与 Wrox 联系。

### 参与

通过参与我们的 P2P 论坛 @ p2p.wrox.com 在线发挥积极作用

### 用户组计划

成为会员，享受所有权益

### Wrox Blox

下载简短的信息文章和代码，让您与时俱进，避免麻烦

### Wrox Twitter

在 Twitter 上关注 @wrox，了解 Wrox 世界的最新动态

### 加入社区

在 newsletter.wrox.com 注册我们的免费月度通讯

### Wrox Facebook

加入 Wrox Facebook 页面 facebook.com/wroxpress，获取有关新书和出版物以及即将举行的程序员会议和用户组活动的更新

### Wrox.com

浏览 Wrox 丰富的书名、电子书和博客选择，找到您需要的内容





## 更多来自 Wrox

![](img/6cf231bd95f5ddb5207149d4a602ff55_555_0.png)

### 专业 ASP.NET MVC 3
ISBN: 978-1-118-07658-3

MVC 3.0 是 Microsoft Model-View-Controller 技术的最新更新，使开发人员能够构建动态的、数据驱动的网站。本深入指南逐步演示如何使用 MVC 3.0。由微软顶尖 ASP.NET MVC 专家撰写，这本畅销书的最新版本涵盖了新视图引擎、Razor、NuGet 等新功能和更新功能。本书的实用教程巩固概念，并让您能够创建实际应用程序。主题包括控制器和操作、表单和 HTML 辅助程序、Ajax、单元测试等。

![](img/6cf231bd95f5ddb5207149d4a602ff55_555_1.png)

### 专业 Team Foundation Server 2010
ISBN: 978-0-470-94332-8

Microsoft Visual Studio Team Foundation Server (TFS) 已发展成为 Microsoft 应用程序生命周期管理生产力工具套件中不可或缺的工具，使软件开发团队内部及团队之间能够协作。《专业 Team Foundation Server 2010》由一支经验丰富的 Microsoft 内部人员和 Microsoft MVP 团队撰写，提供了您高效使用 TFS 2010 所需的详尽逐步指导，从而能够更有效地在企业中管理和交付软件产品。

![](img/6cf231bd95f5ddb5207149d4a602ff55_555_2.png)

### 面向 Web 开发者的专业 JavaScript（第 3 版）
ISBN: 978-1-118-02669-4

作为 Web 的关键脚本语言，JavaScript 获得每种现代 Web 浏览器的支持，并允许开发人员创建利用动画 canvas 标签、启用客户端存储和应用程序缓存等功能的客户端脚本。在对 JavaScript 语言进行深入介绍之后，这本畅销书的更新版本深入探讨了如何使用最新的 Web 开发技术进行 JavaScript Web 开发。资深作者和 JavaScript 大师 Nicholas Zakas 展示了 JavaScript 如何与 HTML5 以及其他与 JavaScript 相关的 Web 开发重大进展协同工作。

![](img/6cf231bd95f5ddb5207149d4a602ff55_555_3.png)

### 专业 Android 4 应用开发
ISBN: 978-1-118-10227-5

Android 智能手机和平板电脑日益增长的普及程度为开发人员创造了巨大的机遇。如果您是经验丰富的开发人员，可以立即使用这本关于 Android 4 应用开发的专业指南开始创建强大的移动 Android 应用。本书由 Google 首席 Android 开发者倡导者之一撰写，通过一系列实践项目向您演示 Android SDK 的功能。其中包括 Android 3 和 4 中引入的所有新 API，包括构建平板电脑应用、使用操作栏、Wi-Fi Direct、NFC Beam 等。

