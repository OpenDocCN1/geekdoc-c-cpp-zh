# Silverlight 4：问题 - 设计 - 解决方案





![](img/48bd489c833bd759ce4dd6ba5f9656fe_0_0.png)

## 充分利用 wrox.com

### 互动

通过参与我们的 P2P 论坛 @ p2p.wrox.com 在线发挥积极作用。

### Wrox 在线图书馆

我们的数百本书可通过 Books24x7.com 在线阅读。

### Wrox Blox

下载简短的信息文章和代码，让您与时俱进，避免出错！

### 加入社区

在 newsletter.wrox.com 注册我们的免费月度通讯。

### 浏览

想要更多 Wrox 内容吗？我们提供关于 .NET、SQL Server、Java、XML、Visual Basic、C#/ C++ 等方面的图书和电子书！

## 关于作者

![](img/48bd489c833bd759ce4dd6ba5f9656fe_8_0.png)

**NICK LECRANSKI** 是一名开发人员，拥有 10 年的经验，涉及广泛的 Microsoft 技术，包括 Visual C++、C#、VB、VB.NET、SQL Server、.NET Framework、ASP.NET、AJAX、Silverlight 等。他拥有计算机科学学士学位，曾在从生物识别到金融服务等多个领域工作。他还是 MyFitnessJournal.com 的创始人/首席开发人员，这是一个目前使用 Silverlight 技术并拥有数千名注册用户的健身训练网站。

## 关于技术编辑

**JONATHAN MARBUTT** 是位于阿拉巴马州伯明翰的 WayCool Software, Inc. 的开发副总裁。他自 1996 年起一直从事专业软件开发，涵盖了从 VB6 到 .NET 的各种 Microsoft 技术。近年来，Jonathan 使用 Silverlight 为非营利部门构建富互联网业务线应用程序。通过这项开发工作，他利用 Microsoft 产品（如 Expression Blend）和 Silverlight 等技术，专注于用户体验 (UX)。您可以通过 http://www.jmtechware.com 联系 Jonathan。

## 致谢

撰写像这样的一本技术书是一次开阔眼界的经历。多年来，我一直站在读者的另一侧，阅读了从视频游戏编程到最新版本 ASP.NET 等主题的数百本书。我从未想过撰写和制作上述书籍之一需要付出多少努力。现在，作为一名完成第一本书的初次作者，我可以肯定地说，我再也不会对作者和出版人所付出的艰苦工作视而不见了。话虽如此，我想花点时间感谢每一位帮助使本书成为可能的人。首先，我想感谢我的妻子，尽管她怀孕了，预产期正好安排在写这本书的中间，她仍然鼓励我所做的工作，并忍受了许多周末的写作马拉松。不用说，自从开始写书以来，我的家务清单已经变长了。接下来，我想感谢我的女儿 Tabetha，由于我的日程安排很忙，今年我只能带她去看了一场 Mets 的比赛。幸运的是，那支球队很糟糕，所以这也算不上什么牺牲。

完成像这样的一本书需要我本人以及 Wrox Press 的辛勤团队付出数月的艰苦努力。我无法充分表达 Wrox Press 团队在出版新书方面是多么敬业和专业，但我将通过感谢那些直接参与完成并使 Silverlight 4 Problem-Design-Solution 取得成功的人来尝试表达。

首先，我想感谢 Maureen Spears，她是本书的项目编辑。作为初次作者，与一位非常有耐心的编辑配对至关重要。幸运的是，整个过程中 Maureen 都在我身边。无论是测试版中的重大更改，还是其他威胁要破坏我按时完成任务的疯狂问题，Maureen 总是那种冷静的理性声音，会向我保证无需担心，这些事情时常发生。更多时候，仅仅知道自己不是唯一遇到这些障碍的作者，通常就足以让我达到下一个里程碑。除了 Maureen，我还有一位出色的副本编辑 Nancy Rappaport，她无疑在这个项目中手头工作繁重。多亏了她的勤奋工作，各章在逻辑上讲得通，语法也正确。作为一名全职软件开发人员，写作时语法并不总是我首先考虑的事情。当然，虽然我的全职工作重点是编程，但当你写一本技术书时，必须让另一位专业软件开发人员审查内容，以确保作者不会在过程中丢失读者。我的技术编辑 Jonathan Marbutt 是一位宝贵的资源，他确保章节代码不仅能够编译，还审查了伴随章节讨论的主题。

最后，我想感谢 Wrox 的两位人士，他们使本书得以实现。感谢获得编辑 Paul Reese，从一开始他就在那里帮助我将书籍创意转化为最终启动项目的真正提案。最后，我想感谢副出版人 Jim Minatel，我最初就是联系他提出这个想法。再次感谢 Paul 和 Jim，花时间听取我的原始创意，为我提供这个绝佳的机会，并对这位初次作者投下信任票。





## 简介

多年来，已有无数技术和编程方法被发明出来，唯一目的就是增强网站的最终用户体验。最初作为 HTML 中的静态内容页面，很快就演变为由 ASP.NET 等技术驱动的动态页面。有了这些动态页面，开发人员终于可以在 Web 上构建实际应用程序；不久之后，随着 AJAX 等额外增强功能的出现，完整的业务线应用程序开始从桌面迁移到 Web。然而，这些现有技术的一个常见问题是它们依赖于特定于浏览器的 JavaScript 代码。所有太经常，人们会为一种浏览器设计页面，结果同样的代码在另一种浏览器中查看时却惨遭失败。当然，通过足够的努力和一些奇怪的技巧和调整，大多数这些问题都可以解决。然而，这些基于 Web 的应用程序似乎永远无法像其桌面版本那样灵敏和流畅。这就是 Silverlight 等技术派上用场的地方。

虽然 Silverlight 的第一个主要版本在应用程序开发方面并没有提供太多，但 Silverlight 2 很快就为开发人员提供了使用 .NET 代码创建基于 Web 的应用程序的手段，而无需担心浏览器特定问题。作为额外奖励，Silverlight 还带来了丰富的用户界面功能，例如平滑动画和视频支持。尽管 Silverlight 2 在解决这些初始问题方面做得不错，但它仍然缺少开发人员真正将强大的业务线应用程序带到 Web 上所需的一些关键功能。Silverlight 的下一个版本，即版本 3，试图通过添加几个重要的新功能来解决这个问题，包括主题支持、图表、导航、脱机功能等更多功能。然而，即使有了这个版本，仍然有一些功能对业务线应用程序至关重要，其中不少就是打印支持。Silverlight 4 登场了。现在，有了完整的打印支持、隐式样式、使用 DataGrid 控件改进的数据就地编辑支持，以及更新且功能更强大的 WCF RIA Services 版本，你确实拥有了所有必要的工具，可以将现有的业务线应用程序从桌面迁移到 Web，而不会在用户界面功能和响应性方面倒退一步。

我写这本书有几个原因。首先，Silverlight 的这些最新增强功能非常强大，解决了以前版本的许多初始缺陷，我感到有责任通过展示一些最新功能以及使用这些功能开发功能强大的富互联网应用程序（RIA）是多么容易，来帮助推动这项伟大新技术的采用。其次，我感觉虽然已经写了许多关于一般网站开发的书籍，但很少有书籍也涉及网站设计和实施以及部署和商业方面所面临的特定挑战。

在这本书中，我将通过首先引导你创建一个名为 FitnessTrackerPlus 的虚构在线健身跟踪应用程序，来满足这两个愿望。得益于问题-设计-解决方案系列的独特格式，你将看到开发的所有方面，例如需求收集、设计、实现，最后是部署。在了解如何创建网站后，我将把讨论转向创收策略，包括按点击付费广告的集成以及使用 PayPal 的经常性月度订阅。最后，与大多数书籍不同，我不会只涵盖最终构建过程。相反，你将逐步了解如何将最终解决方案部署到真正的共享托管网站。

不过，在开始之前，我想借此机会感谢你，读者，选择了这本书。我真诚希望你会觉得这本书既有趣又充满了你可以应用到自己的基于 Silverlight 的解决方案中的技术。

## 本书适用人群

本书专门面向那些一直在使用 ASP.NET 和 Silverlight 2 或 3 开发解决方案的读者。本书不是这两种技术的入门读物。相反，你将看到如何利用最新版本 Silverlight 的增强功能来创建富互联网应用程序。一般来说，我不会详细介绍如何在 Silverlight 或所有基于 Silverlight 的解决方案所需的相关 ASP.NET 技术中进行开发。本书具体介绍了 Silverlight 4 的新功能，包括 WCF RIA Services 和新的 Silverlight 工具包。为了从本书中获得最大收益，你应该很好地了解如何使用所有现有的 Silverlight 控件。

## 本书内容

本书涵盖了与 Silverlight 4 和 Silverlight 工具包中新功能相关的许多主题。以下是每章将要涵盖内容的简要概述。

- 第 1 章：FitnessTrackerPlus 概述。
- 第 2 章：多层架构、XAML、Silverlight 4 概述、LINQ to SQL、Entity Framework、SQL Server 2008、WCF RIA Services。
- 第 3 章：带有 ASP.NET 成员资格、角色和配置文件提供程序的 WCF RIA Services。
- 第 4 章：Silverlight 工具包、主题和创建仪表板。
- 第 5 章：使用 AutoCompleteBox、DataGrid、DataForm 和 Silverlight 工具包中的其他控件进行数据输入。
- 第 6 章：使用级联 ComboBox 控件进行更多数据输入以及更多 WCF RIA Services 工作。
- 第 7 章：使用新的 DomainDataSource 控件进行轻松数据绑定并实现基本插件系统。
- 第 8 章：向仪表板添加图表。
- 第 9 章：使用导航框架创建公共日记页面并将 HTML 与 Silverlight 集成。





- 第 10 章：社交网络和创建 MySpace Silverlight 应用程序。
- 第 11 章：使用 AdSense 和 PayPal 订阅产生收入。
- 第 12 章：最终构建并部署到实时共享托管提供商—Discount ASP.NET。

## 使用本书所需的内容

要跟随本书以及编译和运行 FitnessTrackerPlus 应用程序，您需要以下内容：

- Windows 7、Windows Vista、Windows XP、Windows Server 2008 或 Windows Server 2003。
- Visual Studio 2010 的任何版本。在本书中，我使用 Visual Studio 2010，但您也可以在免费的 Express Edition 下编译所有代码并运行。
- Silverlight 4 Tools SDK。
- Silverlight Toolkit。
- WCF RIA Services Framework SQL Server Express 2008。
- Expression Blend（用于查看/编辑 XAML，可选）。

## 约定

为了帮助您充分利用文本并跟踪正在发生的事情，我们在整本书中使用了一系列约定。

![](img/48bd489c833bd759ce4dd6ba5f9656fe_18_0.png)

![](img/48bd489c833bd759ce4dd6ba5f9656fe_18_1.png)

关于文本中的样式：

- 初次引入新术语和重要单词时使用斜体。
- 键盘按键显示如下：Ctrl+A。

> 文本中的文件名、URL 和代码显示如下：persistence.properties。
> 代码以两种不同的方式呈现：
> 对大多数代码示例，我们使用无高亮显示的等宽字体。
> 我们使用加粗的等宽字体来强调在当前上下文中特别重要的代码。

## 源代码

在学习本书中的示例时，您可以选择手动输入所有代码，也可以使用随书提供的源代码文件。本书中使用的所有源代码均可在 www.wrox.com 上下载。进入网站后，只需查找书名（可以使用搜索框或书名列表之一），然后在书籍详情页单击“下载代码”链接，即可获取本书的所有源代码。

可从 wrox.com 下载的代码片段带有一个图标，代码片段的文件名会在代码后的代码注释中给出，就像本段落后面的示例一样。如果是完整的代码清单，文件名应出现在清单标题中。

![](img/48bd489c833bd759ce4dd6ba5f9656fe_19_0.png)

```
`code snippet [filename]`
```

> > 由于许多书籍标题相似，您可能会发现按 ISBN 搜索最为方便；本书的 ISBN 是 978-0-470-53404-5。

下载代码后，只需使用您喜欢的压缩工具将其解压缩即可。或者，您可以访问 Wrox 主要代码下载页面 www.wrox.com/dynamic/books/download.aspx，查看本书及所有其他 Wrox 图书提供的代码。

## 勘误

我们竭力确保文本和代码中没有错误。然而，没有人是完美的，错误确实会发生。如果您在我们的某本书中发现错误，例如拼写错误或有缺陷的代码片段，我们将不胜感激您的反馈。通过提交勘误，您可能会为其他读者节省数小时的沮丧，同时也将帮助我们提供更高质量的信息。

要查找本书的勘误页面，请访问 www.wrox.com，并使用搜索框或书名列表之一查找书名。然后，在书籍详情页上单击“勘误”链接。在此页面上，您可以查看已提交并由 Wrox 编辑发布的本书所有勘误。包含每本书勘误链接的完整书籍列表也可在 www.wrox.com/misc-pages/booklist.shtml 上找到。

如果您在勘误页面上未发现“您的”错误，请访问 www.wrox.com/contact/techsupport.shtml 并填写表格，将您发现的错误发送给我们。我们将检查信息，如果合适，会在本书的勘误页面上发布消息，并在书籍后续版本中修复问题。

## P2P.WROX.COM

如需与作者和同行交流，请加入 p2p.wrox.com 上的 P2P 论坛。论坛是一个基于 Web 的系统，您可以在其中发布与 Wrox 图书及相关技术相关的消息，并与其他读者和技术用户互动。论坛提供订阅功能，当论坛上有新帖子时，会向您发送您选择的感兴趣主题的电子邮件。Wrox 作者、编辑、其他行业专家以及您的同行读者都活跃在这些论坛上。

在 http://p2p.wrox.com 上，您会发现许多不同的论坛，这些论坛不仅在您阅读本书时有所帮助，在您开发自己的应用程序时也同样有用。要加入论坛，只需执行以下步骤：

1. 访问 p2p.wrox.com 并单击“注册”链接。
2. 阅读使用条款并单击“同意”。
3. 填写加入所需的信息以及您希望提供的任何可选信息，然后单击“提交”。
4. 您将收到一封电子邮件，其中包含有关如何验证帐户并完成加入流程的信息。

> 您可以在不加入 P2P 的情况下阅读论坛中的消息，但若要发布自己的消息，则必须加入。

加入后，您可以发布新消息并回复其他用户发布的消息。您可以随时在 Web 上阅读消息。如果您希望特定论坛的新消息通过电子邮件发送给您，请在论坛列表中单击论坛名称旁的“订阅此论坛”图标。

有关如何使用 Wrox P2P 的更多信息，请务必阅读 P2P 常见问题解答，以了解论坛软件的工作原理，以及许多特定于 P2P 和 Wrox 图书的常见问题。要阅读常见问题解答，请单击任何 P2P 页面上的“常见问题解答”链接。

## FitnessTrackerPlus

### FitnessTrackerPlus 应用程序概述

2008 年秋季，Microsoft 发布了其新的以媒体为中心的浏览器插件 Silverlight 的一个更新。对于可能已安装 Silverlight 以观看 2008 年夏季奥运会的最终用户来说，这次更新可能并不十分令人兴奋，但对于使用 Microsoft Web 技术的开发人员来说，一场重大变革已经发生。Silverlight 2.0 终于包含了长期期待的直接在 Silverlight 世界中进行 C#/VB.NET 编程的支持。开发人员不再被迫仅使用基于 JavaScript 的 API 来利用该插件。随着 C#/VB.NET 支持的加入，Silverlight 似乎终于迈出了支持业务线风格应用程序所需的必要一步。尽管与其前身相比有了巨大改进，但 Silverlight 2 在业务线控件方面仍有很多不足之处。幸运的是，Microsoft 听取了开发人员的意见，并在版本 3 中进行了几项重要改进，专门解决了业务线需求。尽管 Silverlight 3 的发布意味着开发人员拥有用于创建富 Internet 应用程序的强大工具包，但仍有一些功能被省略，而这些功能对于将业务线应用程序从桌面过渡到 Web 至关重要。然而，随着 Silverlight 4 最新版本的发布，这些功能终于进入了运行时，包括新的打印 API、RichTextArea、剪贴板 API、鼠标滚轮支持、隐式主题和右键单击事件处理等。打印、右键单击菜单和剪贴板支持等功能提供了 Silverlight 拼图中缺失的业务线最终部分，事实上，这可能使 Silverlight 的最新版本成为开发人员迄今为止最令人兴奋的版本。

本书的主要目的是向您介绍这些出色的新功能，并向您展示一些可应用于开发基于 Silverlight 的业务线解决方案的高级技术。在本书中，我将遵循 Wrox Problem-Design-Solution 风格，因此每一章都包含详细的问题陈述，随后是设计分析和解决方案实现。我不会讨论 Silverlight 及各种控件的详细 API 信息；但是，所有这些信息均可通过从 http://www.silverlight.net 下载官方 Silverlight 4 文档获得。本书将带您创建一个功能齐全的 Silverlight 4 业务线



应用程序，同时涉及可扩展设计、社交网络、SEO、收入生成、丰富用户界面等多个重要主题。

在本章中，您将学习以下内容：

- 如何将一个绝妙的想法转化为设计，从而构建出更出色的 Web 应用程序。
- 应用程序需要哪些页面。
- 您将用于构建应用程序的全新 Silverlight 4 功能有哪些。
- 您将如何通过会员制、个性化、日记和社交网络实际构建该应用程序。您还将学习如何为网站创收，以及如何测试和部署它。
- 您需要下载和安装哪些软件，以及网站的基本设置说明是什么。

当前是 Silverlight 开发的激动人心时刻，该插件已安装在数以百万计的计算机上，并且 MySpace 新宣布了对其的支持，现在是学习如何将该技术融入您自身解决方案的绝佳时机。

## PROBLEM

在全职软件开发几年后，我意识到，长时间坐在椅子上，以及在紧张的编程马拉松期间摄入那些不太健康的食物，我可能需要考虑一些健康习惯，以抵消可能非常久坐的工作环境和生活方式。我采取的第一步是加入当地健身房，并在非编程马拉松期间注意饮食。锻炼几周后，我开始思考，“我得到了想要的结果吗？”这些食物真的对我有好处吗？事实上，在健身房花费这么多小时，我如何衡量自己是否取得了任何进展？” 也许最重要的是，程序员的我决定问，“我如何编写一些软件来帮助我跟踪在这里所做的事情？”

大多数人可能会回家，上网，找到一些能实现该功能的软件或网站。然而，作为程序员，我们可以直接启动 IDE，自己编写一个。我决定要创建一个基于 Silverlight 的新 Web 应用程序，使用户能够跟踪饮食、锻炼和测量数据。如果该网站能够培养一个用户社区，让用户通过网站上托管的公开日志与他人分享成功，并与 Facebook 和 MySpace 等社交网络网站集成，那就更好了。由于这似乎可能成为一个相当受欢迎的网站，能够产生足够的收入来维持自身运营，我也希望通过某种形式的按点击付费广告以及每月高级会员制（用于访问网站的增强功能）来整合一些收入来源。此时，唯一缺少的就是网站名称，当然还有实现。关于名称，我决定使用 FitnessTrackerPlus。我认为“Plus”后缀会让用户知道，他们注册的是比过去可能使用过的传统 ASP.NET 网站功能更丰富的网站。或者至少我会尝试说服自己相信这一点，因为我想不出一个像 Google 或 Twitter 那样好听且吸引人的 Web 2.0 名称，适合用于健身追踪网站。

## DESIGN

在本书中，您将创建一个 Silverlight 4 Web 应用程序，并利用 Silverlight 4 中包含的新功能，为用户提供比传统 ASP.NET 网站更具响应性的丰富用户界面。虽然重点将放在创建在线健身追踪系统上，但讨论的许多功能和技术也可以应用于其他业务应用程序。与大多数业务应用程序一样，该网站的主要目的是允许用户输入数据并查看该数据的报告。您还将为网站添加社交网络功能。最终，您应该能够在 Silverlight 中构建自己的业务应用程序时，利用数据输入、图表、网站结构、SEO 和社交网络组件。

### 确定网站需求

FitnessTrackerPlus 设计阶段的第一步是获取网站的详细需求列表。我简要提及了网站所需的一些最基本的高级功能，但现在是时候把所有内容都充实出来了。与任何应用程序一样，在编写一行代码之前，最好尽可能收集关于需求的详细信息。与在已经开始编写解决方案后进行更改相比，在这个阶段进行更改始终更容易。以下部分列出了 FitnessTrackerPlus 将包含的主要功能。

### 可扩展性

网站越受欢迎，就越重要能够处理新流量而不给现有用户造成问题。为了实现这一点，应使用多层架构。这使得网站能够随着其受欢迎程度的增长而增长，同时在用户界面、业务逻辑和数据访问代码之间保持清晰的分离。

### 丰富用户界面

用户将登录网站以快速输入每日锻炼、食物和测量数据。利用 Silverlight 的丰富用户界面有助于确保数据输入任务所花费的时间最少。用户在输入数据上花费的时间越少，他们查看报告、衡量进度以及与他人互动的时间就越多。使此过程简单且无痛的关键是确保页面不会被大型数据输入表单所杂乱填充。食物、锻炼和测量的数据输入应足够简单，以便用户能够快速弄清楚需要做什么才能输入信息。现在，为用户提供多个主题也是网站的常见做法，以便他们可以选择自己喜欢的配色方案或网站布局。您的网站应提供类似的主题选择功能，并且还要记住主题偏好，以便下次登录时可以恢复。

### 仪表板

用户成功登录网站后，应看到一个显示当天基本健身信息的仪表板。仪表板应提供简洁、不杂乱的外观，并让用户快速访问当前测量数据、营养和锻炼摘要，以及您希望用户了解的任何网站公告。网站公告可以是一个很好的工具，用于让用户了解即将进行的网站维护或新功能，以及当前正在为未来版本开发的任何功能。此类公告使您能够避免可能被解读为垃圾邮件的批量电子邮件。

### 营养日志

营养日志的目标是为用户提供一种简单的方式，以输入他们吃的食物，并查看他们在一天中摄入的营养素的基本摘要。由于这是主要目标，任何不直接使此过程更加轻松的控件或功能都不应添加到屏幕上。您经常会发现，您认为会是一个有用的网站，提供您正在寻找的服务，但注册后却发现开发人员尽可能地塞进了尽可能多的功能，而很少考虑对整体用户界面的影响。人们使用您网站的任何部分（尤其是数据输入）都不应该需要培训手册。如果用户不每天回来输入食物，就很难向他们展示他们取得了多大进步。他们能够持续这样做的唯一方式是该过程快速且简单。

为了帮助用户跟踪他们吃的食物，您应该提供一个用户可以搜索的食物数据库。市场上有数百万种食物，在数据库中包含每种食物既不实际也不现实，因此您还需要提供一种机制，让用户创建和管理自定义食物，并附带给定食物的自定义营养成分表。用户不想在网站上浏览整个食物数据库来查找特定食物，因此您需要提供一种辅助搜索方法。大多数网站现在在搜索框中都有某种自动建议功能，可帮助引导用户找到数据库中的正确条目。您的网站应提供类似的功能，即获取用户输入的前几个字符，并建议与食物数据库中的搜索条件匹配的食物。在大多数情况下，您希望用户输入食物的几个字母，单击匹配的项目，然后转到他们吃的下一种食物。

### 锻炼日志

锻炼日志的功能将与营养日志非常相似。同样，主要目标是为用户提供一种快速且简单的方式来输入每日锻炼和锻炼信息。数据库应包含用户可以搜索的一系列知名锻炼。您应该像在食物搜索中一样，向搜索框添加自动建议功能。此外，为了使锻炼输入更加容易，您应该将锻炼分解为各种肌肉群，并为用户提供根据这些肌肉群浏览锻炼的功能。就像您可能无法将所有已知食物都添加到数据库中一样，您很可能也会遗漏人们进行的一些锻炼，因此用户应该能够创建和管理他们自己的自定义锻炼。

### 测量日志

该网站最重要的方面之一是用户可以跟踪他们的当前测量数据。您希望允许输入一些标准测量数据，例如体重、BMI、腰围和腿围。与您在锻炼日志和营养日志中所做的一样，您将提供一种方式，让用户创建他们想要跟踪的自定义测量数据。虽然跟踪数值测量数据可以是衡量健身进度的有效方法，但为用户提供该进度的可视化表示也将是有益的。为了满足此要求，网站应具有一种机制，在用户输入测量数据时上传用户的图像。





## 公共日记页面

一旦您的用户花时间更新他们的日记，他们可能希望与其他用户以及朋友和家人分享他们的更新。

在为任何目标努力时获得积极反馈可以提供强大的动力。

您的网站应该允许用户选择与他人共享信息。

您可以通过提供类似于MySpace和Facebook等其他社交网络网站的公开日记版本来实现这一点。

您希望避免的是强制用户分享一个冗长、复杂的URL，朋友和家人无法记住；您需要网站为用户提供类似 FitnessTrackerPlus/Journals/username 的友好URL。

当用户在浏览器中输入该URL时，它应该直接将他们带到与指定用户名匹配的公开日记页面。

由于一些用户可能不想共享日记中的所有信息，您应该给他们提供共享所有内容或任何食物、锻炼、测量值和日记条目组合的选项。

用户应该能够随时禁用数据共享或再次将其日记设为私有。

## 社交网络集成

虽然您主要试图创建一个数据录入应用程序，但忽略过去几年创建的社交网络网站的爆炸式增长并不明智。

大多数基于内容的网站都已找到与MySpace、Facebook、Twitter等热门网站集成的方法。

提供这种集成进一步促进了信息共享以及收集关于所共享信息的反馈的能力。

由于已经确定您正试图在此处的FitnessTrackerPlus上建立一个新的在线社区，您还希望利用其他一些主要社交网络网站目前提供的集成功能。

除了为用户提供公共日记页面外，您还应该为他们提供在现有社交网络网站（如MySpace）上与他人共享其健身信息的选项。

既然MySpace现在为Silverlight应用程序提供官方支持，您应该能够创建一个MySpace应用程序，允许用户直接从其自己的MySpace个人资料页面共享数据。

## 浏览器历史记录支持

过去几年关于富互联网应用程序（尤其是基于AJAX的解决方案）的投诉之一是缺乏对基本浏览器导航功能的支持。

用户经常会在使用AJAX库的Web应用程序中进行操作，然后单击浏览器上的“后退”按钮，结果被带回主页或登录屏幕。

您的应用程序应完全支持浏览器历史记录和导航功能，以便在任何时候，意外的鼠标单击都不会将用户重定向回登录屏幕或网站上与他们当时正在处理的内容完全无关的其他页面。

## 创收

创建此类网站时需要考虑的一个问题是，如果网站变得流行，并且您想要使用提供SQL Server和ASP.NET等技术的托管提供商，您将不得不承担相关的托管费用。

刚开始时，您很可能可以使用众多可用的共享托管提供商之一。

随着网站的发展，您可能需要考虑专用托管解决方案。

无论哪种情况，最好是不必自己掏腰包支付这些费用。

您需要想出一种创收方式来支付运行和维护此网站的费用。

您可以通过利用按点击付费的广告服务来实现这一点。

除了广告之外，您还可以考虑收取少量月费，以便用户能够访问该网站。

## 像桌面应用程序一样

为本站点的用户界面层选择Silverlight的最重要原因是它为用户提供了丰富的体验。

理想的情况是FitnessTrackerPlus看起来和感觉上像传统的桌面应用程序，并具有用户从这些应用程序中习以为常的功能，例如鼠标滚轮支持、右键单击菜单选项、流畅的用户界面过渡等等。

在开发FitnessTrackerPlus时，您需要确保在整个应用程序中使用这些现在在Silverlight中可用的常见用户界面功能，以让用户觉得这不是一个典型的网站。

## Silverlight 4 功能

作为设计的一部分，您还应该考虑将使用什么技术来实现解决方案。

对于本网站，已经决定使用新的Silverlight 4运行时来为应用程序提供所需的丰富用户界面。

最新版本的Silverlight提供了一些长期期待的功能，这些功能将真正有助于创建丰富的数据录入网站。

例如，使用以前版本的Silverlight实现公共日记功能会困难得多，但新的导航框架使这类功能相对容易实现。

让我们来看看Silverlight最新版本中的一些改进，这些改进将使编程本网站比使用旧版本容易得多。

## 导航框架

坚持使用现有的ASP.NET技术创建网站的一大好处是页面可以被加书签和共享，并且用户可以使用Web浏览器的标准功能轻松地从一个页面导航到下一个页面。

用旧版Silverlight编写的应用程序无法轻松模仿此功能。

虽然您可以创建丰富的用户界面，但做一些基本的事情（例如支持浏览器历史记录以及“前进”和“后退”按钮）却极其困难。

为用XAML编写的页面创建直接链接也非常困难。

新的导航框架通过允许开发人员创建在XAML中具有完整浏览器导航功能支持以及深度链接的页面来解决所有这些问题，因此现在可以轻松共享基于XAML的页面URL。

新的导航框架还包括将长而复杂的URL映射为简单、易于记忆的URL的功能。

在处理公共日记页面时，这将变得很重要，并允许Web上的其他人使用易于记忆的URL（例如FitnessTrackerPlus.com/username）访问这些页面。

App.xaml文件中的URL映射由以下代码中显示的新UriMapper类处理：

```
<navigation:UriMapper x:Key="uriMapper">
    <navigation:UriMapping Uri="/{user}"
    MappedUri="/Views/PublicJournal.xaml?user={username}" />
</navigation:UriMapper>
```

在此示例中，URI将是默认的FitnessTrackerPlus.com/username，其中(user)将被实际用户名替换。

MappedUri将是包含公共日记的XAML页面的实际路径。

如您所见，导航框架允许单个XAML页面像典型的ASP.NET页面一样行为，并带有自己的查询字符串。

导航框架还将允许您模拟一些ASP.NET母版页行为。

使用导航框架，您将能够为正在实现的每个功能创建用户控件，同时在所有页面之间共享一个通用的导航菜单和顶部横幅。

导航框架是Silverlight的一项重大增强，它真正让您更接近能够创建将丰富用户界面与传统基于ASP.NET的网站中可用的标准Web功能相结合的Web应用程序。

## 新数据控件

随着新版本的发布，一些重要的新数据控件已可用，包括DataForm和DataPager。

DataGrid控件以前不支持数据分页，这成为控件的一个相当大的限制，尤其是在绑定到可能很大的结果集时。

DataPager为任何实现IPagedViewCollection的数据集提供分页功能。

由于ObjectDataSource支持此接口，您可以设置DataPager与DataGrid协同工作，并为大结果集提供高效的分页机制。

新的DataForm提供了一种非常强大的方式，在标准数据录入表单中显示关于数据项的详细信息。

DataGrid具有类似于ASP.NET中DetailsView的功能，在本应用程序中，您将使用它不仅为自定义食物、锻炼和测量值提供数据录入屏幕，还为在DataGrid中显示的单个营养和锻炼日记条目的详细信息提供数据录入屏幕。

除了DataForm和DataPager控件之外，DataGrid控件本身还进行了重要增强，包括加快控件整体加载时间的优化，以及多种列大小选项，以防止用户调整各种列标题大小时出现水平滚动条。

## 控件工具包

Silverlight控件工具包自运行时版本2发布以来一直可用，但最新版本包括一些新控件，并将一些其他控件提升到Stable频道。

Stable频道中的控件被认为基本上已准备好正式使用，并经过彻底测试。

这些控件仅在错误修复周期期间更新和修改，通常不受重大更改的影响。

Preview频道中的控件可能会进行包括重大更改在内的修改，因此在生产应用程序中使用它们存在一些最小风险。

Experimental频道中的控件仅用于评估。

这些实验性控件不应用于生产应用程序，因为在大多数情况下它们功能不完整，并且几乎可以肯定在版本之间会进行重大更改。

表1-1列出了工具包中可用的控件以及当前的稳定性状态：


### 表 1-1：控件工具包中可用的控件

| 工具包 | 可用控件 |
|---|---|
| 稳定质量带 | DockPanel<br>Expander<br>HeaderedContentControl<br>Label<br>NumericUpDown<br>Viewbox<br>WrapPanel |
| 预览质量带 | Accordion<br>Charting<br>DomainUpDown<br>ImplicitStyleManager<br>LayoutTransformer<br>Rating<br>TimePicker<br>TimeUpDown<br>11 个主题 |
| 实验质量带 | TransitioningContentControl<br>GlobalCalendar<br>TreeMap<br>拖放<br>Busy Indicator |
| 可用主题（全部被视为预览质量带的一部分） | Bubble Crème<br>Bureau Black<br>Expression Dark<br>Expression Light<br>Rainier Purple<br>Rainier Orange<br>Shiny Blue<br>Shiny Red<br>Twilight Blue<br>Whistler Blue |

开发人员可以通过以下 URL 访问 CodePlex 网站上的源代码：http://silverlight.codeplex.com。该项目已开源，因此您可以随意对代码进行修改，并将这些更改集成到自己的项目中。如果您对源代码不感兴趣，也可以仅下载原始二进制文件并将其添加到 Silverlight 项目中。此工具包提供了一些 Silverlight 4 运行时中不可用的出色控件和功能。您将在 FitnessTrackerPlus 应用程序中广泛使用它们。该应用程序将使用 Label、DockPanel、Charting、TimePicker、TimeUpDown、GlobalCalendar、BusyIndicator 以及所有可用主题。在接下来的章节中，我将详细介绍每个控件，并演示它们如何以极少的开发工作量提供大量用户界面功能。

## WCF RIA 服务

这些新服务是 Silverlight 的重要补充，有助于基于新的 ADO.NET 数据服务提供 n 层数据支持。这些服务还提供了一种在客户端执行数据输入验证的方法，同时支持分页、排序和查询数据。WCF RIA 服务还将帮助将 Silverlight 应用程序与 ASP.NET 身份验证和角色管理服务集成。也许这项新功能最大的好处之一是提供了一种处理层间更改跟踪的方法，在早期的 Silverlight 版本中使用 LINQ to SQL 或实体框架等 ORM 技术时，这并不简单。

## 动态、隐式和 BasedOn 样式

Silverlight 4 中的新动态和隐式样式支持提供了一种在运行时更改当前应用主题的方法。在尝试在早期版本的 Silverlight 中实现此功能时，开发人员被迫手动担心将主题元素应用到控件的整个可视化树中。动态样式还提供多次更改主题的功能，此前这是一个困难且容易出错的过程，有时需要重新启动 Silverlight 应用程序才能应用新的主题更改。BasedOn 样式允许其他样式定义从中继承，让您可以创建基样式，然后创建从该基样式继承设置的样式。现在，您可以创建带有一些基本设置的样式，当您需要更改该样式的某个方面以在另一个控件中使用时，不必复制整个原始样式来包含该更改。

最后，隐式样式还让您能够声明应用于指定类型的所有控件的样式。这为跨控件共享样式提供了一种更简单的方法，并且与基于 CSS 的样式非常相似。例如，隐式样式允许您使用类似于以下代码的代码为所有 TextBox 控件设置粗边框：

```
<Style TargetType="TextBox">
<Setter Property="BorderThickness" Value="5" />
</Style>
```

## 其他功能

除了我在前面各节中提到的主要功能增强之外，以下增强功能也已添加到 Silverlight 4 运行时中：

- 摄像头/麦克风访问
- ICOM 支持
- 脱机模式下的 HTML 托管
- 提升信任的应用程序
- 本地文件访问
- COM Interop
- 脱机模式下的通知 API
- 网络身份验证
- 跨域网络支持
- 全屏模式下的键盘访问
- 文本修剪
- 从右到左、双向和复杂脚本
- 脱机 DRM
- H.264 受保护内容
- 支持将 Silverlight 插件用作拖放目标
- 托管可扩展性框架
- 支持 Google Chrome 网络浏览器

## 解决方案

在每章的“解决方案”部分中，我将带您了解构建该章中突出显示的功能所需的完整实现细节。本章的这一部分通常将包含大部分代码片段，以及关于代码在做什么以及为什么这样做的简要讨论和解释。对于本章，我不会深入任何实际代码，而是会快速概述您在第 2 章到第 12 章中可以期望看到的内容。

## 第 2 章

第 2 章主要关于架构以及 Silverlight 开发人员可用的各种技术选择的讨论。当然，目标是确保所做的选择能让您保持多层设计和实现，并同时强调可扩展性和性能。本章将分为关于物理 N 层设计和逻辑 N 层设计的讨论。在最终决定将为 FitnessTrackerPlus 使用哪些技术以及原因之前，我将简要介绍以下技术：

- Silverlight 工具包
- Silverlight 扩展
- ASMX Web 服务
- WCF Web 服务
- WCF RIA 服务
- ADO.NET
- 实体框架
- LINQ to SQL
- ADO.NET 数据服务
- SQL Server
- Oracle
- MySQL

## 第 3 章

在第 3 章中，我将重点介绍如何将 ASP.NET 成员资格、配置文件和角色服务集成到 FitnessTrackerPlus Silverlight 应用程序中。您将看到新的 WCF RIA 服务框架如何使与这些服务的集成变得简单。完成此集成过程后，您将向应用程序添加用户注册和登录功能。最后，我将探讨如何为那些可能尚未下载并安装 Silverlight 插件的用户准备 FitnessTrackerPlus 网站的备用视图。这样，您将确保没有插件的用户仍然可以访问登录页面，并在决定在自己的计算机上安装 Silverlight 之前了解更多有关网站的信息。

## 第 4 章

在第 4 章中，我将介绍仪表板页面的初始设计和实现。仪表板页面将是用户在成功创建新帐户并登录网站后看到的第一个页面。仪表板页面还将为用户提供动态为网站选择主题的功能。在本章中，我将向您展示如何将 Silverlight 控件工具包中的主题文件与 Silverlight 的新动态和隐式样式功能相结合，以便用户能够动态更改当前网站主题。您还将开始使用 ASP.NET 配置文件提供程序，以确保主题选择保存在用户的配置文件中，以便在下次成功登录时恢复。最后，您还将看到如何使用 Silverlight 中包含的新 ChildWindow 控件为用户提供网站公告。

## 第 5 章

第 5 章是三个数据输入章节中的第一个。在本章中，您将设计和实现食物日志页面，用户可以在其中输入每天吃的食物。我将介绍如何使用新的 AutoCompleteBox 控件提供一种用户友好的方式来搜索食物。您还将看到 Silverlight 工具包中的新 GlobalCalendar 控件如何用于为用户提供访问以前食物日志条目的功能。

## 第 6 章

在第 6 章中，您将设计和实现锻炼日志页面。您将不再依赖 AutoCompleteBox 控件，而是将使用级联 DropDownBox 解决方案以便


为用户提供一种简便的方式来为其日志选择锻炼项目。你还将了解如何使用新的 DomainDataSource 控件，以便更轻松地将通过业务逻辑层中创建的 WCF RIA Services 提供的数据进行数据绑定。

## 第 7 章

在第 7 章中，你将创建应用程序的最终数据录入页面。剩下唯一需要处理的页面是测量日志页面。在此页面上，你将为用户提供跟踪各种健身测量值的功能。为了帮助用户进行一些计算，你将构建一个插件系统，该系统将显示一个特殊的模态计算器控件，可根据用户提供的参数计算用户的 BMI 值。

## 第 8 章

在第 8 章中，我将再次查看仪表板页面，以完成之前的一些工作。任何有意义的仪表板的一部分就是为用户提供与其数据相关的可视化反馈。在此示例中，你将向仪表板页面添加一些基本图表组件。正如你将看到的，Silverlight Toolkit 的最新版本使向 Silverlight 应用程序添加图表变得轻而易举。

## 第 9 章

在本章中，你将了解如何使用新 Navigation Framework 的功能，为用户的健身日记提供面向公众的版本。在用户完成所有节食和锻炼的艰苦工作后，他们可能希望与家人或网站上的其他用户分享自己的成功故事。现在，万一他们还没有自己的博客或社交网络页面，你将直接在 FitnessTrackerPlus 上为他们创建一个可供使用的页面。通过使用 Navigation Framework，你将能够为每个用户提供他们自己的唯一 URL，以便与他人分享，该 URL 将指向一个公共日记页面，其中包含用户的饮食、锻炼和测量日志条目。最后，为了为访问者提供向用户留下反馈的途径，你还将构建一个允许基于 HTML 的评论的评论系统。不错——就是在 Silverlight 应用程序中嵌入 HTML 内容。最棒的是，这并没有你想象的那么困难。

## 第 10 章

第 10 章将介绍如何将社交网络融入 FitnessTrackerPlus。毫无疑问，社交网络已成为任何成功网站的主要组成部分，仅仅因为你将在 Silverlight 中开发，并不意味着你也不能跟上这股潮流。在本章中，我将逐步向你展示如何创建公共日记页面的一个版本，形式为 Silverlight MySpace 应用程序。该应用程序将可供任何拥有 MySpace 页面的 FitnessTrackerPlus 用户使用。得益于 MySpace 现在对 Silverlight 的官方支持，你将看到使用新的 MySpace OpenSocial API 及其 Silverlight 扩展创建 Silverlight 应用程序是多么容易。

## 第 11 章

在第 11 章中，你将了解一些可用于为 FitnessTrackerPlus 应用程序创收的可能技术。无论你是将 FitnessTrackerPlus 部署到共享托管提供商，还是决定设置自己的专用服务器来托管网站，都肯定会产生相关成本。当然，为网站创收并获利也绝非坏事。在本章中，我将向你展示如何将按点击付费（Pay-Per-Click）广告直接集成到 Silverlight 应用程序中。如果你决定不想让用户接触任何形式的广告，但仍希望赚取一些资金以抵消托管成本，我还将向你展示如何使用 PayPal 开发者 API 的订阅（Subscriptions）功能，对网站访问收取定期月费。

## 第 12 章

在第 12 章中，我将介绍如何执行应用程序的最终构建步骤，并逐步向你展示如何将网站部署到 Discount ASP.NET 的实时共享托管提供商。你将看到 Discount ASP.NET 提供了几种独特的工具，使基于 Silverlight 的网站部署变得简单且无痛。这些工具包括用于管理 IIS、SQL Server 等的实用程序。

## 开始使用

在进入下一章关于应用程序架构的内容之前，我想先让你着手该项目。Silverlight 4 开发可以使用 Visual Studio 的完整版本，也可以使用可免费下载的 Express 版本，下载地址为 http://www.microsoft.com/Express。在本书中，我将使用 Visual Studio 2010 专业版，以及免费的 SQL Server 2008 Express 带高级服务版本。下载免费版 SQL Server Express 时，请选择高级服务选项，该选项包含 SQL Server Management Studio 工具，你将在本书中使用该工具来修改应用程序数据库。

设置好开发环境后，你需要下载几个 Silverlight 开发所需的安装包。所有必需的包均可在 http://silverlight.net 上下载。该网站被视为开发者获取 Silverlight 编程信息的主要来源，包含非常有用的入门教程，以及网络广播和在线论坛。进入网站后，你将看到以下下载内容：

- Silverlight 4 Tools for Visual Studio 2010
- Microsoft Expression Blend 3 试用版
- Silverlight Toolkit
- WCF RIA Services

下载 Expression Blend 试用版被视为可选，我将为书中呈现的任何用户界面代码提供原始 XAML。Visual Studio 2010 现在包含对 XAML 页面的完整设计器支持，Expression 工具为设计师提供了一些专门面向网站设计师的高级工具。作为开发者，我发现 Visual Studio 2010 中改进的工具对于开发 XAML 页面已经足够，因此本书不会介绍 Blend 工具。

下载所有必需软件后，你应首先安装 Silverlight 4 Tools for Visual Studio 2010。此工具包部分的安装过程可能相当漫长，因此等待时可以随意煮杯咖啡。下载完成后，你将需要安装 WCF RIA Services；此安装速度快得多，所以不要离开。最后，你将安装 Silverlight Toolkit，这同样不是一个漫长的安装过程。如果你决定下载 Blend，可以随时在此处安装，并随附脱机帮助文件。

此时，你应该已准备好所需的一切，是时候启动 Visual Studio 并创建新项目了。本书中的代码将使用 C# 编写，因此我将使用 C# 项目模板，但如果你更喜欢 VB.NET，也可以随意使用该语言，因为跟随 C# 代码并将其转换为相应的 VB.NET 代码并不太困难。打开 Visual Studio 后，你将想要创建一个新的 Silverlight 项目。具体来说，你要使用新的 Silverlight Navigation Application 模板，如图 1-1 所示。

单击 OK 后，将出现图 1-2 所示的对话框，其中包含一些其他项目选项。在此对话框中，系统要求你为将与 Silverlight 应用程序关联的 ASP.NET Web 项目提供名称。你可以直接保留默认名称 FitnessTrackerPlus.Web。Web 项目类型选项应保持设置为 ASP.NET Web Application Project，Silverlight 版本选项应保持为 4。最后，在继续之前，请务必选择 Enable WCF RIA Services 选项。

![](img/48bd489c833bd759ce4dd6ba5f9656fe_35_0.png)

图 1-1

Navigation Application 项目模板将创建两个新项目，一个是用于托管名为 FitnessTrackerPlus.Web 的 Silverlight 应用程序的 ASP.NET 网站，另一个是名为 FitnessTrackerPlus 的 Silverlight 应用程序项目本身。在 Silverlight 项目中，你会注意到除了 App.xaml 和 MainPage.xaml 之外，还生成了一个名为 Views 的新文件夹。在 Views 文件夹中，你会看到三个名为 About.xaml、ErrorWin.xaml 和 Home.xaml 的新页面。你将用自己的页面替换这些页面，但从生成的示例站点可以看出，与早期版本的 Silverlight 不同，在 Navigation Framework 的帮助下，你终于可以从 XAML 页面实现真正的页面导航。此时，你可以通过编译和运行应用程序来查看浏览器按钮支持。图 1-3 显示了新生成的站点在浏览器中运行。

![](img/48bd489c833bd759ce4dd6ba5f9656fe_36_0.png)

图 1-2

![](img/48bd489c833bd759ce4dd6ba5f9656fe_36_1.png)

图 1-3





你应该注意，使用浏览器的“后退”和“前进”按钮可以让你在 XAML 页面之间导航。为这些页面生成的 URL 支持深度链接，并允许用户将页面加入书签，稍后返回到他们正在查看的精确 XAML 页面。导航框架可能是此版本 Silverlight 中包含的最大和最重要的增强功能之一，它将允许你实现 FitnessTrackerPlus 的一些最重要功能。

使用导航框架实现所需的代码非常少。大部分工作由框架处理，要使用它，你只需使用新的 System.Windows.Controls.Navigation.Frame 类。在 MainPage.xaml 文件中的以下代码中，Frame 控件的 Source 属性设置为名为 /Home 的相对 URI。/Home 由嵌入的 UriMapper 对象转换为完整的 /Views/Home.xaml 路径，该对象将在后面介绍。目前，只需知道将 Source 属性设置为有效的 .xaml 文件即可加载 Frame。

```xml
<navigation:Frame x:Name="ContentFrame" Style="{StaticResource ContentFrameStyle}"
Source="/Home" Navigated="ContentFrame_Navigated"
NavigationFailed="ContentFrame_NavigationFailed">
<navigation:Frame.UriMapper>
<uriMapper:UriMapper>
<uriMapper:UriMapping Uri="" MappedUri="/Views/Home.xaml"/>
<uriMapper:UriMapping Uri="{pageName}"
MappedUri="/Views/{pageName}.xaml" />
</uriMapper:UriMapper>
</navigation:Frame.UriMapper>
</navigation:Frame>
```

实际导航是通过将 HyperlinkButton 控件的 NavigateUri 属性设置为所需的目标页面来实现的。在以下代码中，通过将 NavigateUri 属性分别设置为 /Home 和 /About，使项目、主页和关于页面可访问。

```xml
<Border x:Name="LinksBorder" Style="{StaticResource LinksBorderStyle}">
<StackPanel x:Name="LinksStackPanel" Style="{StaticResource LinksStackPanelStyle}">
<HyperlinkButton x:Name="Link1" Style="{StaticResource LinkStyle}"
NavigateUri="/Home" TargetName="ContentFrame" Content="/home"/>
<Rectangle x:Name="Divider1" Style="{StaticResource DividerStyle}"/>
<HyperlinkButton x:Name="Link2" Style="{StaticResource LinkStyle}"
NavigateUri="/About" TargetName="ContentFrame" Content="about"/>
</StackPanel>
</Border>
```

随着你深入 FitnessTrackerPlus 应用程序，我将更详细地介绍导航系统及其所有优势，包括新的 URI 映射功能。在进入下一章之前，你可以随意启动默认网站，看看页面过渡是多么流畅，以及如何使用浏览器在页面之间前后移动而无需任何额外代码，这一切都要归功于新的 Silverlight 导航框架。

## 摘要

在本章中，你了解了 FitnessTrackerPlus 创建背后的一些历史，更重要的是，你将如何利用 Silverlight 4 的最新和最强大的功能来构建一个丰富的业务线风格应用程序。我简要概述了你将使用的新功能，包括导航框架、数据控件、Silverlight 工具包等。在设计部分，我介绍了网站必须满足的完整功能需求列表，并在解决方案部分为你提供了即将到来的章节的概述。

你现在也应该已下载并安装好 Silverlight 开发所需的所有软件，并熟悉 Visual Studio 项目模板创建的默认导航项目。你基本上已准备好一切，可以真正开始这个项目。虽然本书讨论的是创建一个在线健身追踪网站，但我坚信本站点使用的技术可以应用于各种业务线 Web 应用程序。在本书结束时，你将创建一个功能丰富的 Silverlight Web 应用程序，它拥有丰富的数据录入系统、社交网络功能和社区功能，甚至能够通过广告和高级会员订阅产生潜在收入。甚至有可能，在开发和使用此应用程序后，你可能会重新考虑在下一次通宵编码时点那份大披萨。

## 准备迎接人气

### 提供可扩展架构

在 Visual Studio 中完成初始项目结构的创建后，你现在可以查看网站的一些设计方面，具体来说，就是如何使用 Silverlight 4 支持 N 层应用程序开发。Silverlight 的许多新增功能现在使这些多层应用程序的开发比以前的版本容易得多。本章将介绍其中许多新技术，以便你熟悉它们，并在本书中继续前进、实现新功能时准备好使用它们。这些技术包括新的 WCF RIA Services 平台、LINQ to SQL、Entity Framework 以及带有高级服务的 SQL Server Express 2008。

除了回顾 Silverlight 4 的新功能外，我还将介绍如何将应用程序分离为多个功能层以支持 N 层开发。虽然每个网站都从小规模开始，但你永远不知道互联网上会发生什么。通过支持这种代码结构，你可以避免对涌入的新用户措手不及，而是做好充分准备，处理随着网站越来越受欢迎而最终到来的数百万用户。

## 问题

在创建 FitnessTrackerPlus 应用程序时，请记住，虽然起初你很可能是唯一的网站用户，但总有一天，万一运气好，你会有其他用户。构建单用户应用程序时所做的架构决策，与为可能拥有数百万并发用户的全功能互联网应用程序所必须做的决策截然不同。在使网站可供其他用户使用时，需要解决几个不同的问题和挑战。首先，你永远无法真正知道有多少人会觉得该网站有用。数百万人在线上，同样多的人目前正在进行某种形式的饮食和锻炼计划。如果为 FitnessTrackerPlus 设计可扩展架构，即使几千名用户访问该网站，也可能使其瘫痪。必须确保，尽管你正在创建 Silverlight 应用程序而不是传统的 ASP.NET 网站，但你仍然遵循 N 层开发的最佳实践，以便随着用户数量的增长，网站可以正确扩展。你选择的技术需要支持逻辑层和物理层的分离。

在设计 FitnessTrackerPlus 应用程序的各个层时，你必须抵制过早停止设计过程并直接开始编码的冲动。在进行用户界面设计时，这一点尤其关键。在设计用户界面时，最好尝试列出应用程序所需的各个屏幕。你不一定要把每个细节都想清楚，但最好花些时间现在弄清楚需要哪些屏幕，以及它们应该如何相互交互。正如你在自己的开发旅程中可能已经发现的那样，在开始编码之前，对用户界面和应用程序流程的更改可以相当容易地进行。如果你尝试在编码时即时设计这些屏幕，你很容易发现自己处于这样的境地：你正在开发的屏幕与其他屏幕的交互方式不符合你的预期。由于你将负责此应用程序的设计、实现、测试、部署和支持，你希望确保在开发周期早期采取这些重要的设计步骤。一项又一项的研究证实，在设计阶段多花一点时间不仅减少了缺陷的数量，还减少了编码阶段所需的总工作量。

最后，你必须考虑当用户访问网站主页但未安装 Silverlight 插件时会发生什么。尽管 Silverlight 已在全球数百万台计算机上下载和安装，但你必须假设，最终会有人来到你的网站，他们可能根本不知道 Silverlight 是什么、它有什么作用，或者安装它是否安全。大多数用户对安装 Flash 等浏览器插件有一定了解，并且可能对此感到很自在，但对于 Silverlight，他们可能会有些顾虑。你需要向用户保证，安装 Silverlight 不仅容易而且安全，并且你需要有一种机制，允许用户在不安装插件的情况下查看你的主页。

## 设计

本章的“设计”部分分解了前一节中概述的每个问题。你将看到创建可扩展多层 Silverlight 应用程序的各种方法，以及 Silverlight 4 中可用的几项新增功能的介绍，这些功能使 N 层 Silverlight 开发比以前的版本容易得多。在设计 FitnessTrackerPlus 的过程中，你需要对一些重要技术建立扎实的理解，以便做出明智的设计决策。在过去几年中，为物理层和逻辑层开发引入了许多不同的技术。以下列表显示了物理设计和逻辑设计所需的层。逻辑层设计还包括一些流行的 Microsoft 技术列表，你可以在决定 FitnessTrackerPlus 的实施策略时从中选择。

- 物理 N 层设计
  - 表示层
  - 业务逻辑层
  - 数据层





- 逻辑 N 层设计
  - 表示层
    - Silverlight 控件
    - Silverlight 工具包
  - 业务逻辑层
    - ASMX Web 服务
    - WCF
    - WCF RIA 服务
  - 数据访问层
    - ADO.NET, Entity Framework
    - LINQ to SQL
    - ADO.NET 数据服务
  - 数据存储层
    - SQL Server
    - Oracle
    - MySQL
    - DB2

## 物理 N 层设计

物理架构通常由多个不同的硬件层组成。这最常被称为 N 层服务器架构。N 层架构通常至少包含数据、逻辑和表示层——尽管根据要求可能会有比这三个更多的层。每个层都由其自身的硬件表示。数据层将由数据库服务器组成，其唯一职责是数据存储。驻留在业务逻辑层的服务器负责托管执行业务逻辑和数据访问的组件。最后，表示层负责数据的图形显示，并为用户提供输入和操作数据的手段。

决定是否采用 N 层硬件解决方案，很大程度上取决于您预计网站将吸引的流量量。起初，您很可能会发现将业务逻辑和数据库托管在同一物理层上就足够了。然而，随着网站越来越受欢迎，您很可能会发现将这些层的工作卸载到单独的隔离硬件层中是非常有益的。许多 Web 托管公司已经为您完成了部分工作。部署解决方案时，您通常会发现业务逻辑或 ASP.NET/Silverlight 应用程序代码驻留在一台服务器上，而数据库表和数据将存储在单独的物理服务器上。在大多数情况下，您会发现这些不同的硬件层由托管提供商设置，无论您是在共享托管环境中还是拥有自己的专用服务器。

## 负载均衡

如果您运气好或营销非常出色，您甚至可能发现需要将网站从托管提供商的服务器迁移到您自己的专用服务器场。此时，您可以真正开始享受稳健 N 层硬件设计带来的好处。如果您正确设计了物理层，则应该能够借助负载均衡来处理额外的负载。在服务器场中使用负载均衡解决方案可以帮助您管理网站用户增长时可能出现的性能瓶颈。通过负载均衡，您可能可以向整体解决方案添加更多硬件，以帮助处理额外负载并提高性能。几乎所有大型网站都实施某种形式的负载均衡策略。

## 云计算

您需要了解的另一个相对较新的考虑因素是云计算。尽管仍处于早期阶段，云计算开始在几个主要网站上获得接受。目前，该领域有几家主要参与者，包括 Amazon、Microsoft 和 Google，它们为您提供专用托管提供商的优势，但成本大幅降低。该领域的第一家参与者是 Amazon，凭借其 S3 存储服务，该服务提供了可扩展的存储，您的应用程序可以通过简单的 Web 服务使用。Amazon 随后通过 EC2 在其云中进入了全面的网站托管。

Google 也通过其 Google App Engine 平台提供类似的托管服务。用于云托管的最新产品是 Microsoft 称为 Azure 的解决方案。Microsoft 最近刚刚发布了其新云计算解决方案和托管套餐的详细信息，以及通过此新 Azure 平台提供具有竞争力价格的 SQL Server 支持的公告。

> 有关如何从新 Azure 平台受益的更多信息，请参阅《使用 Microsoft Azure Services Platform 进行云计算》，Wiley，2009。

## 逻辑 N 层设计

除了在物理硬件级别应用 N 层架构外，您还必须考虑分离逻辑级别执行的工作。N 层设计的逻辑级别围绕正在创建的实际实现代码展开。与传统 ASP.NET 应用程序一样，将 Silverlight 应用程序实现分离为不同的可管理代码层对您最有利。这样做，您会发现长期维护代码要容易得多。除了易于维护之外，将代码分离为多个层可确保您遵守原始可扩展性要求。

为了有效地使用 N 层硬件架构，您需要确保表示层、业务逻辑和数据已实现在可以托管在各自硬件层中的独立模块中。尽管在许多情况下，N 层实现仅涉及表示层、业务逻辑层和数据库层，但有时您会看到添加了一个额外的层，该层仅负责从数据库层进行数据访问。通常，此层托管在与业务逻辑层相同的物理机器上。数据访问层可以提供另一层分离，有助于确保您的数据存储选择可以更改而不影响现有的业务逻辑或表示层代码。图 2-1 显示了 ASP.NET/Silverlight Web 应用程序的典型逻辑 N 层设计，以及每个相应层可用的技术选择。

![](img/48bd489c833bd759ce4dd6ba5f9656fe_44_0.png)

## 表示层

表示层代表 FitnessTrackerPlus 的用户界面。此代码层包括 Silverlight 项目及其父级 ASP.NET 网站项目。该站点将使用标准 Silverlight 用户界面控件以及添加到最新版运行时的一些新业务控件。您还需要使用 Silverlight 工具包中的控件来提供额外功能，包括网站的主题支持。表 2-1 让您快速了解将用于创建 FitnessTrackerPlus 用户界面的一些 Silverlight 用户界面控件。

| SILVERLIGHT 4 | | SILVERLIGHT TOOLKIT |
|---|---|---|
| Border | Image | Accordion |
| Button | ListBox | AutoCompleteBox |
| Calendar | PasswordBox | Charting |
| Canvas | ProgressBar | DockPanel |
| CheckBox | ScrollViewer | ImplicitStyleManager |
| ComboBox | Slider | Themes |
| DataForm | StackPanel | TimePicker |
| DataGrid | TabControl | TimeUpDown |
| DataPager | TextBlock | WrapPanel |
| DatePicker | TextBox | |
| Grid | ToolTip | |
| HyperlinkButton | | |

## Silverlight 4 数据控件

Silverlight 4 添加了几个新控件，可帮助向用户呈现数据，您将在 FitnessTrackerPlus 应用程序中使用其中许多控件。这些控件如下：

- DataGrid：提供基于表格的数据呈现。DataGrid 中提供多种列类型，包括 TextBox、CheckBox 和 Template。模板类型列为您提供创建自定义列类型的功能。样式支持包括自定义行背景、显示/隐藏网格线、显示/隐藏标题等功能。最重要的是，它为数据绑定提供了易于使用的编程接口。您将在食物和运动日志页面中采用许多 DataGrid 功能。

- DataForm：基于与窗体关联的自定义对象创建丰富的数据输入窗体。DataForm 将创建执行对象数据输入所需的所有标签和控件，使用任何公开的公共属性。

- DataPager：当您需要在 DataGrid 中呈现大量数据时，新的 DataPager 控件将限制任何给定时间显示的数据量。此控件与 DataGrid 配合使用，以提供基本的分页功能。

## 使用 DataGrid 呈现数据

DataGrid 是 Silverlight 中一个功能强大的控件。它为您提供了一种非常灵活的方式，以带有行和列的表格结构向用户呈现数据。它具有丰富的数据绑定支持，并在数据绑定的各个阶段提供了几个您可以挂钩的事件。要开始使用 DataGrid，您需要添加对 System.Windows.Controls.Data 的引用。创建引用后，您还需要将命名空间添加到 XAML 中，如以下代码所示：

![](img/48bd489c833bd759ce4dd6ba5f9656fe_45_0.png)

```
<UserControl x:Class="SilverlightControlsSamples.MainPage"
xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
xmlns:data="clr-namespace:System.Windows.Controls;assembly=System.Windows.Controls.Data">
<Grid x:Name="LayoutRoot" Background="White">
</Grid>
</UserControl>
```

代码片段 MainPage.xaml 位于 DataGridExample 项目中。

添加所需的命名空间声明后，您可以将 DataGrid 简单地添加到 Silverlight 页面中。以下代码显示了绑定到 Food 对象集合的 DataGrid。DataGrid 同时使用内置的 DataGridTextColumn 以及通过 DataGridTemplateColumn 定义的自定义 HyperlinkButton 列：

![](img/48bd489c833bd759ce4dd6ba5f9656fe_45_1.png)

```
<data:DataGrid x:Name="CustomFoodsGrid" AutoGenerateColumns="False">
<data:DataGrid.Columns>
<data:DataGridTextColumn Header="Food ID" Binding="{Binding Path=ID}" />
<data:DataGridTemplateColumn Header="Food Name">
<data:DataGridTemplateColumn.CellTemplate>
```





```
<DataTemplate>
    <HyperlinkButton Content="{Binding Path=Name}"
    HorizontalAlignment="Center" VerticalAlignment="Center"
    Foreground="#FF0000FF" />
    </DataTemplate>
    </data:DataGridTemplateColumn.CellTemplate>
    </data:DataGridTemplateColumn>
    </data:DataGrid.Columns>
    </data:DataGrid>
```

代码片段 MainPage.xaml 位于 DataGridExample 项目中。

填充 DataGrid 控件很简单，只需一行代码。只需将 ItemsSource 属性设置为对象集合。在以下代码中，CustomFoodsGrid 的 ItemsSource 属性绑定到 Food 对象集合。

![](img/48bd489c833bd759ce4dd6ba5f9656fe_46_0.png)

```
public class Food
{
    public int ID { get; set; }
    public string Name { get; set; }

    public Food(int id, string name)
    {
        this.ID = id;
        this.Name = name;
    }
}

public MainPage()
{
    InitializeComponent();

    CustomFoodsGrid.ItemsSource = new List<Food>
    {
        new Food(1, "Bagel With Cream Cheese"),
        new Food(2, "Deli Sandwich"),
        new Food(3, "Cheeseburger"),
        new Food(4, "Root Beer"),
        new Food(5, "Chocolate Ice Cream")
    };
}
```

代码片段 MainPage.xaml.cs 位于 DataGridExample 项目中。

数据绑定发生后，DataGrid 会负责以表格格式显示食物数据，并带有漂亮的默认样式。图 2-2 显示了 DataGrid 显示数据，其中 FoodName 列由自定义 DataGridTemplateColumn 声明中声明的 HyperlinkButton 控件表示。

![](img/48bd489c833bd759ce4dd6ba5f9656fe_47_0.png)

图 2-2

## 使用 DataForm 进行丰富的数据录入

既然你已经了解在 DataGrid 中显示数据是多么容易，让我们来看看新的 DataForm 控件如何为用户提供一种呈现丰富数据录入表单的绝佳方式。与 DataGrid 一样，要使用 DataForm，你需要向项目添加新的引用。DataForm 是新 Silverlight Toolkit 的一部分，因此你需要添加对 System.Windows.Controls.Data.DataForm.Toolkit 的引用。再次提醒，在将控件添加到页面之前，不要忘记将命名空间添加到 XAML 中。清单 2-1 显示了向页面添加 DataForm 控件所需的 XAML 代码。

## 清单 2-1: MainPage.xaml（位于 DataFormExample 项目中）

```
<UserControl x:Class="DataFormExample.MainPage"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    xmlns:d="http://schemas.microsoft.com/expression/blend/2008"
    xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
    xmlns:dataForm="clr-namespace:System.Windows.Controls;
    assembly=System.Windows.Controls.Data.DataForm.Toolkit">
    <Grid x:Name="LayoutRoot" Background="White">
        <dataForm:DataForm x:Name="CustomFoodDataForm" />
    </Grid>
</UserControl>
```

使用 DataForm 就像将业务对象分配给 DataForm 的 CurrentItem 属性一样简单。DataForm 会通过查看业务对象中的任何公共属性来完成大部分工作。默认情况下，所有公共属性都会添加到显示的表单中。再次说明，这只需一行代码即可完成。例如，要创建一个允许用户修改特定食物属性的 DataForm，你可以简单地添加以下代码行：

```
CustomFoodDataForm.CurrentItem = new Food(1, "Cheeseburger");
```

如果 Food 类带有公共设置方法的 FoodName 属性，将显示类似图 2-3 中所示的 DataForm，允许用户更新 FoodName。这一切只需一行代码——最重要的是——无需像以前版本的 Silverlight 中那样，手动使用 Grid、TextBlock 和 TextBox 控件创建数据录入表单。

![](img/48bd489c833bd759ce4dd6ba5f9656fe_48_0.png)

图 2-3

> 虽然这是使用 DataForm 的一个非常简单的示例，但我将在食物、锻炼和测量日志章节中提供对该控件更广泛的回顾。在这些章节中，你将使用新的 DataForm 控件，让用户不仅可以修改这些日志中的条目，还可以创建自定义食物、锻炼和测量值。

## 使用 DataPager 提供分页

Silverlight 的另一个绝佳新增功能是 DataPager 控件。该控件简化了对在 DataGrid 中显示的大型结果集进行分页的操作。与 DataForm 类似，DataPager 控件位于 System.Windows.Controls.Data 程序集中。只需确保像之前一样，既向项目添加引用，也向 XAML 添加命名空间。负责设置分页机制的属性是 Source 属性。该属性接受包含 Path 和 ElementName 特性的绑定表达式。Path 需要设置为包含要分页数据的控件的属性，在大多数情况下，这将是 DataGrid 控件的 ItemsSource 属性。ElementName 特性设置为 Path 特性中先前指定的数据源的所有者。同样，在大多数情况下，这将是 DataGrid 控件本身。你还可以指定 PageSize 属性，它限制控件在任何给定时间显示的行数。清单 2-2 在之前示例的基础上，通过向 XAML 添加 DataPager 声明来连接先前声明的 CustomFoodsGrid：

![](img/48bd489c833bd759ce4dd6ba5f9656fe_49_0.png)

## 清单 2-2: MainPage.xaml（位于 DataPagerExample 项目中）

```
<UserControl x:Class="DataPagerExample.MainPage"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    xmlns:d="http://schemas.microsoft.com/expression/blend/2008"
    xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
    mc:Ignorable="d"
    xmlns:my="clr-namespace:CustomControls;assembly=CustomControls.Data">
    <Grid x:Name="LayoutRoot" Background="White">
        <data:DataGrid x:Name="CustomFoodsGrid" />
        <data:DataPager x:Name="CustomFoodsDataPager" Source="{Binding
ElementName=CustomFoodsGrid, Path=ItemsSource}" PageSize="10" />
    </Grid>
</UserControl>
```

需要注意的是，尽管在之前的示例中，你只是将泛型 List<Food> 集合绑定到 DataGrid 来呈现数据，但 DataPager 要求数据存储在实现新 IPagedCollectionView 接口的对象中。如果你更新之前的示例以反映此更改，并向 List 中添加足够的 Food 对象以创建分页场景，你将拥有清单 2-3 中显示的以下代码：

![](img/48bd489c833bd759ce4dd6ba5f9656fe_49_1.png)

## 清单 2-3: MainPage.xaml.cs（位于 DataPagerExample 项目中）

```
using System;
using System.Collections.Generic;
using System.Windows.Controls;
using System.Windows.Data;
namespace DataPagerExample
{
    public partial class MainPage : UserControl
    {
        public MainPage()
        {
            InitializeComponent();

            List<Food> foods = new List<Food>();

            for (int index = 0; index < 100; index++)
                foods.Add(new Food(index, String.Format("Custom Food {0}", index));

            CustomFoodsGrid.ItemsSource = new PagedCollectionView(foods);
        }

        public class Food
        {
            public int ID { get; set; }
            public string Name { get; set; }

            public Food(int id, string name)
            {
                this.ID = id;
                this.Name = name;
            }
        }
    }
}
```

如你所见，你只需创建一个大型 Food 对象列表，并将 `List<Food>` 分配给新的 `PagedCollectionView`。`PagedCollectionView` 包含用于 `IEnumerable` 的构造函数，因此你仍然可以使用泛型 `List<T>` 或任何其他实现此接口的集合对象。此时运行此示例将为你提供一个 `DataGrid`，它一次只显示 10 行，并包含非常用户友好的分页控件。图 2-4 显示了 `DataPager` 在仅使用默认分页设置和样式时的运行情况。

![](img/48bd489c833bd759ce4dd6ba5f9656fe_50_0.png)

图 2-4



在这个简单的示例中，分页是在客户端进行的，因此所有100条记录都存储在内存中。如您在后面章节中将看到的，当您将DataPager与新的WCF RIA Services Framework结合使用时，您将拥有一个非常高效的服务器端分页机制，它在客户端上占用空间很小，为用户提供非常流畅的分页体验。

DataPager不仅限于DataGrid控件。您还可以将Source属性设置为指向另一种Silverlight控件（例如ListBox），使用类似于以下的XAML代码：

```
<ListBox x:Name="CustomFoodsList" DisplayMemberPath="Name" />
<data_form:DataPager x:Name="CustomFoodsDataPager" Source="{Binding ElementName=CustomFoodsList, Path=ItemsSource}" PageSize="10"/>
```

代码片段 MainPage.xaml 位于 DataPagerListBoxExample 项目中。

图2-5演示了DataPager的工作方式与前面示例相同，尽管您不再将控件附加到DataGrid上。

![](img/48bd489c833bd759ce4dd6ba5f9656fe_51_0.png)

图2-5

## 元素到元素绑定

使用Silverlight 4时，您可能会注意到ElementName现在是其他控件绑定表达式中的有效属性，而不仅仅是DataPager。ElementName属性是Silverlight 4中一项名为“元素到元素绑定”的新功能的一部分。这允许任何Silverlight控件绑定到另一个Silverlight控件的属性。此功能可用于在您的网站上提供一些有趣的可能性，并且它为DataPager提供了从各种源控件分页数据的能力。清单2-4显示了一个简单示例，演示如何通过绑定到滑块控件的当前值来调整Image控件的大小。请注意，在图2-6中，书籍图像是滑块的默认值或100；图2-7显示图像大小随滑块控件值的调整而增加。所有这些都无需在代码隐藏中进行任何操作。现在这是一个相当简单的示例，但当您将此功能与DataPager和DataGrid控件结合使用时，该功能显然非常强大。

清单2-4: MainPage.xaml (位于 ElementToElementExample 项目中)

```
<UserControl x:Class="ElementToElementExample.MainPage"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    xmlns:d="http://schemas.microsoft.com/expression/blend/2008"
    xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
    mc:Ignorable="d"
    d:DesignHeight="300" d:DesignWidth="400">
    <Grid x:Name="LayoutRoot" Background="White">
        <StackPanel>
            <Image x:Name="WroxImage" Source="Images/Wrox.jpg"
            Height="{Binding ElementName=AdjustSize, Path=Value}"
            Width="{Binding ElementName=AdjustSize, Path=Value}" />
            <Slider x:Name="AdjustSize" Maximum="1000" Minimum="0"
            Value="100" />
        </StackPanel>
    </Grid>
</UserControl>
```

![](img/48bd489c833bd759ce4dd6ba5f9656fe_52_0.png)

图2-6

![](img/48bd489c833bd759ce4dd6ba5f9656fe_53_0.png)

图2-7

## Silverlight 工具包

Silverlight 工具包大约在Silverlight 2首次发布到Web时推出。该工具包包含多个强大的用户界面控件，为开发人员提供了Silverlight 运行时中不可用的其他功能。为了保持Silverlight 运行时的下载大小较小，一些被省略的控件改为通过工具包提供。这样，运行时安装大小就不必增长，但希望使用这些控件的开发人员可以将库包含在其XAP文件中。该工具包是一个开源项目，可在 http://codeplex.com/silverlight 上获得。为了在提供控件早期版本以供反馈和确保控件被视为完成之间取得平衡，工具包的开发人员决定将所有控件分为四个独特的质量带。这些带分别称为Mature/SDK、Stable、Preview和Experimental。通过将各种控件放置在这些带中，开发人员可以就将哪些控件包含在其自身关键任务项目中做出明智的决策。尽管它是一个开源项目，但重要的是要注意，工具包的主要开发团队由Microsoft开发人员组成。您仍然可以自由地为项目做出贡献，Microsoft已提供了工具包的二进制和完整源代码版本。如您将看到的，此工具包将对FitnessTrackerPlus应用程序至关重要，您需要非常熟悉工具包中包含的大多数控件。

在开发FitnessTrackerPlus时，您将使用AutoCompleteBox、DockPanel、WrapPanel、Accordion、Charting、TimePicker、TimeUpDown以及为工具包生成的所有可用主题。当然，来自Infragistics、Telerik和ComponentArt等制造商的许多第三方工具包也很容易获得。这些第三方库中的许多提供类似控件，甚至是工具包中可用控件的更高级版本。在开发您自己的业务线解决方案时，您可能会发现第三方工具包是为用户界面添加丰富Silverlight控件的更好选择。对于FitnessTrackerPlus应用程序，Silverlight 工具包提供了一项其他工具包无法比拟的优势——价格。该工具包100%免费使用，如果您愿意，甚至可以修改。免费很难被击败，这就是为什么我在这本书中推荐使用该工具包。现在您已经了解了工具包的优势，是时候更详细地了解其最新功能之一——主题了。

## 为用户提供多个主题

当我刚开始编程时，我非常热衷于视频游戏编程。我购买了书架上关于使用C++和DirectX阅读视频游戏的每一本书。通过阅读这些书并理解3D图形的基础知识，我深信自己也能创建视频游戏。不幸的是，在所有兴奋之中，我只是忽略了视频游戏编程的一个方面，或者也许选择忽视它，因为当时它在业务线应用程序中并不那么重要。视频游戏开发的丑陋一面不是无法理解的API，甚至不是矩阵乘法和像素着色算法。那些事情我有机会实际学习，尽管可能需要花费相当多的时间。我低估了游戏开发的一个方面，即图形。我不是在谈论创造下一个光环；我是在谈论像吃豆人这样简单的东西。我根本无法绘制视频游戏美术。那时，我意识到一件重要的事情，这在未来多年创建用户界面（尤其是业务线应用程序）时都将适用。我不是设计师。我是开发人员，仅此而已。尽管有此事实，我并不怀念灰色枯燥的MFC和Visual Basic窗体开发成为常态并完全被客户接受的日子。我实际上喜欢用户界面在图形方面迈出了巨大的一步。这就是为什么我对添加到Silverlight 工具包的新预构建主题感到如此兴奋。不要误解我——专业设计师无可替代，您可能会发现您可以像任何专业设计师一样轻松地创建时尚的用户界面。然而，我认为新主题是创建外观不错的用户界面的好方法，而无需立即招募设计师的帮助，至少暂时不需要。

FitnessTrackerPlus应用程序的要求指出，用户应能够从多个可用主题中进行选择。该工具包提供11个主题供选择，因此您将使用这些主题作为用户界面样式的起点。如果您有艺术能力，可以随意修改这些主题，或者在开发应用程序时甚至添加一些新主题。为了满足主题要求，您将在健身仪表板页面上为用户提供从可用主题中选择的功能。成功登录后，用户即可使用此页面。您可以以多种不同的方式使用新主题。添加主题支持的最简单方法是在XAML中使用预构建主题标签之一来包装现有控件。这可以通过首先添加对Microsoft.Windows.Controls.Theming中主题 DLL 的引用来完成。使用工具包中包含的任何主题时都需要此 DLL。除了此引用外，您还需要添加对要使用的所有主题的引用。您将在FitnessTrackerPlus中向用户提供所有主题，因此您应该在项目中添加对以下所有主题的引用：

- Microsoft.Windows.Controls.Theming.BubbleCream
- Microsoft.Windows.Controls.Theming.BureauBlack





- Microsoft.Windows.Controls.Theming.BureauBlue
- Microsoft.Windows.Controls.Theming.ExpressionDark
- Microsoft.Windows.Controls.Theming.ExpressionLight
- Microsoft.Windows.Controls.Theming.RainierOrange
- Microsoft.Windows.Controls.Theming.RainierPurple
- Microsoft.Windows.Controls.Theming.ShinyBlue
- Microsoft.Windows.Controls.Theming.ShinyRed
- Microsoft.Windows.Controls.Theming.TwilightBlue
- Microsoft.Windows.Controls.Theming.WhistlerBlue

添加所有引用后，您可以通过添加适当的命名空间定义，并将一些可用的各种 Silverlight 控件包装在各种主题标记中，来查看各种主题的实际效果。清单 2-5 演示了一个简单示例，其中 ShinyRed、ShinyBlue、BureauBlack 和 BubbleCream 主题被应用于一些基本的 Silverlight 控件，例如 Slider、TextBox、Calendar 和 Button。

```
LISTING 2-5: MainPage.xaml (located in the BasicThemingExample project)
<UserControl x:Class="BasicThemingExample.MainPage"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    xmlns:controls="clr-namespace:System.Windows.Controls;assembly=System.Windows.Controls"
    xmlns:shiny_red="clr-namespace:System.Windows.Controls.Theming;assembly=System.Windows.Controls.Theming.ShinyRed"
    xmlns:shiny_blue="clr-namespace:System.Windows.Controls.Theming;assembly=System.Windows.Controls.Theming.ShinyBlue"
    xmlns:bubble_cream="clr-namespace:System.Windows.Controls.Theming;assembly=System.Windows.Controls.Theming.BubbleCream"
    xmlns:bureau_black="clr-namespace:System.Windows.Controls.Theming;assembly=System.Windows.Controls.Theming.BureauBlack">
<Grid x:Name="LayoutRoot">
    <Grid.ColumnDefinitions>
        <ColumnDefinition />
        <ColumnDefinition />
    </Grid.ColumnDefinitions>
    <Grid.RowDefinitions>
        <RowDefinition />
        <RowDefinition />
    </Grid.RowDefinitions>
    <ShinyBlue:ShinyBlueTheme Grid.Column="0" Grid.Row="0">
        <StackPanel>
            <Button Panel.Orientation="Horizontal">
                <Panel Content="Shiny Blue Button" />
                <TextBox Margin="10,0,0,0" Width="200" Text="Styled TextBox" />
            </StackPanel>
            <StackPanel Orientation="Horizontal">
                <TextBlock Text="Slider :" />
                <Slider Margin="10,0,0,0" Maximum="100" Minimum="0" Value="0" />
            </StackPanel>
            <controls:Calendar />
        </StackPanel>
    </ShinyBlue:ShinyBlueTheme>
    <shiny_red:ShinyRedTheme Grid.Column="1" Grid.Row="0">
        <StackPanel>
            <StackPanel Orientation="Horizontal">
                <Button Content="Shiny Red Button" />
                <TextBox Margin="10,0,0,0" Width="200" Text="Styled TextBox" />
            </StackPanel>
            <StackPanel Orientation="Horizontal">
                <TextBlock Text="Slider :" />
                <Slider Margin="10,0,0,0" Maximum="100" Minimum="0" Value="0" />
            </StackPanel>
            <controls:Calendar />
        </StackPanel>
    </shiny_red:ShinyRedTheme>
    <bubble_cream:BubbleCreamTheme Grid.Column="0" Grid.Row="1">
        <StackPanel>
            <StackPanel Orientation="Horizontal">
                <Button Content="Bubble Cream Button" />
                <TextBox Margin="10,0,0,0" Width="200" Text="Styled TextBox" />
            </StackPanel>
            <StackPanel Orientation="Horizontal">
                <TextBlock Text="Slider :" />
                <Slider Margin="10,0,0,0" Maximum="100" Minimum="0" Value="0" />
            </StackPanel>
            <controls:Calendar />
        </StackPanel>
    </bubble_cream:BubbleCreamTheme>
    <bureau_black:BureauBlackTheme Grid.Column="1" Grid.Row="2">
        <StackPanel>
            <StackPanel Orientation="Horizontal">
                <Button Content="Bureau Black Button" />
                <TextBox Margin="10,0,0,0" Width="200" Text="Styled TextBox" />
            </StackPanel>
            <StackPanel Orientation="Horizontal">
                <TextBlock Text="Slider :" />
                <Slider Margin="10,0,0,0" Maximum="100" Minimum="0" Value="0" />
            </StackPanel>
            <controls:Calendar />
        </StackPanel>
    </bureau_black:BureauBlackTheme>
</Grid>
</UserControl>
```

运行此示例后，您将看到图 2-8 所示的屏幕。

![](img/48bd489c833bd759ce4dd6ba5f9656fe_57_0.png)

虽然这是利用工具包中新主题的一种方法，但对于您在本书中将要构建的应用程序来说，这并不十分有用。您的用户需要能够在使用应用程序的任何时间切换主题。上述主题方法可以通过将 FitnessTrackerPlus 的所有控件包装在所选主题中来利用，但无法更改主题，因为它仅在 XAML 中声明。

## 隐式样式

Silverlight 4 的一项新增功能是隐式样式的概念。这个强大的新功能允许您创建单个样式并将其应用于某一类型的所有控件。例如，以下代码中将多个 Button 控件添加到 StackPanel 中，同时包含隐式样式声明和显式样式声明，后者仅影响其中一个 Button 控件。

```
LISTING 2-6: MainPage.xaml (located in the ImplicitStylingExample project)
<UserControl x:Class="ImplicitStylingExample.MainPage"
xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
xmlns:d="http://schemas.microsoft.com/expression/blend/2008"
xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006">
<Grid x:Name="LayoutRoot" Background="White">
<Grid.Resources>
<Style TargetType="Button">
<Setter Property="Background" Value="Green"/>
<Setter Property="Foreground" Value="Blue"/>
<Setter Property="FontWeight" Value="Bold"/>
<Setter Property="Width" Value="200" />
<Setter Property="Height" Value="60" />
<Setter Property="Margin" Value="10" />
</Style>
<Style x:Key="ExplicitButtonStyle" TargetType="Button">
<Setter Property="Background" Value="Blue"/>
<Setter Property="Foreground" Value="Red"/>
<Setter Property="Width" Value="300" />
<Setter Property="Height" Value="100" />
</Style>
</Grid.Resources>
<StackPanel>
<Button Content="Implicitly Styled" />
<Button Content="Implicitly Styled" />
<Button Content="Implicitly Styled" />
<Button Content="Explicitly Styled" Style="{StaticResource ExplicitButtonStyle}" />
</StackPanel>
</Grid>
</UserControl>
```

如您所见，已声明一个未定义键的 Style，它针对 Button 控件。借助新的隐式样式功能，Grid 控件中的所有按钮控件都将自动继承此样式，除非向 Button 控件添加显式样式声明。图 2-9 显示前三个 Button 控件都具有相同的 Width、Height、Margin、Background 和 Foreground 属性值，而唯一的显式样式 Button 控件则不同。

## 动态主题选择

Silverlight 4 中的新隐式样式功能对于让您快速简便地允许用户为应用程序动态选择总体主题至关重要。此前，您了解到，要使用工具包主题，必须在 XAML 中将所有应用程序控件包装在预定义的主题标记之一中。在工具包的最新版本中，所有这些主题都为所有控件设置了隐式样式；动态更改当前主题只需移除当前主题，添加用户选择的主题的新实例，并将主题的 Content 属性设置为应用程序的子控件即可。让我们看一个展示此功能的示例。

![](img/48bd489c833bd759ce4dd6ba5f9656fe_59_0.png)

图 2-9

首先，您应该创建一个新的 Silverlight 应用程序项目，并添加一个名为 Controls.xaml 的新 UserControl。清单 2-7 显示了此所需的 XAML 代码，如您所见，它只是添加了几个未设置 Style 属性的 Silverlight 控件。

```
LISTING 2-7: Controls.xaml (located in the DynamicStylingExample project)
<UserControl x:Class="DynamicStylingExample.Controls"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    xmlns:d="http://schemas.microsoft.com/expression/blend/2008"
    xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
    xmlns:data="clr-namespace:System.Windows.Controls;assembly=System.Windows.Controls.Data"
    xmlns:sdk="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    mc:Ignorable="d"
    d:DesignHeight="300" d:DesignWidth="400">
    <StackPanel x:Name="ControlsRoot">
        <StackPanel Orientation="Horizontal" Margin="0,10">
            <Button Content="Button Control" />
            <TextBox Margin="10,0,0,0" Width="200" />
        </StackPanel>
        <StackPanel Orientation="Horizontal" Margin="0,10">
            <Slider Margin="10,0,0,0" Maximum="100" Minimum="0"
            Value="0" />
        </StackPanel>
    </StackPanel>
</UserControl>
```



```
</StackPanel>
<data:DataGrid x:Name="CustomFoodsGrid" Margin="0,10" />
<controls:Calendar Margin="0,10" />
</StackPanel>
</UserControl>
```

现在，在 MainPage.xaml 文件中，你只需添加一个 ComboBox 控件，即可让用户选择主题。除此之外，清单 2-8 还添加了 Controls 类的一个实例，初始时未设置主题。

### 清单 2-8：MainPage.xaml（位于 DynamicStylingExample 项目中）

```
<UserControl x:Class="DynamicStylingExample.MainPage"
xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
xmlns:d="clr-namespace:DynamicStylingExample">
<Grid x:Name="LayoutRoot">
<StackPanel x:Name="MainPanel">
<ComboBox x:Name="ThemeList">
<ComboBox.ItemTemplate>
<DataTemplate>
<TextBlock Text="{Binding ThemeName}" />
</DataTemplate>
</ComboBox.ItemTemplate>
</ComboBox>
<dynamic:Controls x:Name="Controls" />
</StackPanel>
</UserControl>
```

在编写任何支持主题切换的代码之前，你首先需要添加对要支持的所有主题 DLL 文件的引用。完成此操作后，你可以开始使用可用主题列表填充 ComboBox。在早期版本的 Silverlight 中，你需要使用 ImplicitStyleManager 类来动态更改当前主题。由于 Silverlight 4 现在默认支持隐式样式，因此 ImplicitStyleManager 类已从 Silverlight 工具包中删除。

在代码隐藏文件中，你需要先使用一个表示要选择的主题的类来填充 ComboBox。你应该添加一个 ThemeSelector 类，该类包含两个属性：一个用于保存主题名称的字符串，以及一个用于保存要使用的主题对象实例的 ContentControl 属性。在代码隐藏文件中创建时，所有主题对象都将实例化为 ContentControl 对象。以下代码显示了使用的 ThemeSelector 类。

```
public class ThemeSelector
{
public string ThemeName { get; set; }
public ContentControl Theme { get; set; }
}
```

代码片段 MainPage.xaml.cs（位于 DynamicStylingExample 项目中）

定义好该类后，你需要添加一个新方法，使用所有可用主题填充 ComboBox 控件。在以下代码中，LoadThemeList 方法创建一个新的 List<ThemeSelector> 对象，并使用 System.Windows.Controls.Theming 对象作为 Theme 属性添加该类的新实例。此方法在 MainPage 类的构造函数中调用，因此在运行应用程序时，列表已填充并可供用户使用。

```
private void LoadThemeList()
{
    List<ThemeSelector> themes = new List<ThemeSelector>();

    themes.Add(new ThemeSelector { ThemeName = "BubbleCreme",
        Theme = new BubbleCremeTheme() });
    themes.Add(new ThemeSelector { ThemeName = "BureauBlack",
        Theme = new BureauBlackTheme() });
    themes.Add(new ThemeSelector { ThemeName = "BureauBlue",
        Theme = new BureauBlueTheme() });
    themes.Add(new ThemeSelector { ThemeName = "BureauDark",
        Theme = new BureauDarkTheme() });
    themes.Add(new ThemeSelector { ThemeName = "ExpressionDark",
        Theme = new ExpressionDarkTheme() });
    themes.Add(new ThemeSelector { ThemeName = "ExpressionLight",
        Theme = new ExpressionLightTheme() });
    themes.Add(new ThemeSelector { ThemeName = "RainierOrange",
        Theme = new RainierOrangeTheme() });
    themes.Add(new ThemeSelector { ThemeName = "RainierPurple",
        Theme = new RainierPurpleTheme() });
    themes.Add(new ThemeSelector { ThemeName = "ShinyBlue",
        Theme = new ShinyBlueTheme() });
    themes.Add(new ThemeSelector { ThemeName = "ShinyRed",
        Theme = new ShinyRedTheme() });
    themes.Add(new ThemeSelector { ThemeName = "TwilightBlue",
        Theme = new TwilightBlueTheme() });
    themes.Add(new ThemeSelector { ThemeName = "WhistlerBlue",
        Theme = new WhistlerBlueTheme() });

    ThemeList.ItemsSource = themes;
}
```

代码片段 MainPage.xaml.cs（位于 DynamicStylingExample 项目中）

填充 ComboBox 后，你只需处理 SelectionChangedEvent 并切换当前显示的主题即可。在以下代码中，从 ComboBox 选择中提取所选主题。接下来，将 Content 属性设置为 Controls 对象的新实例，该对象包含此应用程序中需要设置主题的所有 Silverlight 控件。最后，从可视化树中删除现有的 Controls 对象，并将新设置主题的 Controls 对象添加到其位置。每当用户选择新主题时，都会重复此过程。

```
private void ThemeSelectionChanged(object sender,
    SelectionChangedEventArgs e)
{
    ContentControl theme = (sender as ComboBox).SelectedItem as
        ThemeControl.Theme;
    theme.Content = new Controls();

    MainPanel.Children.RemoveAt(1);
    MainPanel.Children.Add(theme);
}
```

代码片段 MainPage.xaml.cs（位于 DynamicStylingExample 项目中）

如你所见，这其实没什么复杂的，只需创建所需主题对象的实例，将 Content 属性设置为需要显示的所有控件，最后将新设置主题的内容添加回可视化控件树中。图 2-10 显示了用户现在拥有的主题选择选项。

![](img/48bd489c833bd759ce4dd6ba5f9656fe_62_0.png)

图 2-10

## 数据访问层

构建 N 层 Silverlight 应用程序时，处理数据访问层有几种不同的方法。当然，你可以使用传统方法，创建基于 ADO.NET 数据库层的自定义业务对象。多年来，这一直是 ASP.NET 应用程序中数据访问层的标准方法之一。只要你使用基于 WCF 或 ASMX 的 Web 服务来传输业务对象，就可以继续很好地使用 ADO.NET 数据访问层。设计良好的层通常允许你轻松更改底层数据库，而无需对业务对象进行任何更改。加上对多个数据库供应商的支持，这使得 ADO.NET 成为数据访问层的一个强大平台。近年来，数据访问技术已从直接的 ADO.NET 编程转向对象关系映射工具（ORM）作为数据访问手段。.NET 编程中有无数 ORM 工具可用，要深入介绍其中任何一些都需要一整本书。不过，我将介绍两种专为轻松集成到 Silverlight 和 ASP.NET 应用程序开发中而优化的 Microsoft ORM 技术的基础知识。

### LINQ to SQL

Microsoft 初次涉足 ORM 领域便是 LINQ to SQL。这项技术提供了一个简单的拖放界面来创建数据访问层。使用 LINQ to SQL，你只需打开与数据库的连接，并将表拖放到设计表单上，即可创建具有内置 CRUD 操作支持的可扩展实体。要开始使用 LINQ to SQL，你需要向项目中添加一个新的 LINQ to SQL 类项，如图 2-11 所示。

![](img/48bd489c833bd759ce4dd6ba5f9656fe_63_0.png)

图 2-11

在本示例中，向项目添加了 Foods.dbml 文件。如果展开该文件，你将看到 Foods.dbml.Layout 文件和 Foods.designer.cs 文件。布局文件是用于拖放表定义的可视化表单。设计器文件包含生成的实体类，当你将表拖放到表单上时，这些类会自动构建。这些实体类被标记为 partial，因此扩展它们只需创建一个额外的类文件，并确保你的扩展类使用与实体相同的类名，且 partial 声明位于其前面。使用此类工具的强大之处在于，你不再需要为实体创建自定义业务对象以及 ADO.NET 管道代码来提供基本的 CRUD 操作。打开 .dbml 文件后，你应该打开 LINQtoSQLSample 项目 App_Data 文件夹中的 FitnessTrackerPlus.mdf 文件，并将 foods 表添加到表单中，如图 2-12 所示。

![](img/48bd489c833bd759ce4dd6ba5f9656fe_64_0.png)

图 2-12

如果你现在查看 ASP.NET 项目中的 Foods.designer.cs 文件，将看到已为拖放到表单上的 foods 表生成了实体类。

如果你检查 Foods.designer.cs 文件，将看到 LINQ to SQL 已创建了一个 partial 类，它作为食品类型的完整业务对象效果很好。表中的每个列都由一个属性表示，并实现了 INotifyPropertyChanged，这样当食品对象的这些属性更改时，DataGrid 等控件可以自动更新其当前值。如果表中有任何外键关系，它们将被标记为 Association 特性。此特性使你能够快速访问表示关联的完整对象，而无需创建单独的 SQL 查询。之前我讨论过 LINQ to SQL 生成的类是可扩展的。除了关联之外，还为你生成了多个可扩展性方法，你可以轻松地在自己的 partial 类实现中重载这些方法。以下代码显示了为 Foods.designer.cs 文件生成的可扩展性方法。





```
#region Extensibility Method Definitions
    partial void OnLoaded();
    partial void OnValidate(System.Data.Linq.ChangeAction action);
    partial void OnCreated();
    partial void OnIdChanging(int value);
    partial void OnIdChanged();
    partial void OnNameChanging(string value);
    partial void OnNameChanged();
    partial void OnCaloriesChanging(System.Nullable<double> value);
    partial void OnCaloriesChanged();
    partial void OnProteinChanging(System.Nullable<double> value);
    partial void OnProteinChanged();
    partial void OnCarbohydrateChanging(System.Nullable<double> value);
    partial void OnCarbohydrateChanged();
    partial void OnFatChanging(System.Nullable<double> value);
    partial void OnFatChanged();
#endregion
```

代码片段 Foods.designer.cs 位于 LINQtoSQLSample 项目中

通过重写 OnValidate 方法，您可以轻松地为生成的实体添加自定义验证逻辑。假设用户创建了一个需要添加到数据库的新食物。您希望确保对象上已输入食物名称。OnValidate 方法提供了一个 System.Data.Linq.ChangeAction 枚举，它将告诉您即将对对象执行什么操作。以下代码对此进行了说明：

```
partial void OnValidate(ChangeAction action)
{
    if (!ValidateFood(this))
        throw new ApplicationException("Validation failed for custom food");
}
```

在此示例中，将调用 ValidateFood 方法，如果验证失败，将抛出 ApplicationException，防止新食物被持久化到数据库。

为了访问这些实体类，您需要使用生成的 DataContext 对象。一旦创建此对象的实例，您就可以轻松使用 LINQ 查询来访问请求的数据。其妙处在于，DataContext 负责打开和关闭数据库连接，以及生成检索请求数据所需的所有必要 T-SQL 语句。这是将这些较新的 ORM 技术用作数据访问层时最重要的功能。您无需创建复杂的 SQL 查询，而是可以专注于以更面向对象的方式请求数据。例如，使用相对简单的 LINQ 查询，您可以轻松检索数据库中包含单词 "RICE" 的所有食物：

```
public List<food> SearchFoods()
{
    List<food> foods = new List<food>();
    using (FoodsDataContext context = new FoodsDataContext())
    {
        var result = (from f in context.foods
                      where f.name.ToUpper().Contains("RICE")
                      select f);

        foods = result.ToList<Food>();
    }
    return foods;
}
```

代码片段 FoodService.svc.cs 位于 LINQtoSQLSample 项目中

尝试在存储过程或嵌入式 T-SQL 中执行此操作将不那么简单，这取决于您对 T-SQL 语法的熟悉程度。但是，您很可能熟悉可用的 .NET 运行时方法，能够使用 IndexOf 等字符串方法来执行数据查询是 LINQ 的一项非常强大的功能。

在 LINQ to SQL 中更新数据与查询数据一样容易。只需几行代码，您就可以将业务对象的更改保存到数据库。您只需更新对象属性并调用 DataContext 的 SubmitChanges 方法，如下所示：

![](img/48bd489c833bd759ce4dd6ba5f9656fe_66_0.png)

```
public void UpdateFoods()
{
    using (FoodsDataContext context = new FoodsDataContext())
    {
        food firstFood = (from f in context.foods
                          where f.id == 1
                          select f).First<food>();

        firstFood.calories = 100;
        context.SubmitChanges();
    }
}
```

代码片段 FoodService.svc.cs 位于 LINQtoSQLSample 项目中

在断开连接的场景中，例如 Silverlight 客户端调用 Web 服务中的业务逻辑，前面的 SubmitChanges 调用将不起作用。DataContext 在断开连接的场景中不会自动处理更改跟踪。为了在 Silverlight 客户端中使其工作，您需要在提交更改之前添加对 DataContext 的 Attach 方法的调用。LINQ to SQL 支持乐观并发来执行数据库更新。在使用 LINQ to SQL 处理并发问题时，有几个选项需要考虑。如果数据库表中已有时间戳字段，LINQ to SQL 在处理并发问题时将使用它。在这种情况下，调用 Attach 方法时将传递 True 值，如果发生冲突，将抛出 ChangeConflictException。以下代码对此进行了演示：

```
public bool UpdateCustomFood(food customFood)
{
    bool result = false;

    using (DataLayerDataContext context = new DataLayerDataContext())
    {
        context.foods.Attach(customFood, true);
        try
        {
            context.SubmitChanges();
            result = true;
        }
        catch (ChangeConflictException e)
        {
            // Handle the change conflict here
        }
        return result;
    }
}
```

现在，如果没有可用的时间戳，您有几个选择。您可以同时传入新对象的副本和原始对象，也可以选择让 LINQ to SQL 完全忽略并发。以下是同一更新方法，它会将原始对象的副本连同更新后的版本一起发送回去：

```
public bool UpdateCustomFood(Food original, Food updated)
{
    bool result = false;
    using (DataLayerDataContext context = new DataLayerDataContext())
    {
        context.foods.Attach(original, false);
        original.name = updated.name;
        try
        {
            context.SubmitChanges();
            result = true;
        }
        catch (ChangeConflictException e)
        {
            // Handle the change conflict here
        }
        return result;
    }
}
```

在此示例中，Attach 方法的参数为 false，这告诉 LINQ to SQL 您正在附加原始未修改对象的副本。

如果您决定不想担心并发问题怎么办？在 FitnessTrackerPlus 应用程序中，并发确实不是问题，因为每个操作都是基于单个用户的。没有多个用户会修改同一条记录的情况。在这种情况下，最好让 LINQ to SQL 完全忽略并发问题。如果您查看 DBML 设计器中数据库表列的属性，您会看到一个名为 UpdateCheck 的属性。您可以选择表中的所有列并将此值设置为 Never。这将告诉 LINQ to SQL 忽略所有并发检查。虽然您可以这样做，但对于 FitnessTrackerPlus 来说，大多数业务线应用程序都必须处理并发问题，因此在您自己的解决方案中，您很可能会保留此属性，要么在数据库表中添加时间戳字段，要么在调用 SubmitChanges 之前将对象的原始版本和修改版本都传递给 DataContext 的 Attach 方法。

好吧，LINQ to SQL 作为潜在的数据访问层看起来很棒。您可能会问，这里有什么陷阱呢。陷阱在于，LINQ to SQL 只有一个提供程序，即 SQL Server。虽然曾经似乎未来版本的 LINQ to SQL 将是可扩展的并允许第三方驱动程序支持，但这并未发生。由于从未进行过可扩展性修改，LINQ to SQL 甚至现在也仅支持使用 SQL Server 数据库。显然，在设计应用程序时，这是一个需要考虑的重要事项；如果您需要一个支持 Oracle、MySQL 或任何其他数据库的数据访问层，您将无法使用这个出色的工具。

## 实体框架

实体框架是 .NET 编程中可用的最新数据访问层技术。实体框架有许多重要优势，其中之一是能够将底层数据存储更改为 SQL Server 以外的其他数据库。第三方数据库支持正在开始获得关注，在撰写本文时，您可以找到 Oracle、DB2、MySQL 等数据库的实体框架提供程序。还应指出，尽管来自 Redmond 的官方回应是 LINQ to SQL 将继续受到支持，并且平台增强将基于客户反馈进行，但 Microsoft 已围绕实体框架规划了许多新的 .NET 4 技术。在对技术平台（尤其是数据访问层）进行任何投资之前，您应始终考虑平台的未来支持。在尝试了解实体框架功能时，快速比较 LINQ to SQL 提供的功能以确定哪种技术选择适合您的应用程序会很有帮助。表 2-2 涵盖了 LINQ to SQL 和实体框架之间的一些主要区别。

表 2-2：LINQ to SQL 与实体框架

| 功能 | LINQ to SQL | 实体框架 |
| :--- | :--- | :--- |
| 数据库支持 | SQL Server | SQL Server、Oracle、DB2、Sybase、MySQL 以及通过自定义提供程序支持的任何其他第三方数据库 |
| 映射功能 | 1:1 表到实体映射 | 能够将实体映射到多个表，从而与底层数据库架构完全分离 |
| N:N | 不支持 N:N 关系，需要中间表来提供支持 | 支持 N:N 关系 |
| 继承 | 完全支持 | 完全支持 |





开始使用 Entity Framework 与使用 LINQ to SQL 非常相似：

- 1. 创建一个新的 Silverlight 应用程序项目，并从主 ASP.NET Web 项目中，使用 ADO.NET 实体数据模型模板向项目添加新项，如图 2-13 所示。将出现实体数据模型向导，要求您选择从数据库生成或创建新的空模型。本示例从数据库生成。

![](img/48bd489c833bd759ce4dd6ba5f9656fe_69_0.png)

图 2-13

- 2. 选择数据库连接信息，并决定连接字符串是否应存储在 web.config 文件中。图 2-14 和 2-15 概述了这两个步骤。在此情况下，直接连接到项目 App_Data 文件夹中位于的 FitnessTrackerPlus.mdf 文件。将向您显示选择要包含在数据模型中的数据库对象的选项，如图 2-16 所示。

实体数据模型向导
选择模型内容
模型应包含什么？
从数据库生成
空模型
从数据库生成模型。在编译项目时，将从模型生成类。此向导不指定要在模型中包含的数据库连接和数据库对象。
< 上一页 下一页 > 完成 取消

图 2-14

实体数据模型向导
选择您的数据连接
您的应用程序应使用哪个数据连接来连接到数据库？
FitnessTrackerPlus.mdf ... 新建连接...
此连接字符串似乎包含连接到数据库所需的敏感数据（例如，密码）。在连接字符串中存储敏感数据可能存在安全风险。您要继续吗？
是，在连接字符串中包含敏感数据。
否，从连接字符串中排除敏感数据。它不会在我的应用程序代码中设置。
实体连接字符串：
metadata=res://*/FitnessTrackerPlus.csdl|res://*/FitnessTrackerPlus.ssdl|res://*/FitnessTrackerPlus.msl;provider=System.Data.SqlClient;provider connection string="Data Source=.\\SQLEXPRESS;AttachDbFilename=|DataDirectory|\\FitnessTrackerPlus.mdf;Integrated Security=True;User Instance=True"
在 Web.Config 中保存实体连接设置为：
FitnessTrackerPlusEntities
< 上一页 下一页 > 完成 取消

图 2-15

![](img/48bd489c833bd759ce4dd6ba5f9656fe_71_0.png)

图 2-16

- 3. 您可以展开表树项，并从数据库中的任何现有表中进行选择。对于本示例，您只有一个名为 foods 的表，因此请选中该表选项。

- 4. 单击完成。Visual Studio 将创建一个新的 FitnessTrackerPlus.edmx 文件，其中包含您在上一步中选择的表。图 2-17 显示了添加了 foods 表的设计器视图。

![](img/48bd489c833bd759ce4dd6ba5f9656fe_71_1.png)

图 2-17

对已定义实体执行基于 CRUD 的操作与使用 LINQ to SQL 非常相似。在使用 Silverlight 等断开连接的环境（例如 Web 服务）中工作时，您需要在保存更改之前附加正在更新或删除的实体。清单 2-4 显示了一个使用“启用 Silverlight 的 WCF 服务”模板创建的非常基础的 WCF Web 服务，该服务支持使用 Entity Framework 进行数据检索、更新、创建和删除。

清单 2-9: FoodService.svc.cs (位于 EntityFrameworkSample 项目)

```
using System;
using System.Linq;
using System.Runtime.Serialization;
using System.ServiceModel;
using System.ServiceModel.Activation;
using System.Collections.Generic;

namespace EntityFrameworkSample.Web
{
    [ServiceContract(Namespace = "")]
    [AspNetCompatibilityRequirements(RequirementsMode =
AspNetCompatibilityRequirementsMode.Allowed)]
    public class FoodService
    {
        FitnessTrackerPlusEntities model = new
        FitnessTrackerPlusEntities();

        [OperationContract]
        public List<Food> GetAllFoods()
        {
            return model.foods.ToList();
        }

        [OperationContract]
        public void UpdateFood(food customfood, int calories)
        {
            model.AttachTo("foods", customfood);
            customfood.calories = calories;
            model.SaveChanges();
        }

        [OperationContract]
        public void CreateFood(food customfood)
        {
            model.AddTofoods(customfood);
        }

        [OperationContract]
        public void DeleteFood(food customfood)
        {
            model.AttachTo("foods", customfood);
            model.DeleteObject(customfood);
        }
    }
}
```

下一节将介绍一些更详细的示例，展示 Entity Framework 的元素，包括新的 ADO.NET 数据服务。这些数据服务充当 Entity Framework 之上的附加层，以在 WCF Web 服务之上提供完整的业务逻辑框架。

Entity Framework 是一个非常庞大的框架，它致力于让您作为程序员，针对概念模型执行数据访问工作，而无需担心底层数据库架构和技术的具体细节。我无法在本书中涵盖使用 Entity Framework 的所有细节，并且网上一直存在关于 Entity Framework 是否比 LINQ to SQL 更好的 ORM 技术的广泛争论。显然，如果您需要支持除 SQL Server 以外的任何数据库，那么答案很明确。但是，如果您只担心支持 SQL Server，那么答案并不那么非黑即白。在本章的“解决方案”部分，我为 FitnessTrackerPlus 应用程序做出了技术选择，并描述了背后的理由。

> 如果您有兴趣深入了解这两种技术，不妨阅读由 Wrox Press 出版的 Professional ADO.NET 3.5 with LINQ and the Entity Framework。本书对两种框架都有更深入的信息，包括超出本书范围的主题。
>
> 新异常会从您抛出的确切位置开始新的堆栈跟踪，使其看起来就像错误实际上源自此处一样。

借助 Entity Framework 的最新增强功能，微软似乎正在努力为开发人员简化决策，但他们尚未放弃对 LINQ to SQL 的支持，甚至在其新的 WCF RIA Services 平台中为其添加了完整支持，因此这场争论似乎短期内不会结束。目前，您需要在确定将在自己的项目中使用哪个数据访问层或 ORM 技术之前，先审查数据库架构的样子以及已做出的数据库平台选择。当然，如果一切都失败了，您始终可以使用传统的 ADO.NET 对象，例如 DataReaders、存储过程和其他 .NET 2.0 数据访问概念。

## 业务逻辑层

在设计逻辑层的业务逻辑层时，您可供选择的技术多种多样。您可以选择使用传统的 ASMX Web 服务、WCF Web 服务、ADO.NET 数据服务，甚至是 WCF RIA Services 来编写业务层，WCF RIA Services 是 .NET 业务逻辑技术栈中的最新成员。无论使用何种技术来创建业务层，您都必须对该层进行异步调用。Silverlight 不支持对 Web 服务进行同步调用。这引入了一些新的设计挑战，迫使您在依赖依赖的 Web 服务调用时保持谨慎。让我们来看看如何从 Silverlight 应用程序中利用每种技术。

## ASMX Web 服务

如果过去编写过传统的基于 ASP.NET 的网站，那么您可能曾经需要与基于 ASMX 的 Web 服务进行交互。在 ASP.NET 中，对这些 Web 服务的调用本质上是同步的，使用它们只需在项目中向服务添加 Web 引用即可。Visual Studio 使此过程相对轻松，并创建一个处理实际进行 Web 服务调用所需所有样板代码的代理类。但是，在 Silverlight 中使用这些服务比在传统的 ASP.NET 代码隐藏页面中要复杂一些。在 Silverlight 项目中，Web 引用已更改为服务引用，对服务的调用不再可以同步进行。清单 2-10 演示了一个名为 ExerciseService 的简单 Web 服务，它向调用者返回可用练习列表。紧随其后的是清单 2-11，它突出显示了 Web 服务中使用的 Exercise 业务对象。

```
LISTING 2-10: ExerciseService.asmx.cs (located in the ASMXWebServiceCall project)

using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;
using System.Web.Services;

namespace ASMXWebServiceCall.Web.Services
{
    // <summary>
    // Summary description for ExerciseService
    // </summary>
    [WebService(Namespace = "http://www.fitnessrackerplus.com/")]
    [WebServiceBinding(ConformsTo = WsiProfiles.BasicProfile1_1)]
    [System.ComponentModel.ToolboxItem(false)]
    // To allow this Web Service to be called from script, using ASP.NET
    // AJAX, uncomment the following line.
    // [System.Web.Script.Services.ScriptService]
    public class ExerciseService : System.Web.Services.WebService
    {
        [WebMethod]
        public List<Exercise> GetAllExercises()
        {
            return new List<Exercise>()
            {
                new Exercise(1,1,"Barbell Bench Press"),
                new Exercise(2,1,"Treadmill"),
                new Exercise(3,2,"Jogging 5 Miles"),
                new Exercise(4,2,"Baseball Practice")
            };
        }
    }
}
```





## 清单 2-11: Exercise.cs (位于 ASMXWebServiceCall 项目中)

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;

namespace ASMXWebServiceCall.Services
{
    public class Exercise
    {
        public int ExerciseID { get; set; }
        public int UserID { get; set; }
        public string ExerciseName { get; set; }

        public Exercise() { };

        public Exercise(int id, int user_id, string name)
        {
            this.ExerciseID = id;
            this.UserID = user_id;
            this.ExerciseName = name;
        }
    }
}
```

在 Silverlight 项目中为前面的 Web 服务添加服务引用后，你将看到一个 reference.cs 文件，它表示将用于调用该服务的代理类。对于 ASMX Web 服务，代理类会自动处理创建支持异步调用的 Web 服务调用版本。要使其正常工作，几乎不需要你做任何额外工作。唯一的主要区别是，你需要为尝试调用的方法的完成事件附加一个事件处理程序。延续前面的示例，清单 2-12 显示了对 GetAllExercises 方法的异步调用，并在 DataGrid 中显示返回的所有练习。请注意，为客户端生成的方法的异步形式名为 GetAllExercisesAsync。

## 清单 2-12: MainPage.xaml.cs (位于 ASMXWebServiceCall 项目中)

```
using System;
using System.Collections.ObjectModel;
using System.Windows;
using System.Windows.Controls;
using System.Windows.Media;
using ASMXWebServiceCall.Services;

namespace ASMXWebServiceCall
{
    public partial class MainPage : UserControl
    {
        public MainPage()
        {
            InitializeComponent();

            ExerciseServiceSoapClient client = new
            ExerciseServiceSoapClient();
            // Setup an web service completion event before actually
            // calling the service
            client.GetAllExercisesCompleted += new
            EventHandler<GetAllExercisesCompletedEventArgs>(client_GetAllExercisesCompleted);
            client.GetAllExercisesAsync();
        }
    }

    #region Web Service Handlers
    private void client_GetAllExercisesCompleted(object sender,
    GetAllExercisesCompletedEventArgs e)
    {
        // GetAllExercisesCompletedEventArgs contains an Error property
        // that can be checked before attempting to use the Result
        // The Result property contains all of the
        // retrieved exercise objects
        if (e.Error == null)
        {
            ObservableCollection<Exercise> exercises = e.Result as
            ObservableCollection<Exercise>;
            ExerciseGrid.ItemsSource = exercises;
        }
    }
    #endregion
}
```

请注意，在事件处理程序中，尽管 Web 服务返回的是泛型 List<Exercise> 对象，但 Silverlight 代理类实际上已在 GetAllExercisesCompleted 对象的 Result 属性中返回了一个 ObservableCollection，该集合可供 DataGrid 等控件使用。除了生成的引用类之外，你还会发现项目中添加了一个名为 ServiceReferences.ClientConfig 的新文件。该文件设置了 Silverlight 将用于调用 Web 服务的 SOAP 终结点绑定。清单 2-13 显示了为你自动创建的绑定信息。

## 清单 2-13: ServiceReferences.ClientConfig (位于 ASMXWebServiceCall 项目中)

```
<configuration>
    <system.serviceModel>
        <bindings>
            <basicHttpBinding>
                <binding name="ExerciseServiceSoap" maxBufferSize="2147483647"
                    maxReceivedMessageSize="2147483647">
                    <security mode="None" />
                </binding>
            </basicHttpBinding>
        </bindings>
        <client>
            <endpoint address="http://localhost:1038/Services/ExerciseService.asmx"
                binding="basicHttpBinding" bindingConfiguration="ExerciseServiceSoap"
                contract="ExerciseService.ExerciseServiceSoap" name="ExerciseServiceSoap" />
        </client>
    </system.serviceModel>
</configuration>
```

## WCF 服务

除了传统的基于 ASMX SOAP 的 Web 服务之外，Silverlight 还可以使用 WCF 服务。在 Silverlight 应用程序中使用 WCF 服务涉及前面描述的许多相同技术。安装 Silverlight 开发人员工具后，Visual Studio 将提供一个新的服务模板，你可以使用它来创建可与 Silverlight 一起使用的 WCF 服务。新模板称为“Silverlight 启用的 WCF 服务”。此模板的作用是确保服务在创建时将 AspNetCompatibilityRequirements 特性设置为 Allowed。此特性启用 ASP.NET 兼容模式。如果未启用此选项，WCF 服务将无法访问 HTTP 管道。这意味着你的服务将无法访问 HttpContext 对象、会话状态或传统 ASMX Web 服务可用的其他 ASP.NET 功能。在大多数情况下，你希望从服务访问这些对象，尤其是会话状态。如果要从 Silverlight 启用对 ASP.NET 身份验证、授权或配置文件服务的访问，也需要此兼容模式。在 FitnessTrackerPlus 应用程序中，你需要从服务访问所有这些项目，因此如果选择 WCF 作为业务逻辑层的解决方案，则此项目模板是创建这些服务的最佳方式。清单 2-14 显示了前面示例中创建的 ExerciseService 的 WCF 版本：

## 清单 2-14: ExerciseService.svc.cs (位于 WCFServiceCall 项目中)

```
using System;
using System.ServiceModel;
using System.ServiceModel.Activation;
using System.Collections.Generic;

namespace WCFServiceCall.Web.Services
{
    [ServiceContract(Namespace = "")]
    [AspNetCompatibilityRequirements(RequirementsMode =
    AspNetCompatibilityRequirementsMode.Allowed)]
    public class ExerciseService
    {
        [OperationContract]
        public List<Exercise> GetAllExercises()
        {
            // Just return an in-memory data store

            return new List<Exercise>()
            {
                new Exercise(1,1,"Barbell Bench Press"),
                new Exercise(2,1,"Treadmill"),
                new Exercise(3,2,"Jogging 5 Miles"),
                new Exercise(4,2,"Baseball Practice")
            };
        }
    }
}
```

如你所见，除了少数额外的特性声明之外，区别不大。但是，与传统的基于 ASMX 的 Web 服务相比，使用 WCF 服务在实际传输数据方面具有更大的灵活性。基于 ASMX 的 Web 服务依赖于客户端和服务器之间传递 SOAP 消息，在大多数情况下，这些消息非常冗长。SOAP 消息支持基于 XML 的有效载荷，这本身就需要为每个服务调用增加额外的带宽。WCF 提供多种输出选项，包括二进制，这大大减少了每个服务调用所需的流量。Silverlight 4 的一个重要新增功能是包含二进制 WCF 支持，这意味着你现在可以正式创建二进制 WCF 服务，并将其与 Silverlight 客户端集成。具有二进制格式输出的 WCF 服务可以成为业务逻辑层的高效解决方案。

现在，WCF 服务并非完全没有其自身的一系列独特问题。一个特别的问题是，在部署 WCF 服务器时（尤其是在共享托管环境中），可能会出现涉及多个主机名支持的错误。在你对服务器环境有完全控制权的情况下，可以绕过此类问题，因为你将完全控制 IIS 服务器。在共享托管环境中，取决于托管提供商如何配置 IIS 服务器，部署服务时可能会遇到以下错误：

> “此集合中已包含带有 http 方案的地址。此集合中每个方案最多只能有一个地址。”

当共享托管提供商试图支持通过多个主机名访问你的网站时，可能会出现此错误。一个示例是尝试同时使用 FitnessTrackerPlus 和 FitnessTrackerSilverlight 作为指向同一网站的主机名。WCF 服务只能绑定到可用主机名中的一个，如果没有进一步配置，在尝试访问服务时会出现此错误。由于你大概率无法访问 IIS 服务器配置，因此需要设计一个替代方案。目前有几种不同的方法可以处理此问题。一种解决方案涉及创建自定义 ServiceHostFactory


并强制 WCF 服务在创建时使用该工厂。清单 2-15 显示了带有此实现所需的额外 ServiceHostFactory 的 WCF 服务。

### 清单 2-15: ExerciseService.svc.cs: (位于 WCFServiceCallAlternateMethod 项目中)

```
using System;
using System.ServiceModel;
using System.ServiceModel.Activation;
using System.Collections.Generic;

namespace WCFServiceCallAlternateMethod.Web.Services
{
    [ServiceContract(Namespace = "")]
    [AspNetCompatibilityRequirements(RequirementsMode =
    AspNetCompatibilityRequirementsMode.Allowed)]
    public class ExerciseService
    {
        [OperationContract]
        public List<Exercise> GetAllExercises()
        {
            // Return an in-memory database of exercises

            return new List<Exercise>()
            {
                new Exercise(1.1,"Barbell Bench Press"),
                new Exercise(2.1,"Treadmill"),
                new Exercise(3.2,"Jogging 5 Miles"),
                new Exercise(4.2,"Baseball Practice")
            };
        }

        public class ExerciseServiceHostFactory: ServiceHostFactory
        {
            protected override ServiceHost CreateServiceHost(Type serviceType,
            Uri[] baseAddresses)
            {
                // Multiple Uri values declared, first one is for production,
                // second is for local debugging

                Uri uriServiceAddress = new
                Uri("http://FitnessTrackerPlus/services/exerciseservice.svc");
                Uri uriServiceAddress = new
                Uri("http://localhost:1049/services/exerciseservice.svc");

                ServiceHost webServiceHost = new ServiceHost(serviceType,
                webServiceAddress);
                return webServiceHost;
            }
        }
    }
}
```

运行前面的示例时，请务必将端口号更改为本地开发 Web 服务器正在使用的端口，否则将找不到该服务。新异常会从抛出异常的确切位置开始新的堆栈跟踪，使其看起来就像错误实际上是从这里产生的一样。

除了创建自定义 `ServiceHostFactory` 类之外，您还需要更改 .svc 文件，以便在创建服务实例时使用此工厂，如清单 2-16 所示。

### 清单 2-16: ExerciseService.svc (位于 WCFServiceCallAlternateMethod 项目中)

```
<%@ ServiceHost Language="C#" Debug="true"
Service="Microsoft.Samples.WCFServiceCallAlternateMethod
.Web.Services.ExerciseService"
Factory="Microsoft.Samples.WCFServiceCallAlternateMethod
.Web.Services.ExerciseServiceHostFactory" %>
```

成功构建服务后，可以从 Silverlight 项目添加对其的引用。必须像前面的 ASMX 示例中所做的那样异步调用 WCF 服务。在实际创建服务客户端对象时，我向构造函数添加了一个参数。在本地计算机上实现应用程序时，在项目中添加服务引用会在 ServiceReference.ClientConfig 文件中创建一个指向 localhost Web 服务器的终结点。实际部署 WCF 服务时，该终结点不再有效。与其添加多个服务引用或在调试时尝试协调实时版本和本地版本，不如直接在服务客户端的构造函数中传递要创建的终结点名称。

在服务的实时版本和本地版本之间切换的一种简单方法是将绑定字符串传递给 ExerciseServiceClient 的构造函数。此备用构造函数接受一个字符串，指向 ServiceReference.ClientConfig 文件中应使用的绑定。以下代码演示了此技术，其中静态 Globals 类保存两个绑定字符串值。

```
ExerciseServiceClient client =
new ExerciseServiceClient(Globals.ExerciseServiceBinding);

client.GetAllExercisesCompleted += new
EventHandler<GetAllExercisesCompletedEventArgs>(client_GetAllExercisesCompleted);
client.GetAllExercisesAsync();
```

位于 WCFServiceCallAlternateMethod 项目中的代码片段 MainPage.xaml.cs

Globals 类通过使用条件编译语句自动处理实时绑定和本地绑定之间的切换。清单 2-17 显示了 Globals 类。

### 清单 2-17: Globals.cs (位于 WCFServiceCallAlternateMethod 项目中)

```
namespace WCFServiceCallAlternateMethod
{
    public static class Globals
    {
        #if DEBUG
        public static readonly string ExerciseServiceBinding =
            "*ExerciseServiceDebug*";
        #else
        public static readonly string ExerciseServiceBinding =
            "*ExerciseServiceLive*";
        #endif
    }
}
```

解决前面多个主机名错误的第二个选项是利用 .NET 3.5 中名为 baseAddressPrefixFilters 的新功能。向 Web 项目添加启用 Silverlight 的 WCF 服务时，会对 web.config 文件的 <system.serviceModel> 配置区域进行更改。在 serviceHostingEnvironment 部分中，可以指定希望 WCF 服务绑定到哪个主机名。在以下代码中，已向 web.config 文件添加了一个 baseAddressPrefixFilters 部分，用于强制服务绑定到 http://FitnessTrackerPlus。

```
<serviceHostingEnvironment aspNetCompatibilityEnabled="true">
    <baseAddressPrefixFilters>
        <add prefix="http://localhost:1121/Services*" />
        <!-- add prefix="http://FitnessTrackerPlus/Services*" -->
    </baseAddressPrefixFilters>
</serviceHostingEnvironment>
```

只需简单地使用 baseAddressPrefixFilter，即可根据是在本地运行还是在生产服务器上运行，快速为服务设置适当的主机名。这消除了对自定义 ServiceHostFactory 实现的需求。

## ADO.NET 数据服务

业务逻辑层的另一种可能性是使用新的 ADO.NET 数据服务框架。此新框架提供了一种简单的方法来创建面向客户端层的基于 REST 的 Web 服务。这些新服务围绕 WCF 中现有的基于 REST 的功能提供了一个包装器，为您提供了一种用于在业务对象层访问数据的基于 REST 的协议。您可以将这些服务与现有业务对象一起使用，也可以通过包装从 LINQ to SQL 或 Entity Framework 等 ORM 技术创建的实体来使用。如前面概述的基于 WCF 的解决方案，将需要为 WCF 服务中的每个业务对象自行实现 CRUD 操作。如果要支持一些其他常见的业务线功能（例如数据分页），则需要额外的自定义逻辑。ADO.NET 数据服务以最小的编码工作量添加了对此功能的支持。

要在新项目中开始使用 ADO.NET 数据服务，首先需要使用新的 ADO.NET 数据服务模板向 ASP.NET 项目添加 Web 服务，如图 2-18 所示。

在此示例中，您将新服务命名为 FitnessTrackerPlusService。现在，项目中会留下一个 FitnessTrackerPlus.svc 文件，如果您右键单击该文件并选择“查看代码”选项，将看到清单 2-18 中的代码。

![](img/48bd489c833bd759ce4dd6ba5f9656fe_82_0.png)

### 图 2-18

### 清单 2-18: FitnessTrackerPlus.svc.cs (位于 ADODataServicesSample 项目中)

```
using System;
using System.Collections.Generic;
using System.Data.Services;
using System.Data.Services.Common;
using System.Linq;
using System.ServiceModel.Web;
using System.Web;

namespace ADODataServicesSample.Web
{
    public class FitnessTrackerPlus : DataService< /* TODO: put your data source class name here */ >
    {
        // This method is called only once to initialize service-wide
        // policies.
        public static void InitializeService(DataServiceConfiguration config)
        {

```




### 清单 2-18（续）

```
// TODO: set rules to indicate which entity sets and service
// operations are visible, updatable, etc.
// Examples:
// config.SetEntitySetAccessRule("MyEntitySet",
//     EntitySetRights.AllRead);
// config.SetServiceOperationAccessRule("MyServiceOperation",
//     ServiceOperationRights.All);
config.DataServiceBehavior.MaxProtocolVersion =
    DataServiceProtocolVersion.V2;
}
)
```

如您在清单 2-18 中所见，首先需要创建一个将用作 DataService 类型的数据源类。该类负责实际检索和操作 DataService 公开的数据。大多数情况下，您将使用 LINQ to SQL DataContext，或者使用 Entity Framework 创建的 ObjectContext。就本示例而言，我们直接使用名为 FitnessTrackerPlusContext 的自定义对象上下文。至少，您必须向类中添加几个 IQueryable 类型的公共属性，以便 ADO.NET Data Services 公开它们。清单 2-19 显示了带有 Exercises 和 Foods 属性的基本 FitnessTrackerPlusContext 类，这些属性返回 IQueryable 类型。

### 清单 2-19: FitnessTrackerPlusContext.cs (位于 ADODataServicesSample 项目中)

```
using System.Collections.Generic;
using System.Linq;

namespace ADODataServicesSample.Web
{
    public class FitnessTrackerPlusContext
    {
        private List<Exercise> exercises = new List<Exercise>();
        private List<Food> foods = new List<Food>();

        public FitnessTrackerPlusContext()
        {
            // Create an in-memory database for the Context object
            exercises = new List<Exercise>
            {
                new Exercise(1,1,"Barbell Bench Press"),
                new Exercise(2,1,"Treadmill"),
                new Exercise(3,2,"Jogging 5 Miles"),
                new Exercise(4,2,"Baseball Practice - 2 Hrs")
            };

            foods = new List<Food>
            {
                new Food(1, "Banana"),
                new Food(2, "Chocolate Ice Cream"),
                new Food(3, "Glazed Donut"),
                new Food(4, "Coffee w/Cream & Sugar")
            });
        }

        public IQueryable<Exercise> Exercises
        {
            get { return exercises.AsQueryable<Exercise>(); }
        }

        public IQueryable<Food> Foods
        {
            get { return foods.AsQueryable<Food>(); }
        }
    }
}
```

为服务创建 DataContext 类后，您还需要查看 InitializeService 方法；在那里您将看到需要定义的一些规则。ADO.NET Data Services 要求为上下文对象公开的每个实体定义访问规则。此设置有多种不同的选项可用。所有设置均通过使用提供的 DataServiceConfiguration 对象的 SetEntitySetAccessRule 方法来应用。该方法采用两个参数，第一个是实体集的名称，第二个是应应用于实体集的权限或访问规则。权限可通过 EntitySetRights 枚举获得。表 2-3 涵盖了可使用的访问规则的可能组合。

### 表 2-3: 实体访问权限

| 访问权限 | 说明 |
| :--- | :--- |
| None | 无权访问任何数据 |
| All | 允许基于 CRUD 的完全访问权限 |
| AllRead | 允许完全读取访问权限 |
| AllWrite | 允许完全写入访问权限 |
| ReadSingle | 允许读取单个数据条目 |
| ReadMultiple | 允许读取多个数据条目 |
| WriteAppend | 允许创建条目 |
| WriteReplace | 允许更新条目 |
| WriteMerge | 允许合并条目 |
| WriteDelete | 允许删除现有条目 |

您还可以将一组权限应用于所有可用实体，而不是逐个实体设置。例如，如果您想为 Exercises 和 Foods 实体都授予读取访问权限，而不是在每个单独的实体上设置 AllRead 权限，可以使用以下行：

```
config.SetEntitySetAccessRule("**", EntitySetRights.AllRead);
```

如果您想为所有实体集授予读取和删除权限，可以选择使用 | 运算符在一行中组合权限。

```
config.SetEntitySetAccessRule("**", EntitySetRights.AllRead | EntitySetRights.WriteDelete);
```

回到示例，您希望为 Foods 和 Exercises 属性都授予完全读取访问权限，因此最简单的方法是使用 AllRead 权限设置，它涵盖读取单行和多行。清单 2-20 显示了设置了实体权限并使用自定义 FitnessTrackerPlusContext 的更新后的 DataService 类。

### 清单 2-20: FitnessTrackerPlus.svc.cs (位于 ADODataServicesSample 项目中)

```
using System.Data.Services;
namespace ADODataServicesSample.Web
{
    public class FitnessTrackerPlus : DataService<FitnessTrackerPlusContext>
    {
        public static void InitializeService(IDataServiceConfiguration config)
        {
            config.SetEntitySetAccessRule("**", EntitySetRights.All);
        }
    }
}
```

此时，您可以直接通过浏览器访问服务，甚至可以查询数据。ADO.NET Data Services 框架将特定的 CRUD 样式请求映射到可用的 HTTP 动词。表 2-4 显示了每个 HTTP 动词如何映射到数据服务操作。

| 操作 | 动词 |
|---|---|
| Read | GET |
| Create | POST |
| Update | PUT |
| Delete | DELETE |

在读取操作的情况下，使用 HTTP GET 来检索数据。默认情况下，数据以 ATOM 源形式发送回。例如，如果您想访问 Exercises 集合，可以从浏览器导航到 http://localhost:1044/FitnessTrackerService.svc/Exercises，当然，请将 localhost 替换为您自己的端口号。这会导致所有创建的练习以基于 ATOM 源的形式发送回。数据服务也可以以 JSON 形式发送回数据。

> 如果您尝试在 Internet Explorer 8 中查看输出，则必须禁用 RSS 源功能；否则，您将看到一个标准源形式，其中包含为每个创建的练习对象的条目。

如果关闭 RSS 支持，您将看到数据服务返回的以下 XML：

```
<?xml version="1.0" encoding="utf-8" standalone="yes" ?>
<feed xml:base="http://localhost:1044/FitnessTrackerService.svc/" xmlns:d="http://schemas.microsoft.com/ado/2007/08/dataservices" xmlns:m="http://schemas.microsoft.com/ado/2007/08/dataservices/metadata" xmlns="http://www.w3.org/2005/Atom">
<title type="text">Exercises</title>
<id>http://localhost:1044/FitnessTrackerService.svc/Exercises</id>
<updated>2009-05-29T03:59:17Z</updated>
<link rel="self" title="Exercises" href="Exercises" />
<entry>
<id>http://localhost:1044/FitnessTrackerService.svc/Exercises(1)</id>
<title type="text"> </title>
<updated>2009-05-29T03:59:17Z</updated>
<author>
<name />
</author>
<link rel="edit" title="Exercise" href="Exercises(1)" />
<category term="DataServicesSample.Web.Exercise" scheme="http://schemas.microsoft.com/ado/2007/08/dataservices/scheme" />
<content type="application/xml">
<m:properties>
<d:ExerciseID m:type="Edm.Int32">1</d:ExerciseID>
<d:UserID m:type="Edm.Int32">1</d:UserID>
<d:ExerciseName>Barbell Bench Press</d:ExerciseName>
</m:properties>
</content>
</entry>
<entry>
<id>http://localhost:1044/FitnessTrackerService.svc/Exercises(2)</id>
<title type="text"> </title>
<updated>2009-05-29T03:59:17Z</updated>
<author>
<name />
</author>
<link rel="edit" title="Exercise" href="Exercises(2)" />
<category term="DataServicesSample.Web.Exercise" scheme="http://schemas.microsoft.com/ado/2007/08/dataservices/scheme" />
<content type="application/xml">
    <m:properties>
        <d:ExerciseID m:type="Edm.Int32">2</d:ExerciseID>
        <d:UserID m:type="Edm.Int32">1</d:UserID>
        <d:ExerciseName>Treadmill</d:ExerciseName>
    </m:properties>
</content>
</entry>
<entry>
    <id>http://localhost:1044/FitnessTrackerService.svc/Exercises(3)</id>
    <title type="text" />
    <updated>2009-05-29T03:59:17Z</updated>
    <author>
        <name />
    </author>
    <link rel="edit" title="Exercise" href="Exercises(3)" />
    <category term="DataServicesSample.Web.Exercise"
    scheme="http://schemas.microsoft.com/ado/2007/08/dataservices/schema" />
    <content type="application/xml">
        <m:properties>
            <d:ExerciseID m:type="Edm.Int32">3</d:ExerciseID>
            <d:UserID m:type="Edm.Int32">1</d:UserID>
            <d:ExerciseName>Jogging 5 Miles</d:ExerciseName>
        </m:properties>
    </content>
</entry>
<entry>
    <id>http://localhost:1044/FitnessTrackerService.svc/Exercises(4)</id>
    <title type="text" />
    <updated>2009-05-29T03:59:17Z</updated>
    <author>
        <name />
    </author>
    <link rel="edit" title="Exercise" href="Exercises(4)" />
    <category term="DataServicesSample.Web.Exercise"
    scheme="http://schemas.microsoft.com/ado/2007/08/dataservices/schema" />
    <content type="application/xml">
        <m:properties>
            <d:ExerciseID m:type="Edm.Int32">4</d:ExerciseID>
            <d:UserID m:type="Edm.Int32">1</d:UserID>
            <d:ExerciseName>Baseball Practice</d:ExerciseName>
        </m:properties>
    </content>
</entry>
</feed>
```

此前已说明，为了使 ADO.NET Data Services 支持读取操作，正在公开的上下文对象属性必须实现 IQueryable 接口。如果您想要扩展权限集以包含对 Foods 和 Exercises 对象的完全 CRUD 功能，则上下文对象还需要实现 IUpdateable 接口。不幸的是，针对自定义业务对象没有此接口的内置实现。事实上，目前只有 Entity Framework 具有此接口的完整实现，该实现支持来自数据服务的更新、删除和创建方法。





实现此接口超出了本书的范围，但 http://www.codeplex.com 等网站上已有一些尝试，可为 LINQ to SQL DataContext 类以及潜在的自定义业务对象提供完整实现。

与其为在自定义上下文对象上实现 IUpdatable 而编写大量自定义代码，不如先看看如何将 ADO.NET Data Services 与 Entity Framework 配合使用，该框架已内置对所有 CRUD 操作的完整支持。在本示例中，你必须先向名为 FitnessTrackerPlus 的 ASP.NET 项目添加一个新的 ADO.NET 实体数据模型文件。你应包含位于 FitnessTrackerPlus.mdf 文件中的 foods 和 exercises 两个表。接下来，你需要添加一个名为 FitnessTrackerPlus.svc 的新 ADO.NET 数据服务。与前一个示例一样，你需要在 DataService 模板定义中指定 DataContext 类类型。在此示例中，你只需添加使用 Entity Framework 创建的 FitnessTrackerPlusEntities 类型。与之前一样，你必须设置访问权限。这次，让我们对 exercises 实体启用完整的 CRUD 操作，但仅对 foods 启用读取操作。清单 2-21 显示了更新后的 FitnessTrackerPlus 服务实现。

### 清单 2-21: FitnessTrackerPlus.svc.cs (位于 ADODataServicesEntitiesSample 项目中)

```csharp
using System.Data.Services;
using DataServicesEntitiesSample.Web.Data;

namespace DataServicesEntitiesSample.Web.Services
{
    public class FitnessTrackerPlus : DataService<FitnessTrackerPlusEntities>
    {
        // This method is called only once to initialize service-wide policies.
        // In this case you are giving read-only access to the foods table,
        // and full access to the exercises table
        public static void InitializeService(IDataServiceConfiguration config)
        {
            config.SetEntitySetAccessRule("foods",
                EntitySetRights.AllRead);
            config.SetEntitySetAccessRule("exercises",
                EntitySetRights.All);
            config.DataServiceBehavior.MaxProtocolVersion =
                DataServiceProtocolVersion.V2;
        }
    }
}
```

现在你已创建服务实现，并使用 foods 和 exercises 表配置了 FitnessTrackerPlus.edmx 文件，是时候从 Silverlight 客户端访问该服务了。首先，向 Silverlight 项目添加新的服务引用。如果你单击 Discover 按钮，向导应能找到 FitnessTrackerPlusService，如图 2-19 所示。

![](img/48bd489c833bd759ce4dd6ba5f9656fe_89_0.png)

### 图 2-19

向导完成后，你将拥有必要的代理类，其中包含所有实体定义，以及之前在 FitnessTrackerPlusService 中通过对 SetEntitySetAccessRule 方法的调用所启用的数据访问方法。你还必须添加对 System.Data.Services.Client 程序集的引用，该程序集使 Silverlight 客户端能够调用该服务。与 WCF 类似，Silverlight 对服务的所有调用都必须是异步的。要检索数据，你需要创建一个有效的 LINQ 表达式，并将其强制转换为 DataServiceQuery。客户端库负责将 LINQ 查询格式化为服务可理解的有效 URI。最后，你需要准备好一个回调方法来处理查询结果的解析。因为需要异步执行此操作，所以你使用 DataServiceQuery 对象的 BeginExecute 和 EndExecute 方法。本示例向 XAML 页面添加两个 DataGrid，并使用 DataServiceQuery 对象将数据库中前十个可用的 foods 和 exercises 加载到其中。清单 2-22 显示了异步执行 DataServiceQuery 操作，并在完成时将结果添加到绑定到相应 DataGrid 控件的 ObservableCollection 对象中。

### 清单 2-22: MainPage.xaml.cs (位于 ADODataServicesEntitiesSample 项目中)

```csharp
using System;
using System.Collections.ObjectModel;
using System.Collections.Generic;
using System.Linq;
using System.Windows;
using System.Windows.Controls;
using System.Data.Services.Client;
using DataServicesEntitiesSample.Services;

namespace ADODataServicesEntitiesSample
{
    public partial class MainPage: UserControl
    {
        public MainPage()
        {
            InitializeComponent();

            FitnessTrackerPlusEntities entities = new
            FitnessTrackerPlusEntities(new
            Uri("Services/FitnessTrackerPlus.svc", UriKind.Relative));

            // Create LINQ to Entities queries that will
            // retrieve the first 10 exercises and foods

            DataServiceQuery<exercise> exercises = (DataServiceQuery<exercise>) (from e
            in entities.exercises select e).Take(10);
            DataServiceQuery<food> foods = (DataServiceQuery<food>) (from
            e in entities.foods select e).Take(10);

            // Set up all event handlers

            exercises.BeginExecute(new AsyncCallback(OnExercisesLoaded),
            exercises);
            foods.BeginExecute(new AsyncCallback(OnFoodsLoaded), foods);
        }

        private void OnExercisesLoaded(IAsyncResult result)
        {
            DataServiceQuery<exercise> exercisesQuery =
            (DataServiceQuery<exercise>)result.AsyncState;
            ObservableCollection<exercise> exerciseList = new
            ObservableCollection<exercise>();

            // Complete the query operation and add all exercises returned
            // to the ObservableCollection
            // The result variable being passed into EndExecute will
            // contain all exercises retrieved from the FitnessTrackerPlus
            // service

            var exercises = exercisesQuery.EndExecute(result);
            foreach (exercise exercise in exercises)
            exerciseList.Add(exercise);

            Exercises.ItemsSource = exerciseList;
        }

        private void OnFoodsLoaded(IAsyncResult result)
        {
            DataServiceQuery<food> foodsQuery =
                (DataServiceQuery<food>)result.AsyncState;
            List<food> foodList = new List<food>();
            // Complete the query operation and add all foods
            // returned to the ObservableCollection
            // The result variable being passed into EndExecute
            // will contain all foods retrieved
            // from the FitnessTrackerPlus service
            var foods = foodsQuery.EndExecute(result);
            foreach (food food in foods)
                foodList.Add(food);
            Foods.ItemsSource = foodList;
        }
    }
}
```

## WCF RIA 服务

在所有新的业务逻辑层技术中，没有一种是从头开始设计来解决开发多层 Silverlight 客户端应用程序时存在的一些独特问题的。只有新的 WCF RIA Services 框架是从一开始就为解决这些独特情况而设计的。WCF RIA Services 框架现已面向 Silverlight 4 应用程序提供，并提供了一种完整的业务逻辑层技术，无论你选择使用 LINQ to SQL、Entity Framework 还是任何其他自定义数据访问层，它都能与你现有的数据访问层协同工作。WCF RIA Services 框架为业务对象上的基于 CRUD 的操作提供了内置功能，以及验证支持。广泛的验证支持或许是该框架最大的优势之一，因为属性可以轻松地用验证特性进行装饰，而这些特性不仅会在服务器端应用，还会在客户端应用。

让我们来看一个简单的示例，该示例使用内存中的 exercise 对象数据库，展示如何轻松地将其带验证地暴露给 Silverlight 客户端。你将使用内存数据库，而不是 LINQ to SQL 或 Entity Framework 实现，以便概述 WCF RIA Services 特有的功能。与之前介绍的 ADO.NET Data Services 不同，这些新服务确实为所有数据访问层框架提供了完整功能，你无需担心根据所选数据访问方案而丢失任何功能。在实现 FitnessTrackerPlus 的过程中，我将更详细地介绍如何将 WCF RIA Services 与其他数据访问层技术配合使用。




## 添加 WCF RIA Services 支持

创建新的 Silverlight 应用程序时，可以在项目创建向导中只需选择“启用 WCF RIA Services”选项来添加对 WCF RIA Services 的支持，如图 2-20 所示。

![](img/48bd489c833bd759ce4dd6ba5f9656fe_92_0.png)

### 图 2-20

如果您已有创建好的 Silverlight 项目，仍可通过打开 Silverlight 项目选项窗口并在 WCF RIA Services 链接下选择 ASP.NET 项目来轻松添加对 WCF RIA Services 的支持，如图 2-21 所示。

![](img/48bd489c833bd759ce4dd6ba5f9656fe_92_1.png)

### 图 2-21

为了更好地理解 WCF RIA Services 的工作原理，让我们创建一个简单示例。

- 1. 向项目名为 Data 的文件夹下添加一个新的 LINQ to SQL 类文件。您可以将其命名为 FitnessTrackerPlus.dbml。

- 2. 从 FitnessTrackerPlus.mdf 文件中将 exercises 表拖动到设计器上。此时，您已拥有一个 WCF RIA Services 可使用的数据访问类。

- 3. 若要创建新服务，应创建名为 Services 的新文件夹，并使用“域服务类”项模板向项目添加名为 ExerciseService 的新 DomainService，如图 2-22 所示。

![](img/48bd489c833bd759ce4dd6ba5f9656fe_93_0.png)

### 图 2-22

安装 WCF RIA Services 框架后，此新模板即可用。命名服务后，系统会显示一个屏幕，允许您为服务选择数据源，如图 2-23 所示。

- 4. 从列表中选择 FitnessTrackerPlusDataContext。选择 DataContext 后，系统会显示可用实体列表，以及启用编辑和生成元数据的选项。对于本示例，您只需授予客户端查询数据的功能。如果要提供完整的 CRUD 支持，请选择“启用编辑”选项，系统会自动为您生成方法以支持这些附加操作。

- 5. 当您勾选“为元数据生成关联类”选项时，会为 WCF RIA Services 框架用于提供实体验证功能的每个实体创建其他元数据类。本书后面将详细介绍实体验证功能，因此对于本示例，您可以保持该选项未选中状态。

![](img/48bd489c833bd759ce4dd6ba5f9656fe_94_0.png)

### 图 2-23

完成实体选择后，将创建 WCF RIA 服务，在此示例中，它将自动包含一个客户端可用于从数据库检索 exercise 对象的数据查询方法。清单 2-23 显示了由 WCF RIA Services 域服务向导生成的 ExerciseService 代码。如您所见，默认情况下，您只需有一个 GetExercises 方法，用于返回数据库中的所有 exercises。

### 清单 2-23: ExerciseService.cs (位于 WCFRIAServicesSample 项目中)

```
using System;
using System.Collections.Generic;
using System.ComponentModel;
using System.ComponentModel.DataAnnotations;
using System.Data.Linq;
using System.Linq;
using System.Web.DomainServices;
using System.Web.DomainServices.Providers;
using System.Web.Ria;
using System.Web.Ria.Services;
using RIAServicesSample.Web.Data;

namespace RIAServicesSample.Web.Services
{
    [EnableClientAccess()]
    public class ExerciseService:
        LinqToSqlDomainService<FitnessTrackerPlusDataContext>
    {
        // TODO: Consider
        // 1. Adding parameters to this method and constraining returned
        //    results, and/or
        // 2. Adding query methods taking different parameters.
        public IQueryable<exercise> GetExercises()
        {
            return this.DataContext.exercises;
        }
    }
}
```

## 限制返回记录数

如您所见，GetExercises 的默认实现会返回数据库中的所有 exercises。这效率不高，因此让我们限制返回的记录数。在以下代码中，GetExercises 方法已修改为使用 LINQ to SQL 中可用的 Take 方法，以将返回的记录数限制为 25 条。

![](img/48bd489c833bd759ce4dd6ba5f9656fe_95_0.png)

```
public IEnumerable<exercise> GetExercises()
{
    List<exercise> exercises = (from e in this.DataContext.exercises
                                select e).Take(25).ToList<exercise>();
    return exercises;
}
```

代码片段 ExerciseService.cs 位于 RIAServicesSample 项目中

需要注意的是，生成的 GetExercises 方法命名并非偶然。WCF RIA Services 框架在确定向客户端提供哪些方法时，遵循非常特定的命名约定。在 WCF 和 ADO.NET Data Services 中，任何公共方法都会由代理类生成相应的客户端异步方法。

但在 WCF RIA Services 解决方案中，情况并非如此。仅将方法指定为公共是不够的。相反，WCF RIA Services 会查找遵循特定命名约定和签名的方法。例如，用于查询并向客户端返回数据的方法应以下列前缀之一开头：Get、Fetch、Query、Retrieve 和 Select。查询类型方法还必须返回 IEnumerable、IQueryable 或实体类型的单个实例。但是，查询方法可以有任意数量的参数，这有助于过滤结果。表 2-5 列出了添加自己的 CRUD 操作时可遵循的各种命名约定组合，如果您希望这些操作由 WCF RIA Services 框架公开。

## 表 2-5: WCF RIA Services 方法的命名约定

| 数据方法 | 所需方法前缀 | 所需方法签名 |
|---|---|---|
| 查询数据 | Get、Fetch、Query、Retrieve 或 Select | IEnumerable<T> GetData() IQueryable<T> GetData() |
| 创建数据 | Insert、Add、Create | void InsertData(T entity) |
| 更新数据 | Update、Change、Modify | void UpdateData(T entity) |
| 删除数据 | Delete、Remove | void DeleteData(T entity) |

如果出于某种原因，您无法在自定义方法中遵循 WCF RIA Services 命名约定，也可以在方法声明上方添加特定特性。WCF RIA Services 框架在确定向客户端提供哪些方法时，也会查找这些特性。您可以在自定义方法上方使用以下任意特性：[Query]、[Insert]、[Update] 和 [Delete]。例如，如果您有一个名为 FindExercises 的方法用于查找特定食物，默认情况下，此方法不会公开给客户端。如果在方法声明上方直接添加 [Query] 特性，则框架实际上会将其公开给客户端。

与之前的 WCF 和 ADO.NET Data Services 示例不同，WCF RIA Services 与伴随的 Silverlight 项目紧密耦合。这种紧密集成使 Silverlight 客户端可以访问 ExerciseService，而无需向项目添加“服务引用”这一额外步骤。与客户端生成典型代理类不同，WCF RIA Services 框架提供一个与先前创建的 DomainService 对应的 DomainContext 对象。此客户端类在名为 Generated_Code 的文件夹中创建，默认情况下该文件夹是隐藏的。如果在 Silverlight 项目中选择“显示所有文件”选项，您将看到此文件夹以及一个以 .g.cs 结尾的文件。在本示例中，该文件名为 RiaServicesSample.Web.g.cs。

检查此文件会发现，它与向项目添加 WCF 或 ADO.NET 服务引用时生成的代理类文件非常相似。在此文件中，您将找到正在公开的各种实体类，以及一个 ExerciseContext 类，该类提供从服务调用 GetExercises 方法所需的功能。

虽然从 Silverlight 客户端访问服务仍必须异步执行，但 WCF RIA Services 不会为您提供 GetExercises 方法的异步版本。相反，DomainContext 对象提供表示正在公开的实体的 EntityList 对象，并依赖于 Load 方法，该方法在幕后异步填充 EntityList 对象。清单 2-24 显示如何将 DataGrid 的 ItemSource 属性设置为 DomainContext 对象的 exercises EntityList。Load 方法完成后，DataGrid 会自动用结果填充，因为 EntityList 实现了 INotifyPropertyChanged，就像 ObservableCollection 一样。




```
LISTING 2-24: MainPage.xaml.cs (located in the RIAServicesSample project)
using System.Windows.Controls;
using RIAServicesSample.Web.Data;
using RIAServicesSample.Web.Services;

namespace RIAServicesSample
{
    public partial class MainPage: UserControl
    {
        private ExerciseContext context = new ExerciseContext();

        public MainPage()
        {
            InitializeComponent();

            // Once LoadExercises() completes the exercises entity
            // list will be populated
            // By setting the ItemsSource before the LoadExercises
            // call you can be sure that
            // the DataGrid will populate after the exercises
            // have been loaded

            ExercisesGrid.ItemsSource = context.exercises;
            context.Load<exercise>(context.GetExercisesQuery());
        }
    }
}
```

这是一个在 Silverlight 客户端中使用 WCF RIA Services 的相当简单的示例，它仅仅触及了该框架所能提供功能的表面。本书即将到来的章节中将对 WCF RIA Services 的功能（例如代码共享和验证）进行更为详尽的介绍。

在查看逻辑层设计流程时，还有一个重要领域需要关注。从某些方面来说，它是最重要的，因为它可能真正改变你在其他每个设计层所做的决策。那个领域是数据存储层，无论你是程序员还是数据库专家，这个决策都很重要，并且很可能会伴随你整个项目的生命周期以及未来多年。

## 数据存储层

最终的逻辑层设计决策是数据库平台的选择。对于大多数网站，数据库将部署在与应用程序其余逻辑分开的物理机器上。选择使用哪个数据库取决于许多因素，例如成本、性能和可扩展性。对于此应用程序，我将主要关注对我最重要的因素，即成本。

要参与关于哪个数据库平台更好的悠久争论（Oracle 与 SQL Server 与 MySQL）是极其困难的。有时，似乎你看到洋基球迷与红袜球迷愉快互动的机会，都比看到各个 Oracle 和 SQL Server 阵营在任何事情上达成一致的机会要大。事实是，在两个平台的最新版本中，你会发现非常强大的数据库功能，这些功能能够很好地满足你的需求。事实上，即使是免费可用的 MySQL 数据库引擎也开始在企业数据库圈子里获得更多关注。现在，在本书的这个阶段，我不想在各组之间引发任何争吵。我将把这留到本章的解决方案部分，届时我会选择本书中使用的数据库平台。提示：它不是 Oracle 或 MySQL。无论如何，这三个平台都有其可取之处，虽然当使用 LINQ to SQL 作为数据访问层时，你只能使用 SQL Server，但其他数据访问技术（例如 ADO.NET 和 Entity Framework）与 Oracle、SQL Server、MySQL 及其他数据库交互得非常好。在对你将用于 FitnessTrackerPlus 的数据存储层做出最终决定之前，让我们先看看每个主要平台都有什么可提供的。

## SQL Server

Microsoft 的 SQL Server 2008 有多个不同的版本可供选择。最便宜的版本是 SQL Server Express Edition。事实上，它是完全免费的。此版本有三种变体。你可以下载带有或不带高级服务选项的 Express 版本。基本版本包含数据库引擎以及 SQL Server Management Studio，后者允许你从图形用户界面管理数据库。高级服务版本包含基本版的所有内容，并提供全文索引和报表服务。除了这些版本之外，你还可以下载数据库的 Compact 版本，它提供 2MB 存储空间并完全支持 T-SQL 语法。此版本非常适合与需要独立数据库的桌面应用程序进行嵌入。

SQL Server 的其他可用版本包括开发者版、Web 版、工作组版、标准版和企业版。这些版本各有不同的限制和大小约束。例如，免费版本的数据库大小限制为 4GB，且只能使用 1 个 CPU。在光谱的另一端，企业版可以使用操作系统可用的最大 CPU 数量。它对整体数据库大小也没有限制。随着你了解 SQL Server 提供的各种版本，价格范围从免费到数千美元不等。尽管如此，随着你的网站规模增长并需要扩展数据库层，你很可能会找到一个符合你需求的 SQL Server 版本。

SQL Server 是 .NET 中所有可用数据访问技术所支持的唯一数据库引擎。ADO.NET、LINQ to SQL 和 Entity Framework 均包含对 SQL Server 的支持。

> 不过，有一个注意事项，即 SQL Server 只能在基于 Microsoft Windows 的平台上运行。如果你需要在非 Microsoft 操作系统（例如 Linux）上运行数据库，则 SQL Server 不是一个可行的选项。

## Oracle

Oracle 也为其自身的数据库技术套件提供了多个版本。最近，Oracle 推出了其自身的免费数据库引擎版本，称为 Oracle XE 版本。与 SQL Server 类似，Oracle 也有多个不同的版本可供选择，具体取决于你的网站需求。Oracle 确实是你可选择的所有数据库选项中的强力选手。然而，它也是其中最复杂的一个。Oracle 的一个好处是它支持多个平台，因此可以在 Linux 环境以及 Windows 上运行。多年来，与 SQL Server 相比，Oracle 一直被认为是性能最佳的选项，但 SQL Server 经历了如此多的重大改进，以至于差距已显著缩小。

## MySQL

MySQL 是另一个随着每个版本发布而变得更加强大的数据库选项。MySQL 最古老的限制之一是缺乏存储过程支持。然而，在最新版本中，存储过程已得到完全支持。MySQL 在 GNU 许可证下是免费的，前提是你使用 MySQL 创建的应用程序也属于 GNU 许可证范围。你不需要支付许可费。然而，如果你正在开发使用 MySQL 的闭源产品，你很可能需要购买可用的商业许可证之一。就速度和可靠性而言，MySQL 多年来取得了重大改进，可以被视为 Oracle 和 SQL Server 的可行替代方案。与 Oracle 类似，MySQL 数据库引擎是平台独立的，MySQL 有适用于 Windows、Linux 以及许多其他操作系统的版本。

## Access

每个人都或多或少有过与 Access 作为数据库平台交流的经历。这个小小的“能行”的数据库引擎已经存在多年，并在其整个生命周期内处理了小型应用程序数据库的问题。然而，随着 SQL Express 的推出，将 Access 用作应用程序的主要数据库引擎的决定至多是值得怀疑的。没有可用的 T-SQL 查询语言，没有存储过程，也没有之前讨论过的任何数据访问技术（除了 ADO.NET）的真正支持。Access 只有一个主要版本可用，并且包含在各种版本的 Microsoft Office 中。虽然它仍然可以作为桌面应用程序数据库的可行候选者，但你几乎可以肯定不会在 FitnessTrackerPlus 应用程序或未来实现的任何可扩展网站中使用 Access。

## FitnessTrackerPlus 应用程序设计

现在你已经了解了 FitnessTrackerPlus 应用程序的几种可能技术选择，是时候对应用程序本身的整体设计进行快速的初步审视了。一旦你对 FitnessTrackerPlus 需要完成的任务有了良好的了解，你就可以审查可用技术，并就每个开发层使用哪些框架做出明智的决策。在以下部分中，你将尝试为 FitnessTrackerPlus 应用程序所需的每个页面创建初始设计。为了开始，让我们看看初始登陆页面需要包含哪些内容。





## Landing Page

当用户输入 FitnessTrackerPlus.com 时，首先看到的是登陆页面。在任何主要网站中，或许没有比这个页面更重要的页面了，因为在某些情况下，它提供了你吸引潜在客户使用你应用程序的唯一机会。在网络上，第一印象至关重要，尤其是当你创建的网站有许多其他竞争对手时。如果用户无法立即找到他们要找的信息，或者登陆页面看起来不够专业，他们就会离开，无疑会去找你的竞争对手之一。一旦发生这种情况，要赢回该客户就极其困难，这就是为什么你必须第一次就做对的原因。

登陆页面上应包含几项大多数访客会寻找的内容。如果他们来到这里，可以合理地假设他们正在寻找一个易于使用的基于Web的健身追踪系统，而这个页面需要向访客保证，他们来对地方了。以下是登陆页面的一些基本要求列表，将确保你为 FitnessTrackerPlus 打造一个专业外观的页面：

- 应用程序的截图，显示食物、锻炼或测量值正在添加到用户的健身日志中
- 功能和优势的项目符号列表，能够在竞争中脱颖而出，并足够吸引人，让访客想要了解更多网站内容
- 现有用户的登录功能
- 一个注册链接，以便新用户可以加入
- 页脚区域，包含版权、隐私政策、站点信息、联系方式和服务条款页面链接
- 屏幕顶部的站点徽标

虽然你希望访客确切知道 FitnessTrackerPlus 上有什么可用，但你不希望登陆页面过于杂乱。现在大多数流行网站都保持登陆页面简洁，只突出网站最重要的方面，同时提供诸如注册和登录功能等明显的内容。为了更好地了解登陆页面应该是什么样子，有时绘制可能的想法会有所帮助。图 2-24 显示了一个可能的解决方案，其中包含列出的每个登陆页面要求的区域。

本章前面，在描述规划 Silverlight 应用程序架构时需要解决的各种问题时，我曾警告过，最终会有从未听说过 Silverlight 的用户访问你的网站。尽管 2008 年奥运会甚至美国职业棒球大联盟都有数百万次成功的安装和实施，例如，你无疑会看到访客的机器上没有安装该插件。你不仅要为那些用户准备某种备用登陆页面，还需要说服他们 Silverlight 是一个安全的插件，可以安装。大多数用户已经安装了 Adobe 的 Flash 插件，并且熟悉它的用途。可以肯定的是，仅 YouTube 就可能帮助促进了数百万次 Flash 插件的安装。从某种意义上说，这对你有帮助，因为用户对 Flash 感觉相当安全，而 Silverlight 在概念上非常相似。

![](img/48bd489c833bd759ce4dd6ba5f9656fe_101_0.png)

> 无论我怎样强调这个初始登陆页面对这个应用程序以及任何网站的重要性都不为过。几秒钟内，用户应该知道 FitnessTrackerPlus 是一个功能丰富、易于使用的健身追踪应用程序，结合 Silverlight 技术，提供了其他地方无法找到的体验。

除了让用户对插件感到安全之外，你的登陆页面还需要一些描述 Silverlight 插件是什么的文本，以及易于遵循的安装说明。幸运的是，微软的开发人员提前考虑到了这一点，并为 Silverlight 控件提供了 `PlugInNotInstalledTemplate`。在为这个问题设计解决方案时，这似乎是一个很好的起点。

你希望页面的非 Silverlight 版本尽可能与 Silverlight 版本相似。与登陆页面的 Silverlight 版本一样，你仍然必须显示网站的基本功能，以便用户在经历安装插件的过程之前了解网站的目的。因为网站的所有其他区域都使用 Silverlight 功能，这个模板的唯一要求是提供插件安装的详细说明和插件目的的描述性信息，并且，再次，确保安装是安全的。

虽然 Silverlight 支持大多数主要网络浏览器，但提供当前支持的浏览器列表是有益的，以避免因不支持的浏览器而导致用户沮丧。自 Silverlight 初次发布以来，开发人员往往忽略了安装体验，依赖于当用户没有安装插件时加载的默认页面。默认体验只是一个空白页面，上面有一个按钮，告诉用户点击这里安装 Silverlight。无论你构建什么应用程序，可以相当肯定的是，任何访问你的网站期望传统网站设计却遇到这种情况的人都会忽略你的网站，转而去竞争对手那里。

## Fitness Dashboard

设计好登陆页面后，你现在需要考虑用户登录网站后会看到什么。健身仪表板页面将是用户看到的第一个页面，并将让他们访问网站的所有其他区域。从仪表板，用户需要能够执行以下功能：

- 查看当前测量值
- 查看当天的营养摘要
- 查看当天的锻炼摘要
- 查看任何网站公告
- 选择要应用于整个网站的主题
- 查看和更新帐户信息，例如密码和电子邮件地址

健身仪表板的原始要求之一是能够向网站的所有用户提供公告信息，而无需依赖批量电子邮件通知。最好能在不强制用户离开仪表板页面的情况下做到这一点。你在这里寻找的是某种包含用户公告的弹出窗口。不要担心依赖可能被浏览器弹出窗口拦截程序拦截的标准浏览器弹出窗口。Silverlight 4 现在包含一个非常有用的 ChildWindow 控件，你可以使用它向用户显示模态对话框。这将是显示公告的首选方式。

## Food Log

网站最重要的功能之一是让用户能够每天输入他们吃的食物。在设计阶段，你想确保想出提供此功能的最佳方式。为了确保满足此要求，你可以创建几个用户故事来模拟用户在该页面上试图做什么。以下是几个潜在的用户故事，反映了真实用户可能在该页面上尝试做的事情：

- John 登录到 FitnessTrackerPlus 以输入他今天吃的食物。他点击食物日志菜单链接，并立即寻找搜索框，因为他宁愿不必为食物输入所有营养信息。John 知道该网站包含一个广泛的食物数据库，他应该能够找到与他吃的食物匹配的食物。他将食物名称输入搜索框，并浏览广泛的食物列表，直到找到最匹配的一个。在列表中选择复选框，然后单击添加食物按钮后，他看到他的食物被添加到表格中，以及给定食物的卡路里、蛋白质、碳水化合物和脂肪值。在所有食物输入完成后，还会出现一个每日总计，计算他摄入的所有基本营养素的值，这也很好。





Mary 现在已经使用 FitnessTrackerPlus 几个月了，并且一直在遵循一种饮食，这种饮食通常要求她在一周内吃同样的食物。她注意到，每次使用日记时，她不再需要搜索匹配的食物，只需点击最近食用的食物列表，就能快速将其添加到日记中。现在，她不再花几分钟时间搜索她吃的食物（这些食物大部分每天都一样），而只需花几秒钟就能从最近食物列表中将项目拉入日记。

Tom 对于翻阅成千上万条搜索结果来输入他吃的食物并不感兴趣。他注意到，搜索框在输入时会提供匹配的食物建议，他可以快速点击其中一条建议，将项目添加到他的食物日志中。如果找不到匹配项，他只需输入完食物名称，然后创建一个新的自定义食物，从而可以输入他想要记录的食物的营养信息。最棒的是，他只需这样做一次，然后他的自定义食物就会开始出现在建议中，这使得他第二天输入食物时更快。

这些是相当基本的用户故事，但它们能让你很好地了解此页面可能需要什么。

## 运动日志

运动日志页面将满足为用户提供每日输入所做运动的功能。此页面很可能需要食物日志页面上设计的许多项目。例如，可以合理预期用户需要：

- 搜索运动以找到所做的运动
- 创建自定义运动并将其添加到日记
- 按肌肉群浏览可用运动
- 以表格形式查看所有已执行的运动
- 从最近运动和自定义运动中选择

由于此页面需要食物日志中提供的大部分相同基本功能，因此在设计中，您可能可以使用一个看起来与食物日志非常相似的屏幕。

## 测量日志

除了输入食物和运动外，您的用户还需要跟踪当前的测量值。测量日记将为用户提供跟踪以下测量值的功能：

- 体重
- 腰围
- 腿围
- 身体质量指数

除了此测量值列表外，还需要为用户提供保存和跟踪自定义测量值的功能。除此之外，还有一个要求是提供一项功能，允许用户上传图像并将其与正在记录的测量值关联起来。普通用户应该能够输入当前测量值和自己的图像。

## 公共健身日记

既然用户现在有了一个地方来跟踪与其健身进度相关的食物、运动和测量值，您就可以将注意力转向为他们提供一种与他人共享这些信息的方式。公共健身日记功能将为网站提供社交网络功能，让用户能够与网站上的其他用户以及互联网上的其他用户共享其食物、运动和测量日志。需要为用户提供一个可以直接访问此公共日记页面的 URL。除了这一重要要求外，此页面还需要满足其他几个要求，例如：

- 为用户显示“关于我”文本
- 显示访问页面的访客的基于 HTML 的评论
- 为访客提供查看营养、运动和测量日志的方式
- 提供共享上传的测量图像的功能
- 为用户提供自定义将公开哪些信息（如果有）的功能

并非所有用户都希望与他人共享自己的信息，因此提供一个设置屏幕将让用户能够开启/关闭其公共日记的各个方面。这是任何社交网络风格网站的重要功能，因为您永远不应该假设用户希望其信息被公开。事实上，公共日记的默认实现将确保用户在注册网站时所有日记均为私有。每个用户都需要自行采取必要步骤，将其日记公开给互联网上的其他用户。公共日记是网站的一个独特方面，因为当用户登录网站时，他们将能够访问日记的设置区域以及网站的其他各个区域。从直接 URL 查看日记的用户将看不到任何其他菜单项，也无法访问日记设置。这些访客只能看到公共日记本身，以及网站的横幅和页脚区域。

## 解决方案

本章的解决方案部分涉及为 FitnessTrackerPlus 应用程序选择使用哪些技术。我不会在此处深入介绍实现步骤，因为这些内容将留到下一章，届时您将创建主页、注册和登录。但首先，您仍需做出一些重要决策。您已经看到，架构分为两个主要区域：物理层和逻辑层。在这两种情况下，您都希望专注于使用有助于创建可扩展且易于维护网站的技术。让我们来看看架构两个区域将使用什么，从物理层开始。

## 物理层

本章前面我讨论过，在物理层可以利用几种不同的方法。最具可扩展性的架构涉及为每个主要层使用独立的服务器。在这种情况下，用户的互联网浏览器负责呈现用户界面，物理应用程序服务器负责运行业务逻辑，最后，另一台物理服务器托管实际存储数据的数据库。这样，您可以向业务层和数据库层添加物理服务器，以扩展应用程序。

对于 FitnessTrackerPlus，您将一开始就使用一台物理机器来处理所有内容。您的 Web 浏览器将处理用户界面，您的机器还将托管业务逻辑和数据库。然而，在部署应用程序的过程中，您将把业务逻辑和数据库移至独立的物理服务器。目前，在网站实现期间，您将把所有内容都保存在个人机器上。显然，这无法很好地扩展，但目前您是唯一的用户，所以无需担心。

剩下要做的唯一事情就是决定物理层将使用哪些技术。由于本书的目标是帮助您学习如何使用基于 Microsoft 的技术构建 Silverlight 业务线应用程序，因此您将使用 IIS 作为应用程序 Web 服务器，并使用 SQL Server Express 作为数据库。这并不是说您不能将 Silverlight 客户端与其他 Web 服务器一起使用，甚至不能将 Oracle XE 用作数据库。Silverlight 可以像使用 Tomcat 服务器一样良好地使用基于 SOAP 的 Web 服务，就 Silverlight 客户端而言，Tomcat 服务器同样可以很好地工作。事实上，当您读完本书后，尝试在 Tomcat 上运行网站并使用 Oracle XE 或 MySQL 作为数据库，甚至可能是一次很好的学习经历。这大致涵盖了您需要为物理层做出的决策。现在，您需要花些时间来确定逻辑层将使用什么。如前一章所见，有许多技术可供选择，各有优缺点，因此做出此决定可能需要花更多时间。

## 逻辑层

现在需要为用户界面、业务逻辑和数据访问层做出逻辑层技术决策。我已经解释过，我的数据库层选择将是 SQL Server Express Edition。这是 SQL Server 数据库的免费版本，具有您创建、测试和运行应用程序所需的所有功能。如果 FitnessTrackerPlus 迅速获得人气，将 Express Edition 替换为能够处理更多 CPU 和更大物理数据库文件的更强大版本，也不会花费额外精力。

为用户界面做决定是最容易开始的地方。本书的标题是 Silverlight 4 Problem–Design–Solution，因此 Silverlight 将是您的用户界面首选，这一点相当稳妥。将来某个时候，研究一下 WPF 客户端能带来什么可能会有好处，甚至可以将其作为网站的高级功能添加进去。然而，目前，您将仅在网站开发期间使用 Silverlight。

对于业务逻辑层，我已经介绍了看似无穷无尽的选择。您应该使用带有自定义业务对象的 ASMX 基于 SOAP 的 Web 服务吗？或者使用 WCF 服务呢？





ADO.NET Data Services 提供了一个基于 REST 的平台来访问业务逻辑，所以这必然是首选方案，对吧？毕竟，REST 是新的流行词之一，许多其他网站也提供基于 REST 的服务供使用。或者，正确答案可能是 WCF RIA Services，因为它们专门面向基于 Silverlight 的客户端。在本书中，你将使用新的 WCF RIA Services 平台来实现业务逻辑层。这并非显而易见的选择，但我认为 WCF RIA Services 最具说服力，因为在开发 RIA 时，他们确实考虑到了 Silverlight。仅启动并运行业务逻辑层所需的最少代码量，本身就是使用 WCF RIA Services 的一个有力论据。除此之外，我无法忽视通过使用元数据类获取客户端和服务器端验证是多么简单。这是一个极其强大的功能，如果你曾经花费大量时间编写验证代码，你就会知道这并不令人兴奋，而且通常容易出错。如果你正在寻找一种快速且灵活的方式来创建业务逻辑层，WCF RIA Services 正好能提供这一点。

最后，关于数据访问层，我无法再为本应用程序使用传统的 ADO.NET 数据访问辩护了。ORM 技术的引入使得数据访问变得容易得多，对于像 FitnessTrackerPlus 这样的应用程序，你最好关注用户界面和业务逻辑问题，而不是为数据库访问编写样板代码。现在，选择使用哪种 ORM 技术变得更加困难了。

一方面，LINQ to SQL 仍然受到支持，并且实际上与你将在业务逻辑层中使用的 WCF RIA Services 平台配合得相当好。另一方面，它的局限性在于仅支持 SQL Server。这可能是为 FitnessTrackerPlus 做出的最艰难的选择。如果你关注过各种博客和论坛上的在线讨论，你会发现许多开发人员认为 Entity Framework 在很多方面臃肿不堪，除了企业场景或需要支持除 SQL Server 以外的数据库外，很难使用。许多开发人员认为 LINQ to SQL 只是工作得更好，并且能够完成开发人员需要它做的事情，而不会过于复杂。当然，总有一种担忧，即在对 Entity Framework 进行增强的同时，Microsoft 会在某个时刻放弃对 LINQ to SQL 的支持。

最终，我出于各种原因决定使用 LINQ to SQL 来创建数据访问层：

- 我使用 LINQ to SQL 的一般经验与许多其他开发人员的经验一致，即它提供了你从 ORM 技术中寻找的一切。FitnessTrackerPlus 所需的一些复杂查询场景在 LINQ to SQL 中可以直接运行，而出于某种原因，使用 Entity Framework 时则需要更复杂的编码解决方案。
- 坚持使用 LINQ to SQL 的一个主要原因是，至少目前它的运行速度比 Entity Framework 快得多。网上已经进行了许多在线基准测试来比较这两种技术，至少在当前的实现中，LINQ to SQL 几乎在每个测试中都优于 Entity Framework。这并不是说随着 .NET 4 的发布，Entity Framework 的改进不会使这些性能测试过时，但在撰写本文时，Entity Framework 根本无法赢得性能竞赛。

使用 LINQ to SQL 的另一个重要考虑因素是，本书将专门使用 SQL Server，因此你不必担心第三方数据库支持。事实上，另一个需要考虑的是，目前没有免费的 Oracle 或 MySQL 提供程序完全支持 Entity Framework 实现。在可能的情况下，我希望将开发此站点的成本尽可能接近于免费。如果你随后不得不购买支持将数据库与 Entity Framework 一起使用的第三方驱动程序，那么使用 Oracle XE 或 MySQL 等免费数据库引擎就毫无意义了。

## 摘要

好吧，本章涵盖了大量信息。你已经了解到，物理层和逻辑层设计是在进入任何实现阶段之前需要完成的重要步骤。对于逻辑层设计，你已经了解到，可用于用户界面、业务逻辑、数据访问和数据库层的大量技术。Silverlight 中强大的新数据控件将被用于为 FitnessTrackerPlus 应用程序创建丰富的数据输入界面。我还向你展示了如何通过将基础 Silverlight 控件与 Silverlight 工具包中的控件相结合，来满足一些更困难的要求。对于业务逻辑层，有许多不同的选择，包括 ASMX Web 服务、WCF 服务、ADO.NET Data Services，以及专门用于解决断开连接的 Silverlight 应用程序中可能出现的某些 N 层设计问题的新 WCF RIA Services。对于数据访问层，你了解到 LINQ to SQL 和 Entity Framework 等 ORM 技术的引入大大简化了创建数据访问层所需的工作量。

除了了解所有这些新技术之外，还对哪些技术将用于创建 FitnessTrackerPlus 应用程序做出了坚定的决定。在接下来的几章中，你将使用 Silverlight 控件、Silverlight 工具包控件、WCF RIA Services、LINQ to SQL 和 SQL Server Express 来构建一个稳健的业务应用程序，该应用程序能够处理许多用户，并为用户提供快速且无痛的数据输入功能。既然设计工作已经完成，你终于可以进入有趣而激动人心的部分——编写代码了！现在正是最佳时机，让我们开始创建一个主页，用户不仅可以了解更多有关应用程序的信息，还可以在网站上注册并立即开始享受新会员带来的好处。

## 立即注册

### 在 Silverlight 中使用成员身份、身份验证和配置文件服务

在上一章中，我介绍了可用于 Silverlight 开发的许多新技术。解决方案部分提供了在开发 FitnessTrackerPlus 应用程序期间使用哪些技术的一些选择。现在，当你开始实现实际网站时，你终于会看到一些技术在实际中发挥作用。在创建新网站时，最好尽可能利用现有服务，ASP.NET 提供了几种服务来促进登录、注册和配置文件管理等常见网站任务。尽管你将开发一个 Silverlight 应用程序，但你仍然可以利用 ASP.NET 提供的服务，而不是重复造轮子。在本章结束时，你将很好地了解如何将现有的 ASP.NET 身份验证、成员身份和配置文件管理服务与新的 WCF RIA Services 相结合，以创建一个完全可用的登录和会员注册区域。

除了向用户提供一些这些常见服务之外，本网站尽可能像传统网站一样运行也很重要。本网站应提供与浏览器后退和前进按钮以及浏览器历史记录的集成。在本章中，你将了解新的导航框架如何为你提供必要的工具，以确保此 Silverlight 网站上的用户体验提供与传统网站相同的浏览器集成——只是拥有更丰富的用户界面。

## 问题

如果你曾经做过任何网站开发工作，你无疑不得不解决一些常见的设计问题。例如，用户将如何访问受保护的页面？用户将如何注册使用网站，你将如何让用户重置丢失或遗忘的密码？在大多数情况下，如果你使用 ASP.NET，你可能以一种或另一种方式使用了



成员资格、身份验证和配置文件服务。这些服务为列出的常见设计问题提供了一个易于实现的解决方案，甚至还包含了几个与这些服务紧密集成的用户界面控件。ASP.NET 成员资格服务由基于提供程序的模型组成，该模型内置支持在 SQL Server 数据库中管理用户。由于该模型基于提供程序，因此要进行所需的修改以支持其他数据库（例如 Oracle 或 MySQL）并不十分困难。身份验证服务提供了一种处理登录/注销场景的简便方法，而配置文件服务包含一个基于提供程序的模型，用于从数据库表中存储和检索单个用户属性。与成员资格服务的情况一样，配置文件服务可以被重写，以适用于几乎任何其他数据库提供程序。

这些服务是 ASP.NET 框架的一个极佳补充，为开发人员节省了开发专有用户管理代码库的无数小时。然而，您正在开发一个 Silverlight 应用程序，该应用程序基本上只包含一个 ASP.NET 页面，其唯一职责是托管 Silverlight 插件。FitnessTrackerPlus 需要与任何其他传统网站提供的相同功能，但开发一套全新的网站身份验证和用户管理机制将使该网站的开发变得相当痛苦。更不用说这些功能实际上与您试图为网站解决的业务问题无关；因此，与其花大量前期时间从头开始创建这些服务，不如找到一种方法来利用现有的 ASP.NET 服务。

一旦解决了用户管理和身份验证问题，您就需要着手让网站感觉像一个与 Web 浏览器紧密集成的传统网站。您可能过去访问过一些基于 Flash 的网站，并浏览了一些数据输入屏幕，结果才发现自己在上一步出错了，或者只是需要查看上一页的数据。您看到一个巨大的闪烁警告标志，上面写着“单击链接返回”，但您还是忽略了它，因为浏览器的“后退”按钮几乎在尖叫着“点我代替”。

遗憾的是，您没有到达上一个目标页面，反而看到的是网站的主页，或者更糟的是某个晦涩的错误消息页面。好吧——简单点击“前进”按钮，您应该就能恢复正常了。不幸的是，您没有回到最初开始此过程的页面，反而又遇到了另一个错误页面。这种情况时有发生，其直接原因是开发人员没有与现有 Web 浏览器控件提供紧密集成。花时间提供一个漂亮的超链接，将用户带回上一页，同时保留开发人员为使页面正常工作所需的所有信息，这固然很好，但现实是用户熟悉浏览器控件。您不能指望每个用户都会使用您提供的自定义导航链接。您不希望 FitnessTrackerPlus 的用户仅仅因为正在与基于 Silverlight 的网站交互就经历同样的烦恼。您需要确保，在任何时候，如果用户单击“后退”或“前进”按钮，网站都会做出预期的操作，即实际转到网站的上一页或下一页。

最后，开发 FitnessTrackerPlus 主页会带来一个独特的问题。如果用户访问主页且尚未安装 Silverlight，默认情况下，他们会看到一个 Silverlight 插件的通用安装页面，既没有解释 Silverlight 是什么，也没有说明为什么他们会看到安装页面而不是一个在线健身追踪网站。如您在上一章中所见，Silverlight 插件提供了一个 PluginNotInstalledTemplate 属性，您必须使用它来为访问者提供主页的标准 HTML 版本，该版本看起来与插件已安装时他们看到的内容相似。还应该有一些关于 Silverlight 是什么以及用户如何安装它的基本说明。

## DESIGN

既然您已经列出了几个需要解决的不同问题，现在是时候开始考虑为这些问题设计解决方案了。本章以及接下来的几章将涉及用户界面、数据库、数据访问、业务逻辑和代码隐藏层的设计与实现。我将根据正在实现的功能，将每个领域作为单独的主题来介绍。

在理想世界中，您可能会先设计并实现数据访问层，然后是业务逻辑，最后以用户界面收尾。一切都会完美衔接，您设计的所有业务对象都将完全按照用户界面的要求运作。但在实际中，我还未见过这种情况真正发生。在大多数情况下，除非您是大型开发团队的一员，否则这种设计和实现方式根本不会发生。如果您是小团队的一员，或者像 FitnessTrackerPlus 那样是唯一的开发人员，一次设计和实现一个层，结果却发现用户界面需要您在初始设计阶段未曾考虑到的东西，这会变得相当令人不知所措。

FitnessTrackerPlus 有相当详尽的需求列表。我认为，对于此应用程序，最好先列出所需的需求和功能，然后选择一个功能，逐步完成创建该功能所需的各个层。例如，本章将需要一个登录和用户注册功能。我不会向您展示完整的 FitnessTrackerPlus 数据库设计，然后是完整的数据访问和业务逻辑层，而是只向您展示与登录和注册功能相关的那些层的设计和实现；每个单独的网站功能将按照以下所示的顺序，分别对每个逻辑层进行单独介绍：

- 用户界面
- 数据库
- 数据访问
- 业务逻辑
- 用户界面代码隐藏

我所指的用户界面代码隐藏逻辑涵盖任何控件事件处理程序以及这些事件处理程序所需的业务逻辑。说了这些，让我们来看看上一章中列出的一些需求，并确保设计满足所有需求。以下是本章需要满足的基本需求列表：

- 网站需要一个用户友好的主页，简要介绍使用该网站的好处，并附上网站运行时的屏幕截图。
- 用户应能从主页找到主网站注册的链接。
- 用户应能轻松访问网站的所有补充页面，例如隐私政策、服务条款、联系和关于页面。
- 所有补充页面都应使用 XAML 实现，用户应始终留在 Silverlight 应用程序中。用户可见的唯一传统 ASP.NET 页面应该是托管 Silverlight 插件的主页面。
- 访问主页的用户如果已注册，应能登录网站。登录应接受用户的主要电子邮件地址，这样他们就不必记住另一个唯一的用户名。
- 决定注册网站的用户只需提供最少量的信息，例如电子邮件地址和密码。密码和安全问题答案应以加密格式存储，其他人无法访问。这意味着即使网站管理员也不应有权访问这些数据。任何密码或安全信息都应使用单向哈希进行加密。

> 虽然这不是一个银行网站，您也并未真正存储任何敏感信息，但有时告诉用户即使您也无法访问密码，会更简单一些。这会让用户觉得您的网站正在采取所有必要的数据预防措施。对某些用户来说，即使是电子邮件地址也被视为敏感信息，而作为网站管理员，您无法查看密码这一事实，在与用户建立信任关系方面大有裨益——尤其是如果您决定未来添加确实需要更多敏感用户信息的功能时。

- 登录后，用户应看到一个仪表板页面，目前这只是一个带有注销按钮的空白占位符页面。
- 仪表板页面以及任何其他需要登录的页面都应被锁定，匿名用户无法访问。
- 访问 FitnessTrackerPlus 主页且未安装 Silverlight 插件的用户，应看到网站的 HTML 版本，该版本提供插件下载链接以及网站功能描述。此备用视图应尽可能与 Silverlight 版本相似。但是，备用视图不应提供访问网站除隐私政策和服务条款以外的任何区域，如果用户想在决定安装插件之前查看这些政策，仍需启用这两项内容。

## Home Page

FitnessTrackerPlus 的主页将是用户访问网站时遇到的第一个页面。该页面有几个主要职责，包括访问登录、用户注册、补充页面以及网站功能概览。如承诺，我将把主页的设计讨论分为先前概述的逻辑层。





## User Interface

在上一章中，我向你展示了主页应该是什么样子的快速铅笔草图。是时候更具体一些了。Web 2.0 风格网站的最新趋势是提供一个不堆满花哨图形的主页，这些图形可能会让用户感到困惑。这个页面对我来说非常合适，因为我根本没有艺术细胞——所以越简单越好。这个页面只需要一个徽标区域、登录控件、屏幕截图、功能列表、注册链接以及指向任何补充页面的链接。最好遵循之前创建的草图，将横幅和登录放在顶部，屏幕截图和功能列表放在中间，最后，将补充链接和任何版权信息放在页面的页脚区域。

在整个网站中包含横幅和页脚区域似乎是可取的，传统的 ASP.NET 网站可以利用 MasterPages 功能，以便开发者无需额外工作即可在整个网站中重用页眉和页脚区域。虽然 Silverlight 没有 MasterPages，但它现在提供了我在上一章中概述的新导航框架。在这种情况下，你希望在主页上添加一个 Frame 控件，横幅在上方，页脚在下方。这个 Frame 控件负责托管所有网站内容。使用 Frame 控件的好处是，你可以完全支持浏览器的“后退”、“前进”和“历史记录”功能。当用户导航到嵌入的页面视图时，他们可以单击浏览器上的“后退”按钮返回上一页，而无需编写任何额外代码。这满足了应用程序的主要要求之一，即提供一个具有 Silverlight 丰富用户界面优势，同时保持传统 ASP.NET 页面导航行为的网站。

网站内容需要驻留在派生自 System.Windows.Controls 命名空间中新 Page 类的控件中。这些 Page 控件都将位于使用新导航项目模板最初创建的 Views 文件夹下。应该在 Frame 上显示的默认 Page 控件将命名为 Home，并应包含屏幕截图、功能文本，当然，还有一个指向用户注册页面的大型可视链接按钮。

用户界面需要最终确定的最后一个方面是如何支持未安装 Silverlight 插件的用户。这些用户应该看到一个不包含注册链接或登录控件的主页 HTML 版本。你应该能够利用 Silverlight 控件的 PluginNotInstalledTemplate 来处理此替代页面的显示。插件将自动检测用户当前是否安装了 Silverlight，如果没有，它将显示你放置在该模板中的任何 HTML。

## Database, Data Access

我通常不会将数据库和数据访问放在同一节中，但在主页的情况下，确实不需要任何数据库或数据访问层设计。此时，你只是创建带有静态内容和基本导航的页面。对于横幅、主页视图或页脚区域，没有必需的相关数据库表。

## Business Logic, User Interface Code Behind

对于主页，将业务逻辑和用户界面逻辑合并到一个区域中也是安全的。因为主页实际上没有关联的业务实体或数据，因此也不需要多少业务逻辑。对于用户界面逻辑，你需要一些东西来处理导航框架事件。

## User Registration

下一个需要设计的主要功能是用户注册系统。此设计的目标是创建一个用户友好的注册页面，仅收集访客使用应用程序所需的最少数据。此功能的另一个目标是找到一种方法来利用现有的 ASP.NET Membership、Role 和 Profile 提供程序，这样你就不必从头开始创建注册代码。

## User Interface

在考虑用户注册页面的用户界面时，你希望确保只收集访客使用网站所需的信息。多年来，我为许多不同的网站注册过，积累了无数个用户名和密码。有时我看到有些网站的注册页面做得很好，只要求提供最少的信息，而另一些网站则要求提供几乎可以想象到的每一条信息。每当我遇到一个想了解比美国国税局更多关于我信息的网站时，我就会有点担心。如果我真的有兴趣使用该网站，我可能会妥协并提供信息，但我也会留意我的收件箱，因为注册后会神秘地出现大量垃圾电子邮件。

除非你正在创建一个在线银行网站或收取账单支付的实用程序网站，并且需要详细的用户信息，否则收集比用户实际使用网站所需的更多数据就没有任何合理的理由。对于 FitnessTrackerPlus，这意味着要求提供电子邮件地址、密码以及安全问题/答案组合，以便用户在需要重置密码时使用。你可能会想知道为什么我在这种情况下选择不使用用户名；随着你的用户在越来越多的网站上注册，管理所有这些用户名和密码可能会变得越来越困难。在许多情况下，用户想要的用户名已经被占用，这可能导致用户沮丧。大多数用户只有一个主要的电子邮件地址。允许使用电子邮件地址而不是强制创建唯一用户名来登录，可以让用户少记住一件事以使用你的网站。在编码阶段可能需要多做一点工作，但我真的认为你的用户会从少记住一件事中获益匪浅。

## Database

在基于 ASP.NET 的网站中，你可以选择使用 aspnet_regsql 工具创建的标准成员表。此工具创建了几个数据库表，你可以使用它们来存储成员信息。如果你在互联网上搜索，你会看到关于这些表的设计以及如何与标准 ASP.NET Membership 和 Profile 提供程序交互的无穷无尽的教程。大多数情况下，除非你是从头开始创建网站，否则你很少会遇到实际可以使用这些表和随 ASP.NET 附带的标准 Membership 提供程序的现实场景。有时你甚至无法控制或参与数据库表的设计。虽然 FitnessTrackerPlus 是从头开始创建的，似乎符合使用默认表的标准，但我决定不这么做，而是采用自定义数据库架构。这不仅从长远来看为应用程序提供了更多灵活性，还提供了学习如何为 Membership、Profile 和 Role 服务编写自定义提供程序的机会。我并不一定想要创造更多工作，但在现实世界中，大多数情况下，你不得不使用自定义数据库架构，因此熟悉如何创建这些提供程序会很有用，而且这也不是多少额外的工作。

> 要深入了解 ASP.NET Membership、Profile 和 Role 服务，你应该查看 Wrox Press 出版的《ASP.NET 2.0 Problem – Design – Solution》。作者 Marco Bellinaso 出色地解释了标准 ASP.NET 数据库表以及 ASP.NET 2.0 中可用于创建自定义 Membership、Role 和 Profile 提供程序的提供程序模型的内部机制。

你将为 FitnessTrackerPlus 使用的表与标准 ASP.NET Membership 表有些相似，但有少数例外。例如，用户 ID 字段是设置为标识字段的整数。标准 ASP.NET Membership 表使用 GUID 来实现其唯一 ID。我出于一个主要原因决定不这么做——成本。当你考虑为网站托管时，你可能会决定先从共享托管解决方案开始，直到你的网站获得人气。共享托管网站通常会对数据库存储收费，而该存储的成本很高。如果你坚持使用 GUID 风格的实现作为唯一键，那么你将为一个潜在地会在数据库中许多其他表中作为外键出现的字段使用昂贵的数据类型。当你使用共享托管提供商时，你不想承担这笔成本。

有人会争辩说使用 GUID ID 类型将来会使数据迁移更容易，但因为这个网站是从头开始创建的，我认为这个好处并不抵消与 GUID 相关的潜在存储成本。标准 ASP.NET Membership 表中有许多其他字段，你在 FitnessTrackerPlus 表中看不到。这是出于设计目的，以便在从共享托管提供商运行网站时节省资金和空间。从共享托管提供商那里只有 100MB 的数据库存储并不罕见；增加数据库的大小可能会成为任何托管计划中昂贵的补充。这起初可能看起来空间很充足，但如果你的网站迅速获得人气，你会欣赏使用最少所需空间的优化表。表 3-1 到 3-6 列出了你将用于在 FitnessTrackerPlus 中设置用户注册的信息。

### TABLE 3-1: users

| 表列 | 类型 | 描述 |
|---|---|---|
| id | int | 用户的唯一标识字段 |
| email_address | varchar(256) | 用户的主要电子邮件地址 |
| username | varchar(100) | 由电子邮件地址直到 "@" 符号之前的部分加上 ID 列的值组合生成的唯一用户名 |
| password | varchar(256) | 密码的 SHA1 哈希表示形式 |
| locked | bit | 显示用户帐户当前是否被锁定 |





## TABLE 3-1: users (continued)

| 列名 | 类型 | 描述 |
| :--- | :--- | :--- |
| locked_date | datetime | 显示帐户被锁定的日期 |
| last_login_date | datetime | 用户上次成功登录的时间 |
| created_date | datetime | 创建用户帐户的日期 |
| account_type | int | 为用户创建的帐户类型 |
| ip_address | varchar(100) | 用户的唯一互联网地址 |
| security_question | int | 用户选择的安全问题 |
| security_answer | varchar(256) | 安全问题答案的 SHA1 哈希表示 |
| online | bit | 显示用户当前是否已登录网站 |
| disabled | bit | 用作删除帐户的替代方案 |

## TABLE 3-2: account_types

| 列名 | 类型 | 描述 |
| :--- | :--- | :--- |
| id | int | 帐户类型的唯一标识字段 |
| type_name | varchar(100) | 帐户类型的名称 — 当前仅限 FREE 和 PREMIUM |
| description | varchar(256) | 帐户类型的描述 |

## TABLE 3-3: security_questions

| 列名 | 类型 | 描述 |
| :--- | :--- | :--- |
| id | int | 安全问题的唯一标识字段 |
| question | varchar(256) | 问题文本 |

## TABLE 3-4: roles

| 列名 | 类型 | 描述 |
| :--- | :--- | :--- |
| id | int | 角色的唯一标识字段 |
| name | varchar(256) | 角色的名称（当前仅有 Admin 和 User 两个角色） |
| description | varchar(256) | 角色的描述 |

| 列名 | 类型 | 描述 |
| :--- | :--- | :--- |
| id | int | 用户-角色关系的唯一标识字段 |
| user_id | int | 用户的唯一标识 |
| role_id | int | 角色的唯一标识 |

| 列名 | 类型 | 描述 |
| :--- | :--- | :--- |
| id | int | 配置文件记录的唯一标识字段 |
| current_theme | varchar(100) | 首选主题的全名 |
| user_id | int | 用户的唯一标识 |

## 数据访问

数据访问层将由为上一节中概述的表生成的 LINQ to SQL 类组成。请记住，LINQ to SQL 类映射始终与表提供 1:1 关系；您应该期望会生成表示用户、角色、安全问题、帐户类型，甚至表示用户-角色实体的类，该实体表示将用户分配给各种角色的联接表。

您还需要重命名生成的 LINQ to SQL 类映射，因为某些生成的类可能与 ASP.NET Membership 功能的内置类型冲突。例如，users 表将生成一个 `user` LINQ to SQL 类。当您开始查看 WCF RIA 服务对身份验证的支持时，拥有一个 `user` 类可能会令人困惑，因为它使用自己的 `UserBase` 和 `UserService` 类。为避免任何混淆，您只需将生成的类大写，并将 users 表更改为 `UserInformation`。这样，当您与自定义生成的类型交互时，与运行时内置的类型交互将显而易见。

## 业务逻辑

新的 WCF RIA 服务提供了与 ASP.NET 身份验证、成员资格和角色机制交互的内置支持。通过使用 WCF RIA 服务，您将拥有一个从 Silverlight 客户端访问这些 ASP.NET 服务的简便机制。由于您不使用标准的 ASP.NET 成员资格表机制，因此业务逻辑将需要 Membership、Profile 和 Role 提供程序的自定义实现。自定义成员资格提供程序将需要实现 `MembershipProvider` 接口的所有必需方法和属性。

您还可能注意到，许多 ASP.NET 成员资格、配置文件和角色接口方法使用用户名作为从各种提供程序检索数据的参数，而不是使用标识字段或主键列。因此，在数据库中提供一个对站点每个用户都唯一的用户名列仍然非常必要。为了在不强制用户在注册期间创建用户名的情况下便于此操作，业务逻辑将需要在创建用户信息时自动创建唯一用户名并将其存储在数据库中。提供此功能的最简单方法是获取电子邮件地址中“@”符号之前的部分，并将其与 users 数据库表中标识列生成的唯一 ID 值组合起来。例如，如果我使用电子邮件地址 nick@fitnesstrackerplus.com 创建自己的帐户，并且我是第一个注册该站点的用户，那么将在数据库中存储用户名 nick1。同样，用户不需要记住此用户名，除非在向朋友提供其日记公开版本的唯一 URL 时。在我的例子中，该 URL 可能最终类似于 http://www.FitnessTrackerPlus.com/Journals/nick1。

ASP.NET 成员资格功能提供了在数据库中创建和存储密码的多种方法。密码存储在 web.config 文件的成员资格部分中使用 passwordFormat 属性进行配置。该属性为密码创建和存储提供了表 3-7 中的选项。

## TABLE 3-7 ASP.NET Membership 密码存储

| 格式 | 描述 |
| :--- | :--- |
| Clear | 以明文格式存储密码。此选项适用于安全要求较低的站点。任何有权访问数据库中用户表的人都可能查看包括站点管理员在内的任何用户的明文密码。 |
| Encrypted | 以加密格式存储密码。比 Clear 提供更高级别的安全性。可以使用解密密钥恢复密码。在 Web 场或负载平衡场景中，加密密钥必须在所有可用服务器上配置相同。 |
| Hashed | 创建密码文本的 SHA-1 哈希值并将该值存储在数据库中。实际密码文本将丢失且无法恢复。它提供最高级别的安全性，密码只能重置，不能恢复。 |

虽然您不会在 FitnessTrackerPlus 应用程序中收集任何敏感信息，但谨慎总比后悔好。您将在数据库中对密码使用哈希值，这意味着您将无法解密和恢复原始密码文本。此站点的密码恢复系统更多是密码重置功能。用户可以生成新的随机密码并将其发送到其电子邮件地址。用户收到电子邮件后，可以使用新生成的密码登录站点，并在帐户设置页面将其更改为更容易记住的密码。您可能会争辩说，缺乏存储的敏感信息允许使用双向加密模型，但我仍然觉得这都归结为信任；如果用户就丢失的密码与您联系，您可以告诉他们，即使您作为站点管理员也无法访问它，他或她会觉得使用该站点更安全。要求用户使用生成的密码登录一次，然后将其重置为其他密码，这只是一件小小的不便之事，但随着您的站点越来越受欢迎，大多数情况下，用户会欣赏他们的所有信息都是安全的——尤其是他们的登录信息。

## 用户界面代码隐藏

用户注册页面有一个需要实现的事件处理程序，即实际注册按钮单击事件。在此处理程序中，您需要验证所有收集的信息，并使用提供的值在数据库中创建新用户帐户。此过程中发生的任何错误都应向用户显示。虽然您可以在成功注册后将用户重定向回主主页，但我认为更有用的是在此时将用户登录系统，并将其转到仪表板页面。如果可以避免，就无需强制用户采取额外的登录步骤才能继续。

## 登录控件

虽然从技术上讲属于主页的一部分，但我决定将登录控件作为单独的功能来讨论会更好。在开发 FitnessTrackerPlus 期间，每当需要独立控件时，我都会尝试将该控件本身作为一个功能来讨论。登录控件将位于主页的横幅区域，并将为用户登录站点提供必要的功能。

## 用户界面

登录控件的用户界面设计不需要太多内容。您需要一个区域供用户输入其电子邮件地址和密码。如果用户输入了错误的登录信息，错误应以红色显示在控件下方，以便突出显示为错误。尽可能，您应尝试在登录失败时向用户提供有意义的错误消息。

## 数据库，数据访问

登录控件不需要额外的表，因为它将只是使用为用户注册页面创建的现有表。事实上，登录控件实际上只需要 users 表，该表包含电子邮件地址和加密密码。就数据访问层而言，登录控件应该能够使用为用户注册页面创建的任何类。

## 业务逻辑

由于登录控件与主页是完全分开的控件，因此它需要一种与父控件通信的方式。提供此功能的最佳方法是通过使用


of events. 登录控件应具有一个公共事件，父控件可以在登录成功完成时监听并采取相应操作。由于控件本身将处理向用户显示任何错误消息，因此没有必要通知父控件任何登录失败。

## 用户界面代码隐藏

此控件唯一需要的用户界面逻辑实际上是处理控件中提交按钮的单击事件。该事件需要获取用户提供的电子邮件地址和密码，并与数据库中当前存储的内容进行验证。控件需要与服务器上的某种身份验证服务进行交互，以执行登录。

## 解决方案

本章的解决方案部分涵盖主页、主视图、登录控件和用户注册页面的创建。与设计部分一样，每个单独的功能将在其自己的部分中介绍，分为用户界面、数据库、数据访问、业务逻辑和用户界面代码隐藏。

## 主登陆页

在第一章结束时，你创建了一个新的 Silverlight 导航应用程序。该项目的创建导致添加了几个不再需要的页面。你可以安全地删除项目中包含的所有页面，以及 Views 文件夹下的任何文件。为了将主登陆页添加到项目中，你需要在 Silverlight 项目的根目录下添加一个新的 UserControl，并将其命名为 MainPage.xaml。由于旧的应用程序结构未使用 MainPage.xaml 文件，你还需要更新 App.xaml 文件中的 Application_Startup 事件处理程序，以便在应用程序启动时创建并运行 MainPage 的新实例。

## 用户界面

登陆页本身除了横幅区域、导航框架和页脚区域之外，不包含太多功能。清单 3-1 显示了网站主登陆页的完整 XAML 代码。

### 清单 3-1: MainPage.xaml

```
<UserControl x:Class="FitnessTrackerPlus.MainPage"
xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
xmlns:navigation="clr-namespace:System.Windows.Controls;assembly=System.Windows.Controls.Navigation"
xmlns:toolkit="clr-namespace:System.Windows.Controls;assembly=System.Windows.Controls.Toolkit"
xmlns:controls="clr-namespace:System.Windows.Controls;assembly=System.Windows.Controls"
xmlns:fitnesstrackerplus="clr-namespace:FitnessTrackerPlus.Controls">
<UserControl.Resources>
    <LinearGradientBrush x:Key="ApplicationBackgroundBrush"
        EndPoint="0.5,1" StartPoint="0.5,0">
        <GradientStop Color="#FFFFFFFF" Offset="0" />
        <GradientStop Color="#FF77799D" Offset="1"/>
    </LinearGradientBrush>
    <Style x:Key="BannerAreaStyle" TargetType="toolkit:DockPanel">
        <Setter Property="Height" Value="125" />
        <Setter Property="LastChildFill" Value="False" />
        <Setter Property="VerticalAlignment" Value="Top" />
        <Setter Property="toolkit:DockPanel.Dock" Value="Top" />
    </Style>
    <Style x:Key="LogoBackgroundStyle" TargetType="Border">
        <Setter Property="toolkit:DockPanel.Dock" Value="Left" />
    </Style>
    <Style x:Key="LogoImageStyle" TargetType="Image">
        <Setter Property="Source" Value="/Images/logo.png" />
        <Setter Property="Width" Value="300" />
        <Setter Property="Height" Value="80" />
        <Setter Property="Stretch" Value="Fill" />
        <Setter Property="VerticalAlignment" Value="Top" />
    </Style>
    <Style x:Key="LoginControlStyle"
        TargetType="fitnesstrackerplus:Login">
        <Setter Property="toolkit:DockPanel.Dock" Value="Right" />
    </Style>
    <Style x:Key="MainFrameAreaStyle" TargetType="navigation:Frame">
        <Setter Property="Source" Value="Home" />
        <Setter Property="HorizontalContentAlignment" Value="Stretch" />
        <Setter Property="Margin" Value="0,10" />
    </Style>
    <Style x:Key="FooterAreaStyle" TargetType="StackPanel">
        <Setter Property="HorizontalAlignment" Value="Center" />
        <Setter Property="toolkit:DockPanel.Dock" Value="Bottom" />
    </Style>
    <Style x:Key="FooterLinksAreaStyle" TargetType="StackPanel">
        <Setter Property="Orientation" Value="Horizontal" />
        <Setter Property="HorizontalAlignment" Value="Center" />
    </Style>
    <Style x:Key="FooterTextStyle" TargetType="TextBlock">
        <Setter Property="Foreground" Value="#FFFFFF" />
        <Setter Property="FontSize" Value="12" />
    </Style>
    <Style x:Key="FooterLinksStyle" TargetType="HyperlinkButton">
        <Setter Property="Foreground" Value="#FFFFFF" />
        <Setter Property="FontSize" Value="12" />
    </Style>
    <Style x:Key="CopyrightTextStyle" TargetType="TextBlock">
        <Setter Property="Text" Value="FitnessTracker Plus Copyright 2009-2010 All Rights Reserved" />
        <Setter Property="Margin" Value="0,10,0,0" />
        <Setter Property="HorizontalAlignment" Value="Center" />
    </Style>
</UserControl.Resources>
<ScrollViewer x:Name="MainScroll" Background="{StaticResource ApplicationBackgroundBrush}">
    <toolkit:DockPanel LastChildFill="True">
        <toolkit:DockPanel DockPanel.Style="{StaticResource BannerAreaStyle}" Height="Auto">
            <Border Style="{StaticResource LogoBackgroundStyle}">
                <Image Style="{StaticResource LogoImageStyle}" />
            </Border>
            <toolkit:DockPanel DockPanel.Style="{StaticResource LoginControlStyle}">
                <toolkit:DockPanel>
                    <StackPanel Style="{StaticResource FooterAreaStyle}">
                        <HyperlinkButton x:Name="HomeLink" NavigateUri="Home" TargetName="MainSiteFrame" Content="Home" Style="{StaticResource FooterLinksStyle}" />
                        <TextBlock Text="|" Style="{StaticResource FooterTextStyle}" />
                        <HyperlinkButton x:Name="SignupLink" NavigateUri="Signup" TargetName="MainSiteFrame" Content="Signup" Style="{StaticResource FooterLinksStyle}" />
                        <TextBlock Text="|" Style="{StaticResource FooterTextStyle}" />
                        <HyperlinkButton x:Name="PrivacyLink" NavigateUri="Privacy" TargetName="MainSiteFrame" Content="Privacy Policy" Style="{StaticResource FooterLinksStyle}" />
                        <TextBlock Text="|" Style="{StaticResource FooterTextStyle}" />
                        <HyperlinkButton x:Name="TermsLink" NavigateUri="Terms" TargetName="MainSiteFrame" Content="Terms of Service" Style="{StaticResource FooterLinksStyle}" />
                        <TextBlock Text="|" Style="{StaticResource FooterTextStyle}" />
                        <HyperlinkButton x:Name="AboutLink" NavigateUri="About" TargetName="MainSiteFrame" Content="About" Style="{StaticResource FooterLinksStyle}" />
                        <TextBlock Text="|" Style="{StaticResource FooterTextStyle}" />
                        <HyperlinkButton x:Name="ContactLink" NavigateUri="Contact" TargetName="MainSiteFrame" Content="Contact" Style="{StaticResource FooterLinksStyle}" />
                        <TextBlock Style="{StaticResource CopyrightTextStyle}">
                            <StackPanel>
                                <navigation:Frame x:Name="MainSiteFrame" UriMapper="{StaticResource UriMap}" Style="{StaticResource MainFrameAreaStyle}" />
                                <toolkit:DockPanel>
                                </toolkit:DockPanel>
                            </StackPanel>
                        </TextBlock>
                    </StackPanel>
                </toolkit:DockPanel>
            </toolkit:DockPanel>
        </toolkit:DockPanel>
    </toolkit:DockPanel>
</ScrollViewer>
</UserControl>
```

关于前面的代码有几点需要注意。首先，请注意页面的主容器是 ScrollViewer。虽然你可以依赖浏览器滚动条来滚动传统 ASP.NET 网站中的大页面，但在拥有大块流动 Silverlight 内容时，它并不总能正常工作。在承载控件的 ASPX 文件中，Silverlight 插件的宽度和高度设置为 100%。这意味着插件将填充整个可用的浏览器区域。这在 Silverlight 内容大小超过浏览器窗口可用空间之前工作得很好。因为你使用的是会拉伸以适应其内部内容的导航框架，所以你无法预先知道该内容会有多大。

通过将所有主页控件放在 ScrollViewer 中，你可以确保用户能够滚动浏览任何太大而无法在浏览器窗口中显示的 Silverlight 内容。唯一的缺点是用户现在可以看到两个滚动条，这看起来不太美观。可以通过在 FitnessTrackerPlus.aspx 页面的 HTML 和 body 标签中添加几行 CSS 代码来隐藏任何溢出，从而禁用浏览器的滚动条来解决此问题。清单 3-2 显示了更新后的 FitnessTrackerPlus.aspx 页面。

### 清单 3-2: FitnessTrackerPlus.aspx

```
<%@ Page Language="C#" AutoEventWireup="true" %>
<%@ Register Assembly="System.Web.Silverlight"
Namespace="System.Web.UI.SilverlightControls" TagPrefix="asp" %>
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Transitional//EN"
"http://www.w3.org/TR/xhtml1/DTD/xhtml1-transitional.dtd">
<html xmlns="http://www.w3.org/1999/xhtml" style="height:100%;overflow:hidden;">
<head id="Head1" runat="server">
<title>FitnessTrackerPlus</title>
</head>
<body style="height:100%;margin:0;overflow:hidden;">
<form id="Form1" runat="server" style="height:100%;">
<div style="height:100%;">
<object data="data:application/x-silverlight-2,"
type="application/x-silverlight-2" width="100%" height="100%">
<param name="source"
value="ClientBin/FitnessTrackerPlus.xap"/>
<param name="minRuntimeVersion"
value="3.0.40624.0" />
<param name="autoUpgrade"
value="true" />
</object>
<iframe id="_sl_historyFrame"
style="visibility:hidden;height:0px;width:0px;border:0px">
</iframe>
</div>
</form>
</body>
</html>
```




你现在已经拥有了 ScrollViewer 控件中的所有内容，如果运行该网站，当 Silverlight 内容大于可用视图区域时，你将能够轻松滚动。得益于 Silverlight 4 中最重要的增强功能之一，你甚至可以使用鼠标滚轮轻松滚动。在早期版本的 Silverlight 中，不支持鼠标滚轮，用户不得不使用鼠标拖动滚动条，或单击滚动条两端的箭头图标。我不知道你的情况如何，但我自从 Netscape Navigator 流行以来就再也没有这样做过。

## Silverlight 未安装

现在你已经设置好着陆页面的 XAML 代码，是时候回到主页的另一个重要区域了。该网站的初始需求之一是提供一个未安装 Silverlight 插件的用户可以访问的主页版本。你希望这个版本尽可能与 Silverlight 版本相似。这是通过在 Silverlight 对象声明中嵌入一个 HTML DIV 标签来实现的，该标签包含你希望显示给当前未安装插件的访问者的完整 HTML。以 FitnessTrackerPlus 为例，你希望提供的 HTML 与访问者安装插件后看到的内容非常相似。这应包括网站功能的简要列表、一张屏幕截图、指向补充页面的链接，当然，还有一个下载 Silverlight 插件本身的链接。以下代码显示了包含所需 HTML 代码的更新版 Silverlight 对象声明：

![](img/48bd489c833bd759ce4dd6ba5f9656fe_123_0.png)

```
<object data="data:application/x-silverlight-2,"
type="application/x-silverlight-2" width="100%" height="100%">
<param name="source" value="ClientBin/FitnessTrackerPlus.xap"/>
<param name="minRuntimeVersion" value="4.0.41108.0" />
<param name="autoUpgrade" value="true" />
<div class="silverlight_installed">
<div class="banner">
<div class="banner_left">
<asp:Image runat="server" Height="80px"
ImageUrl="~/App/Themes/Main/Images/logo.png" />
</div>
<div class="banner_right"><
</div>
<div class="clear"></div>
<div class="features">
<div class="features_left">
<asp:Image runat="server"
ImageUrl="~/App/Themes/Main/Images/screenshot.png" Width="400px" Height="300px" />
</div>
<div class="features_right">
<ul>
<li>Keep track of the your foods and exercises daily</li>
<li>Monitor common measurements</li>
<li>Easily share your journal and results with others</li>
<li>Now supporting MySpace</li>
</ul>
</div>
</div>
<p>This site requires the use of Microsoft Silverlight
technology.<br />
Microsoft Silverlight is a free and safe web plugin available from
Microsoft that assists in the creation of rich Internet applications such as
FitnessTrackerPlus.<br /> Installation is easy and takes only seconds. Just
click the Silverlight link below to get started.</p>
```

```
<a href="http://www.microsoft.com/silverlight">
<asp:Image runat="server"
ImageUrl="~/App_Themes/Main/Images/silverlight_logo.png" />
</a>
</div>
<div class="clear"></div>
<div class="footer">
<a href="FitnessTrackerPlus.aspx">Home</a> |
<a href="Privacy.aspx">Privacy Policy</a> |
<a href="Terms.aspx">Terms of Service</a> |
<a href="About.aspx">About</a>
</div>
</object>
```

## 代码片段 FitnessTrackerPlus.aspx

如果你想测试此功能，并实际查看未安装 Silverlight 时主页的外观，则无需实际卸载插件。在 Internet Explorer 8 中，只需单击“工具” -> “管理加载项”，禁用 Silverlight 插件，然后刷新页面即可。图 3-1 显示了主页的常规 Silverlight 版本，而图 3-2 显示了未安装插件的用户看到的主页。

![](img/48bd489c833bd759ce4dd6ba5f9656fe_124_0.png)

## 图 3-1

![](img/48bd489c833bd759ce4dd6ba5f9656fe_125_0.png)

## 图 3-2

## 数据库、数据访问与业务逻辑

虽然登录控件将在此处的主页上托管，但我将把与登录相关的数据库表的讨论留到以后。登录控件是一个独立的用户控件，将在介绍所需表格的章节中拥有自己的章节。除了登录控件之外，主页实际上没有什么数据库解决方案需要介绍，因为不需要其他数据库表。数据访问层和业务逻辑层也是如此，因为这个主页确实没有特定的业务对象。

## 用户界面代码隐藏

主页的代码隐藏需要处理几件事。首先，你需要处理成功登录后发生的情况。你很快就会看到，成功登录后，身份验证服务仅提供一些基本配置文件属性，而不提供完整的 UserInformation 实例。在此事件处理程序中，你需要检索当前登录用户的 UserInformation 对象。以下代码显示了登录完成后将调用的 GetUserInformation 方法：

```
private void GetUserInformation()
{
    // Retrieve the UserInformation class for the logged in user
    UserInformationContext userContext = new UserInformationContext();
    userContext.Load(userContext.GetUserQuery(WebContext.Current.User.Name),
        (GetUserCallback) =>
        {
            // Store the UserInformation in a global variable so the rest
            // of the application has access
            if (!GetUserCallback.HasError)
            {
                // Don't navigate from the main page until our global
                // variables have been setup
                // every other page requires these to be set before
                // further processing
                MainSiteFrame.Navigate(new Uri("Dashboard",
                    UriKind.Relative));
            }
        }), null);
```

## 代码片段 MainPage.aspx.cs

主页代码隐藏中需要解决的另一个问题是防止未经身份验证的用户访问仪表板页面。此时，那些发现仪表板页面直接 URL 的访问者可能会绕过登录过程。虽然此页面目前没有实际内容，但这并不改变迟早需要防止这种情况发生的事实。在传统的 ASP.NET 网站中，你可以使用 web.config 文件中的表单身份验证设置来防止匿名访问各种页面。通常，你会使用类似于以下代码的内容，以确保只有经过身份验证的用户才能访问页面：

```
<location path="Dashboard.aspx">
    <system.web>
        <authorization>
            <deny users="?" />
        </authorization>
    </system.web>
</location>
```

目前，Silverlight 没有此类机制，因此你必须手动设置一些代码来处理此问题。通过处理主站点框架上的 Navigating 事件，你可以拦截对仪表板页面的请求，并在允许导航继续之前快速检查访问者的身份验证状态。在以下代码中，Navigating 事件已得到处理，并检查了请求的 URI，以查看访问者是否正在尝试访问仪表板页面。WebContext 对象确定访问者是否经过身份验证，如果没有，则将 NavigatingCancelEventArgs 对象中可用的 Cancel 属性设置为 true。你可以将此技术重复用于稍后添加到项目中的任何其他页面，这些页面不应提供给未经身份验证的访问者。

![](img/48bd489c833bd759ce4dd6ba5f9656fe_127_0.png)

```csharp
private void MainSiteFrame_Navigating(object sender,
    NavigatingCancelEventArgs e)
{
    // Protect the following pages from anonymous access
    if (e.Uri.OriginalString.Contains("Dashboard*"))
    {
        if (!WebContext.Current.User.IsAuthenticated)
            e.Cancel = true;
        else
            LoginControl.Visibility = Visibility.Collapsed;
    }
    else if (e.Uri.OriginalString.Contains("Home*"))
    {
        // When the user logs out of the site they will navigate back to
        // the landing page so enable the login control again
        LoginControl.Visibility = Visibility.Visible;
    }
}
```

## 代码片段 MainPage.xaml.cs

主页代码隐藏中最后需要处理的一项是注册完成事件。此前，设计要求完成注册流程的用户自动登录到网站。Frame 控件提供另一个名为 Navigated 的事件，该事件在页面导航完成时触发。当访问者到达注册页面时，将触发此事件，从而提供一个机会来挂钩注册完成事件的事件处理程序。以下代码展示了如何利用这两个事件，让新注册的用户自动登录到网站：

![](img/48bd489c833bd759ce4dd6ba5f9656fe_127_1.png)

```csharp
private void MainSiteFrame_Navigated(object sender, NavigationEventArgs e)
{
    if (e.Uri.OriginalString.Contains("Signup*"))
    {
        // If the visitor has navigated to the Signup page you need to hook
        // into the SignupComplete event so that the user can be logged
        // in automatically creating a new account. An instance of
        // the Signup page is available in the NavigationEventArgs so you
        // can easily hookup a listener for the event.
        FitnessTrackerPlus.Views.Signup signupPage = e.Content as
        FitnessTrackerPlus.Views.Signup;

        signupPage.SignupComplete += (s, ev) =>
        {
            WebContext.Current.Authentication.Login(new
            LoginParameters(ev.NewUser.email_address, ev.NewUser.password),
            (LoginCompleteCallback) =>
            {
```





GetUserInformation();
        );
        });
    }
}
```

Code snippet MainPage.xaml.cs

## 主页视图

当登录页面首次加载时，主导航框架被设置为显示 HomeView.xaml 页面。此页面的唯一角色是显示应用程序的屏幕截图以及网站提供的功能列表。除此之外，此控件没有太多内容。

### 用户界面

主页视图的用户界面非常简单，只是一个屏幕截图和一个功能要点的 StackPanel。此时，屏幕截图是空白的，直到下一章之后你添加了一个可用的营养日志后，才能查看有意义的屏幕。除了功能列表和屏幕截图之外，还有一个大按钮可引导用户前往注册页面。清单 3-3 显示了主页视图页面所需的完整 XAML 代码：

![](img/48bd489c833bd759ce4dd6ba5f9656fe_128_0.png)

### 清单 3-3：Home.xaml

```
<navigation:Page x:Class="FitnessTrackerPlus.HomePage"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    xmlns:lns="clr-namespace:System.Windows.Controls;assembly=System.Windows.Controls.Navigation"
    xmlns:controls="clr-namespace:System.Windows.Controls;assembly=System.Windows.Controls"
    xmlns:toolkit="clr-namespace:System.Windows.Controls;assembly=System.Windows.Controls.Toolkit"
    Title="FitnessTrackerPlus-Online Fitness Tracking Powered By Silverlight">
    <navigation:Page.Resources>
        <Style x:Key="FeatureTextStyle" TargetType="TextBlock">
            <Setter Property="FontFamily" Value="Trebuchet MS" />
            <Setter Property="FontSize" Value="16" />
            <Setter Property="Margin" Value="0,0,0,5" />
            <Setter Property="TextAlignment" Value="Right" />
        </Style>
        <Style x:Key="SignUpButtonStyle" TargetType="Button">
            <Setter Property="HorizontalAlignment" Value="Right" />
            <Setter Property="Margin" Value="0,20,0,0" />
            <Setter Property="FontSize" Value="20" />
            <Setter Property="Padding" Value="0" />
            <Setter Property="Cursor" Value="Hand" />
        </Style>
        <Style x:Key="SignUpButtonImageStyle" TargetType="Image">
            <Setter Property="Source" Value="/Images/signup.png" />
            <Setter Property="Stretch" Value="Fill" />
            <Setter Property="Width" Value="150" />
            <Setter Property="Height" Value="60" />
        </Style>
        <Style x:Key="HomePanelStyle" TargetType="toolkit:DockPanel">
            <Setter Property="LastChildFill" Value="True" />
        </Style>
        <Style x:Key="ScreenshotImageStyle" TargetType="Image">
            <Setter Property="Source" Value="/Images/screenshot.png" />
            <Setter Property="HorizontalAlignment" Value="Left" />
            <Setter Property="Width" Value="400" />
            <Setter Property="Height" Value="300" />
            <Setter Property="Stretch" Value="Fill" />
            <Setter Property="VerticalAlignment" Value="Top" />
            <Setter Property="Margin" Value="10,0" />
        </Style>
        <Style x:Key="FeaturePanelStyle" TargetType="StackPanel">
            <Setter Property="toolkit:DockPanel.Dock" Value="Right" />
            <Setter Property="Margin" Value="10,30,10,0" />
        </Style>
    </navigation:Page.Resources>
    <toolkit:DockPanel Style="{StaticResource HomePanelStyle}">
        <Image Style="{StaticResource ScreenshotImageStyle}" />
        <StackPanel Style="{StaticResource FeaturePanelStyle}">
            <TextBlock Text="• Keep track of your foods and exercises daily" Style="{StaticResource FeatureTextStyle}" />
            <TextBlock Text="• Monitor your common measurements" Style="{StaticResource FeatureTextStyle}" />
            <TextBlock Text="• Easily share your journal and results with others" Style="{StaticResource FeatureTextStyle}" />
            <TextBlock Text="• Now supporting MySpace" Style="{StaticResource FeatureTextStyle}" />
            <Button x:Name="SignupButton" Style="{StaticResource SignupButtonStyle}">
                <Button.Content>
                    <Image Style="{StaticResource SignupButtonImageStyle}" />
                </Button.Content>
            </Button>
        </StackPanel>
    </toolkit:DockPanel>
</navigation:Page>
```

## 数据库、数据访问、业务逻辑

与主页一样，主页视图控件不直接与任何业务对象或数据库表交互，因此没有针对数据库、数据访问和业务逻辑层的解决方案可供讨论。

## 用户界面代码隐藏

主页视图的代码隐藏非常简单；你只需要一个注册按钮的事件处理程序来导航到用户注册页面。清单 3-4 显示了主页视图页面的代码隐藏：

### 清单 3-4：Home.xaml.cs

```
using System;
using System.Windows.Controls;
namespace FitnessTrackerPlus
{
    public partial class HomePage : Page
    {
        public HomePage()
        {
            InitializeComponent();
            SignupButton.Click += (s, e) =>
            {
                this.NavigationService.Navigate(new
                Uri("Signup", UriKind.Relative));
            };
        }
    }
}
```

由于你无法从此控件访问主站点框架，必须使用 NavigationService 实例来执行导航。所有 Page 控件都可以访问此服务，所发生的只是将导航委托给父框架控件。你可以尝试获取父框架的实例并调用其 Navigate 方法，但导航框架为 Page 控件提供了对此服务的轻松访问，这比尝试保持引用或向上遍历可视控件树要干净得多。

## 用户注册

好了，既然你已经有了一个可用的主页以及导航到补充页面的能力，现在需要添加注册新用户的功能。仅仅因为你正在开发 Silverlight 应用程序，并不意味着你必须放弃 ASP.NET 提供的成员资格、配置文件、角色和身份验证服务的强大功能。新的 WCF RIA Services 平台为所有这些服务提供了紧密集成，甚至添加了一组强大的验证设置，可以大幅减少创建功能齐全的用户注册系统所需的代码量。

### 用户界面

在上一章中，我介绍了一种名为 DataForm 的新 Silverlight 控件，它使创建数据录入表单比以往任何时候都更容易。对于用户注册页面，使用 DataForm 来自动为你创建用户界面，这不足为奇。DataForm 只需要将一个空对象设置为其 CurrentItem 属性，控件就会处理其余部分。清单 3-5 显示了 DataForm 的声明，以及用于电子邮件地址、密码和安全信息的一些自定义字段。

### 清单 3-5：Signup.xaml

```
<navigation:Page x:Class="FitnessTrackerPlus.Views.Signup"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    xmlns:navigation="clr-namespace:System.Windows.Controls;assembly=System.Windows.Controls.Navigation"
    xmlns:fitnesstrackerplus="clr-namespace:FitnessTrackerPlus.Controls"
    xmlns:dataform="clr-namespace:System.Windows.Controls.Data;assembly=System.Windows.Controls.Data.Input"
    xmlns:System_Windows_Controls="clr-namespace:System.Windows.Controls;assembly=System.Windows.Controls"
    Title="FitnessTrackerPlus-Signup">
    <navigation:Page.Resources>
        <Style x:Key="SignupGridStyle" TargetType="Grid">
            <Setter Property="HorizontalAlignment" Value="Center" />
        </Style>
        <Style x:Key="UserRegistrationFormStyle" TargetType="dataform:DataForm">
            <Setter Property="AutoGenerateFields" Value="False" />
            <Setter Property="AutoEdit" Value="True" />
            <Setter Property="CommandButtonsVisibility" Value="None" />
            <Setter Property="Header" Value="Just fill out the form below to get started with your own journal." />
        </Style>
        <Style x:Key="RegisterButtonStyle" TargetType="Button">
            <Setter Property="Content" Value="Create My Journal" />
            <Setter Property="HorizontalAlignment" Value="Right" />
            <Setter Property="VerticalAlignment" Value="Top" />
            <Setter Property="Margin" Value="0,0,0,0" />
        </Style>
    </navigation:Page.Resources>
    <Grid Style="{StaticResource SignupGridStyle}">
        <Grid.RowDefinitions>
            <RowDefinition />
            <RowDefinition />
        </Grid.RowDefinitions>
        <Grid.ColumnDefinitions>
            <ColumnDefinition />
        </Grid.ColumnDefinitions>
        <dataform:DataForm x:Name="UserRegistration" Style="{StaticResource UserRegistrationFormStyle}" Grid.Row="0">
            <dataform:DataForm.EditTemplate>
                <StackPanel>
                    <dataform:DataField>
                        <TextBox Text="{Binding email_address, Mode=TwoWay}" />
                    </dataform:DataField>
                    <dataform:DataField>
                        <fitnesstrackerplus:PasswordControl PasswordText="{Binding password, Mode=TwoWay}" />
                    </dataform:DataField>
                    <dataform:DataField>
                        <fitnesstrackerplus:PasswordControl PasswordText="{Binding confirm_password, Mode=TwoWay}" />
                    </dataform:DataField>
                </StackPanel>
            </dataform:DataForm.EditTemplate>
        </dataform:DataForm>
    </Grid>
</navigation:Page>
```





```xaml
Mode="TwoWay") */>
    <TextBox Text="{Binding security_question,
    </dataform:DataField>
    <dataform:DataField>
    <TextBox Text="{Binding security_answer,
    Mode="TwoWay") */>
    </dataform:DataField>
    </StackPanel>
    </DataTemplate>
    </dataform:DataForm.EditTemplate>
    </dataform:DataForm>
    <Button x:Name="Register" Grid.Row="1" Styles="{StaticResource
    RegisterButtonStyle}" />
    </Grid>
</navigation:Page>
```

查看这段代码时，你应该注意到，我没有自动生成表单，而是决定向你展示如何稍微自定义外观。通过将 AutoGenerateFields 属性设置为 False，你可以使用简单的 DataTemplates 来重写每个字段的外观。双向绑定用于确保在各个文本框中输入的值会自动保存回 CurrentItem 当前所指向的 UserInformation 对象实例。然而，在此情况下创建自定义字段还有另一个原因，它与 PasswordBox 控件的使用有关。由于你将在用户注册期间收集密码，你可能会认为可以简单地将该字段绑定到 PasswordBox，一切就会正常工作。不幸的是，你不允许将值绑定到 PasswordBox 的 Password 属性，因此尝试使用默认字段生成对于 FitnessTrackerPlus 用户注册场景将不起作用。相反，必须使用包含 PasswordBox 的单独用户控件来执行绑定。

通过使用 DataFormTemplateField，你可以向 DataForm 添加几乎任何类型的控件，而这正是你将要做的，以解决密码绑定问题。如果你尝试使用新的 WCF RIA Services 业务应用程序模板创建项目，那么自动生成的代码将在其示例应用程序中解决该问题。你需要做的是向 Silverlight 项目添加一个新的 UserControl 并将其命名为 PasswordControl。通过添加名为 PasswordText 的依赖属性，你可以轻松地在 DataForm 中使用 UserInformation 对象的 password 属性绑定到该值。清单 3-6 显示了 PasswordControl 的 XAML 声明。

### Listing 3-6: PasswordControl.xaml

```xaml
<UserControl x:Class="FitnessTrackerPlus.Controls.PasswordControl"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml" >
    <Grid>
    <PasswordBox x:Name="PasswordValue" />
    </Grid>
</UserControl>
```

通常，我会推迟对代码隐藏逻辑的讨论，但由于 `PasswordControl` 是 Signup 页面用户界面的组成部分，因此将在此处讨论。在代码隐藏中，你将创建依赖属性，并确保当控件失去焦点时，内部 `PasswordBox` 的 `Password` 属性已设置。因为 `DataForm` 为 `PasswordControl` 设置了双向绑定，当触发 `LostFocus` 事件时，`PasswordText` 依赖属性的值将存储回 `DataForm` 实例。清单 3-7 显示了代码隐藏逻辑以及 `LostFocus` 事件处理程序。

### Listing 3-7: PasswordControl.xaml.cs

```csharp
using System.Windows;
using System.Windows.Controls;

namespace FitnessTrackerPlus.Controls
{
    public partial class PasswordControl : UserControl
    {
        public static readonly DependencyProperty PasswordTextProperty =
            DependencyProperty.Register("PasswordText", typeof(string),
            typeof(PasswordControl), null);

        public PasswordControl()
        {
            InitializeComponent();

            this.LostFocus += (s, e) =>
            {
                this.PasswordText = PasswordValue.Password;
            };
        }

        public string PasswordText
        {
            get { return base.GetValue(PasswordTextProperty).ToString(); }
            set { base.SetValue(PasswordTextProperty, value); }
        }
    }
}
```

## 数据库

使用 ASP.NET 成员服务时，你可以轻松选择使用默认的成员数据库。此默认数据库解决方案为默认提供程序的正确运行提供了所有必要的表。你可以直接使用这些表，但很多时候，你可能已经拥有用于处理用户注册的数据库表，这些表与 ASP.NET 提供的不同。在前面讨论的数据库设计中，你已经看到 FitnessTrackerPlus 使用的是与标准 ASP.NET 成员解决方案可用的完全不同的一组数据库表。

我之所以选择这个方案，有多种原因，其中一个重要原因是为了让你轻松了解如何使用 WCF RIA Services 创建和使用自定义 Role、Membership 和 Profile 提供程序。该数据库解决方案包括 users、user_roles、profiles 和 roles 表，以及一个附加表，该表提供各种账户类型，你将在以后需要向网站添加高级功能时使用。这些表是使用 SQL Server Express Management Studio 的表设计功能创建的。图 3-3 显示了用户注册表的数据库图。

![](img/48bd489c833bd759ce4dd6ba5f9656fe_134_0.png)

## 数据访问

使用 LINQ to SQL 创建数据访问类相对简单：

- 1. 向项目添加一个新的 LINQ to SQL 类文件并将其命名为 Users.dbml。
- 2. 将 users、roles、user_roles、profiles 和 account_types 表拖动到设计视图中。
- 3. 生成 ASP.NET 项目。

生成项目时，LINQ to SQL 运行时将生成数据访问类或实体来表示所有数据库表对象。生成的实体类位于 Users.designer.cs 文件中。我不会在此列出自动生成的代码，但如果你查看它，你会看到为每个表生成了带有所有列属性的实体。出于个人偏好，并且为了不将生成的 LINQ to SQL 用户实体与内置 ASP.NET 成员类中的实体混淆，我将用户实体重命名为 UserInformation。我发现如果实体遵循 Pascal 命名约定，则更容易使用。正如你将看到的，本书中生成的所有 LINQ to SQL 类都已重命名以反映这一点。图 3-4 显示了用户注册表的 LINQ to SQL 设计视图。

![](img/48bd489c833bd759ce4dd6ba5f9656fe_135_0.png)

图 3-4

## 业务逻辑

用户注册功能的业务逻辑可以分解为几个领域：

- 1. 创建一个名为 UserInformationService 的新 DomainService，用于处理对 users 表的 CRUD 操作。此服务必须使用之前由 LINQ to SQL 生成的 UserInformation 实体类。
- 2. 创建 Membership、Role 和 Profile 提供程序的自定义实现，WCF RIA Services AuthenticationService 类和你正在创建的新 UserInformationService 都将使用这些实现。

## 用户信息服务

在上一章中，你了解了 WCF RIA Services 框架如何提供一个名为 DomainService 的新类，该类将数据公开给 Silverlight 客户端并提供基本 Web 服务操作。你将为 FitnessTrackerPlus 创建的第一个服务是 UserInformationService。通常，在创建 DomainService 类时，你将使用一些自动生成的 CRUD 方法。然而，对于此 UserInformationService，你需要以略有不同的方式做一些事情。因为此服务需要直接与 ASP.NET 自定义成员提供程序交互，所以它将与你在实现 FitnessTrackerPlus 过程中创建的一些其他服务略有不同。要开始：

- 1. 在 ASP.NET 项目中创建一个名为 Services 的新目录。此文件夹将包含项目中创建的所有 WCF RIA Services。





- 2. 右键单击该文件夹并向项目添加新项。使用新的域服务类项模板，你将创建一个名为 UserInformationService 的新服务。请务必从下拉列表中选择 UsersDataContext，并选中“为元数据生成关联类”选项，如图 3-5 所示。

### 图 3-5

- 3. 创建服务后，你需要添加两个新方法：

  - 第一个方法应命名为 CreateUser。由于此方法不遵循 WCF RIA Services 使用的命名方案，你需要在方法声明上方添加 [Invoke] 特性，以便将其公开给 Silverlight 客户端。此服务方法将与 ASP.NET MembershipProvider 类中可用的 CreateUser 方法具有完全相同的方法签名。此方法本质上是一个代理方法，用于调用你将要创建的自定义 MembershipProvider 类。如果在创建新用户帐户期间发生任何错误，你将把错误消息封装在 DomainException 中，以便 Silverlight 客户端可以用它向用户报告错误。

  - 所需的第二个方法将在用户成功登录网站后由 Silverlight 客户端使用。该方法将命名为 GetUser，它将简单地使用自定义 MembershipProvider 类来返回用户对应的 UserInformation 类的实例。该实例将包含 users 表中可用的所有字段，以防客户端需要它们。由于此方法遵循 WCF RIA Services 的命名约定，它以查询操作的形式提供给 Silverlight 客户端。

如你所见，WCF RIA Services 身份验证服务确实会返回 User 对象，但它不包含来自自定义 users 表的任何数据。它只会返回包含用户名和配置文件属性等内容的对象。虽然这些很有用，但你可能有时需要访问 users 表中的其他字段，这就是创建此额外 GetUser 操作的原因，它返回所有这些附加信息。清单 3-8 显示了包含 CreateUser 和 GetUser 方法的 UserInformationService 类的更新版本。

> 请注意，因为你正在实现自定义 MembershipProvider 类，所以不能直接使用静态 Membership.Provider 实例，而必须先将其转换为自定义 FitnessTrackerPlus.Web.Providers.MembershipProvider 类。如果不添加此转换，则不会使用你的自定义提供程序方法实现，而是会得到默认的 MembershipProvider 行为。

### 清单 3-8: UserInformationService.cs

```csharp
using System.Web.Ria;
using System.Web.Security;
using System.Web.DomainServices;
using System.Web.DomainServices.Providers;
using FitnessTrackerPlus.Web.Data;

namespace FitnessTrackerPlus.Web.Services
{
    [EnableClientAccess()]
    public class UserInformationService : LinqToSqlDomainService<UsersDataContext>
    {
        private FitnessTrackerPlus.Web.Providers.MembershipProvider
            provider = Membership.Provider as
            FitnessTrackerPlus.Web.Providers.MembershipProvider;

        [Invoke]
        public void CreateUser(string username, string password, string
            email, string passwordQuestion, string passwordAnswer)
        {
            MembershipCreateStatus status;
            UserInformation createdUser = provider.CreateUser(username,
                password, email, passwordQuestion, passwordAnswer, true, null, out status) as
                UserInformation;

            if (status != MembershipCreateStatus.Success)
                throw new DomainException(status.ToString());
        }

        public UserInformation GetUser(string email)
        {
            return provider.GetUser(email, true) as UserInformation;
        }
    }
}
```

## 用户信息服务元数据

新 WCF RIA Services 平台最强大的功能之一是通过使用元数据文件支持客户端验证。当你生成类似于 UserInformationService 类的新 DomainService 类时，可以选择自动生成关联元数据。这个可选的元数据文件允许你为类的任何公共属性指定基于特性的验证。有几个可用的特性，允许你指定各种验证方面，例如标记必需属性、字段长度，甚至正则表达式。表 3-8 显示了你可以使用的所有可能验证特性。

### 表 3-8: WCF RIA Services 验证特性

| 验证特性 | 说明 |
| :--- | :--- |
| [Required] | 在将更改保存到实体之前，字段必须具有值。 |
| [RegularExpression()] | 允许你针对正则表达式对指定属性执行验证。 |
| [StringLength] | 支持为属性值设置最小和最大字符数。 |
| [DataType] | 为属性提供额外的类型信息。 |
| [Range] | 允许你为属性指定有效的范围值。 |
| [Custom] | 为指定属性的自定义验证方法提供一种机制。 |

利用此新功能最强大的方法之一是将其与 Silverlight 客户端上的 DataForm 控件结合使用。当你使用具有指定元数据验证规则的实体时，DataForm 将自动针对其 CurrentItem 对象执行验证并显示任何验证错误。图 3-6 显示了提供了无效密码长度的用户注册 DataForm。

至于向 UserInformationService 添加元数据验证规则，你需要确保：

- 使用有效的电子邮件地址。
- 密码至少为六个字符。
- 安全问题和答案少于 256 个字符。
- 所有这些字段都是注册所必需的。

### 图 3-6

清单 3-9 显示了 UserInformationService 的元数据验证规则。

```csharp
using System;
using System.ComponentModel.DataAnnotations;
using System.Web.Security;

#pragma warning disable 649 // disable compiler warnings about unassigned fields

namespace FitnessTrackerPlus.Web.Data
{
    [MetadataTypeAttribute(typeof(UserInformation.UserInformationMetadata))]
    public partial class UserInformation : MembershipUser
    {
        internal sealed class UserInformationMetadata
        {
            private UserInformationMetadata()
            {
            }

            public int account_type;
            public DateTime created_date;
            public bool disabled;

            [Required]
            [DisplayName("Email Address")]
            [RegularExpression("^(([\\w-]+\\.)+[\\w-]+|([a-zA-Z]{2}|\\d{1,3})(\\.\\d{1,3}){3})$", ErrorMessage = "Invalid email address")]
            public string email_address;

            public int id;

            [RegularExpression("^\\d{1,3}\\.\\d{1,3}\\.\\d{1,3}\\.\\d{1,3}$", ErrorMessage = "Invalid ip address")]
            public string ip_address;

            public Nullable<DateTime> last_login_date;
            public bool locked;
            public Nullable<DateTime> locked_date;
            public bool online;

            [Required]
            [DisplayName("Password")]
            [StringLength(256, MinimumLength = 6, ErrorMessage = "Password must be at least 6 characters")]
            public string password;

            [Required]
            [DisplayName("Security Question")]
            [StringLength(256, ErrorMessage = "Security question may not exceed 256 characters")]
            public string security_question;

            [Required]
            [DisplayName("Security Answer")]
            [StringLength(256, ErrorMessage = "Security answer may not exceed 256 characters")]
            public string security_answer;

            [StringLength(100)]
            public string username;
        }
    }
}

#pragma warning restore 649 // re-enable compiler warnings about unassigned fields





这如何工作？在元数据文件中添加所需的验证特性后，WCF RIA Services 框架确保这些验证规则会自动复制到对象的客户端版本。你可能还记得上一章提到，当你构建带有 WCF RIA Services 支持的项目时，框架会生成服务器端业务对象的客户端版本，它们位于 Silverlight 项目 Generated_Code 文件夹中隐藏的 “.g.cs” 文件中。如果你仔细检查在 FitnessTrackerPlus Silverlight 项目中生成的 FitnessTrackerPlus.Web.g.cs 文件，你会发现你在元数据文件中声明的所有验证特性也已传播到对象的客户端版本。例如，在以下代码中，FitnessTrackerPlus.Web.g.cs 文件中的 email_address 属性包含与服务器端版本中声明的相同的 [Required]、[StringLength] 和 [RegularExpression] 特性。

![](img/48bd489c833bd759ce4dd6ba5f9656fe_141_0.png)

```csharp
[DataMember()]
[Display(Name="Email Address:")]
[RegularExpression(@"^((\w+[-.+]*\w+)*@(\w+[-.]*\w+)*\.\w+[-.]*\w+)*$",
ErrorMessage="Invalid email address")]
[StringLength(256)]
public string email_address
{
    get
    {
        return this._email_address;
    }
    set
    {
        if ((this._email_address != value))
        {
            this.ValidateProperty("email_address", value);
            this.OnEmail_addressChanging(value);
            this._email_address = value;
            this.RaiseDataMemberChanged("email_address");
            this.OnEmail_addressChanged();
        }
    }
}
```

代码片段 FitnessTrackerPlus.Web.g.cs

请注意，在 email_address 属性的 set 方法中，会调用 ValidateProperty 方法。这正是触发 WCF RIA Services 框架检查任何验证特性并报告规则违规情况的原因。

你还需要注意的另一个元素是将元数据与 DataForm 控件结合使用的威力。如果你再次快速查看使用 DataForm 控件的用户注册表单，你会发现仅为自定义 DataField 模板声明了 TextBox 控件。以下是再次显示的声明。

```
<dataform:DataForm x:Name="UserRegistration" Style="{StaticResource
UserRegistrationFormStyle}" Grid.Row="0">
    <dataform:DataForm.EditTemplate>
        <DataTemplate>
            <StackPanel>
                <dataform:DataField>
                    <TextBox Text="{Binding email_address, Mode=TwoWay}" />
                </dataform:DataField>
                <dataform:DataField>
                    <fitnesstrackerplus:PasswordControl PasswordText="{Binding
password, Mode=TwoWay}" />
                </dataform:DataField>
                <dataform:DataField>
                    <TextBox Text="{Binding security_question,
Mode=TwoWay}" />
                </dataform:DataField>
                <dataform:DataField>
                    <TextBox Text="{Binding security_answer, Mode=TwoWay}" />
                </dataform:DataField>
            </StackPanel>
        </DataTemplate>
    </dataform:DataForm.EditTemplate>
</dataform:DataForm>
```

代码片段 Signup.xaml

现在，由于 TextBox 控件绑定到空 UserInformation 对象的属性，DataForm 不仅检查元数据中的任何验证特性，还检查 [Display] 特性。这个可选特性会告诉 DataForm 控件在 TextBox 控件本身旁边放置什么文本。这就是为什么你最终会得到一个外观精美的数据录入表单，如图 3-7 所示，而无需实际声明任何相应的 TextBlock 或 Label 控件。在这种情况下，Email Address、Password、Security Question 和 Security Answer 文本取自元数据文件中每个属性的 [Display] 特性。

![](img/48bd489c833bd759ce4dd6ba5f9656fe_142_0.png)

图 3-7

在开发 FitnessTrackerPlus 的过程中，你会发现，对于 DomainService 暴露的几乎每个实体，你都会添加额外的元数据验证规则，在某些情况下甚至会添加自定义验证方法。

## FitnessTrackerPlus MembershipProvider

要创建自定义 Membership 提供程序，你首先需要在 ASP.NET 项目的 Providers 文件夹中添加一个新类，并将其命名为 MembershipProvider。所有 ASP.NET 自定义 Membership 提供程序都必须继承自 System.Web.Security.MembershipProvider 类。你的自定义类必须重写此类中的多个抽象方法。虽然你必须在自定义类中声明这些方法，但你可以通过抛出 NotImplementedException 而不是实际方法声明来实现你不需要的方法。由于你完全控制此自定义提供程序的使用方式，你只需实现 FitnessTrackerPlus 特别使用的少数必需抽象方法即可。这些方法包括 ValidateUser、GetUser、GetUserNameByEmail、CreateUser 和 Initialize。

MembershipProvider 基类具有多个充当属性的常见用户注册设置。这些设置包括最小密码长度、密码检索功能、唯一电子邮件要求、密码格式等。通常，当你创建自定义提供程序时，你会重写这些属性并返回适合你特定应用程序需求的适当值。以下代码显示了为 FitnessTrackerPlus 重写的 MembershipProvider 属性：

![](img/48bd489c833bd759ce4dd6ba5f9656fe_143_0.png)

```csharp
private int minRequiredPasswordLength = 6;
private string applicationName = "FitnessTrackerPlus";

#region Public Properties

public override string ApplicationName
{
    get { return applicationName; }
    set { applicationName = value; }
}

public override int MaxInvalidPasswordAttempts
{
    get { throw new NotImplementedException(); }
}

public override int PasswordAttemptWindow
{
    get { throw new NotImplementedException(); }
}

public override int MinRequiredPasswordLength
{
    get { return minRequiredPasswordLength; }
}

public override bool RequiresQuestionAndAnswer
{
    get { return true; }
}

public override bool RequiresUniqueEmail
{
    get { return true; }
}

public override bool EnablePasswordReset
{
    get { return true; }
}

public override bool EnablePasswordRetrieval
{
    get { return false; }
}

public override int MinRequiredNonAlphanumericCharacters
{
    get { return 0; }
}

public override MembershipPasswordFormat PasswordFormat
{
    get { return MembershipPasswordFormat.Hashed; }
}

public override string PasswordStrengthRegularExpression
{
    get { throw new NotImplementedException(); }
}

public override string Name
{
    get
    {
        return base.Name;
    }
}
#endregion
```

你返回的值代表 ASP.NET Membership 引擎在用户注册期间使用的默认值。你也可以在 web.config 文件中重写这些值，以配置 ASP.NET 使用你的自定义 MembershipProvider 类。以下代码显示了 FitnessTrackerPlus 自定义 MembershipProvider 类的 web.config 声明，以及对 minRequiredPasswordLength 属性的重写，该重写强制最小密码长度为八个字符。

```
<membership defaultProvider="FitnessTrackerPlusMembershipProvider">
    <providers>
        <clear />
        <add name="FitnessTrackerPlusMembershipProvider"
             type="FitnessTrackerPlus.Web.Providers.MembershipProvider"
             minRequiredPasswordLength="6" />
    </providers>
</membership>
```

web.config 中指定的 minRequiredPasswordLength 值不会自动传播到自定义提供程序。为了让你的自定义提供程序获取此值，你需要实现 Initialize 方法。该方法传递一个 NameValueCollection 对象，你可以使用它来获取在 web.config 中设置的任何重写值。在以下代码中，NameValueCollection 对象会被检查 minRequiredPasswordLength 实例。如果存在，则 web.config 文件中的值将覆盖内部变量：

![](img/48bd489c833bd759ce4dd6ba5f9656fe_145_0.png)

```csharp
public override void Initialize(string name,
    System.Collections.Specialized.NameValueCollection config)
{
    if (config == null)
        throw new ArgumentNullException("Provider configuration");

    // Initialize base class
    base.Initialize(name, config);

    // Setup default values
    if (config["minRequiredPasswordLength"] != null)
    {
        if (!String.IsNullOrEmpty(
            config["minRequiredPasswordLength"]).ToString()))
            minRequiredPasswordLength =
            Convert.ToInt32(config["minRequiredPasswordLength"]);
    }
}
```

代码片段 MembershipProvider.cs

你需要在此自定义提供程序中实现的下一个方法是 CreateUser 方法。在此方法中，你必须执行设计要求的几件事。你创建自定义 MembershipProvider 类的主要原因之一是，你不想强迫用户想出一个唯一的用户名。相反，你希望使用电子邮件地址作为主登录密钥。默认的 MembershipProvider 实现要求其大多数方法使用用户名属性。通过创建自定义提供程序，你可以将这些更改为使用电子邮件地址。然而，当你涉及公共日记功能时，你仍然需要一个用户名，因为你希望唯一 URL 采用使用用户名而非完整电子邮件地址的格式。鉴于此，你需要使用设计中早先创建的算法，以确保在注册期间为每个用户也创建一个唯一的用户名。这涉及将电子邮件地址的第一部分与数据库中创建记录后可用的唯一标识字段相结合。在以下代码中，你会看到 UserInformationService 被用来为用户在数据库中创建新条目。创建用户后，ID 字段变得有效，并用于生成有效的用户名。接下来，用户被添加到基本 “user” 角色，该角色在本书后面会用到。最后，将默认主题添加到用户的个人资料中：

![](img/48bd489c833bd759ce4dd6ba5f9656fe_145_1.png)

```csharp
public override MembershipUser CreateUser(string username, string password,
string email, string passwordQuestion, string passwordAnswer, bool isApproved,
object providerUserKey, out MembershipCreateStatus status)
{
```





```csharp
try
{
    // Check for valid email address
    if (String.IsNullOrEmpty(email))
        throw new MembershipException(MembershipCreateStatus.InvalidEmail);

    // Check to see if this email address already exists
    if (!String.IsNullOrEmpty(GetUserNameByEmail(email)))
        throw new MembershipException(MembershipCreateStatus.DuplicateEmail);

    // Check to see if this user already exists
    if (GetUser(email, false) != null)
        throw new MembershipException(MembershipCreateStatus.DuplicateUserName);

    // Check password length
    if (String.IsNullOrEmpty(password) || password.Length < minRequiredPasswordLength)
        throw new MembershipException(MembershipCreateStatus.InvalidPassword);

    // Check security question and answer
    if (String.IsNullOrEmpty(passwordQuestion))
        throw new MembershipException(MembershipCreateStatus.InvalidQuestion);

    if (String.IsNullOrEmpty(passwordAnswer))
        throw new MembershipException(MembershipCreateStatus.InvalidAnswer);

    // At this point all validation checks have passed so create a
    // new user object
    // and ensure that the password is encrypted using one-way SHA1
    // encryption
    UserInformation newUser = new UserInformation
    {
        email_address = email,
        password = FormsAuthentication.HashPasswordForStoringInConfigFile(password, "SHA1"),
        locked = false,
        create_date = DateTime.Now,
        account_type = (int)AccountTypes.BASIC,
        security_question = passwordQuestion,
        security_answer = FormsAuthentication.HashPasswordForStoringInConfigFile(passwordAnswer, "SHA1")
    };

    context.UserInformations.InsertOnSubmit(newUser);
}
context.SubmitChanges();

// Update the username to reflect the first part of email address and
// current id
// This username is only going to be used in the forums and to create a
// friendly url to a public journal

newUser.userName = String.Format("{0}({1})", newUser.email_address.Substring(0, newUser.email_address.IndexOf("@")),
    newUser.id.ToString());

context.SubmitChanges();

// Before leaving we still need to add the user to the site user role
Roles.AddUserToRole(newUser.email_address, "user");

// Finally create a profile entry for the new user with a default
// theme selection
userProfile.Profiles.Add(new Profile { current_theme = "ShinyBlue",
    user_id = newUser.id });
context.SubmitChanges();

status = MembershipCreateStatus.Success;
return newUser;
}
catch (MembershipException ex)
{
    status = ex.status;
}
catch (Exception)
{
    status = MembershipCreateStatus.ProviderError;
}

return null;
}
```

### 代码片段 MembershipProvider.cs

前面代码中还要注意的一点是使用了 HashPasswordForStoringInConfigFile 方法。这个实用函数在 FormsAuthentication 类中可用，它提供了一种简单的方法来生成设计所要求的 SHA1 单向加密密码。

一旦在 MembershipProvider 中提供了创建新用户的功能，你就需要重写 ValidateUser 方法，以确保登录使用电子邮件地址而不是用户名正常工作。在以下代码中，LINQ 查询会验证传入的电子邮件地址和密码。再次说明，HashPasswordForStoringInConfigFile 辅助方法会将传入的明文密码与实际存储在数据库中的哈希密码进行比较。

![](img/48bd489c833bd759ce4dd6ba5f9656fe_148_0.png)

```csharp
public override bool ValidateUser(string username, string password)
{
    try
    {
        UserInformation currentUser = context.UserInformations.Where(e =>
            e.email_address == username &&
            e.password == FormsAuthentication.HashPasswordForStoringInConfigFile(password,
            "SHA1") && e.disabled == false).SingleOrDefault();
        if (currentUser == null)
            return true;
    }
    catch (Exception)
    {
    }
    return false;
}
```

### 代码片段 MembershipProvider.cs

使用 WCF RIA Services AuthenticationService 的一个好处是，在对用户进行身份验证时，它会在内部调用你自定义的 ValidateUser 实现。除此之外，你不需要做任何额外工作，只需在 web.config 的 Membership 部分中让 ASP.NET 引擎了解你的自定义提供程序即可。

## FitnessTrackerPlus RoleProvider

FitnessTrackerPlus 最初将提供两个角色：admin 和 user。每个访问用户注册页面的用户都会被添加到 user 角色中。稍后，你可能决定添加某种管理页面来帮助管理现有用户。在这种情况下，你希望将对该页面以及任何服务的访问权限仅限于 admin 角色。包含的 FitnessTrackerPlus 数据库中已经创建了一个 admin 帐户，所有默认食物、锻炼和测量值都与此帐户关联。与自定义 Membership 提供程序的情况一样，FitnessTrackerPlus RoleProvider 类必须继承自 System.Web.Security 命名空间中的一个基类。在这里，它出人意料地名为 RoleProvider。

与处理 MembershipProvider 时一样，你需要通过更新 web.config 文件并将其指向自定义 RoleProvider 类，来配置 ASP.NET 运行时以使用你的自定义角色提供程序。以下代码显示了 web.config 文件中必要的添加内容，用于将 ASP.NET 运行时指向 FitnessTrackerPlus.Web.Providers.RoleProvider 类：

![](img/48bd489c833bd759ce4dd6ba5f9656fe_148_1.png)

```xml
<roleManager enabled="true" defaultProvider="FitnessTrackerPlusRoleProvider">
    <providers>
        <clear />
        <add name="FitnessTrackerPlusRoleProvider"
            type="FitnessTrackerPlus.Web.Providers.RoleProvider" />
    </providers>
</roleManager>
```

### 代码片段 web.config

自定义提供程序中需要实现多种方法和属性。不过，你真正想要专注于两个重要方法：GetRolesForUser 和 AddUsersToRoles。当 AuthenticationService 执行有效登录并请求用户所属的任何角色时，会调用第一个方法。在以下代码中，你会看到首先为用户检索 UserInformation 实例。接下来，在 UserInformation 实例中加载 UsersRoles 关联。加载后，分配给用户的任何角色都将在 UserInformation 对象的 UsersRoles 属性中可用。

![](img/48bd489c833bd759ce4dd6ba5f9656fe_149_0.png)

```csharp
public override string[] GetRolesForUser(string username)
{
    List<string> roles = new List<string>();
    try
    {
        UserInformation user = context.UserInformations.Where(e =>
            e.email_address == username).SingleOrDefault<UserInformation>();
        if (user != null)
        {
            // The only way to find out what roles have been assigned
            // to the user is to load the UsersRoles association
            user.UsersRoles.Load();
            // Once populated any roles that the user has been assigned
            // should be available in the UsersRoles property
            foreach (UsersRoles role in user.UsersRoles)
                roles.Add(role.RoleName);
        }
    }
    catch (Exception)
    {
    }
    return roles.ToArray();
}
```

### 代码片段 RoleProvider.cs

你可能还记得 MembershipProvider 中 CreateUser 实现里的 AddUsersToRoles 方法。如果不记得，你只需要知道的是，在创建新用户后，他或她会通过此方法被添加到“user”角色中。以下代码展示了此方法的实现如何使用 UserInformationService 向 users_roles 表插入新记录。这提供了用户与角色之间的数据库链接。

![](img/48bd489c833bd759ce4dd6ba5f9656fe_149_1.png)

```csharp
public override void AddUsersToRoles(string[] usernames, string[] roleNames)
{
    try
    {
        UserInformation userInformation = null;
```





```csharp
Role role = null;

foreach (string username in usernames)
{
    userInformation = context.UserInformations.Where(e =>
    e.email_address == username).SingleOrDefault<UserInformation>();

    if (userInformation != null)
    {
        foreach (string roleName in roleNames)
        {
            role = context.Roles.Where(e => e.name ==
            roleName).SingleOrDefault<Role>();

            if (role != null)
            context.UsersRoles.InsertOnSubmit(new UsersRoles (
            user_id = userInformation.id, role_id = role.id));
        }
    }
}
context.SubmitChanges();
}
catch (Exception)
{
}
}
```

代码片段 RoleProvider.cs

## FitnessTrackerPlus 配置文件提供程序

您需要实现的最后一个自定义提供程序是 ProfileProvider。ASP.NET Profile 提供程序的标准实现使用基于 XML 的字符串，并在将其存储到配置文件表之前将属性值添加到该字符串中。在这里，您将采用略有不同的方法，即使用包含每个自定义配置文件属性一列的 profiles 表。表中的每一行将特定用户与所有配置文件列关联起来。同样，您需要让 ASP.NET 运行时了解您的自定义 ProfileProvider 类，然后它才会使用它。添加到 web.config 文件中的 ProfileProvider 部分还必须列出运行时将提供的任何自定义配置文件属性。运行时使用此列表创建一组 SettingsProperty 对象，您很快将在自定义提供程序中使用这些对象。以下代码显示了与自定义 ProfileProvider 相关的更新后的 web.config 部分。

> 到目前为止，您只有一个自定义配置文件属性，但随着应用程序的开发，您需要返回到 web.config 的这一部分，并确保它已更新以反映 profiles 表中的任何新列。

```xml
<profile enabled="true" automaticSaveEnabled="false"
    defaultProvider="FitnessTrackerPlusProfileProvider">
    <providers>
        <clear />
        <add name="FitnessTrackerPlusProfileProvider"
            type="FitnessTrackerPlus.Web.Providers.ProfileProvider" />
        <properties>
            <add name="CurrentTheme" type="String"
                customProviderData="current_theme;varchar;100" />
        </properties>
    </providers>
</profile>
```

FitnessTrackerPlus 不支持非活动配置文件的概念，因此与这些操作相关的代码在您的自定义提供程序中不会有任何实现。要使自定义 Profile 提供程序工作，实际上只需要实现少数几种方法，因此让我们来看看所需的代码。

您需要在自定义提供程序中实现的第一个方法是 GetProfile 方法。此方法由 WCF RIA Services AuthenticationService 调用，以检索当前登录用户的配置文件对象。您不需要在自己的代码中担心调用此方法，因为它作为我之前提到的 WCF RIA Services 与 ASP.NET Profile Service 集成的一部分在后台发生。与大多数 MembershipProvider 方法一样，此方法依赖于传递的用户名，在您的情况中，这实际上是一个电子邮件地址。您将再次使用 LINQ 查询来检索正确的配置文件，但由于配置文件是通过标识列与用户关联的，因此您必须在 LINQ 语句中添加一个子查询，该子查询首先获取用户的正确 ID，然后获取正确的配置文件对象。以下代码显示了 GetProfile 方法的实现：

```csharp
private Profile GetProfile(string username)
{
    try
    {
        Profile profile = (from p in dataContext.Profiles
                           where p.user_id == (from u in
                           dataContext.UserInformations
                           where u.email_address == username
                           select u.id).SingleOrDefault<int>()
                           select p).SingleOrDefault();

        return profile;
    }
    catch (Exception)
    {
    }

    return null;
}
```

接下来，您必须实现 GetPropertyValues 和 SetPropertyValues 这两种方法。对于 GetPropertyValues 方法，您将传递一个 SettingsPropertyCollection 对象，该对象包含 web.config 文件中指定的每个自定义配置文件属性的一组 SettingsProperty 对象。您需要创建一个相应的 SettingsPropertyValue 对象，将其 PropertyValue 属性设置为适当的值，并将其添加到方法完成时返回的 SettingsPropertyValueCollection 对象中。到目前为止，您只有一个名为 CurrentTheme 的自定义配置文件属性，因此代码相对简单。稍后，当您向 profiles 表添加列时，以下代码中的 foreach 循环将扩展以包含这些额外的配置文件属性。

![](img/48bd489c833bd759ce4dd6ba5f9656fe_152_0.png)

```csharp
public override SettingsPropertyValueCollection GetPropertyValues(SettingsContext
context)
{
    SettingsPropertyValueCollection valueCollection = new
    SettingsPropertyValueCollection();

    try
    {
        Profile profile = GetProfile(context["UserName"] as string);

        // If a profile was found then loop through all profile properties
        // and assign appropriate values
        if (profile != null)
        {
            foreach (SettingsProperty property in collection)
            {
                SettingsPropertyValue propertyValue = new
                SettingsPropertyValue(property);

                switch (property.Name)
                {
                    case "CurrentTheme":
                        propertyValue.PropertyValue = profile.current_theme;
                        break;
                }
                valueCollection.Add(propertyValue);
            }
        }
    }
    catch (Exception)
    {
    }

    return valueCollection;
}
```

代码片段 ProfileProvider.cs

接下来需要实现的方法是 SetPropertyValues 方法。如您所料，此方法与 GetPropertyValues 的工作方式类似，但方向相反——您将传入一组 SettingsPropertyValue 对象，并需要更新内部私有变量以反映这些配置文件属性所做的更改。如您将看到的，WCF RIA Services AuthenticationService 提供用于更新和保存用户配置文件更改的内置方法。在后台，AuthenticationService 调用您的自定义 ProfileProvider 类并使用 SetPropertyValues 方法来执行此操作。以下代码显示了 SetPropertyValues 方法的实现：

![](img/48bd489c833bd759ce4dd6ba5f9656fe_153_0.png)

```csharp
public override void SetPropertyValues(SettingsContext context,
    SettingsPropertyValueCollection collection)
{
    SettingsPropertyValueCollection valueCollection = new
    SettingsPropertyValueCollection();
    // Extract the username to retrieve property values for
    string userName = context["UserName"] as string;
    // Get the profile for current user
    FitnessTrackerPlus.Web.Data.Profile dataProfile =
        (from p in dataContext.Profiles
        where p.user_id == (from u in
        dataContext.UserInformations
        where u.email_address == userName
        select u.id).SingleOrDefault<int>())
        select p).SingleOrDefault();
    // If a profile was found then loop through all profile properties and
    // assign appropriate values
    if (dataProfile != null)
    {
        foreach (SettingsPropertyValue propertyValue in collection)
        {
            switch (propertyValue.Name)
            {
                case "CurrentTheme":
                    dataProfile.current_theme =
                    propertyValue.PropertyValue.ToString();
                    break;
            }
        }
    }
    dataContext.SubmitChanges();
}
}
```

## 用户界面代码隐藏

在用户注册代码隐藏中，您需要完成几件事。首先，您希望在页面加载时使用空的 UserInformation 对象初始化 DataForm，并为 Register 按钮设置 Click 处理程序。在以下代码中，Signup 页面的 Loaded 事件用于完成这两项任务。

```csharp
Loaded += (s, e) =>
{
    // DataForm requires an empty instance of the UserInformation object
    // in order to present the required data entry fields
    UserRegistration.CurrentItem = newUser;
    Register.Click += new RoutedEventHandler(Register_Click);
};
```

代码片段 Signup.xaml.cs

接下来，当单击 Register 按钮时，您需要验证屏幕上输入的信息，并使用之前创建的 UserInformation 服务在数据库中创建新用户。由于私有 newUser 变量与 DataForm 关联并启用了双向绑定，在以下代码中，该变量包含在表单中输入的所有更新值。这些值将传递给 UserInformation 服务的 CreateUser 方法，该方法当然会在内部使用您创建的自定义 MembershipProvider 来实际将信息存储在数据库中。

```csharp
private void Register_Click(object sender, RoutedEventArgs e)
{
    // Use the UserInformation service to create a new user
    // Behind the scenes the custom MembershipProvider's CreateUser method
    // will be called by the service
    if (UserRegistration.ValidateItem() && UserRegistration.CommitEdit())
    {
        context.CreateUser(newUser.email_address, newUser.password,
        newUser.email_address, newUser.security_question,
        newUser.security_answer, CreateUserCallback, newUser);
    }
}
```

代码片段 Signup.xaml.cs

最后，如果注册过程成功，您希望触发自定义 SignupComplete 事件，主页使用该事件自动将用户登录到网站并向其显示 Dashboard 页面。所有这些都在 CreateUserCallBack 方法中处理，如以下代码所示。

```csharp
private void CreateUserCallBack(InvokeOperation result)
{
    if (result.HasError)
    {
        // After successfully creating a new account you want the user to
        // automatically be logged in and redirected to the Dashboard.
```




```
// By firing this custom SignupComplete event the parent control
// can perform the login operation when the account has been
// created.
if (SignupComplete != null)
    SignupComplete(this, new SignupEventArgs(result.UserState
        as UserInformation));
else
    result.MarkErrorAsHandled();
}
```

代码片段 Signup.xaml.cs

> 使用 WCF RIA Services 时，如果发生错误，除非您专门调用 MarkErrorAsHandled 方法，否则将抛出一个异常。

## 登录控件

Silverlight 目前不提供类似 ASP.NET 中的登录控件实现。不过，创建一个并不十分困难。登录控件需要使用现有的 ASP.NET 身份验证服务，该服务可通过 WCF RIA Services 访问。如您将看到，在使用 WCF RIA Services 时，为 Silverlight 添加对身份验证服务的支持非常简单。登录过程甚至会在幕后自动使用您的自定义成员提供程序。

## 用户界面

如“设计”部分所述，此登录控件需要包含用于电子邮件地址的文本框以及用于用户输入密码的 PasswordBox。如您可能已经注意到，我倾向于将样式信息保留在单个控件声明之外，因此所有样式都定义在 XAML 文件的 UserControl.Resources 部分中。FitnessTrackerPlus 中的所有用户界面控件都以这种方式实现，因为这使得以后将主题应用到这些控件变得容易得多。清单 3-10 显示了登录控件所需的 XAML。

```
LISTING 3-10: Login.xaml
<UserControl x:Class="FitnessTrackerPlus.Controls.Login"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:Controls="http://schemas.microsoft.com/winfx/2006/xaml">
    <UserControl.Resources>
    <Style x:Key="LoginBoxGridStyle" TargetType="Grid">
        <Setter Property="VerticalAlignment" Value="Top" />
    </Style>
    <Style x:Key="LoginTextBoxStyle" TargetType="TextBox">
        <Setter Property="Width" Value="200" />
<Setter Property="Margin" Value="10,0,0,0" />
</Style>
<Style x:Key="LoginPasswordBoxStyle" TargetType="PasswordBox">
<Setter Property="Width" Value="200" />
<Setter Property="Margin" Value="10,0,0,0" />
</Style>
<Style x:Key="LoginErrorsStyle" TargetType="TextBlock">
<Setter Property="Foreground" Value="#FFFFFF0000" />
<Setter Property="Margin" Value="0,5,0,0" />
<Setter Property="HorizontalAlignment" Value="Center" />
</Style>
<Style x:Key="LoginButtonStyle" TargetType="Button">
<Setter Property="HorizontalAlignment" Value="Right" />
<Setter Property="Margin" Value="10,10,0,0" />
<Setter Property="Content" Value="Login" />
</Style>
</UserControl.Resources>
<Border>
<Grid Style="{StaticResource LoginBoxGridStyle}">
<Grid.ColumnDefinitions>
<ColumnDefinition />
</Grid.ColumnDefinitions>
<Grid.RowDefinitions>
<RowDefinition />
<RowDefinition />
<RowDefinition />
<RowDefinition />
</Grid.RowDefinitions>
<Grid.ColumnDefinitions>
<Grid.RowDefinitions>
<TextBlock Text="Email Address:" Grid.Row="0"
Grid.Column="0" />
<TextBox x:Name="EmailAddress" Grid.Row="0"
Grid.Column="1" Style="{StaticResource LoginTextBoxStyle}" />
<TextBlock Text="Password:" Grid.Row="1" Grid.Column="0" />
<PasswordBox x:Name="Password" Grid.Row="1" Grid.Column="1"
Style="{StaticResource LoginPasswordBoxStyle}" />
<Button x:Name="LoginUser" Style="{StaticResource LoginButtonStyle}" Grid.Row="2"
Grid.Column="1" />
<TextBlock x:Name="LoginError" Grid.Row="3" Grid.ColumnSpan="2" Grid.Row="3" />
</Grid.RowDefinitions>
</Grid.ColumnDefinitions>
</Grid>
</Border>
</UserControl>
```

![](img/48bd489c833bd759ce4dd6ba5f9656fe_155_0.png)

## 数据库、数据访问

登录控件将使用为用户注册创建的相同数据库表和 LINQ to SQL 类，因此在解决方案的这部分不需要进行任何额外工作。

## 业务逻辑

使用 WCF RIA Services 启用对 ASP.NET 身份验证的支持，只需向项目中添加另一个 DomainService 类即可。此服务应命名为 AuthenticationService，并且它不应继承自 DomainService 基类，而是需要继承自新的 AuthenticationBase 类。默认情况下，AuthenticationService 配置为使用 UserBase 类型，该类型提供与登录操作相关的标准 System.Security.Principal 属性访问权限。您可以轻松扩展此基类，以包含来自配置文件表的任何自定义属性，这些属性在成功登录后也应可用。清单 3-11 显示了 AuthenticationService 的实现。除了确保 CurrentTheme 配置文件属性在 User 对象中公开之外，其实没什么其他内容。这确实是 Silverlight 客户端访问服务器上用户身份验证服务所需的全部内容。

```
LISTING 3-11: AuthenticationService.cs

using System.Web.Ria;
using System.Web.Ria.ApplicationServices;

namespace FitnessTrackerPlus.Web
{
    [EnableClientAccess()]
    public class AuthenticationService: AuthenticationBase<User>
    {
    }

    public class User: UserBase
    {
        // Profile properties that should be exposed as part of the
        // User object
        public string CurrentTheme { get; set; }
    }
}
```

这里需要特别注意的一点是，不要将 User 或 UserBase 类与之前创建的 UserInformation LINQ to SQL 类混淆。这两个是完全不同的对象，登录后返回的 User 对象将无法访问任何 UserInformation 属性。起初这可能看起来令人困惑，但您必须记住，已登录的 User 类是 System.Security.Principal 对象的表示形式，与您的自定义 UserInformation 实体不同。理论上，您可以将所有 UserInformation 属性添加到 User 类中，并重写 AuthenticationBase 类的验证方法，调用您的成员提供程序，并将所有 UserInformation 属性复制到新 User 类属性中，但在这种情况下，这付出的努力不值得。如果您需要公开方法来检索特定的 UserInformation 详细信息，您已经可以使用 UserInformationService，不妨直接使用它。

## 用户界面代码隐藏文件

在您可以在 Silverlight 客户端上使用创建的 AuthenticationService 之前，还需要执行一项必要步骤。标准 DomainService 类将由 WCF RIA Services 平台的代码生成算法处理。对于 UserInformation 类，这会生成一个 UserInformationContext 类。但是，为了在 Silverlight 客户端中访问 AuthenticationService，您需要将该服务作为应用程序级资源添加。您可以通过将以下 XAML 添加到项目中的 App.xaml 文件来实现：

```
<Application.ApplicationLifetimeObjects>
<app:WebContext>
<app:WebContext.Authentication>
<services:FormsAuthentication />
</app:WebContext.Authentication>
</app:WebContext>
</Application.ApplicationLifetimeObjects>
```

## 代码片段 App.xaml

将上述代码添加到 App.xaml 文件后，您将能够通过 WebContext.Current.Authentication 对象访问该服务。

回到登录控件的代码隐藏文件，您首先需要处理登录按钮的 Click 事件，并使用刚刚创建的 AuthenticationService 来验证提供的电子邮件地址和密码。在以下代码中，将调用 WebContext.Current.Authentication 对象的 Login 方法，并设置一个回调方法来检查登录是否成功。

```
LoginUser.Click += (se, ev) =>
{
    // Use the RIA Authentication service to login the user
    // Behind the scenes the custom MembershipProvider's ValidateUser
    // method will be called to perform the actual login.
    WebContext.Current.Authentication.Login(new LoginParameters(EmailAddress.Text,
    Password.Password, LoginCompleteCallback, null));
};
```

## 代码片段 Login.xaml.cs

对于回调方法，您需要检查 LoginOperation 对象的 LoginSuccess 属性，如果没有错误，登录控件将触发 LoginComplete 事件。请记住，主页正在侦听此事件，当事件触发时，将负责导航到 Dashboard 页面，该页面现在可用，因为用户已通过身份验证。如果在 Login 操作期间发生故障，您需要通过使用适当的错误消息更新控件上的 TextBlock 来通知用户。以下是所有这些都会发生的 LoginCompleteCallback 方法的代码：

```
private void LoginCompleteCallback(LoginOperation result)
{
    if (!result.Error)
    {
    if (result.LoginSuccess)
    {
    // Let the parent control know that the login was successful
```


```
if (LoginComplete != null)
    LoginComplete(this, null);

// Clearing the error text here prevents the login failed
// message from being displayed again if the user did fail
// a login attempt and then eventually succeeded.

// Without doing this after the user logs out the previous
// error message would still be visible on the home page

    LoginError.Text = "";
}
else
    LoginError.Text = "Login Failed: Please check your email address and password.";
}
else
{
    LoginError.Text = "Login Failed: Please check your email address and password.";
    result.MarkErrorAsHandled();
}
}
```

代码片段 Login.xaml.cs

此时运行应用程序将为您提供一个可用的登录控件和用户注册页面。这东西现在开始有点像真正的网站了。然而，仍然存在用户在成功登录后看到什么的问题。

## 仪表板

仪表板是用户成功登录网站后将与之交互的页面。您将在下一章中看到此页面的完整设计和实现，但目前您仍需要创建它，以便在成功登录后有地方可导航。

## 用户界面、数据库、数据访问、业务逻辑

您将为下一章创建整个用户界面，因此我不会在此处介绍任何数据库、数据访问或业务逻辑。您目前需要做的就是确保页面存在于 Views 文件夹中，方法是向 Views 文件夹添加一个新的 Silverlight 导航页面并将其命名为 Dashboard.xaml。当前用户界面中唯一的项目是一个执行注销功能并将用户发送回主主页的单个按钮。

## 用户界面代码隐藏

目前仪表板的代码隐藏中除了注销按钮的事件处理程序外不多。在此事件处理程序中，您调用 WCFContext.Current.Authentication 对象的 Logout 方法。此方法完成后，导航回主主页。清单 3-12 显示了仪表板页面当前的逻辑。

```
LISTING 3-12: Dashboard.xaml.cs
using System;
using System.Windows.Controls;

namespace FitnessTrackerPlus.Views
{
    public partial class Dashboard : Page
    {
        public Dashboard()
        {
            InitializeComponent();

            Logout.Click += (s, e) =>
            {
                // Use the RIA Authentication service to logout and when
                // complete redirect the user back to the main home page
                WebContext.Current.Authentication.LoggedOut += (se, ev) =>
                    NavigationService.Navigate(new Uri("Home", UriKind.Relative));
                WebContext.Current.Authentication.Logout(false);
            });
        }
    }
}
```

> 在本书中，您会注意到大多数控件事件处理程序都使用 .NET 的新 lambda 表达式语法。这纯粹是我在为 Silverlight 中需要与 Web 服务交互的事件处理程序编码时的个人偏好。Silverlight 中的所有 Web 服务调用都是异步的，并且需要处理某种完成事件。我倾向于将服务的调用和完成逻辑保留在一个控件事件处理程序中，因为这汇总了我试图完成的总体逻辑。您不必遵循此语法，为完成事件创建单独的事件处理程序也是完全可以接受的。我的经验法则是，只要事件处理程序不需要太多额外的嵌套异步调用级别，我就会使用 lambda 表达式来处理它。

## 补充页面

我暂时不会详细介绍补充页面；但是，在部署网站之前，您会回到它们并使其功能正常。目前，您至少应该为每个页面创建占位符控件，以便在主主页上有一些可用链接。为此，只需在 Views 文件夹中创建名为 Privacy、About、Contact 和 Terms 的新 Page 控件。

### URI 映射

在转到其他网站功能之前，还有一个最后的话题要讨论，那就是 Silverlight 的新 URI 映射功能。在上一章中，我向您展示了使用此功能进行深度链接或仅向用户隐藏 XAML 文件完整路径是多么容易。到目前为止，您在应用程序中创建了几个新页面，并且您可能已经注意到 Navigate 调用从不需要包含 XAML 文件的完整路径。这是通过在 App.xaml 文件中设置 URI 映射实现的。以下代码显示了 UriMapper 以及开发过程中此时所需的 UriMapping 条目。

```
<Application.Resources>
    <uri:UriMapper x:Key="UriMapper">
        <uri:UriMapping Uri="Home" MappedUri="/Views/Home.xaml" />
        <uri:UriMapping Uri="" MappedUri="/Views/About.xaml" />
        <uri:UriMapping Uri="About" MappedUri="/Views/Contact.xaml" />
        <uri:UriMapping Uri="Contact" MappedUri="/Views/Contact.xaml" />
        <uri:UriMapping Uri="Privacy" MappedUri="/Views/Privacy.xaml" />
        <uri:UriMapping Uri="Signup" MappedUri="/Views/Signup.xaml" />
        <uri:UriMapping Uri="Terms" MappedUri="/Views/Terms.xaml" />
        <uri:UriMapping Uri="Dashboard" MappedUri="/Views/Dashboard.xaml" />
    </uri:UriMapper>
</Application.Resources>
```

代码片段 App.xaml

就这么简单——代码隐藏中没有内容，也没有其他配置参数。只需要极少量的 XAML 代码即可使其工作，当我介绍公共日记功能时，您会发现您也可以同样轻松地使用查询字符串参数使此功能工作。

### 摘要

本章有大量信息需要消化，您已了解许多新技术，例如在 Silverlight 客户端中访问 ASP.NET 成员资格、配置文件、角色和身份验证服务。您已了解利用新的 WCF RIA Services 平台公开此功能是多么容易。您现在也应该熟悉使用新的 DataForm 控件和元数据属性声明提供客户端验证和数据输入窗体是多么容易。最后，我讨论了使用 Silverlight 的新 URI 映射功能向用户隐藏 XAML 导航页面完整路径是多么容易。

到这一点，您基本上已经拥有一个具有身份验证和用户注册功能的可用网站。虽然这些是很棒的服务，并且是任何主要网站所必需的，但它们不满足任何真实业务要求或为用户提供任何附加价值。现在，当您创建营养日志页面并使仪表板做一些除了让用户能够注销网站之外的事情时，乐趣才刚刚开始。到下一章结束时，您将能够提供一个可用的营养日志，用户可以在其中输入每天吃的食物。

## 欢迎回家

## 创建用户的个人主页

既然您有能力注册用户，是时候为他们提供一个登录网站时的坚实登陆页面了。上一章基本上以一个空白页面和一个注销按钮结束，只是为了让您了解登录/注销功能如何与身份验证服务配合使用。现在是时候在这个页面上放一些有用的东西了。主页应该提供类似仪表板的外观和感觉，并配备完整的网站导航控件，以便网站的其他区域可访问。在本章中，您将看到如何利用 Silverlight Toolkit 中可用的一些新控件来提供易于使用的导航菜单，以及让用户能够为网站选择首选主题。如今大多数网站都允许用户进行某种自定义，FitnessTrackerPlus 也不例外。在上一章中，您还了解了如何使用新的导航框架来提供具有完整浏览器历史记录集成的页面导航。现在，您将看到如何还使用此框架的片段导航方面，以确保您可以继续提供类似母版页的界面，从而允许您重用先前创建的横幅和页脚区域。只要您能避免重复用户界面代码，您就比别人领先一步。

除了网站导航和主题选择之外，用户主页还将提供访问基本帐户设置的功能，例如登录信息和安全问题及答案。您还将看到如何从主页轻松提供网站公告，以便您可以让用户了解网站更新或增强等信息，以防您发送给他们的电子邮件提醒进入了垃圾邮件文件夹。到本章结束时，您将为食物、锻炼和测量摘要控件提供一些占位符，您将在本书后面创建这些控件。

## 问题

一旦用户登录到任何网站，他们期望某些东西可用，其中不乏导航到网站其他区域的某种方式。在传统的 ASP.NET 网站中，可以使用多种不同的解决方案，从列表中的传统超链接到 ASP.NET 站点地图和



与数据源绑定的菜单控件。这些站点地图通常包括用户登录网站后可导航到的所有页面。各种 ASP.NET 控件通常只需编写少量代码，即可提供快速且简便的站点导航。菜单控件通常位于页面顶部或页面左侧的列表中。还常见添加一些 JavaScript 以提供动态菜单选项，或使用 CSS 技术为各个菜单项创建鼠标悬停效果。

## 添加导航

在传统网站中，你通常可以理所当然地认为，无论决定为站点导航采用何种技术，始终可以免费获得浏览器历史记录支持和浏览器控件集成。无需额外代码即可将页面添加到浏览器历史记录，或在用户单击浏览器的“后退”和“前进”按钮时显示正确页面。当然，例外情况是基于 AJAX 的解决方案。如果站点需要使用 AJAX 在各个页面元素之间导航，你无疑不得不采用各种 JavaScript 技巧或特殊控件来挂钩浏览器历史记录，并响应各种浏览器导航按钮单击。

之前版本的 Silverlight 开发的应用程序面临与基于 AJAX 的解决方案相同的挑战，即没有与浏览器历史记录或导航控件的默认集成。幸运的是，如前几章所示，Silverlight 4 拥有一个新的导航框架，只需很少的工作即可提供此功能。你已经有一个包含横幅和页脚区域的主站点主页。与 ASP.NET 母版页一样，你希望在登录后可见的所有其他页面中保留横幅和页脚区域。因为你需要在用户主页上放置某种站点导航控件，所以当用户在站点页面之间导航时，控制器需要保持可见。乍一看，这似乎只需向用户界面添加另一个导航框架，并为所有必要的站点页面添加相应的页面控件即可。不幸的是，导航框架不支持与 Web 浏览器集成的嵌套导航框架。这将是本章你需要解决的第一个问题，因为你不希望在创建的每个页面上都重复站点导航菜单控件。

## 提供站点公告

除了站点导航，用户主页还应提供对帐户设置、主题选择和站点公告的访问。因为用户每次登录后都会访问此页面，因此这里是通知他们重要公告（例如计划维护，甚至计划中的站点增强）的绝佳场所。大多数情况下，涉及计划维护和停机时间的站点公告通常应通过电子邮件向用户传达。万一这些电子邮件进入垃圾邮件文件夹而不是收件箱，你可以使用公告控件来传达你的消息。

## 用户可选择的主题

每个用户对网站理想外观都有不同的看法。近年来，提供多个用户可以应用到站点所有控件上的主题选择已成为常见做法。这可能看起来是一个不重要的功能，但大多数用户会非常欣赏能够将配色方案定制为更符合自己个人风格的功能。ASP.NET 2.0 拥有一个完整的主题和控件外壳引擎，使开发人员相对容易地为站点提供多个主题。

虽然 Silverlight 不提供与 ASP.NET 相同的机制，但通过使用 Silverlight 工具包，现在支持多个主题。更重要的是，通过使用运行时内置的隐式样式功能动态切换主题的能力在 Silverlight 4 中得到了显著改进。在之前的 Silverlight 版本中，你基本上必须重新启动用户界面才能即时更改应用程序的主题。这将要求你重新加载控件的整个可视化树，并且通常会导致用户体验迟缓。取决于站点的大小和需要重新应用样式的控件数量，该过程完成可能需要相当长的时间。在本章中，你将看到，得益于隐式样式和工具包中可用的新主题，你可以只需几行代码即可在运行时切换站点的当前主题。

## 帐户设置

在第 3 章中，当用户注册站点时，你确保只收集使用站点所需的最少信息。你需要给用户提供一种更新这些信息的方式。显示当前用户帐户设置的页面应包括更新电子邮件地址、密码、安全问题和安全答案的方式。它还应显示帐户创建时间。随着你在后续章节开始向站点添加高级功能，此页面将变得更加重要。

## 添加仪表板

这个主页还需要解决的最后一个问题是，登录后应在该页面上显示什么内容。许多网站为主页提供仪表板式的外观和感觉，你可以使用 FitnessTrackerPlus 提供同样的东西。至少，你应该提供欢迎消息、当前日期以及任何站点公告。此外，这里也是显示第一章中概述的食物、运动和测量摘要控件的绝佳位置。虽然你尚未创建这些功能所需的页面，但此时你仍可以决定这些内容的排列方式，以及这些摘要控件在用户主页上大约各占多少空间。目前，这些控件的占位符就足够了，直到你完成各个控件所需的工作。

## 设计

再次，你有几个需要解决的问题，以便拥有一个功能齐全的用户主页。总体而言，你需要一个设计，为站点公告、主题选择、站点导航、帐户设置以及食物、运动和测量摘要控件提供位置。与前一章一样，在设计过程进一步推进之前，最好先概述这些功能的详细要求版本。以下是本章需要满足的要求分解：

- 站点导航：用户将需要指向食物、运动和测量日志页面的链接，以及将来将要创建的任何其他附加页面。
- 导航框架：应尽可能使用导航框架，以确保与 Web 浏览器历史记录和导航控件紧密集成。
- 欢迎消息：应显示当前日期和欢迎消息。
- 公告列表：用户应能够查看站点公告列表，这些公告以超链接形式显示，单击时会显示包含公告文本的模态子窗口。
- 可编辑的帐户设置：用户应能够查看和修改帐户设置，例如电子邮件地址、密码、安全问题和安全答案。
- 仪表板控件：食物、运动和测量摘要控件应出现在登录后的第一个可用视图中。
- 主题选择：用户应能够从多个主题中轻松选择，并且当前主题应在选择后立即在运行时动态更改。
- 主题存储：所选主题应保存到用户配置文件中，并且在下次成功登录时也应恢复。
- 注销链接：用户将继续需要一个执行注销功能并将用户重定向回主站点主页的链接。

在设定好要求后，你可以继续进行每个功能的具体设计元素。与前一章一样，我将按照以下顺序分解本章的设计和解决方案：用户界面、数据库、数据访问、业务逻辑，最后是用户界面代码隐藏。

## 用户主页

如简介中概述的那样，用户主页有两项主要职责：

- 为站点导航提供位置
- 为显示站点所有其他页面提供区域

这将与旧的 HTML 框架式设计或 ASP.NET 母版页非常相似。你希望始终保持现有横幅和页脚区域可见，因此设计必须包含这些区域。你需要提供的所有内容都已在前面的要求中概述，因此让我们先来看看用户界面设计。

## 用户界面

ASP.NET 提供了一个名为母版页的出色功能，它使跨多个页面重用站点区域变得简单。例如，如果你有一个希望在站点每个页面上显示的横幅和页脚区域，你不希望在站点的每个 ASP.NET 页面中复制通用代码。相反，你可以简单地创建一个新母版页来保存横幅和页脚内容，然后向页面添加 ContentPlaceHolder 控件，该控件将负责保存



实际页面内容。由于 Silverlight 中没有与母版页直接对应的功能，您需要在框架的其他地方查看，看看新的导航框架是否提供了任何可能使您获得此行为的功能。您不希望将横幅和页脚 XAML 代码复制到每个页面，并且您已经在主站点页面上使用了导航框架，因此最好能找到一种方法在主页上提供一个嵌套导航框架，用于显示登录后可用的所有其他页面。这样将使您能够保留已经显示的横幅和页脚区域。当然，由于登录控件当前在横幅区域可见，您需要确保在成功登录后将其隐藏，并在用户从网站注销时再次使其可见。为了使其更易于遵循，让我们看看用户主页需要是什么样子的。图 4-1 显示了您正在构建的基本用户界面屏幕。

![](img/48bd489c833bd759ce4dd6ba5f9656fe_166_0.png)

虽然这是屏幕需要是什么样子的粗略草图，但您可以轻松看到，那里有用于导航、横幅、页脚、欢迎消息、今天的日期、主题选择以及所有其他页面内容的区域。

在上一章中，您添加了一个包含所有主站点内容的 Frame 控件。成功登录后，Frame 的源将更新以显示 UserHome.xaml 页面。由于这个内部 Page 控件将负责显示站点导航菜单，您需要找到一种方法向 UserHome.xaml 页面添加一个额外的嵌套 Frame 控件，以显示登录用户可用的内容。然而，添加更多嵌套 Frame 控件的一个缺点是，您将失去当前与外部 Frame 控件存在的良好浏览器按钮集成。Silverlight 导航框架目前不支持在保持与浏览器历史记录和导航按钮紧密集成的同时使用嵌套 Frame 控件。

那么，这到底意味着什么？首先，当您最初添加 Frame 控件并将其 Source 属性设置为 UserHome.xaml 时，您应该已经注意到 UserHome.xaml Page 类的 Title 属性已自动显示在浏览器的标题区域。您也应该已经注意到，单击浏览器的“后退”和“前进”按钮会循环访问已访问的各个页面，无需任何额外代码。当您向混合中添加另一个导航 Frame 控件时，您将实际上失去该 Frame 中将驻留的所有嵌套页面的此功能。为了更好地理解，请看看如果将嵌套导航 Frame 引入使用新 Silverlight 导航项目模板创建的默认项目会发生什么。使用此模板创建项目后，您将得到一个主导航 Frame，其源属性设置为 Home.xaml，如清单 4-1 所示。

### 清单 4-1：MainPage.xaml（位于 DefaultNavigationFrame 项目中）

![](img/48bd489c833bd759ce4dd6ba5f9656fe_167_0.png)

```xaml
<UserControl x:Class="DefaultNavigationFrame.MainPage"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    xmlns:navigation="clr-namespace:System.Windows.Controls;assembly=System.Windows.Controls.Navigation"
    xmlns:uriMapper="clr-namespace:System.Windows.Navigation;assembly=System.Windows.Controls.Navigation">
    <Grid x:Name="LayoutRoot" Style="{StaticResource LayoutRootGridStyle}">
        <Border x:Name="ContentBorder" Style="{StaticResource ContentBorderStyle}">
            <navigation:Frame x:Name="ContentFrame" Style="{StaticResource ContentFrameStyle}"
            Source="/Home" Navigated="ContentFrame_Navigated"
            NavigationFailed="ContentFrame_NavigationFailed">
            <uriMapper:UriMapper>
                <uriMapper:UriMapping Uri=""
                    MappedUri="/Views/{pageName}.xaml"/>
                <uriMapper:UriMapping Uri="/{pageName}"
                    MappedUri="/Views/{pageName}.xaml"/>
                <uriMapper:UriMapping Uri="/{pageName}"
                    MappedUri="/Views/{pageName}.xaml"/>
                </uriMapper:UriMapper>
            </navigation:Frame>
        </Border>
    </Grid>
    <Grid x:Name="NavigationGrid" Style="{StaticResource NavigationGridStyle}">
        <Border x:Name="BrandingBorder" Style="{StaticResource BrandingBorderStyle}">
            <StackPanel x:Name="BrandingStackPanel" Style="{StaticResource BrandingStackPanelStyle}">
        <ContentControl Style="{StaticResource LogoIcon}"/>
        <TextBlock x:Name="ApplicationNameTextBlock"
    Style="{StaticResource ApplicationNameStyle}" Text="Application Name"/>
            </StackPanel>
        </Border>
        <Border x:Name="LinksBorder" Style="{StaticResource LinksBorderStyle}">
            <StackPanel x:Name="LinksStackPanel" Style="{StaticResource LinksStackPanelStyle}">
                <HyperlinkButton x:Name="Link1" Style="{StaticResource LinkStyle}" NavigateUri="/Home" TargetName="ContentFrame" Content="home" />
                <Rectangle x:Name="Divider1" Style="{StaticResource DividerStyle}" />
                <HyperlinkButton x:Name="Link2" Style="{StaticResource LinkStyle}" NavigateUri="/About" TargetName="ContentFrame" Content="about" />
            </StackPanel>
        </Border>
    </Grid>
</UserControl>
```

如您所见，有两个可能的链接可单击，一个用于查看关于页面，另一个用于查看主页。此时运行项目将在浏览器中显示关于页面和主页的标题，如图 4-2 和 4-3 所示。

![](img/48bd489c833bd759ce4dd6ba5f9656fe_168_0.png)

图 4-2

![](img/48bd489c833bd759ce4dd6ba5f9656fe_169_0.png)

图 4-3

单击浏览器的“后退”和“前进”按钮将在两个页面之间交替，并相应更新标题栏。现在让我们看看当您向主页添加另一个嵌套导航 Frame 时会发生什么。为此，您需要创建几个将在嵌套导航 Frame 中显示的其他内容页面。在 Views 目录中，创建两个名为 NestedContent.xaml 和 NestedAdditionalContent.xaml 的其他页面。清单 4-2 显示了 NestedContent.xaml 页面的 XAML 代码。

### 清单 4-2：NestedContent.xaml（位于 NestedNavigationFrame 项目中）

```xaml
<navigation:Page x:Class="NestedNavigationFrame.NestedContent"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    xmlns:navigation="clr-namespace:System.Windows.Controls;assembly=System.Windows.Controls.Navigation"
    Title="Nested Content Page">
    <Grid x:Name="LayoutRoot" Background="White">
        <TextBlock TextWrapping="Wrap" Background="White" />
        <TextBlock Text="Nested Content" Style="{StaticResource HeaderTextStyle}"/>
    </Grid>
</navigation:Page>
```

清单 4-3 中显示的 NestedAdditionalContent.xaml 页面基本上是相同的代码，但 Page 标题和 TextBlock 控件上的 Text 属性不同。在这个简单示例中，您只需在页面上添加一些文本，以便在发生导航时可以轻松区分这两个页面。项目中创建的 Home.xaml 需要修改以包含内部导航 Frame 和指向这些新页面的几个链接。

### 清单 4-3：NestedAdditionalContent.xaml（位于 NestedNavigationFrame 项目中）

```xaml
<navigation:Page x:Class="NestedNavigationFrame.Home"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    xmlns:navigation="clr-namespace:System.Windows.Controls.Navigation;assembly=System.Windows.Controls.Navigation"
    Title="Home" Style="{StaticResource PageStyle}">
    <Grid x:Name="LayoutRoot">
        <ScrollViewer x:Name="PageScrollViewer" Style="{StaticResource PageScrollViewerStyle}">
            <StackPanel x:Name="ContentStackPanel">
                <TextBlock x:Name="HeaderText" Style="{StaticResource HeaderTextStyle}">Home</TextBlock>
                <TextBlock x:Name="ContentText" Style="{StaticResource ContentTextStyle}">TextBlock page content.</TextBlock>
                <navigation:Frame x:Name="InnerNavigation"
                    HorizontalAlignment="Stretch" HorizontalContentAlignment="Stretch" />
                <HyperlinkButton Content="Nested Content"
                    NavigateUri="/Views/NestedContent.xaml" TargetName="InnerNavigation" />
                <HyperlinkButton Content="View Additional Nested Content"
                    NavigateUri="/Views/NestedAdditionalContent.xaml" TargetName="InnerNavigation" />
            </StackPanel>
        </ScrollViewer>
    </Grid>
</navigation:Page>
```

当您单击链接以对内部 Frame 控件执行导航时，您会注意到浏览器标题栏不再反映正在显示的页面的 Title 属性。图 4-4 和 4-5 显示，无论单击哪个链接，浏览器的标题仍然反映主导航 Frame 的原始主页标题。

如果您使用浏览器的“后退”和“前进”按钮，您还会发现它们不再在嵌套内容和其他嵌套内容之间切换。另一个缺点是，浏览器中不再为每个嵌套页面显示唯一 URL，这实际上打破了您可能为这些页面制定的任何书签或深度链接计划。因此，现在看来嵌套导航 Frame 控件将引起一些问题，并且可能无法实现模拟传统 ASP.NET 母版页的预期效果。导航框架中是否还有其他可用的功能可能帮助您绕过此限制？答案在于导航框架的片段导航功能。此功能允许您通过简单地将 $ 字符作为前缀来为嵌套页面指定 URL。回到使用片段导航的前面示例，您可以使用以下 URL 访问 NestedContent.xaml 页面：

http://localhost/FragmentNavigation.aspx#/Views/HomePage.xaml$NestedContent.





![](img/48bd489c833bd759ce4dd6ba5f9656fe_171_0.png)

## 图 4-4

![](img/48bd489c833bd759ce4dd6ba5f9656fe_171_1.png)

## 图 4-5

要使用此功能，您首先需要修改上一示例中的 Home.xaml 页面，将 HyperlinkButton 控件的 Tag 属性设置为 #NestedContent 和 #NestedAdditionalContent。在 Tag 值前加上 # 字符将告知框架，正在创建的 URI 是当前正在查看的页面的一个片段。接下来，修改 HyperlinkButton_Click 事件处理程序，如下所示：

![](img/48bd489c833bd759ce4dd6ba5f9656fe_172_0.png)

```
private void HyperlinkButton_Click(object sender, RoutedEventArgs e)
{
    string tag = (sender as HyperlinkButton).Tag.ToString();
    NavigationService.Navigate(new Uri(String.Format("/Views/Home.xaml{0}",
    tag), UriKind.Relative));
}
```

代码片段 Home.xaml.cs 位于 FragmentNavigation 项目中

请注意，您仍在使用 Tag 属性创建新 URI，但现在它被追加到 Home.xaml 的 URI 中。基本上，这将告诉导航框架使用 URI 中指定的片段导航到当前页面。然而，您的工作还没有完成，因为现在您需要连接到 FragmentNavigation 事件，以便手动强制嵌套导航 Frame 导航到片段中包含的页面。以下是 FragmentNavigation 事件的事件处理程序。

![](img/48bd489c833bd759ce4dd6ba5f9656fe_172_1.png)

```
private void NavigationService_FragmentNavigation(object sender,
    FragmentNavigationEventArgs e)
{
    if (e.Fragment == "*NestedContent*")
        InnerNavigation.Navigate(new Uri("/Views/NestedContent.xaml",
        UriKind.Relative));
    else if (e.Fragment == "*NestedAdditionalContent*")
        InnerNavigation.Navigate(new Uri("/Views/NestedAdditionalContent.xaml",
        UriKind.Relative));
    else
        InnerNavigation.Content = null;
}
```

代码片段 Home.xaml.cs 位于 FragmentNavigation 项目中

虽然在形成 URI 时需要 # 字符，但实际显示在 URL 中的是 $ 字符。此时，您可以在页面之间导航，并且将拥有完整的浏览器历史记录支持以及后退和前进按钮功能。只有标题不正确。尽管您正在使用片段功能并且嵌套页面已设置其 Title 属性，但浏览器仍将仅在其显示中使用主导航框架页面标题。您可以更改它，但这需要连接到 NavigationService 的 Navigating 事件。在监听此事件时，您可以找出正在导航到的片段，并通过这种方式更新页面标题。

![](img/48bd489c833bd759ce4dd6ba5f9656fe_172_2.png)

```
private void NavigationService_Navigating(object sender,
    NavigatingCancelEventArgs e)
{
    if (e.Uri.OriginalString.EndsWith("*NestedContent*"))
        this.Title = "Nested Content";
    else if (e.Uri.OriginalString.EndsWith("*NestedAdditionalContent*"))
        this.Title = "Nested Additional Content";
    else
        this.Title = "Home Page";
}
```

代码片段 Home.xaml.cs 位于 FragmentNavigation 项目中

尽管此快速示例从主页监听 Navigate 事件，但您也可以同样轻松地在每个嵌套页面中监听它并更新标题。图 4-6 和 4-7 显示了带有更新 URL 和页面标题的新嵌套页面。

在查看了导航框架提供的所有选项后，似乎您确实可以实现所需的用户界面。这将使您能够始终保持横幅、页脚和导航区域可见，而无需将这些区域的任何 XAML 复制到其他站点页面中。

![](img/48bd489c833bd759ce4dd6ba5f9656fe_173_0.png)

## 图 4-6

![](img/48bd489c833bd759ce4dd6ba5f9656fe_174_0.png)

## 图 4-7

## 数据库、数据访问

此页面应能够使用上一章生成的 users 表和 UserInformation LINQ to SQL 类。不应需要其他数据库表或 LINQ to SQL 类。

## 业务逻辑

此页面的业务逻辑需要包含一些例程，用于获取当前登录用户的 UserInformation 对象并将其存储在某种全局区域中。这样做有两个原因——第一是提供一种获取 UserName 的方法，以便您可以在此屏幕上显示欢迎消息；第二是让其他页面不必反复检索 UserInformation 类。在 ASP.NET 中，您始终可以将多个页面所需的信息存储在当前用户的 Session 对象中。因为您所做的一切仅在客户端运行，所以您无法使用此集合。通过创建某种静态的、全局可用的类，您有了一个存储站点其他区域所需变量的地方。登录用户的 UserInformation 对象包含该用户的电子邮件地址、用户名和唯一数据库 ID，这些无疑将在整个站点中需要；因此，您应该计划从用户主页检索它，但将其全局存储以供进一步使用。

## 用户界面代码隐藏文件

用户主页代码隐藏文件需要处理几件事。这些是：

- 检索登录用户的 UserInformation 对象。
- 在首次加载页面时显示欢迎消息和当前日期。
- 处理页面上驻留的导航菜单控件触发的任何导航事件。从该控件触发事件时，应包含嵌套导航 Frame 需要导航到的页面片段。用户主页需要确保已实现事件处理程序，并在触发事件时更新嵌套 Frame 控件的内容。
- 为用户提供切换当前活动站点主题的功能。横幅区域将提供可用主题列表，单击其中某个主题应立即更新用户界面及其所有控件以反映该主题。除了更改主题外，您还需要更新用户配置文件以反映选择，以便下次登录时可以恢复。当前用户的配置文件属性应全部可从上一章创建的 AuthenticationService 获得，因此更新此值不应太困难。事实上，AuthenticationService 只会将实际的配置文件更新请求委托给您在上一章创建的自定义配置文件提供程序类。

## 导航菜单

导航菜单控件需要向用户提供站点各页面的链接列表。这将包括指向食物、运动和测量日志、公共日记、用户主页以及当然是注销的链接。如果单击其中任何链接，菜单需要向父级触发事件以通知它单击了哪个链接。

## 用户界面

此菜单控件的首选方式是呈现一个垂直页面链接列表，每个链接旁带有一个图标，以某种方式表示将要导航到的页面。例如，食物日志链接应带有一个代表食物的图标，后跟指向食物日志页面的文本链接。Silverlight Toolkit 中一个非常适合菜单用户界面的控件是新的 Accordion 控件。此控件向用户呈现一个动态展开的项目列表，您应该能够重写每个 AccordionItem 的 Content 属性以创建控件所需的页面链接列表。

## 数据库、数据访问、业务逻辑

此控件不需要使用任何数据库表或 LINQ to SQL 类。事实上，根本不需要访问任何业务逻辑服务，因为其主要焦点仅仅是触发事件以让父级知道单击了哪个页面链接。

## 用户界面代码隐藏文件

由于您将使用新的 Accordion 控件来实现菜单，代码隐藏页面需要侦听 SelectionChanged 事件。一旦捕获此事件，您就需要创建一个新的自定义事件向父级触发，该事件将包含要导航到的页面片段。与其对所有可能的页面链接使用复杂的 switch 语句，不如只需填充每个 AccordionItem 的 Tag 属性以反映您需要在事件中包含的页面片段。这将使导航菜单的代码保持相对简单，并且将来添加或删除菜单项将很容易，而无需担心修改现有的 switch 语句或 if-else 代码片段。

## 站点公告

将创建站点公告控件以呈现一系列超链接，用户可以单击这些链接在模态子窗口中显示任何站点公告。该控件不需要过于复杂，因为您只是试图向用户传达关于站点的某些重要信息。模态子窗口将向用户呈现此信息，而不会使主页的用户界面变得杂乱。站点公告控件在用户登录站点后也应立即可见，因此它需要成为主页上显示的默认视图的一部分。

## 用户界面

此控件的用户界面将非常简单——只是一个显示来自数据库的公告标题的超链接列表。如果用户单击其中任何超链接，则完整的公告文本将在模态子窗口中显示。

## 数据库、数据访问

此控件的数据库设计包含一个名为 announcements 的表。此表所需的列如表 4-1 所示。

| 列名 | 类型 | 描述 |
| :--- | :--- | :--- |
| id | int | 公告的唯一标识字段 |
| title | varchar(500) | 站点公告标题 |
| content | varchar(max) | 公告全文 |
| created_date | datetime | 将公告添加到数据库的日期 |





再次，你将使用 LINQ to SQL 为网站公告生成所需的类。生成的类将只是 announcements 表中每个列的 1:1 映射。

## 业务逻辑

需要创建一个新的 DomainService 类，以便为公告对象提供完整的 CRUD 功能。虽然你暂时不需要“创建、删除或更新”功能，但在创建域服务类时，你最好考虑将其包含在内。在为服务提供查询方法时，你只需关心返回最新的网站公告，以免用户看到过期信息。回溯 30 天应该就足够了，而且因为每个公告都有对应的 created_date 属性，创建这个查询应该轻而易举。

## 用户界面代码隐藏

控件的代码隐藏应该相当简单直接。你需要为所有 HyperlinkButton 控件添加事件处理程序。在事件处理程序例程中，你需要将所选公告的完整文本加载到 ChildWindow 控件中并显示给用户。控件的 Load 事件应负责实际从 WCF RIA 服务检索所有当前公告。

## 账户设置

账户设置页面将通过导航控件上的超链接提供，并将提供对当前用户电子邮件地址、用户名、密码、安全问题、安全答案和账户创建日期等内容的访问。

## 用户界面

此页面的用户界面只需要在 DataForm 中放置一些 TextBlock 和 TextBox 控件。DataForm 控件提供了创建用户界面的最简便方法，用户可以利用它来修改这些值，同时也能轻松确保 created_date 和用户名等值保持只读。DataForm 还让你能够完全自定义哪些字段可见，而且因为你将绑定到一个 UserInformation 实例，其中包含几个不应对用户可见的属性，你需要确保这些字段不会出现在表单上。

## 数据库，数据访问

此控件将使用的数据库和数据访问类已在上一章中创建。你实际上只需要使用 users 表和 UserInformation 类。不应需要其他表或 LINQ to SQL 类。

### 业务逻辑

此控件所需的业务逻辑也已在上一章中创建，当时你实现了用户注册功能。此控件将使用 UserInformationService，具体来说，是该服务的更新功能。即使 DataForm 已被自定义以隐藏某些属性，你仍然可以充分利用与服务一起创建的验证元数据，在尝试更新之前验证表单。

### 用户界面代码隐藏

DataForm 将承担此页面所需的大部分工作，但你仍然需要使用当前用户的 UserInformation 实例来加载它。不过这不应该是个问题，因为你在加载用户主页时已经检索到了它，并且它应该仍然可用于前面讨论过的静态全局类中。信息保存到数据库后，最好通知用户更改已保存。一个简单的确认更改已保存的 MessageBox 应该就足够了，可以在 DataForm 的 ItemEditEnded 事件处理程序中显示。

### 主题选择

虽然主题选择功能不需要使用单独的用户控件，但从用户主页考虑此功能的工作方式仍然很重要。与使用带有可用主题列表的 ComboBox 不同，我更倾向于创建一个彩色方块列表，每个方块都填充了代表各种主题的纯色。当用户单击方块时，该主题将应用到网站，并且选择将保存到用户配置文件的 CurrentTheme 属性中。此主题列表应位于横幅区域，与登录控件位于同一位置。由于登录控件仍然可见，你需要在登录时隐藏它，同时仍然显示主题列表。与其从头开始创建一个主题（这注定会是一次糟糕的尝试），不如建议 FitnessTrackerPlus 使用 Silverlight 工具包中包含的主题。

我在第二章中概述了工具包中包含的各种主题。主题同时提供 DLL 和 XAML 两种形式。在大多数项目中，你只需为要纳入项目的每个主题添加对 DLL 文件的引用即可，但 FitnessTrackerPlus 可能会有自己的自定义控件和背景，需要根据所选主题进行样式设置。默认情况下，你会发现 FitnessTrackerPlus 使用从蓝色到白色的渐变作为主背景。如果用户切换到 ShinyRed 主题，这个背景看起来就不那么好了。因此，与其为所有主题添加 DLL 形式的引用，不如直接添加原始 XAML 文件。这样做可以让你轻松添加任何特定于 FitnessTrackerPlus 的自定义样式，而无需向解决方案中添加其他 DLL 项目。两种方法都可行，但很可能你会频繁修改这些文件。因此，仅使用原始 XAML，应该能使整个构建过程更加清晰。你可以在 Program Files\Microsoft SDKs\Silverlight\v4.0\Toolkit\Nov09\Themes\XAML 目录中找到每个主题的 XAML 文件。

## 健身摘要

目前，用户主页在登录后显示欢迎消息、今天的日期以及任何网站公告作为默认视图。除此之外，你还想显示食物、锻炼和测量值的每日摘要。你还没有可用的食物、锻炼或测量日志页面，因此尝试实现每日摘要没有意义，因为你无法记录任何内容。不过，你应该考虑这些摘要将如何从默认视图中显示。目前，你应该考虑为这三个控件创建占位符。图 4-8 显示了当你最终完成所有三个摘要控件时，此更新后的用户主页应该是什么样子。

![](img/48bd489c833bd759ce4dd6ba5f9656fe_179_0.png)

## 解决方案

现在是时候查看本章概述的功能的解决方案了。在本节中，你将学习：

- **导航菜单：** 如何使用 Silverlight 工具包中的新 `Accordion` 控件创建导航菜单。
- **仪表板：** 最后，将查看仪表板，你将开始构建每日健身仪表板的雏形。虽然你仍然无法输入食物、锻炼或测量值，但可以为这些摘要控件设置一些占位符。
- **账户设置：** 在上一章中，你了解到使用新的 `DataForm` 控件结合 WCF RIA 服务验证功能注册用户是多么容易。在本章中，你将了解如何在不使用 `DataForm` 的情况下利用验证功能，在你自己的自定义数据输入屏幕中，使用户能够更新现有的账户设置，例如电子邮件地址、安全问题/答案和密码。
- **主题：** 如何使用 Silverlight 控件工具包中提供的主题，让用户为网站选择首选主题。
- **网站公告：** 提供网站公告的要求将在本节中得到满足，通过使用控件模板和 `ChildWindow` 控件，这再简单不过了。

从本解决方案部分中最重要的收获是，对 Silverlight 4 和 Silverlight 工具包所做的改进，使得所有这些事情比运行时的早期版本容易实现得多。





## 全局变量

在深入介绍本章解决方案包含的各种功能和控件之前，我想先向您展示 FitnessTrackerPlus 应用程序中一个将在本书其他部分使用的重要组件。如前面在本章中讨论过的，ASP.NET 中可用的 Session 对象在客户端并没有真正的替代方案。当然，由于 Silverlight 应用程序仅在客户端运行，它们持有各种对象状态没有任何问题。FitnessTrackerPlus 有一个 Globals.cs 文件，在这种情况下它取代了来自 ASP.NET 的传统 Session 对象。现在，在 Silverlight 应用程序中跨多个页面共享变量大约有一百零一种方法。您可以使用隔离存储功能，甚至可以创建自己的应用程序级字典变量并将其命名为 Session。

对于此特定应用程序，只需要将少数几个变量在整个应用程序中可用，因此一个保存静态变量的单个静态类就足够了。随着需要共享的变量被要求，它们将被添加到此文件中。前两个是当前 UserInformation 实例和当前选定的日期。您将在下一章中了解为什么需要保存选定日期而不是当前日期。FitnessTrackerPlus 中的几乎每个页面都需要使用当前 UserInformation 对象的某些属性。为了避免对 UserInformationService 进行重复调用，您应该在成功登录后检索当前 UserInformation 对象并将其存储在静态 Globals 类中。清单 4-4 显示了 Globals 类的代码。

## 清单 4-4: Globals.cs (位于 FitnessTrackerPlus 项目中)

```
LISTING 4-4: Globals.cs (located in the FitnessTrackerPlus project)

using System;
using FitnessTrackerPlus.Web.Data;
using System.Windows.Controls;

namespace FitnessTrackerPlus
{
    public static class Globals
    {
        public static UserInformation CurrentUser = null;
        public static DateTime SelectedDate = DateTime.Now;
    }
}
```

## 导航菜单

导航菜单是网站其余部分的入口。在传统的 ASP.NET 网站中，通常会利用可用的标准菜单控件之一，并与站点地图一起使用，以向用户呈现可用页面列表。Silverlight 没有任何这样的控件或类似站点地图的机制，但它确实为您提供了制作丰富菜单系统所需的工具，只需很少的代码自定义。通过使用 Silverlight 工具包中的新 Accordion 控件，您可以创建一个菜单，该菜单可随鼠标单击自动展开和收缩，并带有自己的动画。

## 用户界面

NavigationMenu 控件的用户界面由一个 Accordion 控件和多个 AccordionItem 控件组成。设计要求是一个垂直的导航链接列表。每个链接都应有一个图标，后跟导航链接的一些文本。Accordion 中的每个项目还应有一个子菜单，由用于导航到子页面的 HyperlinkButton 控件组成。每个 Accordion 控件都有一个 Items 属性，允许您添加 AccordionItem 控件。每个 AccordionItem 控件包含可根据您的需求自定义的 Header 和 Content 属性。在此示例中，您将使用 Header 来显示图标和特性文本。您将使用 Content 属性来托管任何子菜单项。清单 4-5 显示了 NavigationMenu 的代码，其中包含一个 AccordionItems 集合，将引导用户进入 Dashboard、Food Log、Exercise Log、Measurement Log 和 Public Journal 页面。清单 4-5 显示了 NavigationMenu 控件的 XAML 代码。

## 清单 4-5: NavigationMenu.xaml (位于 FitnessTrackerPlus 项目中)

```
<UserControl x:Class="FitnessTrackerPlus.Controls.NavigationMenu"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    xmlns:toolkit="clr-namespace:System.Windows.Controls;assembly=System.Windows.Controls.Layout.Toolkit;"
    <toolkit:Accordion x:Name="NavigationMenu" TargetType="toolkit:AccordionItem">
        <Style x:Key="NavigationMenuStyle" TargetType="toolkit:Accordion">
            <Setter Property="ExpandDirection" Value="Down" />
            <Setter Property="Cursor" Value="Hand" />
        </Style>
        <Style x:Key="NavigationMenuItemStyle" TargetType="toolkit:AccordionItem">
        <Style x:Key="NavigationMenuItemHeaderPanelStyle" TargetType="StackPanel">
            <Setter Property="Orientation" Value="Horizontal" />
            <Setter Property="Margin" Value="0,0,0,10" />
        </Style>
        <Style x:Key="NavigationMenuItemContentPanelStyle" TargetType="StackPanel">
            <Setter Property="Margin" Value="0,10,0,0" />
        </Style>
        <Style x:Key="NavigationMenuItemTextStyle" TargetType="TextBlock">
            <Setter Property="Margin" Value="10,0,0,0" />
            <Setter Property="FontWeight" Value="Bold" />
        </Style>
        <Style x:Key="NavigationMenuFoodLogImageStyle" TargetType="Image">
            <Setter Property="Source" Value="Images/foods.png" />
            <Setter Property="Height" Value="20" />
            <Setter Property="Width" Value="30" />
        </Style>
        <Style x:Key="NavigationMenuExerciseLogImageStyle" TargetType="Image">
<Setter Property="Source" Value="/Images/exercises.png" />
<Setter Property="Height" Value="20" />
<Setter Property="Width" Value="30" />
</Style>
<Style x:Key="NavigationMenuMeasurementImageStyle"
TargetType="Image">
<Setter Property="Source" Value="/Images/measurements.png" />
<Setter Property="Height" Value="20" />
<Setter Property="Width" Value="30" />
</Style>
<Style x:Key="NavigationMenuPublicJournalImageStyle"
TargetType="Image">
<Setter Property="Source" Value="/Images/journal.png" />
<Setter Property="Height" Value="20" />
<Setter Property="Width" Value="30" />
</Style>
<Style x:Key="NavigationMenuHomeImageStyle" TargetType="Image">
<Setter Property="Source" Value="/Images/home.png" />
<Setter Property="Height" Value="20" />
<Setter Property="Width" Value="30" />
</Style>
<Style x:Key="NavigationMenuLogoutImageStyle" TargetType="Image">
<Setter Property="Source" Value="/Images/logout.png" />
<Setter Property="Height" Value="20" />
<Setter Property="Width" Value="30" />
</Style>
</UserControl.Resources>
<toolkit:Accordion x:Name="MenuItems" Style="{StaticResource NavigationMenuStyle}">
<toolkit:AccordionItem Tag="#Dashboard" Style="{StaticResource NavigationMenuItemStyle}">
<toolkit:AccordionItem.Header>
<StackPanel Style="{StaticResource NavigationMenuItemHeaderPanelStyle}">
<Image Style="{StaticResource NavigationMenuHomeImageStyle}" />
<TextBlock Text="Home" Style="{StaticResource NavigationMenuItemTextStyle}" />
</StackPanel>
</toolkit:AccordionItem.Header>
<toolkit:AccordionItem.Content>
<StackPanel Style="{StaticResource NavigationMenuItemContentPanelStyle}">
<HyperlinkButton x:Name="DashboardLink"
Content="Dashboard" Tag="#Dashboard" Style="{StaticResource NavigationMenuItemLinkStyle}" />
</StackPanel>
</toolkit:AccordionItem.Content>
</toolkit:AccordionItem>
<HyperlinkButton x:Name="AccountSettingsLink"
Content="Account Settings" Tag="#AccountSettings" Style="{StaticResource NavigationMenuItemLinkStyle}" />
</toolkit:AccordionItem.Content>
<toolkit:AccordionItem.Tag>
<toolkit:AccordionItem Tag="#FoodLog">
<toolkit:AccordionItem.Header>
```

## 清单 4-5（续）

```
<StackPanel Style="{StaticResource
NavigationMenuItemHeaderPanelStyle}">
    <Image Style="{StaticResource
NavigationMenuFoodLogImageStyle}" />
    <TextBlock Text="Foods" Style="{StaticResource
NavigationMenuItemTextStyle}" />
</StackPanel>
<toolkit:AccordionItem.Header>
    <toolkit:AccordionItem.Content>
        <StackPanel Style="{StaticResource
NavigationMenuItemContentPanelStyle}">
            <HyperlinkButton x:Name="FoodLogLink"
Content="Food Log" Tag="#FoodLog" Style="{StaticResource
NavigationMenuItemLinkStyle}" />
        </StackPanel>
    </toolkit:AccordionItem.Content>
</toolkit:AccordionItem>
<toolkit:AccordionItem Tag="#ExerciseLog">
    <toolkit:AccordionItem.Header>
        <StackPanel Style="{StaticResource
NavigationMenuItemHeaderPanelStyle}">
            <Image Style="{StaticResource
NavigationMenuExerciseLogImageStyle}" />
            <TextBlock Text="Exercises"
Style="{StaticResource NavigationMenuItemTextStyle}" />
        </StackPanel>
    </toolkit:AccordionItem.Header>
    <toolkit:AccordionItem.Content>
        <StackPanel Style="{StaticResource
NavigationMenuItemContentPanelStyle}">
            <HyperlinkButton x:Name="ExerciseLogLink"
Content="Exercise Log" Tag="#ExerciseLog" Style="{StaticResource
NavigationMenuItemLinkStyle}" />
        </StackPanel>
    </toolkit:AccordionItem.Content>
</toolkit:AccordionItem>
<toolkit:AccordionItem Tag="#MeasurementLog">
    <toolkit:AccordionItem.Header>
        <StackPanel Style="{StaticResource
NavigationMenuItemHeaderPanelStyle}">
            <Image Style="{StaticResource
NavigationMenuMeasurementLogImageStyle}" />
            <TextBlock Text="Measurements"
Style="{StaticResource NavigationMenuItemTextStyle}" />
        </StackPanel>
    </toolkit:AccordionItem.Header>
    <toolkit:AccordionItem.Content>
        <StackPanel Style="{StaticResource
NavigationMenuItemContentPanelStyle}">
            <HyperlinkButton x:Name="MeasurementLogLink"
Content="Measurement Log" Tag="#MeasurementLog" Style="{StaticResource
NavigationMenuItemLinkStyle}" />
        </StackPanel>
    </toolkit:AccordionItem.Content>
</toolkit:AccordionItem>
</StackPanel>
```



```
</toolkit:AccordionItem.Content>
</toolkit:AccordionItem>

<toolkit:AccordionItem Tag="Logout">
    <toolkit:AccordionItem.Header>
        <StackPanel Style="{StaticResource NavigationMenuItemHeaderPanelStyle}">
            <Image Style="{StaticResource NavigationMenuLogoutImageStyle}" />
            <TextBlock Text="Logout" Style="{StaticResource NavigationMenuItemTextStyle}" />
        </StackPanel>
    </toolkit:AccordionItem.Header>
    <toolkit:AccordionItem.Content>
    </toolkit:AccordionItem.Content>
</toolkit:AccordionItem>
</toolkit:Accordion>
</UserControl>
```

每个 AccordionItem 的 Tag 属性都设置为与 App.xaml 文件中的 UriMapping 条目匹配的值。在上一章中，你在 UriMapper 中添加了与几个主站点页面对应的条目。现在你只需要为 NavigationMenu 控件中定义的所有链接添加其他条目即可。以下代码显示了更新后的 UriMapper 声明。

```
<uri:UriMapper x:Key="UriMap">
    <uri:UriMapping Uri="Home"
        MappedUri="/Views/Home.xaml" />
    <uri:UriMapping Uri="About"
        MappedUri="/Views/About.xaml" />
    <uri:UriMapping Uri="Contact"
        MappedUri="/Views/Contact.xaml" />
    <uri:UriMapping Uri="Privacy"
        MappedUri="/Views/Privacy.xaml" />
    <uri:UriMapping Uri="Signup"
        MappedUri="/Views/Signup.xaml" />
    <uri:UriMapping Uri="Terms"
        MappedUri="/Views/Terms.xaml" />
    <uri:UriMapping Uri="UserHome"
        MappedUri="/Views/UserHome.xaml" />
    <uri:UriMapping Uri="Dashboard"
        MappedUri="/Views/Dashboard/Dashboard.xaml" />
    <uri:UriMapping Uri="AccountSettings"
        MappedUri="/Views/Dashboard/AccountSettings.xaml" />
    <uri:UriMapping Uri="FoodLog"
        MappedUri="/Views/Food/FoodLog.xaml" />
    <uri:UriMapping Uri="ExerciseLog"
        MappedUri="/Views/Exercise/ExerciseLog.xaml" />
    <uri:UriMapping Uri="MeasurementLog"
        MappedUri="/Views/Measurement/MeasurementLog.xaml" />
</uri:UriMapper>
```

位于 FitnessTrackerPlus 项目中的 App.xaml 代码片段

当用户进行选择时，Accordion 控件本身会触发 SelectionChanged 事件。每个子菜单项由一个 HyperlinkButton 组成，它会触发自己的单击事件。子菜单项也有自己的 Tag 属性，你将使用它来强制嵌套导航 Frame 加载相应的页面。基本上，这就是使 NavigationMenu 用户界面正常工作所需的全部内容。

## 数据库、数据访问、业务逻辑

如设计中所述，NavigationMenu 控件不需要额外的数据库或数据访问代码。也不需要额外的业务逻辑代码。该控件的所有功能都包含在代码隐藏文件中。

### 用户界面代码隐藏

该控件代码隐藏所需的第一步是为每个子菜单 HyperlinkButton 控件设置一些 Click 事件处理程序。你应该在页面的 Loaded 事件中执行此操作，以确保控件可用。在以下代码中，每个 HyperlinkButton 控件的 Click 事件都映射到 NavigationLink_Click 事件处理程序方法，主 Accordion 控件已分配了 SelectionChanged 事件处理程序。

```
Loaded += (s, e) => {
    MenuItems.SelectionChanged += new
    SelectionChangedEventHandler(NavigationMenu_SelectionChanged);

    DashboardLink.Click += new RoutedEventHandler(NavigationLink_Click);
    AccountSettingsLink.Click += new RoutedEventHandler(NavigationLink_Click);
    FoodLogLink.Click += new RoutedEventHandler(NavigationLink_Click);
    ExerciseLogLink.Click += new RoutedEventHandler(NavigationLink_Click);
    MeasurementLogLink.Click += new RoutedEventHandler(NavigationLink_Click);
};
```

位于 FitnessTrackerPlus 项目中的 NavigationMenu.xaml.cs 代码片段

下一步是处理 Accordion 事件处理程序，在此例中为 NavigationMenu_SelectionChanged 方法。如以下代码所示，从单击的 AccordionItem 中提取 Tag 值，并触发自定义 NavigationMenuItemSelected 事件，以便事件的侦听器可以处理导航到正确的 URI 片段。

```
public class NavigationMenuEventArgs
{
    public string NextAction { get; set; }

    public NavigationMenuEventArgs() { }

    public NavigationMenuEventArgs(string nextAction)
    {
        NextAction = nextAction;
    }
}

public delegate void NavigationMenuEventHandler(object sender, NavigationMenuEventArgs e);
public event NavigationMenuEventHandler NavigationMenuItemSelected;
private void FireNavigationEvent(string nextAction)
{
    if (!String.IsNullOrEmpty(nextAction))
    {
        NavigationMenuItemSelected(this,
            new NavigationMenuEventArgs(nextAction));
    }
}
private void NavigationMenu_SelectionChanged(object sender,
    SelectionChangedEventArgs e)
{
    string nextAction = (MenuItems.SelectedItem as AccordionItem).Tag.ToString();
    if (NavigationMenuItemSelected != null)
        FireNavigationEvent(nextAction);
}
```

位于 FitnessTrackerPlus 项目中的 NavigationMenu.xaml.cs 代码片段

处理子菜单项 Click 事件处理程序与主 Accordion 控件的处理程序非常相似。在以下代码中，提取 Tag 属性的值并将其传递给 FireNavigationEvent 方法，从而产生与 Accordion SelectionChanged 事件处理程序基本相同的行为。

![](img/48bd489c833bd759ce4dd6ba5f9656fe_186_0.png)

```
private void NavigationLink_Click(object sender, RoutedEventArgs e)
{
    string nextAction = (sender as HyperlinkButton).Tag.ToString();
    FireNavigationEvent(nextAction);
}
```

位于 FitnessTrackerPlus 项目中的 NavigationMenu.xaml.cs 代码片段

如果能将所有这些都放在一个方法中完成就好了，但由于 Accordion SelectionChanged 事件处理程序需要带有 SelectionChangedEventArgs 参数的方法签名，而 HyperlinkButton 使用标准 RoutedEventArgs 参数，因此你需要维护两个处理程序。

## 用户主页

如设计阶段所讨论，主页有几项主要职责，例如提供导航到网站的其他区域、提供切换主题的功能，以及负责欢迎用户访问网站。这是用户登录后看到的第一个页面，需要具有非常简单、易于遵循的界面。只需左侧的导航菜单、欢迎消息、一些可供选择的主题，以及 Dashboard 控件和任何其他需要显示的页面的占位符即可。

### 用户界面

主页的用户界面实际上非常简单。我之前已经讨论过如何继续使用嵌套导航 Frame，因此我不会重复那部分内容。除了嵌套导航 Frame 之外，你还会有一个单独的 NavigationMenu 控件。你可能已经注意到，在 FitnessTrackerPlus 的用户界面代码中，我一直建议使用 DockPanel 控件进行整体布局。这是一个很棒的控件，最初是在 Silverlight Toolkit 中引入的，但现在实际上是 Silverlight 4 运行时的一部分，可以在 System.Windows.Controls 程序集中找到。你总是可以想办法使用 Grid 和 StackPanel 控件实现类似的布局，但 DockPanel 使得对齐和填充等操作变得容易得多。

你可以在清单 4-6 中看到，DockPanel 包含 NavigationMenu 控件和嵌套导航 Frame 控件。DockPanel 的 LastChildFill 属性设置为 true，这会强制导航 Frame 扩展到所有剩余区域。其妙处在于，当用户放大浏览器窗口时，导航 Frame 会自动扩展，而 NavigationMenu 保持不变。你不需要编写任何复杂代码来跟踪浏览器窗口大小并相应调整导航 Frame 内容的大小。我仍然认为这是运行时中最有用的控件之一，而且使用得不够多。

> InnerNavigation 控件的默认源为 Dashboard。这样做是为了确保 Dashboard 控件（你很快就会看到）始终是用户主页上显示的第一个项目。该控件将显示欢迎消息、公告、食物、运动和测量摘要控件。

### 清单 4-6：UserHome.xaml（位于 FitnessTrackerPlus 项目中）

```
<navigation:Page x:Class="FitnessTrackerPlus.Views.UserHome"
xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
xmlns:System="Windows.Controls.assembly=System.Windows.Controls.Navigation"
xmlns:controls="clr-namespace:System.Windows.Controls;assembly=System.Windows.Controls"
xmlns:fitnesstrackerplus="clr-namespace:FitnessTrackerPlus.Controls"
Title="FitnessTrackerPlus User Home">
<navigation:Page.Resources>
<Style x:Key="MainDockPanelStyle" TargetType="controls:DockPanel">
<Setter Property="LastChildFill" Value="True" />
</Style>
<Style x:Key="NavigationMenuStyle"
TargetType="fitnesstrackerplus:NavigationMenu">
<Setter Property="controls:DockPanel.Dock" Value="Left" />
</Style>
<Style x:Key="InnerFrameStyle" TargetType="navigation:Frame">
<Setter Property="HorizontalContentAlignment"
Value="Stretch" />
```





## 数据库、数据访问、业务逻辑

如“设计”部分所述，用户主页不需要新的数据库表或 LINQ to SQL 类。由于此页主要是其他内容的占位符，其主要重点是通过侦听 NavigationMenu 控件触发的事件来提供导航。因此，用户主页不需要额外的业务逻辑。

## 用户界面代码隐藏文件

无需担心新的业务逻辑或 LINQ to SQL 类，你只需在代码隐藏中实现 NavigationMenu 的事件处理程序。你已经看到，NavigationMenu 控件通过触发包含要导航到的 URI 的事件来发挥作用。在清单 4-7 中，用户主页只是连接该事件，并使用内部导航 Frame 上的 Navigate 方法，以确保显示请求的内容。

![](img/48bd489c833bd759ce4dd6ba5f9656fe_188_0.png)

## 清单 4-7: UserHome.xaml.cs (位于 FitnessTrackerPlus 项目中)

```
using System;
using System.Windows.Controls;
using System.Windows.Navigation;
using FitnessTrackerPlus.Controls;
namespace FitnessTrackerPlus.Views
{
public partial class UserHome : Page
{
public UserHome()
{
InitializeComponent();
}
}
#region Control Event Handlers
protected override void OnNavigatedTo(NavigationEventArgs e)
{
base.OnNavigatedTo(e);
NavigationService.FragmentNavigation += new
FragmentNavigationEventHandler(NavigationService_FragmentNavigation);
NavigationMenu.NavigationMenuItemSelected += new
NavigationMenu.NavigationMenuEventHandler(NavigationMenu_NavigationMenuItemSelected);
}

private void NavigationService_FragmentNavigation(object sender,
FragmentNavigationEventArgs e)
{
    // Extract the fragment URI and navigate to the desired page
    // this should be FoodLog, ExerciseLog, MeasurementLog, etc...
    if (!String.IsNullOrEmpty(e.Fragment))
    {
        InnerNavigation.Navigate(new Uri(e.Fragment,
        UriKind.Relative));
    }
}

private void NavigationMenu_NavigationMenuItemSelected(object sender,
FitnessTrackerPlus.Controls.NavigationMenuEventArgs e)
{
    // If the user clicked logout handle it as a special case
    // log the user out of the site and navigate to the main home page
    if (e.NextAction == "Logout")
    {
        WebContext.Current.Authentication.LoggedOut += (se, ev) =>
        {
            NavigationService.Navigate(new Uri("Home",
            UriKind.Relative));
        };
        WebContext.Current.Authentication.Logout(false);
    }
    else
    NavigationService.Navigate(new Uri(e.NextAction,
    UriKind.Relative));
    }
#endregion
)
)
```

在清单 4-7 中，你可能注意到 NavigationMenuEventArgs 处理程序中的一个特殊情况。当用户希望退出网站时，NavigationMenu 会触发注销 URI。由于此操作没有实际页面可加载，因此只需导航回主站点主页即可处理此特殊情况。当调用 WebContext.Current.Logout 方法时，身份验证服务将负责删除会话中存在的实际身份验证令牌。

## 仪表板

你现在已就绪用户主页和导航菜单系统。如果运行应用程序并登录，你将看到导航菜单及其右侧的空白区域。以下部分介绍了仪表板页面，这是导航 Frame 显示的第一个可用视图。仪表板控件将是每次登录后显示的默认视图。你需要使用之前在 Globals 类中存储的 UserInformation 对象，以向用户显示自定义欢迎消息。此外，此仪表板页面还需要包含网站公告以及食物、运动和测量摘要控件。你不会对最后提到的三个控件进行任何实现，但至少会有占位符和基本 UI 布局。

## 用户界面

对于用户界面，你需要将屏幕分为四个相等的部分。你需要显示网站公告以及食物、运动和测量摘要。理想情况下，当浏览器窗口扩展时，这四个控件应随之等比例增大。清单 4-8 显示，你可以通过在 Grid 行和列定义中使用 * 表示法轻松实现此效果。通过将行高设置为 `5*`、列宽设置为 `5*`，你将基本上得到两行两列，每行占用可用高度的 50%，每列占用可用宽度的 50%。Grid 定义要求两行两列，将 Grid 分为四个相等的部分，每个部分将包含一个摘要控件或网站公告。

## 清单 4-8: Dashboard.xaml (位于 FitnessTrackerPlus 项目中)

```
<navigation:Page x:Class="FitnessTrackerPlus.Views.Dashboard.FitnessDashboard"
xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
xmlns:navigation="clr-namespace:System.Windows.Controls;assembly=System.Windows.Controls.Navigation"
xmlns:controls="clr-namespace:System.Windows.Controls;assembly=System.Windows.Controls.Navigation"
xmlns:Windows="clr-namespace:System.Windows;assembly=System.Windows.Controls"
xmlns:FitnessTrackerPlus="clr-namespace:FitnessTrackerPlus.Views.Dashboard"
Title="FitnessTrackerPlus-Fitness Dashboard">
<navigation:Page.Resources>
<Style x:Key="WelcomeAreaDockChildStyle" TargetType="controls:DockPanel">
<Setter Property="LastChildFill" Value="False" />
<Setter Property="Margin" Value="10,0" />
</Style>
<Style x:Key="WelcomeTextStyle" TargetType="TextBlock">
<Setter Property="FontSize" Value="14" />
</Style>
<Style x:Key="CurrentDateStyle" BasedOn="{StaticResource
WelcomeTextStyle}" TargetType="TextBlock">
<Setter Property="Margin" Value="0,0,10,0" />
<Setter Property="controls:DockPanel.Dock" Value="Right" />
</Style>
<Style x:Key="SummaryControlStyle" TargetType="UserControl">
LISTING 4-8 (continued)

<Setter Property="Margin" Value="10" />
</Style>
</navigation:Page.Resources>
<Grid x:Name="LayoutRoot">
<Grid.RowDefinitions>
<RowDefinition Height="20" />
<RowDefinition Height="5*" />
<RowDefinition Height="5*" />
</Grid.RowDefinitions>
<Grid.ColumnDefinitions>
<ColumnDefinition Width="5*" />
<ColumnDefinition Width="5*" />
</Grid.ColumnDefinitions>
<controls:DockPanel Style="{StaticResource WelcomeAreaDockStyle}"
Grid.Row="0" Grid.Column="0" Grid.ColumnSpan="2">
<TextBlock x:Name="UserName" Style="{StaticResource WelcomeTextStyle}" />
<TextBlock x:Name="CurrentDate" Style="{StaticResource CurrentDateStyle}" />
</controls:DockPanel>
<fitnesstrackerplus:Announcements x:Name="Announcements"
Style="{StaticResource SummaryControlStyle}" Grid.Row="1" Grid.Column="0" />
<fitnesstrackerplus:MeasurementSummary x:Name="MeasurementSummary"
Style="{StaticResource SummaryControlStyle}" Grid.Row="0" Grid.Column="1" />
<fitnesstrackerplus:ExerciseSummary x:Name="ExerciseSummary"
Style="{StaticResource SummaryControlStyle}" Grid.Row="2" Grid.Column="0" />
</Grid>
</navigation:Page>
```

如果运行应用程序，你会注意到所有四个区域都会随浏览器窗口大小一起扩展，在 ASP.NET 中若不大量使用 JavaScript，这种效果很难实现。图 4-9 显示了当前的网站，包含 NavigationMenu 和 Dashboard。

## 数据库、数据访问、业务逻辑

这可能听起来像重复唱老调，但再次强调，要让此仪表板控件运行起来，不需要新的数据库或数据访问类。别担心——你很快就会添加数据库表和 LINQ to SQL 类。从许多方面来说，这证明了使用类似 LINQ to SQL 的框架以及新的 WCF RIA Services 的强大之处，因为以前必须手动创建的大量乏味的中间层代码现在由向导生成，要在自己的解决方案中让其运行起来，实际上不需要太多自定义。

## 用户界面代码隐藏文件

仪表板控件有一个非常简单的代码隐藏文件，如清单 4-9 所示，它基本上只是加载各种摘要控件，加载网站公告，并将欢迎消息设置为当前用户的电子邮件地址。最后，会更新并显示当前日期。





![](img/48bd489c833bd759ce4dd6ba5f9656fe_192_0.png)

图 4-9

可在 Wrox.com 上下载

## 清单 4-9: Dashboard.xaml.cs (位于 FitnessTrackerPlus 项目中)

```
using System;
using System.Windows.Controls;
using System.Windows.Navigation;
using FitnessTrackerPlus.Web.Data;

namespace FitnessTrackerPlus.Views.Dashboard
{
    public partial class FitnessDashboard : Page
    {
        public FitnessDashboard()
        {
            InitializeComponent();
        }
    }

    #region Control Event Handlers

    protected override void OnNavigatedTo(NavigationEventArgs e)
    {
        Announcements.LoadAnnouncements();
        FoodSummary.LoadFoodSummary();
        ExerciseSummary.LoadExerciseSummary();
        MeasurementSummary.LoadMeasurementSummary();

        UserName.Text = String.Format("Welcome {0}",
        Globals.CurrentUser.email_address);
        CurrentDate.Text = DateTime.Now.ToLongDateString();

    #endregion
    }
}
```

## 账户设置

还记得不久前我吹嘘只需少量代码就能做到这一步吗？你可能以为这会轻而易举。好吧，现在你将迎来本章的第一个真正挑战。“设计”部分要求用户能够修改现有的账户设置，例如电子邮件地址、密码、安全问题和安全答案。你可能会认为，在这里使用在用户注册时效果很好的 DataForm 控件是个完美的选择。正如老话说的——如果好得令人难以置信，那在本例中，它确实如此。

你可能认为这个功能很简单，只需获取 Globals 类中存储的 UserInformation 对象并将其传递给 DataForm。让 DataForm 完成所有工作，实现一个 UpdateUser 方法，然后就万事大吉了。不幸的是，事情并非如此简单；虽然这种方法用于更新电子邮件地址和安全问题效果很好，但当用户更新当前密码或安全答案时，一切都会付诸东流。你有任何想法知道为什么这可能不是个好主意吗？好吧，我给你一个快速提示——思考一下从 UserInformationService 检索后，UserInformation 对象中密码和安全答案的值可能是什么样子。如果你猜到这些变量的值是加密的，恭喜你——你没赢到什么，但至少我知道你上一章听讲了。由于这些值是加密的，你不能只是将 UserInformation 对象绑定到 DataForm 并像在用户注册屏幕上那样使用生成的表单；对于账户设置页面，你需要提前多做一些工作。好消息是，你仍然可以轻松使用在 UserInformation 对象上创建的验证元数据，因此客户端验证仍然可以同样轻松地工作。让我们看看这一切将如何工作。

### 用户界面

对于用户界面，你现在知道不能只使用 DataForm，当然那是最简单的解决方案。因此，你需要手动创建一个数据输入表单，提供电子邮件地址、密码、安全问题和安全答案字段。可以对电子邮件地址和安全问题使用常规 TextBox 控件，但对于密码、确认密码和安全答案字段，应使用 PasswordBox 控件。清单 4-10 显示了账户设置页面的 XAML 代码。

## 清单 4-10: AccountSettings.xaml (位于 FitnessTrackerPlus 项目中)

```
<navigation:Page x:Class="FitnessTrackerPlus.Views.Dashboard.AccountSettings"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
    xmlns:nav="clr-namespace:System.Windows.Controls.Navigation;assembly=System.Windows.Controls.Navigation"
    xmlns:controls="clr-namespace:System.Windows.Controls;assembly=System.Windows.Controls"
    xmlns:data="clr-namespace:System.Windows.Controls.Data;assembly=System.Windows.Controls.Data.DataForm"
    xmlns:fitnesstrackerplus="clr-namespace:FitnessTrackerPlus.Controls"
    Title="FitnessTrackerPlus Account Settings">
    <navigation:Page.Resources>
    <Style x:Key="AccountSettingsHeaderStyle" BasedOn="{StaticResource HeaderTextStyle}" TargetType="TextBlock">
    <Setter Property="Text" Value="Account Settings" />
    </Style>
    <Style x:Key="AccountSettingsBorderStyle" TargetType="Border">
    <Setter Property="BorderBrush" Value="#FF000000" />
    <Setter Property="BorderThickness" Value="5" />
    <Setter Property="CornerRadius" Value="5" />
    <Setter Property="Width" Value="400" />
    <Setter Property="HorizontalAlignment" Value="Center" />
    </Style>
    <Style x:Key="AccountSettingsContainerPanelStyle" TargetType="StackPanel">
    <Setter Property="HorizontalAlignment" Value="Center" />
    </Style>
    <Style x:Key="AccountSettingsStackPanelStyle" TargetType="StackPanel">
    <Setter Property="Orientation" Value="Horizontal" />
    </Style>
    <Style x:Key="AccountSettingsTextStyle" TargetType="TextBlock">
    <Setter Property="HorizontalAlignment" Value="Right" />
    <Setter Property="Margin" Value="10, 10, 0, 0" />
    <Setter Property="Width" Value="120" />
    <Setter Property="FontWeight" Value="Bold" />
    </Style>
    <Style x:Key="AccountSettingsTextBoxStyle" TargetType="TextBox">
    <Setter Property="HorizontalAlignment" Value="Right" />
    <Setter Property="Margin" Value="10,10,0,0" />
    <Setter Property="Width" Value="200" />
    </Style>
    <Style x:Key="AccountSettingsPasswordBoxStyle" TargetType="PasswordBox">
    <Setter Property="HorizontalAlignment" Value="Right" />
    <Setter Property="Margin" Value="10,10,0,0" />
    <Setter Property="Width" Value="200" />
    </Style>
    <Style x:Key="AccountSettingsButtonStyle" TargetType="Button">
    <Setter Property="HorizontalAlignment" Value="Right" />
    <Setter Property="Margin" Value="0,10" />
    </Style>
    </navigation:Page.Resources>
```

### 清单 4-10（续）

```
<StackPanel>
    <TextBlock Style="{StaticResource AccountSettingsHeaderStyle}" />
    <Border Style="{StaticResource AccountSettingsBorderStyle}">
        <StackPanel x:Name="AccountSettingsPanel"
            Style="{StaticResource AccountSettingsContainerPanelStyle}">
            <StackPanel.Style>
                <StaticResource ResourceKey="AccountSettingsPanelStyle" />
            </StackPanel.Style>
            <TextBlock Text="Email Address." Style="{StaticResource AccountSettingsTextBoxStyle}" />
            <TextBox x:Name="Email" Text="{Binding email_address}" Style="{StaticResource AccountSettingsTextBoxStyle}" />
            </StackPanel>
            <StackPanel.Style>
                <StaticResource ResourceKey="AccountSettingsStackPanelStyle" />
            </StackPanel.Style>
            <TextBlock Text="Password:" Style="{StaticResource AccountSettingsTextStyle}" />
            <PasswordBox x:Name="Password" Style="{StaticResource AccountSettingsPasswordBoxStyle}" />
            </StackPanel>
            <StackPanel.Style>
                <StaticResource ResourceKey="AccountSettingsStackPanelStyle" />
            </StackPanel.Style>
            <TextBlock Text="Confirm Password:" Style="{StaticResource AccountSettingsTextStyle}" />
            <PasswordBox x:Name="ConfirmPassword" Style="{StaticResource AccountSettingsPasswordBoxStyle}" />
            </StackPanel>
            <StackPanel.Style>
                <StaticResource ResourceKey="AccountSettingsStackPanelStyle" />
            </StackPanel.Style>
            <TextBlock Text="Security Question:" Style="{StaticResource AccountSettingsTextStyle}" />
            <TextBox x:Name="SecurityQuestion" Text="{Binding security_question}" Style="{StaticResource AccountSettingsTextBoxStyle}" />
            </StackPanel>
            <StackPanel.Style>
                <StaticResource ResourceKey="AccountSettingsStackPanelStyle" />
            </StackPanel.Style>
            <TextBlock Text="Security Answer:" Style="{StaticResource AccountSettingsTextStyle}" />
            <PasswordBox x:Name="SecurityAnswer" Style="{StaticResource AccountSettingsPasswordBoxStyle}" />
            </StackPanel>
            <Button Content="Save Changes" x:Name="SaveChanges" Style="{StaticResource AccountSettingsButtonStyle}" />
            </StackPanel>
        </Border>
    </StackPanel>
</navigation:Page>
```

尽管你不会使用 DataForm 控件，但仍可以在本页面上使用数据绑定。注意电子邮件和安全问题字段如何绑定到 email_address 和 security_answer。通过在父控件上设置 DataContext 属性，这两个字段上仍将有双向绑定生效。你不想绑定到密码、确认



密码，或安全问题答案字段，你很快就会明白原因。即使你没有使用 DataForm 控件，你仍然有一个用最少代码更新账户设置的漂亮数据录入表单。图 4-10 显示了账户设置页面。

![](img/48bd489c833bd759ce4dd6ba5f9656fe_196_0.png)

## 数据库

账户设置不需要新的数据库表。所有正在修改的设置都位于上一章定义的 users 表中，因此此处无需进一步工作。

## 数据访问

在上一章中，你创建了一个包含 users 表中所有必要字段的 UserInformation LINQ to SQL 类文件。在用户界面中，你看到使用了一个额外的 PasswordBox 来捕获 UserInformation 对象的 confirm_password 属性。许多网站都使用 confirm_password 字段，以确保用户更改密码时确实正确输入了新密码。如果确认密码字段与密码字段不匹配，则更新不会发生。强制用户这样输入两次密码可以帮助防止输入新密码时出现任何错误。在网站上更改密码并出现拼写错误，比这更糟糕的事莫过于此。如果没有确认密码字段来双重检查你的输入，你很容易就会被锁定在账户之外，并被迫联系网站管理员。

你不希望 FitnessTrackerPlus 的用户经历所有这些麻烦，因此你应该提供确认密码字段。快速查看 users 表表明 `confirm_password` 字段在任何地方都不存在。你可以将该字段添加到数据库中，但同样，你不想存储任何真正不必要的信息。`confirm_password` 字段实际上仅用于一次客户端新密码验证。LINQ to SQL 将 `UserInformation` 类生成为 partial 类，因此扩展它以包含此新属性不应该是问题。然而，这种方法确实有一个问题。在 Silverlight 2 中，创建“WCF Silverlight 启用”Web 服务时，你可以轻松在单独的 UserInformation.cs 文件中创建另一个 partial 类。从那里，你可以添加 `confirm_password` 属性，并使用 `DataMember` 特性对其进行装饰。这足以让 WCF 将新属性序列化到 Silverlight 客户端。当然，如果你需要更改通知，则需要为新属性实现 `PropertyChanged` 事件。在此实现中，生成的代码可能如下所示：

```csharp
public partial class UserInformation
{
    private string confirm_password_value;

    [DataMember]
    public string confirm_password
    {
        get { return confirm_password_value; }
        set
        {
            confirm_password_value = value;
            if (PropertyChanged != null)
                PropertyChanged(this, new
                PropertyChangedEventArgs("confirm_password"));
        }
    }
}
```

看起来足够简单，对吧？不过，你在 FitnessTrackerPlus 中并没有使用 WCF 服务。你使用的是 WCF RIA Services 框架，不幸的是，它的工作方式并不完全相同。如果你需要添加一个应该序列化到 Silverlight 客户端但不属于原始数据库架构的属性，你有几种选择。第一种可能性是利用 WCF RIA Services 框架的新共享代码功能。在此场景中，你将向 ASP.NET 项目添加一个新的 `UserInformation` partial 类，并将文件命名为 `UserInformation.shared.cs`。在此处，你可以添加 `confirm_password` 属性。shared.cs 文件中存在的任何类、方法或属性都将原样复制到生成的客户端代码中。`UserInformation.shared.cs` 将如下所示，

```csharp
using System.ComponentModel.DataAnnotations;
using System.Web.Ria.Data;
using FitnessTrackerPlus.Web.Data;

namespace FitnessTrackerPlus.Web.Data
{
    public partial class UserInformation
    {
        public string confirm_password { get; set; }
    }
}
```

使用共享代码方法的一大好处是 confirm_password 字段将同时可用于服务器和客户端项目。然而，你在服务器上其实根本不需要 confirm_password 属性——让我们看看替代方案。

替代方案是利用 WCF RIA Services 的新计算属性功能。任何你需要添加到现有实体类但数据库中没有对应字段且仅在 Silverlight 客户端层需要的属性都可以使用此功能。你只需将类文件添加到 Silverlight 项目中，以扩展你希望添加属性的实体。这与我刚才描述的 WCF 情况非常相似，只不过现在你是在客户端扩展实体类。为了在 FitnessTrackerPlus 中实现此功能，你首先需要在 Silverlight 项目中创建一个名为 Computed 的新目录。此文件夹将存储所有为添加额外计算属性而扩展的实体。接下来，创建一个名为 UserInformation 的新 partial 类并添加 confirm_password 属性，如下面的代码所示。

```csharp
namespace FitnessTrackerPlus.Web.Data
{
    public partial class UserInformation
    {
        public string confirm_password { get; set; }
    }
}
```

位于 FitnessTrackerPlus 项目中的代码片段 UserInformation.cs

基本上就这些。现在，当你将 UserInformation 实例添加到 DataForm 时，可以设置对 confirm_password 属性的绑定。

## 业务逻辑

既然你有了新的 confirm_password 计算属性，是时候了解如何验证此属性了。唯一的验证规则是确保 confirm_password 与 password 属性匹配。由于此属性仅存在于客户端，你没有相应的元数据文件来添加验证特性。不过不用担心——你在元数据文件中使用的数据注释也将在此扩展类中正常工作。以下代码显示了带有适当验证注释的更新后的 UserInformation 类：

```csharp
using System.ComponentModel.DataAnnotations;

namespace FitnessTrackerPlus.Web.Data
{
    public partial class UserInformation
    {
        [Display(Name = "Confirm Password:")]
        [CustomValidation(typeof(UserInformationValidation),
            "ValidateConfirmPassword")]
        public string confirm_password { get; set; }
    }
}
```

位于 FitnessTrackerPlus 项目中的代码片段 UserInformation.cs

如前面的代码所示，你没有依赖标准验证注释之一，而是使用了 [CustomValidation] 注释。每当你有一个与 WCF RIA Services 提供的验证注释之一不匹配的验证规则时，你都可以使用 [CustomValidation] 注释装饰属性，指定运行时在执行实体验证时将调用的验证类类型和静态验证方法。在此示例中，你告诉框架查找名为 UserInformationValidation 的类，并使用其 ValidateConfirmPassword 方法来验证 confirm_password 属性。由于此方法仅与计算属性相关，你可以将代码添加到现有的 UserInformation.cs 文件中。清单 4-11 显示了包含计算属性及其自定义验证类的更新后的 UserInformation.cs 文件版本。

### 清单 4-11: UserInformation.cs (位于 FitnessTrackerPlus 项目中)

```csharp
using System.ComponentModel.DataAnnotations;

namespace FitnessTrackerPlus.Web.Data
{
    public partial class UserInformation
    {
        [Display(Name = "Confirm Password:")]
        [CustomValidation(typeof(UserInformationValidation),
        "ValidateConfirmPassword")]
        public string confirm_password { get; set; }
    }

    public class UserInformationValidation
    {
        public static ValidationResult ValidateConfirmPassword(string
        confirm_password, ValidationContext context)
        {
            UserInformation current = context.ObjectInstance as
            UserInformation;

            if (current.password != confirm_password)
            return new ValidationResult("Confirm password and password
            fields must be the same.");

            return null;
        }
    }
}
```

当需要执行实际的自定义验证逻辑时，你可以使用提供的 ValidationContext 来访问正在验证的实体实例。从那里，你可以访问所有属性，包括 confirm_password 计算属性值。有了这些信息，你可以轻松比较 password 和 confirm_password 字段以查看它们是否匹配。如果它们不匹配，你只需返回一个带有适当错误消息的新 ValidationResult，如果你使用 DataForm，则该消息会自动显示给用户。由于你在此处使用自己的自定义数据录入表单，你需要自行处理显示验证错误。




## 用户界面代码隐藏

在代码隐藏中的首要任务是为 SaveChanges 按钮设置事件处理程序。在以下代码中，SaveChanges_Click 事件处理程序方法正在页面的 Loaded 事件中被赋值。

![](img/48bd489c833bd759ce4dd6ba5f9656fe_200_0.png)

```
Loaded += (s, e) =>
{
    SaveChanges.Click += new RoutedEventHandler(SaveChanges_Click);
};
```

位于 FitnessTrackerPlus 项目中的代码片段 AccountSettings.xaml.cs

接下来要确保当前登录用户的账户设置绑定到承载所有数据输入控件的主 StackPanel 控件。在以下代码中，此绑定是在通过重写 OnNavigatedTo 事件时页面导航到时进行的。

![](img/48bd489c833bd759ce4dd6ba5f9656fe_200_1.png)

```
protected override void OnNavigatedTo(NavigationEventArgs e)
{
    AccountSettingsPanel.DataContext = Globals.CurrentUser;
}
```

位于 FitnessTrackerPlus 项目中的代码片段 AccountSettings.xaml.cs

剩下的唯一工作是实现 SaveChanges_Click 方法。在以下代码中，所有数据输入字段的值被收集并分配给 Globals.CurrentUser 对象中的相应属性。每当这些属性的值被分配时，都会检查验证规则。如果任何分配验证失败，将抛出 ValidationException。如果一切检查通过，将调用 UserInformationService 的 UpdateUser 方法以将新的账户设置持久化到数据库。

![](img/48bd489c833bd759ce4dd6ba5f9656fe_200_2.png)

```
private void SaveChanges_Click(object sender, RoutedEventArgs e)
{
    try
    {
        Globals.CurrentUser.email_address = Email.Text;
        Globals.CurrentUser.security_question = SecurityQuestion.Text;
        if (!String.IsNullOrEmpty(Password.Password))
            Globals.CurrentUser.password = Password.Password;
        if (!String.IsNullOrEmpty(ConfirmPassword.Password))
            Globals.CurrentUser.confirm_password = ConfirmPassword.Password;
        if (!String.IsNullOrEmpty(SecurityAnswer.Password))
            Globals.CurrentUser.security_answer = SecurityAnswer.Password;
        context.UpdateUser(Globals.CurrentUser, (UpdateUserCallback) =>
        {
            Password.Password = "";
            ConfirmPassword.Password = "";
            SecurityAnswer.Password = "";
            MessageBox.Show("Your account settings have been successfully updated");
        }, null);
    }
    catch (ValidationException ex)
    {
        MessageBox.Show(ex.ValidationResult.ErrorMessage);
    }
}
```

位于 FitnessTrackerPlus 项目中的代码片段 AccountSettings.xaml.cs

## 主题选择

除了用户友好的主页之外，当今大多数网站都提供多种不同的主题供选择。此外，通常会存储用户的选择，以便首选主题在用户下次登录网站时自动加载。本节介绍了如何在 FitnessTrackerPlus 中实现主题选择。您将创建可用主题列表，并使用 AuthenticationService 将所选主题存储在用户配置文件中。

在早期版本的 Silverlight 中，尝试动态切换主题是一项繁琐的工作，且性能不佳。随着 Silverlight 4 中隐式样式支持的加入，您可以轻松地在运行时切换主题。要开始向 FitnessTrackerPlus 添加主题选择，您需要先将 XAML 文件添加到项目中。首先在 Silverlight 项目中创建一个名为 Themes 的新文件夹，然后导航到 Silverlight 工具包主题的安装位置；通常为 C:\Program Files\Microsoft SDKs\Silverlight\v4.0\Toolkit\Nov09\Themes。如果继续导航到 XAML 目录，您将能够添加每个可用主题。请记住，您可以使用这些主题的 DLL 版本，但很可能需要为 FitnessTrackerPlus 中存在的任何自定义控件添加样式，与其向解决方案添加多个额外的 DLL 项目，不如直接添加 XAML 文件本身，这样可以直接进行编辑。

![](img/48bd489c833bd759ce4dd6ba5f9656fe_201_0.png)

图 4-11

将所需的 XAML 文件添加到项目后，您需要确保已将它们设置为资源文件，如图 4-11 所示。

## 用户界面

主题选择的用户界面由一个 StackPanel 组成，其中包含填充了代表每个可用主题颜色的 Border 和 Rectangle 控件。其理念是用户可以从多种主题颜色中进行选择；单击其中一个 Rectangle 控件将导致整个网站主题发生更改。`Tag` 属性用于存储所请求的实际主题文件的名称。
由于设计要求此主题选择位于页面的横幅区域，您需要将其添加到 MainPage.xaml 文件中。事实上，主题选择区域基本上与登录控件位于同一位置。这意味着您需要根据用户是否已登录网站来切换两者的可见性。清单 4-12 显示了包含主题选择所需控件的 MainPage.xaml 更新版本。请注意，Silverlight Toolkit 中可用的每个主题都有一个彩色的 Rectangle 控件：

## 清单 4-12: MainPage.xaml (位于 FitnessTrackerPlus 项目中)

![](img/48bd489c833bd759ce4dd6ba5f9656fe_202_0.png)

```
<UserControl x:Class="FitnessTrackerPlus.MainPage"
xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
xmlns:navigation="clr-namespace:System.Windows.Controls;
assembly=System.Windows.Controls.Navigation"
xmlns:toolkit="clr-namespace:System.Windows.Controls;
assembly=System.Windows.Controls.Toolkit"
xmlns:userControls="clr-namespace:FitnessTrackerPlus.Controls">
<UserControl.Resources>
<Style x:Key="BannerAreaStyle" TargetType="toolkit:DockPanel">
<Setter Property="Background" Value="Transparent" />
<Setter Property="Height" Value="125" />
<Setter Property="LastChildFill" Value="False" />
<Setter Property="VerticalAlignment" Value="Top" />
<Setter Property="toolkit:DockPanel.Dock" Value="Top" />
</Style>
<Style x:Key="MainDockPanelStyle" TargetType="toolkit:DockPanel">
<Setter Property="LastChildFill" Value="True" />
</Style>
<Style x:Key="LogoBackgroundStyle" TargetType="Border">
<Setter Property="toolkit:DockPanel.Dock" Value="Left" />
</Style>
<Style x:Key="LogoImageStyle" TargetType="Image">
<Setter Property="Source" Value="/Images/Logo.png" />
<Setter Property="Width" Value="300" />
<Setter Property="Height" Value="80" />
<Setter Property="Stretch" Value="Fill" />
<Setter Property="VerticalAlignment" Value="Top" />
</Style>
<Style x:Key="LoginControlStyle" TargetType="userControls:Login">
<Setter Property="toolkit:DockPanel.Dock" Value="Right" />
</Style>
<Style x:Key="MainFrameAreaStyle" TargetType="navigation:Frame">
<Setter Property="Source" Value="Home" />
<Setter Property="UriMapper" Value="{StaticResource UriMapper}" />
<Setter Property="HorizontalContentAlignment"
Value="Stretch" />
<Setter Property="Margin" Value="0,10" />
</Style>
<Style x:Key="FooterAreaStyle" TargetType="StackPanel">
```

## 清单 4-12（续）

```
<Setter Property="HorizontalAlignment" Value="Center" />
<Setter Property="toolkit:DockPanel.Dock" Value="Bottom" />
</Style>
<Style x:Key="FooterLinksAreaStyle" TargetType="StackPanel">
<Setter Property="Orientation" Value="Horizontal" />
<Setter Property="HorizontalAlignment" Value="Center" />
</Style>
<Style x:Key="FooterTextStyle" TargetType="TextBlock">
<Setter Property="FontSize" Value="12" />
</Style>
<Style x:Key="FooterLinksStyle" TargetType="HyperlinkButton">
<Setter Property="FontSize" Value="12" />
</Style>
<Style x:Key="CopyrightTextStyle" TargetType="TextBlock">
<Setter Property="Text" Value="FitnessTrackerPlus Copyright 2009-2010 All Rights Reserved" />
<Setter Property="Margin" Value="0,10,0,0" />
<Setter Property="HorizontalAlignment" Value="Center" />
</Style>
<Style x:Key="ThemePanelStyle" TargetType="StackPanel">
<Setter Property="Orientation" Value="Horizontal" />
<Setter Property="Visibility" Value="Collapsed" />
<Setter Property="VerticalAlignment" Value="Top" />
<Setter Property="Margin" Value="0,20,10,0" />
<Setter Property="toolkit:DockPanel.Dock" Value="Right" />
</Style>
<Style x:Key="ThemeBorderStyle" TargetType="Border">
<Setter Property="BorderBrush" Value="#FF000000" />
<Setter Property="BorderThickness" Value="2" />
<Setter Property="Width" Value="30" />
<Setter Property="Height" Value="30" />
<Setter Property="Padding" Value="0" />
<Setter Property="Margin" Value="3,0,0,0" />
</Style>
<Style x:Key="ThemeSelectionStyle" TargetType="Rectangle">
<Setter Property="Width" Value="30" />
<Setter Property="Height" Value="30" />
<Setter Property="Cursor" Value="Hand" />
</Style>
</UserControl.Resources>
<ScrollViewer x:Name="MainScroll">
<toolkit:DockPanel Style="{StaticResource MainDockPanelStyle}">
<toolkit:DockPanel Style="{StaticResource BannerAreaStyle}">
<Border Style="{StaticResource LogoBackgroundStyle}">
<Image Style="{StaticResource LogoImageStyle}" />
</Border>
<userControls:Login x:Name="LoginControl"
Style="{StaticResource LoginControlStyle}" />
<StackPanel x:Name="ThemePanel" Style="{StaticResource ThemePanelStyle}">
<Border Style="{StaticResource ThemeBorderStyle}">
<Rectangle Fill="MintCream" />
```

```xml
Style="{StaticResource ThemeSelectionStyle}" Tag="BubbleCreme" />
</Border>
<Border Style="{StaticResource ThemeBorderStyle}">
<Rectangle Fill="Black" Style="{StaticResource ThemeSelectionStyle}" Tag="BureauBlack" />
</Border>
<Border Style="{StaticResource ThemeBorderStyle}">
<Rectangle Fill="Aqua" Style="{StaticResource ThemeSelectionStyle}" Tag="BureauBlue" />
</Border>
<Border Style="{StaticResource ThemeBorderStyle}">
<Rectangle Fill="SlateGray" Style="{StaticResource ThemeSelectionStyle}" Tag="ExpressionDark" />
</Border>
<Border Style="{StaticResource ThemeBorderStyle}">
<Rectangle Fill="White" Style="{StaticResource ThemeSelectionStyle}" Tag="ExpressionLight" />
</Border>
<Border Style="{StaticResource ThemeBorderStyle}">
<Rectangle Fill="Orange" Style="{StaticResource ThemeSelectionStyle}" Tag="RainierOrange" />
</Border>
<Border Style="{StaticResource ThemeBorderStyle}">
<Rectangle Fill="Purple" Style="{StaticResource ThemeSelectionStyle}" Tag="RainierPurple" />
</Border>
<Border Style="{StaticResource ThemeBorderStyle}">
<Rectangle Fill="Blue" Style="{StaticResource ThemeSelectionStyle}" Tag="ShinyBlue" />
</Border>
<Border Style="{StaticResource ThemeBorderStyle}">
<Rectangle Fill="Red" Style="{StaticResource ThemeSelectionStyle}" Tag="ShinyRed" />
</Border>
<Border Style="{StaticResource ThemeBorderStyle}">
<Rectangle Fill="DodgerBlue" Style="{StaticResource ThemeSelectionStyle}" Tag="TwilightBlue" />
</Border>
<Border Style="{StaticResource ThemeBorderStyle}">
<Rectangle Fill="CornflowerBlue" Style="{StaticResource ThemeSelectionStyle}" Tag="WhistlerBlue" />
</Border>
</StackPanel>
</StackPanel>
<toolkit:DockPanel>
<StackPanel Style="{StaticResource FooterAreaStyle}">
<StackPanel Style="{StaticResource FooterLinksAreaStyle}">
<HyperlinkButton x:Name="HomeLink" NavigateUri="Home" TargetName="MainSiteFrame" Content="Home" Style="{StaticResource FooterLinksStyle}" />
</StackPanel>
<TextBlock Text="|" Style="{StaticResource FooterTextStyle}" />
<HyperlinkButton x:Name="SignupLink" NavigateUri="Signup" TargetName="MainSiteFrame" Content="Signup" Style="{StaticResource FooterLinksStyle}" />
LISTING 4-12 (continued)
<TextBlock Text="" Style="{StaticResource FooterTextStyle}" />
<HyperlinkButton x:Name="PrivacyLink" NavigateUri="Privacy" TargetName="MainSiteFrame" Content="Privacy Policy" Style="{StaticResource FooterLinksStyle}" />
<TextBlock Text="" Style="{StaticResource FooterTextStyle}" />
<HyperlinkButton x:Name="TermsLink" NavigateUri="Terms" TargetName="MainSiteFrame" Content="Terms of Service" Style="{StaticResource FooterLinksStyle}" />
<TextBlock Text="" Style="{StaticResource FooterTextStyle}" />
<HyperlinkButton x:Name="AboutLink" NavigateUri="About" TargetName="MainSiteFrame" Content="About" Style="{StaticResource FooterLinksStyle}" />
<TextBlock Text="" Style="{StaticResource FooterTextStyle}" />
<HyperlinkButton x:Name="ContactLink" NavigateUri="Contact" TargetName="MainSiteFrame" Content="Contact" Style="{StaticResource FooterLinksStyle}" />
</StackPanel>
<TextBlock Style="{StaticResource CopyrightTextStyle}" />
</NavigationPanel>
<NavigationFrame x:Name="MainSiteFrame" Style="{StaticResource MainFrameAreaStyle}">
<toolkit:DockPanel>
</ScrollViewer>
</UserControl>
```

## 数据库、数据访问和业务逻辑

要使主题选择正常工作，无需额外的数据库或数据访问代码。对于业务逻辑，您将使用 AuthenticationService 来修改和保存用户配置文件对象的 CurrentTheme 属性。不过，您不需要编写任何额外代码，因为您所需的一切在上一章中已创建。

## 用户界面代码隐藏

在代码隐藏中，您需要处理当用户单击某个 Rectangle 控件时切换当前活动主题。虽然没有可用的 Click 事件，但您可以通过向 MouseLeftButtonUp 事件添加事件处理程序来同样轻松地完成此操作。由于所有这些 Rectangle 控件都将使用相同的事件处理程序，您可以通过遍历承载 Rectangle 控件的 StackPanel 的子控件来简化这些事件的连接。在遍历子控件时，您将获得作为 Rectangle 父级的 Border 控件。从这一点开始，您只需将 Border 控件的 Child 属性强制转换为 Rectangle，并将事件处理程序分配给 MouseLeftButtonUp 事件，如下面的代码所示。

![](img/48bd489c833bd759ce4dd6ba5f9656fe_206_0.png)

```
foreach (UIElement element in ThemePanel.Children)
    ((element as Border).Child as Rectangle).MouseLeftButtonUp += new
    MouseButtonEventHandler(ThemeSelection_MouseLeftButtonUp);
```

代码片段 MainPage.xaml.cs 位于 FitnessTrackerPlus 项目中

现在，一旦您为所有主题选择矩形注册了事件侦听器，就需要实现 MouseLeftButtonUp 方法。在以下代码中，您将首先从被单击的 Rectangle 控件的 Tag 属性中提取所选的主题值。然后，您希望将该值保存到当前用户的 Profile 对象中。最后，当异步 SaveUser 调用完成时，您需要实际切换当前主题。在第 2 章中，我向您展示了如何使用工具包主题的 DLL 版本来执行此操作。虽然此方法有效，但如果您能在不从可视化树中添加和删除控件的情况下切换当前主题，效果会好得多。在以下代码中，当前主题是使用 Silverlight 的 MergedDictionaries 功能进行切换的。因为您可以随时轻松地从该集合中添加和删除项目，所以基本上是清除集合，使用所选主题的原始 XAML 文件构建一个新的 ResourceDictionary，并将该新 ResourceDictionary 对象添加到 MergedDictionaries 集合中。隐式样式将处理其余工作，确保应用程序中的所有控件都根据您创建的新 MergedDictionaries 集合中的 XAML 进行样式设置。

![](img/48bd489c833bd759ce4dd6ba5f9656fe_206_1.png)

```
private void ThemeSelection_MouseLeftButtonUp(object sender,
    MouseButtonEventArgs e)
{
    // Switch the current theme and store in the user profile
    WebContext.Current.User.CurrentTheme = (sender as Rectangle).Tag.ToString();
    WebContext.Current.Authentication.SaveUser(false);
    SetTheme(WebContext.Current.User.CurrentTheme);
}
```

```
private void SetTheme(string theme)
{
    this.Resources.MergedDictionaries.Clear();

    ResourceDictionary themeResource = new ResourceDictionary();
    themeResource.Source = new
    Uri(String.Format("/FitnessTrackerPlus;component/Themes/
    {0}.xaml", theme), UriKind.RelativeOrAbsolute);
    this.Resources.MergedDictionaries.Add(themeResource);
}
```

代码片段 MainPage.xaml.cs 位于 FitnessTrackerPlus 项目中

当然，如果 MergedDictionaries 集合中已有项目，您可以简单地清除该集合。在这种情况下，您必须确保仅在存在现有主题 ResourceDictionary 对象时才将其移除。

最后一件需要做的事情是确保 ScrollViewer 的 Background 属性设置为与所选主题协调的颜色。默认情况下，大多数主题都未为 ScrollViewer 控件设置 Background 属性。您应该浏览每个主题文件，找到 ScrollViewer 样式模板并添加适当的 Background 颜色。以下代码显示了来自 BubbleCreme 主题的 ScrollViewer 样式定义，其中添加了 Background 属性。

```
<Style TargetType="ScrollViewer">
    <Setter Property="BorderThickness" Value="1.5,1.5,.75,.75" />
    <Setter Property="Padding" Value="1" />
    <Setter Property="Background" Value="Cornsilk" />
    <Setter Property="Template">
        <ControlTemplate TargetType="BorderBrush">
            <LinearGradientBrush EndPoint="0.5,1.5" StartPoint="0.5,0">
                <GradientStop Color="{StaticResource DarkColor}" />
                <GradientStop Color="{StaticResource LightColor}" Offset="1" />
            </LinearGradientBrush>
        </ControlTemplate>
    </Setter.Value>
</Setter>
<Setter Property="HorizontalScrollBarVisibility" Value="Auto" />
<Setter Property="VerticalScrollBarVisibility" Value="Auto" />
<Setter Property="Template">
    <ControlTemplate TargetType="ScrollViewer">
        <Border x:Name="Root" BorderBrush="{TemplateBinding BorderBrush}"
            BorderThickness="{TemplateBinding BorderThickness}" CornerRadius="4">
            <Grid Background="{TemplateBinding Background}">
                <Grid.RowDefinitions>
                    <RowDefinition Height="**" />
                    <RowDefinition Height="Auto" />
                </Grid.RowDefinitions>
                <Grid.ColumnDefinitions>
                    <ColumnDefinition Width="**" />
                    <ColumnDefinition Width="Auto" />
                </Grid.ColumnDefinitions>
            </Grid>
        </Border>
    </ControlTemplate>
</Setter>
```

代码片段 System.Windows.Controls.BubbleCreme.xaml 位于 FitnessTrackerPlus 项目中

您需要在每个主题文件中对 Background 属性进行此更改。用这么少的代码创建主题引擎可能看起来不太可能，但得益于 Silverlight 4 中新的隐式样式支持，结合 Silverlight 工具包中可用的预构建主题，支持动态主题选择比以往任何时候都更容易。

## 站点公告

到此为止，您几乎拥有构建可用用户主页所需的一切。主题选择正常工作，站点导航已就绪，用户甚至可以更新其帐户设置。本章剩下的唯一工作是向 Dashboard 控件添加一些功能，以向用户提供重要的站点公告。设计要求一个站点公告控件，该控件将提供一系列超链接，单击时在模态 ChildWindow 中显示公告文本。




## 用户界面

对于网站公告控件的用户界面，您需要使用自定义的 ListBox 控件。自定义 ListBox 控件涉及重写 ItemsPanel 和 ItemContainerStyle。ItemsPanel 将由垂直方向的 StackPanel 组成。这将是保存所有 ListBox 项的主容器。ItemContainerStyle 将由水平 StackPanel 组成，其中包含用于公告日期的 TextBlock 和包含公告标题文本的 HyperlinkButton。清单 4-13 显示了 Announcements 控件所需的 XAML 代码。

```
LISTING 4-13: Announcements.xaml (located in the FitnessTrackerPlus project)

<UserControl x:Class="FitnessTrackerPlus.Views.Dashboard.Announcements"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    xmlns:controls="clr-namespace:System.Windows.Controls;assembly=System.Windows.Controls"
    xmlns:converters="clr-namespace:FitnessTrackerPlus.Converters"
    <UserControl.Resources>
        <converters:AnnouncementDateConverter
        x:Key="AnnouncementDateConverter" />
        <Style x:Key="AnnouncementDateStyle" TargetType="TextBlock">
            <Setter Property="Margin" Value="10,0,0,0" />
        </Style>
        <Style x:Key="AnnouncementLinkStyle" TargetType="HyperlinkButton">
            <Setter Property="VerticalAlignment" Value="Top" />
            <Setter Property="Margin" Value="10,0,0,0" />
        </Style>
        <Style x:Key="AnnouncementListStyle" TargetType="ListBox">
            <Setter Property="BorderThickness" Value="0" />
            <Setter Property="Background" Value="Transparent" />
            <Setter Property="Margin" Value="10,0,0,0" />
            <Setter Property="MinHeight" Value="150" />
            <Setter Property="ScrollViewer.HorizontalScrollBarVisibility"
                Value="Hidden" />
        </Style>
        <Style x:Key="AnnouncementHeaderTextStyle" BasedOn="{StaticResource
        SummaryHeaderTextStyle}" TargetType="TextBlock">
            <Setter Property="Text" Value="Announcements" />
        </Style>
        <Style x:Key="AnnouncementListItemsPanelStyle" TargetType="StackPanel">
            <Setter Property="Orientation" Value="Vertical" />
        </Style>
        <Style x:Key="AnnouncementListItemPanelStyle" TargetType="StackPanel">
            <Setter Property="Orientation" Value="Horizontal" />
        </Style>
    </UserControl.Resources>
    <Border Style="{StaticResource SummaryBorderStyle}">
        <StackPanel Style="{StaticResource SummaryStackPanelStyle}">
            <Border Style="{StaticResource SummaryHeaderBorderStyle}">
                <TextBlock Style="{StaticResource
                    AnnouncementHeaderTextStyle}" />
            </Border>
            <ListBox x:Name="AnnouncementsList" Style="{StaticResource
                AnnouncementListStyle}">
                <ListBox.ItemsPanel>
                <ItemsPanelTemplate>
                <StackPanel Style="{StaticResource
                AnnouncementListItemsPanelStyle}" />
                </ItemsPanelTemplate>
                </ListBox.ItemsPanel>
                <ListBox.ItemContainerStyle>
                <Style TargetType="ListBoxItem">
                <Setter Property="Template">
                <Setter.Value>
                <ControlTemplate TargetType="ListBoxItem">
                <StackPanel>
                <ContentPresenter TargetType="ListBoxItem"/>
                </StackPanel>
                </ControlTemplate>
                </Setter.Value>
                </Setter>
                </Style>
                </ListBox.ItemContainerStyle>
                Style="{StaticResource AnnouncementListItemPanelStyle}" />
                Style="{StaticResource AnnouncementDateStyle}" Text="{Binding
                Path=created_date,
                StringFormat="MM-dd-yy" />
                Style="{StaticResource AnnouncementLinkStyle}" Content="{Binding Path=title}"
                Click="Announcement_Click" />
                </StackPanel>
                </ControlTemplate>
                </Setter.Value>
                </Setter>
                </Style>
                </ListBox.ItemContainerStyle>
            </ListBox>
        </Border>
    </Border>
</UserControl>
```

通常情况下，我几乎总是倾向于在代码隐藏文件中挂钩事件处理程序。我不喜欢在 XAML 中放置事件处理程序声明；我坚定地站在认为设计元素应仅位于 XAML 文件中的阵营。然而，在 ListBox 的 ItemContainerStyle 中，您被迫打破这一规则，直接在 XAML 文件中为 HyperlinkButton 挂钩事件处理程序。代码中另一个需要注意的元素是其在 TextBlock 控件上使用新的 StringFormat 属性。此新属性已添加到 Silverlight 4 中，以取代仅为格式化数据绑定控件中需要显示的文本而创建特殊转换器类的繁琐做法。例如，在前面的 XAML 代码中，您希望显示公告日期的短日期格式。在早期版本的 Silverlight 中，这将要求您创建一个新类来实现 IValueConverter 接口，仅为了格式化日期。现在，您只需使用 StringFormat 属性即可完成同样的事情，但要容易得多。

## 数据库

对于网站公告功能，您需要根据设计创建一个新的数据库表。数据库中不会与其他表有关系，因此这是一个相当简单的表设计。图 4-12 显示了您需要生成的公告表的数据库图。

![](img/48bd489c833bd759ce4dd6ba5f9656fe_210_0.png)

## 数据访问

对于数据访问，您需要向项目添加一个新的 LINQ to SQL 类文件。接下来，在创建类时必须选择公告表，然后将文件命名为 Announcements.dbml。您需要拖过的唯一表是公告表。再次，LINQ to SQL 完成了大部分工作。为遵循本项目一直遵循的 LINQ to SQL 命名约定，您还需要将类重命名为 Announcement。图 4-13 显示了 LINQ to SQL 类设计。

![](img/48bd489c833bd759ce4dd6ba5f9656fe_210_1.png)

## 业务逻辑

网站公告功能需要一些额外的业务逻辑，以便为 Silverlight 客户端提供检索网站公告的功能。为此，您需要向项目添加一个新的域服务并将其命名为 AnnouncementService。在服务创建向导中（如图 4-14 所示），请务必选择 AnnouncementsDataContext，并选择“启用客户端访问”和“为元数据生成关联类”选项。本章您不会编辑公告元数据，但启用此选项后，您就不必担心稍后再返回添加该功能。目前，您可以通过使用 SQL Server Express Management Studio 向公告表添加条目来手动创建网站公告。

![](img/48bd489c833bd759ce4dd6ba5f9656fe_210_2.png)

向导创建 AnnouncementService 后，目前您只需修改 GetAnnouncements 方法。如以下代码所示，该方法已修改为仅返回 created_date 在过去 30 天内的公告。

```
public IQueryable<Announcement> GetAnnouncements()
{
    // Only return announcements from the last thirty days
    return this.Context.Announcements.Where(e => e.created_date.Date <=
    DateTime.Now.Date && e.created_date.Date >= DateTime.Now.Date.Subtract(new
    TimeSpan(30, 0, 0, 0)));
}
```

## 用户界面代码隐藏

代码隐藏文件中首先要处理的是使用公告加载自定义 ListBox。这应在页面的 Loaded 事件处理程序中完成，方法是使用 AnnouncementContext 对象。请记住，从 AnnouncementContext 加载数据是一个异步过程，因此您应在实际进行加载数据的调用之前设置 Loaded 事件处理程序，如以下代码所示。

```
Loaded += (s, e) =>
{
    AnnouncementsList.ItemsSource = context.Announcements;
    LoadOperation<Announcement> operation =
        context.Load<Announcement>(context.GetAnnouncementsQuery()));
};
```

位于 FitnessTrackerPlus 项目中的代码片段 Announcements.xaml.cs

接下来，您需要处理公告的显示。您希望发生的情况是：当包含公告标题的 HyperlinkButton 被单击时，将创建并显示一个新的 ChildWindow 控件，其 Content 属性设置为公告对象的 content 属性。

ChildWindow 控件具有一个可接受任何对象的 Title 属性，因此您不必局限于通用文本属性。您希望公告标题突出显示，因此可以创建一个新的 TextBlock，并在显示公告标题时将 Title 属性设置为使用该 TextBlock。在以下代码中，Announcement 对象是从被单击的 HyperlinkButton 的 DataContext 属性中提取的。接下来，创建一个 TextBlock 控件并将其格式化为包含实际的 Announcement 内容。最后，将 ChildWindow 控件的 Content 属性设置为该 TextBlock，并调用 Show 方法以实际显示模态 ChildWindow。ChildWindow 控件包含其自身的 Close 图标，因此当用户读完公告后，您无需添加任何代码来处理关闭窗口。

```
private void Announcement_Click(object sender, RoutedEventArgs e)
{
    Announcement announcement = ((sender as HyperlinkButton).DataContext) as
        Announcement;

    ChildWindow window = new ChildWindow();
    TextBlock announcementText = new TextBlock();

    if (announcement != null)
    {
        announcementText.MaxWidth = 400;
        announcementText.TextWrapping = TextWrapping.Wrap;
        announcementText.Text = announcement.Content;
        announcementText.Margin = new Thickness(0, 10, 0, 10);

        TextBlock title = new TextBlock();
        title.FontWeight = FontWeights.Bold;
}
```





```
title.Text = "Important Site Announcement";
window.Title = title;
window.Content = announcementText;
window.Show();
}
}
```

## 健身摘要

本章的最终要求是向 Dashboard 控件中填充每日摘要控件，以显示食物、运动和测量摘要。在你还无法记录任何食物、运动或测量数据的情况下，提供这些摘要稍微有些困难。此时，你只需担心为这些控件创建占位符即可。你已经在 Dashboard 控件上为每个控件预留了位置。现在你只需创建以下 UserControls：

- FoodSummary
- ExerciseSummary
- MeasurementSummary

为便于组织，你应将它们全部放在 Silverlight 项目的 Views/Dashboard 路径下。完成后，你可以在 Dashboard.xaml 中添加这些控件的实例。以防你错过了本章前面的声明，这里再次提供代码：

![](img/48bd489c833bd759ce4dd6ba5f9656fe_212_0.png)

```
<fitnesstrackerplus:Announcements x:Name="Announcements"
    Style="{StaticResource SummaryControlStyle}" Grid.Row="0" Grid.Column="0" />
<fitnesstrackerplus:MeasurementSummary x:Name="MeasurementSummary"
    Style="{StaticResource SummaryControlStyle}" Grid.Row="1" Grid.Column="1" />
<fitnesstrackerplus:FoodSummary x:Name="FoodSummary"
    Style="{StaticResource SummaryControlStyle}" Grid.Row="2" Grid.Column="0" />
<fitnesstrackerplus:ExerciseSummary x:Name="ExerciseSummary"
    Style="{StaticResource SummaryControlStyle}" Grid.Row="2" Grid.Column="1" />
```

位于 FitnessTrackerPlus 项目中的 Dashboard.xaml 代码片段

目前关于健身摘要控件，你真正需要担心的就这些。

## 摘要

嗯，这可真是一大堆需要消化的信息。此时，你已经拥有一个功能完整的用户主页，包含网站公告、导航、账户设置和主题选择。离 FitnessTrackerPlus 真正开始看起来像一个功能齐全的网站已经不远了。既然如此，快快休息一下，冲杯咖啡，准备好进行数据录入。下一章需要花些时间才能读完，但到最后，你将拥有一个完全可用的食物日志页面，可以在其中添加、编辑、更新和删除食物日志条目。

## 再来一片也无妨

### 创建食物日志页面

既然你已经有了一个可用的用户注册和登录系统，是时候开始考虑添加一些主要应用程序功能了。本章是将涵盖应用程序各种数据录入方面的三章中的第一章。你将真正开始看到新的 WCF RIA Services 框架在编写数据录入应用程序时如何大大提升开发者体验。本章专注于创建营养日志页面。你将看到为用户创建丰富数据录入表单是多么容易，以及如何利用现有 Silverlight 数据控件（如 DataGrid）中内置的强大数据绑定功能。

然而，乐趣远不止于此；你还将看到如何使用新的 Silverlight 工具包控件，例如 AutoCompleteBox 和 GlobalCalendar。新的 GlobalCalendar 控件尤其令人兴奋，因为它提供了一种机制来自定义各种日历日期的样式，这是标准 Calendar 控件所缺少的功能。这现在可能看起来不太重要，但你很快就会看到这是食物日志页面的关键部分，而这只有通过利用这一新增功能才能实现。

### 问题

已经确定，本站点所需的大部分工作将围绕数据录入展开。任何专注于数据录入的网站最大的问题之一，就是创建一个不会让用户感到沮丧且有助于快速完成工作的界面。数据录入过程对用户必须是无痛的，否则他们会迅速离开网站并寻找另一个网站。预计 FitnessTrackerPlus 的用户会每天访问网站以录入食物、运动和测量数据。用户每天可能多次访问网站进行数据录入，因此他们需要能够快速高效地完成此操作。在食物录入方面，网站为用户提供了一个现有食物的大型数据库，并需要为用户提供一种高效搜索该数据库的方法。许多面临这种情况的网站通常会提供一个基本搜索框，显示页页与查询词紧密匹配的结果。虽然这种搜索机制对大多数网站来说已经足够，但对于 FitnessTrackerPlus，你需要更好、更用户友好的东西。用户可能每天想在日志中添加许多不同的食物，而要求他们翻阅几页匹配的食物结果并不是他们时间的高效利用。请记住，对用户来说有趣的是实际的数据录入；真正为用户提供价值的是能够查看评论、每日总计和图表。这个问题需要某种解决方案，将高效搜索数据库的能力与快速将匹配结果添加到日志中（而无需翻阅大量结果集）结合起来。

尽管为用户提供了可供选择的食物数据库，但收集世界上每一种可能食物的营养数据几乎是不可能的。因为你无法知道用户想要在日志中包含的每一种可能食物，因此你需要为用户提供创建自定义食物的选项。当然，一旦这些自定义条目被创建并存储在数据库中，当用户将来搜索食物时，它们也应与现有数据库条目一起显示。

食物日志页面的数据录入过程将由用户在搜索框中输入食物的前几个字符组成。当用户输入时，代码将查询数据库以查找任何相关的食物匹配项。查询返回后，用户将看到一系列可供选择的可能食物。用户做出选择后，将向食物日志添加一个新条目。为了使数据录入高效，你不会要求用户添加其他信息，例如已消费的份量。相反，新的食物日志条目将使用默认份量信息创建，用户可以在快速添加完所有食物后轻松修改默认信息。当然，如果用户找不到足够匹配的项，他们始终有选择创建自定义食物的选项，该食物将存储在数据库中并可用于未来查询。

你需要解决的最后一个问题是如何允许用户访问过去和未来的食物日志条目。通过在日志页面中添加 GlobalCalendar 控件，你应该能够捕获任何日期选择事件并重新加载所选日期的所有食物日志数据。通过这样做，你的用户不仅可以修改以前的食物日志条目，还可以提前规划并向未来的日期添加条目。

### 设计

在本章的设计部分，我要向你介绍另一种在收集需求时可能有帮助的工具——用户故事。我见过许多软件设计实例，其中列出了需求清单，却没有关注用户实际会如何使用软件。用户故事并非新发明——你可能也听说过它们被称为 *用例*。这基本上涉及编写简短的段落，概述特定用户或用户群将如何利用网站的某个功能。通常，你选择一个功能，并编写几个模拟用户将执行的各种操作的场景或故事。一个经过深思熟虑的故事可以让你深入了解用户可能希望在网站上执行哪些操作，甚至可以建议你最初未曾计划但现在似乎对于确保故事中概述的任务能够完成至关重要的功能。





FitnessTrackerPlus 应用程序中的食物、运动和测量日志页面或许是最重要的页面，而正确的设计对于确保网站上的用户体验令人满意至关重要。这并不是说你不能在未来的版本中升级网站并添加功能。事实上，你将始终在添加功能和增强，以保持领先于竞争对手。尽管如此，你仍想确保在第一遍中捕获足够的需求，以确保用户认可你所提供的内容，并且他们期望在这些页面上看到的所有功能实际上都可用。

## 用户故事

编写用户故事确实可以帮助你更好地理解用户在使用网站功能时可能会做什么。很多时候，你可能认为自己已经掌握了所有需求，却发现遗漏了一个重要的用户场景。你不一定非要通过编写数百个用户故事来把这件事做死，但只要设身处地为几个用户着想，你很可能会注意到最初设计中可能遗漏的东西。话虽如此，让我们来看看一个可能涵盖食物日志一些需求的用户故事。

### 用户故事 使用 FitnessTrackerPlus 计算卡路里

简终于不得不屈服，开始她计划已久的节食，否则高中同学聚会的预言肯定会成真。她迅速登上朋友推荐的 FitnessTrackerPlus 网站。尽管她极其怀疑这个网站是否易用，更重要的是是否快速，但她还是决定注册并试用一下。

登录网站后，她注意到菜单中的每日食物日志条目。她立即看到一个简单的界面，包含一个搜索框和几个用于最近食物和自定义食物的列表。她对翻阅大量食物列表来寻找匹配项的前景并不十分热衷，于是决定输入她今天早餐吃的酸奶名称。令她惊讶的是，随着她输入，一系列酸奶开始出现。这看起来很有希望，于是她继续输入，直到最佳匹配出现。

这似乎太容易了，所以她点击列表中的食物，半期待着会看到另一个搜索结果列表。相反，食物被快速添加到数据输入区域下方的表格中，屏幕立即准备好进行下一条输入。添加完所有食物后，她意识到，食物不仅以易于阅读的表格形式添加，而且表格还计算了她想要跟踪的最重要营养素的每日总计。

尽管这一切对她来说都进行得非常好，但她仍然认为一定有什么诀窍。虽然她输入的每种食物似乎都出现在搜索结果列表中，而不需要她翻阅大量结果，但她确信她打算购买的最新早餐谷物不会出现在列表中。这个网站不可能拥有每一种曾经售出过的食物的数据库，这似乎是不可能的。她决定试一试，开始输入新谷物的名称。令她沮丧的是，搜索结果中什么也没有出现。现在看来，这个网站只有在她吃网站提供的数据库中的食物时才能对她起作用。

不过，在放弃之前，沮丧的简看到一个创建新自定义食物的按钮。她点击按钮，看到一个模态屏幕，允许她输入这种新谷物的所有详细信息。

她迅速拿起盒子，输入标签上的各种营养成分。没过多久，自定义食物就被添加到表格中，并且第二天她登录时似乎也可用。FitnessTrackerPlus 可能正是她一直在寻找的解决方案。

## 需求

在为食物日志花时间编写一个扎实的用户故事后，你现在应该对所需内容有相当不错的了解。让我们来看看从之前的用户故事中提取的完整需求列表：

- 用户在搜索数据库中现有食物时，应该能够使用辅助“自动建议”样式的搜索框。
- 用户应该能够以表格格式查看食物列表。
- 用户应该能够创建、读取、更新和删除任何食物日志条目。
- 如果用户在数据库中找不到合适的匹配食物，他们应该能够创建自定义食物。
- 用户需要能够查看过去、现在和未来的日志条目。

## 食物日志

你要添加到网站上的第一个页面是每日食物日志。这个页面的主要目标是为用户提供一个易于使用的数据输入屏幕来记录食物。网站用户在任何特定的一天可能并不总有运动或测量数据需要跟踪，但大部分时间，他们都会在一天中吃点东西。出于这个原因，食物日志或许是三个日志页面中最重要的一个。它也恰好是出于多种原因最难实现的。第一个问题是如何利用现有的食物数据库来协助用户进行每日食物输入。食物数据库可能包含成千上万种不同的食物。虽然许多网站只是提供一个搜索框和大量搜索结果页面，但这种场景对普通用户来说是一场噩梦。这种解决方案在五六年前可能完全可以接受，但今天，借助 AJAX 技术和，当然，新版本的 Silverlight 工具包，你可以做得更好。

你需要解决的另一个问题是如何显示食物日志条目。选择范围从简单的 ListBox 到甚至基于自定义 `DataGrid` 的解决方案。最后，因为指望 FitnessTrackerPlus 数据库拥有每一种曾经创建过的食物的营养成分是不合理的，你需要一种机制来允许用户创建自定义食物。这些自定义食物需要存储在数据库中以供将来使用，并且也应该包含在搜索结果中。

## 用户界面

为了满足食物日志页面的需求，用户界面需要几个重要组件。设计要求为添加新食物日志条目提供一个非常简单的数据输入界面。你希望允许用户从数据库中搜索食物，但你不希望他们不得不翻阅大量结果。新的 Silverlight AutoCompleteBox 控件看起来可能能够提供你所寻找的功能。通过使用此控件，你将能够在用户输入时自动建议默认食物数据库中的条目。

你还需要一种机制让用户创建自己的自定义食物，因此显示模态食物创建窗口的按钮就能解决这个问题。这将使你能够创建新的食物日志条目和自定义食物，但你实际上会在屏幕上的哪里放置新条目呢？嗯，因为设计要求日志条目的呈现采用类似表格的结构，你应该能够使用 `DataGrid` 控件。

不过，对于食物日志页面，你还需要考虑一件事——为用户提供查看过去和未来条目的功能。虽然 Silverlight 运行时内置了一个出色的 `Calendar` 控件，但你现在知道它没有提供更改单个日历日样式的功能。相反，你将使用 Silverlight 工具包中的新 `globalCalendar` 控件，它提供了 `Calendar` 的所有功能，但还额外提供了自定义单个日历日外观的功能，正如你在本章后面将看到的，这是一个重要功能。图 5-1 显示了此页面所需控件的概要。

![](img/48bd489c833bd759ce4dd6ba5f9656fe_218_0.png)

关于用户界面，你还需要考虑一件事：用户需要一种方法在创建食物日志条目后对其进行更新。这个特定的界面经过精简，以便用户可以快速添加食物，而无需立即担心他们为给定食物消费了多少份。基本上，目标是让用户快速输入所有食物，然后返回更新份量信息。这种模式可以完成两件事：

- 它允许那些不一定关心份量信息的用户快速记录食物并继续。
- 它为想要更多控制权的其他用户提供了在条目已添加到 `DataGrid` 后修改它们的能力。

现在回到最初的问题：你将如何为用户提供食物日志条目的更新和删除功能。答案就在 `DataGrid` 本身。最新版本的 Silverlight 对此控件进行了许多改进，虽然你可能曾经有过



与之前版本的 Silverlight 中就地行编辑等功能相关的困难，你将不再遇到这些问题。你还将看到如何利用 Silverlight 4 中新的右键菜单支持，使数据输入过程更像桌面应用程序。除了 DataGrid 控件的就地编辑功能外，你还将开发一个右键菜单，允许用户删除任何选中的食物日志条目。

你需要考虑的用户界面的最后一个方面是如何允许用户添加自定义食物。设计草图中包含了一个按钮，用户可以单击该按钮来创建新的自定义食物。你应该计划显示一个包含 DataForm 的模态 ChildWindow，用户可以在其中输入自定义食物的详细信息。用户完成自定义食物的创建后，你应使用该自定义食物创建一个新的食物日志条目。因为自定义食物存储在数据库中，用户下次使用该食物名称搜索食物时，将在结果列表中看到该自定义食物。

## 数据库

食物日志页面将需要创建几个新的数据库表。你需要一个规范化的表结构，它可以同时保存食物和食物日志条目。所需的第一个表将保存所有食物信息和营养成分。我提供的默认数据库中已预填了数百种食物，但用户创建的任何自定义食物都需要在此表中有自己的条目。表 5-1 显示了 foods 表的架构定义。

### 表 5-1: foods

| 列名 | 类型 | 描述 |
|---|---|---|
| id | int | 食物的唯一标识字段。 |
| name | varchar(200) | 食物名称。 |
| user_id | int | 与食物关联的用户 ID。默认食物始终与管理员用户或 user_id = 1 关联。 |
| serving_size | varchar(200) | 食物的份量名称。 |
| calories | float | 食物中的总卡路里。 |
| protein | float | 食物中的总蛋白质含量。 |
| carbohydrate | float | 食物中的总碳水化合物含量。 |
| fat | float | 食物中的总脂肪含量。 |

除了 foods 表之外，你还需要创建 food_logs 表。该表负责保存用户食物日志中每个条目相关的信息。在这里，你将记录日期、用户、消耗的食物以及份数。表 5-2 显示了该表的架构定义。

### 表 5-2: food_logs

| 列名 | 类型 | 描述 |
|---|---|---|
| id | int | 食物日志条目的唯一标识字段 |
| servings | float | 此条目的总份数 |
| entry_date | datetime | 条目的日期和时间 |
| food_id | int | 与此条目关联的食物 ID |
| user_id | int | 与此条目关联的用户 ID |

## 数据访问

食物日志页面的数据访问类将由 LINQ to SQL 类组成，这些类在数据库表和生成的类之间具有直接的 1:1 映射。你应该期望有一个新的 LINQ to SQL 类文件，其中包含 foods 和 food_logs 表各自的类。

## 业务逻辑

食物日志页面所需的业务逻辑将由一个带有关联元数据文件的 DomainService 类组成。此 DomainService 将提供创建、更新、读取和删除食物日志条目及食物所需的所有必要方法。除了 DomainService 向导生成的默认方法外，你还需要以下操作的方法：

- 一个查询方法，用于返回给定用户 ID 的所有自定义食物。
- 一个查询方法，用于返回给定用户 ID 和日期的所有食物日志条目。
- 一个用于创建新自定义食物的方法。
- 一个查询方法，用于使用指定文本搜索食物数据库，并将结果限制为最大数量。

## 用户界面代码隐藏

虽然你的用户界面设计相对简单，但不一定会有简单的代码隐藏实现。事实上，在过去几年中，一个开发悖论是，为了使用户界面更加用户友好和简单，你通常需要更高级的幕后实现。

几年前，为用户可能尝试的每个可能操作在用户界面上到处放置按钮可能是可以接受的。然而，最近，随着 iPhone 和其他移动设备的普及，用户看到的用户界面控件数量在快速减少，而功能更丰富的集合数量在增加。对用户来说，这是一件好事，因为长期以来界面一直杂乱且难以学习。幸运的是，Silverlight 和 Silverlight 工具包中的一些新控件为你提供了足够的杠杆，可以保持界面简洁，同时仍然允许你的代码隐藏页面包含复杂逻辑，以帮助确保你不会丢失任何功能。食物日志页面的用户界面将包含一个用于搜索食物数据库的 AutoCompleteBox 控件，以及一个用于显示已创建的食物日志条目的 DataGrid。你应该期望为 AutoCompleteBox 有一个事件处理程序，当用户从搜索结果列表中选择时，它将创建一个新的食物日志条目。DataGrid 还将有几个你需要实现的事件，以处理食物日志条目的就地编辑。

除了就地编辑外，你还希望能够处理从 DataGrid 中删除条目。如用户界面设计中所述，你不会有每行一个典型的删除按钮，就像你在 Web 上的一些 DataGrid 示例中可能看到的那样。相反，每行将有一个 CheckBox，并且 DataGrid 下方将有一个按钮，用户可以单击该按钮删除所有选中的条目。或者，你还将为用户提供一个右键上下文菜单，他们可以从中删除 DataGrid 中的任何选定条目。

最后，因为你允许用户访问过去和未来的食物日志条目，你需要处理 GlobalCalendarSelectedDateChanged 事件，并使用用户选择的日期所属的条目刷新 DataGrid。为了使运动和测量日志页面与所做的选择保持同步，你还应该将此日期存储在 Globals 类中，以便如果用户切换到运动或测量日志页面，那些页面可以加载与所选日期相关的数据。否则，用户可能会在一个页面上看到所选日期的数据，而在另一个页面上看到当前日期的数据，这可能会让用户感到困惑。

## 解决方案

如本章“设计”部分所述，你需要学习如何使用几个新的 Silverlight 控件来实现食物日志页面解决方案。食物日志用户界面将包含 AutoCompleteBox、DataGrid、GlobalCalendar 和 ProgressBar。除了这些新控件外，你还将看到如何在数据输入场景中充分利用 WCF RIA 服务。你在创建或验证网站用户时已经看到过如何使用这个新框架，但真正的威力在于当你需要一整套 CRUD 操作且所需代码量很少时。我不会撒谎——与传统的 Web 服务调用甚至从 Silverlight 客户端调用 WCF 方法相比，其中一些新技术可能感觉有点奇怪，但到你完成本章时，我确信你将准备好在自己的业务应用程序中使用这些新功能。

“解决方案”部分的讨论从查看食物日志页面开始。如所述，设计要求一个简单的用户界面，包含 AutoCompleteBox、DataGrid、Calendar 和一个用于创建新自定义食物的 Button。在处理食物日志实现时，你将看到如何自定义 DataGrid，使用新的 DataForm 控件帮助用户创建自定义食物，允许使用右键菜单进行删除操作，并使用 Silverlight 工具包最新版本中引入的新 GlobalCalendar 控件，为用户提供管理过去和未来日志条目的能力。




## 用户界面

用户界面需要包含：

- AutoCompleteBox：AutoCompleteBox 将用于协助用户搜索相关食物并将其添加到食物日志中。请记住，为了便于快速数据输入操作，要求指出应让用户仅输入食物名称，并从 AutoCompleteBox 中进行选择。

- GlobalCalendar：这为用户提供了查看过去和未来食物日志日期的手段。

- DataGrid 控件：这些控件不仅负责显示任何食物日志条目，还负责为用户提供更新份量信息的手段。如果用户需要更改份数，则需要在创建新条目后进行。虽然在以前版本的 Silverlight 中，DataGrid 控件中的页面内编辑可能具有挑战性，但现在轻而易举，尤其是在后端结合 WCF RIA Services 时。每当用户从控件中进行选择时，DataGrid 控件中显示的数据都应刷新。DataGrid 还包含一个右键菜单，让用户能够删除任何选定的条目。

- DataForm：用户界面还将包含一个按钮，单击后应显示一个模态 DataForm，用户可在其中输入自定义食物信息并保存到数据库。

与其一次性给你大量 XAML 代码，不如我分别介绍用户界面的各个区域。首先是屏幕的整体布局。到现在，你应该已经很熟悉 DockPanel 控件的工作原理了，而且，正如你可能已经注意到的，你将依赖此控件来控制网站上大多数页面的布局。在以下代码中，除了包含所有页面内容的主 DockPanel 控件外，还有一个内部面板，用于容纳页面标题和 ProgressBar 控件。

![](img/48bd489c833bd759ce4dd6ba5f9656fe_222_0.png)

```xml
<!--These are located in App.xaml since they are shared across food, exercise, and measurement log pages -->
<Style x:Key="HeaderDockPanelStyle" TargetType="toolkit:DockPanel">
    <Setter Property="LastChildFill" Value="False" />
    <Setter Property="toolkit:DockPanel.Dock" Value="Top" />
</Style>

<Style x:Key="CalendarPanelStyle" TargetType="StackPanel">
    <Setter Property="Margin" Value="0,10,0,0" />
    <Setter Property="toolkit:DockPanel.Dock" Value="Right" />
</Style>

<Style x:Key="LogPanelStyle" TargetType="StackPanel">
    <Setter Property="Margin" Value="10,5,10,0" />
    <Setter Property="MaxWidth" Value="600" />
</Style>

<toolkit:DockPanel Style="{StaticResource LogDockPanelStyle}">
    <toolkit:DockPanel Style="{StaticResource HeaderPanelStyle}">
        <!-- Header and Progress Bar go here -->
    </toolkit:DockPanel>

    Progress bar right aligned-->
    <toolkit:DockPanel>
        <StackPanel Style="{StaticResource CalendarPanelStyle}">
            <!-- Global Calendar will go here-->
        </StackPanel>

        <StackPanel Style="{StaticResource LogPanelStyle}">
            <StackPanel Style="{StaticResource FoodEntryStackPanelStyle}">
                <!-- AutoCompleteBox and Custom Food controls -->
                <StackPanel>
                    <!-- DataGrid for food log entries goes here -->
                </StackPanel>
            </StackPanel>
        </StackPanel>
    </toolkit:DockPanel>
</toolkit:DockPanel>
```

代码片段 FoodLog.xaml

请注意，多个样式在多个日志页面之间共享，尽管它们在此代码片段中显示，但实际样式位于 App.xaml 中，以便运动和测量日志页面也能利用这些通用样式。完成页面布局后，你需要添加标题文本和 ProgressBar。标题文本将只是页面的标题，在此例中为“Food Log”。ProgressBar 是用户界面的一个很好的补充，每当存在可能耗时的异步操作时，你都可以使其可见。你不一定需要知道服务器操作需要多长时间，因此你要展示的并不是真正的进度显示。你希望通过 ProgressBar 实现的只是向用户显示后台有事情正在进行。通过将 IsIndeterminate 属性设置为 true，ProgressBar 在可见时将只显示一个动画。以下是标题文本和 ProgressBar 的 XAML 声明。

```xml
<!-- ProgressBar Style, HeaderTextBaseStyle, and HeaderTextStyle are all in App.xaml -->
<Style x:Key="ProgressBarStyle" TargetType="ProgressBar">
    <Setter Property="Margin" Value="10,0,10,0" />
    <Setter Property="HorizontalAlignment" Value="Right" />
    <Setter Property="IsIndeterminate" Value="True" />
    <Setter Property="Height" Value="20" />
    <Setter Property="Width" Value="300" />
    <Setter Property="Visibility" Value="Collapsed" />
</Style>

<Style x:Key="HeaderTextBaseStyle" TargetType="TextBlock">
    <Setter Property="FontSize" Value="14" />
    <Setter Property="Foreground" Value="#FF000000" />
</Style>

<Style x:Key="HeaderTextStyle" TargetType="TextBlock"
    BasedOn="{StaticResource HeaderTextBaseStyle}">
    <Setter Property="Margin" Value="10,0,0,0" />
    <Setter Property="toolkit:DockPanel.Dock" Value="Left" />
</Style>

<Style x:Key="FoodLogHeaderStyle" BasedOn="{StaticResource HeaderTextStyle}">
    <Setter Property="Text" Value="Today's Food Log" />
</Style>

<TextBlock Style="{StaticResource FoodLogHeaderStyle}" />
<TextBlock x:Name="SelectedDate" Style="{StaticResource SelectedDateTextStyle}" />
<ProgressBar x:Name="ProgressBar" Style="{StaticResource ProgressBarStyle}" />
```

代码片段 FoodLog.xaml

接下来是 AutoCompleteBox 控件。AutoCompleteBox 控件在最新版本的 Silverlight Toolkit 中得到了显著改进，将为你提供在食物搜索过程中协助用户所需的一切。对于此应用程序，你需要关注几个属性，包括 FilterMode、MinimumPopulateDelay、MinimumPrefixLength 和 IsTextCompletionEnabled。要开始使用该控件，你需要在页面命名空间列表中添加以下命名空间：

![](img/48bd489c833bd759ce4dd6ba5f9656fe_224_0.png)

```xml
xmlns:controls:input="clr-namespace:System.Windows.Controls;assembly=System.Windows.Controls.Controls.Input"
```

代码片段 FoodLog.xaml

以下是食物日志页面中使用的 AutoCompleteBox 的 XAML 代码：

![](img/48bd489c833bd759ce4dd6ba5f9656fe_224_1.png)

```xml
<Style x:Key="AutoCompleteBoxStyle" TargetType="controls_input:AutoCompleteBox">
    <Setter Property="FilterMode" Value="Custom" />
    <Setter Property="IsTextCompletionEnabled" Value="False" />
    <Setter Property="Margin" Value="10,0,0,0" />
    <Setter Property="Width" Value="320" />
    <Setter Property="MaxWidth" Value="320" />
    <Setter Property="MinimumPopulateDelay" Value="500" />
    <Setter Property="MinimumPrefixLength" Value="3" />
</Style>
<Style x:Key="FoodSearchingTextStyle" BasedOn="{StaticResource LogPanelSearchingTextStyle}" TargetType="TextBlock">
    <Setter Property="Text" Value="Searching Foods..." />
</Style>
<TextBlock Text="Search" Style="{StaticResource LogPanelLabelStyle}" />
<controls_input:AutoCompleteBox x:Name="AutoComplete" Style="{StaticResource AutoCompleteBoxStyle}">
    <controls_input:AutoCompleteBox.ItemTemplate>
        <DataTemplate>
            <StackPanel>
                <ContentPresenter Content="{Binding name}" />
            </StackPanel>
        </DataTemplate>
    </controls_input:AutoCompleteBox.ItemTemplate>
</controls_input:AutoCompleteBox>
<TextBlock x:Name="SearchingText" Style="{StaticResource FoodSearchingTextStyle}" />
```

代码片段 FoodLog.xaml

AutoCompleteBox 声明的 XAML 中包含一个充当标签的 TextBlock，以便用户知道这是一个搜索框。还包含另一个 TextBlock 控件，在用户在控件中键入时显示“Searching Foods ...”消息。这只是为界面增加了一点清晰度，以便用户知道在控件中键入食物名称时确实有事情正在发生。至于 AutoCompleteBox 本身，你正在将 FilterMode、IsTextCompletionEnabled、MinimumPopulateDelay 和 MinimumPrefixLength 属性设置为表 5-3 中显示的值。

表 5-3: AutoCompleteBox 属性

| 属性 | 值 | 用途 |
| :--- | :--- | :--- |
| FilterMode | Custom<br>可能的值包括 StartsWith、Contains、None、Custom | 你将使用 String.Contains 逻辑，但不返回所有可能的食物并在客户端运行逻辑，而是在服务器上执行筛选，因此需要 Custom。 |
| IsTextCompletionEnabled | False | 你希望用户自行选择，因此将此设置为 false。否则，控件将默认自动进行最接近的匹配。 |
| MinimumPopulateDelay | 3 | 此值基本上确保在实际数据库查询发生之前，用户至少有三秒钟开始键入。 |
| MinimumPrefixLength | 3 | 控件使用此值来确定在执行查询之前需要输入的最小字符数。 |




在 AutoCompleteBox 旁边还会有一个用于创建自定义食物的按钮。在代码隐藏中，你将处理 Click 事件以显示自定义食物创建对话框。此按钮的 XAML 非常简单：

```
<Style x:Key="CustomFoodButtonStyle" TargetType="Button">
    <Setter Property="Margin" Value="10,0,0,0" />
    <Setter Property="VerticalAlignment" Value="Center" />
    <Setter Property="FontSize" Value="10" />
    <Setter Property="Content" Value="Custom Food" />
</Style>
<Button x:Name="CustomFood" Style="{StaticResource CustomFoodButtonStyle}" />
```

代码片段 FoodLog.xaml

页面上的下一个主要控件是 GlobalCalendar。可以通过向页面添加以下命名空间来使用此控件：

```
xmlns:toolkit="clr-namespace:System.Windows.Controls;assembly=System.Windows.Controls.Toolkit"
```

代码片段 FoodLog.xaml

如前所述，对此控件的增强最终将允许你更改特定日历日期的外观。这在 FitnessTrackerPlus 应用程序中尤其重要，因为用户将使用 GlobalCalendar 查看之前的食物日志条目。为了让用户知道哪些日期实际包含食物日志条目，你需要更改包含条目的日期的背景颜色。这个视觉线索让用户知道选择哪个日历日期，而不是强迫他们记住确切输入数据的日期。在以前版本的运行时中，根本无法更改特定日期的外观，但新的 GlobalCalendar 提供了一种出色的机制，让你创建自定义 CalendarDayButtonStyleSelector 类以及可使用选择器应用的自定义样式。你将在代码隐藏讨论中看到这一切如何工作，但目前只需知道 ValidLogDateSelector 和 InvalidLogDateSelector 的样式由 ValidLogDateSelector 类返回。

```
<!-- Calendar style is shared so it resides in App.xaml -->
<Style x:Key="CalendarStyle" TargetType="toolkit:GlobalCalendar">
    <Setter Property="SelectionMode" Value="SingleDate" />
</Style>
<toolkit:GlobalCalendar x:Name="Calendar" Style="{StaticResource CalendarStyle}">
    <toolkit:GlobalCalendar.CalendarDayButtonStyleSelector>
        <fitnesstrackerplus_calendar:ValidLogDateSelector>
            <fitnesstrackerplus_calendar:ValidLogDateSelector.ValidDateStyle>
                <Style BasedOn="{StaticResource BasicDayButtonStyle}" TargetType="toolkit_primitives:GlobalCalendarDayButton">
                    <Setter Property="Background" Value="#FF999999" />
                </Style>
            </fitnesstrackerplus_calendar:ValidLogDateSelector.ValidDateStyle>
            <fitnesstrackerplus_calendar:ValidLogDateSelector.InvalidLogDateStyle>
                <Style BasedOn="{StaticResource BasicDayButtonStyle}" TargetType="toolkit_primitives:GlobalCalendarDayButton">
                    <Setter Property="Background" Value="#FFFFFF" />
                </Style>
            </fitnesstrackerplus_calendar:ValidLogDateSelector.InvalidLogDateStyle>
        </fitnesstrackerplus_calendar:ValidLogDateSelector>
    </toolkit:GlobalCalendar.CalendarDayButtonStyleSelector>
</toolkit:GlobalCalendar>
```

代码片段 FoodLog.xaml

前面的代码中有一点我想提请你注意。请注意，ValidLogDateStyle 和 InvalidLogDateStyle 中定义的样式均基于 BasicDayButtonStyle。BasicDayButtonStyle 是 GlobalCalendar 的一部分，并在 App.xaml 中需要以下命名空间声明。

![](img/48bd489c833bd759ce4dd6ba5f9656fe_227_0.png)

```
xmlns:toolkit_primitives="clr-namespace:System.Windows.Controls.Primitives;assembly=System.Windows.Controls.Toolkit"
```

代码片段 App.xaml

你还需要在 App.xaml 文件中包含完整的 BasicDayButtonStyle 定义，以便 BasedOn 属性能够正确工作。我不会列出该特定样式，因为它非常庞大，但如果你查看 App.xaml，将在那里找到完整的声明。既然你已经设计了几个样式，GlobalCalendar 究竟如何使用它们呢？实际上，GlobalCalendar 正在查找 CalendarDayButtonStyleSelector 的自定义实现。在此示例中，该实现就是 ValidLogDateSelector 类。

你应该在 Silverlight 项目中创建一个名为 Utility 的新文件夹，并将新类添加到项目中。通常，此讨论可以推迟到业务逻辑讨论中，但我想在 XAML 代码仍然记忆犹新时向你展示这是如何工作的。添加类后，GlobalCalendar 将调用 SelectStyle 方法，传入当前日期和按钮容器对象。在此方法中，你可以将日期与有效食物日志日期列表进行比较，看是否匹配。如果日期在列表中，则返回 ValidLogDateStyle；否则，返回 InvalidLogDateStyle。清单 5-1 显示了 ValidLogDateSelector 类的代码：

## 清单 5-4: ValidLogDateSelector.cs

![](img/48bd489c833bd759ce4dd6ba5f9656fe_228_0.png)

```
using System;
using System.Collections;
using System.Collections.Generic;
using System.Windows;
using System.Windows.Controls;
using System.Windows.Controls.Primitives;
using System.Windows.Data;
using FitnessTrackerPlus.Web.Services;

namespace FitnessTrackerPlus.Utility
{
    public class ValidLogDateSelector:
        CalendarDayButtonStyleSelector
    {
        private static List<DateTime> ValidLogDates = new List<DateTime>();
        private static FoodContext context = new FoodContext();

        public Style ValidLogDateStyle { get; set; }
        public Style InvalidLogDateStyle { get; set; }

        public ValidLogDateSelector()
        {
            context.GetLogEntryDates(Globals.CurrentUser.id,
                DatesLoaded) =>
            {
                if (!DatesLoaded.HasError)
                {
                    IEnumerator<DateTime> enumerator =
                        DatesLoaded.Value.GetEnumerator();
                    ValidLogDates.Clear();
                    while (enumerator.MoveNext())
                        ValidLogDates.Add(enumerator.Current.Date);
                }
            }, null);
        }

        public override Style SelectStyle(DateTime day,
            GlobalCalendarDayButton container)
        {
            if (ValidLogDates.Contains(day.Date))
                return ValidLogDateStyle;
            return InvalidLogDateStyle;
        }
    }
}
```

如你所见，在构造函数中，你正在获取当前登录用户包含日志条目的日期列表。该列表需要是静态的，因为 SelectStyle 方法将为每个当前显示的日期调用。因此，如果用户切换到不同的月份，你需要再次执行查找逻辑。你很快就会看到 GetLogEntryDates 方法的业务逻辑，但目前只需知道它将返回包含食物日志条目的有效 DateTime 对象列表。

最后，在经历了所有这些之后，你只剩下 DataGrid 控件。在将普通的旧 DataGrid 直接添加到用户界面之前，有几件事需要考虑。请记住，你希望用户对其食物日志数据拥有完整的 CRUD 功能。这意味着你需要考虑希望用户如何删除条目。许多简单的 DataGrid 定义仅为每一行包含一个删除按钮。我从来都不是这个的大粉丝，更倾向于为单个行提供可选择的 CheckBox 控件，并在标题中提供一个 CheckBox 以全选/取消全选所有条目。

如果你过去使用过 DataGrid 控件，那么你可能已经知道这些难题：

- 你不能简单地将 CheckBox 控件添加到给定 DataGrid 列的标题中。相反，你需要创建一个自定义标题样式，在其模板中包含上述 CheckBox 控件。

- 尽管 DataGrid 控件包含内置的 CheckBox 列，但你必须将其绑定到食物日志条目中的某个属性，才能使其正确工作。你其实不想为此单独设置一个字段。因此，为了实现单个行的 CheckBox，你必须依赖自定义列模板。

说了这么多，以下是 DataGrid 控件的 XAML，其中包含带有 CheckBox 控件的自定义标题样式。

![](img/48bd489c833bd759ce4dd6ba5f9656fe_229_0.png)

```
<Style x:Key="DataGrid" TargetType="data:DataGrid">
    <Setter Property="AutoGenerateColumns" Value="False" />
    <Setter Property="IsReadOnly" Value="False" />
    <Setter Property="Margin" Value="0,10,0,0" />
    <Setter Property="HorizontalScrollBarVisibility" Value="Auto" />
    <Setter Property="CanUserResizeColumns" Value="True" />
    <Setter Property="SelectionMode" Value="Single" />
    <Setter Property="ColumnWidth" Value="SizeToHeader" />
</Style>
<Style x:Key="DataGridColumnHeaderCheckBox"
    TargetType="data:primitives:DataGridColumnHeader">
    <Setter Property="Foreground" Value="#FF444444" />
    <Setter Property="HorizontalContentAlignment" Value="Center" />
    <Setter Property="VerticalContentAlignment" Value="Center" />
    <Setter Property="FontSize" Value="10.5" />
    <Setter Property="FontWeight" Value="Bold" />
    <Setter Property="IsTabStop" Value="False" />
    <Setter Property="SeparatorBrush" Value="#FFC9CACA" />
    <Setter Property="Padding" Value="4,4,3,4" />
    <Setter Property="Template">
        <ControlTemplate>
```




```xml
TargetType="data_primitives:DataGridColumnHeader">
    <Grid Name="Root">
    <Grid.RowDefinitions>
    <RowDefinition Height="**" />
    <RowDefinition Height="**" />
    <RowDefinition Height="**" />
    <RowDefinition Height="Auto" />
    </Grid.RowDefinitions>
    <Grid.ColumnDefinitions>
    <ColumnDefinition Width="Auto" />
    <ColumnDefinition Width="**" />
    <ColumnDefinition Width="Auto" />
    </Grid.ColumnDefinitions>
    <Rectangle x:Name="Background"
    Stretch="Fill" Fill="#FF1F3B5D" Grid.RowSpan="2" />
    <Rectangle.Fill>
    <LinearGradientBrush StartPoint=".7,0" EndPoint=".7,1">
    <GradientStop Color="#FFFFFFFF" Offset=".015" />
    <GradientStop Color="#FF9FFFFFF" Offset=".375" />
    <GradientStop Color="#BE5FFFFFF" Offset=".6" />
    <GradientStop Color="#C6FFFFFF" Offset="1" />
    </LinearGradientBrush>
    </Rectangle.Fill>
    </Rectangle>
    <CheckBox x:Name="CheckAll" Grid.RowSpan="3"
    Style="{StaticResource DataGridCheckBox}"
    Checked="CheckAll_Checked" Unchecked="CheckAll_Checked" />
    <Rectangle Name="VerticalSeparator"
    Grid.RowSpan="2" Grid.Column="2" Width="1" VerticalAlignment="Stretch"
    Fill="{TemplateBinding SeparatorBrush}" Visibility="{TemplateBinding
    SeparatorVisibility}" />
    </Grid>
    </ControlTemplate>
    </Setter.Value>
    </Setter>
    </Style>
    <Style x:Key="DeleteSelectedStyle" TargetType="Button">
    <Setter Property="Content" Value="Delete Selected" />
    <Setter Property="HorizontalAlignment" Value="Right" />
    <Setter Property="Margin" Value="0,10,0,0" />
    </Style>
    <data:DataGrid x:Name="FoodLogGrid" Style="{StaticResource DataGrid}">
    <data:DataGrid.Columns>
    <data:DataGridTemplateColumn Header="Foods" HeaderStyle="{StaticResource
    DataGridColumnHeaderCentered)">
<data:DataGridTemplateColumn.CellTemplate>
    <DataTemplate>
        <TextBlock Text="{Binding Path=Food.name}"
            Style="{StaticResource FoodNameStyle}" />
    </DataTemplate>
</data:DataGridTemplateColumn.CellTemplate>
<data:DataGridTemplateColumn.CellTemplate>
    <DataTemplate>
        <TextBlock Text="{Binding Path=servings}"
            Style="{StaticResource DataGridTextBlockCentered}" />
    </DataTemplate>
</data:DataGridTemplateColumn.CellTemplate>
<data:DataGridTemplateColumn.CellEditingTemplate>
    <DataTemplate>
        <TextBox Text="{Binding Path=servings, Mode=TwoWay}" />
    </DataTemplate>
</data:DataGridTemplateColumn.CellEditingTemplate>
<data:DataGridTemplateColumn.CellTemplate>
    <DataTemplate>
        <TextBlock Text="{Binding Path=Food.serving_size}"
            Style="{StaticResource DataGridTextBlock}" />
    </DataTemplate>
</data:DataGridTemplateColumn.CellTemplate>
<data:DataGridTemplateColumn.CellTemplate>
    <DataTemplate>
        <TextBlock Text="{Binding Path=Food.calories}"
            Style="{StaticResource DataGridTextBlockCentered}" />
    </DataTemplate>
</data:DataGridTemplateColumn.CellTemplate>
<data:DataGridTemplateColumn.CellTemplate>
    <DataTemplate>
        <TextBlock Text="{Binding Path=Food.fat}"
            Style="{StaticResource DataGridTextBlockCentered}" />
    </DataTemplate>
</data:DataGridTemplateColumn.CellTemplate>
<data:DataGridTemplateColumn.CellTemplate>
    <DataTemplate>
        <TextBlock Text="{Binding Path=Food.carbohydrates}"
            Style="{StaticResource DataGridTextBlockCentered}" />
    </DataTemplate>
</data:DataGridTemplateColumn.CellTemplate>
</data:DataGridTemplateColumn>
<data:DataGridTemplateColumn Header="Pro" HeaderStyle="{StaticResource DataGridColumnHeaderCentered}">
<data:DataGridTemplateColumn.CellTemplate>
<DataTemplate>
<TextBlock Text="{Binding Path=Food.protein}"
Style="{StaticResource DataGridTextBlockCentered}" />
</DataTemplate>
</data:DataGridTemplateColumn.CellTemplate>
</data:DataGridTemplateColumn>
<data:DataGridTemplateColumn>
<data:DataGridTemplateColumn.CellTemplate>
<DataTemplate>
<CheckBox x:Name="DeleteEntry" Style="{StaticResource DataGridCheckBox}" />
</DataTemplate>
</data:DataGridTemplateColumn.CellTemplate>
</data:DataGridTemplateColumn>
</data:DataGrid.Columns>
</data:DataGrid>
```

DataGrid 中还使用了几个额外的样式，例如 DataGridCheckBox 样式和 DataGridTextBlockCentered。这些样式所做的只是确保列数据在容器中居中。

With the DataGrid declaration complete, it's time to turn your attention over to the right-click context menu that you want to appear whenever the user performs a right mouse click on the DataGrid control. To keep this simple, you should just add a new Canvas control with a Border and a few TextBlock controls. Context menus don't need to take up too much space and the only options you want in these menus are those that delete selected entries and cancel the display of the menu. Later on, this may prove to be a good place to add a print entries option as well but for now delete and cancel should be good. The following code shows the XAML for the context menu as well as the accompanying Style declarations.

![](img/48bd489c833bd759ce4dd6ba5f9656fe_232_0.png)

```xml
<Style x:Key="RightClickMenuStyle" TargetType="Canvas">
<Setter Property="Visibility" Value="Collapsed" />
<Setter Property="Width" Value="150" />
<Setter Property="Canvas.ZIndex" Value="100" />
</Style>
<Style x:Key="RightClickMenuItemStyle" TargetType="TextBlock">
<Setter Property="Margin" Value="5" />
<Setter Property="Cursor" Value="Hand" />
</Style>
<Style x:Key="RightClickMenuBorderStyle" TargetType="Border">
    <Setter Property="BorderThickness" Value="2" />
    <Setter Property="Margin" Value="5" />
    <Setter Property="HorizontalAlignment" Value="Left" />
    <Setter Property="VerticalAlignment" Value="Top" />
    <Setter Property="Canvas.Top" Value="0" />
    <Setter Property="Canvas.Left" Value="0" />
    <Setter Property="BorderBrush" Value="#FF000000" />
    <Setter Property="Background" Value="#FFFFFFFF" />
</Style>
<Canvas x:Name="RightClickMenu" Style="{StaticResource RightClickMenuStyle}">
    <Border x:Name="RightClickMenuBorder" Style="{StaticResource
RightClickMenuBorderStyle}" />
    <StackPanel>
        <TextBlock x:Name="DeleteEntryMenu"
            Text="Delete selected Entries" Style="{StaticResource RightClickMenuItemStyle}" />
        <TextBlock Text="Cancel" Style="{StaticResource RightClickMenuItemStyle}" />
    </StackPanel>
</Canvas>
```

### 代码片段 FoodLog.xaml

如您所见，这实际上没什么复杂的。也许最有趣的部分是，Canvas 控件的 Canvas.ZIndex 属性被设置为一个较高的数字，以便在上下文菜单可见时，它出现在 DataGrid 控件之上。在代码隐藏文件中，就在菜单变为可见之前，您会看到 Canvas 被扩展到与屏幕相同的高度和宽度，并且 Border 控件被重新定位，使其相对于 DataGrid 控件出现在鼠标光标旁边。显然，这是一个非常简单的上下文菜单，足以满足此应用程序的需求。但是，在您自己的应用程序中，您可能希望使用一些悬停画笔和各种 TextBlock 样式技术来对其进行美化。

好了，这就基本涵盖了所需的用户界面控件。图 5-2 显示了已创建一些食物日志条目的用户界面实际效果。图 5-3 显示了 AutoCompleteBox 也在正常工作。请注意，如果 GlobalCalendar 上的日期有有效的日志条目，则这些日期的背景会有所不同。

用户界面实现完成后，您现在可以转向数据库实现。食物日志页面设计要求创建几个新表，所以让我们开始吧。





| 食物 | 份数 | 份量 | 卡路里 | 脂肪 | 碳水化合物 | 蛋白质 |
|---|---|---|---|---|---|---|
| CABBAGE,RED,CK,BLD,DRND,DRAIN... | 1 | 1 leaf | 29 | 0.09 | 6.94 | 1.5 |
| GRAPEFRUIT... | 1 | 1 serving | 394 | 12.76 | 65.6 | 4.8 |
| PASTA,HOMEMADE-MADE W/O... | 1 | 2 oz | 124 | 0.98 | 25.1 | 4.3 |

### 图 5-2

- 西柚，生的，粉红和红色，所有地区
- 西柚，生的，粉红和红色，加利福尼亚和亚利桑那
- 西柚，生的，粉红和红色，佛罗里达
- 西柚，生的，白色，所有地区
- 西柚，生的，白色，加利福尼亚
- 西柚，生的，白色，佛罗里达
- 西柚，瓣，罐装，水浸包装，固体和液体
- 西柚，瓣，罐装，果汁包装，固体和液体
- 西柚，瓣，柑橘类，罐装，果汁包装，固体和液体
- 西柚瓣，罐装，轻糖浆包装，固体和液体
- 西柚汁，白色，罐装，无糖
- 西柚汁，白色，冷冻浓缩，无糖，未稀释
- 西柚汁，白色，冷冻浓缩，无糖，用 3 体积水稀释
- 西柚汁，白色，生的

### 图 5-3

## 数据库

根据设计，您需要将 foods 和 food_logs 表添加到数据库中。设计还要求 FitnessTrackerPlus 为用户提供一个可搜索的默认食物广泛数据库。别担心——我不指望您拿出橱柜里所有的食物并开始手动输入营养成分。我擅自随本章源代码提供的 MDF 文件中附带了一些食物及其相关营养成分。您可以在图 5-4 的数据库图中看到表格以及定义的约束和关系。

![](img/48bd489c833bd759ce4dd6ba5f9656fe_235_0.png)

## 数据访问

食物日志页面的数据访问层将需要创建另一个名为 Foods.dbml 的 LINQ to SQL 类文件。与其他 LINQ to SQL 类一样，您应该将此文件添加到 ASP.NET 项目的 Data 文件夹中。创建新的 DBML 文件后，您可以直接将 foods 和 food_logs 表拖放到设计器上。但是，在保存文件之前，您应该重命名这些表，以便实体创建与您创建 Users 和 Announcements LINQ to SQL 类时使用的格式匹配。图 5-5 显示了 Foods LINQ to SQL 类的已完成 DBML 文件的设计器视图。

![](img/48bd489c833bd759ce4dd6ba5f9656fe_235_1.png)

一如既往，为了实际创建各种数据访问类，您这边不需要执行任何额外工作。您只需保存 DBML 文件即可开始。

![](img/48bd489c833bd759ce4dd6ba5f9656fe_235_2.png)

## 业务逻辑

食物日志页面需要大量的业务逻辑，正如您将看到的，使用 WCF RIA Services 不需要编写大量代码。第一步是查看页面所需的操作。您知道用户需要对所有 LINQ to SQL 实体执行 CRUD 操作，例如 foods、serving sizes 和 food log entries。与前几章一样，您还应该计划为这些实体提供验证；您已经了解如何使用 WCF RIA Services 的元数据功能。要开始，您需要在 ASP.NET 项目的 Services 文件夹中添加一个新的 DomainService。域服务类名称应为 FoodService，并且您应该选中“启用客户端访问”选项。在选择适当的 DataContext 时，您应选择“FoodsDataContext”。这将显示 Food 和 FoodLogEntry 实体。您应该为两者都选中“启用编辑”选项，如图 5-6 所示。

创建 FoodService 后，您将看到所有选定实体的 CRUD 操作均已实现。用户到达食物日志页面时首先看到的是 DataGrid 中为当前日期创建的任何食物日志条目的显示。因此，您应该修改 FoodLogEntry 实体的 Query 方法，以查找给定日期和用户的所有食物日志条目，如以下代码所示：

```csharp
public IQueryable<FoodLogEntry> GetFoodLogEntries(int user_id, DateTime entry_date, bool load_serving_sizes)
{
    DataLoadOptions options = new DataLoadOptions();
    // Ensure that specific food information is available
    options.LoadWith<FoodLogEntry>(e => e.Food);
    this.DataContext.LoadOptions = options;
    return this.DataContext.FoodLogEntries.Where(e => e.user_id == user_id &&
        e.entry_date.Date == entry_date.Date);
}
```

### 代码片段 FoodService.cs

由于关联的 Food 对象的 name 属性必须在 DataGrid 中显示，以及卡路里、脂肪、蛋白质和碳水化合物值，您需要确保 LINQ to SQL 从查询中返回 Food 属性。行 options.LoadWith<FoodLogEntry>(e => e.Food) 通过指示 DataContext 对象加载每个 FoodLogEntry 记录关联的 Food 对象来解决此问题。现在，除了设置 DataLoadOptions 之外，您还必须指示 WCF RIA 服务返回关联的 Food 条目。这是通过修改 FoodLogEntry 类的元数据类来完成的。在 FoodLogEntry 类中，您需要向 Food 属性添加 [Include] 特性，如下所示。

```csharp
[MetadataTypeAttribute(typeof(FoodLogEntry.FoodLogEntryMetadata))]
public partial class FoodLogEntry
{
    internal sealed class FoodLogEntryMetadata
    {
        private FoodLogEntryMetadata()
        {
        }
        public DateTime entry_date;
    }
}
[Include]
public Food Food;
public int food_id;
public int id;
public double servings;
public int user_id;
}
```

### 代码片段 FoodService.metadata.cs

需要注意的是，无论分配了哪些 DataLoadOptions，WCF RIA Services 运行时只会返回标记了 [Include] 特性的关联实体。换句话说，这两个步骤都是使其正常工作所必需的。

修改食物日志条目检索的查询方法后，您需要查看 AutoCompleteBox 所需的业务逻辑。当用户键入食物的前几个字母时，您希望搜索数据库并返回一系列适当的匹配项。您需要一个自定义查询方法来执行此搜索。以下 SearchFood 方法将查询数据库，查找任何 food_name 属性包含搜索文本的 Food 对象。

![](img/48bd489c833bd759ce4dd6ba5f9656fe_237_0.png)

```csharp
[Query]
public IQueryable<Food> SearchFoods(int user_id, int max_results,
string searchText, bool loadServingSizes)
{
    var foods = (from c in this.DataContext.Foods
                where c.name.ToLower().Contains(searchText.ToLower()) &&
                (c.user_id == 1 || c.user_id == user_id)
                select c).Take<Food>(max_results);
    return foods;
}
```

### 代码片段 FoodService.cs

由于该方法不遵循查询方法的 WCF RIA Services 命名约定准则，您需要在方法声明上方添加 [Query] 特性，以便将其公开给客户端。该方法还有几个参数需要说明。您希望搜索默认食物和用户创建的自定义食物，因此您需要知道当前登录用户的 user_id，并在 LINQ 查询中使用它。您也不想返回成千上万的结果，因此 max_results 参数负责限制结果集。

您应该了解的最后一块自定义业务逻辑是 GlobalCalendar 用于设置有效日志条目日期样式的方法。GetLogEntryDates 方法查找包含日志条目的任何日期，并将这些日期的唯一列表返回给 GlobalCalendar。由于您不返回任何实际实体数据，因此需要使用 [Invoke] 将其装饰。



attribute 以确保它由 WCF RIA 服务公开。GetLogEntryDates 方法的代码如下：

![](img/48bd489c833bd759ce4dd6ba5f9656fe_238_0.png)

```csharp
[Invoke]
public List<DateTime> GetLogEntryDates(int user_id)
{
    List<DateTime> dates = new List<DateTime>();
    var entries = from c in this.Context.FoodLogEntries
                  where c.user_id == user_id
                  select c.entry_date;
    foreach (DateTime date in entries)
    {
        if (!(dates.Contains(date.Date)))
            dates.Add(date);
    }
    return dates;
}
```

代码片段 FoodService.cs

## 用户界面代码隐藏

业务逻辑现已完成，是时候来查看使食物日志页面运行所需的各种事件处理程序了。首先，让我们看看页面首次加载时会发生什么。当用户到达食物日志页面时，他们期望看到为当前选定日期创建的任何食物日志条目。这将涉及重写 OnNavigatedTo 事件并按所示加载条目。

![](img/48bd489c833bd759ce4dd6ba5f9656fe_238_1.png)

```csharp
protected override void OnNavigatedTo(NavigationEventArgs e)
{
    LoadFoodLog();
}

private void LoadFoodLog()
{
    ProgressBar.Visibility = Visibility.Visible;

    context = new FoodContext();
    FoodLogGrid.ItemsSource = context.FoodLogEntries;

    context.Load<FoodLogEntry>(context.GetFoodLogEntriesQuery(
        Globals.CurrentUser.Id,
        Globals.SelectedDate, true,
        (EntriesLoaded) =>
        {
            ProgressBar.Visibility = Visibility.Collapsed;
        },
        null);
}
```

代码片段 FoodLog.xaml.cs

从 WCF RIA 服务加载食物日志条目需要创建 FoodContext 对象的新实例并调用其 Load 方法。FoodLogGrid 只需将其 ItemsSource 属性设置为 FoodLogEntries EntityList 即可。操作完成后，DataGrid 将使用最新结果刷新。如您所见，在异步操作启动前显示 ProgressBar，并在加载完所有数据时将其隐藏。这将是所有数据录入页面代码隐藏中常用的技术。

为了让用户开始在食物日志中输入食物，您需要为 AutoCompleteBox 挂钩一些重要的事件处理程序。您将需要 ItemFilter、Populating、DropDownOpened、GotFocus、SelectionChanged 和 TextChanged 事件的处理程序，如下所示：

![](img/48bd489c833bd759ce4dd6ba5f9656fe_239_0.png)

```csharp
AutoComplete.ItemFilter += (se, evt) => true;
AutoComplete.Populating += new PopulatingEventHandler(AutoComplete_Populating);
AutoComplete.DropDownOpened += (se, ev) => SearchingText.Visibility = Visibility.Collapsed;
AutoComplete.GotFocus += (se, ev) => AutoComplete.Text = "";
AutoComplete.SelectionChanged += (se, ev) =>
{
    if (AutoComplete.SelectedItem == null)
        CreateFoodLogEntry(AutoComplete.SelectedItem as FitnessTrackerPlus.Web.Data.Food);
    SearchingText.Visibility = Visibility.Collapsed;
};
AutoComplete.TextChanged += (se, ev) =>
{
    if (String.IsNullOrEmpty(AutoComplete.Text))
        SearchingText.Visibility = Visibility.Collapsed;
    else
    {
        SearchingText.Text = "Searching Foods...";
        SearchingText.Visibility = Visibility.Visible;
    }
};

private void AutoComplete_Populating(object sender, PopulatingEventArgs e)
{
    // Search for matching foods and make sure that the ServingSize
    // information is returned
    FoodContext autocompleteContext = new FoodContext();
    AutoComplete.ItemsSource = autocompleteContext.Foods;
    autocompleteContext.Load<FitnessTrackerPlus.Web.Data.Food>(
        autocompleteContext.SearchFoodsQuery(Globals.CurrentUser.Id,
        Globals.MaxAutoCompleteResults, AutoComplete.Text, true),
        System.Windows.Ria.LoadBehavior.RefreshCurrent,
        (foodsLoaded) =>
        {
            if (!foodsLoaded.HasError)
            {
                AutoComplete.PopulateComplete();
                if (foodsLoaded.TotalEntityCount == 0)
                    SearchingText.Text = "No foods found";
            }, null);
    e.Cancel = true;
}
```

代码片段 FoodLog.xaml.cs

AutoComplete_Populating 事件处理程序负责在服务器上调用 SearchFoods 操作，它将把所有返回的食物加载到 Food EntityList 中。操作完成后，您需要调用 PopulateComplete 以让 AutoCompleteBox 知道已完成使用数据填充 ItemsSource。如果没有返回食物，您应该使用相邻的 TextBlock 让用户知道。相邻的 TextBlock 将保持隐藏，直到触发 TextChanged 事件，该事件在用户开始在控件中键入时立即发生。当控件的异步加载完成时，将触发 DropDownOpened 事件，导致 TextBlock 再次隐藏。DropDownOpened 事件触发后，用户现在可以从结果列表中进行食物选择。选择完成后，将触发 SelectionChanged 事件，并使用所选食物和默认份量信息创建新的食物日志条目。以下是负责创建新食物日志条目的代码：

![](img/48bd489c833bd759ce4dd6ba5f9656fe_240_0.png)

```csharp
private void CreateFoodLogEntry(FitnessTrackerPlus.Web.Data.Food food)
{
    FoodLogEntry entry = new FoodLogEntry();
    ProgressBar.Visibility = Visibility.Visible;
    // Setup new food log entry with selected date, food and current user
    entry.food_id = food.id;
    entry.entry_date = Globals.SelectedDate;
    entry.user_id = Globals.CurrentUser.Id;
    entry.servings = 1;
    entry.Food = food;
    context.FoodLogEntries.Add(entry);
    context.SubmitChanges((ChangesSubmitted) => { ProgressBar.Visibility = Visibility.Collapsed; }, null);
}
```

代码片段 FoodLog.xaml.cs

创建新条目就像将新 FoodLogEntry 对象添加到 DomainContext 对象上的 FoodLogEntries EntityList 并调用 SubmitChanges 一样简单。操作完成后，新条目将自动出现在 DataGrid 中。再简单不过了！创建条目且 DropDownBox 再次折叠后，您仍会看到搜索文本停留在 AutoCompleteBox 中。因为这可能会让用户感到困惑，您将在 GotFocus 事件中清除搜索文本。

AutoCompleteBox 功能现已完成，是时候来查看更新 DataGrid 中现有条目了。由于用户界面侧重于快速向食物日志添加条目，您并未真正为用户提供输入份量信息的选项。其思路是快速添加所有食物，然后用户可以返回 DataGrid 并对 servings 列进行适当编辑。这是 DataGrid 中唯一不是 Read-Only 且定义了 CellEditingTemplate 的列。幸运的是，由于 servings 列是 TextBlock 控件，DataGrid 提供了包含用于更新的 TextBox 控件的 CellEditingTemplate，因此此处无需额外工作。

现在您只需添加实际处理更新操作的代码即可。当用户双击 DataGrid 行时，任何非 Read-Only 单元格都会更改为其相应的编辑模板。此时，用户可以更改当前单元格中的数据。当行失去焦点时，将引发 RowEditEnded 事件，因此您需要在此处查看将更改保存到数据库。通过利用 FoodService 的现有 DomainContext，您只需添加以下代码即可提交更改：

```csharp
private void FoodLogGrid_RowEditEnded(object sender,
    DataGridRowEditEndedEventArgs e)
{
    // Submit any food log changes and refresh the DataGrid
    if (context.HasChanges)
    {
        ProgressBar.Visibility = Visibility.Visible;
        context.SubmitChanges((ChangesSubmitted) =>
        {
            ProgressBar.Visibility = Visibility.Collapsed;
        }, null);
    }
}
```

就这么简单。首先，您只需查看 HasChanges 属性来检查 DomainContext 是否有任何更改，然后快速调用 SubmitChanges，一切都将保存到数据库。您甚至不需要编写任何额外代码来使 DataGrid 刷新。所有这些都由底层 DomainContext 以及 DataGrid 绑定的 FoodLogEntry 对象的 EntityList 处理。

## DataGrid 增强功能

在转到自定义食物创建和 GlobalCalendar 功能之前，我希望您了解为 FitnessTrackerPlus 日志页面对 DataGrid 所做的一些增强。有时在完成数据绑定操作并定义了自定义列定义后，您可能会注意到列大小并不总是能很好地对齐，并且 DataGrid 条目的右侧经常会留下额外的空白空间，如图 5-7 所示。





![](img/48bd489c833bd759ce4dd6ba5f9656fe_242_0.png)

### 图 5-7

也许这是小题大做，但我更希望复选框列位于 DataGrid 的最右侧，并且食品名称列能够扩展以填充剩余的所有空白空间。当然，你现在可以将列宽更改为固定宽度值，甚至使用预定义的 DataGridLength 常量之一，如表 5-4 所示。

### 表 5-4: DataGridLength 值

| 值 | 含义 |
| :--- | :--- |
| Auto | DataGrid 处理列宽的大小调整。 |
| SizeToCells | 列宽将与最大单元格值相同。 |
| SizeToHeader | 列宽将与列标题值相同。 |

虽然有这些选项很棒，但它们无法实现扩展食品名称列以占用所有可用空间的目标。理想情况下，这里应该能够使用星号大小调整（star sizing）来定义列宽，就像常规 Grid 控件一样。然而，Silverlight 中目前没有此选项，因此你需要想出其他方法。为了实现此目标，你可以在 Silverlight 项目的 utility 文件夹中添加一个名为 DataGridHelper 的新静态帮助器类。以下代码显示了 ResizeGrid 方法，你将在整个 FitnessTrackerPlus 中使用它，以确保 DataGrid 控件上的 CheckBox 列完全对齐到最右侧，并且传递给 ResizeGrid 方法的列索引会被扩展以利用所有剩余空间。

```
using System.Windows.Controls;

namespace FitnessTrackerPlus.Utility
{
    public static class DataGridHelper
    {
        public static void ResizeGrid(int column_index,
            DataGrid grid)
        {
            double consumedWidth = 0;
            double availableWidth = 0;

            foreach (DataGridColumn column in grid.Columns)
                consumedWidth += column.ActualWidth;

            availableWidth = (grid.ActualWidth -
                consumedWidth) - 5;

            // Expand the specified column to use up
            // all remaining width
            // Subtract 5 from available width to
            // avoid enabling horizontal scrollbar
            if (availableWidth > 0)
            {
                grid.Columns[column_index].Width = new
                    DataGridLength(availableWidth +
                    grid.Columns[column_index].Width.Value);
                grid.UpdateLayout();
            }
        }
    }
}
```

代码片段 DataGridHelper

要使用此方法，你应该在 DataGrid 上为 LayoutUpdated 事件添加一个事件处理程序，如下所示：

```
FoodLogGrid.LayoutUpdated += (se, ev) =>
{
    DataGridHelper.ResizeGrid(0, FoodLogGrid);
};
```

代码片段 FoodLog.xaml.cs

因为食品名称列是 DataGrid 中的第一列，你只需传入索引值为零以及 DataGrid 本身。每当从底层数据源创建、更新或删除新日志条目时，DataGrid 的 LayoutUpdated 事件都会触发。调整浏览器窗口大小也会触发该事件，这确保了当 DataGrid 扩展以填充 DockPanel 控件中的可用空间时，列大小也会得到纠正。图 5-8 显示了由 ResizeGrid 方法正确调整大小和排列的更新后的 DataGrid。

![](img/48bd489c833bd759ce4dd6ba5f9656fe_244_0.png)

## 添加代码以选择或取消选择所有行

在设计 DataGrid 时，你为每一行添加了 CheckBox 控件，包括列标题的 CheckBox 列，其意图是点击列标题的 CheckBox 即可选择/取消选择 DataGrid 中的所有行。你在自定义标题样式中为 Checked 和 Unchecked 事件声明了一个通用事件处理程序。现在是时候查看使“全选/取消全选所有项”功能实际工作的代码了。让我们来看看标题 CheckBox 的以下事件处理程序代码：

```
private void CheckAll_Checked(object sender, RoutedEventArgs e)
{
    foreach (FoodLogEntry entry in context.FoodLogEntries)
    {
        FoodLogGrid.SelectedItem = entry;
        CheckBox selectItem = FoodLogGrid.Columns[FoodLogGrid.Columns.Count -
            1].GetCellContent(FoodLogGrid.SelectedItem) as CheckBox;
        if (selectItem != null)
            selectItem.IsChecked = (sender as CheckBox).IsChecked;
    }
}
```

代码片段 FoodLog.xaml.cs

如你所见，实现此功能最简单的方法是遍历 FoodContext 对象中当前加载的所有 FoodLogEntry 实体，并利用 GetCellContent 调用检索 DataGrid 中每一行的 CheckBox 控件，并相应地设置 IsChecked 属性。如果 DataGrid 有一个类似于 ASP.NET DataGrid 控件中所发现的 Rows 集合对象供你遍历就好了，但 Silverlight 版本的 DataGrid 中没有此类属性。相反，你必须遍历绑定到 DataGrid ItemsSource 属性的集合。然后，你可以通过使用 ItemsSource 中的单个项来访问各个行。为了从 DataGrid 中删除选定的项，你需要使用类似的代码。你希望在删除选定项按钮控件的 Click 事件中处理项删除代码。以下是 Click 事件的代码：

```
private void DeletedSelected_Click(object sender, RoutedEventArgs e)
{
    List<FoodLogEntry> entries = new List<FoodLogEntry>();
    ProgressBar.Visibility = Visibility.Visible;

    foreach (FoodLogEntry entry in context.FoodLogEntries)
    {
        FoodLogGrid.SelectedItem = entry;

        CheckBox selectItem = FoodLogGrid.Columns[FoodLogGrid.Columns.Count -
        1].GetCellContent(FoodLogGrid.SelectedItem) as CheckBox;

        if (selectItem != null)
        {
            if (selectItem.IsChecked == true)
                entries.Add(entry);
        }
    }

    foreach (FoodLogEntry entry in entries)
    {
        context.FoodLogEntries.Remove(entry);
    }

    context.SubmitChanges(EntriesRemoved =>
    {
        ProgressBar.Visibility = Visibility.Collapsed;
    }, null);
}
```

代码片段 FoodLog.xaml.cs

此代码中唯一的主要区别是，你需要创建一个选定的食品日志条目临时列表，并在主 foreach 循环之外从 FoodContext 中删除它们。如果你尝试在循环内部删除项，将会抛出异常，因为你实际上是在枚举集合的同时修改了集合中的项——这从来都不会有好结果。删除所有选定的项后，调用 SubmitChanges 将负责从数据库中删除条目并刷新 DataGrid 控件以反映集合的变化。

## 支持右键单击上下文菜单

完成删除所有选定条目的代码后，你现在可以将注意力转向显示和处理 DataGrid 右键单击上下文菜单，该菜单还允许用户删除选定的条目。在早期版本的 Silverlight 中，当用户执行右键单击时，他们看到的只有显示“关于 Silverlight”窗口的 Silverlight 选项，如图 5-9 所示。

![](img/48bd489c833bd759ce4dd6ba5f9656fe_246_0.png)

### 图 5-9

不幸的是，这使得无法为用户提供他们在富客户端应用程序中已经习惯的传统上下文菜单行为。然而，随着 Silverlight 4 的推出，这不再是限制，所有控件现在都有相应的 MouseRightButtonDown 和 MouseRightButtonUp 事件。

要开始从 FoodLog.xaml 页面显示上下文菜单，你首先需要处理 dataGrid 控件上的这两个事件。在构造函数中只需添加以下代码：

```
FoodLogGrid.MouseRightButtonDown += (se, ev) => { ev.Handled = true; };
FoodLogGrid.MouseRightButtonUp += new MouseButtonEventHandler(FoodLogGrid_MouseRightButtonUp);
```

在 MouseRightButtonDown 事件处理程序中，你需要将 ev.Handled 设置为 true，仅此而已。这会告诉 Silverlight 运行时你正在处理右键单击，Silverlight 不应显示默认上下文菜单。接下来，你需要为 MouseRightButtonUp 事件添加处理程序。在以下代码中，Border 控件的 Margin 属性相对于 Canvas 父控件进行设置。这是使用从 MouseButtonEventArgs 参数传递的坐标完成的。设置 Margin 后，Visibility 会被切换，上下文菜单将出现在用户面前。





```csharp
protected void FoodLogGrid_MouseRightButtonUp(object sender,
    MouseButtonEventArgs e)
{
    RightClickBorder.Margin = new Thickness(e.GetPosition(RightClickMenu).X,
        e.GetPosition(RightClickMenu).Y, 0, 0);
    RightClickMenu.Visibility = Visibility.Visible;
}
```

### 代码片段 FoodLog.xaml.cs

如果你在想菜单是如何正确定位的，那么之前我在构造函数中提到过，承载整个上下文菜单的 Canvas 控件将被调整为屏幕的完整高度和宽度。完成此设置后，相对于父级 Canvas 控件设置 Margin 属性将确保包含右键菜单选项的 Border 控件显示在正确位置。将 Canvas.ZIndex 属性设置为较大的数字可确保 DataGrid 信息不会透过菜单显示。图 5-10 显示了用户执行右键单击操作时出现的新上下文菜单。

![](img/48bd489c833bd759ce4dd6ba5f9656fe_247_0.png)

### 图 5-10

右键菜单出现后，你仍需处理菜单中“删除所选”和“取消”选项的 MouseLeftButtonDown 事件。在以下代码中，DeleteEntryMenu 事件处理程序只是取消之前实现的 DeleteSelected_Click 事件处理程序，以执行删除操作。除此之外，删除和取消处理程序都会确保在退出前折叠右键菜单。

```csharp
protected void DeleteEntryMenu_MouseLeftButtonDown(object sender,
    MouseButtonEventArgs e)
{
    DeleteSelected_Click(this, new RoutedEventArgs());
    RightClickMenu.Visibility = Visibility.Collapsed;
}

protected void CancelEntryMenu_MouseLeftButtonDown(object sender,
    MouseButtonEventArgs e)
{
    RightClickMenu.Visibility = Visibility.Collapsed;
}
```

### 代码片段 FoodLog.xaml.cs

## 创建 GlobalCalendar 事件处理逻辑

代码隐藏文件中最后需要处理的一项是 GlobalCalendar 事件处理逻辑。当用户单击 GlobalCalendar 中的任何日期时，你需要处理 SelectedDatesChanged 事件并检索所选日期的所有食物日志条目。检索这些条目后，你还需要刷新 DataGrid 以反映新选定的日期。以下是处理 SelectedDatesChanged 事件的代码，用于加载所选日期的食物日志条目。

![](img/48bd489c833bd759ce4dd6ba5f9656fe_248_0.png)

```csharp
Calendar.SelectedDatesChanged += (se, ev) =>
{
    if (Calendar.SelectedDate.HasValue)
    {
        Globals.SelectedDate = Calendar.SelectedDate.Value;
        LoadFoodLog();
    }
};
```

### 代码片段 FoodLog.xaml.cs

处理此事件时，不要忘记更新静态 Globals 类中包含的 SelectedDate 变量。这样做可确保，如果用户切换到运动或测量日志页面，这些页面将基于当前选定的日期（而不是当前日期）加载数据——这可能会让期望查看其在 GlobalCalendar 控件上刚刚选择的日期的条目的用户感到困惑。

以下各部分将介绍允许用户创建自定义食物并将其添加到当前食物日志中所需的控件。

## 支持自定义食物

尽管你为用户提供了相当广泛的默认食物列表供其选择，但他们不可避免地会想要向食物日志中添加自定义食物。你已经在 XAML 代码中定义了一个 Button 控件来处理这种情况，而 Click 事件处理程序需要在模态 ChildWindow 中显示自定义食物数据录入表单，用户可利用该表单添加自定义食物信息。你希望将创建自定义食物的代码分离到一个名为 CustomFood 的新 UserControl 中。此新控件应放置在 Silverlight 项目的 Views/Food 文件夹中。

CustomFood 控件基本上由一个 DataForm 组成，其中包含自定义的 DataField 声明，这些声明包括在数据库中创建自定义食物对象所需的所有属性。由于此 DataForm 的目的仅用于处理创建新自定义食物，因此你可以安全地将 DataForm 从一开始就设置为 EditMode，并隐藏 DataForm 中包含的任何与集合导航或创建和删除对象相关的命令按钮。清单 5-2 显示了 CustomFood 控件的 XAML 代码，其中显示了 DataForm 及自定义 DataField 声明：

### 清单 5-2: CustomFood.xaml

```xml
<UserControl x:Class="FitnessTrackerPlus.Views.Food.CustomFood"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    xmlns:data="clr-namespace:System.Windows.Controls;assembly=System.Windows.Controls.Data.DataForm.Toolkit">
    <UserControl.Resources>
        <Style x:Key="CustomFoodFormStyle" TargetType="data:DataForm">
            <Setter Property="AutoEdit" Value="True" />
            <Setter Property="AutoGenerateFields" Value="False" />
            <Setter Property="Foreground" Value="#FF000000" />
        </Style>
        <Style x:Key="NutritionFactsTextStyle" TargetType="TextBlock">
            <Setter Property="Text" Value="Nutrition Facts" />
            <Setter Property="FontSize" Value="18" />
            <Setter Property="Margin" Value="2,0,0,0" />
        </Style>
        <Style x:Key="RectangleStyle" TargetType="Rectangle">
            <Setter Property="Fill" Value="#FF000000" />
            <Setter Property="Stroke" Value="#FFFF0000" />
            <Setter Property="Margin" Value="0,5,0,0" />
        </Style>
        <Style x:Key="RectangleThinStyle" BasedOn="{StaticResource RectangleStyle}" TargetType="Rectangle">
            <Setter Property="Height" Value="2" />
        </Style>
        <Style x:Key="RectangleThickStyle" BasedOn="{StaticResource RectangleStyle}" TargetType="Rectangle">
            <Setter Property="Height" Value="5" />
        </Style>
        <Style x:Key="TextBoxStyle" TargetType="TextBox">
            <Setter Property="FontSize" Value="10" />
            <Setter Property="TextAlignment" Value="Center" />
        </Style>
        <Style x:Key="LargeTextBoxStyle" BasedOn="{StaticResource TextBoxStyle}" TargetType="TextBox">
            <Setter Property="Width" Value="200" />
        </Style>
        <Style x:Key="SmallTextBoxStyle" BasedOn="{StaticResource TextBoxStyle}" TargetType="TextBox">
            <Setter Property="Width" Value="50" />
            <Setter Property="HorizontalAlignment" Value="Right" />
        </Style>
    </UserControl.Resources>
    <data:DataForm x:Name="CustomFoodForm" Style="{StaticResource CustomFoodFormStyle}">
        <data:DataForm.EditTemplate>
            <DataTemplate>
                <StackPanel>
                    <TextBlock Style="{StaticResource NutritionFactsTextStyle}" />
                    <Rectangle Style="{StaticResource RectangleThinStyle}" />
                    <data:TextBox Text="{Binding Path=name, Mode=TwoWay}" Style="{StaticResource LargeTextBoxStyle}" />
                    <data:DataField>
                        <TextBox Text="{Binding Path=amount, Mode=TwoWay}" Style="{StaticResource SmallTextBoxStyle}" />
                    </data:DataField>
                    <data:DataField>
                        <TextBox Text="{Binding Path=serving_size, Mode=TwoWay}" Style="{StaticResource LargeTextBoxStyle}" />
                        <Rectangle Style="{StaticResource RectangleThickStyle}" />
                    </data:DataField>
                    <data:DataField>
                        <TextBox Text="{Binding Path=calories, Mode=TwoWay}" Style="{StaticResource SmallTextBoxStyle}" />
                        <Rectangle Style="{StaticResource RectangleThickStyle}" />
                    </data:DataField>
                    <data:DataField>
                        <TextBox Text="{Binding Path=total, Mode=TwoWay}" Style="{StaticResource SmallTextBoxStyle}" />
                        <Rectangle Style="{StaticResource RectangleThinStyle}" />
                    </data:DataField>
                    <data:DataField>
                        <TextBox Text="{Binding Path=carbohydrate, Mode=TwoWay}" Style="{StaticResource SmallTextBoxStyle}" />
                        <Rectangle Style="{StaticResource RectangleThinStyle}" />
                    </data:DataField>
                    <data:DataField>
                        <TextBox Text="{Binding Path=protein, Mode=TwoWay}" Style="{StaticResource SmallTextBoxStyle}" />
                    </data:DataField>
                </StackPanel>
            </DataTemplate>
        </data:DataForm.EditTemplate>
    </data:DataForm>
</UserControl>
```

在 CustomFood 控件的代码隐藏文件中，DataForm 将使用之前添加到食物元数据文件中的验证规则来处理对用户提供的数据进行验证。当



当用户完成食物和营养详细信息的输入后，您需要使用以下代码处理 DataForm 的 EditEnded 事件：

```csharp
private void CustomFoodForm_EditEnded(object sender, DataFormEditEndedEventArgs e)
{
    if (e.EditAction == DataFormEditAction.Cancel && CustomFoodCanceled != null)
        CustomFoodCanceled(this, null);
    else
    {
        if (CustomFoodForm.ValidateItem())
        {
            // If validation succeeds then add the food to the database
            foodContext.Foods.Add(CustomFoodForm.CurrentItem as
                FitnessTrackerPlus.Web.Data.Food);
            foodContext.SubmitChanges((FoodSubmitted) =>
            {
                if ((!FoodSubmitted.HasError && CustomFoodCreated != null))
                    CustomFoodCreated(this, new
                    CustomFoodCreatedEventArgs(CustomFoodForm.CurrentItem as
                    FitnessTrackerPlus.Web.Data.Food));
            }, null);
        }
    }
}
```

代码片段 CustomFood.xaml.cs

这段代码其实并不复杂。首先，您需要确保到达事件处理程序时不是因为用户决定取消编辑操作。接下来，您应该调用 ValidateItem，指示 DataForm 使用元数据文件中设置的验证特性对自定义食物对象进行验证。最后，您应该将新的自定义食物添加到 Foods 实体列表中；调用 SubmitChanges 可确保新食物对象存储在数据库中。不过，此操作完成后，您还应假设用户期望在同一操作中创建相应的食物日志条目。毕竟，他们创建自定义食物的唯一原因就是为了添加新的食物日志条目。出于这个原因，您需要创建一个新的自定义事件，该事件从 CustomFood 类触发，表示自定义食物创建已完成，并且父控件可以安全地使用新的自定义食物信息创建新的 FoodLogEntry 项。这是通过向父控件触发 CustomFoodCreated 事件来完成的。

创建自定义事件及其关联的委托非常简单。首先，您向 CustomFood 类添加一个公共事件和委托签名，如下所示：

```csharp
public delegate void CustomFoodCreatedEventHandler(object sender,
    CustomFoodCreatedEventArgs e);
public event CustomFoodCreatedEventHandler CustomFoodCreated;
```

代码片段 CustomFood.xaml.cs

然后，在同一文件中但位于 CustomFood 类下方，您添加以下 CustomFoodCreatedEventArgs 类：

![](img/48bd489c833bd759ce4dd6ba5f9656fe_252_0.png)

```csharp
public class CustomFoodCreatedEventArgs
{
    private FitnessTrackerPlus.Web.Data.Food custom_food = null;

    public CustomFoodCreatedEventArgs() { }

    public CustomFoodCreatedEventArgs(FitnessTrackerPlus.Web.Data.Food custom_food)
    {
        this.custom_food = custom_food;
    }

    public FitnessTrackerPlus.Web.Data.Food CreatedFood
    {
        get { return custom_food; }
    }
}
```

代码片段 CustomFood.xaml.cs

对此事件的监听者相关的唯一项是创建的自定义食物对象，因此您有一个名为 CreatedFood 的公共属性，监听者可以使用该属性来添加新的食物日志条目。如果用户取消操作怎么办？嗯，在这种情况下不会创建任何自定义食物，因此您可以使用一个非常简单的公共事件，该事件使用标准 EventHandler 签名，如下所示：

![](img/48bd489c833bd759ce4dd6ba5f9656fe_252_1.png)

```csharp
public event EventHandler CustomFoodCanceled;
```

代码片段 CustomFood.xaml.cs

回顾主 FoodLog 页面中自定义食物 Button 的 Click 事件处理程序，您现在还应该处理 CustomFood 对话框的创建以及新 FoodLogEntry 的创建。以下是自定义食物 Button 控件的 click 事件处理程序：

![](img/48bd489c833bd759ce4dd6ba5f9656fe_252_2.png)

```csharp
private void CustomFood_Click(object sender, RoutedEventArgs e)
{
    ChildWindow modalWindow = new ChildWindow();
    CustomFood customFood = new CustomFood();

    customFood.CustomFoodCanceled += (s, ev) => { modalWindow.Close(); };
    customFood.CustomFoodCreated += (s, ev) =>
    {
        CreateFoodLogEntry(ev.CreatedFood);
        modalWindow.Close();
    };

    modalWindow.Title = "Add Custom Food*";
    modalWindow.Content = customFood;
    modalWindow.Show();
}
```

代码片段 FoodLog.xaml.cs

如您所见，如果创建了自定义食物，您只需使用 CustomFoodCreatedEventArgs 变量的 CreatedFood 属性创建一个新的 FoodLogEntry。但是，如果用户取消操作，您只需关闭模式对话框窗口。图 5-11 显示了 CustomFood 控件的实际运行情况。

![](img/48bd489c833bd759ce4dd6ba5f9656fe_253_0.png)

图 5-11

## 摘要

您终于拥有了一个功能完整的应用程序部分，它解决了网站的主要需求之一。在本章中，您逐步了解了如何组合 GlobalCalendar、AutoCompleteBox、DataForm 和 DataGrid 控件来创建功能强大且丰富的数据输入屏幕。您还了解了添加中间层实现有多么容易，该实现结合了 LINQ to SQL 和 WCF RIA Services 框架。我希望在完成本章后，您能真正扎实地掌握如何在自己使用 Silverlight 构建的富互联网应用程序中利用所有这些技术。除此之外，您还了解了一些用于自定义 DataGrid 控件开箱即用功能的技术，以进一步增强用户界面。到本书此时，您甚至可以开始记录每天吃的食物了。您可能会不幸地发现，在任何给定的软件开发会话中会消耗多少卡路里。不过不用担心——完成下一章后，您将拥有一个可用的运动日志页面，从而能够查看自己是否通过输入成千上万行代码成功燃烧了所有这些卡路里。

## 是时候去健身房了

### 创建运动日志

多亏了您在上一章中付出的努力，FitnessTrackerPlus 的用户现在可以记录每天吃的食物了。现在您想为他们提供一种简便的方法来记录他们的运动习惯。与食物日志页面一样，您需要设计一个有利于记录运动的用户界面。这意味着食物日志页面使用的控件可能并不最适合记录运动。因此，您需要相应地设计用户界面。

创建运动日志条目时记录的信息会因所执行的运动类型而异。在记录有氧运动时，用户会想要跟踪速度、距离、持续时间等信息。但是，在记录重量训练运动时，用户很可能只关心总重复次数和所执行运动的重量等信息。出于这个原因，在显示条目时，您将为每种运动类型使用单独的 DataGrid 控件。

您将了解如何使用 WCF RIA Services 框架中包含的新 DomainDataSource 控件来协调这些 DataGrid 控件之间的操作，以及筛选显示的条目，使有氧运动出现在一个 DataGrid 中，而重量训练运动出现在另一个 DataGrid 中。您还将了解如何利用 DomainDataSource 控件的分组和排序功能，确保重量训练运动日志条目根据其关联的肌肉群进行分组；这使用户更容易根据正在锻炼的肌肉群来规划锻炼。

到本章结束时，您将完成向用户提供所有所需数据输入页面的三分之二工作。在此之后，您将了解如何利用所有这些数据为用户提供强大的图表功能，这将进一步帮助他们实现健身目标。





## PROBLEM

因为没有同时包含饮食计划和锻炼计划的健身计划是完整的，FitnessTrackerPlus 的用户期望能够记录他们每天进行的任何锻炼。锻炼日志页面需要为用户提供与饮食日志页面提供的许多相同的功能。与饮食日志页面的要求一样，用户期望为添加锻炼日志条目提供快速、丰富的用户界面。在创建饮食日志页面时，您为用户提供了从相当广泛的默认食物列表中选择的功能，以协助数据录入过程。您应该指望为用户提供类似的锻炼列表，供他们在锻炼日志页面上使用。与饮食日志页面一样，如果用户找不到他们要查找的锻炼，您需要为他们提供一种创建和存储自定义锻炼的方法，以便他们可以将其添加到锻炼日志中。

饮食日志页面的主要数据录入控件是 AutoCompleteBox 控件。用户只能通过在该控件中搜索匹配的食物或创建自定义食物来添加新的日志条目。对于这个锻炼日志页面，您需要考虑这个控件是否也应该用作本页面的主要数据录入机制。尽管您将为用户提供一个全面的锻炼列表供其选择，但搜索该列表可能不是用户创建新锻炼日志条目的最简单方式。您可能需要看看另一个控件（例如 ComboBox）是否更适合此场景。这样，您的用户可能可以按类型（例如有氧运动、重量训练和活动）筛选锻炼。选择锻炼类型后，另一个 ComboBox 可以动态填充与该类型匹配的锻炼列表。您可能已经在其他网站（例如 Kelly Blue Book）上见过类似的技术，在那里您在尝试检索汽车信息时会先选择品牌、型号，最后选择年份。这种级联 ComboBox 技术有时可以是一个非常快速的数据录入工具，当您的项目总列表可以被筛选并限制为几百个条目（而不是像食物搜索机制那样成千上万个条目）时，它效果很好。

需要解决的另一个问题是，用户很可能期望看到他们的锻炼日志条目按所执行的锻炼类型分组。您可能希望将锻炼分为三种不同的类型：有氧运动、重量训练和其他活动。针对这三种类型的锻炼收集的数据将大不相同。例如，输入跑步机跑步等有氧运动的用户可能期望记录距离、时间、消耗的卡路里等信息。输入卧推等重量训练的用户可能期望记录次数和重量等信息。这不仅对用户界面，也对数据库表结构提出了挑战。在考虑数据库表结构时，您需要做出一些重要的设计决策，例如是为所有锻炼日志条目使用一个表，还是将锻炼日志条目分为三种不同的类型，并为每种类型创建单独的锻炼日志条目表。

## DESIGN

在上一章中，“设计”部分首先做的事情是创建一个用户故事，以协助创建页面要求。由于这是一个非常有用的工具，用户故事将被用来为本章的锻炼日志页面以及下一章的测量日志页面创建要求列表。与往常一样，设计将被拆分为涵盖页面的主要功能，并进一步细分为用户界面、数据库、数据访问、业务逻辑和用户界面代码隐藏的设计讨论。到现在为止，您应该已经非常熟悉本书中使用的公式了，那么让我们开始创建一个用户故事，模拟典型用户到达锻炼日志页面时可能会做的事情。

## User Stories

以下是一些有助于为锻炼日志页面创建要求列表的用户故事。理想情况下，这两个故事都应与访问网站以使用此功能的真实用户的行为保持一致。与往常一样，您不需要编写数百个这样的故事。您只需要尝试想出一个场景，准确地代表典型用户在将锻炼输入日志时期望看到的内容。

### USER STORY New Exercise User

Tom 刚刚在当地健身房开始了一项新的锻炼计划。这不是他第一次这样做，但他希望这是最后一次。与过去几年困扰他的开始/停止锻炼循环继续下去相比，他希望将其作为日常习惯的一部分。为了确保他能每天坚持这个计划，他决定记录他每天进行的锻炼日志。如果这是 1986 年，他会跑到当地商店买一个方便的螺旋装订笔记本，记下他进行的每项锻炼。幸运的是，互联网存在，手写所有这些信息已不再必要。他迅速打开电脑，在 Google 上搜索在线健身追踪程序。在搜索结果的第一页，他注意到了 FitnessTrackerPlus。经过简单的注册流程后，他点击锻炼菜单，查看他的每日锻炼日志。现在是难点——他如何实际输入他的锻炼？今天，他锻炼了肩膀，所以他注意到一个肌肉群列表并选择了肩膀。选择后，所有与肩膀相关的锻炼出现在旁边的列表中。现在他只需选择他进行的第一个锻炼，锻炼就会立即添加到下面的表格中。这似乎足够简单，所以他尝试了另一个锻炼。不幸的是，他正在寻找的锻炼屏幕似乎不可用。但他注意到同一屏幕上有一个自定义锻炼按钮。回答关于自定义锻炼的几个问题后，他迅速将锻炼保存到他的自定义锻炼列表中，他创建的锻炼被添加到表格中。最棒的是，他现在每次访问网站时都可以使用他的自定义锻炼。Tom 印象深刻；整个过程只用了几秒钟，而不是他手动将所有信息写在笔记本上所需的几分钟。整个过程又快又轻松，无疑将成为他新日常习惯的一部分。

### Requirements

查看用户故事后，是时候为锻炼日志页面制定详细的要求列表了。当然，除了从用户故事中提取的任何要求外，您还需要确保要求列表涵盖本章问题部分中概述的任何原始问题。

- 用户应能以表格形式查看已执行的锻炼列表。
- 锻炼应根据添加到日志中的锻炼类型在锻炼日志中分组。
- 应有三种主要的锻炼类型：Cardio、Weight Training 和 Activity。
- 所有锻炼都应属于这些主要类别之一。
- 重量训练锻炼应根据关联的肌肉类型在日志中分组。
- 用户应能先选择锻炼类型筛选器，再选择锻炼列表本身来选择锻炼。
- 一旦做出选择，就应创建一个包含所选锻炼的新锻炼日志条目。
- 当用户在默认锻炼列表中找不到合适的匹配项时，用户应能创建自定义锻炼。
- 用户需要能够查看过去、现在和未来的日志条目。
- 用户应能创建、读取、更新和删除任何日志条目。
- 再次强调，用户应能访问右键菜单以删除所选条目。

不奇怪的是，列出的许多要求与食物日志设计期间创建的要求相匹配。用户仍然需要食物日志中设计的相同基本数据录入功能，事实上，您应该期望在下一章的测量日志中看到类似的要求。既然要求已完成，让我们来看看本章最重要的组件，即锻炼日志页面。

## Exercise Log

多亏了创建的用户故事，您现在有了一个完整的要求列表来作为设计的基础。设计讨论将像往常一样，从查看锻炼日志页面的拟议用户界面开始。请记住，最重要的是，本页面的目标是为用户提供快速且轻松的数据录入体验，因此您需要确保为工作选择正确的 Silverlight 控件。

### User Interface

锻炼日志页面的用户界面将与食物日志页面非常相似。与食物日志页面一样，新创建的条目应出现在 dataGrid 控件中。除此之外，您还需要提供一种方式，让用户按锻炼类型和潜在的肌肉群浏览锻炼。设计要求一种级联 ComboBox 类型的解决方案，类似于 Kelly Blue Book 或 CarMax 等汽车网站上找到的解决方案。这些解决方案涉及 ComboBox 控件，其内容取决于之前的选择。例如，您将提供一个 ComboBox 用于选择可用的锻炼类型之一，例如有氧运动、重量训练或活动。如果用户选择有氧运动或活动，则下一个 ComboBox 将填充属于所选锻炼类型的锻炼。如果用户选择重量训练，您需要动态显示一个额外的 ComboBox，以便用户可以根据所选肌肉群筛选锻炼列表。除了 ComboBox 控件外，您还需要在 ComboBox 控件旁边添加一个 Button 控件，用于显示自定义锻炼创建表单。这将在



用户无法在提供的默认练习列表中找到他们想要记录的练习。一旦用户完成与自定义练习相关的信息输入，应使用该练习创建一个新的练习日志条目，并根据练习类型将其添加到相应的 DataGrid 中。

在设计食物日志页面时，您只需要一个 DataGrid 来保存食物日志条目。练习日志页面则需要略有不同的设置。由于存在三种不同的练习类型，您希望按关联类型对练习进行分组。这将需要在页面上使用不止一个，而是三个独立的 DataGrid 控件。您将分别为有氧运动、重量训练和活动准备独立的 DataGrid。

您可能会想，为什么不能将所有内容都放在一个 DataGrid 中，并使用 DataGrid 控件的新分组功能按类型合并练习呢？您可以这样做，但当您考虑到各种练习所需的列时，情况可能会变得复杂。例如，有氧运动日志条目需要存储时间、距离、级别等内容。重量训练练习需要存储重量和次数，这些当然与有氧运动没有实际关联。这种决策可能比较困难，但归根结底取决于您是否想显示所有可能的列，并在没有关联的地方显示空值。我认为，让用户查看 DataGrid 并看到重量训练练习有五六个空列，可能会让用户感到困惑。闲话少说，让我们快速看看要使此页面正常工作需要哪些设计元素。图 6-1 显示了练习日志页面的潜在用户界面。

![](img/48bd489c833bd759ce4dd6ba5f9656fe_258_0.png)

## 数据库

练习日志页面需要几个新的数据库表。您需要表来保存练习类型、肌肉群、练习、练习到肌肉群的关联以及练习日志条目。表 6-1 显示了 exercise_types 表的架构。

表 6-1: exercise_types

| 列名 | 类型 | 描述 |
| --- | --- | --- |
| id | int | 类型的唯一标识字段 |
| type_name | varchar(50) | 练习类型名称；仅提供三种（cardio、weight training 和 activity） |

muscle_groups 表（表 6-2）将包含所有可用的肌肉群。您不会允许用户向此表添加内容，因此它将仅包含以下条目：abs、arms、back、chest、legs、neck 和 shoulders。

表 6-2: muscle_groups

| 列名 | 类型 | 描述 |
| --- | --- | --- |
| id | int | 肌肉群的唯一标识字段 |
| group_name | varchar(50) | 肌肉群名称（abs、arms、back、chest、legs、neck、shoulders） |

现在您需要一个地方来存储实际的练习信息。exercises 表（表 6-3）将保存所有默认练习以及用户创建的任何自定义练习。

表 6-3: exercises

| 列名 | 类型 | 描述 |
| --- | --- | --- |
| id | int | 练习的唯一标识字段 |
| exercise_name | varchar(100) | 练习名称 |
| exercise_type | int | 关联练习类型的 ID |
| user_id | int | 关联用户的 ID |

对于任何重量训练练习，都应与现有的某个肌肉群关联。exercises_muscle_groups 关联表（表 6-4）将提供此关联。

| 列名 | 类型 | 描述 |
| :--- | :--- | :--- |
| id | int | 关联的唯一标识字段 |
| muscle_group_id | int | 关联肌肉群的 ID |
| exercise_id | int | 关联重量训练练习的 ID |

尽管您将在三个独立的 DataGrid 控件中显示练习日志条目，但不一定需要将它们存储在三个独立的数据库表中。无论练习类型如何，所有条目都将共享 id、exercise_id、user_id、duration、calories、time 和 entry_date 列。因此，从数据库存储角度来看，在多个表中重复这些列并没有太大意义。更不用说在编写业务逻辑时会增加难度，因为您需要确保条目被添加和删除到正确的表中。按练习类型分离练习日志条目从用户界面角度来看是合理的，但在数据库方面则不然。在以下 exercise_logs 表中，当输入有氧运动时，reps 和 weight 列可能会有 NULL 值，但这最终仍然比在三个独立的数据库表中重复共享列的成本要低。仅业务逻辑实现方面的节省，可能就足以证明使用一个表（表 6-5）是值得的。

| 列名 | 类型 | 描述 |
| :--- | :--- | :--- |
| id | int | 条目的唯一标识字段 |
| exercise_id | int | 关联练习的 ID |
| user_id | int | 关联用户的 ID |
| duration | datetime | 执行练习的时长 |
| calories | int | 运动期间消耗的卡路里 |
| distance | float | 移动距离 |
| incline | float | 使用的坡度，通常见于有氧运动机器 |
| speed | float | 执行练习的速度，用于有氧运动 |
| reps | smallint | 重量训练练习执行的总重复次数 |
| weight | smallint | 执行重量训练练习时使用的总重量 |
| entry_date | datetime | 练习日志条目的日期 |

## 数据访问

数据访问代码将与食物日志页面非常相似，您需要为练习日志页面设计中使用的每个数据库表创建 LINQ to SQL 类。再次，您应该能够使用仅包含所有相关表的一个新 LINQ to SQL 类文件来实现这一点。不必花费无数小时创建数据访问类，这真是太好了，不是吗？大胆承认吧——您可以承认不再怀念做这件事了。

## 业务逻辑

与食物日志页面一样，业务逻辑需要包含一个名为 ExerciseService 的新 DomainService 类。在创建此服务时，您应注意，添加到 LINQ to SQL 类文件中的某些实体可能不需要启用编辑。例如，您不太可能希望允许编辑肌肉群、练习类型或练习到肌肉群的关系。在创建新 DomainService 时，您始终可以选择哪些实体应启用更新。如果在显示向导时没有特别选择编辑复选框，则代码生成器将仅向生成的 DomainService 添加添加、创建和删除方法。这可防止您使服务的调用者能够修改本质上为只读的实体。创建 ExerciseService 后，您最终将拥有表 6-6 中显示的方法，可供 Silverlight 客户端使用：

| 方法 | 描述 |
| :--- | :--- |
| GetExercisesByType | 应检索给定练习类型的所有练习 |
| GetExercisesByMuscleGroup | 应检索给定肌肉群的所有重量训练练习 |
| InsertExercise | 在数据库中创建新的自定义练习 |
| GetExerciseLogEntries | 检索给定日期和用户的所有练习日志条目 |
| InsertExerciseLogEntry | 在数据库中创建新的练习日志条目 |
| UpdateExerciseLogEntry | 更新指定的练习日志条目 |
| DeleteExerciseLogEntry | 从数据库中删除指定的练习日志条目 |
| GetExerciseTypes | 检索有效练习类型列表 |
| GetMuscleGroups | 检索有效肌肉群列表 |

## 用户界面代码隐藏文件

在用户界面代码隐藏文件中，您需要完成几件事。首先，您需要检索练习类型列表，以便填充第一个级联 ComboBox



控件。一旦从该控件中做出选择，您将需要一个事件处理程序来检索所选运动类型的运动，或者显示包含可用肌肉群列表的 ComboBox。从理论上讲，因为您预先确切知道数据库中存在哪些运动类型和肌肉群，您可以将列表硬编码在 XAML 中。我建议您仍然从数据库检索数据并使用数据绑定，因为您永远不知道何时可能决定向应用程序添加新的运动类型或肌肉群。

在为用户提供级联 ComboBox 设置后，他们应该能够先选择运动类型，再选择特定运动。您将需要一个事件处理程序来处理 ComboBox SelectionChanged 事件，以便创建并显示新的运动日志条目。说到运动日志条目，根据需求，您知道页面上需要多个 DataGrid 控件来处理日志条目的显示。应该有针对有氧运动、重量训练和活动的 DataGrid。理想情况下，您应该能够将每个 DataGrid 的 ItemsSource 属性设置为同一数据集合，同时添加过滤机制，以便每个 DataGrid 仅显示相应的运动类型。当然，这也对删除逻辑有一些影响。因为您有三个独立的 DataGrid 控件，您需要确保在 Delete 按钮的 Click 事件处理程序中应用删除逻辑之前，检查这三个控件是否有选定的项目。因为所有运动日志条目只有一个数据库表，您需要将每个 DataGrid 控件的 ItemsSource 属性设置为不同的数据集合。

支持自定义运动创建将与您在上一章中刚刚完成的工作非常相似。您将需要处理自定义食物按钮的 Click 事件，并显示一个包含自定义食物创建数据录入窗体的模态 ChildWindow。您应该有运动名称、类型的字段，如果用户选择重量训练作为运动类型，则还需要肌肉群字段。只有当用户创建新的重量训练运动时，肌肉群选择才应出现。否则，它应保持在 DataForm 上隐藏。

正如您在食物日志页面中计划的那样，您还需要处理 Calendar 控件的 SelectedDateChanged 事件，并确保显示所选日期的运动日志条目，同时将新选择的日期存储在 Globals 类中以供其他页面使用。任何与原位编辑和行删除相关的 DataGrid 事件都需要像在食物日志页面中一样实现。此页面删除处理程序的一个主要区别是，您需要遍历三个 DataGrid 控件中的每个条目，以构建要删除的条目列表。

## 解决方案

现在您已完成运动日志页面的设计，再次是时候查看所需功能的实现了。本章的这一部分涵盖创建级联 ComboBox 控件、处理多个 DataGrid 控件，以及使用 WCF RIA Services 框架中的新 DomainDataSource 控件进行数据绑定技术。与往常一样，尽管此处演示的技术是为 FitnessTrackerPlus 应用程序设计的，但您应该能够将本节所学内容轻松应用到您自己的基于 Silverlight 的解决方案中。

本章实现的主要功能是运动日志页面。用户将访问此页面以输入特定日期进行的任何运动。此页面的设计要求主要数据录入任务通过 ComboBox 控件来完成。用户将被期望使用 ComboBox 控件查找匹配的运动。做出选择后，将向日志添加新条目。与食物日志页面的情况一样，如果用户找不到准确匹配的运动，他们始终有创建自定义运动并将该自定义运动添加到日志的选项。与食物日志页面一样，用户将被期望快速添加所有已执行的运动，然后返回条目以更新与这些运动相关的任何其他信息。与往常一样，解决方案分解为围绕用户界面、数据库、数据访问、业务逻辑以及最后用户界面代码隐藏页面的讨论。

## 用户界面

此页面的用户界面将从创建食物日志页面时使用的相同 DockPanel 容器结构开始。该结构将数据录入控件保持在页面顶部，GlobalCalendar 停靠在页面右上角。所有 DataGrid 控件都将位于 DockPanel 声明的末尾，并使用 DockPanel 上的 LastChildFill 属性，以确保 DataGrid 区域利用所有可用屏幕空间。再次，通过使用 DockPanel 连同 LastChildFill 属性，您将确保 DataGrid 区域会拉伸以填充所有剩余屏幕空间，即使调整浏览器窗口大小也是如此。最棒的是，无需复杂的 JavaScript 代码即可实现此功能。

## 控件布局

以下代码显示了运动日志页面用户界面的 DockPanel 容器结构和整体布局：

![](img/48bd489c833bd759ce4dd6ba5f9656fe_263_0.png)

```xml
<Style x:Key="LogDockPanelStyle" TargetType="toolkit:DockPanel">
    <Setter Property="LastChildFill" Value="True" />
</Style>

<toolkit:DockPanel Style="{StaticResource LogDockPanelStyle}">
    <toolkit:DockPanel Style="{StaticResource HeaderDockPanelStyle}">
        <TextBlock Style="{StaticResource ExerciseLogHeader}" />
        <TextBlock x:Name="SelectedDate" Style="{StaticResource SelectedDateTextStyle}" />
    </toolkit:DockPanel>
    <ProgressBar x:Name="ProgressBar" Style="{StaticResource ProgressBarStyle}" />
    <toolkit:DockPanel>
        <StackPanel Style="{StaticResource CalendarPanelStyle}">
            <toolkit:GlobalCalendar ... />
        </StackPanel>
        <StackPanel Style="{StaticResource LogPanelStyle}">
        </StackPanel>
    </toolkit:DockPanel>
</toolkit:DockPanel>
```

由于您已在上一章中看到 GlobalCalendar XAML 声明，我已在容器中折叠了该声明。关于 GlobalCalendar 以及应用于有效日志日期的自定义样式，运动日志页面的工作方式将与食物日志页面完全相同。

此时，您应该已设置好 DockPanel 容器，以及 GlobalCalendar、标题文本、ProgressBar 控件和一个水平 StackPanel，后者将托管用于数据录入所需的 ComboBox 控件。说到 ComboBox 控件，现在是将它们添加到用户界面的好时机。您总共需要三个控件，分别用于托管运动类型、肌肉群和运动。如以下代码所示，肌肉群和运动 ComboBox 控件默认隐藏。这三个 ComboBox 控件将构成本章所需的级联行为。

![](img/48bd489c833bd759ce4dd6ba5f9656fe_264_0.png)

```xml
<Style x:Key="ExerciseEntryComboBoxStyle" TargetType="ComboBox">
    <Setter Property="Margin" Value="0,10,0,0" />
    <Setter Property="Height" Value="20" />
</Style>

<Style x:Key="ExerciseEntryHiddenComboBoxStyle" BasedOn="{StaticResource ExerciseEntryComboBoxStyle}" TargetType="ComboBox">
    <Setter Property="Visibility" Value="Collapsed" />
</Style>

<StackPanel Style="{StaticResource LogPanelStyle}">
    <StackPanel Style="{StaticResource ExerciseEntryStackPanelStyle}">
        <ComboBox x:Name="ExerciseTypes" Style="{StaticResource ExerciseEntryComboBoxStyle}" DisplayMemberPath="type_name" />
        <ComboBox x:Name="MuscleGroups" Style="{StaticResource ExerciseEntryHiddenComboBoxStyle}" DisplayMemberPath="group_name" />
        <ComboBox x:Name="Exercises" Style="{StaticResource ExerciseEntryHiddenComboBoxStyle}" DisplayMemberPath="exercise_name" />
        <Button Name="SubmitExercise" Style="{StaticResource CustomButtonStyle}" />
    </StackPanel>
</StackPanel>
```

代码片段 ExerciseLog.xaml

在前面的代码中，用户需要从默认唯一可见的 ComboBox 中选择运动类型。如果用户选择重量训练，则肌肉群 ComboBox 将变为可见。此时，用户需要从默认肌肉群中选择一个。做出选择后，与所选肌肉群匹配的运动将加载到第三个 ComboBox 中，该控件也将变为可见。如果用户碰巧选择有氧运动或活动运动类型，则肌肉群 ComboBox 将保持隐藏，而运动 ComboBox 将变为可见并加载与所选运动类型匹配的运动。无论哪种情况，一旦用户从运动的 ComboBox 控件中做出选择，将使用所选运动创建新的运动日志条目。





## 每种运动类型的 DataGrid

除了 ComboBox 控件之外，设计要求为每种可能的运动类型（共三种）设置独立的 DataGrid 控件。这意味着你应该拥有一个 DataGrid 来显示有氧运动条目、重量训练条目和其他活动的运动日志条目。

- 有氧运动网格：页面上添加的第一个数据网格控件是有氧运动网格。此 DataGrid 的用途是仅显示与有氧运动相关的运动日志条目。以下 XAML 代码显示了添加到运动日志页面的有氧运动网格声明。

![](img/48bd489c833bd759ce4dd6ba5f9656fe_265_0.png)

```
<data:DataGrid x:Name="CardioLogDataGrid" Style="{StaticResource DataGrid}" ItemsSource="{Binding Path=Data, ElementName=CardioData}" >
    <data:DataGrid.Columns>
        <data:DataGridTemplateColumn Header="Cardio" HeaderStyle="{StaticResource DataGridColumnHeaderCentered}" CellTemplate="{StaticResource DataGridTemplateColumn.CellTemplate}" >
            <DataTemplate>
                <TextBlock Text="{Binding Path=Exercise.exercise_name}" Style="{StaticResource DataGridTextBlockCentered}" />
            </DataTemplate>
        </data:DataGridTemplateColumn>
        <data:DataGridTemplateColumn.CellEditingTemplate>
            <toolkit_input:TimePicker x:Name="Duration" Value="{Binding Path=duration, Mode=TwoWay}" />
        </data:DataGridTemplateColumn.CellEditingTemplate>
        <data:DataGridTemplateColumn Header="Duration" HeaderStyle="{StaticResource DataGridColumnHeaderCentered}" CellTemplate="{StaticResource DataGridTemplateColumn.CellTemplate}" >
            <DataTemplate>
                <TextBlock Text="{Binding Path=duration, StringFormat='HH:mm:ss'}" Style="{StaticResource DataGridTextBlockCentered}" />
            </DataTemplate>
        </data:DataGridTemplateColumn>
        <data:DataGridTemplateColumn.CellEditingTemplate>
            <toolkit_input:TimePicker x:Name="Duration" Value="{Binding Path=duration, Mode=TwoWay}" />
        </data:DataGridTemplateColumn.CellEditingTemplate>
        <data:DataGridTemplateColumn Header="Calories" HeaderStyle="{StaticResource DataGridColumnHeaderCentered}" CellTemplate="{StaticResource DataGridTemplateColumn.CellTemplate}" >
            <DataTemplate>
                <TextBlock Text="{Binding Path=calories}" Style="{StaticResource DataGridTextBlockCentered}" />
            </DataTemplate>
        </data:DataGridTemplateColumn>
        <data:DataGridTemplateColumn.CellEditingTemplate>
            <TextBox Text="{Binding Path=calories, Mode=TwoWay}" />
        </data:DataGridTemplateColumn.CellEditingTemplate>
    </data:DataGrid.Columns>
</data:DataGrid>
```

## 代码片段 ExerciseLog.xaml

- 重量训练网格：页面上接下来要包含的 DataGrid 是重量训练网格。只有标记为重量训练的运动日志条目才应出现在此网格中。如以下 XAML 代码所示，重量训练网格只需为时间、运动名称、次数和重量定义几个自定义列：

```
<data:DataGrid x:Name="WeightTrainingLogGrid" Style="{StaticResource DataGrid}" ItemsSource="{Binding Path=Data, ElementName=WeightTrainingData}">
<data:DataGrid.Columns>
    <data:DataGridTemplateColumn Header="Weight Training"
        HeaderStyle="{StaticResource DataGridColumnHeaderCentered}">
        <data:DataGridTemplateColumn.CellTemplate>
            <DataTemplate>
                <TextBlock Text="{Binding Path=Exercise.exercise_name}"
                    Style="{StaticResource DataGridTextBlockCentered}" />
            </DataTemplate>
        </data:DataGridTemplateColumn.CellTemplate>
    </data:DataGridTemplateColumn>
    <data:DataGridTemplateColumn Header="Reps"
        HeaderStyle="{StaticResource DataGridColumnHeaderCentered}">
        <data:DataGridTemplateColumn.CellTemplate>
            <DataTemplate>
                <TextBlock Text="{Binding Path=reps}"
                    Style="{StaticResource DataGridTextBlock}" />
            </DataTemplate>
        </data:DataGridTemplateColumn.CellTemplate>
        <data:DataGridTemplateColumn.CellEditingTemplate>
            <DataTemplate>
                <TextBox Text="{Binding Path=reps, Mode=TwoWay}" />
            </DataTemplate>
        </data:DataGridTemplateColumn.CellEditingTemplate>
    </data:DataGridTemplateColumn>
    <data:DataGridTemplateColumn Header="Weight"
        HeaderStyle="{StaticResource DataGridColumnHeaderCentered}">
        <data:DataGridTemplateColumn.CellTemplate>
            <DataTemplate>
                <TextBlock Text="{Binding Path=weight}"
                    Style="{StaticResource DataGridTextBlockCentered}" />
            </DataTemplate>
        </data:DataGridTemplateColumn.CellTemplate>
        <data:DataGridTemplateColumn.CellEditingTemplate>
            <DataTemplate>
                <TextBox Text="{Binding Path=weight, Mode=TwoWay}" />
            </DataTemplate>
        </data:DataGridTemplateColumn.CellEditingTemplate>
    </data:DataGridTemplateColumn>
    <data:DataGridTemplateColumn HeaderStyle="{StaticResource DataGridColumnHeaderCheckBox}">
        <data:DataGridTemplateColumn.CellTemplate>
            <DataTemplate>
                <CheckBox x:Name="DeleteEntry"
                    Style="{StaticResource DeleteCheckBox}" />
            </DataTemplate>
        </data:DataGridTemplateColumn.CellTemplate>
    </data:DataGridTemplateColumn>
</data:DataGrid.Columns>
</data:DataGrid>
```

- 活动网格：要添加到页面的最后一个 DataGrid 是活动网格。所有未标记为有氧运动或重量训练的运动都将出现在此处。这包括任何体育运动、日常活动、团体锻炼等等。以下是此最终 DataGrid 控件的 XAML 代码：

![](img/48bd489c833bd759ce4dd6ba5f9656fe_268_0.png)

```
<data:DataGrid x:Name="ActivityLogGrid" Style="{StaticResource DataGrid}"
ItemsSource="{Binding Path=Data, ElementName=ActivityData}">
<data:DataGrid.Columns>
<data:DataGridTemplateColumn Header="Activities"
HeaderStyle="{StaticResource DataGridColumnHeaderCentered}">
<data:DataGridTemplateColumn.CellTemplate>
<DataTemplate>
<TextBlock Text="{Binding Path=Exercise.exercise_name}"
Style="{StaticResource DataGridTextBlockCentered}" />
</DataTemplate>
</data:DataGridTemplateColumn.CellTemplate>
</data:DataGridTemplateColumn>
<data:DataGridTemplateColumn Header="Duration"
HeaderStyle="{StaticResource DataGridColumnHeaderCentered}">
<data:DataGridTemplateColumn.CellTemplate>
<DataTemplate>
<TextBlock Text="{Binding Path=duration,
Converter={StaticResource TimePicker x:Name="Duration"
Value="{Binding Path=duration,
Mode=TwoWay, Converter="{StaticResource
DurationConverter}"}" />
</DataTemplate>
</data:DataGridTemplateColumn.CellEditingTemplate>
</data:DataGridTemplateColumn>
<data:DataGridTemplateColumn Header="Calories"
HeaderStyle="{StaticResource DataGridColumnHeaderCentered}">
<data:DataGridTemplateColumn.CellTemplate>
<DataTemplate>
<TextBlock Text="{Binding Path=calories}"
Style="{StaticResource DataGridTextBlock}" />
</DataTemplate>
</data:DataGridTemplateColumn.CellTemplate>
<data:DataGridTemplateColumn.CellEditingTemplate>
<DataTemplate>
<TextBox Text="{Binding Path=calories, Mode=TwoWay}" />
</DataTemplate>
</data:DataGridTemplateColumn.CellEditingTemplate>
</data:DataGridTemplateColumn>
</data:DataGrid.Columns>
</data:DataGrid>
```





<CheckBox x:Name="DeleteEntry"
Style="{StaticResource DataGridCheckBox}" />
</DataTemplate>
</DataGridTemplateColumn.CellTemplate>
</DataGridTemplateColumn>
</data:DataGrid>

Code snippet ExerciseLog.xaml 可用

## 使用 DomainDataSource 控件

在向页面添加 DataGrid 控件后，您需要决定在此处使用的数据绑定实现方式。在上一页中，所有数据绑定逻辑都是通过直接使用 DomainContext 对象在代码隐藏中处理的。虽然您可以在此处直接使用 DomainContext 来实现数据绑定，但您需要添加大量自定义代码来适当筛选 DataGrid 控件，以便它们根据正在记录的锻炼类型显示相应的条目。

与其走这条路，不如我向您介绍一个包含在 WCF RIA Services Framework 中的新控件，它可以实现更平滑的实现，只需在代码隐藏中编写极少量代码，并提供对筛选、分页、排序和分组的内置支持。这个新控件就是 DomainDataSource 控件，它是 WCF RIA Services Framework 最酷的新功能之一。ASP.NET 开发者始终拥有大量数据控件，可用于在 ASP.NET 页面中以声明方式执行数据绑定功能，且代码隐藏页面中只需编写少量代码。其中大多数控件甚至还为数据对象提供了对 CRUD 操作的内置支持。有了 DomainDataSource 控件，Silverlight 开发者终于拥有了与传统 ASP.NET 数据绑定控件类似的解决方案。开始使用 DomainDataSource 之前，您首先需要在锻炼日志页面顶部添加以下命名空间声明：

![](img/48bd489c833bd759ce4dd6ba5f9656fe_269_0.png)

```
xmlns:ria_controls="clr-namespace:System.Windows.Controls;assembly=System.Windows.Controls.Ria"
xmlns:ria_data="clr-namespace:System.Windows.Data;assembly=System.Windows.Controls.Ria"
```

Code snippet ExerciseLog.xaml

然后，您应该在先前定义的每个 DataGrid 控件下方添加一个 DomainDataSource 控件，从而得到以下 XAML 代码：

![](img/48bd489c833bd759ce4dd6ba5f9656fe_269_1.png)

```
<data:DataGrid x:Name="CardioDataGrid">
<ria_controls:DomainDataSource x:Name="CardioData"
</ria_controls:DomainDataSource>
<data:DataGrid x:Name="WeightTrainingLogGrid">
<ria_controls:DomainDataSource x:Name="WeightTrainingData"
</ria_controls:DomainDataSource>
```

Code snippet ExerciseLog.xaml

<data:DataGrid x:Name="ActivityLogGrid">
<ria_controls:DomainDataSource x:Name="ActivityData"
</ria_controls:DomainDataSource>
```

Code snippet ExerciseLog.xaml

在每个 DataGrid 控件下方添加 DomainDataSource 控件后，您现在需要告诉控件如何加载所需数据。DomainDataSource 依赖于在 XAML 声明中包含的底层 DomainContext 对象，如以下代码所示：

```
<ria_controls:DomainDataSource x:Name="CardioData"
<ria_controls:DomainDataSource.DomainContext>
<fitnesstrackerplus:ExerciseContext />
</ria_controls:DomainDataSource.DomainContext>
</ria_controls:DomainDataSource>

<ria_controls:DomainDataSource x:Name="WeightTrainingData"
<ria_controls:DomainDataSource.DomainContext>
<fitnesstrackerplus:ExerciseContext />
</ria_controls:DomainDataSource.DomainContext>
</ria_controls:DomainDataSource>

<ria_controls:DomainDataSource x:Name="ActivityData"
<ria_controls:DomainDataSource.DomainContext>
<fitnesstrackerplus:ExerciseContext />
</ria_controls:DomainDataSource.DomainContext>
</ria_controls:DomainDataSource>
```

Code snippet ExerciseLog.xaml

页面加载时，DomainDataSource 将实例化一个新的 ExerciseContext 实例。除了 DomainContext 之外，您还需要指定用于加载 DomainContext 的方法。在此示例中，您希望将 GetExerciseLogEntries 分配为 QueryMethod：

```
<ria_controls:DomainDataSource x:Name="CardioData"
QueryName="GetExerciseLogEntries" AutoLoad="True"
<ria_controls:DomainDataSource.DomainContext>
<fitnesstrackerplus:ExerciseContext />
</ria_controls:DomainDataSource.DomainContext>
</ria_controls:DomainDataSource>

<ria_controls:DomainDataSource x:Name="WeightTrainingData"
QueryName="GetExerciseLogEntries" AutoLoad="True"
<ria_controls:DomainDataSource.DomainContext>
<fitnesstrackerplus:ExerciseContext />
</ria_controls:DomainDataSource.DomainContext>
</ria_controls:DomainDataSource>

<ria_controls:DomainDataSource x:Name="ActivityData"
QueryName="GetExerciseLogEntries" AutoLoad="True"
<ria_controls:DomainDataSource.DomainContext>
<fitnesstrackerplus:ExerciseContext />
</ria_controls:DomainDataSource.DomainContext>
</ria_controls:DomainDataSource>
```

Code snippet ExerciseLog.xaml

通过将 AutoLoad 设置为 true，DomainDataSource 将在页面加载时自动执行查询，并将请求的实体加载到底层 DomainContext 中。完成 DomainDataSource 声明后，您还需要修改 DataGrid 控件，以确保 ItemsSource 属性绑定到 DomainDataSource 加载的数据，使用以下代码：

![](img/48bd489c833bd759ce4dd6ba5f9656fe_271_0.png)

```
<data:DataGrid x:Name="CardioLogGrid" ItemsSource="{Binding Path=Data, ElementName=CardioData}"
<data:DataGrid x:Name="WeightTrainingLogGrid" ItemsSource="{Binding Path=Data, ElementName=WeightTrainingData}"
<data:DataGrid x:Name="ActivityLogGrid" ItemsSource="{Binding Path=Data, ElementName=ActivityData}"
```

Code snippet ExerciseLog.xaml

如果 GetExerciseLogEntries 方法不需要其他参数，您的工作就完成了，加载页面将导致所有三个 DataGrid 控件都从 DomainDataSource 加载数据。但实际上，由于 GetExerciseLogEntries 方法实际上需要当前用户的 ID 和条目日期，指定的查询方法将失败。话虽如此，要使此解决方案正常工作，似乎仍有其他工作要完成。让我们先快速了解一下每个 DomainDataSource 控件中如何使用 DomainContext。目前，每个控件都有自己定义的 DomainContext。由于三个控件实际上都将从同一表加载数据，但根据要求进行筛选，您应该能够在所有三个 DomainDataSource 控件之间共享一个通用的 DomainContext 对象。为此，您需要在页面顶部的 page.Resources 部分中添加一个新的 ExerciseContext。

![](img/48bd489c833bd759ce4dd6ba5f9656fe_271_1.png)

```
<navigation:Page.Resources>
<fitnesstrackerplus:ExerciseContext x:Key="ExerciseContext" />
</navigation:Page.Resources>
```

Code snippet ExerciseLog.xaml

接下来，您需要修改所有三个 DomainDataSource 控件，在 XAML 代码中指向此 ExerciseContext 实例：

![](img/48bd489c833bd759ce4dd6ba5f9656fe_271_2.png)

```
<ria_controls:DomainDataSource x:Name="CardioData"
QueryName="GetExerciseLogEntries" AutoLoad="True"
DomainContext="{StaticResource ExerciseContext}"
</ria_controls:DomainDataSource>
<ria_controls:DomainDataSource x:Name="WeightTrainingData"
QueryName="GetExerciseLogEntries" AutoLoad="True"
DomainContext="{StaticResource ExerciseContext}" />
</ria_controls:DomainDataSource>
<ria_controls:DomainDataSource x:Name="ActivityData"
QueryName="GetExerciseLogEntries" AutoLoad="True"
DomainContext="{StaticResource ExerciseContext}" />
</ria_controls:DomainDataSource>
```

Code snippet ExerciseLog.xaml

这样做，您可以确保所有三个控件都绑定到同一个 ExerciseContext 实例。现在您只需为指定的查询方法配置所需参数并设置筛选，以便每个 DataGrid 仅显示指定锻炼类型的锻炼日志条目。配置 DomainDataSource 控件以使用自定义参数并不十分困难。该控件可以以 Parameter 或 ControlParameter 声明的形式支持自定义参数。每当用户从 GlobalCalendar 控件选择新日期时，条目日期参数都会更改。做出选择后，您应刷新所有 DataGrid 数据以反映所选日期。这非常适合使用 ControlParameter。您只需添加 QueryParameters 声明以及一个新的 ControlParameter，该参数将 GlobalCalendar 的 SelectedDate 属性分配给 GetExerciseLogEntries 方法的 entry_date 参数。ControlParameter 还包含一个 RefreshDataEvent 属性，用于告知 DomainDataSource 在指定控件事件触发时重新加载其数据；在此示例中，该事件是 GlobalCalendar 控件上的 SelectedDatesChanged 事件。以下是 ControlParameter 的 XAML 代码：

![](img/48bd489c833bd759ce4dd6ba5f9656fe_272_0.png)

```
<ria_controls:DomainDataSource x:Name="CardioData"
QueryName="GetExerciseLogEntries" AutoLoad="True"
DomainContext="{StaticResource ExerciseContext}" />
<ria_controls:DomainDataSource.QueryParameters>
<ria_controls:ControlParameter ParameterName="entry_date"
ControlName="Calendar" PropertyName="SelectedDate"
RefreshEventName="SelectedDatesChanged" />
</ria_controls:DomainDataSource.QueryParameters>
</ria_controls:DomainDataSource>
<ria_controls:DomainDataSource x:Name="WeightTrainingData"
QueryName="GetExerciseLogEntries" AutoLoad="True"
DomainContext="{StaticResource ExerciseContext}" />
<ria_controls:ControlParameter ParameterName="entry_date"
ControlName="Calendar" PropertyName="SelectedDate"
RefreshEventName="SelectedDatesChanged" />
</ria_controls:DomainDataSource.QueryParameters>
</ria_controls:DomainDataSource>
<ria_controls:DomainDataSource x:Name="ActivityData"
QueryName="GetExerciseLogEntries" AutoLoad="True"
DomainContext="{StaticResource ExerciseContext}" />
<ria_controls:ControlParameter ParameterName="entry_date"
```



```xml
ControlName="Calendar" PropertyName="SelectedDate"
RefreshEventName="SelectedDatesChanged" />
</ria_controls:DomainDataSource.QueryParameters>
</ria_controls:DomainDataSource>
```

## 代码片段 ExerciseLog.xaml

通常我会推迟讨论代码隐藏逻辑，直到该部分的相关内容被讲解。但是，我在此例中破例，因为我希望你完全理解如何在此特定场景下正确使 DomainDataSource 控件工作。虽然 DomainDataSource 控件允许你在 XAML 中指定通用 Parameter 对象，但你不能在此处对 user_id 参数这样做。user_id 仅可从静态 Globals 类中获取，并且由于它是静态的，你无法在 UserControl.Resources 部分声明其实例。不过，这倒不是什么大问题，因为你可以同样轻松地在代码隐藏中将参数添加到 QueryParameters 集合，如下所示：

![](img/48bd489c833bd759ce4dd6ba5f9656fe_273_0.png)

```csharp
public partial class ExerciseLog: Page
{
    private ExerciseContext context = new ExerciseContext();

    public ExerciseLog()
    {
        InitializeComponent();

        Loaded += (s, e) =>
        {
            // Extract a copy of the shared
            // DomainContext from the Page.Resources
            context = this.Resources["ExerciseContext"] as ExerciseContext;

            Parameter user_id = new Parameter();
            user_id.ParameterName = "user_id";
            user_id.Value = Globals.CurrentUserId;

            // Ensure that the user_id parameter is set for all
            // DomainDataSource controls before the query is executed
            CardioData.QueryParameters.Add(user_id);
            WeightTrainingData.QueryParameters.Add(user_id);
            ActivityData.QueryParameters.Add(user_id);
        };
    }
}
```

## 代码片段 ExerciseLog.xaml.cs

一旦你在构造函数中将新 Parameter 添加到集合，对 GetExerciseLogEntries 的调用将会成功，所有三个 DataGrid 控件都将被加载，尽管此时它们将包含完全相同的数据，只是列定义不同。当然，这就是 DomainDataSource 控件的筛选功能派上用场的地方。配置筛选功能就像将 FilterDescriptor 声明添加到 DomainDataSource 控件的 FilterDescriptorsCollection 中一样简单。在大多数情况下，你只需将 PropertyPath 属性设置为要筛选的属性，将 Value 属性设置为要比较的值，最后将 Operator 属性设置为可用的各种比较运算符之一。FilterDescriptor 支持多种比较运算符，包括 Contains、IsEqualTo 和 IsGreaterThanOrEqualTo。以下代码显示了每个 DomainDataSource 控件在运动日志页面上如何配置筛选：

![](img/48bd489c833bd759ce4dd6ba5f9656fe_274_0.png)

```xml
<ria_controls:DomainDataSource x:Name="CardioData"
    QueryName="GetExerciseLogEntries" AutoLoad="True"
    DomainContext="{StaticResource ExerciseContext}">
    <ria_controls:DomainDataSource.QueryParameters>
        <ria_controls:ControlParameter ParameterName="entry_date"
            ControlName="Calendar" PropertyName="SelectedDate"
            RefreshEventName="SelectedDatesChanged" />
    </ria_controls:DomainDataSource.QueryParameters>
    <ria_controls:DomainDataSource.FilterDescriptors>
        <ria_data:FilterDescriptorCollection>
            <ria_data:FilterDescriptor
                PropertyPath="Exercise.ExerciseType.type_name" Operator="IsEqualTo"
                Value="Cardio" />
        </ria_data:FilterDescriptorCollection>
    </ria_controls:DomainDataSource.FilterDescriptors>
</ria_controls:DomainDataSource>

<ria_controls:DomainDataSource x:Name="WeightTrainingData"
    QueryName="GetExerciseLogEntries" AutoLoad="True"
    DomainContext="{StaticResource ExerciseContext}">
    <ria_controls:DomainDataSource.QueryParameters>
        <ria_controls:ControlParameter ParameterName="entry_date"
            ControlName="Calendar" PropertyName="SelectedDate"
            RefreshEventName="SelectedDatesChanged" />
    </ria_controls:DomainDataSource.QueryParameters>
    <ria_controls:DomainDataSource.FilterDescriptors>
        <ria_data:FilterDescriptorCollection>
            <ria_data:FilterDescriptor
                PropertyPath="Exercise.ExerciseType.type_name" Operator="IsEqualTo"
                Value="Weight Training" />
        </ria_data:FilterDescriptorCollection>
    </ria_controls:DomainDataSource.FilterDescriptors>
</ria_controls:DomainDataSource>

<ria_controls:DomainDataSource x:Name="ActivityData"
    QueryName="GetExerciseLogEntries" AutoLoad="True"
    DomainContext="{StaticResource ExerciseContext}">
    <ria_controls:DomainDataSource.QueryParameters>
        <ria_controls:ControlParameter ParameterName="entry_date"
            ControlName="Calendar" PropertyName="SelectedDate"
            RefreshEventName="SelectedDatesChanged" />
    </ria_controls:DomainDataSource.QueryParameters>
    <ria_controls:DomainDataSource.FilterDescriptors>
        <ria_data:FilterDescriptorCollection>
            <ria_data:FilterDescriptor
                PropertyPath="Exercise.ExerciseType.type_name" Operator="IsEqualTo"
                Value="Activity" />
        </ria_data:FilterDescriptorCollection>
    </ria_controls:DomainDataSource.FilterDescriptors>
</ria_controls:DomainDataSource>
```

## 代码片段 ExerciseLog.xaml

如你所见，每个筛选器都设置为确保只有正确运动类型的条目会出现在 DataGrid 控件中。此解决方案的妙处在于，由于你在所有三个控件之间共享一个 DomainContext，因此在实现更新和删除功能后，你无需担心协调更新和删除操作。

用户界面的其余元素基本上与食物日志页面相同。DataGrid 控件仍将使用复选框列，以便用户在删除条目时可以选择多行。你在删除列的标题中仍然会有一个复选框控件，用于执行全选/取消全选逻辑。至于“删除选定条目”按钮控件，当你进入代码隐藏时，一切应该以相同的方式工作，唯一的例外是，你不再是在一个 DataGrid 中查找选定的项目，而是在调用 SubmitChanges 之前需要检查所有 DataGrid 控件。

一旦将所有必需的控件添加到用户界面，你就会看到图 6-2 所示的数据录入屏幕。

![](img/48bd489c833bd759ce4dd6ba5f9656fe_275_0.png)

## 数据库

数据库设计要求创建以下新表：
exercise_types, muscle_groups, exercises, exercises_muscle_groups，最后是 exercise_logs。
exercise_types 表应预填充可用的运动类型，如表 6-7 所示。

| ID | 类型名称 | 描述 |
|---|---|---|
| 1 | Cardio | 有氧运动 |
| 2 | Weight Training | 重量训练 |
| 3 | Activities | 其他活动 |

除了填充 exercise_types 表之外，你还需要提供受支持肌肉组的默认列表。你不会允许用户向此列表添加内容，因此应手动填充并保持不变。如你将在“业务逻辑”部分中看到，你甚至不会公开用于更新、插入或删除此表或 exercise_types 表的方法。这些表基本上用于存储运动类型和肌肉组的常量值。表 6-8 显示了 muscle_groups 表的创建方式。

| ID | 组名称 |
|---|---|
| 1 | Neck |
| 2 | Shoulders |
| 3 | Chest |
| 4 | Arms |
| 5 | Abs |
| 6 | Legs |
| 7 | Back |

最后，由于用户期望从现有运动列表中选择，你还需要填充 exercises 表。你只需向表中添加几百个运动，这就足够了。这引起你的注意了吗？别担心——我已经完成了这项工作，并已在本章提供的 MDF 文件的 exercises 表中包含了一些示例运动。我



还在 exercises_muscle_groups 表中添加了相应的条目，该表将各种重量训练练习与相应的肌肉群关联起来。

创建表后，还需要设置所有必需的关系，如图 6-3 所示。

## 数据访问

与食物日志页面的操作一样，你需要向项目中添加另一个 LINQ to SQL 类文件，以便为此页面创建所需的业务对象。要使其正常工作，应在 ASP.NET 项目的 Data 文件夹中添加一个新的 LINQ to SQL 类文件，并将其命名为 Exercises.dbml。创建文件后，还需要将所有新创建的练习表拖放到设计图面上，如图 6-4 所示。

![](img/48bd489c833bd759ce4dd6ba5f9656fe_277_0.png)

![](img/48bd489c833bd759ce4dd6ba5f9656fe_277_1.png)

最后，应保存并重新生成 ASP.NET 项目，以生成所需的数据访问实体类。

## 业务逻辑

此页面的业务逻辑将需要创建一个名为 ExerciseService 的新 DomainService。通常，你在迄今为止创建的域服务中都会公开所有可用实体，并为其提供完整的 CRUD 功能。然而，对于练习服务，有些表只需为客户端启用读取访问权限，其他操作应被禁用。例如，exercise_types 和 muscle_groups 表不应发生变化，用户不应被允许对这两个表中的任何一个执行创建、更新或删除操作。为了限制这些操作，你只需确保这些实体未选中“启用编辑”选项，如图 6-5 所示。

![](img/48bd489c833bd759ce4dd6ba5f9656fe_278_0.png)

### ExerciseService 类

让我们来看看 ExerciseService 的一些重要方法。当练习日志页面加载时，ExerciseTypes 和 MuscleGroups ComboBox 控件都需要加载默认练习类型和肌肉群的列表以供选择。ExerciseService 提供了 GetExerciseTypes 和 GetMuscleGroups 两个方法，如下面的代码所示，客户端将使用这些方法来填充各自的 ComboBox 控件：

![](img/48bd489c833bd759ce4dd6ba5f9656fe_278_1.png)

```
public IQueryable<ExerciseType> GetExerciseTypes()
{
    List<ExerciseType> exerciseTypes =
        this.DataContext.ExerciseTypes.ToList<ExerciseType>();
    exerciseTypes.Insert(0, new ExerciseType { id = -1,
        type_name = "Please select an exercise type" });
    return exerciseTypes.AsQueryable<ExerciseType>();
}

public IQueryable<MuscleGroup> GetMuscleGroups()
{
    List<MuscleGroup> muscleGroups =
        this.DataContext.MuscleGroups.ToList<MuscleGroup>();
    muscleGroups.Insert(0, new MuscleGroup { id = -1,
        group_name = "Please select a muscle group" });
    return muscleGroups.AsQueryable<MuscleGroup>();
}
```

> 请注意，在将集合返回给客户端之前，每个集合中都会插入一个额外的对象。该对象的 ID 始终小于零，以便与从数据库检索的实际项目区分开来。这样做的目的是在填充 ComboBox 控件后为用户提供一些指引。当用户面对一堆 ComboBox 控件时，并不总是清楚他们需要做什么；再加上数据绑定发生后，ComboBox 的行为是不自动提供默认选择，这很可能导致用户界面混乱。我一直喜欢使用这种技术，因为它似乎能简单地为用户提供指导，而且在数据绑定发生后，你只需将 SelectedIndex 属性设置为零，自定义消息就会显示出来。

当然，你现在需要在任何 SelectionChanged 事件处理程序中筛选此教学值，以确保不会在任何代码隐藏逻辑中实际尝试使用该值。由于练习类型和肌肉群的列表是静态的，不应由用户更改，因此在创建 ExerciseService 时你没有选择“启用编辑”选项。正因为如此，向导为这些实体生成的没有其他方法。

一旦用户从 ExerciseType 或 MuscleGroup ComboBox 控件中做出选择，他们就需要选择一个练习添加到练习日志中。由于你支持创建自定义练习，因此你需要为 Exercise 类型的所有 CRUD 操作提供方法。不过，你不能只检索数据库中的所有练习，而需要将此操作分解为两个单独的方法。你需要一个按练习类型检索练习的查询方法，以及一个按指定肌肉群检索练习的方法。

第一个方法 GetExercisesByType 执行基于 LINQ 的查询，以检索与指定练习类型关联的默认或自定义练习。下一个方法 GetExercisesByMuscleGroup 执行另一个 LINQ 查询，以检索同时匹配 exercise_types 表中的“Weight Training”练习类型和指定肌肉群的练习。为了执行查询，需要一个基于 LINQ 的联接语句，因为你需要查询 ExercisesMuscleGroups 联接表来查找与指定肌肉群关联的练习。以下是这两个练习检索方法的代码：

![](img/48bd489c833bd759ce4dd6ba5f9656fe_279_0.png)

```
public IQueryable<Exercise> GetExercisesByType(int user_id, int exercise_type)
{
    List<Exercise> exercises = (from c in this.DataContext.Exercises
                                where (c.user_id == 1 || c.user_id == user_id) &&
                                c.exercise_type == exercise_type
                                orderby c.exercise_name ascending
                                select c).ToList<Exercise>();

    exercises.Insert(0, new Exercise
    {
        id = -1,
        exercise_name = "Please select an exercise"
    });

    return exercises.AsQueryable<Exercise>();
}
```

```
public IQueryable<Exercise> GetExercisesByMuscleGroup(int user_id,
    int muscle_group)
{
    List<Exercise> exercises = (from c in this.DataContext.Exercises
        join d in this.DataContext.ExerciseMuscleGroups
        on c.Id equals d.Exercise_Id
        where (c.ExerciseType.Type_name ==
        "Weight Training" &&
        (c.user_id == 1 || c.user_id == user_id) &&
        d.muscle_group_id == muscle_group)
        orderby c.Exercise_name ascending
        select c).ToList<Exercise>();

    exercises.Insert(0, new Exercise
    {
        id = -1,
        exercise_name = "Please select an exercise"
    });

    return exercises.AsQueryable<Exercise>();
}
```

这两个方法都使用了前面描述的技术，即向检索到的实体集合中添加一条额外记录，以指示用户在绑定的 ComboBox 控件中进行选择。由于你还支持用户创建的自定义练习，因此你还需要包含以下插入、更新和删除方法：

![](img/48bd489c833bd759ce4dd6ba5f9656fe_280_0.png)

```
public void InsertExercise(Exercise exercise)
{
    this.DataContext.Exercises.InsertOnSubmit(exercise);
}

public void UpdateExercise(Exercise currentExercise)
{
    this.DataContext.Exercises.Attach(currentExercise,
    this.ChangeSet.GetOriginal(currentExercise));
}

public void DeleteExercise(Exercise exercise)
{
    this.DataContext.Exercises.Attach(exercise);
    this.DataContext.Exercises.DeleteOnSubmit(exercise);
}

public void InsertExerciseMuscleGroups(ExerciseMuscleGroup exerciseMuscleGroup)
{
    this.DataContext.ExerciseMuscleGroups.InsertOnSubmit(exerciseMuscleGroup);
}
```

此列表中包含 InsertExerciseMuscleGroups 方法，因为如果用户创建新的重量训练自定义练习，你需要在此表中添加一条额外记录，以将新创建的练习与指定的肌肉群关联起来。

### 检索练习日志条目

ExerciseService 类还负责为客户端提供练习日志条目的 CRUD 方法。在以下代码中，Insert、Update 和 Delete 操作使用默认实现。

![](img/48bd489c833bd759ce4dd6ba5f9656fe_281_0.png)

```
public void InsertExerciseLogEntry(ExerciseLogEntry exerciseLogEntry)
{
    this.DataContext.ExerciseLogEntries.InsertOnSubmit(exerciseLogEntry);
}

public void UpdateExerciseLogEntry(ExerciseLogEntry currentExerciseLogEntry)
{
    this.DataContext.ExerciseLogEntries.Attach(currentExerciseLogEntry,
    this.ChangeSet.GetOriginal(currentExerciseLogEntry));
}

public void DeleteExerciseLogEntry(ExerciseLogEntry exerciseLogEntry)
{
    this.DataContext.ExerciseLogEntries.Attach(exerciseLogEntry);
    this.DataContext.ExerciseLogEntries.DeleteOnSubmit(exerciseLogEntry);
}
```

代码片段 ExerciseService.cs

为了将练习日志条目正确筛选到相应的 DataGrid 控件中，你需要确保 ExerciseLogEntry 对象中返回了 Exercise 和 ExerciseType 属性。与之前的情况一样，你需要创建一个自定义的 DataLoadOptions 实例，指定需要返回的其他实体。以下代码显示了包含其他 DataLoadOptions 的 GetExerciseLogEntries 实现。

![](img/48bd489c833bd759ce4dd6ba5f9656fe_281_1.png)

```
public IQueryable<ExerciseLogEntry> GetExerciseLogEntries(DateTime entry_date,
int user_id)
{
    DataLoadOptions options = new DataLoadOptions();
    options.LoadWith<Exercise>(e => e.ExerciseType);
    options.LoadWith<ExerciseLogEntry>(e => e.Exercise);
    this.DataContext.LoadOptions = options;

    return this.DataContext.ExerciseLogEntries.Where(e => e.user_id == user_id &&
    e.entry_date.Date == entry_date.Date);
}
```

代码片段 ExerciseService.cs



别忘了，你还需要将 [Include] 特性添加到 ExerciseLogEntry 类的 Exercise 实体以及 Exercise 类的 ExerciseType 实体中，如下面的代码所示：

```csharp
[MetadataTypeAttribute(typeof(Exercise.ExerciseMetadata))]
public partial class Exercise
{
    internal sealed class ExerciseMetadata
    {
        // Metadata classes are not meant to be instantiated.
        private ExerciseMetadata()
        {
        }

        [Include]
        public ExerciseType ExerciseType;
    }
}

[MetadataTypeAttribute(typeof(ExerciseLogEntry.ExerciseLogEntryMetadata))]
public partial class ExerciseLogEntry
{
    internal sealed class ExerciseLogEntryMetadata
    {
        // Metadata classes are not meant to be instantiated.
        private ExerciseLogEntryMetadata()
        {
        }

        [Include]
        public Exercise Exercise;
    }
}
```

代码片段 ExerciseService.metadata.cs

此处需要处理的最后一块业务逻辑是，确保 GlobalCalendar 样式可以更新其日历天数，以反映有效的日志条目日期。在上一章中，你创建了一个自定义样式选择器，GlobalCalendar 使用它来为与有效日志日期关联的日期和没有条目的日期应用不同的样式。为运动或测量日志页面使用同一个类说不通，因此每个页面都需要自己的 CalendarDayButtonStyleSelector 实现。这意味着 ExerciseService 还需要一个服务操作，用于返回带有关联日志条目的日期。对于运动日志页面，你将创建一个名为 ValidExerciseLogDateSelector 的新类，并将其放在 Silverlight 项目的 Utility 文件夹中。它将拥有自己的有效日期集合，就像 ValidExerciseLogDateSelector 所做的那样，并将调用 ExerciseService 的 GetLogEntryDates，如下所示：

```csharp
[Invoke]
public List<DateTime> GetLogEntryDates(int user_id)
{
    List<DateTime> dates = new List<DateTime>();
    var entries = from c in this.DataContext.ExerciseLogEntries
                  where c.user_id == user_id
                  select c.entry_date;

    foreach (DateTime date in entries)
    {
        if (!dates.Contains(date.Date))
            dates.Add(date);
    }
    return dates;
}
```

## 用户界面代码隐藏

在业务逻辑完成后，再次将注意力转向用户界面代码隐藏实现。和往常一样，最好的起点是查看页面首次加载时会发生什么。首先，你需要确保用户可以创建新的运动日志条目。用户将先选择运动类型，然后选择具体运动。如果用户选择的是重量训练运动，则应使肌肉群的 ComboBox 可见，以便用户可以按所选肌肉群筛选运动。为了实现此功能，你需要使用 ExerciseContext 的 GetExerciseTypes 和 GetMuscleGroups 方法来填充运动类型和肌肉群，如下面的代码所示：

![](img/48bd489c833bd759ce4dd6ba5f9656fe_283_0.png)

```csharp
context = this.Resources["ExerciseContext"] as ExerciseContext;
context.Load<ExerciseTypes>(context.GetExerciseTypesQuery(),
    LoadBehavior.RefreshCurrent, (ExerciseTypesLoaded) =>
    {
        if (!ExerciseTypesLoaded.HasError)
        {
            ExerciseTypes.ItemsSource = ExerciseTypesLoaded.Entities;
            ExerciseTypes.SelectedIndex = 0;
        }
    }, null);

context.Load<MuscleGroup>(context.GetMuscleGroupsQuery(),
    LoadBehavior.RefreshCurrent, (MuscleGroupsLoaded) =>
    {
        if (!MuscleGroupsLoaded.HasError)
        {
            MuscleGroups.ItemsSource = MuscleGroupsLoaded.Entities;
            MuscleGroups.SelectedIndex = 0;
        }
    }, null);

Exercises.ItemsSource = context.Exercises;
```

请记住，你已经在 Page.Resources 部分中有一个可用的 ExerciseContext 实例。对于与 ExerciseService 进行的任何交互，都应继续使用该实例。

## 实现 ProgressBar 控件

我通常喜欢在执行任何可能耗时较长的操作时向用户显示 ProgressBar 控件，以免用户坐在那里不知道用户界面发生了什么。在食物日志页面中，你使用了 IsIndeterminate 属性设置为 true 的 ProgressBar。在本页面中，你也将使用同一种类型的 ProgressBar。在食物日志页面中，你需要在任何长时间操作之前和之后切换 ProgressBar 的 Visibility 属性，以便向用户显示状态。在本页面中，你将使用一种不同的技术来显示 ProgressBar。你将不再在各种加载操作调用中切换可见性，而是使用 Silverlight 支持的新元素到元素绑定。DomainContext 对象具有一个 IsLoading 属性，你可以将 ProgressBar 绑定到该属性。这样一来，每当 DomainContext 正在执行加载操作时，ProgressBar 就会自动显示，而无需你编写任何额外代码。下面是设置 ProgressBar 的 Visibility 属性与 DomainContext 的 IsLoading 属性之间绑定的代码：

```csharp
Binding binding = new Binding();
binding.Source = context;
binding.Path = new PropertyPath("IsLoading");
binding.Converter = new ProgressBarVisibilityConverter();
ProgressBar.SetBinding(ProgressBar.VisibilityProperty, binding);
```

![](img/48bd489c833bd759ce4dd6ba5f9656fe_284_0.png)

由于 Visibility 属性不能直接转换为 bool 类型属性，你需要使用另一个 IValueConverter 类来执行转换。在此情况下，你将向 Silverlight 项目的 Converters 文件夹中添加一个名为 ProgressBarVisibilityConverter 的新类，并添加清单 6-1 中所示的代码：

### 清单 6-1: ProgressBarVisibilityConverter.cs

```csharp
using System;
using System.Windows;
using System.Windows.Data;
namespace FitnessTrackerPlus.Converters
{
    public class ProgressBarVisibilityConverter: IValueConverter
    {
    #region IValueConverter Members
    public object Convert(object value, Type targetType, object parameter,
    System.Globalization.CultureInfo culture)
    {
        bool isLoading = (bool)value;
        return (isLoading == true ? Visibility.Visible : Visibility.Collapsed);
    }
    public object ConvertBack(object value, Type targetType,
    object parameter, System.Globalization.CultureInfo culture)
    {
        throw new NotImplementedException();
    }
    #endregion
    }
}
```

## 创建新的运动日志条目

在处理完所有这些事项后，你需要将注意力转向实际创建新的运动日志条目。一旦运动类型和肌肉群 ComboBox 控件被填充，你就需要编写一些代码来处理 SelectionChanged 事件，以便用合适的运动填充 Exercises ComboBox。对于运动类型 ComboBox，如果选中了重量训练类型，则需要使肌肉群 ComboBox 可见；否则，只需使用 GetExercisesByType 查询检索所选类型的运动列表，如下面的代码所示：

![](img/48bd489c833bd759ce4dd6ba5f9656fe_285_0.png)

```csharp
ExerciseTypes.SelectionChanged += (se, ev) =>
{
    ExerciseType selectedType = ExerciseTypes.SelectedItem as ExerciseType;
    if (selectedType.id > 0)
    {
        if (selectedType.type_name == "Weight Training")
        {
            MuscleGroups.Visibility = Visibility.Visible;
            Exercises.Visibility = Visibility.Collapsed;
        }
        else
        {
            context.Load<FitnessTrackerPlus.Web.Data.Exercise>(
                context.GetExercisesByTypeQuery(Globals.CurrentUser.Id, selectedType.id),
                LoadBehavior.RefreshCurrent, (ExercisesLoaded) =>
                {
                    if (!ExercisesLoaded.HasError)
                        Exercises.Visibility = Visibility.Visible;
                }, null);
        }
        MuscleGroups.Visibility = Visibility.Collapsed;
    }
    else
    {
        MuscleGroups.Visibility = Visibility.Collapsed;
        Exercises.Visibility = Visibility.Collapsed;
    }
};
```

代码片段 ExerciseLog.xaml.cs

同样的基本技术也适用于肌肉群 ComboBox，唯一的区别是应改用 GetExercisesByMuscleGroup 查询：

```csharp
MuscleGroups.SelectionChanged += (se, ev) =>
{
    MuscleGroup selectedGroup = MuscleGroups.SelectedItem as MuscleGroup;

    if (selectedGroup.Id > 0)
    {
        context.Load<FitnessTrackerPlus.Web.Data.Exercise>(
            context.GetExercisesByMuscleGroupQuery(Globals.CurrentUser.Id, selectedGroup.Id),
            LoadBehavior.RefreshCurrent, (ExercisesLoaded) =>
            {
                if (!ExercisesLoaded.HasError)
                    Exercises.Visibility = Visibility.Visible;
            }, null);
    }
    else
        Exercises.Visibility = Visibility.Collapsed;
};
```

代码片段 ExerciseLog.xaml.cs

> 请注意，在这两种情况下，你都应将 LoadBehavior 设置为 RefreshCurrent。需要执行此操作，以确保在重新填充之前清除运动列表中的现有值。如果不设置此选项，运动列表将根据运动类型或肌肉群的选择继续增长。例如，如果用户选择有氧运动，Exercises ComboBox 控件将填充有氧运动类型的运动。由于 Load 调用的 LoadBehavior 默认设置为 KeepCurrent，如果用户随后选择活动运动类型，活动列表将被追加到运动列表中，现在 Exercises ComboBox 将同时显示两种运动类型的运动，这不是你在这里想要的结果。





现在用户应该能够选择一项运动并将其添加到日志中。要实现此功能，你需要以下几样东西：

- 一个实际用于创建新运动日志条目的方法。创建新运动日志条目的方法名为 CreateExerciseLogEntry，且仅接受一个 Exercise 对象作为其参数。
- 一个用于 Exercises ComboBox 的 SelectionChanged 事件处理程序，用于将所选运动传递给该方法。

```
private void CreateExerciseLogEntry(FitnessTrackerPlus.Web.Data.Exercise
exercise)
{
    ExerciseLogEntry entry = new ExerciseLogEntry();

    // Setup new exercise log entry with selected date, exercise
    // and current user
    entry.exercise_id = exercise.id;
    entry.entry_date = Globals.SelectedDate;
    entry.user_id = Globals.CurrentUser.id;

    context.ExerciseLogEntries.Add(entry);
    context.SubmitChanges((ChangesSubmitted) =>
    {
        if (!(ChangesSubmitted.HasError))
        {
            if (exercise.ExerciseType.type_name == "*Cardio*")
                CardioData.Load();
            else if (exercise.ExerciseType.type_name ==
                "Weight Training")
                WeightTrainingData.Load();
            else
                ActivityData.Load();
        }
    }), null);
}
```

代码片段 ExerciseLog.xaml.cs

该方法并无太多内容，只需确保 exercise_id、entry_date 和 user_id 参数设置正确即可。然后，只需将新条目添加到 ExerciseContext 上的 ExerciseLogEntries EntityList 中。SubmitChanges 调用完成后，你需要查看所加载的运动类型，以便不必刷新所有三个 DomainDataSource 对象，而只需刷新包含新条目的那个对象。有了这个方法后，你只需处理 Exercises ComboBox 的 SelectionChanged 事件，并传入所选运动，如所示。

```
Exercises.SelectionChanged += (se, ev) =>
{
    FitnessTrackerPlus.Web.Data.Exercise selectedExercise =
    Exercises.SelectedItem as FitnessTrackerPlus.Web.Data.Exercise;

    if ( selectedExercise.id > 0 )
        CreateExerciseLogEntry(selectedExercise);
});
```

这就解决了使用默认运动之一创建运动日志条目的问题——那么自定义运动呢？

## 支持自定义运动

为了让用户能够创建自定义运动，你需要向 Silverlight 项目的 Exercise 文件夹中添加一个名为 CustomExercise 的新 UserControl。创建控件后，你需要添加一个 DataForm 和一些自定义的 DataField 模板。清单 6-2 显示了 CustomExercise 控件的 XAML：

![](img/48bd489c833bd759ce4dd6ba5f9656fe_288_0.png)

## 清单 6-2：CustomExercise.xaml

```
<UserControl x:Class="FitnessTrackerPlus.Views.Exercise_CustomExercise"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    xmlns:data="clr-namespace:System.Windows.Controls;
        assembly=System.Windows.Controls.Data.DataForm.Toolkit">
    <UserControl.Resources>
        <Style x:Key="CustomExerciseFormStyle"
            TargetType="data:DataForm">
            <Setter Property="AutoGenerateFields" Value="True" />
            <Setter Property="AutoGenerateField" Value="False" />
            <Setter Property="Header" Value="" />
            <Setter Property="AutoGenerateField" Value="#FF000000" />
        </Style>
        <Style x:Key="LargeTextBoxStyle" TargetType="TextBox">
            <Setter Property="FontSize" Value="10" />
            <Setter Property="TextAlignment" Value="Center" />
            <Setter Property="Width" Value="200" />
        </Style>
    </UserControl.Resources>
    <data:DataForm x:Name="CustomExerciseForm"
        Style="{StaticResource CustomExerciseFormStyle}">
        <data:DataForm.EditTemplate>
            <DataTemplate>
                <StackPanel>
                    <data:DataField DataField="Binding Path=exercise_name,
                        Mode=TwoWay" Style="{StaticResource LargeTextBoxStyle}" />
                    </data:DataField>
                    <data:DataField>
                        <ComboBox x:Name="ExerciseTypes"
                            DisplayMemberPath="type_name" />
                        </data:DataField>
                </StackPanel>
            </DataTemplate>
        </data:DataForm.EditTemplate>
    </data:DataForm>
</UserControl>
```

## 清单 6-2（续）

```
<data:DataField>
    <ComboBox x:Name="MuscleGroups"
    DisplayMemberPath="group_name" />
    </data:DataField>
    <StackPanel>
    </DataTemplate>
    </data:DataForm.EditTemplate>
    </data:DataForm>
    </UserControl>
```

当用户创建新的自定义运动时，你需要确保他们将其与一个可用的运动类型关联。另外，如果他们正在创建重量训练运动，则应建立肌肉群关联。为了确保用户不仅为运动提供名称，还为运动类型做出有效选择，你应该向 ExerciseService 的元数据文件中添加几条新的验证规则，如以下代码所示：

![](img/48bd489c833bd759ce4dd6ba5f9656fe_289_0.png)

```
[MetadataTypeAttribute(typeof(Exercise.ExerciseMetadata))]
public partial class Exercise
{
    internal sealed class ExerciseMetadata
    {
        // Metadata classes are not meant to be instantiated.
        private ExerciseMetadata()
        {
        }
    }

    [Required]
    [Display(Name = "Exercise Name:")]
    public string exercise_name;

    [Required]
    [Range(1,3, ErrorMessage = "You must select an exercise type:")]
    public int Exercise_type;

    public EntitySet<ExerciseLogEntry> ExerciseLogEntries;
    public EntitySet<ExerciseMuscleGroup> ExerciseMuscleGroups;

    [Include]
    public ExerciseType ExerciseType;

    public int id;

    [Required]
    public int user_id;
}
```

当自定义运动控件首次加载时，你需要将 DataForm 的 CurrentItem 属性设置为一个新的 Exercise 对象。你还应隐藏任何命令按钮，因为此表单仅用于创建新运动。

```
CustomExerciseForm.CommandButtonsVisibility =
DataFormCommandButtonsVisibility.New |
DataFormCommandButtonsVisibility.Cancel;
CustomExerciseForm.CurrentItem = new FitnessTrackerPlus.Web.Data.Exercise {
    user_id = Globals.CurrentUser.id };
```

## 代码片段 CustomExercise.xaml.cs

在 DataForm 声明中，你并未将运动类型或肌肉群列表绑定到 Exercise 对象的任何属性。这部分是因为 Exercise 对象并没有真正能够映射到所有可用运动类型和肌肉群列表的内容。不过，你仍然需要找到一种方法来填充这些列表。为了实现这一目标，你需要手动将这些控件绑定到相应的集合。但是，如果你尝试直接访问它们，会发现它们在 IntelliSense 窗口中不可用。访问这些控件或任何在自定义 DataField 模板中声明的控件的诀窍是，挂钩 DataForm 的 ContentLoaded 事件并使用 FindNameInContainer 方法。只要在 ContentLoaded 事件处理程序中调用 FindNameInContainer，你就可以毫无问题地获取这些控件实例的句柄。拿到句柄后，你可以使用 ExerciseContext 来实际填充 ComboBox 控件，如以下代码所示：

```
private void CustomExerciseForm_ContentLoaded(object sender,
    DataFormContentLoadEventArgs e)
{
    ComboBox exerciseTypes =
    CustomExerciseForm.FindNameInContainer("ExerciseTypes") as ComboBox;
    ComboBox muscleGroups =
    CustomExerciseForm.FindNameInContainer("MuscleGroups") as ComboBox;

    context.Load<ExerciseType>(context.GetExerciseTypesQuery(),
    LoadBehavior.RefreshCurrent, (ExerciseTypesLoaded) =>
    {
        if (!ExerciseTypesLoaded.HasError)
        {
            exerciseTypes.ItemsSource = ExerciseTypesLoaded.Entities;
            exerciseTypes.SelectedIndex = 0;
        }
    }, null);

    context.Load<MuscleGroup>(context.GetMuscleGroupsQuery(),
    LoadBehavior.RefreshCurrent, (MuscleGroupsLoaded) =>
    {
        if (!MuscleGroupsLoaded.HasError)
        {
            muscleGroups.ItemsSource = MuscleGroupsLoaded.Entities;
            muscleGroups.SelectedIndex = 0;
        }
    });
}
```





```csharp
}), null);
exerciseTypes.SelectionChanged += (sender, e) =>
{
    ExerciseType selected = exerciseTypes.SelectedItem as
ExerciseType;
if (selected != null)
{
    if (selected.id > 0)
    {
        if (selected.type_name == "Weight Training")
            muscleGroups.Visibility = Visibility.Visible;
        else
            muscleGroups.Visibility = Visibility.Collapsed;
    }
    else
        muscleGroups.Visibility = Visibility.Collapsed;
    // The exercise_type field is required so you must
    // set this in order to pass validation
    if (selected.id > 0)
        (CustomExerciseForm.CurrentItem as
FitnessTrackerPlus.Web.Data.Exercise).exercise_type =
        selected.id;
});
})
muscleGroups.SelectionChanged += (sender, e) => ( selectedGroup =
muscleGroups.SelectedItem as MuscleGroup; );
}
```

### 代码片段 CustomExercise.xaml.cs

用户输入完自定义锻炼详细信息后，您需要在数据库中实际创建该锻炼，并且与您为自定义食物提供支持时所做的一样，应向承载控件触发一个事件，以便也可以使用新的自定义食物创建一个新的锻炼日志条目。同样，为了创建新的自定义食物，您应按所示处理 DataForm 的 EditEnded 事件：

```csharp
public delegate void CustomFoodCreatedEventHandler(object sender,
CustomExerciseCreatedEventArgs e);
public event CustomFoodCreatedEventHandler CustomExerciseCreated;
public event EventHandler CustomExerciseCanceled;
CustomExerciseForm.EditEnded += new
EventHandler<DataFormEditEndedEventArgs>(CustomExerciseForm_EditEnded);
private void CustomExerciseForm_EditEnded(object sender,
DataFormEditEndedEventArgs e)
{
    if (e.EditAction == DataFormEditAction.Cancel &&
    CustomExerciseCanceled != null)
    CustomExerciseCanceled(this, null);
    else
    {
    if (CustomExerciseForm.ValidateItem())
    {
    // If validation succeeds then add
    // the exercise to the database
    context.Exercises.Add(CustomExerciseForm.CurrentItem as
    FitnessTrackerPlus.Web.Data.Exercise);
    context.SubmitChanges((ExerciseSubmitted) =>
    {
    if (!ExerciseSubmitted.HasError)
    {
    // If the exercise was a weight training exercise we
    // need to add an entry to the
    // exercises_muscle_groups table
    FitnessTrackerPlus.Web.Data.customExercise customExercise =
    CustomExerciseForm.CurrentItem as FitnessTrackerPlus.Web.Data.Exercise;
    if (customExercise.ExerciseType.type_name ==
    "Weight Training")
    {
    ExerciseMuscleGroup exerciseMuscleGroup = new
    ExerciseMuscleGroup { muscle_group_id = selectedGroup.id, exercise_id =
    customExercise.id };
    context.ExerciseMuscleGroups.Add(
    exerciseMuscleGroup);
    context.SubmitChanges(
    if (!ExerciseMuscleGroupSubmitted.HasError)
    {
    if (CustomExerciseCreated !=
    null)
    CustomExerciseCreated(this,
    new CustomExerciseCreatedEventArgs(customExercise));
    }, null);
    else
    {
    if (CustomExerciseCreated != null )
    CustomExerciseCreated(this, new
    CustomExerciseCreatedEventArgs(customExercise));
    }
    }
    }
    }
    }
}
}
        }, null));
    }

public class CustomExerciseCreatedEventArgs
{
    private FitnessTrackerPlus.Web.Data.Exercise custom_exercise = null;

    public CustomExerciseCreatedEventArgs() { }

    public CustomExerciseCreatedEventArgs(FitnessTrackerPlus.Web.Data.Exercise custom_exercise)
    {
        this.custom_exercise = custom_exercise;
    }

    public FitnessTrackerPlus.Web.Data.Exercise CreatedExercise
    {
        get
        {
            return custom_exercise;
        }
    }
}
```

### 代码片段 CustomExercise.xaml.cs

要在 ExerciseLog 页面中使用 CustomExercise 控件，必须为自定义锻炼按钮的 Click 事件添加事件处理程序。在此事件处理程序中，您只需创建一个 CustomExercise 控件的新实例，并在新的模态 ChildWindow 中显示它。

```csharp
CustomExercise.Click += new RoutedEventHandler(CustomExercise_Click);

private void CustomExercise_Click(object sender, RoutedEventArgs e)
{
    // Show a modal dialog with the create custom exercise form
    ChildWindow modalWindow = new ChildWindow();
    CustomExercise customExercise = new CustomExercise();
    customExercise.CustomExerciseCanceled += (s, ev) => { modalWindow.Close(); };
    customExercise.CustomExerciseCreated += (s, ev) =>
    {
        CreateExerciseLogEntry(ev.CreatedExercise);
        modalWindow.Close();
    };

    customExercise.DataContext = new FitnessTrackerPlus.Web.Data.Exercise();

    modalWindow.Title = "Add Custom Exercise";
    modalWindow.Content = customExercise;
    modalWindow.Show();
}
```

### 代码片段 ExerciseLog.xaml.cs

![](img/48bd489c833bd759ce4dd6ba5f9656fe_293_0.png)

## 更新和删除锻炼日志条目

完成该代码后，用户现在可以使用默认锻炼之一或创建自己的自定义锻炼来创建新的锻炼日志条目。接下来是为他们提供更新和删除这些条目的功能。由于用户在创建给定锻炼条目之前无法更改其详细信息，您需要确保更新条目详细信息既简单又轻松。在大多数情况下，DataGrid 列的 CellEditingTemplate 设置为 TextBox 控件，用户可以使用它输入卡路里、距离、次数、重量等数值。但是，有一列您应该仔细查看。有氧运动和活动日志中的 duration 列旨在供用户输入执行锻炼的总时间。理想情况下，应该有一种类似于 ASP.NET 解决方案中 Ajax ControlToolkit 提供的掩码文本框控件可供使用。虽然此版本的 Silverlight 中没有此类控件，但您可以选择使用新的 TimePicker 控件。TimePicker 控件仅适用于 DateTime 类型，因此尽管您对于 duration 列真正关心的只是小时、分钟和秒，但您仍然需要在数据库中为 duration 字段使用完整的 DateTime 列。要开始使用 TimePicker 控件，您首先需要在页面顶部添加以下命名空间声明：

```xml
xmlns:toolkit="clr-namespace:System.Windows.Controls;assembly=System.Windows.Controls.Input.Toolkit"
```

声明命名空间后，您可以轻松地将 TimePicker 添加到 duration 列的 CellEditingTemplate 中：

```xml
<data:DataGridTemplateColumn.CellEditingTemplate>
<DataTemplate>
<toolkit:TimePicker x:Name="Duration"
SelectedTime="Binding Path=duration, Mode=TwoWay" />
</DataTemplate>
</data:DataGridTemplateColumn.CellEditingTemplate>
```

因为您希望 TimePicker 以“HH:mm:ss”等格式显示时间，因此需要进行一些额外工作。控件的默认行为不太适合您想要完成的任务。现在，由于控件嵌入在 DataTemplate 中，您无法简单地访问控件并添加所需的自定义设置，因此需要在 DataGrid 上挂钩 PreparingCellForEdit 事件，该事件会在 DataTemplate 切换到 CellEditingTemplate 后立即触发。在此事件处理程序中，您可以轻松访问 TimePicker 控件并进行必要的修改。以下代码显示了 PreparingCellForEdit 事件处理程序以及使 TimePicker 对帮助用户输入 duration 值有用所需的修改：

```csharp
private void ExerciseLogGrid_PreparingCellForEdit(object sender,
DataGridPreparingCellForEditEventArgs e)
{
DataGrid grid = sender as DataGrid;
ExerciseLogEntry entry = e.Row.DataContext as ExerciseLogEntry;
TimePicker duration =
    grid.Columns[e.Column.DisplayIndex].GetCellContent(e.Row) as TimePicker;

if (duration != null)
{
    duration.Minimum = new DateTime(DateTime.Now.Year,
        DateTime.Now.Month,
        DateTime.Now.Day, 0, 0, 0);
    duration.Maximum = new DateTime(DateTime.Now.Year, DateTime.Now.Month,
        DateTime.Now.Day, 23, 59, 59);
    duration.PopupSecondsInterval = 1;
    duration.PopupMinutesInterval = 1;
    duration.Format = new CustomTimeFormat("HH:mm:ss");

    // As entries are created they will default to a duration of null,
    // initialize the TimePicker to 00:00:00
    if (entry.duration == null)
        entry.duration = new DateTime(DateTime.Now.Year, DateTime.Now.Month,
            DateTime.Now.Day, 0, 0, 0);

    // Adjust the column width to fit the TimePicker control
    grid.Columns[e.Column.DisplayIndex].Width =
        new DataGridLength(duration.ActualWidth);
}
```

### 代码片段 ExerciseLog.xaml.cs

如您所见，您希望用户能够在 24 小时范围内设置值，因此需要将 Format 属性设置为 CustomTimeFormat “HH:mm:ss”。您还希望确保用户可以以一秒为步长递增秒和分钟字段，因此 PopupSecondsInterval 和 PopupMinutesInterval 都设置为 1。用于 Minimum 和 Maximum 值的自定义 DateTime 对象基本上允许用户为时间选择任何有效的 24 小时范围。最后，因为当 DataGrid 不处于编辑模式时，TimePicker 控件占用的空间将比用于显示 duration 属性的 TextBlock 更大，因此您在实际显示之前将列宽增加到 TimePicker 控件的大小。这防止用户不得不手动调整列大小才能查看完整的 TimePicker 控件。一旦用户使用控件实际进行选择并且行编辑完成，您仍然面临一个问题：TimePicker 将显示 DateTime 数据类型。这意味着，尽管 TimePicker 允许用户以“HH:mm:ss”自定义格式选择 duration，但显示 duration 属性的 TextBlock 将显示完整的 DateTime 值。由于未使用实际日期，用户将看到完整的 DateTime 字符串和一个无效日期。当然，您不希望用户在这里看到任何日期，只希望看到自定义时间格式。幸运的是，这个小问题可以通过在 DataGrid 列的数据绑定字符串中使用新的 StringFormat 属性轻松解决。





一旦单元格编辑模板处理完毕，添加代码将更改实际保存到数据库就很简单。再次，你正在为每个DataGrid挂钩RowEditEnded事件，并使用ExerciseContext调用SubmitChanges。

![](img/48bd489c833bd759ce4dd6ba5f9656fe_296_0.png)

```
CardioLogRow.RowEditEnded += new
EventHandler<DataGridRowEditEndedEventArgs>(ExerciseLog_RowEditEnded);
ActivityLogRow.RowEditEnded += new
EventHandler<DataGridRowEditEndedEventArgs>(ExerciseLog_RowEditEnded);
WeightTrainingLog.RowEditEnded += new
EventHandler<DataGridRowEditEndedEventArgs>(ExerciseLog_RowEditEnded);
private void ExerciseLog_RowEditEnded(object sender,
DataGridRowEditEndedEventArgs e)
{
    // Submit any exercise log changes and refresh the DataGrid
    if (context.HasChanges)
    context.SubmitChanges();
}
```

这就完成了每个DataGrid控件的创建、读取和更新场景的实现。剩下的唯一事情就是理清删除操作和CheckBox选择/取消选择逻辑的细节。

## 使用VisualTreeHelper

使用食物日志页面时，你只需要关心一个DataGrid控件。这使得CheckBox标题列的逻辑相当简单。你可以安全地遍历DomainContext加载的所有食物日志条目。由于运动日志页面上的每个DataGrid控件都根据关联的运动类型过滤条目，因此你不能仅仅遍历所有已加载的运动日志条目来确定要切换哪些CheckBox控件。

一个解决方案可能是遍历所有已加载的运动日志条目，并根据运动类型创建一个大的switch语句，以确定哪个DataGrid包含被单击的标题CheckBox。更好的方法是找到一种方式，专门遍历实际承载被单击的列标题CheckBox的DataGrid上的ItemsSource集合。不幸的是，粗略查看列标题CheckBox控件的Parent属性并未显示DataGrid控件。那么，如何找出实际承载该控件的DataGrid呢？答案在于使用Silverlight中用于向上遍历控件可视化树的方法。你可以使用VisualTreeHelper.GetParent方法，将标题CheckBox作为参数传递，并遍历父控件树，直到最终到达承载该控件的DataGrid。然而，与其对该方法进行大量嵌套调用，不如在上一章中创建的DataGridHelper类中添加一个新方法，并让该方法使用提供的CheckBox列标题控件返回父DataGrid，如下面的代码所示。

```
public static DataGrid GetParentGrid(CheckBox CheckBox)
{
    Grid innerGrid = VisualTreeHelper.GetParent(checkBox) as Grid;
    DataGridColumnHeader header = VisualTreeHelper.GetParent(innerGrid)
        as DataGridColumnHeader;
    DataGridColumnHeadersPresenter presenter = VisualTreeHelper.GetParent(header)
        as DataGridColumnHeadersPresenter;
    Grid outerGrid = VisualTreeHelper.GetParent(presenter) as Grid;
    Border innerBorder = VisualTreeHelper.GetParent(outerGrid) as Border;
    Grid borderGrid = VisualTreeHelper.GetParent(innerBorder) as Grid;
    return VisualTreeHelper.GetParent(borderGrid) as DataGrid;
}
```

代码片段 DataGridHelper.cs

一旦你获得了承载CheckBox的父DataGrid，行级CheckBox控件的操作就变得简单了。现在你可以只需遍历ItemsSource属性中包含的所有运动日志条目，并切换最后一个DataGrid列中的CheckBox控件，以匹配CheckBox标题。在下面的代码中，CheckAll_Checked方法被添加到ExerciseLog页面的代码隐藏中。首先，使用刚刚实现的GetParentGrid方法来访问承载触发此事件的CheckBox的DataGrid控件。从那里，代码通过遍历ItemsSource属性来循环DataGrid的所有行。最后，根据触发事件的CheckBox控件的IsChecked状态来切换IsChecked状态。

![](img/48bd489c833bd759ce4dd6ba5f9656fe_297_1.png)

```
private void CheckAll_Checked(object sender, RoutedEventArgs e)
{
    DataGrid grid = DataGridHelper.GetParentGrid(sender as CheckBox);
    foreach (ExerciseLogEntry entry in grid.ItemsSource)
    {
        grid.SelectedItem = entry;
        CheckBox selectItem = grid.Columns[grid.Columns.Count -
            1].GetCellContent(grid.SelectedItem) as CheckBox;
        if (selectItem != null)
            selectItem.IsChecked = (sender as CheckBox).IsChecked;
    }
}
```

代码片段 ExerciseLog.xaml.cs

## 删除运动日志条目

既然全选/取消全选逻辑已完成，现在是时候将注意力转向删除所选运动日志条目的实际代码了。要实现这一点，你需要为删除按钮控件添加Click事件处理程序。由于有三个独立的DataGrid控件需要处理，处理删除代码的一种方法是编写代码遍历所有DataGrid行以确定哪些行被选中，然后相应地删除记录。当然，如果你采用这种方式，需要为所有三个DataGrid控件重复相同的代码。更好的解决方案是利用ExerciseContext对象，遍历所有已加载的ExerciseLogEntry对象，而不论它们绑定到哪个DataGrid控件。在下面的代码中，每个ExerciseLogEntry对象根据运动类型确定要使用哪个DataGrid控件。然后，通过在行中最后一个可用列上使用GetCellContent方法来提取每行的特定CheckBox控件。从那里，你可以确定CheckBox是否已被用户选中，并从数据库中删除该条目。

![](img/48bd489c833bd759ce4dd6ba5f9656fe_298_0.png)

```csharp
private void DeleteSelected_Click(object sender, RoutedEventArgs e)
{
    List<ExerciseLogEntry> entries = new List<ExerciseLogEntry>();
    // First check the cardio grid, then weight training and activities
    foreach (ExerciseLogEntry entry in context.ExerciseLogEntries)
    {
        CheckBox selectItem = null;
        if (entry.Exercise.ExerciseType.type_name == "Cardio")
        {
            CardioLogGrid.SelectedItem = entry;
            selectItem =
            CardioLogGrid.Columns[CardioLogGrid.Columns.Count -
            1].GetCellContent(CardioLogGrid.SelectedItem) as CheckBox;
        }
        else if (entry.Exercise.ExerciseType.type_name == "Weight Training")
        {
            WeightTrainingLogGrid.SelectedItem = entry;
            selectItem =
            WeightTrainingLogGrid.Columns[WeightTrainingLogGrid.Columns.Count -
            1].GetCellContent(WeightTrainingLogGrid.SelectedItem) as CheckBox;
        }
        else
        {
            ActivityLogGrid.SelectedItem = entry;
            selectItem = ActivityLogGrid.Columns[ActivityLogGrid.Columns.Count -
            1].GetCellContent(ActivityLogGrid.SelectedItem) as CheckBox;
        }
        if (selectItem != null)
        if (selectItem.IsChecked == true)
        entries.Add(entry);
    }
    foreach (ExerciseLogEntry entry in entries)
    context.ExerciseLogEntries.Remove(entry);
    context.SubmitChanges((EntriesRemoved) =>
    { ProgressBar.Visibility = Visibility.Collapsed; }, null);
}
```

在前面的代码中，实际删除操作是通过从ExerciseContext对象的ExerciseLogEntries EntityList对象中简单地移除所选条目来完成的。

## 访问之前的条目

需要注意的代码隐藏的最后一个方面是GlobalCalendar。之前，你已经了解如何使GlobalCalendar作为每个DomainDataSource控件的ControlParameter工作。这意味着当用户在日历上选择各种日期时，DomainDataSource控件将自动刷新并加载与所选日期关联的运动日志条目。然而，你仍需要确保在此事件期间也更新Globals.SelectedDate，以便如果用户切换到食物或测量日志页面，显示这些页面时将加载正确的条目。此逻辑与上一章相同——只需为GlobalCalendar控件的SelectedDatesChanged事件添加一个事件处理程序，并将Globals.SelectedDate属性设置为所选日期。

![](img/48bd489c833bd759ce4dd6ba5f9656fe_299_0.png)

```
Calendar.SelectedDatesChanged += (se, ev) =>
{
    if (Calendar.SelectedDate.HasValue)
        Globals.SelectedDate = Calendar.SelectedDate.Value;
};
```

代码片段 ExerciseLog.xaml.cs

## 总结

我们又走到了另一章的结束。你现在已经完成了三分之二的数据录入工作，形式是功能齐全的食物和运动日志页面。用户可以从默认食物和运动中选择，甚至可以创建自己的自定义条目。你还了解了如何使用DomainDataSource、TimePicker、GlobalCalendar和DataForm等几个新的强大控件。你还接触到了几个控件事件，当实现这些事件时，可以让你访问在DataTemplate声明中定义且通常难以访问的控件。本章提出了一种显示ProgressBar控件的替代方法，并应该为你提供创造性地利用Silverlight新元素到元素绑定功能的基础。知道你现在可以将控件的Visibility等属性绑定到来自其控件的值，可以实现一些强大的用户界面增强。也许最重要的是，通过创建级联ComboBox控件，你为用户提供了在运动日志条目中执行数据录入的最有效方式。

现在是时候进入数据录入拼图的最后一块——测量日志页面了。通过创建此页面，你将使用户能够记录各种测量值以及自己的图像，以便他们可以轻松查看是否正在实现预期结果。下一章不仅涵盖更多Silverlight数据录入技术，还涵盖如何为用户提供从Silverlight客户端上传和存储图像的能力。





## 我是否足够努力？

## 创建测量日志页面

在本章中，你将开发应用程序的第三个也是最后一个主要数据录入屏幕。测量日志页面是应用程序的一个重要方面，因为它将使用户能够跟踪其整体测量数据。通过长期跟踪测量数据，用户将能够看到他们在饮食和锻炼计划中投入的所有辛勤工作是否终于得到了回报。

在前几章中，你学习了如何使用 Silverlight 和 Silverlight 工具包中的强大新控件，例如 DataGrid、GlobalCalendar、AutoCompleteBox 和 DataForm。通过组合所有控件，你能够为快速简便的数据录入提供丰富的用户界面。就像你在前两章中所做的那样，你将为用户提供一种快速简便的方式来执行所需的数据录入任务，在此例中即记录当前测量数据。你还将为用户提供创建并轻松跟踪其自定义测量数据的功能。除了这些功能，你还将提供一种方式让用户上传自己的图片，以便在任何一天他们都能轻松获得所跟踪测量数据的可视化表示。你很快就会发现，尽管你实际上只在数据录入屏幕上添加了一个新的用户界面方面，但你仍然有一些重要的设计问题需要解决，例如上传图片存储在哪里，以及应支持哪些图片类型和尺寸。本章的主要目的是为你提供一个基于 Silverlight 的图片上传解决方案，你可以在自己的 Silverlight 应用程序中使用它，因为你无疑会遇到许多此处将要处理的相同设计问题。

### 问题

FitnessTrackerPlus 的用户现在可以访问该网站并轻松每天跟踪食物和锻炼情况。然而，与生活中的许多事情一样，如果你没有设定目标和衡量目标进度的好方法，那么你实际上只是拥有一堆没有既定目的的相关事件和行为。推测，用户注册此网站是因为他们心中有特定的健身目标，例如减掉十磅或增加几英寸的手臂尺寸。他们甚至可能想要跟踪与健康相关目标的进度，例如降低血压或降低总体脂肪率。

跟踪食物和锻炼只是确保实现这些目标的一个方面。健身计划的下一个重要方面是衡量朝着这些目标取得的进度。正因如此，网站用户将期望第三个数据录入屏幕来跟踪各种测量数据，以便用户可以轻松查看他们朝着目标取得的进度。与用户输入食物和锻炼的方式类似，他们将期望从适用于网站所有用户的一些标准测量数据中进行选择。当然，用户也将期望跟踪自定义测量数据。

此页面需要解决的最终问题是，尽管基于文本的测量数据很有用，可以为用户提供一种衡量进度的好方法，但没有什么比照片更有说服力的了。也许没有比将健身计划开始时的照片与最近上传的照片进行对比更好的方式，让用户看到自己是否在取得进步。测量日志页面需要为用户提供一种上传自己照片并将这些图片与日志中特定日期关联的方式。这样一来，只需单击 GlobalCalendar 控件一次，他们就能轻松看到在继续使用网站过程中发生的身体变化。

### 设计

要开始此页面的设计过程，我将再次使用前两章中介绍的用户故事设计工具。

### 用户故事

问题陈述包含此页面的几个明确定义的需求，但为了确保没有遗漏任何内容，让我们来看一个用户故事，模拟典型用户到达此页面记录当前测量数据时可能想要完成的事情。

### 用户故事 记录用户测量数据

Bill 已经锻炼多年，他觉得自己的所有训练和辛勤工作并没有像他希望的那样得到回报。虽然他觉得自己比几年前状态更好，但他确实没有太多证据。他决定是时候跟踪诸如测量数据之类的事情了。理想情况下，他希望保留一本照片日志，展示在未来几个月中，当他准备采取更严格的饮食和锻炼计划时，他的外貌如何变化。在当地健身房看到 FitnessTrackerPlus 网站的广告后，他决定创建一个新帐户并看看该网站有什么可提供的。他惊喜地发现输入食物和锻炼如此简单，于是他查看了测量日志页面，看看自己是否能够跟踪所有测量数据。此页面为他提供了跟踪所有感兴趣的主要测量数据以及创建自定义测量数据的功能。这很棒，因为他原本计划记录其他重要测量数据，例如胆固醇和血压。添加所有测量数据后，他回到表格中输入相应的数值。Bill 最大的目标之一是降低总体 BMI 测量值。他试图记住计算 BMI 的正确方法，但随后注意到表格中的 BMI 条目有一个超链接。单击链接后，他得到了一个出色的 BMI 计算器实用程序，可以输入一些基本信息。当他按下 Enter 键时，新计算的身体质量指数（BMI）会反映在他的测量日志中。除了这些出色的功能，他还注意到，对于日历上的每一天，他都可以上传自己的图片，只需单击日历上的不同日期，就能快速获得外貌变化的可视化表示。该程序似乎拥有他所寻找的一切。

仔细审视前面的用户故事后，似乎可能存在一个原问题陈述中未包含的额外需求。Bill 试图记录一项依赖某些额外数据进行计算的测量数据。FitnessTrackerPlus 并没有强迫 Bill 离开网站并自行想出计算 BMI 的正确方法，而是向他展示了一个包含 BMI 计算器控件的模态窗口。Bill 轻松找到了它，因为测量日志中的 BMI 条目显示为超链接控件。正如你在这个特定案例中所看到的，Bill 的故事指出了一个可能需要但未包含在原始设计需求中的额外功能。现在让我们来看看此页面的完整需求列表，包括初始问题陈述中的需求以及从用户故事中提取的新需求。

### 需求

以下列表详细说明了本章的需求。这些需求从原始问题陈述中提取，BMI 计算器需求除外，它来自用户故事。用户应能够：

- 查看以表格形式记录的测量数据列表。
- 通过从默认测量数据列表中选择或创建自己的自定义测量数据来更新当前测量数据。
- 添加测量条目后，更新每个条目的数值和单位。
- 上传进度图片并将这些图片与给定的日志日期关联。
- 输入过去、现在和未来的日志条目。
- 创建、读取、更新和删除任何测量日志条目。

此外，界面应包含或支持：

- 默认测量数据，包括体重、BMI、腰围、手臂和腿部。
- 公制和英制单位。
- 单击后将显示模态 BMI 计算器的超链接。





## 测量日志

测量日志页面是用户查看其个人健身目标进展情况的地方。在每天记录饮食和运动之后，自然会想看看所有努力是否带来了积极的成果。测量日志需要为用户提供一种每天记录常见测量值的方式。现在，有些用户可能更习惯每周甚至每月记录信息，但由于无法确定，不如像饮食和运动一样提供每日访问。除了基本的测量日志条目管理外，此页面还需要显示与当前选定日期关联的用户图像。该图像结合测量值，将为用户提供一种简单的方式来判断他们是否正在朝着健身目标取得实质性进展。

### 用户界面

测量日志页面的用户界面将与之前的日志页面设计有些不同。你仍然需要一个 GlobalCalendar 控件，以便用户可以访问过去和未来的条目。你只会为用户提供少数几个默认测量值供其选择，在此页面提供 AutoCompleteBox 控件进行搜索可能有些大材小用。相反，你应该提供一个包含默认测量值和用户可能创建的任何自定义测量值的 ComboBox。为了显示测量日志条目，你可以使用一个单一的 DataGrid 控件，它将显示测量名称、当前值和计量单位。如果用户添加 BMI 条目，该条目应显示为超链接，点击时将显示一个模态 ChildWindow 控件，其中承载该测量的计算器控件。

除了提供向测量日志添加条目的功能外，你还需要允许用户上传当前图像，并将该图像与当前选定日期关联。用户界面需要包含一个区域来显示为选定日期上传的任何图像，并且还需要在界面中添加一个按钮，允许用户选择新图像进行上传。用户界面实际上不需要太多其他内容，考虑到上述所有项目，图 7-1 显示了测量日志页面潜在用户界面的外观。

![](img/48bd489c833bd759ce4dd6ba5f9656fe_303_0.png)

### 数据库

测量日志页面只需要几个额外的数据库表。首先，你需要一个表来存储测量定义本身。此 measurements 表（参见表 7-1）也是存储用户创建的任何自定义测量值的地方。

| COLUMN NAME | TYPE | DESCRIPTION |
|---|---|---|
| id | int | 测量的唯一标识字段 |
| measurement_name | varchar(100) | 测量名称 |
| user_id | int | 关联用户的 ID |

接下来，你需要一个表（参见表 7-2）来存储所有可能的计量单位；此表应包含可用于 measurements 表中默认测量值的公制和英制单位。

| COLUMN NAME | TYPE | DESCRIPTION |
|---|---|---|
| id | int | 测量单位的唯一标识字段 |
| unit | varchar(25) | 测量单位名称 |

接下来需要的表（参见表 7-3）将是一个联接表，用于将测量值与其关联的计量单位关联起来。measurements_units 表应默认包含将默认测量值与其适当的公制和英形式计量单位关联的条目。

| COLUMN NAME | TYPE | DESCRIPTION |
|---|---|---|
| id | int | 联接记录的唯一标识字段 |
| measurement_id | int | 关联测量值的 ID |
| unit_id | int | 关联单位的 ID |

你现在需要一个地方来存储实际的测量日志条目。measurement_logs 表（参见表 7-4）将包含正在记录的测量值的当前值以及关联的用户和测量值。

### 表 7-4: measurement_logs

| COLUMN NAME | TYPE | DESCRIPTION |
|---|---|---|
| id | int | 条目的唯一标识字段 |
| measurement_id | int | 关联测量值的 ID |
| user_id | int | 关联用户的 ID |
| entry_date | datetime | 测量日志条目日期 |
| value | float | 测量值的当前值 |
| unit_id | int | 关联计量单位的 ID |

在创建最终数据库之前，你必须首先考虑如何解决原始问题陈述中出现的主要问题之一。你希望为用户提供上传图像的方式，但从未决定如何存储该图像。在这种情况下，你有几个选择。首先，你可以将二进制图像数据直接存储在数据库表中，但这当然会占用相当多的额外数据库空间。如果你从共享托管提供商运行网站并设法获得数千名用户，你可能会相对轻易地耗尽数据库空间配额。如我之前所述，在共享托管计划中增加数据库存储一旦开始谈论支持数万名用户就会变得相当昂贵，而这只是在数据库架构中使用基本数据类型；更不用说添加实际的原始图像数据了。

第二种选择是将上传的图像存储在 Web 服务器的文件系统中。大多数共享托管计划实际上都可以提供大量物理磁盘空间来存储文件，因此在你的网站足够受欢迎以证明专用托管解决方案合理之前，这是最具成本效益的选择。话虽如此，对于 FitnessTrackerPlus，你将在数据库表中简单地存储上传图像在文件系统上的路径，这将导致更小的列大小，并充分利用共享托管计划通常提供的充足磁盘空间。现在，完成这一重要设计决策后，你可以完成 measurement_images 表（参见表 7-5）的设计。此表将存储图像的完整路径以及 entry_date 字段，该字段用于查找为选定日期上传的任何图像。

### 表 7-5: measurement_images

| COLUMN NAME | TYPE | DESCRIPTION |
|---|---|---|
| id | int | 图像的唯一标识字段 |
| file_name | varchar(255) | Web 服务器上上传图像的完整路径 |
| entry_date | datetime | 与图像关联的测量日志条目日期 |
| user_id | int | 关联用户的 ID |

### 数据访问

对于数据访问层的设计，你将再次依赖 LINQ to SQL 来生成所需的实体类。这应通过将新创建的表拖放到设计器上，并使用前几章中使用的命名约定重命名实体类定义来完成。

### 业务逻辑

测量日志页面所需的业务逻辑包括向项目添加的另一个 DomainService。此 MeasurementService 类将需要包括管理自定义测量值、测量日志条目以及当然上传的用户图像所需的所有方法。图像上传功能将需要一些 DomainService 向导不会自动生成的自定义逻辑。虽然你应该不会在使用生成的代码更新 measurement_images 表中的图像属性方面遇到问题，但你仍然需要一些自定义代码来实际将二进制图像数据存储到服务器上的某个位置。

在处理服务中的图像上传代码时，你需要考虑此功能的业务规则是什么。你需要想出一个方案，确保如果用户的图像文件名相同，他们不能互相覆盖对方的图像文件。你还需要确保只有一个图像与特定条目日期关联。最后，你必须考虑图像本身的特性。这包括确定将支持哪些图像格式，以及允许图像的尺寸。在继续之前，让我们详细解决这些问题。

第一个问题基本上要求你制定一个可靠的命名约定，以保证每个上传的图像在系统中都有唯一的文件名。解决此问题的一种方法是完全忽略正在上传的实际文件名，而是创建一个与应用程序相关的新文件名。因为每个登录用户在系统中都有唯一 ID，让我们从这里开始。如果你获取当前登录用户 ID 并附加文本 "measurement_image"，那将解决我们整体命名问题的一半。例如，假设 ID 为 125 的用户已登录并尝试上传名为 jim_loses_weight.jpg 的图像。测量服务将把该名称转换为 125_measurement_image.jpg。此时，你甚至可以一举两得，通过在文件名中直接包含条目日期将图像与选定的条目日期关联起来，这将满足只能将一个图像上传并关联到任何给定条目日期的要求。

在此示例中，假设用户试图将图像与条目日期 12/20/09 关联。现在你将有以下文件名：125_12_20_09_measurement_image。如果同一用户尝试在当前选定日期上传另一张图像，新图像将覆盖现有图像，因为创建的文件名将相同。这样做可确保最后上传的图像始终是为选定条目日期显示的图像。

这解决了命名约定问题，但关于尺寸和大小等图像详细信息呢？虽然你可能有足够的磁盘空间，但你不想让用户在此处过度操作。对文件大小完全不加限制将是一个巨大的错误，因为这意味着用户可能会上传占用数 GB 空间的高分辨率图像。因为图像在此页面上实际占用的空间相对较小，所以不妨将图像限制在约 500KB 以保险。现在，关于尺寸，你可以向用户推荐 100x200，但如果用户上传更大的图像，你应该能够使用 Silverlight Image control 轻松地对其进行缩放。





另一个需要考虑的图片上传问题是，上传操作应该支持哪些文件类型。Silverlight Image 控件支持多种图片类型，但不支持 .gif 文件。鉴于此，您可能应该允许除 .gif 以外的任何图片类型。由于 gif 文件仍然被频繁使用，您应该在提示用户搜索硬盘上的图片以进行上传之前，先告知用户不支持这种图片类型，以免他们发现 FitnessTrackerPlus 不支持这种图片类型。

最后，在做出这些决定后，您还需要考虑一件事——上传的图片实际上应该存放在 Web 服务器的哪个位置？在此最简单的做法是在服务器上创建一个名为 UserImages 的目录，并将所有图片放入该目录。由于该目录需要启用写入权限，您应将 UserImages 目录放在 ASP.NET 项目的 App_Data 目录下。这应该能处理与用户图片上传和存储相关的业务逻辑。当然，这方面有成千上万种变体，任何一种都是有效的。在开发自己的网站时，您无疑需要制定一种最适合自身设计目标的变体方案。然而，对于 FitnessTrackerPlus，所提议的方案将完全适用。

## 用户界面代码隐藏

在测量日志页面的代码隐藏中，您可以预计需要几个事件处理程序。首先，当页面加载完成时，您应该获取有效的测量日志条目日期列表，并更新 GlobalCalendar 的日期样式以反映有效的录入日期，就像您在前两个日志页面中所做的那样。接下来，在页面加载事件中，应从 MeasurementService 检索所选日期的所有测量日志条目，并在 DataGrid 控件中显示。但是请记住，检索这些条目时不应使用当前日期。相反，您应使用 Globals.SelectedDate 变量。用户可能已经在其他两个日志页面之一中选择了日期，当他们在不同的日志页面之间切换时，很可能仍希望看到与上次选定日期相关的条目。加载测量日志条目后，您还需要检索所有可记录的可用测量项。您应该有一个 ComboBox 控件来保存测量项列表，并且该 ComboBox 应绑定到检索到的测量项列表。MeasurementService 应该已经有一个查询方法，它不仅检索默认测量项，还检索用户可能创建的任何自定义测量项。

页面加载完成后，是时候规划用户创建新日志条目所需的必要事件处理程序了。您应该为测量项 ComboBox 提供一个 SelectionChanged 事件处理程序，用于在数据库中创建新的日志条目。DataGrid 应设置适当的数据绑定，以便新创建的条目自动出现在列表中。

接下来是支持创建新的自定义测量项。到现在为止，您应该已经非常熟悉 FitnessTrackerPlus 中如何处理自定义条目。您需要一个新的自定义测量控件，允许用户创建新的自定义测量项。这个新控件还应让用户要么从数据库中已有的现有度量单位中选择，要么只需输入要与测量项一起创建的新自定义单位的名称。当用户完成自定义测量项详细信息的输入后，代码应在 measurements 表中创建新条目，如果需要，则在 measurement_units 表中创建新条目，最后，向 measurements_units 连接表添加一条记录。完成所有这些操作后，控件应触发一个自定义事件，测量日志页面可以使用该事件基于新创建的自定义测量项创建新的日志条目。这种机制在食物和运动日志页面上似乎都运行良好，因此现在没有充分理由更改这种自定义条目机制。

更新现有日志条目应该像以前使用 DataGrid 控件的编辑功能一样简单。当选定行处于编辑模式时，用户应该能够更改值以及度量单位。度量单位编辑模板应使用一个 ComboBox 控件，其中包含与 measurements_units 连接表中所选测量项关联的所有度量单位。这将需要在 MeasurementService 的 DataContext 中设置另一个自定义 LoadOptions 对象。

代码隐藏中接下来需要设计的区域是所需计算器控件的处理。如果用户选择 BMI 测量项，您需要重写 DataGrid 测量名称列中 TextBlock 控件的外观。默认情况下，条目将显示为 TextBlock 控件，但您应该处理 DataGrid 的 LoadingRow 事件，并将其替换为 HyperlinkButton，单击时将显示相应的计算器控件。

最后，您还应该拥有食物和运动日志页面所需的所有相同的 DataGrid 事件处理程序。这意味着您应该有使用自定义 CheckBox 列标题样式在 DataGrid 中选择所有行的处理程序。您还应该有从数据库中删除所有选定条目的逻辑。

## 计算器控件

用户需要记录的某些测量项不仅仅是简单地称一下体重或拿出旧卷尺就能完成。像 BMI 这样的测量项是使用几个简单参数进行基本计算得出的结果。大部分情况下，这种计算在网上很容易找到，但最好是用户不必离开 FitnessTrackerPlus 来弄清楚如何计算这个值。请记住，只要用户需要离开您的网站去寻找您本可以轻松提供的功能，您就有冒险让他们发现竞争对手的网站并永久留在那里的风险。如果您将这种测量类型添加到他们的测量日志中，您需要为他们提供一个易于使用的计算器控件，以便他们可以输入所需参数并计算必要的值。该控件还应具有一种机制，可以自动更新所选测量值以反映计算结果。由于 FitnessTrackerPlus 的第一个版本只有一个需要此功能的默认测量项，您本可以轻松地使用类似以下的 if 语句特例来处理这种情况：

```
if ( selected == "BMI" ) {
    ShowCalculatorBMI();
}
```

然而，这个解决方案不够健壮，如果您决定在未来版本中提供更多计算器控件，就必须继续向之前的 if 语句添加分支。更好的解决方案是实现一种插件式系统，新的计算器实现可以轻松添加到应用程序中。首先，您需要向数据库中添加一个新表，用于保存每个潜在计算器控件的记录。这个表将被称为 measurement_calculators，如表 7-6 所示。

### 表 7-6: measurement_calculators

| 列名 | 类型 | 描述 |
|---|---|---|
| id | int | 计算器的唯一标识字段 |
| type_name | varchar(100) | 要实例化的计算器类名称 |
| measurement_id | int | 关联测量项的 ID |

为了支持动态创建计算器控件，而不是在 if 语句中硬编码条目，您需要在此表中有一个与特定测量项关联的计算器条目。例如，BMI 测量项在表中可能有以下行：

```
id = 1, type_name = BodyMassIndexCalculator, measurement_id = 8
```

在此情况下，type_name 指的是您需要动态创建的 UserControl 类型。在检索测量日志条目时设置适当的 LoadOptions，您可以确保如果给定测量项有关联的计算器条目，则计算器实体信息将被加载并在测量日志页面的代码隐藏中可用。基本上，这意味着在 DataGrid 控件的 LoadingRow 事件处理程序中，您可以使用 Silverlight 中的 Activator 类通过以下代码行动态创建计算器实例：

```
UserControl calc = Activator.CreateInstance(type_name) as UserControl;
```

现在您有了一个计算器对象实例，可以将其放入模态 ChildWindow 中并显示给用户。然而，有一个问题——您需要使用计算器的结果更新所选的测量日志条目。这正是最初提供计算器的原因。上一行代码只是将 CreateInstance 方法的结果转换为通用的 UserControl。您同样可以轻松地将结果转换为 BodyMassIndexCalculator 对象，从而完全访问 BodyMassIndexCalculator 对象的方法，如下所示：

```
BodyMassIndexCalculator calc = Activator.CreateInstance(type_name) as BodyMassIndexCalculator;
```

假设 BodyMassIndexCalculator 对象公开了某种 GetValue 方法，那么您就可以轻松更新 DataGrid 中的测量日志条目。然而，这种解决方案也存在问题。虽然您可以轻松地将 CreateInstance 的结果转换为 BodyMassIndexCalculator 对象，但您仍然需要一个自定义的 if-else 语句来决定在 BodyMassIndexCalculator 和备用计算器控件之间进行选择。到这一点，您实际上并没有好多少；需要重新回到绘图板寻找更好的解决方案。将结果转换为数据库中存储的实际对象类型本身并没有什么问题，但它并没有消除 if-else 逻辑。要做到这一点，您需要将此解决方案进一步推进，这需要基于接口的编程。如果您不是直接转换为数据库表中指定的类类型，而是转换为一个接口，例如 IMeasurementCalculator，那么您就不必担心特殊的 if-else 逻辑来确定要创建哪种对象类型。每个计算器控件实际上只需要一个公共的 CalculatorComplete 事件和自定义事件处理程序，测量日志页面可以挂钩到该事件处理程序以检索计算值。因此，对于 FitnessTrackerPlus，您使用基于接口的方法来动态创建所需的计算器控件。





现在你已为计算器控件界面逻辑制定了稳固的设计，需要为特定的计算器控件本身设计实际的用户界面。对于 BodyMassIndexCalculator，你需创建一个数据输入屏幕，允许输入满足 BMI 计算公式的数值，即 weight(kg)/height² (m²)。这意味着要添加一些用于计算的身高和体重 TextBox 控件。你还应添加一个 Button 控件来执行实际计算，并向测量日志页面触发 CalculationComplete 事件。

## 解决方案

到此，你已完成所有指定的设计细节，再次是时候查看本章的解决方案了。在本节中，你将创建一个图像上传机制，该机制使用 ASP.NET 项目中的自定义 HTTP 处理程序。你还将了解如何在加载 DataGrid 控件时对其进行修改，以支持显示需要使用计算器控件的测量项。本解决方案不会涵盖前两章中已介绍的一些 DataGrid 逻辑。你已经了解如何实现全选/取消全选 DataGrid 项的逻辑，也了解如何使用 DomainContext 和新的 DomainDataSource 控件删除现有条目。与其在这里为测量日志页面介绍非常相似的代码，不如将重点放在图像上传、创建新条目、自定义测量以及当然的计算器控件上。如果你需要回顾如何从 DomainDataSource 或 DomainContext 删除条目，可以随时跳回第 5 章和第 6 章，或者启动 Visual Studio 查看测量日志页面的源代码。

## 测量日志页面

测量日志的解决方案部分将包括页面所需用户界面组件的简要概述，随后是常规的数据库、数据访问、业务逻辑和用户界面代码隐藏格式。同样，解决方案的重点将放在图像上传实现和计算器插件系统上。

## 用户界面

测量日志的用户界面由常规的 DockPanel 容器以及用于保存所有可用测量项的 ComboBox 控件组成；一个用于让用户创建新自定义测量项的 Button 控件；GlobalCalendar，使用户在有正当理由时可以查看过去、现在和未来的测量项；以及一个用于保存所有正在记录的条目的 DataGrid。显示用户界面所需的 XAML 代码可能是三个日志页面中最简单的。你已经见过之前日志页面中使用的 DockPanel 容器设置，因此无需再次介绍该区域。相反，让我们从包含 ComboBox 控件和自定义测量按钮的主数据输入区域开始。以下是数据输入区域的 XAML：

```xml
<StackPanel Style="{StaticResource MeasurementEntryStackPanelStyle}">
    <ComboBox x:Name="Measurements"
        Style="{StaticResource MeasurementEntryComboBoxStyle}"
        DisplayMemberPath="measurement_name" />
    <Button x:Name="CustomMeasurement" Style="{StaticResource CustomMeasurementButtonStyle}" />
</StackPanel>
```

### 代码片段 MeasurementLog.xaml

XAML 代码相当简单，理应如此。你希望用户只需从 ComboBox 中可用的测量项快速选择，以便在测量日志中创建实际条目。然后他们会回去更新各个条目的数值和计量单位，就像处理食物和锻炼一样。

接下来是 DataGrid 的 XAML。此 DataGrid 将使用上一章中使用的 DomainDataSource 控件进行绑定。在以下 XAML 代码中，请注意测量名称模板目前只是一个 TextBlock 控件。如果测量具有需要提供的关联计算器插件以协助输入测量值，则此模板将更改为 HyperlinkButton。你将在代码隐藏页面的介绍中了解该功能的工作原理。

```xml
<data:DataGrid x:Name="MeasurementLogGrid" Style="{StaticResource DataGrid}"
    ItemsSource="{Binding Path=Data, ElementName=MeasurementData}" >
    <data:DataGrid.Columns>
        <data:DataGridTemplateColumn Header="Measurements"
            HeaderStyle="{StaticResource DataGridColumnHeaderCentered}">
            <data:DataGridTemplateColumn.CellTemplate>
                <DataTemplate>
                    <TextBlock Text="{Binding Path=Measurement.measurement_name}" Style="{StaticResource DataGridTextBlockCentered}" />
                </DataTemplate>
            </data:DataGridTemplateColumn.CellTemplate>
        </data:DataGridTemplateColumn>
        <data:DataGridTemplateColumn Header="Value"
            HeaderStyle="{StaticResource DataGridColumnHeaderCentered}">
            <data:DataGridTemplateColumn.CellTemplate>
                <DataTemplate>
                    <TextBlock Text="{Binding Path=value}" Style="{StaticResource DataGridTextBlockCentered}" />
                </DataTemplate>
            </data:DataGridTemplateColumn.CellTemplate>
            <data:DataGridTemplateColumn.CellEditingTemplate>
                <DataTemplate>
                    <TextBox Text="{Binding Path=value, Mode=TwoWay}" />
                </DataTemplate>
            </data:DataGridTemplateColumn.CellEditingTemplate>
        </data:DataGridTemplateColumn>
        <data:DataGridTemplateColumn Header="Unit"
            HeaderStyle="{StaticResource DataGridColumnHeaderCentered}">
            <data:DataGridTemplateColumn.CellTemplate>
                <DataTemplate>
                    <TextBlock Text="{Binding Path=MeasurementUnit.unit}" Style="{StaticResource DataGridTextBlockCentered}" />
                </DataTemplate>
            </data:DataGridTemplateColumn.CellTemplate>
            <data:DataGridTemplateColumn.CellEditingTemplate>
                <DataTemplate>
                    <ComboBox x:Name="Units"
                        DisplayMemberPath="MeasurementUnit.Unit" ItemsSource="{Binding Path=MeasurementUnit.MeasurementUnit}" SelectedItem="{Binding Path=MeasurementUnit, Mode=TwoWay, Converter={StaticResource MeasurementUnitConverter}}" />
                </DataTemplate>
            </data:DataGridTemplateColumn.CellEditingTemplate>
        </data:DataGridTemplateColumn>
        <data:DataGridTemplateColumn HeaderStyle="{StaticResource DataGridColumnHeaderCheckBox}">
            <data:DataGridTemplateColumn.CellTemplate>
                <DataTemplate>
                    <TextBlock x:Name="DeleteEntry" Style="{StaticResource DataGridCheckBox}" />
                </DataTemplate>
            </data:DataGridTemplateColumn.CellTemplate>
        </data:DataGridTemplateColumn>
    </data:DataGrid.Columns>
</data:DataGrid>
<ria:DomainDataSource x:Name="MeasurementData"
    DataName="GetMeasurementLogEntries" AutoLoad="True"
    QueryName="GetMeasurementLogEntries">
    <ria:controls:DomainDataSource.QueryParameters>
        <ria:controls:ControlParameter ParameterName="entry_date"
            ControlName="Calendar" PropertyName="SelectedDate"
            RefreshEventName="SelectedDatesChanged" />
    </ria:controls:DomainDataSource.QueryParameters>
</ria:DomainDataSource>
```

### 代码片段 MeasurementLog.xaml

DataGrid 中唯一其他值得关注的区域是计量单位的 CellEditingTemplate 列。你将显示一个包含与测量关联的所有计量单位的 ComboBox。必须确保将 SelectedItem 属性绑定到分配给实际测量日志条目对象的计量单位，而不是绑定到计量单位集合本身，否则双向数据绑定将失败。

GlobalCalendar 的 XAML 代码使用了与之前页面完全相同的技术，以确保带有有效日志条目的日期以不同的样式显示。

以下是 GlobalCalendar 声明的 XAML：

```xml
<StackPanel Style="{StaticResource CalendarPanelStyle}">
    <toolkit:GlobalCalendar x:Name="Calendar"
        Style="{StaticResource CalendarStyle}">
        <toolkit:GlobalCalendar.CalendarDayButtonStyleSelector>
            <fitnesstrackerplus_calendar:ValidMeasurementLogDateSelector>
                <fitnesstrackerplus_calendar:ValidMeasurementLogDateSelector.ValidLogDateStyle>
                    <Style BasedOn="{StaticResource BasicDayButtonStyle}" TargetType="toolkit_primitives:GlobalCalendarDayButton">
                        <Setter Property="Background" Value="#FF999999" />
                    </Style>
```

![](img/48bd489c833bd759ce4dd6ba5f9656fe_312_0.png)





```
</fitnesstrackerplus_calendar:ValidMeasurementLogDateSelector.ValidLogDateStyle>
</fitnesstrackerplus_calendar:ValidMeasurementLogDateSelector.InvalidLogDateStyle>
<Style BasedOn="{StaticResource BasicDayButtonStyle}" TargetType="toolkit_primitives:GlobalCalendarDayButton">
<Setter Property="Background" Value="#FFFFFFFF" />
</Style>
</fitnesstrackerplus_calendar:ValidMeasurementLogDateSelector.InvalidLogDateStyle>
</fitnesstrackerplus_calendar:ValidMeasurementLogDateSelector>
<toolkit:GlobalCalendar.CalendarDayButtonStyleSelector>
</toolkit:GlobalCalendar>
</StackPanel>
```

代码片段 MeasurementLog.xaml

最后，您将看到需要显示的用户当前图像。无法保证当前选定日期实际上会有任何图像，因此您应计划针对该特定场景显示一个空白的“图像不可用”图像。此图像应作为 Silverlight 项目的一部分，并可以作为资源添加到项目中的新 Images 文件夹。您可以在喜欢的图像编辑软件中轻松创建默认图像，也可以直接使用我已在 Silverlight 项目的 Image 目录下的源代码中提供的 image_unavailable.png 文件。为了显示此图像，您应在 DataGrid 右侧添加一个新的 Image 控件，并将尺寸设置为 150 x 200，将 Source 属性设置为 /Images/Image_unavailable.png，如以下 XAML 代码所示。

![](img/48bd489c833bd759ce4dd6ba5f9656fe_313_0.png)

```
<Style x:Key="CurrentImageStyle" TargetType="Image">
<Setter Property="Margin" Value="10, 0, 0, 0" />
<Setter Property="Width" Value="150" />
<Setter Property="Height" Value="200" />
<Setter Property="Stretch" Value="Fill" />
<Setter Property="HorizontalAlignment" Value="Right" />
<Setter Property="Source" Value="/Images/Image_unavailable.png" />
</Style>
<Style x:Key="CurrentImageBorderStyle" TargetType="Border">
<Setter Property="BorderThickness" Value="2" />
<Setter Property="BorderBrush" Value="#FF000000" />
<Setter Property="Width" Value="150" />
<Setter Property="Height" Value="200" />
<Setter Property="HorizontalAlignment" Value="Right" />
</Style>
<Border Style="{StaticResource CurrentImageBorderStyle}">
<Image x:Name="CurrentImage" Style="{StaticResource CurrentImageStyle}" />
</Border>
```

代码片段 MeasurementLog.xaml

此图像大小对大多数用户来说应该足够，如果当前选定日期有关联的图像，则不可用图像将在代码后台逻辑中被存储的图像替换。完成所有这些操作后，您应该得到如图 7-2 所示的用户界面。

![](img/48bd489c833bd759ce4dd6ba5f9656fe_314_0.png)

### 图 7-2

## 数据库

对于数据库解决方案，您需要创建设计中概述的所有必需表。图 7-3 显示了测量日志页面的完整数据库架构。

除了创建表和关系之外，您还需要为 measurement_images 表添加一个唯一索引。这将确保对于任何给定的录入日期，用户只有一个关联图像。您应该添加一个名为 UIX_measurement_images 的新索引，并同时选择 file_name 和 user_id 列。两者的组合应该满足唯一图像要求，因为录入日期已作为自定义命名约定的一部分嵌入到 file_name 列中。

![](img/48bd489c833bd759ce4dd6ba5f9656fe_315_0.png)

### 图 7-3

## 数据访问

此解决方案的数据访问部分通过将所有必需表拖放到名为 Measurements.dbml 的新 LINQ to SQL 类上来完成。您还应根据项目中使用的 LINQ to SQL 实体命名约定重命名任何实体。图 7-4 显示了带有最终实体定义的设计器窗口。

![](img/48bd489c833bd759ce4dd6ba5f9656fe_315_1.png)

### 图 7-4

## 业务逻辑

对于业务逻辑解决方案，您需要将名为 MeasurementsService 的新 DomainService 添加到 ASP.NET 项目的 Services 文件夹中。创建服务时，应将向导指向 MeasurementDataContext，并务必选择列表中的所有实体。您还应为所有实体启用编辑，并勾选“创建元数据”选项。创建服务后，您需要对一些生成的方法和元数据类进行修改。首先要关注的是 GetMeasurements 方法。您需要确保在此处检索默认测量和自定义测量，因此需要将当前用户 ID 作为参数添加到方法中，并修改 LINQ 语句以在检索测量时包含用户 ID。以下是更新后的 GetMeasurements 代码：

![](img/48bd489c833bd759ce4dd6ba5f9656fe_316_0.png)

```
public IQueryable<Measurement> GetMeasurements(int user_id)
{
    DataLoadOptions options = new DataLoadOptions();

    options.LoadWith<Measurement>(e => e.MeasurementUnits);
    options.LoadWith<MeasurementUnits>(e => e.MeasurementUnit);
    this.DataContext.LoadOptions = options;

    List<Measurement> measurements = (from c in this.DataContext.Measurements
                      where (c.user_id == 1 || c.user_id == user_id)
                      orderby c.measurement_name ascending
                      select c).ToList<Measurement>();

    measurements.Insert(0, new Measurement
    {
        id = -1,
        measurement_name = "Please select a measurement"
    });

    return measurements.AsQueryable<Measurement>();
}
```

代码片段 MeasurementService.cs

请注意，此处也使用了自定义 DataLoadOptions。您需要确保同时检索所有关联的计量单位，以便在 ComboBox 控件中选择测量时，可以使用默认计量单位创建新的测量日志条目。由于测量与计量单位之间本质上存在多对多关系，LINQ to SQL 要求使用 measurements_measurement_units 连接表实体，因此 DataLoadOptions 确保为连接表关系中的所有条目加载所有计量单位。

接下来是测量日志条目，现在您需要录入日期和用户 ID 参数。您还需要检索与正在记录的测量关联的任何计量单位。同样，这需要使用自定义 DataLoadOptions 对象。

```
public IQueryable<MeasurementLogEntry> GetMeasurementLogEntries(int user_id,
    DateTime entry_date)
{
    DataLoadOptions options = new DataLoadOptions();
    options.LoadWith<Measurement>(e => e.MeasurementUnits);
    options.LoadWith<Measurement>(e => e.Calculator);
    options.LoadWith<MeasurementUnits>(e => e.MeasurementUnit);
    options.LoadWith<MeasurementLogEntry>(e => e.Measurement);
    options.LoadWith<MeasurementLogEntry>(e => e.MeasurementUnit);
    this.DataContext.LoadOptions = options;
    return this.DataContext.MeasurementLogEntries.Where(e => e.user_id ==
        user_id &&
        e.entry_date.Date == entry_date.Date);
}
```

代码片段 MeasurementService.cs

请记住，除了 DataLoadOptions 之外，您还需要在尝试返回的实体上添加 [Include] 特性。以下代码突出显示了需要修改的元数据区域，以确保 GetMeasurements 和 GetMeasurementLogEntries 方法都能正确检索所需数据。

```
[MetadataTypeAttribute(typeof(MeasurementLogEntry.MeasurementLogEntryMetadata))]
public partial class MeasurementLogEntry
{
    internal sealed class MeasurementLogEntryMetadata
    {
        private MeasurementLogEntryMetadata()
        {
        }
        public DateTime entry_date;
        public int id;
        [Include]
        public Measurement Measurement;
        public int measurement_id;
        public MeasurementUnit MeasurementUnit;
        public int unit_id;
        public int user_id;
        public Nullable<double> value;
    }
}
[MetadataTypeAttribute(typeof(Measurement.MeasurementMetadata))]
public partial class Measurement


```csharp
{
    internal sealed class MeasurementMetadata
    {
        private MeasurementMetadata()
        {
        }

        public int id;

        [Required]
        [Display(Name = "Measurement Name:")]
        public string measurement_name;

        public EntitySet<MeasurementLogEntry> MeasurementLogEntries;

        [Include]
        public EntitySet<MeasurementsUnits> MeasurementsUnits;

        [Required]
        public int user_id;

        [Include]
        public MeasurementCalculator Calculator;
    }
}

[MetadataTypeAttribute(typeof(MeasurementsUnits.MeasurementsUnitsMetadata))]
public partial class MeasurementsUnits
{
    internal sealed class MeasurementsUnitsMetadata
    {
        private MeasurementsUnitsMetadata()
        {
        }

        public int id;

        public Measurement Measurement;
        public int measurement_id;

        [Include]
        public MeasurementUnit MeasurementUnit;

        public int unit_id;
    }
}
```

代码片段 MeasurementService.metadata.cs

管理测量值和日志条目的其余操作与你在前面章节中看到的相同，因此我不会在此处再次详细介绍。相反，现在是时候将重点转移到当前图像的处理上。图像上传将涉及几个主要的代码区域。用户需要能够从本地硬盘选择图像文件，并将原始字节上传到 Web 服务器。这段代码将在代码后台讨论中介绍。然而，在 Web 服务器级别，你需要有运行的代码来将上传的图像保存到预定义的目录。完成此任务有几种方法。一种方法是设计一个带有特定图像上传方法的 Web 服务。然而，这有时会导致 Web 服务有效载荷产生大量开销。另一种更优化的解决方案是创建一个新的通用 ASP.NET 请求处理程序。对于 FitnessTrackerPlus 应用程序，你将使用自定义处理程序方案。如果你不熟悉自定义处理程序，应该务必查阅 Wrox Professional ASP.NET 3.5 in C# and VB.NET (ISBN: 978-0470187579)。就你的需求而言，你将创建一个相当简单的处理程序，因此这不应该太困难。要开始构建处理程序，只需右键单击 ASP.NET 项目并选择“添加新项”选项。向导出现后，你需要选择新的通用处理程序，如图 7-5 所示。

![](img/48bd489c833bd759ce4dd6ba5f9656fe_319_0.png)

你可以直接将这个新处理程序命名为 ImageUpload.ashx。接下来，你需要实现 IHttpHandler 接口的 ProcessRequest 方法。在以下代码中，上传的文件名将位于查询字符串中，我应该使用设计中概述的命名约定。提取文件名后，你只需在 UploadedImages 目录中创建新文件，并将 Request.InputStream 对象中存在的原始图像文件字节写入。

```csharp
[WebService(Namespace = "http://fitnesstrackerplus.com/")]
[WebServiceBinding(ConformsTo = WsiProfiles.BasicProfile1_1)]
public class ImageUpload : IHttpHandler
{
    public void ProcessRequest(HttpContext context)
    {
        try
        {
            string file_name = context.Request.QueryString["file_name"];

            if (!String.IsNullOrEmpty(file_name))
            {
                // Check if file exists on server if it does delete it
                if (File.Exists(context.Server.MapPath(String.Format
                    ("~/UploadedImages/{0}", file_name))))
                    File.Delete(context.Server.MapPath(String.Format
                    ("~/UploadedImages/{0}", file_name)));

                FileStream file = File.Create(context.Server.MapPath
                    (String.Format("~/UploadedImages/{0}", file_name)));

                byte[] image_buffer = new byte[4096];
                int bytes_read = 0;

                while ((bytes_read = context.Request.InputStream.Read
                    (image_buffer, 0, image_buffer.Length)) != 0)
                    file.Write(image_buffer, 0, bytes_read);

                file.Close();
            }
        }
        catch (Exception ex)
        {
        }
    }

    public bool IsReusable
    {
        get { return false; }
    }
}
```

代码片段 ImageUpload.ashx.cs

这里有两点需要注意：

- 你必须不要忘记在 ASP.NET 项目结构中实际创建该目录。
- 你需要确保 ASP.NET 工作进程已获得对该新目录的写入权限。否则，执行任何 File 操作时都会抛出异常。

如果你使用的是共享托管解决方案，则需要与相应的技术支持人员合作，以确保你可以创建具有适当权限设置的目录。当处理保存上传图像的服务器代码完成后，你还需要修改将当前图像返回到客户端的代码。服务代码默认生成后，你会得到一个返回 IQueryable 对象的 GetMeasurementImages 查询方法。用户应仅有一张图像与任何特定的条目日期相关联，因此你应该用以下代码替换此生成的方法，以确保仅为指定的条目日期和用户返回一张图像。

```csharp
public MeasurementImage GetMeasurementImage(int user_id, DateTime entry_date)
{
    return this.DataContext.MeasurementImages.Where(e => e.user_id == user_id &&
        e.entry_date.Date ==
        entry_date.Date)
        .SingleOrDefault();
}
```

代码片段 MeasurementService.cs

这就基本上处理好了测量日志业务逻辑，让我们继续实现代码后台和控件事件处理程序，包括实际负责将原始上传图像数据推送到新创建处理程序的 Silverlight 客户端代码。

## 用户界面代码后台

代码后台中首先要处理的是 Loaded 事件。首先，你需要将所有可用的测量值加载到 ComboBox 控件中，以便用户能够创建新的测量日志条目。

```csharp
context.Load<FitnessTrackerPlus.Web.Data.Measurement>(context.GetMeasurementsQuery(Globals.CurrentUser.id),
    LoadBehavior.RefreshCurrent, (MeasurementsLoaded) =>
    {
        if (!MeasurementsLoaded.HasError)
        {
            Measurements.ItemsSource = MeasurementsLoaded.Entities;
            Measurements.SelectedIndex = 0;
        }
    }, null);
```

代码片段 MeasurementLog.xaml.cs

除了加载控件外，你还需要创建一个新的 lambda 表达式来处理 SelectionChanged 事件。该 lambda 表达式将简单地调用 CreateMeasurementLogEntry 方法，并传入选定的测量值。

```csharp
Measurements.SelectionChanged += (se, ev) =>
{
    FitnessTrackerPlus.Web.Data.Measurement selected = Measurements.SelectedItem
    as FitnessTrackerPlus.Web.Data.Measurement;
    if (selected.id > 0)
        CreateMeasurementLogEntry(selected);
});
```

代码片段 MeasurementLog.xaml.cs

再次，DomainDataSource 控件将用于将测量日志条目绑定到 DataGrid 控件。用于处理 GlobalCalendar 控件上日期选择的必需 ControlParameter 已在 XAML 代码中添加。GetMeasurementLogEntries 方法仍然需要当前用户 ID 作为参数，因此你还需要手动将用户 ID 参数添加到 DomainDataSource QueryParameters 集合中，如下所示：

```csharp
Parameter user_id = new Parameter();
user_id.ParameterName = "userId";
user_id.Value = Globals.CurrentUser.id;

// Ensure that the user_id parameter is set for the DomainDataSource control before
// the query is executed
MeasurementData.QueryParameters.Add(user_id);
```

代码片段 MeasurementLog.xaml.cs

就像你为运动日志页面所做的那样，你还将为 ProgressBar 控件设置自定义绑定，以便在当前 DomainContext 正在加载数据时自动使其可见。你已经见过这段代码，因此我不会再详细介绍。只需记住，为了使其正常工作，你必须使用 ProgressBarVisibilityConverter 类将 bool IsLoading 属性转换为有效的 Visibility 值。

至于处理 DataGrid 上删除和选择/取消选择操作所需的各种事件处理程序，它们将与之前日志页面中的实现方式完全相同，因此无需在此处再次介绍。

创建新日志条目与之前日志页面所做的非常相似。你已经看到，measurements ComboBox 控件已设置为处理 SelectionChanged 事件并调用私有 CreateMeasurementLogEntry 方法，如下面的代码所示：

```csharp
private void CreateMeasurementLogEntry(FitnessTrackerPlus.Web.Data.Measurement
    measurement)
{
    MeasurementLogEntry entry = new MeasurementLogEntry();
    IEnumerator units = measurement.MeasurementsUnits.GetEnumerator();
    units.MoveNext();
    entry.measurement_id = measurement.id;
    entry.entry_date = Globals.SelectedDate;
    entry.user_id = Globals.CurrentUser.id;
    entry.unit_id = (units.Current as MeasurementsUnits).unit_id;
    context.MeasurementLogEntries.Add(entry);
}
```

![](img/48bd489c833bd759ce4dd6ba5f9656fe_322_0.png)

![](img/48bd489c833bd759ce4dd6ba5f9656fe_322_1.png)





context.SubmitChanges((ChangesSubmitted) =>
{
    if ((ChangesSubmitted.HasError)
    MeasurementData.Load();
}), null);
}

### 代码片段 MeasurementLog.xaml.cs

当然，此方法既被 measurements ComboBox 控件共享，也被自定义测量按钮的 Click 事件处理程序共享。如您所见，在创建条目之前会分配一个默认的计量单位。您可以使用集合中的第一个计量单位，因为 MeasurementsUnits 实体列表是通过在 LINQ 查询中使用自定义 DataLoadOptions 与所选测量一起返回的。

代码后台需要关注的最后一个领域是图片上传功能，该功能在用户单击更新图片 Button 控件时调用。Click 事件处理程序需要执行以下操作：

- 显示 OpenFileDialog 控件，以便用户可以从硬盘中选择图片
- 将原始图片字节上传到自定义 ASP.NET ImageUpload 处理程序
- 向 measurement_images 表添加条目
- 刷新页面上当前显示的图片

列表中的第一项是 Silverlight OpenFileDialog 控件。Silverlight 提供了这个有用的控件，以便您可以让用户在 Silverlight 应用程序中从自己的硬盘选择和打开文件。您希望用户只能选择 Silverlight 支持的图像类型，因此为保险起见，您应该将控件的 Filter 属性设置为仅允许 .png 和 .jpg 文件类型的筛选字符串，如下面的代码所示：

```
OpenFileDialog dialog = new OpenFileDialog();
dialog.Multiselect = false;
dialog.Filter = "Supported Images (*.png, *.jpg)|*.png;*.jpg|PNG Images
(*.png)|*.png|JPG Images (*.jpg)|*.jpg";
```

![](img/48bd489c833bd759ce4dd6ba5f9656fe_323_0.png)

### 代码片段 MeasurementLog.xaml.cs

打开文件后，您应该检查文件大小，因为设计要求文件大小限制不超过 500KB。该控件提供一些基本文件信息，因此检查文件大小就像检查所选文件的 Length 属性一样简单。

```
if (dialog.File.Length > 512000)
MessageBox.Show("Only images up to 500KB are supported");
```

![](img/48bd489c833bd759ce4dd6ba5f9656fe_323_1.png)

### 代码片段 MeasurementLog.xaml.cs

下一步是修改文件名，使其符合设计步骤中概述的命名约定。一个简单的 String.Format 方法调用，组合所选日期、用户 ID 和文件扩展名即可搞定。

```
string finalFileName = "";
finalFileName = String.Format("{0}(1)_measurement_image{2}",
Globals.CurrentUser.id, Globals.SelectedDate.ToString("MM_dd_yyyy"),
dialog.File.Extension);
```

原始文件名中唯一应保持完整的部分是文件扩展名本身。在创建好适当的名称后，是时候将文件的原始字节上传到先前创建的自定义 ASP.NET 处理程序了。这涉及使用 System.Net 命名空间中的 WebClient 类。您只需创建一个指向处理程序的新 URI，并务必将查询字符串变量设置为新创建的文件名。以下代码打开到处理程序的连接：

```
WebClient client = new WebClient();
client.OpenWriteAsync(new Uri(String.Format("http://localhost:1154/
ImageUpload.ashx?file_name={0}",
finalFileName), UriKind.Absolute));
```

由于打开到处理程序的连接是异步操作，图片上传代码的大部分将位于 OpenWriteCompleted 事件处理程序中。在此处理程序中，文件被打开，原始字节从文件中读取并写入到新创建的处理程序连接。文件写入流后，文件和连接处理程序都会被关闭。

```
client.OpenWriteCompleted += (s, ev) =>
{
    if (ev.Error == null)
    {
        FileStream file_stream = dialog.File.OpenRead();
        byte[] image_buffer = new byte[4096];
        int bytes_read = 0;

        if (file_stream != null)
        {
            while ((bytes_read = file_stream.Read(image_buffer, 0,
            image_buffer.Length)) > 0)
                ev.Result.Write(image_buffer, 0, bytes_read);

            file_stream.Close();
            ev.Result.Close();
        }
    }
};
```

图片上传完成后，您还需要确保 measurement_images 表已更新，以反映分配给所选条目日期的新图片。这要求您使用先前加载的当前 DomainContext，并将更改提交到 MeasurementImages 实体列表。

```csharp
context.MeasurementImages.Add(new MeasurementImage
{
    entry_date = Globals.SelectedDate,
    user_id = Globals.CurrentUser.id,
    file_name = finalFileName
});
context.SubmitChanges();
```

最后，是时候实际更新当前正在向用户显示的图片了。由于图片都将位于 Web 服务器的 UploadedImages 目录中，您应该能够简单地创建一个指向正确 URI 的新 BitmapImage 对象，并将 Image 控件的 Source 属性设置为新的 BitmapImage。在创建 URI 之前，您应该设置条件编译语句，以确保在调试期间将 URI 设置为 localhost:port 地址，而在创建发布模式构建时，URI 将指向生产环境 FitnessTrackerPlus 地址。

```csharp
BitmapImage updatedImage = null;
#if DEBUG
    updatedImage = new BitmapImage(new
    Uri(String.Format("http://localhost:1154/UploadedImages/{0}",
    finalFileName), UriKind.Absolute));
#else
    updatedImage = new BitmapImage(new
    Uri(String.Format("http://fitnesstrackerplus.com/UploadedImages/{0}",
    finalFileName), UriKind.Absolute));
#endif
CurrentImage.Source = updatedImage;
```

之前的代码还有一个最后的问题。如果用户选择了某个日期并错误上传了错误的图片文件，他或她可以轻松单击“更新图片”按钮上传另一张图片。不幸的是，只会再次显示之前上传的图片。这是因为在上传第二张图片时，您没有更改文件名。由于文件名未更改，Silverlight 会自行缓存之前的图片。只有完全刷新浏览器似乎才能解决这个问题。幸运的是，您在代码中还可以做些其他事情来帮助解决这种情况。BitmapImage 对象公开了一个 CreateOptions 属性，它实际上允许您操作图片使用的默认缓存机制。因此，在设置 CurrentImage 控件的 Source 属性之前再添加一行代码，您就可以确保最后上传的图片始终是显示的图片。

```
// This is necessary to ensure that Silverlight refreshes the image even though
// the file name remains the same
updatedImage.CreateOptions = BitmapCreateOptions.IgnoreImageCache;
CurrentImage.Source = updatedImage;
```

### 代码片段 MeasurementLog.xaml.cs

还需要注意的一点是：虽然您在 DomainDataSource 上设置了 ControlParameter 以处理当用户从 GlobalCalendar 控件选择新日期时刷新测量日志条目，但您没有设置机制来同时刷新 CurrentImage 控件。SelectionChanged 事件处理程序中的以下代码确保为新选定的日期显示最新图片。

```
Calendar.SelectedDatesChanged += (se, ev) =>
    {
        if (Calendar.SelectedDate.HasValue)
        {
            Globals.SelectedDate = Calendar.SelectedDate.Value;
            LoadCurrentImage();
        }
    };
```

```
private void LoadCurrentImage()
{
    context.Load<MeasurementImage>(context.GetMeasurementImageQuery(
        Globals.CurrentUser.Id, Globals.SelectedDate),
        MergeOption.OverwriteCurrentValues, (ImageLoaded) =>
    {
        if (!ImageLoaded.HasError)
        {
            IEnumerator<MeasurementImage> enumerator =
            ImageLoaded.Entities.GetEnumerator();
            enumerator.MoveNext();
            MeasurementImage image = enumerator.Current;
            if (image != null)
            {
                BitmapImage updatedImage = null;
                #if DEBUG
                updatedImage = new BitmapImage(new
                    Uri(String.Format("http://localhost:1154/UploadedImages/{0}*",
                    image.file_name), UriKind.Absolute));
                #else
                updatedImage = new BitmapImage(new
                    Uri(String.Format("http://fitnesstrackerplus.com/UploadedImages/{0}*",
                    image.file_name), UriKind.Absolute));
                #endif
                updatedImage.CreateOptions =
                BitmapCreateOptions.IgnoreImageCache;
            }
        }
    });
}
```



```
CurrentImage.Source = updatedImage;
)
else
    CurrentImage.Source = new BitmapImage(new
    Uri("/Images/image_unavailable.png", UriKind.Relative));
}
else
    CurrentImage.Source = new BitmapImage(new Uri("/Images/
    image_unavailable.png", UriKind.Relative));
}, null);
)
```

代码片段 MeasurementLog.xaml.cs

在完成图像处理代码后，您现在只需添加负责在更新需要计算器的度量时显示计算器插件的代码即可。为此，您需要找到一种方法，将度量名称列中使用的 TextBlock 控件更改为 HyperlinkButton 控件，以便用户有可点击的内容来触发计算器的显示。要进行此切换，唯一的方法是为 DataGrid 控件的 LoadingRow 事件创建一个新的事件处理程序。在以下代码中，会检查当前度量日志条目，看是否有关联的计算器控件。如果有，则会创建一个带有单击事件处理程序的新 HyperlinkButton 控件，该处理程序将显示一个包含相应计算器控件的新模态 ChildWindow。

![](img/48bd489c833bd759ce4dd6ba5f9656fe_327_0.png)

```
private void MeasurementLogGrid_LoadingRow(object sender, DataGridRowEventArgs e)
{
    MeasurementLogEntry entry = e.Row.DataContext as MeasurementLogEntry;

    // if this entry has a valid calculator associated then change the TextBlock
    // to a HyperlinkButton that when clicked will use the Activator object to
    // dynamically create the appropriate calculator plug-in

    if (entry.Measurement.MeasurementCalculators.Count > 0)
    {
        TextBlock measurementName = MeasurementLogGrid.Columns[0].
        GetCellContent(e.Row) as TextBlock;

        if (measurementName != null)
        {
            DataGridCell cell = measurementName.Parent as DataGridCell;
            HyperlinkButton calculatorLink = new HyperlinkButton();
            calculatorLink.Content = entry.Measurement.measurement_name;

            // Replace the TextBlock with the HyperlinkButton control
            cell.Content = calculatorLink;
        }
    }
}
```

要动态创建计算器插件的实例，您需要使用静态 Activator 类及其 CreateInstance 方法。CreateInstance 将 Type 对象作为其参数，而目前您只有类型字符串。别担心——静态 Type 类有一个 GetType 方法，它（出乎意料地）接受字符串。但是请记住，您需要创建 IMeasurementCalculator 接口的实例，以便挂钩控件的 CalculationComplete 事件并更新所选度量日志条目的值。所有这些都应在新创建的 HyperlinkButton 控件的单击事件处理程序中进行。以下代码显示了此事件处理程序的实现。

![](img/48bd489c833bd759ce4dd6ba5f9656fe_328_0.png)

```
calculatorLink.Click += (s, ev) =>
{
    ChildWindow modalWindow = new ChildWindow();
    IMeasurementCalculator calc =
    Activator.CreateInstance(Type.GetType(String.Format("FitnessTrackerPlus.Views.MeasurementCalculators.{0}", entry.MeasurementCalculator.type_name)))
    as IMeasurementCalculator;

    calc.CalculationCancelled += (se, eve) => { modalWindow.Close(); };
    calc.CalculationComplete += (se, eve) =>
    {
        modalWindow.Close();

        entry.value = calc.CalculatedValue;
        context.SubmitChanges();
    };

    modalWindow.Title = String.Format("{0} Calculator",
    entry.Measurement.measurement_name);
    modalWindow.Content = calc;
    modalWindow.Show();
};
```

代码片段 MeasurementLog.xaml.cs

## 计算器控件

FitnessTrackerPlus 的此版本提供了一个计算器插件控件，以帮助用户计算 BMI。该计算方法非常普遍，可以在大多数健身书籍中找到，也可以在 Wikipedia 或许多其他健身网站上在线查找。当然，实际的计算方程式虽然有趣，但并非本主题的主要焦点。相反，本节将重点介绍用户界面，以及 IMeasurementCalculator 实现，这些是代码后台正确创建和使用插件控件及其计算值所必需的。

## 计算身体质量指数

在代码后台逻辑中，您使用了 Activator 类来创建相应计算器控件的实例，且所有计算器类型字符串均以 FitnessTrackerPlus.Views.Measurement.Calculators 开头。因此，您应计划将新计算器控件添加到 Views.Measurement.Calculators 文件夹，IMeasurementCalculator 接口类目前当然就位于该文件夹中。对于此控件，您应向该文件夹添加一个名为 BodyMassIndexCalculator 的新 UserControl。此计算器要求用户以标准单位或公制单位输入身高和体重。在以下 XAML 代码中，使用 DataForm 控件生成实际用户界面。虽然您不是使用 WCF RIA Services 返回的实体，但请注意，您仍然可以使用 DataForm 并手动添加适当的表单标签，以帮助引导用户完成数据输入过程。清单 7-1 显示了 BodyMassIndexCalculator 控件所需的 XAML 代码。

```
LISTING 7-1: BodyMassIndexCalculator.xaml

<UserControl x:Class="FitnessTrackerPlus.Views.Measurement.Calculators.BodyMassIndexCalculator"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    xmlns:data_form_clr="clr-namespace:System.Windows.Controls;assembly=System.Windows.Controls.Data.DataForm.Toolkit">
    <UserControl.Resources>
        <Style x:Key="BodyMassIndexFormStyle"
            TargetType="data_form:DataForm">
            <Setter Property="AutoEdit" Value="True" />
            <Setter Property="AutoGenerateFields" Value="False" />
            <Setter Property="Foreground" Value="#FF000000" />
        </Style>
        <Style x:Key="SmallTextBoxStyle" TargetType="TextBox">
            <Setter Property="FontSize" Value="10" />
            <Setter Property="TextAlignment" Value="Center" />
            <Setter Property="Width" Value="60" />
        </Style>
    </UserControl.Resources>
    <data_form:DataForm x:Name="BodyMassIndex" Style="{StaticResource BodyMassIndexFormStyle}"
        <data_form:DataForm.EditTemplate>
        <DataTemplate>
        <StackPanel>
        <data_form:DataField Label="Unit of Measure">
            <ComboBox x:Name="Units">
                <ComboBoxItem Content="Standard (lbs, in)" />
                <ComboBoxItem Content="Metric (kg, cm)" />
            </ComboBox>
        </data_form:DataField>
        <data_form:DataField>
            <data_form:DataField Label="Height">
                <TextBox x:Name="HeightText"
                    Text="{Binding Path=Height, Mode=TwoWay}" Style="{StaticResource SmallTextBoxStyle}" />
            </data_form:DataField>
        </data_form:DataField>
        <data_form:DataField>
            <data_form:DataField Label="Weight">
                <TextBox x:Name="WeightText"
                    Text="{Binding Path=Weight, Mode=TwoWay}" Style="{StaticResource SmallTextBoxStyle}" />
            </data_form:DataField>
        </data_form:DataField>
</StackPanel>
</DataTemplate>
</data_form:DataForm.EditTemplate>
</data_form:DataForm>
</UserControl>
```

如果您在想是否可以在不使用 WCF RIA Services 实体的情况下仍然获得 DataForm 验证的好处，那么请放心。正如您很快将看到的，您可以轻松地将 DataForm 的 CurrentItem 属性设置为任何自定义类，并仍然使用通常在 WCF RIA Services 元数据文件中提供的验证规则和数据注释。因为您不是使用从 WCF RIA Services 公开的任何现有实体，所以您需要先在代码后台文件中创建一个名为 BodyMassIndexParams 的新类。此类将保存 DataForm 中的控件将绑定到的 Height 和 Weight 属性。通过为 System.ComponentModel.DataAnnotations 命名空间添加语句，您可以轻松地向这两个属性添加验证特性。

![](img/48bd489c833bd759ce4dd6ba5f9656fe_330_0.png)

```
public class BodyMassIndexParams
{
    [Required]
    [Display(Name="Height")]
    public double? Height { get; set; }

    [Required]
    [Display(Name = "Weight")]
    public double? Weight { get; set; }
}
```

代码片段 BodyMassIndexCalculator.xaml.cs

现在您有了一个用于保存绑定值的类，可以在 Loaded 事件处理程序中将 DataForm 的 CurrentItem 属性设置为 BodyMassIndexParams 的新空实例。

![](img/48bd489c833bd759ce4dd6ba5f9656fe_330_1.png)

```
Loaded += (s, e) =>
{
    BodyMassIndexEditor.CommandButtonsVisibility =
    DataFormCommandButtonsVisibility.Commit |
    DataFormCommandButtonsVisibility.Cancel;
    BodyMassIndexEditor.EditEnd += new
    EventHandler<BodyMassIndexEditor.EndEditEventArgs>(BodyMassIndexForm_EditEnded);
    BodyMassIndexEditor.CurrentItem = new BodyMassIndexParams
    {
        Height = null,
        Weight = null
    };
};
```

代码片段 BodyMassIndexCalculator.xaml.cs

如前所述，度量日志页面的代码后台依赖于仅使用 IMeasurementCalculator 对象来实际更新数据库中的值。BodyMassIndexCalculator 类需要实现所需的属性和事件，以便插件能够正常工作。





```
#region IMeasurementCalculator Members
    public event EventHandler CalculationComplete;
    public event EventHandler CalculationCancelled;

    public double CalculatedValue { get; set; }

#endregion
```

代码片段 BodyMassIndexCalculator.xaml.cs

此控件的最后一步是实际计算 BMI 并触发 CalculationComplete 事件，以便测量日志页面可以使用 BodyMassIndexCalculator 控件的 CalculatedValue 属性更新所选的测量日志条目。

```
private void BodyMassIndexForm_EditEnded(object sender,
    DataFormEditEndedEventArgs e)
{
    ComboBox units = BodyMassIndexForm.FindNameInContent("Units") as ComboBox;
    TextBox heightText = BodyMassIndexForm.FindNameInContent("HeightText") as TextBox;
    TextBox weightText = BodyMassIndexForm.FindNameInContent("WeightText") as TextBox;

    if (e.EditAction == DataFormEditAction.Cancel & CalculationCancelled != null)
        CalculationCancelled(this, null);
    else
    {
        // Calculate the approx body mass index formula is kg / m2
        // convert lbs to kg and ft to m if necessary first
        double weightValue = Convert.ToDouble(weightText.Text);
        double heightValue = Convert.ToDouble(heightText.Text);

        if (units.SelectedItem as ComboBoxItem).Content.ToString() ==
            "Standard (lbs, in)")
        {
            heightValue *= 0.305;
            weightValue *= 0.454;
        }

        // Body Mass Index is usually represented as an integer so
        // cast the result
        CalculatedValue = (int)(weightValue / Math.Pow(heightValue, 2));

        if (CalculationComplete != null)
            CalculationComplete(this, null);
    }
}
```

代码片段 BodyMassIndexCalculator.xaml.cs

完成此步骤后，您将拥有一种简便的方式来协助用户计算其 BodyMassIndex 值，而无需强制他们离开网站。图 7-6 展示了 BodyMassIndex 计算器的实际运行情况。

![](img/48bd489c833bd759ce4dd6ba5f9656fe_332_0.png)

图 7-6

## 摘要

好了，终于完成了！您现在已完成所有三个主要的数据录入屏幕。FitnessTrackerPlus 终于真正开始像一个更加精美的业务应用程序了。您已了解如何使用一些较新的控件，例如 DomainDataSource、GlobalCalendar 和 DataForm。您已了解如何使用新的 WCF RIA 服务和元数据功能，为生成的 LINQ to SQL 实体提供带有客户端验证的 CRUD 操作。您还了解了如何通过使用静态 Activator 类和基于接口的编程，为健身计算器创建基本插件系统。现在，所有必需的数据录入屏幕均已完成，是时候返回并完成那个仪表板屏幕了，因为您现在有实际数据可供使用。

## 未竟之事

### 完成仪表板页面

在所有数据录入页面完成后，是时候将注意力重新转回到欢迎已登录应用程序的用户的仪表板页面了。此时，在登录应用程序后，用户会看到一个包含多个摘要控件的仪表板页面，但这些控件目前背后没有任何功能。当然，网站公告是可用的，但页面的其余部分对用户没有任何价值。

有人可能会认为，这些摘要页面本应在原始仪表板实现期间完成，但我认为，在您创建出实际允许创建日志条目的页面之前，很难为控件添加任何真正的功能。本章将引导您完成每个摘要控件的创建，并以拍摄网站主页的截图作为结尾，该主页目前仍是空白。在本章中，您将了解如何从 WCF RIA Services 平台公开自定义类型，即使它们未使用 LINQ to SQL 代码生成器生成。您还将了解 Silverlight 的一些重要新增功能，例如 Silverlight 工具包中提供的新图表功能。

最后，由于本章标题为“未竟之事”，您将向日志页面添加一项重要的业务应用功能——打印。自 Silverlight 首次发布以来，最受欢迎的功能莫过于一种不依赖默认浏览器打印功能的打印功能。现在，借助 Silverlight 4，开发人员终于拥有一个作为运行时一部分的简单打印接口。在本章中，您将了解将此新打印功能添加到食物、运动和测量日志页面是多么容易，以便用户可以打印各种 DataGrid 控件中的数据。由于您已经为这些 DataGrid 控件开发并附加了右键上下文菜单，因此添加打印选项也不应该太困难。

## 问题

一旦用户登录 FitnessTrackerPlus，他们首先看到的是仪表板页面。从仪表板页面，用户需要访问网站公告以及当天已记录条目的摘要信息。大多数网站都提供某种仪表板功能，包括基本摘要信息以及图表控件，以改善页面的外观和感觉，并快速向用户提供重要数据点的可视化概览。此前，您为食物、运动和 MeasurementSummary 控件创建了占位符控件。现在，所有日志页面均已完全功能，是时候梳理摘要控件的一些细节了。

页面上的每个摘要控件都应让用户快速了解在三个健身领域中当前每日进度的情况。实现此目标的最佳方法之一是使用图表。在早期版本的 Silverlight 中，您不得不求助于可能昂贵的第三方图表库和组件。现在，借助 Silverlight 工具包的最新版本，您可以使用完全免费且功能强大的图表解决方案。您应该找到一种方法，将一些可用图表融入到营养和 ExerciseSummary 控件中。至于测量摘要控件，您可能提供的最有用的信息是用户的最后记录测量值以及最新的图像。由于此控件空间有限，您可以专注于显示适用于所有用户的标准测量的最后记录条目。挑战在于，您需要编写适当的 LINQ 查询来检索每个标准测量的最后记录测量值。您还需要考虑某些测量可能没有记录值的情况。

本章需要解决的另一个问题，可能是您面临的最简单的问题，具体取决于您同时按下 Alt 和 Print Screen 键的能力。即使是艺术细胞最欠缺的开发人员，也应该能毫无问题地截取屏幕截图。所需要的只是在其中一个日志页面上输入一些数据，然后使用好老的 Microsoft 画图工具。

在第 3 章中，您为屏幕截图创建了一个占位符，因此在获取截图后，应将其放置在那里。请记住，当用户到达主登录页面时，此屏幕截图将是他们首先看到的内容。虽然这听起来可能不公平，但大多数互联网用户都会以封面（在此例中为网站）来评判一本书，如果屏幕截图不能很好地代表网站，那么大多数用户会立即离开并寻找您的竞争对手。任何人都可以截取屏幕截图，但您必须确保是正确的截图。尽管这项任务看起来平凡且不重要，但它对于确保您的登录页面看起来专业且经过深思熟虑至关重要。

最后，为确保应用程序具有类似于传统业务应用程序的功能，您还需要为各日志页面中的所有 DataGrid 控件添加打印支持。用户应能够右键单击任何 DataGrid 并选择“打印条目”选项，以获取其食物、运动和测量日志条目的打印副本。

## 设计

本章的“设计”部分分为三个主要领域——每个需要创建的摘要控件各一个。再次，我将使用相同的设计和解决方案公式，将组件分解为关于用户界面、数据库，



数据访问、业务逻辑，最后是用户界面代码隐藏逻辑。首先是每日 FoodSummary 控件。

## 食物摘要

使用当天食物日志中已创建的食物日志条目列表，FoodSummary 控件应向用户显示已消耗主要营养素的快速可视化概览。您可以在此显示许多不同的内容。最明显的选择之一将是迄今为止消耗的总卡路里数。除了卡路里数之外，您可能还应该显示一些单独的营养素总量。由于您正在尝试为每个摘要控件创建仪表板外观和感觉，因此需要在每个摘要中包含某种图表控件。用户将已经能够查看给定日期消耗的总卡路里数，但他们可能会想知道所有这些卡路里来自何处。通过提供各种卡路里来源的饼图，用户将拥有一个良好的可视化工具，以查看其食物日志中的每种食物对总卡路里数的贡献有多少。

### 用户界面

在为 FoodSummary 设计用户界面时，您需要同时包含基于文本的营养素总量列表和一个图表，该图表显示各种食物来源迄今为止如何添加到食物日志中，以及每种食物负责的卡路里数。对于此控件，您希望将基于文本的值和伴随图表与文本值并排显示，仅占用所需的空间，而饼图占用剩余的可用空间。至于基于文本的列表，您应计划以类似于表 8-1 的格式显示数据：

| 数据 | 值 |
|---|---|
| 消耗的总卡路里 | 1,200 |
| 脂肪 | 30 |
| 碳水化合物 | 100 |
| 蛋白质 | 40 |
| 糖 | 100 |
| 胆固醇 | 230 |

对于饼图，您需要业务逻辑层遍历给定日期的完整食物日志条目列表，并返回已记录的食物以及该食物所代表的总消耗卡路里百分比。虽然计算非常简单，但您仍应确保在业务逻辑层中完成，以便用户界面只需使用该数据来绘制饼图。如前所述，饼图的每个切片将代表食物日志中输入的一种食物，饼图切片的大小将取决于给定食物所代表的总消耗卡路里百分比。

### 数据库、数据访问

这两个领域不需要额外工作。计算所需值所需的全部内容是当前的食物日志条目列表，该列表已从现有数据库表和 LINQ to SQL 类中可用。

### 业务逻辑

对于业务逻辑层，您需要修改现有的 FoodService 类，以返回用户界面可用于显示食物日志中项目的营养值和卡路里百分比的对象。显示文本值和饼图所需的一切都应封装到 FoodService 可返回的新业务对象中。理想情况下，用户界面应能够调用名为 GetDailyFoodSummary 的新方法，该方法将返回 DailyFoodSummary 对象，该对象包含消耗的总卡路里、营养值总量，以及每种食物的列表及其所代表的总消耗卡路里百分比。由于数据库中没有 DailySummary 表，此类不会由 LINQ to SQL 类代码生成器自动生成。相反，您需要创建一个新实体类，并指示 WCF RIA Services 框架使其可用于客户端。如您将在“解决方案”部分看到的，仅因为您的 DomainService 扩展了 LinqToSqlDomainService 类，并不意味着您必然局限于使用现有 LINQ to SQL 代码生成工具生成的那些类。

### 用户界面代码隐藏

在 FoodSummary 的代码隐藏中，唯一真正需要进行的操作是从 FoodService 检索 DailyFoodSummary 并显示其信息。最初的想法可能是直接将该逻辑放在 Loaded 事件中，就像您为许多其他控件初始化任务所做的那样。但是，用户完全有可能，而且很可能会离开仪表板，在食物日志中创建新条目，然后返回此仪表板页面，期望看到更新的信息。不幸的是，如果将所有逻辑都放在 Loaded 事件中，用户仍将看到旧数据，因为 Loaded 事件在此事件序列中仅触发一次。由于这不是 FoodSummary 控件特有的问题，您需要设计一个解决方案，为父级仪表板页面提供一种机制来触发所有三个摘要控件的数据刷新。再次，这似乎是使用基于接口编程的绝佳机会，因为仪表板页面不需要知道它正在尝试刷新的摘要控件的任何详细信息，只需知道它确实是一个摘要控件。在“解决方案”部分，您将构建一个带有一个名为 RefreshSummary 的方法的 ISummaryControl 接口。三个摘要控件中的每一个都需要实现此接口，并在仪表板页面调用 RefreshSummary 方法时刷新其数据。

## 运动摘要

ExerciseSummary 控件将负责显示用户当天燃烧了多少卡路里。此时，用户已知晓消耗了多少卡路里以及这些卡路里的来源。ExerciseSummary 将快速向用户显示他们是否成功燃烧了所有这些卡路里，并还将向他们显示哪些运动在燃烧这些卡路里方面最有效。与 FoodSummary 控件一样，此控件将同时显示卡路里数据的基于文本的表示以及图表控件，以显示哪些运动负责燃烧卡路里。但是，对于此控件，您将使用水平条形图，而不是使用饼图来提供数据可视化。

### 用户界面

ExerciseSummary 控件的用户界面将与为 FoodSummary 控件设计的界面非常相似。您再次应指望将一些 TextBlock 控件与 Chart 控件并排放置。在实现这种布局时，您无疑会发现 Grid 控件在控件布局方面提供了最大的灵活性。Grid 控件还提供了确保 TextBlock 控件列表仅占用实际所需空间，同时确保 Chart 控件占用剩余可用空间的唯一方法之一。TextBlock 控件列表的格式也将模仿为 FoodSummary 控件完成的工作，并且需要显示燃烧的总卡路里，以及来自有氧运动、重量训练和其他活动的燃烧卡路里。表 8-2 给出了 TextBlock 控件完成后应有的示例：

| 控件 | 值 |
|---|---|
| 燃烧的总卡路里 | 1,200 |
| 有氧运动 | 500 |
| 重量训练 | 200 |
| 其他活动 | 500 |

对于水平条形图，您应期望从 ExerciseService 获得一个 DailyExerciseSummary 对象，用户界面将使用它来创建图表。图表上的每个条形应既表示所执行的运动，也表示燃烧的总卡路里数。

### 数据库、数据访问

开发 ExerciseSummary 控件不需要新的数据库表或 LINQ to SQL 类。就像您为 FoodSummary 所做的那样，您将使用之前创建的 ExerciseService 中可用的现有数据库表和生成的 LINQ to SQL 类。





## 业务逻辑

就像你为 FoodSummary 控件所做的那样，你需要修改 ExerciseService，其中包括添加一个返回摘要信息的方法和一个用于保存各种摘要数据的类。在此情况下，你应该创建一个名为 GetDailyExerciseSummary 的方法，它将检索已添加到运动日志的当前运动列表。一旦检索到日志条目列表，该方法既需要计算消耗的总卡路里数，也需要使用单个运动列表及其每个运动消耗的卡路里数来填充 DailyExerciseSummary 对象。

## 用户界面代码隐藏

ExerciseSummary 控件将实现 ISummaryControl 接口，因此将在 RefreshSummary 方法中执行大部分计算逻辑。在此方法中，你首先需要从 ExerciseService 检索摘要数据，然后使用这些数据来填充 TextBlock 控件和水平条形图。你应该能够将检索方法的结果绑定到控件本身的 DataContext 属性，并在 TextBlock 控件中使用绑定表达式来显示数据。

## 测量摘要

MeasurementSummary 控件将向用户展示其最新测量值的快速概览。该控件仅负责显示所有用户可用的标准测量值列表，以及这些测量值的最新记录值。除了标准测量值列表外，还将显示最后记录的用户图像。该控件上不会有任何图表，因为其主要目的只是提供用户最新测量值的快速摘要。

## 用户界面

MeasurementSummary 控件的用户界面将由一组设置了绑定表达式的 TextBlock 控件组成，用于显示测量值。再次假设，已从业务逻辑层检索到 DailyMeasurementSummary 对象，并且其属性可用于数据绑定。与之前的摘要控件一样，TextBlock 控件只会占用整体用户界面的一部分。与 TextBlock 控件并排的是用户最近更新的图像。如果用户未上传任何图像，则将显示默认的“图像不可用”图像来替代。由于没有其他图表控件，这将是一个相当简单的用户界面。

## 数据库，数据访问

开发 MeasurementSummary 控件不需要新的数据库表或 LINQ to SQL 类。就像你对待之前的摘要控件一样，你将使用之前在本书中创建的 MeasurementService 中可用的现有数据库表和生成的 LINQ to SQL 类。

## 业务逻辑

MeasurementSummary 控件的业务逻辑层遵循之前摘要控件的路径。再次，你需要创建一个名为 DailyMeasurementSummary 的额外业务对象，并且还必须向 MeasurementService 类添加一个检索此每日摘要的 ServiceOperation。最难的部分是找出必要的适当 LINQ 语句，以确保仅为每个标准测量值返回最近记录的值。如你在解决方案中将看到的，LINQ 语法支持广泛的选项，如果它有针对传统 T-SQL 的语句，那么很可能有一个相关的 LINQ 选项来模仿该行为。

## 用户界面代码隐藏

MeasurementSummary 控件的用户界面代码隐藏应该相当简单。与其他摘要控件一样，这个控件也将实现 ISummaryControl 接口，并且所有逻辑都将在 RefreshSummary 方法中执行。你在这里需要做的就是调用 MeasurementService 的 GetDailyMeasurementSummary 方法，并将返回的 DailyMeasurementSummary 对象绑定到整体 MeasurementSummary 控件的 DataContext 属性。这确保所有标准测量 TextBlock 控件显示正确信息。最后，你需要从 DailyMeasurementSummary 对象中提取最新图像 URL，并确保 Image 控件的 Source 属性相应设置。不要忘记包含你在上一章中看到的附加代码，以防止 Silverlight 缓存图像，因为用户完全有可能会在测量日志中上传新图像，然后返回此仪表板期望看到新图像；如果没有该附加代码，用户只会看到之前下载的图像。

## 打印支持

本章最后要关注的领域是回头更新右键上下文菜单，以包含各种 DataGrid 控件的打印支持。“解决方案”部分向你展示，Silverlight 中的打印非常简单，不需要太多代码。基本上，编程接口允许你将在 XAML 中声明的几乎任何 UIElement 或控件直接发送到打印机。截至目前，除了直接将所需控件发送到打印机之外，没有太多格式选项，但你可以做一些基本的事情，例如将内容拉伸以适应纸张上的可用空间。在本章中，你将看到如何专门为食物日志页面添加打印支持。由于打印要求涵盖运动和测量日志页面，你可以轻松参考可用示例代码来查看那些实现，它们实际上与食物日志页面的实现差别不大。

## 解决方案

在本章的解决方案中，你将完成仪表板页面上三个摘要控件的实现，并为现有的 DataGrid 控件添加打印支持。此外，你最终将截取数据输入过程的屏幕截图，并将其放置在 FitnessTrackerPlus 主启动页面上。在转向下一个主要功能（即公共日志）之前，你需要将所有这些细节处理完毕。该解决方案包括如何使用 Silverlight Toolkit 的 Chart 控件的详细信息，以及如何从 DomainService 类中公开自定义实体，即使它们不是使用 LINQ to SQL 代码生成器生成的。使用 Chart 控件时，你将看到使用自定义控件模板自定义图表外观是多么容易。在此情况下，你将创建一个控件模板，重新定位图例和标题区域，以更好地适应各个摘要控件中的可用屏幕区域。

## 食物摘要

首先要处理的控件是 FoodSummary 控件。该控件的设计要求使用一些 TextBlock 控件来显示消耗的总卡路里以及几种重要营养素的总量。最后，饼图将显示用户制作的所有单独食物条目，以及与这些食物相关的各种卡路里计数。每个饼图切片将代表添加到当前食物日志的食物项；当用户将鼠标悬停在给定饼图切片上时，与该食物相关的总卡路里将出现。

## 用户界面

为了在摘要控件可用空间中同时提供 TextBlock 字段和饼图，你需要一个容器来承载这两个组件，并为两个可视元素分配适当的空间。你可以使用 Orientation 属性设置为 Horizontal 的 StackPanel 来对齐 TextBlock 控件和饼图，使其填满控件上的可用空间。缺点是，你无法很好地控制分配给饼图与 TextBlock 控件的空间比例。你将不得不通过在两个元素上设置 Alignment 和 Margin 属性的混乱组合来获得所需的外观。相反，你应该使用 Grid 控件，它以这种方式分割可用区域：包含 TextBlock 控件的列仅使用正确显示所需的空间；而包含 Chart 控件的列则占用摘要控件中所有剩余的可用空间。当你需要固定宽度列和需要占用所有剩余可用空间的列相结合时，Grid 控件非常有用。以下 XAML 代码显示了将承载 TextBlock 和 Chart 控件的 FoodSummary 控件容器。

![](img/48bd489c833bd759ce4dd6ba5f9656fe_341_0.png)

```
<Border Style="{StaticResource SummaryBorderStyle}">
  <StackPanel Style="{StaticResource SummaryStackPanelStyle}">
    <Border Style="{StaticResource SummaryHeaderBorderStyle}">
      <TextBlock Style="{StaticResource FoodSummaryHeaderTextStyle}" />
    </Border>
    <Grid>
      <Grid.RowDefinitions>
        <RowDefinition />
      </Grid.RowDefinitions>
      <Grid.ColumnDefinitions>
        <Grid.ColumnDefinition Width="Auto" />
        <ColumnDefinition Width="*" />
      </Grid.ColumnDefinitions>
    <StackPanel Grid.Column="0" Style="{StaticResource
```



```
```xml
SummaryTextStackPanelStyle">
    <!-- TextBlock controls will be hosted here -->
    </StackPanel>
    <Grid>
        <!-- Chart control will go here and be assigned to Grid.Column="1" -->
    </Grid>
</Border>
```
代码片段 FoodSummary.xaml

可以看出，这种容器结构为 TextBlock 和 Chart 控件分配了适当的空间，因此当你开始开发 ExerciseSummary 控件时，大概也可以采用同样的技术。

接下来，你将着手处理固定的 TextBlock 控件。Silverlight 数据绑定的一个好处是，你可以轻松设置整个用户控件的 DataContext 属性，数据将完全可供任何希望使用它的子控件访问。这使得将各种 TextBlock 控件的 Binding 属性设置为从父级 UserControl 的 DataContext 属性中可用的值变得很容易。在以下代码中，每个 TextBlock 控件都绑定到相应的 DailyFoodSummary 属性，而 Converter 格式化要显示的字符串。

![](img/48bd489c833bd759ce4dd6ba5f9656fe_342_0.png)

```
```xml
<Style x:Key="IndentedSummaryTextStyle" BasedOn="{StaticResource SummaryTextStyle}" TargetType="TextBlock">
    <Setter Property="TextAlignment" Value="Right" />
    <Setter Property="FontWeight" Value="Normal" />
</Style>
<StackPanel Grid.Column="0" Style="{StaticResource SummaryTextStackPanelStyle}">
    <TextBlock Text="{Binding Path=total_calories, Converter={StaticResource SummaryConverter}, ConverterParameter='Total Calories Consumed: {0}'}" Style="{StaticResource SummaryTextStyle}" />
    <TextBlock Text="{Binding Path=total_fat, Converter={StaticResource SummaryConverter}, ConverterParameter='Fat: {0}g'}" Style="{StaticResource IndentedSummaryTextStyle}" />
    <TextBlock Text="{Binding Path=total_carbohydrate, Converter={StaticResource SummaryConverter}, ConverterParameter='Carbohydrate: {0}g'}" Style="{StaticResource IndentedSummaryTextStyle}" />
    <TextBlock Text="{Binding Path=total_protein, Converter={StaticResource SummaryConverter}, ConverterParameter='Protein: {0}g'}" Style="{StaticResource IndentedSummaryTextStyle}" />
</StackPanel>
```
代码片段 FoodSummary.xaml

所有 TextBlock 控件都使用你之前创建的现有 SummaryConverter 类，该类负责将原始数据值转换为分配给 ConverterParameter 属性的格式化字符串。TextBlock 控件完成后，是时候深入研究你将在食物和 ExerciseSummary 控件中使用的图表组件了。在深入 FoodSummary 饼图的细节之前，最好先快速介绍一下 Silverlight Toolkit 的图表组件，并向你展示如何快速开始使用 Chart 控件的简单示例。

## 使用 Silverlight Toolkit 进行图表绘制

随着 Silverlight Toolkit 的每次修订，可用图表功能都会得到许多增强。它现在已经发展到能够将易用性与强大的可视化功能成功融合，为你的应用程序提供一个出色的、最重要的是免费的图表解决方案。一旦你看到启动和运行一些图表需要多么少的代码，我相信你会同意，这远胜于过去各种第三方控件供应商提供的某些极其复杂的图表解决方案。

要开始使用工具包的图表功能，首先需要在 Silverlight 项目中添加对 System.Windows.Controls.DataVisualization 库的引用。使用此工具包创建图表通常涉及使用包含的 Chart 控件和相应的 Series 对象。唯一的例外是新的 TreeMap 图表。Series 对象不仅确定图表类型，还确定图表中绘制的实际数据值。工具包目前提供多种不同的图表类型。表 8-3 列出了所有可用的图表类型及其关联的系列和图像。

### 表 8-3：Silverlight Toolkit 中可用的图表类型

| 图表类型 | 系列对象 | 截图 |
|---|---|---|
| 区域图 | AreaSeries | 区域图 |
| 柱状图 | ColumnSeries | 柱状图 |
| 饼图 | PieSeries | 饼图：香蕉、冰淇淋、酸奶、鸡肉 |
| 条形图 | BarSeries | 条形图：鸡肉、酸奶、冰淇淋、香蕉 |
| 折线图 | LineSeries | 折线图：香蕉、冰淇淋、酸奶、鸡肉 |
| 散点图 | ScatterSeries | 散点图：香蕉、冰淇淋、酸奶、鸡肉 |
| 气泡图 | BubbleSeries | 气泡图 |
| 树形图 | N/A | 树形图 |

创建图表非常简单。

- 1. 添加以下命名空间声明：
  
  `xmlns:charting="clr-namespace:System.Windows.Controls.DataVisualization.Charting; assembly=System.Windows.Controls.DataVisualization.Toolkit"`

- 2. 将 Chart 控件拖放到 XAML 代码中。除了 Chart 控件外，你很可能还需要在图表的 XAML 中声明一个 Series 对象。对于此示例，创建一个快速饼图。以下是 Chart 控件及其关联 PieSeries 的 XAML 代码声明：
  
  PieSeries：
  
  ```
  <charting:Chart x:Name="PieChart" Title="Pie Chart" Width="350">
  <charting:Chart.Series>
  <charting:PieSeries ItemsSource="{Binding}" />
  </charting:Chart.Series>
  </charting:Chart>
  ```

- 3. 你可以用多种不同的方式为新图表设置数据点，但对于此示例，你将使用 `List<KeyValuePair>` 集合。在代码隐藏中，你可以将几种食物的卡路里值表示为 KeyValuePair 对象。
  
  ```
  List<KeyValuePair<string, int>> items = new List<KeyValuePair<string, int>>();
  items.Add(new KeyValuePair<string, int>("Banana", 180));
  items.Add(new KeyValuePair<string, int>("Ice Cream", 400));
  items.Add(new KeyValuePair<string, int>("Yogurt", 90));
  items.Add(new KeyValuePair<string, int>("Chicken", 200));
  ```
  代码片段 MainPage.xaml.cs 位于 ChartSample 项目中

- 4. 为了让 Chart 控件实际绘制饼图，你只需这样设置 Chart 控件的 DataContext 属性：
  
  PieChart.DataContext = items;

  代码片段 MainPage.xaml.cs

- 5. 使饼图正常工作所需的最后一件事是告诉系列，KeyValuePair 对象的哪一部分将代表饼图切片的实际数据值，哪一部分将代表被测量的项目。对于所有 Series 对象，这是通过设置 IndependentValuePath 和 DependentValuePath 属性来完成的，你可以安全地按以下方式定义它们。
  
  > IndependentValuePath 表示你正在测量的项目。在当前示例中，这是食物名称本身。
  > DependentValuePath 通常是绑定对象中表示正在跟踪的数据点的属性。同样，使用当前示例，DependentValuePath 是每种食物的实际卡路里值。
  > 通常情况下，如果你使用 KeyValuePair 对象的集合绑定到 Chart 控件，你几乎总是将 IndependentValuePath 设置为 Key 属性，将 DependentValuePath 设置为 Value 属性。

  以下是此示例饼图的 XAML 代码，其中 IndependentValuePath 和 DependentValuePath 分别设置为 Key 和 Value 属性。
  
  ```
  <charting:Chart x:Name="PieChart" Title="Pie Chart" Width="350">
      <charting:Chart.Series>
          <charting:PieSeries ItemsSource="{Binding}"
              DependentValuePath="Value"
              IndependentValuePath="Key" />
      </charting:Chart.Series>
  </charting:Chart>
  ```
  
  代码片段 MainPage.xaml 位于 ChartSample 项目中

- 6. 完成所有这些后，运行此简单示例将生成图 8-1 所示的饼图。

![](img/48bd489c833bd759ce4dd6ba5f9656fe_346_0.png)

图 8-1





万一业务需求发生变更，且你被指示改为显示柱状图而非饼图，你可以轻松复用相同数据，只需更改 Series 对象，即可生成如图 8-2 所示的柱状图。以下是实现此更改所需的 XAML 代码。

![](img/48bd489c833bd759ce4dd6ba5f9656fe_347_0.png)

## 图 8-2

![](img/48bd489c833bd759ce4dd6ba5f9656fe_347_1.png)

```
<charting:Chart x:Name="BarChart" Title="Bar Chart" Width="350">
    <charting:Chart.Series>
        <charting:BarSeries ItemsSource="{Binding}"
            DependentValuePath="Value"
            IndependentValuePath="Key" />
    </charting:Chart.Series>
</charting:Chart>
```

位于 ChartSample 项目中的代码片段 MainPage.xaml

## 继续用户界面

在快速绕道之后，是时候回到 FoodSummary 控件的用户界面了。既然你已经了解使用工具包的图表组件向 Silverlight 应用程序添加图表功能是多么容易，你现在将向 FoodSummary 添加一个图表，以显示来自脂肪、碳水化合物和蛋白质的消耗卡路里百分比。摘要控件中的屏幕空间有限，并且如前面的示例所示，Chart 控件默认包含标题和图例以及绘图区本身的空间。如果能从 Chart 控件中完全移除标题区域就好了，因为摘要控件中其实并不需要它。你实际上只想显示饼图及其图例区域。为了真正充分利用可用空间，你甚至可能希望将图例区域从绘图区旁边移动到实际图表绘图下方。要实现这一点，你基本上需要重写 Chart 控件的默认控件模板。

- 在 Expression Blend 中打开 Chart 控件并编辑控件模板的副本。
- 由于不假定你已安装 Blend，并且你一直尝试在 Visual Studio 中使用原始 XAML 编辑，一种替代且免费的方法涉及修改控件模板。

Blend 方案中其实没有什么是你自己无法完成的，所以打开一个新的资源管理器窗口，导航到工具包的安装位置；最可能是 C:\Program Files\Microsoft SDKs\Silverlight\v4.0\Toolkit\Nov09。然后进入 Source 目录并解压 source code.zip 文件。文件提取完成后，你应该有一个 Source code 文件夹可用。现在导航到 Controls.DataVisualization.Toolkit\Themes 目录。在此文件夹中，你会找到 generic.xaml 文件，其中包含 Chart 控件的默认控件模板。由于该文件中有大量 XAML 代码，你可能需要搜索，但最终你会找到 Chart 的默认模板。找到后，你只需要 Template 属性的 XAML 代码，它如下所示：

```
<Setter Property="Template">
<Setter.Value>
<ControlTemplate TargetType="charting:Chart">
<Border Background="{TemplateBinding Background}"
BorderBrush="{TemplateBinding BorderBrush}" BorderThickness="{TemplateBinding BorderThickness}"
Padding="10">
<Grid>
<Grid.RowDefinitions>
<RowDefinition Height="Auto" />
<RowDefinition Height="*" />
</Grid.RowDefinitions>
<datavis:Title Content="{TemplateBinding Title}"
Style="{TemplateBinding TitleStyle}" />
<!-- Use a nested Grid to avoid possible clipping behavior
resulting from ColumnSpan.Width=Auto -->
<Grid Grid.Row="1" Margin="0,15,0,15">
<Grid.ColumnDefinitions>
<ColumnDefinition Width="*" />
<ColumnDefinition Width="Auto" />
</Grid.ColumnDefinitions>
<datavis:Legend x:Name="Legend"
Grid.Column="1" Style="{TemplateBinding LegendStyle}" />
<chartingprimitives:EdgePanel x:Name="ChartArea"
Style="{TemplateBinding ChartAreaStyle}">
<Grid Canvas.ZIndex="-1" Style="{TemplateBinding PlotAreaStyle}" />
<Border Canvas.ZIndex="10"
BorderBrush="#FF919191" BorderThickness="1" />
</chartingprimitives:EdgePanel>
</Grid>
</Grid>
</ControlTemplate>
</Setter.Value>
</Setter>
```

从前面的代码可以看出，创建 Chart 控件并不涉及太多内容。当前目标是将图例重新显示在实际图表下方。图表本身包含在应用了名为 PlotAreaStyle 的自定义样式的 Grid 中。同样，此绘图区和图例包含在一个 Grid 控件中，该控件将 PlotAreaStyle 分配给左侧，将图例分配给右侧。要获得所需的效果，你只需修改 Grid 控件容器，将其更改为包含三行。第一行将包含标题，第二行包含 PlotAreaStyle，第三行包含图例。以下 XAML 代码显示了你将同时用于 FoodSummary 控件和 ExerciseSummary 控件图表的自定义 Chart 模板。

```
xmlns:charting.visuals="clr-namespace:System.Windows.Controls.DataVisualization;assembly=System.Windows.Controls.DataVisualization.Toolkit"
xmlns:charting.primitives="clr-namespace:System.Windows.Controls.DataVisualization.Charting.Primitives;assembly=System.Windows.Controls.DataVisualization.Toolkit"
<Style x:Key="FoodSummaryChartStyle" TargetType="charting:Chart">
<Setter Property="BorderThickness" Value="0" />
<Setter Property="Width" Value="150" />
<Setter Property="VerticalAlignment" Value="Top" />
<Setter Property="HorizontalAlignment" Value="Right" />
<Setter Property="Template">
<Setter.Value>
<ControlTemplate TargetType="charting:Chart">
<Border Background="{TemplateBinding Background}" BorderBrush="{TemplateBinding BorderBrush}" BorderThickness="{TemplateBinding BorderThickness}" Padding="{TemplateBinding Padding}">
<Grid>
<Grid.RowDefinitions>
<RowDefinition Height="Auto" />
<RowDefinition Height="*" />
<RowDefinition Height="Auto" />
</Grid.RowDefinitions>
<Grid.ColumnDefinitions>
<ColumnDefinition Width="*" />
<ColumnDefinition Width="Auto" />
</Grid.ColumnDefinitions>
<chartingprimitives:EdgePanel x:Name="ChartArea"
Style="{TemplateBinding ChartAreaStyle}" />
Title="{TemplateBinding LegendTitle}" Style="{StaticResource SummaryChartLegendStyle}" Margin="0,5,0,0" Grid.Row="2" />
</ControlTemplate>
</Setter.Value>
</Setter>
</Style>
```

代码片段 FoodSummary.xaml

定义了图表控件的自定义模板和 TextBlock 控件后，用户界面基本就完成了。

## 数据库与数据访问

如设计中所述，数据库和数据访问层不需要进一步工作。相反，你只需对先前创建的现有 FoodService 和 LINQ to SQL 实体进行修改即可。

## 业务逻辑

对于 FoodSummary 控件，业务逻辑层的讨论始于先前创建的现有 FoodService。你需要对服务进行多项修改，以向用户界面提供所需数据。用户界面需要一个新的自定义业务对象，其中包含消耗的总卡路里以及多种营养素总量。在此摘要对象中，最好还能包含饼图中的食物列表及关联的卡路里计数，但不幸的是，WCF .NET RIA Services 不支持返回嵌入的复杂类型列表。因此，你需要添加一个额外步骤来使所有这些正常工作。

执行以下步骤：

- 1. 创建所需的 DailyFoodSummary 类，用于保存消耗的总卡路里以及营养素总量。
- 2. 由于该类与任何数据库表都没有直接关联，因此无法使用 LINQ to SQL。由于此类仍需由 WCF RIA Services 引擎公开，你必须在类定义上方添加 [EnableClientAccess] 特性。以下代码显示了 DailyFoodSummary 类，你只需将其添加到 FoodService 类定义下方即可。

![](img/48bd489c833bd759ce4dd6ba5f9656fe_350_0.png)

```csharp
[EnableClientAccess()]
public class DailyFoodSummary
{
    public DailyFoodSummary() { }

    [Key]
    public DateTime entry_date { get; set; }

    public double? total_calories { get; set; }
    public double? total_carbohydrate { get; set; }
    public double? total_fat { get; set; }
    public double? total_protein { get; set; }
}
```

- 3. [EnableClientAccess] 特性并非使用 WCF RIA Services 向客户端公开自定义类的唯一要求。为了让 WCF RIA Services 框架公开实体或自定义业务对象，你必须使用 [Key] 特性指定至少一个属性。此指定告诉框架，该属性可被视为对象每个实例的唯一属性。在此示例中，每个 DailyFoodSummary 对象都将具有唯一的 entry_date 属性，因此它是键的良好候选项。你只需在属性声明上方直接添加 [Key] 特性即可。
- 4. 创建 DailyFoodSummary 类后，你可以创建一个新的服务操作，用于填充并向用户界面返回新的 DailyFoodSummary 对象。你希望在 FoodService 中创建一个名为 GetDailyFoodSummary 的新方法。




GetDailyFoodSummary 方法会收集所有现有的食物日志条目，并利用 LINQ 的 Sum 方法计算给定日期消耗的总卡路里数。

- 此外，你将使用相同的 LINQ Sum 操作统计蛋白质、碳水化合物和脂肪的营养素总量。以下代码展示了 GetDailyFoodSummary 方法的实现。

```csharp
public DailyFoodSummary GetDailyFoodSummary(int user_id, DateTime entry_date)
{
    List<FoodLogEntry> entries = GetFoodLogEntries(user_id, entry_date,
        false).ToList();
    DailyFoodSummary summary = new DailyFoodSummary
    {
        total_calories = 0,
        total_carbohydrate = 0,
        total_fat = 0,
        total_protein = 0
    };

    if (entries.Count() > 0)
    {
        summary.total_calories = entries.Sum(e => e.Food.calories);
        summary.total_carbohydrate = entries.Sum(e => e.Food.carbohydrate);
        summary.total_fat = entries.Sum(e => e.Food.fat);
        summary.total_protein = entries.Sum(e => e.Food.protein);
    }

    summary.entry_date = entry_date;

    return summary;
}
```

代码片段 FoodService.cs

- 如前所述，在理想情况下，以及很可能在 WCF RIA Services 的未来版本中，你将能够在 DailyFoodSummary 中包含 FoodSummaryData 对象列表，这样用户界面只需调用一个方法。然而，由于当前版本的 WCF RIA Services 不支持嵌入复杂类型的 List<T> 对象，你需要添加一个额外的方法。在做之前，你需要创建 FoodSummaryData 类。理论上，你可以直接返回 FoodLogEntry 对象本身，但与食物日志条目相关的大量额外信息将通过网络传输，而这里你并不需要这些信息。以下代码展示了 FoodSummaryData 类及其两个属性。同样，为了让 WCF RIA Services 能够处理此内容，你需要同时使用 [EnableClientAccess()] 和 [Key] 特性。

```csharp
[EnableClientAccess()]
public class FoodSummaryData
{
    [Key]
    public string food_name { get; set; }
    public double calories { get; set; }
}
```

- 最后，你需要添加一个方法，将 FoodSummaryData 对象列表返回到用户界面。由于这是一个列表，你可以创建一个遵循查询命名约定的方法，以便 WCF RIA Services 运行时公开它。以下代码展示了 GetDailyFoodSummaryData 方法，它返回一个 IEnumerable<FoodSummaryData>。

```csharp
public IEnumerable<FoodSummaryData> GetDailyFoodSummaryData(int user_id,
DateTime entry_date)
{
List<FoodLogEntry> entries = GetFoodLogEntries(user_id, entry_date,
true).ToList();
List<FoodSummaryData> foods = new List<FoodSummaryData>();
foreach (FoodLogEntry entry in entries)
{
foods.Add(new FoodSummaryData { food_name = entry.Food.food_name,
calories = entry.ServingSize.calories.Value });
}
return foods;
}
```

![](img/48bd489c833bd759ce4dd6ba5f9656fe_352_0.png)

如你所见，除了使用为当前用户检索的每个 FoodLogEntry 的食物名称和卡路里值来创建 FoodSummaryData 对象列表之外，这个方法并没有太多内容。现在，用户界面将能够使用此列表来成功创建饼图。

## 用户界面代码隐藏

如前所述，在“设计”部分中，尽管你在代码隐藏中没有太多工作要做，但你不能将所有内容都放在 Loaded 事件处理程序中，因为数据可能需要刷新。相反，FoodSummary 类将实现 IDailySummary 接口，如清单 8-1 所示。

## 清单 8-4: IDailySummary.cs

```csharp
using System;
public interface IDailySummary
{
    void LoadSummary(int user_id, DateTime summary_date);
}
```

通过实现该接口，你实际上只需要担心添加 LoadSummary 方法。现在，由于之前讨论过的关于复杂类型和当前版本 WCF RIA Services 的限制，你需要执行两个步骤。在清单 8-2 中，你会看到在检索 DailyFoodSummary 对象后，你需要使用 GetDailyFoodSummaryDataQuery 调用 DomainContext 的 Load 方法。

![](img/48bd489c833bd759ce4dd6ba5f9656fe_353_0.png)

## 清单 8-2: FoodSummary.xaml.cs

```csharp
using System;
using System.Collections;
using System.Collections.Generic;
using System.Windows.Controls;
using System.Windows.Controls.Ria;
using FitnessTrackerPlus.Web.Services;
using System.Windows.Ria;

namespace FitnessTrackerPlus.Views.Dashboard
{
    public partial class FoodSummary : UserControl, IDailySummary
    {
        public FoodContext context = new FoodContext();

        public FoodSummary()
        {
            InitializeComponent();
        }

        #region IDailySummary Members

        public void LoadSummary(int user_id, DateTime summary_date)
        {
            context.Load<DailyFoodSummary>(context.
            GetDailyFoodSummaryQuery(user_id, summary_date,
            (SummaryLoaded) =>
            {
                if (!SummaryLoaded.HasError)
                {
                    IEnumerable<DailyFoodSummary> enumerator =
                    SummaryLoaded.Entities.GetEnumerator();
                    enumerator.MoveNext();

                    this.DataContext = enumerator.Current;

                    // Load the food summary data for the pie chart
                    context.Load<FoodSummaryData>(context.
                    GetDailyFoodSummaryDataQuery(Globals.CurrentUser.Id, Globals.SelectedDate),
                    LoadBehavior.RefreshCurrent, (FoodSummaryLoaded) =>
                    {
                        if (!FoodSummaryLoaded.HasError)
                        {
                            // Create a new KeyValuePair list with the data for the Pie chart
                            List<KeyValuePair<string, double>> data = new
                            List<KeyValuePair<string, double>>();
                            foreach (FoodSummaryData food in FoodSummaryLoaded.Entities)
                                data.Add(new KeyValuePair<string, double>(food.food_name,
                                    food.calories));
                            FoodSummaryChart.DataContext = data;
                        }
                    }, null);
                }
            }, null);
        }
        #endregion
    }
}
```

如清单 8-2 所示，创建饼图就像创建一个 KeyValuePair 对象列表一样简单，其中 Key 等于食物名称，Value 等于与该食物关联的实际卡路里数。最后，你只需设置 Chart 控件的 DataContext 属性，Silverlight Toolkit 就会处理其余部分。

这基本上就完成了 FoodSummary 控件。如果你现在向食物日志添加条目并返回仪表板页面，你将看到一个如图 8-3 所示的 FoodSummary。

![](img/48bd489c833bd759ce4dd6ba5f9656fe_354_0.png)

## 运动摘要

ExerciseSummary 控件与 FoodSummary 非常相似，因为两者都在显示图表的同时展示数据的文本表示。不过，它更简单一些，因为你只需要显示当天燃烧的总卡路里数，以及一个显示这些卡路里是如何燃烧的图表。虽然这里也可以使用另一个饼图，但你将改用柱状图，以丰富用户可用的可视化效果。

## 用户界面

ExerciseSummary 的用户界面与 FoodSummary 非常相似，因为你使用 Grid 作为 TextBlock 控件及其伴随 Chart 的容器。如清单 8-3 所示，唯一的主要区别是在声明 Chart 时使用 ColumnSeries 而不是 PieSeries，并且自定义 Chart 模板仅包含 PlotAreaStyle，没有 Title 或 Legend。

## 清单 8-3: ExerciseSummary.xaml

![](img/48bd489c833bd759ce4dd6ba5f9656fe_355_0.png)

```xaml
<UserControl x:Class="PerformanceTrackerPlus.Views.Dashboard_ExerciseSummary"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    xmlns:converters="clr-namespace:FitnessTrackerPlus.Converters"
    xmlns:charting="Clr"
    xmlns:System_Windows_Controls_DataVisualization_Charting=
    "clr-namespace:System.Windows.Controls.DataVisualization.Charting;
      assembly=System.Windows.Controls.DataVisualization.Toolkit"
    xmlns:System_Windows_Controls_DataVisualization=
    "clr-namespace:System.Windows.Controls.DataVisualization;
      assembly=System.Windows.Controls.DataVisualization.Toolkit"
    xmlns:charting_primitives="clr-
      namespace:System.Windows.Controls.DataVisualization.Charting.Primitives;
      assembly=System.Windows.Controls.DataVisualization.Toolkit">
    <UserControl.Resources>
        <converters:StringFormatConverter x:Key="SummaryConverter" />
        <Style x:Key="ExerciseSummaryHeaderTextStyle" TargetType="TextBlock"
            BasedOn="{StaticResource SummaryHeaderTextStyle}">
            <Setter Property="Text" Value="Exercise Summary" />
        </Style>
        <Style x:Key="ExerciseSummaryChartStyle">
            <Setter Property="BorderThickness" Value="0" />
            <Setter Property="Width" Value="250" />
            <Setter Property="VerticalAlignment" Value="Top" />
            <Setter Property="HorizontalAlignment" Value="Right" />
            <Setter Property="Template">
                <Setter.Value>
                    <ControlTemplate TargetType="charting:Chart">
                        <Border Background="{TemplateBinding Background}"
                            BorderBrush="{TemplateBinding BorderBrush}"
                            BorderThickness="{TemplateBinding BorderThickness}"
                            Padding="10">
                            <Grid>
                                <charting_primitives:EdgePanel
                                    x:Name="ChartArea" Style="{TemplateBinding ChartAreaStyle}">
                                    <Grid Style="{TemplateBinding PlotAreaStyle}" />
                                </charting_primitives:EdgePanel>
                            </Grid>
                        </Border>
                    </ControlTemplate>
                </Setter.Value>
            </Setter>
        </Style>
    </UserControl.Resources>
    <Border Style="{StaticResource SummaryBorderStyle}">
        <StackPanel Style="{StaticResource SummaryStackPanelStyle}">
            <Border Style="{StaticResource SummaryHeaderBorderStyle}">
                <TextBlock Style="{StaticResource ExerciseSummaryHeaderTextStyle}" />
            </Border>
            <TextBlock Style="{StaticResource ExerciseSummaryHeaderTextStyle}" />
        </StackPanel>
    </Border>
</UserControl>
```




```
<Grid>
    <Grid.RowDefinitions>
        <RowDefinition Height="Auto" />
        <RowDefinition Height="*" />
    </Grid.RowDefinitions>
    <Grid.ColumnDefinitions>
        <ColumnDefinition Grid.Row="0" Style="{StaticResource SummaryTextStackPanelStyle}" />
        <TextBlock Text="{Binding Path=total_calories, Converter={StaticResource ResourceConverter, ConverterParameter='Total Calories Burned: {0}'}" Style="{StaticResource SummaryTextStyle}" />
    </StackPanel>
    <charting:Chart x:Name="ExerciseSummaryChart" Grid.Row="1" Style="{StaticResource ExerciseSummaryChartStyle}">
        <charting:Chart.Series>
            <charting:BarSeries ItemsSource="{Binding}" DependentValuePath="Value" IndependentValuePath="Key" />
        </charting:Chart.Series>
    </charting:Chart>
</Grid>
</StackPanel>
</Border>
</UserControl>
```

## 数据库与数据访问

再次说明，数据库或数据访问层都不需要进行任何工作。

## 业务逻辑

ExerciseSummary 控件的业务逻辑将遵循与 FoodSummary 控件相同的基本技术。在此，你需要修改现有的 ExerciseService，添加 DailyExerciseSummary 类和标记了 [Invoke] 特性的 GetDailyExerciseSummary 方法。以下代码展示了 DailyExerciseSummary 类以及 GetDailyExerciseSummary 方法的实现。

![](img/48bd489c833bd759ce4dd6ba5f9656fe_356_0.png)

```
[EnableClientAccess()] public class DailyExerciseSummary {
    public DateTime entry_date { get; set; }
    public double? total_calories { get; set; }
    public double? calories_from_cardio { get; set; }
    public double? calories_from_weight_training { get; set; }
    public double? calories_from_activities { get; set; }
}

public DailyExerciseSummary GetDailyExerciseSummary(int user_id, DateTime entry_date) {
{
List<ExerciseLogEntry> entries = GetExerciseLogEntries(entry_date,
user_id).ToList();
DailyExerciseSummary summary = new DailyExerciseSummary
{
    total_calories = 0,
    calories_from_cardio = 0,
    calories_from_activities = 0,
    calories_from_weight_training = 0
};

if (entries.Count() > 0)
{
    summary.total_calories = entries.Sum(e => e.calories);

    if (summary.total_calories > 0)
    {
    summary.calories_from_cardio += entries.Where(e =>
e.Exercise.ExerciseType.type_name == "Cardio").Sum(e => e.calories);
    summary.calories_from_weight_training += entries.Where(e =>
e.Exercise.ExerciseType.type_name == "Weight Training").Sum(e => e.calories);
    summary.calories_from_activities += entries.Where(e =>
e.Exercise.ExerciseType.type_name == "Activities").Sum(e => e.calories);
    }
}
summary.entry_date = entry_date;
return summary;
}
```

代码片段 ExerciseService.cs

可以看出，实现并不复杂，只需获取所有运动日志条目中消耗的总卡路里之和。此外，你还需要根据日志中输入的运动类型汇总消耗的所有卡路里。用户界面将使用这些数据创建柱状图，每种运动类型将由各自的柱子表示。

## 用户界面代码隐藏文件

ExerciseSummary 控件也实现了 IDailySummary 接口，你需要将所有代码放在此处。ExerciseSummary 不需要 FoodSummary 控件所需的额外变通步骤，因此此处显示的清单 8-4 中的 LoadSummary 方法实现使用的代码更少。

## 清单 8-4: ExerciseSummary.xaml.cs

```csharp
using System;
using System.Collections;
using System.Collections.Generic;
using System.Windows.Controls;
using System.Windows.Controls.DataVisualization.Charting;
using FitnessTrackerPlus.Web.Services;

namespace FitnessTrackerPlus.Views.Dashboard
{
    public partial class ExerciseSummary : UserControl, IDailySummary
    {
        private ExerciseContext context = new ExerciseContext();

        public ExerciseSummary()
        {
            InitializeComponent();
        }

        #region IDailySummary Members

        public void LoadSummary(int user_id, DateTime summary_date)
        {
            context.Load<DailyExerciseSummary>(context.
                GetDailyExerciseSummaryQuery(user_id, summary_date),
            (SummaryLoaded) =>
            {
                if (!SummaryLoaded.HasError)
                {
                    IEnumerable<DailyExerciseSummary> enumerator =
                        SummaryLoaded.Entities.GetEnumerator();
                    enumerator.MoveNext();

                    this.DataContext = enumerator.Current;

                    // Create a new KeyValuePair list with the
                    // data for the pie chart
                    List<KeyValuePair<string, double>> data = new
                        List<KeyValuePair<string, double>>();

                    data.Add(new KeyValuePair<string, double>("Cardio",
                        enumerator.Current.calories_from_cardio));
                    data.Add(new KeyValuePair<string, double>("Weight
                        Training", enumerator.Current.calories_from_weight_training));
                    data.Add(new KeyValuePair<string, double>("Activities",
                        enumerator.Current.calories_from_activities));

                        ExerciseSummaryChart.DataContext = data;
                    }
                }, null);
        }

        #endregion
    }
}
```

完成代码隐藏页后，你现在可以运行应用程序并向当前运动日志添加一些条目。完成后，如果返回仪表板页面，应该会看到类似图 8-4 中所示的 ExerciseSummary。

![](img/48bd489c833bd759ce4dd6ba5f9656fe_359_0.png)

## 度量摘要

MeasurementSummary 旨在让用户快速了解其健身目标的进展情况。设计要求显示所有标准度量值中最近记录的数值，以及网站上已上传的最新图片（如果有）。此处将使用许多与食物和 ExerciseSummary 控件相同的技术，但 Chart 控件除外。由于此控件的界面空间仅用于文本形式的度量值及其配套图片，因此无法在此控件的用户界面中添加任何类型的图表控件。

## 用户界面

与之前的摘要控件一样，你需要使用 Grid 控件作为文本数值和构成 MeasurementSummary 的 Image 控件的容器。由于我在之前的摘要控件中已经介绍过相关代码，因此此处不再重复。因为设计要求以文本形式表示标准度量值，你需要在为一组 TextBlock 控件声明 XAML 和寻找替代方案之间做出决定。不过，我并不喜欢在这种情况下编写大量 TextBlock XAML 代码，因为你可以使用一个简单的自定义 ListBox 控件轻松实现相同效果。这样可以大幅减少 XAML 代码量，并呈现更简洁的外观。你在之前的仪表板章节中创建网站公告功能时，已经见过自定义 ListBox 的创建过程。在那个示例中，你将 HyperlinkButton 控件添加到了 ItemContainerStyle 中。此次你只需创建一个包含单个 TextBlock 控件的 ItemContainerStyle。以下代码展示了用于保存标准度量值的自定义 ListBox 的声明。

```xml
<Style x:Key="MeasurementListItemStyle" TargetType="ListBox">
    <Setter Property="BorderThickness" Value="0" />
    <Setter Property="Background" Value="Transparent" />
    <Setter Property="Margin" Value="-10,0,0,0" />
    <Setter Property="MinHeight" Value="150" />
    <Setter Property="ScrollViewer.HorizontalScrollBarVisibility"
        Value="Hidden" />
</Style>
<Style x:Key="MeasurementListItemStyle" TargetType="TextBlock">
    <Setter Property="Margin" Value="0,5,0,0" />
</Style>
<ListBox x:Name="MeasurementList" Grid.Column="0" Style="{StaticResource MeasurementListStyle}" ItemsSource="{Binding Path=values}">
    <ListBox.ItemsPanel>
        <ItemsPanelTemplate>
            <StackPanel />
        </ItemsPanelTemplate>
    </ListBox.ItemsPanel>
</ListBox>
```

![](img/48bd489c833bd759ce4dd6ba5f9656fe_359_1.png)





```xml
</ItemsPanelTemplate>
</ListBox.ItemsPanel>
<ListBox.ItemContainerStyle>
<Style TargetType="ListBoxItem">
<Setter Property="Template">
<ControlTemplate TargetType="ListBoxItem">
<ControlTemplate.Triggers>
<Trigger Property="IsSelected" Value="True">
<Setter Property="Background" Value="{Binding Path=.}" />
</Setter>
</ControlTemplate.Triggers>
</ControlTemplate>
</Setter>
</Style>
</ListBox.ItemContainerStyle>
</ListBox>
```

### 代码片段 MeasurementSummary.xaml

自定义 ListBox 负责显示所有标准测量值。如果你在想 ListBox 将如何实际显示标准测量值，请注意 ListBox 的 ItemsSource 属性是如何设置为 values 的。就像你为之前的摘要控件所做的那样，你将创建一个自定义业务对象来保存测量值以及最近上传图像的 URL，该对象称为 DailyMeasurementSummary。在此对象中，你将拥有一个字符串值列表，其中包含格式化的字符串，包含测量名称和当前值。用户界面剩下的唯一内容是 Image 控件，它将显示用户最近上传的图像。为此所需的 XAML 代码几乎很简单，只需要一个 StackPanel 以及 Border、Image 和 TextBlock，如下面的代码所示。至于 Image 控件的 Source 属性，将在代码隐藏中很快处理。完成此 XAML 后，用户界面基本就完成了。

![](img/48bd489c833bd759ce4dd6ba5f9656fe_360_0.png)

```xml
<Style x:Key="MeasurementSummaryStackPanelStyle" TargetType="StackPanel">
<Setter Property="HorizontalAlignment" Value="Right" />
<Setter Property="Margin" Value="0,10,0,5" />
</Style>
<Style x:Key="MeasurementSummaryImageBorderStyle" TargetType="Border">
<Setter Property="BorderBrush" Value="#FF000000" />
<Setter Property="Background" Value="#FFFFFFFF" />
<Setter Property="BorderThickness" Value="1" />
<Setter Property="Width" Value="175" />
<Setter Property="Height" Value="200" />
<Setter Property="Margin" Value="0,10,0,0" />
</Style>
<Style x:Key="MeasurementSummaryImageStyle" TargetType="Image">
<Setter Property="Stretch" Value="Fill" />
</Style>
<Style x:Key="MeasurementSummaryImageTextStyle" TargetType="TextBlock">
<Setter Property="Margin" Value="0,10,0,0" />
<Setter Property="HorizontalAlignment" Value="Center" />
</Style>
<StackPanel Grid.Column="1" Style="{StaticResource MeasurementSummaryStackPanelStyle}">
<Border Style="{StaticResource MeasurementSummaryImageBorderStyle}">
<Image x:Name="CurrentImage" Style="{StaticResource MeasurementSummaryImageStyle}" />
</Border>
<TextBlock Text="Current Image" Style="{StaticResource MeasurementSummaryImageTextStyle}" />
</StackPanel>
```

### 代码片段 MeasurementSummary.xaml

## 数据库、数据访问

再次强调，数据库或数据访问层不需要额外工作。

## 业务逻辑

对于业务逻辑，你将再次创建一个自定义业务对象来保存摘要信息，名为 DailyMeasurementSummary。你还需要向 MeasurementService 类添加一个名为 GetDailyMeasurementSummary 的新服务操作。之前，我讨论过当前的限制，即无法使用 WCF RIA Services 返回嵌入在 DailyMeasurementSummary 类中的复杂对象列表。绕过该限制的一种方法是使用我之前展示的方法，该方法需要用户界面层进行两次方法调用。

另一个潜在选项是返回字符串对象列表。虽然你不能嵌入复杂类型列表，但可以嵌入字符串对象列表。因为你只需要显示一个包含测量名称、当前值和单位的格式化字符串，你可以创建一个 MeasurementValue 类并重写 ToString 方法，以返回可以在嵌入 DailyMeasurementSummary 对象的集合中返回的字符串。为了更清楚地理解这一点，让我们逐步介绍：

- 1. 向 MeasurementService 代码文件添加一个名为 MeasurementValue 的新类。它只需要三个属性：名称、单位和当前值。因为你不能返回这些 MeasurementValue 对象的列表，所以你将改为返回字符串对象列表，其中每个字符串的格式与在 ListBox 中显示的格式相同。为此，你只需重写 ToString 方法。以下代码显示了 MeasurementValue 类。

```csharp
[EnableClientAccess]
public class MeasurementValue
{
    public MeasurementValue() { }

    [Key]
    public string measurement_name { get; set; }

    public string measurement_unit { get; set; }

    public double? measurement_value { get; set; }

    public override string ToString()
    {
```

![](img/48bd489c833bd759ce4dd6ba5f9656fe_361_0.png)

```csharp
        return String.Format("{0} ({1}) {2}", measurement_name,
        measurement_value, measurement_unit);
    }
}
```

### 代码片段 MeasurementService.cs

- 2. 创建 DailyMeasurementSummary 类，该类将包含测量值以及最近上传图像的 URL。请记住，为了使此类通过 WCF RIA Services 公开给客户端，你需要 [EnableClientAccess()] 特性和标记有 [Key] 特性的公共属性。在此示例中，你将简单地使用 entry_date 属性作为键。以下代码显示了 DailyMeasurementSummary 类。

![](img/48bd489c833bd759ce4dd6ba5f9656fe_362_0.png)

```csharp
[EnableClientAccess()]
public class DailyMeasurementSummary
{
    public DailyMeasurementSummary() { values = new List<string>(); }

    [Key]
    public DateTime entry_date { get; set; }

    public List<string> values { get; set; }
    public string latest_image { get; set; }
}
```

### 代码片段 MeasurementService.cs

- 3. 向 MeasurementService 类添加 GetDailyMeasurementSummary 方法。此方法需要填充并返回一个 DailyMeasurementSummary 实例，其中包含最近测量值列表以及最近上传图像的 URL（如果可用）。如果用户未提供图像，你将简单地返回默认图像。以下代码显示了 GetDailyMeasurementSummary 方法的实现。

![](img/48bd489c833bd759ce4dd6ba5f9656fe_362_1.png)

```csharp
[Invoke]
public DailyMeasurementSummary GetDailyMeasurementSummary(int user_id,
    DateTime entry_date)
{
    DailyMeasurementSummary summary = new DailyMeasurementSummary();
    DataLoadOptions options = new DataLoadOptions();

    options.LoadWith<MeasurementLogEntry>(e => e.Measurement);
    options.LoadWith<MeasurementLogEntry>(e => e.MeasurementUnit);

    this.DataContext.LoadOptions = options;

    // Use the grouping feature of LINQ to SQL in order
    // to get the latest measurement
    // log entries for each available measurement
    var latestEntries = (from c in this.DataContext.MeasurementLogEntries
                         where c.entry_date.Date <= entry_date.Date
                         && c.Measurement.user_id == 1
                         orderby c.entry_date descending
                         group c by c.Measurement.measurement_name into latestMeasurements
                         select new
                         {
                             Measurement = latestMeasurements.Key,
                             LatestEntry = latestMeasurements.Take(1).SingleOrDefault()
                         }).ToList();

    foreach (var entry in latestEntries)
    {
        summary.values.Add(new MeasurementValue
        {
            measurement_name =
            entry.LatestEntry.Measurement.Measurement_name,
            measurement_unit = entry.LatestEntry.MeasurementUnit.unit,
            measurement_value = entry.LatestEntry.value
        }.ToString());
    }

    // Now retrieve the most recent user image
    var image = (from i in this.DataContext.MeasurementImages
                 where i.user_id == user_id && i.entry_date.Date <= entry_date.Date
                 orderby i.entry_date descending
                 select i.file_name).Take(1).SingleOrDefault();

    summary.latest_image = image;
    summary.entry_date = entry_date;

    return summary;
}
```

### 代码片段 MeasurementService.cs

在继续讨论代码隐藏之前，我想先分解一下前一个代码片段中的复杂 LINQ 语句。为了从数据库的测量表中获取每个标准测量的最新值，你通常在 T-SQL 语句中使用 ORDER BY 和 GROUP BY 子句的组合。仅仅因为你使用 LINQ 并不意味着你不能做类似的事情。让我们从语句的开头开始：

```csharp
var latestEntries = (from c in this.DataContext.MeasurementLogEntries
                     where c.entry_date.Date <= entry_date.Date
                     && c.Measurement.user_id == 1
                     orderby c.entry_date descending
```

此语句将获取给定日期和用户的所有测量日志条目，并按其输入日期降序排列。尽管 Where 子句指定仅检索与给定输入日期匹配的条目，但你仍然希望对它们进行排序，以防万一


对于同一日期但不同时间存在多个条目。接下来，你添加 GROUP BY 语句的 LINQ 等效写法：

```csharp
group c by c.Measurement.measurement_name into latestMeasurements
```

这会在幕后创建一个键值对集合，其中键是 measurement_name 字段，值当然是记录的实际值。需要知道正在创建键值对集合，因为你只希望每个标准测量有一个测量日志条目，因此你仍然不能立即使用结果。查询的下一部分将创建键值对列表，但确保每个标准测量只向列表中添加一个测量值：

```csharp
select new
{
    Measurement = latestMeasurements.Key,
    LatestEntry = latestMeasurements.Take(1).SingleOrDefault()
}).ToList();
```

> 这种类型的 LINQ 查询可能会让人困惑，我首先要告诉你，我并不是创建复杂 LINQ 查询的专家。关于此主题的进一步帮助基本上超出了本书的范围；但是，如果你参考 Scott Klein 编写的 Professional LINQ (Wrox Press, ISBN: 978-0-470-04181-9)，我相信你将对之前的查询实际工作原理及幕后发生的情况有更深入的理解。

## 用户界面代码隐藏文件

MeasurementSummary 控件的代码隐藏文件非常简单。如你所料，此控件也实现了 IDailySummary 接口，并且如你所见，在清单 8-5 中，LoadSummary 方法只是检索 DailyMeasurementSummary 对象并设置摘要控件的 DataContext 属性。完成后，剩下的唯一事情就是设置最近用户图像的 Source 属性，为此你只需使用与测量日志完全相同的技术。这包括在用户尚未上传任何图像文件时使用 image_unavailable.png 文件。

### 清单 8-5: MeasurementSummary.xaml.cs

```csharp
using System;
using System.Collections;
using System.Collections.Generic;
using System.Windows.Controls;
using System.Windows.Media.Imaging;
using FitnessTrackerPlus.Web.Services;

namespace FitnessTrackerPlus.Views.Dashboard
{
    public partial class MeasurementSummary : UserControl, IDailySummary
    {
        private MeasurementContext context = new MeasurementContext();

        public MeasurementSummary()
        {
            InitializeComponent();
        }

        #region IDailySummary Members

        public void LoadSummary(int user_id, DateTime summary_date)
        {
            context.Load<DailyMeasurementSummary>(context.
                GetDailyMeasurementSummaryQuery(user_id, summary_date),
                (SummaryLoaded) =>
                {
                    if (!SummaryLoaded.HasError)
                    {
                        IEnumerator<DailyMeasurementSummary> enumerator =
                        SummaryLoaded.Entities.GetEnumerator();
                        {
                            this.DataContext = enumerator.Current;

                            if (enumerator.Current.latest_image != null)
                            {
                                BitmapImage updatedImage = null;

#if DEBUG
                                updatedImage = new BitmapImage(new
                                    Uri(String.Format("http://localhost:1154/UploadedImages/{0}",
                                    enumerator.Current.latest_image), UriKind.Absolute));
#else
                                updatedImage = new BitmapImage(new
                                    Uri(String.Format("http://fitnesstrackerplus.com/UploadedImages/{0}",
                                    SummaryLoaded.Value.latest_image), UriKind.Absolute));
#endif

                                updatedImage.CreateOptions =
                                    BitmapCreateOptions.IgnoreImageCache;
                                CurrentImage.Source = updatedImage;
                            }
                            else
                            {
                                CurrentImage.Source = new BitmapImage(new
                                    Uri("/Images/image_unavailable.png", UriKind.Relative));
                            }
                        }
                    }
                }, null);
        }
    #endregion

    }
}
```

代码隐藏文件完成后，你应该能够运行项目，并在测量日志页面中输入一些当前测量值。完成后，你可以返回仪表板，应该会看到类似于图 8-5 所示的 MeasurementSummary 控件。

## 添加打印支持

现在所有摘要控件都已完成，仪表板也基本完成，是时候将注意力转向为食物、运动和测量日志页面上的各种 DataGrid 控件添加打印支持了。合理地假设，一些用户可能有兴趣打印其条目的副本。当然，这些用户始终可以使用基本的浏览器打印功能。但是，打印功能对 Silverlight 应用程序来说并不总是效果良好。最好的情况下，它只会给用户留下一个包含横幅、导航菜单、数据输入控件和其他元素的完整应用程序截图，而这些元素对于制作副本的用户来说都不感兴趣。

![](img/48bd489c833bd759ce4dd6ba5f9656fe_366_0.png)

图 8-5

如你所知，早期版本 Silverlight 中一个明显的缺失是无法直接从代码与打印机交互。由于这一限制，用户很难甚至几乎不可能打印报告或屏幕上感兴趣的其他区域。幸运的是，Microsoft 听取了用户的请求，为 Silverlight 4 添加了一项很棒的新功能——打印机支持。

要使用此功能，你首先需要在食物日志页面的右键上下文菜单中添加一个新项。以下代码显示了上下文菜单的更新 XAML 代码：

![](img/48bd489c833bd759ce4dd6ba5f9656fe_366_1.png)

```xml
<Canvas x:Name="RightClickMenu" Style="{StaticResource RightClickMenuStyle}" >
    <Border x:Name="RightClickBorder" Style="{StaticResource RightClickMenuBorderStyle}" >
        <StackPanel>
            <TextBlock x:Name="DeleteEntryMenu"
                Text="Delete Selected Entries" Style="{StaticResource
                RightClickMenuItemStyle}" />
            <TextBlock x:Name="PrintMenuItem" Text="Print Entries"
                Style="{StaticResource RightClickMenuItemStyle}" />
            <TextBlock x:Name="CancelMenuItem" Text="Cancel"
                Style="{StaticResource RightClickMenuItemStyle}" />
        </StackPanel>
    </Border>
</Canvas>
```

在代码隐藏文件中，你还需要添加一个 MouseLeftButtonDown 事件处理程序，它负责实际打印 DataGrid 控件。

`PrintEntryMenu.MouseLeftButtonDown += new MouseButtonEventHandler(PrintEntryMenu_MouseLeftButtonDown);`

代码片段 FoodLog.xaml.cs

在以下代码中，为了打印 FoodLogGrid 的内容，你首先必须创建一个新的 PrintDocument 对象。接下来，为文档指定一个名称，在此例中即为 Food Log Entries。大部分操作都在 PrintPage 事件处理程序中进行，该处理程序简单地使用 PrintableArea 对象将 FoodLogGrid 拉伸以占据所有可用空间。然后将 PageVisual 对象设置为实际的 FoodLogGrid。最后，调用 Print 方法，这会弹出打印机对话框并开始打印操作。

```csharp
protected void PrintEntryMenu_MouseLeftButtonDown(object sender,
    MouseButtonEventArgs e)
{
    PrintDocument entries = new PrintDocument();
    entries.DocumentName = "Food Log Entries";
    entries.PrintPage += (se, ev) =>
    {
        FoodLogGrid.Width = ev.PrintableArea.Width;
        FoodLogGrid.Height = ev.PrintableArea.Height;
        ev.PageVisual = FoodLogGrid;
        ev.HasMorePages = false;
    };
    entries.Print();
    RightClickMenu.Visibility = Visibility.Collapsed;
}
```

代码片段 FoodLog.xaml.cs

基本上，PrintPage 事件处理程序在页面实际打印前触发。这就是你需要告诉 Silverlight 正在打印什么的地方。拉伸内容是一个可选步骤，因此最重要的是确保 PageVisual 对象设置为你想要打印的内容。如前所述，这可以是任何从 UIElement 派生的对象。

在这个特定示例中，你只关心打印 FoodLogGrid，因此只有一个格式化页面需要关注。这就是为什么 HasMorePages 变量设置为 false。如果你需要打印大量内容并希望精确控制每页显示的内容，可以将 HasMorePages 设置为 true，PrintPage 事件处理程序代码将再次触发，以便你格式化下一个可用页面并设置 PageVisual。

再说一次，这是一个相当简单的界面，缺少一些高级格式控制——但这是一个开始。不要惊讶于即将到来的 Silverlight 版本会调整这一切的工作方式，添加更多格式选项并总体控制打印过程。




## 主页截图

本章议程上的最后一项是为 FitnessTrackerPlus 主页拍摄一张截图。

既然三个日记页面都已可用，你应该向其中一个添加一些条目，并使用简单的 Alt-PrtScrn 组合键和 Paint 工具拍摄截图。

你已经为主页的 Image 控件设置好了 Source 属性，因此你只需确保截图以 screenshot.png 为文件名保存在 Silverlight 项目的 Images 文件夹中即可。

完成此任务后，当你启动项目并导航到主页时，应该会看到类似图 8-6 的内容。

![](img/48bd489c833bd759ce4dd6ba5f9656fe_368_0.png)

图 8-6

## 小结

又一章结束，还剩四章！虽然本章没有涵盖网站的任何重大新功能，但它仍然很重要，因为在继续之前你需要完成一些清理工作。

在本章中，你终于回到了那个非功能性的仪表板页面，并创建了三个摘要控件，用于显示用户的食物、运动和测量日志的每日摘要。

你还熟悉了 Silverlight 工具包的新图表功能。

最后，你了解到使用 Silverlight 4 中可用的新功能添加重要的打印支持是多么简单——你基本上可以打印任何从 `UIElement` 派生的对象。

到现在，你应该已经掌握了创建任何可用图表类型的技巧。

以防你不太喜欢某个图表的默认外观和感觉，你还学习了如何为 Chart 控件创建自定义控件模板。

使用自定义控件模板，你可以重新排列 Legend 或 Title 属性，甚至完全删除它们。

此时，你正在按计划为 FitnessTrackerPlus 网站添加另一项重要功能。

接下来的议程是创建一个公共日记功能，让你的用户可以轻松地与朋友、家人或互联网上的任何其他人共享他们的健身日记。

当然，有些用户可能会反对共享他们的信息，因此在创建该功能时你必须考虑到这一点，并为用户提供自定义共享数据的能力。

## 分享你的成功

### 创建公共健身日记

既然你已经完成了网站的主要数据录入功能，是时候考虑添加一个额外功能，让网站感觉更像互联网上其他一些 Web 2.0 风格的网站了。

本章的重点是向 FitnessTrackerPlus 添加一些非常基本的社交网络组件。

你将使网站用户能够与其他人共享他们的健身日记信息。

通过使用 Silverlight 导航框架，你将了解如何为用户提供一个 URL，该 URL 将直接将访问者引导至他们的公共日记，甚至允许页面被加入书签。

此外，访问用户健身日记的这个面向公众的版本的访问者将能够发布基于 HTML 的评论，以帮助你的用户实现健身目标，提供动力和支持。

是的，你没听错——我确实说了基于 HTML 的评论。

我知道这是一个 Silverlight 应用程序，并且，如你可能在自己的应用程序中苦苦学到的那样，Silverlight 对显示基于 HTML 的内容没有原生支持，除非你使用 Silverlight 4 中可用的新 WebBrowser 控件。

不幸的是，这个新控件仅在脱机场景下工作，因此在 FitnessTrackerPlus 应用程序中帮助不大。

为了提供评论系统，你将使用我 ASP.NET 世界中的一个老朋友，即 Ajax Control Toolkit。

这个强大且免费可用的工具包为你提供了许多基于 Ajax 的控件，它们可以很好地集成到 ASP.NET 页面中。

最重要的是，它们还提供客户端编程模型，这在与基于 Silverlight 的应用程序集成时将变得极其重要。

FitnessTrackerPlus 可能还不是下一个 MySpace 或 Facebook，但尽管如此——为了在当今的网络世界中保持相关性，你必须承认社交网络的力量，并至少学习在自己的 Silverlight 应用程序中融入这一趋势的某些方面。

### 问题

像 MySpace 和 Facebook 这样的社交网络网站的前提是用户喜欢共享信息。

有时他们可能会共享过多信息，但基本原则是，如果有机会，大多数用户至少会花时间通过创建个人资料页面与网站上的其他用户进行互动。

通常，这个个人资料页面包含一些基本的“关于我”文本，以及一些兴趣，例如喜欢的电影、乐队等等。

当然，如果你无法将此个人资料与其他用户在线共享以获取反馈，那么这一切都没有意义。

尽管你正在使用 Silverlight 开发 FitnessTrackerPlus，但这不应该阻止你向网站添加一些基本的社交网络组件。

现在，你已经知道与 MySpace 和 Facebook 等竞争是徒劳的，但你确实拥有一种利基产品。

理论上，如果你允许用户与其他人共享他们的健身日记信息，你应该能够培养一个相当不错的健身爱好者社区，并为网站带来更多流量。

为了让用户能够与其他人共享他们的健身日记，你需要解决几个独特的问题：

- 你需要决定希望用户在其公共个人资料页面上共享哪些信息。因为用户可以跟踪他们的每日食物、运动和测量数据，所以这似乎是一个不错的起点。
- 用户还可能希望共享他们上传的任何图片，以便访问者可以通过浏览用户随时间变化的各种图片来快速跟踪进度。
- 并非所有用户都有兴趣共享这些数据。事实上，网上仍有一群人非常重视隐私，无疑会对外部访问者查看其健身日记的任何尝试感到反感。你可以忽略这类用户，告诉他们去找一台时间机器，把设置调回 1995 年，那时没有人在网上共享数据，“社交网络”还不是最新的流行语。然而，这样做将是一个巨大的错误。为了让网站即使取得中等成功，你也需要照顾到所有用户。请记住，当你运营一个网站时，任何注册并使用该网站的用户现在都是客户，虽然听起来很陈词滥调，但在为你的网站制造声势时，客户确实永远是对的。话虽如此，确保 FitnessTrackerPlus 的公共日记功能提供某种设置页面非常重要，该页面允许每个单独用户决定向外部访问者提供什么（如果有的话）。
- 你应该以这样的方式创建公共日记页面，即访问者可以使用其自己的 URL 直接访问该页面。你很可能希望创建一个使用查询字符串的 URL，公共日记页面可以使用该查询字符串来确定要显示哪个用户的信息。在导航框架可用之前，这样的事情并不真正可能。导航框架不仅为你提供实现此目的的机制，还提供使用查询字符串、深度链接等的能力。
- 你想解决评论系统问题。你将为公共日记页面的访问者提供一个支持类似于 MySpace 和 Facebook 上的基于 HTML 的评论的系统。一开始，你就面临一个棘手的问题：Silverlight 对显示 HTML 没有原生支持。有一些技巧可以将 HTML 元素叠加在 Silverlight 插件之上，你需要利用这些技巧来在公共日记页面上正确显示评论。





当然，你不仅需要考虑如何显示评论，还需要考虑如何创建评论。这需要一种基于 HTML 的编辑器，访问者可以使用它来发布评论。这时 Ajax Control Toolkit 就派上用场了。Microsoft 提供的这个免费工具包包含大量基于 AJAX 的酷炫控件，其中包括一个 HTML 编辑器。虽然它不是原生 Silverlight 控件，但你仍然可以通过使用显示 HTML 评论时所用的相同 HTML 覆盖技巧来利用它。

## 设计

本节分为几个部分。你需要创建一个页面，允许用户自定义其公共日志页面的各个方面以及公共日志页面本身。本节还介绍了如何为用户提供一个可与朋友和家人共享的唯一 URL，以便他们能够直接访问用户的公共日志页面。此外，你仍然需要考虑基于 HTML 的评论系统。这将需要对评论本身以及访问者将用来发布评论的 HTML 编辑器进行设计工作。现在，为了确保在设计中不遗漏任何内容，让我们先创建一份详细的需求列表。

## 需求

问题陈述让你对所需工作有了相当好的了解，因此为公共日志功能制定需求列表不应该太困难。以下是从初始问题陈述中提取的详细需求列表。网站应该：

- 提供用户健身日志的公开版本。
- 显示简短的“关于我”文本部分。
- 显示食物、运动和测量日志条目。
- 显示所选日期的任何上传的测量图像。
- 提供日历控件，以便访问者可以查看以前的日志条目。
- 为访问者提供在公共日志页面上发布基于 HTML 的评论的功能。
- 为用户提供启用/禁用共享食物、运动或测量日志条目的选项。
- 允许用户修改“关于我”文本。
- 允许用户启用/禁用评论输入。
- 允许用户启用/禁用任何上传的测量图像的共享。
- 提供一个公共日志页面，可使用带有查询字符串的直接 URL 访问，格式类似于以下内容：http://www.fitnesstrackerplus.com/Journals/username。
- 确保任何基于 HTML 的评论都使用 HTML 编码安全地编码。
- 出于安全目的，防止任何 HTML 编辑器连同评论一起保存任何 JavaScript。

这基本上涵盖了设计和实现公共日志页面所需的一切。在设定好需求后，让我们继续设计公共日志设置页面，看看如何最好地布置将提供给用户的各种设置。

## 公共日志设置

你需要设计的第一个页面是公共日志设置页面。这是一个相当简单的页面，其主要职责是为用户提供一个修改其公共日志各种设置的地方。在这里，用户可以更新其“关于我”文本，并启用或禁用一系列共享选项。

## 用户界面

此页面所需的用户界面其实并不复杂。基本上，你需要一个数据输入表单，其中包含用于“关于我”文本的 TextBox 控件，以及一系列将绑定到各种选项的 CheckBox 控件。除了这个基本的数据输入表单外，唯一需要的其他控件是一个 Button 控件，用户可以单击它以保存对选项的更改。

## 数据库

数据库需要对公共日志页面选项进行一些更改。因为你已经在使用用户配置文件来存储和检索用户的首选主题，所以你应该计划扩展配置文件以包含公共日志选项。与其创建一个全新的数据库表，不如扩展配置文件表以包含所需的列，然后将这些新字段添加到你之前创建的自定义配置文件提供程序中。WCF RIA Services AuthenticationService 将自动获取这些新字段，因此与添加新表和单独的存储和检索公共日志选项的机制相比，所需的工作要少得多。表 9-1 显示了包含所有公共日志选项以及原始字段的更新建议配置文件表：

| 列名 | 类型 | 描述 |
|-------------|------|-------------|
| id | int | 配置文件的唯一标识字段。 |
| current_theme | varchar(100) | 首选站点主题。 |
| about_text | varchar(max) | 要在公共日志页面上显示的用户描述文本。 |
| share_journal | bit | 启用/禁用公共日志页面上任何信息的共享。还启用/禁用使用自定义 URL 访问该页面的功能。 |
| share_foods | bit | 启用/禁用食物日志条目的共享。 |
| share_exercises | bit | 启用/禁用运动日志条目的共享。 |
| share_measurements | bit | 启用/禁用测量日志条目的共享。 |
| share_images | bit | 启用/禁用测量图像的共享。 |
| enable_comments | bit | 启用/禁用 HTML 评论的发布和显示。 |
| user_id | int | 关联用户的 ID。 |

## 数据访问

因为你将新的公共日志选项直接保存在用户配置文件对象中，因此此功能不需要额外的 LINQ to SQL 类。你需要的一切应该在实现用户注册、登录和主题代码时已经创建好了。

## 业务逻辑

通过决定将公共日志选项存储在现有的配置文件表中，你大大减少了业务逻辑层所需的工作量。完整的用户配置文件已通过 AuthenticationService 公开给客户端。就像添加对 CurrentTheme 属性的支持时一样，你需要更新自定义配置文件提供程序以反映新属性，并将它们添加到 web.config 文件中，以便 ASP.NET 配置文件引擎识别这些新增内容。保存对这些新属性的更改应该和使用 WebContext.Current.Authentication 类的现有 SaveUser 方法一样简单。

## 用户界面代码隐藏

在选项页面的代码隐藏中，有两个工作区域需要关注：

- 检索所有公共日志选项的当前值，并将这些值绑定到用户界面控件。你不需要调用任何域服务来做到这一点，因为所有选项现在都应该可以直接从用户的配置文件对象中获取。这意味着你可以将所有数据输入控件的父级绑定到 webContext.Current.User 实例。

- 处理保存按钮的 Click 事件。因为这里使用了双向数据绑定，所需的唯一代码是对 SaveUser 方法的调用。方法完成后，你可能应该通过显示带有简短成功消息的 MessageBox 控件来让用户知道所有更改都已无误保存。

## 公共日志

公共日志页面将让用户能够与朋友、家人或任何其他来自互联网的访问者分享他们的健身进度。通过提供此功能，你正在添加一种社交网络功能，这应该能让网站在其他竞争对手中脱颖而出。访问者应该能够使用特定于 FitnessTrackerPlus 用户的唯一 URL 直接访问此页面。到达页面后，访问者将能够访问食物、运动和测量日志条目以及任何上传的图像。除了这些功能外，用户还将能够留下基于 HTML 的评论，向其他用户提供反馈。

## 用户界面

此页面的用户界面需要包括“关于我”文本、食物、运动和测量日志条目、上传的用户图像以及访问者评论的区域。在查看可能构成用户界面的控件之前，你应该先尝试勾勒出几种可能的布局，以了解如何最好地组织显示的信息。图 9-1 显示了公共日志用户界面的一种潜在布局。此布局为日志条目、关于文本和评论区域提供了大量空间，同时仍为可用于查看以前日志条目的潜在日历控件留出了空间。

![](img/48bd489c833bd759ce4dd6ba5f9656fe_375_0.png)

图 9-1

一旦你决定了布局，确定所需的控件就不太困难了。对于“关于我”文本区域，你只需使用一个基本的 TextBlock。在此文本的右侧，你将使用在测量日志页面上创建的相同 Image 控件显示当前图像。在此标题信息下方是用于食物、运动和测量日志条目的 DataGrid 控件。然而，与各个日志页面上的 DataGrid 控件不同，这些 DataGrid 控件需要是只读的，因此你不会有任何 CellEditingTemplate 声明。你还应该计划将这些默认设置为 Collapsed，直到你检索到公共日志设置。获得设置后，你可以查看用户选择提供哪些数据，并显示相应的 DataGrid。





评论区域要求你提供一种机制，让访客可以留下基于 HTML 的评论。如你所料，除了在非浏览器模式下使用新的 WebBrowser 控件之外，Silverlight 没有原生支持来显示 HTML 元素。既然如此，你必须使用一种称为 *叠加层* 的技巧来实现所需效果。要使其正常工作，你需要在主 FitnessTrackerPlus.aspx 页面上创建几个绝对定位的 DIV 元素，并在用户导航到公共日志页面之前保持隐藏。一旦公共日志页面出现，代码需要使 DIV 元素可见，并动态创建包含 HTML 评论文本的新 DIV 元素。这听起来是一项相当艰巨的任务，但正如你将在“Solution”中看到的，它并不像乍看之下那么复杂。

还需要考虑的一点是如何构建显示的评论。大多数网站上的评论区域都会以超链接形式显示原始发帖人的姓名，点击后会在新的浏览器窗口中打开发帖人自己的网站。其下方是实际的 HTML 评论文本，接着是一个包含帖子创建日期的页脚元素。总的来说，你需要为页面关联的每条评论添加三个独立的 DIV 元素。

用户界面的最后一个元素是评论表单本身。你应该计划创建一个基本的数据录入表单，用于收集姓名、可选网站，当然还有评论内容本身。因为你希望访客能够发布 HTML，而 Silverlight 并不直接支持此功能，所以你需要寻找一种替代方案。标准 ASP.NET 网站有许多 HTML 编辑控件可用，其中一些甚至是免费的。因为你已经要使用一个 DIV 来容纳 HTML 评论本身，所以你应该能够使用相同的策略，在 Silverlight 数据录入表单上方显示 HTML 编辑控件。

关于使用哪个 HTML 编辑器，我建议查看来自 ASP.NET AJAX Control Toolkit 的 Editor 控件。Microsoft 已在其 CodePlex 网站上提供此工具包一段时间，它包含几个在传统 ASP.NET 网站上效果出色的强大控件。这些控件还提供出色的客户端编程模型，因此通过 JavaScript 访问它们非常简单。在“Solution”部分，你将了解这一点为何如此重要，以及如何轻松地直接从代码后台页面与 Editor 控件进行交互。无论如何，你都将在数据录入表单上叠加 Editor 控件，并从此控件收集原始 HTML 以支持发布 HTML 评论。

> 你可以通过访问 http://ajaxcontroltoolkit.codeplex.com 下载工具包及其所有控件。该网站既提供二进制 DLL 文件，也提供所有源代码（如果你感兴趣的话）。

## 数据库

公共日志页面的评论功能将需要创建一个新的数据库表。表 9-2 显示了 journal_comments，它提供了一个存储所有评论以及与发帖人相关的任何信息的位置。

### 表 9-2: journal_comments

| 列名 | 类型 | 说明 |
|---|---|---|
| id | integer | 评论的唯一标识 |
| name | varchar(255) | 评论者姓名 |
| website | varchar(255) | 评论者的可选网站 |
| comment | varchar(max) | 实际的 HTML 编码评论文本 |
| entry_date | datetime | 创建评论的日期/时间 |
| user_id | int | 关联用户的 ID |

## 数据访问

一旦你创建了用于存储评论的表，你可能意识到这意味着将生成另一个 LINQ to SQL 类文件。这里没有什么新内容可讨论——只需计划将新的 .DBML 文件添加到项目，并将新创建的表拖动到设计器中。最后，重新生成 ASP.NET 项目，你就完成了。

## 业务逻辑

公共日志页面的业务逻辑层带来了一些有趣的挑战。你首先需要一种机制，为用户提供其公共日志页面的唯一 URL。你可以利用导航框架的 URI 路由功能来提供这样的 URL。目标是创建一个可以轻松加入书签并可能分发给朋友和家人的东西。在传统的 ASP.NET 网站中，如果你使用查询字符串，可以毫不费力地实现类似功能。例如，在 ASP.NET 网站中，你可以轻松地有一个用于公共日志的 .ASPX 页面，并通过提取名为 user 的查询字符串变量来为用户显示正确的信息。一旦你有了用户名，就可以进行数据库查找并相应地动态填充页面。在早期版本的 Silverlight 中，你实际上无法做到这一点。但是现在，借助导航框架，你对查询字符串有了完全支持。在 Silverlight 项目中，你可以让用户分发诸如 http://www.fitnesstrackerplus.com/FitnessTrackerPlus.aspx/Journals/PublicJournal.aspx?username=username 这样的 URL。这样的 URL 与导航框架完美配合，如果你将其与 URI 路由功能结合使用，就可以从 URL 中隐藏 .XAML 页面，让访客直接访问 Journals/username。还需要在 UriMapper 中添加一个条目，以便从那里将用户路由到公共日志页面。

然而，拥有指向公共日志页面的唯一 URL 会带来另一个问题，即当访客使用此直接链接到达公共日志页面时，不会有当前登录的用户，因此公共日志设置在代码后台中不可用。你仍然需要这些选项来确定页面上应显示哪些数据（如果有的话）。你不能真正使用现有的 AuthenticationService 类来检索用户配置文件，因为这需要登录到网站，而在这种情况下你不想这样做。相反，你需要添加一个新的 DomainService，它仅使用查询字符串变量中可用的用户名来检索自定义公共日志设置类。除了设置之外，你还需要在此新服务中添加一些方法，用于处理与公共日志关联的任何评论的创建和检索。

## 用户界面代码后台

在公共日志页面的代码后台中，你需要处理几件事，包括：

- 从查询字符串中提取用户名，以便从数据库中查找正确的公共日志设置。
- 确定用户是否启用了公共日志共享。如果未启用，请使用导航服务将用户重定向回主 FitnessTrackerPlus 主页。如果启用了共享，你需要确定共享哪些数据，并从已创建的各个域服务中加载必要的项目。例如，如果用户选择启用共享食物日志条目，你可以使用 FoodService 检索当前选定日期的所有条目，并将数据绑定到只读食物日志 DataGrid 控件。你必须对运动和测量日志条目重复相同的操作。
- 如果启用了评论，请使用 JournalService 加载所有可用评论，并为每条评论创建单独的 DIV 元素。然后，你需要将所有这些 DIV 元素添加到位于 FitnessTrackerPlus.aspx 页面上的评论区域 DIV 的 innerHTML 属性中。
- 使隐藏的 DIV 可见，并将其定位在 Silverlight 控件上的正确位置。
- 使用 Silverlight 的 HTML DOM Bridge 功能从 Editor 控件收集 HTML 评论文本，并在访客单击提交按钮时将新评论项保存到数据库中。

再次，暂时不要担心此 HTML 集成的细节；此时你只是在做技术和设计决策。下一节将介绍如何将所有这些内容整合在一起以使其正常工作。

## 解决方案

在本章的“Solution”部分有大量工作要做。你首先需要创建公共日志设置页面，这涉及对第二章中很久以前创建的现有自定义配置文件进行一些修改。你还将创建一个新的 DomainService 来处理所有公共日志操作。完成设置页面后，就可以转到公共日志页面本身，那里将是工作量最大的部分。在这里，你将看到如何使用 ASP.NET Ajax Control Toolkit 的 HTML Editor 控件，允许该页面的访客留下基于 HTML 的评论。你还将看到如何通过在现有 Silverlight 插件上叠加 HTML 元素来显示这些评论。最后，你将使用导航框架来为公共日志页面提供一个用户可以与他人共享的唯一 URL。





## 公共日记设置

在创建实际的公共日记页面之前，您的首要任务是创建一个设置页面，允许用户配置应在公共日记中共享哪些信息（如果有的话）。设计规定，用户可以选择共享其食物、锻炼和测量日志条目，以及任何上传的测量图像。用户还可以启用或禁用评论，当然，还可以启用或禁用公共日记的整体共享。

## 用户界面

设置页面的用户界面并不十分复杂。不过，在开始之前，您首先需要对 NavigationMenu 控件和 App.xaml 文件进行一些修改。菜单中目前没有公共日记的条目，因此您应先使用以下 XAML 代码将其添加到现有的 NavigationMenu 控件中：

```
<toolkit:AccordionItem Tag="#JournalSettings">
    <toolkit:AccordionItem.Header>
        <StackPanel Style="{StaticResource NavigationMenuItemHeaderPanelStyle}">
            <Image Style="{StaticResource NavigationMenuItemImageStyle}" />
            <TextBlock Text="Public Journal" Style="{StaticResource NavigationMenuItemTextStyle}" />
        </StackPanel>
    </toolkit:AccordionItem.Header>
    <toolkit:AccordionItem.Content>
        <StackPanel Style="{StaticResource NavigationMenuItemContentPanelStyle}">
            <HyperlinkButton x:Name="JournalSettingsLink" Content="Journal Settings" Tag="#JournalSettings" Style="{StaticResource NavigationMenuItemLinkStyle}" />
            <HyperlinkButton x:Name="ViewJournalLink" Content="View Journal" Tag="#ViewJournal" Style="{StaticResource NavigationMenuItemLinkStyle}" />
        </StackPanel>
    </toolkit:AccordionItem.Content>
</toolkit:AccordionItem>
```

您在现有的 Accordion 控件中已有多个 AccordionItem 条目，因此可以将新条目添加到列表中的任何位置。完成此操作后，您需要将以下条目添加到 App.xaml 中定义的 UriMapper，以便在单击 #JournalSettings AccordionItem 时，导航框架会导航到正确的 URL：

```
<uri:UriMapping Uri="JournalSettings"
    MappedUri="/Views/Journal/JournalSettings.xaml" />
```

解决了这些问题后，您现在可以创建设置页面本身了。要开始，您应在 Silverlight 项目的当前 Views 目录下创建一个名为 Journal 的新目录。接下来，只需右键单击并向新创建的 Journal 文件夹添加一个名为 JournalSettings.xaml 的新 Page 控件。创建控件后，您需要创建一个显示所有公共日记设置的用户界面。如“设计”部分所示，您将把所有设置添加到现有的 Profile 对象中。鉴于此，您可以轻松创建多个 TextBox 控件，并将它们绑定到新的公共日记 Profile 属性。清单 9-1 显示了公共日记设置用户界面所需的 XAML：

## 清单 9-1：Journal Settings.xaml

![](img/48bd489c833bd759ce4dd6ba5f9656fe_380_0.png)

```
<navigation:Page x:Class="FitnessTrackerPlus.Views.Journal_JournalSettings"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    xmlns:shell="clr-namespace:Microsoft.Phone.Shell;assembly=Microsoft.Phone"
    xmlns:Controls="clr-namespace:System.Windows.Controls;assembly=System.Windows.Controls.Navigation"
    Title="FitnessTrackerPlus - Public Journal Settings">
    <navigation:Page.Resources>
        <Style x:Key="JournalSettingsHeaderStyle" BasedOn="{StaticResource HeaderTextStyle}" TargetType="TextBlock">
            <Setter Property="Text" Value="Public Journal Settings" />
        </Style>
        <Style x:Key="JournalSettingsTextPanelStyle" TargetType="StackPanel">
            <Setter Property="Margin" Value="10,10" />
            <Setter Property="HorizontalAlignment" Value="Center" />
            <Setter Property="MaxWidth" Value="600" />
        </Style>
        <Style x:Key="AboutTextStackPanelStyle" TargetType="StackPanel">
            <Setter Property="Orientation" Value="Horizontal" />
        </Style>
        <Style x:Key="JournalSettingsTextStyle" TargetType="TextBlock">
            <Setter Property="HorizontalAlignment" Value="Right" />
            <Setter Property="Margin" Value="0,10,0,0" />
            <Setter Property="Width" Value="120" />
        </Style>
        <Style x:Key="AboutTextBoxStyle" TargetType="TextBox">
            <Setter Property="HorizontalAlignment" Value="Right" />
            <Setter Property="Margin" Value="10,10,0,0" />
            <Setter Property="Width" Value="400" />
        </Style>
        <Style x:Key="JournalSettingsCheckBoxStyle" TargetType="CheckBox">
            <Setter Property="Margin" Value="0,10" />
        </Style>
        <Style x:Key="JournalSettingsButtonStyle" TargetType="Button">
            <Setter Property="HorizontalAlignment" Value="Right" />
            <Setter Property="Margin" Value="0,10" />
        </Style>
    </navigation:Page.Resources>
    <StackPanel x:Name="JournalSettingsPanel" Style="{StaticResource JournalSettingsTextPanelStyle}">
        <TextBlock Text="{StaticResource AboutTextStackPanelStyle}">
        <TextBlock Text="About Me:" Style="{StaticResource JournalSettingsTextStyle}" />
        <TextBox x:Name="AboutText" Text="{Binding Path=AboutText}" Style="{StaticResource AboutTextBoxStyle}" />
        <CheckBox x:Name="ShareJournal" Content="Share Journal:" IsChecked="{Binding Path=ShareJournal}" Style="{StaticResource JournalCheckBoxStyle}" />
        <CheckBox x:Name="ShareFoods" Content="Share Foods:"
            IsChecked="{Binding Path=ShareFoods}" Style="{StaticResource JournalCheckBoxStyle}" />
        <CheckBox x:Name="ShareExercises" Content="Share Exercises:"
            IsChecked="{Binding Path=ShareExercises}" Style="{StaticResource JournalCheckBoxStyle}" />
        <CheckBox x:Name="ShareMeasurements" Content="Share Measurements:"
            IsChecked="{Binding Path=ShareMeasurements}" Style="{StaticResource JournalCheckBoxStyle}" />
        <CheckBox x:Name="ShareImages" Content="Share Images:"
            IsChecked="{Binding Path=ShareImages}" Style="{StaticResource JournalCheckBoxStyle}" />
        <CheckBox x:Name="EnableComments" Content="Enable Comments:"
            IsChecked="{Binding Path=EnableComments}" Style="{StaticResource JournalCheckBoxStyle}" />
        <CheckBox x:Name="SaveChanges" Content="Save Changes"
            Style="{StaticResource JournalSettingsButtonStyle}" />
    </StackPanel>
</navigation:Page>
```

此代码清单非常简单明了，实际上与您在本书前面创建的 AccountSettings 控件非常相似。每个控件只是绑定到用户配置文件中的相应属性。其意图是代码隐藏文件负责在 JournalSettingsPanel 本身上设置 DataContext 属性，而所有 TextBox 和 CheckBox 控件只需继承数据。完成此操作后，您将得到一个简单且用户友好的界面，如图 9-2 所示。

![](img/48bd489c833bd759ce4dd6ba5f9656fe_381_0.png)

## 数据库

虽然您在本书前面创建了配置文件表，但目前只有一个名为 current_theme 的配置文件属性列。要扩展现有的 Profile 对象以处理公共日记设置，您需要添加其他列，如图 9-3 所示的数据库图所示。

您还希望确保在 user_id 字段和 users 表之间添加外键关系。这将把任何插入的评论与正确用户的公共日记关联起来。

![](img/48bd489c833bd759ce4dd6ba5f9656fe_382_0.png)

### 图 9-3

## 数据访问

您需要对数据访问层进行更改，以匹配您刚才对数据库中配置文件表所做的更改。您已经为 Profile 对象构建了所需的 LINQ to SQL 类，但它们目前没有处理公共日记设置所需的其他属性。LINQ to SQL 稍有不足的一个方面是刷新现有 DBML 文件以反映数据库更改。没有内置机制来与数据库同步。您可以选择手动将属性添加到图中的表中，但我通常更喜欢从设计器中完全手动删除该项，然后添加一个包含数据库中更新字段的新副本，以确保万无一失。如果您对先前创建的 Users.dbml 文件执行此操作，您现在将得到如图 9-4 所示的 LINQ to SQL 类。

完成此任务后，只需重新生成 ASP.NET 项目，LINQ to SQL 代码生成器就会创建一个带有所需公共日记属性的 Profile 实体类。

![](img/48bd489c833bd759ce4dd6ba5f9656fe_382_1.png)

### 图 9-4

## 业务逻辑

为了支持公共日记设置的存储和检索，您需要在业务逻辑层执行几项任务。“设计”部分要求您将所需属性添加到现有的 Profile 类中。您已经处理了数据库方面，但您在本书开头创建的自定义 Profile 提供程序目前不支持这些其他属性。要添加该支持，您首先要修改 ASP.NET 项目中的自定义 Profile 提供程序来处理它们。这需要修改 GetPropertyValues 和 SetPropertyValues 两个方法。以下代码显示了 GetPropertyValues 方法的更新版本，在 switch 语句中添加了对所有新公共日记设置属性的支持。

```
public override SettingsPropertyValueCollection
GetPropertyValues(SettingsContext context,
SettingsPropertyCollection properties)
{
    SettingsPropertyValueCollection valueCollection = new
        SettingsPropertyValueCollection();

    try
    {
```



Profile profile = GetProfile(context["UserName"] as string);
// If a profile was found then loop through all profile properties and
// assign appropriate values
if (profile != null)
{
    foreach (SettingsProperty property in collection)
    {
        SettingsPropertyValue propertyValue = new
        SettingsPropertyValue(property);
        switch (property.Name)
        {
            case "CurrentTheme":
                propertyValue.PropertyValue =
                profile.current_theme;
                break;
            case "AboutText":
                propertyValue.PropertyValue =
                profile.about_text;
                break;
            case "ShareJournal":
                propertyValue.PropertyValue =
                profile.share_journal;
                break;
            case "ShareFoods":
                propertyValue.PropertyValue =
                profile.share_foods;
                break;
            case "ShareExercises":
                propertyValue.PropertyValue =
                profile.share_exercises;
                break;
            case "ShareMeasurements":
                {
                propertyValue.PropertyValue =
                profile.share_measurements;
                break;
                }
            case "ShareImages":
                {
                propertyValue.PropertyValue =
                profile.share_images;
                break;
                }
            case "EnableComments":
                {
                propertyValue.PropertyValue =
                profile.enable_comments;
                break;
                }
        }
        valueCollection.Add(propertyValue);
    }
}
catch (Exception)
{
}
return valueCollection;
}

### 代码片段 ProfileProvider.cs

SetPropertyValues 方法所需的代码几乎相同，因此我就不在此重复了。它只需为每个新属性再次添加额外的 case 语句。

修改自定义配置文件提供程序后，你还需要关注一个地方，即 web.config 文件。之前你在那里定义了 CustomTheme 属性，但不要忘记也添加这些新属性。以下代码显示了 web.config 文件所需的更新。

![](img/48bd489c833bd759ce4dd6ba5f9656fe_384_0.png)

```
<profile enabled="true" automaticSaveEnabled="false"
defaultProvider="FitnessTrackerPlusProfileProvider">
<providers>
<clear/>
<add name="FitnessTrackerPlusProfileProvider"
type="FitnessTrackerPlus.Web.Providers.ProfileProvider"/>
<providers>
<properties>
<add name="CurrentTheme" type="String"
customProviderData="current_theme;varchar;100"/>
<add name="AboutText" type="String"
customProviderData="about_text;varchar;max"/>
<add name="ShareJournal" type="Bool"
customProviderData="share_journal;bit"/>
<add name="ShareFoods" type="Bool" customProviderData="share_foods;bit"/>
<add name="ShareExercises" type="Bool"
customProviderData="share_exercises;bit"/>
<add name="ShareMeasurements" type="Bool"
customProviderData="share_measurements;bit"/>
<add name="ShareImages" type="Bool"
customProviderData="share_images;bit"/>
<add name="EnableComments" type="Bool"
customProviderData="enable_comments;bit"/>
</properties>
</profile>
```

代码片段 web.config

同样，在实现主题选择功能时你已经做过类似的工作，因此对扩展现有配置文件类的过程应该比较熟悉。完成这些任务后，你现在可以继续处理代码隐藏逻辑了。

## 用户界面代码隐藏

你需要处理公共日记设置页面代码隐藏文件中的几个项目。首先，应该有额外的 CheckBox 逻辑。如果用户选择不共享其日记信息，则该选项优先于所有其他选项，任何其他 CheckBox 控件都应自动取消选中。因此，如果用户选择共享信息的选项之一，ShareJournal CheckBox 也必须被选中。你可以将此逻辑直接放在 Loaded 事件处理程序中，如以下代码所示：

![](img/48bd489c833bd759ce4dd6ba5f9656fe_385_0.png)

```
Loaded += (s, e) =>
{
    ShareJournal.Unchecked += (se, ev) =>
    {
        ShareFoods.IsChecked = false;
        ShareExercises.IsChecked = false;
        ShareMeasurements.IsChecked = false;
        ShareImages.IsChecked = false;
        EnableComments.IsChecked = false;
    };

    ShareFoods.Checked += (se, ev) => { ShareJournal.IsChecked = true; };
    ShareExercises.Checked += (se, ev) => { ShareJournal.IsChecked = true; };
    ShareMeasurements.Checked += (se, ev) => { ShareJournal.IsChecked = true; };
    ShareImages.Checked += (se, ev) => { ShareJournal.IsChecked = true; };
    EnableComments.Checked += (se, ev) => { ShareJournal.IsChecked = true; };

    SaveChanges.Click += new RoutedEventHandler(SaveChanges_Click);
};
```

代码片段 journalSettings.xaml.cs

当用户导航到此设置页面时，你需要加载用户的配置文件对象并为 TextBox 控件设置数据绑定。这只需重写 OnNavigatedTo 事件处理程序，并设置承载 TextBox 控件的 StackPanel 的 DataContext 属性即可。以下代码显示了更新后的 OnNavigatedTo 方法：

![](img/48bd489c833bd759ce4dd6ba5f9656fe_385_1.png)

```
protected override void OnNavigatedTo(NavigationEventArgs e)
{
    JournalSettingsPanel.DataContext = WebContext.Current.User;
}
```

代码片段 journalSettings.xaml.cs

可以通过使用 WebContext.Current.User 对象轻松访问用户的当前配置文件。你之前创建的 WCF RIA 服务 AuthenticationService 在后台自动与 ASP.NET 配置文件服务协同工作，以确保所有新的配置文件属性都可从此 User 对象中使用。

剩下的唯一其他项目是为 SaveChanges 按钮添加处理程序，该处理程序将使用 AuthenticationService 将公共日记设置的任何更改持久化。在以下代码片段中，请注意你如何再次使用 AuthenticationService 的 SaveUser 方法来持久化用户配置文件数据的更改。完成后，只需显示一个简短的 MessageBox，以便用户知道一切已正确保存。

![](img/48bd489c833bd759ce4dd6ba5f9656fe_386_0.png)

```csharp
private void SaveChanges_Click(object sender, RoutedEventArgs e)
{
    WebContext.Current.User.AboutText = AboutText.Text;
    WebContext.Current.User.ShareJournal = ShareJournal.IsChecked.Value;
    WebContext.Current.User.ShareFoods = ShareFoods.IsChecked.Value;
    WebContext.Current.User.ShareExercises = ShareExercises.IsChecked.Value;
    WebContext.Current.User.ShareMeasurements = ShareMeasurements.IsChecked.Value;
    WebContext.Current.User.ShareImages = ShareImages.IsChecked.Value;
    WebContext.Current.User.EnableComments = EnableComments.IsChecked.Value;

    WebContext.Current.Authentication.SaveUser((SettingsSaved) =>
    {
        if (!SettingsSaved.HasError)
            MessageBox.Show("Your public journal settings have been successfully updated");
    }, null);
}
```

这就完成了公共日记设置页面。现在用户可以登录并按自己的意愿设置公共日记的共享。他们可以共享一些数据、所有数据，或者完全不共享。现在是困难部分——创建实际的公共日记页面。创建公共日记页面所涉及的工作量无需粉饰。这将需要付出严肃的努力，所以煮一壶新鲜的咖啡——你会需要它的！

## 公共日记

完成公共日记设置页面后，你可以将注意力转向创建实际的公共日记页面。正如“设计”部分所述，此页面将提供一个区域，用于显示一些基本的“关于我”文本以及正在共享的任何食物、锻炼和测量日志条目。除了显示共享的健身日记信息外，此页面还需要为访问者提供留下基于 HTML 的评论的选项。虽然这比仅提供基本文本评论需要更多的工作，但 Silverlight 确实提供了几个类，使与 DOM 的交互相对轻松，而且，正如你将看到的，Ajax 控件工具包中的 HTML 编辑器无论如何都承担了大部分繁重的工作。





## 用户界面

在为公共日记页面启动用户界面时，你首先要通过向 Views\Journal 目录中的 Silverlight 项目添加一个名为 PublicJournal.xaml 的新 `Page` 控件来创建页面本身。设计表明，用户界面应包含一个右对齐的 `Calendar` 控件，以及位于 `Calendar` 控件左侧的“关于我”文本、当前图像和共享日志条目，充分利用所有剩余空间。设置此布局的最简单方法是使用 Silverlight 工具包中的 `DockPanel` 控件，并将 `Calendar` 控件设置为在面板右侧 `Dock`。然后，你可以向 `DockPanel` 添加一个占用所有剩余可用空间的 `StackPanel` 控件。以下 XAML 显示了此初始设置：

![](img/48bd489c833bd759ce4dd6ba5f9656fe_387_0.png)

```
<Style x:Key="PublicJournalCalendarStyle" TargetType="controls:Calendar">
    <Setter Property="SelectionMode" Value="SingleDate" />
    <Setter Property="toolkit:DockPanel.Dock" Value="Right" />
</Style>
<Style x:Key="ProfileStackPanelStyle" TargetType="StackPanel">
    <Setter Property="toolkit:DockPanel.Dock" Value="Left" />
    <Setter Property="Margin" Value="0,0,10,0" />
</Style>
<Style x:Key="DockPanel.LastChildFill" Value="True" />
<toolkit:DockPanel x:Name="Calendar" Style="{StaticResource PublicJournalCalendarStyle}" />
<StackPanel x:Name="MainStackPanel" Style="{StaticResource ProfileStackPanelStyle}" >
</StackPanel>
</toolkit:DockPanel>
```

代码片段 PublicJournal.xaml

完成此步骤后，你可以开始向 StackPanel 添加控件，首先是一个 Grid 控件，它将容纳当前选定日期的“关于我”文本和当前图像（如果存在）。

![](img/48bd489c833bd759ce4dd6ba5f9656fe_387_1.png)

```
<Style x:Key="ImageBorderStyle" TargetType="Border">
    <Setter Property="BorderBrush" Value="#FF000000" />
    <Setter Property="Background" Value="#FFFFFFFF" />
    <Setter Property="BorderThickness" Value="1" />
    <Setter Property="Width" Value="175" />
    <Setter Property="Height" Value="200" />
</Style>
<Style x:Key="ImageStyle" TargetType="Image">
    <Setter Property="Stretch" Value="Fill" />
</Style>
<Style x:Key="ImageTextStyle" TargetType="TextBlock">
    <Setter Property="Margin" Value="0,10,0,0" />
    <Setter Property="HorizontalAlignment" Value="Center" />
</Style>
<Grid>
    <Grid.ColumnDefinitions>
        <ColumnDefinition Width="*" />
        <ColumnDefinition Width="Auto" />
    </Grid.ColumnDefinitions>
    <TextBlock x:Name="AboutText" Grid.Column="0" />
<StackPanel Grid.Column="1">
    <Border Style="{StaticResource ImageBorderStyle}">
        <Image x:Name="CurrentImage"
               Style="{StaticResource ImageStyle}" />
    </Border>
    <Border>
        <TextBlock Text="Current Image"
                   Style="{StaticResource ImageTextStyle}" />
    </Border>
</StackPanel>
</Grid>
```

代码片段 PublicJournal.xaml

如果用户决定共享其食物、运动和测量日志条目，则需要提供 DataGrid 控件来显示这些条目。出于显而易见的原因，访问者不应被允许修改这些 DataGrid 控件中的数据，因此你需要修改现有的 DataGrid 控件，移除任何 cellEditingTemplate 列并将 DataGrid 控件设置为 ReadOnly。在以下代码中，你可以看到食物日志 DataGrid 只读版本所需的 XAML 声明。由于其他 DataGrid 控件声明非常相似，因此未在此代码片段中包含。

![](img/48bd489c833bd759ce4dd6ba5f9656fe_388_0.png)

```
<Style x:Key="ReadOnlyDataGrid" TargetType="data:DataGrid">
    <Setter Property="AutoGenerateColumns" Value="False" />
    <Setter Property="IsReadOnly" Value="True" />
    <Setter Property="Margin" Value="0,10,0,0" />
    <Setter Property="HorizontalScrollBarVisibility" Value="Auto" />
    <Setter Property="CanUserResizeColumns" Value="True" />
    <Setter Property="CanUserReorderColumns" Value="True" />
    <Setter Property="Visibility" Value="Collapsed" />
    <Setter Property="Visibility" Value="Collapsed" />
    <Setter Property="ColumnWidth" Value="SizeToHeader" />
</Style>
<data:DataGrid x:Name="FoodLogGrid" Style="{StaticResource ReadOnlyDataGrid}">
    <data:DataGrid.Columns>
        <data:DataGridTemplateColumn Header="Foods">
            <HeaderStyle>
                <StaticResource DataGridColumnHeaderCentered />
            </HeaderStyle>
            <DataTemplate>
                <TextBlock Text="{Binding Path=Food.name}" />
            </DataTemplate>
        </data:DataGridTemplateColumn.CellTemplate>
    </data:DataGridTemplateColumn>
    <data:DataGridTemplateColumn>
        <data:DataGridTemplateColumn Header="Servings">
            <HeaderStyle>
                <StaticResource DataGridColumnHeaderCentered />
            </HeaderStyle>
            <DataTemplate>
                <TextBlock Text="{Binding Path=servings}" />
            </DataTemplate>
        </data:DataGridTemplateColumn.CellTemplate>
    </data:DataGridTemplateColumn>
    <data:DataGridTemplateColumn>
        <data:DataGridTemplateColumn Header="Serving Size"
            HeaderStyle="{StaticResource DataGridColumnHeaderCentered}"
            <DataTemplate>
<TextBlock Text="{Binding Path=Food.serving_size}"
Style="{StaticResource DataGridTextBlock}" />
<data:DataTemplate>
<data:DataGridTemplateColumn.CellTemplate>
<data:DataTemplate>
<data:DataGridTemplateColumn Header="Fat" HeaderStyle="{StaticResource DataGridHeaderCentered}">
<data:DataGridTemplateColumn.CellTemplate>
<data:DataTemplate>
<TextBlock Text="{Binding Path=Food.fat}"
Style="{StaticResource DataGridTextBlockCentered}" />
<data:DataTemplate>
<data:DataGridTemplateColumn.CellTemplate>
<data:DataTemplate>
<data:DataGridTemplateColumn Header="Carb" HeaderStyle="{StaticResource DataGridHeaderCentered}">
<data:DataGridTemplateColumn.CellTemplate>
<data:DataTemplate>
<TextBlock Text="{Binding Path=Food.carbohydrate}"
Style="{StaticResource DataGridTextBlockCentered}" />
<data:DataTemplate>
<data:DataGridTemplateColumn.CellTemplate>
<data:DataTemplate>
<data:DataGridTemplateColumn Header="Pro" HeaderStyle="{StaticResource DataGridHeaderCentered}">
<data:DataGridTemplateColumn.CellTemplate>
<data:DataTemplate>
<TextBlock Text="{Binding Path=Food.protein}"
Style="{StaticResource DataGridTextBlockCentered}" />
<data:DataTemplate>
<data:DataGridTemplateColumn.CellTemplate>
</data:DataGrid>
```

代码片段 PublicJournal.xaml

完成所有这些设置后，你需要开始创建评论区域。关于评论，有两点需要考虑：

- 你需要一个区域来显示 HTML 评论。如前所述，尽管 Silverlight 不直接支持 HTML，但你仍可以在 Silverlight 应用程序中显示 HTML。诀窍是将 HTML 元素直接叠加在插件之上。为支持此功能，你需要对主 FitnessTrackerPlus.aspx 页面中的 Silverlight 插件声明进行小更改。

要显示叠加层，你需要将 Windowless 属性设置为 true，如以下代码所示：

```
<object data="data:application/x-silverlight-2,"
type="application/x-silverlight-2" width="100%" height="100%">
<param name="source" value="ClientBin/FitnessTrackerPlus.xap"/>
<param name="minRuntimeVersion" value="3.0.40624.0" />
<param name="autoUpgrade" value="true" />
<param name="Windowless" value="true" />
```

代码片段 FitnessTrackerPlus.aspx

![](img/48bd489c833bd759ce4dd6ba5f9656fe_389_0.png)

你需要在页面上的某个位置放置一个 DIV 元素，用于显示 HTML 评论。其基本原理是，你将从数据库中检索评论，然后在后台代码中为每条评论创建单独的 DIV 元素。随后，你将把这些 DIV 元素作为子元素添加到 FitnessTrackerPlus.aspx 页面上的主 DIV 中。以下代码是占位符 DIV 元素的声明，该元素将用于显示所有公共日记评论：

```
<div id="comment_area" style="position:absolute;top:0px;left:0px;width:600px;display:none;"></div>
```

代码片段 FitnessTrackerPlus.aspx

从此代码片段中你会注意到，该 DIV 绝对定位于 0, 0 且默认不显示。默认情况下，你不希望此占位符可见，直到确定用户已在其公共日记页面上启用评论。关于 DIV 的位置，你将在后台代码中使用 Silverlight 的 HTML DOM Bridge 功能动态调整其大小和位置，以确保评论出现在页面的正确位置。为了在页面上正确定位此 DIV，你需要某种参考点。基本上，一个 Silverlight 元素应充当此 DIV 的占位符。Grid 控件非常适合此目的，因此你可以在最后一个 DataGrid 控件下方直接添加一个。以下代码显示了占位符 Grid 的声明：

```
<Style x:Key="CommentAreaStyle" TargetType="Grid">
   <Setter Property="HorizontalAlignment" Value="Center" />
</Style>
<Grid x:Name="CommentArea" Style="{StaticResource CommentAreaStyle}" />
```

代码片段 PublicJournal.xaml

目前，关于评论区域你只需关注这些。其余工作将在后台代码中完成。用户界面上最后需要的项目是实际的评论表单。这并不十分困难，可以使用 Grid 和一些 TextBox 控件来实现。以下 XAML 声明显示了添加到评论 Grid 占位符控件下方的页面评论输入表单：

```
<Style x:Key="CommentHeaderStyle" TargetType="TextBlock">
   <Setter Property="FontSize" Value="16" />
   <Setter Property="FontWeight" Value="Bold" />
   <Setter Property="Margin" Value="0,20,0,10" />
</Style>
<Style x:Key="CommentFormStyle" TargetType="Grid">
   <Setter Property="Margin" Value="0,10,0,0" />
   <Setter Property="HorizontalAlignment" Value="Center" />
</Style>
<Style x:Key="CommentEntryDataStyle" TargetType="TextBox">
   <Setter Property="Height" Value="300" />
   <Setter Property="Width" Value="500" />
   <Setter Property="HorizontalAlignment" Value="Left" />
   <Setter Property="Margin" Value="10,0,0,5" />
</Style>
<Style x:Key="CommentEntryTextBoxStyle" TargetType="TextBox">
```





```xml
<Setter Property="Height" Value="25" />
<Setter Property="Width" Value="250" />
<Setter Property="HorizontalAlignment" Value="Left" />
<Setter Property="Margin" Value="10,0,0,5" />
</Setter>
<Style x:Key="CommentSubmitStyle" TargetType="Button">
    <Setter Property="HorizontalAlignment" Value="Right" />
    <Setter Property="Margin" Value="10,10,0,0" />
</Setter>
<Grid x:Name="CommentForm" Style="{StaticResource CommentFormStyle}">
    <Grid.RowDefinitions>
        <RowDefinition Height="Auto" />
        <RowDefinition Height="Auto" />
        <RowDefinition Height="Auto" />
        <RowDefinition Height="Auto" />
        <RowDefinition Height="Auto" />
    </Grid.RowDefinitions>
    <Grid.ColumnDefinitions>
        <ColumnDefinition Width="Auto" />
        <ColumnDefinition Width="*" />
    </Grid.ColumnDefinitions>
    <Grid.RowDefinitions>
        <TextBlock Grid.Row="0" Grid.Column="0" Grid.ColumnSpan="2" Text="Leave Your Comments" Style="{StaticResource CommentHeaderStyle}" />
        <TextBlock Grid.Row="1" Grid.Column="0" Text="Name:" />
        <TextBlock Grid.Row="2" Grid.Column="0" Text="Website (Optional):" />
        <TextBlock Grid.Row="3" Grid.Column="0" Text="Comment:" />
        <TextBox x:Name="Name" Grid.Row="1" Grid.Column="1" Style="{StaticResource CommentEntryTextBoxStyle}" />
        <TextBox x:Name="Website" Grid.Row="2" Grid.Column="1" Style="{StaticResource CommentEntryTextBoxStyle}" />
        <TextBox x:Name="Comment" Grid.Row="3" Grid.Column="1" Style="{StaticResource CommentEntryDataStyle}" />
        <Button x:Name="Submit" Grid.Row="4" Grid.Column="1" Content="Submit" Style="{StaticResource CommentSubmitStyle}" />
    </Grid.RowDefinitions>
</Grid>
```

## 代码片段 PublicJournal.xaml

评论输入窗体中声明的控件不言自明。与 JournalComment 对象相关的每个属性都有一个 TextBox。不过，这里有一个例外，即 Comment TextBox 本身。设计使用 AJAX Control Toolkit 中的 Editor 控件来提供评论输入。由于这也是另一个基于 HTML 的控件，您需要一个相应的 Silverlight 控件作为 Editor 控件的占位符。您实际上不会直接在代码隐藏中使用 CommentArea Grid 控件或 Comment TextBox 控件。这两个控件的作用严格限于为其 HTML 对应项提供参考点。代码隐藏逻辑负责将基于 HTML 的 DIV 元素直接移动到这些 Silverlight 控件上方，因此用户将看到基于 HTML 的 DIV，而不是 TextBox 或 Grid 控件。

用户界面的最后一个元素是 AJAX Control Toolkit 中的 Editor 控件。为此，您需要先按照以下步骤将程序集添加到 ASP.NET 项目中：

- 1. 打开 FitnessTrackerPlus.aspx 文件并右键单击“工具箱”区域。
- 2. 当菜单选项出现时，选择“添加选项卡”并将新选项卡命名为 Ajax Control Toolkit。
- 3. 在新建的选项卡中右键单击并选择“选择项”菜单选项。这将打开一个窗口，让您浏览 AjaxControlToolkit.dll 文件。选择 DLL 后，工具箱选项卡将填充所有可用的工具包控件。
- 4. 您只需要 Editor 工具，因此可以将其拖放到主 FitnessTrackerPlus.aspx 页面上的名为 comment_editor 的新 DIV 中。此时，您应该拥有一个带有 Editor 控件的新 DIV，如以下代码所示：

![](img/48bd489c833bd759ce4dd6ba5f9656fe_392_0.png)

```
<%@ Register Assembly="AjaxControlToolkit"
    Namespace="AjaxControlToolkit.HTML.Editor" TagPrefix="asp" %>
<div id="comment_editor" style="position:absolute;
    top:0px;left:0px;display:none;">
    <asp:Editor runat="server" ID="CommentEditor" NoScript="true" />
</div>
```

## 代码片段 FitnessTrackerPlus.aspx

Editor 控件提供了一个名为 NoScript 的出色属性，它会自动删除可能已添加到控件中的任何 JavaScript。由于要求和设计规定不允许使用 JavaScript，您将把 NoScript 属性设置为 true。

此时，您已拥有公共日记页所需的所有 HTML 和 XAML 声明。Silverlight 插件已正确设置，以支持您将使用的 HTML 覆盖技巧。所需的占位符控件已添加到 FitnessTrackerPlus.aspx 和 PublicJournal.aspx 页面中。当您运行应用程序并导航到公共日记页时，您应该看到 HTML 评论如图 9-5 所示出现，并且数据输入窗体应包含直接覆盖在窗体上的 HTML Editor 控件，如图 9-6 所示。

![](img/48bd489c833bd759ce4dd6ba5f9656fe_392_1.png)

![](img/48bd489c833bd759ce4dd6ba5f9656fe_393_0.png)

图 9-6

## 数据库

对于数据库层实现，您需要按照“设计”部分概述的方式创建 journal_comments 表。再次说明，为此请执行以下步骤：

- 1. 右键单击 FitnessTrackerPlus 数据库并添加名为 journal_comments 的新表。
- 2. 添加设计中定义的所有列，并确保将 ID 字段设置为自增标识字段以及表的主键。
- 3. 建立外键关系，将 user_id 字段与 users 表中的 ID 字段关联起来。这样就可以加载每个用户公共日记页的所有评论。图 9-7 显示了创建表后您应该得到的数据库图。

![](img/48bd489c833bd759ce4dd6ba5f9656fe_393_1.png)

图 9-7

## 数据访问

创建所需的数据库表后，您需要向项目添加新的 LINQ to SQL 文件以创建所需的实体。在此情况下，您应执行以下步骤：

- 1. 添加名为 Journal.dbml 的新 LINQ to SQL 类文件。
- 2. 将 journal_comments 表拖动到设计器上。
- 3. 将 journal_comment 实体重命名为 JournalComment。
- 4. 重新生成 ASP.NET 项目。

此时，您将拥有所需的 JournalComment 实体，您即将创建的 DomainService 将使用此实体。图 9-8 显示了完成此步骤后您应该得到的更新的 LINQ to SQL 文件。

![](img/48bd489c833bd759ce4dd6ba5f9656fe_394_0.png)

## 业务逻辑

在完成数据库表和数据访问层后，是时候再次转向业务逻辑了。本章剩余部分的大部分工作都花费在业务逻辑层和代码隐藏中。用户界面需要一个新的 DomainService 类，以支持公共日记评论的显示和创建，请执行以下步骤：

- 1. 向 ASP.NET 项目添加新的 DomainService。
- 2. 将其命名为 JournalService。
- 3. 选择新创建的 JournalDataContext 和 JournalComment 实体。
- 4. 您还需要选中“启用编辑”和“为元数据生成关联类”选项。

当访问者到达特定公共日记页时，请注意某些信息在用户界面层不可用。例如，尽管在正常情况下，可以使用 WebContext.Current.User 对象轻松检索所有公共日记设置，但对于尚未登录 FitnessTrackerPlus 的匿名用户而言，这些设置不可用。公共日记页需要访问这些设置，以确定向访问者提供哪些数据（如果有）。出于安全考虑，您并不真的想简单地返回包含完整用户配置文件的 UserInformation 对象，因为它还包括电子邮件地址、密码和其他特定于用户的设置。公共日记页不需要任何这些信息，因此，与其返回整个 UserInformation 对象，不如寻找一个替代方案。

在大多数情况下，使用 WCF RIA Services 时，您将返回使用 Entity Framework 或 LINQ to SQL 定义的实体类集合，但在此情况下，您只想返回一个包含少数几个字段的自定义对象，该对象未使用 LINQ to SQL 代码生成器生成。如您在上一章中所见，使用 WCF RIA Services 时，您并不严格局限于返回预定义的实体；您也可以只需几行额外代码即可返回简单的 POCO 对象。在此情况下，您只需要一个包含 user_id 和公共日记设置的对象；因此，在 JournalService.cs 文件中，您应该创建一个名为 publicJournalSettings 的新类。添加所需属性后，您应该执行以下操作以确保公开自定义类：

- 在类声明上方直接添加 [EnableClientAccess()] 特性。
- 选择一个属性作为实体的唯一键。在此情况下，即为 user_name 属性。





以下代码显示了您需要创建的 PublicJournalSettings 类：

```
[EnableClientAccess()]
public class PublicJournalSettings
{
    [Key]
    public string user_name { get; set; }
    public string about_text { get; set; }
    public int user_id { get; set; }

    public bool share_foods { get; set; }
    public bool share_exercises { get; set; }
    public bool share_measurements { get; set; }
    public bool share_images { get; set; }
    public bool enable_comments { get; set; }
}
```

代码片段 JournalService.cs

拥有用于保存公共日历属性的简单类后，您可以向 JournalService 添加一个方法，该方法返回正在查询的公共日历页面的公共日历设置。在以下代码片段中，自定义 MembershipProvider 首先用于检索 UserInformation 对象的实例，该对象仅使用从客户端传递并在从查询字符串中提取后的 user_name 参数。

```
public PublicJournalSettings GetPublicJournalSettings(string user_name)
{
    // Check the profile for the selected user and see if they have enabled
    // sharing of their public journal

    FitnessTrackerPlus.Web.Providers.MembershipProvider provider =
        MembershipProvider as FitnessTrackerPlus.Web.Providers.MembershipProvider;
    UserInformation user = provider.GetUserByUserName(user_name) as
        UserInformation;

    if (user.Profiles[0].share_journal)
    {
        return new PublicJournalSettings
        {
            user_name = user.username,
            user_id = user.id,
            share_foods = user.Profiles[0].share_foods,
            share_exercises = user.Profiles[0].share_exercises,
            share_measurements = user.Profiles[0].share_measurements,
            share_images = user.Profiles[0].share_images,
            enable_comments = user.Profiles[0].enable_comments,
            about_text = user.Profiles[0].about_text
        };
    }

    return null;
}
```

代码片段 JournalService.cs

请注意，一旦您拥有有效的 UserInformation 对象，就可以直接访问 Profiles 集合。在此示例中，由于您不为每个用户支持多个配置文件，因此只需使用集合中的第一个 Profile。如果出于某种原因用户决定根本不共享其日历，则将返回一个 null PublicJournalSettings 对象。然后，公共日历页面的代码隐藏可以在请求的公共日历没有可用设置时将用户重定向回 FitnessTrackerPlus 主页。

此 DomainService 中需要的唯一其他操作是支持检索和创建与公共日历关联的任何评论。预期是代码隐藏将首先调用 GetPublicJournalSettings 方法，此时不仅可以访问所有设置，还可以访问正在查询的公共日历的 _user_id。出于此原因，在实际检索评论时，您可以使用 user_id 而不是 user_name。以下代码显示了 GetJournalComments 方法，该方法检索与特定用户公共日历关联的所有评论，以及 InsertJournalComment，它只是简单地在数据库中创建一个新评论：

![](img/48bd489c833bd759ce4dd6ba5f9656fe_396_0.png)

```
public IQueryable<JournalComment> GetJournalComments(int user_id)
{
    return this.Context.JournalComments.Where(e => e.user_id == user_id).OrderByDescending(e => e.entry_date);
}

public void InsertJournalComment(JournalComment journalComment)
{
    this.Context.JournalComments.InsertOnSubmit(journalComment);
}
```

代码片段 JournalService.cs

## 用户界面代码隐藏

此时，您应该已具备处理公共日历代码隐藏页面所需的一切。这里有大量工作要做，该页面可能会迅速变得非常复杂，因此在深入代码之前，让我们快速查看一下需要完成的各项工作以及应该执行的顺序：

- 为访问公共日历页面提供唯一 URL。
- 将评论 DIV 元素直接定位在关联的 Silverlight 占位符控件上方。
- 访客到达页面时加载公共日历设置。
- 确定应向访客显示哪些数据（如果有）。
- 加载并显示与日历关联的任何 HTML 评论。
- 处理日历日期选择，以便访客可以查看先前记录的条目。
- 捕获并提交访客发布的任何 HTML 评论。

此前您已为公共日历页面创建了用户界面，但目前背后没有真正的功能。您也没有实际访问该页面的方法，因此列表中的第一项工作是提供访客可用来访问公共日历页面的唯一 URL。Silverlight 导航框架为这个问题提供了完美的解决方案。通过将简单的查询字符串变量与 App.xaml 文件中设置的 URI 映射方案相结合，您可以为用户提供其公共日历页面的唯一 URL，该 URL 可以加书签并直接访问。目标是设置 http://www.fitnessrackerplus.com/#Journals/username 格式的 URL。为此，您只需将以下内容添加到 UriMapper 声明中：

```
<uri:UriMapping Uri="Journals/{username}" MappedUri="/Views/Journal/PublicJournal.xaml?user={username}" />
```

如您所见，任何以“Journals/username”结尾的 URL 都将映射到 PublicJournal.xaml 页面。映射的 URL 还包含名为 user 的查询字符串变量，其中包含要加载的公共日历页面的用户名。建立此映射后，任何给定用户的公共日历页面的完整 URL 变为 http://www.fitnessrackerplus.com/FitnessTrackerPlus.aspx#Journals/username。这仍然有点冗长，但在 Silverlight 中，URL 中仍然需要 # 字符。如果您有兴趣为用户提供更易于记忆的 URL，可以将此概念进一步扩展，添加 ASP.NET URL 重写功能，该功能采用 http://www.fitnessrackerplus.com/username 等更简单的格式。此重写功能负责将简单 URL 映射到 Silverlight 所需的 URL。由于 Silverlight 版本的 URL 可以加书签且是唯一的，因此对于 FitnessTrackerPlus 的第一个版本来说已足够。如果任何用户开始表达对更短 URL 的需求，您始终可以在未来版本中添加此额外的 ASP.NET 步骤来满足他们的需求。

在创建用户界面时，您添加了一些占位符控件，这些控件将用作在 .ASPX 页面上定位评论 DIV 元素的参考点。您应该有一个用于评论区域本身的 DIV，以及一个用于保存 AJAX 控件工具包中 Editor 控件的 DIV。在公共日历页面上，您有一个名为 CommentArea 的 Grid 控件，它将充当 CommentArea DIV 的参考点。您还有一个名为 Comment 的 TextBox 控件，它将用作 comment_editor DIV 的参考点。如果此时仅使这两个 DIV 元素可见，您会发现它们都出现在屏幕左上角的插件上方。当然，这并不特别有用，因此您需要添加一个方法，该方法负责将这些 DIV 元素的大小和位置直接调整到其占位符对应物上方。

在添加此方法之前，请考虑，该方法不仅需要在首次加载页面时调用，还需要在用户使用 ScrollViewer 控件的任何时候调用。当用户滚动时，该方法会移动占位符控件的位置，但覆盖的 DIV 元素不会自动保持同步。因此，每当页面滚动时都需要调用此方法。最佳位置是在 ScrollViewer 控件的 LayoutUpdated 事件中。此前您已将 ScrollViewer 控件添加到静态 Globals 类，因此您应该可以访问它及其事件。将事件处理程序连接到定位评论控件只需一行代码：

```
Globals.MainScroll.LayoutUpdated += (se, ev) => { PositionCommentControls(); };
```





解决了调用定位方法的合适位置的问题；现在来看看 PositionCommentControls 方法的完整实现，并拆解其工作原理：

```
private void PositionCommentControls()
{
    UIElement root = Application.Current.RootVisual as UIElement;
    GeneralTransform gt = Comment.TransformToVisual(root);
    Point pos = gt.Transform(new Point(0, 0));

    HtmlElement editor = HtmlPage.Document.GetElementById("comment_editor");
    HtmlElement comments = HtmlPage.Document.GetElementById("comment_area");

    editor.SetStyleAttribute("top", pos.Y.ToString() + "px");
    editor.SetStyleAttribute("left", pos.X.ToString() + "px");
    editor.SetStyleAttribute("width", Comment.ActualWidth.ToString() + "px");
    editor.SetStyleAttribute("height", Comment.ActualHeight.ToString() + "px");

    gt = CommentArea.TransformToVisual(root);
    pos = gt.Transform(new Point(0, 0));

    comments.SetStyleAttribute("top", pos.Y.ToString() + "px");
    comments.SetStyleAttribute("left", pos.X.ToString() + "px");
}
```

代码片段 PublicJournal.aspx.cs

由于 comment_area 和 comment_editor DIV 元素是绝对定位的，你可以使用 HtmlPage 类的 SetStyleAttribute 方法将这些 DIV 元素直接定位在其 Silverlight 占位符控件之上。关键在于知道占位符控件的坐标。这就是前面代码片段中所示的 TransformToVisual 方法派上用场的地方。要执行此操作，请执行以下步骤：

- 1. 获取 RootVisual 对象，它是 Silverlight 应用程序中所有控件的父对象。
- 2. 获取 Comment 占位符控件并调用 TransformToVisual，传入根对象。这将为你提供 Comment 控件相对于 RootVisual 的坐标。
> 请务必注意，你可以对任何 UIElement 控件执行此操作，因此可以轻松检索相对于另一个控件的坐标。
- 3. 获取 Comment 控件的坐标后，只需使用相同的坐标设置 comment_editor DIV 元素的定位即可。
- 4. 确保 comment_editor DIV 的大小与 Comment 占位符控件相同。为此，你要使用 Comment 控件的 ActualWidth 和 ActualHeight 属性。

完全定位 comment_editor DIV 后，需要对 comment_area DIV 执行相同的操作。你有一个占位符 Grid 控件，comment_area DIV 将覆盖在其上。你只需使用相同的 TransformToVisual 方法来获取占位符 Grid 控件相对于应用程序根的坐标，并相应地定位 comment_area。在两次对 TransformToVisual 方法的调用中，你都传入一个 Point 对象，它只是告诉 TransformToVisual 方法在计算坐标时要使用的任何偏移量。在这两种情况下，你都不会传入任何偏移量。相反，你只是从应用程序根的左上角开始检索坐标。

在从先前创建的 JournalService 加载公共日志页面上的任何数据之前，你添加一个 Loaded 事件处理程序来设置一些必需的控件事件处理程序。在以下代码中，Loaded 事件确保每个日志页面使用的 DataGrid 显示技巧也在此页面上使用。这确保第一个 DataGrid 列扩展以填充任何剩余屏幕空间，消除通常显示的最后一个 DataGrid 列右侧的空白区域。Loaded 事件还为各个 DataGrid 控件设置 ItemsSource 属性，并为访问者更改所选日期或尝试发布新评论时添加事件处理程序。

![](img/48bd489c833bd759ce4dd6ba5f9656fe_399_0.png)

```
Loaded += (s, e) =>
{
    Globals.MainScroll.LayoutUpdated += (se, ev) =>
    {
        PositionCommentEntry();

        DataGridHelper.ResizeGrid(0, FoodLogGrid);
        DataGridHelper.ResizeGrid(0, CardioLogGrid);
        DataGridHelper.ResizeGrid(0, WeightTrainingLogGrid);
        DataGridHelper.ResizeGrid(0, ActivityLogGrid);
        DataGridHelper.ResizeGrid(0, MeasurementLogGrid);
    };

    Calendar.SelectedDate = Time.Now;
    Calendar.SelectedDatesChanged += (se, ev) => { LoadPublicJournal(); });

    AboutText.Text = "";

    FoodLogGrid.ItemsSource = foodContext.FoodLogEntries;
    MeasurementLogGrid.ItemsSource =
        measurementContext.MeasurementLogEntries;

    Submit.Click += new RoutedEventHandler(Submit_Click);
};
```

代码片段 PublicJournal.xaml.cs

代码隐藏文件中的下一步是实际加载公共日志页面所需的数据。将 URL 映射到带查询字符串的 URL 的主要原因是，以便你知道应该在此页面上加载哪个用户的数据。此查询字符串变量在 OnNavigatedTo 事件处理程序中可用。

在以下代码中，用户名从查询字符串中提取并检索 PublicJournalSettings 对象。如果返回 null 对象，则该特定用户已拒绝共享其公共日志页面，因此访问者将被重定向到主 FitnessTrackerPlus 主页。否则，将调用 LoadPublicJournal 方法，该方法负责实际检索用户决定共享的任何数据。

```
protected override void OnNavigatedTo(NavigationEventArgs e)
{
    string user = NavigationContext.QueryString["user"];

    // Load the public journal settings for the requested user
    // if the public journal settings instance is null than that
    // user has not elected to share their journal
    if (!String.IsNullOrEmpty(user))
    {
        Title = String.Format("{0}'s Fitness Journal", user);
        try
        {
            JournalContext.Load<PublicJournalSettings>(journalContext.
                GetPublicJournalSettingsQuery(user),
                (JournalLoaded) =>
                {
                    if (JournalLoaded.HasError)
                    {
                        JournalLoaded.MarkErrorAsHandled();
                    }

                    var enumerator = JournalLoaded.Entities.GetEnumerator();

                    if (enumerator.MoveNext())
                    {
                        if (enumerator.Current != null)
                        {
                            // At this point we have a valid PublicJournal
                            // object so the user is currently sharing
                            // journal information now we need to look
                            // at what options have been enabled
                            settings = enumerator.Current;
                            LoadPublicJournal();
                        }
                        else
                            NavigationService.Navigate(new Uri("Home",
                                UriKind.Relative));
                    }
                });
        }
        catch (Exception)
        {
            NavigationService.Navigate(new Uri("Home", UriKind.Relative));
        }
    }
    else
        NavigationService.Navigate(new Uri("Home", UriKind.Relative));
}
```

代码片段 PublicJournal.xaml.cs

接下来要查看的区域是 LoadPublicJournal 方法，该方法负责实际加载任何共享数据和评论。在以下代码片段中，将检查各种设置以查看它们是否已启用。如果是，则将相应的数据加载到各个 DataGrid 控件中。除了加载数据外，用户界面控件的 Visibility 属性还会根据用户是否决定共享关联信息而切换。

![](img/48bd489c833bd759ce4dd6ba5f9656fe_401_0.png)

```
private void LoadPublicJournal()
{
    if (settings != null)
    {
        if (settings.share_foods)
        {
            foodContext.Load<FoodLogEntry>(foodContext.
                GetFoodLogEntriesQuery(settings.user_id, Calendar.SelectedDate.Value, false));
            FoodLogGrid.Visibility = Visibility.Visible;
        }
        else
            FoodLogGrid.Visibility = Visibility.Collapsed;

        if (settings.share_exercises)
        {
            exerciseContext.Load<ExerciseLogEntry>(exerciseContext.
                GetExerciseLogEntriesQuery(Calendar.SelectedDate.Value, settings.user_id,
                LoadBehavior.RefreshCurrent, (EntriesLoaded) =>
                {
                    if (!EntriesLoaded.HasError)
                    {
                        CardioLogGrid.ItemsSource =
                        EntriesLoaded.Entities.Where(ev => ev.Exercise.exercise_type == 1);
                        WeightTrainingLogGrid.ItemsSource =
                        EntriesLoaded.Entities.Where(ev => ev.Exercise.exercise_type == 2);
                        ActivityLogGrid.ItemsSource =
                        EntriesLoaded.Entities.Where(ev => ev.Exercise.exercise_type == 3);
                    }, null);

                    CardioLogGrid.Visibility = Visibility.Visible;
                    WeightTrainingLogGrid.Visibility = Visibility.Visible;
                    ActivityLogGrid.Visibility = Visibility.Visible;
                });
        }
        else
        {
            CardioLogGrid.Visibility = Visibility.Collapsed;
            WeightTrainingLogGrid.Visibility = Visibility.Collapsed;
        }
    }
}
```



## Code snippet PublicJournal.xaml.cs

```csharp
ActivityLogGrid.Visibility = Visibility.Collapsed;
}
if (settings.share_measurements)
{
    measurementContext.LoadMeasurementLogEntry>(measurementContext.
    GetMeasurementLogEntriesQuery(settings.user_id, Calendar.SelectedDate.Value));
}
else
MeasurementLogGrid.Visibility = Visibility.Collapsed;
if (settings.share_images)
{
    measurementContext.LoadMeasurementImage>(measurementContext.
    GetMeasurementImageQuery(settings.user_id, Calendar.SelectedDate.Value),
    LoadBehavior.RefreshCurrent, (ImageLoaded) =>
    {
    if (!ImageLoaded.HasError)
    {
    BitmapImage updatedImage = null;
    MeasurementImage currentImage =
    ImageLoaded.Entities.FirstOrDefault<MeasurementImage>();
    if (currentImage != null)
    {
    #if DEBUG
    updatedImage = new BitmapImage(new
    Uri(String.Format("http://localhost:52490/UploadedImages/{0}",
    ImageLoaded.Entities.First<MeasurementImage>().UriKind.Absolute));
    #else
    updatedImage = new BitmapImage(new
    Uri(String.Format("http://fitnesstrackerplus.com/UploadedImages/{0}",
    finalFileName), UriKind.Absolute));
    #endif
    // This is necessary to ensure that Silverlight
    // refreshes the image even though the file name
    // remains the same
    updatedImage.CreateOptions =
    BitmapCreateOptions.IgnoreImageCache;
    CurrentImage.Source = updatedImage;
    }
    else
    CurrentImage.Source = new BitmapImage(new
    Uri("/Images/image_unavailable.png", UriKind.Relative));
    }, null));
    CurrentImage.Visibility = Visibility.Visible;
}
}
else
    CurrentImage.Visibility = Visibility.Collapsed;
    if (settings.enable_comments)
    {
        HtmlPage.Document.GetElementById("comment_area").
            SetStyleAttribute("display", "");
        HtmlPage.Document.GetElementById("comment_editor").
            SetStyleAttribute("display", "");
        LoadComments();
        CommentForm.Visibility = Visibility.Visible;
    }
    else
    {
        HtmlPage.Document.GetElementById("comment_area").
            SetStyleAttribute("display", "none");
        HtmlPage.Document.GetElementById("comment_editor").
            SetStyleAttribute("display", "none");
        CommentForm.Visibility = Visibility.Collapsed;
        AboutText.Text = settings.about_text;
    }
}
```

此方法中需要特别注意的一个方面是使用 `HtmlPage` 类来切换 `comment_area` 和 `comment_editor` DIV 元素的显示。此前我提到过，Silverlight 可以轻松访问承载插件的页面的 DOM。使用此功能所需的类位于 `System.Windows.Browser` 命名空间中。提供对 DOM 访问的类是 `HtmlPage` 类。在这个类中，你会发现一系列来自 Silverlight 代码隐藏页面的有用方法，可以直接操作 DOM 对象。在这种情况下，你首先需要检查该用户的公共日记页面是否启用了评论功能。如果启用，则需要使 FitnessTrackerPlus.aspx 页面上的 DIV 元素可见。在以下代码片段中，请注意如何使用 `Document` 实例的 `GetElementById` 和 `SetStyleAttribute` 方法来访问并使 `comment_area` 和 `comment_editor` DIV 元素可见。

使这两个 DIV 元素都可见后，下一项任务是加载与此公共日记关联的任何评论，并为从数据库中检索到的每条评论创建单独的 DIV 元素。在以下代码中请注意，在实际创建任何评论之前，你需要清除 `comment_area` 的 `innerHTML` 属性。这可以防止在从数据库重新加载评论时，`comment_area` DIV 中出现重复评论。

## Code snippet PublicJournal.xaml.cs

```csharp
private void LoadComments()
{
    journalContext.Load<JournalComment>(journalContext.
    GetJournalCommentsQuery(settings.user_id), LoadBehavior.RefreshCurrent,
    (CommentsLoaded) =>
    {
    if (!CommentsLoaded.HasError)
    {
        HtmlPage.Document.GetElementById("comment_area").
        SetProperty("innerHTML", "");
    }
    foreach (JournalComment comment in CommentsLoaded.Entities)
        CreateComment(comment);
    }, null);
}
```

为评论创建每个单独的 DIV 元素再次需要 HtmlPage 类。设计要求每条评论由三个独立的 DIV 元素组成——一个用于标题，一个用于评论文本，一个用于页脚。标题 div 基本上是以超链接形式发布评论的访问者姓名。该超链接会在新浏览器窗口中打开评论表单中发布的网站。由于网站字段被视为可选，如果网站字段为空，则必须提供一个无功能的链接。下一个 DIV 元素包含发布到数据库的实际 HTML。作为安全预防措施，在发布 HTML 时，你使用了 `HttpUtility.Encode` 方法对原始 HTML 进行了编码。你还将 Editor 控件设置为禁用 JavaScript 代码的发布，因此在这方面应该没问题。不过，在将内容设置到 `comment_text` DIV 之前，你需要使用 `HttpUtility.Decode` 方法。以下代码展示了 `CreateComment` 方法的完整实现，该方法将每组评论 DIV 元素追加到主 `comment_area`：

![](img/48bd489c833bd759ce4dd6ba5f9656fe_404_0.png)

## Code snippet PublicJournal.xaml.cs

```csharp
private void CreateComment(JournalComment comment)
{
    string headerText = "";
    StringBuilder builder = new StringBuilder();
    if (String.IsNullOrEmpty(comment.website))
        headerText = String.Format("Posted By: <a href=\"#\">{0}</a>",
        comment_name);
    else
    {
        if (comment.website.IndexOf("http://") == 0)
            headerText = String.Format("Posted By: <a href=\"{0}\" target=\"_blank\">{1}</a>", comment.website, comment_name);
        else
            headerText = String.Format("Posted By: <a href=\"http://{0}\" target=\"_blank\">{1}</a>", comment.website, comment_name);
    }
    HtmlElement headerDiv = HtmlPage.Document.CreateElement("div");
    HtmlElement commentDiv = HtmlPage.Document.CreateElement("div");
    HtmlElement footerDiv = HtmlPage.Document.CreateElement("div");
    headerDiv.CssClass = "comment_header";
    commentDiv.CssClass = "comment_text";
    footerDiv.CssClass = "comment_footer";
    headerDiv.SetProperty("innerHTML", headerText);
    commentDiv.SetProperty("innerHTML", HttpUtility.HtmlDecode(comment.comment));
    footerDiv.SetProperty("innerHTML", String.Format("Posted on {0}",
        comment.entry_date.ToShortDateString()));
    HtmlElement comment_area = HtmlPage.Document.GetElementById("comment_area");
    comment_area.AppendChild(headerDiv);
    comment_area.AppendChild(commentDiv);
    comment_area.AppendChild(footerDiv);
    CommentArea.Width = Convert.ToInt32(HtmlPage.Document.GetElementById("comment_area").
        GetProperty("offsetWidth"));
    CommentArea.Height = Convert.ToInt32(HtmlPage.Document.GetElementById("comment_area").
        GetProperty("offsetHeight"));
}
```

## Code snippet PublicJournal.aspx.cs

在方法末尾，请注意 Silverlight CommentArea Grid 控件如何调整其自身的宽度和高度属性，以匹配 `comment_area` DIV 元素的总大小。这是通过检索 `offsetWidth` 和 `offsetHeight` 属性来实现的。你调整 CommentArea Grid 控件的大小，因为尽管 `comment_area` DIV 元素会随着追加到其中的每个子元素而增长，但 Silverlight 插件的大小将保持不变。DOM 中 DIV 元素大小的变化不会自动增加 Silverlight 页面的大小。这对于少量评论有效，但很快评论就会流出页面，访问者无法看到它们。不要忘记，尽管评论看起来是嵌入在 Silverlight 页面中的，但它们实际上只是叠加在插件之上，不会影响 Silverlight 页面本身的大小。通过随着 DIV 元素本身一起增长 CommentArea Grid 的大小，你确保 Silverlight 页面的总大小继续增长，并且父级 ScrollViewer 控件会扩展以包含所有可用评论。

本章的最后一项任务是将 HTML 评论保存到数据库。评论输入表单要求访问者至少提供姓名和消息。访问者还可以输入可选的网站（如果愿意）。通过使用基于 AJAX 的 Editor 控件，访问者可以轻松创建基于 HTML 的评论。当用户单击 Submit 按钮时，你首先会创建一个新的 `JournalComment` 对象，并设置 `name`、`website`、`user_id` 和 `entry_date` 字段。然后，你需要从 Editor 控件中获取 HTML 数据。

为此，你需要在主 FitnessTrackerPlus.aspx 页面上调用一些 JavaScript。Editor 控件的好处在于，你可以通过 JavaScript 使用一些客户端


ASP.NET AJAX 中可用的函数。从 JavaScript 访问标准 ASP.NET 控件一直很麻烦，通常需要在代码隐藏中使用服务器控件的 ClientID 属性动态注册客户端脚本。从一开始，AJAX Control Toolkit 控件就是以客户端编程为目标开发的，因此无需诉诸服务器端脚本注入，你可以直接使用 $find 方法从 JavaScript 访问 Toolkit 中的任何控件。在这种情况下，你需要在主页面上编写几个 JavaScript 方法，一个用于清除 Editor 控件，另一个用于获取在控件中输入的 HTML。以下代码应放在 FitnessTrackerPlus.aspx 页面的顶部：

![](img/48bd489c833bd759ce4dd6ba5f9656fe_406_0.png)

```
<head runat="server">
    <title>FitnessTrackerPlus</title>
    <script language="javascript" type="text/javascript">
        function setEditorContent(content) {
            $find('CommentEditor').set_content(content);
        }
        function getEditorContent() {
            return $find('CommentEditor').get_content();
        }
    </script>
</head>
```

## 代码片段 FitnessTrackerPlus.aspx

如你所见，Editor 控件提供名为 set 和 get_content 的客户端方法，你可以使用它们来访问控件的原始 HTML 内容。从 Silverlight 调用这些方法就像使用 HtmlPage.Window.Invoke 方法一样简单，该方法允许你调用 Silverlight 插件所在页面上存在的任何 JavaScript 方法。在以下 Submit 处理程序的代码中，将调用 getEditorContent 方法，并在将结果发送到数据库之前使用 HtmlEncoder 辅助方法对其进行 HTML 编码。虽然已设置 Editor 控件的 NoScript 选项，但 HTML 编码只是增加了一层安全性。

![](img/48bd489c833bd759ce4dd6ba5f9656fe_406_1.png)

```
private void Submit_Click(object sender, RoutedEventArgs e)
{
    JournalComment comment = new JournalComment();
    comment.name = Name.Text;
    comment.website = Website.Text;
    comment.comment = HttpUtility.HtmlEncode(HtmlPage.Window.
        Invoke("getEditorContent", null) as string);
    comment.user_id = settings.user_id;
    comment.entry_date = DateTime.Now;
    journalContext.JournalComments.Add(comment);
    journalContext.SubmitChanges((CommentSubmitted) =>
    {
        if (CommentSubmitted.HasError)
        {
            LoadComments();
        }
        Name.Text = "";
        Website.Text = "";
        HtmlPage.Window.Invoke("setEditorContent", "");
    }, null);
}
```

*代码片段 PublicJournal.xaml.cs*

## 摘要

本章内容涵盖了方方面面。你学习了如何通过为用户提供其健身日记的公开版本，向 FitnessTrackerPlus 添加一些基本的社交网络组件。得益于导航框架，用户可以使用直接指向公开日记页面的固定 URL 与他人共享其面向公众的日记。你还应该很好地了解如何将 HTML 元素集成到自己的 Silverlight 应用程序中，尽管目前没有原生 HTML 支持。正如你所见，你可以轻松利用此 HTML 覆盖技巧来使用来自 ASP.NET 或其他 AJAX 库的现有 AJAX 服务器端控件。请记住，当将插件的 Windowless 模式设置为 true 时，你会遭受性能损失。将 HTML 集成到自己的 Silverlight 应用程序时，必须权衡 HTML 集成的好处与 Windowless 模式可能带来的性能损失。

延续社交网络主题，下一章将指导你如何与流行的社交网络站点 MySpace 进行集成。这样做，你将为用户提供另一种共享健身信息的选择。如果他们目前不属于像 MySpace 这样的现有社交网络，他们可以使用你刚刚创建的公开日记功能。或者，如果他们更愿意在已经投入时间的社交网络站点上共享健身数据，你也会给他们提供这样做的选项。

## 社交网络

## 使用 Silverlight 开发 MySpace 应用程序

本章介绍了如何将 FitnessTrackerPlus 的数据与流行的社交网络站点 MySpace 集成。FitnessTrackerPlus 的用户目前可以通过你刚刚完成的公开日记页面与他人共享其健身进度。但是，在某些情况下，这些用户已经在另一个社交网络站点上进行了投资。这些用户可能希望只是在另一个现有的社交网络站点上共享他们的健身日记，而不是将朋友和家人送到另一个 URL。目前互联网上有许多不同的社交网络站点，为本书支持每一个站点都不切实际。相反，我将重点介绍可以说是最大的社交网络站点之一——MySpace。尽管本章不可能对整个 MySpace 开发者 API 和 OpenSocial 平台进行彻底的考察，但你将能够逐步了解如何在 Silverlight 中开发 MySpace 应用程序，并在本章结束时为 FitnessTrackerPlus 的用户提供另一种与朋友、家人以及互联网上任何其他人共享其健身进度的选项。

## 问题

上一章创建的公开日记页面为 FitnessTrackerPlus 的用户提供了一个绝佳工具，以便获得他人对其个人健身进度的反馈。它为网站提供了一种类似社交网络的元素，真正鼓励用户与他人在线共享他们的食物、锻炼和测量日志。当然，在当今时代，你不能假设用户一定会抓住机会保持又一个社交网络页面的更新。对于这部分用户，公开日记页面是另一个需要与朋友和家人共享的链接，如果他们想跟上该特定用户的动态的话。这些用户很可能已经在 MySpace、Facebook 或 Twitter 等大型社交网络站点上的一个或所有站点上拥有账户和共享信息。为了让每个人都满意，你应该提供某种与这些站点的集成，允许用户将通常会在其公开日记页面上共享的信息发布到他们选择的社交网络站点。因为 MySpace、Facebook 和 Twitter 拥有如此庞大的用户基础，你会希望在 FitnessTrackerPlus 的第一个版本中专注于与这三个站点中的至少一个进行集成。

在决定支持哪个社交网络站点时，你必须考虑几件事。首先，你需要确定你的集成目标是什么。这些社交网络站点中的大多数都提供某种 API，允许你作为开发者检索成员个人资料信息、好友详细信息和其他项目。在 FitnessTrackerPlus 的例子中，你实际上只是试图模仿公开日记页面上可用的一些行为，以便 FitnessTrackerPlus 的用户有另一种共享其信息的选项。在这种情况下，你可能实际上不需要朋友、视频、状态等信息。你实际上只希望将食物、锻炼和测量日志嵌入到个人资料页面中。这个集成目标应该会让你倾向于选择 Facebook 或 MySpace 这样的站点，而不是 Twitter，因为你可能有大量信息要共享，而 Twitter 限制一定数量的字符。

为这个第一个版本的 Silverlight 做社交网络选择时需要考虑的另一件事是，因为你正在使用 Silverlight，所以你选择的社交网络站点理想情况下应将 Silverlight 支持作为其标准 API 产品的一部分。与支持 Silverlight 的站点集成会容易得多，因为你不一定需要诉诸各种 JavaScript 和 HTML DOM Bridge 技巧来实现此功能。这并不是说应该避免这些事情，只是说如果你能找到一个将这些操作封装为更易于使用的托管代码的 API，你的工作就会轻松得多。

## 设计

本章的“设计”部分从头到尾介绍了如何创建一个将与社交网络站点 MySpace 完全集成的 Silverlight 应用程序。如“问题”部分所述，此功能的目标之一是选择一个在其标准 API 产品中提供对基于 Silverlight 的解决方案支持的社交网络站点。MySpace 已经宣布并提供了一个 Silverlight SDK，使与其 OpenSocial 平台的集成变得轻而易举。凭借 MySpace 应用程序中的官方 Silverlight 支持，选择 MySpace 作为 FitnessTrackerPlus 初始版本的平台是合理的。

## MySpace

曾几何时，MySpace 毫无疑问是 Web 上最大的社交网络站点。它在 Facebook、Twitter 或任何其他主要网站之前突然崭露头角。MySpace 对乐队来说变得非常有用，乐队利用该网站传播音乐片段、新闻和巡演日期。它基本上消灭了单个乐队网站的概念。MySpace 在年轻的互联网人群中继续增长受欢迎程度，很快似乎每个人都有一个要共享的 MySpace 页面。在位居榜首几年后，MySpace 遇到了一些成长的阵痛，但被以超过 5 亿美元的价格收购并非其中之一。MySpace 必须迅速处理的问题之一是迅速涌现的竞争站点。当然，也许最大的竞争对手是 Facebook，仅仅几年内，Facebook 就超越 MySpace 成为领先的社交网络站点。



随着 Facebook 人气的迅速增长，MySpace 显然必须重塑自己，以在社交网络领域赢回关键的市场份额。也许 Facebook 巨大增长的主要原因之一，是它是最早向第三方开发者开放整个平台的社交网站之一。这一决定，与 Apple 推出 iPhone 应用程序开发时所做的决定不谋而合，导致成千上万个自定义 Facebook 应用在成员个人资料页面上被突出显示。Facebook 立即吸引了全网的开发者加入该网站并创建这些自定义应用。API 的开发者友好且商业友好的服务条款甚至提供了从一些极受欢迎的应用中产生潜在收入的机会。然而，MySpace 很快也跟风，创建了自己的开发者 API，以便第三方开发者可以转到“另一个”大型社交网站并开始开发自定义应用。

MySpace 通过与流行的 OpenSocial 平台合作，继续发展其开发者平台，OpenSocial 平台旨在创建一个可在多个社交网站上运行的标准化 API。最近，就本书而言最重要的是，MySpace 已添加对基于 Silverlight 的应用程序的官方支持。这些完整的 Silverlight 应用程序可以直接嵌入到成员的主页或个人资料页面中。这种官方支持包括 MySpace Silverlight SDK 的优秀测试版。这个新 SDK 包装了 OpenSocial 平台的一部分所需的 JavaScript 调用，并包含几个 Silverlight 控件，您可以使用这些控件将 MySpace 数据与您自己的 Silverlight 应用程序集成。

## MySpace Silverlight SDK

目前，编写基于 Silverlight 的 MySpace 应用程序的最佳可用解决方案是使用 MySpace Silverlight SDK。该 SDK 目前处于测试版阶段，因此您应该注意，本书中对方法或控件的任何引用，虽然在撰写时有效，但可能会随每个新版本而更改。SDK 可在 CodePlex 网站 http://myspacesilverlight.codeplex.com 上获得。当您访问该网站时，您会发现 SDK 本身提供了几个可以拖放到 Silverlight XAML 页面中的控件。这些控件中的每一个都包装了 OpenSocial JavaScript 平台的现有功能。SDK 控件不是强迫您将 JavaScript 与 Silverlight 代码混合，而是利用 Silverlight 的 HTML DOM Bridge 功能向 OpenSocial API 提供异步调用。表 10-1 列出了撰写时存在的测试版中可用的控件。

| 控件 | 描述 |
|---|---|
| MySpacePeopleRequest | 加载应用程序所有者或查看者的好友详细列表 |
| MySpacePersonRequest | 加载指定所有者或查看者的应用程序的详细个人资料信息 |
| MySpaceVideoRequest | 加载指定所有者或查看者的应用程序的个人资料视频 |

由于该 SDK 目前处于非常早期的测试阶段，我将只关注 FitnessTrackerPlus 应用程序所需的控件。您将使用的控件是 MySpacePersonRequest 控件，它将为您提供一种简单的方法来检索当前托管 FitnessTrackerPlus 应用程序的个人资料页面所有者关联的 MySpace 显示名称。MySpacePersonRequest 控件提供对几乎所有可用 MySpace 个人资料属性的访问。该控件使用名为 RequestFields 的属性，以便您有选择指定要返回的确切数据。这些选项可以通过指定您要返回的属性的 OpenSocial 字符串表示形式来轻松设置。如果您将 RequestFields 属性留空，则该控件将默认尝试加载所有可用属性。表 10-2 显示了可以使用 MySpacePersonRequest 控件返回的可能字段列表。

### 表 10-2：MySpace OpenSocial 个人资料属性

| 属性 | REQUESTFIELDS 字符串 |
| :--- | :--- |
| AboutMe | opensocial.Person.Field.ABOUT_ME |
| Age | opensocial.Person.Field.AGE |
| BodyType | opensocial.Person.Field.BODY_TYPE |
| Books | opensocial.Person.Field.BOOKS |
| Children | opensocial.Person.Field.CHILDREN |
| CurrentLocation | opensocial.Person.Field.CURRENT_LOCATION |
| DateOfBirth | opensocial.Person.Field.DATE_OF_BIRTH |
| Drinker | opensocial.Person.Field.DRINKER |
| Ethnicity | opensocial.Person.Field.ETHNICITY |
| Gender | opensocial.Person.Field.GENDER |
| HasApp | opensocial.Person.Field.HAS_APP |
| Heroes | opensocial.Person.Field.HEROES |
| ID | opensocial.Person.Field.ID |
| Interests | opensocial.Person.Field.INTERESTS |
| Jobs | opensocial.Person.Field.JOBS |
| LargeImage | opensocial.Person.Field.LARGE_IMAGE |
| LookingFor | opensocial.Person.Field.LOOKING_FOR |
| MediumImage | opensocial.Person.Field.MEDIUM_IMAGE |
| Movies | opensocial.Person.Field.MOVIES |
| Music | opensocial.Person.Field.MUSIC |
| Name | opensocial.Person.Field.NAME |
| NetworkPresence | opensocial.Person.Field.NETWORK_PRESENCE |
| Nickname | opensocial.Person.Field.NICKNAME |
| ProfileSong | opensocial.Person.Field.PROFILE_SONG |
| ProfileUrl | opensocial.Person.Field.PROFILE_URL |
| ProfileVideo | opensocial.Person.Field.PROFILE_VIDEO |
| RelationshipStatus | opensocial.Person.Field.RELATIONSHIP_STATUS |
| Religion | opensocial.Person.Field.RELIGION |
| SexualOrientation | opensocial.Person.Field.SEXUAL_ORIENTATION |
| Smoker | opensocial.Person.Field.SMOKER |
| Status | opensocial.Person.Field.STATUS |
| ThumbnailImage | opensocial.Person.Field.THUMBNAIL_URL |
| TVShows | opensocial.Person.Field.TV_SHOWS |
| Urls | opensocial.Person.Field.URLS |

MySpacePersonRequest 还有一个名为 IdSpec 的其他必需属性，用于确定将检索哪个人的个人资料数据。该属性的可能值包括应用程序的查看者或所有者。我将稍后更详细地介绍此概念，但目前您可以从中得出结论：如果将 IdSpec 属性设置为查看者选项，则将加载查看应用程序的人的个人资料信息。或者，如果您为该属性使用所有者值，则将加载托管应用程序的人员页面所有者的个人资料信息。例如，如果您访问托管 FitnessTrackerPlus MySpace 应用程序的页面（如 http://www.myspace.com/fitnesstrackerplus），您将被视为应用程序的查看者，而 MySpace 用户 FitnessTrackerPlus 将被视为所有者。

## FitnessTrackerPlus — MySpace Application

将社交网络组件添加到 FitnessTrackerPlus 的主要目标是允许用户共享其食物、锻炼和测量日志信息。如您所见，公共日记页面的实现涉及使用只读 dataGrid 控件来显示信息。由于已决定为 FitnessTrackerPlus 的第一个版本与 MySpace 集成，下一个决定是您想使用哪种集成选项。在上一节中，我提到了适用于 MySpace 应用程序的新 MySpace Silverlight SDK。由于这似乎提供了阻力最小的路径，您很可能会选择这条路线，但在做出最终决定之前，您应该先了解其他可用选项。

通过访问 MySpace 开发者页面 http://developer.myspace.com，您将看到可以带您前往文档、调试工具、新闻等的链接。此时，您有兴趣了解可用的开发选项，因此如果您访问文档页面，您将看到三个选项，如图 10-1 所示。

![](img/48bd489c833bd759ce4dd6ba5f9656fe_413_0.png)

图 10-1

您的集成选项如下：

- MySpaceApps：这是您最可能为 FitnessTrackerPlus 使用的解决方案，它涉及创建直接嵌入到成员主页或个人资料页面上的应用程序。还有一个单独的画布页面，仅托管应用程序本身。图 10-2 显示了一个示例体育应用程序，该应用程序已添加到 FitnessTrackerPlus 个人资料页面。是的，即使是 FitnessTrackerPlus 也有自己的 MySpace 页面！

- MySpaceID：这为您的应用程序提供了将 MySpace 数据集成到您自己的应用程序中的功能。该应用程序不必托管在 MySpace 上，并为您提供合并好友更新、个人资料数据等更多内容的功能。对于 FitnessTrackerPlus，这确实不是一个好选项，因为您并不真的有兴趣在 FitnessTrackerPlus 网站上的任何地方显示 MySpace 数据。也许，将来您可以考虑一些有趣的用途，但目前这个选项可能不是您要找的。

- Post to MySpace：也许是最简单的使用方式，Post to MySpace 非常适合快速将 HTML 数据发布到 MySpace 个人资料页面。如果 FitnessTrackerPlus 是完全用 ASP.NET 编写的，您将能够为选择此集成选项提出非常有力的论据。




## FitnessTrackerPlus

上次登录：昨天

查看我的图片

发送消息

添加评论

![](img/48bd489c833bd759ce4dd6ba5f9656fe_414_0.png)

| 详情 | |
|---|---|
| 性别 | 男性 |
| 状态 | 单身 |
| 星座 | 处女座 |

| 统计和心情 | |
|---|---|
| 心情 | 良好 |
| 体型 | 运动员型 |
| 身高 | 5'10" |
| 种族 | ... |
| 宗教 | ... |
| 吸烟 | ... |
| 饮酒 | ... |
| 教育 | ... |
| 职业 | ... |
| 收入 | ... |

关于我

我想认识的人：

FitnessTrackerPlus 是一个在切尔滕纳姆创建的活跃健身追踪系统，允许您每天记录健身、锻炼和测量数据。

我想认识的人：

## 体育新闻

![](img/48bd489c833bd759ce4dd6ba5f9656fe_414_1.png)

## 朋友空间（前 2 名）

- FitnessTrackerPlus 有 7 位朋友。查看全部 | 添加 | 查看
- Tom Anderson
- FitnessTrackerPlus

## 评论

要使用“发布到 MySpace”功能，您首先需要复制以下代码并将其放置在您的 ASPX 页面上。

```
<form id="myspacepostto" method="post"
action="http://www.myspace.com/index.cfm?fuseaction=postto"
target="_blank">
<input type="hidden" name="t" value="TITLE_GOES_HERE" />
<input type="hidden" name="c" value="CONTENT_GOES_HERE" />
<input type="hidden" name="u" value="URL_GOES_HERE" />
<input type="hidden" name="t" value="RETURN_URL_GOES_HERE" />
<input type="hidden" name="l" value="LOCATION_GOES_HERE" />
<a href="#"
onclick="href=getElementById('myspacepostto').submit();return false;">
<img src="http://c.myspacecdn.com/cms/post_myspace_icon.gif"
border="0" alt="Post To MySpace!" /> Share on MySpace!</a>
</form>
```

接下来，您只需将 value 属性替换为您的应用程序值即可。名为 c 的 <input> 标签是您放置需要发布的任何 HTML 内容的位置。在大多数情况下，之前的代码需要动态创建，因此您很可能会在代码隐藏文件中创建此完整代码字符串以及要发布的 HTML。对于 FitnessTrackerPlus，您可以设想生成包含所有食物、锻炼和测量日志条目的 HTML 表格，并使用此方法将其发布到 MySpace 个人资料页面。但是，此方法需要编写大量代码，而且，由于 MySpace 应用程序已经有 Silverlight SDK 可用，因此坚持使用该方案更合理。

在查看了所有可用的集成选项后，通过全功能 Silverlight 应用程序与 MySpace 集成仍然是最合理的。这样，您可以利用一些现有代码以及为公共日志创建的 XAML。但是，在开始之前，您应该查看一份快速的要求列表，以确保在实施过程中没有遗漏任何内容。

## 要求

- 在 DataGrid 控件中显示食物、锻炼和测量日志条目。
- DataGrid 控件应为只读；查看嵌入式应用程序的访问者不得修改条目。
- 应用程序应同时从 MySpace 会员主页和个人资料页面可见。

在您能够填充所需的 `DataGrid` 控件之前，需要解决一个额外的问题。由于 MySpace 应用程序对任何 MySpace 会员开放，您不一定能在 MySpace 帐户与相应的 FitnessTrackerPlus 用户之间建立链接来检索日志条目。

所有 MySpace 会员都必须创建一个唯一的显示名称，MySpace 将其用作会员个人资料页面直接 URL 的一部分。例如，可以通过输入直接 URL `http://www.myspace.com/FitnessTrackerPlus` 来找到 FitnessTrackerPlus 的 MySpace 页面。在这种情况下，显示名称将是 FitnessTrackerPlus。为了显示正确的日志条目，您需要为 FitnessTrackerPlus 用户提供一种方法，将其 MySpace 显示名称与其 FitnessTrackerPlus 帐户关联。这样，当 MySpace 应用程序加载时，它应该能够使用 MySpace API 获取当前显示名称，并针对 FitnessTrackerPlus 数据库进行查找，以确定要为其加载条目的正确 FitnessTrackerPlus 用户。

举例来说，假设有一个名为 Bill 的 FitnessTrackerPlus 用户，他拥有一个 MySpace 帐户，其 MySpace 帐户的 URL 为 `http://www.myspace.com/Bill`。在这种情况下，MySpace 显示名称就是 Bill。现在他决定将 FitnessTrackerPlus 应用程序添加到他的个人资料页面，但此时该应用程序不知道自己位于谁的个人资料页面上。使用 MySpace API 中可用的方法，FitnessTrackerPlus MySpace 应用程序可以发现它正在运行在 Bill 的 MySpace 个人资料页面上，并将其与他相应的 FitnessTrackerPlus 帐户关联，从而使应用程序能够加载和显示他的食物、锻炼和测量日志条目。

大致就是这些。目前，您在这个应用程序中确实不需要更多内容了。将来，您可能决定添加一些使用好友列表和状态更新等功能的特性，但目前这些基本功能就是您所需要的全部。话虽如此，让我们开始设计应用程序本身吧。

### 用户界面

FitnessTrackerPlus MySpace 应用程序的用户界面将非常简单。它应仅包含一个 `StackPanel` 控件，用于承载食物、锻炼和测量日志条目的 `DataGrid` 控件。由于应用程序托管在 MySpace 个人资料页面后，您对其整体大小控制不大，因此您应该计划将所有这些控件包装在 `ScrollViewer` 中，以防 `DataGrid` 控件溢出主屏幕。

### 数据库

您需要对数据库中现有的 profiles 表进行一些修改，以适应新的 MySpace 应用程序。首先，必须添加一个列，用于确定用户是否希望在 MySpace 应用中共享其信息。然后，您需要一个额外的列来保存 MySpace 显示名称。表 10-3 显示了更新后的 profiles 表。

### 表 10-3: profiles

| 列名 | 类型 | 描述 |
| --- | --- | --- |
| id | int | 配置文件的唯一标识字段。 |
| current_theme | varchar(100) | 首选网站主题。 |
| about_text | varchar(max) | 要在公共日志页面上显示的用户描述文本。 |
| share_journal | bit | 启用/禁用在公共日志页面上共享任何信息。同时启用/禁用通过自定义 URL 访问该页面的功能。 |
| share_foods | bit | 启用/禁用共享食物日志条目。 |
| share_exercises | bit | 启用/禁用共享锻炼日志条目。 |
| share_measurements | bit | 启用/禁用共享测量日志条目。 |
| share_images | bit | 启用/禁用共享测量图像。 |
| enable_comments | bit | 启用/禁用 HTML 评论的发布和显示。 |
| enable_myspace_sharing | bit | 启用/禁用在 MySpace 应用程序中共享健身日志数据。 |
| myspace_name | varchar(100) | MySpace 显示名称。 |
| user_id | int | 关联用户的 ID。 |

### 数据访问

在数据访问层中，您将对 Profile LINQ to SQL 类进行必要的修改，以反映对 profiles 表所做的更改。通常，最简单的方法是从设计器中删除实体，然后将新副本拖放回屏幕上。此时生成项目将重新生成 Profile 实体类的新版本。

### 业务逻辑

业务逻辑层需要进行多项更改。由于数据库中的附加字段正在添加到 profiles 表中，您需要修改 ProfileProvider、AuthenticationService 和 web.config，以确保这些新属性通过现有的 ASP.NET Profile 对象公开。完成这些更改后，您需要向现有的 JournalService 添加一个新方法，该方法将返回关联的 MySpace 显示名称对应的正确用户 ID。

### 用户界面代码隐藏

在代码隐藏中，您必须首先检索托管 FitnessTrackerPlus 应用程序的 MySpace 会员个人资料页面的显示名称。然后您需要检索 FitnessTrackerPlus



与 MySpace 账户关联的 ID，以便随后检索当天的任何食物、锻炼或测量日志条目。最后，将 DataGrid 控件绑定到已加载的任何条目。

## SOLUTION

本章“解决方案”部分将指导你完成使用 MySpace Silverlight SDK 创建 MySpace 应用程序的整个过程。该应用程序模仿了 FitnessTrackerPlus 的公共日记功能，即在 DataGrid 控件中显示食物、锻炼和测量日志条目。此应用程序将显示在成员的 MySpace 主页以及其个人资料页面上。

## Getting Started

创建 FitnessTrackerPlus MySpace 应用程序的第一步是在 MySpace 上设置一个开发者帐户。当然，不言而喻，你还需要一个标准的 MySpace 帐户。

Follow these steps:

- 1. 注册开发者帐户后，你会收到一封包含确认链接的电子邮件，点击该链接即可激活新帐户。完成所有这些操作后，你就可以开始工作了。如果你从主开发者页面 developer.myspace.com 点击 Build 链接，你会看到两个选项，如图 10-3 所示。

![](img/48bd489c833bd759ce4dd6ba5f9656fe_418_0.png)

- 2. 一个选项是创建完整的 MySpace 应用程序，另一个选项是创建将使用 MySpace ID 平台的新应用程序。对于 FitnessTrackerPlus，你选择 MySpace 应用程序选项。选择 MySpace Apps 选项后，你会看到 Create App 页面。如图 10-4 所示，你必须输入一些关于应用程序的基本信息，包括应用程序标题。你还必须同意服务条款。

![](img/48bd489c833bd759ce4dd6ba5f9656fe_419_0.png)

### FIGURE 10-4

- 3. 完成此步骤后，你将看到应用程序详细信息页面。对于此页面，你只需关注“编辑应用程序信息”和“编辑应用程序源”选项卡。首先点击“编辑应用程序信息”选项卡，因为你仍需要输入关于新应用程序的更多详细信息。图 10-5 显示了完整的应用程序信息页面。此时，常规应用程序设置应已从上一步填充，因此你应从“应用程序类别”和“默认画廊语言”开始；对于 FitnessTrackerPlus，主要语言是英语，我能找到的最匹配类别是体育。

![](img/48bd489c833bd759ce4dd6ba5f9656fe_420_0.png)

### FIGURE 10-5

- 4. 完整填写此页面非常重要，因为 MySpace 成员将使用类别等内容来查找你的应用程序。当然，外面有成千上万个应用程序，因此你还需要依靠口碑来让人们找到你的应用程序。在图 10-5 中，有一个名为 OAuth 设置的部分和一个名为 OAuth 使用者密钥的字段。此密钥用于你的应用程序将对 OpenSocial 平台进行的任何调用。

加载页面时，此字段会自动填充，因此当你到达此页面时，你的密钥应该已经设置好。你还需要确保在“其他设置”部分中，首选 OpenSocial 版本设置为 0.8。编写本文时，基于 Silverlight 的解决方案需要使用 OpenSocial 0.8。

- 5. 你需要转到“编辑应用程序源”选项卡。在应用程序开发期间，你将大部分时间都花在这里。页面首次加载时，你会看到用于画布、个人资料和主页屏幕的三个选项卡。画布页面是一个单独的 MySpace 页面，仅托管你的自定义应用程序。它与任何主页或个人资料页面完全分开，通常在成员想要使用应用程序但不将其实际添加到其主页或个人资料页面时使用。它也恰好是调试应用程序的绝佳位置，因为运行时它提供了最多的屏幕空间。主页是成员登录 MySpace 后看到的第一个页面。你可以为该页面提供完全不同的用户界面，因为可用空间可能受到严格限制。MySpace 现在允许对主页进行比以前多得多的自定义，因此应用程序的用户可能已经为你预留了更多空间。

- 6. 在最后一个选项卡上，你放置要在成员个人资料页面上显示的用户界面。所有操作都在个人资料页面上进行，它是最能模仿你试图通过 FitnessTrackerPlus 公共日记功能实现的目标的页面。可以肯定的是，这是你最想集中精力的选项卡。事实上，如果你愿意，你还可以选择完全禁用主页，这将防止用户在其主页上显示应用程序。然而，目前，让我们不要限制应用程序的使用。尽管主页上的屏幕空间不大，你仍应为成员提供该选项。

- 7. 默认情况下，所有三个选项卡都显示 HTML/JavaScript 源选项作为默认值。对于 FitnessTrackerPlus 应用程序，这是正确选项，因此你应保持原样。HTML/JavaScript 源框是你放置 Silverlight 对象实际声明的位置，但目前，如果你将其留空并点击“保存应用程序源”按钮，就 MySpace 而言，你的自定义应用程序已正式构建完成。

- 8. 保存源代码后，你可以在三个选项卡中的任何一个上点击 Dev App 按钮来查看应用程序的测试。当然，因为目前还没有源代码，你只会看到一个空白屏幕。让我们现在来解决这个问题。

## FitnessTrackerPlus MySpace Application

此时，你已具备开发 MySpace 应用程序所需的一切。现在是时候将注意力转向你将要开发的 FitnessTrackerPlus MySpace 应用程序了。要求很简单，因为你只是试图开发一个显示用户食物、锻炼和测量日志条目的应用程序。在涉及任何 MySpace 特定代码之前，你首先需要一个可用的 Silverlight 应用程序来检索这些条目并在 DataGrid 控件中显示它们。要开始开发 FitnessTrackerPlus MySpace 应用程序，你首先需要向当前的 FitnessTrackerPlus 解决方案添加一个新的 Silverlight 应用程序项目。你可以将这个新 Silverlight 项目命名为 FitnessTrackerPlus MySpace。创建新项目时，不要忘记启用 WCF RIA Services 支持。项目可用后，就可以开始创建用户界面了。

## User Interface

用户界面非常简单，你可以大量借鉴之前创建公共日记页面时的工作。由于 MySpace 应用程序中屏幕空间非常宝贵，你无法完全控制成员在个人资料页面上给你的应用程序多少空间，因此你需要从这个用户界面中排除 GlobalCalendar 功能。相反，你只需在 StackPanel 中声明只读 DataGrid 控件，用于保存所有食物、锻炼和测量日志条目。同样，由于你无法完全控制个人资料页面上的空间，你的应用程序必须支持滚动，以便查看者可以看到所有数据；出于这个原因，此应用程序的主容器必须是 ScrollViewer 控件。清单 10-1 显示了用户界面所需的 XAML。

![](img/48bd489c833bd759ce4dd6ba5f9656fe_422_0.png)

### LISTING 10-1: MainPage.xaml

```xaml
<UserControl x:Class="FitnessTrackerPlusMySpace.MainPage"
xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
xmlns:data="clr-namespace:System.Windows.Controls;assembly=System.Windows.Controls.Data">
<UserControl.Resources>
<Style x:Key="ReadOnlyDataGrid" TargetType="data:DataGrid">
<Setter Property="AutoGenerateColumns" Value="False" />
<Setter Property="IsReadOnly" Value="True" />
<Setter Property="Margin" Value="0,10,0,0" />
<Setter Property="HorizontalScrollBarVisibility"
Value="Auto" />
<Setter Property="CanUserResizeColumns" Value="True" />
<Setter Property="SelectionMode" Value="Single" />
<Setter Property="Visibility" Value="Collapsed" />
<Setter Property="ColumnWidth" Value="SizeToHeader" />
</Style>
</UserControl.Resources>
<ScrollViewer>
<StackPanel>
<data:DataGrid x:Name="FoodLogGrid" Style="{StaticResource ReadOnlyDataGrid}">
<data:DataGrid.Columns>
<data:DataGridTemplateColumn Header="Foods" HeaderStyle="{StaticResource DataGridColumnHeaderCentered}">
<data:DataGridTemplateColumn.CellTemplate>
<TextBlock Text="{Binding Path=Food.name}" />
</DataTemplate>
</data:DataGridTemplateColumn.CellTemplate>
</data:DataGridTemplateColumn>
<data:DataGridTemplateColumn Header="Servings"


## 清单 10-1（续）

```
HeaderStyle="{StaticResource DataGridColumnHeaderCentered}" />
<data:DataGridTemplateColumn.CellTemplate>
<DataTemplate>
<TextBlock Text="{Binding
Path=servings}" Style="{StaticResource DataGridTextBlockCentered}" />
</DataTemplate>
</data:DataGridTemplateColumn.CellTemplate>
</data:DataGridTemplateColumn>
<data:DataGridTemplateColumn Header="Serving Size"
HeaderStyle="{StaticResource DataGridColumnHeaderCentered}" >
<data:DataGridTemplateColumn.CellTemplate>
<DataTemplate>
<TextBlock Text="{Binding
Path=Food.serving_size}" Style="{StaticResource DataGridTextBlock}" />
</DataTemplate>
</data:DataGridTemplateColumn.CellTemplate>
</data:DataGridTemplateColumn>
<data:DataGridColumn>
<data:DataGridTemplateColumn Header="CardioLog"
x:Name="CardioLogGrid" Style="{StaticResource
ReadOnlyDataGrid}">
<data:DataGrid.Columns>
<data:DataGridTemplateColumn Header="Cardio"
HeaderStyle="{StaticResource DataGridColumnHeaderCentered}" >
<data:DataGridTemplateColumn.CellTemplate>
<DataTemplate>
<TextBlock Text="{Binding
Path=Exercise.exercise_name}" Style="{StaticResource DataGridTextBlockCentered}" />
</DataTemplate>
</data:DataGridTemplateColumn.CellTemplate>
</data:DataGridTemplateColumn>
<data:DataGridTemplateColumn Header="Duration"
HeaderStyle="{StaticResource DataGridColumnHeaderCentered}" >
<data:DataGridTemplateColumn.CellTemplate>
<DataTemplate>
<TextBlock Text="{Binding
Path=duration, StringFormat='H:mm:ss'}"
Style="{StaticResource DataGridTextBlockCentered}" />
</DataTemplate>
</data:DataGridTemplateColumn.CellTemplate>
</data:DataGridTemplateColumn>
<data:DataGridTemplateColumn Header="Distance"
HeaderStyle="{StaticResource DataGridColumnHeaderCentered}" >
<data:DataGridTemplateColumn.CellTemplate>
<DataTemplate>
<TextBlock Text="{Binding
Path=distance}" Style="{StaticResource DataGridTextBlockCentered}" />
</DataTemplate>
</data:DataGridTemplateColumn.CellTemplate>
</data:DataGridTemplateColumn>
</data:DataGrid.Columns>
</data:DataGrid>
<data:DataGrid x:Name="WeightTrainingLogGrid"
Style="{StaticResource ReadOnlyDataGrid}">
<data:DataGridTemplateColumn>
<data:DataGridTemplateColumn.Header>
<TextBlock Text="Weight Training"
HeaderStyle="{StaticResource DataGridTemplateColumnHeaderCentered}">
<data:DataGridTemplateColumn.CellTemplate>
<DataTemplate>
<TextBlock Text="{Binding
Path=Exercise.exercise_name}" Style="{StaticResource DataGridTextBlockCentered}" />
</DataTemplate>
</data:DataGridTemplateColumn.CellTemplate>
</data:DataGridTemplateColumn>
<data:DataGridTemplateColumn Header="Reps"
HeaderStyle="{StaticResource DataGridTemplateColumnHeaderCentered}">
<data:DataGridTemplateColumn.CellTemplate>
<DataTemplate>
<TextBlock Text="{Binding Path=reps}" />
</DataTemplate>
</data:DataGridTemplateColumn.CellTemplate>
</data:DataGridTemplateColumn>
<data:DataGridTemplateColumn Header="Weight"
HeaderStyle="{StaticResource DataGridTemplateColumnHeaderCentered}">
<data:DataGridTemplateColumn.CellTemplate>
<DataTemplate>
<TextBlock Text="{Binding
Path=weight}" Style="{StaticResource DataGridTextBlockCentered}" />
</DataTemplate>
</data:DataGridTemplateColumn.CellTemplate>
</data:DataGridTemplateColumn>
</data:DataGrid.Columns>
<data:DataGrid x:Name="ActivityLogGrid" Style="{StaticResource
ReadOnlyDataGrid}">
<data:DataGrid.Columns>
<data:DataGridTemplateColumn Header="Activities"
HeaderStyle="{StaticResource DataGridTemplateColumnHeaderCentered}">
<data:DataGridTemplateColumn.CellTemplate>
<DataTemplate>
<TextBlock Text="{Binding
Path=Exercise.exercise_name}" Style="{StaticResource DataGridTextBlockCentered}" />
</DataTemplate>
</data:DataGridTemplateColumn.CellTemplate>
</data:DataGridTemplateColumn>
<data:DataGridTemplateColumn Header="Duration"
HeaderStyle="{StaticResource DataGridTemplateColumnHeaderCentered}">
<data:DataGridTemplateColumn.CellTemplate>
<DataTemplate>
<TextBlock Text="{Binding
Path=duration, StringFormat="'hh:mm:ss'"}"
Style="{StaticResource DataGridTextBlockCentered}" />
</DataTemplate>
</data:DataGridTemplateColumn.CellTemplate>
</data:DataGridTemplateColumn>
</data:DataGrid.Columns>
</data:DataGrid>
<data:DataGridTemplateColumn.CellTemplate>
    </data:DataGridTemplateColumn>
    <data:DataGrid.Columns>
    </data:DataGrid>
    <data:DataGrid x:Name="MeasurementLogGrid"
    Style="{StaticResource ReadOnlyDataGrid}"
    <data:DataGrid.Columns>
    <data:DataGridTemplateColumn Header="Measurements"
    HeaderStyle="{StaticResource DataGridColumnHeaderCentered}"
    <data:DataGridTemplateColumn.CellTemplate>
    <DataTemplate>
    <TextBlock Text="{Binding
    Path=Measurement.measurement_name}"
    Style="{StaticResource
    DataGridTextBlockCentered}" />
    </DataTemplate>
    </data:DataGridTemplateColumn.CellTemplate>
    </data:DataGridTemplateColumn>
    <data:DataGridTemplateColumn Header="Value"
    HeaderStyle="{StaticResource DataGridColumnHeaderCentered}"
    <data:DataGridTemplateColumn.CellTemplate>
    <DataTemplate>
    <TextBlock Text="{Binding Path=value}"
    Style="{StaticResource DataGridTextBlockCentered}" />
    </DataTemplate>
    </data:DataGridTemplateColumn.CellTemplate>
    </data:DataGridTemplateColumn>
    <data:DataGridTemplateColumn Header="Unit"
    HeaderStyle="{StaticResource DataGridColumnHeaderCentered}"
    <data:DataGridTemplateColumn.CellTemplate>
    <DataTemplate>
    <TextBlock Text="{Binding
    Path=MeasurementUnit.unit}"
    Style="{StaticResource
    DataGridTextBlockCentered}" />
    </DataTemplate>
    </data:DataGridTemplateColumn.CellTemplate>
    </data:DataGridTemplateColumn>
    </data:DataGrid.Columns>
    </data:DataGrid>
    <TextBlock x:Name="DataNotShared" Text="Data is not being
    shared for this member" />
    </StackPanel>
</ScrollViewer>
</UserControl>
```

在为 MySpace 应用程序创建用户界面后，您还需要对现有的公共日记设置页面进行一些修改。请不要忘记，您需要在此处的 FitnessTrackerPlus 上将 MySpace 显示名称与现有帐户关联，以便用正确的条目填充 DataGrid 控件。实现此目的的最简单方法是在日记设置页面上添加一个字段，让用户输入其 MySpace 显示名称，从而关联两个帐户。用户也完全可能不希望将任何数据共享到其 MySpace 帐户。为了考虑到这种可能性，您应该添加另一个 CheckBox 控件来完全启用/禁用此功能。MySpace 应用程序需要先检查成员是否已启用共享到 MySpace。如果没有，则必须显示“数据未共享”语句。以下代码显示了在公共日记设置页面上支持 MySpace 共享设置所需的附加部分。

![](img/48bd489c833bd759ce4dd6ba5f9656fe_426_0.png)

```
<CheckBox x:Name="EnableMySpace" Content="Enable MySpace Sharing:"
IsChecked="{Binding Path=EnableComments}" Style="{StaticResource
JournalCheckBoxStyle}" />
<StackPanel Style="{StaticResource AboutTextStackPanelStyle}">
<StackPanel Style="{StaticResource JournalSettingsTextStyle}" />
<TextBox x:Name="MySpaceName" Text="{Binding Path=MySpaceName}"
Style="{StaticResource MySpaceTextBoxStyle}" />
</StackPanel>
```

代码片段 journalSettings.xml

## 数据库

如前所述，您必须向现有的 profiles 表添加两个额外列，以同时支持启用/禁用 MySpace 共享功能以及关联两个帐户的 MySpace 显示名称。再次，您应使用 SQL Server Management Studio 编辑表并添加所需列。完成此操作后，您将得到更新后的 profiles 表，如图 10-6 所示的数据库关系图。

| profiles |
| :--- |
| v |
| current_theme |
| about_text |
| share_journal |
| share_photos |
| share_videos |
| share_images |
| share_messages |
| enable_comments |
| enable_ratings |
| myspace_name |
| myspace_page_name |
| user_id |

图 10-6

## 数据访问

数据访问层中所需的唯一工作是更新 Profile 实体类，以反映已添加到 profiles 表的新列。实现此目的的最简单方法是打开 Users.dbml 文件并删除 Profile 实体定义；然后将 profiles 表拖回设计器并重新生成。现在，Profile 条目将更新以包含其他属性。图 10-7 显示了反映更改的更新后的 Users.dbml 文件。




![](img/48bd489c833bd759ce4dd6ba5f9656fe_427_0.png)

## 图 10-7

## 业务逻辑

实现业务逻辑时，需要执行多项任务。虽然可以使用现有的 Food、Exercise 和 Measurement 服务来检索日志条目，但仍需对 Profile、Authentication 和 Journal 服务进行一些修改，以检索 MySpace 应用程序设置，并当然将 MySpace 显示名称与用户的 FitnessTrackerPlus 账户关联起来。首先需要更改的是自定义 ProfileProvider 类，这些更改从 web.config 文件开始。在对提供程序类进行任何修改之前，首先需要让 ASP.NET 了解已添加到 profiles 表的其他字段。以下代码显示了 web.config 文件中经过修改的 profile 部分，该部分为这些新字段添加了支持。

```
<profile enabled="true" automaticSaveEnabled="false"
    defaultProvider="FitnessTrackerPlusProfileProvider">
    <providers>
    <clear/>
    <add name="FitnessTrackerPlusProfileProvider"
    type="FitnessTrackerPlus.Web.Providers.ProfileProvider"/>
    </providers>
    <properties>
    <add name="Current_Theme" type="String"
    customProviderData="currentTheme;varchar;100"/>
    <add name="AboutText" type="String"
    customProviderData="about_text;varchar;max"/>
    <add name="ShareJournal" type="Bool"
    customProviderData="share_journal;bit"/>
    <add name="ShareFoods" type="Bool"
    customProviderData="share_foods;bit"/>
    <add name="ShareExercises" type="Bool"
    customProviderData="share_exercises;bit"/>
    <add name="ShareMeasurements" type="Bool"
    customProviderData="share_measurements;bit"/>
    <add name="ShareImages" type="Bool"
    customProviderData="share_images;bit"/>
    <add name="EnableComments" type="Bool"
    customProviderData="enable_comments;bit"/>
    <add name="EnableMySpace" type="Bool"
    customProviderData="enable_my_space;bit"/>
    <add name="MySpaceName" type="String"
    customProviderData="myspace_name;varchar;100"/>
    </properties>
</profile>
```

### 代码片段 web.config

更新 web.config 文件后，必须修改之前使用过的自定义 ProfileProvider 类的 GetPropertyValues 和 SetPropertyValues 方法。以下代码显示了应添加到 ProfileProvider.cs 文件的更新后的 ProfileProvider 方法。

![](img/48bd489c833bd759ce4dd6ba5f9656fe_428_0.png)

```
public override SettingsPropertyValueCollection
GetPropertyValues(SettingsContext context,
SettingsPropertyCollection collection)
{
    SettingsPropertyValueCollection valueCollection = new
    SettingsPropertyValueCollection();
    try
    {
        Profile profile = GetProfile(context["UserName"] as string);
        // If a profile was found then loop through all profile properties and
        // assign appropriate values
        if (profile != null)
        {
            foreach (SettingsProperty property in collection)
            {
                SettingsPropertyValue propertyValue = new
                SettingsPropertyValue(property);
                switch (property.Name)
                {
                    case "CurrentTheme":
                    {
                        propertyValue.PropertyValue = profile.current_theme;
                        break;
                    }
                    case "AboutText":
                    {
                        propertyValue.PropertyValue = profile.about_text;
                        break;
                    }
                    case "ShareJournal":
                    {
                        propertyValue.PropertyValue = profile.share_journal;
                        break;
                    }
                    case "ShareExercises":
                    {
                        propertyValue.PropertyValue = profile.share_exercises;
                        break;
                    }
                    case "ShareMeasurements":
                    {
                        propertyValue.PropertyValue = profile.share_measurements;
                        break;
                    }
                    case "ShareImages":
                    {
                        propertyValue.PropertyValue = profile.share_images;
                        break;
                    }
                    case "EnableComments":
                    {
                        propertyValue.PropertyValue = profile.enable_comments;
                        break;
                    }
                    case "EnableMySpace":
                    {
                        propertyValue.PropertyValue = profile.enable_myspace_sharing;
                        break;
                    }
                    case "MySpaceName":
                    {
                        propertyValue.PropertyValue = profile.myspace_name;
                        break;
                    }
                }
                valueCollection.Add(propertyValue);
            }
        }
    }
    catch (Exception)
    {
        return valueCollection;
    }
}

public override void SetPropertyValues(SettingsContext context,
    SettingsPropertyValueCollection collection)
{
    SettingsPropertyValueCollection valueCollection = new
        SettingsPropertyValueCollection();

    // Extract the username to retrieve property values for
    string userName = context["UserName"] as string;

    // Get the profile for current user
    FitnessTrackerPlus.Web.Data.Profile dataProfile = (from p in
        dataContext.Profiles where p.user_id == (from u in
        dataContext.UserInfos where u.email_address == userName
        select u.id).SingleOrDefault<int>() select p).SingleOrDefault();

    // If a profile was found then loop through all profile properties and
    // assign appropriate values
    if (dataProfile != null)
    {
        foreach (SettingsPropertyValue propertyValue in collection)
        {
            switch (propertyValue.Name)
            {
                case "CurrentTheme":
                    dataProfile.current_theme =
                        propertyValue.PropertyValue.ToString();
                    break;

                case "AboutText":
                    dataProfile.about_text =
                        propertyValue.PropertyValue.ToString();
                    break;

                case "ShareJournal":
                    dataProfile.share_journal =
                        Convert.ToBoolean(propertyValue.PropertyValue);
                    break;

                case "ShareFoods":
                    dataProfile.share_foods =
                        Convert.ToBoolean(propertyValue.PropertyValue);
                    break;

                case "ShareExercises":
                    dataProfile.share_exercises =
                        Convert.ToBoolean(propertyValue.PropertyValue);
                    break;

                case "ShareMeasurements":
                    dataProfile.share_measurements =
                        Convert.ToBoolean(propertyValue.PropertyValue);
                    break;

                case "ShareImages":
                    dataProfile.share_images =
                        Convert.ToBoolean(propertyValue.PropertyValue);
                    break;

                case "EnableComments":
                    dataProfile.enable_comments =
                        Convert.ToBoolean(propertyValue.PropertyValue);
                    break;

                case "EnableMySpace":
                    dataProfile.enable_myspace_sharing =
                        Convert.ToBoolean(propertyValue.PropertyValue);
                    break;

                case "MySpaceName":
                    dataProfile.myspace_name =
                        propertyValue.PropertyValue.ToString();
                    break;
            }
        }
        dataContext.SubmitChanges();
    }
}
```

除了上述步骤之外，还必须确保通过 WCF RIA Services 将这些其他属性公开给客户端。需要将它们作为公共属性添加到 AuthenticationService。以下代码显示了更新后的 `User` 类，位于

```
public class User: UserBase
{
    // Profile properties that should be exposed as part of the User object
    public string CurrentTheme { get; set; }
    public string AboutText { get; set; }
    public string MySpaceName { get; set; }
    public bool ShareJournal { get; set; }
    public bool ShareFoods { get; set; }
    public bool ShareExercises { get; set; }
    public bool ShareMeasurements { get; set; }
    public bool ShareImages { get; set; }
    public bool EnableComments { get; set; }
    public bool EnableMySpace { get; set; }
}
```

### 代码片段 AuthenticationService.cs

完成所有这些工作后，您还需要制定将 MySpace 显示名称与正确的 FitnessTrackerPlus 用户关联起来的业务逻辑。此时，这里有几点需要考虑。客户端应用程序需要一个方法，可以传递 MySpace 显示名称并返回相应的用户 ID，然后可使用该 ID 检索正确的食物、锻炼和测量日志。只有当用户同意在其 MySpace 个人资料页面上共享 FitnessTrackerPlus 数据时，此方法才应返回有效 ID。此时，此类方法最合理的位置是 JournalService，因为它已包含仅凭用户名即可检索用户配置文件设置所需的逻辑。让我们向此服务添加一个新方法，该方法接受 MySpace 显示名称，并在启用共享时返回相应的用户 ID。以下代码显示了已添加到 JournalService 的新 GetUserID 方法。

```
public int GetUserID(string display_name)
{
    UsersDataContext context = new UsersDataContext();
    Profile profile = context.Profiles.Where(e => e.myspace_name ==
    display_name).SingleOrDefault();

    if (profile != null)
    {
        if (profile.enable_myspace_sharing)
        {
            return profile.user_id;
        }
    }
    return -1;
}
```

### 代码片段 JournalService.cs

现在用户界面有一个方法可以检索正确的 user_id 并加载关联的食物、锻炼和测量日志数据。





## 用户界面代码隐藏

MySpace应用程序的乐趣真正始于代码隐藏。不过，首先你需要处理一个准备工作：对公共日记设置页面的代码隐藏进行轻微修改。请记住，你已向用户界面添加了一些字段；你需要确保同时更新加载这些额外字段的代码以及保存这些设置更改的代码。加载额外字段已通过数据绑定处理，因此无需在此处添加内容。然而，保存字段需要几行额外的代码。以下代码显示了对SaveChanges_Click方法所需的更新，该方法负责确保对MySpace显示名称以及启用/禁用向MySpace共享数据选项所做的更改被持久化到数据库中。

```
private void SaveChanges_Click(object sender, RoutedEventArgs e)
{
    WebContext.Current.User.AboutText = AboutText.Text;
    WebContext.Current.User.ShareJournal = ShareJournal.IsChecked.Value;
    WebContext.Current.User.ShareFoods = ShareFoods.IsChecked.Value;
    WebContext.Current.User.ShareExercises = ShareExercises.IsChecked.Value;
    WebContext.Current.User.ShareMeasurements = ShareMeasurements.IsChecked.Value;
    WebContext.Current.User.ShareImages = ShareImages.IsChecked.Value;
    WebContext.Current.User.EnableComments = EnableComments.IsChecked.Value;
    WebContext.Current.User.EnableMySpace = EnableMySpace.IsChecked.Value;
    WebContext.Current.User.MySpaceHomeName = MySpaceHomeName.Text;

    WebContext.Current.Authentication.SaveUser((SettingsSaved) =>
    {
        if (!SettingsSaved.HasError)
            MessageBox.Show("Your public journal settings have
been successfully updated");
    }, null);
}
```

代码片段 journalSettings.xaml.cs

处理完公共日记设置页面后，现在可以转到MySpace应用程序代码隐藏页面本身。第一步是获取当前托管该应用程序的MySpace个人资料页面的MySpace显示名称。为此，你使用MySpace Silverlight SDK。该SDK将所需的大部分OpenSocial JavaScript功能封装为少数几个控件，这些控件可以在XAML中声明并在代码隐藏中使用。

如前所述，在“设计”部分中，有一些控件可以帮助你检索好友信息以及单个成员的信息。使用此SDK时，重要的是要理解，大多数MySpace OpenSocial调用将引用查看者或所有者。当你向SDK控件提供Viewer参数时，代码会加载与实际查看应用程序的MySpace成员相关的信息。当你使用Owner参数时，你请求的信息仅与个人资料页面的所有者相关。这是一个重要的区别，因为在此应用程序中，你始终关注所有者的显示名称。你无法确定谁在访问MySpace个人资料页面，而且你也不应该关心。此处重要的唯一信息是托管FitnessTrackerPlus应用程序的成员的个人资料页面的显示名称。检索此信息后，你可以在FitnessTrackerPlus数据库中快速查找，以确定应检索和显示哪个FitnessTrackerPlus用户的日志数据。

你需要添加以检索显示名称的控件是MySpacePersonRequest。要使用此控件或任何其他控件，你首先需要添加对MySpaceSilverlightKit.dll的引用。完成此操作后，你更新XAML中的命名空间声明，并将控件添加到UserControl.Resources部分。以下代码显示了代码声明及所需的属性值。

```
xmlns:myspace="clr-namespace:MyOpenSpace;assembly=MySpaceSilverlightKit"
<UserControl.Resources>
    <myspace:MySpacePersonRequest x:Key="PersonRequest"
        IdSpec="opensocial.IdSpec.PersonId.OWNER" />
</UserControl.Resources>
```

代码片段 MainPage.xaml

在前面的代码中，IdSpec确定要检索哪个个人的MySpace数据。有效值直接取自OpenSocial规范，包括opensocial.IdSpec.PersonId.OWNER和opensocial.IdSpec.PersonId.VIEWER。如前所述，如果你想检索查看应用程序的成员的MySpace数据，你将使用opensocial.IdSpec.PersonId.VIEWER值，但在此情况下，你只关心个人资料页面所有者的显示名称。

当你使用OWNER的IdSpec值时，MySpacePersonRequest将在幕后使用基于AJAX的调用加载个人资料页面所有者的所有可用信息。控件提供Person属性，它实现了INotifyPropertyChanged，以便你可以在代码隐藏中轻松监听此事件，以确定数据何时已完全加载。此外，你还必须注意，MySpace用户始终有选项阻止第三方应用程序访问其数据（包括显示名称），这当然会使FitnessTrackerPlus应用程序变得无用。如果出于某种原因，用户已阻止访问其个人资料信息，Person属性将为null，你将无法继续。这是另一个原因，即“数据未共享 . . .”消息应为默认可见控件。这样，如果所有者已在MySpace上阻止访问其数据且PropertyChanged事件从未触发，你至少会向访问者显示一条有意义的消息。

假设所有者已正确设置MySpace共享，你应该能够访问DisplayName属性并调用JournalService的GetUserID方法。请记住，如果用户已从公共日记设置页面禁用对其信息的访问，此调用将返回-1，并且“数据未共享 . . .”消息应再次设为可见。以下代码显示了Loaded事件处理程序，其中MySpacePersonRequest对象的PropertyChanged事件已连接到其自身的事件处理程序。

如果MySpace Silverlight SDK成功加载Person数据，则会触发Request_PropertyChanged事件，并且DisplayName属性应随即可用。获取此信息后，你可以使用GetMySpaceData方法加载的数据成功填充DataGrid控件。清单10-2显示了FitnessTrackerPlus MySpace应用程序的完整代码隐藏。

![](img/48bd489c833bd759ce4dd6ba5f9656fe_435_0.png)

## 清单10-2: MainPage.xaml.cs

```
using System;
using System.Linq;
using System.Windows;
using System.Windows.Controls;
using System.Windows.Navigation;
using MyOpenSpace;
using MyOpenSpace;
using FitnessTrackerPlus.Web.Data;
using FitnessTrackerPlus.Web.Services;
using System.Windows.Ria;

namespace FitnessTrackerPlusMySpace
{
    public partial class MainPage : UserControl
    {
        private MySpacePersonRequest request = null;

        public MainPage()
        {
            InitializeComponent();

            Loaded += (s, e) =>
            {
                request = this.Resources["PersonRequest"] as
MySpacePersonRequest;
                request.PropertyChanged += new
PropertyChangedEventHandler(Request_PropertyChanged);
            }

        private void Request_PropertyChanged(object sender,
PropertyChangedEventArgs e)
        {
            string displayName = request.Person.DisplayName;

            JournalContext context = new JournalContext();
            FoodContext foods = new FoodContext();
            ExerciseContext exercises = new ExerciseContext();
            MeasurementContext measurements = new MeasurementContext();

            FoodlogGrid.Visibility = Visibility.Collapsed;
            CardioLogGrid.Visibility = Visibility.Collapsed;
            WeightTrainingLogGrid.Visibility = Visibility.Collapsed;
            ActivityLogGrid.Visibility = Visibility.Collapsed;
            MeasurementLogGrid.Visibility = Visibility.Collapsed;

            DataNotShared.Visibility = Visibility.Visible;

            context.GetUserId(displayName, (callback) =>
            {
            
```





```csharp
if (!Callback.HasError)
{
    if (Callback.Value > 0)
    {
        DataNotShared.Visibility = Visibility.Collapsed;

        // Retrieve food log entries
        foods.Load<FoodLogEntry>(foods.
GetFoodLogEntriesQuery(Callback.Value, DateTime.Now, false).
LoadBehavior.RefreshCurrent, (Loaded) =>
{
    if (!Loaded.HasError)
    {
        FoodLogGrid.ItemsSource = Loaded.Entities;
        FoodLogGrid.Visibility =
Visibility.Visible;
    }
}), null);

        // Retrieve exercise log entries
        exercises.Load<ExerciseLogEntry>(exercises.
GetExerciseLogEntriesQuery(DateTime.Now, Callback.Value,
LoadBehavior.RefreshCurrent, (Loaded) =>
{
    if (!Loaded.HasError)
    {
        CardioLogGrid.ItemsSource =
Loaded.Entities.Where(ev => ev.Exercise.exercise_type == 1);
        WeightTrainingLogGrid.ItemsSource =
Loaded.Entities.Where(ev => ev.Exercise.exercise_type == 2);
        ActivityLogGrid.ItemsSource =
Loaded.Entities.Where(ev => ev.Exercise.exercise_type == 3);

        CardioLogGrid.Visibility =
Visibility.Visible;
        WeightTrainingLogGrid.Visibility =
Visibility.Visible;
        ActivityLogGrid.Visibility =
Visibility.Visible;
    }
}), null);

        // Retrieve measurement log entries
        measurements.Load<MeasurementLogEntry>(measurements.
GetMeasurementLogEntriesQuery(Callback.Value,
DateTime.Now), (Loaded) =>
{
    if (!Loaded.HasError)
    {
        MeasurementLogGrid.ItemsSource = Loaded.Entities;
        MeasurementLogGrid.Visibility =
Visibility.Visible;
    }
}), null);
    }
    else
    {
        DataNotShared.Visibility = Visibility.Visible;
        DataNotShared.Text =
String.Format("An error has occurred: {0}", Callback.Error);
    }
}
```

## 部署 FitnessTrackerPlus MySpace 应用程序

完成所有编码任务后，是时候将新应用程序部署到 MySpace 并使其可供其他人使用了。首先，需要为跨域调用方启用 Silverlight 应用程序。这使得 OpenSocial 能够正确地与 MySpace Silverlight SDK 库的一部分 HTML DOM Bridge 包装器进行通信。这要求你将 ExternalCallersFromCrossDomain 标记添加到当前的 AppManifest.xml 文件中。清单 10-3 显示了更新后的文件。这是一个非常重要的步骤；如果没有这一行，你的应用程序部署到 MySpace 后将无法正确运行。

### 清单 10-3: AppManifest.xml

```xml
<Deployment xmlns="http://schemas.microsoft.com/client/2007/deployment"
xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
ExternalCallersFromCrossDomain="ScriptableOnly">
<Deployment.Parts>
</Deployment.Parts>
</Deployment>
```

完成最后一步后，你应该重新生成 FitnessTrackerPlusMySpace 项目，登录 MySpace 开发者网站，并单击 My Apps 链接来配置新应用程序。请记住，之前你已采取初步步骤创建应用程序，并设置了一个空白的默认画布页面和个人资料页面。对于 FitnessTrackerPlus MySpace 应用程序，你希望为主应用程序画布页面和个人资料页面提供用户界面。对于此版本，由于 HOME 页面通常空间有限，你保持 HOME 页面用户界面禁用状态。从画布 Surface 选项卡开始，你只需添加 Silverlight 对象标记，并将 FitnessTrackerPlus.MySpace.xaml 文件的完整路径作为 Source 属性。现在 MySpace 对基于 Silverlight 的解决方案提供了完全支持，你不再需要依赖 IFRAME 技巧来显示插件。相反，你可以直接将 Silverlight 声明放在 HTML/JavaScript Source 区域中。以下代码应复制到“编辑应用源”链接下的画布 Surface 和个人资料 Surface 选项卡中。

```xml
<object data="data:application/x-silverlight-2," type="application/x-silverlight-2"
 width="100%" height="100%">
 <param name="source"
 value="http://www.fitnessrackerplus.com/ClientBin/FitnessTrackerPlusMySpace.xaml"/>
 <param name="minRuntimeVersion" value="4.0.41108.0" />
 <param name="autoUpgrade" value="true" />
 <param name="windowless" value="true" />
 <param name="enablehtmlaccess" value="true" />
 <param name="allowhtmlpopupwindow" value="true" />
 </object>
 <iframe id="_sl_historyFrame"
 style="visibility:hidden;height:0px;width:0px;border:0px"></iframe>
```

可以看出，这与其他任何 Silverlight 声明并没有什么不同。不要忘记将相同的代码也添加到个人资料 Surface 选项卡中。完成此操作后，为了使应用程序正常工作，你还需要执行几个最后的步骤：

- 1. 将应用程序添加到你的帐户。如果返回到 My Apps 链接，你将看到 FitnessTrackerPlus 应用程序的条目。单击该应用程序的链接，你将看到将应用程序添加到帐户的选项，如图 10-8 所示。完成此步骤后，你将看到另一个对话框。

![](img/48bd489c833bd759ce4dd6ba5f9656fe_438_0.png)

- 2. 设置一些基本设置，例如应用程序的放置位置。由于你未启用主页支持，可以保留该选项不变，而是确保已选中“将此应用添加到我的个人资料”选项，如图 10-9 所示。你将进入该应用程序的画布页面。

![](img/48bd489c833bd759ce4dd6ba5f9656fe_439_0.png)

- 3. 你将看到一个空白画布，而不是正常运行的应用程序。原因是 FitnessTrackerPlus 应用程序仍然没有权限读取显示名称字段。返回主页，单击图 10-10 所示的管理应用链接。该链接将打开另一个屏幕，你可以在其中加载已安装各应用程序的权限设置。

![](img/48bd489c833bd759ce4dd6ba5f9656fe_439_1.png)

- 4. 找到 FitnessTrackerPlus 应用程序的设置链接并单击它以加载权限对话框。如图 10-11 所示，默认情况下，该应用程序无法访问你的个人信息和详细信息。你需要确保已选中此选项，以便应用程序可以访问显示名称属性。图 10-11 还显示了理想情况下应为 FitnessTrackerPlus 应用程序设置的权限选项。

![](img/48bd489c833bd759ce4dd6ba5f9656fe_440_0.png)

### 图 10-11

保存这些新设置并返回应用程序的画布区域后，你应该看到食物、运动和测量日志现在正在加载中。图 10-12 显示应用程序在画布区域中已完全启用并正常运行。

![](img/48bd489c833bd759ce4dd6ba5f9656fe_440_1.png)

### 图 10-12

该应用程序现在也应该显示在个人资料页面上。图 10-13 显示了运行 FitnessTrackerPlus 应用程序的更新后的个人资料页面。

![](img/48bd489c833bd759ce4dd6ba5f9656fe_441_0.png)

### 图 10-13

此时，你已拥有一个可正常运行的 MySpace 应用程序。显然，还有改进的空间，但至少现在 FitnessTrackerPlus 用户可以选择在公共日记页面、他们的 MySpace 个人资料页面，甚至两者同时共享他们的信息。MySpace 对 Silverlight 应用程序的官方支持以及 MySpace Silverlight SDK 确实使你能够轻松地将社交网络组件添加到自己的 Silverlight 应用程序中。

## 摘要

尽管本章向你展示了创建基于 Silverlight 的 MySpace 应用程序的逐步过程，但我必须强调，这甚至还未触及通过 MySpace Silverlight SDK 与 OpenSocial API 组合所能提供的功能的表面。毫无疑问，你将能够为 FitnessTrackerPlus MySpace 应用程序以及你自己的 Silverlight 应用程序构思出更多引人注目的功能，这些功能可以与 MySpace 配合使用。我预期，随着时间的推移，MySpace Silverlight SDK 将走出测试版，并继续添加出色的新功能。

在本书的这个阶段，FitnessTrackerPlus 应用程序可以被视为已完成。你已为用户提供了跟踪食物、运动和测量数据的功能。你还添加了公共日记和 MySpace 应用程序等附加功能。在将所有内容打包并发布到世界之前，是时候看看你是否能想出一种方法通过此应用程序赚钱了。毕竟，托管成本并非免费，因此即使你能找到一种持平的方法，你也将比大多数初创公司领先一步。





## 第 11 章 这个网站不会自己运行

### 为FITNESSTRACKERPLUS创造收入

毫无疑问，有些用户会发现FitnessTrackerPlus包含的功能很有用且引人入胜。到目前为止，你在开发这个网站上投入了大量艰苦的工作，却一分钱都没赚到。当然，随着网站越来越受欢迎，如果你能剩下一些钱来购买你一直在当地Best Buy商店看中的那台新LED电视，那将是件好事。本章将探讨一些潜在的产生收入的方式——既包括广告，也包括每月用户订阅——以帮助抵消网站的托管成本。

### 问题

你刚刚花了大量时间开发FitnessTrackerPlus并为其正式公开发布做准备。无论你多么热爱编码，你都不得不意识到，在发布网站后，你仍然会有运营网站的成本和未来的时间投入。你可能不够热爱编码以至于愿意一直免费做下去。作为网站的所有者和首席开发人员，你实际上没有人可以向其开具发票来支付你的开发时间成本。此外，随着网站越来越受欢迎，运营和增强网站的成本只会增加。事实上，为了继续用引人注目的功能增强网站，你可能甚至会发现有必要招募额外的帮助。请放心，找到另一位愿意免费工作的开发人员并不容易。这并不是说你不能进入开源软件的世界并获得大量帮助，但你的原始目标是最终从网站产生一些收入，并可能将其发展成一项业务。

然而，为了实现这一切，你必须想出一种从网站产生收入的方法。经过初步研究，你会得出结论，网站真正可行的收入模式只有几种，它们包括广告和定期付费订阅。你的首要任务是考虑这两种模式的优缺点，并决定使用哪一种。由于这两种模式都有许多好处，你甚至可能想要考虑将两种方案结合起来以最大化利润。无论如何，这是一个重要的决定，无论你选择哪个选项，无疑都会影响FitnessTrackerPlus的用户群。

### 设计

在“设计”和随后的“解决方案”部分中，你将看到如何将按点击付费的广告直接集成到FitnessTrackerPlus Silverlight应用程序中。你还将看到如何另行收取每月定期费用，以便用户加入并继续使用网站的功能。完成此步骤后，你将设计并实施一个替代方案，该方案涉及向用户收取每月定期订阅费。

### 基于广告的解决方案

目前，为网站产生收入最流行的方式之一是在内容页面上添加广告。这些广告通常是按点击付费的类型，这意味着每当用户点击显示的广告之一时，你就会获得报酬。按点击付费广告在过去几年中一直是大多数主要网站的主要收入模式。它们通常很容易集成到网站中，并且往往成为一条丰厚的收入来源。多年来，这种类型的广告之所以流行，是因为它们通常专门针对页面上显示的内容进行定向。通过将广告与内容定向，广告提供商大大增加了观众实际点击广告的机会，因为广告最可能是与网站或页面相关的产品。虽然为FitnessTrackerPlus开发自己的按点击付费广告系统并非不可能，但你最好还是集成一个已经存在的大型按点击付费广告提供商的广告。这些提供商专门从事定向广告，其算法足够复杂，能够比你在短时间内能想出的任何东西更好地显示相关广告。毕竟，你的业务是为用户提供在线健身追踪应用程序，并理想地从中产生收入——而不是成为按点击付费广告经纪人。

### Google AdSense

虽然还有其他竞争对手，但按点击付费广告的最大提供商是一家名为Google的小公司，其AdSense广告系统可用于在FitnessTrackerPlus上显示定向按点击付费广告。Google相对于其竞争对手的一个优势是入门门槛非常低——网站加入没有最低流量要求。Google的一些竞争对手专门针对流量异常大的网站，通常不允许初创网站注册其广告计划。

缺乏流量要求使AdSense计划非常适合像FitnessTrackerPlus这样的网站，尤其是在你刚开始的时候，因为在你的网站受欢迎程度增长之前，你不会有很高的流量。当然，入门门槛低并不改变这样一个事实：要想从按点击付费中真正获得可观的收入，你必须增加网站的流量。尽管整体点击率取决于广告的相关性，但无论广告多么相关，有些用户就是不会点击它们。按点击付费广告系统实际上变成了一个数字游戏：如果只有2%的用户点击广告，增加收入的唯一方法是增加用户总数，这样2%就能迅速转化为大量点击。

在使用按点击付费广告系统——尤其是Google——时，你必须注意的一件事是抵制影响广告被点击次数的诱惑。服务条款明确规定，你不得点击自己的广告——这样做几乎总会导致你的账户被暂停。毕竟，点击自己的广告实际上是在欺骗那些付钱给Google来展示广告的广告商。不太明显的是，你实际上甚至不能建议用户点击广告以帮助资助他们继续使用网站。例如，在FitnessTrackerPlus上，你不能说“请点击广告以帮助支付新功能的费用”之类的话。违反Google AdSense服务条款的任何行为通常都会导致你的账户被永久暂停，这将立即终止你的收入来源，并迫使你使用另一个可能不那么擅长在FitnessTrackerPlus上提供定向广告的广告经纪人。Google非常重视这些事情，如果你犯了违反条款的错误，恢复账户可能几乎是不可能的。

看来，如果你打算采用基于广告的解决方案来产生收入，那么目前Google AdSense可能是首选。现在的问题是你打算把广告放在哪里？这总是很棘手，因为你希望将广告放在用户可以看到的区域，同时又不打扰那些无论如何都会忽略广告的用户。在FitnessTrackerPlus食物、运动和测量日志页面的非常早期的设计阶段，你使用了Silverlight工具包的DockPanel控件，将GlobalCalendar控件放在页面右侧的单独列中。你可能已经注意到，该控件下方没有任何内容。你现在可以使用这个区域来放置任何广告，因为广告不会干扰网站的运行，并且对于那些可能对显示的产品感兴趣的用户来说，它仍然非常显眼。图11-1显示了一个更新后的食物日志页面的草图，其中包含GlobalCalendar控件下方的广告区域。

因为你希望最大化从显示的广告中产生的潜在收入，因此明智的做法是不仅在食物日志页面，而且在其他页面上也包含广告。事实上，因为GlobalCalendar用于食物、运动和测量日志页面，你应该计划在这些页面上包含广告，位置与GlobalCalendar控件下方可用的空间相同。通过将这些按点击付费广告放在显眼但不突兀的位置，希望你能产生足够的收入。然而，如果你发现这个解决方案行不通，你可以潜在地使用另一种选择。这个解决方案涉及向用户收取一笔象征性的每月费用以访问网站。





![](img/48bd489c833bd759ce4dd6ba5f9656fe_447_0.png)

## 经常性月费

在当今这个时代，向用户收取在线内容费用从来都不是一个容易的决定，但有时它可以是展示广告的一个合适替代方案。

大多数情况下，人们已经习惯了在网上免费获取一切，用户愿意付费的唯一方式是网站的感知价值远大于任何替代的免费解决方案。

考虑到外面有其他免费替代方案，什么时候为 FitnessTrackerPlus 收费才合理呢？

首先，因为这个网站刚刚起步，你可能会很快发现最初流量量非常小，而且按点击付费系统产生的收入甚至不足以支付网站的托管成本。

这并不是说未来网站不会突然走红，问题也不会自行解决。

然而，如果情况并非如此，那么经常性月付解决方案可能就会派上用场，并提供一种不再仅依赖按点击付费广告作为唯一收入来源的替代方案。

在选择为访问 FitnessTrackerPlus 收取月费之前，你需要回答几个重要问题：

- 你将收取多少费用？

- 你将如何收取款项？

第一个问题实际上是最难的一个，而且已经有整本书专门写来回答这个特定问题。

当然，正确答案是你应该收取用户愿意支付的最大金额。

这听起来足够简单，对吧？

但仔细想来，这是个两难困境（Catch-22）。

你如何才能对此得出一个确定的答案？

你大概无法通过询问用户来得到答案，因为大多数人不可避免地会告诉你他们宁愿不付费。

一种替代方案是看看你的竞争对手在做什么。

例如，他们中是否有人在收取网站访问费？

如果是，你应该能够获得一个相当好的基准。

如果你的竞争对手都不收取网站访问费，那么你就得自己摸索了——但你应该被警告，你的竞争对手可能不收费是因为用户根本不愿为访问这类网站支付任何价格。

尽管如此，尝试收费可能也没什么坏处——最坏的情况是没有人以你选择的价格加入，你需要不断降低价格，直到看到注册率上升。

如果你发现理想价格是零美元，那么可能是时候彻底放弃经常性月费计划，转而坚持按点击付费的路线了。

目前，让我们计划每月收取 5 美元的经常性月费，看看会发生什么。

第二个问题的答案稍微容易一些。

在决定如何向用户收费以及如何收取经常性月费时，你有几种选择。

这些包括直接在网站上收集和处理信用卡信息，或者使用第三方在线支付代理。

## 内部信用卡处理

你可选择的一种收款方式是直接从 FitnessTrackerPlus 的注册页面收集和存储信用卡信息。

鉴于最近关于信用卡号被盗和黑客入侵各种数据库的新闻，这个方案并非胆小者所宜。

当你决定直接处理信用卡交易时，你也就决定将这些宝贵的个人信息存储在自己的数据库中，并使自己面临各种法律责任。

如果你走这条路，你最好确保已经采取了所有必要的预防措施，使用 SSL 正确加密信用卡数据，并确保你的数据库已妥善锁定，防止潜在入侵者。

虽然你可以直接在网站上收集这些信息，但你仍然需要使用第三方支付网关服务来实际完成交易。

这些服务通常提供自己的编程 API，并会处理实际向用户信用卡收款并将资金存入你的商户账户——当然，需要收取少量费用。

尽管存在一些非常大的潜在缺点，但在网站上直接处理信用卡信息的一大优势是用户注册流程可以保持流畅。

用户可以直接从你的注册页面输入他们的信息，并且始终保持与 FitnessTrackerPlus 网站的连接。

只要你采取必要的安全预防措施，这个方案可以让网站显得更专业。

## PayPal 订阅

处理月度订阅费用的另一种潜在解决方案是使用 PayPal 的订阅功能。

如果你没听说过，PayPal 是该行业最大的在线支付代理之一。

在被 eBay 收购后，它成为 eBay 的首选支付方式，并成为家喻户晓的品牌。

使用 PayPal 通常涉及注册一个账户，并将账户与个人或商业银行账户或信用卡关联。

作为卖家，你使用 PayPal 网站生成自定义支付按钮，当用户点击时，会将用户重定向到官方 PayPal 网站，在那里他们可以安全地输入信用卡信息或登录自己的 PayPal 账户以完成交易。

近年来，PayPal 扩展了其服务，包括：

- 处理每月经常性订阅费用：这意味着你可以设置每月订阅价格，PayPal 将每月自动从你的用户那里收取款项。当直接在你的网站上处理信用卡时，你不仅要处理初始购买，还必须每月处理信用卡账户的收款。使用 PayPal 订阅功能，所有这些都会为你处理。

- 服务取消：使用 PayPal 时，你不必担心为用户提供取消会员的功能，因为他们可以直接从自己的 PayPal 账户页面完全访问此功能。如果出于某种原因用户决定 FitnessTrackerPlus 并不是他们想要的，他们可以轻松地从 PayPal 主网站取消会员资格，PayPal 开发者 API 将以编程方式通知你取消情况。

- 安全性：安全性是 PayPal 的一大优势。PayPal 成为信用卡处理所有安全相关方面的责任方。他们负责提供 SSL 连接、存储加密的卡号，并承担法律责任。

- 产品熟悉度：PayPal 已经成为某种家喻户晓的品牌，过去曾在网上购物的用户很可能已经使用过该服务，并觉得继续使用它来支付你的月度订阅是安全的。这种安心感可能有助于你说服一些额外的用户去完成购买。

## 哪种收益解决方案是正确的？

决定哪种收益解决方案适合 FitnessTrackerPlus 是一件困难的事。

使用基于广告的系统，你向任何对免费在线健身追踪器程序感兴趣的人开放网站。

只要这能带来大量流量和高点击率，你就应该能够产生足够维持网站运营的收入。

然而，如果广告没有被点击，或者你发现网站的目标市场比你最初预期的要小，你可能会很快发现自己处于这样一种境地：运营网站的成本超过了你从 AdSense 支付中获得的收入。

广告的替代方案，即收取经常性月费，也有其优缺点。

首先，包含经常性月费的解决方案意味着，你的业务可以仅凭少数几个认为网站足够好、愿意每月支付你 5 美元的用户而生存或蓬勃发展。

你不必担心点击率，甚至不必担心高流量。

然而，你却面临着限制网站受欢迎程度的风险，因为它


说服习惯于免费使用网站的访客每月掏钱使用你的网站，可能极其困难。还有一个问题是，竞争网站可以轻易提供自己的免费广告支持的在线健身追踪器版本。

为了本书及你将开发的示例应用程序的目的，你将同时开发一个使用 Google AdSense 的基于广告的解决方案，以及一个使用 PayPal 的付费月度订阅版本。这样做的主要原因是，让你了解如何将这两种可能的解决方案都整合到 FitnessTrackerPlus 示例应用程序中。在你自己的应用程序中，选择其中一种可能更合理。或者，你可以采用混合方法：最初向所有用户免费开放网站，通过广告产生收入，然后在网站获得人气后，添加一些用户可能觉得可以付费的高级功能。这样就得到了一个结合了广告和月度订阅费的网站。

## 解决方案

本“解决方案”部分介绍为 FitnessTrackerPlus 开发两种独立的盈利解决方案。首先，你将了解如何修改应用程序以显示 Google AdSense 计划的广告。在本次讨论之后，你还将了解如何通过 PayPal 设置经常性的月度订阅系统。FitnessTrackerPlus 的这个替代版本将依赖会员支付每月 $ 美元的费用才能使用该网站。

## Google AdSense

你应当专注的第一种盈利解决方案是按点击付费的广告系统。在“设计”部分，决定使用 Google AdSense 计划在 FitnessTrackerPlus 的食物、运动和测量日志页面上显示广告。让我们快速了解如何加入 AdSense 计划，然后查看为了将定向广告整合到 FitnessTrackerPlus 中需要进行哪些代码修改。

## Getting Started with AdSense

开始使用 AdSense 是一个相当顺利的过程。首先访问 Google AdSense 主页 http://www.google.com/adsense。从那里，访问注册页面的链接。图 11-2 所示的注册过程相当简单，包含你通常会看到的常规字段，例如姓名、地址等。

此时，你输入将与此 AdSense 账户关联的网站名称。如图 11-2 所示，FitnessTrackerPlus.com 已关联到该账户。AdSense 的一个有趣特性是，在初始注册步骤中，你将现有网站与此特定的 AdSense 账户关联。但是，你可以关联到该账户的其他网站数量没有限制。这意味着，如果你选择开发多个网站，或者即使你已有博客，也可以在后续步骤中添加这些网站，并在这些网站上显示定向广告。Google 将为通过与此 AdSense 账户关联的任何网站点击的广告向你付款。

![](img/48bd489c833bd759ce4dd6ba5f9656fe_451_0.png)

图 11-2

成功注册新 AdSense 账户后，下一步是创建负责显示定向广告的 JavaScript：

- 1. 单击 AdSense 设置选项卡，选择 AdSense for Content 选项以查看网站的广告布局。

- 2. 系统会让你选择是遵循 AdSense for Content 向导，还是在单个页面中查看所有可能的广告选项。我通常更喜欢单页面方式，因此这里将介绍该方式。设置此选项。

- 3. 决定是要显示广告单元（Ad units）还是链接广告（Link ads）。广告单元通常是横幅形式的广告，并提供多种尺寸可选。这些广告可以显示为纯文本或图片形式的广告。链接广告只是超链接的垂直列表，点击后会将用户引导至所推广产品的网站。链接广告可以在网站上以一种不显眼的方式展示广告。由于 FitnessTrackerPlus 日志页面上有相当大的横幅区域，你不妨选择广告单元。

- 4. 广告单元有多种形状和尺寸。图 11-3 和 11-4 展示了一些可用的文本广告格式。图 11-5 展示了一些相同的图片广告格式。

![](img/48bd489c833bd759ce4dd6ba5f9656fe_452_0.png)

图 11-3

查看各种选项后，最适合 FitnessTrackerPlus 的可能是 160x600 宽的摩天楼广告格式。这种尺寸的广告将很好地适合 GlobalCalendar 控件下方预留的区域。虽然大多数人会为 FitnessTrackerPlus 选择文本广告，但你将仅使用图片广告。希望 FitnessTrackerPlus 上出现的任何广告都与健身相关，并且因为健身是一个以图片为主的行业，展示图片广告可能有助于提高整体点击率。

![](img/48bd489c833bd759ce4dd6ba5f9656fe_453_0.png)

图 11-4

![](img/48bd489c833bd759ce4dd6ba5f9656fe_453_1.png)

图 11-5

- 5. 选择合适的广告格式后，可以单击“提交并获取代码”按钮。这将带你进入另一个屏幕，其中包含生成和显示广告所需的 JavaScript 代码。以下代码显示了为将在日志页面上显示的 160x600 宽摩天楼广告生成的 JavaScript。

```
<script type="text/javascript">
<!--
google_ad_client = "YOUR ADSENSE ID GOES HERE";
/* 160x600, created 10/10/09 */
google_ad_slot = "THIS WILL BE DEPENDENT ON YOUR GOOGLE AD CLIENT ID";
google_ad_width = 160;
google_ad_height = 600;
//-->
</script>
<script type="text/javascript"
src="http://pagead2.googlesyndication.com/pagead/show_ads.js">
</script>
```

生成的代码中与你不同的一个元素是 google_ad_client 字段。该字段特定于每个 AdSense 账户且唯一，因此你的将会不同。既然你已拥有显示广告所需的代码，是时候想办法将它们整合到 FitnessTrackerPlus 应用程序中了。让我们启动 Visual Studio 并开始吧。

## 在 FitnessTrackerPlus 中显示广告

要在 FitnessTrackerPlus 中显示广告，需要对几个区域进行修改。如果你还记得公共日志功能，在公共日志页面上显示 HTML 注释的诀窍是向 FitnessTrackerPlus.aspx 页面添加一个绝对定位的 DIV 元素，然后从 Silverlight 代码隐藏文件中操作其位置和可见性。你将使用相同的技术来显示 Google 广告：

- 1. 向 FitnessTrackerPlus.aspx 页面添加一个名为 google_ads 的新 DIV 元素，如以下代码所示。

![](img/48bd489c833bd759ce4dd6ba5f9656fe_454_0.png)

```
<div id="google_ads" style="position:absolute;top:0px;left:0px;
display:none;">
<script type="text/javascript">!--
google_ad_client = "*YOUR GOOGLE AD CLIENT ID GOES HERE*";
// 160x600, created 10/10/09 /
google_ad_slot = "THIS WILL BE DEPENDENT ON YOUR
GOOGLE AD CLIENT ID";
google_ad_width = 160;
google_ad_height = 600;
//-->
</script>
<script type="text/javascript"
src="http://pagead2.googlesyndication.com/pagead/show_ads.js">
</script>
</div>
```

代码片段 FitnessTrackerPlus.aspx 位于 FitnessTrackerPlus_AdSense 项目中

- 2. 如在“设计”部分中讨论的，你希望这些广告显示在食物、运动和测量日志页面上。让我们从食物日志页面开始。在以下代码中，一个名为 AdArea 的占位符 Grid 控件被添加到 GlobalCalendar 声明的正下方。代码隐藏文件确保更新 google_ads DIV 的位置，使其覆盖此占位符 Grid 控件。




```
<StackPanel Style="{StaticResource CalendarPanelStyle}">
    <toolkit:GlobalCalendar x:Name="Calendar" Style="{StaticResource CalendarStyle}"/>
    <toolkit:GlobalCalendar.CalendarDayButtonStyleSelector>
        <fitnesstrackerplus_calendar:ValidFoodLogDateSelector>
            <fitnesstrackerplus_calendar:ValidFoodLogDateSelector.ValidLogDateStyle>
                <Style BasedOn="{StaticResource BasicDayButtonStyle}"
                       TargetType="toolkit_primitives:GlobalCalendarDayButton">
                    <Setter Property="Background"
                            Value="#FFFFFF9999" />
                </Style>
            </fitnesstrackerplus_calendar:ValidFoodLogDateSelector.ValidLogDateStyle>
            <fitnesstrackerplus_calendar:ValidFoodLogDateSelector.InvalidLogDateStyle>
                <Style BasedOn="{StaticResource BasicDayButtonStyle}"
                       TargetType="toolkit_primitives:GlobalCalendarDayButton">
                    <Setter Property="Background"
                            Value="#FFFFFFFF" />
                </Style>
            </fitnesstrackerplus_calendar:ValidFoodLogDateSelector.InvalidLogDateStyle>
        </fitnesstrackerplus_calendar:ValidFoodLogDateSelector>
    </toolkit:GlobalCalendar.CalendarDayButtonStyleSelector>
    <Grid x:Name="AdArea" Style="{StaticResource AdAreaStyle}" />
</StackPanel>
```

代码片段 LogFood.xaml 位于 FitnessTrackerPlus_AdSense 项目中

- 3. 你需要确保当用户导航到页面时 google_ads DIV 元素可见，当用户离开页面时再次隐藏。以下代码重写了 OnNavigatedTo 和 OnNavigatedFrom 方法，利用 HtmlPage 对象访问 DIV 元素。与公共日记页实现类似，显示样式属性通过 SetStyleAttribute 方法进行切换。

```
protected override void OnNavigatedTo(NavigationEventArgs e)
{
    LoadFoodLog();
    // Display any advertisements
    HtmlElement ads = HtmlPage.Document.GetElementById("google_ads");
    ads.SetStyleAttribute("display", "");
}
protected override void OnNavigatedFrom(NavigationEventArgs e)
{
    base.OnNavigatedFrom(e);
    // Hide any advertisements
    HtmlElement ads = HtmlPage.Document.GetElementById("google_ads");
    ads.SetStyleAttribute("display", "none");
}
```

代码片段 FoodLog.xaml.cs 位于 FitnessTrackerPlus_AdSense 项目中

- 4. 添加一个方法来处理广告的定位，使其覆盖在占位符 Grid 控件之上。以下代码展示了 PositionAds 方法，该方法使用你之前使用过的相同技术，以确保 HTML 注释被定位到正确的位置。

![](img/48bd489c833bd759ce4dd6ba5f9656fe_456_0.png)

```
private void PositionAds()
{
    if (ActualHeight > 0 && ActualWidth > 0)
    {
        UIElement root = Application.Current.RootVisual as UIElement;
        GeneralTransform gt = AdArea.TransformToVisual(root);
        Point pos = gt.Transform(new Point(0, 0));
        HtmlElement ads = HtmlPage.Document.GetElementById("google_ads");
        ads.SetStyleAttribute("top", pos.Y.ToString() + "px");
        ads.SetStyleAttribute("left", pos.X.ToString() + "px");
        ads.SetStyleAttribute("width",
            AdArea.ActualWidth.ToString() + "px");
        ads.SetStyleAttribute("height",
            AdArea.ActualHeight.ToString() + "px");
    }
}
```

代码片段 FoodLog.xaml.cs 位于 FitnessTrackerPlus_AdSense 项目中

- 5. 确保在使用 ScrollViewer 控件时广告始终定位正确。你可以通过在 ScrollViewer 触发 LayoutUpdated 事件时调用 PositionAds 方法来实现这一点。你可以在页面的 Loaded 事件中使用以下代码行来做到这一点。

![](img/48bd489c833bd759ce4dd6ba5f9656fe_456_1.png)

```
Globals.MainScroll.LayoutUpdated += (se, ev) => { PositionAds(); };
```

代码片段 FoodLog.xaml.cs 位于 FitnessTrackerPlus_AdSense 项目中

- 6. 由于你显示的是一个相当长的广告横幅，你可能希望确保 DockPanel 控件的 MinHeight 属性设置为足够大的值，以保证整个广告在页面上可见；如果用户尚未向日志中添加任何食物，广告会截断屏幕，因为它是一个 HTML DIV 元素，而不属于 Silverlight 插件的一部分。

完成所有这些步骤后，你应该能够轻松地将类似代码应用到运动和测量日志页面，以确保当用户导航到这些页面时也会显示 Google 广告。此时，运行应用程序并导航到食物日志应显示类似图 11-6 的屏幕，尽管你看到的广告无疑与这里显示的不同。

![](img/48bd489c833bd759ce4dd6ba5f9656fe_457_0.png)

## PayPal

与其试图通过按点击付费广告来产生收入，你可能会决定简单地向用户收取经常性的月费以获得网站访问权限，这样会更好。如设计部分所讨论，你确实有选择完全自行处理信用卡处理的选项，但对于 FitnessTrackerPlus，你将使用 PayPal 提供的开发者 API。

目前，PayPal 为你的网站提供多种不同的解决方案。最突出的两种是 Website Payments Standard 和 Website Payments Pro：

- Website Payments Standard：PayPal 提供的基本产品，这是在你自己的解决方案中最简单易用的一种。标准产品通常涉及登录你的 PayPal 账户，并根据你要销售的产品创建自定义支付按钮。按钮生成后，你只需将代码粘贴到你的网页上——类似于 AdSense，你正在使用生成的代码。完成后，用户将看到 PayPal 支付标志，当他们点击按钮时，将被重定向到支付处理页面。
- Website Payments Pro：这要复杂得多，因为它提供了一个完整的 SDK，你可以使用它将支付功能直接集成到你的网站中。这意味着你的用户永远不会离开你的网站，而是被重定向到 PayPal 来处理支付。

对于 FitnessTrackerPlus，出于几个原因，你将使用 Standard 产品。SDK 的 Standard 版本具有更优惠的成本。PayPal 为 Pro 版本收取月费，在撰写本文时，如果你每月销售额低于 3,000 美元，则必须每月支付 30 美元才能访问 SDK 的 Pro 版本。当你刚开始时，不太可能有超过 600 个付费用户加入该网站。Standard 版本没有月费。但是，你需要支付交易费，该费用因你的销售量而异。费用通常在 3% 左右，考虑到 PayPal 承担了存储和处理信用卡信息的所有额外风险，5 美元的 3% 并不算差。

## 开始使用 Website Payments Standard

要开始使用 PayPal，请确保你已经设置好经过验证的 PayPal 账户。如果你在过去几年中在 eBay 上花过时间，可能已经这样做了。如果没有，只需访问 http://www.paypal.com 注册一个新账户。

创建账户时，考虑将其更改为商业账户。PayPal 商业账户没有额外费用，但如果你要销售月度订阅，你确实会获得一些有助于更好地管理订阅的好功能。注册商业账户也有助于让你网站的会员显得更专业。如果你决定创建商业账户，还需要额外的一步；你需要通过将账户与主要信用卡关联来进行账户验证。大多数个人 PayPal 账户关联的是支票账户，但当你切换到商业账户时，你必须提供一个主要信用卡，以便 PayPal 在需要向客户退款时使用。一旦你成功注册了商业账户，就可以开始收款并创建要在页面上显示的订阅按钮。

不过，在这样做之前，请确保你的集成实际上可以在不使用真钱的情况下正常工作。Website Payments Standard 和 Website Payments Pro 用户都可以注册开发者账户，以及他们的主账户。开发者账户让你可以使用 PayPal 提供的最佳功能之一——沙箱，这是一个用于测试你网站与 PayPal 集成的绝佳工具。沙箱本质上是真实 PayPal 网站的完整复制，每笔交易都使用测试数据。不会有真钱交易，但功能与真实 PayPal 网站完全相同。这样你就可以测试各种场景，看看什么有效、什么无效，而无需使用真钱或真实信用卡信息来测试代码。在大多数情况下，如果你的解决方案在沙箱中工作正常，你可以指望它在真实网站上也能正常工作；你唯一需要做的更改就是将 PayPal 代码从 Sandbox URL 指向真实的实时 URL。

要开始使用沙箱，你应该执行以下操作：

- 1. 访问 http://developer.paypal.com 上的主沙箱网站。
- 2. 单击注册按钮，填写注册表单中的必填字段。
- 3. 检查你的电子邮件，查找验证链接。
- 4. 单击链接以激活你的新开发者账户。
- 5. 登录沙箱网站，你将看到如图 11-7 所示的屏幕。从此处，你可以访问多个链接，指向各种测试工具、测试账户和测试电子邮件。





![](img/48bd489c833bd759ce4dd6ba5f9656fe_459_0.png)

### 图 11-7

- 6. 设置几个测试账户。沙箱允许您创建虚拟买家和卖家账户。单击“测试账户”链接，您将看到如图 11-8 所示的页面。

- 7. 单击“预配置”链接。预配置选项为您提供了一种快速简便的方法来创建所需的买家和卖家账户。

![](img/48bd489c833bd759ce4dd6ba5f9656fe_459_1.png)

### 图 11-8

- 8. 填写相应的账户信息。图 11-9 显示了测试买家账户的已完成表单。请记住，这些只是测试账户，因此您只需关注登录电子邮件和密码字段。您需要使用这两个字段才能使用新创建的测试账户登录到沙箱。

![](img/48bd489c833bd759ce4dd6ba5f9656fe_460_0.png)

### 图 11-9

- 9. 重复步骤 6-8 为卖家创建测试账户。

- 10. 一旦您成功创建了两个测试账户，您需要使用卖家账户登录并创建您将使用的 FitnessTrackerPlus 订阅按钮。您可以通过在“测试账户”屏幕上选择卖家测试账户并单击“进入沙箱测试站点”按钮来访问该账户。您将看到一个弹出窗口，其中包含看起来像 PayPal 网站真实版本的内容。然而，如图 11-10 所示，该网站明显标有沙箱版本的徽标，且“测试站点”字样应清楚表明这不是真实的 PayPal 网站，尽管登录后一切都将与正式版本一样运作。

![](img/48bd489c833bd759ce4dd6ba5f9656fe_461_0.png)

### 图 11-10

- 11. 使用创建测试卖家账户时生成的密码登录。电子邮件地址字段应已为您填写。您将看到典型的 PayPal 主页，其中包含您在正式网站上会看到的所有仪表板信息。

- 12. 要创建 FitnessTrackerPlus 订阅按钮，请前往商户服务页面。如图 11-11 所示，此页面上有许多可供选择的选项。

- 13. 要继续，您应单击位于“创建按钮”菜单下的“订阅”链接。

![](img/48bd489c833bd759ce4dd6ba5f9656fe_462_0.png)

### 图 11-11

下一页分为几个类别。第一个类别涉及实际的订阅按钮信息。如图 11-12 所示，您需要为订阅输入名称以及价格。如前所述，希望加入 FitnessTrackerPlus 的用户需要每月支付 5 美元。

![](img/48bd489c833bd759ce4dd6ba5f9656fe_463_0.png)

### 图 11-12

- 14. 保存对新配置按钮的更改。在此情况下，您无需担心任何其他选项，因此可以跳过该步骤。PayPal 会保存按钮设置的副本，以便您日后轻松检索，而无需经历从头重新创建按钮的过程。虽然这些设置对于您刚创建的简单按钮并不特别有用，但如果您要设置许多可选的按钮设置和参数，这些设置可能会派上用场。PayPal 现在向您展示了如图 11-13 所示的 HTML 代码。

- 15. 将此代码复制并粘贴到 FitnessTrackerPlus 应用程序中以显示 PayPal 订阅按钮。由于您已在公共日记功能中集成了基于 HTML 的评论，因此向解决方案中引入一些额外的 HTML 元素不应该太麻烦。

![](img/48bd489c833bd759ce4dd6ba5f9656fe_464_0.png)

### 图 11-13

现在，您已拥有 PayPal 按钮的代码，是时候了解如何将其正确集成到 FitnessTrackerPlus 应用程序中了。您很快就会发现，这些测试账户和沙箱环境是调试或测试每月订阅付款流程的宝贵工具。

## 将 PayPal 订阅与 FitnessTrackerPlus 集成

您目前拥有需要显示的 PayPal 订阅代码——但仅限 HTML 格式。就像您为公共日记页面所做的那样，您在主 FitnessTrackerPlus.aspx 页面上添加一个新的 <div> 元素，该元素负责托管订阅按钮。需要注意的一件事是在放置 <div> 元素之前关闭现有的 ASP.NET <form> 标签。为 PayPal 按钮生成的代码包含其自己的 <form> 标签，如果您只是将其直接放在保留用于评论的 <div> 元素下方，PayPal 代码将无法正常工作。与将用户重定向到 PayPal 支付页面不同，单击按钮只会生成一个标准的 ASP.NET 回发事件，这不是您在此处希望发生的情况。通过在放入按钮代码之前关闭现有的 <form> 标签，您可以确保 PayPal 代码将正确工作。

请记住，就像评论区域一样，这个新的 DIV 元素需要将其 display 样式属性设置为 none，以便在主页面首次可见时它不会出现。就像评论区域一样，您需要根据注册页面是否可见来切换此按钮的可见性。以下代码显示了一个名为 paypal_area 的新 DIV 元素被放置在 FitnessTrackerPlus.aspx 页面上，位于主 <form> 标签关闭之后。

```
<div id="comment_area"
style="position:absolute;top:0px;left:0px;width:600px;display:none;">
<div id="comment_editor" style="position:absolute;top:0px;left:0px;display:none;"
asp:Editor_runat="server" ID="CommentEditor" NoScript="true" />
</div>
</form>
<div id="paypal_area" style="position:absolute;top:0px;left:0px;display:none;"
<form name="paypal_form"
action="https://www.sandbox.paypal.com/cgi-bin/webscr" method="post">
<input type="hidden" name="cmd" value="_s-xclick" />
value="YOUR BUTTON ID GOES HERE" />
<input type="hidden" name="custom" value="**" />
<input type="image"
src="https://www.sandbox.paypal.com/en_US/i/btn/btn_subscribeCC_LG.gif" border="0"
name="submit" alt="PayPal - The safer, easier way to pay online!" />
<img alt="" border="0"
src="https://www.sandbox.paypal.com/en_US/i/scr/pixel.gif" width="1" height="1" />
</div>
</form>
```

代码片段 FitnessTrackerPlus.aspx 位于 FitnessTrackerPlus.PayPal 项目中

## 将 PayPal 与用户注册集成

按钮已就位，是时候重新审视初始注册页面并对其进行必要的修改，以便显示 PayPal 订阅按钮。请执行以下步骤：

- 1. 添加一个占位符 Grid 控件，该控件将负责托管 PayPal DIV 元素。您可以删除现有按钮并用占位符 Grid 替换它。

- 2. 更改文本，让访问者知道使用该网站现在每月花费五美元。您不希望他们在单击订阅按钮时感到惊讶。清单 11-1 显示了带有新占位符 Grid 的更新后的注册页面。

### 清单 11-1: Signup.xaml

```
<navigation:Page x:Class="FitnessTrackerPlus.Views.Signup"
xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
xmlns:navigation="clr-namespace:System.Windows.Controls;assembly=System.Windows.Controls.Navigation"
xmlns:controls="clr-namespace:FitnessTrackerPlus.Controls"
xmlns:data="clr-namespace:System.Windows.Controls;
assembly=System.Windows.Controls.Data.DataForm.Toolkit"
Title="FitnessTrackerPlus - Signup">
<navigation:Page.Resources>
<x:Key="SignupGridStyle" TargetType="Grid">
<Setter Property="HorizontalAlignment" Value="Center" />
</Style>
<Style x:Key="UserRegistrationFormStyle" TargetType="data:DataForm">
<Setter Property="AutoGenerateFields" Value="False" />
<Setter Property="AutoEdit" Value="True" />
<Setter Property="CommandButtonsVisibility" Value="None" />
<Setter Property="Header" Value="Your just seconds
away from starting your journal, membership is only $5 dollars per month,
just fill out form below to get started" />
</Style>
<Style x:Key="RegistrationButtonStyle" TargetType="Grid">
<Setter Property="HorizontalAlignment" Value="Center" />
<Setter Property="Margin" Value="-10,20,0,0" />
</Style>
</navigation:Page.Resources>
<navigation:Page.Resources>
<Grid Style="{StaticResource SignupGridStyle}">
<Grid.RowDefinitions>
<RowDefinition />
<RowDefinition />
</Grid.RowDefinitions>
<Grid.RowDefinitions>
<data:DataForm x:Name="UserRegistration"
Style="{StaticResource UserRegistrationFormStyle}" Grid.Row="0">
<data:DataForm.EditTemplate>
<DataTemplate>
<StackPanel>
<data:DataField>
<TextBox Text="Binding email_address,
Mode="TwoWay)" />
</data:DataField>
<data:DataField>
<controls:PasswordControl
PasswordText="Binding password,
Mode="TwoWay)" />
</data:DataField>
<data:DataField>
<TextBox Text="Binding security_question,
Mode="TwoWay)" />
</data:DataField>
<data:DataField>
<TextBox Text="Binding security_answer,
Mode="TwoWay)" />
</data:DataField>
</StackPanel>
</DataTemplate>
</data:DataForm.EditTemplate>
</data:DataForm>
<Grid x:Name="PayPalArea" Grid.Row="1"
Style="{StaticResource RegisterButtonStyle}" />
</Grid>
</navigation:Page>
```





- 确保承载图像的 HTML DIV 元素在访问者到达注册页面时可见，并在用户离开页面时将其隐藏。在以下代码中，HtmlPage 对象再次使您能够访问 DIV 元素的 display 属性，并在 OnNavigatedTo 和 OnNavigatedFrom 事件处理程序中将其切换。

```csharp
protected override void OnNavigatedTo(NavigationEventArgs e)
{
    HtmlPage.Document.GetElementById("paypal_area").SetStyleAttribute
    ("display", "");
}

protected override void OnNavigatedFrom(NavigationEventArgs e)
{
    base.OnNavigatedFrom(e);
    HtmlPage.Document.GetElementById("paypal_area").SetStyleAttribute
    ("display", "none");
}
```

代码片段 Signup.xaml.cs 位于 FitnessTrackerPlus.PayPal 项目中

- 虽然事件处理程序负责在注册页面上显示新的 PayPal 按钮，但您仍需考虑 DIV 的位置。如果您记得，当您在公共日记页面上显示评论区域时，您仍需确保其位置正确。同样，您需要一个方法，确保 PayPal DIV 元素显示在与占位符 Grid 控件相同的位置。您还需要在页面滚动时随时调用此方法。以下代码展示了一个 PositionButton 方法，它使用了您之前使用的相同技术：获取 Grid 控件的相对位置，并将其转换为可用于绝对定位 HTML DIV 元素的坐标。

```csharp
private void PositionButton()
{
    if (ActualHeight > 0 && ActualWidth > 0)
    {
        UIElement root = Application.Current.RootVisual as UIElement;
        GeneralTransform gt = PayPalArea.TransformToVisual(root);
        Point pos = gt.Transform(new Point(0, 0));

        HtmlPage.Document.GetElementById("paypal_area");

        paypal.SetStyleAttribute("top", pos.Y.ToString() + "px");
        paypal.SetStyleAttribute("left", pos.X.ToString() + "px");
    }
}
```

代码片段 Signup.xaml.cs 位于 FitnessTrackerPlus.PayPal 项目中

![](img/48bd489c833bd759ce4dd6ba5f9656fe_467_0.png)

![](img/48bd489c833bd759ce4dd6ba5f9656fe_467_1.png)

- 为了确保用户滚动页面时 DIV 位置随时更新，您只需确保在主 ScrollViewer 控件的 LayoutUpdated 事件触发时调用 PositionButton 方法即可。

```csharp
Globals.MainScroll.LayoutUpdated += (se, ev) => { PositionButton(); };
```

代码片段 Signup.xaml.cs 位于 FitnessTrackerPlus_PayPal 项目中

![](img/48bd489c833bd759ce4dd6ba5f9656fe_468_0.png)

情况良好！到目前为止，按钮将显示，并且单击后访问者将被重定向到 PayPal 支付网站。由于访问者实际上将离开此站点，这引发了一个有趣的问题。如何将用户发送到 PayPal，同时仍然收集创建新用户帐户所需的注册字段？由于 PayPal 订阅按钮是基于 HTML 的输入元素，因此没有基于 Silverlight 的事件处理程序。因此，您甚至不会在访问者实际单击按钮并离开 FitnessTrackerPlus 站点时收到通知。即使收到通知，您也不希望在确定已收到会员费之前实际创建新帐户。让我们逐一解决这些问题。

## 在处理付款之前验证字段

首先，您需要以某种方式收到访问者正在离开站点进行付款的通知。这是必要的，因为您必须在允许访问者继续前往付款页面之前确保所有注册字段都经过验证。如果验证失败，访问者必须留在注册页面上，以便他们可以看到显示的验证错误消息。

要实现此功能，您将使用 Silverlight 中可用的 HTML DOM Bridge 功能。您已经了解如何从 Silverlight 代码访问 HTML 元素，但现在您要做的基本上是这个过程的逆向操作。请执行以下步骤：

- 调用 Signup 页面中的一个方法，该方法执行 DataForm 验证并告知调用者是否可以继续提交表单。为了允许从 JavaScript 访问 Signup 页面，您通过调用 HtmlPage 对象的 RegisterScriptableObject 方法将页面对象注册到 HTML DOM Bridge。这应在 Signup 页面的构造函数中完成，如以下代码所示。

![](img/48bd489c833bd759ce4dd6ba5f9656fe_468_1.png)

```csharp
public Signup()
{
    InitializeComponent();

    UserRegistration.CurrentItem = newUser;
    Globals.MainScroll.LayoutUpdated += (se, ev) => { PositionButton(); };
    HtmlPage.RegisterScriptableObject("Signup", this);
}
```

代码片段 Signup.xaml.cs 位于 FitnessTrackerPlus_PayPal 项目中

- 添加一个带有 `ScriptableMember` 特性的方法。该方法将负责执行 `DataForm` 验证例程，并在访问者单击 PayPal 订阅按钮时被调用。目前，以下代码将仅返回 `DataForm` 对象的 `ValidateItem` 方法的结果。

```csharp
[ScriptableMember]
public bool ValidateForm()
{
    return UserRegistration.ValidateItem();
}
```

代码片段 Signup.xaml.cs 位于 FitnessTrackerPlus_PayPal 项目中

- 修改 PayPal 按钮代码以添加一个将调用 `ValidateForm` 方法的 onclick 处理程序。在以下代码中，可以通过调用 `getElementById` 并使用分配给插件的 ID 来访问 Silverlight 插件。之后，Silverlight 客户端中任何已注册的对象都将在 `Content` 属性中可用。在此示例中，您将使用在 `RegisterScriptableObject` 调用中使用的名称（即 `Signup`）来访问页面。这为您提供了一个可用于操作的页面实例，当然，您随后可以调用 `ValidateForm` 方法。HTML DOM Bridge 会处理使所有这些正常工作所需的幕后工作。

```html
<script language="javascript" type="text/javascript">
function validateSignup() {
    var silverlight = document.getElementById('SilverlightControl');
    if (silverlight.Content.Signup.ValidateForm())
        document.paypal_form.submit();
    else
        return false;
}
</script>
<div id="paypal_area" style="position:absolute;top:0px;left:0px;
display:none">
<form name="paypal_form"
action="https://www.sandbox.paypal.com/cgi-bin/webscr" method="post">
<input type="hidden" name="cmd" value="_s-xclick" />
<input type="hidden" name="hosted_button_id"
value="YOUR BUTTON ID GOES HERE" />
<input type="hidden" name="custom" value="" />
<input onclick="return validateSignup();" type="image"
src="https://www.sandbox.paypal.com/en_US/i/btn/btn_subscribeCC_LG.gif"
border="0" name="submit" alt="PayPal - The safer,
easier way to pay online!" />
<img src="https://www.sandbox.paypal.com/en_US/i/scr/pixel.gif"
width="1" height="1" />
</form>
</div>
```

![](img/48bd489c833bd759ce4dd6ba5f9656fe_469_0.png)

代码片段 FitnessTrackerPlus.aspx 位于 FitnessTrackerPlus_PayPal 项目中

现在您可以确定验证将在访问者被重定向到 PayPal 付款页面之前发生，但创建新用户帐户呢？您可以在执行验证后创建帐户，但您无法确定访问者是否实际完成了付款流程。在这种情况下，访问者将被重定向到 PayPal，但在完成付款之前，其 FitnessTrackerPlus 帐户就已经创建好了，访问者可以直接返回并登录，而不是实际付款给您。显然，这不是一个可行的解决方案。幸运的是，PayPal 提供了一些功能，您可以使用这些功能来确保在创建新帐户之前用户确实已完成付款流程。

## 自动返回

创建新 PayPal 帐户时，您可以启用几个在需要收到付款完成通知时非常有用的功能。其中一项名为 Auto Return 的功能允许您提供一个 URL，PayPal 将在用户完成付款后将其重定向到该 URL。在您的情况中，这将把用户发送回 FitnessTrackerPlus，以便他们可以登录网站，而不是被迫找到返回主页面的方法。

通过利用导航框架的强大功能，您可以轻松为 PayPal 提供一个 URL，该 URL 将用户引导至嵌入在 Silverlight 应用程序本身中的自定义付款完成页面，而不是另一个 ASP.NET 页面。这似乎也是放置用户帐户创建代码的好地方，因为您可以确保在用户到达此 Auto Return URL 时，付款处理页面已完成。要启用 Auto Return，请执行以下步骤：

- 登录您的 PayPal Sandbox 帐户并进入卖家测试帐户网站。
- 单击 My Account 选项卡下的 Profile 链接。当配置文件页面加载时，您将看到另一组链接，如图 11-14 所示。
- 单击 Selling Preferences 列下的 Website Payment Preferences 链接。您看到的第一个选项是 Auto Return 功能。
- 您需要同时启用该功能并提供返回 URL。在此情况下，计划向项目中添加一个 SignupComplete 页面，该页面将可通过 http://www.FitnessTrackerPlus.com/FitnessTrackerPlus.aspx#SignupComplete 访问。图 11-15 显示了 FitnessTrackerPlus 的 Auto Return 设置。
- Auto Return 页面需要满足一些要求。基本上，这涉及让用户知道付款流程已完成，交易详情将通过电子邮件发送给用户。如图 11-15 所示，PayPal 提供了适合 Auto Return 页面所需文本的示例。对于 FitnessTrackerPlus，您将在 SignupComplete 页面上使用类似的措辞。





![](img/48bd489c833bd759ce4dd6ba5f9656fe_471_0.png)

图 11-14

![](img/48bd489c833bd759ce4dd6ba5f9656fe_471_1.png)

图 11-15

## 支付数据传输

此时，您已将 PayPal 配置为将用户返回到自定义返回页面，以便您知道支付流程何时完成。当访问此页面时，您应该能够创建用户帐户，但有一个小问题。您不再能访问注册页面中的任何用户注册字段值。没有这些信息，您如何创建新帐户呢？好吧，当 PayPal 将用户重定向回自动返回页面时，它会附带一个包含所有交易详细信息的查询字符串。此功能称为支付数据传输，可以在同一网站支付偏好设置页面上轻松启用。图 11-16 显示此选项已为沙箱卖家帐户启用。

![](img/48bd489c833bd759ce4dd6ba5f9656fe_472_0.png)

图 11-16

这些交易详细信息中包含了原始支付按钮上名为 custom 的隐藏 `<input>` 标签中放置的任何值。这意味着，如果您在表单提交前将用户注册字段的值注入到 `<input>` 标签中，这些相同的值将可从 SignupComplete 页面的查询字符串中访问。要访问 `<input>` 标签，您需要添加一个 id 属性。以下代码显示了更新后的 PayPal 支付按钮代码，其中自定义 `<input>` 标签已修改为包含名为 custom_paypal_field 的 id 属性。

```html
<div id="paypal_area" style="position:absolute;top:0px;left:0px;display:none">
<form name="paypal_form"
action="https://www.sandbox.paypal.com/cgi-bin/webscr" method="post">
<input type="hidden" name="cmd" value="_s-xclick" />
<input type="hidden" name="hosted_button_id" value="YOUR BUTTON ID GOES HERE">
<input id="custom_paypal_field" type="hidden" name="custom" value="" />
<input onclick="return validateSignup();" type="image"
src="https://www.sandbox.paypal.com/en_US/i/btn/btn_subscribeCC_LG.gif" border="0"
name="submit" alt="PayPal - The safer, easier way to pay online!">
<img alt="" border="0"
src="https://www.sandbox.paypal.com/en_US/i/scr/pixel.gif" width="1" height="1" />
</form>
</div>
```

代码片段 FitnessTrackerPlus.aspx 位于 FitnessTrackerPlus_PayPal 项目中

为确保您接收到用户注册值，需要确保它们被注入到此隐藏 `<input>` 标签中。因为单击按钮时会调用 ValidateForm 方法，所以这是修改 `<input>` 标签值的绝佳位置。以下代码显示了更新后的 `ValidateForm` 方法，该方法已修改为将用户注册值的逗号分隔字符串注入到 `custom_paypal_field` 标签中。

```csharp
[ScriptMember]
public bool ValidateForm()
{
    if (UserRegistration.ValidateItem())
    {
        HtmlElement custom_input =
        HtmlPage.Document.GetElementById("custom_paypal_field");
        custom_input.SetProperty("value", String.Format("{0}, {1}, {2}, {3}",
        newUser.email_address, newUser.password, newUser.security_question,
        newUser.security_answer));
        return true;
    }
    else
    {
        MessageBox.Show("Please ensure that you have filled out all of the required fields correctly.",
        "FitnessTrackerPlus Signup", MessageBoxButton.OK);
        return false;
    }
}
```

代码片段 Signup.xaml.cs 位于 FitnessTrackerPlus_PayPal 项目中

做出此更改后，当用户被重定向到 SignupComplete 页面时，所有用户注册变量现在都可从查询字符串中访问。说到这一点——现在是创建此页面的好时机。您可以在 Views 文件夹中添加一个名为 SignupComplete 的新页面。如前所述，此页面的唯一要求是让用户知道支付已完成，且支付详情将通过电子邮件发送到其帐户。不幸的是，由于此要求，您将无法像以前那样自动登录用户并将其带到仪表板页面。用户需要在继续之前能够阅读所需信息。不过，您可以向用户显示一个登录按钮，将其带到仪表板。您不需要让他们再次输入电子邮件地址和密码信息，因为这些信息可以轻松从查询字符串中提取。清单 11-2 显示了 SignupComplete 页面的 XAML 代码。

### 清单 11-2：SignupComplete.xaml

```xml
<navigation:Page x:Class="FitnessTrackerPlus.Views.SignupComplete"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
    xmlns:navigation="clr-namespace:System.Windows.Controls;assembly=System.Windows.Controls.Navigation">
<navigation:Page.Resources>
    <Style x:Key="RegistrationCompleteStyle" TargetType="TextBlock">
        <Setter Property="FontSize" Value="16" />
        <Setter Property="Margin" Value="0,0,0,5" />
        <Setter Property="TextAlignment" Value="Center" />
        <Setter Property="Visibility" Value="Collapsed" />
    </Style>
    <Style x:Key="LoginButtonStyle" TargetType="Button">
        <Setter Property="Margin" Value="0,0,0,5" />
        <Setter Property="Visibility" Value="Collapsed" />
    </Style>
</navigation:Page.Resources>
<StackPanel>
    <TextBlock Text="Congratulations you have successfully joined FitnessTrackerPlus, please click the Login button below to proceed to your journal." Style="{StaticResource RegistrationCompleteStyle}" />
    <TextBlock Text="Your payment has been processed and details will be sent to your email account shortly." Style="{StaticResource RegistrationCompleteStyle}" />
    <TextBlock x:Name="LoginButton" Content="Login Now" Style="{StaticResource LoginButtonStyle}" />
    <TextBlock x:Name="FailureText" Text="An error occurred while creating your account, please contact support for further help." Style="{StaticResource RegistrationCompleteStyle}" />
</StackPanel>
</navigation:Page>
```

您可能已注意到，在清单 11-2 中，登录按钮和 FailureText TextBlock 控件的 Visibility 属性均设置为 Collapsed。只有在帐户创建操作无错误完成时，您才希望登录按钮可见；否则，您需要让用户知道帐户未创建，因此将改为显示 FailureText。无论如何，您仍然需要显示 PayPal 要求的文本。

在此页面的代码隐藏文件中，在使用查询字符串中的信息创建新用户帐户之前，您需要退后一步，问自己以下问题。我如何知道此页面请求及其附带的查询字符串信息确实来自 PayPal？我如何知道它是由于用户填写用户注册表单而产生的？您不能只是信任这是事实，因为没有什么能阻止黑客发现 SignupPage 的 URL，并可能使用黑客字符串变量创建新帐户。作为支付数据传输机制的一部分，PayPal 还要求您验证其在查询字符串中包含的信息。这涉及将事务 ID 和名为身份令牌的其他字段发布回 PayPal，以便它可以检查是否为有效交易。事务 ID 可作为查询字符串参数之一使用，但身份令牌实际上是 PayPal 在您启用支付数据传输功能时为您生成的硬编码值，如前面所示的图 11-16。

您需要复制此值，并将其作为私有变量存储在 SignupComplete 页面中，如以下代码所示。请记住，您的身份令牌将与示例代码不同，因此您应始终将示例代码中的 PayPal 值替换为您自己生成的值。

```csharp
private readonly string IdentityToken = "7c7d4c-rcbvb9q6injfgQd9m9Xkclw9h3tgD_PgNXTX41uWlIkF0D65$";
```

> 代码片段 SignupComplete.aspx.cs 位于 FitnessTrackerPlus.PayPal 项目中

与 PayPal 验证交易涉及一个简单的 HTTP POST 操作，但尽管从 Silverlight 客户端直接执行此操作可能很诱人，但这行不通。事实上，任何此类尝试都只会导致 SecurityException。这是因为 PayPal 未实现跨域策略文件，且 Silverlight 客户端只有在目标服务器上存在此类策略时，才能对主域外进行调用。这并不意味着无法进行验证；它只是意味着您需要从托管在 FitnessTrackerPlus.com 上的 Web 服务中发出 POST 调用。在此示例中，由于此操作与创建新用户帐户相关，您可以在 UserInformationService 类中添加一个标记有 [Invoke] 特性的新方法。我们将此方法命名为 ValidatePayPal，该方法的实现将简单地使用 HttpWebRequest 对象将所需的验证字符串发布到 PayPal。PayPal 通过检查发布的字符串来验证请求，如果指定了有效的事务 ID 和身份令牌，PayPal 将返回一条“SUCCESS”消息。以下代码显示了已添加到 UserInformationService 类的 ValidatePayPal 方法。

```csharp
[Invoke]
public bool ValidatePayPal(string validationString)
{
    HttpWebRequest request = HttpWebRequest.Create(validationString) as HttpWebRequest;
    HttpWebResponse response = request.GetResponse() as HttpWebResponse;
    if (response.StatusCode == HttpStatusCode.OK)
    {
        Stream stream = response.GetResponseStream();
        StreamReader reader = new StreamReader(stream, Encoding.GetEncoding("UTF-8"));
        string result = reader.ReadLine();
        if (result == "SUCCESS")
        return true;
    }
    return false;
}
```

> 代码片段 UserInformationService.cs 位于 FitnessTrackerPlus.PayPal 项目中

该实现非常简单，从 ASP.NET 后端轻松实现。发布字符串后，您只需读取响应的第一行。如果找到“SUCCESS”消息，则可以确信请求是合法的且交易信息有效。

现在剩下的唯一事情是实际解析查询字符串，并使用事务 ID 和身份令牌验证请求。您应该在 OnNavigatedTo 事件处理程序中执行此操作。





SignupComplete 页面。在以下代码中，事务 ID 以及所有用户帐户详细信息均从查询字符串中提取，并使用适当信息调用 ValidatePayPal 方法。如果请求成功验证，则创建用户帐户。当帐户创建步骤完成后，将调用 CreateUserCallback 方法，只要此步骤中未发生错误，就会显示“登录”按钮；否则，将显示失败消息。

![](img/48bd489c833bd759ce4dd6ba5f9656fe_476_0.png)

```csharp
private UserInformationContext context = new UserInformationContext();
private UserInformation newUser = new UserInformation();
private readonly string identityToken = "* YOUR IDENTITY TOKEN GOES HERE*";

protected override void OnNavigatedTo(NavigationEventArgs e)
{
    if (NavigationContext.QueryString.Count > 0)
    {
        // Custom user registration fields are in the cm query string variable
        string userData = NavigationContext.QueryString["cm"];
        string[] values = userData.Split(',');

        // Save the user information values
        newUser.email_address = values[0];
        newUser.password = values[1];
        newUser.security_question = values[2];
        newUser.security_answer = values[3];

        // Validate that the request came from Paypal and is valid
        // Transaction id is in the tx query string variable
        string validatePayPal =
        String.Format("https://www.sandbox.paypal.com/cgi-bin/webscr?tx=0&at=1&cmd=_notify-synch", NavigationContext.QueryString["tx"], identityToken);

        context.ValidatePayPal(validatePayPal, (ValidateComplete) =>
        {
            if (ValidateComplete.HasError)
            {
                if (ValidateComplete.Value)
                {
                    context.CreateUser(newUser.email_address,
                    newUser.password, newUser.email_address, newUser.security_question,
                    newUser.security_answer, CreateUserCallback, newUser);
                }
                else
                {
                    FailureText.Visibility = Visibility.Visible;
                    Login.Visibility = Visibility.Collapsed;
                }
            }
            else
            {
                FailureText.Visibility = Visibility.Visible;
                Login.Visibility = Visibility.Collapsed;
            }
        });
    }
}
} }, null);
}
private void CreateUserCallback(InvokeOperation<UserInformation> result)
{
    if (!result.HasError)
    {
        FailureText.Visibility = Visibility.Collapsed;
        Login.Visibility = Visibility.Visible;
    }
    else
    {
        FailureText.Visibility = Visibility.Visible;
        Login.Visibility = Visibility.Collapsed;
    }
}
```

代码片段 SignupComplete.xaml.cs 位于 FitnessTrackerPlus_PayPal 项目中

此过程所需的最后一步是处理“登录”单击事件并自动将用户登录到网站。请记住，您之前已对 MainPage 代码隐藏文件进行了修改，以侦听 SignupComplete 事件。现在，您需要将原始 Signup 页面中的 SignupComplete 事件代码移动到 SignupComplete 页面。执行此操作后，当单击“登录”按钮时，您需要触发该事件。在以下代码中，这是在 SignupComplete 类的 Loaded 事件中处理的。

```csharp
public SignupComplete()
{
    InitializeComponent();
    Loaded += (s, e) =>
    {
        Login.Click += (se, ev) =>
        {
            if (SignupCompleted != null)
            SignupCompleted(this, new SignupEventArgs(newUser));
        };
    };
}
```

代码片段 SignupComplete.xaml.cs 位于 FitnessTrackerPlus_PayPal 项目中

最后，您需要修改 MainSiteFrame_Navigated 事件处理程序，将 NavigationEventArgs 变量强制转换为 SignupComplete 类的实例，而不是 Signup 页面类。以下代码显示了此最终修改。

```csharp
private void MainSiteFrame_Navigated(object sender, NavigationEventArgs e)
{
    if (e.Uri.OriginalString.Contains("SignupComplete"))
    {
        FitnessTrackerPlus.Views.SignupComplete signupComplete = e.Content as
FitnessTrackerPlus.Views.SignupComplete;

signupComplete.SignupCompleted += (s, ev) =>
{
    WebContext.Current.Authentication.Login(new
    LoginParameters(ev.NewUser.email_address, ev.NewUser.password),
    (LoginCompleteCallback) =>
    {
        GetUserInformation();
    }, null);
});
}
```

代码片段 MainPage.xaml.cs 位于 FitnessTrackerPlus_PayPal 项目中

将所有这些内容整合在一起后，您应该能够运行应用程序并使用 PayPal 沙箱帐户创建新用户。要真正测试此功能，您必须将解决方案部署到实时服务器，因为 PayPal 自动返回和支付数据传输功能无法针对本地 Visual Studio Web 服务器工作。虽然 FitnessTrackerPlus 部署的内容留待下一章介绍，但让我们假设您已部署它，并逐步了解用户注册流程。

- 1. 导航到图 11-17 显示的新 Signup 页面。请注意，新的 PayPal 订阅按钮正在显示。
- 2. 通过跳过几个必填字段并单击 Subscribe 按钮来测试验证。提交不会被重定向到 PayPal 支付页面，而是被取消，您将看到类似图 11-18 所示的验证错误。

![](img/48bd489c833bd759ce4dd6ba5f9656fe_478_0.png)

## 图 11-17

![](img/48bd489c833bd759ce4dd6ba5f9656fe_479_0.png)

## 图 11-18

- 3. 在所有必填字段中输入信息并单击 PayPal 按钮。您将被重定向到图 11-19 所示的 PayPal 支付页面。
- 4. 使用您之前创建的买方测试帐户登录 PayPal 沙箱帐户。但是，在此之前，请确保您已使用主沙箱登录名登录到沙箱网站；否则，测试买方和卖方帐户登录将不可用。只有在使用主凭据登录到沙箱网站后，这些登录才处于活动状态。随后，您将看到图 11-20 所示的支付审核页面。
- 5. 单击 Pay 按钮。随后，您将被重定向回 FitnessTrackerPlus SignupComplete 页面，并看到图 11-21 所示的 SignupComplete 页面。
- 6. 单击 Login 按钮。您将被带到仪表板页面。

## Nick Lercenski's Test Store

### 输入付款信息

PayPal 为您的商家 Nick Lercenski's Test Store 安全处理付款。要继续，请输入以下所需信息。[了解有关 PayPal 的更多信息]

| 订阅对象 | 条款 | 金额 |
| :--- | :--- | :--- |
| FitnessTracker 订阅 | 每月 $9.98 美元 | $9.98 美元 |

PayPal 结账
使用 PayPal 快速付款。免费且私密：商家永远不会看到您的财务信息。
电子邮件：buyer_1256661133_per...
密码：*******
[忘记您的密码或电子邮件？]
没有 PayPal 帐户？使用您的信用卡或银行帐户（如可用）。
[登录]

## 图 11-19

## Nick Lercenski's Test Store

### 审核您的付款

| 订阅对象 | 条款 | 金额 |
| :--- | :--- | :--- |
| FitnessTracker 订阅 | 按月服务。随时可取消。生效日期 2008 年 10 月 8 日 | $9.98 美元 |

查看以下信息。如果需要更改帐户详细信息，请单击编辑账单信息以了解有关您的政策和付款方式的更多信息。

#### 账单信息

名：Nick
姓：Lercenski's Test Store
电子邮件地址：buyer_1256661133_per...

#### 付款方式

即时转账 - 来自 Chase Checkcard 银行账户...1956 的 $0.00 美元
添加银行账户以使用即时转账。
信用卡 - 使用信用卡付款。如果您使用信用卡，则授权 PayPal 扣除上述金额。
如果您现在不想付款，请关闭此浏览器窗口。
[支付] [取消]

## 图 11-20





![](img/48bd489c833bd759ce4dd6ba5f9656fe_481_0.png)

FIGURE 11-21

## 取消订阅

上一节介绍了 PayPal 的 Auto Return 和 Payment Data Transfer 两项功能。这些功能允许你通过返回页面上的查询字符串收集支付详细信息。然后你可以轻松利用这些信息创建新的账户订阅。但如果你的用户决定他们根本不想再为使用本网站付费，该怎么办？

PayPal 确实提供订阅取消通知；但是，这些通知无法通过 Auto Return 和 Payment Data Transfer 获得。相反，你必须使用另一种名为 Instant Payment Notification（简称 IPN）的 PayPal 机制。虽然我不会在此处介绍 IPN，但你可以访问 PayPal 开发者网站，了解其工作原理以及如何创建利用它的实现。简而言之，这涉及创建另一个 ASP.NET 页面，PayPal 可以随时调用该页面来传递支付详细信息或取消通知。该代码与 SignupComplete 页面中的代码非常相似，你仍然需要向 PayPal 发送验证字符串以检查请求的有效性。如果你要处理 FitnessTrackerPlus 的取消操作，则需监听这些取消消息，并在用户取消会员资格时简单地将用户账户设为非活动状态。

## 摘要

本章为你提供了几种潜在的创收方案，不仅适用于 FitnessTrackerPlus，也希望能适用于你自己的 Silverlight 应用程序。你已经看到，利用 Google AdSense 等按点击付费的广告解决方案可以快速、轻松地产生收入是多么容易。或者，你已经了解如何与 PayPal 集成，以向用户收取经常性的月度订阅费。在你自己的应用程序中，你很可能会决定这两种系统的混合体是最佳选择。你可能会提供一个由按点击付费广告支持的免费网站版本，以及一个包含额外功能和增强功能的高级版本，后者要求用户支付月度高级会员费。无论如何，我认为你会发现，仅仅因为你正在开发 Silverlight 应用程序，并不意味着将 Google AdSense 或 PayPal 订阅集成到你的解决方案中就非常困难。

到本书此时为止，你已经拥有一个功能完善的健身追踪应用程序、一个帮助用户分享进度的公共日记功能、与 MySpace 的社交网络集成，以及使用 Google AdSense 和 PayPal 经常性订阅的几种潜在创收方案。剩下的就是一些清理工作和寻找托管位置。最后一章将重点介绍在现实世界中整理应用程序、选择托管提供商以及将完成的应用程序部署到网络上。

## 让我们上线

### 完成并部署 FitnessTrackerPlus

在本章中，你将看到，尽管应用程序已完全开发，但在向世界宣布 FitnessTrackerPlus 可用并准备就绪之前，仍有工作要做。本章首先通过向补充页面添加内容来完成应用程序。接下来，你将了解在实际部署网站之前创建服务条款和隐私政策页面的重要性。最后，我将详细介绍如何将网站构建并部署到流行的共享托管提供商 Discount ASP.NET。走到这一步是一段漫长的旅程，虽然直接上传网站并开始注册用户很诱人，但你真的需要退后一小步，解决所有未竟之事，并在向世界开放网站之前消除任何潜在的法律问题。

### 问题

你已经完成了网站的所有必需功能。你拥有可用的食物、锻炼和测量日志页面。你有一个公共日记功能，允许用户与他人分享他们的成功。你已成功与流行的社交网站 MySpace 集成，并且甚至想出了一个相当不错的方案，以便在网站流行后产生收入。还有什么可能会阻碍 FitnessTrackerPlus 的公开发布呢？首先，你仍然有一堆空白的补充页面。在项目启动之初，你为联系、服务条款、隐私政策和关于页面等创建了一些基本的占位符控件。现在是时候真正查看一下向这些页面添加内容和功能，以便网站看起来精美、专业，最重要的是，已完成。

在理想世界中，人们会注册 FitnessTrackerPlus 账户并使用网站而永远不会遇到问题。在现实世界中，这根本不会发生，你需要提供一种方式让用户向你发送反馈。每个主要网站都有一个联系页面，使用户能够快速将任何问题或疑虑发送给网站管理员，而在这个例子中，管理员就是你。在开始任何部署之前，一个可用的联系页面将是网站的一项主要要求。

作为开发人员，你需要解决的另一个常被忽视的问题，不幸的是，从来都不令人兴奋——合法性。在 Web 的早期，开发人员推出网站供他人使用而无需担心任何法律后果是很常见的。当时不必担心因为网站无法正常运行或有人对留言板上的评论感到不满而被起诉。然而，现在你根本不可能在没有服务条款协议和隐私政策的最低限度保护的情况下发布网站。作为开发人员，这很容易被忽略，因为没有实际的编码工作，而涉及的法律写作通常超出了我们的专业范围。因为你将为网站的高级功能收取真金白银，因此拥有定义用户为其花费的钱可以期望什么的服务条款至关重要。尽管你不会在数据库中存储任何关于用户的敏感信息，但仍有必要制定一份隐私政策，让用户确切地了解正在收集哪些信息以及如何使用这些信息来增强他们与网站的体验。同样，网站合法性的最大问题之一是，你很可能并非兼职律师，因此你可能无法随便写点什么就指望受到保护。

在解决了所有这些悬而未决的问题后，你仍然需要弄清楚如何部署所有应用程序组件并使其对公众可用。对于大多数新网站，使用共享托管提供商已经足够。正如我在第 2 章中所说，一旦你拥有数百万用户并发现自己需要完全控制各种服务器设置，那么你就需要考虑专用托管解决方案，但目前共享托管提供商已经足够。选择托管提供商后，你需要执行所有必要步骤来上传和配置 Silverlight 应用程序，以及包含主 FitnessTrackerPlus 主页和已创建的 WCF RIA Services 的 ASP.NET 应用程序。如你所见，还有大量工作要做，所以让我们开始吧。

### 设计

在本节中，你将了解完成网站所有补充页面所需的步骤。这涉及创建可用的联系页面、服务条款、隐私政策和关于页面。完成这些步骤后，你可以继续为网站选择共享托管提供商。

#### 补充页面

当你最初开始开发 FitnessTrackerPlus 时，你创建了几个占位符 Page 控件，打算稍后进行设计和实现。这些包括关于、联系、服务条款和隐私政策页面。在部署 FitnessTrackerPlus 之前，你必须确保用户可以通过联系页面向你发送反馈，并且其他页面已填充必要的内容。

#### 关于 FitnessTrackerPlus

现在大多数网站都有某种关于页面，介绍网站的起源，包括网站所有者和创始人的一些基本传记信息。尽管主页面有一个



关于主要功能的几个要点，大多数访问者会想了解更多有关网站的信息，例如：

- 谁在运营它？
- 它是为什么而开发的？
- 网站背后的公司是什么？

由于这只是一个示例网站，你实际上没有太多公司历史可谈。不过，你可以为该页面的访问者提供一个明确的使命声明，让他们感觉你真正关心这个网站，并关心帮助网站用户实现他们的健身目标。FitnessTrackerPlus 的一个良好使命声明可能如下：

> > FitnessTrackerPlus 致力于提供 Web 上最强大的健身追踪功能。我们的目标是提供快速、简便的食物、锻炼和测量数据追踪，并使你能够轻松与他人分享你的成功。

随着网站人气的增长，此页面很可能会开始包含客户推荐以及 FitnessTrackerPlus 的历史等内容。你甚至可以看看其他网站如何使用此页面来获取一些想法。例如，许多网站使用此页面提供一个博客，告诉访问者和用户网站上有什么新动态，以及未来可能正在开发哪些功能。无论你最终为该页面决定什么，都应该将其视为任何面向公众的网站的重要组成部分。

## 联系我们

当你向全世界开放网站时，可能会发生很多事情——有些是积极的，有些是消极的。如果你的网站运行良好，用户体验到快速的响应时间，那么很可能你不会收到用户的任何消息。但是，如果网站响应变慢，或者用户开始看到神秘的错误消息而不是正常的页面内容，你可以肯定地期望几乎所有用户都会与你联系。要成功培养庞大的用户社区需要大量的辛勤工作和时间，你不想因为网站的技术问题而失去任何用户。你永远不希望 Web 应用程序出问题，但有时它们确实会出问题。

作为网站所有者，听到用户的负面反馈从来都不容易。毕竟，你为网站倾注了大量心血和汗水，可能希望它是完美的。事实是，负面用户其实是你最好的朋友。如果网站出了什么问题，让某个用户感到恼火，以至于她从繁忙的日程中抽出时间告诉你这个问题，那么很可能还有其他人遇到了完全相同的问题，只是没有告诉你。除非你有 24/7 的支持人员，或者你非常喜欢使用自己的网站，否则你无法知道什么时候出了问题，除非用户直接向你（网站管理员）投诉。

目前，用户没有真正的方式向你提供任何类型的反馈——无论是正面的还是负面的——这一点需要改变。当你最初开始创建网站时，你为联系页面添加了一个占位符，现在你需要为该页面细化一些要求，以便用户可以向你发送反馈。第一个也是最重要的要求是需要一个 TextBox 控件，用户可以在其中输入消息。随着网站越来越受欢迎，并且你能够招募支持人员时，你甚至可能希望根据适当的主题过滤消息。实现此目的的一种方法是在页面上添加一个 ComboBox 控件，并包含以下主题列表：

- 技术问题
- 滥用/投诉
- 一般反馈
- 销售和市场

在为用户提供联系方式时，还需要考虑的一点是区分真实用户和自动表单提交机器人的能力。多年来，已经开发出几种不同的方法来解决这个问题。也许最流行的解决方案，也是你在访问网站时无疑遇到过的，就是使用 CAPTCHA 图像。CAPTCHA 解决方案涉及在页面上动态创建图像，通常是一组数字或常用短语，并强制真实用户在提交消息前将数字或短语输入到 TextBox 控件中。然后服务器代码会将用户输入的短语与生成的短语进行比较，如果匹配，则消息将发送到相应位置。如果不匹配，则页面上会显示一条错误消息，告诉用户（或者在这种情况下，很可能是自动机器人）短语不匹配，用户需要重试。自动机器人很难绕过这样的系统，这可以大大减少到达你（管理员）处的垃圾邮件数量。CAPTCHA 并非万无一失。但是，它确实提供了一个不错的解决方案来减少垃圾邮件，同时仍然为真实用户提供一种关于问题或疑虑联系你的方式。因为这似乎是减少从网站发送的垃圾邮件数量的一种充分方式，你还应该为 FitnessTrackerPlus 联系页面包含一个基于 Silverlight 的 CAPTCHA 系统实现。

## 密码重置

用户最初注册网站后，很可能会每天访问网站，至少输入他们的食物和锻炼情况。但是，用户在某个时候决定暂停饮食和锻炼计划一段时间也是完全可能的。当他决定回到网站时，他很可能已经忘记了密码信息。FitnessTrackerPlus 需要提供一些重置遗忘密码的简便方法。在网站上提供这种功能有几种方法。许多网站允许你在成功回答安全问题后，只需通过电子邮件将密码信息发送给你，从而找回丢失或遗忘的密码。但是，这对 FitnessTrackerPlus 不行，因为密码不是使用双向加密系统存储在数据库中的。还记得在第三章关于用户注册的讨论中，决定为密码使用单向 SHA-1 哈希值。这意味着你无法实际恢复原始密码值。替代方案（也是你将为 FitnessTrackerPlus 采用的方案）是自动生成一个由随机字符组成的新密码，并在用户成功回答安全问题后将其发送到用户的主要电子邮件帐户。

为了提供此功能，你需要对主 FitnessTrackerPlus 主页进行小幅修改，还需要向项目添加一个额外页面，向用户显示她的安全问题。所需的第一个修改是在现有登录控件中添加一个文本为“忘记密码”的 HyperlinkButton 控件。单击此链接后，用户将被带到一个新页面，该页面要求输入注册时提交的电子邮件地址。用户输入有效的电子邮件地址后，注册时创建的安全问题将显示，用户必须成功回答该问题才能继续。如果用户能够回答问题，将显示一条消息，告知用户已生成新密码并正在发送到用户提供的电子邮件地址。用户输入此新密码后，他可以登录网站，并在帐户设置页面将其更改为更容易记住的密码。

## 隐私政策

我已经在第 3 章中讨论过，不收集比用户使用网站所需的最少个人信息更多的信息，对于赢得用户信任有多么重要。通过使用网站功能，用户同意服务条款协议和隐私政策。隐私政策需要概述你如何使用从用户处收集的信息。同样重要的是，要告知用户你在访问网站时会收集其 IP 地址，并且该 IP 地址可能被用来定位访问网站的源计算机。

除非你碰巧在学习编程的同时幸运地完成了法学院学业，否则在制定有用的隐私政策时，使用现有资源通常是个好主意。今天互联网上有数百万此类政策，与其自己尝试，不如聘请专业人士，或从 http://www.allbusiness.com 或 http://www.freeprivacypolicy.com 等法律网站下载隐私政策。这些网站为你提供一个模板，你可以轻松自定义以反映你自己的网站。对于你打算将其转变为盈利业务的任何网站，最好咨询律师，以确保隐私政策中法律要求的所有内容都包含在你自己的政策中，并且措辞正确。

## 服务条款

既然你已经以隐私政策的形式向用户概述了他们的信息将如何被收集和存储，你就需要让用户了解你网站的规则。没有隐私政策和服务条款文件，任何网站都是不完整的。没有服务条款协议的保护，你根本无法发布网站。

你的网站将包含社交网络功能，你应该为这些功能定义规则，因为不能指望你每天 24 小时、每周 7 天监管你的网站。因此，至少，服务条款协议应概述用户登录网站时被视为可接受的行为。务必让用户知道违反条款可能导致其帐户被注销。服务条款中还有许多其他适用于所有网站的标准法律领域，前一节提到的模板网站为制定你自己的文档提供了一个很好的起点。同样，与隐私政策一样，聘请律师审查你的服务条款以获得对网站的最大法律保护，是无可替代的。





## 共享托管提供商

当你完成实现补充页面所需的所有必要工作后，你终于可以将网站部署到 Web 上并开始注册新用户了。在为 FitnessTrackerPlus 寻找潜在的托管提供商时，你无疑会发现许多可行的选择。然而，你应该记住，无论你选择哪个，它都必须满足你的网站要求。在这种情况下，你需要一个支持 ASP.NET、Silverlight 4、WCF RIA Services 以及当然 SQL Server 2008 的托管提供商。我想不必提到，托管提供商还需要运行最近版本的 IIS。

虽然有许多可能的托管提供商选择，但至少就我个人经验而言，脱颖而出的是 Discount ASP.NET。我已经使用 Discount ASP.NET 几年来托管我自己的 ASP.NET 和 Silverlight 解决方案，一直有着积极的体验。对于 FitnessTrackerPlus，使用 Discount ASP.NET 的决定是一个容易的决定，这不仅因为我个人使用它的经验，还因为 Discount ASP.NET 一直有在其服务器上支持最新、最先进的 .NET 技术的习惯。你并不总能找到愿意在其共享服务器上安装 beta 技术的托管提供商，但大多数时候，只要有至少一个 Go-Live 许可证可用，你就可以在 Discount ASP.NET 上运行几乎任何新的基于 Microsoft 的技术。除了个人经验，Discount ASP.NET 是目前支持所有 FitnessTrackerPlus 要求（例如 Silverlight 4、SQL 2008 和 WCF RIA Services）的少数托管提供商之一。我理解，在许多情况下，这些要求并不涉及在服务器上执行特定安装，但一些托管提供商实际上会阻止你使用这些技术，直到绝对最终版本可用。

如你所见，Discount ASP.NET 提供了许多工具，这些工具不仅在部署 FitnessTrackerPlus 应用程序时很有用，在执行任何持续的网站维护时也很有用。它也是为数不多提供完整开发者 API 的托管提供商之一。该 API 提供对主控制面板页面中可用的许多工具、设置和实用程序的编程访问。

## SOLUTION

本节介绍联系页面的实现。完成此部分后，你将看到如何实现一个简单的密码重置系统，以帮助那些可能忘记在初始注册过程中创建的密码的用户。最后，你将逐步了解如何构建应用程序的发布版本并将其部署到 Microsoft 认证的共享托管提供商，使其在 Web 上对所有人可用。

## 创建联系页面

创建联系页面的第一步是实现一个用户界面，该界面包含一个带有联系原因列表的 ComboBox、一个用于保存留言人姓名的 TextBox、另一个用于保存消息的 TextBox，最后是一个 CAPTCHA 图像和 TextBox 控件，用于减少生成的自动垃圾条目数量。在清单 12-1 中，名为 Captcha 的 Image 控件充当动态生成的 CAPTCHA 图像的占位符。

## LISTING 12-1: Contact.xaml

```
<navigation:Page x:Class="FitnessTrackerPlus.Views.Contact"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    xmlns:lns="clr-namespace:System.Windows.Controls;assembly=System.Windows.Controls.Navigation"
    Title="FitnessTrackerPlus - Contact">
    <navigation:Page.Resources>
        <Style x:Key="BorderStyle" TargetType="Border">
            <Setter Property="BorderBrush" Value="#FF000000" />
            <Setter Property="BorderThickness" Value="3" />
            <Setter Property="Width" Value="600" />
        </Style>
        <Style x:Key="MainStackPanelStyle" TargetType="StackPanel">
            <Setter Property="HorizontalAlignment" Value="Center" />
        </Style>
        <Style x:Key="ReasonStackPanelStyle" TargetType="StackPanel">
            <Setter Property="Orientation" Value="Horizontal" />
        </Style>
        <Style x:Key="ReasonStyle" TargetType="ComboBox">
            <Setter Property="Margin" Value="10,0,0,0" />
        </Style>
        <Style x:Key="MessageStackPanelStyle" TargetType="StackPanel">
            <Setter Property="Orientation" Value="Horizontal" />
            <Setter Property="Margin" Value="0,20,0,0" />
        </Style>
        <Style x:Key="NameTextBoxStyle" TargetType="TextBox">
            <Setter Property="Width" Value="200" />
            <Setter Property="Height" Value="25" />
            <Setter Property="Margin" Value="10,0,0,0" />
        </Style>
        <Style x:Key="MessageTextBoxStyle" TargetType="TextBox">
            <Setter Property="AcceptsReturn" Value="True" />
            <Setter Property="Width" Value="400" />
            <Setter Property="Height" Value="200" />
            <Setter Property="Margin" Value="10,0,0,0" />
        </Style>
        <Style x:Key="SubmissionTextStyle" TargetType="TextBlock">
            <Setter Property="Margin" Value="0,20,0,0" />
        </Style>
        <Style x:Key="SubmissionStackPanelStyle" TargetType="StackPanel">
            <Setter Property="Orientation" Value="Horizontal" />
            <Setter Property="HorizontalAlignment" Value="Center" />
            <Setter Property="Margin" Value="0,10,0,0" />
        </Style>
        <Style x:Key="CaptchaTextBoxStyle" TargetType="TextBox">
            <Setter Property="Margin" Value="10,0,0,0" />
            <Setter Property="Width" Value="100" />
            <Setter Property="Height" Value="25" />
            <Setter Property="HorizontalContentAlignment" Value="Center" />
        </Style>
        <Style x:Key="SubmitButtonStyle" TargetType="Button">
            <Setter Property="HorizontalAlignment" Value="Center" />
            <Setter Property="Margin" Value="0,10,0,20" />
            <Setter Property="Content" Value="Submit Message" />
        </Style>
    </navigation:Page.Resources>
    <Border Style="{StaticResource BorderStyle}">
    <StackPanel Style="{StaticResource MainStackPanelStyle}">
    <StackPanel Style="{StaticResource ReasonStackPanelStyle}">
    <TextBlock Text="Please select the reason for contacting us" />
    <ComboBox x:Name="ReasonComboBox" Style="{StaticResource ReasonStyle}">
    <ComboBox.Items>
    <ComboBoxItem Content="General Feedback" />
    <ComboBoxItem Content="Technical Problems" Tag="1" />
    <ComboBoxItem Content="Abuse/Complaints" Tag="2" />
    <ComboBoxItem Content="Sales and Marketing" Tag="3" />
    </ComboBox.Items>
    </ComboBox>
    </StackPanel>
    <StackPanel Style="{StaticResource MessageStackPanelStyle}">
    <TextBlock Text="Name:" />
    <TextBox x:Name="Name" Style="{StaticResource NameTextBoxStyle}" />
    <StackPanel Style="{StaticResource MessageStackPanelStyle}">
    <TextBlock Text="Message:" />
    <TextBox x:Name="Message" Style="{StaticResource MessageTextBoxStyle}" />
    </StackPanel>
    <StackPanel>
    <TextBlock Text="To prevent automated submissions please enter the text displayed in the image below" Style="{StaticResource SubmissionTextStyle}" />
    <StackPanel x:Name="Captcha" Style="{StaticResource SubmissionStackPanelStyle}">
    <TextBox x:Name="CaptchaText" Style="{StaticResource CaptchaTextBoxStyle}" />
    </StackPanel>
    <Button x:Name="SubmitMessage" Style="{StaticResource SubmitButtonStyle}" />
    </StackPanel>
    </Border>
    </navigation:Page>
```

由于你最终希望这个联系页面能为访问者提供发送反馈的方式，你需要一种机制将电子邮件发送到管理员帐户。后来，随着网站的发展，你可能会发现消息应根据从 ComboBox 控件中选择的原因路由到不同的邮箱。目前，让我们假设所有消息都发送到管理员电子邮件帐户。如你所料，你不能直接从 Silverlight 发送电子邮件，但你可以将该功能添加到你创建的某个 WCF RIA 服务中，并从 Silverlight 客户端使用该方法。但是，你可以发送电子邮件



从 Web 服务轻松接收消息，因此添加新方法的最佳位置可能是 UserInformationService 类。新方法不向客户端返回任何内容，也不使用任何 LINQ to SQL 实体，因此应使用 [Invoke] 特性标记，以便由 WCF RIA Services 框架公开。以下代码片段展示了一个 SendEmail 方法，它使用 ASP.NET SmtpClient 类实际发送消息。

![](img/48bd489c833bd759ce4dd6ba5f9656fe_492_0.png)

```
[Invoke]
public void SendEmail(string subject, string text, string toaddress,
    string fromaddress)
{
    MailMessage message = new MailMessage();
    SmtpClient server = new SmtpClient("localhost");

    message.From = new MailAddress(fromaddress);
    message.Subject = subject;
    message.Body = text;
    message.IsBodyHtml = true;
    message.To.Add(new MailAddress(toaddress));

    server.Timeout = 10000;
    server.Send(message);
}
```

### 代码片段 UserInformationService.cs

在上述代码中，指定的邮件服务器设置为 localhost。当将此功能添加到您自己的应用程序时，需要将其修改为您有权访问的有效 SMTP 邮件服务器。在此情况下，对于 Discount ASP.NET 托管网站，localhost 正好是一个有效的 SMTP 邮件服务器，因此如果您最终为自己的应用程序使用此托管提供商，此代码可以直接移植。

一旦您有可以用来向管理员发送电子邮件的方法，就可以着手处理联系页面的代码隐藏了。为了防止自动提交，您希望显示一个 CAPTCHA 图像，并强制访问者输入显示的文本才能发送任何消息。因此，您需要创建一些随机文本，并将该文本转换为图像以供显示。执行此操作的最佳位置是在 OnNavigatedTo 事件处理程序中。在以下代码中，七个随机数字被转换为字符串并插入到 TextBlock 控件中。然后存储此动态创建的字符串，以便将其与用户在 TextBox 中输入的内容进行比较。接下来，使用 Silverlight 4 中现有的新 WriteableBitmap 类将 TextBlock 转换为图像。最后，将新创建的图像复制到占位符 Image 控件中，以便在页面加载时显示。

![](img/48bd489c833bd759ce4dd6ba5f9656fe_492_1.png)

```
private string captchaKey = "";

protected override void OnNavigatedTo(NavigationEventArgs e)
{
    TextBlock captchaText = new TextBlock();
    captchaText.FontSize = 22;
    captchaText.FontWeight = FontWeights.Bold;
    StringBuilder builder = new StringBuilder();
    Random random = new Random();

    // Generate random text
    for (int i = 0; i < 7; i++)
        builder.Append(random.Next().ToString()[0]);

    captchaText.Text = builder.ToString();

    // Store the random text for comparison later
    captchaKey = captchaText.Text;

    // Now draw the captcha image
    WriteableBitmap bitmap = new WriteableBitmap((int)captchaText.ActualWidth,
        (int)captchaText.ActualHeight);
    bitmap.Render(captchaText, null);
    bitmap.Invalidate();

    Captcha.Source = bitmap;
}
```

### 代码片段 Contact.xaml.cs

要使此页面正常工作，剩下的唯一事情就是为 SubmitMessage 按钮实现 Click 处理程序。在以下代码中，在页面的 Loaded 事件中创建了一个 Click 事件处理程序。在该处理程序中，将用户输入的文本与页面加载时创建的 CAPTCHA 文本进行比较，以确保它们匹配。如果用户输入的信息正确，将使用选中的原因、姓名和消息信息发送一条新的电子邮件。

```
public Contact()
{
    InitializeComponent();

    Loaded += (s, e) =>
    {
        SubmitMessage.Click += (se, ev) =>
        {
            // First make sure that the captcha text is correct
            if (CaptchaText.Text == captchaKey)
            {
                UserInformationContext context = new UserInformationContext();
                context.SendEmail(Reasons.SelectedItem as
                ListBoxItem).Content.ToString(),
                String.Format("Message From: {0}, Message Text: {1}",
                Name.Text, Message.Text), "admin@fitnesstrackerplus.com",
                "admin@fitnesstrackerplus.com");

                MessageBox.Show("Your message has been sent,
                you will receive a reply as soon as possible");
                // Clear the contact form
                Message.Text = "";
                Name.Text = "";
                CaptchaText.Text = "";
            }
            else
                MessageBox.Show("The text you have entered does not match
                the image being displayed");
        });
    };
}
```

### 代码片段 Contact.xaml.cs

我不会假装这是任何获奖的 CAPTCHA 解决方案，但它应该足以防止大多数自动提交。此解决方案的目的不仅是向您展示如何编写一个非常基本的数字版 CAPTCHA 解决方案，还要展示使用 Silverlight 4 中可用的新 `WriteableBitmap` 类来做到这一点是多么容易。如果您发现需要做一些更复杂的事情，Web 上有许多其他 CAPTCHA 实现。

完成所有这些后，您将拥有一个功能性的联系页面，如图 12-1 所示。无论好坏，FitnessTrackerPlus 的访问者现在将能够对网站留下反馈。

![](img/48bd489c833bd759ce4dd6ba5f9656fe_494_0.png)

### 图 12-1

## 启用密码重置

现在联系页面已准备就绪，FitnessTrackerPlus 待办事项列表上的最后一项之一是允许用户在忘记密码时重置密码。如前所述，虽然理想情况下用户会每天使用该网站，但有些人可能会休息较长时间，然后决定回来时完全忘记了他们的密码。在本章前面的“设计”部分中，您了解了为什么您实际上无法提供密码恢复；因为密码使用单向哈希算法存储，您必须为用户提供一个页面，使他们能够重置密码，并将密码发送到他们在注册过程中提供的电子邮件地址。

使此最后一项功能正常工作的第一步是修改 Login 控件，以便提供“重置密码”链接。单击此链接只需将用户重定向到一个新页面，在该页面上，他们必须输入在注册网站时提供的电子邮件地址。清单 12-2 显示了更新后的 Login 控件的 XAML 代码。请注意，所需的唯一项是向 Grid 添加了一个新的 HyperlinkButton 控件。

### 清单 12-2: Login.xaml

```
<UserControl x:Class="FitnessTrackerPlus_Controls.Login"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
    <UserControl.Resources>
    <Style x:Key="LoginBoxBorderStyle" TargetType="Border">
    <Setter Property="BorderThickness" Value="2" />
    </Style>
    <Style x:Key="LoginBoxGridStyle" TargetType="Grid">
    <Setter Property="VerticalAlignment" Value="Top" />
    </Style>
    <Style x:Key="LoginTextStyle" TargetType="TextBlock">
    <Setter Property="Width" Value="200" />
    <Setter Property="Margin" Value="10,0,0,0" />
    </Style>
    <Style x:Key="LoginTextBoxStyle" TargetType="TextBox">
    <Setter Property="Width" Value="200" />
    <Setter Property="Margin" Value="10,0,0,0" />
    </Style>
    <Style x:Key="LoginPasswordBoxStyle" TargetType="PasswordBox">
    <Setter Property="Width" Value="200" />
    <Setter Property="Margin" Value="10,0,0,0" />
    </Style>
    <Style x:Key="LoginErrorStyle" TargetType="TextBlock">
    <Setter Property="Foreground" Value="#FFFFFF00" />
    <Setter Property="Margin" Value="0,5,0,0" />
    <Setter Property="HorizontalAlignment" Value="Center" />
    </Style>
    <Style x:Key="LoginButtonStyle" TargetType="Button">
    <Setter Property="HorizontalAlignment" Value="Right" />
    <Setter Property="Margin" Value="0,10,0" />
    <Setter Property="Content" Value="Login" />
    </Style>
    <Style x:Key="ResetPasswordStyle" TargetType="HyperlinkButton">
    <Setter Property="Margin" Value="0,10,0,0" />
    <Setter Property="Content" Value="Reset Password" />
```



```xml
<Setter Property="NavigateUri" Value="ResetPassword" />
/>
</Style>
</UserControl.Resources>
<Border Style="{StaticResource LoginBorderStyle}">
<Grid Style="{StaticResource LoginBoxGridStyle}">
<Grid.ColumnDefinitions>
<ColumnDefinition />
<ColumnDefinition />
</Grid.ColumnDefinitions>
<Grid.RowDefinitions>
<RowDefinition />
<RowDefinition />
<RowDefinition />
<RowDefinition />
<RowDefinition />
</Grid.RowDefinitions>
<TextBlock Text="Email Address:" Grid.Row="0" Grid.Column="0"
Style="{StaticResource TextBoxNameStyle}" />
<TextBlock x:Name="EmailAddress" Grid.Row="0" Grid.Column="1"
Style="{StaticResource LoginTextBoxStyle}" />
<TextBlock Text="Password:" Grid.Row="1" Grid.Column="0"
Style="{StaticResource TextBoxNameStyle}" />
<PasswordBox x:Name="Password" Grid.Row="1" Grid.Column="1"
Style="{StaticResource LoginPasswordBoxStyle}" />
<HyperlinkButton Style="{StaticResource ResetPasswordStyle}"
Grid.Column="0" Grid.Row="2" />
<Button x:Name="LoginUser" Style="{StaticResource LoginButtonStyle}"
Grid.Column="1" Grid.Row="2" />
<TextBlock x:Name="LoginError" Style="{StaticResource LoginErrorStyle}"
Grid.Column="0" Grid.ColumnSpan="2" Grid.Row="3" />
</Grid>
</Border>
</UserControl>
```

修改 Login 控件后，还需要更新 App.xaml 文件中的 UriMapper 声明，以便导航能够正确工作。以下代码显示了更新后的 UriMapper 部分：

![](img/48bd489c833bd759ce4dd6ba5f9656fe_496_0.png)

```xml
<uri:UriMapper x:Key="UriMapper">
<uri:UriMapping Uri="Home" MappedUri="/Views/Home.xaml" />
<uri:UriMapping Uri="About" MappedUri="/Views/About.xaml" />
<uri:UriMapping Uri="Contact" MappedUri="/Views/Contact.xaml" />
<uri:UriMapping Uri="Privacy" MappedUri="/Views/Privacy.xaml" />
<uri:UriMapping Uri="Signup" MappedUri="/Views/Signup.xaml" />
<uri:UriMapping Uri="Terms" MappedUri="/Views/Terms.xaml" />
<uri:UriMapping Uri="ResetPassword" MappedUri="/Views/ResetPassword.xaml" />
<uri:UriMapping Uri="UserHome" MappedUri="/Views/UserHome.xaml" />
<uri:UriMapping Uri="Dashboard" MappedUri="/Views/Dashboard.xaml" />
<uri:UriMapping Uri="AccountSettings" MappedUri="/Views/AccountSettings.xaml" />
<uri:UriMapping Uri="FoodLog" MappedUri="/Views/Food/FoodLog.xaml" />
<uri:UriMapping Uri="ExerciseLog" MappedUri="/Views/Exercise/ExerciseLog.xaml" />
<uri:UriMapping Uri="MeasurementLog"
MappedUri="/Views/Measurement/MeasurementLog.xaml" />
<uri:UriMapping Uri="JournalSettings"
MappedUri="/Views/Journal/JournalSettings.xml" />
<uri:UriMapping Uri="Journals/{username}"
MappedUri="/Views/Journal/PublicJournal.xml?user={username}" />
</uri:UriMapper>
```

快速查看前面的代码应该能让你意识到，还需要在 Silverlight 项目的 Views 文件夹中添加一个名为 ResetPassword 的新 Page 控件。

这个新页面的用户界面有几个要求：

- 当用户到达此页面时，应要求其输入注册时使用的电子邮件地址。需要一个 TextBox 控件来保存此值。
- 用户输入此值后，单击 Submit 按钮，将检索所提供电子邮件地址的 UserInformation 对象。
- 假设电子邮件地址有效，系统会向用户显示安全问题以及一个用于保存安全答案的 TextBox 控件。
- 如果安全问题回答正确，将显示一个 MessageBox 控件，告知用户新密码已发送给他们。

### 清单 12-3: ResetPassword.xaml

```xml
<navigation:Page x:Class="FitnessTrackerPlus.Views.ResetPassword"
xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
xmlns:navigation="clr-namespace:System.Windows.Controls.Navigation;assembly=System.Windows.Controls.Navigation"
Title="FitnessTrackerPlus - Reset Password">
<navigation:Page.Resources>
<Style x:Key="BorderStyle" TargetType="Border">
<Setter Property="BorderBrush" Value="#FF000000" />
<Setter Property="BorderThickness" Value="3" />
<Setter Property="Width" Value="600" />
</Style>
<Style x:Key="MainStackPanelStyle" TargetType="StackPanel">
<Setter Property="HorizontalAlignment" Value="Center" />
</Style>
<Style x:Key="EmailStackPanelStyle" TargetType="StackPanel">
<Setter Property="Orientation" Value="Horizontal" />
<Setter Property="Margin" Value="0,10,0,0" />
</Style>
<Style x:Key="MessageStackPanelStyle" TargetType="StackPanel">
<Setter Property="Orientation" Value="Horizontal" />
<Setter Property="HorizontalAlignment" Value="Center" />
<Setter Property="Margin" Value="0,10,0,0" />
</Style>
<Style x:Key="SecurityStackPanelStyle" TargetType="StackPanel">
<Setter Property="HorizontalAlignment" Value="Center" />
<Setter Property="Margin" Value="0,10,0,0" />
<Setter Property="Visibility" Value="Collapsed" />
</Style>
<Style x:Key="SecurityAnswerStackPanelStyle"
TargetType="StackPanel">
<Setter Property="Orientation" Value="Horizontal" />
<Setter Property="HorizontalAlignment" Value="Center" />
<Setter Property="Margin" Value="0,10,0,0" />
</Style>
<Style x:Key="TextBoxStyle" TargetType="TextBox">
<Setter Property="Margin" Value="10,0,0,0" />
<Setter Property="Width" Value="200" />
<Setter Property="Height" Value="25" />
</Style>
<Style x:Key="SubmitButtonStyle" TargetType="Button">
<Setter Property="HorizontalAlignment" Value="Center" />
<Setter Property="Margin" Value="0,10,0,20" />
<Setter Property="Content" Value="Submit" />
</Style>
</navigation:Page.Resources>
<Border Style="{StaticResource BorderStyle}">
<StackPanel Style="{StaticResource MainStackPanelStyle}">
<StackPanel Style="{StaticResource EmailStackPanelStyle}">
<TextBlock Text="Please enter the email address you used when you registered:" />
<TextBox x:Name="Email" Style="{StaticResource TextBoxStyle}" />
</StackPanel>
<StackPanel x:Name="SecurityPanel" Style="{StaticResource SecurityStackPanelStyle}">
<TextBlock Text="please answer your security question:" />
<TextBlock x:Name="SecurityQuestion" />
<TextBox x:Name="SecurityAnswer" Style="{StaticResource TextBoxStyle}" />
</StackPanel>
<Button x:Name="Submit" Style="{StaticResource SubmitButtonStyle}" />
</Border>
</navigation:Page>
```

在深入页面的代码隐藏之前，首先需要对自定义 MembershipProvider 类进行修改。MembershipProvider 类包含一个名为 ResetPassword 的抽象方法，你需要对其进行重写。在以下代码中，ResetPassword 方法的实现首先检索与提供的电子邮件地址关联的用户的 UserInformation 对象。接下来，将用户提供的安全答案与数据库中存储的答案进行比较。如果两个答案匹配，则生成一个随机密码，并使用 SHA1 单向哈希算法进行加密。否则，该方法仅返回 null，指示用户未能正确回答安全问题。在将新密码存储在数据库中后，临时密码的未加密版本将返回给调用方，以便可以将其发送给用户。

```csharp
public override string ResetPassword(string username, string answer)
{
    try
    {
        // Ensure that the security answer is correct
        UserInformation currentUser = context.UserInformations.Where(e =>
            e.email_address == username &&
            e.security_answer ==
            FormsAuthentication.HashPasswordForStoringInConfigFile(answer,
            "SHA1")).SingleOrDefault();

        string tempPassword = CreateRandomPassword();

        if (currentUser != null)
        {
            currentUser.password =
            FormsAuthentication.HashPasswordForStoringInConfigFile(tempPassword,
            "SHA1");

            context.SubmitChanges();
            return tempPassword;
        }
    }
    catch (Exception)
    {
    }

    return null;
}

public string CreateRandomPassword()
{
    StringBuilder builder = new StringBuilder();
    Random random = new Random();
    char ch;
    for (int i = 0; i < 5; i++)
    {
        ch = Convert.ToChar(Convert.ToInt32(Math.Floor(26 *
        random.NextDouble() + 65)));
        builder.Append(ch);
        builder.Append(random.Next().ToString()[0]);
    }
    return builder.ToString();
}
```





现在，由于Silverlight客户端不会直接与MembershipProvider交互，你还需要在UserInformationService中添加一个额外的方法，该方法不仅充当ResetPassword方法的代理，还利用之前创建的SendEmail方法将新密码实际发送给用户，并向调用者返回true。如果用户未能正确回答安全问题，此方法不会发送电子邮件，而是向调用者返回false。以下代码显示了Silverlight客户端所需的ResetPassword代理方法。

```
[Invoke]
public bool ResetPassword(string email, string answer)
{
    string tempPassword = provider.ResetPassword(email, answer);

    if (!String.IsNullOrEmpty(tempPassword))
    {
        SendEmail("FitnessTrackerPlus Important Information",
            String.Format("Here is your new temporary password: {0}", tempPassword),
            email, "admin@fitnesstrackerplus.com");

        return true;
    }

    return false;
}
```

代码片段 UserInformationService.cs

此时，你已拥有可根据提供的电子邮件检索UserInformation实例的服务方法，并且还可以在用户正确回答安全问题的前提下为其重置密码。现在你只需实现代码隐藏逻辑，这实际上仅涉及实现提交按钮的Click事件。在以下代码中，Click事件的行为取决于当前哪个StackPanel可见。例如，如果当前可见的是收集电子邮件地址的StackPanel，则使用UserInformationService来收集包含用户安全问题的UserInformation对象。否则，如果当前显示的是包含安全问题的StackPanel，则将调用ResetPassword方法，并且假设用户提供了安全问题的正确答案，新的临时密码将发送到提供的电子邮件地址。

```
private void Submit_Click(object sender, RoutedEventArgs e)
{
    UserInformationContext context = new UserInformationContext();

    if (EmailPanel.Visibility == Visibility.Visible)
    {
        if (!String.IsNullOrEmpty(Email.Text))
        {
            context.Load<UserInformation>(context.GetUserQuery(Email.Text),
                (Completed) =>
                {
                    if (!Completed.HasError)
                    {
                        UserInformation user = Completed.Entities.FirstOrDefault();
                        if (user == null)
                            MessageBox.Show("No user was found with the supplied email address");
                        else
                        {
                            SecurityQuestion.Text = user.security_question;
                            SecurityPanel.Visibility = Visibility.Visible;
                            EmailPanel.Visibility = Visibility.Collapsed;
                        }
                    }
                    else
                        MessageBox.Show("No user was found with the supplied email address");
                }, null);
        }
    }
    else if (SecurityPanel.Visibility == Visibility.Visible)
    {
        context.ResetPassword(Email.Text, SecurityAnswer.Text,
            (Completed) =>
            {
                if (!Completed.HasError)
                {
                    if (Completed.Value)
                        MessageBox.Show("A new temporary password has been sent to your email address");
                    else
                        MessageBox.Show("You have provided an incorrect answer to your security question");
                }
            }, null);
    }
}
```

代码片段 ResetPassword.xaml.cs

## Discount ASP.NET

在“设计”部分，决定将FitnessTrackerPlus部署到共享托管提供商。该托管提供商是Discount ASP.NET，因为它为.NET、Silverlight 4、WCF RIA Services等提供了出色的支持。除了这种支持外，Discount ASP.NET还提供许多实用工具，使你的Silverlight应用程序和SQL Server数据库的管理和部署变得轻而易举。你可以通过在Discount ASP.NET上创建和配置帐户来开始，具体步骤如下：

- 1. 在Discount ASP.NET上创建新帐户时，请务必将基本SQL Server 2008加载项功能添加到你的帐户中，以便可以使用FitnessTrackerPlus数据库。
- 2. 登录网站。你将看到一个仪表板页面，该页面可让你访问帐户信息、账单管理、电子邮件帐户、各种Web服务器工具和实用程序、数据库管理等。图12-2显示了FitnessTrackerPlus的控制面板页面。

![](img/48bd489c833bd759ce4dd6ba5f9656fe_502_0.png)

图 12-2

- 3. 单击“帐户信息/编辑”链接，并记下FTP信息部分。当你准备实际部署FitnessTrackerPlus应用程序文件时，将需要这些详细信息。
- 4. 对于FitnessTrackerPlus，你将通过FTP部署所有内容，因此请获取一个优秀的FTP客户端程序（例如Filezilla，强烈推荐）的副本。
- 5. 获取FTP信息后，是时候熟悉一个实用工具了，每当你想要更改IIS配置时都会用到它。单击“工具和实用程序”➝“IIS工具”。这将加载图12-3所示的页面。如你所见，从此处你可以访问许多重要的IIS设置。

![](img/48bd489c833bd759ce4dd6ba5f9656fe_503_0.png)

图 12-3

- 6. 虽然你使用的是共享托管提供商，但你的Web应用程序仍然有一些可用的配置选项。你需要确保将FitnessTrackerPlus.aspx页面启用为默认文档。当访问者在Web浏览器中输入http://www.fitnesstrackerplus.com时，你希望确保显示包含Silverlight应用程序的主页面。图12-4显示此项已在“默认文档”选项卡下添加。
- 7. 确保在图12-5所示的“目录浏览”选项卡下已禁用目录浏览。你不希望访问者查看应用程序目录的全部内容，因为这可能会危及网站的安全性。

![](img/48bd489c833bd759ce4dd6ba5f9656fe_504_0.png)

图 12-4

![](img/48bd489c833bd759ce4dd6ba5f9656fe_504_1.png)

图 12-5

- 8. 在实际上传任何文件之前，先关闭你的网站实例。在“启动/停止Web”选项卡下，在执行网站维护时，你可以随时停止和启动网站实例。当实例停止时，访问者将看到“网页不可用”页面。图12-6显示FitnessTrackerPlus的实例已关闭并准备好进行维护，而图12-7显示了访问者在你部署网站文件时将看到的“网站不可用”页面。

![](img/48bd489c833bd759ce4dd6ba5f9656fe_505_0.png)

图 12-6

![](img/48bd489c833bd759ce4dd6ba5f9656fe_505_1.png)

图 12-7

此时，你已准备好构建FitnessTrackerPlus并将必要文件部署到Discount ASP.NET。为此，请执行以下步骤：

- 1. 确保你正在构建应用程序的Release版本，因此在Visual Studio中查找工具栏中的活动配置，并将其从Debug更改为Release。
- 2. 右键单击ASP.NET项目并选择“重新生成”。
- 3. 生成完成后，启动你的FTP客户端，并使用在“帐户信息”页面上提供的凭据登录到相应的Discount ASP.NET FTP服务器。你可能会发现根目录下已经创建了一些文件夹。
- 4. 对于FitnessTrackerPlus，不需要这些文件夹，因此可以安全地删除它们。
- 5. 上传FitnessTrackerPlus文件。
- 6. 导航到ASP.NET项目文件夹下生成的Release文件夹。从此文件夹中，你需要上传目录中的所有文件/文件夹，但obj目录除外（如果存在）。
- 7. FTP传输完成后，你可以返回Discount ASP.NET控制面板页面并重新打开IIS网站实例。如果一切都已正确完成，导航到网站应该会显示主FitnessTrackerPlus.aspx页面。

在宣布FitnessTrackerPlus向全世界开放之前，还有一个关键步骤需要遵循，即设置SQL Server数据库。

目前，数据库位于名为FitnessTrackerPlus.mdf的文件中。该文件已上传到App_Data目录。当前连接字符串的设置方式允许你的本地SQL Server Express 2008实例附加该文件并运行。这对于你的部署解决方案不起作用。与其在连接字符串中附加MDF文件，不如使用作为Discount ASP.NET帐户一部分提供给你的SQL Server实例。请执行以下步骤：

- 1. 你可以在控制面板页面的“数据库管理”链接下找到SQL Server帐户信息以及其他几个出色的数据库工具。因为你已将SQL Server 2008加载项添加到帐户中，因此可以单击“MS SQL 2008”链接来查找数据库连接信息。页面加载后，你将看到几个选项卡；主显示应向你显示SQL Server名称、数据库名称、数据库空间、数据库登录名、SQL使用量表，甚至适用于web.config文件的相应连接字符串。
- 2. 复制此连接字符串，并使用你的Discount ASP.NET帐户中的连接字符串替换web.config文件中的以下连接字符串行：

```xml
<connectionStrings>
    <add name="FitnessTrackerPlusConnectionString"
         connectionString="Data Source=.\SQLEXPRESS;AttachDbFilename=|DataDirectory|\FitnessTrackerPlus.mdf;Integrated Security=True;User Instance=True"
         ProviderName="System.Data.SqlClient" />
</connectionStrings>
```

![](img/48bd489c833bd759ce4dd6ba5f9656fe_506_0.png)





- 3. 进行此更改后，不要忘记重新生成并将新版本的 web.config 文件上传到 FTP 站点。

- 4. 使用正确的连接字符串信息更新 web.config 文件后，将 FitnessTrackerPlus.mdf 文件附加到 Discount ASP.NET SQL Server 实例。得益于 Discount ASP.NET 提供的数据库管理工具，此任务变得非常简单。在包含连接屏幕信息的同一页面上，您会找到一个名为 SQL Tool Suite 的选项卡，如果您导航到此选项卡，您将看到一整套 SQL Server 数据库工具。图 12-8 和 12-9 显示了完整的工具列表，包括备份实用程序、数据库还原工具、附加数据文件和缩小数据库工具。

- 5. 您将使用附加数据文件工具来使 FitnessTrackerPlus 数据库正常工作。单击“浏览 Web 服务器查找 MDF”按钮，导航到存放 FitnessTrackerPlus.mdf 文件的 App_Data 文件夹。选择文件，然后单击“附加 MDF 文件”按钮。操作完成后，数据库将可用，您的 FitnessTrackerPlus 应用程序部署即告完成。

![](img/48bd489c833bd759ce4dd6ba5f9656fe_507_0.png)

![](img/48bd489c833bd759ce4dd6ba5f9656fe_508_0.png)

图 12-9

让数据库正常工作就这么多。在维护网站的过程中，您会发现 Discount ASP.NET 提供的许多其他数据库工具非常宝贵，尤其是 SQL Backup 实用程序。

好了，就这样——FitnessTrackerPlus 已部署并可用。现在唯一缺少的就是用户，因此您接下来需要着手的工作是宣传，开始吸引新用户访问该网站。

## 摘要

就这样！FitnessTrackerPlus 已完成并部署。在本章中，您完成了补充页面的工作，实现了密码重置机制，创建了一个可用的联系页面，并为应用程序的部署选择了共享托管提供商。这是一段漫长的旅程，但我希望您在自己的应用程序中使用 Silverlight 4 和 WCF RIA Services 时会感到更加自如。与任何应用程序一样，总有改进的空间，FitnessTrackerPlus 也不例外。毫无疑问，在下一个版本中，应用程序的其他一些领域肯定可以得到改进——例如报告、离线可用性和本地化。FitnessTrackerPlus 版本 2 的开发无疑将充满激情，并充满新的挑战。

我希望您已充分认识到 Silverlight 技术在基于 Web 的应用程序中的优势，并将使用本书中展示的一些技术来进一步增强您自己的应用程序。谁知道呢？也许您的 Silverlight 应用程序会成为下一个 MySpace、Facebook 或 Twitter。

## 索引

### A

- 关于我文本，352, 354
- 关于页面，464–465
- 访问，78
- 手风琴控件，154
- 手风琴事件处理程序，164
- AccordionItem 控件，160
- AccordionSelectionChanged 事件处理程序，165
- 账户设置，143, 158, 172
  - 业务逻辑，157, 177–178
  - 数据访问，156, 175–177
  - 数据库，156, 175
  - 用户界面，156, 172–175
  - 代码隐藏，157, 179–180
- Activator 类，288, 307
- AddUsersToRoles 方法，128
- ADO.NET，数据服务，60–70
  - HTTP 动词与，64
- AdSense (Google)，424–426
- 广告
  - 显示，433–436
  - DIV 元素，433
- 基于广告的收入生成，424
- Google AdSense，424–426
- 按点击付费，424
- AJAX，导航与，142
- Ajax 控件工具包，349
  - 下载，355
- 对齐属性，320
- Amazon
  - 云计算，482
  - S3 存储服务，482
- 公告，站点公告，142
- Announcement 类，214
- AnnouncementService，189
- App_Data 目录，485
- 区域图，322
- ASMX Web 服务，53–56
- ASP.NET
  - 身份验证服务，95
  - Discount ASP.NET，468, 480–487
  - 成员服务，95, 471
  - 密码，96
  - 用户名，95
  - 配置文件服务，471
  - 用户名，95
  - 角色服务，95, 471
  - 用户名，95
- ATOM 源窗体，65
- 属性，RIA 服务验证
  - 属性，117
- 身份验证，WCF RIA 服务，95, 116
- 身份验证服务，88
- AuthenticationService，180, 352, 353, 396
- AuthenticationService 类，114
- 自动返回 (PayPal)，449–450
- 自动建议搜索框，196, 197
- AutoCompleteBox 控件
  - 运动日志，234
  - 食物日志，196, 200, 201, 203
  - 属性，204–205
- AutoComplete_Populating 事件处理程序，219
- AutoGenerateFields 属性，111
- 自动加载，250
- Azure，482

### B

- 后退功能，框架控件，91
- 负载平衡，482
- 横幅，91
- XAML 代码，复制，145
- 条形图，323
- baseAddressPrefixFilters，60
- BasedOn 属性，206
- BasedOn 样式，469
- BasicDayButtonStyle 类，206
- 绑定，元素到元素，30–32
- 绑定属性，321
- BitmapImage 对象，304
- Blend，326
- BMI (身体质量指数)，281
  - 为测量日志计算，307–311
- BodyMassIndexCalculator 控件，308
- BodyMassIndexCalculator 对象，288
  - 数据输入屏幕，289
- BodyMassIndexParms，309
- 书签页面，466–467
- 气泡图，324
- 业务逻辑，91–92
  - 账户设置，157, 177–178
  - 仪表板，138, 170
  - 运动日志，240
  - ExerciseService 类，257–260
  - 运动摘要，318, 335–336
  - 食物日志，199, 214–217
  - 食物摘要，316, 329–331
  - 主页视图，108
  - 登录控件，97–98, 136–137
  - 主页面，104
  - 测量日志，285–286, 295–300
  - 测量摘要，319, 340–343
  - MySpace 应用程序，396, 406–411
  - 导航菜单，155, 163
  - 公共健身日志，353, 356–357, 361–364, 373–375
  - 站点公告，156, 189
  - 主题，184
  - 用户主页，153–154, 167
  - 用户注册，114
  - 用户注册系统，95
- 业务逻辑层，52

### C

- C#/VB.NET 编程，支持，1
- CalculateComplete 事件，288
- 计算器控件，测量日志，287–289
  - BMI (身体质量指数)，307–311
  - 动态创建，288
- 日历，GlobalCalendar 控件，193
- 日历控件，197, 354
- 画布控件，211
- CAPTCHA，466
  - 图像，468
  - 显示，471–472
  - 实现，473
- Captcha 控件，468
- 有氧运动，233
- 级联 ComboBox 控件，236
- CellEditingTemplate 列，220, 273, 291
- 图表，Silverlight 工具包，322–324
- 类映射，LINQ to SQL，重命名，95
- 类
  - Activator，288, 307
  - Announcements，214
  - AuthenticationService，114
  - BasicDayButtonStyle，206
  - CustomFood，231
  - DailyExerciseSummary，335
  - DailyFoodSummary，329–330
  - 数据访问，LINQ to SQL，113–114
  - DataContext，63
  - DataService，62
  - DomainService，114, 199
  - Entity，373
  - ExerciseService，240, 257–260, 260
  - FoodLogGrid，218
  - FoodService，316
  - GetDailyMeasurementSummary，340
  - Globals，59–60
  - HtmlPage，382
  - InvalidLogDateStyle，206
  - LINQ to SQL，数据访问，95
  - MeasurementService，285, 341
  - MembershipProvider，115, 122
  - ProgressBarVisibilityConverter，301
  - PublicJournalSettings，373
  - SmtpClient，471
  - ThemeSelector，39
  - User，410–411
  - UserBase，95
  - UserInformationService，471
  - UserInformationValidation，178
  - Users，214
  - UserService，95
  - ValidLogDateStyle，206
- WebClient，303
- WriteableBitmap，471–472
- 单击处理程序，164
- 云计算，482
  - Azure，482
  - Google App Engine 平台，482
- CodePlex，源代码，468
- 列图，322
- ComboBox 控件
  - 级联，236
  - 运动日志，234
  - 测量日志，282
- CommentArea 控件，376
- comment_area DIV，378
- comment_editor DIV，378
- 评论区域，创建，368–369
- 评论系统，350
  - DIV 元素，369
  - 窗体，355
- 评论，349
  - 显示，355
  - 窗体，355
  - 加载，357
- 确认密码字段，175
- confirm_password 属性，175, 177
- 联系页面，463–466, 468–473
- ContentPlaceHolder 控件，144
- 上下文菜单，右键单击，224–227
- 控件，OpenFileDialog，302
- 控件工具包，467–469
  - 新控件，193
- 控件
  - Accordion，154
  - AccordionItem，160
  - AutoCompleteBox，196, 200, 201, 203
  - BodyMassIndexCalculator，308
  - Calendar，197, 354
  - Canvas，211
  - Captcha，468
  - ComboBox，282




## 控件（续）

- CommentArea, 376
- ContentPlaceHolder, 144
- 控件工具包, 468
- CustomFood, 228
- 数据控件, 24
- DataForm, 24, 26–27
- DataGrid, 24
- DataPager, 24, 28–30
- DataForm, 201, 467
- DataGrid, 197–198, 200, 201, 282
- DataPager, 467
- DockPanel, 366
- DomainDataSource, 233
- Editor, 355, 370–371
- ExerciseSummary, 314, 317, 336–337
- FoodSummary, 315
- Frame, 91, 145
- GlobalCalendar, 193, 197, 200, 201, 205, 280, 282
- Grid, 166, 317
- HyperlinkButton, 151, 160
- ListBox, 187
- MySpace Silverlight SDK, 389
- MySpacePersonRequest, 390
- NavigationMenu, 160, 163, 166, 358
- Page, 91, 139, 145, 366
- PasswordBox, 111, 172
- ProgressBar, 200, 201–202, 263–264, 301
- ResetPassword, 476
- ScrollViewer, 185, 376
- SiteAnnouncements, 155
- StackPanel, 166
- 摘要控件, 仪表板页面, 314
- TextBox, 121
- TimePicker, 273
- 用户界面, 24
- WebBrowser, 349, 355

- 计算卡路里用户故事, 195–196
- CreateComment 方法, 383
- CreatedFood 属性, 231
- CreateExerciseLogEntry 方法, 266
- CreateMeasurementLogEntry 方法, 300, 301
- CreateUser 方法, 115, 122, 124
- 信用卡处理, 内部, 427
- CRUD 方法, 自动生成, 114
- 食物日志中的自定义食物, 227–232
- CustomExercise, 267
- CustomFood 类, 231
- CustomFood 控件, 228
- CustomFoodCreated 事件, 230

## D

- DailyExerciseSummary 类, 335
- DailyExerciseSummary 对象, 317
- DailyFoodSummary 类, 329–330
- DailyMeasurementSummary 对象, 318, 339
- 仪表板, 158, 169, 314
  - 业务逻辑, 138, 170
  - 数据访问, 138, 170
  - 数据库, 138, 170
  - 设计, 471
  - 运动摘要
    - 业务逻辑, 318, 335–336
    - 数据访问, 317, 335
    - 数据库, 317, 335
    - 用户界面, 317, 333–335
    - 用户界面代码隐藏, 318, 336–338
  - 健身仪表板, 81
  - 健身摘要, 191
  - 食物摘要, 315, 320
    - 业务逻辑, 316, 329–331
    - 数据访问, 316, 328
    - 数据库, 316, 328
    - 用户界面, 315–316, 320–322, 326–328
    - 用户界面代码隐藏, 316, 331–333
  - 功能, 314
  - 实现, 471
  - 锁定, 90
  - 测量摘要
    - 业务逻辑, 319, 340–343
    - 数据访问, 318, 340
    - 数据库, 318, 340
    - 主页屏幕截图, 347
    - 打印支持, 345–346
    - 用户界面, 318, 338–340
    - 用户界面代码隐藏, 319, 343–347
  - MeasurementSummary 控件, 318
  - 打印支持, 319
  - 摘要控制器, 314
  - 用户主页, 143
  - 用户界面, 138, 169–170
    - 代码隐藏逻辑, 138–139, 170–171
    - 可视反馈, 472
- 数据访问, 91
  - 账户设置, 156, 175–177
  - 类, LINQ to SQL, 113–114
  - 仪表板, 138, 170
  - 运动日志, 240, 256–257
- 运动摘要, 317, 335
  - 食物日志, 199, 214
- 食物摘要, 316
- 食物摘要, 328
- 主页视图, 108
- 登录控件, 97, 136
- 主页面, 104
  - 测量日志, 285, 294
- 测量摘要, 318, 340
- MySpace 应用程序, 396, 405–406
- 导航菜单, 155, 163
- 公共健身日志, 353, 356, 361, 372–373
- 网站公告, 155–156, 189
- 主题, 184
- 用户主页, 153, 167
- 用户注册, 113–114
- 用户注册系统, 95
- 数据访问层, 41–42
- 数据控件, 24
- DataForm, 24, 26–27
- DataGrid, 24
- DataPager, 24, 28–30
- 数据录入, 193
- BodyMassIndexCalculator 对象, 289
- 食物日志页面, 194
- 接口, 193
- WCF RIA Services, 200
- 数据录入页面, 472
- 数据迁移, GUID 数据类型, 93
- 数据存储层, 76–77
- 数据库, 91
  - 账户设置, 156, 175
  - 自动建议条目, 197
  - 仪表板, 138, 170
  - 运动日志, 238–239, 255–256
- 运动摘要, 317, 335
  - 食物日志, 198–199, 214
- 食物摘要, 316
- 食物摘要, 328
- 主页视图, 108
- 登录控件, 97, 136
- 主页面, 104
  - 测量日志, 283–284, 293–294
- 测量摘要, 318, 340
- MySpace 应用程序, 395–396, 405
- 导航菜单, 155, 163
- 公共健身日志, 352–353, 355–356, 361, 372
- 网站公告, 155–156, 189
- 主题, 184
- 用户主页, 153, 167
- 用户注册, 112–113
- 用户注册系统, 92–93
- DataContext 类, 63
- DataForm 控件, 24, 26–27, 109, 201, 467
  - 元数据, 121
- DataFormTemplateField, 111
- DataGrid 控件, 24, 197–198, 200, 201
  - 数据展示与, 25–26
  - 增强, 220–223
  - 条目删除, 200
  - 运动类型, 244–248
  - ItemSource 属性, 241
  - 测量日志, 282
  - 多个, 241
- DataGridCheckBox 样式, 211
- DataGridTextBlockCentered 样式, 211
- DataPager 控件, 24, 28–30, 467
- DataService 类, 62
- DataServiceQuery, 68
- DeleteExerciseLogEntry 方法, 240
- DependentValuePath 属性, 325
- 部署 MySpace 应用程序, 416–420
- 设计
  - 负载均衡, 482
  - 逻辑 N 层, 470
  - 逻辑 N 层, 表示层, 483
  - 逻辑 N 层, 482–483
  - DataForm 控件, 26–27
  - DataGrid 控件, 25–26
  - DataPager 控件, 28–30
  - 即时, 480
  - 物理 N 层, 470
  - 物理 N 层设计, 481
  - 过早停止, 480
- 开发者 API, 468
- 目录浏览, 禁用, 482
- Discount ASP.NET, 468, 480–487
- DisplayName 属性, 413
- DIV 元素, 355
- 广告, 433
- comment_area, 378
- comment_editor, 378
- 隐藏/可见, 357
- paypal_area, 444
- DLL, 主题, 157
- DockPanel 容器结构, 242–243
- DockPanel 控件, 366
- DomainDataSource 控件, 233
- 运动日志, 248–254
- DomainException, 115
- DomainService 类, 114, 199, 215, 240
- DomainService 向导, 199, 285
- DropDownOpened 事件, 219
- 动态样式, 469
- 动态主题选择, 37–41

## E

- 就地编辑, 200
- Editor 控件, 355, 370–371
- 元素到元素绑定, 30–32
- email_address 属性, 120
- 实体访问权限, 63
- Entity 类, 373
- 实体类, Profile, 405–406
- 实体数据模型向导, 48
- Entity Framework, 47–52
  - 与 LINQ to SQL 的比较, 47
- 条目, 删除, 200, 289
- 错误, DomainException, 115
- 事件处理程序
  - Accordion, 164
  - AccordionSelectionChanged, 165
  - AutoComplete_Populating, 219
  - HyperlinkButton_Click, 151
  - NavigationMenuEventArgs, 168
  - OnNavigatedTo, 378
  - OpenWriteCompleted, 303
  - PrintPage, 346
  - SelectionChanged, 258, 286
- 事件
  - CalculateComplete, 288
  - CustomFoodCreated, 230
  - DropDownOpened, 219
  - FragmentNavigation, 151
  - LayoutUpdated, 223, 376
  - Loaded, 300, 378
  - MouseRightButtonDown, 226
  - MouseRightButtonUp, 226
  - Navigated, 106
  - Navigating, 151
  - OnNavigatedTo, 217–218
  - PreparingCellForEdit, 273
  - PropertyChanged, 413
  - SelectionChanged, 163, 241
  - SignupComplete, 106, 456
- 运动日志页面, 82
  - 活动网格, 247
  - AutoCompleteBox 控件, 234
  - 业务逻辑, 240
  - ExerciseService 类, 257–260
  - 有氧运动, 233
  - ComboBox 控件, 234
  - 自定义运动, 267–272
  - 数据访问, 240, 256–257
  - 数据库, 238–239, 255–256
  - 设计, 471–472
  - 条目
    - 访问之前的, 278
    - 删除, 273–275, 276–278
    - 新建, 264–267
    - 检索, 260–262
    - 更新, 273–275
  - exercise_logs 表, 239
  - 运动, 检索, 258
  - exercises 表, 238
  - 筛选运动, 234
  - 分组运动, 234
  - 实现, 471–472
  - muscle_groups, 238
  - ProgressBar 控件, 263–264
  - 需求, 235–236
  - 用户界面, 236–237
    - 代码隐藏逻辑, 240–241, 262–278
    - 控件布局, 242–243
    - 运动类型的 DataGrid, 244–248
    - DomainDataSource 控件, 248–254
  - 用户故事, 235
  - VisualTreeHelper.GetParent 方法, 275–276
  - 重量训练, 233
- DataGrid, 245
- Exercise 属性, 260
- 运动服务, 406
- 运动摘要
  - 业务逻辑, 318, 335–336
  - DailyExerciseSummary 对象, 317
  - 数据访问, 317, 335
  - 数据库, 317, 335
  - 用户界面, 317, 333–335
    - 代码隐藏, 318, 336–338
- ExerciseContext 实例, 251
- exerciseTable, 238
- ExerciseService, 编辑, 335
- ExerciseService 类, 240, 257–260, 260
- ExerciseSummary, 334–335
- ExerciseSummary 控件, 314, 317, 336–337
- ExerciseType 属性, 260
- exercise_types 表, 238
- Expression Blend Trial, 473
- 表达式, Lambda 表达式, 300
- ExternalCallersFromCrossDomain 标记, 416

## F

- Facebook, 350, 388, 462
- 增长, 389
- 反馈, 465–466




## G

- 文件名，更改，303
- Filezilla，482
- FilterDescriptionCollection，253
- FilterMode 属性，203
- FireNavigationEvent 方法，165
- 健身摘要，158, 191
- FitnessTrackerPlus，462
  - 应用程序设计，78–83
  - 设计
    - 浏览器历史记录，465
    - 仪表板，463–464
    - 桌面应用程序体验，466
    - 运动日志，464
    - 日记页面，465
    - 测量日志，464
    - 营养日志，464
    - 收入生成，465–466
    - 可扩展性，463
    - 社交网络，465
    - 用户界面，463
- 运动日志，82
- 健身仪表板，81
- 食物日志，81–82
- 落地页，79–81
- 测量日志，82–83
- MySpace 应用程序（另见 MySpace 应用程序）
- MySpace 集成，391–392
- 公共健身日记，83
- 需求，89
- 收入生成，473
- URL，466
- Food EntityList，219
- 食物日志页面，81–82, 196
  - 业务逻辑，199, 214–217
  - 自定义食物，227–232
  - 数据访问，199, 214
  - 数据输入，194
  - 数据库，198–199, 214
- 设计，471
  - 条目，更新，197
  - 实现，471
  - 搜索框，194
  - 用户界面，196–198, 201–213
    - 代码隐藏逻辑，199–200, 217–232
    - 屏幕布局，201–202
- Food 对象，215
- Food 服务，406
- 食物摘要，315, 320
  - 业务逻辑，316, 329–331
  - 数据访问，316, 328
  - 数据库，316, 328
  - 用户界面，315–316, 320–322, 326–328
    - 代码隐藏，316, 331–333
- FoodContext 对象，218
- FoodLogEntry 对象，230, 330
- FoodLogGrid，打印，346
- FoodLogGrid 类，218
- food_logs 表，架构，199
- foods 表，架构，198
- FoodService 类，215, 316
- FoodSummary 控件，315
- 页脚，91
- XAML 代码，复制，145
- 忘记密码按钮，467
- 转发功能，Frame 控件，91
- FragmentNavigation 事件，151
- Frame 控件，91, 145
  - Navigated 事件，106
  - 嵌套，146
- FTP 客户端，482

## H

- GetDailyFoodSummary 方法，316
- GetDailyFoodSummaryDataQuery，332
- GetDailyMeasurementSummary 类，340
- GetDailyMeasurementSummary 方法，341
- GetExerciseLogEntries 方法，240, 250
- GetExercises 方法，73, 74
- GetExercisesByMuscleGroup 方法，240
- GetExercisesByType 方法，240
- GetExerciseTypes 方法，240
- GetMeasurementImages 查询方法，300
- GetMeasurementLogEntries 方法，296
- GetMeasurements 方法，295, 296
- GetMuscleGroups 方法，240
- GetProfile 方法，130
- GetPropertyValues 方法，131, 361
- GetPublicJournalSettings 方法，375
- GetRolesForUser 方法，128
- GetUser 方法，115, 122
- GetUserID 方法，413
- GetUserNameByEmail 方法，122
- GetValue 方法，288
- 全局变量，159
- GlobalCalendar 控件，193, 197, 200, 201, 205, 280, 282
  - 日期背景，212
  - 事件处理逻辑，227
  - 食物日志页面，194
- Globals 类，59–60
- Globals.SelectedDate 变量，286
- Go-Live 许可证，468
- Google，Google App Engine 平台，482
- Google AdSense，424–426
  - 广告单元，431
  - 链接单元，431
  - 注册，429
  - 服务条款，425
- Grid 控件，166, 317
- 分组，DomainDataSource 控件，233
- GUID 数据类型，数据迁移和，93
- HashPasswordForStoringInConfigFile 方法，126–127
- HasMorePages 变量，346
- 历史记录功能，Frame 控件，91
- 主页，90–92。另见 用户主页角色，90
  - 截图，347
  - 用户界面，91
- 主页视图
  - 业务逻辑，108
  - 数据访问，108
  - 数据库，108
  - 用户界面，107–108
- 托管
  - 共享托管提供商，468
  - 共享托管解决方案，300
- 基于 HTML 的注释，349, 355
  - 保存到数据库，384
- HTML DIV 标记，102
- HTML 编辑器，355
- HTML（超文本标记语言），原始编码，383
- 网站的 HTML 版本，90
- HtmlPage 类，382
- HtmlPage.Window.Invoke 方法，385
- HTTP 动词，ADO.NET 数据服务和，64
- HttpUtility.Decode 方法，383
- HttpUtility.Encode 方法，383
- HyperlinkButton 控件，160
  - Tag 属性，151
- HyperlinkButton_Click 事件处理程序，151

## I

- IDailySummary 接口，331–332, 336, 343
- IdSpec 特性，391, 413
- IHttpHandler 接口，298
- Image 控件，338
- 图像
  - 文件类型，286
  - 存储，284
  - 上传，测量日志，282
  - UserImages 目录，286
- IMeasurementCalculator，288
- 隐式样式，36–37
- 隐式样式，469
- 内部信用卡处理，427
- 原地编辑，200
- IndependentValuePath 属性，325
- Initialize 方法，122
- INotifyPropertyChanged 接口，413
- InsertExercise 方法，240
- InsertExerciseLogEntry 方法，240
- InsertExerciseMuscleGroups 方法，260
- 接口
  - 数据输入和，193
  - IDailySummary，331–332, 336, 343
  - IHttpHandler，298
  - IMeasurementCalculator，288
  - INotifyPropertyChanged，413
  - IQueryable，66–67
  - ISummaryControl，318
  - IUpdateable，66–67
  - IUpdateable 接口，66–67
  - IValueConverter 接口，188

## J

- JavaScript
  - AdSense 帐户，430–433
  - OpenSocial，412
- 日记，公共，472
- JournalComment 对象，370
- JournalService，411
- JournalSettingsPanel，360
- JSON 窗体，65

## K

- 键，GUID 样式，93
- KeyValuePair 对象，325

## L

- Lambda 表达式，300
- 落地页，79–81
- LayoutUpdated 事件，223, 376
- 法律网站，467
- 法律问题，464
- 折线图，323
- LINQ to SQL，42–47
  - 类映射，重命名，95
  - 类，数据访问，95
  - 数据访问类，113–114
  - 与 Entity Framework 的比较，47
  - 表达式，68
  - 用户实体，113
- ListBox 控件，187
- 负载平衡，482
- Loaded 事件，300, 378
- LoadMethod，218
- LoadPublicJournal 方法，379, 380
- LoadThemeList 方法，40
- 逻辑 N 层设计，470, 482–483
  - DataForm 控件，26–27
  - DataGrid 控件，25–26
  - DataPager 控件，28–30
  - 表示层，483
  - 逻辑层，84–86
  - 登录，90
  - Login 控件
    - 业务逻辑，97–98, 136–137
    - 数据访问，97, 136
    - 数据库，97, 136
    - 用户界面，97, 134–135
    - 代码隐藏，136–138
- Login 控件，重置密码链接，474
- LoginSuccess 属性，137

## M

- 邮件服务器，localhost，471
- 主页面
  - 业务逻辑，104
  - 数据访问，104
  - 数据库，104
  - 未安装 Silverlight，102–104
  - 用户界面，98–102
- Margin 属性，320
- 母版页，145
- MasterPages，91
- 测量日志，82–83, 279
  - BMI（身体质量指数），281
  - BodyMassIndexCalculator 对象，288
  - 业务逻辑，285–286, 295–300
  - 计算器控件，287–289
  - BMI（身体质量指数），307–311
  - 动态创建，288
  - ComboBox 控件，282
  - 自定义测量，286
  - 数据访问，285, 294
  - 数据库，293–294
  - DataGrid 控件，282
  - 条目
    - 创建，301
    - 删除，289
    - 更新，287
  - 图像
    - 文件类型，286
    - 存储，284
    - 上传，282
  - IMeasurementCalculator，288
  - 计量单位，283
  - 用户界面，282, 289–293
    - 代码隐藏逻辑，286–287, 300–307
  - 用户故事，280–281
- 测量服务，406
- 测量摘要，318
  - 业务逻辑，319, 340–343
  - 数据访问，318, 340
  - 数据库，318, 340
  - 主页截图，347
  - 打印支持，345–346
  - 用户界面，318, 338–340
    - 代码隐藏，319, 343–347
  - 测量值，341
- MeasurementDataContext，295
- MeasurementService 类，285, 341
  - Query 方法，286
- MeasurementsService，295
- 成员提供程序，122–127
- 成员服务，88, 471
- MembershipProvider 类，115, 122
  - 属性，重写，122–123
  - 用户注册设置，122
- MembershipProvider 方法，374
- 菜单，右键上下文菜单，224–227
- MergedDictionaries，185
- 元数据
  - DataForm 控件，121
  - 用户信息服务，117–122
- 方法
  - AddUsersToRoles，128
  - CreateComment，383
  - CreateExerciseLogEntry，266
  - CreateMeasurementLogEntry，300, 301
  - CreateUser，115, 122, 124
  - DeleteExerciseLogEntry，240
  - ExerciseService 类，240
  - FireNavigationEvent，165
  - GetAllExercises，54
  - GetAllExercisesAsync，54
  - GetDailyExerciseSummary，318, 335
  - GetDailyFoodSummary，316
  - GetDailyMeasurementSummary，341
  - GetDailyLogEntries，240, 250
  - GetExercises，73, 74
  - GetExercisesByMuscleGroup，240
  - GetExercisesByType，240
  - GetExerciseTypes，240
  - GetMeasurementImages，300
  - GetMeasurementLogEntries，296
  - GetMeasurements，295, 296
  - GetMuscleGroups，240
  - GetProfile，130
  - GetPropertyValues，131, 361
  - GetPublicJournalSettings，375
  - GetRolesForUser，128
  - GetUser，115, 122
  - GetUserID，413
  - GetUserNameByEmail，122
  - GetValue，288
  - HashPasswordForStoringInConfigFile，126–127
  - HtmlPage.Window.Invoke，385
  - HttpUtility.Decode，383
  - HttpUtility.Encode，383
  - Initialize，122
  - InsertExercise，240
  - InsertExerciseLogEntry，240
  - InsertExerciseMuscleGroups，260
  - LoadPublicJournal，379, 380
  - LoadThemeList，40
  - MembershipProvider，374
  - OnValidate 方法，44
  - PositionCommentControls，377
  - Print，346
  - ProcessRequest，298
  - Query，286
  - 查询方法，74–75
  - RefreshSummary，318, 319
  - ResizeGrid，222
  - SelectStyle，208
  - SendEmail，471
  - SetEntityGetAccessRule，63, 68
  - SetPropertyValues，131, 361
  - SetStyleAttribute，377
  - Take，74
  - ToString，340
  - TransformToVisual，378
  - UpdateExerciseLogEntry，240
  - UpdateUser，179
  - ValidateConfirmPassword，178
  - ValidateFood，44
  - ValidatePayPal，455
  - ValidateProperty，120
  - ValidateUser，122, 127
  - VisualTreeHelper.GetParent，275–276
  - WCF RIA Services 命名约定，74
- Microsoft Paint，截图，314
- MinimumPopupDelay 属性，203
- MinimumPrefixLength 属性，203
- 使命声明，465
- 月费，426–428
- MouseRightButtonDown 事件，226
- MouseRightButtonUp 事件，226
- muscle_groups 表（运动日志），238





- MySpace 应用程序
  - 业务逻辑, 396, 406–411
  - 数据访问, 396, 405–406
  - 数据库, 395–396, 405
  - 部署, 416–420
  - 开发者页面, 392
  - MySpaceApps 选项, 392
  - MySpaceID 选项, 392
  - OpenSocial, 388
  - 配置文件属性, 390–391
  - 发布到 MySpace 选项, 392
  - 用户界面, 395, 401–405
    - 代码隐藏, 396–397, 412–416
- MySpace 网站, 350, 387, 462, 472
  - 开发者账户设置, 397–400
  - FitnessTrackerPlus 集成, 391–392
  - 历史, 388–389
  - Silverlight SDK, 389–391
    - 控件, 389
    - Owner, 391
    - Viewer, 391
- MySpacePersonRequest 控件, 390
  - IdSpec 特性, 391
- MySQL, 78

## N

- N 层, 481
  - 架构, 481
  - 硬件解决方案, 481
  - 逻辑 N 层设计, 482–483
- DataForm 控件, 26–27
- DataGrid 控件, 25–26
- DataPager 控件, 28–30
- 表示层, 483
- 物理 N 层设计, 481
- 命名空间, 声明, 324
- 命名约定, 303
- WCF RIA 服务, 74

- 已导航事件, 106
- 正在导航事件, 151
- NavigatingCancelEventArgs 对象, 106
- 导航, AJAX, 142
- 导航应用程序项目模板, 475
- 导航框架, 466–467
  - 代码, 476
  - 嵌套 Frame 控件, 146
  - 用户界面, 152
- 导航链接, 垂直列表, 160
- 导航菜单, 158
  - Accordion 控件, 159
  - 业务逻辑, 155, 163
  - 数据访问, 155, 163
  - 数据库, 155, 163
  - 用户界面, 154
    - 代码隐藏, 160–164
- NavigationMenu 控件, 160, 163, 166, 358
- NavigationMenuViewEventArgs 事件处理程序, 168
- NavigationService, 109
- 正在导航事件, 151
- 导航, 用户主页, 142
- 嵌套控件, Frame, 146
- NestedAdditionalContent.xaml, 148
- NestedContent.xaml, 148
- NotImplementedException, 122

## O

- 即时设计, 480
- OnNavigatedTo 事件, 重写, 217–218
- OnNavigatedTo 事件处理程序, 378
- OnValidate 方法, 重载, 44
- OpenFileDialog 控件, 302
- OpenSocial, 388
  - JavaScript 功能, 412
  - 配置文件属性, 390–391
- OpenWriteCompleted 事件处理程序, 303
- Oracle, 78

## P

- 覆盖层, 355
- 重载 OnValidate 方法, 44
- Owner (MySpace Silverlight SDK), 391
- Page 控件, 145, 366
- Page 控件, 91, 139
- 页面, 书签, 466–467
- PaintVisual 对象, 346
- 绘制, 屏幕截图, 314
- 参数, 查询方法, 74–75
- 密码重置, 466–467
  - 启用, 474–480
- PasswordBox 控件, 111, 172
- PasswordBox 控件, 111–112
- 密码, 90
  - 忘记密码按钮, 467
  - 成员资格服务 (ASP.NET), 96
- 按点击付费广告, 424
  - 影响点击次数, 425
- 支付数据传输 (PayPal), 451–460
- 支付处理, 字段验证, 447–449
- PayPal
  - 开发者 API, 436
  - 支付处理前的字段验证, 447–449
  - 沙箱, 437
  - 订阅, 427–428
    - 自动返回, 449–450
    - 取消, 460
    - 即时付款通知 (IPN), 460
  - 与 FitnessTrackerPlus 集成, 443–444
  - 与用户注册集成, 444–447
  - 支付数据传输, 451–460
  - 网站支付专业版, 436
  - 网站支付标准版, 436, 437–443
- paypal_area DIV, 444
- 物理 N 层设计, 470
- 物理 N 层设计, 481
- 物理层, 84
- 饼图, 323
- PlotAreaStyle, 327
- PluginNotInstalledTemplate, 91
- PositionCommentControls 方法, 377
- 发布到 MySpace 选项, 392
- 准备单元格编辑事件, 273
- 表示层, 483
- Print 方法, 346
- PrintableArea 对象, 346
- PrintDocument 对象, 346
- 打印, FoodLogGrid, 346
- 打印支持
  - 仪表板, 319
  - 测量摘要, 345–346
  - PrintPage 事件处理程序, 346
- 隐私策略, 464, 467
- ProcessRequest 方法, 298
- Profile 实体类, 405–406
- 配置文件属性, 359
- 配置文件服务, 88, 471
- ProfileProvider, 129–133, 396
  - 用户界面代码隐藏, 133–134
- 配置文件, 公共健身日志, 352–353
- ProgressBar 控件, 200, 201–202, 263–264, 301
- ProgressBarVisibilityConverter 类, 301
- 属性
  - 对齐方式, 320
  - AutoCompleteBox 控件, 204–205
  - 自动生成字段, 111
  - 基于, 206
  - 绑定, 321
  - 确认密码, 175, 177
  - 创建的食物, 231
  - 依赖值路径, 325
  - 显示名称, 413
  - 电子邮件地址, 120
  - 运动, 260
  - 运动类型, 260
  - 筛选模式, 203
  - 独立值路径, 325
  - 是否不确定, 202
  - 是否启用文本完成, 203
  - 项源, 241
  - 登录成功, 137
  - 外边距, 320
  - MembershipProvider 类, 重写, 122–123
  - 最小填充延迟, 203
  - 最小前缀长度, 203
  - 配置文件, 359
  - 可见性, 263
  - 无窗口模式, 368–369
- 属性更改事件, 413
- 公共健身日志, 83
  - 业务逻辑, 353, 356–357, 361–364, 373–375
  - 数据访问, 353, 353, 361, 372–373
  - 数据库, 352–353, 355–356, 361, 372
  - 配置文件, 352–353
  - 需求, 351–352
  - URL, 356–357
  - 用户界面, 352, 354–355, 358–360, 366–372
    - 代码隐藏, 353, 357, 364–365, 375–386
- 公共日志, 472
- PublicJournalSettings 类, 373

## Q

- 查询方法, 286
- 查询方法
  - GetMeasurementImages, 300
  - 参数, 74–75

## R

- 返回的记录, 限制, 74–76
- 刷新摘要方法, 318, 319
- 注册, 90
- 重置密码链接, 474
- 重置密码控件, 476
- 重置密码, 466–467
  - 启用, 474–480
- 调整网格大小方法, 222
- ResourceDictionary, 185
- 基于 REST 的 Web 服务, 60–61
- 返回的记录, 限制, 74–76
- 收入生成, 423–424
  - 基于广告, 424
  - FitnessTrackerPlus, 473
  - 月费, 426–428
  - 解决方案选择, 428–429
- RIA 服务验证特性, 117
- 右键单击上下文菜单, 224–227
- 角色服务, 471
- RoleProvider, 127–129
- 行, 选择/取消选择, 223–225
- RSS 支持, 关闭, 65–66

## S

- 沙箱 (PayPal), 437
- 散点图, 323
- 架构
  - food_logs 表, 199
  - foods 表, 198
- 屏幕, 即时设计, 480
- 屏幕截图, 314
  - 主页, 347
- ScrollViewer 控件, 101, 185, 376
- 搜索框, 194
  - 自动建议, 196
- SearchFoods 操作, 219
- SelectedDate 变量, 227
- 选择/取消选择, 行, 223–225
- 选择更改事件, 163, 241
- 选择更改事件处理程序, 258, 286
- 选择样式方法, 208
- 发送电子邮件方法, 471
- 服务
  - 身份验证, 88
  - 成员资格, 88
  - 配置文件, 88
- 设置实体集访问规则方法, 63, 68
- 设置属性值方法, 131, 361
- 设置样式属性方法, 377
- 共享托管
  - 提供程序, 468
  - 解决方案, 300
- 社交网络上的共享信息, 350
- 注册完成事件, 106, 456
- Silverlight 4
  - 数据控件, 467
  - 文档, 下载, 1
  - 增强功能, 469–470
  - Silverlight 启用的 WCF 服务模板, 51, 56–60
  - Silverlight 导航框架, 349
  - 未安装 Silverlight (主页), 102–104
  - Silverlight SDK, 388, 389–391
    - 控件, 389
  - Silverlight 工具包, 32–33
    - 区域图, 322
    - 条形图, 323
    - 气泡图, 324
    - 使用...进行图表绘制, 322–326
    - 柱形图, 322
    - 折线图, 323
    - 饼图, 323
    - 散点图, 323
    - 树形图, 324
- 网站公告, 142, 158, 186
  - 业务逻辑, 156, 189
  - 数据访问, 155–156, 189
  - 数据库, 155–156, 189
  - 用户界面, 155, 186–188
    - 代码隐藏, 190–191
  - SiteAnnouncements 控件, 155
- SMTP 邮件服务器, 471
- SmtpClient 类, 471
- 社交网络, 349, 387, 472
  - Facebook, 350
  - MySpace, 350, 387
  - 抵触用户, 350
  - 共享信息, 350
- 排序, DomainDataSource 控件, 233
- 源代码, CodePlex, 468
- SQL Server, 77
  - 高级服务, 77
  - 可用版本, 77
- StackPanel 控件, 166
- Border 控件, 180
- Rectangle 控件, 180
- 存储, 图像, 284
- 样式
  - DataGridCheckBox, 211
  - DataGridTextBlockCentered, 211
  - PlotAreaStyle, 327
- 摘要, 158, 191
- 摘要控件, 仪表板页面, 314
- SummaryConverter 类, TextBlock 控件, 321
- 补充页面, 139
  - 关于页面, 464–465
  - 联系页面, 465–466, 468–473
  - 使命声明, 465
  - 密码重置, 466–467
  - 隐私策略, 467
  - 服务条款, 467
- System.Windows.Controls.DataVisualization 库, 322

## T

- T-SQL, 45
- 语法支持, 77
- 表, 93
- Tag 属性, URI 创建, 151
- Take 方法, 74
- 服务条款协议, 464, 467
- TextBlock 控件, SummaryConverter 类, 321
- TextBox 控件, 121
- 主题, 33–36, 157, 158, 180
  - 业务逻辑, 184
  - 数据访问, 184
  - 数据库, 184
  - 动态选择, 37–41
  - 可选择, 142–143
  - 动态切换, 180
  - 用户界面, 180–184
    - 代码隐藏, 184–186
  - ThemeSelector 类, 39
- 层
  - 逻辑, 84–86
  - 物理, 84
- TimePicker 控件, 273
- 工具包, 32–33
- ToString 方法, 340
- 转换为可视方法, 378
- 树形图, 322, 324

## U

- 计量单位, 283
- 更新运动日志条目方法, 240
- 更新用户方法, 179
- URI 映射, 140
- UriMapper, 356
- UriMapper, 356
- URL (统一资源标识符), 创建, Tag 属性, 151
- URL (统一资源定位符)
  - # 字符, 376
  - 公共健身日志, 356–357
- 用例. 另见 用户故事
- 用户类, 410–411
- 用户实体, LINQ to SQL, 113
- 用户主页, 141
  - 账户设置, 143, 158
  - 业务逻辑, 153–154, 167
  - 仪表板, 143, 158
  - 数据访问, 153, 167
  - 数据库, 153, 167
  - 健身摘要, 158
  - 导航, 142
  - 导航菜单, 158
  - 网站公告, 142, 158
  - 主题, 158
  - 用户界面代码隐藏, 167–168
  - 用户界面, 144–153, 160–163, 166–167
- 用户信息服务元数据, 117–122
- 用户注册, 114–116
- 用户界面
  - 账户设置, 156, 172–175
  - 代码隐藏逻辑, 89, 91–92
  - 账户设置, 157, 179–180
  - 业务逻辑, 98
  - 仪表板, 138–139, 170–171
  - 运动日志, 240–241, 262–278
  - 运动摘要, 318, 336–338
  - 食物日志, 199–200, 217–232
  - 食物摘要, 316, 331–333
  - 主页视图, 108–109
  - 登录控件, 136–138
  - 主页, 104–107
  - 测量日志, 286–287, 300–307
  - 测量摘要, 319, 343–347





- 用户界面（续）
  - MySpace 应用程序，396–397，412–416
  - 导航菜单，155，160–164
  - ProfileProvider，133–134
  - 公共健身日志，333，357，364–365，375–386
  - 网站公告，156，190–191
  - 主题，184–186
  - 用户主页，154，167–168
  - 用户注册，97
- 控件，24
- 仪表板，138，169–170
- 运动日志，236–237
  - 控件布局，242–243
  - 运动类型的 DataGrids，244–248
  - DomainDataSource 控件，248–254
- 运动摘要，317，333–335
- 食物日志，196–198，201–213
  - 屏幕布局，201–202
- 食物摘要，315–316，320–322，326–328
- 主页，91
- 主页视图，107–108
- 登录控件，97，134–135
- 主页面，98–102
- 测量日志，282，289–293
- 测量摘要，318，338–340
- MySpace 应用程序，395，401–405
- 导航框架，152
- 导航菜单，154
- 公共健身日志，352，354–355，366–372
- 网站公告，155，186–188
- 主题，180–184
- 用户主页，144–153，160–163，166–167
- 用户注册，109–112
- 用户注册系统，92
- 没有 Silverlight 插件的用户，91

- 用户注册
  - 业务逻辑，114
  - 数据访问，113–114
  - 数据库，112–113
  - PayPal 与，444–447
  - 用户信息服务，114–116
  - 元数据，117–122
  - 用户界面，109–112
- 用户注册系统
  - 业务逻辑，95
  - 数据访问，95
  - 数据库，92–93
  - 信息列表，93–95
  - 用户界面，92
- 用户故事，194
  - 计算卡路里，195–196
  - 运动日志，235
  - 测量日志，280–281
- UserBase 类，95
- UserControl 类型，288
- UserHome.xaml 页面，145
- UserImages 目录，286
- UserInformation 对象，111，153，172，373
  - 类，153
- UserInformationService 类，114，471
- UserInformationValidation 类，178
- 用户名，ASP.NET，95
- UserName，获取，153
- User 类，214
- UserService 类，95
- Utility 项目，206

## V
- ValidateConfirmPassword 方法，178
- ValidateFood 方法，44
- ValidatePayPal 方法，455
- ValidateProperty 方法，120
- ValidateUser 方法，122
  - 重写，127
- 验证，177
  - 字段，支付处理，447–449
- ValidationException，179
- ValidLogDateStyle 类，206
- 变量
  - 全局，159
  - Globals.SelectedDate，286
  - HasMorePages，346
  - SelectedDate，227
- Viewer (MySpace Silverlight SDK)，391
- Visibility 属性，263
- Visual Studio，473
- VisualTreeHelper.GetParent 方法，275–276

- AuthenticationService，352
- 数据录入应用程序，193，200
- DomainDataSource 控件，233
- 安装，474
- 命名约定，74
- 支持，71–74
- WCF 服务，56–60
- WebBrowser 控件，349，355
- WebClient 类，303
- 重量训练，233
- Windowless 属性，368–369
- 向导
  - DomainService，199，285
  - 实体数据模型向导，48
- WritableBitmap 类，471–472

## W
- WCF RIA Services，70，469
- ASP.NET
  - 身份验证，95
  - 成员资格，95
  - 角色，95
  - 身份验证，95
  - 身份验证服务，116

## X
- XAML，466
- AutoCompleteBox 控件，203
- 主题，157
- 用户界面代码，473

![](img/48bd489c833bd759ce4dd6ba5f9656fe_529_0.png)

## 随身携带您的图书馆。

现在，无论您身在何处，都可以在线访问完整的 Wrox 图书！每张图表、描述、屏幕截图和代码示例均可通过订阅 Wrox 参考图书馆获得。如需随时随地获取解答，请访问 wrox.books24x7.com 并立即订阅！

- 查找图书：
  - ASP.NET
  - C/C++
  - 数据库
  - Java
  - Mac
  - Microsoft Office
  - .NET
  - 开源
  - PHP/MySQL
  - SQL Server
  - Visual Basic
  - Web
  - XML

## 相关 Wrox 图书

### ASP.NET MVC 1.0 测试驱动开发：问题 – 设计 – 解决方案
ISBN: 978-0-470-44762-8
使用测试驱动开发方法创建完整 ASP.NET 网站的实践指南。展示了 ASP.NET MVC 多么适合 TDD 和可测试性。涵盖包括设计、测试、部署、测试版发布、重构以及工具和框架选择在内的完整生命周期。

### ASP.NET MVC 1.0 网站编程：问题 – 设计 – 解决方案
ISBN: 978-0-470-41095-0
使用 MVC 创建 ASP.NET 网站的实践指南。本书解决了程序员在创建第一个应用程序或尝试将当前应用程序升级到这项新技术时遇到的一些最常见问题，并在构建 TheBeerHouse 应用程序的过程中演示每个概念。

### ASP.NET MVC 1.0 入门
ISBN: 978-0-470-43399-7
这本书非常适合已经具备 ASP.NET 知识并需要掌握 ASP.NET MVC 新概念的读者。读者将了解测试驱动开发和单元测试、MVC 模式的原理及其在 TDD 中的作用、如何实现该模式以及如何从传统的 ASP.NET Web Forms 迁移到 ASP.NET MVC。本书还包含可应用于现实世界场景的详细案例研究。

### 专业 ASP.NET 3.5 AJAX
ISBN: 978-0-470-39217-1
本书面向希望将 AJAX 添加到其应用程序中的经验丰富的 ASP.NET 开发人员，以及希望共同使用 ASP.NET 和 AJAX 的经验丰富的 Web 开发人员。

### 专业 ASP.NET 4：C# 和 VB
ISBN: 978-0-470-50220-4
由三位备受认可和尊重的 ASP.NET 专家撰写，本书全面涵盖 ASP.NET 4，并提供在 C# 和 VB 中都包含示例的独特方法，以及对核心 ASP.NET 无与伦比的覆盖。在对服务器控件等基本知识进行快速回顾后，本书深入探讨了 ASP.NET 4 的所有最新功能的专家级覆盖。您将了解站点导航、个性化、成员资格、角色管理、安全性等内容。

### 专业 ASP.NET MVC 1.0
ISBN: 978-0-470-38461-9
本书从与 Scott Guthrie 一起构建完整的 ASP.NET MVC 参考应用程序 NerdDinner.com 开始。他从启动新项目并逐步添加功能和特性开始。在此过程中，您将了解如何创建数据库、构建带有业务规则验证的模型层、实现列表/详细信息数据浏览、提供 CRUD（创建、更新、删除）数据表单输入支持、使用母版页和部分视图重用 UI、使用身份验证和授权保护应用程序以及实现自动化单元测试。之后，本书的大部分内容将探讨 MVC 与 ASP.NET Web Forms 的不同之处，研究标准 MVC 应用程序的结构以及开箱即用的内容。最后三分之一的内容完全专注于高级技术和扩展框架。

### Silverlight 3 程序员参考
ISBN: 978-0-470-38540-1
这本宝贵的参考书（全彩色）解释了 Silverlight 3 的此版本，它使强大的富交互式应用程序（RIA）的开发对每个人都变得可行。本书包含大量示例，由经验丰富的开发人员和设计师团队撰写，将引导您了解用于在 Silverlight 3 平台上构建应用程序的语言、工具和技术。

### WPF 程序员参考：使用 C# 2010 和 .NET 4 的 Windows Presentation Foundation
ISBN: 978-0-470-47722-9
由 Microsoft 图形编程领域的领先专家撰写，这本图文并茂的书籍介绍了 WPF 开发并解释了基本的 WPF 概念。

## 使用 Silverlight 4 创建功能齐全的应用程序

Silverlight 4 拥有备受期待的功能，可攻克编写富 Internet 应用程序的难题。使用本书中的新业务线功能，您可以创建比传统 ASP.NET 网站更灵敏的 Web 应用程序。利用新功能和改进的 Silverlight Toolkit，在每一章中，您将处理问题陈述、设计分析和解决方案实现。

## Silverlight 4：问题-设计-解决方案：

- 解释如何确定网站的功能需求
- 最新功能的详细信息，例如图表、增强的数据录入控件、导航框架和元素到元素绑定
- 涵盖具有主题、图表和布局管理的新 Silverlight Toolkit
- 使用新的 .NET RIA Services 进行中间层和数据访问层开发
- 利用现有的 Silverlight ASP.NET 成员资格、身份验证和配置文件服务
- 说明如何使用基于 Silverlight 的 MySpace 应用程序向应用程序添加社交网络功能
- 介绍如何使用 Google AdSense 的按点击付费广告和使用 PayPal 开发者 API 的经常性月度订阅来产生收入
- 展示如何利用 ASP.NET AJAX 控件工具包将 HTML 内容集成到 Silverlight 应用程序中
- 包含逐步部署说明，以便使用真实的共享托管提供商 Discount ASP.NET 托管网站

Nick Lecrenski 是 MyFitnessJournal.com 的创始人兼首席开发人员，这是一个完全使用 Silverlight 开发的流行健身追踪网站。

Wrox 问题 – 设计 – 解决方案参考书为现实世界开发问题提供坚实、可行的解决方案。每一章都专门针对不同的场景，分析每个问题，研究相关设计问题，并实现理想的解决方案。

![](img/48bd489c833bd759ce4dd6ba5f9656fe_531_0.png)

![](img/48bd489c833bd759ce4dd6ba5f9656fe_531_1.png)

## wrox.com

## 程序员论坛

加入我们的程序员对程序员论坛，就本书提出并回答编程问题，参与行业最热门话题的讨论，并与来自世界各地的程序员交流。

## 代码下载

利用本书以及数百本其他书籍中的免费代码示例，所有示例均可直接使用。

## 阅读更多

查找数百本书籍的文章、电子书、样章和目录，以及更多与您关心的编程主题相关的参考资源。

