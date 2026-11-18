# HTML 到 MadCap Flare：内容迁移和维护自动化指南








![](img/778bbca9afe8715a0e53d695f3ecc4ce_0_0.png)





- F. 版权与法律声明



![](img/778bbca9afe8715a0e53d695f3ecc4ce_6_0.png)

## 献词

献给 Judith、Madeleine 和 Alice

## 致谢

多谢以下人士：

- XML Press 的 Richard Hamilton，感谢他的指导与鼓励。
- 我的雇主 Moneris Solutions，感谢其提供学习 Flare 的机会，并允许我使用工作中开发的脚本。
- 尼尔·珀林，感谢他友情撰写前言。

## 电子书简介

感谢您购买 *HTML 到 MadCap Flare：自动化内容迁移与维护指南*。希望您喜欢本书并觉得有用。

此致，
彼得·拉文
2017 年 2 月

## 前言

开车不需要知道变速箱如何工作，但了解原理会让你成为更好的驾驶员。同样，使用 Flare 不需要知道其工作原理，但了解原理能让你更好地使用它。这就是本书的要旨：它解释了 Flare 中负责导入 HTML 文件的部分如何在底层工作，以及如何更好地利用这些功能。

作者彼得·拉文是一名技术编写人员、前编程讲师和网页开发人员，精通 XML、HTML 和 CSS，并涉及 DITA 和 Doxygen。这种背景在本书中体现得淋漓尽致。彼得首先在界面层面解释了 Flare 与 HTML 相关功能的工作原理，然后深入探讨了这些功能背后的代码。他讨论了 HTML 导入的自动化，以及使用脚本和第三方工具清理导入文件的方法。这些讨论价值极高，是本书的核心。以下是你将在书中发现的一些精华内容：

- 使用 **xmllint** 和 **tidy** 等第三方工具清理 HTML 文件的说明。
- 数十个用于自动化任务的脚本，例如移除对 JavaScript 资源文件的引用、移除空 `<p>` 标签以及识别标题不匹配的问题。
- 导入前处理步骤，以提高 HTML 文件导入效率。
- 关于管理 `<title>` 标签并控制页面名称在搜索结果中显示方式的技巧。
- 可帮助解决一些鲜为人知问题的脚本，例如让定义来自主题链接的 Flare 术语表条目出现在打印输出中。

如果您熟悉 Flare 以及 HTML 和 CSS 等技术……

如果您需要将大量来自不同来源的 HTML 文件导入项目，并希望寻找方法使该过程更高效……

如果您了解 Flare 中事物的工作原理，但不一定了解它们为何如此工作……

……您会发现本书非常有用。

尼尔·珀林
Hyper/Word Services
自 2005 年起获得认证的 Flare 培训师和顾问





## 前言

技术文档通常包含静态文档（由技术编写人员创建的内容）和动态内容的混合体，动态内容是从外部元素生成的，例如从数据库或电子表格中提取的文件，以及可能的源代码注释和函数签名。在寻找文档工具时，你希望它能同时处理静态和动态元素。你还希望它能生成多种不同的输出，并且为了便于维护，它应该是一个单源工具。你想要一个功能复杂但直观易用的工具。你想要鱼和熊掌兼得。

MadCap Flare 是一款基于 XML、采用开放标准的单源文档工具，运行于 Microsoft Windows。MadCap 软件出版的《Flare 关键功能指南》将 Flare 描述为“易于与其他 XML 或 XHTML 应用程序集成”，并声称，由于其开放的 XML 架构，“Flare 项目完全开放、透明且可访问。”

这些说法经得起考验吗？你可以鱼和熊掌兼得吗？本书试图回答这些问题。

## 注意

本书中所有对 MadCap Flare 的引用均指版本 12。但是，本书中使用的所有脚本也适用于 Flare 版本 11、2016 r2 和 2017。第 7 章“术语表”中的脚本仅适用于版本 12 及更高版本，但你可以在附录 C“Flare 版本 11 的术语表脚本”中找到适用于版本 11 的等效脚本。在适当的地方，会注明版本之间的差异。

## 1. 谁需要这本书？

本书主要侧重于将 HTML 导入 MadCap Flare。Flare 可以直接导入多种格式的文件，包括：Microsoft Word、FrameMaker、Darwin 信息类型化架构 (DITA) 和 HTML。但是，由于 Flare 内容文件是 HTML 文件，如果你先将文件转换为 HTML 然后再导入，可能会获得更好的结果。

虽然本书的主要重点是将 HTML 导入 Flare，但本书也可以帮助你确定 Flare 是否适合你。大多数关于 Flare 的书籍只关注用户界面 (UI)，很少涉及底层 HTML、CSS（层叠样式表）或 XML 结构——一个值得注意的例外是《MadCap Flare for Programmers》[Tregner, 2015]。了解 UI 可以帮助你评估 Flare，但你真正需要深入了解底层结构，才能判断它是否适合你。根据你的员工队伍性质以及你计划如何使用 Flare，深入了解底层结构可以帮助确定 Flare 作为你环境中的文档工具的适用性。

例如，如果你计划从外部文件（如数据库表）生成部分文档，了解 Flare 内部机制可以帮助你评估 Flare 创建动态文档的适用性。如果你目前使用自动化来创建文档或部分文档，你可以评估 Flare 是否能与你的当前流程集成。

如果你的写作团队中只有部分人将 Flare 作为主要工具，而其他人将使用另一种工具，本书将帮助你确定 Flare 在使用混合文档工具的环境中运行得如何，以及外部内容可以多容易地被容纳。

如果你正在选择文档框架，本书可以帮助你做出决定。你将能够回答诸如：“Flare 到底有多符合 XML 标准？”、“Flare 是否允许我利用我现有的 XML、XSLT、HTML 和 CSS 知识？”或“我可以在 Flare 项目中使用现有的 CSS 文件吗？”等问题。

如果你对 CSS、HTML 和 XML 有很好的掌握，你可能会发现使用 GUI 工具来完成一项任务很令人沮丧，而直接操作源文件可以更快地完成。本书可以帮助你了解 Flare 如何使用这些技术，以便你可以安全地使用其源文件。

当开始使用新的文档工具时，大多数人都有一套需要针对该工具进行调整的现有文档。如果该内容已经是 HTML 格式，本书将帮助你导入它。但如果你的文档采用多种不同的格式且易于转换为 HTML，本书可以为你提供一条迁移到 Flare 的单一路径。你可能会发现，先转换为 HTML，然后再导入文档，效率更高；这种工作流可能优于直接导入多种不同的格式。

本书中的脚本可以从 http://xmlpress.net/publications/flare-html 下载。

## 2. 本书如何组织？

本书包含五个部分共十七章，此外还有五个附录、一个术语表、一份参考书目和一个索引。

### 2.1. 第一部分：入门

第 1 章“Flare 和 HTML”描述了 Flare 主题文件与标准 (X)HTML 文件的不同之处，以及 HTML 文件导入 Flare 的不同方式。

第 2 章“关于 Flare 你需要知道的内容”概述了 Flare 项目的文件结构。

第 3 章“工具包”描述了你需要的工具。这包括用于将文件转换为 HTML、将 HTML 转换为 XHTML 以及执行其他任务的工具。除了 XML 编辑器之外，所有工具都是你可以下载并免费使用的开源软件。

第 4 章“CSS 和 Flare”描述了 Flare 如何处理 CSS，以及 Flare 的处理方式与标准 CSS 的不同之处。

### 2.2. 第二部分：导入准备

第 5 章“预处理”展示了如何为导入准备 HTML。你通常可以对这些任务进行脚本化，并缩短将现有项目转换为 Flare 项目所需的时间。

第 6 章“目录”介绍目录。它将 Flare 目录 (TOC) 与典型的 HTML ToC 进行比较，展示结构的相似性，并揭示如何使用脚本将 HTML ToC 转换为 Flare TOC。

第 7 章“术语表”介绍术语表文件，将 Flare 术语表文件与其 HTML 等效项进行比较。这种比较揭示了如何脚本化将 HTML 术语表转换为 Flare 术语表的过程，在此过程中，还提供了使用 Flare 术语表的最佳实践。

### 2.3. 第三部分：导入 HTML

第 8 章“导入 HTML 文件”指导你使用 Flare 界面完成导入过程。重点是永久导入项目，但你还将学习如何导入在 Flare 之外维护并通过自动同步保持最新的文件。

第 9 章“导入 HTML 之后”确定导入后必须执行的任务。你将学习如何使用 UI 进行更改，并查看这些更改对 XML 文件的影响。本章提供了自动化某些任务的脚本，并描述了评估导入成功与否的技术。

### 2.4. 第四部分：脚本

第 10 章“Flare 中的动态内容”展示了 Flare 的架构如何支持动态内容。了解 Flare XML 文件使你能够在 Flare 之外创建项目，包括在构建时创建或更新的动态文档。

第 11 章“脚本任务”提供用于自动化任务的脚本，例如格式化 <pre> 标签内的文本，更重要的是，使用 **madbuild.exe** 命令从命令行创建文档。

第 12 章“脚本创建项目”描述了一个可作为未来项目基础的项目原型。你可以通过复制该原型中的部分或全部文件来开始一个新项目。通过使用此原型和 Flare 提供的命令行可执行文件，你可以在不打开 Flare 应用程序的情况下创建和构建完整项目。

### 2.5. 第五部分：带全局项目链接的模板项目

最后五章展示了如何通过实现全局项目链接来最大限度地重用文件并减少文档维护。

第 13 章“Flare 解决方案”解释了全局项目链接以及你需要在链接项目中包含的文件类型。

第 14 章“创建模板”展示了如何使用模板来简化新链接项目的创建。

第 15 章“创建派生项目”讨论了从模板创建新项目后应执行的任务，具体包括如何取消文件链接以及如何更新文件。

第 16 章“链接现有项目”展示了如何将现有项目与链接项目关联。

第 17 章“管理链接项目”讨论了维护源项目、派生项目和链接项目模板的最佳实践。

### 2.6. 附录

附录 A“将 Apache Ant 与 Flare 一起使用”描述了如何将 Apache Ant 与 Flare 一起使用。

附录 B“速查表”按文件扩展名字母顺序列出本书中使用的 Flare XML 文件类型。它描述了每种类型文件的位置，并提供简要说明。

附录 C“Flare 版本 11 的术语表脚本”包含 Flare 11 中术语表处理的脚本。这些是 Flare 11 和 Flare 12 之间唯一不同的脚本。

附录 D“打印用术语表输出文件示例”包含一个输出术语表文件。

附录 E“导入 DocBook”描述了如何将 DocBook XML 文件导入



Flare。

本书还包含常用术语表、参考书目和索引。

## 入门

本节概述了 Flare 如何与 HTML 协同工作，详细说明了 Flare 项目的结构，并讨论了 Flare 如何实现 CSS。它还包含一章关于工具的内容，这些工具将使您在使用 Flare 时工作更加轻松。

## 第 1 章 Flare 与 HTML

如果您熟悉 HTML，可能会认为未经处理的 Flare 主题文件——我们称之为源文件——是标准 XHTML。但是，尽管 Flare 输出是标准 XHTML，Flare 源文件可能包含无法作为 XHTML 验证的专有标记。Flare 源文件在以下四个方面与标准 XHTML 不同：

- 它们需要 XML 声明。
- 它们可能包含专有标记和属性。
- 它们不需要 <title> 标记。
- <a> 标记使用 name 属性而不是 id 属性。

当您将 HTML 导入 Flare 时，这些差异都会产生影响。如果您调整 HTML 文件以考虑这些差异，可以显著减少迁移文件所需的时间，并且可能能够自动化某些流程。

虽然 Flare 源文件不一定是标准 XHTML 文件，但好消息是，您可以立即导入任何带有 XML 声明的有效 XHTML 文件，无需修改。

您可以通过三种方式将 HTML 或 XHTML 文件导入 Flare：

- 将单个 HTML 文件集成到现有项目中
- 链接一组将在 Flare 之外维护的文件（自动同步）
- 将现有文档永久转换为 Flare 格式

将单个 HTML 文件导入现有项目通常很简单。如果您通过 UI 导入，Flare 会验证您的文件，如果文件没有 XML 声明，则会添加一个。如果需要，Flare 会将 HTML 转换为 XHTML。

最后两种情况稍微有趣且复杂一些。

自动同步功能允许您将一组文件链接到 Flare 项目，但在 Flare 之外维护这些文件。例如，假设您使用 Doxygen（一种能够创建 HTML 输出的文档生成工具）从源代码创建 API 文档。自动同步允许您通过链接到原始文件将 Doxygen 文件导入 Flare，这样 Doxygen 就可以使您的文档保持最新。

每当您启动文档构建时，Flare 都会重新导入链接的文件。这意味着 Flare 构建将始终使用最新的文件。不应在 Flare 中编辑链接的文件——重新生成文档时，任何更改都会被覆盖。

当您的文档集包含外部内容时，自动同步很有意义。例如，您可以将外部 API 文档集成到参考手册中，该手册还包含技术编写人员手动创建的内容。

### 注意

您还可以链接到其他 Flare 项目中的 Flare 文件，并以与自动同步在 Flare 之外维护的文件完全相同的方式对它们进行自动同步。

如果您打算将文件从另一个文档框架迁移到 Flare，并在 Flare 中维护这些文件，那么链接到原始文件没有意义。如果 Flare 是您的主要文档工具并且您正在永久导入文件，则希望在 Flare 中维护导入的文件。这是 Flare 最常见的用例。

### 关于文档转换的注意事项

您可以导入 HTML 以外的文档类型。但是，无论您使用什么文件格式或工具，可能都需要手动编辑文件。

您不能把苹果变成橙子。在概念上不同的格式之间进行转换可能会出现问题。例如，如果您尝试将非结构化 Word 文档导入 Flare 并创建 DITA 输出，您可能需要对导入的文件进行大量手动调整。

结构不良的内容会带来其他困难。例如，您可能能够无缝导入一系列简短的独立 HTML 文件，因为 Flare 旨在支持此类内容，但如果您尝试导入大型单页文档，可能需要对其进行编辑。没有导入工具能神奇地转换结构不良的内容。

### 1.1. 动态文档

Flare 提供了各种功能，帮助您创建动态或自动化文档。使自动化成为可能的一些功能包括：

- 直接导入 XHTML 文件：本主题已经提及过，但值得重复。带有 XML 声明的有效 XHTML 文件不需要处理或手动导入。这对于自动同步的文件必不可少，因为您可以在 Flare 之外维护内容，Flare 将在构建时直接将其复制到您的项目中。
- 链接的文件：通过链接文件，您可以最大限度地重用文件，并可以在源文件和链接文件之间同步更改，从而减少维护工作。同步功能会自动将一个文件中的更改传播到一个或多个其他文件。
- 开放 XML 架构：您可以使用程序查看、编辑和创建 Flare 使用的 XML 对象。在将现有文档转换为 Flare 文档时，这非常宝贵，但这也意味着您可以在 Flare 界面之外创建 XML 对象。
- 命令行构建：Flare 提供命令行工具，因此您不需要使用 UI 生成输出。您还可以使用 Windows 任务计划程序自动触发文档构建。

### Flare 专有 XML 格式

MadCap 无疑将继续支持将有效 XHTML 内容文件直接复制到 Flare 项目中，因为这是 Flare 自动同步功能的基石。但是，Flare 专有 XML 文件的情况就不那么清楚了。

请注意，MadCap 不会记录其专有 XML 文件的结构。Flare 文档标识了通过 UI 公开的 XML 文件的位置，但不记录其结构，也没有引用可能明确描述它们的架构文件。可以合理地认为，这种沉默是故意的，MadCap 保留根据需要更改这些文件结构的权利，以支持未来版本中的新功能。

彻底的更改不太可能，但过去对 Flare 的改进曾需要架构更改。例如，Flare 12 中对术语表的改进更改了术语表条目的属性。您应该做好可能更改的准备，并在每次升级到新版本的 Flare 时查找这些更改。

## 第 2 章 关于 Flare 您需要知道的内容

在上一章中，您了解了 Flare 源文件与标准 XHTML 文件的区别，以及将文件导入 Flare 时这意味着什么。本章讨论了 Flare 项目的文件结构。

### 2.1. Flare 项目结构

如果您想直接将内容文件复制到 Flare，使用您自己的 CSS 文件，或直接操作 Flare XML 文件，那么您需要了解 Flare 项目的结构以及在哪里可以找到相应的文件。

Flare 按项目组织。当您创建新项目时，Flare 会创建目录结构。顶级目录包含项目文件（扩展名为 .flprj 的文件）。[1] Flare 还会创建多个子目录。我们将关注的两个子目录是 Content 和 Project。

Content 目录包含内容文件，包括 HTML 文件、图像、样式表、页面布局信息、母版页和片段。您可以通过打开 Content Explorer 窗口在 Flare UI 中查看 Content 目录及其内容。

Project 目录包含与项目结构和组织相关的文件，包括条件信息、术语表、外观、目标和目录。您可以通过打开 Project Organizer 窗口在 Flare UI 中查看此目录及其内容。

示例 2.1 显示了 Flare 项目的结构。为了清晰起见，省略了一些目录和文件，并对文件顺序进行了小幅更改。

### 示例 2.1 – Flare 项目结构

```
myproject ①
|--- myproject.flprj ②
|--- Content ③
|   |--- myfile.htm
|   |--- otherfile.htm
|   |--- Resources ④
|   |   |--- Images ⑤
|   |   |   |--- draft.png
|   |   |   |--- logo.png
|   |--- MasterPages ⑥
|   |   |--- MasterPage.flmsp
|   |--- PageLayouts ⑦
|   |   |--- copyrightPage.flpgl
|   |   |--- cover.flpgl
```



|--- normalPage.flprj
|--- Snippets ⑧
|   |--- third_party.flsnp
|--- StyleSheets ⑨
|   |--- flare.css
--- Project ⑩
|--- Advanced
|--- ConditionTagSets ⑪
|   |--- General.flcts
--- Destinations
|--- Glossaries ⑫
|   |--- myglossary.flglo
--- Imports ⑬
|   |--- source_project.flimpfl
|   |--- external_html.flimphtml
--- Skins ⑭
|   |--- blueprint.flskn
|   |--- HTML5 - Tripane.flskn
|   |--- LightGrey.flskn
--- Targets ⑮
|   |--- HTML5_Tripane.fltar
|   |--- PDF.fltar
|   |--- word.fltar
--- TOCs ⑯
|   |--- mytoc.fltoc
--- Users
|   |--- Username
--- Variables ⑰
|   |--- General.flvar

- ① 该目录是您项目的顶级目录。默认情况下，Flare 在“我的项目”目录中创建项目，该目录位于“文档”或“我的文档”目录中。但是，您可以将项目放在文件系统的任何位置。当标记或属性引用项目资源时，路径会相对于此目录进行映射。

- ② 项目文件与目录同名，并使用文件扩展名 .flprj。

- ③ Content 目录包含内容文件及相关子目录。Flare 主题文件可以出现在此目录或其子目录中。当您导入 HTML 文件时，Flare 会在此目录中创建一个新子目录并保留现有文件扩展名。

- ④ Resources 目录包含项目资源，例如 CSS、图像和 JavaScript 文件。当您导入 HTML 文件时，可以指示 Flare 将资源复制到此目录下的子目录中（例如，用于图像文件的 Images）。Flare 会自动调整内容文件中的路径，以便可以找到资源。

- 5 Images 目录是图像文件的默认目录。

- 6 MasterPages 目录包含 Flare 母版页，可为设置每页都应出现的内容（如标题或页脚）提供便捷方式。

- 7 PageLayouts 目录包含用于格式化打印输出的模板。

- 8 Snippets 目录包含称为代码段的内容片段。您无需剪切和粘贴来重用内容，可以创建一个代码段并在多个位置引用它。

- 9 StyleSheets 目录包含 CSS 文件。Flare 会在此目录中创建一个默认样式表，您可以将自己的样式表复制到此目录。

- 10 Project 目录包含确定项目各种属性的文件，例如内容如何向用户呈现以及主题如何排序。

- 11 ConditionTagSets 目录包含用于控制条件内容的文件。有关条件内容的更多信息，请参见第 10.2.1 节，“条件文本”。

- 12 Glossaries 目录包含术语表文件。术语表定义可以包含在术语表文件中，也可以包含在存储在 Contents 目录下的单独主题文件中。有关术语表的更多信息，请参见第 7 章，术语表。

- 13 Imports 目录包含跟踪导入文件的文件。.flimpfl 文件标识链接的项目，.flimphtml 文件跟踪导入的 HTML 文件集。

- 14 Skins 目录包含皮肤文件，这些文件决定 HTML 输出的行为和外观。

- The `Targets` 目录包含 `target` 文件。每个项目必须至少有一个 target 文件。

- 16 `TOCs` 目录包含 Flare TOC 文件，这些文件确定主题文件的顺序和关系。每个项目中必须至少有一个 TOC 文件。

- 17 `Variables` 目录包含变量定义。

[11] Flare 使用的每种文件类型都有其自己的扩展名。您可以在附录 B 的表 B.1，“Flare XML 文件”中查找这些扩展名。

## 第 3 章 工具包

现有的 HTML 文件或已转换为 HTML 的文件，在成功导入 Flare 之前可能需要进行大量清理。如果遇到太多需要手动修复的问题，您可能会认为从头开始或剪切粘贴纯文本是更好的选择。

幸运的是，有多种工具可供您使用，以避免大多数手动修复。本节介绍其中最重要的工具及其功能。既然气动钉枪触手可及，为什么还要用锤子呢？

这些工具可以帮助完成以下一些任务：

- 创建 XHTML 文件
- 修复和验证 HTML 文件
- 格式化 HTML 文件
- 删除专有样式
- 添加 XML 声明
- 正确格式化逐字块

如果您使用 XML 或 HTML 文件，可能对这里介绍的一些工具已经熟悉。即便如此，除非您已经知道如何处理诸如删除冗余命名空间声明或向锚标记添加 name 属性等任务，否则也不要跳过本章。

此处讨论的所有工具均可在 Windows、Mac OS X 和 Linux 上使用，因此如果您从非 Windows 操作系统导入 HTML 文件，可以在移动文件之前先在该操作系统上准备文件。其中大多数是命令行工具，因此您需要习惯从命令提示符工作，但这也意味着您可以编写使用这些工具来自动执行任务的脚本。

### 3.1. tidy

某些 HTML 文件（尤其是从其他工具转换的文件）包含专有标记和内联 CSS 代码，这可能令人望而生畏。tidy 命令可帮助您清理多余内容，使 HTML 更易读。tidy 已存在多年，但最近由 HTML Tidy Advocacy Community Group (http://www.htacg.org) 进行了更新和重新焕发活力。要利用 tidy 的最新改进，请务必从 http://binaries.html-tidy.org 下载适用于您平台的最新可执行文件。

Tidy 还可以验证和修复 HTML 标记并删除专有属性，例如 Microsoft Word 导出 HTML 时创建的属性。当您使用 **tidy** 验证 HTML 并删除不必要的标记时，将内容导入 Flare 会容易得多。

### 注意

导入期间，Flare 会尝试修复 HTML 并可以将 HTML 转换为 XHTML。但是，导入过程并非万无一失，因此最好在开始导入之前发现并处理问题。此外，如果您希望通过将文件复制到 `Content` 目录（而不是使用 Flare 界面）来将文件导入 Flare，则这些文件必须是有效的 XHTML。

**tidy** 命令行有许多选项，每次使用命令时都要指定这些选项可能会很麻烌。

由于大多数用户反复使用相同的选项，**tidy** 允许您在配置文件中定义选项。示例 3.1 显示了一个示例配置文件。它包含一些标准选项和一些选项（以粗体文本突出显示），这些选项直接影响您将 HTML 文件导入 Flare 的能力。您可以通过在命令行上为该选项指定所需值来覆盖配置文件中指定的选项。

### 注意

有关可用选项的完整列表，请参见 HTML Tidy 5.2.0 Options Quick Reference。从命令行，您可以通过发出命令 **tidy -help-config** 显示所有可用的配置文件选项。命令行选项有时与配置文件选项不同，因此请使用 **tidy -help** 来识别命令行选项。

### 示例 3.1 – tidy 配置文件

```
// Use in the following way:
// tidy -config \path\to\tidy.conf -m <file>.html.
// If HTML_TIDY is set, no need to specify config file
// -m updates the file in place
clean: yes
merge-divs: yes
bare: yes
drop-empty-paras: yes
show-warnings: no
drop-proprietary-attributes: yes
output-xhtml: yes
// character encoding options
ascii-chars: no
char-encoding: utf8
//newline: CRLF
// pretty print options
indent: auto
indent-spaces: 2
word-2000: yes
wrap: 72
tab-size: 2
preserve-entities: no
join-styles: yes
//drop-empty-paras: yes
add-xml-decl: yes
add-xml-space: yes
anchor-as-name: yes
```

示例 3.1 中设置的选项如下：

- • clean – 将表现性标记替换为 CSS。表现应由 CSS 控制，而不是由嵌入的 HTML 标记控制。此选项将删除 <center> 等标记，并在 HTML 页面的 <head> 中创建 CSS 样式块。
- • merge-divs – 合并嵌套的 <div> 标记。转换为 HTML 时有时会引入不必要的 <div> 标记。此选项不会影响具有 id 或 class 属性的标记。
- • bare – 删除 Microsoft 特定的 HTML。
- • drop-empty-paras – 删除或保留空的 <p> 标记。转换为 HTML 时有时会引入不必要的 <p> 标记。
- • show-warnings – 显示或隐藏输出警告。警告可能会分散注意力，但在某些情况下，您可能希望显示它们。
- • drop-proprietary-attributes – 删除专有属性。专有属性可能导致 Flare 导入失败。
- • output-xhtml – 告诉 tidy 是否生成 XHTML。Flare 期望符合 XML 的 HTML，因此如果您导入的 HTML 不是 XHTML，则此选项将创建 XHTML。

从命令行，您可以使用 -asxhtml 指定此选项。

- • char-encoding – 指定输入和输出的字符编码。如果输出中出现未定义的字符，请更改此选项。使用 ascii 而不是 utf8 可能会解决您遇到的任何问题。
- • newline – 指定行终止符。如果您从非 Windows 操作系统移动文件，应指定 CRLF。
- • ascii-characters – 指定是否将命名实体（如 &ndash;）转换为最接近的 ASCII 等效项。此选项会修改 clean 选项的行为。
- • indent – 定义 tidy 应如何缩进块级标记。
- • indent-spaces – 指定缩进的空格数。
- • word-2000 – 删除多余的 Word 插入内容。如果 HTML 文件最初是 Word 文件，请将此选项设置为 yes。
- • wrap – 指定文本换行的列宽。
- • tab-size – 指定制表符停靠位的空格数。
- • preserve-entities – 指定是否保留实体。
- • join-styles – 指定是否合并多个


styles are detected. This can simplify your CSS.

- add-xml-decl – 向文件添加 XML 声明。如果 HTML 文件有效且包含 XML 声明，Flare 可以直接使用该文件，无需额外处理。换句话说，您无需将文件导入 Flare；只需将其复制到 Content 目录，它的行为将与在 Flare 中创建的文件相同。此选项应始终设置为 yes。

- add-xml-space – 指定是否向 <pre> 等原样标签添加 xml:space="preserve"。如果文档中包含代码块，通常最好将此选项设置为 yes。

- anchor-as-name – 为带有 id 属性的 <a> 标签创建 name 属性。Flare 使用锚标签的 name 属性作为书签。如果要使用 Flare 的专有内部引用（即交叉引用），请将此选项设置为 yes。

创建配置文件后，按如下方式调用 **tidy**：

```
tidy -config path\to\tidy.conf -m file.html
```

-m 选项会用整理后的输出替换原始文件。如果不使用此选项，**tidy** 会将输出发送到屏幕。您可以使用环境变量 HTML_TIDY 指向配置文件，而无需使用 -config 选项。

本节中描述的配置选项远非详尽无遗。有关所有配置选项的列表，请参阅 [tidy 快速参考](https://www.html-tidy.org/)。您可能会发现可以节省大量时间的选项。例如，如果您正在处理从 Google 文档导出的 HTML，gdoc 选项提供了一种清理标记的简单方法。

## 警告

使用 force-output 选项时需谨慎。如果打开该选项并针对包含 Flare 专有标记的文件运行 tidy，可能会删除该标记。

### 3.2. Pandoc

[Pandoc](https://pandoc.org/) 是一种通用工具，用于将文件从一种标记格式转换为另一种。**Pandoc** 支持多种输入格式，包括以下格式：

- Microsoft Word Open XML Format (.docx)
- DocBook
- Textile
- reStructured text
- HTML
- MediaWiki
- Haddock
- Markdown (various types)
- LaTeX

您可以从 [GitHub](https://github.com/jgm/pandoc/releases) 下载 **pandoc** 的最新版本。

### 3.2.1. 转换为 HTML

以下命令将 Markdown 文件 `in.md` 转换为 HTML：

```
pandoc -s -f markdown -t html in.md -o out.html
```

```
-s
```

创建独立文档

```
-f markdown
```

输入格式为 Markdown

```
-t html
```

输出格式为 HTML

```
-o out.html
```

输出文件名为 `out.html`

此命令使用默认模板创建独立 XHTML 文件。如果不指定 `-s` 选项，**pandoc** 会输出一个 _片段_（即不带 `<html>` 根元素的文件）。如果您希望在另一个文件中 _XInclude_ 内容，这会很有用。

`-t` 选项定义目标格式，`-f` 选项定义源格式。输入文件（本例中为 `in.md`）不需要选项。使用 `-o` 选项指定输出文件；如果不使用此选项，输出将显示在终端窗口中（_stdout_）。

### 注意

使用 Apache Ant 等构建工具可以大大简化 pandoc 的使用。有关此操作的示例，请参阅 [附录 A](#)。

命令 `pandoc -h` 显示所有选项的列表，包括输入和输出格式的列表。有关所有可用选项的完整描述，请参阅 [Pandoc 用户指南](#)。

### 3.2.1.1. 默认 HTML 模板

要查看 **pandoc** 使用的默认 HTML 模板，请运行以下命令：

```
pandoc -D html
```

有关模板的更多信息，请参阅 [pandoc 文档中的模板。]

### 3.3. xmllint

**tidy** 实用程序可以处理大多数 HTML 清理工作，但同样有用的工具是 **xmllint**。**xmllint** 解析并验证 XML 文件。[2] 除了验证文件外，**xmllint** 还有许多其他有用选项，包括以下选项：

- --html

对输入使用 HTML 解析器。此选项与 `--xmlout` 选项结合使用时最有用，可从 HTML 生成 XHTML。

- --xmlout

创建 XML 输出。将此选项与 `--html` 选项结合使用，可将 HTML 文件转换为 XHTML 文件。此命令还会向输出文件添加 XML 声明，因此您可以直接将其移动到 Flare 目录，而无需经过 Flare 界面。

- --output *file*

指定输出文件的名称。默认情况下，**xmllint** 的输出发送到 stdout。使用此选项可将输出定向到文件。

- --noout

禁止输出。默认情况下，**xmllint** 将输出发送到 stdout 或文件。此选项禁止该输出。

- --valid

验证 XML 文件。虽然有多种方法可以验证 HTML 文件，但 **xmllint** 有时比其他方法更精确地识别问题。验证时，请使用 `--noout` 选项禁止输出，这样更容易发现错误。

- --shell

打开 **xmllint** shell。此选项允许您在 XML 文件上执行 *XPath* 表达式。您可以使用 shell 查询 XML 文件或测试 XPath 表达式。

- --format

重新格式化并重新缩进输出。缩进的默认值为两个空格。您可以通过设置 `XMLLINT_INDENT` 环境变量来更改此值。

- --nsclean

删除冗余的命名空间声明。合并文件（如示例 7.7 中的脚本所做）有时会导致冗余的命名空间声明。此选项将其删除。

- --xpath *expression*

计算 XPath 表达式。有关将此选项与 `--html` 选项结合使用的示例，请参阅第 6.4 节，“使用 xmllint 验证 TOC 文件”

- --xinclude

在一个文件中 XInclude 另一个文件。使用此选项解析 XInclude 语句。XInclude 语句是包含文档片段或外部内容的便捷方式。它们在第 10.1.3 节，“使用 XInclude”中有详细说明。

在 Apache Ant 附录第 A.7.2 节，“包含文件”中描述了如何使用 xmllint 和此选项来处理一组文件。

使用 `--help` 选项显示完整的选项范围。您可以在 https://www.zlatkovic.com/libxml.en.html 下载 `xmllint` 的二进制文件，或者，如果您使用 Cygwin，可以安装 libxml2 包（位于 Libs 类别下）。

### 3.4. Cygwin

Cygwin 是由 Red Hat 维护的类 UNIX 环境，安装简便且文档齐全。如果您正在将文档从 UNIX、Linux 或 Mac OS X 环境迁移到 Flare，您可能会使用 `grep` 或 `sed` 等命令行工具。Cygwin 允许您在 Windows 下继续使用这些工具。

安装 Cygwin 后，您将可以使用常见的 UNIX 命令。要安装 Cygwin，请参阅 Setting Up Cygwin。`grep` 和 `sed` 等命令包含在基础安装中，但也请考虑添加以下包：

### libxml2 and libxslt

在 Cygwin 的 Libs 类别下，这些库使 xsltproc 和 xmllint 命令可用。

### zip

在 Archive 类别下，如果您正在创建 EPUB 文件，`zip` 命令可能很有用。

### tidy

在 Web 类别下，您会找到 **tidy** 命令。但是，此版本的 tidy 是原始版本。**不要安装此版本！** 请改从 [http://www.html-tidy.org/](http://www.html-tidy.org/) 获取最新版本。

### PHP

安装 PHP 类别以添加 **PHP**，这是本书中使用的脚本语言。

### perl

安装 Perl 类别以添加 **Perl** 脚本语言。只有在您计划使用 **Perl** 时才需要此包。

### dos2unix and unix2dos

在 Util 类别下，**dos2unix** 将 DOS 格式的文本文件转换为 UNIX 格式，**unix2dos** 执行相反操作（有关这些工具的更多信息，请参阅第 3.5 节，“unix2dos”）。

### ghostscript

在 Graphics 类别下，**ghostscript** 命令允许您操作和合并 PDF 文件。

### chere

在 Shells 类别下，**chere** 命令允许您通过在 Windows 资源管理器中右键单击目录来打开 Cygwin 终端窗口。

如果安装后发现缺少包，可以重新运行设置可执行文件并安装缺少的包。要查找特定包，请使用搜索框。

使用默认设置安装 Cygwin 时，会在根目录中创建名为 `cygwin`（或 `cygwin64`）的目录，并将所有 Cygwin 文件放在此目录中。您的 Cygwin 主目录是 `C:\cygwin\home\name`，其中 *name* 是您的用户名。

如果在桌面上创建 Cygwin 的快捷方式，可以轻松打开 Cygwin 驱动器。但是，有时您可能希望导航到 Windows


执行命令的目录；例如，你可能想要使用 grep 搜索文本文件。为了避免从 Cygwin 主目录反复导航到 Windows 目录的繁琐，你可以使用 here 命令创建快捷方式。

为此，以管理员身份打开 Cygwin 并运行以下命令：

```
chere -i
```

此命令会在 Windows 资源管理器中右键单击任何文件夹时出现的弹出菜单上安装一个名为“Bash Prompt Here”的快捷方式。现在你可以在任何 Windows 目录中立即打开 Cygwin 终端窗口。

### 3.5. unix2dos

在使用 Microsoft Windows 时，你可能打开过 Mac 用户发送的文本文件，发现全部内容都在一行上且没有换行。在 Linux 上创建的文本文件也可能出现同样的情况。这是因为 Windows 使用的行结束符与 Linux 和 Mac OS X 等 UNIX 类系统不同。

同样的情况也可能发生在 HTML 原始标签（如 <pre>）的内容中。幸运的是，你不需要手动修复这些问题；unix2dos 命令将 UNIX 行结束符转换为 DOS 格式，从而解决这两个问题。如果你的系统中安装了 Cygwin，可以在前面所述的 Util 类别下找到 unix2dos 命令及其反向命令 dos2unix。

### 注意

此工具也适用于 UNIX 类操作系统。如果你有在非 Windows 操作系统上创建的 API 文档，则调整行结束符的功能特别有用。如果你从其他操作系统导入内容，可以在内容离开其原生操作系统之前使其完全符合 Flare 标准。

### 3.6. XML 编辑器

Flare 内置了所见即所得（WYSIWYG）XML 编辑器，这是插入内容和控件的绝佳工具。但是，如果你使用 XML 已经有一段时间，你可能有自己喜欢的 XML 编辑器。迁移到新文档工具（无论多好）的令人沮丧的地方之一，就是要放弃一个老熟人。你知道键盘快捷键，可以轻松插入文档模板，还可以轻松完成许多其他任务。

放心。你不仅可以继续在 Flare 中使用自己喜欢的 XML 编辑器，还可能发现你的编辑器可以帮助你迁移内容。你可以轻松地从 Flare 用户界面使用外部编辑器打开文件。在“内容”视图中，右键单击文件并选择“用其他程序打开”选项（参见图 3.1）。

### 图 3.1 – 使用外部编辑器

![](img/778bbca9afe8715a0e53d695f3ecc4ce_31_0.png)

除了使用外部编辑器编辑内容文件外，你还可以打开和编辑 Flare UI 中可访问的任何 XML 文件。例如，你可以编辑术语表或目录文件。只需右键单击文件，你应该就会看到图 3.1 中显示的相同弹出菜单选项。

为了使应用程序出现在“用其他程序打开”菜单选项关联的列表中，你必须先在 Flare 界面之外使用该应用程序打开过该类型的文件。

如果你还没有使用 XML 编辑器，可以在此处查找可用编辑器的概述：XML 编辑器比较（维基百科）。

### 外部编辑器和打印输出

在创建 HTML 输出时，标题标签内的回车或单词之间的额外空格不是问题。但是，它们可能会在 PDF 输出中显示为不需要的空白，尤其是在 PDF 阅读器的书签侧边栏中。这也可能发生在非原始标签上，例如表格内的 <p> 标签。

如果你使用外部编辑器，这种问题尤其容易发生，因此如果你计划在 Flare 编辑器之外编辑文本，请注意此问题并小心处理空白字符。

### 3.7. PHP

PHP 是一种 Web 开发语言，但也非常适合用作命令行脚本语言。PHP 包含一个出色的 XML 库，因此是操作 XML 的理想工具。如果你熟悉 HTML 和 CSS，可能也熟悉 PHP。本书中的脚本使用 PHP，因此你必须安装 PHP 才能使用它们。

本书中的所有脚本都适用于最新稳定版 PHP，你可以从 http://windows.php.net/download/ 下载。[3] 你可以在 http://php.net/manual/en/install.windows.manual.php 找到安装说明。如果你使用 Cygwin，可以在该环境中安装 PHP。PHP 的基本安装即可满足需求。本书中使用的脚本不需要任何扩展。

有关从命令行运行 PHP 的更多信息，请参见 http://php.net/manual/it/install.windows.commandline.php。该页面提供了许多有用的提示。例如，它展示了如何在运行脚本时避免输入 php.exe 命令和 .php 文件扩展名。

make 或 Apache Ant 等构建工具可促进 PHP 脚本（或任何其他脚本）的执行。你可以在附录 A 中找到将 PHP 脚本与 Ant 一起使用的示例。

### 3.8. 浏览器

你的浏览器不仅仅是查看网页的方式。Chris Pederick 的浏览器扩展 Web Developer 对处理 HTML 文件非常有价值。它允许你验证 HTML 和检查元素，并且对于了解哪些 CSS 样式应用于哪些元素必不可少。你甚至可以对 CSS 应用临时更改以测试其效果。Web Developer 扩展适用于 Chrome、Firefox 和 Opera。

另一个特别有用的扩展（仅适用于 Firefox）是 LinkChecker 扩展。此扩展允许你在浏览器内验证外部链接。

[2] 有关验证 XML 文件的替代方法，请参见 Web Developer 浏览器扩展或 jing 命令。

[3] 使用 PHP 不需要安装 Web 服务器，但如果你确实计划安装一个，请务必阅读安装页面上的说明，以确定哪个版本的 PHP 与你的服务器兼容。

## 第 4 章 CSS 和 Flare

如果你熟悉 CSS，那么你可能对在 Flare 中使用 CSS 有疑问。例如，“我可以重用现有样式表，还是需要从头开始？”如果我绕过 UI 直接操作 CSS 文件，会遇到问题吗？”“我的样式会与内置的 Flare 样式冲突吗，哪些优先？”为了回答这类问题，让我们来看看 Flare 如何处理 CSS。

在标准 HTML 中，你通过在每个 HTML 文件中包含样式块或链接到 CSS 文件来管理 CSS。由于 Flare 生成 HTML 文件，它可以在更高级别上管理 CSS。当你将 HTML 文件导入 Flare 时，这种差异至关重要。

最佳起点是查看将 CSS 与 HTML 内容关联的标准方法：

- 通过向要设置样式的元素添加 `style` 属性。
- 通过向 HTML 页面的 `<head>` 添加 `<style>` 块。
- 通过在 HTML 页面的 `<head>` 中使用 `<link>` 引用外部样式表。

内联样式（使用 `style` 属性）的优先级最高。之后，在 `<head>` 元素中包含 CSS 的顺序决定优先级。在 `<head>` 中稍后定义的 CSS 优先级高于较早定义的 CSS。按照惯例，指向外部文件的链接首先出现，然后是样式块（参见示例 4.1）。

### 示例 4.1 – 从 HTML 引用 CSS

```
<head>
<title>Sample Page</title>

<link rel="stylesheet" type="text/css" href="sample.css" />

<style type="text/css">
body {
    background-color: white;
    color: black;
}
</style>
</head>
<body style="color: white; background-color: black">
...
```

在示例 4.1 中，`<body>` 标签中定义的内联样式优先级高于 `<head>` 中 `<style>` 标签定义的样式，而后者又优先级高于从 `<link>` 标签引用的文件中设置的属性。最接近元素的样式是被应用的样式。简单来说，后出现的优先。相同的规则也适用于 Flare。

如果你为特定类别的标签设置了统一样式，并且这些标签出现在大多数页面中，那么在内联或从嵌入在 `<head>` 中的 `<style>` 块中设置此类标签样式就不是个好主意。在标准 HTML 中，处理适用于大多数页面（即全局样式）的样式的最佳做法是在每个页面的 `<head>` 中链接到外部 CSS 文件。

**Flare 在这一点上与标准 HTML 做法不同。** 你通常不会直接将样式应用于 Flare 源文件。相反，Flare 在构建输出时会添加对 CSS 的引用。因此，在 Flare 内，你可以在以下级别应用样式：

- **项目：** 将样式表与 *项目* 关联。这是项目级主样式表。
- **目标：** 将样式表与 *目标* 关联。这是目标级主样式表。
- **主题：** 通过从 `<head>` 元素链接来将样式表与主题关联。Flare 文档将此类样式表称为本地样式表。如果你熟悉 HTML，这是设置 HTML 页面样式的最常见方式。[4]
- **母版页：** 对于在线输出，母版页充当模板，并可以关联样式表。尽管名称使用了 *母版* 术语，但以这种方式实现的样式是本地主题特定样式表的变体。它们只是使将样式表与多个主题文件关联变得更加容易。
- **嵌入：** Flare 文档将 HTML 页面 `<head>` 中的 `<style>` 标签称为嵌入样式。在 Flare 内创建嵌入样式的唯一方法是通过 Flare 文本编辑器。
- **内联：** 向页面中的单个标签添加 `style` 属性。在 Flare 内创建内联样式的唯一方法是通过 Flare 文本编辑器或 XML 编辑器。

主样式表通常是你的最佳选择。你只很少需要使用嵌入式、内联或主题特定样式。对于适用于整个项目的样式，请使用项目级主样式表。对于适用于特定目标的样式，请使用目标级主样式表。（有关如何执行此操作的详细信息，请参见第 9.3 节“资源文件”。）

如你所料，当 Flare 构建输出时，它会通过在每个需要它们的输出页面的 `<head>` 元素中添加指向这些文件的链接，来关联项目级和目标级主文件。这使你无需在每个主题文件中单独维护链接。

因为 Flare 可以使用主样式表管理 CSS，所以在导入 HTML 之前，你通常可以删除嵌入式 CSS 和指向外部 CSS 文件的链接。使用 Flare 主样式表比在项目中每个文件的 `<head>` 元素中链接 CSS 文件要容易得多。





## 页面特定样式

鉴于建议从每个页面的 `<head>` 中移除样式表链接，您可能在想如何在特定 HTML 页面中覆盖样式。可选方案如下：

- 导入后将本地样式表与主题文件关联。
- 在主题页面的 `<head>` 元素内的 `<style>` 块中覆盖样式。
- 使用现有的项目或目标主样式表，但创建新类来覆盖现有样式，然后在 HTML 中需要的地方使用这些类。

## 4.1. Flare 特定样式

Flare *皮肤*、控件、导航链接、代理和其他对象拥有 Flare 特定的样式表，用于控制其外观和定位。当 Flare 生成输出时，它会自动将这些样式表的链接包含在 `<head>` 元素中。

例如，假设您将自己的样式表 `myflare.css` 作为项目级主样式表包含进来。如果您查看 HTML 输出的源代码，会发现 Flare 向每个页面的 `<head>` 中添加了多个样式表（参见示例 4.2）。

### 示例 4.2 – Flare 生成的样式表链接

```html
<head>
  ...
  <link href="../Skins/Default/Stylesheets/Topic.css"
        rel="stylesheet" data-mc-generated="True" />
  <link href="../Skins/Default/Stylesheets/Components/Styles.css"
        rel="stylesheet" data-mc-generated="True" />
  <link href="../Resources/StyleSheets/myflare.css" rel="stylesheet" />
</head>
```

`data-mc-generated` 属性指示 Flare 生成的样式表链接。在示例 4.2 中，请注意带有此属性的链接出现在 `myflare.css` 之前。这意味着您的样式优先级更高。

不过，您的样式仍可能与 Flare 内置样式冲突。许多 Flare 控件（例如代理）使用表格来组织内容；如果您直接在 CSS 文件中为表格设置样式，可能会产生不良副作用。为避免冲突，请为表格分配 `class` 属性，并仅为该类设置样式。不要创建类似 `table { ... }` 的选择器，而是为您的类创建专用选择器，例如 `table.mytable { ... }`。您可以在第 5.1 节“避免类冲突”中找到创建表格 `class` 属性的脚本。

## Flare 特定标记和属性

Flare 源文件确实使用一些 Flare 特定的属性（在讨论样式表时称为属性）。示例包括 `mc-auto-number-format` 属性（在第 4.2.1.2 节“标记和编号”中讨论）和 `mc-format` 属性（用于 Flare 交叉引用的基本功能）。Flare 还使用专有标记，由 `namespace` 前缀 `MadCap` 标识，以及专有属性，由前缀 `mc` 标识。

由 MadCap 发布的 [Flare 样式指南](https://www.example.com) 包含两者的详细列表附录。

## 4.2. CSS 与打印

CSS 与打印？就像打印组件 [Prince](https://www.example.com) 一样，Flare 使用 CSS 来设置打印输出的样式，因此您可以利用 CSS 知识来创建打印输出。

如果您希望打印输出的样式与 HTML 输出的样式不同（通常确实如此），请使用单独的样式表或媒体查询块（例如 `@media print { ... }`）来创建仅适用于打印的样式。尽管媒体类型最常用于设置打印样式，但也可用于其他媒体。

### 警告

有时，在 HTML 中效果良好且似乎不需要针对打印的替代方案的样式，在打印输出中可能会产生不良效果。向 `@media print { ... }` 块添加样式可能会解决问题，也可能无法解决。此外，PDF 和 Word 输出之间的行为可能不同；对 PDF 有效的方法可能对 Word 无效。此处的讨论适用于 PDF 输出，未针对 Word 输出进行测试。

## 4.2.1. 打印样式的怪癖

Flare 在打印中使用 CSS 存在一些小而烦人的怪癖。以下是需要注意的几点：

### 4.2.1.1. 空格

在 PDF 输出中，Flare 会在某些意外位置保留空白字符——例如，在非 *verbatim* 标记内。这可能导致空白字符出现在书签或跨越多行的表格列中。要修复此问题，需要从源文件中删除多余的空格。

## 4.2.1.2. 标记和编号

专有的 Flare `mc-auto-number-format` 属性出现在 `<h1>` 标记上，用于添加或隐藏标签和编号。例如，您可以在章标题中添加“Chapter”一词和章节编号。

## 4.2.1.3. 有序列表编号

在 Flare 打印输出中，有序列表的编号与 HTML 中的工作方式不同。在 HTML 中，您在 <ol> 标记上设置 type 属性。这在 Flare HTML 输出中按预期工作。但是，对于打印输出，Flare 使用内联 CSS。从 Flare 界面，您使用 Format 菜单选项下的 List 选项创建编号列表。执行此操作时，Flare 为 <ol> 标记创建内联 style 属性，例如：

```css
style="list-style-type: lower-alpha;"
```

如果没有内联样式，有序列表编号默认为十进制，无论 type 属性的值如何。将 <ol> 标记的样式定义添加到 CSS 文件中（如下所示）也无效：

```css
ol[type="a"] {
 list-style-type: lower-alpha;
}
```

第 5.3 节“设置 <ol> 标记样式”包含一个向 <ol> 标记添加内联 CSS 样式的脚本。

## 4.2.1.4. 字体

要在 HTML 输出中使用非标准字体，需要将字体文件复制到项目中，并以以下方式从样式表中引用它们：

```css
@font-face {
 url('fonts/myfont.ttf') format('truetype');
}
body {
 font-family: myfont;
}
```

对于打印输出，需要将任何非标准字体复制到 Windows 字体目录中。

[4] Flare 12 允许在主题中同时拥有主样式表和本地样式表，但 Flare 11 不允许这样做；您只能二选一。

## 为导入做准备

获得有效的 XHTML 文件后，需要为其导入做准备。接下来的三章介绍如何预处理文件，以使导入过程尽可能清晰。

- 第 5 章“预处理”概述了整个过程，并涵盖多个清理任务。
- 第 6 章“目录”介绍如何为文件创建 Flare TOC 并将 HTML TOC 转换为导入格式。
- 第 7 章“术语表”介绍如何创建 Flare 术语表。

## 第 5 章 预处理

拥有有效的 XHTML 文件是将内容导入 Flare 的第一步。但是，在导入文件之前，您应该执行多项任务。以下是我预处理导入文件所采取的步骤列表。

- 根据需要应用本章中描述的流程来清理 HTML。
- 创建 Flare TOC 文件（扩展名 .fltoc）。如果您有分块的 HTML 文件，您无疑已经有了 ToC。Flare 使用不同的导航机制，因此您不需要 HTML ToC，但您可能能够将 HTML ToC 转换为 Flare TOC（参见第 6 章）。
- 创建 Flare 术语表文件（扩展名为 .flglo 的文件）和术语表主题文件。与目录一样，HTML 术语表文件与 Flare 术语表不同。但是，您可以从 HTML 术语表创建 Flare 术语表（参见第 7 章）。
- 通过向源锚添加 name 属性来创建 Flare 书签。参见第 5.5 节“添加书签”。
- 为您计划使用 CSS 设置样式的表格和其他元素添加 class 属性。这有助于避免与 Flare CSS 冲突。参见第 5.1 节“避免类冲突”
- 移除指向 CSS 和 JavaScript 文件的链接。参见第 5.4 节“移除资源链接”
- 创建一个目录（可包含可选子目录），并将要导入的所有主题文件放入该目录中。
- 将 Flare XML 文件（例如 TOC 文件）放在单独的目录中。
- 移除不想导入的任何 HTML 文件，包括原始 HTML 术语表文件（除非您打算将其用于打印输出）和原始 HTML ToC 文件。

### 5.1. 避免类冲突

Flare 大量使用表格和 CSS，您很容易创建与 Flare 已创建的规则冲突的 CSS 规则。您不希望在表格样式问题上与 Flare 发生冲突。您可以通过为所有表格添加 class 属性，然后仅为该类的表格创建样式来避免对抗。

示例 5.1 包含一个执行此操作的脚本。如果在不传递任何参数的情况下调用该脚本，它会为尚未具有 class 属性的任何表格添加 class 属性。

### 示例 5.1 – 设置元素 class 的脚本

```php
<?php
/**
```



```php
* Set class attribute for elements so they can be styled separately
* © 2017 Moneris Solutions Corporation, CC-BY-NC-SA 4.0
* @param string $argv[1] Element if not "table"
*/
if ($argc == 1){
    $tag = "table";
} else {
    $tag = $argv[1];
}
//find all HTML files in the current directory
foreach (glob("*.{xhtml,html,htm}", GLOB_BRACE) as $file){
    $d = new DOMDocument();
    $d->load($file);
    $xpath = new DOMXPath($d);
    $ns = $d->documentElement->namespaceURI;
    if($ns){
        $xpath->registerNamespace("ns", $ns);
        $query = "//" . $tag . "[not(@class)]";
    } else {
        $query = "//" . $tag . "[not(@class)]";
    }
    $elements = $xpath->query($query);
    if($elements->item(0)){
        foreach ($elements as $node) {
            //create attribute
            $node->setAttribute("class", "my".$tag);
        }
    }
    $d->save($file);
}
?>
```

- 1. 如果不传递参数，此函数会为任何尚未具有 class 属性的 table 创建一个值为 mytable 的 class 属性。

- 2. 此查询会查找所有没有 class 属性的 $tag 元素。

- 3. 此代码会添加一个 class 属性，其值为“my”与标签名拼接而成。此类 table 的 CSS 声明块为：table.mytable { ... }。此作用域内的样式仅适用于 class="mytable" 的 table。要为该 table 中的行、标题和列设置样式，请使用此 CSS 声明 table.mytable th, tr, td { ... }。

您也可以使用此脚本为其他元素添加 class 属性。只需将标签名作为参数传递。例如，要为任何尚未具有 class 属性的 <div> 标签添加值为 mydiv 的 class 属性，请使用以下命令：

```
php /path/to/function_name.php div
```

### 5.2. HTML <title> 标签

在 XHTML 中，每个页面的 <head> 中都必须包含一个 <title> 元素。<title> 的用途如下：

- 搜索引擎会对该文本赋予更高权重
- 浏览器在创建书签时会使用该文本
- 浏览器在标签页中也会使用该文本

Flare 不要求导入的 HTML 文件中包含 <title> 元素。如果您的 HTML 文件中缺少此元素，Flare 在生成 HTML 输出时会使用顶级标题中的文本创建一个 <title> 标签。但是，如果您的 HTML 文件中有 <title> 元素，Flare 会以下列方式使用该文本，这既影响使用 Flare 创建内容的读者，也影响使用 Flare 创建内容的内容创建者：

- 作为 Flare 内部搜索引擎返回的项目的标题（影响读者）
- 作为 Flare TOC 编辑器显示的 ToC 条目的标题（影响内容创建者）

当标题和标题标签不一致时，读者和内容创建者都可能感到困惑。对于读者来说，困惑源于 Flare 的内部搜索功能在搜索结果列表中使用 <title> 标签，但当读者点击该搜索结果时，目标页面上的标题是该页面的第一个标题。在导入之前，请确保标题和 <title> 标签中的文本表达了您想要表达的内容，并且两者之间没有不一致。

### 注意

如果您使用的是 Flare 2017，可以通过使用系统变量使标题和 ToC 条目标签保持同步，从而减少内容创建者的困惑。有关更多信息，请参见第 6.3 节，“Flare 2017 中的 ToC 和系统变量”。

对于内容创建者来说，与标题不同的 ToC 条目同样令人困惑。人们期望 ToC 条目的标题与该主题的标题相同。（第 6 章将详细介绍这一点。）同样，在导入文件之前，比较 <title> 文本和第一个标题中的文本是个好主意，以确保它们相同或至少一致。

避免任何可能不匹配的简单方法是：在导入前从所有 HTML 页面中删除 <title>，并让 Flare 在创建输出时从第一个标题生成 <title>。示例 5.2 中的脚本会从当前目录的所有文件中删除 <title> 标签。

### 示例 5.2 – 删除 <title> 元素的脚本

```php
<?php
/**
 * Remove the <title> from all files in the current directory
 * © 2017 Moneris Solutions Corporation, CC-BY-NC-SA 4.0
 **/
foreach (glob("*.{html, xhtml, htm}", GLOB_BRACE) as $file) {
    $d = new DOMDocument();
    $d->load($file);
    $xp = new DOMXPath($d);
    $ns = $d->documentElement->namespaceURI;
    if ($ns) {
        $xp->registerNamespace("ns", $ns);
        //find all anchors
        $elements = $xp->query('//ns:title');
    } else {
        $elements = $xp->query('//title');
    }
    if($elements->item(0)) {
        foreach ($elements as $title) {
            $title->parentNode->removeChild($title);
        }
    }
    $d->save($file);
}
?>
```

虽然保持 `<title>` 元素和第一个标题一致通常是一种良好的做法，但两者可能存在差异的原因。例如，外部搜索引擎会查看 `<title>`，您（或 SEO 专家）可能希望它与标题不同以提高可见性。

无论您希望 `<title>` 和第一个标题相同还是不同，以及是否在导入前删除 `<title>` 元素，均由您决定。但是，如果您决定保留 `<title>` 元素，可能会发现第 11.2 节“改进搜索结果”中的脚本很有用。该脚本会检查目录中的所有文件，查看 <title> 和第一个标题是否匹配，并创建一个列出差异的 HTML 文件。

### 5.3. 设置 <ol> 标签的样式

如第 2 章第 4.2 节“CSS 与打印”中所述，<ol> 标签的 type 属性对 PDF 输出没有影响——无论该属性的值如何，所有列表都被视为十进制列表。示例 5.3 中的脚本通过为列表设置内联 CSS 来绕过此问题，这正是 Flare 界面在这种情况下所做的操作。该脚本将此更改应用于当前目录中的所有 HTML 文件。

### 示例 5.3 – 设置 <ol> 样式的脚本

```php
<?php
/**
 * Set style for <ol> with type attribute.
 * (Only inline styles work for PDFs.)
 * © 2017 Moneris Solutions Corporation, CC-BY-NC-SA 4.0
 */
error_reporting(E_ERROR); ①
//find all HTML files in the current directory
foreach (glob("*.{xhtml,html,htm}", GLOB_BRACE) as $file) {
    $changed = false;
    $d = new DOMDocument();
    $d->load($file);
    $xpath = new DOMXPath($d);
    $ns = $d->documentElement->namespaceURI;
    if($ns) {
        $xpath->registerNamespace("ns", $ns);
        $query = "//ns:ol[type and not(@style)]"; ②
    } else {
        $query = "//ol[type and not(@style)]";
    }
    $elements = $xpath->query($query);
    if($elements->item(0)) {
        foreach ($elements as $node) {
            $style = "";
            $type = $node->getAttribute("type");
            switch ($type) {
                case "a":
                    $style = "lower-alpha";
                    break;
                case "A":
                    $style = "upper-alpha";
                    break;
                case "i":
                    $style = "lower-roman";
                    break;
                case "I":
                    $style = "upper-roman";
                    break;
                default:
            }
            if($style != "") {
                $node->setAttribute("style", "list-style-type: " . $style . "");
                $changed = true;
            }
        }
    }
    if ($changed) {
        echo "Saved $file.";
        $d->save($file);
    }
}
?>
```

① 此行会关闭除致命运行时错误外的所有错误报告。如果您在页面中嵌入了 MadCap 标签，这将抑制有关它们的通知。若要调试或查看所有通知，请注释掉此行。

② 此 XPath 查询会查找所有具有 type 属性但缺少 style 属性的 <ol> 标签。

此代码会创建内联 CSS，根据 type 属性的值对有序列表进行样式设置。

### 5.4. 删除资源链接

如第 2 章所述，在 HTML 页面的 <head> 元素中链接到 CSS 文件通常适得其反。如果您使用 Flare 界面导入 HTML 目录，可以选择不导入资源。使用此选项时，Flare 会删除指向 CSS 文件的链接，但也可能删除指向图像文件的链接。示例 5.4 中的脚本会删除指向 CSS 文件的链接，而不会删除指向图像文件的链接。它还可以删除指向 JavaScript 文件的链接。

在包含 HTML 文件的目录中运行示例 5.4 中的脚本。传入参数 js（用于 JavaScript）或 css（用于 CSS）。该脚本将直接对您的文件进行操作。

### 示例 5.4 – 删除文件引用的脚本

```php
<?php
/**
 * Remove style links from the head of every page in the current directory
 * <link rel="stylesheet" type="text/css" ... /> or
 * <script type="text/javascript" ... />
 * @param string $argv[1] Pass either "js" or "css"
 */
$type = $argv[1]; ①
if ($type == "js") {
    $query = "script[@type='text/javascript']"; ②
} elseif ($type == "css") {
    $query = "link[@rel='stylesheet'][@type='text/css']";
} else {
    echo "Pass js or css\n";
    exit(1);
}
//find all HTML files in the current directory
foreach (glob("./*.{xhtml,html,htm}", GLOB_BRACE) as $file) {
    $d = new DOMDocument();
    $d->load($file);
    $xpath = new DOMXPath($d);
    $ns = $d->documentElement->namespaceURI;
    if($ns) {
        $xpath->registerNamespace("ns", $ns);
        $q = "//ns:head/ns:" . $query; ③
    } else {
        $q = "//head/" . $query;
    }
    $elements = $xpath->query($q);
```



```
if($elements->item(0)) {
    foreach ($elements as $node) {
        $parent = $node->parentNode;
        $parent->removeChild($node);
    }
}
$d->save($file);
} ?>
```

- 将 js 或 css 传递给此脚本。要同时删除脚本和 CSS 链接，请运行两次脚本。

- 如果 HTML 文件未为 CSS 或 JavaScript 链接指定 type 属性，则此脚本将无法工作。在这种情况下，请从 XPath 表达式中删除 type 属性。

- 此 XPath 表达式查找 <head> 中的 <script> 或 <link> 标签。

- 此行删除对 CSS 或 JavaScript 文件的引用。

您仍可通过在项目文件或目标文件中设置 MasterStylesheet 属性来使用已删除链接的 CSS 文件。有关如何执行此操作的说明，请参见第 9.3 节，“资源文件”。

### 5.5. 添加书签

在 HTML5 之前的 HTML 版本中，您可以使用 id 或 name 属性来标识目标锚点。HTML5 不再支持 name 属性，因此所有 HTML5 锚点都使用 id 属性。但是，Flare 锚点（称为书签）必须使用 name 属性进行标识。

### 注意

Flare 交叉引用也要求目标锚点使用 name 属性。此外，内部 Flare 交叉引用使用的源引用格式与 HTML 不同。有关完整讨论和处理此任务的脚本，请参见第 9.5 节，“将内部链接转换为交叉引用”。

您可以通过在 tidy 命令中使用 anchor-as-name 选项来创建充当 Flare 书签的锚点。但是，您并非总是可以使用 tidy – 例如，如果文件包含专有标签，则它将无法工作 – 因此，拥有一个可以创建 name 属性的脚本很有用。示例 5.5 中的脚本查找具有 id 属性但没有 name 属性的目标锚点，并添加 name 属性。

### 示例 5.5 – 创建书签的脚本

```
<?php
/**
 * Create a name attribute for any anchor that has an id but
 * does not have a name.
 * Anchors with ids that do not have hrefs are destination anchors.
 * This script creates a Flare bookmark for use with a Flare xref.
 */
//find all HTML files in the current directory
foreach (glob("*.{xhtml,html,htm}", GLOB_BRACE) as $file) { ①
	$d = new DOMDocument();
	$d->load($file);
	$xpath = new DOMXPath($d);
	//get namespace
	$ns = $d->documentElement->namespaceURI;
	if ($ns) {
		$xpath->registerNamespace("ns", $ns);
		$Elements = $xpath->query("//ns:a[@id and not(@name)]"); ②
	} else {
		$Elements = $xpath->query("//a[@id and not(@name)]");
	}
if ($elements->item(0)) {
	foreach ($elements as $node) {
		$node->setAttribute("name", $node->getAttribute("id")); ③
		$d->save($File);
	}
}
}
?>
```

- ① 选择当前目录中的所有 HTML 文件。

- ② 查找具有 id 属性但没有 name 属性的锚点。

- ③ id 属性必须是唯一的。将 name 属性设置为 id 属性的值可保证其唯一性。

如果您正在创建 PDF 目标，书签也很有用 – 您可以通过设置“在书签窗格中包含非 TOC 书签”选项，在 PDF 阅读器的书签窗格中显示书签。有关更多信息，请参见第 12.3 节，“创建 PDF 目标”。

## 第 6 章 目录

如果您有分块的 HTML 文件，那么您无疑有一个用于导航这些文件的目录（ToC）。Flare 使用不同的导航机制，因此没有理由将 ToC 导入 Flare。但是，如果您的 ToC 使用 HTML 列表（`<ul>`、`<ol>` 或 `<dl>`），您可能能够将该 HTML 列表转换为 _Flare 目录_。这取决于您要导入的文件数量，这可以为您节省大量精力。

Flare 项目通常与书籍不同；它们是一组没有总体结构的主题文件。您可以自由确定将出现哪些元素、出现的顺序以及它们之间的关系。您可以使用 Flare 目录（TOC）文件来完成此操作。

### 注意

我使用缩写 ToC 来指代通用目录，使用全大写缩写 TOC 来指代 Flare 目录文件或 Flare 目录编辑器。

Flare 目录是位于 `Project\TOCs` 目录中的 XML 文件（扩展名 `.fltoc`）。此文件映射不同主题之间的关系 – 它的作用类似于 _DITA 映射_ 文件。[示例 6.1](#) 包含带有嵌套条目的示例 Flare 目录文件。

Flare 目录的根节点 `<CatapultToc>` 包含任意数量的 `<TocEntry>` 标签，这些标签可以包含嵌套的 `<TocEntry>` 标签。`<TocEntry>` 标签的 `Link` 属性可以指向 HTML 页面、页面上的锚点或另一个 TOC 文件。在此示例中，`BreakType` 属性设置为 `chapter`，这告诉 Flare 在打印输出前强制在此页面之前分页。

### 示例 6.1 – 带有嵌套条目的 Flare 目录

```
<?xml version="1.0"?>
<CatapultToc Version="1">
  <TocEntry Title="Page One" Link="/Content/one.htm" BreakType="chapter"/>
  <TocEntry Title="Page Two" Link="/Content/second.htm" BreakType="chapter"/>
  <TocEntry Title="Page Three" Link="/Content/third.htm" BreakType="chapter"/>
  <TocEntry Title="Table One" Link="/Content/table1.htm"/>
  <TocEntry Title="Table Two" Link="/Content/table2.htm"/>
</TocEntry>
<TocEntry Title="Page Four" Link="/Content/fourth.htm" BreakType="chapter"/>
</CatapultToc>
```

### 注意

示例 6.1 未显示 Flare 目录文件的所有可能属性。与其他 Flare 专有 XML 文件一样，Flare 文档仅对此文件类型进行了简要提及。要探索此及其他 Flare XML 文件的结构，请使用 GUI 设置属性，然后检查生成的 XML 文件。表 B.1，“Flare XML 文件”列出了 Flare XML 文件及其扩展名。

### <TocEntry> 元素的打印属性

以下是 <TocEntry> 标签的一些与打印相关的属性：

- StartSection
- PageNumberReset
- SectionNumberReset
- VolumeNumberReset
- ChapterNumberReset
- PageLayout

分配给 Title 属性的值取决于您如何创建 <TocEntry>。

- 对于 Flare 2017 之前的版本，当您使用 TOC 编辑器中的拖放界面将主题添加到 Flare 目录时，Flare 将根据以下规则向 Title 属性分配值：
  1. 如果存在 <title> 标签且带有文本节点，Flare 将使用此文本值。
  2. 在没有 <title> 标签的情况下，Flare 将使用第一个标题标签处的文本节点。
  3. 作为最后的手段，Flare 使用不带扩展名的文件名。

Flare 将 Title 属性的值用作该主题的用户界面标签。在 Flare 2017 中拖放主题时，系统变量用作 Title 属性，这使得保持 TOC 编辑器和主题文件同步变得更加容易。有关此功能的详细信息，请参见第 6.3 节，“Flare 2017 中的 TOC 和系统变量”。

- 当您将 HTML 文件导入新项目时，Flare 会创建一个默认 TOC，按字母顺序列出所有导入的文件，并将每个条目的 Title 属性值设置为文件名（不带扩展名）。Flare 2017 中此行为没有变化。

Flare 在生成 HTML 输出时，将 Title 属性的值用作导航窗格中的链接文本（生成 PDF 书签或 Word 导航时除外）。了解 Flare 生成链接文本的方式可以帮助您为此属性选择最佳值。

### 注意

当 <TocEntry> 指向页面内的锚点时，该目标锚点必须由 name 属性而非 id 属性标识。有关此主题的更多信息，请参见第 5.5 节，“添加书签”。

您还可以将 `<TocEntry>` Link 属性指向另一个 TOC 文件。如果您分批导入文件，这会很有用。假设您正在按章导入一本书。如果您在导入之前为章节创建了 TOC，则可以将每个新章节 TOC 添加到现有图书 TOC 中。

### 6.1. HTML 目录

对于较小的项目，默认 Flare 目录可能很有用。如果您熟悉文档，可以使用 *TOC 编辑器* 快速重新排列文件，该编辑器允许您拾取文件并将其放置在希望出现的位置。但是，在处理包含许多文件的大型项目时，手动拖放文件以创建 TOC 既乏味又容易出错。此外，您可能希望更改与每个 Toc 条目关联的 `Title` 属性。自动化创建 Flare 目录文件可以提高准确性并节省时间。

如果要导入的 HTML 文件已有目录，则可以使用该 ToC 来自动化创建 Flare 目录。[示例 6.2](#) 包含 [示例 6.1](#) 中所示 Flare 目录的 HTML 版本。

### 示例 6.2 – HTML `<ul>` 目录

```
<ul class="toc">
<li><a href="index.html">Page One</a></li>
<li><a href="second.html">Page Two</a></li>
<li><a href="third.html">Page Three</a></li>
<ul>
    <li><a href="table1.html">Table One</a></li>
    <li><a href="table2.html">Table Two</a></li>
</ul>
</li>
<li><a href="fourth.html">Page Four</a></li>
</ul>
```

`<ul>` 标签包装整个 ToC，每个 `<li>` 标签是一个 ToC 条目。嵌套的 `<ul>` 标签用于嵌套 ToC 条目。[示例 6.2](#) 和 [示例 6.1](#) 之间的相似之处使得创建将 HTML ToC 转换为 Flare 目录的脚本变得简单。

有序列表（`<ol>`）也常用于 HTML 目录。国际数字出版论坛（IDPF）在其 [EPUB 3 无障碍指南](#) 中推荐使用它们，该指南包含使用 `<ol>` 标签但否则与 [示例 6.2](#) 中的 ToC 类似的 ToC。较少见的是，您可能会发现使用定义列表（`<dl>`）的 ToC。

如果您有使用 `<ul>`、`<ol>` 或 `<dl>` 标签（或其组合）的现有 HTML ToC，则可以使用 [示例 6.3](#) 中的脚本来创建 Flare 目录。如果您没有现有 HTML ToC，或者 Flare 创建的默认 TOC 文件不合适，则您


可能会发现示例 9.1“用于从文件列表生成 Flare TOC 的脚本”很有用。此脚本创建与默认 TOC 类似的 TOC，但它使用标题标签作为 TOC 标题。

### 6.2. 从 HTML ToC 创建 Flare TOC

示例 6.3 中的脚本从 HTML ToC 创建一个 Flare TOC 文件（例如示例 6.2 中所示的 ToC）。它也适用于使用 <ol> 标签或 <dl> 标签创建的 ToC。该脚本接受一个参数：包含 ToC 的文件名。

此脚本使用文件中找到的第一个列表创建 Flare TOC。它会忽略列表外的任何内容。该脚本可以处理任何列表类型、任意深度的嵌套列表，子列表也可以是任何类型；它们不需要与外部列表的类型匹配。

示例 6.3 – 创建 Flare TOC 的脚本

```php
<?php
/**
* Convert HTML ToC to Flare ToC.
* Your TOC can be an ordered, unordered, or data list.
* @param string $argv[1] File with the TOC list
*/
if ($argc != 2) {
echo "Incorrect number of parameters.";
exit(1);
}
$source = $argv[1]; // file with the toc
$filename = "myimport.fltoc";
$doc = new DOMDocument();
$doc->load($source);
$new_doc = new DOMDocument();
$new_doc->formatOutput = true;
makeRoot($new_doc);
$xpath = new DOMXPath($doc);
$ns = $doc->documentElement->namespaceURI;
if($ns) {
//check for all list types
$xpath->registerNamespace("ns", $ns);
$elements = $xpath->query("/*[self::ns:ul or self::ns:ol or self::ns:dl]");
} else {
$elements = $xpath->query("/*[self::ul or self::ol or self::dl]");
}
//only the first element is of interest
$node = $elements->item(0);
if (! $node) {
exit("ToC element not found.");
}
createFlareXML($node, $new_doc, $new_doc->documentElement);
$new_doc->save($filename);
//end main
}

/**
 * Create the root node of the Flare
 * document.
 * @param DOMDocument $new_doc The new TOC file
 */
function makeRoot($new_doc) {
    //create document with CaptulpToc root
    $root = $new_doc->createElement('CaptulpToc');
    //create root node
    $root->setAttribute("Version","1");
    $new_doc->appendChild($root);
    return;
}

/**
 * Convert to a Flare TOC. The list type of
 * the HTML must be ul, ol or dl.
 * Invoke recursively.
 * @param DOMNode $node The current HTML node
 * @param DOMDocument $new_doc The Flare HTML TOC XML file
 * @param DOMNode $parent Where to attach new nodes
 */
function createFlareXML($node, $new_doc, $parent){
    foreach ($node->childNodes as $n) {
        $type = $n->nodeName;
        switch ($type) {
            case "dl":
            case "ul":
            case "ol":
                //must be a sublevel so reset parent
                $p = $parent->lastChild;
                createFlareXML($n, $new_doc, $p);
                break;

            case "a":
                //where all the info is
                $href = $n->getAttribute("href");
                $title = trim($n->nodeValue);
                $entry = $new_doc->createElement('TocEntry');
                //set attributes
                $entry->setAttribute("Title", $title );
                //use getcwd() for current directory
                $dir = basename(getcwd());
                $entry->setAttribute("Link", "/Content/$dir/" . $href );
                if($parent == $new_doc->documentElement) {
                    $entry->setAttribute("BreakType", "chapter" );
                }
                //append new node
                $parent->appendChild($entry);
                break;

            default: //just call again for other tags
                if($n->hasChildNodes()) {
                    createFlareXML($n, $new_doc, $parent);
                }
        }
    }
}
?>
```

- 1. 检查参数的数量。第一个参数 ($argv[0]) 始终是包含脚本的文件名，因此您需要检查两个参数，而不是一个。

- 2. 此参数是包含 ToC 的文件的名称。未验证此参数，因此如果参数不正确，此脚本将失败。

- 3. createFlareXML 函数执行所有工作。首次调用时，参数为：ToC 的顶级 HTML 节点、表示正在创建的 Flare TOC 文件的新创建的文档对象模型 (DOM) 文档，以及 DOM 中的根节点，它将作为 TOC 条目的父节点。

- 4. 最初，父节点是新文档的根节点。当函数遇到任何类型的嵌套列表时，它会重置父节点并递归调用自身。

- 5. 当函数遇到 <a> 标签时，它会创建一个 <TocEntry> 并从 href 属性复制 URL。该脚本假设输入文件是独立的 ToC，并且所有引用都指向其他文件。因此，指向与 ToC 位于同一文件中的锚点的引用将不起作用。

- 6. <a> 标签的文本将成为 TOC 条目的 Title。如果此文本包含标题以外的信息 – 例如元素类型和编号，如第 6 章 – 则您可能希望在运行此脚本之前删除此类标识符。如果您使用的是 Flare 2017，可以通过将 Title 属性设置为系统变量而非文本值来完全避免此问题（有关详细信息，请参阅第 6.3 节“Flare 2017 中的 TOC 和系统变量”）。

- 7. 此行确定运行此脚本所在目录的名称。将 HTML 目录导入 Flare 时，Flare 会将该目录作为 Content 下的子目录复制。以下行基于以下假设生成 Link 属性：您的文件位于该子目录中，并且您在那里运行脚本。

- 8. 如果您计划创建打印输出，则对于父节点为根节点的 TOC 条目，将 `BreakType` 属性设置为 `chapter` 很有用。此类标识的条目将始终在新页面上开始。如果您不创建打印输出，此属性不会造成任何危害。

- 9. 忽略其他节点并递归调用函数，除非当前节点没有子节点。例如，如果您的 `<a>` 标签包装在 `<span>` 标签中，则 `<span>` 标签将在此处的默认情况中被捕获并忽略。

此脚本将输出放置在运行脚本的目录中名为 `myimport.fltoc` 的文件中。将文件传输到 Flare 项目时，请将此文件复制到 `Project\TOCs` 目录（有关详细信息，请参阅第 9.1 节“更新 TOC 文件”）。

### 警告

如果任何 TOC 条目指向使用 `id` 属性而非 `name` 属性的锚点，则它们将不起作用。要解决此问题，请参阅第 5.5 节“添加书签”。

### 6.3. Flare 2017 中的 TOC 和系统变量

在 Flare 2017 中添加的功能中，“主题标题与 TOC 条目同步”对本书最为重要。此功能允许您使用系统变量设置 TOC 条目的标签。这会自动将主题的标题或标题与 TOC 编辑器中的描述同步。在 Flare 2017 之前，如果您更改了主题的标题或标题，并且希望两者匹配，则必须在 TOC 编辑器中手动更改标签。

#### 6.3.1. 将 TOC 条目设置为系统变量

Flare TOC 编辑器中显示的主题描述由该主题属性窗口中的标签字段值确定。要设置该值，请打开 TOC 编辑器并双击要更改的主题。您应该会看到类似图 6.1 的内容：

图 6.1 – 设置标签属性

![](img/778bbca9afe8715a0e53d695f3ecc4ce_53_0.png)

您可以将此值设置为字符串或变量。要将其设置为变量，请单击标签文本框右侧的图标。这将打开一个显示系统变量的窗口。您可以选择任何系统变量，但在此上下文中有意义的变量如下：

- LinkedTitle: `<title>` 元素的值
- LinkedHeader: 主题文件中的顶级标题
- LinkedFile: 主题文件名

如果将标签设置为变量 `LinkedTitle`，Flare 使用与将主题拖放到 TOC 时相同的过程来分配值。也就是说，如果 `<head>` 中存在 `<title>` 标签，Flare 将使用该值。如果不存在，它将使用第一个顶级标题的值。如果既没有标题也没有 `<title>`，Flare 将使用不带扩展名的文件名。在早期版本中，一旦设置了初始值，您就必须手动更改它；使用 Flare 2017 时，当您将标签设置为系统变量时，Flare 每次显示标签时都会重新计算该值。

如果将标签设置为变量 `LinkedHeader`，Flare 将使用主题中第一个标题标签的值。如果没有标题标签，Flare 将使用不带扩展名的文件名。

由于主题的标题不易查看，并且主题通常没有 `<title>`，我建议使用 `LinkedHeader` 变量。将标签设置为该变量可让 Flare 用户轻松将 TOC 条目与相应的主题文件匹配。

要直接在 `.fltoc` 文件的 `<TocEntry>` 标签中使用此功能，请按示例 6.4 所示设置 `Title` 属性：

示例 6.4 – 使用变量设置 `<TocEntry>` 的 `Title` 属性

```
<TocEntry
    Title="[%=System.LinkedHeader%]"
    Link="/Content/intro.htm"
    BreakType="chapter"
    PageNumberReset="reset"
    ...
    PageNumberFormat="decimal" />
```

您可能希望调整任何创建 `.fltoc` 文件的脚本（例如示例 6.3），以使用此功能。

### 6.4. 使用 xmllint 验证 TOC 文件

您可以从 Flare 界面验证 Flare TOC 文件（有关详细信息，请参阅第 9.6.1 节“使用项目分析”），脚本将告知您输入的 HTML ToC 文件是否有效。



你还可以将输入 HTML 文件中 `<li>` 标签的数量与输出 Flare TOC 文件中 `<TocEntry>` 标签的数量进行比较。以下两个命令可以实现这一点：

```
xmllint --html --xpath 'count(//li)' toc.html
xmllint --xpath 'count(//TocEntry)' myimport.fltoc
```

两个值应相等。这不是一项确定性测试，但你至少可以确定 Flare TOC 文件中包含正确数量的条目。如果包含 ToC 的 HTML 文件没有其他内容，在确定拥有有效的 Flare TOC 后，可以将其删除。

## 第 7 章 术语表

Flare 术语表文件是扩展名为 .flglo 的 XML 文件。Flare 将术语表文件保存在项目目录下的 Glossaries 目录中。Flare 通常将术语表条目显示为侧边栏。你可以为内容正文中的术语表条目设置样式，使其易于识别，并可以链接到定义。术语表条目可以是简单的纯文本条目，也可以是独立的完整主题文件。

示例 7.1 中的示例 Flare 术语表文件展示了两种不同类型的术语表条目。第一个 <GlossaryEntry> 具有一个 <Definition> 标签，其中包含术语的文本定义。第二个 <GlossaryEntry> 具有一个 <Definition> 标签，该标签链接到包含定义的另一个文件。这两种类型分别称为纯文本定义和链接定义。

## 示例 7.1 – Flare 术语表文件

```
<?xml version="1.0" encoding="utf-8"?>
<CatapultGlossary>
<GlossaryEntry TermClass="Popup" Stem="True"
IgnoreCase="true" SortAs="term"
glossTerm="myglossary.Term0">
<Terms>
<Term>term</Term>
</Terms>
<Definition Link="">
The plain text term definition goes here.
</Definition>
</GlossaryEntry>
<GlossaryEntry TermClass="Popup" Stem="True"
IgnoreCase="true"
glossTerm="myglossary.Term2">
<Terms>
<Term>Another Term</Term>
</Terms>
<Definition>
Link="/Content/gloss/AnotherTerm.htm"
</Definition>
</GlossaryEntry>
</CatapultGlossary>
```

<GlossaryEntry> 标签上的 TermClass 属性决定条目的行为方式。此属性的值如下：

- **弹出式：** 在弹出窗口中打开定义（默认）
- **展开式：** 在术语位置展开定义
- **超链接：** 用定义替换当前窗格

如果未为 TermClass 属性分配值，则它默认为 Popup。其他两个值受定义类型限制。链接定义不能具有 Expanding 值，纯文本定义不能具有 Hyperlink 值。

GlossaryEntry 标签的 SortAs 属性使得可以按术语本身以外的值对术语表术语进行排序。例如，你可能希望按缩写对条目进行排序，或者条目可能以下划线等非字母数字字符开头。在示例 7.1 中，术语是 _术语_，SortAs 属性的值为 term。如果存在 SortAs 属性，Flare 在对条目进行排序时将使用其值。SortAs 属性是在 Flare 12 中添加的。

glossTerm 属性是在 Flare 12 中添加的，它充当唯一标识符，很像数据库表中的主键。以前，唯一的标识符是 <Term> 标签中找到的文本节点，这意味着文本中对术语表术语的引用必须与 <Term> 标签的值完全匹配。因为现在指向术语表的链接使用此唯一标识符，所以链接的文本可以是任意内容。例如，只要 glossTerm 属性设置正确，你就可以使用以下文本引用术语 bookmark 的术语表条目：

- Bookmark
- bookmarks
- bookmarking
- 犬耳页

Flare 可以通过将文本与术语匹配来生成对术语表术语的引用。Stem 和 IgnoreCase 属性告诉 Flare 在生成引用时是否包含变体。例如，如果你已定义术语 bookmark 并在目标编辑器中选择了“转换术语的所有出现”单选按钮，Flare 将把 Bookmark、bookmarks 和 bookmarking 链接到术语表中的术语 bookmark。当然，术语 dog-eared page 不会被链接。

Flare 术语表实现相当稳健，能够容纳长条目和短条目非常有用。然而，仍存在一些不足之处。例如，如果混合使用链接和纯文本术语表条目并生成三窗格 HTML 目标，当你单击术语表侧边栏中的条目时，链接术语表条目将在主面板中打开，而纯文本条目将在侧边栏中原地展开。

如果希望术语表条目行为统一，则需要将术语表条目创建为一种类型。纯文本术语表条目可能适用于简单的术语表项目，但定义通常需要多个段落，并且还需要能够使用 HTML 标签——例如，你可能需要使用 <ul> 标签来创建列表。

为所有条目使用术语表主题似乎是最佳解决方案。然而，链接条目存在一个严重缺陷。Flare 不支持打印输出的链接术语表条目。

对于 HTML 目标，你可以从项目组织器窗口中包含术语表文件：选择所需目标，选择术语表选项卡，然后单击所需术语表或术语表旁边的复选框。你还必须更改皮肤属性，以确保术语表会出现在输出中。在皮肤编辑器中，通过在常规选项卡的功能框架下选择要使用的术语表来执行此操作。

将术语表添加到打印输出的过程类似，但你还必须将术语表代理添加到希望术语表出现的主题文件中。Flare 代理是你插入内容中的 XML 标签，用于标识自动生成的内容（如目录、索引或术语表）应出现的位置。Flare 在生成目标时解析代理。

话虽如此，术语表代理仍不尽理想。当将术语表代理与打印输出一起使用时，Flare 仅使用纯文本术语表条目；它会完全忽略链接条目。乍一看，纯文本条目和链接条目都不行。

本章展示了如何为打印输出创建避免这些问题的术语表；它还展示了如何自动执行以下任务：

- 将 HTML 术语表转换为一系列可导入的 Flare 术语表主题。
- 将 HTML 术语表页面转换为 Flare 术语表文件（文件扩展名 .flglo）。
- 将 HTML 术语表超链接转换为 Flare `<MadCap:glossaryTerm>` 标签。

如果你有一个使用单一定义列表（`<dl>`）的 HTML 术语表，可以使用本章中的所有脚本。如果不是，你仍然可以创建用于打印输出的术语表，并将术语表超链接转换为 `<MadCap:glossaryTerm>` 标签。

## 注意

除示例 7.4 外，本章中介绍的脚本特定于 Flare 12，且无法与 Flare 11 一起使用。附录 C，Flare 11 版本的术语表脚本，描述了 Flare 11 术语表与 Flare 12 术语表的区别，并包含这些脚本的 Flare 11 版本。

### 7.1. HTML 术语表

创建 HTML 术语表最常见的方法是使用 `<dl>` 列表，将术语表术语包裹在 `<dt>` 标签内，将定义放在 `<dd>` 标签内。示例 7.2 包含此类 HTML 术语表的示例：

## 示例 7.2 — HTML 术语表

```
<dl class="glossary">
<dt>
<a name="glossary.entities"/></a>
<span class="glossterm">entities</span>
</dt>
<dd class="glossdef">
<p>
Entities are typically used to represent characters that are not
available from the keyboard but they can also act as macros for
arbitrary sequences of characters. Within Flare you can use
variables to replace entities that function as macros.
</p>
</dd>
...
<dt>
<a name="gloss.xpath"/></a>
<span class="glossterm">XPath</span>
</dt>
<dd class="glossdef">
<p>
XPath is a language that is part of <em class="glossterm">Extensible Stylesheet Language Transformations</em>. It uses path
expressions to locate information within an XML document. Many
of the scripts in this book use XPATH expressions.
</p>
</dd>
</dl>
```

示例 7.2 包含一个 <dl> 列表，每个术语表术语均由 <dt> 标签标识。术语定义出现在 <dd> 标签内。每个术语表术语包含一个锚（<a> 标签）和 <dt> 标签内的 <span> 标签。脚本会忽略锚标签，但会使用 <span> 标签的内容。

### 7.2. 创建术语表主题

示例 7.4 中的脚本会为类似示例 7.2 结构的 HTML 术语表中定义的每个术语创建一个单独的主题文件。它会从每个 <dt> 及其匹配的 <dd> 标签创建一个单独的 HTML 术语表主题文件。例如，对于示例 7.2 中显示的第一个条目，该脚本将创建一个名为 entities.html 的 HTML 文件（参见示例 7.3），用于定义术语 entities。<h1> 标签的值为 entities，术语定义将取自 <dd> 标签的内容。每个 <dt> 只能有一个 <dd>，但可以在该标签内包含任意数量的块级标签。你还可以包含没有标记的文本。

## 示例 7.3 – 由示例 7.4 中的脚本创建的术语表主题文件

```
<?xml version="1.0" encoding="utf-8"?>
<html xmlns="http://www.w3.org/1999/xhtml"
xmlns:MadCap="http://www.madcapsoftware.com/Schemas/MadCap.xsd">
<head>
<title>entities</title>
</head>
<body>
<h1 class="no_number">entities</h1>
```

<p>
实体通常用于表示键盘上不可用的字符，但也可作为任意字符序列的宏。在 Flare 中，您可以使用变量来替代充当宏的实体。
</p>
</body>
</html>

在包含要导入的文件的目录中运行此脚本，并将 HTML 术语表文件名作为参数传入。

## 示例 7.4 – 创建术语表主题的脚本

```php
<?php
/**
 * Turn the glossary HTML file into a series of
 * separate topic files. Store these files in the
 * gloss_topics directory.
 *
 * @copyright 2017 MadCap Solutions Corporation, CC-BY-NC-SA 4.0
 * @param string $argv[1] The glossary file name
 *
 */
$source = $argv[1];
if (!file_exists("gloss_entries")) {
    exec("mkdir gloss_entries");
}
$doc = new DOMDocument();
$doc->load($source);
$query = "//ns:dt";
$elements = getNodes($doc, $query);
//find all titles
$titles_array = Array();
foreach ($elements as $node) {
    //add title to array
    $titles_array[] = trim($node->nodeValue);
}
$query = "//ns:dl/ns:dd";
$nodes = getNodes($doc, $query);
$index = 0;
foreach ($nodes as $node) {
    $new_doc = new DOMDocument();
    $new_doc->formatOutput = true;
    $title = $titles_array[$index];
    //add a style link to the head below if required
    $new_glossary = "<?xml version=\"1.0\" encoding=\"utf-8\"?>
<html xmlns=\"http://www.w3.org/1999/xhtml\"
xmlns:MadCap=\"http://www.madcapsoftware.com/Schemas/MadCap.xsd\">
<head>
<title>$title</title>
</head>
</html>
";
    $new_doc->loadXML($new_glossary);
    $ns = "http://www.w3.org/1999/xhtml";
    $body_node = $new_doc->createElementNS($ns, 'body');
    $new_doc->documentElement->appendChild($body_node);
    //create <h1> from $titles[$index]
    $h = $new_doc->createElement('h1', $titles_array[$index]);
    $h->setAttribute("class", "no_number");
    $body_node->appendChild($h);

    //check for text only
    if ($node->childNodes->length == 1) {
        $p = $new_doc->createElement("p", $node->nodeValue);
        $body_node->appendChild($p);
    } else {
        foreach ($node->childNodes as $sn) {
            $import = $new_doc->importNode($sn, true);
            $body_node->appendChild($import);
        }
    }

    //clean file name
    $pattern = "/([\\/\\\\s_~;:\(\)\\\\\\\\.])/";
    $value = preg_replace($pattern, "", $titles_array[$index]);
    $value = strtolower($value);
    $new_doc->save("gloss_entries/$value" . ".html");
    $index++;
}

/**
 * Execute query and return node list
 * @param DOMDocument $doc   The DOMDocument
 * @param string      $query The query to execute
 * @return DOMNodeList
 */
function getNodes($doc, $query) {
    $xpath = new DOMXPath($doc);
    $ns = $doc->documentElement->namespaceURI;
    if ($ns) {
        $xpath->registerNamespace("ns", $ns);
    } else {
        //remove "ns:"
        $query = str_replace("ns:", "", $query);
    }
    $nodes = $xpath->query($query);
    return $nodes;
}
?>
```

- ① 将 HTML 术语表文件名作为参数传入。
- ② 此行创建一个名为 gloss_entries 的目录，用于存放主题文件。
- ③ 此 XPath 表达式捕获术语表术语。命名空间前缀 (ns:) 是否被 getNodes 函数使用或丢弃，取决于输入是否包含命名空间前缀。
- 4 此数组将存储术语表术语。
- 5 此 XPath 表达式捕获术语定义。
- 6 为当前术语表术语创建主题页面。必须包含 XML 声明，但无需定义 MadCap 命名空间；如果不存在，Flare 会自动添加。
- 7 如果只有一个子节点，则它必须是文本节点，因此请将其包装在 <p> 标签中。否则，按原样追加内容。
- 8 通过从术语中删除空格和不需要的字符并添加目录名来创建文件名：gloss_terms。

在包含 HTML 术语表文件的目录中运行此脚本。它会创建一个名为 gloss_terms 的目录，并将各个术语表主题文件放置在该目录中。导入父目录时，将导入此目录。

### 7.3. 创建 Flare 术语表

您可以通过映射 HTML 术语表文件的结构来创建 Flare 术语表文件。示例 7.5 中的脚本会创建一个名为 myglossary.flglo 的 Flare 术语表文件，该文件链接到示例 7.4 创建的主题文件。两个脚本使用相同的 HTML 术语表文件作为输入。

虽然您可以在任何目录中创建主题文件，但为了让 Flare 将其用作术语表主题，这些文件必须位于您计划导入项目的目录中名为 gloss_entries 的子目录中。导入后，路径将为 /Content/dir_name/gloss_entries/，其中 dir_name 是您计划导入的目录名称。该目录可以是任何名称；脚本将使用 getcwd 函数捕获目录名称。示例 7.5 创建主题文件名的方式与示例 7.4 相同，因此术语表引用应与术语表主题文件名匹配。

## 示例 7.5 – 创建 Flare 术语表的脚本

```php
<?php
/**
 * Create a Flare glossary (.flglo) file of
 * links to glossary topics from an HTML
 * <dl>.
 *
 * © 2017 Moneris Solutions Corporation, CC-BY-NC-SA 4.0
 * @param string $argv[1] The HTML glossary file
 */

//get glossary file
$source = $argv[1];
$filename = "myglossary";
$d = new DOMDocument();
$d->load($source);
$xp = new DOMXPath($d);
$ns = $d->documentElement->namespaceURI;
if ($ns) {
    $xp->registerNamespace("ns", $ns);
    // find all dt
    $nodelist = $xp->query('//ns:dt');
} else {
    $nodelist = $xp->query('//dt');
}
if (! $nodelist->item(0)) {
    exit("Element not found.");
}

$flare_doc = makeRoot();
//loop through nodes
$counter = 0;
foreach ($nodelist as $node) {
    $id = $filename . ".Term" . $counter;
    createGlossaryEntry($node, $flare_doc, $id);
    $counter++;
}

$flare_doc->save($filename . ".flglo");
//end main
/**
 * Create a DOMDocument with a root node
 * @return DOMDocument
 */
function makeRoot() {
    $flare_doc = new DOMDocument();
    //create document with CatapultToc root
    $root = $flare_doc->createElement('CatapultGlossary');
    $flare_doc->appendChild($root);
    return $flare_doc;
}

/**
 * Create a glossary entry
 * @param DOMNode $node The <dt> node holding the term
 * @param DOMDocument $flare_doc The new document
 * @param string $id The glossTerm identifier
 */
function createGlossaryEntry($node, $flare_doc, $id) {
    //node is a glossentry
    $glossentry = $flare_doc->createElement('GlossaryEntry');
    //always create popup
    $glossentry->setAttribute("TermClass", "Popup");
    //create Terms
    $terms = $flare_doc->createElement('Terms');
    //get text from node
    $text = trim($node->nodeValue);
    $term = $flare_doc->createElement('Term', $text);
    //add Stem and IgnoreCase
    //$glossentry->setAttribute('Stem', "True");
    //$glossentry->setAttribute('IgnoreCase', "true");
    //unique id for GlossTerm attribute
    $glossentry->setAttribute('glossTerm', $id);
    $terms->appendChild($term);
    $glossentry->appendChild($terms);
    //create definition
    $def = $flare_doc->createElement('Definition');
    //clean file name
    $pattern = "/([^\/\s_~.;:\\(|\)])/";
    $value = preg_replace($pattern, "", $text);
    $value = strtolower($value);
    //get current dir
    $current_dir = basename(getcwd());
    $url = "/Content/$current_dir/gloss_entries/" . $value . ".html";
    $def->setAttribute("Link", $url);
    $glossentry->appendChild($def);
    $flare_doc->documentElement->appendChild($glossentry);
}
?>
```

- 1. 用于选择所有 <dt> 标记的 XPath 表达式。
- 2. 为 glossTerm 属性生成唯一标识符。
- 3. 将输出保存到名为 myglossary.flglo 的术语表文件中。Flare 术语表使用扩展名 .flglo，且必须放置在 Project\Glossaries 目录中。
- 4. 此函数执行所有工作，将每个 <GlossaryEntry> 添加到术语表文件中。
- 5. 此脚本创建 Popup 类型的术语表条目。如果未为 TermClass 分配值，则默认为 Popup。
- 6. Stem 和 IgnoreCase 属性的默认值为 false。取消注释这两行可将其设置为 true。请注意，如果 Stem 设置为 true，则无法将 IgnoreCase 设置为 false。这些属性仅适用于 Flare 12 及更高版本。
- 7. 从文件名中删除空格和其他非字母字符，并添加 .html 扩展名。此代码从示例 7.4 复制而来，以确保文件名匹配。




- 8 获取当前目录的名称。

- 9 假设术语表主题文件是在要导入的目录下的子目录 gloss_entries 中创建，据此构建路径名称。它还会添加 Flare 存放导入内容的目录的名称（Content）。

该脚本创建一个名为 myglossary.flglo 的文件（参见示例 7.6）。将此文件放入 Flare 项目的 Project\Glossaries 目录中（参见图 9.1）。

此脚本创建的术语表文件链接到 Flare 存放导入术语表主题文件的目录中的主题。第 9 章中的第 9.2 节“术语表文件”描述了如何设置术语表。

### 示例 7.6 – 由示例 7.5 中的脚本创建的 Flare 术语表文件

```
<?xml version="1.0"?>
<CatapultGlossary>
<GlossaryEntry TermClass="Popup" glossTerm="myglossary.Term0">
<Terms>
<Term>entities</Term>
</Terms>
<Definition Link="/Content/testfiles/gloss_entries/entities.html"
</GlossaryEntry>
<GlossaryEntry TermClass="Popup" glossTerm="myglossary.Term1">
<Terms>
<Term>XPath</Term>
</Terms>
<Definition Link="/Content/testfiles/gloss_entries/xpath.html" />
</GlossaryEntry>
</CatapultGlossary>
```

### 7.4. 为打印输出创建术语表

如前所述，Flare 在构建打印目标时不会包含链接的术语表主题。如果使用链接主题（如这里所推荐），则打印术语表将为空；如果混合使用链接条目和纯文本条目，则打印术语表将仅包含纯文本主题。这两种情况都不理想。

解决方案是为打印创建单独的术语表文件，并绕过 Flare 的常规术语表处理。然后，要么为打印使用单独的 TOC，要么在术语表中将顶级 <html> 标记的 MadCap:conditions 属性设置为 Default.PrintOnly。这（连同配置正确的目标文件）告诉 Flare 仅在构建打印目标时使用 HTML 术语表。

为准备打印用的单独术语表，你有两种选择。可以使用现有的 HTML 术语表，也可以使用本章前面描述的脚本创建 Flare 术语表 (.flglo) 文件，然后使用示例 7.7 中的脚本生成术语表文件。

如果不打算在将术语表导入 Flare 后对其进行编辑或添加内容，可以直接使用 HTML 术语表进行打印。在这种情况下，你需要的额外准备工作只是为打印创建单独的 TOC 或添加 MadCap:conditions 属性。

但是，如果确实打算对术语表进行更改，请使用示例 7.7 中的脚本生成打印术语表。这样可以让你在一个位置维护术语表。编辑术语表主题文件时，只需再次运行脚本即可更新打印版本。该脚本将纯文本和链接主题条目复制到输出文件中，因此生成的文件包含两种类型条目的完整文本。该脚本还会保留 SortAs 属性的值，并在存在时按此属性排序。

使用此脚本，请执行以下操作：

- 创建 Flare 术语表文件 (.flglo)。示例 7.5 中的脚本构建的 Flare 术语表可与此脚本配合使用。以该文件名作为参数调用脚本。
- 确保所有术语表主题文件都在同一目录中。如果使用示例 7.4 中的脚本创建了术语表主题，则这不会成为问题。
- 从包含术语表主题文件的目录执行脚本。

### 示例 7.7 – 创建打印术语表的脚本

```php
<?php
/**
 * Linked glossary entries can't be output in PDF.
 * This script creates a custom glossary page for PDF
 * output. All glossary topic files must be in the same
 * directory and this script must be executed from that
 * directory. The styles for p.gloss_term and
 * p.gloss_letter are in the page <head>.
 * © 2017 Moneris Solutions Corporation, CC-BY-NC -SA 4.0
 * @param string $argv[1] The path to your flglo file
 */
// flglo file
$source = $argv[1];
//save to current directory
$dest = "print_glossary.html";
$doc = new DOMDocument();
$doc->formatOutput = true;
$doc->load($source);
$xpath = new DOMXPath($doc);
//get all GlossaryEntry nodes
$nodes = $xpath->query("//GlossaryEntry");
//create array of sort value and unique ID
$arr = Array();
foreach ($nodes as $node) {
    $sort = getSortAs($node);
    $arr[$sort] = $node->getAttribute("glossTerm");
}
//order by sort value
ksort($arr, SORT_NATURAL | SORT_FLAG_CASE);
$new_doc = createPage($arr, $doc);
//save file
$new_doc->save($dest);
//end main
/**
 * Sort by term or SortAs
 * @param node DOMNode The node containing the terms
 * @return string
 */
function getSortAs($node) {
    if ($node->hasAttribute("SortAs") &&
        $node->getAttribute("SortAs") != "") {
        return $node->getAttribute("SortAs");
    } else { //get Term
        $term = getNodeValues($node);
    }
    return $term;
}
/**
 * There may be more than one Term
 * so get all the terms.
 * @param node DOMNode The node containing the terms
 * @return string of all Terms
 */
function getNodeValues($node) {
    $Value = "";
    foreach ($node->childNodes as $n) {
        if($n->nodeName=="Terms") {
            foreach($n->childNodes as $t){
                if ($t->nodeName == "Term") {
                    $value .= trim($t->nodeValue) .", ";
                }
            }
        }
    }
    return trim($value, ", ");
}
/**
 * Create new Flare glossary page
 * with styles embedded in the head.
 * @param Array $a GlossTerm (value), Term or SortAs (key)
 * @param DOMDocument $doc The Flare glossary
 */
function createPage($a, $doc) {
    $new_glossary = "<?xml version=\"1.0\" encoding=\"utf-8\"?>
<html xmlns=\"http://www.w3.org/1999/xhtml\"
xmlns:MadCap=\"http://www.madcapsoftware.com/Schemas/MadCap.xsd\"
MadCap:conditions=\"Default.PrintOnly\">
<head>
<title>Glossary</title>
<style type=\"text/css\">
p.gloss_label
{
padding: .25em;
margin-top: .5em;
margin-bottom: .75em;
font-size: 16pt;
background-color: #ddd;
page-break-after: avoid;
}
p.gloss_term
{
font-weight: bold;
page-break-after: avoid;
}
h1.no_number
{
mc-auto-number-format: '';
}
/style>
</head>
</html>
";

//create new DOMDocument for HTML page
$new_doc = new DOMDocument();
$new_doc->loadXML($new_glossary);
$ns = "http://www.w3.org/1999/xhtml";
$body_node = $new_doc->createElementNS($ns,'body');
$new_doc->documentElement->appendChild($body_node);
$header = $new_doc->createElement('h1', "Glossary");
$header->setAttribute("class", "no_number");
$body_node->appendChild($header);
//keep track of previous letter to determine
//when to start a new header
$previous_letter = "";
foreach ($a as $key => $value) {
//look up term & definition based on glossTerm (value)
$glossary_entry_node = getGlossaryEntry($value, $doc);
$term = getNodeValues($glossary_entry_node);
$def = getDefinition($glossary_entry_node);
//get first letter from SortAs/Term
$first_letter = strtolower(substr($key, 0, 1));
if($first_letter != $previous_letter){
//create new p
$letter_p = $new_doc->createElement('p',
strtoupper($first_letter));
//set class attribute
$letter_p->setAttribute("class", "gloss_letter");
//append to body
$body_node->appendChild($letter_p);
$previous_letter = strtolower($first_letter);
}
$term_p = $new_doc->createElement('p', $term);
$term_p->setAttribute("class", "gloss_term");
$body_node->appendChild($term_p);

//now load file and add to the body
termDescription($new_doc, $body_node, $def);
}
return $new_doc;
}
/**
* Use the glossTerm to find Term and Definition
* @param string $glossTerm The glossTerm
* @param DOMDocument $doc DOM of the Flare glossary
* @return DOMNode associated with glossTerm
*/
function getGlossaryEntry($glossTerm, $doc) {
$xpath = new DOMXPath($doc);
$nodes = $xpath->query("//GlossaryEntry[@glossTerm='" . $glossTerm . "']");
//only one node
$n = $nodes->item(0);
return $n;
}
/**
* Iterate over node and return
* definition or link
* @param DOMNode $node Node containing the definition
* @return string (either link or text definition)
*/
function getDefinition($node) {
$definition = "";
foreach($node->childNodes as $n) {
if($n->nodeName == "Definition") {
// link or text
if(trim($n->nodeValue) != "") {
$definition = trim($n->nodeValue);
} else {
$definition = basename($n->getAttribute("Link"));
}
}
}
return $definition;
}
/**
* Build the Description of each term
* The $value parameter has the file name
* or the simple text value.
* @param DOMDocument $new_doc The new HTML document
* @param DOMNode $body_node Append the new term to body
* @param string $value The definition (or link to topic)
*/
function termDescription($new_doc, $body_node, $value) {
//check if value is a file
if (file_exists($value)) {
$d = new DOMDocument();
$d->formatOutput = true;
$d->load($value);
$xp = new DOMXPath($d);
$ns = $d->documentElement->namespaceURI;
if($ns) {
$xp->registerNamespace("ns", $ns);
$nodes = $xp->query("//ns:body");
```



```php
} else {
    $nodes = $xp->query("//body");
}
//get all children of body except header
foreach ($nodes->item(0)->childNodes as $node) {
    if ( !preg_match('/(h[1-3])/', $node->nodeName)) {
        $import = $new_doc->importNode($node, true);
        $body_node->appendChild($import);
    }
}
} else { //plain text, create a <p>
    $pnode = $new_doc->createElement('p', $value);
    $body_node->appendChild($pnode);
}
?>
```

- 1. 唯一的参数是您的 .flglo 术语表文件。该文件可以使用示例 7.5 中的脚本创建，也可以是由 Flare 创建的术语表文件。您可以在导入项目之前或之后运行此脚本。

- 2. 遍历输入文件中的所有 <GlossaryEntry> 标记并创建一个数组。对于每个 <GlossaryEntry>，创建一个数组元素，其中索引是术语，或者如果存在，则是 <GlossaryEntry> 标记上 SortAs 属性的值。每个数组元素的值是与 <GlossaryEntry> 的 glossTerm 属性关联的唯一标识符。

- 3. 对输出进行排序；通常，Flare .flglo 文件没有特定顺序。ksort 函数执行不区分大小写的排序。

- 4. createPage 函数创建术语表页面并完成大部分工作。

- 5. getSortAs 函数返回术语表条目的排序键。如果 SortAs 标记存在且具有非空值，则此函数返回该值。否则，它返回 <Term> 标记的值。

- 6. getNodeValues 函数返回与术语表条目关联的所有术语。

- 7. 将 MadCap:conditions 属性设置为 Default.PrintOnly。此专有属性告诉 Flare 仅针对打印目标包含此文件。有关更多信息，请参见第 10.2.1 节，“条件文本”。

- 6 将此脚本创建的标记/类对的 CSS 嵌入到 <head> 标记中。您可以根据需要进行调整，或删除并将 CSS 嵌入到样式表中。

- 7 将 mc-auto-number-format 设置为空字符串，以确保术语表标题中的 <h1> 标记不带编号。如果您已为 <h1> 标记分配了类，则可以通过将行 $header->setAttribute("class", "no_number"); 更改为将 class 属性设置为正确值来改用该类。有关专有 Flare 属性的更多信息，请参见标题为“Flare 特定的标记和属性”的侧边栏。

- 8 在与 <html> 标记使用的相同命名空间中创建新的 <body> 标记。[6]

- 9 为术语表字母创建一个 <p> 标记。该标记的类名为 gloss_letter，因此您可以为该类创建特定样式。

- 10 为术语表术语创建一个 <p> 标记。该标记的类名为 gloss_term，因此您可以为该类创建特定样式。

- 11 getGlossaryEntry 函数返回由 glossTerm 值标识的节点。

- 12 getDefinition 函数返回纯文本定义或指向术语定义主题文件的链接。

- 13 不要导入标题标记。

- 14 将主题文件正文的内容添加到术语表文件中，排除标题（<h1> 等）。importNode 函数的第二个参数设置为 true 以执行深拷贝。

- 15 此 else 条件处理纯文本术语。由于纯文本节点仅包含文本，此部分仅将文本包装在 <p> 标记中。

该脚本在术语表主题文件所在的同一目录中创建名为 `pdf_glossary.html` 的输出文件。因此，原始主题文件中的任何相对超链接都将有效。如果移动输出文件，则必须调整任何相对链接。但是，如果按第 9.5 节“将内部链接转换为交叉引用”中所述将内部链接转换为交叉引用，则无需担心移动此文件。

创建 Flare 项目后，将此文件添加到用于打印目标的 Flare TOC 文件中。输出文件具有属性 `MadCap:conditions="Default.PrintOnly"`，该属性将此页面标记为仅用于打印输出。如果此条件不合适，请更改它。使用条件的说明在第 10.2.1 节“条件文本”中。其他与术语表相关的问题在第 9.2 节“术语表文件”中讨论。

每次添加或更改术语表条目时，都应运行此脚本并更新 `pdf_glossary.html` 文件；无需手动更改它。有关示例输出文件，请参见附录 D，用于打印的示例术语表输出文件。

### 7.5. 创建 `<MadCap:glossaryTerm>` 标记

在 Flare 中链接到术语表时，您可以选择让 Flare 在源中查找术语表术语，并为术语的第一次出现或所有出现生成术语表引用。或者，您可以选择手动插入术语表链接，并告诉 Flare 仅使用这些链接。

在标准 HTML 中，您通过创建指向条目的超链接来引用术语表条目。当 Flare 导入这些引用时，它们不再指向有效的术语表条目。您需要将它们转换为 Flare 术语表引用，其外观如下：

```
`<MadCap:glossaryTerm glossTerm="NewGlossary.Term27">Term</MadCap:glossaryTerm>`
```

示例 7.8 中的脚本从 HTML 链接创建 Flare 术语表引用。它接受两个参数：一个 HTML 术语表文件（如示例 7.2 中的文件）和一个 Flare 术语表文件 (`.flglo`)（如示例 7.1 中的文件）。该脚本遍历当前工作目录中的所有 HTML 文件，查找指向引用 HTML 术语表中术语的锚点的链接，并将这些链接转换为 Flare 术语表引用。它就地更新文件，将匹配的超链接更改为 `<MadCap:glossaryTerm>` 标记。

该脚本查找引用 HTML 术语表文件（由第一个参数指定）的链接，找到后，它会获取该链接的文本并在 Flare 术语表文件中查找该术语。如果脚本找到匹配项，它将使用 `glossTerm` 属性创建 Flare 术语表引用。该脚本会原样传递在 HTML 术语表文件和 Flare 术语表文件中都没有匹配项的任何链接。

### 注意

由于脚本检查链接是否与 HTML 术语表文件名匹配，因此它不会转换仅使用井号 (‘#’) 和命名锚点的单页 HTML 术语表中术语的内部引用。任何此类术语表引用都必须手动调整。

## 示例 7.8 – 创建 <MadCap:glossaryTerm> 标记的脚本

```
<?php
/**
 * Replace glossary hrefs with glossaryTerms. This script
 * converts any internal glossary hrefs:
 * <a href="glossary.html#term">Term</a>
 * to:
 * <MadCap:glossaryTerm
 * glossTerm="NewGlossary.Term27">Term</MadCap:glossaryTerm>
 * Note that glossary.html will be replaced by the name of the
 * HTML glossary file ($argv[1]).
 *
 * @param string $argv[1] The HTML glossary file
 * @param string $argv[2] The Flare glossary file (.flglo)
 */
$html_glossary = $argv[1];  ①
$flare_glossary = $argv[2];
//examine all files for glossary references
foreach (glob("*.{xhtml,html,htm}", GLOB_BRACE) as $file) {
    $changed = false;
    $d = new DOMDocument();
    $d->formatOutput = true;
    $d->load($file);
    $xpath = new DOMXPath($d);
    //get namespace
    $ns = $d->documentElement->namespaceURI;
    if($ns) {
        $xpath->registerNamespace("ns", $ns);
        //find all
        $elements = $xpath->query("//ns:a[@href]");
    } else {
        $elements = $xpath->query("//a[@href]");
    }
    if($elements->item(0)) {
        foreach ($elements as $node) {
            $href = $node->getAttribute("href");
            //does it reference the glossary file?
            if (strpos($href, $html_glossary) == false ) { ②
            //clean up the text, remove CR, tab and
            //only single space between words ③
            $term = preg_replace('/\s+/', ' ', $node->nodeValue);
            //look up term in the flglo file
            $attribute = getglossTermAttribute($term, $flare_glossary);
            //may fail
            if($attribute == "") {
                echo "Failed to find $term.\n";
            } else {
                $glossaryTerm = $d->createElement('MadCap:glossaryTerm',
```





```php
$term);
$glossaryTerm->setAttribute("glossTerm", $attribute);
$parent = $node->parentNode;
$parent->replaceChild($glossaryTerm, $node);
$changed = true;
}
}
}
if ($changed) {
$d->save($file);
}
}
}
/**
* Find the glossaryTerm attribute in the glossary
* @param string $term The term to look up
* @param string $flare_glossary The Flare glossary
* @return string The glossTerm attribute
*/
function getglossTermAttribute($term, $flare_glossary) {
$glossterm = "";
$d = new DOMDocument();
$d->load($flare_glossary);
$xpath = new DOMXPath($d);
$elements = $xpath->query("//Term");
foreach ($elements as $node) {
if ($term == trim($node->nodeValue)) {
//need grandparent of Term
$glossaryEntry = $node->parentNode->parentNode;
$glossterm = $glossaryEntry->getAttribute("glossTerm");
break;
}
}
return $glossterm;
}
?>
```

- 1 此脚本同时使用 HTML 术语表文件和 Flare 术语表文件。它使用 Flare 术语表来检索 `glossTerm`，并使用 HTML 术语表文件来识别术语表链接。

- 2 仅选择包含术语表文件名的链接。

- 3 如果术语表术语是一个短语，它可能会跨两行拆分。此代码会删除换行符和多余空白。

- 4 `getglossTermAttribute` 函数在 Flare 术语表中搜索与 HTML 链接中的锚点匹配的 `glossTerm` 属性。如果没有匹配项，该函数将返回空字符串并显示错误消息。

[5]使用 Flare 2016 r2 版本，您可以创建预生成事件命令，在生成打印目标之前自动执行此脚本（参见第 11.7 节，“预/后生成流程（Flare 2016 r2 及更高版本）”）。

[6]此行有助于避免创建重复的命名空间。重复的命名空间无害，但您可以使用 **xmllint** 将其删除：`xmllint --nsclean file.html --output file.html`。

## 导入 HTML

## 第 8 章 导入 HTML 文件

在清理 HTML 文件后，您即可将其导入 Flare。此时 HTML 文件仍是标准 HTML——`MadCap:glossaryTerm` 标签除外——您应已完成适用于您项目的以下所有步骤：

- 已创建 Flare TOC 文件 (`.fltoc`)。参见第 6 章。
- 已创建 Flare 术语表文件 (`.flglo`) 和 Flare 术语表主题文件。参见第 7 章。
- 已创建 Flare 书签并向源锚点添加 `name` 属性。参见第 5.5 节，“添加书签”。
- 已删除指向 CSS 和 JavaScript 文件的链接。参见第 4 章。
- 将需要导入的主题文件移动到一个目录及可选子目录中。
- 将任何 Flare XML 文件（例如 TOC 文件）放在单独的目录中。
- 已删除原始 HTML 术语表文件，除非您打算将其用于打印输出。
- 已删除原始 HTML ToC 文件。
- 已删除任何您不想导入的其他 HTML 文件（例如索引文件）。

初次将文件导入 Flare 时，我建议您使用导入向导。使用导入向导可以轻松将单个项目导入 Flare，也是开始使用 Flare 的绝佳方式。

除决定导入哪些文件外，导入 HTML 时您只需再做一个决定：是否要将导入的文件链接到原始文件？链接文件可让您使用 Flare 的 _auto-sync_ 功能，这对于外部内容会定期更新并需要重新导入到 Flare 的项目非常有用。一个示例是 API 文档，您从维护在 Flare 外部的源代码中的注释生成内容。当源代码更新时，您需要重新导入更新的文件。如果启用自动同步，Flare 在生成目标时会自动重新导入链接的文件。

但是，如果您计划在导入内容后以 Flare 作为创建文档的主要方式，则应永久导入文件而不链接到它们。永久导入文件后，您可以使用 Flare 的工具来维护文件。此外，Flare 为其许多功能使用专有标签，包括从切换控件到变量的所有内容。在 Flare 外部维护文件会使您更难以利用使用专有标签的功能。本章介绍这两种导入类型。

### 注意

参见表 B.2，“导入任务清单”，以查看将 HTML 文件永久导入 Flare 相关的任务。

导入多个项目和自动化流程在“第 12 章，脚本创建项目”中有讨论。一旦您的第一个项目运行起来，您可以将其用作未来项目的原型。

### 8.1. 永久导入 HTML 文件

本节介绍在无需链接到外部文件时如何将 HTML 导入新项目。要将 HTML 导入新项目，请先关闭任何现有项目。使用“文件 → 导入项目 → HTML 文件集...”菜单选项或等效的功能区命令导入 HTML 文件。此选项将打开图 8.1 所示的对话框：

### 图 8.1 -- 设置项目名称

![](img/778bbca9afe8715a0e53d695f3ecc4ce_78_0.png)

为您的项目选择适当的名称和位置。Flare 将在项目目录中使用该名称创建一个子目录。请记下目录名称，以便日后导航到该位置。您还必须选择输出类型。我建议您选择 HTML5，以将 HTML5 设为默认输出类型。导入文件后，您可以添加其他输出类型。单击“下一步”继续，您应该会看到图 8.2 所示的屏幕：

### 图 8.2 – 选择 HTML 文件

![](img/778bbca9afe8715a0e53d695f3ecc4ce_79_0.png)

“将生成的文件链接到源文件”复选框会将导入的文件与原始文件链接。取消选中此选项，因为它仅适用于在 Flare 外部维护的文件。

要导入文件夹的全部内容，请单击“添加文件夹”图标。要导入一组 HTML 文件，请单击 + 按钮并选择所需文件。选择“下一步”后，Flare 将进入显示导入选项的下一屏幕（参见图 8.3）。

### 注意

您可以导入任意数量的文件夹。为简单起见，建议您先仅导入一个文件夹。

### 图 8.3 -- 导入选项

![](img/778bbca9afe8715a0e53d695f3ecc4ce_80_0.png)

选中“导入链接的 HTML 文件”以导入 HTML 文件中链接的任何文件。如果您的文件包含指向外部网站页面的链接，Flare 将尝试导入它们并失败。

选中“导入资源”以导入 HTML 文件引用的任何图像文件。Flare 还会导入其他资源文件，例如 JavaScript 和 CSS 文件，但您应已按第 5.4 节“删除指向资源的链接”中所述删除这些链接。

如果选择“保留现有结构”单选按钮，Flare 将保留资源的原始文件路径。如果您改为选择“复制到项目资源文件夹”单选按钮，Flare 将把资源文件复制到 Content\Resources 文件夹，并相应调整对这些资源的任何引用。

### 注意

“生成输出前自动导入”复选框指示 Flare 在生成目标时更新链接的文件。它启用自动同步功能，该功能在第 8.2 节“同步文档”中有说明。在将现有项目永久移入 Flare 时，此选项不适用。

单击“完成”按钮后，将显示进度，随后显示确认屏幕。您可以查看每个文件，或按“接受”按钮导入所有文件。Flare 期望有效的 XHTML 文件，但会尝试修复无效文件，并在导入失败时通知您。

### 8.1.1. 发生了什么？

使用导入向导导入文件会创建项目结构（参见第 2.1 节“Flare 项目结构”）。如果在 Windows 资源管理器中打开项目目录，您将看到一个项目文件（扩展名 .flprj）和四个目录：Analyzer、Content、Output 和 Project。Analyzer 目录仅供 Flare 内部使用，Output 目录是 Flare 存储文档生成结果的位置。项目文件以及 Content 和 Project 目录是当前关注的重点。

### 8.1.1.1. 项目文件

Flare 项目文件是位于项目目录中的 XML 文件。该文件与项目同名，并使用扩展名 .flprj。要在 Flare 中打开项目，请打开此文件。

### 8.1.1.2. 内容文件

项目目录包含名为 Content 的子目录。将 HTML 文件导入新项目时，Flare 会在 Content 下创建一个与您导入的目录同名的新子目录。Flare 将您在导入过程中选择的 HTML 文件（图 8.2）放在该子目录中。如果您使用示例 7.4 中的脚本为术语表条目创建了目录，也应该在导入的目录中找到该目录。

#### 注意

将 HTML 文件导入新项目时，Flare 始终会创建一个新目录，无论您是导入完整目录还是仅选定的文件。

如果要将文件直接导入到 Content 目录，您需要将它们导入


将其导入现有项目，或直接将其复制到目录中，而无需使用 Flare 用户界面。

Content 目录还包含一个 Resources 目录。如果将资源导入到项目资源文件夹，则可以在 Content\Resources 文件夹下找到它们。图像文件将位于 Content\Resources\Images 目录中。Flare 会更新指向这些资源的任何链接，以匹配它们的新位置。

### 8.1.1.3. HTML 文件的更改

如果导入的 HTML 文件是有效的 XHTML，则 Flare 仅更改以下内容：

- 如果导入的 XHTML 文件没有 XML 声明，Flare 会以以下形式添加一个：
  ```
  <?xml version="1.0"?>
  ```

- Flare 会将 MadCap 命名空间的命名空间声明添加到 <html> 标签：
  ```
  xmlns:MadCap="http://www.madcapsoftware.com/Schemas/MadCap.xsd"
  ```

- Flare 可能会向 <html> 标签添加一些专有属性，例如 MadCap:sourceDocument 或 MadCap:lastHeight。可以忽略这些属性，Flare 在内部使用它们。

### 导入单个 HTML 文件

如果需要将单个 HTML 页面导入到项目中，可以打开 Windows 资源管理器，将文件移动或复制到项目的 Content 目录中。如果文件是有效的 XHTML 并且带有有效的 XML 声明，Flare 会静默导入该文件。如果没有 XML 声明，当您尝试在 Flare XML 编辑器中打开文件时，将打开一个对话框，询问您是否要将文件转换为 XML。

### 8.1.1.4. Project 目录

Project 目录包含默认文件，可让您立即生成输出。由于导入期间选择了 HTML5 输出类型，因此该输出类型将是默认类型。您可以通过查看 Project\Targets 目录来确认这一点，该目录此时仅包含一个目标文件。由于所有目标文件都需要 TOC 文件，您还会找到一个默认 TOC 文件，其名称与导入的目录名称相同。默认 TOC 文件位于 Project\TOCs 目录中。

您可以使用默认目标文件生成输出。但是，由于默认 TOC 文件仅使用文件名作为标题对所有导入的文件进行字母顺序列表，因此可能不是很有用。

Flare 还会在此目录中创建其他默认文件，包括术语表文件和变量文件。Flare 还会在 `Imports` 目录中创建一个与导入相关的文件。该文件以导入的目录命名，并带有 `.flimphtml` 扩展名。如果您要将文件永久导入 Flare，可以删除此文件。

### 8.1.1.5. 永久导入摘要

导入向导使从 HTML 文件创建项目变得容易。向导会验证文件并构建基本项目结构。但是，以这种方式创建项目是一种便利，而非要求。您不需要使用 Flare 界面来导入文件。如果您有有效的 XHTML 文件，通过 UI 导入它们只需添加 XML 声明和 MadCap 命名空间。

如果您有带有 XML 声明的有效 XHTML 文件和项目骨架，可以使用操作系统将文件复制到 `Content` 目录；不需要 Flare 界面。您可以在 Flare XML 编辑器或文本编辑器中打开此类文件并立即使用它们。如果将它们包含在 TOC 文件中，它们将出现在输出文件中。无需其他处理。此功能是 Flare 的一项强大功能，不仅用于转换现有内容，还用于处理在 Flare 界面之外创建并需要纳入文档的任何内容。其全部影响在 [第 12 章，脚本创建项目] 中讨论。

将内容导入 Flare 后，您仍需执行几项任务。这些任务在 [第 9 章] 中讨论，但首先关于同步文档的说明。

### 8.2. 同步文档

与其永久导入文件，不如将其导入并在 Flare 之外进行维护。使用向导导入文件是更新和维护外部创建文档的便捷方式。例如，假设您有使用 `Doxygen` 从源代码注释和函数签名构建的 API 文档。如果使用导入向导导入这些文件，可以将 Flare 文件链接到原始文件并启用自动同步，以指示 Flare 在每次生成输出目标时自动检索更新。

以下是一些您可能希望链接到外部创建文档的情况：

- 使用 `Javadoc` 从源代码创建文档时。
- 从数据库记录生成文档时。
- 源代码中嵌入了 Markdown 或 reStructured 文本文件时。

在导入期间链接文件时，请选择“将生成的文件链接到源文件”（如图 8.2 所示）和“生成输出前自动重新导入”（如图 8.3 所示）复选框。首次导入文件时选择这些选项，当外部内容更改时，您无需手动更新 Flare。Flare 将在生成输出之前将您的文件与外部文件同步。自动同步功能既适用于通过 Flare 界面构建文档，也适用于使用脚本进行构建（如第 11.6 节“自动化构建过程”中所述）。

作为一种保障措施，如果您尝试从 Flare 界面内更改链接的文档，Flare 将打开一个警告对话框窗口，提醒您您的更改可能会被覆盖。

如前所述，当您导入 HTML 文件集时，会创建一个导入文件。此文件（位于 Project\Imports 文件夹下）仅对链接的 HTML 文件有用。它会跟踪您导入的文件及其设置。

Import Editor 的 Options 选项卡上的“生成输出前自动重新导入”复选框决定了 Flare 是否同步文件。导入文件后，您可以双击导入文件（位于 Project\Imports 文件夹中）来更改此设置；这将打开 HTML Import Editor。从此编辑器中，您还可以更改图 8.3 中显示的其他设置。

当您导入整个目录并创建指向原始源文件的链接时，Flare 还会导入您稍后添加到源目录的任何新文件。例如，使用 Doxygen 时，如果将新类引入源代码，Doxygen 将为这些类创建新文件。Flare 在自动同步项目时会导入这些新文件。

如果您使用的是由 Flare 生成的 TOC 文件，Flare 会为新添加的文件更新该 TOC。但是，如果您使用 Flare 界面手动创建了 TOC 文件，Flare 不会自动更新它。您必须手动更新 TOC，或使用第 9.1.1 节“为同步文件更新 TOC 文件”中描述的过程。

## 注意

除了导入和同步 HTML 文件集之外，自动同步还允许您导入和同步 Flare 项目。请参见第 V 部分“具有全局项目链接的模板项目”。

## 第 9 章。导入 HTML 之后

导入文件后，很难抵制立即创建输出的冲动。但是，首先还有其他事情必须做。本章描述了导入文件后需要采取的步骤，包括以下内容：

- 更新或替换默认 Flare TOC。
- 更新或替换默认 Flare 术语表。
- 更新或替换默认 Flare CSS 文件。
- 查找并修复任何损坏的链接。
- 将内部链接转换为交叉引用。
- 运行 Flare 项目分析工具以查找并解决常见问题。

### 9.1. 更新 TOC 文件

Flare 在 `Project\TOCs` 目录中创建一个默认 TOC 文件，并以导入的目录命名。Flare 为每个文件创建一个条目——使用文件名（不带扩展名）作为标题——并按文件名对条目进行排序。

默认 TOC 对于小型项目以及按文件名字母顺序排列有意义的情况很有用，但如果您已创建 Flare TOC，则不需要此文件。您可以在 Flare 中通过打开 Project Organizer、展开 TOCs 文件夹、右键单击 TOC 文件并选择 Delete 来删除它。您也可以像删除任何其他文件一样从 Windows 资源管理器中删除此文件，但在 Flare 中删除更安全。

如第 6 章所述，如果您创建了 Flare TOC 文件，可以使用 Windows 资源管理器将此文件复制到项目中，或通过 Flare 界面导入它。要使用 Flare 导入它，请打开 Project Organizer 窗口，右键单击 TOCs 文件夹，然后选择 Add Table of Contents ...。

如果导入的 TOC 文件是唯一的 TOC 文件，则它将成为默认 TOC，您无需将其与项目或目标关联。但是，了解如何从用户界面 (UI) 和通过操作 XML 文件两种方式将 TOC 与项目关联是很有用的。

要将 TOC 设置为项目的主 TOC，请通过右键单击项目文件夹打开项目属性。选择 Defaults 选项卡，并从 Master TOC 下拉框中选择 TOC。

从 XML 角度来看，与项目关联的 TOC 由项目文件 (`project_name.flprj`) 的 `<CatapultProject>` 标签上的 `MasterToc` 属性控制。要手动将 TOC 与项目关联，请设置

此属性指向TOC文件的相对路径，例如：/Project/TOCs/myfile.fltoc。项目文件位于项目的根目录中，在Flare UI中不可见。因此，要手动编辑其内容，您需要在Flare之外操作。

要将TOC设置为目标的主TOC，请打开项目组织器窗口，展开Targets文件夹，双击所需目标以打开目标编辑器。转到常规选项卡，并从主TOC下拉框中选择一个TOC。

从XML角度看，与目标关联的TOC由MasterToc属性控制。但是，在这种情况下，MasterToc是目标文件（扩展名.fltar）上<CaptureTarget>标记的一个属性，该文件位于Project\Targets目录中。要手动将TOC与目标关联，请将MasterToc属性的值设置为.fltoc文件的相对路径。您可以通过Flare界面或从Windows资源管理器在外部编辑器中打开此文件。有关示例目标文件，请参见示例9.3。

### 9.1.1. 更新同步文件的TOC文件

当您使用自动同步功能时，每次生成输出时，Flare都会创建一个新的TOC文件。即使您已删除原始默认TOC文件，也会发生这种情况。Flare会重新创建TOC文件，以确保包含任何新文件。

如果默认的自动生成的TOC文件满足您的需求，这很方便。但是，如果自动生成的TOC不合适，并且您希望避免每次Flare自动同步时都手动重新创建TOC，则可以通过使用脚本来绕过此问题。

示例9.1中的脚本按文件名字母顺序创建Flare TOC文件——您可以修改脚本以更改此行为。但是，与自动生成的TOC文件不同，此脚本生成的TOC使用文件中的第一个标题（<h1>、<h2>或< h3>）为每个条目设置标题。该脚本创建一个名为file_list.fltoc的文件，其中包含运行脚本所在目录中每个文件的条目。然后将此文件复制到Project\TOCs目录。

### 示例9.1 – 从文件列表创建Flare TOC的脚本

```php
<?php
/**
* Build a TOC from a file list. Create the TOC in
* alphabetical order, but create the title from the first heading.
*/
error_reporting(E_ERROR);
$FlareDOM = new DOMDocument();
$FlareDOM->formatOutput = true;
makeRoot($FlareDOM);
//find all HTML files in the current directory
foreach (glob("*.*.{xhtml,html,htm}", GLOB_BRACE) as $file) {
    $d = new DOMDocument();
    $d->load($file);
    $xpath = new DOMXPath($d);
    $file = basename($file);
    $ns = $d->documentElement->namespaceURI;
    if ($ns) {
        $xpath->registerNamespace("ns", $ns);
        $query = "//*[self::ns:h1 or self::ns:h2 or self::ns:h3]";
    } else {
        $query = "//*[self::h1 or self::h2 or self::h3]";
    }
    $elements = $xpath->query($query);
    if ($elements->item(0)) {
        $title = trim($elements->item(0)->nodeValue);
        $entry = createEntry($FlareDOM, $file, $title);
        appendEntry($FlareDOM, $entry);
    } else {
        echo "Missed file " . $file;
    }
}

$dest = "file_list.fltoc";
$FlareDOM->save($dest);
exit(0);
//end main
/**
 * Create the root node of the Flare
 * @param DOMDocument $doc The new TOC file
 */
function makeRoot($doc) {
    //create document with CatapultToc root
    $root = $doc->createElement('CatapultToc');
    //create root node
    $root->setAttribute("Version", "1");
    $doc->appendChild($root);
    return;
}
/**
 * Create a Flare TOC TocEntry
 * @param DOMDocument $doc The new TOC file
 * @param string      $file The file name
 * @param string      $title The title to use
 * @return DOMNode    The newly created TocEntry
 */
function createEntry($doc, $file, $title) {
    $entry = $doc->createElement('TocEntry');
    $entry->setAttribute("Title", $title);
    //use getcwd() for current directory
    $dir = basename(getcwd());
    $entry->setAttribute("Link", "/Content/$dir/$file");
    return $entry;
}
/**
 * Add a Toc Entry to a CatapultToc
 * @param DOMDocument $doc The new TOC file
 * @param DOMNode     $entry The TocEntry node
 */
function appendEntry($doc, $entry) {
// This simply appends the $entry. Implement logic
// to change this.
// $doc->documentElement->appendChild($entry);
}
?>
```

- ① 此查询查找文件中的第一个标题标记（<h1>、<h2>或< h3>）。
- ② 如果您使用的是Flare 2017，则无需为Title属性查找标题标记。只需将标题设置为系统变量，例如[%System.LinkedHeader%]。有关更多信息，请参见第6.3节，“Flare 2017中的TOC和系统变量”。
- ③ 此代码假设当前目录位于（或将位于）Contents目录下，并相应地设置Link属性。
- ④ 此函数将TOC条目追加到输出。在实践中，这意味着条目将按文件名字母顺序排序。如果您需要不同的顺序，可以在此处或在调用此函数的foreach循环中实现不同的逻辑。

## 警告

如果您为自动同步的文件创建自己的TOC，则需要删除自动生成的TOC文件，或确保Flare不使用它。

### 9.2. 术语表文件

Flare为每个新项目创建一个名为Glossary的默认术语表文件。您可以在项目组织器的术语表文件夹中找到此文件。您可以右键单击它并选择删除选项，或使用Windows资源管理器来删除此文件。

要将术语表文件添加到项目，请将其复制到Project\Glossaries目录。如果您已删除默认术语表，则新术语表会自动成为默认术语表。

要将术语表与目标关联，请通过双击目标从项目组织器窗口打开目标编辑器。选择术语表选项卡，您应该会看到类似图9.1中的面板。

## 图9.1 – 目标和术语表

![](img/778bbca9afe8715a0e53d695f3ecc4ce_89_0.png)

项目中的任何术语表文件都会显示在术语表文件列表中。单击术语表名称旁边的复选框以选择或取消选择该术语表。术语表转换标题下的按钮允许您选择希望Flare如何处理术语表术语。如第7章所述，您可以让Flare自动创建指向术语表术语的链接（首次出现或所有出现），或使用使用<MadCap:glossaryTerm>标记标记的术语。第7章详细描述了这些选项。

### 示例9.2 – 将术语表与目标文件关联

```xml
<?xml version="1.0" encoding="utf-8"?>
<CatapultTarget
  ...
  skin="/Project/Skins/HTML5 - Tripane.flskn"
  GlossaryTermConversion="marked">
<Glossaries>
  <Glossary
    Link="/Project/Glossaries/myglossary.flglo" />
</Glossaries>
</CatapultTarget>
```

Flare会在相应的目标文件（.fltar）中记录您的选择，该文件位于Project\Targets目录中。示例9.2显示了如果您选择了仅转换标记的术语选项，此文件的外观。

术语表出现在`<Glossaries>`元素内部，并由`Link`属性标识。在[示例9.2]中，`GlossaryTermConversion`属性设置为`marked`，这意味着Flare将激活由`<MadCap:glossaryTerm>`标记标识的术语表超链接。每个链接的行为取决于链接所指向的术语表条目的`TermClass`属性的值。有关此属性的描述，请参见[第7章]。

### 9.2.1. 术语表文件和皮肤

任何HTML目标都必须有一个皮肤。皮肤XML文件的扩展名为`.flskn`，位于`Project\Skins`目录中。默认情况下，Flare 12使用“HTML5 - 顶部导航”皮肤。您可以从目标编辑器的皮肤选项卡更改皮肤。您也可以通过编辑目标文件的`Skin`属性来更改皮肤。（参见[示例9.2]。）

您还应确保所选的皮肤显示术语表。要检查，请通过双击从项目组织器窗口打开皮肤。选择常规选项卡，并检查功能框中找到的术语表复选框。选择此选项后，Flare会将值`Glossary`添加到`<CatapultSkin>`元素的`Tabs`属性上。`Tabs`属性包含一个逗号分隔的值列表，告诉Flare在皮肤中显示哪些选项卡。请参见[示例12.4，“`<CatapultSkin>`元素”]，了解显示术语表选项卡的皮肤文件示例。

### 9.3. 资源文件

Flare允许您在导入HTML文件时导入资源文件，例如图像和CSS文件。根据您选择的选项，Flare要么保留原始项目结构，要么将资源移动到`Resources`目录，并调整导入的HTML中对这些资源的引用。

虽然让Flare导入某些资源（例如图像文件）是有意义的，但在大多数情况下，您应该删除嵌入式CSS和指向CSS文件的链接，改用Flare的CSS功能。如[第4章]中所述，您可以将主样式表与项目或目标关联。为此，请将CSS文件复制到`Contents\Resources`目录下的`Stylesheets`目录。然后，要将该文件设置为目标级主样式表，请打开目标编辑器，右键单击目标文件，并选择常规选项卡。从主样式表下拉框中，选择要使用的CSS文件。您也可以通过设置`MasterStylesheet`属性（如[示例9.3]所示）将CSS文件与目标关联。

### 示例9.3 – HTML5 CatapultTarget文件

```xml
<?xml version="1.0" encoding="utf-8"?>
<CatapultTarget
Version="2"
Comment="HTML5 Output"
```


```
Type="WebHelp2"
Destinations=""
GlossaryTermConversion="marked"
ConditionTagExpression="include[&quot;General.Audience A&quot; or Ge
InsertMOTW="true"
AliasFile="Project/Advanced/AliasFile.flali"
EnableSitemap="false"
IncludeStopWords="true"
GenerateWebSafeImages="true"
WebSafeFileExtension="png"
MasterPage="/Content/Resources/MasterPages/MasterPage.flmsp"
Skin="/Project/Skins/LightGrey.flskn"
conditions="General.online,General.Audience A"
MasterStylesheet="/Content/Resources/StyleSheets/flare.css">
</CatapultTarget>
```

MasterStylesheet 属性指定此目标的 CSS 文件。

要将 CSS 文件与项目（而非目标）关联，打开 Project Organizer，右键单击 **项目** 文件夹，然后打开项目属性。在 Defaults 选项卡中，从 Master Stylesheet 下拉框中选择 CSS 文件。您也可以通过设置项目文件的 MasterStylesheet 属性（如示例 9.4 所示）将 CSS 文件与项目关联。

### 示例 9.4 – 项目文件

```
<?xml version="1.0" encoding="utf-8"?>
<CatapultProject Version="1" xml:lang="en-us"
MasterStylesheet="/Content/Resources/StyleSheets/flare.css"/>
```

### 9.4. 检查链接

您导入的 HTML 文件可能包含指向外部 URL、本地页面以及页面内锚点的链接。Flare 项目分析功能可让您轻松检查本地链接（参见第 9.6.1 节，“使用项目分析”）。

本节所述脚本（示例 9.5）提供了可帮助您完成导入到 Flare 的附加信息。它会遍历目录中的所有 HTML 文件，并创建一个 HTML 文件（_urls.html），显示以下类型的链接：

- 外部链接。
- 现有链接，可转换为 Flare *交叉引用*。
- 现有目标锚点，可转换为 *书签*。
- 现有链接，可转换为术语表参考。

示例 9.5 的输出文件会用阴影背景突出显示指向本地文件的链接——这些链接是转换为交叉引用的候选项。没有文本的链接（例如图像链接）会用标记 (non-text) 标识；非文本链接无法转换为 Flare 交叉引用。找到内容中的各种链接类型后，您可以完成所需的任何转换。有关检查和转换链接的讨论，请参见第 9.4.1 节，“检查和转换链接”。

### 示例 9.5 – 验证和识别链接的脚本

```php
<?php
/**
 * Search for all href links and extract the URLs
 * for all files in the current directory.
 * Output file is _urls.html
 * © 2017 Moneris Solutions Corporation, CC-BY-NC -SA 4.0
 */
//fix line number bug
define('XML_PARSE_BIG_LINES', 4194304);
error_reporting(E_ERROR);
$dest = "_urls.html";
$schemes = Array ("http", "https", "ftp", "mailto", "file", "javascript");
$s = "style=\"font-family: Courier;\">";
$contents = "<html><body $s><h1>Source Anchors</h1>";
//find all HTML files in the current directory
foreach (glob("./*.{xhtml,html,htm}", GLOB_BRACE) as $file) {
    $d = new DOMDocument();
    // load file
    $d->load($file);
    $xp = new DOMXPath($d);
    $ns = $d->documentElement->namespaceURI;
    if ($ns){
    $xp->registerNamespace("ns", $ns);
    //find all anchors
    $nodelist = $xp->query('//ns:a[@href]');
    } else {
    $nodelist = $xp->query('//a[@href]');
    }
    //loop through list here
    if ($nodelist->item(0)) {
    $message = "Extracting links from " . $file;
    $length = strlen($message);
    $contents .= "\n<br ><p>" . $message . "</p>\n";
    $contents .= "<p>" . str_repeat("-", $length) . "</p>\n";
    foreach ($nodelist as $single) {
    $href = $single->getAttribute('href');
    $scheme = parse_url($href, PHP_URL_SCHEME);
    $span = "<span>";
    if (in_array($scheme, $schemes) &&
    trim($single->textContent) != "") {
    $span = "<span style=\"background-color: #ccccb3\">";
    }
    $nt = "";
    if (trim($single->textContent) == ""){
    $nt = "(non-text)";
    }
    //check for internal reference and add page
    //so that it can be validated
    if (substr($href, 0, 1) == "#") {
      $href = $file . $href;
    }
    $contents .= "<p> line: " . $single->getLineNo() . "\n\t";
    $contents .= "<span><a href='" . $href . "'>" .
      $href . "</a></span><p>\n";
    }
    }
}
$contents .="</body></html>";
file_put_contents($dest, $contents);
/*exec("firefox $dest");*/
```

- 除了致命运行时错误外，关闭所有错误报告。这会抑制关于页面中嵌入的 MadCap 标签的警告消息。注释掉此行以查看所有消息。

- 搜索源锚点（包含 href 属性的 <a> 标签）。

- 识别本地链接，这些链接不会包含 $schemes 数组中列出的方案。此代码会为本地链接添加阴影背景，以将其标识为转换为 Flare 交叉引用的候选项。任何指向术语表页面的本地链接都是转换为 <MadCap:glossaryTerm> 链接的候选项。

- 如果内部链接没有文本内容，则无法将其转换为交叉引用。此代码使用标记 (non-text) 标识此类链接。

- 将文件名添加到指向同一文件中锚点的任何链接。这样，您在浏览器中打开脚本输出页面时即可验证链接。

- 取消注释此行以在 Web 浏览器中自动打开目标文件。您可能需要调整命令名称以匹配您的浏览器。

您可以通过将输出文件 (_urls.html) 加载到浏览器中来查看结果。您应该会看到类似于示例 9.6 的输出：

### 示例 9.6 – 示例 9.5 脚本的示例输出

```
...
Extracting links from myfile.html
--------------------------------
line: 38 http://www.princexml.com
line: 327 no_wizard.pdf.html
line: 335 (non-text) about.file.html#proto10
...
```

## 9.4.1. 检查和转换链接

_urls.html 中的链接是活动的，因此您可以通过在浏览器中单击它们来检查链接。您也可以使用链接检查器，例如 Firefox LinkChecker 扩展。

如果您有指向 HTML 术语表的链接并希望将其转换为 Flare 术语表参考（<MadCap:glossaryTerm> 标签），可以使用第 7.5 节，“创建 <MadCap:glossaryTerm> 标签”中所示的脚本。在运行其他链接转换脚本之前运行此脚本，因为那些脚本会将任何本地链接转换为交叉引用，包括 HTML 术语表链接。

转换术语表链接后，您可以使用第 9.5 节，“将内部链接转换为交叉引用”中的脚本，将指向其他内部页面的链接转换为 Flare 交叉引用，该脚本可将内部链接转换为 Flare 交叉引用。但是，首先需要考虑两个重要事项：

- 如果要从指向目标锚点的链接创建 Flare 交叉引用，必须确保这些锚点是 Flare 书签，这意味着它们必须具有 name 属性。第 5.5 节，“添加书签”中的脚本会向任何尚未具有 name 属性的目标锚点添加 name 属性。

- Flare 会从目标处的文本生成交叉引用的链接文本。对于指向文件顶部的链接，这效果很好。但是，对于指向锚点的链接，锚点处的文本可能是任何内容，包括长文本块。因此，您应检查目标锚点，以确保关联的文本适当。

### 9.5. 将内部链接转换为交叉引用

Flare 交叉引用的功能类似于超链接，但只能指向当前项目中的页面或 Flare 书签。示例 9.7 中的脚本会替换 HTML 超链接交叉引用，例如以下内容：

```
<a href="report.codes.html#table.codes" title="Codes Table">Codes Table</a>
```

从此超链接创建的 Flare 代码如下：

```
<MadCap:xref href="report.codes.html#table.codes">"Codes Table"</MadCap:xref>
```

示例 9.7 使用与第 7.5 节，“创建 <MadCap:glossaryTerm> 标签”中相同的技术来识别源锚点。但是，此脚本不会仅选择指向 HTML 术语表文件中锚点的链接，而是选择所有本地源锚点：即 `href` 属性不包含 URI 方案的那些锚点。您还可以选择让脚本选择所有本地链接或仅选择没有锚点的链接。

### 示例 9.7 – 创建交叉引用的脚本

```php
<?php
/**
 * Replace hrefs with xrefs. This script
 * converts any internal hrefs:
 * <a href="page">"Text"</a>
 * to:
 * <MadCap:xref href="page">"Text"</MadCap:xref>
 * © 2017 Moneris Solutions Corporation, CC-BY-NC -SA 4.0
 */
$schemes = Array ("http", "https", "ftp", "mailto", "file", "javascript");
//find all HTML files in the current directory
foreach (glob("./*.{xhtml,html,htm}", GLOB_BRACE) as $file) {
    $changed = false;
    $d = new DOMDocument();
    $d->formatOutput = true;
    $d->load($file);
    $xpath = new DOMXPath($d);
    //get namespace
    $ns = $d->documentElement->namespaceURI;
    if ($ns) {
        $xpath->registerNamespace("ns", $ns);
        //find all
        $elements = $xpath->query("//ns:a[@href]");
    } else {
        $elements = $xpath->query("//a[@href]");
    }
    if ($elements->item(0)) {
        foreach ($elements as $node) {
            $href = $node->getAttribute("href");
            //ignore external links
            $scheme = parse_url($href, PHP_URL_SCHEME);
            //exclude any anchors as well since they won't
            //necessarily work
            if (!in_array($scheme, $schemes))
            /*if (!in_array($scheme, $schemes) &&
            (strpos($href, "#") === false) ) */
            if ($node->textContent != "") {
                $xref = $d->createElement('MadCap:xref', $node->nodeValue);
                //set attribute
                $xref->setAttribute("href", $href);
                $parent = $node->parentNode;
                $parent->replaceChild($xref, $node);
                $changed = true;
            }
        }
    }
}
```





```php
} }
if ($changed) {
$d->save($file);
} }
?>
```

1. $schemes 数组列出了最常见的 URI 方案。使用其中一种方案的链接不会转换为 Flare 交叉引用。如果 href 属性未指定方案，则脚本将该链接视为本地引用。

2. 通过将链接与 $schemes 数组中列出的 URI 方案进行比较来选择本地链接。此语句选择所有本地链接。如果您只想选择不指向锚点的本地链接，请注释掉此行并取消注释下面的行。

3. 不要转换没有链接文本的链接。Flare 交叉引用只能引用包含文本的目标。此测试假设，如果没有链接文本，则目标也没有文本。

4. 此代码将交叉引用文本设置为超链接文本的现有值。如果此文本不适用于 Flare 中的文档结构 – 例如，它可能引用已更改的章节号 – 请不要担心。当 Flare 构建文档时，链接处的文本将自动更新。这是使用交叉引用的主要优势。

运行此脚本后，使用工具菜单下的“更新交叉引用”选项更新与交叉引用关联的文本。完成此步骤后，您可以检查链接文本是否合理。例如，如果交叉引用指向表格而不是表格标题，您会立即发现问题。

要验证您不再有任何本地链接，请再次运行示例 9.5 并查看输出文件。它应仅列出外部链接和非文本链接。此时，您可以使用 Flare 的“项目分析”功能（参见第 9.6.1 节，“使用项目分析”）来验证您新创建的交叉引用是否有效。

## 9.5.1. 设置交叉引用样式

Flare 属性 mc-format 决定 <MadCap:xref> 标签中显示什么文本。默认值为 {paratext}，它指示 Flare 复制书签处找到的文本。如果您希望，可以通过将类似示例 9.8 中所示的 CSS 样式定义添加到样式表来覆盖此设置：

### 示例 9.8 – mc-format 属性的 CSS 定义

```
MadCap|xref
{
  mc-format: '{quote}{paratext}{quote}, {filename}';
}
```

示例 9.8 中所示的样式将文本用引号括起来，并添加逗号和文件名（不包括扩展名）。Flare 将生成的文本显示为交叉引用的链接文本。有关此属性语法的说明，请参阅 Flare 文档。

### 9.6. 故障排除

如果在导入文件之前使用了 tidy 命令，您不应该看到任何基本问题，例如无效的 HTML 语法。此外，Flare 在导入文件时会识别并修复任何小问题。但是，如果您的某些文件存在更严重的问题 – 例如，您的 HTML 不能作为 XHTML 验证 – Flare 不会在 XML 编辑器中打开这些主题文件。相反，文本编辑器会在顶部状态栏中标记任何错误。如果您遇到这种情况，最佳解决方案可能是使用外部编辑器修复这些文件。

### 9.6.1. 使用项目分析

Flare 项目分析工具检查项目各个方面的有效性。您可以检查导入的文件是否存在以下潜在错误：

- 链接损坏
- 书签损坏
- 数据库错误
- 已更改的文件
- 带有注释的文件
- 未在索引中的主题
- 未在选定 TOC 中的主题

> **注意**
> MadPak Professional Suite 包含 MadCap Analyzer 实用程序，该实用程序也执行这些任务（以及其他任务）。本书不涉及此独立产品的扩展功能。

导入后相关的报告为“链接损坏”、“书签损坏”和“未在选定 TOC 中的主题”。（如果您使用示例 11.5 中的脚本文件，“带有注释的文件”也将很有用。）您可以在“视图”菜单下找到“项目分析”菜单选项。

### 9.6.1.1. 链接损坏

此测试检查损坏的内部链接，包括 HTML 链接、TOC 条目和 Flare 交叉引用。它不*检查*指向外部网站的链接。错误以错误类型 `Missing File` 报告。拼写错误的链接也会显示为丢失的文件。

项目分析工具检查不存在的术语表主题文件。但是，它不检查 `<MadCap:glossaryTerm>` 标签上 `glossTerm` 属性的值。如果您使用示例 7.8 中的脚本创建了术语表链接，则应手动确认每个链接。

### 9.6.1.2. 书签损坏

如果您通过将锚点 `id` 属性转换为 `name` 属性来创建 Flare 书签，请运行“书签损坏”报告以检查转换情况。此测试识别引用不存在书签的 `<MadCap:xref>` 标签和 `<a>` 标签。

### 9.6.1.3. 未在选定 TOC 中的主题

如果您从 HTML ToC 文件创建了 Flare TOC，请运行此报告以识别未出现在 TOC 文件中的任何主题文件。您可以检查一个 TOC，或者如果有多个，则一次性检查所有 TOC。出现在此报告中的任何文件都不在正在检查的 TOC 文件中。[7]

### 9.6.2. 构建 HTML 目标

如第 8 章所述导入 HTML 文件时，默认输出类型为 HTML5。除非您添加了其他目标，否则这应该是项目中的唯一目标。您可以从“项目组织器”或“生成”菜单运行默认目标。生成输出时，“生成”窗口将在 Flare 界面底部打开并显示进度。除非出现严重问题，生成完成后，项目将在默认浏览器中打开。

Flare 在“生成”窗口中报告生成错误。有关详细信息，请右键单击“生成”窗口中的相应行，并从弹出菜单中选择“打开生成日志”，如图 9.2 所示。

### 图 9.2 – 生成错误

![](img/778bbca9afe8715a0e53d695f3ecc4ce_99_0.png)

日志文件在主窗口中打开，并显示“消息”、“警告”和“错误”选项卡。要查看警告列表，请在“目标编辑器”中打开“警告”选项卡。您可以使用“目标编辑器”来配置显示哪些警告。

日志文件是一个 XML 文件，因此您可以在文本编辑器中打开它或使用程序对其进行处理。默认输出目录为 Output\\username\\target_name，文件扩展名为 .mclog。

[7] 如第 7.2 节“创建术语表主题”中所述，如果您创建了术语表主题文件，则应该在本报告中看到这些文件，因为它们不应出现在 TOC 中。

## 脚本

## 第 10 章 Flare 中的动态内容

您已经了解了如何使用自动同步在 Flare 界面内创建动态文档，以及如何使用脚本在 Flare 外部创建动态文档。本章介绍了几种其他合并动态内容的方法。

### 10.1. 包含内容

许多用例要求您在文档中包含内容，而不是就地创建。高效地执行此操作可以减少工作量、允许重用内容并提高文档质量。以下类型的材料非常适合包含：

- 重复内容
- 可能更改的内容
- 外部文件

Flare 处理包含内容的方式取决于内容类型。通常，您只需在 Flare UI 中找到正确的菜单项即可；无需了解底层原理。但是，如果您了解 Flare 如何包含内容，您将能够更好地利用 Flare 并以编程方式包含项目。

### 10.1.1. Flare 代码段

Flare 代码段是包含重复项目（例如法律通知、版本更改指示符和其他简短内容）的最佳方式。顾名思义，Flare 代码段是一个文档片段。代码段文件存储在 Content\Resources\Snippets 目录中，文件扩展名为 .flsnp。代码段具有以下特征：

- 代码段是带有根标记 `<html>` 的 HTML 文件。
- 与 Flare 主题文件一样，代码段必须包含 XML 声明。它们还可以在 `<html>` 标记中引用 MadCap 命名空间，但这是可选的。
- 代码段既不需要 `<head>` 标记也不需要标题标记（例如 `<h1>`）。事实上，最好避免使用标题标记，因为代码段可以包含在不同的位置和上下文中，在这些位置和上下文中，特定的标题标记可能不合适。

Flare 支持两种代码段：文本代码段和块代码段。文本代码段是纯文本，不得包含任何标记。它们以内联方式插入，可能位于段落内，而块代码段是会中断文档流的块级元素。通常，文本代码段可以被 Flare 变量替换，这是第 10.1.2 节“变量”中讨论的主题。由于块代码段可以包含标记，因此它们比文本代码段更有趣、更有用。





如果你在不同位置重复使用内容的部分，则应考虑创建块代码段。示例 10.1 展示了一个简单的块代码段。

### 示例 10.1 – Flare 块代码段

```
<?xml version="1.0" encoding="utf-8"?>
<html xmlns:MadCap="http://www.madcapsoftware.com/Schemas/MadCap.xsd">
  <body>
    <div class="version2.1">
      <p>This change was introduced in version 2.1.</p>
    </div>
  </body>
</html>
```

### 注意

如果你熟悉 XML，会注意到代码段不是 XML 片段，因为它包含根标记 <html>。Flare 在生成输出时会剥离此标记。

要在内容目录中的文件内包含块代码段，请使用类似以下的 <MadCap:snippetBlock> 标记：[8]

```
<MadCap:snippetBlock src="Resources/Snippets/mysnippet.flsnip" />
```

### 注意

将 <MadCap:snippetBlock> 标记放在页面的正文中，但不要将它们放在其他标记内。

如果你需要在每个主题中包含代码段（例如，在页脚中），则应将代码段包含在主版页中（参见第 10.2.3 节，“主版页”）。

代码段非常适合重复的静态内容，但也适用于在构建时创建的动态文档片段。只要放置好 <MadCap:snippetBlock> 标记，你只需生成动态内容，Flare 就会在引用该内容的任何位置包含它。

由于代码段可能插入到多个位置，请不要为代码段创建链接或在其中嵌入书签。除此之外，代码段没有限制。你可以使用任何喜欢的样式，可以包含 Flare 控件，甚至可以在其中引用其他代码段。

### 代码段和 JavaScript

当你需要在某些页面的正文中包含 JavaScript 而不在其他页面中包含时，块代码段非常理想。例如，请考虑以下代码段：

```
<?xml version="1.0" encoding="utf-8"?>
<html xmlns:MadCap="http://www.madcapsoftware.com/Schemas/MadCap.xsd">
<body>
<script type="text/javascript">
onload = function() { alert("Hello world!") }
</script>
</body>
</html>
```

当你在主题中包含此代码段时，脚本将在页面加载时执行。

## 10.1.2. 变量

如果你之前使用过 XML，可能熟悉实体，尤其是命名实体。命名实体通常用于表示键盘上不易直接输入的字符。例如，你可以使用实体来表示欧元货币符号（€）。不过，你也可以将实体用作宏，来管理已知会更改或在文档中重复出现的文本。

例如，如果你反复引用位于同一网站上的文档，可以定义一个名为 baseURL 的实体，如示例 10.2 所示：

### 示例 10.2 – 实体定义

```
<!DOCTYPE html
[
<!ENTITY baseURL "http://www.example.com/productname/documentation/"
]>
```

引用此定义时，插入 &baseURL;，而非键入完整 URL。处理文档时，实体将被替换为其定义的值。

Flare 支持 XML 标准实体集（&quot;、&amp;、&apos;、&lt;、&gt;）。但是，它不完全支持本地定义的实体。你可以在 HTML 文件的 DOCTYPE 中定义命名实体。但是，Flare 不允许你在文件正文中使用这些实体。这意味着，你必须在导入时解析本地定义的实体，或将其转换为 Flare 变量（后者起到相同的作用）。

### 10.1.2.1. Flare 变量

假设你正在为一个尚未确定最终名称的产品编写手册。你可以使用变量来代替产品名称，一旦确定名称，只需更改一个文件中的一行，即可将文档更新为正式名称。

在 Flare 中创建变量时，实际上是在变量文件（扩展名为 .flvar 的 XML 文件）中创建一个条目，该文件位于 Project\Variables 目录下。示例 10.3 展示了 .flvar 文件的结构。

### 示例 10.3 – VariableSet 文件 (General.flvar)

```
<CatapultVariableSet conditions="">
<Variable
    Name="ProductName"
    Comment="We're not sure what the final
    name for this product will be.
    This is the code name."
    Definition="">

    Vintage Port
</Variable>
</CatapultVariableSet>
```

要从 Flare 主题引用变量，请插入以下 XML 标记：

```
<MadCap:variable name="General.ProductName" />
```

在此示例中，General 标识包含变量 ProductName 定义的 VariableSet 文件 (General.flvar)。如果你在导入到 Flare 的 HTML 文件中使用命名实体作为宏，可以使用查找和替换实用程序将这些实体转换为 Flare 变量。

变量使你在构建时更轻松地自定义文档。你无需直接操作一个或多个主题文件的内容，只需操作单个 VariableSet 文件。第 12.4 节“创建文档标题”展示了如何执行此操作。

## 10.1.3. 使用 XInclude

XInclude 是用于在 XML 文件中包含文档或文档部分的 XML 规范。通常，代码段是重复使用 XML 文档片段的最佳方式。但是，对于某些用例，XInclude 可能是更好的选择。

例如，假设你的文档包含一个在其他地方维护的源代码文件。要将该源代码文件作为 Flare 代码段包含，你需要先将其包装在适当的 HTML 标记中，然后才能包含它。XInclude 让你跳过此步骤，如示例 10.4 所示包含文件。

### 示例 10.4 – 在 Flare 中 XInclude 文本文件

```
<?xml version="1.0" encoding="utf-8"?>
<html xmlns:MadCap="http://www.madcapsoftware.com/Schemas/MadCap.xsd"
    xmlns:xi="http://www.w3.org/2001/XInclude">
<head><title>Source Code</title></head>
<body>
    <h1>Source Code</h1>
    <pre><xi:include href="external_file.c" parse="text" /></pre>
</body>
</html>
```

这样做的优点是，你可以不做任何更改地使用源代码文件。但是，Flare 不处理 XInclude 语句，因此你必须在生成输出之前处理包含项。你可以使用 **xmllint** 命令并带上 `--xinclude` 选项来解析 XInclude 语句。

示例 10.4 展示了如何使用 XInclude 包含文本文件，但你也可以动态包含 HTML。假设你在文档仓库之外维护 Markdown 文件，并且在每次构建输出时都需要包含该内容。为此，请执行以下步骤：

- 1. 使用 **pandoc**[9] 将 Markdown 文件转换为 XML 片段：

```
pandoc -f markdown -t html -o markdown.html mymarkdown.md
```

- 2. 从另一个 HTML 文件引用输出文件 markdown.html（参见示例 10.5）。

### 示例 10.5 – 在 Flare 中 XInclude XML 文件

```
<?xml version="1.0" encoding="utf-8"?>
<html xmlns:MadCap="http://www.madcapsoftware.com/Schemas/MadCap.xsd" xmlns:xi="http://www.w3.org/2001/XInclude">
<body>
<p>Some text here.</p>
<xi:include href="markdown.html">
<xi:fallback>
<p>Markdown file not found.</p>
</xi:fallback>
</xi:include>
<p>More text here.</p>
</body>
</html>
```

- 3. 使用以下 **xmllint** 命令行解析包含项：

```
xmllint --xinclude main.html --output new.html
```

这将创建一个名为 new.html 的文件，其中包含 main.html 和 markdown.html 的内容。如果 **xmllint** 找不到 markdown.html，它将插入 <xi:fallback> 标记的内容。

### 注意

包含的内容将替换 XInclude 语句。包含后的生成文件必须是有效的 HTML。例如，你不能将以 <body> 标记开头的 HTML 包含到已经包含 <body> 标记的页面中。

你可以使用 Apache Ant 自动化 XInclude 任务（参见第 A.7.2 节，“包含文件”），并且使用 Flare 2016 r2，你可以使用预构建命令来确保在生成输出之前包含文件（参见第 11.7 节，“预/后构建流程 (Flare

### 10.2. 其他 XML 对象

创建动态文档的其他重要元素包括以下内容：

- 条件允许你更改输出的内容或格式。
- 代理允许你创建（除其他外）类似目录的对象。
- 主版页允许你将相同内容应用于不同主题。
- Flare 的内置 JavaScript 控件可帮助你呈现更具吸引力的 HTML。

## 10.2.1. 条件文本

条件使 Flare 能够作为单源发布解决方案运行，并有助于支持动态文档。条件允许你确定关联内容是否出现在文档中。你可以将条件应用于完整页面，或应用于短小到短语或单词的片段。条件文件位于 Project\ConditionTagSets 目录中，扩展名为 .flcts。根节点是 <CatapultConditionTagSet> 标记。示例 10.6 显示了一个 Flare 条件文件示例。

### 示例 10.6 – <CatapultConditionTagSet> XML 文件

```
<CatapultConditionTagSet
Comment="My set of condition tags"
conditions="">
<ConditionTag
Comment="For print output only."
Name="PrintOnly"
BackgroundColor="Red" />
<ConditionTag
Comment="Exclusive to HTML"
Name="online"
BackgroundColor="Yellow" />
</CatapultConditionTagSet>
```

你可以使用 Flare UI 将内容标记为条件内容，也可以直接在 XML 中使用以下方法标记条件：

- 使用 <MadCap:conditionalText> 标记包装内容，如下所示：

```
<MadCap:conditionalText MadCap:conditions="Default.PrintOnly">
```

与 Flare 变量一样，MadCap:conditions 属性引用条件文件的名称（不带扩展名）以及特定条件的 Name 属性。

- 要使完整主题为条件主题，请将 MadCap:conditions 属性添加到


根 `<html>` 标签。（示例 7.7 中创建的术语表文件使用此方法。）

- 向某些 Flare 专有标签添加 `conditions` 属性。[10]

### 注意

对于图像文件等文件，Flare 会创建一个单独的 XML 属性文件来定义条件。此主题在侧边栏“属性文件”中讨论。

将诸如 `Default.PrintOnly` 之类的条件与主题关联本身不足以完成工作。目标文件也必须了解条件。目标文件中的 `ConditionTagExpression` 和 `conditions` 属性控制条件。

要了解这些标签的工作原理，请打开目标编辑器并转到“条件文本”选项卡。要排除标记为 `Default.PrintOnly` 的主题或主题部分，请选择“条件文本”选项卡并为 `Default.PrintOnly` 选中“排除”复选框。Flare 会将以下属性添加到目标文件：`ConditionTagExpression="exclude [Default.PrintOnly]"`。要探索更复杂的条件表达式，请在 UI 中尝试不同的可能性，然后查询生成的目标文件。

##### 10.2.1.1. 条件和 TOC 文件

条件通常用于控制输出哪些文件或文件部分。如预期，如果在 TOC 中为 `<TocEntry>` 标签的 `conditions` 属性赋值，该条件可以确定是否包含或排除该条目及其指向的内容。

但是，如果 `<TocEntry>` 标签指向另一个 TOC，并且该 TOC 上的 `<CatapultToc>` 标签包含条件，则 Flare 在创建输出时会忽略 `<CatapultToc>` 标签上的条件。`<CatapultToc>` 标签上的条件仅在全局项目链接下有效（有关详细信息，请参见第 V 部分“使用全局项目链接的模板项目”）。

对于主题级条件，除了使用条件外，您还有另一种选择。只需为每种输出类型创建单独的 TOC 文件，并在每个 TOC 中仅包含合适的文件。虽然这样做可能导致重复，但有时可以澄清您的意图。

#### 10.2.2. 代理

Flare `proxy` 是一个 XML 标签，告诉 Flare 在何处插入某些类型的内容。代理可用于创建目录、术语表、列表以及许多其他对象。如果代理引用的对象发生更改，相关代理会自动更新；这是使用代理的主要优势。

我在第 7 章中讨论了术语表代理。以下是另外两个有用的代理：

- Mini-TOC: 创建部分 TOC。
- List-Of: 创建特定元素的列表。

##### 10.2.2.1. Mini-TOC

Mini-TOC 代理允许您在特定位置插入本地 ToC。要从 Flare UI 创建 Mini-TOC，请打开主题文件，将光标放置在希望创建本地 ToC 的位置，然后从“插入”菜单下的“代理”菜单中插入 Mini-TOC。

当您插入 Mini-TOC 代理时，可以指定 ToC 的深度。这决定了哪些标题标签会出现。例如，如果将深度设置为 2 且当前标题标签是 `<h2>`，则 ToC 将仅包含当前位置下方的 `<h3>` 和 `<h4>` 标签；较低级别的标签（例如 `<h5>` 或 `<h6>`）不会出现。

Mini-TOC 代理的 XML 非常简单。以下是深度为 2 的代理示例：

```
<MadCap:miniTocProxy style="mc-toc-depth: 2;" />
```

##### 10.2.2.2. List-Of 代理

List-Of 代理创建一组指向具有相同标签和相同 class 属性值的元素的超链接列表。例如，如果您使用 class 属性设置为 fig-title 的 `<div>` 标记图形标题，则可以通过引用标签类型及其 class 来创建图形列表。您可以使用“代理”菜单以与插入 Mini-TOC 代理相同的方式从 Flare UI 插入此列表的代理。以下是生成的代理。

```
<MadCap:listOfProxy style="mc-list-of-tag:div;mc-list-of-class:fig-title" />
```

此示例创建一个列表，显示所有 class 属性值为 fig-title 的 `<div>` 标签的文本超链接。Flare 使用每个 `<div>` 标签的文本作为链接文本。此功能使您能够创建图像文件、示例、表格和类似元素的列表。

#### 10.2.3. 主版页

要将代码段或代理应用于多个页面，可以将它们添加到主版页，而不是单个主题。主版页的文件扩展名为 .flmsp，位于 Content\Resources\MasterPages 目录中。您可以将主版页与目标文件或特定主题关联。您可以从头开始创建新主版页，或编辑现有主版页并使用文件扩展名 .flmsp 将其另存为新名称。

主版页允许您添加页眉、页脚和代理等内容，这些内容需要在每个页面的同一位置出现。主版页还使您可以轻松地向每个页面添加动态内容。

主版页在您想要添加可放置在页面任何位置的内容（例如脚本块）时也很有用。如果您有一个代码段（如侧边栏“代码段和 JavaScript”中所示），则可以将其包含在主版页中，而不是每个主题中。

##### 10.2.3.1. 主版页和主题

从 Flare UI 中，您可以在“属性”对话框窗口的“主题属性”选项卡中将主题与新主版页关联。但是，如果您想手动执行此操作，可以创建一个将 mc-master-page 属性指向主版文件的 html 样式，然后将 class 属性添加到将使用新主版页的主题的 `<html>` 标签。步骤如下：

- 打开主题，并向 `<html>` 标签添加值为 other 的 class 属性。
- 按如下所示在 CSS 文件中添加对主版页的引用：

```
html.other
{
  mc-master-page: url('..//MasterPages/other.flmsp');
}
```

- 将 url 的值设置为相对于 CSS 文件的新主版页位置。在前面的示例中，CSS 文件位于 Content\StyleSheets 目录中。

##### 10.2.3.2. 主版页和目标

如果为项目设置了 MasterStylesheet 属性，则目标主版页将默认为此值。要更改目标的主版页，请打开目标编辑器并更改“高级”选项卡上的“主版页”属性。这会将 `<CatapultTarget>` 标签上的 MasterPage 属性指向新主版页。

#### 10.2.4. 切换器和弹出窗口

Flare 具有与 JQuery JavaScript 库中的功能相对应的两个功能：切换器和弹出窗口。Flare 切换器用于切换元素的可见性。例如，假设您有一个大型表格，仅部分受众感兴趣。您可以添加一个切换器控件，以便表格不会分散其他读者的注意力。

要设置切换器，请将表格标题包装在 `<MadCap:toggler>` 标签中：

```
<MadCap:toggler targets="My Table">My Table Title</MadCap:toggler>
```

然后，通过向表格添加 MadCap:targetName 属性来标识目标表：

```
<table MadCap:targetName="My Table">
```

MadCap:targetName 和 targets 属性的值必须匹配。您可以在 targets 属性中命名多个目标，这样可以切换多个元素。

当您打开包含切换的主题文件时，切换器图标会出现在您用 `<MadCap:toggler>` 标签包装的文本左侧。单击此图标会显示隐藏的文本。

Flare 文本弹出窗口创建与 JQuery 弹出窗口类似的效果。要创建 Flare 文本弹出窗口，请在希望弹出窗口出现的位置插入以下 XML 文本：

```
<MadCap:popup>
<MadCap:popupHead>Some text</MadCap:popupHead>
<MadCap:popupBody>Put explanatory text here.</MadCap:popupBody>
</MadCap:popup>
```

[8]此示例假设您的代码段文件位于标准位置：
Content\Resources\Snippets。

[9]确保省略 -s 选项，因为您需要的是片段，而不是完整的 HTML 文件。

[10]conditions 属性适用于大多数 Flare 专有根标签和某些非根标签。例如，`<TocEntry>` 标签支持 conditions 属性。由于 MadCap 不发布其专有架构，您可能需要进行实验以确定可以在何处使用 conditions 属性。




## 第 11 章 脚本任务

由于 Flare 文件是 XML 文件，您可以使用脚本来执行通过用户界面无法完成的任务，或者以这种方式完成会非常繁琐的任务。在本章中，我将探讨几种可以使用脚本自动化的任务，包括删除空的 `<p>` 标记、格式化 JSON 代码，以及将 XML 注释转换为 Flare 注释。

此处介绍的脚本可以用于任何格式良好的 HTML 文件，而不仅仅是 Flare 生成的文件。只要您的文件格式良好，它们不必是有效的 XHTML。例如，它们可能缺少 `<head>` 标记，或者可能包含 Flare 的专有标记。

出于这个原因，这些脚本可以在导入之前或之后使用。但是，请注意，创建注释的脚本会添加专有的 Flare 标记，这将抑制 tidy 等工具的功能。

Ant 可以帮助您自动执行脚本的执行（有关详细信息，请参阅附录 A，将 Apache Ant 与 Flare 一起使用）。如果您运行的是 Flare 2016 r2 版本，第 11.7 节，“构建前/后进程（Flare 2016 r2 及更高版本）”描述了如何在每次文档构建之前自动触发脚本。

### 11.1. 删除空的 `<p>` 标记

当您将文档转换为 HTML 格式时，转换器可能会创建空的 `<p>` 标记。Flare XML 编辑器有时也会创建空的 `<p>` 标记。tidy 实用程序有一个删除空段落的选项，但您不能在包含专有 MadCap XML 的 HTML 文件上使用 tidy。因此，有一个脚本来执行此操作非常方便。

### 注意

Flare XML 编辑器可能会创建带有指示分页符的 class 属性的空段落，并且有时会创建带有 id 属性的空段落。为了保留此信息，此脚本不会删除包含属性的 `<p>` 标记。

示例 11.1 中的脚本会从当前目录中的每个 HTML 文件中删除空的 `<p>` 标记，并在每个文件更新时输出一条消息。

### 示例 11.1 – 删除空的 `<p>` 标记的脚本

```php
<?php
/**
* In Flare it is easy to accidentally create empty
* <p> tags (or <p> tags with only an nbsp).
* Search current directory for empty <p> tags
* with no class or id attributes and remove them.
* © 2017 Moneris Solutions Corporation, CC-BY-NC-SA 4.0
*/
error_reporting(E_ERROR);
//find all HTML files in the current directory
foreach (glob("*.{xhtml,html,htm}", GLOB_BRACE) as $file) {
    $d = new DOMDocument();
    $d->formatOutput = true;
    $changed = false;
    // Load document
    $d->load($file);
    $xpath = new DOMXPath($d);
    $ns = $d->documentElement->namespaceURI;
    if ($ns) {
        $xpath->registerNamespace("ns", $ns);
        $nodelist = $xpath->query("//ns:p[not(@*) and
        normalize-space(text())='' and not(*)]"); ①
    } else {
        $nodelist = $xpath->query("//p[not(@*) and
        normalize-space(text())='' and not(*)]");
    }
    // loop through list here
    if ($nodelist->length() > 0) {
        foreach ($nodelist as $node) { ②
            $parent = $node->parentNode;
            $parent->removeChild($node);
            $changed = true;
        }
    }
    if ($changed) {
        $d->save($file);
        echo "Updated $file.\n";
    }
}
?>
```

- 1. 此查询选择没有属性、没有文本（空白除外）且没有子节点的 `<p>` 标记。要保留仅包含注释的 `<p>` 标记，请在该行（最终 "]" 之前）添加以下代码：and not(./comment())

- 2. 此循环删除前一个 XPath 查询选择的标记。如果您不是 XPath 专家，另一种方法可能是不错的选择，即选择所有 `<p>` 标记，然后在此循环中运行一系列测试并删除符合所需条件的标记。

### 11.2. 改进搜索结果

Flare HTML 目标具有搜索功能，通常最好将此功能提供给读者。与其他搜索引擎一样，Flare 搜索使用 `<title>` 标记的内容作为返回结果的链接文本。如果 Flare 源文件中没有 `<title>` 标记，Flare 会创建一个并在生成输出时将顶级标题标记复制到其中。

在 Flare 内，您可以创建没有 `<title>` 标记的主题文件。由于在这种情况下，Flare 会自动从顶级标题创建 `<title>` 标记，因此 `<title>` 和标题始终匹配。

但是，在 Flare 外部创建的 HTML 文件通常有 `<title>` 标记，因为没有它就无法拥有有效的 XHTML 页面。当您将文档转换为 HTML 并将其导入 Flare 时，`<title>` 和顶级标题很容易不同步。

这两个元素之间的差异可能会误导读者，并且由于某些目标（例如 WebHelp）仅返回 `<title>` 标记的内容，因此此标记的准确性很重要。由于 `<title>` 不易显而易见，您可能不知道它何时与标题不匹配。因此，拥有另一种确定 `<title>` 和标题何时不一致的方法很有用。

如果您未按第 5.2 节，“HTML `<title>` 标记”中所述删除 `<title>`，则可以使用此脚本创建一个网页，显示 `<title>` 和标题不匹配的所有文件。此脚本忽略没有 `<title>` 标记的文件。

### 示例 11.2 – 识别不匹配标题的脚本

```php
<?php
/**
 * Compare titles to header tags.
 * Identify pages where they differ.
 * Search utility in Flare shows the
 * value of the header so this mismatch can be
 * misleading.
 * © 2017 Moneris Solutions Corporation, CC-BY-NC-SA 4.0
 */
error_reporting(E_ERROR);
$dest = "_titles.html"; ①
//create array of headers, key is file name
$headers = getHeaders();
$contents = findDifferences($headers);
file_put_contents($dest, $contents);
exec("firefox $dest"); ②
/end main
/**
 * Create an array of headers
 * @return Array
 */
function getHeaders() {
    $headers = Array();
    foreach (glob("./*.{xhtml,html,htm}", GLOB_BRACE) as $file) {
    $file = basename($file);
    $query = "/*[self::ns:h1 or self::ns:h2 or self::ns:h3]"; ③
    $nodelist = getNodes($file, $query);
    //get the first item
    if ($nodelist->item(0)) {
        //file as key, header as value
        $headers[$file] = $nodelist->item(0)->nodeValue;
    } else {
        $headers[$file] = "";
    }
    }
    return $headers;
}
/**
 * Compare the array of headers to the title.
 * @param Array $headers The array of headers
 * @return $contents The HTML page
*/
function findDifferences($headers) {
$s = " style=\"font-family: Courier;\n";
$contents = "<html><body $s><h1>Title &amp; Header Differences</h1>";
//find all HTML files in the current directory
foreach (glob("*.{xhtml,html}", GLOB_BRACE) as $file) { ⑤
$file = basename($file);
$query = "//ns:title";
$elements = getNodes($file, $query);
if ($elements->item(0)) { //only concerned where there's a title ⑥
//strip out whitespace
$title = preg_replace('/\s+/', '', $elements->item(0)->nodeValue);
$header = preg_replace('/\s+/', '', $headers[$file]);
if ($title != $header) { ⑧
$message = "Mismatch in " . $file;
$length = strlen($message);
$contents .= "<br /><p>". $message . "</p>\n";
$contents .= "<p>". str_repeat("-", $length) . "</p>\n";
$contents .= "<p> &nbsp;title: " . $elements->item(0)->nodeValue;
$contents .= "<br />header: " . $headers[$file] . "</p>\n";
}
}
$contents .= "</body></html>";
return $contents;
}
```

```
/**
* Execute query and return node list
* @param string $file The file name
* @param string $query The query to execute
* @return DOMNodeList
*/
function getNodes($file, $query) {
$d = new DOMDocument();
$d->load($file);
$xpath = new DOMXPath($d);
$ns = $d->documentElement->namespaceURI;
if ($ns) {
$xpath->registerNamespace("ns", $ns);
} else {
// remove "ns:"
$query = str_replace("ns:", "", $query);
}
$nodes = $xpath->query($query);
return $nodes;
}
?>
```

- 1. 输出文件名不应与其他主题文件名冲突。如果冲突，请更改它。

- 2. 如果 Firefox 在您的路径中，此行将打开输出文件。根据您的环境必要时更改此内容。

- 3. 查找第一个标题标记。此脚本不会查找大于 `<h3>` 的标记。

- 4. 将第一个标题用作关联数组中的值。如果未找到标题，则将值设置为空字符串。使用文件名作为键。

- 5. 再次遍历文件，以便将 `<title>` 标记的文本与标题文本进行比较。

- 6. 仅当存在 `<title>` 时，才在标题和 `<title>` 之间执行比较。如果没有 `<title>`，则无需担心混淆。

- 7. 从标题和 `<title>` 中删除空白，以便进行准确比较。

- 8. 如果不匹配，则捕获文件名并记录差异。如果根本没有差异，输出页面将仅显示页面标题“标题与标题差异”。

运行此脚本并将输出文件加载到浏览器后，您应该会看到类似示例 11.3 的内容。

### 示例 11.3 – 示例 11.2 的示例输出

标题与标题差异

about.css.controls.html 中存在不匹配





title: 样式
header: Flare 特定样式

## flglo.html 中的不匹配

title: 创建 Flare 术语表
header: 创建术语表

### 11.3. 将注释转换为批注

如果要向 XML 文档添加注释，可以将其括在如下形式的注释块中：

```
<!-- Comment text -->.
```

Flare 还支持使用批注向文档添加注释。Flare 批注的优势在于它们在 Flare XML 编辑器中可见，并可使用项目分析工具轻松定位。

MadCap 批注具有以下结构：

### 示例 11.4 – <MadCap:annotation> 标签

```
<MadCap:annotation
 MadCap:createDate="2017-01-06T09:47:15.8548167-04:00"
 MadCap:creator="Your.Name"
 MadCap:initials="YN"
 MadCap:comment="This term is not yet defined."
 MadCap:editor="Your.Name"
 MadCap:editDate="2017-01-06T09:47:27.0019313-04:00">
 Text for annotation goes here.
</MadCap:annotation>
```

如示例 11.4 所示，<MadCap:annotation> 标签具有多个属性，并围绕其批注的内容进行包装。

示例 11.5 中的脚本将所有以 <!--Annotation: 开头的注释转换为 Flare 批注。它在当前目录中对所有 HTML 文件进行操作。通过仅转换标记的注释，您可以选择要转换为 Flare 批注的注释。

如果您在 Flare 外部编辑主题并想要添加批注，此脚本也很有用。由于具有众多属性，手动实现 <MadCap:annotation> 很麻烦。相反，您可以添加以 'Annotation:' 开头的注释，然后稍后运行示例 11.5 中的脚本将该注释转换为批注。

### 示例 11.5 – 创建批注的脚本

```
<?php
/**
 * Convert comments to annotations for all files in the current directo
 * <!---Annotation: ... --> becomes a <MadCap:annotation>
 * Change the value of the $username and $initials variables
 * © 2017 Moneris Solutions Corporation, CC-BY-NC -SA 4.0
 */
error_reporting(E_ERROR);
$username = "YourName"; ①
$initials = "YN";
$tz = "America/New_York"; ②
//find all HTML files in the current directory
foreach (glob("/*.{xhtml,html,htm}", GLOB_BRACE) as $file) {
    $changed = false;
    $d = new DOMDocument();
    $d->load($file);
    $xp = new DOMXPath($d);
    //no namespace
    $nodelist = $xp->query('//comment()');
    //check that there is something in the list
    if ($nodelist->length > 0) {
        foreach ($nodelist as $node) {
            //check begins with "Annotation:"
            $quest = trim (substr($node->nodeValue, 0, 11));
            if ($quest == "Annotation:") { ③
                $note = $d->createElement('MadCap:annotation');
                $note->setAttribute ( "MadCap:creator", $username); ④
                $note->setAttribute("MadCap:initials", $initials);
                //MadCap:createDate="2017-01-01T14:13:16.7693023-04:00"
                date_default_timezone_set($tz);
                $date = date('Y-m-d\TH:i:s');
                $note->setAttribute("MadCap:createDate", $date);
                $note->setAttribute("MadCap:comment", $node->nodeValue);
                //$note->setAttribute("class", "annotation"); ⑤
                $node->nodeValue = htmlentities($node->nodeValue); ⑥
                $parent = $node->parentNode;
                $parent->replaceChild($note, $node);
                $changed = true;
            }
        }
    }
    if ($changed) {
        $d->save($file);
        echo "Saved $file.\n";
    }
}
?>
```

① 请确保将此变量和以下变量初始化为合适的值。

- 2. 在使用 `date_default_timezone_set` 函数设置当前日期和时间之前，必须先设置时区。
- 3. 仅转换以 'Annotation:' 开头的注释。
- 4. 在此处分配创建者的姓名。
- 5. 对于 Flare 12 及更高版本，请取消此行的注释。有关更多信息，请参阅“突出显示批注”。
- 6. 将注释文本设为批注的文本节点，并将任何适用字符转换为实体。如果您不希望 MadCap 批注在输出中可见，请注释掉此行。（您的注释不会出现在 PDF 输出的正文中，但会出现在“注释”侧边栏中。）您仍可以使用项目分析查找批注，且 HTML 注释将保存在 `MadCap:comment` 属性中。

### 突出显示批注

在 Flare 12 中，您可以向 Flare 批注添加 `class` 属性，并设置其在打印输出中的外观。要为 PDF 输出执行此操作，请执行以下步骤：

- * 在 PDF 目标编辑器的“高级”选项卡中将“保留修订”设置为开启，或在 XML 文件中将 `PrintedOutput` 元素上的 `PreserveTrackedChanges` 属性设置为 `true`。
- * 通过取消第 5 行的注释为您的批注创建一个类。
- * 在 CSS 中通过添加如下声明来为此类设置样式：

```
.annotation {
    background-color: yellow;
}
```

这会在 PDF 输出中为批注添加黄色背景。按照相同步骤可突出显示 Word 输出中的更改。

### 11.4. 格式化 JSON 文本

当函数返回一个 *JavaScript 对象表示法*（JSON）对象时，数据通常是未格式化的文本。手动格式化 JSON 既困难又容易出错。示例 11.6 中的脚本可格式化已包装在 `<pre class="json">` 标签中的 JSON 代码。

### 示例 11.6 – 格式化 JSON 的脚本

```
<?php
/**
 * Format JSON uniformly. If it is already formatted,
 * remove the formatting and repeat.
 * Pass in a file name. Any <pre> tags must have the
 * class attribute set to "json".
 * @param string $argv[1] The name of the file
 */
$source = $argv[1]; ①
$d = new DOMDocument();
$d->load($source);
$xpath = new DOMXPath($d);
//check for namespace
$ns = $d->documentElement->namespaceURI;
if($ns) {
    $xpath->registerNamespace("ns", $ns);
    //find all json pre tags
    $elements = $xpath->query("//ns:pre[@class='json']"); ②
} else {
    $elements = $xpath->query("//pre[@class='json']");
}
for ($i = 0; $i < $elements->length; $i++) {
    $element = $elements->item($i);
    $content = $element->textContent;
    //remove newlines, any existing formatting
    //this is not strictly necessary, pretty_print is
    //pretty versatile
    $content = trim(preg_replace('/\s+/', ' ', $content));
    $newcontent = "";
    $newcontent = pretty_print($content); ③
    //assign data to text node
    if ($newcontent != "") {
        $newcontent = "\n" . $newcontent . "\n";
        $element->replaceChild(new DOMText($newcontent),
            $element->FirstChild); ④
    }
}
$d->save($source);
/**
 * Format a JSON string for pretty printing. Adapted from
 * http://stackoverflow.com/questions/6054033/pretty-printing-json-with
 * @param string $json Unformatted JSON
 * @return string Formatted JSON
 */
function pretty_print($json) { ⑤
    $result = '';
    $level = 0;
    $prev_char = '';
    $tab = ' '; ⑥
    $in_quotes = false;
    $ends_line_level = NULL;
    $json_length = strlen( $json );
    for( $i = 0; $i < $json_length; $i++ ) {
        $char = $json[$i];
        $new_line_level = NULL;
        $post = "";
        if ( $ends_line_level !== NULL ) {
            $new_line_level = $ends_line_level;
            $ends_line_level = NULL;
        }
        if ( $char == '"' && $prev_char != '\\' ) {
            $in_quotes = !$in_quotes;
        } else if ( !$in_quotes ) {
            switch ( $char ) {
            case '}': case ']':
                $level--;
                $ends_line_level = NULL;
                $new_line_level = $level;
                break;
            case '(': case '[':
                $level++;
            case ',':
                $ends_line_level = $level;
                break;
            case ':':
                $post = " ";
                break;
            case " ": case "\t": case "\n": case "\r":
                $char = "";
                $ends_line_level = $new_line_level;
                $new_line_level = NULL;
                break;
            }
        }
        if ( $new_line_level !== NULL ) {
            $result .= "\n".str_repeat( "\t", $new_line_level );
        }
        $result .= $char.$post;
        $prev_char = $char;
    }
    return $result;
}
?>
```

- 1 将输入文件名作为参数传递给此函数。
- 2 <pre> 标签必须将 class 属性设置为 json。
- 3 调用 pretty_print 函数，该函数格式化 <pre> 标签的内容。





- 4 将原始 JSON 文本替换为格式化的 JSON 文本。
- 5 改编自 Kendall Hopkins 在 stackoverflow 网站上发布的代码。
- 6 将制表符定义为两个空格。根据需要进行调整。

### 警告

仅在包含纯文本且不含任何标记的 `<pre>` 标签中使用此脚本。如果文本中嵌入了其他 HTML 标签，则该脚本将无法工作。在使用此脚本之前，请备份您的文件，或者如果您使用版本控制软件，请提交任何未提交的更改。

此脚本不会格式化格式错误的 JSON，因此您可以使用它来验证 JSON 代码块。

### 11.5. 设置最大行长度

对于 PDF 等固定宽度输出格式，`<pre>` 等逐字标签中的长代码行可能会出现问题；如果行长度超过页面边距，内容将被截断。调整长行并不困难，但是，当您使用 XInclude 等方式自动包含逐字内容时，还必须自动检测和处理长行。

CSS 提供了一种解决方案：添加类似 `pre {white-space: pre-wrap; }` 的媒体打印样式。此样式允许 `<pre>` 标签中的文本换行。但是，此解决方案不会向读者指示已引入换行，并且您无法控制换行发生的位置。示例 11.7 中的脚本在固定位置换行，因此行不会被截断。与示例 11.6 类似，您应仅将此脚本与 `<pre>` 标签包围的纯文本内容一起使用。但是，与示例 11.6 不同，此脚本处理所有 `<pre>` 标签，而不仅仅是 class 属性设置为 json 的标签。

### 示例 11.7 – 用于换行长行的脚本

```
<?php
/**
 * Find pre tags with long lines and break them using the &#raquo; char.
 * @param string $argv[1] The file being processed
 */
$source = $argv[1];
$wrap = 78; [1]
$d = new DOMDocument();
$d->load($source);
$xp = new DOMXPath($d);
$ns = $d->documentElement->namespaceURI;
if ($ns) {
    $xp->registerNamespace("ns", $ns);
    $elements = $xp->query('//ns:pre');
} else {
    $elements = $xp->query('//pre');
}
for ($i = 0; $i < $elements->length; $i++) {
    $element = $elements->item($i);
    $content = $element->textContent;
    $newcontent = truncate($content, $wrap);
    if ($newcontent != "") { //assign data to text node
        $element->replaceChild(new DOMText($newcontent), $element->firstChild); [2]
    }
}
$d->save($source);
/**
 * Wrap lines at $wrap chars
 * @param string $all The entire text node
 * @param integer $wrap The character count where lines should wrap
 * @return string The text node with new line breaks if needed
 */
function truncate($all, $wrap) {
    $array = explode("\n", $all); [3]
    $contents = "";
    foreach ($array as $val) {
        if (strlen($val) > $wrap) {
            $val = wordwrap($val, $wrap, ">\n", true); [4]
        }
        $val .= "\n";
        $contents .= $val;
    }
    $contents = trim($contents, "\n");
    return $contents;
}
?>
```

- 1 根据您的情况设置此变量。如果您使用较小的字体大小，可能需要增大此值。
- 2 用重新格式化的文本替换原始文本节点。
- 3 将文本字符串转换为行数组，以便每行可以单独处理。
- 4 传递给 `wordwrap` 函数的参数为：
  - $val – 输入文本字符串
  - $wrap – 字符串将换行的位置
  - `\n` – 用于指示输出中换行的字符。`\n` 表示换行符。
  - true – 一个布尔值，指示如果断点发生在单词内部，函数是否可以拆分单词。对于某些文本，您可能希望将此值更改为 false。如果正在处理的文本空格相对较少，请保持此值为 true。

### 11.6. 自动化构建过程

如果您动态创建文件或使用脚本预处理文件，则需要在构建目标之前运行这些脚本。幸运的是，您可以创建批处理文件来运行脚本并执行 madbuild.exe。madbuild.exe 命令位于 Flare.app 目录中，它接受 -project 选项来指定要构建的项目。可选开关 -target target_name 告诉 Flare 构建一个目标而不是所有目标。

此命令的早期版本带有 -log 选项，当设置为 true 时，会生成日志文件。Flare 10 之后，此选项不再可用；Flare 会自动创建日志文件。日志文件的扩展名为 .mcLog，如果您未更改默认设置，可以在目标的 Output 目录中找到它。

您可以在脚本中使用 madbuild.exe 来自动化文档构建。例如，您可以创建一个脚本来更新存储库、XIncludes 文件、运行本章中描述的脚本等，然后运行 madbuild.exe。您可以使用 Windows 任务计划程序来安排无人值守构建，例如，当您需要创建每日构建或构建耗时较长时。[11]

### 11.7. 构建前/后进程（Flare 2016 r2 及更高版本）

从 Flare 2016 r2 版本开始，您可以触发在文档构建之前或之后执行脚本。MadCap 将此功能称为“构建前/后进程”。构建前命令非常适合与本章中提供的一些脚本一起使用。

要创建命令，请打开所需输出类型的目标编辑器，然后单击“构建事件”选项卡。在“构建前事件命令”窗口中输入要执行的命令。图 11.1 显示了执行示例 7.7“创建打印术语表脚本”中脚本的命令。

### 图 11.1 – 构建事件

![](img/778bbca9afe8715a0e53d695f3ecc4ce_124_0.png)

图 11.1 中的第一个命令将当前目录更改为术语表主题文件所在的位置。将目录 `C:/path/to/Content/flare/gloss_entries` 替换为项目的正确目录路径。在此窗口中，您可以使用正斜杠或反斜杠作为目录分隔符。

示例中的第二个命令调用示例 7.7 中的 PHP 脚本。该脚本将 `.flglo` 文件作为参数（请参阅示例中的第三行[12]）。同样，根据需要调整脚本和术语表文件的路径名称。

您可以在任一构建窗口中使用以下预定义变量：

- TargetName
- ProjectName
- ProjectDirectory
- OutputDirectory

只能使用这四个变量；不允许使用其他变量，包括用户定义的变量。要插入变量，请将光标放在所需位置，然后单击“插入构建变量”按钮。例如，在图 11.1 中，您可以使用 `${ProjectDirectory}` 代替术语表主题目录的字面路径，例如：

```
${ProjectDirectory}/Content/gloss_entries
```

您还可以创建批处理文件并从此窗口执行它。

[11]有关 **madbuild.exe** 命令的详细讨论，请参阅 MadCap Flare for Programmers[Tregner, 2015] 和 Flare Project Guide[MadCap Project, 2016]。

[12]由于显示行长度有限，示例中的 PHP 调用似乎分成了两行。但是，您应将命令作为单行输入。

## 第 12 章 脚本创建项目

尽管您可能从《哈利·波特》中学到了什么，但巫师并不像传说中那么神奇。他们可以轻松执行一次性操作，但如果您有许多项目要导入，创建脚本是有意义的。有些任务无法自动化，但许多任务可以编写脚本，以这种方式创建项目可以节省时间并提高准确性。

到目前为止，我们已经了解可以：

- 从现有 HTML 目录创建 Flare 目录
- 从 HTML 术语表创建 Flare 术语表文件
- 将 HTML 文件直接复制到项目中
- 在 Flare 项目中使用您自己的 CSS 文件

本章描述了您需要执行的任务，并确定了为了创建完整的 Flare 项目需要更改的 XML 文件。它不提供示例脚本；任何示例脚本都需要进行大量编辑才能满足您的需求。

如果您可以像前几章中描述的那样操作 HTML 文件，那么使用脚本创建新的 Flare 项目可以相当简单。第一步是导出可用作项目原型的项目。

### 12.1. 导出项目

如果您有一个使用常用设置的现有项目，可以导出该项目以创建原型。您可以通过从 `Content` 和 `Project` 目录中复制选定文件来完成此操作，但使用 Flare 界面要容易得多。

要从 Flare 界面创建原型项目，请在“文件”菜单下选择“导出项目”选项。这将打开导出项目向导。

在初始屏幕上，为您的原型命名并选择新项目路径。在“导出来源”下拉列表框中，选择“选择文件”选项。这样您可以从 `Content` 和 `Project` 目录中选择任何或所有文件或目录。

您还需要从“输出：”下拉列表框中选择输出类型。选项为：Zip 文件、项目文件、项目模板和增强现实项目。选择项目文件，如果您计划从其他项目创建类似原型，请选中“保存设置”复选框。

接下来，您可以选择将变量和代码片段转换为文本。此选项会将变量和代码片段的内容原位嵌入。当您的内容文件引用变量或代码片段，但您不想导出包含那些



变量或代码片段。

进入下一屏幕后，您可以从 `Content` 目录中的文件进行选择。您应该会看到类似于图 12.1 所示的屏幕：

### 图 12.1 – 导出内容文件

![](img/778bbca9afe8715a0e53d695f3ecc4ce_127_0.png)

展开目录以选择要在原型中保留的文件和要排除的文件。您可能想要保存的文件包括：CSS 文件、页面布局、母版页、代码片段和图像文件。另一方面，大多数主题文件都特定于某个特定项目，因此您可能会跳过其中的大部分文件。

单击“下一步”将进入用于从 `Project` 目录选择文件的屏幕。您无疑不希望保留 `Project\TOCs` 目录中的 TOC 文件，因为它们与特定内容文件相关。否则，请根据需要选择或丢弃文件。如果不确定，请选择一个文件——从原型中删除文件很容易。完成后，单击“完成”按钮。

### 12.2. 审查导出的项目

创建原型项目后，您应该审查每个文件，并决定是保留原样、修改还是删除。您可能会发现只需要某些文件的部分内容。例如，如果您导出了术语表，其中一些术语可能特定于项目，应予以删除。以下是一些需要特别注意的项目：

- **图像文件：** 保留跨不同项目使用的图像文件，例如公司徽标或背景图像。
- **母版页中的嵌入内容：** 查找可以用变量或代码片段替换的纯文本。
- **特定于打印的页面布局：** 如果原型仅用于 HTML 输出，请删除它们。
- **代码片段：** 如果尚未嵌入代码片段，请保留它们。
- **CSS 样式：** 某些样式适用于多个项目，但您可能需要编辑 CSS。
- **MasterStylesheet 属性：** 如果未复制母版样式表，请更新项目文件的 `MasterStylesheet` 属性。此过程在“第 12.5 节 从原型创建新项目”中有所描述
- **标题页：** 您可能可以使用现有标题页的格式，但内容可能需要更改。
- **条件：** 某些条件适用于多个项目。但是，您可能需要更新特定于项目的条件。
- **链接的主题：** 如果术语表包含链接主题，请务必导出主题文件。如果您使用的是 Flare 12 或更高版本，请考虑将条件与术语表一起使用。
- **皮肤文件：** 术语表文件的存在或缺失可能需要更改皮肤文件。皮肤更改在“第 12.5 节 从原型创建新项目”中有所讨论
- **目标文件：** 您可能不需要更改 HTML 目标文件，但可能需要更改 PDF 和 Word 目标。请参见“第 12.3 节 创建 PDF 目标”
- **TOCs 目录：** 该目录通常为空，至少对于 HTML 输出而言，因为 TOC 文件通常特定于项目。
- **变量：** 审查以确定变量是否适用于多个项目并可保持不变，还是应分配每个项目都会更改的通用值。此操作方法在“第 12.4 节 创建文档标题”中有所演示
- **项目文件：** 项目文件尤其重要。每次创建新项目时，都必须更改此文件的名称。您可以在每次创建新项目时从头开始创建此文件，但从现有文件开始可能更容易。

您可能需要不止一个原型项目，并且在找到适合您的原型或原型之前，可能需要尝试多次。幸运的是，创建多个原型目录很容易，您随时可以删除原型目录并重新开始。

### 12.3. 创建 PDF 目标

导出 PDF 目标时，您需要进行一些更改。例如，如果您在原始项目中分配了输出文件名，则可能需要更改它，这可以通过用户界面完成。

您也可以使用文本编辑器更改 XML 目标文件（`.fltar`）根节点的 OutputFile 属性来分配输出文件名，但我建议您第一次使用用户界面，以便熟悉目标属性。具体操作是：在 Flare 中打开新项目并选择 PDF 目标。在目标编辑器中打开它，单击“常规”选项卡；您应该会看到类似于图 12.2 的内容：

### 图 12.2 – PDF 目标编辑器

![](img/778bbca9afe8715a0e53d695f3ecc4ce_129_0.png)

### 注意

图 12.2 摘自 Flare 12。版本 11 不提供“允许本地样式表”复选框，并且不支持输出文件：表单字段中的变量。

在 Flare 2016 r2 中，目标编辑器还有一个“生成事件”选项卡。有关此功能的说明，请参见“第 11.7 节 生成前/生成后流程（Flare 2016 r2 及更高版本）”

使用目标编辑器中的选项卡设置属性。以下是最常用的选项卡：

- **常规：** 如果您只有一个 TOC 文件，则无需担心母版 TOC 文件名。同样，如果您导出了页面布局和样式表，则无需关心母版页面布局和母版样式表属性。但是，输出文件属性默认为项目名称。您可能希望将其更改为适合当前项目的值。在 Flare 12 中，您可以将此字段设置为变量。另外，请注意“自动同步”复选框。如果您需要在 Flare 生成输出时更新导入的 HTML 文件，请不要禁用自动同步。
- **术语表：** 此选项卡调整 PDF 目标的术语表属性。
- **高级：** 此选项卡设置 TOC、术语表和索引代理。如果您不自定义这些元素，可以从此选项卡自动包含它们。
- **PDF 选项：** 除其他外，此选项卡设置文档标题和作者等元数据。您可能需要更改其中的大多数属性。要在 PDF 阅读器的“书签”窗格中显示书签，请设置“在书签窗格中包含非 TOC 书签”选项。

要使用脚本进行此类更改，您需要更改 PDF 目标文件。目标文件使用 .fltar 扩展名，位于 Project\Targets 目录中。示例 12.1 显示了一个示例 .fltar 文件。

### 示例 12.1 – 示例 PDF .fltar 文件

```
<?xml version="1.0" encoding="utf-8"?>
<CatapultTarget
    Version="2"
    Comment="New Target"
    Type="PDF"
    Destinations=""
    InjectEmptyPages="true"
    ConditionTagExpression="exclude[General.online] "
    Medium="print"
    PatchHeadingLevels="false"
    MasterPageLayout="/Content/Resources/PageLayouts/normalPage.flpgl"
    GlossaryTermConversion="marked"
    DisableAutoSync="false"
    OutputFile="[%=General.title%]"> ①
<PrintedOutput
    CollapseMargins="true"
    GenerateTOCProxy="false"
    GenerateIndexProxy="false"
    GenerateGlossaryProxy="false" /> ②
<PDF
    ShowUsedBookmarks="false"
    PageLayout="SinglePage"
    TitleBar="FileName" />
<Glossaries />
<DocumentProperties ③
    Title="[%=General.title%]"
    Author="[%=General.author%]"
    Subject="[%=General.subjects%]" />
</CatapultTarget>
```

- ① 要设置 PDF 目标的输出文件名，请设置 CatapultTarget 元素的 OutputFile 属性。从 Flare 12 开始，您可以将其设置为变量。使用变量可能比更新 PDF 目标文件更容易。请注意从 XML 文件内部引用变量时使用的语法。将值分配给变量的脚本在“第 12.4 节 创建文档标题”中有所描述
- ② 通过将 <PrintedOutput> 标记的 GenerateGlossaryProxy 属性设置为 True 来包含术语表代理。您可以对其他代理属性执行相同操作。
- ③ 要更改文件元数据，请更改 DocumentProperties 属性。您可以在 PDF 阅读器中查看这些属性；例如，在 Adobe Reader 中，您可以从“文件”菜单下的“属性”菜单项查看它们。使用 Flare 12，您可以为这些属性使用变量。

### 12.4. 创建文档标题

通过 Flare 用户界面创建 PDF 文档时，您需要添加文档名称。上一节展示了如何使用变量和 Title 属性来完成此操作。但是，您还需要在内容文件、标题页和可能的页面页脚中设置文档名称或标题。在 Flare 中，使用变量可以轻松完成此操作。

在生成时设置变量的值比操作主题文件的内容要容易得多，尤其是在不同位置引用同一变量时。您可以通过更改一个 CatapultVariableSet 文件中的一个变量来更新整个项目。例如，您可以使用 Flare UI 定义一个名为 title 的变量但不为其分配值。结果是一个 Flare 变量定义文件，如下所示：

### 示例 12.2 – 具有一个空变量的变量定义文件

```xml
<?xml version="1.0" encoding="utf-8"?>
<CatapultVariableSet>
<Variable Name="title"></Variable>
</CatapultVariableSet>
```

在整个项目的适当位置插对此变量的引用，例如：

```html
<p class="DocumentTitle"><MadCap:variable name="General.title" /></p>
```

### 注意

从主题文件内部引用变量名时，使用不带文件扩展名 (.flvar) 的变量集文件名，后跟变量名。示例 12.2 假设 title 变量定义在名为 General.flvar 的文件中。您也可以从页面布局和母版页引用变量。

使用示例 12.3 中的脚本在生成时设置 title 变量的值。

### 示例 12.3 – 设置变量值的脚本

```php
<?php
```





```php
/**
 * Set a document name at runtime by assigning
 * a value to a variable.
 * @param $argv[1] string The .flvar file name
 * @param $argv[2] string The value for the document name
 */
if ($argc != 3){
    echo "Incorrect number of parameters.";
    exit(1);
}
$source = $argv[1]; ①
$value = $argv[2]; ②
$doc = new DOMDocument();
$doc->load($source);
$xpath = new DOMXPath($doc);
//find variable
$nodes = $xpath->query("//Variable[@Name='title']"); ③
//create text node
$text = $doc->createTextNode($value);
//there should only be one variable with this name
$nodes->item(0)->appendChild($text); ④
$doc->save($source);
?>
```

① 如果使用变量设置文件的完整路径，可以从任何目录运行此脚本。

② 要分配给 `title` 变量的值。

③ XPath 查询将查找 `Name` 为 "title" 的变量。

④ 将文本节点追加到变量。

### 12.5. 从原型创建新项目

现在我们已经了解了如何创建原型，让我们看看如何使用该原型创建新项目。自然，您需要进行的更改取决于您的特定项目和导出的原型。同样，从原型创建新项目的步骤也会有所不同。但是，一般来说，创建新项目的脚本具有以下步骤：

- 1. 创建一个带有新项目名称的目录，并将原型目录的内容复制到此目录。
- 2. 将项目文件（.flprj 文件）的名称更改为项目的名称。
- 3. 为任何变量分配值。（注意在 Flare 11 中使用变量的限制。）
- 4. 如果原型不包含 CSS 文件，请将新 CSS 文件复制到 Content\Resources\StyleSheets 目录。
- 5. 如果使用新 CSS 文件，请在项目文件或目标文件中设置 MasterStylesheet 属性的值。以下是在项目文件中设置此属性的方法：

```xml
<?xml version="1.0" encoding="utf-8"?>
<MadCapProject Version="1" xmlns:lang="en-us"
MasterStylesheet="/Content/Resources/StyleSheets/flare.css"
/>
```

- 6. 为导入做好 HTML 文件的准备。使用 Flare 界面将 HTML 文件导入 Flare 时，Flare 会检查有效性，纠正任何小错误，并在需要时添加 XML 声明。**如果您手动将 HTML 文件复制到 Flare 项目，这些文件必须是有效的 XML，并且必须有 XML 声明。**

将有效的 HTML 文件复制到 Content 目录或子目录。如果导入 TOC 文件，请务必将 HTML 文件复制到 TOC 中定义的位置。

- 7. 如果有新的 Flare TOC 文件，请将其复制到 Project\TOCs 目录，然后将 Flare 项目文件的 <MadCapProject> 元素的 MasterToc 属性设置为 TOC 文件的名称，如下所示：

```
MasterToc="/Project/TOCs/myimport.fltoc"
```

如果 TOC 文件与目标文件（而非项目文件）关联，请更改目标文件的 MasterToc 属性。

- 8. 如果有新的术语表文件，请将其复制到 Project\Glossaries 目录。另外，如果创建 HTML 项目，请确保皮肤中有术语表选项卡。方法是在 Project\Skins 目录中适当皮肤文件的 <MadCapSkin> 元素上设置 Tabs 属性。示例 12.4 包含示例 HTML5 Tripane <MadCapSkin> 元素。

**示例 12.4 – <MadCapSkin> 元素**

```xml
<MadCapSkin Version="2" SkinType="WebHelp2"
Comment="HTML5 skin" Anchors="Width,Height" Width="1116px" Height
Top="130px" Left="560px" Bottom="148px" Right="244px" **Tabs="TOC",**
DefaultTab="TOC" UseBrowserDefaultSize="false"
UseDefaultBrowserSetup="true" RemoveImagesOnSave="true"
EnableResponsiveOutput="false" BrowserSetup="Resizable"
NavigationLinkTop="true" NavigationLinkBottom="true">
...
```

如果术语表使用链接的主题文件，请确保这些文件位于 `Content` 目录的正确位置。例如，如果所有术语表主题文件都在 `Content\glossary_entries` 目录中，那么术语表文件中每个 `<Definition>` 的 `Link` 属性应指向 `/Content/glossary_entries` 目录。如果合适，还应将 `Index` 或 `Search` 添加到 `Tabs` 属性。

- 9. 将任何其他资源复制到 `Content\Resources` 目录。请注意，没有要求将图像文件等资源放置在此目录。例如，可以指向 `Content` 目录中的 `images` 目录。

您可能能够创建一个脚本，该脚本创建项目，打开 Flare，并立即生成 HTML 输出。如果构建失败，请按照 [第 9.6 节，“故障排除”] 中给出的故障排除指南操作。

### 12.6. 创建自定义文档

Flare 鼓励创建类似 DITA 的独立主题。这种主题结合从原型创建项目的功能，暗示了混合和匹配现有主题的可能性——换句话说，就是创建自定义文档。

您将这一想法推进到何种程度，将取决于您的需求和文档的性质。在光谱的一端，这可能只是意味着从现有项目导入主题，然后将它们排列以创建自定义文档。这可以让您以很少的努力获得新文档，并且，如果自动同步导入的主题，Flare 将在每次重新生成自定义文档时应用更新。

在光谱的更雄心勃勃的一端，您可能能够在不使用 Flare UI 的情况下即时构建文档。您可以创建一个界面，让任何用户（即使不熟悉 Flare 的用户）都能创建自定义文档。创建此类文档的步骤如下：

- 1. 将原型项目复制到新目录。
- 2. 为复制的项目创建一个空目标文件。
- 3. 创建通用标题页、版权声明和其他前言内容。
- 4. 确保任何现有主题都是独立页面，并且具有准确描述其内容的元数据。
- 5. 创建一个（Web）界面，允许用户搜索文档文件并识别感兴趣的主题。
- 6. 让用户选择并排列主题顺序，并为自定义文档分配标题。您可以使用 [示例 12.3] 脚本将标题值分配给文档页面中已嵌入的变量。
- 7. 创建一个 Flare TOC 文件，如 [第 6 章] 中所述，并将其复制到 `Project\TOCs` 目录。
- 8. 将用户识别的主题文件复制到项目的 `Content` 目录。
- 9. 使用 madbuild.exe 生成新文档，然后下载它或将其发布到可访问的位置。

您将这一想法推进到何种程度取决于您的需求和情况，但也许最重要的是，这取决于您的文档是否模块化和可重新配置。

## 具有全局项目链接的模板项目

假设您有一个适合在不同项目中使用的代码片段。创建新项目时，您会将此代码片段从现有项目复制到新项目。您有很多项目，因此最终会在不同位置拥有相同文本的多个副本。有时您从一个位置复制，有时从另一个位置复制。偶尔您会对代码片段进行小更改，因此副本略有不同。

有一天，营销部门决定更改代码片段中引用的某个产品的名称。您现在必须找到此代码片段的每个实例并将其更新。您搜索每个项目，找到代码片段，并多次进行相同的更改。不同版本之间的微小差异使情况更加恶化。

很容易看出这种方法的问题所在：它重复、耗时且容易出错。虽然以这种方式处理单个代码片段相对简单，但如果您使用这种方法，很可能已经将许多文件从一个项目复制到另一个项目，使问题变得更大。是否有方法来管理项目，以避免此问题？

模板提供了一个部分解决方案，这当然比剪切和粘贴更不容易出错。但是，使用模板在更新时会让您处于完全相同的情况；您有相同文件的多个副本，并且需要分别更新每个副本。

在单个项目的范围内，变量解决了类似的问题；它们提供了一种通过在一个位置进行一次更改来更新多个位置的方法。是否有办法对跨不同项目使用的文件做类似的事情？





## 第 13 章 Flare 解决方案

如果你将 auto-sync 与导入的 HTML 文件一起使用，那么你就知道它对于在 Flare 外部维护内容有多有用。例如，使用 Javadoc 生成的 Java API 文档，Flare 可以自动包含你对源代码所做的更改。你可以对任何 Flare 文件类型做同样的事情，通过使用 MadCap 称之为“全局项目链接”的功能。你可以使用此功能链接到主题文件、资源文件或结构 XML 文件。此功能让你在一个地方进行单次更改，并更新许多项目中的许多文件。

你可以使用全局项目链接链接到任意数量的项目。你可以从一个项目中选择主题文件，从另一个项目中选择代码片段，从第三个项目中选择 TOC 文件。Flare 还允许你使用现有的工作项目作为源项目。

但是，我推荐一种更简单、更易于管理的方法：创建一个源项目。源项目是用于共享内容的专用项目。你永远不会使用源项目来生成输出。如果你使用专用源项目，当需要更新源文件时，就不会对源文件的位置感到困惑；你会在一个地方找到它们。而且，因为源项目从不生成输出，所以源项目和派生项目的需求之间永远不会存在冲突。[13]

一旦你创建了源项目，你可以将新项目链接到它。做到这一点的最简单方法是创建一个包含全局项目链接的模板，然后为每个新项目使用此模板。步骤如下：

- 1. 创建源项目
- 2. 创建空项目
- 3. 使用全局项目链接向导将源项目链接到空项目
- 4. 将链接的项目保存为模板项目
- 5. 使用此模板创建新项目

本章和接下来的四章解释这些步骤。

### 13.1. 术语

当你使用全局项目链接时，相同的文件会出现在不同的上下文中，这可能导致混淆。为了清晰起见，我使用以下定义：

**源项目：** 用作创建模板维护项目的基础的文件集合。这些文件来自 `Content` 和 `Project` 目录。文件在源项目中维护，并重新导入到从源项目派生的项目中。源项目永远不用于生成输出文件；其唯一目的是作为派生项目的父项目。

**原型项目：** 开发用作其他项目模型的项目。第 12 章中描述的项目是原型项目的一个很好的示例。本章中创建的源项目与原型项目非常相似，如果你创建了原型项目，可以将其用作源项目的起点。这两种项目类型之间的主要区别在于，源项目的设计考虑的是减少文档维护，而原型项目的设计考虑的是便于以编程方式操作。

**模板项目：** 用作派生项目模板的文件集合。要创建模板项目，将源项目中的所有文件导入到空项目中并保存该项目。然后你使用该项目作为模板来创建新项目。使用带有链接文件的模板可以让你在单个位置（即源项目）维护常用文件。从模板创建的项目称为派生项目。

**派生项目：** 从模板项目创建的项目。你创建和使用派生项目来生成输出。请注意，派生项目中的链接内容从源项目管理，并使用项目导入编辑器或自动同步重新导入。

**链接文件：** 派生项目中链接到源项目中文件的文件。只有在源文件更改且链接文件重新导入时，链接文件才会更改；你永远不会从派生项目内更改链接文件。链接文件可以使用项目导入编辑器或自动同步重新导入。

**存根文件：** 源项目中的不完整文件，可用作派生项目中的起始文件。示例是包含封面页和目录页但没有其他内容的 Flare TOC 文件。存根文件被链接，以确保每次创建新项目时，你都能获得最新的文件。但是，一旦创建了新项目，你应该取消链接所有存根文件，并在派生项目中维护它们，而不是在源项目中。

**未链接文件：** 已导入到派生项目但不再链接到源项目的文件。你应该取消链接存根文件以及派生项目中不需要的任何文件。第 15.1.1 节“删除链接”中描述了此操作。

**排除文件：** 存在于源项目中但未导入到派生项目（或已取消链接）的文件。例如，如果源项目中的术语表文件不适合特定的派生项目，你应该将其排除。

如果你计划将现有项目链接到源项目，排除文件尤其重要。已排除的文件永远不会导入到派生项目，除非你更改排除规则，这些规则从项目导入编辑器设置。第 16.2 节“排除文件”中描述了排除文件的方法。

**跳过文件：** 暂时排除导入的文件（参见图 14.3）。如果启用了自动同步，跳过的文件将在下次调用自动同步时导入。跳过文件的危险在于它们可能会覆盖现有文件。使用全局项目链接时，你应该始终排除文件而不是跳过它们。

### 13.2. 自动同步

为了充分利用全局项目链接，你应该使用自动同步。当自动同步开启时，Flare 每次生成目标时都会从任何链接项目更新文件。

链接项目的自动同步与链接 HTML 文件的自动同步类似，但存在重要差异，包括以下几点：

- 当你导入 HTML 文件集时，你导入一个文件夹，并通常将该文件夹中的文件与其他内容文件分开保存。这降低了文件名冲突的概率。使用全局项目链接时，链接文件可能出现在项目中的任何位置，这增加了冲突的可能性。
- 当新 HTML 文件添加到导入的 HTML 文件集的源目录时，它们会自动导入到派生项目中。使用链接项目时，你可以选择排除新文件。
- 你可以将任何类型的文件导入到链接项目中，但使用 HTML 文件集时，你只能导入 HTML 文件（及相关资源）。
- Flare 为 HTML 文件集生成 TOC 文件，但它不会为链接项目生成 TOC。

当内容在 Flare 项目之外维护时，自动同步的好处显而易见。你不必考虑原始文件是否已更改；Flare 在生成输出之前会自动更新你的文件。

通过自动同步，你可以从全局项目链接中获得最大收益。但这并非没有代价：使用自动同步比手动同步文件更具风险。存在你可能意外覆盖文件的危险。这可能以两种方式发生：

- 如果你向源项目添加了与项目中现有文件同名的新文件，Flare 将覆盖你的文件，除非你告诉 Flare 排除该文件。
- 如果你决定将现有项目链接到源项目，你可能会覆盖文件。

如果你了解文件如何从项目中排除，并在添加新源文件时小心，尤其是在更新现有项目时，可以降低这种风险（有关此主题的更多信息，请参见第 16.1 节“准备”）。

### 13.2.1. 链接文件命名约定

当你的项目中的文件名与你链接到的项目中的文件名匹配时，自动同步会覆盖现有文件。使用专用源项目并为链接文件制定文件命名约定，可以极大地减轻这种危险。例如，如果专用源项目中的所有链接文件都以前缀 `lnk_` 开头，并且你从不在未链接文件中使用此前缀，你就永远不会意外覆盖文件。

Flare 将图标与链接文件关联，这可以帮助你识别它们。但是，如果你在 Flare 中使用源代码控制，你会看到源代码控制图标而不是链接文件图标。这很不幸，因为它剥夺了你识别链接文件的简便方法。因此，我建议你使用命名约定来识别链接文件。

### 13.3. 创建源项目

要创建源项目，你需要选择适用于你需求的文件。如果你已经创建了多个项目，你应该清楚地了解源项目中需要什么。本节探讨可能适用于你情况的各种内容和项目文件。

### 13.3.1. 源项目与原型项目

此处描述的源项目与第 12.1 节“导出项目”中描述的原型项目相似，许多文件可能对两者都通用。但是，在决定哪种类型的项目最适合你的情况时，需要考虑一些差异：

- 从链接到源项目的模板创建的派生项目在 Flare 中更易于维护，因为有共享内容。当你有多个项目之间共享且不会针对单个项目进行更改的文件时，它们是很好的选择。
- 从源项目创建的派生项目更便携，并且更容易使用脚本进行操作，因为你不需要处理项目之间的链接内容。它们是创建自定义文档或使用导入的 HTML 内容的项目的良好选择。
- 因为源项目使用自动同步，你可能需要以不同于原型项目的方式构建它们。例如，第 13.3.2.4 节“链接 CSS 文件”描述了如何拆分 CSS 文件以从自动同步中获得最大收益。





同步。

### 注意

MadCap 强烈建议，在创建链接项目时，使用条件来控制要导入的文件。当将文件导入现有项目时，此策略很有意义。但是，当从模板创建新项目时，您会导入所有文件，因此无需应用条件。

## 13.3.2. 为源项目选择内容文件

本节提供了有关在源项目中包含哪些内容文件的指南。

### 13.3.2.1. 主题文件

以下类型的主题文件适用于链接项目：

- **变量或代码片段替换文本的文件**：例如，在标题页上，您可以使用变量来代替标题文本。（要在此类情况下使用变量，您需要包含一个引用这些变量的变量集存根文件。）
- **可重用内容**：如果您的内容设计为可重用，例如，您使用类似 DITA 的主题结构，那么您将拥有适合包含在源项目中的文件。如果其中任何内容是条件化的，请包含一个包含相应条件的 `ConditionTagSet` 文件。
- **目录文件**：包含 TOC 代理的文件是包含在源项目中的自然候选文件。您还可以在此文件中包含其他代理。

### 13.3.2.2. 图像文件

跨多个项目使用的任何图像或图标都应包含在源项目中。这些可能包括：

- 徽标
- 水印图像
- 用于注释和警告的图像

### 13.3.2.3. 代码片段文件

按定义，代码片段文件是包含在源项目中的自然候选文件。

### 13.3.2.4. 链接 CSS 文件

乍一看，将 CSS 文件添加到源项目似乎不合理。每个项目都有独特的样式，将样式添加到链接 CSS 文件可能很别扭，因为每次更改时都需要编辑源文件并更新派生项目。此外，您最终会得到一个充斥着不普遍适用样式的 CSS 文件。最多，CSS 文件似乎只能是一个存根文件。

但是，您可以鱼和熊掌兼得。创建一个在每个项目中都使用的链接 CSS 文件（例如，master.css）。然后，为本地样式创建一个单独的 CSS 文件（例如，local.css）。通过在 master.css 顶部添加如下行，将这两个样式表与一个项目文件关联：

```
@import 'local.css';
```

这行代码从当前目录导入名为 local.css 的样式表。然后，您将 master.css 设置为项目的默认样式表，并将本地样式信息放在 local.css 文件中。

要创建 local.css 文件，请打开文本编辑器并添加以下内容：

```
/* Put project-specific CSS customizations here, and
unlink this file after importing. */
p.test
{
    color: #ff0000;
}
```

将此文件保存为源项目 StyleSheets 目录中的 local.css。由于此文件已导入主样式表，因此其中出现的任何样式都可以在当前项目中使用。

此文件是一个存根文件。因此，当将其导入派生项目时，您应该取消链接，以便您的本地更改不会被覆盖。要确认 local.css 文件在您的项目中可访问，请在 Flare 中选择 local.css 样式表，打开样式编辑器，并查找 p.test 类。

### 警告

如果使用此策略，请务必将项目或目标的主样式表设置为共享 CSS 文件（master.css），而不是本地 CSS 文件（local.css）。共享 CSS 文件中的 @import 语句可确保包含 local.css。

但是，当使用样式编辑器编辑本地样式时，请选择您的本地 CSS 文件（`local.css`），以便您的更改应用于未链接的文件而不是共享文件。由于 `local.css` 在 `master.css` 顶部导入，您无法通过在 `local.css` 中重新声明来覆盖现有样式。如果需要调整现有样式，请在 `local.css` 中创建新类或添加内联样式。

### 13.3.2.5. 布局

您可以调整页面布局和母版页以用于源项目。变量允许您为不同项目使用相同的布局。为此，您在源项目布局文件中包含变量，以表示例如页眉和页脚内容、标题或其他特定于项目的文本。您在每个派生项目中为这些变量定义值。这样做还要求您导入变量集存根文件。

如果从目标文件引用布局，请务必将其包含在源项目中。如果可能，最好在项目级别而不是目标级别分配母版页布局。这样，如果需要更改布局，可以避免取消链接目标文件。

有关为项目文件（`.flprj`）的属性分配值的内容，请参阅 [第 14.2 节，“使用导入 Flare 项目向导”](Section 14.2, “Using the Import Flare Project Wizard”) 的结尾。

### 13.3.2.6. 内容摘要表

表 13.1 包含源项目内容文件的摘要。

### 表 13.1 – 源项目内容文件摘要

| 目的 | 类型 | 扩展名 | 输出 | 存根 | 备注 |
|---|---|---|---|---|---|
| 标题页 | 主题 | (x)htm(l) | 打印 | 否 | 用于打印输出的标准标题页可能会链接到图像文件并引用文档名称和作者等变量。 |
| 目录页 | 主题 | (x)htm(l) | 打印 | 可能 | 目录页可能引用 TOC 代理，也许还会引用列表代理。 |
| 概念 | 主题 | (x)htm(l) | 全部 | 否 | 跨不同项目重用的内容文件。 |
| 水印 | 图像 | png/jpeg/svg 等 | 打印 | 否 | 页面布局的背景图形，例如用于标识草稿版本。 |
| 企业标识 | 图像 | png/jpeg/svg 等 | 全部 | 否 | 跨不同项目使用的企业徽标。 |
| 通用样式 | CSS | css | 全部 | 否 | 共享 CSS 文件。 |
| 本地样式 | CSS | css | 全部 | 是 | 特定于项目的 CSS 文件存根。 |
| 代码片段 | 代码片段 | flsnp | 全部 | 否 | 代码片段文件。 |
| 布局 | 页面布局 | flpgl | 打印 | 否 | 您可能有多个页面布局以应对不同情况。 |
| 布局 | 母版布局 | flmsp | 全部 | 否 | 您可能有多个母版布局以应对不同情况。 |

## 13.3.3. 为源项目选择项目文件

本节提供了有关在源项目中包含哪些项目文件的指南。

### 13.3.3.1. 条件

如果任何链接文件引用条件，则必须包含一个 `ConditionTagSet` 文件。使用此文件处理所有项目共有的条件。如果需要特定于项目的条件，请在创建新项目后创建一个新的 `ConditionTagSet` 文件。

### 13.3.3.2. 术语表文件

术语表文件可能需要也可能不需要是存根文件。如果您有许多项目共有的术语，则在源项目中包含术语表文件可能有意义。对于跨项目不变的词汇，请创建链接术语表文件，如果您使用术语表主题文件，也请包含它们并保留这些文件的路径。对于特定于项目的词汇，您可以创建一个存根文件，在派生项目中取消链接并编辑它。

### 13.3.3.3. 外观

为同一类型的文件使用相同的外观对读者有帮助。如果您包含引用外观的目标文件，则还必须包含该外观。

### 13.3.3.4. 目标

您的目标文件在不同项目之间可能有所不同。如果可能，请对输出文件名等目标配置选项使用变量。但是，目标文件会受到变量无法处理的更改的影响。例如，您可能需要将术语表代理与 PDF 输出一起使用。因此，目标文件可能是存根文件，也可能不是。

如果您包含目标文件，则必须决定是在目标级别、项目级别还是两者都分配样式表和布局。

### 注意

与目标文件不同，项目文件 (.flprj) 不能是链接文件。因此，您可以更改在项目级别设置的属性，而无需担心取消链接。

### 13.3.3.5. Flare 目录文件

如果某些文件始终出现在您的目录文件中，则在源项目中包含目录文件是有意义的。但是，此目录文件（或文件）必然是存根文件，因为您需要编辑它以添加特定于项目的主题。

### 13.3.3.6. 链接文件和变量

变量在为源项目创建文件时起着重要作用，尤其是考虑到 Flare 12 中其扩展的功能。它们使得标题页等原本必须不同的文件可以具有相同的内容。您可以创建变量集文件来定义文档名称、输出文件名和作者名称等变量。变量名称在各项目中是通用的，但它们的值会有所不同。

您可以将变量与文本组合。例如，如果每个目标对输出使用相同的文件名，仅更改文件扩展名，则不需要为每个目标创建单独的变量。相反，您可以创建一个带有基本文件名的变量，并将该变量与每个目标的文件扩展名组合。例如，对于 PDF，您可以使用：

```
[%=General.OutputFileName%].pdf
```

### 13.3.3.7. 适合源项目的项目文件





Table 13.2 包含源项目的项目文件摘要：

Table 13.2 – 源项目的项目文件摘要

| 用途 | 扩展名 | 输出 | 存根 | 备注 |
|---|---|---|---|---|
| 条件 | flcts | 全部 | 否 | 如果需要特定于项目的条件，请添加本地条件标记。 |
| 术语表 | flglo | 全部 | 可能 | 你可能需要一个共享术语表文件，并配合用于特定于项目术语的本地术语表。 |
| HTML 皮肤 | flskn | HTML | 否 | 常用皮肤文件可提供一致的 UI。 |
| 目标 | fltar | 全部 | 可能 | 使用 Flare 12，目标文件中对变量的支持使得在不同项目中拥有共同目标变得更加容易。 |
| 目录 | fltoc | 全部 | 是 | 引用常用页面的目录存根可能很有意义。 |
| 变量 | flvar | 全部 | 是 | 在不同项目中嵌入诸如 `DocumentTitle` 之类的变量，并为每个项目更改其值。 |

[13] 我使用术语 *派生项目* 来指代工作项目——即不是源项目或模板项目的项目。

## 第 14 章 创建模板

创建源项目后，你不能只是将源项目复制到模板中；你需要创建一个链接到源项目的模板项目。本章介绍创建链接模板项目的步骤。这些步骤如下：

- 1. 创建一个空项目。
- 2. 使用导入 Flare 项目向导导入源项目。
- 3. 创建一个模板项目。

### 14.1. 创建空项目

源项目包含所有必需的项目文件。要创建模板项目，你首先需要一个空项目来链接到此源项目。当你使用 Flare 界面创建项目时，Flare 会创建一组默认文件，即使你选择了空模板项目也是如此。你可以使用这个空项目并删除不需要的文件，但在 Flare 之外创建空项目要容易得多。

为此，请执行以下步骤：

- 1. 打开 Windows 资源管理器，在包含其他项目的目录下创建名为 `source_project` 的目录。
- 2. 使用文本编辑器创建以下文本文件：

```
<?xml version="1.0"?>
<CatapultProject />
```

- 3. 将此文件另存为 `source_project.flprj`，保存在 `source_project` 目录中

就这么多。你可以双击此文件在 Flare 中打开它，当你退出项目时，Flare 将创建一个空目录结构。要重用此空项目，请将其另存为模板。Flare 已经有一个名为 Empty 的模板，因此请使用不同的名称。

### 14.2. 使用导入 Flare 项目向导

现在你已经创建了源项目和空项目，可以导入源项目了。以下步骤将使用导入 Flare 项目向导将源项目导入带有链接文件的模板项目：

- 1. 通过双击在第 14.1 节“创建空项目”中创建的项目来打开空项目
- 2. 选择 Windows 功能区视图。[14]
- 3. 选择“项目”功能区，并在“内容”部分中单击“导入”。选择 Flare 项目选项。这些步骤将启动向导并显示图 14.1 中的屏幕。

图 14.1 – 选择项目屏幕

![](img/778bbca9afe8715a0e53d695f3ecc4ce_148_0.png)

- 4. 使用省略号按钮选择源项目。在“生成输出”之前选中“自动重新导入”以启用自动同步。此时其他设置无关紧要；它们将在第 17.2.1 节“更改项目导入编辑器中的设置”中介绍。

- 5. 选择源项目文件后，按“下一步”以显示导入选项屏幕（参见图 14.2）。

图 14.2 – 导入选项屏幕

![](img/778bbca9afe8715a0e53d695f3ecc4ce_149_0.png)

- 6. 从“包含文件：”下拉列表框中选择“所有文件 (*.*)”。[15] 不要排除任何文件或应用任何导入条件。你的屏幕应与图 14.2 完全一致。

- 7. 单击“完成”。你应该会看到类似图 14.3 的屏幕：

图 14.3 – 接受导入文件屏幕

![](img/778bbca9afe8715a0e53d695f3ecc4ce_150_0.png)

- 8. 项目中没有现有文件，因此“导入”列下的所有文件都将被选中。单击“接受”按钮导入所有文件。

你可以通过打开“内容资源管理器”和“项目组织者”并查找导入的文件来验证文件是否已导入。在这两个窗口中，文件类型图标的右下角应显示一个链接，这表示链接文件。

### 注意

Flare 界面使用两种不同的链接图标。导入的文件链接图标显示一个垂直链接，例如下面名为 `General` 的文件旁所示：

![](img/778bbca9afe8715a0e53d695f3ecc4ce_150_1.png)

你是从空项目开始的，因此在创建模板之前应设置项目属性。特别要注意“默认”选项卡中设置的属性。

### 注意

如果你的目标文件未定义主样式表、主页面布局或主目录文件，并且没有回退项目默认值，Flare 将为这些属性任意选择一个值。因此，你应该在项目级别为这些属性分配值。

Flare 不会将项目文件链接到源项目，这意味着你可以更改项目文件中的属性。这很有用。例如，当你在项目级别设置主页面布局时，你可以更改页面布局，也许使用一种布局用于草稿，另一种布局用于最终版本。你无法在不更改源文件的情况下从链接的目标文件中执行此操作。

请务必保存所有更改。

### 14.3. 另存为模板

你现在有一个带有链接文件的项目，可以将其保存为未来项目的模板。要将项目另存为模板，你需要一个模板文件夹。按照以下步骤创建一个：

- 1. 创建一个文件夹。如果你使用版本控制软件，创建一个将置于版本控制下的文件夹是有意义的。
- 2. 要使用此文件夹存储模板，请单击“工具”功能区下的“管理模板”选项。（注意，如果没有打开任何项目，则“管理模板”不可用。）
- 3. 将出现类似于以下内容的对话框窗口：

图 14.4 – 创建模板文件夹

![](img/778bbca9afe8715a0e53d695f3ecc4ce_151_0.png)

- 4. 单击新建模板图标（在删除图标右侧）并选择你的新文件夹。选中后，新文件夹将出现在“模板文件夹”文件夹下。

你现在可以创建模板项目了。执行此操作的步骤如下：

- 1. 打开你导入源项目的那个项目。
- 2. 从“项目”功能区中选择“将项目另存为模板”。这将打开“将项目另存为模板向导”。
- 3. 从此窗口中选择新创建的模板目录，并添加模板名称和描述。按“下一步”进入下一屏幕。
- 4. 所有文件都将包含在模板中，因此选择所有内容文件，然后选择所有项目文件。单击“完成”以保存模板。

你的链接模板项目已准备就绪。要使用它，在创建新项目时选择它。

[14] 导入 Flare 项目向导仅可通过 Windows 功能区视图使用。

[15] 你创建源项目时只包含所需的文件，因此可以安全地包含所有文件。

## 第 15 章 创建派生项目

要从链接模板创建新的派生项目，请启动新建项目向导。选择“从模板新建”单选按钮后，你应该会在第 14 章中创建的模板文件夹下看到你的模板项目。选择此模板，单击“下一步”，选择目标，然后单击“完成”。[16] 创建派生项目就这么简单，但之后还有事情要做。

### 15.1. 创建派生项目后的首要步骤

熟悉派生项目。Flare 会将链接图标与你的所有文件（包括结构文件和内容文件）关联。但是，请注意，如果你在 Flare 中使用版本控制软件，版本控制图标优先于链接图标

打开“项目组织者”窗口并双击“导入”文件夹。你应该会看到一个名为源项目名称的 `.flimpfl` 文件。如果你想查看或更改导入项目的设置，请双击此文件并打开“项目导入编辑器”。

#### 15.1.1. 删除链接

大多数导入的文件应保持与源文件相同。例如，如果你的公司徽标发生更改，请更改源项目中的源文件，自动同步将从该文件更新你的派生项目。这就是创建链接模板项目的目的。但是，你应该取消链接某些文件。这些文件包括：

- 存根文件，例如目录文件、本地 CSS 文件和变量集。
- 不属于当前项目的文件

取消链接文件的方法如下：

- 1. 打开要取消链接的文件并进行无关紧要的更改。例如，你可以在主题文件中添加一个回车符。
- 2. 当你更改链接文件时，将打开“链接文档”对话框窗口，为你提供图 15.1 中所示的选项。





### 图 15.1 – 链接文档对话框

![](img/778bbca9afe8715a0e53d695f3ecc4ce_154_0.png)

- 3. 选择一个移除链接的选项。
- 4. 单击“确定”按钮。

要确认 Flare 已排除此文件，请打开“项目导入编辑器”并选择“已移除链接”选项卡（有关详细信息，请参见第 15.2 节“手动更新源文件”）。取消链接文件后，Flare 将不再通过自动同步或手动重新导入重新导入该文件。要恢复已取消链接的文件，请使用“已移除链接”选项卡上的“恢复链接”按钮。

### 警告

如果在 Flare 编辑器外更改文件，您将看不到“链接文档”对话框，也无法取消链接文件。如果启用了自动同步，下次 Flare 生成输出时，它将重新导入该文件，覆盖您所做的任何更改。

如果您取消链接派生项目中不需要的文件，可以将其删除。对于派生项目中需要的文件（例如存根文件），您可以立即更新它们。如果您为链接文件使用命名约定，则应在取消链接后重命名文件，以免与链接文件混淆。

### 注意

在极不可能的情况下，如果您想要移除所有源文件的链接，可以删除 .flimpfl 文件。请在 Flare 内执行此操作，但请务必先备份项目。

## 15.1.2. local.css 文件

如果您使用本地 CSS 文件，请不要忘记使用上述方法取消其链接。

## 15.2. 手动更新源文件

链接项目的主要目的是轻松将源项目的更改传播到派生项目。如果在“生成输出”之前选中“自动重新导入”，Flare 将在创建输出前更新派生文件。此功能消除了用户干预的需要——更新会自动发生。

您也可以使用“项目导入编辑器”手动触发更新。选择“项目组织器”，展开 *导入* 文件夹，然后双击导入文件。您应该会看到类似于图 15.2 的内容：

### 图 15.2 – 项目导入编辑器

![](img/778bbca9afe8715a0e53d695f3ecc4ce_155_0.png)

### 注意

此时，“项目导入编辑器”屏幕上显示的各种选项不相关。它们将在第 17.2.1 节“更改项目导入编辑器中的设置”中讨论。

您可以从“项目导入编辑器”中确认或更新链接项目设置。您应偶尔启动手动重新导入，以确认源项目文件的更改已传播到派生项目。

例如，假设您在源项目中有一个名为 `flare.css` 的 CSS 文件，并且您对该文件进行了更改。要确认更改，请打开一个派生项目，然后从“项目导入编辑器”中单击“重新导入...”。您应该会看到类似于图 15.3 的内容：

### 图 15.3 – 确认链接文件的更改

![](img/778bbca9afe8715a0e53d695f3ecc4ce_156_0.png)

在图 15.3 中，您可以看到 `flare.css` 的“导入”列已选中，“状态”列具有绿色背景并显示消息 `Source is Newer`。这表明本地 CSS 文件将被源项目版本覆盖。未选中其他文件，因此不会重新导入其他文件。这正是您所期望的结果，因为您只更改了此文件。

如果“状态”列具有红色背景，则本地文件比源文件新。这很可能表示存在问题；如果您单击“接受”按钮，本地文件将被覆盖，任何更改都将丢失。如果您不希望丢失本地文件的更改，请取消导入。您可以执行以下两项操作来保留更改：

- 如果您的本地更改适用于所有派生项目，请对源文件进行这些更改并重新导入。
- 如果派生文件中的更改仅适用于派生项目，请按图 15.1“链接文档对话框”中所述取消链接文件。Flare 将不再导入该文件。

## 15.3. 了解导入的项目

本节将介绍“项目链接向导”完成后派生项目如何变化。它还将展望第 16.1 节“准备工作”。正如我们所见，链接文件在源项目和派生项目中是相同的。以下是派生项目与未使用全局项目链接的项目之间的主要区别：

- 派生项目中的 .flprj 文件包含内部的 Flare 特定属性和元素，这些属性和元素在未使用链接文件的项目中不会出现。
- 派生项目在 Projects\Imports 目录中有一个导入文件 (.flimpfl)。

由于 .flprj 文件中的更改是 Flare 内部的，因此出于我们的目的，重要的文件是 .flimpfl 文件。示例 15.1 包含一个典型示例。

### 示例 15.1 – 派生项目的 .flimpfl 文件

```
<?xml version="1.0"?>
<CatapultProject
 Version="1"
 ...
 IncludePattern="*.*"
 AutoExcludeNonTaggedFiles="false"
 IncludeLinkedFiles="false"
 DeleteStale="false"
 DeleteUnreferenced="false"
 AutoSync="true"
 ConditionTagExpression=""
 LastImport="2017-01-09T14:22:25.2579337-05:00">
 <Files>
 <Url
 Source="file:///C:/path/to/source/project.flprj"
 AbsoluteSource="file:///C:/path/to/source/project.flprj" />
 </Files>
 <ExcludedFiles>
 <Url
 Source="../VariableSets/General.flvar"
 AbsoluteSource="file:///C:/path/to/source/Project/VariableSets/G
 ...
 </ExcludedFiles>
 <CollectedSourceFiles>
 <Url
 Source="../../../source/Content/copyright.htm"
 AbsoluteSource="file:///C:/path/to/source/Content/copyright.htm"
 ...
 </CollectedSourceFiles>
 <SkippedSourceFiles />
 <GeneratedFiles>
 <Url
 Source="../../Content/copyright.htm"
 TimeStamp="1/13/2017 11:27:17 AM" />
 ...
</GeneratedFiles>
</CatapultProject>
```

.flimpfl 文件的根元素（`<CatapultProject>`）具有以下属性：

- IncludePattern – 指示已包含哪些文件。本示例中的值 `*.*` 表示已包含所有文件。
- AutoExcludeNonTaggedFiles – 告诉 Flare 是否排除未分配条件的文件。此属性与 ConditionTagExpression 属性配合使用，仅在 ConditionTagExpression 不为空时适用。
- IncludeLinkedFiles – 告诉 Flare 是否包含链接到外部文件的文件。将其设置为 `true` 以自动包含链接文件。使用链接模板文件创建新项目时，此设置影响不大，因为您正在包含所有文件。
- DeleteStale – 告诉 Flare 从派生项目中删除源项目中已移除或重命名的任何文件。有关详细信息，请参见第 17.2.1 节“更改项目导入编辑器中的设置”。
- DeleteUnreferenced – 有关详细信息，请参见第 17.2.1 节“更改项目导入编辑器中的设置”。
- AutoSync – 指示是否启用了自动同步。请注意，当值为 true 时，您可以在目标文件中覆盖该值。
- ConditionTagExpression – 告诉 Flare 根据条件包含或排除文件。例如，您可以通过将此属性设置为表达式 exclude[General.Stub] 来排除所有带有条件 General.Stub 的文件。使用条件排除或包含文件的方法将在第 16.2.3 节“使用条件排除文件”中讨论。
- LastImport – 上次导入发生的日期和时间。

.flimpfl 文件包含以下元素：

- `<Files>` – 标识链接源项目的项目文件。
- `<Url>` – 包含文件的相对位置和绝对位置。此标记用于此处定义的其他元素内部。
- `<ExcludedFiles>` – 标识已通过取消链接从派生项目中移除的文件。如果您手动重新导入源项目或启用了自动同步，这些文件将不会被重新导入。
- `<CollectedSourceFiles>` – 标识源项目中的导入文件。
- `<SkippedSourceFiles>` – 标识被跳过而非排除的文件。首次将项目导入派生项目时，在“接受导入的文档”屏幕（图 16.2）上跳过的任何文件都会出现在此处。手动重新导入源项目时，Flare 会跳过这些文件。但是，如果启用了自动同步，Flare 将导入这些文件。





## 删除 .flimpf 文件

使用模板项目创建的项目，<SkippedSourceFiles> 标记应为空，因为在制作模板时未跳过任何文件。但是，如果您决定将现有项目链接到源项目（如第 16.1 节“准备”中所述），跳过的文件可能会成为问题。在设置全局项目链接后，您无法使用 Flare 界面向此元素添加文件；此处出现的唯一文件是初始导入时跳过的文件。

- <GeneratedFiles> – 标识当前派生项目中导入的文件。

请注意，<GeneratedFiles> 元素指向派生项目中的文件；所有其他元素均指向源项目中的文件。除一个例外外，每种情况下的 Source 属性都包含相对于 .flimpf 文件的路径，该文件位于派生项目的 Projects\Imports 目录中。例外是 <Files> 元素，它在其 <Url> 元素的 Source 和 AbsoluteSource 属性中都包含项目文件的绝对路径。

MadCap 未记录如何将派生项目与其源项目断开连接。最简单的方法是删除 .flimpf 文件。这不会从 .flprj 文件中删除与链接相关的项目。保留它们无害，但在删除 .flimpf 文件后，您可以手动删除这些元素。

[16] Flare 用户界面是将目标设置为主目标的唯一方法。没有相应的 XML 文件属性。因此，您可能会发现从模板创建的项目的主目标与模板不同。

## 第 16 章 链接现有项目

使用模板项目一段时间后，您可能还希望将现有项目链接到源项目。将尽可能多的项目链接到源项目有很多好处。链接的文件越多，您花在维护上的时间就越少。

将现有项目链接到源项目存在一些风险，需要仔细考虑。从链接的模板创建新项目时，没有现有文件会被意外覆盖。但是，现有项目可能包含与源项目中文件同名的文件；您不希望意外覆盖此类文件。如果您在将现有项目链接到源项目时小心谨慎，可以避免意外。

### 16.1. 准备

开始之前，请备份您要更改的项目。您可以从 Flare 内部或使用外部程序创建压缩副本。如果您使用版本控制软件，请提交任何未提交的更改，并记下最新的修订版本号，以防需要回滚更改。

除了备份项目之外，您还应考虑以下准则：

- 如果可能，从小型项目开始。
- 检查项目中的所有文件。对于与源项目中文件同名的文件，请决定是保留原始文件、将现有项目的更改合并到源项目，还是用源项目文件覆盖现有文件。您也可以更改现有项目中文件的名称。请务必通过 Flare 界面执行此操作，以便自动对任何相关文件进行更改。[17]
- 识别您希望合并到源项目中以供此项目和其他项目共享的文件。对于这些文件，请将源文件设为合并后的主副本，并用它覆盖现有项目中的副本。例如，如果您发现现有项目 CSS 文件与源 CSS 文件之间只有少数差异，您可能希望将差异复制到源文件中，以便将更改包含到链接到源项目的其他项目中。
- 查看源项目并识别您想要排除的任何项目文件。特别要注意 TOC 文件、变量集文件、页面布局和 CSS 文件。为源项目中的文件使用命名约定有助于避免意外覆盖此类文件。
- 如果没有名称冲突，您可以导入所有文件，然后取消链接并删除不需要的文件。未链接的文件将变为排除的文件。
- 从定义上讲，源项目中的存根文件是入门文件。您无疑会希望排除这些文件，因为现有项目中已有这些文件的内容。考虑向源项目添加一个用于识别存根文件的条件，并将此条件与存根文件关联。这样可以更轻松地排除存根文件，从而降低覆盖现有文件的可能性。使用条件的详细内容在 16.2.3 节“使用条件排除文件”中讨论。

### 16.2. 排除文件

从链接的模板创建新项目时，不可能覆盖文件。但是，将源项目链接到现有项目时存在这种风险。为避免这种情况，您需要能够永久排除文件，可以通过以下方式实现：

#### 16.2.1. 从包含文件列表中省略文件

如果文件未出现在“包含文件”列表中，Flare 不会将其导入派生项目。您可以按名称识别文件，或使用通配符 * 来识别要包含的文件模式。

#### 16.2.2. 将文件添加到排除文件列表

如果文件出现在“排除文件”列表中，Flare 不会将其导入派生项目。与包含的文件一样，您可以按名称识别文件，或使用通配符来排除与模式匹配的文件。

如果文件同时匹配包含模式和排除模式，则将被排除。例如，如果 *.* 是包含模式，而 *.fltoc 是排除模式，则不会导入任何 Flare TOC 文件。

#### 16.2.3. 使用条件排除文件

在《全局项目链接指南》[MadCap Global, 2016] 中，Flare 建议使用条件来管理您计划使用全局项目链接导入的文件。尽管有此建议，但从模板项目创建派生项目时，条件的适用性有限，因为您要导入源目录中的所有文件。但是，当您将现有项目升级为链接项目时，使用条件就更有意义了。

您在使用项目链接时使用条件的方式，与生成输出时使用条件来包含或排除内容的方式相同。例如，如果您有仅适用于打印输出的主题，则创建一个 PrintOnly 条件并将此条件添加到相关主题和目标。您可以使用相同的方法来控制从源项目导入哪些文件。

通过右键单击文件（在“项目组织器”或“内容资源管理器”窗口中），选择“属性”，然后使用“条件文本”选项卡，为文件添加条件。应用条件后，您可以根据此条件包含或排除文件。您还可以排除所有未分配条件的文件。

### 注意

在 10.2.1.1 节“条件和 TOC 文件”中，我们看到，在 Flare TOC 文件的 `<CatapultToc>` 标记上放置条件，在 Flare 生成输出时无效。但是，您可以使用此标记上的条件来告诉 Flare 是否导入 TOC 文件，这解释了为什么 Flare 允许您在此位置设置条件。

将源项目导入现有项目时，不太可能需要存根文件。从定义上讲，现有项目不需要入门文件。因此，创建一个条件并将其分配给源项目中的所有存根文件可能是有意义的。导入源文件后，您可以排除任何带有此条件的文件。

### 注意

您还可以考虑相反的做法。创建一个识别所有非存根文件的条件，仅导入这些文件。如果您为此条件关联一种独特的颜色，可以轻松识别链接的文件。如果您将 Flare 与版本控制一起使用，此解决方案尤其有吸引力，因为 Flare 中的版本控制图标优先于链接图标。

使用条件排除文件的进一步优势是，您不需要在现有项目中识别排除的文件（如果使用“包含文件”或“排除文件”列表，则需要这样做）。相反，您只需在源项目中识别它们即可。使用条件简化了维护，因为它减少了在“排除文件”列表中命名排除文件的需求。但是，您可能需要此机制来排除那些通常会被导入但您不想为特定现有项目导入的文件。

## 属性文件

如果向 Flare 主题添加条件，Flare 会将 `MadCap:conditions` 属性添加到 `<html>` 标记。当 Flare 无法向文件添加属性时（例如图像文件），它会创建一个单独的 XML 属性文件来定义条件。Flare 为属性文件赋予与原始文件相同的名称，并添加 `.props` 文件扩展名。以下是 `.props` 文件的示例：

```
<?xml version="1.0"?>
<fileProperties conditions="General.Stub" />
```

Flare 正是通过这种方式跟踪与非本机文件关联的条件的。在 Flare 内部



您无需担心管理 .props 文件；它们会自动跟随原始文件。

### 16.2.4. 通过取消链接排除文件

从模板创建新派生项目时，包含所有文件然后取消链接需要更改的文件是合理的。对于新项目，此策略没有风险，因为文件不会被覆盖。但是，将现有项目链接到源项目时情况并非如此。因此，如果您选择对现有项目使用此策略，应小心避免覆盖文件。

### 16.2.5. 通过操作 XML 排除文件

您可以通过直接操作 XML 来排除文件。但是，如果您选择此方法，我建议您先使用 Flare 界面排除文件，然后查看 Flare 对 XML 文件所做的更改。这将让您了解 Flare 如何标记排除项。

例如，如果您仅包含主题文件，Flare 将在 .flprj 文件的 `<CatapultProject>` 标记上将 `IncludePattern` 属性设置为 *.htm。您可以通过 UI 进行其他更改，然后观察第 15.3 节“了解导入的项目”中描述的文件如何变化，来进行实验。

您可以通过手动创建 .flprj 文件和 .flimpfl 文件来排除文件，但除非您编写脚本以编程方式排除文件，否则此方法可能只有您才感兴趣。如果您选择此方法，请务必在每个阶段备份现有项目。

### 16.3. 运行导入 Flare 项目向导

完成这些初步工作后，您可以链接到源项目。按第 14.2 节“使用导入 Flare 项目向导”中所述打开导入向导。在第一个屏幕上选择源项目，然后继续进入图 16.1 所示的选项屏幕。

### 图 16.1 – 使用导入 Flare 向导排除文件

![](img/778bbca9afe8715a0e53d695f3ecc4ce_164_0.png)

### 警告

小心“自动包含链接文件”复选框。如果选中此框且您排除了链接到现有项目文件的文件，则该文件不会被排除。例如，如果您选中此设置，Flare 不会允许您排除由包含的目标文件引用的 TOC 文件。

您可能希望使用第 16.2 节“排除文件”中描述的一种技术排除某些文件或文件类型。例如，要排除一系列文件或文件模式，请使用“排除文件:”下拉列表框下方的“编辑...”按钮，输入要排除的文件名或模式列表，并用分号分隔文件名和模式。例如，字符串 *.fltoc; *.flvar;not_imported.htm 排除所有 TOC 文件、所有变量集文件以及名为 not_imported.htm 的文件。

单击图 16.1 所示屏幕上的“完成”将显示类似于图 16.2 的屏幕：

### 图 16.2 – 接受导入的文档屏幕

![](img/778bbca9afe8715a0e53d695f3ecc4ce_165_0.png)

### 自动同步与重新导入

自动同步和重新导入在处理跳过的文件方面有所不同。要跳过文件，请取消选中图 16.2 所示“接受导入的文档”屏幕中文件左侧的复选框。您只能在首次导入文件时创建跳过的文件。如果跳过文件，下次单击项目导入编辑器（图 15.2 所示）中的“重新导入...”时，它将不会被导入。但是，它将由自动同步导入。

“接受导入的文档”屏幕上仅显示符合选择条件的文件。例如，如果您在“导入 Flare 项目向导”屏幕上排除了 TOC 文件 (*.fltoc)，则在“接受导入的文档”屏幕上看不到任何 TOC 文件。不存在于派生项目中的文件在“导入”列中有复选标记，在“状态”列中没有内容。当源项目中的文件比派生项目中的文件新时，Flare 在绿色背景上显示消息“源文件较新”；在相反的情况下——派生文件比源文件新——Flare 在红色背景上显示消息“本地文件较新”。您可能不希望导入派生文件较新的文件，因为导入会覆盖派生文件。

如果您准备工作充分，这里不应该有任何意外。此屏幕为您提供了避免意外覆盖派生项目中文件的最后机会。如果您发现此屏幕上有不想导入的文件，请返回上一屏幕并排除它们。

### 警告

正如 Flare 文档所建议的，此屏幕是您避免覆盖文件的最后机会。但是，通过取消单击此屏幕上的复选框来跳过文件并不会永久排除它们。Flare 在执行自动同步时会导入跳过的文件。如果您不希望文件导入到派生项目中，请使用第 16.2 节“排除文件”中描述的一种方法永久排除该文件。

如果您对“接受导入的文档”屏幕（图 16.2）中显示的文件满意，请单击“接受”以确认导入。除非您将 Flare 与源代码控制一起使用，否则导入的文件应在 UI 中带有链接图标显示。

如果您导入了一些不需要的文件，请使用第 15.1.1 节“删除链接”中描述的方法将其删除。删除文件后，打开项目导入编辑器。“已删除链接”选项卡应显示已删除的文件。请注意，导入时排除的文件不会显示在此选项卡上。有关 XML 级别更改的描述，请参见第 15.3 节“了解导入的项目”。

如果您使用版本控制软件，请在测试更新后的项目之前不要提交更改。测试更改的最佳方法是生成输出，并使用项目分析工具对其进行检查（有关详细信息，请参见第 9.6.1 节“使用项目分析”）。

[17] 您可以使用 Windows 命令行中的 FC 命令来检查源项目和本地项目之间的差异。

## 第 17 章 管理链接项目

创建链接模板项目并从此模板创建项目时，您需要管理以下元素：

- 源项目
- 派生项目
- 模板项目

每个元素都需要以不同的方式进行管理。本章描述了管理这些元素的最佳实践，以帮助避免问题。

### 17.1. 管理源项目

启用自动同步后，对源文件的更改会复制到使用这些文件的任何链接项目。此外，如果您向源项目添加文件，除非您使用第 16.2 节“排除文件”中讨论的一种方法将其排除，否则该文件将在自动同步运行时添加到派生项目。

添加将复制到派生项目的新文件时，请小心避免与现有文件发生名称冲突。您可以通过为链接文件使用命名约定来避免此问题。

### 17.2. 管理派生项目

管理派生项目时，您最大的关注点是确保仅导入所需的文件，并且不会错误地覆盖派生项目中的文件。

对源项目进行小幅更改时，自动同步是更新派生项目的最快方法。但是，进行重大更改时，我建议在使用自动同步之前先测试结果。为此，请手动将文件重新导入到派生项目中，并务必先备份项目。请特别注意“接受导入的文档”屏幕（图 16.2）。这是您发现任何错误的最后机会。如果重新导入显示您不确定的更改，请撤销更改并比较文件以确认更改是可取的。

如果源项目中有您不想导入的文件，请使用第 16.2 节“排除文件”中描述的一种方法将其排除。还要检查，确保您希望从源项目导入的所有文件都已成功导入。完成导入后，使用项目分析工具检查是否有任何问题。

如果您发现源项目的更新不断在派生项目中引入问题



项目，然后停止该项目的自动同步。作为最后的手段，您可以通过在项目组织器中删除该项目的导入文件夹来取消链接所有导入的文件。

## 版本控制和派生项目

如果您将文件存储在版本控制仓库中，并且多个作者检出相同的文件，自动同步可能会导致冲突，尤其是当您同时将源项目和派生项目置于版本控制之下时。我建议您不要将派生项目中的链接文件置于版本控制之下，只要源版本已置于版本控制之下即可。您无需在两个地方维护相同文件的副本。

如果您确实将链接文件和源文件都置于版本控制之下，则应建立一个流程来控制潜在冲突，例如，指定一名用户负责触发自动同步并提交更改。

## 17.2.1. 更改项目导入编辑器中的设置

就像您在导入时定义要包含和排除的文件时需要小心一样，您也需要小心项目导入编辑器中的导入设置。如果您将设置调整为限制较少——也就是说，您包含了之前排除的文件——则可能会无意中覆盖现有文件。

第 16.2 节“排除文件”说明了如何使用项目导入编辑器设置来排除文件。图 17.1 显示了此屏幕上可用的其他设置。

### 图 17.1 – 项目导入编辑器设置

![](img/778bbca9afe8715a0e53d695f3ecc4ce_169_0.png)

如果您选择“删除过时文件”并在源项目中删除或重命名文件，Flare 在运行自动同步时会从派生项目中删除该文件。但是，如果您使用“重新导入...”按钮，Flare 不会删除过时文件，它们将出现在“接受导入的文档”屏幕上，并显示消息“源文件缺失”。

如果您稍后恢复已删除的文件，Flare 会在派生项目中恢复该文件。

### 注意

请注意，如果您导入文件、取消链接，然后从源项目中删除原始文件，无论“删除过时文件”设置如何，Flare 都不会删除未链接的派生文件。

与“删除过时文件”复选框类似，“删除未引用文件”复选框也会删除先前导入到项目中的文件。如果您更改派生项目中的导入设置并排除先前包含的文件，则此设置生效。此类文件将从派生项目中删除，因此在启用此功能时请小心。仅在启用自动同步时，Flare 才会删除未引用的文件。

“自动包含链接文件”会导入链接到已导入文件的文件。如前所述，此设置可能会导入您明确排除的文件。

## 17.2.2. 管理现有链接文件

移动链接文件时请小心。Flare 允许您将链接文件移动到另一个目录，但不会显示图 15.1 中所示的警告对话框窗口。执行自动同步时，Flare 不会触碰移动后的文件，但会将文件恢复到其原始位置。

出于同样的原因，在 Flare 外部更改链接文件时也要小心。Flare 不会发出警告；它只会在下次运行自动同步时覆盖您的更改。

如果您需要更改链接文件，首先确定更改是否适合大多数派生项目。如果是，则更改源项目；如果不是，则更改派生项目中的文件并取消链接。

## 17.2.3. 自动同步所有项目

对源项目进行更改后，您可能希望立即更新所有派生项目。您可以通过打开并手动重新导入每个派生项目来更新它们，在某些情况下，这是最安全的方法，因为您可以逐个项目评估更改。但是，手动更新每个项目可能很耗时。您需要打开每个项目，打开项目导入编辑器，然后单击“重新导入...”按钮。

启用自动同步后，创建批处理文件以生成输出似乎是最简单的解决方案。但是，虽然您可以创建批处理文件来运行多个目标，但一次只能针对一个项目执行此操作。此外，生成输出可能需要很长时间。

更好的解决方案是创建一个触发自动同步但不生成输出的目标。如果您在每个链接项目中创建相同的目标，则可以创建一个批处理文件来跨所有链接项目构建此目标。

目标需要 Flare TOC 文件，因此首先创建一个没有条目的 TOC。创建任何类型的新目标，并将此 TOC 与该目标关联。不要包含任何术语表或代理。

使用 PHP 脚本（如示例 17.1 中所示）来执行所有目标。

## 示例 17.1 – 构建所有项目的脚本

```
<?php
/**
 * Sync all projects by running the "dummy" target.
 */
$base_dir = "C:/path/to/flare_projects";
$projects = Array("proj1", "proj2", "proj3", "proj4",
"proj5", "proj6", "proj7", );
$target_name = "dummy";
foreach($projects as $project){
$prjname = $base_dir . "/$project/$($project).flprj";
exec("madbuild -project '$prjname' -target '$target_name'");
}
?>
```

如果 **madbuild** 不在您的路径中，请指定此可执行文件的完整路径。此脚本假设所有项目都位于同一目录中。此外，项目文件 (.flprj) 必须与其目录同名，且目标必须命名为 dummy。每次构建都会失败，因为 TOC 中没有文件。但是，如果启用了自动同步，每个项目都会重新导入任何链接文件。

### 注意

考虑在源项目中包含一个虚拟 TOC 文件和一个虚拟目标，以便更轻松地设置此功能。此外，如果您希望采用更受控的方法将源文件传播到派生项目，可以设置一个脚本化的虚拟目标。然后，关闭除虚拟目标外所有目标的自动同步，仅在需要同步项目时调用虚拟目标。

## 17.3. 管理模板项目

模板项目本身是一个派生文件，用作新项目的基础。除一个例外外，您不应直接更改此模板。相反，仅在更新源项目时重新导入它。例外情况（.flimpfl 文件除外）是项目文件 (.flprj)。要更改项目属性（例如，添加或更改母版页布局），必须直接编辑模板 .flprj 文件。

更改模板 .flprj 文件仅影响新项目，因为 .flprj 文件不能是链接文件。

您可以在 Flare 中通过选择功能区工具下的“管理模板”选项来管理模板。（仅在项目已打开时才可用此选项。）这样将打开图 14.4 中所示的模板管理器窗口。双击要更新的模板。这将打开另一个 Flare 实例。通过双击 Project\Imports 文件夹下的导入文件来打开项目导入编辑器。要更新模板，请单击“重新导入...”按钮。接受任何更改并保存模板。

保持模板项目的最新状态并不关键，因为派生项目直接从源项目更新。但是，如果您保持此文件的最新状态，任何使用此模板的新项目都将包含最新的源文件。

## 附录 A. 将 Apache Ant 与 Flare 配合使用

当您有多个用于操作主题文件或执行维护任务的脚本时，跟踪它们的名称和命令行选项可能是一项挑战。Apache Ant 是一个用 Java 编写的开源命令行工具，可以更轻松地管理您的脚本并自动化转换和其他脚本化任务。

Ant 通常用于构建 Java 应用程序，但它同样适合管理本书中描述的脚本。要使用 Ant，您需要创建一个定义一组目标的构建文件。每个目标都会捕获您要为特定任务执行的命令和选项。然后，您执行 ant 命令，指定要执行的目标名称。

### A.1. 安装 Ant

从 [http://ant.apache.org/bindownload.cgi](http://ant.apache.org/bindownload.cgi) 下载当前版本的 Ant。在适当的位置解压缩下载的文件。这将创建一个以版本命名的目录，例如：apache-ant-1.9.8。ant 命令位于此顶级目录下的 bin 目录中。确保 bin 目录在您的路径中。

### A.2. 使用 Ant

由于 Ant 通常用于构建 Java 应用程序，因此它的许多功能（Ant 称为任务）都面向编译和打包 Java 应用程序。您可以安全地忽略这些与 Java 相关的任务。您会发现最有用的任务是 exec、echo、property、copy 和 delete。

本附录不是 Ant 教程。但是，它提供了一个可用的 Ant 构建文件，您可以使用它来执行本书中介绍的脚本或您自己开发的脚本。有关全面的文档，请参阅 [Apache Ant 手册](Apache Ant Manual)。

### A.3. 构建文件

没有构建文件，Ant 就无法执行任何操作，构建文件定义了您希望 Ant 做什么。此 XML 文件包含一系列目标；这些是您要执行的操作。默认情况下，Ant 会在运行 ant 命令的目录中查找名为 build.xml 的构建文件。如果使用默认构建文件，则在执行 ant 命令时无需指定构建文件的位置。

在目标之后，构建文件中最重要的元素是属性，它们是等效于变量的名称/值对。由于许多属性是项目-



dependent，我建议为每个项目创建一个单独的属性文件，并将该文件放在 Content 目录中。这将简化维护。

Ant 构建文件和属性文件是链接项目模板中包含的候选文件。构建文件将是一个链接文件，因为其内容可以在不同项目中保持一致，而属性文件将是一个存根文件，因为属性因项目而异。如果您在链接项目中使用这些文件，可能希望为它们分配条件。[18]

为确保 Ant 构建文件和属性文件不会被复制到输出构建中，请为 HTML 目标在高级选项卡上选择“从目标中排除未直接或间接链接的内容”选项。这样可确保在发布文档时，构建文件不会被复制到 Web 服务器。

## A.4. Ant 属性文件 (build.properties)

为属性使用单独的文件，可以更轻松地在不同项目中使用相同的构建文件和属性文件。您可以在一个位置进行所有特定于项目的更改。示例 A.1 显示了一个属性文件，您可以对其进行修改以适应您的项目。

要使用示例 A.1，请将斜体文本替换为项目的正确值，并将文件以 build.properties 为名保存在 Content 目录中。示例 A.2 中的 build.xml 文件期望属性文件使用此名称。

### 示例 A.1 – Ant 属性文件

```
############################################################
# Properties file associated with the build.xml #
# file. Change these values to suit how you #
# have configured Flare and to suit the #
# specific project. #
############################################################
# Change the following properties

project=project_name
pdf_output_file_name=file_name.pdf
username=my_name
targetname=PDF.fltar
script_dir=C:/path/to/scripts
base=C:/path/to/flare/projects
desktop=C:/Users/name/Desktop

############################################################
# You should not need to change the following

prj_path=${base}/${project}
content=${prj_path}/Content
prjname=${prj_path}/${project}.flprj
output=${prj_path}/Output/${username}/PDF
```

## 警告

删除属性定义中的任何尾随空格；Ant 在读取构建属性文件时不会修剪尾随空格。

## A.5. Ant 构建文件 (build.xml)

示例 A.2 中显示的示例构建文件引用了第 11 章中开发的一些脚本。一旦您在属性文件中初始化了属性，即可立即使用此文件。构建文件中可以包含任意数量的目标。您可以调用可执行命令、批处理文件或使用操作系统支持的任何脚本语言编写的脚本。请将示例 A.2 作为自定义构建文件的起点。

### 示例 A.2 – Ant build.xml 文件

```
<?xml version="1.0"?>
<project name="My Project" default="help"> ①
<property file="build.properties"/> ②
<target name="clean" description="Remove temporary files"> ③
<delete>
<fileset dir="./">
<include name="tmp.*"/>
<!-- Include other files here -->
</fileset>
</delete>
</target>
<!-- Use the PHP script to convert comments to annotations -->
<target name="annotations" ④
description="Convert comments to annotations">
<exec executable="php" dir="./">
<arg value="${script_dir}/comment2annotation.php"/>
</exec>
</target>
<!-- Use the PHP script to format pre tags with the class="json"-->
<target name="json" description="Format JSON in file"> ⑤
<property name="file" value=""/>
<exec executable="php" dir="./">
<arg value="${script_dir}/format_json.php"/>
<arg value="${file}"/>
</exec>
</target>
<!-- Build the PDF version -->
<target name="build_pdf" depends="annotations" ⑥
description="Build the PDF target, copy to Desktop">
<exec executable="madbuild.exe" dir="./">
<arg line="--project ${prjname}"/>
<arg line="-target ${targetname}"/>
</exec>
<copy todir="${desktop}" ⑦
file="${output}/${pdf_output_file_name}"
/>
</target>
<!-- Convert docx to HTML -->
<target name="docx2html" ⑧
    description="Convert -Dfile=file.docx to HTML (tmp.html)">
    <property name="file" value=""/>
    <property name="conversion" value="tmp.html"/>
    <exec executable="pandoc" dir=".">
        <arg value="-s"/>
        <arg line="-f docx"/>
        <arg line="-t html"/>
        <arg line="--extract-media=${content}/Resources/Images"/>
        <arg line="${file}"/>
        <arg line="-o ${conversion}"/>
    </exec>
</target>
<target name="help" ⑨
    <echo/>
    <echo message=" Targets:"/>
    <echo message=" --------"/>
    <echo message="clean"/> <!-- Remove temporary files -->
    <echo message="annotations"/> <!-- Create MadCap annotations -->
    <echo message="json -Dfile=value"/> <!-- Format JSON in file -->
    <echo message="docx2html -Dfile=value"/> <!-- Convert .docx to HTML -->
    <echo message="build_pdf"/> <!-- Build PDF and copy to Desktop -->
    <echo message="help"/> <!-- View this help file -->
    <echo/>
</target>
</project>
```

Ant 构建文件的根节点是 `<project>` 标签。`default` 属性设置在运行 `ant` 命令且未指定目标时将执行的目标。将默认目标设置为 `help` 可轻松查看可用目标。

`<property>` 标签上的 `file` 属性引用属性文件。此构建文件期望一个属性文件，该文件定义示例 A.1 中显示的属性。

`<target>` 标签定义 Ant 目标。您使用 `name` 属性的值来调用目标。从本行开始定义的 `clean` 目标会删除临时文件。Ant `delete` 任务会删除与模式 `tmp.*` 匹配的任何文件。您可以通过创建其他 `<include>` 标签来添加其他模式或单个文件。`<fileset>` 标签上的 `dir` 属性指示目标应执行的目录。值 `./` 告诉 Ant 在与构建文件相同的目录中运行此目标。

此目标运行示例 11.5 中显示的 PHP 脚本，该脚本将格式正确的 HTML 注释转换为 MadCap 注释。此目标在当前目录中执行 `php` 命令，并将其传递给由 `<arg>` 标签定义的脚本位置。${script_dir} 的值来自 build.properties 文件。

- 5 此目标运行示例 11.6 中显示的脚本，该脚本用于格式化 JSON 代码块。此目标接受一个由 `file` 属性定义的额外参数，用于 JSON 文件的名称。此属性的值未在构建文件中设置。相反，您使用 `-D` 命令行参数分配一个值，如下所示：

  `ant json -Dfile=myfile.htm`

  将适当的文件名替换为 `myfile.htm`。`file` 属性是目标级属性，这意味着它只能在此目标内使用。此构建文件中使用的所有其他属性都具有文件级作用域，这意味着它们可以被任何目标使用。

- 6 此目标使用 `madbuild.exe` 命令构建项目的 PDF 版本。如果在路径中找不到 `madbuild.exe`，则必须指定完整路径。项目名称和目标在属性文件中设置。`depends` 属性列出 Ant 在运行此目标前必须执行的目标。在此示例中，`annotations` 目标确保在构建 PDF 文件之前将注释转换为 MadCap 注释。您可以使用逗号分隔的列表包含其他依赖项。此目标在 `<arg>` 标签上使用 `line` 属性，该属性允许嵌入空格；`value` 属性不允许。

### 注释

如果您使用的是 Flare 2016 r2 版本，则应将脚本作为预生成命令调用，而不是使用 `depends` 属性（第 11.7 节“预/后生成流程（Flare 2016 r2 及更高版本）”介绍了如何设置预生成命令）。使用预生成命令可确保无论您使用 Flare UI、Ant 还是 `madbuild.exe` 运行生成，都会调用同一组命令。

### 警告

如果您的 `build.xml` 文件是链接文件，并且您包含一个调用 `madbuild.exe` 的目标，请小心；您已创建一个可以自行修改的程序。如果启用了自动同步，生成将使用源构建文件覆盖您的派生构建文件。

- 7 `copy` 任务是 `build_pdf` 目标的一部分；它将 PDF 文件复制到桌面。您可以在目标内执行任意数量的任务。




此目标使用 pandoc 将 Word .docx 文件转换为 HTML。此目标接受文件名作为参数并创建名为 tmp.html 的文件。任何图像文件都会复制到 Resources\Images 目录。使用 Ant 目标调用 pandoc 比直接调用 pandoc 简单得多。以下是 Ant 命令：

```
ant docx2html -Dfile=file.docx
```

help 目标显示详细的用法消息。因为它是默认目标，在命令行中直接输入 ant 将显示用法消息。您不需要拥有 help 目标。如果使用 -p 选项调用 ant，Ant 将按字母顺序显示每个目标及其 description 属性的内容。但是，创建自己的 help 目标可以更好地控制帮助的显示方式。

创建构建文件后，可以通过创建名为 tmp.txt 和 tmp.xml 的文件并运行命令 ant clean 来测试其语法和功能。这应该会删除这些文件。

使用 Ant 时，无需位于包含构建文件的目录中。例如，如果构建文件位于 Content 目录中，可以从子目录使用以下命令行调用 help 目标：

```
ant help -Dbasedir=/ -buildfile ../build.xml
```

如果目标引用属性文件，还必须指定 -propertyfile 选项。如果您经常这样做，可能会发现将构建文件复制到子目录更简单。如果复制了构建文件，请务必调整任何相对目录引用。作为替代方案，可以考虑使用 Ant 配置文件。Apache Ant 项目网页包含有关如何执行此操作的详细信息。

## A.6. 将文件导入 build.xml

您可能会发现有些目标适用于所有项目，而有些则特定于项目。如果是这种情况，请考虑将 build.xml 维护为链接文件，并仅为特定于项目的目标创建单独的文件。有关特定于项目的文件示例，请参见示例 A.3。

### 示例 A.3 – 特定于项目的目标

```
<?xml version="1.0"?>
<project name="s">
<!-- put local targets here -->
<target name="specific_to_this_project" depends=""
description="target specific to this project.">
<!-- put commands here -->
</target>
</project>
```

如果将此文件命名为 `project_specific.xml` 并将其与 `build.xml` 文件放在同一目录中，可以通过向 `build.xml` 添加以下行来导入它：

```
<import file="./project_specific.xml"/>
```

调用特定于项目的构建文件中定义的目标，与调用 `build.xml` 中的目标的方式相同。将两个构建文件（`build.xml` 和 `project_specific.xml`）以及属性文件放在 `Content` 目录中，如第 13.3.2 节“为源项目选择内容文件”中所述。属性文件和特定于项目的构建文件都是存根文件，构建文件可以是链接文件。

## A.7. 高级 Ant

示例 A.2 中显示的目标可能足以满足您的需求。但是，Ant 还有其他可能有用的功能。本节提供了使用宏、包含其他文件和执行 XSLT 的 Ant 目标示例。

### A.7.1. 使用宏

Ant 宏类似于编程函数调用；它们允许您在不同情况下重用代码。宏非常适合简化对命令的调用，例如具有多个选项的 pandoc。您使用 `<macrodef>` 标记定义宏。示例 A.4 定义了一个名为 `pandoc` 的宏，并从将 HTML 转换为纯文本的目标中调用此宏。使用以下命令行调用此目标：

```
ant 2txt -Dfile=myfile.html
```

### 示例 A.4 – 使用宏

```
<!-- Convert HTML to text -->
<target name="2txt" description="Convert -Dfile to text (tmp.txt)">
<pandoc file="${file}" totype="plain" output="tmp.txt"/> ①
</target>
<macrodef name="pandoc"> ②
<attribute name="totype"/>
<attribute name="file"/>
<attribute name="output"/>
<sequential>
<executable="pandoc" dir="./">
<arg line="-f html"/>
<arg line="-t @{totype}"/> ③
<arg line="@{file}"/>
<arg line="-o @{output}"/>
</exec>
<move todir="${desktop}" file="@{output}"/>
</sequential>
</macrodef>
```

此行包含对 **pandoc** 宏的调用。第一个参数 file 包含输入文件名，该文件名从 Ant 命令行传入。其他两个参数 totype 和 output 具有硬编码值。

宏定义从此行开始。name 属性定义用于调用此宏的名称。<attribute> 标记的行为类似于函数参数。您可以向 <attribute> 标记添加 default 属性以定义默认值，如果在宏调用中省略了该属性，Ant 将使用该默认值。如果未定义默认值，则在调用宏时必须分配一个值，如 **2txt** 目标中所示。

使用 '@' 字符引用宏参数，例如 @{file}。这将它们与使用 '$' 字符的属性区分开来。

创建宏后，可以在其他目标中重用它。例如，示例 A.5 包含一个使用 **pandoc** 宏将 HTML 文件转换为 Markdown 的目标。

### 示例 A.5 – Markdown 目标

```
<!-- Convert HTML to Markdown -->
<target name="2md" description="Convert -Dfile to Markdown (tmp.md)">
<pandoc file="${file}" totype="markdown_strict" output="tmp.md"/>
</target>
```

此目标将 markdown_strict 传递给 **pandoc** 并更改输出文件的扩展名。您可以轻松创建其他目标，以转换为 Pandoc 支持的其他文件输出类型。

### A.7.2. 包含文件

第 3 章，第 3.3 节“xmllint”描述了如何使用带有 --xinclude 选项的 xmllint 将外部文件合并到 XHTML 文件中。因为 Flare 在构建输出之前不会自动 XInclude 文件，所以有一个执行此操作的目标很有用。此类目标的另一个优点是，您可以使用该单个目标来处理同一目录中的所有文件。

本节提供了一个可用示例，说明如何执行此操作。首先在 Content 目录中创建一个名为 include_files 的子目录。此目录将包含本节中描述的文件。示例 A.6 中显示的文件是一个使用 XInclude 来包含文本文件的 HTML 文件。将此文件保存为 c.html。

### 示例 A.6 – XInclude 纯文本 (c.html)

```
<?xml version="1.0"?>
<html xmlns:xi="http://www.w3.org/2001/XInclude">
<head><title>Include C Code</title></head>
<body>
<h1>Include C Code</h1>
<pre class="c"><xi:include href="external_file.c" parse="text"/></pre>
</body>
</html>
```

对于包含的文件，创建一个名为 external_file.c 的文本文件，内容如下：

```
This could be C code ...
```

示例 A.7 中显示的文件 XInclude 了一个包含 HTML 片段的文件。将此文件保存为 fragment.html。

### 示例 A.7 – XInclude HTML (fragment.html)

```
<?xml version="1.0"?>
<html xmlns:xi="http://www.w3.org/2001/XInclude">
<head><title>Including an HTML Fragment</title></head>
<body>
<h1>Include an HTML Fragment</h1>
<xi:include href="fragment.txt" />
</body>
</html>
```

对于包含的文件，创建一个名为 fragment.txt 的 HTML 片段，内容如下：

```
<p>An HTML fragment</p>
```

不要使用文件扩展名 .html；在创建 Ant 目标时您将了解原因。

您应该看到以下文件结构：

```
Content
└──include_files
    ├── c.html
    ├── external_file.c
    ├── fragment.html
    └── fragment.txt
```

创建示例 A.8 中显示的目标文件，并将其添加到 Content 目录中的 build.xml 文件。

### 示例 A.8 – Ant XInclude 目标

```
<!-- Process xinclude files -->
<target name="xinclude"
    description="Process all files that use XInclude, copy to ./" />
<apply executable="xmllint" parallel="false" dir="./"> ①
    <arg value="--xinclude"/>
    <fileset dir="include_files" includes="*.html"/> ②
    <redirector>
    <!-- redirect stdout to file -->
    <outputmapper id="outer" type="glob" from="*.html" ③
        to="./include_*.html"/>
    </redirector>
</apply>
</target>
```

- 此目标使用 <apply> 标记，其工作方式类似于 <exec> 标记，只不过它将可执行文件（在此例中为 xmllint）应用于一组文件。

- <fileset> 标记定义源目录和要处理的文件。在此例中，Ant 将可执行文件应用于 include_files 目录中具有 .html 扩展名的任何文件，其中包括 c.html 和 fragment.html，并排除 fragment.txt 和 external_file.c。

- 默认情况下，xmllint 将输出发送到屏幕。<outputmapper> 标记将输出重定向到 Content 目录中的文件，并在每个输入文件名中添加前缀 include_。

运行此目标将解析 XInclude 语句，并在 Content 目录中创建文件 include_c.html 和 include_fragment.html。

### 注意

如果已安装 Flare 2016 r2 版本，此目标非常适合作为预构建命令包含在内。有关更多信息，请参见第 11.7 节“预/后构建流程（Flare 2016 r2 及更高版本）”。

### A.7.3. 应用 XSLT

Ant XSLT 任务将转换应用于一个或多个 XML 文件。示例 A.9 中的 XSLT 样式表遍历 Flare VariableSet 文件 (.flvar)，并创建一个显示每个变量名及其值的 HTML 页面。

### 示例 A.9 – 转换样式表 (variables.xsl)




```xml
<?xml:stylesheet version="1.0"
xmlns:xsl="http://www.w3.org/1999/XSL/Transform">
<xsl:param name="filename"/>
<xsl:template match="/">
<html>
<body style="font-family: Courier;">
<p style="font-size: larger;">File:
<xsl:value-of select="$filename"/></p>
<ul>
<xsl:for-each select="$/CatapultVariableSet/Variable">
<li><strong><xsl:value-of select="@Name"/></strong> -
<xsl:value-of select="text()"/></li>
</xsl:for-each>
</ul>
</body>
</html>
</xsl:template>
</xsl:stylesheet>
```

在 Resources 目录中创建一个名为 xsl 的目录，并将此文件保存为 variables.xsl。

示例 A.10 中所示的目标应用示例 A.9 中所示的样式表，为每个 .flvar 文件创建一个 HTML 文件。随后的 exec 任务在 Chrome 浏览器中打开 _tmp 目录，将显示此目标创建的文件列表。

### 示例 A.10 – XSLT Ant 目标

```xml
<!-- Look at all the .flvar files -->
<target name="all_vars"
description="Display contents of all Flare variable files.">
<xslt basedir="${prj_path}/Project/VariableSets" extension=".html"
destdir="${prj_path}/Content/_tmp"
style="${prj_path}/Content/Resources/xsl/variables.xsl"
filenameparameter="filename">
<outputproperty name="standalone" value="yes"/>
<outputproperty name="indent" value="yes"/>
</xslt>
<exec executable="chrome">
<arg value="${prj_path}/Content/_tmp"/>
</exec>
</target>
```

- 1 basedir 属性指向存放 .flvar 文件的 Flare 目录。此目标处理该目录中找到的每个文件。
- 2 destdir 属性标识输出文件的目录。在源目录中找到的每个 .flvar 文件都会创建一个扩展名为 .html 的文件。例如，如果您有一个名为 General.flvar 的源文件，则会在 _tmp 中创建一个名为 General.html 的输出文件。
- 3 style 属性指向位于 Content\Resources\xsl 目录中的 XSLT 文件。
- 4 filenameparameter 属性定义 XSLT 文件中包含正在处理的文件名的参数。该参数在 variables.xsl 文件中通过代码 <xsl:value-of select="$filename"/> 引用。
- 5 此行调用 Chrome 浏览器；您可以在此处调用您喜欢的浏览器。打开其中一个 HTML 页面时，您应该会看到类似图 A.1 的内容：

### 图 A.1 – VariableSet 文件

- 文件: General.flvar
- 公司名称 – My Company
- 输出文件名 – Output_File_Name
- 文档名称 – My Document
- 作者 – My Name
- 文档分类 – Confidential
- 主题 – Document description

## A.8. 目标和预构建命令

从 Flare 2016 r2 版本开始，您可以触发脚本在文档构建之前或之后运行。（具体操作方法在 11.7 节“预/后构建流程（Flare 2016 r2 及更高版本）”中有描述。）您可以通过创建将作为预构建命令调用的目标，将此功能与 Ant 结合使用。为此，请创建一个空的 Ant 目标，如示例 A.11 所示：

### 示例 A.11 – 用于预构建命令的 Ant 目标

```xml
<target name="pre_pdf_build" depends="some_target, another"
description="Change dependencies as required. Include
in the project-specific file and change this
target as required.">
<echo message="Invoked from the pre-build command window."/>
</target>
```

修改 pre_pdf_build 目标的内容以满足各个项目的需求。您可能只需向 `depends` 属性添加目标。如示例 A.3 所示，您可以将此目标包含在特定于项目的文件中，并将其导入构建文件。以以下方式从“预构建事件命令”窗口调用此目标：

```
cd ${ProjectDirectory}/Content
c:\path\to\bin\ant pre_pdf_build
```

## 警告

madbuild.exe 命令也会调用预构建和后构建事件命令。因此，为了避免重复，如果您从 Ant 调用 madbuild.exe，请将依赖项放在预构建事件中，而不是放在调用 madbuild.exe 的目标的 `depends` 属性中。

[18] 如果您为构建文件或属性文件分配条件，Flare 会创建一个 .props 文件，因为这些文件不是原生 Flare 文件。

## 附录 B. 速查表

本附录包含两个表格。表 B.1 按字母顺序列出了本书中讨论的 Flare XML 文件。表 B.1 显示了文件扩展名、文件类型、位置和文件描述。表 B.2 列出了将 HTML 文件导入 Flare 相关的任务。

### 表 B.1 – Flare XML 文件

| 扩展名 | 类型 | 位置 | 描述 |
| :--- | :--- | :--- | :--- |
| flcts | 条件集 | Project\ConditionTagSets | 为项目定义条件。 |
| flglo | 术语表 | Project\Glossaries | 包含术语表条目以及定义或指向包含定义的主题文件的链接。 |
| flimpfl | 导入的 Flare 项目 | Project\Imports | 使用全局项目链接时创建。这些文件允许 Flare 在构建输出前同步文件。 |
| flimphtml | 导入的 HTML 文件 | Project\Imports | 跟踪导入的 HTML 文件集。这些文件允许 Flare 在构建输出前同步文件。 |
| flmsp | 主页 | Content\Resources\MasterPages | 包含 HTML 输出中所有页面共有的内容。 |
| flpgl | 页面布局 | Content\Resources\PageLayouts | 为打印输出格式定义页面布局。 |
| flprj | 项目文件 | 顶级项目目录 | 定义项目属性。此处定义的属性可能被目标文件中定义的属性覆盖。 |
| flskn | 皮肤 | Project\Skins | 定义输出文档的外观和感觉。 |
| flsnip | 代码片段 | Content\Resources\Snippets | 包含在整个项目中重复使用的内容。 |
| fltar | 目标 | Project\Targets | 定义输出类型。目标可以有自己的样式表和主页。 |
| fltoc | TOC 文件 | Project\TOCs | 定义文档结构。类似于 DITA 地图文件。可以有任意数量的 TOC 文件。 |
| flvar | 变量 | Project\VariableSets | 定义变量。 |
| props | 属性 | 任何位置 | 捕获适用于非本机文件类型（例如图像文件）的条件。 |

表 B.2 列出了将 HTML 文件导入 Flare 相关的任务。该表显示了任务、描述、执行任务的时间、任务是否可选以及任务的输出。

### 表 B.2 – 导入任务清单

| 任务 | 描述 | 何时执行 | 可选 | 输出 |
| :--- | :--- | :--- | :--- | :--- |
| Create glossary topics | 将 HTML 术语表转换为一系列独立的主题文件。 | 导入前 | 是 | HTML |
| Create Flare glossary | 创建指向主题文件的 Flare XML 术语表文件。 | 导入前 | 是 | XML |
| Remove existing HTML glossary file | 如果不需要 HTML 术语表文件，请将其删除。 | 导入前 | 是 | 不适用 |
| Add an XML declaration | Flare 主题文件必须以 `<?xml version="1.0">` 开头。 | 导入前 | 否 | HTML |
| Change line endings | 如果从非 Windows 操作系统导入文件，请更改行结束符。 | 导入前 | 是 | HTML |
| Remove references to resource files | 从 `<head>` 标记中删除链接。 | 导入前 | 是 | HTML |
| Create a TOC file | 转换 HTML 目录。 | 删除 HTML 目录前 | 是 | XML |
| Remove HTML ToCs | 从 HTML 文件中删除任何目录。 | 导入前 | 是 | 不适用 |
| Add a class attribute to `<table>` tags | 创建不与 Flare 样式冲突的样式。 | 导入前或后 | 否 | HTML |
| Correct `<ol>` numbering | 如果使用字母顺序或罗马数字样式的有序列表，请添加内联样式。 | 导入前或后 | 是 | HTML 样式属性 |
| Create glossary links | 将链接转换为 `<MadCap:glossaryTerm>` 标记。 | 创建 Flare 交叉引用前 | 是 | Flare 专有标记 |
| Convert links to cross-references. | 将内部超链接转换为 Flare 专有链接。 | 创建术语表链接后 | 是 | Flare 专有标记 |
| Create bookmarks | 如果 TOC 文件引用页面内的锚点，请创建书签。 | 构建输出前 | 是 | HTML name 属性 |




## 附录 C. Flare 11 版本的术语表脚本

Flare 12 对术语表结构进行了更改，这些更改影响了第 7 章中给出的四个脚本中的三个。本附录描述了在 Flare 11 中使用这些脚本所需的更改。以下脚本需要更改：

- 示例 7.5，“创建 Flare 术语表的脚本”
- 示例 7.7，“创建打印术语表的脚本”
- 示例 7.8，“创建 <MadCap:glossaryTerm> 标签的脚本”

在 Flare 12 中，MadCap 向 <GlossaryEntry> 标签添加了几个早期 Flare 版本中不可用的属性。在这些新属性中，以下四个与这些脚本相关：

- glossTerm：唯一标识术语表条目。在版本 11 中，Flare 使用 <Term> 标签的文本节点来标识术语表条目。
- SortAs：使用此属性的值而非术语的值来对条目进行排序。
- Stem：指示在标识术语表条目时是否使用词干提取。
- IgnoreCase：指示是否忽略术语表条目的大小写。

Stem 和 IgnoreCase 属性在版本 12 的脚本中只起次要作用；这些属性仅设置为 true 或 false，可以从版本 11 的脚本中省略。另一方面，版本 11 中缺少 glossTerm 属性既影响术语表条目的创建方式，也影响使用 <MadCap:glossaryTerm> 标签引用术语的方式。由于 Flare 11 中没有 SortAs 属性，因此针对打印输出对术语表条目进行排序更加简单。

### C.1. 创建 Flare 术语表

此脚本从 HTML 术语表文件创建 Flare 术语表。[19] 它将 HTML 文件名作为参数。此脚本替换了示例 7.5。此脚本与 Flare 12 版本的主要区别在于缺少 glossTerm 属性。

### 示例 C.1 – 创建 Flare 术语表的脚本（版本 11）

```
<?php
/**
* Create a Flare glossary (.flglo) file of
* links to glossary topics from an HTML
* <dl>.
* @ Copyright 2017 Moneris Solutions Corporation, CC-BY-NC-SA 4.0
* @param string $argv[1] The HTML glossary file
*/
//get glossary file
$source = $argv[1];
$filename = "myglossary.flglo";
$d = new DOMDocument();
$d->load($source);
$xp = new DOMXPath($d);
$ns = $d->documentElement->namespaceURI;
if ($ns) {
    $xp->registerNamespace("ns", $ns);
    //find all dt
    $nodelist = $xp->query('//ns:dt');
} else {
    $nodelist = $xp->query('//dt');
}
if(! $nodelist->item(0)) {
    exit("Element not found.");
}
$flare_doc = makeRoot();
//loop through nodes
foreach($nodelist as $node){
    createGlossaryEntry($node, $flare_doc);
}
$flare_doc->save($filename);
//end main
/**
 * Create a DOMDocument with a root node
 * @return DOMDocument
 */
function makeRoot() {
    $flare_doc = new DOMDocument();
    //create document with CatapultToc root
    $root = $flare_doc->createElement('CatapultGlossary');
    $flare_doc->appendChild($root);
    return $flare_doc;
}
/**
 * Create a glossary entry
 * @param DOMNode $node The <dt> node holding the term
 * @param DOMDocument $flare_doc The new document
 */
function createGlossaryEntry($node, $flare_doc) {
    //node is a glossentry
    $glossentry = $flare_doc->createElement('GlossaryEntry');
    //always create popup
    $glossentry->setAttribute("TermClass", "Popup");
    //create Terms
    $terms = $flare_doc->createElement('Terms');
    //get text from node
    $value = trim($node->textContent);
    $term = $flare_doc->createElement('Term', $value);
    $terms->appendChild($term);
    $glossentry->appendChild($terms);
    //create definition
    $def = $flare_doc->createElement('Definition');
    //clean file name
    $pattern = "([\/\\|\_\~\:\;\\[\]\\(\)\.\"\'])";
    $value = preg_replace($pattern, "", $value);
    $current_dir = basename(getcwd());
    $url = "/Content/$current_dir/gloss_entries/" . $value . ".html";
    $def->setAttribute("Link", $url );
    $glossentry->appendChild($def);
    $flare_doc->documentElement->appendChild($glossentry);
}
?>
```

### C.2. 创建打印术语表

示例 C.2 中的脚本替换了示例 7.7 中的 Flare 12 脚本。无论 Flare 版本如何，输出文件都应相同。与 Flare 12 版本一样，您将 Flare 术语表文件的路径作为参数传递给此脚本。

此脚本比 Flare 12 版本更简单，因为它不需要处理 SortAs 属性。您可以在附录 D“打印用术语表输出文件示例”中查看此脚本的示例输出。

### 示例 C.2 – 创建打印术语表的脚本（版本 11）

```
<?php
/**
* Linked glossary entries can't be output in
* PDF. This script creates a custom glossary page for PDF
* output. All glossary topic files must be in the same directory
* and this script must be executed from that directory.
* The styles for div.gloss_term and
* div.gloss_letter are in the page <head>.
* © 2017 Moneris Solutions Corporation, CC-BY-NC-SA 4.0
* @param string $argv[1] The path to your flglo file
*/
$source = $argv[1];
//save to current directory
$dest = "pdf_glossary.html";
$doc = new DOMDocument();
$doc->formatOutput = true;
$doc->load($source);
$xpath = new DOMXPath($doc);
//find all glossary entries
$nodes = $xpath->query("//GlossaryEntry");
$arr = Array();
foreach ($nodes as $node){
    $value = getDefinition($node);
    $term = getNodeValues($node);
    $arr[$term] = $value;
}
ksort($arr, SORT_NATURAL | SORT_FLAG_CASE);
$new_doc = createPage($arr);
//Create in the directory where
//the glossary topic files are.
//This way any hrefs will be valid.
$new_doc->save($dest);
//end main
/**
* Iterate over node and return
* definition or link
 * @param DOMNode $node Node containing the definition
 * @return string
*/
function getDefinition($node) {
$definition = "";
foreach($node->childNodes as $n) {
if($n->nodeName == "Definition") {
// link or text
if(trim($n->nodeValue) != "") {
$definition = trim($n->nodeValue);
} else {
$definition = basename($n->getAttribute("Link"));
}
}
}
return $definition;
}

/**
 * There may be more than one Term
 * so get all the terms.
 * @param $node DOMNode The node containing the terms
 * @return string
 */
function getNodeValues($node) {
$value = "";
foreach($node->childNodes as $n) {
if($n->nodeName=="Terms") {
foreach($n->childNodes as $t){
if ($t->nodeName == "Term") {
$value .= trim($t->nodeValue) .", ";
}
}
}
}
return trim($value, ", ");
}

/**
 * Create new Flare glossary page
 * with styles embedded in the head.
 * @param Array $a Terms and their matching values
 */
function createPage($a) {
$new_glossary = "<?xml version=\"1.0\" encoding=\"utf-8\"?>
<html xmlns=\"http://www.w3.org/1999/xhtml\"
xmlns:MadCap=\"http://www.madcapsoftware.com/Schemas/MadCap.xsd\"
MadCap:conditions=\"\General.Print\">
<head>
<title>Glossary</title>
<style type=\"text/css\">
div.gloss\_letter {
padding: .25em;
margin-top: .5em;
margin-bottom: .75em;
font-size: 16pt;
background-color: #ddd;
page-break-after: avoid;
}
div.gloss_term
{
    font-weight: bold;
    page-break-after: avoid;
}
h1.no_number
{
    mc-auto-number-format: '';
}
</style>
</html>
";
//create new DOMDocument
$new_doc = new DOMDocument();
$new_doc->loadXML($new_glossary);
$ns = "http://www.w3.org/1999/xhtml";
$body_node = $new_doc->createElementNS($ns,'body');
$new_doc->documentElement->appendChild($body_node);
$header = $new_doc->createElement('h1', "Glossary");
$header->setAttribute("class", "no_number");
$body_node->appendChild($header);
//keep track of previous letter to determine
//when to start a new header
$previous_letter = "";
foreach ($a as $key => $value) {
    $first_letter = strtolower(substr($key, 0, 1));
    if($first_letter != $previous_letter){
    //create new div
    $letter_div = $new_doc->createElement('div',
    strtoupper($first_letter));
    //set class attribute
    $letter_div->setAttribute("class", "gloss_letter");
    //append to body
    $body_node->appendChild($letter_div);
    $previous_letter = strtolower($first_letter);
    }
    $term_div = $new_doc->createElement('div', $key);
    $term_div->setAttribute("class", "gloss_term");
    $body_node->appendChild($term_div);
    //now load file and add to the body
    termDescription($new_doc, $body_node, $value);
}
return $new_doc;
}

/**
* Build the Description of each term.
* @param DOMDocument $new_doc The new glossary
* @param DOMNode $body_node The body node of the new glossary
* @param string $value The glossary topic URL or the plain text
*/
function termDescription($new_doc, $body_node, $value) {
//check if value is a file
if (file_exists($value)) {
    $d = new DOMDocument();
```


```php
$d->formatOutput = true;
$d->load($value);
$px = new DOMXPath($d);
$ns = $d->documentElement->namespaceURI;
if($ns) {
	$px->registerNamespace("ns", $ns);
	$nodes = $px->query("//ns:body");
} else {
	$nodes = $px->query("//body");
}
foreach ($nodes as $node){
	foreach ($node->childNodes as $n) {
		if ( !preg_match('/^h[1-6]$/', $n->nodeName) ) {
			$import = $new_doc->importNode($node, true);
			$body_node->appendChild($import);
		}
	}
}
} else { //plain text, create a <p>
	$pnode = $new_doc->createElement('p', $value);
	$body_node->appendChild($pnode);
}
}
?>
```

### C.3. 创建 <glossaryTerm> 标签

与版本 12 的脚本类似，此脚本将任何指向 HTML 术语表页面的引用替换为 <glossaryTerm> 标签。因为版本 11 没有 glossTerm 属性，生成的 <glossaryTerm> 标签更简单。以下是术语引用的示例：

```
<MadCap:glossaryTerm>Term</MadCap:glossaryTerm>
```

示例 C.3 中的脚本替换了示例 7.8 中的脚本。因为没有 glossTerm 值需要查找，所以不需要传入 Flare 术语表文件的名称。

与版本 12 的脚本一样，不能保证所有术语表引用都会被转换。要确定脚本是否成功，请按照第 9 章中第 9.6.1 节“使用项目分析”的说明操作。

如果您升级到版本 12，可以选择自动升级任何术语表引用。

### 示例 C.3 – 创建 <MadCap:glossaryTerm> 标签的脚本（版本 11）

```php
<?php
/**
* Replace any glossary hrefs with glossaryTerms. This script
* converts any internal glossary hrefs:
* <a href="glossary.html#term">Term</a>
* to:
* <MadCap:glossaryTerm>Term</MadCap:glossaryTerm>
* @param string $argv[1] The HTML glossary file
*/
$glossary = $argv[1];
//find all HTML files in the current directory
foreach (glob("./*.{xhtml,html,htm}", GLOB_BRACE) as $file) {
    $changed = false;
    $d = new DOMDocument();
    $d->formatOutput = true;
    $d->load($file);
    $xpath = new DOMXPath($d);
    //get namespace
    $ns = $d->documentElement->namespaceURI;
    if ($ns) {
        $xpath->registerNamespace("ns", $ns);
        //find all
        $elements = $xpath->query("//ns:a[@href]");
    } else {
        $elements = $xpath->query("//a[@href]");
    }
    if($elements->length > 0) {
        foreach ($elements as $node) {
            $href = $node->getAttribute("href");
            if (strpos($href, $glossary) !== false) {
                $xref = $d->createElement('MadCap:glossaryTerm', $node->nodeValue);
                $parent = $node->parentNode;
                $parent->replaceChild($xref, $node);
                $changed = true;
            }
        }
        if ($changed) {
            $d->save($file);
        }
    }
}
?>
```

[19] 为 Flare 11 创建的术语表可以与 Flare 12 一起使用。如果您升级到版本 12，可以选择升级您的术语表。

## 附录 D. 打印用术语表输出文件示例

本附录包含一个可与 Flare 打印输出一起使用的 HTML 术语表页面。要在 Flare 12 中创建 HTML 术语表页面，请使用示例 7.7 中的脚本；要在 Flare 11 中创建一个，请使用示例 C.2 中的脚本。

```xml
<?xml version="1.0" encoding="utf-8"?>
<!DOCTYPE html>
<html xmlns="http://www.w3.org/1999/xhtml"
 xmlns:MadCap="http://www.madcapsoftware.com/Schemas/MadCap.xsd"
 MadCap:conditions="Default.PrintOnly">
<head>
<title>Glossary</title>
<style type="text/css">
p.gloss_letter
{
 padding: .25em;
 margin-top: .5em;
 margin-bottom: .75em;
 font-size: 16pt;
 background-color: #ddd;
 page-break-after: avoid;
}
p.gloss_term
{
 font-weight: bold;
 page-break-after: avoid;
}
h1.no_number
{
 mc-auto-number-format: ''; /*no hl numeration*/
}
</style>
</head>
<body>
<h1 class="no_number">Glossary</h1>
<p class="gloss_letter">
A
</p>
<p class="gloss_term">
Apache FOP
</p>
<p>Apache FOP is an open-source Java application that converts XSL
Formatting Object files to PDF format. There are DocBook transform
files for creating <a class="link" href="db.gloss.html#db.gloss.fo" title="(XSL) Formatting Objects">FO</a> output. The latest stable
version of this program is version 1.1.</p>
<p class="gloss_letter">
X
</p>
<p class="gloss_term">
XHTML
</p>
<p>XHTML is a more well-formed version of HTML; unlike HTML it requires strict XML syntax. EPUB files must use XHTML rather than HTML. In this book the terms "HTML" and "XHTML" are usually used interchangeably.</p>
<p class="gloss_term">
XInclude
</p>
<p>Use XInclude statements to include documents in a "main" document. Use of XIncludes within DocBook is described in <a class="xref" href="db.xinclude.html" title="Including Files">the section called "Including Files"</a>. XInclude is defined by the World Wide Web Consortium (W3C) standard at <a class="link" href="http://www.w3.org/TR/xinclude/" target="_top">XML Inclusions (XInclude) Version 1.0</a>.</p>
</body>
</html>
```

此示例包含带有 CSS 指令的 <style> 元素。您也可以将 <style> 元素的内容放在 Content\Resources\Stylesheets 目录中的 CSS 文件中，并将 CSS 文件与目标文件或项目文件关联。然后，您可以使用 Flare 样式编辑器操作这些样式。因为这些样式仅适用于打印输出，请将它们放在 CSS 文件的 @media print 部分中。

## 附录 E. 导入 DocBook

DocBook 是由 [OASIS](https://www.oasis-open.org/) 维护的 XML 标准。与 DITA 类似，DocBook 是为技术传播者设计的。它在计算机行业和开源软件社区中被广泛使用。DocBook 是为 Flare 创建内容的绝佳选择，如果您需要将内容从 DocBook 迁移到 Flare，应该可以轻松完成。

您无法直接将 DocBook 内容导入 Flare。但是，DocBook 有一组开源样式表，可生成可轻松导入 Flare 的 HTML。以下是 DocBook 与 Flare 配合良好的几个原因：

- 您可以严格控制分块。
- 您可以轻松创建有效的 XHTML。
- 您可以完全控制 ToC 文件。如果您希望在 Flare 中保留与 DocBook 中相同的结构，可以使用 DocBook 样式表生成顶级 ToC，并可靠地将该 ToC 转换为 Flare TOC。
- 您可以包含或排除对 CSS 和 JavaScript 文件的引用。
- 表格和其他结构包含在 `class` 属性已设置的 `<div>` 标签中，因此您可以单独为它们设置样式。
- 您可以轻松删除编号和标签。
- 您可以轻松从 DocBook 生成的 HTML 中创建 List-Of 代理。

本附录介绍如何设置 DocBook 样式表以生成可轻松导入 Flare 的 HTML。我假设您已安装 DocBook 样式表，并熟悉如何设置参数和创建简单的自定义。如果您不熟悉 DocBook 样式表，即使您很了解它们，我也推荐 _DocBook XSL：完整指南_[Stayton, 2007]（Bob Stayton 著），该书有印刷版和在线版，网址为 http://sagehill.net。它提供了关于下载、安装、运行和自定义 DocBook 样式表的详细说明。

### E.1. 输出格式

本附录中的建议基于 DocBook 5.0 和用于 XHTML 输出的 DocBook 1.78.1 版 XSL 样式表。您可以使用 Flare UI 导入使用 DocBook 样式表创建的 XHTML 文件，也可以使用操作系统将输出文件直接复制到 Flare `Content` 目录。

### E.2. 分块参数

以下分块参数对将文件导入 Flare 有直接影响。

- **chunkoutput.encoding**: 确定输出编码。默认值为 `UTF-8`。

- **chunk.section.depth**: 确定输出中文件分块的级别。默认情况下，此参数设置为 1，这告诉 DocBook 分块器为每个章节[20]和每个一级部分创建单独的 HTML 文件，但有一个例外。默认情况下，分块器将第一个一级部分包含在其章节的 HTML 文件中。chunk.first.sections 参数控制此操作。如果将 chunk.section.depth 的值设置为 2，分块器将在二级部分进行分块，依此类推。此参数的最佳值取决于您的原始内容以及您的 DocBook 内容适合作为有意义的独立主题的程度。

- **chunk.first.sections**: 确定章节中的第一个部分是应显示为单独的 HTML 文件还是出现在章节文件中。默认情况下，此参数设置为 0，这告诉分块器将章节的第一个部分包含在章节文件中，以及第一个 <section> 标签之前的任何内容。

- **chunk.tocs.and.lots**: 确定是否为主 ToC 创建单独的文件。默认情况下，此参数设置为 0，这告诉样式表将 ToC 放在 index.html 文件中且不创建单独的文件。如果设置为 1，样式表将创建文件名以 -toc.html 结尾的 ToC。无论此参数的设置如何，ToC 列表元素始终可识别，因为样式表将 class 属性的值设置为 toc。

创建仅包含 ToC 的单独文件可能很有用。如果您使用脚本来处理 ToC，则包含 ToC 的文件名是一致的。如果顶级标记是 <book>，则为 bk01-toc.html；如果顶级标记是 <article>，则为 ar01-toc.html。另一个优点是，您知道此文件仅包含 ToC，不包含其他内容。

- **chunk.separate.lots**: 确定是否为表格、公式、图形和示例创建单独的 ToC 文件。默认情况下，此参数设置为 0，不创建单独的 ToC 文件。保持此参数不变，因为 Flare 使用 List-Of 代理来执行此功能。

- **html.ext**: 定义单个分块文件的文件扩展名。此参数的默认值为 .html（请注意，点 "." 必须是值的一部分）。Flare 创建的文件使用 .htm 扩展名。但是，您可能希望使用不同的扩展名以区分导入的文件和本机文件。

- **suppress.header.navigation** 和 **suppress.footer.navigation**: 确定是否在每个 HTML 页面的页眉或页脚中创建导航链接。默认情况下，这些参数设置为 0，即打开导航链接。因为 Flare 单独处理导航，所以应将此参数设置为 1。

### E.3. ToC 参数

DocBook 5.0 没有与 Flare TOC 文件直接对应的内容。[21] DocBook 文档是分层的，该分层结构决定了 ToC 的顺序。由于



例如，章节作为章中的嵌套元素出现，遵循它们在 DocBook 源中出现的顺序。

如果要使用从 DocBook 创建的 HTML ToC 生成 Flare TOC，需要考虑以下三个参数：

- **generate.toc**：确定输出中哪些元素应包含 ToC。要创建 Flare TOC 文件，只需要一个顶级 ToC，因此请按如下方式设置此参数：

```
<xsl:param name="generate.toc">
 article toc,title
 book toc,title
 </xsl:param>
```

要在其他级别创建 ToC，请使用 Flare 迷你 TOC 代理。例如，如果要在章节开头添加 ToC，请在该点添加迷你 TOC 代理。

- **toc.section.depth**：确定 ToC 条目的最深标题级别。默认情况下，此参数设置为 2，这意味着 ToC 将包含一级和二级标题（包括二级章节）。

如果 chunk.section.depth 和 toc.section.depth 具有相同的值，则每个输出文件都会有一个 ToC 条目。这是最常见的情况。如果 **chunk.section.depth** 大于 **toc.section.depth**，某些 HTML 文件将没有 ToC 条目，这可能导致它们无法访问。如果 **chunk.section.depth** 小于 **toc.section.depth**，某些 ToC 条目将指向页面内的锚点，而不是直接指向页面。如果是这种情况，请确保目标锚点具有 name 属性，因为 Flare TOC 条目只能指向带有 name 属性的锚点标记。您可以使用 tidy（参见第 3.1 节，“tidy”）或示例 5.5，“创建书签的脚本”中的脚本创建书签。

- **toc.list.type**：确定样式表用于 ToC 输出的 HTML 列表类型。默认值为 dl，但您可以自由更改此值，因为用于创建 Flare TOC 的脚本（示例 6.3，“创建 Flare TOC 的脚本”）可以处理 DocBook 生成的任何 ToC 列表类型。

## E.4. 标签和编号

默认情况下，DocBook HTML 样式表会为章节、附录、图形、表格和示例分配编号和标签。编号遵循这些元素在 DocBook 实例中的顺序。另一方面，Flare 项目通常是相关主题的集合，可能不会按固定顺序呈现。因此，在创建用于导入的 HTML 时，传统标签（如“第 5 章”）通常没有意义。

DocBook 样式表提供了一组参数，可轻松移除章节、附录、章节和部分的编号和标签。为此，请将以下参数的值设置为 0：chapter.autolabel、appendix.autolabel、section.autolabel 和 part.autolabel。

样式表没有用于关闭表格、图形、示例和术语表标签及编号的参数。为此，您需要添加一个简单的单行样式表自定义。该行如下：

```
<xsl:template match="table|figure|example|glossary" mode="label.markup">
```

您还需要在交叉引用的生成文本中关闭数字和标签。示例 E.1 包含一个 DocBook 样式表自定义，它修改生成文本参数以从交叉引用中移除标签和数字。

### 示例 E.1 – 移除从 DocBook 生成的交叉引用中的编号

```
<!-- Remove labels and numbers from xrefs -->
<xsl:param name="local.l10n.xml" select="document('')"/>
<l:l10n xmlns:l="http://docbook.sourceforge.net/xmlns/l10n/1.0">
<l:l10n language="en">
<l:context name="title">
<l:template name="table" text="§t Table"/>
<l:template name="figure" text="Figure - §t"/>
<l:template name="example" text="Example - §t"/>
</l:context>
<l:context name="xref-number-and-title">
<l:template name="table" text="the &#8220;§t&#8221; table"/>
<l:template name="figure" text="the &#8220;§t&#8221; figure"/>
<l:template name="example" text="the &#8220;§t&#8221; example"/>
<l:template name="section" text="&#8220;§t&#8221;"/>
<l:template name="appendix" text="&#8220;§t&#8221;"/>
<l:template name="chapter" text="&#8220;§t&#8221;"/>
</l:context>
</l:l10n>
</l:l10n>
```

如果按建议设置这些参数，并使用示例 6.3 中所示的脚本将 DocBook 创建的 HTML ToC 转换为 Flare TOC，则应该可以直接使用生成的 TOC。

## E.5. CSS 参数

如第 4 章所述，使用 Flare 处理 CSS 的最佳做法是从 HTML 文件的 <head> 标记中移除 CSS 指令（包括指向 CSS 文件的链接和 CSS 样式块），并移除所有内联 CSS 指令。

您可以通过设置以下参数值来指示 DocBook 样式表执行此操作。将 html.stylesheet、docbook.css.source 和 custom.css.source 参数的值设置为空。将 generate.css.header 和 css.decoration 参数设置为 0。

您仍然可以使用与 HTML 输出关联的任何 CSS 文件。只需将它们复制到 Content\\Resources\\StyleSheets 目录，并按照第 9.3 节“资源文件”中所述将其与项目或目标关联。

## E.6. JavaScript 参数

您可以通过将 html.script 参数设置为指向 JavaScript 文件，在 HTML 文件的 <head> 标记中包含对外部 JavaScript 文件的引用。

您还可以使用母版页（参见第 10.2.3 节，“母版页”）或在 HTML 页面的 <body> 中包含脚本。

## E.7. 表格

DocBook 样式表有几个与表格和 CSS 相关的参数。但是，您只需关注 table.borders.with.css 参数。将此参数设置为 0 会告诉样式表允许使用外部 CSS 文件而不是内联指令来设置表格样式。这还会关闭其他表格呈现参数，例如 table.cell.border.style。

DocBook 样式表将表格嵌套在 <div class="table"> 标记中，并将 class 属性添加到表格中的许多元素。因此，您可以为表格创建不与使用表格的 Flare 组件冲突的 CSS 样式。这意味着您不需要使用第 5.1 节“避免类冲突”中所示的脚本之类的脚本来避免冲突。示例 E.2 包含表格的 DocBook HTML 输出片段。

### 示例 E.2 – 从 DocBook 生成的表格片段

```
<div class="table">
<a id="glossary"></a>
<div class="table-title">
Glossary Table
</div>
<div class="table-contents">
<table>
...
```

如果使用 div.table table { ... } 之类的 CSS 指令来设置表格样式，您的样式将不会与 Flare 样式冲突。

由于 DocBook 样式表将表格标题嵌套在 class 属性设置为 `table-title` 的 <div> 标记中，您可以轻松为表格创建列表代理。样式表还以类似方式包装示例、图形和公式等元素的标题。

## E.8. 设置 DocBook 警示样式

如果使用 DocBook 警示（如 note、warning 等），需要考虑两个参数：

- **admon.graphics**：确定是否为警示包含图形。默认情况下，此参数设置为 0，这告诉样式表将警示包装在 `<div>` 标记中。如果将值设置为 1，样式表会创建一个 HTML 表格来包含图形和警示。非图形警示在 Flare 中更易于维护，因此将 **admon.graphics** 设置为 0 是合理的。如果要为警示使用图形，可以使用 CSS 设置背景图形。

- **admon.textlabel**：确定是否为警示包含文本标签。默认情况下，此参数设置为 1，这告诉样式表包含标签。将此参数设置为 0 可简化在 Flare 中维护警示。

Flare 有自己的警示样式，因此您可能希望将 DocBook 生成的警示转换为 Flare 警示。但是，请注意，与 DocBook 不同，Flare 警示只能包含一个 `<p>` 标记。

## E.9. 术语表和索引

第 7 章中的脚本可以处理 DocBook HTML 样式表创建的任何术语表。但是，以下两个参数可以简化创建和维护 Flare 术语表：

- **glossterm.auto.link**：确定是否将术语表引用（DocBook `<glossterm>` 标记）链接到定义。默认情况下，此参数设置为 0，这会关闭链接。在这种情况下，样式表将 `<glossterm>` 标记转换为 HTML `<em class="glossterm">` 标记。这使得将它们转换为 Flare `<MadCap:glossaryTerm>` 标记变得容易，您可以通过修改示例 7.8 中的脚本来实现。为此，请在此脚本中使用 XPath 表达式 `em[@class='glossterm']`，而不是查找本地链接。

- **glossentry.show.acronym**：确定是否显示 DocBook `<glossentry>` 中出现的首字母缩写词。将此值设置为 no 会将首字母缩写词从 HTML `<dt>` 标记中排除，从而简化 Flare 术语表的创建（详情请参见第 7 章）。

虽然 HTML 术语表可以轻松转换为其 Flare 等效项，但索引则更具挑战性。但是，您可以转换简单的 DocBook `<indexterms>`——即那些



没有二级或三级条目的条目 – 使用示例 E.3 中的脚本转换为 Flare 关键字。

为此，将 DocBook 参数 **index.links.to.section** 设置为 0，这会告诉样式表创建目标锚点标签，其 **class** 属性设置为 **indexterm**。这些目标锚点出现在应放置 `<MadCap:keyword>` 标签的位置。

在包含索引文件的目录中运行示例 E.3 中的脚本，并将该文件名作为参数传递。该脚本将所有 indexterm 锚点捕获到数组中，查找它们，并用 `<MadCap:keyword>` 标签替换它们。

## 示例 E.3 – 转换 DocBook 索引的脚本

```
<?php
/**
 * Convert DocBook generated index file,
 * works for <primary> only.
 * index.links.to.section must be off
 * @param string $Argv[1] The index file
 *@*/
$source = $Argv[1]; ①
$doc = new DOMDocument();
$doc->load($source);
$arr = createArray($doc);
createIndexEntry($arr);
/**
 * Create key=>value array of link and index term
 * @param DOMDocument $doc The index file
 * @return Array
 */
function createArray($doc) { ②
	$a = Array();
	$xpath = new DOMXPath($doc);
	$Ns = $doc->documentElement->namespaceURI;
	if($Ns) {
		$xpath->registerNamespace("ns", $Ns);
		$Elements = $xpath->query("//ns:dt/ns:a");
	} else {
		$Elements = $xpath->query("//dt/a");
	}
	$node = $Elements->item(0);
	if(! $node) {
		exit("Anchors not found.");
	}
	foreach ($Elements as $e){
		$val = trim($e->parentNode->firstChild->nodeValue, ", ");
		$a[$e->getAttribute("href")] = $val;
	}
	return $a;
}
/**
 * Create a MadCap:keyword for each item in an index file.
 * @param Array $arr key/value array of anchor and term
 */
function createIndexEntry($arr) {
foreach ($arr as $i => $value) { ③
    //get file name from $i
    $file = parse_url($i, PHP_URL_PATH); ④
    //find anchor
    $anchor = parse_url($i, PHP_URL_FRAGMENT);
    $doc = new DOMDocument();
    $doc->load($file);
    $xpath = new DOMXPath($doc);
    $ns = $doc->documentElement->namespaceURI;
    if($ns) {
        $xpath->registerNamespace("ns", $ns);
        $elements = $xpath->query("//ns:a[@id='$anchor']");
    } else {
        $elements = $xpath->query("//a[@id='$anchor']");
    }
    //there should only be one anchor
    $node = $elements->item(0);
    if(! $node) {
        echo "Anchor not found!";
        continue;
    }
    //replaceChild
    $key = $doc->createElement('MadCap:keyword');
    $key->setAttribute('term', $value);
    $parent = $node->parentNode;
    $parent->replaceChild($key, $node); ⑤
    //save file
    $doc->save($file);
}
?>
```

- 1 从包含 HTML 文件的目录运行，传入索引文件名。
- 2 此函数创建锚点和术语的关联数组。
- 3 遍历锚点/术语数组。
- 4 将页面名与锚点分开，以便加载正确的文档。
- 5 用 <MadCap:keyword> 标签替换锚点。

运行此脚本后，在导入前删除由 DocBook 样式表生成的索引文件；Flare 不需要此文件。

## E.10. 摘要

您如何使用 DocBook 以及如何使用 Flare 将决定如何设置各种参数，以及 DocBook 项目转换为 Flare 项目的难易程度。虽然 Flare 面向创建独立主题，但它常用于创建本可由 DocBook 创建的文档。转换为分块 HTML 的 DocBook `<book>` 可以轻松具有与作为三窗格目标输出的 Flare 项目相同的结构。

DocBook 的某些方面无法转换为 Flare。例如，您通常在转换过程中解析 DocBook 分析指令，因此它们不会传递到 HTML 输出，因而 Flare 无法使用。但是，DocBook 样式表的灵活性使得可以微调输出，以使导入 Flare 变得无缝。如果您按照第 12 章所述设置原型项目，则可能能够创建完全自动化的流程，从 DocBook 源转换、导入并构建 Flare 输出。

## 示例 E.4 – DocBook 的示例 XSL 自定义文件

```
<xsl:stylesheet xmlns:xsl="http://www.w3.org/1999/XSL/Transform"
 xmlns:d="http://docbook.org/ns/docbook" version="1.0">

<!--- Parameters optimized for Flare. Where there is no
 optimal value, the default is shown. --->

<!--- Chunking parameters --->
<xsl:param name="chunker.output.encoding">UTF-8</xsl:param>
<xsl:param name="chunk.section.depth">1</xsl:param>
<xsl:param name="chunk.first.sections">0</xsl:param>
<xsl:param name="chunk.tocs.and.lots">1</xsl:param>
<xsl:param name="chunk.separate.lots">0</xsl:param>
<xsl:param name="html.ext">.html</xsl:param>
<xsl:param name="suppress.header.navigation">1</xsl:param>
<xsl:param name="suppress.footer.navigation">1</xsl:param>

<!--- TOC parameters --->
<xsl:param name="generate.toc">
 article toc,title
 book toc,title
</xsl:param>
<xsl:param name="toc.section.depth">2</xsl:param>
<xsl:param name="toc.list.type">dl</xsl:param>

<!--- CSS parameters --->
<xsl:param name="html.stylesheet"></xsl:param>
<xsl:param name="docbook.css.source"></xsl:param>
<xsl:param name="custom.css.source"></xsl:param>
<xsl:param name="generate.css.header">0</xsl:param>
<xsl:param name="css.decoration"/></xsl:param>

<!-- JavaScript parameter -->
<xsl:param name="html.script"/></xsl:param>

<!-- Table parameters -->
<xsl:param name="table.borders.with.css"/></xsl:param>

<!-- Admonition parameters -->
<xsl:param name="admon.graphics"/></xsl:param>
<xsl:param name="admon.textlabel"/></xsl:param>

<!-- Glossary and index parameters -->
<xsl:param name="glossterm.auto.link"/></xsl:param>
<xsl:param name="glossentry.show.acronym"/></xsl:param>
<xsl:param name="index.links.to.section"/></xsl:param>

<!-- Label and numbering parameters -->
<xsl:param name="chapter.autolabel"/></xsl:param>
<xsl:param name="appendix.autolabel"/></xsl:param>
<xsl:param name="section.autolabel"/></xsl:param>
<xsl:param name="part.autolabel"/></xsl:param>

<xsl:param name="local.l10n.xml" select="document(' ')"/>
<l:i10n xmlns:l="http://docbook.sourceforge.net/xmlns/l10n/1.0">
  <l:l10n language="en">
    <l:context name="title">
      <l:template name="table" text="%t Table"/>
      <l:template name="figure" text="Figure - %t"/>
      <l:template name="example" text="Example - %t"/>
    </l:context>
    <l:context name="xref-number-and-title">
      <l:template name="table" text="the &#8220;%t&#8221; table"/>
      <l:template name="figure" text="the &#8220;%t&#8221; figure"/>
      <l:template name="example" text="the &#8220;%t&#8221; example"/>
      <l:template name="section" text="&#8220;%t&#8221;"/>
      <l:template name="appendix" text="&#8220;%t&#8221;"/>
      <l:template name="chapter" text="&#8220;%t&#8221;"/>
    </l:context>
  </l:l10n>
</l:i10n>

<xsl:template match="d:table|d:figure|d:example|d:glossary"
       mode="label.markup"/>
</xsl:stylesheet>
```

[20] 此处我使用 chapter 术语，但分块参数也适用于文章、附录等。

[21] DocBook 5.1 引入了 <assembly> 标签，它确实类似于 Flare TOC。但是，本附录假设您使用的是 DocBook 5.0。

## 术语表

### 锚点

HTML 锚点标签 <a> 执行两个功能；它可以是超链接的源或目标。作为源锚点时，<a> 标签具有 href 属性；作为目标锚点时，它具有 id 属性或 name 属性。源锚点可以直接指向内部或外部 HTML 页面，或指向页面内的目标锚点。直接指向 HTML 页面时不需要目标锚点；仅需要目标锚点来标识页面内的特定位置。在本书中，源锚点和目标锚点的术语按此处定义使用。

在 Flare 中，引用内部目标（即同一网站上的目标）的源锚点可以替换为 Flare 交叉引用。创建指向目标锚点的交叉引用时，必须在目标锚点上使用 name 属性，而不是 id 属性。

### 自动同步

Flare 的自动同步功能将导入的文件与其原始源关联，并在 Flare 每次生成输出时重新导入这些文件。通过 Flare UI 导入文件时，Flare 会提供此选项。

### 书签

Flare 书签是一个目标锚点。使用带有 name 属性的 HTML <a> 标签创建书签。使用 <MadCap:xref> 标签（交叉引用）链接到书签。使用 <MadCap:xref> 而非普通超链接的优势在于，与超链接不同，Flare 会动态确定交叉引用的文本，使用书签处的文本。如果更改该文本，Flare 会自动更新交叉引用的文本。

您可以创建指向任何主题页面的 <MadCap:xref> 交叉引用。但是，要创建指向页面内特定位置的 <MadCap:xref>，该位置必须有一个书签。使用 Flare 12 UI 创建交叉引用时，如果书签不存在，Flare 会创建一个。对于早期版本，或使用脚本创建交叉引用时，必须先创建书签。

对于 PDF 输出，Flare 提供在 PDF 输出中包含指向书签的链接的选项。如果选择此选项，书签将显示为 Adobe Acrobat Reader 左侧边栏中的可点击链接，与 TOC 项一起。

### 层叠样式表





## 层叠样式表 (CSS)

层叠样式表 (CSS) 用于格式化 HTML 文件。当您将 HTML 文件导入 Flare 时，也可以导入关联的 CSS 文件以保留原始样式。即使您导入了自己的样式表，Flare 在生成输出时也会包含针对 Flare 特定元素（例如 TOC 代理）的样式。

当 Flare 创建打印目标时，它使用 CSS 来设置输出样式。您可以在 CSS 文件中使用 @media print 块为 PDF 或 Word 输出添加针对打印的样式指令。

## 条件

Flare 条件允许您在生成中包含或排除内容片段。您可以将条件应用于整个主题或小至一个短语的内容片段。在将 Flare 用作单源解决方案时，条件是必不可少的组件。条件处理也称为剖析。

## 内容资源管理器

Flare 内容资源管理器是用于查看和更改内容文件及其他相关文件（例如母版页）的窗格。该窗口提供内容的文件系统视图，通常停靠在 Flare 界面的左侧。您可以双击此窗口中的主题文件以在编辑器中打开它们，也可以右键单击它们以在外部编辑器中打开。

## 交叉引用

Flare 交叉引用充当内部超链接：指向项目中页面或位置的指针。您使用带有 href 属性的 <MadCap:xref> 标记创建交叉引用，该属性指定终点。Flare 从终点动态创建交叉引用的链接文本。从 Flare 12 开始，如果您使用 Flare UI 创建交叉引用且终点是页面内的位置，Flare 将在不存在书签时创建一个书签。

## 达尔文信息类型化架构 (DITA)

达尔文信息类型化架构 (DITA) 是技术文档中使用的 XML 标准。与 Flare 类似，DITA 是面向主题的，包含任务、参考和概念等专用主题。

## DITA 地图

DITA 地图为 DITA 主题文件创建组织结构。在 DITA 项目中，它的功能类似于 Flare TOC 文件；它选择哪些主题出现在文档中，并确定这些主题出现的位置。

## DOCTYPE

DOCTYPE（或文档类型声明）指令位于 XML 文件的根标记之前或 HTML 页面的 <html> 标记之前。它告诉软件（例如浏览器）使用哪种 XML 模式，以及对于 HTML，使用哪个版本的 HTML 标准。您可以使用目标编辑器的“高级”选项卡告诉 Flare 向某些类型的 HTML 输出添加 DOCTYPE 声明。只有当您希望浏览器以严格模式而非怪异模式呈现页面时，Flare 主题文件才需要 DOCTYPE 声明。[22]

## 文档对象模型 (DOM)

文档对象模型 (DOM) 是将 HTML 或 XML 文档表示为可由计算机程序操作的树结构的一种方式。本书中的脚本通常使用 XPath 表达式搜索 DOM 对象。

## Doxygen

与 Javadoc 类似，Doxygen 是一个文档生成工具，它从函数签名和格式正确的注释中创建 HTML 格式的 API 文档。使用自动同步，您可以轻松导入使用 Doxygen 生成的最新版本的文档。

## 实体

实体通常表示键盘上不可用的字符。但是，实体也可以充当任意字符序列的宏。您可以使用 Flare 变量来替换充当宏的实体。要插入键盘上不可用的字符，请使用“插入”菜单下的“字符”选项。

## 片段

XML 片段是缺少根节点的 XML。例如，如果您使用 Pandoc 将文件转换为 HTML 且未指定 -s 选项，Pandoc 将创建一个 XML 片段。当 XML 将集成到现有文档中时，这很有用。通常，如果添加了根节点，XML 片段将格式正确且有效。

## 术语表

Flare 术语表文件是一个 XML 文件，它包含术语定义或指向包含定义的主题文件。Flare 术语表文件使用扩展名 .flglo，位于 Project\Glossaries 目录中。

## 内联标记

XML 标记分为两大类：内联和块。块标记用于诸如段落之类的内容，此类内容通过引入换行符来中断前一元素的流。内联标记用于诸如强调短语之类的内容，此类内容保持在块的流中。内联标记可以包含在其他内联标记或块标记中。但是，内联标记不能包含块标记。要为内联 HTML 内容附加样式，请使用 `<span>` 标记。要为块 HTML 内容附加样式，请使用 `<div>` 标记。

## Javadoc

Javadoc 是一个程序，它从包含特殊格式注释的 Java 源代码中创建 API 文档。Javadoc 创建 HTML 输出。这种外部生成的文档非常适合与自动同步一起使用，后者会在每次构建输出时自动重新导入内容。

## JavaScript 对象表示法 (JSON)

JavaScript 对象表示法 (JSON) 是一种开放标准的文本格式，通常用于向 Web 接口传输数据及从中接收数据。未格式化的 JSON 文本可能难以阅读。本书提供了一个用于将 JSON 文本格式化为更易读形式的脚本（参见第 11.4 节，“格式化 JSON 文本”）。

## Markdown

Markdown 是一种轻量级的纯文本标记语言，可轻松转换为 HTML。由于 Markdown 的设计初衷是转换为 HTML，因此使用 Pandoc 等工具将其导入 Flare 非常简单（参见第 3.2 节，“Pandoc”）。

## 母版页

母版页提供了一种在输出的每个页面中包含内容的方法。母版页通常用于在线输出。通过在母版页中包含内容，您可以在一个位置而不是多个位置维护该内容。母版页的扩展名为 `.flmsp`，位于 `Content\Resources\MasterPages` 目录中。

## 命名空间

XML 命名空间允许您合并来自不同 XML 架构的内容，而无需担心名称冲突。Flare 使用 `MadCap:` 命名空间来区分 Flare 特定元素与 Flare 主题中的 HTML 元素。

## Pandoc

Pandoc 是由 John McFarlane 开发的命令行工具，用于在文档格式之间进行转换。例如，Pandoc 能够很好地将 Markdown 和 Microsoft Word 格式 (.docx) 转换为 HTML。有关如何使用 Pandoc 将各种格式转换为 HTML 以导入 Flare 的说明，请参见第 3.2 节，“Pandoc”。

## 表现性标记

表现性标记表达作者希望内容如何呈现。例如，HTML <i> 标记表达作者的意图，即封闭内容应使用斜体字体显示。在大多数情况下，您应使用 CSS 而非表现性标记来定义内容的显示方式。例如，如果您想使用斜体字体显示变量名，可以按如下方式对其进行标记：

```
<span class="variable">myvar</span>
```

然后，使用 CSS 为 class 属性设置为 variable 的 <span> 标记内的内容指定斜体。这样，如果您后来决定将变量的样式更改为等宽字体，则只需更改 CSS 文件；内容可以保持不变。

## 项目

Flare 将相关主题文件分组为项目。项目可以包含任意数量的主题文件。Flare 项目目录包含项目的所有内容文件以及一个 Flare 项目文件，该文件是带有 .flprj 扩展名的 XML 文件。有关示例项目，请参见第 2.1 节，“Flare 项目结构”。

## 项目组织器

Flare 项目组织器是用于查看和更改项目属性及项目范围内任何对象的窗格。该窗口提供项目属性的文件系统视图，通常停靠在 Flare 界面的左侧。您可以从此窗口添加、更改或编辑项目属性。

## 代理

Flare 代理是一个 XML 标记，它告诉 Flare 在构建文档时在何处插入特定类型的内容。Flare 代理可用于主题文件和页面布局中，以创建目录、术语表、列表和其他对象。

## reStructured 文本

reStructured 文本是一种轻量级标记语言，通常由 Python 开发者用于记录代码。与 Markdown 类似，它可轻松转换为 HTML。





## root node

根节点是 XML 层次结构中的顶级节点；一个 XML 文档中只能有一个根节点。对于 HTML 页面，根节点是一个 <html> 标签。术语“根节点”也用于指文档片段的顶级标签。

## single sourcing

单源化是指创建一个文档（通常为 XML 格式），该文档可转换为多种输出格式，例如 HTML、EPUB 和 PDF。当需要编辑单源内容时，您只需更改源文档。这降低了维护成本，因为您只需在一个位置进行更改。

Flare 提供了创建单源文档所需的工具。但是，无论您使用什么工具，单源化都从来没有您想象中那么简单。您可能需要进行调整以适应不同的输出格式。例如，您可能需要为不同的输出格式使用不同的图形文件。Flare 条件使您能够支持此类调整。

## skin

皮肤是定义 Flare 输出文件特征的 XML 文件；其中一个特征是是否包含术语表。皮肤文件位于 `Project\Skins` 目录中，扩展名为 .flskn。

## snippets

Flare 代码片段是可插入到文档中的文档片段。文本代码片段是纯文本，而块代码片段可能包含标记。块代码片段在构建目标时生成内容时很有用。有关代码片段的完整讨论，请参见第 10.1.1 节“Flare 代码片段”。

## Flare source file

Flare 源文件是指 Flare 项目中的任何主题文件。虽然 Flare 主题文件可能是有效的 XHTML 文件，但它们也可能包含专有标记或其他导致其无效的差异。虽然 Flare 源文件可能不是有效的 XHTML，但 Flare 为 HTML 输出类型生成有效的 XHTML。在将 HTML 导入 Flare 时，这一区别尤其重要。有关更详细的讨论，请参见第 1 章。

## target

目标是输出类型的实例。常见的目标包括 PDF、Word 和 HTML5。您也可以拥有多个不同的 HTML 输出类型，每个都构成一个目标。Flare 目标文件的扩展名为 .fltar，存储在 Project\Targets 目录中。您可以使用程序操纵某些目标属性，例如 MasterToc 属性。Flare UI 提供了一个目标编辑器来操纵目标文件。从项目组织器中双击目标即可打开此编辑器。

## Target Editor

目标编辑器提供了一种操纵目标文件的简便方法。您可以通过双击“项目组织器”窗口中的目标文件来打开它。使用此工具所做的任何更改都会更改位于 Project\Targets 目录中的 XML .fltar 文件。

## TOC Editor

Flare 目录编辑器是用于编辑 Flare 目录文件的图形界面。您可以从“内容”文件夹中选择文件并将其拖放到目录中。目录编辑器操纵位于 Project\TOCs 目录中的 .fltoc 文件。从“项目组织器”中双击目录文件即可打开此编辑器。

## Flare TOC

Flare 目录文件是一种类似于 DITA 映射文件的 XML 文件。其扩展名为 .fltoc，位于 Project\TOCs 目录中。目录文件列出特定文档目录中出现的文件（或书签）。一个项目可以拥有任意数量的目录文件。在 Flare 界面中，您使用目录编辑器操纵这些文件。您可以使用多个 Flare 目录文件来创建不同的文档并输出不同的目标。

## topic

Flare 主题是自包含的独立单元。该概念源自 DITA。主题可以是通用的，也可以是专用的。专用形式包括任务、概念和参考。DITA 与 Flare 之间的一个主要区别在于，Flare 对主题的内部结构要求不那么严格。Flare 主题通常是一个单独的 HTML 页面。

## Tripane

Tripane 是一种面向 HTML5 目标的三部分式皮肤。Tripane 帮助包含三个框架：顶部的工具栏、右侧的内容以及左侧的导航。

## UTF-8

UTF-8 是 Unicode 标准的一种字符编码。Unicode 是一项国际标准，可以表示世界上大多数语言的字符集。UTF-8 是 Web 上占主导地位的字符编码，也是 XML 推荐的默认编码。UTF 字母源自 Universal Character Set、Transformation 和 Format。数字 8 表示 8 位字符集。

## variable

Flare 变量的作用与编程语言中的变量大致相同。当 Flare 构建目标时，它会将每个变量引用替换为与该变量关联的值。变量使管理易变的小块内容（例如产品名称）变得更加容易。当变量的值发生变化时，您只需在一个位置更改变量定义。在创建项目原型时，变量非常有用，因为您可以将文本替换为变量，然后为从原型创建的每个项目设置这些变量。

## verbatim

XML 或 HTML 标签中的逐字文本会原样呈现——文本中的换行符会被按字面解释，文本不会像在 HTML <p> 标签内那样自动换行。逐字标签可能会导致 PDF 和 EPUB 输出出现问题。如果逐字元素的文本超出 PDF 页面的宽度，它将被截断。电子书阅读器的行为各不相同，但通常允许在必要时对逐字标签内的文本进行重排。

HTML <pre> 标签是一个逐字标签。如果您担心某些输出类型中的逐字文本部分会被截断，可以使用 CSS 将标签的 white-space 属性设置为 pre-wrap。这样，阅读器或浏览器就会换行长行，而不是截断它们。

## well-formed

格式正确的 XML 文件按照 XML 标准使用正确的语法。[23] 例如，开始标记和结束标记匹配，标记名称不包含非法字符，并且文件只有一个根节点。如果存在架构且文件符合其约束，则 XML 文件被视为有效。XML 文件可以格式正确但无效。例如，如果 XHTML 文件在 <body> 标签内包含 <head> 标签，则该文件可能格式正确，但无效，因为根据 XHTML 标准，<head> 标签不能出现在 <body> 标签内。

## XHTML

XHTML 是符合 XML 标准的 HTML 版本；与 HTML 不同，XHTML 必须遵循严格的 XML 语法。本书将 HTML 和 XHTML 这两个术语混用。但是，请注意，Flare 要求您导入的任何 HTML 文件都必须是有效的 XHTML。如果文件不是有效的 XHTML，Flare 会尝试将其转换为 XHTML。例如，如果您导入使用 `<br>` 标签的文件，Flare 会将这些标签转换为 `<br />` 标签。

如果您直接将 HTML 文件复制到 Flare 项目中（跳过导入过程），请确保文件是有效的 XHTML。您可以使用 **xmllint** 或 **tidy** 来完成此操作。请注意，Flare XHTML 文件必须包含 XML 声明，尽管这不是标准 XHTML 文件的要求。

## XInclude

XInclude 标准允许您在 XML 页面中包含外部文档。XInclude 由万维网联盟（W3C）定义。[24] XML 文件和纯文本文件都可以被 XInclude。在 Flare 内容中，代码片段通常执行 XInclude 的功能。

## XML

XML（可扩展标记语言）是一种文本标记语言，用于定义创建可由机器和人类读取和处理的文档的规则。XML 是一种元语言，用于创建特定领域的标记语言。定义特定 XML 语言的一组规则称为 *架构*。

## XPath

XPath 是一种用于在 XML 文档中定位信息的语言。XPath 最初是为 *XSLT* 设计的，但也用于其他上下文，包括本书中许多脚本所使用的 PHP。您还可以使用带有 `--xpath` 选项的 **xmllint** 命令从命令行执行 XPath 表达式。

## XSLT

XSLT（可扩展样式表语言转换）是一种用于将 XML 文档转换为不同格式的语言，这些格式可以是其他形式的 XML，也可以是完全不同的格式（例如纯文本）。缩写 XSL 通常用作 XSLT 的同义词。





[22] 怪异模式是一种浏览器模式，旨在保持与旧版浏览器（如 Internet Explorer 5）的兼容性。

[23] https://www.w3.org/TR/xml/

[24] XML 包含（XInclude）1.0 版

## 参考书目

以下是书中列出的一些资源。有关本书的更多信息（包括可下载的示例），请访问：http://xmlpress.net/publications/flare-html.

- [Stayton, 2007] Bob Stayton. 《DocBook XSL：完整指南》. Sagehill Enterprises. 2007. http://sagehill.net.
- [MadCap Global, 2016] MadCap Software. 《MadCap 全局项目链接指南》. MadCap Software. 2017. http://docs.madcapsoftware.com/Flare2017/FlareGlobalProjectLinkingGuide.pdf.
- [MadCap Project, 2016] MadCap Software. 《MadCap 项目创建指南》. MadCap Software. 2017. http://docs.madcapsoftware.com/Flare2017/FlareProjectCreationGuide.pdf.
- [MadCap Styles, 2016] MadCap Software. 《MadCap 样式指南》. MadCap Software. 2017. http://docs.madcapsoftware.com/Flare2017/FlareStylesGuide.pdf.
- [Tregner, 2015] Tregner, Thomas, and David Owens. 《面向程序员的 MadCap Flare》. XML Press. 2015.

## 索引

### A

- 警示，设计 DocBook 样式，E.8
- 锚，6, 9.4, 9.4.1, 术语表
  - 书签和，5.5
  - 使用 tidy 创建，5.5
  - 面向的 TOC 文本，6.2
  - 类型，9.4
- 注释，11.3
  - 使用 class 属性突出显示，11.3
- Ant，A-A.8
  - 高级，A.7
  - 使用 Ant 自动化 XInclude，A.7.2
  - 生成文件，A.3
  - build.xml 文件，A.5
  - 安装，A.1
  - 宏，A.7.1
  - PHP 和，3.7
  - 预生成事件命令和，A.8
  - 属性，A.5
  - 属性文件，A.4
  - XSLT 任务，A.7.3
- API 文档，导入，1
- 属性
  - Flare 特定，4.1
  - TocEntry，6
- 自动同步，1, 8, 8.2, 9.1.1, 术语表
  - 与重新导入相比，16.3
  - 为 PDF 目标启用，12.3
  - 导入时启用，8.1
  - 链接项目和，17.1
  - 模板项目和，13.2
  - 与 TOC 处理，9.1.1
  - 为多个项目触发，17.2.3
  - 使用虚拟目标触发，17.2.3
- AutoExcludeNonTaggedFiles 属性，15.3
- AutoSync 属性，8.2, 15.3

### B

- 最佳实践
- 派生项目，17.2-17.2.1
- 模板项目，17.3
- 块标记，术语表
- 块代码片段，10.1.1
  - 示例，10.1.1
- 图书受众，P
- 书签，5.5, 9.4.1, 9.5, 术语表
  - 使用 tidy 创建，5.5
  - PDF，5.5
  - 验证，9.6.1.2
- BreakType 属性，6.2
- 浏览器扩展，3.8
- 生成错误，9.6.2
- 生成日志，9.6.2
- build.properties，Ant，A.4
- build.xml，Ant，A.5
- 生成
  - 自动化，11.6
  - Pre/Post 生成过程功能，11.7

### C

- 层叠样式表（另见 CSS）
- CatapultConditionTagSet 标记，10.2.1
- CatapultProject 标记，9.3, 15.3
- CatapultSkin 标记，12.5
- CatapultTarget 标记，9.1, 9.2, 12.3
- CatapultToc 标记，6
- CatapultVariableSet 标记，10.1.2.1
- 速查表，B
- 检查清单，导入任务，B
- chere 命令，Cygwin，3.4
- 分块，DocBook，E.2
- class 属性，4.1
  - 添加到元素，5.1
  - 避免冲突，5.1
  - 使用它设计注释样式，11.3
- CollectedSourceFiles 标记，15.3
- 命令行工具
  - Flare，1.1
  - Windows，3.4
- 注释，XML，11.3
- 条件，10.2.1-10.2.1.1, 术语表
  - 目录，2.1
  - 使用条件排除文件，16.2.3
  - 链接文件和，16.2.3
  - 源项目和，13.3.3.1
  - TOC 文件和，10.2.1.1
- ConditionTagExpression 标记，15.3
- ConditionTagSet 标记，10.2.1
- 配置选项，tidy，3.1
- 内容
  - 动态，10-10.1.3
  - 包含，10.1-10.1.1
- Content 目录，2.1, 8.1.1.2
- 内容资源管理器，2.1, 术语表
- 内容文件，源项目摘要，13.3.2.6
- 转换文档，注意事项，1
- 交叉引用，9.4, 9.4.1, 术语表
  - 将内部链接转换为，9.5
  - 将链接转换为，9.4
  - name 属性和，5.5
  - 样式设计，9.5.1
  - 更新，9.5
- CSS，4-4.2.1.4, 术语表
  - （另见 Flare CSS）
  - 应用 Flare，4
  - 使用 CSS 应用样式，4
  - 使用 CSS 分配母版页，10.2.3.1
  - 避免冲突，5.1
  - 目录，2.1
  - Flare 与标准，4
  - Flare 特定，4.1
  - 全局项目链接和，13.3.2.4
  - 内联，4
  - 本地，15.1.2
  - 母版样式表，4
  - 媒体类型，4.2
  - 打印中的有序列表，4.2.1.3
  - 页面特定样式，4
  - 导入后步骤，9.3
  - 优先级，4
  - 打印注意事项，4.2-4.2.1.4
  - 打印字体，4.2.1.4
  - 删除指向 CSS 的链接，5.4
  - 打印的空白处理，4.2.1.1
- 自定义文档，12.6
- Cygwin，3.4
  - PHP 和，3.7

### D

- 达尔文信息类型化架构（另见 DITA）
- 定义，纯文本与链接术语表，7
- DeleteStale 属性，15.3
- DeleteUnreferenced 属性，15.3
- 派生项目
  - 创建，15-15.3
  - 定义，13.1
  - 与源项目断开连接，15.3
  - 管理，17.2-17.2.1
- 目录，项目，2.1
- DITA，P, 术语表
- DITA 映射，术语表
- DocBook，E
  - 警示，E.8
  - 自动标记参数，E.4
  - 分块参数，E.2
  - CSS 参数，E.5
  - 术语表，E.9
  - JavaScript 参数，E.6
  - 标签和编号，E.4
  - 样式表自定义摘要，E.10
  - 表格参数，E.7
  - ToC 参数，E.3
- DOCTYPE，术语表
- 文档对象模型，6.2, 术语表
- DocumentProperties 属性，12.3
- 文档，自定义，12.6
- DOS 行尾，3.5
- dos2unix，3.5
  - Cygwin，3.4
- Doxygen，1, 8.2, 术语表
- 动态内容，10-10.1.3
- 动态文档，P

### E

- 编辑器
  - 外部，3.6
  - XML，3.6
- 元素（另见标记）
- 空项目，14.1
- 实体，3.1, 10.1.2, 术语表
- 错误，生成，9.6.2
- 排除的文件，13.1
- ExcludedFiles 标记，15.3
- 排除文件
  - 排除文件列表，16.2.2
  - 使用 XML，16.2.5
- 导出
  - 内容文件，12.1
  - PDF 项目，12.3
  - 项目，12.1
- 可扩展标记语言（另见 XML）
- 可扩展样式表语言转换（另见 XSLT）
- 扩展，浏览器，3.8
- 外部编辑器，3.6

### F

- 文件结构，2.1
- 文件类型，2.1
  - Flare 摘要，B
- 文件
  - 自动同步与重新导入，16.3
  - 从链接项目中排除，16.2-16.2.3
  - 导入链接，8.2
  - 链接，1.1
  - 删除引用的脚本，5.4
  - 存根，16.1
  - 同步，1.1
  - 取消链接，15.1.1
- Files 标记，15.3
- Firefox LinkChecker 扩展，9.4.1
- Flare 2016 r2，11.7, A.7.2
- Flare 2017，6, 6.2, 6.3-6.3.1, 9.1.1
  - 将主题添加到 TOC，6
  - XML 更改，6.3.1
- Flare 与动态文档，1.1
- Flare CSS，4-4.2.1.4
  - （另见 CSS）
  - 控件，4.1
  - data-mc-generated，4.1
  - 表格，4.1
- Flare 打印术语表，7.4
  - 版本 11，C.2
- Flare 项目结构，2.1
- Flare 源文件，1, 术语表
- Flare TOC
  - 目录，2.1
  - 标题标记不匹配，5.2
- Flare TOC（文件），术语表
- Flare 主题，术语表
  - 文件扩展名，2.1
- Flare XML 文件摘要，B
- .flcts 文件类型，10.2.1
- .flglo 文件类型，7, 术语表
- .flimpfl 文件类型，15.1
  - 派生项目，15.3
  - 删除，15.3
- .flimphtml 文件类型，8.1.1.4
- .flmsp 文件类型，10.2.3, 术语表
- .flsnip 文件类型，10.1.1
- .flprj 文件类型，术语表
- .flskn 文件类型，9.2.1, 术语表
- .fltar 文件类型，9.1, 12.3-12.4, 术语表
- .fltoc 文件类型，6, 6.3.1, 术语表
  - 条件和，16.2.3
- .flvar 文件类型，10.1.2.1, A.7.3
- 字体，4.2.1.4
- 片段，3.2.1, 3.3, 10.1.1, 术语表
  - （另见代码片段）

### G

- GeneratedFiles 标记，15.3
- ghostscript，Cygwin，3.4
- 全局项目链接，13
  - 简介
- 术语表，7-7.5, 术语表
  - 与目标关联，9.2
  - 转换 HTML，7-7.1
  - 将 HTML 链接转换为术语表引用，9.4.1
  - 为版本 11 创建，C.1
  - 创建术语表主题文件，7.2
  - 目录，2.1, 9.2
  - DocBook，E.9
  - Flare 11 与 Flare 12，7
  - 生成引用，7
  - 从 HTML 链接生成引用，7.5





- HTML 示例, 7.1
- 打印, 7.4
- 打印输出的代理, 7
- 创建 Flare 的脚本, 7.3
- 创建术语表主题的脚本, 7.2
- 用于...的外观, 9.2.1
- TermClass 属性, 7
- 术语表定义
  - 纯文本 vs. 链接, 7
- 术语表文件
  - 默认, 9.2
  - 示例, 7
  - 在项目中包含, 7
  - 输出示例, D
  - 源项目与, 13.3.3.2
- glossaryTerm 标记, 7.5
  - 创建脚本, 7.5
  - 版本 11, C.3
- glossTerm 属性, 7, C

## H

- head 标记
  - 与 title 标记的关系, 5.2
- 标题，title 标记和首个, 5.2
- 帮助，三窗格，术语表
- href 属性, 9.5, 术语表
- HTML
  - 清理, 3.3
  - 从 Markdown 转换, 3.2.1
  - 转换为 Flare 目录, 6.1
  - Flare 对 HTML 的使用, 1, 8.1.1.3
  - 术语表示例, 7.1
  - 导入到 Flare, 8.1-8.2
  - 永久导入, 8.1-8.1.1.5
  - title 标记, 5.2
- HTML5
  - 作为默认输出类型, 8.1, 9.6.2
  - HTML5 中的 id 和 name 属性, 5.5
  - HTML5 的目标文件, 9.3
  - 三窗格帮助示例, 12.5
- HTML_TIDY 变量, 3.1
- 超链接（参见链接）

## I

- id 属性, 6, 术语表
  - 对...的支持, 5.5
- IgnoreCase 属性, C
- 图像文件目录, 2.1
- 图像文件链接, 9.5
- 导入 Flare 项目向导, 8-8.1.1.5, 14.2, 16.3
  - 选项, 14.2
  - 屏幕截图, 14.2
- 导入任务清单, B
- 导入的项目, 15.3
- 导入
  - API 文档, 1
  - CSS 文件, 9.3
  - 将 HTML 导入 Flare, 8-8.2
  - 将 HTML 永久导入 Flare, 8.1-8.1.1.5
  - 导入向导, 8-8.1.1.5
  - 单个 HTML 文件, 8.1.1.3
  - 链接的文件, 8, 8.1, 8.2
  - 导入后步骤, 9-9.5.1
  - 为导入准备文件, 5
  - 资源, 8.1
  - 导入策略, 1
  - title 标记与, 5.2
  - 故障排除, 9.6-9.6.2
  - 使用项目分析工具验证, 16.3
- 包含文件列表, 16.2.1
- IncludeLinkedFiles 属性, 15.3
- IncludePattern 属性, 15.3
- 内联 CSS, 4
- 内联列表样式, 5.3
- 内联标记, 术语表

## J

- Javadoc, 13, 术语表
- JavaScript
  - 用于引用的 DocBook 参数, E.6
  - jQuery 库, 10.2.4
  - 主页与, 10.2.3
  - 代码片段与, 10.1.1
- JavaScript 对象表示法（参见 JSON）
- jQuery, 10.2.4
- JSON, 术语表
  - 用于 JSON 的 Ant 目标, A.5
  - 格式化, 11.4

## L

- 标签，删除 DocBook, E.4
- LastImport 属性, 15.3
- 布局，源项目与, 13.3.2.5
- libxml2, Cygwin, 3.4
- 行结束符，DOS vs. UNIX, 3.5
- 行换行, 11.5
- 链接检查器, 3.8, 9.4.1
- 链接的文件, 1.1, 13.1
  - 条件与, 16.2.3
  - CSS, 13.3.2.4
  - 目录, 2.1
  - 导入, 8.2
  - 在项目导入编辑器中定位, 15.1.1
  - 移动, 17.2.2
  - 命名约定, 13.2.1
  - 预生成事件命令与, A.8
- 链接的项目
  - 管理, 17-17.3
- 链接
  - 内部，转换为交叉引用, 9.5
  - 删除, 15.1.1
  - 删除 CSS, 5.4
  - 删除资源, 5.4
  - 高亮显示脚本, 9.4
  - 验证, 9.4, 9.6.1.1
- List-Of 代理, 10.2.2.2
- 列表，有序（参见有序列表）
- 本地 CSS 文件, 13.3.2.4
- 生成日志文件, 9.6.2, 11.6

## M

- 宏，Ant, A.7.1
  - 中的参数, A.7.1
- madBuild.exe, 11.6-11.7, A.5
- MadCap Analyzer, 9.6.1
- 映射，DITA, 术语表
- Markdown, 术语表
  - Ant 目标, A.7.1
  - 转换为 HTML, 3.2.1
  - 链接到, 8.2
  - XInclude 与, 10.1.3
- 标记，内联 vs. 块级, 术语表
- 主页, 10.2.3–10.2.3.2, 术语表
  - 目录, 2.1
- 主样式表, 4
- MasterPage 属性, 10.2.3.2
- MasterStylesheet 属性, 5.4, 10.2.3.2, 12.5
  - 项目文件, 9.3
  - 目标文件, 9.3
- MasterToc 属性, 9.1
- mc-auto-number-format 标记, 7.4
- mc-format 属性, 9.5.1
- mc-master-page 属性, 10.2.3.1
- .mcLog 文件类型, 9.6.2, 11.6
- 媒体类型，CSS, 4.2
- Mini-TOC, 10.2.2.1

## N

- name 属性, 3.1, 6, 术语表
  - 对...的支持, 5.5
- 命名空间, 3.3, 术语表
  - MadCap, 4.1
- 链接文件的命名约定, 13.2.1

## O

- 选项
  - tidy 配置, 3.1
  - xmlint 配置, 3.3
- 有序列表
  - 打印, 4.2.1.3
  - 设置样式的脚本, 5.3

## P

- 页面布局目录, 2.1
- Pandoc, 3.2–3.2.1.1, 10.1.3, 术语表
- PDF 目标
  - 创建, 12.3
  - PreserveTrackedChanges, 11.3
  - 示例, 12.3
- perl, Cygwin, 3.4
- PHP, 3.7
  - Cygwin, 3.4
- 弹出窗口, 10.2.4
- 生成前/后进程功能, 11.7
- 预处理, 5-5.5
- 表现标记, 3.1, 术语表
- 打印
  - CSS, 4.2-4.2.1.4
  - 字体, 4.2.1.4
  - 术语表, 7.4
  - 打印中的有序列表, 4.2.1.3
- 项目分析工具
  - 注释, 11.3
  - 使用...检查有效性, 9.6.1
  - 使用...验证交叉引用, 9.5
  - 使用...验证导入, 16.3
- 项目目录, 2.1, 8.1.1.4
- 项目文件, 2.1, 8.1.1.1
  - 源项目与, 13.3.3-13.3.3.7
- 项目导入编辑器
  - 自动包含链接文件设置, 17.2.1
  - 删除过时文件设置, 17.2.1
  - 删除未引用文件设置, 17.2.1
  - 文件状态报告, 15.2
  - 重新导入文件, 15.2
  - 设置, 17.2.1
- 项目组织器, 2.1, 9.2, 术语表
- 项目结构, 2.1
- 项目, 术语表
  - 与模板自动同步, 13.2
  - 创建派生项目, 15-15.3
  - 从原型创建, 12.5
  - 使用脚本创建, 12-12.6
  - 导出, 12.1
  - 导出 PDF, 12.3
  - 导入的项目, 15.3
  - 链接到现有项目, 16-16.3
  - 原型, 13.1
  - 源项目, 13, 13.1
  - 模板, 13.1, A.3
- 属性文件, 16.2.3
  - Ant, A.4
- 原型项目
  - 创建, 12
  - 定义, 13.1
  - 与源项目相比, 13.3.1
- 代理, 10.2.2-10.2.2.2, 术语表
  - 术语表, 7
  - List-Of, 10.2.2.2
  - 主页与, 10.2.3-10.2.3.2
  - Mini-TOC, 10.2.2.1

## R

- 重新导入文件与自动同步, 16.3
- 资源文件, 9.3
- 资源目录, 2.1, 8.1.1.2
- reSTructured 文本, 3.2, 8.2, 术语表
- 根节点, 术语表
  - 目录, 6, 6.2

## S

- 架构，XML, 术语表
- 脚本, 11-11.7
  - 注释, 11.3
  - 使用 madBuild.exe 生成, 11.6-11.7
  - 空 p 标记, 11.1
  - 格式化 JSON, 11.4
  - 最大行长度, 11.5
- 搜索, 11.2
  - Flare 内部, 5.2
  - title 标记, 5.2
- 单源发布, 术语表
- 外观, 术语表
  - 目录, 2.1
  - 术语表文件与, 9.2.1
  - 源项目与, 13.3.3.3
- 跳过的文件, 13.1
- SkippedSourceFiles 标记, 15.3
- snippetBlock 标记, 10.1.1
- 代码片段, 10.1.1-10.1.2.1, 术语表
  - 块, 10.1.1
  - 目录, 2.1
  - 中的 JavaScript, 10.1.1
  - 主页与, 10.2.3-10.2.3.2
  - 文本, 10.1.1
- SortAs 属性, 7, C
  - 在打印术语表中的使用, 7.4
- 源项目, 13
  - 创建, 13.3-13.3.2.5
  - CSS 文件与, 13.3.2.4
  - 定义, 13.1
  - 图像文件与, 13.3.2.2
  - 将现有项目链接到, 16-16.3
  - 管理, 17.1
  - 为...选择内容文件, 13.3.2-13.3.2.6
  - 选择项目文件, 13.3.3-13.3.3.7
  - 代码片段, 13.3.2.3
  - 目标文件与, 13.3.3.4
  - 主题文件与, 13.3.2.1
- 过时文件，删除, 17.2.1
- Stem 属性, C
- 结构，项目, 2.1
- 存根文件, 13.1
  - 在链接项目中管理, 16.1
- 样式表（参见 CSS）
- 同步文件, 1.1, 8.2
  - 与...的目录处理, 9.1.1
- 系统变量
  - LinkedFile, 6.3.1
  - LinkedHeader, 6.3.1
  - LinkedTitle, 6.3.1

## T

- 目录, 6-6.4
  - 将 HTML 目录转换为 Flare 目录, 6.2
  - DocBook 参数, E.3
  - Flare 默认, 9.1
  - HTML 示例, 6.1
  - HTML 目录 vs Flare 目录, 6
  - 识别缺失的主题, 9.6.1.3
  - Mini-TOC 代理, 10.2.2.1
  - 目录编辑器, 术语表
  - 导入后更新, 9.1-9.1.1
- 表格，CSS 类属性与, 5.1
- 标记
  - Flare 专有, 4.1
  - 删除空, 11.1
  - 根, 术语表
- 目标编辑器, 9.2, 术语表
  - 分配 PDF 属性, 12.3





- targets, 术语表
  - 与术语表关联, 9.2
  - 与主版页关联, 10.2.3.2
  - 构建 HTML5, 9.6.2
  - 默认, 8.1.1.4
  - 导出 PDF, 12.3
  - HTML5, 9.3
  - 示例 PDF, 12.3
  - TOC 文件与, 9.1
  - 使用虚拟项触发自动同步, 17.2.3
- 目标目录, 2.1, 8.1.1.4
- 模板项目
  - 向其中添加 Ant 文件, A.3
  - 向其中添加全局项目链接, 13
  - 与...自动同步, 13.2
  - 创建, 14-14.3
  - 定义, 13.1
  - 管理, 17.3
  - 保存, 14.3
- TermClass 属性, 7, 9.2
- 术语, 13.1
- 文本片段, 10.1.1
- tidy, 3.1, 术语表
  - 配置文件, 3.1
  - 配置选项, 3.1
  - 使用...创建书签, 5.5
  - Cygwin, 3.4
  - Word 文档与, 3.1
- title 标签
  - 使用...改进搜索, 11.2
  - 删除...的脚本, 5.2
- title 标签, 与 head 标签的关系, 5.2
- 标题和页眉, 5.2
  - 查找不匹配...的脚本, 11.2
  - 针对 PDF 目标的设置, 12.4
- TOC 编辑器, 术语表
  - 使用...与变量, 6.3.1
- TOC 文件
  - 条件与, 10.2.1.1
  - Flare 默认, 9.1
  - 设置主 TOC, 9.1
  - 源项目与, 13.3.3.5
  - 导入后更新, 9.1-9.1.1
  - 使用 xmllint 验证, 6.4

- TOC 标签同步, 6, 6.3
- TOC, Flare, 6-6.4
  - (另见目录)
- TocEntry 属性, 6
- TOCs 目录, 8.1.1.4, 9.1
- 切换器, 10.2.4
- 工具, 3-3.8
  - Flare 命令行, 1.1
- 主题文件, 13.3.2.1
- 主题
  - 与主版页关联, 10.2.3.1
  - 条件性的, 10.2.1
  - 识别缺失的, 9.6.1.3
- 三窗格帮助, 术语表
  - 术语表条目与, 7
- 导入故障排除, 9.6-9.6.2

## U

- UNIX 换行符, 3.5
- unix2dos, 3.5
  - Cygwin, 3.4
- 未链接文件, 13.1
- 取消链接文件, 15.1.1, 16.2.4
- 未引用文件, 17.2.1
- URI 方案, 9.4, 9.5
- UTF-8, 术语表

## V

- 验证
  - 为 TOC 文件使用 xmllint, 6.4
- 验证, 链接, 9.4
- 变量, 10.1.2-10.1.2.1, 术语表
  - 目录, 2.1
  - 使用...设置文档标题, 12.4
  - 使用...设置 Flare TOC 标签, 6.3.1
  - 源项目与, 13.3.3.6
  - VariableSet 文件, 10.1.2.1, A.7.3
- 逐字标签, 3.1
  - ...中的换行符, 3.5
- 逐字, 定义, 术语表
- 版本控制
  - 派生项目与, 17.2

## W

- Web 开发者, 3.8
- WebHelp, title 标签与, 11.2
- 格式良好, 术语表
- 空白字符, 3.6
  - 打印中的处理, 4.2.1.1
- Windows 任务计划程序, 11.6
- Windows, Cygwin 工具, 3.4
- 向导
  - 导出项目, 12.1
  - 导入, 8-8.11.5
  - 导入项目, 14.2
- Word 文档, 使用 tidy 清理, 3.1

## X

- XHTML, 术语表
  - ...的直接导入, 1.1
  - Flare 对...的使用, 1, 8.1.1.3
  - 验证, 3.3
- XInclude, 10.1.3, 术语表
  - Ant 目标, A.7.2
  - 回退, 10.1.3
  - 文本, A.7.2
  - 将 Ant 与...一起使用, A.7.2
  - 将 xmllint 与...一起使用, A.7.2
  - XML, A.7.2
- XML, 术语表
  - 注释, 11.3
  - 编辑器, 3.6
  - Flare 对...的使用, 1.1
  - 验证, 3.3
  - 打印输出中的空白字符, 3.6
- XML 声明, 1, 3.1, 8.1.1.3
- xmllint, 3.3, A.7.2, 术语表
  - 使用...解析 XInclude, 10.1.3, A.7.2
  - 使用...进行 XPath 处理, 6.4
- XPath, 术语表
  - xmllint 与, 6.4
- XSLT, P, A.7.3, 术语表
  - ...的 Ant 目标, A.7.3-A.8

## Z

- zip, Cygwin, 3.4

## 版本说明

### 关于作者

Peter Lavin 是一名居住在多伦多的技术文档编写人员，熟悉多种不同的创作工具和技术。他喜欢写作，并寻找通过自动化提高准确性和速度的方法。他还是 [面向对象的 PHP](http://example.com) 和 [面向作者的 DocBook](http://example.com) 的作者。

### 关于 XML Press

XML Press (http://xmlpress.net) 成立于 2008 年，旨在出版帮助技术传播者更高效工作的内容。我们的出版物支持经理、社交媒体从业者、技术传播者和内容策略师，以及支持他们工作的工程师。

我们的出版物可通过大多数零售商购买，并且针对商业、教育或促销用途的批量采购提供折扣价格。如需更多信息，请发送电子邮件至 orders@xmlpress.net 或致电 (970) 231-3624。

## 附录 F. 版权和法律声明

Peter Lavin

Copyright © 2017 Peter Lavin

版权所有。未经版权持有人事先书面许可，本书任何部分不得以任何形式或任何方式复制或传输，但评论中引用简短段落除外。

### 免责声明

本书中的信息按“现状”提供，不提供任何担保。尽管作者和 XML Press 在准备本书时已尽一切努力，但作者和 XML Press 对任何人或实体因本书所含信息而产生的任何损失或损害，概不承担任何责任或义务。

本书包含指向不受作者或 XML Press 控制的第三方网站的链接。作者和 XML Press 对任何链接网站的内容不承担责任。在本书中包含链接并不意味着作者或 XML Press 认可或接受对该第三方网站内容的任何责任。

### 商标

XML Press 和 XML Press 标志是 XML Press 的商标。

本书中提到的所有已知为商标或服务标志的术语均已适当大写。在本书中使用某个术语不应被视为影响任何商标或服务标志的有效性。

示例 5.1、5.3、5.2、7.4、7.5、7.7、9.5、9.7、11.1、11.2、11.5、C.1 和 C.2 由 Moneris Solutions Corporation 根据知识共享署名-非商业性使用-相同方式共享 4.0 国际许可协议授权。示例按原样提供，不提供任何明示或暗示的担保。未经 Moneris Solutions Corporation（3300 Bloor Street West, 法律部, 西塔 10 楼, 多伦多, 安大略省, M8X 2X2）的授权同意，禁止任何商业用途。

ISBN: 978-1-937434-52-6 (印刷版)
ISBN: 978-1-937434-53-3 (电子书)

XML Press
加利福尼亚州拉古纳希尔斯
http://xmlpress.net

## 目录

- 电子书简介 8
- 前言 9
- 序言 10
- 1. 谁需要这本书？ 10
- 2. 本书如何组织？ 11
- 2.1. 第一部分：入门 12
- 2.2. 第二部分：准备导入 12
- 2.3. 第三部分：导入 HTML 12
- 2.4. 第四部分：脚本 12
- 2.5. 第五部分：带全局项目链接的模板项目 13
- 2.6. 附录 13

### I. 入门 15

- 1. Flare 与 HTML 16
- 1.1. 动态文档 17
- 2. 关于 Flare 你需要知道的 19
- 2.1. Flare 项目结构 19
- 3. 工具包 23
- 3.1. tidy 23
- 3.2. Pandoc 26
- 3.2.1. 转换为 HTML 27
- 3.2.1.1. 默认 HTML 模板 27
- 3.3. xmllint 28
- 3.4. Cygwin 29
- 3.5. unix2dos 31
- 3.6. XML 编辑器 31
- 3.7. PHP 32
- 3.8. 浏览器 33
- 4. CSS 与 Flare 34
- 4.1. Flare 特定样式 36
- 4.2. CSS 与打印 37
- 4.2.1. 打印样式的怪癖 37
- 4.2.1.1. 空格 37
- 4.2.1.2. 标记和编号 37
- 4.2.1.3. 有序列表编号 38
- 4.2.1.4. 字体 38

### II. 准备导入 39

- 5. 预处理 40
- 5.1. 避免类冲突 40
- 5.2. HTML <title> 标签 42
- 5.3. <ol> 标签样式 43
- 5.4. 删除资源链接 45
- 5.5. 添加书签 46
- 6. 目录 48
- 6.1. HTML 目录 50
- 6.2. 从 HTML 目录创建 Flare TOC 51
- 6.3. Flare 2017 中的 TOC 和系统变量 54
- 6.3.1. 将 TOC 条目设置为系统变量 54
- 6.4. 使用 xmllint 验证您的 TOC 文件 56
- 7. 术语表 57
- 7.1. HTML 术语表 59
- 7.2. 创建术语表主题 60
- 7.3. 创建 Flare 术语表 63
- 7.4. 为打印输出创建术语表 66
- 7.5. 创建 <MadCap:glossaryTerm> 标签 73

### III. 导入 HTML 77

- 8. 导入 HTML 文件 78
- 8.1. 永久导入 HTML 文件 79
- 8.1.1. 发生了什么？ 82
- 8.1.1.1. 项目文件 82
- 8.1.1.2. 内容文件 82
- 8.1.1.3. HTML 文件的更改 83
- 8.1.1.4. 项目目录 83
- 8.1.1.5. 永久导入摘要 84
- 8.2. 同步文档 84
- 9. 导入 HTML 之后 86
- 9.1. 更新 TOC 文件 86
- 9.1.1. 为同步文件更新 TOC 文件 87
- 9.2. 术语表文件 89
- 9.2.1. 术语表文件和皮肤 91
- 9.3. 资源文件 91
- 9.4. 检查链接 92
- 9.4.1. 检查和转换链接 95





### 9.5. 将内部链接转换为交叉引用 95
- 9.5.1. 交叉引用的样式设置 98

### 9.6. 故障排除 98
- 9.6.1. 使用项目分析 98
  - 9.6.1.1. 链接失效 99
  - 9.6.1.2. 书签失效 99
  - 9.6.1.3. 未在所选目录中的主题 99
- 9.6.2. 构建 HTML 目标 99

## IV. 脚本 101

## 10. Flare 中的动态内容 102
### 10.1. 包含内容 102
- 10.1.1. Flare 代码片段 102
- 10.1.2. 变量 104
  - 10.1.2.1. Flare 变量 104
- 10.1.3. 使用 XInclude 105
### 10.2. 其他 XML 对象 107
- 10.2.1. 条件文本 107
  - 10.2.1.1. 条件和目录文件 108
- 10.2.2. 代理 109
  - 10.2.2.1. 迷你目录 109
  - 10.2.2.2. 列表代理 109
- 10.2.3. 主版页 110
  - 10.2.3.1. 主版页和主题 110
  - 10.2.3.2. 主版页和目标 110
- 10.2.4. 切换器和弹出窗口 111

## 11. 脚本任务 112
### 11.1. 删除空 <p> 标签 112
### 11.2. 改进搜索结果 113
### 11.3. 将注释更改为批注 117
### 11.4. 格式化 JSON 文本 119
### 11.5. 设置最大行长度 122
### 11.6. 自动化构建过程 124
### 11.7. 构建前/后进程 (Flare 2016 r2 及更高版本) 124

## 12. 脚本创建项目 127
### 12.1. 导出项目 127
### 12.2. 审阅导出的项目 128
### 12.3. 创建 PDF 目标 129
### 12.4. 创建文档标题 132
### 12.5. 从原型创建新项目 133
### 12.6. 创建自定义文档 135

## V. 带有全局项目链接的模板项目 137

## 13. Flare 解决方案 138
### 13.1. 术语 138
### 13.2. 自动同步 140
- 13.2.1. 链接文件命名约定 141
### 13.3. 创建源项目 141
- 13.3.1. 源项目与原型项目 141
- 13.3.2. 为源项目选择内容文件 142
  - 13.3.2.1. 主题文件 142
  - 13.3.2.2. 图像文件 142
  - 13.3.2.3. 代码片段文件 142
  - 13.3.2.4. 链接的 CSS 文件 143
  - 13.3.2.5. 布局 144
  - 13.3.2.6. 摘要内容表 144
- 13.3.3. 为源项目选择项目文件 145
  - 13.3.3.1. 条件 145
  - 13.3.3.2. 术语表文件 145
  - 13.3.3.3. 皮肤 145
  - 13.3.3.4. 目标 146
  - 13.3.3.5. Flare 目录文件 146
  - 13.3.3.6. 链接的文件和变量 146
  - 13.3.3.7. 适用于源项目的项目文件 147

## 14. 创建模板 148
### 14.1. 创建空项目 148
### 14.2. 使用导入 Flare 项目向导 148
### 14.3. 另存为模板 152

## 15. 创建派生项目 154
### 15.1. 创建派生项目后的首要步骤 154
- 15.1.1. 删除链接 154
- 15.1.2. local.css 文件 155
### 15.2. 手动更新源文件 156
### 15.3. 理解导入的项目 158

## 16. 链接现有项目 161
### 16.1. 准备工作 161
### 16.2. 排除文件 162
- 16.2.1. 从包含文件列表中省略文件 162
- 16.2.2. 将文件添加到排除文件列表 162
- 16.2.3. 使用条件排除文件 162
- 16.2.4. 通过取消链接排除文件 164
- 16.2.5. 通过操作 XML 排除文件 164
### 16.3. 运行导入 Flare 项目向导 164

## 17. 管理链接的项目 168
### 17.1. 管理源项目 168
### 17.2. 管理派生项目 168
- 17.2.1. 更改项目导入编辑器中的设置 169
- 17.2.2. 管理现有链接文件 171
- 17.2.3. 自动同步所有项目 171
### 17.3. 管理模板项目 172

## A. 将 Apache Ant 与 Flare 配合使用 173
### A.1. 安装 Ant 173
### A.2. 使用 Ant 173
### A.3. 构建文件 173
### A.4. Ant 属性文件 (build.properties) 174
### A.5. Ant 构建文件 (build.xml) 175
### A.6. 将文件导入 build.xml 178
### A.7. 高级 Ant 179
- A.7.1. 使用宏 179
- A.7.2. 包含文件 180
- A.7.3. 应用 XSLT 182
### A.8. 目标和构建前命令 184

## B. 速查表 186

## C. Flare 11 版本的术语表脚本 189
### C.1. 创建 Flare 术语表 189
### C.2. 创建打印术语表 191
### C.3. 创建 <glossaryTerm> 标签 194

## D. 打印用术语表输出文件示例 196

## E. 导入 DocBook 198
### E.1. 输出格式 198
### E.2. 分块参数 199
### E.3. 目录参数 200
### E.4. 标签和编号 200
### E.5. CSS 参数 201
### E.6. JavaScript 参数 202
### E.7. 表格 202
### E.8. DocBook 提示的样式设置 203
### E.9. 术语表和索引 203
### E.10. 摘要 206

## 术语表 208

## 参考文献 218

## 索引 219

## F. 版权和法律声明 237

