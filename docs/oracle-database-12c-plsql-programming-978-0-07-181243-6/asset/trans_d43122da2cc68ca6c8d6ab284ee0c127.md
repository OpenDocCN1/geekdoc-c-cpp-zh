

![](img/c6a9fe25b56d6a929c5823c3d9577ddc_35_0.png)

## PART I

### Oracle PL/SQL

![](img/c6a9fe25b56d6a929c5823c3d9577ddc_37_0.png)

## CHAPTER 1

### Oracle PL/SQL Development Overview

本章将向您介绍 Oracle PL/SQL 开发。理解编程语言的如何、什么和为什么，为学习如何有效地使用编程语言解决问题提供了坚实基础。

本章涵盖以下内容：

- PL/SQL 的历史与背景
- Oracle 开发架构

本书中的开发示例均使用 SQL*Plus 工具呈现，因为在 Oracle 开发方面，它是最低通用标准。尽管 Dell 的 Toad 和 Oracle Developer 等开发工具在许多方面都很出色，但它们也存在一些弱点。它们的优点在于简化任务并披露否则可能隐藏数月或数年的元数据。它们的缺点则更为微妙。工具提供了解决问题的机会，而无需要求您理解问题或解决方案。偶尔，这可能会导致您选择一个次优或不正确的建议解决方案。依赖工具也会阻碍新开发人员的学习过程。虽然 SQL*Plus 也是一种工具，但它是所有其他集成开发环境（IDE）所基于的基础工具。扎实掌握 Oracle 基础知识和 SQL*Plus，能让您更有效地使用 IDE 工具。

### PL/SQL's History and Background

这是 Oracle Corporation 发展至今的简要版本。20 世纪 70 年代，Larry Ellison 在关系数据库管理系统（RDBMS）的理念中看到了商业机会。他与几位朋友于 1977 年成立了软件开发实验室（Software Development Laboratories, SDL）。几年后，创始人将公司名称改为关系软件公司（Relational Software, Inc., RSI），随后先后改为 Oracle Systems Corporation，最终改为 Oracle Corporation。通过内部开发与过去三十多年中多家公司的收购相结合，通常被称为 Oracle 的该公司已占据了 RDBMS 市场的大部分份额。

RDBMS 的概念比较复杂。大致上，其理念是（a）存储关于数据如何存储或结构化的信息，（b）存储数据，（c）通过一种通用语言访问和管理结构和数据。结构化查询语言（SQL）就是该语言（本书中读作“sequel”）。

Oracle 在 SQL 原始规范的基础上进行了创新，并创建了自己的 SQL 方言——过程语言/结构化查询语言（PL/SQL）。虽然 PL/SQL 的许多新功能已被 ANSI 92 SQL 标准采纳，但一些功能仍专属于 Oracle 数据库。这些专有功能使 Oracle 具有竞争优势。与一些公司不同，Oracle 不满足于仅仅做领导者。它之所以能保持领先地位和竞争优势，是因为它不断进行创新。同样，Oracle 目前为关系型和对象关系型数据库设定了行业标准。

Oracle 在 20 世纪 80 年代末创建了 PL/SQL，意识到需要对 SQL 进行过程化扩展。PL/SQL 过去和现在都是一种创新的命令式语言，支持事件驱动和面向对象编程。也许 PL/SQL 最重要的方面是，您可以在其中调用 SQL 语句，并从 SQL 调用 PL/SQL。人们仍然对 PL/SQL 望而却步，因为他们希望保持数据库中立，这是一种花哨的说法，表示他们希望 SQL 解决方案可以轻松移植到其他平台。尽管主要竞争对手已在其竞争数据库产品中添加了存储过程，但他们未能提供与 PL/SQL 相同的功能和能力。唯一的例外是 IBM，它只是以与 Oracle 数据库中非常相似的方式实现了 PL/SQL。不幸的是，对于 IBM 来说，Oracle SQL 和 PL/SQL 内置函数以及专有 SQL 扩展的集合使 Oracle 在 RDBMS 技术上保持领先。20 世纪 90 年代末，Oracle 意识到需要对 SQL 进行对象关系扩展。作为回应，它在 Oracle 8 数据库中引入了对象类型，并改造了 Oracle 数据库服务器。它从关系数据库管理系统（RDBMS）变成了对象关系数据库管理系统（ORDBMS）。Oracle 继续改进对象类型在 Oracle 8i、9i、10g 和 12c 版本中的工作方式。PL/SQL 是创建和使用这些对象类型的自然入口。显然，PL/SQL 使 Oracle 数据库中对象关系技术的部署和演进成为可能。

