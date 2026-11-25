# R Markdown 秘籍（Chapman & Hall/CRC R 系列）





致我生命中最了不起的厨师，谢少白和斯知南。
——Yihui

致我支持我的妻子 Caroline，和我们可爱的新生儿 Axel。
——Christophe

致我的妈妈，她教会了我终身学习的乐趣。
——Emily

# 前言

R Markdown是一个将分析与报告合并在同一文档中的强大工具。自2014年初**rmarkdown**包（Allaire et al., 2020b）诞生以来，R Markdown已从支持少数几种输出格式的包，发展成为支持创建书籍、博客、科学文章、网站甚至简历的广泛而多样的生态系统。

过去几年已经写出了大量指南，而书籍 _R Markdown: 权威指南_[^1]（Xie et al., 2018）详细介绍了**rmarkdown**包的内置R Markdown输出格式，以及其他几个扩展包。然而，我们收到了读者和出版商的反馈，认为提供更多实用且相对简短的示例来展示R Markdown有趣且有用的用法将是有益的，因为从上述参考书中找出如何完成某项任务可能令人望而生畏（换句话说，那本书读起来太枯燥了）。因此，这本烹饪书应运而生。

尽管官方文档存在，R Markdown用户经常在Stack Overflow（一个流行的问答论坛）上寻求帮助。在撰写本文时，带有r-markdown标签[^2]的问题已超过6,000个。这个庞大的数字意味着，如果你没有特定问题可供搜索，使用该论坛可能会很困难。因此，你可能难以意识到可以用R Markdown做的所有事情或如何做到这一点。本书旨在汇总Stack Overflow和其他在线资源（如博客文章或教程）中的热门帖子，为用户常见的日常查询提供最新的解决方案。事实上，为了帮助我们决定本书涵盖的潜在主题，本书的第二作者Christophe构建了一个R Markdown仪表板，每天抓取Stack Overflow上最受欢迎的帖子。希望，通过包含这些热门帖子中的配方，我们的烹饪书可以变得更加有用。

[^1]: https://bookdown.org/yihui/rmarkdown/
[^2]: https://stackoverflow.com/questions/tagged/r-markdown

本书旨在提供一系列示例，说明如何扩展R Markdown文档的功能。作为一本烹饪书，本指南推荐给希望提高使用R Markdown效率并探索R Markdown强大功能的新手和中级R Markdown用户。

## 如何阅读本书




建议读者对 R Markdown 有基本的了解。R Markdown: The Definitive Guide（Xie et al., 2018）第 2 章³ 概述了 R Markdown 的基础知识，推荐所有 R Markdown 新用户作为背景阅读。例如，本书未涵盖 Markdown 语法，并期望读者在其他地方学习 Markdown。特别是，我们强烈建议您至少通读一次 Pandoc⁴ 的完整手册。该手册相当冗长，但也是一座宝库。您不必记住所有内容，但了解 Markdown 的可能功能将非常有帮助。无数次，我看到⁵ 人们无法编写包含三个反引号的逐字代码块，或包含子元素的列表项。如果不完全阅读手册中的 Markdown 语法，您可能永远不会知道或理解“N 个内部反引号需要 N+1 个外部反引号”或“正确缩进以指示子元素”这一规则。

本书不打算提供 R Markdown 的完整技术参考。本书旨在补充，而非替代，现有文献。因此，如果读者希望获取更多信息，可以探索以下书籍：

- R Markdown: The Definitive Guide (Xie et al., 2018)，**rmarkdown** 包及其他几个扩展包中所有 R Markdown 输出格式的技术参考。
- 《R for Data Science》（Wickham and Grolemund, 2016）的第 V 部分（“Communicate”）。该部分比上述“Definitive Guide”技术性较弱，因此可能是 R Markdown 的更温和的入门。

³https://bookdown.org/yihui/rmarkdown/basics.html
⁴https://pandoc.org/MANUAL.html
⁵https://yihui.org/en/2018/11/hard-markdown/

- 《Dynamic Documents with R and knitr》（Xie, 2015）对 **knitr** 包（Xie, 2020d）进行了详尽的介绍（请注意，R Markdown 只是 **knitr** 支持的文档格式之一）。如果您想阅读更短的版本，可能会发现 Karl Broman 的极简教程“knitr in a knutshell”⁶ 很有帮助。
- 《bookdown: Authoring Books and Technical Documents with R Markdown》（Xie, 2016）是一本简短的书籍，作为 **bookdown** 包（Xie, 2020c）的官方文档，旨在简化 R Markdown 中长格式文档的创建。
- 《blogdown: Creating Websites with R Markdown》（Xie et al., 2017）介绍了如何使用 **blogdown** 包（Xie, 2020b）在 R Markdown 中创建网站。

在相关地方，本书会提供对这些现有资源的引用。顺便说一句，官方 R Markdown 网站也包含许多您可能有用的资源：https://rmarkdown.rstudio.com。

⁶https://kbroman.org/knitr_knutshell/

您不需要按特定顺序阅读本书。后面的章节不一定比前面的章节更具挑战性。我们认为比其他章节更高级的章节和节，其标题中会标记一个星号（*）。当您心中有想要用 R Markdown 完成的具体任务时，阅读本书可能效率最高；否则，您可以翻阅目录，看看是否对任何特定部分感兴趣。我们尽力使每个节和示例尽可能自包含，因此您不需要在本书的不同部分之间来回翻阅。在某些情况下，交叉引用是不可避免的，我们会向您指明理解某个示例所需的背景知识。

如果您想亲自尝试示例，本书和示例的完整源代码已免费提供在 GitHub 上：https://github.com/yihui/rmarkdown-cookbook。如果您正在阅读本书的电子版，也可以直接从页面复制示例并粘贴到您喜欢的编辑器中运行。

## 图书结构

本书被分解为小的“食谱”，每次旨在演示一个概念。第 1 章介绍如何安装必要的软件工具。第 2 章对 R Markdown 提供概念概述。第 3 章介绍 R Markdown 的基本组件，以及如何在 R Markdown 文档和 R 脚本之间转换。第 4 章告诉您如何生成某些文档元素，例如分页符、参考文献、带编号的图形、动画、图表等。第 5 章展示如何格式化内容，例如调整图形大小和对齐方式。第 6 章介绍仅想要 LaTeX/PDF 输出的用户的技巧和窍门。同样，第 7 章面向 HTML 用户，第 8 章面向 Word 用户。如果您想生成多种输出格式的文档（这通常很棘手），您可能会发现第 9 章很有用。第 10 章，老实说，是我最不喜欢的章节，但我知道很多用户真的想学习如何制作表格。我不是花哨表格的专家，但希望您至少会发现那里的包列表有帮助。第 11 章展示了一些您可能不知道的 knitr 块选项的应用。第 12 章和第 13 章稍微高级一些，但也应该非常有用，因为它们向您展示了使用自定义钩子函数控制 knitr 输出和行为的强大功能。第 14 章介绍了各种 knitr 技巧。第 15 章展示了在 R Markdown 中使用其他语言的示例，因此您知道 R Markdown 不仅适用于 R。它还教您如何使 knitr 与尚未支持的新语言一起工作。第 16 章介绍与 R Markdown 相关的项目管理技巧。第 17 章介绍一些增强工作流程的技巧。

本书中的食谱通常相互独立，因此如果您没有特定目标，可以随意挑选任何一篇阅读。

## 软件信息和约定

编译本书时的基本 R 会话信息如下：

```
xfun::session_info (c (
  'bookdown', 'knitr', 'rmarkdown', 'xfun'
), dependencies = FALSE)
```

```
## R version 4.0.2 (2020-06-22)
## Platform: x86_64-apple-darwin17.0 (64-bit)
## Running under: macOS Catalina 10.15.5
## 
## Locale: en_US.UTF-8 / en_US.UTF-8 / en_US.UTF-8 / C / en_US.UTF-
## 8 / en_US.UTF-8
## 
## Package version:
## bookdown_0.20.2 knitr_1.29.4 rmarkdown_2.3.2
## xfun_0.16.1
## 
## Pandoc version: 2.10.1
```

本书不会在 R 源代码中添加提示符（>= 和 +），并且默认会用两个井号 ## 注释掉文本输出，如您从上面的 R 会话信息中所见。这样做是为了方便您在想要复制并运行代码时使用（文本输出会被忽略，因为它已被注释掉）。包名使用粗体文本（例如，**rmarkdown**），内联代码和文件名使用等宽字体格式化（例如，`knitr::knit('foo.Rmd')`）。函数名后跟括号（例如，`blogdown::serve_site()`）。双冒号运算符 :: 表示从包中访问一个对象。

“Rmd”是 R Markdown 文件的文件扩展名，也是本书中 R Markdown 的缩写。

## 致谢

像往常一样，首先我想感谢我的雇主 RStudio，感谢它给予我撰写本书的自由。自从我开始着手此书以来，我与经理 Tareef Kawaf 的每周会议时间先是从 15 分钟缩短到 5 分钟，随后会议就被取消了。我有几位朋友告诉我，他们在机构里有太多无法忍受的会议，浪费了大量时间。在管理分心事方面，其中一位最近抱怨道：“你也许可以让 Slack 静音五分钟，但你能让它静音一整天吗？”“当然可以！”我告诉她。如果我想，我大概可以让它静音整整一个月。请不要误会——我并不是说 Tareef 或我的同事是分心事。我只是想说，他们能给予我多大的自由。

在出版 R Markdown Definitive Guide 之后，我萌生了撰写此食谱书的想法，但想法往往不值钱。难且昂贵的是执行。如果不是 Michael Harper⁷ 的最初推动，我绝不会认真开始着手此书。每当我需要帮助时，Christophe Dervieux 总是在身边。他利用自己的 R 和 R Markdown 技能构建了一个仪表板（使用 **flexdashboard** 包），引导我找到潜在有趣且有用的写作主题。同时，他在众多其他 GitHub 问题中也帮了我大忙，这样我就能有更多时间撰写本书，而不是花整整一天时间处理没有附带最小可复现示例的错误报告。同样，有几个人一直在 Stack Overflow 上帮助回答 R Markdown 问题，包括 Martin Schmelzer、Marcel Schilling 和 Ralf Stubner。也许他们并非有意帮我节省时间，但他们的努力确实为我节省了大量时间。最近，Johannes Friedrich 也在 Stack Overflow 上引起了我的注意，有几次我打开一个新的 Stack Overflow 问题，却发现已经由他回答了。

David Keyes 在第 10.3 节中拯救了我，因为他写了一篇精彩的博客文章⁸，介绍了几个用于创建表格的 R 包，而我对此并不十分熟悉。其他对我帮助很大的在线材料包括 Holtz Yan 关于一些 R Markdown 技巧的帖子，⁹ Nicholas Tierney 的书 [R Markdown for Scientists, (https://rmd4sci.njtierney.com) Maëlle Salmon 的 R Markdown 课程，¹⁰ Jennifer Thompson 的 R Markdown 课程，¹¹ Emi Tanaka 的 R Markdown 研讨会，¹² Alison Hill 的 R Markdown 研讨会¹³（与我共同讲授），以及 Alison Hill 和 Emi Tanaka 的 R Markdown 研讨会。¹⁴

⁷http://mikeyharper.uk
⁸https://rfortherestofus.com/2019/11/how-to-make-beautiful-tables-in-r/
⁹https://holtz.y.github.io/Pimp-my-rmd/
¹⁰https://github.com/maelle/rmd_course_islglobal
¹¹https://github.com/jenniferthompson/RepResearchRMarkdown
¹²https://github.com/emitanaka/combine2019
¹³https://arm.rbind.io
¹⁴https://ysc-rmarkdown.netlify.app

许多人通过发送拉取请求或提交问题，在本书的 GitHub 仓库中做出了贡献，包括 Maria Bekker-Nielsen Dunbar、Nathan Eastwood、Johannes Friedrich、Krishnakumar Gopalakrishnan、Xiangyun Huang、Florian


Kohtr, Romain Lesur, Jixiang Li, Song Li, Ulrik Lyngs, Matt Small, Jake Stephen, Atsushi Yasumoto, Hao Zhu, and John Zobolas. 本书精美的封面插画由 Allison Horst 15 设计，完整封面由 Kevin Craig 最终定稿。

本书的最初想法部分源于我于2018年在 RaukR 夏季学校所做的一次远程演讲，在演讲中我介绍了一些鲜为人知的 **knitr** 功能。听众似乎喜欢那些简短的 **knitr** 功能介绍，它们就像食谱一样。我想感谢夏季学校的组织者，包括 Marcin Kierczak 和 Sebastian Dilorenzo，邀请我演讲。之后我在 Genentech 和 DahShu 也做过类似的演讲。16 我想感谢 Michael Lawrence 和 Yuqing Zhang 的邀请，以及这些演讲的听众，感谢他们的反馈。Paul Johnson 在2020年于期刊 _The American Statistician_ 上发表了一篇关于我们书籍 _R Markdown: The Definitive Guide_ 的非常有帮助的批评。他抱怨这本书缺乏深入的示例，因此这本权威指南还不够权威。我非常感激并同意他的评论。我希望这本新的（食谱）书能填补这一空白。

这是我与我的编辑 John Kimmel 出版的第五本书。与他以及 Chapman & Hall/CRC 的团队合作一直是一种乐趣。每次 John 告诉我 **bookdown** 的新成功，被更多作者采用时，我都感到兴奋。John 告诉我，我之前书籍的制作编辑 Suzanne Lassandro 尽管有许多其他职责，现在很少直接与作者合作，但仍努力帮助这本书，我感到荣幸。Suzanne 和我们的校对员（Rebecca Condit）在我们的初稿中设法识别了“仅”377个问题。显然，当我上次想知道 17 我的下一本书是否会少于30个问题时，我太过乐观了。LaTeX 专家 Shashi Kumar 帮助我们修复了一个棘手的 LaTeX 问题，这是在 PDF 可以打印之前的最后一个障碍。

John 联系了几位审稿人，就手稿征求他们的反馈。最终我们收到了九篇很好的评审意见。其中一篇意见非常出色，我们忍不住邀请她合著这本书！处理这九条评审意见需要大量工作，但绝对值得。我想感谢所有这些审稿人提供的有用反馈，包括 Carl Boettiger、John Blischak、Sharla Gelfand、Johannes Friedrich、Atsushi Yasumoto 以及其他匿名审稿人。

15 https://github.com/yihui/rmarkdown-cookbook/issues/180
16 http://dashsu.org
17 https://bookdown.org/yihui/rmarkdown/acknowledgments.html

在我老邻居 Dong Guo 和 Qian Jia 搬到另一个城市后，我在他们空置的房子里（没有网络！）完成了本书的最后部分。我很感激他们让我把房子当作临时办公室，在我感到相当疲惫并需要安静环境时完成这本书。与他们告别令人难过。对我来说，这本在他们房子里完成的书，也将与我对这个家庭的一些美好回忆联系在一起，包括他们的父母和可爱的小女儿。

最后，我绝不会错过这个独特的机会，感谢我在 COVID-19 疫情期间家里的两个小“超级有帮助的同事”（5岁和3岁），没有他们，我本可以早五个月出版这本书。现在我怀念他们日托中心（Small Miracle）的老师，并觉得日托中心也许并不那么贵……

Yihui Xie
Elkhorn, Nebraska

## 关于作者

Yihui 输出了本书中的大部分文字，这是他被列为“第一”作者的唯一理由。Christophe 通过帮助 Yihui 组织所有 GitHub 问题并偶尔撰写几个章节，对本书做出了重大贡献。Emily 最初是本书的审稿人。由于 Yihui 没有足够的耐心处理她冗长的评论，他邀请她成为本书的合著者（出于报复），让她体验当他以为自己差不多完成时，却不得不处理这么多额外事情的痛苦！开玩笑的……不，他是出于充分的感激而邀请她，因为她的评论非常有帮助，但 Yihui 没有时间完成她建议的所有改进。

当你在本书中看到代词“I”时，它指的是 Yihui。使用“I”而不是“We”并不意味着忘记了合著者，但 Yihui 想要完全独立地表达某些观点。他当然想显得聪明，但以防他其实很傻，他想独自傻一次。

### Yihui Xie

Yihui Xie (https://yihui.org) 是 RStudio (https://www.rstudio.com) 的软件工程师。他获得爱荷华州立大学统计学系的博士学位。他对交互式统计图形和统计计算感兴趣。作为活跃的 R 用户，他编写了多个 R 包，例如 knitr、bookdown、blogdown、xaringan、tinytex、rolldown、animation、DT、tufte、formatR、fun、xfun、testit、mime、highr、servr 和 Rd2roxygen，其中 animation 包获得了2009年 John M. Chambers 统计软件奖（ASA）。他还合著了其他一些 R 包，包括 shiny、rmarkdown、pagedown 和 leaflet。

他撰写了两本书，《基于 knitr 的动态文档》（Xie, 2015）和《bookdown：使用 R Markdown 撰写书籍和技术文档》（Xie, 2016），并合著了两本书，《blogdown：使用 R Markdown 创建网站》（Xie et al., 2017）和《R Markdown：权威指南》（Xie et al., 2018）。

2006年，他创立了统计之都 (https://cosx.org)，该社区已发展成为中国一个庞大的在线统计社区。他于2008年发起了中国 R 会议，并自那时起一直参与组织中国的 R 会议。在爱荷华州立大学攻读博士学位期间，他获得了统计学系的 Vince Sposito 统计计算奖（2011年）和 Snedecor 奖（2012年）。

他通常每周阅读一次 Twitter 消息 (https://twitter.com/xieyihui)，大多数时候你可以在 GitHub 上找到他 (https://github.com/yihui)。

他有四个爱好：阅读、写作（主要是写博客）、烹饪和打羽毛球。他实际上对烹饪的兴趣大于进食。他几乎无法抗拒的食物类型不多，辣食是其中之一。由于烹饪更有趣，他很少去餐馆。当他去餐馆并被问到“你希望食物有多辣”时，他通常回答“让厨师能做到多辣就多辣。”

### Christophe Dervieux

Christophe Dervieux 是 R 社区的活跃成员，目前居住在法国。他拥有能源和经济学硕士学位，最初以分析师身份使用 R 进行市场设计方面的经济学研究，之后成为开发者布道师和 R 管理员，在工作场所推广 R 并支持 R 用户。

他有兴趣帮助他人充分利用 R，你可以在 RStudio Community 中发现他作为支持者四处游荡，也可以在各种 R 包的多个 GitHub 问题板上找到他。在这两个地方，你可能更容易通过他较短的用户名“cderv”来识别他。

作为 R 开发者，他是多个 R 包的贡献者，例如 **bookdown**、**rmarkdown** 和 **knitr**。他还合著了 **crrri** 包。他的个人项目可以在 GitHub (https://github.com/cderv) 上找到，有时他会在 Twitter (https://twitter.com/chrisderv) 上分享他的想法。

他不喜欢辣食，但他喜欢每周打羽毛球。

### Emily Riederer

Emily Riederer 在消费金融行业从事数据科学工作，她领导一个团队使用 R 构建分析工具，并在行业中培养开放科学文化。此前，她在北卡罗来纳大学教堂山分校学习数学和统计学。

Emily 经常在 Twitter (https://twitter.com/emilyriederer) 和她的博客 (https://emily.rbind.io) 上讨论 R，并在 GitHub (https://github.com/emilyriederer) 上共享项目，包括她的 **projmgtr** R 包。她还曾担任 rOpenSci 的包评审员，并担任年度 satRDay 芝加哥 R 会议的创始联合组织者。

Emily 的其他兴趣包括阅读和举重。她认为自己喜欢辣食，但



由于她一生都只生活在美国，别人告诉她，她其实并不真正知道那到底意味着什么。

# Installation

要使用 R Markdown，你需要安装 R（R Core Team, 2020）和 R 包 **rmarkdown**（Allaire et al., 2020b）。

```
# install the rmarkdown package from CRAN in R
install.packages("rmarkdown")
```

```
# or install from GitHub if you want to test the
# development version
if (!requireNamespace("remotes")) install.packages("remotes")
remotes::install_github("rstudio/rmarkdown")
```

除非你有自己喜欢的编辑器或 IDE（集成开发环境），否则我们建议你也安装 RStudio IDE（https://www.rstudio.com）。RStudio 不是必需的，但由于其强大的编辑器支持，它能让普通用户更轻松地使用 R Markdown。如果你选择不使用 RStudio IDE，则需要安装 Pandoc（参见第 1.1 节），这是 **rmarkdown** 用于将 Markdown 转换为其他文档格式的工具。

如果你需要生成 PDF 输出，可能需要安装 LaTeX（第 1.2 节）和某些 LaTeX 包（第 1.3 节）。

## 1.1 Use a Pandoc version not bundled with the RStudio IDE

RStudio IDE 已捆绑一个 Pandoc 版本，因此如果你使用 RStudio IDE，无需自行安装 Pandoc。不过，捆绑版本通常不是最新版，或可能不是你想要的确切版本。你可以选择自行安装单独的 Pandoc 副本。请记住，捆绑版本可能与 R Markdown 经过更充分的测试，因为大多数 RStudio 用户可能只会使用捆绑版本。如果你想使用不同的版本（尤其是更高版本），可能会遇到其他 R Markdown 用户或开发者尚未发现的问题。

Pandoc 网站（https://pandoc.org/installing.html）上有关于在不同平台上安装 Pandoc 的详细说明。如果你已自行安装 Pandoc 并想使用该特定版本，可以通过调用函数 `rmarkdown::find_pandoc()` 来通知 **rmarkdown** 包，例如，

```
# to find a specific version
rmarkdown::find_pandoc(version = "2.9.1")

# to find Pandoc under a specific directory
rmarkdown::find_pandoc(dir = "~/Downloads/Pandoc")

# ignore the previously found Pandoc and search again
rmarkdown::find_pandoc(cache = FALSE)
```

如上述代码块所示，有几种方法可以查找 Pandoc 版本。默认情况下，`rmarkdown::find_pandoc()` 会尝试在你的系统中查找最高版本的 Pandoc。找到后，版本信息会被缓存，你可以使用 `cache = FALSE` 使缓存失效。有关 pandoc 可执行文件可能所在的潜在目录，请参阅帮助页面 `?rmarkdown::find_pandoc`。

此函数可以在 Rmd 文档内部或外部调用。如果你希望 Rmd 文档由计算机上安装的特定 Pandoc 版本编译，可以在文档中的任何代码块中调用此函数，例如，在设置代码块中：

```
```{r, setup, include=FALSE}
rmarkdown::find_pandoc(version = '2.9.1')
```
```

## 1.2 Install LaTeX (TinyTeX) for PDF reports

如果你想从 R Markdown 创建 PDF 文档，需要安装一个 LaTeX 发行版。虽然有 MiKTeX、MacTeX 和 TeX Live 等几种传统选项，但我们建议 R Markdown 用户安装 TinyTeX。

TinyTeX 是一个基于 TeX Live 的定制 LaTeX 发行版，体积相对较小，但在大多数情况下功能良好，尤其是对 R 用户而言。安装或运行 TinyTeX 不需要系统管理员权限。你可以使用 R 包 **tinytex**（Xie, 2020e）安装 TinyTeX：

```
tinytex::install_tinytex()
# to uninstall TinyTeX, run tinytex::uninstall_tinytex()
```

请注意，“tinytex”指的是 R 包，而“TinyTeX”指的是 LaTeX 发行版。使用 TinyTeX 有两个优势：

- 1. TinyTeX 重量轻（与其他 LaTeX 发行版相比）、跨平台且便携。例如，你可以将 TinyTeX 的副本存储在 USB 驱动器或其他便携设备上，并在运行相同操作系统的其他计算机上使用。
- 2. 当 R Markdown 转换为 PDF 时，Pandoc 会先将 Markdown 转换为中间 LaTeX 文档。R 包 **tinytex** 提供了用于将 LaTeX 文档编译为 PDF 的辅助函数（主要函数是 `tinytex::latexmk()`）。如果你使用 TinyTeX 且需要某些 LaTeX 包但未安装，**tinytex** 会尝试自动为你安装它们。它还会尝试编译 LaTeX 文件足够多次，以确保所有交叉引用都已解析。

如果你对技术细节感兴趣，可以查阅文章 Xie (2019b) 和常见问题解答页面 https://yihui.org/tinytex/faq/。

1 https://yihui.org/tinytex/

2 实际上，如果你是系统的唯一用户，我们建议你**不要**在 Linux 或 macOS 上使用 root 权限（即 sudo）安装 TinyTeX。

## 1.3 Install missing LaTeX packages

当你通过 LaTeX 将文档编译为 PDF 时，可能会遇到类似下面的错误：

```
! LaTeX Error: File 'ocgbase.sty' not found.
```

```
!pdfTeX error: pdflatex (file 8r.enc):
cannot open encoding file for reading

!pdfTeX error: /usr/local/bin/pdflatex (file tcrn0700):
Font tcrn0700 at 600 not found
```

如果你使用第 1.2 节介绍的 TinyTeX，通常不需要处理此类错误，因为 **tinytex**（Xie, 2020e）会自动处理它们，但如果你仍然遇到此类错误，通过 `tinytex::parse_install()` 安装缺失的 LaTeX 包仍然很容易。此函数以 LaTeX 日志文件的路径作为输入，尝试自动找出缺失的包，并在 CTAN（综合 TeX 归档网络，https://ctan.org）上找到它们时进行安装。LaTeX 日志文件通常与你的输入文档具有相同的基本名称，并带有扩展名 `.log`。如果你找不到此日志文件，可以将错误消息传递给此函数的 text 参数。这两种方法都应该有效：

```
# if the log file is filename.log
tinytex::parse_install("filename.log")

# or use the 'text' argument
tinytex::parse_install(
  text = "! LaTeX Error: File 'ocgbase.sty' not found."
)
# it will install the "ocgx2" package
```

如果你不使用 TinyTeX，R 包 **tinytex** 仍然可以帮助你从错误日志中找出 LaTeX 包名称——使用函数 `tinytex::parse_packages()`，例如，

```
# if the log file is filename.log
tinytex::parse_packages("filename.log")

# or use the 'text' argument
tinytex::parse_packages(
  text = "! LaTeX Error: File 'ocgbase.sty' not found."
)
# it should return "ocgx2"
```

一旦你知道包名称，就可以使用 LaTeX 发行版的包管理器安装它们。

如果你使用的是 MiKTeX，它也可以自动安装缺失的包。在安装 MiKTeX 期间，请务必检查设置“始终即时安装缺失的包”。如果你在没有此设置的情况下已经安装了它，仍然可以在 MiKTeX 控制台中更改它。³

³ https://github.com/rstudio/rmarkdown/issues/1285#issuecomment-374340175

# Conceptual Overview

本文的目的是展示许多从 R Markdown 中获得最大价值的技巧和窍门。以下章节演示了编写更高效、更简洁代码以及自定义输出的技术。在开始之前，了解 R Markdown 的工作原理可能会有所帮助，这有助于我们理解、记忆、应用和“重混”这些技巧。在本节中，我们简要介绍了编织文档的过程以及更改输出的“关键杠杆”。这些材料对于理解后续章节不是必需的（所以请随意跳过！），但它可能有助于你构建更丰富的心智模型，了解所有部分如何组合在一起。

## 2.1 What happens when we render?

R Markdown 将几个不同的过程结合起来以创建文档，而 R Markdown 的主要混淆来源之一是所有组件如何协同工作。¹ 幸运的是，作为用户，了解这些过程的所有内部运作并不是创建文档所必需的。但是，作为可能希望修改文档行为的用户，了解哪个组件负责什么非常重要。这使得寻求帮助变得容易得多，因为你可以将搜索定位到正确的区域。

R Markdown 文档的基本工作流程结构如图 2.1 所示，突出了生成输出前创建的步骤（箭头）和中间文件。整个过程通过函数 `rmarkdown::render()` 实现。下面将详细解释每个阶段。

¹ Allison Horst 创作了一幅有趣的艺术作品，将 R Markdown 过程描述为巫术：https://github.com/allisonhorst/stats-illustrations/raw/master/rstats-artwork/rmarkdown_wizards.png。事实上，本书的封面图片改编自这幅作品。





![](img/50df2e4cd922aed887181e4d3351916e_34_0.png)

图 2.1：展示 R Markdown 文档如何转换为最终输出文档的示意图。

.Rmd 文档是文档的原始格式。它包含 YAML（元数据）、文本（叙述）和代码块的组合。

首先，knitr (Xie, zozod) 中的 knit() 函数用于执行 .Rmd 文件中嵌入的所有代码，并准备代码输出以在输出文档中显示。所有这些结果都将转换为正确的标记语言，以包含在临时 .md 文件中。

然后，Pandoc（一种用于在一种标记语言之间转换文件的多用途工具）处理 .md 文件。它会获取文档 YAML 前置元数据中指定的任何参数（例如，标题文件、作者和日期），以将文档转换为 output 参数中指定的输出格式（例如，用于 HTML 输出的 html_document）。

如果输出格式是 PDF，则还有额外的处理层，因为 Pandoc 会将中间 .md 文件转换为中间 .tex 文件。然后该文件由 LaTeX 处理以生成最终的 PDF 文档。如我们在第 1.2 节中提到的，rmarkdown 包会调用 tinytex 包 (Xie, zooe) 中的 latexmk() 函数，进而调用 LaTeX 将 .tex 编译为 .pdf。

简而言之，rmarkdown::render() = knitr::knit() + Pandoc（仅针对 PDF 输出时加上 LaTeX）。

Robin Linacre 在 https://stackoverflow.com/q/40563479/559676 上撰写了一篇关于 R Markdown、knitr 和 Pandoc 关系的精彩总结，其中包含比上述概述更多的技术细节。

请注意，并非所有 R Markdown 文档最终都会通过 Pandoc 编译。中间 .md 文件可能由其他 Markdown 渲染器编译。以下是两个示例：

- xaringan 包 (Xie, zozof) 将 .md 输出传递给一个 JavaScript 库，该库在 Web 浏览器中呈现 Markdown 内容。
- blogdown 包 (Xie, zozob) 支持 .Rmarkdown 文档格式，该格式被编织为 .markdown，此 Markdown 文档通常由外部站点生成器呈现为 HTML。

## 2.2 R Markdown 结构

我们可以通过考虑 R Markdown 的不同组件，深入一层。具体来说，让我们来看看这些组件在渲染工作流中何时以及如何被修改。

### 2.2.1 YAML 元数据

YAML 元数据（也称为 YAML 标头）在渲染过程的多个阶段被处理，并可以以多种不同的方式影响最终文档。它会被 Pandoc、rmarkdown 和 knitr 各自读取。在此过程中，其包含的信息可能会影响代码、内容和渲染过程。

典型的 YAML 标头如下所示，包含关于文档和渲染指令的基本元数据：

```
---
title: My R Markdown Report
author: Yihui Xie
output: html_document
---
```

在这种情况下，title 和 author 字段由 Pandoc 处理以设置模板变量的值。使用默认模板时，标题和作者信息将出现在生成的文档开头。有关 Pandoc 如何使用 YAML 标头中信息的更多详情，请参阅 Pandoc 手册中关于 YAML 元数据块的章节。²

相比之下，output 字段由 **rmarkdown** 用于在渲染过程中应用输出格式函数 rmarkdown::html_document()。我们可以通过向 output 中指定的输出格式传递参数来进一步影响渲染过程。例如，编写：

```
output:
html_document:
  toc: true
  toc_float: true
```

这相当于告诉 rmarkdown::render() 应用输出格式 rmarkdown::html_document(toc = TRUE, toc_float = TRUE)。要了解这些选项的作用，并了解其他可能的选项，您可以在 R 控制台中运行 ?rmarkdown::html_document 并阅读帮助页面。请注意，output: html_document 等同于 output: rmarkdown::html_document。当输出格式没有类似 rmarkdown:: 的限定符时，默认假设它来自 **rmarkdown** 包，否则必须加上 R 包名称作为前缀，例如 bookdown::html_document2。

如果我们选择在 YAML 中使用参数（如第 17.4 节所述），YAML 标头还可以影响我们的内容和代码。简而言之，我们可以在此标头中包含变量和 R 表达式，这些变量和表达式可以在整个 R Markdown 文档中引用。例如，以下标头定义了 start_date 和 end_date 参数，这些参数稍后将在 R Markdown 文档中体现为名为 params 的列表。因此，如果我们想在 R 代码中使用这些值，可以通过 params$start_date 和 params$end_date 访问它们。

```
---
title: My RMarkdown
author: Yihui Xie
output: html_document
params:
  start_date: '2020-01-01'
  end_date: '2020-06-01'
---
```

### 2.2.2 叙述

R Markdown 的叙述文本元素可能比 YAML 元数据和代码块更易于理解。通常，这感觉很像在文本编辑器中写作。然而，此 Markdown 内容比简单文本更强大、更有趣——无论是其内容的创建方式，还是从中构建文档结构的方式。

虽然我们的叙述大部分是人工编写的，但许多 R Markdown 文档可能希望引用正在使用的代码和分析。出于这个原因，第 4 章演示了代码帮助生成文本部分的多种方式，例如将单词组合成列表（第 4.11 节）或编写参考文献（第 4.5 节）。此转换由 knitr 处理，当我们从 .Rmd 转换为 .md 时。

我们的 Markdown 文本也可以为文档提供结构。虽然此处没有足够的篇幅来回顾 Markdown 语法，3 但一个特别相关的概念是节标题，它由一个或多个井号 (#) 表示，对应不同的层级，例如：

这些标题为我们的整个文档提供结构，因为 rmarkdown 将 .md 转换为最终输出格式。此结构对于通过附加某些属性来引用和格式化这些部分很有用。要创建此类引用，Pandoc 语法允许我们通过在标题表示法后跟 {#id} 来提供唯一标识符，或使用 {.class-name} 为部分附加一个或多个类，例如：

3 相反，要回顾 Markdown 语法，请参见 https://bookdown.org/yihui/bookdown/markdown-syntax.html。

```
## Second-level header {#introduction .important .large}
```

然后，我们可以使用将要学习的许多工具来访问此部分，例如，通过其 ID 或类来引用它。例如，第 4.7 节演示了如何使用部分 ID 在整个文档中进行交叉引用，第 7.6 节介绍了 .tabset 类以帮助重新组织子部分。

我们可能在 R Markdown 文本部分中找到的最后一种有趣内容是专为所需输出格式编写的原始内容，例如，用于 LaTeX 输出的原始 LaTeX 代码（第 6.n 节）、用于 HTML 输出的原始 HTML 代码，等等（第 9.5 节）。原始内容可能帮助您实现纯 Markdown 无法完成的事情，但请记住，当输出格式为不同格式时，它通常会被忽略，例如，当输出格式为 HTML 时，Markdown 中的原始 LaTeX 命令将被忽略。

### 2.2.3 代码块

代码块是我们 R Markdown 的核心。这些块中的代码由 knitr 运行，其输出被翻译为 Markdown，以动态使我们的报告与当前脚本和数据保持同步。每个代码块由语言引擎（第 15 章）、可选标签、块选项（第 11 章）和代码组成。

要了解我们可以对代码块进行的一些修改，有必要稍微详细了解 knitr 过程。对于每个块，knitr 语言引擎接收三部分输入：编织环境 (knitr::knit_global())、代码输入和块选项列表。它返回代码及其输出的格式化表示。作为副作用，编织环境也可能被修改，例如，可能通过代码块中的源代码在此环境中创建了新变量。此过程在图 2.2 中有所说明。

我们可以通过以下方式修改此过程：

- 更改我们的语言引擎；
- 修改块选项，这些选项可以是全局的、局部的或特定于引擎的；
- 以及使用钩子（第 12 章和第 13 章）来进一步处理这些输入和输出。





![](img/50df2e4cd922aed887181e4d3351916e_39_0.png)

图 2.2：语言引擎的输入和输出流程图。

例如，在第 12.1 节中，你将学习如何添加一个钩子来后处理代码输出，以编辑源代码中的某些行。

代码块也具有与我们在第 2.2.2 节中为叙述探讨的类和唯一标识符类似的概念。代码块可以在其语言引擎之后指定一个可选标识符（通常称为“块标签”）。它可以通过代码块选项 `class.source` 和 `class.output` 分别为输出文档中的代码和文本输出块设置类（参见第 7.3 节）。例如，代码块头 ```{r summary-stats, class.output = "large-text" }` 为该代码块赋予标签 `summary-stats`，并为文本输出块赋予类 `large-text`。一个代码块只能有一个标签，但可以有多个类。

### 2.2.4 文档正文

在编写和修改文档时，需要理解的一个重要事项是代码和叙述片段如何在文档中创建不同的部分或容器。例如，假设我们有一个如下所示的文档：

```
# Title

## Section X

This is my introduction.

```{r chunk-x}
x <- 1
print(x)
```
```

### Subsection 1
Here are some details.
### Subsection 2
These are more details.
## Section Y
This is another section.
```{r chunk-y}
y <- 2
print(y)
```
```

在编写此文档时，我们可能会认为每个部分都是线性的，文本和代码的独立部分按顺序一个接一个地出现。然而，我们实际做的是创建一组嵌套容器，从概念上看，这更像图 2.3。

此图的两个关键特征是（i）每个文本或代码部分都是其自身的独立容器，（2）容器可以相互嵌套。如果你在 RStudio IDE 中编写 R Markdown 文档并展开文档大纲，这种嵌套特别明显。

请注意，在图 2.3 中，同一级别的标题代表同一嵌套级别的容器。较低级别的标题存在于较高级别标题的容器内。在这种情况下，通常将较高级别的部分称为“父级”，将较小的部分称为“子级”。例如，子部分是部分的子级。除了标题，你还可以使用 ::: 在文本中创建分区，如第 5.8 节所示。

4 实际上，容器比所示的多得多。例如，对于编织的代码块，代码和输出存在于共享共同父级的独立容器中。

# 标题（级别 1）

# 部分 X（级别 2）

- 文本
- 代码 (chunk-x)
- 子部分 1
- 子部分 2

# 部分 Y（级别 2）

- 文本
- 代码 (chunk-y)

在尝试应用本文中描述的某些格式和样式选项时，此结构具有重要的影响。例如，当我们了解 Pandoc 如何将我们的文档表示为抽象语法树（第 4.20 节），或当我们使用 CSS 选择器（第 7.1 节等）来设置 HTML 输出样式时，我们将看到这种嵌套结构。

格式和样式可以应用于相似类型的容器（例如，所有代码块），或者存在于另一个容器内的所有容器（例如，“部分 Y”下的所有内容）。此外，如第 z.z.z 节所述，我们可以将相同的类应用于某些部分以将其指定为相似，在这种情况下，常见的类名称表示这些部分的常见属性或意图。

在阅读本书时，测试一下自己并思考特定的“配方”正在作用于哪种类型的容器，这可能很有用。

## 2.3 我们可以更改什么来更改结果？

让我们总结迄今所见的内容，并预览即将到来的内容。

使用 rmarkdown 渲染 R Markdown 文档包括使用 knitr 将 .Rmd 转换为 .md，然后使用 Pandoc（通常）将 .md 转换为我们所需的输出。

.Rmd 到 .md 步骤处理报告中所有代码的执行和“翻译”，因此对内容的大多数更改涉及编辑 .Rmd 以供 knitr 翻译。我们可以控制这些步骤的工具包括 knitr 代码块选项和钩子。

我们的 .md 是一个没有格式的纯文本文件。Pandoc 就是用来将其转换为 HTML、PDF 或 Word 等最终输出格式的。在此过程中，我们添加结构和样式。帮助我们完成此过程的各种工具包括样式表（CSS）、原始 LaTeX 或 HTML 代码、Pandoc 模板和 Lua 过滤器。通过了解 R Markdown 文档的嵌套结构，并深思熟虑地使用标识符和类，我们可以有选择地将这些工具应用于输出的目标部分。

最后，我们的 YAML 元数据可能帮助我们切换这些步骤中的任何一个。更改参数可以更改代码的运行方式，更改元数据会更改文本内容，更改输出选项会为 render() 函数提供不同的指令集。

当然，这些都是粗略的启发式方法，不应被视为绝对事实。最终，并没有完全明确的分工。在整本书中，你会发现实现本书中描述的许多结果通常有多条有效路径，这些路径可能进入管道的不同阶段。例如，对于在文档中插入图像这一简单任务，你可以使用 R 代码 knitr::include_graphics()（它将在 .Rmd 到 .md 阶段执行），也可以直接使用 Markdown 语法 ![...]。这可能看起来令人困惑，有时不同的方法会有不同的优势。但是，不必担心——这通常意味着有许多有效的方法来解决你的问题，你可以遵循任何对你来说最合理的方法。

就这样！在本书的其余部分，你可以用更多具体示例来完善这幅粗略的草图，以修改我们讨论过的所有组件，从而从 R Markdown 中获得最大价值。

# 3 基础

在本章中，我们介绍了关于 R Markdown 的一些关键概念。首先，我们介绍 R Markdown 文档的基本组成部分：散文和代码。接下来，我们展示如何将 R Markdown 文档转换为 R 脚本，反之亦然。

对于寻求更底层基础知识的人，请阅读《R Markdown 权威指南》（Xie 等人，2018）的第 2 章。

## 3.1 代码块和内联 R 代码

R Markdown 文档由交织的散文（叙述）和代码组成。Rmd 文档中有两种代码：代码块和内联 R 代码。下面是一个快速示例：

```
```{r}
x <- 5 # radius of a circle
```

For a circle with the radius `r x`,
its area is `r pi * x^2$.
```
```

代码块通常以 ```{r} 开头，以 ``` 结尾。你可以在其中编写任意数量的代码行。内联 R 代码使用语法 `r ` 嵌入在文档的叙述中。在上面的示例中，我们在代码块中定义了一个变量 x，它是圆的半径，并在下一段中计算其面积。

你可以通过代码块选项（在花括号 {} 中提供）来自定义代码块的行为和输出。你将在第 11 章中找到几个示例。你也可以在代码块中编写其他语言的代码（参见第 15 章）。

## 3.2 在 RStudio 可视编辑器中编写 Markdown

如果你不熟悉 Markdown，或者不喜欢编写 Markdown 代码，RStudio v1.4 已经包含一个用于 Markdown 文档的实验性可视编辑器，它感觉类似于传统的所见即所得编辑器，如 Word，如图 3.1 所示。你可以在 https://rstudio.github.io/visual-markdown-editing/ 上找到完整的文档。

使用可视编辑器，你可以可视化编辑 Pandoc 支持的几乎任何 Markdown 元素，例如节标题、图形、表格、脚注等。这意味着你不必记住所有元素的语法。如果你忘记了某个元素的语法，可以使用 RStudio 工具栏（见图 3.1）或键盘快捷键来添加或编辑它。

如果你已经是 Markdown 专家，你仍然可以通过单击工具栏上最右侧的按钮在源代码模式下编写文档，这允许你在源代码模式和可视模式之间切换。

## 3.3 将 R 脚本渲染为报告

即使你是长期的 R Markdown 用户，也可能错过了另一种可能性。Dean Attali 称其为“knitr 最好的隐藏宝藏”。1 也就是说，你可以直接将纯 R 脚本渲染为报告。如果你使用 RStudio IDE，渲染 R 脚本的键盘快捷键与编织 Rmd 文档相同（Ctrl / Cmd + Shift + K）。

在将 R 脚本渲染为报告时，会调用函数 knitr::spin() 先将 R 脚本转换为 Rmd 文件。这个函数就是 Dean Attali 所说的 knitr 最好的隐藏宝藏。你将在报告中看到所有文本和图形输出。

1 https://deanattali.com/2015/03/24/knitrs-best-hidden-gem-spin/





```
---
title: "R Markdown Cookbook"
author: "Yihui Xie, Christophe Dervieux, Emily Riederer"
date: "`r Sys.Date()`"
---
```

## 前言

R Markdown 是一个强大的工具，可将分析与报告合并在同一文档中。自 2014 年初 rmarkdown 包 [@R-rmarkdown] 诞生以来，R Markdown 已从一个仅支持少数输出格式的包，发展成为一个庞大而多样的生态系统，支持创建书籍、博客、科学文章、网站，甚至简历。

| 章节 | 标题 | 节数 |
|---|---|---|
| 1 | 安装 | 3 |
| 2 | 概念概览 | 3 |
| 3 | 基础 | 5 |

![](img/50df2e4cd922aed887181e4d3351916e_46_0.png)

如果你希望对报告中的元素进行精细控制，以下是一些帮助你的语法规则：

- Roxygen 注释将被视为普通文本。Roxygen 注释是以 `#'` 开头的 R 注释。这可以帮助你在报告中撰写叙述性内容。你可以在注释中使用任何 Markdown 语法。

- 以 `#+` 开头的注释将被视为 knitr 分块头。例如，`knitr::spin()` 会将注释 `#+ label, fig.width=5` 翻译为 R Markdown 中的分块头 ```{r label, fig.width=5}```。

- 形式为 `{{ code }}` 的 R 代码将被翻译为 R Markdown 中的内联 R 表达式。请注意，`{{ code }}` 必须独占一行。

- YAML 前置元数据也可以写在 R 脚本开头的 Roxygen 注释中。请注意 YAML 字段中的缩进。这非常重要。如果省略缩进，你的 YAML 中表达的数据结构将不同且不正确。例如，在下面的示例中，字段 `keep_tex: true` 应在 `pdf_document` 下缩进两个空格。

- 任何位于 `/*` 和 `*/` 之间的文本都将被忽略（即，它们被视为真正的注释）。

以下是一个完整示例，说明上述规则：

```
#' ---
#' title: "A report generated from a pure R script"
#' output:
#'   pdf_document:
#'     keep_tex: true
#' ---
#'
#' This is a report generated by 'knitr::spin()'.
#'
#' Let's try some **knitr** options:
#+
# echo=FALSE, fig.width=7
# This is a normal R comment.
plot(cars)

#' Now write an inline value. We know the value of $\pi$ is
{{ pi }}
#' .
#'
```

```
#' Finally please note that all roxygen comments are
#' optional. You do not need chunk options, either,
#' unless you want more control over the output
#' elements such as the size of plots.
#
# /* Write comments between /* and */ like C comments:
Sys.sleep(60)
# */
```

当此脚本呈现为报告时，`knitr::spin()` 会将其转换为 R Markdown：

```
---
title: "A report generated from a pure R script"
output:
  pdf_document:
    keep_tex: true
---

This is a report generated by 'knitr::spin()'.

Let's try some **knitr** options:

```{r echo=FALSE, fig.width=7}
# This is a normal R comment.
plot(cars)
```

Now write an inline value. We know the value of $\pi$ is
`r pi`
.

Finally please note that all roxygen comments are optional. You do not
need chunk options, either, unless you want more control over the output
elements such as the size of plots.
```

这种生成报告的方法在你主要使用 R 脚本且不需要大量叙述性内容时特别有用。如果报告中文本占比较大，R Markdown 可能是更好的选择，因为你不需要将所有文本都放在 Roxygen 注释中。

## 3.4 将 R Markdown 转换为 R 脚本

当你想要从 R Markdown 文档中提取所有 R 代码时，可以调用函数 `knitr::purl()`。以下是一个简单的 Rmd 示例，文件名为 `purl.Rmd`：

```
---
title: Use 'purl()' to extract R code
---
```

函数 `knitr::purl()` 从 **knitr** 文档中提取 R 代码块，并将代码保存到 R 脚本中。

以下是一个简单的代码块：

```{r, simple, echo=TRUE}
1 + 1
```

默认情况下，内联 R 表达式（如 `r 2 * pi`）会被忽略。

如果你不希望某些代码块被提取，可以设置代码块选项 `purl = FALSE`，例如：

```{r, ignored, purl=FALSE}
x = rnorm(1000)
```

如果调用 `knitr::purl("purl.Rmd")`，它将生成以下 R 脚本（默认文件名为 `purl.R`）：

```
##' --- simple, echo=TRUE--------------------------------
1 + 1
```

上述 R 脚本在注释中包含了代码块选项。如果你想要纯 R 代码，可以调用 `knitr::purl()` 并设置参数 `documentation = 0`，这将生成以下 R 脚本：

```
1 + 1
```

如果你想保留所有文本，可以使用参数 `documentation = 2`，这将生成以下 R 脚本：

```
#' ---
```

```
#' title: Use 'purl()' to extract R code
#' ---
#'
#' The function 'knitr::purl()' extracts R code chunks from
#' a **knitr** document and save the code to an R script.
#'
#' Below is a simple chunk:
#'
## ---- simple, echo=TRUE------------------------------------------------
1 + 1
#'
#'
#' Inline R expressions like 'r 2 * pi' are ignored by default.
#'
#' If you do not want certain code chunks to be extracted,
#' you can set the chunk option 'purl = FALSE', e.g.,
#'
```

请注意，选项为 `purl = FALSE` 的代码块将在 R 脚本中被排除。

默认情况下，内联 R 表达式会被忽略。如果你想将它们包含在 R 脚本中，需要在调用 `knitr::purl()` 之前设置全局 R 选项 `options(knitr.purl.inline = TRUE)`。

## 3.5 R Markdown 笔记本

如前所述，R Markdown 权威指南（Xie et al., 2018）第 2.22 节² 中提到，有多种方法可以编译 Rmd 文档。其中一种方法是使用 R Markdown 笔记本，输出格式为 `html_notebook`，例如：

```
---
title: An R Markdown Notebook
output: html_notebook
---
```

在 RStudio 中使用此输出格式时，工具栏上的“编织”按钮将变为“预览”按钮。

使用笔记本的主要优势是，你可以在同一个 R 会话中迭代处理 Rmd 文档。你可以通过点击每个代码块上的绿色箭头按钮一次运行一个代码块，并在编辑器中看到文本或图表输出。当你点击工具栏上的“预览”按钮时，它只会将 Rmd 文档呈现为包含你已执行的所有代码块输出的 HTML 输出文档。“预览”按钮不会执行任何代码块。相比之下，当你使用其他输出格式并点击“编织”按钮时，RStudio 会启动一个新的 R 会话来编译整个文档（因此所有代码块会一次性执行），这通常需要更多时间。

如果你不喜欢 RStudio 在单独运行代码块时默认将代码块输出内联显示的行为，可以从菜单“工具” -> “全局选项” -> “R Markdown”中取消选中“为所有 R Markdown 文档显示内联输出”选项。之后，当你运行一个代码块时，输出将显示在 R 控制台中，而不是在源编辑器内。你也可以在 Rmd 文档的 YAML 元数据中为单个 Rmd 文档设置此选项：

```
editor_options:
chunk_output_type: console
```

² https://bookdown.org/yihui/rmarkdown/compile.html

# 4 文档元素

在本章中，我们介绍了一些可用于自定义或生成 R Markdown 文档元素的技巧和窍门，包括分页符、YAML 元数据、节标题、引用、交叉引用、公式、动画、交互式图表、图表和注释。

## 4.1 插入分页符

当你想要分页时，可以在文档中插入命令 `\newpage`。它是一个 LaTeX 命令，但 **rmarkdown** 包能够为 LaTeX 输出格式以及包括 HTML、¹ Word 和 ODT 在内的少数非 LaTeX 输出格式识别它。例如：

```
---
title: Breaking pages
output:
  pdf_document: default
  word_document: default
  html_document: default
  odt_document: default
---
# The first section
\newpage
# The second section
```

¹ 对于 HTML 输出，分页符仅在打印 HTML 页面时才有意义，否则你将看不到分页符，因为 HTML 页面只是一个单一的连续页面。

此功能基于 Pandoc 的 Lua 过滤器（参见第 4.20 节）。对于感兴趣的人



在该技术中，你可以查看此包的 vignette：

```
vignette("lua-filters", package = "rmarkdown")
```

## 4.2 动态设置文档标题

你可以在 Rmd 文档的任何位置使用内联 R 代码（参见第 3.1 节），包括 YAML 元数据部分。这意味着某些 YAML 元数据可以通过内联 R 代码动态生成，例如文档标题。例如：

```
---
title: "An analysis of 'r nrow(mtcars)' cars"
---
```

如果你的标题取决于文档后面创建的 R 变量，你可以在后面的 YAML 部分中添加 title 字段，例如：

```
---
author: "Smart Analyst"
output: pdf_document
---

I just tried really hard to calculate our market share:

```{r}
share <- runif(1)
```

---
title: "Our market share is `r round(100 * share, 2)'% now!"
---

I feel `r if(share < 0.8) "happy" else "sad"` about it.
```

在上面的示例中，我们在创建变量 share 后添加了文档标题。在这种情况下，标题有效，因为 Pandoc 可以读取文档中的任意数量的 YAML 部分（并合并它们）。

你还可以从参数化报告中的参数动态生成标题或任何 YAML 字段（参见第 17.4 节），例如：

```
---
title: "'r params$doc_title/'"
author: "Smart Analyst"
params:
doc_title: "The Default Title"
---
```

将标题作为动态参数，你可以轻松生成一批标题不同的报告。

本节以标题为例，但该思路可应用于 YAML 部分中的任何元数据字段。

## 4.3 在 R 代码中访问文档元数据

编译 Rmd 文档时，YAML 部分中的所有元数据都将存储在列表对象 rmarkdown::metadata 中。例如，rmarkdown::metadata$title 会给你文档的标题。你可以在 R 代码中使用此元数据对象，因此无需对 YAML 元数据中已提供的信息进行硬编码。例如，在 Rmd 文档中使用 **blastula** 包（Iannone 和 Cheng，2020）发送电子邮件时，你可以将文档标题用作电子邮件主题，并从 author 字段获取发件人信息：

```
---
title: An important report
author: John Doe
email: john@example.com
---
We have done an important analysis, and want to email the results.
```{r}
library(rmarkdown)
library(blastula)
smtp_send(
  ...
  from = setNames(metadata$email, metadata$author),
  subject = metadata$title
)
```

## 4.4 未编号的章节

大多数输出格式都支持 number_sections 选项，如果设置为 true，则可用于启用章节编号，例如：

```
output:
html_document:
number_sections: true
pdf_document:
number_sections: true
```

如果在 number_sections 选项为 true 时希望某个章节未编号，可以在章节标题后添加 {-}，例如：

```
# This section is unnumbered {-}
```

同样，你也可以使用 {.unnumbered}。你还可以向标题添加其他属性，例如 {.unnumbered #section-id}。有关更多信息，请参见 https://pandoc.org/MANUAL.html#extension-header_attributes。

未编号的章节通常用于提供关于写作的额外信息。例如，在本书中，“前言”和“关于作者”章节是未编号的，因为它们不属于本书的正文。如图 4.1 所示，实际正文从这两个未编号章节之后开始，书籍正文中的章节都有编号。

| 项目 | 页码 |
|---|---|
| 前言 | xxi |
| 关于作者 | xxix |
| 1 安装 | 1 |
| 1.1 使用未与 RStudio IDE 捆绑的 Pandoc 版本 | 1 |
| 1.2 为 PDF 报告安装 LaTeX | 3 |
| 1.3 安装缺失的 LaTeX 包 | 4 |
| 2 基础 | 7 |
| 2.1 R Markdown 流程 | 7 |
| 2.2 代码块和内联 R 代码 | 9 |

图 4.1：本书目录的截图，用于展示编号和未编号的章节。

章节编号是递增的。如果在编号章节后插入一个未编号章节，然后再开始另一个编号章节，章节编号将继续递增。

## 4.5 参考文献和引用

有关在输出文档中包含参考文献的概述，你可以参阅 Xie (2016) 的第 2.8 节²。基本用法要求我们在 YAML 中使用 bibliography 元数据字段指定参考文献文件。例如：

```
---
output: html_document
bibliography: references.bib
---
```

其中 BibTeX 数据库是一个带有 *.bib 扩展名的纯文本文件，包含如下条目的参考文献：

```
@Manual{R-base,
title = {R: A Language and Environment for Statistical Computing},
author = {{R Core Team}},
organization = {R Foundation for Statistical Computing},
address = {Vienna, Austria},
year = {2019},
url = {https://www.R-project.org},
}
```

可以在文档中直接使用 @key 语法引用条目，其中 key 是条目第一行中的引用键，例如 @R-base。要将引用放在括号中，请使用 [@key]。要引用多个条目，请用分号分隔键，例如 [@key-1; @key-2; @key-3]。要抑制作者提及，请在 @ 之前添加减号，例如 [-@R-base]。

### 4.5.1 更改引用样式

默认情况下，Pandoc 将为引用和参考文献使用 Chicago 作者-日期格式。要使用其他样式，你需要在 csl 元数据字段中指定一个 CSL（引用样式语言）文件，例如：

```
---
output: html_document
bibliography: references.bib
csl: biomed-central.csl
---
```

要查找所需的格式，我们建议使用 Zotero 样式库³，它可以轻松搜索和下载所需的样式。

CSL 文件可以进行调整以满足自定义格式要求。例如，我们可以更改在使用“et al.”缩写作者之前所需的作者数量。这可以通过使用可视化编辑器（例如 https://editor.citationstyles.org 上提供的编辑器）来简化。

### 4.5.2 将条目添加到参考文献中而不引用它

默认情况下，参考文献只会显示文档中直接引用的条目。如果你想在参考文献中包含条目，但不在正文中实际引用它们，可以定义一个虚拟的 nocite 元数据字段并将引用放在那里。

```
---
nocite: |
  @item1, @item2
---
```

### 4.5.3 将所有条目添加到参考文献中

如果我们不希望在参考文献中明确列出所有条目，但仍希望在参考文献中显示它们，可以使用以下语法：

```
---
nocite: '@*'
---
```

这将强制在参考文献中显示所有条目。

### 4.5.4 在参考文献后包含附录（*）

默认情况下，参考文献出现在文档的末尾。但是，有些情况下我们希望在参考文献后放置额外文本，最典型的是如果我们希望在文档中包含附录。我们可以通过使用 `<div id="refs"></div>` 强制参考文献的位置，如下所示：

```
# References
<div id="refs"></div>
# Appendix
```

虽然 <div> 是 HTML 标签，但此方法也适用于 PDF 等其他输出格式。

我们可以通过使用 **bookdown** 包（Xie, 2020c）进一步改进这一点，它允许你在开始附录之前插入一个特殊标题⁴ # (APPENDIX) Appendix {-}，例如：

```
# References
<div id="refs"></div>
# (APPENDIX) Appendix {-}
# More information
This will be Appendix A.
# One more thing
This will be Appendix B.
```

附录的编号样式将在 LaTeX/PDF 和 HTML 输出中自动更改（通常采用 A、A.1、A.2、B、B.1 等形式）。

## 4.6 生成 R 包引用

要引用 R 包，可以使用 base R 中的 citation() 函数。如果要为 BibTeX 生成引用条目，可以将 citation() 返回的对象传递给 toBibtex()，例如：

```
toBibtex(citation("xaringan"))
```

citation("xaringan") 中的警告：包 'xaringan' 的 DESCRIPTION 文件中没有日期字段
citation("xaringan") 中的警告：无法从包 'xaringan' 的 DESCRIPTION 文件中确定年份

⁴ https://bookdown.org/yihui/bookdown/markdown-extensions-by-bookdown.html#special-headers

```
@Manual{,
  title = {xaringan: Presentation Ninja},
  author = {Yihui Xie},
  note = {R package version 0.16.1},
  url = {https://github.com/yihui/xaringan},
}
```





要使用由 toBibtex() 生成的引用条目，必须将输出复制到 .bib 文件中，并添加引用键（例如，将 @Manual{, 改为 @Manual{R-xaringan, ）。这可以通过函数 knitr::write_bib() 自动化，该函数将引用条目生成到文件并自动添加键，例如，

```
knitr::write_bib(c(.packages()), "packages.bib")
```

第一个参数应为包名称的字符向量，第二个参数是 .bib 文件的路径。在上述示例中，.packages() 返回当前 R 会话中加载的所有包的名称。这确保所有正在使用的包都会将其引用条目写入 .bib 文件。当这些包中的任何一个更新时（例如，包的作者、标题、年份或版本发生更改），write_bib() 可以自动更新 .bib 文件。

引用条目有两种可能的类型。一种类型是从包的 DESCRIPTION 文件生成的，另一种类型是从包的 CITATION 文件生成的（如果提供）。对于前一种类型，引用键的形式为 R-pkgname，其中 pkgname 是包名称（例如，R-knitr）。对于后一种类型，键是通过连接包名称和出版年份创建的（例如，knitr2015）。如果同一年有多个条目，将添加字母后缀，例如，knitr2015a 和 knitr2015b。前一种类型通常用于引用包本身（即软件），而后一种类型通常由与包相关的出版物组成，例如期刊论文或书籍。

```
@Manual{R-knitr,
  title = {knitr: A General-Purpose Package for Dynamic Report},
  author = {Yihui Xie},
  note = {R package version 1.29.4},
  url = {https://yihui.org/knitr/},
  year = {2020},
}
@Manual{R-rmarkdown,
  title = {rmarkdown: Dynamic Documents for R},
  author = {JJ Allaire and Yihui Xie and Jonathan McPherson and Javier
    Luraschi and Kevin Ushey and Aron Atkins and Hadley Wickham and Joe
    Cheng and Winston Chang and Richard Iannone},
  note = {R package version 2.3.2},
  url = {https://github.com/rstudio/rmarkdown},
  year = {2020},
}
```

```
@Book{knitr2015,
  title = {Dynamic Documents with {R} and knitr},
  author = {Yihui Xie},
  publisher = {Chapman and Hall/CRC},
  address = {Boca Raton, Florida},
  year = {2015},
  edition = {2nd},
  note = {ISBN 978-1498716963},
  url = {https://yihui.org/knitr/},
}
@InCollection{knitr2014,
  booktitle = {Implementing Reproducible Computational Research},
  editor = {Victoria Stodden and Friedrich Leisch and Roger D. Peng},
  title = {knitr: A Comprehensive Tool for Reproducible Research in {R}},
  author = {Yihui Xie},
  publisher = {Chapman and Hall/CRC},
  year = {2014},
  note = {ISBN 978-1466561595},
  url = {http://www.crcpress.com/product/isbn/9781466561595},
}
@Book{rmarkdown2018,
  title = {R Markdown: The Definitive Guide},
  author = {Yihui Xie and J. J. Allaire and Garrett Grolemund},
  publisher = {Chapman and Hall/CRC},
  address = {Boca Raton, Florida},
  year = {2018},
  note = {ISBN 9781138359338},
  url = {https://bookdown.org/yihui/rmarkdown},
}
```

如果没有文件路径参数，knitr::write_bib() 会将引用条目写入 R 控制台，如上述示例所示。

请注意，write_bib() 旨在覆盖现有的参考文献文件。如果要手动将其他条目添加到参考文献中，建议创建第二个 .bib 文件并在 YAML 字段 bibliography 中引用它，例如，

```
---
bibliography: [packages.bib, references.bib]
---
```{r, include=FALSE}
knitr::write_bib(file = 'packages.bib')
```
```

在上述示例中，packages.bib 是自动生成的，您不应手动更改它。所有其他引用条目都可以手动写入 references.bib。

以上我们只介绍了一种生成 R 包引用的方法。要为其他类型的文献动态生成引用，您可以查看 **knitcitations** 包（Boettiger, 2019）。

## 4.7 文档内的交叉引用

交叉引用是引导读者浏览文档的有用方法，并且可以在 R Markdown 中自动完成。虽然这在 **bookdown** 书的第 2 章^5 中已有说明，但我们下面将简要总结。

要使用交叉引用，您需要：

- 一个 **bookdown** 输出格式：交叉引用并未直接在基础 **rmarkdown** 包中提供，而是作为 **bookdown** (Xie, zozoc) 的扩展提供。因此，我们必须在 YAML 输出字段中使用来自 **bookdown** 的输出格式（例如，html_document2、pdf_document2 和 word_document2 等）。
- 图表（或表格）的标题：没有标题的图表将直接作为图像包含，因此不会成为带编号的图表。
- 一个带标签的代码块：这提供了引用块生成的图表的标识符。

满足这些条件后，我们可以在文本中使用语法 \@ref(type:label) 进行交叉引用，其中 label 是块标签，type 是被引用的环境（例如 tab、fig 或 eqn）。下面提供了一个示例：

````
title: Cross-referencing figures, tables, and equations
author: Generated by bookdown
output:
  bookdown::html_document2: default
  bookdown::pdf_document2: default
See Figure \@ref(fig:cars-plot).
```{r cars-plot, fig.cap="The cars data.", echo=FALSE}
par(mar = c(4, 4, .2, .1))
plot(cars) # a scatterplot
```
Also see Equation \@ref(eq:mean).
\begin{equation}
\bar{X} = \frac{\sum_{i=1}^n X_i}{n} (\#eq:mean)
\end{equation}
````

````
And see Table \@ref(tab:mtcars).
```{r mtcars, echo=FALSE}
knitr::kable(mtcars[1:5, 1:5], caption = "The mtcars data.")
```
````

5 https://bookdown.org/yihui/bookdown/components.html

本文档的输出显示在图 4.2 中。

您还可以交叉引用方程、定理和节标题。这些类型的引用在 bookdown 书的第 2.2 节和第 2.6 节中有进一步说明。

## 4.8 自动更新日期

如果希望 Rmd 文档编译时的日期反映在输出报告中，可以在 YAML 的 date 字段中添加一个内联 R 表达式，并使用 Sys.Date() 或 Sys.time() 函数获取当前日期，例如，

```
date: "'r Sys.Date()'"
```

您可能希望指定所需的日期或日期时间格式，以使其更易于人类阅读，例如，

```
date: "'r format(Sys.time(), "%d %B, %Y")'"
```

每次编译文档时，这都会动态生成日期，例如，14 August, 2020。如果希望自定义日期格式，可以通过提供自己的格式字符串来更改时间格式。以下是一些示例：

## 图表、表格和方程的交叉引用

由 bookdown 生成

参见图 1。

![](img/50df2e4cd922aed887181e4d3351916e_64_0.png)

图 1：汽车数据。

另请参见方程 (1)。

```
\(\bar{X} = \frac{\sum_{i=1}^n X_i}{n}\) (1)
```

另请参见表 1。

表 1：mtcars 数据。

| | mpg | cyl | disp | hp | drat |
|---|---|---|---|---|---|
| Mazda RX4 | 21.0 | 6 | 160 | 110 | 3.90 |
| Mazda RX4 Wag | 21.0 | 6 | 160 | 110 | 3.90 |
| Datsun 710 | 22.8 | 4 | 108 | 93 | 3.85 |
| Hornet 4 Drive | 21.4 | 6 | 258 | 110 | 3.08 |
| Hornet Sportabout | 18.7 | 8 | 360 | 175 | 3.15 |

### 图 4.2：R Markdown 文档内交叉引用示例。

### 表 4.1：R 中的日期和时间格式。

| 代码含义 | 代码 | 含义 |
| :--- | :--- | :--- |
| %a 缩写的星期 | %A | 全称星期 |
| %b 缩写的月份 | %B | 全称月份 |
| %c 特定区域设置的日期和时间 | %d | 十进制日期 |
| %H 十进制小时（24 小时制） | %I | 十进制小时（12 小时制） |
| %j 年的十进制天数 | %m | 十进制月份 |
| %M 十进制分钟 | %p | 特定区域设置的 AM/PM |
| %S 十进制秒 | %U | 年的十进制周数（从周日开始） |
| %w 十进制星期（0=周日） | %W | 年的十进制周数（从周一开始） |
| %x 特定区域设置的日期 | %X | 特定区域设置的时间 |
| %y 2 位年份 | %Y | 4 位年份 |
| %z 相对于 GMT 的偏移量 | %Z | 时区（字符） |

- %B %Y: 2020年8月
- %d/%m/%y: 14/08/20
- %a/%d/%b: 周五 14 8月

POSIXct 格式的完整表格显示在表 4.1 中。

最后，您可能还希望在日期旁包含一些说明性文本。可以在 R 代码之前添加任何文本，例如“最后编译于”，如下所示：

```
date: "Last compiled on 'r format(Sys.time(), "%d %B, %Y")'"
```

## 4.9 文档中的多个作者

可以通过多种方式在 YAML 前置元数据中向 R Markdown 文档添加多个作者。如果只想将它们列在同一行上，可以向文档提供一个单个字符串，例如，

```
---
title: "Untitled"
author: "John Doe, Jane Doe"
```




---
```

或者，如果我们希望每个条目各自占一行，可以向 YAML 字段提供一个条目列表。如果你希望为每位作者包含更多信息（例如电子邮件地址或机构），这会很有用，例如，

```
author:
- John Doe, Institution One
- Jane Doe, Institution Two
```

我们可以使用 Markdown 语法 [^] 向文档添加脚注中的附加信息。如果你希望为每位作者包含扩展信息（例如提供联系电子邮件和地址），这可能更有用。具体行为将取决于输出格式：

```
author:
- John Doe [Institution One, john@example.org]
- Jane Doe [Institution Two, jane@example.org]
```

某些 R Markdown 模板允许你直接在 YAML 中指定其他参数。例如，Distill⁶ 输出格式允许指定 url1、affiliation 和 affiliation_url。安装 **distill** 包（Allaire et al., 2020a）后：

6 https://rstudio.github.io/distill/

```
install.packages("distill")
```

你可以使用带有详细作者信息的 Distill 格式，例如，

```
title: "Distill for R Markdown"
author:
- name: "JJ Allaire"
url: https://github.com/jjallaire
affiliation: RStudio
affiliation_url: https://www.rstudio.com
output: distill::distill_article
---
```

## 4.10 带编号的图片标题

我们可以使用 **bookdown**（Xie, xozoc）输出格式为图片标题添加图片编号。以下是一个示例：

```
---
output: bookdown::html_document2
---
```

```{r cars, fig.cap = "An amazing plot"}
plot(cars)
```
```{r mtcars, fig.cap = "Another amazing plot"}
plot(mpg ~ hp, mtcars)
```

第 4.7 节演示了这对表格和公式等其他元素的工作原理，以及如何在文本中交叉引用带编号的元素。除了 html_document2，还有几个用于其他输出格式的类似函数，例如 pdf_document2 和 word_document2。

你也可以将此功能添加到 **bookdown** 之外的 R Markdown 输出格式中。关键是将这些格式用作 **bookdown** 输出格式的“基础格式”。例如，要在 rticles::jss_article 格式中对图片进行编号和交叉引用，可以使用：

```
output:
bookdown::pdf_book:
base_format: rticles::jss_article
```

请阅读 **bookdown** 输出格式函数的帮助页面，查看它们是否具有 base_format 参数（例如，?bookdown::html_document2）。

## 4.11 将单词组合为逗号分隔的短语

当你想要输出一个人类可读的字符向量时（例如，x <- c("apple", "banana", "cherry")），你可能不希望得到类似 [1] "apple" "banana" "cherry" 的内容，这是在 R 中打印向量的常规方式。相反，你可能希望得到一个字符串 "apple, banana, and cherry"。有一个基础 R 函数 paste()，你可以用它将字符向量连接成一个字符串，例如，paste(x, collapse = ', ')，输出将是 "apple, banana, cherry"。问题在于 (1) 缺少连词 "and"，以及 (2) 当向量仅包含两个元素时，不应使用逗号（例如，输出应为 "apple and banana" 而非 "apple, banana"）。

函数 knitr::combine_words() 可用于将单词组合成短语，无论字符向量的长度如何。基本上，对于单个单词，它将直接返回该单词；对于两个单词 A 和 B，它返回 "A and B"；对于三个或更多单词，它返回 "A, B, C,..., Y, and z"。该函数还有一些可自定义输出的参数。例如，如果你想将单词放在一对反引号中输出，可以使用 knitr::combine_words(x, before = "`", after = "`")。以下是使用不同参数的更多示例，如果此处输出中任何参数的含义不清楚，请参阅帮助页面 ?knitr::combine_words：

```
v <- c("apple", "banana", "cherry")
knitr::combine_words(v)
## apple, banana, and cherry
knitr::combine_words(v, before = "'", after = "'")
## 'apple', 'banana', and 'cherry'
knitr::combine_words(v, and = "")
## apple, banana, cherry
knitr::combine_words(v, sep = " / ", and = "")
## apple / banana / cherry
knitr::combine_words(v[1]) # a single word
## apple
knitr::combine_words(v[1:2]) # two words
## apple and banana
knitr::combine_words(LETTERS[1:5])
## A, B, C, D, and E
```

当此函数用于内联 R 表达式时尤其方便，例如，

```
This morning we had `r knitr::combine_words(v)` for breakfast.
```

## 4.12 保留大量换行符

Markdown 用户可能会惊讶地发现，空白字符（包括换行符）通常是无意义的，除非它们用于逐字环境（代码块）。两个或多个空格等同于一个空格，换行符等同于一个空格。如果你之前使用过 LaTeX 或 HTML，可能不会感到惊讶，因为这些语言中的规则是相同的。

在 Markdown 中，我们通常使用空行来分隔段落等元素。要在不引入新段落的情况下换行，必须使用两个尾随空格。有时你可能希望多次换行，尤其是在书写或引用诗歌或歌词时。手动在每行后添加两个空格是一项乏味的任务。函数 blogdown:::quote_poem() 可以自动完成此任务，例如，

```
blogdown:::quote_poem(c("This line", "should be", "broken."))
## [1] ">"
This line \nshould be \nbroken."
```

如果你使用 RStudio IDE 并安装了 **blogdown** 包（Xie, 2020b），可以选择要保留换行符的文本，然后单击工具栏下拉菜单 “Addins” 中的 RStudio 插件 “Quote Poem”。例如，以下文本（在围栏代码块中）不包含尾随空格：

```
Like Barley Bending
Like barley bending
In low fields by the sea,
Singing in hard wind
Ceaselessly;
Like barley bending
And rising again,
So would I, unbroken,
Rise from pain;
So would I softly,
Day long, night long,
Change my sorrow
Into song.
--- Sara Teasdale
```

选择上述诗歌并单击 RStudio 插件 “Quote Poem” 后，输出将为：

# 像大麦弯曲

> > 像大麦弯曲
> > 在海边低洼的田野中，
> > 在狂风中歌唱
> > 不停地；
> >
> > 像大麦弯曲
> > 并再次升起，
> > 我愿如此，不屈不挠，
> > 从痛苦中升起；
> > 我愿如此轻柔，
> > 日复一日，夜复一夜，
> > 将我的悲伤
> > 化为歌曲。
> >
> > --Sara Teasdale

有些用户可能会问：“既然围栏代码块保留空白字符，为什么不把诗歌放在代码块中？”代码可以富有诗意，但诗歌不是代码。请不要过度沉迷于编程...

## 4.13 将模型转换为方程

由 Daniel Anderson 等人开发的 **equatiomatic** 包（https://github.com/datalorax/equatiomatic）提供了一种方便且自动的方式，以显示 R 中拟合模型对应的方程。撰写本文时，该包在 GitHub 上仍然非常新，其 API 在可能的未来 CRAN 发布之前可能会发生重大变化，因此我们仅展示以下几个简短示例：

```
fit <- lm(mpg ~ cyl + disp, mtcars)
# show the theoretical model
equatiomatic::extract_eq(fit)
```

mpg = \alpha + \beta_1(cyl) + \beta_2 (disp) + \epsilon

```r
# display the actual coefficients
equatiomatic::extract_eq(fit, use_coefs = TRUE)
```

mpg = 34.66 - 1.59(cyl) - 0.02(disp) + \epsilon

要显示实际的数学方程，你需要块选项 results = "asis"（有关此选项的含义，请参见第 11.11 节），否则方程将作为普通文本输出显示。

如果你有兴趣了解更多信息，请阅读文档并在 GitHub 上关注该包的开发。

## 4.14 从多个 R 图表创建动画

当你在代码块中生成一系列图表时，可以将它们合并为一个动画。如果输出格式是 HTML，这很容易实现——你只需安装 gifski 包（Ooms, 2018）并设置块选项 animation.hook = "gifski"。图 4.3 显示了从以下代码块创建的一个简单的 “Pac-man” 动画：

```{r, animation.hook="gifski"}
for (i in 1:2) {
  pie(c(i %% 6), col = c('red', 'yellow'), labels = NA)
}
```



![](img/50df2e4cd922aed887181e4d3351916e_72_0.png)

图 4.3：一个吃豆人动画。

该动画的图像格式是 GIF，这种格式非常适合 HTML 输出，但在 LaTeX 中直接支持 GIF 并不简单。这就是为什么如果你阅读的是本书的 PDF 或印刷版，在图 4.3 中只能看到两个静态图像帧。如果你阅读本书的在线版，就会看到真正的动画。

动画可以在 PDF 中工作，但有两个前提条件。第一，你必须加载 LaTeX 包 animate[^7]（如何加载见第 6.4 节）。第二，你只能使用 Acrobat Reader 查看动画。然后代码块选项 `fig.show = "animate"` 将使用 animate 包创建动画。下面是一个示例：

[^7]: https://ctan.org/pkg/animate

````markdown
---
title: Animations in PDF
output:
  pdf_document:
    extra_dependencies: animate
---
The animation below can only be viewed in Acrobat Reader.
```{r, fig.show='animate'}
for (i in 1:2) {
  pie(c(i %% 2, 6), col = c('red', 'yellow'), labels = NA)
}
```
````

动画中图像帧之间的时间间隔可以通过代码块选项 `interval` 设置。默认情况下，`interval = 1`（即一秒）。

R 包 animation（Xie, 2018）包含几个动画示例，用于说明统计计算中的方法和思想。gganimate 包（Pedersen and Robinson, 2020）允许我们基于 ggplot2（Wickham et al., 2019）创建平滑动画。这两个包都可以与 R Markdown 配合使用。

## 4.15 创建图表

有许多独立的程序（例如 Graphviz）可用于生成图表和流程图，但在 Rmd 文档的 R 代码块中直接管理它们可能更容易。

虽然 R 有多个不同的可用包，但我们只会简要介绍 DiagrammeR 包（Iannone, 2020），并在最后提及其他包。你可以在 https://rich-iannone.github.io/DiagrammeR/ 找到 DiagrammeR 的完整文档。在本节中，我们将介绍基本用法，以及如何在图表中使用 R 代码。

### 4.15.1 基本图表

DiagrammeR 提供了为多种不同绘图语言构建图的方法。我们将在本节展示一个 Graphviz 示例，但你也可以使用纯 R 代码配合 DiagrammeR 创建图和图表。

RStudio IDE 原生支持 Graphviz（`.gv`）和 mermaid（`.mmd`）文件。在 RStudio 中编辑这些类型的文件具有语法高亮的优势。RStudio 还允许你通过点击工具栏上的“预览”按钮来预览图表。图 4.4 是一个简单的流程图示例，其中四个矩形代表四个步骤，由下面的代码生成：

```r
DiagrammeR::grViz("digraph {
  graph [layout = dot, rankdir = TB]

  node [shape = rectangle]
  rec1 [label = 'Step 1. Wake up']
  rec2 [label = 'Step 2. Write code']
  rec3 [label = 'Step 3. ???']
  rec4 [label = 'Step 4. PROFIT!']

  # edge definitions with the node IDs
  rec1 -> rec2 -> rec3 -> rec4
}",
height = 500)
```

有大量控件可用于定义节点形状、颜色、线条类型，并添加额外参数。

### 4.15.2 向图中添加参数

Graphviz 替换允许将 R 表达式混入 Graphviz 图规范中，而不会牺牲可读性。如果你用 `@@` 指定替换，必须确保该替换有有效的 R 表达式。这些表达式放在脚注中，并且它们的求值结果必须是 R 向量对象。`@@` 表示法后面紧跟一个数字，该数字应对应 R 表达式脚注的编号。图 4.5 展示了在图表中嵌入并求值 R 代码的示例。

[^8]: 根据你的背景，本节对 DiagrammeR 的介绍可能带有偏向性。如果你对这个包感兴趣，请参阅其官方文档。

第 1 步：醒来

第 2 步：写代码

第 3 步：？？？

第 4 步：获利！

图 4.4：展示程序员白日梦的图表。

```r
DiagrammeR::grViz("
digraph graph2 {

  graph [layout = dot, rankdir = LR]

  # node definitions with substituted label text
  node [shape = oval]
  a [label = '@@1']
  b [label = '@@2']
  c [label = '@@3']
  d [label = '@@4']

  a -> b -> c -> d
}
[1]: names(iris)[1]
[2]: names(iris)[2]
[3]: names(iris)[3]
[4]: names(iris)[4]
",
height = 100)
```

![](img/50df2e4cd922aed887181e4d3351916e_76_0.png)

图 4.5：使用来自 R 的参数输入的图表。

### 4.15.3 用于制作图表的其他包

你也可以查看以下用于创建图表的包：**nomnoml**（Luraschi et al., 2020）、**diagram**（Soetaert, 2017）、**dagitty**（Textor and van der Zander, 2016）、**ggdag**（Barrett, 2020）和 **plantuml**（https://github.com/rkrug/plantuml）。

## 4.16 转义特殊字符

有些字符在 Markdown 语法中有特殊含义。如果你想原样保留这些字符，就必须对它们进行转义。例如，一对下划线包围文本通常会使文本变为斜体。如果你想保留原样的下划线而不是斜体文本，就需要转义这些下划线。转义特殊字符的方法是在它前面加一个反斜杠，例如，我这里不想要 \_斜体文本\_。同样，如果 # 并不表示章节标题，你可以写 \# 这不是标题。

正如第 4.12 节所述，一连串空白字符会被渲染为单个常规空格。如果你想按字面渲染一连串空格，就需要对每个空格进行转义，例如，保持 social\ \ distance。当一个空格被转义后，它会转换为“不换行空格”，这意味着该行不会在这个空格处换行，例如，Mr.\ Dervieux。

## 4.17 注释掉文本

在源文档中注释掉文本很有用，这些文本不会显示在最终输出文档中。为此，我们可以使用 HTML 语法 `<!-- your comment -->`。注释不会显示在任何输出格式中。

注释可以跨单行或多行。这对你撰写草稿内容可能很有用。

如果你使用 RStudio，可以使用键盘快捷键 Ctrl + Shift + C（macOS 上为 Command + Shift + C）注释掉一行文本。

## 4.18 在目录中省略标题

如果你不希望某些章节标题包含在目录中，可以给标题添加两个类：unlisted 和 unnumbered。例如：

```markdown
# Section heading {.unlisted.unnumbered}
```

请注意，此功能至少需要 Pandoc 2.10。你可以通过 `rmarkdown::pandoc_version()` 检查 Pandoc 版本。如果版本低于 2.10，可以安装较新版本（见第 1.1 节）。

## 4.19 将所有代码汇总到附录（*）

除非目标读者在阅读报告时对计算细节非常感兴趣，否则你可能不希望报告中显示源代码块。为此，你可以设置代码块选项 `echo = FALSE` 来隐藏源代码，这样读者就不会被用于计算的程序代码分散注意力。然而，为了可重复研究，源代码仍然很重要。有时读者可能希望在读完报告后验证计算的正确性。在这种情况下，一个好的做法是将所有代码块保留在报告正文中，并在文档末尾（例如附录中）显示它们。

有一种简单的方法可以提取文档中的所有代码块，并使用代码块选项 `ref.label` 和函数 `knitr::all_labels()` 将它们合并到一个代码块中，例如：

````markdown
# Appendix: All code for this report
```{r ref.label=knitr::all_labels(), echo=TRUE, eval=FALSE}
```
````

如果你不熟悉代码块选项 `ref.label`，请阅读第 14.1.3 节。

函数 `knitr::all_labels()` 返回文档中所有代码块标签的向量，因此 `ref.label = knitr::all_labels()` 表示将所有源代码块提取到这个代码块中。借助代码块选项 `echo = TRUE`（显示代码）和 `eval = FALSE`（不执行这个特定代码块，因为所有代码之前都已执行过），你可以在一个代码块中显示所有源代码的副本。

由于 `ref.label` 可以是任意代码块标签组成的字符向量，你当然可以筛选这些标签，以决定在代码附录中显示代码块的子集。下面是一个示例（感谢 Ariel Muldoon），它排除了标签 setup 和 get-labels：

````markdown
```{r get-labels, echo = FALSE}
labs = knitr::all_labels()
labs = setdiff(labs, c("setup", "get-labels"))
```

```{r all-code, ref.label=labs, eval=FALSE}
```
````

你也可以使用 `knitr::all_labels()` 的参数来筛选代码块。例如，你可以使用 `knitr::all_labels(engine == "Rcpp", echo == FALSE)` 获取所有使用 Rcpp 引擎（`engine == "Rcpp"`）且未在文档中显示（`echo = FALSE`）的代码块。如果你想精确控制哪些代码块显示在附录中，可以在某些代码块上使用特殊代码块选项 `appendix = TRUE`，并使用 `ref.label = knitr::all_labels(appendix == TRUE)` 获取这些代码块的标签。

[^9]: https://yihui.org/en/2018/09/code-appendix/

## 4.20 通过 Pandoc Lua 过滤器操作 Markdown（*）

从技术上讲，本节可能稍微进阶，但一旦你了解 Markdown 内容如何被转换为 Pandoc 抽象语法树（AST），你就能用名为 Lua 的编程语言操作任何 Markdown 元素。

基本上，当 Pandoc 读取 Markdown 文件时，内容会被解析为 AST。



Pandoc 允许你使用 Lua 脚本修改此 AST。我们使用以下简单的 Markdown 文件（名为 ast.md）来展示 AST 的含义：

```markdown
## Section One

Hello world!
```

此文件包含一个标题和一个段落。在 Pandoc 解析此内容后，如果我们将文件转换为 JSON 格式，R 用户可能更容易理解生成的 AST：

```
pandoc -f markdown -t json -o ast.json ast.md
```

然后将 JSON 文件读入 R，并打印出数据结构。

当你这样做时，你会看到 Markdown 内容被表示为一个递归列表。其结构打印如下。标签 t 代表“type”，c 代表“content”。以标题为例。其类型是“Header”，其内容有三个子元素：标题级别（2）、属性（例如 ID 为 section-one）和文本内容。

```
xfun::tree(
  jsonlite::fromJSON('ast.json', simplifyVector = FALSE)
)
```

```
List of 3
 $-blocks:  List of 2
 | |-:List of 2
 | | | |-t: chr "Header"
 | | | |-c:List of 3
 | | | | |-: int 2
 | | | | |-:List of 3
 | | | | | | |-: chr "section-one"
 | | | | | | |-: list()
 | | | | :-: list()
 | | | |:-List of 3
 | | | | |:-List of 2
 | | | | | |-t: chr "Str"
 | | | | | |-c: chr "Section"
 | | | | |:-List of 1
 | | | | | |-t: chr "Space"
 | | | | |:-List of 2
 | | | | | |-t: chr "Str"
 | | | | | |-c: chr "One"
 | | |:-List of 2
 | | | |-t: chr "Para"
 | | | |-c:List of 3
 | | | | |:-List of 2
 | | | | | |-t: chr "Str"
 | | | | | |-c: chr "Hello"
 | | | | |:-List of 1
 | | | | | |-t: chr "Space"
 | | | |:-List of 2
 | | | | |-t: chr "Str"
 | | | | |-: chr "world!"
|-pandoc-api-version:List of 2
| |-: int 1
| |-: int 21
|-meta: Named list()
```

了解 AST 之后，你可以使用 Lua 编程语言修改它。Pandoc 内置了 Lua 解释器，因此你不需要安装额外工具。这些 Lua 脚本被称为 Pandoc 的“Lua 过滤器”。接下来我们给出一个快速示例：将标题级别提高一级，例如，将 2 级标题转换为 1 级标题。当文档的顶级标题是 2 级标题，但你希望改为从 1 级标题开始时，这可能很有用。

首先，我们创建一个名为 raise-header.lua 的 Lua 脚本文件，其中包含一个名为 Header 的函数，表示我们想要修改类型为“Header”的元素（通常，你可以使用类型名作为函数名来处理某一类型的元素）：

```
function Header(el)
  -- The header level can be accessed via the attribute 'level'
  -- of the element. See the Pandoc documentation later.
  if (el.level <= 1) then
    error("I don't know how to raise the level of h1")
  end
  el.level = el.level - 1
  return el
end
```

然后我们可以通过参数 --lua-filter 将此脚本传递给 Pandoc，例如：

```
pandoc -t markdown --atx-headers \
  --lua-filter=raise-header.lua ast.md
```

```
# Section One

Hello world!
```

你可以看到，我们已经成功地将 `## Section One` 转换为 `# Section One`。你可能觉得这个示例微不足道，并想知道为什么不用正则表达式简单地将 `##` 替换为 `#`，就像这样：

```
gsub("##", "#", readLines("ast.md"))
```

通常，用正则表达式操作结构化文档并不稳健，因为几乎总是存在例外，例如，如果 `##` 在 R 代码中表示注释怎么办？

AST 为你提供结构化数据，因此你可以确定自己正在修改预期的元素。

Pandoc 在 https://pandoc.org/lua-filters.html 上有关于 Lua 过滤器的详尽文档，你可以在那里找到大量示例。你还可以在 GitHub 仓库 https://github.com/pandoc/lua-filters 中找到一些社区编写的过滤器。

在 R Markdown 世界中，下面是一个不完整的包列表，这些包使用了 Lua 过滤器（通常它们位于 inst/ 目录中）：

- rmarkdown 包（https://github.com/rstudio/rmarkdown）包含插入分页符（见第 4.1 节）和生成自定义块（见第 9.6 节）的过滤器。
- pagedown 包（Xie et al., 2020b）包含有助于在 HTML 页面上实现脚注和插图目录的过滤器。
- govdown 包（Garmonsway, 2020）包含将 Pandoc 的围栏 Div 转换为适当 HTML 标签的过滤器。

你也可以在本书第 5.1.2 节找到一个示例，它展示了如何使用 Lua 过滤器更改文本颜色。

对于不想创建 R 包来分发 Lua 过滤器（像上述包那样）的 R Markdown 用户，你可以将这些 Lua 脚本存储在计算机上的任何位置，并通过 R Markdown 输出格式的 pandoc_args 选项应用它们，例如：

```
output:
  html_document:
    pandoc_args:
      - --lua-filter=raise-header.lua
```

# 格式设置

Markdown 语言的最大优势在于其简洁性，即使对新手来说也非常容易阅读和编写。这是其关键设计原则，正如原始 Markdown 语言创造者所概述的那样：

> Markdown 格式的文档应当能够以纯文本原样发布，
> 而不看起来像是被标签或格式说明标记过。
> —— John Gruber[^1]

然而，这以牺牲定制性为代价。许多典型文字处理器的功能在 Markdown 中不能直接使用，例如：

- 更改一段文本的字体大小；
- 更改某些单词的字体颜色；
- 指定文本对齐方式。

我们让你决定这些功能是否值得你付出努力。在某种程度上，Markdown 反映了斯多葛主义的哲学：“自然世界”由纯文本构成，你不应被对（视觉）愉悦的欲望所控制。无论如何，本章提供了一些技巧，说明如何自定义 R Markdown 文档中元素的外观和样式。

如果你需要回顾 Markdown 语言的基础知识，https://www.rstudio.com/resources/cheatsheets/ 上的 R Markdown 速查表很好地概述了基本语法。

[^1]: http://daringfireball.net/projects/markdown/syntax#philosophy

## 5.1 字体颜色

Markdown 语法没有更改文本颜色的内置方法。我们可以使用 HTML 和 LaTeX 语法来更改文字格式：

- 对于 HTML，我们可以将文本包裹在 `<span>` 标签中，并使用 CSS 设置颜色，例如 `<span style="color: red;">text</span>`。
- 对于 PDF，我们可以使用 LaTeX 命令 `\textcolor{}{}`。这需要 LaTeX 包 xcolor，它包含在 Pandoc 的默认 LaTeX 模板中。

以下是在 PDF 文本中更改颜色的示例：

```
---
output: pdf_document
---
```

玫瑰是 \textcolor{red}{红色}，紫罗兰是 \textcolor{blue}{蓝色}。

在上面的示例中，第一组花括号包含所需的文本颜色，第二组花括号包含应应用该颜色的文本。

如果你想为多种输出格式设计一个 R Markdown 文档，就不应在文档中嵌入原始 HTML 或 LaTeX 代码，因为它们会在其他输出格式中被忽略（例如，LaTeX 代码会在 HTML 输出中被忽略，而 HTML 标签会在 LaTeX 输出中丢失）。接下来，我们提供两种可能的方法来处理这个问题。

### 5.1.1 使用 R 函数编写原始 HTML 或 LaTeX 代码

我们可以编写一个自定义 R 函数，使用 knitr 中的 `is_latex_output()` 和 `is_html_output()` 函数，根据输出格式插入正确的语法，如下所示：

```
colorize <- function(x, color) {
  if (knitr::is_latex_output()) {
    sprintf("\\textcolor{%s}{%s}", color, x)
  } else if (knitr::is_html_output()) {
    sprintf("<span style='color: %s;'>%s</span>", color, x)
  } else x
}
```

然后我们可以在内联 R 表达式 `r colorize("some words in red", "red")` 中使用该代码，这将创建一些红色的文字（如果你阅读的是黑白印刷的本书，你将看不到红色）。

### 5.1.2 使用 Pandoc Lua 过滤器（*）

这种方法对 R 用户来说可能有点高级，因为它涉及另一种编程语言 Lua，但它非常强大——你可以通过 Pandoc 的 Lua 过滤器以编程方式修改 Markdown 元素（见第 4.20 节）。下面是一个完整示例：

```
---
title: "Color text with a Lua filter"
output:
  html_document:
    pandoc_args: ["--lua-filter=color-text.lua"]
  pdf_document:
    pandoc_args: ["--lua-filter=color-text.lua"]
    keep_tex: true
---
```

首先，我们定义一个 Lua 过滤器并将其写入文件 `color-text.lua`。

```
--- {cat, engine.opts = list(file = "color-text.lua")}
function Span(el)
  color = el.attributes['color']
  -- if no color attribute, return unchanged
  if color == nil then return el end

  -- transform to <span style="color: red;"></span>
  if FORMAT:match 'html' then
    -- remove color attributes
    el.attributes['color'] = nil
    -- use style attribute instead
    el.attributes['style'] = 'color: ' .. color .. ';'
    -- return full span element
    return el
  elseif FORMAT:match 'latex' then
    -- remove color attributes
    el.attributes['color'] = nil
    -- encapsulate in latex code
    table.insert(
      el.content, 1,
      pandoc.RawInline('latex', '\\textcolor{' .. color .. '}{')
    )
    table.insert(
      el.content,
      pandoc.RawInline('latex', '}')
    )
    -- returns only span content
    return el.content
  end
end
```


else
  -- for other format return unchanged
  return el
end
end
...

现在我们可以使用带有‘color’属性的方括号内的文本来测试过滤器，例如，
> Roses are [红色且 **加粗**]{color="red"} and
> violets are [蓝色]{color="blue"}.

在此示例中，我们隐式使用了名为 bracketed_spans 的 Pandoc Markdown 扩展，它允许我们编写带有属性的文本，例如，[text] {.class attribute="value"}。在 cat 代码块² 中定义的 Lua 过滤器会在输出格式为 HTML 时将文本放入 <span style="color: ... ">...</span> 中，在输出格式为 LaTeX 时放入 \textcolor{ ... }{ } 中。Lua 过滤器被写入文件 color-text.lua，并通过传递给 Pandoc 的命令行选项 --lua-filter 启用，该选项通过输出格式的 pandoc_args 选项传递。

²如果您不熟悉 cat 代码块，请参见第 15.6 节。我们在此处使用此引擎，以便将代码块方便地写入 .lua 文件，因此我们不必在单独的文件 color-text.lua 中管理 Lua 脚本。如果您不想使用 cat 引擎，可以肯定地复制 Lua 代码并将其保存到单独的文件中，而不是将 Lua 代码嵌入代码块。

与之前的方法相比，使用 Lua 过滤器的优势在于，您仍然可以在方括号内使用 Markdown 语法，而上一节中使用的 R 函数 colorize() 不允许使用 Markdown 语法（例如，colorize(' **bold**') 不会加粗）。

## 5.2 缩进文本

如第 4.12 节所述，Markdown 中的空白字符通常没有意义。Markdown 默认也会忽略用于缩进的空格。但是，在某些情况下，我们可能希望保留缩进，例如，在诗句和地址中。在这些情况下，我们可以使用行块，方法是以竖线 (|) 开头行。换行符和任何前导空格在输出中都将保留。例如：³

```
| When dollars appear it's a sign
| that your code does not quite align
| Ensure that your math
| in xaringan hath
| been placed on a single long line
```

输出为：

> 当美元出现时，这是一个迹象
> 表明你的代码不太对齐
> 确保你的数学
> 在 xaringan 中
> 已放置在单行上

³这是由 Claus Ekstrøm 撰写的短诗 https://yihui.org/en/2018/06/xaringan-math-limerick/。

行在 Markdown 源中可以硬换行。如果续行以空格开头，则上一行的换行符和本行的前导空格将像往常一样被忽略。例如：

```
| Hiring Manager
| School of Ninja,
Hacker's University
| 404 Not Found Road,
Undefined 0x1234, NA
```

输出为：

招聘经理
忍者学校，黑客大学
404未找到路，未定义 0x1234, NA

您可以看到，“忍者学校”后的换行符被忽略了。

## 5.3 控制文本输出宽度

有时从 R 代码打印的文本输出可能太宽。如果输出文档具有固定页面宽度（例如，PDF 文档），文本输出可能会超过页面边距。参见图 5.1 了解示例。

R 全局选项 width 可用于控制某些 R 函数打印的文本输出宽度，如果默认值太大，您可以尝试更小的值。此选项通常表示每行的大致字符数（东亚语言除外）。例如：

```
The output is too wide in this chunk:
```{r}
options(width = 300)
matrix(runif(100), ncol = 20)
```
The output of this chunk looks better:
```{r}
options(width = 60)
matrix(runif(100), ncol = 20)
```
```

并非所有 R 函数都遵循 width 选项。如果此选项不起作用，您唯一的选择可能是换行长文本行。这实际上是 html_document 输出格式的默认行为。如果您使用的 HTML 输出格式不换行长行，您可以应用以下 CSS 代码（有关说明，请参见第 7.1 节）：

```
pre code {
  white-space: pre-wrap;
}
```

对于 PDF 输出，换行更棘手。一个解决方案是使用 LaTeX 宏包 listings，可以通过 Pandoc 参数 --listings 启用。然后您需要为此宏包设置一个选项，设置代码可以从外部 LaTeX 文件中包含（有关操作方法，请参见第 6.1 节），例如，

```
---
output:
  pdf_document:
    pandoc_args: --listings
    includes:
      in_header: preamble.tex
---
```

在 preamble.tex 中，我们设置 listings 宏包的一个选项：

```
\lstset{
  breaklines=true
}
```

如果您不喜欢带有 listings 的代码块的外观，可以在 \lstset{} 中设置其他 listings 选项，例如，您可以使用 basicstyle=\ttfamily 更改字体系列。有关此宏包的更多信息，请参阅其文档：https://ctan.org/pkg/listings。

图 5.1 显示了包含宽文本的默认 pdf_document 输出，该文本超出了页面边距。图 5.2 显示了使用 listings 宏包换行文本时的 PDF 输出。

![](img/50df2e4cd922aed887181e4d3351916e_90_0.png)

图 5.1：文本过宽的普通文本输出。

## 5.4 控制图表/图像大小

在 R 中制作的图表大小可以通过代码块选项 fig.width 和 fig.height（以英寸为单位）控制。等效地，您可以使用 fig.dim 选项指定长度为 2 的数值向量中的宽度和高度，例如，fig.dim = c(8, 6) 表示 fig.width = 8 和 fig.height = 6。这些选项设置图表的物理大小，您可以选择使用代码块选项 out.width 和 out.height 在输出中显示不同的大小，例如，out.width = 50%

您可以使用 listings 宏包换行非常非常非常非常非常非常非常非常非常非常非常非常非常非常非常非常非常非常非常非常非常非常非常非常非常非常非常非常非常非常非常非常非常非常非常非常非常非常非常非常非常非常非常非常非常非常非常非常非常长的文本。

换行源代码：

```
x <- 'This_is_a_very_very_very_very_very_very_very_very_very_very_very_very_very_very_very_very_very_long_string.'
```

换行文本输出：

```
options(width = 200)
```

```
1:100
```

```
## [1] 1 2 3 4 5 6 7 8
9 10 11 12 13 14 15 16 17 18 19
20 21 22 23 24 25 26 27 28 29
30 31 32 33 34 35 36 37 38 39
40 41 42 43 44 45 46 47 48
## [49] 50 51 52 53 54 55 56 57 58 59 60 61 62 63 64 65 66
67 68 69 70 71 72 73 74 75 76
77 78 79 80 81 82 83 84 85 86
87 88 89 90 91 92 93 94 95 96
## [97] 97 98 99 100
```

图 5.2：使用 listings 宏包换行的文本输出。

如果图表或图像不是从 R 代码块生成的，您可以通过两种方式包含它：

- 使用 Markdown 语法 ![caption](path/to/image)。在这种情况下，您可以使用 width 和/或 height 属性设置图像大小，例如，

```
We include an image in the next paragraph:
![A nice image.](foo/bar.png){width=50%}
```

- 在代码块中使用 knitr 函数 knitr::include_graphics()。您可以为此代码块使用 out.width 和 out.height 等代码块选项，例如，

```
We include an external image with the R function:
```

```
```{r, echo=FALSE, out.width="50%", fig.cap="A nice image."}
knitr::include_graphics("foo/bar.png")
```
```

我们在上述示例中使用了宽度 50%，这意味着图像容器宽度的一半（如果图像直接由页面包含而不是页面的子元素，则意味着页面宽度的一半）。如果您知道只想为特定输出格式生成图像，可以使用特定单位。例如，如果输出格式是 HTML，可以使用 300px。

## 5.5 图表对齐

代码块选项 `fig.align` 指定图表的对齐方式。例如，您可以使用 `fig.align = 'center'` 居中图像，或使用 `fig.align = 'right'` 右对齐图像。此选项适用于 HTML 和 LaTeX 输出，但可能不适用于其他输出格式（不幸的是，例如 Word）。它适用于从 R 代码块绘制的图表和通过 `knitr::include_graphics()` 包含的外部图像。

## 5.6 原文代码块

通常我们编写希望由 **knitr** 解析和求值的代码块和内联表达式。但是，如果您正在编写关于使用 **knitr** 的教程，您可能需要生成一个原文代码块或内联表达式，该表达式 *不* 被 **knitr** 解析，并且我们希望显示代码块标题的内容。

不幸的是，我们不能将代码块包裹在另一层反引号中，而是必须通过在代码块标题中插入 `` `r ` `` `` ` `` 来使代码块在源代码中无效。这将被 **knitr** 求值为内联表达式 *一个空字符串*。对于此示例，源文档中的以下“代码块”：

```
```{r, eval=TRUE}`r `
1 + 1
```
```

将呈现为：

```
```{r, eval=TRUE}
1 + 1
```
```



在输出中。内联表达式消失了，因为它被替换为空字符串。然而，这只是第一步。要在输出中逐字显示内容，Markdown 的语法是将其包装在代码块中（缩进四个空格或使用反引号围栏）。如果你想查看上面的输出，这将是实际的源代码：

```
...
```{r, eval=TRUE}
1 + 1
...
```
```

为什么是四个反引号？这是因为你必须使用至少 N+i 个反引号来包裹 N 个反引号。

### 5.6.1 逐字显示内联表达式

有多种方法可以逐字显示内联表达式。第一种方法是在 `r` 之后中断内联表达式，例如，

```
This will show a verbatim inline R expression r
1+1`` in the output.
```

在输出文档中，你应该看到：

> 这将在输出中显示逐字的内联 R 表达式 `r 1+1`。

这个技巧之所以有效，有两个原因：(i) 对 Markdown 解析器来说，单个换行通常等同于一个空格（相比之下，两个连续的换行意味着开始一个新段落）；(ii) knitr 要求在 `r` 后面有一个空格才能解析它；如果缺少空格，它将不被视为内联表达式。

显示逐字内联 R 表达式的另一种方法是将 R 代码包装在 `knitr::inline_expr()` 中，例如，

```
This will show a verbatim inline R expression
`` `r knitr::inline_expr("1+1")` `` in the output.
```

我推荐第二种方法，因为第一种或多或少是一种利用 Markdown 语法和 knitr 解析器的技巧。

## 5.7 代码块行号

你可以通过块选项 `attr.source = ".numberLines"` 为源代码块添加行号，或通过 `attr.output = ".numberLines"` 为文本输出块添加行号（有关这些选项的更多信息，请参见第 11.13 节），例如，

```
::: {r, attr.source='.numberLines'}
if (TRUE) {
  x <- 1:10
  x + 1
}
:::
```

输出为：

```
1  if (TRUE) {
2    x <- 1:10
3    x + 1
4  }
```

请注意，对于 HTML 输出，你必须选择 Pandoc 提供的语法高亮主题，这意味着输出格式的 highlight 选项不应为 default 或 textmate。你可以使用帮助页面 `?rmarkdown::html_document` 上列出的其他值作为该选项，例如，

```
output:
  html_document:
    highlight: tango
```

对于 bookdown 的 gitbook 输出格式，你可能需要稍微调整 CSS，以便行号能正确显示在代码左侧。以下是本书中使用的内容（如果你发现行号离左边距太近，请将 left 值增大，例如 -0.2em）：

```
pre.numberSource code > span > a:first-child:before {
  left: -0.3em;
}
```

对于 revealjs 的 `revealjs_presentation` 输出格式（El Hattab 和 Allaire, 2017），你也可能需要调整 CSS。

```
.reveal pre code {
  overflow: visible;
}
```

如果你不知道如何将自定义 CSS 样式应用于 HTML 输出，请参见第 7.1 节。

你也可以通过 `startFrom` 属性指定起始编号，例如，

```
::: {r, attr.source='.numberLines startFrom="5"'}
if (TRUE) {
1:10
}
:::
```

目前 Word 输出不支持行号。

## 5.8 多列布局（*）

Pandoc 的 Markdown 支持幻灯片的多列布局，但不支持其他类型的文档。在这个配方中，我们展示如何在普通 HTML 文档和 LaTeX 文档中使用多列布局。这个配方受到 Atsushi Yasumoto 针对 knitr 问题 https://github.com/yihui/knitr/issues/1743 的解决方案的启发。

如果你只需要考虑 HTML 输出，这个配方会简单得多，因为通过 CSS 将 HTML 元素并排排列相对简单。如果你只需要将代码块的文本输出并排排列，会更简单。以下是第一个示例：

```
---
output: html_document
---

::: {r attr.source="style='display:inline-block;'", collapse=TRUE}
1:10 # a sequence from 1 to 10
10:1 # in the reverse order
:::
```

CSS 属性 `display: inline-block` 表示输出代码块（即 HTML 中的 `<pre>` 标签）应显示为内联元素。默认情况下，这些块显示为块级元素（即 `display: block;`）并将占据整行。块选项 `collapse = TRUE` 表示文本输出将合并到 R 源代码块中，因此源代码及其文本输出将放在同一个 `<pre>` 块中。

如果你想在 HTML 输出中将任意内容并排排列，可以使用 Pandoc 的 Div。“Div”这个名称来自 HTML 标签 `<div>`，但你可以将其解释为任意块或容器。Div 以三个或更多冒号开始和结束（例如，`:::`）。冒号更多的 Div 可以包含冒号较少的 Div。围栏 Div 的一个重要且有用的特性是你可以向其附加属性。例如，你可以将 CSS 属性 `display: flex;` 应用于外部容器，以便内部容器并排放置：

```
---
output: html_document
---

::: {style="display: flex;"}
::: {}
Here is the **first** Div.

:::{.r}
str(iris)
:::

:::

::: {}
And this block will be put on the right:

:::{.r}
plot(iris[, -5])
:::

:::

:::
```

在上面的示例中，外部 Div（`:::`）包含两个 Div（`:::`）。你当然可以在内部添加更多 Div。要了解非常强大的 CSS 属性 `display: flex;`（CSS Flexbox）的更多信息，你可以阅读 https://css-tricks.com/snippets/css/a-guide-to-flexbox/ 上的指南。CSS Grid（`display: grid;`）也非常强大，也可以在上面的示例中使用。如果你想尝试，可以将 `display: flex;` 更改为 `display: grid; grid-template-columns: 1fr 1fr; grid-column-gap: 10px;`。如果你想了解更多关于网格布局的信息，请参见 https://css-tricks.com/snippets/css/complete-guide-grid/ 上的指南。

如果你希望布局同时适用于 HTML 和 LaTeX 输出，则会更棘手。下面我们展示了一个完整示例，适用于 HTML 文档、LaTeX 文档和 Beamer 演示文稿：

```
---
output:
  html_document:
    css: columns.css
  pdf_document:
    keep_tex: true
    includes:
      in_header: columns.tex
  beamer_presentation:
    keep_tex: true
    includes:
      in_header: columns.tex
---
```

### 两列

以下是一个包含三个并排子 Div 的 Div。中间的 Div 是空的，只是为了在左侧和右侧 Div 之间增加更多空间。

```
::::: {.cols data-latex=""}
::: {.col data-latex="(0.55\textwidth)"}
```{r, echo=FALSE, fig.width=5, fig.height=4}
par(mar = c(4, 4, .2, .1))
plot(cars, pch = 19)
```
:::

::: {.col data-latex="(0.05\textwidth)"}
<!-- an empty Div (with a white space), serving as a column separator -->
:::

::: {.col data-latex="(0.4\textwidth)"}
The figure on the left-hand side shows the 'cars' data.
```

Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur.

:::
:::::::

![](img/50df2e4cd922aed887181e4d3351916e_98_0.png)

左侧图表显示 cars 数据。

Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur.

图 5.3：适用于 HTML、LaTeX 和 Beamer 输出的两列布局。

图 5.3 显示了输出。在这个示例中，我们使用了带有类 `.cols` 的外部 Div 和三个带有类 `.col` 的内部 Div。对于 HTML 输出，我们引入了外部 CSS 文件 `columns.css`，在其中对外部 Div 应用了 Flexbox 布局，以便内部 Div 可以并排放置：

```
.cols {display: flex; }
```

对于 LaTeX 输出（`pdf_document`），我们必须将存储在 `columns.tex` 中的一些脏技巧引入 LaTeX 前言，以定义 LaTeX 环境 `cols` 和 `col`：



```
\newenvironment{cots}[1][][]{}
\newenvironment{cot}[1]{\begin{minipage}{#1}\ignorespaces}(%
\end{minipage})
\ifmode\unskip\fi
\aftergroup\useignorespacesandallpars}
\def\useignorespacesandallpars#1\ignorespaces\fi(%
#1\fi\ignorespacesandallpars}
\makeatletter
\def\ignorespacesandallpars(%
\@ifnextchar\par
{\expandafter\ignorespacesandallpars\@gobble}%
{}%
}
\makeatother
```

col 环境尤其复杂，主要是因为 Pandoc 在 LaTeX 输出中为每个 Div 启动一个新段落，而我们必须删除这些新段落。否则，Divs 无法并排放置。这些技巧借鉴自 https://tex.stackexchange.com/q/179016/9128。

对于 Beamer 输出，我们在 columns.tex 中应用相同的技巧。请注意，Pandoc 已为幻灯片提供了一些特殊的 Divs，例如 ::: {.columns}、::: {.column} 和 ::: {.incremental}。由于它们已经具有特殊含义，如果您打算按照本节所述的方式将 Div 转换为 LaTeX 环境，则必须小心不要使用这些类型的 Divs。这就是为什么我们没有使用 Div 类型 columns 或 column，而是选择了 cols 和 col。

有关 fenced Divs 的更多信息，请参阅第 9.6 节。

# LaTeX 输出

对于许多作者来说，其工作的主要输出将是 PDF 报告，在这种情况下，他们可以利用 LaTeX 强大的样式功能。在本章中，我们将讨论可用于自定义 PDF 报告的方法，例如在导言区中包含 LaTeX 代码或宏包、使用自定义 LaTeX 模板、添加页眉和页脚、生成子图形，以及在文档正文中编写原始 LaTeX 代码。

不过，在开始之前，我们想提醒您注意一点。R Markdown 的一个好处是，单个源文档可以创建多种格式的文档。通过将工作针对单一输出格式进行定制，您可能会改善单一输出格式的外观和性能，但代价是牺牲这种可迁移性。这个问题不仅存在于 LaTeX，也存在于所有其他输出格式中。

## 6.1 向前言区添加 LaTeX 代码

LaTeX 文档的一般结构如下：

```
\documentclass{article}
% preamble
\begin{document}
% body
\end{document}
```

也就是说，您在 \documentclass{} 中声明文档类，在导言区中加载某些 LaTeX 宏包并在必要时设置某些选项，然后在 \begin{document} 之后开始编写文档正文。Markdown 文档大部分是文档正文。

如果要向导言区添加任何内容，必须使用 pdf_document 的 includes 选项。该选项有三个子选项：in_header、before_body 和 after_body。每个子选项接受一个或多个文件路径。在 in_header 中指定的文件将被添加到导言区。在 before_body 和 after_body 中指定的文件分别被添加到文档正文之前和之后。

例如，下面是一个将文本中的超链接转换为脚注的技巧。当 PDF 输出文档打印在纸上时，此技巧非常有用，因为读者无法在纸上点击链接（由 \href{URL}{text} 生成），但可以在脚注中看到 URL。此技巧同时显示文本和 URL。

```
% you may want to save a copy of \href before redefining it
% \let\oldhref\href
\renewcommand{\href}[2]{#2\footnote{\url{#1}}}
```

您可以将上述代码保存到任意文件名的文件中，例如 preamble.tex。然后通过以下方式将其包含在导言区中：

```
output:
pdf_document:
 includes:
 in_header: "preamble.tex"
```

对于这个特定的技巧，您不必亲自实现，只需将 YAML 选项 links-as-notes 设置为 true 即可，因为它是 Pandoc 默认 LaTeX 模板的内置功能（参见第 6.2 节）。

向导言区添加代码的另一种方法是将其直接传递给 YAML 前置元数据中的 header-includes 字段。我们将在第 6.3 节中展示一个示例。使用 header-includes 的优点是您可以将所有内容保存在一个 R Markdown 文档中。但是，如果您的报告需要生成多种输出格式，我们仍建议您使用 includes 方法，因为 header-includes 字段是无条件的，也会包含在非 LaTeX 输出文档中。相比之下，includes 选项仅应用于 pdf_document 格式。

## 6.2 LaTeX 输出的 Pandoc 选项

如果您使用 LaTeX 输出的默认 Pandoc 模板，可以设置多个选项来调整 PDF 输出文档的外观。下面列出了几个示例选项，完整列表请参见 https://pandoc.org/MANUAL.html#variables-for-latex。

```
documentclass: book
classoption:
  - twocolumn
  - landscape
papersize: a5
linestretch: 1.5
fontsize: 12pt
links-as-notes: true
```

如果您了解一些 LaTeX 知识，这些选项的含义应该很清楚。documentclass 选项设置文档类，例如 article、book 和 report 等。classoption 是传递给文档类的选项列表，例如，您可以使用 twocolumn 选项创建双栏文档，¹ 或使用 landscape 选项创建横向布局（默认是纵向布局）。papersize 选项设置纸张大小，例如 a4、paper 或 a5。linestretch 选项设置行距。fontsize 选项设置字体大小，例如 10pt、11pt 或 12pt。links-as-notes 选项将文本中的链接转换为脚注，当 PDF 打印在纸上时这很有用，因为读者无法在纸上点击链接，但可以在脚注中看到 URL。

更改字体可能稍微复杂一些。这取决于您使用的 LaTeX 引擎。如果您使用 pdflatex（通常是大多数基于 LaTeX 的输出格式的默认引擎），可以使用 fontfamily 选项选择要加载到文档中的 LaTeX 字体宏包以更改字体，例如，

```
fontfamily: accanthis
output:
  pdf_document:
    latex_engine: pdflatex
```

然后文档将使用 Accanthis 字体。² 您可以访问 https://tug.org/FontCatalogue/ 查看许多其他 LaTeX 字体宏包的列表。如果您的 LaTeX 发行版是 TinyTeX 且所需的字体宏包未安装，编译文档时应会自动安装它们（参见第 1.2 节）。

如果您使用 xelatex 或 lualatex LaTeX 引擎，可以选择本地计算机上可用的字体，而无需安装额外的 LaTeX 宏包。可以使用 mainfont、sansfont 和 monofont 等 YAML 选项分别指定主字体、无衬线字体和等宽字体，例如，

```
mainfont: Arial
output:
  pdf_document:
    latex_engine: xelatex
```

生成 Beamer 幻灯片时，也可以使用其中一些 LaTeX 选项，因为 Beamer 文档也是 LaTeX 文档。此外，Pandoc 为 Beamer 幻灯片提供了更多选项，可在 https://pandoc.org/MANUAL.html#variables-for-beamer-slides 上找到。例如，您可以通过 institute 选项指定作者单位：

```
---
output: beamer_presentation
institute: "University of Hackers"
---
```

²https://tug.org/FontCatalogue/accanthis/

## 6.3 向标题页添加徽标

我们可以使用 **titling** LaTeX 宏包来修改标题块以包含图像。下面是一个完整示例，展示如何将 R 徽标 (`logo.jpg`) 添加到标题页。图像可以是 LaTeX 支持的任何格式（例如，jpg、png 或 pdf）。

```
---
title: Adding a Logo to LaTeX Title
author: Michael Harper
date: December 7th, 2018
output: pdf_document
header-includes:
  - \\usepackage{titling}
  - \\pretitle{\begin{center}
  - \\includegraphics[width=2in,height=2in]{logo.jpg}\\LARGE\\}
  - \\posttitle{\end{center}}
---

<!--- Optionally include a page break. This will force the start of the document to the second page -->
\newpage
```





这是你的报告。

```{r, include=FALSE}
# copy the R logo to the current directory
file.copy(file.path(R.home("doc"), "html", "logo.jpg"), '.')
```

示例输出如图 6.1 所示。

一种不需要特殊 LaTeX 包（titling）的替代方法是，直接使用 Markdown 语法将图像插入到标题字段中。例如：

![](img/50df2e4cd922aed887181e4d3351916e_104_0.png)

图 6.1：LaTeX 标题页上的徽标。

```
title:|
![](logo.jpg) {width=1in}
```

在这种情况下，你不需要在第一个示例的 YAML 前置元数据中使用 header-includes 字段。请注意，虽然你看不到它们，但在 ![](logo.jpg) {width=1in} 后面有两个尾随空格，这在 Markdown 中表示换行（参见第 4.12 节）。如果没有换行，图像和标题会在同一行，这可能不是你想要的。

## 6.4 包含其他 LaTeX 包

使用其他 LaTeX 包可以实现文档样式的广泛自定义。此外，一些包（如 **kableExtra**（Zhu, 2019））可能具有 LaTeX 依赖项，以便 R 包能够正常工作。与 R 类似，我们需要在 R Markdown 文档中加载包，然后才能使用它们的函数。

### 6.4.1 加载 LaTeX 包

我们可以使用 pdf_document YAML 设置中的 extra_dependencies 选项来加载其他 LaTeX 包。这样我们就可以提供一个要在中间 LaTeX 输出文档中加载的 LaTeX 包列表，例如，

```
---
title: "Using more LaTeX packages"
output:
pdf_document:
  extra_dependencies: ["bbm", "threeparttable"]
---
```

如果在加载包时需要指定选项，可以在列表中添加第二级，并将选项作为列表提供，例如，

```
output:
pdf_document:
  extra_dependencies:
    caption: ["labelfont={bf}"]
    hyperref: ["unicode=true", "breaklinks=true"]
    fmodern: null
```

对于熟悉 LaTeX 的人来说，这相当于以下 LaTeX 代码：

```
\usepackage[labelfont={bf}]{caption}
\usepackage[unicode=true, breaklinks=true]{hyperref}
\usepackage{fmodern}
```

与第 6.1 节中介绍的 includes 参数相比，使用 extra_dependencies 参数的优势在于你不需要包含外部文件，因此你的 Rmd 文档可以是自包含的。

### 6.4.2 示例包

LaTeX 拥有庞大的社区，通过综合 TeX 归档网络³（CTAN）提供了超过 4,000 个包。以下是你可以考虑在报告中使用的一些 LaTeX 包示例：

- pdfpages⁴：在文档中包含外部 PDF 文档的完整 PDF 页面。
- caption⁵：更改标题副标题的外观。例如，你可以将图形标题设为斜体或粗体。
- fancyhdr⁶：更改所有页面的页眉样式。

[^3]: https://ctan.org
[^4]: https://ctan.org/pkg/pdfpages
[^5]: https://ctan.org/pkg/caption
[^6]: https://ctan.org/pkg/fancyhdr

## 6.5 控制图形位置

与 LaTeX 的一个常见挫折是图形和表格的位置。与 Microsoft Word 等文字处理器不同，在文字处理器中，图形会直接放置在用户指定的位置，而 LaTeX 会尝试将图形放置在不违反某些排版规则的位置。这样做时，图形可能会漂浮到远离文本中引用位置的地方。本节将解释浮动环境（如图形）的工作原理的一些背景信息，并提供几个自定义其行为的选项。

### 6.5.1 浮动环境

默认情况下，带有标题的图形在 LaTeX 中使用 figure 环境生成。例如，Pandoc 会将包含图像的以下 Markdown 代码转换为

```
![This is a figure.](images/cool.jpg)
```

为以下 LaTeX 代码：

```
\begin{figure}
\includegraphics{images/cool.jpg}
\caption{This is a figure.}
\end{figure}
```

figure 环境是一个浮动环境。你可以在 https://en.wikibooks.org/wiki/LaTeX/Floats,_Figures_and_Captions 上阅读关于浮动的详细描述。简而言之，浮动用作无法跨页分割的内容（如表格和图形）的容器。如果图形或表格无法容纳在当前页面剩余的空间中，LaTeX 会尝试将其放置在下一页的顶部。如果图形足够高，它可能会占据整个下一页，即使还有几行文本的空间。该行为可以通过 \begin{figure} 后方方括号中的不同位置说明符来控制，例如 \begin{figure} [b]。以下是可能说明符的列表：

- h：在此处放置浮动，即大约在源文本中出现的同一点。
- t：页面顶部。
- b：页面底部。
- p：放置在仅用于浮动的特殊页面上。
- !：覆盖 LaTeX 用于确定“良好”浮动位置的内部参数。
- H：将浮动精确放置在 LaTeX 代码中的位置。这需要 float 包（\usepackage{float}）。

这些说明符可以组合使用，例如，! b 强制 LaTeX 将图形放置在页面底部。默认行为是 tbp。也就是说，LaTeX 会尝试将图形放置在页面顶部，然后放置在页面底部，最后放置在单独的页面上。

### 6.5.2 防止图形浮动

许多用户最初都希望防止图形在文档中浮动，以复制传统文字处理器的行为。为此，我们首先必须加载 LaTeX 包 float。可以通过在 YAML 中包含以下行来实现：

```
output:
pdf_document:
  extra_dependencies: ["float"]
```

我们可以使用代码块选项 fig.pos 来控制浮动行为。选项值 ! H 将防止文档中任何浮动。我们可以通过在 R Markdown 文档的第一个代码块中包含以下行，为文档设置默认行为，使所有代码块都具有此设置：

```
knitr::opts_chunk$set(fig.pos = "!H", out.extra = "")
```

一般来说，我们不建议用户强制 LaTeX 停止浮动图形。此解决方案是应读者要求包含在本书中的，<sup>7</sup> 但当 LaTeX 无法浮动图形时，可能会有一些严重的副作用。

<sup>7</sup>相关的 Stack Overflow 问题已被浏览超过 45,000 次：https://stackoverflow.com/q/16626462/559676。

### 6.5.3 强制浮动前移

强制所有浮动保持的一种替代方法是强制文本中的浮动前移。这可以消除一个常见问题，即图形在相关文本出现之前显示在页面顶部。这可能会破坏报告的阅读流程。我们可以使用 **flafter** LaTeX 包强制图形始终出现在文本之后，如下所示：

```
output:
pdf_document:
extra_dependencies: ["flafter"]
```

### 6.5.4 调整 LaTeX 放置规则（*）

LaTeX 自己的浮动放置参数可能会阻止你认为完全“合理”的放置——它们臭名昭著地保守。这些默认值显示在表 6.1 中。

为了鼓励 LaTeX 不要移动你的图形，我们可以更改这些默认设置。我们可以在 LaTeX 前置文件中包含以下内容，减少页面所需的最小文本量，并为浮动留出更多空间：

**表 6.1：** 默认 LaTeX 浮动设置。

| 命令 | 描述 | 默认值 |
|---|---|---|
| topfraction | 页面顶部浮动的最大比例 | 0.7 |
| bottomfraction | 页面底部浮动的最大比例 | 0.3 |
| textfraction | 页面文本的最小比例 | 0.2 |
| floatpagefraction | 应包含浮动的页面最小比例 | 0.5 |
| topnumber | 页面顶部浮动的最大数量 | 2 |
| bottomnumber | 页面底部浮动的最大数量 | 1 |
| totalnumber | 页面上浮动的最大数量 | 3 |

```
\renewcommand{\topfraction}{.85}
\renewcommand{\bottomfraction}{.7}
\renewcommand{\textfraction}{.15}
\renewcommand{\floatpagefraction}{.66}
\setcounter{topnumber}{3}
\setcounter{bottomnumber}{3}
\setcounter{totalnumber}{4}
```

如果我们已将这些行添加到 .tex 文件中，可以使用第 6.1 节介绍的方法将此文件包含在 LaTeX 文档的前言中。

## 6.6 LaTeX 子图形

有时你可能希望在单个图形环境中包含多个图像。子图形允许我们通过在单个环境中排列多个图像并为每个图像提供自己的子标题来实现这一点。

子图形需要 LaTeX 包 **subfig**。我们可以通过 pdf_document 输出中的 extra_dependencies YAML 选项加载它。例如：

```
---
output:
  pdf_document:
    extra_dependencies: "subfig"
---
```

要将代码块中的所有图表排列为子图形，必须使用代码块选项 fig.cap（整个图形环境的标题）和 fig.subcap（子图形标题的字符向量）。为了获得最佳输出，你还可以使用以下选项：

- fig.ncol：子图形的列数。默认情况下，所有图表都排列在单行中。你可以将它们分成多行。





- out.width：单个图表的输出宽度。通常你会将其设置为 100% 除以列数。例如，如果你有两个图表，out.width 选项应小于或等于 50%，否则图表可能会超出页面边距。

下面是一个示例：

```
---
output:
  pdf_document:
    extra_dependencies: "subfig"
---
```

```{r, fig.cap='Figure 1', fig.subcap=c('(a)', '(b)', '(c)')}
plot(1:10)
plot(cars, pch = 19)
boxplot(Sepal.Width ~ Species, data = iris)
```

输出如图 6.2 所示。为简单起见，我们在上述示例的代码块头中省略了一些代码块选项，包括 fig.ncol = 2、out.width = "50%"、fig.align = "center" 以及实际的长标题。

(a) 一个展示 1 到 10 数字的乏味散点图。

(b) 另一个针对 cars 数据的散点图，带有实心点。

(c) iris 数据的箱线图。

图 1：来自单个代码块的多个图表。

图 6.2：包含多个子图的图表环境示例。

## 6.7 渲染包含 Unicode 字符的文档

如果遇到如下错误：

```
! Package inputenc Error:
Unicode char \u8: not set up for use with LaTeX.
```

这可能意味着你正在使用默认的 LaTeX 引擎 pdflatex 将（中间 .tex）文档渲染为 PDF，而它无法处理文档中的某些 Unicode 字符。如果是这种情况，你可以切换到 xelatex 或 lualatex，例如，

```
output:
  pdf_document:
    latex_engine: xelatex
```

你也可以更改其他文档输出格式的 LaTeX 引擎，尤其是基于 pdf_document 的格式，例如 bookdown::pdf_document2 和 tufte::tufte_handout，例如，

```
output:
  bookdown::pdf_document2:
    latex_engine: lualatex
  tufte::tufte_handout:
    latex_engine: xelatex
```

## 6.8 生成 LaTeX 片段

如果你主要使用纯 LaTeX 文档，可能仍然会发现 R Markdown 很有用。有时，使用 R Markdown 编写并将文档转换为 LaTeX 片段（可包含在其他 LaTeX 文档中）可能更方便。

当将 Rmd 文档渲染为 LaTeX 时，它会生成包含 \documentclass{}、\begin{body} 和 \end{body} 的完整 LaTeX 文档。LaTeX 片段基本上就是完整 LaTeX 文档的正文部分。要渲染 LaTeX 片段，可以使用 latex_fragment 输出格式，例如，

```
---
output: latex_fragment
---
```

这将渲染一个 .tex 文件，例如，foo.Rmd 将渲染为 foo.tex，你可以使用 \input{foo.tex} 将此片段包含在另一个 LaTeX 文档中。

## 6.9 添加自定义页眉和页脚

LaTeX 宏包 fancyhdr 提供了多个命令来自定义文档的页眉和页脚行。有关更完整的指南，请参阅 https://ctan.org/pkg/fancyhdr 上的完整文档。

首先，必须加载该宏包。然后可以更改页眉样式，例如，

```
\usepackage{fancyhdr}
\pagestyle{fancy}
```

该宏包提供三种不同的接口，但我们将使用 \fancyhead 和 \fancyfoot 命令。格式语法为 \fancyhead[selectors]{output text}，其中 selectors 指定我们希望自定义的页眉部分。我们可以对页面定位符使用以下选择符：

- E 用于偶数页
- O 用于奇数页
- L 用于左侧
- C 用于中心
- R 用于右侧

例如，\fancyhead[LE, RO]{你的姓名} 会在偶数页的页眉左侧和奇数页的页眉右侧打印文本“你的姓名”。我们可以将其与其他 LaTeX 命令结合使用，以从文档中提取每页的详细信息：

- \thepage：当前页码。
- \thechapter：当前章号。
- \thesection：当前节号。
- \chaptername：英文单词“Chapter”，或当前语言中的等效词，或作者通过重新定义该命令指定的文本。
- \leftmark：当前顶级结构的名称和编号（大写字母）。
- \rightmark：当前次顶级结构的名称和编号（大写字母）。

下面是一些示例 LaTeX 代码，你可以使用第 6.1 节介绍的方法将其添加到导言区中：

```
\usepackage{fancyhdr}
\pagestyle{fancy}
% center of header
\fancyhead[CO, CE]{Your Document Header}
% center of footer
\fancyfoot[CO, CE]{And this is a fancy footer}
% page number on the left of even pages and right of odd pages
\fancyfoot[LE, RO]{\thepage}
```

默认情况下，PDF 文档的第一页不会显示页眉和页脚。如果我们希望在首页显示页脚，必须包含一行额外的 \fancypagestyle{plain}\pagestyle{fancy}。

## 6.10 使用自定义 Pandoc LaTeX 模板 (*)

Pandoc 通过模板将 Markdown 转换为 LaTeX。模板是一个包含 Pandoc 变量的 LaTeX 文件，Pandoc 会将这些变量替换为它们的值。下面是一个仅包含单个变量 $body$ 的简单模板：

```
\documentclass{article}
\begin{document}
$body$
\end{document}
```

$body$ 的值是从 Markdown 文档正文生成的 LaTeX 代码。例如，如果 Markdown 中的正文文本是 Hello **世界**！，则 $body$ 的值将是 Hello \textbf{世界}!。

如果第 6.1、6.2 和 6.4 节的 LaTeX 自定义方法对你来说不够，你可以尝试使用自定义模板。模板允许在其中使用任意 LaTeX 代码，因此更加灵活。要使用模板，请在 pdf_document 的 template 选项中包含模板路径，例如，

```
output:
  pdf_document:
    template: my-template.tex
```

Pandoc 的默认 LaTeX 模板可在 https://github.com/jgm/pandoc/tree/master/data/templates 中找到（名为 default.latex）。如果你想创建自己的模板，可以从这个模板开始。

有关 Pandoc 变量及其含义（例如 $body$ 和 $title$）的完整列表，请参阅 https://pandoc.org/MANUAL.html#templates 中的 Pandoc 手册。你也可以使用任意自定义变量，这些变量通常从 YAML 元数据传递给模板。如果你想通过示例学习，可以查看 MonashEBSTemplates 包（https://github.com/robjhyndman/MonashEBSTemplates），该包提供了多个自定义 LaTeX 模板。这些模板位于 inst/rmarkdown/templates/*/resources/ 目录下（此处 * 表示模板名称）。例如，输出格式 MonashEBSTemplates:memo 的模板允许你在 YAML 元数据中使用 branding 变量来控制是否包含莫纳什大学的品牌标志。这是通过模板中的 if 语句实现的，其形式如下：

```
$if(branding)$
\includegraphics[height=1.5cm]{monash2}
\vspace*{-0.6cm}
$else$
\vspace*{-1cm}
$endif$
```

## 6.11 编写原始 LaTeX 代码

默认情况下，Pandoc 在将文档转换为 LaTeX 时会保留 Markdown 文档中的原始 LaTeX 代码，因此你可以在 Markdown 中使用 LaTeX 命令或环境。但是，有时你的 LaTeX 代码可能过于复杂，Pandoc 无法解析，在这种情况下，Pandoc 会将内容视为普通 Markdown。后果是特殊 LaTeX 字符可能会被转义，例如，Pandoc 可能会将反斜杠 \ 转换为 \textbackslash{}。

要确保 Pandoc 不会修改 Markdown 文档中的原始 LaTeX 代码，可以将代码包裹在带有属性 =latex 的围栏代码块中，例如，

```
::: {=latex}
\begin{tabular}{ll}
A & B \\
A & B \\
\end{tabular}
:::
```

不要忘记 latex 前面的等号，即它是 =latex 而不是 latex。此功能要求 Pandoc 版本高于 2.0（可使用 rmarkdown::pandoc_version() 检查）。

## 6.12 面向资深 LaTeX 用户 (*)

R Markdown 当然不是编写或排版文档的最佳文档格式。简单性既是它的优点也是缺点。LaTeX 功能强大得多


与 Markdown 在排版方面相比，代价是需要输入更多命令。如果排版对你来说优先级更高，并且你熟悉使用各种 LaTeX 命令和环境，你可以直接使用纯 LaTeX 代码而不是 Markdown 来编写整个文档。

**knitr** 包支持多种源文档格式，包括但不限于 R Markdown。下面是将 R 代码与纯 LaTeX 代码混合的示例：

```
\documentclass{article}
\usepackage[T1]{fontenc}
\begin{document}
Here is a code chunk.
<<foo, fig.height=4>>=
1 + 1
par(mar = c(4, 4, .2, .2))
plot(rnorm(100))
@
You can also write inline expressions, e.g. $\pi=\text{Sexpr{pi}}$,
and \text{Sexpr{1.9910214e28}} is a big number.
\end{document}
```

文件名通常带有扩展名 .Rnw，例如，上面的文件是 latex.Rnw。理念是相同的，但编写 R 代码块和内联 R 表达式的语法不同。R 代码块以 <<>>= 开头（可选的代码块选项在尖括号内），以 @ 结尾。内联 R 表达式写在 \text{Sexpr{}} 中。

函数 `knitr::knit()` 可以将 Rnw 文档编译为 LaTeX (.tex) 输出文件，然后可以通过 pdflatex 等 LaTeX 工具进一步编译为 PDF。你也可以使用 `knitr::knit2pdf()` 一次性将 Rnw 编译为 PDF。如果你使用 RStudio，可以点击工具栏上的“Compile PDF”按钮。请注意，编译 Rnw 文档的默认方法是通过 Sweave，你可能希望将其更改为 **knitr**（有关如何操作，请参阅帖子 http://stackoverflow.com/q/27592837/559676）。

Rnw 文档让你拥有 LaTeX 的全部功能。如果 Markdown 中存在确实难以解决的排版问题，这可能是你的最后手段。然而，在放弃 Markdown 之前，我们想提醒你，自定义 Pandoc LaTeX 模板也可能有所帮助（参见第 6.10 节）。

# 7 HTML 输出

与 LaTeX 相比，HTML 在分页输出的排版方面可能稍弱，但在呈现结果方面要强大得多，尤其是当与 CSS 和 JavaScript 结合使用时。例如，你可以在 HTML 中嵌入交互式应用程序，并动态修改 HTML 页面的外观甚至内容。一些用于 HTML 输出的有用且简单的 CSS 和 JavaScript 技巧在 LaTeX 输出中很难（而且通常不可能）复现。

在本章中，我们将介绍增强 R Markdown HTML 输出的技术，包括如何应用自定义 CSS 规则、使用自定义 HTML 模板、样式化或折叠代码块、在选项卡中排列内容以及在 HTML 页面中嵌入文件。

## 7.1 应用自定义 CSS

我们强烈建议你学习一些 CSS 和 JavaScript，如果你希望自定义 HTML 文档的外观。**blogdown** 书籍（Xie et al., 2017）的附录 B¹ 包含 HTML、CSS 和 JavaScript 的简短教程。

¹https://bookdown.org/yihui/blogdown/website-basics.html

对于初学者来说，理解 CSS 中的选择器和规则优先级至关重要，否则你可能会困惑为什么自定义 CSS 规则没有按预期工作（它们可能优先级不足）。

要在 Rmd 文档中包含一个或多个自定义样式表，可以使用 css 选项，例如，

```
output:
html_document:
css: "style.css"
```

要包含多个样式表，可以将它们列在括号中，例如，

```
output:
html_document:
css: ["style-1.css", "style-2.css"]
```

或者，你可以使用 css 代码块将 CSS 规则直接嵌入 Rmd 文档，例如，

我们在此处嵌入一个 'css' 代码块。

```{css, echo=FALSE}
p {
font-size: 32px;
}

...
```

代码块选项 echo = FALSE 表示 CSS 代码不会在输出中原样显示，但会生成一个包含 CSS 代码的 <style> 标签到 HTML 输出文件中。

## 7.2 居中章节标题

作为第 7.1 节中提到的方法的应用，我们可以使用它来调整标题的对齐方式。例如，你可以使用以下 CSS 代码将 1 级、2 级和 3 级标题居中：

```
h1, h2, h3 {
  text-align: center;
}
```

有关如何将 CSS 应用于 Rmd 文档，请参见第 7.1 节。

## 7.3 样式化代码块和文本输出

我们可以分别使用代码块选项 class.source 和 class.output 来自定义代码块及其文本输出的样式。这些选项接受类名的字符向量（有关更多信息，请参见第 11.13 节）。例如，当 class.source = "important" 时，输出中包含代码块的 HTML 元素将具有类 important。然后你可以为该类定义 CSS 规则。2 当你想要突出显示某个代码块或其文本输出时，这很有用。

默认情况下，R Markdown 的 HTML 输出包含 Bootstrap 框架，这使得更改代码和输出的外观变得容易，因为 Bootstrap 为背景预定义了一些 CSS 类：3 "bg-primary"、"bg-success"、"bg-info"、"bg-warning" 和 "bg-danger"。

下面是一个使用代码块选项 class.source = "bg-danger" 和 class.output = "bg-warning" 的示例，你可以在图 7.1 中查看其输出。

```
---
title: Change the chunk style
output: html_document
---
```

当你对数据框进行子集化时，不一定返回数据框。例如，如果你子集化两列，你会得到一个数据框，但当你尝试子集化一列时，你会得到一个向量：

```{r class.source="bg-danger", class.output="bg-warning"}
mtcars[1:5, "mpg"]
```

为了确保我们始终得到一个数据框，我们必须使用参数 'drop = FALSE'。现在我们使用代码块选项 'class.source = "bg-success"'。

```{r df-drop-ok, class.source="bg-success"}
mtcars[1:5, "mpg", drop = FALSE]
```

2 在这种情况下，规则将以 .important 开头，因为在 CSS 中，类前面加上句点 (.)。

3 https://getbootstrap.com/docs/3.4/css/#helper-classes

当你对数据框进行子集化时，不一定返回数据框。例如，如果你子集化两列，你会得到一个数据框，但当你尝试子集化一列时，你会得到一个向量：

```
mtcars[1:5, "mpg"]
```

```
## [1] 21.0 21.0 22.8 21.4 18.7
```

为了确保我们始终得到一个数据框，我们必须使用参数 drop = FALSE 。现在我们使用代码块选项 class.source = "bg-success" 。

```
mtcars[1:5, "mpg", drop = FALSE]
```

```
##             mpg
## Mazda RX4  21.0
## Mazda RX4 Wag  21.0
## Datsun 710  22.8
## Hornet 4 Drive  21.4
## Hornet Sportabout 18.7
```

图 7.1：带有由 Bootstrap 定义的背景颜色的代码块及其文本输出。

你也可以使用任意类名并相应地定义 CSS 规则。在这种情况下，你将不得不使用第 7.1 节中提到的方法包含你的自定义 CSS 规则。下面是一个示例：

```
---
title: Assign custom classes to chunks
output: html_document
---
```

首先，我们为类 'watch-out' 定义一些 CSS 规则。

::: {css, echo=FALSE}
.watch-out {
background-color: lightpink;
border: 3px solid red;
font-weight: bold;
}
:::

然后，我们通过代码块选项 'class.source' 将类 'watch-out' 分配给代码块。

::: {r class.source="watch-out"}
mtcars[1:5, "mpg"]
:::

输出样式如图 7.2 所示。

![](img/50df2e4cd922aed887181e4d3351916e_121_0.png)

如果你希望文档中的所有代码块都使用自定义样式，可以在全局 knitr 选项中设置 class.source，例如，

```
knitr::opts_chunk$set(class.source = "watch-out")
```

你可以将多个类应用到代码块。例如，使用 class.source = c("important", "warning")，代码块将有两个类，“important”和“warning”。

如果你想要装饰代码块中的单个元素而不是整个块，你可以考虑使用 **flair** 包（Bodwin and Glanz, 2020）。使用此包，你可以用自定义样式（例如，颜色、字体大小和/或字体粗细）来突出显示代码的不同部分（如固定字符串、函数名和参数）。

## 7.4 可滚动代码块（*）

当你需要在 HTML 页面上显示大量代码和/或原始文本输出时，限制其高度可能是可取的。否则，页面可能看起来过于冗长，对于那些不想阅读代码或其文本输出详细信息的人来说，跳过这些部分会很困难。解决这个问题有多种方法。一种解决方案是在 html_document 格式中使用 code_fold 选项。该选项将在输出中折叠代码块，读者可以通过单击按钮来展开它们（有关更多详细信息，请参见第 7.5 节）。

另一种可能的解决方案是，当代码块太长时，在固定高度内使其可滚动。这可以通过 CSS 属性 max-height 和 overflow-y 实现。下面是一个完整示例，其输出见图 7.3：

```
---
title: Scrollable code blocks
output: html_document
---
```

```{css, echo=FALSE}
pre {
max-height: 300px;
overflow-y: auto;
}

pre[class] {
max-height: 100px;
}
```

我们已定义一些 CSS 规则来限制代码块的高度。现在我们可以测试这些规则是否对代码块和文本输出有效：

```{r}
# pretend that we have a lot of code in this chunk
if (1 + 1 == 2) {
# of course that is true
print(mtcars)
# we just printed a lengthy data set
}
```




接下来，我们为新类 'scroll-100' 添加规则，将高度限制为 100px，并通过代码块选项 'class.output' 将该类添加到代码块的输出中：

```
```{css, echo=FALSE}
.scroll-100 {
max-height: 100px;
overflow-y: auto;
background-color: inherit;
}
```
```

```
```{r, class.output="scroll-100"}
print(mtcars)
```
```

在上面的示例中，我们为所有代码块定义了全局最大高度 300px。请记住，在 HTML 输出中，代码块位于 <pre> 标签内。然后我们使用类属性将 <pre> 块的高度限制为 100px。这就是 CSS 选择器 pre[class] 的含义。默认情况下，文本输出将包含在 <pre> </pre> 内，而 R 代码块包含在 <pre class="r"> </pre> 内（请注意，此处的 <pre> 标签带有类属性）。

第二个 R 代码块的文本输出高度也是 100px。这是因为我们为输出分配了自定义类名 scroll-100，并将最大高度定义为 100px。

如果要为单个代码块指定不同的最大高度，可参阅第 12.3 节中的示例。

我们已定义一些 CSS 规则来限制代码块的高度。现在我们可以测试这些规则是否对代码块和文本输出生效：

```
# pretend that we have a lot of code in this chunk
if (1 + 1 == 2) {
  # of course that is true
  print(mtcars)
  # we just printed a lengthy data set
```

```
## mpg cyl disp hp drat wt qsec vs am gear carb
## Mazda RX4 21.0 6 160.0 110 3.90 2.620 16.46 0 1 4 4
## Mazda RX4 Wag 21.0 6 160.0 110 3.90 2.875 17.02 0 1 4 4
## Datsun 710 22.8 4 108.0 93 3.85 2.320 18.61 1 1 4 1
## Hornet 4 Drive 21.4 6 258.0 110 3.08 3.215 19.44 1 0 3 1
## Hornet Sportabout 18.7 8 360.0 175 3.15 3.440 17.02 0 0 3 2
## Valiant 18.1 6 225.0 105 2.76 3.460 20.22 1 0 3 1
## Duster 360 14.3 8 360.0 245 3.21 3.570 15.84 0 0 3 4
## Merc 240D 24.4 4 146.7 62 3.69 3.190 20.00 1 0 4 2
## Merc 230 22.8 4 140.8 95 3.92 3.150 22.90 1 0 4 2
## Merc 280 19.2 6 167.6 123 3.92 3.440 18.30 1 0 4 4
## Merc 280C 17.8 6 167.6 123 3.92 3.440 18.90 1 0 4 4
## Merc 450SE 16.4 8 275.8 180 3.07 4.070 17.40 0 0 3 3
## Merc 450SL 17.3 8 275.8 180 3.07 3.730 17.60 0 0 3 3
## Merc 450SLC 15.2 8 275.8 180 3.07 3.780 18.00 0 0 3 3
## Cadillac Fleetwood 10.4 8 472.0 205 2.93 5.250 17.98 0 0 3 4
```

接下来，我们为新类 `scroll-100` 添加规则，将高度限制为 100px，并通过代码块选项 `class.output` 将该类添加到代码块输出中：

```
print(mtcars)
```

```
## mpg cyl disp hp drat wt qsec vs am gear carb
## Mazda RX4 21.0 6 160.0 110 3.90 2.620 16.46 0 1 4 4
## Mazda RX4 Wag 21.0 6 160.0 110 3.90 2.875 17.02 0 1 4 4
## Datsun 710 22.8 4 108.0 93 3.85 2.320 18.61 1 1 4 1
## Hornet 4 Drive 21.4 6 258.0 110 3.08 3.215 19.44 1 0 3 1
```

图 7.3：使用自定义 CSS 实现可滚动的代码块。

## 7.5 初始折叠所有代码块但显示部分

如果输出文档中的代码块可能会分散读者的注意力，您可以选择最初将它们折叠。读者随后可以通过点击折叠按钮来显示它们：

```
output:
html_document:
code_fold: hide
```

您也可以选择最初展开所有代码块（以便读者稍后可以选择折叠它们）：

```
output:
html_document:
code_fold: show
```

如果最初折叠所有代码块，可以使用代码块选项 class.source = "fold-show" 指定某些块最初展开，例如：

```
---
title: Hide all code blocks and show some initially
output:
html_document:
code_folding: hide
---

```{r}
1 # code is hidden initially
```

```{r class.source = 'fold-show'}
2 # code is shown initially
```

```{r}
3 # also hidden
```
```

您也可以采用相反的方式，即显示所有代码块但最初隐藏其中一些。例如：

```
---
output:
html_document:
code_folding: show
---

```{r}
1 # code is shown initially

:::{r class.source = 'fold-hide'}
2 # code is hidden initially
:::

```

## 7.6 将内容放入选项卡中

在 HTML 报告中组织并行章节的一种自然方法是使用选项卡组。这样读者可以通过点击选项卡标题来查看不同章节的内容，而无需在页面上来回滚动。

要将章节转换为选项卡，可以将类属性 .tabset 添加到比要转换为选项卡的标题高一级的章节标题中，例如，将 .tabset 属性添加到二级标题会将所有后续的三级标题转换为选项卡。下面是一个完整示例：

```
---
title: Use tabs to organize content
output: html_document
---

You can turn parallel sections to tabs in 'html_document' output.

## Results {.tabset}

### Plots

We show a scatter plot in this section.

```{r, fig.dim=c(5, 3)}
par(mar = c(4, 4, .5, .1))
plot(mpg ~ hp, data = mtcars, pch = 19)
```

### Tables

We show the data in this tab.

```{r}
head(mtcars)
```
```

输出如图 7.4 所示。请注意，实际上您一次只能看到一个选项卡。在此图中，我们实际上拼接了两张截图，以便您同时看到两个选项卡。

您可以向上级章节标题添加另一个属性 `.tabset-pills` 为选项卡添加“药丸”效果，选项卡将具有深蓝色背景。

```
## Results {.tabset .tabset-pills}
```

默认情况下，第一个选项卡处于活动状态（即显示）。如果您希望最初显示不同的选项卡，可以将属性 `.active` 添加到该选项卡。

要结束选项卡组，需要启动一个上级的新章节标题。新章节标题可以为空，例如：

```
## Results {.tabset}

### Tab One

### Tab Two

## {-}
```

使用上述未编号（`{-}`）且为空的章节标题，我们可以结束选项卡组并继续编写更多段落。

本节展示一个散点图。

```
par(mar = c(4, 4, 0.5, 0.1))
plot(mpg ~ hp, data = mtcars, pch = 19)
```

![](img/50df2e4cd922aed887181e4d3351916e_128_0.png)

在此选项卡中展示数据。

```
head(mtcars)
```

| | mpg | cyl | disp | hp | drat | wt | qsec | vs | am | gear | carb |
|---|---|---|---|---|---|---|---|---|---|---|---|
| Mazda RX4 | 21.0 | 6 | 160.0 | 110 | 3.90 | 2.620 | 16.46 | 0 | 1 | 4 | 4 |
| Mazda RX4 Wag | 21.0 | 6 | 160.0 | 110 | 3.90 | 2.875 | 17.02 | 0 | 1 | 4 | 4 |
| Datsun 710 | 22.8 | 4 | 108.0 | 93 | 3.85 | 2.320 | 18.61 | 1 | 1 | 4 | 1 |
| Hornet 4 Drive | 21.4 | 6 | 258.0 | 110 | 3.08 | 3.215 | 19.44 | 1 | 0 | 3 | 1 |
| Hornet Sportabout | 18.7 | 8 | 360.0 | 175 | 3.15 | 3.440 | 17.02 | 0 | 0 | 3 | 2 |
| Valiant | 18.1 | 6 | 225.0 | 105 | 2.76 | 3.460 | 20.22 | 1 | 0 | 3 | 1 |

图 7.4：将章节转换为选项卡。

## 7.7 在 HTML 输出文件中嵌入 Rmd 源文件

当您与他人共享 HTML 输出页面时，他们可能也需要 Rmd 源文件。例如，他们可能希望自行修改 Rmd 源文件并编译报告。您可以使用选项 code_download 将 Rmd 源文件的副本嵌入 HTML 输出文件中：

```
output:
  html_document:
    code_download: true
```

启用该选项后，HTML 输出页面将包含一个下载按钮，页面读者可以点击该按钮下载 Rmd 源文件。

## 7.8 在 HTML 输出文件中嵌入任意文件

如第 7.7 节所述，我们可以将 Rmd 源文档的副本嵌入 HTML 输出文件中。有时仅 Rmd 源文件可能不足以复现报告。例如，报告可能需要外部数据文件。xfun 包（Xie, aoaog）中有一系列函数，可让您在 HTML 输出文件中嵌入任意文件。要使用这些函数，请确保已安装以下 R 包：

```
xfun::pkg_load2(c("htmltools", "mime"))
```

然后您可以在 R 代码块中使用 xfun::embed_file()、xfun::embed_files() 或 xfun::embed_dir() 函数之一，将一个或多个文件或整个目录嵌入 HTML 输出中，例如：

```
```{r echo=FALSE}
# a single file
xfun::embed_file('source.Rmd')

# multiple files
xfun::embed_files(c('source.Rmd', 'data.csv'))

# a directory
xfun::embed_dir('data/', text = 'Download full data')
```
```

您也可以以编程方式提供文件列表，例如：



```
# embed all Rmd and csv files
xfun::embed_files(list.files(".", ".[](Rmd|csv)$"))
```

对于多个文件，它们首先被压缩到一个 zip 文件中，并将 zip 文件嵌入。这些函数返回一个链接，读者可以在 HTML 页面上点击该链接以下载嵌入的文件。

你可以从帮助页 ?xfun::embed_file 或博客 https://yihui.org/en/2018/07/embed-file/ 了解这些函数背后的更多技术细节。基于相同的想法，**downloadthis** 包（Mattioni Mataruna, 2020）实现了下载按钮，因此用户可以点击按钮下载文件，而不是点击链接。如果你偏好使用按钮，可以考虑使用这个包。

## 7.9 使用自定义 HTML 模板 (*)

我们在第 6.10 节中提到了 LaTeX 模板。你也可以为 Pandoc 指定一个自定义 HTML 模板，以将 Markdown 转换为 HTML。下面是一个简短的示例模板：

```
<html>
<head>
<title>$title$</title>
$for(css)$
<link rel="stylesheet" href="$css$" type="text/css" />
$endfor$
</head>
<body>
$body$
</body>
</html>
```

你可以看到，模板中包含一些变量，例如 $title$ 和 $body$。你可以在 https://pandoc.org/MANUAL.html#templates 上找到 Pandoc 变量的完整列表及其含义。

模板赋予你自定义 HTML 输出的终极能力。

例如，你可以在 <head> 区域中包含任意 CSS 样式表、JavaScript 代码或库。例如，我们可以使用布尔变量 draft 来指示文档是草稿还是最终版本：

```
<head>
<style type="text/css">
.logo {
    float: right;
}
</head>
<body>
<div class="logo">
$(draft)$
<!--- use draft.png to show that this is a draft -->
<img src="images/draft.png" alt="Draft mode" />
$else$
<!--- insert the formal logo if this is final -->
<img src="images/logo.png" alt="Final version" />
$endif$
</div>
$body$
</body>
```

然后，我们可以在 Rmd 文档的 YAML 元数据中将变量 draft 设置为 true 或 false，例如：

```
---
title: "An Important Report"
draft: true
---
```

要将模板应用于 Rmd 文档，你可以将模板保存到文件中，并将文件路径传递给 html_document 的 template 选项，例如：

```
output:
  html_output:
    template: my-template.html
```

**rmarkdown** 包使用随包附带的自定义 HTML 模板，这与 Pandoc 的默认模板不同。要使用后者，可以指定 template: null。

## 7.10 包含现有 HTML 文件的内容 (*)

使用 html_document 格式（或任何支持此选项的其他格式）的 includes 选项，你可以将现有 HTML 文件的内容包含在 HTML 输出文档的三个可能位置中：<head> 区域、<body> 的开头和 </body> 的结尾。

```
output:
html_document:
  includes:
    in_header: header.html
    before_body: before.html
    after_body: after.html
```

如果你不熟悉 HTML，第 7.9 节可能会帮助你更好地理解这些选项。

使用 in_header 选项，你可以将 CSS 和 JavaScript 代码注入到 <head> 标签中。使用 before_body，你可以包含一个显示横幅或徽标的页眉。使用 after_body，你可以包含一个页脚，例如：

```
<div class="footer">Copyright &copy; John Doe 2020</div>
```

有时，你可能希望将外部 HTML 文件的内容包含在 body 的任意位置，这可以通过 htmltools::includeHTML() 完成。你将 HTML 文件的路径传递给此函数。它将读取文件，并将其内容写入输出文档。你也可以使用第 9.5 节中的技术，例如：

```
````{=html}
````{r, echo=FALSE, results='asis'}
xfun::file_string('file.html')
````
```

请注意，你不能将完整 HTML 文件的内容包含在另一个 HTML 文件中，而只能包含 HTML 片段。完整的 HTML 文件包含 <html> 标签，该标签不能嵌入到另一个 <html> 标签中。下面是将完整 HTML 文档包含在另一个 HTML 文档中时的无效 HTML 文档示例：

```
<html>
<head> </head>
<body>
```

```
Parent HTML file.

<!--- htmltools::includeHTML() below -->
<html>
<head> </head>
<body>
Child HTML file.
</body>
</html>
<!--- included above -->
</body>
</html>
```

如果在将 HTML 文件包含在 HTML 输出文档中时遇到问题，你可以检查 HTML 文件是否包含 `<html>` 标签。

**rmarkdown** 包中有一个名为 `html_fragment` 的输出格式，它生成 HTML 片段而不是完整的 HTML 文档。如果你想将一个 Rmd 文档的编译结果包含在另一个 Rmd 文档中，前者 Rmd 文档可以使用 `html_fragment` 格式，而不是通常的 `html_document`。

如果你想包含 Rmd 或 Markdown 文档而不是 HTML 文件，可以使用第 16.4 节中介绍的子文档。

## 7.11 添加自定义浏览器图标

第 7.10 节演示了我们可以使用 `html_document` 格式的 `includes` 选项将额外代码注入到 HTML 的 head、body 或 footer 中。此技术可用于向 HTML 输出添加自定义浏览器图标（称为 favicon）。

Favicon 是显示在浏览器地址栏、标签页标题、历史记录和书签中的网站徽标。例如，如果你在 Google Chrome 中访问 CRAN 网站（https://cran.r-project.org），并查看浏览器标签，你会看到一个小的 R 徽标。在移动设备上，favicon 也用于替代固定到主屏幕的网站的 App 图标。

要向 HTML 文档添加 favicon，请将以下代码行添加到自定义头文件中（例如第 7.10 节中提到的 `header.html` 文件）：

```
<link rel="shortcut icon" href="{path to favicon file}" />
```

请记住，可以使用 YAML 元数据将此文件注入到文档的 <head> 区域中：

```
output:
  html_document:
    includes:
      in_header: header.html
```

你提供给 <link> 的 href 属性的路径应假设与引用任何其他资源（例如图像或数据集）时使用的相同相对路径结构。对于图像本身，大多数小的正方形 PNG 文件都能正常工作。请记住，典型的 Web 浏览器通常会在 16 x 16 像素的框中显示图像，因此简单的设计更好。

如果你希望文档在每个浏览器或平台上查看时都使用针对其特定布局的最佳分辨率的图标版本，可以使用 https://realfavicongenerator.net 之类的服务来生成一组 favicons 和稍微复杂一些的头部 HTML 代码。该服务目前被 pkgdown 包的 pkgdown::build_favicon() 函数（Wickham and Hesselberth, 2020）使用，用于从 R 包徽标生成一组 favicons。

## 7.12 使用 <details> 披露元素

如第 7.4 节所述，我们可以通过 html_document 格式中的 code_fold: true 选项折叠源代码块。目前无法折叠输出块，但我们可以使用一些 JavaScript 技巧使输出也可折叠。当输出较长但不太重要时，这尤其有用。我们可以最初将其折叠，如果读者感兴趣，他们可以展开它以查看内容。图 7.5 显示了一个示例：你可以点击“详情”按钮来展开输出。

# 详情

# 详情

```
##  [1]  1  2  3  4  5  6  7  8  9  10 11 12 13
##  [14] 14 15 16 17 18 19 20 21 22 23 24 25 26
##  [27] 27 28 29 30 31 32 33 34 35 36 37 38 39
##  [40] 40 41 42 43 44 45 46 47 48 49 50 51 52
##  [53] 53 54 55 56 57 58 59 60 61 62 63 64 65
##  [66] 66 67 68 69 70 71 72 73 74 75 76 77 78
##  [79] 79 80 81 82 83 84 85 86 87 88 89 90 91
##  [92] 92 93 94 95 96 97 98 99 100
```

图 7.5：将文本输出包装在 details 元素中。

如果你正在查看本书的 HTML 版本，可以在下面实际看到它的运行效果。如果你阅读的是 PDF 或印刷版本，这种交互（点击“详情”按钮）当然是不可能的。

```
##  [1]  1  2  3  4  5  6  7  8  9  10 11 12
##  [13] 13 14 15 16 17 18 19 20 21 22 23 24
##  [25] 25 26 27 28 29 30 31 32 33 34 35 36
##  [37] 37 38 39 40 41 42 43 44 45 46 47 48
```





以下是包含用于查找输出块并将其包装到 `<details>` 标签中的 JavaScript 代码的完整源 Rmd 文档。

```
```
---
title: Use the `<details>` disclosure element
output: html_document
---
```
```

在这个示例中，我们将文本输出显示在 `<details>` 标签内。我们使用 JavaScript 将文本输出块包装在 `` 中。JavaScript 代码需要在文档末尾执行，因此将其放在末尾。以下是一个测试代码块：

```
```{r}
1:100
```
```

实际的 JavaScript 代码如下。

```
```{js, echo=FALSE}
(function() {
 var codes = document.querySelectorAll('pre:not([class])');
 var code, i, d, s, p;
 for (i = 0; i < codes.length; i++) {
   code = codes[i];
   p = code.parentNode;
   d = document.createElement('details');
   s = document.createElement('summary');
   s.innerText = 'Details';
   // <details><summary>Details</summary></details>
   d.appendChild(s);
   // move the code into <details>
   p.replaceChild(d, code);
   d.appendChild(code);
 }
})();
```
```

您可以尝试根据自己的需要调整上面的 JavaScript 代码。关键是找出要包装到 `<details>` 中的元素：

```
document.querySelectorAll('pre:not([class])');
```

CSS 选择器 `pre:not([class])` 表示所有没有 class 属性的 `<pre>` 元素。您也可以选择其他类型的元素。有关 CSS 选择器的更多信息，请参见 [CSS 选择器](https://www.w3schools.com/css/css_selectors.asp)。有关 HTML 标签 `<details>` 和 `<summary>` 的更多信息，请参见 [HTML `<details>` 和 `<summary>` 标签](https://www.w3schools.com/tags/tag_details.asp)。

## 7.13 在网上共享 HTML 输出

将 R Markdown 渲染为 HTML 文件的一个吸引人的方面是，这些文件非常容易托管在互联网上，并像共享其他任何网站一样共享它们。本节简要总结了共享您创建的 HTML 文档的众多选项。

### 7.13.1 R 特定服务

RStudio 提供了多种服务，用于将在 R Markdown 中创建的各种类型内容发布到互联网。这些服务使得使用 RStudio IDE 或 rsconnect 包 (Allaire, 2019) 发布内容变得特别容易。

- **RPubs**<sup>4</sup> 允许免费托管静态单文件 R Markdown 内容。可以通过 RStudio IDE 中的发布按钮或 rsconnect::rpubsUpload() 函数轻松发布。有关更多详细信息，请参见 [入门](https://rpubs.com/about/getting-started) 页面。

<sup>4</sup>https://rpubs.com

- **ShinyApps.io**<sup>5</sup> 允许托管需要服务器来运行 R 的动态内容。例如，可以托管包含 Shiny 组件的交互式 R Markdown 文档。<sup>6</sup> ShinyApps.io 是面向 Shiny 应用程序的 RPubs 类似服务。应用程序和交互式 R Markdown 文档可以使用 RStudio IDE 中的推送按钮或 rsconnect::deployApp() 函数发布。有关更多详细信息，请参见 [用户指南](https://docs.rstudio.com/shinyapps.io/)。

- **bookdown.org**<sup>7</sup> 专门为使用 **bookdown** 包编写的图书提供免费托管。您可以使用 bookdown::publish_book() 函数轻松发布图书的静态输出文件。

- **RStudio Connect**<sup>8</sup> 是一款企业级产品，组织可以在自己的服务器上运行。它可以在安全的环境中托管在 R 中创建的各种内容（例如 R Markdown 文档、Shiny 应用程序和 API），并提供文档级访问控制、观看历史记录等功能。内容可以通过手动上传、`rsconnect` 包或基于 Git 的部署发布到 RStudio Connect。

### 7.13.2 静态网站服务

简单来说，一个简单的静态网站由任意数量的 HTML 文件（通常包含 index.html，即主页）、JavaScript、CSS 文件以及图片等其他内容组成。这组文件可以原样托管在 Web 服务器上，并在 Web 浏览器中呈现。

当 R Markdown 渲染为 HTML 输出格式时，结果可以被视为静态网站。网站的复杂程度可以从单个独立的 HTML 文件（即使用默认 `self_contained: true` 选项时获得的文件），到一组文件，或者像基于 **blogdown** 的网站这样复杂的项目（它依赖于静态网站生成器）。有关更多详细信息，请参见 **blogdown** 图书 (Xie et al., 2017) 中关于静态网站的第 2.1 节^9。

<sup>5</sup> https://www.shinyapps.io
<sup>6</sup> 您可以通过在 YAML 元数据中设置 runtime: shiny 或 runtime: shiny_prerendered 选项，在 R Markdown 文档中包含 Shiny 组件。之后您将无法像以前一样将文档渲染为 HTML 文档；相反，您需要使用 rmarkdown::run() 运行文档。要了解更多信息，请参阅 Xie et al. (2018)（[第 19 章](https://bookdown.org/yihui/rmarkdown/Shiny-documents.html)）。
<sup>7</sup> https://bookdown.org/home/about/
<sup>8</sup> https://rstudio.com/products/connect/
<sup>9</sup> https://bookdown.org/yihui/blogdown/static-sites.html

因此，除了 R 特定服务外，您还可以将 HTML 文档托管在许多免费的静态网站托管服务上。R 社区中常用的选项包括：

- **GitHub Pages**^10 使从 GitHub 仓库直接发布 Markdown 和 HTML 内容变得特别容易。您可以指定是托管主分支根目录、主分支上的 docs/ 目录，还是特定的 gh-pages 分支中的内容。发布新内容可以简单到通过 GIT 将新 HTML 文件推送到仓库。

- **GitLab Pages**^11 为 GitLab 仓库提供与 GitHub Pages 类似的功能。GitLab 将内容部署在仓库的 public/ 目录中。要构建和发布内容，您必须提供一个带有说明的 YAML 文件 .gitlab-ci.yml，但 GitLab 提供了许多有用的模板。有关托管渲染后 HTML 内容的示例，请参见 [示例](https://gitlab.com/pages/plain-html/-/tree/master)。

- Netlify 是一个用于构建和部署静态网站内容的平台。它是使用 **blogdown** 和 **pkgdown** 包创建的 Web 内容的流行选择，但它可以托管各种 HTML 文件。有多种不同的发布选项，包括拖放、命令行或从 GitHub 和 GitLab 仓库自动发布。此外，Netlify 还提供许多有用的功能，例如拉取请求中的网站预览。有关更多详细信息，请参见 [Netlify 文档](https://docs.netlify.com) 或 RStudio 网络研讨会 [“短期内共享”](https://rstudio.com/resources/webinars/sharing-on-short-notice-how-to-get-your-materials-online-with-r-markdown/)。

## 7.14 提高 HTML 页面的可访问性

使 HTML 输出文档对视力受损或失明的读者可访问非常重要。这些读者通常不得不使用特殊工具，例如屏幕阅读器，来 *听取* 而不是以视觉方式阅读您的文档。通常，屏幕阅读器只能读出文本，而不能读出（光栅）图像。这意味着您需要为屏幕阅读器提供足够的文本提示。好消息是，通过一些小努力，您实际上可以大大增强文档的可访问性。Jonathan Godfrey 在 [关于制作可访问 R Markdown 文档的文章](https://r-resources.massey.ac.nz/rmarkdown/) 中提供了一些技巧。基于这篇文章，我们下面列出了一些技巧，以方便本书的读者：

<sup>10</sup> https://pages.github.com
<sup>11</sup> https://docs.gitlab.com/ce/user/project/pages/
<sup>12</sup> https://www.netlify.com
<sup>13</sup> https://rstudio.com/resources/webinars/sharing-on-short-notice-how-to-get-your-materials-online-with-r-markdown/

- HTML 文档通常比 PDF 更易于访问。
- 如果可能，请尝试连同 HTML 输出文档一起提供 Rmd 源文档（例如，第 7.7 节演示了一种方法）。如果 HTML 文档中的某些内容不可访问，盲读者可能能够从 Rmd 源文档中理解，或在源文档中进行修复。
- 为您的图形提供信息丰富的文本标签。在 2014 年 useR! 会议上，Jonathan 当面向我解释了这个问题。这是我第一次了解网页上图像 alt 属性的重要性。
- 要理解这个问题，首先您需要知道，网页上的图像是由 HTML 标签 `<img />` 生成的。该标签有一个 src 属性，指向图像的来源，例如 `<imgsrc="foo_figures/image.png"/>`。视力正常的读者可以看到图像，但盲用户很难了解图像的任何信息，因为通常屏幕阅读器无法读取它，尤其是当它是光栅图像（矢量


图形可以更好，例如 SVG）。在这种情况下，提供文本提示很有帮助，屏幕阅读器可以将其读给盲人读者听。此文本提示可以在图像的 alt 属性中提供，alt 代表“替代文本”。

- 对于在 R Markdown 代码块中生成的图像，如果你提供代码块选项 fig.cap（即图片标题），则会生成 alt 属性。或者，你可以使用 Markdown 语法 ![]( ) 插入图像。你在括号中输入图像路径，在方括号中输入 alt 文本，例如，![一段信息性文本](path/to/image.png)。

- alt 文本不会在 HTML 页面上显示给视力正常的读者。但是，当你为图像提供图片标题或替代文本时，rmarkdown::html_document 格式默认会渲染一个可见的图片标题元素。如果你不想要真正的图片标题，可以关闭 fig_caption 选项，例如，

```
output:
html_document:
fig_caption: false
```

在这种情况下，alt 属性仍然会生成，但不再可见。

- 使用 LaTeX 语法（例如，$ $ 或 $$ $$）而非图像来编写数学内容。默认情况下，R Markdown 使用 MathJax 库来渲染数学内容，结果可供屏幕阅读器读取。

- 通过设置代码块选项 comment = "" 来删除代码块文本输出中的前导井号（##）（参见第 11.12 节）。

14 JooYoung Seo 还在 https://jooyoungseo.com/post/ds4blind/ 发布了一篇关于几个帮助视障用户的 R 包的文章。它与 R Markdown 无直接关系，但可以帮助你了解盲人用户如何阅读图表。

我们不是无障碍方面的专家，因此建议你阅读原文以了解更多详情。

## 7.15 给硬核 HTML 用户（*）

在第 6.12 节中，我们提到，如果你觉得 Markdown（由于其简单性）的限制太强，你可以在纯 LaTeX 文档中嵌入代码块，而不是使用 Markdown。同样，如果你熟悉并习惯编写原始 HTML 代码，也可以将代码块与 HTML 混合使用。此类文档的常规文件扩展名为 .Rhtml。

在 Rhtml 文档中，代码块嵌入在 <!--begin.rcode 和 end.rcode--> 之间，内联 R 表达式嵌入在 <!--rinline --> 中。下面是一个完整的 Rhtml 示例。你可以将其保存为名为 test.Rhtml 的文件，并使用 knitr::knit("test.Rhtml") 进行编译。输出将是一个 HTML (.html) 文件。在 RStudio 中，你也可以点击工具栏上的 Knit 按钮来编译文档。

```
<html>
<head>
<title>A minimal knitr example in HTML</title>
<body>
<!--begin.rcode
knitr::opts_chunk$set(fig.width=5, fig.height=5)
end.rcode-->
<p>This is a minimal example that shows how <strong>knitr</strong> works with pure HTML pages.</p>
<p>Boring stuff as usual:</p>
<!--begin.rcode
# a simple calculator
1 + 1
# boring random numbers
set.seed(123)
rnorm(5)
end.rcode-->
<p>We can also produce plots (centered by the option <code>fig.align='center'</code>):</p>
<!--begin.rcode cars-scatter, fig.align='center'
plot(mpg ~ hp, data = mtcars)
end.rcode-->
<p>Errors, messages and warnings can be put into <code><div></code>s with different <code>class</code>es:</p>
<!--begin.rcode
sqrt(-1) # warning
message("knitr says hello to HTML!")
1 + 'a' # mission impossible
end.rcode-->
<p>Well, everything seems to be working. Let's ask R what is the value of &pi;? Of course it is <!--rinline pi -->.</p>
</body>
</html>
```

# 8 Word

要从 R Markdown 生成 Word 文档，可以使用输出格式 word_document。如果你想在文档中包含交叉引用，可以考虑输出格式 bookdown::word_document2，如第 4.7 节所述。

```
---
output:
  word_document: default
  bookdown::word_document2: default # for cross-references
---
```

根据我们的经验，关于 Word 输出最常见的问题是：

- 1. 如何将自定义 Word 模板应用到文档中？
- 2. 如何将在 Word 中所做的更改合并到原始 R Markdown 文档中？
- 3. 如何为单个文档元素设置样式？

我们将在本章中解决这些问题。

## 8.1 自定义 Word 模板

你可以将 Word 模板文档中定义的样式应用到从 R Markdown 生成的新 Word 文档中。此类模板文档也称为“样式参考文档”。关键是，你必须先从 Pandoc 创建此模板文档，然后再更改其中的样式定义。随后，将此模板的路径传递给 word_document 的 reference_docx 选项，例如，

```
---
output:
  word_document:
    reference_docx: "template.docx"
---
```

如我们刚才提到的，文档 `template.docx` 必须从 Pandoc 生成。你可以使用 `word_document` 输出格式从任意 R Markdown 文档创建此模板（该文档的实际内容无关紧要，但应包含你想要设置样式的元素类型）。然后打开 `.docx` 文件，编辑样式。

图 8.1 显示，你可以从 Word 的“开始”选项卡打开“样式”窗口。当你将光标移到文档中的特定元素上时，样式列表中的一个项目会被高亮显示。如果你想修改任何元素的样式，可以单击高亮项目上的下拉菜单，你将看到类似图 8.2 的对话框。

修改完样式后，你可以保存文档（使用一个不会被意外覆盖的文件名），并将其用作未来 Word 文档的模板。当 Pandoc 使用参考文档（模板）渲染新 Word 文档时，它会读取模板中的样式并将其应用到新文档中。

你可以观看 https://vimeo.com/110804387 上的短视频，或阅读 https://rmarkdown.rstudio.com/articles_docx.html 上的文章，以获取有关如何创建带有自定义样式的 Word 模板的更详细说明。

有时，查找元素的样式名称可能并不直接。同一元素可能应用了多个样式，你只会在样式列表中看到其中一个被高亮显示。可能需要一些猜测和在线搜索才能找出你想要修改的实际样式。例如，你必须单击“管理样式”按钮（图 8.1 中样式列表底部从左到右的第三个按钮），并在找到“表格”样式（见图 8.3）之前滚动大量样式名称。然后你可以为表格修改此样式（例如，添加边框）。

自定义 Word 模板

Yihui Xie

2020-01-06

文档。Markdown 是一种用于 PDF 和 MS Word 文档的简单格式语法。有关 http://rmarkdown.rstudio.com 的更多详情。Knit 按钮：将生成一个文档，其中包含嵌入在如下 R 代码块中的任何 R 代码块的输出：

```
dist
0 Min. : 2.00
0 1st Qu.: 26.00
0 Median : 36.00
```

图 8.1：查找特定文档元素的样式。

## 8.2 R Markdown 与 Word 之间的双向工作流

虽然从 R Markdown 生成 Word 文档很容易，但当其他人编辑 Word 文档而你需要手动将更改移植回原始 R Markdown 文档时，事情可能会特别棘手。幸运的是，Noam Ross 为此问题提供了一个有前途的解决方案。redoc 包（https://github.com/noamross/redoc）允许你生成 Word 文档、修订 Word 文档，并将修订后的 Word 文档转换回 R Markdown。请注意，截至撰写本文时（2020 年 6 月），redoc 包仍处于实验阶段，更不幸的是，其作者已暂停开发。无论如何，如果你想尝试，可以从 GitHub 安装该包：

![](img/50df2e4cd922aed887181e4d3351916e_146_0.png)

图 8.2：修改 Word 文档中元素的样式。




remotes::install_github("noamross/redoc")

安装该包后，你可以使用输出格式 redoc::redoc：

```
---
output: redoc::redoc
---
```

### 管理样式

- 加粗
- 副标题
- 细微强调
- 细微引用
- 表格（使用前隐藏）
- 表格 3D 效果 1（使用前隐藏）
- 表格 3D 效果 2（使用前隐藏）
- 表格 3D 效果 3（使用前隐藏）
- 表格题注
- 表格经典 1（使用前隐藏）

表格预览（使用前隐藏）：
+正文
字体：(亚洲) +正文 (Cambria)，(默认) +正文 (Cambria)，左对齐
行距：单倍，段后：
10 磅，孤行/寡行控制

图 8.3：修改 Word 文档中表格的样式。

此输出格式会生成一个 Word 文档，该文档实际上存储了原始的 Rmd 文档，因此该 Word 文档可以转换回 Rmd。Word 中的修订将转换为使用 Critic-Markup 语法（http://criticmarkup.com）书写的文本。例如，{++ important ++} 表示在文本中插入单词“important”。

你可以通过函数 redoc::dedoc() 将 redoc::redoc 生成的 Word 文档转换为 Rmd，例如，redoc::dedoc("file.docx") 将生成 file.Rmd。在此过程中，你可以通过 track_changes 参数决定如何处理 Word 中的修订，例如，你可以接受或拒绝更改，或将修订转换为 CriticMarkup。我们建议使用 track_changes = 'criticmarkup'，以避免修订被永久丢失。

编辑 Word 文档时，你应该编辑那些 _不是_ 由 R Markdown 中的代码块或内联 R 表达式自动生成的部分。例如，如果表格是由代码块中的 knitr::kable() 自动生成的，你绝不能编辑该表格，因为当你通过 dedoc() 将 Word 转换为 Rmd 时，此类更改会丢失。为避免意外编辑代码块自动生成的结果，你可以在 redoc::redoc 格式中将选项 high_tight_outputs 设置为 true，这意味着自动输出将在 Word 中以背景色高亮显示。你应该告诉你的协作者，他们不应触碰 Word 文档中这些高亮显示的部分。

再次说明，**redoc** 包仍处于实验阶段，目前其未来尚不明确，因此这里的介绍有意保持简短。如有疑问，我们建议你阅读其在 GitHub 上的文档。

## 8.3 设置单个元素的样式

由于 Markdown 的简洁性，你可以将一些全局样式应用到 Word 文档（见第 8.1 节），但要为单个元素设置样式并不简单，例如更改某个单词的颜色，或使某个段落居中。

David Gohel 继续致力于让在 R 中处理 Office 文档更加容易，于 2018 年开始开发 **officedown** 包（Gohel and Ross, 2018），该包旨在将一些 **officer**（Gohel, 2020b）功能引入 R Markdown。截至撰写本文时，该包仍处于实验阶段，尽管其初始版本已发布在 CRAN 上。你可以从 CRAN 或 GitHub 安装它：

```
# install from CRAN
install.packages("officedown")
# or GitHub
remotes::install_github("davidgohel/officedown")
```

安装该包后，你需要在 R Markdown 文档中加载它，例如，

```{r, setup, include=FALSE}
library(officedown)
```

**officedown** 包中有一个输出格式 rdocx_document，它默认基于 rmarkdown::word_document，并具有其他一些功能，例如为表格和图形设置样式。

**officedown** 包允许你通过 **officer** 包为特定的 Word 元素设置样式。例如，你可以通过函数 officer::fp_text() 创建样式，并通过内联 R 表达式 ftext() 将该样式应用到一段文本：

---
title: Style text with officedown
output:
  officedown::rdocx_document: default
---

```{r}
library(officedown)
library(officer)
ft <- fp_text(color = 'red', bold = TRUE)
```

# 测试
**officedown** 包是
`r ftext('awesome', ftr=

除了 officer 中的函数外，officedown 还允许你使用一些特殊的

HTML 注释来执行 **officer** 任务。例如，函数 officer::block_pour_docx() 可用于将外部 Word 文档导入当前文档；或者，你也可以在 R Markdown 中使用 HTML 注释：

```
<!---BLOCK_POUR_DOCX{file: 'my-file.docx'}--->
```

这等价于内联 R 表达式：

```
`r block_pour_docx(file = 'my-file.docx')`
```

你还可以使用 **officedown** 和 **officer** 做以下事情：

- 插入分页符。

- 将内容放入多栏布局。

- 更改段落设置。

- 插入目录。

- 更改节的方向（横向或纵向）。

要了解更多关于 **officedown** 的信息，请查看其文档：https://davidgohel.github.io/officedown/。

# 9 多种输出格式

R Markdown 的一个主要优势是，它可以从单一源文件创建多种输出格式，这个源文件可以是一个或多个 Rmd 文档。例如，本书就是用 R Markdown 编写的，并编译为两种格式：用于打印的 PDF 和用于在线版本的 HTML。

有时，让代码块的某个输出元素适用于所有输出格式可能很有挑战性。例如，在 HTML 输出中使用一条 CSS 规则（`img { border-radius: 50%; }`）创建圆角圆形图像极其简单，但在 LaTeX 输出中就不那么简单（通常需要涉及 TikZ 图形）。

有时，某个输出元素就是不可能适用于所有输出格式。例如，你可以使用 **gifski** 包（Ooms, 2018）（见第 4.14 节）轻松创建 GIF 动画，它在 HTML 输出中会完美运行，但如果不额外处理 GIF 文件并使用额外的 LaTeX 包，就无法将这样的动画嵌入 LaTeX 输出。

本章提供了一些可适用于多种格式的示例。如果某个功能仅适用于特定输出格式，我们将向你展示如何根据输出格式有条件地启用或禁用它。

## 9.1 LaTeX 或 HTML 输出

LaTeX 和 HTML 是两种常用的输出格式。函数 `knitr::is_latex_output()` 会告诉你输出格式是否为 LaTeX（包括 Pandoc 输出格式 latex 和 beamer）。类似地，函数 `knitr::is_html_output()` 会告诉你输出格式是否为 HTML。默认情况下，以下 Pandoc 输出格式被视为 HTML 格式：markdown、epub、html、html4、html5、revealjs、s5、slideous 和 slidy。如果你不认为某个 Pandoc 格式是 HTML，可以使用 `excludes` 参数将其排除，例如，

```
# do not treat markdown as an HTML format
knitr::is_html_output(excludes = "markdown")
## [1] FALSE
```

如果某个输出元素只能在 LaTeX 或 HTML 中生成，你可以使用这些函数有条件地生成它。例如，当表格在 PDF 页面上太大时，你可以将表格放在较小字号的 LaTeX 环境中，但这样的 LaTeX 环境当然不适用于 HTML 输出，因此不应包含在 HTML 输出中（如果你想调整 HTML 输出的字号，可以使用 CSS）。下面是一个完整示例：

```
---
title: Render a table in a tiny environment
output:
pdf_document: default
html_document: default
---
```{r, setup, include=FALSE}
knitr::opts_chunk$set(echo = FALSE)
options(knitr.table.format = function() {
  if (knitr::is_latex_output()) 'latex' else 'pandoc'
})
```
The LaTeX environment `tiny` is only generated for LaTeX output.
```{r, include=knitr::is_latex_output()}
knitr::asis_output('\\n\\n\\begin{tiny}' )
```
```{r}
knitr::kable(mtcars)
```
```{r, include=knitr::is_latex_output()}
knitr::asis_output('\\end{tiny}\\n\\n')
```
By comparison, below is the table with the normal font size.
```{r}
knitr::kable(mtcars)
```
```

上面示例中的关键是代码块选项 include = knitr::is_latex_output()。也就是说，环境 \begin{tiny} \end{tiny} 仅在输出格式为

is LaTeX。示例中的两个表格在输出格式不是 LaTeX 时看起来是一样的。

在第 5.1 节中，我们使用这些函数来更改 HTML 和 LaTeX 输出的文本颜色。在第 4.14 节中，我们展示了一个动画示例，该示例也使用了此技巧。生成 HTML 输出动画和 LaTeX 输出静态图像的代码块如下：

```{r animation.hook=if (knitr::is_html_output()) 'gifski'}
for (i in 1:2) {
  pie(c(i %% 2, 6), col = c('red', 'yellow'), labels = NA)
}
```

这些条件函数可以在任何地方使用。你可以在其他代码块选项中使用它们（例如，eval 用于条件评估代码块），或在你的 R 代码中，例如，

```{r, eval=knitr::is_html_output(), echo=FALSE}
cat('You will only see me in HTML output.')
```

```{r}
if (knitr::is_latex_output()) {
  knitr::asis_output('\\n\\n\\begin{tiny}')
}
```

## 9.2 显示 HTML 小部件

HTML 小部件（https://htmlwidgets.org）通常是交互式 JavaScript 应用程序，它们仅在 HTML 输出中工作。如果你将包含 HTML 小部件的 Rmd 文档编织为非 HTML 格式（例如 PDF 或 Word），你可能会看到类似这样的错误消息：

> **错误**：在面向 X 输出的文档中发现生成 HTML 输出的函数。请将此文档的输出类型更改为 HTML。或者，你可以通过在 rmarkdown 文件的 YAML 前置元素中添加此选项来允许非 HTML 格式中的 HTML 输出：
> 
> `always_allow_html: yes`

但是请注意，HTML 输出在非 HTML 格式中不可见。

实际上，比上述错误消息中提到的方案更好的解决方案，但它涉及额外的包。你可以在 R 中安装 **webshot** 包（Chang, 2019），并安装 PhantomJS：

```{r}
install.packages("webshot")
webshot::install_phantomjs()
```

然后，如果你将带有 HTML 小部件的 Rmd 文档编织为非 HTML 格式，HTML 小部件将显示为静态屏幕截图。屏幕截图会在 **knitr** 中自动捕获。bookdown 书籍的第 2.10 节¹ 包含关于更精细控制屏幕截图的更多信息。

## 9.3 嵌入网页

如果你已安装 webshot 包（Chang, 2019）和 PhantomJS（参见第 9.2 节），你可以通过 knitr::include_url() 在输出文档中嵌入任何网页。当你在代码块中将网页的 URL 传递给此函数时，如果输出格式是 HTML，它将生成一个 `<iframe>`（内联框架），而对于其他输出格式，则生成网页的屏幕截图。你可以在内联框架中查看实际页面。例如，如果你正在阅读本书的在线版本，图 9.1 应该会显示我的主页，否则你将看到静态屏幕截图。

¹https://bookdown.org/yihui/bookdown/html-widgets.html

```{r}
knitr::include_url("https://yihui.org")
```

![](img/50df2e4cd922aed887181e4d3351916e_156_0.png)

- 关于
- 博客
- 关于
- 日志

我是一名在 RStudio, PBC 工作的软件工程师。我在爱荷华州立大学统计系获得博士学位。我的论文是《统计学的动态图形与报告》，导师是 Di Cook 和 Heike Hofmann。我开发过一些 R 包，或认真或出于兴趣（或两者兼有），例如 knitr、animation、bookdown、blogdown、xaringan 和 tinytex。我于 2006 年创办了一个名为“统计之都”的中文网站，它已发展成为一个庞大的统计在线社区。我于 2008 年发起了中国 R 会议。我是 GitHub、LyX 和 Pandoc 的忠实粉丝。我讨厌 IE。看到 beamer 幻灯片我就会睡着，并且会对那些使用 \texttt{} 来书写 \texttt{} 的人大喊大叫。我知道自己不能吃代码，所以我几乎每天都做饭，以便让自己远离电脑两个小时。

这是谢益辉的个人主页。2013 年底我从 Ames 乡村大学统计系毕业，终于解决了人生前 30 年被问最多的问题：“你怎么还没毕业？”目前就职于 RStudio。我支持开源，喜欢折腾网站和代码，是一个高度自我驱动的人。打羽毛球爱勾对角，打乒乓球像太极，网球满场子捡球，篮球容易被扇飞，攀岩一次，腿软。宅，口重，嗜辣，屡戒不戒。智商中等偏下，对烤肉和三国杀有不可逾越的认知障碍，实变函数课上曾被老师叫醒。略好读书，偶尔也在网上乱翻帖子，对诗词暧昧状似感兴趣，目前比较中意的一联是：千秋邈矣独留我；百战归来再读书。最喜欢的一首词是：

> 深情似海，阿柒述初度，是何年纪？你的而今还记玩，不是前生尘世。故岁花前，题砖石上，春水园亭里。造君一笑，人间无此欢喜。
> 无奈苍狗重云，红尘鼓动，惆怅体现轻。客气渐多真气少，泪没心灵何已。千古声名，百年担负，事事违初意。心头闲住，儿时那种情味。

© Yihui Xie 2005 - 2020

图 9.1：将 Yihui 的主页作为内联框架或屏幕截图嵌入。

大多数与图形相关的代码块选项也适用于 knitr::include_url()，例如 out.width 和 fig.cap。

如果你已在服务器上公开发布了一个 Shiny 应用，你可以使用 knitr::include_app() 将其包含，其工作方式与 include_url() 相同。bookdown 书籍的第 2.11 节²（Xie, 2016）包含关于 include_app() 和 include_url() 的更多详细信息。

²https://bookdown.org/yihui/bookdown/web-pages-and-shiny-apps.html

## 9.4 并排显示多个图形

你可以使用 fig.show="hold" 并结合 out.width 选项将多个图形并排放置。在下面的示例中，我们设置了 out.width="50%"（输出请参见图 9.2）：

```{r figures-side, fig.show="hold", out.width="50%"}
par(mar = c(4, 4, .1, .1))
plot(cars)
plot(mpg ~ hp, data = mtcars, pch = 19)
```

![](img/50df2e4cd922aed887181e4d3351916e_157_0.png)

图 9.2：并排图形。

这种简单的方法适用于 PDF 和 HTML 输出。

如果你想在图形中有多个图表时使用子图，可以参见第 6.6 节，但请注意子图仅在 LaTeX 输出中受支持。

## 9.5 编写原始内容 (*)

第 6.11 节中介绍的技术实际上是一种通用技术。你可以通过将内容指定为“原始”来保护 Markdown 中的任何复杂原始内容。例如，如果你想编写原始 HTML 内容，可以使用属性 =html：

```{=html}
<p>Any <strong>raw</strong> HTML content works here.
For example, here is a Youtube video:

<iframe width="100%" height="400"
src="https://www.youtube.com/embed/s3JldKoA0zw?rel=0"
frameborder="0" allow="autoplay; encrypted-media"
allowfullscreen></iframe>
```

属性名称是 Pandoc 输出格式名称。如果你想了解输出格式名称，可以在 Rmd 文档中检查下面代码块的输出：

```{r}
knitr::pandoc_to()
```

请注意，原始内容仅对特定输出格式可见。例如，当输出格式为 HTML 时，原始 LaTeX 内容将被忽略。

## 9.6 自定义块 (*)

bookdown 书籍的第 2.7.3 节提到了如何在 R Markdown 中使用自定义块来自定义内容块的外观。这是一种有用的方法，可以让某些内容在你的报告或书中脱颖而出，以确保读者从你的工作中获取关键点。这些块的使用示例包括：

- 显示警告消息，以确保用户在运行分析之前使用的是最新包；
- 在文档开头添加指向包含源代码的 GitHub 仓库的链接；
- 突出显示分析中的关键结果和发现。

3https://bookdown.org/yihui/bookdown/custom-blocks.html

在本节中，我们将解释如何为 PDF 和 HTML 输出创建自己的自定义块。它们可以在 R Markdown 文档中使用相同的格式语法，但需要不同的配置。

### 9.6.1 语法

自定义块的语法基于 Pandoc 的围栏 Div 块。⁴ Div 块非常强大，但目前存在一个问题：它们主要适用于 HTML 输出，而不适用于 LaTeX 输出。

自 rmarkdown 包 1.16 版本起，可以将 Div 块转换为 HTML 和 LaTeX。对于 HTML 输出，块的所有属性都将成为 <div> 标签的属性。例如，Div 可以有一个 ID（#之后），一个或多个类（类名写在 . 之后），以及其他属性。以下 Div 块

```
:::
{#hello .greeting .message width="40%"}
Hello **world**!
:::
```

将转换为以下 HTML 代码：

```html
<div id="hello" class="greeting message" width="40%">
Hello world!
</div>
```

对于 LaTeX 输出，第一个类名将用作 LaTeX 环境名称。你还应该在 Div 块中提供一个名为 data-latex 的属性，它将作为环境的参数。如果环境不需要参数，此属性可以是空字符串。下面我们展示两个简单的示例。第一个示例使用 LaTeX 中的 verbatim 环境，该环境没有任何参数：

```
:::
{.verbatim data-latex=""}
We show some \verbatim_ text here.
:::
```

其 LaTeX 输出将是：

4https://pandoc.org/MANUAL.html#divs-and-spans

```latex
\begin{verbatim}
We show some \emph{verbatim} text here.
\end{verbatim}
```




当块转换为 HTML 时，HTML 代码将为：

```
`<div class="verbatim">`
We show some **verbatim** text here.
`</div>`
```

第二个示例使用 center 和 minipage 环境在页面宽度一半的居中框中显示一些文本。

```
`::: {.center data-latex=""}`
`::: {.minipage data-latex="{\\0.5\\linewidth}"}`
This paragraph will be centered on the page, and
its width is 50% of the width of its parent element.
`:::`
`:::`
```

请注意，我们将 minipage 块嵌套在 center 块中。父块包含子块需要更多的冒号。在上面的示例中，我们为 center 块使用了四个冒号（也可以使用五个或更多）。这两个块将转换为以下 LaTeX 代码：

```
`\begin{center}`
`\begin{minipage}{.5\linewidth}`
This paragraph will be centered on the page, and
its width is 50% of the width of its parent element.
`\end{minipage}`
`\end{center}`
```

对于 HTML 输出，用户可通过 CSS 自行定义 `<div>` 块的外观。同样，对于 LaTeX 输出，若环境尚未定义，可使用命令 `\newenvironment` 来定义环境，或使用 `\renewenvironment` 来重新定义现有的 LaTeX 环境。在 LaTeX 定义中，你可以决定这些块在 PDF 中的外观。这些自定义通常包含在 style.css 或 preamble.tex 等独立文件中，然后在 YAML 选项中引用：

```
---
output:
html_document:
css: style.css
pdf_document:
 includes:
 in_header: preamble.tex
 ---
```

接下来，我们将演示一些使用自定义 CSS 规则和 LaTeX 环境的更高级自定义块。你可以在第 5.8 节中找到另一个示例，其中我们将多个块排列在多列布局中。

### 9.6.2 添加阴影框

首先，我们展示如何在阴影框中包含内容。该框具有黑色背景和带圆角的橙色边框。框内文本为白色。

对于 HTML 输出，我们在 CSS 文件中定义这些规则。如果你不熟悉 CSS，网上有许多免费教程，例如 https://www.w3schools.com/css/。

```
.blackbox {
 padding: 1em;
 background: black;
 color: white;
 border: 2px solid orange;
 border-radius: 10px;
 }
 .center {
 text-align: center;
 }
```

对于 LaTeX 输出，我们创建一个名为 blackbox 的新环境，基于 LaTeX 宏包 framed，具有黑色背景和白色文本：

```
\usepackage{color}
\usepackage{framed}
\setlength{\fboxsep}{.8em}
\newenvironment{blackbox}{
 \definecolor{shadecolor}{rgb}{0, 0, 0} % black
 \color{white}
 \begin{shaded}}
 {\end{shaded}}
```

本书中我们使用了 framed 宏包，因为它相当轻量，但该宏包无法绘制带圆角的彩色边框。要实现后者，你需要更高级的 LaTeX 宏包，例如 **tcolorbox**（https://c-tan.org/pkg/tcolorbox），它提供了一组非常灵活的选项来创建阴影框。你可以在其文档中找到许多示例。下面的 LaTeX 环境将创建一个与上述 CSS 示例外观相似的阴影框：

```
\usepackage{tcolorbox}

\newtcolorbox{blackbox}{ colback=black, colframe=orange, coltext=white, boxsep=5pt, arc=4pt}
```

现在我们可以在 PDF 和 HTML 输出格式中使用自定义框。该框的源代码为：

```
::: {.blackbox data-latex=""}
::: {.center data-latex=""}
**NOTICE!**
:::
Thank you for noticing this **new notice**! Your noticing it has been noted, and _will be reported to the authorities_!
:::
```

输出为：

![](img/50df2e4cd922aed887181e4d3351916e_162_0.png)

### 9.6.3 包含图标

我们可以通过在自定义块中包含图像来使其更具视觉吸引力。图像也是传达块内容的有效方式。对于以下示例，我们假设正在使用下面的目录结构，这是构建本书所用结构的简化版：

```
directory/
|-- your-report.Rmd
|-- style.css
|-- preamble.tex
|-- images/
   |-- important.png
   |-- note.png
   |-- caution.png
```

在解释所有内容的工作原理之前，我们先展示示例的源代码和输出：

```
::: {.infobox .caution data-latex="{caution}"}
**NOTICE!**

Thank you for noticing this **new notice**! Your noticing it has been noted, and will be reported to the authorities!
:::
```

输出为：

![](img/50df2e4cd922aed887181e4d3351916e_163_0.png)

**注意！**

感谢你注意到这个**新通知**！你的注意已被记录，并将被

对于 HTML 输出，我们可以通过 CSS 中的 background-image 属性向框添加图像。我们将图像插入背景，并在左侧添加足够的内边距，以避免文本与此图像重叠。如果使用本地图像，图像的文件路径是相对于 CSS 文件给出的。例如：

```css
.infobox {
    padding: 1em 1em 1em 4em;
    margin-bottom: 10px;
    border: 2px solid orange;
    border-radius: 10px;
    background: #f5f5f5 5px center/3em no-repeat;
}
```

```css
.caution {
    background-image: url("images/caution.png");
}
```

请注意，我们在外部块中使用了两个类名 .infobox 和 .caution。infobox 类将用于定义带彩色边框的阴影框，而 caution 类将用于包含图像。使用两个类的优点是，我们可以定义带有不同图标的更多块，而无需重复阴影框的设置。例如，如果需要一个警告框，我们只需定义以下 CSS 规则，而无需重复 .infobox 中的规则：

```css
.warning {
    background-image: url("images/warning.png");
}
```

然后你可以使用以下 Markdown 源代码创建警告框：

```markdown
::: {.infobox .warning data-latex="warning"}

Include the actual content here.

:::
```

对于 PDF 输出，我们可以基于前一个示例中定义的 blackbox 环境创建 infobox 环境，并在框的左侧添加图标。

在 LaTeX 环境中包含图像有多种方法。这里仅展示其中一种（它并不精确复制上面 CSS 中定义的框样式）：

```
\newenvironment{infobox}[1]
{
\begin{itemize}
\renewcommand{\labelitemi}{}
\raisebox{- .7height}[0pt][0pt]{
\setkeys{Gin}{width=3em,keepspaceratio}
\includegraphics{images/#1}}
}
\setlength{\fboxsep}{1em}
\begin{blackbox}
\item
}
\end{blackbox}
\end{itemize}
}
```

下面我们展示带有不同图标的更多示例块：

![](img/50df2e4cd922aed887181e4d3351916e_165_0.png)

> **注意！**
> 
> 感谢你注意到这个**新通知**！你的注意已被记录，并*将被报告给有关部门*！

![](img/50df2e4cd922aed887181e4d3351916e_165_1.png)

## 注意！

感谢你注意到这个**新通知**！你的注意已被记录，并将被报告给有关部门！

![](img/50df2e4cd922aed887181e4d3351916e_166_0.png)

## 注意！

感谢你注意到这个**新通知**！你的注意已被记录，并将被报告给有关部门！

![](img/50df2e4cd922aed887181e4d3351916e_166_1.png)

## 注意！

感谢你注意到这个**新通知**！你的注意已被记录，并将被报告给有关部门！

或者，你可以使用 LaTeX 宏包 awesomebox^5 在 PDF 输出中生成带图标的框。该宏包提供了更多可供选择的图标。下面我们给出一个简短示例：有关可能的 LaTeX 环境及其参数，请参阅该宏包文档。

```
---
title: Awesome Boxes
output:
  pdf_document:
    extra_dependencies: awesomebox
---
```

一个注释框：

```
::: {.noteblock data-latex=""}
Thank you for noticing this **new notice**! Your noticing it has been noted, and _will be reported to the authorities_!
:::
```

我们定义了一个 R 函数 'box_args()' 来生成框的参数：

```{r}
box_args <- function(
  vrulecolor = 'white',
  hrule = c('\\abLongLine', '\\abShortLine', ''),
  title = '', vrulewidth = '0pt',
  icon = 'Bomb', iconcolor = 'black'
){
  hrule <- match.arg(hrule)
  sprintf(
    ' %s[%s][\\textbf{%s}]{%s}{\\fa%s}{%s}',
    vrulecolor, hrule, title, vrulewidth, icon, iconcolor
  )
}
```

通过内联 R 表达式向 'awesomeblock' 环境传递一些参数：

```
::: {.awesomeblock data-latex="r box_args(title = 'NOTICE!')"}
Thank you for noticing this **new notice**!
Your noticing it has been noted, and _will be reported to the authorities_!
:::
```





# 10 表格

表格是我们在报告中传达结果的主要方式之一。您可能经常希望调整其外观以满足特定需求。在本章中，我们将介绍可用于自定义表格的技术。本章旨在完成以下任务：

- 展示表格生成函数 knitr::kable() 的所有功能。
- 使用 **kableExtra** 包 (Zhu, 2019) 突出表格的更高级自定义。
- 提供生成表格的其他包列表。

## 10.1 knitr::kable() 函数

**knitr** 中的 **kable()** 函数是一个非常简单的表格生成器，且设计上就很简单。它仅为严格矩形数据（如矩阵和数据框）生成表格。您无法大幅格式化表格单元格或合并单元格。然而，此函数确实拥有大量参数，供您自定义表格外观：

```
kable(x, format, digits = getOption("digits"), row.names = NA,
col.names = NA, align, caption = NULL, label = NULL,
format.args = list(), escape = TRUE, ...)
```

### 10.1.1 支持的表格格式

在大多数情况下，如果您只需要为数据对象 x 生成一个简单表格，knitr::kable(x) 可能就足够了。format 参数会根据 **knitr** 源文档格式自动设置。其可能值包括 pipe（列由管道符分隔的表格）、simple（Pandoc 的简单表格）、latex（LaTeX 表格）、html（HTML 表格）和 rst（reStructuredText 表格）。对于 R Markdown 文档，kable() 默认使用 pipe 格式生成表格，其外观如下：

```r
knitr::kable(head(mtcars[, 1:4]), "pipe")
```

| | mpg | cyl | disp | hp |
|---|---|---|---|---|
| Mazda RX4 | 21.0 | 6 | 160 | 110 |
| Mazda RX4 Wag | 21.0 | 6 | 160 | 110 |
| Datsun 710 | 22.8 | 4 | 108 | 93 |
| Hornet 4 Drive | 21.4 | 6 | 258 | 110 |
| Hornet Sportabout | 18.7 | 8 | 360 | 175 |
| Valiant | 18.1 | 6 | 225 | 105 |

您也可以生成简单表格，或 HTML、LaTeX 和 reStructuredText 格式的表格：

```r
knitr::kable(head(mtcars[, 1:4]), "simple")
```

| | mpg | cyl | disp | hp |
|---|---|---|---|---|
| Mazda RX4 | 21.0 | 6 | 160 | 110 |
| Mazda RX4 Wag | 21.0 | 6 | 160 | 110 |
| Datsun 710 | 22.8 | 4 | 108 | 93 |
| Hornet 4 Drive | 21.4 | 6 | 258 | 110 |
| Hornet Sportabout | 18.7 | 8 | 360 | 175 |
| Valiant | 18.1 | 6 | 225 | 105 |

```r
knitr::kable(mtcars[1:2, 1:2], "html")
```

```
<table>
<thead>
<tr>
<th style="text-align:left;"> </th>
<th style="text-align:right;"> mpg </th>
<th style="text-align:right;"> cyl </th>
</tr>
</thead>
<tbody>
<tr>
<td style="text-align:left;"> Mazda RX4 </td>
<td style="text-align:right;"> 21 </td>
<td style="text-align:right;"> 6 </td>
</tr>
<tr>
<td style="text-align:left;"> Mazda RX4 Wag </td>
<td style="text-align:right;"> 21 </td>
<td style="text-align:right;"> 6 </td>
</tr>
</tbody>
</table>
```

```r
knitr::kable(head(mtcars[, 1:4]), "latex")
```

```
\begin{tabular}{l|r|r|r}
\hline
& mpg & cyl & disp & hp \\
\hline
Mazda RX4 & 21.0 & 6 & 160 & 110 \\
\hline
Mazda RX4 Wag & 21.0 & 6 & 160 & 110 \\
\hline
Datsun 710 & 22.8 & 4 & 108 & 93 \\
\hline
Hornet 4 Drive & 21.4 & 6 & 258 & 110 \\
\hline
Hornet Sportabout & 18.7 & 8 & 360 & 175 \\
\hline
Valiant & 18.1 & 6 & 225 & 105 \\
\hline
\end{tabular}
```

```r
knitr::kable(head(mtcars[, 1:4]), "rst")
```

| \ | mpg | cyl | disp | hp |
| --- | --- | --- | --- | --- |
| Mazda RX4 | 21.0 | 6 | 160 | 110 |
| Mazda RX4 Wag | 21.0 | 6 | 160 | 110 |
| Datsun 710 | 22.8 | 4 | 108 | 93 |
| Hornet 4 Drive | 21.4 | 6 | 258 | 110 |
| Hornet Sportabout | 18.7 | 8 | 360 | 175 |
| Valiant | 18.1 | 6 | 225 | 105 |

请注意，只有 pipe 和 simple 格式是可移植的，即它们适用于任何输出文档格式。其他表格格式仅适用于特定输出格式，例如，format = 'latex' 仅适用于 LaTeX 输出文档。使用特定表格格式将使您拥有更多控制权，代价是牺牲可移植性。

如果您只需要一种不是文档默认格式的表格格式，可以设置全局 R 选项 knitr.table.format，例如，

```
options(knitr.table.format = "latex")
```

此选项也可以是一个返回格式字符串或 NULL 的函数。在 NULL 的情况下，**knitr** 将尝试自动确定适当的格式。例如，我们可以仅在输出格式为 LaTeX 时使用 latex 格式：

```
options(knitr.table.format = function() {
  if (knitr:::is_latex_output())
    "latex" else "pipe"
})
```

### 10.1.2 更改列名

数据框中的列名可能与我们希望向读者显示的不一致。在 R 中，数据的列名通常不使用空格分隔单词，而是使用点或下划线。在表格中读取它们时，这可能感觉不自然。我们可以使用 col.names 参数用新名称向量替换列名。例如，我们将 iris 数据的列名中的点替换为空格：

```r
iris2 <- head(iris)
knitr::kable(iris2, col.names = gsub("[.]", " ", names(iris)))
```

| Sepal Length | Sepal Width | Petal Length | Petal Width | Species |
|---|---|---|---|---|
| 5.1 | 3.5 | 1.4 | 0.2 | setosa |
| 4.9 | 3.0 | 1.4 | 0.2 | setosa |
| 4.7 | 3.2 | 1.3 | 0.2 | setosa |
| 4.6 | 3.1 | 1.5 | 0.2 | setosa |
| 5.0 | 3.6 | 1.4 | 0.2 | setosa |
| 5.4 | 3.9 | 1.7 | 0.4 | setosa |

col.names 参数可以接受任意字符向量（不一定是通过 gsub() 等函数修改后的列名），只要向量长度等于数据对象的列数，例如，

```r
knitr::kable(
  iris,
  col.names = c('We', 'Need', 'Five', 'Names', 'Here')
)
```

### 10.1.3 指定列对齐方式

要更改表格列的对齐方式，可以使用由字符 l（左对齐）、c（居中）和 r（右对齐）组成的向量，或使用单个多字符串进行对齐，因此 kable(..., align = c('c', 'l')) 可以简写为 kable(..., align = 'cl')。默认情况下，数值列右对齐，其他列左对齐。以下是一个示例：

```r
# left, center, center, right, right
knitr::kable(iris2, align = "lccrr")
```

表 10.1：示例表格标题。

| Sepal.Length | Sepal.Width | Petal.Length | Petal.Width | Species |
|---|---|---|---|---|
| 5.1 | 3.5 | 1.4 | 0.2 | setosa |
| 4.9 | 3.0 | 1.4 | 0.2 | setosa |
| 4.7 | 3.2 | 1.3 | 0.2 | setosa |
| 4.6 | 3.1 | 1.5 | 0.2 | setosa |
| 5.0 | 3.6 | 1.4 | 0.2 | setosa |
| 5.4 | 3.9 | 1.7 | 0.4 | setosa |

### 10.1.4 添加表格标题

您可以通过 caption 参数为表格添加标题，例如（输出见表 10.1），

```r
knitr::kable(iris2, caption = "An example table caption.")
```

如我们在第 4.7 节中所述，当表格有标题且输出格式来自 bookdown 时，可以对表格进行交叉引用。

### 10.1.5 格式化数值列

您可以通过 digits 参数设置小数位数的最大值（该参数将传递给 round() 函数），并通过 format.args 设置其他格式参数（将传递给 base R 中的 format() 函数）。首先，我们展示 round() 和 format() 的几个简单示例，以便您稍后在 kable() 中理解这些参数的工作原理：

```r
round(1.234567, 0)
## [1] 1
round(1.234567, digits = 1)
## [1] 1.2
round(1.234567, digits = 3)
## [1] 1.235
format(1000, scientific = TRUE)
## [1] "1e+03"
format(10000.123, big.mark = ",")
## [1] "10,000"
```

然后，我们在表格中对数字进行舍入和格式化：

```r
d <- cbind(X1 = runif(3), X2 = 10^c(3, 5, 7), X3 = rnorm(3,
0, 1000))
# at most 4 decimal places
knitr::kable(d, digits = 4)
```

| X1 | X2 | X3 |
|---|---|---|
| 0.6517 | 1e+03 | -869.5843 |
| 0.0513 | 1e+05 | -1182.8496 |
| 0.9654 | 1e+07 | 69.3775 |

```r
# round columns separately
knitr::kable(d, digits = c(5, 0, 2))
```

| X1 | X2 | X3 |
|---|---|---|
| 0.65170 | 1e+03 | -869.58 |
| 0.05128 | 1e+05 | -1182.85 |
| 0.96539 | 1e+07 | 69.38 |

```r
# do not use the scientific notation
knitr::kable(d, digits = 3,
format.args = list(scientific = FALSE))
```

| X1 | X2 | X3 |
|---|---|---|
| 0.652 | 1000 | -869.584 |
| 0.051 | 100000 | -1182.850 |
| 0.965 | 10000000 | 69.377 |

```r
# add commas to big numbers
knitr::kable(d, digits = 3,
format.args = list(big.mark = ","))
```




scientific = FALSE))

| X1 | X2 | X3 |
|---|---|---|
| 0.652 | 1,000 | -869.584 |
| 0.051 | 100,000 | -1,182.850 |
| 0.965 | 10,000,000 | 69.377 |

### 10.1.6 显示缺失值

默认情况下，缺失值（即 NA）在表中显示为字符串 NA。您可以使用全局 R 选项 `knitr.kable.NA` 将它们替换为其他值，或选择不显示任何内容（即留空 NA 单元格），例如，下面我们在第二个表中将 NA 单元格留空，并在第三个表中显示 **：

```r
d[rbind(c(1, 1), c(2, 3), c(3, 2))] <- NA
knitr::kable(d) # NA is displayed by default
```

| X1 | X2 | X3 |
|---|---|---|
| NA | 1e+03 | -869.58 |
| 0.0513 | 1e+05 | NA |
| 0.9654 | NA | 69.38 |

```r
# replace NA with empty strings
opts <- options(knitr.kable.NA = "")
knitr::kable(d)
```

| X1 | X2 | X3 |
|---|---|---|
| | 1e+03 | -869.58 |
| 0.0513 | 1e+05 | |
| 0.9654 | | 69.38 |

```r
options(knitr.kable.NA = "**")
knitr::kable(d)
```

| X1 | X2 | X3 |
|---|---|---|
| ** | 1e+03 | -869.58 |
| 0.0513 | 1e+05 | ** |
| 0.9654 | ** | 69.38 |

```r
options(opts) # restore global R options
```

### 10.1.7 转义特殊字符

如果您熟悉 HTML 或 LaTeX，就会知道这些语言中包含一些特殊字符。为了生成安全的输出，`kable()` 将默认通过参数 `escape = TRUE` 转义这些特殊字符，这意味着所有字符都将原样生成，且特殊字符将失去其特殊含义。例如，对于 HTML 表格，`>` 将被替换为 `>`，而 `_` 将被转义为 `\_`。对于 LaTeX 表格也是如此。如果您是专家并且知道如何正确使用特殊字符，可以通过 `escape = FALSE` 禁用此参数。在下面的第二个表中，我们包含了一些含有特殊字符 `$`、`\` 和 `_` 的 LaTeX 数学表达式：

```r
m <- lm(dist ~ speed, data = cars)
d <- coef(summary(m))
knitr::kable(d)
```

| | Estimate | Std. Error | t value | Pr(>|t|) |
|---|---|---|---|---|
| (Intercept) | -17.579 | 6.7584 | -2.601 | 0.0123 |
| speed | 3.932 | 0.4155 | 9.464 | 0.0000 |

```r
# add a few math expressions to row and column names
rownames(d) <- c("$\\beta_0$", "$\\beta_1$")
colnames(d)[4] <- "$P(T > |t|)$"
knitr::kable(d, escape = FALSE)
```

| | Estimate | Std. Error | t value | P(T > |t|) |
|---|---|---|---|---|
| \(\beta_0\) | -17.579 | 6.7584 | -2.601 | 0.0123 |
| \(\beta_1\) | 3.932 | 0.4155 | 9.464 | 0.0000 |

如果不使用 `escape = FALSE`，特殊字符将被转义或替换。例如，`$` 将被转义为 `\$`，`\_` 将被转义为 `\\_`，而 `\\` 将被替换为 `\textbackslash{}`：

```r
knitr::kable(d, format = "latex", escape = TRUE)
```

\begin{tabular}{l|r|r|r|r}
\hline
& Estimate & Std. Error & t value & \$P(T > |t|)\\
\hline
\textbackslash{}\textbackslash{}\beta\_0\$ & -17.579 & 6.7584 & -2.601 & 0.0123\\
\hline
\textbackslash{}\textbackslash{}\beta\_1\$ & 3.932 & 0.4155 & 9.464 & 0.0000\\
\hline
\end{tabular}

其他常见的 LaTeX 特殊字符包括 `#`、`%`、`&`、`{` 和 `}`。常见的 HTML 特殊字符包括 `&`、`<`、`>` 和 `"`。使用 `escape = FALSE` 生成表格时需要谨慎，并确保以正确的方式使用特殊字符。在 LaTeX 表格的列名或标题中包含 `%` 或 `_` 而未意识到它们是特殊字符的情况下使用 `escape = FALSE` 是一个非常错误的做法。

如果您不确定如何正确转义特殊字符，knitr 中有两个内部辅助函数。以下是一些示例：

```r
knitr:::escape_latex(c("100%", "# a comment", "column_name"))
```

## [1] "100\\%" "\\# a comment" "column\\_name"

```r
knitr:::escape_html(c("<address>", "x = \\"character\\"",
"a & b"))
```

## [1] "<address>"
## [2] "x = \"character\""
## [3] "a & b"

### 10.1.8 并排显示多个表格

您可以将数据框或矩阵的列表传递给 `kable()` 以生成并排显示的多个表格。例如，表 10.2 包含以下代码生成的两个表格：

```r
d1 <- head(cars, 3)
d2 <- head(mtcars[, 1:3], 5)
knitr::kable(
  list(d1, d2),
```

表 10.2：并排放置的两个表格。

| speed | dist | | mpg | cyl | disp |
|---|---|---|---|---|---|
| 4 | 2 | Mazda RX4 | 21.0 | 6 | 160 |
| 4 | 10 | Mazda RX4 Wag | 21.0 | 6 | 160 |
| 7 | 4 | Datsun 710 | 22.8 | 4 | 108 |
| | | Hornet 4 Drive | 21.4 | 6 | 258 |
| | | Hornet Sportabout | 18.7 | 8 | 360 |

```r
caption = 'Two tables placed side by side.',
booktabs = TRUE, valign = 't'
)
```

请注意，此功能仅适用于 HTML 和 PDF 输出。

如果您希望在并排放置表格时能够单独自定义每个表格，可以使用 `kables()` 函数（`kable()` 的复数形式），并将 `kable()` 对象的列表传递给它。例如，在表 10.3 中，我们更改了左表的列名，并将右表的小数位数设置为零：

```r
# data objects d1 and d2 are from the previous code chunk
knitr::kables(
  list(
    # the first kable() to change column names
    knitr::kable(
      d1, col.names = c('SPEED', 'DISTANCE'), valign = 't'
    ),
    # the second kable() to set the digits option
    knitr::kable(d2, digits = 0, valign = 't')
  ),
  caption = 'Two tables created by knitr::kables().'
```

### 10.1.9 从 for 循环生成多个表格 (*)

关于 `kable()` 的一个常见误解是它在 for 循环内无法工作。此问题并非 `kable()` 特有，在许多其他包中也存在。原因有点复杂。如果您有兴趣了解技术细节，可以在博客文章“The Ghost Printer behind Toplevel R Expressions”中找到解释。¹

表 10.3：由 knitr::kable() 创建的两个表格。

| SPEED | DISTANCE | | mpg | cyl | disp |
|---|---|---|---|---|---|
| 4 | 2 | Mazda RX4 | 21 | 6 | 160 |
| 4 | 10 | Mazda RX4 Wag | 21 | 6 | 160 |
| 7 | 4 | Datsun 710 | 23 | 4 | 108 |
| | | Hornet 4 Drive | 21 | 6 | 258 |
| | | Hornet Sportabout | 19 | 8 | 360 |

您可能期望以下代码块生成三个表格，但它不会：

```{r}
for (i in 1:3) {
  knitr::kable(head(iris))
}
```

您必须显式打印 `kable()` 的结果，并应用代码块选项 `results = 'asis'`，例如，

```{r, results='asis'}
for (i in 1:3) {
  print(knitr::kable(head(iris)))
}
```

¹https://yihui.org/en/2017/06/top-level-r-expressions/

一般来说，当从 for 循环生成输出时，我们建议在每个输出元素后添加几个换行符 (`\n`) 或 HTML 注释 (` -->`) 以清晰地分隔所有输出元素，例如，

```{r, results='asis'}
for (i in 1:3) {
  print(knitr::kable(head(iris), caption = 'A caption.'))
  cat('\n\n -->\n\n')
}
```

如果没有这些分隔符，Pandoc 可能无法识别各个元素。例如，当图表后紧跟一个表格时，表格将无法被识别：

![ ](logo.png)

| | mpg | cyl | disp | hp |
|---|---|---|---|---|
| Mazda RX4 | 21.0 | 6 | 160 | 110 |
| Mazda RX4 Wag | 21.0 | 6 | 160 | 110 |

但如果有这样的清晰分隔，则会被识别（注意我们在图像下方添加了一个空行）：

![ ](logo.png)

| | mpg | cyl | disp | hp |
|---|---|---|---|---|
| Mazda RX4 | 21.0 | 6 | 160 | 110 |
| Mazda RX4 Wag | 21.0 | 6 | 160 | 110 |

或

![ ](logo.png)
<!-- --->

| | mpg | cyl | disp | hp |
|---|---|---|---|---|
| Mazda RX4 | 21.0 | 6 | 160 | 110 |
| Mazda RX4 Wag | 21.0 | 6 | 160 | 110 |

### 10.1.10 自定义 LaTeX 表格 (*)

如果您只需要 LaTeX 输出格式，可以在 `kable()` 中使用一些额外选项。请注意，这些选项在 HTML 等其他输出类型中将被忽略。除非您已全局设置表格格式选项（参见第 10.1.1 节），否则在本节的示例中，您必须显式使用 `kable()` 的 `format` 参数，例如，

```r
knitr::kable(iris2, format = "latex", booktabs = TRUE)
```

当为表格分配标题时（参见第 10.1.4 节），`kable()` 将使用 table 环境来包含表格，即，

\begin{table}
% the table body (usually the tabular environment)
\end{table}

您可以通过 `table.envir` 参数更改此环境，例如，

```r
knitr::kable(cars[1:2, ], format = "latex", table.envir = "figure")
```

\begin{figure}
\begin{tabular}{r|r}
\hline
speed & dist\\
\hline
4 & 2\\
\hline
4 & 10\\
\hline
\end{tabular}
\end{figure}

表格的浮动位置由 `position` 参数控制。例如，我们可以尝试通过 `position = "!b"` 强制表格浮动到页面底部：

```r
knitr::kable(cars[1:2, ], format = "latex", table.envir = "table",



position = "!b")

```
\begin{table}[!b]
\begin{tabular}{r|r}
\hline
speed & dist\\
\hline
4 & 2\\
\hline
4 & 10\\
\hline
\end{tabular}
\end{table}
```

当表格有标题时，你也可以通过 caption.short 参数为其指定一个简短标题，例如，

```
knitr::kable(iris2, caption = "A long long long caption!",
caption.short = "A short one.")
```

简短标题会放入 LaTeX 的 \caption[]{} 命令的方括号中，并且常用于 PDF 输出文档的表格列表中（如果未提供简短标题，则会在那里显示完整标题）。

如果你熟悉用于出版质量表格的 LaTeX 宏包 booktabs²，可以设置 booktabs = TRUE，例如，

²https://ctan.org/pkg/booktabs

```
iris3 <- head(iris, 10)
knitr::kable(iris3, format = "latex", booktabs = TRUE)
```

| Sepal.Length | Sepal.Width | Petal.Length | Petal.Width | Species |
|---|---|---|---|---|
| 5.1 | 3.5 | 1.4 | 0.2 | setosa |
| 4.9 | 3.0 | 1.4 | 0.2 | setosa |
| 4.7 | 3.2 | 1.3 | 0.2 | setosa |
| 4.6 | 3.1 | 1.5 | 0.2 | setosa |
| 5.0 | 3.6 | 1.4 | 0.2 | setosa |
| 5.4 | 3.9 | 1.7 | 0.4 | setosa |
| 4.6 | 3.4 | 1.4 | 0.3 | setosa |
| 5.0 | 3.4 | 1.5 | 0.2 | setosa |
| 4.4 | 2.9 | 1.4 | 0.2 | setosa |
| 4.9 | 3.1 | 1.5 | 0.1 | setosa |

请注意，当你为 R Markdown 文档需要额外的 LaTeX 宏包（如 **booktabs**）时，必须在 YAML 中声明这些宏包（有关如何操作，请参见第 6.4 节）。

根据参数 booktabs 是 TRUE 还是 FALSE（默认值），表格外观不同。对于 booktabs = FALSE：

- 表格列由垂直线分隔。你可以通过 vline 参数显式删除垂直线，例如，`knitr::kable(iris, vline = "")`（默认值为 `vline = "|"`）。你可以将此选项设置为全局 R 选项，因此不需要为每个表格单独设置，例如，`options(knitr.table.vline = "")`。

- 水平线可以通过参数 `toprule`、`midrule`、`linesep` 和 `bottomrule` 定义。它们的默认值均为 `\hline`。

对于 booktabs = TRUE：

- 表格中没有垂直线，但你可以通过 vline 参数添加这些线。

- 表格仅为表头和底部行设置水平线。默认参数值为 `toprule = "\\toprule"`、`midrule = "\\midrule"` 和 `bottomrule = "\\bottomrule"`。默认情况下每五行会添加一个行间距。这由参数 `linesep` 控制，其默认值为 `c("", "", "", "", "\\addlinespace")`。如果你想每三行添加一个间距，可以这样做：

```
knitr::kable(iris3, format = "latex", linesep = c("", "", "\\addlinespace"), booktabs = TRUE)
```

| Sepal.Length | Sepal.Width | Petal.Length | Petal.Width | Species |
|---|---|---|---|---|
| 5.1 | 3.5 | 1.4 | 0.2 | setosa |
| 4.9 | 3.0 | 1.4 | 0.2 | setosa |
| 4.7 | 3.2 | 1.3 | 0.2 | setosa |
| 4.6 | 3.1 | 1.5 | 0.2 | setosa |
| 5.0 | 3.6 | 1.4 | 0.2 | setosa |
| 5.4 | 3.9 | 1.7 | 0.4 | setosa |
| 4.6 | 3.4 | 1.4 | 0.3 | setosa |
| 5.0 | 3.4 | 1.5 | 0.2 | setosa |
| 4.4 | 2.9 | 1.4 | 0.2 | setosa |
| 4.9 | 3.1 | 1.5 | 0.1 | setosa |

如果你想完全删除行间距，可以使用 linesep = ''。

有时你的表格可能超过一页。在这种情况下，你可以使用 longtable = TRUE 参数，它使用 LaTeX 宏包 longtable³ 将表格跨多页。

³https://ctan.org/pkg/longtable

当表格包含在表格环境中时（即，当表格有标题时），默认情况下表格居中对齐。如果你不想让表格居中，请使用 centering = FALSE 参数。

### 10.1.11 自定义 HTML 表格（*）

如果你想自定义通过 knitr::kable(format = "html") 生成的表格，除了前面各节提到的常用参数外，只有一个额外参数：table.attr。该参数允许你向 <table> 标签添加任意属性。例如：

```
knitr::kable(mtcars[1:2, 1:2], table.attr = "class=\"striped\"",
format = "html")
```

```
<table class="striped">
<thead>
<tr>
  <th style="text-align:left;"> </th>
  <th style="text-align:right;"> mpg </th>
  <th style="text-align:right;"> cyl </th>
</tr>
</thead>
<tbody>
<tr>
  <td style="text-align:left;"> Mazda RX4 </td>
  <td style="text-align:right;"> 21 </td>
  <td style="text-align:right;"> 6 </td>
</tr>
<tr>
<td style="text-align:left;"> Mazda RX4 Wag </td>
<td style="text-align:right;"> 21 </td>
<td style="text-align:right;"> 6 </td>
</tr>
</tbody>
</table>
```

我们向表格添加了一个名为 striped 的 class。然而，仅有一个类名不足以改变表格的外观。你必须为该类定义 CSS 规则。例如，要制作奇偶行颜色不同的斑马纹表格，可以为偶数行或奇数行添加浅灰色背景：

```
.striped tr:nth-child(even) { background: #eee; }
```

上述 CSS 规则意味着，所有行号为偶数（:nth-child(even)）且是 striped 类元素子元素的行（即 `<tr>` 标签）将具有背景色 #eee。

少量 CSS 就能让普通 HTML 表格看起来体面。图 10.1 是应用了以下 CSS 规则的 HTML 表格截图：

```
table {
  margin: auto;
  border-top: 1px solid #666;
  border-bottom: 1px solid #666;
}
table thead th { border-bottom: 1px solid #ddd; }
th, td { padding: 5px; }
thead, tfoot, tr:nth-child(even) { background: #eee; }
```

| Sepal.Length | Sepal.Width | Petal.Length | Petal.Width | Species |
|---|---|---|---|---|
| 5.1 | 3.5 | 1.4 | 0.2 | setosa |
| 4.9 | 3.0 | 1.4 | 0.2 | setosa |
| 4.7 | 3.2 | 1.3 | 0.2 | setosa |
| 4.6 | 3.1 | 1.5 | 0.2 | setosa |
| 5.0 | 3.6 | 1.4 | 0.2 | setosa |

图 10.1：使用 HTML 和 CSS 创建的斑马纹表格。

## 10.2 kableExtra 包

kableExtra 包（Zhu, 2019）旨在扩展使用 knitr::kable() 生成的表格的基本功能（请参见第 10.1 节）。由于 knitr::kable() 设计初衷就是简单（请随意将其理解为“Yihui 很懒”），它确实缺少许多其他包中常见的功能，而 kableExtra 完美填补了这一空白。kableExtra 最令人惊叹的地方在于，其大多数表格功能同时适用于 HTML 和 PDF 格式（例如，制作如图 10.1 所示的斑马纹表格）。

该包可以像往常一样从 CRAN 安装，或者你可以尝试 GitHub 上的开发版本（https://github.com/haozhu233/kableExtra）：

```
# install from CRAN
install.packages("kableExtra")
# install the development version
remotes::install_github("haozhu233/kableExtra")
```

该包在 https://haozhu233.github.io/kableExtra/ 上有详尽的文档，提供了大量示例，说明如何为 HTML 或 LaTeX 输出自定义 kable() 的输出。我们建议你自行阅读其文档，本节将仅展示少量示例。

kableExtra 包支持管道操作符 %>%。你可以将 kable() 的输出管道传递给 kableExtra 的样式函数，例如，

```
library(knitr)
library(kableExtra)
kable(iris) %>%
kable_styling(latex_options = "striped")
```

### 10.2.1 设置字体大小

kableExtra 中的 kable_styling() 函数允许你对整个表格进行样式设置。例如，你可以指定表格在页面上的对齐方式、宽度和字体大小。以下是使用较小字体大小的示例：

```
kable(head(iris, 5), booktabs = TRUE) %>%
kable_styling(font_size = 8)
```

| Sepal.Length | Sepal.Width | Petal.Length | Petal.Width | Species |
|---|---|---|---|---|
| 5.1 | 3.5 | 1.4 | 0.2 | setosa |
| 4.9 | 3.0 | 1.4 | 0.2 | setosa |
| 4.7 | 3.2 | 1.3 | 0.2 | setosa |
| 4.6 | 3.1 | 1.5 | 0.2 | setosa |
| 5.0 | 3.6 | 1.4 | 0.2 | setosa |

### 10.2.2 设置特定行/列的样式

函数 row_spec() 和 column_spec() 分别用于设置单个行和列的样式。在下面的示例中，我们将第一行设置为粗体和斜体，为第二行和第三行添加黑色背景并将字体颜色改为白色，给第四行加下划线并更改其字体，旋转第五行，并给第五列加删除线：

```
kable(head(iris, 5), align = 'c', booktabs = TRUE) %>%
row_spec(1, bold = TRUE, italic = TRUE) %>%
row_spec(2:3, color = 'white', background = 'black') %>%
row_spec(4, underline = TRUE, monospace = TRUE) %>%
row_spec(5, angle = 45) %>%
column_spec(5, strikeout = TRUE)
```

| Sepal.Length | Sepal.Width | Petal.Length | Petal.Width | Species |
|---|---|---|---|---|
| 5.1 | 3.5 | 1.4 | 0.2 | setosa |
| 4.9 | 3.0 | 1.4 | 0.2 | setosa |
| 4.7 | 3.2 | 1.3 | 0.2 | setosa |
| 4.6 | 3.1 | 1.5 | 0.2 | setosa |
| 5.0 | 3.6 | 1.4 | 0.2 | setosa |

同样，你可以使用 cell_spec() 函数设置单个单元格的样式。





### 10.2.3 分组行/列

行和列可以分别通过函数 `pack_rows()` 和 `add_header_above()` 进行分组。你也可以通过 `collapse_rows()` 折叠行，因此一个单元格可以跨越多行。下面是一个显示带分组列的自定义表头的示例：

```
iris2 <- iris[1:5, c(1, 3, 2, 4, 5)]
names(iris2) <- gsub('\.[.]+', '', names(iris2))
kable(iris2, booktabs = TRUE) %>%
add_header_above(c("Length" = 2, "Width" = 2, " " = 1)) %>%
add_header_above(c("Measurements" = 4, "More attributes" = 1))
```

| 度量 | | | | 更多属性 |
|---|---|---|---|---|
| 长度 | | 宽度 | | |
| 萼片 | 花瓣 | 萼片 | 花瓣 | 物种 |
| 5.1 | 1.4 | 3.5 | 0.2 | setosa |
| 4.9 | 1.4 | 3.0 | 0.2 | setosa |
| 4.7 | 1.3 | 3.2 | 0.2 | setosa |
| 4.6 | 1.5 | 3.1 | 0.2 | setosa |
| 5.0 | 1.4 | 3.6 | 0.2 | setosa |

在 `add_header_above()` 的命名向量中，名称是要在表头中显示的文本，向量的整数值表示名称应跨越多少列，例如，"Length" = 2 表示 Length 应跨越两列。

下面是 `pack_rows()` 的示例。其 index 参数的含义与我们刚才解释的 `add_header_above()` 参数相似。

```
iris3 <- iris[c(1:2, 51:54, 101:103), ]
kable(iris3[, 1:4], booktabs = TRUE) %>%
pack_rows(index = c("setosa" = 2, "versicolor" = 4, "virginica" = 3)
)
```

| | 萼片长度 | 萼片宽度 | 花瓣长度 | 花瓣宽度 |
|---|---|---|---|---|
| setosa | | | | |
| 1 | 5.1 | 3.5 | 1.4 | 0.2 |
| 2 | 4.9 | 3.0 | 1.4 | 0.2 |
| versicolor | | | | |
| 51 | 7.0 | 3.2 | 4.7 | 1.4 |
| 52 | 6.4 | 3.2 | 4.5 | 1.5 |
| 53 | 6.9 | 3.1 | 4.9 | 1.5 |
| 54 | 5.5 | 2.3 | 4.0 | 1.3 |
| virginica | | | | |
| 101 | 6.3 | 3.3 | 6.0 | 2.5 |
| 102 | 5.8 | 2.7 | 5.1 | 1.9 |
| 103 | 7.1 | 3.0 | 5.9 | 2.1 |

### 10.2.4 在 LaTeX 中缩小宽表格

有些功能特定于 HTML 或 LaTeX 输出格式。例如，横向页面仅在 LaTeX 中有意义，因此 **kableExtra** 中的 `landscape()` 函数仅适用于 LaTeX 输出。下面我们展示一个缩小表格以适应页面的示例（否则它会太宽）：

```
tab <- kable(tail(mtcars, 5), booktabs = TRUE)
tab # original table (too wide)
```

| | mpg | cyl | disp | hp | drat | wt | qsec | vs | am | gear | carb |
|---|---|---|---|---|---|---|---|---|---|---|---|
| Lotus Europa | 30.4 | 4 | 95.1 | 113 | 3.77 | 1.513 | 16.9 | 1 | 1 | 5 | 2 |
| Ford Pantera L | 15.8 | 8 | 351.0 | 264 | 4.22 | 3.170 | 14.5 | 0 | 1 | 5 | 4 |
| Ferrari Dino | 19.7 | 6 | 145.0 | 175 | 3.62 | 2.770 | 15.5 | 0 | 1 | 5 | 6 |
| Maserati Bora | 15.0 | 8 | 301.0 | 335 | 3.54 | 3.570 | 14.6 | 0 | 1 | 5 | 8 |
| Volvo 142E | 21.4 | 4 | 121.0 | 109 | 4.11 | 2.780 | 18.6 | 1 | 1 | 4 | 2 |

```
tab %>%
kable_styling(latex_options = "scale_down")
```

| | mpg | cyl | disp | hp | drat | wt | qsec | vs | am | gear | carb |
|---|---|---|---|---|---|---|---|---|---|---|---|
| Lotus Europa | 30.4 | 4 | 95.1 | 113 | 3.77 | 1.513 | 16.9 | 1 | 1 | 5 | 2 |
| Ford Pantera L | 15.8 | 8 | 351.0 | 264 | 4.22 | 3.170 | 14.5 | 0 | 1 | 5 | 4 |
| Ferrari Dino | 19.7 | 6 | 145.0 | 175 | 3.62 | 2.770 | 15.5 | 0 | 1 | 5 | 6 |
| Maserati Bora | 15.0 | 8 | 301.0 | 335 | 3.54 | 3.570 | 14.6 | 0 | 1 | 5 | 8 |
| Volvo 142E | 21.4 | 4 | 121.0 | 109 | 4.11 | 2.780 | 18.6 | 1 | 1 | 4 | 2 |

如果你查看的是 HTML 版本，将看不到上述两个表格之间的任何差异。

## 10.3 其他用于创建表格的包

有许多其他 R 包可用于生成表格。我介绍 `kable()`（第 10.1 节）和 `kableExtra`（第 10.2 节）的主要原因并非因为它们比其他包更好，而是因为我只熟悉这两个。接下来我将列出我知道但不太熟悉的包。你可以自行查看，并决定哪个最适合你的目的。

- flextable (Gohel, 2020a) 和 huxtable (Hugh-Jones, 2020)：如果你正在寻找支持最广泛输出格式的表格包，flextable 和 huxtable 可能是两个最佳选择。它们都支持 HTML、LaTeX 和 Office 格式，并包含大多数常见表格功能（例如，条件格式化）。有关 flextable 的更多信息可在 https://davidgohel.github.io/flextable/ 找到，huxtable 的文档位于 https://hughjonesd.github.io/huxtable/。

- gt (Iannone et al., 2020b)：允许你通过组合表格的不同部分来构建表格，例如表头（标题和副标题）、列标签、表格主体、行组标签和表格页脚。某些部分是可选的。你还可以格式化数字并为单元格添加背景阴影。目前 gt 主要支持 HTML 输出。你可以在 https://gt.rstudio.com 上找到更多相关信息。

- formattable (Ren and Russell, 2016)：提供一些实用函数来格式化数字（例如，`percent()` 和 `accounting()`），以及用于设置表格列样式的函数（例如，格式化文本、使用背景阴影或彩色条注释数字，或在单元格中添加图标）。与 gt 类似，此包也主要支持 HTML 格式。你可以从其 GitHub 项目 https://github.com/renkun-ken/formattable 中找到更多信息。

- DT (Xie et al., 2020a)：作为其作者，我认为我对这个包比较熟悉，但我没有为它单独开设一节，因为它只支持 HTML 格式。DT 构建在 JavaScript 库 DataTables 之上，可以将静态表格转换为 HTML 页面上的交互式表格。你可以对表格进行排序、搜索和分页。DT 还支持格式化单元格，可与 Shiny 配合构建交互式应用程序，并包含大量 DataTables 扩展（例如，你可以将表格导出到 Excel，或交互式重新排序列）。有关更多信息，请参阅包仓库：https://github.com/rstudio/DT。

坦白说，我自己很少使用表格，因此学习如何创建复杂表格的动力不高。

如果你需要支持 LaTeX 和 Word 等其他输出格式，gtsummary 包 (Sjoberg et al., 2020) 在 gt 的基础上做了一些扩展，看起来非常有前景：https://github.com/ddsjoberg/gtsummary。

- reactable (Lin, 2020)：与 DT 类似，此包也基于 JavaScript 库创建交互式表格。坦白说，在我看来，它在几个方面比 DT 更出色（例如行分组和聚合，以及嵌入 HTML 小部件）。如果 reactable 在 2015 年就存在，我就不会开发 DT。话虽如此，reactable 不包含 DT 的所有功能，因此你可以阅读其文档，看看哪个更适合你的目的：https://glin.github.io/reactable/。

- rhandsontable (Owen, 2018)：也与 DT 类似，并具有 Excel 风格（例如，你可以直接在表格中编辑数据）。访问 https://jrowen.github.io/rhandsontable/ 了解更多信息。

- pixiedust (Nutter, 2020)：功能是为通过 broom 包 (Robinson et al., 2020) 转换的模型（例如线性模型）创建表格。它支持 Markdown、HTML 和 LaTeX 输出格式。其仓库位于 https://github.com/nutterb-/pixiedust。

- stargazer (Hlavac, 2018)：功能是格式化回归模型和汇总统计表格。该包可在 CRAN 上获得：https://cran.r-project.org/package=stargazer。

- xtable (Dahl et al., 2019)：也许是创建表格最古老的包——第一个版本发布于 2000 年。它同时支持 LaTeX 和 HTML 格式。该包可在 CRAN 上获得：https://cran.r-project.org/package=xtable。

我不会介绍其余的包，而只是在此列出它们：tables (Murdoch, 2020)、pander (Daróczi and Tsegelskyi, 2018)、tangram (Garrett, 2020)、ztable (Moon, 2018) 和 condformat (Oller Moreno, 2020)。

# 11 块选项

如图 2.1 所示，R 包 **knitr** 在 R Markdown 中起着关键作用。在本章和接下来的三章中，我们展示了一些与 **knitr** 相关的示例。

有超过 50 个块选项可用于在处理 R 块时精细调整 **knitr** 的行为。有关完整选项列表，请参阅在线文档 https://yihui.org/knitr/options/。为方便起见，我们还在本书附录 A 中提供了文档副本。

在以下各节中，我们仅展示将块选项应用于单个代码块的示例。但是，请注意，任何块选项也可以全局应用于整个文档，因此你不必在每个代码块中重复选项。要全局设置块选项，请在代码块中（通常是文档中的第一个）调用 `knitr::opts_chunk$set()`，例如，

````
```{r, include=FALSE}
knitr::opts_chunk$set(
  comment = "#>", echo = FALSE, fig.width = 6
)
```
````

## 11.1 在块选项中使用变量

通常，块选项采用常量值（例如，fig.width = 6），但实际上它们可以采用任意 R 表达式的值，无论表达式多么简单或复杂。一种特殊情况是将变量传递给块选项（请注意，变量也是一种 R 表达式）。例如，你可以在文档开头定义一个变量中的图形宽度，并在后续的其他代码块中使用它，这样你将来可以轻松更改宽度：



```{r}
my_width <- 7
```
```{r, fig.width=my_width}
plot(cars)
```

下面是一个在代码块选项中使用 if-else 语句的示例：

```{r}
fig_small <- FALSE # change to TRUE for larger figures
width_small <- .4
width_large <- 8
```
```{r, fig.width=if (fig_small) width_small else width_large}
plot(cars)
```

下面还有一个示例，其中仅在所需包可用时才对代码块进行求值（即执行）：

```{r, eval=require('leaflet')}
library(leaflet)
leaflet() %>% addTiles()
```

以防你不知道，require('package') 如果包可用则返回 TRUE（否则返回 FALSE）。

## 11.2 出错时不停止

有时你可能希望故意显示错误（例如，在 R 教程中）。默认情况下，Rmd 文档代码块中的错误会停止 R。如果你想在不停止 R 的情况下显示错误，可以使用代码块选项 error = TRUE，例如，

```{r, error=TRUE}
1 + "a"
```

编译 Rmd 文档后，你将在输出文档中看到错误消息：

Error in 1 + "a": non-numeric argument to binary operator

在 R Markdown 中，error = FALSE 是默认值，这意味着运行代码块时 R 应在出错时停止。

## 11.3 同一图表的多种图形输出格式

在大多数情况下，你可能希望每个图表使用一种图像格式，例如 png 或 pdf。图像格式由代码块选项 dev 控制（即用于渲染图表的图形设备）。该选项可以接受一组设备名称，例如，

```{r, dev=c('png', 'pdf', 'svg', 'tiff')}
plot(cars)
```

输出文档中仅使用第一种格式，但其余格式对应的图像也会生成。当你需要额外提交不同格式的图表时，这很有用（例如，报告中已展示 png 图表，但同时也需要同一图表的 tiff 格式）。

默认情况下，输出文档渲染后通常会删除绘图文件。如需保留这些文件，请参见第 16.5 节。

## 11.4 缓存耗时的代码块

当代码块运行耗时时，你可以考虑通过代码块选项 cache = TRUE 对其进行缓存。开启缓存后，如果该代码块之前已执行过且自那时起代码块内容未发生变化，knitr 将跳过其执行。当你修改代码块（例如，修改代码或代码块选项）时，之前的缓存将自动失效，knitr 会重新缓存该代码块。

对于缓存的代码块，其输出和对象将从之前的运行中自动加载，仿佛该代码块被再次执行。当加载结果的速度远快于计算结果时，缓存通常很有帮助。然而，没有免费的午餐。根据你的使用场景，你可能需要了解缓存（尤其是缓存失效¹）的工作原理，以便充分利用它，而不会对为什么有时 **knitr** 过于频繁地使你的缓存失效，而有时又缺乏足够的失效感到困惑。

缓存最合适的用例是保存并重新加载在代码块中计算耗时过长的 R 对象，且代码没有任何副作用，例如通过 `options()` 更改全局 R 选项（此类更改不会被缓存）。如果代码块有副作用，我们建议不要对其进行缓存。

如前所述，缓存取决于代码块选项。如果你更改任何代码块选项（选项 `include` 除外），缓存将失效。此功能可用于解决一个常见问题。即，当你读取外部数据文件时，可能希望在数据文件更新时使缓存失效。仅使用 `cache = TRUE` 是不够的：

```{r import-data, cache=TRUE}
d <- read.csv('my-precious.csv')
```

1 https://yihui.org/en/2018/06/cache-invalidation/

你必须让 **knitr** 知道数据文件是否已更改。一种方法是添加另一个代码块选项 `cache.extra = file.mtime('myprecious.csv')`，或者更严谨地，`cache.extra = tools::md5sum('myprecious.csv')`。前者意味着如果文件的修改时间已更改，我们需要使缓存失效。后者意味着如果文件内容已被修改，我们会更新缓存。请注意，`cache.extra` 不是内置的 **knitr** 代码块选项。你可以为该选项使用任何其他名称，只要它不与内置选项名称冲突即可。

同样，你可以将缓存与其他信息关联，例如 R 版本（`cache.extra = getRversion()`）、日期（`cache.extra = Sys.Date()`）或操作系统（`cache.extra = Sys.info() ['sysname']`），以便在这些条件变化时能够正确使缓存失效。

我们不建议在文档中全局设置代码块选项 `cache = TRUE`。缓存可能相当棘手。相反，我们建议仅对那些肯定耗时且没有副作用的单个代码块启用缓存。

如果你对 knitr 的缓存设计不满意，当然可以自己缓存对象。下面是一个快速示例：

```
if (file.exists("results.rds")) {
  res <- readRDS("results.rds")
} else {
  res <- compute_it() # a time-consuming function
  saveRDS(res, "results.rds")
}
```

在这种情况下，使缓存失效的唯一（也是简单）方法是删除文件 results.rds。如果你喜欢这种简单的缓存机制，可以使用第 14.9 节中介绍的函数 xfun::cache_rds()。

## 11.5 为多种输出格式缓存代码块

通过代码块选项 cache = TRUE 开启缓存后，knitr 会将代码块中生成的 R 对象写入缓存数据库，以便下次重新加载。缓存数据库的路径由代码块选项 cache.path 决定。默认情况下，R Markdown 为不同的输出格式使用不同的缓存路径，这意味着耗时的代码块会针对每种输出格式完全执行一次。这可能不太方便，但这种默认行为是有原因的：代码块的输出可能取决于特定的输出格式。例如，当你生成一个图表时，如果输出格式是 word_document，图表的输出可能是类似 ![text](path/to/image.png) 的 Markdown 代码；如果输出格式是 html_document，则可能是类似 <img src="path/to/image.png" /> 的 HTML 代码。

当代码块没有任何副作用（例如图表）时，为所有输出格式使用同一缓存数据库是安全的，这可以节省你的时间。例如，当你读取大型数据对象或运行耗时模型时，结果不依赖于输出格式，因此可以使用同一缓存数据库。你可以通过代码块上的代码块选项 cache.path 指定数据库路径，例如，

```{r important-computing, cache=TRUE, cache.path="cache/"}
```

默认情况下，R Markdown 中 cache.path = "INPUT_cache/FORMAT"，其中 INPUT 是输入文件名，FORMAT 是输出格式名称（例如，html、latex 或 docx）。

## 11.6 缓存大型对象

当代码块选项 cache = TRUE 时，缓存的对象会被惰性加载到 R 会话中，这意味着对象只有在代码中实际使用时才会从缓存数据库读取。当文档稍后不需要使用所有对象时，这可以节省一些内存。例如，如果你读取了一个大型数据对象，但在后续分析中只使用其中的子集，则原始数据对象不会从缓存数据库加载：

```{r, read-data, cache=TRUE}
full <- read.csv("HUGE.csv")
rows <- subset(full, price > 100)
# next we only use 'rows'
```

```{r}
plot(rows)
```

但是，当对象过大时，你可能会遇到类似这样的错误：

```
Error in lazyLoadDBinsertVariable(vars[i], ...
long vectors not supported yet: ...
Execution halted
```

如果出现此问题，你可以尝试通过代码块选项 cache.lazy = FALSE 关闭惰性加载。该代码块中的所有对象都会立即加载到内存中。

## 11.7 隐藏代码、文本输出、消息或图表

默认情况下，knitr 显示代码块的所有可能输出，包括源代码、文本输出、消息、警告和图表。你可以使用相应的代码块选项单独隐藏它们。

**隐藏源代码：**

```{r, echo=FALSE}
1 + 1
```


隐藏文本输出（你也可以使用‘results = FALSE’）：

```{r, results='hide'}
print("You will not see the text output.")
```
```

隐藏消息：

```{r, message=FALSE}
message("You will not see the message.")
```
```

隐藏警告消息：

```{r, warning=FALSE}
# this will generate a warning but it will be suppressed
1:2 + 1:3
```
```

隐藏图形：

```{r fig.show='hide'}
plot(cars)
```
```

请注意，图形将在上面的代码块中生成，只是不会显示在输出中。

关于 **knitr** 的一个常见问题是如何隐藏包加载消息。例如，当你运行 `library(tidyverse)` 或 `library(ggplot2)` 时，可能会看到一些加载消息。这些消息也可以通过代码块选项 `message = FALSE` 来抑制。

你还可以通过对它们进行索引来有选择地显示或隐藏这些元素。在下面的示例中，我们只显示 `R source code (note that a comment counts as one expression)` 的第四个和第五个表达式、前两条消息以及第二条和第三条警告：

```{r, echo=c(4, 5), message=c(1, 2), warning=2:3}
# one way to generate random N(0, 1) numbers
x <- qnorm(runif(10))
# but we can just use rnorm() in practice
x <- rnorm(10)

for (i in 1:5) message('Here is the message ', i)
for (i in 1:5) warning('Here is the warning', i)
```
```

你也可以使用负索引。例如，`echo = -2` 表示在输出中排除源代码的第二个表达式。

同样，你可以通过为 `fig.keep` 选项使用索引来选择显示或隐藏哪些图形。例如，`fig.keep = 1:2` 表示保留前两个图形。这个选项有几个快捷方式：`fig.keep = "first"` 只保留第一个图形，`fig.keep = "last"` 只保留最后一个图形，而 `fig.keep = "none"` 会丢弃所有图形。请注意，`fig.keep = "none"` 和 `fig.show = "hide"` 这两个选项是不同的：后者会生成图形但只是隐藏它们，而前者根本不会生成图形文件。

对于 `html_document` 输出中的源代码块，如果你不想完全省略它们（`echo = FALSE`），可以参阅第 7.5 节，了解如何在页面上折叠它们，并允许用户通过点击展开按钮来展开它们。

## 11.8 隐藏代码块中的所有内容

有时我们可能希望执行一个代码块而不显示任何输出。与其使用第 11.7 节中提到的各个单独选项，我们可以使用单个选项 `include = FALSE` 来抑制代码块的全部输出，例如：

```{r, include=FALSE}
# any R code here
```
```

使用 `include = FALSE` 时，代码块会被求值（除非 `eval = FALSE`），但输出会被完全抑制——你将看不到任何代码、文本输出、消息或图形。

## 11.9 将文本输出块合并到源代码块中

如果你觉得输出中文本输出块和源代码块之间的间距太大，可以考虑使用代码块选项 `collapse = TRUE` 将文本输出合并到源代码块中。当 `collapse = TRUE` 时，输出如下所示：

```
1 + 1
```

```
## [1] 2
1:10
## [1] 1 2 3 4 5 6 7 8 9 10
```

下面是相同的代码块，但没有设置选项 `collapse = TRUE`（默认值为 `FALSE`）：

```
1 + 1
```

## [1] 2

```
1:10
## [1] 1 2 3 4 5 6 7 8 9 10
```

## 11.10 重新格式化 R 源代码

当你设置代码块选项 `tidy = TRUE` 时，R 源代码将由 formatR 包（Xie, 2019a）中的 `tidy_source()` 函数重新格式化。`tidy_source()` 可以在多个方面重新格式化代码，例如在大多数运算符周围添加空格、正确缩进代码，以及将赋值运算符 `=` 替换为 `<-`。代码块选项 `tidy.opts` 可以是一个参数列表，传递给 `formatR::tidy_source()`，例如：

```{r, tidy=TRUE, tidy.opts=list(arrow=TRUE, indent=2)} # messy R code...
1+1
x=1:10#some users prefer '<-' as the assignment operator
if(TRUE){
print('Hello world!') # indent by 2 spaces
}
...
```

输出：

```
# messy R code...
1 + 1
x <- 1:10 #some users prefer '<-' as the assignment operator
if (TRUE) {
print("Hello world!") # indent by 2 spaces
}
```

在第 5.3 节中，我们提到了如何控制文本输出的宽度。如果你想控制源代码的宽度，可以在 `tidy = TRUE` 时尝试 `width.cutoff` 参数，例如：

```
::: {r, tidy=TRUE, tidy.opts=list(width.cutoff=50)}
# a long expression
1+1+1+1+1+1+1+1+1+1+1+1+1+1+1+1+1+1+1+1+1+
1+1+1+1+1+1+1+1+1+1+1+1+1+1+1+1+1+1+1+1+1
:::
```

输出：

```
# a long expression
1 + 1 + 1 + 1 + 1 + 1 + 1 + 1 + 1 + 1 + 1 +
  1 + 1 + 1 + 1 + 1 + 1 + 1 + 1 + 1 + 1 + 1 + 1 + 1 +
  1 + 1 + 1 + 1 + 1 + 1 + 1 + 1 + 1 + 1 + 1 + 1 + 1 +
  1 + 1 + 1 + 1 + 1 + 1 + 1 + 1 + 1 + 1 + 1 + 1
```

请阅读 `?formatR::tidy_source` 的帮助页面以了解可能的参数，另请访问 https://yihui.org/formatR/ 查看该函数的示例和限制。

或者，如果你将代码块选项设置为 `tidy = 'styler'`，也可以使用 styler 包（Müller and Walthert, 2020）重新格式化你的 R 代码。R 代码将使用 `styler::style_text()` 函数进行格式化。styler 包比 formatR 具有更丰富的功能。例如，它可以对齐函数参数，并支持管道运算符 `%>%`。代码块选项 `tidy.opts` 也可以用于向 `styler::style_text()` 传递额外参数，例如：

```
::: {r, tidy='styler', tidy.opts=list(strict=FALSE)}
# align the assignment operators
a <- 1#one variable
abc <- 2#another variable
:::
```

默认情况下，`tidy = FALSE`，你的 R 代码不会被重新格式化。

## 11.11 将文本输出为原始 Markdown 内容（*）

默认情况下，代码块的文本输出会以原样形式写出，并带有两个前导井号（参见第 11.12 节）。文本之所以原样输出，是因为 **knitr** 将其放在围栏代码块中。例如，来自 **knitr** 的代码 `1:5` 的原始输出为：

```
### [1] 1 2 3 4 5
```

有时你可能不希望原样输出文本，而是将文本输出作为 Markdown 内容来处理。例如，你可能想用 `cat('# This is a header ')` 写出一个章节标题，但原始输出却是：

```
### # This is a header
```

你不希望文本位于围栏代码块中（或带有前导井号）。也就是说，你希望原始输出正好是传递给 `cat()` 的字符串：

```
# This is a header
```

这个问题的解决方案是代码块选项 `results = 'asis'`。该选项告诉 **knitr** 不要将文本输出包裹在逐字代码块中，而是“按原样”处理。当你希望从 R 代码动态生成内容时，这尤其有用。例如，你可以使用选项 `results = 'asis'` 从下面的代码块生成 iris 数据的列名列表：

```
cat(paste0("- '", names(iris), "'", sep="\n"))
```

- 'Sepal.Length'
- 'Sepal.Width'
- 'Petal.Length'
- 'Petal.Width'
- 'Species'

连字符（-）是 Markdown 中无序列表的语法。反引号是可选的。你可以看到上述代码块在未使用 `results = 'asis'` 选项时的原样输出：

```
cat(paste0("- '", names(iris), "'", sep = "\n"))
```

- 'Sepal.Length'
- 'Sepal.Width'
- 'Petal.Length'
- 'Petal.Width'
- 'Species'

下面是一个完整示例，展示了如何针对 mtcars 数据的所有列，在 for 循环中生成章节标题、段落和图形：

```
---
title: Generate content programmatically
---
```

使用代码块选项 `results = 'asis'`，你可以将文本写出为原始 Markdown 内容，并且还可以与图形混合。

```{r mtcars-plots, results='asis'}
for (i in names(mtcars)) {
  cat('\n\n# Summary of the variable ''', i, '''\n\n')
  x <- mtcars[, i]
  if (length(unique(x)) <= 6) {
    cat('''', i, ''' is a categorical variable.\n\n')
    plot(table(x), xlab = i, ylab = 'Frequency', lwd = 10)
  } else {
    cat('Histogram for the continuous variable ''', i, '''.\n\n')
    hist(x, xlab = i, main = "")
  }
}
```

请注意，我们在代码中过度添加了换行符（`\n`）。这是因为我们希望不同元素在 Markdown 内容中清晰分隔。在不同元素之间使用过多换行符是无害的，而换行符不足则可能造成问题。例如，下面的 Markdown 文本中存在很多歧义：

```
# Is this a header?
Is this a paragraph or a part of the header?
![How about this image?](foo.png)
# How about this line?
```

使用更多空行（可以通过 `cat('\n')` 生成），歧义就会消失：

```
# Yes, a header!
```


而且绝对是一个段落。

![这里有一张图片。](foo.png)

# 绝对是另一个标题

cat() 函数不是唯一可以生成文本输出的函数。另一个常用的函数是 print()。请注意，print() 经常被隐式调用来打印对象，这就是为什么你在 R 控制台中输入对象或值后会看到输出的原因。例如，当你在 R 控制台中输入 1:5 并按下 Enter 键时，你看到输出是因为 R 实际上隐式调用了 print(1:5)。当你在表达式（例如 for 循环）中未能生成输出，而这些对象或值如果在 R 控制台中直接输入本应被正确打印时，这可能会非常令人困惑。这个话题相当技术性，我写了博客文章“顶层 R 表达式背后的幽灵打印机”2 来解释它。如果你对技术细节不感兴趣，只需记住这条规则：如果你没有看到 for 循环的输出，你可能应该使用 print() 函数显式打印对象。

2https://yihui.org/en/2017/06/top-level-r-expressions/

## 11.12 删除文本输出中的前导井号

默认情况下，R 代码输出会在文本输出前插入两个井号 ##。我们可以通过 comment 块选项更改此行为，该选项默认为字符串“###”。如果我们想要删除井号，可以使用空字符串。例如：

```
```{r, comment=""}
1:100
```
```

当然，你可以使用任何其他字符值，例如 comment = “# >”。comment 选项为什么默认为井号？这是因为 # 在 R 中表示注释。当文本输出被注释掉时，你可以更轻松地从报告中的代码块复制所有代码并自行运行，而无需担心文本输出不是 R 代码这一事实。例如，在下面的代码块中，你可以复制所有四行文本并安全地将其作为 R 代码运行：

```
1 + 1
## [1] 2
2 + 2
## [1] 4
```

如果通过 comment = "" 删除井号，你将不容易运行所有代码，因为如果你复制这四行，你将不得不手动删除第二行和第四行：

```
1 + 1
[1] 2
2 + 2
[1] 4
```

支持 comment = "" 的一个论点是，它使文本输出看起来对 R 控制台用户来说很熟悉。在 R 控制台中，你不会在文本输出行的开头看到井号。如果你想真正模拟 R 控制台的行为，你可以实际将 comment = "" 与 prompt = TRUE 结合使用，例如：

```
... {r, comment="", prompt=TRUE}
1 + 1
if (TRUE) {
2 + 2
}
...
```

如果你曾在 R 控制台中输入并运行过代码，输出应该看起来相当熟悉，因为源代码包含提示字符 > 和续行字符 +：

```
> 1 + 1
[1] 2
> if (TRUE) {
+   2 + 2
+   1
[1] 4
```

## 11.13 为文本输出块添加属性(*)

在 7.3 节中，我们展示了基于块选项 class.source 和 class.output 对源代码和文本输出块进行样式设置的一些示例。实际上，**knitr** 中有一系列更广泛的类似选项，例如 class.message、class.warning 和 class.error。这些选项可用于向相应的文本输出块添加类名，例如，当块选项 error = TRUE 时，class.error 会为错误消息添加类（参见 11.2 节）。这些选项最常见的应用可能是根据类名使用 CSS 规则对输出块进行样式设置，如 7.3 节中的示例所示。

通常，文本输出块本质上是一个围栏代码块，其 Markdown 源代码如下：

```
```
.className}
lines of output
...
```
```

当输出格式为 HTML 时，它通常³ 转换为：

```
```
<pre class="className">
<code>lines of output</code>
</pre>
```
```

class.* 选项控制 <pre> 元素的 class 属性，即上面提到的文本输出块的容器。

实际上，class 只是 HTML 中 <pre> 元素可能具有的众多属性之一。HTML 元素可能有许多其他属性，例如 width、height 和 style 等。块选项 attr.*（包括 attr.source、attr.output、attr.message、attr.warning 和 attr.error）允许你向文本输出块添加任意属性。例如，使用 attr.source = ' style="background: pink; "'，你可以将源代码块的背景颜色更改为粉色。相应的围栏代码块将是：

```
```
...
{style="background: pink;"}
...
...
```
```

HTML 输出将是：

```
```
<pre style="background: pink;">
...
</pre>
```
```

你可以在 5.7 节和 12.3 节中找到更多示例。

作为技术说明，块选项 class.* 只是 attr.* 的特例，例如，class.source = 'numberLines' 等效于 attr.source = '.numberLines'（注意此处的前导点），但 attr.source 可以采用任意属性值，例如 attr.source = c('.numberLines', 'start-From="11"').

3 它也可能转换为 <div class="className"></div>。你可以查看 HTML 输出文档的源代码以确认。

这些选项主要对 HTML 输出有用。在某些情况下，属性可能对其他输出格式有用，但这些情况相对较少。这些属性需要由 Pandoc（例如 .numberLines 属性，适用于 HTML 和 LaTeX 输出）或第三方包（通常通过 Lua 过滤器，如 4.20 节中所述）来支持。

## 11.14 后处理图表(*)

从代码块生成图表后，你可以通过块选项 fig.process 对图表文件进行后处理，该选项应为一个函数，以文件路径作为输入参数并返回处理后图表文件的路径。该函数可以有一个可选的第二个参数 options，即当前块选项的列表。

下面我们展示了一个使用功能极其强大的 magick 包（Ooms, 2020）向图表添加 R 徽标的示例。如果你不熟悉此包，我们建议你阅读其在线文档或包 vignette，其中包含大量示例。首先，我们定义一个函数 add_logo()：

```
add_logo <- function(path, options) {
  # the plot created from the code chunk
  img <- magick::image_read(path)
  # the R logo
  logo <- file.path(R.home("doc"), "html", "logo.jpg")
  logo <- magick::image_read(logo)
  # the default gravity is northwest, and users can change
  # it via the chunk option magick.gravity
  if (is.null(g <- options$magick.gravity))
    g <- "northwest"
  # add the logo to the plot
  img <- magick::image_composite(img, logo, gravity = g)
  # write out the new image
  magick::image_write(img, path)
  path
}
```

基本上，该函数获取 R 图表的路径，向其添加 R 徽标，并将新图表保存到原始路径。默认情况下，徽标被添加到图表的左上角（northwest），但用户可以通过自定义块选项 magick.gravity 自定义位置（此选项名称可以是任意的）。

现在我们将上述处理函数应用到下面的代码块中，块选项为 fig.process = add_logo 和 magick.gravity = "north-east"，因此徽标被添加到右上角。实际输出请参见图 11.1。

```
par(mar = c(4, 4, 0.1, 0.1))
hist(faithful$eruptions, breaks = 30, main = "", col = "gray", border = "white")
```

![](img/50df2e4cd922aed887181e4d3351916e_208_0.png)

## 图 11.1：通过块选项 fig.process 向图表添加 R 徽标。

当你更熟悉 **magick** 包后，你可能会想出更多创意且有用的想法来后处理你的 R 图表。

最后，我们展示 fig.process 选项的另一个应用。下面的 pdf2png() 函数将 PDF 图像转换为 PNG。在 11.15 节中，我们有一个使用 tikz 图形设备生成图表的示例。问题是，该设备生成 PDF 图表，这对于非 LaTeX 输出文档无法使用。通过块选项 dev = "tikz" 和 fig.process = pdf2png，我们可以在图 11.2 中显示图表的 PNG 版本。

```
pdf2png <- function(path) {
# only do the conversion for non-LaTeX output
if (knitr::is_latex_output())
return(path)
path2 <- xfun::with_ext(path, "png")
img <- magick::image_read_pdf(path)
magick::image_write(img, path2, format = "png")
path2
}
```

## 11.15 高质量图形(*)

rmarkdown 包为不同的输出格式设置了合理的默认图形设备。例如，HTML 输出格式使用 png() 设备，因此 knitr 将生成 PNG 图表文件，而 PDF 输出格式使用 pdf() 设备，等等。如果你对默认图形设备的质量不满意，可以通过块选项 dev 更改它们。knitr 支持的所有可能设备为："bmp"、"postscript"、"pdf"、"png"、"svg"、"jpeg"、"pictex"、"tiff"、"win.metafile"、"cairo_pdf"、"cairo_ps"、"quartz_pdf"、"quartz_png"、"quartz_jpeg"、"quartz_tiff"、"quartz_gif"、"quartz_ps"、"quartz_bmp"、"CairoJPEG"、"CairoPNG"、"CairoPS"、"CairoPDF"、"CairoSVG"、"CairoTIFF"、"Cairo_pdf"、"Cairo_png"、"Cairo_ps"、"Cairo_svg"、"svglite"、"ragg_png" 和 "tikz"。

通常，图形设备名称也是函数名。如果你想了解有关设备的更多信息，可以阅读 R 帮助页面。例如，你可以在 R 控制台中输入 ?svg 以了解 svg 设备的详细信息，该设备包含在 base R 中。请注意，quartz_xxx 设备基于 quartz() 函数，且仅在 macOS 上可用。cairoXXX 设备来自附加 R 包 Cairo（Urbaneck and Horner, 2020），cairo_XXX 设备来自 cairoDevice 包（Lawrence, 2019），svglite 设备是


来自 **svglite** 包 (Wickham et al., 2020c)，而 tikz 是 **tikzDevice** 包 (Sharpsteen and Bracken, 2020) 中的一个设备。如果你想使用附加包中的设备，必须先安装该包。

通常，矢量图形的质量高于栅格图形，并且可以无损缩放矢量图形。对于 HTML 输出，你可以考虑使用 dev = "svg" 或 dev = "svglite" 来生成 SVG 图形。请注意，SVG 是一种矢量图形格式，而默认的 png 设备生成栅格图形格式。

对于 PDF 输出，如果你对图形中的字体非常讲究，可以使用 dev = "tikz"，因为它为 LaTeX 提供原生支持，这意味着图形中的所有元素（包括文本和符号）都通过 LaTeX 高质量渲染。图 11.2 展示了在使用块选项 dev = "tikz" 渲染的 R 图形中编写 LaTeX 数学表达式的示例。

```
par(mar = c(4, 4, 2, .1))
curve(dnorm, -3, 3, xlab = '$x$', ylab = '$\phi(x)$', main = 'The density function of $N(0, 1)$')
text(-1, .2, cex = 3, col = 'blue', '$\phi(x)=\\frac{1}{\\sqrt{2\pi}}e^{-\frac{x^2}{2}}$')
```

请注意，base R 实际上支持数学表达式，但它们不是通过 LaTeX 渲染的（详情请参见 ?plotmath）。有几个高级选项可以调整 tikz 设备的排版细节。你可以查看 ?tikzDevice::tikz 了解可能性。例如，如果你的图形包含多字节字符，你可能希望设置以下选项：

```
options(tikzDefaultEngine = "xetex")
```

这是因为 xetex 在处理 LaTeX 文档中的多字节字符时，通常优于默认引擎 pdflatex。

tikz 设备有两个主要缺点。首先，它需要 TeX 安装，但这可能不是什么大问题（参见第 1.2 节）。你还需要一些 LaTeX 包，如果你使用 TinyTeX，可以轻松安装：

```
tinytex::tlmgr_install(c("pgf", "preview", "xcolor"))
```

其次，渲染图形通常要慢得多，因为该设备会生成一个 LaTeX 文件并将其编译为 PDF。如果你觉得代码块耗时，可以通过块选项 cache = TRUE 启用缓存（参见第 11.4 节）。

对于图 11.2，我们还使用了块选项 fig.process = pdf2png，其中函数 pdf2png 在第 11.14 节中定义，用于在输出格式不是 LaTeX 时将 PDF 图形转换为 PNG。如果不进行转换，你可能无法在网页浏览器中查看本书在线版本中的 PDF 图形。

## 11.16 使用底层绘图函数的逐步绘图 (*)

对于 R 图形，有两种绘图函数：高级绘图函数创建新图形，底层函数向现有图形添加元素。有关更多信息，请参阅 R 手册 *R 语言入门*<sup>4</sup> 的第 12 章（“图形过程”）。

默认情况下，**knitr** 在使用一系列底层绘图函数修改先前图形时不会显示中间图形。只显示应用了所有底层绘图更改的最后一个图形。

显示中间图形可能很有用，尤其是用于教学目的。你可以设置块选项 `fig.keep = 'low'` 以保留底层绘图更改。例如，图 11.3 和图 11.4 来自同一个代码块（使用了块选项 `fig.keep = 'low'`），尽管它们看起来像是来自两个代码块。我们还使用块选项 `fig.cap = c('A scatterplot ...', 'Adding a regression line...')` 为它们分配了不同的图题。

```{r}
par(mar = c(4, 4, 0.1, 0.1))
plot(cars)
```

```{r}
fit <- lm(dist ~ speed, data = cars)
abline(fit)
```

如果你想在 *不同* 的代码块中继续修改图形，请参见第 14.5 节。

## 11.17 自定义代码块中对象的打印 (*)

默认情况下，代码块中的对象通过 `knitr::knit_print()` 函数打印，该函数在很大程度上只是 base R 中的 `print()`。`knit_print()` 函数是一个 S3 泛型函数，这意味着你可以通过在其上注册 S3 方法来自行扩展它。以下示例展示了如何通过 `knitr::kable()` 自动将数据框打印为表格：

4https://cran.r-project.org/doc/manuals/r-release/R-intro.html

![](img/50df2e4cd922aed887181e4d3351916e_213_0.png)

图 11.3：cars 数据的散点图。

![](img/50df2e4cd922aed887181e4d3351916e_214_0.png)

图 11.4：向现有散点图添加回归线。

---
title: 使用自定义 'knit_print' 方法打印数据框
---

首先，我们定义一个 'knit_print' 方法并将其注册：

```{r}
knit_print.data.frame = function(x, ...) {
  res = paste(c("", "", knitr::kable(x)), collapse = "\n")
  knitr::asis_output(res)
}
registerS3method(
  "knit_print", "data.frame", knit_print.data.frame, envir = asNamespace("knitr")
)
...
```

...现在我们可以在数据框上测试这个自定义打印方法。请注意，你不再需要显式调用 'knitr::kable()'。

```{r}
head(iris)
...
```

```{r}
head(mtcars)
```

你可以在 **knitr** 包的 vignette 中了解更多关于 knit_print() 函数的信息：

```
vignette("knit_print", package = "knitr")
```

**printtr** 包 (Xie, 2017) 提供了一些 S3 方法，以在可能的情况下自动将 R 对象打印为表格。你只需要在 R 代码块中使用 library(printtr)，所有方法都将自动注册。

如果你觉得这项技术太高级，某些 R Markdown 输出格式（如 html_document 和 pdf_document）也提供 df_print 选项，允许你自定义数据框的打印行为。例如，如果你想通过 knitr::kable() 将数据框打印为表格，可以设置以下选项：

```
---
output:
  html_document:
    df_print: kable
---
```

请参阅输出格式函数的帮助页面（例如，?rmarkdown::html_document），以确定输出格式是否支持 df_print 选项，以及如果支持，可能的值是什么。

事实上，你可以通过块选项 render 完全替换打印函数 knit_print()，该选项可以接受任何用于打印对象的函数。例如，如果你想使用 **pander** 包打印对象，可以将块选项 render 设置为函数 pander::pander()：

```{r, render=pander::pander}
iris
```

render 选项让你在如何打印 R 对象方面拥有完全的自由。

## 11.18 选项钩子 (*)

有时，你可能希望根据其他代码块选项的值动态更改某些代码块选项。你可以使用对象 opts_hooks 设置一个选项钩子来实现这一点。选项钩子是与选项关联的函数，在相应的代码块选项不为 NULL 时执行。该函数以当前代码块的选项列表作为输入参数，并返回（可能修改后的）列表。例如，我们可以调整 fig.width 选项，使其始终不小于 fig.height：

```
knitr::opts_hooks$set(fig.width = function(options) {
if (options$fig.width < options$fig.height) {
options$fig.width <- options$fig.height
}
options
})
```

因为 fig.width 永远不会为 NULL，所以此钩子函数在每个代码块之前始终执行以更新其代码块选项。对于下面的代码块，如果已设置上述选项钩子，fig.width 的实际值将为 6 而不是初始值 5：

```{r fig.width = 5, fig.height = 6}
plot(1:10)
```

作为另一个示例，我们重写了第 11.12 节中的最后一个示例，以便可以使用单个代码块选项 console = TRUE 来隐含 comment = "" 和 prompt = TRUE。请注意，console 不是内置的 knitr 代码块选项，而是一个自定义的任意选项名称。其默认值将为 NULL。以下是完整示例：

```{r, include=FALSE}
knitr::opts_hooks$set(console = function(options) {
if (isTRUE(options$console)) {
options$comment <- ""; options$prompt <- TRUE
}
options
})
```

默认输出：

```{r}
1 + 1
if (TRUE) {
2 + 2
}
```

使用 'console = TRUE' 的输出：

```{r, console=TRUE}
```




```
1 + 1
if (TRUE) {
  2 + 2
}
...
```

第三个示例是关于如何自动为任何输出块添加行号，包括源代码块、文本输出、消息、警告和错误。我们在第 5.7 节中提到过如何使用 `attr.source` 和 `attr.output` 等代码块选项来添加行号。在这里，我们想使用单个代码块选项（本示例中的 `numberLines`）来控制我们要添加行号的块。

```
knitr::opts_hooks$set(
  numberLines = function(options) {
    attrs <- paste0("attr.", options$numberLines)
    options[attrs] <- lapply(options[attrs], c, ".numberLines")
    options
  }
)
knitr::opts_chunk$set(
  numberLines = c(
    "source", "output", "message", "warning", "error"
  )
)
```

基本上，选项钩 `numberLines` 会将属性 `.numberLines` 追加到输出块，而通过 `opts_chunk$set()` 设置的代码块选项 `numberLines` 则确保该选项钩会被执行。

有了上述设置，你可以在代码块上使用代码块选项 `numberLines` 来决定其哪些输出块会带有行号，例如 `numberLines = c(' source ', ' output ')`。指定 `numberLines = NULL` 将完全移除行号。

你可能会好奇这种方法与直接设置代码块选项有何不同，例如，就像我们在第 5.7 节中所做的那样，只需 `knitr::opts_chunk$set(attr.source = ' .numberLines ')`。在这里使用选项钩的优势在于，它们只会将属性 `.numberLines` 追加到代码块选项，这意味着它们不会覆盖现有的代码块属性值，例如，下面代码块的源代码块将带有行号（在上述设置下），且行号从第二行开始：

```
...{r, attr.source='startFrom="2"'}
# this comment line will not be numbered
1 + 1
...
```

这等同于：

```
...{r, attr.source=c('startFrom="2"', '.numberLines')}
# this comment line will not be numbered
1 + 1
...
```

# 12 输出钩子（*）

使用 **knitr** 包，你可以控制代码块输出的每一部分，例如源代码、文本输出、消息和图表。这种控制是通过“输出钩”实现的。输出钩是一系列函数，它们将一段输出作为输入（通常是字符向量），并返回要写入输出文档的字符向量。目前这可能不太容易理解，但希望下面的小示例能让你更清楚地了解这个思路，该示例解释了简单代码块的输出是如何通过 **knitr** 的输出钩呈现的。

考虑包含一行代码的以下代码块：

```
``` {r}
1 + 1
```
```

**knitr** 评估代码块后，会得到两个输出元素，两者都存储为字符串：源代码 "1 + 1" 和文本输出 "[1] 2"。这些字符串将由代码块钩进一步处理，以生成所需的输出格式。例如，对于 Markdown 文档，**knitr** 会将源代码包裹在带有语言名称的围栏代码块中。这是通过源钩完成的，该钩大致如下所示：

```
# for the above case, 'x' is a character string '1 + 1'
function(x, options) {
  # the little 'r' here indicates the language name
  paste(c("```", x, "```"), collapse =
```

同样，文本输出由输出钩处理，该钩大致如下所示：

```
function(x, options) {
paste(c("", x,, collapse =
}
```

因此，上述代码块的最终输出是：

```
...r
1 + 1
...
[1] 2
...
```

实际的钩比上述两个函数更复杂，但思路是相同的。你可以通过 `get()` 方法从对象 `knit_hooks` 获取实际钩，例如：

```
# for meaningful output, the code below should be
# executed *inside* a code chunk of a knitr document
knitr::knit_hooks$get("source")
knitr::knit_hooks$get("output")
# or knitr::knit_hooks$get(c('source', 'output'))
```

除非你真正有兴趣为 **knitr** 包做出贡献，否则我们不建议你阅读这些内置钩的源代码。如果你感兴趣，这些代码可以在 https://github.com/yihui/knitr/tree/master/R 中命名为 hooks-*.R 形式的脚本中找到（例如，hooks-md.R 包含 R Markdown 文档的钩）。作为 **knitr** 用户，通常只需知道如何利用内置钩创建自定义输出钩即可。你将在本章的几个示例中学习这一点，我们在下面展示基本思路。

自定义输出钩通过 `knit_hooks` 的 `set()` 方法注册。由于该方法会覆盖现有的默认钩，我们建议你保存现有钩的副本，以自己的方式处理输出元素，并将结果传递给默认钩。通常的语法是：

```
# using local() is optional here (we just want to avoid
# creating unnecessary global variables like 'hook_old')
local({
hook_old <- knitr::knit_hooks$get("NAME") # save the old hook
knitr::knit_hooks$set(NAME = function(x, options) {
# now do whatever you want to do with x, and pass the
# new x to the old hook
hook_old(x, options)
})
})
```

这里，NAME 是钩的名称，可以是以下值之一：

- source: 处理源代码。
- output: 处理文本输出。
- warning: 处理警告（通常来自 `warning()`）。
- message: 处理消息（通常来自 `message()`）。
- error: 处理错误消息（通常来自 `stop()`）。
- plot: 处理图表文件路径。
- inline: 处理内联 R 表达式的输出。
- chunk: 处理整个代码块的输出。
- document: 处理整个文档。

钩函数中参数 x 的含义在上述列表中有说明。对于钩的 options 参数，它表示当前代码块的代码块选项（作为列表）。例如，如果你在代码块上设置了 `foo = TRUE`，可以在钩中通过 `options$foo` 获取其值。options 参数对 inline 和 document 钩不可用。

输出钩让你对代码块和文档输出的每一部分拥有终极控制权。与通常具有预定义用途的代码块选项相比，输出钩可以强大得多，因为它们是用户定义的函数，你可以在函数中做任何你想做的事情。

## 12.1 隐藏源代码

有时我们可能不希望在报告中完整显示源代码。例如，某行代码中可能包含密码。我们在第 11.7 节中提到过，你可以使用代码块选项 `echo` 来选择显示 R 代码中的哪些表达式（例如，通过 `echo = 2` 显示第二个表达式）。在本节中，我们提供了一种更灵活的方法，不需要你指定表达式的索引。

基本思路是向代码中添加一个特殊注释（例如 `# SECRET!!`）。当在代码行中检测到此注释时，你将省略该行。下面是使用源钩的完整示例：

```
---
title: Using the 'source hook to hide certain lines of code'
---
```

首先，我们设置一个“source”钩，以排除末尾包含字符串 `# SECRET!!` 的代码行。

```
{r, include=FALSE}
local({
  hook_source <- knitr::knit_hooks$get('source')
  knitr::knit_hooks$set(source = function(x, options) {
    x <- x[!grepl('# SECRET!!$', x)]
    hook_source(x, options)
  })
})
```

现在我们可以测试新钩了。当你编译此文档时，你将看不到带有特殊注释 `# SECRET!!` 的行。

```
{r}
1 + 1 # normal code to be displayed
# please use your real username and password
auth <- httr::authenticate("user", "passwd")
auth <- httr::authenticate("yihui", "horsebattery") # SECRET!!
httr::GET("http://httpbin.org/basic-auth/user/passwd", auth)
```

上述源钩中的关键部分是这一行，它通过 `grepl()` 在源代码向量 `x` 中匹配尾随注释 `# SECRET!!` 并排除匹配项：

```
x <- x[!grepl("# SECRET!!$", x)]
```

准确地说，上述钩将排除包含尾随注释 `# SECRET!!` 的整个表达式，而不是单独的行，因为 `x` 实际上是 R 表达式向量。例如，对于下面的代码块：



```
1 + 1
if ( TRUE ) {
# SECRET!!
1:10
}
```

源钩子中 x 的值为：

```
c("1 + 1", "if ( TRUE ) { # SECRET!!\\n 1:10\\n}")
```

如果你想隐藏行而不是 R 代码表达式，则需要将 x 拆分为单独的行。你可以考虑使用函数 xfun::split_lines()。钩子函数的函数体将为：

```
x <- xfun::split_lines(x) # split into individual lines
x <- x[!grepl("# SECRET!!$", x)]
x <- paste(x, collapse = "\\n") # combine into a single string
hook_source(x, options)
```

本示例展示了如何操作源代码字符串，grepl() 当然不是字符串操作的唯一选择。在第 12.2 节中，我们将展示另一个示例。

## 12.2 为源代码添加行号

在本节中，我们展示了一个定义源钩子的示例，以将行号作为注释添加到源代码中。例如，对于这个代码块：

```
...{r}
if ( TRUE ) {
x <- 1:10
x + 1
}
...
```

我们希望输出为：

```
if (TRUE) { # 1
 x <- 1:10 # 2
 x + 1 #3
} #4
```

完整示例如下：

```
---
title: Add line numbers to source code
---
We set up a ‘source’ hook to add line numbers to the source code. The numbers appear in comments at the end of each line.
`{r, include=FALSE}
local({
  hook_source <- knitr::knit_hooks$get(‘source’)
  knitr::knit_hooks$set(source = function(x, options) {
    x <- xfun::split_lines(x)
    n <- nchar(x, ‘width’)
    i <- seq_along(x) # line numbers
    n <- n + nchar(i)
    s <- knitr:::v_spaces(max(n) - n)
    x <- paste(x, s, ‘ # ‘, i, sep = ‘’, collapse = ‘\n’)
    hook_source(x, options)
  })
})
```

现在我们可以测试新的钩子。当你编译此文档时，你将在尾随注释中看到行号。

```
```{r}
if (TRUE) {
 x <- 1:10
 x + 1
}
```
```

上述示例的主要技巧在于确定每行注释前所需的空格数量，以便注释可以右对齐。该数量取决于每行代码的宽度。我们留给读者自行消化钩子函数中的代码。请注意，内部函数 `knitr:::v_spaces()` 用于生成指定长度的空格，例如：

```
knitr:::v_spaces(c(1, 3, 6, 0))
```

```
## [1] "" "" "" "" ""
```

第 5.7 节中介绍的方法可能是你实际想要为源代码添加行号的方式。语法更简洁，并且适用于源代码和文本输出块。上述源钩子技巧主要旨在向你展示使用自定义函数操作源代码的一种可能性。

## 12.3 可滚动的文本输出

在第 7.4 节中，我们展示了如何通过 CSS 限制代码块和文本输出块的高度。事实上，有一种更简单的方法，使用代码块选项 `attr.source` 和 `attr.output` 向 Markdown 输出中的围栏代码块添加 style 属性（有关这些选项的更多信息，请参见第 11.13 节）。例如，对于带有 `attr.output` 选项的这个代码块：

```
```{r, attr.output='style="max-height: 100px;"'}
1:300
```
```

其 Markdown 输出将为：

```
```r
1:300
```
{style="max-height: 100px;"}
## [1] 1 2 3 4 5 6 7 8 9 10
## [11] 11 12 13 14 15 16 17 18 19 20
## ... ...
```

然后，文本输出块将由 Pandoc 转换为 HTML：

```
<pre style="max-height: 100px;">
<code>## [1] 1 2 3 4 5 6 7 8 9 10
## [11] 11 12 13 14 15 16 17 18 19 20
## ... ...</code>
</pre>
```

要了解有关 Pandoc 围栏代码块的更多信息，请阅读其手册。

`attr.source` 和 `attr.output` 选项使我们能够为单个代码块指定最大高度。然而，语法有点笨拙，并且需要更好地理解 CSS 和 Pandoc 的 Markdown 语法。下面我们展示一个自定义输出钩子的示例，它与自定义代码块选项 `max.height` 配合使用，因此你只需设置代码块选项如 `max.height = "100px"`，而无需使用 `attr.output = ' style="max-height: 100px;" '`。在此示例中，我们只操作 `options` 参数，而不操作 `x` 参数。

```
```
---
title: Scrollable code blocks
output:
  html_document:
    highlight: tango
---
```
```

我们设置了一个输出钩子，当代码块选项 `max.height` 被设置时，向文本输出添加 `style` 属性。

```
```
```{r, include=FALSE}
options(width = 60)
local({
  hook_output <- knitr::knit_hooks$get('output')
  knitr::knit_hooks$set(output = function(x, options) {
    if (!is.null(options$max.height)) options$attr.output <- c(
      options$attr.output,
      sprintf('style="max-height: %s;"', options$max.height)
    )
    hook_output(x, options)
  })
})
```
```
```

如果没有 `max.height` 选项，你将看到完整的输出，例如：

```
```
```{r}
1:100
```
```
```

现在我们将 `max.height` 设置为 `100px`。你将在文本输出中看到滚动条，因为其高度大于 100px。

```
```
```{r, max.height='100px'}
1:100
```
```
```

本质上，`max.height` 选项会被转换为 `attr.output` 选项。即使存在 `attr.output` 选项，它也有效，即它不会覆盖 `attr.output` 选项，例如，我们通过 `.numberLines` 属性在文本输出的左侧显示行号：

```
{r, max.height='100px', attr.output='.numberLines'}
1:100
...
```

图 12.1 显示了输出。请注意，在带有代码块选项 `attr.output` 的最后一个代码块中，该选项不会被 `max.height` 覆盖，因为我们通过将其与 `max.height` 生成的 style 属性组合来尊重现有属性：

```
options$attr.output <- c(
  options$attr.output,
  sprintf('style="max-height: %s;"', options$max.height)
)
```

你可以在源钩子中使用类似的技巧来限制源代码块的高度。

## 12.4 截断文本输出

当代码块的文本输出很长时，你可能只想显示前几行。例如，在打印几千行的数据框时，显示完整数据可能没有帮助，显示前几行可能就足够了。下面我们重新定义输出钩子，以便可以通过自定义代码块选项 `out.lines` 控制最大行数：

```
# save the built-in output hook
hook_output <- knitr::knit_hooks$get("output")

# set a new output hook to truncate text output
knitr::knit_hooks$set(output = function(x, options) {
  if (!is.null(n <- options$out.lines)) {
```

如果没有 `max.height` 选项，你将看到完整的输出，例如：

```
1:100
```

```
##  [1]  1  2  3  4  5  6  7  8  9 10 11 12 13
## [14] 14 15 16 17 18 19 20 21 22 23 24 25 26
## [27] 27 28 29 30 31 32 33 34 35 36 37 38 39
## [40] 40 41 42 43 44 45 46 47 48 49 50 51 52
## [53] 53 54 55 56 57 58 59 60 61 62 63 64 65
## [66] 66 67 68 69 70 71 72 73 74 75 76 77 78
## [79] 79 80 81 82 83 84 85 86 87 88 89 90 91
## [92] 92 93 94 95 96 97 98 99 100
```

现在我们将 `max.height` 设置为 `100px`。你将在文本输出中看到滚动条，因为其高度大于 100px。

```
1:100
```

```
##  [1]  1  2  3  4  5  6  7  8  9 10 11 12 13
## [14] 14 15 16 17 18 19 20 21 22 23 24 25 26
## [27] 27 28 29 30 31 32 33 34 35 36 37 38 39
## [40] 40 41 42 43 44 45 46 47 48 49 50 51 52
## [53] 53 54 55 56 57 58 59 60 61 62 63 64 65
```

本质上，`max.height` 选项会被转换为 `attr.output` 选项。即使存在 `attr.output` 选项，它也有效，即它不会覆盖 `attr.output` 选项，例如，我们通过 `.numberLines` 属性在文本输出的左侧显示行号：

```
1:100
```

```
 1  ##  [1]  1  2  3  4  5  6  7  8  9 10 11 12 13
 2  ## [14] 14 15 16 17 18 19 20 21 22 23 24 25 26
 3  ## [27] 27 28 29 30 31 32 33 34 35 36 37 38 39
 4  ## [40] 40 41 42 43 44 45 46 47 48 49 50 51 52
 5  ## [53] 53 54 55 56 57 58 59 60 61 62 63 64 65
```

图 12.1 可滚动文本输出示例，其高度在代码块选项 `max.height` 中指定。

```
x <- xfun::split_lines(x)
```

```
if (length(x) > n) {
  # truncate the output
  x <- c(head(x, n), "...\n")
}
x <- paste(x, collapse = "\n")
hook_output(x, options)
})
```

上述钩子函数的基本思想是：如果文本输出的行数大于代码块选项 `out.lines` 设置的阈值（在函数体中存储在变量 `n` 中），我们只保留前 `n` 行，并添加省略号 (...) 以指示输出已被截断。

现在我们可以通过在下面的代码块中设置代码块选项 `out.lines = 4` 来测试新的输出钩子：

```
print(cars)
```

```
##  speed dist
## 1     4    2
## 2     4   10
## 3     7    4
...
```

如预期，你将看到四行输出。由于我们已将原始输出钩子存储在 `hook_output` 中，可以通过再次调用 `set()` 方法将其恢复：

```
knitr::knit_hooks$set(output = hook_output)
```

作为读者的练习，你可以尝试以不同的方式截断输出：给定代码块选项 `out.lines` 来确定最大行数，你能否在中间而不是末尾截断输出？例如，如果 `out.lines = 10`，你提取前五行和后五行，并在中间添加 `....`，如下所示：

```
##  speed dist
## 1     4    2
## 2     4   10
## 3     7    4
## 4     7   22
```





请注意，输出中的最后一行（即钩子函数的参数 x）可能是一个空行，因此你可能需要类似 c(head(x, n/2), '.....', tail(x, n/2 + 1))（+1 是为了考虑最后一个空行）的东西。

## 12.5 以 HTML5 格式输出图形

默认情况下，R Markdown 中的图表在 HTML 输出中包含在 `<p>` 或 `<div>` 标签内的 `<img src="..."/>` 标签中。下面的示例展示了如何使用 HTML5 `<figure>` 标签来显示图表。

```
---
title: Output figures in `\<figure\>` tags
output: html_document
---
```

给定图表文件路径 `x` 和代码块选项 `options$fig.cap` 中的图表标题，我们希望以以下形式将图表写入 HTML5 标签中：

```html
<figure>
<img src="PATH" alt="CAPTION"/>
<figcaption>CAPTION</figcaption>
</figure>
```

现在我们重新定义 `plot` 钩子（仅在输出格式为 HTML 时）：

```{r}
if (knitr:::is_html_output()) knitr::knit_hooks$set(
  plot = function(x, options) {
    cap <- options$fig.cap # figure caption
    tags <- htmltools::tags
    as.character(tags$figure(
      tags$img(src = x, alt = cap),
      tags$figcaption(cap)
    ))
  }
)
```

...

下面代码块中的图表将放置在 `<figure>` 标签中：

```{r, fig.cap='A scatterplot for the cars data.'}
par(mar = c(4.5, 4.5, .2, .2))
plot(cars, pch = 19, col = 'red')
```

我们添加一些 CSS 样式以更好地“查看” `<figure>` 和 `<figcaption>` 标签（“figure”带有虚线边框，标题带有浅粉色背景）：

```{css, echo=FALSE}
figure {
  border: 2px dashed red;
  margin: 1em 0;
}
figcaption {
  padding: .5em;
  background: lightpink;
  font-size: 1.3em;
  font-variant: small-caps;
}
```

图表输出如图 12.2 所示。请注意，我们在此示例中实际上重写了默认的 plot 钩子，而本章中大多数其他示例是在默认钩子之上构建自定义钩子。只有在确定要忽略默认钩子的一些内置功能时，才应完全重写默认钩子。例如，此处的 `plot` 钩子函数未考虑可能的代码块选项，如 `out.width = '100%'` 或 `fig.show = 'animate'`。

![](img/50df2e4cd922aed887181e4d3351916e_232_0.png)

汽车数据的散点图。

图 12.2 HTML5 figure 标签中的图形。

此示例向你展示了在 plot 钩子中可能对图表文件路径 x 进行的操作。如果你只需要自定义图形样式，则无需使用 HTML5 标签。通常，默认的 plot 钩子会在 HTML 代码中输出类似这样的图像：

```
<div class="figure">
<img src="PATH"/>
<p class="caption">CAPTION</p>
</div>
```

因此，你可以只为 div.figure 和 p.caption 定义 CSS 规则。

# 13 代码块钩子 (*)

代码块钩子是一种函数，当代码块选项的值不为 NULL 时，由该代码块选项触发。代码块钩子提供了一种方法，让你在运行代码块中的代码之外执行其他任务。例如，你可能希望对图表进行后处理（例如，第 13.1 节和第 13.2 节），或记录代码块所花费的时间（第 13.3 节）。此类任务可能对报告中的计算或分析并非必不可少，但它们可以用于其他目的（例如，增强图表或帮助你识别最耗时的代码块）。

你可以纯粹为了代码块钩子的副作用而使用它们（例如，仅将某些信息打印到控制台），也可以为了它们的返回值，如果返回值是字符值，则会将其写入输出文档。

与输出钩子（参见第 12 章）类似，代码块钩子也通过对象 `knitr::knit_hooks` 注册。请注意，输出钩子的名称由 **knitr** 保留，因此你不得将这些名称用于自定义代码块钩子：

```
names(knitr:::.default.hooks)
```

```
# [1] "source"     "output"
# [3] "warning"    "message"
# [5] "error"      "plot"
# [7] "inline"     "chunk"
# [9] "text"       "evaluate.inline"
# [11] "evaluate"   "document"
```

代码块钩子与同名的代码块选项相关联。例如，你可以注册一个名为 greet 的代码块钩子：

```r
knitr::knit_hooks$set(greet = function(before) {
  if (before)
    "Hello!" else "Bye!"
})
```

我们稍后将解释钩子函数的参数。现在，我们为下面的代码块设置代码块选项 greet = TRUE：

```{r, greet=TRUE}
1 + 1
```

你将看到，“你好！”出现在代码块之前，“再见！”出现在下面输出的代码块之后（这是因为它们是字符值）：

你好！

```
1 + 1
```

## [1] 2

再见！

代码块钩子函数可能接受四个参数：before、options、envir 和 name。换句话说，它可以采用以下形式：

```
function(before, options, envir, name) {
}
```

四个参数均为可选。你可以拥有四个、三个、两个、一个，甚至没有参数。在上面的示例中，我们使用了一个参数（即 before）。这些参数的含义是：

- before：当前正在执行代码块钩子是在代码块本身执行之前还是之后。请注意，每个代码块都会执行两次代码块钩子（一次在执行之前，before = TRUE；一次在执行之后，before = FALSE）。
- options：当前代码块的代码块选项列表，例如 list(fig.width = 5, echo = FALSE, ...)。
- envir：评估代码块钩子的环境。
- name：触发代码块钩子的代码块选项的名称。

如我们在本章开头所提到的，代码块钩子返回的非字符值会被静默忽略，而字符值会被写入输出文档。

## 13.1 裁剪图表

代码块钩子 `knitr::hook_pdfcrop()` 可用于裁剪 PDF 和其他类型的图表文件，即删除图表中的额外边距。要启用它，请在代码块中通过 `knit_hooks$set()` 设置此钩子，并打开相应的代码块选项，例如，

```r
knitr::knit_hooks$set(crop = knitr::hook_pdfcrop)
```

然后，你可以使用代码块选项 `crop = TRUE` 来裁剪代码块中的图表。

钩子 `hook_pdfcrop()` 调用外部程序 `pdfcrop` 来裁剪 PDF 文件。此程序通常随 LaTeX 发行版（例如 TeX Live 或 MiKTeX）一起提供。你可以通过以下方式检查它是否在系统中可用：

```r
# if the returned value is not empty, it is available
Sys.which("pdfcrop")
```

```
## pdfcrop
## "/usr/local/bin/pdfcrop"
```

如果你使用的是 LaTeX 发行版 TinyTeX（参见第 1.2 节），且系统中不可用 `pdfcrop`，则可以通过 `tinytex::tlmgr_install('pdfcrop')` 安装它。

对于非 PDF 图表文件（例如 PNG 或 JPEG 文件），此钩子函数调用 R 包 **magick**（Ooms, 2020）进行裁剪。你需要确保已安装此 R 包。图 13.1 显示了一个未裁剪的图表，图 13.2 显示了同一图表但已裁剪。

![](img/50df2e4cd922aed887181e4d3351916e_236_0.png)

图 13.1 未裁剪的图表。

![](img/50df2e4cd922aed887181e4d3351916e_236_1.png)

图 13.2 已裁剪的图表。

## 13.2 优化 PNG 图表

如果你已安装程序 OptiPNG（http://optipng.sourceforge.net），可以使用钩子 knitr::hook_optipng() 将 PNG 图表文件优化为更小的大小，同时不丢失图像质量。

```r
knitr::knit_hooks$set(optipng = knitr::hook_optipng)
```

设置此钩子后，你可以使用代码块选项 optipng 将命令行参数传递给 OptiPNG，例如 optipng = '-o7'。这些命令行参数是可选的，这意味着你可以只使用 optipng = '' 来为代码块启用该钩子。请参阅 OptiPNG 网站上的用户手册，了解可能的参数。

请注意，macOS 用户可以使用 Homebrew（https://brew.sh）轻松安装 OptiPNG：brew install optipng。

## 13.3 报告每个代码块运行所需时间

默认情况下，knitr 提供基于文本的进度条来显示编织进度。如果你想了解代码块更精确的时间信息，可以注册自定义代码块钩子来记录每个代码块的时间。这是一个示例钩子：

```r
knitr::knit_hooks$set(time_it = local({
  now <- NULL
  function(before, options) {
    if (before) {
      # record the current time before each chunk
      now <<- Sys.time()
    } else {
      # calculate the time difference after a chunk
      res <- difftime(Sys.time(), now)
      # return a character string to show the time
      paste("Time for this code chunk to run:", res)
    }
  }
}))
```

然后，你可以使用代码块选项 time_it 来计时代码块，例如，


```{r, time_it = TRUE}
Sys.sleep(2)
```

如果你想为所有代码块计时，当然可以全局设置选项：`knitr::opts_chunk$set(time_it = TRUE)`。

在上面的钩子函数中，你还可以从代码块选项中输出更多信息（即该函数的 `options` 参数）。例如，你可以在返回值中打印代码块标签：

```r
paste("Time for the chunk", options$label, "to run:", res)
```

或者你可以在钩子中记录时间而不打印出来：

```r
all_times <- list() # store the time for each chunk
knitr::knit_hooks$set(time_it = local({
  now <- NULL
  function(before, options) {
    if (before) {
      now <- Sys.time()
    } else {
      res <- difftime(Sys.time(), now)
      all_times[[options$label]] <- res
    }
  }
}))
```

然后你可以通过对象 `all_times` 访问所有时间信息。该对象是一个命名列表，名称是代码块标签，元素值是每个代码块的执行时间。

最后，作为一个技术说明，我们想解释前面钩子中 `local()` 函数的用法，因为有些读者可能不熟悉它。该函数允许你在“局部”环境中运行代码。主要好处是在代码中创建的变量是该环境的局部变量，因此它们不会污染外部环境（通常是全局环境）。例如，我们在 `local()` 中创建了一个变量 `now`，并在 `time_it` 钩子函数中使用它。在钩子函数中，我们通过双箭头 `<<-` 而不是普通赋值运算符 `<-` 来更新 `now` 的值。这是因为 `<<-` 将值赋给父环境中的变量（在本例中就是 `local()` 中的环境），而 `<-` 只能将值赋给当前环境中的变量。在每个代码块被求值之前，局部变量 `now` 记录当前时间。在每个代码块被求值之后，我们计算当前时间与 `now` 之间的时间差。注意，`local()` 返回传给它的表达式中最后一个值，在本例中是一个（钩子）函数。简而言之，`local()` 可以通过不暴露仅在局部使用而在全局环境中未使用的变量，使你的工作空间更干净。如果你不介意在全局环境中创建变量 `now`，可以选择不使用 `local()`。

## 13.4 在输出中显示代码块头部

有时你可能想向读者显示原始代码块头部。例如，当你编写 R Markdown 教程时，你可能想同时显示代码块输出和用于生成该输出的代码块选项，这样读者就可以自己学会如何操作。

原始代码块选项实际上以字符串形式存储在代码块选项 `params.src` 中。了解这一点后，你可以编写一个代码块钩子，将 `params.src` 添加到输出中。下面是一个完整示例：

````
---
title: Show chunk headers in the output
---

Set up a chunk hook named `wrapper` to wrap the chunk output inside the original chunk header and footer.

```{r, setup, include=FALSE}
knitr::knit_hooks$set(wrapper = function(before, options) {
  # the original chunk might be indented
  if (is.null(indent <- options$indent)) indent <- ""
  # hide the wrapper=TRUE option
  opts <- gsub(', wrapper=TRUE', "", options$params.src)

  if (before) {
    # add the header
    sprintf('\\n\\n%s\\n\\n```{r,%s}\\n\\n', indent, opts)
  } else {
    # add the footer
    sprintf('\\n\\n%s\\n\\n```', indent)
  }
})
```
````

现在我们通过代码块选项 `wrapper=TRUE` 应用该钩子。请记住将 `wrapper=TRUE` 放在头部的末尾，并且必须精确地写成 `wrapper=TRUE`（例如，不能写成 `wrapper=T`），前面跟一个逗号和一个空格，除非你调整了上面钩子中的 `gsub()` 调用。

````
```{r, test-label, collapse=TRUE, wrapper=TRUE}
1 + 1
plot(cars)
```
````

你应该会看到原始代码块头部出现在输出中。当代码块有缩进时（例如：），该钩子也应该有效：

- 一个项目符号。

    ````
    ```{r, eval=TRUE, wrapper=TRUE}
    2 + 2
    ```
    ````

- 另一个项目符号。

基本上，我们通过将这个字符串放入 ```` ```{r, } ```` 中，从 `options$params.src` 恢复了代码块头部。然后我们用一对四个反引号包裹这一行，以便它可以在输出中原样显示。注意，原始代码块可能有缩进（例如，当它嵌套在列表项中时），因此我们还需要添加适当的缩进，该缩进存储在代码块选项 `options$indent` 中。

上面示例末尾的项目符号列表的输出将如下所示：

- 一个项目符号。

    ````
    ```{r, eval=TRUE}
    ```
    ````

    ```
    2 + 2
    ```

    ```
    ## [1] 4
    ```

- 另一个项目符号。

你可以看到代码块已被求值，并且代码块头部也被添加了。

## 13.5 使用 rgl 嵌入交互式三维图

rgl 包（Adler and Murdoch, 2020）可用于生成交互式三维图。如果将这些图保存为 WebGL 格式，它们仍然可以是交互式的，这可以通过钩子函数 `rgl::hook_webgl()` 完成。下面是一个示例，向你展示如何设置 rgl 和 knitr，以便在保存三维图时保留交互性：

````
---
title: Embed 3D plots with rgl
output: html_document
---
Set up a hook to save **rgl** plots:
```{r, setup}
library(rgl)
knitr::knit_hooks$set(webgl = hook_webgl)
```
See if it works for this 3D plot after we enable the hook via the chunk option `webgl = TRUE`:
```{r, test-rgl, webgl=TRUE}
x <- sort(rnorm(1000))
y <- rnorm(1000)
z <- rnorm(1000) + atan2(x,y)
plot3d(x, y, z, col = rainbow(1000))
```
````

编译此示例后，你应该会得到类似图 13.3 的交互式三维散点图。请注意，交互式图仅在输出格式为 HTML 时有效。

![](img/50df2e4cd922aed887181e4d3351916e_242_0.png)

图 13.3. 由 rgl 包生成的三维散点图。

# 14 knitr 的其他技巧

除了代码块选项（第 11 章）、输出钩子（第 12 章）和代码块钩子（第 13 章）之外，**knitr** 中还有其他有用的函数和技巧，我们将在本章介绍，例如如何复用代码块、提前结束 knit 过程、在自定义位置显示图形，等等。

## 14.1 复用代码块

你可以在源文档中的任何位置自由复用代码块，而无需剪切粘贴。关键是给代码块加标签，这样你就可以在其他地方通过标签引用它们。有三种复用代码块的方法。

### 14.1.1 将一个代码块嵌入另一个代码块（*）

你可以通过将某个代码块的标签括在 «» 中，把一个代码块嵌入另一个代码块。然后 **knitr** 会自动将字符串 «label» 展开为实际代码。例如，你可以用这种方式创建一个 R 函数：

````
We define a function to convert Fahrenheit to Celsius.

```{r, f2c}
F2C <- function(x) {
«check-arg»
«convert»
}
```

First, we check if the input value is numeric:

```{r, check-arg, eval=FALSE}
if (!is.numeric(x)) stop("The input must be numeric!")
```
````

然后我们进行实际的转换：

````
...
```{r, convert, eval=FALSE}
(x - 32) * 5 / 9
```
...
````

这基于文学化编程的主要思想之一，该思想由 Donald Knuth 提出。这种技术的优点在于，你可以将（复杂的）代码拆分成更小的部分，将每个部分写在单独的代码块中，并用叙述文字解释它们。所有部分都可以组合到要执行的主代码块中。

对于上面的示例，第一个代码块（标签为 `f2c`）将变成：

````
...
```{r, f2c}
F2C <- function(x) {
  if (!is.numeric(x)) stop("The input must be numeric!")
  (x - 32) * 5 / 9
}
```
...
````

你可以在一个代码块中嵌入任意数量的其他代码块。嵌入也可以是递归的。例如，你可以将代码块 A 嵌入代码块 B，将代码块 B 嵌入代码块 C。那么代码块 C 将通过代码块 B 包含代码块 A 中的代码。

标记 `«label»` 不必单独占一行。它可以嵌入代码块中的任何位置。

### 14.1.2 在另一个代码块中使用相同的代码块标签

如果你想完全相同地使用同一个代码块两次或更多次，可以用标签定义该代码块，并创建更多具有相同标题但代码块内容为空的代码块，例如，

1 https://en.wikipedia.org/wiki/Literate_programming

下面是一个不会被求值的代码块：

````
...
```{r, chunk-one, eval=FALSE}
1 + 1
2 + 2
```
...
````

现在我们来实际评估一下：

:::{r, chunk-one, eval=TRUE}

We used the chunk label “chunk-one” twice in the above example, and the second chunk just reuses code from the first chunk.

We recommend that you do not use this method to run a code chunk more than once to generate plots (or other files), because plot files created from a later chunk may overwrite files from a previous chunk. It is okay if only one of such chunks uses the chunk option eval = TRUE, and all other chunks use eval = FALSE.

### 14.1.3 使用引用标签 (*)

代码块选项 ref.label 接受一个代码块标签向量，以检索这些代码块的内容。例如，标签为 chunk-a 的代码块是下面 chunk-c 和 chunk-b 的组合：

:::{r chunk-a, ref.label=c('chunk-c', 'chunk-b')}

:::{r chunk-b}
# this is the chunk b
1 + 1

:::{r chunk-c}
# this is the chunk c
2 + 2

换句话说，chunk-a 本质上是这样的：

:::{r chunk-a}
# this is the chunk c
2 + 2
# this is the chunk b
1 + 1

代码块选项 ref.label 提供了一种非常灵活的方式来重新组织文档中的代码块，而无需剪切和粘贴。被引用的代码块位于使用 ref.label 的代码块之前还是之后并不重要。早期的代码块可以引用后面的代码块。

此代码块选项在 4.19 节中有应用。

## 14.2 在对象创建之前使用对象 (*)

**knitr** 文档中的所有代码，包括代码块中的代码和内联 R 表达式，均按从头到尾的线性顺序执行。理论上，你不能在变量被赋值之前使用它。但是，在某些情况下，我们可能希望在文档中较早地提及变量的值。例如，在文章摘要中展示结果是很常见的，但结果实际上是在文档后面计算的。下面是一个说明该思路但无法编译的示例：

```
---
title: An important report
abstract: >
  In this analysis, the average value of
  `x` is `r mx`.
---
```

我们在下面的代码块中创建对象 `mx`：

```
```{r}
x <- 1:100
mx <- mean(x)
```
```

要解决这个问题，对象的值必须保存在某处，并在下次编译文档时加载。请注意，这意味着文档至少需要编译两次。下面是使用 saveRDS() 函数的一种可能解决方案：

```
```{r, include=FALSE}
mx <- if (file.exists('mean.rds')) {
  readRDS('mean.rds')
} else {
  'The value of `mx` is not available yet'
}
```
```

---
title: An important report
abstract: >
  In this analysis, the average value of
  `x` is `r mx`.
---

我们在下面的代码块中创建对象 `mx`：

```{r}
x <- 1:100
mx <- mean(x)
saveRDS(mx, 'mean.rds')
```
```

第一次编译此文档时，你会在摘要中看到短语“The value of mx is not available yet”。再次编译时，你将看到 mx 的实际值。

函数 knitr::load_cache() 是一种替代方案，它允许你在代码块被缓存后，从特定代码块加载对象的值。其思路与上面的示例类似，但它可以省去你手动保存和加载对象的麻烦，因为对象会自动保存到缓存数据库中，你只需通过 load_cache() 加载它。下面是简化示例：

```
---
title: An important report
abstract: >
  In this analysis, the average value of
  `x` is `r knitr::load_cache('mean-x', 'mx')`.
---

We create the object `mx` in the following chunk:

```{r mean-x, cache=TRUE}
x <- 1:100
mx <- mean(x)
```
```

在此示例中，我们为 R 代码块添加了代码块标签 mean-x（它会被传递给 load_cache() 函数），并使用代码块选项 cache = TRUE 对其进行缓存。该代码块中的所有对象都将保存到缓存数据库中。同样，你需要至少编译此文档两次，以便对象 mx 能够从缓存数据库中正确加载。如果 mx 的值将来不会更改，则无需再次编译文档。

如果你没有在 load_cache() 的第二个参数中指定对象名称，则整个缓存数据库将被加载到当前环境中。然后你可以使用缓存数据库中存在的任何对象，即使这些对象是在文档后面才创建的，例如：

```
knitr::load_cache("mean-x")
x # the object `x`
mx # the object `mx`
```

## 14.3 提前退出编译

有时我们可能希望提前退出编译，而不是在文档结束时退出。例如，我们可能正在进行某些分析，只想分享前半部分的结果，或者底部的代码尚未完成。在这种情况下，我们可以考虑在代码块中使用 knit_exit() 函数，它将在该代码块之后结束编译过程。

```
---{r}
1 + 1
knitr::knit_exit()
---

You will only see the above content in the output.

---{r}
Sys.sleep(100)
---
```

通常你需要等待 100 秒，但由于我们调用了 knit_exit()，文档的其余部分将被忽略。

## 14.4 生成图表并在其他位置显示

通常，代码块中生成的图表会显示在代码块下方，但你可以选择在其他位置显示它们，并（可选）在代码块中隐藏它们。下面是一个示例：

```
We generate a plot in this code chunk but do not show it:

```{r cars-plot, dev='png', fig.show='hide'}
plot(cars)
```

After another paragraph, we introduce the plot:

![A nice plot.](`r knitr::fig_chunk('cars-plot', 'png')`)
```

在代码块中，我们使用了代码块选项 fig.show='hide' 来暂时隐藏图表。然后在另一段中，我们调用了函数 knitr::fig_chunk() 来获取图表文件的路径，该路径通常类似于 test_files/figure-html/cars-plot-1.png。你需要将代码块标签和图形设备名称传递给 fig_chunk()，以便它计算图表文件路径。

你可以参考 https://stackoverflow.com/a/46305297/ss9676，了解 fig_chunk() 在 blogdown 网站上的应用。此函数适用于任何 R Markdown 输出格式。它在幻灯片上展示图表时尤其有用，因为幻灯片页面的屏幕空间通常有限。你可以在一张幻灯片上展示代码，在另一张幻灯片上揭示图表。

## 14.5 修改先前代码块中的图表

默认情况下，knitr 为每个新代码块打开一个新的图形设备来记录图表。这带来了一个问题：你无法轻松修改先前代码块中的图表，因为先前的图形设备已关闭。这通常对 base R 图形构成问题（对于 ggplot2 (Wickham et al., zozoa) 等 grid 图形则不然，因为图表可以保存到 R 对象中）。例如，如果我们在一个代码块中绘制图表，并在后面的代码块中向图表添加一行，R 会报错说未创建高级别图表，因此无法添加该行。

如果你希望图形设备对所有代码块都保持打开，可以在文档开头设置 knitr 包选项：

```
knitr::opts_knit$set(global.device = TRUE)
```

请注意，它是 opts_knit 而不是更常用的 opts_chunk。你可以参考 Stack Overflow 帖子 https://stackoverflow.com/q/17502050 查看示例。

当你不再需要这个全局图形设备时，可以将选项设置为 FALSE。下面是一个完整示例：

```
---
title: "Using a global graphical device to record plots"
---
```

首先，打开全局图形设备：

```
```{r, include=FALSE}
knitr::opts_knit$set(global.device = TRUE)
```
```

绘制图表：

```
```{r}
par(mar = c(4, 4, 0.1, 0.1))
plot(cars)
```
```

向先前代码块中的图表添加一行：

```
```{r}
fit <- lm(dist ~ speed, data = cars)
abline(fit)
```
```

不再使用全局设备：

```
```{r, include=FALSE}
knitr::opts_knit$set(global.device = FALSE)
```
```

绘制另一个图表：

```
```{r}
plot(pressure, type = 'b')
```
```

## 14.6 保存一组代码块选项并重复使用 (*)




如果你经常使用某些代码块选项，可以将它们保存为一个组，以后只需使用组名称即可重用。这可以通过 `knitr::opts_template$set(name = list(options))` 完成。然后你可以使用代码块选项 `opts.label` 来引用组名称。例如：

```
```{r, setup, include=FALSE}
knitr::opts_template$set(fullwidth = list(
  fig.width = 10, fig.height = 6,
  fig.retina = 2, out.width = '100%'
))
```
```

```
```{r, opts.label='fullwidth'}
plot(cars)
```
```

使用 `opts.label = 'fullwidth'` 时，knitr 将从 `knitr::opts_template` 读取代码块选项，并将其应用到当前代码块。这可以节省你一些输入工作。如果某个代码块选项需要在文档中全局使用，你应该考虑将其全局设置（参见第 11 章）。

你可以覆盖从 `opts.label` 读取的选项，例如，如果你在下面的代码块中设置 `fig.height = 7`，则实际的 `fig.height` 将为 7 而不是 6。

```
```{r, opts.label='fullwidth', fig.height=7}
plot(cars)
```
```

你可以保存任意数量的分组选项，例如 `knitr::opts_template$set(group1 = list(...), group2 = list(...))`。

## 14.7 使用 knitr::knit_expand() 生成 Rmd 源代码

函数 `knitr::knit_expand()` 会将 `{{ }}`（默认情况下）中的表达式“展开”为其值，例如：

```
knitr::knit_expand(text = "The value of `pi` is {{pi}}.")
## [1] "The value of `pi` is 3.14159265358979."
knitr::knit_expand(
  text = "The value of `a` is {{a}}, so `a + 1` is {{a+1}}.",
  a = round(rnorm(1), 4)
)
## [1] "The value of `a` is -0.1636, so `a + 1` is 0.8364."
```

这意味着，如果你有一个包含 `{{ }}` 中某些动态部分的 Rmd 文档，可以对该文档应用 `knit_expand()`，然后调用 `knit()` 来编译它。例如，这里是一个名为 `template.Rmd` 的模板文档：

```
# Regression on {{i}}
...
{r lm-{{i}}
lm(mpg ~ {{i}}, data = mtcars)
...
```

我们可以在 `mtcars` 数据集中，使用 `mpg` 逐一对所有其他变量构建线性回归模型：

```
```{r, echo=FALSE, results='asis'}
src = lapply(setdiff(names(mtcars), 'mpg'), function(i) {
knitr::knit_expand('template.Rmd')
})
res = knitr::knit_child(text = unlist(src), quiet = TRUE)
cat(res, sep = '\n')
```
```

如果你觉得这个示例难以理解，请参见第 11.11 节以了解代码块选项 `results = 'asis'` 的含义，以及第 16.4 节以了解 `knitr::knit_child()` 的用法。

## 14.8 允许代码块中重复标签 (*)

默认情况下，knitr 不允许文档中有重复的代码块标签。重复标签在编织文档时会导致错误。这种情况最常发生在文档内复制粘贴代码块时。你可能见过类似这样的错误消息：

```
processing file: myfile.Rmd
Error in parse_block(g[-1], g[1], params.src, markdown_mode):
Duplicate chunk label 'cars'
Calls: <Anonymous> ... process_file -> split_file -> lapply ->
FUN -> parse_block
Execution halted
```

然而，存在我们可能希望允许重复标签的场景。例如，如果有一个父文档 `parent.Rmd`，其中多次编织子文档，则会失败：

```
# settings
settings <- list(...)

# run once
knit_child("useful_analysis.Rmd")

# new settings
settings <- list(...)

# run again
knit_child("useful_analysis.Rmd")
```

在这种情况下，我们可以在编织子文档之前在 R 中设置此全局选项，以允许重复标签：

```
options(knitr.duplicate.label = "allow")
```

如果你希望在主文档而不是子文档中允许重复标签，则必须在调用 `knitr::knit()` 之前设置此选项。实现这一点的一种可能方法是在你的 `~/.Rprofile` 文件中设置该选项（有关更多信息，请参见帮助页面 `?Rprofile`）。

你应该谨慎设置此选项。与大多数错误消息一样，它们存在是有原因的。允许重复代码块可能会在图形和交叉引用中造成静默问题。例如，理论上，如果两个代码块具有相同的标签且两个代码块都生成图表，则它们的图表文件会相互覆盖（没有错误或警告消息），因为图表文件名由代码块标签决定。使用选项 `knitr.duplicate.label = "allow"` 时，knitr 会通过添加数字后缀静默更改重复标签。例如，对于以下两个代码块：

```
```{r, test}
plot(1:10)
```
```{r, test}
plot(10:1)
...
```

第二个标签将被静默更改为 `test-1`。这可能会避免覆盖标签为 `test` 的代码块中的图表，但也会使代码块标签变得不可预测，因此你可能在交叉引用图形时遇到困难（参见第 4.7 节），因为交叉引用也基于代码块标签。

## 14.9 更透明的缓存机制

如果你觉得第 11.4 节中介绍的 knitr 缓存机制太复杂（确实如此！），可以考虑基于函数 `xfun::cache_rds()` 的更简单缓存机制，例如：

```
xfun::cache_rds({
  # write your time-consuming code in this expression
})
```

knitr 缓存棘手的地方在于它如何决定何时使缓存失效。对于 `xfun::cache_rds()`，这要清晰得多：第一次将 R 表达式传递给此函数时，它会评估表达式并将结果保存到 `.rds` 文件；下次再次运行 `cache_rds()` 时，它会读取 `.rds` 文件并立即返回结果，而不再次评估表达式。使缓存失效最明显的方法是删除 `.rds` 文件。如果你不想手动删除它，可以使用参数 `rerun = TRUE` 调用 `xfun::cache_rds()`。

当 `xfun::cache_rds()` 在 knitr 源文档的代码块内被调用时，`.rds` 文件的路径由代码块选项 `cache.path` 和代码块标签决定。例如，对于 Rmd 文档 `input.Rmd` 中标签为 `foo` 的代码块：

```
```{r, foo}
res <- xfun::cache_rds({
  Sys.sleep(3)
  1:10
})
```
```

`.rds` 文件的路径形式如下：`input_cache/FORMAT/foo_HASH.rds`，其中 `FORMAT` 是 Pandoc 输出格式名称（例如 `html` 或 `latex`），而 `HASH` 是包含 32 个十六进制数字（由 `a-z` 和 `0-9` 组成）的 MD5 哈希值，例如 `input_cache/html/foo7a3f22c4309d400eff95de0e8bddac71.rds`。

如帮助页面 `?xfun::cache_rds` 所记录，你可能希望使缓存失效的两种常见情况是：1) 要评估的表达式中的代码已更改；2) 代码使用了外部变量，且该变量的值已更改。接下来我们将解释这两种缓存失效方式的工作原理，以及如何保留对应不同代码版本的多个缓存副本。

### 14.9.1 通过更改表达式中的代码使缓存失效

当你更改 `cache_rds()` 中的代码时（例如，从 `cache_rds({x + 1})` 更改为 `cache_rds({x + 2})`），缓存将自动失效，表达式将被重新评估。但是，请注意，空格或注释的更改无关紧要。或者一般来说，只要更改不影响解析后的表达式，缓存就不会失效。例如，下面传递给 `cache_rds()` 的两个表达式本质上是相同的：

```
res <- xfun::cache_rds({
  Sys.sleep(3);
  x<-1:10; # semi-colons won't matter
  x+1
})
```

```
res <- xfun::cache_rds({
  Sys.sleep(3)
  x <- 1:10 # a comment
  x + 1 # feel free to make any changes in white spaces
})
```

因此，如果你已经对第一个表达式执行了 `cache_rds()`，则第二个表达式将能够利用缓存。此功能很有帮助，因为它允许你在不使缓存失效的情况下对代码进行美观更改。

如果你不确定两个版本的代码是否等效，可以尝试下面的 `parse_code()`：

```
parse_code <- function(expr) {
  deparse(substitute(expr))
}
# white spaces and semi-colons do not matter
parse_code({x+1})
```



## [1] "{'x + 1'}"

```
parse_code({ x + 1; })
```

## [1] "{'x + 1'}"

```
# left arrow and right arrow are equivalent
identical(parse_code({x <- 1}), parse_code({1 -> x}))
```

## [1] TRUE

### 14.9.2 通过全局变量的更改使缓存失效

表达式中有两种变量：全局变量和局部变量。全局变量是指在表达式之外创建的变量，局部变量是指在表达式内部创建的变量。如果表达式中全局变量的值发生了变化，你的缓存结果将不再反映重新运行表达式所能获得的结果。例如，在下面的表达式中，如果 y 的值发生了变化，你很可能希望使缓存失效并重新运行表达式，否则你仍然会得到 y 旧值的结果：

```
y <- 2

res <- xfun::cache_rds({
  x <- 1:10
  x + y
})
```

当 y 发生变化时要使缓存失效，你可以通过 `hash` 参数让 `cache_rds()` 知道，在决定是否使缓存失效时需要考虑 `y`：

```
res <- xfun::cache_rds({
  x <- 1:10
  x + y
}, hash = list(y))
```

当 `hash` 参数的值发生变化时，缓存文件名中的 32 位哈希值（如前所述）也会相应改变，因此缓存将失效。这提供了一种指定缓存对其他 R 对象依赖关系的方法。例如，如果你希望缓存依赖于 R 的版本，可以这样指定依赖关系：

```
res <- xfun::cache_rds({
x <- 1:10
x + y
}, hash = list(y, getRVersion())))
```

或者，如果你希望缓存依赖于数据文件上次修改的时间：

```
res <- xfun::cache_rds({
x <- read.csv("data.csv")
x[[1]] + y
}, hash = list(y, file.mtime("data.csv")))
```

如果你不想将全局变量列表提供给 `hash` 参数，可以改用 `hash = "auto"`，这会告诉 `cache_rds()` 尝试自动找出所有全局变量，并使用它们的值列表作为 `hash` 参数的值，例如：

```
res <- xfun::cache_rds({
x <- 1:10
x + y + z # y and z are global variables
}, hash = "auto")
```

这等同于：

```
res <- xfun::cache_rds({
x <- 1:10
x + y + z # y and z are global variables
}, hash = list(y = y, z = z))
```

当 `hash = "auto"` 时，全局变量由 `codetools::findGlobals()` 识别，这可能并不完全可靠。你最了解自己的代码，因此如果你想完全确定哪些变量会使缓存失效，我们建议你在 `hash` 参数中显式指定值列表。

### 14.9.3 保留多个缓存副本

由于缓存通常用于耗时的代码，你或许应该保守地使其失效。你可能会后悔过早或过于激进地使缓存失效，因为如果你需要再次使用较旧版本的缓存，就得等待很长时间来重新进行计算。

`cache_rds()` 的 `clean` 参数允许你在将其设置为 `FALSE` 时保留较旧的缓存副本。如果你希望在整个 R 会话期间都采用此默认行为，也可以设置全局 R 选项 `options(xfun.cache_rds.clean = FALSE)`。默认情况下，`clean = TRUE`，`cache_rds()` 会尝试每次都删除旧缓存。如果你仍在试验代码，设置 `clean = FALSE` 可能很有用。例如，你可以缓存线性模型的两个版本：

```
model <- xfun::cache_rds({
  lm(dist ~ speed, data = cars)
}, clean = FALSE)
model <- xfun::cache_rds({
  lm(dist ~ speed + I(speed^2), data = cars)
}, clean = FALSE)
```

在决定使用哪个模型后，你可以再次将 `clean` 设置为 `TRUE`，或删除此参数（这样将使用默认值 `TRUE`）。

### 14.9.4 与 knitr 缓存的比较

你可能会想知道何时使用 knitr 的缓存（即设置代码块选项 `cache = TRUE`），何时在 knitr 源文档中使用 `xfun::cache_rds()`。`xfun::cache_rds()` 最大的缺点是它不缓存副作用（只缓存表达式的值），而 knitr 会缓存。某些副作用可能很有用，例如打印输出或图形。例如，在下面的代码中，当 `cache_rds()` 下次加载缓存时，文本输出和图形将丢失，只会返回值 `1:10`：

```
xfun::cache_rds({
  print("Hello world!")
  plot(cars)
  1:10
})
```

相比之下，对于设置了 `cache = TRUE` 选项的代码块，所有内容都会被缓存：

````
```{r, cache=TRUE}
print("Hello world!")
plot(cars)
1:10
```
````

**knitr** 缓存最大的缺点（也是用户最常抱怨的问题）是你的缓存可能会被意外使失效，因为缓存由太多因素决定。例如，代码块选项的任何更改都可能使缓存失效，² 但某些代码块选项可能与计算无关。在下面的代码块中，将代码块选项 `fig.width = 6` 更改为 `fig.width = 10` 不应该使缓存失效，但实际上会：

````
```{r, cache=TRUE, fig.width=6}
# there are no plots in this chunk
x <- rnorm(1000)
mean(x)
```
````

实际上，**knitr** 缓存非常强大且灵活，其行为可以以多种方式进行调整。作为其作者，我经常怀疑是否值得介绍这些不太为人知的功能，因为你可能会花费更多时间来学习和理解缓存的工作原理，而这比实际计算所需的时间要长得多。

以防不清楚，`xfun::cache_rds()` 是缓存计算的一种通用方法，它可以在任何地方工作，而 **knitr** 的缓存仅适用于 **knitr** 文档。

²这是默认行为，你可以更改它。请参阅 https://yihui.org/knitr/demo/cache/ 了解如何使缓存更细粒度，从而不让所有代码块选项都影响缓存。

# 15 其他语言

除了 R 语言之外，许多其他语言也通过 **knitr** 包在 R Markdown 中得到支持。语言名称由三个反引号后面花括号中的第一个单词指示。例如，```{r} 中的小写 `r` 表示代码块包含 R 代码，而 ```{python} 是一个 Python 代码块。在本章中，我们展示了一些你可能不熟悉的语言。

在 **knitr** 中，每种语言都通过语言引擎得到支持。语言引擎本质上是将代码块的源代码和选项作为输入，并返回字符串作为输出的函数。它们通过对象 `knitr::knit_engines` 进行管理。你可以通过以下方式查看现有引擎：

```
names(knitr::knit_engines$get())
```

```
## [1] "awk"       "bash"      "coffee"    "gawk"
## [5] "groovy"    "haskell"   "lein"      "mysql"
## [9] "node"      "octave"    "perl"      "psql"
## [13] "Rscript"   "ruby"      "sas"       "scala"
## [17] "sed"       "sh"        "stata"     "zsh"
## [21] "highlight" "Rcpp"      "tikz"      "dot"
## [25] "c"         "cc"        "fortran"   "fortran95"
## [29] "asy"       "cat"       "as-is"     "stan"
## [33] "block"     "block2"    "js"        "css"
## [37] "sql"       "go"        "python"    "julia"
## [41] "sass"      "scss"
```

目前，非 R 语言的大多数代码块是独立执行的。例如，同一文档中的所有 bash 代码块都在各自的会话中单独执行，因此后一个 bash 代码块无法使用前一个 bash 代码块中创建的变量，并且通过 `cd` 更改的工作目录在不同的 bash 代码块之间不会持久化。只有 R、Python 和 Julia 代码块在同一会话中执行。请注意，所有 R 代码块在同一个 R 会话中执行，所有 Python 代码块在同一个 Python 会话中执行，以此类推。R 会话和 Python 会话是两个不同的会话，但可以从一个会话访问或操作另一个会话中的对象（参见第 15.2 节）。

《R Markdown 权威指南》（Xie et al., 2018）第 2.7 节^1 展示了在 R Markdown 中使用 Python、Shell、SQL、Rcpp、Stan、JavaScript、CSS、Julia、C 和 Fortran 代码的示例。在本章中，我们将展示更多语言引擎，你可以在 https://github.com/yihui/knitr-examples 仓库中找到更多示例（查找包含单词“engine”的文件名）。

首先，让我们通过注册自定义语言引擎来揭示语言引擎的工作原理。

## 15.1 注册自定义语言引擎（*）

你可以通过方法 `knitr::knit_engines$set()` 注册自定义语言引擎。它接受一个函数作为输入，例如：

```
knitr::knit_engines$set(foo = function (options) {
  # the source code is in options$code; just do whatever
  # you want with it
})
```

这注册了 `foo` 引擎，你将能够使用以 ```{foo}``` 开头的代码块。

引擎函数有一个参数 `options`，它是代码块的代码块选项列表。你可以在 `options$code` 中以字符向量的形式访问代码块的源代码。例如，对于代码块：

```
::: {.foo}
1 + 1
2 + 2
:::
```

https://bookdown.org/yihui/rmarkdown/language-engines.html

`options` 的 code 元素将是一个字符向量 `c(' 1 + 1', ' 2 + 2')`。





语言引擎不一定非要处理计算机语言，可以处理代码块中的任何文本。首先，我们展示一个简单的引擎示例，该引擎将代码块的内容转换为大写：

```
knitr::knit_engines$set(upper = function(options) {
code <- paste(options$code, collapse = "\n")
if (options$eval)
toupper(code) else code
})
```

关键在于我们将函数 toupper 应用于“code”，并将结果作为单个字符串返回（通过用 \n 连接所有代码行）。请注意，只有当代码块选项 eval = TRUE 时才会应用 toupper()，否则返回原始字符串。这向你展示了如何在引擎函数中使用像 eval 这样的代码块选项。同样，你可以考虑在函数体中添加 if (options$results == 'hide') return()，以便在代码块选项 results = 'hide' 时隐藏输出。下面是一个使用 upper 引擎的代码块示例及其输出：

```
```{upper}
Hello, **knitr** engines!
```
```

HELLO, KNITR ENGINES!

接下来，我们展示一个名为 py 的替代 Python 引擎²示例。该引擎通过 R 函数 system2() 简单调用 python 命令来实现：

²在实践中，你应该使用内置的 python 引擎，它基于 reticulate 包，对 Python 代码块的支持要好得多（参见第 15.2 节）。

```
knitr::knit_engines$set(py = function(options) {
code <- paste(options$code, collapse = '\n')
out <- system2(
'python', c('-c', shQuote(code)), stdout = TRUE
)
knitr::engine_output(options, code, out)
})
```

要完全理解上述引擎函数，你需要知道以下内容：

- 1. 给定作为字符串的 Python 代码（上述函数中的 code），我们可以通过命令行调用 python -c 'code' 来执行代码。system2() 所做的就是此操作。我们通过在 system2() 中指定 stdout = TRUE 来收集（文本）输出。

- 2. 你可以将代码块选项、源代码和文本输出传递给函数 knitr::engine_output() 以生成最终输出。该函数处理常见的代码块选项，如 echo = FALSE 和 results = 'hide'，因此你无需处理这些情况。

knitr 中的许多语言引擎都是以这种方式定义的（即，使用 system2() 执行与语言对应的命令）。如果你对技术细节感兴趣，可以查看 R 源代码中大多数语言引擎的源代码：https://github.com/yihui/knitr/blob/master/R/engine.R。

现在我们可以使用新的 py 引擎，例如，

```
```{py}
print(1 + 1)
```
```

## 2

你甚至可以通过 knitr::knit_engines$set() 覆盖 knitr 中现有的语言引擎，如果你确定你的版本是必要的或比现有引擎更好。通常我们不建议你这样做，因为这可能会让熟悉现有引擎的用户感到惊讶，但我们还是想让你了解这种可能性。

## 15.2 运行 Python 代码并与 Python 交互

我们知道你喜欢 Python，所以我们要说得非常清楚：R Markdown 和 knitr 确实支持 Python。

要在 R Markdown 文档中添加 Python 代码块，你可以使用代码块头 ```{python}，例如，

```
```{python}
print("Hello Python!")
```
```

你可以像往常一样在代码块头中添加代码块选项，例如 echo = FALSE 或 eval = FALSE。Python 中使用 matplotlib 包绘制的图表也受支持。

R Markdown 和 knitr 中的 Python 支持基于 reticulate 包（Ushey 等人，2020 年），该包的一个重要特性是它允许 Python 和 R 之间进行双向通信。例如，你可以通过 reticulate 中的对象 py 从 R 会话访问或创建 Python 变量：

```
```{r, setup}
library(reticulate)
```
```

在 Python 会话中创建变量 'x'：

```
```{python}
x = [1, 2, 3]
```
```

在 R 代码块中访问 Python 变量 'x'：

```
```{r}
py$x
```
```

使用 R 在 Python 会话中创建新变量 'y'，并将数据框传递给 'y'：

```
```{r}
py$y <- head(cars)
```
```

在 Python 中打印变量 'y'：

```
```{python}
print(y)
```
```

有关 reticulate 包的更多信息，你可以查看其文档：https://rstudio.github.io/reticulate/。

## 15.3 通过 asis 引擎有条件地执行内容

正如其名称所示，asis 引擎原样写出代码块内容。使用此引擎的优势是你可以有条件地包含一些内容——代码块内容的显示由代码块选项 echo 决定。当 echo = FALSE 时，代码块将被隐藏。下面是一个简单示例：

```
```{r}
getRandomNumber <- function() {
sample(1:6, 1)
}
```

```{asis, echo = getRandomNumber() == 4}
According to https://xkcd.com/221/, we just generated a **true** random number!
```
```

只有当条件 getRandomNumber() == 4 随机为真时，asis 代码块中的文本才会显示。

## 15.4 执行 Shell 脚本

你可以通过 bash 或 sh 或 zsh 引擎运行 Shell 脚本，具体取决于你偏好的 shell。下面是一个 bash 示例，代码块头为 ````{bash}````：

```
```bash
ls *.Rmd | head -n 5
```
```

```
```
## 00-authors.Rmd
## 01-installation.Rmd
## 02-overview.Rmd
## 03-basics.Rmd
## 04-content.Rmd
```
```

请注意，bash 是通过 R 函数 system2() 调用的。它会忽略 ~/.bash_profile 和 ~/.bash_login 等配置文件，你可能在其中定义了命令别名或修改了像 PATH 这样的环境变量。如果你希望这些配置文件就像在终端中使用一样被执行，你可以通过 engine.opts 将参数 -l 传递给 bash，例如，

```
```{bash, engine.opts='-l'}
echo $PATH
```
```

如果你想为所有 bash 代码块全局启用 -l 参数，可以在文档开头的全局代码块选项中设置它：

```
knitr::opts_chunk$set(engine.opts = list(bash = "-l"))
```

你也可以通过将字符向量提供给代码块选项 engine.opts，向 bash 传递其他参数。

## 15.5 使用 D3 进行可视化

R 包 r2d3（Luraschi 和 Allaire，2018 年）是 D3 可视化的接口。该包可用于 R Markdown 文档以及其他应用程序（例如，Shiny）。要在 R Markdown 中使用它，你可以在代码块中调用其函数 r2d3()，或使用其 d3 引擎。后者要求你了解 D3 库和 JavaScript，这超出了本书的范围，我们将留给读者自行学习。下面是使用 d3 引擎绘制柱状图的示例：

```
```
title: Generate a chart with D3
output: html_document
```
```

首先，加载包 **r2d3** 以自动为 **knitr** 设置 'd3' 引擎：

```
```{r setup}
library(r2d3)
```
```

现在我们可以在 R 中生成数据，将其传递给 D3，并绘制图表：

```
```{d3, data=runif(30), options=list(color='steelblue')}
svg.selectAll('rect')
  .data(data)
  .enter()
  .append('rect')
  .attr('width', function(d) {return d * 672; })
  .attr('height', '10px')
  .attr('y', function(d, i) {return i * 16; })
  .attr('fill', options.color);
...
```
```

## 15.6 通过 cat 引擎将代码块内容写入文件

有时，将代码块的内容写入外部文件，并在后续的其他代码块中使用该文件会很有用。当然，你可以通过 R 函数（如 writeLines()）来实现，但问题是，当内容较长或包含特殊字符时，你要传递给 writeLines() 的字符串可能会显得别扭。下面是将长字符串写入文件 my-file.txt 的示例：

```
writeLines("This is a long character string.
It has multiple lines. Remember to escape double quotes \"\", but 'single
quotes' are OK.
I hope you not to lose your sanity when thinking about how many
backslashes you need, e.g., is it
'\\t' or '\\\\t' or '\\\\\\\\t'?",
con = "my-file.txt")
```

自 R 4.0.0 以来，这个问题已大大缓解，因为 R 开始支持 r"( )" 中的原始字符串（参见帮助页面 ?quotes），你不需要记住所有关于特殊字符的规则。即使使用原始字符串，读者在代码块中明确看到写入文件的长字符串，仍可能会有点分散注意力。

knitr 中的 cat 引擎为你提供了一种方法，可以在代码块中呈现文本内容和/或将其写入外部文件，而无需考虑 R 字符串的所有规则（例如，当你需要一个反斜杠时，需要双反斜杠）。

要将代码块内容写入文件，请在代码块选项 engine.opts 中指定文件路径，例如 engine.opts = list(file = 'path/to/file')。在底层，engine.opts 中指定的值列表将被传递给函数 base::cat()，而 file 是 base::cat() 的参数之一。接下来，我们将展示三个示例来说明 cat 引擎的用法。

### 15.6.1 写入 CSS 文件

如第 7.3 节所示，你可以在 Rmd 文档中嵌入 css 代码块以使用 CSS 样式化元素。另一种方法是通过 css 向 Pandoc 提供自定义 CSS 文件


一些 R Markdown 输出格式（例如 html_document）的选项。可以使用 cat 引擎从 Rmd 写入此 CSS 文件。

下面的示例展示了如何从文档中的代码块生成文件 custom.css，并将文件路径传递给 html_document 格式的 css 选项：

```
---
title: "Create a CSS file from a code chunk"
output:
  html_document:
    css: custom.css
---
```

下面的代码块将被写入 ‘custom.css’，并在 Pandoc 转换过程中使用。

```
```{r cat, engine.opts = list(file = "my_custom.css")}
h2 {
  color: blue;
}
```
```

## 此标题将显示为蓝色

css 代码块方法与这种方法之间的唯一区别在于，前者将 CSS 代码原位写入（即代码块所在的位置），该位置位于输出文档的 <body> 标签内，而后者将 CSS 写入输出文档的 <head> 区域。输出文档中不会有任何实际的视觉差异。

### 15.6.2 在前言中包含 LaTeX 代码

在第 6.1 节中，我们介绍了如何将 LaTeX 代码添加到前言中，这需要一个外部 .tex 文件。该文件也可以从 Rmd 生成，下面是一个示例：

```
---
title: "Create a .tex file from a chunk"
author: "Jane Doe"
classoption: twoside
output:
  pdf_document:
    includes:
      in_header: preamble.tex
---
```

```
# How it works

Write a code chunk to a file ‘preamble.tex’ to define the header and
footer of the PDF output document:

```{cat, engine.opts=list(file = 'preamble.tex')}
\usepackage{fancyhdr}
\usepackage{lipsum}
\pagestyle{fancy}
\fancyhead[CO,CE]{This is fancy header}
\fancyfoot[CO,CE]{And this is a fancy footer}
\fancyfoot[LE,RO]{The page}
\fancypagestyle{plain}\pagestyle{fancy}
```

\lipsum[1-15]

# More random content

\lipsum[16-30]
```

在上面的 cat 代码块中的 LaTeX 代码中，我们已定义了 PDF 文档的页眉和页脚。如果还想在页脚中显示作者姓名，可以在另一个 cat 代码块中将作者信息追加到 preamble.tex，选项为 engine.opts = list(file = 'preamble.tex', append = TRUE) 和 code = sprintf('\\fancyfoot[LO,RE]{%s}', rmarkdown::metadata$author)。要理解其工作原理，请回顾本节前面提到的 engine.opts 会传递给 base::cat()（因此 append = TRUE 会较早传递给 cat()），你可以通过阅读第 16.2 节来理解代码块选项 code。

### 15.6.3 将 YAML 数据写入文件并同时显示

默认情况下，cat 代码块的内容不会在输出文档中显示。如果你还想在写出后显示它，请将代码块选项 class.source 设置为语言名称。语言名称用于语法高亮。在下面的示例中，我们指定语言为 yaml：

```
```{cat, engine.opts=list(file='demo.yml'), class.source='yaml'}
a:
  aa: "something"
  bb: 1
b:
  aa: "something else"
  bb: 2
```
```

其输出显示如下，同时也生成了文件 demo.yml。

```
a:
  aa: "something"
  bb: 1
b:
  aa: "something else"
  bb: 2
```

为了证明文件 demo.yml 确实已生成，我们可以尝试使用 **yaml** 包（Stephens et al., 2020）将其读入 R：

```
xfun::tree(yaml::read_yaml("demo.yml"))
```

```
## List of 2
##  $ a:List of 2
##   ..- attr* aa= chr "something"
##   ..- attr* bb= int 1
##  $ b:List of 2
##   ..- attr* aa= chr "something else"
##   ..- attr* bb= int 2
```

## 15.7 运行 SAS 代码

你可以使用 sas 引擎运行 SAS（https://www.sas.com）代码。你需要确保 SAS 可执行文件位于环境变量 PATH 中，或者（如果你不知道 PATH 是什么）通过代码块选项 engine.path 提供 SAS 可执行文件的完整路径，例如 engine.path = "C:\\Program Files\\SASHome\\x86\\SASFoundation\\9.3\\sas.exe"。下面是一个打印 "Hello World" 的示例：

```
```{sas}
data _null_;
put 'Hello, world! ';
run;
```
```

## 15.8 运行 Stata 代码

如果已安装 Stata，可以使用 stata 引擎运行 Stata（https://www.stata.com）代码。除非可以通过环境变量 PATH 找到 stata 可执行文件，否则你需要通过代码块选项 engine.path 指定可执行文件的完整路径，例如 engine.path = "C:/Program Files(x86)/Stata15/StataSE-64.exe"。下面是一个快速示例：

```
```{stata}
sysuse auto
summarize
```
```

**knitr** 中的 stata 引擎功能相当有限。Doug Hemken 在 **Statamarkdown** 包中对其进行了大幅扩展，该包可在 GitHub 上找到：https://github.com/Hemken/Statamarkdown。你可以通过在线搜索“Stata R Markdown”来找到关于该包的教程。

## 15.9 使用 Asymptote 创建图形

Asymptote（https://asymptote.sourceforge.io）是一种用于矢量图形的强大语言。如果已安装 Asymptote（有关安装说明请参阅其网站），可以使用 asy 引擎在 R Markdown 中编写和运行 Asymptote 代码。下面的示例复制自仓库 https://github.com/vectorgraphics/asymptote，其输出如图 15.1 所示：

```
import graph3;
import grid3;
import palette;
settings.prc = false;
currentprojection=orthographic(0.8,1,2);
size(500, 400,IgnoreAspect);
real f(pair z) {return cos(2*pi*z.x)*sin(2*pi*z.y);}
surface s=surface(f,(-1/2, -1/2),(1/2,1/2),50,Spline);
surface S=planeproject(unitsquare3)*s;
S.colors(palette(s.map(zpart),Rainbow()));
draw(S,nolight);
draw(s,lightgray+opacity(0.7));
grid3(XYZgrid);
```

请注意，对于 PDF 输出，你可能需要一些额外的 LaTeX 包，否则可能会出现如下错误：

! LaTeX Error: File 'ocgbase.sty' not found.

![](img/50df2e4cd922aed887181e4d3351916e_272_0.png)

图 15.1：使用 Asymptote 制作的 3D 图形。

如果发生此类错误，请参见第 1.3 节了解如何安装缺失的 LaTeX 包。

在上面的 asy 代码块中，我们使用了设置 settings.prc = false。如果没有此设置，当输出格式为 PDF 时，Asymptote 会生成交互式 3D 图形。但是，交互式图形只能在 Acrobat Reader 中查看。如果你使用 Acrobat Reader，可以与图形进行交互。例如，可以用鼠标旋转图 15.1 中的 3D 表面。

### 15.9.1 在 R 中生成数据并在 Asymptote 中读取

下面我们展示一个示例，首先将 R 中生成的数据保存到 CSV 文件中（下面是一个 R 代码块）：

```
```r
x <- seq(0, 5, length.out = 100)
y <- sin(x)
writeLines(paste(x, y, sep = ","), "sine.csv")
```
```

然后在 Asymptote 中读取它，并根据数据绘制图形，如图 15.2 所示（下面是一个 asy 代码块）：

```
```asy
import graph;
size(400, 300, IgnoreAspect);
settings.prc = false;
// import data from csv file
file in=input("sine.csv").line().csv();
real[][] a=in.dimension(0,0);
a=transpose(a);
// generate a path
path rpath = graph(a[0], a[1]);
path lpath = (1,0)--(5,1);
// find intersection
pair pA=intersectionpoint(rpath,lpath);
// draw all
draw(rpath,red);
draw(lpath,dashed + blue);
dot("$\delta$",pA,NE);
xaxis("$x$", BottomTop, LeftTicks);
yaxis("$y$", LeftRight, RightTicks);
```
```

## 15.10 使用 Sass/SCSS 设置 HTML 页面样式

Sass（https://sass-lang.com）是一种 CSS 扩展语言，允许你以比纯 CSS 灵活得多的方式创建 CSS 规则。如果有兴趣学习，请参阅其官方文档。

![](img/50df2e4cd922aed887181e4d3351916e_274_0.png)

图 15.2：将数据从 R 传递到 Asymptote 以绘制图形。

R 包 sass（Cheng et al., 2020）可用于将 Sass 编译为 CSS。基于 sass 包，knitr 包含两种语言引擎：sass 和 scss（分别对应 Sass 和 SCSS 语法），用于将代码块编译为 CSS。下面是一个 scss 代码块，其代码块标题为 ```` {scss}：

```
$font-stack: "Comic Sans MS", cursive, sans-serif;
$Primary-color: #00FF00;
.book.font-family-1 {
  font: 100% $font-stack;
  color: $Primary-color;
}
```





你也可以使用 sass 引擎，Sass 语法与 SCSS 语法略有不同，例如，

```sass
::: {.sass}
$font-stack: "Comic Sans MS", cursive, sans-serif
$primary-color: #00FF00

.book.font-family-1
  font: 100% $font-stack
  color: $primary-color
:::
```

如果你正在阅读本节的 HTML 版本，你会注意到本页面的字体已更改为 Comic Sans，这可能会让你感到惊讶，但请不要惊慌——你并没有中风。

sass/scss 代码块通过 sass::sass() 函数编译。目前你可以通过代码块选项 engine.opts 自定义 CSS 代码的输出样式，例如 engine.opts = list(style = "expanded")。默认样式为 "compressed"。如果你不确定这意味着什么，请参阅帮助页面 ?sass::sass_options 并查找 output_style 参数。

https://bookdown.org/yihui/rmarkdown-cookbook/eng-sass.html
https://twitter.com/andrewheiss/status/12504388044542361600

# 16 管理项目

当你处理较大的项目或报告时，可能不希望将所有文本和代码都放在一个 R Markdown 文档中，而是将其组织在较小的单元中。本章介绍了如何组织与 R Markdown 相关的多个文件的技巧。

## 16.1 调用外部 R 脚本

如果你的 R Markdown 文档包含大量代码，可以考虑将部分代码放在外部 R 脚本中，并通过 `source()` 或 `sys.source()` 运行这些脚本，例如，

```{r, include=FALSE}
source("your-script.R", local = knitr::knit_global())
# or sys.source("your-script.R", envir = knitr::knit_global())
```

我们建议你在 `source()` 中显式使用参数 `local`，或在 `sys.source()` 中显式使用 `envir`，以确保代码在正确的环境中求值，即 `knitr::knit_global()`。它们的默认值可能不是合适的环境：你可能会在错误的环境中创建变量，并惊讶地发现某些对象在后续代码块中找不到。

接下来，在 R Markdown 文档中，你可以使用这些脚本中创建的对象（例如，数据对象或函数）。这种方式不仅能让你的 R Markdown 文档更加整洁，还能让你开发 R 代码更加方便（例如，使用纯 R 脚本调试 R 代码通常比在 R Markdown 中更容易）。

请注意，我们在上面的示例中使用了 `include = FALSE`，因为我们只想执行脚本而不显示任何输出。如果你确实需要输出，可以移除此代码块选项，或使用第 11.7 节中的选项来有选择地隐藏或显示不同类型的输出。

## 16.2 将外部脚本读入代码块

第 16.1 节中 source() 方法的一个缺点是，默认情况下你无法看到源代码。你可以使用 source(..., echo = TRUE)，但源代码不会被正确语法高亮。此外，你需要小心 source() 的 local 参数，如第 16.1 节所述。本节介绍了一种不存在这些问题的替代方法。

基本上，当你有一个或多个外部脚本时，可以读取它们并将内容传递给代码块的 code 选项。code 选项可以接受一个字符向量，并将其视为代码块的内容。下面我们展示几个示例。

- code 选项可以接受一个源代码的字符向量。例如：

```{r, code=c(' + l', 'if (TRUE) plot(cars)')}
```

- 你也可以读取外部文件：

```{r, code=xfun::read_utf8('your-script.R')}
```

- 你可以读取任意数量的脚本：

```{r, include=FALSE}
read_files <- function(files) {
  unlist(lapply(files, xfun::read_utf8))
}
```

```{r, code=read_files(c('one.R', 'two.R'))}
```

你也可以读取其他语言的脚本。有关如何在 R Markdown 中使用其他语言，请参见第 15 章。以下是一些非 R 代码的更多示例。

- 读取 Python 脚本：

```{python, code=xfun::read_utf8('script.py')}
```

- 读取 C++ 文件：

```{Rcpp, code=xfun::read_utf8('file.cpp')}
```

使用 code 选项，你可以在喜欢的编辑器中开发复杂代码，并将其读入 R Markdown 文档的代码块中。

## 16.3 从外部脚本读取多个代码块（*）

在第 16.2 节中，我们介绍了一种将代码读入单个代码块的方法。本节介绍了一种从外部脚本读取多个代码块的方法。关键是你需要在脚本中为代码添加标签，并在 R Markdown 文档的代码块中使用相同的标签，以便外部脚本中的代码可以通过函数 knitr::read_chunk() 映射到代码块。要在脚本中为一段代码添加标签，请在 ### --- 之后写上标签（可选，你可以在该行末尾添加一系列破折号）。一个脚本可以包含多个带标签的代码块，例如，

```
### ---- test-a -------
1 + 1

### ---- test-b -------
if (TRUE) {
  plot(cars)
}
```

我们假设上面脚本的文件名为 test.R。在 R Markdown 文档中，我们可以通过 knitr::read_chunk() 读取它，并使用带标签的代码块中的代码，例如，

读取外部脚本：

```{r, include=FALSE, cache=FALSE}
knitr::read_chunk('test.R')
```

现在我们可以使用代码，例如，

```{r, test-a, echo=FALSE}
```

```{r, test-b, fig.height=4}
```

请注意，我们使用 knitr::read_chunk() 主要是为了其副作用，因此请确保调用此函数的代码块未被缓存（有关解释，请参见第 11.4 节）。

与第 16.1 节和第 16.2 节中介绍的方法一样，此方法也为你提供了在独立环境中开发代码的灵活性。

## 16.4 子文档（*）

当你觉得 R Markdown 文档太长时，可以考虑将其拆分为较短的文档，并通过代码块选项 child 将它们作为子文档包含在主文档中。child 选项接受一个子文档路径的字符向量，例如，

```{r, child=c('one.Rmd', 'two.Rmd')}
```

由于 knitr 代码块选项可以接受任意 R 表达式的值，child 选项的一个应用是有条件地包含文档。例如，如果你的报告包含一个附录，其中包含老板可能不感兴趣的技术细节，你可以使用一个变量来控制是否将此附录包含在报告中：

如果此报告是给老板阅读的，请将 'BOSS_MODE' 改为 'TRUE'：

```{r, include=FALSE}
BOSS_MODE <- FALSE
```

有条件地包含附录：

```{r, child=if (!BOSS_MODE) 'appendix.Rmd'}
```

或者，如果你正在撰写一场尚未进行的足球比赛的新闻报道，你可以根据比赛结果包含不同的子文档，例如 child = if (winner == 'brazil') 'brazil.Rmd' else 'germany.Rmd'。一旦比赛（德国对阵巴西）结束，你就可以发布报告。

编译子文档的另一种方法是使用函数 knitr::knit_child()。你可以在 R 代码块或内联 R 表达式中调用此函数，例如，

```{r, echo=FALSE, results='asis'}
res <- knitr::knit_child('child.Rmd', quiet = TRUE)
cat(res, sep = '\n')
```

函数 knit_child() 返回一个编织输出的字符向量，我们可以使用 cat() 和代码块选项 results = 'as-is' 将其写回主文档。

你甚至可以将子文档用作模板，并使用不同的参数反复对其调用 knit_child()。在下面的示例中，我们使用 mpg 作为响应变量，mtcars 数据中的其余每个变量作为解释变量来运行回归。

```{r, echo=FALSE, results='asis'}
res <- lapply(setdiff(names(mtcars), 'mpg'), function(x) {
  knitr::knit_child(text = c(
    '## Regression on "', x, '"',
    '',
    '```{r}',
    'lm(mpg ~ ., data = mtcars[, c("mpg", x))]',
    '```'
    ''),
    envir = environment(), quiet = TRUE)
})
cat(unlist(res), sep = '\n')
```

为了使上述示例自包含，我们使用了 knit_child() 的 text 参数


而不是作为文件输入来传递要编织的 R Markdown 内容。你当然可以将内容写入文件，并改为将路径传递给 knit_child()。例如，你可以将以下内容保存为名为 template.Rmd 的文件：

```
## Regression on `r x`
```{r}
lm(mpg ~ ., data = mtcars[, c("mpg", x)])
```
```

改为编织该文件：

```r
res <- lapply(setdiff(names(mtcars), 'mpg'), function(x) {
  knitr::knit_child(
    'template.Rmd', envir = environment(), quiet = TRUE
  )
})
cat(unlist(res), sep = '\n')
```

## 16.5 保留图表文件

大多数 R Markdown 输出格式默认使用 self_contained = TRUE 选项。这会导致 R 图表被嵌入到输出文档中，因此在查看输出文档时不需要中间图表文件。因此，渲染 Rmd 文档后，图表文件夹（通常带有 _files 后缀）将被删除。

有时你可能希望保留图表文件。例如，某些学术期刊要求作者单独提交图表文件。对于 R Markdown，有三种方法可以避免自动删除这些文件：

- 1. 如果输出格式支持此选项，请使用 self_contained = FALSE 选项，例如：

```yaml
output:
  html_document:
    self_contained: false
```

然而，这意味着图表文件不会被嵌入到输出文档中。如果这不是你想要的，可以考虑接下来的两种方法。

- 2. 为至少一个代码块启用缓存（参见第 11.4 节）。启用缓存后，R Markdown 不会删除图表文件夹。

- 3. 如果输出格式支持此选项，请使用 keep_md = TRUE 选项，例如：

```yaml
output:
  word_document:
    keep_md: true
```

当你要求 R Markdown 保留中间 Markdown 输出文件时，它也会保留图表文件夹。

## 16.6 R 代码块的工作目录

默认情况下，R 代码块的工作目录是包含 Rmd 文档的目录。例如，如果 Rmd 文件的路径是 ~/Downloads/foo.Rmd，则评估 R 代码块的工作目录是 ~/Downloads/。这意味着当你在代码块中使用相对路径引用外部文件时，需要知道这些路径是相对于 Rmd 文件所在目录的。对于上述 Rmd 示例文件，代码块中的 read.csv("data/iris.csv") 表示读取 CSV 文件 ~/Downloads/data/iris.csv。

如果不确定，可以在代码块中添加 getwd()，编译文档，然后检查 getwd() 的输出。

有时你可能希望使用另一个目录作为工作目录。更改工作目录的常用方法是 setwd()，但请注意，setwd() 在 R Markdown（或其他类型的 knitr 源文档）中不是持久的，这意味着 setwd() 仅对当前代码块有效，并且在该代码块评估后工作目录将被恢复。

如果要更改所有代码块的工作目录，可以在文档开头通过设置代码块来设置：

```r
::: {r, setup, include=FALSE}
knitr::opts_knit$set(root.dir = '/tmp')
:::
```

这将更改所有后续代码块的工作目录。

如果你使用 RStudio，也可以从菜单 Tools -> Global Options -> R Markdown 中选择工作目录（参见图 16.1）。默认工作目录是 Rmd 文件所在的目录，还有另外两种可能的选择：你可以使用 R 控制台的当前工作目录（选项“Current”），或者使用包含此 Rmd 文件的项目的根目录作为工作目录（选项“Project”）。

在 RStudio 中，你还可以使用特定的工作目录编织单个 Rmd 文档，如图 16.2 所示。更改“Knit Directory”并单击“Knit”按钮后，knitr 将使用新的工作目录来评估你的代码块。所有这些设置归根结底都是 knitr::opts_knit$set(root.dir = ...)，如前所述，因此如果你对这些选择都不满意，可以使用 knitr::opts_knit$set() 自己指定一个目录。

![](img/50df2e4cd922aed887181e4d3351916e_284_0.png)

图 16.1 在 RStudio 中更改所有 R Markdown 文档的默认工作目录。

工作目录没有绝对正确的选择。每种选择都有其自身的优缺点：

- 如果你将 Rmd 文档目录用作代码块的工作目录（knitr 的默认设置），则假设文件路径是相对于 Rmd 文档的。这与 Web 浏览器处理相对路径的方式类似，例如，对于 HTML 页面 https://www.example.org/path/to/page.html 上的图像 <img src="foo/bar.png" />，你的 Web 浏览器将尝试从 https://www.example.org/path/to/foo/bar.png 获取该图像。换句话说，相对路径 foo/bar.png 是相对于 HTML 文件所在目录的，即 https://www.example.org/path/to/。

![](img/50df2e4cd922aed887181e4d3351916e_285_0.png)

图 16.2 在 RStudio 中使用其他可能的工作目录编织 Rmd 文档。

这种方法的优点是，你可以随意移动 Rmd 文件及其引用的文件（*连同*它们），只要它们的相对位置保持不变即可。对于上面的 HTML 页面和图像示例，文件 page.html 和 foo/bar.png 可以一起移动到不同的目录，例如 https://www.example.org/another/path/，而你不需要更新 `<img/>` src 属性中的相对路径。

一些用户喜欢将 Rmd 文档中的相对路径视为“相对于 R 控制台的工作目录”，而不是“相对于 Rmd 文件”。因此，**knitr** 的默认工作目录感觉令人困惑。我在设计 **knitr** 时没有将 R 控制台的工作目录作为默认值的原因是，用户可以随时使用 `setwd()` 更改工作目录。此工作目录不保证稳定。每次用户在控制台中调用 `setwd()` 时，都存在 Rmd 文档中的文件路径可能变得无效的风险。文件路径取决于外部因素（`setwd()`），这超出了 Rmd 文件的控制范围，这可能令人惊讶。如果在考虑相对路径时将 Rmd 文件视为“宇宙中心”，则 Rmd 文件内部的路径可能更稳定。

此外，如果你不想过度纠结于相对路径，可以在 RStudio 中使用其自动完成功能输入路径，如图 16.3 所示。RStudio 将尝试自动完成相对于 Rmd 文件的路径。

- 使用 R 控制台的工作目录可以是以编程方式或交互方式编织文档的一个好选择。例如，你可以在循环中多次编织一个文档，并且每次使用不同的工作目录来读取该目录中的不同数据文件（文件名相同）。**ezknitr** 包（Attali, 2016）主张这种工作目录，它基本上使用 knitr::opts_knit$set(root.dir) 来更改 knitr 中代码块的工作目录。

- 将项目目录用作工作目录需要一个明显的假设：你必须首先使用一个项目（例如，RStudio 项目或版本控制项目），这可能是这种方法的一个缺点。这种工作目录的优点是，任何 Rmd 文档中的所有相对路径都是相对于项目根目录的，因此你不需要考虑 Rmd 文件在项目中的位置或相应调整其他文件的相对路径。here 包（Müller, 2017）主张这种工作目录，它提供 here() 函数，通过解析传递给它的相对路径来返回绝对路径（请记住，相对路径是相对于项目根目录的）。缺点是，当你将引用的文件与 Rmd 文件一起移动到项目中的另一个位置时，你需要更新 Rmd 文档中的引用路径。当你与他人共享 Rmd 文件时，你还必须共享整个项目。

这类路径类似于 HTML 中没有协议或域名的绝对路径。例如，页面 https://www.example.org/path/to/page.html 上的图像 <img src='/foo/bar.png' /> 指向网站根目录下的图像，即 https://www.example.org/foo/bar.png。图像 src 属性中的前导 / 表示网站的根目录。如果你想了解更多（或进一步让自己困惑）关于 HTML 中绝对路径和相对路径的信息，请参阅 blogdown 书籍的附录 B.1[^1]（Xie et al., 2017）。

[^1]: https://bookdown.org/yihui/blogdown/html.html

处理相对路径时，工作目录的主要痛点源于这个问题：相对于什么？如前所述，不同的人有不同的偏好，并没有绝对正确的答案。

![](img/50df2e4cd922aed887181e4d3351916e_286_0.png)

图 16.3 在 RStudio 中自动完成 Rmd 文档的文件路径。




## 16.7 R 包 vignettes

如果你有开发 R 包的经验，或者你的项目需要为项目中编写的自定义函数提供清晰的文档和严格的测试，你可以考虑将项目组织为一个 R 包。如果你不知道如何创建 R 包，可以在 RStudio IDE 中轻松入门：点击菜单 文件 -> 新建项目，并将项目类型选择为 R 包。

使用 R 包来管理项目有很多好处。例如，你可以将数据集放在 data/ 文件夹中，在 R/ 目录下编写 R 代码，生成文档（例如，使用 roxygen2 包（Wickham et al., 2014））到 man/ 目录，并向 test/ 添加单元测试。说到 R Markdown 报告，你可以将它们编写为位于 vignettes/ 下的包 vignette。在 vignette 中，你可以加载数据集并调用包中的函数。当你构建包（通过命令 R CMD build 或 RStudio）时，vignette 将被自动编译。

在 R Markdown 中创建包 vignette，最简单的方法是通过 RStudio 菜单 文件 -> 新建文件 -> R Markdown -> 从模板（参见图 16.4）。然后从 rmarkdown 包中选择“包 vignette”，你将得到一个 vignette 模板。修改模板的标题、作者和其他元数据后，你就可以开始编写报告内容了。

或者，你可以安装 usethis 包（Wickham and Bryan, 2020），并使用其函数 `usethis::use_vignette()` 来创建 vignette 骨架。以下是包 vignette 的 YAML 前置元数据通常的样子：

![](img/50df2e4cd922aed887181e4d3351916e_288_0.png)

图 16.4 在 RStudio 中创建包 vignette。

```
---
title: "Vignette Title"
author: "Vignette Author"
output: rmarkdown::html_vignette
vignette: >
  %\VignetteIndexEntry{Vignette Title}
  %\VignetteEngine{knitr::rmarkdown}
  %\VignetteEncoding{UTF-8}
---
```

请注意，你需要同时在 title 字段和 \VignetteIndexEntry{} 命令中更改 vignette 标题。除了 vignette 中的上述信息外，你还需要在包的 DESCRIPTION 文件中完成两件事：

- 1. 在 DESCRIPTION 文件中指定 VignetteBuilder: knitr。
- 2. 在 DESCRIPTION 中添加 Suggests: knitr, markdown。

vignette 的输出格式不必是 HTML。它也可以是 PDF，因此你也可以使用 output: pdf_document。任何其他生成 HTML 或 PDF 的输出格式也可以，例如 beamer_presentation 和 tufte::tufte_html。但是，目前，R 只识别 HTML 和 PDF vignette。

## 16.8 R 包中的 R Markdown 模板

第 16.7 节中的图 16.4 说明了从 rmarkdown 包中检索可编辑的“包 vignette (HTML)”模板的过程。此 R Markdown 文件已预填充 R 包 vignette 所需的适当元数据。

同样，任何包都可以包含 R Markdown 模板，包用户可以通过 RStudio IDE（如图所示）或使用 rmarkdown::draft() 函数在任何平台上访问这些模板。

### 16.8.1 模板用例

模板是共享自定义结构、样式和内容的有用方式。这种“在野外”的优秀示例有很多。

许多模板通过预填充 YAML 元数据来添加结构和样式。我们已经通过 rmarkdown 包的“包 vignette (HTML)”模板看到了一个示例。同样，rmdformats 包（Barrier, 2020）提供了一些模板，这些模板将不同的自定义样式函数传递给 output 选项。

其他模板演示了包所需的文档结构。例如，pagedown 包（Xie et al., 2020）包含用于海报、简历和其他页面布局的众多模板。同样，xaringan 包的“忍者演示”模板（Xie, 2020f）演示了许多不同幻灯片格式选项的语法。

模板还可以演示包的功能和语法。例如，flexdashboard 包（Iannone et al., 2020）和 learnr 包（Schloerke et al., 2020）都包含带有代码块的模板，这些代码块分别调用包中的函数来创建示例仪表板或教程。

同样，模板还可以包含样板内容。例如，**rticles** 包（Allaire et al., 2020）提供了许多此类模板，以使 R Markdown 输出符合不同学术期刊所需的样式和内容指南。样板内容在组织环境中也很有用，例如团队生成季度报告。

### 16.8.2 模板设置

**usethis** 包（Wickham and Bryan, 2020）提供了一个用于创建模板的有用函数。运行 `usethis::use_rmarkdown_template("Template Name")` 将自动创建所需的目录结构和文件（你应提供自己的模板名称）。

如果你希望手动设置模板，请在 inst/rmarkdown/templates 目录下创建一个子目录。在此目录中，你需要保存至少两个文件：

- 1. 一个名为 `template.yaml` 的文件，它为 RStudio IDE 提供基本元数据，例如模板的人类可读名称。至少，此文件应包含 name 和 description 字段，例如，

```
name: Example Template
description: What this template does
```

如果你希望在选择模板时创建新目录，可以包含 `create_dir: true`。如果你的模板依赖于其他资源，这很有用。例如，**learnr** 包模板² 设置了 `create_dir: true`，而 **flexdashboard** 包模板³ 使用默认值 `create_dir: false`。你可以尝试在 RStudio 中打开这两个模板，以注意到不同的用户提示。

²https://github.com/rstudio/learnr/blob/master/inst/rmarkdown/templates/tutorial/template.yaml
³https://github.com/rstudio/flexdashboard/blob/master/inst/rmarkdown/templates/flex_dashboard/template.yaml

- 2. 保存在 `skeleton/skeleton.Rmd` 下的 R Markdown 文档。这可以包含你希望放入 R Markdown 文档的任何内容。

可选地，`skeleton` 文件夹还可以包含模板使用的其他资源，如样式表或图像。这些文件将与模板一起加载到用户的计算机上。

有关构建自定义 R Markdown 模板的更多详细信息，请参阅 RStudio Extensions⁴ 网站和《R Markdown 权威指南》（Xie et al., 2018）中的文档模板章节⁵。

⁴https://rstudio.github.io/rstudio-extensions/rmarkdown_templates.html
⁵https://bookdown.org/yihui/rmarkdown/document-templates.html

## 16.9 使用 bookdown 编写书籍和长篇报告

**bookdown** 包（Xie, 2020c）旨在创建由多个 R Markdown 文档组成的长篇文档。例如，如果你想写一本书，可以在各自的 Rmd 文件中编写每个章节，并使用 **bookdown** 将这些 Rmd 文件编译成一本书。

对于 RStudio 用户，最简单的入门方式是通过 IDE 创建一个 **bookdown** 项目：选择 文件 -> 新建项目 -> 新建目录 -> 使用 bookdown 的图书项目，如图 16.5 所示。

如果你不使用 RStudio，或者更喜欢从控制台操作，可以通过调用函数 `bookdown::bookdown_skeleton('your-bookdir')` 来获得相同的结果。

为了演示用法，我们在同一目录中提供了一个由三个文件组成的最小示例：

```
directory
|- index.Rmd
|- 01-intro.Rmd
|- 02-analysis.Rmd
```

![](img/50df2e4cd922aed887181e4d3351916e_292_0.png)

图 16.5 在 RStudio 中创建 bookdown 项目。

下面我们展示每个文件的内容并说明其作用。

- *index.Rmd*:

```
---
title: "A Minimal bookdown Project"
site: bookdown::bookdown_site
output: bookdown::gitbook
---

# Preface {-}

Some content
```

第一个文件通常称为 index.Rmd。它应该是你提供 YAML 前置元数据的唯一 Rmd 文件。它还应包含特殊的 YAML 字段 site: bookdown::bookdown_site，以便 rmarkdown 知道使用 bookdown 构建所有 Rmd



文件，而不是渲染单个 Rmd 文件。你可以使用任何 **bookdown** 输出格式，例如 `bookdown::gitbook`、`bookdown::pdf_book`、`bookdown::word_document2` 和 `bookdown::epub_book`。

接下来的两个 Rmd 文件是两个章节：

- **01-intro.Rmd:**

```
# Chapter 1

This is chapter 1.
```

- **02-analysis.Rmd:**

```
# Chapter 2

This is chapter 2.
```

要渲染这些 Rmd 文件，你应该调用 `bookdown::render_book('index.Rmd')`，而不是 `rmarkdown::render()`。在底层，**bookdown** 默认将所有 Rmd 文件合并为一个 Rmd 文件并对其进行编译。文件按字母顺序合并。这就是为什么我们在上面的示例中为文件名添加了数字前缀。

对于 **bookdown** 项目，你可以自定义许多设置。要全面了解 **bookdown**，可以参阅 **rmarkdown** 书籍的第 18 章（Xie et al., 2018）。有关完整文档，请参阅 **bookdown** 书籍（Xie, 2016）。

## 16.10 使用 blogdown 构建网站

如果你想基于 R Markdown 构建网站，可以考虑使用 **blogdown** 包（Xie, 2020b）。入门最简单的方法是使用 RStudio 菜单 File -> New Project -> New Directory -> Website using blogdown，如图 16.5 所示。如果你以前从未使用过 **blogdown**，可以在对话框中使用默认设置，否则可以自定义网站主题等内容。如果你不使用 RStudio，可以在空目录下调用函数 `blogdown::new_site()` 来创建新网站。

网站项目可以包含任意数量的 Rmd 文档。它们可以是普通页面，也可以是博客文章。R Markdown 使你更容易维护网站，因为网站上的结果会自动动态生成。

我们建议你阅读 **blogdown** 书籍的第 16 章（Xie et al., 2017），以了解该包的概览以及维护网站的基本工作流程。

https://bookdown.org/yihui/blogdown/get-started.html

# 17 工作流程

本章介绍了一些关于使用单个 R Markdown 文档以及运行 R Markdown 项目的技巧。你还可以参阅《R for Data Science》（Wickham and Grolemund, 2016）的第 30 章¹，该章简要介绍了使用分析笔记本（包括 R Markdown 文档）的一些技巧。Nicholas Tierney 也在《R Markdown for Scientists》一书中讨论了工作流程。²

¹https://r4ds.had.co.nz/r-markdown-workflow.html
²https://rmd4sci.njtierney.com/workflow.html

## 17.1 使用 RStudio 键盘快捷键

只要安装了 R、rmarkdown 包和 Pandoc，R Markdown 格式就可以与你选择的任何编辑器一起使用。但是，RStudio 与 R Markdown 深度集成，因此你可以流畅地使用 R Markdown。

与任何 IDE（集成开发环境）一样，RStudio 也有键盘快捷键。完整列表可在菜单 Tools -> Keyboard Shortcuts Help 下找到。与 R Markdown 相关的一些最有用的快捷键在表 17.1 中总结。

此外，你可以按 F7 键拼写检查文档。你也可以通过 Ctrl + Alt + F10（macOS 上为 Command + Option + F10）重启 R 会话。定期重启有助于可重复性，因为如果结果是从新的 R 会话中计算得出的，则更有可能可重复。这也可以通过工具栏 Run 按钮后面的下拉菜单 Restart R and Run All Chunks 来完成。

表 17.1 与 R Markdown 相关的 RStudio 键盘快捷键。

| 任务 | Windows & Linux | macOS |
|---|---|---|
| 插入 R 块 | Ctrl+Alt+I | Command+Option+I |
| 预览 HTML | Ctrl+Shift+K | Command+Shift+K |
| Knitr 文档 (knitr) | Ctrl+Shift+K | Command+Shift+K |
| 编译笔记本 | Ctrl+Shift+K | Command+Shift+K |
| 编译 PDF | Ctrl+Shift+K | Command+Shift+K |
| 运行上方所有块 | Ctrl+Alt+P | Command+Option+P |
| 运行当前块 | Ctrl+Alt+C | Command+Option+C |
| 运行当前块 | Ctrl+Shift+Enter | Command+Shift+Enter |
| 运行下一个块 | Ctrl+Alt+N | Command+Option+N |
| 运行所有块 | Ctrl+Alt+R | Command+Option+R |
| 转到下一个块/标题 | Ctrl+PgDown | Command+PgDown |
| 转到上一个块/标题 | Ctrl+PgUp | Command+PgUp |
| 显示/隐藏文档大纲 | Ctrl+Shift+0 | Command+Shift+0 |
| 构建书籍、网站等 | Ctrl+Shift+B | Command+Shift+B |

## 17.2 拼写检查 R Markdown

如果你使用 RStudio IDE，可以按 F7 键或点击菜单 Edit -> Check spelling 来拼写检查 Rmd 文档。RStudio v1.3 开始提供实时拼写检查，因此使用此版本或更高版本的 RStudio 时，你不再需要手动触发拼写检查。

如果你不使用 RStudio，spelling 包（Ooms and Hester, 2019）有一个函数 spell_check_files()，可以检查常见文档格式（包括 R Markdown）的拼写。在拼写检查 Rmd 文档时，它会跳过代码块，只检查普通文本。

## 17.3 使用 rmarkdown::render() 渲染 R Markdown

如果你不使用 RStudio 或任何其他 IDE，你需要知道这个事实：R Markdown 文档是通过函数 rmarkdown::render() 渲染的。这意味着你可以在任何 R 脚本中以编程方式渲染 R Markdown 文档。例如，你可以在 for 循环中为国家的每个州渲染一系列报告：

```
for (state in state.name) {
  rmarkdown::render(
    'input.Rmd', output_file = paste0(state, '.html')
  )
}
```

输出文件名对每个州都不同。你还可以在文档输入 Rmd 中使用 state 变量，例如：

```
---
title: "A report for 'r state'"
output: html_document
---

The area of 'r state' is 'r state.area[state.name == state]'
square miles.
```

你可以阅读帮助页面 ?rmarkdown::render 以了解其他可能的参数。这里我们只想提及其中两个，即 clean 和 envir 参数。

前者（clean）在 Pandoc 转换出错时特别有助于调试。如果你调用 rmarkdown::render(... clean = FALSE)，所有中间文件都将被保留，包括从 .Rmd 文件编织的中间 .md 文件。如果 Pandoc 发出错误信号，你可以从此 .md 文件开始调试。

后者（envir）提供了一种方法，在调用 rmarkdown::render(..., envir = new.env()) 时保证使用空的新环境来渲染文档，因此你在代码块中创建的对象将留在这个环境中，而不会污染你当前的全局环境。另一方面，如果你希望在新的 R 会话中渲染 Rmd 文档，以便当前 R 会话中的对象不会污染你的 Rmd 文档，你可以在 xfun::Rscript_call() 中调用 rmarkdown::render，例如：

```
xfun::Rscript_call(
  rmarkdown::render,
  list(input = 'my-file.Rmd', output_format = 'pdf_document')
)
```

此方法类似于单击 RStudio 中的 Knit 按钮，它也会在新的 R 会话中渲染 Rmd 文档。如果你需要在另一个 Rmd 文档内渲染 Rmd 文档，我们强烈建议你使用此方法，而不是在代码块中直接调用 rmarkdown::render()，因为 rmarkdown::render() 在内部创建并依赖许多副作用，这可能会影响同一 R 会话中其他 Rmd 文档的渲染。

xfun::Rscript_call() 的第二个参数接受一个要传递给 rmarkdown::render() 的参数列表。事实上，xfun::Rscript_call 是一个通用函数，用于在新的 R 会话中调用任何 R 函数（可选带参数）。如果你感兴趣，请参阅其帮助页面。

## 17.4 参数化报告

在第 17.3 节中，我们提到了在 for 循环中渲染一系列报告的一种方法。实际上，rmarkdown::render() 有一个名为 params 的参数，专门为此任务设计。你可以通过此参数参数化你的报告。当你为报告指定参数时，可以在报告中使用变量 params。例如，如果你调用：

```
for (state in state.name) {
  rmarkdown::render('input.Rmd', params = list(state = state))
}
```

然后在 input.Rmd 中，对象 params 将是一个包含 state 变量的列表：

```
---
title: "A report for 'r params$state'"
output: html_document
---

The area of 'r params$state' is
'r state.area[state.name == params$state]'
square miles.
```

为报告指定参数的另一种方法是使用 YAML 字段 params，例如：

```
---
title: Parameterized reports
output: html_document
params:
  state: Nebraska
  year: 2019
  midwest: true
---
```

请注意，你可以在 params YAML 字段或 rmarkdown::render() 的 params 参数中包含任意数量的参数。如果 YAML 字段和参数都存在，则


参数值将覆盖参数中的对应YAML参数。例如，当我们在具有params字段的前一个示例上调用rmarkdown::render(..., params = list(state = 'Iowa', year = 2018)时，params$state将变为Iowa（而不是Nebraska），params$year将变为2018（而不是2019）在R Markdown文档中。

当将同一R Markdown文档渲染为一系列报告时，你需要调整rmarkdown::render()的output_file参数，以确保每个报告都有唯一文件名。否则，你将意外覆盖某些报告文件。例如，你可以编写一个函数为每个州和每个年份生成报告：

```
render_one <- function(state, year) {
  # assuming the output format of input.Rmd is PDF
  rmarkdown::render(
    'input.Rmd',
    output_file = paste0(state, '-', year, '.pdf'),
    params = list(state = state, year = year),
    envir = parent.frame()
  )
}
```

然后你可以使用嵌套for循环生成所有报告：

```
for (state in state.name) {
  for (year in 2000:2020) {
    render_one(state, year)
  }
}
```

最后，你将得到一系列报告文件，例如Alabama-2000.pdf、Alabama-2001.pdf、Wyoming-2019.pdf和Wyoming-2020.pdf。

对于参数化报告，你还可以通过由Shiny创建的图形用户界面（GUI）交互式输入参数。这要求你在YAML中提供params字段，rmarkdown将自动为每个参数使用适当的输入小部件创建GUI（例如，布尔参数将提供复选框）。

如果你不使用RStudio，可以调用带有params = 'ask'的rmarkdown::render()来启动GUI：

```
rmarkdown::render("input.Rmd", params = "ask")
```

如果你使用RStudio，可以单击Knit按钮后面的“带参数编译”菜单。图17.1显示了参数的示例GUI。

有关参数化报告的更多信息，你可以阅读《R Markdown权威指南》（Xie et al., 2018）的第15章³。

## 17.5 自定义 Knit 按钮 (*)

当你在RStudio中单击Knit按钮时，它将在新的R会话中调用rmarkdown::render()函数，并在同一目录下输出一个与输入文件同名基本名称的文件。例如，以html_document输出格式编译example.Rmd将创建输出文件example.html。

³https://bookdown.org/yihui/rmarkdown/parameterized-reports.html

![](img/50df2e4cd922aed887181e4d3351916e_300_0.png)

图17.1 使用GUI输入参数来编译R Markdown文档。

可能存在我们希望自定义文档渲染方式的情况。例如，也许我们希望渲染后的文档包含当前日期，或者希望将编译后的报告输出到不同的目录。虽然我们可以通过调用带有适当output_file参数的rmarkdown::render()（参见第17.3节）来实现这些目标，但依赖自定义的rmarkdown::render()调用来编译报告可能不太方便。

可以通过在文档的YAML前置元数据中提供knit字段来控制Knit按钮的行为。该字段接受一个函数，其主要参数为input（输入Rmd文档的路径），其他参数当前被忽略。你可以直接在knit字段中编写函数的源代码，或者将函数放在其他地方（例如，在R包中）并在knit字段中调用该函数。如果你经常需要自定义knit函数，我们建议将其放在一个包中，而不是在每个R Markdown文档中重复其源代码。

如果你将代码直接存储在YAML中，必须将整个函数用括号括起来。如果源代码有多行，则必须将所有行（第一行除外）缩进至少两个空格。例如，如果我们希望输出文件名包含渲染日期，可以使用以下YAML代码：

```
---
knit: (function(input, ...) {
  rmarkdown::render(
    input,
    output_file = paste0(
      xfun::sans_ext(inputFile), '-', Sys.Date(), '.html'
    ),
    envir = globalenv()
  )
})
---
```

例如，如果我们在2019-07-29编译example.Rmd，输出文件名将是example-2019-07-29.html。

虽然上述方法看起来足够简单直接，但直接在YAML中嵌入函数可能会使其难以维护，除非该函数仅用于单个R Markdown文档的一次性使用。通常，我们建议使用R包来维护此类函数，例如，你可以在包中创建一个knit_with_date()函数：

```
#' Custom Knit function for RStudio
#'
#' @export
knit_with_date <- function(input, ...) {
  rmarkdown::render(
    input,
    output_file = paste0(
      xfun::sans_ext(inputFile), '-', Sys.Date(),
      xfun::file_ext(inputFile)
    ),
    envir = globalenv()
  )
}
```

如果将上述代码添加到名为**myPackage**的包中，你将能够使用以下YAML设置引用你的自定义knit函数：

```
---
knit: myPackage::knit_with_date
---
```

你可以参考帮助页面？rmarkdown::render，以了解如何在RStudio的Knit按钮后自定义knit函数的更多想法。

## 17.6 通过 Google Drive 协作编辑 Rmd 文档

基于**googledrive**包（D’Agostino McGowan and Bryan, 2020），Emily Kothe在**rmdrive**包中提供了一些包装函数，该包目前仅在GitHub上提供：https://github.com/ekothe/rmdrive。撰写本文时，它仍缺乏丰富的文档，因此我建议你尝试Janosch Linkersdörfer的分支：https://github.com/januz/rmdrive（该分支基于Ben Marwick的分支——如果你还没有学习GIT，这些自由分叉和改进他人GIT仓库的示例可能会激励你）。

使用**rmdrive**的工作流程如下：

1. 我们假设项目有一位主要作者或贡献者，能够使用像GIT这样的版本控制工具。主要作者编写Rmd文档的初始版本，并通过upload_rmd()函数将其上传到Google Drive。
2. Google Drive中的Rmd文档与其他协作者共享，他们可以在Google文档中进行或建议更改。
3. 主要作者可以接受建议的更改，并通过render_rmd()在本地下载/预览Rmd文档。其他协作者如果修改了代码块并想查看新结果，也可以自行执行此操作。
4. 如果满意，主要作者可以将更改提交到GIT仓库。

在Google Drive中，协作编辑可以是同步的，也可以是异步的。多人可以同时编辑同一文档，也可以等待其他人先完成编辑。

该包中还有一个`update_rmd()`函数，允许你在本地编辑Rmd文档，并将本地Rmd文档上传到Google Drive。你可能永远不应该运行此函数，因为它将完全覆盖Google Drive中的文档。主要作者可能希望提前警告协作者注意这一点。理想情况下，所有协作者都应仅在Google Drive中编辑文档，而不是在本地编辑。不过，可以通过`render_rmd()`在本地预览编辑后的文档（请注意，`render_rmd()`在渲染前会自动下载文档）。

## 17.7 使用 workflowr 将 R Markdown 项目组织为研究网站

**workflowr**包（Blischak et al., 2020, 2019）可以帮助你使用项目模板和版本控制工具GIT组织（数据分析）项目。每次对项目进行更改时，你可以记录更改，**workflowr**可以构建与项目特定版本对应的网站。这意味着你将能够查看分析结果的完整历史记录。虽然该包使用GIT作为版本控制的后端，但你不需要真正熟悉GIT。该包提供在后台执行GIT操作的R函数，你只需调用这些R函数。此外，**workflowr**自动化了可重现代码的最佳实践。每次渲染R Markdown文档时，**workflowr**都会自动使用`set.seed()`设置种子，使用`sessionInfo()`记录会话信息，并扫描绝对文件路径等。有关入门和更多信息，请参阅包文档⁴。

**workflowr**的主要作者John Blischak还整理了一份与R项目工作流相关的R包和指南的非详尽列表，可以在此GitHub仓库中找到：https://github.com/jdblischak/r-project-workflows。

⁴https://jdblischak.github.io/workflowr/

## 17.8 基于 R Markdown 发送电子邮件




使用 **blastula** 包（Iannone 和 Cheng, 2020），您可以将 Rmd 文档渲染到电子邮件正文并发送电子邮件。要将 Rmd 文档渲染为电子邮件，该文档需要使用输出格式 blastula::blastula_email，

```
---
title: Weekly Report
output: blastula::blastula_email
---

Dear Boss,

Below is an analysis of the 'iris' data:

---
summary(iris)
plot(iris[, -5])
---

Please let me know if it is not boring enough.

Sincerely,
John
```

此 Rmd 文档应通过函数 blastula::render_email() 渲染，输出可以传递给 blastula::smtp_send()，它将发送电子邮件。请注意，smtp_send() 需要电子邮件服务器以及您的凭据。

如果您使用 RStudio Connect，可以在 https://solutions.rstudio.com/examples/blastula-overview/ 找到更多示例，包括自动化、条件化和参数化电子邮件。

# knitr 的代码块和包选项

**knitr** 包提供了大量代码块选项，用于自定义代码块的几乎所有组件，例如源代码、文本输出、图表和代码块的语言。它还提供了一些包级选项，用于自定义编织过程。本附录描述了 **knitr** 中可用的所有代码块选项和包选项。这些选项的默认值在列表项中用括号括起来。

## A.1 代码块选项

代码块选项写在代码块标题中。代码块标题的语法取决于文档格式，例如，对于 .Rnw 文档（R + LaTeX），代码块标题使用 `<<>>=` 编写，而对于 .Rmd 文档，代码块标题使用 `` ```{r} `` 编写。以下示例主要针对 R Markdown 文档，但在大多数情况下，代码块选项可以与任何文档格式一起使用。

代码块选项以 tag=value 的形式编写，如下所示：

```
```{r, my-chunk, echo=FALSE, fig.height=4, dev='jpeg'}
```
```

一个特殊的代码块选项是代码块标签（例如，上述示例中的 my-chunk）。只有代码块标签不需要标签（即，您只需提供值）。如果您偏好 tag=value 形式，也可以显式使用代码块选项 `label`，例如，

```
```{r, label='my-chunk'}
```
```

文档中每个代码块的代码块标签被假设是唯一的。这对于缓存和图表文件名尤其重要，因为这些文件名基于代码块标签。没有标签的代码块将被分配类似 unnamed-chunk-i 的标签，其中 i 是一个递增数字。

您可以使用 `knitr::opts_chunk$set()` 更改文档中代码块选项的默认值。例如，您可以将此内容放在文档的第一个代码块中：

```
```{r, setup, include=FALSE}
knitr::opts_chunk$set(
  comment = "", fig.width = 6, fig.height = 6
)
```
```

以下是关于代码块选项的更多提示：

- 1. 代码块标题必须写在一行上。您不能换行。

- 2. 尽量避免在代码块标签和路径中使用空格、句点（.）和下划线（_）。如果需要分隔符，建议使用连字符（-）代替。例如，setup-options 是一个好的标签，而 setup.options 和 chunk 1 是不好的；fig.path = 'figures/mcmc-' 是图表输出的好路径，而 fig.path = 'markov chain/monte carlo' 是不好的。

- 3. 所有选项值必须是有效的 R 表达式。您可以将它们视为传递给函数参数的值。

- 例如，接受字符值的选项必须加引号，例如，results = 'asis' 和 out.width = '\\\\textwidth'（请记住，反斜杠需要双反斜杠）。

- 理论上，代码块标签也应该加引号。但是，为了方便起见，如果您没有加引号，它会自动加引号（例如，`{r, 2a}` 将被解析为 `{r ,'2a'}`）。

- 只要是有效的 R 代码，您可以编写任意复杂的表达式。

以下是 knitr 中代码块选项的列表，记录格式为“选项：（默认值；值类型）”。

### A.1.1 代码求值

- eval: (TRUE; 逻辑值或数值) 是否求值代码块。它也可以是一个数值向量，用于选择要求值的 R 表达式，例如，eval = c(1, 3, 4)

将求值第一个、第三个和第四个表达式，而 eval = - (4:5) 将求值除第四个和第五个以外的所有表达式。

### A.1.2 文本输出

- echo: (TRUE; 逻辑值或数值) 是否在输出文档中显示源代码。除了 TRUE/FALSE（显示/隐藏源代码）之外，我们还可以使用数值向量来选择要在代码块中回显的 R 表达式，例如，echo = 2 : 3 表示仅回显第 2 个和第 3 个表达式，而 echo = -4 表示排除第 4 个表达式。

- results: ('markup'; 字符) 控制如何显示文本结果。请注意，此选项仅适用于普通文本输出（不包括警告、消息或错误）。可能的值如下：

- markup: 根据输出格式，使用适当的环境对文本输出进行标记。例如，对于 R Markdown，如果文本输出是字符串 "[1] 1 2 3"，knitr 产生的实际输出将是：

```
[1] 1 2 3
```

在这种情况下，results='markup' 表示将文本输出放在围栏代码块（''）中。

- asis: 原样写入文本输出，即将原始文本结果直接写入输出文档，不带任何标记。

```
```{r, results='asis'}
cat("I'm raw **Markdown** content.\n")
```
```

- hold: 保留代码块中的所有文本输出片段，并在代码块末尾一次性输出。

- hide（或 FALSE）: 隐藏文本输出。

- collapse: (FALSE; 逻辑值) 如果可能，是否将一个代码块中的所有源代码和输出块合并为一个块（默认情况下，它们写入单独的块）。此选项仅适用于 Markdown 文档。

- warning: (TRUE; 逻辑值) 是否在输出中保留警告（由 warning() 生成）。如果为 FALSE，所有警告将打印到控制台而不是输出文档。它也可以接受数值作为索引，以选择要包含在输出中的警告子集。请注意，这些值引用警告本身的索引（例如，3 表示“此代码块抛出的第三个警告”），而不是允许发出警告的表达式的索引。

- error: (TRUE; 逻辑值) 是否保留错误（来自 stop()）。默认情况下，即使出现错误，代码求值也不会停止！如果我们希望在出现错误时停止，需要将此选项设置为 FALSE。请注意，R Markdown 已将此默认值更改为 FALSE。当代码块选项 include = FALSE 时，knitr 会在出错时停止，因为在这种情况下很容易忽略潜在错误。

- message: (TRUE; 逻辑值) 是否保留由 message() 发出的消息（类似于 warning 选项）。

- include: (TRUE; 逻辑值) 是否将代码块输出包含在输出文档中。如果为 FALSE，则不会向输出文档写入任何内容，但代码仍会被求值，如果代码块中有任何图表，仍会生成图表文件，因此您可以稍后手动插入图表。

- strip.white: (TRUE; 逻辑值) 是否删除输出中源代码块开头或结尾的空行。

- class.output: (NULL; 字符) 要添加到文本输出块的类名向量。此选项仅适用于 R Markdown 中的 HTML 输出格式。例如，使用 class.output = c('foo', 'bar')，文本输出将放置在 <pre class="foo bar"> </pre> 中。

- class.message/class.warning/class.error: (NULL; 字符) 类似于 class.output，但应用于 R Markdown 输出中的消息、警告和错误。有关 class.source 的信息，请参见第 A.1.3 节，它同样适用于源代码块。

- attr.output/attr.message/attr.warning/attr.error: (NULL; 字符) 类似于上面的 class.* 选项，但用于为 Pandoc 指定任意围栏代码块属性；class.* 是 attr.* 的特殊应用，例如，class.source = 'numberlines' 等效于 attr.source = 'numberlines'，但 attr.source 可以接受任意属性值，例如，attr.source = c('.numberlines', 'startFrom="11"')。

- render: (knitr::knit_print; function (x, options, ...)) 用于打印代码块中可见值的函数。传递给此函数第一个参数（即 x）的值是代码块中每个表达式求值得到的值。当前代码块选项列表传递给参数 options。此函数预期返回一个字符串。有关更多信息，请查看关于自定义代码块的包 vignette。





rendering: vignette ('knit_print', package = 'knitr').

- split: (FALSE; 逻辑值) 是否将输出拆分为单独的文件，并通过 LaTeX 的 `\input{}` 或 HTML 的 `<iframe> </iframe>` 包含它们。此选项仅适用于 .Rnw、.Rtex 和 .Rhtml 文档。

### A.1.3 代码装饰

- tidy: (FALSE) 是否重新格式化 R 代码。其他可能的值如下：
  - TRUE (等效于 tidy =’formatR’): 调用函数 formatR::tidy_source() 来重新格式化代码。
  - ’styler’: 使用 styler::style_text() 来重新格式化代码。
  - 形式为 function (code, ...) {} 的自定义函数，用于返回重新格式化的代码。
  - 如果重新格式化失败，原始 R 代码将不会更改（并发出警告）。

- tidy.opts: (NULL; 列表) 传递由 tidy 选项确定的函数的选项列表，例如，对于 tidy =’formatR’，tidy.opts = list (blank = FALSE, width.cutoff = 60) 用于删除空行并尝试将代码行截断为 60 个字符。

- prompt: (FALSE; 逻辑值) 是否在 R 代码中添加提示字符。请参阅帮助页 ?base::options 上的 prompt 和 continue。请注意，添加提示可能会使读者难从输出中复制 R 代码，因此 prompt = FALSE 可能是更好的选择。当代码块选项 engine 不是 R 时，此选项可能无法正常工作(#1274¹)。

¹https://github.com/yihui/knitr/issues/1274

- comment: (’##’; 字符) 要添加到文本输出每行前面的前缀。默认情况下，文本输出被 ## 注释掉，因此如果读者想要从输出文档中复制并运行源代码，他们可以选择并复制代码块中的所有内容，因为文本输出被掩码在注释中（在运行复制的文本时将被忽略）。设置 comment = ” 可移除默认的 ##。

- highlight: (TRUE; 逻辑值) 是否对源代码进行语法高亮。

- class.source: (NULL; 字符) 输出文档中源代码块的类名。与输出的 class.* 选项类似，例如 class.output。

- attr.source: (NULL; 字符) 源代码块的属性。与输出的 attr.* 选项类似，例如 attr.output。

- size: ('normalsize'; 字符) .Rnw 文档中代码块输出的字体大小。有关可能的大小，请参阅此页面²。

²https://www.overleaf.com/learn/latex/Font_sizes,_families_and_styles

- background: ('#F7F7F7'; 字符) .Rnw 文档中代码块输出的背景颜色。

- indent: (字符) 要添加到代码块输出每行的字符串。通常由空白字符组成。假设此选项现成可用，knitr 在解析文档时会设置其值。例如，对于下面的代码块，Indent 是一个由两个空格组成的字符串：

```
::: {r}
rnorm(10)
:::
```

### A.1.4 缓存

- cache: (FALSE; 逻辑值) 是否缓存代码块。第二次评估代码块时，缓存的代码块将被跳过（除非已修改），但这些代码块中创建的对象将从先前保存的数据库（.rdb 和 .rdx 文件）中加载，这些文件在代码块第一次评估时或找不到缓存文件时（例如，您可能手动删除了它们）保存。请注意，文件名由代码块标签与 R 代码和代码块选项的 MD5 摘要组成，这意味着代码块中的任何更改都会生成不同的 MD5 摘要，从而使缓存失效。有关更多信息，请参阅此页面³。

³https://yihui.org/knitr/demo/cache/

- cache.path: ('cache/'; 字符) 用于生成缓存文件路径的前缀。对于 R Markdown，默认值基于输入文件名，例如，文件 INPUT.Rmd 中标签为 FOO 的代码块的缓存路径将采用 INPUT_cache/FOO/*.* 的形式。

- cache.vars: (NULL; 字符) 要保存在缓存数据库中的变量名称向量。默认情况下，当前代码块中创建的所有变量都会被识别并保存，但您可能希望手动指定要保存的变量，因为变量的自动检测可能不够可靠，或者您可能只想保存变量的一个子集。

- cache.globals: (NULL; 字符) 当前代码块中未创建的变量名称向量。此选项主要用于使 autodep = TRUE 工作得更精确——当 B 的任何全局变量是 A 的局部变量时，代码块 B 依赖于代码块 A。如果代码块中全局变量的自动检测失败，您可以通过此选项手动指定全局变量的名称（示例见 #1403⁴）。

⁴https://github.com/yihui/knitr/issues/1403

- cache.lazy: (TRUE; 逻辑值) 是否使用 lazyLoad() 或直接使用 load() 加载对象。对于非常大的对象，懒加载可能无法工作，因此 cache.lazy = FALSE 可能更可取（示例见 #572⁵）。

⁵https://github.com/yihui/knitr/issues/572

- cache.comments: (NULL; 逻辑值) 如果为 FALSE，更改 R 代码块中的注释将不会使缓存数据库失效。

- cache.rebuild: (FALSE; 逻辑值) 如果为 TRUE，即使缓存不需要失效，也会重新评估代码块。当您希望有条件地使缓存失效时，这很有用，例如，cache.rebuild = ! file.exists("some-file") 可以在某个文件不存在时重建代码块（示例见 #238⁶）。

⁶https://github.com/yihui/knitr/issues/238

- dependson: (NULL; 字符或数值) 指定此代码块依赖于哪些其他代码块的代码块标签字符向量。此选项仅适用于缓存的代码块——有时缓存代码块中的对象可能依赖于其他缓存代码块，因此当其他代码块更改时，此代码块必须相应更新。

  - 如果 dependson 是数值向量，则表示代码块标签的索引，例如，dependson = 1 表示此代码块依赖于文档中的第一个代码块，而 dependson = c(-1, -2) 表示它依赖于前两个代码块（负索引表示此代码块之前的代码块数量，且请注意它们始终相对于当前代码块）。

  - 请注意，此选项在通过 opts_chunk$set() 设置为全局代码块选项时不适用；必须作为局部代码块选项设置。

- autodep: (FALSE; 逻辑值) 是否通过检测代码中的全局变量自动分析代码块之间的依赖关系（可能不可靠），因此无需显式设置 dependson。

### A.1.5 图表

- fig.path: ('figure/'; 字符) 用于生成图表文件路径的前缀。fig.path 和代码块标签将被连接以生成完整路径。它可以包含类似 figure/prefix- 的目录；如果目录不存在，将创建它。

- fig.keep: ('high'; 字符) 代码块中图表的保留方式。可能的值如下：
  - high: 仅保留高级别图表（将低级别更改合并到高级别图表中）。
  - none: 丢弃所有图表。
  - all: 保留所有图表（低级别图表更改可能会生成新图表）。
  - first: 仅保留第一个图表。
  - last: 仅保留最后一个图表。
  - 如果设置为数值向量，则值为要保留的（低级别）图表的索引。

低级别绘图命令包括 lines() 和 points() 等。为了更好地理解 fig.keep，请考虑以下代码块：

```r
... {r, test-plot}
plot(1) # high-level plot
abline(0, 1) # low-level change
plot(rnorm(10)) # high-level plot
# many low-level changes in a loop (a single R expression)
for(i in 1:10) f
abline(v = i, lty = 2)
}...
```

通常这会在输出中生成 2 个图表（因为 fig.keep = 'high'）。对于 fig.keep = 'none'，不会保存任何图表。对于 fig.keep = 'all'，将保存 4 个图表。对于 fig.keep = 'first'，将保存 plot(1) 生成的图表。对于 fig.keep = 'last'，将保存带有垂直线的最后一个图表。

- fig.show: ('asis'; 字符) 如何显示/安排图表。可能的值如下：
  - asis: 在生成图表的位置显示图表（就像在 R 终端中运行代码一样）。
  - hold: 保留所有图表并在代码块末尾输出它们。
  - animate: 如果代码块中有多个图表，则将所有图表连接成动画。
  - hide: 生成图表文件，但在输出文档中隐藏它们。

- dev: ('pdf' 用于 LaTeX 输出，'png' 用于 HTML/Markdown；字符) 用于生成图表文件的图形设备。支持 base R 中的所有图形设备以及 Cairo、cairoDevice、svgLite、ragg 和 tikzDevice 中的设备，例如 pdf、png、svg 等。



jpeg, tiff, cairo_pdf, CairoJPEG, CairoPNG, cairo_pdf, cairo_png, svglite, ragg_png, tikz，等等。有关完整列表，请参见 names(knitr:::auto_exts)。除这些设备外，您还可以提供一个字符串，作为形式为 function(filename, width, height) 的函数的名称。图像大小的单位始终为英寸（即使是位图设备，其中 DPI 用于在像素和英寸之间转换）。

块选项 dev、fig.ext、fig.width、fig.height 和 dpi 可以是向量（较短的会被循环使用），例如，dev = c('pdf', 'png') 会为同一图表创建一个 PDF 文件和一个 PNG 文件。

- dev.args: (NULL; list) 传递给设备的更多参数，例如，对于 dev = 'png'，dev.args = list(bg = 'yellow', pointsize = 10)。此选项取决于特定设备（请参阅设备文档）。当 dev 包含多个设备时，dev.args 可以是参数列表的列表，每个参数列表都会传递给各个设备，例如，dev = c('pdf','tiff')，dev.args = list(pdf = list(colormodel = 'cmyk', useDingbats = TRUE), tiff = list(compression = 'lzw'))。

- fig.ext: (NULL; character) 图形输出的文件扩展名。如果为 NULL，将从图形设备派生；详情请参见 knitr:::auto_exts。

- dpi: (72; numeric) 位图设备的 DPI（每英寸点数）（dpi * 英寸 = 像素）。

- fig.width, fig.height: (均为 7; numeric) 图表的宽度和高度（英寸），用于图形设备。

- fig.asp: (NULL; numeric) 图表的宽高比，即高度/宽度的比率。当指定 fig.asp 时，图表的高度（块选项 fig.height）将从 fig.width * fig.asp 计算得出。

- fig.dim: (NULL; numeric) 长度为 2 的数值向量，用于提供 fig.width 和 fig.height，例如，fig.dim = c(5, 7) 是 fig.width = 5, fig.height = 7 的简写。如果同时提供了 fig.asp 和 fig.dim，则 fig.asp 将被忽略（并发出警告）。

- out.width, out.height: (NULL; character) 输出文档中图表的宽度和高度，可以与其实际的 fig.width 和 fig.height 不同，即，图表可以在输出文档中缩放。根据输出格式，这两个选项可以采用特殊值。例如，对于 LaTeX 输出，它们可以是 .8 \\linewidth、3in 或 8cm；对于 HTML，它们可以是 300px。对于 .Rnw 文档，out.width 的默认值将更改为 \\maxwidth，该值在此页面上定义。它也可以是百分比，例如，当输出格式为 LaTeX 时，'40%' 将被翻译为 0.4\\linewidth。

- out.extra: (NULL; character) 图形的额外选项。它可以是任意字符串，插入到 LaTeX 输出的 \include graphics[] 中（例如，out.extra = 'angle=90' 将图形旋转 90 度），或插入到 HTML 输出中（例如，out.extra = 'style="border:5px solid orange;"'）。

- fig.retina: (1; numeric) 此选项仅适用于 HTML 输出。对于 Retina 显示屏，将此选项设置为比率（通常为 2）会在内部将块选项 dpi 更改为 dpi * fig.retina，并将 out.width 更改为 fig.width * dpi / fig.retina。例如，当 fig.retina = 2 时，图像的物理尺寸加倍，而显示尺寸减半。

- resize.width, resize.height: (NULL; character) LaTeX 输出中 \resizebox{} 使用的宽度和高度。除非您想调整 TikZ 图形的大小，否则不需要这两个选项，因为没有自然的方法来做到这一点。但是，根据 tikzDevice 作者的说法，TikZ 图形不打算调整大小，以保持与 LaTeX 中其他文本的样式一致。如果其中一个为 NULL，则将使用另一个（如果您不理解这一点，请阅读图形文档）。

7 https://yihui.org/knitr/demo/framed/
8 http://en.wikipedia.org/wiki/Retina_Display

- fig.align: ('default'; character) 输出文档中图形的对齐方式。可能的值为 default、left、right 和 center。默认值是不进行任何对齐调整。

- fig.link: (NULL; character) 要添加到图形上的链接。

- fig.env: ('figure'; character) 图形的 LaTeX 环境，例如，您可以设置 fig.env = 'marginfigure' 以获得 \begin{marginfigure}。此选项要求指定 fig.cap。

- fig.cap: (NULL; character) 图形标题。

- fig.scap: (NULL; character) 简短标题。此选项仅对 LaTeX 输出有意义。简短标题将插入到 \caption[] 中，并通常显示在 PDF 文档的“图形列表”中。

- fig.lp: ('fig: '; character) 要插入到 \label{} 中的图形标签的前缀。实际标签是通过连接此前缀和块标签生成的，例如，```{r, foo-plot} 的图形标签默认情况下将是 fig: foo-plot。

- fig.pos: ("; character) 用于 \begin{figure}] 中的图形位置安排的字符串。

- fig.subcap: (NULL) 子图形的标题。当块中有多个图表，且 fig.subcap 和 fig.cap 均不为 NULL 时，\subfloat{} 将用于各个图表（您需要在前言中添加 \usepackage{subfig}）。有关示例，请参见 067-graphics-options.Rnw⁹。

- fig.ncol: (NULL; integer) 子图形的列数；有关示例，请参见此问题¹⁰（请注意，fig.ncol 和 fig.sep 仅适用于 LaTeX 输出）。

- fig.sep: (NULL; character) 要插入到子图形之间的分隔符字符向量。当指定 fig.ncol 时，fig.sep 默认为一个字符向量，其中每个第 N 个元素为 \newline（其中 N 为列数），例如，fig.ncol = 2 表示 fig.sep = c("", "", '\\newline', "", "", '\\newline', "", ...)。

⁹ https://github.com/yihui/knitr-examples/blob/master/067-graphics-options.Rnw
¹⁰ https://github.com/yihui/knitr/issues/1327#issuecomment-346242532

- fig.process: (NULL; function) 用于后处理图形文件的函数。它应接受图形文件的路径，并返回要插入到输出中的图形的（新）路径。如果函数包含 options 参数，则块选项列表将传递给此参数。

- fig.showtext: (NULL; logical) 如果为 TRUE，则在绘制图表之前调用 showtext::showtext_begin()。详情请参见 showtext¹¹ 包的文档。

- external: (TRUE; logical) 是否外部化 tikz 图形（预编译 tikz 图形为 PDF）。它仅用于 tikzDevice 包中的 tikz() 设备（即，当 dev='tikz' 时），并且可以节省 LaTeX 编译时间。

- sanitize: (FALSE; character) 是否对 tikz 图形进行净化（转义特殊 LaTeX 字符）。请参阅 tikzDevice 包的文档。

有两个隐藏选项并非设计用于用户设置：fig.cur（当有多个图形时的当前图形编号或索引），以及 fig.num（块中图形的总数）。这两个选项的目的是帮助 knitr 处理多个图形以及动画的文件名。在某些情况下，我们可以利用它们使用手动保存的图表文件将动画写入输出中（有关示例，请参见图形手册¹²）。

¹¹ http://cran.rstudio.com/package=showtext
¹² https://github.com/yihui/knitr/releases/download/doc/knitr-graphics.pdf

### A.1.6 动画

- interval: (1; numeric) 动画帧之间的时间间隔（秒数）。

- animation.hook: (knitr::hook_ffmpeg_html; function 或字符) 用于在 HTML 输出中创建动画的钩子函数；默认钩子使用 FFmpeg 将图像转换为 WebM 视频。
  - 另一个钩子函数是基于 gifski¹³ 包的 knitr::hook_gifski，用于创建 GIF 动画。
  - 此选项还可以采用字符串 'ffmpeg' 或 'gifski' 作为相应钩子函数的简写，例如，animation.hook = 'gifski' 表示 animation.hook = knitr::hook_gifski

¹³ https://cran.r-project.org/package=gifski

- aniopts: ('controls, loop'; character) 动画的额外选项；请参阅 LaTeX animate¹⁴ 包的文档。
- ffmpeg.bitrate: (1M; character) 传递给 FFmpeg 的 -b:v 参数，以控制 WebM 视频的质量。
- ffmpeg.format: (webm; character) FFmpeg 的视频格式，即视频的文件名扩展名。

### A.1.7 代码块

- code: (NULL; character) 如果提供，它将覆盖当前块中的代码。这允许我们以编程方式将代码插入当前块。例如，code = readLines('test.R') 将使用文件 test.R 的内容作为当前块的代码。
- ref.label: (NULL; character) 当前块的代码继承自其上的块标签的字符向量（有关块引用的示例，请参见¹⁵）。

### A.1.8 子文档

- child: (NULL; character) 要编译并输入到主文档中的子文档路径的字符向量。

### A.1.9 语言引擎

- engine: ('R'; character) 代码块的语言名称。可能的值可以在 names(knitr::knit_engines$get()) 中找到，例如 python、sql、julia、bash 和 c 等等。对象 knitr::knit_engines 可用于为其他语言设置引擎。





- engine.path: (NULL; character) 引擎可执行文件的路径。此选项使您可以在系统中使用替代可执行文件，例如，默认的 python 可能位于 /usr/bin/python，您可以设置 engine.path = '~/anaconda/bin/python' 以使用不同版本的 Python。

14http://ctan.org/pkg/animate

15https://yihui.org/knitr/demo/reference/

engine.path 也可以是路径列表，这使得可以为不同的引擎设置不同的引擎路径，例如，

```
knitr::opts_chunk$set(engine.path = list(
  python = '~/anaconda/bin/python',
  ruby = '/usr/local/bin/ruby'
))
```

列表的名称对应引擎的名称。

### A.1.10 选项模板

- opts.label: (NULL; character) 在 knitr::opts_template 中设置的选项的标签（参见 ?knitr::opts_template）。此选项可以为一组常用的代码块选项节省一些输入工作。

### A.1.11 提取源代码

- purl: (TRUE; logical) 运行 knitr::purl() 从源文档中提取源代码时，是否包含或排除某个代码块。

### A.1.12 其他代码块选项

- R.options: (NULL; list) 代码块的本地 R 选项。这些选项在代码块之前通过 options() 临时设置，并在代码块之后恢复。

## A.2 包选项

包选项可以使用对象 knitr::opts_knit^16 进行更改（不要与 knitr::opts_chunk 混淆）。例如：

```
knitr::opts_knit$set(progress = TRUE, verbose = TRUE)
```

有关使用 R 基础函数 options() 设置包选项的替代方法，请参见 ?knitr::opts_knit。

16https://yihui.org/knitr/objects/

可用的包选项如下：

- aliases: (NULL; character) 用于指定代码块选项别名的命名字符向量，例如，c(h = 'fig.height', w = 'fig.width') 告诉 knitr 代码块选项 h 实际上表示 fig.height，而 w 是 fig.width 的别名。此选项可用于为长选项名称节省一些输入工作。
- base.dir: (NULL; character) 生成图表所在的绝对目录。
- base.url: (NULL; character) HTML 页面中图像的基础 URL。
- concordance: (FALSE; logical) 是否编写一致性文件以将输出行号映射到输入行号。这使得可以从输出导航到输入，尤其是在发生 TeX 错误时非常有用。此功能仅适用于 .Rnw 文档，并在 RStudio 中实现。
- eval.after: ('fig.cap'; character) 选项名称的字符向量。这些选项将在代码块求值后求值，而所有其他选项将在代码块之前求值。例如，对于 fig.cap = paste('p-value is ', t.test(x)$p.value)，如果 eval.after = 'fig.cap'，它将根据 x 的值在代码块之后求值。
- global, par: (FALSE; logical) 如果为 TRUE，则前一个代码块的 par() 设置将被保留并应用于下一个代码块（当然，这仅适用于基础 R 图形）。默认情况下，knitr 打开一个新的图形设备来记录图表并在求值代码后关闭它，因此 par() 设置将被丢弃。
- header: (NULL; character) 在文档开始之前插入到输出文档中的文本（例如，在 LaTeX 中 \documentclass{article} 之后，或在 HTML 中 <head> 之后）。这对于在 LaTeX 前言或 HTML 标头中定义命令和样式很有用。文档的开头是使用 knitr::knit_patterns$get('document.begin') 中定义的模式查找的。此选项仅适用于 .Rnw 和 .Rhtml 文档。
- latex.options.color, latex.options.graphicx (NULL): 分别适用于 LaTeX 包 color 和 graphicx 的选项。这些选项仅适用于 .Rnw 文档。

- out.format: (NULL; character) 可能的值为 latex、sweave、html、markdown 和 jekyll。它将根据输入文件自动确定，并且此选项将影响要设置的钩子集（例如，请参见 ?knitr::render_latex）。请注意，此选项必须在 knitr::knit() 运行之前设置（如果在文档内部设置，则无效）。

- progress: (TRUE; logical) 运行 knitr::knit() 时是否显示进度条。

- root.dir: (NULL; character) 求值代码块时的根目录。如果为 NULL，将使用输入文档的目录。

- self.contained: (TRUE; logical) 输出文档是否应为自包含（TeX 样式写入 .tex 文档，CSS 样式写入 .html 文档）。此选项仅适用于 .Rnw 和 .Rhtml 文档。

- unnamed.chunk.label: (unnamed-chunk; character) 未命名代码块的标签前缀。

- upload.fun: (identity; function) 一个函数，它接受文件路径，处理文件，并在输出格式为 HTML 或 Markdown 时返回字符串。通常，它是上传图像并返回图像链接的函数，例如，knitr::opts_knit$set(upload.fun = knitr::imgur_upload) 可以将文件上传到 http://imgur.com（参见 ?knitr::imgur_upload）。

- verbose: (FALSE; logical) 是否显示详细信息（例如，每个代码块中的 R 代码和消息日志），或仅显示代码块标签和选项。

# 参考文献

- Adler, D. and Murdoch, D. (2020). rgl: 使用 OpenGL 进行 3D 可视化。R 包版本 0.100.54。
- Allaire, J. (2019). rsconnect: R Markdown 文档和 Shiny 应用程序的部署接口。R 包版本 0.8.16。
- Allaire, J., Iannone, R., and Xie, Y. (2020a). distill: 用于科学和技术写作的 R Markdown 格式。R 包版本 0.8。
- Allaire, J., Xie, Y., McPherson, J., Luraschi, J., Ushey, K., Atkins, A., Wickham, H., Cheng, J., Chang, W., and Iannone, R. (2020b). rmarkdown: 面向 R 的动态文档。R 包版本 2.3.2。
- Allaire, J., Xie, Y., R Foundation, Wickham, H., Journal of Statistical Software, Vaidyanathan, R., Association for Computing Machinery, Boettiger, C., Elsevier, Broman, K., Mueller, K., Quast, B., Pruim, R., Marwick, B., Wickham, C., Keyes, O., Yu, M., Emaasit, D., Onkelinx, T., Gasparini, A., Desautels, M.-A., Leutnant, D., MDPI, Taylor and Francis, Ögren, O., Hance, D., Nüst, D., Uvesten, P., Campitelli, E., Muschelli, J., Kamvar, Z. N., Ross, N., Cannoodt, R., Luguern, D., and Kaplan, D. M. (2020c). rticles: 面向 R Markdown 的文章格式。R 包版本 0.14。
- Attali, D. (2016). ezknitr: 使用 knitr 时避免典型的工作目录问题。R 包版本 0.6。
- Barnier, J. (2020). rmdformats: 面向 rmarkdown 文档的 HTML 输出格式和模板。R 包版本 0.3.7。
- Barrett, M. (2020). ggdag: 分析和创建优雅的有向无环图。R 包版本 0.2.2。
- Blischak, J., Carbonetto, P., and Stephens, M. (2020). workflowr: 可重复和协作数据科学框架。R 包版本 1.6.2。
- Blischak, J.D., Carbonetto, P., and Stephens, M. (2019). 以 workflowr 方式创建和共享可重复的研究代码 [版本 1; 同行评审: 3 人通过]。F1000 Research, 8(1749)。
- Bodwin, K. and Glanz, H. (2020). flair: 高亮、注释和格式化您的 R 源代码。https://github.com/kbodwin/flair, https://kbodwin.github.io/flair/index.html。
- Boettiger, C. (2019). knitcitations: 面向 Knitr Markdown 文件的引用。R 包版本 1.0.10。
- Chang, W. (2019). webshot: 网页截图。R 包版本 0.5.2。
- Cheng, J., Mastny, T., Iannone, R., Schloerke, B., and Sievert, C. (2020). sass: 优秀的样式表语法 (Sass)。R 包版本 0.2.0。
- D'Agostino McGowan, L. and Bryan, J. (2020). googledrive: Google Drive 接口。R 包版本 1.0.1。
- Dahl, D. B., Scott, D., Roosen, C., Magnusson, A., and Swinton, J. (2019). xtable: 将表格导出到 LaTeX 或 HTML。R 包版本 1.8-4。
- Daróczi, G. and Tsegelskyi, R. (2018). pander: R Pandoc 写入器。R 包版本 0.6.3。
- El Hattab, H. and Allaire, J. (2017). revealjs: 面向 reveal.js 演示文稿的 R Markdown 格式。R 包版本 0.9。
- Garbett, S. (2020). tangram: 表格语法。R 包版本 0.7.1。
- Garmonsway, D. (2020). govedown: 面向 R Markdown 的 GOV.UK 样式模板。R 包版本 0.9.1。
- Gohel, D. (2020a). flextable: 表格报告函数。R 包版本 0.5.10。
- Gohel, D. (2020b). officer: Microsoft Word 和 PowerPoint 文档操作。R 包版本 0.3.12。
- Gohel, D. and Ross, N. (2020). officedown: 面向 Word 和 PowerPoint 的增强型 R Markdown 格式。R 包版本 0.1.0。
- Hlavac, M. (2018). stargazer: 格式良好的回归和汇总统计表格。R 包版本 5.2.2。
- Hugh-Jones, D. (2020). huxtable: 轻松为 LaTeX、HTML 和其他格式创建和设置表格样式。R 包版本 5.0.0。




- Iannone, R. (2020). DiagrammeR：图/网络可视化。R 包版本 1.0.6.1。

- Iannone, R.、Allaire, J. 和 Borges, B. (2020a). flexdashboard：用于灵活仪表板的 R Markdown 格式。R 包版本 0.5.2。

- Iannone, R. 和 Cheng, J. (2020). blastula：轻松发送 HTML 电子邮件。R 包版本 0.3.2。

- Iannone, R.、Cheng, J. 和 Schloerke, B. (2020b). gt：轻松创建可直接展示的表格。R 包版本 0.2.1。

- Lawrence, M. (2019). cairoDevice：可嵌入的 Cairo 图形设备驱动程序。R 包版本 2.28。

- Lin, G. (2020). reactable：基于 React Table 的交互式数据表。R 包版本 0.2.0。

- Luraschi, J. 和 Allaire, J. (2018). r2d3：D3 可视化接口。R 包版本 0.2.3。

- Luraschi, J.、deVries, A. 和 Kallin, D. (2020). nomnoml：SassyUML 图表。R 包版本 0.2.0。

- Mattoni Maturana, F. (2020). downloadthis：在 rmarkdown 中实现下载按钮。R 包版本 0.2.0。

- Moon, K.-W. (2018). xtable：LaTeX 和 HTML 格式中的斑马纹表格。R 包版本 0.2-0。

- Murdoch, D. (2020). tables：公式驱动的表格生成。R 包版本 0.9.3。

- Müller, K. (2017). here：查找文件的更简单方法。R 包版本 0.1。

- Müller, K. 和 Walther, L. (2020). styler：R 代码的非侵入式美化打印。R 包版本 1.3.2。

- Nutter, B. (2020). pixiedust：精细到令人难以置信的魔法般精美的表格。R 包版本 0.9.0。

- Oller Moreno, S. (2020). condformat：数据框中的条件格式。R 包版本 0.9.0。

- Ooms, J. (2018). gifski：最高质量的 GIF 编码器。R 包版本 0.8.6。

- Ooms, J. (2020). magick：R 中的高级图形和图像处理。R 包版本 2.4.0。

- Ooms, J. 和 Hester, J. (2019). spelling：R 中的拼写检查工具。R 包版本 2.1。

- Owen, J. (2018). rhandsontable：Handsontable.js 库的接口。R 包版本 0.3.7。

- Pedersen, T. L. 和 Robinson, D. (2020). gganimate：动画图形语法。R 包版本 1.0.6。

- R Core Team (2020). R：统计计算语言与环境。R 统计计算基金会，奥地利维也纳。

- Ren, K. 和 Russell, K. (2016). formattable：创建可格式化的数据结构。R 包版本 0.2.0.1。

- Robinson, D.、Hayes, A. 和 Couch, S. (2020). broom：将统计对象转换为整洁的 Tibbles。R 包版本 0.7.0。

- Schloerke, B.、Allaire, J. 和 Borges, B. (2020). learnr：R 的交互式教程。R 包版本 0.10.1。

- Sharpsteen, C. 和 Bracken, C. (2020). tikzDevice：LaTeX 格式的 R 图形输出。R 包版本 0.12.3.1。

- Sjoberg, D.D.、Hannum, M.、Whiting, K. 和 Zabor, E.C. (2020). gtsummary：可直接展示的数据摘要和分析结果表格。R 包版本 1.3.2。

- Soetaert, K. (2017). diagram：用于可视化简单图（网络）和绘制流程图的函数。R 包版本 1.6.4。

- Stephens, J.、Simonov, K.、Xie, Y.、Dong, Z.、Wickham, H.、Horner, J.、Reikoch, Beasley, W.、O'Connor, B. 和 Warnes, G. R. (2020). yaml：将 R 数据转换为 YAML 及其逆转换的方法。R 包版本 2.2.1。

- Textor, J. 和 van der Zander, B. (2016). dagitty：结构因果模型的图形分析。R 包版本 0.2-2。

- Urbanek, S. 和 Horner, J. (2020). Cairo：使用 Cairo 图形库创建高质量位图（PNG、JPEG、TIFF）、矢量（PDF、SVG、PostScript）和显示（X11 和 Win32）输出的 R 图形设备。R 包版本 1.5-12.2。

- Ushey, K.、Allaire, J. 和 Tang, Y. (2020). reticulate：Python 接口。R 包版本 1.16。

- Wickham, H. 和 Bryan, J. (2020). usethis：自动化包和项目设置。R 包版本 1.6.1。

- Wickham, H.、Chang, W.、Henry, L.、Pedersen, T. L.、Takahashi, K.、Wilke, C.、Woo, K.、Yutani, H. 和 Dunnington, D. (2020a). ggplot2：使用图形语法创建优雅的数据可视化。R 包版本 3.3.2。

- Wickham, H.、Danenberg, P.、Csárdi, G. 和 Eugster, M. (2020b). roxygen2：R 的内联文档。R 包版本 7.1.1。

- Wickham, H. 和 Grolemund, G. (2016). 用 R 进行数据科学。O'Reilly Media, Inc.

- Wickham, H.、Henry, L.、Pedersen, T. L.、Luciani, T. J.、Decorde, M. 和 Lise, V. (2020c). svglite：SVG 图形设备。R 包版本 1.2.3.2。

- Wickham, H. 和 Hesselberth, J. (2020). pkgdown：为包创建静态 HTML 文档。R 包版本 1.5.1。

- Xie, Y. (2015). 使用 R 和 knitr 的动态文档。Chapman and Hall/CRC，佛罗里达州博卡拉顿，第 2 版。ISBN 978-1498716963。

- Xie, Y. (2016). bookdown：使用 R Markdown 编写书籍和技术文档。Chapman and Hall/CRC，佛罗里达州博卡拉顿。ISBN 978-1138700109。

- Xie, Y. (2017). print：根据 knitr 输出格式自动将 R 对象打印到适当格式。R 包版本 0.1。

- Xie, Y. (2019a). formatR：自动格式化 R 代码。R 包版本 1.7。

- Xie, Y. (2019b). tinytex：基于 TeX Live 的轻量级、跨平台且易于维护的 LaTeX 发行版。TU/boat，(1):30–32。

- Xie, Y. (2020a). animation：统计学动画画廊及创建动画的实用工具。R 包版本 2.6.1。

- Xie, Y. (2020b). blogdown：使用 R Markdown 创建博客和网站。R 包版本 0.20。

- Xie, Y. (2020c). bookdown：使用 R Markdown 编写书籍和技术文档。R 包版本 0.20.2。

- Xie, Y. (2020d). knitr：R 中用于动态报告生成的通用包。R 包版本 1.29.4。

- Xie, Y. (2020e). tinytex：用于安装和维护 TeX Live 以及编译 LaTeX 文档的辅助函数。R 包版本 0.25。

- Xie, Y. (2020f). xaringan：演示忍者。R 包版本 0.16.1。

- Xie, Y. (2020g). xfun：Yihui Xie 的杂项函数。R 包版本 0.16.1。

- Xie, Y.、Allaire, J. 和 Grolemund, G. (2018). R Markdown：权威指南。Chapman and Hall/CRC，佛罗里达州博卡拉顿。ISBN 9781138359338。

- Xie, Y.、Cheng, J. 和 Tan, X. (2020a). DT：JavaScript 库 DataTables 的包装器。R 包版本 0.14。

- Xie, Y.、Hill, A. P. 和 Thomas, A. (2017). blogdown：使用 R Markdown 创建网站。Chapman and Hall/CRC，佛罗里达州博卡拉顿。ISBN 978-0815363729。

- Xie, Y.、Lesur, R. 和 Thorne, B. (2020b). pagedown：使用 CSS 为打印分页 R Markdown 的 HTML 输出。R 包版本 0.10。

- Zhu, H. (2019). kableExtra：使用 kable 和管道语法构建复杂表格。R 包版本 1.1.0。

# 索引

- 动画，48

- Asymptote，266

- Beamer：80

- 参考文献，31

- blogdown，9

- quote_poem()，45

- 书籍，286

- bookdown

- html_document2()，43

- Bootstrap，99

- 缓存，178–180, 237, 245

- 清理，249

- 失效，248

- 子文档，274

- 分块钩子，221

- 裁剪图表，223

- 优化 PNG，225

- WebGL 图表，229

- 分块选项，175

- animation.hook，48

- attr.error，191

- attr.message，191

- attr.output，70, 191

- attr.source，70, 191

- attr.warning，191

- 缓存，178, 179, 238

- cache.extra，178

- cache.lazy，181

- cache.path，179, 246

- 子，274

- 分块钩子，参见分块钩子

- class.error，190

- class.message，190

- class.output，99, 190

- class.source，99, 190

- class.warning，190

- 代码，272

- 折叠，184

- 注释，189

- 裁剪，223

- dev，177, 194

- 回显，53, 98, 183

- engine.opts，260, 261

- engine.path，265

- 错误，177, 190

- 评估，54, 255

- fig.align，68

- fig.cap，88, 197

- fig.dim，66

- fig.height，66

- fig.keep，183, 197

- fig.ncol，88

- fig.pos，86

- fig.process，192, 196

- fig.show，49, 138, 240

- fig.subcap，88

- fig.width，66

- 包含，135, 183, 271

- 间隔，49

- 选项钩子，200

- 选项模板，242

- optping，225

- opts.label，242

- out.height，67

- out.lines，216

- out.width，67, 88, 138

- 提示符，190

- ref.label，54, 235

- 结果，47, 160, 186, 243, 255, 275

- 全局设置，175

- 整理，184

- tidy.opts，184, 185

- 变量值，175

- 带 if-else 逻辑，176

- 引用，32

- 类

- bg-danger，99

- bg-info，99

- bg-primary，99

- bg-success，99

- bg-warning，99

- Bootstrap 类，99

- 自定义类，99

- 未列出，53

- 未编号，53

- 代码块，8, 12, 19, 233

- «，233

- 嵌入，233

- 标签，38

- 重用，233

- 注释，53

- CriticMarkup，129

- 交叉引用，38, 245

- CSS，72, 97, 142, 190, 262

- Sass，268

- 斑马纹表格，166

- CSS 属性

- background-image，145

- 颜色，60

- 显示，72





- 最大高度, 102
- 垂直溢出, 102
- 文本对齐, 98
- 空白处理, 65
- D3, 260
- Div, 72, 140
- LaTeX 兼容性, 140
- 电子邮件, 301
- figure
  - 替代文本, 120
  - 创建图表, 49
  - D3, 260
  - 设备, 194
  - 网站图标, 114
  - 全局, 240
  - 图形设备, 177
  - HTML 标签, 217
  - 中间图表, 197
  - 保留文件, 277
  - 优化 PNG, 225
  - 位置, 84
  - 后处理, 192
  - 大小, 66
  - 子图, 87
  - 标题页, 81
  - WebGL, 229
- 字体颜色, 60
- HTML
  - 无障碍, 119
  - figure 标签, 217
  - iframe, 137
  - Rhtml, 121
  - 小部件, 136
- HTML 托管, 117
- kableExtra
  - add_header_above(), 169
  - cell_spec(), 169
  - collapse_rows(), 169
  - column_spec(), 168
  - kable_styling(), 168
  - landscape(), 171
  - pack_rows(), 169
  - row_spec(), 168
- knitr, 8, 11, 233
  - all_labels(), 54
  - combine_words(), 44
  - engine_output(), 256
  - escape_html(), 158
  - escape_latex(), 158
  - fig_chunk(), 240
  - global.device, 240
  - hook_optpng(), 225
  - hook_pdfcrop(), 223
  - include_app(), 137
  - include_graphics(), 67, 68
  - include_url(), 137
  - inline_expr(), 68
  - is_html_output(), 60, 133
  - is_latex_output(), 60, 133
  - kable(), 149
  - kables(), 159
  - knit2pdf(), 95
  - knit_child(), 243, 275
  - knit_engines, 254
  - knit_exit(), 239
  - knit_expand(), 243
  - knit_global(), 271
  - knit_hooks, 206, 216, 221, 223
  - knit_print(), 198
  - knitr.duplicate_label, 244
  - load_cache(), 237
  - opts_knit, 240, 278
  - opts_template, 242
  - pandoc_toc(), 139
  - purl(), 24
  - read_chunk(), 273
  - root_dir, 278
  - spin(), 20
  - v_spaces(), 211
  - write_bib(), 35
- 语言引擎
  - asis, 258
  - asy, 266
  - bash, 259
  - cat, 261
  - css, 98, 262
  - custom, 254
  - D3, 260
  - python, 257
  - SAS, 265
  - sass, 268
  - scss, 268
  - sh, 259
  - stata, 265
  - zsh, 259
- LaTeX, 1, 3, 77
  - 片段, 90
  - MiKTeX, 3, 5
  - 包, 4
  - 原始代码, 93
  - Rnw, 95
  - TinyTeX, 3
  - tinytex, 3
- LaTeX 宏包
  - awesomebox, 147
  - booktabs, 163
  - fancyhdr, 90
  - flater, 86
  - float, 85
  - framed, 142
  - listings, 65
  - subfig, 87
  - tcolorbox, 143
  - titling, 81
  - xcolor, 60
- 换行符, 27, 45, 63
- Lua 过滤器, 28, 55, 61
- 选项钩子, 200
- 输出钩子
- 图表, 219
- 输出钩子, 205
- 输出选项
  - base_format, 44
  - code_download, 108
  - code_fold, 102
  - css, 97
  - extra_dependencies, 83, 87
  - highlight, 70
  - includes, 65, 78, 112, 114
  - keep_md, 277
  - latex_engine, 89
  - number_sections, 30
  - pandoc_args, 58
  - reference_docx, 126
  - self_contained, 277
  - template, 92, 111
- Pandoc, 1, 8, 92
- Div, 参见 Div 72
- Lua 过滤器, 参见 Lua 过滤器
- 参数, 29, 294
- pdflatex, 79
- PhantomJS, 136
- Python, 257
- R 包
  - animate, 49
  - animation, 49
  - blastula, 29, 301
  - blogdown, 288
  - bookdown, 286
  - DiagrammerR, 49
  - distill, 42
  - downloadthis, 110
  - equatiomatic, 47
  - ezknitr, 281
  - flair, 101
  - formatR, 184
  - gganimate, 49
  - ggplot2, 49
  - gifski, 48
  - googledrive, 299
  - 图形设备, 195
  - here, 281
  - kableExtra, 83, 167
  - knitcitations, 37
  - knitr, 199
  - magick, 192, 223
  - MonashEBSTemplates, 93
  - officedown, 130
  - officer, 130
  - pander, 200
  - print, 199
  - R Markdown 模板, 284
  - R Markdown 模板, 284
  - r2d3, 260
  - redoc, 127
  - reticulate, 257
  - rgl, 229
  - rmdfile, 299
  - roxygen2, 282
  - sass, 268
  - spelling, 292
  - Statamarkdown, 265
  - styler, 185
  - 表格包, 171
  - usethis, 282
  - vignette, 282
  - webshot, 136
  - workflowr, 300
  - xfun, 109
- rmarkdown
  - draft, 284
  - render(), 293, 294
- RStudio, 1, 20
  - bookdown 项目, 286
  - 注释快捷键, 53
  - 键盘快捷键, 291
  - Knit 按钮, 294, 296
  - 带参数 Knit, 296
  - 笔记本, 26
  - 引用诗歌插件, 46
  - 拼写检查, 292
  - vignette 模板, 282
  - 工作目录, 278
- Sass, 268
- source(), 271
- 语法高亮, 70
- sys.source(), 271
- 选项卡集, 106
- 模板
  - 代码块选项, 242
  - HTML, 110
  - LaTeX, 92
  - 项目, 300
  - R Markdown, 284
  - Word, 125
- tinytex
  - parse_install(), 4
  - parse_packages(), 4
  - tlmgr_install(), 223
- usethis
  - use_rmarkdown_template(), 285
  - use_vignette(), 282
- utils
  - citation(), 34
  - toBibtex(), 34
  - vignette, 282
- WebGL, 229
- Word
  - 导入外部, 132
  - 与 Rmd 相互转换, 127
  - 工作目录, 278
- xaringan, 9
- xfun
  - cache_rds(), 179, 245
  - embed_dir(), 109
  - embed_file(), 109
  - embed_files(), 109
  - split_lines(), 209
- YAML, 8, 9, 22, 29
  - author, 42
  - bibliography, 31, 37
  - csl, 32
  - date, 39
  - documentclass, 79
  - 动态生成, 28
  - fontsize, 79
  - header-includes, 78, 82
  - institute, 80
  - knit, 298
  - linestretch, 79
  - links-as-notes, 78
  - mainfont, 80
  - monofont, 80
  - nocite, 33
  - papersize, 79
  - parameters, 参见 parameter
  - params, 295
  - sansfont, 80
  - title, 81

