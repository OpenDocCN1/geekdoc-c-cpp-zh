

## FAST Search

FAST Search Server 2010 为 SharePoint 搜索功能增加了新的元素和深度。

与基于关键字搜索返回搜索结果的 SharePoint 搜索不同，FAST 对内容进行额外处理，并允许更具上下文感知能力的内容。从最终用户的角度来看，FAST 最明显且最令人兴奋的功能之一是搜索结果预览功能，该功能直接在搜索结果页面上显示实际文档或文件。

有关更多信息，请参见第 20 章“FAST Search”。

## FAST Search Server for SharePoint (Intranet)

用于 SharePoint 内网站点的 FAST 是服务器场中的一项服务，它扩展了刚才描述的功能，首先添加了上下文搜索以及搜索结果预览功能。

该服务还为基于搜索的自定义和功能提供了一个框架。

## FAST Search Server for SharePoint Internet Sites (FSIS)

与内网功能类似，FSIS 经过授权，可用于基于 SharePoint 平台的面向公众的解决方案。

## SharePoint Online

SharePoint 可以通过托管产品在本地部署，也可以部署在“云”中。作为市场上不断增长的云产品的一部分，SharePoint Online 可从 Microsoft 获取，作为 Office 365 通信和协作产品套件的一部分。尽管在撰写本书时该功能尚未最终确定，但预计 SharePoint 2010 在线版本将与本地功能集保持更高的一致性。最显著的差异可能在于在线版本不支持 BCS 或其他数据集成功能、PerformancePoint 或 FAST。

撰写本书时，BPO 尚未达到 RTM 状态。

## Other Related Products

SharePoint 整体上继续以集成点或功能核心框架的形式进入越来越多的产品。SharePoint 集成的完整范围超出了本书的范围，但一些示例包括：

- Microsoft Office 产品：与 Office 2010 版本的集成最为深入，但早期版本也有集成点。通常被称为“好、更好、最佳”文档，一份名为“Business Productivity at Its Best”的 Microsoft 白皮书详细介绍了与早期版本 Microsoft Office 的部分集成。

- InfoPath 2010：是的，这是 Office 的一部分，但值得特别提及，因为 InfoPath 在创建和编辑数字表单方面的作用。

- PowerPivot for SharePoint：这为处理大型数据集提供了增强的 BI 功能。

- Microsoft Excel、Visio 和 Access：它们都有关联的 SharePoint Server 服务，可提供内容的服务器端管理。

- Project Server 2010：基于 SharePoint Server 2010 构建。

有许多示例可用。以下几个部分将重点介绍一些具体内容。

## SharePoint Designer 2010

SharePoint Designer 2010 (SPD) 是一种客户端应用程序工具，用于在无需编写代码的情况下编辑、配置和扩展 SharePoint 解决方案。在查看用于配置和自定义 SharePoint 的完整选项范围时，SharePoint Designer 处于中间位置。它比单独的 SharePoint 用户界面允许更多自定义，但不如 Visual Studio 提供那么多功能。SPD 的可能用户将包括高级用户、设计师（品牌）和开发人员。

随着 SharePoint Designer 2010 的推出，引入了许多重大改进和增强功能：

- 改进的工作流设计
  - 可与不同列表一起使用的可重用工作流
  - 工作流与 Visio 2010 进程图的集成
  - 从 SPD 将工作流导出到 Visual Studio 以进行进一步自定义的功能
- 添加和编辑列表窗体的能力大幅提升
- 可在 Visual Studio 中进一步扩展的开发工作起步
- 将外部数据和列表集成到 SharePoint 中

SPD 2010 是包括 Microsoft Office SharePoint Designer 2007 和 FrontPage 在内的一系列产品中的最新版本。需要注意的是，SPD 2010 仅适用于 SharePoint 2010 平台。SPD 2010 不适用于早期版本的 SharePoint。同样，早期版本的 SharePoint Designer 不适用于 2010 平台。如果用户需要安装两个版本的 SPD，则两者都需要是 32 位版本，因为 Microsoft 不支持在同一系统上同时使用 64 位和 32 位版本的 Office 产品。

本书全文中记录了有关 SharePoint Designer 的更多具体示例和指南。

有许多书籍可用于与 SharePoint Designer 2010 相关的特定主题。

## SharePoint Workspace 2010

SharePoint Workspace 是以前称为 Microsoft Office Groove 的产品的最新迭代。Workspace 既是客户端也是点对点应用程序，允许用户将 SharePoint 站点内容脱机，在脱机时进行更改，然后稍后与 SharePoint 服务器同步。Workspace 还允许在 Workspace 客户端之间共享内容。Workspace 具有许多有趣的功能，但这些功能超出了本书的范围。

## SUMMARY

本章描绘了 SharePoint 2010 如何影响组织以及用户为什么应该对其如何改善日常活动感到兴奋的广泛图景。

首先从业务角度，然后通过 SharePoint 特定术语介绍了核心概念，为本书后面更深入的主题奠定了基础。在深入研究所有可用的配置和自定义选项之前，需要了解列表、库和站点的工作原理。

最后，介绍了 SharePoint 2010 的不同版本，包含一些早期版本的熟悉概念，但 Foundation 和 Server 取代了 WSS 和 MOSS。还新增了新的搜索版本和云功能。既然有这么多选项可用，每个组织肯定都能找到可靠的选择。

下一章将介绍从技术和业务两个方面实施 SharePoint 的规划和准备主题。既然有这么多功能和选项可用，从坚实的基础开始就更加重要。

## Planning for SharePoint

### WHAT'S IN THIS CHAPTER?

- 介绍在 SharePoint 实施前和实施期间应考虑的主题
- 讨论规划阶段做出的决策的一些影响
- 为部署做准备并减轻挑战的建议策略和方法

在组织中有效规划 SharePoint 平台对于该平台的长期成功至关重要。类似于在自定义开发之前进行需求收集和设计的重要性，SharePoint 部署在推出实施之前需要前瞻性和勤勉。与开发工作一样，你可以事先投入精力，否则将被迫以后花更多精力来弥补。

许多组织都经历过 SharePoint 在有机会时倾向于在环境中“有机生长”的现象。因为 SharePoint 与现有客户端工具配合良好，并且它使人们能够更好地协作，一旦用户开始体验到其优势，他们通常希望将该工具用于各种目的。

过去几年中，“治理”一词一直被用作和滥用作为 SharePoint 规划和运营准备的涵盖性术语。不幸的是，它被过度使用以至于这个词本身已经失去了价值。但无论你给它起什么名字，规划对于成功实施都是必需的。

还请记住，并非所有组织都需要为每个规划主题找到答案，但至少应审查主题列表，找出在你的场景中需要解决的内容。本章试图涵盖规划 SharePoint 平台所需的足够准备主题，但并不涵盖所有内容——那将需要一本大得多的书。本章也不涵盖基于 SharePoint 构建的特定解决方案的规划主题。