![](img/c6a9fe25b56d6a929c5823c3d9577ddc_39_0.png)

注意 对象关系模型一词与扩展关系模型一词可以互换，但 Oracle 更倾向于使用前者而非后者。

Oracle 还在 1998 年认识到在数据库内实现 Java 虚拟机（JVM）的重要性。Oracle 在 Oracle 9i 数据库中引入了 JVM。Oracle 在 Oracle Database 10g、11g 和 12c 中改进了 JVM 的实现。PL/SQL 接口用于访问在 JVM 中运行的内部 Java 库，以及访问 C 可调用语言中的外部库。ORDBMS 的完整功能之所以成为可能，是因为 PL/SQL 与嵌入式 JVM 的强大组合。事实上，PL/SQL 使我们所熟知的 Oracle 数据库的对象关系模型成为可能。

图 1-1 展示了 Oracle 数据库中 PL/SQL 演进的时间线。有趣的是，在该语言 28 年的历史中，Oracle 提供了 12 次主要功能升级。您会注意到，Pascal 几乎已经消失，而 Ada 在过去 30 多年中仅进行了四次升级。除了 PL/SQL 之外，唯一显示出此类功能投资的语言是 Java，而 Java 现在由 Oracle 拥有。

基于我多年使用该产品和其他数据库的经验，我得出结论：Oracle 将 PL/SQL 添加到 Oracle 数据库中是正确的决策。PL/SQL 是利用数据库服务器的一种极其宝贵且强大的工具。利用 Oracle Database 12c 服务器的能力对于开发动态且高效的以数据库为中心的应用程序至关重要。

### Review Section

本部分介绍了关于 Oracle 数据库历史和背景的以下详细信息：

- Oracle 起源于关系软件公司（RSI），而 RSI 起源于软件开发实验室（SDL）。
- SQL 语言是 Oracle Database 12c 数据库引擎的接口，Oracle 扩展提供了竞争优势。
- PL/SQL 语言扩展了 SQL 的行为，并使对象关系技术的演进成为可能。
- PL/SQL 封装了对嵌入式 Java 库的访问。
- PL/SQL 使对象关系 Oracle 数据库的实现成为可能。
- PL/SQL 使开发人员能够利用 Oracle Database 12c 服务器。

![](img/c6a9fe25b56d6a929c5823c3d9577ddc_40_0.png)

FIGURE 1-1. PL/SQL Language timeline

### Oracle Development Architecture

数据库架构有多个层级。Oracle Database 12c 的核心是 SQL。SQL 是 Oracle Database 12c 数据库引擎的接口，类似于汽车的方向盘、刹车和仪表盘。与汽车发动机类似的是服务器软件，其中包括一个存储和处理数据的“引擎”、一个管理事务的“变速箱”以及一个记录系统对文件执行操作的增强型“里程表”。服务器软件还包括管理系统内容完整性的支持程序，这些程序类似于轮胎、车身部件、座椅垫和保险杠。有关 Oracle Database 12c 架构的更多信息，请参阅附录 A。

优秀的机械师必须了解构成车辆的所有部件。同样，数据库管理员（DBA）必须了解与 Oracle 数据库系统相关的众多组件。DBA 是主要机械师，负责使用引擎、使用数据库

