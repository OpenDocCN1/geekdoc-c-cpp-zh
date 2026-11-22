# Objective-C 编程 傻瓜指南







```
NSDictionary* englandDictionary = [app...
if ([[NSFileManager defaultM...
ray alloc]initWithContentsOfFile:balancePath...
ry valueForKey:@"Europe"];
```

![](img/c8314d682c4965b9dbd970a67d5e0ed1_0_0.png)

## 在 Dummies.com® 获取更多并做更多

## 从免费速查表开始

- 速查表包括
  - 清单
  - 图表
  - 常见说明
  - 以及其他好东西！

要访问专门为本书创建的速查表，请访问 www.dummies.com/cheatsheet/objectivecprogramming

## 在 Dummies.com 变聪明

Dummies.com 提供数千个答案，从去除墙纸到使用最新版本的 Windows，让您的生活更轻松。

查看我们的

- 视频
- 图解文章
- 分步说明

此外，每个月您可以通过参加我们的 Dummies.com 抽奖活动赢得有价值的奖品。*

想要每周获取 Dummies 资讯？请在以下方面注册通讯：

- 数码摄影
- Microsoft Windows & Office
- 个人理财与投资
- 健康与养生
- 计算机、iPod 和手机
- eBay
- 互联网
- 食品、家居与园艺

## 在 Dummies.com 了解“如何”

*抽奖活动目前并非在所有国家/地区提供；请访问 Dummies.com 查看官方规则。

![](img/c8314d682c4965b9dbd970a67d5e0ed1_1_0.png)

## 关于作者

尼尔·戈尔德斯坦（Neal Goldstein）是将尖端和前沿技术应用于商业和企业开发的公认领导者。他是最早与 Apple Computer、Lucasfilm 和 Microsoft 等公司的商业开发人员合作，使用基于对象的编程技术开发商业应用程序的技术人员之一。他是将该方法引入企业世界的先驱，为 Liberty Mutual Insurance、USWest（现为 Verizon）、National Car Rental、EDS 和 Continental Airlines 等公司的开发人员展示了面向对象编程如何解决企业范围的问题。他与 Jeff Alger 合著的面向对象开发书籍《为 Macintosh 开发面向对象软件》（Addison Wesley, 1992）向开发人员介绍了场景和模式的概念。他是 Microsoft .NET 框架的早期倡导者，并成功将其引入许多企业，包括 Charles Schwab。他是面向服务架构（SOA）的最早开发者之一，担任 Charles Schwab 高级副总裁兼首席架构师期间，他构建了一个覆盖整个企业（从桌面 PC 到服务器再到复杂的网络大型机）的集成 SOA 解决方案。（因此他持有四项专利。）作为 IBM 最大的客户之一，他向 IBM 人员介绍了企业级 SOA，并鼓励他们朝这个方向发展。

自 2008 年 3 月 iPhone SDK 发布以来，他一直专注于移动应用程序。他在 App Store 中有八款应用程序。这些包括与他在 mobilefortytwo 的合作伙伴开发的一系列旅行照片指南，以及与 John Wiley & Sons 合作开发的数字野外指南系列（http://ip.wileypub.com/DestinationDGPiPhoneApp）。他还有一个名为 Expense Diary 的免费应用程序，允许您通过将其添加到日历来跟踪开支、里程和时间等事项。

他为多家企业制定了移动策略，涵盖从 National Cinemedia 到美国汽车协会（AAA）。他的策略侧重于 Mobile 2.0 —— 在整个企业中整合移动技术，在应用程序生态系统中跨设备和应用程序创建一致的用户体验，并开发既利用又受设备限制的用户体验架构。在过去三年中，他一直与移动设备用户和开发人员合作，以确定移动设备如此吸引人的原因，用户希望从手机或平板电脑上的应用程序中获得什么，以及什么使应用程序引人入胜。这些努力促成了移动应用程序的应用程序生态系统模型，以及基于 Web 服务的底层模型-应用程序-控制器架构，这已成为他客户工作和著作中的关键要素。




在他充裕的业余时间，他还教授 iPhone 和 iPad 开发的入门和高级课程（面向客户以及一些公开课程），并担任专家证人工作。

除了那些应用程序和咨询工作之外，他还撰写了多本关于 iPhone 编程的书籍，包括《iPhone 应用程序开发傻瓜书》（多个版本）（Wiley）、《Objective-C 傻瓜书》（Wiley），并与 Tony Bove 合著了《iPad 应用程序开发傻瓜书》（包括多个版本）（Wiley）和《iPhone 应用程序开发全能傻瓜书》（Wiley）。他还是《iPhone 和 iPad 游戏开发傻瓜书》（与 Jon Manning 和 Paris Buttfield-Addison 合著）的主要作者。

**卡尔·科瓦尔斯基**涉足计算机和软件开发的世界已久，远超他愿意承认的年限。他为飞机、机器人、游戏甚至粒子加速器编写过程序，并在从台式计算机到大型机，再到智能手机的各种平台上开发过软件。他也是《Mac 应用程序开发傻瓜书》（John Wiley & Sons, Inc., 2011）的作者。他住在波士顿附近，为 RSA（EMC 的安全部门）工作，在那里他为 iPhone 和 BlackBerry 等移动平台以及 Windows 和 Mac OS X 等桌面操作系统开发安全解决方案。在业余时间，他作为初创公司 BlazingApps 的一部分开发智能手机软件。如果一天中还有空闲的秒数，他还会为自己最喜欢的期刊《客观标准》做一些旁白工作。

## 献词

献给我的朋友和家人，尤其是我的孩子 Sarah 和 Evan 以及我的妻子 Linda。她因其支持和耐心，以及保持她（和我）幽默感的努力，值得特别表彰。没有她的支持，我绝不可能在 3.5 年内写出 12 本书。非常感谢。

这献给你
如昼继夜
隧道尽头是光明
终于有时间玩耍了

> — 尼尔·戈德斯坦

献给我不可思议的家人：Connie、Stanley、Lee Anne、David、Rosemarie、Joseph、Candi、Reeselling the Nicceling 和 Mason——感谢你们所有的爱与支持。

> — 卡尔·科瓦尔斯基

## 作者致谢

获取编辑 Kyle Looper 扩展了本书的愿景并使项目保持在正轨上。感谢项目编辑 Charlotte Kuhagen 在整个过程中指导我们并使一切保持在正轨上，以及复制编辑 John Edwards 帮助我们使内容更加清晰。技术编辑 Jesse Feiler 让我们保持警惕，他的评论使本书更加出色。工作出色，团队，我深深感谢你们所有的工作。

再次感谢我的代理人 Carole Jelen，她持续的工作和支持使这些项目得以整合并保持在一起。

— 尼尔·戈德斯坦

## 出版社致谢

我们为这本书感到自豪；请将您的意见发送至 http://dummies.custhelp.com。如有其他意见，请在美国境内联系我们的客户关怀部，电话 877-762-2974，美国境外电话 317-572-3993，或传真 317-572-4002。

帮助本书推向市场的一些人员包括以下人员：

### 获取与编辑

- 项目编辑：Charlotte Kughen, The Wordsmithery LLC
- 高级获取编辑：Kyle Looper
- 复制编辑：John Edwards
- 技术编辑：Jesse Feiler
- 编辑经理：Jodi Jensen
- 编辑助理：Leslie Saxman
- 高级编辑助理：Cherie Case
- 封面照片：© John Shepherd/iStockphoto.com
- 漫画：Rich Tennant (www.the5thwave.com)

### 排版服务

- 项目协调员：Katherine Crocker
- 排版与图形：Joyce Haughey, Julie Tripetti
- 校对员：Lauren Mandelbaum, Bonnie Mikelson
- 索引编制员：BIM Indexing & Proofreading Services

### 技术傻瓜系列出版与编辑

- Richard Swadley，副总裁兼执行集团出版商
- Andy Cummings，副总裁兼出版商
- Mary Bednarek，执行获取总监
- Mary C. Corder，编辑总监

### 消费者傻瓜系列出版

- Kathleen Nebenhaus，副总裁兼执行出版商

### 排版服务

- Debbie Staley，排版服务总监

## 内容概览
## 引言

当 John Wiley & Sons 的人们找到我，让我编写《Objective-C 编程傻瓜指南》时，我仔细思考了很久。在 480 页之内，我希望确保自己能向没有编程经验的人解释如何实际创建有用的程序。

于是我开始思考编程到底有什么难点。

这不是程序工作原理的概念（我在第一部分中轻松涵盖了这一点）。也不是语言本身（或指令集——我在第 4 章中介绍了这一点）。甚至也不是用户界面——所有那些用于打开和关闭窗口、处理菜单、鼠标和用户触摸、绘制图形以及播放音频和视频的代码（我是否漏掉了什么？）。不，虽然所有这些过去都非常困难，但现在使用 Mac OS X 和 iOS 提供的框架，这一切变得容易多了。

真正困难的是，在你理解语言和框架之后，如何构建你的程序——如何将你的应用程序想法转化为一个健壮的 Objective-C 应用程序。

了解如何使用工具相对容易；知道如何使用它们来创建有用的应用程序才是真正的挑战。

因此，除了解释指令集和编码涉及的其他一切之外，我一路还会解释你需要知道的其他事情（例如应用程序架构和设计）——这些事情将使你在读完本书后，能够走出去开始开发你的第一个应用程序。绝不少于此。

因此，我决定不编写一本只向你展示如何使用所有可用功能（指令和框架）的书，而是编写一本同时向你展示如何做和为什么的书。我通过让你在第 5 章（在我介绍完指令集后）开始开发一个应用程序，并不断在同一个应用程序上添加内容，直到在第 17 章和第 18 章中使其同时在 iPhone 和 Mac 上运行来实现这一点。诚然，这个应用程序并非世界上最令人兴奋的应用程序，但它让你有机会使用你需要了解的每一个 Objective-C 功能，以便走出去构建你自己的杀手级应用。而且，你是以增量方式构建应用程序，就像专业人士开发商业应用程序一样。偶尔，你会输入一些代码，稍后又将其删除，这有时可能会让人感到烦恼。然而，你将了解当你独自工作时会是什么样子。

尽管有些开发工作会令人烦恼和乏味，但总的来说，它很有趣。所以在了解 Objective-C 的过程中，尽情享受吧。我自己也是如此。

## 关于本书

《Objective-C 编程傻瓜指南》是一本面向 iOS 设备和 Mac 应用程序开发的初学者指南。你不需要任何编程经验就可以开始。我希望你像一张白纸一样来，准备好接受有用的信息和新的做事方式。在某种程度上，你懂得越少，对你来说就越容易，因为你对编程没有任何先入为主的观念。

本书将 Apple 文档的数百页（甚至数千页），更不用说我自己的开发经验，浓缩为开始开发真实应用程序所需的全部内容。我不仅解释语言，还会一路明确讨论面向对象原则，以及以某种方式（即遵循这些原则）做事如何导致更具可扩展性和可增强性的程序，你会发现这是编程的圣杯。

## 本书使用的约定

本书将指导你使用 Objective-C 构建应用程序的过程。

本书中的代码示例采用等宽字体显示，以便更加突出。这意味着你看到的代码将如下所示：

```
NSLog(@"I am an Objective-C statement.");
```

Objective-C 基于 C（我想提醒你）区分大小写，因此请按照文本中出现的方式准确输入本书中出现的代码。我还使用标准的 Objective-C 命名约定——例如，类名始终以大写字母开头，方法和实例变量的名称始终以小写字母开头。

本书中的所有 URL 也采用等宽字体显示：

```
www.dummies.com
```





## 愚蠢的假设

想了解如何为 Mac OS X 或 iOS 进行 Objective-C 编程，你需要一台安装了最新版 Mac OS 的 Macintosh 计算机。你还需要下载软件开发工具包（SDK）。你不必成为注册的 Apple 开发者才能做到这一点，但注册 Apple 开发者可以让你获取 Apple 提供的所有关于理解 Objective-C、iOS 和 Mac OS X 的信息。我在第 2 章中向你展示如何做这两件事（别担心；这不花一分钱）。

我假设你没有任何编程知识，但至少对某些概念有所了解，更重要的是，你有想学习编程的愿望。总的来说，代码很简单直接（本书不是为了用花哨的编程技巧来让你眼花缭乱而写的）。

我还假设你熟悉 Mac 和/或 iPhone，并且能熟练在 Mac 上完成运行应用程序所需的所有操作，包括使用 Finder 浏览文件系统以查看其中的内容。

## 本书的组织方式

《Objective-C 编程傻瓜书》包含五个主要部分。

# 第一部分：起跑线

第一部分将向你介绍应用程序开发的世界。你将了解程序的工作原理，以及将一个想法转化为计算机程序需要做什么。我会解释可用的工具并描述如何使用它们，并带你下载软件开发工具包（SDK），其中包括 Xcode（Apple 面向 OS X 和 iOS 操作系统的开发环境）。你将运行你的第一个应用程序，从而体会 *编译* 和 *构建* 等词的含义。你还将了解如何成为注册的 Apple 开发者，无论是针对 Mac 还是 iPhone（如果你是 iPhone 开发者，还需了解通过 Apple App Store 分发应用程序所需做什么）。

# 第二部分：讲 Objective-C 这门语言

与任何其他技能一样，你需要付出努力，这意味着要理解语言的指令集，并知道如何使用框架中提供的一些类似语言的功能。你从构建一个应用程序开始，随着对 Objective-C 了解的加深，你会不断为其添加内容。

把这当作掌握一门新语言的词汇，但没有痛苦和所有那些死记硬背的过程。

# 第三部分：面向对象实战

在理解基本指令集以及其他 Objective-C 和框架功能后，是时候将这些指令组合起来创建程序了。在这一部分，我将重点介绍构建程序的正确方式——即所谓的程序架构。拥有正确的架构可以使程序不仅能运行，还能轻松扩展以添加新功能。不仅如此，它还能让你轻松追踪并修复那些令人头疼的、存在于每个人程序中的 bug。我还会向你展示如何处理那些平凡但必要的底层问题，例如内存管理和对象初始化。

第二部分是关于掌握词汇，而第三部分则是关于使用词汇来创建句子、段落甚至整本书。

# 第四部分：从语言到应用程序

有了架构后，你就可以开始为程序添越来越多的功能。你将开始处理数据，并发现框架开发者用来使其框架如此可扩展的一些技巧。

当你的应用程序按你想要的方式运行后，你需要将所有功能提供给用户。因此，在这一部分，我将向你展示你的应用程序如何融入 SDK 提供的框架中，这些框架在 Mac OS X 和 iOS 上承担了所有用户界面的繁重工作。而且，因为你从一开始就以正确的方式设计了应用程序，你将能以最小的努力将其插入用户界面。你只需在 Interface Builder（SDK 的一部分）中构建一些用户界面，添加几行代码，就完成了。毫无汗水，毫无麻烦。是的，因为你从一开始就以正确的方式做了，相同的应用程序代码将在 Mac 和 iOS 设备上运行（使用 Mac OS X 和 iOS 的框架）。

# 第五部分：十则系列

第五部分包含一线经验。我还会向你展示一些调试技巧（是的，你的应用程序偶尔会有 bug），这些技巧可能会缩短那些深夜调试会话（不幸的是，这是做开发者的一部分）。虽然它们可能并不总是有趣，但修复的 bug 往往是开发者之间交谈的绝佳话题。我还会提供一些关于应用程序开发方法的建议，这将带来作为开发者的健康和幸福。

## 本书使用的图标

- **在网页上** 当你看到此图标时，可以确定本书网站上提供的代码适用于当前示例。你可以在 www.dummies.com/go/objcprogrammingfd 找到本书中所有项目的代码——非常适合那些不想输入代码的人。

- **提示** 此图标表示一个你不应跳过的有用提示。

- **请记住** 此图标代表一个友好的提醒。它描述了在阅读章节特定部分时应牢记的重要点。

- **技术细节** 此图标表示伴随的解释可能很有信息量（我敢说，很有趣），但对于理解 Objective-C 应用程序开发并非必不可少。如果你愿意，可以随意跳过这些小知识（不过在试图吸收主要概念时跳过可能会比较棘手）。

- **警告！** 此图标会提醒你沿途可能遇到的潜在问题。阅读并遵守这些经验之谈，以避免麻烦。

## 在网上

我已将本书中所有项目的代码上传至 www.dummies.com/go/objectprogrammingfd 网站。你将找到从第 4 章开始的每个章节的文件夹。在每个章节文件夹中，有一个包含该章节起点 Xcode 项目的文件夹。例如，对于第 4 章，文件夹标记为 Chapter 4 Start Here。

章节文件夹中还有一个包含每个章节项目最终版本的文件夹（第 4 章除外，不适用）。有些章节还有项目的中间版本；例如，在第 5 章中，文件夹为 Chapter 5 A、Chapter 5 B 等等。我在相应章节中解释了每个文件夹的内容。

## 之后去哪里

偶尔，我们会对技术图书进行更新。如果本书有技术更新，将发布在 www.dummies.com/go/objectprogrammingfd/updates。

# 第一部分

## 起跑线

## 第五波

Rich Tennant 著

![](img/c8314d682c4965b9dbd970a67d5e0ed1_28_0.png)

"停止开发优先停车位分配程序。他们希望快速推进咖啡壶/隔间邻近程序。"

## 本部分内容 ...

所以你已经决定想要学习编程。你可能有一个关于 Mac 或 iPhone 应用程序的好主意，并意识到首先要做的是了解如何进行 Objective-C 编程。虽然你可能对它有模糊的概念，但你知道你将不得不学习编程到底是什么，以及创建应用程序需要什么。

在这一部分，我将帮助你了解入门所需的知识。首先，应用程序是如何工作的？你如何将想法转化为计算机语言，告诉计算机你希望它做什么，然后它如何执行这些指令并实际运行？所有这些编译器和框架是什么，面向对象编程到底是什么？

你将了解什么是好的应用程序，以及你可以做什么让你的应用程序变得更好。最后，为了让你能从 Apple 获取免费的开发软件，我将带你完成注册 Apple 开发者的过程。我将解释如何下载软件开发工具包（SDK），甚至如何构建你的第一个程序。





## 计算机编程揭秘！

## 本章内容

- 了解计算机编程的基础知识
- 了解计算机语言的工作原理
- 了解Objective-C的工作原理

从外部来看，计算机编程可能显得复杂且有点神秘。但一旦我向你揭示一些秘密，你就会意识到，当你编写计算机程序时，无论它是只有几行的小程序，还是成千上万行的大程序，你通常都在做同一件事：

- 1. 获取输入——来自键盘或触摸屏，甚至是存储在你计算机上的内容。

输入可能是对程序本身的指令——例如，显示网页 https://developer.apple.com，打印诸如第1章之类的文档，或者在你登录Mac开发者中心时处理诸如“输入你的Apple ID和密码”之类的数据（浏览器只是另一个程序），甚至处理存储在计算机上的信用卡交易列表。

- 2. 基于输入或使用输入来做某事。

你的浏览器可能会上网并访问 https://developer.apple.com 对应的页面，或者你的文字处理程序可能会显示打印对话框并打印该章节（至少我的程序是这样做的）。基于你的输入，程序还可能会去使用它存储的数据，甚至通过互联网访问的数据。例如，当你输入Apple ID和密码时，最终一台计算机会访问数据库，查看你的Apple ID和密码是否都有效，如果有效，则允许你访问该网站并为你显示该网站。

- 3. 在显示器上显示你娴熟技巧的结果（或将其存储起来以备将来使用）。

计算机无疑是工程奇迹。但让你成为一名优秀程序员的，并非你对所有这些巫术的理解。不，让你成为一名优秀程序员的是花时间真正理解用户的世界，以及你可以用计算机做些什么来让事情变得更好。例如，当我旅行时，我常常忽略这样一个事实：尽管看起来像大富翁的钞票，但外币实际上确实相当于一定数量的美元。我可以使用计算机来跟踪我的预算，并将外币转换为美元。编写程序仅仅涉及详细说明计算机需要遵循的步骤（使用计算机能理解的语言——但我稍后会讲到）。你知道，类似于

将他刚刚花掉的金额从他最初拥有的金额中减去。

或者

将外币金额乘以汇率。

这难吗？不，真的不难。它可能很平淡，但更多时候，它很有趣。

## 为什么计算机程序就像食谱

从本质上讲（是的，它确实有本质），计算机编程实际上对大多数人来说并不那么陌生。如果你不相信我，参加下面的编程测试。现在，不要偷看答案。好吗？

## 永不失败的编程测试：

写下制作花生酱果冻三明治的食谱。

答案：

如果你写下的内容类似于

```
Recipe: Peanut Butter and Jelly Sandwich
Ingredients
Peanut Butter
Jelly
2 slices of bread
Directions
Place the two slices of bread close to each other.
Spread peanut butter on one slice of bread.
Spread jelly on the other slice of bread.
Put one slice of bread on top of the other.
```

你就准备好了。

虽然这个例子可能看起来过于简单，但它通常说明了编程的本质。当你用Objective-C编写程序时，你所做的只是为计算机提供一组遵循的指令。前面的例子并不完美，但实际上它比你想象的更接近于说明Objective-C编程的工作原理。因此，考虑到花生酱果冻三明治的例子，以下是你如何制作午餐（如果你幸运地有一位厨师）：

- 1. 把食谱给厨师。
- 2. 他或她准备好食材，然后按照关于如何处理食材的指示进行操作。

瞧，你就有了一个花生酱果冻三明治。

图 1-1 显示了计算机程序的工作原理，以花生酱果冻三明治为例。

```
int main(int argc, char*argv[]) {
char* theSandwich = "I hate peanut butter and jelly";
printf (theSandwich);
return 0;
}
```

![](img/c8314d682c4965b9dbd970a67d5e0ed1_32_0.png)

**图 1-1：** 花生酱果冻程序输出数据。

这是你获得该输出的方法：

- 1. 你为计算机编写要遵循的指令。

不幸的是，计算机不会说英语，或者说也读不懂，所以你使用一种叫做编译器的东西，将你用Objective-C语言编写的指令翻译成计算机能理解的内容。

- 2. 你为计算机提供要使用的数据。

在这种情况下，你写下“我讨厌花生酱和果冻”，然后计算机遵循你给它的关于如何处理该数据的指令。

瞧，你看到“我讨厌花生酱和果冻”显示在你的计算机屏幕上。

从根本上说，程序操纵数字和文本，综合来看，计算机程序只有两部分：变量（和其他结构），它们“保存”数据，以及指令，它们对该数据执行操作。

## 检查一个简单的计算机程序

厨师阅读食谱来制作花生酱果冻三明治，与计算机遵循一些指令在显示器上显示内容，之间真的有区别吗？坦率地说，没有。

以下是在计算机屏幕上显示“我讨厌花生酱和果冻”的简单Objective-C程序：

```
int main(int argc, char *argv[]) {
    char *theSandwich = "I hate peanut butter and jelly";
    printf( "%s", theSandwich );
    return 0;
}
```

这个程序向你展示了如何在计算机屏幕上显示一行文本。理解编程代码的最佳方法是逐行拆解：

```
int main(int argc, char *argv[]) {
```

忽略第一行；现在不重要。它只是为你的程序提供一些它可以使用的信息。我在接下来的几章中会确切解释那一行的含义。

```
char* theSandwich = "I hate peanut butter and jelly";
```

theSandwich 是所谓的变量。目前，最好将其视为一个保存某种数据的桶（我在第4章中会更精确）。char* 告诉你它是什么类型的变量。在这种情况下，theSandwich 是一串字符（文本），称为字符串（从技术上讲，字符串不仅仅是这样，但目前，这个描述对我们的目的来说已经足够了）。“I hate peanut butter and jelly”是变量包含的数据。

```
printf (theSandwich);
```

printf 是一条指令（称为操作），告诉计算机显示 theSandwich 桶中包含的任何数据。

```
return 0;
}
```

你也可以暂时安全地忽略最后两行。

图 1-2 显示了程序与制作三明治食谱之间的相似之处。

![](img/c8314d682c4965b9dbd970a67d5e0ed1_34_0.png)

你可以将以下食材视为代表数据的变量。例如，花生酱是你给纯花生（以及花生酱中可能含有的任何其他东西）起的名字，果冻是你给经过加工并装入罐子的某种水果起的名字，等等。

- 花生酱
- 果冻
- 2片面包

同样

```
Place the two slices of bread close to each other.
Spread peanut butter on one slice of bread.
Spread jelly on the other slice of bread.
Put one slice of bread on top of the other.
```

只是关于如何取食材并制作三明治的指令。在一片面包上涂抹花生酱是一条指令。实际上，涂抹花生酱是你对花生酱变量所引用的纯花生执行的操作。

## 理解计算机语言的工作原理

从概念上讲，理解计算机编程相当容易——你所做的只是给计算机一组指令和一些要执行这些指令的数据——但如前所述，挑战之一是，要告诉计算机该做什么并不那么容易。

计算机不会说英语，尽管计算机科学家们多年来一直在努力（想想尝试这样做就像计算机科学家全面就业法案）。计算机实际上有自己的语言，由1和0组成。就此而言，Objective-C也不是计算机能理解的语言，但它是一种可以通过使用编译器转换为那些1和0的语言。编译器只不过是一个将Objective-C指令翻译成计算机代码的程序。

## 创建计算机程序

要使用计算机语言创建计算机程序，请按照以下步骤操作（参见图 1-3）：

- 1. 决定你希望计算机做什么。

你可以让计算机在显示器上写一行文本，或者创建一个需要两年才能完成的在线多人游戏。这真的无关紧要。

- 2. 将你希望计算机完成的任务分解为一系列模块，这些模块包含计算机遵循以做你想要的事情的指令，然后提供它需要的数据。

这一系列模块通常被称为你的应用程序架构。你提供给计算机的数据可以是一些文本、图形、隐藏宝藏的位置，或者欧元兑美元的汇率。





- 3. 将指令通过编译器运行。

编译器实际上只是另一个程序，只不过它使用你的指令作为数据，来指导如何将Objective-C转换为计算机代码。

- 4. 将结果链接到其他预编译模块。

你会看到，你编写的代码只是构成程序的一小部分。其余部分由运行程序、打开和关闭窗口以及处理所有用户界面相关内容所需的所有“管道”代码组成。幸运的是，这些代码以易于附加（链接）到你的程序的形式提供给你。链接器程序获取你的代码，识别它需要的所有内容，收集所有片段（从磁盘中），并将它们组合成你在应用程序或实用工具文件夹中看到的可执行程序。

- 5. 将该输出存储在某个位置。

你通常将输出存储在硬盘上，但也可以是计算机可以访问的任何东西，比如穿孔卡。

- 6. 运行程序。

当你想要运行程序时（例如，用户双击程序图标），操作系统（比如Mac OS X，它也只是另一个程序）从存储位置获取程序并将其加载到内存中，然后CPU（中央处理器）执行指令。

## 运行计算机程序

正如你不需要是气象预报员也能知道风向一样，你不需要是了解计算机内部细节的工程师也能编写出世界级的应用程序。

大多数人学习开车并不觉得太难。虽然你不必了解内燃机、燃油喷射、传动系统和变速器的所有知识，但你确实需要知道汽车的工作原理。这意味着你需要知道如何启动它、让它前进、让它后退、让它停止（这通常是非常有价值的信息）、让它向左或向右转弯，等等。

同样，你确实需要知道计算机的工作原理，才能让你编写计算机程序的工作变得有意义。

```c
int main(int argc, char *argv[]) {
    char *theSandwich = "I hate peanut butter and jelly";
    printf(theSandwich);
    return 0;
}
```

![](img/c8314d682c4965b9dbd970a67d5e0ed1_37_0.png)

**图 1-3** 编程的工作原理。

当你运行计算机程序时，计算机在你无法看到的机器部分——中央处理器（CPU）中完成其主要工作，CPU执行加载到计算机内存中的程序指令。（这是一种快速的临时存储形式，位于你打开计算机机箱时看到的芯片之一，与磁盘驱动器等持久存储不同，后者较慢并提供永久存储。）它从内存中请求所需数据，对其进行处理，并每秒将新数据写回内存数百万次。

但是，如果所有数据都在内存中，CPU需要能够找到特定的指令或数据片段。它是如何做到的呢？

内存中每条指令和每个数据片段的位置由一个*地址*标识，就像邮局或你在图1-4中看到的公寓楼里的邮箱一样（请注意，你计算机中邮箱的第一个地址始终是0）。但这些邮箱非常小，一次只能容纳一条信息，称为*字节*。因此，就所有实际目的而言，你可以将内存的最小划分视为字节，每个字节都可以独立寻址。好消息是，如果你需要更多邮箱，它们任你取用。所以，如果你一天收到不止一封信，分配给你的邮箱数量会增加，以容纳你需要的所有信件。

一个字节代表8个二进制数字，也称为*位*。大多数时候，你会将所有8位作为一组使用，这可能是数字119或字母Z。你也可以编写代码来独立访问各个位，因此这8位可以代表8个标志，它们要么为真（等于1），要么为假（等于0）。我将在第4章中详细介绍字节。

![](img/c8314d682c4965b9dbd970a67d5e0ed1_38_0.png)

## Objective-C究竟是什么？

Objective-C是一种面向对象编程语言，这意味着它是为了支持某种编程风格而创建的。是的，我知道这很难让人相信，但即使是编程这样的事情也有不同的风格，事实上有很多种，尽管两大重量级流派是面向对象和过程式。除非你是某个特定阵营的资深成员，否则在这里（或者可能永远）都没有必要深入讨论这个问题。但是，我向你保证，当你读完这本书时，你将深刻理解什么是面向对象编程，并且你可能会奇怪为什么有人会想用其他任何方式进行编程。

但是，编写程序不仅仅需要一种语言；它需要整个村庄。那么，谁住在Objective-C村庄里？大多数面向对象开发环境由几个部分组成：

- 面向对象编程语言
- 运行时环境
- 对象和函数的框架或库
- 一套开发工具

对许多人来说，事情就在这里开始变得模糊不清。你可能会说：“你的意思是我必须掌握语言之外的东西，还有关于运行时环境、框架和库的所有这些东西是什么？”答案是肯定的；但不用担心。我会带你逐步了解每个部分。以下各节将介绍Objective-C开发环境的每个部分。

## 理解编程语言

当你编写程序时，你是以一系列语句来编写的。其中一些语句是关于数据的。你可以为程序中的数据分配内存区域，并描述数据的结构。其他语句实际上是计算机执行某项操作的指令。

下面是一个Objective-C语句示例，它将b和c相加并将结果赋值给a（你以为你在学校学的代数永远用不上了）：

```
a = b + c;
```

像这样的语句使用运算符（如+或->）来告诉模块（函数或对象）对数据做某事或与数据一起做某事。目前，你可以将函数或对象视为仅仅是执行任务的一组打包语句。将运算符和模块视为你用来创建句子（即语句）的单词可能会有所帮助，这些句子告诉计算机该做什么。第4、5、6和7章将详细介绍运算符、函数、对象和模块。

当大多数人想要学习编程时，他们通常关注语言。例如，我想用C++编程。或者C++真是个糟糕的东西；随时给我Java。人们确实会对语言充满热情，相信我，当不可阻挡的力量遇上不可移动的物体时，最好避开。

除非计算机科学是你的生命，否则你真正应该牢记的是，你想要掌握的是如何创建应用程序。使其变得容易或困难的不仅仅是语言，还有可供你使用的应用程序开发工具。

如果你想开发iOS和Mac OS X应用程序，Objective-C是你需要充分利用这两个平台所提供的一切的语言。Objective-C是这两个平台上开发者使用的主导编程语言，Apple为其提供支持。

## 在运行时环境中运行你的程序

Objective-C的一个特性是其运行时系统。这是前面本章“创建计算机程序”部分中步骤4链接到你程序的东西之一。它充当单个Objective-C程序的一种操作系统（如Mac OS或iOS）。正是这个运行时系统负责使Objective-C的一些非常强大的功能发挥作用。

Objective-C的运行时环境还使得可以使用Interface Builder等工具（我将在第17和18章中介绍Interface Builder）以最少的工作量创建用户界面（我非常赞成这一点，在你了解Interface Builder后，你也会赞成的）。

## 使用框架和库

你将使用的框架称为Cocoa。它于1996年随Objective-C一起出现，当时Apple收购了NeXT（当时称为NeXTSTEP）。我在一生中使用过许多开发环境，Objective-C和Cocoa无疑是我最喜欢的。

Cocoa使你能够为Mac OS X编写应用程序，其一个版本使你能够为iOS设备（如iPhone、iPad和iPod）编写应用程序。如果操作系统就硬件而言承担主要工作，那么框架提供了使你的应用程序成为应用程序所需的所有东西。它为窗口和其他用户界面项目以及大多数应用程序所需的许多其他东西提供支持。当你使用Cocoa开发应用程序时，你只需要将应用程序的特定功能——即内容以及使用户能够访问和使用该内容的控件和视图——添加到Cocoa框架中即可。





## 框架还是库？

什么是库与框架的区别？库是一组可重用的函数或数据结构，供你使用。而框架则具有一种架构或编程模型，要求应用程序以某种方式（应用架构）进行设计（划分为模块）才能使用它。我喜欢这样认为：你使用库，而框架使用你。

现在，有两本优秀的书籍讲解了在 Mac 和 iPhone 上使用框架的方法。一本是《Mac Application Development For Dummies》，作者是 Karl Kowalski。另一本是《iPhone Application Development For Dummies，第 4 版》，作者是 Neal Goldstein（两者均由 John Wiley & Sons, Inc. 出版）。

## 你的开发工具套件

你将使用的主要开发工具是 Xcode。我在第 2 章中介绍 Xcode，并且你会在整本书中使用它。此外，当需要为应用程序添加用户界面前端时，你将使用 Xcode 中名为 Interface Builder 的工具。我在第 17 章和第 18 章中简单介绍了 Interface Builder，但同样，请获取《iPhone Application Development For Dummies》和《Mac Application Development For Dummies》的副本，以真正理解框架。

## 使用 Xcode 4.4

你将使用可在 Mac App Store 上获得的 Xcode 4.4 开发者工具包。此版本的 Xcode 需要 Mac OS X 10.7.3（Lion）或更高版本，并且是对 Xcode 早期版本的重大改进。

## 使用 Objective-C 2.0 版

你将了解 Objective-C 语言的 2.0 版，该版随 Mac OS X 10.5 发布，是的，你应该关注。我将为你提供 Objective-C 2.0 中一些非常有用功能的示例，例如声明属性、快速枚举和自动引用计数，这些功能大大简化了内存管理。所有这些功能都可在 Mac OS X 和 iOS 的最新版本中使用。如果可能，我还会指出一些变通方法，以防你需要编写在较早版本的操作系统下运行的应用程序，但一般来说，编写在较早版本的操作系统下运行的应用程序将由你自行负责。

## 第 2 章

## 创建你的第一个程序

### 本章内容

- 熟悉软件开发工具包
- 设置你的第一个项目
- 构建并运行你的第一个程序
- 熟悉 Xcode 开发环境
- 熟悉 Xcode 文本编辑器
- 获取 Xcode 帮助

在第 1 章中，我提供了一些你编写计算机程序所需了解的背景知识，并将在第 3 章中完成该讨论。虽然你仍需了解更多才能编写出色的程序，但现在是时候休息一下了。在本章中，你将初步了解编程的内容。

但在此之前，你需要处理一些行政事务，例如下载用于编写程序的软件开发工具包（SDK）。

### 软件开发工具包入门

为 Mac 或 iOS 设备使用 Objective-C 进行编程所需的一切，都包含在一种称为 *_软件开发工具包_*，或 *_SDK_* 的东西中。它包含 Xcode（及一些工具）、框架和库，以及 iOS、Mac OS X 和 Xcode 文档——简而言之，就是你为 Mac 和 iOS 设备开发应用程序所需的一切。在计算机上安装它后，你就可以开始开发那个你一直在构思的杀手级应用程序了。

## 注册还是不注册

本书最初出版时，Mac App Store 尚未推出。现在，Xcode 4 可从你的 Macintosh 上的 App Store 免费获取。你仍需提供 Apple ID 才能下载 Xcode，但不再需要向 Apple 注册为开发者。但是，作为注册的 Apple 开发者，你将能够通过 Apple 开发者网站访问更多信息。并且，你需要成为注册的 Apple 开发者，才能将应用加载到 iPhone 和 iPad 上，并将应用提交到 iOS App Store 或 Mac App Store。成为正式注册的 Apple 开发者当然有好处，但你也可以只是涉足开发领域，以掌握 Objective-C。

![](img/c8314d682c4965b9dbd970a67d5e0ed1_43_0.png)

本书旨在教你如何使用 Objective-C 编写 Mac OS X 和 iOS 应用程序。我尽量在每次讨论中交替先后顺序（只是为了公平）。决定要为哪个平台开发，这是只有你自己能做的决定。幸运的是，在 SDK 方面，两者并非互斥。

不过，要下载 SDK，你需要向 Apple 注册，因此我将带你完成该过程。

## 下载 Xcode

现在是时候下载 Xcode 了，它包含了你开发 iOS（在第 17 章中）和 Mac OS X（在第 18 章中）所需的一切，甚至两者皆可。

要获取开始掌握 Objective-C 所需的完整工具集，请执行以下步骤：

- 1. 返回 iOS 开发者中心，在 iOS 5 资源下，点击下载（如图 2-1 所示）。

![](img/c8314d682c4965b9dbd970a67d5e0ed1_44_0.png)

图 2-1：iOS 5 资源。

此步骤将带你到达页面底部，在那里你可以选择想要下载的内容（参见图 2-2）。

![](img/c8314d682c4965b9dbd970a67d5e0ed1_45_0.png)

图 2-2：选择下载内容。

- 2. 点击下载 Xcode 4。

你将被带到 Xcode 4 页面，如图 2-3 所示。Apple 现在通过你的 Macintosh 上的 App Store 提供 Xcode，你需要前往那里下载 Xcode。

![](img/c8314d682c4965b9dbd970a67d5e0ed1_46_0.png)

图 2-3：Xcode 4 通过 App Store 下载。

- 3. 点击在 Mac App Store 中查看。

App Store 应用程序启动并向你显示 Xcode 4（参见图 2-4）。

![](img/c8314d682c4965b9dbd970a67d5e0ed1_47_0.png)

图 2-4：Xcode 在 Mac App Store 中免费提供。

- 4. 点击“免费”按钮，然后点击“安装应用”。

App Store 将为你下载并安装 Xcode。

- 5. 按照说明操作，很快你就会安装好 Xcode 并准备好编写代码。

如我所说，Apple 不断更新其网站的外观和感觉，因此当你看到时，页面可能看起来不同，网站的功能也可能略有不同。

> 你也可以通过在 Macintosh 上启动 App Store 并搜索 Xcode 来下载 Xcode 4。只有一个，由 Apple 制作，并且是免费的。

## 创建你的 Xcode 项目

要开发 Mac OS X 或 iPhone 应用程序，你需要在 Xcode 项目中工作。以下是开始你的 Xcode 探索之旅的方法：

- 1. 启动 Xcode。

安装 Xcode 后，启动非常简单。默认情况下，Xcode 下载到 /Applications，你可以在那里找到并启动它。

因为你会频繁使用 Xcode，你也可以将 Xcode 应用程序的图标拖到 Dock 上，以便从那里启动它。

首次启动 Xcode 时，你会看到如图 2-5 所示的欢迎屏幕。上面有一些你可以自行探索的链接。你可能希望保留此屏幕以便更轻松地访问这些链接，但我通常会关闭它。如果你不希望将来被欢迎屏幕打扰，请取消选中“当 Xcode 启动时显示此窗口”复选框。你随时可以通过从“窗口”菜单中选择“欢迎使用 Xcode”来再次显示它。

![](img/c8314d682c4965b9dbd970a67d5e0ed1_48_0.png)

图 2-5：Xcode 欢迎你。

- 2. 通过选择“文件 > 新建项目”启动新建项目助手以创建新项目。

你也可以直接按 Shift-⌘-N。

无论哪种方式，你都会看到新建项目窗口，其外观类似于图 2-6，具体取决于你之前创建的项目类型。

新建项目窗口是你选择要创建的项目类型的地方。请注意，最左侧窗格有两个部分：一个用于 iOS，另一个用于 Mac OS X。

- 3. 在新建项目窗口中，在 Mac OS X 标题下点击“应用程序”。

新建项目窗口的主窗格刷新，显示出几个选项，如图 2-7 所示。这些选项中的每一个实际上都是一个



选择后会生成一些代码以帮助你入门的模板。
然后你可以在模板中输入自己的代码，构建应用程序，并在 Debugger Console 窗口中生成输出（不用担心，我很快就会讲到这一点）。

![](img/c8314d682c4965b9dbd970a67d5e0ed1_49_0.png)

图 2-6：新建项目窗口。

- 4. 在右上角选择 Command Line Tool，如图 2-7 所示。

请注意，当你选择一个模板时，主窗格下方会显示该模板的简要描述。iPhone 和 Mac OS X 都有相当多的模板可用。在学习到第 17 章和第 18 章之前，你不需要其他模板，但你可以随便点击一下，了解有哪些可用。请务必在浏览完毕后，点击返回 Mac OS X 标题下的 Application，并选择 Command Line Tool。

![](img/c8314d682c4965b9dbd970a67d5e0ed1_50_0.png)

图 2-7：选择 Command Line Tool 项目。

- 5. 单击 Next。Xcode 将显示项目选项，如图 2-8 所示。在 Product Name 字段中输入应用程序名称，并为 Company Identifier 输入一个值。从 Type 下拉菜单中选择 Foundation，其他选项保持默认值。

我将此应用程序命名为 First Program，如果你跟着我一起操作，我建议你也这样做。对于 Company Identifier 字段，Apple 建议你使用反向域名，就像我所做的那样。Organization Name 将是你的公司名称（如果你有的话），但我只是用了我的名字。此项目是 Foundation 类型的项目，因为它将使用 Apple Foundation 库中的代码——这是本书中你将了解到的 Objective-C 代码的基本包，直到第 17 章和第 18 章。底部的复选框——Use Automatic Reference Counting——控制一个重要的内存管理功能，我将在第 13 章中介绍。

![](img/c8314d682c4965b9dbd970a67d5e0ed1_51_0.png)

图 2-8：选择项目选项。

![](img/c8314d682c4965b9dbd970a67d5e0ed1_51_1.png)

- 6. 单击 Next 并选择保存项目的位置（桌面或任何文件夹都可以）。取消选中 Source Control: Create Local Git Repository for This Project 复选框，然后单击 Create。

Git 是一种软件配置管理（SCM）系统，用于跟踪代码中的更改，并在硬盘上保存每个文件的多个版本。你可以将 Git 用作本地仓库——这就是 Create Local Git Repository for This Project 选项的含义——或者你可以在远程机器上安装 Git 服务器，以便团队成员之间共享文件。Git 超出了本书的范围——但如果你想了解更多信息，请查看 Xcode 4 用户指南（选择 Help>Xcode User Guide）。

单击 Create 后，Xcode 将创建项目并打开该项目的 Workspace 窗口，如图 2-9 所示。你的 Workspace 窗口可能略有不同——例如，如果你以前使用过 Xcode 并修改了字体和颜色的偏好设置——但它应该仍然与图 2-9 非常相似。Xcode 会记住你为下一个项目所做的选择。

![](img/c8314d682c4965b9dbd970a67d5e0ed1_52_0.png)

图 2-9：Xcode Workspace 窗口。

## 探索你的项目

要开发 Objective-C 应用程序，你必须在 Xcode 项目的上下文中工作。事实证明，你在项目中完成的大部分工作都是使用一个与图 2-10 所示非常相似的 Workspace 窗口来完成的。这是开发应用程序的主要界面；它显示并组织你的源文件以及构建应用程序所需的其他资源。

![](img/c8314d682c4965b9dbd970a67d5e0ed1_53_0.png)

图 2-10：Xcode Workspace 窗口的结构。

Workspace 窗口包含

- 工作区区域
- 工具栏
- 可选的选项卡栏

以下各节将描述这些元素——Xcode 的核心。

## 工作区区域

工作区分为以下四个区域：

- 编辑器区域（始终显示）
- 导航器区域
- 实用工具区域
- 调试区域

你可以以多种方式配置工作区区域。一开始，你可以选择以各种组合隐藏和/或显示各个区域。（请注意，编辑器区域始终存在。）调试区域和实用工具区域已经配置了窗格，但在调试区域中，你可以选择窗格配置。

## 编辑器区域（始终存在）

编辑器区域始终存在。如果你愿意，可以显示或隐藏编辑器区域中包含的各种“编辑器”；你可以使用编辑器选择器来实现，即工具栏中你在图 2-11 中看到的一组按钮。

![](img/c8314d682c4965b9dbd970a67d5e0ed1_54_0.png)

这里的“编辑器”术语实际上是一个误称，尽管这是文档中使用的术语。你在编辑器区域中可以选择的“编辑器”实际上是编辑器区域配置，在其中你使用可用的内容编辑器。（有关此区别的更多信息，请参见本章后面的“编辑器区域内容编辑器”部分。）

你可用的编辑器（配置）如下：

- **标准编辑器**：此编辑器区域配置的按钮位于编辑器选择器的左侧。标准编辑器显示一个用于编辑的单个窗格，并且始终显示。
- **助理编辑器**：使用中间按钮选择此编辑器区域（配置）。这将在编辑器区域中显示一个额外的窗格，每个窗格中都有一个内容编辑器。助理编辑器在使用 Interface Builder 编辑界面文件时最有帮助，我将在第 17 章和第 18 章中更详细地解释这一点。
- **版本编辑器**：使用编辑器选择器上的右侧按钮打开此编辑器。这使你可以比较保存在仓库中的文件的两个不同版本。（仓库和版本编辑器超出了本书的范围。）

我将在后面解释你可以在这些区域中执行的任务。

## 根据需要查看的其他区域

你使用视图选择器（参见图 2-12）来切换显示或隐藏任何可选区域。所谓可选，是指你可以根据需要打开和关闭这些区域。这些区域如下：

![](img/c8314d682c4965b9dbd970a67d5e0ed1_55_0.png)

- 导航器区域（左侧按钮）：无法进行进一步配置（你不会将此区域划分为其他视图）。
- 调试区域（中间按钮）：根据你需要查看的内容显示各种窗格（例如，Console 窗格显示调试信息或程序输出，Variables 窗格显示程序的变量及其值；你可以使用调试区域范围栏更改窗格，如图 2-13 所示）。

![](img/c8314d682c4965b9dbd970a67d5e0ed1_55_1.png)

- 仅 Variables 窗格（左侧按钮）
- Variables 和 Console 窗格（中间按钮）
- 仅 Console 窗格（右侧按钮）
- 实用工具区域（右侧按钮）：进一步配置了两个窗格（任一窗格都可以展开以隐藏另一个）：
  - 检查器窗格
  - 库窗格

我将在本章后面解释实用工具区域部分时，说明你在每个窗格中看到的内容。

> 提示：当你将鼠标指针悬停在工具栏按钮上时，工具提示会描述其功能。

## 显示区域的内容

每个区域显示特定的内容，每个区域都有自己显示内容的方式：

- 导航器区域有导航器。
- 编辑器区域有内容编辑器。
- 实用工具区域有：
  - 检查器/快速帮助窗格中的快速帮助或检查器
  - 库窗格中的库
- 调试区域有：
  - Variables 窗格中的调试器变量
  - Console 窗格中的调试器输出

以下各节将更详细地介绍这些区域。

### 导航器区域导航器

导航器区域包含大量导航器，用于组织你在 Xcode 项目中使用的任务和组件。你使用导航器选择栏来选择所需的导航器。图 2-14 显示了你可以选择的各种导航器，以下项目符号列表解释了每个导航器的作用：

![](img/c8314d682c4965b9dbd970a67d5e0ed1_56_0.png)

- **项目导航器**：这是你管理项目中所有文件的地方。你可以添加文件、删除文件，甚至通过将文件放入组来组织文件。在项目导航器中选择文件将在编辑器区域中启动相应的编辑器。
- **符号导航器**：让你定位到项目中的特定符号——例如变量、方法或函数名等元素。选择符号会在编辑器中将其高亮显示。
- **搜索导航器**：在你的项目和框架中查找任何字符串。





- Issue navigator: Displays issues such as diagnostics, warnings, and errors that arise when you’re coding and building your project.
问题导航器：显示你在编码和构建项目时出现的诊断、警告和错误等问题。
- Debug navigator: Displays the call stack — information about what method has called what method — during program execution.
调试导航器：在程序执行期间显示调用栈——关于哪个方法调用了哪个方法的信息。
- Breakpoint navigator: Manages and edits the breakpoints — markers you add to your code that stop program execution at a certain point in your project — in your project or Workspace.
断点导航器：管理和编辑你的项目或工作区中的断点——你添加到代码中、在项目的某个点停止程序执行的标记。
- Log navigator: Examines the logs that Xcode generates when you run and debug your application.
日志导航器：检查 Xcode 在运行和调试应用程序时生成的日志。

## Editor area content editors

编辑器区域包含多个编辑器，用于编辑特定内容。内容编辑器基于上下文，这意味着你在导航器或编辑器跳转栏（出现在每个编辑器区域窗格顶部、用于浏览项目文件和符号的工具栏）中的选择决定了内容编辑器。以下项目符号列表列出了每个内容编辑器，并概述了与每个编辑器相关的任务（注意并非所有任务都适用于 iOS 应用程序开发）：

- Source editor: Write and edit your source code; set, enable, or disable breakpoints; and control program execution.
源代码编辑器：编写和编辑源代码；设置、启用或禁用断点；控制程序执行。
- Project editor: View and edit settings such as build options, target architectures, and code signing.
项目编辑器：查看和编辑构建选项、目标架构和代码签名等设置。
- Interface Builder: Graphically create and edit user interface files. Interface Builder is the editor you use to create the visual interface of your applications, so I won’t go into too much detail on it at this point. You'll find more about Interface Builder in Chapters 17 and 18.
Interface Builder：以图形方式创建和编辑用户界面文件。Interface Builder 是你用来创建应用程序可视化界面的编辑器，因此我现在不会过多详述。你将在第 17 章和第 18 章中了解更多关于 Interface Builder 的内容。
- Property list editor: View and edit various types of small, highly structured property lists (plists). (You’ll use one for some type of your program’s data.)
属性列表编辑器：查看和编辑各种小型、高度结构化的属性列表（plists）。（你将为程序数据的某些类型使用其中一个。）
- Rich text editor: View and edit rich text (.rtf) files, much as you would with Text Edit.
富文本编辑器：查看和编辑富文本（.rtf）文件，就像使用文本编辑一样。
- Core Data model editor: Implement or modify a Core Data model. (The use of Core Data is beyond the scope of this book.)
Core Data 模型编辑器：实现或修改 Core Data 模型。（Core Data 的使用超出了本书的范围。）
- Mapping model editor: Graphically create and edit a mapping between an old Core Data store and a new one. (Similarly, the use of the Mapping model editor is beyond the scope of this book.)
映射模型编辑器：以图形方式在旧 Core Data 存储和新 Core Data 存储之间创建和编辑映射。（同样，映射模型编辑器的使用超出了本书的范围。）
- Script editor: Create and edit AppleScript script files.
脚本编辑器：创建和编辑 AppleScript 脚本文件。
- Scripting dictionary editor: Create and edit the scripting definition (.sdef) file — used by AppleScript — for your application.
脚本字典编辑器：为你的应用程序创建和编辑脚本定义（.sdef）文件——由 AppleScript 使用。
- Viewer: Display files for which no editor exists (some audio, video, and graphics files, for example) using the same Quick Look facility used by the Finder.
查看器：使用与 Finder 相同的快速查看功能显示没有编辑器的文件（例如某些音频、视频和图形文件）。

## Utility area

实用工具区域

The Utility area has two panes: the Inspector pane and the Library pane. Both of these panes are for editing the visual interface of your apps, which I cover in Chapters 17 and 18.

实用工具区域有两个窗格：检查器窗格和库窗格。这两个窗格都用于编辑应用程序的可视化界面，我将在第 17 章和第 18 章中介绍。

## Debug area

调试区域

The Debug area is where you try to track down the bugs in your code and squash them. A selection in the Debug area scope bar (refer to Figure 2-13) determines the information the debugger displays:

调试区域是你试图追踪代码中的错误并将其消除的地方。调试区域范围栏中的选择（请参阅图 2-13）决定调试器显示的信息：

- **Variables Pane Only**: Left button
**仅变量窗格**：左按钮
- **Both Variables and Console Panes**: Center button
**变量和控制台窗格**：中间按钮
- **Console Pane Only**: Right button
**仅控制台窗格**：右按钮

### Local

本地

The pop-up menu in the Variables Pane scope bar lets you display

变量窗格范围栏中的弹出菜单允许你显示

- **Auto**: Display recently accessed variables.
**自动**：显示最近访问的变量。
- **Local**: Display local variables.
**本地**：显示局部变量。
- **All**: Display all variables and registers.
**全部**：显示所有变量和寄存器。

### All Output

全部输出

The pop-up menu in the Console Pane scope bar lets you display

控制台窗格范围栏中的弹出菜单允许你显示

- **All Output**: Target and debugger output
**所有输出**：目标和调试器输出
- **Debugger Output**: Debugger output only
**调试器输出**：仅调试器输出
- **Target Output**: Target output only
**目标输出**：仅目标输出

You can also find other controls and filters for what is displayed; explore them on your own.

你还可以找到其他控件和筛选器来控制显示内容；请自行探索。

Xcode has extensive contextual help articles that you can view by Control-clicking in the Workspace window in the context that you need help on.

Xcode 拥有大量上下文相关的帮助文章，你可以在需要帮助的上下文中通过在工作区窗口中按住 Control 键单击来查看。

## The toolbar and Tab bar

工具栏和标签栏

The toolbar (see Figure 2-15) includes Workspace-level tools for managing and running schemes (instructions on how to build your application), viewing the progress of (executing) tasks, and configuring the Workspace window. That’s a lot of tools, so to keep things straight, it’s best to think of the toolbar as actually having three parts: a flow control part, an activity viewer part, and a workspace configuration part.

工具栏（请参见图 2-15）包含工作区级别的工具，用于管理和运行方案（构建应用程序的说明）、查看（执行）任务的进度以及配置工作区窗口。工具很多，所以为了理清思路，最好将工具栏视为实际上由三部分组成：流程控制部分、活动查看器部分和工作区配置部分。

Flow controls are for defining, choosing, running, and stopping projects. A scheme defines characteristics such as build targets, build configurations, and the executable environment for which the product will be built.

流程控制用于定义、选择、运行和停止项目。方案定义了构建目标、构建配置以及产品将构建的可执行环境等特征。

The Flow controls are as follows:

流程控制如下：

- **Run button**: Clicking the Run button builds and runs the targets. (A target, in this context, is the product you want to build, as well as the instructions for building that product from a set of files in a project or Workspace for the currently selected scheme.) Pressing and holding the mouse button opens a menu (which is also available on the Product menu) that enables you to run, test, profile, or analyze your application.
**运行按钮**：单击运行按钮会构建并运行目标。（在此上下文中，目标是你想要构建的产品，以及为当前选定方案从项目或工作区中的一组文件构建该产品的说明。）按住鼠标按钮会打开一个菜单（也可在“产品”菜单中使用），该菜单允许你运行、测试、分析或剖析你的应用程序。
- **Stop button**: Terminates your executing application in either the Simulator or the device.
**停止按钮**：在模拟器或设备上终止正在执行的应用程序。
- **Scheme menu**: Lets you select the scheme and build destination to use.
**方案菜单**：允许你选择要使用的方案和构建目标。
- **Breakpoints button**: Activates or deactivates all breakpoints.
**断点按钮**：激活或停用所有断点。

The activity viewer part of the toolbar shows the progress of tasks currently executing. This viewer displays status messages, build progress, and other information about your project. Click the Issues icon in the activity viewer area to open the Issue navigator (explained earlier in this chapter, in the section "Navigator area navigators").

工具栏的活动查看器部分显示当前正在执行的任务的进度。此查看器显示状态消息、构建进度以及有关项目的其他信息。单击活动查看器区域中的“问题”图标以打开问题导航器（本章前面“导航器区域导航器”部分中已解释）。

You use the final part of the toolbar — the workspace configuration part — to configure the Xcode Workspace window — to use these controls to select an editor type, show or hide optional view areas, and open the Organizer window. (See the section "Displaying an area’s content," earlier in this chapter, for more on your choices here.)

你使用工具栏的最后一部分——工作区配置部分——来配置 Xcode 工作区窗口——使用这些控件选择编辑器类型、显示或隐藏可选视图区域，并打开“组织者”窗口。（有关此处选择的更多信息，请参见本章前面的“显示区域内容”部分。）

The Tab bar is great for keeping track of where you've been and what you might want to go back to. Note, however, that showing the Tab bar is optional. If you decide that the Tab bar is something you just can't do without, choose View>Show Tab Bar. You can reorder tabs, close them individually, or drag them out of the bar to create a new window.

标签栏非常适合跟踪你去过的地方以及你可能想要返回的位置。但是请注意，显示标签栏是可选的。如果你决定标签栏是你必不可少的东西，请选择“查看”>“显示标签栏”。你可以重新排序标签、单独关闭它们，或将它们从栏中拖出以创建新窗口。

![](img/c8314d682c4965b9dbd970a67d5e0ed1_59_0.png)

If you lose the toolbar (or Tab bar), you can always add it back to any window by selecting View>Show Toolbar (or View>Show Tab Bar). The View menu also allows you to configure the Workspace window.

如果你丢失了工具栏（或标签栏），可以随时通过选择“查看”>“显示工具栏”（或“查看”>“显示标签栏”）将其添加回任何窗口。“查看”菜单还允许你配置工作区窗口。

![](img/c8314d682c4965b9dbd970a67d5e0ed1_59_1.png)

## The First Program Project

第一个程序项目

When your project is launched in Xcode, the Navigator area appears on the left side of the Workspace window. If this is the first project you've created, the following options are selected for you by default:

当你在 Xcode 中启动项目时，导航器区域出现在工作区窗口的左侧。如果这是你创建的第一个项目，则默认情况下会为你选择以下选项：

- The Utility and Debug areas are hidden.
实用工具区域和调试区域被隐藏。
- The Navigator area is shown, with the Project navigator selected by default in the Navigator selector.
显示导航器区域，且在导航器选择器中默认选择项目导航器。
- The project (First Program, in this case) is selected in the Project navigator.
项目（在此例中为第一个程序）在项目导航器中被选中。

And as a result, the Project editor displays the First Program project information in the Standard editor.

结果，项目编辑器在标准编辑器中显示第一个程序项目信息。

Long story short: When you launch your First Program project in Xcode, what you see in the editor is the project information of the First Program project.

简而言之：当你在 Xcode 中启动第一个程序项目时，编辑器中显示的是第一个程序项目的项目信息。

When I refer to (or ask you to select) the First Program project in the Project navigator, I am referring to the First Program project that you see selected in Figure 2-8.

当我在项目导航器中提到（或要求你选择）第一个程序项目时，我指的是你在图 2-8 中看到选中的第一个程序项目。

## The Project editor

项目编辑器

Having your First Program project selected in the Navigator area's Project navigator (refer to Figure 2-8) sets a couple of balls rolling. In the first column of the Project editor, under the Project heading, you see the project itself. (It turns out that a workspace can actually have more than one project, but you won't be doing that in this book.) A bit below the Project heading, you see the Targets heading. Yes, there's room for more than one target here as well. Any project you create defines the default build settings for all the targets in that particular project. (Note that each target can also specify its own build settings, which could potentially override the project build settings.)

在导航器区域的项目导航器中选择第一个程序项目（请参阅图 2-8）会启动一系列操作。在项目编辑器的第一列中，在“项目”标题下，你会看到项目本身。（事实证明，工作区实际上可以包含多个项目，但你不会在本书中这样做。）在“项目”标题下方一点，你会看到“目标”标题。是的，这里也可以容纳多个目标。你创建的任何项目都会为该特定项目中的所有目标定义默认构建设置。（请注意，每个目标也可以指定自己的构建设置，这些设置可能会覆盖项目构建设置。）

A target is really just the app (the product you are building) and includes the information that Xcode needs to build the product from a set of files in a project or workspace — stuff like the build settings and build phases that you can see and edit in the Xcode Project editor. A target inherits the build settings for the project, but you can override one or more of them by specifying different settings at the target level. You can have one active target at a time, with the Xcode scheme (My Mac 64-bit, for example) specifying the target.

目标实际上就是应用程序（你正在构建的产品），并包含 Xcode 从项目或工作区的一组文件构建产品所需的信息——例如你可以在 Xcode 项目编辑器中查看和编辑的构建设置和构建阶段。目标继承项目的构建设置，但你可以通过在目标级别指定不同的设置来覆盖其中一个或多个设置。你一次只能有一个活动目标，Xcode 方案（例如“我的 Mac 64 位”）指定目标。




项目编辑器在顶部显示选项卡；单击这些选项卡会打开窗格，使您能够检查和更改项目设置。默认设置将满足本书中示例代码的需求。项目设置的选项卡如下：

- Info：Info 选项卡包含 Xcode 在构建项目中的代码时使用的基本信息。图 2-16 显示了 Xcode 对 First Program 的显示内容。
- Build Settings：大多数开发者可以使用默认构建设置，但如果您有特殊要求——这些要求可能涉及从微调一两个设置到创建全新的构建配置——您将在此选项卡上处理它们。图 2-17 显示了 First Program 项目的 Build Settings 的开头部分（您会发现上百种不同的设置）。

目标设置的选项卡包括 Build Settings 选项卡（它显示与项目设置中的 Build Settings 选项卡相同的信息），以及另外两个选项卡：Build Phases 和 Build Rules。本书中的示例将使用这些选项卡的默认设置。

![](img/c8314d682c4965b9dbd970a67d5e0ed1_61_0.png)

图 2-16：First Program 项目中选定的 Info 选项卡。

![](img/c8314d682c4965b9dbd970a67d5e0ed1_62_0.png)

图 2-17：First Program 项目中选定的 Build Settings 选项卡。

当文件名显示为红色时，这意味着 Xcode 找不到底层的物理文件。而且，因为您从未编译过 First Program 应用，所以 `First Program.app` 文件（即应用本身）缺失是合理的。

## 项目导航器

创建项目后，Xcode 工作区会显示项目导航器。我将在此介绍项目导航器的重要要点，因为您将在本书其余部分的编码示例中频繁使用它。

Xcode 提供大量基于上下文的帮助。每当您好奇某个功能的作用时，尝试在某个区域 Control-单击，您可能会找到带有“帮助”选项的菜单。例如，在图 2-18 中，我在项目导航器中 Control-单击以弹出快捷菜单，从中可以选择“项目导航器帮助”菜单。

![](img/c8314d682c4965b9dbd970a67d5e0ed1_63_0.png)

图 2-18：项目导航器助手。

导航器区是工作区窗口左侧的一个可选区域，您可以借助导航器选择器加载不同的导航器（包括项目导航器）。要隐藏或显示导航器区，请单击工作区工具栏上的左侧视图选择器按钮，如图 2-19 所示。

图 2-19：工作区工具栏上的视图选择器按钮。

![](img/c8314d682c4965b9dbd970a67d5e0ed1_63_1.png)

导航器区包括导航器选择器栏、内容区域和筛选栏。它还可以包含所选导航器特有的其他功能。

项目导航器使您能够添加、删除、分组以及以其他方式管理项目中的文件，或选择文件在编辑器区域中查看或编辑。例如，在图 2-20 中，您可以看到我决定打开所有展开三角形，以便项目导航器显示项目中的所有文件。First Program 中只显示两个文件，因为我创建了一个命令行应用程序——更复杂的应用模板（例如 iOS 或 Mac OS X 应用）会附带更多内容。

![](img/c8314d682c4965b9dbd970a67d5e0ed1_64_0.png)

图 2-20：First Program 项目导航器。

筛选栏使您能够限制显示的内容——例如最近编辑的文件、未保存的文件或文件名。

对于这个简单的命令行应用程序，项目导航器中有三个文件夹：

> **First Program** 包含两个文件和一个文件夹。第一个文件是源代码模块 — `main.m` — 第二个是名为 `First_Program.1` 的文本文件。`main.m` 包含命令行应用程序的源代码，而 `First_Program.1` 是 UNIX 操作系统用于生成应用程序在线手册（即 man page）的文件。文件夹 `Supporting Files` 包含一个文件 — First_Program-Prefix.pch。此文件称为预编译头文件。我将在第 6 章介绍头文件。目前，您只需要知道预编译它们可以显著缩短构建应用程序所需的时间。

Xcode 使用 .m 扩展名来指示 Objective-C 编译器将处理包含 Objective-C 代码的文件。（以 .c 结尾的文件名由 C 编译器处理，而 .cpp 文件由 C++ 编译器处理——是的，Xcode 中实际上也都包含这些。）

- 框架是代码库，包含您通常需要自己编写的大量代码才能创建一个可运行的程序——包括在调试器控制台中显示文本所需的内容。（我知道，您不知道那是什么，但我会在下一节中解释。）通过选择 Foundation 命令行工具模板，您让 Xcode 知道应该将 Foundation.framework 添加到您的项目中，因为它预期您需要 Foundation 框架中的内容才能使用 Foundation 命令行工具。

注意：目前您只使用此框架。稍后，当您开始构建 iOS 和 Mac OS X 应用程序时，将使用其他框架。

- Products 是编译后的应用程序。它包含 First Program。目前，此文件显示为红色，因为找不到该文件（这是合理的，因为您尚未编译项目）。

您可能会注意到，项目导航器中的某些项目看起来像文件夹，但您很快就会发现它们通常不像文件夹那样工作。如果您在 Mac 上（在 Xcode 上下文之外）碰巧打开了 First Program 文件夹，您将看不到 Xcode 窗口中出现的所有“文件夹”。这是因为这些文件夹只是用于帮助组织和查找所需内容的分组。

当您有大量文件时，在 Classes 组和/或 Resources 组中创建子组，甚至创建新组，有助于您查找内容。您可以通过选择“新建项目”→“新建组”来创建子组（甚至新组）。然后，您可以选择一个文件并将其拖动到新组或子组中。我将在第 6 章中更详细地向您展示这一点。

## 构建和运行您的应用程序

如前所述，Xcode 工具栏（参见图 2-21）是您运行应用程序等操作的地方。我在此更详细地说明该过程。

![](img/c8314d682c4965b9dbd970a67d5e0ed1_66_0.png)

流程控件用于定义、选择、运行和停止项目。它们包括以下内容：

- **运行按钮**：单击运行按钮会构建并运行目标——目标是要构建的项目，以及针对当前选定的方案，从项目或工作区中的一组文件构建产品的说明。按住鼠标按钮会打开一个菜单（也可在“产品”菜单中找到），该菜单使您能够运行、测试、分析或剖析您的应用程序。

  - 单击运行按钮时按住各种修饰键可让您选择这些其他运行选项：
    - Control 键：不构建即运行。
    - Shift 键：构建但不运行。
    - Option 键：编辑方案并运行。

- **停止按钮**：在模拟器或设备中终止您的（正在执行的）应用程序。

- **方案菜单**：方案定义了构建目标、构建配置以及要构建的产品的可执行环境等特征。方案菜单使您能够选择要使用的方案和构建目标。（我将在本章下一节中更详细地介绍方案。）

- **断点按钮**：激活或停用所有断点。断点按钮用于开启和关闭断点。（断点告诉 Xcode 在代码中的某个点停止执行——我将在第 8 章中更详细地介绍断点。）

活动查看器通过显示状态消息、构建进度以及有关您的


项目。例如，在构建项目时，Xcode 会更新 Activity 查看器以显示当前所处的进度——以及进程是否成功完成。如果 Activity 查看器中出现 Issues 图标，请单击它以打开 Issues 导航器，并查找有关项目的消息。（图 2-20 中目前不存在任何 Issues，因此你不会在那里看到 Issues 图标。）

工作区配置包括编辑器和视图控件，以及组织者窗口按钮。

## 构建应用

在 Xcode 中构建应用意味着编译项目中的所有源代码文件。当你构建并运行从模板创建的项目时，看到结果真的很令人兴奋（好吧，我有点夸张）。构建和运行应用相对简单；只需按照以下步骤操作：

- 1. 在工具栏的流程控制部分，从方案弹出菜单中选择一个方案。

方案告诉 Xcode 构建产品的用途。方案弹出菜单中的方案指定要构建哪些目标（实际产品）、构建时使用哪种构建配置、测试时使用哪种调试器，以及在设备或模拟器上运行时启动哪个可执行文件。对于这个简单的命令行应用程序，你只能看到一个方案：My Mac 64-bit。

- 2. 选择 Product→Run 来构建并运行应用程序。

你也可以单击工作区窗口左上角的运行按钮。Activity 查看器（之前在图 2-21 中显示过）会告知你构建进度的所有情况，标记任何构建错误（例如编译器错误）或警告，并且（哦，是的）会告诉你构建是否成功。

图 2-22 显示了成功构建和运行的结果。

你可能已经注意到，运行应用时似乎没有发生什么——Xcode 的 Activity 查看器告诉你它已完成运行 First Program，但你怎么知道呢？如前所述，显示区域右下角是控制台窗格，如图 2-22 所示。

![](img/c8314d682c4965b9dbd970a67d5e0ed1_68_0.png)

图 2-22：成功构建和运行。

现在你已经有了第一个可运行的程序，我准备向你解释这一切是如何发生的。

## main.m 中的所有那些内容

你可以通过查看 main.m 文件的内容，看到 Xcode 在创建项目时为你编写的代码。

在项目导航器中，单击 First Program 文件夹下的 main.m 项目。标准编辑器将显示内容。

你刚刚构建并运行的 Objective-C 代码显示在清单 2-1 中。它在控制台窗格中显示了 Hello World！，并让你与几代 C 程序员联系在一起，他们将此作为第一个应用程序来创建和运行。在接下来的几章中，我将剖析该程序中的每一个元素，但目前，重点是让你熟悉 Xcode 和编译器，尽管我会指出一些亮点。

## 清单 2-1：你的第一个程序

```
#import <Foundation/Foundation.h>

int main (int argc, const char * argv[]) {
    @autoreleasepool {
        // insert code here...
        NSLog(@"Hello, World!");
    }
    return 0;
}
```

你看到的第一行告诉编译器包含 Foundation 框架的 Foundation.h 头文件：

```
#import <Foundation/Foundation.h>
```

Foundation 框架提供了诸如数据存储、文本和字符串、日期和时间、对象创建、销毁、持久性以及常见 Internet 协议等基础功能——目前你可能对这些一无所知。但请放心，当你读完本书时，你不仅会理解它们，还会欣赏它们。Foundation 框架提供了常用功能，这些功能不属于你在编写应用程序时与 Objective-C 并肩使用的 Objective-C 语言。毕竟，没必要在每个程序中都重新实现程序员需要的所有常见功能（例如在调试器控制台中显示文本）。

程序访问框架的方式是通过头文件，我将在第 6 章中解释这些机制。

清单中的下一行开始定义 main 函数：

```
int main (int argc, const char * argv[])
```

正如我在第 1 章中解释的，函数是一组整齐打包在一起以执行任务的指令。main 是所有函数的母亲，是所有 Objective-C 程序开始执行的地方——main 中包含的指令始终是 Objective-C 程序中首先执行的指令。所有 Objective-C 程序都有一个 main。但是，当你开始使用框架时，你实际上不会意识到这一点，因为所有启动内容都在框架内处理。但目前，这就是你的起点。

代码中 main 后面跟着：

```
(int argc, const char * argv[])
```

这些是函数参数，我将在第 5 章和第 7 章中介绍。目前请忽略它们。

在 main 之前，你还会看到另一个术语 int。函数可以向其调用者返回数据。例如，函数 howOldAreYou 将年龄作为 int 返回，正如你在第 4 章中会发现的，int 是 Objective-C 中表示整数的官方术语。

在函数参数之后，你可以找到用花括号 ({}) 包围的 main 函数体。函数执行时所做的操作都包含在这些花括号内。第一条语句

```
@autoreleasepool {
```

这与内存分配和管理有关，直到第 13 章你才需要知道。该语句将其余代码语句包围在另一组花括号内。

现在，探索这条语句

```
NSLog(@"Hello, World!");
```

它所做的就是在调试器控制台上显示（或打印，如果你喜欢的话）Hello World！。首先，NSLog 是一个函数，就像 main 一样。它内部是一个字符串（存储多个非数字字符的变量称为字符串）：

```
@"Hello, World!"
```

引号前面的 @ 符号告诉编译器这不是一个 C 字符串。它实际上是一个名为 NSString 的 Cocoa 对象，具有许多功能，包括能够将“数值”字符串（如“42”）转换为其数值（42）以便在计算中使用，以及能够与另一个字符串进行比较。我稍后会详细介绍这个对象，但你现在可以使用它来了解如何在 Objective-C 中使用字符串。

NSLog 实际上用于记录错误消息，而不是作为应用程序的输出函数。这就是为什么输出是发送到调试器控制台。但由于调试器控制台非常方便，你可以使用它来显示程序的输出，直到在第 17 章和第 18 章中添加用户界面（而且很多人，包括我自己，在开发期间都使用它来输出不属于用户界面的程序信息）。

请注意，构建并运行程序时，调试器控制台中显示的内容是：

```
2012-04-22 22:03:50.748 First Program[3046:403] Hello, World!
```

2012-04-22 22:03:50.748 First Program[3046:403] 是一个时间戳和进程 ID，告诉你输出字符串何时以及从何处产生。这里不重要，当我向你展示输出时，我不会包含它——这意味着从现在开始，我将前面的输出显示为

```
Hello, World!
```

当我解释 Objective-C 的各种功能时，你会多次使用这个 `NSLog` 来亲自了解事情是如何工作的，我预计你会相当喜欢它。正如我之前提到的，它是 Foundation 框架的一部分，当你使用 Foundation 命令行工具模板时，它会自动包含进来。如果你不相信我，试着把它去掉，看看会发生什么。

程序的最后一行是 `return` 语句，它结束 `main` 的执行并完成程序：

```
return (0);
```

返回的零值表示我们的程序已成功完成（还记得我之前解释过函数可以返回数据；这里是一个示例）。正如你在第 5 章中看到的，这就是 Objective-C 中 `return` 语句的工作方式。

再次恭喜！你刚刚编写、编译、运行并剖析了你的第一个 Objective-C 程序。

## 根据你的喜好自定义 Xcode

Xcode 有大量选项，其中许多在你拥有相当多的编程经验之前都不会有任何意义，但有些现在值得考虑。因此，我将介绍如何在 Xcode 中设置偏好设置：

- 1. 打开 Xcode 后，选择 Xcode：偏好设置。

- 2. 单击偏好设置窗口顶部的行为选项卡以显示行为窗格。

Xcode 偏好设置窗口刷新以显示行为窗格。





窗格的右侧显示事件窗格（复选标记表示已设置选项的事件），而左侧显示事件的可能操作。

- 3. 在左侧列中选择 Run Generates Output，然后从右侧窗格中调试器左侧的 Debug area 弹出式菜单中选择 Show、Hide 或 If No Output Hide 选项。

此步骤控制运行应用时显示的内容。默认情况下，调试区域中显示调试器的复选框处于选中状态。（有关调试的更多信息，请参见第 8 章。）

- 4. 从左侧列中选择其他选项（例如构建开始、构建生成新问题、构建成功或构建失败），并尝试可用的选项。

您可以将事件与播放声音关联（这是我喜欢做的），或者让事件触发 Xcode 图标在程序坞中上下弹跳。您可以在 Behaviors 窗格中更改许多选项——多到本章无法一一介绍！但请浏览并尝试一下——它们可以让您的生活变得轻松得多。

图 2-23 显示了我在运行暂停时选择的行为。（暂停是指运行命中断点等情况；我将在第 8 章介绍断点。）我喜欢用声音提醒我，以防我正在发呆（submarine 似乎是这里合适的播放声音）。

![](img/c8314d682c4965b9dbd970a67d5e0ed1_72_0.png)

图 2-23 设置行为。

图 2-24 显示了我在构建失败时选择的行为。我也喜欢对这种情况使用声音。我还希望显示 Issue 导航器。（有关 Issue 导航器的价值和用途的更多信息，请参见第 8 章。）我还希望它导航到第一个新问题。

![](img/c8314d682c4965b9dbd970a67d5e0ed1_73_0.png)

图 2-24：为构建失败选择行为。

- 5. 单击偏好设置窗口顶部的下载标签页，然后在分段控件中选择文档。

- 6. 选中“自动检查并安装更新”复选框，然后单击“立即检查并安装”按钮。

此步骤可确保文档保持最新，并使您能够加载和访问其他文档。

- 7. （可选）单击偏好设置窗口顶部的字体与颜色标签页，并使用选项更改工作区主题。

当我感到无聊时，有时会将主题更改为 Midnight 以获得黑色背景。

- 8. （可选）单击偏好设置窗口顶部的文本编辑标签页，并设置文本编辑偏好设置。

我在缩进设置中将缩进宽度设置为 2，以便在一行中尽可能多地显示代码。

- 9. 单击窗口左上角的红色关闭按钮以关闭 Xcode 偏好设置窗口。

## 了解 Xcode 文本编辑器

您用于为 iOS 或 Mac OS 应用程序编写代码的主要工具是 Xcode 文本编辑器。文本编辑器具有许多出色的功能，例如：

- **代码感知：** 输入代码时，您可以让编辑器插入文本来完成 Xcode 认为您即将输入的名称。

使用代码感知非常有用，尤其是如果您和我一样，不记得函数的确切参数是什么。当代码感知处于活动状态（默认情况下处于活动状态）时，Xcode 会使用您输入的文本以及输入文本的上下文，为您即将输入的内容提供完成建议。您可以按 Tab 或 Return 键接受建议。您也可以按 Escape 键显示完成列表。

尝试在编辑器视图中输入 NSL，看看会发生什么。

- **代码折叠：** 使用代码折叠，您可以折叠不正在处理的代码，只显示需要您关注的代码。方法是单击要隐藏的代码左侧的列。

- **文本编辑器导航栏（参见图 2-25）：** 此导航栏为您提供了一种在项目文件中轻松导航的简便方法。这些内容在图 2-25 中显示。随着您的使用，我将对其进行更详细的介绍：
  - **相关文件菜单按钮：** 单击此按钮会显示一个菜单，您可以从中选择 Xcode 认为与您当前正在编辑的文件相关的文件。
  - **后退和前进按钮：** 您可以使用这些按钮在工作过程中浏览编辑器中查看过的不同文件。
  - **项目层次结构按钮：** 当您从项目导航器中选择文件以在文本编辑器中显示时，文件的项目路径会显示在导航栏中。（例如，如果您选择 main.m，您将看到 First Program（项目），接着是 First Program（项目中的文件夹），接着是 main.m，最后是无选择。最后一项是包含光标的函数——如果您单击 main 函数后面花括号内的任何位置，您将看到最后一项更改为 main()。）

- **在单独窗口中启动文件：** 在项目导航器中双击文件名以在新窗口中启动文件。这使得拥有大显示器或多个显示器的用户可以同时查看多个文件。

![](img/c8314d682c4965b9dbd970a67d5e0ed1_75_0.png)

如果您对某个按钮的功能有疑问，只需将鼠标指针放在按钮上方，提示就会对其进行说明。

如果您从未编程过，其中一些信息可能一开始不容易理解。但随着您在阅读本书的过程中编写更多代码，这些信息就会变得清晰。我建议您在阅读第 6 章时，回到本节和接下来的两节。

## 访问文档

与许多开发者一样，您可能会在深入研究某段特定代码时想要了解更多。这时，您就会真正欣赏 Xcode 的快速帮助、头文件访问、文档窗口、帮助菜单和查找工具。使用这些工具，您可以快速访问特定类、方法或属性的文档。

例如，如果您非常想了解更多有关 NSLog 的信息，该怎么办？

### 快速帮助

快速帮助是一个不显眼的窗口，为单个符号提供文档。它会内联弹出，尽管您可以在窗口打开后移动它，将快速帮助用作符号检查器（保持打开状态）。您还可以在 Xcode 偏好设置的文档偏好设置中自定义显示内容。

要获取符号的快速帮助，请按 Option 键并单击文本编辑器中的符号（在此例中为 NSLog：参见图 2-26）。

![](img/c8314d682c4965b9dbd970a67d5e0ed1_75_1.png)

### 符号的头文件

头文件在代码中非常重要，因为它们是查找类声明（包括所有实例变量和方法声明）的地方。（您将在第 6 章了解类和头文件。）要获取符号的头文件，请按 ⌘ 键并单击文本编辑器中的符号（例如，参见图 2-27，其中我按了 ⌘ 然后单击了 NSLog）。

![](img/c8314d682c4965b9dbd970a67d5e0ed1_76_0.png)

图 2-27：包含 NSLog 的头文件。

这也适用于您自己的类。

### 访问快速帮助

您可以按照以下过程快速获取源代码中任何项目的摘要信息：

- 1. 单击隐藏或显示实用程序视图按钮以显示实用程序视图。
- 2. 单击显示快速帮助检查器按钮以显示文本编辑器中所选内容的快速帮助。
- 3. 在文本编辑器中选择 NSLog。

您应该会看到快速帮助显示，如图 2-28 所示。单击快速帮助中的链接将通过组织者窗口的文档面板为您提供更多信息，如图 2-29 所示。

![](img/c8314d682c4965b9dbd970a67d5e0ed1_77_0.png)

图 2-28：NSLog 的快速帮助。

### 帮助菜单

帮助菜单搜索字段还允许您搜索 Xcode 文档，以及打开文档窗口和快速帮助。

您还可以右键单击符号，获取一个弹出式菜单，该菜单提供与帮助菜单中类似的选项。如图 2-30 所示。





![](img/c8314d682c4965b9dbd970a67d5e0ed1_78_0.png)

图 2-29：文档窗口。

![](img/c8314d682c4965b9dbd970a67d5e0ed1_78_1.png)

图 2-30：右键单击 NSLog。

## 查找

Xcode 还可以帮助你在自己的项目中查找内容。通过选择 Edit>Find 可访问的子菜单提供了多种在项目中查找文本的选项。选择 Edit>Find>Find 或按 ⌘-F 会搜索编辑器窗口中的文件。它会打开一个查找工具栏，帮助你导航。

你还可以通过选择 Edit>Find>Find in Project 或按 ⌘-Shift-F 使用查找功能来搜索整个项目。我按了 ⌘-Shift-F，它会打开搜索导航器，如图 2-31 所示。我输入了 NSLog，然后在下拉菜单中选择了 In Project。

![](img/c8314d682c4965b9dbd970a67d5e0ed1_79_0.png)

图 2-31：项目查找。

你可以看到如图 2-32 所示的结果。我在上方窗格中选择了 NSLog (@"Hello, World!");，该文件会在下方窗格中打开。

![](img/c8314d682c4965b9dbd970a67d5e0ed1_80_0.png)

图 2-32：在项目中查找 NSLog。

如果你有一些编程经验，可能也会意识到，关于编译器，你有很多选项。你可以对编译器发出的警告有很大的控制权，还可以将警告转换为错误，以免它们被你忽略（这事谁都可能遇到）。所以请看图 2-32。如果你在项目导航器顶部选择 First Program，就会显示项目信息。如果你点击构建设置标签页，并一直滚动到底部（如我在图 2-33 中所做），到达 Apple LLVM compiler 4.0 - Warnings Policies，就可以看到许多用于随心所欲自定义这些警告的选项的开头。（你可能需要点击 Apple LLVM compiler 4.0 - Warnings Policies 的展开三角形。）你甚至可以让 Xcode 始终将警告视为错误，方法是将 Treat Warnings as Errors 下拉菜单设置为 Yes。

![](img/c8314d682c4965b9dbd970a67d5e0ed1_81_0.png)

图 2-33：构建配置。

## 在网上

随本书提供的网站 URL 为每个章节都有一个文件夹，从第 4 章开始。每个文件夹中都有另一个文件夹，包含为每个章节提供起点的 Xcode 项目——标记为（足够聪明地）Chapter XX Start Here。

同一个章节文件夹中还有一个文件夹，包含每个章节的最终项目版本，标记为 Example XX（第 4 章和第 8 章除外，因为这些章节不适用最终版本），或者在包含多个练习的章节中，你会看到练习被标记为 Example XX A、Example XX B，依此类推。我会在相应章节中解释每个文件夹包含的内容。

如果你想使用网站上的任何内容，必须将其下载到你的 Mac（或任何其他文件夹）才能构建项目。

## 使用示例

我个人的经验，无论是在教学中还是实际操作中，都是：你敲的代码越多——也就是说，实际编写的代码越多——你发现的东西就越多，发现得也越快。

你将从第 5 开始开发一个单一应用程序，最终该应用程序将同时适用于 iOS 和 Mac OS X。这个应用程序说明了你需要了解的所有 Objective-C 编程内容。我会帮助你一步步构建它，很像开发者创建“真实”应用程序的方式。有时，你会输入一些代码，稍后再将其删除。顺其自然。这一切背后都有一种方法，这种方法旨在让你尽快上手，并了解你需要知道的一切，而不会感到不知所措。更重要的是，你不仅会看到如何做某事，还会明白为什么要那样做。

学习本书的最佳方法是先完成第 4 章，然后跟着我一起，在逐章推进的过程中不断为该项目添加内容（并在过程中创建新项目）。如果你不是那种循序渐进的人，或者想要一个全新、最新的项目副本，你可以随时使用网站上每个章节的 Start Here 副本。我确实认为，在已有成果的基础上继续添加更好，也更符合你（和其他开发者）的实际工作方式——常常是前进两步，后退一小步。

最后，尽可能多地进行实验。不要总是听我的；亲自测试，看看改变某些东西会发生什么，并与之互动，直到你真正理解某事的工作原理。我就是这么学习 Objective-C 的，我相信这对你也同样有效。

## Objective-C 中的对象

### 本章内容

- 认识模块的重要性
- 掌握对象
- 观察封装和多态的实际应用
- 完善“可重用代码”的概念

在第 2 章中，你初次接触编程（好了，别再提食物了），在接下来的 15 章中，我会向你展示编写计算机程序所需的一切。虽然你可能觉得这很酷，但不应该仅此而满足。你的目标不应该仅仅是能够使用 Objective-C 编写程序；你的目标应该是使用 Objective-C 编写出优秀的程序。

那么，什么是优秀的程序呢？嗯，显而易见的答案是满足用户需求的程序。虽然这是事实，但这只是答案的一部分。什么也能让程序变得优秀，那就是对其进行修改有多容易。

我想使用我在第 1 章中给你的例子——一个在旅行时跟踪我开支的计算机程序。它会跟踪我的预算，并将外币费用转换为美元。

在开发这个程序的过程中，我将不得不出于三个原因对其进行更改

- 我会想要添加新功能。例如，一开始，程序将处理现金和信用卡交易。我会先让这些功能运行起来，然后最终我会想要添加 ATM 交易，并跟踪我的酒店和机票预订。我希望能够做到这一点，而无需完全重写程序。事实上，我希望能够添加新功能，而无需更改现有程序中的任何内容，并且该功能能够透明地融入程序中。这个术语是 extensible，意思是向现有程序或模块添加功能。

- 我会想要改进或更改功能。一开始，我愿意手动输入汇率。最终，我希望程序能自动为我查找当前汇率。同样，我希望能够做到这一点，而无需对程序做任何更改，只需编写新功能即可。这个术语是 _enhanceable_。这意味着改变现有功能的工作方式。

- 我会想要修复 bug。难以置信的是，bug 总会出现。我希望能够修复它们，而不会破坏其他东西。

更改事物的一个问题是，程序某一部分的微小更改往往会对其余部分产生灾难性的影响。我们大多数人在升级程序或操作系统时都有过类似的经历。我记得一位程序员曾经抱怨道：“但我只改了一行代码”，在对程序进行更改并将其投入生产（未经过完整的测试过程）之后——结果导致整个大型机系统瘫痪。

为了将“只改了一行代码”的副作用降到最低，你需要将程序划分为 _modules_，这样你在一个模块中所做的更改不会影响代码的其余部分。我将此称为 transparency。

一个 _module_ 只是一个自包含的、独立的单元，可以与其他单元组合以完成工作。模块是解决一个相当棘手问题的方案——即使是简单的程序也可能包含数百行指令，你需要一种方法将它们分解为部分，以便于理解。但更重要的是，你希望使用模块，因为它们使程序更容易修改，而正如你所见，你总是需要这样做。

### 并非所有模块都平等

将程序划分为模块的想法与编程本身一样古老，而你知道编程有多古老。我在第 1 章中提到的编程风格（或 _paradigm_）决定了你如何进行划分。

目前你需要关注两种范式，尽管随着经验的增加，你可能会探索其他范式。

函数（或类似的东西）以及函数组，历来一直是模块化的基础。这种将事物划分为模块的方式用于称为 _procedural programming_ 的编程风格或范式。回到我最初举的例子——一个帮助我



追踪我的开支——你会发现诸如“花费美元”或“收取外币”之类的函数，它们将操作交易和预算数据。

然而，在二十一世纪，过程式范式在很大程度上已被面向对象编程所取代，至少对于商业应用程序而言是这样。在 Objective-C（以及其他面向对象语言）中，对象（以及你将看到的它们对应的类）是程序的划分方式。在面向对象程序中，你会发现交易对象和预算对象。

长期以来，关于哪种方式更好——过程式还是面向对象——的争论此起彼伏，双方都指出对方方法的局限性。这里不是重温这场争论的地方。这样做没有价值，因为（a）就所有实际目的而言，这场争论已经支持面向对象编程用于商业应用程序而告终（少数狂热分子除外），以及（b）因为你正在掌握 Objective-C，这是一门面向对象语言。你将在第 5 章和第 6 章中亲自体验这些差异。

但为了让你有个概念，你可以把面向对象程序中的对象看作是为达成目标而协同工作的团队。过程式程序中的函数更像是大型公司（比如通用汽车）或军队的指挥控制结构。哪种更灵活？

那么，让我们继续了解对象。

## 了解对象的行为

面向对象程序由一个互连对象网络组成，本质上是相互调用以解决难题一部分的模块。对象像团队一样工作。每个对象在程序的整体设计中都有特定的角色，并且能够与其他对象通信。对象通过使用消息向其他对象发出请求，要求它们做某事。

面向对象程序员（包括本人在内）将对象视为行动者，并以此方式谈论它们。对象有职责。你要求它们做事情，它们决定做什么，并且以某种方式行事。即使是三明治之类的对象也是如此。例如，你可以告诉面向对象程序中的一个三明治把自己切成两半（哎呀！），或者告诉一个图形画出它自己。

正是这种与现实事物的相似性，赋予了对象大部分的力量和吸引力。你不仅可以用它们来表示现实世界中的事物——一个人、一张飞机预订单、一笔信用卡交易——还可以用它们来表示计算机中的事物，例如窗口、按钮或滑块。

## 发明 Objective-C

Brad Cox（计算机科学家之一）在 20 世纪 80 年代初发明了 Objective-C。他借鉴了 Smalltalk——当时最受欢迎的面向对象编程语言之一——并以此为基础，为（非面向对象的）标准 ANSI C 语言添加扩展，使其变得面向对象。ANSI 是美国国家标准学会（ANSI）为 C 编程语言发布的标准。拥有标准意味着，无论使用什么计算机、操作系统或编译器，指令的作用都不会有任何争议——而且无论在何种环境下都能做到同样的事情。Objective-C 在被选为 NeXTSTEP 开发环境时迎来了重大突破，而 NeXTSTEP 最终成为了你今天在 Mac 上用于为 Mac 和 iOS 设备开发应用程序的开发系统。

但赋予面向对象编程力量的是，对象的定义方式以及它们相互交互的方式，使得实现可扩展性和可增强性的目标相对容易——也就是说，实现良好程序的标志性特征：透明性。这是通过使用面向对象编程语言中的两个特性来实现的：

- **封装**是指庆祝你的对象对其所使用的对象内部工作原理的无知。我妻子完全不知道计算机是如何工作的，但她可以有效地浏览互联网、创建文档以及收发电子邮件。大多数能够成功开车的人都不知道引擎是如何工作的。我将此称为“我不在乎，请别告诉我”的方法。

封装使我能够改变对象履行其职责或行为的方式（可增强性），并向对象添加新职责（可扩展性），而无需干扰使用这些对象的现有代码。对象封装的主要内容之一是它们的数据，虽然这现在可能让你打哈欠，但你将在第 5 章中明白这为什么很重要。它还使得，如你在第 11 章中将看到的，甚至可以透明地添加新对象。

- **多态**是指培养更多“同类事物”。早上穿衣服时，我随便穿上一条牛仔裤和一件黑色 T 恤。就我而言，一件黑色 T 恤和另一件没什么两样，无论它来自 Neiman Marcus 还是 Costco。你的对象不必在意一个对象与另一个对象有何不同，只要该对象能完成请求对象需要它做的事情即可。我将此称为“多来点同类事物”的方法。

面向对象语言中的这一特性使得添加同类型的新对象成为可能，并且程序可以处理它们，而无需对使用它们的代码做任何更改。例如，我可以创建一个处理现金和信用卡交易的程序，然后稍后添加一个 ATM 交易，让程序处理这种新类型的交易，而无需对处理逻辑做任何更改。

考虑到我向你抛出的所有新想法，这通常是大多数人最难立即理解的概念（多态这个名字也没帮上忙），尽管每个人在看到它实际运行后都能明白。我将在本章后面给你一个很好的示例，并在第 11 章中广泛讲解。我向你保证，当你在程序中使用它时，你会奇怪为什么最初会觉得它这么难。

## 在实际中看到概念

阅读关于概念的内容只能让我娱乐很短的时间，非常短的时间，之后我就需要一些具体的例子。我想给你讲一个关于封装和多态如何对我变得真实的故事。

### 封装

我曾（短暂地）住在明尼苏达州的明尼阿波利斯，那里不仅冷，而且非常冷。在那段时间里，我发明了一个设备（至少在我的脑海中），叫做 uPhone——这是一个手持设备（看起来有点像图 3-1），它让我能够在早上离开家之前启动汽车并打开加热器。

![](img/c8314d682c4965b9dbd970a67d5e0ed1_88_0.png)

我愉快地使用着我的 uPhone，直到有一天我的修车工为我找到了一个新加热器，它工作速度快得多，而且消耗的燃油少得多。我有点担心，但他告诉我不用担心；它与我旧的加热器即插兼容——控制方式相同。他所要做的就是把它插上。出乎我意料（对他不是），当他安装好后，我的 uPhone 应用程序仍然以同样的方式工作。你可以在图 3-2 中看到这一点。

![](img/c8314d682c4965b9dbd970a67d5e0ed1_89_0.png)

之所以能这样工作，如你在图 3-2 中所见，是因为我的应用程序（包括 uPhone、uPhone 接口和组件接口）对加热器一无所知。应用程序真正关心的只是加热器开关（汽车加热器控制）。只要它保持不变，一切就都能正常工作。如果我没有使用 uPhone 和组件接口，而是修改了加热器，使得 uPhone 实际上与加热器组件进行交互，那我手头的工作就会困难得多。

为了使你的程序可增强，你希望尽可能少地依赖实现细节。如前所述，这种“我不在乎，请别告诉我”的方法的编程术语是封装。

你所做的是隐藏事情是如何完成的，而不是做了什么。在程序中，这意味着将软件组件的内部机制和数据结构隐藏在定义的接口之后，这样组件的用户（其他软件片段）只需要知道组件做什么，而不必使自己依赖于组件如何完成其承诺的事情的细节。这意味着以下几点：

- 模块的内部机制可以得到改进，而无需对使用它的任何模块做任何更改。





- 组件受到保护，免受用户干涉（比如我试图重新布线加热器）。
- 由于模块之间的相互依赖已尽可能减少，事物变得不那么复杂。

这是模块或对象在面向对象程序中应有的工作方式。你希望对象将对其他对象的了解限制在它们能做什么的范围内——比如打开和关闭。这样一来，如果你更改了某些东西，就不必在成千上万行代码中翻找，去弄清楚程序中的任何代码是否依赖于以特定方式执行某事，然后修改那段依赖代码以适应新的执行方式。对程序员来说，一无所知是一种福气。

### 多态性

我的设备对我工作得非常好，之后我妻子也想要一个。问题是，她有一辆不同类型的汽车，配有不同的加热器控制装置，而我原来的组件接口无法使用。嗯，这次我确实不得不做一些更改，但我所要做的只是更改组件到加热器的接口。我保持 iPhone 接口不变，这也意味着不需要对 iPhone 进行任何更改，如图 3-3 所示。

![](img/c8314d682c4965b9dbd970a67d5e0ed1_90_0.png)

你要寻找的是一种情况：请求者甚至不关心谁接收消息，只要它能得到想要的东西。因此，iPhone 不关心它是将热量消息发送给 1959 年款凯迪拉克、1958 年款科迈罗，甚至是 SSC 终极空气动力 TT，只要它能响应该消息即可。

不同对象以各自方式响应相同消息的这种能力，称为多态性。

封装使你能够忽略事情是如何完成的，而多态性使你能够摆脱执行相同任务的不同对象之间差异的具体细节。在现实世界中，如果你能开雪佛兰，你就能开凯迪拉克或任何其他汽车，只要控制方式大致相同。并不是说 1959 年款凯迪拉克和 1958 年款科迈罗是一样的；如果它们一样，那有什么意义呢？重要的是它们不同，但你可以以相同的方式使用它们。

我过去经常出差并租很多车。你能想象吗，如果每次租不同的车都要花两小时接受培训？在程序中，不同的对象可能以不同的方式执行相同的方法——如果我用现金付款，现金交易对象会从我的预算中减去该金额。如果我使用信用卡，信用卡交易首先必须将我刷卡的外币金额转换为美元，然后再从预算中减去。

### 可重用代码

当人们谈论面向对象编程时，往往会谈论两件事。第一件事就是所有那些酷炫的封装和多态性内容，它们使修改程序变得容易。然后他们谈论重用，以及你可以创建可重用的对象来节省时间和金钱。多年前，你总是听到关于对象存储的讨论，在那里你可以购买能够完成你所需功能的对象。

这本书会教你如何编写可重用代码吗？嗯，这取决于你对“可重用”的理解。如果你仔细想想，当你增强或扩展程序时，你所做的就是重用现有代码，从而本质上创建一个“新”程序。就这个意义上说，答案是肯定的。

正如你将看到的，可重用性的最佳模型存在于你将用于为 iPhone 和 Mac 开发应用程序的框架中。你通过将自己的应用程序功能添加到框架中来重用框架，该框架已经包含可以显示窗口、控件和菜单的代码——即用户界面的全部内容，甚至更多。

我解释了框架设计师所做的一些事情，以使重用他们的框架变得尽可能容易。你会发现，当你在程序中使用相同的原则和技术时，你将在实现所需的可重用性方面迈出巨大的一步，从而使你的程序可增强和可扩展。

## 第二部分

## 说 Objective-C 语言

### 第五波

### 由 Rich Tennant 撰写

![](img/c8314d682c4965b9dbd970a67d5e0ed1_92_0.png)

"我们是来清理代码的。"

### 在本部分中……

既然你已经下载了工具，是时候开始编程了。在本部分中，我将通过先介绍大部分 Objective-C 指令集来帮助你开始，这是你入门所需的。把指令集看作 Objective-C 能理解的单词，以及关于如何将它们组合成句子的一些规则。

我还将向你展示使你能够创建工业级应用程序的语言特性。这就是使你的应用程序适合商业分发的原因。我还会让你快速上手使用一些预打包的功能（框架），这些功能有助于使你的编程任务更加容易。

你将了解一种新语言的词汇概要，但正如你将发现的，例如，这比学习说梵语要容易得多。

## 语言和编程基础

### 本章内容

- 掌握语句
- 使用变量
- 使用运算符执行操作
- 了解如何在代码中进行逻辑决策
- 使用指针访问数据
- 掌握使用常量
- 了解 Objective-C 保留字

正如我在第 3 章中提到的，Objective-C 是标准 ANSI C 的一组扩展。这意味着在某个时候（即本章），你将不得不坐下来了解 C 指令集的基础知识，以及一些不那么鼓舞人心的示例和关于语言基础知识的详细解释——有点像掌握字母表。我知道这一切可能很乏味且极其无聊，尽管当你刚开始时，你别无他法（我们总得在某个时候付出代价）。但是，在你完成本章后，你将通过开发一个“现实世界”应用程序来了解 Objective-C，我保证这（大部分）要有趣得多。所以坚持住。

### 归根结底，关键在于你的语句

归根结底，一切都在于你给计算机的指令。这些指令称为语句。你可以轻松识别语句，因为它以分号结尾，如下所示：

```
NSLog(@"This is a statement");
```

你会发现几种不同类型的语句。在本章中，我向你展示其中两种：

- 变量声明为数据留出空间。它们看起来像这样：

```
int aNumber;
```

声明用于分配内存区域，你可以在其中存储数据。

- 指令，或者说“请这样做”。它们通常如下所示：

```
a = b + c;
NSLog(@"Yo Stella");
```

指令可以包含以下内容：

运算符，即表示操作的符号。例如，前面示例中的 + 是算术运算符。我将在本章中介绍运算符。

函数，即语句组。NSLog、printf 和 main 是函数的示例。我将在第 5 章中介绍函数。

对象，即将方法（类似于函数）和数据组合在一起。我将在第 6 章和第 7 章中介绍对象。

你还会发现其他类型的语句。一种你将使用的语句描述数据的结构（有关数据结构的更多信息，请参见第 5 章）。另一种语句与语言本身有关，例如 typedef，我将在第 5 章中介绍。你还会发现控制语句，例如 if 语句，我将在本章后面的“在代码中进行逻辑决策”部分开始解释。我将在第 9 章中完成该解释，以及循环。

你的程序还会有其他代码行。这些行将包含诸如编译器指令之类的内容，例如

```
@implementation
```

以及预处理器指令（预处理器在编译前由编译器用于展开宏，宏是较长结构的简短缩写），例如

```
#include
```

我将在你需要使用时解释编译器和预处理器指令。

计算机语言实际上与所有其他语言一样，都有语法和语义。因为编译器很乐意给你语法错误，而且你读到的一些内容会使用语义这个术语，我将解释每个术语的含义。





## 语法

语法是指在给定语言中，符号可以以何种方式组合以创建格式正确的语句。想想你在学校里必须掌握的所有语法，你就能很好地理解什么是语法。当编译器无法理解你编写的代码时，就会给你语法错误。

## 语义

但是，即使你的代码在语法（语法上）正确，它仍然可能是无意义的。例如，诺姆·乔姆斯基的

> 无色的绿色观点愤怒地睡觉

在语法上是正确的，但没有意义（至少对我们大多数人来说）。语义是关于意义的，它描述了计算机在使用该语言执行程序时的行为。它描述了你作为操作结果得到的内容：

```
a = b + c;
```

例如，a = b + c 表示将 b 的值加到 c 的值上，而不修改其中任何一个的值，并将结果赋给 a。a 的先前值消失并被新值替换。（我打赌你从未想过高中代数会如此有用。）

语义还描述了一系列操作或语句的结果。例如，名为 computeZimbabweanValue 的函数（我在第 5 章中解释了什么是函数）计算在当前汇率下，你可以用一美元兑换多少津巴布韦元。

当程序不按你预期的方式运行时，你就有语义错误。

## 理解变量的工作原理

计算机中的内存按字节组织。字节是你可以寻址的最小内存量。一个字节可以存储相对少量的数据——一个单字符或一个小整数（通常是 0 到 255 之间的整数）。但是，计算机实际上将字节分组在一起，以创建和操作更复杂的数据，例如整数和浮点数。

变量只不过是指向内存中特定数据（例如数字）的方便名称。

在 Objective-C 中使用变量之前，你必须先声明它，指定你希望它是什么数据类型，并为其命名——称为标识符——并可选地指定一个初始值。下面是一个 Objective-C 语句（即一行代码），其中指定了变量的类型，以及名称和初始值：

```
int anInteger = 42;
```

## 数据类型

当你要求内存存储数据时，编译器需要知道你想要存储什么类型的数据。编译器需要知道这一点，以确定你需要多少内存以及该变量可以如何使用（如何对其进行数学运算是一个例子）。你请求内存的数据类型称为数据类型，这个概念将变得重要，因为你不仅可以使用所谓的内置类型（我将在本节中解释），还可以创建自己的类型（我将在第 5 章和第 6 章中解释）。

虽然你的计算机可以管理的最小内存量是 1 字节，但你将使用的数据类型将从该 1 字节范围到 8 字节（对于你自己的类型或你将使用的框架中定义的一些类型，则更多）。

表 4-1 显示了基本数据类型。

| 类型 | 是什么 | 示例 | 大小，字节 |
|---|---|---|---|
| char | 一个字符 | N 或 g | 1 |
| int | 一个整数——一个整数 | 42, -42, 1234 | 4 |
| float | 单精度浮点数 | 1.99999 | 4 |
| double | 双精度浮点数 | 1.9999999999 | 8 |

图 4-1 说明了分配给 char 和 int 的内存量示例。每个编号的框代表一个字节，每个数字代表该字节在内存中的唯一位置。

![](img/c8314d682c4965b9dbd970a67d5e0ed1_98_0.png)

你还会发现 int 的若干变体，如表 4-2 所示。

| 类型 | 是什么 | 示例 | 大小，字节 |
| :--- | :--- | :--- | :--- |
| short | 一个短整数 | 42, -42, 1234 | 2 |
| long | 一个双短整数 | 42, -42, 1234 | 4 |
| long long | 一个双长整数 | 4398046511104, -2251799813685248 | 8 |

你还会发现 BOOL、void 和 id 等类型，我将在你需要使用它们时进行解释。

除了 float 和 double 之外，每种类型都可以是有符号或无符号的。如果你不指定有符号或无符号，编译器将假设为有符号。

如果你不指定类型，编译器将假设你想要一个 int。例如，你可以使用 signed 和 unsigned 分别表示有符号 int 和无符号 int。

请注意

```
signed anInteger = 42;
```

与

```
int anInteger = 42;
```

相同。

如果是一种 int，数据类型可以容纳的最大值取决于其大小以及它是有符号还是无符号，如表 4-3 所示。

| 大小，字节 | 范围 |
| :--- | :--- |
| 1 | 有符号: -128 到 127<br>无符号: 0 到 255 |
| 2 | 有符号: -32768 到 32767<br>无符号: 0 到 65535 |
| 4 | 有符号: -2147483648 到 2147483647<br>无符号: 0 到 4294967295 |
| 8 | 有符号: -9223372036854775808 到 9223372036854775807<br>无符号: 0 到 18446744073709551615 |

对于浮点数，例如 `float` 或 `double`，你应该考虑 _有效数字_。对于 `float`，有效数字的位数是 7 或 8，而对于 `double`，有效数字的位数是 15 或 16。

## 标识符

如我所说，在 Objective-C 中声明变量时，你不仅指定数据类型，还为其命名——称为 _标识符_——你可以使用该名称来引用变量。考虑我一开始使用的声明：

```
int anInteger = 42;
```

在这种情况下，名称或标识符是 `anInteger`。然后，每当我想引用该变量时，都可以使用 `anInteger`。

在标识符方面，你确实需要遵循一些规则：

- 仅使用字母表中的字母。就你的目的而言，即使你有其他选择，也请使用字母表中的 26 个字母中的一个或多个来命名你的标识符。

- 使用大写字母以帮助可读性。首先使用小写，但就像我对 `anInteger` 所做的那样，如果有助于可读性并更好地描述变量，请在名称中使用大写字母。务必为变量命名以描述它们，这样你的代码会更具可读性。

![](img/c8314d682c4965b9dbd970a67d5e0ed1_99_0.png)

- 避免使用 Apple 或 Objective-C 使用的单词。还要注意，名称不能与 Apple（在框架中）或 Objective-C 使用的任何单词匹配。我在本章末尾包含了一份保留字列表，但不用担心，如果你犯了错误，编译器会通知你。命名通常不是编程中的主要挑战之一（我这么说很容易），过一段时间你就会掌握诀窍。

- 注意大小写。哦，是的，这一点非常重要：Objective-C 语言是区分大小写的语言。这意味着用大写字母写的标识符与同名但用小写字母写的标识符不等价。因此，例如，karl 变量与 KARL 变量或 kArL 变量不同。这些是三个不同的变量标识符。

## 初始化

在声明中，你不仅指定类型和名称，还可以指定初始值——如下面的声明所示：

```
int anInteger = 42;
```

看看等号；它不是你可能认为的那样。大多数人大约在一年级时就认识等号，但这里的等号不仅仅如此。事实上，等号是一个运算符，更具体地说是赋值运算符。它是一条指令，告诉计算机将我称为 anInteger 的那部分内存设置为 42 的值。

指定初始值称为初始化，并且不是必需的。例如，

```
int anInteger;
```

工作正常。将保留内存，但你不能指望值会是什么。当然，有时你不在乎，例如当你打算使用该变量来保存后续操作的结果时。

我还可以通过以下方式声明两个变量：

```
int anInteger1, anInteger2;
```

在这种情况下，我为两个 int 保留了空间：anInteger1 和 anInteger2。

最后，请注意语句末尾的分号。每个语句末尾都需要分号。因为一条指令可以跨越多行，



分号是告诉编译器你已完成指令的方式。

总而言之，我一直在解释的声明是一项申请内存的请求，用于保存 int 数据类型，你可以使用名称 anInteger 来引用它，其初始值为 42，如图 4-2 所示。内存位置 32 仅用于说明目的。但我将在本章后面讨论指针时，在“使用指针访问数据”这一节中再次使用此示例。

![](img/c8314d682c4965b9dbd970a67d5e0ed1_101_0.png)

## 使用运算符发出指令

运算符对数据执行操作（对数据做某些事情），这使你能够真正对那些讨厌的变量做点什么。如我在第 1 章中解释的，运算符是你将使用的基本构建块之一。

在本章中，我将介绍你需要使用的运算符。可供你使用的运算符相当多，但如果你上过小学，其中大多数都会很熟悉。

## 真正了解运算符（以及其他一切）在 Objective-C 中的工作原理

在开始编码之前，我想帮助你了解阅读本章及本书其余部分的最佳方式。输入代码不应被视为打字练习。当你输入每一行时，应该思考执行该行代码后会发生什么。然后在构建项目后，你应该检查自己的预期是否正确。如果正确，太好了；你可以继续。如果不正确，你应该重新阅读解释，直到确定自己理解为止。在本章的大部分内容中（少数例外除外），这不会成为问题。但是，有时执行代码的结果并不明显，或者你可能不确定自己是否完全理解刚才读到的内容。我鼓励你（我实际上也会不停地唠叨）编写使用我所解释内容的代码，即使我没有让你在正式练习中这样做，以确保你理解它。

事实上，贯穿本书的一个主题是代码、代码、代码。我个人的经验以及教学经验表明，你敲代码越多（即实际编写的代码越多），你就越理解，理解得也越快。（我知道我之前说过，但以防你觉得我不是认真的，我再说一遍。）

## 使用算术运算符

使用卑微（或可爱，取决于你的观点）的 int，我来看看你可以执行的各种操作。

![](img/c8314d682c4965b9dbd970a67d5e0ed1_102_0.png)

在第 2 章中，你创建了一个名为 First Program 的项目。你可以在本章继续使用该项目，也可以从随本书附带的网站复制它（例如，复制到桌面）。你可以在第 4 章文件夹中的 Chapter 4 Start Here 文件夹里找到它。

要使用该项目开始编写代码，请执行以下步骤：

- 1. 转到 Xcode 项目窗口，在项目导航器窗格中，单击 First Program 旁边的三角形以展开文件夹。
- 2. 从 First Program 文件夹中，选择 First Program.m —— 这包含 main 函数。

文件内容出现在 Xcode 编辑器的主显示窗格中。

- 3. 查找以下代码行：

```
#import <Foundation/Foundation.h>
int main (int argc, const char * argv[]) {
@autoreleasepool {
// insert code here...
NSLog(@"Hello, World!");
}
return 0;
}
```

![](img/c8314d682c4965b9dbd970a67d5e0ed1_102_1.png)

在本书的某些情况下，你会看到语句跨两行。我之所以这样做是为了让代码适应页面；你应尽可能只使用一行。这对于字符串尤其重要，如果字符串跨两行，会报错，除非你告诉编译器你就是这么想做的。我将在本章后面的“使用常量”一节中向你展示如何让单个字符串跨多行。

- 4. 删除加粗、斜体下划线代码（你不需要内存管理功能）。

```
#import <Foundation/Foundation.h>
int main (int argc, const char * argv[]) {
    @autoreleasepool {
        // insert code here...
        NSLog(@"Hello, World!");
    }
    return 0;
}
```

你的编辑器窗口应该如图 4-3 所示。在本章剩余部分中，我将使用这种格式。所以当我告诉你从空 main 函数开始时，我的意思是这个。

![](img/c8314d682c4965b9dbd970a67d5e0ed1_103_0.png)

图 4-3
空
main
函数。

- 5. 在第一个大括号之后、return 0; 语句之前输入以下代码行：

```
int a;
int b;
int c;
a = 1;
b = 2;
c=a+b;
```

```
NSLog (@"a + b = %i", c);
NSLog (@"a + b = %i", a + b);
NSLog (@"a still = %i", a);
NSLog (@"b still = %i", b);
```

输入完成后，你的代码应与图 4-4 所示完全一致。

记住，我说过变量应该有描述性，但有时候除外，而这正是那些时候之一。你还会在循环等地方使用 i 和 n 这样的单字母变量（我将在第 9 章介绍循环）。

![](img/c8314d682c4965b9dbd970a67d5e0ed1_104_0.png)

如我所说，这些练习的目的是确保你理解我所解释的内容。在输入代码时，你应该思考每行代码的结果会是什么，然后构建程序并使用输出来确认你的理解。为此，我想回顾你刚才所做的：

- 1. 你声明了三个变量 a、b 和 c（它们未初始化，所以你不知道它们的值是什么）：

```
int a;
int b;
int c;
```

- 2. 你为 a 和 b 赋值：

```
a = 1;
b = 2;
```

如前所述，赋值是一个运算符，它告诉计算机将 a 表示的内存区域设置为 1，将 b 表示的内存区域设置为 2。

- 3. 你将 a 和 b 相加，然后将结果赋值（放置）到 c 中：

```
c=a+b;
```

这样做，你刚刚使用了另一个算术运算符，即加法运算符（赋值运算符是第一个）。你可以使用五个算术运算符，如下列表所示：

- `+`: 加法
- `-`: 减法
- `*`: 乘法
- `/`: 除法
- `%`: 取模

在编程语言中，a + b 是一个表达式。表达式是变量、运算符（以及我将在第 5 章和第 6 章中分别解释的函数和消息）的组合，可以有一个值。计算该值称为求值表达式。

虽然也许不明显，但像 42 这样的数字或像 a 这样的变量也被视为表达式，因为两者都有值。

在语句 c=a+b 中，c 和 = 之间以及任何其他标识符或运算符之间都没有空格。通常，如果编译器能理解你的意思，就不需要空格（不过，如我一样，你可以随意使用它们来提高可读性）。在这种情况下，编译器可以识别运算符，因此不需要空格。

- 4. 你显示了结果：

```
NSLog (@" a + b = %i", c);
```

NSLog 使你能够在调试器控制台中显示内容（有关在调试器控制台中显示的更多信息，请参见第 2 章）。

在 NSString 中（如果不熟悉，请再次参阅第 2 章），你使用 % 字符作为值的占位符，其后的字符指示值的类型。这称为字符串格式说明符。因此，在表达式中

```
(@" a + b = %i", c)
```

%i 是一个字符串格式说明符，它表示用闭合引号和逗号（", "）之后看到的值来替换我。在这里是 c，并将 c 显示为整数（i）。如你所见，你在要显示的字符串后跟一个逗号，然后跟一个要替换的列表，顺序与字符串中指定的顺序相同。

支持的字符串格式说明符是为 ANSI C 函数 `printf()` 定义的格式说明符，外加用于任何对象的 `%@`。以下是一些字符串格式说明符：

- `%i`: 有符号 32 位整数（`int`）
- `%u`: 无符号 32 位整数（`unsigned int`）
- `%f`: 64 位浮点数（`double`）

你可以通过在 Mac 或 iPhone 开发者中心网站的“搜索 ADC”字段中输入 **字符串格式说明符**，然后选择文档“String Format Programming Guide for Cocoa：字符串格式说明符”来找到所有字符串格式说明符。

- 5. 你在 `NSLog` 函数中执行了计算并显示了结果：

```
NSLog (@" a + b = %i", a + b);
```

尽管你在 `NSLog` 函数中执行了计算 `a + b`，但使用你一直在使用的算术运算符时，用作 *操作数* 或 *参数* 的变量（例如 `a` 和 `b`）的值并未改变。为确保你理解这一点，你显示了 `a` 和 `b`，以确保它们仍然相同：

```
NSLog (@" a still = %i", a);
NSLog (@" b still = %i", b);
```

这是你应该做的一个好示例，以确保你理解某事物的工作原理——显示一行代码的结果。在这种情况下，你想确保你理解在表达式 `(@" a + b = %i", a + b)` 求值后，变量 `a` 和 `b` 会发生什么。

但是，如你不久将看到的，有些运算符确实会更改其操作数的值，当你遇到它们时，我一定会指出。

审查结束后，你就可以构建并运行应用程序了。为此，只需单击项目窗口工具栏中的运行按钮。项目窗口的状态栏会告诉你有关构建进度、构建错误（例如编译器错误）或警告的所有信息——以及（哦，是的）构建是否成功。

你的结果应与图 4-5 所示一致。如果你在第 2 章中更改了 Xcode 偏好设置，调试器控制台将自动显示。否则，你需要自己单击隐藏或显示调试区域视图按钮，或按 Shift-⌘-C 来打开它。





![](img/c8314d682c4965b9dbd970a67d5e0ed1_107_0.png)

图 4-5: 构建程序后的调试器控制台。

既然你已经编写完第一个真正的程序，我想向你展示一些关于其他算术运算符的内容。

从一个空的 main 函数开始（删除你输入的代码），然后执行以下操作：

- 1. 在第一个花括号和 return 0; 语句之间输入以下代码行：

```
int a;
int b;
int c;

a = 2;
b = 3;

c = a % b;
NSLog (@"a %% b = %i", c);
c = b % a;
NSLog (@"b %% a = %i", c);
c = a % a;
NSLog (@"a %% a = %i", c);
c = a % b;
NSLog (@"a %% b = %i", c);
c = b + a;
NSLog (@"b + a = %i", c);
c = b - a;
NSLog (@"b - a = %i", c);
c = a - b;
NSLog (@"a - b = %i", c);
c = b - a;
NSLog (@"b - a = %i", c);
c = a * b;
NSLog (@"a * b = %i", c);
c = a + b + 5;
NSLog (@"a + b + 5 = %i", c);
c = a - (b + 5);
NSLog (@"a - (b + 5) = %i", c);
c = (a * b) + 5;
NSLog (@"(a * b) + 5 = %i", c);
c = b / a;
NSLog (@"b / a = %i", c);
c = a / b;
NSLog (@"a / b = %i", c);
c = b / a;
NSLog (@"b / a = %i", c);
```

到现在为止，编写代码来确保你理解算术运算符对你来说应该已是家常便饭，也许有点无聊；你可能在想，“这就是算术！”没错，但在计算机上进行算术运算时，有些事情并不那么明显。看看你刚才输入的一些代码，其执行结果可能会让你惊讶。

例如，一个你可能没怎么用过（甚至从未用过）的运算符是 % —— 取模运算符。它并非表面上看起来那样，是一个百分比计算。% 运算符的结果是第一个操作数除以第二个操作数的整数除法余数（如果第二个操作数的值为 0，% 的行为是未定义的）。

```
c = a % b;
NSLog (@"a %% b = %i", c);
```

结果为

a % b = 2

以及

```
c = b % a;
NSLog (@"b %% a = %i", c);
```

结果为

b % a = 1

最后

```
c = a % a;
NSLog (@"a %% a = %i", c);
```

结果为

```
a % a = 0
```

由此可见，a 除以 b（即 2 除以 3）的余数是 2。同样，3 % 2 的余数是 1。但是，2 除以 2 没有余数，因此取模结果为 0。尝试为 a 和 b 赋几个其他值，编译代码看看会发生什么。

取模运算符有时很有用（例如，你可以用它来判断一个数是奇数还是偶数，或者是否是另一个数的倍数），但它只适用于整数。注意，显示结果的 NSLog 语句中有两个 %。这是因为 % 也是一个控制字符，正如你刚才所见（它告诉 NSLog 函数，后面跟着的是格式信息），所以如果要显示一个 %，必须使用 %%。

查看以下语句：

```
c = a + b;
NSLog (@"a + b = %i", c);
c = b - a;
NSLog (@"b - a = %i", c);
c = a * b;
NSLog (@"a * b = %i", c);
c = b / a;
NSLog (@"b / a = %i", c);
c = a % b;
NSLog (@"a %% b = %i", c);
```

如你所料，使用算术运算符 + 和 * 时，操作数的顺序无关紧要，尽管在编程时，最好不要做太多假设。

接下来，查看以下内容：

```
a * b + 5 = 11
a * (b + 5) = 16
(a * b) + 5 = 11
```

如果括号在高中时曾让你感到棘手，这里有一个机会让你弥补过来。如前面的代码所示，括号决定了运算执行的顺序。在 Objective-C 中，* 和 / 的优先级高于 + 和 -，这意味着除非另有指示，否则编译器会生成先执行乘法和除法、再执行加法和减法的代码。这就是为什么 a * b + 5 = 11。通过使用括号，你可以强制先执行加法：a * (b + 5) = 2 * (3 + 5) 等于 16。

- 2. 单击项目窗口工具栏上的 Run 按钮来构建并运行应用程序。

从今以后，我只会让你这样做，不过你也可以随时按 ⌘-R，或如果喜欢的话选择 产品→运行。

你在调试器控制台中的结果应如下所示

```
a % b = 2
b % a = 1
a % a = 0
a + b = 5
b + a = 5
a - b = -1
b - a = 1
a * b = 6
a / b = 0
a * b + 5 = 11
a * (b + 5) = 16
(a * b) + 5 = 11
b * a = 6
a / b = 0
b / a = 1
```

你可能得到意外结果的地方在于你预测 a / b 和 b / a 时。你发现的结果如下：

```
a / b = 0;
b / a = 1;
```

为什么 2 除以 3 等于 0，更不用说 3 除以 2 只等于 1？如前所述，int 是整数。如果你想要小数，需要这样声明，这就是 float 的用途。

## 回到变量 — 浮点数

如果你希望在算术计算结果中看到小数位，将使用的类型是 float 和 double：

- 1. 删除之前的示例，在项目中输入以下内容：

```
float a;
float b;
float c;

a = 2;
b = 3;
.
.
.
NSLog(@"a + b = %i", a + b);
NSLog(@"a - b = %i", a - b);
NSLog(@"a * a = %i", b - a);
NSLog(@"a * b = %i", a * b);
NSLog(@"a / b = %i", a / b);
NSLog(@"a * b + 5 = %i", a * b + 5);
NSLog(@"a * b / b = %i", a / b);
NSLog(@"b / a = %i", b / a);
```

为了省去你一些输入，我将像之前向你展示的那样，直接在函数中进行计算。

- 2. 单击项目窗口工具栏上的 Run 按钮来构建并运行应用程序。

你应在调试器控制台中看到以下结果（或类似结果）：

```
a + b = 1649899712
a - b = 0
b - a = 0
b * a = 0
a * b = 0
a / b = 5
a / b = 0
b / a = 0
```

你感到惊讶了吗？之所以得到这个结果，是因为我没有让你更改 NSLog 语句中结果的格式化方式（还记得第一个示例中的字符串格式说明符吗）。在你刚才输入的代码中，你指定结果是 int（请参见下一行中以粗体显示的 %i）：

```
NSLog (@"a * b + 5 = %i", a * b + 5);
```

计算机只是遵循你的指示，对 int 做它应该做的事。我让你这样做是因为这是一个常见错误，也是许多初学者程序员感到非常困惑的根源（另请参见第 19 章中关于创建“纸质”踪迹的调试提示的相关讨论）。

另请注意图 4-6 中的编译器警告。第一个警告可能会有所帮助，如果你意识到自己本想使用变量却没有使用。这里只是我方面的粗心大意（实际上我想说明这一点）。其余警告告诉你，你正在使用用于 int 的格式化符，但提供的参数是 double。

![](img/c8314d682c4965b9dbd970a67d5e0ed1_111_0.png)

图 4-6 编译器警告。

为了正确显示计算结果并消除烦人的编译器警告，请执行以下操作：

- 1. 删除之前的示例，这次输入以下内容：

```
float a;
float b;
// float c;

a = 2;
b = 3;

NSLog (@"a + b = %f", a + b);
NSLog (@"a - b = %f", a - b);
NSLog (@"b - a = %f", b - a );
NSLog (@"a * b = %f", a * b);
NSLog (@"a * b = %f", a * b);
NSLog (@"a * b + 5 = %f", a * b + 5 );
NSLog (@"a / b = %f", a / b);
NSLog (@"b / a = %f", b / a);
```

NSLog 函数中的字符串格式说明符 %f 告诉函数显示一个 double——这或多或少是 Mac 上浮点数的标准。区别在于，float 只有 7 或 8 位有效数字，而 double 则有 15 或 16 位。

虽然在我将向你讲解的示例中你不会看到注释（因为我在文本中详细描述了正在发生的事情），但在你自己的代码中使用注释很重要。要让编译器将某内容视为注释，请使用两个正斜杠：

```
// float c;
```

// 右侧的任何内容都是注释，即使它与指令、声明或其他内容位于同一行上（在 Xcode 中也会变成绿色），如下一行所示：

```
double a = 4.2; //This is treated as a comment
```

你也可以通过以 /* 开头并以 */ 结尾来注释掉大块代码。要小心，这些块不能嵌套。如果你尝试编译以下代码，even more stuff 行将不会被视为注释。自己去试试看。你会发现 even more stuff 不会变成绿色，并且在构建时会收到编译器错误：

```
/* some stuff
/* some more stuff */
even more stuff */
```

大量注释你的代码至关重要。使用真实的解释来说明某个东西的作用，以及你为什么以这种方式编写代码。你做了什么以及为什么这样做，不仅对阅读你代码的其他人来说可能不明显，甚至对几天后的你自己来说也不明显。





- 2. 单击项目窗口工具栏上的“运行”按钮，以构建并运行应用程序。

您应该在调试器控制台中看到以下结果：

```
a + b = 5.000000
a - b = -1.000000
b - a = 1.000000
a * b = 6.000000
a * b + 5 = 11.000000
a / b = 0.666667
b / a = 1.500000
```

这次您得到了预期的结果。

浮点数可以用以下方式表示：

```
double a = 4.2;
double b = 4.2e1;
double c = 4.2e-1;
```

以下代码将显示 a、b 和 c：

```
NSLog (@"a = %f, b = %f, c = %f", a , b, c);
```

您得到的是

```
a = 4.200000, b = 42.000000, c = 0.420000
```

如果要指定要显示的有效位数，只需在 % 和 f 之间使用一个小数点和一个数字，即 %.2f，如下所示：

```
NSLog (@"a = %.2f, b = %.2f, c = %.2f", a , b, c);
```

这将显示

```
a = 4.20, b = 42.00, c = 0.42
```

## 按位运算符

在计算机中，您的数据实际上以 1 和 0 存储，这对应于所谓的位。事实上，您进行的基本计算采用的是所谓的二进制算术。

我将把二进制算术留给您，读者，作为练习。虽然我觉得它很有趣，但您可能不感兴趣，而且大多数程序员通常不需要知道它。如果您需要理解它，就在需要时理解它；我总是这样说。

不过，如果您理解它，则有几个可用于位级操作的运算符。表 4-4 描述了这些按位运算符。

| 运算符 | 作用 |
|---|---|
| & | 按位与 |
| \| | 按位或（包含或） |
| ^ | 按位异或 |
| ~ | 一元取反（位反转） |
| << | 左移 |
| >> | 右移 |

## 复合赋值运算符

我喜欢这个功能。它使您能够计算并将值赋给变量。表 4-5 描述了复合赋值运算符。

| 运算符 | 作用 |
|---|---|
| += | 加法 |
| -= | 减法 |
| *= | 乘法 |
| /= | 除法 |
| %= | 取模 |
| &= | 按位与 |
| \|= | 按位或（包含或） |
| ^= | 按位异或 |
| <<= | 左移 |
| >>= | 右移 |

为确保您了解复合赋值运算符的工作原理，您应该编写一些示例：

- 1. 从空的 main 函数开始，输入以下代码：

```
int a;
int b;
//Float c;

a = 2;
b = 3;

NSLog (@"a += b = %i", a += b);
NSLog (@"a now = %i", a );

a = 2;
NSLog (@"a -= b = %i", a -= b);
a = 2;

NSLog (@"a *= b = %i", a *= b);
a = 2;

NSLog (@"b /= a = %i", b /= a);
b = 3;
NSLog (@"b %%= a = %i", b %= a);
b = 3;
NSLog (@"a *= b + 2 = %i", a *= b + 2);
```

我之前曾指出，算术运算符不会更改其操作数的值。然而，复合赋值运算符会更改第一个操作数的值（运算符名称中的“赋值”一词已经给出了提示）。您使用复合赋值运算符，通过对变量中当前存储的值执行操作来修改该变量的值。例如，

```
a += b
```

这表示您想要获取 b 的值，将其加到 a，并将结果存储在 a 中。这等同于

```
a = a + b;
```

这里的结果是您所期望的，但我要提请您注意最后一条语句：

```
NSLog(@"a *= b + 2 = %i", a *= b + 2);
```

复合赋值将赋值运算符右侧的所有内容视为加了括号。这意味着 a *= b + 2 等同于 a = a * (b + 2)，而不等同于 a = a * b + 2。

- 2. 单击项目窗口工具栏上的“运行”按钮，以构建并运行应用程序。

您应该在调试器控制台中看到以下内容：

```
a += b = 5
a now = 5
a -= b = -1
a *= b = 6
b /= a = 1
b %= a = 1
a *= b + 2 = 10
```

为了避免输入，不惜一切；这是我的座右铭。正如您所见，一组复合赋值运算符还允许您使用按位运算符。

## 自增和自减运算符

这些运算符也是我最喜欢的运算符之一，因为它们提供了另一种避免输入的方法。它们被称为自增运算符 (++) 和自减运算符 (--)。它们分别将变量中存储的值增加或减少 1。它们分别等同于 +=1 和 -=1。不过，使用它们可能有点棘手。

![](img/c8314d682c4965b9dbd970a67d5e0ed1_116_0.png)

当用于指针时，自增和自减运算符会按被引用对象的大小递增或递减指针。本章后面将在“通过指针访问数据”一节中向您介绍指针。

为了发现理解自增和自减运算符细微差别所需的重要内容，您应该编写以下示例。在查看输出之前，看看您能否预测结果：

- 1. 从空的 `main` 函数开始，输入以下代码：

```
int a;
int b;
a = 2;
b = 3;
NSLog (@"a++ = %i", a++);
NSLog (@"a now = %i", a);
NSLog (@"a = %i", a);
NSLog (@"++a = %i", ++a);
NSLog (@"a now = %i", a);
a = 2;
NSLog (@"a-- = %i", --a);
NSLog (@"a now = %i", a);
```

您将看到差异，具体取决于将 ++ 放在变量之前还是之后。运算符的位置决定执行操作的时间。有时您不在意，但在其他情况下，执行操作的时间可能很重要。

当它作为后缀时，如 a++，变量 a 中存储的值会在表达式 a++ = %i 求值后增加。当 ++ 作为前缀时，如 ++a，变量 a 的值会在表达式 ++a = %i 求值前增加。请注意差异：

```
NSLog (@"a++ = %i", a++);
```

在这种情况下，a 替换字符串中的 %i 并显示 2。之后，a 会递增：

```
NSLog (@"a now = %i", a );
```

如您将看到，它变为 3。

在接下来的一系列语句中，a 被重新赋值为 2，但在此情况下，a 在替换字符串中的 %i 之前递增，因此显示 3：

```
a = 2;
NSLog (@"++a = %i", ++a);
```

如我所说，有时操作发生的时间无关紧要，但当它重要时，确实非常重要。

- 2. 单击项目窗口工具栏上的“运行”按钮，以构建并运行应用程序。

调试器控制台中的输出应如下所示（请记住，每个运算符之后，您都会将 a 重置为 2）：

```
a++ = 2
a now = 3
++a = 3
a now = 3
a-- = 2
a now = 1
--a = 1
a now = 1
```

## 逗号运算符

逗号运算符 ( , ) 使您能够在只期望一个表达式的地方使用两个或多个表达式。它先求第一个操作数（通常是一个表达式）的值，然后丢弃结果。接着求第二个操作数的值并返回该值。显然，您只会在第一个操作数的求值会改变第二个操作数中的某些内容时才想使用它。

例如，代码

```
int a;
int b;

a = (b = 3, b + 2);
NSLog (@"a = (b = 3, b + 2) = %i", a);
NSLog (@"b = %i", b);
```

产生以下输出

```
a = (b = 3, b + 2) = 5
b = 3
```

在表达式 (b = 3, b + 2) 中，逗号运算符首先求 b = 3 的值，使 b 的值变为 3。然后求第二个操作数的值，将 2 加到 b，这导致逗号运算符返回 5。最后，a 被赋值为该结果，即 5。因此，最终变量 a 包含值 5，而变量 b 包含值 3。

## 强制类型转换运算符

强制类型转换运算符 (( )) 使您能够将一种类型转换为另一种类型：

```
int i;
float f = 42.9;
i = (int)f;
```

前面的代码将浮点数 42.9 转换为整数值（42）；小数部分被丢弃。在这里，强制类型转换运算符是 (int)。

如您将看到，当您开始使用对象和类时，您会熟悉这一点（例如，您将使用它来告诉 Objective-C 向对象发送的消息中的参数类型）。

## sizeof 运算符

如果您好奇变量实际使用多少内存（并不一定是不信任我，而是喜欢亲自验证事情），您可以使用 sizeof 运算符来确定大小。





![](img/c8314d682c4965b9dbd970a67d5e0ed1_119_0.png)

你可以通过以下操作自行发现变量占用多少内存：

- 1. 从一个空的 main 函数开始，输入以下代码：

如前所述，在本书的某些情况下，你会看到语句分两行书写。我之所以这样做，是为了让代码适应页面宽度；只要可能，你应该只使用一行。这一点对字符串尤其重要，如果字符串分两行，会报错，除非你告诉编译器你就是想这么做。这一点在下面的代码中尤其相关。如前所述，我将在本章后面的“使用常量”部分展示如何将单个字符串分多行书写。

```
// %lu tells the compiler to expect an unsigned long
NSLog(@"A char = %lu bytes", sizeof(char));
NSLog(@"An unsigned char = %lu bytes",
      sizeof(unsigned char));
NSLog(@"A short = %lu bytes",
      sizeof(short));
NSLog(@"An unsigned short = %lu bytes",
      sizeof(unsigned short));
NSLog(@"An int = %lu bytes", sizeof(int));
NSLog(@"An unsigned int = %lu bytes",
      sizeof(unsigned int));
NSLog(@"A long = %lu bytes", sizeof(long));
NSLog(@"An unsigned long = %lu bytes",
      sizeof(unsigned long));
NSLog(@"A long long = %lu bytes", sizeof(long long));
NSLog(@"An unsigned long long = %lu bytes",
      sizeof(unsigned long long));
NSLog(@"A float = %lu bytes", sizeof(float));
NSLog(@"A double = %lu bytes", sizeof(double));
// There is no unsigned float or double
```

- 2. 单击项目窗口工具栏上的“运行”按钮，构建并运行应用程序。

你很快会在调试器控制台中看到以下内容：

```
A char = 1 bytes
An unsigned char = 1 bytes
A short = 2 bytes
An unsigned short = 2 bytes
An int = 4 bytes
An unsigned int = 4 bytes
A long = 8 bytes
An unsigned long = 8 bytes
A long long = 8 bytes
An unsigned long long = 8 bytes
A float = 4 bytes
A double = 8 bytes
```

如果到目前为止你还没有被无聊到要死，那更是好事。我基本上已经讲完了真正枯燥的部分（至少与你从下一章开始发现的更有趣的内容相比），所以请坚持一下。

是时候进入在第 5 章开始实战应用之前你需要知道的最后两个运算符了——逻辑运算符和关系运算符。接下来的部分还将简要讨论 if 语句，它能让你在代码中做出一些逻辑决策。（我会在第 9 章中介绍更多在代码中做决策的方法。）现在事情开始变得有趣了——嗯，至少我是这么认为的。

## 在代码中做出逻辑决策

编程时，你可能需要在代码中做出一些决策。如果用户刚刚点击了一个按钮，那是不是意味着我应该播放 Pink Floyd 的“The Wall”，或者 Barry Manilow 精选集中的某首歌曲？有许多控制结构可供你使用，以便做出这类决策。在接下来的章节中，我将介绍其中一种，即 if 语句。（我会在第 9 章中介绍其余内容；令人惊讶的是，你实际上可以在不做任何决策的情况下走得很远。）

一般来说，控制结构使用关系运算符和相等运算符来比较变量。结果是一个布尔值，要么是 YES 或 NO，要么是 true 或 false。首先，我将解释什么是布尔类型。

## 布尔类型

布尔类型是一个值为 true 或 false 的变量。在 Objective-C 中，你很幸运：你实际上有两种布尔类型。Objective-C 提供了一种名为 BOOL 的类型，它可以取值 YES 和 NO（分别对应 true 和 false）。在 C 语言中，你会找到一种名为 bool 的布尔数据类型，它可以取值 true 和 false。（编写 Objective-C 代码时，通常会使用 Objective-C 版本。）不幸的是，它们的行为并不总是相同。（存在一种历史悠久的 Mac OS 类型 Boolean，你不应该使用它。）

![](img/c8314d682c4965b9dbd970a67d5e0ed1_120_0.png)

Objective-C 中的 BOOL 类型实际上是一个 typedef（你将在第 5 章了解 typedef）：

```
typedef signed char BOOL;
```

由于 `BOOL` 的类型实际上是 `char`，它的行为与 C 语言中的 `bool` 不相同（具体原因留给你作为练习）。

有时程序员会给 `BOOL` 赋值，这可能会给你带来麻烦。为避免该问题，只给 Objective-C 的 `BOOL` 赋值 `YES` 或 `NO`。

多个运算符会返回布尔类型，我稍后会给你列出它们。当然，除非你能根据该信息采取一些行动，否则判断某事是真是假几乎没有意义，而 `if` 语句正是为此而存在。

来看看 `if` 语句、逻辑运算符和相等运算符以及布尔类型是如何协同工作，让你能在程序中实现逻辑的：

- 1. 从一个空的 `main` 函数开始，输入以下代码：

```objective-c
int a = 5;
int b = 6;

if (a == b) NSLog(@"a is equal to b");
if (a != b) NSLog(@"a is not equal to b");
if (a > b) NSLog(@"a is greater than b");
if (a < b) NSLog(@"a is less than b");
if (a >= b) NSLog(@"a is greater than or equal to b");
if (a <= b) NSLog(@"a is less than or equal to b");

if (!(a == b)) NSLog(@"a is NOT (equal to b)");
if ((a == b) || (a == -- b)) NSLog(@"a is equal to b, or a is equal to b");
if ((a <= b) && (a < ++ b)) NSLog(@"a is less than or equal to b, and a is less than ++b");

if (a == b) NSLog(@"a is equal to b");

if (a == b) {
    NSLog(@"a is equal to b");
}
else {
    NSLog(@"a is not equal to b");
}

BOOL z = (a == b);
if (!z) NSLog(@"a is NOT (equal to b)");
BOOL y = (a > b);
if (y == YES) NSLog(@"a is NOT (greater than b)");
```

- 2. 单击项目窗口工具栏上的“运行”按钮，构建并运行应用程序。

你会在调试器控制台中看到以下内容：

```
a is not equal to b
a is less than b
a is less than or equal to b
a is NOT (equal to b)
a is equal to b or a is equal to -b
a is less than or equal to b, and a is less than +b
a is not equal to b
a is NOT (equal to b)
a is NOT (greater than b)
```

现在让我们详细看一下：

第一行代码

```
if (a == b) NSLog(@"a is equal to b");
```

简单地说，如果 a 等于 b，则执行 NSLog 语句。否则，不执行任何操作。结果就是——什么都没发生。（记住，== 是相等运算符——两个等号不是印刷错误。）

if 关键字仅在条件为真时才用于执行语句或块（我稍后会解释什么是块）。其形式为

```
if (condition) statement
```

condition 是一个求值的表达式。如果求值结果为 true，则执行 statement。如果为 false，则忽略 statement，程序会继续愉快地运行。

下一条语句

```
if (a != b) NSLog(@"a is not equal to b");
```

表示如果 a 不等于 b（!= 是不等运算符），则执行 NSLog 函数，正如你所看到的：

```
a is not equal to b
```

代码继续愉快地运行，依次使用每个关系运算符和逻辑运算符，直到出现其他有趣的内容：

```
if (a == b) NSLog(@"a is equal to b");
else NSLog(@"a is not equal to b");
```

此前，如果比较的求值结果为 false，执行会跳过下一条语句并继续。在这种情况下，else 表示，

如果不为真，则改为执行这个。在这个示例中，基于比较结果，会执行这两条语句中的一条：

```
if (condition) statement1; else statement2;
```

if-else 结构也可以串联。例如：

```
if (x > 0) doThis;
else if (x < 0) doThat;
else takeABreak;
```

你可以想象，这些结构可能会变得相当复杂，在第 9 章中，我会向你展示如何使用其他更明显的方法来获得相同的结果。

然后你会看到 if-else 语句的形式略有不同：

```
if (a == b) {
    NSLog(@"a equal to b");
} else {
    NSLog(@"a is not equal to b");
}
```

在这种情况下，你可以看到 NSLog 语句位于大括号中，这定义了一个块。块是用大括号括起来的一组语句：{ }

```
{ statement1; statement2; statement3; }
```

如果你希望 if 或 else 的结果只执行一条语句，则不需要块。但你可以选择使用块，就像你刚才看到的那样。但是，每当你希望 if 或 else 的结果执行多条语句时，就需要使用块。

最后，以下几行代码

```
BOOL z = (a == b);
if (!z) NSLog(@"a is NOT (equal to b)");
BOOL y = (a > b);
if (y == YES) NSLog(@"a is NOT (greater than b)");
```

向你展示比较的结果可以赋值给布尔变量。

在这种情况下，z 是一个 BOOL，你将比较结果（a == b）赋值给它。然后在 if 语句中使用该结果（记住，它要么是 YES，要么是 NO）（!z）。

我将研究这些操作的结果留给你作为练习。诚然，它们在上下文中更有意义，你将在本书后面有机会使用它们。





![](img/c8314d682c4965b9dbd970a67d5e0ed1_124_0.png)

请务必关注相等运算符——即两个等号。很容易不小心只用一个。如果这样做，你不是在进行比较，而是在进行赋值。

![](img/c8314d682c4965b9dbd970a67d5e0ed1_124_1.png)

Apple 对 Objective-C 语言引入了一项增强功能，使某些类型的编程任务更加容易，例如提供在特定事件发生时执行的代码。此功能也称为“块”，但与这里描述的同名概念不同。

## 关系运算符和相等运算符

在布尔类型一节中，你使用了一些运算符，这些运算符使你能够比较两个表达式。它们允许你确定，例如，两个表达式是否相等，或者其中一个是否大于另一个。当你使用其中一个运算符时，结果是布尔值，就像你在上一节中看到的那样。

你在前面的示例中使用了以下关系运算符和相等运算符，如表 4-6 所示。

| 运算符 | 作用 |
| :--- | :--- |
| == | 等于 |
| != | 不等于 |
| > | 大于 |
| < | 小于 |
| >= | 大于或等于 |
| <= | 小于或等于 |

## 逻辑运算符

逻辑运算符与关系运算符类似，因为它们返回布尔值。在这里，你不是在比较两个表达式，而是在比较两个比较的结果（非运算符除外）。

表 4-7 描述了逻辑运算符。

| 运算符 | 作用 |
|---|---|
| ! | 非 |
| && | 逻辑与 |
| || | 逻辑或 |

`!`（非）对单个表达式求值并返回相反的布尔值。例如，`!(a < b)` 如果 a 小于 b 则返回 NO，如果 a 大于或等于 b 则返回 YES。

`&&`（逻辑与）对两个表达式求值，当两个表达式的结果都为 YES 时返回 YES。例如，`(a < b) && (a < c)` 当 a 小于 b 和 c 时返回 YES。否则，它返回 NO。

`||`（逻辑或）对两个表达式求值，当其中一个或两个表达式的结果为 YES 时返回 YES。例如，`(a < b) || (a < c)` 当 a 小于 b 或 c 时返回 YES。当 a 大于或等于 b 和 c 时，它返回 NO。

## 条件运算符

条件运算符 `?` 对表达式求值，并使你在表达式为真时做一件事，在表达式为假时做另一件事：

```
condition ? result1 : result2;
```

如果 condition 为真，表达式将执行 result1；如果不为真，表达式将执行 result2。

例如：

```
int a = 5;
int b = 6;

(a == b) ? NSLog(@"a is equal to b") :
NSLog(@"a is not equal to b") ;

(a != b) ? NSLog(@"a is not equal to b") :
NSLog(@"a is equal to b");
```

如果你构建这段代码，你会发现

```
a is not equal to b
a is NOT equal to b
```

眼熟，对吧？

## 使用指针访问数据

如前所述，你计算机中的内存可以想象成一系列邮箱，每个邮箱的大小是计算机管理的最小单位（一个字节）。这些邮箱按顺序编号，因此要获取下一个地址，只需在当前地址上加 1。事物在内存中是通过这些地址来定位的。

例如，请看下面的声明：

```
int anInteger = 42;
```

假设 anInteger（值为 42）位于内存地址 32，如前面图 4-2 所示。换句话说，我命名为 anInteger 的内存地址 32 包含值 42。跟上了吗？

到目前为止，变量名保存着某种值，例如 int 或 float，就像你刚才看到的 anInteger 那样。但它们也可以保存一个指针，即内存中的一个地址。

现在看这个声明：

```
int *anIntPointer = &anInteger;
```

该声明的第一部分声明了一个名为 anIntPointer 的变量。`*` 告诉编译器，此类型是指向 int 的指针，而不是 int。`&`（引用）运算符告诉编译器，你希望用 anInteger（你之前声明的变量）的地址来初始化 anIntPointer。换句话说，anIntPointer 将拥有 anInteger 的内存地址。因为我告诉过你 anInteger 所在的内存地址是 32，所以 anIntPointer 将保存值 32。

这样来思考。Apple 公司总部大楼的地址是 Apple Computer, Inc., 1 Infinite Loop, Cupertino, CA 95014。地址是建筑物的位置——即指向建筑物的指针，而实体建筑物就是位于该地址的东西。同样，anIntPointer 是整数的位置——即地址，而 anInteger 就是位于该地址的东西。

要从包含 anInteger 地址的指针 anIntPointer 获取 anInteger 的实际值，你需要使用解引用运算符 `*` —— 这称为对指针进行解引用：

```
#import <Foundation/Foundation.h>
int main (int argc, const char * argv[]) {
    int anInteger = 42;
    int *anIntPointer = &anInteger;
    NSLog(@"anInteger = %i", anInteger);
    NSLog(@"*anIntPointer = %i", *anIntPointer);
    return 0;
}
```

这将产生以下结果

```
anInteger = 42
*anIntPointer = 42
```

如你所见，对指针进行解引用 `*anIntPointer` 使你能够访问存储在 anInteger 地址中的值。

另一个运算符也可用于解引用指针。箭头运算符 `–>` 仅用于对象指针（以及结构体）。我将在第 5 章中向你展示如何使用箭头运算符，并进一步解释指针。

当你开始使用对象时，将大量使用指针，并且在该上下文中使用指针时，事情会变得更加清晰。正如你将会发现的，掌握它并不特别困难。

但如果你学习 C 语言，你会发现指针是该语言的重要组成部分，并且你会发现一种称为指针运算的东西。这在一定程度上源于 C 作为系统编程语言的根源。你们中大多数人永远不需要进行指针运算，但以防万一，你并非孤身一人。《C For Dummies，第 2 版》，作者 Dan Gookin（John Wiley & Sons, Inc. 出版）可以提供一些见解。

## 使用常量

如你所料，常量是具有固定值的表达式。当你执行以下操作时，已经对它们有了一些经验：

```
int a = 5;
a = 5;
```

当你编写 `a = 5` 时，你正在使用一个字面量。

然而，字面量不仅仅是数字。下面的表达式称为字符串字面量：

```
@"Hello World";
```

你已经大量使用了字符串字面量，并且在本书剩余部分将继续使用它们。但是，如果你想在字符串字面量本身中包含一个双引号 (`"`) 呢？（换行符或制表符等特殊字符也存在类似问题，但你不会用到它们。）要包含双引号，你只需在要使用的 `"`（或任何其他特殊字符）前面放置一个反斜杠 (`\`)。例如：

```
\' will display as a single quote (').
\" will display as a double quote (").
\\ will display as a backslash (\).
```

我一再警告你（不止一次），字符串字面量需要位于单行代码中。但是，你可以通过在每行未完成代码的末尾放置一个反斜杠符号 (`\`) 来将字符串字面量扩展到多行代码：

```
@"string expressed on \
 two lines"
```

![](img/c8314d682c4965b9dbd970a67d5e0ed1_128_0.png)

你可以通过编写反斜杠字符 (`\`)，后跟八进制（例如 `\23` 或 `\40`）或十六进制数（例如 `\x20` 或 `\x4a`）形式的 ASCII 代码，来使用其数值 ASCII 代码表示任何字符。

然而，字面量的问题是，追踪和更改它们的值可能非常困难。其他类型的常量可以提供一种更好的方法，将常量包含在你的程序中。

## 声明的常量 (const)

使用 `const` 前缀，你可以像声明变量一样声明特定类型的常量：

```
const int aConstInt = 42;
const float aConstFloat = 42.00;
```

在这里，aConstInt 和 aConstFloat 是两个类型化的常量。它们的处理方式与普通变量相同，只是它们的值在声明和初始化后不能被修改（显然，你必须对它们进行初始化）。const 变量的好处在于，Objective-C 编译器强制执行它们的用法，就像它们是普通变量一样；例如，当将 const 变量作为参数传递给函数时，如果其类型与预期不同，编译器会警告你。使用 const 变量使你能够在多个位置使用相同的值，因此如果你决定更改其值，只需在定义处更改即可。





### 定义常量 (#define)

定义常量是满足您对确定性需求的更好解决方案，尽管最好将它们放在一个文件中，以便您轻松找到所有常量。但由于我尚未解释如何在程序中使用多个文件（尽管这将在第6章中介绍），我只是介绍创建它们的机制。

#define 使您能够为所使用的常量定义名称：

```
#define identifier value
```

例如，您可以通过以下方式定义两个新常量：aDefineInt 和 aDefineFloat：

```
#define aDefineInt 42
#define aDefineFloat 42.00
```

定义 aDefineInt 和 aDefineFloat 后，您可以在代码中像使用字面量或声明的常量一样使用它们。

#define 是我在本章开头部分“一切都归结于您的语句”中提到的那种预处理器指令。每当预处理器遇到 #define（例如 aDefineInt 和 aDefineFloat）时，它就会将它们替换为您指定的值（分别为 42 和 42.00）。

![](img/c8314d682c4965b9dbd970a67d5e0ed1_129_0.png)

#define 不是 Objective-C 语句，因此不需要分号。如果您加上分号，它将成为 #define 的一部分。

我将编写一些代码，您将在其中使用常量、float 声明和反斜杠转义代码（这将允许您将字符串定义为两行）：

- 1. 从空 main 函数开始，输入以下代码：

```
#define aDefineInt 42
#define aDefineFloat 42.00
#define aDefineFloat2 .4200e2
#define aDefineFloat3 4200.00e-2

const int aConstInt = 42;
const float aConstFloat = 42.00;
const float aConstFloat2 = .4200e2;
const float aConstFloat3 = 4200.00e-2;

NSLog(@"aDefineInt = %i", aDefineInt);
NSLog(@"aDefineFloat = %.2f", aDefineFloat);
NSLog(@"aDefineFloat2 = %.2f", aDefineFloat2);
NSLog(@"aDefineFloat3 = %.2f", aDefineFloat3);
NSLog(@"aConstInt = %i", aConstInt);
NSLog(@"aConstFloat = %.2f", aConstFloat);
NSLog(@"aConstFloat2 = %.2f", aConstFloat2);
NSLog(@"aConstFloat3 = %.2f", aConstFloat3);

NSLog(@"A \"backslash with double quotes\" \
on two lines");
```

- 2. 单击项目窗口工具栏上的“运行”按钮，构建并运行应用程序。

您应该在调试器控制台中看到以下内容：

```
aDefineInt = 42
aDefineFloat = 42.00
aDefineFloat2 = 42.00
aDefineFloat3 = 42.00
aConstInt = 42
aConstFloat = 42.00
aConstFloat2 = 42.00
aConstFloat3 = 42.00
A "backslash with double quotes" on two lines
```

### 了解 Objective-C 保留字

如我所述，您的名称或标识符不能与 Objective-C 语言的任何关键字匹配。其中一些保留关键字如下：

| asm | double | int | static |
| --- | --- | --- | --- |
| auto | else | long | struct |
| bool | enum | new | switch |
| BOOL | extern | nil | true |
| break | false | Nil | typedef |
| case | float | NO | union |
| char | for | register | unsigned |
| Class | goto | return | void |
| const | id | SEL | volatile |
| continue | if | short | wchar_t |
| default | IMP | signed | while |
| do | inline | sizeof | YES |

判断您想要使用的名称或标识符是否为保留字的最佳方法，是看它在编辑器中是否变色。如果是，则它要么是关键字，要么是在程序中的某处被使用。

此外，前缀被广泛使用。Cocoa 为其所有函数、常量和类型名称加上“NS”前缀。因此，不要为您自己的变量或函数名称加上 NS 前缀——这样做可能会造成很大的混淆。至少，读者会假设它是 Cocoa 函数，而不是您的代码。最坏的情况是，该名称已经被使用，您将会收到编译器错误。（实际上，我不确定哪种情况更糟。）

### 恭喜

恭喜！您已经了解计算机语言中最枯燥的部分了。

本章未涵盖的一些内容是某些类型的控制结构，例如 `switch` 语句，以及称为循环的结构，它们允许在条件为真或满足条件时重复执行一段语句。我保证，当您在第9章中需要使用它们时，我会向您展示那些内容。

## 第5章

## 函数和数据结构

### 本章内容

- 查看应用程序
- 创建数据结构
- 使用定义的数据类型
- 将语句收集到函数中
- 理解函数原型
- 了解当您想要扩展程序功能时会发生什么

如我在第1章中所述，学习如何在 Objective-C 中编程涉及的内容比您在上一章中阅读的指令集和数据类型要多。事实上，您现在已经掌握了相当数量的指令集。因此，是时候深入学习语言中更有趣的方面了，这些是您可能感兴趣的创建应用程序所需了解的内容。

Objective-C 最重要的特性之一是其对面向对象编程的支持。虽然 Objective-C 关注对象，但在我在第6章中带您进入该领域之前，我将向您介绍 C 语言中两个在学习过程中重要的特性——数据结构和函数。数据结构和函数是语言的基本组成部分，理解它们将使您更容易理解对象的真正含义。

### 思考应用程序

第1章中，我提到，当我旅行时，我常常会忽略这样一个事实：尽管外币看起来像大富翁钞票，但实际上它确实相当于一定金额的美元。我说，如果我能使用电脑来让我知道在外币下用信用卡刷卡消费相当于多少美元，那将很有帮助。同样，如果我能使用同一个程序来大致跟踪我的消费（我在度假时确实容易花钱大手大脚），并与旅行开始时设定的预算进行对比，那也会很有帮助。虽然这并不是最令人兴奋的应用程序（如果我有过什么典型的轻描淡写的话，这就是一个），但它实际上非常适合我的目的——向您展示如何使用 Objective-C 开发应用程序。这将使我能够解释您编写任何类型应用程序所需了解的所有 Objective-C 内容——即使是酷炫的游戏或使用音频和视频的程序。（当然，您仍然需要掌握在 Mac 或 iPhone 上使用图形和声音的具体细节。）

您即将开始开发的应用程序将通过允许我以美元跟踪消费，帮助我在旅行时管理预算。这将使我能够避免相当尴尬的情况：在威尼斯待四天时只剩下三美元。

当然，做这件事您其实根本不需要电脑；电脑只是让它更容易、更快（并提供了我向您展示 Objective-C 所需的示例应用程序）。事实上，我的父亲是一名会计，每当他和我妈妈去欧洲时，他都会用铅笔和纸做我打算做的同样的事情。我以他所做的方式作为我应用程序工作原理的基础。

为了管理他的预算，他使用了您在图 5-1 中看到的表格。每当他将美元兑换成欧元时，他会将该金额填入美元列，并从余额中减去它。每当他用信用卡刷卡消费时，他会取外币金额，乘以汇率得到美元金额，然后从美元余额中减去该金额。（毕竟他是一名会计。）

| 日期 | 欧元金额 | 汇率 | 美元金额 | 美元余额 |
| --- | --- | --- | --- | --- |
| | | | | |
| | | | | |
| | | | | |
| | | | | |
| | | | | |

幸运的是，今天有了我的笔记本电脑或移动设备，我可以自由地利用价值数百甚至数千美元的现代计算机技术，来完成我父亲用铅笔和纸所做的同样的事情。





到此为止，你实际上已经掌握了足够的 Objective-C 知识，可以开始为这个应用程序（有时也称为内容引擎）创建模型了。模型是一种称为 Model-View-Controller (MVC) 的设计模式的一部分，你将使用 Cocoa 框架按照这种模式来开发应用程序。模型包含你应用程序特定的逻辑——在这里，就是如何跟踪开支并将其应用于预算。我在第 11 章中详细解释了 MVC。

在本书的大部分内容中，我将向你展示如何利用你已经掌握的 Objective-C 知识，以及使其如此强大的附加功能（例如对象），为模型添加越来越多的功能。然后在第 17 章和第 18 章中，你将为 iPhone 和 Mac 创建简单的用户界面，并看到这一切是如何轻松地结合在一起的。

废话不多说——是时候编码了！

你可以按照以下步骤开始一个新的 Xcode 项目：

- 1. 启动 Xcode。
- 我让你在这里创建一个新项目。你可以这样做，也可以跳过步骤 2 到 6，直接使用网站第 5 章文件夹中的第 5 章 Start Here 文件夹里的项目（你需要将其移动到桌面上）。
- 如果你想处理网站上的任何内容，必须将其拖到桌面（或任何其他文件夹）才能构建项目。
- 2. 通过选择 文件 > 新建项目 启动新建项目助手来创建新项目。
- 3. 在新建项目窗口中，单击 Mac OS X 标题下的 应用程序。
- 4. 在显示的选项中选择 命令行工具，然后单击 下一步。
- 5. 在产品名称字段中输入名称，并从类型下拉菜单中选择 Foundation，然后单击 下一步。
  Xcode 随后会显示一个标准的保存表单。
- 6. 选择保存位置（桌面完全可以），然后单击 保存。

单击保存后，Xcode 会创建项目并打开项目窗口，其外观应与图 5-2 所示一致。

![](img/c8314d682c4965b9dbd970a67d5e0ed1_134_0.png)

![](img/c8314d682c4965b9dbd970a67d5e0ed1_134_1.png)

![](img/c8314d682c4965b9dbd970a67d5e0ed1_135_0.png)

图 5-2 度假预算项目

本章剩余部分你将在 main.m 文件中工作。

- 7. 从一个空的 main 函数开始。

我在第 4 章中介绍过这一点。你需要删除 main 中除了 return 0; 之外的所有语句，这样你最终得到的 main 函数应该如下所示：

```
#import <Foundation/Foundation.h>

int main (int argc, const char * argv[]) {
    return 0;
}
```

- 8. 在第一个大括号和 return 0 语句之间添加粗体代码。

在某些情况下（如下一个示例），你会在书中看到语句分成两行。我这样做是为了让代码适应页面；你应尽可能使用一行。

```
#import <Foundation/Foundation.h>

int main (int argc, const char * argv[]) {

    float exchangeRate = 1.2500;
    double budget = 1000.00;
    double euroTransaction;

    budget -= 100;

    NSLog(@"Converting 100 US dollars into euros leaves $%.2f", budget);
    euroTransaction = 100*exchangeRate;
    budget -= euroTransaction;
    NSLog(@"Charging 100 euros leaves $%.2f", budget);

    return 0;
}
```

- 9. 单击项目窗口工具栏上的运行按钮。

在第 4 章中，我给你提供了其他选项——按 ⌘-R 或选择 Product→Run 来构建并运行应用程序。在本章及今后，我只告诉你单击按钮，但如果你愿意，也可以随意使用键盘快捷键或菜单选项。

- 10. 如有需要，按 Shift-⌘-C 打开显示程序输出的 Xcode 控制台。

你的输出应如下所示。（注：我删除了告诉你输出字符串何时何处产生的时间戳和进程 ID，并且我在本章及本书剩余部分都会这样做。）

```
Converting 100 US dollars into euros leaves $900.00
Charging 100 euros leaves $775.00
```

这段代码非常简单。对于现金交易——也就是说，当我将美元转换为欧元，或者实际以美元支付时——你只需使用复合赋值减法运算符从预算中减去 100，以模拟直接的外汇交易：

```
budget -= 100;
```

对于刷卡交易，你将要刷的欧元数转换为美元，并将该金额存储为 euroTransaction：

```
euroTransaction = 100*exchangeRate;
```

然后你从预算中减去该金额以模拟刷卡交易：

```
budget -= euroTransaction;
```

你可以在网站的第 5 章文件夹中的 Example 5A 文件夹里找到完成的项目。

## 定义和声明数据结构

前一节介绍的预算跟踪系统为你编写一个多少有些用处的程序提供了起点。在本节中，我将介绍数据结构（即在一个名称下分组的数据元素），并向你展示如何在程序中使用它们。

你可以将内置数据类型声明为变量。但是，当你需要处理的数据实际上不止一个变量时该怎么办呢——它是一组逻辑上的变量集合，这些变量之所以聚在一起是因为它们彼此之间存在某种关系。例如，我在前一个示例中使用的数据都是相互关联的，并为整个预算概念提供了所需的数据：

```
float exchangeRate;
double budget;
double euroTransaction;
```

另一个示例是通讯录，你希望将某人的所有信息都分组在一个实体中。你可以轻松地使用数据结构（struct）来实现这一点。在 Objective-C 中，使用以下语法定义数据结构：

```
struct structName {
    type member1Name;
    type member2Name;
    ...
};
```

struct 告诉编译器这是一个数据结构。structName 是结构类型的名称——当你定义一个 struct 时，你实际上是在定义一种新的数据类型，它可以像 int 和 double 这样的内置类型一样使用。花括号 { } 内是包含在此 struct 中的变量列表，这些变量称为成员，每个成员都指定了一个类型和一个有效的标识符作为其名称。是的，结构可以将其他结构作为成员，尽管结构不能是它自己的成员。

包含在 struct 中的变量称为成员。

就像处理任何其他变量一样，我在使用 struct 时必须声明它：

```
struct structName structVariable1, structVariable2 ... ;
```

当你声明一个结构时，编译器会预留足够的内存来保存数据，就像对待内置类型（例如，int 占用 4 字节）一样，只不过在这里，编译器需要通过累加结构中每种类型的所有要求来计算要预留多少内存。

在前一个示例中，structVariable1 和 structVariable2 是我声明的结构的变量名（标识符）。由于我有两个声明，因此为每个声明预留了内存。（正如我在第 4 章中提到的，你可以在一条语句中声明多个相同类型的变量。）

你现在要做的是将 exchangeRate、budget 和 euroTransaction 分组到一个名为 budget 的 struct 中，然后在程序中使用 budget struct。

如果你一直跟着我做，我将扩展你在第一个示例中刚刚完成的工作。如果你想从你上次停止的地方开始使用项目的干净副本，可以使用第 5 章文件夹中 Example 5A 文件夹里的项目。

为了改进你的代码以利用 struct，请按照以下步骤操作：

- 1. 返回你的项目，在 main.m 的第一行 #import <Foundation/Foundation.h> 之后立即添加以下粗体代码。

```
#import <Foundation/Foundation.h>
```

```
struct budget {
 float exchangeRate;
 double budget;
 double euroTransaction;
};
```

这段代码定义了包含我之前提到的三个变量（exchangeRate、budget 和 euroTransaction）的 struct budget。

- 2. 删除你之前在 main 函数中输入的代码，并输入如下所示的代码（粗体部分）：



```
#import <Foundation/Foundation.h>

struct budget {
    float exchangeRate;
    double budget;
    double euroTransaction;
};

int main (int argc, const char * argv[]) {
    struct budget vacationBudget;

    vacationBudget.exchangeRate = 1.2500;
    vacationBudget.budget = 1000.00;

    vacationBudget.budget -= 100;
    NSLog(@"Converting 100 US dollars into euros leaves $%.2f", vacationBudget.budget);
    vacationBudget.euroTransaction = 100 * vacationBudget.exchangeRate;
    vacationBudget.budget -= vacationBudget.euroTransaction;
    NSLog(@"Charging 100 euros leaves $%.2f", vacationBudget.budget);

    return 0;
}
```

- 3. 单击项目窗口工具栏上的运行按钮以构建并运行应用程序。

您在调试器控制台中的输出应如下所示：

```
Converting 100 US dollars into euros leaves $900.00
Charging 100 euros leaves $775.00
```

![](img/c8314d682c4965b9dbd970a67d5e0ed1_139_0.png)

您可以在网站上的示例 5B 文件夹中找到完成的项目，该文件夹位于第 5 章文件夹中。

前面编号列表中的代码与您在前一节中编写的程序并没有太大区别，只有少数例外。

您定义了一个名为 budget 的结构体（您在 main 函数之外完成此操作，这使得该定义可供 main.m 文件中的任何函数使用，如您将看到的那样）。然后您声明一个 struct budget（这为其变量分配一些内存，名为 europe，就像声明任何其他变量一样）。

如您所见，Objective-C 将这种数据结构（或结构体）视为其内置类型。或者至少，几乎是相同的，因为类型是 struct budget，而不是简单的 budget。（我将向您展示如何省略 struct。）

理解*结构体类型名*与这种（结构体）类型的*变量*之间的区别很重要。您可以声明任意数量的此结构体类型的变量（例如，*europe* 和 *england*），就像声明 int、float、double 等一样。

声明该结构体类型的变量后，您可以直接操作其成员。为此，您使用点运算符（.），插入在结构体类型变量名（标识符）和成员名之间。例如：

```
vacationBudget.budget = 1000.00;
vacationBudget.budget -= 100;
```

## 使用自定义数据类型

当您定义一个结构体时，您正在创建一个新数据类型，但使用起来可能有点别扭。每次我使用它时都必须使用

```
struct budget someBudget;
```

因为我讨厌不得不输入比绝对必要的更多内容，我将向您展示一种在声明中避免使用 struct 的方法。这也使结构体看起来更像内置数据类型。您只需使用关键字 typedef（这是 Objective-C 中描述数据结构的语句的另一个示例）：

```
typedef type typeName;
```

在这里，type 是内置类型，或您使用结构体创建的类型（例如 struct budget），而 typeName 是您正在定义的新类型的名称。例如：

```
typedef struct budget budget;
```

然后您可以在以下内容中使用该类型名而不是 int：

```
theTypeAlsoKnownAsInt anInt;
```

要在我的程序中定义 budget typedef，我只需添加一行代码（**粗体所示）：

```
struct budget {
    float exchangeRate;
    double budget;
    double euroTransaction;
};
typedef struct budget budget;
```

现在您可以像使用任何内置类型一样使用新类型——budget（无需 struct）。例如：

```
budget vacationBudget;
```

为了更加方便，您可以一次性定义结构体和 typedef。随后是该类型的变量声明：

```
typedef struct {
    float exchangeRate;
    double budget;
    double euroTransaction;
} budget;
budget vacationBudget;
```

这与您需要思考类和对象的方式，以及我让您在程序中执行的方式更加一致。

您需要了解我首先解释的两步过程，因为您可能在某些框架头文件中看到这种做法。它使您能够一次性定义结构体并声明该类型的变量，随后是 typedef。

![](img/c8314d682c4965b9dbd970a67d5e0ed1_141_0.png)

```
struct budget {
    float exchangeRate;
    double budget;
    double euroTransaction;
} vacationBudget;
typedef struct budget budget;
```

typedef 实际上并不创建不同的类型——它只是为您指定的内容创建一个新名称。就编译器而言，当它看到 budget 时，它只会将 budget 理解为 struct budget。

如您将看到的，当您声明 budget 类型的变量时，将不再需要使用 struct。与之前一样，使用 struct budget 时，当您将变量声明为 budget 类型时，您正在为其保留内存。

现在是时候更新您的代码以使用 typedef 了：

- 1. 删除您之前输入的内容，使 main.m 如下所示：

```
#import <Foundation/Foundation.h>
int main (int argc, const char * argv[]) {
    return 0;
}
```

- 2. 在第一行 #import <Foundation/Foundation.h> 之后添加以下代码（**粗体所示）：

```
#import <Foundation/Foundation.h>
typedef struct {
    float exchangeRate;
    double budget;
    double euroTransaction;
} budget;
```

这定义了包含我之前提到的三个变量的 struct budget：exchangeRate、budget 和 euroTransaction。它还执行了必要的 typedef。

- 3. 输入其余**粗体**所示的代码：

```
#import <Foundation/Foundation.h>
typedef struct {
    float exchangeRate;
    double budget;
    double euroTransaction;
} budget;

int main (int argc, const char * argv[]) {
    budget vacationBudget;

    vacationBudget.exchangeRate = 1.2500;
    vacationBudget.budget = 1000.00;

    vacationBudget.budget -= 100;
    NSLog(@"Converting 100 US dollars into euros leaves
    $%.2f", vacationBudget.budget);
    vacationBudget.euroTransaction =
    vacationBudget.budget / vacationBudget.exchangeRate;
    vacationBudget.budget =
    vacationBudget.euroTransaction;
    NSLog(@"Charging 100 euros leaves %.2f",
    vacationBudget.budget);

    return 0;
}
```

- 4. 单击项目窗口工具栏上的运行按钮以构建并运行您的应用程序。

您在 Xcode 调试器控制台中的输出应如下所示：

```
Converting 100 US dollars into euros leaves $900.00
Charging 100 euros leaves $775.00
```

![](img/c8314d682c4965b9dbd970a67d5e0ed1_143_0.png)

您可以在网站上的示例 5C 文件夹中找到完成的项目，该文件夹位于第 5 章文件夹中。

## 编写函数

在本节中，您将 main 中之前编写的显示事务结果的语句收集到执行相同操作的函数中。使用函数等模块的优点之一是，在检查这组语句可用后，您就不必再担心该函数了。

称为函数的一组语句有一个名称，您可以按该名称调用这组语句以执行其代码。使用函数的概念与第 4 章中的任何指令一样，对编程至关重要。事实上，这如此基本，以至于您永远无法躲避函数——毕竟，main 是一个函数，您迄今为止一直在其中完成所有工作。main 函数在您的程序中是必需的，因为当您运行应用程序时，main 是代码执行开始的地方。

再看一下 main 的示例：

```
int main (int argc, const char * argv[]) {
    NSLog(@"Hello, World!");
    return 0;
}
```

您看到一个返回类型（int）、一个名称（main）、括号内的一些参数，然后是花括号（{}）内的一些指令。这种结构是函数的基本结构。现在您将看到如何创建您自己的函数。我将在第 7 章中更详细地解释 main 函数。

目前，您将修改刚刚编写的程序以使用函数。您首先向 main 添加代码，这对您来说现在已是老生常谈，然后将您编写的代码移动到一个函数中。





![](img/c8314d682c4965b9dbd970a67d5e0ed1_144_0.png)

如果你一直跟随我学习，那么我将对你在前一个示例中所做的内容进行扩展。如果你想从你中断处的项目干净副本开始，可以使用第 5 章文件夹中示例 5C 文件夹里的项目。

按照以下步骤在程序中开始使用函数：

- 1. 从你已有的代码开始，在行 `} budget;` 之后添加以下加粗代码：

```
typedef struct {
    float exchangeRate;
    double budget;
    double euroTransaction;
} budget;
budget vacationBudget;
```

你现在已在 main 函数之外声明了变量 vacationBudget，并且这种方式使得其他函数（例如你即将创建的函数）可以轻松访问它。我将在下一节中解释为什么需要这样做，这被称为变量作用域。

- 2. 现在添加一些函数。在行 `budget vacationBudget;` 之后

添加以下代码行：

```
void spendDollars (double dollars) {
    vacationBudget.budget -= dollars;
}

void chargeEuros (double euros) {
    vacationBudget.euroTransaction =
        euros * vacationBudget.exchangeRate;
    vacationBudget.budget -=
        vacationBudget.euroTransaction;
}
```

你可能注意到，你所做的只是将 main 中的代码行

```
vacationBudget.budget -= dollars;
```

移动到了新函数 spendDollars，并将 main 中的代码行

```
vacationBudget.euroTransaction =
    euros * vacationBudget.exchangeRate;
vacationBudget.budget -=
    vacationBudget.euroTransaction;
```

移动到了新函数 chargeEuros。

- 3. 在 main 函数中，删除注释掉的粗体、斜体、下划线代码，并添加加粗代码：

```
//vacationBudget;
vacationBudget.exchangeRate = 1.2500;
vacationBudget.budget = 100.00;
double numberDollars = 100;
double numberEuros = 100;
//vacationBudget.budget -= 100;
spendDollars(numberDollars);
//NSLog(@"Converting $%.2f dollars into euros leaves $.2f", vacationBudget.budget);
NSLog(@"Converting %.2f US dollars into euros leaves $%.2f", numberDollars, vacationBudget.budget);
//vacationBudget.euroTransaction = 100 * vacationBudget.exchangeRate;
//vacationBudget.budget -= vacationBudget.euroTransaction;
chargeEuros(numberEuros);
//NSLog(@"Charging 100 euros leaves $.2f", vacationBudget.budget);
NSLog(@"Charging %.2f euros leaves $%.2f", numberEuros, vacationBudget.budget);
```

如你所见，你删除了代码行

```
budget vacationBudget;
```

因为你在第 2 步中已对其进行声明。

你声明了两个新变量：

```
double numberDollars = 100;
double numberEuros = 100;
```

这些变量表示单个事务（当然，你会有更多），我将这些变量用作函数参数。

你将代码

```
vacationBudget.budget -= 100;
```

替换为

```
spendDollars(numberDollars);
```

这会调用函数 spendDollars，并将刚刚花费的美元数（numberDollars）作为参数传递给它。

同样，你将代码

```
vacationBudget.euroTransaction =
    100 * vacationBudget.exchangeRate;
vacationBudget.budget -=
    vacationBudget.euroTransaction;
```

替换为 chargeEuros(numberEuros)；

这会调用函数 chargeEuros，以更新我的预算，考虑到我刚刚用信用卡以欧元支付的金额。

你还替换了两个 NSLog 语句

```
NSLog(@"Converting 100 US dollars into euros leaves %.2f", vacationBudget.budget);
NSLog(@"Charging 100 euros leaves %.2f", vacationBudget.budget);
```

替换为

```
NSLog(@"Converting %.2f US dollars into euros leaves $%.2f", numberDollars, vacationBudget.budget);
NSLog(@"Charging %.2f euros leaves $%.2f", numberEuros, vacationBudget.budget);
```

以显示包含花费金额的变量。

你的代码应如清单 5-1 所示。

## 清单 5-1：将指令移至函数中

```
#import <Foundation/Foundation.h>
typedef struct {
float exchangeRate;
double budget;
double euroTransaction;
} budget;
budget vacationBudget;

void spendDollars (double dollars) {
vacationBudget.budget -= dollars;
}

void chargeEuros (double euros) {
vacationBudget.euroTransaction =
euros*vacationBudget.exchangeRate;
vacationBudget.budget -= vacationBudget.euroTransaction;
}

int main (int argc, const char * argv[]) {
vacationBudget.exchangeRate = 1.2500;
vacationBudget.budget = 1000.00;
```

## 清单 5-1（续）

```
double numberDollars = 100;
double numberEuros = 100;

spendDollars(numberDollars);
NSLog(@"Converting %.2f US dollars into euros leaves $%.2f", numberDollars, vacationBudget.budget);
chargeEuros(numberEuros);
NSLog(@"Charging %.2f euros leaves $%.2f", numberEuros, vacationBudget.budget);

return 0;
}
```

- 4. 单击项目窗口工具栏上的运行按钮，以构建并运行应用程序。

调试器控制台中的输出应如下所示：

> 将 100 美元转换为欧元后还剩 $900.00
> 收取 100 欧元后还剩 $775.00

你可以在第 5 章文件夹中示例 5D 文件夹的网站上找到完成的项目。

你在这里所做的仅仅是移动东西。你没有更改功能。

此时，代码量很少，因此你可能不太清楚为什么要将代码移到函数中。但请听我解释：编程的普遍法则之一是，事情可能会非常快地变得非常复杂，而函数（作为模块），如我在第 3 章中解释的那样，会让你的生活更轻松。

现在，花点时间检查一下你在这里所做的。

当你输入以下代码行时

```
void spendDollars (double dollars) {
    vacationBudget.budget -= dollars;
}
```

你声明了一个名为 spendDollars 的函数。

请注意，创建函数体你实际所做的就是将 main 函数中的原始代码剪切并粘贴到新函数体中。你进行了一种称为代码重构的操作。你改变了程序中事物的组织方式，而没有改变其（可观察的）行为。在开发应用程序时，你会发现自己经常这样做，以提高代码可读性、简化代码结构、使其与面向对象编程原则保持一致（这些原则提高可维护性和可扩展性），等等。

![](img/c8314d682c4965b9dbd970a67d5e0ed1_147_0.png)

![](img/c8314d682c4965b9dbd970a67d5e0ed1_147_1.png)

更准确地说，这一点在使用计算机时很重要，函数的形式如下：

```
returnType functionName(functionArgument1, ...) {
statements;
return expression;
}
```

让我解释一下每个部分是什么：

- returnType 是函数返回的数据的数据类型。每个函数在完成时都可以返回某些内容。函数可能返回类似一欧元兑换多少美元的内容，或者返回状态指示器，例如 0，告诉你函数成功完成了你要求它做的事情。事实上，当你在 main 中以 return 0 结束程序时，你一直在这样做。

返回值是可选的。如果你想声明一个不返回值的函数，就像你在函数 spendDollars 中所做的那样，请使用数据类型 void。如果你省略返回类型，编译器会假设返回类型是 int，并用警告烦扰你。

- functionName 就是函数的名称；它是你调用函数的方式。这就是你在将代码行

```
vacationBudget.budget -= 100;
```

替换为

```
spendDollars(numberDollars);
```

时所做的。

这被称为调用函数。你告诉编译器，你想要执行你在函数名 spendDollars 下收集的代码行。

- functionArguments（根据需要尽可能多或没有）括在函数名后面的括号中。这些可以是内置类型，甚至是你自己的数据类型。每个参数由数据类型说明符后跟一个标识符组成，就像你在第 4 章中所做的所有变量声明一样。这允许你在调用函数时向函数传递数据。如果存在多个参数，它们之间用逗号分隔。

参数（如同返回值一样）是可选的。函数声明

```
void spendDollars (double dollars) {
```

有一个参数。如果没有参数，你可以将其声明为



void spendNoDollars (void) {
```

或

```
void spendNoDollars ( ) {
```

你可以直接省略参数列表中的 void，当不存在参数时，编译器会假定为 void。（这与省略返回类型的情况不同，在这种情况下，编译器会假定为 int。）

就像你在 main 函数中所做的那样，你也可以在编写的函数内部声明变量。这些被称为局部变量：

```
float aLocalVariable = 1.2641;
```

当你声明一个局部变量并调用函数时，会为该变量分配内存，并在必要时进行初始化。

例如，在本章前面“思考应用程序”部分的第 7 步中，你在 main 中声明了以下局部变量：

```
float exchangeRate = 1.2500;
double budget = 1000.00;
double euroTransaction;
```

执行从左大括号开始，一直持续到 return 语句。如果返回类型是 void，则 return 语句是可选的。如果不存在，执行会在右大括号处返回到调用函数。

调用函数的格式包括指定其名称并将其参数括在圆括号中。即使不存在参数，你仍然需要圆括号。因此，对 spendNoDollars 的调用是

![](img/c8314d682c4965b9dbd970a67d5e0ed1_149_0.png)

```
spendNoDollars();
```

编译器正是通过这种方式知道这是对函数的调用，而不是变量标识符或其他语句。以下调用会引起编译器的警告：

```
spendNoDollars;
```

函数的各个部分在图 5-3 中有所说明。

回到 spendDollars：你创建了一个带有一个参数且无返回类型的新函数。还要注意，名称的一般格式是小写。

**图 5-3**
函数的各个部分。

| 返回类型 | 函数名 | 函数参数 |
|---|---|---|
| void | doSomethingForMe | (int useThis, float useThisToo) { function body } |

在 main 中，你使用变量 numberDollars（它是 double 类型）作为参数来调用函数 spendDollars。这对应于 spendDollars 函数声明中的 double dollars 参数。

当从 main 中调用函数时，main 失去控制权，控制权被传递给函数 spendDollars。

参数的处理方式与其他局部变量声明完全相同。也就是说，当你调用函数时

```
void spendDollars (double dollars) {
    vacationBudget.budget -= dollars;
}
```

你实际上是在声明一个局部变量 double dollars，它在调用函数时使用你作为参数传入的值进行初始化。double dollars 与类似内容之间的唯一区别是

```
float numberDollars = 100;
```

变量 dollars 出现在声明中，用逗号分隔，而不是位于函数体内。

你需要理解另一件事。当你调用函数时

```
spendDollars (numberDollars);
```

dollars 函数参数是 numberDollars 的副本。

> **记住**
> 如果你在 spendDollars 函数中修改 dollars，它不会影响 main 中的 numberDollars。这是因为当调用函数时，参数是你用作参数的变量的副本。

在函数 spendDollars 中，如果你愿意，也可以将这些参数进一步赋值给局部变量；但在这个函数中，你只是使用参数从预算中减去金额。

右大括号 } 终止函数 spendDollars，并将控制权返回给最初调用它的函数（在此例中为 main），程序会从进行函数调用的同一点继续执行。

你也可以在函数中使用 return 语句。例如，如果你想将欧元交易的值也返回到 main，可以这样声明和实现函数：

```
double returnDollarsSpent (double euros) {
    vacationBudget.euroTransaction =
    euros*vacationBudget.exchangeRate;
    vacationBudget.budget = vacationBudget.euroTransaction;
    return vacationBudget.euroTransaction;
}
```

以及语句

```
return vacationBudget.euroTransaction;
```

将控制权返回到 main。你可以在图 5-4 中看到类似函数的调用方式及其各个部分之间的关系。

![](img/c8314d682c4965b9dbd970a67d5e0ed1_151_0.png)

此时，回到 main 并再次查看它：

```
int main (int argc, const char * argv[])
```

main 只不过是一个带有两个参数（int argc 和 const char * argv[]）并返回 int 的函数。（注意：第二个参数是一个数组，我在第 7 章中会解释。）

## 变量作用域

尽管我还没有涉及类和封装（我在第 3 章中会稍微解释一下），但你确实需要意识到变量不能从程序的每个角落访问。在前面的示例中，变量只能在声明它们的函数内部（即在大括号内）访问。这也被称为作用域限定为函数。

实际上还有更多内容。你可以在函数中使用大括号（定义一个块），在这种情况下，变量在该代码块内具有作用域。代码块是一组用大括号括在一起的语句：{ }，如下所示：

```
{
 statement1;
 statement2;
 statement3;
 }
```

（你在第 4 章中看到了块的示例，我在那里解释了 if 语句，在第 9 章中你会看到更多块，我在那里解释了更多关于循环和控制结构的内容。）

这意味着在前面的 main 函数中

```
int main (int argc, const char * argv[]) {
 budget vacationBudget;
 }
```

变量 budget 只能被 main 函数内部的指令访问。

因此，如果你将 main 中的代码移动

```
vacationBudget.budget -= dollars
```

到函数 spendDollars 中，你将不再能访问 vacationBudget.budget。

你可以亲自试一下。

要能够从任何函数访问 vacationBudget，你必须将其设为全局，方法是将其定义（struct 语句）和后续声明（budget vacationBudget;）都移动到文件作用域（即在文件中但不在任何特定函数内）。当你执行以下操作时，就发生了这种情况：

```
#import <Foundation/Foundation.h>
typedef struct {
 float exchangeRate;
 double budget;
 double euroTransaction;
 } budget;
budget vacationBudget;
```

总的来说，这确实违反了我在第 3 章中提到的一些封装基本理念。话虽如此，在少数有限的情况下，你确实需要所有函数都能访问的变量，尽管这确实不是其中之一。在第 6 章中，使用对象使我能够摆脱这个全局引用。

实际上，作用域问题，尤其是全局作用域，比这更复杂。幸运的是，直到你的程序变得非常复杂之前，你都不必太担心全局作用域，你可以在有空的时候了解它。

变量作用域在图 5-5 中有很好的说明。

```
typedef struct{
    float exchangeRate;
    double budget;
    double euroTransaction;
} budget;
budget vacationBudget;
int main (int argc, const char * argv[]){
    vacationBudget.exchangeRate = 1.2500;
    vacationBudget.budget = 1000.00;
    double numberDollars = 100;
    double numberEuros = 100;
    ...
    return 0;
}
```

## 联合体

联合体允许使用不同的变量名和（潜在的）不同类型来访问同一部分内存。我稍微解释一下它们，因为你可能在其他人的代码中遇到它们，但我不会深入探讨这个话题，因为你不太可能自己使用它们。

虽然联合体看起来很像结构体，但它非常不同：

```
union theBudget {
    double budget;
    long long amountIWantToSpend;
} euroUnion;
```

budget 和 amountIWantToSpend 占据内存中的同一物理空间。这在图 5-6 中有所说明。它的大小是声明中最大的元素之一。因为两者都指向同一位置



内存，修改其中一个等同于修改两者——你无法独立地在它们中存储不同的值。以这种方式使用联合体在需要节省空间时是有价值的。

![](img/c8314d682c4965b9dbd970a67d5e0ed1_154_0.png)

你可能还会看到：

```
struct theBudget {
 double budget;
 union {
 double euros;
 double pounds;
 };
 };
```

使用联合体可以让你使用两个不同的名称来访问同一个变量。虽然这是一个有趣的新奇特性，但它实际上违反了我在第 3 章中讨论的一些封装基本原则。

我再次提醒你，在联合体中，成员 euros 和 pounds 占据相同的物理空间。这意味着修改其中一个的值就等同于修改另一个的值。

## 枚举（enum）

枚举允许你以类似之前使用 struct 的方式创建新的数据类型：

```
typedef enum {
 value1,
 value2,
 value3,
 } enumerationName;
```

例如，你可以使用以下声明创建一种名为 currency 的新变量类型，用于存储程序中可能使用的各种货币：

```
typedef enum {dollar, euro, pound} currency;
```

enum 的“机制”实际上与 struct 的工作方式相同，因此定义和声明 struct 的替代方法也适用于 enum。

枚举实际上是 int。如果你不指定，第一个值（dollar）的整数值将为 0。如果你显示 dollar 的值，你会得到 0，euro 的值将为 1，pound 的值将为 2。你也可以为枚举类型可以取的任何常量值指定一个整数值。如果紧随其后的常量值没有给定整数值，它将被赋予前一个值加 1 的值。例如：

```
typedef enum {dollar=1, euro, pound} currency;
```

在这种情况下，dollar 将为 1，euro 为 2，pound 为 3。

这种新类型 currency 的变量可能取的值是花括号内包含的新常量值。例如，在声明 currency 枚举后，以下代码有效：

```
currency aCurrency = dollar;
aCurrency = pound;
```

## 声明函数原型

直到现在，你都必须在函数被调用之前定义它们（提供函数的代码）。你可能曾好奇过我让你输入代码的顺序，甚至尝试过不同的顺序，结果却受到了编译器的“责备”。

使用函数原型，你可以告知编译器它最终会看到该函数的定义——所以请相信我，让我在你到达那里之前先使用它。结果，编译器会允许你在定义之前使用它，但如果你欺骗编译器，它可不会高兴，你也不会。

要声明函数原型，你只需这样做：

```
void spendDollars (double dollars);
```

这样做意味着你可以将 spendDollars 的定义——即代码的实现——移到 main 之后。这的价值在下一章中会变得显而易见。

如果你一直跟随我，我将扩展你在上一个示例中所做的内容。如果你想从中断处的项目干净副本开始，可以使用第 5 章文件夹中示例 5D 文件夹里的项目。

![](img/c8314d682c4965b9dbd970a67d5e0ed1_155_0.png)

你现在将按照以下步骤修改 main.m 以使用函数原型：

- 1. 从你已有的代码开始，以加粗形式添加函数原型，并将 spendDollars 和 chargeEuros 的函数定义移到 main 之后，就像我在清单 5-2 中所做的那样。

## 清单 5-2：函数原型

```
#import <Foundation/Foundation.h>

typedef struct {
    float exchangeRate;
    double budget;
    double euroTransaction;
} budget;

budget vacationBudget;

void spendDollars (double dollars);
void chargeEuros (double euros);

int main (int argc, const char * argv[]) {
    vacationBudget.exchangeRate = 1.2500;
    vacationBudget.budget = 1000.00;
    double numberDollars = 100;
    double numberEuros = 100;

    spendDollars(numberDollars);
    NSLog(@"Converting %.2f US dollars into euros leaves $%.2f.", numberDollars, vacationBudget.budget);
    chargeEuros(numberEuros);
    NSLog(@"Charging %.2f euros leaves %.2f.", numberEuros,
    vacationBudget.budget);

    return 0;
}

void spendDollars (double dollars) {
    vacationBudget.budget -= dollars;
}

void chargeEuros (double euros) {
    vacationBudget.euroTransaction = euros * vacationBudget.exchangeRate;
    vacationBudget.budget -= vacationBudget.euroTransaction;
}
```

- 2. 单击项目窗口工具栏上的运行按钮来构建并运行应用程序。

你在调试器控制台中的输出应该如下所示：

```
Converting 100 US dollars into euros leaves $900.00
Charging 100 euros leaves $775.00
```

![](img/c8314d682c4965b9dbd970a67d5e0ed1_157_0.png)

你可以在第 5 章文件夹中的示例 5E 文件夹里的网站上找到完成的项目。

## 扩展程序的功能

因为我要从旧金山飞往欧洲，我决定顺便去伦敦游览。对我来说，没有什么比春季阵雨伴随着足以让雨水横吹的大风更棒的了。但在出发之前，我需要对我的程序进行一些添加。

显然，我首先需要做的是为我的英国之行创建一个新预算。这相当容易：

```
budget vacationBudgetEngland;
```

我需要这个新预算，因为英国的货币——以及汇率——与欧洲不同，我希望将两个预算分开。我还会将旧预算 vacationBudget 的名称改为 vacationBudgetEurope，以使事情更清晰。你可以在清单 5-3 中看到这一点。

然而，我面临的问题是如何更新 vacationBudgetEngland 变量？目前，使用单一预算时，我从每个函数中更新了 vacationBudget。但如果我有两个预算，vacationBudgetEurope 和 vacationBudgetEngland，我需要一种方法来让函数知道应该更新哪个预算。

一种方法是为每个国家创建一组函数。我可以创建 spendDollarsInEurope 和 spendDollarsInEngland 函数（以及相应的 changeForeignCurrencyEurope 和 changeForeignCurrencyEngland 函数，分别将欧元和英镑转换为美元），每个函数都会更新相应的预算。例如：

```
void spendDollarsInEurope (double dollars) {
    vacationBudgetEurope.budget -= dollars;
}
```

```
void spendDollarsInEngland (double dollars) {
    vacationBudgetEngland.budget -= dollars;
}
```

不知何故，这对我来说行不通。为我想访问的每个国家添加新函数不仅工作量很大，而且看起来也是一种浪费，因为，如你所见，它们基本上都是同一个函数——只是作用于不同的预算。

而且，如你所想象的，添加更多国家需要编写和测试新函数，这很快就会变得难以控制。记住，你希望自己的程序易于扩展和增强。

另一种方法，也是更明智的做法，是将函数应该操作的预算变量作为额外参数传递给它。因此，如果我在欧洲花费美元，我传入 vacationBudgetEurope。如果我在英国花费美元，我传入 vacationBudgetEngland。

这样，函数就会在正确的数据上操作。

这样做的机制并不那么简单直接。如前所述，我可以将结构体作为参数传递给函数，但这无法让我得到想要的结果。例如，如果我修改 spendDollars 函数以接受一个 budget 作为参数

```
void spendDollars (budget theBudget, double dollars) {
    theBudget.budget -= dollars;
}
```

然后我调用它并显示结果（numberDollarsInEuroland 是我声明的一个新变量，初始化为欧洲美元交易的金额）

```
spendDollars(vacationBudgetEurope,
    numberDollarsInEuroland);
NSLog(@"Converting %.2f US dollars into euros leaves
    $%.2f", numberDollarsInEuroland,
    vacationBudgetEurope.budget);
```

我会发现

```
Converting 100.00 US dollars into euros leaves $1000.00
```

哎呀！这是因为，如前所述，当你将变量作为参数传递给函数时，它会被复制。为了让函数修改预算变量中的成员，你必须将预算变量的指针作为参数。然后函数就可以直接操作该成员（变量）。

为了做到这一点，我将修改 spendDollars 函数以接受一个指向 budget 的指针作为参数，并使用该指针来访问和修改成员：

```
void spendDollars (budget *theBudget, double dollars) {
    theBudget->budget -= dollars;
}
```



我可以随后调用它并显示结果：

```
spendDollars(&vacationBudgetEurope,
 numberDollarsInEuroland);
NSLog(@"Converting %.2f US dollars into euros leaves
 $%.2f", numberDollarsInEuroland,
 vacationBudgetEurope.budget);
```

结果将是

```
Converting 100.00 US dollars into euros leaves $900.00
```

虽然我在第4章中介绍了指针，但我并没有真正解释如何以这种方式使用它们，所以我现在来解释。

把 vacationBudgetEurope 想象成一个装满钱的保险箱。到目前为止，函数都随意取用其中的钱。当我使用指针时，传递给函数的不是盒子里的内容，而是盒子的地址。函数调用中的 &vacationBudgetEurope 正是这个意思：

```
spendDollars(&vacationBudgetEurope,
 numberDollarsInEuroland);
```

&vacationBudgetEurope 是 vacationBudgetEurope 变量的地址。

然后在 spendDollars 函数本身中，函数不是直接从盒子里取钱，而是先通过地址找到盒子。这在 spendDollars 函数中通过使用箭头运算符来实现。箭头运算符告诉编译器，我要对一个地址的内容进行操作：

```
void spendDollars(budget* theBudget, double dollars) {
 theBudget->budget -= dollars;
}
```

箭头运算符是一种解引用运算符，用于指向结构体（以及对象）的指针，这些结构体和对象具有成员，使你能够访问你持有引用（地址）的对象的成员。你所做的称为对指针进行解引用。

![](img/c8314d682c4965b9dbd970a67d5e0ed1_159_0.png)

虽然对于结构体和对象，箭头运算符常被使用，但我也可以像在第4章中向你展示的那样访问 budget 变量：

```
(*theBudget).budget -= dollars;
```

将适当预算的指针传递过去，使添加去英国的行程变得相当简单。我需要声明并初始化新英国行程所需的变量：

```
budget vacationBudgetEngland;
vacationBudgetEngland.exchangeRate = 1.5000;
vacationBudgetEngland.budget = 2000.00;
double numberDollarsInPound = 100;
double numberPounds = 100;
```

我还需要修改代码来模拟交易：

```
spendDollars(&vacationBudgetEngland,
               numberDollarsInPound);
NSLog(@"Converting %.2f US dollars into pounds
        leaves $%.2f", numberDollarsInPound,
        vacationBudgetEngland.budget);
chargeForeignCurrency(&vacationBudgetEngland,
                      numberPounds);
NSLog(@"Changing %.2f pounds leaves $%.2f",
        numberPounds, vacationBudgetEngland.budget);
```

我还需要像刚才描述的那样修改 spendDollars 和 chargeForeignCurrency 函数，以使用 vacationBudgetEngland 变量的指针：

```
void spendDollars(budget* theBudget, double dollars) {
    theBudget->budget -= dollars;
}

void chargeForeignCurrency(budget* theBudget,
                           double foreignCurrency) {
    theBudget->exchangeTransaction =
        foreignCurrency*theBudget->exchangeRate;
    theBudget->budget -= theBudget->exchangeTransaction;
}
```

我还更改了一些名称，从 vacationBudget 改为 europeVacationBudget（如我所述），并将结构体成员名称从 euroTransaction 改为 transaction。当然，这还需要更改使用这些名称的代码。

好了，回到工作。在列表 5-3 中，我对更改部分加了粗体。

如果你一直跟着我做，我将扩展你在前一个示例中所做的内容。如果你想从你中断处的项目干净副本开始，可以使用第5章文件夹中 Example 5E 文件夹里的项目。

在 main 函数中，删除被注释的粗体、斜体、下划线代码，并添加列表 5-3 中显示的加粗代码。

## 列表 5-3：添加更多功能

```
#import <Foundation/Foundation.h>
typedef struct {
    float exchangeRate;
    double budget;
//double euroTransaction;
    double exchangeTransaction;
} budget;
//budget vacationBudget;
budget vacationBudgetEurope;
budget vacationBudgetEngland;
//void spendDollars (double dollars);
//void chargeEuros (double euros);
void spendDollars(budget *theBudget, double dollars);
void chargeForeignCurrency(budget *theBudget, double foreignCurrency);
int main (int argc, const char * argv[]) {
    //vacationBudget.exchangeRate = 1.2500;
    vacationBudgetEurope.exchangeRate = 1.2500;
    //vacationBudget.budget = 1000.00;
    vacationBudgetEurope.budget = 1000.00;
    //double numberDollars = 100;
    double numberDollarsInEuroland = 100;
    double numberEuros = 100;
    vacationBudgetEngland.exchangeRate = 1.5000;
    vacationBudgetEngland.budget = 2000.00;
    double numberDollarsInPoundland = 100;
    double numberPounds = 100;
    //spendDollars(numberDollars);
    spendDollars(&vacationBudgetEurope, numberDollarsInEuroland);
    //NSLog(@"Converting %.2f US dollars into euros leaves
    $%.2f", numberDollars, vacationBudget.budget);
    NSLog(@"Converting %.2f US dollars into euros leaves
    $%.2f", numberDollarsInEuroland, vacationBudgetEurope.budget);
    //chargeEuros(numberEuros);
    chargeForeignCurrency(&vacationBudgetEurope,
    numberEuros);
//NSLog(@"Charging %.2f euros leaves $%.2f", numberEuros,
    vacationBudget.budget);
NSLog(@"Charging %.2f euros leaves $%.2f", numberEuros,
    vacationBudgetEurope.budget);
spendDollars(&vacationBudgetEngland,
    numberDollarsInPoundland);
NSLog(@"Converting %.2f US dollars into pounds leaves
    $%.2f", numberDollarsInPoundland,
    vacationBudgetEngland.budget);
chargeForeignCurrency(&vacationBudgetEngland,
    numberPounds);
NSLog(@"Charging %.2f pounds leaves $%.2f", numberPounds,
    vacationBudgetEngland.budget);

    return 0;
}
//void spendDollars (double dollars) {
//    vacationBudget.budget -= dollars;
//}

void spendDollars(budget* theBudget, double dollars) {
    theBudget->budget -= dollars;
}

//void chargeEuros (double euros) {
//    vacationBudget.euroTransaction = euros*vacationBudget.
//    exchangeRate;
//    vacationBudget.budget -= vacationBudget.
//    euroTransaction;
//}

void chargeForeignCurrency(budget* theBudget, double
    foreignCurrency) {
    theBudget->exchangeTransaction =
    foreignCurrency*theBudget->exchangeRate;
    theBudget->budget -= theBudget->exchangeTransaction;
}
```

你在调试器控制台中的输出应如下所示：

```
Converting 100.00 US dollars into euros leaves $900.00
Charging 100.00 euros leaves $775.00
Converting 100.00 US dollars into pounds leaves $1900.00
Charging 100.00 pounds leaves $1750.00
```

你可以在第5章文件夹中 Example 5F 文件夹里的网站上找到完成的项目。

## 关于可扩展性和可增强性的思考

虽然你刚才做的更改确实使添加新国家变得更容易（例如，你只需为新西兰声明另一个预算，并根据需要调用 spendDollars 和 chargeForeignCurrency 函数），但这种方法充满危险。

例如，这种模块设计的一个问题是数据本身对所有函数都可访问，一个出错的函数可能认为它正在更新 vacationBudgetEngland。由于输入或复制粘贴错误（我这边很容易发生），它最终可能会更新 vacationBudgetEurope 而不是 vacationBudgetEngland。

也许你认为这是那种如果你工作得当通常不会发生的理论问题。不过，当我为这个示例编写代码时，我确实犯了这个错误——我本想输入 vacationBudgetEngland，却输入了 vacationBudgetEurope。

但更重要的是，如果你想更改结构体，就必须找出所有使用它的函数并进行更改。例如，假设我决定更改 budget 成员，使其继续保存初始预算，并添加一个名为 whatsLeft 的新变量来让我知道剩余余额？在这个程序中，这不是问题，因为我只需更改两个函数。但在更复杂的程序中，我可能会有到处都在使用 budget 的函数，我需要找到并更改它们。

此外，这个程序的可扩展性不强。例如，如果你想为新西兰拥有不同类型的预算，比如一个用于跟踪羊毛购买的预算，你要么必须将其添加到你访问过的所有国家（即使你只在新西兰使用它），要么就必须为新西兰创建一个特殊的结构体，并重写 spendDollars 和 chargeForeignCurrency 函数以使用新结构体。如果之后出于任何原因需要回去更改原始结构体，你就必须记住同时更改两个结构体以及所有使用它们的函数。





## 第 6 章

## 为你的程序增添更多“类”

### 本章内容

- 理解对象和类
- 剖析面向对象程序
- 定义程序接口
- 实现接口
- 检查程序逻辑
- 使用多个源文件
- 了解命名规范
- 使用 id 和 nil

本章介绍对象、类和消息，以及基于函数和全局数据的程序与基于对象的程序之间的区别。我将向你详细介绍在程序中使用对象和类的机制。

我还将向你介绍封装的一些基本概念。封装不仅仅是将实例变量隐藏在对象的“墙”后面，当你阅读本章和本书其余部分时，你会看到这一点。

我还将解释并说明使用对象的一些优势，但坦白说，在这方面我只是浅尝辄止。随着你继续阅读本书，我将进行说明，而你也会自行发现更多。

## 理解对象及其类

在第 5 章中，我向你展示了为了让程序更易于扩展需要做什么。你创建了两个函数 spendDollars: 和 chargeForeignCurrency:，它们使用指向 budget 变量的指针。然后，你可以根据所在的位置（欧洲或英国）将指针传递给 vacationBudgetEurope 或 vacationBudgetEngland，函数将针对该国家的数据进行操作。

你创建的程序架构如下所示（暂时省略 main 函数和函数实现）：

```
typedef struct {
    float exchangeRate;
    double budget;
    double exchangeTransaction;
} budget;

void spendDollars (budget *theBudget, double dollars);
void chargeForeignCurrency (budget *theBudget,
                           double foreignCurrency);
```

正如我所指出的，这样做的问题是，如果我想更改结构体，就必须找出所有使用它的函数并进行修改。在这样一个小程序中这很简单（毕竟只有两个函数），但在更复杂的程序中，各处的函数都可能在使用 budget 结构体。

这是面向对象编程通过封装解决的问题之一。

## 从函数和全局数据转向对象和类

你可能已经猜到，面向对象程序围绕对象构建——这并不奇怪。对象将数据与可以使用或影响该数据的特定操作打包在一起。一个提供与 budget 结构体及其使用函数相同功能的类如下所示：

```
@interface

Budget : NSObject {
    float exchangeRate;
    double budget;
    double exchangeTransaction;
}

- (void) spendDollars: (double) dollars ;
- (void) chargeForeignCurrency: (double) foreignCurrency;

@end
```

如果你仔细看，可以看到我（大部分情况下）将 budget 结构体中的元素和函数原型移到了一个名为 Budget 的类中（忽略 @interface 和 @end 等一些细节）。

类定义类似于结构体定义，因为它定义了数据元素（称为实例变量），这些元素成为每个实例的一部分。但类扩展了数据结构的概念——它同时包含数据和函数，而不仅仅是数据。然而，函数变成了方法，这些方法既指定又实现了类的行为。

这个类定义是对象的模板；它声明了成为该类每个对象一部分的实例变量，以及该类所有对象都可以使用的方法。

类是表示对象类型的结构——就像第 5 章中的 struct 一样——而对象是存在于计算机内存中的东西。对象是类的一个实例化（这里是个大计算机科学术语）。用更通俗的话说，类是一种类型（就像 budget 或 int 一样），而对象就像一个变量。

当我使用“类”这个词时，我指的是你编写的代码；当我使用“对象”这个词时，我指的是运行时的行为。

在第 5 章中，你声明了一个 budget 类型的结构体，然后声明了两个 budget 类型的变量：

```
budget vacationBudgetEurope;
budget vacationBudgetEngland;
```

当你使用类时，你会做类似的事情：

```
Budget *europeBudget = [Budget new];
Budget *englandBudget = [Budget new];
```

类的每个实例（对象）都有为其自己的一组实例变量分配的内存，这些变量存储特定于该实例的值。

当你从类创建对象时，你本质上是在内存中创建一个保存其实例变量的结构体。但是，尽管每个对象都有自己的实例变量，该类的所有对象都共享同一组方法。方法如何知道使用哪个对象的实例变量是一个有趣的故事，我稍后会告诉你。

操作（或函数）被称为对象的方法；它们影响的数据是其实例变量。本质上，对象将一个数据结构（实例变量）和一组函数（方法）打包成一个自包含的编程单元。然后，你通过向对象发送消息来要求它为你做某事，例如从预算中减去你刚刚花费的金额。

当对象接收到消息时，它会执行相应方法中的代码。

这种封装解决了更改数据结构可能产生的广泛影响问题。只有与数据打包在一起的对象的方法才能访问或修改该数据，尽管对象可以，而且通常确实会，通过其方法将数据提供给其他对象。

表面上看，这可能只是在更改一些术语——用方法代替函数，用实例变量代替结构体成员，用消息代替函数调用——但本质上，这是一种非常不同的方法。

还有一点——在 Objective-C 中，类有两个部分：

- 一个接口，声明类的方法和实例变量并命名其超类（别担心，我会解释所有这些）
- 一个实现，实际定义类——即实现其方法的代码

这两个部分几乎总是分在两个文件中（虽然你可以有更多），但为了简化事情，我将把这推迟到稍后，在“将财富分散到各个文件中”这一节中进行。

## 创建接口

你从接口开始你的面向对象奇幻之旅。面向对象世界中的接口是对你可以依赖的对象行为的公开承诺。

我想从一个新项目开始。第 2 章详细说明了如何操作，如果你需要更多信息，请参阅该章。

要在程序中开始使用对象，你需要执行以下操作：

- 1. 启动 Xcode。

我让你在这里创建一个新项目。你可以这样做，也可以跳过步骤 2 到 6，直接从网站第 6 章文件夹中的第 6 章 Start Here 文件夹里的项目开始。

- 2. 选择“文件 > 新建 > 项目”创建新项目。
- 3. 在新建项目窗口中，在 OS X 标题下单击“应用程序”。
- 4. 从显示的选项中选择“命令行工具”。然后单击“下一步”。





- 5. 在 Product Name 字段中输入名称 Budget Object，从 Type 下拉菜单中选择 Foundation，并选中复选框 Use Automatic Reference Counting；然后单击 Next。

- Xcode 显示一个标准的“保存”表单。

- 6. 选择一个保存位置（桌面即可），然后单击 Save。

单击 Save 后，Xcode 会创建项目并打开项目窗口。有关项目窗口的更多信息，请参见第 2 章。

- 7. 从一个空的 main 函数开始。

我在第 4 章中介绍了这一点。你需要删除 main 中的所有语句，除了 return 0;，以便最终得到一个如下所示的 main 函数：

```
#import <Foundation/Foundation.h>

int main (int argc, const char * argv[]) {
    return 0;
}
```

## 声明类接口

类接口的目的是为类的用户提供使用该类所需的信息。类接口的声明以编译器指令 @interface 开始，以指令 @end 结束。（所有 Objective-C 编译器指令都以 @ 开头。）你可以在此处看到：

```
@interface ClassName : ItsSuperclass {
    instance variable declarations
}
method declarations
@end
```

在接口中，你指定以下内容：

- 类的名称和超类：
- @interface ClassName : ItsSuperclass {

一个类可以基于另一个称为其超类的类，并继承该类的所有方法和实例变量。我在第 10 章中解释继承。现在请跟随我即可。

- 类的实例变量。实例变量对应结构体中的成员（变量声明）。

- 类的方法。方法对应第 5 章中讨论的函数原型。

例如，以下是 Budget 类的接口：

```
@interface Budget : NSObject {
    float exchangeRate;
    double budget;
    double exchangeTransaction;
}
- (void) createBudget: (double) aBudget
    withExchangeRate: (float) anExchangeRate;
- (void) spendDollars: (double) dollars;
- (void) chargeForeignCurrency: (double) foreignCurrency;
@end
```

按照惯例，类名以大写字母开头（例如 Budget）；类的实例变量和方法通常以小写字母开头（例如 exchangeRate: 和 spendDollars:）。

接口包含四个部分，我希望你在接下来的四个部分中将它们输入到空的 main 文件中。各部分按以下顺序出现：

- 1. @interface 编译器指令和第一行
- 2. 实例变量
- 3. 方法
- 4. @end 编译器指令

## 输入 @interface 编译器指令和第一行

在第一行 #import <Foundation/Foundation.h> 之后、main 之前输入以下代码：

```
@interface Budget : NSObject {
```

@interface 告诉编译器你正在声明一个新类。你还会看到 Xcode 自动为你添加 @end 以平衡 @interface。

Budget : NSObject 声明新类名称并将其链接到其超类。

在此例中，Budget 是新类的名称。这与声明结构体完全相同（好吧，差不多）（参见第 5 章）。

@interface 行上的 : NSObject 告诉编译器，Budget 类是 NSObject 类的子类或“子类”。正如我所解释的，Budget 将继承 NSObject 的所有方法和实例变量。这意味着，就所有实际目的而言，即使你在类声明中看不到它们，Budget 也包含 NSObject 中的所有实例变量和所有方法。

因为 Budget 继承自 NSObject，所以它具有 Objective-C 对象在运行时所需的所有功能。

在本章中，当你输入文本时，Xcode 会尝试帮助你。例如，当你开始输入 @interface 时，Xcode 会显示一个弹出窗口，其中包含它认为你想要执行的操作的建议，如图 6-1 所示。本章中的说明假设你已忽略 Xcode 的建议，并按所示内容输入。但是，随着你对 Objective-C 编程越来越熟悉，你会发现 Xcode 确实非常有用，可以介入并协助你处理大部分枯燥的编程工作，以便你专注于重要的事情。你可以在 Xcode 偏好设置的“文本编辑”选项卡中修改 Xcode 的代码补全行为。

![](img/c8314d682c4965b9dbd970a67d5e0ed1_172_0.png)

## 图 6-1：Xcode 只是想提供帮助。

## 输入实例变量

在开始声明新类后，你需要向编译器说明各种数据片段——实例变量和方法。

在 @interface Budget : NSObject 之后的行上输入以下代码行：

```
float exchangeRate;
double budget;
double exchangeTransaction;
}
```

exchangeRate、budget 和 exchangeTransaction 是 Budget 类对象的实例变量。

之所以称它们为实例变量，是因为当你创建 Budget 类的对象时，你正在创建类的一个实例，这意味着对于你创建的每个类对象，你都会为其变量分配一定量的内存（就像为结构体所做的那样）——实例变量通常缩写为 ivars。请注意，实例变量对应于结构体中使用的变量：

- exchangeRate 是当前的，嗯，汇率——例如，获得一欧元或一英镑需要花费多少美元。
- budget 保存我在特定国家/地区剩余可花费的美元金额。
- exchangeTransaction 是外币交易的美元金额。

![](img/c8314d682c4965b9dbd970a67d5e0ed1_173_0.png)

Objective-C 区分大小写。在前面的代码中，Budget 和 budget 不是同一个东西——Budget 是一个类，而 budget 是一个变量。

因为你在类定义中声明了 budget、exchangeRate 和 exchangeTransaction，所以每次创建 Budget 对象时，它都会包含这三个实例变量。因此，Budget 类的每个对象都有自己的 budget、exchangeRate 和 exchangeTransaction。右花括号告诉编译器，你已完成对 Budget 的实例变量的指定。

## 输入方法

在右花括号 (}) 之后的行上输入以下代码行：

```
- (void) createBudget: (double) aBudget
    withExchangeRate: (float) anExchangeRate;
- (void) spendDollars: (double) dollars;
- (void) chargeForeignCurrency: (double) foreignCurrency;
```

在 Objective-C 中，这些代码行称为 *方法声明*。它们公开了 Budget 已实现的行为——也就是说，这是 Budget 类对象可以执行的操作。

方法声明在功能上与你在上一章中声明的函数原型相似，尽管它们看起来大不相同。那么，让我来解释一下方法。

我先从 spendDollars: 开始（我现在来讲 createBudget:withExchangeRate:）：

```
- (void) spendDollars: (double) dollars;
```

开头的短划线表示这是 Objective-C 方法的声明。这是区分方法声明和函数原型的一种方法，函数原型没有开头的短划线。

短划线之后是方法的返回类型，用括号括起来。方法可以返回与函数相同的类型，包括标准类型（int、float 和 char）以及对其他对象的引用（对象引用类似于你在第 5 章中使用的指向结构体的指针）。

spendDollars: 是一个接受 double 类型单个参数的方法。请注意，方法使用 : 而不是函数中用于指示参数的括号。还请注意，冒号是方法名的一部分，就像你之前看到我提到 spendDollars: 方法时一样。最后，不接受参数的方法名称中没有 :。

函数和方法声明之间的另一个区别是，在方法声明中，返回类型和参数类型都用括号括起来。这是将一种类型强制转换为另一种类型的标准语法（如果需要，你可以参考第 4 章，其中我解释了强制转换运算符）。

虽然此方法不返回值，但它可以返回，就像任何函数一样，方式也相同：

```
return someValue;
```

就所有实际目的而言，chargeForeignCurrency 也是一样的：

```
- (void) chargeForeignCurrency: (double) foreignCurrency;
```

最后，你来到了令人昏昏欲睡的部分——createBudget:withExchangeRate：

```
- (void) createBudget: (double) aBudget
withExchangeRate: (float) anExchangeRate;
```

![](img/c8314d682c4965b9dbd970a67d5e0ed1_174_0.png)





createBudget:withExchangeRate: 是一个方法，用于初始化特定国家预算对象的值——预算和汇率。在第 5 章中，你在 main 中通过将这些值分配给 budget 结构体的成员来完成此操作。例如：

```
vacationBudgetEurope.exchangeRate = 1.2500;
vacationBudgetEurope.budget = 1000.00;
...
vacationBudgetEngland.exchangeRate = 1.5000;
vacationBudgetEngland.budget = 2000.00;
```

但是因为（如我将在本章后面的“实例变量作用域”部分中解释的那样），你无法访问 Budget 对象中的实例变量（重复说三遍“封装”，然后点击你的鞋跟），你需要创建一个方法来为实例变量赋予初始值。初始化是 Objective-C 的重要组成部分，我将在第 12 章中详细解释。

虽然你可能能猜到该方法接受两个参数，但声明的语法可能不是你熟悉的（这可真是个经典的轻描淡写）：

```
- (void) createBudget: (double) aBudget
withExchangeRate: (float) anExchangeRate;
```

当你有多个参数时，参数会在冒号之后的方法名中声明。使其有趣的地方在于，第一个参数之后的额外参数都有一个名称。事实上，真正的方法名是 createBudget:withExchangeRate:。

虽然这看起来可能令人困惑，但在操作上它与函数并无不同。例如，在你的方法中，你通过使用标识符来访问参数，就像你在第 5 章中使用的函数一样。在这里，标识符是 aBudget 和 anExchangeRate。

参数名称是方法与函数之间的主要区别之一。

参数名称使你更容易理解代码中的消息。createBudget:withExchangeRate: 听起来确实很悦耳。当你创建自己的方法时，请像我刚才那样命名它们——使它们更接近句子。这种命名方法使将参数与其用途匹配变得容易得多。这解决了在代码中使用函数时可能遇到的问题之一——在阅读代码时，如果不查看函数，你无法判断函数调用中的每个参数是用来做什么的。

这确实需要一些时间来适应，但一旦你习惯了，你就会非常喜欢它。

如果方法接受参数，它会有一个或多个冒号，对应参数的数量。如果不接受参数，则没有冒号。如果你不打算指定完整名称，则在名称后添加与参数数量对应的冒号数量。例如，`createBudget:withExchangeRate:` 表示它接受两个参数。

因为 `createBudget:withExchangeRate:` 不会返回任何内容，我使用 `void` 来表示不存在返回值。

## 进入 @end 编译器指令

键入 @end。

这告诉编译器，你已完成 `Budget` 接口声明。

接口已完成！这是 `Budget` 类的完整接口。现在，任何使用此对象的人都知道，这个类有三个方法可以创建新预算、花费美元以及以外币收费。虽然他或她也可以看到存在三个实例变量，但除非他或她打算修改该类，否则这不应该是关注点。

## 实例变量作用域

如你在第 5 章中所见，实例变量的作用域限定在（可在其中访问）它们所在的代码块内。这可以是一个函数、函数内的代码块，或者在此例中，是一个类。正是这种内置的作用域机制允许对象隐藏其数据。但为了提供灵活性，在涉及类时（Objective-C 对 C 的扩展又来了），你可以通过使用编译器指令，实际上将作用域显式设置为三个不同的级别：

- @private：实例变量仅在声明它的类内可访问。
- @protected：实例变量在声明它的类内以及继承它的类内可访问。如果你未指定任何内容，这是默认值。
- @public：实例变量在任何地方都可访问。

还有一种方法可以使用类别来达到与使用 @private 禁止访问类数据相同的效果。我将在第 16 章中解释类别，并在此章中介绍此方面。

不要使用 @public！如果你使用了——直接进监狱，不经过“起点”，也不收取 200 美元。如果你不明白为什么，请重读本章的第一部分、上一章的最后一部分以及第 3 章。

还存在另一个级别：@package：在 64 位机器上，实例变量在定义类的框架内表现得像 @public，但在框架外则表现得像 @private。我提到它是因为你可能在某些 Cocoa 头文件中看到它，但这超出了本书的范围。

你刚才所做的实现了面向对象编程中的一个基本概念——封装。数据和函数现在都是对象的成员。你不再使用一组全局变量或作为参数在函数之间传递的结构体。相反，你使用具有自己的数据和函数作为成员的对象。

既然你已经完成了接口，是时候编写让这个类真正发挥作用的代码了。

## 实现 — 编写方法

我之前在本章中讨论过的 @interface 指令声明了类的接口。这是另一位开发者（甚至是你自己）可以用来了解类的功能和行为的地方。但真正的工作是在实现中描述和完成的。

与接口一样，我将实现分解为若干步骤，并在你进行过程中解释你正在做什么。以下是步骤：

1. 添加实现编译器指令。
2. 定义 createBudget: 方法。
3. 定义其余方法。

## 添加实现编译器指令

在 @end 语句之后、main.m 中的 main 之前键入以下代码行：

```
@implementation Budget
```

@implementation（与 @interface 类似）是一个编译器指令，表示你即将呈现实现类的代码。类名出现在 @implementation 之后。这里是你编写各个方法定义的地方。（这里，顺序无关紧要——方法不必按照它们在 @interface 中出现的顺序排列。）再次说明，Xcode 会添加 @end 以提供帮助并节省你的输入。

事实上，你可以在 @implementation 中添加未在 @interface 中声明的方法。在其他语言中，这些可能被视为私有方法。但在 Objective-C 中并非如此，Objective-C 没有私有方法——你添加到实现中但不在接口中的方法，仍然可以被其他对象访问。

![](img/c8314d682c4965b9dbd970a67d5e0ed1_178_0.png)

## 定义 createBudget: 方法

在 @implementation Budget 之后键入以下代码行：

```
- (void) createBudget: (double) aBudget
withExchangeRate: (float) anExchangeRate {
exchangeRate = anExchangeRate;
budget = aBudget;
}
```

这是你全新的初始化函数。createBudget:withExchangeRate: 定义的第一行与 @interface 部分中的声明非常相似（希望如此），只不过末尾不是分号，而是一个花括号。请注意，你有一个名为 aBudget 的参数和一个名为 budget 的实例变量。如果你将该参数命名为 budget，当你尝试访问 budget 变量时，编译器将需要决定你指的是哪一个。你会发现，编译器会毫不含糊地告诉你，它将从你的方法代码中隐藏该实例变量。我在图 6-2 中为了说明这一点，把我漂亮的代码搞得面目全非。

你希望在方法声明中使用类似 aBudget 的名称，因为它准确地告诉读者该参数的用途。不过，一般来说，正如你将看到的，我不希望用户知道这正在初始化一个实例变量。我将在第 14 章解释属性时，说明原因，并进一步介绍封装。





方法体，正如你所料，包含以下指令：

```
exchangeRate = anExchangeRate;
budget = aBudget;
```

![](img/c8314d682c4965b9dbd970a67d5e0ed1_179_0.png)

图 6-2
编译器的报复。

如我之前解释的，在第5章中你编写的程序里，你在main中进行了此初始化：

```
vacationBudgetEurope.exchangeRate = 1.2500;
vacationBudgetEurope.budget = 1000.00;
vacationBudgetEngland.exchangeRate = 1.5000;
vacationBudgetEngland.budget = 2000.00;
```

但现在你是一名正式的面向对象程序员，出于几个原因，你不想以这种方式给变量赋值。首先，你将那些实例变量设为了protected（默认），因此你无法访问它们。但即使你能访问，你也不想这样做，因为这违反了封装原则。

## 定义其余的方法

在createBudget:withExchangeRate:方法之后输入以下代码行：

```
- (void) spendDollars: (double) dollars {
    budget -= dollars;
    NSLog(@"Converting %.2f US dollars into foreign currency leaves $%.2f", dollars, budget);
}

- (void) chargeForeignCurrency: (double) foreignCurrency {
    exchangeTransaction = foreignCurrency*exchangeRate;
    budget -= exchangeTransaction;
    NSLog(@"Charging %.2f in foreign currency leaves $%.2f", foreignCurrency, budget);
}
```

由于本书页面的尺寸限制，我有时不得不将一些非常长的代码行拆分开。你可以在上面代码中的两条NSLog语句中看到这一点。如果你完全按照上面所示输入代码行，即在第一条NSLog语句中foreign currency和leaves $.2f之间换行，则调试控制台将在其输出中包含该换行。之所以会这样，是因为双引号（*）之间的所有文本都被视为一个连续的片段，这包括空格和换行。为避免这种情况，你应将带引号的文本字符串保持在同一行上。

这两个方法与你之前使用的函数几乎相同。我还将NSLog语句从main移到了方法中，因为这样可以让我在方法被调用时跟踪它们。

你使用这些NSLog语句的唯一目的就是为了能够跟踪程序中发生的事情，因此不必过分关注显示的内容。我在第17章和第18章中添加了真正的用户界面。

## 探索程序逻辑

既然你已经声明了对象，是时候对它们做点什么了。虽然看起来我一直在倒着来，这确实是事实，但现在是时候进入程序的核心内容了（如果你喜欢，也可以说是豆腐）。请记住，我之所以一直倒着来，是因为在编程、生活、烹饪（以及绘画）中，大部分工作都在准备阶段。等一切准备就绪后，执行应该很容易，正如你将看到的，确实如此。

注意：你仍在main.m文件中工作。如果需要，向下滚动以找到main函数。它应该如下所示：

```
#import <Foundation/Foundation.h>

int main (int argc, const char * argv[]) {

    return 0;
}
```

## 在main函数中编写功能

我现在带你一步步编写main函数。我将其分解为一系列步骤：

- 1. 声明局部变量
- 2. 实例化一个对象
- 3. 向你的对象发送消息
- 4. 添加英格兰的代码

## 声明局部变量

在程序中，你首先要做的是声明一些局部变量，就像在第5章中所做的那样。

在main的第一个大括号之后、return 0;语句之前输入以下代码行：

```
double numberDollarsInEuroland = 100;
double numberEuros = 100;
double numberDollarsInPoundland = 100;
double numberPounds = 100;
```

![](img/c8314d682c4965b9dbd970a67d5e0ed1_181_0.png)

Xcode会在你刚输入的行左侧以及活动查看器中显示一个警告指示器——一个黄色三角形。别慌！Xcode是在告诉你，这些变量已被初始化，但Xcode尚未看到它们被使用——还没有。在本节后面输入更多代码后，这些警告将消失。

## 实例化一个对象

接下来你要做的是实例化一个对象。

在你刚声明的变量之后输入以下代码行：

```
Budget *europeBudget = [Budget new];
```

恭喜！你已经实例化（创建）了第一个对象，并向它发送了一条消息。

要创建新对象，你需要向你感兴趣的类发送new消息。消息传递是使用Objective-C对象的重要组成部分，它与你一直在使用的函数调用非常不同。

首先，发送消息的语法是

```
[receiver message : arguments];
```

消息的接收者可以是对象，也可以是类。Objective-C更有趣的特性之一是，你可以向类发送消息。如果你之前没有做过面向对象编程，向类发送消息对你可能毫无意义。但如果你是从C++之类的语言转过来的，这会非常有趣。类方法使你能够实现不特定于对象，但适用于整个类的行为。

![](img/c8314d682c4965b9dbd970a67d5e0ed1_182_0.png)

为对象定义的方法称为实例方法，为类定义的方法称为类方法。虽然我在本书中提到了类方法，但你不会使用它们。我只有在需要将它们与实例方法区分开，并且你确实需要知道它们时才会提及它们——例如在第13章中。

你输入的代码行是

```
Budget *europeBudget = [Budget new];
```

向Budget类发送new消息。new方法（继承自NSObject）按顺序执行两件事：

- 1. 为对象分配内存以保存其实例变量。
- 2. 向新对象发送init消息。

默认的init方法会（多少）将其实例变量初始化为0。暂时这工作正常。虽然初始化听起来很无聊，但它却是使用对象的非常重要的一部分。在第12章和第13章中，我将详细介绍初始化，并向你展示如何为你的对象编写适当的init方法。

![](img/c8314d682c4965b9dbd970a67d5e0ed1_183_0.png)

在运行时，会为每个类创建一个类对象——一个知道如何构建属于该类的新对象的对象。

这里重要的是，返回的是指向已分配用于保存该对象实例变量的内存的*指针*。这与你在第5章中所做的类似，当时你为声明的每个`budget`结构体创建了一个指针。我将在第13章中详细介绍内存分配。（如果你对指针还比较模糊，请参阅第4章。）

## 向你的对象发送消息

在`Budget *europeBudget = [Budget new];`之后输入以下代码行：

```
[europeBudget createBudget:
1000.00 withExchangeRate:1.2500];
[europeBudget spendDollars:numberDollarsInEuroland];
[europeBudget chargeForeignCurrency:numberEuros];
```

你刚刚向刚刚实例化的`europeBudget`对象发送了三条消息。看看第一条消息：

```
[europeBudget createBudget:
1000.00
withExchangeRate:1.2500];
```

使用指向该对象的`europeBudget`指针，你正在向它发送`createBudget:withExchangeRate:`消息，参数为1000.00和1.2500。正如我解释的，净结果与你在`main`函数中对结构体成员进行的初始化相同。

相反，你使用此方法以预算和汇率初始化对象。正如你将看到的，我在这里进行的初始化相当基础，尤其是与几章后你将要做的相比，但目前它能完成任务。

初始化后，你向`europeBudget`对象发送的下一条消息告诉它你刚刚花了多少美元（它有一个参数`numberDollarsInEuroland`，就像函数一样）：

```
[europeBudget spendDollars:numberDollarsInEuroland];
```

第三条消息报告一笔信用卡交易：

```
[europeBudget chargeForeignCurrency:numberEuros];
```

我最初学习面向对象编程时产生的一个问题是：`europeBudget`方法代码（其中只有一部分



单个副本存在) 如何访问对象的 ivars（实例变量），它们位于内存中的某个位置？

答案非常巧妙。当你在 Objective-C 中发送消息时，一个名为 self 的隐藏参数（指向对象实例变量的指针）会被传递给接收对象。例如，在代码

```
[euroBudget spendDollars:numberDollarsInEuroland];
```

中，该方法将 euroBudget 作为其 self 参数传递。而你在方法 chargeForeignCurrency: 中编写的代码看起来像

```
NSLog(@"Converting %.2f US dollars into foreign currency leaves $%.2f", dollars, budget);
```

编译器实际上所做的是修改你的代码，使其在概念上看起来像这样：

```
NSLog(@"Converting %.2f US dollars into foreign currency leaves $%.2f", dollars, self->budget);
```

这应该很熟悉。这就是你在第 5 章中访问结构体成员所做的事情。-> 是箭头运算符。它仅用于指向对象的指针（以及结构体）。请参见第 4 章以复习有关指针的内容。

当你创建对象时，每个对象都会获得一个新指针，当你向特定对象发送消息时，与该对象关联的指针将成为 self 参数。

## 为英国添加代码

首先，你需要为英国创建 Budget 对象。（毕竟，我不想身无分文地待在英国。）然后，你也能向它发送消息了。

在 return 0; 语句之前键入以下代码行，以完成 main：

```
Budget *englandBudget = [Budget new];

[englandBudget createBudget:2000.00
        withExchangeRate:1.5000];
[englandBudget spendDollars:numberDollarsInPoundland];
[englandBudget chargeForeignCurrency:numberPounds];
```

你刚刚编写了一个实现面向对象编程基本概念之一——封装——的程序。数据及其操作现在都封装在 budget 对象中。

你不再使用一组全局变量或作为参数从一个函数传递到另一个函数的结构体。相反，你拥有具有自身数据和作为成员嵌入的函数的对象。（我知道我之前说过这一点，但值得重复。）

## 构建和运行应用程序

要构建和运行应用程序，请单击工作区窗口工具栏上的 Run 按钮。

调试器控制台中的输出应如下所示：

```
Converting 100.00 US dollars into foreign currency leaves $900.00
Charging 100.00 in foreign currency leaves $775.00
Converting 100.00 US dollars into foreign currency leaves $1900.00
Charging 100.00 in foreign currency leaves $1750.00
```

![](img/c8314d682c4965b9dbd970a67d5e0ed1_185_0.png)

你可以在网站上的 Example 6A 文件夹中找到完成的项目，该文件夹位于 Chapter 6 文件夹中。

## 扩展程序

在第 4 章中，我提出了关于扩展程序能力的两个担忧。第一个担忧是，当所有函数都能访问所有数据，并且依赖于该数据的结构时，你面临的脆弱性，这主要通过将数据封装在对象中来解决。数据成为内部实现细节；对象外部的所有数据用户所知道的，只是他们可以期望从对象中获得的行为。

但是，如果另一个对象需要知道你英国预算中剩余的金额，例如？这就要求你添加一个提供该信息的方法。请注意，我说的是信息，而不是实例变量。向任何需要它的对象提供预算信息成为对象的责任。然而，这并不意味着实例变量必须保存该信息。这使得你可以改变表示该数据的方式，也使得你可以改变为对象选择的实例变量。在前一章中，我提到了如果我想更改函数使用的 `struct` 会遇到的问题。现在做出这种更改，以你应该使用的方式使用类和对象，将不会影响那些正在使用该信息的对象！

因此，尽管其内部数据结构是类接口的一部分，但实际上，对象的功能应仅由其方法定义。作为类的用户，你不应该依赖于返回某些数据的方法与实例变量之间的一一对应关系。有些方法可能返回未存储在实例变量中的信息，有些实例变量可能拥有永远不会在对象外部见天日的数据。

这使得你的类可以随时间演变（记住第 3 章，我在那里谈到了变化的必然性）。只要消息是你与类交互的方式，对实例变量的更改实际上不会影响其接口和使用该类的其他对象——这就是重点。

但是我的第二个担忧呢——如果我想要一种新的预算，或者想要将我的 `Budget` 对象定制为新西兰以跟踪我的羊购买情况呢？我是否必须获取旧对象，复制粘贴它，然后添加新功能——从而创建一个我需要与现有的 `Budget` 对象并行维护的新对象？

如你所料，答案是，“当然不是！”但要确切了解如何做到这一点，你必须等到第 10 章，届时我将讨论继承。

此外，你还会做更多事情来使你的程序更具可扩展性，你将在第 11 章中发现这一点。

## 将财富分散到多个文件中

到目前为止，你所做的一切都已添加到单个源文件中。你的所有项目都创建了一个文件 `main.m`，你在其中编写了所有代码。虽然这对你迄今所做的工作有效，但当你开始开发自己的应用程序时，它将无法扩展。随着程序变大，在单个文件中滚动变得更加困难。（其他超出本书范围的问题，暂时不应该让你担心。）但存在一个几乎所有人都使用的深思熟虑的解决方案来解决这个问题。

即使是为 iOS 或 Mac OS 编写最简单的程序时，我也会将内容分成多个文件。

如你所见，Objective-C 类的源代码分为两部分。一部分是接口，它提供了类的公共视图。@interface 指令包含使用类所需的所有信息。

类源代码的另一部分是实现。@implementation 指令包含方法定义。

![](img/c8314d682c4965b9dbd970a67d5e0ed1_187_0.png)

由于类定义自然地分为接口和实现，类的代码通常沿着同样的思路分成两个文件。一部分保存接口组件：类的 @interface 指令以及任何枚举、常量、#defines 等。由于 Objective-C 的 C 语言传统，这通常放入头文件中，头文件的名称与类相同，后缀为 .h。例如，类 Budget 的头文件将命名为 Budget.h。

![](img/c8314d682c4965b9dbd970a67d5e0ed1_187_1.png)

所有实现细节，例如类的 @implementation 指令、全局变量定义、方法定义（实现）等，都放入与类同名且后缀为 .m 的文件中。Budget.m 将是你类的实现文件。

我首先让你在项目导航器窗格中创建一个新组来保存新文件。组（图标看起来像黄色文件夹）提供了一种组织项目中源文件的方式。（例如，你可以为用户界面类创建一个组，为模型类创建另一个组，以便更轻松地浏览项目。）当你设置组时，Xcode 实际上不会移动任何文件或在硬盘上创建任何目录。组关系只是 Xcode 维护的一个美妙幻想。

之后，你将创建文件本身。

![](img/c8314d682c4965b9dbd970a67d5e0ed1_187_2.png)

如果你一直跟着我，我将扩展你在上一个示例中所做的内容。如果你想从你中断处的干净项目副本开始，可以使用 Chapter 6 文件夹中 Example 6A 文件夹里的项目。

你将按照以下步骤将 Budget 类移动到其自己的文件中：

- 1. 单击 Budget Object 项目图标，然后选择 文件:新建:组（参见图 6-3）。

你会得到一个全新的名为 New Group 的文件夹，已经被选中，等待你输入想要的名称。

- 2. 输入名称 Classes，如我在图 6-4 中所做。





![](img/c8314d682c4965b9dbd970a67d5e0ed1_188_0.png)

图 6-3: 创建新文件夹。

![](img/c8314d682c4965b9dbd970a67d5e0ed1_188_1.png)

图 6-4: 新建 Classes 组。

- 3. 选择“文件” > “新建文件”（或按 ⌘+N）以打开“新建文件”对话框。确保 Classes 文件夹仍被选中；Xcode 会将新文件放入所选文件夹中。

- 4. 在对话框最左侧的列中，首先在 OS X 下选择 Cocoa，在右上角窗格中选择 Objective-C 类模板（如我在第 6-5 图中所示），然后单击 Next。您将看到一个要求提供更多信息的新对话框。

![](img/c8314d682c4965b9dbd970a67d5e0ed1_189_0.png)

图 6-5: Cocoa 类模板。

- 5. 在 Class 字段中输入 Budget，并确保下拉菜单中选中了 NSObject（如我在第 6-6 图中所示），然后单击 Next。

![](img/c8314d682c4965b9dbd970a67d5e0ed1_189_1.png)

图 6-6: 创建 Budget 类。

- 6. 选择保存文件的位置（默认位置即可），然后单击 Create。

Xcode 随后会将文件添加到项目中，如您在第 6-7 图左侧窗口中所见（我删除了 Xcode 自动添加到文件开头的注释）。创建文件后，您可以在列表中选中或双击它们以进行编辑。Xcode 还会根据模板包含一些标准代码，例如供您填充的空 #import 和 #implementation 指令，以及 #import <Foundation/Foundation.h>。

此时，我发现双击 main.m 以在新窗口中打开它很有用，如第 6-7 图右侧窗口所示。

此时，您已拥有所需的文件，可将 Budget 接口（放入 Budget.h）和实现（放入 Budget.m）分开，如第 6-7 图所示。

- 7. 在 main.m 中选择接口代码，如第 6-7 图所示。

- 8. 确保 Editor 视图中显示了 Budget.h，如您在第 6-7 图中所见，并选择除 #import <Foundation/Foundation.h> 之外的所有内容，如图所示。

- 9. 从 main.m 剪切接口（别担心，如果不奏效，随时可以撤销），并将其粘贴到 Budget.h 文件中，如第 6-8 图所示。

![](img/c8314d682c4965b9dbd970a67d5e0ed1_190_0.png)

- 10. 在 main.m 中选择实现代码，如我在第 6-9 图中所示。

- 11. 在项目导航器窗格中选择 Budget.m，以便在 Editor 视图中看到它，如我在第 6-9 图中所示，并选择除 #import "Budget.h" 之外的所有内容，如我在第 6-9 图中所示。

![](img/c8314d682c4965b9dbd970a67d5e0ed1_191_0.png)

图 6-8: 剪切并粘贴。

- 12. 从 Budget.m 文件中剪切实现代码，并将其粘贴到 Budget.m 文件中。

- 13. 向 main.m 文件添加一行代码，如第 6-10 图所示：

```
#import "Budget.h"
```

这会导入该类的头文件，从而使 main 可以访问相关的类和方法。这是标准做法，您在创建的几乎每个项目中都会这样做。编译器需要知道您从 main（或任何其他类）引用的任何类的接口包含什么。因此，为了让编译器满意，您需要添加 #import "Budget.h" 语句。尝试将其注释掉，看看编译器会如何响应。

![](img/c8314d682c4965b9dbd970a67d5e0ed1_191_1.png)

图 6-9: 准备剪切并粘贴。

![](img/c8314d682c4965b9dbd970a67d5e0ed1_192_0.png)

- 14. 单击项目窗口工具栏上的 Run 按钮来构建并运行应用程序。

您应该能获得成功的构建，如我在第 6-11 图中所示。

如果您查看文本编辑器跳转栏（位于 Editor 视图顶部），可以看到栏左侧有一对指向左和右的三角形。在这些三角形右侧，您应该能看到几个项目，在第 6-11 图中，它们依次是 Budget Object、Classes，然后是 Budget.m。如果您单击 Budget.m，将看到一个弹出式菜单，允许您选择在 Editor 视图中显示 Budget.m 或 Budget.h。您可以在头文件（即接口文件）和实现文件之间快速切换，反之亦然。单击 Show the Assistant Editor 按钮会将 Editor 视图分割，使头文件和实现文件并排显示。这样，您可以同时查看接口文件和实现文件，甚至可以查看同一类或不同类中两个不同方法的代码。如果您对某个按钮的功能有疑问，只需将鼠标指针悬停在按钮上方，即会显示提示说明。

您可以在第 6 文件夹中的 Example 6B 文件夹的网站上找到完成的项目。

![](img/c8314d682c4965b9dbd970a67d5e0ed1_193_0.png)

图 6-1: 成功！

### 了解命名约定

了解如何命名事物以避免编译器对您大喊大叫是很有帮助的。以下是您需要注意的几个方面：

- 包含 Objective-C 源代码的文件名具有 .m 扩展名。声明类和类别（类别用于扩展类；我在第 16 章中会解释）接口或声明协议（我也在第 16 章中解释）的文件具有头文件典型的 .h 扩展名。
- 类、类别和协议名称通常以大写字母开头；方法和实例变量名称通常以小写字母开头。保存实例的变量名称也通常以小写字母开头。
- 在 Objective-C 中，允许使用相同名称但用途不同的名称：
  - 类可以声明与其他类中方法同名的方法。
  - 类可以声明与其他类中变量同名的实例变量。
  - 实例方法可以与类方法同名。
  - 方法可以与实例变量同名。
  - 方法名称以 _（单个下划线字符）开头的，由 Apple 保留使用。

> 但是，类名称与全局变量和定义的类型处于同一名称空间中。程序不能有与类同名的定义类型。

### 使用 id 和 nil

作为对 C 语言的扩展，Objective-C 添加了您将使用的两个内置类型。

id 是一种通用类型，用于引用任何类型的对象，无论其类是什么——id 被定义为指向对象数据结构的指针。所有对象，无论其实例变量或方法如何，都属于 id 类型。在解释第 16 章中的协议时，您会使用 id。目前，请记住这一点即可。

同样，关键字 nil 被定义为空对象，即值为 0 的 id。您将从第 7 章开始使用它。

id、nil 和 Objective-C 的其他基本类型都定义在头文件 objc/objc.h 中。

![](img/c8314d682c4965b9dbd970a67d5e0ed1_194_0.png)

## 第 7 章

## 到处都是对象

### 本章内容

- 将数字转换为对象
- 使用可变数组
- 在消息中使用数组中的每个对象
- 了解 C 数组

既然您知道如何创建类并向对象发送消息，我希望扩展您对可以用对象做什么的想法。在第 6 章中，您创建了对象，然后从 main 向您创建的对象发送消息。您很快就会发现，您的对象也会向其他对象发送消息，以协助它们履行职责。您还会发现，您不必编写程序中需要使用的所有对象。我在第 1 章中提到的框架为您提供了许多对象。因此，您不仅会创建自己的对象，还会使用 Cocoa Foundation 类中的对象，这些类提供了您需要的一些“实用”功能。

在本章中，我将向您介绍其中两个对象。第一个是 NSNumber，它是 Foundation 框架中约一百个类之一。我在第 4 章中解释的所有数据类型——有符号或无符号 char、short int、int、long int、long long int、float、double 和 BOOL——都可以使用 NSNumber 类来表示。

第二个是 NSMutableArray。数组是您将用来管理对象列表的工具。目前，您需要管理的对象不多，但随着应用程序的开发，您将开始发现它们有多有用。在本章中，我将向您展示如何获取您创建的 NSNumber 对象，并使用 NSMutableArray 来管理它们。





## 将数字替换为对象

当你深入了解面向对象编程和 Cocoa 框架时，你会发现几乎所有你要处理的东西都将是对象。其中许多对象是你理应期望是对象的东西，例如窗口和控件等等，但有些可能会让你感到惊讶。

NSNumber 就是一个显著的例子，它使你能够将内置的数值数据类型表示为对象。

虽然框架设计者认为使用 NSNumber 之类的对象很重要的一些原因，是基于超出本书范围的技术计算机科学问题，但其他原因则非常实际。一个实际原因是，NSMutableArray 对象只能保存其他对象的列表，因此要在数组中存储整数，你需要为每个整数创建一个 NSNumber。你将在本章后面介绍数组时发现这一点，并在第 15 章中我解释属性列表和数据存储时再次遇到。

到目前为止，你一直使用 double 类型的变量来表示一笔交易——即当你发送 spendDollars: 消息时，你要转换成外币的美元金额：

```
double numberEuros = 100;
double numberPounds = 100;
```

在 spendDollars: 方法中，你使用 dollars 参数，它也是 double 类型：

```
- (void) spendDollars: (double) dollars {
    budget -= dollars;
    NSLog(@"Converting %.2f US dollars into foreign currency leaves %.2f", dollars, budget);
}
```

首先，我向你展示如何在 spendDollars: 方法中使用 NSNumber 对象而不是 double 作为参数。正如我所说，NSNumber 对象使你能够从你在第 4 章中使用的基本数字类型（int、long、float、double 等等）创建对象。

我只对 spendDollars: 消息及其参数这样做。这实际上只是将该程序发展为使用第 11 章中讨论的完整事务对象的一个中间步骤。

![](img/c8314d682c4965b9dbd970a67d5e0ed1_197_0.png)

你首先创建一个 NSNumber 对象。

在第 5 章中，你通过向其发送 new 消息来创建 Budget 对象，如下所示：

```
Budget *europeBudget = [Budget new];
```

如前所述，new 消息实际上做两件事。首先，它为你的对象分配内存，然后调用默认的 init 方法，将所有内容初始化为 0。虽然这对你的 Budget 对象有效，但对 NSNumber 对象无效，因为你希望用一个值来初始化 NSNumber 对象。

要从值创建 NSNumber 对象，你只需创建如下代码：

```
NSNumber *europeDollarTransaction = @100.00;
```

@ 是发送给 Objective-C 编译器的信号，指示它完成创建 NSNumber 对象并将其初始化为 100.00 的 double 值所需的所有工作。

4.4 之前版本的 Xcode 要求你编写涉及向 NSNumber 对象发送消息的代码。你可能仍然在旧代码中看到以下示例：

```
NSNumber *europeDollarTransaction = [[NSNumber alloc] initWithDouble:100.00];
```

你可以从 Objective-C 支持的所有原始数据类型创建 NSNumber 对象，正如我在第 4 章中向你展示的那样。例如，你可以按如下方式创建 NSNumber 对象：

```
NSNumber *anInt = @65;
NSNumber *aChar = @'A';
NSNumber *aBOOL = @YES;
```

除了使用已知的初始值创建 NSNumber 之外，你还可以从一个在程序运行时才知道其值的变量中创建一个。例如，如果用户提供一组值——例如他们在欧洲度假期间所有购买的金额——并且你希望将每个值作为单独的 NSNumber 创建，你可以按如下方式创建一个函数来完成该任务：

```
NSNumber* createNSNumberFromDouble( double aDouble )
{
    NSNumber* aNumber = @(aDouble);
    return (aNumber);
}
```

![](img/c8314d682c4965b9dbd970a67d5e0ed1_198_0.png)

虽然你通过用某种类型初始化来创建 NSNumber 对象，但 NSNumber 的一部分强大之处在于，它初始化时使用的类型并不限制它。例如，要以 double 形式获取数值（你将需要在 spendDollars: 方法中使用），你可以向 NSNumber 对象发送消息

```
[dollars doubleValue]
```

但 NSNumber 还可以将其值转换为几乎任何内置类型，例如 char、int、BOOL，甚至 NSString（为了刷新你的记忆，这就是你一直在 NSLog 语句中用于在调试器控制台上显示内容的东西）。

你也可以使用一种称为工厂方法的东西来创建 NSNumber：

```
NSNumber *euroDollarTransaction = [NSNumber numberWithDouble:100.00];
```

这使你能够跳过 new 和 init 消息，让类为你完成。

![](img/c8314d682c4965b9dbd970a67d5e0ed1_199_0.png)

## 再次查看文档

我不可能和你一起逐一介绍每个类的所有可能性，这就是为什么在第 2 章中我向你展示如何访问文档。到目前为止，你并没有大量使用文档，因为你所做的事情不涉及文档中查找到的 Cocoa 类。但这一切都已改变，现在是回顾如何访问你将使用的各个类的文档的好时机。

在图 7-1 中，我在 Organizer - Documentation 窗口的搜索字段中输入了 NSNumber。

这会在 Organizer - Documentation 窗口中显示 NSNumber 类参考。我单击了文档导航栏上最右侧的按钮，以显示从相当多种类型的输入创建 NSNumber 的许多方法。你可以看到通往 NSNumber 方法名称的分层菜单，如图 7-2 所示。

例如：

```
initWithChar: (char) value;
initWithInt: (int) value;
initWithFloat: (float) value;
initWithBool: (BOOL) value;
```

![](img/c8314d682c4965b9dbd970a67d5e0ed1_200_0.png)

图 7-1：访问文档。

![](img/c8314d682c4965b9dbd970a67d5e0ed1_200_1.png)

图 7-2：NSNumber 方法。

当你对使用 Objective-C 编码和使用框架对象变得更加熟悉时，你会发现自己正在探索 API，只是为了看看一个类还能做什么。

## 将 NSNumber 用作参数

虽然我不会让你进行任何编码，但我会介绍如何在 spendDollars: 方法中使用 NSNumber 对象而不是 double 作为参数，因为这确实说明了使用 NSNumber 对象的一些重要事项。要将 double 替换为 NSNumber，你需要执行以下操作：

- 1. 修改 Budget 类中的 spendDollars: 方法，使其接受 NSNumber 对象作为参数，而不是目前的 double。
- 2. 修改 main 以创建 NSNumber 对象，并向 Budget 对象发送新的改进后的 spendDollars: 消息（该消息的参数是 NSNumber）。

## 修改 Budget

要修改 Budget 类，你需要做几件事。

首先，你必须用一个接受 NSNumber 作为参数的新方法声明替换头文件中的方法声明：

```
//- (void) spendDollars: (double) dollars;
//- (void) spendDollars: (double) dollars;
//- (void) spendDollars: (NSNumber*) dollars;
```

当然，你还必须更改方法实现：

```
//(void) spendDollars: (double) dollars _
// budget -= dollars;
// NSLog(@"Converting %.2f US dollars into foreign currency leaves %.2f", dollars, budget );
//}
- (void) spendDollars: (NSNumber*) dollars {
    budget -= [dollars doubleValue];
    NSLog(@"Converting %.2f US dollars into foreign currency leaves %.2f",
            [dollars doubleValue], budget);
}
```

你删除了 spendDollars: 的先前实现，并用一个将 NSNumber 作为参数的实现替换了它。但是现在，你不再像以前那样简单地从 budget 中减去 dollars 金额

```
budget -= dollars;
```

而是向 NSNumber 对象发送 doubleValue 消息以获取其 double 值：

```
budget -= [dollars doubleValue];
```

你还以同样的方式更改了 NSLog 语句，向 NSNumber 对象发送 doubleValue 消息以获取作为 double 返回的值：

```
NSLog(@"Converting %.2f US dollars into foreign currency leaves %.2f", [dollars doubleValue], budget);
```

在学习示例的过程中，思考一下你为什么要删除某些代码，以及你添加的代码有什么作用。

![](img/c8314d682c4965b9dbd970a67d5e0ed1_202_0.png)

## 修改 main

要实现新的 spendDollars: 方法，你需要对 main 进行一些更改。你首先删除之前用于表示美元交易的变量 numberDollarsInEuroland。你用一个 NSNumber 对象替换它，该对象是通过使用 alloc 和 init 创建的，并使用与你刚刚删除的变量相同的金额进行初始化：

```
//double numberDollarsInEuroland = 100;
NSNumber *europeDollarTransaction = @100.00;
```

然后你删除旧的 spendDollars: 消息，并用使用 NSNumber 参数的新消息替换它：

```
//[europeBudget spendDollars:numberDollarsInEuroland];
[europeBudget spendDollars:europeDollarTransaction];
```

## 利用数组对象

虽然将数字用作对象是使用对象的一个有趣练习（即用 NSNumber 替换 double），但它实际上并没有给你带来任何好处。但是，NSNumber 对象的类似用法在你开发程序时可以帮助你。




当你检查迄今开发的程序时，你会意识到，随着添加越来越多的事务，代码将变得有些难以管理。

目前，每创建一个事务，我都必须编写一条 spendDollars: 语句。例如，对于我在欧洲花费美元的每个事务，我需要

```
[europeBudget spendDollars:numberDollarsInEuroland];
```

例如，如果我想处理 50 个事务，我最终会得到

```
[europeBudget spendDollars:numberDollarsInEuroland1];
...
[europeBudget spendDollars:numberDollarsInEuroland50];
```

这可不是一幅好看的图景。

当然，这并非本应用独有的问题。在大多数应用中，你会发现需要一种能够处理大量对象的方式。

通常你甚至可能不知道会有多少个事务。例如，事务可能来自数据库或之前存储的指令列表，或者用户操作会决定事务的数量——比如用户添加通讯录条目，或在事务发生时输入事务（宾果！）。

但即使你知道会有多少个事务，一长串消息也会让你的程序过于混乱、容易出错且难以扩展。

由于这是一个常见问题，你有一种广泛可用的解决方案——容器类。

## 容器类

在面向对象编程中，容器类是能够存储其他对象的类。在 Cocoa 中，有几种可用，我将介绍两种最广泛使用的。一种是字典，我在第 15 章中介绍，另一种是数组，你将在本章中使用。你还将在第 9 章及以后继续使用这个数组，很快（或者至少到本书结束时），使用数组将变得驾轻就熟。

在 Cocoa 中，有两种数组可供你使用。第一种是 NSMutableArray，它使你可以根据需要向数组中添加对象——也就是说，随着添加更多对象，分配给类的内存量会动态调整。NSMutableArray 还使你可以删除或重新排列它包含的对象。

![](img/c8314d682c4965b9dbd970a67d5e0ed1_204_0.png)

当然，你并不是真的在数组中存储对象，这就像你在创建 europeDollarTransaction 变量时存储 NSNumber 对象一样：

```
NSNumber *europeDollarTransaction = @100.00;
```

在这两种情况下，你存储的都是对象的指针。

第二种数组是 NSArray，它使你可以存储在初始化数组时指定的固定数量的对象。由于在这种情况下你需要 NSMutableArray 的动态特性，我从那里开始讲解。我将在本章后面解释 NSArray，而你实际上会在第 15 章中使用 NSArray。

NSMutableArray 数组（从现在开始，当我的话同时适用于 NSArray 和 NSMutableArray 时，我就称它们为数组）是可以包含任何类型对象的有序集合。集合不必由相同的对象组成。因此，你可以包含若干 Budget 对象，或者混入 Xyz 对象，但它们必须是对象。向你介绍 NSNumbers 的原因之一，除了展示对象如何使用其他对象之外，就是当你将事务转换为 NSNumbers 时，你就可以将它们存储在数组中了。

![](img/c8314d682c4965b9dbd970a67d5e0ed1_204_1.png)

如我所说，数组只能存储对象。但有时，例如，你可能想在可变数组中放置一个占位符，稍后用“真实”对象替换它。你可以使用 NSNull 对象来充当这个占位符。

消除所有这些 spendDollars: 消息的第一步是，创建一个包含我在 spendDollars: 消息中使用的 NSNumber 对象的 NSMutableArray：

```
NSMutableArray *europeTransactions = [[NSMutableArray alloc] initWithCapacity:1];
```

这会分配并初始化可变数组。创建可变数组时，你需要估计最大大小，这有助于优化。这只是一种形式，你在这里填写的内容不会限制最终大小。我使用 1 来演示这一点；尽管我指定了 1，但我实际上可以向数组中添加两个元素（或更多）。

为了简化问题，暂时我只为欧洲的 spendDollars: 事务创建一个数组。你将在第 9 章中了解原因。

创建可变数组后，我可以开始向其中添加对象：

```
`[europeTransactions addObject:europeDollarTransaction];`
```

从技术上讲（计算机科学角度），使集合成为数组的是通过索引访问其元素，并且该索引可以在运行时确定。你通过向数组发送 objectAtIndex: 消息来获取数组中的单个元素，该消息返回你请求的数组元素。例如

```
`[europeBudget spendDollars: [europeTransactions objectAtIndex:0]];`
```

它将 europeTransactions 数组中的第一个元素（记住第一个元素是 0）作为 NSNumber 返回，并将其传递给 spendDollars: 方法。

在你的程序中，你将使用的索引是数组中的相对位置，从 0 开始。

取决于你对数组做什么或如何使用它（数组非常有用），objectAtIndex: 是你使用的主要数组方法之一（尽管你不会在本章中使用它——你很快就会明白原因）。

你将使用的另一个方法是 count，它返回数组中的元素数量。

数组还有其他一些你可能会发现有用的方法，例如对数组排序、比较两个数组，以及创建一个包含现有数组中对象的新数组。此外，可变数组具有在特定索引处插入对象、替换对象和删除对象等方法。

但你可以用数组做的最强大的事情之一，是将数组中的每个元素作为消息的参数——这意味着你不必为每个事务编写一条 spendDollars: 消息。你甚至可以向数组中的所有对象发送消息，当你在第 10 章发现可以用它做什么时，这会让你大吃一惊。

## 小心翼翼地遍历数组

Objective-C 2.0 提供了一种语言特性，使你能够枚举集合的内容。这称为快速枚举，它随 Objective-C 2.0 版本在 Mac OS X 10.5（Leopard）中推出。如我所述，本书基于 Mac OS X 10.7 以及 iPhone 上的 iOS 5.0。（如果你需要为 OS X 10.4 编程，则需要使用 NSEnumerator，我将其作为练习留给你。）快速枚举使用 `for in` 特性（`for` 循环的一种变体，我在第 9 章中解释）。

枚举实际上所做的是依次遍历数组，从第一个元素开始，并返回每个元素供你“做点什么”。在这种情况下，你想要“做点什么”的事，就是将该元素用作 `spendDollars:` 消息的参数。

例如，这段代码遍历数组，并使用数组中的每个元素（一个 `NSNumber`“事务”）发送 `spendDollars:` 消息，从而消除了为每个事务发送的每条 `spendDollars:` 消息语句编写单独代码行的需要。

```
for (NSNumber *aTransaction in europeTransactions) {
[europeBudget spendDollars: aTransaction];
}
```

其工作原理如下：

- 1. 获取数组（在 `europeTransactions` 中）中的每个条目（`for`），并将其复制到你声明的变量（`NSNumber * aTransaction`）中。
- 2. 将其用作 `spendDollars:` 消息（`europeBudget spendDollars: aTransaction`）的参数。
- 3. 继续，直到数组中没有条目为止。

标识符 `aTransaction` 可以是你选择的任何名称。`NSNumber` 是数组中对象的类型（也可以是 `id`，但我这里不深入探讨）。

你可能还注意到，`[europeBudget spendDollars: aTransaction]` 用花括号括起来。花括号表示一个代码块。（代码块在第 4 章中描述。）

更正式地说（我为此特意系上领带），你刚才使用的结构称为 `for in`，它的形式如下

```
for ( Type aVariable in expression ) { statements }
```

或

```
Type aVariable:
for ( aVariable in expression ) { statements }
```


你需要填入斜体部分的内容。不过有一个限制——在迭代期间，你不得更改任何元素，这意味着你可以多次遍历数组而无需担心。

for in 循环只是控制语句的一个示例，其余内容我将在第9章中解释。

## 添加可变数组

![](img/c8314d682c4965b9dbd970a67d5e0ed1_207_0.png)

如果你一直跟随我学习，我将扩展你在第6章中所做的内容。如果你想从你上次停止的地方开始使用项目的干净副本，可以使用第7章文件夹中“第7章 Start Here”文件夹里的项目。

你可以通过以下步骤将NSMutableArray添加到你的程序中：

- 1. 在文件列表（项目窗口左侧）中，单击Classes和Budget Object文件夹旁边的三角形以展开它们，如图7-3所示。

![](img/c8314d682c4965b9dbd970a67d5e0ed1_207_1.png)

图7-3 导航到要编辑的文件。

- 2. 在Budget Object文件夹中，单击main.m（如图7-3所示），你将看到该文件已准备好进行编辑。

在此示例中，你仅在main.m文件的main中工作。这就是你导航到要编辑文件的方式。

- 3. 删除粗体、斜体下划线代码，然后添加粗体代码，如清单7-1所示。

## 清单7-1：main.m中的main

```
#import <Foundation/Foundation.h>
#import "Budget.h"

int main (int argc, const char * argv[]) {
    //double numberDollarsInEuroland = 100;
    double numberEuros = 100;
    double numberDollarsInPoundland = 100;
    double numberPounds = 100;

    NSNumber *euroDollarTransaction = @100.00;
    NSNumber *euroDollarTransaction2 = @200.00;

    NSMutableArray *euroTransactions = [
        [NSMutableArray alloc] initWithCapacity:1];
    [euroTransactions addObject:euroDollarTransaction];
    [euroTransactions addObject:euroDollarTransaction2];

    Budget *euroBudget = [Budget new];
    [euroBudget createBudget:1000.00
        withExchangeRate:1.2500];

    //[euroBudget spendForeignCurrency:numberDollarsInEuroland];
    for (NSNumber *transaction in euroTransactions) {
        [euroBudget spendDollars: aTransaction];
    }
    [euroBudget chargeForeignCurrency:numberEuros];

    Budget *englandBudget = [Budget new];
    [englandBudget createBudget:2000.00
        withExchangeRate:1.5000];
    [englandBudget spendForeignCurrency:numberDollarsInPoundland];
    [englandBudget chargeForeignCurrency:numberPounds];

    return 0;
}
```

- 4. 单击项目窗口工具栏上的运行按钮以构建并运行应用程序。

调试器控制台中的输出应如下所示：

```
Converting 100.00 US dollars into foreign currency
leaves $900.00
Converting 200.00 US dollars into foreign currency
leaves $700.00
Charging 100.00 US dollars into foreign currency leaves $575.00
Converting 100.00 US dollars into foreign currency
leaves $1900.00
Charging 100.00 in foreign currency leaves $1750.00
```

让我解释一下你在这里所做的。首先，你添加了

```
NSMutableArray *europeTransactions = [[NSMutableArray
alloc] initWithCapacity:1];
```

这为你分配并初始化了可变数组。如我所说，当你创建可变数组时，必须估计最大大小，这有助于优化。这只是一种形式，你在这里放入的内容不会限制最终大小。

为了使其（稍微）更有趣，你创建了两个NSNumber对象

```
NSNumber *europeDollarTransaction = @100.00;
NSNumber *europeDollarTransaction2 = @200.00;
```

并将两者都添加到数组中

```
[europeTransactions addObject:europeDollarTransaction];
[europeTransactions addObject:europeDollarTransaction2];
```

接下来你应该注意到，你删除了

```
[europeBudget spendDollars:numberDollarsInEuroland];
```

相反，你将遍历数组并为每个对象发送spendDollars:消息：

```
for (NSNumber *aTransaction in europeTransactions) {
    [europeBudget spendDollars:aTransaction];
}
```

如我所解释，这会获取数组（in europeTransactions）中的每个条目（for），并将其复制到你声明的变量（NSNumber * aTransaction）中。然后你将值作为NSNumber（aTransaction）获取，并将其作为spendDollars:消息的参数使用，直到数组中没有条目为止。（aTransaction可以是你选择的任何名称。）NSNumber是数组中对象的类型（或者可以是id）。

你可以在第7章文件夹中“第7章示例”文件夹的网站上找到完成的项目。

你在这里所取得的成就是，无论你为欧洲创建多少笔现金交易，只需要一个spendDollars:消息。虽然这已经不错，但你还没见识过厉害的呢。在第10章中，我将向你展示如何扩展，以便你只需要一个spend消息来处理每笔交易（包括现金交易、刷卡交易以及你能想到的任何其他交易），适用于你访问的所有国家。

如你可能已经注意到，我还没有完全摆脱困境。我仍然要为添加到数组中的每个NSNumber对象声明一个变量。虽然当你在第17章和第18章中添加用户界面时，这将消失，但这仍然很烦人。我将在第9章中向你展示如何消除所有这些变量声明。

## 使用固定数组

实际上，NSMutableArray是NSArray的子类（我将在第10章中解释），NSArray管理一个静态数组——创建后，你不能向其中添加对象或从中删除对象。例如，如果你创建一个包含单个NSNumber的数组来表示一笔交易，之后就无法再添加另一个表示另一笔交易的NSNumber对象。虽然允许单笔交易对你的预算可能有好处，但这并不灵活。

NSArray以牺牲灵活性为代价提供了更少的开销。因此，如果你不需要添加和删除对象，NSArray是首选。我将在第15章中向你展示何时这样做合理，以及如何使用NSArray。如果你想使用NSArray（我建议你自己尝试），你必须在创建时使用你想要的对象对其进行初始化。

因此，与其

```
NSMutableArray *europeTransactions =
[[NSMutableArray alloc] initWithCapacity:1];
[europeTransactions addObject:europeDollarTransaction];
```

你执行以下操作：

```
NSArray *europeTransactions =
    [[NSArray alloc] initWithObjects:
     europeDollarTransaction, nil];
```

尽管我只向固定数组添加了一个对象，但initWithObjects:允许你用任意数量的对象初始化数组，用逗号分隔它们，并用nil终止列表，如你所见。

或者，你可以按以下方式创建并初始化NSArray：

```
NSArray *europeTransactions = @[
    europeDollarTransaction ];
```

你可以使用for in循环访问NSArray中的每个元素。除此之外，你还可以使用以下代码访问特定元素：

```
NSNumber * aTransaction = europeTransactions[0];
```

## 使用C数组

数组也是C语言的一部分。虽然大多数时候你会使用数组对象，但你也会发现C数组的用途，更不用说在Apple文档和代码示例中看到它们的使用了。

C中的数组存储元素，就像NSArray一样（尽管它们必须是相同类型），你也可以将它们视为有序列表。

这意味着，例如，你可以在数组中存储五个int类型的值，而无需声明五个不同的变量，每个变量都有不同的标识符。

要声明数组，请使用

```
double europeTransactionsArray [2];
```

现在你有一个足够容纳两个double的数组，实际上与你之前创建的NSMutableArray类似；但这个数组的大小是固定的，就像NSArray一样。它实际上就像拥有一组相同的变量类型，一个接一个地排列。

要访问数组的特定元素，请使用

```
europeTransactionsArray[0] = 100.00;
```





这将 100.00 放入数组的第一个元素中（同样，元素 1 位于索引 0）。

你也可以在创建数组时对其进行初始化。例如

```
double europeTransactionsArray [2] = {100.00, 200.00};
```

这将创建一个包含两个元素的 double 数组。你可以像访问普通变量一样访问数组中的元素，方法如下：

```
transaction1 = europeTransactionsArray[0];
```

### 扩展到多维数组

数组的一个有用特性是多维数组。例如

```
int twoDArray[3][3] = {{1,2,3}, {4,5,6}, {7,8,9}};
```

这将声明并初始化一个具有两个维度的数组，类似于井字棋棋盘。你可以创建三维数组，甚至更多维。

虽然不存在多维数组对象，但在 Objective C 中，你可以拥有一个数组的数组来实现同样的效果。数组的数组在 Mac OS X 和 iOS 编程中被广泛使用，你可以在各自的开发者中心网站的某些示例中找到它们的使用。

以下代码展示了 C 中的二维数组，以及在 Objective-C 中模拟该二维数组的方法。不鼓掌——我让你自己去弄明白：

```
int main() {
    int twoDArray[3][3] = {{1,2,3}, {4,5,6}, {7,8,9}};
    NSLog (@"twoDArray[2][2] is %i", twoDArray[2][2]);

    NSArray *array1 = @[ @1, @2, @3 ];
    NSArray *array2 = @[ @4, @5, @6 ];
    NSArray *array3 = @[ @7, @8, @9 ];

    NSArray *arrayOfArrays = @[ array1, array2, array3 ];
    NSLog (@"NSArray of NSArrays equivalent is %i", [[[arrayOfArrays objectAtIndex:2] objectAtIndex:2] intValue]);
}
```

结果是

```
twoDArray[2][2] is 9
NSArray of NSArrays equivalent is 9
```

### 关于 main 函数的收尾

在 C 中，数组可以作为参数传递。要接受数组作为参数，在声明函数时你只需要做一件事：使用其标识符和一对空方括号 [] 来指定其参数是一个数组。例如，函数

```
void someFunction (int arg[])
```

接受一个 int 数组作为参数。

既然你已经了解了数组，我终于可以解释 main 函数中的参数列表了：

```
int main (int argc, const char * argv[]) {
```

变量 argc 的名称代表参数计数（argument count），包含传递给程序的参数数量。变量 argv 的名称代表参数向量（argument vector），是一个字符串的一维数组；这就是 C 中 char* 的含义（但由于你不会使用它们，我不会在本书中进一步深入 C 字符串）。

这终于（而且幸运的是）结束了关于 main 的章节。

## 第 8 章

## 使用调试器

### 本章内容

- 了解事物可能出错的方式
- 使用 Xcode 的调试器
- 使用调试器查找和修复逻辑错误

既然事情变得有点有趣，错误也会随之变得有趣。

直面现实吧。你总会遇到错误。无论你多么出色、拥有多少经验、多么小心，甚至多么聪明，它们都是编程生活中的事实。

你将遇到三种错误。每种都有独特的个性和相关的查找与修正技巧。以下是你将遇到的三种类型列表：

- 语法错误
- 运行时错误
- 逻辑错误

最后两种类型，即运行时错误和逻辑错误，通常被称为“bug”。

### 识别常见嫌疑人

虽然本章没有练习，但如果你愿意，可以使用网站第 8 章文件夹中第 8 章 Start Here 文件夹里的项目跟随我一起操作。或者，你可以使用第 7 章末尾使用的项目。

### 捕获语法错误

正如我在本书前面提到的，编译器会获取你的源代码并将其转换为计算机能理解的内容。为了使该过程顺利进行，你提供给编译器的源代码必须是它能理解的内容。我在第 4 章中介绍并将继续介绍的所有操作和框架功能都必须以某种方式编写，编译器期望你遵循这些规则（语法）。当你不遵循时，它会明显地“生气”——所以当你输入的内容不是你期望的，而是某些微妙的东西时，编译器突然就不知道你在说什么，并生成一个语法错误。在图 8-1 中，你可以看到当我意外删除第 13 行 int main(int argc, const char * argv[]) 后的开头 { 时会发生什么——如果你亲自尝试，显示更新可能需要一两秒钟。

![](img/c8314d682c4965b9dbd970a67d5e0ed1_215_0.png)

图 8-1：语法错误。

通常在第一个语法错误之后忽略后续错误更好，因为它们可能是（而且经常是）第一个错误的后果。你可以在图 8-1 中看到这一点。在这种情况下，由于第一个错误，编译器不期望诸如 [NSNumber alloc] 这样的代码执行语句，因此你会得到后续的语法错误。

如果你在导航器选择栏上点击“显示问题导航器”，你将在图 8-2 的导航器区域中看到编译结果（选择 Product>Build 以告诉 Xcode 尝试构建容易出错的项目）。如果你在问题导航器窗格中点击一个错误，错误消息气泡会动画显示，以便你在编辑器窗格中找到它。此外，双击顶部窗格中的错误消息会打开一个新窗口，并在该窗口中动画显示错误消息。

![](img/c8314d682c4965b9dbd970a67d5e0ed1_216_0.png)

图 8-2：构建结果窗口。

你可能已经注意到，我的编辑器区域现在显示行号了。我通过选择 Xcode>Preferences（如同在第 2 章中所做的那样），在工具栏上选择文本编辑，然后选择显示行号复选框来实现这一点。

幸运的是，语法错误是最明显的错误——当你有一个语法错误时，你的程序在修复错误之前既不会编译，也不会运行。许多语法错误是由于我刚才提到的那种拼写错误造成的。其他错误发生在你尝试向消息或函数传递错误参数类型时。你可以在图 8-3 中看到一个示例，当我尝试在第 31 行向 createBudget:withExchangeRate: 方法传递字符串而不是 double 时。

![](img/c8314d682c4965b9dbd970a67d5e0ed1_217_0.png)

图 8-3：错误的参数类型。

### 使用实时问题和快速修复

Xcode 自带内置功能，帮助你在代码中查找和修复此类错误。*实时问题* 是 Apple LLVM 编译器的一部分，它会在后台持续评估你的代码，并提醒你编码错误。在该功能出现之前，你必须先构建应用，相信我，这种新方式能节省大量时间和精力。

不仅如此，*实时问题* 乐于指出你的错误，*快速修复* 还会（在可能的情况下）主动提供修复问题的建议。点击错误会显示可用的快速修复，例如将赋值更正为比较、修复拼写错误的符号或添加缺失的分号。只需一个键盘快捷键，你就可以立即修复错误并继续编码。快速修复会在错误位置用红色下划线或插入符号标记语法错误，并在行号左侧的间距（gutter）中显示一个符号。

例如，在图 8-4 中，`NSString *englishDollarTransaction = @100.00` 语句后缺少分号。（注意 Activity 查看器中的错误指示器——带有感叹号的红色圆圈，这是显示状态消息、构建进度和错误的首选位置）。按 Return 键会自动修复此问题。这是一个非常有用的功能，能显著缩短你的调试时间（尤其是当你实际使用它时）。

![](img/c8314d682c4965b9dbd970a67d5e0ed1_218_0.png)

### 运行时错误导致崩溃

运行时错误会导致程序停止执行——这通常被称为“崩溃”。你可能很熟悉这种情况发生在你正在使用的程序上，这非常令人恼火。但当它发生在你自己编写的程序上时，情况略有不同。你可以在图 8-5 的第 36 行看到 Foundation 命令行工具的结果，尽管当你在 Mac 上作为应用程序运行，或在 iPhone 模拟器或 iOS 设备本身上运行时，你会收到其他类型的消息。别担心，虽然消息可能不会告诉你原因，但它是运行时错误这一事实通常很明显。

运行时错误可以以各种方式产生。然而，你可以排除一种方式：至少它不是语法错误（尽管它可能是你忽略的警告）。你可能遇到了意想不到的数据（例如除以零错误），或者你在消息中使用的参数有问题。有时你甚至会为这些错误收到一些构建警告；有时你会被崩溃弄得措手不及。在其他时候，程序可能不会崩溃，而是会“挂起”并变得无法通信。





![](img/c8314d682c4965b9dbd970a67d5e0ed1_219_0.png)

图 8-5：运行时错误。

## 处理逻辑错误

当程序没有按预期运行时，人们往往会把问题归咎于计算机。“计算机给了我错误的答案。”嗯，计算机确实是可责备的家伙；它们做它们被告知要做的事，而且会一丝不苟地去做。如果你告诉计算机去跳崖，它就会去。它会精确地，我是说精确地，做你告诉它的事——一次又一次，一次又一次。当你遇到逻辑错误时，问题不在于计算机没有做你告诉它的事，问题在于它做了。你只是告诉它去做错了事。另一种可能是，你可能忘记告诉它去做某事，例如初始化一个对象。在图 8-6 中，一切看起来都很好——没有任何编译器错误（暂时忽略高亮行）。

问题是输出看起来有点奇怪：

```
Converting 100.00 US dollars into foreign currency
leaves $1100.00
Converting 200.00 US dollars into foreign currency
leaves $1300.00
Charging 100.00 in foreign currency leaves $1175.00
Converting 100.00 US dollars into foreign currency
leaves $2100.00
Charging 100.00 in foreign currency leaves $1950.00
```

![](img/c8314d682c4965b9dbd970a67d5e0ed1_220_0.png)

图 8-6：我的印钞机。

想想看。我一开始有 1,000 美元的欧洲预算，当我将 100 美元（美元）转换为外币时，我还剩下 1,100 美元。虽然如果你能做到这点，这倒是个不错的把戏，但我怀疑事情真的是这样。（不知怎的，我不认为我发明了一台永续增加余额的机器。）

查看计算余额的代码（在图 8-5 中高亮，此处为粗体），

```
- (void) spendDollars: (NSNumber*) dollars {
    budget += [dollars doubleValue];
    NSLog(@"Converting %.2f US dollars into foreign currency"
    [self convertDollarsToEuros:dollars];
    NSLog(@"Leaves $%.2f", budget);
}
```

你可以看到，我没有从余额中减去交易金额（-=），而是把它加上了（+=）。我想，这大概是一厢情愿，但无论原因是什么，这里确实是一个逻辑错误。

另一种类型的错误也或多或少属于逻辑错误类别——“拼写错误”。这是当你向对象发送错误的消息，或使用错误的实例变量时，因为名称非常相似，你只是拼错了消息名称或变量。由于名称的相似性，这个错误可能很难发现，因为乍一看代码似乎是“正确”的。

![](img/c8314d682c4965b9dbd970a67d5e0ed1_221_0.png)

这三种错误——语法错误、运行时错误和逻辑错误——都是程序员的噩梦。但要习惯它。就像死亡和税收一样，它们是你永远无法逃避的东西。但你能做的是想办法尽可能快速、高效地处理和解决它们。为此，你会调用 SDK 自带的 Xcode 工具之一——调试器。虽然调试器对语法错误无济于事，但在处理运行时错误时它可是个明星，当你需要追查逻辑错误时，它也是你值得信赖的助手。

## 使用调试器

在图 8-7 中，我故意制造了一个会导致运行时错误的情况。（故意制造运行时错误可能看起来有点奇怪，但这是为了教学目的。）

从高亮代码——第 26 行和第 27 行——可以看出，我将要除以 0。如果我做了类似 /0 的事情，我会得到一个编译器警告（我可以选择为了教学目的忽略它）。在这种情况下，我骗过了编译器（一般来说，试图骗过编译器不是个好主意；它真的为你着想）。所以编译器认为一切正常，但在运行时，处理器正在执行它的指令，结果却导致了你在图 8-8 中看到的意外程序停止。

![](img/c8314d682c4965b9dbd970a67d5e0ed1_221_1.png)

在图 8-8 中，调试控制台显示了一个警告，文本类似于：__NSCFNumber autoreleased with no pool in place. 不要惊慌——这是使用我在第 7 章中介绍的 NSNumber 初始化器，结合使用自动引用计数以及在第 4 章中移除 main 中的一些代码的结果，这些代码涉及 Objective-C 指令 @autoreleasepool。这个警告与内存管理有关，我将在第 13 章中解释。

调试器如何帮助我确定此类运行时错误的来源？下一节将为您详细介绍。

您可以看到，在图 8-8 的 Xcode 编辑器视图中，有问题的指令被高亮显示，并且您会看到一个箭头（在 Xcode 中显示为绿色）指向编辑器视图中的第 27 行，右侧列出了错误 EXC_ARITHMETIC。编辑器视图也发生了变化，Xcode 调试器控件在编辑器视图中可用。每当程序暂停时，我的编辑器窗口会自动显示调试导航器、变量视图、控制台视图和调试器控制栏，如我在第 2 章中所示。崩溃的应用程序绝对是一种暂停，因此 Xcode 在发生这种情况时会显示这些视图。

![](img/c8314d682c4965b9dbd970a67d5e0ed1_222_0.png)

图 8-7：即将除以 0。

启用/禁用断点

发生错误的方法或函数

![](img/c8314d682c4965b9dbd970a67d5e0ed1_222_1.png)

步出方法或函数

步入方法或函数

步过方法或函数

显示/隐藏调试区域

连续执行

图 8-8：除以 0 之后。

变量窗格

调试控制台

我将在本章后面的“使用断点”部分中解释这些控件中的大部分。

如果您对某个东西的作用有任何疑问，只需将鼠标指针放在图标上方，工具提示就会对其进行解释。

在图 8-8 的调试导航器窗格中，您可以看到堆栈——即带您来到当前位置的对象和方法的跟踪。

在这种情况下，您在 main 中，也就是您开始的地方。

堆栈在复杂应用程序中非常有用。它们可以帮助您了解您走过的路径来到当前位置。例如，如果您正在追查逻辑错误，看到对象之间消息的路径会非常有帮助，尤其是当您没有预料到程序会按那个顺序执行时。

再看图 8-8 中的工作区窗口，您可以看到编辑器视图显示源代码，并且还高亮显示了导致问题的指令。在调试区域的左窗格中，您可以看到程序的变量。（我将在本章后面的“使用断点”部分中向您展示这如何有用。）

检查调试区域的左窗格。在那里，您会看到程序变量的列表。我在窗格左上角的下拉菜单中选择了 Local，并单击了 europeanTransactions 和 euroBudget 旁边的披露三角形。这些就是所谓的局部变量。这些是在方法和函数（例如 main）中声明的变量。在下一节中，我还将向您展示一些实例变量。

在调试程序错误时，变量窗格在多种方面很有用：

- ✓ 检查值：因为，在这种情况下，我有一个运行时错误，调试器指出了有问题的指令，并且有问题的指令涉及除以变量 i，不需要火箭科学家也能想到，也许您需要查看该变量的值。在这种情况下，您可以在变量列表中看到该值为 0。在这一点上，我至少已经追查到了问题的直接原因——除以 0。

我说直接原因是因为在某些情况下，虽然不是这里，我可能会想知道它是如何被设置为 0 的。（我在下一节中向您展示如何监视变量的值，在那里我将解释如何设置断点。但目前，只需知道使用断点可以在任何点停止程序的执行，您可以回头查看自己是如何到达那个点的。）





检查对象：你可能遇到的某些逻辑错误，是有些人称之为“功能”，而另一些人称之为Objective-C中的“设计错误”的结果。Objective-C允许你向nil对象发送消息而不会产生运行时错误。

如图8-8所示，你拥有包含对象指针的变量。我点击了europeBudget旁边的披露三角形。你可以看到europeBudget的内容——exchangeRate、budget和exchangeTransaction的值——已初始化并准备就绪。在运行时错误发生前执行的代码已运行，向其发送的消息工作正常。此外，你还可以看到englandBudget的值为0x0。

如果我向englandBudget发送消息，它将消失在虚空中。因此，当事情不如我所愿时，我要检查的事情之一，就是我正在使用的任何对象引用的值是否为0x0。当你看到对象引用的值为0x0时，应该假设该对象尚未分配。

这实际上很容易发生。你可能忘记将创建的对象赋值给变量，或者，如在第17章中所示，你可能忘记在Interface Builder中建立连接。

europeTransactions（即我的事务数组）显示包含两个条目。因为在调试器停止程序之前，向europeTransactions发送了两条addObject:消息，你可以安全地得出结论：这两个元素分别对应我创建的europeDollarTransaction和europeDollarTransaction2对象的值。如果你想更仔细地查看内容，请在“变量”窗格中右键单击europeTransactions，并在弹出菜单中选择“打印‘europeTransactions’的描述”。你应该在“控制台”窗格中看到类似下面的文本：

```
Printing description of europeTransactions:
<__NSArrayM 0x10a614cc0> (
  100,
  200
)
```

那逻辑错误呢？事实上，调试器对此也能提供帮助。

找出某事发生原因的方法之一，是在你走上特定毁灭之路之前，能够看到程序中正在发生的事情（这也能帮助你找出运行时错误）。为此，调试器为你提供设置断点的功能，这将是下一节的主题。

## 使用断点

断点是调试器的一条指令，用于在该指令处暂停执行并等待进一步指令（此处无双关语）。如果你有逻辑错误，断点可以帮助你逐步执行代码（参考前一节“处理逻辑错误”）。通过在程序的各处设置断点，你可以在指令级别上逐步执行程序，以查看它究竟在做什么。你还可以检查程序正在设置和使用的变量，从而确定问题是否就出在这里。

回到图8-6中介绍的逻辑错误，我将在我认为导致问题的方法（spendDollars:）的入口处设置一个断点，以查看是否能找出发生了什么。在图8-9中，我只需在编辑器区域最左侧列中单击即可设置断点——该列包含行号，也称为侧边栏。

![](img/c8314d682c4965b9dbd970a67d5e0ed1_225_0.png)

图8-8：设置断点。

在图8-9中，你可以看到“活动”视图左侧的断点按钮已反转。这表明你至少设置了一个断点。如果你单击该按钮，它会暂时关闭所有断点（如果你认为已修复某个问题，并想看看没有那些烦人断点的情况下程序如何运行）。

当我再次构建并运行程序时（如图8-10的编辑器窗口所示），程序已在我设置的断点处停止执行。

你可以在编辑器区域中看到调试器停止处断点周围的源代码。你还可以在左侧的堆栈窗格中看到，你从main进入了[Budget spendDollars:]。在“变量”窗格中，你可以看到我点击了self变量旁边的披露三角形。self下方是对象的实例变量。（我想提醒你，如在第6章中解释的那样，self是你在每条消息中看到的“隐藏”参数，是指向对象实例变量的指针。）你可以看到exchangeRate为1.25，正如它应该的那样，而budget为1,000，正如你在第一笔交易前所期望的那样。你还可以看到dollars参数，即我创建的NSNumber对象。如果你有任何局部变量，你也会像在图8-8中那样看到它们。

![](img/c8314d682c4965b9dbd970a67d5e0ed1_226_0.png)

图8-10：在断点处停止。

如果我想看看`budget`变量是如何变化的（这是逻辑错误的结果），我可以做两件事。首先，我可以通过单击调试器区域工具栏上的“逐语句”按钮，逐条指令执行程序。我可以在每条指令处不断单击该“逐语句”按钮，直到到达我想要的位置（顺便说一句，这可能是一条漫长而曲折的道路）。

在这种情况下，我执行`budget += [dollars doubleValue];`，然后继续执行下一条指令，如图8-11所示。`budget`已更改为1100，计算机完全按照我指示的做了，即加上而不是减去交易金额。

除了“逐语句”之外，调试器区域还为你提供了其他几种在程序中导航的选项。例如，你可以尝试以下选项之一：

- **逐过程**让你有机会跳过一条指令。
- **逐出**将你带出当前方法。
- **继续**告诉程序继续执行。

![](img/c8314d682c4965b9dbd970a67d5e0ed1_227_0.png)

**图8-11：** 逐语句执行并观察变量变化。

要删除断点，只需将其拖到一侧即可。你也可以右键单击断点，然后从出现的快捷菜单中选择“删除断点”。

如果你的应用在断点处停止，你还有一个选择是重新启动。你只需再次单击“运行”按钮，Xcode会询问你是否确定要终止应用，如图8-12所示。

![](img/c8314d682c4965b9dbd970a67d5e0ed1_228_0.png)

图8-12：停止并重新启动你的应用。

## 使用静态分析器

Xcode具有一个分析功能（静态分析器），用于分析你的代码。

结果会以警告和错误的形式显示，并附有问题所在及问题内容的说明。你还可以看到（潜在）问题的控制流。我说*潜在*是因为静态分析器可能会给出误报。

在图8-13中，我从“产品”菜单中选择“分析”（选择“产品” > “分析”）。

![](img/c8314d682c4965b9dbd970a67d5e0ed1_229_0.png)

结果（如编辑器窗口所示，图8-14）显示代码中的潜在问题，均在第27行（你需要单击窗口右侧的行号才能看到这两个问题）：

- 存储在'i'中的值从未被读取。分析器可以看出，我已为变量i赋予了新值，但之后在代码中从未查看过该值。
- 除以零。分析器知道这是件坏事，并告诉我应该修复此问题。

恭喜——你现在已经掌握了查找和修复代码中似乎总会出现的错误所需的基础知识。你编写的代码越多，看到的bug就越多，从查找和修复错误中获益也就越多。

![](img/c8314d682c4965b9dbd970a67d5e0ed1_230_0.png)

图8-14：静态分析器结果。

## 第9章

使用控制语句和循环

### 本章内容

- 了解控制语句和循环的工作原理
- 知道何时使用——以及何时不使用——switch语句
- 掌握循环语句
- 构建你的应用程序
- 使用跳转语句

在第7章中，我向你介绍了NSMutableArrays，以帮助你管理对象列表。你将看到如何使用对象数组，然后遍历该数组，将每个对象作为参数传递给消息。在第7章中，你只为一种事务类型使用数组，即使用一个国家的预算europeBudget的spendDollars:。如果你想扩展到chargeForeignCurrency:，你需要另一个数组。如果你想进一步扩展到使用englandBudget:，你需要添加两个额外的数组——分别用于spendDollars:和chargeForeignCurrency:消息。

这看起来可能很笨拙，确实如此。为了管理我的对象，我真正想要的是一个可以遍历的单一数组，它包含我将访问的所有国家的所有不同事务类型。

这就是你在本章和下一章中将要做的事情。

在此过程中，我还将完善你对Objective-C中C语言功能的了解——向你展示如何使用循环和控制语句来确定指令的执行顺序。





## 创建事务对象

为了开始构建一个能够管理我访问过的所有国家交易的单一数组，我想先回顾一下当前程序的工作方式。

我先为欧洲创建一笔美元交易

```
NSNumber *europeDollarTransaction = @100.00;
```

然后将其添加到 europeTransactions 数组中。目前，这个数组实际上只能持有美元交易，而且还是欧洲交易，因为当我遍历数组时，我向 europeBudget 对象发送 spendDollars: 消息：

```
for (NSNumber *aTransaction in europeTransactions) {
    [europeBudget spendDollars: aTransaction];
}
```

这种 for-in 语句的编码方式带来两个问题：

- 我需要知道数组中是什么类型的交易，以便向 Budget 对象发送正确的消息。目前，当我遍历数组时，我知道这些是美元交易，并发送 spendDollars: 消息。要使用数组处理信用卡交易，我必须创建一个新数组，然后向 europeBudget 发送 chargeForeignCurrency: 消息，如下所示：

```
for (NSNumber *aTransaction in englandTransactions) {
    [englandBudget spendDollars: aTransaction];
}
```

- 我需要知道应该向哪个 Budget 对象发送消息。当我遍历数组时，因为我知道这些是欧洲的美元交易，我向 europeBudget 对象发送 spendDollars: 消息。要使用数组处理英格兰交易，我必须创建一个新数组，然后向 englandBudget 发送 spendDollars: 消息，如下所示：

```
for (NSNumber *aTransaction in englandTransactions) {
    [englandBudget spendDollars: [aTransaction doubleValue]];
}
```

如你所见，这可能相当麻烦。我需要为每种交易类型和每个国家创建一个数组。每当我决定添加新交易或去另一个国家时，这都需要写一些代码。

未来可不太光明，是吧？这几乎让你想待在家里。

## 管理所有这些对象

这种情况并非独一无二——管理一组相似对象是你在许多应用程序中都需要做的事情。

如你所见，使用面向对象编程语言（如 Objective-C）提供的功能，可以让你在单个数组中管理所有这些对象。为此，你将使用继承来创建不同类型的交易对象（你还没有见过这个，但在下一章会看到），并利用多态性——这是我在第 3 章中提到的创建可扩展程序的方法之一。

但在此之前，我想向你展示一个使用名为 switch 语句（或 switch）的 C 控制语句来解决数组增多问题的临时“方案”。这个方案仍然需要为每个国家创建一个数组，但你可以在同一个数组中存储现金和信用卡交易。

为此，你需要扩展基于 NSNumber 的交易对象，以存储其交易类型（美元或信用卡）。然后，我将向你展示如何在 main 中使用 switch 语句，根据交易类型确定应该向 Budget 发送哪条“消费”消息（spendDollars: 或 chargeForeignCurrency:）以及金额是多少。

## 添加 Transaction 类

我首先让你将当前基于 NSNumber 的交易对象从一个包装器（主要用于将某物转换为对象的对象）更改为具有自己的实例变量和方法的真正的 Transaction 对象。

![](img/c8314d682c4965b9dbd970a67d5e0ed1_234_0.png)

如果你一直跟随我学习，我将在第 7 章的基础上进行扩展。如果你想从你离开的地方开始使用项目的干净副本，可以使用第 9 章文件夹中第 9 章 Start Here 文件夹里网站上的项目。

我让你先向项目中添加一个新文件。（我在第 6 章中详细解释了如何操作。）请按照以下步骤操作：

- 1. 在项目导航器中选择 Classes 文件夹。

这会告诉 Xcode 将新文件放在 Classes 文件夹中。

- 2. 选择 File > New File（或按 ⌘+N）以打开新文件对话框。

- 3. 在对话框的最左侧列中，先在 OS X 下选择 Cocoa；然后在右上角窗格中选择 Objective-C 类模板。单击 Next。你会看到一个要求提供更多信息的新屏幕。

- 4. 在 Class 字段中输入 Transaction，并确保在下拉菜单的 Subclass of 中选择了 NSObject。然后单击 Next。Xcode 会显示通常的文件保存屏幕。默认位置即可。

- 5. 单击 Create。

现在是阅读第 2 章（“了解 Xcode 文本编辑器”部分）的好时机。我解释的许多功能现在对你更有意义，尤其是 Counterpart 按钮，它可以在头文件（或接口文件 .h）和实现文件（.m）之间切换。

我发现此时双击 Transaction.h 在新窗口中打开它很有用。

要添加新的 Transaction 类，你需要做三件事：

- 1. 添加 Transaction 类接口。
- 2. 添加 Transaction 类实现。
- 3. 更新 Budget 类。

### 添加 Transaction 类接口

导航到 Transaction.h 文件，并添加清单 9-1 中显示的粗体代码。（我删除了，并将继续删除 Xcode 在创建 .h 和 .m 文件开头时插入的注释——如果你喜欢，可以随意保留你的注释。）

### 清单 9-1：新的 Transaction 类接口

```
#import <Foundation/Foundation.h>

typedef enum { cash, charge } transactionType;

@interface Transaction : NSObject
{
    transactionType type;
    NSNumber *amount;
}

- (void) createTransaction: (double) theAmount
ofType: (transactionType) atype;
- (NSNumber *) returnAmount;
- (transactionType) returnType;
@end
```

这个 Transaction 类完成了你需要的功能——它同时存储金额和类型。为此，你做了以下事情：

- 1. 为了知道是什么类型的交易，你使用 typedef 创建了一个新类型 TransactionType（我在第 5 章中解释 typedef，如果你对我的操作有些模糊，可以参考该章），以及一个实例变量 type。你将对美元交易使用 cash，对信用卡交易使用 charge：

```
typedef enum { cash, charge } transactionType;
transactionType type;
```

- 2. 你添加了一个实例变量 amount，即交易的值。

- 3. 你声明了三个新方法：

```
- (void) createTransaction: (double) theAmount
ofType: (transactionType) atype;
- (NSNumber *) returnAmount;
- (transactionType) returnType;
```

第一个方法只是用类型和金额初始化对象。（我在第 12 章中详细解释初始化。）第二个和第三个方法分别返回交易的金额和交易类型（cash 或 charge）。如你现在可能知道的，你不应该直接访问对象的实例变量，这两个方法允许 main 获取所需的数据。在第 14 章中，我将向你展示一种让 Objective-C 为你创建此类方法的方法（使用声明属性）。

### 添加 Transaction 类实现

现在你已经创建了类接口，需要实现它。

在 Transaction.m 文件中，添加清单 9-2 中显示的粗体代码。

### 清单 9-2：新的 Transaction 类实现

```
#import "Transaction.h"
@implementation Transaction
- (void) createTransaction: (double) theAmount ofType:
(transactionType) aType{
    type = aType;
    amount = @( theAmount );
}
- (NSNumber *) returnAmount {
    return amount;
}
- (transactionType) returnType {
    return type;
}
@end
```

这实现了我在接口中声明的方法。

现在我已经创建了具有金额并知道交易类型的交易对象，我可以将现金和信用卡交易放在同一个数组中，并使用 switch 语句来确保向 Budget 对象发送正确的消息。

## 使用 switch 语句

switch 语句是一种控制语句。控制语句用于在出现特定条件时确定该做什么。我在第 4 章中介绍了其中一种，即 if 语句。本章稍后，在“飞跃：跳转语句”部分，我将向你介绍其余的 C 语句。虽然这类语句在面向对象编程中可能很有用，但你需要特别小心如何使用它们。

不过目前，你将使用 switch 语句。

我想回顾你将添加的实现 switch 语句的代码：

```
switch ([aTransaction returnType]) {
    case cash:
        [europeBudget spendDollars:
        [aTransaction returnAmount]];
        break;
    case charge:
```


[europeBudget chargeForeignCurrency:
 [aTransaction returnAmount] doubleValue]];
 break;
 default:
 break;
 }

让我来解释一下这是如何工作的。

switch 语句是一种控制语句，允许变量或表达式的值控制程序执行的流程。在这里，你使用的是 transactionType。

如清单 9-2 所示，对于 transactionType cash（记住，你在清单 9-1 的 typedef 中声明了 transactionType 及其可取值），你将 spendDollars: 消息发送给 europeBudget 对象，参数是 returnAmount 方法返回给你的金额。

同样，对于 transactionType charge，你将 chargeForeignCurrency: 消息发送给 europeBudget 对象。

switch 语句的一般形式如下：

```
switch (expression) {
 case constant1:
 Statement(s) to execute for case 1;
 break;
 case constant2:
 Statement(s) to execute for case 2;
 break;
 .
 .
 .
 default:
 Default statement(s);
 }
```

执行顺序如下：

- 1. 求值 expression。
- 2. 如果 expression 等于 constant1：
  - a. 执行 case 1 的语句，直到遇到 break 语句。
  - b. 执行 break 语句，导致跳转到 switch 结构的末尾。
- 3. 如果 expression 不等于 constant1，则检查 expression 是否等于 constant2。如果是：
  - a. 执行 case 2 的语句，直到遇到 break 语句。
  - b. 执行 break 语句，导致跳转到 switch 结构的末尾。
- 4. 如果 expression 与任何常量都不匹配（你可以包含想要检查的值对应数量的 case 标签），程序将执行默认语句（如果存在 default，这是可选的）。

在这里，switch 语句使用的表达式是由 returnType 方法返回的 transactionType（用于“执行 switch”的常量）。transactionType 是你在 Transaction.h（清单 9-1）中定义的枚举：

```
typedef enum {cash, charge} transactionType;
```

如果返回的事务类型是 cash，switch 语句将执行 cash case 下的指令：

```
case cash:
    [europeBudget spendDollars: [aTransaction returnAmount]];
    break;
```

break 语句导致执行转移到 switch 结构的末尾。但由于 switch 语句位于数组枚举器块中

```
for (Transaction * aTransaction in transactions) {
```

数组中会获取下一个 Transaction 对象，并再次执行 switch 语句。此过程持续进行，直到 transactions 数组中的所有 Transaction 对象都被处理完毕。

如你所见，switch 语句使用标签（例如 case cash:）。标签由一个有效标识符后跟冒号 (:) 组成。这就是为什么你需要 break 语句的原因。如果没有 break，标签（case cash:）后面的所有语句都将执行，直到到达 switch 块的末尾或遇到 break 语句。

这实际上是一个特性，因为你可以做类似下面的事情：

```
typedef enum {cash, charge, atm} transactionType;
switch ([aTransaction returnType]) {
case atm:
case cash:
[europeBudget spendDollars:
[aTransaction returnAmount]];
break;
case charge:
[europeBudget chargeForeignCurrency:
[aTransaction returnAmount] doubleValue]];
break;
default:
break;
}
```

在这里，我决定想要一个新的 transactionType atm，但（至少暂时）我希望以与 transactionType cash 相同的方式处理它。这个 switch 结构最终会对 cash 和 atm 执行相同的代码块，对 charge 执行不同的代码块。

switch 语句本身没有什么特别之处——实际上，它的执行方式与多条 if 和 else 指令相同：

```
if [(aTransaction returnType) == cash] {
[europeBudget spendDollars:[aTransaction returnAmount]];
} else {
if [(aTransaction returnType) == charge] {
[europeBudget chargeForeignCurrency:
[aTransaction returnAmount] doubleValue]];
} else {
//equivalent of default
}
}
```

如果你不想要默认行为，甚至可以使用一系列 if 语句，如下所示：

```
if [(aTransaction returnType) == cash] {
[europeBudget spendDollars:[aTransaction returnAmount]];
}
if [(aTransaction returnType) == charge] {
[europeBudget chargeForeignCurrency:
[aTransaction returnAmount] doubleValue]];
}
```

当你有许多条件，并且使用 if else 结构变得太复杂而难以理解或遵循时，switch 语句非常有用。

你有办法简化这一切吗？有，事实上面向对象编程专门用于使这种复杂逻辑变得简单。我将在下一章向你展示这一点。

你只能使用 switch 将表达式与常量进行比较。如果你需要将表达式与常量以外的内容进行比较，你只能使用 if else 结构。

既然你有了 Transaction 类和 switch 语句，你需要创建一些 Transactions 并将它们添加到数组中进行测试。

例如，你可以编写如下代码：

```
aTransaction1 = [Transaction new];
[aTransaction1 createTransaction: n*100 ofType: cash];
[transactions addObject:aTransaction1];
...
aTransactionN = [Transaction new];
[aTransactionN createTransaction: n*100 ofType: credit];
[transactions addObject:aTransactionN];
```

到目前为止你一直在这样做，你可以复制粘贴来创建更多事务以测试你正在构建的功能。然而，在下一节中，我将向你展示使用循环语句创建事务的更简单方法。

## 使用循环语句重复指令

循环语句允许你一遍又一遍地重复同一组指令——至少直到满足某个标准为止。你实际上在第 8 章中使用枚举器 for 语句就是这样做的。在本章中，我将对此进行扩展。随着你对 Objective-C 和一般编程了解得更多，循环是你将继续使用的东西。

记住，在这里使用循环只是你程序中创建事务的一种便利。在现实世界中（以及在第 17 和 18 章中），你允许用户通过用户界面输入事务。但即便如此，循环，正如你将会发现的，是编程的基础——如此基础，以至于你在大多数计算机语言中都能找到它们。

所以，是时候了解更多关于循环的知识了。你将使用三种循环：

- for 循环
- while 循环
- do while 循环

### for 循环

在第 7 章中，我向你介绍了 for in 循环，它使你能够获取数组中的每个条目并对其做些什么，直到数组中没有条目为止：

```
for (NSNumber * aTransaction in europeTransactions) {
    [europeBudget spendDollars: aTransaction];
}
```

for in 循环是称为 for 循环的更通用事物的特例。

一个非常简单的 for 循环如下所示：

```
for (int i = 1; i < 4; i++) {
    NSLog(@"i = %i", i );
}
```

这将产生以下结果：

```
i = 1
i = 2
i = 3
```

for 循环重复一组语句特定次数。在示例中，你只有一条语句：

```
NSLog(@"i = %i", i );
```

但你可以拥有任意多条语句。

for 循环使用一个变量作为计数器来确定重复循环的次数。在这里，计数器是 i。

思考 for 循环的最简单方法是：当它到达末尾的大括号时，它会跳回循环的开头，再次检查条件，并决定是再次重复该块，还是停止重复并继续执行块之后的下一条语句。

for 循环的执行流程如下：

- 1. 初始化计数器（仅一次）：
  ```
  int i = 1
  ```
- 2. 求值计数器。如果为真，块内的执行继续；否则，循环结束，执行块之后的下一条语句：
  ```
  i < 4
  ```
- 3. 执行出现在由大括号 { } 包围的块中的循环语句，或单条语句：
  ```
  NSLog (@"i = %i", i );
  ```
- 4. 递增计数器：
  ```
  i++
  ```
- 5. 重复步骤 2 到 4，直到满足终止循环的条件。当满足时，执行继续执行 for 循环语句之后的下一条语句。

你将以下 for 循环添加到程序中，以向你刚刚创建的数组添加一些事务：

```
Transaction *aTransaction ;
for (int n = 1; n < 2; n++) {
    aTransaction = [Transaction new];
    [aTransaction createTransaction: n * 100 ofType: cash];
    [transactions addObject:aTransaction];
}
```

你能确定这个循环会执行多少次吗？

没错，一次。你正在创建一个 transactionType 为 cash、金额为 100（n*100，其中 n=1）的事务，并将其添加到 transactions 数组中。

虽然通常你不会使用循环来执行仅一次的语句，但我在这里使用它是因为它足够简单，你可以真正看到计数器是如何求值的，以及条件是如何满足的。

再次系上我的领带，正式描述是

```
for ( counter; condition; update counter ) {
    Statement(s) to execute while the condition is true
}
```


如你所见，第一个圆括号后跟随三个部分，每个部分以分号结束：

- **计数器：** 计数器可以在此处声明，或者你可以使用已经声明并初始化的其他变量。在此示例中，它被声明并初始化：

  int n = 1;

- **条件：** 条件是返回 YES 或 NO 的某个表达式，并包含第 4 章中解释的逻辑或关系运算符之一（你知道的，比如 ==、<、>、| 等等）。只要条件保持为 YES，循环中的语句就会被执行。在此示例中，即 n 小于 2 时：

  n < 2

- **更新计数器的表达式：** 更新计数器可以是任何表达式——++n 甚至 n + a（其中 a 是代码块中可能被更新的变量）。在此示例中，计数器在每次循环中递增 1：

  n++

初始化和递增字段是可选的，但分号必须保留。例如，`for ( ; n<10 ; )` 指定无初始化和无递增，因为变量之前已初始化，并且你在条件为真时要执行的语句之一中对其递增。

你还可以使用逗号运算符 (,) 来指定相当复杂的初始化和计数器更新。例如：

```
for (int n = 0, y = 10; n <= y; ++n, y-=2) {
...
}
```

## while 循环

for 循环通常用于在进入循环之前已知迭代次数的情况，而 while 和 do while 循环则重复直到满足某个条件。

## for 还是 for in？

当你知道迭代次数时，会使用 for 循环。因为 `[europeTransactions count]` 决定了你需要遍历数组多少次，你本可以使用 for 循环，而不是使用第 7 章中描述的 for in 数组迭代器。

你知道它拥有的元素数量。（如我在第 7 章中提到的，这是你将使用的关键方法之一。）

```
for (int n = 1; n <=
    [europeTransactions
    count]; n++) {
    [europeBudget
    spendDollars:
    europeTransactions
    objectAtIndex:n];
}
```

你使用的迭代器是
for (NSNumber * aTransaction
    in europeTransactions) {
    [europeBudget spendDollars:
    aTransaction];
}

该迭代器只是比自己编写 for 循环更快、更方便。

要使用 while 循环向数组中添加事务，请编写以下代码：

```
int n = 1;
while (n < 3) {
    aTransaction = [Transaction new];
    [aTransaction createTransaction:n*100 ofType:charge];
    [transactions addObject:aTransaction];
    n++;
}
```

while 循环与 for 循环类似。如你所见，将 for 循环转换为 while 循环只需执行以下操作：

- 1. 初始化计数器：
  int n = 1;

- 2. 在代码块中递增计数器：
  n++;

while 循环的正式形式是

```
while ( condition ) { Statement(s) to execute while the
condition is true }
```

顺序如下：

- 1. 对 condition 求值。如果为 true，则继续执行块内的代码；否则，循环结束并执行块后的下一条语句。

- 2. 执行“在条件为真时要执行的语句”块——它可以是单条语句，也可以是用花括号 { } 包围的块。

- 3. 循环返回到步骤 1。

请注意，“在条件为真时要执行的语句”可能永远不会被执行。

显然，为了结束循环，条件的值必须发生变化。在此示例中，你正在循环中更改条件的值，因此从实际目的来看，这就像一个 for 循环。不过，一般来说，你更可能在 while 循环中测试一个外部条件。例如，当用户移动他的或她的 iPhone 时，你可能会反复更新迷宫中球的位置；当你不确切知道循环需要重复多少次时，会使用 while 循环。

## do while 循环

do while 循环的工作方式与 while 循环相同，只有一个例外。条件是在执行“在条件为真时要执行的语句”之后而不是之前求值的，这意味着即使条件从未满足，你也至少会执行一次“在条件为真时要执行的语句”：

```
do {
    aTransaction = [Transaction new];
    [aTransaction createTransaction: n*100 ofType:
        charge];
    [transactions addObject:aTransaction];
    n++;
} while (n <= 3);
```

当决定循环结束的条件是循环内部操作的结果时，通常会使用 do while 循环。例如，你可以使用 do while 提示用户输入数据；然后用户可以输入一些数据，按 Enter 键，或执行其他操作来终止循环。

do while 循环的正式形式是

```
do { Statement(s) to execute while the condition is true }
   while ( condition );
```

顺序如下：

- 1. 执行“在条件为真时要执行的语句”。
- 2. 对 condition 求值。如果为 true，循环返回到步骤 1。

如果存在可能不想执行代码的情况，你就不想使用 do while 循环。在此示例中，如果数组可能为空，你就不想使用 do while 循环来遍历它。

请记住，必须在前面示例的 do while 循环后加上尾随分号，但其他循环不应以分号结尾，这增加了混淆。

尽管前面的代码是 do while 循环的一个相当糟糕的示例——你永远不会以这种方式使用它——但该示例确实说明了使用 do while 循环的机制。

## 向程序中添加循环

要将 switch 语句和循环添加到 main.m 文件的 main 中，请删除粗体、斜体、带下划线的代码，并添加粗体代码，如清单 9-3 所示。

## 清单 9-3：向 main 函数添加 switch 语句和循环

```
#import <Foundation/Foundation.h>
#import "Budget.h"
#import "Transaction.h"

int main (int argc, const char * argv[]) {
    //double numberEuros = 100;
    //double numberDollarsInPoundland = 100;
    double numberPounds = 100;

    //NSNumber *europeDollarTransaction = @100.00;
    //NSNumber *europeDollarTransaction2 = @200.00;
    NSNumber *englandDollarTransaction = @100.00;
    //NSMutableArray *europeDollarArray = [[NSMutableArray alloc]
    //[europeTransactions addObject:europeDollarTransaction];
    //[europeTransactions addObject:europeDollarTransaction2];

    NSMutableArray *transactions =
[[NSMutableArray alloc] initWithCapacity:10];
Transaction *aTransaction ;
for (int n = 1; n < 2; n++) {
    aTransaction = [Transaction new];
    [aTransaction createTransaction:n*100 ofType:cash];
    [transactions addObject:aTransaction];
}

int n=1;
while (n < 3) {
    aTransaction = [Transaction new];
    [aTransaction createTransaction:n*100 ofType:charge];
    [transactions addObject:aTransaction];
    n++;
}

do {
    aTransaction = [Transaction new];
    [aTransaction createTransaction:n*100 ofType:charge];
    [transactions addObject:aTransaction];
    n++;
} while (n <= 3);

Budget *europeBudget = [Budget new];
[europeBudget createBudget:1000.00
    withExchangeRate:1.2500];

//for (NSNumber *aTransaction in europeTransactions) ...
//[europeBudget spendDollars:aTransaction];

for (Transaction * aTransaction in transactions) {
    switch ([aTransaction returnType]) {
    case cash:
        [europeBudget spendDollars:
            [aTransaction returnAmount]];
        break;
    case charge:
        [europeBudget chargeForeignCurrency:
            [[aTransaction returnAmount] doubleValue]];
        break;
    default:
        break;
    }
}
// [europeBudget chargeForeignCurrency:numberEuros];

Budget *englandBudget = [Budget new];
[englandBudget createBudget:2000.00
    withExchangeRate:1.5000];
[englandBudget spendDollars:englandDollarTransaction];
[englandBudget chargeForeignCurrency:numberPounds];

return 0;
}
```




这里是你添加 switch 语句和循环所采取的步骤：

- 1. 为了让编译器知道什么是 Transaction，你添加了

  #import "Transaction.h"

- 2. 你删除了以下代码行，因为你不再需要它了。（你不再需要设置欧元数量。你在创建 Transaction 时进行设置。）

  double numberEuros = 100;

- 3. 你删除了旧的 NSNumber 事务和旧的 europe Transactions 数组：

  NSNumber *europeDollarTransaction = @100.00;
  NSNumber *europeDollarTransaction2 = @200.00;

  NSMutableArray *europeTransactions = [[NSMutableArray alloc] initWithCapacity:1];
  [europeTransactions addObject: europeDollarTransaction];
  [europeTransactions addObject: europeDollarTransaction2];

- 4. 你声明了 transactions 数组（注意你将初始条目数从 1 改为了 10），并使用三种不同类型的循环创建并添加了事务。你巧妙地使用计数器 (n) 来改变事务金额 (n*100)。

  NSMutableArray *transactions = [[NSMutableArray alloc] initWithCapacity:10];
  Transaction *aTransaction;
  for (int n = 1; n < 11; n++) {
      aTransaction = [Transaction new];
      [aTransaction createTransaction: n*100 ofType:cash];
      [transactions addObject:aTransaction];
  }

  int n = 1;
  while (n < 3) {
      aTransaction = [Transaction new];
      [aTransaction createTransaction: n*100 ofType:charge];
      [transactions addObject:aTransaction];
      n++;
  }

  do {
      aTransaction = [Transaction new];
      [aTransaction createTransaction:
[transactions addObject:aTransaction];
n++;
} while (n < 3);

更改名称可让你为第 10 章做好准备，在该章中，你将在单个数组中管理所有事务，而不考虑事务类型或目的地——这将显著降低程序的复杂性。你使用新事务创建了一个 transactions 数组。

- 5. 你将枚举器中的类型从 NSNumber 更改为 Transaction，以反映数组中现在的新对象类型。

- 6. 你替换了

[europeBudget spendDollars:aTransaction];

为新的 switch 结构：

switch ([aTransaction returnType]) {
    case cash:
        [europeBudget spendDollars:
        [aTransaction returnAmount]];
        break;
    case charge:
        [europeBudget chargeForeignCurrency:
        [aTransaction returnAmount] doubleValue]];
        break;
    default:
        break;
}

- 7. 你删除了以下代码行，因为你不再需要它了（chargeForeignCurrency 现在在 switch 语句中）：

//[europeBudget chargeForeignCurrency:numberEuros];

## 构建新应用程序

为了让你欣赏自己所做的所有工作，是时候构建应用程序了。

单击项目窗口工具栏上的 Run 按钮来构建并运行应用程序。

你应该在调试器控制台中看到以下内容：

Converting 100.00 US dollars into foreign currency leaves $900.00
Charging 100.00 in foreign currency leaves $775.00
Charging 200.00 in foreign currency leaves $525.00
Charging 300.00 in foreign currency leaves $150.00
Converting 100.00 US dollars into foreign currency leaves $1900.00
Charging 100.00 in foreign currency leaves $1750.00

你可以在网站上的 Chapter 9 文件夹中的 Example 9 文件夹里找到完成的项目。

## 飞跃：跳转语句

为了完成你对 C 语言编程的探索，我将介绍 Objective-C 中可用的其余控制语句。你会在代码中使用其中几个，例如在 switch 语句中使用过的 break 和 return。其余的你会偶尔使用（goto 语句除外，你永远不应该使用它）。其余的控制语句如下：

- **break**: 使用 break，即使循环结束条件未满足，你也可以退出循环。它可以用于结束无限循环，或强制在自然结束之前终止循环。请记住，这就是在开始为特定 case 执行指令后终止指令执行的方式。
- **continue**: continue 语句会导致程序跳过当前迭代中循环的其余部分，并跳转到下一次迭代的开头。
- **return**: return 语句结束一个方法或函数。你在 main 以及你的方法中都使用过 return 语句。这里将其列出是为了提醒你，你可以在方法或函数的任何位置包含 return 语句，跳过函数中的任何后续指令（以及能够在循环中途退出），以将控制权返回给调用者。
- **goto**: goto 语句允许你对程序中的另一个点进行绝对跳转。它被几乎所有面向对象程序员，以及不少过程式程序员视为万恶之源。作为面向对象应用程序程序员，你永远不应该使用它。
- **exit**: exit 语句使用退出代码终止你的程序。其原型是 `void exit (int exitcode);`。

exit 被一些操作系统使用，并可能被调用程序使用。按照惯例，退出代码 0 表示程序正常结束，任何其他值都表示发生了一些错误或意外结果。

## 了解 switch 语句的问题

虽然我已经实现了为特定国家创建单个事务对象数组的目标，但如果我想实现一个能够处理所有国家所有事务类型的单个数组，我还有很长的路要走。

例如，如果我要向事务添加一个国家和 returnCountry: 方法，我就必须在每个现有 case 中添加一个额外的 switch 结构来使用正确的预算对象——一想到这个就头疼。而且，如你所见，随着我添加更多事务和国家，我的程序会变得复杂得多。虽然在本程序中（目前为止）只有一个地方需要使用这种逻辑，但在实际程序中，你可能到处都能找到它。

在以下代码示例中，我实现了一个处理不同国家的 switch 结构，嵌套在处理事务类型的 switch 结构中。你可以看到这多么容易失控：

for (Transaction *aTransaction in transactions) {
    switch ([aTransaction returnType]) {
        case cash:
            switch ([aTransaction returnCountry]) {
                case Europe:
                    [europeBudget spendDollars:
                        [aTransaction returnAmount]];
                    break;
                case England:
                    [englandBudget spendDollars:
                        [aTransaction returnAmount]];
                    break;
            }
            break;
        case charge:
            switch ([aTransaction returnCountry]) {
                case Europe:
                    [europeBudget chargeForeignCurrency:
                        [aTransaction returnAmount]];
                    break;
                case England:
                    [englandBudget chargeForeignCurrency:
                        [aTransaction returnAmount]];
                    break;
            }
            break;
        default:
            break;
    }
}

通过利用继承和多态，你可以获得比 switch 语句更优雅的解决方案。我在第 10 章中介绍了这两者。

# 第三部分

## 面向对象实践

## 第五波 作者：Rich Tennant

![](img/c8314d682c4965b9dbd970a67d5e0ed1_254_0.png)

> "他们正在进入内存管理部分。这应该足以让他们晕头转向，好让我们有时间换完轮胎。"

## 在本部分中 . . .

你已经掌握了所需的指令集和语言特性，现在准备开始构建一个真正的面向对象程序——其代码你不会感到羞愧地展示给你的开发者朋友看。

在本部分中，你将关注所谓的程序架构。可以将其类比为建筑师设计建筑以满足其使用者需求的方式。然而在此例中，你创建的东西不仅能够工作，还可以扩展以轻松添加新功能。

我还将向你展示每个程序都需要实现的基本应用程序功能——内存管理和对象初始化。Apple 为 Objective-C 添加了一项新的内存管理功能：自动引用计数。在本部分中，我会告诉你在应用程序中使用此功能所需了解的内容，以便你在应用程序内存上花费较少精力，而有更多时间让你的应用程序正常工作。





## 基本继承

### 本章内容

- 理解继承
- 实现继承
- 理解继承与多态的关系

在第 9 章中，你创建了一个 `Transaction` 对象，并使用 `switch` 语句在单个数组中管理多种交易。这种方法的问题是，`switch` 语句可能会迅速变得非常复杂，而散布在程序各处的 `switch` 语句会使程序难以扩展和增强。

坦率地说，这种复杂的控制结构正是我在第 3 章中提到的过程式程序范式的特征。面向对象编程和 Objective-C 并不是“改进”这种控制结构，而是尽可能地消除它。实现这一点的方法是使用 Objective-C 对 C 的扩展之一——继承——来利用多态（我将在第 3 章中解释）。正如你将在本章中发现的，当我带你实现基于继承的类结构时，这大大简化了事情，最终你会得到一个更容易理解和扩展的程序（这两者实际上是相辅相成的）。

![](img/c8314d682c4965b9dbd970a67d5e0ed1_256_0.png)

当你习惯于以这种方式思考后，编程和做出变化会变得更有趣、更不枯燥。当你为程序添加功能时，会引入更少的错误，你的编码将完全专注于新功能，而不需要回头检查你所做的一切，看是否即将破坏某个目前运行良好的东西。

## 使用多态替换控制结构

目前，你遍历一个数组，main 中的逻辑（switch 语句）决定是否向 Budget 发送 spendDollars: 或 chargeForeignCurrency: 消息，用于该种交易，并将交易作为参数传递。

以下是使用 switch 语句的当前代码：

```
for (Transaction *aTransaction in transactions) {
    switch (([aTransaction returnType])) {
    case cash:
        [europeBudget spendDollars:[aTransaction returnAmount]];
        break;
    case charge:
        [europeBudget chargeForeignCurrency:[[aTransaction returnAmount] doubleValue]];
        break;
    default:
        break;
    }
}
```

在面向对象的世界里，你有两种交易对象——现金和信用卡。两种类型都响应 spend 消息，每个交易都是与其关联的预算的指针。你遍历数组并向每个交易发送 spend 消息。例如，如果是欧洲的现金交易，它持有 europeBudget 对象的引用，并向 europeBudget 对象发送 spendDollars: 消息。如果是英国的信用卡交易，它向 englandBudget 对象发送 chargeForeignCurrency: 消息。无需费心，无需麻烦，也没有控制结构。这意味着你不再有一个数组保存你访问的每个国家的每笔交易——好得多。这使你可以用以下代码替换整个 switch 结构：

```
for (Transaction *aTransaction in transactions) {
    [aTransaction spend];
}
```

如果你想要一个新交易，只需编写它并将其添加到数组中；如果你想访问一个新国家，只需为该国家创建一个预算，并将其附加到在该国发生的交易上即可。

你可以在图 10-1 中看到这一点。

![](img/c8314d682c4965b9dbd970a67d5e0ed1_258_0.png)

我先从交易对象的样子说起。

你需要两个实例变量：

```
Budget *budget;
NSNumber *amount;
```

你需要两个方法：

```
- (void)createTransaction:(double)theAmount forBudget:(Budget *)aBudget;
- (void)spend;
```

如你所见，除了用于为实例变量提供初始值的方法外，你还有一个名为 spend 的方法。你还有一个名为 budget 的实例变量，它使 Transaction 对象能够向其预算发送消息，以及另一个名为 amount 的实例变量，用于保存此交易的金额。因为每种类型的交易都有 spend 消息，你可以遍历数组并向每个对象发送 spend 消息，每个对象根据其类型，反过来向其预算发送正确的消息。

到目前为止，现金交易和信用卡交易看起来是一样的；唯一的区别在于 spend 的实现。

现金交易将 spend 实现为

```
- (void)spend {
    [budget spendDollars:amount];
}
```

```
- (void)spend {
    [budget chargeForeignCurrency:[amount doubleValue]];
}
```

不同对象以各自方式响应同一消息的这种能力是多态的一个示例，我将在第 3 章中介绍它，它是可增强和可扩展程序的基石之一。

## 继承的工作原理

你可能会注意到这里有一点问题。你摆脱了复杂的 switch，但现在必须维护所有这些交易。如果我想做出更改或添加通用交易功能，你必须回头修改现金和信用卡交易。在第 5 章中，当我讨论为新西兰添加一个单独的结构体来跟踪羊毛购买时，我明确指出这是你想要避免的事情（你可能需要参考第 5 章）。

我在第 5 章末尾所说的仍然成立，但幸运的是，我不必担心维护一大堆相似的类。Objective-C 像其他面向对象编程语言一样，允许你基于已定义的类来定义新类。基类称为超类；新类是其子类。子类仅由其与超类的差异来定义；其他一切保持不变。我所需要做的就是创建一个交易基超类，封装现金和信用卡交易之间相同的部分，然后创建现金和信用卡交易子类来实现差异。

![](img/c8314d682c4965b9dbd970a67d5e0ed1_259_0.png)

超类和子类这两个术语可能会让人困惑。当大多数人想到 super 时，他们想到的是功能更多的东西，而不是更少。在某些语言中，使用的术语是基类，我认为这更好地传达了含义。但事实如此，请记住这一点。

在图 10-2 中，你看到一个使用 UML（统一建模语言）表示法的类图示例（超类和子类箭头及术语不是表示法的一部分；它们是为了说明程序中 Transaction 类的层次结构）——这是程序员常用来描述其类的一种方法。类名位于框的顶部，中间部分描述实例变量，底部框显示该（子）类的方法。

![](img/c8314d682c4965b9dbd970a67d5e0ed1_260_0.png)

图 10-2 Transaction 类层次结构。

图 10-2 显示 CashTransaction 和 CreditCardTransaction 类都是 Transaction 类的子类。每个子类都继承其超类的所有方法和所有实例变量。

除了 NSObject（你所有类的根，正如我在第 5 章中解释的那样）之外，每个类都可以被视为通向日益专业化道路上的另一站。当你添加子类时，你正在增加继承的累计总额。CashTransaction 类仅定义将 Transaction 转换为 CashTransaction 所需的内容。

类定义是累积的；你定义的每个新类都继承其所有基类的方法和实例变量。我不需要在 CashTransaction 和 CreditCardTransaction 的接口中包含我将“重新实现” spend 的事实。我所要做的就是在 @implementation 中实现 spend。但正如我在第 6 章“实例变量作用域”部分中提到的，子类可能被禁止访问标记为 @private 的实例变量。

顺便说一句，如果你仔细想想，继承也实现了一种封装。你可以扩展现有对象的行为，而不影响已经正常工作的现有代码——记住，这全都是关于可增强性和可扩展性的。

![](img/c8314d682c4965b9dbd970a67d5e0ed1_260_1.png)





## 了解继承能让你做什么

继承能让你做许多事情，使你的程序更具可扩展性和可增强性。在子类中，你可以对从超类继承的内容做以下三种更改。请将本节视为描述创建子类机制的部分。

- 你可以添加新方法和实例变量。虽然你还没有这样做，但这是定义子类最常见的原因之一。

- 你可以细化或扩展方法的行为。你可以通过添加同一方法的新版本来实现这一点，同时继续使用旧方法中的代码。要添加新版本，请实现一个与继承的方法同名的新方法。新版本 *覆盖* 继承的版本。在新方法的主体中，你发送一条消息来执行继承的版本。我将在本章后面的清单 10d 中对此进行说明，并在清单后的第 5 步中加以解释（在解释第 12 章中的初始化时再次说明）。实现一个与继承的方法同名的新方法被称为 *重写* 方法。

- 你可以更改继承方法的行为。你可以通过用新版本替换现有方法来实现这一点。重写旧方法即可做到这一点。但是，在这种情况下，你不会发送消息来执行继承的版本。旧实现仍然用于定义它的类和继承它的其他类，尽管从新类继承的类使用你的实现。更改行为并不罕见，尽管这会使你的代码更难以跟踪。如果你发现自己经常重写方法以完全更改其行为，你应该质疑你的设计。

即使你在类中重写了一个方法，该类的子类仍然可以访问原始方法。出于显而易见的原因，这通常不是个好主意，同样应该让你质疑你的设计。

虽然子类可以重写继承的方法，但不能重写继承的实例变量。如果你尝试声明一个与继承的变量同名的新变量，编译器会报错。

## 有效使用继承

鉴于上述可能性，以下是你在程序中使用继承的一些方法：

- 创建契约。你实际上是在与 Transaction 类创建契约。这里的契约是指子类预期实现的方法列表。超类可能有方法的空版本，或者可能实现你在子类方法中使用的部分版本。无论哪种情况，超类的声明（其方法列表）都定义了所有子类必须遵循的方法结构，如果它们实现相同方法的各自特定版本的话。

当不同类实现同名方法时，程序能更好地利用多态性（有关“更多相同方法”方法的讨论见第 3 章）。此外，我非常喜欢 Objective-C 的一点是，它提供了额外的方法来做到这一点，如我在第 16 章解释委托时所示。继承和委托在 Cocoa 中都被广泛使用。

继承的这种用法由抽象类的概念所体现——通常称为抽象超类（或抽象基类）。这是一个设计用于让类从中继承的类。抽象类将子类将使用的方法和实例变量汇集在一起。通过这样做，抽象类定义了应用程序的结构，当你创建子类时，它们会轻松融入应用程序结构，并与其他对象无缝协作。

你通常不会创建抽象类的实例，因为它实际上无法做任何事情，它依赖于其子类来实现关键功能。但是，它确实包含每个子类通常需要自己创建的代码。在这种情况下，Transaction 是一个抽象类。

与其他一些语言不同，在 Objective-C 中，你无法将类指定为抽象类，因此有可能创建抽象类的实例。

重用代码。重用代码传统上是继承使用的典范。你会发现三种方法：

- 逐步专业化。如果类有一些共同点，但在关键方面也有所不同，则可以将共同功能放入所有类都可以继承的超类中。Transaction 是一个很好的例子。

- 实现通用功能，这通常与协议方法相结合。在 AppKit 和 UIKit 中，用户界面对象已为你的使用而创建。它们实现尽可能多的通用功能，但由你添加特定功能，以便它们在你的应用程序中做一些有用的事情。例如，视图可以在屏幕上显示自身、滚动等等，但你需要实现方法来显示你想要显示的内容。

- 修改一个或多或少能做你想要的事情的类。你可能有一个类能完成大部分你想要的功能，但你需要更改其工作方式的一些事情。你可以在子类中进行更改。

![](img/c8314d682c4965b9dbd970a67d5e0ed1_263_0.png)

> 然而，在编程中，如同在生活中，并非很多事情都是非黑即白。你使用继承来做所有这些事情，并且通常会创建新子类来实现我刚才描述的一种或多种方法。

## 在程序中实现继承

现在是时候将你所知道的关于继承和多态性的所有内容结合起来，并将其添加到你的程序中。你必须从对 Transaction 类进行一些更改开始。

### 创建 Transaction 超类

![](img/c8314d682c4965b9dbd970a67d5e0ed1_263_1.png)

如果你一直跟随我，我将在第 9 章的基础上进行扩展。如果你希望从你停止的地方开始使用项目的干净副本，可以使用第 10 章文件夹中第 10 章 Start Here 文件夹里的项目。

进入 Xcode 项目导航器，单击 Transaction.h 进行编辑。然后删除清单 10-1 中粗体、斜体、带下划线的代码，并添加粗体代码。之后，在项目导航器中选择 Transaction.m，删除清单 10-2 中粗体、斜体、带下划线的代码，并添加粗体代码。

### 清单 10-1: Transaction.h

```
#import <Foundation/Foundation.h>
@class Budget;
//typedef enum {cash, charge} transactionType;

@interface Transaction : NSObject {

//transaction type
Budget *budget;
NSNumber *amount;
}

// - (void) createTransaction: (double) theAmount ofType:
// (transactionType) aType;
- (void) createTransaction: (double) theAmount forBudget:
(Budget *) aBudget;
- (void) spend;
- (void) trackSpending: (double) theAmount;
// - (double) returnAmount:
// - (transactionType) returnType;
@end
```

### 清单 10-2: Transaction.m

```
#import "Transaction.h"
#import "Budget.h"
@implementation Transaction

// - (void) createTransaction: (double) theAmount ofType:
// (transactionType) aType;
- (void) createTransaction: (double) theAmount forBudget:
(Budget *) aBudget {
budget = aBudget;
amount = @( theAmount );
}

// (void) spend {
- (void) spend {
// Fill in the method in subclasses
}

// - (void) trackSpending: (double) theAmount {
- (void) trackSpending: (double) theAmount {
NSLog(@"You are about to spend another %.2f",
theAmount);
}

// - (NSNumber *) returnAmount{
// -
```





## 清单 10-2（续）

```
// return amount;
//)

//-- (transactionType) returnType {
//
// return type;
//
//@end
```

以下是你创建 `Transaction` 超类所采取的步骤：

- 1. 添加了 #import "Budget.h"，以便 `Transaction` 类可以访问 `Budget` 的方法。
- 2. 将方法 `createTransaction:ofType:` 改为 `createTransaction:forBudget:`，允许你的代码传入 `Budget` 而不是 `aType`。
  
  如前所述，每个事务都会向 `Budget` 对象发送正确的消息，并且它需要知道需要针对哪个 `Budget` 进行支出。
- 3. 创建了一个空的 `spend` 方法，以便在子类中实现。
- 4. 删除了 `returnAmount` 和 `returnType`，因为你不再需要它们了——这些信息之前由 `switch` 语句所需。
- 5. 添加了一个新方法 `trackSpending:`，向你展示如何向继承的方法发送消息。（在 `CashTransaction` 和 `CreditCardTransaction` 的 `spend:` 方法中执行此操作。）
  
  - (void) trackSpending: (double) theAmount;
- 6. 对接口进行了必要的更改（在清单 10-1 中），以支持实现更改。

你还包含了一个 `@class` 语句。此前，我解释过编译器需要知道你所使用的类的某些信息，例如你定义了哪些方法等等，而实现（.m）文件中的 `#import` 语句解决了这个问题。但是当你涉及到指向其他对象的对象时，你也需要在接口文件中提供这些信息，如果存在循环依赖，这可能会引起问题（听起来很酷，但这超出了本书的范围——为了解决这个问题，Objective-C 引入了 `@class` 关键字，作为一种方式告诉编译器，实例变量 `budget`（其类型 `Budget` 在你撰写时尚未知晓）是指向该类的指针。至少在接口文件中，编译器知道这一点就足够了。然而，当你在实现文件中引用该类的方法时，你仍然需要进行 `#import`。

## 为新子类添加文件

接下来，你利用刚才所做的工作，为 Transaction 创建两个子类：CashTransaction 和 CreditCardTransaction。它们继承 Transaction 类的所有方法和实例变量，但各自实现自己的 spend: 方法。我还让这两个方法都向其超类的 trackSpending: 方法发送消息，以向你展示如何向超类发送消息。

![](img/c8314d682c4965b9dbd970a67d5e0ed1_266_0.png)

面向对象程序员喜欢将 CashTransaction 等子类视为与其超类具有“是一种”关系。现金交易“是一种”交易——CashTransaction“是一种”Transaction。

现在，来看看如何创建这两个新子类。

首先，你需要创建四个新文件，如在第 6 章中所做的那样。请执行以下步骤：

- 1. 在项目导航器列表中选择 `Classes` 文件夹。
  
  这会告诉 Xcode 将新文件放在 `Classes` 文件夹中。
- 2. 选择 File>New File（或按 ⌘+N）以打开新文件对话框。
- 3. 在对话框的最左侧列中，先在 OS X 下选择 Cocoa；然后在右上角窗格中选择 Objective-C 类模板。单击 Next。
  
  你会看到一个要求提供更多信息的新对话框。
- 4. 在 Class 字段中输入 `CashTransaction`，并在 Subclass Of 下拉菜单中输入 `Transaction`；然后单击 Next。
  
  选择保存新类文件的位置（默认位置即可），然后单击 Create。
- 5. 再次选择 File>New File（或按 ⌘+N）以打开新文件对话框。
- 6. 在对话框的最左侧列中，先在 OS X 下选择 Cocoa；然后在右上角窗格中选择 Objective-C 类模板。单击 Next。
  
  你会看到一个要求提供更多信息的新对话框。
- 7. 这次在 Class 字段中输入 CreditCardTransaction，并在 Subclass Of 下拉菜单中输入 Transaction；然后单击 Next。选择保存新类文件的位置，并单击 Create。

现在，你应该在 classes 文件夹下有四个新文件：CashTransaction.h 和 .m 以及 CreditCardTransaction.h 和 .m。

## 实现新子类

既然新子类的文件已就位，是时候着手在文件中填充代码了。你可以通过在 CashTransaction.m 和 CreditCardTransaction.m 文件中添加和删除清单 10-3 和 10-4 中的代码来完成此操作。CashTransaction.h 和 CreditCardTransaction.h 文件不需要任何修改。

## 清单 10-3：CashTransaction.m

```
#import "CashTransaction.h"
#import "Budget.h"

@implementation CashTransaction
- (void) spend {
    [self trackSpending:[amount doubleValue]];
    [budget spendDollars:amount];
}
@end
```

## 清单 10-4：CreditCardTransaction.m

```
#import "CreditCardTransaction.h"
#import "Budget.h"

@implementation CreditCardTransaction
- (void) spend {
    [super trackSpending:[amount doubleValue]];
    [budget chargeForeignCurrency:[amount doubleValue]];
}
@end
```

要添加这两个新子类，你只需在每个类中声明其独特行为。以下是你实现这两个类所采取的步骤：

- 1. 你保留了 CashTransaction.h 和 CreditCardTransaction.h 文件不变，因为 Xcode 已完成了使它们成为 Transaction 子类所需的一切操作。通过在 Subclass Of 下拉菜单字段中输入 Transaction，你告诉 Xcode 这两个类将以 Transaction 作为其超类。Xcode 创建了正确的 #import 语句和 @interface 语句以确保这一点。

你的新子类继承了 Transaction 类的所有方法和实例变量，其中包括它从其超类继承的所有实例变量和方法，以此类推，一直延伸到继承层次结构的顶部。（在此示例中，正如你所见，Transaction 超类是 NSObject，因此到此为止。）因此，在表现得像一个优秀的 Objective-C 对象方面，你完全没问题。

虽然你在那里没有这样做，但你也可以向子类添加实例变量，以及所需的任意数量的方法。

- 2. 你将 Budget 接口文件的 #import 添加到新类的实现文件中，因为 Budget 类被 CashTransaction 和 CreditCardTransaction 中的方法所使用。

如我在第 6 章中解释的那样，你需要导入两个接口文件，以便编译器能够理解 Transaction 和 Budget 是什么。

- 3. 你让 CashTransaction 和 CreditCardTransaction 向其超类的方法 trackSpending: 发送消息。

trackSpending: 显示你即将花费一些钱（这是一个功能，就我妻子而言，她认为这是个好主意，可以提醒我，尽管钱看起来很有趣，但再点一瓶酒确实要花钱）。请注意，我让你以两种不同的方式这样做：

```
[self trackSpending:[amount doubleValue]];
[super trackSpending:[amount doubleValue]];
```

第一条语句向你展示了如何向属于你类的方法（包括你继承的方法）发送消息。正如你所见，尽管 trackSpending: 仅在超类 Transaction 中定义，但你已继承 trackSpending:，向 self 发送消息也能正常工作，不过除非你重写了它，否则你真的应该使用 [super trackSpending: amount]。在此示例中，self 和 super 可以互换，但如在第 12 章“初始化对象”部分中所见，情况并非总是如此。

## 修改 main 以使用新类

既然你已经完成了所有准备工作，就可以采取最后一步，使你的程序更具可扩展性和可增强性。你将在 main 中使用这种新的基于继承的 Transaction 类设计。

为此，请在 main.m 文件的 main 中添加清单 10-5 中的粗体代码，并删除粗体、斜体、带下划线的代码。

## 清单 10-5：main.m 中的 main

```
#import <Foundation/Foundation.h>
#import "Budget.h"
#import "Transaction.h"
#import "CashTransaction.h"
#import "CreditCardTransaction.h"
int main (int argc, const char * argv[]) {
//double numberPounds = 100;
//NSNumber *euroDollarTransaction = @100.00;
Budget *europeBudget = [Budget new];
[europeBudget createBudget:1000.00
withExchangeRate:1.2500];
Budget *englandBudget = [Budget new];
[englandBudget createBudget:1000.00
withExchangeRate:1.5000];
NSMutableArray *transactions
= [[NSMutableArray alloc] initWithCapacity:10];
Transaction *aTransaction;
for (int n = 1; n < 2; n++) {
//Transaction *aTransaction = [Transaction new];
// [aTransaction createTransaction:n*100 ofType:cash];
[aTransaction createTransaction:n*100
forBudget:europeBudget];
[transactions addObject:aTransaction];
aTransaction = [CashTransaction new];
[aTransaction createTransaction:n*100
forBudget:englandBudget];
[transactions addObject:aTransaction];
}
int n=1;
//while (n < 3) {
```





```
while (n < 4) { // ** now 4
// aTransaction = [Transaction new];
aTransaction = [CreditCardTransaction new];
// [aTransaction createTransaction:in100 ofType:charge];
[aTransaction createTransaction:n*100
forBudget:europeBudget];
[transactions addObject:aTransaction];
aTransaction = [CreditCardTransaction new];
[aTransaction createTransaction:n*100
forBudget:englandBudget];
[transactions addObject:aTransaction];
n++;
}
//do {
// aTransaction = [Transaction new];
// [aTransaction createTransaction:in100 ofType:charge];
// [transactions addObject:aTransaction];
// n++;
// } while (n < 3);
//Budget *europeBudget = [Budget new];
//[europeBudget createBudget:1000.00
withExchangeRate:1.2500];
for (Transaction* aTransaction in transactions) {
//switch ([aTransaction returnType]) {
// case cash:
// europeBudget spendDollars:[aTransaction
returnAmount];
// break;
// case charge:
// europeBudget chargeForeignCurrency:[aTransaction
returnAmount];
// break;
// default:
// break;
}
[aTransaction spend];
}
//Budget *englandBudget = [Budget new];
//[englandBudget createBudget:2000.00
withExchangeRate:1.5000];
//[englandBudget spendDollars:[englandDollarTransaction];
//[englandBudget chargeForeignCurrency:numberFound];
return 0;
}
```

这就是你在清单 10-5 中所做的：

- 1. 你添加了必要的 #import 语句，以便编译器知道如何处理新类：

```
#import "CashTransaction.h"
#import "CreditCardTransaction.h"
```

- 2. 你将创建 Budget 对象的代码移到了前面，因为在初始化每个 Transaction 时需要将 Budget 作为参数：

```
Budget *europeBudget = [Budget new];
[europeBudget createBudget:1000.00
    withExchangeRate:1.2500];
Budget *englandBudget = [Budget new];
[englandBudget createBudget:2000.00
    withExchangeRate:1.5000];
```

- 3. 你在 for 循环和 while 循环中都为欧洲和英国创建了现金和信用卡交易（又增加了一次迭代——从 n = 3 到 n = 4）：

```
aTransaction = [CreditCardTransaction new];
[aTransaction createTransaction:n*100
    forBudget:europeBudget];
[transactions addObject:aTransaction];
aTransaction = [CreditCardTransaction new];
[aTransaction createTransaction:n*100
    forBudget:englandBudget];
[transactions addObject:aTransaction];
```

- 4. 你修改了枚举器，使其向 transactions 数组中的每个 Transaction 对象发送 spend 消息。你删除了 [europeBudget spend:aTransaction]; 并用以下内容替换了它：

```
[aTransaction spend];
```

这是许多应用程序中常见的做法——一组向对象列表发送相同消息的指令。这就是多态的含义——一种使程序更易于扩展的程序架构。这是因为，只要是 Transaction 的子类，任何新事务都可以立即在你的程序中使用，而无需对程序的其余部分进行任何更改（当然，除了创建和实现事务本身之外）。

- 5. 你删除了所有不再需要的内容，包括多余的 do while 循环。

在完成所有这些删除和添加操作后，main 的样子如清单 10-6 所示。你可以看到它看起来“干净”多了。更重要的是，你可以看到向混合中添加一种新事务是多么容易。你只需创建新的事务类型并将其添加到数组中，它就会与其他事务融为一体。

## 清单 10-6: main.m

```
#import <Foundation/Foundation.h>
#import "Budget.h"

#import "Transaction.h"
#import "CashTransaction.h"
#import "CreditCardTransaction.h"

int main (int argc, const char * argv[]) {
    Budget *europeBudget = [Budget new];
    [europeBudget createBudget:1000.00
                 withExchangeRate:1.2500];
    Budget *englandBudget = [Budget new];
    [englandBudget createBudget:2000.00
                 withExchangeRate:1.5000];

    NSMutableArray *transactions = [[NSMutableArray alloc] initWithCapacity:10];
    Transaction *aTransaction;
    for (int n = 1; n < 2; n++) {
        aTransaction = [CashTransaction new];
        [aTransaction createTransaction:n*100
                         forBudget:europeBudget];
        [transactions addObject:aTransaction];
        aTransaction = [CashTransaction new];
        [aTransaction createTransaction:n*100
                         forBudget:englandBudget];
        [transactions addObject:aTransaction];
    }

    int n = 1;
    while (n < 4) {
        aTransaction = [CreditCardTransaction new];
        [aTransaction createTransaction:n*100
                         forBudget:europeBudget];
        [transactions addObject:aTransaction];
        aTransaction = [CreditCardTransaction new];
        [aTransaction createTransaction:n*100
                         forBudget:englandBudget];
        [transactions addObject:aTransaction];
        n++;
    }

    for (Transaction *aTransaction in transactions) {
        [aTransaction spend];
    }

    return 0;
}
```

![](img/c8314d682c4965b9dbd970a67d5e0ed1_273_0.png)

for 循环和 while 循环仅用于生成事务——可以将它们视为模拟用户界面。

现在单击项目窗口工具栏上的 Run 按钮来构建并运行应用程序。

你应该在调试器控制台中看到以下内容：

```
You are about to spend another 100.00
Converting 100.00 US dollars into foreign currency leaves
$900.00
You are about to spend another 100.00
Converting 100.00 US dollars into foreign currency leaves
$1900.00
You are about to spend another 100.00
Charging 100.00 in foreign currency leaves $775.00
You are about to spend another 100.00
Charging 100.00 in foreign currency leaves $1750.00
You are about to spend another 200.00
Charging 200.00 in foreign currency leaves $525.00
You are about to spend another 200.00
Charging 200.00 in foreign currency leaves $1450.00
You are about to spend another 300.00
Charging 300.00 in foreign currency leaves $150.00
You are about to spend another 300.00
Charging 300.00 in foreign currency leaves $1000.00
```

如预期，输出是相同的，除了我为旅行英国部分添加的额外事务（以粗体显示）以及 trackSpending() 的输出之外：

![](img/c8314d682c4965b9dbd970a67d5e0ed1_273_1.png)

你可以在第 10 章文件夹中的示例 10 文件夹的网站上找到完成的项目。

## 考虑多态性和继承

你刚刚使用了 C 的 Objective-C 扩展之一——继承——来实现多态性（或者我喜欢称之为“同类更多”）。正如你所看到的，多态性是不同对象类型以各自方式响应相同消息的能力。因为每个对象都可以有自己的方法版本，所以程序变得更易于扩展和增强，因为你不必更改消息来添加功能。你只需创建一个新子类，它就会以自己的方式响应相同的消息。

这使你能够将代码隔离在不同对象的方法中，而不是将它们收集在一个必须了解所有可能情况的单一函数以及 if 和 switch 语句等控制结构中。正如你所看到的，这使你编写的代码更具可扩展性和可增强性，因为当出现新情况时，你不必重新编写所有那些 if 和 switch 语句——你只需添加一个带有新方法的新类，至于你已经编写、测试和调试过的代码，则保持原样即可。

![](img/c8314d682c4965b9dbd970a67d5e0ed1_274_0.png)

将继承与多态性结合使用是 C 的扩展之一，如果没有语言支持，很难实现。要使其真正起作用，确切的行为只能在运行时确定（这称为晚期绑定或动态绑定）。

当发送消息时，我在第 1 章中提到的 Objective-C 运行时会查看你正在向其发送消息的对象，找到与名称匹配的方法实现，然后调用该方法。





## 第 11 章

## 封装对象

### 本章内容

- 理解模型-视图-控制器模式
- 了解接口的作用
- 了解复合对象的工作原理
- 重构代码以实现模型-视图-控制器

使用封装，您可以安全地将数据藏在对象的围墙之后。您可以保护数据安全，并减少应用其他部分对数据是什么及其结构的依赖。

当您将封装应用于应用程序功能时，封装也很有用。当您限制对象对应用程序中其他对象的了解时，更改对象或其功能会变得容易得多，因为这减少了这些更改对应用程序其余部分的影响。

在本章中，我将向您展示一种设计（或架构）应用程序的方法，以限制对象对其他对象的了解。

### 了解模型-视图-控制器（MVC）模式

您在 Mac 上使用的 Cocoa 框架围绕某些编程范式设计，称为设计模式——一种常用模板，为完成特定任务提供一致的方式。

虽然您需要熟悉 Cocoa 中的几种设计模式，但其中一种实现了这种对象封装，可减少对应用程序更改的影响——即模型-视图-控制器（MVC）设计模式。这种设计模式并非 Cocoa 所独有——其一个版本自 Smalltalk 早期就已使用（Objective-C 扩展是基于 C 语言开发的）。它历史悠久，而它至今仍在使用，这足以说明其价值。

MVC 将您的应用程序分为三组对象，并鼓励您尽可能将对象之间的交互限制在其自身组内。它实际上为应用程序创建了一个世界，将对象放入以下列表中描述的三个类别之一——模型、视图和控制器——并为所有三种对象指定了角色和职责，以及它们应该如何相互交互。以下列表使用 60 英寸平板电视的示例解释了模型、视图和控制器对象。

- **模型对象：** 模型对象构成了我所谓的应用程序的*内容引擎*。目前为止您开发的所有对象（与 `main` 函数中的代码相对）都属于此类。它们处理事务并计算您预算中剩余的金额。如果您添加酒店对象、火车对象等，它们也属于此类。它们非常愿意分享自己能做的事情，也乐于将所知道的内容与应用程序的其余部分共享。但它们不仅不关心其他对象如何使用它们，也不关心这些对象如何使用它们提供的信息，作为良好的对象，它们实际上也不想知道。

  您可以将*模型*（可能是一个对象或多个相互交互的对象）视为一个特定的电视节目——它不在乎自己在哪台电视上播放。

- **视图对象：** 这些对象在屏幕上显示内容并响应用户操作。这通常被认为是用户界面，您在屏幕上看到的几乎所有内容都属于视图对象组。视图对象擅长格式化和显示数据，以及处理用户交互，例如允许用户输入信用卡交易、进行新的酒店预订、添加目的地甚至创建新行程。但它们不关心数据来自哪里，并且不知道模型的存在。

  您可以将*视图*视为一台电视屏幕，它不在乎正在显示什么节目，也不在乎您刚刚选择了什么频道。

  如果您创建一个理想世界，其中视图对模型一无所知，模型对视图也一无所知，那么您需要添加另一组对象。这些对象连接模型和视图——从模型请求数据并将数据发送回视图以供显示。这是控制器对象的集体职责，将在下一部分描述。

- **控制器对象：** 这些对象将应用程序的视图对象与模型对象连接起来。它们将需要显示的数据传递给视图——从模型获取数据。它们将用户对当前数据的请求（我预算中还剩多少钱？）传递给模型，也将新数据（我刚刚花了 300 欧元）传递给模型。

  您可以将*控制器*视为从有线电视中提取节目并将其发送到屏幕的电路，或者可以请求特定按次付费节目的电路。

使用这种应用程序模型的一个优势是，它使您能够将应用程序的这三个部分分开并分别处理。您只需确保每组都有定义良好的接口。时机成熟时，您只需连接这些部分——就拥有了一个应用程序。

MVC 模式未处理的一类功能存在于应用程序级别，即运行应用程序所需的所有螺丝钉、螺栓和管道。这些对象负责启动、关闭、文件管理、事件处理以及除 M、V、C 之外的所有其他内容。

### 实现 MVC 模式

由于您最终将提供用户界面功能，是时候确保模型对象中仅包含模型功能（例如管理数据），同样，所有模型功能都应位于模型对象中，而不是分散在 main 中。这样，在定义了应用程序所需的视图和控制器后，您就可以轻松地将模型滑入到位。

之前，我说过，使模型、视图和控制器之间的分离成为可能的是定义良好的接口，我将在本章中向您展示如何开发它。您通过一种称为组合的技术在模型和将来某个时间开发的控制器之间创建接口，这是一种创建接口的有用方法。复合对象就像一个工具箱，包含不同的对象，每个对象提供不同的功能和特性。

我非常喜欢组合，因为它是另一种隐藏幕后真实情况的方法。它让使用复合对象的对象不知道复合对象使用的对象，实际上使组件彼此无知，允许您随意替换组件。

目前，一些用户界面类型的功能分散在我们的模型中，main 中包含大量模型知识，因此我首先让您将所有用户界面功能移至 main。您还将从 main 中提取模型功能并创建一个新的复合对象——Destination——它将作为 main 的接口。您将使用 main 作为第 17 章和第 18 章中将要添加的视图和控制器的替代品。从实际角度来看，正如您将看到的，控制器需要与视图比与模型更紧密地协作，因此我让您将所有这些功能放在 main 中，然后在开发用户界面时将其分离，这让我很放心。

现在，请查看目前为止的应用程序，思考功能目前是如何分布的，以及您需要做什么才能使其与 MVC 模式保持一致。

### 退出 main

在清单 11-1 中，您可以查看 main 中的内容，并开始思考需要移动到新 Destination 对象的内容。

### 清单 11-1：当前的 main 函数

```
int main (int argc, const char * argv[]) {
    Budget *europeBudget = [Budget new];
    [europeBudget createBudget:1000.00
        withExchangeRate:1.2500];
    Budget *englandBudget = [Budget new];
    [englandBudget createBudget:2000.00
        withExchangeRate:1.5000];
    NSMutableArray *transactions =
        [[NSMutableArray alloc] initWithCapacity:10];
    Transaction *aTransaction;
    for (int n = 1; n < 2; n++) {
        aTransaction = [CashTransaction new];
        [aTransaction createTransaction:n*100
            forBudget:europeBudget];
        [transactions addObject:aTransaction];
        aTransaction = [CashTransaction new];
        [aTransaction createTransaction:n*100,
            forBudget:englandBudget];
        [transactions addObject:aTransaction];
    }
    int n=1;
    while (n < 4) {
        aTransaction = [CreditCardTransaction new];
        [aTransaction createTransaction:n*100
            forBudget:europeBudget];
        [transactions addObject:aTransaction];
        aTransaction = [CreditCardTransaction new];
        [aTransaction createTransaction:n*100
            forBudget:englandBudget];
        [transactions addObject:aTransaction];
        n++;
    }
    for (Transaction *aTransaction in transactions) {
        [aTransaction spend];
    }
    return 0;
}
```





## 哦不，又是重构！

你可能觉得自己花了大量时间编写代码，却又将其丢弃，事实确实如此。如前所述，我需要向你展示 Objective-C 编程的机制，以及如何利用这些机制来创建应用程序。这意味着，随着你了解得越多，就需要改进应用程序以运用你所发现的内容。尤其是在本章中，你需要对代码进行重大重构，当你开发自己的应用程序时，会发现这是开发过程不可或缺的一部分。

我脑海中浮现的是以下几点：

- 1. 将我行程中每一段的 Budgets 创建从 main 中移除。虽然为行程新增一段的预算请求来自用户界面——嘿，我想去新地方——但不应该由用户界面或控制器来创建这些 Budget 对象。这不在它们各自的职责描述中。
- 2. 同样，将我行程中每一部分的 Transactions 创建和管理从 main 中移除。虽然用户界面肯定负责将事务传递给模型，但管理事务对象列表不应该是控制器或视图的职责。
- 3. 如果你执行了步骤 1 和 2，你还需要将向每个 Transaction 发送消息以使其应用到其 Budget 的操作从 main 中移除。

### 进入 main

顺便提醒你，视图负责向用户提供信息。目前，Budget 中有会演变为用户界面功能的 NSLog 语句。该功能应移至 main，随后再移至视图中。

## 创建新项目

既然你已经了解需要从 `main` 中移出什么，我希望你创建一个新对象——`Destination`——它充当 `main` 的接口，并成为我行程中每一部分的复合对象。

到目前为止，你在构建此程序的过程中一直在尝试 Objective-C 的各种功能。既然你已经了解不少，是时候对这个项目采取更专业的态度了。从本章开始，你将不再探索 Objective-C 作为一门语言，而是转向如何使用你掌握的语言来构建有用的应用程序。我将专注于架构以及使你的应用程序达到商业质量所需的功能。

我将向你展示如何像设计“真实”应用程序一样设计这个程序，并创建一个实际上将成为此类应用程序基础的结构，以防你想继续推进。

你首先要创建一个新项目，它将成为你商业质量应用程序的基础（此外，`Budget Object` 这个名称也不再描述应用程序的内容）。我还希望你经历创建新项目的过程，以便我向你展示在新项目中重复使用你迄今开发的类的机制——这是你很可能会经常做的事情。

![](img/c8314d682c4965b9dbd970a67d5e0ed1_281_0.png)

你在此处创建新项目。你可以这样做，也可以跳过步骤 1 到 9（我知道这很乏味，但这是为了你好），直接从网站 Chapter 11 文件夹中的 Chapter 11 文件夹中的示例 11A 项目开始。或者，如果你希望从你中断处的项目干净副本开始，可以使用网站 Chapter 11 文件夹中的 Chapter 11 Start Here 文件夹中找到的项目。

你按照以下步骤开始使用 Vacation 项目：

- 1. 启动 Xcode。
- 2. 通过选择 File:New:Project 启动新项目助手以创建新项目。
- 3. 在新项目窗口中，单击 OS X 标题下的 Application。
- 4. 从显示的选项中选择 Command Line Tool，然后单击 Next。在 Product Name 字段中输入 Vacation，并从 Type 下拉菜单中选择 Foundation。确保选中 Use Automatic Reference Counting 复选框。单击 Next。
- 5. 单击 Create。

单击 Save 后，Xcode 将创建项目并打开项目窗口。

- 6. 返回 Xcode，打开 Budget Object 项目的先前版本（或网站 Chapter 11 文件夹中的 Chapter 11 Start Here 文件夹中找到的项目），并将其放在新项目旁边，如图 11-1 所示。
- 7. 在 Vacation 中创建一个新组并将其命名为 Classes。将 Budget Object 项目中 Classes 组中的文件拖到新项目中，如图 11-1 所示。

另一种方法是单击新项目中的 Classes 组，然后选择 Project > Add to Project。然后导航到你想要添加的文件（我将在第 18 章中更详细地向你展示如何操作）。

![](img/c8314d682c4965b9dbd970a67d5e0ed1_282_0.png)

图 11-1：将 Classes 文件夹拖到新项目中。

图 11-2 所示的 Copy 对话框出现。

- 8. 确保选择 Copy Items 复选框（如有需要）以将项目复制到目标组的文件夹中，如图 11-2 所示。确保在 Add to Targets 列表中选中 Vacation 目标。单击 Finish。

![](img/c8314d682c4965b9dbd970a67d5e0ed1_283_0.png)

图 11-2：确保选择 Copy Items 和 Vacation 目标复选框。

- 9. 选择并复制 Budget Object Xcode 项目中 main.m 的所有代码。然后删除新项目中 main.m 中的所有内容，并将 Budget Object Xcode 项目中 main.m 的内容粘贴到 Vacation Xcode 项目的 main.m 中（见图 11-3）。

![](img/c8314d682c4965b9dbd970a67d5e0ed1_283_1.png)

图 11-3：从 Budget Object 复制 main.m 并将其粘贴到 Vacation 中的 main.m。

- 10. 为确保前面的步骤已生效，单击项目窗口工具栏上的 Run 按钮来构建并运行应用程序。

你应该在调试器控制台中看到以下内容：

```
You are about to spend another 100.00
Converting 100.00 US dollars into foreign currency
leaves $900.00
You are about to spend another 100.00
Converting 100.00 US dollars into foreign currency
leaves $800.00
You are about to spend another 100.00
Charging 100.00 in foreign currency leaves $775.00
You are about to spend another 100.00
Charging 100.00 in foreign currency leaves $1750.00
You are about to spend another 200.00
Charging 200.00 in foreign currency leaves $525.00
You are about to spend another 200.00
Charging 200.00 in foreign currency leaves $1450.00
You are about to spend another 300.00
Charging 300.00 in foreign currency leaves $150.00
You are about to spend another 300.00
Charging 300.00 in foreign currency leaves $1000.00
```

很高兴看到应用程序仍然可以正常工作。现在，是时候开始工作了。

你可以在网站 Chapter 11 文件夹中的示例 11A 文件夹中找到完成的项目。

## 创建 Destination 类

如果你一直跟随我，我将扩展你在第一个练习中刚刚完成的内容。如果你希望从你中断处的项目干净副本开始，可以使用网站 Chapter 11 文件夹中的示例 11A 文件夹中找到的项目。

接下来，我希望你按以下方式添加新的 Destination 对象：

- 1. 在项目导航器中选择 Classes 组。
- 这将告诉 Xcode 将新文件放在 Classes 组中。
- 2. 选择 File:New:File（或按 ⌘+N）以打开新文件对话框。
- 3. 在对话框最左侧的列中，在 OS X 下选择 Cocoa，然后在右上角窗格中选择 Objective-C 类模板。单击 Next。

你将看到一个要求提供更多信息的新屏幕。

- 4. 在 Class 字段中输入 Destination，并确保在 Subclass Of 下拉菜单中选择了 NSObject。单击 Next。
- 5. 将新类文件保存在默认位置，然后单击 Create。

现在，让我们来看看设计和实现这个新的 Destination 类。@interface 文件——Destination.h——是类设计所在的位置，其他使用 Destination 类的类将在此找到 Destination 类为其他类提供的内容。

为了充当控制器使用的接口，Destination 类需要声明执行以下操作的方法：

- 从用户界面发送的事务金额中创建 Transaction 对象。
- 返回用户界面需要显示的数据。

在以下部分的列表 11-2 中，你可以看到 Destination 类接口完成了上述两项任务。

### 设计 destination

将列表 11-2 中的粗体代码输入到 Destination.h 文件中。

### 列表 11-2: Destination.h — Destination 设计

```
#import <Foundation/Foundation.h>
@class Budget;
@interface Destination : NSObject
{
    NSString         *country;
    NSMutableArray   *transactions;
    Budget           *theBudget;
}
- (void) createWithCountry: (NSString*) theCountry
        andBudget: (double) budgetAmount
   withExchangeRate: (double) theExchangeRate;
- (void) spendCash: (double) amount;
- (void) chargeCreditCard: (double) amount;
- (double) leftToSpend;
@end
```





你在此类中声明的方法和实例变量将使你能够执行以下操作：

- 1. `createWithCountry:andBudget:withExchangeRate:` 的参数将使你能够使用你要前往的国家（如你所见，在重构代码时，我让你添加可使用的额外功能）、你想要预算的金额以及当前汇率来初始化一个新的 `Destination`。

- 2. 创建之前在 `main` 中创建的 Budget 对象。这是“退出/进入 main”部分的第一个目标。

- 3. 创建并管理一个 `Transaction` 数组。这支持本章前面“退出/进入 main”部分中的第二个目标。

- 4. 使 `main`（控制器代理）能够通过发送 `spendCash:` 和 `chargeCreditCard:` 消息将交易金额发送给 `Destination` 对象。然后，`Destination` 对象又可以创建并管理相应的 `Transaction` 对象，并向它们发送 `spend:` 消息。这是“退出/进入 main”部分中第二个目标的其余部分。

- 5. 使 `main`（通过发送 `leftToSpend` 消息）能够向模型请求其需要交付给代理用户界面的信息。这将显示预算中还剩多少钱。

注意引用其他对象的实例变量——`transactions` 数组和 `theBudget`。这是构成复合对象及其工作方式的模型——使用其他对象来分配工作。

面向对象程序员喜欢将像 `Destination` 这样的复合对象视为与其部分具有“has a”关系。例如，目的地“has a”预算。

现在，是时候来看看如何实现这些方法了。

## 实现这些方法

将清单 11-3 中的粗体代码输入到 `Destination.m` 文件中。

![](img/c8314d682c4965b9dbd970a67d5e0ed1_286_0.png)

### 清单 11-3: Destination.m

```objective-c
#import "Destination.h"

#import "CashTransaction.h"
#import "CreditCardTransaction.h"
#import "Budget.h"
#import "Transaction.h"

@implementation Destination

- (void) createWithCountry: (NSString*) theCountry
        andBudget: (double) budgetAmount
        withExchangeRate: (double) theExchangeRate{
    transactions = [[NSMutableArray alloc]
        initWithCapacity:10];

    theBudget = [Budget new];
    [theBudget createBudget:budgetAmount
        country: theCountry
        withExchangeRate:theExchangeRate];
    NSLog (@"I'm off to %@", theCountry);
}

- (void) spendCash: (double) amount {
    Transaction *aTransaction = [CashTransaction new];
    [aTransaction createTransaction:amount
        forBudget:theBudget];
    [transactions addObject:aTransaction];
    [aTransaction spend];
}

- (void) chargeCreditCard: (double) amount {
    Transaction *aTransaction = [CreditCardTransaction new];
    [aTransaction createTransaction:amount
        forBudget:theBudget];
    [transactions addObject:aTransaction];
    [aTransaction spend];
}

- (double) leftToSpend {
    return [theBudget returnBalance];
}

@end
```

这一切都相当简单直接。它要么是之前在 `main` 中完成的工作，要么是实现新功能的新代码。

此新功能如下：

- - 新方法 leftToSpend：正如我所说，它是为了向用户界面提供显示所需的数据。（这也要求向 Budget 添加一个新方法，如你接下来所见。）

- - 新的 NSLog 语句：

```objective-c
NSLog (@"I'm off to %@", theCountry);
```

Destination 中的此语句不打算成为用户界面的一部分——你只是将其包含在内以跟踪程序执行（我也用它来在第 13 章中说明一些关于内存管理的要点）。它使用我新定义的 country 实例变量。

![](img/c8314d682c4965b9dbd970a67d5e0ed1_288_0.png)

你可能会注意到 Xcode 将 leftToSpend 方法中的一行代码标记为错误。Xcode 是正确的：语句 return [theBudget returnBalance]; 正在尝试向 Budget 对象发送 returnBalance 消息，但你尚未修改 Budget.h 或 Budget.m 文件。Xcode 是你忠实的仆人，指出它看到的是一个错误。你可以安全地忽略此问题，因为接下来我会让你输入对 Budget 的修改。

## 修改 Budget 类

完成 Destination 对象作为模型接口的功能实现需要对 Budget 类进行更改。因为 Destination 对象负责向控制器报告剩余可花费金额，它需要从 Budget 对象获取该金额，因此你需要向 Budget 添加一个名为 returnBalance 的新方法。并且，与将所有代码重构以将所有用户界面功能从模型对象中移出一致，你还需要从 Budget 中删除“用户界面”——即 NSLog 语句。你可以通过执行以下步骤来完成所有这些操作：. .

- 1. 删除 Budget.m 文件中清单 11-4 的粗体、斜体、下划线代码。然后添加粗体代码。

### 清单 11-4: Budget.m

```objective-c
#import "Budget.h"

@implementation Budget

- (void) createBudget: (double) aBudget
withExchangeRate: (float) anExchangeRate {

exchangeRate = anExchangeRate;
budget = aBudget;
}

- (void) spendDollars: (double) dollars {
budget -= dollars;
//NSLog(@"Converting %.2f US dollars into foreign currency leaves $.2f", dollars, budget);
}

- (void) chargeForeignCurrency: (double) foreignCurrency {
exchangeTransaction = foreignCurrency*exchangeRate;
budget -= exchangeTransaction;
//NSLog(@"Charging %.2f in foreign currency leaves $.2f", foreignCurrency, budget);
}

- (double) returnBalance {
return budget;
}

@end
```

- 2. 将清单 11-5 中的粗体代码添加到 Budget.h 文件。

### 清单 11-5: Budget.h

```objective-c
#import <Foundation/Foundation.h>

@interface Budget : NSObject {
float exchangeRate;
double budget;
double exchangeTransaction;
}

- (void) createBudget: (double) aBudget
withExchangeRate: (float) anExchangeRate;
- (void) spendDollars: (double) dollars ;
- (void) chargeForeignCurrency: (double) foreignCurrency;
- (double) returnBalance;
@end
```

## 从 Transaction 对象中删除 UI 类型功能

由于你正在将所有用户界面功能从模型中移出，因此可以删除 CashTransaction 和 CreditCardTransaction 使用的 Transaction 的 trackSpending 消息。你在 `main` 中实现可比功能。

删除清单 11-6 到 11-9 中的粗体、斜体、下划线代码。

### 清单 11-6: Transaction.h

```objective-c
#import <Foundation/Foundation.h>
@class Budget;
@interface Transaction : NSObject {
    Budget *budget;
    NSNumber *amount;
}
- (void) createTransaction: (double) theAmount forBudget: (Budget*) aBudget;
- (void) spend;
//- (void) trackSpending: (double) theAmount;
@end
```

### 清单 11-7: Transaction.m

```objective-c
#import "Transaction.h"
#import "Budget.h"
@implementation Transaction
- (void) createTransaction: (double) theAmount forBudget: (Budget*) aBudget {
    budget = aBudget;
    amount = @( theAmount );
}

- (void) spend {
}

//- (void) trackSpending: (double) theAmount {
//-     NSLog(@"You are about to spend another %.2f",
//-             theAmount);
//- }

@end
```

### 清单 11-8: CashTransaction.m

```objective-c
#import "CashTransaction.h"
#import "Budget.h"

@implementation CashTransaction

- (void) spend {

//[self trackSpending:[amount doubleValue]];
[budget spendDollars:[amount doubleValue]];
}

@end
```

### 清单 11-9: CreditCardTransaction.m

```objective-c
#import "CreditCardTransaction.h"
#import "Budget.h"

@implementation CreditCardTransaction

- (void) spend {

//[super trackSpending:[amount doubleValue]];
[budget chargeForeignCurrency:[amount doubleValue]];
}

@end
```

## 编写新的 main

这就只剩下 `main` 了。正如我所说，那里剩余的功能充当用户界面和控制器的代理。

因为你需要对 `main` 进行的更改非常重大，因此更容易删除 `main` 中的所有内容并从头开始。因此，在 `main.m` 文件中，用清单 11-10 替换 `main`。（请注意，你不再需要 `main` 中那个长长的 #imports 列表，如以下代码所示，因为现在它与模型的唯一接口是通过 `Destination`。）

```objective-c
#import "Budget.h"
#import "Transaction.h"
#import "CashTransaction.h"
#import "CreditCardTransaction.h"
```

### 清单 11-10: Vacation.m 中的新 main 函数

```objective-c
#import <Foundation/Foundation.h>
#import "Destination.h"

int main (int argc, const char * argv[]) {
 Destination* europe = [Destination new];
 NSString* europeText = [[NSString alloc]
 initWithFormat:@"%@, %@Europe"];
 [europe createWithCountry:europeText andBudget:1000.00
 withExchangeRate:1.25];
 Destination* england = [Destination new];
 NSString* englandText = [[NSString alloc]
 initWithFormat:@"%@, %@England"];
 [england createWithCountry:englandText andBudget:2000.00
 withExchangeRate:1.50];

 for (int n = 1; n < 2; n++) {
 double transaction = n*100.00;
 NSLog(@"Sending a %.2f cash transaction", transaction);
 [europe spendCash:transaction];
 NSLog(@"Remaining budget %.2f", [europe leftToSpend]);
 NSLog(@"Sending a %.2f cash transaction", transaction);
 [england spendCash:transaction];
 NSLog(@"Remaining budget %.2f", [england leftToSpend]);
 }

 int n = 1;
```





## 清单 11-10（续）

```
while (n < 4) {
    double transaction = n*100.00;
    NSLog(@"Sending a %.2f credit card transaction",
        transaction);
    [europe chargeCreditCard:transaction];
    NSLog(@"Remaining budget: %.2f", [europe leftToSpend]);
    NSLog(@"Sending a %.2f credit card transaction",
        transaction);
    [england chargeCreditCard:transaction];
    NSLog(@"Remaining budget: %.2f", [england leftToSpend]);
    n++;
}
return 0;
}
```

我想回顾一下你在 main 中添加新代码时到底做了什么：

- 1. 你首先创建了目标对象：

```
Destination* europe = [Destination new];
```

一个有趣的地方是你创建用作参数的国家字符串的方式：

```
NSString* europeText = [[NSString alloc]
    initWithFormat:@"%@", @"Europe"];
```

这会将一个新字符串初始化为格式化操作的结果，就像你在 NSLog 语句中一直做的那样，只不过这里我创建了一个真正的 NSString 对象，用作 createWithCountry:andBudget:withExchangeRate: 中的 country 参数。你有其他创建字符串的方法，但在编写代码以显示程序在执行前可能不知道的信息时，你会相当频繁地使用 initWithFormat:。

- 2. 然后你初始化了欧洲的 Destination 对象，并创建并初始化了英格兰的 Destination 对象：

```
[europe createWithCountry:europeText
    andBudget:1000.00 withExchangeRate:1.25];
Destination* england = [Destination new];
NSString* englandText = [[NSString alloc]
    initWithFormat:@"%@", @"England"];
[england createWithCountry:englandText
    andBudget:2000.00 withExchangeRate:1.50];
```

- 3. 然后你向 Destination 对象发送了一些交易金额。请注意，你不再创建 Transaction 对象，而是直接发送交易金额：

```
[europe spendCash:transaction];
...
[england chargeCreditCard:transaction];
```

- 4. 你添加了 NSLog 语句来“模拟”用户界面行为。第一个 NSLog 会让你知道用户将输入一笔交易。第二个 NSLog 充当向用户显示更新后预算信息的替代品。它使用新的 leftToSpend 方法。当你创建控制器时，你会看到 spendCash: 和 chargeCreditCard: 是控制器用于向模型发送数据的方法，而 leftToSpend 方法将用于从模型请求数据。

要确保这能正常工作，请单击项目窗口工具栏上的 Run 按钮来构建并运行应用程序。

你应该在调试器控制台中看到以下内容：

```
I'm off to Europe
I'm off to England
Sending a 100.00 cash transaction
Remaining budget 900.00
Sending a 100.00 cash transaction
Remaining budget 1900.00
Sending a 100.00 credit card transaction
Remaining budget 775.00
Sending a 100.00 credit card transaction
Remaining budget 1750.00
Sending a 200.00 credit card transaction
Remaining budget 525.00
Sending a 200.00 credit card transaction
Remaining budget 1450.00
Sending a 300.00 credit card transaction
Remaining budget 1150.00
Sending a 300.00 credit card transaction
Remaining budget 1000.00
```

你可以在网站上的 Example 11B 文件夹中找到完成的项目，该文件夹位于 Chapter 11 文件夹中。

如果我是从头开始设计这个应用程序，而不是把它作为一种向你展示如何用 Objective-C 编程的方式，我实际上也会走到同一个地方。区别在于，我会从一开始就使用这个 Destination 对象。然后我会创建 Destination 需要的 Budget 和 Transaction 对象，而不是拿已经存在的 Budget 和 Transaction 对象并将它们作为 Destination 的一部分。

## 是的，又向前迈出两步，后退一步

你在本章中完成的工作意义重大。你以一种方式重构了代码，这将使在第 17 章添加 iPhone 用户界面和在第 18 章添加 Mac 用户界面变得轻而易举。

然而，你付出了代价——重构代码所需的时间和精力。

![](img/c8314d682c4965b9dbd970a67d5e0ed1_295_0.png)

如前所述，我需要向你展示 Objective-C 编程的机制以及如何使用这些机制来创建应用程序。这意味着，随着你了解得更多，你需要完善应用程序以使用你所发现的内容。

话说公平些，如果我只谈论应用程序设计，我会从一开始就使用 Destination 对象——而且我预计将来，基于你在本章中所发现的内容，你也会这样做。

## 对象的诞生

### 本章内容

- 了解对象是如何创建的
- 了解分配对象的含义
- 了解执行初始化的标准方法
- 使用初始化、超类和子类

到目前为止，你一直是临时进行初始化，
使用诸如下面这样的初始化方法：

```
- (void) createTransaction: (double) theAmount
    forBudget: (Budget *) aBudget;
- (void) createBudget: (double) aBudget
    withExchangeRate: (float) anExchangeRate;
```

然而，存在一种执行初始化的标准方法——它旨在在类层次结构中工作，以确保所有超类和子类都被正确初始化。

在本章中，我将向你展示如何实现这些标准初始化方法。不过，首先，你必须为新对象分配内存，如本章第一节所述。

### 分配对象

在 Objective-C 中创建对象，你必须执行以下操作：

- 1. 为新对象分配内存。
- 2. 初始化新分配的内存，如下一节所述。

分配（alloc）通过从操作系统获取保存对象所有实例变量所需的内存量来启动创建新对象的过程。alloc 消息发送到 NSObject 类，你使用的所有类都派生自该类。但 alloc 方法不仅为对象分配内存，还将其分配的所有内存初始化为 0——所有 int 都是 0，所有 float 都变为 0.0，所有指针都是 nil，对象的 isa 实例变量指向对象的类（这告诉对象它是哪个类的实例）。

好吧，至少这很容易。

### 初始化对象

初始化不是必需的。如果你能接受所有实例变量都初始化为 0 和 nil，那么你不需要做任何事情。但是，如果你的类（或你的超类）有需要初始化为 0 或 nil 以外值的实例变量，你就必须编写某种初始化方法。

初始化方法不必为每个实例变量都包含一个参数，因为有些变量只有在对象存在期间才会变得相关。但是，你必须确保你的对象需要的所有实例变量，包括它完成工作所需的对象，都处于能够使对象响应其收到的消息的状态。

例如，紧接着

```
Destination *europe = [Destination new];
```

我让你编写一个方法

```
- (void) createWithCountry: (NSString*) theCountry
andBudget: (double) budgetAmount
withExchangeRate: (double) theExchangeRate;
```

在该方法中，你创建了一个预算，创建了一个交易数组，并设置了汇率。

事实上，在你这样做之前，你创建的 Destination 对象是无法使用的。

你可能认为初始化的主要工作是，嗯，初始化你的对象（因此得名），但当你有一个超类和子类链时，情况会更复杂。

首先，看看我在清单 12-1 中让你为 CashTransaction 类编写的新初始化器。

## 清单 12-1：CashTransaction 初始化器

```
- (id) initWithAmount: (double) theAmount forBudget:
(Budget*) aBudget {
    if (self = [super initWithAmount: theAmount
        forBudget: aBudget]) {
        name = @"Cash";
    }
    return self;
}
```

按照惯例，初始化方法以缩写 init 开头。（不过，这仅适用于实例方法，而不适用于类方法。）如果方法不带参数，方法名就是 init。如果带有参数，参数标签会跟在 init 前缀之后。例如，你一直使用 initWithCapacity: 方法来初始化 NSMutableArray。如你所见，初始化器的返回类型必须是 id。你将在下一节了解其原因。

CashTransaction 初始化器像这样调用其超类的初始化器：

```
if (self = [super initWithAmount: theAmount
    forBudget: aBudget]) {
```

我将我的新初始化器命名为 initWithAmount: 加上另一个参数（用于 Budget），它完整地描述了我将要初始化的内容。你一直用来初始化事务的 createTransaction:forBudget: 方法中初始化了这两者，这不足为奇。

初始化涉及以下三个步骤：

- 1. 调用超类的 init 方法。
- 2. 初始化实例变量。
- 3. 返回 self。

以下各节将解释每个步骤。





## 调用超类的 init 方法

这是你使用的一般形式：

```
self = [super initWithAmount:theAmount
forBudget:aBudget];
```

如果你对这个有点搞不清楚，或许你会想知道，我花了好几分钟才弄懂这个语句，所以别难过。幸运的是，我现在确实理解了，并且会非常慢慢地向你解释（这正是我希望当初有人为我做的事）。

我从复合语句的简单部分开始，这里我所做的就是调用超类的 init 方法：

```
[super initWithAmount:theAmount forBudget:aBudget]
```

在第 10 章中，你会看到这就是向超类发送消息的方式。

![](img/c8314d682c4965b9dbd970a67d5e0ed1_299_0.png)

在第 10 章中，你还会看到可以使用 self 向超类发送消息，并且我也说过 self 和 super 并不总是可以互换。在这种情况下，你需要小心使用 super，因为发送消息的方法与你想要在超类中调用的方法同名。如果你在这里使用 self，你只是在给自己发送消息，即 CashTransaction 中的 initWithAmount:forBudget: 方法，然后它会再次向自身发送相同的消息……再次向自身发送……再次向自身发送……你明白我的意思。幸运的是，操作系统只会容忍这种情况有限的时间，之后它会变得非常恼怒并终止程序。

请注意，超类的初始化方法总是在子类进行任何初始化之前被调用。你的超类对其超类同样尊重，并做同样的事情。就这样，你从一个超类向上、向上、再向上，一直追溯到 NSObject 的 init 方法。NSObject 的 init 方法什么也不做；它只是返回 self。它的存在是为了建立前面描述的命名约定，它所做的就是返回给其调用者，调用者做完自己的事情后再返回给其调用者，直到回到你这里。

在这种情况下，CashTransaction 的超类是 Transaction，你调用其初始化方法 initWithAmount:forBudget:。如清单 12-2 所示，Transaction 也会调用其超类的 init 方法。但在这种情况下，它只是调用 init（按照惯例），因为其超类是 NSObject。

## 清单 12-2：Transaction 初始化器

```
- (id)initWithAmount: (double)theAmount forBudget:
(Budget*) aBudget {
    if (self = [super init]) {
        budget = aBudget;
        amount = @( theAmount );
        return self;
    }
}
```

接下来，检查这个看起来不同寻常的语句：

```
if (self = [super initWithAmount:theAmount
forBudget:aBudget]) {
```

暂时忽略 if（我保证稍后会回到它）。你所做的是将超类的 init 方法返回的内容赋值给 self。还记得吗，self 是对象中方法可访问的“隐藏”变量，它指向实例变量（如果对此不清楚，请参阅第 6 章的讨论）。因此，self 看起来应该是你从分配步骤中得到的任何东西。嗯，是的也不是。大多数时候，答案是肯定的；但有时答案是否定的，这可能是一件大事，也可能不是。所以，来看看可能性。

当你调用超类的初始化方法时，可能会发生三种情况之一：

- 你得到你期望的对象。大多数时候，情况正是如此，你就可以继续前进。对于你在这一部分（本书）中正在处理的类——即你对整个层次结构拥有控制权的类，例如你当前正在处理的 Transaction 类——情况始终如此。

- 你得到一个不同的对象类型。得到不同的对象类型是某些框架类可能发生的情况，但这里不是问题。即使发生这种情况，如果你遵循规则（如果你不是制定规则的人，这是个好主意），你甚至不会在意。

你可能会问，为什么呢？嗯，像 NSString 这样的某些框架类实际上是类簇。当你创建这些类之一的对象时，其初始化方法会查看你传递的参数，并返回它认为你需要的对象（说得客气点有点像老大哥，但确实有效）。关于得到不同对象类型的更多内容远远超出了本书的范围。

但如我所说，如果你遵循规则，你不仅不会注意到得到了不同的对象类型，而且也不会在意。正是在这些情况下，我一直向你展示的复合语句格式很重要：

```
SomeClass *aPointerToSomeClass =
[[SomeClass alloc] init];
```

如果你做了以下事情

```
SomeClass *aPointerToSomeClass = [SomeClass alloc];
[aPointerToSomeClass init];
```

init 可能会返回一个不同的指针，而你没有将其赋值给 aPointerToSomeClass。如果你随后向该对象发送消息，你就会大吃一惊。这也是为什么初始化器的返回类型需要是 id（指向对象的指针），而不是你正在处理的特定类。

- 你得到 nil 返回。

当然，一种可能性是你只是内存耗尽或系统遭遇某些灾难，在这种情况下你就大麻烦了。虽然你可能能做一些事情，但那些不是胆小者或初学者该做的，所以我暂时跳过。

得到 nil 返回实际上解释了那个看起来如此令人困惑的语句：

```
if (self = [super initWithAmount:theAmount
forBudget:aBudget]) {
```

当返回 nil 时，会发生两件事：self 被赋值为 nil，这作为副作用导致 if 语句被求值为 NO。结果，包含你本应用于初始化子类的语句的代码块永远不会被执行。

## 初始化实例变量

初始化实例变量，包括创建你需要的对象，可能是你所认为的初始化内容。请注意，你在超类的初始化之后初始化实例变量，你可以在清单 12-1 和 12-2 中看到这一点。等到超类完成其初始化后再进行，这给了你实际更改超类在初始化中可能拥有的内容的机会，更重要的是，它使你能够在知道你继承的内容已初始化并准备好使用的情况下执行初始化。

在 CashTransaction 的 initWithAmount:forBudget: 初始化器中，所做的只是用事务类型初始化超类（Transaction）的 name 实例变量：

```
name = @"Cash";
```

## 返回 self

在本章前面的“调用超类的 init 方法”部分中，self = 语句确保 self 被设置为你从超类初始化器得到的任何对象。在初始化变量的代码块之后，你会发现

```
return self;
```

无论你从调用超类初始化器中得到什么，在初始化方法中，你都需要将 self 设置为该值，然后将其返回给调用方法。调用你类的初始化器的方法可能是你代码中另一部分正在创建你类实例的方法。或者，它可能是一个正在初始化自身并调用其超类初始化器的子类，以确保当子类对象需要时其数据已准备就绪。

在实例化新对象时，你最好确定返回 nil 是否是对你请求的非致命响应（如果是，则针对它进行编码）。在本书中，答案始终是否定的，框架对象通常也是如此。在这个示例中

```
theBudget = [[Budget alloc] initWithAmount:budgetAmount withExchangeRate:theExchangeRate];
```

得到 nil 返回是我可怜的应用程序无法处理的，并表明我陷入了非常深的麻烦。

清单 12-3 到 12-11 显示了你需要进行的修改，以最终以常规方式实现初始化器。你将删除一直在使用的初始化器，并创建正确的 init... 结构，这将使你能够更轻松地初始化可能添加到现有类的新实例变量，同时确保在添加新超类或子类时能够正确执行初始化。




如果你一直跟随我，我扩展了你在第 11 章中所做的内容。如果你希望从你离开的地方开始使用项目的干净副本，可以使用第 12 章“开始”文件夹中网站上的项目，该文件夹位于第 12 章文件夹中。

由于你需要做的更改非常具体，我仅在清单 12-3 到 12-8 的每个文件中，使用粗体、斜体和下划线标注需要删除的内容，使用粗体标注需要添加的内容。（请务必注意 Transaction.h 中新的实例变量名称。）

## 清单 12-3: Budget.h

```
//-- (void) createBudget: (double) aBudget
    withExchangeRate: (float) anExchangeRate;
- (id) initWithAmount: (double) aBudget
    withExchangeRate: (double) anExchangeRate ;
```

## 清单 12-4: Budget.m

```
//-- (void) createBudget: (double) aBudget
    withExchangeRate: (float) anExchangeRate(
//-- exchangeRate = anExchangeRate;
// budget = aBudget;
//--
- (id) initWithAmount: (double) aBudget
    withExchangeRate: (double) anExchangeRate {
    if (self = [super init]) {
        exchangeRate = anExchangeRate;
        budget = aBudget;
    }
    return self;
}
```

## 清单 12-5: Transaction.h

```
@interface Transaction : NSObject
{
    NSString *name;
    Budget *budget;
    NSNumber *amount;
}
//-- void) createTransaction: (double) theAmount
    forBudget: (Budget *) aBudget;
- (id) initWithAmount: (double) theAmount
    forBudget: (Budget *) aBudget;
```

## 清单 12-6: Transaction.m

```
//- (void) createTransaction: (double) theAmount
//    forBudget: (Budget*) aBudget {
//    // budget = aBudget;
//    // amount = theAmount;
// }

- (id) initWithAmount: (double) theAmount
    forBudget: (Budget*) aBudget {
    if (self = [super init]) {
        budget = aBudget;
        amount = @(theAmount);
    }
    return self;
}
```

## 清单 12-7: CashTransaction.m

```
- (id) initWithAmount: (double) theAmount
    forBudget: (Budget*) aBudget {
    if (self = [super initWithAmount:theAmount
        forBudget:aBudget]) {
        name = @"Cash";
    }
    return self;
}
```

## 清单 12-8: CreditCardTransaction.m

```
- (id) initWithAmount: (double) theAmount
    forBudget: (Budget*) aBudget {
    if (self = [super initWithAmount:theAmount
        forBudget:aBudget]) {
        name = @"Credit card";
    }
    return self;
}
```

你可能已经注意到，我没有让你在 @interface 文件中为 CashTransaction 或 CreditCardTransaction 的初始化方法添加方法声明。这是因为初始化方法 — initWithAmount:forBudget: — 与超类 Transaction 中声明的方法相同。Objective-C 知道超类中声明的方法，因此当你在子类中实现一个相同的方法（可能是为了进行一些额外的初始化）时，Objective-C 会做正确的事。

由于 Destination 类和 main 的更改稍微复杂一些，我将所有代码包含在清单 12-9 到 12-11 中。

## 清单 12-9: Destination.h

```
#import <Foundation/Foundation.h>
@class Budget;
@interface Destination : NSObject {
    NSString        *country;
    NSMutableArray  *transactions;
    Budget          *theBudget;
}
//- (void) createWithCountry: (NSString*) theCountry
//    andBudget: (double) budgetAmount
//    withExchangeRate: (double) theExchangeRate;
- (id) initWithCountry: (NSString*) theCountry
//    andBudget: (double) budgetAmount
//    withExchangeRate: (double) theExchangeRate;
- (void) spendWithTransaction: (double) aTransaction;
- (void) chargeCreditCard: (double) aTransaction;
- (double) leftToSpend;
@end
```

## 清单 12-10: Destination.m

```
#import "Destination.h"
#import "CashTransaction.h"
#import "CreditCardTransaction.h"
#import "Budget.h"
#import "Transaction.h"
@implementation Destination
//- (void) createWithCountry: (NSString*) theCountry
//    andBudget: (double) budgetAmount
//    withExchangeRate: (double) theExchangeRate{
// transactions = [[NSMutableArray alloc]
//    initWithCapacity: 10];
// theBudget = [Budget new];
// [theBudget createBudget:budgetAmount withExchangeRate
//    theExchangeRate];
// exchangeRate = theExchangeRate;
// country = theCountry;
// NSLog (@"I'm off to %@", theCountry);
//}

- (id) initWithCountry: (NSString*) theCountry andBudget:
    (double) budgetAmount withExchangeRate:
    (double) theExchangeRate {
    if (self = [super init]) {
    transactions = [[NSMutableArray alloc]
    initWithCapacity:10];
    theBudget = [[Budget alloc]
    initWithAmount:budgetAmount withExchangeRate:
    theExchangeRate];
    country = theCountry;
    NSLog(@"I'm off to %@", theCountry);
    }
    return self;
    }

- (void) spendCash:(double)amount{
    //Transaction *aTransaction = [CashTransaction new];
    //[aTransaction createTransaction:amount forBudget:theBudget];
    Transaction *aTransaction = [[CashTransaction alloc]
    initWithAmount:amount forBudget:theBudget];
    [transactions addObject:aTransaction];
    [aTransaction spend];
    }

- (void) chargeCreditCard: (double) amount{
    //Transaction *aTransaction = [CreditCardTransaction new];
    //[aTransaction createTransaction:amount
    forBudget:theBudget];
    Transaction *aTransaction = [[CreditCardTransaction alloc]
    initWithAmount:amount forBudget:theBudget];
    [transactions addObject:aTransaction];
    [aTransaction spend];
    }

- (double ) returnBalance {
    return [theBudget returnBalance];
    }

@end
```

## 清单 12-11: main in main.m

```
#import <Foundation/Foundation.h>
#import "Destination.h"
int main (int argc, const char * argv[]) {
    //Destination* europe = [Destination new] ;
    NSString* europeText = [NSString alloc]
        initWithFormat:@"%@, %@", @"Europe",
        withExchangeRate:1.25];
    //[europe createWithCountry:europeText andBudget:1000.00
    //    withExchangeRate:1.25];
    Destination* europe = [Destination alloc]
        initWithCountry:europeText andBudget:1000.00
        withExchangeRate:1.25];
    //Destination* england = [Destination new] ;
    NSString* englandText = [NSString alloc]
        initWithFormat:@"%@, %@", @"England",
        withExchangeRate:1.50];
    //[england createWithCountry:englandText andBudget:2000.00
    //    withExchangeRate:1.50];
    Destination* england = [Destination alloc]
        initWithCountry:englandText andBudget:2000.00
        withExchangeRate:1.50];
    for (int n = 1; n < 2; n++) {
        double transaction = n*100.00;
        NSLog (@"Sending a %.2f cash transaction",
            transaction);
        [europe spendCash:transaction];
        NSLog(@"Remaining budget %.2f", [europe leftToSpend]);
        NSLog (@"Sending a %.2f cash transaction",
            transaction);
        [england spendCash:transaction];
        NSLog(@"Remaining budget %.2f", [england
            leftToSpend]);
    }
    int n = 1;
    while (n < 4) {
        double transaction = n*100.00;
        NSLog(@"Sending a %.2f credit card transaction",
            transaction);
        [europe chargeCreditCard:transaction];
        NSLog(@"Remaining budget %.2f", [europe leftToSpend]);
        NSLog(@"Sending a %.2f credit card transaction",
            transaction);
        [england chargeCreditCard:transaction];
        NSLog(@"Remaining budget %.2f", [england
            leftToSpend]);
        n++;
    }
    return 0;
}
```

要确保此操作成功，请单击项目窗口工具栏上的“运行”按钮来构建并运行应用程序。

你应该在调试器控制台中看到以下内容。此输出应与前一个示例中的输出相同：

```
I'm off to Europe
I'm off to England
Sending a 100.00 cash transaction
Remaining budget: 900.00
Sending a 100.00 cash transaction
Remaining budget: 1900.00
Sending a 100.00 credit card transaction
Remaining budget: 775.00
Sending a 100.00 credit card transaction
Remaining budget: 1750.00
Sending a 200.00 credit card transaction
Remaining budget: 525.00
Sending a 200.00 credit card transaction
Remaining budget: 1450.00
Sending a 300.00 credit card transaction
Remaining budget: 150.00
Sending a 300.00 credit card transaction
Remaining budget: 1000.00
```

## 指定初始化器

每个类可以有多个初始化器。在一个类中有多个初始化器后，根据 Cocoa 约定，你需要指定一个作为指定初始化器。这个指定初始化器通常是执行最多初始化工作的那个，并且负责调用超类的初始化器。由于这个初始化器完成的工作最多，同样按照约定，其他初始化器需要在必要时使用适当的默认值调用它。

虽然你将来需要进一步探讨这个主题，但它实际上属于框架范畴，因此超出了本书的范围。




## Chapter 13

## Getting a Handle on Memory Management

### In This Chapter

- Understanding memory management
- Using Automatic Reference Counting (ARC)
- Converting older projects to use ARC

In Chapter 12, I explain object allocation and initialization. You start with `alloc` and `init`. It is `alloc`, if you remember, that sets aside some memory for the object and returns a `pointer` to that memory. This is important to keep in mind because the memory used by this object cannot be used for any other purpose while that object is still in use by some part of your program. If your computer had an infinite amount of memory available for your program to use, this wouldn’t be a problem. But it doesn’t, and so your program needs to manage the memory it allocates — and your program must free up that memory when it’s no longer needed.

Managing the memory allocated for your objects used to be one of the few real hassles in programming with Objective-C. But now there’s a new feature available that removes all the problems that your code could encounter by managing memory in code. Both iOS and Mac OS X applications can take advantage of `Automatic Reference Counting (ARC)`. But a word to the wise: Even if you want to program using ARC, read through this chapter anyway because it really will help solidify your understanding of pointers and objects and what gets passed when you include objects as arguments in messages.

Memory management is not glorious, but it trumps cool in an application. In fact, memory management is probably the single most vexing thing about iOS and Mac OS X programming. It has made countless programmers crazy, and I can’t stress enough how important it is to build memory management into your code from the start. Take it from me, retrofitting can be a nightmare, and I still have dreams where “Hell” is having to go back through an infinite

![](img/c8314d682c4965b9dbd970a67d5e0ed1_310_0.png)

number of lines of code and retrofit memory management code. And if you want to survive Apple's App Store reviewers, your apps need to manage their memory responsibly.

Xcode comes with a feature that makes converting older code to use ARC much easier than walking through each line of code, and I show you how to do that later in this chapter.

## Raising and Terminating Responsible Objects

What with everything else going on, managing memory can be a real challenge, not only to someone new to programming but also to those of us with many lines of code under our belts. Allocating memory when you need it isn't that hard. It is realizing that you don't need an object anymore and then releasing the memory back to the operating system that can be a challenge. If you don't do that, and your program runs long enough, eventually you run out of memory (sooner on an iOS device than a Mac for a variety of reasons — see the upcoming sidebar, “The iOS challenge”) and your program will come crashing down. Long before that you may even notice system performance approaching “molasses in February — outdoors in Hibbing, Minnesota.” Oh, and by the way, if you do free an object (memory) and that object is still being used, you have “London Bridge Is Falling Down” as well. Now, if you created a giant application and run out of memory while all the objects you created are being used, that's one issue, and one I'm not going to deal with here. But if you run out of memory because you have all these objects floating around that no one is using, that's another thing, and it's known as a memory leak.

Now that you've heard about the bad things that can happen with poor memory management, it's time to talk about the things you can do to make managing your app's memory easy. Living the good life with your objects means enabling ARC for your project. ARC makes memory management so easy that it's almost forgotten you need to do it. There are some rules you will have to follow to make sure that you are correctly taking advantage of ARC. But they're pretty easy, and obeying them makes it easier for you to focus on the features of your applications without spending time making sure that all your objects are being managed properly.

## The iOS challenge

Although iOS devices and the Mac both use what is known as virtual memory, unlike the Mac, virtual memory in an iOS device is limited to the actual amount of physical memory. This is because when it begins to run low on memory, iOS frees memory pages that contain read-only content (such as code), where all it has to do is load “the originals” into memory when they’re needed. It doesn’t, like the Mac OS, temporarily store “changeable” memory (such as object data) to the disk to free up space and then read the data back later when it’s needed. This state of affairs limits the amount of memory available.

## Understanding the object life cycle

In the preceding chapter, you find out how to allocate and initialize objects by using a combination of alloc and init. Many objects that you allocate stay around for the duration of your program, and for those objects, all you have to do is, well, nothing really. When your program terminates, they are deallocated, and the memory is returned to the operating system.

But some objects you use for a while to get your money’s worth, and then you’re done with them. When you are done with them, you should return the memory allocated to them back to the OS so that it can allocate that memory for new objects. This is the scenario that can cause problems.

Start by looking at how memory management works.

In Objective-C 2.0 (as opposed to earlier versions), you can manage memory in two ways:

- **Reference counting:** You are the one responsible for doing your part in keeping the system up-to-date on whether an object is currently being used.
- **Automatic Reference Counting:** The compiler takes all the responsibility and does all the work to free up memory when it’s no longer needed.

I cover reference counting first so that you understand what’s actually happening behind the scenes. However, by using ARC, you’ll find almost no need to use reference counting in your projects, unless you’re using code from a project that didn’t or couldn’t take advantage of ARC when it was first created. I cover how to convert older projects to use ARC in the section “Converting Non-ARC Code to ARC.”

## Understanding Reference Counting

Using ARC for all the projects you start from scratch makes managing your objects’ memory very easy. However, there may come a time when you encounter legacy code — Objective-C modules that were originally crafted before ARC. You’ll even find some of this code at the Apple developer website in the Sample Code. Apple does a great job of trying to keep its examples up-to-date, but you may come across that one example that your application just cannot do without, and it’s the one for which Apple hasn’t provided an ARC version. In this section, I give you instruction about manual memory management so you understand exactly what the retain, release, and autorelease methods are all about. This section is all about reference counting, which is how an Objective-C application keeps track of whether an object is still being used by some code, somewhere in your application.

## Managing memory, retro-style

In many ways, Objective-C is like the coolest guy in your school, who now makes a seven-figure income bungee jumping and skateboarding during the summers while snowboarding around the world in the winter.

In other ways, though, Objective-C is like the nerd in your class who grew up to be an accountant and reads the Financial Times for fun. Memory management falls into this category.

In fact, manual memory management is simply an exercise in counting. To manage its memory, Objective-C (actually Cocoa) uses a technique known as reference counting. Every object has its own reference count, or retain count. When an object is created via alloc or new — or through a copy message, which creates a copy of an object, but has some subtleties beyond the scope of this book — the object’s retain count is set to 1. As long as the retain count is greater than 0, the memory manager assumes that someone cares about that object and leaves it alone. It is your responsibility to maintain reference count by directly or indirectly increasing the retain count when you are using an object, and then decreasing it when you are finished with it. When the retain count goes to 0, Cocoa assumes that no one needs it anymore. Cocoa automatically sends the object a dealloc message, and after that, its memory is returned to the system to be reused. As part of your responsibility for manual memory management, you may need to override dealloc to release any related resources that the object being deallocated might have allocated.

![](img/c8314d682c4965b9dbd970a67d5e0ed1_313_0.png)

Never invoke dealloc directly — Cocoa sends the dealloc message to your object at the right time.





现在来看一个示例。在 Vacation 项目的 `main.m` 中，你创建一个字符串对象，然后在创建目标对象时将其作为参数传入 `init` 方法，如下所示：

```
NSString * englandText = [[NSString alloc]
    initWithFormat:@"%@", @"England"];
Destination * england = [[Destination alloc]
    initWithCountry:englandText andBudget:2000.00
    withExchangeRate:1.50];
```

我将在本节稍后解释为什么需要使用 `alloc` 和 `init` 来创建 `englandText`，正如我在第 11 章中承诺过的那样。

The `Destination` object remains around until the program is terminated. At that point, everything gets deallocated, so no problem and no real (although some potential) memory management issues exist.

`Destination` 对象会一直存在，直到程序终止。此时，所有内容都会被释放，因此没有问题，也没有真正的（尽管有些潜在的）内存管理问题。

But what happens if I decide sometime along the way on my trip not to go to England after all. I really have always wanted to go to Antarctica, and an opportunity to hitch a ride on a rock star's private jet presents itself, so bye-bye England, and hello Ushuaia, Tierra del Fuego, Argentina.

但是，如果我在旅途中某个时候决定不去英国了呢？我一直很想去南极洲，而搭乘摇滚明星私人飞机的机会出现了，所以再见英国，你好，阿根廷火地岛乌斯怀亚。

Before I take off, however, I want to do one thing, besides send for my long underwear, which I left safely packed away at a friend's house in Minneapolis. I need to delete England as a destination, freeing that budget money, and create a new destination — Antarctica.

不过，在起飞之前，除了派人去取我明尼苏达州朋友家安全打包好的长内衣之外，我还想做一件事。我需要删除英国作为目的地，释放那笔预算资金，并创建一个新目的地——南极洲。

As I said earlier, when you are doing memory management, it is your responsibility to keep Cocoa informed about your usage of objects, so if you don't need an object any longer, you send it a `release` message:

正如我之前所说，在进行内存管理时，你有责任让 Cocoa 了解你对对象的使用情况，因此如果你不再需要某个对象，就向它发送 `release` 消息：

```
[england release];
```

release does not deallocate the object!

`release` 并不会释放对象！

Let me say that again — release does not deallocate the object!

让我再说一遍——`release` 并不会释放对象！

All `release` does is decrement the retain count by 1. This is very important to keep in mind because although one method or object in your application may no longer need an object, it still may be needed by another method or object in your program. That's why you don't `dealloc` it yourself, trusting Cocoa to manage the retain count for you. But it is your job (and I repeat myself a lot here to make sure that you understand this) to keep Cocoa informed of your object by using the `release` message.

`release` 所做的只是将保留计数减 1。这一点非常重要，因为虽然你的应用程序中的某个方法或对象可能不再需要某个对象，但你的程序中的另一个方法或对象可能仍然需要它。这就是为什么你不自己 `dealloc` 它，而是信任 Cocoa 为你管理保留计数。但你的工作（我在这里反复强调，以确保你理解这一点）是通过使用 `release` 消息让 Cocoa 了解你的对象。

Well that's cool, and being a good citizen, the `england` object wants to release all its objects in its `dealloc` method. No problem here, one would think. `Destination` has instance variables pointing to the objects it uses:

那很好，作为一个好公民，`england` 对象希望在其 `dealloc` 方法中释放其所有对象。乍一看，这里没有问题。`Destination` 拥有指向其使用的对象的实例变量：

![](img/c8314d682c4965b9dbd970a67d5e0ed1_314_0.png)

```
NSString* country;
double exchangeRate;
NSMutableArray *transactions;
Budget* theBudget;
```

So in the dealloc method that is invoked before the OS deallocates the Destination object, those other objects can be released:

因此，在操作系统释放 Destination 对象之前调用的 dealloc 方法中，可以释放那些其他对象：

```
- (void) dealloc {
	[transactions release];
	[country release];
	[theBudget release];
	[super dealloc];
}
```

Although you don't have to release the exchangeRate because it is not an object, do you really want to release all those other objects? What if other objects in your program still need to use those objects? Actually, taking that into account is very easy, as long as you follow the rules.

虽然你不必释放 exchangeRate，因为它不是对象，但你真的想释放所有那些其他对象吗？如果你的程序中的其他对象仍然需要使用那些对象怎么办？实际上，只要遵循规则，考虑到这一点非常容易。

As I said earlier, when you create an object by using alloc or new, or through a copy message, the object's retain count is set to 1. So you are cool. In fact, whenever you create an object like that, your solemn responsibility is to release it when you are done. There is a flip side to this coin, however: If you are using an object, a pointer to it is sent to you as an argument in a message, as is the case for the NSString object in the following code:

正如我之前所说，当你使用 alloc 或 new 创建对象，或通过 copy 消息创建对象时，该对象的保留计数会被设置为 1。所以你没问题。事实上，每当你这样创建对象时，你庄严的责任就是在使用完毕后将其释放。然而，这枚硬币还有另一面：如果你正在使用一个对象，其指针作为消息的参数发送给你，就像下面代码中的 NSString 对象一样：

```
Destination *england = [[Destination alloc]
	initWithCountry:englandText andBudget:2000.00
	withExchangeRate:1.50];
```

Then it is also your responsibility to increment the retain count by sending it the retain message, as you can see in bold code in the following implementation of the initWithCountry:andBudget:withExchangeRate: method:

那么，你的责任也是通过向其发送 retain 消息来增加保留计数，如下面 initWithCountry:andBudget:withExchangeRate: 方法的实现中粗体代码所示：

```
- (id) initWithCountry: (NSString*) theCountry andBudget: (double) budgetAmount withExchangeRate: (double) theRate {
	if (self = [super init]) {
		transactions = [[NSMutableArray alloc]
			initWithCapacity:10];
		theBudget = [[Budget alloc]
			initWithAmount:budgetAmount
			withExchangeRate:theExchangeRate];
		exchangeRate = theExchangeRate;
		country = theCountry;
		[country retain];
	}
	return self;
}
```

In this method, the Destination object creates two objects on its own, theBudget and transactions. As a result, the retain count for each is set to 1. It also gets passed a pointer to an NSString object that was created at another time and place. If Destination plans to use that object, it needs to send it the retain message. That way, the retain count is increased by 1. If the creator of that object decides that it no longer needs the object and sends it the release message, the retain count is decremented by 1. But because the Destination object sent it a retain message, the retain count is still greater than 0 — the object lives! The creator of the NSString is freed from the responsibility of having to know anything about what other object is still using the NSString it created and of worrying about when it has to free it.

在这个方法中，Destination 对象自行创建了两个对象：theBudget 和 transactions。因此，每个对象的保留计数都设置为 1。它还接收到一个指向在另一个时间和地点创建的 NSString 对象的指针。如果 Destination 计划使用该对象，它需要向其发送 retain 消息。这样一来，保留计数就会增加 1。如果该对象的创建者决定不再需要该对象并向其发送 release 消息，保留计数就会减 1。但是，因为 Destination 对象向其发送了 retain 消息，保留计数仍然大于 0——对象存活！NSString 的创建者从了解其他对象是否仍在使用其创建的 NSString 以及何时需要释放它的责任中解脱出来。

What really does confuse some developers is the concept of retain and release. They worry that releasing an object will deallocate that object. (Note that all release does is tell the memory manager that you are no longer interested in it. The memory manager is the one that makes the life-and-death decision.) New developers sometimes worry that as a creator, they have to be concerned about others using their objects. In reality, it is your job to simply follow the memory management rules.

真正让一些开发者困惑的是 retain 和 release 的概念。他们担心释放对象会释放该对象。（请注意，release 所做的只是告诉内存管理器你不再关心它。内存管理器才是做出生死决定的人。）新开发者有时会担心，作为创建者，他们必须关心其他人是否在使用他们的对象。实际上，你的工作只是遵循内存管理规则。

Here's the fundamental rule of manual memory management:

以下是手动内存管理的基本规则：

You are responsible for releasing any object that you create when using a method whose name begins with alloc or new or contains copy, or if you send it a retain message. You can do that by sending it a release or autorelease message (which I explain shortly). In Applespeak, if you create an object by using any of these four messages, you are said to own the object (objects are allowed to have more than one owner — talk about how to use terminology to really make things confusing).

你有责任释放任何你使用以 alloc 或 new 开头、或包含 copy 的方法名创建的对象，或者你向其发送 retain 消息的对象。你可以通过向其发送 release 或 autorelease 消息来做到这一点（我稍后会解释）。在 Apple 术语中，如果你使用这四条消息中的任何一条创建对象，则被认为拥有该对象（对象允许有多个所有者——说说术语的使用如何让事情变得真正令人困惑）。

That's it, with corollaries of course:

就是这样，当然还有推论：

If you want to continue to use an object outside the method it was received in, save a pointer to it as an instance variable, as you just did with the NSString object. Then you must send the object the retain message. In Applespeak, this means that you are now an owner of the object.

如果你想在接收对象的方法之外继续使用该对象，请将其指针保存为实例变量，就像你刚才对 NSString 对象所做的那样。然后你必须向该对象发送 retain 消息。在 Apple 术语中，这意味着你现在是该对象的所有者。

In general, somewhere in your code, you should have a release for every statement that creates an object by using alloc or new, or contains copy or sends a retain message.

一般来说，在你的代码中某处，每个使用 alloc 或 new 创建对象、或包含 copy 或发送 retain 消息的语句都应该有一个对应的 release。

I now explain why I have you create a string object in the Chapter 11 section “Coding the New main” when you initialize a Destination object. I could have had you code it this way:

我现在解释为什么我在第 11 章“编写新 main”部分让你在初始化 Destination 对象时创建一个字符串对象。我本可以让你这样编写代码：

```
Destination* england = [[Destination alloc]
	initWithCountry: @"England" andBudget: 2000.00
	withExchangeRate: 1.50];
```

## Using ARC

## 使用 ARC

You create a project to use ARC when you tell Xcode to create a new project for you. You can see this in Figure 13-1, which is similar to Figure 2-20 in Chapter 2.

当你要求 Xcode 为你创建新项目时，你会创建一个使用 ARC 的项目。你可以在图 13-1 中看到这一点，它类似于第 2 章中的图 2-20。

![](img/c8314d682c4965b9dbd970a67d5e0ed1_317_0.png)

Figure 13-1: ARC enabled for a new Xcode project

图 13-1：为新 Xcode 项目启用 ARC

Every new project you create with ARC enabled takes advantage of ARC’s ability to manage the memory your code allocates. As I mention previously in this chapter, there are some rules you need to obey while writing code when using ARC. These rules are

你使用 ARC 启用创建的每个新项目都利用 ARC 管理代码分配内存的能力。正如我之前在本章中提到的，使用 ARC 编写代码时需要遵守一些规则。这些规则是

- Do not send retain, release, or autorelease messages to your objects.
- Do not store pointers to Objective-C objects in C structures (structs).
- Inform the compiler about ownership when using Core Foundation-style objects.

- 不要向你的对象发送 retain、release 或 autorelease 消息。
- 不要在 C 结构体（structs）中存储 Objective-C 对象的指针。
- 使用 Core Foundation 风格的对象时，向编译器说明所有权。





- 使用 @autoreleasepool 关键字标记自动释放块的开始。
- 遵循命名约定。

我将在接下来的内容中逐一介绍这些规则。

## 规则 1：不要向你的对象发送 retain、release 或 autorelease 消息

当应用程序自行管理引用计数时，会使用这三条消息，如“理解引用计数”部分所述。只有在使用为预 ARC 应用程序编写的代码时，你才真的可能会遇到这条规则的问题。但这是这组规则中最重要的一条：它是最容易遵循的一条，也是你最可能遇到的一条。这些消息（继承自 NSObject）各自执行管理对象内存的功能。如果你的项目未使用 ARC，你会在应用程序生命周期内创建向对象发送这些消息的代码。这种编程形式要求你手动管理内存，而不是通过 ARC 自动管理。使用 ARC 时，不允许使用这些消息——编译器会将它们标记为错误，如图 13-2 所示。

![](img/c8314d682c4965b9dbd970a67d5e0ed1_318_0.png)

图 13-2：尝试向 ARC 托管对象发送 release 消息。

在第 10 章中，我将向你介绍继承，它使你能够创建从其超类继承功能的子类。继承的一个特性使你能够创建覆盖超类同名方法的方法。虽然此特性对于创建和扩展类及其子类的功能很有用，但在使用 ARC 的项目中，你绝不能在任何子类中尝试创建名为 retain、release 或 autorelease 的方法。编译器会将它们标记为错误。

## 规则 2：不要在 C 结构体（structs）中存储 Objective-C 对象的指针

当你的代码创建一个对象时，编译器会返回指向该对象在内存中的指针。你可以像使用任何其他指针一样使用这个指针，包括将其存储为包含指针类型成员元素的 C 结构体的一部分。但是，在启用 ARC 时这样做会使 ARC 的工作变得不可能，因为 ARC 会丢失对指针位置的追踪。编译器会将尝试这样做的代码标记为错误，如图 13-3 所示。

![](img/c8314d682c4965b9dbd970a67d5e0ed1_319_0.png)

图 13-3：结构体中不得有 Objective-C 对象指针。

## 规则 3：使用 Core Foundation 类型对象时向编译器说明所有权

ARC 不会自动管理使用 Core Foundation 框架创建的对象的内存。这些对象有自己的内存管理规则和函数。我没有在本书中让你编写的代码中演示这些示例，但你应该注意，如果你的应用程序创建了这些对象，ARC 不会管理这些对象的内存，你需要使用适当的 Core Foundation 函数自行管理这些对象。

## 规则 4：使用 @autoreleasepool 关键字

@autoreleasepool 关键字是一种编译器指令，用于设置代码以处理内存自动释放的情况。在你的命令行工具项目中，Xcode 在 main.m 中创建了如下初始代码：

```c
int main( int argc, const char * argv[] )
{
    @autoreleasepool {
    // insert code here...
    NSLog(@"Hello, World!");
    }
    return 0;
}
```

从现在起，你应该保留 @autoreleasepool { ... } 结构。在你自己的代码中使用 @autoreleasepool 超出了本书的范围。

## 规则 5：遵循命名约定

启用 ARC 时，编译器会检查你的代码并应用一些规则，以确定方法返回的对象是否已被 retain。为了让你能够告诉编译器返回的对象是否已被 retain，有几种编译器能够理解并审查的方法命名约定，用于指示返回对象的状态。编译器假设，名称以以下单词之一开头的方法正在返回已被 retain 的对象：

- alloc
- copy
- init
- mutableCopy
- new

因此，只要避免在方法名称中将这些词作为第一个单词，就不会违反规则 5。好吧，这并非始终有效——你无疑会创建以 init 单词开头的方法。只需确保 init 方法返回的对象已被 retain 即可——你可以放心，因为你的代码应该在 init 方法实现中执行 [super init]，这最终会导致 NSObject 祖先类中的 init 方法。

最后，你不能将 new 用作 Objective-C 属性名称的开头。我将在第 14 章讨论属性，但举个例子，当你尝试使用以下代码构建启用 ARC 的项目时，会导致错误：

```objc
@interface Budget : NSObject
@property NSDate* newYear;
@end
```

你从编译器看到的错误包含如下文本：

```
property's synthesized getter follows Cocoa naming
convention for returning 'owned' objects
```

如果在应用程序开发过程中遇到此错误，则某个地方有一个命名不正确的属性。

使用 ARC 并避免其一些怪癖就这些了。你绝对应该为所有新项目启用它，你会发现编码变得容易得多，因为你不必担心你创建的对象在代码不再需要它时是否会被释放——编译器会确保向你的代码添加正确的指令，以便发生正确的事情。

## 将非 ARC 代码转换为 ARC

现在你已准备好将构建用于手动内存管理的模块转换为与启用 ARC 的项目配合使用。你会在旧示例代码以及网上或印刷品中的其他示例中遇到此类构建的代码。幸运的是，Xcode 使查找和修复所有手动内存管理问题变得相当容易，以便你的非 ARC 模块可以在 ARC 项目中工作。

如果你想避免下面的所有输入，你可以在网站上第 13 章文件夹的 Start Here 文件夹中找到此项目。

要了解此过程的工作原理，请执行以下步骤：

- 1. 启动 Xcode。
- 2. 从文件菜单中选择新建->项目来创建新项目。
- 3. 在左侧窗格中选择 OS X 下的应用程序，在右侧窗格中选择命令行工具。单击下一步。
- 4. 为项目输入名称——我选择了 NonARCdemo——并取消选中使用自动引用计数复选框，如图 13-4 所示。单击下一步。

![](img/c8314d682c4965b9dbd970a67d5e0ed1_322_0.png)

图 13-4 关闭 ARC。

- 5. 选择一个方便的位置保存项目并单击创建。

你现在已创建了一个不受 ARC 规则约束的 Xcode 项目。

- 6. 从文件菜单中选择新建->文件向项目中添加新类。在右侧窗格中选择 OS X 下的 Cocoa 和 Objective-C 类。单击下一步。

- 7. 为你的类选择名称——我选择了 NonARCClass 以与项目名称保持一致——并确保在子类化自下拉菜单中选择了 NSObject。单击下一步。

- 8. 选择一个方便的位置保存新类文件并单击创建。

你现在应该在项目中拥有 NonARCClass.h 和 NonARCClass.m 文件。

- 9. 将清单 13-1 中显示的粗体代码添加到 NonARCClass.h。
- 10. 将清单 13-2 中显示的粗体代码添加到 NonARCClass.m。

本示例中使用的 NSDate 类是用于日期和时间处理的 Cocoa 类。

## 清单 13-1：NonARCClass.h

```objc
#import <Foundation/Foundation.h>

@interface NonARCClass : NSObject
{
    NSMutableArray *userUrls;
    NSString *favoriteUrl;
    NSDate *lastModified;
}

- (void) addUrl: (NSString *) aUrl;
- (void) setFavoriteUrl: (NSString *) favoriteUrl;
- (NSString *) getFavoriteUrl;
- (NSDate *) getDateLastModified;

@end
```

## 清单 13-2：NonARCClass.m

```objc
#import "NonARCClass.h"

@implementation NonARCClass

- (id) init
{
    if (self = [super init])
    {
        userUrls = [[NSMutableArray alloc] init];
        return (self);
    }
}

- (void) addUrl: (NSString *) aUrl
{
    // no need to retain aUrl
    // the array takes care of it
    [userUrls addObject: aUrl];
}

- (void) setFavoriteUrl: (NSString *) favoriteUrl
{
    // only proceed if favoriteUrl is real
    if (nil != favoriteUrl)
    {
        // first, make sure we keep a copy alive
        [favoriteUrl retain];
        // if we already have a favorite
        if (nil != userFavoriteUrl)
        {
```



```
// make sure we release it
[userFavoriteUrl release];
// second, make sure we keep the new one
userFavoriteUrl = favoriteUrl;
if (nil != lastModified)
{
    // make sure we release any previous NSDate
    [lastModified release];
}
// finally, set lastModified to be now
lastModified = [[NSDate date] retain];
}
- (NSString *) getFavoriteUrl
{
    return (userFavoriteUrl);
}
- (NSDate *) getDateLastModified
{
    return (lastModified);
}
- (void) dealloc
{
    // if we have a favorite,
    // release it
    if (nil != userFavoriteUrl)
    {
        [userFavoriteUrl release];
    }
    // if we're keeping a lastModified
    // release it
    if (nil != lastModified)
    {
        [lastModified release];
    }
    // release the array and it will
    // release all its contents
    [userUrls release];
    // tell our superclass to dealloc
    [super dealloc];
}
@end
```

- 11. 通过从“Product”菜单中选择“Build”来构建项目。

您不应该遇到任何错误，因为代码什么也不做。但现在您将把它转换为使用 ARC。

- 12. 从“Edit”菜单中选择“Refactor” > “Convert to Objective-C ARC”。单击 NonARCdemo 旁边的三角形。

您应该会看到一个类似图 13-5 的面板。Xcode 正在请求您的帮助，以确定要转换哪些模块。

![](img/c8314d682c4965b9dbd970a67d5e0ed1_325_0.png)

图 13-5：选择要转换到 ARC 的代码。

- 13. 单击“Check”按钮。

Xcode 进行一些处理，然后显示“Convert to Automatic Reference Counting”面板，如图 13-6 所示。

![](img/c8314d682c4965b9dbd970a67d5e0ed1_325_1.png)

图 13-6：Xcode 解释转换过程。

- 14. 单击“Next”，让 Xcode 生成更改预览。

Xcode 随后会显示一个面板，供您审查代码中需要更改的部分——在此例中，位于 NonARCClass.m 中——以使您的代码与 ARC 保持一致。图 13-7 显示了这些更改——左侧为“转换后”视图，右侧为“转换前”视图——您可以看到，Xcode 将删除所有使用 release 或 retain 的代码，以及整个 dealloc 方法。

- 15. 单击“Save”，让 Xcode 应用更改。

![](img/c8314d682c4965b9dbd970a67d5e0ed1_326_0.png)

Xcode 可能会询问您是否要在执行转换前对项目进行“快照”，这在进行重大更改前确保有备份很有用。目前，如果 Xcode 确实询问，只需单击“Disable”按钮即可。

这些就是您用来将旧的非 ARC 代码转换为使用 ARC 的步骤。当然，这是一个只有少量 retain 和 release 的简单项目；包含更多模块的大型项目可能更难解决。但您现在知道，Xcode 可以处理将旧项目迁移到使用更可靠、更易于理解的自动引用计数（ARC）。

# 第四部分

## 从语言到应用程序

## 第五波

Rich Tennant 著

![](img/c8314d682c4965b9dbd970a67d5e0ed1_328_0.png)

> “作为一名应用程序开发人员，我从未想过会说这句话，但您的应用需要更多花哨的功能。”

## 在本部分中 ...

在本部分中，您将开始为程序添加更多功能。我将向您介绍如何处理数据，以及扩展程序的更高级方法。

在让所有应用程序功能运行起来后，您可能会急于将其提供给用户使用。在本部分中，您将把应用程序集成到 Mac 和 iOS 设备的用户界面框架中，这些框架使为它们开发应用程序变得非常容易（好吧，好吧，相对容易）。真正令人兴奋的（至少对我来说）是，当您体验到将开发的应用程序直接滑入用户界面是多么容易时。当然，您需要创建用户界面，我会为您提供 Interface Builder 的速成课程，这是一款随 Xcode 附带的工具。构建好界面后，只需添加几行代码，咔嚓一下，您就能运行 iOS 然后是 Mac 应用程序（我还要补充，是相同的应用程序代码，只是有一些微小的用户界面差异）。

这项了不起成就的技术术语是“way cool”。

## 从其他对象获取数据

### 本章内容

- 获取一个对象为另一个对象所需的数据
- 了解声明属性的工作原理
- 了解编译器如何创建访问器
- 识别声明属性对程序的影响
- 使用访问器
- 了解使用声明属性和访问器的最佳方式

在第 11 章中，您重构代码以创建一个 Destination 对象，用于管理模型中需要的其他对象。您将看到 Destination 对象如何通过向其他对象发送消息来使用它们。虽然这些消息大多是为了让对象执行某些操作（例如 spendDollars），但在您实现 Budget 中的 returnBalance 和 Destination 中的 leftToSpend 时，您会发现其中一些消息涉及数据。

这些方法返回的数据存储为实例变量，但正如您所知，一个对象不能也不应该直接访问另一个对象的实例变量（因此才需要这两个方法）。在本章中，我将向您展示从对象获取数据的另一种方式——声明属性——并告诉您一些需要小心处理的事项。

### 从对象获取数据

在改进 Vacation 应用程序时，我需要开始更多地考虑使用该应用程序的实际方面，尤其是在我朝着添加用户界面的道路上迈进时。

让我印象深刻的一点是，整个汇率机制不够健壮。毕竟，货币汇率在一天中经常变化，所以我确实需要一种更新它的方法。至少目前，Budget 拥有汇率，但我无法与 Budget 通信，除非通过 Destination。因此，在决定如何更新汇率之前，我真的需要考虑哪个对象应该拥有汇率。目前，Budget 和 Destination 都有存储汇率的实例变量。

展望未来，我看到会出现一个能够实时获取汇率的汇率对象。当这种情况发生时，您将创建一个由 Destination 对象使用的汇率对象。为做好准备，现在让 Destination 对象拥有汇率是合理的。然后，当您实现汇率对象时，只需对 Destination 对象的代码进行少量更改，而无需更改其他需要知道汇率的对象。它们仍将使用 Destination 来获取汇率，而 Destination 只需转而请求汇率对象执行其指令（无意双关）。现在让 Destination 拥有汇率，将汇率作为 Destination 的实例变量并创建一个可从 main（以及后来的控制器）调用以更新汇率的方法，这说不通。

失去其汇率实例变量给 Budget 带来了问题。Budget 将如何获取计算信用卡交易预算影响所需的汇率？

到现在，您当然知道 Budget 不能，也不应该能够访问 Destination 中的 exchangeRate 实例变量。在面向对象编程中，类的实例变量安全地受到对象墙壁的保护，无法直接访问。访问它们的唯一方法是创建访问器方法，这些方法允许读取（如果需要）对象的特定实例变量并更新。但即使您想直接访问它们，编译器也不会允许，因为正如我在第 6 章中讨论的，其作用域在类中定义为 @protected（默认）。我敢挑战您——自己去试试。

我还想访问 Destination 的国家名称。当我删除一个目的地时，我会给用户一个改变主意的机会——我想能够显示“您确定要从行程中删除该国家吗？”。然而，目前我只是显示目的地国家已被删除。

嗯，我可以编写方法来返回汇率和国家名称，就像我之前在 Budget 中使用 returnBalance 和在 Destination 中使用 leftToSpend 所做的那样，或者我可以使用 Objective-C 2.0 中称为声明属性的功能。当您使用声明属性时，编译器会为您创建访问器方法。




## 使用已声明的属性

你很快就会发现，你会大量使用已声明的属性（大多数人只是称它们为 *属性*）。如果你需要让程序中其他对象可以访问某个实例变量，就需要为该特定实例变量创建访问器方法。

访问器方法实际上是使用 *getter 方法* 获取和使用 *setter 方法* 设置实例变量的值。多年来，程序员不得不自己编写这些方法，或者购买能够替他们完成这项工作的附加工具（通常在程序员频道深夜时段做广告）。负责 Objective-C 的那些好心人在推出带有 *已声明属性* 功能的 Objective-C 2.0 时，来拯救了我们大家。现在，编译器可以根据你在 *属性声明* 中给出的指令，为你编写访问方法。这有点像让班上最聪明的孩子帮你做作业，而你则和朋友们在奶昔店闲逛。

Objective-C 通过在接口文件中使用 `@property` 声明，为你创建 getter 和 setter 方法。与属性关联的 getter 和 setter 方法的默认名称分别是 getter 的 *whateverThePropertyNameIs*（是的，默认 getter 方法名称与属性名称相同）和 setter 的 *setWhateverThePropertyNameIs:*。（你将斜体部分替换为实际的属性名称或标识符。）例如，为 `exchangeRate` 实例变量生成的访问器是 getter 的 `exchangeRate` 和 setter 的 `setExchangeRate:`。

![](img/c8314d682c4965b9dbd970a67d5e0ed1_332_0.png)

## 添加属性

如果你一直跟着我做，我将扩展你在第 12 章中所做的内容。如果你希望从你中断处的项目干净副本开始，可以使用第 14 章文件夹中第 14 章 Start Here 文件夹里的项目。

要为 `Destination` 类声明一些属性，请在 `Destination.h` 中添加粗体代码，并删除 Listing 14-1 中的粗体、斜体、带下划线代码。

## 列表 14-1：向 Destination 类添加属性

```
#import <Foundation/Foundation.h>
@class Budget;
@interface Destination : NSObject {
    NSString* country;
    NSMutableArray *transactions;
    Budget *theBudget;
}
@property (nonatomic, strong) NSString* country;
@property (readwrite) double exchangeRate;
- (id) initWithCountry: (NSString*) theCountry
    andBudget: (double) budgetAmount
    withExchangeRate: (double) theExchangeRate;
- (void) spendCash: (double) aTransaction;
- (void) chargeCreditCard: (double) aTransaction;
- (double) leftToSpend;
@end
```

创建访问器方法是一个简单的过程，通过 @property 声明实现，它告诉编译器为这些变量创建访问器方法。

你刚才就是这么做的——为 country 和 exchangeRate 编写了相应的 @property 声明。这些声明指定了访问器方法的行为方式。我在下一节中会确切解释这意味着什么。

这就是在你的类中使用属性所需做的全部工作。在你的 @interface 文件中声明的每个 @property，Objective-C 在你构建代码时都会为你创建所有访问器方法。

## 实现已声明的属性

归根结底，你在代码中只需做一件事，让编译器创建访问器：在接口文件中将实例变量声明为 @property。

这很简单，但 @property 声明中有几个有趣的部分，因此我在此进行解释。

该声明指定了属性的名称和类型，以及一些属性，这些属性向编译器提供关于你希望如何实现访问器方法的精确信息。

## 强属性和弱属性

当两个对象都包含对彼此的引用时，就会发生一种内存管理挑战。当需要释放这两个对象的内存时，ARC 会遇到困难，因为尝试释放对象 A 的内存会导致它检查是否有其他对象仍持有对它的引用——那将是对象 B。当 ARC 尝试释放对象 B 的内存时，它发现对象 A 仍持有对它的引用。只有当另一个对象被回收时，每个对象才能被回收。因此，ARC 依赖你通过为属性使用 强 和 弱 属性来给它一个提示，说明哪个引用比另一个更重要（默认使用 强）。如果对象 A 持有对对象 B 的强引用，那么只要对象 A 仍在使用，应用程序就不会释放对象 B 的内存。为防止上述挑战，对象 B 应该将其对对象 A 的引用标记为 弱，这样应用程序就知道可以释放对象 A 的内存而不会给对象 B 带来问题。通常，你不需要担心使用这些属性属性，但总有一天你可能需要在对象之间创建互相引用的关系——一个例子是容器对象维护对其包含对象的关系，而包含对象维护指回其容器的引用。容器应将其对包含对象的引用维护为 强；包含对象应将其对容器的引用维护为 弱。

例如，该声明

```
@property (readwrite) double exchangeRate;
```

声明一个名为 exchangeRate 的属性，它是 double 类型。属性 (读写) 告诉编译器，该属性可以在对象外部读取和更新。

![](img/c8314d682c4965b9dbd970a67d5e0ed1_334_0.png)

你也可以指定 只读，在这种情况下，实现中只实现 getter 方法。这意味着，如果你尝试使用访问器赋值（我将在稍后解释如何对可更新的变量执行此操作），你会得到编译器错误。

现在看一下以下声明：

```
@property (nonatomic, strong) NSString* country;
```

它声明一个名为 country 的属性，它是指向 NSString 对象的指针。括号内包含两个属性：nonatomic 和 强。

nonatomic 针对多线程系统的一个重要技术考量，这超出了本书的范围。nonatomic 对于像这样的应用程序来说工作良好。

强 指示编译器，在拥有对象（在此例中为 Destination）被回收之前，不要回收被引用对象的内存。因为分配给 Destination 的 NSString 可能会被其他对象引用，强 防止应用程序在引用自身的某个其他对象被回收时放弃 NSString 所占用的内存。

还有，哦，是的，nonatomic 和 强 仅适用于对象指针。

在第 13 章中，我将介绍自动引用计数（ARC），这是 Objective-C 的一个重要功能，使管理应用程序的内存变得简单而容易。

![](img/c8314d682c4965b9dbd970a67d5e0ed1_335_0.png)

## 从类内部访问实例变量

声明属性后，你可以从其他对象或 main 中访问它们。但在展示那之前，我想向你展示如何在类内部访问它们。

你可以在代码中使用 getter 和 setter 访问器。Objective-C 为你的属性创建的访问器遵循简单的命名模式。例如，对于名为 country 的属性，getter 是

```
NSString* myCountry = [self country];
```

对于同一属性，setter 是

```
[self setCountry:aCountry];
```

你也可以使用点语法（其他面向对象语言的移民会认出）：

```
NSString* aCountry = self.country;
self.country = aCountry;
```

现在，我希望你更新 Destination.m 以使用属性，方法是删除 Listing 14-2 中的粗体、斜体、带下划线代码，并添加粗体代码。

## 列表 14-2：在 Destination 类中使用访问器

```
#import "Destination.h"
#import "CashTransaction.h"
#import "CreditCardTransaction.h"
#import "Budget.h"
```


```objc
#import "Transaction.h"

@implementation Destination

- (id) initWithCountry: (NSString*) theCountry andBudget:
(double) budgetAmount withExchangeRate:
(double) theExchangeRate{
if (self = [super init]) {
transactions = [[NSMutableArray alloc]
initWithCapacity:10];
}
// theBudget = [[Budget alloc] initWithAmount:
// budgetAmount withExchangeRate: theExchangeRate];
thebudget = [[Budget alloc]
initWithAmount:budgetAmount forDestination:self];
// exchangeRate = theExchangeRate;
self.exchangeRate = theExchangeRate;
// country = theCountry;
[self setCountry:theCountry];
NSLog (@"I'm off to %@", theCountry);

return self;
}

- (void) spendCash: (double)amount{
Transaction *aTransaction = [[CashTransaction alloc]
initWithAmount: amount forBudget: thebudget];
[transactions addObject:aTransaction];
[aTransaction spend];
}

- (void) chargeCreditCard: (double) amount{
Transaction *aTransaction = [[CreditCardTransaction
alloc] initWithAmount: amount forBudget:
thebudget];
[transactions addObject:aTransaction];
[aTransaction spend];
}

- (double) leftToSpend {
return [thebudget returnBalance];
}

@end
```

你对 Destination 执行了以下操作：

- 1. 你更改了 Budget 的 init 方法，该方法将在下一节中解释。

你不得不更改 Budget 的 init 方法，以传入对 Destination 对象的引用。Budget 需要它来发送消息以获取 exchangeRate。

- 2. 你使用访问器将 initWithCountry:andBudget:withExchangeRate: 方法中的 theExchangeRate 参数通过点语法赋值给 exchangeRate 实例变量：

```objc
self.exchangeRate = theExchangeRate;
```

- 3. 你使用访问器将 initWithCountry:andBudget:withExchangeRate: 方法中的 theCountry 参数通过 Objective-C 消息赋值给 country 实例变量：

```objc
[self setCountry:theCountry];
```

## 使用访问器从对象获取数据

既然你已经创建了这些访问器，现在可以使用它们了。你需要对 Budget.m 和 Budget.h 进行一些更改，如清单 14-3 和 14-4 所示。请按以下步骤操作，使 Budget 类满足 Destination 类的要求：

- 1. 首先删除清单 14-3 中加粗、斜体、加下划线的代码，并将加粗的代码添加到 Budget.m 中

### 清单 14-3：Budget.m

```objc
#import "Budget.h"
#import "Destination.h"

@implementation Budget

//- (id)initWithAmount: (double) aBudget
withExchangeRate: (double) anExchangeRate {
// if (self = [super init]) {
// exchangeRate = anExchangeRate;
// budget = aBudget;
// }
}

// return self.//
//

- (id) initWithAmount: (double) aBudget forDestination: (Destination*) aDestination {
    if (self = [super init]) {
    self.destination = aDestination;
    budget = aBudget;
    }
    return self;
}

- (void) spendDollars: (double) dollars {
    budget -= dollars;
}

- (void) chargeForeignCurrency: (double) foreignCurrency {
//exchangeTransaction = foreignCurrency*exchangeRate;
    [self setExchangeRate];
    budget -= transaction;
}

- (double) returnBalance {
    return budget;
}

@end
```

你添加了 #import "Destination.h"，以便编译器在看到发送给 Destination 对象的消息时不会报错。你还做了以下操作：

- a. 修改了 init 方法，将指向 Destination 对象的指针作为参数添加进去，并删除了 anExchangeRate 参数。你还将指向 Destination 对象的指针存储在一个新属性 destination 中，你将稍后将其添加到 Budget.h 中。

- b. 修改了 chargeForeignCurrency:，以使用 getter 访问器 exchangeRate 从 Destination 对象获取汇率。

你可能还注意到，你保留了之前编写的 returnBalance，而不是用访问器替换它。为什么我没有让你把它也设为属性呢？

我（如你所料）对属性有一些明确的看法和真正复杂的感受，我将在下一节中解释。不过，现在你先完成对 Budget.h 的更改。

- 2. 删除清单 14-4 中加粗、斜体、加下划线的代码，并将加粗的代码添加到 Budget.h 中。

### 清单 14-4：Budget.h

```objc
#import <Foundation/Foundation.h>
@class Destination;
@interface Budget : NSObject {
    float    exchangeRate;
    double   budget;
    double   exchangeTransaction;
}
@property (nonatomic) Destination *destination;
//(id) initWithAmount: (double) aBudget withExchangeRate:
//    (double) anExchangeRate;
- (id) initWithAmount: (double) aBudget
    forDestination: (Destination*) aDestination;
- (void) spendDollars: (double) dollars ;
- (void) chargeForeignCurrency: (double) euros;
- (double) returnBalance;
@end
```

这里没有什么意外。你添加了 @class 语句以让编译器满意；添加了新属性 destination；并对 init 方法声明做了与实现部分相同的更改。

现在，查看清单 14-5，它显示了对 main.m 的更改，以便你按需设置汇率。

- 3. 将清单 14-5 中加粗的代码添加到 main（文件 main.m）中。

### 清单 14-5：在 main.m 中修改 main

```objc
#import <Foundation/Foundation.h>
#import "Destination.h"
int main (int argc, const char * argv[]) {
@autoreleasepool {
NSString* europeText = [[NSString alloc]
initWithFormat:@"%@ %@", @"Europe"]];
Destination* europe = [[Destination alloc]
    initWithCountry:europeText andBudget:1000.00
    withExchangeRate:1.25];
[europeText release];
NSLog(@"Remaining budget %.2f", [europe
    leftToSpend]);
NSString* englandText = [[NSString alloc]
    initWithFormat:@"%@ %@", @"England"]];
Destination* england = [[Destination alloc]
    initWithCountry:englandText andBudget:2000.00
    withExchangeRate:1.50];
[englandText release];

for (int n = 1; n < 2; n++) {
    double transaction = n*100.00;
    NSLog(@"Sending a %.2f cash transaction",
        transaction);
    [europe spendCash:transaction];
    NSLog(@"Remaining budget %.2f", [europe
        leftToSpend]);
    NSLog(@"Sending a %.2f cash transaction",
        transaction);
    [england spendCash:transaction];
    NSLog(@"Remaining budget %.2f", [england
        leftToSpend]);
}
[europe setExchangeRate:1.30];
[england setExchangeRate:1.40];

int n = 1;
while (n < 4) {
    double transaction = n*100.00;
    NSLog(@"Sending a %.2f credit card transaction",
        transaction);
    [europe chargeCreditCard:transaction];
    NSLog(@"Remaining budget %.2f", [europe
        leftToSpend]);
    NSLog(@"Sending a %.2f credit card transaction",
        transaction);
    [england chargeCreditCard:transaction];
    NSLog(@"Remaining budget %.2f", [england
        leftToSpend]);
    n++;
}
return 0;
}
```

在 main 中你所做的就是重新添加 @autorelease 池块，它有助于 ARC 管理程序将经历的一些内存分配。你还向 europe 和 england 两个对象发送了 setExchangeRate: 消息，以更新各自的汇率，替换掉你最初初始化它们时的 exchangeRate 值。

注意这一切是多么容易。

- 4. 单击项目窗口工具栏上的 Run 按钮来构建并运行应用程序。

你应该在调试器控制台中看到以下内容：

```
I'm off to Europe
I'm off to England
Sending a 100.00 cash transaction
Remaining budget: 900.00
Sending a 100.00 cash transaction
Remaining budget: 1900.00
Sending a 100.00 credit card transaction
Remaining budget: 770.00
Sending a 100.00 credit card transaction
Remaining budget: 1760.00
Sending a 200.00 credit card transaction
Remaining budget: 510.00
Sending a 200.00 credit card transaction
Remaining budget: 1480.00
Sending a 300.00 credit card transaction
Remaining budget: 120.00
Sending a 300.00 credit card transaction
Remaining budget: 1060.00
```

![](img/c8314d682c4965b9dbd970a67d5e0ed1_341_0.png)

你可以在网站的 Example 14 文件夹中找到完成的项目，该文件夹位于 Chapter 14 文件夹中。

## 正确使用属性

你刚才在 Destination 对象中对汇率和国家数据所做的操作，乍一看可能有点没意义。如果面向对象编程的目的是封装数据，那么是允许直接访问数据，还是强迫数据的使用者发送消息并让提供者编写 @property 语句，真的有什么区别吗？这看起来真的像是多余的代码，而整个数据封装的事情似乎是个骗局。





例如，当我改变获取汇率的方式——从由用户设置并存储在 Destination 实例变量中，改为从另一个对象访问它（正如我在本章开头提到的计划）时，会发生什么？这似乎会破坏使用 exchangeRate 属性的 Destination 的客户端。

我实际上在某种程度上同意对属性的这种批评，尽管如你将看到的，你有方法来处理这个问题。

让我戴上方法论的帽子一会儿（好吧，只几秒钟，我保证），让我来解释这个问题。

首先，看看通过访问器访问对象的数据什么时候真的是做事的方式：

- **自定义用户界面对象：** 在框架中，用户界面对象（例如窗口或视图）确实需要设置某些参数，才能以用户需要的方式工作。与其强迫用户对其进行子类化，不如让属性允许它根据特定用户（即开发人员）的需求进行定制。在这种情况下，属性用于设置参数（如颜色），而不是用于实现类接受数据的责任。

- **访问实例变量：** 同样，在框架中，同样的论点适用于访问实例变量。当实例变量保存关于对象状态的信息时，它们应该成为属性——窗口是打开还是关闭，用户刚刚将此对象拖到屏幕上的哪个位置，等等。

然而，我的观点是，除了那些以及你自己类中的类似情况之外，从可增强性的角度来看，你最好避免使用属性来实现对象接受来自其他对象的数据并向其他对象提供数据的责任。你应该定义接受或提供数据的方法，而不是使用暗示数据结构信息的属性。

话虽如此，属性的一些功能也使你能够做一些有趣的事情，以减轻如果你后来决定更改曾经作为属性公开的实例变量的影响。例如：

- **要应对变化，你可以实现访问器（而不是让编译器生成它）来访问属性。** 例如，如果你将汇率移动到汇率对象，你可以实现自己的 exchangeRate 方法，该方法目前由编译器合成（只有当你没有在实现文件中实现它们时，编译器才会合成这些方法）。你实现的方法向新的汇率对象发送消息以获取，然后返回汇率（在这种情况下，你可能不需要设置器）。但是，如果你这样做，请务必以与属性的属性一致的方式实现访问器。为属性创建自己的访问器是另一个超出本书范围的主题。

- 访问器不必与实例变量同名。如果你想隐藏实例变量的名称，你可以使用

```
@property (readwrite, getter=myExchangeRate)
double exchangeRate;
```

## 第 15 章

## 让我看看数据

### 本章内容

- 创建和使用属性列表
- 了解字典的工作原理
- 更新字典和 plist
- 让属性列表对象（数组）将自身写入文件

在第 1 章中，我解释说计算机程序是一组对数据执行操作的指令。虽然这是你自第 1 章以来一直在稳步做的事情——编写操作数据的语句——但你迄今为止一直使用的所有数据都“硬编码”在程序中。

当然，在你添加用户界面后，情况会改变。用户将输入事务，你将处理它们，并且可能同时存储事务和结果。例如，你会想保存所有信用卡交易，以便回家后与对账单进行核对，并且你肯定希望能够存储一系列交易后剩余的预算，这样每次重新启动程序时，你都不会从原始预算开始（好吧，如果你能做到那将很好，但我猜这不现实）。

在本章中，我将向你展示如何将一系列交易后剩余的预算存储到文件中，然后在应用程序再次启动时读取该文件。这说明了你可以保存数据的一些方式。但在向你展示这一点之前，我希望你了解程序需要的另一种数据：基于应用程序的数据。

### 了解基于应用程序的数据

当我看我的程序时，我想能够在显示基于欧元的信用卡交易时显示欧元符号（€），在显示基于英镑的交易时显示英镑符号（£）。

虽然我可以将这些符号“硬编码”在我的程序中，但这样做并不能给我太多灵活性。要么我必须在程序中构建某种数组来存储我可能去的地方的货币符号（并且每次运行程序时都要“浪费”CPU周期和内存来构建它），要么我可以将所有货币符号存储在文件中，并根据我正在处理交易的国家，在该文件中查找货币符号。

当这种数据在文件中时，每次添加或更改国家、货币或货币符号时，我都不必重新构建程序——我只需更改文件，正如你将看到的，这相当容易。

幸运的是，Cocoa 支持一种称为 *属性列表* 的易于使用的机制来管理这种数据。下一节介绍属性列表。

### 定义属性列表

OS X 和 iOS 上的应用程序和其他系统软件广泛使用属性列表。例如，Mac OS X Finder 在属性列表中存储文件和目录属性，iOS 使用它们来存储用户默认值。你还可以随 Xcode 获得一个属性列表编辑器，这使得在你自己的程序中创建和维护属性列表文件（或称为 *plists*）变得容易。

图 15-1 显示了我将向你展示如何构建的属性列表，它将使你能够将欧元和英镑符号添加到你的应用程序中。

![](img/c8314d682c4965b9dbd970a67d5e0ed1_345_0.png)

图 15-1: AppData 属性列表。

### 使用属性列表

了解如何使用属性列表后，实际上很简单，但像大多数事情一样，过程本身就是乐趣的一半。

属性列表非常适合存储主要由字符串和数字组成的少量数据。增加其吸引力的是能够轻松地将它们读入程序中，使用甚至修改数据，然后再将它们写回去。这是因为 Cocoa 提供了一小组具有内置行为的对象。

![](img/c8314d682c4965b9dbd970a67d5e0ed1_346_0.png)

这些对象的技术术语是可序列化的。可序列化对象可以将自身转换为字节流，以便可以存储在文件中，然后在读回时将自身重新组合成曾经的对象——是的，“把我传上去，斯科蒂”至少在你的计算机上是存在的。

你需要处理的这些对象，称为属性列表对象，如下所示：

- NSData 和 NSMutableData
- NSDate
- NSNumber
- NSString 和 NSMutableString
- NSArray 和 NSMutableArray
- NSDictionary 和 NSMutableDictionary

如你在图 15-1 的 plist 中所见，属性列表包含两个字符串，分别用于欧洲和英国的货币符号。属性列表本身是由 Xcode 自动为你创建的字典。

属性列表包含两种属性列表对象：

- **原始类型**：术语 primitives 并非反映这些属性对象有多文明，而是用来描述最简单类型对象的一个词。它们就是它们本身。

- **容器**：容器可以容纳原始类型以及其他容器。

区分属性列表对象容器（NSArray、NSDictionary）的一个方面，除了它们能够容纳其他对象之外，是它们都具有名为 writeToFile:atomically: 的方法，用于将属性列表写入文件，以及相应的 initWithContentsOfFile:，用于用文件的内容初始化对象。因此，如果我创建一个数组或字典



并将其塞满属性列表类型的对象，要将其保存到文件，我只需告诉它自行保存，或者创建一个数组或字典，然后告诉它从文件初始化自身。

你已经使用过数组，在下一节我将向你介绍字典。容器可以包含其他容器，也可以包含基本类型。因此，你可能有一个由字典组成的数组，而每个字典可能包含其他数组和字典，以及基本类型。

但在我再多讲属性列表之前，让我先解释一下属性列表中更重要的对象之一——字典。

![](img/c8314d682c4965b9dbd970a67d5e0ed1_347_0.png)

## 使用字典

字典就像数组的城里表亲。它们基本上做的事情差不多，但字典增加了一个新的精致层次。

我现在很喜欢字典。但我必须承认，当我刚开始使用 Objective-C 和 Cocoa 编程时，试图理解字典的概念是一个真正的挑战——并不是因为字典很难；它们真的不难。“问题”在于你可以用它们做什么。你不仅会用它们来保存属性列表对象，还会用它们来保存应用程序对象——就像你使用保存 `Transaction` 对象的数组一样。

所以，现在，我将带你慢慢了解它们，并配有大量插图。

### 理解字典的键和值

如我所说，从很多方面来看，字典就像你之前使用的数组——它们是其他对象的容器。字典由键值对组成。字典中的一个键值对称为一个条目。键和值都必须是对象，因此每个条目由一个作为键的对象（通常是 `NSString`）和一个作为该键的值的第二个对象（可以是任何东西，但在属性列表中必须是属性列表对象）组成。在字典中，键是唯一的。

你使用键来查找对应的值。这就像你现实世界中的字典，单词是键，其定义是值。（你猜这就是它们被称为字典的原因吗？）

例如，如果你有一个存储每种货币货币符号的 NSDictionary，你可以向该字典询问欧元（键）的货币符号（值）。

虽然你可以在 NSDictionary 中使用任何类型的对象作为键，但属性列表字典中的键必须是字符串，我在这里坚持这一点。你也可以为值使用任何类型的对象，但同样，如果你在属性列表中使用它们，它们都必须是属性列表对象。

同样的规则也适用于数组。现在你正在使用一个数组来保存 Transaction 对象，但如果你想将数组作为 plist 文件写入和读取（你会这么做），它们只能保存属性列表对象。

NSDictionary 有一些你将要使用的基本方法：

- count：count 方法会给你字典中的条目数量。
- objectForKey:：objectForKey: 方法会给出给定键的值。

此外，writeToFile:atomically: 和 initWithContentsOfFile: 方法分别使字典将自身的表示写入文件，并从文件中读取自身。

如果数组或字典包含不是属性列表对象的对象，你就无法使用内置方法来保存然后恢复它们。

与数组一样，字典可以是静态的（NSDictionary）或可变的（NSMutableDictionary）。NSMutableDictionary 添加了几个额外的基本方法——setObjectForKey: 和 removeObjectForKey:，分别使你能够添加和删除条目。

### 创建字典

废话不多说；是时候写代码了。

要在我的程序中创建一个字典，以便查找给定国家的货币符号，我必须添加以下代码行：

```
NSDictionary *appDictionary = [[NSDictionary alloc]
initWithObjectsAndKeys:
@"€", @"Europe", @"£", @"England", nil];
```

这为我创建了一个包含两个键（Europe 和 England）的字典。（要像我一样获取货币符号，在 Xcode 中选择 Edit:Special Characters 或按 ⌘-Option-T。）

initWithObjectsAndKeys: 接受一组交替的对象和键，以 nil 值结束（你可能已经猜到，就像数组一样，你不能在 NSDictionary 中存储 nil 值）。

我要指出的是，顺序是对象和键。我无法告诉你我有多少次把这个顺序搞反了。

此步骤创建了你在图 15-2 中看到的字典。

| appDictionary |
|---|
| 键 | 值 |
| Europe | € |
| England | £ |

要查找字典中键的值，你发送 objectForKey: 消息：

```
NSLog(@"The currency symbol for the euro is %@",
[appDictionary objectForKey:@"Europe"]);
```

在这里，我使用键 Europe 在 appDictionary 中查找货币符号。不出所料，我得到的是：

> 欧元的货币符号是 €

你可以想象在像这样的应用程序中以及其他方面会经常用到这个。顺便说一句，如果不存在某个键，例如 Antarctica，objectForKey: 会返回 nil，这让我有机会回应用户或做任何我想做的事情。

在 Mac OS X 10.5 及更高版本中，NSDictionary 支持快速枚举，就像它的表兄弟 NSArray 一样。正如我指出的，字典与数组非常相似，显然有一些额外的内容。例如，你可以使用 for 构造来遍历字典的键。

```
for (id key in appDictionary) {
    NSLog(@"key: %@, value: %@", key, [appDictionary objectForKey:key]);
}
```

前面的代码行将遍历字典中的每个键，在 key 变量中返回键，允许你使用 objectForKey: 方法查找该条目。你也可以使用下面更紧凑的形式：

```
for (id key in appDictionary) {
    NSLog(@"key: %@, value: %@", key, appDictionary[key]);
}
key: Europe, value: €
key: England, value: £

## 将 plist 添加到你的项目中

虽然我确信你觉得关于字典的解释很有趣，但我仍然没有向你展示如何使用文件，而不是在程序中创建字典。如果你使用文件，可以使用 Xcode 方便的编辑器（我稍后会向你展示）在开发程序时添加新的货币和国家。

![](img/c8314d682c4965b9dbd970a67d5e0ed1_350_0.png)

如果你一直跟着我，请注意我扩展了你在第 14 章中所做的工作。如果你想从项目的干净副本开始，可以使用网站上 Chapter 15 Start Here 文件夹中的项目。

按照以下步骤为你的程序创建一个 plist：

1. 在项目导航器（Xcode 项目窗口左侧）中，选择 Vacation（窗格顶部），然后选择 File:New File 或按 ⌘-N。

将出现新文件对话框。

2. 在左侧窗格的 OS X 标题下选择 Resource，然后选择 Property List，如图 15-3 所示。

3. 单击 Next 按钮。

![](img/c8314d682c4965b9dbd970a67d5e0ed1_351_0.png)

图 15-3：创建 plist。

4. 输入文件名 AppData.plist。导航到计算机的桌面，创建一个名为 Example 15A 的新文件夹作为创建此文件的位置。然后按 Return（Enter）或单击 Create。

你现在应该在图 15-4 所示的项目导航器文件列表中，在 Vacation 下看到一个名为 AppData.plist 的新项目。将此文件保存到特定位置非常重要；我选择创建一个名为 Example 15A 的文件夹，因为它易于记住，并且在代码执行时以编程方式指定该位置很简单，如你稍后所见。

在编辑器窗格中，你可以看到 Xcode 的属性列表编辑器——空白，等待你向其中添加条目。

5. 选择 Root 项目，然后选择 Editor→Add Item。

将出现一个新条目，如图 15-5 所示。

6. 单击弹出式菜单箭头以选择条目类型，然后选择 String。

它可以是本章开头我提到的任何属性列表对象，但 String（应该已经被选中）就是你在这里想要的。





![](img/c8314d682c4965b9dbd970a67d5e0ed1_352_0.png)

图 15-4：新建空的 plist 文件。

![](img/c8314d682c4965b9dbd970a67d5e0ed1_352_1.png)

图 15-5：添加新项目。

- 7. 在“键”字段中输入 Europe，然后双击（或按 Tab 键定位到）“值”字段并输入 €，如图 15-6 所示。

![](img/c8314d682c4965b9dbd970a67d5e0ed1_353_0.png)

图 15-6：输入 Europe 和 €。

**提示** 要获取货币符号，请选择“编辑”>“特殊字符”或按 ⌘-Option-T。

- 8. 单击你刚刚添加的条目（行）中间的 + 图标，你将得到一个新条目。这次输入 England 和 £。

完成后，你的 plist 应该与之前在图 15-1 中显示的一样。

## 使用 plist

本章你使用的唯一文件是 main.m。因此，首先进行以下更改以使用 plist。

在 main.m 的 main 中，添加 main 中的粗体代码，并删除清单 15-1 中的粗体、斜体、带下划线的代码。

## 清单 15-1：使用 plist

```
#import <Foundation/Foundation.h>
#import "Destination.h"

int main (int argc, const char * argv[]) {
    @autoreleasepool {
    NSString* appDataPath =
    @"/Users/Karl/Desktop/Example 15A/AppData.plist";
    NSMutableDictionary* appDictionary =
    [[NSMutableDictionary alloc] initWithContentsOfFile:appDataPath];
    NSString* europeSymbol = [[NSString alloc]
    initWithFormat:@"%C",];
    [appDictionary valueForKey:@"Europe"];
    NSString* englandSymbol = [[NSString alloc]
    initWithFormat:@"%C",];
    [appDictionary valueForKey:@"England"]];
    NSString* europeText = [[NSString alloc]
    initWithFormat:@"%@%@", @"Europe"];
    Destination* europe = [[Destination alloc]
    initWithCountry:europeText andBudget:1000.00
    withExchangeRate:1.25];
    NSString* englandText = [[NSString alloc]
    initWithFormat:@"%@%@", @"England"];
    Destination* england = [[Destination alloc]
    initWithCountry:englandText andBudget:2000.00
    withExchangeRate:1.50];
    for (int n = 1; n < 2; n++) {
    double transaction = n*100.00;
    // NSLog(@"Sending a %.2f cash transaction",
    transaction);
    NSLog(@"Sending a %.2f cash transaction",
    transaction);
    [europe spendCash:transaction];
    // NSLog(@"Remaining budget: %.2f, [europe leftToSpend]);
    NSLog(@"Remaining budget: %.2f, [europe leftToSpend]);
    // NSLog(@"Sending a %.2f cash transaction",
    transaction);
    NSLog(@"Sending a %.2f cash transaction",
    transaction);
    [england spendCash:transaction];
    }
}
```

## 清单 15-1（续）

```
// NSLog(@"Remaining budget %.2f", [england leftToSpend]);
NSLog(@"Remaining budget %.2f", [england leftToSpend]);
}
[europe setExchangeRate:1.30];
[england setExchangeRate:1.40];
int n = 1;
while (n < 4) {
double transaction = n*100.00;
// NSLog(@"Sending a %.2f credit card transaction",
transaction);
NSLog(@"Sending a %.2f credit card transaction",
[europe chargeCreditCard:transaction]);
[europe chargeCreditCard:transaction];
// NSLog(@"Remaining budget %.2f", [europe leftToSpend]);
NSLog(@"Remaining budget %.2f", [europe leftToSpend]);
// NSLog(@"Sending a %.2f credit card transaction",
transaction);
NSLog(@"Sending a %.2f credit card transaction",
[england chargeCreditCard:transaction]);
[england chargeCreditCard:transaction];
// NSLog(@"Remaining budget %.2f", [england leftToSpend]);
NSLog(@"Remaining budget %.2f", [england leftToSpend]);
n++;
}
}
return 0;
```

你在这里做的第一件事就是告诉文件系统 AppData.plist 文件的位置

```
NSString * appDataPath = 
@"/Users/Karl/Desktop/Example 15A/AppData.plist";
```

如你所见，我的文件在桌面上（/Users/Karl/Desktop/Example 15A），文件名是 AppData.plist（/AppData.plist），即我在步骤 4 中命名的名称。这称为路径。路径是包含文件位置和名称的字符串。

你的新 plist 文件放在你机器桌面上的一个文件夹中，这意味着描述你 AppData.plist 文件位置的路径不同（除非你也叫 Karl），因此你必须更改 main.m 中的路径以反映你的独特配置。

每次更改包含 AppData.plist 文件的文件夹的位置或名称时，你都需要更改路径。

当你开始使用 AppKit（适用于 Mac）或 UIKit（适用于 iPhone）进行编程时，你不需要如此精确地指定路径。你通常会将 plist 文件放在所谓的 *包* 中，或放在你的主目录中。应用程序包包含应用程序可执行文件以及应用程序使用的任何资源。它包括，例如，应用程序图标、其他图像、本地化内容和 *属性列表* 文件。你还会将文件存储在你的主目录中，通常形式为 * /Users/your_account_name*，或存储在其他可以通过程序中可用的 Cocoa 功能找到的地方——你不需要像我这里那样将位置“硬编码”。但是，在 Foundation 命令行工具的情况下，你需要精确指定 plist 文件的位置。

当你将此代码从一个项目移到另一个项目时，这是引入错误的绝佳机会。因此，如果某些东西似乎无法正常工作，plist 文件的位置是检查是否为问题原因的首要位置之一。

## 创建可变字典

接下来，你将创建一个可变字典，并使用 initWithContentsOfFile: 方法将文件读入其中（它需要是可变的，因为我将在本章后面的“更新字典”部分中向你展示如何修改它）：

```
NSMutableDictionary *appDictionary = [[NSMutableDictionary alloc] initWithContentsOfFile:appDataPath];
```

你指定了文件的位置（appDataPath），然后向 NSMutableDictionary 发送消息，以使用该文件初始化自身。

NSDictionary、NSMutableDictionary、NSArray 和 NSMutableArray 都具有 initWithContentsOfFile: 和 writeToFile:atomically: 方法，分别用于从文件读取自身并将自身写入文件。这是属性列表对象如此有用的原因之一。

如前所述，只有属性列表容器可以从文件读取自身并将自身写入文件。其他属性列表对象只能作为文件的一部分存储自身，无需你做任何努力。

## 创建、初始化和使用符号字符串

接下来你要做的是访问键 Europe，并使用其值创建和初始化字符串 europeSymbol。我对 England 和 englandSymbol 做了同样的事情：

```
NSString* europeSymbol = [[NSString alloc] initWithFormat:
    @"%@%@", appDictionary[@"Europe"]];
NSString* englandSymbol = [[NSString alloc] initWithFormat:@"%@%@",
    appDictionary[@"England"]];
```

NSDictionary 和 NSMutableDictionary 对象允许你的代码使用括号表示法 ([]) 通过键访问对象。你也可以使用以下代码做同样的事情：

```
NSString* europeSymbol = [[NSString alloc] initWithFormat:
    @"%@%@", [appDictionary valueForKey:@"Europe"]];
NSString* englandSymbol = [[NSString alloc] initWithFormat:@"%@%@",
    [appDictionary valueForKey:@"England"]];
```

无论哪种方法，都会导致字典查找你给它的键 (@"England")。如果找到该键，则返回相应的值（在此例中为 €）；如果找不到该键，则返回 nil。

NSArray 和 NSMutableArray 对象也允许你的代码使用括号表示法访问其内容；唯一的区别是，你的代码必须在括号之间使用整数值，就像调用 objectAtIndex: 方法时一样。

其余更改只是向你使用的货币的 NSLog 语句添加正确的货币符号——$ 用于美元交易和剩余预算金额，europeSymbol (€) 和 englandSymbol (£) 分别用于欧元和英镑的信用卡交易。

更新文件后，单击项目窗口工具栏上的“运行”按钮来构建并运行应用程序。





您应该在调试器控制台中看到以下内容：

```
I'm off to Europe
I'm off to England
Sending a $100.00 cash transaction
Remaining budget $900.00
Sending a $100.00 cash transaction
Remaining budget $1900.00
Sending a €100.00 credit card transaction
Remaining budget $770.00
Sending a £100.00 credit card transaction
Remaining budget $1760.00
Sending a €200.00 credit card transaction
Remaining budget $510.00
Sending a £200.00 credit card transaction
Remaining budget $1480.00
Sending a €300.00 credit card transaction
Remaining budget $120.00
Sending a £300.00 credit card transaction
Remaining budget $1060.00
```

您可以在示例 15A 文件夹（位于第 15 章文件夹中）的网站上找到完成的项目。

![](img/c8314d682c4965b9dbd970a67d5e0ed1_358_0.png)

## 字典的字典

以这种方式使用 plist 和字典非常巧妙（至少我这么认为），但这只是字典功能的冰山一角——尤其是考虑到您在查看框架中的一些代码时所看到的内容。本着这种精神，我让事情变得更有趣一些。

## 创建更复杂的 plist

您可以基于已完成的工作继续，也可以将网站中示例 15A 文件夹（位于第 15 章文件夹中）的项目用作基础。

![](img/c8314d682c4965b9dbd970a67d5e0ed1_358_1.png)

按照以下步骤删除 plist 中的所有条目并创建更有趣的 plist：

- 1. 从您的 plist 中删除欧洲和英格兰条目。

这将使您回到之前在图 15-4 中显示的内容。您没有任何条目。

- 2. 在编辑器窗口中，选择 Root 项目，然后选择 Editor→Add Item（或在窗口中 Control-单击并选择 Add Row），就像您在前一部分“将 plist 添加到您的项目”中在第 5 步所做的那样（请参阅图 15-4）。将出现一个新条目。

- 3. 单击弹出式菜单箭头，为要创建的条目类型选择 Dictionary，而不是 String，同样，就像您在“将 plist 添加到您的项目”部分中在第 6 步所做的那样。

- 4. 将 Europe 作为键输入。

- 5. 单击 Europe 旁边的三角形，并确保它指向下方，如图 15-7 所示。然后单击 + 图标（确保三角形指向下方；否则，您将在字典的同一级别而不是字典内部添加新项目）。

这些展开三角形的工作方式与 Finder 和 Xcode 编辑器中的相同。属性列表编辑器根据三角形来判断您想要添加的内容。因此，如果显示了项目（即三角形指向下方），它假设您想要添加子项。如果未显示子项（即三角形指向侧面），它假设您想要在该级别添加项目。在此示例中，箭头指向下方，您正在向 Europe 字典添加新条目。如果三角形指向侧面，您正在根目录下输入新条目。+ 表示您将在所选级别创建新项目。

- 6. 输入一个 String，键为 Currency，值为 euro，如图 15-8 所示。

此字典包含两个条目。一个是货币名称（在此示例中为 euro），键为 Currency；另一个是货币符号，键为 Symbol。（在您自行添加更多功能之前不需要货币名称，但此处会保留它以供将来使用。）

- 7. 向 Europe 字典添加第二个条目，这次键为 Symbol，值为 €，如图 15-9 所示。

- 8. 单击展开三角形以隐藏 Europe 字典条目，如图 15-10 所示。

![](img/c8314d682c4965b9dbd970a67d5e0ed1_360_0.png)

### 图 15-7：单击向 Europe 字典添加新条目。

![](img/c8314d682c4965b9dbd970a67d5e0ed1_360_1.png)

### 图 15-8：向 Europe 字典添加条目。

![](img/c8314d682c4965b9dbd970a67d5e0ed1_361_0.png)

### 图 15-9：再添加一个条目。

![](img/c8314d682c4965b9dbd970a67d5e0ed1_361_1.png)

### 图 15-10：隐藏 Europe 字典条目。

- 9. 单击 Europe 字典旁边的 + 图标并添加 England 字典，如图 15-11 所示。

正如我所提到的，因为 Europe 字典的子项已隐藏，单击 + 图标会在根目录下添加新条目。

- 10. 对 England 字典重复步骤 6 和 7。这次使用键 Currency 和值 pound，以及键 Symbol 和值 £。

完成后，它应该看起来如图 15-12 所示。（确保单击所有展开三角形将其全部展开，以便您可以查看所有内容。）

我之前说过，字典中的条目可以是任何属性列表对象。您刚刚所做的是创建一个字典的字典。您为每个国家都有一个字典，这使您可以查找要访问的每个国家的货币（Currency）及其关联的货币符号（Symbol）。同样，虽然您不会使用货币名称，但将来在将此转换为“真实”应用程序时会需要它。

我第一次在代码中看到字典的字典的用法时，曾一度难以理解，但在 Cocoa 和示例应用中，您会看到这样的内容，以及字典数组、字典的数组等等。

![](img/c8314d682c4965b9dbd970a67d5e0ed1_362_0.png)

### 图 15-11：另一个字典。

因为一图胜千言，图 15-13 展示了所有内容如何组合在一起。

使用这个新的“字典的字典”比之前稍微复杂一些，但不多，您在编写代码时会看到这一点。

![](img/c8314d682c4965b9dbd970a67d5e0ed1_363_0.png)

### 图 15-12：字典的字典。

### EuropeDictionary

| 键 | 值 |
|---|---|
| Currency | euro |
| Symbol | € |

### appDictionary

| 键 | 值 |
|---|---|
| Europe | EuropeDictionary |
| England | EnglandDictionary |

### EnglandDictionary

| 键 | 值 |
|---|---|
| Currency | pound |
| Symbol | £ |

### 图 15-13：可视化包含字典的字典。

## 管理字典的字典

就像您在上一个版本中使用简单字典时所做的那样，读入 plist 并创建一个字典：

```objc
NSMutableDictionary* appDictionary = [[NSMutableDictionary alloc] initWithContentsOfFile:appDataPath];
```

不过，这一次，Europe 和 England 键的值是另一个字典，而不是货币符号。因此，您需要做的是将它们视为 NSDictionary 对象。以下代码获取 Europe 和 England 键的值，并将其分配给指向这些字典的指针。

```objc
NSDictionary* europeDictionary = appDictionary[@"Europe"];
NSDictionary* englandDictionary = appDictionary[@"England"];
```

现在，您可以像之前一样使用键 Symbol 访问字典以获取货币符号，并将其存储在变量 europeSymbol 和 englandSymbol 中：

```objc
NSString* europeSymbol = [[NSString alloc] initWithFormat:@"%@", europeDictionary[@"Symbol"]];
NSString* englandSymbol = [[NSString alloc] initWithFormat:@"%@", englandDictionary[@"Symbol"]];
```

向字典（以及数组）添加条目的方法会复制每个键参数并将副本添加到字典中。另一方面，值对象会收到一条 retain 消息，以确保在字典使用完它之前它不会被释放。

要在 main 中创建字典的字典，请执行以下步骤：

- 1. 在 main.m 中的 main（如清单 15-2 所示）中，删除粗体、斜体、带下划线的代码，并添加粗体代码。

我没有提供 main 的完整清单，因为我只更改了前几行代码。

- 2. 请务必将 appDataPath 更改为此项目的文件夹名称。我复制了我的项目并将文件夹重命名为 Example 15B，但此处请使用您自己的项目文件夹名称。




## 清单 15-2: 新的改进版 plist

```
//NSString* appDataPath = @"/Users/Karl/Desktop/Example
    15A/AppData.plist";
NSString* appDataPath = @"/Users/Karl/Desktop/Example 15B/
    AppData.plist";
NSMutableDictionary* appDictionary = [NSMutableDictionary alloc] initWithContentsOfFile:appDataPath];
NSDictionary* europeDictionary = appDictionary[@"Europe"];
NSDictionary* englandDictionary = europeDictionary[@"England"];
//NSString* europeSymbol = [NSString alloc]
    initWithFormat:@"%s",
    [appDictionary valueForKey:@"Europe"];
NSString* europeSymbol = [NSString alloc] initWithFormat:
    @"%s", europeDictionary[@"Symbol"];
//NSString* englandSymbol = [NSString alloc]
    initWithFormat:@"%s",
    [englandDictionary valueForKey:@"England"];
NSString* englandSymbol = [NSString alloc] initWithFormat:
    @"%s", englandDictionary[@"Symbol"];
```

- 3. 单击项目窗口工具栏上的运行按钮，以构建并运行应用程序。

你应该在调试器控制台中看到以下内容：

```
I'm off to Europe
I'm off to England
Sending a $100.00 cash transaction
Remaining budget $900.00
Sending a $100.00 cash transaction
Remaining budget $1900.00
Sending a €100.00 credit card transaction
Remaining budget $770.00
Sending a £100.00 credit card transaction
Remaining budget $1760.00
Sending a €200.00 credit card transaction
Remaining budget $510.00
Sending a £100.00 credit card transaction
Remaining budget $1480.00
Sending a €300.00 credit card transaction
Remaining budget $120.00
Sending a £100.00 credit card transaction
Remaining budget $1060.00
```

你可以在网站上的示例 15B 文件夹中找到完成的项目，该文件夹位于第 15 章文件夹中。

### 修改 plist

关于 plist 有一点是，它们可以被修改。虽然你不想直接修改将要使用的系统级文件（如偏好设置——你应该改用提供的 API），但对你自己的文件可以随意修改。

如我所说，此应用程序的一个局限是，每次运行时，你都从一个干净的预算开始。虽然从幻想角度来看这很有趣，但它无法帮助你管理资金。所以，因为美好的事物总有结束，你开始跟踪剩余预算。每次运行程序时，你都从上次停止的地方继续。

你可以用几种方法来做到这一点。你可以向之前创建的现有容器（AppData）添加新条目，也可以创建一个新文件来存储预算中剩余的部分。我将向你展示这两种方法。

你首先要向 AppData plist 列表添加一个新条目，即一个名为 Budgets 的字典。该字典将包含欧洲和英格兰的键。每个键的值将是剩余预算的金额。

当然，你本可以使用 Xcode 的属性列表编辑器来添加新条目，但我想向你展示如何在程序中完成此类操作。

### 向 plist 添加新条目

要保存预算数据，你首先要声明两个变量来保存欧洲和英格兰的预算余额：

```
double europeBudget = 1000;
double englandBudget = 2000;
```

### 检查字典是否存在

你必须初始化这些变量，因为第一次运行程序时，AppData plist 中没有 Budgets 键及其对应的字典。这为你提供了一个起点。

就像我处理欧洲和英格兰键的值一样，我获取 Budgets 键的值，并将其赋给指向该字典的指针：

```
NSMutableDictionary* budgetsDictionary =
appDictionary[@"Budgets"];
```

这个字典必须是可变的，因为我稍后会用新余额更新其中的值。

因为第一次运行应用程序时，plist 中没有 Budgets 字典，所以你需要创建它。你可以通过检查查找 Budgets 键值时赋值语句是否返回 nil 来确定它是否已经存在：

```
if (budgetsDictionary) {
    // dictionary is there
    ...
} else {
    // dictionary is not there
    ...
}
```

### 如果不存在则创建新条目

如果 appDictionary[@"Budgets"] 返回 nil，你就用默认值创建新字典并将其添加到 plist 中：

```
NSNumber* europeBalance = @( europeBudget );
NSNumber* englandBalance = @( englandBudget );
budgetsDictionary = [[NSMutableDictionary alloc] initWithObjectsAndKeys:europeBalance, @"Europe", englandBalance, @"England", nil];
```

如果你记得，这正是本章前面我第一次向你展示如何以编程方式创建字典时所做的。在此示例中，你创建一个 budgetsDictionary，并用 europeBalance 对象（我们的老朋友 NSNumber）和欧洲键，以及 englandBalance 对象和英格兰键来初始化它。

因为字典要求每个条目都必须是对象，所以你要为每个余额创建 NSNumber 对象——这在第 7 章中有介绍。（是的，编程有时与电影《土拨鼠日》有着惊人的相似之处。）

![](img/c8314d682c4965b9dbd970a67d5e0ed1_367_0.png)

### 如果字典存在，获取其中存储的数据

但是，如果字典存在，你就使用这些键查找欧洲和英格兰的剩余余额，并将这些值赋给你之前声明的两个变量：

```
if (budgetsDictionary) {
    europeBudget = [budgetsDictionary[@"Europe"] doubleValue];
    englandBudget = [budgetsDictionary[@"England"] doubleValue];
}
```

然后，为了让每个人都了解情况，你显示剩余可花费的金额：

```
NSLog(@"You have $%.2f to spend in Europe",
 europeBudget);
NSLog(@"You have $%.2f to spend in England",
 englandBudget);
```

你还在创建目标对象时使用这些余额：

```
Destination* europe = [[Destination alloc]
 initWithCountry: europeText
 andBudget: europeBudget withExchangeRate:1.25];
Destination* england = [[Destination alloc]
 initWithCountry: englandText
 andBudget: englandBudget withExchangeRate:1.50];
```

### 更新字典

每次运行程序时，你都会使用 setObject:forKey: 保存预算中剩余的部分。如果你在已存在的键上使用 setObject:forKey:，它会用新值替换旧值。（如果你想从可变字典中删除一个键，请使用 removeObjectForKey: 方法。）请记住，这些方法仅适用于 NSMutableDictionary 对象。

首先，你将 europeBalance 和 englandBalance 创建为对象：

```
NSNumber* europeBalance = @( [europe leftToSpend] );
NSNumber* englandBalance = @( [england leftToSpend] );
```

现在你有了 europeBalance 和 englandBalance 作为对象，你可以更新在读取 plist 时之前创建的字典：

```
budgetsDictionary[@"Europe"] = europeBalance;
budgetsDictionary[@"England"] = englandBalance;
```

你再次使用括号表示法（[]），只是这次是相反的：你将 europeBalance 作为对象分配给 budgetsDictionary 中的键 @"Europe"。你也可以按以下方式编写相同的代码：

```
[budgetsDictionary setObject:europeBalance forKey:
 @"Europe"];
[budgetsDictionary setObject:englandBalance forKey:
 @"England"];
```

现在进入激动人心的部分。更新 Budgets 字典后，你使用之前定义的路径（appDataPath）将整个文件写回 plist 文件：

```
[appDictionary writeToFile:appDataPath atomically:YES];
```

嗯，其实你并没有写入它；事实上，你不需要做任何工作。writeToFile:atomically: 是一个 NSDictionary 方法，它会按字面意思执行操作。你实际上是在指示字典将自身写入文件。atomically 参数告诉它先将数据写入辅助文件，成功后再将其重命名为你指定的路径。这保证了即使在写入操作期间系统崩溃，文件也不会损坏。

既然我已经把它写出来了，我在读取时将使用这个新的更新后的字典。

![](img/c8314d682c4965b9dbd970a67d5e0ed1_369_0.png)

你可以根据已完成的工作继续，也可以将网站上第 15 章文件夹中示例 15B 文件夹里的项目作为基础。

要添加在 plist 的新字典中保存运行余额的代码，请对 main.m 文件中的 main 函数进行清单 15-3 中的以下更改：

- 1. 在清单 15-3 中，删除 main.m 中 main 函数里粗体、斜体、带下划线的代码，并添加粗体代码。

- 2. 确保将 appDataPath 更改为此项目的文件夹名称。我复制了我的项目并将其放入名为示例 15C 的新文件夹中，但请在此处使用你自己的项目文件夹名称。

## 清单 15-3: 修改字典和 plist

```
#import <Foundation/Foundation.h>
#import "Destination.h"
int main (int argc, const char * argv[]) {
@autoreleasepool {
//NSString* appDataPath = @"/Users/Karl/Desktop/Example 15B/AppData.plist";
NSString* appDataPath = @"/Users/Karl/Desktop/Example 15C/AppData.plist";
NSMutableDictionary* appDictionary = [NSMutableDictionary alloc] initWithContentsOfFile:appDataPath];
```


```objc
NSDictionary* europeDictionary = appDictionary[@"Europe"];
NSString* europeSymbol = [[NSString alloc] initWithFormat:@"%@", europeDictionary[@"Symbol"]];
NSString* englandSymbol = [[NSString alloc] initWithFormat:@"%@", englandDictionary[@"Symbol"]];

double europeBudget = 1000;
double englandBudget = 2000;
NSMutableDictionary* budgetsDictionary = appDictionary[@"budgets"];
if (budgetsDictionary) {
    budgetsDictionary[@"Europe"] = @(europeBudget);
    budgetsDictionary[@"England"] = @(englandBudget);
}
else {
    NSNumber* europeBalance = @(europeBudget);
    NSNumber* englandBalance = @(englandBudget);
    budgetsDictionary = [[NSMutableDictionary alloc] initWithObjectsAndKeys:
        europeBalance, @"Europe",
        englandBalance, @"England", nil];
    appDictionary[@"budgets"] = budgetsDictionary;
}

NSLog(@"You have $%.2f to spend in Europe", europeBudget);
NSLog(@"You have $%.2f to spend in England", englandBudget);

NSString* europeText = [[NSString alloc] initWithFormat:@"%@", @"Europe"];
//Destination* europe = [[Destination alloc] initWithCountry:europeText andBudget:1000.00 withExchangeRate: 1.25];
Destination* europe = [[Destination alloc] initWithCountry:europeText withExchangeRate:1.25];
NSString* englandText = [[NSString alloc] initWithFormat:@"%@", @"England"];
//Destination* england = [[Destination alloc] initWithCountry:englandText andBudget:2000.00 withExchangeRate:1.50];
Destination* england = [Destination alloc]
```

## 列表 15-3（续）

```objc
initWithCountry:englandText andBudget:englandBudget withExchangeRate: 1.50];
for (int n = 1; n < 2; n++) {
    double transaction = n * 100.00;
    NSLog(@"Sending a $%.2f cash transaction", transaction);
    [europe spendCash:transaction];
    NSLog(@"Remaining budget $%.2f", [europe leftToSpend]);
    NSLog(@"Sending a $%.2f cash transaction", transaction);
    [england spendCash:transaction];
    NSLog(@"Remaining budget $%.2f", [england leftToSpend]);
}
[europe setExchangeRate:1.30];
[england setExchangeRate:1.40];
int n = 1;
while (n < 4) {
    double transaction = n * 100.00;
    NSLog(@"Sending a $%.2f credit card transaction", transaction);
    [europe chargeCreditCard:transaction];
    NSLog(@"Remaining budget $%.2f", [europe leftToSpend]);
    NSLog(@"Sending a $%.2f credit card transaction", transaction);
    [england chargeCreditCard:transaction];
    NSLog(@"Remaining budget $%.2f", [england leftToSpend]);
    n++;
}
NSNumber* europeBalance = @([europe leftToSpend]);
NSNumber* englandBalance = @([england leftToSpend]);
budgetsDictionary[@"Europe"] = europeBalance;
budgetsDictionary[@"England"] = englandBalance;
[appDictionary writeToFile:appDataPath atomically:YES];
}
return 0;
}
```

- 3. 单击项目窗口工具栏上的“运行”按钮来构建并运行应用程序。

您应该在调试器控制台中看到以下内容：

```
You have $1000.00 to spend in Europe
You have $2000.00 to spend in England
I'm off to Europe
I'm off to England
Sending a $100.00 cash transaction
Remaining budget: $900.00
Sending a $100.00 cash transaction
Remaining budget: $800.00
Sending a €100.00 credit card transaction
Remaining budget: $770.00
Sending a £100.00 credit card transaction
Remaining budget: $760.00
Sending a €200.00 credit card transaction
Remaining budget: $510.00
Sending a £200.00 credit card transaction
Remaining budget: $1480.00
Sending a $300.00 credit card transaction
Remaining budget: $1180.00
Sending a £300.00 credit card transaction
Remaining budget: $1060.00
```

您需要再次运行此程序以欣赏您的成果。在这样做之前，请注意最后两条“剩余预算”语句中的金额——分别为 $120.00 和 $1060.00（它们以粗体显示）。

- 4. 单击项目窗口工具栏上的“运行”按钮来构建并运行应用程序。

如您所见，起始预算（粗体）与您在第 3 步中注意到的结束预算相同（正如您所期望的那样）。

```
You have $120.00 to spend in Europe
You have $1060.00 to spend in England
I'm off to Europe
I'm off to England
Sending a $100.00 cash transaction
Remaining budget: $20.00
Sending a $100.00 cash transaction
Remaining budget: $960.00
Sending a €100.00 credit card transaction
Remaining budget: $-110.00
Sending a £100.00 credit card transaction
Remaining budget: $820.00
Sending a €200.00 credit card transaction
Remaining budget $-370.00
Sending a £200.00 credit card transaction
Remaining budget $540.00
Sending a €300.00 credit card transaction
Remaining budget $-760.00
Sending a £300.00 credit card transaction
Remaining budget $120.00
```

当然，运行几次后，您会发现自己负债累累。如果关闭然后重新打开项目，您实际上会在 AppData plist 中看到新条目。使用 Xcode plist 编辑器，选择 Budgets 字典条目并按 Delete 键，在字典中删除它，然后选择 文件>保存（或按 ⌘-S）。

如果在 plist 中看不到 Budgets 字典，且不想费事关闭然后重新打开项目，请在 AppData plist 中的任何键或值字段中单击，添加然后删除一个空格（我知道您实际上没有更改任何内容，但这就是要点）。然后选择 文件>保存 或按 ⌘-S。您会收到一条消息，指出“此文档的文件自您打开或保存以来已被另一应用程序更改”；单击 保存，您将回到原始预算。

您可以在网站上的 Example 15C 文件夹中找到完成的项目，该文件夹位于第 15 章文件夹中。

## 在单独文件中保存数据

当然，字典只是另一种属性列表对象，数组也是。因此，我不再将新的 Budgets 字典添加到 AppData plist 中，而是向您展示如何将预算数据保存在数组中。

您声明要保存的数组并将其初始化为 nil：

```
NSArray *tripBalance = nil;
```

您在此处添加一个新文件，因此需要为要保存的文件创建一个新路径：

```
NSString * balancePath = @"/Users/Karl/Desktop/Example 15D/BalanceData.txt";
```

请注意，文件名将为 BalanceData.txt，且位于 Example 15D 文件夹中。与 appData 类似，每次更改项目所在文件夹的位置或名称时，都需要更改路径。

![](img/c8314d682c4965b9dbd970a67d5e0ed1_374_0.png)

您再次从读取数据开始。读取您保存的数组与读取 plist 类似：

```
if ([[NSFileManager defaultManager] fileExistsAtPath: balancePath]) {
```

首先，您要求文件管理器（[NSFileManager defaultManager]）检查文件是否存在。（之前，您知道 plist 存在；只是不确定是否已添加 Budgets 条目。如果这是您第一次运行程序，文件不会存在。或者，您也可以直接读取文件并检查是否为 nil。）

如果文件存在，您使用其 initWithContentsOfFile: 方法读取数组（就像我对 plist 所做的那样），并将数组中的值复制到 europeBudget 和 englandBudget 变量中，就像之前所做的那样：

```
tripBalance = [[NSArray alloc] initWithContentsOfFile:balancePath];
europeBudget = [tripBalance[0] doubleValue];
englandBudget = [tripBalance[1] doubleValue];
}
```

如果文件不存在，您只需继续使用之前为 europeBudget 和 englandBudget 初始化的默认值。

![](img/c8314d682c4965b9dbd970a67d5e0ed1_374_1.png)

读取文件的另一种方法如下：

```
initWithContentsOfFile:options:error:
```

options: 参数让您控制文件系统缓存，这远超本书范围。error: 参数返回一个指向 NSError 对象的指针。我将此主题的探索留给您作为“个人”练习。

同样，在欧洲和英国吃喝玩乐之后，您需要保存所剩无几的余额：

```
tripBalance = [NSArray arrayWithObjects: europeBalance, englandBalance, nil];
[tripBalance writeToFile:balancePath atomically:YES];
}
```





你检查是否有一个在读取数据时创建的数组——这就是为什么你在声明时必须确保将其初始化为 nil 的原因。如果有，则释放它并创建一个新的。这是替换数组中每个对象的一种替代方法，这意味着你不需要可变数组。然后，就像你对字典所做的那样，你告诉数组将其自身写入文件。

你可以基于已完成的工作继续，或者使用网站上 Example 15C 文件夹中的项目作为基础，该文件夹位于 Chapter 15 文件夹中。

按照以下步骤使用文件来保存和检索程序的欧洲和英国预算：

- 1. 在清单 15-4 中，删除 main.m 中 main 函数里的粗体、斜体、下划线代码，并添加粗体代码。

我没有包含 main 的完整清单，因为你只会删除在前一部分“修改 plist”中添加的代码。

与其执行删除-添加操作，不如从网站上的 Example 15B 项目重新开始，并在之前部分添加代码的相同位置添加新代码。

- 2. 请务必将 appDataPath 改为本项目的文件夹名称。我复制了我的项目并将其放入一个新文件夹 Example 15D，但此处请使用你自己的项目文件夹名称。

- 3. 请注意，你有一个新的 NSString balancePath，用于保存新文件的路径。请务必将 balancePath 改为本项目的文件夹名称。

### 清单 15-4：将余额数据保存到数组中

```
//NSString* appDataPath = @"/Users/Karl/Desktop/Example 15C/appData.plist";
NSString* appDataPath = @"/Users/Karl/Desktop/Example 15D/appData.plist";
...
double europeBudget = 1000;
double englandBudget = 2000;
//NSMutableDictionary* budgetsDictionary = [appDictionary valueForKey:@"budgets"] ;
//if (budgetsDictionary) {
//    europeBudget = [[budgetsDictionary valueForKey:@"Europe"] doubleValue];
//}
// englandBudget = [budgetsDictionary valueForKey:@"England"] doubleValue];
//
//else {
    NSNumber* europeBalance = @( europeBudget );
    NSNumber* englandBalance = @( englandBudget );
    budgetsDictionary = [[NSMutableDictionary alloc] initWithObjectsAndKeys:europeBalance, @"Europe",
                                    englandBalance, @"England", nil];
    appDictionary[@"Budgets"] = budgetsDictionary;
}
NSArray* tripBalance = nil;
NSString* balancePath = @"/Users/Karl/Desktop/Example 15D/BalanceData.txt";
if ( [[NSFileManager defaultManager] fileExistsAtPath: balancePath] ) {
    tripBalance = [NSArray arrayWithContentsOfFile:balancePath];
    europeBudget = [tripBalance[0] doubleValue];
    englandBudget = [tripBalance[1] doubleValue];
}
NSLog(@"You have $%.2f to spend in Europe", europeBudget );
NSLog(@"You have $%.2f to spend in England", englandBudget );
...
NSNumber* europeBalance = @( [europe leftToSpend] );
NSNumber* englandBalance = @( [england leftToSpend] );
//budgetsDictionary = @{@"Europe" : europeBalance,
//budgetsDictionary[@"England"] = englandBalance;
//[appDictionary writeToFile:appDataPath atomically:YES];
tripBalance = [[NSArray alloc] initWithObjects: europeBudget, englandBudget, nil];
[tripBalance writeToFile:balancePath atomically:YES];
```

- 4. 单击项目窗口工具栏上的运行按钮来构建并运行应用程序。

你应该看到之前看到的相同结果。

这次，要重新开始，你需要删除创建的新文件 — BalanceData.txt，该文件位于你在 balancePath 中指定的路径。

你可以在网站上的 Example 15D 文件夹中找到完成的项目，该文件夹位于 Chapter 15 文件夹中。

## 将对象作为对象保存

本章向你展示了一种开始保存数据的好方法，但你还有其他方式。

在开发应用程序时，你会发现并非所有对象都由属性列表对象组成。即使在这个简单的应用程序中，你的 Destination 对象也有一个 Transaction 对象数组。

虽然大多数对象最终都可以解构为属性列表对象，但这需要大量工作，并且如果你向对象添加或删除内容，就需要更改所使用的逻辑——这可扩展性不高，对吧？

然而，Cocoa 确实提供了几种将对象作为对象保存的方法。我也将此留给你作为练习，请自行完成。

## 第 16 章

## 扩展对象的行为

### 本章内容

- 使用委托实现新事务
- 定义正式和非正式协议
- 使用类别扩展类

到目前为止，在你的应用程序中，有两种事务对象：CashTransaction 和 CreditCardTransaction。在现场测试应用程序时，我坐在威尼斯大运河边的一家酒吧里（意大利的酒吧供应咖啡，所以不要太兴奋），我需要一些欧元，于是去了 ATM。

我意识到，因为这不是我自己银行的 ATM，我可能需要支付 2 美元的交易费。我意识到需要添加一种新的事务类型——ATM。

在第 10 章中，你了解了如何使用继承来创建 CashTransaction 和 CreditCardTransaction 等子类，以实现子类特定的功能，其默认实现由超类定义，例如 Transaction 类中的 spend 功能。我还提到，你可以使用继承向子类添加新功能、新方法和新实例变量。

因此，使用继承来创建新子类是合理的。如果我这样做，由于多态性，除了定义新类之外，我对程序所做的唯一更改就是向 Destination 添加一个新方法（除了现有的 spendCash: 和 chargeCreditCard: 方法之外）—— useATM: 以创建新的 ATM 事务。

当你开始使用 UIKit 和 AppKit 框架时，你将使用继承来扩展框架类的行为并添加自己独特的应用程序行为。但是，有时出于某些技术或架构原因，继承可能不是一种选择。但并非全无希望。

Objective-C 允许你通过使用 *委托* 来实现几乎相同的事情，它使你能够实现由其他类定义的方法，以及 *类别*，它使你能够在不子类化的情况下扩展类的行为。

虽然你可能（暂时）不会在程序中使用委托和类别，但在框架中它们被大量使用。因此，为了使使用框架尽可能透明，我会在你自己偶然发现它们之前先向你解释它们。正如我提到的，框架为如何创建可扩展和可增强的应用程序提供了良好的模型，在本章中，你将看到一个实际示例。

为了向你展示如何做到这一点，我不是使用继承并修改 *Destination* 中的代码（或创建 *Destination* 子类）来实现 `useATM:`，而是向你展示如何通过使用委托和类别来完成同样的事情。

![](img/c8314d682c4965b9dbd970a67d5e0ed1_379_0.png)

我不是建议你以这种方式实现新的 *Transaction* 类型。恰恰相反：创建新的 *Transaction* 子类是做到这一点的最佳方式。我以这种方式向你展示如何使用委托和类别，仅仅是为了说明委托和类别的工作原理，因为对于初学者来说，这往往是 Cocoa 和 Objective-C 中较难理解的概念之一。

### 理解委托

我首先向你展示如何使用委托来创建一个类，该类实现 *Transaction*（委托者）类的 *spend* 方法，其行为与子类相同。

*委托* 是一种模式（我在第 11 章中解释模式），在 UIKit 和 AppKit 框架中被广泛用于在不子类化的情况下自定义对象的行为。相反，一个对象（框架对象）将实现其一个方法的任务委托给另一个对象。

要实现委托方法，你将应用程序所需行为的代码放入一个单独的（*delegate*）对象中。当对委托方提出请求时，由委托方调用代理对象的实现特定于应用程序行为的方法。

一个类委托的方法在 *协议* 中定义——类似于你在第 10 章的 *Transaction* 类中定义的“spend: 协议”。协议可以是 *正式* 或 *非正式* 的。我先从正式协议开始，然后逐步过渡到非正式协议。





## 使用协议

Objective-C 语言提供了一种方式，可以将方法列表（包括声明的属性）正式声明为协议。该语言和运行时系统支持正式协议。例如，编译器可以根据对象采用的协议来检查类型，对象可以报告是否符合某个协议。

## 声明协议

你使用 @protocol 指令来声明正式协议。如果你想创建一个 TransactionDelegate 协议，要求其代理实现 spend 消息（如其子类一样），你可以编写以下代码：

```
@protocol TransactionDelegate
@required
- (void) spend: (Transaction *) aTransaction;
@optional
- (void) transaction: (Transaction *) transaction spend:
    (double) amount;
@end
```

方法可以是可选的或必需的。如果你没有将方法标记为可选，则默认认为它是必需的；但你可以通过使用 @required 关键字来明确此指定。

我使用了一个必需方法 spend: 和一个可选方法 transaction:spend: 来声明 TransactionDelegate 协议。

更正式的表示形式是

```
@protocol ProtocolName
method declarations
@end
```

方法 transaction: (Transaction*) transaction spend: (double) amount 可能看起来有点奇怪。方法名是 transaction:spend:，你在一些框架协议中会看到这种示例，其中委托对象的指针是方法的第一个参数。

在第 17 章中，你将看到可以使用 Interface Builder 将对象连接到其代理。或者，你可以通过委托对象的 `setDelegate:` 方法或 `delegate` 属性以编程方式设置连接。在本章中，我将向你展示如何以编程方式设置连接。

通常，协议声明位于定义它的类的文件中。因此，你将在其自己的文件 `TransactionDelegate.h` 中创建 `TransactionDelegate` 协议声明。

## 创建协议

你从定义协议开始，因为这是最简单的步骤。你不会影响项目中当前的类；你只是添加一些将来会用到的东西。

如果你一直跟随我学习，我现在将扩展你在第 15 章中所做的内容。如果你想从干净的副本开始，可以使用网站上第 16 章 Start Here 文件夹中的项目。

要创建 `TransactionDelegate` 协议，请执行以下操作：

- 1. 在项目导航器中选择 `Classes` 组，然后选择 File>New File（或按 ⌘+N）以打开新文件对话框。
- 2. 在对话框最左侧的列中，首先在 Mac OS X 下选择 Cocoa；然后在右上角窗格中选择 Objective-C 协议，如图 16-1 所示。单击 Next。

![](img/c8314d682c4965b9dbd970a67d5e0ed1_381_0.png)

- 3. 在 Protocol 字段中输入 TransactionDelegate，然后单击 Next。
- 4. 单击 Create 将文件添加到项目并将其保存在默认位置。

你现在已将单个文件 TransactionDelegate.h 添加到项目中。每当你想要创建可以作为 Transaction 对象代理的类时，都会使用此协议作为起点。

- 5. 将清单 16-1 中粗体显示的代码添加到 TransactionDelegate.h。

## 清单 16-1：TransactionDelegate 协议

```
#import <Foundation/Foundation.h>
@class Transaction;

@protocol TransactionDelegate <NSObject>

@required
- (void) spend: (Transaction*) aTransaction;

@optional
- (void) transaction: (Transaction*) aTransaction
    spend: (double) anAmount;

@end
```

你已创建代理协议——即代理对象必须实现的一组方法，以及使用该代理的类可以执行的方法。接下来，你将向 Transaction 类添加代码，以使其在分配了 TransactionDelegate 对象时能够调用该对象。

## 向 Transaction 添加代理

到目前为止，你已创建一个协议，该协议定义了 Transaction 类应如何处理 spend: 方法。现在，委托 Transaction 的责任是调用其代理中的 spend: 方法。以下是在 Transaction 中执行此操作的方法：

- 1. 删除粗体、斜体、带下划线的代码，并将粗体代码添加到 Transaction.h 文件中。

```
#import <Foundation/Foundation.h>
#import "TransactionDelegate.h"
@class Budget;

@interface Transaction : NSObject {
//Budget *budget1;
//(NSNumber *amount;
NSString *name;
}
- (id) initWithAmount: (double) theAmount forBudget:
    (Budget*) aBudget;
- (void) spend;
@property (nonatomic) Budget *budget;
@property (nonatomic, id<TransactionDelegate> delegate);
@property (nonatomic,readonly) NSNumber *amount;
@end
```

你在这里做了几件事：

- a. 添加了实例变量 delegate。这是实现你在协议中指定的行为的对象。该对象声明为 id<TransactionDelegate>，以便编译器知道该对象实现了 TransactionDelegate 协议，并且 Xcode 可以在你尝试分配未实现该协议的对象时通知你。
- b. 删除了 budget 和 amount 实例变量。这些变量将重新创建为属性。
- c. 添加了三个属性：一个用于设置代理，另外两个用于允许代理访问 amount 和 budget 实例变量。这样做意味着你需要更改 CashTransaction.m 和 CreditCardTransaction.m 中的代码，但更改非常简单，你可以在更改 Transaction.m 后处理。

- 2. 删除粗体、斜体、带下划线的代码，并将粗体代码添加到 Transaction.m 文件中。

```
#import "Transaction.h"
#import "Budget.h"

@implementation Transaction
- (void) spend {
    if (self.delegate)
    {
    [self.delegate spend:self];
    }
}

- (id) initWithAmount: (double) theAmount forBudget:
    (Budget*) aBudget {
    if (self = [super init]) {
        //budget = aBudget;
        //amount = @(theAmount);
        self.budget = aBudget;
        self.amount = @(theAmount);
        return self;
    }
}

@end
```

你修改了 budget 和 amount 值的赋值语句，因为你将它们更改为属性，因此现在你的代码必须将其用作属性。将 budget 和 amount 更改为属性使其他类（例如 ATMTransactionDelegate）能够直接访问它们。

为了确保 Transaction 的子类尊重将 budget 和 amount 实现为属性，你需要按以下方式修改 CashTransaction.m 和 CreditCardTransaction.m：

- 1. 删除粗体、斜体、带下划线的代码，并将粗体代码添加到 CashTransaction.m 文件中。

```
- (void) spend {
    //[budget spendDollars: amount];
    [self.budget spendDollars: self.amount];
}
```

- 2. 删除粗体、斜体、带下划线的代码，并将粗体代码添加到 CreditCardTransaction.m 文件中。

```
- (void) spend {
    //[budget chargeForeignCurrency: [amount
    doubleValue]];
    [self.budget chargeForeignCurrency: [self.amount
    doubleValue]];
}
```

对 CashTransaction.m 和 CreditCardTransaction.m 的更改只是确保你的代码在父类中正式遵守将 budget 和 amount 实现为属性的要求。

到目前为止，Destination 从未创建过 Transaction 对象，其 spend: 方法也从未被调用过。然而，使用代理需要创建 Transaction 对象，这些对象在 Transaction 对象的 spend: 方法中调用代理的 spend: 方法。

由于这是正式协议，我可以假设，因为 spend: 是 @required，代理对象会实现它——如果类声明采用协议但未实现必需方法，编译器将拒绝构建你的程序。对于可选方法，我需要在执行前确定消息是否已实现。要了解可选方法 transaction:spend: 是否已由代理实现，我可以向代理发送此消息：

```
if ([delegate respondsToSelector:
    @selector(transaction:spend:)])
```

respondsToSelector: 是 NSObject 方法，用于告知是否已实现某个方法。因为我将 spend: 方法设为 @required，并且代理对象必须采用协议 TransactionDelegate，所以我不需要确定这一点。然而，我想向你展示 Objective-C 运行时可用的信息量有多大，以及如何为正式协议的可选方法和非正式协议的所有方法实现代理。

## 采用协议

采用协议在某些方面类似于声明超类。在这两种情况下，你都在向类添加方法。当你使用超类时，你添加的是继承的方法；当你使用协议时，你添加的是协议列表中声明的方法。类通过在超类名称后的尖括号中列出协议来采用正式协议：

```
@interface ClassName : ItsSuperclass < protocol list >

```

类可以采用多个协议，如果是这种情况，协议列表中的名称由逗号分隔：

```
@interface Translator : NSObject < English, Italian >

```

与其他任何类一样，你可以向采用协议的类添加实例变量、属性，甚至非协议方法。

在以下代码中，你将创建一个新类 ATMTransactionDelegate，它采用你刚才创建的 TransactionDelegate 协议。

使用以下步骤将类 ATMTransactionDelegate（将采用 TransactionDelegate 协议）添加到你的项目中：



- 1. 在项目导航器中选择 Classes 文件夹，然后选择 文件 > 新建文件（或按 ⌘-N）以打开新建文件对话框。

  这会告诉 Xcode 将新文件放置在 Classes 组中。

- 2. 在对话框最左侧的列中，首先在 OS X 下选择 Cocoa；然后在右上角窗格中选择 Objective-C 类。单击 Next。您将看到一个要求提供更多信息的新屏幕。

- 3. 在 Class 字段中输入 ATMTransactionDelegate，并确保在 Subclass Of 下拉菜单中选择了 NSObject。然后单击 Next。

  这是将处理 ATM 交易的新类。

- 4. 选择保存类文件的位置，然后单击 Create。

- 5. 将加粗的代码添加到 ATMTransactionDelegate.h 文件中。

```
#import <Foundation/Foundation.h>
#import "TransactionDelegate.h"

@interface ATMTransactionDelegate : NSObject
<TransactionDelegate> {
}

@end
```

您需要导入声明协议的头文件，因为您所采用的协议中声明的方法未在其他地方声明——在此例中，正如我所说，您将在 TransactionDelegate.h 文件中声明该协议。

- 6. 将加粗的代码添加到 ATMTransactionDelegate.m 文件中。

```
#import "ATMTransactionDelegate.h"
#import "Transaction.h"
#import "Budget.h"

@implementation ATMTransactionDelegate

- (void) spend: (Transaction *) aTransaction {
    NSNumber *atmAmount = @( [aTransaction.amount doubleValue] + 2.00 );
    [aTransaction.budget spendDollars: atmAmount];
}

@end
```

当您采用一个协议时，必须实现该协议声明的所有必需方法；否则，编译器会发出警告。正如您所见，ATMTransactionDelegate 类确实定义了 TransactionDelegate 协议声明的所有必需方法。正如我所说，您可以向采用协议的类添加实例变量、属性，甚至非协议方法，尽管您的 ATMTransactionDelegate 只是一个实现必需协议方法的类。

正如您所见，这个新交易本质上是一个美元交易，它会添加 ATM 收取的 $2.00“便利”费。因为 Transaction 将其金额存储为 NSNumber，所以您的代码必须先获取其包含的值，向其中加上 2.00，然后再将其转换回 NSNumber。

![](img/c8314d682c4965b9dbd970a67d5e0ed1_387_0.png)

尽管 ATMTransactionDelegate 实现了 Transaction 对象使用的协议，但它并不会自动获得对 Transaction 对象实例变量的访问权限。这就是为什么您将 amount 和 budget 设为 Transaction 类的属性，并传递一个指向 Transaction 对象的指针，以便 ATMTransactionDelegate 可以访问这些实例变量。

我不会实现可选方法；我只是想向您展示如何声明一个。

![](img/c8314d682c4965b9dbd970a67d5e0ed1_387_1.png)

您将遇到一些类——并且很可能自己编写一些——这些类采用协议并处理其他职责。例如，Destination 类维护一个包含所有交易的 NSMutableArray；如果您要编写一个 iOS 或 OS X 应用来显示该交易列表，您可能会使用一个 Apple 用户界面类，该类显示一个滚动表格，并需要一个代理来为表格的每一行提供每笔交易的金额。然后，您会让 Destination 采用并实现用户界面类所需的代理协议，以提供滚动表格。

## 分类

要完成 ATM 交易的实现，您需要向 Destination 添加一个方法来处理 ATM 交易，就像处理现金和信用卡一样。首选方法是将新方法添加到 Destination 类，或向子类添加新方法（如果您拥有源代码，就像框架的情况一样，您必须添加子类），但我要向您展示另一个 Objective-C 特性。

Objective-C 所使用的动态运行时分发机制的一个特性是，您可以在不进行子类化的情况下向现有类添加方法。Objective-C 中这些新方法的术语是分类。一个分类

![](img/c8314d682c4965b9dbd970a67d5e0ed1_388_0.png)

使您能够向现有类添加方法——即使是您没有源代码的类。这是一个强大的特性，使您能够扩展现有类的功能。

使用分类，您还可以将自己的类的实现拆分到多个文件中。

我将如何使用分类向我的 Destination 类添加 useATM: 方法？我将从创建一个名为 ATM 的新分类开始：

```
@interface Destination (ATM)
```

这很像类接口声明——区别在于分类名称列在类名后面的括号内，并且您没有超类（也没有冒号）。与协议不同，分类 _确实_ 有权访问类的所有实例变量和方法。我指的是所有，甚至包括声明为 `@private` 的变量，但您需要导入它所扩展的类的接口文件。您也可以添加任意数量的分类。

您可以通过在接口文件的分类名称下声明方法，并在实现文件的同一名称下定义方法，来向类添加方法。您不能做的是添加其他实例变量。

分类添加的方法真正诚实地成为类类型的一部分；它们不被视为“步骤方法”。您使用 ATM 分类添加到 Destination 的方法成为 Destination 类的一部分，并被该类的所有子类继承，就像其他方法一样。分类方法可以执行类本身中定义的方法所能做的任何事情。在运行时，没有区别。

因此，要向 Destination 添加这个新方法 useATM:，您按以下方式创建一个分类：

- 1. 在项目导航器中选择 Classes 组，然后选择 文件 > 新建文件（或按 ⌘+N）以打开新建文件对话框。

  这会告诉 Xcode 将新文件放置在 Classes 组中。

- 2. 在对话框最左侧的列中，首先在 OS X 下选择 Cocoa；然后在右上角窗格中选择 Objective-C 分类。然后单击 Next。

  您将看到一个要求提供更多信息的新屏幕。

- 3. 在 Category 字段中输入 ATM，并确保在 Category on 下拉菜单中选择了 Destination；然后单击 Next。

- 4. 单击 Create 以在默认位置保存文件。

Xcode 将这些文件命名为 Destination+ATM.h 和 Destination+ATM.m，如图 16-2 所示。这意味着您一眼就能看出这是 Destination 类的一个名为 ATM 的分类。

![](img/c8314d682c4965b9dbd970a67d5e0ed1_389_0.png)

图 16-2：添加到 Xcode 的 Destination+ATM 分类。

- 5. 在桌面上创建一个文件夹来存储项目使用的数据文件——AppData.plist 和 BalanceData.txt。请务必将 main.m 中的 AppDataPath 和 balanceDataPath 改为本项目的文件夹名称。

我复制了我的项目并给它起了一个新名字：示例 16，但请在此处使用您自己的项目名称和用户帐户名称。请确保 AppData.plist 存在于您为此项目创建的新文件夹中。程序会检查 BalanceData.txt 是否存在，但它期望在您指定的路径中已经找到 AppData.plist。

```
// NSString* appDataPath = @"/Users/Karl/Desktop/Example15D/AppData.plist";
NSString* appDataPath = @"/Users/Karl/Desktop/Example16D/AppData.plist";
// NSString* balancePath = @"/Users/Karl/Desktop/Example15D/BalanceData.txt";
NSString* balancePath = @"/Users/Karl/Desktop/Example16D/BalanceData.txt";
```

- 6. 将加粗的代码添加到 Destination+ATM.h 文件中。

```
#import "Destination.h"

@interface Destination (ATM)
- (void) useATM: (double) amount;
@end
```

- 7. 删除被注释掉的粗体、斜体、下划线代码，并将加粗的代码添加到 Destination+ATM.m 文件中。

```
#import "Destination+ATM.h"
#import "Transaction.h"
#import "ATMTransactionDelegate.h"

@implementation Destination (ATM)

- (void) useATM: (double) amount {
    ATMTransactionDelegate *aTransactionDelegate =
    [[ATMTransactionDelegate alloc] init];
    Transaction *aTransaction = [[Transaction alloc]
    initWithAmount: amount forBudget: theBudget];
    aTransaction.delegate = aTransactionDelegate;
    [transactions addObject:aTransaction];
    [aTransaction spend];
}

@end
```

新的 useATM: 方法与之前的 destination 方法几乎相同；您甚至将交易添加到了 transactions 数组中。唯一的区别在于，您正在创建一个 Transaction 对象和一个将实现 spend: 消息的代理，并在 useATM: 方法中使用其代理更新交易对象。

图 16-3 显示了 Destination+ATM 的 useATM:、Transaction 的 spend: 和 ATMTransactionDelegate 的 spend: 方法之间的关系。

图 16-3：从 useATM: 到 Transaction spend: 到 ATMTransactionDelegate spend:。

![](img/c8314d682c4965b9dbd970a67d5e0ed1_390_0.png)




本可以不创建所有这些新文件，只需将实现和接口塞进现有文件中就轻松多了。我选择走“艰难”的路，是因为我希望你了解如何构建一个真正的应用程序。将来你会感谢我的。

- 8. 在 main.m 中 main 函数的 #import 组的某处，添加 #import "Destination+ATM.h"
- 9. 向下滚动，在 main.m 中 main 函数的 while 循环之后，添加以下代码行——这将是你唯一的 ATM 交易：

```
NSLog (@"Sending a $50.00 ATM transaction");
[europe useATM: 50];
NSLog (@"Remaining budget $%.2f", [europe leftToSpend]);
```

- 10. 删除任何之前的 balanceData.txt 文件——这样更容易看出你更新后的应用程序运行正确。

- 11. 单击项目窗口工具栏上的运行按钮来构建并运行应用程序。

你应该在调试器控制台中看到以下内容。我将新交易加粗显示。

```
You have $1000.00 to spend in Europe
You have $2000.00 to spend in England
I’m off to Europe
I’m off to England
Sending a $100.00 cash transaction
Remaining budget $900.00
Sending a $100.00 cash transaction
Remaining budget $1900.00
Sending a $100.00 credit card transaction
Remaining budget €77.00
Sending a €100.00 credit card transaction
Remaining budget $1760.00
Sending a €200.00 credit card transaction
Remaining budget $510.00
Sending a €200.00 credit card transaction
Remaining budget $1480.00
Sending a €300.00 credit card transaction
Remaining budget $120.00
Sending a £300.00 credit card transaction
Remaining budget $1060.00
Sending a $50.00 ATM transaction
Remaining Budget $68.00
```

请务必删除 BalanceData.txt 文件，以便你的预算余额在代码中初始化，而不是来自之前的运行。

## 使用分类

你可以以以下方式使用分类：

- 扩展由其他实现者定义的类（而不是子类化——这正是你刚才为 Destination 做的）。
- 声明非正式协议——我告诉过你我会回到这个话题。你在这里已经绕了一圈，所以我来考察非正式协议。

## 定义非正式协议

除了正式协议，你还可以通过在分类声明中对方法进行分组来定义非正式协议：

```
@interface Transaction (TransactionDelegate)
- (void) spend;
@end
```

事实上，如果你将前面的代码添加到 Transaction.h 文件，并按如下方式更改 ATMTransactionDelegate.h

```
@interface ATMTransactionDelegate : NSObject/* <TransactionDelegate> */
```

你的程序将以相同的方式工作。

由于非正式，在分类中声明的协议不会获得太多语言支持。例如，你在编译时不会得到类型检查。

当所有方法都是可选的（例如用于委托）时，非正式协议可能很有用，但通常最好使用带有可选方法的正式协议。

我在这里包含非正式协议是因为它们被 Cocoa 使用，尤其是在 Mac 上的 AppKit 中。

## 添加 iPhone 用户界面

### 本章内容

- 将用户界面轻松添加到模型上
- 使用 Interface Builder 创建用户界面
- 向视图添加控件
- 创建视图控制器
- 在 iPhone 模拟器中启动应用程序

我一直在向你保证，至少从第 11 章开始，如果你创建了正确的类结构，添加用户界面将很容易。正如你所见，我当时说这话并没有夸大。唯一的挑战将是实际找出如何在本章中为 iPhone 创建用户界面，以及在第 18 章中为 Mac 创建用户界面。要做到这一点，你需要了解名为 Interface Builder（Xcode 的一部分）的程序的基础知识，你使用它来构建用户界面。

在此过程中，我还将我谈到的若干与创建可增强和可扩展应用程序相关的概念联系起来。框架，正如我一再说的那样，是可增强性和可扩展性的典范，现在你终于明白了原因。它们被创建为可重用，因此你可以将框架构建者构建的技术集成到你自己的程序中。框架也被创建为可扩展，因此你可以超越框架构建者的意图，添加你自己的创造性增强功能，使用框架使你的应用程序与其他每个应用程序不同。

不过，当你完成本章和第 18 章后，你会发现关于开发 iPhone 和 Mac OS X 应用程序的一件事：你需要更多地了解两者。因此，我建议你获取 Neal Goldstein 编写的 iPhone Application Development For Dummies，第 4 版 和 Karl Kowalski 编写的 Mac Application Development For Dummies（均由 John Wiley & Sons, Inc. 出版）的副本。

我先从 iPhone 开始，然后在下一章转到 Mac。即使你只对其中一个平台感兴趣，我也鼓励你阅读这两章，因为我在每一章中讨论了可扩展性的不同方面。

本章将侧重于 iPhone 开发，但你可以将在这里学到的经验应用于为 iPad 开发。

## 创建你的项目

要开发 iPhone 应用程序，你需要在 Xcode 项目中工作——就像你迄今所做的那样。唯一的区别是，这次你要创建一个 iPhone 项目。

那么，让我们开始吧。按照以下说明创建 iPhone 应用程序 Xcode 项目：

- 1. 如果 Xcode 未运行，请启动它。
- 2. 选择 文件 > 新建项目 来创建新项目，或按 Shift-⌘-N。
- 3. 在新建项目窗口（见图 17-1）中，在 iOS 标题下单击 应用程序。

和以前一样，当你选择模板时，主窗格下方会显示模板的简要描述。如你所知，这些选项中的每一个实际上都是一个生成一些代码的模板。在过去，当你使用基础命令行工具时，该代码非常少。然而，现在你将看到更多内容。

![](img/c8314d682c4965b9dbd970a67d5e0ed1_395_0.png)

图 17-1：新建项目助理。

- 4. 从显示的选项中选择 单视图应用程序，然后单击 下一步。

Xcode 会显示一个屏幕，要求你输入更多信息。

在 产品名称 字段中输入名称 iVacation。在 公司标识符 字段中输入标识符，在 设备 弹出菜单中选择 iPhone，并将 类前缀 输入为 iVacation。确保 已启用自动引用计数 复选框被选中，其他项未被选中，然后单击 下一步。

公司标识符可以是你选择的任何内容，但 Apple 建议使用反向域名，就像我在图 17-2 中所做的那样。类前缀由 Xcode 用于为 Xcode 在创建项目时自动为你创建的类命名。我在这里不解释分镜图或单元测试。我会在第 13 章中介绍自动引用计数，为了保持简单，我在本项目中启用了它。

![](img/c8314d682c4965b9dbd970a67d5e0ed1_396_0.png)

图 17-2 为你的 iPhone 项目选择选项。

- 5. 选择保存位置，然后单击 创建。

单击 创建 后，Xcode 会创建项目并在 工作区 窗口中打开它。

如果你此时浏览项目，你会看到为你生成的代码，这些代码完成了初始化应用程序所需的许多操作。你还会看到一些被注释掉的代码。我稍后会讲解与本应用程序相关的内容。

请注意，工作区窗口工具栏上的 方案 弹出菜单显示 iPhone 5.1 模拟器（或 iOS 的最新版本）。如果不是，请从弹出菜单中选择它。

在设置好项目后，你现在可以使用 Interface Builder 了——这是 Xcode 中用于设计和构建用户界面的部分。Interface Builder 使用 .xib 文件，当你选择项目模板来创建单视图应用程序时，Xcode 方便地为你创建了这些文件。

## 使用 Interface Builder 创建用户界面

以下是使用 Interface Builder 创建用户界面的方法：

- 1. 在 项目导航器（工作区窗口左侧）中，如果 iVacation 文件夹尚未打开，请单击其旁边的三角形以将其展开，如图 17-3 所示。

- 2. 单击 iVacationViewController.xib 文件。

这样做会使用 Interface Builder 打开 .xib 文件。如果你以前从未使用过这个程序，你会看到类似图 17-4 所示的内容。（如果你已经使用过 Interface Builder，你会看到你上次离开时的窗口。）

![](img/c8314d682c4965b9dbd970a67d5e0ed1_397_0.png)

图 17-3：iVacation 项目窗口。




![](img/c8314d682c4965b9dbd970a67d5e0ed1_398_0.png)

图 17-4: Interface Builder 正在编辑 .xib 文件。

Interface Builder 不仅仅是一个用于构建图形用户界面的程序。如你所见，它与 Objective-C 配合工作，让你构建（并在运行时自动创建）既用于用户界面的对象，也用于为你的应用程序提供基础架构的对象。

## XIB 文件

Interface Builder 最初是在 NeXT Computer 开发的，它创建的文件被称为 nib 文件，源自 NeXT Interface Builder。nib 文件是一种特殊的资源文件，用于存储你使用 Interface Builder 编辑器创建的 iOS 用户界面。最初，nib 文件包含二进制数据——全是 1 和 0——对于人类来说相当难以阅读。xib 文件是原始 nib 文件的 XML 版本，这些是 Interface Builder 编辑器用来存储你为应用程序创建的所有用户界面信息的用户界面资源文件。然而，在你完成的应用程序深处存储着一个 .nib 文件，它是你使用 Interface Builder 创建和编辑的 .xib 文件的编译版本。

- 3. 单击“显示或隐藏实用工具”按钮，或按 ⌘-Option+0（零）。

你的项目窗口现在应该看起来如图 17-5 所示。确保在 Library 窗格顶部的 Library 选择器栏中选中了“显示对象库”（Show the Object Library），并且在模式选择器下方的类别菜单中选中了“对象”（Objects）。

我调整了项目窗口的大小，以便在编辑器中同时显示完整的 iPhone 屏幕和实用工具窗格的内容。对象库中包含了你用来构建用户界面的所有组件。这些包括你在 iPhone 屏幕上看到的东西——例如标签、按钮和文本字段——以及你需要创建支持视图（和你的模型）的“管道”的东西，例如我在第 11 章中解释的控制器。本章你不需要添加任何对象，但在第 18 章中需要。

如你所见，当你从模板创建项目时，Xcode 创建了 iVacationViewController.xib。在 Interface Builder 编辑器画布中，如图 17-4 所示，一个视图已经存在，这就是你将在 iPhone 屏幕上看到的内容。现在添加一些文本字段、按钮和标签，以便你可以输入交易并显示剩余预算。当你的应用程序启动时，这些项目会为你创建并在屏幕上显示。

![](img/c8314d682c4965b9dbd970a67d5e0ed1_399_0.png)

图 17-5: Interface Builder 和对象库。

- 4. 从对象库中拖动一个文本字段（Text Field）项目到视图窗口，以添加文本输入字段，如图 17-6 所示。
- 注意 Interface Builder 显示的蓝色线条（在边框处）。它们的存在是为了帮助你遵循 Apple 用户界面指南。（这些线条在屏幕上最清晰。）
- 文本字段（Text Field）允许你输入数据，你将在这里输入交易金额（是的，不再有 for 和 while 循环中自动生成的交易了——我打赌你从未想过这会永远结束）。

![](img/c8314d682c4965b9dbd970a67d5e0ed1_400_0.png)

图 17-6: 添加文本字段。

- 5. 从对象库窗口将一个标签（Label）项目拖动到视图窗口，如图 17-7 所示。
- 你又看到了蓝色线条，它们可以帮助你对齐项目。
- 标签在视图中显示静态文本（用户无法编辑静态文本）。

- 6. 在标签中双击以输入 100,000.00（默认预算——我真希望如此），如图 17-8 所示。
- 当应用程序启动并在应用程序有机会填充实际预算之前，这会短暂显示。我这样做是为了在标签中为显示预算提供足够的空间。
- 或者，你可以通过选择标签并使用你看到的选择点来扩展标签宽度。然后双击标签文本并删除文本“Label”——这样，当你启动应用程序时，标签中将不会显示任何内容。

![](img/c8314d682c4965b9dbd970a67d5e0ed1_401_0.png)

图 17-7: 添加标签。

![](img/c8314d682c4965b9dbd970a67d5e0ed1_401_1.png)

图 17-8: 我的默认预算。

- 7. 再拖入两个标签。分别双击每个标签并输入 Transaction 和 Balance。

- 8. 拖入两个圆角矩形按钮（位于标签和文本项目之间），分别双击每个按钮，并输入 Cash 和 Charge。

完成后，你的窗口应该看起来如图 17-9 所示。

这看起来相当丑陋，但它向你展示了很多。虽然我说这是一门速成课程，但我认为你应该对窗口颜色做些什么。

- 9. 在视图窗口中单击视图的背景以选择视图本身（而不是任何标签或文本字段）。单击检查器选择器栏上的“显示属性检查器”按钮，或按 ⌘-Option-4。

属性检查器出现在检查器窗格中，如图 17-10 所示。我调整了项目窗口的大小以显示属性检查器中的所有项目。

注意检查器选择器栏上显示的六个图标。它们分别对应文件、快速帮助、身份、属性、大小和连接检查器，你可以在这里或从“视图 > 实用工具”菜单中选择它们。

![](img/c8314d682c4965b9dbd970a67d5e0ed1_402_0.png)

图 17-9: iVacation 的用户界面。

![](img/c8314d682c4965b9dbd970a67d5e0ed1_403_0.png)

图 17-10: 属性检查器。

- 10. 在属性检查器中单击背景下拉菜单的左侧。

将出现一个颜色选择器——如果你单击了背景按钮的右侧，则会看到一个下拉菜单，你需要从菜单中选择“其他”以显示颜色选择器。它不是蜡笔盒，单击颜色窗口顶部的“蜡笔盒”按钮，如图 17-11 所示。

![](img/c8314d682c4965b9dbd970a67d5e0ed1_403_1.png)

图 17-11: 更改背景颜色。

- 11. 在颜色选择器中选择“石灰绿”蜡笔，将背景颜色选择从灰色更改为绿色。

你应该在屏幕上看到颜色选择的结果。随意尝试不同的颜色，找到最适合你风格的那一种。

现在，我想向你展示如何再做几件事，让用户界面更像 iPhone 风格。

- 12. 单击正在显示 100,000.00 的标签。

请注意，选择视图而不是标签会更改你在属性检查器中看到的内容。

- 13. 在检查器窗口中，在“布局”旁边，在对齐控件中选择“居中”，如图 17-12 所示。

这使得预算中剩余的金额保持在余额标签上方居中。

最后，如果你在 iPhone 上触摸文本字段，或在模拟器中单击其中一个，将自动显示键盘。默认键盘同时包含文本和数字，但你可以使用检查器自定义键盘。

![](img/c8314d682c4965b9dbd970a67d5e0ed1_404_0.png)

图 17-12: 使用属性检查器将标签显示居中。

- 14. 在视图窗口中单击文本字段，单击键盘下拉菜单，并选择“数字和标点”，如图 17-13 所示。

- 15. 要查看你的用户界面在 iPhone 上的样子，请单击运行按钮。图 17-14 显示了最终结果。

- 16. 再次将 Xcode 窗口设为活动窗口。

如果你找不到它或将其最小化了，只需单击 Dock 中的 Xcode 图标。iVacation 项目仍应是活动项目。（你始终可以通过查看工作区窗口顶部的项目名称来判断活动项目。）

![](img/c8314d682c4965b9dbd970a67d5e0ed1_405_0.png)

当你单击运行按钮时，Xcode 会将你的应用安装到 iPhone 模拟器并启动模拟器，显示用户界面。

模拟器允许你在 Mac 上通过模拟 iPhone 来调试应用程序并进行其他测试。不过，与触摸不同，你需要使用鼠标。你也可以使用在 iPhone 上看到的键盘，用鼠标一次点击一个键，或者使用运行模拟器的 Mac 上的“真实”键盘。

这只是你可以使用 Interface Builder 完成的工作的一小部分，而且只是很小的一部分。现在是时候回到 Xcode，完成运行应用程序所需的少量代码了。然后你回到 Interface Builder，我将向你展示如何将所有内容连接起来，以便在应用程序启动时，你就准备就绪。




## 实现用户界面

如前所述，将用户界面连接起来所需的编码工作量很小。

![](img/c8314d682c4965b9dbd970a67d5e0ed1_406_0.png)

图 17-14：用户界面的全部风采。

![](img/c8314d682c4965b9dbd970a67d5e0ed1_406_1.png)

在本节中，我将扩展你在第 16 章中所做的工作。如果你想从你上次停止的地方开始使用项目的干净副本，可以使用第 17 章文件夹中第 17 章 Start Here 文件夹网站上的项目。

首先要做的是将度假项目（来自第 16 章）的 Groups & Files 列表中 Classes 文件夹里的所有类复制到 iVacation 项目中。我在第 11 章中向你展示了如何操作——你可以在图 17-15 中看到如何操作。

![](img/c8314d682c4965b9dbd970a67d5e0ed1_407_0.png)

图 17-15：将类复制到新项目。

![](img/c8314d682c4965b9dbd970a67d5e0ed1_407_1.png)

请务必选中“将项目复制到目标组文件夹”复选框，并在复制对话框弹出时，确保“添加到目标”部分中 iVacation 的复选框已被选中。

我也可以选择“项目”->“添加到项目”，或按 ⌘+Option+A，导航到度假项目文件夹，然后选择要添加的类。

虽然为 iPhone 和 Mac OS 开发非常相似，但仍存在一些差异。

迄今为止，你一直使用 Foundation 头文件。但对于 iPhone 开发，你需要更改这一点。你需要将类的 .h 文件中的 #import <Foundation/Foundation.h> 替换为 #import <UIKit/UIKit.h>。你可以用两种方法之一来完成。

你可以逐个检查所有 .h 文件并逐个替换语句。或者，你可以执行全局查找和替换。因为我基本上很懒，所以我更喜欢后者。

要执行全局查找和替换，请执行以下步骤：

- 1. 按 ⌘+Option+Shift+F 或选择“编辑”->“查找”->“在工作区中查找和替换”。这会将项目导航器窗格更改为图 17-16 中所示的内容。

![](img/c8314d682c4965b9dbd970a67d5e0ed1_408_0.png)

图 17-16：使用查找和替换。

![](img/c8314d682c4965b9dbd970a67d5e0ed1_408_1.png)

图 17-17：查找 #import 语句。

- 2. 在“替换”字段中输入 #import <Foundation/Foundation.h>（如果尚未存在），然后按 Return。这将列出所有出现项。你应该看到六个，如图 17-17 所示。

- 3. 在“替换”字段下方的文本字段中输入 #import <UIKit/UIKit.h>，然后单击“全部替换”。

你会看到一个对话框，询问是否要让 Xcode 为你的项目创建快照。Xcode 正在努力保护你和你的工作安全，但你目前不需要此功能。

- 4. 单击“禁用”以关闭对话框，Xcode 将执行全局查找和替换。图 17-18 显示了结果。

![](img/c8314d682c4965b9dbd970a67d5e0ed1_409_0.png)

图 17-18：已查找并替换。

创建项目时，Xcode 会为你提供两个类作为起点。第一个是 iVacationAppDelegate 类。这是一个使用我在第 16 章中讨论的那种正式协议实现的委托。如果你单击 iVacationAppDelegate.h 文件，可以看到以下内容：

```
@interface iVacationAppDelegate : NSObject <UIApplicationDelegate>
```

如果你查看 iVacationAppDelegate.m 文件，会发现 application:didFinishLaunchingWithOptions: 是由模板自动实现的。在此处添加代码可以让你有机会执行应用程序级初始化。例如，你可能想要在此处恢复一直保存的余额数据。你可以看到，这里的代码对 `viewController` 和 `window` 进行了一些巧妙的操作。你还经常会实现 `applicationWillTerminate:`，它让你在应用程序关闭前执行必要的操作。你很可能会在此处保存余额数据。本书不深入讨论这一点，但欢迎你自己尝试。

这是使用第 16 章中解释的 Objective-C 特性创建可扩展应用程序的一个绝佳示例。框架知道如何创建和运行“通用” iPhone 应用程序所需的一切，但它无法知道你针对特定应用程序需要做什么。为了解决这个问题，框架设计者创建了一个（正式的）UIApplicationDelegate 协议供你采用，其中包含多种方法，你可以实现这些方法来参与应用程序运行过程。正如我在第 16 章中解释的，这是一种框架必须依赖你的代码的情况，因为它不知道你想如何初始化或关闭应用程序。这里不适用子类化（应用程序对象在启动时创建，在你的单个应用程序甚至还没出现雏形之前）。

你现在要关注的是 `iVacationViewController`。在第 11 章中，我解释了模型-视图-控制器（MVC）模式。如果你打算开发 iOS 应用，理解它至关重要，所以如果你对这个话题还不太清楚，请参阅第 11 章。`iVacationViewController` 在 MVC 模式中扮演控制器的角色。事实上，你在 Interface Builder 中创建的视图是模式的视图部分，你刚刚添加的所有类都是模型，Destination 对象充当控制器到模型的接口。看，一切最终都吻合了。

`iVacationViewController` 负责将数据从模型传递到视图（你在 Interface Builder 中创建的视图）以进行显示（例如那个 `Balance` 标签），并负责向模型发送消息以使用新信息（例如事务）更新自身。`iVacationViewController` 还负责视图控制操作（文本字段输入和现金与收费按钮）。

你首先输入实现这些视图控制器职责所需的部分。你通过编辑 Objective-C 文件添加一些内容，并通过使用 Interface Builder 添加一些内容。

我从你需要添加到 `iVacationViewController.h` 文件的一些内容开始：

- 1. 转到 Xcode 项目窗口，在项目导航器窗格中，单击 `iVacation` 旁边的三角形以展开文件夹。
- 2. 从 `iVacation` 文件夹中选择 `iVacationViewController.h` — `iVacationViewController` 的头文件。
- 3. 在头文件中查找以下代码行：

```
#import <UIKit/UIKit.h>
@interface iVacationViewController : UIViewController
@end
```

- 4. 将以下四行代码（以粗体表示）键入到 iVacationViewController.h 文件中：

```
#import <UIKit/UIKit.h>
@class Destination;
@interface iVacationViewController : UIViewController
{
    Destination    *europe;
}
@end
```

@class Destination 声明 Destination 类，与之前一样。iVacationViewController 创建 Destination 对象，Destination *europe 是 iVacationViewController 用于向 Destination（模型接口）发送消息的实例变量。我向你展示如何在此示例中仅实现一个目标。在实际应用程序中，你可能会有一个目标数组。

## 添加 Outlet

以下是将你的可视化界面与 ViewController 代码连接的方法：

- 1. 在项目导航器窗格中，选择 iVacationViewController.xib 以打开 Interface Builder。
- 2. 单击“显示助理编辑器”按钮，并调整项目窗口大小，以便可以看到完整的 iPhone 屏幕，如图 17-19 所示。

助理编辑器将帮助你在用户界面元素（即 .xib 文件）与 iVacationViewController 的 Objective-C 头文件和源文件之间建立连接。助理编辑器在单独的编辑器中打开 iVacationViewController.h 文件。

![](img/c8314d682c4965b9dbd970a67d5e0ed1_412_0.png)

图 17-19：助理编辑器。

- 3. 单击并按住文本字段，按住 Control 键，然后将文本字段拖动到助理编辑器中显示的 iVacationViewController.h 文件中，位于文件中 @end 语句的上方，如图 17-20 所示。

你正在为应用程序添加一个 outlet，它将 Objective-C 文件中的代码与 .xib 文件中的用户界面项目连接起来。iVacationViewController 类现在可以使用此 outlet 引用 iPhone 屏幕上的文本字段。Xcode 会显示一个小对话框，你需要填写以标识此连接的组件，如图 17-21 所示。

- 4. 输入 transactionField 作为连接的名称，然后单击“连接”按钮。
- 5. 对 100,000.00 标签重复上述两个步骤，并输入 balanceField 作为连接的名称。




![](img/c8314d682c4965b9dbd970a67d5e0ed1_413_0.png)

图 17-20: 建立出口连接。

图 17-21: 编辑出口连接。

![](img/c8314d682c4965b9dbd970a67d5e0ed1_413_1.png)

如我所说，视图控制器将视图与模型连接起来。在视图中，用户将在你刚刚添加到视图中的 `UITextField`（实现文本字段的对象）里输入交易金额，并在 `UILabel`（实现标签的对象）中显示余额。但是，要从文本字段获取信息并更新标签文本，你需要知道这些对象的位置。幸运的是，框架的设计旨在让你轻松且优雅地完成此操作。视图控制器可以通过一种称为 outlet 的特殊实例变量来引用 nib（即 .xib 文件）中的对象。使用辅助编辑器，你已经完成了两件事：

- 1. 在代码中声明了一个 outlet
- 2. 告诉 Interface Builder 将 outlet 指向你刚刚创建的视图中的文本字段

然后，当你的应用程序初始化时，文本字段和标签 outlet 会自动分别用指向 `UITextField` 和 `UILabel` 对象的指针进行初始化。然后，你可以在代码中使用这些 outlet 来获取用户在文本字段中输入的文本，并在标签中显示余额。很酷，不是吗？

## @synthesize

在 `iVacationViewController.m` 中，你会注意到辅助编辑器还添加了两个如下所示的指令：

@synthesize transactionField;
@synthesize balanceField;

这些指令告诉编译器为添加到 `iVacationViewController.h` 的两个属性合成 getter 和 setter 方法。Xcode 不再要求存在 @synthesize 指令，但辅助编辑器仍会将这些内容放入实现文件中。无论有没有它们，你的代码都能正确构建和运行。

辅助编辑器已将两个 @property 实例变量添加到 `iVacationViewController.h` 中，每个你刚刚连接的 outlet 对应一个。当应用程序启动并显示视图时，这些 outlet 会自动用指向文本字段（`transactionField`）和标签（`balanceField`）对象的指针进行初始化。辅助编辑器将这两个 outlet 添加到你的代码中，如下所示：

```
@property (strong, nonatomic) IBOutlet UITextField
*transactionField;
@property (strong, nonatomic) IBOutlet UILabel
*balanceField;
```

IBOutlet 是一个关键字，当需要将添加到 .xib 中的用户界面元素与应用程序代码需要使用的代码元素连接起来时，Interface Builder 会识别它。如果你在将用户界面连接到代码时继续使用辅助编辑器，则不需要考虑 IBOutlet。

接下来，你将把按钮连接到 `iVacationViewController` 中的方法，以便在用户单击按钮时执行这些方法。

## 连接目标与操作

如果你的界面中有一个按钮，你需要在代码中添加一个方法来处理有人决定实际点击按钮的情况。你的做法与你将文本字段和标签添加为 outlet 时类似，使用辅助编辑器。

- 1. 如果 `iVacationViewController.xib` 未显示，请选择它以打开 Interface Builder。单击“显示辅助编辑器”按钮。
- 2. 从“现金”按钮开始单击并 Control-拖动到辅助编辑器中，位置在 @end 语句上方，如图 17-22 所示。

Xcode 再次显示连接对话框，这次是针对“现金”按钮。

![](img/c8314d682c4965b9dbd970a67d5e0ed1_415_0.png)

图 17-22: 创建目标-操作连接。

- 3. 从“连接”下拉菜单中选择“操作”，并在名称字段中输入 `spendDollars`，如图 17-23 所示。然后单击“连接”。

![](img/c8314d682c4965b9dbd970a67d5e0ed1_415_1.png)

图 17-23: 编辑目标-操作连接。

- 4. 对“收费”按钮重复上述两个步骤，并将其方法命名为 `chargeCreditCard`。你的项目窗口现在应该如图 17-24 中所示。

![](img/c8314d682c4965b9dbd970a67d5e0ed1_416_0.png)

图 17-24: 已完全连线的 `iVacationViewController`。

你刚刚创建的目标-操作连接将 UI 组件上发生的事件与在应用程序内目标对象上执行的操作关联起来。“触摸内部结束”事件是 iOS 生成的事件，当用户抬起手指之前，按钮内部是用户触摸的最后位置。这种设置或多或少是此类 iPhone 按钮控件的标准。

你刚刚将 iPhone 屏幕上的按钮连接到了按钮被按下时将执行的代码。你告诉辅助编辑器执行以下操作：

- 1. 在 `iVacationViewController.h` 中声明两个方法 — `spendDollars:` 和 `chargeCreditCard:` — 并在 `iVacationViewController.m` 中实现它们。
- 2. 将两个按钮 — “现金”和“收费” — 连接起来，以便在应用程序运行时用户点击它们时执行各自的方法。

你创建的两个方法称为操作，因为它们是将要发生的操作 — 当用户点击按钮时将发送到应用程序中某个对象的消息。`iVacationViewController` 被称为目标。

Xcode 将两个方法声明如下：

```
- (IBAction)spendDollars: (id) sender;
- (IBAction)chargeCreditCard: (id) sender;
```

声明方法并不新鲜，新鲜的是关键字 — IBAction。

IBOutlet 是一个酷炫的小技巧，就像 IBOutlet 一样，它在代码中什么也不做，只是提供一种方式来告知 Interface Builder（因此两者中都有 IB）该方法可以用作目标-操作连接的操作。IBAction 所做的只是为 Interface Builder 充当标签 — 将此方法（操作）标识为你可以连接到 .xib 文件中对象（即按钮）的操作。从这个角度看，IBAction 机制与我之前讨论的 IBOutlet 机制类似。但是，在那种情况下，你是在给实例变量打标签；在这种情况下，你是在给方法打标签。其实没什么区别。

IBAction 实际上被定义为 void，所以如果你仔细想想，你所做的只是声明一个返回类型为 void 的新方法。

```
(IBAction) buttonPressed: (id) sender;
```

在功能上等同于

```
(void) buttonPressed: (id) sender;
```

你可以给方法起任何你想要的名字，但它必须具有 IBAction 返回类型。通常，操作方法接受一个参数 — 通常定义为 id，即指向对象实例变量的指针 — 并命名为 sender。触发操作的控件使用 sender 参数来传递对自身的引用。例如，如果你的操作方法是因为按钮点击而被调用，则参数 sender 包含对被点击的特定按钮的引用。

如果你想查看在 `iVacationViewController` 和 iPhone 界面之间创建的所有连接，只需执行以下操作：

- 1. 在项目导航器中选择 `iVacationViewController.xib`。
- 2. 调整窗口大小，在 iPhone 屏幕和对象列表之间创建一些空间。
- 3. 在占位符列表中按住 Control 键的同时单击“文件所有者”项目。你也可以右键单击“文件所有者”项目。Xcode 将显示一个浮动窗口，如图 17-25 所示。

![](img/c8314d682c4965b9dbd970a67d5e0ed1_418_0.png)

图 17-25: 所有连接。

你可以看到，你为标签、文本字段和两个按钮创建的连接都已高亮显示。文本字段连接到 `transactionField` outlet 和标签，而文本 100,000.00 连接到 `balanceField` outlet。“收费”按钮执行 `chargeCreditCard:` 方法，“现金”按钮执行 `spendDollars:` 方法。如果你单击窗口右侧这些项目旁边的 x 标记，你将断开 outlet 和操作与其用户界面对应项的连接。

目标-操作机制使你能够创建一个控件对象，并告诉它不仅你希望哪个对象处理事件，还要发送什么消息。例如，如果用户在屏幕上触摸“现金”按钮，你希望向视图控制器发送一条“spendDollars”消息。但是，如果屏幕上的“收费”按钮被触摸，你希望能够向同一个视图控制器发送“chargeCreditCard”消息。如果你做不到这一点，且每个按钮都必须发送相同的消息，那么编码将更加复杂。你将不得不确定是哪个按钮发送了消息，然后决定如何响应（可能使用 `switch` 语句）。这将使更改用户界面变得更加费力且更容易出错。

你在这里所做的是实现应用程序的三大设计模式中的第三个。第一个是模型-视图-控制器，第二个是委托，第三个是目标-操作。

目标-操作模式用于让你的应用程序知道用户做了什么。例如，用户可能点击了按钮或输入了一些文本。控件 — 比如按钮 — 会将你指定的消息（操作消息）发送到你选择用于处理该特定操作的目标。接收对象，即目标，通常是一个视图控制器对象。

## 添加方法

现在你已经完成了界面规范，是时候实现代码了。





好了，你已经声明了方法：接下来你要做的是将 spendDollars: 和 chargeCreditCard: 方法添加到实现文件 iVacationViewController.m 中。请按照以下步骤操作：

- 1. 返回项目导航器中的 Classes 文件夹，并选择 iVacationViewController.m — 即 iVacation ViewController 的实现文件。

你也可以通过单击“显示标准编辑器”按钮来隐藏助理编辑器，以腾出更多空间。

- 2. 在实现文件中查找以下代码行：

```
#import "iVacationViewController.h"
@implementation iVacationViewController
```

- 3. 在 #import "iVacationViewController.h" 之后添加以下内容：

```
#import "Destination.h"
```

- 4. 将以下加粗行添加到 spendDollars: 方法中：

```
-(IBAction)spendDollars:(id)sender{
    NSLog(@"Sending a %.2f cash transaction",
        [transactionField.text
        floatValue]);
    [europe spendCash:[transactionField.text
        doubleValue]];
    balanceField.text = [[NSString alloc] initWithFormat:
        @"%.2f",[europe
        leftToSpend]];
}
```

- 5. 将以下加粗行添加到 chargeCreditCard: 方法中：

```
-(IBAction)chargeCreditCard:(id)sender {
    NSLog(@"Sending a %.2f credit card transaction",
        [transactionField.text floatValue]);
    [europe chargeCredit:[transactionField.text
        doubleValue]];
    balanceField.text = [[NSString alloc] initWithFormat:
        @"%.2f",[europe
        leftToSpend]];
}
```

![](img/c8314d682c4965b9dbd970a67d5e0ed1_419_0.png)

请注意，我仍在调试器控制台中跟踪程序的运行情况。

balanceField.text 是 UILabel 对象中的一个属性，指向标签应显示的文本。在此示例中，你让它显示的是你创建的用于显示余额的字符串：

```
[[NSString alloc] initWithFormat:
 @"$%.2f", [europe leftToSpend]];
```

我想提醒你，当以这种方式（使用点语法）为属性赋值时，你实际上是在调用 setter 方法。你本可以将该语句编写为

```
[balanceField setText:[[NSString alloc] initWithFormat:
 @"$%.2f", [europe leftToSpend]]];
```

transactionField.text 也是如此。本可以将其编写为

```
[europe spendCash:[[transactionField text] floatValue]];
```

这段代码应该很熟悉，因为这基本上就是你在过去几章中用来向 Destination 对象发送事务的方式。此处的唯一区别是事务金额。不再使用你一直使用的固定值，而是获取用户输入的事务金额。你可以通过向视图中的 TransactionField 对象发送消息来获取它，使用在接口文件中声明的出口来检索用户输入的文本。（请注意，使用 NSString 方法将字符串转换为浮点数是多么容易。）

同样，不再使用你过去用来显示剩余余额的 NSLog 语句，而是通过 balanceField 出口向 UILabel 发送消息以更新其文本并在视图中显示它。

这就是连接模型和用户界面所需的全部逻辑——当然，还有一些收尾工作要做，所以我开始动手。请按照以下步骤实现剩余代码，以便你的 iVacation 应用可以在 iPhone 模拟器中运行：

- 1. 向下滚动 iVacationViewController.m 的代码，直到到达以下行：

```
- (void)viewDidLoad
{
    [super viewDidLoad];
    // Do any additional setup after loading the view,
    // typically from a nib.
}
```

- 2. 添加以下加粗代码行：

```
- (void)viewDidLoad {
[super viewDidLoad];
// Do any additional setup after loading the view,
typically from a nib.
NSString *europeText = [[NSString alloc]
initWithFormat: @"%@%@", @"Europe"];
europe = [[Destination alloc]
initWithCountry:europeText andBudget:10000.00
initWithCurrency:@"%@,%.2f", [europe leftToSpend]];
NSString *balanceFieldText = [[NSString alloc]
initWithFormat: @"balanceFieldText";
balanceField.text = balanceFieldText;
}
```

viewDidLoad 是你正在重写的视图控制器方法。同样，代码中没有什么意外之处。唯一的区别是，我向 balanceField 添加了一条消息，用起始预算对其进行初始化，你可能已经注意到，我将其提高到了 10,000 美元。当然，在“真实”的应用程序中，你会提供一种方式让用户在视图中输入起始预算。

- 3. 选择“文件”>“保存”或按 ⌘+S 保存你所做的更改。

## 在模拟器中运行 iVacation

你的 iVacation 应用现在已准备好运行。你创建了用户界面，将按钮、标签和文本字段与管理一切的视图控制器连接起来，并添加了之前所有章节中的代码，以便使用 iPhone 在度假预算上创建和执行事务。

返回 Xcode 项目窗口，单击项目窗口工具栏上的“运行”按钮。

这将启动 iPhone 模拟器。图 17-26 显示了如果你在文本字段中单击、输入 100（单击模拟器键盘或使用 Mac 键盘），然后单击“现金”按钮时会发生什么。

![](img/c8314d682c4965b9dbd970a67d5e0ed1_421_0.png)

你可以在网站上的 Example 17 文件夹中找到完成的项目，该文件夹位于 Chapter 17 文件夹中。

坦率地说，我本可以在这个用户界面的美观性上做得好得多，在向用户展示之前，我会改进的。

![](img/c8314d682c4965b9dbd970a67d5e0ed1_422_0.png)

图 17-26：在文本字段中单击以输入事务。

## 最后的说明

这就结束了！对于那些以前从未编程过的人来说，你可能会觉得，正如你所期望（我也承诺的那样），本书中描述的编程相当容易。但对于那些有编程经验的人来说，使用面向对象编程完成事情的便捷程度可能会让人真正叹为观止。当我以这种方式编码时，我仍然感觉自己像个在糖果店里的孩子。

虽然要将 iVacation 转变为实用应用程序，你还有很多工作要做，包括保存数据，但你现在拥有探索独立扩展此应用程序的知识和技能——所以大胆去做吧！

## 添加 Mac 用户界面

### 本章内容

- 轻松地为模型添加用户界面
- 使用 Interface Builder 创建用户界面
- 向视图添加控件
- 创建视图控制器
- 在 Mac 上运行应用程序

在本章中，我将兑现自第 11 章以来一直在谈论的承诺的第二部分——如果你创建了正确的类结构，添加用户界面将非常容易。

既然你已经看到将应用程序组件添加 iPhone 用户界面是多么容易，我将向你展示如何为 Mac OS 做同样的事情。虽然基本思路相同，但你会发现一些细节上的差异，我将在本章中解释。

### 创建你的项目

与 iPhone 一样，你将在 Xcode 项目中工作。请按照以下步骤创建 Mac 应用程序项目：

- 1. 如果 Xcode 未运行，请启动它。
- 2. 选择“文件”>“新建”>“项目”以创建新项目。你也可以按 Shift+⌘+N。
- 3. 在“新建项目”窗口中（参见图 18-1），单击 OS X 标题下的“应用程序”。

与之前一样，当你选择模板时，主窗格下方会显示模板的简要描述。如你所知，这些选项中的每一个实际上都是生成一些代码的模板。在过去，当你使用命令行工具时，该代码非常少。然而，现在你将看到更多代码。

![](img/c8314d682c4965b9dbd970a67d5e0ed1_425_0.png)

图 18-1：新建项目助理。

- 4. 从显示的选项中选择“Cocoa 应用程序”，然后单击“下一步”。

Xcode 随后会要求提供更多信息。

- 5. 在“产品名称”字段中输入名称 mVacation，类前缀也设为 mVacation。将“App Store 类别”保留为“None”，确保选中“使用自动引用计数”复选框，其余所有复选框均取消选择，如图 18-2 所示。然后单击“下一步”。

Xcode 会询问你将项目保存在何处。

- 6. 单击“创建”以将项目保存到默认位置。

- 7. 在项目导航器窗格中（项目窗口左侧），单击 mVacation 和 Supporting Files 文件夹旁边的三角形以展开它们。

图 18-3 显示了你创建 OS X 项目后 Xcode 打开的项目窗口。你只注意到一个 mVacationAppDelegate 类，而没有对应 iVacationViewController 的内容。这是 iPhone 和 OS X 模板之间的一个区别。你将创建一个类来完成上一章中 iVacationViewController 所做的相同事情，但目前，你将使用 Interface Builder 添加用户界面。





## 使用 Interface Builder 创建用户界面

就像在第 17 章中所做的那样，你使用 Interface Builder 来创建用户界面。请执行以下步骤：

- 1. 在项目导航器中，单击 MainMenu.xib 文件。

Interface Builder 编辑器显示 MainMenu.xib 的内容。

- 2. 在对象列表中选择 Window - mVacation 项目，如图 18-4 所示。

如果 Interface Builder 在编辑器区域左侧显示一组图标而不是文本，请单击编辑器区域左下角的 Show Document Outline 按钮。

![](img/c8314d682c4965b9dbd970a67d5e0ed1_427_0.png)

- 3. 检查对象库窗格（图 18-4 右下角）是否打开。如果未打开，请选择 View > Utilities > Show Object Library 打开它，或按 Control+Option+⌘+3。在模式选择器下方的下拉菜单中选择 Controls。

如第 17 章所示，库中有许多可用于构建用户界面的组件。不过，这个库与 iPhone 上的库略有不同。

MainMenu.xib 是在你从模板创建项目时由 Xcode 创建的。如图 18-4 所示，窗口已经存在，这就是你在 Mac 上启动应用程序时看到的内容。文档大纲中还有一个菜单对象，但我不会深入讲解，如果你愿意，可以将其关闭。

接下来，你需要添加 Mac 版本的文本字段、按钮和标签，用于输入交易并显示剩余预算。启动应用程序时，这些项目会自动创建，就像在 iPhone 上一样。

- 4. 在 Controls 列表中向下滚动以找到 Text Field。从库中拖动一个 Text Field 项目到 View 窗口以添加文本输入字段（参见图 18-5）。

![](img/c8314d682c4965b9dbd970a67d5e0ed1_428_0.png)

图 18-5：添加文本字段。

Text Field 项目与 iPhone 上的 Text Field 类似，尽管它是不同的类。

- 5. 从库窗口拖动一个 Label 项目到 View 窗口，如在第 17 章中所做的那样。

- 6. 双击 Label 字段以输入 100,000.00（仍然是我的默认预算；说说一厢情愿的想法吧）。

如我在第 17 章中解释的那样，这使标签足够宽以显示预算。

- 7. 再拖入两个 Label，双击每个，并分别输入 Transaction 和 Balance。

- 8. 向上滚动回到 Controls 列表顶部，拖入两个 Push Button。

- 9. 双击第一个按钮并输入 Cash。对第二个按钮执行相同操作，但这次输入 Charge。

完成后，你的窗口应该如图 18-6 所示。

![](img/c8314d682c4965b9dbd970a67d5e0ed1_429_0.png)

图 18-6：你的用户界面。

- 10. 选择 100,000.00 Label 并单击 Show the Attributes Inspector 按钮，如在第 17 章中所做的那样。或者，你可以按 ⌘+Option+4。

- 11. 在 Alignment 控件中选择居中对齐，以使标签中的文本居中。

对于此应用程序，我保持窗口背景色不变。

### 实现用户界面

与 iPhone 上一样，将用户界面连接到模型所需的代码很少。

![](img/c8314d682c4965b9dbd970a67d5e0ed1_430_0.png)

如果你一直跟着我做，我将在第 16 章的基础上进行扩展。如果你希望从你中断处的项目干净副本开始，可以使用 Chapter 18 文件夹中 Chapter 18 Start Here 文件夹里网站上的项目。

与 iPhone 应用程序一样，你需要将第 16 章的所有类复制到新项目中。在第 17 章中，我让你将它们拖入。你可以那样做，也可以使用 Project->Add To Project。

你需要将以下文件（.h 和 .m）添加到 mVacation 项目中：

- ATMTransactionDelegate
- Budget
- CashTransaction
- CreditCardTransaction
- Destination
- Destination+ATM
- Transaction
- TransactionDelegate (only .h)

要将所有类的实现和头文件添加到 OS X 项目中，请执行以下操作：

- 1. 在项目导航器中选择 mVacation 文件夹，并选择 File->Add Files to "mVacation"，或按 ⌘-Option+A。导航到第 16 章的 Vacation 项目（或你正在使用的任何项目），并选择要添加的所有文件，如我在图 18-7 中所做的那样。
- 2. 再次，确保选中 Copy Items into Destination Group's Folder (If Needed) 复选框，并在对话框弹出时确保在 Add to Targets 列表中选择了 mVacation。
- 3. 单击 Add。

![](img/c8314d682c4965b9dbd970a67d5e0ed1_431_0.png)

图 18-7：将文件添加到项目中。

虽然为 iOS 和 OS X 开发惊人地相似，但你会发现一些差异。

在你的 iPhone 项目中，你删除了头文件中的 #import <Foundation/Foundation.h>。这次，请保持它们不变。

与你使用的 iPhone Xcode 模板将视图控制器类添加到项目中不同，在 Mac 上，你需要自己添加。具体操作如下：

- 1. 在项目导航器中选择 mVacation 文件夹。
  这会告诉 Xcode 将新文件放在 mVacation 文件夹中。
- 2. 选择 File>New>File 或按 ⌘-N 打开新文件对话框。
- 3. 在对话框最左侧的列中，首先在 OS X 下选择 Cocoa；然后在右上角窗格中选择 Objective-C 类。单击 Next。
  你会看到一个要求提供更多信息的新屏幕。
- 4. 在 Class 字段中输入 mVacationController，并从 Subclass of 下拉菜单中选择 NSObject；然后单击 Next。
- 5. 确保将 mVacation 选为 Target，并通过单击 Create 将 mVacationController 类文件保存到默认位置。

我先从你需要添加到 mVacationController.h 文件的一些内容开始：

- 1. 在项目导航器中选择 mVacationController.h（即 mVacationController 的头文件）。

- 2. 在头文件中查找以下代码行：

```
#import <Foundation/Foundation.h>
@interface mVacationController : NSObject

@end
```

- 3. 将以下四行代码（以粗体标示）添加到 mVacationController.h 文件中：

```
#import <Foundation/Foundation.h>
@class Destination;

@interface mVacationController : NSObject
{
    Destination *europe;
}

@end
```

第一行（@class Destination）声明 Destination 类，就像你迄今所做的那样。mVacationController 创建 Destination 对象，Destination *europe; 是 mVacationController 用于向 Destination（模型接口）发送消息的实例变量。

### 使用助手编辑器添加 Outlet 和 Target-Action

这里你需要做的与第 17 章中所做的唯一区别是，IBOutlet 声明中 Label 和 Text Field 的类已更改。在 iPhone 上，你使用 UITextField 和 UILabel；在 OS X 上，两者都使用 NSTextField。

两个 IBAction 方法声明——spendDollars: 和 chargeCreditCard:——是相同的。

你将像在第 17 章中所做的那样，使用助手编辑器添加 IBOutlet 和 IBAction。但首先，你需要告诉 Xcode，你刚刚创建的 mVacationController 类将与应用程序界面一起使用。

这样做是因为当应用程序启动时，运行时会加载并创建 .xib 文件中的对象（实际上还有更多内容，但大致就是这样）。在这里添加 mVacation Controller 对象意味着，除了屏幕上看到的窗口和菜单外，你的 mVacationController 对象也会自动创建。这也意味着 awakeFromNib 消息会自动发送到你刚刚实现的对象（因为它会发送到从 .xib 创建的所有对象）——这告诉 mVacationController 对象一切正常，并且所有 Outlet 和 Target-Action 都已连接。

要将用户界面连接到 mVacationController 类中的代码，请执行以下步骤：

- 1. 在项目导航器窗格中，选择 MainMenu.xib 打开 Interface Builder。

- 2. 在库的下拉菜单中选择 Objects & Controllers。从库中拖动一个 Object 到对象列表中，如图 18-8 所示。

你刚刚添加的 Object 是一个 NSObject，现在你需要告诉 Interface Builder 它实际上是一个 mVacationController 对象。

- 3. 选择步骤 2 中你刚刚添加的 Object，并单击实用工具窗格选择器栏上的 Show the Identity Inspector 按钮。在 Custom Class 部分的 Class 菜单中，选择 mVacationController，如图 18-9 所示。

![](img/c8314d682c4965b9dbd970a67d5e0ed1_433_0.png)

你可能需要将菜单滚动到底部才能找到 mVacationController——菜单按字母顺序排列，但小写字母在字母顺序上位于大写字母之后。

现在你可以使用 Interface Builder 和助手编辑器将 IBOutlet 和 IBAction 添加到 mVacationController，并将它们连接到 MainMenu.xib 中的 UI 对应项。

- 4. 选择 Window -> mVacation 以显示你之前添加的用户界面组件所在的窗口。然后单击 Show the Assistant Editor 按钮。

你会看到助手编辑器显示在 Interface Builder 编辑器右侧，如图 18-10 所示。你可以隐藏实用工具窗格，因为你不需要使用它。助手编辑器显示 mVacationController 的内容，你现在将在其中添加 IBOutlet 和 IBAction。





![](img/c8314d682c4965b9dbd970a67d5e0ed1_434_0.png)

图 18-8: 将对象添加到 Main Menu.xib 中。

![](img/c8314d682c4965b9dbd970a67d5e0ed1_434_1.png)

图 18-9: 创建 mVacationController。

你可以通过选择查看 > 助理编辑器，并选择希望助理编辑器在屏幕上如何显示来配置助理编辑器。我更喜欢将助理编辑器放在右侧，如图 18-10 所示。

![](img/c8314d682c4965b9dbd970a67d5e0ed1_435_0.png)

图 18-10: 使用助理编辑器建立连接。

- 5. 从文本框 Control-拖动到助理编辑器，位置在 @end 语句上方。确保 Type 下拉菜单显示 NSTextField，并将 Name 设置为 transactionField。保持 Storage 设置为 weak，然后单击 Connect。

让我试了几次才做对。Interface Builder 会为窗口中的每个 UI 组件自动添加一些布局对象，我一直选择那些对象而不是文本框。确保点击正确项目的一种方法是，从 Interface Builder 编辑器左侧的文档大纲窗格中的项目 Control-拖动到助理编辑器窗格。

你将剩余的 UI 组件连接到 mVacationController 类的方法如下：

- 1. 从 100,000.00 标签 Control-拖动到助理编辑器，位置在 @end 语句上方。确保 Type 下拉菜单显示 NSTextField，并将 Name 设置为 balanceField。保持 Storage 设置为 weak，然后单击 Connect。

- 2. 从 Cash 按钮 Control-拖动到助理编辑器，位置在 @end 语句上方。将 Connection 下拉菜单更改为 Action，并在 Name 字段中输入 spendDollars。单击 Connect。

- 3. 从 Charge 按钮 Control-拖动到助理编辑器，位置在 @end 语句上方。将 Connection 下拉菜单更改为 Action，并在 Name 字段中输入 chargeCreditCard。单击 Connect。

### 实现方法

好了，你现在已在头文件和实现文件中为 mVacationController 创建了方法和出口。接下来你需要做的是，在实现文件 mVacationController.m 中向 spendDollars: 和 chargeCreditCard: 方法添加代码。请执行以下步骤：

- 1. 返回项目导航器中的 mVacation 文件夹，选择 mVacationController.m（即 mVacationController 的实现文件）。

- 2. 在实现文件中查找以下代码行：

```
#import "mVacationController.h"
@implementation mVacationController
```

- 3. 在 #import "mVacationController.h" 之后添加以下内容：

```
#import "Destination.h"
```

- 4. 将粗体代码添加到两个操作方法中：

```
- (IBAction)spendDollars:(id)sender {
    NSLog(@"Sending a %.2f cash transaction",
    [transactionField stringValue floatValue]);
    [europe spendCash:
    [transactionField stringValue doubleValue]];
    [balanceField setStringValue:
    [[NSString alloc] initWithFormat:@"%.2f",
    [europe leftToSpend]]];
}
- (IBAction)chargeCreditCard:(id)sender {
    NSLog(@"Sending a %.2f credit card transaction",
    [transactionField stringValue floatValue]);
    [europe chargeCreditCard:
    [transactionField stringValue floatValue]];
    [balanceField setStringValue:
    [[NSString alloc] initWithFormat:@"%.2f",
    [europe leftToSpend]]];
}
```

这基本上与你在第 17 章中为 iPhone 实现所做的相同（如果对这个主题还不太熟悉，可以参考它）。不同之处在于，你不再使用 iPhone 上的 balanceField.text 和 transactionField.text，而是使用 balanceField.stringValue 和 transactionField.stringValue。还要注意，这次你不是使用点语法，而是以“常规方式”向 getter 和 setter 发送消息。

这就是连接模型和用户界面所需的所有逻辑。当然，就像 iPhone 一样，这里还有一些管道工作要做。当程序处于所有 UI 组件都已创建的阶段时，你需要创建 Destination 对象。你可以通过在 mVacationController.m 中添加以下代码来实现，位置在 @end 语句之前：

```
-(void)awakeFromNib {

   [super awakeFromNib];
   NSString* europeText = [[NSString alloc]
   initWithFormat:@"%@\n", @"Europe"];
   europe = [[Destination alloc]
   initWithCountry:europeText andBudget:10000.00
   withExchangeRate:1.25];
   [balanceField setStringValue:[[NSString alloc]
   initWithFormat:@"%*.2f",
   [europe leftToSpend]]];
}
```

这几乎与你在第 17 章中添加到 viewDidLoad: 方法的代码相同。你不是使用需要重写的 viewDidLoad，而是使用 awakeFromNib。这实际上是一个非正式协议方法，类实现此方法以便在对象从 Interface Builder .nib 文件加载后初始化应用程序信息。在归档中的所有对象都已加载和初始化后，awakeFromNib 消息会发送到从 .nib 文件加载的每个对象。这就是我在第 16 章解释非正式协议的原因之一。

### 在 Mac 上运行 mVacation

你的 OS X 应用程序现在已准备就绪。

单击运行按钮来编译并构建应用程序。

你可以在事务字段中单击以输入事务，然后单击其中一个按钮。在图 18-11 中，你看到我输入了 100 然后单击了 Cash 按钮——数学计算果然正确。

![](img/c8314d682c4965b9dbd970a67d5e0ed1_438_0.png)

图 18-11: Mac 版本的应用程序。

你可以在网站上的示例 18 文件夹中找到完成的项目，该文件夹位于第 18 章文件夹中。

### 还剩下什么要做

就像 iPhone 应用程序一样，除了美化和额外的应用程序功能之外，你还有少量工作要做——例如，Mac 应用程序用户期望的菜单和其他用户界面功能。

### 开始的结束

现在你已经读完了《Objective-C For Dummies》，你的冒险才刚刚开始。

去写程序吧，并告诉我你的进展。你可以在 Neal 的网站 www.nealgoldstein.com 上找到关于编程和设计的信息和想法。你也可以联系 Karl，邮箱是 kgkfordummies@gmail.com。

在那之前——祝编程愉快，下次见。

# 第五部分

## 十个部分

![](img/c8314d682c4965b9dbd970a67d5e0ed1_440_0.png)

> 我已经尝试过其他所有调试方法。我们就扔扔鸡骨头，看看会发生什么。

### 本部分内容……

一路上，我一直根据我自己和其他开发者的集体经验，撒下一些智慧之言。在本部分中，我将其中一些加以系统化。

首先，我谈谈调试，并给你一些关于如何避免错误以及在哪里和如何查找错误的提示。错误是不可避免的，因此最好采取一种禅宗般的态度，与调试过程“合而为一”。

最后，我通过给你一些关于如何避免大多数新开发者在其前几个应用程序中遇到的问题的想法来结束。你可以把这看作是一张地图，标出了当你独自一人在深夜的陌生城市时应避免的地方。

## 第 19 章

## 十个调试提示

### 本章内容

- 检查分号
- 注意小写与大写术语
- 关注第一个语法错误
- 认识编译器警告的有用性
- 了解调试器的功能
- 检查发送给 nil 的消息
- 将消息发送给正确的对象
- 使用 NSLog
- 增量测试
- 解决逻辑错误

在开发应用程序时，你会发现有些事情并不完全按计划进行。这意味着你需要通读代码，找出发生了什么，更重要的是，该如何处理。

### 检查分号

分号是 Objective-C 语句的核心，漏掉一个可能会造成巨大混乱。不知何故，忘记在语句末尾加上分号是我擅长的事。因此，当我看到大量错误和警告时，尤其是在刚刚添加了几行代码后，分号是我首先检查的事项之一。如果你使用 Fix-It，Xcode 会协助你完成此操作。





## "Right" 并不总是 "right"

请记住，Objective-C 区分大小写，`for` 与 `For` 不相同。使用错误的大小写会让编译器不知所措，虽然你会收到警告和错误，但你所做的事并不总是显而易见。

## 一旦搞砸了，就搞砸了

通常在第一个语法错误之后忽略后续错误更好，因为它们可能是由第一个错误引起的。当你遗漏 `#import` 语句（或拼写错误）或忘记分号、逗号、冒号或编译器用来理解你的语句的任何其他内容时，这一点尤其正确。

## 编译器警告是为你好

你可能只有一次机会注意到编译器警告。如果你不对生成警告的文件做任何更改，下次构建程序时就不会再看到该警告，但你可以随时通过点击导航器选择栏上的 Show Issue 来再次查看。

你也可以选择 Product+Clean 来删除编译器创建的所有文件——这样下次构建将从干净状态开始——并且你最好定期这样做。

## 与你的调试器成为朋友

调试器有很多功能可以真正帮助你。断点尤其有帮助。找个时间好好了解一下编译器。

这可能看起来显而易见（尽管在程序崩溃后的紧要关头，你可能会忘记），但请务必阅读调试器控制台的内容。例如

```
2012-05-28 10:18:07.148 Vacation[26213:a0f] ***
Terminating app due to uncaught exception
'NSInvalidArgumentException', reason: '-[__
NSCFNumber doubleValue]: unrecognized selector
sent to instance 0x7fdbb20c1710'
```

这能让事情变得很清楚。虽然这里未涉及，但你也应该了解可以在调试器控制台中输入的命令。

## 发送给 nil 的消息

在 Objective-C 中，你可以向 nil 对象发送消息。虽然这不会导致程序崩溃，但在某些情况下，试图弄清楚为什么某事不能按预期工作会让你抓狂。

## 拨错号码

Objective-C 的一个优秀特性是其对多态性的实现。只要对象实现了你要发送消息的方法，Objective-C 就会允许你向该对象发送该消息。然而，有时该对象可能不是你想要发送消息的那个对象，所以要小心这一点。

## 创建“纸质”痕迹

我非常喜欢 NSLog。诚然，调试器会给你堆栈跟踪，你也可以使用断点，但 NSLog 可以创建正在发生的事情的叙述。使用它来显示你在代码中的位置以及变量的值。使用所有可用工具，可以在下一个 SDK 和所有新设备发布之前修复该 bug 的最佳机会。

不过，要小心，因为 NSLog 也可能是 bug 的来源——虽具讽刺意味但确实如此。如果你尝试使用 C 字符串，如 `NSLog(@"I'm here")`，你会得到编译器警告。如果你尝试使用 `%s` 格式化符来显示非对象，可能会导致程序崩溃。更具隐蔽性的是，当你使用错误的格式化符，得不到预期结果，并花费数小时追踪，最后却发现你试图将 `int` 显示为 `float` 时。

## 增量测试

大多数软件开发人员很快就会明白，增量开发是正确的做法。编写一个方法，并尽可能立即测试它，即使这只是插入 `NSLog` 语句来检查输出。调试 15 行代码要比弄清楚你两天来一直在处理的 200 行代码为什么不按预期工作容易得多。

## 动动脑筋

我确实会使用我刚刚给你的所有工具和技巧来追踪 bug，但对于逻辑错误——这无疑是最难的——我发现先思考是找到解决方案的最快方式。我发现两种方法很有用。首先，先尝试弄清楚要发生这种情况必须满足什么条件，然后看看是否属实。第二种方法是问自己：“如果我是故意要让这种情况发生，我会怎么做？”然后去看看你是否真的这么做了。

## 第 20 章

## 成为快乐开发者的十种方式

### 本章内容

- 将依赖限制在对象做什么，而不是它们如何做
- 创建易于理解的代码
- 遵循内存管理规则
- 以正确的方式进行初始化
- 使用文档
- 练习你的编码
- 理解开发过程
- 努力第一次就做对
- 知道什么重要——软件能正常工作
- 提前规划以扩展你的代码
- 保持乐趣

我真的很喜欢编写软件。当我刚开始时，我简直不敢相信自己竟然能因做这么有趣的事情而获得报酬（相信我，我很快就过了这个劲头）。一路上，我发现了一些让自己作为开发者的生活更轻松的方法。

## 让所有人都处于黑暗中

在开发应用程序时，真正可能给你带来麻烦的事情之一，就是在代码中构建关于程序内部工作原理的“详细”知识。这包括从数据结构、实例变量可见性（对其他对象）、方法工作原理，到程序的基本结构等方方面面。正如我多次提到的，你要确保让自己的对象对环境尽可能一无所知。虽然每当一个对象使用另一个对象时，总会存在某种依赖，但应将这些依赖限制在其他对象“做什么”而不是“如何做”方面，并限制每个对象使用的对象数量。

同样，避免产生创建类似 switch 语句的控制结构的冲动，这些结构决定对象被调用的顺序并向它们下达指令。最好的面向对象程序让对象像团队一样工作，每个对象都扮演自己的角色并尽自己的职责，而不是传统的层级命令控制结构，由某人负责并告诉其他人该做什么。

> 《虎胆雄心》中的军士舒尔茨用他那句标志性台词概括了面向对象编程的精神：
> “我什么也没听见，我什么也没看见，我什么也不知道！”

## 让你的代码易于理解

开发人员常常认为注释是给阅读你代码的其他人看的。实际上，应将其视为给六个月后重新拿起自己代码的自己看的。你会惊讶于它看起来有多陌生。我有以下建议：

- 经常使用注释，尤其是在你做一些巧妙的事情时——尤其是如果你花了些时间才弄清楚如何做那件事。
- 为你的类命名要有描述性。
- 对方法名称也做同样的事情。
- 对局部变量和实例变量也做同样的事情。
- 利用方法声明中的参数名，以便你知道每个参数的用途。

## 牢记内存

借助自动引用计数——ARC——你现在可以开发 iOS 和 OS X 应用而无需使用 retain、release 或 autorelease。但你仍应牢记在第 13 章中读到的内存管理内容，因为了解幕后究竟发生了什么非常重要。而且，尽管你可以使用 ARC 编写自己的代码，但你可能仍会遇到仍然包含 retain 和 release 的示例代码。

## 从正确的方式开始初始化

尽管初始化是最不光彩的事情之一，但它极其重要。不要在开发周期后期尝试补救；从一开始就做正确。始终使用以下形式：

```
- (id) init... {
    if (self = [super ...]) {
        your initialization goes here
    } return self;
}
```

## 善用文档

这听起来可能很傻，但如果你想知道某事如何工作，实际阅读文档是个好主意。当我学习新事物时，我会这样做：Control-右键单击一个符号，然后选择“在文档中查找文本”——我一直在用这个。

当然，你可以在“帮助”菜单中查找，并 Option-双击一个符号以调出“快速帮助”。此外，这两个 Apple 开发者中心网站有大量参考材料：

- http://developer.apple.com/ios
- http://developer.apple.com/mac

## 代码，代码，代码。

我写的每本书都有几个贯穿始终的主题，而本书中的一个主题就是代码，代码，代码。根据我个人的经验和教学经验，你敲得越多——也就是说，你实际编写的代码越多——你就越理解，理解得也越快。





你应该尝试各种事物，看看它们如何工作。例如，尝试类似的方法，看看它们有何不同之处。尝试一切，以确保当你调用一个方法时，你能预测结果会是什么。让你的好奇心自由驰骋，如果有什么东西引起了你的兴趣，就去探索它。而且别担心，你在 Xcode 应用程序中所做的任何事情都不会破坏 Xcode 中的任何东西，更不用说让整个系统崩溃了。毕竟，这不是 Windows。

## 理解开发并非线性过程

开发并非线性过程。在这本书中，我谈到了向你展示如何做某事，然后让你删除代码，以不同的或更好的方式再试一次。如果我要尝试新事物，我通常只是先写一个粗糙的版本，以确保在事情变得复杂之前我理解了基础知识。

你会发现自己正在创建一个粗糙的应用程序结构，实现几个类，看看想法是否可行，然后回头进行改进，尤其是在涉及继承和多态时。就我个人而言，即使我知道会有类层次结构（就像我处理 Transaction 时那样），我也会先构建一个具体的示例——超类 CashTransaction——并确保它能正常工作。然后我创建超类和第一个子类，确保得到相同的结果，接着再创建其他子类。这被称为重构你的代码，而这都是日常工作的一部分。

## 如果需要从一开始就做对，那就从一开始就做对

我刚才谈到了开发的非线性方法：先构建某个东西来看看它如何工作，然后再以正确的方式去做。虽然这种方法对某些事情有效，但从长远来看，它对其他一些事情却不适用。你必须从开发的第一天就开始以正确的方式做某些事情，包括以下内容：

- 构建你的应用程序，使用模型-视图-控制器模式
- 初始化
- 内存管理
- 本地化（我不在本书中介绍这个，但你可以在其他文本和网上找到大量相关信息）
- 错误处理

虽然你可能并不总能从一开始就把列出的事情做得完全正确，但最好在进展太远之前回头把它们做妥当——否则，回头修补这些问题将变得极其容易出错。我至今仍对回头重构我的第一个 iPhone 程序以正确管理内存感到噩梦般的恐惧。

## 避免“代码牛仔”心态

有些程序员过于沉迷于语言和编程的纯粹性，以至于会花几天时间争论一个从长远来看对程序实际运行效果毫无影响的观点。

同时，尽量避免过于巧妙的做法，以及过度嵌套语句。如果清晰度需要多写几行代码，那么从长远来看，你总是应该这样做。

现在是指出这一点的好时机：你的主要兴趣应该在于开发出色的应用程序，同时快速解决那些无关紧要的问题（通常是样式问题）。通常，如果双方都同样热衷，那么每一方都有其优缺点，没有人真正“正确”。

我喜欢牢记伏尔泰的一句名言：

> 完美是好的敌人。

## 软件在最后一个用户去世之前永远不会完成

如果我能对应用程序开发保证一件事，那就是没有人第一次就能做对。所有应用程序的设计都会随时间演变，因为你会发现平台的功能和复杂性，用户行为会因你的应用程序而改变，而且用户根据使用情况会更好地了解他们可以用技术做什么。

面向对象使扩展你的应用程序（更不用说修复错误）变得更容易，所以请注意相关原则。

## 保持乐趣

这是这本书和我的其他书籍（以及我个人生活中）的另一个持续主题。编程本质上是有趣的（至少在你开始之后是这样），重点在于保持这种状态。

当你花了几个小时试图调试程序，却觉得一切都完了时，记住这一点很重要。别担心，你最终会解决它。毕竟，是你写的。

休息一下，玩个游戏，去散散步，或者给我发邮件哀叹你开始编程的那一天。无论什么方法有效就用哪种——然后回去，（也许）奇迹般地，你需要做什么就会变得显而易见。

## 索引

### 特殊字符
- -- (递减) 运算符, 95–96, 105
- ! 逻辑运算符, 104
- != 相等运算符, 103
- %= 复合赋值运算符, 93
- & 按位运算符, 93
- && 逻辑运算符, 104
- &= 复合赋值运算符, 93
- & & 逻辑运算符, 104
- ( ) (强制转换) 运算符, 97
- * (解引用) 运算符, 105
- *= 复合赋值运算符, 93
- /= 复合赋值运算符, 93
- : (冒号), 153
- ; (分号)
  - 循环, 和, 226
  - 与语句一起使用, 73, 79–80
- ? (条件) 运算符, 104
- @ 符号, 48
- ^ 按位运算符, 93
- ^= 复合赋值运算符, 93
- | 按位运算符, 93
- || 逻辑运算符, 104
- |= 复合赋值运算符, 93
- } (右花括号), 130, 152–153
- ~ 按位运算符, 93
- ++ (递增) 运算符, 95–96
- += 复合赋值运算符, 93
- < 关系运算符, 103
- << 按位运算符, 93
- <<= 复合赋值运算符, 93
- <= 相等运算符, 103
- == 复合赋值运算符, 93
- -= 相等运算符, 103
- => (箭头) 运算符, 106, 138
- > 关系运算符, 103
- >= 相等运算符, 103
- >> 按位运算符, 93
- >>= 复合赋值运算符, 93
- " (双引号), 159
- , (逗号) 运算符, 96–97, 223

### A
- 抽象超类（抽象基类）, 241
- 访问
  - 使用指针访问数据, 105–106
  - 文档
    - 查找功能, 58–60
    - 符号的头文件, 55
    - 帮助菜单, 56–57
    - 概述, 54–56
    - 快速帮助, 54–56
  - 实例变量, 314–316, 321
    - 访问器
      - getter, 314
    - 方法
      - 访问实例变量, 310
      - 创建, 312
      - 命名, 322
      - setter, 314
- 活动查看器, Xcode 工具栏, 38, 45–46
- 地址, 定义, 17
- alloc 消息, 292
- 分配对象, 275–276
- ANSI (美国国家标准学会), 66
- ANSI C 语言标准, 66
- AppKit 框架, 358
- 基于应用程序的数据
  - 概述, 323–324
  - plist
    - 添加新条目, 345–347
    - 创建复杂 plist, 337–342
    - 创建、初始化和使用符号字符串, 336–337
    - 创建可变字典, 335–336
    - 概述, 324–326, 329–332
    - 更新字典, 347–352
    - 使用, 332–335
- 应用程序
  - 架构, 14
  - 构建和运行
    - main.m 文件和, 47–50
    - 概述, 45–47
  - 已编译, 44
- ARC (自动引用计数)
  - autorelease 消息, 297–298
  - 将非 ARC 代码转换为 ARC, 300–305
  - 使用 Core Foundation 类型对象时向编译器说明所有权, 299
  - 内存管理和, 426–427
  - 命名约定, 299–300
  - 概述, 296–297
  - release 消息, 297–298
  - retain 消息, 297–298
  - 在 C 结构体中存储 Objective-C 对象中的指针, 298
  - 使用 @autoreleasepool 关键字, 299
- 架构
  - 应用程序, 14
  - 编程, 4
- argc 变量, 192
- 参数
  - 输入方法和, 153–155
  - error: 参数, 353
  - options: 参数, 353
  - 使用 NSNumber 对象作为参数, 180–181
- argv 变量, 192
- 算术
  - 二进制, 92
  - 指针, 106
- 算术运算符, 81–89
- 数组
  - 作为参数接受, 192
  - 使用 while 循环添加事务, 224–225
  - C 数组
    - 扩展到多维数组, 191–192
    - main 函数, 192
    - 概述, 190–191
  - 已定义, 175
  - 固定, 189–190
  - 多维, 191–192
  - 可变, 186–189
  - NSMutableArray
    - 添加到程序, 186–189
    - 已定义, 182–183
  - 对象
    - 容器类, 182–184
    - 枚举和, 184–186
    - 概述, 181–182
    - 使用 initWithContentsOfFile: 方法读取, 353
    - 静态, 189
- 箭头 (–>) 运算符, 106, 138
- 赋值运算符, 79, 84
- 助理编辑器
  - 将可视化界面与 ViewController 代码连接, 390–391
  - 已定义, 33
  - iPhone 用户界面
    - 将目标与操作连接, 393–395
    - @property 实例变量, 393
  - Mac 用户界面, 向其中添加出口和目标–操作, 411–415
  - @synthesize 编译器指令, 393
- 属性检查器
  - 居中显示 Label, 383–384
  - 颜色窗口, 382–383
  - 检查器选择栏, 381
  - 设置键盘, 384
- 自动引用计数 (ARC)
  - autorelease 消息, 297–298
  - 将非 ARC 代码转换为 ARC, 300–305
  - 使用 Core Foundation 类型对象时向编译器说明所有权, 299
  - 内存管理和, 426–427
  - 命名约定, 299–300
  - 概述, 296–297
  - release 消息, 297–298
  - retain 消息, 297–298
  - 在 C 结构体中存储 Objective-C 对象中的指针, 298
  - 使用 @autoreleasepool 关键字, 299
- @autoreleasepool 关键字, ARC, 299
- awakeFromNib 方法, 416





## • B •

- 返回按钮，Xcode 文本编辑器导航栏，53
- 基类 abstract，241 定义，238 初始化实例变量，280–281 初始化对象，276–277 调用 init 方法，278–280 多重继承，240 self 语句和，281–287 指定，149 Transaction，242–245
- 行为窗格，Xcode 偏好设置窗口，51–52
- 二进制算术，92 位，17, 92
- 位运算符 & 运算符，93 ^ 运算符，93 | 运算符，93 ~ 运算符，93 << 运算符，93 >> 运算符，93 概述，92
- 布尔值，99–103 break 语句，218, 230
- 断点导航器，Xcode 导航器区域，36
- 断点 调试和，204–207 默认，45
- 断点按钮，Xcode 工具栏，38, 45 构建设置选项卡，Xcode 项目编辑器，40–41
- 构建应用程序 main.m 文件和，47–50 概述，45–47 字节，17, 75

## • C •

- C 数组 扩展到多维数组，191–192 main 函数，192 概述，190–191
- .c 文件扩展名，44 C 结构体，在 Objective-C 对象中存储指针，298 调用栈，36, 201–202 调用函数，127–128 区分大小写 调试，422 标识符，79 可读性和，78
- 强制转换 (()) 运算符，97
- 类别 定义，358 定义非正式协议，371 命名，172 概述，366–370 使用，371
- 中央处理器 (CPU)，16 char 数据类型，76 子类，240 类定义，147 类图，238–239 类接口 @end 编译器指令，155 @class 编译器指令，150–151 @class 语句，244
- 类 从中访问实例变量，314–316 向其中添加方法，367 采用协议，364–366 构建和运行应用程序，164 子类，240 在 main 函数中编码功能 声明局部变量，160 实例化对象，160–162 概述，160 向对象发送消息，162–163 指定初始化器，287 扩展程序，164–165 id 内置类型，173
  - 实现 添加实现 编译器指令，156–157 定义 createBudget: 方法，157–158 定义其余方法，158–159 概述，156
  - 接口
    - 声明类接口，149–155
    - 概述，148–149
    - 作用域实例变量，155–156
  - 命名约定，172–173
  - nil 内置类型，173
  - 构建，145–146
  - 概述，145
  - 子类
    - 为其添加文件，245–246
    - 定义，238
    - 实现新，246–247
  - 超类
    - 抽象，241
    - 定义，238
    - 初始化实例变量，280–281
    - 初始化对象，276–277
    - 调用 init 方法，278–280
    - 多重继承，240
    - self 语句和，281–287
    - 指定，149
    - Transaction，242–245
  - 使用多个文件，165–172
- 右花括号 (})，130, 152–153
- Cocoa 框架
  - 类模板，168
  - 容器类，182–184
  - dealloc 消息，292
  - 指定初始化器，287–288
  - 字典，326
  - 信息协议，371
  - MVC 设计模式，113, 255–257
  - 概述，9–10
  - plists，325–326
  - 前缀，110
  - 引用计数，292
  - replace 消息，293
  - 用对象替换数字，176–178
  - 将对象保存为对象，356
- 代码折叠，Xcode 文本编辑器，53
- Code Sense，Xcode 文本编辑器，53
- 冒号 (:)，153
- 颜色窗口，属性检查器，382–383
- 逗号 (,) 运算符，96–97, 223
- 命令行工具，Xcode 应用程序，28–29
- 注释代码，91
- 公司标识符，375
- 已编译应用程序，44
- 编译器
  - 自定义警告，59
  - 声明数据结构，117
  - 定义，12, 14
  - 使用 Core Foundation 类型对象时告知所有权，299
  - 警告，90
- 编译器指令
  - @end，155
  - @implementation，156–157, 166
  - @interface，150–151, 166
  - 预处理器，74
  - @private，155–156
  - @protected，155–156
  - @public，155–156
  - 作用域实例变量，155
  - 语句和，74
  - @synthesize，393
- 组合技术，257
- 复合赋值运算符
  - &= 运算符，93
  - *= 运算符，93
  - /= 运算符，93
  - ^= 运算符，93
  - |= 运算符，93
  - += 运算符，93
  - <<= 运算符，93
  - -= 运算符，93
  - >>= 运算符，93
  - 精确性，使用，94–95
- 异常编程
  - 编程
    - Objective-C
      - 概述，17–18
      - 保留关键字，109–110
      - 在运行时环境中运行程序，19
      - 在其中存储指针，298
      - 开发工具套件，20
      - 理解编程语言，18–19
      - 使用框架和库，19–20
      - 版本 2.0，20
      - Xcode 4.4，20
    - 面向对象语言
      - 创建程序，14–15
      - 概述，14
      - 运行程序，15–17
      - 概述，9–10
      - 食谱比较，10–14
- 条件 (?) 运算符，104
- 条件，223
- 配置，Xcode，33
- 控制台窗格范围栏，Xcode 调试区域，37
- const 变量，107
- 常量
  - 声明的，108–109
  - 定义的，108–109
  - 概述，106–107
- 容器类，182–184
- 容器，plists，325
- 内容编辑器，Xcode 编辑器区域，36
- 内容引擎，113, 256
- 基于内容的帮助，Xcode，40–41
- 继续选项，调试器区域，206
- continue 语句，230
- 控制语句
  - 日志语句，230
  - 概述，74
  - switch 语句，216–220, 231–232
  - 事务对象和
    - 添加 Transaction 类，213–216
    - 管理，213
    - 概述，212
- 控制器对象，MVC，256–257
- copy 消息，292
- Core Data 模型编辑器，Xcode，36
- Core Foundation 类型对象，299
- count 数组方法，184, 327
- 计数器，223
- 计数，引用
  - ARC
    - autorelease 消息，297–298
    - 将非 ARC 代码转换为，300–305
    - 使用 Core Foundation 类型对象时向编译器告知所有权，299
    - 内存管理和，426–427
    - 命名约定，299–300
    - 概述，296–297
    - release 消息，297–298
    - retain 消息，297–298
    - 在 C 结构体中存储 Objective-C 对象中的指针，298
    - 使用 @autoreleasepool 关键字，299
  - 概述，292–296
- Cox, Brad，66
- .cpp 文件扩展名，44
- CPU (中央处理器)，16
- createBudget: 方法，实现，157–158
- 自定义
  - 编译器警告，59
  - 用户界面对象，321
  - Xcode，50–52

## • D •

- 数据
  - 使用指针访问，105–106
  - 基于应用程序
    - 概述，323–324
    - plists，324–326
  - 声明的属性
    - 从类内部访问实例变量，314–316
    - 添加，311–312
    - 实现，312–314
    - 概述，311
  - 字典
    - 创建，327–329
    - 键和值，326–327
    - 概述，326
  - 字典的字典
    - 创建复杂 plists，337–342
    - 管理，343–345
    - 概述，337
  - 从对象获取
    - 概述，309–310
    - 使用访问器，316–320
  - 概述，323
  - plists
    - 添加新条目，345–347
    - 创建、初始化和使用符号字符串，336–337
    - 创建可变字典，335–336
    - 概述，326–332
    - 更新字典，347–352
    - 视图，332–335
  - 正确使用属性，320–322
  - 在单独文件中保存，352–355
  - 保存对象，356
- 数据结构
  - 定义的数据类型，119–122
  - 定义和声明，116–119
  - 可扩展性和可增强性，142–143
- 数据类型
  - char，76
  - 使用枚举创建，133–134
  - 定义，119–122
  - double，76
  - float，76
  - int，76
  - long int，77
  - long long int，77
  - short int，77
  - signed，77–78
  - typedef
    - 定义，119–120
    - 更新代码以使用，120–122
  - unsigned，77–78
  - 变量，76–78
- dealloc 消息，292
- 调试区域按钮，Xcode 视图选择器，34
- 调试区域，Xcode 工作区窗口，37
- 调试导航器，Xcode 导航器区域，36
- 调试
  - 断点，204–207
  - 功能，422–423
  - Fix-it 功能，196–197
  - Live Issues 功能，196–197
  - 逻辑错误，198–200
  - 概述，193, 200–203
  - 运行时错误，197–198
  - 静态分析器，207–209
  - 语法错误，194–196
  - 构建和运行程序时使用，49–50
- 调试
  - 区分大小写，422
  - 编译器警告，422
  - 拨错号码，423
  - 语法错误后的错误，422
  - 处理逻辑错误，424
  - 在开发中，424
  - 使用调试器功能，422–423
  - 发送给 nil 对象的消息，423
  - NSLog，423
  - 概述，421
  - 分号，421
- 声明，74, 80
- 声明的常量 (const)，107
- 声明的属性
  - 从类内部访问实例变量，314–316
  - 添加，311–312
  - 实现，312–314
  - 概述，311
- 声明
  - 类接口
    - @end 编译器指令，155
    - 实例变量，152
    - @interface 编译器指令，150–151
    - 方法，152–155
    - 概述，149–150
  - 数据结构，116–119
  - 局部变量，160
  - 协议，359–360
  - 原型，函数，134–136
  - 变量，75
- 自减 (--) 运算符，95–96, 105
- 定义的常量 (#define)，108–109
- 定义的数据类型，119–122
- 定义
  - createBudget: 方法，实现，157–158
  - 数据结构，116–119
  - 实现方法，158–159
  - 非正式协议，371
  - typedef 数据类型，119–120





- 委派
  - 添加到 Transaction 类，361-364
  - 定义，358
  - 委派模式，358
- 解引用 (*) 运算符，105
- 解引用指针，105-106, 138
- 设计模式
  - 定义，255
  - 委派模式，358
  - MVC
    - 定义，113
    - 主文件，158-259
    - 概述，255-257
- 指定初始化器，287
- Destination 类
  - 设计，264-265
  - 实现方法，265-267
  - 修改 Budget 类，267-269
  - 概述，263-264
  - 从事务对象中移除 UI 类型功能，269-270
- 字典
  - 创建，327-329
  - 字典的字典
    - 创建复杂 plist，337-342
    - 管理，343-345
    - 概述，337
  - 键和值，326-327
  - 可变
    - 创建，335-336
    - NSMutableDictionary，327, 347
    - 概述，326
- 编译器指令
  - @end，155
  - @implementation，156-157, 166
  - @interface，150-151, 166
  - 预处理器，74
  - @private，155-156
  - @protected，155-156
  - @public，155-156
  - 实例变量作用域，155
  - 语句和，74
  - @synthesize，393
- 披露三角形
  - 项目导航器，Xcode，43
  - 属性列表编辑器，Xcode，338
- do while 循环，225-226
- 文档
  - NSNumber 对象和，178-180
  - 成功提示，427
  - 文档窗口，57
- double 数据类型，76
- 双引号 ("), 159
- 下载部分，iOS Dev Center，24
- 动态绑定，253

## • E •
- 编辑器区域，Xcode 工作区窗口，33, 36, 200-202
- 编辑器，Xcode
  - 助理编辑器
    - 将可视化界面与 ViewController 代码连接，390-391
    - 定义，33
    - iPhone 用户界面，393-395
    - Mac 用户界面，411-415
    - @synthesize 编译器指令，393
  - Core Data 模型编辑器，36
  - 映射模型编辑器，36
  - 项目编辑器
    - 构建设置选项卡，40-41
    - 定义，36
    - 信息选项卡，40
    - 概述，39
  - 属性列表编辑器
    - 定义，36
    - 定义 plists，324
    - 披露三角形，338
  - 富文本编辑器，36
  - 脚本编辑器，36
  - 源代码编辑器，36
  - 标准编辑器，33
  - 文本编辑器
    - 代码折叠，53
    - 代码感应，53
    - 上下文相关的帮助，40-41
    - 导航栏，53-54
  - 版本编辑器，33
- 空 main 函数，80
- 封装对象
  - 编写新 main 文件，271–273
  - 创建 Destination 类
    - 设计，264–265
    - 实现方法，265–267
    - 修改 Budget 类，267–269
    - 概述，263–264
    - 从事务对象中移除 UI 类型功能，269–270
  - 创建新项目，260–263
  - MVC 模式
    - 主文件，258–259
    - 概述，255–257
  - 概述，255
- 封装
  - 定义，66
  - 继承和，239
  - 概述，67–69
- @end 编译器指令，155
- 可增强性
  - 数据结构，142–143
  - 定义，64
  - 函数，142–143
  - 面向对象编程，66–67
- 条目，字典，326
- 枚举
  - 数组对象和，184–186
  - 创建新数据类型，133–134
  - 快速枚举，184–185
- 相等运算符
  - == 运算符，103
  - != 运算符，103
  - <= 运算符，99, 103
  - >= 运算符，103
- 错误：参数，353
- 错误
  - 调试器，197–198
  - 语法错误后的错误，422
  - 涉及 #import 语句，422
  - 逻辑，198–200, 424
  - 语义，75
  - 语法，75, 194–196
- 求值表达式，84
- exit 语句，230
- 表达式，84

## • F •
- 可扩展性
  - 数据结构，142–143
  - 定义，63
  - 函数，142–143
  - 面向对象编程，66
- 代码重构，126–127, 259, 428
- 工厂方法，178
- 快速枚举，184–185
- 文件作用域，131
- 过滤栏，Xcode，43
- 查找功能，58–60
- 第一个程序文件夹，Xcode 项目导航器，43
- 固定数组，189–190
- 修复功能，调试器，196–197
- float 数据类型，76
- 浮点数，89–92
- 流程控制，Xcode 工具栏，37–38, 45
- for in 循环，185–186, 189–190
- for in 语句，212
- for 循环，221–223
- 正式协议，359–364
- 前进按钮，Xcode 文本编辑器导航栏，53
- Foundation 命令行工具模板，Xcode，44
- Foundation 框架，48
- 框架
  - Cocoa 框架
    - 类模板，168
    - 容器类，182–184
    - dealloc 消息，292
    - 指定初始化器，287–288
    - 字典对象，306
    - 信息协议，371
    - MVC 设计模式，113, 255–257
    - 概述，19–20
    - plists，325–326
    - 前缀，110
    - 引用计数，292
    - release 消息，293
  - 用对象替换数字，176–178
  - 将对象保存为对象，356
  - 与库相比，20
- Objective-C，19–20
- 重用，70
- 框架文件夹，Xcode 项目导航器，44
- 功能
  - 能够添加到现有程序，63
  - 在现有程序中更改或改进，64
  - 在 main 函数中编码
    - 声明局部变量，160
    - 实例化对象，160–162
    - 概述，160
    - 向对象发送消息，162–163
  - 扩展程序，136–142
- functionArguments 数据类型，127
- functionName 数据类型，127
- 函数
  - 调用，127–128
  - 声明原型，134–136
  - 定义，48–49, 74
  - 扩展程序功能，136–142
  - 可扩展性和可增强性，142–143
  - main 函数
    - C 数组和，192
    - 在其中编码功能，160–164
    - 空，82
    - 功能，160–163
    - 修改以使用新类，248–252
    - 与方法声明相比，153–154
  - NSLog 函数，49
  - 原型，134–136
  - 编写枚举，133–134
  - 概述，122–130
  - 变量作用域，130–132
  - 联合体，132–133

## • G •
- Getter 访问器，314
- Getter 方法，311
- Git，30
- 全局作用域，132
- 全局查找和替换，386–388
- 全局变量，131
- goto 语句，230
- 分组，组织源文件，166
- gutter，204

## • H •
- .h 文件，386–388
- 挂起的程序，197
- 头文件，访问文档，55
- 帮助菜单
  - 访问文档，56–57
  - Xcode 项目导航器，41–42

## • I •
- IBAction 方法，396, 411–412
- IBOutlet 方法，411–412
- id 对象，173
- 标识符
  - 定义，75
  - 变量，78–79
- if else 语句，102, 220
- if 语句，100–102
- 实现定义，148
- 定义其他方法，158–159
- 定义 createBudget: 方法，157–158
- @implementation 编译器指令，156–157
- 概述，156
- Transaction 类，215–216
- @implementation 编译器指令，156–157, 166
- 在程序中实现继承
  - 为子类添加文件，245–246
  - 实现新子类，246–247
  - 修改 main 文件以使用新类，248–252
  - 概述，242
  - Transaction 超类，242–245
- 实现（续）
- iPhone 用户界面
  - 添加方法，397–400
  - 添加出口，390–393
  - Target-Action 连接，393–397
- Mac 用户界面
  - 控件，415–416
  - 概述，409–411
  - 使用助理编辑器添加出口和 Target-Actions，411–415
- #import 语句
  - 涉及的错误，422
  - 在 .h 文件中替换，386–388
- 递增 (++) 运算符，95–96
- 信息选项卡，Xcode 项目编辑器，40
- 非正式协议
  - 定义，371
  - 方法，416
- 继承
  - 在程序中实现，242–252
    - 为子类添加文件，245–246
    - 实现新子类，246–247
    - 修改 main 文件以使用新类，248–252
    - 概述，242
    - Transaction 超类，242–245
  - 多重，240
  - 概述，235
- 多态性
  - 概述，252–253
  - 用多态性替换控制结构，236–242
  - 代码重用和，242
- init 方法
  - ARC 命名约定，300
  - 初始化对象，276–277
  - 超类，调用，278–280
- 初始化
  - 对象，276–287
  - 实例变量，280–281
  - 调用超类的 init 方法，278–280
  - 概述，276–277
  - self = 语句，281–287
  - 符号字符串，336–337
  - 成功提示，427
  - 变量，79–80
- .initWithContentsOfFile: 方法
  - 可变字典，335
  - NSDictionary，327
  - plists，325
  - 读取数组，353
- initWithObjectsAndKeys: 方法，328
- 实例方法
  - awakeFromNib，416
  - createBudget:，157–158
  - 定义，161
  - 工厂，178
  - Getter，311
  - IBAction，396, 411–412
  - IBOutlet，411–412
  - 非正式协议，416
  - init
    - ARC 命名约定，300
    - 初始化对象，276–277
    - 超类，调用，278–280
  - initWithContentsOfFile:
    - 可变字典，335
    - NSDictionary，327
    - plists，325
    - 读取数组，353
  - initWithObjectsAndKeys:，328
  - new，161–162
  - objectForKey:，327
  - removeObjectForKey:
    - 可变字典，347
  - NSMutableDictionary，327
  - setObject:forKey:
    - 可变字典，347
  - NSMutableDictionary，327
  - Setter，311
  - writeToFile:atomically:
    - 可变字典，335
    - NSDictionary，327, 348
  - 概述，325
- 实例变量 (ivars)
  - 访问，314–316, 321
  - 类接口，152
  - 定义，147
  - 初始化对象，280–281
  - 作用域，155–156
  - 在接口中指定，150
- 实例化对象，160–162





### instructions
- 定义，74
- 编写，12-14

### int data type
- 76

### interface
- 声明类接口
- @end 编译器指令，155
- 实例变量，152
- @interface 编译器指令，150-151
- 方法，152-155
- 概述，149-150
- 概述，148-149
- 实例变量作用域，155-156

### Transaction class
- 214-215

### Interface Builder
- 创建 iPhone 用户界面，376-385
- 创建 Mac 用户界面，406-408
- 定义，36
- @interface 编译器指令，150-151, 166

### iOS Dev Center
- 下载部分，24
- iOS 5 资源部分，23
- Xcode 4 页面，25

### iPhone Simulator
- 调试应用程序，384
- 在其中运行 iVacation，400-401

### iPhone user interface
- 创建 iPhone 应用程序 Xcode 项目，374-376
- 使用 Interface Builder 创建，376-385
- 实现
  - 添加方法，397-400
  - 添加出口，390-393
  - Target-Action 连接，393-397
- 概述，373-374
- 在模拟器中运行 iVacation，400-401

### Issue navigator
- Xcode 导航器区域，36

### iVacation
- 在模拟器中运行，400-401

### ivars (instance variables)
- 访问，314-316, 321
- 类接口，152
- 定义，147
- 初始化对象，280-281
- 作用域，155-156
- 在接口中指定，150

### J
- 跳转栏，36
- 跳转语句，230

### K
- 键，可变字典，347
- 关键字
  - @autoreleasepool，299
  - 保留字，Objective-C，109-110

### L
- 标签
  - 定义，218
  - Interface Builder，iPhone，380-381
- 面向对象语言。另见 编程
  - 使用该语言创建计算机程序，14-15
- Objective-C
  - 框架，19-20
  - 库，20
  - 概述，17-18
  - 保留关键字，109-110
  - 在运行时环境中运行程序，19
  - 在其中存储指针，298
  - 开发工具套件，20
  - 理解编程语言，18-19

### language
- 2.0 版，20
- Xcode 4.4，20
- 概述，14
- 语句，73-74
  - 概述，73-74
- 语义，75
- 语法，75
- 变量
  - 数据类型，76-78
  - 字面量，78-79
  - 初始化，79-80
  - 概述，75-76

- 晚期绑定，253
- 启动
  - 在单独窗口中打开文件，53
  - Xcode，27
- 库，Objective-C，20
- 字面量，106
- 调试器中的 Live Issues 功能，196-197
- 局部变量
  - 声明，160
  - 定义，128
- 日志导航器，Xcode 导航器区域，36
- 逻辑错误，198-200, 424
- 逻辑运算符
  - ! 运算符，104
  - && 运算符，104
  - || 运算符，104
  - 概述，103
- long int 数据类型，77
- long long int 数据类型，77
- 循环
  - 添加到程序中，226-229
  - do while 循环，225-226
  - for 循环，221-223
  - 概述，220-221
  - while 循环，223-225

### M
- .m 文件扩展名，44, 172
- Mac 用户界面
  - 创建 Mac 应用程序 Xcode 项目，403-408
  - 使用 Interface Builder 创建，406-408
  - 实现，409-416
  - 其方法，415-416
  - 概述，403
  - 概述，409-411
  - 运行，408
  - 在 Mac 上运行 mVacation，416-417
  - 使用助手编辑器添加出口
    - 和 Targets-Actions，411-415

- main 函数
  - C 数组和，192
  - 在其中编码功能，160-164
  - 概述，82
  - 功能
    - 声明局部变量，160
    - 实例化对象，160-162
    - 概述，160
    - 向对象发送消息，162-163
  - 修改以使用新类，248-252
  - 概述，48-49

- 内存管理
  - ARC
    - autorelease 消息，297-298
    - 将非 ARC 代码转换为 ARC，300-305
    - 告知编译器所有权
      - 使用 Core Foundation 类型对象时，299
    - 命名约定，299-300
    - 概述，296-297
    - release 消息，297-298
    - retain 消息，297-298
    - 在 Objective-C 对象中存储指针
      - 在 C 结构体中，298
    - 使用 @autoreleasepool 关键字，299
  - 概述，288-290
  - 提升和终止负责的对象，290-291
  - 引用计数，292-296
    - ARC，297-305, 426-427
    - 概述，292-296
    - 成功技巧，426-427

- 映射模型编辑器，Xcode，36
- 成员，数据结构，116-117
- 内存
  - 由 char 和 int 数据类型分配，76-77
  - 定义，16
  - 内存泄漏，290
  - 联合体和，132-133
  - 虚拟内存，291

### memory management
- ARC
  - autorelease 消息，297-298
  - 将非 ARC 代码转换为 ARC，300-305
  - 使用 Core Foundation 类型对象时告知编译器所有权，299
  - 命名约定，299-300
  - 概述，296-297
  - release 消息，297-298
  - retain 消息，297-298
  - 在 C 结构体的 Objective-C 对象中存储指针，298
  - 使用 @autoreleasepool 关键字，299
- 手动，292
- 概述，289-290
- 提升和终止负责的对象，290-291
- 引用计数，292-296
  - ARC，297-305, 426-427
  - 概述，292-296
  - 成功技巧，426-427

- 消息
  - alloc，292
  - autorelease，ARC，297-298
  - copy，292
  - dealloc，292
  - 释放，292
  - 向 nil 对象发送，423
  - 向对象发送，调试，423
  - 对象之间，65
  - release
    - ARC，297-298
    - 内存管理和，293, 295-296
  - retain
    - ARC，297-298
    - 内存管理和，294-296
  - 向对象发送，147-148, 162-163
  - 语法，161

- 方法声明，152-153

- 方法
  - 访问器
    - 访问实例变量，310
    - 创建，312
  - 添加
    - 到类，367
    - iPhone 用户界面，397-400
  - 数组
    - count，184, 327
    - objectAtIndex:，184
  - awakeFromNib，416
  - 类方法
    - 参数，153-155
    - 定义，150, 161
    - 方法声明，152-153
    - 操作，147
  - createBudget:，157-158
  - Destination 类，实现，265-267
  - 工厂方法，178
  - getter，311
  - IBAction，396, 411-412
  - IBOutlets，411-412
  - 非正式协议，416
  - init
    - ARC 命名约定，300
    - 初始化对象，276-277
    - 调用超类，278-280
  - initWithContentsOfFile:
    - 可变字典，335
    - NSMutableDictionary，327
    - plists，325
    - 读取数组，353
  - initWithObjectsAndKeys:，328
  - new，161-162
  - objectForKey:，327
  - 重写，240-241
  - removeObjectForKey: 可变字典，347
  - NSMutableDictionary，327
  - setObject:forKey: 可变字典，347
  - NSMutableDictionary，327
  - setter，311
  - writeToFile:atomically: 可变字典，335
  - NSDictionary，327, 348
  - 概述，325

### Model-View-Controller (MVC) pattern
- 定义，113
- 主文件，258-259
- 模型对象，256
- 概述，255-257

### modules
- 定义，18
- 概述，64-65

- 取模运算符，87-88
- 多维数组，191-192
- 多重继承，240
- 可变数组
  - 添加，186-189
- 可变字典
  - 创建，335-336
- NSMutableDictionary，327, 347
- mVacation 程序
  - 在 Mac 上运行，416-417

### N
- 命名约定
  - 访问器，322
  - ARC，299-300
  - 类别，172
  - 类，172-173
  - 标识符，78-79
  - 协议，172
  - 变量，172
- Xcode 文本编辑器中的导航栏
  - 后退按钮，53
  - 前进按钮，53
  - 首选项按钮，53-54
  - 重新加载文件菜单按钮，53-54
- 导航区域菜单按钮，53-54
- 选择器，34
- 导航器区域，Xcode 工作区窗口，35-36, 42
- new 消息
  - 内存管理和，292
  - 概述，177
- new 方法，161-162
- 新建项目助手，374
- 新建项目窗口，Xcode 应用程序，27-28
- NeXT Interface Builder，377
- nib 文件，377
- nil 对象
  - 定义，173
  - 涉及的错误，423
  - 初始化对象，248
- 非 ARC 代码，转换为 ARC，300-305
- nonatomic 属性，313-314
- NSArray 数组，183, 189-190
- NSDictionary 字典，327
- NSLog 语句
  - 使用它拆分长代码行，159
  - 概述，49-50
  - 与增量开发一起使用，424
- NSMutableArray 数组。另见 数组
  - 添加到程序中，186-189
  - 定义，182-183
- NSMutableDictionary 字典
  - removeObjectForKey: 方法，327
  - setObjectForKey: 方法，327, 347
- NSNumber 对象
  - 文档和，178-180
  - init 方法，278
  - 概述，176-178
  - 用作参数，180-181

### O
- objectAtIndex: 数组方法，184
- objectForKey: 方法，NSDictionary，327
- Objective-C
  - 框架，19-20
  - 库，20
  - 概述，17-18
  - 保留关键字，109-110
  - 在运行时环境中运行程序，19
  - 在其中存储指针，298
  - 开发工具套件，20
  - 透明性，64, 66
  - 理解编程语言，18-19
  - 2.0 版，20
  - Xcode 4.4，20





### 面向对象编程。另见 编程
- 概念
- 封装，67–69
- 概述，67
- 多态性，69–70

### 模块，64–65

### Objective-C
- 框架，19–20
- 库，20
- 概述，17–18
- 保留关键字，109–110
- 在运行时环境中运行程序，19
- 在其中存储指针，298
- 开发工具套件，20
- 理解编程语言，18–19
- 2.0 版，20
- Xcode 4.4，20

### 概述，14–15, 63–64

### 可重用代码，70

### 语句
- 概述，73–74
- 语义，75
- 语法，75
- 理解对象的行为，65–67

### 变量
- 数据类型，76–78
- 标识符，78–79
- 初始化，79–80
- 概述，75–76

### 对象
- 添加到可变数组，184
- 分配，275–276
- 数组对象
  - 添加可变数组，186–189
  - 容器类，182–184
  - 枚举与，184–186
  - 固定数组，189–190
  - 概述，181–182
- C 数组
  - 扩展到多维数组，191–192
  - main 函数，192
  - 概述，190–191
- 类与，145–148

### 已定义，74

### 指定初始化器，287

### 字典，326

### 封装
- 编写新 main 文件，271–273
- 创建 Destination 类，263–270
- 创建新项目，260–263
- MVC 模式，255–259
- 概述，255

### 扩展类别的行为，366–371

### 委托，358

### 概述，357–358

### 协议，359–366

### 可扩展性和可增强性，143

### 从概述获取数据，309–310

### 使用访问器，316–320

### 初始化
- 实例变量，280–281
- 调用超类的 init 方法，278–280
- 概述，276–277
- self 语句，281–287
- self 语句，有效管理，425–426

### NSSet
- 文档与，178–180
- init 方法，278
- 概述，176–178
- 作为参数使用，180–181
- 概述，175, 275

### 基本类型，325

### 保留计数，292

### 向其发送消息，162–163

### 可序列化，325

### 事务
- 控制语句与，212–216
- 从中移除 UI 类型功能，269–270
- 理解行为，65–67

### 视图，MVC，256

### 操作。另见 运算符
- 已定义，13, 147
- 语义与，75

### 运算符
- 算术，81–89
- 箭头 (->)，106, 138
- 赋值，79, 84
- 按位
  - & 运算符，93
  - ^ 运算符，93
  - | 运算符，93
  - ~ 运算符，93
  - << 运算符，93
  - >> 运算符，93
  - 概述，92
- 强制转换 ( ( ) ), 97
- 逗号 ( , ), 96–97
- 复合赋值
  - &= 运算符，93
  - *= 运算符，93
  - /= 运算符，93
  - ^= 运算符，93
  - |= 运算符，93
  - += 运算符，93
  - -= 运算符，93
  - <<= 运算符，93
  - >>= 运算符，93
  - 用法，94–95
- 条件 (?)，104
- 自减 (––)，95–96, 105
- 已定义，18, 74
- 解引用 (*)，105
- 相等
  - != 运算符，103
  - <= 运算符，103
  - == 运算符，103
  - >= 运算符，103
- 浮点数，89–92
- 自增 (++)，95–96
- 逻辑
  - ! 运算符，104
  - && 运算符，104
  - || 运算符，104
  - 概述，103
- 取模，87–88
- 概述，80–81
- 关系
  - < 运算符，103
  - > 运算符，103
- sizeof，97–99

### 选项：参数，353

### 出口
- 向 iPhone 用户界面添加，390–393
- 使用助理编辑器向 Mac 用户界面添加，411–415

### 重写方法，240–241

### P

### 编程范式
- 面向对象编程，65
- 过程式编程，64–65

### 参数，接受数组作为，192

### 括号
- 调用函数与，128
- 在代码中使用，88

### 路径
- 已定义，334–335
- 将数据保存在单独文件中，353–355
- 栈与，202
- 更新字典，348

### plists (属性列表)
- 添加新条目，345–347
- 创建复杂的，337–342
- 创建、初始化和使用符号字符串，336–337
- 创建可变字典，335–336
- 定义，324–326
- 概述，329–332
- 更新字典，347–352
- 使用，332–335

### 指针运算，106

### 指针
- 使用指针访问数据，105–106
- 解引用，105–106, 138
- 在 C 结构体中存储 Objective-C 对象中的指针，298

### 多态性
- 已定义，66–67
- 继承，252–253
- 概述，带有多态性的控制结构，236–242
- 重载，69–70

### 预编译头文件，Xcode，44

### 偏好设置，Xcode，自定义，50–51

### 前缀，自增和自减运算符作为，96

### 预处理器指令，74

### 基本类型，325

### @private 编译器指令，155–156

### 过程式编程范式，64–65, 235

### Products 文件夹，Xcode 项目导航器，44

### 编程
- 使用指针访问数据，105–106
- 常量
  - 已声明，107
  - 已定义，108–109
  - 概述，106–107
- 在代码中做出逻辑决策
  - 布尔类型，99–103
  - 条件运算符，104
  - 相等运算符，103
  - 逻辑运算符，103–104
  - 概述，99
  - 关系运算符，103
- Objective-C
  - 概述，17–18
  - 保留关键字，109–110
  - 在运行时环境中运行程序，19
  - 在其中存储指针，298
  - 开发工具套件，20
  - 理解编程语言，18–19
  - 使用框架和库，19–20
  - 2.0 版，20
  - Xcode 4.4，20
- 面向对象语言
  - 使用它创建计算机程序，14–15
  - 封装，67–69
  - 模块，64–65
  - 概述，14, 63–64, 67
  - 多态性，69–70
  - 可重用代码，70
  - 理解对象的行为，65–67
- 运算符
  - 算术，81–89
  - 按位，92–93
  - 强制转换，97
  - 逗号，96–97
  - 复合赋值，93–95
  - 自减运算符，95–96, 105
  - 浮点数，89–92
  - 自增，95–96
  - 概述，80–81
  - sizeof，97–99
- 概述，9–10, 73
- 范式
  - 面向对象编程，65
  - 过程式编程，64–65
- 程序架构，4
- 配方比较，10–14
- 运行程序，15–17
- 语句
  - 概述，73–74
  - 语义，75
  - 语法，75
- 变量
  - 数据类型，76–78
  - 标识符，78–79
  - 初始化，79–80
  - 概述，75–76

### 项目编辑器，Xcode
- 构建设置选项卡，40–41
- 已定义，36
- 信息选项卡，40
- 概述，39

### 项目层次结构按钮，Xcode 文本编辑器导航栏，53

### 项目导航器，Xcode
- 已定义，35
- 第一个程序文件夹，43
- 框架文件夹，44
- 帮助菜单，41–42
- 项目文件夹，44

### 项目窗口，Interface Builder，378

### 属性
- 已声明
  - 从类内部访问实例变量，314–316
  - 添加，311–312
  - 实现，312–314
  - 概述，311
- 从对象获取数据与，320–322
- strong 和 weak，ARC，313
- @property 实例变量，393

### 属性列表编辑器，Xcode
- 已定义，36
- 定义 plists，324
- 披露三角形，338

### 属性列表 (plists)
- 添加新条目，345–347
- 创建复杂的，337–342
- 创建简单的，335–337
- 创建、包含和使用符号字符串，336–337
- 创建可变字典，335–336
- 定义，324–326
- 概述，329–332
- 更新字典，347–352
- 使用，332–335

### @protected 编译器指令，155–156

### @protected 指令，359–360

### 协议
- 向 Transaction 类添加委托，361–364
- 采用，364–366
- 创建，360–361
- 声明，359–360
- 命名，172
- 概述，359

### 原型，函数，134–136

### @public 编译器指令，155–156

### Q

### 快速帮助，访问文档，54–56

### R

### 可读性
- 标识符，78
- 使用空格以提高，84

### 读取文件，353

### 引用计数
- ARC
  - autorelease 消息，297–298
  - 将非 ARC 代码转换为，300–305
  - 使用 Core Foundation 类型对象时向编译器说明所有权，259
  - 内存管理与，426–427
  - 命名约定，299–300
  - 概述，296–297
- 概述，292–296
- release 消息，297–298
- retain 消息，297–298
- 在 C 结构体中存储 Objective-C 对象中的指针，298
- 使用 autoreleasepool 关键字，299

### 注册，作为 Apple 开发者，22

### 相关文件菜单按钮，Xcode 文本编辑器导航栏，53

### 关系运算符，103

### release 消息
- ARC，297–298
- 内存管理与，293, 295–296

### removeObjectForKey: 方法
- 可变字典，347
- NSMutableDictionary，327

### 保留关键字，Objective-C，109–110

### iOS 5 资源部分，iOS 开发者中心，23

### 保留计数，对象，292

### retain 消息
- ARC，297–298
- 内存管理与，294–296

### return 语句，50, 230

### returnType 数据类型，127

### 可重用代码
- 继承与，242
- 概述，70

### 富文本编辑器，Xcode，36

### 运行按钮，Xcode 工具栏，38, 45

### 运行应用程序
- main.m 文件与，47–50
- 概述，44–45

### 运行时环境
- 在其中运行 Objective-C，19

### 运行时错误，197–198

### S

### 方案菜单，Xcode 工具栏，38, 45

### 方案，37, 45–46

### SCM (软件控制管理) 系统，30

### 变量作用域，123, 130–132, 155–156

### 脚本编辑器，Xcode，36

### 脚本字典编辑器，Xcode，36





### SDK (软件开发工具包)
- 下载 Xcode, 22-26
- 概述, 21-22

### Search navigator, Xcode
- 定义, 35
- 打开, 58
- 搜索项目, 58

### self 语句
- 初始化对象, 281-287
- 调用超类的 init 方法, 278-279

### 语义错误, 75
### 语义, 75

### 分号 (;)
- 循环和, 226
- 与语句一起使用, 73, 79-80

### 可序列化对象, 325
### setObjectForKey: 方法, NSMutableDictionary, 327, 347
### setter 访问器, 314
### setter 方法, 311
### short int 数据类型, 77
### 显示问题导航器, 195
### 有符号数据类型, 77-78
### 有效数字, 78

### 模拟器
- 调试应用程序, 384
- 在其中运行 iVacation, 400-401

### sizeof 运算符, 97-99
### Smalltalk, 66, 255-99
### 源代码管理 (SCM) 系统, 30
### 源代码编辑器, Xcode, 36

### 指定
- 在接口中指定实例变量, 150

### 超类 (基类), 149
### 栈, 36, 201-202
### 标准编辑器, Xcode, 33

### 语句
- break, 218, 230
- @class, 244
- continue, 230
- 控制语句
  - 跳转语句, 230
  - 概述, 74
- switch 语句, 216-220, 231-232
- 事务对象和, 212-216
- 定义, 18
- exit, 230
- for, in, 212
- goto, 230
- if, 100-102
- if else, 102, 220
- #import
  - 涉及的错误, 422
  - 在 .h 文件中替换, 386-388
- NSLog
  - 使用它分隔长代码行, 159
  - 概述, 49-50
  - 与增量开发一起使用, 424
- 概述, 73-74
- return, 50, 230
- self
  - 初始化对象, 281-287
  - 调用超类的 init 方法, 278-279
- 语义错误, 75
- 语法, 75
- 与分号一起使用, 73, 79-80

### 静态分析器, 207-209
### 静态数组, 189
### 静态字典, 327
### 静态文本, 379
### 静态文本, 调试器区域, 206
### Xcode 工具栏中的 Stop Over, 38, 45
### 停止按钮, Xcode 工具栏, 38, 45
### 字符串格式说明符, 84-85
### 字符串字面量, 106-107
### 字符串, 13, 49
### strong 属性, ARC, 313-314
### 结构类型, 数据结构, 116

### 子类
- 为子类添加文件, 245-246
- 抽象, 241
- 定义, 238
- 初始化实例变量, 280-281
- 初始化对象, 276-277
- 实现新子类, 246-247
- 调用 init 方法, 278-280
- 多重继承, 240
- self 语句和, 281-287
- 指定, 149
- Transaction, 242-245

### 成功, 技巧
- 避免“代码搬运工”心态, 429
- 文档, 427
- 软件演进, 429
- 享受乐趣, 430
- 初始化, 427
- 使代码易于理解, 426
- 有效管理对象, 425-426
- 内存管理, 426-427
- 非线性开发, 428
- 概述, 425
- 起步正确, 428-429
- 编写代码, 427-428

### 后缀, 作为递增和递减运算符, 36

### 支持文件文件夹, Xcode 项目导航器, 43-44

## • T •

### 选项卡栏, Xcode, 38

### Target-Action 连接
- iPhone 用户界面, 393-397
- Mac 用户界面, 411-415

### 目标, Xcode, 45
### 文本编辑, 39
### 文本折叠, 53
### Code Sense, 53
### 上下文相关的帮助, 40-41

### 导航栏
- 后退按钮, 53
- 前进按钮, 53
- 项目层次按钮, 53
- 相关文件菜单按钮, 53

### 工具栏, Xcode
- 活动查看器, 38, 45-46
- 断点按钮, 38, 45
- 流程控制, 37-38, 45
- 运行按钮, 38, 45
- 方案菜单, 38, 45
- 停止按钮, 38, 45
- 工作区配置, 38, 46

### Transaction 类
- 添加实现, 215-216
- 添加接口, 214-215
- 概述, 213-214

### 事务对象
- 控制语句和添加 Transaction 类, 213-216
- 管理, 213
- 概述, 212
- 从中删除 UI 类型功能, 269-270

### Transaction 超类, 242-245
### 透明度, 64, 66

### 披露三角形
- Xcode 项目导航器, 43
- 属性列表编辑器, Xcode, 338

### typedef 数据类型
- 定义, 119-120
- 更新代码以使用, 120-122

### switch 语句
- 定义, 213
- 一般讨论, 216-220
- 存在的问题, 231-232

### 符号导航器, Xcode 导航器区域, 35
### 符号字符串, 336-337

### 语法
- 错误
  - 使用调试器捕获, 194-196
- 定义, 75
- 发送消息, 161
- 语句, 75

### @synthesize 编译器指令, 393

## • U

### 从事务对象中删除 UI 类型功能, 269–270
### UIKit 框架, 358
### UML (统一建模语言) 表示法, 238
### 无符号, 132–133
### 无符号数据类型, 77–78
### 更新计数器, 223

### 更新
- 更新代码以使用 typedef 数据类型, 120–122
- 更新字典, 347–352

### 可增强性
- 数据结构, 142–143
- 定义, 64
- 函数, 142–143
- 面向对象编程, 66–67

### 可扩展性
- 数据结构, 142–143
- 定义, 63
- 函数, 142–143
- 面向对象编程, 66

### 用户界面
- 自定义对象, 321
- iPhone
  - 添加方法, 397–400
  - 添加出口, 390–393
  - 创建 iPhone 应用程序 Xcode 项目, 374–376
  - 使用 Interface Builder 创建, 376–385
  - 概述, 373–374
  - 在模拟器中运行 iVacation, 400–401
  - Target-Action 连接, 393–397
- Mac
  - 创建 Mac 应用程序 Xcode 项目, 403–405
  - 使用 Interface Builder 创建, 406–408
  - 实现, 409–416
  - 概述, 403
  - 在 Mac 上运行 mVacation, 416–417

### 实用工具区域按钮, Xcode 视图选择器, 34
### 实用工具区域, Xcode 工作区窗口, 37

## • V

### 变量作用域, 123, 130–132, 155–156

### 变量
- argc 变量, 192
- argv 变量, 192
- 计算机程序, 定义, 12–14
- const, 107
- 数据类型, 76–78
- 定义, 76
- 全局, 131
- 标识符, 78–79
- 初始化, 79–80
- 实例变量
  - 访问, 314–316, 321
  - 类接口, 152
  - 定义, 147
  - 初始化对象, 280–281
  - 作用域, 155–156
  - 在接口中指定, 150
- 局部变量
  - 声明, 160
  - 定义, 128
  - 命名, 172
  - 概述, 75–76
- 变量窗格, 调试器, 201
- 变量窗格作用域栏, Xcode 调试区域, 37

### 版本编辑器, Xcode, 33
### 视图对象, MVC, 256
### 视图选择器, Xcode, 34
### ViewController 代码, 连接可视界面与, 390–391
### 查看器, Xcode 编辑器区域, 36
### 虚拟内存, 291

## • W

### weak 属性, ARC, 313
### 网站, 项目文件夹, 60
### 欢迎屏幕, Xcode 应用程序, 27
### while 循环, 223–225
### 工作区配置, Xcode 工具栏, 38, 46

### 工作区窗口, Xcode
- 调试区域, 37
- 编辑器区域, 33, 36
- 导航器区域, 35–36
- 实用工具区域, 31, 32–33
- 实用工具区域, 37
- 视图, 可选区域, 34

### writeToFile:atomically: 方法
- 可变字典, 335
- NSDictionary, 327, 348
- 概述, 325

### 编写
- 代码, 技巧, 427–428
- 函数
  - 枚举, 133–134
  - 概述, 122–130
  - 变量作用域, 130–132
  - 联合体, 132–133
- 指令, 12–14

## • X, Y, Z •

### Xcode
- 下载, 22–26
- 第一个程序项目, 39
- 概述, 26–31
- 项目编辑器
  - 构建设置选项卡, 40–41
  - 定义, 36
  - 信息选项卡, 40
  - 概述, 39
- 项目导航器
  - 定义, 35
  - 第一个程序文件夹, 43
  - 框架文件夹, 44
  - 帮助菜单, 41–42
  - 产品文件夹, 44
- 属性列表编辑器
  - 定义, 36
  - 定义 plists, 324
  - 披露三角形, 338
  - 富文本编辑器, 36
  - 脚本编辑器, 36
  - 脚本字典编辑器, 36
- 搜索导航器
  - 定义, 35
  - 打开, 58
- 源代码编辑器, 36
- 标准编辑器, 33
- 选项卡栏, 38
- 文本编辑器
  - 代码折叠, 53
  - Code Sense, 53
  - 上下文相关的帮助, 40–41
  - 导航栏, 53–54
  - 工具栏
    - 活动查看器, 38, 45–46
    - 断点按钮, 38, 45
    - 流程控制, 37–38, 45
    - 运行按钮, 38, 45
    - 方案菜单, 38, 45
    - 停止按钮, 38, 45
    - 工作区配置, 38, 46
- 版本 4.4, 20
- 版本编辑器, 33
- 工作区窗口
  - 调试区域, 37
  - 编辑器区域, 33, 36
  - 导航器区域, 35–36
  - 概述, 31, 32–33
  - 实用工具区域, 37
  - 查看可选区域, 34
- Xcode 4 页面, iOS 开发者中心, 25
- xib 文件, 577

## 苹果 & Mac

| 书名 | ISBN |
|-------|------|
| iPad 2 傻瓜书, 第 3 版 | 978-1-118-17679-5 |
| iPhone 4S 傻瓜书, 第 6 版 | 978-1-118-03671-6 |
| Kindle Touch 傻瓜书 | 978-1-118-12960-9 |
| Mac OS X Lion 傻瓜书 | 978-1-118-02205-4 |

## 日志 & 社交媒体

| 书名 | ISBN |
|-------|------|
| Facebook 傻瓜书 | 978-1-118-08337-6 |
| 工作博客傻瓜书 | 978-1-118-03843-7 |
| Twitter 傻瓜书, 第 3 版 | 978-0-470-76879-2 |
| WordPress 傻瓜书, 第 5 版 | 978-1-118-07342-1 |

## 商业

| 书名 | ISBN |
|-------|------|
| 现金流傻瓜书 | 978-1-118-01850-7 |
| 投资傻瓜书, 第 6 版 | 978-0-470-90545-6 |
| 利用社交媒体求职傻瓜书 | 978-0-470-93072-4 |
| QuickBooks 2012 傻瓜书 | 978-1-118-09120-3 |
| 简历傻瓜书, 第 6 版 | 978-0-470-87361-8 |
| 开设 Etsy 商店傻瓜书 | 978-0-470-93067-0 |

## 烹饪与招待

| 书名 | ISBN |
|-------|------|
| 烹饪基础傻瓜书, 第 4 版 | 978-0-470-91388-8 |
| 葡萄酒傻瓜书, 第 4 版 | 978-0-470-04579-4 |

## 饮食与营养

| 书名 | ISBN |
|-------|------|
| 壶铃傻瓜书 | 978-0-470-59929-7 |
| 营养学傻瓜书, 第 5 版 | 978-0-470-93231-5 |
| 餐厅卡路里计数器傻瓜书 | 978-0-470-64405-8 |

## 数码摄影

| 书名 | ISBN |
|-------|------|
| 数码单反相机与摄影傻瓜书, 第 4 版 | 978-1-118-14489-3 |
| 数码单反设置与快捷方式傻瓜书 | 978-0-470-91763-3 |
| Photoshop Elements 10 傻瓜书 | 978-1-118-10742-3 |

## 园艺

| 书名 | ISBN |
|-------|------|
| 园艺基础傻瓜书 | 978-0-470-03749-2 |
| 蔬菜园艺傻瓜书, 第 2 版 | 978-0-470-49870-5 |

## 绿色/可持续

| 书名 | ISBN |
|-------|------|
| 饲养鸡只傻瓜书 | 978-0-470-46544-8 |
| 绿色清洁傻瓜书 | 978-0-470-39106-8 |

## 健康

| 书名 | ISBN |
|-------|------|
| 糖尿病傻瓜书, 第 3 版 | 978-0-470-27086-8 |
| 食物过敏傻瓜书 | 978-0-470-09584-3 |
| 无麸质生活傻瓜书, 第 2 版 | 978-0-470-58589-4 |

## 爱好

| 书名 | ISBN |
|-------|------|
| 养蜂傻瓜书, 第 2 版 | 978-0-470-43065-1 |
| 国际象棋傻瓜书, 第 3 版 | 978-1-118-01695-4 |
| 绘画傻瓜书, 第 2 版 | 978-0-470-61842-4 |
| eBay 傻瓜书, 第 7 版 | 978-1-118-09806-6 |
| 针织傻瓜书, 第 2 版 | 978-0-470-28747-7 |

## 语言与外语

| 书名 | ISBN |
|-------|------|
| 英语语法傻瓜书, 第 2 版 | 978-0-470-54664-2 |
| 法语傻瓜书, 第 2 版 | 978-1-118-00464-7 |
| 德语傻瓜书, 第 2 版 | 978-0-470-90101-4 |
| 西班牙语必备傻瓜书 | 978-0-470-63751-7 |
| 西班牙语傻瓜书, 第 2 版 | 978-0-470-87855-2 |

![](img/c8314d682c4965b9dbd970a67d5e0ed1_474_0.png)

![](img/c8314d682c4965b9dbd970a67d5e0ed1_474_1.png)

![](img/c8314d682c4965b9dbd970a67d5e0ed1_474_2.png)

![](img/c8314d682c4965b9dbd970a67d5e0ed1_474_3.png)





## 数学与科学

- 代数 I 傻瓜书，第2版 978-0-470-55964-2
- 生物学傻瓜书，第2版 978-0-470-59875-7
- 化学傻瓜书，第2版 978-1-118-00730-3
- 几何傻瓜书，第2版 978-0-470-08946-0
- 初级代数精要傻瓜书 978-0-470-61838-7

## 微软 Office

- Excel 2010 傻瓜书 978-0-470-48953-6
- Office 2010 全能傻瓜书 978-0-470-49748-7
- Office 2011 Mac 版傻瓜书 978-0-470-87869-9
- Word 2010 傻瓜书 978-0-470-48772-3

## 音乐

- 吉他傻瓜书，第2版 978-0-7645-9904-0
- 单簧管傻瓜书 978-0-470-58477-4
- iPod 与 iTunes 傻瓜书，第9版 978-1-118-13060-5

## 宠物

- 猫傻瓜书，第2版 978-0-7645-5275-5
- 狗狗全能傻瓜书 978-0-470-52978-2
- 海水水族箱傻瓜书 978-0-470-06805-2

## 宗教与灵修

- 圣经傻瓜书 978-0-7645-5296-0
- 天主教傻瓜书，第2版 978-1-118-07778-8
- 灵性傻瓜书，第2版 978-0-470-19142-2

## 自助与人际关系

- 幸福傻瓜书 978-0-470-28171-0
- 克服焦虑傻瓜书，第2版 978-0-470-57441-6

## 老年人

- 老年人填字游戏傻瓜书 978-0-470-49157-7
- 老年人 iPad 2 傻瓜书，第3版 978-1-118-17678-8
- 老年人笔记本电脑与平板电脑傻瓜书，第2版 978-1-118-09596-6

## 智能手机与平板电脑

- 黑莓手机傻瓜书，第5版 978-1-118-10035-6
- Droid X2 傻瓜书 978-1-118-14864-8
- HTC ThunderBolt 傻瓜书 978-1-118-07601-9
- 摩托罗拉 XOOM 傻瓜书 978-1-118-08835-7

## 体育

- 篮球傻瓜书，第3版 978-1-118-07374-2
- 足球傻瓜书，第2版 978-1-118-01261-1
- 高尔夫傻瓜书，第4版 978-0-470-88279-5

## 考试准备

- ACT 傻瓜书，第5版 978-1-118-01259-8
- ASVAB 傻瓜书，第3版 978-0-470-63760-9
- GRE 考试傻瓜书 978-0-470-00919-2
- 警察考试傻瓜书 978-0-470-88724-0
- 系列7考试傻瓜书 978-0-470-09932-2

## Web 开发

- HTML、CSS 与 XHTML 傻瓜书，第7版 978-0-470-91659-9
- Drupal 傻瓜书，第2版 978-1-118-08348-2

## Windows 7

- Windows 7 傻瓜书 978-0-470-49743-2
- Windows 7 书 + DVD 套装 978-0-470-52398-8
- Windows 7 全能傻瓜书 978-0-470-48763-1

![](img/c8314d682c4965b9dbd970a67d5e0ed1_475_0.png)

## 无论您身处人生何处，Dummies 都能让事情变得更简单。

从时尚到 Facebook®，从葡萄酒到 Windows®，以及两者之间的一切，Dummies 都能让事情变得更简单。

![](img/c8314d682c4965b9dbd970a67d5e0ed1_476_0.png)

![](img/c8314d682c4965b9dbd970a67d5e0ed1_476_1.png)

## Dummies 产品让生活更轻松！

- DIY
- 消费电子产品
- 手工艺
- 软件
- 厨具
- 爱好
- 视频
- 音乐
- 游戏
- 以及更多！

如需更多信息，请访问 Dummies.com® 并按类别搜索商店。

在线与我们联系，网址为 www.facebook.com/fordummies 或 @fordummies

![](img/c8314d682c4965b9dbd970a67d5e0ed1_477_1.png)

FOR DUMMIES 让一切变得更简单！

## 移动应用

### 傻瓜书

![](img/c8314d682c4965b9dbd970a67d5e0ed1_480_0.png)

## 移动应用 FOR DUMMIES

### 总有一款 Dummies 应用适合您

拥有超过 2 亿册印刷图书和 1600 多种独特书名，Dummies 是操作指南信息领域的全球领导者。现在，您可以在 App 中获得同样出色的信息。涵盖葡萄酒、西班牙语、认证等主题，您可以立即获取所需信息，且格式值得信赖。如需了解所有 Dummies 应用的信息，请从电脑访问 www.Dummies.com/go/mobileapps，或从手机访问 www.Dummies.com/go/dummiesapps。

![](img/c8314d682c4965b9dbd970a67d5e0ed1_482_0.png)

## 了解如何将您的绝妙应用创意转化为真实、强大的 Objective-C 应用程序！

Objective-C 是 iPhone、iPad 和 Mac 应用程序的语言。本书采用通俗易懂的英语编写，让您轻松学习如何将创意转化为 Apple 设备的精彩应用！即使您完全没有编程经验，本书也将为您提供创建真正应用所需的知识、技能和信心。

- 起跑线 — 了解程序的工作原理、所需工具，以及将创意转化为可运行程序所需的条件
- 循序渐进 — 从开发一个简单的应用开始，并在学习 Objective-C 的更多功能时在此基础上进行扩展
- 掌握术语 — 掌握 Objective-C 的指令集和框架
- 万物之本 — 了解对象、其来源以及如何扩展其行为
- 一举两得 — 设计您的应用，使其可同时插入 Mac 和 iOS 设备的用户界面

请访问配套网站 www.dummies.com/go/objcprogrammingfd 查找本书中的所有代码

### 打开本书，您将发现：

- 计算机语言的工作原理
- 下载和安装 SDK 的说明
- 关于变量和运算符的全部内容
- 对象是什么以及您可以用它们做的所有事情
- 成功调试的秘诀
- 管理内存的建议
- 添加用户界面的步骤
- 成为快乐开发者的十条建议

访问 Dummies.com® 观看视频、逐步示例、操作指南文章或购物！

Neal Goldstein 是资深程序员，也是 iOS 编程主题的可信赖讲师。他是所有版本的《iPhone 应用开发傻瓜书》的作者。Karl Kowalski 是一位专注于安全和移动应用的程序员，也是《Mac 应用开发傻瓜书》的作者。

