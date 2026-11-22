# 科学家的 Python 工具







## 作者简介

李·沃恩是一名程序员、教育家，也是《不切实际的 Python 项目》（无淀粉出版社，2019 年）和《现实世界的 Python》（无淀粉出版社，2021 年）的作者。作为埃克森美孚的高级科学家，他构建并审查了计算机模型，开发并测试了软件，并培训了地球科学家和工程师。他的书籍致力于帮助自学者提升 Python 技能，并在过程中享受乐趣！

## 技术审稿人简介

约翰·梅休是一名地球科学家，在数学、数据分析和科学计算方面拥有深厚背景。他是非营利组织“杰赫森之地”的联合创始人，目前担任其董事会成员兼首席执行官。他还创立了一家慈善捐赠咨询公司“东门倡导咨询”，旨在将捐赠者与非营利项目联系起来。


## 致谢

感谢 Bill Pollock，No Starch Press 的创始人兼总裁，让我又写了一本书。也要感谢 Frances Saux，她陪我完成了两本完整的书籍，并提供了花钱也买不到的最佳编辑。感谢 Gina Redman、Jill Franklin 和 Octopod Studios 提供了另一幅精彩的封面插图。感谢 Sarah De Vos 提供市场营销协助，Katrina Horlbeck Olsen 负责制作编辑，以及 No Starch Press 的其他员工，他们不知疲倦地制作“极致的极客娱乐”。

特别感谢 Anaconda Inc. 联合创始人兼 CEO Peter Wang，他致力于“让全世界都具备数据素养”。感谢 Anaconda 定制服务总监 James Bednar，他在数据可视化章节方面提供了宝贵的时间、指导和建议。也要感谢 Anaconda 数据科学家 Albert DeFusco，他在设置 Anaconda 发行版方面提供了技术协助，并就项目管理最佳实践以及 Anaconda Cloud 和 Nucleus 等产品之间的关系进行了有益的讨论。

感谢 John Mayhew 进行了彻底的技术审查并提供了有用的建议。两个头脑确实比一个好！也要感谢 Real Python 的内容撰稿人 Mike Driscoll，他在 Jupyter Notebook 和 JupyterLab 章节方面提供了建议。

最后，特别感谢 ExxonMobil 地质建模师 Andy Maas，他就 Python 大量绘图和编码工具进行了坦诚而沮丧的讨论。虽然其他人也有同样的担忧，但正是他直接启发了这本书。希望我对这些问题有所澄清。

## 简介

![](img/3b0a354c7b79ca72ad906e36596b24ff_24_0.png)

这本书面向希望在工作中使用 Python 编程语言的科学家和有志于成为科学家的人。它教授 Python 的基础知识，并展示了访问 Python 科学库宇宙的最简单、最流行的方法，记录工作的首选方法，以及如何保持各种项目的独立和安全。

作为一种成熟、开源且易于学习的语言，Python 拥有庞大的用户群和一个热情欢迎的社区，渴望帮助你发展技能。这个用户群为数据科学、机器学习、语言处理、机器人技术、计算机视觉等科学领域贡献了一套丰富的工具和支持库（预编译例程的集合）。因此，Python 已成为学术界和工业界最重要的科学计算语言之一。

然而，受欢迎程度是有代价的。Python 生态系统正在变成一片难以穿越的丛林。事实上，这本书源于与企业界科学同事的交谈。初学 Python 的他们感到沮丧、压力大，并陷入了*分析瘫痪*。处处都觉得必须做出关键而艰难的决定，比如用哪个库来绘制图表，用哪个文本编辑器来编写程序。他们没有时间或意愿去学习多种工具，因此想要选择未来影响最小的选项。

这本书旨在解决这些问题。它的目标是帮助你尽快、尽可能轻松地开始科学计算。把它当作一把砍刀，用来砍开 Python 发行版、工具和库的茂密丛林（图 1）。

![](img/3b0a354c7b79ca72ad906e36596b24ff_25_0.png)

图 1：砍开 Python 丛林

为了实现这个目标，我会帮你做出一些决定。由于每个人的需求都不同，这些决定不一定总是完美的，但它们应该代表明智的“无悔”选择，让你在积累更多经验后能够稍后自定义你的设置。

首先，你将使用免费的 Anaconda Python 发行版。作为最流行的 Python 发行版平台，它在全球拥有超过 3000 万用户。由 Anaconda, Inc. (https://www.anaconda.com/) 提供，它是 Python 数据科学的首选平台。Anaconda 将使安装 Python、设置计算环境以及长期保持其有序和最新变得容易。

请注意，本书面向为自己或团队编写脚本的科学家。它不面向从事*企业*软件的专业软件开发人员或工程师。它也只涉及免费开源软件。你的工作单位可能会使用专有或商业库，这些库取代了此处列出的库。

最后，本书不会教你如何*进行*科学、数据分析或你的工作所涉及的任何事情。它不会教你如何使用操作系统，也不会提供如何使用每个重要科学库的详细说明。这些每一项都需要大量专门的书籍，你可以轻松在书店或网上找到。相反，本书将向你介绍广泛科学学科中有用的基本工具和库，帮助你安装它们，并帮助你开始使用它们。并且，希望它能减少为科学设置和使用 Python 带来的很多压力。

## 为什么选择 Python？

既然你在读这本书，你可能已经下定决心使用 Python。然而，如果你还在犹豫，让我们看看为什么你可能想为科学编程选择 Python 的一些原因。否则，请随意跳到下一节“浏览本书”，第 xxvii 页。

Python 的设计理念强调简单性、可读性和灵活性。这些优先级使其成为研究和科学工作所有阶段的有用语言，包括一般计算、实验设计、构建设备接口、连接和控制多个硬件/软件工具、大规模数值计算以及数据分析和可视化。让我们来看看 Python 的一些关键特性，以及为什么它们是科学领域的绝佳卖点：

- **免费开源：** Python 是开源的，这意味着原始源代码可供任何人免费获取、重新分发和修改。它由志愿者团队持续开发，并由非营利组织 Python Software Foundation (www.python.org/) 管理。开源软件的一个优点是它经过严格检验；也就是说，由庞大的活跃用户群清除了错误和其他问题。此外，这些用户经常发布和共享他们的代码，以便整个社区都能获得最新技术。缺点是，开源软件可能更容易受到恶意用户的攻击，不如商业替代品用户友好，文档和支持也更差。

- **高级语言：** Python 是一种高级编程语言。这意味着计算系统的重要领域，例如内存管理，是自动化的并且对用户不可见。因此，Python 的语法对人类来说非常易读，使其易于学习和使用。

- **解释型：** Python 是一种解释型语言，这意味着它会立即执行指令——类似于在电子表格中应用计算——而无需编译代码。这能让你立即获得反馈，使 Python 具有高度交互性，并帮助你一旦出现错误就能捕捉到。然而，与 Java 和 C++ 等编译型语言相比，这确实会减慢语言的速度。

- **平台中立：** Python 可在 Windows、macOS 和 Linux/Unix 上运行，并且有适用于 Android 和 iOS 的应用。





广泛支持与共享学习：数百万开发者为 Python 提供了强大的支持系统。得益于这个庞大的社区，所有主要的 Python 产品都包含在线文档，你可以通过免费和付费的在线支持网站及教程轻松找到帮助和指导。同样，近年来与 Python 相关的印刷书籍和电子书数量激增，涵盖了从初学者到高级用户的广泛主题。

Python 乐于助人的用户群至关重要，因为编程的关键不在于背诵所有命令，而在于理解你想要做什么。你将花同样多的时间在在线搜索引擎上，就像在 Python 上一样，知道如何构建特定任务的问题（例如“如何在 OpenCV 图像上发布文本？”）将成为一项基本技能（图 2）。

![](img/3b0a354c7b79ca72ad906e36596b24ff_27_0.png)

图 2：程序员的秘密生活

在更受欢迎的支持网站中，有 Stack Overflow（https://stackoverflow.com/）。在许多情况下，你会发现你的查询已经得到解答。如果没有，请务必参观导览（https://stackoverflow.com/tour/）并访问提问部分（https://stackoverflow.com/help/asking/）以了解发布问题的正确方式。

你还可以找到专门用于特定科学领域中 Python 应用的网站。例如，Practical Python for Astronomers（https://python4astronomers.github.io/）是一个对天文学家有用的网站，而 Analytics Vidhya（https://www.analyticsvidhya.com/）是专为数据科学家设计的。

**自带电池：** Python 的一条口号是“自带电池”，这意味着它附带了实现完全可用性所需的所有可能部分。除了拥有大量有用工具的标准库之外，Python 还可以从广泛的第三方库中轻松升级。这些是由某个领域的专家编写和测试的 Python 程序，你可以将其应用于自己的工作中。一些示例包括 OpenCV（用于处理图像和视频数据）、TensorFlow（用于机器学习项目）和 Matplotlib（用于生成图表和图形）。这些库将大大减少你进行实验、分析和可视化数据、设计模拟以及完成项目所需编写的代码量。

**可扩展：** Python 可以轻松处理科学和工程中常用的大型数据集。你的主要限制将是计算机的处理速度和内存。作为比较，Microsoft Excel 电子表格在只有几万个数据点时就会出现速度和稳定性问题。随着电子表格数量的增加，复杂的 Excel 项目会变得脆弱，导致难以识别、查找和修复的错误。

Python 同时支持过程式和面向对象编程，这将帮助你为小型和大型项目编写清晰、逻辑严密的代码。Python 还会在错误发生时立即为你捕获错误。

**灵活：** Python 可以处理多种数据格式，并可用于运行科学实验和数据采集的仪器和传感器。作为一种“胶水”语言，它易于与 C、C++ 和 FORTRAN 等低级语言集成，并且对于连接多个脚本或系统（包括数据库和 Web 服务）非常有用。大量可用的第三方库使 Python 可扩展到许多任务。

## 浏览本书

本书既面向真正的初学者，也面向熟悉 Python 但不熟悉 Anaconda 或各种科学库的读者。它的设计旨在提供“一站式”服务，让你掌握足够的知识，开始处理数据并编写自己的程序。

想要快速入门 Python 的真正初学者应先阅读图 3 中方框所示的章节，然后返回第一部分完成第 5 章和第 6 章。

- 第一部分：设置你的科学编码环境
- 1 安装并启动 Anaconda
- 2 使用 Conda 环境保持井井有条
- 3 在 Jupyter Qt 控制台中进行简单脚本编写
- 4 编写你的第一个 Python 应用程序
- 5 Jupyter Notebook：用于计算研究的交互式日志
- 6 JupyterLab：你的科学中心

- 第二部分：Python 入门
- 7 整数、浮点数和字符串
- 8 变量
- 9 使用容器数据类型
- 10 流程控制
- 11 函数和模块
- 12 文件和文件夹
- 13 面向对象编程
- 14 记录你的工作

- 第三部分：Anaconda 生态系统
- 15 科学库
- 16 InfoVis、SciVis 和 Dashboarding 库
- 17 GeoVis 库

- 第四部分：基本库
- 18 Numpy：数值 Python
- 19 揭秘 Matplotlib
- 20 pandas、seaborn 和 scikit-learn
- 21 使用 Python 和 Pandas 管理日期和时间
- 附录：“测试你的知识”挑战的答案

图 3：学习 Python 的快速通道

更有经验的用户可能希望跳着读（例如，跳过 Python 入门部分）。考虑到这一点，以下是本书内容的简要概要。

# 第一部分：设置你的科学编码环境

第一部分介绍了如何安装、启动和浏览 Anaconda，以及如何使用 conda 包管理器（一个在 Windows、macOS 和 Linux 上运行的开源包和环境管理系统）。此外，你还将了解 shell、解释器、文本编辑器、笔记本和集成开发环境（IDE）的世界，包括何时以及为什么需要它们。第一部分包括以下章节：

**第 1 章，安装并启动 Anaconda：** 如何在 Windows、macOS 和 Linux 上安装 Anaconda，随后是对 Anaconda Navigator 图形用户界面（GUI）和替代终端命令提示符的导览。

**第 2 章，使用 Conda 环境保持井井有条：** 介绍虚拟环境的概念，让你隔离项目并使用不同版本的 Python 及其科学库。你将设置第一个 conda 环境，即包含特定 Python 版本的目录，并将在其中安装特定的 conda 包集合。这将使你能够保持项目井井有条，并防止不同版本的 Python 和/或各种库之间出现任何冲突。

**第 3 章，在 Jupyter Qt 控制台中进行简单脚本编写：** 介绍 Jupyter（IPython）Qt 控制台，这是一个轻量级界面，适用于交互式编码、快速概念测试和数据探索。

**第 4 章，使用 Spyder 进行严肃的脚本编写：** 介绍 Spyder，即随 Anaconda 包含的科学 Python 开发环境。Spyder 由科学家、工程师和数据分析师设计，提供全面开发工具的高级编辑、分析、调试和性能分析功能，以及科学应用的数据探索、交互式执行、深度检查和可视化功能。如果你是 Python 的完全新手，请跳至第二部分，你将在其中使用此工具和 Qt 控制台学习 Python 的基础知识。

**第 5 章，Jupyter Notebook：用于计算研究的交互式日志：** 介绍 Jupyter（IPython）Notebook，这是一个基于 Web 的交互式计算平台，结合了实时代码、方程、描述性文本、交互式可视化和其他类型的媒体。在 Jupyter 中编写的程序可以在原地进行广泛的文档记录，并转换为可发布的文章、交互式仪表板和演示文稿质量的幻灯片。

**第 6 章，JupyterLab：你的科学中心：** 介绍 JupyterLab，这是一个用于 Jupyter 笔记本、代码和数据的基于 Web 的交互式开发环境。JupyterLab 的灵活界面可以配置以支持数据科学、科学计算和机器学习中的广泛工作流。事实上，你可能会将大部分科学计算“生活”都花在这里，尤其是如果你是一名数据科学家的话。

# 第二部分：Python 入门

第二部分是 Python 编程语言的快速介绍。如果你已经熟悉基础知识，可以跳过此部分，并在需要时将其用作参考。第二部分包括以下章节：

- - **第 7 章，整数、浮点数和字符串：** 介绍 Python 的一些基本数据类型、运算符和错误消息。
- - **第 8 章，变量：** 介绍变量和变量命名约定。
- - **第 9 章，容器数据类型：** 介绍 Python 的元组、列表、集合和字典数据类型。
- - **第 10 章，流程控制：** 介绍流程控制语句、行结构以及处理异常（错误）的方法。




- 第 11 章，函数与模块：介绍抽象和封装等重要概念，用于使程序更易于阅读和维护。

- 第 12 章，文件与文件夹：介绍用于处理文件、文件夹和目录路径的模块和函数。

- 第 13 章，面向对象编程：介绍面向对象编程 (OOP) 的基础知识，用于使程序更易于维护和更新。

- 第 14 章，记录您的工作：介绍代码内文档的最佳实践。

# 第三部分：Anaconda 生态系统

第三部分介绍了 Anaconda Python 生态系统，并对许多重要的科学和可视化库（例如 NumPy、pandas 和 Matplotlib）以及如何在众多可用选项中进行选择进行了高层次概述。第三部分包括以下章节：

- 第 15 章，科学库：按功能（例如数据分析、机器学习、语言处理、计算机视觉、深度学习等）对核心科学库进行了概述。提供了在竞争库中进行选择的指南，并讨论了处理超大数据集的方法和库。

- 第 16 章，信息可视化、科学可视化和仪表板库：介绍了用于绘制统计和 3-D 数据并生成仪表板的最重要库。提供了在竞争库中进行选择的指南。

- 第 17 章，地理可视化库：介绍了用于绘制地理空间数据的最重要库。提供了在竞争库中进行选择的指南。

# 第四部分：基本库

第四部分介绍了使用 NumPy、Matplotlib 和 pandas（Python 科学库的“三大库”）的基础知识。这些库非常重要且广受欢迎，许多其他库都基于它们构建。

第四部分包括以下章节：

- 第 18 章，NumPy：数值 Python：介绍 NumPy，即 Python 中用于数学计算的模块。许多有用的科学库（例如 pandas 和 Matplotlib）都建立在 NumPy 之上。本节介绍了其部分关键概念和基础功能。

- 第 19 章，揭秘 Matplotlib：介绍 Matplotlib 的基础知识，Matplotlib 是 Python 中绘图的“元老”，包括其一些更令人困惑的方面。

- 第 20 章，pandas、seaborn 和 scikit-learn：介绍 pandas，即专为数据加载、操作和分析而设计的 Python 库。它提供用于操作数值表和时间序列的数据结构和操作，并包含数据可视化功能。本章围绕一个机器学习分类问题构建，该问题还涉及 seaborn（用于更轻松的 Matplotlib 绘图）和 scikit-learn（用于构建预测模型）。

- 第 21 章，使用 Python 和 Pandas 管理日期和时间：介绍在原生 Python 和 pandas 中处理日期和时间的方法。

# 附录

附录提供了本书中“测试您的知识”挑战的答案。

## 更新和勘误

本书可能会有多次印刷，您可以在 https://www.nostarch.com/python-tools-scientists 查看任何更新或更正。如果您发现任何拼写错误或错误，请将其报告至 errata@nostarch.com。请务必包括书名和受影响的页码（电子书读者应提及章节和小节）。

由于 Python、Anaconda 和科学库在不断发展，我在适当的地方提供了它们官方网站的链接，以便您随时找到有关这些产品的最新信息。

## 留下评论

如果您觉得本书有帮助，请花点时间留下在线评论，哪怕只是星级评分。您公正的意见将帮助其他用户在日益拥挤的 Python 编程图书市场中进行选择。

# 第一部分

### 搭建您的科学编程环境

在第一部分中，您将创建一个科学编程环境，并在此基础上构建未来多年的工作。您将从安装 Anaconda 开始，Anaconda 是一个适用于 Windows、macOS 和 Linux 的 Python 发行版，可提供本书中将使用的科学库的访问权限。然后，您将学习使用 conda 包和环境管理器来保持项目井井有条且保持最新。之后，您将熟悉流行的编码工具 Jupyter Qt 控制台、Spyder、Jupyter Notebook 和 JupyterLab。

这些编码工具可帮助您编写代码、运行代码并查看输出，如表 I-1 所示。如果您不确定表中任何术语的含义，请参阅“术语”侧边栏。

### 表 I-1：编码工具摘要

| | Qt Console | Notebook | Spyder | JupyterLab |
|---|---|---|---|---|
| **链接** | https://qtconsole.readthedocs.io/ | https://jupyter-notebook.readthedocs.io/ | https://docs.spyder-ide.org/current/index.html | https://jupyterlab.readthedocs.io/en/stable/ |
| **描述** | 类似终端的 GUI 应用程序，支持内联绘图，适用于内联图形、语法高亮、媒体导出、会话导出等任务。适合学习和教学。 | 基于 Web 的计算平台，允许您在单一文档中结合实时代码、方程、小部件、可视化、叙述文本、图像和视频。 | 具有编辑、分析、调试和性能分析功能的科学 IDE，此外还具备数据探索、交互式执行、自省和可视化功能。 | 适用于 Jupyter 的类 Jupyter 界面，让您以灵活、集成和可扩展的方式使用文档和活动，例如 Jupyter 文本编辑器、笔记本和自定义组件。 |

Jupyter Qt 控制台允许您在名为 IPython 解释器的窗口中执行命令并立即显示结果。您可以使用此控制台与数据交互并对其进行可视化。它也非常适合学习 Python。

著名的 Jupyter Notebook 是一个 Web 应用程序，允许您创建和共享包含实时代码、方程、可视化和叙述文本的文档。它是数据科学领域非常流行的工具，可让您完成从探索和清理数据到生成精美且交互式的报告、演示文稿和仪表板的所有工作。使用基于云的 JupyterHub，您可以将 Jupyter 笔记本提供给多个用户，例如一班学生或一个科学研究小组。

Spyder 和 JupyterLab 是集成开发环境 (IDE)。IDE 是为程序员提供一组用于软件开发的工具的应用程序。例如，IDE 可能包含用于调试软件和计时代码（或代码部分）运行时间的工具。IDE 是为特定应用程序平台构建的，并消除了开发生命周期中涉及的障碍。它们通常用于比控制台或笔记本中通常进行的更繁重的编程工作。JupyterLab 是 Anaconda 的 Project Jupyter 的下一代用户界面，它将经典的 Jupyter Notebook 与提供类似 IDE 体验的用户界面相结合。它总有一天会取代 Jupyter Notebook。

这些编码工具是 Interactive Python (IPython) 的产品，IPython 是一种用于交互式计算的命令行 shell。（命令行 shell 将操作系统的服务暴露给程序或人类用户。）IPython 仍在不断发展，2015 年该项目分拆，将与语言无关的部分（例如笔记本格式、Qt 控制台、Web 应用程序、消息协议等）放入了 Jupyter 项目。

名称 _Jupyter_ 引用了 Julia、Python 和 R 语言，尽管该项目支持 40 多种语言。分拆后，一些术语发生了变化。最显著的是，IPython Notebook 变成了 Jupyter Notebook。IPython 产品的功能也存在一些重叠。这可能会引起混淆，尤其是考虑到引用旧术语的在线文章和教程数量庞大。如果您对 IPython 和 Jupyter Notebook 的历史感兴趣，请查看 datacamp 博客文章“IPython 或 Jupyter？”，网址为 _https://www.datacamp.com/community/blog/ipython-jupyter/_。

## 术语

### 调试

查找、隔离和解决阻止程序正常运行的问题的多步骤过程，称为 _错误_。调试通常使用一个恰当地称为 _调试器_ 的程序来执行。调试器在受控条件下以逐步模式运行有问题的程序以跟踪其操作。这通常涉及在特定点运行或停止程序、跳过某些部分、显示内存内容、显示导致程序崩溃的错误位置等等。

### 可扩展

_可扩展性_ 是软件工程和系统设计中使用的一种原则，用于指示工具是否支持未来增长。例如，JupyterLab 设计为可扩展环境。JupyterLab 扩展是附加组件，可为 JupyterLab 界面提供新的交互功能。例如，_JupyterLab LaTeX_ 是一个允许您实时编辑 LaTeX 文档的扩展。_JupyterLab Plotly_ 是用于呈现 Plotly 图表的扩展，_JupyterLab System Monitor_ 可让您监控自己的资源使用情况，例如内存和 CPU 时间。您甚至可以为自己的项目编写自定义插件。

### IDE

IDE 是一种将其他专用实用程序集成到单一编程环境中的编码工具。这些专用工具包括文本编辑器、调试器、代码自动完成功能、错误高亮功能、文件管理器、项目管理器、性能分析器、部署工具、编译器等等。通过将常见的软件编写工具合并到单个应用程序中，IDE 提高了程序员的生产力，并使管理包含大量相互关联脚本的大型项目变得更加容易。缺点是 IDE 可能比较“重”，这意味着它们占用大量系统资源。对于初学者以及只需编写相对简单脚本的人来说，它们也可能有点复杂。

(continued)


**自省** 是指在运行时确定对象类型并检查其属性的能力。在 Python 中，对象是具有属性和方法的代码特性；你将在第 13 章了解更多相关内容。代码自省会动态检查这些对象并提供有关它们的信息。当可用自省功能时，将光标悬停在代码中的对象上会弹出一个窗口，列出对象类型以及有关使用它的有用提示。

**内核** 是操作系统核心的计算引擎。它始终驻留在内存中，这意味着操作系统不允许将其交换到存储设备。内核管理磁盘、任务和内存，并充当应用程序与硬件级别执行的数据处理之间的桥梁。

**性能分析** 是一种测量程序或程序组件运行所需时间或内存量的分析方法。性能分析信息可以优化代码并提高其性能。IDE（如 Spyder）内置了性能分析工具。

**Qt** 读作 "cute"，这是一个用于创建图形用户界面和可在 Windows、macOS、Linux 和 Android 上运行的跨平台应用程序的小部件（“Windows 小工具”）工具包。

**终端** 在现代用法中，终端是指终端模拟器，而不是显示器和键盘等实际硬件。模拟器提供一个基于文本的界面，用于输入命令，也可能被称为命令行界面（CLI）、命令提示符、控制台或 shell。主要操作系统都自带某种类型的终端。Windows 包含 Command Prompt 可执行文件 cmd.exe，用于运行磁盘操作系统（DOS）命令并连接到其他服务器。macOS 自带名为 Terminal 的程序，你可以使用它在操作系统中运行 Unix 命令，或使用 Zsh 或 Z shell 访问其他机器。Unix 通常包含一个名为 xterm 的程序，可以运行 Bash 或其他 Unix shell。终端并不十分用户友好，但它们允许访问有时仅在中央计算机上可用的信息和软件，例如文件传输协议（FTP）服务器。在终端中操作操作系统中的成千上万个文件和文件夹也比在图形窗口中更容易。你可以在计算机上自动化和加速工作流程，节省时间和麻烦。此外，你可以从终端运行 Python 程序以及许多 Anaconda 操作（作为使用 Anaconda Navigator GUI 的替代方案）。最重要的是，知道如何使用终端会让你的同事印象深刻。

完成第一部分第 4 章后，你可以进入第二部分“Python 入门”，以了解 Python 编程入门。如果你对 Python 很熟悉，完成第一部分后直接进入第三部分“Anaconda 生态系统”，以了解更多关于科学计算的基本包。

## 安装并启动 Anaconda

![](img/3b0a354c7b79ca72ad906e36596b24ff_40_0.png)

Anaconda 是世界上最流行的数据科学平台，提供大量常用科学库的访问权限。本章将指导你完成 Windows、macOS 和 Linux 上的 Anaconda 安装过程。要验证安装，你将启动 Navigator（Anaconda 的 GUI 界面），并快速浏览其功能。

### 关于 Anaconda

除了其他功能外，Anaconda 还包括帮助你编写代码和处理数据集的工具；Python 语言本身；称为 *packages* 的预编写程序集合；Navigator GUI；以及 *Nucleus*，一个社区学习和共享资源。其中大部分内容（如图 1-1 所示）由其他组织创建和维护，并通过 Anaconda 分发。

![](img/3b0a354c7b79ca72ad906e36596b24ff_41_0.png)

如果你是编程新手，可能对 packages 的概念不熟悉。Packages 是 modules 的集合，而 modules 是执行其他程序可使用的任务的单个程序。例如，一个 module 可能加载图像并将其从彩色转换为灰度。另一个 module 可能调整图像大小或裁剪图像。几个这样的图像操作 module 可能被分组在一起形成一个 package，而 package 的组合形成一个 library（图 1-2）。例如，OpenCV 计算机视觉库包括执行简单图像操作的 package、处理流媒体视频的 package，以及执行机器学习任务（如检测人脸）的 package。

![](img/3b0a354c7b79ca72ad906e36596b24ff_41_1.png)

不幸的是，module、package 和 library 这些术语经常混用，以至于它们可能指代同一件事。更糟糕的是，package 还可以指分发单元，与社区共享，可以包含 library、可执行文件或两者兼有。因此，你不应过于纠结于定义。

随 Anaconda 提供的许多科学 packages 需要大量 dependencies（其他支持 packages 的特定版本）才能运行。它们可能还需要特定版本的 Python。为了防止各种 Python 安装和其他 packages 相互交互并导致故障，并保持它们处于最新状态，Anaconda 使用名为 conda 的二进制包和环境管理器。你可以使用 conda 从 Anaconda 公共仓库安装成千上万个 packages。还有来自 conda-forge 等社区频道的数万个 packages。这些是在随 Anaconda 自动安装的几百个 packages 之外的。

Conda 将确保所有必要的 dependencies 随每个 library 一起安装，为你节省大量麻烦。如果缺少 dependency，它还会提醒你。最后，为了防止各种 packages 发生冲突，conda 允许你创建 *conda environments*，它们是科学项目的安全、隔离实验室。conda environment 中的 packages 不会干扰其他位置的 packages，当你共享一个 environment 时，可以确保包含所有必要的 packages。你将在第 2 章学习如何创建 conda environments。

下载 Anaconda 后，你将获得 Anaconda.org 的访问权限，这是一个包管理系统，可以轻松在 conda 和 Python Package Index (PyPI) 中查找、访问、存储和共享公共 notebooks、environments、databases 和 packages。你可以使用它在云端协作共享工作，或搜索和下载流行的 Python packages 和 notebooks。你还可以使用 conda-build 构建新的 conda packages，然后将其上传到云端与他人共享（或从任何地方访问它们）。

Anaconda 由 Anaconda, Inc. 开发和维护。除了我们将使用的免费 Anaconda Distribution（以前称为 *Anaconda Individual Edition*）外，该公司还提供商业版本。你可以在 `https://docs.anaconda.com/anaconda/` 找到所有版本的官方文档。Anaconda 也是 R 编程语言的一个发行版，conda 为 Ruby、Lua、Scala、Java、JavaScript、C/C++、FORTRAN 等语言提供包、依赖项和环境管理。然而，在本书中，我们将仅关注其与 Python 的配合使用。

安装 Anaconda 需要大约 5GB 的可用硬盘空间。否则，你需要安装 Miniconda，这是一个只需约 400MB 的最小安装，包含 Python 但不包含其他预安装的库。在安装 Anaconda 之前，也无需卸载任何现有的 Python 安装或 packages。

如果遇到问题，请参阅 `https://docs.anaconda.com/anaconda/user-guide/troubleshooting/` 中的故障排除指南和 `https://docs.anaconda.com/anaconda/user-guide/faq/` 中的常见问题解答。如果说明中出现任何不一致，请以安装向导中的说明为准。

### 在 Windows 上安装 Anaconda

你可以在 `https://docs.anaconda.com/anaconda/install/windows/` 找到官方的 Windows 特定安装说明。步骤 1 是下载 Anaconda Installer。你可能需要在 32 位或 64 位安装程序之间进行选择。除非你使用的是非常旧的计算机，否则你会想要点击 64 位选项。如果不确定，你可以通过导航到 **设置** ▸ **系统** ▸ **关于** 来验证系统类型。





单击安装程序会将 .exe 文件下载到您的“下载”文件夹（此过程可能需要几分钟才能完成）。此时，您可以选择使用 SHA-256 校验和来检查安装程序的完整性，SHA-256 校验和是一种用于检查文件是否损坏的数学算法。将新生成的校验和与事先生成的校验和进行比较，可让您检测数据传输过程中引入的错误。如果您选择运行校验和，请参阅 https://docs.anaconda.com/anaconda/install/hashes/ 中的说明。

要开始安装，请右键单击下载的 .exe 文件，并在弹出窗口中选择“以管理员身份运行”选项。以管理员身份，您将有权在系统上的任何位置安装 Anaconda。安装程序将要求您授予对计算机进行更改的权限。单击“是”。设置向导现在应该出现。单击“下一步”，然后同意许可证。

下一个窗口要求您选择安装类型。选择推荐的“仅限我”选项，然后单击“下一步”。接下来，系统会要求您选择安装位置。安装程序会建议在 C:\ 驱动器上您的用户名下创建一个文件夹。请注意，此路径应仅包含 7 位 ASCII 字符（数字、字母和某些符号），且不得包含空格。请记下此默认位置，然后单击“下一步”。

在“高级安装选项”窗口中，将 Anaconda 注册为默认 Python，且不要将其添加到 PATH。这是推荐的方法。这只是意味着您不需要使用“开始”菜单打开 Anaconda Navigator 或 Anaconda 命令提示符。通过选择环境变量复选框“将 Anaconda3 添加到我的 PATH”，您将能够在命令提示符中使用 Anaconda；但是，这可能会在未来引起问题。此外，您随时可以稍后将 Anaconda 添加到 PATH。单击“安装”继续。安装完成后，单击“下一步”。

安装窗口关闭后，系统可能会向您提供安装 PyCharm 或 DataSpell IDE 的选项。如果出现此选项，请忽略它并单击“下一步”。我们将使用 Spyder IDE，它已预安装在 Anaconda 中。

安装现在应该已完成。在最后一个窗口中，如果您想稍后查看，请选中教程复选框，然后单击“完成”。此时，可能会打开一个窗口，欢迎您使用 Anaconda 并邀请您注册 Anaconda Nucleus。您还应该在“开始”菜单中看到一个 Anaconda3 文件夹（图 1-3）。此文件夹应包含若干项目，例如 Navigator 和 prompts（用于输入文本命令的终端）。您还可能会看到用于启动 Jupyter 和 Spyder 的图标。

要验证 Anaconda 是否已正确加载，请单击 Windows“开始”按钮，导航到 Anaconda3 应用，然后从下拉菜单中启动 Anaconda Navigator。您也可以在 Anaconda 提示符终端中输入 anaconda-navigator。此窗口并不总是会自动弹出，因此请务必检查屏幕底部的任务栏。

要查看有关您的 Anaconda 发行版和 Python 版本的详细信息，请在 Anaconda 提示符中输入 conda info。

![](img/3b0a354c7b79ca72ad906e36596b24ff_44_0.png)

图 1-3: Windows“开始”菜单上的 Anaconda3 程序文件夹

### 在 macOS 上安装 Anaconda

您可以在 macOS 上使用图形设置向导或命令行安装 Anaconda 个人版。两者的说明均可在 https://docs.anaconda.com/anaconda/install/mac-os- 上找到。通过滚动到下载页面底部，选择适用于您操作系统版本的安装程序。下载完成后，您可以选择使用 SHA-256 校验和算法验证数据的完整性（请参阅第 9 页的“在 Windows 上安装 Anaconda”部分）。然后，双击下载的文件并单击“继续”以启动安装过程。

您将经过必需的“简介”、“自述文件”和“许可证”屏幕。“自述文件”屏幕中的“重要信息”框将包含特定说明，以防您希望偏离任何推荐的默认选项。完成这些屏幕后，单击“安装”按钮将 Anaconda 安装到 ~/opt 目录中。这是推荐的位置，但您可以使用“更改安装位置”按钮更改它。

在下一个屏幕上，选择“仅为我安装”，然后单击“继续”。此时，您可能会看到安装 PyCharm 或 DataSpell IDE 的选项。我们将使用随 Anaconda 预安装的 Spyder IDE，因此请单击“继续”跳过此步骤。此时，您应该会看到一个指示安装成功的屏幕。我强烈建议您花时间查看快速入门指南和教程。

要结束安装过程，请单击“关闭”。

要验证安装，请单击“启动台”，然后选择 Anaconda Navigator。或者，使用 CMD-SPACE 打开“聚光灯搜索”，然后输入 navigator 以打开该程序。您也可以访问 Mac 终端并输入 conda info，以查看已安装的 Anaconda 发行版和 Python 版本的详细信息。

### 在 Linux 上安装 Anaconda

由于 Linux 有多种发行版，我强烈建议您访问 https://docs.anaconda.com/anaconda/install/linux/ 上的官方 Anaconda 安装说明。如果您在 IBM PowerPC 或 Power ISA 计算机上运行 Linux，请参阅 https://docs.anaconda.com/anaconda/install/linux/-power8/。这些网站将帮助您安装与特定 Linux 发行版配合使用 GUI 包所需的依赖项。本节中介绍的说明适用于 x86 架构。

Linux 没有用于安装 Anaconda 的图形安装选项，因此您需要在大部分过程中使用命令行。首先，滚动到下载页面底部并单击适用于您系统的安装程序。下载完成后，您可以选择使用 SHA-256 校验和算法验证数据完整性（请参阅第 9 页的“在 Windows 上安装 Anaconda”部分）。打开终端并输入以下内容：

```
sha256sum /path/filename
```

然后，输入以下内容以开始安装：

```
bash ~/Downloads/Anaconda4-202x.xx-Linux-x86_64.sh
```

请注意上述 .sh 文件名中的日期。这应设置为您下载的文件名。如果您未将安装程序下载到“下载”目录，请将 ~/Downloads/ 替换为正确的路径。

在安装程序提示符处，按 Enter 查看许可证条款，然后按 Yes 同意。接下来，安装程序将提示您按 Enter 接受默认安装位置（这是推荐的），或指定备用安装目录。如果接受默认值，安装程序将显示以下内容：

```
PREFIX=/home/<user>/anaconda2 or 3>
```

然后它将继续安装，这可能需要几分钟才能完成。当安装程序询问“您是否希望安装程序通过运行 conda init 初始化 Anaconda3？”时，推荐的回答是“yes”。如果出于某种原因您决定回答“no”，请参阅安装网站上的说明和常见问题解答。

安装程序完成后，您将看到一条感谢您安装 Anaconda 的消息。忽略安装 PyCharm 或 DataSpell IDE 的链接，因为我们将使用随 Anaconda 预安装的 Spyder IDE。

为了使安装生效，您需要关闭并重新打开终端窗口，或输入命令 source ~/.bashrc。要控制每个 shell 会话是否默认激活 base 环境，请运行 conda config --set auto_activate_base True。如果不希望激活 base，请将此设置为 False。通常，您会希望将 base 环境用作默认环境。

要验证安装，请打开终端并输入 conda list。如果 Anaconda 正常工作，这将显示所有已安装包及其版本号的列表。您也可以输入 anaconda-navigator 以打开 Navigator。

## 了解 Anaconda Navigator

Anaconda Navigator 是一个桌面 GUI。它提供了一种友好的点击式替代方案，无需打开命令提示符或终端并使用键入的命令来操作 Anaconda。您可以使用 Navigator 启动应用程序、在 Anaconda.org 或本地 Anaconda 仓库中搜索软件包、管理 conda 环境、通道和软件包，并访问大量培训材料。它适用于 Windows、macOS 和 Linux。

### 启动 Navigator

在 Windows 上，安装程序将为 Navigator 创建“开始”菜单快捷方式。对于通过 *.sh 安装程序（如我们之前所做）在 Linux 或 macOS 上安装的 Anaconda，请打开终端并输入 anaconda-navigator。如果您在 macOS 上使用了 GUI (.pkg) 安装程序，请在“启动台”中单击 Navigator 图标。

### “主页”选项卡

Navigator 打开时会显示一个类似于图 1-4 中所示的窗口。应用程序磁贴（例如 Jupyter Notebook 和 Spyder）在您的视图中可能以不同方式排列。





![](img/3b0a354c7b79ca72ad906e36596b24ff_47_0.png)

图 1-4: Anaconda Navigator 主页标签页

您最初看到的窗口是主页标签页 1。主页下方列出了其他页面，包括环境、学习和社区。启动 Navigator 时，您将从 base (根) 环境 2 开始。环境只是用于隔离和管理软件包的文件夹或目录。base 环境是安装 Anaconda 的文件夹，例如 Windows 上的 C:\Users\<your_username>\anaconda3。

可滚动的主屏幕上填满了 Datalore、Spyder、命令提示符等应用程序的方形磁贴 3。每个磁贴包含一个徽标图标、应用名称、应用描述，以及根据当前状态显示的“启动” 4 或“安装” 5 按钮。每个磁贴右上角的“齿轮”图标还允许您安装应用，以及更新、删除或安装特定版本。Anaconda 的一大好处是，在安装应用时，它会自动查找并安装应用运行所需的所有依赖项（其他软件包），并在弹出窗口中显示这些依赖项的列表。

如果您从 Anaconda 提示符命令行界面安装软件包或工具，Navigator 主页标签页可能无法反映此更改。为确保此标签页始终保持最新，您可以单击右上角的“刷新”按钮 6。

在主页标签页左下角，您可能会看到 Anaconda Nucleus 7 的链接。您可以在此处加入，或使用右上角的按钮 8 登录现有帐户。请注意，此按钮可能名为“登录”或“连接”。只有在您打算通过云端共享项目来访问 Anaconda Nucleus，或访问 Anaconda.org 等存储库时，才需要登录。

### 环境标签页

现在让我们来看看环境标签页（图 1-5）。要打开它，请单击主页下方的“环境”链接。在这里，您可以管理 conda 环境，并从 Anaconda、conda-forge 和其他网站安装和卸载库。我们将在第 2 章中详细介绍此内容。

![](img/3b0a354c7b79ca72ad906e36596b24ff_48_0.png)

图 1-5: Anaconda Navigator 环境标签页

此时，您应该只能看到 base (根) 环境 2。屏幕上显示的其他环境，例如“Levy”、“golden_spiral”和“penguins”，是我之前使用屏幕底部的“创建”按钮 3 创建的。请注意，还有用于克隆、导入和删除环境的其他按钮。较新版本可能会显示用于将环境备份到云端的其他按钮。

同一时间只能有一个环境处于活动状态。单击环境链接会停用当前环境（例如“base”）并激活您单击的环境（例如“penguins”）。屏幕更新可能需要几秒钟。屏幕右侧将显示该环境中已安装软件包的列表，以及描述和版本号。另请注意，您可以使用主页标签页下拉菜单中的应用程序更改环境。

如果单击“已安装”下拉菜单，您将看到“未安装”、“可更新”、“已选中”和“全部” 4 的选项。在屏幕底部，您将看到当前已安装和可用的软件包数量 5。对于 base 环境，Anaconda 预安装的软件包可能会随时间略有变化，因此您看到的数量可能不同。

**注意** 您还可以通过访问 https://docs.anaconda.com/anaconda/packages/pkg-docs/ 查看哪些软件包随 Anaconda 预安装。您需要知道操作系统和 Python 版本。

当您选择 **未安装** 时，您将看到可从 Anaconda 获取但当前未在所选环境中安装的软件包列表。要查看来自其他来源（例如 conda-forge）的软件包，只需单击 **通道** 按钮 1 并选择或添加新通道（图 1-6）。通道只是 conda 查找软件包所采用的路径。处理软件包的其他选项包括为启用的通道更新软件包列表（更新索引）和搜索软件包。

![](img/3b0a354c7b79ca72ad906e36596b24ff_49_0.png)

图 1-6: “通道”下拉菜单可让您添加、更新和删除通道。

要从活动环境中删除软件包，请单击软件包旁边的复选框（图 1-7）。这将打开一个菜单，提供诸如标记软件包以供删除或安装特定版本号等选项，这将打开另一个菜单。

![](img/3b0a354c7b79ca72ad906e36596b24ff_49_1.png)

图 1-7: 为软件包标记操作

我们将在下一章中详细介绍软件包管理。您也可以访问 Anaconda 文档以了解更多相关信息（https://docs.anaconda.com/anaconda/navigator/tutorials/manage-packages/）。

### 学习标签页

在学习标签页（图 1-8）上，您可以了解更多关于 Navigator、Anaconda 平台和开放数据科学的信息。要打开它，请单击主页下方的“学习”链接 1。

![](img/3b0a354c7b79ca72ad906e36596b24ff_50_0.png)

图 1-8: Anaconda Navigator 学习标签页

单击“文档”、“培训”、“网络研讨会”或“视频”按钮 2 以查看相关磁贴项目。您可以一次性打开所有类别。要关闭高亮显示的类别，只需再次单击它即可。单击磁贴项目按钮将在浏览器窗口 3 中打开它。按钮选项为“阅读”、“查看”和“探索”。

### 社区标签页

在社区标签页（图 1-9）上，您可以了解更多关于 Navigator 的活动、免费支持论坛和社交网络的信息。要打开它，请单击主页下方的“社区”链接 1。

![](img/3b0a354c7b79ca72ad906e36596b24ff_51_0.png)

图 1-9: Anaconda Navigator 社区标签页

单击“活动”、“论坛”或“社交”按钮 2 会更改显示的磁贴。根据磁贴按钮，您可以“了解更多” 4、“探索” 5 或“参与” 6。单击磁贴按钮将在浏览器窗口中打开。

### 文件菜单

Navigator 屏幕左上角的“文件”菜单包括允许您设置首选项（图 1-10）和退出程序的选项。macOS 用户将在“首选项”菜单中看到其他选项，包括“服务”（用于链接到计算机的系统首选项菜单）、“隐藏 Anaconda-Navigator”（用于隐藏 Navigator 窗口）、“隐藏其他”（用于隐藏除 Navigator 之外的所有窗口）和“显示全部”（用于显示所有窗口）。有关“首选项”菜单选项的详细说明，请参见 https://docs.anaconda.com/anaconda/navigator/foviewer/。

“退出”选项将关闭 Navigator 并释放 Anaconda 使用的内存资源。

至此，Anaconda Navigator 的概览介绍完毕。您可以在官方文档 https://docs.anaconda.com/anaconda/navigator/ 中找到更多信息。在下一章中，我们将使用 Navigator 以及命令行界面来设置 conda 环境，使您的项目保持独立、安全和井井有条。

![](img/3b0a354c7b79ca72ad906e36596b24ff_52_0.png)

图 1-10: Windows 上的 Anaconda Navigator 文件 > 首选项菜单

## 摘要

在计算机上安装 Anaconda 后，您现在可以轻松访问 Python 及其数千个有用软件包的生态系统。您也是 Anaconda 社区的一员，拥有存储选项、大量学习机会，以及上传和共享自己构建的软件包的功能。最后，您已熟悉 Navigator 界面，可以使用点击式操作运行 Anaconda。

# 2

## 使用 conda 环境保持井井有条

![](img/3b0a354c7b79ca72ad906e36596b24ff_54_0.png)

您的每个 Python 项目都应该有自己的 conda 环境。conda 环境允许您使用任何版本的任何软件包（包括 Python），而无需担心兼容性冲突。您可以根据项目需求组织软件包，而不是用不必要的软件包杂乱基础目录。您还可以与他人共享环境，使他们能够完美复制您的项目。

上一章介绍的 Anaconda Navigator 为管理环境和软件包提供了易于使用的点击式界面。如需更多控制，conda 允许您在 Anaconda 提示符（Windows）或终端（macOS 或 Linux）中使用文本命令执行类似任务。





## 理解 Conda 环境

在本章中，我们将同时使用 Navigator 和 conda 来创建 conda 环境、安装包、管理包、删除环境等。在开始之前，让我们仔细了解一下 conda 环境有什么用处。

你可以将 conda 环境视为独立的 Python 安装。

图 2-1 中的货船代表 conda 环境管理器，它将每个环境视为一个安全的集装箱。每个“集装箱”都可以拥有自己运行特定项目所需的 Python 版本以及任何其他包。这些集装箱只不过是你计算机目录树中的专用目录。

![](img/3b0a354c7b79ca72ad906e36596b24ff_55_0.png)

如图 2-1 所示，你的计算机上可以加载不同版本的 Python 以及同一库的不同版本。如果它们位于独立的环境中，则会相互隔离且不会发生冲突。这一点很重要，因为你可能会继承那些仅在某些包的旧版本上运行的旧版项目。

图 2-1 中的起重机代表 conda 包管理器，它会查找并将包安装到你的环境中。将每个包视为装在集装箱中的独立物品，就像你本应多年前回收的那箱沉重的《国家地理》杂志一样。

包管理器确保你拥有包的最新稳定版本或你指定的版本。它还会查找并加载主包运行所需的所有依赖项，并使用正确匹配的版本。依赖项只是提供辅助功能的另一个 Python 包。例如，Matplotlib（用于绘图）和 pandas（用于数据分析）都构建在 NumPy（数值 Python）之上，没有它将无法运行。因此，如果可能，最好一次性安装项目所需的所有包，以避免依赖冲突。

如果你担心在每个 conda 环境中安装包是糟糕的空间管理，请放心。不会创建副本。Conda 将包下载到包缓存中，每个环境都链接到此缓存中的相应包。

默认情况下，此包缓存位于 Anaconda 发行版的 pkgs 目录中。要找到它，请打开 Anaconda Prompt 或终端（参见第 1 章中的说明）并输入 conda info。根据你的操作系统，你应该在 C:\Users\<username>\anaconda3\pkgs（Windows）、~/opt/anaconda3（macOS）或 /home/<username>/anaconda3/pkgs（Linux）中找到包缓存。

当然，此处的 <username> 指的是你的个人用户名。所示的 macOS 位置适用于图形化安装。如果你使用 shell 安装了 Anaconda，可以在 /Users/<username>/anaconda3 中找到它。无论如何，conda info 命令都会揭示其位置。

注意：默认情况下，每个用户都有自己的包缓存，不会与任何其他人共享。可以设置共享包缓存以节省磁盘空间并缩短安装时间。如果要在多个用户之间共享包，请参见 https://docs.anaconda.com/anaconda/user-guide/tasks/shared-pkg-cache/ 中的说明。

你也可以使用 conda info 命令（或 conda info --envs）来显示 conda 环境的存储位置。例如，在 Windows 中，默认位置是 C:\Users\<username>\anaconda3\envs。

安装 Anaconda 时会默认创建 base 环境，其中包含 Python 安装以及 conda 的核心系统库和依赖项。作为一般准则，避免向 base 环境安装其他包。如果需要为新项目安装其他包，请先创建一个新的 conda 环境。

## CONDA 和 PIP

你偶尔会遇到无法使用 conda 安装的包。在这种情况下，你需要使用 Python 包管理系统（pip）来安装。conda 和 pip 的工作方式类似，有两个例外。首先，pip 仅适用于 Python，而 conda 适用于多种语言。其次，pip 从 Python Package Index（https://pypi.org/，也称为 PyPI）安装包，而 conda 从 Anaconda 仓库（https://repo.anaconda.com/）和 Anaconda.org（https://anaconda.org/）安装包。你也可以在活动的 conda 环境中使用 pip 从 PyPI 安装包。为方便起见，conda 会在你创建的每个新环境中自动安装 pip 的副本。

不幸的是，当 conda 和 pip 一起用于创建环境时，可能会出现问题，尤其是当这些工具连续多次一起使用时，会建立难以复现的状态。这些问题中的大部分源于这样一个事实：conda 像其他包管理器一样，对其未安装的包的控制能力有限。当一起使用 conda 和 pip 时，以下是一般准则：

- 仅在通过 conda 安装可用包之后，再安装需要 pip 的包。
- 不要在 root 环境中运行 pip。
- 如果需要更改，请从头重新创建 conda 环境。
- 在环境（文本）文件中存储 conda 和 pip 要求。

有关此问题的更多详细信息，请参见 https://www.anaconda.com/blog/using-pip-in-a-conda-environment/。有关 pip 的更多信息，请参见 https://packaging.python.org/guides/installing-using-pip-and-virtual-environments/#creating-a-virtual-environment/。我们将在本章后面介绍如何创建 requirements 文本文件。

## 使用 Navigator 处理 Conda 环境

设置你的第一个 conda 环境非常简单。在接下来的章节中，我们将使用 Anaconda Navigator GUI 来处理 conda 环境。本章稍后，我们将在 Anaconda Prompt（或终端）中使用 conda 来执行相同的操作。Anaconda Prompt 和 Navigator 在第 1 章中已介绍。

### 启动 Navigator

在 Windows 中，转到“开始”菜单并单击 Anaconda Navigator 桌面应用。在 macOS 中，打开 Launchpad 然后单击 Anaconda Navigator 图标。在 Linux 中，打开终端窗口并输入 anaconda-navigator。

Navigator 启动时，会自动检查是否有新版本。如果你看到一个询问是否要更新 Navigator 的“更新应用程序”消息框，请单击“是”。要回顾 Navigator 界面，请参见第 1 章。

### 创建新环境

在 Navigator 中，选择“Environments”选项卡，然后单击“Create”按钮。这将打开“创建新环境”对话框（图 2-2）。因为这是你的第一个环境，请将其命名为 my_first_env。

![](img/3b0a354c7b79ca72ad906e36596b24ff_58_0.png)

图 2-2：Navigator 的“创建新环境”对话框

请注意图 2-2 中的“Location”信息。默认情况下，conda 环境存储在 Anaconda 安装目录的 envs 文件夹中。因此，使用 Navigator 时，必须为每个环境指定唯一名称。也可以使用命令行界面在其他位置创建环境。我们将在本节稍后的“指定环境的位置”（第 37 页）中介绍此选项。

首先安装的包是 Python。默认情况下，这是你下载并安装 Anaconda 时使用的同一版本的 Python。如果要安装不同版本，可以使用下拉菜单选择。

单击“Create”。大约一分钟后，你应该在“Environments”选项卡上看到新环境。现在你应该有两个环境：base（root）和 my_first_env。名称右侧的箭头表示 my_first_env 现在是活动环境（图 2-3）。活动意味着这是你当前正在工作的环境，加载的任何包都将放置在此文件夹中。单击列表中的名称会激活该名称并停用任何其他环境。

![](img/3b0a354c7b79ca72ad906e36596b24ff_59_0.png)

图 2-3：Navigator“Environments”选项卡上的新创建的活动环境（my_first_env）

“Environments”选项卡上还列出了 my_first_env 中安装的包及其版本号（图 2-4）。在窗口底部，你可以看到已安装了 12 个包。这些都是与 Python 相关的包。随着时间的推移，包的数量可能会发生变化，因此你可能会看到不同的数字。

| 名称 | 描述 | 版本 |
|---|---|---|
| ca-certificates | 用于与其他包一起使用的证书。 | |
| certifi | 用于提供 Mozilla CA 包的 Python 包。 | |
| openssl | OpenSSL 是 SSL 和 TLS 协议的开源实现 | |
| pip | PyPA 推荐的用于安装 Python 包的工具 | |
| python | 通用编程语言 | |
| python_dateutil | | |
| ruamel.yaml | | |
| setuptools | 实现 setuptools... | |
| vc | 用于强制不同 vs 版本构建的软件之间相互排斥的元包 | |
| vs2015_runtime | 与...关联的 Microsoft 运行库 | |
| wheel | 用于 Python 的内置包格式 | |
| win_inet_pton | 用从 Windows 提取 a 和 c rl 的 Python 模块 | |

12 个包可用

图 2-4：Navigator“Environments”选项卡上最初安装的包列表

恭喜，你刚刚创建了第一个 conda 环境！你可以立即开始使用 Python。但是，如果你需要其他包，例如 pandas 和 NumPy，则必须在此环境中安装它们。那么，让我们开始吧。





## 管理软件包

创建环境后，可以使用“环境”选项卡查看已安装的软件包、检查可用软件包、查找特定软件包并安装它，以及更新和删除软件包。

### 查找和安装软件包

要查找已安装的软件包，请单击其名称激活要搜索的环境（参见图 2-3）。如果右侧窗格中的已安装软件包列表很长且你不想滚动，请在“搜索软件包”框中开始输入软件包名称。这将减少显示的软件包数量，直到只剩下你想要的软件包。

要查找未安装的软件包，请单击右侧窗格上方的下拉菜单并选择“未安装”，以更改右侧窗格中显示的软件包选择（参见图 2-5）。

![](img/3b0a354c7b79ca72ad906e36596b24ff_60_0.png)

图 2-5：Navigator“环境”选项卡上可用但未安装的软件包列表

如图 2-5 左下角所示，创建新环境后，目前有 8,601 个软件包自动可用（此数字可能会随时间变化，因此你看到的可能不同）。要查看更多软件包，可以使用“环境”选项卡上的“通道”按钮添加通道。

单击 **通道** 打开对话框（图 2-6）。然后，输入 **conda-forge** 以访问 conda-forge 社区通道。该通道由数千名贡献者组成，他们为各种软件提供软件包（有关更多信息，请参阅 https://conda-forge.org/docs/user/introduction.html/）。

![](img/3b0a354c7b79ca72ad906e36596b24ff_61_0.png)

图 2-6：使用“通道”对话框添加 conda-forge

按 ENTER，然后单击 **更新通道** 按钮添加 conda-forge（图 2-7）。

![](img/3b0a354c7b79ca72ad906e36596b24ff_61_1.png)

图 2-7：使用“通道”对话框更新通道

“环境”选项卡右侧的窗格现在应刷新，以显示你拥有数万个可用软件包。你可以单击对话框中的相应垃圾桶图标来删除通道（参见图 2-7）。

注意 如果你想要的软件包无法从 Anaconda 获得，可以尝试使用 pip 从 Python Package Index (PyPI.org/) 安装，conda 默认在 conda 环境中安装 pip（有关详细信息，请参见第 24 页的“Conda 和 PIP”侧边栏）。

请记住，我们想要添加 NumPy 和 pandas。由于 NumPy 是 pandas 的要求，它包含在 pandas 依赖项列表中。因此，你只需安装 pandas。在右侧窗格顶部的搜索框中输入 pandas（图 2-8）。然后，单击 pandas 软件包旁边的复选框，并在右下角单击“应用”。要同时安装多个软件包，请在单击“应用”之前单击每个相应的复选框。

![](img/3b0a354c7b79ca72ad906e36596b24ff_62_0.png)

图 2-8：在“环境”选项卡上查找和安装 pandas 软件包

将打开一个新对话框，几秒钟后显示 pandas 依赖的软件包列表（图 2-9）。如你所见，NumPy 在其中。单击“应用”按钮完成 pandas 的安装。

如果切换到“已安装”列表，已安装软件包的数量将增加，列表将同时包含 pandas 和 NumPy。请注意，你可能需要清除“搜索软件包”框才能查看完整列表。

![](img/3b0a354c7b79ca72ad906e36596b24ff_63_0.png)

图 2-9：包括依赖项在内的要安装的软件包列表

你可能会注意到，某些主要库在“未安装”列表中似乎重复出现。例如，你可以在“matplotlib”和“matplotlib-base”之间选择（图 2-10）。“base”选项通常是较轻量的版本，用于像 Matplotlib 这样的软件包被其他软件包作为依赖项使用的情况。因此，它可能无法完全正常工作；因此，在安装 Matplotlib 或 NumPy 等软件包时，不应安装这个“base”版本。这样，你可以确保一切正常工作，不会出现意外。

![](img/3b0a354c7b79ca72ad906e36596b24ff_63_1.png)

图 2-10：在未安装软件包列表中，matplotlib 库有两个选择。

### 更新和删除软件包

随着时间的推移，已安装软件包的较新版本可能会可用。要检查这些版本，请选择“环境”选项卡右侧窗格顶部的“可更新”筛选器（图 2-11）。你看到的列表可能与所示列表不完全匹配。

| Name | Description | Version |
|---|---|---|
| ca-certificates | 用于与其他软件包配合使用的证书。 | 2020.12.5 |
| python | 通用编程语言 | 3.8.10 |
| python_abi | | 3.8 |
| setuptools | 下载、构建、安装、升级和卸载 Python 软件包 | 49.6.0 |
| tbb | 高级抽象线程库 | 2021.2.0 |

图 2-11：“环境”选项卡的右侧窗格，显示有可用更新的已安装软件包

在此示例中，Python 已过时，因此让我们将其更新到当前版本。如果你的版本已经是最新的，请尝试更新“可更新”列表中的另一个软件包。首先，单击 Python 旁边的复选框，然后从弹出菜单中选择“标记为更新”（图 2-12）。

| Name | Description | Version |
|---|---|---|
| ca-certificates | 用于与其他软件包配合使用的证书。 | 2020.12.5 |
| python | 通用编程语言 | 3.8.10 |
| python_abi | | 3.8 |
| setuptools | 下载、构建、安装、升级和卸载 Python 软件包 | 49.6.0 |
| tbb | 高级抽象线程库 | 2021.2.0 |

图 2-12：单击软件包复选框以打开更新和删除软件包的菜单。

单击右下角的“应用”按钮。这将打开“更新软件包”窗口，显示哪些软件包将被修改，哪些将被安装（图 2-13）。

| Name | Unlink | Link | Channel | Action |
|---|---|---|---|---|
| tzdata | - | 2021a | conda-forge | 已安装 |
| wincretstore | 0.2 | 0.2 | conda-forge | 已修改 |
| *wheel | 0.36.2 | 0.36.2 | conda-forge | 已修改 |
| *six | 1.16.0 | 1.16.0 | conda-forge | 已修改 |
| *setuptools | 49.6.0 | 49.6.0 | conda-forge | 已修改 |
| *pytz | 2021.1 | 2021.1 | conda-forge | 已修改 |

图 2-13：用于更新 Python 的“更新软件包”窗口

单击“应用”继续。几分钟后，Python 将从“可更新”列表中消失。将筛选器更改为“已安装”，你将看到 Python 版本已更改。base（根）环境中的 Python 版本未更改，因为你对活动 conda 环境（即 my_first_env）所做的所有更改仅针对该环境。

你不应无故更新软件包，因为其他软件包可能依赖于较旧版本。如果你以这种方式损坏了环境，也不用担心；你可以使用环境文件将其恢复，我们将在本章后面讨论。

如果要安装特定版本的软件包，请单击已安装软件包名称旁的复选框，并使用图 2-12 中的菜单。单击“标记为特定版本安装”，然后从弹出窗口中选择版本号。单击“应用”启动安装。如果可更新软件包列表很长且你不想单击每个复选框，可以使用命令行以提高效率。在“环境”选项卡上，单击活动环境名称旁的三角形箭头（参见图 2-3）。然后，选择“打开终端”并输入以下内容：

```
conda update --all
```

系统将显示要更新的软件包列表，并询问你是否继续。本章后面在介绍命令行界面时，我们将更详细地讨论此命令。我们还将讨论锁定或冻结软件包的方法，以防止其更新。

要从环境中删除软件包，请单击其复选框，选择“标记为删除”选项（参见图 2-12），然后单击“应用”。这将删除软件包及其依赖项。最后这一点很重要。如果你从 my_first_env 中删除 pandas，也会删除 NumPy！为防止这种情况，你需要在安装 pandas 之前明确安装 NumPy。

### 复制环境

“环境”窗格底部的“克隆”和“导入”按钮（图 2-14）分别允许你创建环境的精确副本和从规范文件创建新环境。要克隆环境，你首先必须通过单击其名称激活该环境。使用“导入”时，系统会提示你为新环境命名并指向规范文件。我们将在“复制和共享环境”部分（第 44 页）中更深入地介绍从文件创建新环境的方法。

![](img/3b0a354c7b79ca72ad906e36596b24ff_66_0.png)

图 2-14：“环境”选项卡中间窗格底部的按钮可帮助你管理 conda 环境。

### 备份环境

在较新版本的 Anaconda Navigator 中，你可能会在“导入”按钮旁边看到“备份”按钮。此按钮允许你将环境备份到云端并重新导入。你可以使用它来检查点你的工作、保留副本用于灾难恢复，或在机器之间迁移。你需要拥有 Anaconda Nucleus 账户。有关详细信息，请访问 https://www.anaconda.com/blog/keeping-your-conda-environments-safe-and-secure-with-your-anaconda-nucleus-account/。





### 删除环境

要删除 conda 环境，先单击要移除的环境名称，然后单击环境选项卡底部的 Remove 按钮（带有垃圾桶图标）（图 2-14）。随后会弹出一个窗口，显示环境的位置并请求确认。

在删除环境之前，最好先创建一个环境文件，以便在需要时可以恢复。我们将在后面的章节中介绍如何操作。

还要注意，环境是文件夹，当你移除环境时，存储在该文件夹中的任何数据都会被删除。你应该将数据保存在单独的文件夹中。

## 使用命令行界面处理 Conda 环境

你也可以在命令行界面（Command Line Interface，CLI，读作 Cli）中处理 conda 环境。高级用户可能更偏爱这种基于文本的界面所提供的控制，而非 Navigator 提供的点击式功能。

### 启动命令行界面

在 Windows 中，使用“开始”菜单启动 Anaconda Prompt；在 macOS 或 Linux 中，打开终端窗口。在 CLI 中，conda 命令是管理环境和安装各种包的主要界面。与 Navigator 一样，你可以使用它来执行以下操作：

- 查询和搜索 Anaconda 包索引以及当前的 Anaconda 安装
- 创建和管理 conda 环境
- 将包安装到现有的 conda 环境中并进行更新

与 Navigator 一样，你应该先创建一个新的 conda 环境或激活一个现有的环境。表 2-1 列出了一些用于处理环境的更有用的单行 conda 命令。这些命令让你能够复制和扩展 Navigator 中的功能。你需要将所有大写的单词替换为特定名称。例如，对于 ENVNAME，你应该替换为你环境的实际名称，如 my_first_env。你还可以将许多以两个短横线（--）开头的命令选项缩写为一个短横线加选项的首字母。换句话说，你可以使用 -n 代替 --name，使用 -e 代替 --envs。我们将在后面的章节中更详细地介绍这些命令。

### 表 2-1：用于处理环境的有用 conda 命令

| Command | Description |
|---|---|
| conda help | 显示 conda 位置参数的说明 |
| conda info | 验证安装、版本号和目录位置 |
| conda update --name base conda | 将 conda 更新到当前版本 |
| conda create --name ENVNAME python | 创建新环境并安装 Python |
| conda create --name ENVNAME python=3.x | 创建带有特定 Python 版本的新环境 |
| conda create --prefix path/ENVNAME | 在指定的磁盘位置创建新环境 |
| conda activate ENVNAME | 激活指定的环境 |
| conda activate path\to\environment_dir | 在指定的磁盘位置激活环境 |
| conda deactivate | 停用当前环境 |
| conda list | 列出活动环境中的所有包和版本 |
| conda list --name ENVNAME | 列出指定环境中的所有包和版本 |
| conda list --revisions | 列出活动环境的版本 |
| conda install -n ENVNAME --revision REVNUM | 将环境恢复到之前的版本 |
| conda remove --name ENVNAME --all | 删除已停用的环境 |
| conda create --clone ENVNAME --name NEWENV | 制作环境的精确副本 |
| conda env export --name ENVNAME > envname.yml | 将环境导出为可读的 YAML 文件 |
| conda env create --file ENVNAME.yml | 从 YAML 文件创建环境 |
| conda list --explicit > pkgs.txt | 导出带有特定操作系统精确版本的环境 |
| conda create --name NEWENV --file pkgs.txt | 基于精确包版本创建环境 |

要查看完整的命令列表，请参阅 https://docs.conda.io/projects/conda/en/4.6.0/_downloads/52a95608c496712674c0c689f0c00ca/conda-cheatsheet.pdf 上的“conda 速查表”。

**注意** 本章假设你已按照第 1 章中的说明安装了 Anaconda。这样做将确保 Anaconda 正确添加到你的 PATH 中，PATH 是指定计算机上可执行程序所在目录集合的环境变量。这对于在 macOS 和 Linux 的终端中使用 conda 命令非常重要。

### 创建新环境

让我们创建一个名为 `my_second_env` 的新 conda 环境，前提是我们已经使用 Navigator 创建了 `my_first_env`。在 Anaconda Prompt 窗口或终端中，输入以下内容：

```
conda create --name my_second_env python
```

这将使用当前版本的 Python 创建一个新环境。当询问是否要继续时，输入 y（并在本章余下部分继续此操作）。

> **注意** 你可以通过在命令末尾添加 `--yes` 或 `-y` 标志来禁用验证提示。如果你正在自动化流程，这很有帮助，但日常工作中应避免使用，以减少出错的机会。

如果你想安装特定版本的 Python，例如 3.9，可以使用以下命令（但现在不要运行）：

```
conda create --name my_second_env python=3.9
```

这个命令很微妙。因为在分配 Python 版本时我们使用了单个等号 (=)，结果是 Python 3.9 系列中的最新版本（例如 Python 3.9.4）。要获得确切的 Python 3.9，在分配版本号时必须使用双等号 (==)。

在创建环境时安装多个包时，在 Python 安装后列出它们（同样，现在不要这样做）：

```
conda create --name my_second_env python numpy pandas
```

要激活新环境，请输入以下内容：

```
conda activate my_second_env
```

接下来，让我们检查环境是否已创建并处于活动状态：

```
conda env list
```

这将生成图 2-15 所示的列表。星号 (*) 标记活动环境。你还可以看到 `my_first_env`，即我们在上一节中使用 Navigator 创建的环境，以及我之前创建的一些环境，其中一些我们将在本书后面使用。

为了让你始终知道哪个环境处于活动状态，命令提示符现在包含环境名称（图 2-15 的第一行）。

要查看环境中当前安装的包列表，请输入 `conda list`。这将返回包名称、版本、构建和频道信息。要查看非活动环境（例如 `my_first_env`）的内容，请使用 `conda list -n my_first_env`。请记住，`-n` 只是 `--name` 的缩写。

![](img/3b0a354c7b79ca72ad906e36596b24ff_70_0.png)

图 2-15：Anaconda Prompt 窗口中 conda env list 命令的输出

### 指定环境的位置

你创建的 conda 环境默认存储在 Anaconda 安装目录下的 `envs` 文件夹中。例如，在我的 Windows 机器上，我们刚刚创建的环境存储在 `C:\Users\hanna\anaconda3\envs\my_second_env`。（我的妻子 Hannah 设置了这台电脑；因此，她被列为用户。）

但是，也可以将环境存储在其他位置。这样你可以将 conda 环境放在项目文件夹中，并始终将其命名为类似 `conda_env` 的名称（图 2-16）。

![](img/3b0a354c7b79ca72ad906e36596b24ff_70_1.png)

图 2-16：在默认位置之外存储 conda 环境的示例目录树

要在默认 `envs` 文件夹之外创建 conda 环境，请将 `--name (-n)` 标志替换为 `--prefix (-p)`：

```
conda create -p D:\Documents_on_D\anywhere_you_want\a_project\conda_env
```

要激活环境，请运行以下内容：

```
conda activate D:\Documents_on_D\anywhere_you_want\a_project\conda_env
```

将 conda 环境放在项目目录中有几个好处。首先，你可以立即确定项目是否使用隔离环境。其次，它使你的项目自包含，因为



与将环境、数据以及诸如 Jupyter notebooks 之类的内容存储在不同、不相关的位置相比。第三，您可以为所有环境使用相同的名称，例如 `conda_env`，使任何人都能一眼认出它们。

与默认位置中的环境一样，使用 `conda env list` 和 `conda info -e` 命令时，您的新环境会显示出来，尽管它没有官方名称，例如 `my_first_env` 或 `base`（参见图 2-17 中的 *）。

![](img/3b0a354c7b79ca72ad906e36596b24ff_71_0.png)

图 2-17. `conda info -e` 命令的输出，显示 D:\ 驱动器上的活动环境。

毫不奇怪，在创建 conda 环境时指定非默认位置的安装路径会有一些缺点。例如，conda 将无法使用 --name 标志找到您的环境。例如，要列出位于默认位置的 `my_first_env` 的内容，您可以简单地输入以下内容：

```
conda list -n my_first_env
```

对于其他位置的环境，您必须使用 --prefix 标志加上完整路径：

```
conda list -p D:\Documents_on_D\anywhere_you_want\a_project\conda_env
```

另一个问题是，您的命令提示符现在以前缀形式显示活动环境的绝对路径，而不是环境名称。这可能会导致一些冗长且难以处理的提示符，如图 2-17 的第一行所示。

您可以通过修改 `.condarc` 文件中的 `env_prompt` 设置，强制 conda 始终在提示符中使用环境名称。这是 `conda` 配置文件，一个可选的运行时配置文件，允许高级用户配置 conda 的各个方面，例如搜索包的通道。您可以在 https://conda.io/projects/conda/en/latest/user-guide/configuration/index.html 的文档中阅读相关内容。

如果您想修改（或创建）`.condarc` 文件以缩短 shell 提示符中的长前缀，请使用此命令：

```
conda config --set env_prompt '({name})'
```

现在，无论环境存储在何处，提示符中都只会显示环境名称。如果您使用通用的 `conda_env` 监视器，这将不太有启发性，并且您有可能混淆并在错误的环境中工作。出于这个原因，您可能希望坚持使用长前缀格式，或将每个环境名称与项目名称相结合，例如 `conda_env_penguins` 或 `conda_env_covid`。

### 管理包

创建环境后，您可以使用 conda 检查所有可用包，查找特定包并安装它，以及更新和删除包。如“启动 Navigator”部分所述，您应该同时安装项目所需的所有包，以确保没有依赖冲突。

表 2-2 列出了一些用于处理包的有用 conda 命令。该表主要显示在活动环境中工作的命令，因为这被视为最佳实践。您需要将所有大写的单词替换为特定名称。

表 2-2: 用于处理包的有用 conda 命令

| 命令 | 描述 |
|---|---|
| conda search PKGNAME | 在当前配置的通道中搜索包 |
| conda search PKGNAME=3.9 | 在配置的通道中搜索特定版本 |
| conda search PKGNAME --info | 获取包的详细信息，包括其依赖项 |
| conda install PKGNAME | 在活动环境中安装包的当前版本 |
| conda install PKGNAME=3.4.2 | 在活动环境中安装特定包版本 |
| conda install PKG1 PKG2 PKG3 | 在活动环境中安装多个包 |
| conda install -c CHANNELNAME PKGNAME=3.4.2 | 在活动环境中从指定通道安装特定版本 |
| conda uninstall PKGNAME | 从活动环境中删除包 |
| conda update PKGNAME | 更新活动环境中的特定包 |
| conda update --all | 更新活动环境中所有可更新的包 |
| conda list | 列出活动环境中的所有包 |
| conda list anaconda | 显示已安装 Anaconda 发行版的版本号 |
| conda clean --all | 删除未使用的缓存文件，包括未使用的包 |
| conda config --show | 检查 conda 配置文件 |
| PKGNAME --version | 显示已安装包的版本号 |

要查看完整的命令列表，请参阅 https://docs.conda.io/projects/conda/en/4.6.0/_downloads/52a95608c49671267e40c689f0b0c0ca/conda-cheatsheet.pdf 上的“conda 作弊表”。

### 安装包

使用 conda 安装包的推荐方式是在活动环境中进行。或者，您可以通过使用 --name 或 --prefix 标志并指定目录路径，从环境外部安装包。这种方法不推荐。这不仅更麻烦，而且您有可能在错误的环境中安装包。

为了演示如何使用 conda 查找和安装包，让我们向 my_second_env 添加两个包：Matplotlib（用于绘图）和 pillow（用于处理图像）。首先，激活环境：

```
conda activate my_second_env
```

安装时最好指定每个包的版本。这将帮助您明确捕获环境中的内容，以防将来您想要重建或共享项目。因为我们不需要使用旧版本的 Matplotlib 或 pillow，让我们搜索包以查看其当前版本号：

```
conda search matplotlib
```

这将返回 Matplotlib 所有可用版本的长列表，为简洁起见，在以下示例中显示了截断的内容。最右侧的列代表通道信息。当然，版本号会随时间变化，因此您会看到不同的列表：

```
--snip--
matplotlib    3.3.4    py39haa95532_0    pkgs/main
matplotlib    3.3.4    py39hcf5f309_0    conda-forge
matplotlib    3.4.1    py37hc2a4f8a_0    conda-forge
matplotlib    3.4.1    py38h02a4f8e_0    conda-forge
matplotlib    3.4.1    py39hc2a4f8e_0    conda-forge
matplotlib    3.4.1    py39hcf5f309_0    conda-forge
matplotlib    3.4.2    py37h397b89a_0    conda-forge
matplotlib    3.4.2    py38h2aa4fe0_0    conda-forge
matplotlib    3.4.2    py39hcbcf530_0    conda-forge
```

pkgs/main 通道是 conda 默认通道中的最高优先级通道，默认设置为 Anaconda 仓库。在此示例中，请注意默认通道中有 Matplotlib 3.3.4，而 conda-forge 通道中有 Matplotlib 3.4.2。

conda-forge 上的包可能比默认通道上的包更新，您可以在 conda-forge 上找到默认通道中没有的包。但是，使用默认通道，您可以确定可用包已经过兼容性检查，因此它是“最安全”的替代方案。

如果您不指定通道，Anaconda 将自动使用 .condarc 文件中通道配置列表顶部的通道。要查看您的通道列表，请输入：

```
conda config --show channels
```

这将生成以下输出：

```
channels:
  - conda-forge
  - defaults
```

如本示例中配置的那样，Anaconda 将首先在 conda-forge 通道中查找包。

如果您要查找的包位于最高优先级通道中，它将被安装，即使列表中的下一个通道中有更更新的版本。在这种情况下，如果您不指定版本或通道就安装 Matplotlib，您将获得可用的最新版本，因为 conda-forge 具有最高优先级。

当我为 pillow 包重复上述练习时，我看到两个通道使用相同的版本（8.2.0），因此通道无关紧要。现在，让我们在 my_second_env 中一起安装这两个包，指定最新版本（使用此处显示的版本号或将其更新为您当前的版本）：

```
conda install matplotlib=3.4.2 pillow=8.2.0
```

现在让我们验证安装：

```
conda list
```

您应该看到包的正确版本以及 conda-forge 源通道。但是，默认通道将在“通道”列中显示为空白。

如果您希望 conda 在任何列出的通道中安装包的最新版本，可以使用此命令关闭通道优先级顺序：

```
conda config --set channel_priority: false
```

您可以使用 --channel 标志和通道名称强制 conda 使用特定通道，如下所示（针对默认通道）：

```
conda install -c defaults matplotlib=3.3.4
```

要获取该通道上可用的最新版本，可以省略版本号，但不建议这样做。




要更改配置文件中频道列表的成员和顺序，可以使用 --remove、--append 和 --prepend 等标志。通常，你希望 defaults 频道在最上方，因此我们先将其移除，然后再添加回来，将其移上去：

```
conda config --remove channels defaults
conda config --prepend channels defaults
```

**注意** 你可以通过在 https://anaconda.org/ 注册并上传自己的 conda 包来添加自己的频道。

如果无法通过 Anaconda 找到所需的包，可以尝试 Python 软件包索引 (https://pypi.org/)。有关此资源的更多信息，请参见第 24 页的“Conda 和 PIP”侧边栏。使用 pip 安装包，然后使用 conda list 命令时，该包的频道标识将为 "pypi"。

最后，如果你希望在创建的每个环境中都安装某个基础包或一组包，可以编辑配置文件以自动添加它们。例如，要始终默认安装最高版本的 Python，请运行以下命令：

```
conda config --add create_default_packages python
```

现在，每次创建新的 conda 环境时，默认都会包含 Python。如果你从事大量数据科学工作，可能还想添加 NumPy、pandas 和绘图库。可以通过输入以下命令查看默认包列表：

```
conda config --show
```

要从默认包列表中移除包，请使用 --remove 标志代替 --add。也可以在命令提示符下使用 --no-default-packages 标志来覆盖此选项。
要了解编辑配置文件的更多选项，请输入 conda config --help。有关安装包和管理频道的更多信息，请访问 https://docs.conda.io/，并分别搜索 "installing with conda" 和 "managing channels"。

### 更新和移除包

随着时间的推移，已安装包的较新版本可能会变得可用。以下命令可帮助你保持环境处于最新状态。
首先，请通过运行以下命令（从任何位置）确保 conda 是最新版本：

```
conda update -n base conda
```

要检查活动环境中特定包（例如 pip）是否有可用更新，请输入：

```
conda update pip
```

如果有可用更新，将显示新包信息，例如其版本、构建、内存要求和频道，并提示你接受或拒绝更新。

要将活动环境中的所有包更新到当前版本，请输入：

```
conda update --all
```

要更新非活动环境，请输入以下命令，其中 ENV_NAME 是环境的名称。

```
conda update -n ENV_NAME --all
```

尽管 update 命令会尽可能使所有内容更新，但可能无法将所有包升级到最新版本。如果环境中存在冲突约束，Anaconda 在更新时可能会使用某些包的旧版本以满足依赖约束。

能力越大，责任越大。更新 Anaconda 包本身时要小心，因为此元包的升级发布频率低于其他包。因此，使用 update 时可能会在不知不觉中降级包。此外，切勿尝试在 base（根）环境中管理确切的一组包。后者是特定 conda 环境的工作。

有关这些主题的更多信息，请参见 https://www.anaconda.com/blog/keeping-anaconda-date/、https://docs.anaconda.com/anaconda/install/update-version/ 和 https://www.anaconda.com/blog/whats-in-a-name-clarifying-the-anaconda-metapackage/。

> **注意** 可以通过创建异常列表并将其保存为环境 conda-meta 目录中名为 pinned.txt 的文件，来防止某些包更新。可在 https://docs.conda.io/ 上了解有关“防止包更新（固定版本）”的更多信息。

要从活动环境中移除包（例如 Matplotlib），请输入：

```
conda remove matplotlib
```

要同时移除多个包，请依次列出它们。现在就为 my_second_env 这样做：

```
conda remove matplotlib pillow
```

要从非活动环境中移除同一包，请使用 --name (-n) 标志提供环境名称：

```
conda remove -n ENV_NAME matplotlib
```

请记住，不鼓励以这种方式处理非活动环境，因为出错的几率会增加。无论你使用 Navigator 还是 conda，都非常容易忘记自己正在处于哪个环境中，从而引发各种混乱。要验证更新和移除包的结果，请在活动环境中使用 conda list 命令。

## 复制和共享环境

可以通过克隆环境或使用列出其内容的特殊文件来精确复制环境，这样可以轻松与他人共享环境、归档环境或恢复已删除的版本。

### 克隆环境

复制环境的最简单方法是使用 --clone 标志。例如，要创建名为 my_third_env 的 my_second_env 的精确副本，请使用以下命令：

```
conda create --name my_third_env --clone my_second_env
```

要验证结果，请输入：

```
conda env list
```

### 使用环境文件

还可以通过记录环境内容来复制环境。环境文件是一个文本文件，列出环境中安装的所有包和版本，包括使用 pip 安装的包。这既有助于恢复环境，也有助于与他人共享环境。

环境文件采用 YAML (yml) 编写，这是一种用于数据存储的人类可读的数据序列化格式。YAML 原本意为“Yet Another Markup Language”，但现在代表“YAML Ain’t Markup Language”，以强调它不仅仅是文档标记工具。

要生成环境文件，必须先激活环境，然后导出它。以下是为 my_second_env 创建文件的方法：

```
conda activate my_second_env
conda env export > environment.yml
```

可以将文件命名为任何有效的文件名，例如 my_second_env.yml，但要小心，因为同名的现有文件会被覆盖。

默认情况下，此文件写入用户目录。在我的 Windows 设置中，这是 C:\Users\hanna。以下是文件内容（特定版本和日期已替换为 x，因为这些值是时间相关的，你的输出可能不同）：

```
name: my_second_env
channels:
- conda-forge
- defaults
dependencies:
- ca-certificates=202x.xx.x=hb545459_0
- certifi=202x.xx.x=py37hcbf5309_1
- openssl=1.1.1k=hffbef70_0
- pip=21.1.x=pyh8b4d1ab_0
- python=3.x.x=h7840368_0_cpython
- python_abi=3.x=x_cp39
- setuptools=49.x.x=py39hcbf5309_3
- sqlite=3.x.x=hffbef70_0
- tzdata=202x.a=h7cab1c0_0
- vc=14.x=hb210afc_4_28
- vs2015_runtime=14.28.29325=h5e9d092_4
- wheel=0.xx=pyhd3eb1b0_0
- winstorecompat=py39hcbf5309_1006
prefix: C:\Users\hanna\anaconda3\envs\my_second_env
```

现在可以将此文件电子邮件发送给同事，他们可以完美复制你的环境。如果他们使用不同的操作系统，可以使用 --from-history 标志生成可跨平台工作的文件：

```
conda env export --from-history > environment.yml
```

新环境文件的内容如下：

```
name: my_second_env
channels:
- conda-forge
- defaults
dependencies:
- python
prefix: C:\Users\hanna\anaconda3\envs\my_second_env
```

在这种情况下，环境文件仅包含你明确请求的包（例如 Python），而不包含其依赖项。解析依赖项可能会引入跨平台可能不兼容的包，因此未将其包含在内。

还记得我说过，安装包时最好指定版本号，即使你想要最新版本也是如此？好吧，请看上一个环境文件列表中的 -python：没有版本号。使用 history 标志时，环境文件包含你确切请求的内容。不指定版本，就是告诉 conda 安装当前版本的 Python。如果有人在


release of a new version of Python, not only will they not reproduce your environment (assuming you haven't updated it), but they also won't know they haven't reproduced it!

After you've an environment.yml file, you can use it to re-create an environment. For example, a coworker could duplicate my_second_env by entering this command:

```
conda env create -n my_second_env -f \directory\path\to\environment.yml
```

You can also add packages in the file to another environment, by providing the environment name, represented here by ENV_NAME:

```
conda env update -n ENV_NAME -f \directory\path\to\environment.yml
```

For more on environment files, including how to manually produce them, visit https://conda.io/projects/conda/en/latest/user-guide/tasks/manage-environments.html#sharing-an-environment/.

### Using a Specifications File

If your environment does not include packages installed using pip, you can also use a specifications file to reproduce a conda environment on the same operating system. To create a specification file, activate an environment, such as my_second_env, and enter the following command:

```
conda list --explicit > exp_spec_list.txt
```

This produces the following output, truncated for brevity:

```
#### This file may be used to create an environment using:
#### $ conda create --name <env> --file <this file>
#### platform: win-64
@EXPLICIT
https://conda.anaconda.org/conda-forge/win-64/ca-certificates-202x.x.x-h5b45459_0.tar.bz2
https://conda.anaconda.org/conda-forge/noarch/zdatata-202xx-he7c42b1_0.tar.bz2
--snip--
```

To re-create my_second_env using this text file, run the following:

```
conda create -n my_second_env -f \directory\path\to\exp_spec_list.txt
```

Note that the --explicit flag ensures that the targeted platform is annotated in the file. In this case, # platform: win-64 in the third line.

### Restoring Environments

Because conda keeps a history of all the changes made to an environment, you can always roll back to a previous version. To see the list of available versions, first activate the environment and then enter the following:

```
conda list --revisions
```

In the list of revisions, a plus sign (+) before a package name means that it was added, a minus sign (-) means that it was uninstalled, and no symbol before the name means that it was updated.

To restore the environment to a previous version, such as rev 3, use this command:

```
conda install --revision 3
```

Alternatively, enter the following:

```
conda install --rev 3
```

If you restore to an older revision, this revision will get its own number, so you can still restore back to an earlier one. For example, if the revisions list shows eight revisions, and you restore to revision 6, when you regenerate the revisions list, you'll see nine revisions. Revision 9 will be identical to revision 6.

### Removing Environments

To delete a conda environment, you first must deactivate it by running the following:

```
conda deactivate
```

Then, to remove the deactivated environment, run this command, substituting the name of the environment for ENVNAME:

```
conda remove -n ENVNAME --all
```

Alternatively, you can run the following:

```
conda env remove -n ENVNAME --all
```

To verify the removal, run:

```
conda env list
```

You can also use the info command to verify this:

```
conda info -e
```

The removed environment should be absent from the environments list. Remember, for environments outside of Anaconda's envs folder, you'll need to include the directory path:

```
conda remove -p PATH/ENVNAME --all
```

### Cleaning the Package Cache

Over time, as you create and remove environments and install and uninstall packages, your `anaconda3` folder will consume more and more disk space. You can recover some of this space by cleaning the package cache. As discussed in “Understanding Conda Environments” on page 22, this is the folder that holds all your installed packages.

To clean the package cache, run the `conda clean` command from any environment. To get a preview of the files it flags for removal, you can make a dry run:

```
conda clean --all --dry-run
```

To commit, use:

```
conda clean --all
```

This will remove the index cache, unused cache packages (packages that are no longer linked to any environment), tarballs (files that combine and compress multiple files), and lock files from under the `pkgs` directory. Windows users will want to reboot after running this command.

For more options when running `conda clean`, see `https://docs.conda.io/projects/conda/en/latest/commands/clean.html`.

### Summary

Every Python project should have its own conda environment to keep your work organized, isolated, up to date, reproducible, and shareable. Although Anaconda Navigator provides easy point-and-click manipulation of environments, you’ll want to learn some command line interface commands for complete control.

# 3 SIMPLE SCRIPTING IN THE JUPYTER QT CONSOLE

![](img/3b0a354c7b79ca72ad906e36596b24ff_82_0.png)

The Jupyter Qt console is a lightweight application that blends the simplicity of a terminal with features possible only in a GUI, such as viewing inline figures. It's designed for quickly testing ideas, exploring datasets, and working through tutorials rather than extended interactive use.

When I say that the Qt console is “lightweight,” I mean like that it has a small memory footprint and doesn’t burden your CPU. Likewise, it doesn’t overwhelm users with a bewildering number of controls and options. The interface is clean and sparse (Figure 3-1), much like the interactive shell that ships with Python, but with many improvements. These include line numbers, the ability to open multiple tabs, the support of rich media output (such as images, video, audio, and interactive elements), command history retrieval across sessions, proper multiline editing with syntax highlighting, session export, and more.

![](img/3b0a354c7b79ca72ad906e36596b24ff_83_0.png)

Figure 3-1: The Jupyter Qt console with two tabs (kernel 0 and kernel 1) and an inline figure

The sections that follow provide a broad introduction to the Qt console. For a more in-depth study, you can find the official documentation at https://qtconsole.readthedocs.io/.

### Installing seaborn

If you want to reproduce the plots shown in this chapter, you'll need to install the seaborn data visualization library. Use the my_first_env conda environment created in the last chapter.

Open Anaconda Prompt (in Windows) or a terminal (in macOS and Linux) and then enter the following:

```
conda activate my_first_env
conda install seaborn
```

You'll also need knowledge of multiline editing, which you can find in the “Multiline Editing” section later in this chapter.

### Installing and Launching the Jupyter Qt Console Using Navigator

There are two ways to install the Jupyter Qt console using Anaconda Navigator. If you have trouble with the first method, proceed to the second. The easiest way is to use the Qt Console tile on the Home tab. First activate the environment by selecting its name in the Applications on pull-down menu near the top of the Home tab (Figure 3-2). In this example, we’re using my_first_env, created in the last chapter. Next, click the Install button on the Qt Console app tile. You might need to scroll down the Home tab to find the tile.

![](img/3b0a354c7b79ca72ad906e36596b24ff_84_0.png)

Figure 3-2: The Anaconda Navigator Home tab showing the active environment (my_first_env) and the Qt Console tile

> > **NOTE**
> > Ignore the package named jupyter console. This version of the console is purely terminal based and doesn't involve Qt for graphics.

After a few moments, the Install button should change to a Launch button. Click this to launch the console. Note that, even though the tile on the Home tab has an IPython (IPy) icon, the console window name is Qt Console.

If for some reason you don’t see the installation tile on the Home tab, click the Environments tab, switch the view to Not installed, search for qtconsole in the Search Packages box, and then click the button beside qtconsole in the list (Figure 3-3).

![](img/3b0a354c7b79ca72ad906e36596b24ff_85_0.png)

Figure 3-3: Installing the Jupyter Qt console through the Environments tab

Next, click the Apply button at the bottom of the screen and then click Apply in the pop-up window that opens. You should now see the Qt Console tile on your Home tab (Figure 3-2). If not, try clicking the Refresh button in the upper-right corner of the Home tab.

By installing Qt console in each environment, you’ll be able to import and use other packages in that environment.

### Installing and Launching the Jupyter Qt Console Using the CLI

To install the Jupyter Qt console in a new environment using the CLI rather than Anaconda Navigator, first open Anaconda Prompt (in Windows) or a terminal (in macOS and Linux) and activate the conda environment. Let’s do this for my_first_env, created in the last chapter:

```
conda activate my_first_env
```

Next, use conda to install the console:

```
conda install qtconsole
```

Notice PyQt in the list of packages to be installed. This library enables the use of graphics in the same window as code and explains the “Qt” in Jupyter Qt console. Enter Y when prompted to complete the installation.





要启动程序，请输入：

```
jupyter qtconsole
```

如果控制台未自动出现，请检查任务栏。稍后，如果要更新应用，请输入以下内容：

```
conda update qtconsole
```

> **注意** 如果同时打开了 Navigator 和 Anaconda Prompt（或终端），并在两者之间切换，那么在使用 `conda` 安装或删除软件包后，需要单击 Navigator 主页上的刷新按钮。这将更新 Navigator 应用磁贴上的安装和启动按钮，使其处于正确状态。

## Qt 控制台控件

Qt 控制台是 *交互式* 的，这意味着它的行为类似于电子计算器。您输入的任何指令都会立即运行。事实上，您可以将控制台用作计算器：

```
In [1]: 5 * 2 + (10 / 2)
Out[1]: 15.0
```

注意控制台如何标记输入与输出，并包含行号。虽然在黑白书籍中看不到，但 Qt 控制台还使用不同颜色来区分关键字、注释、错误消息等。这种被称为 *语法高亮* 的颜色编码有助于您直观地对代码进行分类。

您还可以选择浅色或深色背景。事实上，现在正是尝试一些屏幕配置选项、看看您最喜欢哪个的好时机。

## 选择语法样式

在 Jupyter Qt 控制台窗口顶部，单击 **View ▶ Syntax Style**。您将看到大约 36 种样式类型的列表，包括流行的 `emacs`、`vim` 和 `vs` 样式。选择一种，然后输入您在图 3-4 中看到的代码，这将让您查看主题的一些颜色选择。除非另有说明，本书使用默认语法样式。

要比较样式，请使用 **File ▶ New Tab with New kernel** 打开新标签页。然后使用 **Window ▶ Rename Current Tab** 为当前显示的样式命名标签页（例如图 3-4 中的“Monokai”）。您可以将代码从一个标签页复制到下一个标签页，以查看高亮变化。

![](img/3b0a354c7b79ca72ad906e36596b24ff_87_0.png)

## 图 3-4：Monokai 语法样式

如果从命令行启动 Jupyter Qt 控制台，可以同时指定样式。例如，要选择 Monokai，请输入以下内容：

```
jupyter qtconsole --style monokai
```

当然，无需指定默认样式。甚至可以配置控制台并设置您自己的样式（请参阅 https://qtconsole.readthedocs.io//downloads/en/stable/pdf/ 中的“颜色和高亮”和“字体”）。

## 使用键盘快捷键

Jupyter Qt 控制台支持键盘快捷键（或称键绑定），包括用于复制和粘贴的熟悉的 CTRL-C 和 CTRL-V（分别对应表 3-1）。您可以单击 Help > Show QtConsole help 启动键绑定列表。要退出帮助，请使用 ESC 键。

## 表 3-1：Jupyter Qt 控制台中可用的一些常见键绑定

| 键盘 | 描述 |
|---|---|
| CTRL-C | 将高亮文本复制到剪贴板，不带提示符 |
| CTRL-SHIFT-C | 将高亮文本复制到剪贴板，带提示符 |
| CTRL-V | 从剪贴板粘贴文本 |
| CTRL-Z | 撤销 |
| CTRL-SHIFT-Z | 重做 |
| CTRL-S | 保存为 HTML/XHTML |
| CTRL-L | 清除终端 |
| CTRL-A | 移至行首 |
| CTRL-E | 移至行尾 |
| CTRL-U | 从光标删除到行首 |
| CTRL-K | 从光标删除到行尾 |
| CTRL-P | 上一行（类似于向上箭头） |
| CTRL-N | 下一行（类似于向下箭头） |
| CTRL-F | 向前（类似于向右箭头） |
| CTRL-B | 向后（类似于向左箭头） |
| CTRL-D | 删除下一个字符，如果输入为空则退出 |
| ALT-D | 删除下一个单词 |
| ALT-BACKSPACE | 删除上一个单词 |
| CTRL. | 强制内核重新启动 |
| CTRL-+ | 增大字体大小 |
| CTRL-hyphen | 减小字体大小 |
| CTRL-T | 打开带新内核的新标签页 |
| CTRL-SHIFT-P | 打印 |
| F11 | 切换全屏模式 |
| CTRL-R | 重命名当前标签页 |
| ALT-R | 重命名窗口 |

更有用的快捷键之一是向上和向下箭头键。这些键可让您循环浏览已输入的行，以便再次使用。

## 使用标签页和内核

Jupyter Qt 控制台支持多个标签页，您可以从 File 菜单打开它们。您必须选择一个内核选项，它是执行代码的活动“计算引擎”。有三种选择：

- **新建标签页并新建内核** 打开带有新 IPython 内核的新标签页。
- **新建标签页并使用相同内核** 创建特定标签页上加载的父内核的子内核。在父标签页上初始化的对象在两个标签页中均可访问。
- **新建标签页并使用现有内核** 打开新标签页，并允许您从 IPython 以外的内核中进行选择。

## 打印和保存

如果您是那些喜欢将程序打印到纸上并用红笔修改的“老派”人士，您会喜欢 File ▶ Print 命令，它会生成控制台中显示的代码的副本。

您可以使用 File ▶ Save to HTML/XHTML 将 Qt 控制台会话保存为 HTML 或 XHTML 文件。如果有任何内联图形或图像，您可以选择将它们写入外部 PNG 文件。PNG 图像可以保存在外部文件夹中，也可以内联以创建更大但更便携的文件。在 Windows 中，名为 ipython_files 的外部文件夹存储在 HTML 文件位置下方。

使用 XHTML 选项时，您的图形将作为 SVG 文件内联。要将内联图形的格式从默认的 PNG 格式切换为 SVG，请参阅 https://qtconsole.readthedocs.io/ 中的“保存和打印”。

尽管 Qt 控制台旨在用于交互式工作，但可以将保存的 HTML/XHTML 文件或外部文本编辑器中的代码复制到控制台中再次运行。不过，您需要删除任何输出行，并且会丢失行号格式（请比较图 3-5 和图 3-1）。

![](img/3b0a354c7b79ca72ad906e36596b24ff_89_0.png)

图 3-5：从 HTML 文件复制并在新的 Qt 控制台会话中再次运行的代码

您还可以使用 %load 魔法命令获取任何脚本（例如文本文件或现有 Python 文件），并将其内容粘贴为 Qt 控制台中的下一个输入。然后，您可以编辑它或原样执行它。

**注意**

魔法命令是添加到普通 Python 代码之上的一种特殊 IPython 增强功能，用于简化加载文件等常见任务。Qt 控制台中使用的行魔法命令以百分号（%）为前缀。

要了解 %load 命令的工作原理，请打开平台的文本编辑器并输入以下内容：

```
print()
print("This is just a test.")
```

print() 函数是 Python 内置例程（小程序），用于将输出打印到屏幕。我们将在第 11 章中更详细地介绍函数。

将此内容保存为 test.py 或 test.txt。在 Qt 控制台中，输入 %load 加上文件路径，如图 3-6 中的示例所示。按 ENTER 加载文件，再按一次执行代码。

![](img/3b0a354c7b79ca72ad906e36596b24ff_90_0.png)

图 3-6：使用 %load 魔法命令从文本文件加载并执行代码

%load 命令还可以从其他来源（例如 URL）加载代码。

表 3-2 列出了一些常用魔法命令的子集。您可以在 https://ipython.readthedocs.io/en/stable/interactive/magics.html 上阅读更多相关内容。

从本示例可以看出，编写 Python 程序不需要花哨的工具；一个简单的记事本应用程序就足够了。但您可以做得更好。专门用于编程的文本编辑器，例如 Emacs、Vim、IDLE、Notepad++、Sublime Text 等，都具有内置功能，可帮助您更高效地编写代码。我们将在下一章中介绍 Spyder 的文本编辑器。

## 表 3-2：常见行魔法命令

| 命令 | 描述 |
| :--- | :--- |
| %cd | 更改当前工作目录 |
| %cls（或 %clear） | 清除屏幕 |
| %conda | 在当前内核中运行 conda 包管理器 |
| %load | 将代码加载到当前前端 |
| %lsmagic | 列出当前可用的魔法函数（按 ESC 退出） |
| %matplotlib qt | 在交互式 Qt 窗口中显示 Matplotlib 图表，而非内联显示 |
| %pprint | 开启/关闭美化打印 |
| %precision | 为美化打印设置浮点精度 |
| %pwd | 返回当前工作目录路径 |
| %quickref | 显示魔法函数参考资料（按 ESC 退出） |
| %reset | 从会话内存中删除所有变量 |
| %timeit | 对 Python 语句或表达式的执行进行计时 |
| %*MAGIC*? | 在魔法命令后添加“?”会显示其文档字符串 |

## 多行编辑

多行编辑是一个有用的功能，终端中不可用，但 Qt 控制台支持它。它允许您使用 CTRL-ENTER 代替 ENTER 输入多行而不执行它们。

> **注意** 本书使用 Windows 约定。macOS 用户在使用键盘快捷键时，应将 COMMAND 键替换为 CONTROL，将 OPTION 键替换为 ALT。

如果您仔细查看图 3-1 中的代码，会发现第 4 行看起来很奇怪。第二行没有编号；相反，它前面有三个点：

```
In [4]: chart = sns.FacetGrid(tips, row='day', ...
    ...: chart.map(sns.kdeplot, 'tip');
```

因为我在输入第 4 行后按下了 CTRL-ENTER，所以该行未执行。结果，我在绘制图表之前能够完全定义它。如果我独立输入并执行这些行中的每一行，我会得到图 3-7 中显示的不可接受的结果。





![](img/3b0a354c7b79ca72ad906e36596b24ff_92_0.png)

图 3-7：逐行单独执行会导致图表在没有数据的情况下绘制

此外，在多行块中的任何位置，都可以使用 SHIFT+ENTER 强制执行（无需滚动到底部）。多行编辑是一项便捷功能，可将 Jupyter Qt 控制台与更基础的解释器区分开来。它非常适合短代码片段，但随着程序变长，你会想要真正文本编辑器的效率和持久性。

## 摘要

Jupyter Qt 控制台是一款轻量级应用程序，用于编写代码片段、快速探索数据集和测试想法，以及学习编程教程。对于编写大型持久性程序，你会想要使用其他编码工具，例如 Jupyter Notebook、JupyterLab 或 Spyder。

# 4

# 使用 Spyder 进行严肃脚本编程

![](img/3b0a354c7b79ca72ad906e36596b24ff_94_0.png)

科学 Python 开发集成环境（Spyder）是由科学家为科学家设计的开源交互式开发环境。它将众多专业工具（如文本编辑器、调试器、分析器、代码检查器和控制台）集成到一个全面的软件开发工具中。

Spyder 专为高强度工作构建，因此相比前一章介绍的 Jupyter Qt 控制台，它具有更大的系统占用空间和更复杂的界面（图 4-1）。但这并不意味着你不能使用 Spyder 处理小型任务。它既包含用于执行临时代码的控制台，也包含用于编写任何大小的持久性、易于编辑脚本的文本编辑器。我们在本书第二部分中使用 Spyder，该部分提供 Python 编程入门，以防你需要学习 Python 或复习某些概念。

![](img/3b0a354c7b79ca72ad906e36596b24ff_95_0.png)

图 4-1：科学 Python 开发集成环境（Spyder）

一般来说，如果你计划编写复杂程序或开发应用程序，你会想要使用 Spyder 或类似的 IDE。

### 使用 Anaconda Navigator 安装和启动 Spyder

Spyder 预安装在你的基础环境中。要使用 Anaconda Navigator 在不同环境中安装它，首先通过在主页选项卡顶部附近的“应用程序”下拉菜单中选择环境名称来激活该环境（图 4-2）。在本示例中，我们使用的是在第 2 章中创建的 my_first_env。接下来，单击 Spyder 应用磁贴上的“安装”按钮进行安装。你可能需要向下滚动主页选项卡以找到该磁贴。

几分钟后，“安装”按钮应变为“启动”按钮。单击它以启动 Spyder。请记住，如果你想安装特定版本的 Spyder，请单击磁贴右上角的齿轮图标以查看可用版本号列表。

有关安装 Spyder 的更多信息，请参阅 [安装指南](https://docs.spyder-ide.org/current/installation.html)。

![](img/3b0a354c7b79ca72ad906e36596b24ff_96_0.png)

图 4-2：Anaconda Navigator 主页选项卡显示活动环境（my_first_env）和 Spyder 磁贴

### 使用 CLI 安装和启动 Spyder

Spyder 预安装在你的基础环境中。要使用 conda 在新环境中安装它，首先打开 Anaconda Prompt（Windows 中）或终端（macOS 和 Linux 中）并激活 conda 环境。通过输入以下内容为 my_first_env 执行此操作：

```
conda activate my_first_env
```

接下来，使用 conda 安装 spyder：

```
conda install spyder
```

要安装特定版本（例如 5.0.3），请输入：

```
conda install spyder=5.0.3
```

要从命令行启动 Spyder，请输入：

```
spyder
```

有关安装 Spyder 的更多信息，请参阅 [安装指南](https://docs.spyder-ide.org/current/installation.html)。

### 从“开始”菜单启动 Spyder

在大多数平台上，官方文档建议从 Anaconda Navigator 启动 Spyder。然而，在 Windows 中，推荐的方法是从“开始”菜单启动 Spyder（图 4-3）。

![](img/3b0a354c7b79ca72ad906e36596b24ff_97_0.png)

图 4-3：Anaconda3 文件夹下 Windows“开始”菜单中的 Spyder 安装项

在那里，你应该能看到 Anaconda3 文件夹下所有 Spyder 安装项及其加载所在环境的列表。

### 配置 Spyder 界面

图 4-4 显示了带有主要窗格和工具栏标签的 Spyder 界面。请注意，我已将其外观从“出厂设置”视图更改为便于演示，并使其在黑白书籍中更易查看。不要被所有控件和窗格吓倒。Spyder 可以简单也可以复杂，全凭你喜好。

为了让你更容易跟随操作，让我们将屏幕配置得更接近图 4-4 所示的样子。首先，在首选项窗口中设置语法高亮主题：在 Windows 和 Linux 上，从顶部工具栏单击“工具 > 首选项”；在 macOS 上，单击“Python > 首选项”；或者单击屏幕顶部附近主工具栏上的扳手图标（图 4-4）。

找到“语法高亮主题”菜单，选择 Spyder 选项，然后单击“确定”。这会将背景设置为白色（如果你眼睛敏感，请使用 Spyder Dark）。请注意，你有许多代码高亮颜色可选，就像在上一章中使用 Jupyter Qt 控制台时一样。

![](img/3b0a354c7b79ca72ad906e36596b24ff_98_0.png)

图 4-4：带有关键组件标签的 Spyder 界面

现在，让我们将“文件资源管理器”窗格移到屏幕左侧。从界面顶部工具栏单击 **查看 > 解锁窗格和工具栏**。这样你就可以像在桌面上移动窗口一样拖动它们。在右上角窗格中，找到标记为 **文件** 的灰色选项卡并单击它。右上角窗格现在应显示“文件资源管理器”窗口。抓住它的顶部并将其拖到界面左侧，如图 4-4 所示。你可以抓住窗格的边缘来调整大小。

从顶部工具栏单击 **运行 > 运行分析器**，接着单击 **源 > 运行代码分析**。这些应自动显示为右上角窗格中的选项卡，如图 4-4 所示。使用分析器，你可以测量代码的运行时间，而代码分析则检查样式违规和潜在错误。

要保存此或任何布局，在顶部工具栏上选择 **查看 > 窗口布局 > 保存当前布局** 并为布局指定一个唯一名称。启动 Spyder 时，这将成为默认布局。要选择另一个布局，请在 **查看 > 窗口布局** 下查找。

正如你所见，Spyder 高度可配置。你可以通过将窗格拖到 Spyder 之外来取消对接它们。你可以分别使用 **查看 > 窗格** 和 **查看 > 工具栏** 打开和关闭窗格和工具栏。随着时间的推移，你的界面将不断演变并成为你独有的界面。只需记住保存该窗口布局！

在接下来的章节中，我们将探讨如何在不同环境中使用 Spyder、设置 Spyder 项目以及使用 Spyder 的窗格和工具栏。其他良好参考包括 [Spyder 主页](https://www.spyder-ide.org/)、[文档](http://docs.spyder-ide.org/current/index.html)和 [常见问题解答](https://docs.spyder-ide.org/faq.html)。

### 在环境和包中使用 Spyder

Spyder 像任何其他包一样，必须安装在某个 conda 环境中。这意味着，如果你尝试导入和使用不在 Spyder 所在环境中的包，会收到错误。为了管理此问题，让我们来看看简单但资源占用高的原生方法，以及较轻但更复杂的模块化方法。

### 原生方法

将 Spyder 与环境一起使用的最简单解决方案是直接将 Spyder 安装到每个 conda 环境中，并从那里运行，就像我们在之前的安装示例中所做的那样。这适用于所有 Spyder 版本，并且在 IDE 安装后不应需要额外配置。不幸的是，这会导致需要管理多个安装，并且不如其他替代方案灵活或可配置。

例如，假设你在一月份为新项目创建新环境，并将当前版本的 Spyder 安装到该环境中。六个月后的七月，你启动另一个项目，并将 Spyder 加载到该项目的新环境中。此时的 Spyder 版本可能比你一月份安装的版本更新。此时，你的 pkgs 文件夹中有两个独立的 Spyder 安装占用空间。如果你不需要保留旧版本，一个选择是在环境中运行 conda update spyder，将它们全部更新到当前版本，然后运行 conda clean --all 删除未链接到环境的任何版本。

如果你不打算频繁使用 Spyder、不会同时处理大量项目，或者系统资源不算严重受限，你可能会发现原生方法是一个合适的解决方案。它当然符合“科学第一，编程第二”的思维方式。否则，请查看下一节中的模块化方法。

### 模块化方法

处理现有环境的另一种方法是在一个位置安装 Spyder，然后更改其默认 Python 解释器。解释器是位于每个 conda 环境文件夹中的 python.exe 文件。根据你的系统，你可能会看到它被称为 python.exe、pythonw.exe、python 或 pythonw。

使用模块化方法，你只需安装一次 Spyder，并将其放在专用环境中（我们将其称为 spyder_env）。这样，你就可以更新它


与其他包分开并避免冲突。你可以选择对 Spyder 进行最小安装，也可以进行包含所有 Spyder 可选依赖项的完整安装，以获得完整功能。

让我们使用命令行创建专用环境并执行完整安装，添加 NumPy、pandas 等包：

```
conda create -n spyder_env spyder numpy scipy pandas matplotlib sympy cython
```

从现在起，你将从此专用环境启动 Spyder。要允许 `spyder_env` 中的 Spyder 包导入和使用另一个环境中的包，你必须使用 Navigator 或 conda 将轻量级 `spyder-kernels` 包安装到该其他环境中。例如，我们在第 2 章中创建的 `my_second_env` 中尚未安装 Spyder。要在那里使用 Spyder，请激活该环境并按如下方式运行安装：

```
conda activate my_second_env
conda install spyder-kernels
```

现在，你可以将在 `spyder_env` 中运行的 Spyder 应用程序指向 `my_second_env` 中的解释器，以便它能够找到并使用在 `my_second_env` 中安装的包。

要更改 Spyder 中的 Python 解释器，请单击状态栏（参见图 4-4）中当前环境的名称，然后在首选项中选择更改默认环境（你也可以使用主工具栏上的“扳手”图标）。在首选项对话框中，选择 Python 解释器，然后单击“使用以下 Python 解释器”旁边的单选按钮（图 4-5）。从下拉列表中选择环境，或使用文本框（或文本框右侧的“选择文件”图标）提供要使用的 Python 解释器的路径。

![](img/3b0a354c7b79ca72ad906e36596b24ff_100_0.png)

图 4-5：使用首选项对话框更改 Python 解释器

单击“确定”更改解释器，然后单击顶部工具栏上的“控制台 ▶ 重新启动内核”以使更改生效。状态栏上的环境名称应从 spyder_env 更改为 my_second_env（图 4-6）。现在，无论 Spyder 包的位置如何，Spyder 都可以找到并导入所选环境中的包。

![](img/3b0a354c7b79ca72ad906e36596b24ff_101_0.png)

图 4-6：Spyder 状态栏显示 Python 解释器的源环境名称

请注意，如果将解释器更改为未安装 Spyder 或 spyder-kernels 包的环境，则在尝试重新启动时，控制台中会显示一条错误消息。同样，如果你尝试启动新控制台，则会看到图 4-7 中显示的信息性消息。

![](img/3b0a354c7b79ca72ad906e36596b24ff_101_1.png)

图 4-7：在没有 spyder-kernels 包的环境中启动新控制台会产生一条有用的错误消息。

正如你所想象的，使用多环境的模块化方法可能会变得乏味，并且你可能会忘记自己正在使用哪个环境。Spyder 的某些功能（例如变量资源管理器）可能无法正确处理特定数据类型。而且，如果你需要在特定项目中锁定特定版本的 Spyder，最终可能仍然需要运行多个 Spyder 安装，以便其他项目使用最新版本。

有关模块化方法的更多详细信息，请参阅 Spyder 开发团队关于使用环境和包的指南，网址为 https://github.com/spyder-ide/spyder/wiki/Working-with-packages-and-environments-in-Spyder/。

## 使用项目文件和文件夹

Spyder 允许你创建特殊的项目文件来存储你所做的一切。这些文件可帮助你保持井井有条，并允许你稍后重新加载项目，以无缝继续工作。项目通过 Spyder 顶部工具栏上的“项目”菜单进行管理（打开、关闭、创建等）。

### 在新目录中创建项目

要以新目录的形式创建新项目文件，请在顶部工具栏上单击 **项目 > 新建项目**。这将打开图 4-8 所示的“创建新项目”对话框。将新项目命名为 _my_spyder_proj_，选择磁盘位置，然后单击 **创建**。

![](img/3b0a354c7b79ca72ad906e36596b24ff_102_0.png)

图 4-8：“创建新项目”对话框

这将创建图 4-9 所示的目录结构。除了显示的文件夹外，Spyder 还将创建八个文件来帮助管理你的项目。

![](img/3b0a354c7b79ca72ad906e36596b24ff_102_1.png)

图 4-9：使用 Spyder 创建新项目后的初始目录结构

为了保持项目井井有条，你可以向 _my_spyder_proj_ 添加其他文件夹。理想情况下，这些文件夹应使用清晰简洁的标准化名称，以便你可以轻松在项目之间工作并与他人共享。现在让我们以此为例。如果你已有自己的系统，请随意使用。

在 Spyder 的“文件资源管理器”窗格中，右键单击 _my_spyder_proj_，然后从弹出菜单中选择 **新建 > 文件夹**。在现有的 _.spyproject_ 文件夹下添加如下所示的文件夹，如图 4-10 所示。

![](img/3b0a354c7b79ca72ad906e36596b24ff_103_0.png)

图 4-10：“文件资源管理器”窗格中显示的新项目文件夹

在所示的命名格式中，`code` 用于存放你的 Python 代码；`data` 用于存放 Excel 电子表格、`.csv` 文件、图像等数据文件；`documents` 用于存放文本文档，例如报告；`output` 用于存放代码生成的图表和表格等内容；`misc` 用于存放其他所有内容。

为了使项目真正自包含，我建议将包含 Python 包列表的 conda 环境包含在项目文件夹中。为此，请在现有目录中创建 Spyder 项目，如下一节所述。

### 在现有目录中创建项目

有时你希望在*现有*目录中创建 Spyder 项目。一个很好的示例是，当你想要将 conda 环境包含在项目中，以便此重要文件夹与其他项目文件捆绑在一起，从而轻松共享或存档项目时。

当存储在 Spyder 项目中时，环境文件夹应命名为类似 `env` 或 `conda_env` 的名称。如果你在处理多个项目，则需要附加项目名称（如果名称较长则缩写），例如 `env_PROJ_NAME`。这样，你可以在从 Windows **开始**菜单启动时识别正确的 Spyder 安装。请记住，在默认 `pkgs` 文件夹之外创建环境有一些小缺点，因此在确定之前，你会想要查看第 37 页上的“指定环境位置”。

要将 conda 环境文件夹包含在 Spyder 项目中，我们将使用命令行同时创建项目和环境文件夹。让我们将项目文件夹命名为 `spyder_proj_w_env`，并使用 conda 同时创建这两个文件夹。在此示例中，我将其放在 Windows 的 `C:\Users\hanna` 文件夹下，但你可以将其放在任何想要的位置。

> **注意** 后续说明遵循本章前面“将 Spyder 与环境和包一起使用”中描述的简单方法。如果你使用的是模块化方法，则只需在项目的 conda 环境中安装 spyder-kernels 包。之后，从其自身的专用环境启动 Spyder，然后将其 Python 解释器更改为项目的 conda 环境。

首先，如果 Spyder 当前正在运行，请使用顶部工具栏上的“文件 > 退出”退出它。接下来，打开 Anaconda 提示符（在 Windows 上）或终端（在 macOS 和 Linux 上），并输入以下内容：

```
conda create -p C:\Users\hanna\spyder_proj_w_env\conda_env python=3.9 spyder=5.0.3
```

请记住，-p 是 --prefix 的缩写，它允许你包含目录路径。我们还同时安装了 Python 和 Spyder，并按建议指定了版本号。这表示 Spyder 的最小安装。要安装所有 Spyder 的可选依赖项以获得完整功能，可以在上述命令中将这些包名称附加到 Spyder 之后。（为简洁起见，我省略了版本名称）：

```
numpy scipy pandas matplotlib sympy cython
```

现在，激活新环境并通过输入以下两行启动 Spyder，替换为你环境的路径：

```
conda activate C:\Users\hanna\spyder_proj_w_env\conda_env
spyder
```

此时，你可以通过从 Spyder 顶部工具栏选择“项目 > 新建项目”来创建新项目。只不过这次，选择“现有目录”，将项目名称留空，并将位置设置为新项目文件夹 spyder_proj_w_env 的路径，如图 4-11 所示。

![](img/3b0a354c7b79ca72ad906e36596b24ff_104_0.png)

图 4-11：使用现有目录创建新的 Spyder 项目

现在，你可以像上一节一样添加代码、数据等其他文件夹。此时，你将拥有一个自包含的项目（图 4-12）。





![](img/3b0a354c7b79ca72ad906e36596b24ff_105_0.png)

图 4-12：带有嵌入式 conda 环境（conda_env 文件夹）的新 Spyder 项目

同样，你可以使用任何你偏好的文件组织系统，但我强烈建议不要将所有内容直接倾倒到项目文件夹中。这会造成一团混乱，尤其是在大型项目中。

## 使用项目窗格

在处理项目文件夹方面，你有多种选择。图 4-10 摘自 Spyder 的文件资源管理器窗格。如果你希望在使用 Spyder 时只看到项目文件夹，请通过顶部工具栏点击 **查看 ▸ 窗格 ▸ 项目** 打开项目窗格。要关闭文件资源管理器窗格，请使用窗格右上角的“汉堡菜单”图标，或通过顶部工具栏的 **查看 ▸ 窗格** 然后取消选择该窗格。

> 注意
> 你也可以在 Spyder 中从操作系统的文件资源管理器查看项目文件夹。从项目窗格或文件资源管理器窗格中，右键点击项目文件夹，然后选择 **显示在文件夹中**。

## 帮助窗格

无论你是初学者还是经验丰富的程序员，Spyder 的帮助窗格都很有用。要激活它，请点击图 4-4 中右上角窗格底部的 **帮助** 选项卡。

当你第一次启动 Spyder 时，你会在帮助窗格中看到一条消息，要求你阅读一份简短的入门教程（图 4-13）。我强烈推荐阅读，但如果你想稍后再看，以后可以使用顶部工具栏上的帮助菜单阅读。

![](img/3b0a354c7b79ca72ad906e36596b24ff_106_0.png)

图 4-13：初始启动时的帮助窗格

除了入门导览外，工具栏帮助菜单还提供访问在帮助窗格中显示的更长的 Spyder 教程（图 4-14）。你还可以观看视频、访问 Spyder 和 IPython 文档、查看键盘快捷键摘要等。

![](img/3b0a354c7b79ca72ad906e36596b24ff_106_1.png)

图 4-14：帮助菜单和在帮助窗格中显示的 Spyder 教程

如果你在编码时打开帮助窗格，它可以查找、渲染并显示任何带有 docstring（描述性文本摘要）对象的文档，包括模块、类、函数和方法。这样你可以直接从 Spyder 访问文档，而无需中断工作流程去其他地方查找。

帮助窗格顶部的源菜单让你在编辑器和 IPython 控制台之间进行选择（图 4-15）。手动点击一个对象，例如图 4-15 中的 print() 函数，然后按 CTRL-I（macOS 上为 CMD-I）将显示该项目的信息。你可以通过在窗格顶部的对象文本框中手动输入对象名称（例如 "print"）来获取帮助。

![](img/3b0a354c7b79ca72ad906e36596b24ff_107_0.png)

图 4-15：编辑器中使用 print() 函数的帮助输出，在 Windows 上使用 CTRL-I 调用

要为编辑器和控制台启用自动帮助，首先点击主工具栏上的扳手图标（参见图 4-4），然后选择帮助，并在自动连接下为编辑器和 IPython 控制台单击单选按钮。然后可以使用帮助窗格顶部的“锁定”图标将其打开和关闭。启用后，只需在函数或方法名后输入左括号字符 ("("，即可显示其关联的帮助文档。

你还可以通过在编辑器中将鼠标悬停在对象上来访问对象的摘要帮助。点击悬停弹出窗口将在帮助窗格中打开完整文档。只需确保源菜单设置为 "编辑器"。

最后，帮助窗格右上角的“汉堡菜单”图标允许你切换显示模式中的功能，例如富文本或纯文本、停靠和取消停靠窗格、关闭窗口等等。

## IPython 控制台

图 4-4 右下角窗格中的 IPython 控制台代表与 Python 的直接连接，让你可以交互式运行代码。我们在第三章中回顾了其大部分功能，因此这里不再重复。

使用 Spyder，你可以打开多个控制台、重启内核、清除命名空间、查看历史记录日志、取消停靠窗口并执行类似任务。你可以通过点击 IPython 控制台窗格顶部的命名选项卡、使用窗格右上角的“汉堡菜单”图标，或点击顶部工具栏上的控制台来选择其中一些或全部选项。你还可以与增强的 Spyder 调试器和变量资源管理器获得完全的 GUI 集成，我们将在后续章节中介绍。

## 使用控制台进行输出和绘图

当你使用 Spyder 的文本编辑器时，任何基于文本的输出都将出现在控制台中。同样，任何基于 Matplotlib 的图形都将显示在控制台中，如你在第三章中所见，或者在 Spyder 的绘图窗格中。绘图窗格是默认位置，但你可以通过打开绘图窗格、点击右上角的“汉堡菜单”图标，然后取消选择“静止内联绘图”来强制图形在控制台中显示。你还可以通过顶部工具栏选择 工具 ▸ 首选项 ▸ IPython 控制台 ▸ 图形，然后从图形后端菜单中选择来控制图形显示（图 4-16）。

![](img/3b0a354c7b79ca72ad906e36596b24ff_108_0.png)

图 4-16：IPython 控制台图形对话框

如果你想保存交互会话的记录，在控制台中显示图形是一个不错的选择。但是，如果你需要与图形进行交互，例如缩放、配置子图、操作文件并使用不同格式保存它们，你将希望在新窗口中打开它。你可以通过在程序顶部的导入语句后添加魔法命令 %matplotlib qt 来实现这一点。

> 某些类型的图形无法在 Spyder 中显示，而是会在浏览器或外部原生窗口中打开。这些包括基于 Web 的图形以及 Turtle 和 TKinter 窗口。

## 将内核与控制台一起使用

Python 内核是执行代码的计算引擎。你在控制台中处理内核有多种选择，包括启动新内核和中断运行中的内核。这些可以从顶部工具栏上的控制台、命名控制台选项卡或 IPython 控制台窗格上的“汉堡菜单”图标中访问。

你还可以通过控制台菜单连接到外部本地和远程内核（包括由 Jupyter Notebook 或 Qt 控制台管理的内核）。要了解更多信息，请参见 https://docs.spyder-ide.org/5/panes/ipythonconsole.html。

## 清除命名空间

Python 内核会跟踪你在编码时使用的对象，例如变量和函数。在任何给定时间在控制台中定义的对象集合称为命名空间。为了防止命名空间变得杂乱，Spyder 允许你随时清除它。

让我们看一个示例。图 4-17 中的左窗格是文本编辑器，右窗格是控制台。你可以使用两者来编写代码。在编辑器中，我设置 x = 5 然后按 F5 运行程序。因为我没有包含 print() 函数，所以似乎什么也没发生，但在内部，Python 已经将 x 变量赋值为 5。

![](img/3b0a354c7b79ca72ad906e36596b24ff_109_0.png)

图 4-17：文本编辑器（左）和控制台（右）共享相同的 x 值

现在我决定停下来在控制台中测试一个编码想法。我想使用 x 值为 10，但我忘了输入。相反，我立即将 x 乘以 10 并得到输出 50（图 4-17）。通常，这会引发错误，因为我还没有命名 x，但因为我之前在编辑器中（在我认为是一个单独的程序中）这样做过，x 已经在命名空间中。从我的角度来看，这个结果是意外的。

在小代码片段中调试这很容易，但想象一下你正在处理更长、更复杂的程序。x 变量的单次出现可能被埋在 200 行代码中。即使在小程序中，常见的错误是运行程序、删除某个重要内容，然后在程序正确运行时没有注意到错误；因为被删除的对象驻留在内存中：

这些持久对象很容易被遗忘，并且可以来自许多来源，包括之前执行的代码、交互式工作在


控制台，或库的便捷导入（Spyder 可能会自动执行其中一些便捷导入）。要在不重启内核的情况下移除这些对象并清除命名空间，可以单击顶部工具栏的 Consoles 菜单下的 Remove all variables，或在 Console 面板的 Console 选项卡下操作。你也可以在控制台中输入以下内容来移除所有变量：

```
%reset
```

如果你想查看会话中全局命名空间定义的对象，请使用：

```
dir()
```

请注意，即使移除所有变量后，仍会剩下十几个内置对象。命名空间永远不会完全为空。作为一条经验法则，每当你完成程序编码时，都应先移除所有变量或启动新内核，以检查程序是否能独立运行。

## 历史记录面板

历史记录面板（图 4-4）包含你在控制台中运行的所有命令和代码的带时间戳记录。你可以使用此日志来回溯步骤并重现工作。不过，它不会显示输出或消息；如果你在 Editor 面板中运行程序，它只会显示文件已运行，而不会显示执行了哪些命令。无论你打开多少个控制台，都只有一个历史记录面板。来自各个控制台的所有命令都将按执行顺序列出，且不指明来源控制台。

你可以从历史记录面板复制注释，并将其粘贴到控制台和编辑器中。目前，面板中只能显示 1,000 行历史记录，且无法清除历史记录。命令列表存储在用户主文件夹的 .spyder-py3 目录中的 history.py 文件里（例如 Windows 上的 C:/Users/<username>，macOS 上的 /Users/<username>，以及 GNU/Linux 上的 /home/<username>）。

## 特殊控制台

除了 IPython 控制台外，Spyder 还支持多个特殊控制台，你可以通过顶部工具栏的 Consoles，或使用 IPython 控制台面板上的“汉堡包”图标来启动它们。例如，Cython 控制台允许你使用 Cython（Python 语言的超集）来加速代码，并直接从 Python 调用 C 函数。SymPy 控制台支持创建和显示符号数学表达式。你还可以通过首选项 ▶ IPython 控制台 ▶ 高级设置 ▶ 使用符号数学 启用符号数学功能（前提是已安装 SymPy 包）。有关更多信息，请单击顶部工具栏的帮助 ▶ Spyder 教程。

## 编辑器面板

文本编辑器（图 4-4）是 Spyder 的核心与灵魂：控制台基本上是一个“草稿本”，专为一次性、交互式脚本设计，几乎没有持久性；而 Spyder 的 Editor 面板则让你创建可以保存并稍后运行（或编辑）的程序。你可以将其视为一款具有编程友好功能的字处理器，例如语法高亮、实时代码和样式分析、按需补全、常用键盘快捷键、水平和垂直分割等。

## 使用编辑器编写程序

要试用编辑器，请使用命令行或 Navigator 激活你在本章前面“在现有目录中创建项目”中创建的 spyder_proj_w_env 环境。要在 IDE 中尝试绘图，请使用 Navigator 或命令行在活动环境中安装 NumPy 和 Matplotlib 包。在命令行中，操作如下：

```
conda install matplotlib numpy -y
```

-y（即 --yes 的缩写）仅在执行时确认安装命令，因此你无需在过程中手动确认。我这样演示是为了方便你，但手动确认安装和移除始终是安全的。这也让你有机会再次确认已激活正确的环境，且 conda 不会因某些依赖关系而降级现有包。

接下来，从同一环境启动 Spyder，可以使用 Windows 开始菜单（务必选择带有正确环境名称的图标）、Anaconda Navigator 或命令行。现在你可以使用编辑器编写第一个程序了。

要评估 Spyder 的绘图功能，让我们使用 Matplotlib 画廊（https://matplotlib.org/stable/gallery/index.html）中的“茎秆图”示例。单击顶部工具栏的文件 ▶ 新建文件，或使用 CTRL-N 来新建文件。你将在 Editor 面板中看到一个新的“untitled”标签页出现。

删除编辑器面板中的模板文本，然后输入以下代码。与控制台不同，按 ENTER 添加新行是可以的。在脚本模式下，你的代码将使用特殊命令稍后执行。如果你是完全的初学者，无需担心代码细节；目前，请关注 Editor 面板的工作原理：

```
"""Stem plot example from matplotlib gallery"""
import matplotlib.pyplot as plt
import numpy as np
x = np.linspace(0.1, 2 * np.pi, 41)
y = np.exp(np.sin(x))
plt.stem(x, y)
print("\nThis is a stem plot.")
```

虽然现在可以运行这段代码，但我们先使用顶部工具栏的文件 ▸ 另存为 将其保存。将文件命名为 *stem_plot.py*，并保存在 Spyder 项目的 code 文件夹中。

**注意** 文本编辑器支持许多快捷键。要查看列表，请在顶部工具栏上单击帮助 ▸ 快捷键摘要。要搜索特定快捷键，请单击顶部工具栏上的工具 ▸ 首选项 ▸ 键盘快捷键。

要执行代码，你有多种选择。你可以使用运行工具栏左侧的“播放”箭头（图 4-4），在 Editor 面板内单击并按 CTRL-ENTER，或在 Editor 面板内按 F5（或 FN-F5，具体取决于你的键盘）。

如果这是你第一次在 Spyder 中运行程序，系统会要求你选择运行配置（图 4-18）。选择默认项 在当前控制台中执行。我们将在本章后面的“设置运行配置”中讨论这意味着什么。

![](img/3b0a354c7b79ca72ad906e36596b24ff_112_0.png)

图 4-18：运行设置对话框

你现在应该能看到图 4-19 所示的结果。

![](img/3b0a354c7b79ca72ad906e36596b24ff_113_0.png)

图 4-19：运行 stem_plot.py 程序后的 Spyder 界面

图 4-19 中需要注意的是，茎秆图出现在控制台窗口中。与在控制台中编程相比，这是一个更清晰的结果，在控制台编程时，你的代码以及任何输出（包括错误消息）都会显示在同一窗口中。

在编辑器中运行程序后，控制台就会“知晓”它。这意味着它会记住命名变量和定义的函数等内容。要看示例，请在 IPython 控制台中输入以下内容，然后按 ENTER：

```
plt.stem(x, y)
```

这应会重新生成图 4-19 中的茎秆图。

这种行为在调试复杂程序以及探索不想多次加载的大型数据集时非常有用。它也可能导致意外结果，如本章前面“清除命名空间”中所述。

现在，让我们看看显示图表的另一种方式。在 Editor 面板中，在导入语句下方添加以下 matplotlib.pyplot 魔法命令：

```
"""Stem plot example from matplotlib gallery"""
import matplotlib.pyplot as plt
import numpy as np
%matplotlib qt
-snp -p
```

将文件另存为 *stem_plot.py*，然后使用 CTRL-ENTER 运行程序。在这种情况下，图表将在外部窗口中显示（如果没有弹出，请检查任务栏上的图标）。此 Qt 窗口的工具栏比内联显示提供更多选项（图 4-20）。

![](img/3b0a354c7b79ca72ad906e36596b24ff_114_0.png)

图 4-20：在外部 Qt 窗口中显示的茎秆图

现在正是重新审视全局命名空间的好时机。关闭 Qt 窗口。现在，从文件中删除 `%matplotlib qt` 魔法命令，并按 CTRL-S 保存。无论你是从编辑器重新运行文件，还是像之前一样在控制台中使用 plt.stem(x, y)，Qt 窗口都会再次弹出。尽管你已从文件中删除它，但旧命令仍在内存中持续存在。

要恢复内联绘图，请重启内核，或在控制台或通过编辑器运行魔法命令 `%matplotlib inline`。

## 定义代码单元

在前面的示例中，你将完整程序输入到 Editor 面板中并运行了它。你也可以逐行运行，或运行一组连接的行，称为“代码单元”。

要看示例，请新建文件，但这次，使用文件工具栏左侧的矩形“新建文件”图标（图 4-4）。将文件命名为 *temperature_converter.py*，并保存在 *code* 文件夹中。

在此示例中，假设你需要经常将温度测量值从一个标度转换到另一个标度，并希望将多个转换公式放在一个文件中以方便使用。你不希望每次都运行整个程序，因为你通常只执行一次转换，例如华氏度转摄氏度，或摄氏度转开尔文。在这种情况下，代码单元是一个实用的解决方案。





将以下代码输入新文件并保存。使用 ## 将代码分隔为独立的单元格：

```
##% Convert Temperature: Fahrenheit to Celsius
degrees_f = 0
degrees_c = (degrees_f - 32) * 5 / 9
print(f"{degrees_f} F = {degrees_c} C")

##% Convert Temperature: Celsius to Fahrenheit
degrees_c = -40
degrees_f = (degrees_c * 9 / 5) + 32
print(f"{degrees_c} C = {degrees_f} F")

##% Convert Temperature Celsius to Kelvin
degrees_c = 0
degrees_k = degrees_c + 273.15
print(f"{degrees_c} C = {degrees_k} K")
```

在分隔符右侧添加描述不仅可以记录单元格的功能，还可以在大纲窗格中为该单元格命名。要激活此窗格，请转到顶部工具栏并单击“视图” > “窗格” > “大纲”。图 4-21 显示了编辑器窗格和大纲窗格。

![](img/3b0a354c7b79ca72ad906e36596b24ff_115_0.png)

图 4-21：温度转换器程序（temperature_converter.py）的编辑器窗格（左侧）和大纲窗格（右侧）

在图 4-21 的编辑器窗格中，请注意水平线如何将脚本分为以 ## 分隔符开头的单元格。在大纲窗格中，单元格的描述按从上到下的顺序出现。如果单击某个描述，编辑器窗格中对应的单元格将被高亮显示并激活。你也可以通过在文本编辑器中单击单元格来高亮显示它。

要查看运行单元格的选项，请将光标悬停在运行工具栏上的图标上（图 4-4）。这也将显示键盘快捷键。要仅运行中间的单元格（将摄氏度转换为华氏度），请在单元格中单击，然后按 CTRL-ENTER 或单击工具栏上的“运行当前单元格”图标。你也可以使用图标或 F9 键运行代码选定内容或单行。

在设计和调试程序时，能够运行选定的单元格或单行非常有用。例如，在不重新加载所有输入数据的情况下更改图表的参数并评估结果也很方便。你还可以使用此功能更新程序的一部分而无需重新运行所有代码，但请记住，控制台只会“记住”最后运行的内容。如果这让你感到困惑，你可能需要通过重新启动内核或从命名空间中删除所有变量来刷新控制台。

## 设置运行配置

当你第一次在编辑器中运行程序时，无论是使用工具栏上的“运行” ▶ “运行”还是按 F5，都会打开一个对话框，要求你选择执行文件的方法（见图 4-18）。你有三个选项：

- 在当前控制台中执行（默认）
- 在专用控制台中执行
- 在外部系统控制台中执行

接下来我们将更详细地介绍前两个选项，但初学者的建议是使用默认选项“在当前控制台中执行”，然后验证完成的代码是否可以独立执行。这需要在检查程序之前通过删除所有变量或重新启动内核来清除命名空间。

不用担心被决定所束缚。你可以随时通过从顶部工具栏选择“运行” ▶ “按文件配置”来更改运行配置。

## 在当前控制台中执行

当文件在当前控制台中执行时，文件运行后你可以继续与控制台交互。这使你可以检查和交互执行期间创建的任何对象。这是一种用于增量编码、测试和调试的有用功能。如你在“使用编辑器编写程序”中所见，它允许你从控制台调用命令和函数，而无需再次执行文件。

然而，这也有代价。对象可以在代码执行之前持续存在于全局命名空间中（参见第 76 页的“清除命名空间”）。确保你的代码不依赖于命名空间中现有但暂时对象的一种方法是，如下文所述，在新控制台中执行文件。

## 在专用控制台中执行

选择“在专用控制台中执行”选项意味着每次在编辑器中执行代码时都会打开一个新的 IPython 控制台。使用此选项，你可以确保没有持久的全局对象污染命名空间，例如未定义的函数、未命名的变量或未导入的包。这是一个安全的选项，但它在与代码交互方面提供的灵活性稍少。它还可能生成大量需要管理的控制台选项卡。因此，如果你了解命名空间问题，则更倾向于使用“在当前控制台中执行”选项。

## 自动补全文本

为了节省按键次数，文本编辑器和控制台都支持使用 TAB 键进行自动补全。例如，在编辑器中输入以下长变量名：

```
supercalifragilisticexpialidocious = 'wonderful'
```

现在，慢慢再次输入它并观察会发生什么。

当你开始输入对象（如命令、函数、变量、类等）的名称时，编辑器将显示以这些字母开头的对象列表（图 4-22）。在控制台中，你必须按 TAB 键来显示列表。

![](img/3b0a354c7b79ca72ad906e36596b24ff_117_0.png)

图 4-22：使用自动补全功能

如果名称是唯一的，或位于列表顶部，你可以立即按 TAB 或 ENTER 键，Spyder 将填写其余名称。如果有多个选项，你可以继续输入直到只剩下你想要的名称，然后按 TAB 或 ENTER；使用箭头键选择正确的名称并按 TAB 或 ENTER；或者用鼠标双击正确的名称。你可以通过顶部工具栏上的“工具” ▸ “首选项” ▸ “补全和代码检查”来更改查看建议补全列表所需输入的字符数。

自动补全是一个很棒的功能，因为它支持编写易于阅读的“Pythonic”代码。使用自动补全，你可以使用高度描述性的变量和函数名，例如 photosphere_temperature_in_celsius 或 step_2_apply_Gaussian_blur()，而不会导致重复性劳损。

## 代码分析窗格

Python 有一些社区预期遵循的编写代码准则。目标是生成其他人可以轻松上手和理解的 Pythonic 代码。我们将在第二部分稍后介绍这些准则。目前，请知道 *代码检查工具* 是审查你的代码并提供反馈的工具，指出你可能违反准则的位置。Spyder 在其代码分析窗格中使用业界领先的 *Pylint* 代码检查工具。

代码分析将通过检测样式问题、不良实践和潜在错误来帮助你改进代码。在将代码通过代码检查工具运行之前，你不应认为程序已完成——或准备好发布到在线帮助网站。

让我们看看这是如何工作的。使用顶部工具栏上的 **打开项目** 打开你之前在“在现有目录中创建项目”中创建的 *spyder_proj_w_env* 项目。然后，使用顶部工具栏上的 **文件** ▶ **打开** 在编辑器中打开 *stem_plot.py* 文件。我们之前在“使用编辑器编写程序”中创建了此文件。接下来，通过单击编辑器窗格并按 F8，或使用顶部工具栏上的 **源** ▶ **运行代码分析** 打开代码分析窗格。你应该会看到图 4-23 所示的结果。

![](img/3b0a354c7b79ca72ad906e36596b24ff_118_0.png)

图 4-23：*stem_plot.py* 程序的编辑器窗格（左侧）和代码分析窗格（右侧）

在右侧代码分析窗格的顶部，你可以看到代码获得了 10 分中的 8.33 分的高评分。唯一的违规是程序末尾缺少尾随换行符（空行）。

你可以通过单击 **工具** ▶ **首选项**，然后从 **常规**、**代码检查**、**代码样式和格式化** 和 **文档字符串样式** 选项卡中进行选择来自定义代码分析。有很多可供选择，包括忽略某些错误和警告、更改用于格式化代码的工具、选择用于检查文档字符串的约定、下划线错误和警告等。

你还可以通过在代码中添加特定注释来抑制消息。例如，通常预期全局空间中的大多数变量代表 *常量* 并应使用全大写命名。在短程序中，你可以选择通过在文件顶部插入以下注释来忽略此规则：

```
# pylint: disable=invalid-name
```





要找到合适的消息名称，例如“尾随换行”，请查看代码分析窗格中的结果（参见图 4-23）。有关代码分析的更多信息，请参阅 Spyder 文档中的“窗格深度解析”部分（https://docs.spyder-ide.org/）。有关 Python 风格指南的更多信息，请参见 https://pep8.org/。

## 变量资源管理器窗格

变量资源管理器窗格允许你查看和编辑在文本编辑器中程序执行期间生成的变量，或直接在 IPython 控制台中输入的变量。这些是当前 IPython 控制台会话的命名空间内容，你可以使用变量资源管理器通过各种基于 GUI 的编辑器来检查、添加、删除和编辑它们的值。

让我们试一下。首先，在顶部工具栏上，单击 控制台 ► 重新启动内核 以启动新的 IPython 控制台会话。这将删除内存中可能持续存在的任何旧变量。现在，在右上角窗格中，单击 变量资源管理器 选项卡，或在顶部工具栏上单击 视图 ► 窗格 ► 变量资源管理器。

在 IPython 控制台中，输入以下内容：

```
In [1]: import numpy as np
In [2]: an_array = np.random.randn(10, 5)
In [3]: a_list = ['talc', 'gypsum', 'calcite']
In [4]: a_dictionary = {'gold': 'Au', 'silver': 'Ag'}
In [5]: a_sum = 1 + 2 + 3
In [6]: a_float = 10 / 3
In [7]: a_string = "latchstring"
```

每次按下 ENTER 键后，变量资源管理器窗格都应更新，直到其外观如图 4-24 所示。

![](img/3b0a354c7b79ca72ad906e36596b24ff_119_0.png)

图 4-24: 变量资源管理器窗格

该窗格显示变量的名称；其类型，例如整数、字符串、字典等；其大小；以及其值。在变量资源管理器中右键单击对象会显示用于进一步绘图和分析这些对象的选项。该窗格支持编辑列表、字符串、字典、NumPy 数组、pandas DataFrame、pandas Series、Pillow 图像等，让你一次点击即可对其进行绘图和可视化。例如，虽然 10 行 5 列的 NumPy 数组太大，无法在“值”列中显示，但如果你双击它，将出现一个对象查看器窗口，允许你查看数组并操纵其内容（图 4-25）。

![](img/3b0a354c7b79ca72ad906e36596b24ff_120_0.png)

图 4-25: an_array 对象的对象查看器显示

同样，在变量资源管理器窗格中双击列表对象行内的任何位置都将启动一个对象查看器（图 4-26）。通过在对象查看器的某一行中右键单击，你可以执行插入行和添加新项目（例如“萤石”）等操作。如果你在当前会话中再次使用 a_list 变量，它将包含新项目“萤石”。你还可以使用变量资源管理器的工具栏将当前会话的数据保存为 .spydata 文件，以后可以加载该文件以恢复所有存储的变量。但是，请注意，在对象查看器中更改对象的值不会更改你的代码。如果你重新运行生成 a_list 变量的代码（无论是从文件还是控制台），它将不会包含“萤石”。

![](img/3b0a354c7b79ca72ad906e36596b24ff_121_0.png)

图 4-26: 显示列表对象的对象查看器

你可以通过单击窗格右上角的“汉堡菜单”图标来筛选变量资源管理器中的项目。如果某个项目可以绘图，你可以右键单击该对象，生成适合其数据类型的值图表。例如，右键单击 an_array 对象，然后选择 显示图像。这将生成数组的颜色热图（图 4-27）。

![](img/3b0a354c7b79ca72ad906e36596b24ff_121_1.png)

图 4-27: an_array 对象的热图

变量资源管理器无法做到的一件事是让你查看函数内定义的“局部”变量（我们将在第 11 章中介绍函数）。如果你使用以下代码定义函数，你将无法在窗格中看到 var1 和 var2 变量。

```
In [1]: def a_function():
    ...:     var1 = 42
    ...:     var2 = "Spam"
    ...:
```

变量资源管理器让你跟踪程序的全局变量。它通过允许以友好的 GUI 格式检查和编辑变量，帮助你开发和测试程序。要了解可用选项的更多信息，请参阅 Spyder 文档：https://docs.spyder-ide.org/5/panes/variableexplorer.html。

## 性能分析器窗格

性能分析器通过测量文件中调用的每个函数或方法的运行时间和调用次数，帮助你优化代码。你可以使用它来识别瓶颈，并在更改后定量衡量性能改进。

让我们看看它的工作原理示例。在顶部工具栏上，单击 文件 ► 新建文件 在编辑器中打开一个新文件。将此文件保存为 hoot.py，保存在 spyder_proj_w_env 项目的 code 文件夹中（或任何你想要的位置）。现在，输入以下代码：

```
def search_list(my_iterable):
    if 'hoot' in my_iterable:
        print("Hooty hoot!")

def search_set(my_iterable):
    if 'hoot' in my_iterable:
        print("Hooty hoot!")

my_list = [i for i in range(1000)]
my_list[998] = 'hoot'

my_set = set(my_list)

search_list(my_list)
search_set(my_set)
```

在此示例中，我们定义了两个函数 search_list 和 search_set，它们除了名称外完全相同。我们将使用性能分析器来证明，在 Python 集合中搜索项目比在 Python 列表中搜索要快得多，因此我们需要区分这两个函数（我们将在第 9 章中更详细地介绍集合和列表）。

接下来，我们创建了一个包含 0 到 999 数字的列表（Python 从 0 开始计数，而不是 1），并将倒数第二个项目（索引 998）替换为“hoot”。然后，我们从该列表创建了一个名为 my_set 的集合。现在，我们分别调用每个函数，并根据情况传递列表或集合（传递是指在函数括号中输入列表或集合的名称）。当每个函数在列表或集合中遇到“hoot”项目时，它会立即在控制台中打印“Hooty hoot!”。

通过在编辑器窗格中单击并按 F5 运行文件。你应该在 IPython 控制台中看到“Hooty hoot!”显示两次。

要查看每个函数运行所需的时间，请从顶部工具栏单击 运行 ► 运行性能分析器。这将启动性能分析器窗格并显示运行统计信息（图 4-28）。

![](img/3b0a354c7b79ca72ad906e36596b24ff_123_0.png)

图 4-28: 性能分析器窗格

“总时间”列显示指定项目及其调用的每个函数（缩进显示在其下方）所花费的时间。“本地时间”列仅计算在特定可调用对象自身作用域中花费的时间。根据本地时间，列表对象运行耗时 14.8 微秒，而集合仅耗时 400 纳秒。由于两个函数除了输入外完全相同，我们可以推断，对于成员资格搜索，可哈希集合是比列表更好的数据类型。

请注意，你可以使用性能分析器窗格顶部的文本框选择文件，并使用文件框右侧的绿色“播放”箭头运行它们（图 4-28）。其他选项包括显示程序输出、保存性能分析数据、加载性能分析数据以进行比较以及清除比较。

要了解有关性能分析器的更多信息，包括测量代码内存使用情况的选项，请参见 https://docs.spyder-ide.org/5/panes/profiler.html。

## 调试器窗格

调试是检测和删除代码中错误（“错误”）的过程，这些错误可能导致代码崩溃、返回错误结果或以其他方式出现意外行为。Python 会自动生成错误消息，可帮助你确定代码中哪部分出现故障。

如需更高级的方法，Spyder 集成了 Python 标准库的一部分增强型 ipdb 调试器。使用调试器工具，你可以逐行检查代码中的问题。

调试器的详细内容超出了本书的范围，你可能会编写大量代码而无需使用它。不过，如果你好奇，可以在 https://docs.spyder-ide.org/5/panes/debugging.html 上查看良好的概述，并且有许多使用实际编码示例的调试器在线教程和视频。





## Summary

Spyder 功能强大，足以供全职开发者使用，因此这里有很多内容我们尚未涵盖。但尽管它功能复杂，初学者也很容易上手和使用，其编辑器和 IPython 控制台非常适合只需编写简短脚本的场景。尽管您的大部分科学编程可能会在接下来介绍的 Jupyter Notebook 中进行，但有许多编码任务更适合使用 Spyder，您会庆幸自己掌握了它。

如果您是 Python 新手，想立即开始学习该语言，可以跳至第二部分“Python 入门”。学完后，别忘了回到第一部分，查看关于 Jupyter Notebook 和 JupyterLab 的章节（第 5 章和第 6 章）。

# JUPYTER NOTEBOOK: AN INTERACTIVE JOURNAL FOR COMPUTATIONAL RESEARCH

![](img/3b0a354c7b79ca72ad906e36596b24ff_126_0.png)

经典的 Jupyter Notebook 是全球最流行的数据科学工具。作为一款基于 Web 的应用程序，Notebook 让您能够捕获整个计算过程，从加载和探索数据到开发和执行代码，甚至记录和展示结果。难怪 Notebook 已成为基于代码研究的默认环境。

引用 Anaconda 定制服务总监 James Bednar 的话，notebooks 讲述故事。它们旨在捕获和传递具有线性流程并由小型、人类易于理解的步骤组成的基于代码的叙述。它们可以包含简洁准确地解释正在发生的事情的文档。这有助于科学家、研究人员、开发者和学生生成可重复的基于代码的研究。

像个人科学期刊一样，Jupyter notebook 可以作为计算会话的完整记录。为了使您的工作更易于理解和重复，您可以将输入和输出与叙述文本、数学公式、图像、链接等交错排列。您也可以直接共享 notebooks，或将其转换为交互式幻灯片或仪表板。

在本章中，我们将使用经典版本深入探讨 Jupyter Notebook 的细节。在下一章中，我们将介绍 JupyterLab 中较新的实现，JupyterLab 是 Project Jupyter 的下一代界面。除了菜单的轻微重新排列外，较新版本的工作方式相同，并使用与经典 Notebook 相同的文件格式。事实上，两者可以在同一台计算机上并行运行，JupyterLab 甚至自带一个启动经典版本的按钮。

注意 在接下来的页面中，Jupyter Notebook 或 Notebook（大写 "N"）指的是应用程序，而 Jupyter notebook 或 notebook（小写 "n"）指的是应用程序生成的实际 notebook 文件。这些文件具有 .ipynb 扩展名，是 "IPython notebook" 的缩写。

为补充本章，您可以在 https://jupyter-notebook-beginner-guide.readthedocs.io/en/latest/ 找到快速入门指南，并在 https://jupyter-notebook.readthedocs.io/en/stable/notebook.html 找到完整文档。

## Installing Jupyter Notebook

Jupyter Notebook 是一个开源软件包，预安装在 Anaconda 的 base 环境中。但是，在 base 中进行项目开发不是个好主意，因为这可能会变得混乱。为了保持项目软件包的有序、安全和可共享，它们需要位于专用的 conda 环境中。

要将 Jupyter Notebook 与 conda 环境一起使用，您有两个主要选项。您可以直接在每个 conda 环境中安装 Jupyter Notebook，也可以将每个环境链接到 base 环境中的 Notebook 安装。为了模仿我们在第 4 章中对 Spyder 所做的操作，让我们将第一个选项称为 naive 方法，第二个称为 modular 方法。虽然通常推荐使用 modular 方法，但如果项目需要锁定特定版本的 Notebook，则需要使用 naive 方法。

## The Naive Approach

naive 方法是直接在每个 conda 环境中安装 Jupyter Notebook。然后，Notebook 可以导入和使用同一环境中安装的任何软件包。

这是最简单的方法，但随着时间的推移，随着 pkgs 文件夹中填充了不同版本的 Notebook，它可能会变得资源密集。您可能还难以保持所有安装都是最新的，并且可能无法在 Notebook 内查看或切换到其他环境。

## Installing and Launching Jupyter Notebook Using Anaconda Navigator

要使用 Anaconda Navigator 在新环境中安装 Jupyter Notebook，首先在 Windows 的“开始”菜单、macOS 的 Launchpad 中启动 Navigator，或在 Linux 终端中输入 `anaconda-navigator`。然后，在 Home 选项卡顶部附近的 Applications 下拉菜单中，通过选择环境名称来激活环境。在此示例中，我们使用的是在第 2 章中创建的 `my_first_env`。如果您在第 2 章中跳过了此步骤，请参见第 36 页的“创建新环境”。

![](img/3b0a354c7b79ca72ad906e36596b24ff_128_0.png)

图 5-1：Anaconda Navigator Home 选项卡，显示活动环境（my_first_env）和 Notebook 磁贴

接下来，找到 **Jupyter Notebook** 应用磁贴，然后单击 **安装** 按钮。您可能需要向下滚动 Home 选项卡才能找到该磁贴。这将安装您 Channels 列表中顶部频道提供的最新版本的 Notebook，该频道位于 Home 选项卡顶部附近。如果您想安装特定版本的 Jupyter Notebook，请单击 Notebook 磁贴右上角的“齿轮”图标，以查看可用版本号列表（参见图 5-1）。

几秒钟后，安装按钮应变为 **启动** 按钮。该按钮在您的计算机上启动一个本地 Web 服务器，显示 Jupyter 仪表板。因为它在本地运行，您不需要活动的互联网连接。但是，您需要保持 Navigator 打开，因为它正在为 Notebook 运行本地服务器，以便您与 Web 浏览器进行交互。

## Installing and Launching Jupyter Notebook Using the CLI

要使用 conda 在新环境中安装 Jupyter Notebook，首先打开 Windows 中的 Anaconda Prompt 或 macOS 和 Linux 中的终端，并激活 conda 环境。让我们对在第 2 章中创建的 my_second_env 执行此操作。

如果您在第 2 章中跳过了此步骤，请使用以下命令创建环境：

```
conda create --name my_second_env
```

现在，通过输入以下命令激活环境：

```
conda activate my_second_env
```

接下来，使用 conda 安装 Notebook：

```
conda install notebook
```

要安装特定版本（例如 6.4.1），请使用：

```
conda install notebook=6.4.1
```

要启动 Notebook，请输入：

```
jupyter notebook
```

这将在您的计算机上启动一个本地 Web 服务器，显示 Jupyter 仪表板。因为它在本地运行，您不需要活动的互联网连接。但是，您需要保持 Prompt 窗口或终端打开，因为它正在为 Notebook 运行本地服务器，以便您与 Web 浏览器进行交互。

> 有名为 notebook 和 jupyter 的 conda 软件包。notebook 软件包是经典的 Jupyter Notebook 应用程序。较大的 jupyter 软件包包含 Jupyter Notebook、Qt 控制台和 IPython 内核。

## The Modular Approach

modular 方法将每个 conda 环境链接回在安装 Anaconda 时加载到 base 环境中的 Notebook 软件包。这种方法资源利用率高，可让您轻松保持 Notebook 软件包为最新版本，并可让您从同一个 Notebook 中查看和选择不同的环境。

您可以将 modular 方法与 Navigator 或 CLI 一起使用。为简单起见，让我们使用 CLI。打开 Windows 中的 Anaconda Prompt 或 macOS 或 Linux 中的终端，并输入以下内容以创建名为 my_jupe_env 的新环境：

```
conda create --name my_jupe_env
```




提示接受安装时输入 y。接下来，激活新环境：

```
conda activate my_jupe_env
```

要将此环境与 base 环境中的 Jupyter Notebook 安装关联，请使用以下命令：

```
conda install ipykernel
```

因为我们使用的是 ipykernel 包，因此无需在环境中显式安装 Python。但是，如果您确实需要在项目中使用特定版本的 Python，则需要在环境中安装它。

现在，取消激活 my_jupe_env，这将返回 base，然后安装 nb_conda_kernels 包（您只需执行一次此操作）：

```
conda deactivate
conda install nb_conda_kernels
```

nb_conda_kernels 包使环境中的 Jupyter 实例能够自动识别任何已安装 ipykernel 包的其他环境。正是 base 环境中的 nb_conda_kernels 与其他 conda 环境中的 ipykernel 的这种组合，才让您可以使用单个 Jupyter Notebook 安装。

要从 base 启动 Notebook，您需要输入：

```
jupyter notebook
```

这将在您的计算机上启动一个本地 Web 服务器，显示 Jupyter 仪表板。由于它在本地运行，因此您不需要活动的互联网连接。但是，您需要保持提示符窗口或终端打开，因为它正在为 Notebook 运行本地服务器，以便您与 Web 浏览器交互。

## 您的第一个 Jupyter Notebook

首先，让我们通过一个示例进行学习。在此示例中，我们将使用笔记本总结黄石国家公园著名的老忠实间歇泉的喷发周期。我们将加载一些数据，准备数据，绘制图表，然后添加一张装饰图片。

如果您在前面的部分中启动了 Notebook，则浏览器打开了类似图 5-2 的仪表板页面。现在使用页面右上角的退出按钮将其关闭，然后关闭浏览器标签页。如果 Navigator 已打开，请选择 文件 ▸ 退出 将其关闭。

![](img/3b0a354c7b79ca72ad906e36596b24ff_131_0.png)

图 5-2：启动 Jupyter Notebook 时，Jupyter 仪表板将出现在您的浏览器中。

今后，我们将使用前一节中描述的模块化方法，因此如果您尚未安装，请务必在 base 环境中安装 nb_conda_kernels 包。要使用 CLI 执行此操作，请打开 Anaconda Prompt (Windows) 或终端 (macOS 或 Linux)，然后激活 base：

```
conda activate base
```

然后输入以下内容：

```
conda install nb_conda_kernels
```

notebook 包随 Anaconda 一起提供，因此它已在 base 环境中。

## 创建专用项目文件夹

Jupyter 笔记本保存到启动应用程序的文件夹中。这意味着笔记本倾向于在您的主目录或用户目录中累积。此外，Anaconda 使用专用文件夹来跟踪您安装的包和 conda 环境（参见第 2 章）。虽然 Anaconda 旨在与这种结构无缝协作并帮助您浏览它，但并非所有人都希望项目文件散布在目录树中。如前一章所讨论的，将所有项目文件保存在单个文件夹中有多种好处。

对于此项目，让我们将 conda 环境和 Jupyter 笔记本存储在名为 my_nb_proj 的文件夹中，即“我的笔记本项目”的缩写。我将在 Windows 的用户目录中创建它，并建议您在系统中使用类似的位置。虽然您可以通过 Anaconda Navigator 执行此操作，但命令行更简洁，因此我们今后将使用命令行。

要为项目创建目录，请打开 Anaconda Prompt (Windows) 或终端 (macOS 或 Linux)，然后输入以下内容（使用您自己的目录路径）：

```
mkdir C:\Users\hanna\my_nb_proj
mkdir C:\Users\hanna\my_nb_proj\notebooks
mkdir C:\Users\hanna\my_nb_proj\data
```

这将创建一个包含 notebooks 和 data 子目录的 my_nb_proj 目录。接下来，在项目目录中创建名为 my_nb_proj_env 的 conda 环境，激活它，并安装一些库（根据需要替换您自己的路径）：

```
conda create --prefix C:\Users\hanna\my_nb_proj\my_nb_proj_env
conda activate C:\Users\hanna\my_nb_proj\my_nb_proj_env
conda install ipykernel pandas seaborn
```

如前所述，ipykernel 包允许您在 base 环境中使用 Jupyter Notebook 应用程序。pandas 包是 Python 的主要数据分析库，seaborn 是一个包含一些有用数据集的绘图库。（我们将在书中稍后更详细地介绍这些库。）

此时，您的项目目录结构应如图 5-3 所示。当然，对于实际项目，您可能会包含用于特定类型数据、非笔记本脚本、杂项等的其他文件夹。

![](img/3b0a354c7b79ca72ad906e36596b24ff_132_0.png)

图 5-3：my_nb_proj 的目录结构

Jupyter Notebook 倾向于保存到其当前目录。第一次保存文件时，最好从该文件夹内启动 Notebook。之后，您可以从任何位置启动 Notebook 并仍然访问该文件。要在新的 notebooks 文件夹中启动 Notebook，请先激活 base 环境（Jupyter Notebook 已安装在此环境中），然后使用 cd 命令更改目录：

```
conda activate base
cd C:\Users\hanna\my_nb_proj\notebooks
```

因为此文件夹已在我的用户目录中，我也可以使用相对路径：

```
cd my_nb_proj\notebooks
```

要启动 Notebook，请输入：

```
jupyter notebook
```

现在您应该在浏览器中看到 Jupyter 仪表板。

## 浏览 Notebook 仪表板和用户界面

Jupyter Notebook 仪表板（也称为 _主页_）打开一个直观的文件资源管理器标签页（参见图 5-4）。该标签页显示您启动 Notebook 的目录（称为 _当前目录_）中的笔记本文档和其他文件。单击文件或文件夹时，您会看到复制、重命名、删除等标准选项。仪表板还可帮助您创建新笔记本、退出应用程序，以及管理当前运行的 Jupyter 进程和用于并行处理的集群。

因为我们从空的 notebooks 文件夹启动了 Notebook，所以不可见任何文件或文件夹。让我们通过创建新笔记本来解决这个问题。首先，单击文件 标签页右上角的 **新** 按钮以打开下拉菜单，如图 5-4 所示。

![](img/3b0a354c7b79ca72ad906e36596b24ff_133_0.png)

图 5-4：从 Jupyter 仪表板新菜单中选择内核

菜单提供了您创建的各种 conda 环境中的内核选择，包括默认 envs 文件夹中不存在的环境。这要归功于 base 中安装的 nb_conda_kernels 包以及每个环境中安装的 ipykernel 包。在列表底部，您还有其他选择，包括创建新文本文件、文件夹或终端。

要激活 my_nb_proj 环境中的内核，请从列表中选择 Python [conda env:my_nb_proj_env]。这将打开笔记本的用户界面 (UI)。笔记本 UI 是您交互式构建笔记本文档的地方。其主要组件是菜单栏、工具栏和单元格（图 5-5）。我鼓励您通过单击菜单中的 帮助 ▶ 用户界面导览 快速交互式浏览这些模块。

![](img/3b0a354c7b79ca72ad906e36596b24ff_134_0.png)

图 5-5：笔记本用户界面

在菜单栏右侧，您将看到活动内核和 conda 环境 (Python [conda env:my_nb_proj_env])。如果这不是您期望的名称，则您正在使用不同环境中的包，这些包可能不包含您需要的包或其正确版本。

Jupyter Notebook 的模块化特性是其成功的关键。它由称为单元格的块构成，这些块可以包含代码或“文本”（例如标题、项目符号列表、图像和超链接）。代码单元格可以独立运行或一次性全部运行，每个单元格都有自己的输出区域。这样，您可以将计算问题分解为多个部分，并将相关想法组织到单元格中。当单元格（或多个单元格）正常工作后，您可以继续。这对于交互式探索非常方便，并且对于每次会话只需运行一次的长时间运行进程尤其有用。

## 为笔记本命名

让我们通过主动创建笔记本来了解 UI 组件和工作流程。首先，单击菜单栏上方的未命名，在文本框中输入 间歇泉，然后单击重命名以给新笔记本命名（图 5-6）。




![](img/3b0a354c7b79ca72ad906e36596b24ff_135_0.png)

图 5-6：重命名笔记本

此时，您应该会在项目的 notebooks 文件夹中看到新出现的文件和文件夹。geyser.ipynb 文件是笔记本文档。这只是一个保存为 .ipynb 扩展名的普通文本 JSON 文件。.ipynb_checkpoints 文件夹包含 geyser-checkpoint.ipynb 文件，可让您将笔记本恢复到先前版本。

您还会在仪表板中看到笔记本文件（图 5-7）。如果单击其名称旁边的框，将启动一个菜单栏，其中包含用于处理文件的选项，例如移动、重命名和删除它（“垃圾桶”图标）。

![](img/3b0a354c7b79ca72ad906e36596b24ff_135_1.png)

图 5-7：启用文件操作菜单的 Jupyter 仪表板

将来要打开 geyser 笔记本，只需在仪表板中单击文件名即可。“书本”图标将变为绿色，以指示正在运行的笔记本，并且可以使用文件名上方的下拉菜单来筛选所有正在运行的笔记本。请注意，您无法访问仪表板中显示的目录树根目录之外（上方）的笔记本文件。根目录是启动 Notebook 时所在的目录。

## 使用 Markdown 单元格添加文本

现在，让我们为笔记本提供一个描述性标题，以便让人们了解它的内容并引用地yser数据的来源。单击左侧标记为 In [ : ] 的第一个单元格。接下来，在工具栏上，将单元格类型从 Code 更改为 Markdown，如图 5-8 所示。

![](img/3b0a354c7b79ca72ad906e36596b24ff_136_0.png)

Markdown (https://daringfireball.net/projects/markdown/) 是 HTML 标记语言的超集，可让您向笔记本添加解释性文本。您可以以多种方式设置此文本的样式，包括文本大小、粗体、斜体和删除线。您可以更改颜色、使用样式表、创建列表并添加超链接。您甚至可以将图像和视频拖放到 Markdown 单元格中。

表 5-1 列出了常用的 Markdown 样式。为全大写单词插入您自己的文本。要查看更多样式，请在 https://jupyter-notebook.readthedocs.io/ 中搜索“Markdown cells”。

| 样式语法 | 描述 |
| :--- | :--- |
| # YOUR TEXT | 标题大小：#（最大）=> ######（最小） |
| **YOUR TEXT** | 使文本 **粗体** |
| *YOUR TEXT* | 使文本 *斜体* |
| ~~YOUR TEXT~~ | 删除线文本 |
| - YOUR TEXT | 创建项目符号列表（也接受 + 和 *） |
| <span style="color:red">YOUR TEXT</span> | 将文本更改为指定颜色（在 JupyterLab 中） |
| [Text](URL) | 插入指向网站 URL 的超链接 |
| ![title](FILENAME) ![title](URL) | 使用文件名或 URL 地址插入图像。您也可以将图像拖放到单元格中。 |

> **注意**
> 样式菜单中的标题选项已弃用，不再有效。Notebook 会将您引导至 Markdown 选项以创建标题。

要为笔记本创建标题，请单击单元格并输入以下内容：

```
## Old Faithful geyser eruption dataset
### Weisberg (2005) in *Applied Linear Regression*
```

请务必在井号后包含一个空格。您的单元格应如图 5-9 所示。

![](img/3b0a354c7b79ca72ad906e36596b24ff_137_0.png)

图 5-9：使用 Markdown 单元格创建标题

要运行单元格，请单击工具栏上的“运行”按钮，或在键盘上按 SHIFT-ENTER。您的单元格应如图 5-10 所示。请注意，“应用线性回归”以斜体显示。要返回并再次编辑单元格，只需双击它即可。

![](img/3b0a354c7b79ca72ad906e36596b24ff_137_1.png)

图 5-10：格式化后的标题

> **注意**
> SHIFT-ENTER 执行单元格并将光标移至下一个单元格（如有必要，会创建新单元格）。CTRL-ENTER 执行当前单元格但不会移至下一个单元格。

## 使用代码单元格添加代码和绘图

Notebook 支持浏览器内代码编辑，并包含 Spyder 中的功能，例如自动语法高亮、缩进和制表符补全/内省。换句话说，您可以从浏览器执行代码，并在笔记本内的专用输出单元格中查看计算输出，包括图表和图像。

要开始编码，请单击新代码单元格并输入以下内容：

```
%matplotlib inline
import pandas as pd
```

```
import seaborn as sns
df = sns.load_dataset("geyser") # Times are in minutes.
display(df.head())
df = df.rename(columns={'kind': 'eruption_cycle'})
```

这次，请使用 CTRL-ENTER 运行单元格。您可能已经注意到，这与 Jupyter Qt 控制台正好相反，在 Jupyter Qt 控制台中，您按 ENTER 执行代码，并使用 CTRL-ENTER 添加多行而不执行。

要以另一种方式添加单元格，请从菜单栏单击 Insert > Insert Cell Below。单击此新单元格，输入并运行以下代码以制作“小提琴图”：

```
sns.violinplot(x='df.eruption_cycle', y=df.duration, inner=None);
```

行末的分号可防止 Notebook 显示有关绘图对象的 *文本的* 信息。您的笔记本现在应如图 5-11 所示。

![](img/3b0a354c7b79ca72ad906e36596b24ff_138_0.png)

图 5-11：带有内联图表的 geyser.ipynb 笔记本

刚刚发生了一件重要的事情。在第一个单元格中，您导入了软件包，将 seaborn “geysers” 数据集加载为 pandas DataFrame，查看了 DataFrame 的前五行 (df.head())，然后将其中一列的名称更改为更有意义的名称。在第二个单元格中，您绘制了 DataFrame。

关键在于，您将（可能）耗时的数据加载和准备步骤隔离在各自的单元格中。如果在第一个单元格（标记为 In [1]）中导入软件包并加载数据集，则您可以在后续单元格中自由“玩弄”数据。无需在每次执行时等待数据加载。您在 Spyder 中见过类似的单元格方法（参见第 81 页的“定义代码单元格”）。

值得注意的是，您使用了魔法命令在笔记本内绘制 Matplotlib 图表（您不需要显式导入 Matplotlib 库，因为它是 seaborn 的依赖项）。您还可以通过使用 %matplotlib notebook 为图表添加简单的交互性，尽管这可能会减慢渲染速度。魔法命令最初在第 3 章中介绍。

要查看魔法命令列表（包括单元格魔法命令），请在单元格中运行 %lsmagic。单元格魔法命令由两个百分号 ( %%) 引导。

图表本身显示，老忠实泉有短喷发周期和长喷发周期。您等待的时间越长，喷发持续的时间就越长，因此作为游客，您的耐心会得到回报。

## 使用输出单元格

默认情况下，Notebook 仅显示代码单元格中最后一条命令的输出。视情况而定，您可以通过使用 print() 或 display() 函数来绕过此限制。在上一节中，我们使用 display() 显示了 DataFrame 的头部（前几行）。将多个命令用逗号分隔并放在同一行上也可行。或者，您可以在笔记本开头导入 IPython InteractiveShell 并将其交互性选项设置为“all”：

```
```python
from IPython.core.interactiveshell import InteractiveShell
InteractiveShell.ast_node_interactivity = "all"
```
```

除“all”之外，其他 InteractiveShell 选项包括 none、last、last_expr 和 last_expr_or_assign（其中“expr”代表“expression”，“assign”代表“assignment”）。

要更好地控制输出单元格，请使用单元格菜单（图 5-12）。当前输出和所有输出选项分别允许您隐藏输出、清除输出、为单个单元格或整个笔记本启用或切换滚动。

![](img/3b0a354c7b79ca72ad906e36596b24ff_140_0.png)

图 5-12：切换滚动选项为输出单元格添加滚动条

如果您显示的对象对于输出单元格来说太大，则滚动选项很有帮助。图 5-12 在 geyser 笔记本中显示了完整的 DataFrame（使用 display()），开启滚动条后，您可以查看 DataFrame 的最后几行。

## 使用 Markdown 单元格添加图像

要完成笔记本，让我们添加 Jim Peaco 拍摄的老忠实泉航拍图，该图可从国家公园管理局图片库获取。插入一个新单元格并将其类型更改为 Markdown。输入并运行以下代码，该代码引用图像的网络地址。

```
![title](https://www.nps.gov/ogallala/GetAsset/393757C9-1D08-B71B-0BEF06BE19C760D40/proxy/hires)
```




假设您已建立活动的互联网连接，这将生成图 5-13 中的输出。

```
In [2]: sns.violinplot(x='eruption_cycle', y='yf.duration', inner=None);
```

![](img/3b0a354c7b79ca72ad906e36596b24ff_141_0.png)

![](img/3b0a354c7b79ca72ad906e36596b24ff_141_1.png)

图 5-13：带有国家公园管理局老忠实泉图像的笔记本下半部分

如果您想控制图像的大小，请使用此命令：

```
<img src="https://www.nps.gov/npgallery/GetAsset/393757C9-10D8-871B-0BEF06BE19C76D40/proxy/hires?width=750">
```

如果您不想担心链接失效、网络连接不可靠或跟踪外部文件，可以通过菜单栏的 Edit > Insert Image、从剪贴板粘贴，或将图像拖放到 Markdown 单元格中，将图像嵌入到笔记本中。嵌入式图像使您的笔记本更便于携带，但缺点是会增加文件大小，并使代码修改变得不那么友好。

Markdown 单元格（以及笔记本本身）使在格式化文档中包含代码、公式和图形变得容易。事实上，许多在线文章（例如 Medium 和 Towards Data Science 上的文章）都是使用 Jupyter Notebook 创建的。

## 保存笔记本

笔记本会在设定的时间段后自动保存，通常为 120 秒。您可以通过在单元格中运行 %autosave n 魔法命令来覆盖此设置，其中 n 是秒数，n = 0 禁用自动保存。这仅适用于单个笔记本和当前会话。每次打开笔记本时，您都需要运行包含魔法命令的单元格才能使其生效。有关如何为所有笔记本全局更改自动保存设置的说明，请在线搜索 autosavetime Jupyter 扩展（我们将在本章后面介绍如何使用扩展）。

随时手动保存笔记本，可以使用工具栏上的保存图标、键盘快捷键 CTRL-S，或菜单栏中的 File > Save and Checkpoint。

每次手动保存笔记本时，都会在与初始 .ipynb 文件位于同一文件夹中的名为 .ipynb_checkpoints 的文件夹里创建一个检查点文件。您可以通过菜单中的 File > Revert to Checkpoint，然后单击最后一个检查点的日期戳，将笔记本重置为检查点版本。

检查点很重要，因为自动保存仅更新 .ipynb 文件。这样您可以在一段时间内安全地工作而无需手动保存。如果您发现自己走错了路或犯了一些错误，您随时可以使用检查点文件恢复到较早的副本。

## 关闭笔记本

要正确关闭笔记本，请从菜单栏选择 File > Close and Halt。接下来，在控制面板中，按 Quit 按钮，然后关闭窗口。

如果您登录到另一台服务器（而非本地工作），您会希望使用笔记本右上角或 Jupyter 控制面板右上角的 Logout 按钮登出。

## 获取帮助

Help 菜单虽然非常直观，但仍值得一提。除了笔记本界面导览和文档外，它还提供了指向 Python、NumPy、pandas、Matplotlib 等许多有用库文档的便捷链接（图 5-14）。

![](img/3b0a354c7b79ca72ad906e36596b24ff_143_0.png)

图 5-14：Help 菜单

## 键盘快捷键

您还可以调出命令模式和编辑模式的键盘快捷键列表。您可能已经注意到，单元格边框最初是蓝色的，当您单击该单元格内部时会切换为绿色。蓝色单元格表示您处于命令模式；绿色单元格表示编辑模式。

在命令模式下，整个笔记本被选中。在编辑模式下，焦点在单个单元格上。虽然存在一些重叠，但命令模式的键盘快捷键（表 5-2）可帮助您操作单元格，而编辑模式的快捷键（表 5-3）可帮助您处理单元格中的文本。

## 表 5-2：选定的命令模式键盘快捷键

| Shortcut | Description |
| :--- | :--- |
| H | 显示所有键盘快捷键 |
| ENTER | 进入单元格编辑模式 |
| SHIFT+ENTER | 运行单元格并选择下方单元格 |
| CTRL+ENTER | 运行选定的单元格 |
| F | 查找和替换 |
| Y | 将单元格模式更改为代码 |
| M | 将单元格模式更改为 Markdown |
| 1 through 6 | 将单元格更改为标题模式（1 = 最大；6 = 最小） |
| UP | 选择上方单元格 |
| DOWN | 选择下方单元格 |
| A | 在上方插入单元格 |
| B | 在下方插入单元格 |
| X | 剪切选定的单元格 |
| C | 复制选定的单元格 |
| V | 在下方粘贴单元格 |
| SHIFT+V | 在上方粘贴单元格 |
| D, D | 删除选定的单元格 |
| Z | 撤销单元格删除 |
| SHIFT+M | 合并选定的单元格，或如果只选中一个，则将当前单元格与下方单元格合并 |
| S (or CTRL+S) | 保存和检查点 |
| L | 切换行号 |
| O | 切换选定单元格的输出 |
| I, I | 中断内核 |
| SPACE | 向下滚动笔记本 |
| SHIFT+SPACE | 向上滚动笔记本 |

## 表 5-3：选定的编辑模式键盘快捷键

| Shortcut | Description |
|---|---|
| CTRL+M (or ESC) | 进入命令模式 |
| UP | 光标向上移动 |
| DOWN | 光标向下移动 |
| CTRL+UP | 转到单元格开头 |
| CTRL+DOWN | 转到单元格末尾 |
| CTRL+LEFT | 向左移动一个单词 |
| CTRL+RIGHT | 向右移动一个单词 |
| CTRL+] | 缩进 |
| CTRL+[ | 取消缩进 |
| CTRL+/ | 切换注释 |
| CTRL+D | 删除整行 |
| CTRL+A | 全选 |
| CTRL+Z | 撤销 |
| CTRL+Y | 重做 |
| CTRL+BACKSPACE | 删除前一个单词 |
| CTRL+DELETE | 删除后一个单词 |
| SHIFT+ENTER | 运行单元格并选择下方 |
| CTRL+ENTER | 运行选定的单元格 |
| CTRL+SHIFT-hyphen | 在光标处拆分单元格 |
| INSERT | 切换覆盖标志 |
| CTRL+S | 保存和检查点 |

要查看可用快捷键的完整列表，请单击 Help > Keyboard Shortcuts，或在命令模式下按键盘上的 H。如果这些快捷键不够用，您可以使用 Notebook 应用程序本身中的 Edit keyboard Shortcuts 项来自定义命令模式快捷键。一个对话框将指导您完成添加自定义键盘快捷键的过程。之后，从 Notebook 内部设置的键盘快捷键集将保存到您的配置文件中。

## 命令面板

您可以将光标悬停在工具栏上的项目上（图 5-5）以揭示其用途。这些都很直观，除了命令面板图标（形状像键盘）可能除外。

在 Jupyter Notebook 和 JupyterLab 中，所有用户操作都通过集中式命令系统处理。这些包括菜单栏、上下文菜单、键盘快捷键等。为方便起见，命令面板提供了一种基于键盘的方式来搜索和运行这些命令（图 5-15）。

![](img/3b0a354c7b79ca72ad906e36596b24ff_145_0.png)

您也可以在命令模式下使用 P，在编辑模式下使用 CTRL-SHIFT-P 打开命令面板。要退出命令面板，请按 ESC 键。

## 使用笔记本扩展

您可以通过使用用 JavaScript 编写的扩展来扩展 Notebook 环境的功能。这些模块（称为 `nbextensions`）基本上是附加组件或插件，可执行诸如代码自动补全、隐藏代码单元格、拼写检查 Markdown 单元格、创建目录、打开用于隔离实验的“scratchpad”单元格等操作。您也可以编写自己的自定义扩展。要查看可用扩展的完整列表，请访问 https://jupyter-contrib-nbextensions.readthedocs.io/en/latest/nbextensions.html。

> **注意** 经典 Notebook 扩展不适用于 JupyterLab 版本，后者有自己的一组扩展。您可以在下一章中阅读有关这些扩展的内容。

## 安装扩展

`jupyter_contrib_nbextensions` 包是社区贡献的 nbextensions 集合。要在浏览器中本地加载这些扩展，您需要将其安装在 `base` 环境中（如果您使用模块化方法）或项目环境中（如果您使用简单方法）。例如，要使用 CLI 在 `base` 中安装，请先使用此命令激活环境：

```
conda activate base
```

然后，输入以下内容：

```
conda install -c conda-forge jupyter_contrib_nbextensions
```

最后，将 JavaScript 和 CSS 文件安装到 Notebook 可以找到的位置：

```
jupyter contrib nbextension install --user
```

CSS（层叠样式表的缩写）描述了笔记本中 HTML 元素的显示方式。`--user` 标志安装到用户主目录的 Jupyter 目录中。或者，使用 `--system` 标志将安装到系统范围的 Jupyter 目录中。确认安装后，重新启动笔记本服务器。

## 启用扩展

您现在应该在 Jupyter 主页上有一个 Nbextensions 选项卡，其中包含可选择的 nbextensions 列表，如图 5-16 所示。




![](img/3b0a354c7b79ca72ad906e36596b24ff_147_0.png)

图 5-16：Jupyter 控制面板上的全新 Nbextensions 选项卡（显示已截断）

单击扩展名称将启动其 README 文件。例如，如果您单击 Tree Filter nbextension 并向下滚动，您将看到它的功能描述以及如何使用它的演示（图 5-17）。

![](img/3b0a354c7b79ca72ad906e36596b24ff_147_1.png)

图 5-17：单击 nbextension 名称将启动其描述性 README 文件。

单击扩展旁边的复选框可启用该扩展。您也可以从 CLI 启用和禁用 nbextensions（其中 <extension_name> 表示扩展的名称）：

```
jupyter nbextension enable <extension_name>
```

和：

```
jupyter nbextension disable <extension_name>
```

要了解有关 jupyter_contrib_nbextension 包的更多信息，请访问 https://jupyter-contrib-nbextensions.readthedocs.io/。要查找最新的扩展，请在线搜索“useful Jupyter Notebook extensions。”

## 使用小部件

小部件（即“Windows 小工具”的缩写）是滑块、单选按钮、下拉菜单、复选框等交互式对象。小部件可让您为笔记本构建 GUI，从而更轻松地探索数据、设置模拟、接受用户输入等等。

在本节中，我们将使用 ipywidgets 扩展来创建小部件。

图 5-18 显示了一些示例。要查看小部件的完整列表及其可配置参数，请访问 https://ipywidgets.readthedocs.io/en/stable/examples/Widget%20List.html 的文档。

![](img/3b0a354c7b79ca72ad906e36596b24ff_148_0.png)

这里不会介绍每种类型的小部件，但我们会介绍足够多的内容，让您有信心独立探索。

## 安装 ipywidgets

ipywidgets 扩展可以像任何包一样安装。以下说明将使用 CLI，但您可以使用 Navigator GUI 轻松复制它们。

如果您使用的是 naive 方法（即笔记本包安装在 conda 环境中），请打开 Anaconda Prompt（Windows）或终端（macOS 和 Linux），激活目标环境，然后输入以下内容：

```
conda install -c conda-forge ipywidgets
```

如果您使用的是 modular 方法（即 Jupyter Notebook 和 IPython 内核安装在不同的环境中），您还需要在包含 Jupyter Notebook 服务器的环境中安装 `widgetsnbextension` 包。widgetsnbextension 包将经典 Jupyter Notebook 配置为显示和使用小部件。现在让我们为 `base` 和 `my_nb_proj_env` 环境执行此操作（您需要替换为 `my_nb_proj_env` 的路径）：

```
conda install -n base -c conda-forge widgetsnbextension
conda install -p C:\Users\hanna\my_nb_proj\my_nb_proj_env -c conda-forge ipywidgets
```

安装 ipywidgets 包后，您可以手动或使用 interact 或 interactive 类轻松创建小部件。

## 使用 Interact 创建小部件

`ipywidgets.interact` 类可帮助您生成用于探索和交互数据的小部件。让我们在新笔记本中试用一下。

打开 Anaconda Prompt（Windows）或终端（macOS 或 Linux）。您应该处于 `base` 环境中（如果不是，请输入 `conda activate base`）。因为我们要保存新笔记本，所以在启动 Jupyter Notebook 之前，请导航到 `my_nb_proj/notebooks` 目录：

```
cd C:\Users\hanna\my_nb_proj\notebooks
jupyter notebook
```

从 Jupyter 控制面板中，选择 **新建 > Python [conda env:my_nb_proj_env]**。当无标题笔记本出现在浏览器中时，重命名 `untitled.ipynb` 并保存。

在第一个单元格中，输入并运行以下代码：

```
import numpy as np
import matplotlib.pyplot as plt
from ipywidgets import interact

x = np.linspace(0, 6)

def sine_wave(w=1.0):
    plt.plot(x, np.sin(w * x))
    plt.show()

interact(sine_wave);
```

使用此代码，您将导入 NumPy、Matplotlib 和来自 ipywidgets 的 interact 类 1。然后，您使用 NumPy 的 linspace() 方法返回指定区间（0–6）上均匀间距数字的数组，并将其分配给 x 变量（有关 NumPy 的详细信息，请参见第 18 章）。接下来，您定义一个短函数，将 x 值乘以名为 w 的标量乘以 x 的正弦值并绘制结果。最后，您调用 interact() 并将其传递给 sine_wave() 函数 2。这将生成图 5-19 所示的滑块小部件。滑动控制旋钮将重新定义 w 的值，并自动调用 sine_wave() 函数以更新图表。

![](img/3b0a354c7b79ca72ad906e36596b24ff_150_0.png)

图 5-19：交互式更改滑块会更新正弦波图表。

请注意，您不需要指定滑块小部件。Ipywidgets 检测到我们将浮点值（w=1.0）传递给了 sine_wave() 函数，并知道要使用浮点滑块。如果我们传递了整数，它将创建整数滑块。

您还可以将 interact() 用作 Python 装饰器。我们在第 13 章中介绍了装饰器；这些是用于增强另一个函数行为的函数。要将 interact() 用作装饰器，请在小部件笔记本底部插入一个新单元格并运行以下代码：

```
@interact(w=1.0)
def sine_wave(w):
    plt.plot(x, np.sin(w * x))
    plt.show()
```

必须运行前一个单元格才能使此操作生效，因为我们没有重新导入库或重新分配 x 值。当您运行当前单元格时，装饰器 3 会为您调用正弦波函数。

在这些示例中，interact() 会在您移动滑块时尝试更新图表，有时会在显示中引入延迟。要防止 interact() 立即更新，您可以改为从 ipywidgets 导入 interact_manual() 方法，并使用它来调用 sine_wave() 函数。在这种情况下，图表将在您停止移动滑块并单击“运行 Interact”按钮后才会更新（图 5-20）。

![](img/3b0a354c7b79ca72ad906e36596b24ff_151_0.png)

图 5-20：interact_manual() 方法生成一个用于手动运行 interact 的按钮。

如您所见，interact 根据输入确定要生成的小部件类型。如果您传递布尔值（例如 x=True），它将生成复选框。字符串（例如 x='hello, World!'）将生成文本框。传递列表或字典将生成下拉菜单。例如，在小部件笔记本底部插入一个新单元格并运行以下代码：

```
def languages(descriptor):
    return descriptor

options = {'The King': 'Python', 'Not bad': 'Julia', 'Up and Coming': 'Go'}
interact(languages, descriptor=options);
```

您应该得到图 5-21 所示的输出。

![](img/3b0a354c7b79ca72ad906e36596b24ff_151_1.png)

图 5-21：interact 生成的下拉菜单

interact 类抽象掉了许多决策，因此易于使用。要获得更多控制权，您可能需要尝试 interactive 类或手动生成小部件。

## 使用 Interactive 创建小部件

ipywidgets.interactive 类可让您访问绑定到小部件的信息，例如其关键字参数和结果。与 interact() 不同，您需要使用 display() 方法显式地在屏幕上显示小部件。

让我们看一个示例。在小部件笔记本底部插入一个新单元格并输入以下代码：

```
from ipywidgets import interactive

def my_function(x):
    return x

widget = interactive(my_function, x=5)
display(widget)
```

运行单元格并将滑块移动到值 8。现在，在下方插入一个单元格并运行此代码：

```
print(widget.result)
```

输出应为 8。这样您就可以在后续代码中使用小部件的结果，而不仅仅是查看结果。

## 手动创建小部件

interact 和 interactive 类使创建小部件几乎自动化。但是，如果您想对过程有更多控制权，可以通过指定想要的小部件来“手动”创建它们。您将能够定义布局和样式、命名小部件、将它们链接在一起、获取事件等等。

让我们通过一个示例来练习。首先，在 widgets.ipynb 笔记本底部插入一个新单元格，然后运行此代码：

```
import ipywidgets as widgets

slider = widgets.IntSlider(value=0,
    min=0,
    max=20,
    step=2,
    description='A Slider',
    orientation='horizontal')

display(slider)
```

这将生成图 5-22 所示的整数滑块条。

![](img/3b0a354c7b79ca72ad906e36596b24ff_152_0.png)

图 5-22：命名的整数滑块条

通过直接构建小部件，您可以指定其他参数，例如显示名称（description）和方向（水平或垂直）。要查看所有可用参数，请在当前单元格中添加 display(slider.keys)，或在新单元格中运行 slider.keys。示例用例可在前面引用的文档链接中找到。





单独一个滑块控件没什么用，但配合交互式类，你可以访问滑块值，在此例中通过 .value 属性。在新单元格中运行此代码：

```
print(f"Slider value = {slider.value}")
```

这应产生以下输出：

```
Slider value = 0
```

## 处理事件

用户与小部件交互时会创建一个事件。例如，当你按下按钮小部件时会发生点击事件。处理事件时，你告诉程序如何处理结果。这通常涉及编写“事件处理程序”函数。

要捕获输出并确保其显示，必须将其发送到 Output 小部件，或将要显示的信息放入 HTML 小部件。让我们看一个输出示例。

在小部件笔记本底部插入一个新单元格，然后运行以下内容：

```
import ipywidgets as widgets
from IPython.display import clear_output

button1 = widgets.Button(description='Python')
button2 = widgets.Button(description='Go')
button3 = widgets.Button(description='Rust')

output = widgets.Output()

print("Pick your favorite language:")
display(button1, button2, button3, output)

def event_handler(button):
    with output:
        clear_output()
        print("Your favorite language is {}.".format(button.description))

button1.on_click(event_handler)
button2.on_click(event_handler)
button3.on_click(event_handler)
```

这将产生图 5-23 中的输出。点击按钮会打印出按钮的描述（名称）。

![](img/3b0a354c7b79ca72ad906e36596b24ff_154_0.png)

图 5-23：处理按钮点击事件

每次点击按钮时，输出都会留在输出单元格中，因此请从 IPython 导入 clear_output() 方法。该方法可让你在每次点击按钮时重新开始。接下来，创建三个按钮小部件和一个输出小部件以显示结果。

要处理按钮点击事件，请定义一个名为 event_handler() 的函数，该函数接受按钮对象作为参数。使用输出小部件，首先清除显示以移除任何先前按钮点击的输出，然后打印被点击按钮的名称。最后，对于每个按钮，使用 Button 小部件的 on_click() 方法并将其传递给事件处理程序函数。这将函数绑定到按钮点击事件。

## 自定义小部件

ipywidgets 提供的小部件开箱即用且外观吸引人，但如果需要，你可以对其进行修改。小部件的 Layout 属性可让你控制小部件大小、边框、对齐方式和位置等方面。你还可以将小部件排列成网格模式。

在上一节的事件处理代码示例中，在 button1 变量赋值上方添加以下行，并按此处所示更改按钮代码：

```
layout = widgets.Layout(width='300px', height='50px', border='solid 2px')
button1 = widgets.Button(description='Python', layout=layout)
```

运行单元格，你应该会看到图 5-24 所示的输出。如你所料，px 代表像素。

![](img/3b0a354c7b79ca72ad906e36596b24ff_154_1.png)

图 5-24：Python 按钮（button1）的新布局

方便的是，许多小部件允许你使用预定义样式。在上一示例中，按如下方式更改 button1 赋值，然后运行单元格：

```
button1 = widgets.Button(description='Python', button_style='danger')
```

Python 按钮应变为红色。其他预定义按钮样式选项包括 primary（蓝色）、success（绿色）、info（青色）和 warning（橙色）。

如果需要更多控制，style 属性会暴露与布局无关的小部件样式属性。该属性的属性因小部件而异；你可以使用 keys 属性列出它们。例如，对于上一示例中的 button1，你将运行 button1.style.keys。

假设你想让 Python 按钮变为粉色，这是一种预定义样式中没有的颜色。在这种情况下，你首先将 button1 改回其原始样式，然后使用 style 属性设置其背景颜色：

```
button1 = widgets.Button(description='Python')
button1.style.button_color = 'pink'
```

这些示例只是你可以做的事情的一小部分。要查看更多选项，请访问 https://ipywidgets.readthedocs.io/en/latest/examples/Widget%20Styling.html 上的文档。

## 在其他格式中嵌入小部件

Notebook 菜单栏提供了一个 Widgets 选项，用于将交互式小部件嵌入到静态网页、Sphinx 文档（即熟悉的“Read the Docs”网页）以及 nbviewer Web 应用上的 HTML 转换笔记本中。以下是菜单项：

- **保存笔记本小部件状态** 以当前小部件状态作为元数据保存，允许带有渲染小部件的笔记本文件进行渲染。
- **清除笔记本小部件状态** 删除保存的状态（你需要重新启动内核）。
- **下载小部件状态** 触发下载一个 JSON 文件，其中包含当前使用的所有小部件模型的序列化状态。
- **嵌入小部件** 提供一个包含 HTML 页面的对话框，用于嵌入当前小部件。为支持自定义小部件，它使用 RequireJS 嵌入器。

要了解有关嵌入的更多信息，请访问 https://ipywidgets.readthedocs.io/en/latest/embedding.html#。

## 共享笔记本

科学工作很少是孤立完成的。你需要一种共享笔记本的方法。在某些情况下，你可能希望共享可执行版本；例如，供将要运行和修改笔记本的同事（想想程序员）使用。在其他情况下，你可能希望共享已执行笔记本的静态副本，其中包含所有生成的图表和输出（想想非程序员）。后者可能包括不希望安装 Notebook、处理其数据或包依赖项，或等待长时间运行的笔记本完成的利益相关者。

笔记本以 JSON 格式保存，需要渲染后才能阅读。在以下部分中，我们将讨论一些下载和共享笔记本的方法。

## 使用内核菜单检查和运行笔记本

笔记本的一个问题是单元格可能按非顺序运行，可能被删除，并且无法保证正确的执行顺序容易重复。正如我们在之前关于 Jupyter Qt 控制台和 Spyder 的章节中所见，驻留在内存中的导入和变量赋值可能会引起混淆和意外后果。

因此，在共享你的工作之前，强烈建议你从内核菜单中点击“重启并全部运行”（图 5-25）。如果发生错误，修复第一个错误，重复该命令，然后移到下一个。

![](img/3b0a354c7b79ca72ad906e36596b24ff_156_0.png)

图 5-25：笔记本内核菜单

另一个有用的菜单项是“中断”。这对于长时间运行的笔记本很有用，以防你忘记更改参数或在代码或输入中发现某些错误。

## 下载笔记本

笔记本会自动保存为交互式 *.ipynb 文件。你可以直接将这些文件通过电子邮件发送给使用 Notebook 的同事。或者，File ▶ Download as 命令允许你以多种不同格式保存笔记本（图 5-26）。其中一些格式，例如通过 LaTeX 生成的 PDF，需要安装某些包（如果未安装，不用担心，你会收到一条告知所需内容的错误消息）。更重要的格式包括 HTML 和 Python。

![](img/3b0a354c7b79ca72ad906e36596b24ff_157_0.png)

图 5-26：笔记本文件菜单

Python 选项将你的笔记本保存为下载文件夹中带有 .py 扩展名的文本文件。然后，你可以在控制台或类似 Spyder 的 IDE 中将此文件作为 Python 脚本运行。Markdown 单元格、单元格编号和其他非代码材料会使用 # 符号注释掉。

例如，如果你使用 Python (.py) 下载了上一节中的间歇泉笔记本，你将获得以下脚本：

```
#!/usr/bin/env python
#### coding: utf-8

#### #### Old Faithful geyser eruption dataset
#### ############ (Weisberg (2005) in "Applied Linear Regression")

#### In[1]:
get_ipython().run_line_magic('matplotlib', 'inline')
import pandas as pd
import seaborn as sns

df = sns.load_dataset('geyser') # Times are in minutes.
display(df.head())
df = df.rename(columns={'kind': 'eruption_cycle'})

#### In[2]:
sns.violinplot(x=df.eruption_cycle, y=df.duration, inner=None);

#### ![title](https://www.nps.gov/npgallery/GetAsset/39375C9-1D08-871B-0EF60E81E9C76D40/proxy/hires)
```

如果你在 Spyder 中打开此 geyser.py 文件并运行它，你将看到表格形式的 DataFrame 输出和小提琴图，但看不到标题或 Old Faithful 的图像。





你也可以使用 nbconvert 工具从命令行导出笔记本。此工具已为“下载为”菜单选项提供支持，但在 CLI 中使用（作为 jupyter nbconvert 调用时），你可以使用单个命令方便地将一批笔记本文件转换为另一种格式。要了解更多信息，请访问 https://nbconvert.readthedocs.io/。

以适当格式下载笔记本后，你仍需共享它。电子邮件是一种选择，但对于协作工作，你需要包含所使用的任何外部数据文件。如果笔记本使用第三方软件包，则需要共享环境或 requirements 文件（参见第 2 章），以便与你共享的人可以设置相同的环境。在以下部分中，我们将探讨通过第三方网站共享笔记本的一些便捷方式。

## 通过 GitHub 和 Gist 共享笔记本

部署笔记本的一种简单灵活的方法是将其放入代码仓库。这些网站存储源代码存档，提供版本控制以跟踪更改，并同时具有公共和私有组件。虽然有许多免费主机可供选择，但最流行的是 GitHub。

GitHub, Inc. 是微软的子公司，是一家使用 Git 程序提供软件开发和版本控制的互联网托管服务提供商。Git 允许你将要共享的笔记本存储在计算机上的一个文件夹中，你可以将其视为 _本地_ 仓库。要使此文件夹充当仓库，Git 还会在名为 `.git` 的隐藏文件夹中存储快照（特定时间点版本状态的记录）和元数据。这样它就可以跟踪文件的内容和更改。你还可以包含支持的数据文件和文件夹。

GitHub 网站允许你在线托管这些 Git 仓库的副本，以供共享、执行协作 Git 并提供安全备份。你可以包含一个 `README.md` 文件来描述仓库中的内容。其他用户可以下载你的笔记本以运行和编辑它们。他们可以使用 Git 的版本控制系统上传更改，这确保你的原始工作不会被覆盖。

要查看示例仓库，请访问此链接：https://github.com/rvaughn/Impractical_Python_Projects。请务必向下滚动以查看 README 文件。

你可以从命令行运行 Git，但如果你是新手，或者只是想共享笔记本，我建议使用 GitHub Desktop GUI。Desktop 网站（https://docs.github.com/en/desktop/）将指导你完成设置免费帐户和创建第一个仓库的步骤。此外，快速在线搜索将揭示许多使用 GitHub 的优秀教程。

或者，如果你想要一种快速、简单且轻量级的共享笔记本选项，可以使用 GitHub Gist。Gist 基本上是一种共享文本的工具，由于笔记本以 JSON 格式保存，因此符合条件。当你不需要大型仓库，但仍想获得 Git 版本控制系统时，Gist 是一个简单的解决方案。事实上，gist 是一个 Git 仓库，具有完整的提交历史、差异（diffs）、分支和克隆选项等。

创建 gist 时，你可以选择添加多个文件，但有限制。例如，要添加 Excel 电子表格，需要将其保存为逗号分隔值（CSV）文件。同样，你无法添加图像文件。你也无法添加目录。因此，如果你的项目数据量大，可能需要使用 GitHub Desktop 或命令行中的 Git 创建完整的 GitHub 仓库。

鉴于我们的 geyser.ipynb 笔记本简单且独立，让我们将其添加到 Gist。首先，访问 https://gist.github.com/ 网站。如果你已有 GitHub 帐户，请单击 Gist 横幅右侧的登录（图 5-27）。否则，请单击注册以创建免费帐户。

![](img/3b0a354c7b79ca72ad906e36596b24ff_159_0.png)

图 5-27. GitHub Gist 启动横幅

登录后，单击横幅上的加号（+）（图 5-28）以创建 gist。

![](img/3b0a354c7b79ca72ad906e36596b24ff_159_1.png)

图 5-28. 登录后的 GitHub Gist 横幅

在下一个窗口中，你会看到一个用于添加文本的大型空白区域（图 5-29）。你还会被提示添加带扩展名的文件名。输入 geyser.ipynb，然后在 Gist 描述框中输入 Old Faithful eruption notebook。

![](img/3b0a354c7b79ca72ad906e36596b24ff_159_2.png)

图 5-29. Gist 创建页面

现在进入有趣的部分。在操作系统的文件资源管理器中，找到我们之前构建的 `geyser.ipynb` 文件，并将其拖放到 Gist 创建页面的空白文本框区域中。你应该会看到笔记本的 JSON 文本文件（图 5-30）。

![](img/3b0a354c7b79ca72ad906e36596b24ff_160_0.png)

图 5-30: 将笔记本拖放到 Gist 中的结果

最后，单击右下角绿色按钮上的箭头以查看保存选项。你可以创建私密（秘密）或公共 gist（图 5-31）。使用秘密选项，只有知道你 URL 的人才能查看内容。让我们保密，所以单击 **创建秘密 gist**。

![](img/3b0a354c7b79ca72ad906e36596b24ff_160_1.png)

图 5-31: 创建 gist 的选项

> **注意** 如果有人猜中或意外发现秘密 gist 的 URL，他们将能够查看它。为了更好的安全性，你需要使用 GitHub Desktop 或 Git 创建私有仓库（参见“使用 GitHub Desktop 创建你的第一个仓库” at https://docs.github.com/）。

几秒钟后，你应该会看到笔记本完全呈现为静态 HTML 文件。诸如小提琴图之类的输出仅在保存前执行过笔记本时才会显示。如果你向下滚动，会看到一个用于添加评论的框。如果你滚动到顶部，会看到用于删除或编辑文件等操作的图标，如图 5-32 所示。

到 JSON 格式（图 5-30）。虽然可以编辑此文本并更改笔记本，但我怀疑你不会想这样做。让我们看看其他一些选项。

![](img/3b0a354c7b79ca72ad906e36596b24ff_161_0.png)

图 5-32. 使用 gist 的选项

单击 **下载 ZIP** 按钮，用户可以将你的 gist 下载为计算机上的一个文件夹，在其中可以编辑和运行笔记本。Embed 下拉菜单提供将 gist 嵌入网站（例如博客文章）、复制可共享链接或克隆 gist 的选项。嵌入选项适用于任何支持 JavaScript 的文本字段。在 **下载 ZIP** 按钮左侧，有一个用于将 gist 保存到计算机并在 GitHub Desktop 中使用的图标。

> > **注意** 如果在 GitHub 上共享笔记本的主要目的是协作处理笔记本内容，则在将其添加到仓库之前应清除笔记本中的输出。这将使跟踪代码更改更加容易。要了解更多信息，请访问 https://mg.readthedocs.io/git-jupyter.html。

要查看 Gist 的完整文档，请访问 https://docs.github.com/en/github/writing-on-github/editing-and-sharing-content-with-gists/creating-gists/。还有一个名为 gist4b 的笔记本扩展，用于创建 gists（https://jupyter-contrib-nbextensions.readthedocs.io/en/latest/nbextensions/gist_st/readme.html）。

将笔记本放在仓库中后，你将拥有分发它们的更多选项。让我们看看一些最流行的选项。

## 通过 Jupyter Notebook Viewer 共享笔记本

Jupyter nbviewer（即 Notebook Viewer）是一项用于在线呈现 GitHub 托管笔记本的免费服务。当 GitHub 呈现引擎遇到困难时（例如处理大型笔记本、使用移动设备或使用某些基于 JavaScript 的库时），它非常有用。同事和利益相关者可以使用 nbviewer 查看输入和输出，但要执行代码，他们必须将笔记本下载到本地 Jupyter 安装中。

要使用 nbviewer，只需启动网站（https://nbviewer.jupyter.org/）并将笔记本的 URL 粘贴到文本框中（图 5-33）。这会将笔记本呈现为静态 HTML 网页，并为你提供一个可共享给他人的该页面的稳定链接。只要 GitHub 仓库中笔记本的位置不变，此链接将保持有效。





![](img/3b0a354c7b79ca72ad906e36596b24ff_162_0.png)

图 5-33: nbviewer Web 应用程序

该应用程序还支持浏览笔记本集合，并以其他格式（如幻灯片和脚本）呈现笔记本。要共享多个笔记本，首先将它们全部放在同一个仓库中。然后，将 nbviewer 指向仓库地址，它将自动为用户创建可导航的索引。

您可以使用上一节中创建的 Gist 来测试 nbviewer。只需使用“嵌入”菜单或剪贴板图标（参见图 5-32）复制链接，然后将其粘贴到 nbviewer 中即可。

## 通过 Binder 共享笔记本

Binder (https://mybinder.org) 是一个专为与 GitHub 等公共仓库配合使用而设计的免费网站。Binder 允许您通过构建仓库的 Docker 镜像来运行存储在这些静态仓库中的笔记本。Docker 镜像是文件系统和参数的组合（参见 https://www.docker.com/）。当您通过 URL 共享笔记本时，Binder 提供运行代码所需的代码和所有软件。用户不需要下载或安装任何东西。

Binder 的基础环境非常精简。如果您的项目使用任何第三方软件包，例如 Matplotlib 或 NumPy，则您的 GitHub 仓库应包含 environment.yml 或 requirements.txt 文件。这些文件列出了项目的软件包要求（参见第 44 页的“复制和共享环境”）。Binder 将读取该文件并将任何软件包包含在 Docker 镜像中。如果您向 GitHub 提交新更改，它将更新此镜像。

镜像构建完成后，您可以使用 Binder URL 共享笔记本。Binder 使用免费的 JupyterHub (https://jupyter.org/hub) 服务器来托管您的仓库。JupyterHub 是一项开源服务，允许机构在大量用户之间共享笔记本。使用您提供的公共 IP 地址，用户可以在实时 JupyterHub 实例中与您的代码和环境进行交互。

图 5-34 显示了 Binder 启动屏幕。我强烈建议通过单击此图顶部可见的 Python 链接来观看“从零开始使用 Binder”初学者教程。主页底部还包含其他指南（未显示）。

![](img/3b0a354c7b79ca72ad906e36596b24ff_163_0.png)

图 5-34: 用于共享交互式笔记本的 Binder 在线表单

用户可以执行您的笔记本，因此您需要提供任何数据依赖项。如果这些数据文件需要 10MB 或更少的空间，最简单的解决方案是将它们直接添加到 GitHub 仓库中。请记住，这必须是一个公共仓库，Binder 才能访问它，因此您不希望包含任何敏感信息。并且您需要记住，Binder 仅在构建 Docker 镜像时下载数据，而不是在单击 Binder 链接时下载。仅当仓库有新提交时，才会重新构建镜像。

对于 10MB 到几百 MB 之间的数据大小，您需要向仓库添加一个名为 postBuild 的文件。此文件是一个 shell 脚本，作为 Docker 镜像构建的一部分执行，并且仅在构建新镜像时执行一次。要了解更多信息，请参阅 https://mybinder.readthedocs.io/en/latest/using/config_files.html#postbuild-run-code-after-installing-the-environment/ 上的文档。

将大文件放入 GitHub 仓库或直接包含在 Binder 构建的镜像中是不切实际的。您最好使用特定于数据格式的库在使用时流式传输数据。或者，您可以将其作为代码的一部分按需下载。出于安全原因，出站流量仅限于 HTTP 或 GitHub 连接，因此您无法使用 Binder 从 FTP 站点获取数据。

如果用户通过 Binder 更改您的笔记本，他们将无法将更改保存或推送到 GitHub 仓库。要保存更改，他们需要通过单击 文件 ▸ 下载为 ▸ 笔记本 (.ipynb) 将笔记本下载到计算机上。

由于数据限制、保存问题和缺乏版本控制，Binder 最适合查看和运行笔记本。要协作开发笔记本，首选 Git 与 GitHub。

## 其他共享选项

共享笔记本的其他选项包括但不限于 Jovian (https://jovian.ai/docs/)、Google Colaboratory (https://colab.research.google.com/notebooks/intro.ipynb/) 和 Microsoft Azure Notebooks (https://notebooks.azure.com/)。这些选项通常比我们之前讨论的选项需要更多设置，并且可能与 GitHub 配合不佳。所有选项都需要您拥有一个帐户，并且 Jovian 需要本地安装。Google 和 Microsoft 选项中的笔记本界面会有所不同。

Colab 允许用户协作并运行利用 Google 云资源的代码。这包括使用免费 GPU、将文档保存到 Google Drive，以及直接在浏览器中运行 TensorFlow 机器学习库。事实上，Google 有一个示例深度学习笔记本的“Seedbank”仓库，您可以单击按钮打开并运行。

Jovian 允许单元格级评论和讨论以帮助协作。Azure 帮助您从笔记本创建交互式演示文稿并轻松共享，尽管这很简单，无论如何。

最后，如果您想完全控制谁可以访问您的笔记本以及如何使用它们，您可以设置自己的 JupyterHub 多用户 Hub。这让我们可以向一班学生、企业数据科学工作组、科学研究项目等提供笔记本服务器。

要使用 JupyterHub，您需要在网络上可供用户访问的某个位置运行 Unix 服务器（通常是 Linux）。这可能需要配置公共服务器，最好由 IT 团队完成，以确保安全问题得到妥善处理。要了解更多信息，请访问 https://jupyterhub.readthedocs.io/en/latest/ 和 https://jupyter-server.readthedocs.io/en/latest/operators/public_server.html。

> 如果您只需要远程访问个人计算机，可以按照 https://jupyter-notebook.readthedocs.io/en/stable/public_server.html 中的说明设置单用户公共读取器。

## 信任笔记本

如果您在自己的计算机上本地运行 Notebook，则您的笔记本与您的计算机一样安全。但是，如果您远程访问笔记本、共享笔记本或为多个用户创建服务器，则黑客利用笔记本的潜在风险会增加。

问题在于，笔记本包含存在可以执行代码（通过 JavaScript）的上下文中的输出。理想情况下，代码不应仅因为用户打开笔记本就执行，尤其是他们未编写的代码。但是，在用户决定在笔记本中执行代码后，无论代码做什么，都应将其视为可信。

为解决此问题，Jupyter 开发人员实施了旨在防止在没有明确用户输入的情况下执行不可信代码的安全模型。为确保笔记本是“可信的”，每当执行并保存笔记本时，都会从笔记本内容的摘要和密钥计算出签名。这存储在仅当前用户可写的数据库中。默认情况下，此数据库的位置如下：

- Windows 上的 %APPDATA%/jupyter/nbsignatures.db
- macOS 上的 ~/Library/Jupyter/nbsignatures.db
- Linux 上的 ~/.local/share/jupyter/nbsignatures.db

每个签名代表一系列输出，这些输出是由用户执行的代码生成的。如前所述，交互会话期间生成和保存的任何输出都被视为可信。

当用户打开笔记本时，服务器会计算其签名。如果在用户的数据库中找到它，则任何 HTML 和 JavaScript 输出都将被信任。否则，它是不可信的。

在协作处理笔记本时，其他用户将拥有不同的密钥，因此共享给他们的笔记本将处于不可信状态。有三种推荐的方法来管理这种情况：

- 打开后重新运行笔记本（并非总是可行，并且您应该信任发送者）。
- 通过 文件 ▸ 信任笔记本（参见图 5-26）或在命令行界面中运行 jupyter trust /path/to/notebook.ipynb 显式信任笔记本。这些方法加载笔记本，计算新签名，并将该签名添加到用户的数据库中
- 共享“笔记本签名数据库”并使用专用于项目的配置。

有关最后一种方法的详细说明，以及有关笔记本和服务器安全的更多信息，请参阅 https://jupyter-notebook.readthedocs.io/en/stable/security.html 上的文档。

## 将笔记本转换为幻灯片

完成项目后，您可以通过将笔记本转换为幻灯片来直接从笔记本中展示结果。这与 Microsoft PowerPoint 工作方式非常相似，显著区别在于您可以实时运行代码以获得动态且身临其境的体验。让我们使用模块化方法来处理一个示例，即从基础环境运行 Jupyter Notebook。

## 安装 RISE 扩展

要在幻灯片中启用交互式编码，您需要安装 Reveal.js – Jupyter/IPython 幻灯片扩展（RISE）。首先，关闭当前运行的任何 Jupyter 笔记本。接下来，打开 Anaconda 提示符（Windows 上）或终端（macOS 或 Linux 上），并在基础环境中运行以下命令：

```
conda install -c conda-forge rise
```





## 创建幻灯片

让我们创建一个新笔记本，用于演示幻灯片功能。由于要保存新文件，我们将从先前创建的 notebooks 文件夹启动 Notebook。

激活 base 环境（已安装 Jupyter Notebook）。接下来，使用 cd 命令和您的个人路径打开 notebooks 目录，然后启动 Notebook：

```
conda activate base
cd C:\Users\Hanna\my_nb_proj\notebooks
jupyter notebook
```

当 Notebook 面板在浏览器中打开时，单击 Files 选项卡右上角的 New 按钮以打开下拉菜单（图 5-4）。要激活 my_nb_proj 环境中的内核，请从列表中选择 Python [conda env:my_nb_proj_env]。请记住，这使我们可以从 base 环境启动 Notebook，然后在另一个环境中工作。

当空白笔记本出现时，单击窗口顶部附近的 Untitled，将新笔记本重命名为 slideshow 并保存。您还应该在工具栏最右侧看到新的 RISE 图标（图 5-35）。

![](img/3b0a354c7b79ca72ad906e36596b24ff_166_0.png)

图 5-35：工具栏末尾的 RISE 图标

从顶部菜单中，单击 View > Cell Toolbar > Slideshow。您笔记本中的第一个空单元格现在应包含用于选择幻灯片类型的下拉菜单，如图 5-36 所示。

![](img/3b0a354c7b79ca72ad906e36596b24ff_166_1.png)

图 5-36：幻灯片模式下的空白笔记本单元格。请注意右侧用于选择幻灯片类型的菜单。

此菜单提供六个选项，如表 5-4 所述。最常用的是 Slide、Skip 和 Notes。

表 5-4：幻灯片类型菜单

| 幻灯片类型 | 描述 |
| :--- | :--- |
| Slide | 开始新幻灯片。演示时，使用左右箭头键切换幻灯片。 |
| Sub-slide | 创建带有过渡动画的子页面。使用上下箭头键切换。 |
| Fragment | 创建幻灯片的隐藏部分，使用空格键过渡。 |
| Skip | 指示应跳过所选幻灯片且不显示。适用于隐藏不生成演示中可视化内容的代码。 |
| Notes | 指示所选幻灯片代表演讲者备注。 |
| - | 指示当前单元格应与前一个单元格的行为相同。 |

现在，让我们制作一个关于对数螺旋线的简短幻灯片，这是自然界中常见的形状（图 5-37）。

![](img/3b0a354c7b79ca72ad906e36596b24ff_167_0.png)

图 5-37：自然界中对数螺旋线的一些示例

首先制作标题幻灯片。在第一个单元格中，将幻灯片类型菜单设置为 Slide。然后，使用顶部工具栏，将单元格类型更改为 Markdown 并输入以下内容：

```
## Spira mirabilis: The Miraculous Spiral
---------------------------------------
```

在键盘上，按 CTRL-ENTER 退出 Markdown 模式。

在标题下方插入一个新单元格，将其类型设置为 Slide 和 Markdown，与之前一样，然后输入以下内容：

```
### - Why does a hurricane look like a galaxy? Or the chambers in a nautilus shell resemble the swirls in a pinecone?
### - Growth in nature is a geometric progression, and spirals that increase geometrically are "logarithmic".
### - Logarithmic spirals can be plotted using Python with the polar equation:
### $r = ae^{(b\theta)}$
*where*:
r = radius
a is the scaling factor (size of spiral)
b is the growth factor that controls the "openness"
$\theta$ controls length of spiral*
```

按 CTRL-ENTER 执行代码。
插入一个新单元格并将其类型设置为 Slide 和 Code。接下来，输入以下代码，该代码应用极坐标方程并生成交互式滑块栏。这些滑块可让您评估 a、b 和 theta 参数的影响。暂时不必担心所有细节；我们将在本书后面介绍 NumPy 和 Matplotlib 库。

```
import numpy as np
import matplotlib.pyplot as plt
from ipywidgets import interact

def log_spiral(a=1, b=0.2, t=4):
    theta_radians = np.arange(0, t * np.pi, 0.1)
    radii = [a * np.exp(b * rad) for rad in theta_radians]
    plt.polar(theta_radians, radii, 'o', c='black')
interact(log_spiral);
```

接下来，在前一个单元格下方插入一个新单元格，并将其类型设置为 Notes 和 Markdown。在向观众描述动态图表时，此单元格可以提示您参数的含义。输入以下内容，然后按 CTRL-ENTER 执行：

```
#### a: (scaling factor) controls size
#### b: growth factor controls openness
#### t: (theta) controls length
```

表示“幻灯片备注”的单元格必须紧跟在其关联的单元格之后。

使用类型设置为 Slide 和 Markdown 的新单元格结束演示。输入以下内容，然后按 CTRL-ENTER：

```
## The End
```

要启动幻灯片，首先保存笔记本，然后单击顶部单元格，接着单击 RISE 按钮（图 5-53）。要操作幻灯片，请使用表 5-5 中的键盘快捷键。要查看完整的快捷键列表（包括用于操作虚拟黑板的快捷键），请单击每张幻灯片左下角可见的 ? 图标。

表 5-5：选定的 RISE 键盘快捷键

| 快捷键 | 结果 |
| :--- | :--- |
| ALT-R | 进入或退出 RISE（幻灯片模式） |
| SPACE | 移动到下一张幻灯片 |
| SHIFT-SPACE | 移动到上一张幻灯片 |
| SHIFT-ENTER | 如果可见，则计算并选择下一个单元格 |
| HOME/END | 跳转到开始/结束 |
| T | 打开演讲者备注窗口 |

使用空格键导航到代码单元格。如果尚未执行此单元格，请立即按 CTRL-ENTER 或 SHIFT-ENTER 执行。您可能需要手动调整窗口以使图表正确适应。缓慢移动滑块以查看参数如何影响图表。在 PowerPoint 中无法做到这一点！

## 使用演讲者备注

幻灯片附带一个演讲者备注窗口，可帮助您进行演示。它显示当前幻灯片、即将显示的幻灯片、演讲者备注以及当前时间和已用时间（图 5-38）。您可以在投影幻灯片的同时让此窗口在笔记本电脑屏幕上保持打开。要进入此模式，请在幻灯片模式下按 T 键。

![](img/3b0a354c7b79ca72ad906e36596b24ff_169_0.png)

图 5-38：RISE 演讲者备注窗口

对于远程会议，Binder（在第 129 页的“通过 Binder 共享笔记本”中讨论）可让您在浏览器中免费托管实时幻灯片会话，用户无需 Python 或 Jupyter 即可查看。对于非实时查看，幻灯片可以导出为单个 HTML 文件。

关于幻灯片的内容远不止我在此能涵盖的。Jupyter Project 文档对幻灯片模式的介绍不多，但您可以通过在线搜索“Jupyter Notebook 幻灯片”找到大量详细教程和技巧。

## 摘要

Jupyter Notebook 广受欢迎是有充分理由的：它实用、易用且有趣！通过允许您将所有分析和评论存储在一个地方，笔记本使记录工作、共享工作、演示工作以及快速从中断处继续变得简单。

尽管如此，不要过于迷恋笔记本，因为它们并不完美。其单元格组织会鼓励全局命名空间污染，不鼓励编写可重用的函数和类，并使源代码控制和单元测试变得困难。这些正是我们在第 4 章学习 Spyder、以及接下来将学习 JupyterLab 的一些原因。掌握 Notebook、Spyder 和 JupyterLab 的知识后，您将始终准备好为手头任务应用最佳工具。

## 6

JUPYTERLAB：您的科学中心

![](img/3b0a354c7b79ca72ad906e36596b24ff_172_0.png)

JupyterLab 是 Project Jupyter 的基于 Web 的界面。它将您需要的每个科学计算组件整合到一个交互式协作环境中。

其灵活的布局让您能够高效地执行完整的计算工作流，从加载数据到生成最终报告。其架构也可黑客化，意味着它可扩展且对开发者开放。

如果您从头开始阅读本书，则已经了解多个 JupyterLab 组件，例如控制台（第 3 章）、文本编辑器（第 4 章）和 Jupyter Notebook（第 5 章）。因此，我们不会在此重复之前的内容；相反，我们将关注新界面以及 JupyterLab 带来的其他一些功能。

> **注意**
> JupyterLab 正在积极开发中，新功能会定期添加。为确保您了解 JupyterLab 的当前状态，请务必查看 https://jupyterlab.readthedocs.io/ 上的完整文档。





## 何时使用 JupyterLab 而非 Notebook？

JupyterLab 开发人员根据 2015 年用户体验调查的结果创建了新界面，该调查表明 Jupyter Notebook 需要更多的灵活性和集成性。用户希望不仅能轻松访问笔记本，还能访问文本编辑器、终端、数据查看器、调试器、Markdown 编辑器、CSV 编辑器、文件浏览器、IPython 集群管理器等等。

JupyterLab 不仅提供这些工具，还让你在它们之间共享内核。在单个浏览器窗口中，你可以在一个标签页中使用笔记本，在另一个标签页中编辑相关数据文件，在终端中检查资源或进程，在控制台中测试概念，轻松在文件管理器中查找和打开文件，更改显示语言，等等。和 Notebook 一样，它是免费开源的。

虽然 Jupyter Notebook 非常适合数据探索、增量式软件开发和文档编写，但 JupyterLab 通过提供传统 IDE 中常见的许多功能，允许进行更严肃的软件开发。但如果你喜欢 Notebook，请不要担心。JupyterLab 基本上是一个存在于现有 Jupyter 架构之上的新前端。它使用与经典 Jupyter Notebook 相同的服务器和文件格式，因此与你现有的笔记本完全兼容。事实上，你可以在同一台计算机上并行运行经典 Notebook 应用程序和 JupyterLab。

## 安装 JupyterLab

如我们在第 2 章中讨论的，为每个项目拥有一个专用的 conda 环境是最佳做法。要使用 JupyterLab 处理这些环境，你有两个主要选项：可以直接在每个 conda 环境中安装 JupyterLab，也可以将每个环境链接到 base 环境中的 JupyterLab 安装。我们将第一个选项称为原生方法，第二个称为模块化方法。虽然通常推荐模块化方法，但如果项目需要锁定特定版本的 JupyterLab，你会想使用原生方法。

## 原生方法

使用原生方法，你直接在 conda 环境中安装 JupyterLab。然后你可以导入和使用同一环境中安装的任何包。这是最简单的方法，但随着时间的推移，随着 pkgs 文件夹中填充了不同版本的 JupyterLab，它可能会变得资源密集。

## 使用 Anaconda Navigator 安装和启动 JupyterLab

要使用 Anaconda Navigator 在新环境中安装 JupyterLab，首先在 Windows 的“开始”菜单、macOS 的 Launchpad 中启动 Navigator，或在 Linux 终端中输入 anaconda-navigator。然后，通过在 Home 选项卡顶部附近的 Applications on 下拉菜单中选择环境名称来激活环境（图 6-1）。在此示例中，我们使用 base 环境。

![](img/3b0a354c7b79ca72ad906e36596b24ff_174_0.png)

图 6-1：显示活动环境（base 或 root）和 JupyterLab 磁贴的 Anaconda Navigator Home 选项卡

接下来，找到 JupyterLab 应用磁贴并单击 Install 按钮。你可能需要向下滚动 Home 选项卡以找到该磁贴。如果找不到该磁贴，则使用 CLI 安装 JupyterLab，如下一节所述。

**注意** 如果你看到 Launch 按钮而不是 Install 按钮，则表示 JupyterLab 现已随 Anaconda 预安装。

Install 按钮将安装 Channels 列表中顶部频道提供的最新版本的 JupyterLab，该频道位于 Home 选项卡顶部附近。如果要安装特定版本，请单击 JupyterLab 磁贴右上角的“齿轮”图标（见图 6-1）以查看可用版本号列表。

如果你需要 JupyterLab 的绝对最新版本，请确保 conda-forge 频道位于频道列表的顶部。defaults 频道中的包可能稍旧，但作为补偿，它们经过了最严格的兼容性测试。有关使用频道的更多信息，请参见第 2 章。

几分钟后，Install 按钮应变为 Launch 按钮。此按钮在计算机上启动一个本地 Web 服务器，显示 JupyterLab 界面。因为它在本地运行，你不需要活动的互联网连接；但是，你需要保持 Navigator 运行。

## 使用 CLI 安装和启动 JupyterLab

要使用 conda 在新环境中安装 JupyterLab，首先打开 Windows 中的 Anaconda Prompt 或 macOS 和 Linux 中的终端，并激活 conda 环境。让我们为在第 2 章中创建的 `my_second_env` 这样做。如果你在第 2 章中跳过了此步骤，请通过以下操作创建环境：

```
conda create --name my_second_env
```

现在，激活环境：

```
conda activate my_second_env
```

接下来，使用 conda 安装 JupyterLab：

```
conda install -c conda-forge jupyterlab
```

要安装特定版本（例如 3.1.4），请使用以下命令：

```
conda install -c conda-forge jupyterlab=3.1.4
```

要从命令行启动 JupyterLab，请输入：

```
jupyter lab
```

这将在计算机上启动一个本地 Web 服务器，显示 JupyterLab 界面。因为它在本地运行，你不需要活动的互联网连接。但是，你需要保持 Prompt 窗口或终端打开，因为它正在运行 Notebook 的本地服务器，该服务器允许你与 Web 浏览器交互。

## 模块化方法

使用模块化方法，你将每个 conda 环境链接回 `base` 环境中的 JupyterLab 包。这种方法资源利用率高。它还让你轻松保持包的最新状态，并从同一 JupyterLab 实例中选择不同的环境。

你可以将模块化方法与 Navigator 或 CLI 一起使用。为简单起见，让我们使用 CLI。打开 Windows 中的 Anaconda Prompt 或 macOS 或 Linux 中的终端，并输入以下命令以创建名为 `my_lab_env` 的新环境：

```
conda create --name my_lab_env
```

出现提示时输入 y 以接受安装。接下来，激活新环境：

```
conda activate my_lab_env
```

要将此环境与 `base` 环境中的 JupyterLab 安装链接，请输入以下命令：

```
conda install ipykernel
```

多亏了 ipykernel，我们不需要在环境中显式安装 Python。但是，如果你确实需要在项目中使用特定版本的 Python，则需要在环境中显式安装它。现在，停用 `my_lab_env`，这将返回你到 `base`：

```
conda deactivate
```

如果 JupyterLab 已在 `base` 中安装，则可以跳过下一步。否则，使用以下命令安装 JupyterLab：

```
conda install -c conda-forge jupyterlab
```

要安装特定版本（例如 3.1.4），请使用以下命令：

```
conda install -c conda-forge jupyterlab=3.1.4
```

接下来，将 `nb_conda_kernels` 包安装到 `base`。你只需要这样做一次，因此如果你已完成第 5 章的内容，它应该已经安装（你可以在激活环境后运行 `conda list nb_conda_kernels` 进行检查）：

```
conda install nb_conda_kernels
```

`nb_conda_kernels` 包使环境中的 Jupyter 实例能够自动识别任何安装了 ipykernel 包的其他环境。正是 `base` 环境中的 `nb_conda_kernels` 与其他 conda 环境中的 ipykernel 的这种组合，使你能够使用单个 JupyterLab 安装。要从活动的 `base` 环境启动 JupyterLab，请输入以下命令：

```
jupyter lab
```

这将在计算机上启动一个本地 Web 服务器，显示 JupyterLab 界面。因为它在本地运行，你不需要活动的互联网连接。但是，你需要保持 Prompt 窗口或终端打开，因为它正在运行一个本地服务器，该服务器允许你与 Web 浏览器交互。

## 构建 3D 天文模拟

是时候开始使用 JupyterLab 了！在此示例中，我们将使用 JupyterLab 构建一个天文奇观的 3D 模拟：球状星团。球状星团是围绕大多数螺旋星系（例如我们的银河系）运行的球形恒星集合。它们是星系中最古老的特征之一，可以包含数百万颗紧密排列的恒星。

让我们重新开始以避免混淆。如果你在前面的部分中启动了 JupyterLab，请转到已打开的浏览器页面，通过单击 File ▶ Shut Down 将其关闭。如果 Navigator 处于打开状态，请通过选择 File ▶ Quit 将其关闭。

今后，我们将使用模块化方法，因此请务必按照前一节的描述在 base 环境中安装 JupyterLab 和 nb_conda_kernels 包。

## 使用专用项目文件夹

Anaconda 使用专用文件夹来跟踪已安装的包和 conda 环境（参见第 2 章）。虽然 Anaconda 旨在与这种结构顺畅协作并帮助你浏览它，但并非所有人都希望项目文件散布在目录树中。如我们在第 4 章中讨论的，将所有项目文件和文件夹保存在单个主文件夹中有多种好处。

让我们通过一个示例来操作，其中我们将 conda 环境和 Jupyter 笔记本存储在名为 my_jlab_proj 的文件夹中，即“我的 JupyterLab 项目”的缩写。我将在 Windows 用户目录（C:\Users\hanna）中创建它，我建议你在系统上使用类似的位置。

> **注意** JupyterLab 文件浏览器的根目录（即层次结构中的最高目录）是启动 JupyterLab 的目录。这通常是包含 anaconda3 文件夹的主目录。因此，你将无法在 JupyterLab 中访问此目录结构之上的文件或文件夹。

虽然你可以使用 Anaconda Navigator 创建目录和环境，但命令行更简洁，因此今后我们将使用命令行。要为项目创建目录，请打开 Windows 中的 Anaconda Prompt 或 macOS 或 Linux 中的终端，并输入以下命令（使用你自己的项目路径，直到 my_jlab_proj）：

```
mkdir C:\Users\hanna\my_jlab_proj
mkdir C:\Users\hanna\my_jlab_proj\notebooks
mkdir C:\Users\hanna\my_jlab_proj\data
```

这将创建一个带有 notebooks 和 data 子目录的 my_jlab_proj 目录。接下来，在项目目录下创建名为 my_jlab_proj_env 的 conda 环境，激活它，并安装一些库（根据需要替换你自己的路径）：



conda create --prefix C:\Users\hanna\my_jlab_proj\my_jlab_proj_env
conda activate C:\Users\hanna\my_jlab_proj\my_jlab_proj_env
conda install ipykernel matplotlib

如前所述，ipykernel 包允许您使用安装在 base 环境中的单个 JupyterLab 应用程序。Matplotlib 包是 Python 的主要绘图库。它将 NumPy（Numerical Python）包作为依赖项。我们将在本书后面的章节中更详细地探讨这些库。

此时，您的项目目录结构应如图 6-2 所示。当然，对于实际项目，您可能会包含用于特定类型数据、非笔记本脚本、杂项等的其他文件夹。

![](img/3b0a354c7b79ca72ad906e36596b24ff_178_0.png)

图 6-2: my_jlab_proj 的目录结构

要启动 JupyterLab，请先返回 base 环境：

```
conda deactivate
```

然后，输入以下内容：

```
jupyter lab
```

## JupyterLab 界面

启动 JupyterLab 时，浏览器中应出现一个新选项卡，左侧带有文件管理器，主工作区中带有 Launcher 选项卡（图 6-3）。如果出于某种原因您看不到 Launcher 窗格，请在顶部菜单栏中选择 文件 > 新建 Launcher。

图 6-3 中的默认视图只是一个起点。事实上，JupyterLab 的构建块非常灵活且可定制，不存在所谓的标准视图，尽管有一些常见功能。

JupyterLab 会话位于一个工作区中，该工作区包含 JupyterLab 的状态；即，当前打开的文件、应用程序区域和选项卡的布局等等。工作区由主工作区（或 Launcher 窗格）组成，其中包含文档和活动的选项卡；菜单栏；以及可折叠的左侧边栏。左侧边栏包含文件浏览器、用于打开的选项卡和运行的内核及终端列表的图标、目录以及扩展管理器。

![](img/3b0a354c7b79ca72ad906e36596b24ff_179_0.png)

图 6-3: 标有主要组件的 JupyterLab 工作区

在 Launcher 窗格中，您将看到 Notebooks 和 Consoles 部分。其中包含各种 conda 环境中内核的磁贴（您的视图将与图 6-3 不同，因为我自己设置了一些环境）。您还将看到一个 Other 部分，从中可以打开终端、文本文件、Markdown 文件、Python 文件或上下文帮助页面。

## 菜单栏

JupyterLab 顶部的菜单栏（图 6-3）提供顶级菜单，公开可用操作及其键盘快捷方式。这些菜单特定于主工作区中处于活动状态的选项卡；不可用的操作将可见但显示为灰色（半强度）。为方便起见，某些操作在左侧边栏中也有重复。以下是默认菜单：

- **文件** 与文件和文件夹相关的操作，包括关闭和注销
- **编辑** 与编辑文档和使用笔记本单元格相关的操作
- **视图** 用于更改 JupyterLab 外观和打开命令面板的操作
- **运行** 用于在笔记本和控制台中运行代码的操作
- **内核** 用于管理内核的操作
- **选项卡** 用于处理选项卡的操作，以及打开的选项卡列表
- **设置** 主题、语言、键盘映射、字体大小等设置
- **帮助** JupyterLab 帮助链接，以及 Classic Jupyter Notebook 的启动器

JupyterLab 扩展还可以在菜单栏中创建新的顶级菜单。这些菜单将特定于扩展。

## 左侧边栏

左侧边栏提供对常用选项卡的访问，例如文件浏览器、打开的选项卡和运行的终端及内核列表、目录生成器以及第三方扩展管理器，如图 6-4 所示。

![](img/3b0a354c7b79ca72ad906e36596b24ff_180_0.png)

图 6-4: 激活文件浏览器的左侧边栏

当您关闭笔记本、代码控制台或终端时，服务器上运行的底层内核或终端将继续运行。这使您可以执行长时间运行的操作并稍后返回。运行面板（图 6-5）允许您重新打开与给定终端或内核关联的文档。您还可以关闭任何打开的内核或终端。

![](img/3b0a354c7b79ca72ad906e36596b24ff_180_1.png)

图 6-5: 运行的终端和内核面板

目录扩展现已内置于 JupyterLab 中，使查看和导航文档结构变得容易。当您打开笔记本、Markdown、LaTeX 或 Python 文件时，目录会在左侧边栏中自动生成。列出的每个部分都超链接到文档中的实际部分。您可以对标题编号、折叠部分并导航到文件中。

该工具使用 Markdown 单元格中的标题来生成目录。打开文件时可见的“切换自动编号”选项将遍历笔记本，并根据标题对各部分和子部分进行编号。这样，您可以移动大块部分，而无需遍历文档并重新编号它们。

扩展管理器可帮助您管理已安装的任何第三方扩展。我们将在后面详细介绍扩展。

左侧边栏可折叠。只需单击活动面板的图标，或从菜单栏中选择 视图 > 显示左侧边栏 即可将其切换关闭。

## 创建新笔记本

让我们在 notebooks 文件夹中创建一个新的 Jupyter 笔记本，用于保存我们的球状星团代码和输出。在文件管理器视图（也称为左侧边栏）中，导航到该文件夹并打开它。然后，在 Launcher 窗格的 Notebook 部分中，找到并单击标记为 [Python[conda 环境:my_jlab_proj_env]](if the tile labels are truncated, hover your cursor over the tile to see the complete name) 的磁贴。这将打开一个新的无标题笔记本，使用指定环境中的内核（图 6-6）。

![](img/3b0a354c7b79ca72ad906e36596b24ff_181_0.png)

图 6-6: JupyterLab 工作区中的新无标题笔记本

（请注意，笔记本选项卡带有彩色顶部边框（默认为蓝色）。工作区只允许一个当前活动，这样您就知道哪个选项卡处于活动状态。

如果您读过第 5 章，可能会认出笔记本界面，尽管与经典 Notebook 相比有一些更改。单元格顶部的图标和菜单选项（Untitled.ipynb 选项卡下方的工具栏）更加精简和简化，并且与界面顶部运行的功能更完整的菜单栏共享功能。花点时间将光标悬停在工具栏图标上，然后单击 文件、编辑 和 运行 等主菜单项以查看可用选项。这些应该与您在第 5 章中看到的很熟悉。

## 为笔记本命名

现在，让我们重命名笔记本。有几种方法可以做到这一点。您可以使用主菜单中的 **文件 ▸ 重命名笔记本**。或者，您可以通过右键单击 **Untitled.ipynb** 选项卡或在文件浏览器中右键单击文件名并选择 **重命名** 来打开上下文菜单（图 6-7）。

![](img/3b0a354c7b79ca72ad906e36596b24ff_182_0.png)

图 6-7. 文件浏览器的用于处理文件的上下文菜单

> **注意** JupyterLab 自带许多方便的上下文菜单。几乎任何可点击的内容（包括笔记本单元格下方的空白区域）都有可用菜单。

使用图 6-7 中显示的上下文菜单将笔记本命名为 **globular.ipynb**。笔记本选项卡名称也应随之更改。

## 使用 Markdown 单元格

要创建描述性标题，请单击第一个单元格，并使用笔记本顶部的工具栏（图 6-8）将单元格类型从 **代码** 更改为 **Markdown**。

![](img/3b0a354c7b79ca72ad906e36596b24ff_182_1.png)

图 6-8. 笔记本工具栏

现在，输入以下内容并按 CTRL-ENTER 运行单元格：

```
# Simulate a Globular Star Cluster with Matplotlib
```





关于 Markdown 的更多信息，请参见第 102 页的“使用 Markdown 单元格添加文本”。

## 添加代码和绘制图表

您可以轻松在单个单元格中运行模拟器代码，但为了叙述方便，让我们将其分布在多个单元格中。以这种方式创建模块化程序有其优势。例如，您可以将导入和数据加载隔离在第一个单元格中，因此在后续单元格中进行更改时，无需每次都重新运行它们。

首先，使用笔记本工具栏上的“+”添加一个新单元格（图 6-8）。新单元格自动为代码单元格，因此您可以立即开始编码。第一步是导入构建模拟所需的库：

```
%matplotlib inline
import numpy as np
from matplotlib import pyplot as plt
plt.style.use('dark_background')
```

此代码以一个魔法命令开头，用于使 Matplotlib 在笔记本内绘制图表。这意味着它将在笔记本中的输出单元格内绘图。接下来的两行导入 NumPy 和 Matplotlib。最后一行选择 Matplotlib 的深色主题用于绘图，因此我们的白色星星将具有黑色背景。按 SHIFT-ENTER 执行单元格，这将运行单元格并在下方添加一个新的代码单元格，或单击工具栏中的三角形“播放”图标（▶）（图 6-8）。

现在定义一个通用函数，用于创建在球形体积中排列的 x、y、z 坐标列表。在新单元格中，输入以下内容：

```
def spherical_coords(num_pts, radius):
    """Return list of uniformly distributed points in a sphere."""
    position_list = []
    for _ in range(num_pts):
        coords = np.random.normal(0, 1, 3)
        coords *= radius
        position_list.append(list(coords))
    return position_list
```

该函数的参数为点数（num_pts）和球体半径（radius）。这决定了星团的大小及其包含的星星数量。然后，您创建一个空列表来保存坐标，并遍历点数，每次从均值为 0、标准差为 1 的正态分布中绘制三个随机值。这三个值将代表星星的 x、y、z 坐标。将坐标乘以半径会拉伸或缩小星团的大小。在每次循环结束时，您将坐标追加到列表中，并通过返回列表来结束函数。

按 SHIFT-ENTER 运行单元格，以在笔记本底部添加一个新单元格。

现在，创建一个球状星团并绘制它。在新单元格中，输入以下代码：

```
rim_radius = 1
num_rim_stars = 3000
rim_stars = spherical_coords(num_rim_stars, rim_radius)
core_stars = spherical_coords(int(num_rim_stars/4), rim_radius/2.5)
```

```
fig, ax = plt.subplots(1, 1, subplot_kw={'projection': '3d'})
ax.axis('off')
ax.scatter(*zip(*core_stars), s=0.5, c='white')
ax.scatter(*zip(*rim_stars), s=0.1, c='white')
ax.set_xlim(-(rim_radius * 4), (rim_radius * 4))
ax.set_ylim(-(rim_radius * 4), (rim_radius * 4))
ax.set_zlim(-(rim_radius * 3), (rim_radius * 3))
ax.set_aspect('auto')
```

"rim" 变量表示完整星团的半径和星星数量。通过调用您的函数生成坐标。然后，再次调用它以生成星团中心紧密堆积核心区域中星星的坐标 ①。请注意，您在将参数传递给函数时可以更改输入参数，方法是将它们除以一个缩放因子，并确保星星数量变量保持为整数。您可以尝试这些缩放因子来更改核心区域的外观。

是时候绘制星星了。暂时不必担心 Matplotlib 晦涩的语法；我们将在本书后面详细介绍。基本上，图表（称为 Axes，ax 为简称）位于充当容器的 Figure（fig）对象中 ②。要创建一个 3D ax 对象，您调用 plt.subplots() 方法并将投影类型设置为 3d。然后，关闭图表的 x、y 和 z 轴；我们希望星团漂浮在太空的黑暗中。

要绘制星点，请调用 scatter() 方法两次：一次用于边缘星星，一次用于核心 ③。这样您可以为两个区域指定不同的点大小。scatter() 方法期望 x、y、z 点，但数据目前是一个列表的列表，每个点的坐标在其自己的列表中：

```
[[-1.3416146295620397, 0.2485387721205472, -1.322817973149565],
[-0.23230429308389005, 0.40705622148151854, 0.7578767084376479], ...]
```

要提取这些坐标，我们将使用 Python 内置的 zip() 函数，并配合其 * 运算符来解包多个变量。最后，通过设置坐标轴限制，使其纵横比相等且足够大以容纳星团 ④。通过将限制与 rim_radius 变量关联，而不是指定绝对大小，如果您更改半径值，图表将自动调整。

按 CTRL-ENTER 运行单元格并生成图表，而不添加新单元格。您的完成笔记本应如图 6-9 所示。

```
import numpy as np
import matplotlib.pyplot as plt
from matplotlib import style
style.use('fivethirtyeight')
```

```
def spherical_cluster(num_stars, radius):
    """
    Generate a list of uniformly distributed points in a sphere.
    position_list = []
    for _ in range(num_stars):
        r = radius * np.random.normal(0, 1, 3)
        coords = r * radius
        position_list.append(list(coords))
    return position_list
```

```
rim_radius = 1
num_stars = 3000
rim_stars = spherical_coords(num_stars, rim_radius)
core_stars = spherical_coords(int(num_stars/7), rim_radius/2.5)
fig, ax = plt.subplots(1, 1, subplot_kw={'projection':'3d'})
ax.scatter(*zip(*core_stars), s=0.5, c='white')
ax.scatter(*zip(*rim_stars), s=0.1, c='white')
ax.set_xlim([-rim_radius * 4, rim_radius * 4])
ax.set_ylim([-rim_radius * 4, rim_radius * 4])
ax.set_zlim([-rim_radius * 3, rim_radius * 3])
ax.set_axis_off()
ax.set_title("title")
```

![](img/3b0a354c7b79ca72ad906e36596b24ff_185_0.png)

图 6-9：完成的球状星团笔记本

要保存您的工作，请在工具栏上单击软盘图标，或使用 CTRL-S。

## 添加控制台

到目前为止我们所做的一切，在经典的 Jupyter Notebook 应用中都可以完成。现在让我们看看 JupyterLab 能带来什么，即能够使用连接到同一内核的多个选项卡。

使用代码时，尤其是继承自队友的代码，您会想要调查数据类型、列表内容、函数返回值等。通常，调查次要问题会使您的笔记本变得杂乱。但 JupyterLab 允许您打开多个选项卡并将这些选项卡连接到正在运行的内核。这样，您可以在笔记本之外但仍在工作区中进行探索性工作。

要打开连接到当前内核的控制台，请在任何单元格中右键单击，然后在打开的上下文菜单中选择“为笔记本新建控制台”。控制台应出现在您的笔记本下方，如图 6-10 所示。

![](img/3b0a354c7b79ca72ad906e36596b24ff_186_0.png)

图 6-10：链接到 globular.ipynb 笔记本的新控制台

要查看 rim_stars 列表中坐标的格式，请将光标放在控制台底部的空框中，输入以下内容，然后按 SHIFT-ENTER 运行：

```
print(rim_stars[:3])
```

这将显示列表的前三行：

```
[[0.922376706280706, -1.0746823426729988, 0.30774451034832333],
[0.25440816171656933, 0.2130242987155004, 0.79915658645259153],
[-0.922974317327836, 0.49005537767349343, 0.517095873070349]]
```

您可以理解这一点，因为您知道每个嵌套列表包含三个浮点值，分别表示 x、y 和 z 坐标。由于笔记本和控制台共享同一内核，一旦运行笔记本，任何导入、变量赋值、函数定义等都将驻留在内存中并可供控制台访问。您甚至可以将单元格 [3] 的全部内容复制到控制台，调整参数，并在那里绘制结果，而不更改您的笔记本。

为了保持控制台整洁，请打开其上下文菜单并选择“清除控制台单元格”。

## 显示图像文件

如果您想将输出与球状星团的照片进行比较，以帮助您调整输入变量以实现逼真的外观



模拟？你始终可以将图像添加到 Markdown 单元格中，但你可能需要向下滚动才能看到它，并且以后必须记得删除它。为了避免这种麻烦，你可以在单独的 JupyterLab 窗口中显示图像。

首先，前往 Wikimedia Commons 网站（https://commons.wikimedia.org/）并搜索“赫库勒斯座的大球状星团 – M13”。将图像保存或下载到你的 my_jlab/proj/data 文件夹中。我使用了可在 https://upload.wikimedia.org/wikipedia/commons/thumb/6/6f/The_Great_Globular_Cluster_in_Hercules_-_M13.jpg/640px-The_Great_Globular_Cluster_in_Hercules_-_M13.jpg 获得的 640 像素分辨率。

返回 JupyterLab 后，在文件浏览器中导航到该图像，右键单击文件名然后选择“打开”，或双击它来打开它。接下来，将新的图像窗格和控制台都拖动并堆叠到屏幕右侧，以生成图 6-11 所示的布局。

![](img/3b0a354c7b79ca72ad906e36596b24ff_187_0.png)

图 6-11：我们的最终工作区，包含文件浏览器（左侧）、笔记本（中间）、控制台（右上角）和 JPG 图像（右下角）

一个像这样的工作区，包含文件浏览器、笔记本和控制台，是初学者的不错设置。

## 探索模拟

你可以通过在外部窗口中打开模拟、更改背景颜色、添加网格线等方式来更改模拟的外观。要以 3D 探索模拟，请将单元格 [1] 中的第一行更改为此：

```
%matplotlib qt
```

然后，从主菜单中选择“运行 > 运行所有单元格”。这将打开一个外部 Qt 窗口，让你旋转星团以从各个角度查看。如果窗口未自动出现，请检查任务栏。

如果要查看图的 3D 网格，最好使用负片图像。

首先，使用 Ctrl+/ 或 Cmd+/ 快捷键找到并注释掉以下两行：

```
# plt.style.use('dark_background')
# ax.axis('off')
```

然后，将星星颜色更改为黑色：

```
ax.scatter(*zip(*core_stars), s=0.5, c='black')
ax.scatter(*zip(*rim_stars), s=0.1, c='black')
```

将笔记本另存为 globular_black.ipynb 并运行所有单元格。你可能需要重启内核以清除深色背景图样式。如果是如此，从菜单栏选择“内核 > 重启内核并运行所有单元格”。你应该会得到图 6-12 所示的图。

![](img/3b0a354c7b79ca72ad906e36596b24ff_188_0.png)

图 6-12：带有网格线的“黑色”星团模拟

注意 你可以使用 jupyterlab-matplotlib 扩展在笔记本输出单元格中与图进行交互。我们将在本章后面介绍 JupyterLab 扩展。

## 打开多个笔记本

JupyterLab 的一个优势是它允许你同时处理多个笔记本项目。假设你想要编辑在第 5 章中制作的 `geyser.ipynb` 文件。使用 JupyterLab，你可以在文件管理器中导航到该笔记本并双击它以打开一个新选项卡（图 6-13）。

![](img/3b0a354c7b79ca72ad906e36596b24ff_189_0.png)

图 6-13：同一浏览器窗口中打开的两个笔记本

你现在在同一浏览器窗口中打开了两个笔记本，它们使用不同的内核，如每个笔记本右上角所示。

## 保存工作区

工作区中的文档（例如 Jupyter 笔记本和文本文件）可以使用 CTRL-S、“文件 > 保存笔记本”等标准命令保存。此外，你的工作区的 *布局*（即你打开的选项卡、它们的排列和内容）可以保存为 `*.jupyterlab-workspace` 文件。

如果你计划多次使用当前布局，或者计划使用多个依赖项目的布局，则希望为每个工作区指定一个唯一名称。要将此布局文件存储在项目文件夹中，请前往 JupyterLab 文件浏览器并确保你位于 `my_jlab_proj` 文件夹中。接下来，使用新建文件夹图标（一个带有“+”的文件夹）创建一个名为 *工作区* 的文件夹（图 6-14）。现在打开此文件夹。

![](img/3b0a354c7b79ca72ad906e36596b24ff_189_1.png)

图 6-14：添加工作区文件夹

要保存 JupyterLab 的当前状态，在菜单栏上选择“文件 > 另存当前工作区为”。将弹出一个窗口要求你输入名称，格式如下：

my_jlab_proj/new-workspace.jupyterlab-workspace. 将 new-workspace 文本更改为 globular，然后单击“保存”：my_jlab_proj/globular/jupyterlab-workspace。要恢复已保存的工作区，只需打开 jupyterlab-workspace 文件。

## 清除工作区

要清除工作区的内容，请使用 reset URL 参数。此处示例显示通用格式：

```
http(s)://<server:port>/<lab-location>/lab/workspaces/<workspace-name>?reset
```

例如，要重置我们的 globular 工作区，在浏览器地址栏中使用 reset，如下所示：

```
http://localhost:8888/lab/workspaces/globular?reset
```

这将把你的工作区配置为类似图 6-3 所示的状态。如果你在前一节中所述的 jupyterlab-workspace 文件中保存了之前的布局，仍然可以恢复它。

有关管理工作区的更多信息，请访问 https://jupyterlab.readthedocs.io/en/stable/user/urls.html。

## 关闭工作区

与 Jupyter Notebook 类似，仅关闭浏览器选项卡并不会停止 JupyterLab。要完全关闭它，在菜单栏上使用“文件 > 关闭”。如果你登录到另一台服务器而不是在本地工作，可以使用“文件 > 注销”注销。

> 注意 请注意，某些服务提供商（例如大学）可能对其服务器有特定的注销流程。不遵循这些协议可能会浪费分配的时间资源，并可能导致意外的使用费用。

## 充分利用 JupyterLab 界面

希望之前的示例让你对 JupyterLab 界面有所了解。在接下来的章节中，我们将更仔细地查看其众多组件和控件中的一些。其中许多都不言自明，因此我们将关注最有用且不太直观的那些。

正如你在星团练习中所见，工作区允许你在自定义布局中将工具关联在一起。它还为 Jupyter 笔记本带来了一些很好的功能，包括通过拖放单元格重新排列笔记本、在笔记本之间拖动单元格以复制内容，以及创建同一笔记本的多个同步视图。

## 创建同步视图

让我们来看看同步视图的最后一种情况。同时查看长笔记本的顶部和底部，或向下滚动以查看交互式输出，这并不罕见。为了管理此情况，JupyterLab 允许你多次打开同一笔记本。

要了解此功能的工作原理，在星团会话中，单击星团笔记本，然后选择“文件 > 笔记本新建视图”。接下来，安排布局使两个笔记本并排显示。然后，缩短浏览器窗口，使你无法看到连同其输出的整个笔记本，以模拟长笔记本。在左侧笔记本中，向上滚动以查看代码。在右侧笔记本中，向下滚动以查看图，如图 6-15 所示。现在，重新运行第一个笔记本中的单元格。右侧的图应该会更新。

![](img/3b0a354c7b79ca72ad906e36596b24ff_191_0.png)

图 6-15. 不同选项卡中同一笔记本的同步视图

或者，你可以将输出单元格移动到新窗格。只需在包含星团模拟的输出单元格中打开上下文菜单，然后选择“为输出创建新视图”（图 6-16）。然后，你可以将其拖动到工作区中的任何位置。

如果你使用滑块或其他小部件来交互式更改参数并更新可视化，这些内容将包含在新视图中。这使你可以在工作区中创建伪仪表板。

## 在笔记本之间复制单元格

要在笔记本之间拖放和复制单元格，请使用“文件 > 新建 > 笔记本”打开一个新笔记本。将新笔记本拖放到星团笔记本旁边。从星团笔记本中，将光标单击在单元格编号（例如 [1]:）上并将其拖入新的无标题笔记本中。你应该会看到类似图 6-17 所示的结果。





![](img/3b0a354c7b79ca72ad906e36596b24ff_192_0.png)

图 6-16: 带有单独窗格中输出单元的球状星团笔记本

![](img/3b0a354c7b79ca72ad906e36596b24ff_192_1.png)

图 6-17: 将左侧笔记本的第一个单元拖到右侧笔记本的结果

## 使用单文档模式保持专注

经典 Jupyter Notebook 的一个好处是，你可以专注于一项任务，而不会让应用程序“妨碍你”。JupyterLab 开发者注意到了这一点，并包含了一个设置，让你可以专注于单个文档或活动，而无需关闭主工作区中的所有其他选项卡。

要启用此设置，请通过单击激活选项卡，然后从菜单栏中选择“视图” > “简单界面”，或使用 JupyterLab 窗口左下角的“简单”切换开关。工作区应仅显示活动选项卡。如果为球状工作区多次开启和关闭此设置，你可能会发现一个缺点。当你返回常规视图时，可能会丢失首选的选项卡排列（比较图 6-18 与 6-11）。

![](img/3b0a354c7b79ca72ad906e36596b24ff_193_0.png)

图 6-18: 为球状会话关闭简单界面模式后的工作区选项卡排列

如果你的视图发生了变化，可以手动恢复原始布局，或使用保存的 .jupyterlab-workspace 文件。由于这有点繁琐，只有在你计划在单个文档或活动中花费较长时间时，才会想要使用简单界面选项。

## 使用文本编辑器

JupyterLab 包含一个文本编辑器，你可以使用它来编写 Python 脚本。我们在球状会话中没有介绍这个，所以让我们在这里使用勾股定理来做一个简单的示例。这是著名的 $a^2 + b^2 = c^2$ 公式，用于计算直角三角形的斜边。

如果你已关闭 JupyterLab，请从基础环境启动它。打开 Anaconda 提示符 (Windows) 或终端 (macOS 或 Linux)，然后输入以下内容：

```
jupyter lab
```

这应该会打开图 6-3 所示的默认布局。如果你已经启动并运行了 JupyterLab，请通过编辑 URL 使其以 /lab 结尾来返回默认工作区。例如：

```
http://localhost:8888/lab
```

如果出于某种原因你的工作区与图 6-3 不同，请通过添加 ?reset URL 参数来重置它，如下所示：

```
http://localhost:8888/lab?reset
```

现在，从启动器窗格中，启动一个新文本文件或 Python 文件。应会为未命名文件打开一个新选项卡。单击文件并输入以下内容：

```
def pythagoras(a, b):
    return (a**2 + b**2)**0.5

for i in range(9):
    a = i + 1
    b = i + 1
    print(f"a = {a}, b = {b}, c = {pythagoras(a, b)}")
```

从菜单栏中选择“文件” > “另存为”（如果你选择了 Python 文件选项，则为“文件” > “另存为 Python 文件”），并将文件命名为 pythagoras.py。单击“保存”后，文件应出现在文件浏览器中。如果你返回并再次单击“文件”菜单，你会注意到保存选项现在是“保存 Python 文件”和“另存为 Python 文件”，即使你最初是以文本文件开始的。JupyterLab 现在将其识别为 Python 文件。

你需要在运行脚本之前保存它们。你可以通过查看选项卡来判断文件是否已保存。未保存的文件在文件名旁边会有一个黑点，而已保存的文件会有一个 X（图 6-19）。

![](img/3b0a354c7b79ca72ad906e36596b24ff_194_0.png)

图 6-19: 选项卡中带有 • 的未保存文本文件与选项卡中带有 X 的已保存文本文件

虽然 JupyterLab 文本编辑器不如 Spyder（第 4 章）中的编辑器功能强大，但它比记事本等简单编辑器更复杂。如果你在菜单栏上单击 **设置**，你会看到几个用于更改外观和行为的子菜单，如图 6-20 所示。

| 设置 | 帮助 |
|---|---|
| JupyterLab 主题 | > |
| 语言 | > |
| 自动保存文档 | > |
| 在文件浏览器中显示活动文件 | |
| 控制台运行键绑定 | > |
| 文本编辑器缩进 | > |
| 自动关闭括号 | |
| 增大文本编辑器字体大小 | |
| 减小文本编辑器字体大小 | |
| 文本编辑器键映射 | > |
| 文本编辑器主题 | > |
| 增大终端字体大小 | |
| 减小终端字体大小 | |
| 终端主题 | > |
| 启用扩展管理器 | |
| 自动保存小部件状态 | |
| 高级设置编辑器 | Ctrl+, |

图 6-20: 设置菜单

有一个键映射，可让你使用与 Sublime Text、vim 和 emacs 编辑器相同的键。有多个编辑器主题可选，可更改字体大小、设置制表符缩进级别以及自动关闭括号。在“高级设置编辑器”下，你可以更改编辑器的配置文件。键盘快捷键也可用，具体取决于你选择的键映射。你可以在线搜索每个键的键绑定列表。

默认情况下，编辑器使用纯文本语法高亮显示样式，但你可以通过从菜单栏中选择“视图” > “文本编辑器语法高亮显示”（或“文本编辑器主题”）来从详尽的列表中进行选择。今后，我将使用默认的 JupyterLab 主题、键映射和语法高亮显示。有关高亮显示的更多信息，请参见第 3章。

回到我们的脚本。你有几种方法来运行在编辑器中编写的代码。在以下部分中，我们将探讨涉及终端和笔记本的选项。

## 在终端中运行脚本

要在终端模拟器中运行保存的 *pythagoras.py* 文件，请在菜单栏上选择“文件” > “新建” > “终端”。接下来，单击终端窗格并输入以下内容：

```
python pythagoras.py
```

按 ENTER，脚本应该会运行（图 6-21）。

![](img/3b0a354c7b79ca72ad906e36596b24ff_196_0.png)

图 6-21: 在终端窗格中运行 Python 文件

取决于你的机器，你可能需要使用 python3 代替 python

```
python3 pythagoras.py
```

如果你编辑了 Python 文件并想在终端中重新运行它，请记住，你可以使用箭头键选择之前的命令，从而节省按键次数。

## 在笔记本中运行脚本

要在笔记本中运行保存的 pythagoras.py 文件，请在菜单栏上选择“文件” > “新建” > “笔记本”。如果提示选择内核，请接受 Python3 或从下拉菜单中选择 my_jlab_proj.env 中的内核。接下来，单击笔记本单元并输入以下内容：

```
%run pythagoras.py
```

按 CTRL-ENTER，你应该会在笔记本中看到输出（图 6-22）。

![](img/3b0a354c7b79ca72ad906e36596b24ff_196_1.png)

图 6-22: 在笔记本中运行 Python 文件

请注意，你不需要保存或重命名笔记本即可使用它来运行脚本。

## 同时编写和记录代码

JupyterLab 让你记录代码、检查文档中的代码是否运行以及预览结果，所有这些都在单个工作区中完成。让我们看一个示例。

在文件浏览器中，导航到你的用户目录。从菜单栏使用“文件” > “新建” > “文本文件”打开一个新文本编辑器。将其重命名为 doc.md（.md 文件是使用 Markdown 语言的纯文本格式文件，类似于笔记本的 Markdown 单元），然后输入以下内容：

```
## Example of Previewing Code Documentation in JupyterLab.
```

现在，在编辑器窗格中，打开上下文菜单，然后选择“显示 Markdown 预览”。

回到编辑器中，输入以下内容：

```
### Let's run some code in a console.
import matplotlib.pyplot as plt
plt.plot([0, 1, 2, 3], [0, 1, 2, 3])
plt.savefig('doc_test.png')
```

在编辑器窗格中，打开上下文菜单，然后选择“为编辑器创建控制台”。如果提示选择内核，请选择已安装 Matplotlib 的内核，例如 Python [conda env:my_lab_proj_env]。现在，将前面的代码（从 import 语句开始）复制到控制台中，然后使用 SHIFT-ENTER 运行它。

接下来，将以下代码输入编辑器以在 Markdown 预览中显示图表：

```
![[doc_test.png]]
```

你的布局应该类似于图 6-23。

你也可以使用“为编辑器创建控制台”选项来运行文本编辑器中的代码。打开控制台后，突出显示编辑器中的代码，然后从菜单中选择“运行” > “运行代码”。

JupyterLab 多功能的布局和可共享的内核支持高效的工作流程，从而提高生产力。如果你在编写代码时发现自己不断切换选项卡和滚动窗格，那么你可能没有充分利用 JupyterLab 的功能。





![](img/3b0a354c7b79ca72ad906e36596b24ff_198_0.png)

图 6-23: 预览使用编辑器、控制台和 Markdown 窗格的代码

## 使用 JupyterLab 扩展

JupyterLab 扩展是即插即用的附加组件，用于“扩展” JupyterLab 的功能。每个扩展可能包含一个或多个插件（可扩展性的基本单位。扩展可以由任何人创建，包括你自己。引用文档的话，“[the] JupyterLab 本身仅仅是一组扩展的集合，其功能或权限并不比任何自定义扩展更强大或更特权。”

表 6-1 列出了一小部分流行的 JupyterLab 扩展。一些之前流行的扩展，例如目录和调试器扩展，现在已内置于 JupyterLab 中。还有用于使用 Plotly、Bokeh 和 Dash 等绘图和仪表板库的扩展。我们将在第 16 章介绍这些库。

JupyterLab 扩展包含在浏览器中运行的 JavaScript。

扩展分为两种类型：源代码扩展和预构建扩展。激活源代码扩展需要安装 Node.js 并重建 JupyterLab。作为 Python 包发布的预构建扩展等不需要重建 JupyterLab。扩展还可以包含扩展正常运行所需的服务器端组件。

| 扩展 | 描述 | 网站 |
| :--- | :--- | :--- |
| nbdime | 用于对比和合并 Jupyter 笔记本的工具 | https://nbdime.readthedocs.io/en/latest/ |
| jupyterlab-git | 使用 Git 进行版本控制 | https://github.com/jupyterlab/jupyterlab-git/ |
| Jupyterlab GitHub | 从仓库访问笔记本 | https://www.npmjs.com/package/@jupyterlab/github |
| Jupyter-ML Workspace | 专用于机器学习的 IDE | https://github.com/ml-tooling/ml-workspace/ |
| Jupyterlab System Monitor | 监控内存和 CPU 使用情况 | https://github.com/jtpio/jupyterlab-system-monitor/ |
| jupyterlab_html | 查看渲染后的 HTML 文件 | https://github.com/mflevine/jupyterlab_html |
| jupyterlab matplotlib | 交互式内联 Matplotlib | https://github.com/matplotlib/ipympl/ |
| Jupyterlab LaTeX | 实时编辑 LaTeX 文档 | https://github.com/jupyterlab/jupyterlab-latex/ |
| Jupyterlab Code Formatter | 使用 Black 或 Autopep8 等格式化工具强制执行样式指南 | https://github.com/ryantam626/jupyterlab_code_formatter/ |
| jupyterlab-spellchecker | Markdown 单元格和文本文件的拼写检查器 | https://github.com/ocordos/jupyterlab_spellchecker/ |
| jupyterlab-google-drive | 通过 Google Drive 进行云存储 | https://github.com/jupyterlab/jupyterlab-google-drive |

我们在第 5 章中回顾的经典 Jupyter Notebook 扩展与 JupyterLab 不兼容。尽管许多有用的扩展已移植到 JupyterLab，但其他扩展仍在更新中。如果你想要的扩展不可用，请耐心等待并定期检查扩展管理器的变更。扩展的网站也可能包含更新新闻。

## 使用扩展管理器安装和管理扩展

你可以使用左侧边栏上的扩展管理器（参见图 6-3）来安装和管理作为 npm（Node.js 包管理器）上单个 JavaScript 包分发的扩展（https://www.npmjs.com/）。扩展管理器默认处于关闭状态，但你可以通过单击启用按钮将其打开（图 6-24）。

![](img/3b0a354c7b79ca72ad906e36596b24ff_200_0.png)

图 6-24: 从左侧边栏打开扩展管理器

安装扩展允许它们在服务器、内核和浏览器上执行任意代码。由于第三方扩展未经过审查，可能会引入安全风险或包含恶意代码，因此系统要求你明确启用该操作。

扩展管理器窗格包含三个部分：搜索栏、已安装扩展列表，以及用于 NPM 注册表中所有 JupyterLab 扩展的“发现”部分。结果将按照注册表的排序顺序列出（参见 https://docs.npmjs.com/searching-for-and-choosing-packages-to-download#package-search-rank-criteria/）。例外情况是 Jupyter 组织发布的扩展。这些扩展名称旁带有一个小型 Jupyter 图标，并且始终会出现在搜索结果列表的顶部（图 6-25）。

![](img/3b0a354c7b79ca72ad906e36596b24ff_200_1.png)

图 6-25: Jupyter 组织发布的扩展已明确标记，并出现在搜索结果的顶部。

要查找可用扩展，你可以向下滚动列表或使用扩展管理器的搜索框。要了解有关扩展的更多信息，请单击其名称。这将在新的浏览器窗口中打开扩展的网站（通常在 GitHub 上）。

你可以使用管理器的安装按钮来安装扩展。对于源代码扩展，你需要 Node.js。要从默认频道在基础环境中安装它，请打开 Anaconda Prompt（Windows）或终端（macOS 或 Linux）并输入以下内容：

```
conda install nodejs
```

要从 conda-forge 频道安装它，请输入：

```
conda install -c conda-forge nodejs
```

现在你已准备好安装扩展。

由于大多数扩展都是源代码扩展，当你单击管理器的安装按钮时，搜索栏下方应该会出现一个下拉菜单，指示扩展已下载但需要重建以完成安装。你应该单击重建，但如果出于某种原因忽略了这一点，下次刷新浏览器、更改工作区或启动 JupyterLab 时，你会看到一个构建按钮。单击该按钮，系统会要求你“不保存重新加载”或“保存并重新加载”。

如果你想同时管理其他扩展，可以在完成所有想要的更改之前忽略重建通知。之后，单击重建按钮在后台启动重建。完成后，将打开一个对话框，指示需要重新加载页面以将最新构建加载到浏览器中。此时，扩展将出现在管理器的已安装部分中，你可以在那里选择卸载或禁用它（图 6-26）。禁用扩展将防止其被激活，但无需重建应用程序。

注意 避免安装你不信任的扩展，并警惕任何试图伪装成可信扩展的扩展。通过 Jupyter 组织发布的扩展将在扩展名称右侧带有一个小型受信任图标。

安装期间，JupyterLab 将检查包元数据中是否存在任何伴随包，例如 Notebook 服务器扩展或内核包。如果 JupyterLab 找到伴随包的说明，它将显示一个信息对话框来通知你这些内容。是否考虑这些内容由你决定。

要了解有关扩展管理器的更多信息，请访问 https://jupyterlab.readthedocs.io/en/stable/user/extensions.html 的文档。

![](img/3b0a354c7b79ca72ad906e36596b24ff_202_0.png)

图 6-26: 用户安装的扩展可以在扩展管理器中卸载或禁用

## 使用命令行界面 (CLI) 安装和管理扩展

除了扩展管理器之外，还有其他安装扩展的方法。但是，安装源代码扩展仍然需要你安装 Node.js 并重建 JupyterLab，并且你需要了解相同的安全问题（详情请参见上一节）。

单击管理器中的扩展名称将带你进入扩展的网站。在这里，你可能会找到在命令行界面中安装的说明。例如，要安装 jupyterlab-git 扩展（该扩展允许你使用 Git 进行版本控制），请打开 Anaconda Prompt（Windows）或终端（macOS 或 Linux）并输入以下内容：

```
conda install -c conda-forge jupyterlab-git
```

要卸载扩展，请使用：

```
conda remove jupyterlab-git
```

同样在命令行界面中，你可以使用 jupyter labextension 命令从 NPM 安装或卸载源代码扩展，列出所有已安装的扩展，或禁用扩展。

要安装扩展，请使用以下格式，其中 <extension-name> 表示扩展的名称：

```
jupyter labextension install <extension-name>
```

要安装多个扩展，请输入：

```
jupyter labextension install <extension-name> <another-extension-name>





要安装特定版本的扩展，请使用以下命令：

```
jupyter labextension install <extension-name>@1.2.3
```

要卸载扩展，请使用以下命令：

```
jupyter labextension uninstall <extension-name> <another-extension-name>
```

如果您分多个阶段安装/卸载多个扩展，可能希望在安装/卸载步骤中包含标志 --no-build 以推迟重建 JupyterLab。准备好重建时，可以运行命令：

```
jupyter lab build
```

可以使用以下命令列出扩展：

```
jupyter labextension list
```

**注意** jupyter labextension 命令使用扩展的 JavaScript 包名，这可能与用于分发扩展的 conda 包名称不同。

要在不重建 JupyterLab 的情况下禁用扩展，请使用以下命令：

```
jupyter labextension disable <extension-name>
```

禁用扩展会保留代码加载状态，但阻止插件运行。

可以使用以下命令启用已禁用的扩展：

```
jupyter labextension enable <extension-name>
```

默认情况下，已安装的扩展处于启用状态，除非存在明确禁用它们的配置。

要获取 jupyter labextension 命令的帮助，请输入：

```
jupyter labextension --help
```

要了解有关此命令的更多信息，请访问 https://jupyterlab.readthedocs.io/en/stable/user/extensions.html 上的文档。

## 为 JupyterLab 安装 ipywidgets

在第 5 章中，我们使用了 ipywidgets 扩展来在经典 Jupyter Notebook 中使用小部件。大多数情况下，安装 ipywidgets 会自动配置 JupyterLab 以使用小部件，因为它依赖于 jupyterlab _widgets 包，该包配置 JupyterLab 以显示和使用小部件。

如果您使用的是模块化方法（即 JupyterLab 和 IPython 内核安装在不同的环境中），安装 ipywidgets 需要两个步骤：

- 在包含 JupyterLab 的环境中安装 jupyterlab_widgets 包。
- 在将使用 ipywidgets 的每个内核的环境中安装 ipywidgets。

例如，如果 JupyterLab 安装在 base 环境中，而内核安装在先前创建的 my_jlab_proj_env 环境中，请使用以下命令，并将 my_jlab_proj_env 文件夹的路径替换为您自己的路径：

```
conda activate base
conda install -c conda-forge jupyterlab_widgets
conda activate C:\Users\hanna\my_jlab_proj\my_jlab_proj_env
conda install -c conda-forge ipywidgets
```

## 创建自定义扩展

JupyterLab 扩展是包含一个或多个 JupyterLab 插件的包。您可以编写自己的插件，并将它们打包成一个 JupyterLab 扩展。相关细节超出了本书的范围，但您可以在 https://jupyterlab.readthedocs.io/en/stable/extension/extension_dev.html 的扩展开发者指南中找到所需内容。

## 共享

当我们谈论 JupyterLab 中的共享时，主要是指共享笔记本。由于我们在第 122 页的“共享笔记本”中已介绍过此主题，这里不再赘述。不过，要补充该部分内容，您可以在 https://jupyterlab.readthedocs.io/en/stable/user/jupyterhub.html 上了解有关在 JupyterHub 上使用 JupyterLab 的更多信息。要使用 JupyterLab 进行实时协作，请参见 https://jupyterlab.readthedocs.io/en/stable/user/rtc.html。

## 总结

JupyterLab 在 Jupyter Notebook 的基础上构建，提供了一个类似 IDE 的环境，用于开发代码、探索数据集和进行实验。凭借其可扩展的环境，JupyterLab 让我们更进一步地接近真正的文学化编程，其中逻辑的阐述被整合到普通人类语言中。

虽然 JupyterLab 已可投入使用，但它仍在开发中，您可能需要查阅官方文档以获取最新的添加、更改和弃用信息。除了对核心程序的工作外，第三方扩展的开发也将继续。`nbdev`（https://nbdev.fast.ai/）和调试器（https://jupyterlab.readthedocs.io/en/stable/user/debugger.html）等新工具正在将 JupyterLab 转变为功能齐全的 IDE。

2021 年底的一项进展是发布了跨平台独立 JupyterLab App（https://github.com/jupyterlab/jupyterlab-desktop/）。使用该 App，JupyterLab 不再“居住”在 Web 浏览器中，而是作为一个自包含的桌面应用程序存在。为方便起见，它捆绑了一个 Python 环境，其中包含几个可直接用于科学计算和数据科学工作流的流行库。这些库包括 pandas、NumPy、Matplotlib、SciPy 等。不过，当前的一个缺点是，该应用程序仅提供 pip 安装，而非 conda 安装。这意味着与 Web 版本相比，安装某些库不那么容易。

这标志着本书第一部分的结束。在第 4 章末尾，初学者被指导学习第二部分（即 Python 入门）。如果您已经完成了学习——或者不需要学习——请继续学习第三部分，该部分概述了通过 Anaconda 提供的重要科学和可视化包，包括如何根据您的需求选择最佳包的提示。

# 第二部分

### Python 入门

如果您以前从未使用过 Python 编程语言，本入门将帮助您快速上手。您将学习语言的基础知识，以及独立解决现实问题的有用提示和技巧。如果您已经了解一些 Python，可以将本入门作为参考资料，在需要时唤醒您的记忆。

在学校学习人类语言时，您从字母表和名词、动词、副词等词性开始。接下来，您可能会学习如何使用这些构建块来图解句子，将它们串联起来形成连贯的思想。

学习编程语言的工作方式大致相同。正如人类语言使用语法规则将词性连接成可理解的表达式一样，Python 使用语法规则将对象连接成可执行的程序。但这不是一个线性过程。就像幼儿学习说话一样，许多事情会同时发生。

从一开始，您就会获得大量“嵌套”知识。如果不了解什么是对象，就无法理解什么是变量；如果不了解值，就无法理解对象；如果不了解数据类型，就无法理解值。因此，如果您浏览初级编程书籍的目录，将看不到呈现信息的一致方法。

在接下来的章节中，我将尝试按逻辑顺序介绍该语言，使每一步都建立在前一步的基础上。不过，有时我们需要在定义函数之前运行它们，或在充分发展概念之前接触它。这没关系。人类通过实践学习，我们擅长利用上下文和插值来填补知识空白。

当然，这篇简短的介绍无法详细涵盖 Python 的所有功能，但它应该能为您独立开始编程打下良好的基础。如果您想要更全面的 Python 介绍，我建议阅读 Python Crash Course, 2nd edition: A Hands-On, Project-Based Introduction to Programming (No Starch Press, 2019) by Eric Matthes。或者，如果您想要更具技术性和硬核的介绍，可以尝试 Learning Python, 5th edition (O'Reilly Media, 2013) by Mark Lutz。要超越初级书籍扩展您的知识，我建议阅读 Beyond the Basic Stuff with Python: Best Practices for Writing Clean Code (No Starch Press, 2021) by Al Sweigart。要查找在线教程、训练营、视频等，请访问 https://wiki.python.org/moin/BeginnersGuide/Programmers。此 wiki 页面包括面向非程序员（https://wiki.python.org/moin/BeginnersGuide/NonProgrammers/）的章节，以及面向具有各种编程经验的人的章节，并将帮助您找到更多资源。我还发现 Real Python 网站（https://realpython.com/）是 Python 教程和信息的绝佳来源。它包含免费和付费内容。

要成为真正的 Pythonista，您会想查看 Python 之禅（https://www.python.org/dev/peps/pep-0020/），这是一套影响 Python 语言设计的 19 条指导原则。根据这些原则，“做某事应该有一种——并且最好只有一种——明显的方法。” 出于提供单一明显“正确方法”并围绕这些做法建立共识的精神，Python 社区发布了称为 Python 增强提案（PEP）的编码惯例。

最重要的是 PEP 8（https://www.python.org/dev/peps/pep-0008/），这是一套用于 Python 代码风格的标准。它包括命名惯例；关于空行、制表符和空格使用的规则；最大行长度；注释格式；等等。其目标是提高代码的可读性，并使其在广泛的 Python 程序中保持一致。另一个有用的风格指南是 PEP 257（https://www.python.org/dev/peps/pep-00257/），它涵盖代码文档。我们将在接下来的章节中查看这两个指南。

最后，如果书籍和在线搜索无法满足您的需求，下一步是向某人寻求帮助。如果没有同事或同学能提供帮助，您可以在网上寻求帮助，要么付费，要么在 Stack Overflow（https://stackoverflow.com/）等免费论坛上寻求帮助。但请注意：这些网站的成员不会轻易容忍愚蠢行为。在发帖之前，请务必阅读他们的“如何提出一个好问题？”页面。您可以在 http://stackoverflow.com/help/how-to-ask/ 上找到有关 Stack Overflow 的建议和指导。





7

## 整数、浮点数和字符串

![](img/3b0a354c7b79ca72ad906e36596b24ff_208_0.png)

在本章中，你将学习表达式和语句之间的区别，发现如何给变量赋值，并熟悉 Python 中最常见的数据类型：整数、浮点数和字符串。在此过程中，你可能会惊讶于使用简单的数学运算可以完成多少编程工作。

在学习本章及后续章节时，我建议运行代码示例，而不仅仅是阅读它们。输入命令将帮助你记住它们，并减少你对编程可能产生的任何顾虑。我将在本入门教程的示例中使用 Spyder 的控制台和文本编辑器。我建议你也这样做，以便可以跟进。如果你需要对这些工具进行复习，请参阅第 3 章了解 Jupyter Qt 控制台，以及第 4 章了解 Spyder IDE。

### 数学表达式

在计算机科学中，*表达式*是求值为单个值的指令。最常见的表达式是数学表达式，例如 1 + 2，其求值为 3。使用 Python，你可以将方程式纳入你的程序中（甚至可以使用交互式控制台作为计算器）。为此，你需要熟悉数学运算符。

### 数学运算符

用于表示动作或过程的符号称为*运算符*。这些符号以某种方式执行函数或操作值。常见的运算符是加号（+）和减号（-），分别用于加法和减法。表 7-1 列出了 Python 中可用的一些数学运算符。其中大部分对你来说应该很熟悉，只有少数例外，我们将在下一部分详细介绍。

| 运算符 | 描述 | 示例 | 结果 |
| :--- | :--- | :--- | :--- |
| + | 加法 | 5 + 3 | 8 |
| - | 减法 | 5 - 3 | 2 |
| * | 乘法 | 5 * 3 | 15 |
| / | 除法 | 5/3 | 1.6666666666666667 |
| // | 除法（地板除或整除） | 5 // 3 | 1 |
| % | 取模（余数） | 5 % 3 | 2 |
| ** | 乘方 | 5**3 | 125 |

除法运算符（/）表示真除法，而_地板除法_（//）返回一个整数，忽略任何小数部分。请注意，地板除法不会向上取整。如果结果是 1.99999，你仍然会得到 1 作为答案。

如果你只想要除法操作的小数部分或_余数_，请使用_模运算_运算符（%）。将余数单独分离出来可能看起来很奇怪，但它很有用。例如，你可以使用它来识别偶数和奇数。在控制台中输入以下代码：

```
In [1]: 4 % 2
Out[1]: 0
```

> **注意** 执行代码的命令将取决于你使用的工具。对于 Jupyter Qt 控制台，这将是按下键盘上的 ENTER（如果你在缩进代码中，则按 SHIFT-ENTER）。

在前一个示例中，使用模运算符将 4 除以 2 返回了 0，这意味着该操作没有余数，因此 4 是偶数。模运算的其他用途包括指示你的程序每隔 n 次执行某个操作，以及将秒转换为小时、分钟和秒。

乘方或_指数_运算符也有一个不直观的特性。你不仅可以将数字乘方，还可以通过在 `**` 运算符后使用小数值来计算根。例如，要计算 9 的平方根，请输入以下内容：

```
In [2]: 9**0.5
Out[2]: 3.0
```

要计算 27 的立方根，请输入：

```
In [3]: 27**(1/3)
Out[3]: 3.0
```

### 赋值运算符

将 Python 用作手持计算器有点像对蚂蚁呼叫空袭。为了使程序真正有用，你需要以可重复使用的方式存储表达式的输出。这就是赋值语句、赋值运算符和变量派上用场的地方。

与求值为单个值的表达式不同，语句执行某些操作。例如，赋值语句会创建一个新变量。变量只是对存储在内存中的数据的引用。在赋值语句中，等号（=）是一个赋值运算符，它将值或表达式赋给变量（图 7-1）。一个简单的示例是 my_name = 'Lee'。

![](img/3b0a354c7b79ca72ad906e36596b24ff_210_0.png)

图 7-1: 赋值语句的基础

在赋值语句中，等号左侧的项目是变量的名称。它充当访问内存中信息的标签。右侧的项目是变量的值。这些值不必是数字。文本数据、项目列表，甚至图像和音乐都可以存储为变量。

既然你了解了赋值语句，让我们使用它们来使数学表达式更持久、更有目的性，方法是将结果赋给变量。由于这是一项非常常见的编程任务，Python 提供了特殊的增量赋值运算符来帮助你，我们将在下一部分讨论。

### 增量赋值运算符

为了方便，你可以组合数学运算符来形成增量赋值运算符，这样你可以同时执行两个操作。以下是不使用增量运算符的示例：

```
In [4]: x = 5
In [5]: x = x + 5
In [6]: x
Out[6]: 10
```

请注意，你可以将变量加到自身上，在控制台中输入变量名将显示其值。在文本编辑器中，你需要使用 print(x) 将值显示在屏幕上。

使用增量赋值运算符（+=），你可以向 x 添加 5，而无需重复 x：

```
In [7]: x += 5
In [8]: x
Out[8]: 15
```

要创建增量赋值运算符，只需在等号（=）之前添加数学运算符（表 7-1）。例如，要将 x 乘以 2，你可以输入以下内容：

```
In [9]: x *= 2
In [10]: x
Out[10]: 30
```

请注意，由于你将每个表达式的结果赋给变量 x，每个表达式都可以在前一个表达式的基础上进行构建。

### 优先级

Python 中的数学表达式使用熟悉的优先级规则（表 7-2）。由括号界定的表达式始终首先执行，同一优先级别中的操作从左到右求值。

表 7-2: 数学优先级

| 级别 | 运算符 | 描述 |
|---|---|---|
| 1（最高） | () | 括号 |
| 2 | ** | 乘方 |
| 3 | -n, +n | 负数和正数参数 |
| 4 | *, /, //, % | 乘法、除法、地板除法、取模 |
| 5 | +, - | 加法和减法 |

以下是优先级的示例。在脑海中跟进，看看你是否得到与 Python 相同的答案：

```
In [11]: 10**2 + (6 - 2) / 2 ** 3
Out[11]: 106.0
```

优先级别会影响你在表达式中使用空格的方式。例如，以下表达式将执行，但你可能会发现它不如前一个版本易读：

```
In [12]: 10 ** 2 + (6-2)/2**3
Out[12]: 106.0
```

你可以在 PEP 8 (https://pep8.org/) 中找到改善表达式可读性的指南。虽然有一些固定规则——例如，永远不要使用多个空格，始终在数学运算符两侧保持相同数量的空格，并在赋值（=）和增量赋值运算符（如 +=）周围使用一个空格——但你大多可以自由使用自己的判断。如果你视力不佳，可能更喜欢使用比推荐更多的空格。

### math 模块

Python 标准库包含一个 math 模块，它提供对底层 C 库函数的访问。函数就像微型程序，执行某项任务或多项任务。它们向你隐藏了这些程序的细节，以便你可以编写更清晰的代码。

要使用函数，请输入函数名，后跟括号。你在括号中输入的值或变量将作为输入传递给函数。我们将在第 11 章更详细地介绍函数，包括如何编写我们自己的自定义版本。

相关函数的组通常被收集到模块中。math 模块让你能够高效地执行常见且有用的数学计算，包括处理阶乘、二次方程以及三角函数、指数函数和双曲函数。它还包括 π 和 e 等常数。可用函数的一个子集列于表 7-3 中。

要使用 math 模块，你首先必须使用 import 语句导入它。你可以将此视为从图书馆借书。由于有成千上万个可用模块，你不希望它们全部默认加载。那将是一次性将图书馆所有书架上的书都倒在你的书桌上。相反，你只需取下你需要的书。导入模块遵循这一原则，与你计算机的内存相关。





## 表 7-3：Python math 模块函数子集

| Function | Description |
|---|---|
| ceil(x) | 返回大于或等于 x 的最小整数 |
| fabs(x) | 返回 x 的浮点数形式绝对值 |
| factorial(x) | 返回 x 的阶乘 |
| floor(x) | 返回小于或等于 x 的最大整数 |
| frexp(x) | 以 (m, e) 对形式返回 x 的尾数和指数 |
| isnan(x) | 如果 x 是 NaN [不是一个数字]，则返回 True |
| exp(x) | 返回 e**x |
| log(x, [b]) | 返回 x 以 b 为底的对数（默认为 e） |
| log2(x) | 返回 x 的以 2 为底的对数 |
| log10(x) | 返回 x 的以 10 为底的对数 |
| pow(x, y) | 返回 x 的 y 次幂 |
| sqrt(x) | 返回 x 的平方根 |
| acos(x) | 返回 x 的反余弦 |
| asin(x) | 返回 x 的反正弦 |
| atan(x) | 返回 x 的反正切 |
| atan2(y, x) | 返回 y / x 的反正切 |
| cos(x) | 返回 x 的余弦 |
| hypot(x, y) | 返回欧几里得范数，sqrt(x**2 + y**2) |
| sin(x) | 返回 x 的正弦 |
| tan(x) | 返回 x 的正切 |
| degrees(x) | 将 x 从弧度转换为角度 |
| radians(x) | 将 x 从角度转换为弧度 |

让我们使用 math 模块来计算 45 度的余弦：

```
In [13]: import math

In [14]: x = math.radians(45)

In [15]: math.cos(x)
Out[15]: 0.7071067811865476
```

首先导入 math 模块，将 45 转换为弧度（Python 中所有三角函数计算都使用弧度），并将结果赋值给变量 x。请注意，你输入模块名称后跟一个点（.），以及带有要转换的角度的 radians() 函数，括号内包含角度。以这种方式使用点称为点表示法。它告诉 Python 使用 math 模块的 radians() 函数。你可以把它看作是表示所有权的撇号：“math 的 radians() 函数。”

最后，在 x 上调用 cos() 函数。你也可以按如下方式将此值赋给变量：

```
In [16]: cos_x = math.cos(x)

In [17]: cos_x
Out[17]: 0.7071067811865476
```

接下来，让我们使用 math 来访问 π 并计算直径为 100 个单位的圆的周长：

```
In [18]: 100 * math.pi
Out[18]: 314.1592653589793
```

math 模块处理基础数学很好，但对于更高级的功能（如微积分），你会想要使用 SymPy 等外部库，我们将在后续章节中介绍。与此同时，要了解更多有关 math 的信息并查看可用函数和常量的完整列表以及详细文档，请访问 https://docs.python.org/3/library/math.html。

> 回忆最近学到的信息有助于你保留知识。花几分钟完成这个简短的测验。你可以在附录中找到答案和建议。

## 测试你的知识

- 1. 判断正误：语句是求值为单个值的计算指令。
- 2. 表达式 12^4 的求值结果为：
  - a. 3
  - b. 48
  - c. 0
  - d. 12.4
- 3. 优先级最高的数学运算符是：
  - a. 幂 (**)
  - b. 地板除 (//)
  - c. 括号 (())
  - d. 负数和正数参数 {-n, +n}
- 4. 编写一行代码，先对 42 开平方，然后将结果提升到 4 次幂。

## 错误消息

一旦你开始编码，就会犯错。一个问题是，计算机比人更死板。在上下文含义、语法甚至拼写方面，你和我可以非常灵活，但对于计算机来说，所见即所得（图 7-2）。

![](img/3b0a354c7b79ca72ad906e36596b24ff_215_0.png)

图 7-2：计算机对一切都按字面意思理解。

你不能像对待人类言语所遵循的语法规则那样灵活地处理 Python 的语法规则。当你尝试在 Python 中执行非法操作（例如用零除以一个数字）时，它会停止执行并显示错误消息，这个过程称为引发异常。让我们看一个人类可以处理但 Python 无法处理的示例：

```
In [16]: 25 / 'five'
---------------------------------------------------------------------------
Traceback (most recent call last):

  File "C:\\Users\\hanna\\AppData\\Local\\Temp\\ipykernel_8852/1797604750.py", line 1, in <module>
25 / 'five'

TypeError: unsupported operand type(s) for /: 'int' and 'str'
```

Python 显示了一条指示 TypeError 的错误消息，因为你试图将整数（int）除以文本字符串（str）。虽然你和我可以轻松猜出正确答案，但 Python 甚至不会尝试，因为你混合了数据类型（稍后将详细介绍）。对 Python 来说，这就像用 25 除以“史蒂夫”一样荒谬。

现在，让我们尝试除以零：

```
In [20]: x = 42 / 0

---------------------------------------------------------------------------
Traceback (most recent call last):

  File "C:\\Users\\hanna\\AppData\\Local\\Temp\\ipykernel_22688/3599633117.py", line 1, in <module>
42 / 0

ZeroDivisionError: division by zero
```

这会引发名副其实的 ZeroDivisionError，并再次提供一个称为回溯的记录，该记录描述了解释器在你的代码中遇到问题的位置。在此示例中，回溯包括导致异常的赋值语句和遇到的错误类型。对于某些错误，它还会提供一个指针 (^) 指示异常发生在行中的位置。

**注意** 在许多情况下，导致问题的是回溯中引用的行之前的那一行。所以，请务必记住向上查看！

了解解释器遇到的错误类型将帮助你在出错时调试代码。表 7-4 列出了你将遇到的一些常见错误类型（更多内容可在 https://docs.python.org/3/library/exceptions.html 中找到）。如果你现在不全都理解，也不用担心。到本入门指南结束时，你应该会更清楚。

| Error type | Thrown when... |
| :--- | :--- |
| SyntaxError | 遇到语法错误。 |
| IndexError | 尝试访问无效索引处的项目。 |
| ModuleNotFoundError | 找不到模块或包。 |
| KeyError | 找不到字典键。 |
| ImportError | 加载模块或包时出现问题。 |
| StopIteration | next() 函数超出迭代器项目。 |
| TypeError | 将操作或函数应用于不适当类型的数据。 |
| ValueError | 函数的参数类型不适当。 |
| NameError | 找不到对象（变量、函数等）。 |
| RecursionError | 超出最大递归深度（长时间运行的循环终止）。 |
| ZeroDivisionError | 除法操作中的分母为零。 |
| MemoryError | 操作耗尽内存。 |
| KeyboardInterrupt | 用户在执行期间按下中断键（例如 Ctrl-C）。 |

错误并非大事。回溯的最后一行包括错误类型和简短说明（例如 NameError: name 'load' is not defined）。如果你将此行复制并粘贴到搜索引擎中，你会找到许多友好的解释，它们比回溯报告和官方文档中提供的过于技术性的解释更易于理解。

稍后，我们将探讨处理某些异常的方法，以便程序在遇到异常时可以继续运行而不是崩溃。在提供的异常不足的情况下，也可以为特定程序编写自定义异常。

## 数据类型

正如错误有类型一样，Python 中的每个值都会自动分配给特定的数据类型。这使得 Python 能够区分字母（如“abc”）和数字（如“123”）。

同样的原则也适用于人类。我们不会尝试将字母相乘（除非我们在做代数）。我们也不会用数字给孩子命名（除非我们是埃隆·马斯克）。无需有意识地思考，我们的大脑会识别不同类型的数据，在对数据进行分类后，我们知道如何使用它。

在计算机科学中，数据类型是一种分类，它规定对象可以持有哪些值（换句话说，什么输入是可接受的）以及如何使用它们（可以对其执行哪些操作，例如将文本转换为小写）。虽然许多编程语言使用静态类型，要求你为创建的任何变量显式声明数据类型，但 Python 使用动态类型，变量可以是任何数据类型，甚至在执行期间更改类型。这使得 Python 是一种更友好的语言，但这也有代价。使用静态类型的语言更擅长捕捉错误，因为它们可以在程序运行前检查数据是否被正确使用。

> **注意** Python 允许使用类型提示进行可选的静态类型。我们不会在此介绍这些内容，但你可以在 https://www.python.org/dev/peps/pep-0484/ 上了解更多信息。

让我们先来看看你将在 Python 中使用的一些内置数据类型（表 7-5）。由于数字和文本几乎出现在每个计算机程序中，这里我们将重点介绍三种数据类型：字符串、整数和浮点数（floats）；我们将在后续章节中介绍其他数据类型。这三种数据类型在表 7-5 中以粗体突出显示。

| Category | Data type | Examples |
|---|---|---|
| 数值类型 | Integer | -1, 0, 1, 4000 |
| 数值类型 | Float | -1.5, 0.0, 0.33, 4000.001 |
| 数值类型 | Complex | a = 4 + 3j |
| 文本类型 | String | 'a', "b", "Hello, world" |
| 序列类型 | Tuple | (2, 5, 'Pluto', 4.56) |
| 序列类型 | List | [2, 5, 'Pluto', 4.56] |
| 序列类型 | Range | range(0, 10, 1) |
| 集合类型 | Set | {2, 5, 'Pluto', 4.56} |
| 集合类型 | Frozenset | frozenset({2, 5, 'Pluto', 4.56}) |
| 映射类型 | Dictionary | {'key': 'value'} |
| 布尔类型 | Bool | True, False |




除表 7-5 中列出的之外，其他二进制类型还包括 Bytes、Bytearray 和 Memoryview。有关所有这些内置类型的更多信息，请访问 https://docs.python.org/3/library/stdtypes.html。

## 访问数据类型

可以使用随 Python 附带的内置 type() 函数来查询数据类型。在括号中输入一个值或变量，如以下代码所示：

```python
In [21]: type(0.5)
Out[21]: float
```

```python
In [22]: type(0)
Out[22]: int
```

也可以使用 isinstance() 函数来检查变量是否是特定数据类型的实例。例如，要检查整数 42 是整数还是字符串，请在括号中输入 42，以及要检查的数据类型，如下所示：

```python
In [23]: x = 42
```

```python
In [24]: isinstance(x, int)
Out[24]: True
```

```python
In [25]: isinstance(x, str)
Out[25]: False
```

就像人脑一样，Python 可以根据上下文识别数据类型。没有小数点的数字被视为整数。带有小数点的数字是浮点数，即使小数点后没有值（例如 5.）。字符串通过将字符括在引号中来识别（例如 "Hello" 或 '123'）。

## 整数

整数类型表示整数，例如 0、42 和 5,280。整数的长度仅受系统最大可用内存的限制。

Python 通过没有小数点来识别整数：

```python
In [26]: whole_number = 42
```

```python
In [27]: type(whole_number)
Out[27]: int
```

处理大数时，可以使用下划线 (_) 分隔千位，例如将 15000000 写作 15_000_000。Python 理解这些值不需要此分隔符，但使用它可以让你更轻松地阅读。它可以减少输入错误，并免去你数大量零的麻烦：

```python
In [28]: 30_000_000 * 2
Out[28]: 600000000
```

本章后面还将介绍如何使输出更易读。

## 浮点数

浮点数（或称浮点型数字）带有小数点。它们包括 0.0、0.42 和 3.14159。使用浮点数可获得 15 到 17 位精度。由于 CPU 需要将数字存储在二进制数系统中，由此产生的微小舍入误差意味着浮点数并不总是完全准确。例如，请注意以下加法会产生额外的 0.00000000000000004：

```python
In [29]: 0.1 + 0.1 + 0.1
Out[29]: 0.30000000000000004
```

如果需要为科学工作获得更精确的精度，可以使用内置的 decimal 模块（https://docs.python.org/3/library/decimal.html）。有关浮点精度的更多信息，请参见 https://docs.python.org/3/tutorial/floatingpoint.html。

## 转换浮点数和整数

使用整数的操作有时返回整数，有时返回浮点数。在控制台中尝试以下操作：

```python
In [30]: x = 42 * 2
```

```python
In [31]: x
Out[31]: 84
```

```python
In [32]: type(x)
Out[32]: int
```

```python
In [33]: y = 42 / 2
```

```python
In [34]: y
Out[34]: 21.0
```

```python
In [35]: type(y)
Out[35]: float
```

尽管大多数整数之间的操作始终产生整数，但除法可能不会（例如 42 / 5）。因为将整数除以整数可能会产生浮点数，Python 会自动将商转换为浮点值，即使结果仍然是整数。

将一种数据类型转换为另一种数据类型的过程称为类型转换。这可以隐式发生，如上一示例所示，也可以显式发生，即使用预定义函数。显式类型转换通常用于用户输入，以确保输入值是后续操作所需的适当类型。

在 Python 中，可以通过多种方式将整数转换为浮点数。一种方法是将它们组合在同一数学运算中。请注意，将浮点值加到整数上会将该整数转换为浮点数：

```python
In [36]: x = 5
```

```python
In [37]: type(x)
Out[37]: int
```

```python
In [38]: x += 0.0
```

```python
In [39]: type(x)
Out[39]: float
```

也可以使用 float() 内置函数进行显式类型转换：

```python
In [40]: x = float(5)
```

如果 x 是整数，以下方法也同样有效：

```python
In [41]: x = float(x)
```

要将浮点数转换为整数，请使用 int() 内置函数：

```python
In [42]: y = 5.8
```

```python
In [43]: y = int(y)
```

```python
In [44]: y
Out[44]: 5
```

请注意，int() 只是丢弃小数部分并保留小数点左侧的整数。如果要考虑任何小数余数，则需要使用四舍五入：

## 四舍五入

要将浮点数四舍五入到最近的整数，而不是仅删除小数部分，请使用内置 round() 函数。在以下示例中，我们使用 round() 将浮点数 5.89 转换为最近的整数 6：

```python
In [45]: y = 5.89
```

```python
In [46]: y = round(5.89)
```

```python
In [47]: y
Out[47]: 6
```

```python
In [48]: type(y)
Out[48]: int
```

round() 函数默认不保留小数位并返回整数。要指定四舍五入的有效位数，请在要四舍五入的值后包含该数字。在以下示例中，我们将 y 变量的值四舍五入到一位小数：

```python
In [49]: y = 5.89
In [50]: y = round(y, 1)
In [51]: y
Out[51]: 5.9
```

由于保留了小数点后的值，y 仍然是浮点数。在交互式控制台中，还可以直接对数字进行四舍五入，而无需变量：

```python
In [52]: round(5.678, 2)
Out[52]: 5.68
```

如果浮点数值正好位于两个整数值之间，则四舍五入函数将奇数向上舍入，偶数向下舍入，如下所示：

```python
In [53]: round(5.5)
Out[53]: 6
In [54]: round(4.5)
Out[54]: 4
```

从前面的示例可以看出，使用数字时应始终注意数据类型。整数在代码处理过程中可以自动转换为浮点数，反之亦然。例如，任何使用浮点数的操作（如 5 * 1.0）或产生浮点数的操作（如 5 / 3）都会生成浮点数。

## 测试你的知识

- 5. 编写一个引发 SyntaxError 的表达式。
- 6. 你预期表达式 `round('Alice')` 会产生什么错误：
  - a. TypeError
  - b. ValueError
  - c. NameError
  - d. SyntaxError
- 7. 将圆周率 pi 四舍五入到五位小数。
- 8. 使用 Python 确定对象 (1, 2, 3) 的数据类型。
- 9. 判断正误：浮点数中有时出现的微小不准确是 Python 特有的问题。

## 字符串

字符串（也称为字符串字面量）是我们所认为的文本值。可以通过它们的引号来识别。编程中最著名的字符串值“Hello, World!”通常是你学习打印的第一个内容。

字符串应用引号括起来，引号标记字符串的开始和结束。在控制台中，输入：

```python
In [55]: a_string = "Hello, World!"
In [56]: print(a_string)
Hello, World!
```

```python
In [57]: type(a_string)
Out[57]: str
```

```python
In [58]: type('1234')
Out[58]: str
```

```python
In [59]: """Multiline strings can be encased in triple quotes
... so you don't have to type the marks over and over
... like a chump. """
Out[59]: "Multiline strings can be encased in triple quotes so you don't have to type the marks over and over like a chump."
```

通常，应将字符串用单引号括起来，但如果需要在字符串中包含单引号（例如撇号），可以使用双引号，如行 In [55] 所示。在行 In [58] 中，请注意，如果数字被引号括起来，则会被视为字符串。如果不将这些数字转换为数值类型（如整数或浮点数），则无法在数学表达式中使用它们。

三引号（“””）允许将字符串跨多行编写。虽然计算机不在意代码行有多长，但人类在意。为了可读性，PEP 8 建议最大行长度为 79 个字符。如果要编写非常长的字符串（例如用于代码内文档），可以在字符串的开头和结尾使用三引号，如行 In [59] 所示。

为了遵循行长度指南，可以使用行延续字符 (\) 在三引号之间换行。但请注意，如果你的

使用单引号或双引号的字符串时，你需要将其放在字符串外部，如下所示：

```python
In [60]: 'Hello, ' \
    ...: 'World!'
Out[60]: 'Hello, World!'
```

三引号还允许你在程序中添加简单的图画，例如用于显示井字棋游戏棋盘位置的网格：

```python
...
0 | 1 | 2
---------
3 | 4 | 5
---------
6 | 7 | 8
...
```

最后，你可以使用 str() 函数将其他数据类型转换为字符串。以下示例将整数转换为字符串：

```python
In [61]: x = 42

In [62]: type(x)
Out[62]: int

In [63]: x = str(x)

In [64]: type(x)
Out[64]: str
```

> 幕后，字符串是 Unicode 中的字符序列，Unicode 是一种国际编码标准，其中每个字母、数字或符号都被分配一个唯一的数值。Unicode 确保世界各地的计算机都将 A 视为 A，将 😊 视为笑脸。

## 转义序列

转义序列是特殊字符，允许你将原本非法的文本插入字符串。在上一节中，我们通过先将字符串用三引号括起来，来包含单引号撇号。使用反斜杠（\）转义字符（在引号内），我们可以专门使用单引号：

```python
In [65]: print('I don\'t have a banana.')
I don't have a banana.
```

请注意，反斜杠不会出现在最终字符串中。要打印反斜杠字符，你需要用另一个反斜杠对其进行转义：

```python
In [66]: print('I don\'t have an apple\\banana.')
I don't have an apple\banana.
```

表 7-6 列出了一些有用的转义序列及其结果。

| 转义序列 | 结果 |
| --- | --- |
| \' | 单引号 (') |
| \" | 双引号 (") |
| \\ | 反斜杠 (\) |
| \a | 响铃 ASCII 贝尔（例如在 Windows 10 中使用 print('\\a')） |
| \n | ASCII 换行（新行） |
| \r | ASCII 回车 |
| \t | ASCII 制表符 |

要查看完整的转义序列列表，请访问 https://docs.python.org/3/reference/lexical_analysis.html 的文档。

## 原始字符串

原始字符串不识别转义序列。当你需要处理大量反斜杠时（例如 Windows 路径名），这些字符串非常有用。在普通字符串中，你必须使用 \\ 转义序列来转义反斜杠，这可能会变得很别扭：

```python
In [67]: print('C:\\Users\\hanna\\anaconda3\\envs')
C:\\Users\\hanna\\anaconda3\\envs
```

使用原始字符串，所见即所得。要使用原始字符串，只需在第一个引号之前给字符串添加 r 前缀即可：

```python
In [68]: print(r'C:\Users\hanna\anaconda3\envs')
C:\Users\hanna\anaconda3\envs
```

## 运算符重载

Python 可以根据运算符是用于数字还是字符串，为某些运算符应用上下文。运算符在不同数据类型上执行不同操作，这被称为运算符重载。听起来不太好，但实际上并非如此。要查看示例，请输入以下代码：

```python
In [69]: "Hello, " + 'world!'
Out[69]: 'Hello, world!'
```

当与字符串一起使用时，+ 加法运算符变成字符串连接运算符。还要注意，空格是合法字符，因此我在 'Hello.' 末尾的单引号前添加了一个空格。或者，空格也可以添加在 world 之前，或者完全分开，如下所示：

```python
In [70]: 'Hello,' + ' ' + 'world!'
Out[70]: 'Hello, world!'
```

同样，当字符串乘以整数时，* 乘法运算符变成字符串复制运算符：

```python
In [71]: 'Ha' * 7
Out[71]: 'HaHaHaHaHaHaHa'
```

这在脚本绘图中很有用，例如在代码中生成分隔线：

```python
In [72]: '-' * 20
Out[72]: '--------------------'
```

当然，你不能轻易在不同数据类型之间混合使用这些运算符。例如，你不能将数字添加到字符串，也不能将两个单词相乘。

## 字符串格式化

在许多情况下，你希望创建一个包含其他字符串的字符串。例如，你可能希望在 print() 函数中引用一个变量。格式化字符串（也称为 f 字符串）使这变得容易。你只需在字符串前加上 f 前缀，并将变量名放在花括号中，如下所示：

```python
In [73]: solute = 'salt'

In [74]: solvent = 'water'

In [75]: print(f'{solute} dissolves in {solvent}')
salt dissolves in water
```

**注意** 如果你在控制台中工作，可以省略 print() 函数并直接应用 f 字符串（例如：f'{solute} dissolves in {solvent}'）。

在 f 字符串中，花括号内的表达式在运行时求值：

```python
In [76]: print(f'The circumference of a 10-inch circle is {10 * 3.14159}')
The circumference of a 10-inch circle is 31.4159
```

你还可以使用 f 字符串指定文本的对齐方式，从而创建表格式输出。在以下示例中，保留了 25 个空格，< 将这些空格左对齐，^ 使文本居中，> 将文本右对齐：

```python
In [77]: print(f'{"output2": <25}')
   ...: print(f'{"output2": ^25}')
   ...: print(f'{"output3": >25}')
output1
output2
   output3
```

你可以使用 f 字符串格式化数值。要为长数字添加逗号，请使用此格式：

```python
In [78]: long_number = 93000000

In [79]: print(f'{long_number:,}')
93,000,000
```

要使用指数记数法，请使用 e 限定符：

```python
In [80]: speed_of_light = 299792458

In [81]: print(f'{speed_of_light:e}')
2.9979245e+08
```

要将数字格式化为特定精度，请使用 f 限定符。例如，要将欧拉数 e 打印到三位小数，请输入：

```python
In [82]: e = 2.718281828459045

In [83]: print(f'{e:.3f}')
2.718
```

要将数字转换为百分比，请使用 % 限定符。包含一个数字以指定要保留的小数位数：

```python
In [84]: num = 0.456

In [85]: print(f'{num:.2%}')
45.60%
```

正如你所见，只要变量名有意义，f 字符串就能让代码非常易读。

## 测试你的知识

- 10. 如果 x = '30_000_000'，x 的数据类型是什么？
- 11. 在 Jupyter Qt 控制台中运行代码 f'{3.14159:.2f}' 的结果是以下哪项？
  - a. '.3.14'
  - b. '3.14,159'
  - c. '3.14159e+00'
  - d. '314.15%2'
- 12. 在文本编辑器中画一只猫头鹰并将其打印到屏幕上。每行代码不得超过 79 个字符。
- 13. 编写一个程序，将 1,824 秒转换为分钟和秒，然后打印结果。

## 字符串切片

字符串中的每个字符都有一个唯一的索引，用于定位它在字符串中的位置。你可以将其视为字符的地址。Python 从 0 开始计数；因此，字符串中第一个字符的索引是 0，而不是 1。

在控制台中，输入以下内容以检索字符串 'PYTHON' 中的第一个字符和最后一个字符：

```python
In [86]: x = 'PYTHON'
```

```python
In [87]: x[0]
Out[87]: 'P'
```

```python
In [88]: x[5]
Out[88]: 'N'
```

要使用索引，请输入变量名（例如 x）以及你想要的索引，放在方括号（[]）中。请注意，尽管 PYTHON 有六个字符，但最后一个索引是 5，同样是因为 Python 从 0 开始计数。

如果你请求超出字符串末尾的索引，你会得到（非常常见的）索引超出范围错误：

```python
In [89]: x[6]
Traceback (most recent call last):
File "<ipython-input-89-04aa5bc9ece>", line 1, in <module>
x[6]
IndexError: string index out of range
```

你也可以使用索引对字符串（以及许多其他数据类型）进行 _切片_。切片允许你将字符串切成更小的片段。例如，你可以取前三个字符、最后两个字符、中间的一个字符，等等。

要切片字符串，请输入包含你感兴趣的字符的端点。例如，要获取 PYTHON 中的前三个字符，请输入以下内容：

```python
In [90]: x[0:3]
Out[90]: 'PYT'
```

请注意，你得到的是索引 0、1 和 2 处的字符，但不包括索引 3。切片时，Python 获取 _直到_ 但 _不包括_ 结束索引的所有内容。

由于起始索引和结束索引使用非常频繁，Python 提供了一种简写技术，即省略这些索引。重新运行前面的代码，省略 0：

```python
In [91]: x[:3]
Out[91]: 'PYT'
```

要返回整个字符串，你可以只使用冒号：

```python
In [92]: x[:]
Out[92]: 'PYTHON'
```

你还可以通过指定步长来在字符串中采取更大的步幅。默认步长为 1。如果你想从开头开始，每次取一个字符，请添加另一个冒号，后跟步长 2：

```python
In [93]: x[::2]
Out[93]: 'PTO'
```

需要额外的冒号是因为我们使用的是语法 x[start:end:step]。当未提供任何值时，Python 默认获取起始和结束索引，以方便使用。

你可以向前或向后对字符串进行切片。要逆向切片，你使用负索引。例如，如果你只想要字符串的末尾部分，可以在切片时使用负索引。要分别获取最后一个字符和最后三个字符，请输入：

```python
In [94]: x[-1]
Out[94]: 'N'
```

```python
In [95]: x[-3:]
Out[95]: 'HON'
```

请注意，逆向中的“第一个”索引是 -1，而不是你可能期望的 0。



要逆序打印字符串，请使用 -1 逐个字符向后步进：

```
In [96]: x[::-1]
Out[96]: 'NOTYTP'
```

## 成员运算符

in 和 not in 运算符用于判断字符或子字符串是否存在于字符串中。例如：

```
In [97]: 'e' in 'scientist'
Out[97]: True
```

```
In [98]: 'engineer' not in 'I am a scientist'
Out[98]: True
```

此功能与条件语句配合使用非常有用，我们将在后面详细介绍。例如，如果你想知道 'Waldo' 是否是变量 x 中字符串的一部分，可以输入以下内容：

```
In [99]: x = "Here's Waldo!"
In [100]: if 'Waldo' in x:
    ...
    print("I found Waldo!")
I found Waldo!
```

## 字符串方法

数据类型的一个好处是它们自带方法（一种函数），可帮助你操作它们。方法表示数据类型可以执行的操作。例如，虽然 in 运算符告诉你字符或子字符串存在，但它不会告诉你出现了多少次。如果你想计算出现次数，可以使用 count() 方法。

要统计字符串 “I am a scientist.” 中小写 “i” 出现的次数，请输入字符串（或代表字符串的变量），后跟一个点（.），然后是 count() 方法，并在括号中放入要查找的字符或子字符串：

```
In [101]: 'I am a scientist'.count('i')
Out[101]: 2
```

Python 自带一长串字符串方法（参见 https://docs.python.org/3/library/stdtypes.html#string-methods/）。一些更常用的方法列于表 7-7 中。你应该用你的特定字符串或子字符串替换粗体文本。斜体文本是可选的。例如，如果你选择忽略它们，start 和 end 索引选项默认分别为字符串的起始和结束索引。

### 表 7-7：常用字符串方法

| Method | Description |
| --- | --- |
| str.capitalize() | 将首字符大写，其余小写 |
| str.count(sub, start, end) | 计算字符或子字符串出现的次数 |
| str.endswith(suffix, start, end) | 如果字符串以指定后缀结尾，则返回 True |
| str.find(sub, start, end) | 返回在切片中找到子字符串的最低索引 |
| str.isalnum() | 如果所有字符串字符都是字母数字，则返回 True |
| str.isalpha() | 如果所有字符串字符都是字母，则返回 True |
| str.isdigit() | 如果所有字符串字符都是数字，则返回 True |
| str.islower() | 如果所有字符串字符都是小写，则返回 True |
| str.isupper() | 如果所有字符串字符都是大写，则返回 True |
| str.lower() | 将所有带大小写的字符更改为小写 |
| str.replace(old, new, count) | 用新子字符串替换旧子字符串 |
| str.split(sep=None, maxsplit=-1) | 以 'sep' 字符为分隔符返回单词列表 |
| str.startswith(prefix, start, end) | 如果字符串以指定前缀开头，则返回 True |
| str.strip(chars) | 删除前导和尾随字符；如果未指定字符，则删除空白 |
| str.title() | 将每个单词的首字符大写 |
| str.upper() | 将所有带大小写的字符更改为大写 |

由于字符串是不可变（unchangeable）的，这些方法返回字符串的副本，而不是修改原始对象。在控制台中输入以下内容：

```
In [102]: x = 'string'

In [103]: print(x.upper())
STRING

In [104]: x
Out[104]: 'string'
```

在此示例中，你将小写字符串 'string' 赋值给变量 x。然后在打印时对 x 调用了 upper() 字符串方法。Python 能够看到并使用大写字符串，但当你稍后使用 x 变量时，它仍保持原始小写形式。

要使 x 始终引用大写字符串，你需要将其重新赋值给自身，如下所示：

```
In [105]: x = x.upper()
```

```
In [106]: x
Out[106]: 'STRING'
```

要看字符串不可变性的另一个示例，让我们尝试使用索引将 'STRING' 中的 I 改为 A：

```
In [107]: x[3] = 'A'
---------------------------------------------------------------------------
Traceback (most recent call last):
  File "c:\python-input-106-124534701d6c6", line 1, in <module>
x[3] = 'A'
TypeError: 'str' object does not support item assignment
```

这引发了 TypeError，因为字符串数据类型是不可变的。（某种程度上）绕过不可变性，使用 replace() 方法，这需要创建一个新变量：

```
In [108]: old_string = "I'm the old string."
In [109]: new_string = old_string.replace('old', 'new')
In [110]: new_string
Out[110]: "I'm the new string."
```

split() 方法将字符串拆分并返回列表数据类型（在第 9 章中介绍）。例如：

```
In [111]: caesar_said = 'Tee-hee, Brutus.'
In [112]: words = caesar_said.split()
In [113]: print(words)
Out[113]: ['Tee-hee,', 'Brutus.']
```

如果你仔细查看结果，会注意到标点符号与单词连在一起。默认情况下，split() 使用空格作为分隔符来拆分字符串。你也可以指定分隔符，例如连字符，或者如下面的示例，带尾随空格的逗号：

```
In [114]: words = caesar_said.split(sep=', ')
In [115]: words
Out[115]: ['Tee-hee', 'Brutus.']
```

请注意，与 Out[113] 行相比，逗号不再附加到 Tee-hee，但句点仍附加到 Brutus 项。

要去除标点符号，请导入 string 模块（其中包含 punctuation 字符串），并使用内置 translate() 函数将其消除：

```
In [116]: from string import punctuation
```

```
In [117]: print(punctuation)
!"#$%&'()*+,-./:;<=>?@[\]^_`{|}~
```

```
In [118]: no_punc = caesar_said.translate(str.maketrans('', '', punctuation))
```

```
In [119]: no_punc
Out[119]: 'Teehee Brutus'
```

maketrans() 方法接受三个参数；前两个是空字符串 ("")，第三个是要删除的标点符号列表。这告诉函数将所有标点符号替换为 None。

现在，你可以按空白拆分字符串，只获取单词列表：

```
In [120]: no_punc.split()
Out[120]: ['Teehee', 'Brutus']
```

请注意，Out[120] 行中剩余的逗号是列表的一部分，用于分隔列表中的项目，例如 Teehee 和 Brutus。它不计入字符串的一部分。还请注意，Teehee 中缺少连字符。这是因为 punctuation 字符串包含连字符。

使用 Python 从字符串中去除不需要的字符有很多种方法。处理大量文本时，你会想使用正则表达式（regex）或自然语言处理库。这些工具专为文本处理而设计，我们将在第 15 章中探讨其中一些工具。

## 测试你的知识

- 14. 运行以下代码的结果是什么
  'latchstring'[2:8]？
  - a. 'atchstr'
  - b. 'tchstr'
  - c. 'gnirts'
  - d. 'atchst'

- 15. 要获取字符串值的子集，应使用：
  - a. 负索引
  - b. 字符串迭代
  - c. 增量运算符
  - d. 字符串切片

- 16. 运行代码 'latchstring'[12] 的结果是：
  - a. SyntaxError
  - b. StopIteration 错误
  - c. IndexError
  - d. ValueError

- 17. 使用之前的 caesar_said 示例，使用 translate() 函数删除所有标点符号，但连字符除外。

- 18. 将字符串 'impractical python projects' 转换为 'title' 格式。

## 摘要

在本章中，你了解到 *表达式* 是求值为单个值的指令，如数学公式。*语句* 表达要执行的某些操作，但不求值。*运算符* 是用于表示动作或过程的符号，用于执行函数或以某种方式操作值。

你还了解到，*变量* 是存储在内存中的数据的标签。变量具有 *名称* 和 *值*。Python 中的每个值都会自动分配一个 *数据类型*，你了解了三种最基本的类型：*整数*、*浮点数* 和 *字符串*。

在下一章中，你将了解更多关于变量的内容，变量是让你连接到并操作数据的对象。




# 8

# 变量

![](img/3b0a354c7b79ca72ad906e36596b24ff_234_0.png)

变量是初学者程序员需要理解的最重要概念之一，因此本章将详细探讨这些特性。从技术角度来说，变量是用于存储值的保留内存位置。它是指向内存中对象的引用或指针，但并非对象本身。变量让你能够访问和操作每个对象相关的元数据（属性）和功能（方法）。

在上一章中，你学习了如何为变量赋值。在本章中，你将了解更多关于赋值语句的内容，发现如何清晰地命名变量，使用内置函数获取用户输入，并练习比较两个变量。

### 变量具有标识

Python 将数据和操作该数据的函数封装为名为 *对象* 的命名实体。作为语言的基本构建块，Python 中的一切都是对象，每个对象都有一个 *标识*（内存地址）、一个 *类型* 和一个 *值*。数字 42 是对象，句子 "Hello, world!" 也是对象。对象的标识和类型永不改变，但其值有时可以更改。

变量可以被视为对象的标签。正如你可以被多个名字和昵称所称呼（图 8-1），Python 中的对象也可以被许多变量引用。

![](img/3b0a354c7b79ca72ad906e36596b24ff_235_0.png)

图 8-1：我们可以有多个名字；Python 中的对象也是如此。

当你使用赋值语句（例如 x = 5）时，变量 x 被初始化为等号右侧对象的引用。它还被赋予一个整数作为标识。这个数字对所有现有对象都是唯一的。你可以使用 Python 自带的内置 id() 函数来查看这个数字。请注意，你在计算机上看到的 ID 编号可能与我的不同。

```
In [1]: x = 5
```

```
In [2]: id(x)
Out[2]: 140718638636928
```

你可以通过为变量赋予新值来覆盖它：

```
In [3]: x = 15
```

```
In [4]: id(x)
Out[4]: 140718638637248
```

重新赋值后的 x 现在具有新的标识。在第一个示例中，变量 x 是值为 5 的整数对象的引用。当你用新值 15 覆盖 x 时，旧对象继续存在，但如果没有变量引用它，其引用计数将归零。此时，它将被垃圾回收，即 Python 定期回收不再使用的内存块的过程。在某些其他语言中，你必须在代码中手动指定和释放内存分配。Python 能够自动管理内存并“清理自己的烂摊子”，这使其成为一种非常友好的语言！

由于变量只是引用，多个变量可以指向同一个对象：

```
In [5]: x = 42

In [6]: id(x)
Out[6]: 140718638638112

In [7]: y = x

In [8]: y
Out[8]: 42

In [9]: id(y)
Out[9]: 140718638638112
```

在第 In [7] 行将 x 赋值给 y 后，两个变量现在引用同一个对象，这一点从它们具有相同的标识可以看出。这种内存高效的行为称为别名。

如果你覆盖 x，其标识将改变，但 y 仍将指向“旧”对象：

```
In [10]: x = 50

In [11]: id(x)
Out[11]: 140718638638368

In [12]: y
Out[12]: 42

In [13]: id(y)
Out[13]: 140718638638112
```

因此，旧对象的引用计数大于一，因此在垃圾回收期间不会被删除，并将保留供你在表达式、函数等中使用。

### 赋值给变量

在 Python 中，将值赋给变量称为绑定。除了使用简单的“x = y”方法为变量赋值外，你还可以使用表达式、运算符重载、函数等方式。基本上，值以及返回值的事物都可以赋给变量。

### 使用表达式

表达式的结果可以赋给变量：

```
In [14]: x = 6 * 7

In [15]: x
Out[15]: 42
```

### 运算符重载

同样，在为变量赋值时，你可以使用运算符重载。如前一章所讨论，运算符重载是指运算符能以不同方式处理不同数据类型的能力。经典示例是使用 + 号来添加数字 *和* 连接字符串。

运算符重载可以直接用于字符串或其他变量。这里，我们将其用于字符串：

```
In [16]: name = 'Hari' + 'Selden'

In [17]: print(name)
Hari Selden
```

同样，使用变量：

```
In [18]: first_name = 'Hari'

In [19]: surname = 'Selden'

In [20]: full_name = first_name + ' ' + surname

In [21]: print(full_name)
Hari Selden
```

在第 [20] 行，请注意我在名字之间添加了一个空格。如果没有它，输出将是 HariSelden。

以下是运算符重载的另一个示例：

```
In [22]: repeat_name = (full_name + ' ') * 5

In [23]: print(repeat_name)
Hari Selden Hari Selden Hari Selden Hari Selden Hari Selden
```

请注意你可以对运算符使用优先级。要查看影响，请再次运行第 [22] 行，*不带*括号并打印结果。

### 使用函数

虽然我们还没有介绍它们，但你可以在赋值语句中使用函数。这里，我们将使用内置的 count() 字符串方法配合赋值语句：

```
In [24]: number_of_y_in_python = 'Python'.count('y')

In [25]: number_of_y_in_python
Out[25]: 1
```

在这种情况下，count() 方法返回了值 1，然后将其存储在变量中。

### 链式赋值与驻留

你可以使用链式赋值同时将相同的值赋给多个变量：

```
In [26]: answer_to_life = answer_to_the_universe = answer_to_everything = 42
```

有趣的是，Python 并不会为这些变量中的每一个创建新对象；它们都具有相同的标识：

```
In [27]: id(answer_to_life)
Out[27]: 140718644390624

In [28]: id(answer_to_the_universe)
Out[28]: 140718644390624

In [29]: id(answer_to_everything)
Out[29]: 140718644390624
```

为了提高处理速度，Python 在启动时会创建一个小的内存地址缓存。它将其中一些用于一系列小整数值（-5 到 256）。使用引用而非相等对象的副本的编程实践称为驻留。缓存中不存在的较大值将获得新地址。例如：

```
In [30]: big_var1 = 5**9

In [31]: big_var2 = 5**9

In [32]: id(big_var1)
Out[32]: 2642973757040

In [33]: id(big_var2)
Out[33]: 2642973756016
```

某些字符串也会被 Python 作为一种优化进行驻留。在编译 Python 代码时，变量名、函数名和类名等标识符会被驻留。其他字符串也可能被驻留。Python 会自动按代码逐个做出此决定。

字符串驻留的一个优点是，在比较两个变量时，Python 可以比较内存地址。这比逐个字符比较字符串更快。

通常，Python 的默认驻留已足够，但你绝不应依赖它。如果你需要确保字符串被驻留，请导入系统模块（import sys）并使用 sys.intern() 方法，在括号中放入你的字符串（参见 https://docs.python.org/3/library/sys.html）。

### 使用 f-字符串

你可以将 f-字符串（参见第 192 页的“字符串格式化”部分）与变量一起使用。只需在赋值前加上 f，后跟一个起始单引号或双引号。将要使用的变量放在花括号内，然后添加结束引号。示例如下：

```
In [34]: first_component = 'hydrogen'
In [35]: second_component = 'sulfide'
In [36]: compound = f'{first_component} {second_component}'
In [37]: print(compound)
hydrogen sulfide
```

你甚至可以在赋值语句中格式化字符串。例如：

```
In [38]: compound = f'{first_component.title()} {second_component.title()}'
In [39]: print(compound)
Hydrogen Sulfide
```

在这种情况下，我们在花括号中的每个变量上调用了 title() 字符串方法。该方法将单词的首字母大写，并将其余字母转换为小写。

### 命名变量

程序被阅读的次数远多于被编写的次数。你的代码应尽可能易读，不仅是为了其他用户，也是为了你自己。几个月后回到自己编写的程序却完全不明白它是如何工作的，这种情况太常见了。

一句常见的说法是“代码应该是自文档化的”。这意味着读者应该能够在不依赖解释性注释的情况下理解你的代码。为了使你的代码“自文档化”，你需要非常注意如何命名变量。这包括确保你的名称合法，并使其尽可能逻辑清晰且简洁。

命名变量有三条主要规则：

- 变量只能包含字母、数字或下划线（_）
- 第一个字符不能是数字
- 名称不能是保留关键字





## 保留关键字

Python 为自身使用保留了一组关键字（表 8-1）。你不能将这些关键字用作变量名、函数名或任何其他标识符。

## 表 8-1: Python 的保留关键字

| 关键字 | 描述 |
| :--- | :--- |
| and | 逻辑运算符 |
| as | 用于为导入的模块或工具创建别名 |
| assert | 用于调试 |
| async | 用于定义异步函数 |
| await | 指定异步函数中将控制权交还给事件循环的点 |
| break | 跳出循环 |
| class | 用于在面向对象编程中定义类 |
| continue | 继续循环的下一次迭代 |
| def | 定义函数 |
| del | 删除对象 |
| elif | else-if 条件语句 |
| else | 条件语句 |
| except | 关于如何处理异常的指令 |
| False | 布尔值 |
| finally | 用于无论是否有异常都会执行的代码块 |
| for | 创建 for 循环 |
| from | 导入模块的特定部分 |
| global | 声明全局变量 |
| if | 条件语句 |
| import | 加载模块 |
| in | 检查值是否存在 |
| is | 测试两个变量是否相等 |
| lambda | 即时创建匿名函数 |
| None | 空值 |
| nonlocal | 声明非局部变量 |
| not | 逻辑运算符 |
| or | 逻辑运算符 |
| pass | 不执行任何操作的语句 |
| raise | 引发异常 |
| return | 退出函数并返回一个值或多个值 |
| True | 布尔值 |
| try | 构建 try/except 语句 |
| while | 创建 while 循环 |
| with | 简化异常处理；加载后自动关闭文件 |
| yield | 挂起生成器函数并返回一个值 |

你不需要背诵所有这些关键字；如果你尝试将其中一个用作变量名，Python 会引发 SyntaxError。如果你尝试将值 5 赋给 pass 关键字，会发生以下情况：

```
In [40]: pass = 5
  File "<ipython-input-40-85539e450a32>", line 1
    pass = 5
    ^
SyntaxError: invalid syntax
```

你也可以通过 Python 查看关键字列表。只需运行 `import keyword`，然后运行 `keyword.kwlist`。

除了关键字之外，你还应避免使用 Python 内置函数的名称（如 `print()` 或 `id()`）作为变量名。不过，并没有什么机制能阻止这种情况发生。例如：

```
In [41]: print = 5

In [42]: print
Out[42]: 5
```

你会后悔这样做，因为 print 现在指的是整数 5。如果你尝试使用 print() 函数，Python 会引发错误：

```
In [43]: print("hello, World")
Traceback (most recent call last):
  File "<ipython-input-43-223c92d0779>", line 1, in <module>
    print(print)
TypeError: 'int' object is not callable
```

要修复这个问题，你需要使用 `del(print)` 删除 print 变量。这将恢复 print() 函数并使其重新工作。

这些函数名称中有很多你可能会想使用，例如 min、max、sorted、list、set、slice 和 sum。我们将在第 11 章中查看这些内置函数及其用途的列表。与此同时，命名变量时只需留意即可。Spyder 的控制台和文本编辑器会用独特的颜色高亮这些特殊名称。我无法在黑白书中展示这一点，但你可以在控制台中输入以下代码亲自查看：

```
In [44]: spam = 42

In [45]: list
```

spam 变量的颜色应该与 list 变量不同，因为 list 是内置函数名。如果 list 在你的控制台中显示为紫色，请避免为变量使用紫色名称。

> **注意**
>
> 如果你坚持使用保留关键字或内置函数名，可以通过在变量名后添加下划线来避免冲突，例如 `sum_`、`max_` 或 `class_`。更好的做法是在下划线后添加描述符，例如 `max_pressure`。大家都受益！

## 变量区分大小写

Python 是一种区分大小写的编程语言。不仅要正确拼写变量名才能访问它们，还必须使用相同的大小写字母排列。例如：

```
In [46]: declaration = 80

In [47]: print(declaration)

80
```

```
In [48]: print(Declaration)
Traceback (most recent call last):
  File "<ipython-input-48-d1839757958b>", line 1, in <module>
    print(Declaration)
NameError: name 'Declaration' is not defined
```

由于首字母大写，Python 不认识 Declaration 变量，因此会引发 NameError。

## 命名变量的最佳实践

以下是一些确保变量名符合 Python 风格的建议。你也可以在 Python 的 PEP8 风格指南中找到关于命名约定的章节：https://pep8.org/#naming-conventions/。

应该使用下划线（_）来分隔变量名中的单词。例如：

```
In [49]: the_answer_to_life_the_universe_and_everything = 42
```

在大多数情况下，你还应该使用小写字符，并将大写字母保留用于特殊对象，例如常量。常量是在程序执行期间不应更改的值，你可以通过全大写命名变量来让其他人知道该变量表示常量。

例如，要将光速赋给常量，可以使用以下代码：

```
In [50]: SPEED_OF_LIGHT = 299_792_458
```

Python 中的常量具有上下文含义，Python 解释器并不强制执行。仅使用全大写命名只是为了提醒其他程序员你的意图。否则，常量可以像任何其他变量一样被覆盖。

变量名应当逻辑清晰且具有描述性，但应尽量使用尽可能少的字符来实现这一目标。长变量名不仅难以输入，还可能导致行换行，使代码难以阅读。

以下是一个过于明确的名称示例：

```
In [51]: distance_from_earth_to_the_sun_in_kilometers = 149_597_870
```

有几种方法可以缩短这个名称，例如：

```
In [52]: earth_sun_distance_km = 149_597_870
```

或：

```
In [53]: earth_to_sun_km = 149_597_870
```

或者，你可以在不可执行的注释中包含重要信息，例如单位。这些注释将帮助你控制变量名的长度。我们将在第 14 章中探讨注释，但以下是一个内联注释示例：

```
In [54]: SPEED_OF_LIGHT = 299_792_458 # Meters per second in a vacuum.
```

Python 会忽略 # 标记后的所有文本，但阅读你代码的人将能够从变量名中获取更多信息。

命名变量是一项优化练习。你会惊讶于自己多么经常可以回到程序中并改进名称。不过，你应该避免走极端，因为过度优化很容易。如果你习惯使用英制单位，你可能会认为 mps 表示英里每秒，但对世界上大多数人来说，它表示米每秒。

同样，避免使用以数字后缀结尾的变量，例如 step1 或 step2。这些名称没有意义，如果你添加或删除步骤，就需要重构整个程序。最好使用引用步骤的描述性名称，例如 denoised_image 或 kalman_filtered。此外，永远不要在名称中使用 final。这会惹恼众神，而且你肯定在“final”之后还需要另一个变量。

你还应避免将字符“l”（小写字母 L）、“O”（大写字母 O）或“I”（大写字母 I）用作单字符变量名。这些字符容易与数字 1 和 0 混淆。事实上，你应完全避免使用单字符名称，除非该单字母值是普遍理解的，例如使用 x 和 y 表示笛卡尔坐标值。在进行简单的教程练习时（如我们在此处使用的练习），使用短名称也是可以接受的。

## 管理动态类型问题

在上一章中，我们讨论了 Python 是一种动态类型语言，这意味着 Python 可以使用上下文来分配数据类型，变量没有固定类型。这可能导致复杂且难以调试的代码，因为名为 x 的变量在程序的不同位置可能代表整数、字符串，甚至是函数。

管理此问题的一种方法是在变量更改数据类型时更改变量名。比较以下代码：

```
In [55]: x = '42'
In [56]: x = int(x)
In [57]: x = float(x)
In [58]: type(x)
Out[58]: float
```

与以下代码：

```
In [59]: x_string = '42'
In [60]: x_integer = int(x_string)
In [61]: x_float = float(x_integer)
In [62]: type(x_float)
Out[62]: float
```

在两个示例中，x 变量最初是字符串，最终变为浮点数。然而，第二个示例中仔细且周到的命名实践可以帮助你跟踪发生了什么，即使程序有许多分支和循环，且赋值语句相隔多行。

通过 Spyder 获得的 linter（例如 Pylint (https://pylint.org/)）会在你将变量重新赋值为不同类型时提醒你。

没有理由重复使用变量名，因为每次赋值都会创建一个新对象。你也不需要像前一个示例那样明确，在名称中包含数据类型。重要的是，当你更改数据类型时更改名称。





## 处理无关紧要的变量

用作占位符的变量通常使用单个小写字母命名，通常是 "i"。下面是使用 for 循环的示例（我们将在第 10 章中介绍）：

```
In [63]: for i in 'Python':
   ...:     print(i)
   ...
p
y
t
h
o
n
```

记住在 print(i) 后使用 SHIFT-ENTER 在 Qt 控制台中执行代码。

虽然从技术上讲，这种策略没有任何问题，但检查代码是否符合 PEP8 指南的 linter（如第 4 章中讨论的）会将 i 标记为“未使用的变量”。虽然你可以忽略这一点，但这会让人感到烦恼。

为了避免违反编码标准，你可以使用下划线作为临时变量名，如下例所示：

```
In [64]: for _ in 'Python':
   ...:     print(_)
   ...
p
y
t
h
o
n
```

这将使 linters 保持安静和满意。

## 测试你的知识

- 1. 哪些变量名是有效的？
  - a. _sleeve
  - b. b:549
  - c. light-speed
  - d. 0579
- 2. 推荐用于常量的命名风格是什么？
  - a. GravConstant
  - b. GRAV_CONSTANT
  - c. GRAV_constant
  - d. grav_constant
- 3. 什么时候应该使用单下划线作为变量名？
  - a. 当你想使用保留关键字时
  - b. 当你想保持变量私有时
  - c. 当你需要迭代占位符时
  - d. 当你想不出好名字时
- 4. 当你更改变量的数据类型时，你应该 _______。
- 5. 创建一个新变量，然后删除它。

## 获取用户输入

到目前为止，我们一直在给变量赋值。在许多情况下，你希望直接从用户那里获取输入；例如，用于单位换算程序。由于这是一种非常普遍的做法，Python 提供了内置的 input() 函数。其工作原理如下：

```
In [65]: first_name = input('Enter your first name: ')
Enter your first name: Robert
```

```
In [66]: first_name
Out[66]: 'Robert'
```

input() 函数接受一个问题，称为提示符，并将其呈现给用户。这个提示符应尽可能明确，以便用户知道要输入什么（以及以什么格式输入）。然后该函数会暂停程序，直到用户输入一个值。由于该函数期望字符串，因此你不需要在 input() 函数返回字符串时使用引号，这意味着数字可能需要根据程序对输入的处理方式转换为整数或浮点数。要进行转换，请在赋值语句中调用 int() 或 float() 函数。例如，要确保 age 变量是整数，请输入以下内容：

```
In [67]: age = int(input("Enter your age in years: "))
```

输入您的年龄（以年为单位）：42

```
In [68]: type(age)
Out[68]: int
```

你可能还希望输入保持一致。由于 Python 区分大小写，因此通常还会将输入转换为小写，以避免以后出现任何问题。在控制台中输入以下内容：

```
In [69]: name = input("Enter your full name: ").lower()
```

输入您的全名：Cheshire Walkingstick

```
In [70]: print(name)
cheshire walkingstick
```

在这种情况下，我们调用了 lower() 字符串方法来自动将输入转换为小写。

> **注意**
> 当您的程序与实际人类用户交互时，凡是可能出错的事都会出错。没有什么能阻止用户将年龄输入为“四十二”而不是“42”。幸运的是，Python 提供了 while 循环、try 语句和条件语句等机制，可让你检查输入中的错误，并直接修复问题或要求用户以程序期望的格式重新输入值。我们将在后续章节中探讨这些内容。

input() 函数是获取用户输入的一种相当原始的方式。稍后，在本书中，我们将探讨更复杂的方法，例如使用带有菜单、单选按钮、文本框等的 GUI。

## 使用比较运算符

Python 提供比较运算符，也称为关系运算符（参见表 8-2），可让你比较变量并确定它们之间的关系。每个运算符返回 True 或 False。

| 运算符 | 描述 | 示例 |
|---|---|---|
| == | 如果值相等，则条件为 True | (a == a) is True |
| != | 如果值不相等，则条件为 True | (a != b) is True |
| <> | 如果值不相等，则条件为 True | (a <> b) is True |
| > | 如果左值大于右值，则为 True | (2 > 6) is False |
| < | 如果左值小于右值，则为 True | (2 < 6) is True |
| >= | 如果左值大于或等于右值，则为 True | (2 >= 6) is False |
| <= | 如果左值小于或等于右值，则为 True | (2 <= 6) is True |
| is | 对象标识 | (a is a) is True |
| is not | 否定的对象标识 | (a is not b) is True |

运算符从左到右求值。例如，要检查 10 是否大于 2：

```
In [71]: 10 > 2
Out[71]: True
```

比较运算符求值为布尔数据类型，该类型有两个值：True 和 False。这些值始终大写，并且不像字符串，不需要引号。你可以像检查其他任何值一样检查它们的类型：

```
In [72]: type(False)
Out[72]: bool
```

由于计算机使用二进制，True 表示 1（或 1.0），False 表示 0（或 0.0）。你可以在控制台中自行测试，如下所示：

```
In [73]: a = True
In [74]: int(a)
Out[74]: 1
```

```
In [75]: b = False
In [76]: float(b)
Out[76]: 0.0
```

从这个例子可以看出，你可以将布尔值存储在变量中，在表达式中使用它们，并将它们转换为整数和浮点数而不会引发异常。

前两个运算符（都用于求等）适用于任何数据类型：

```
In [77]: 42 == 42
Out[77]: True
```

```
In [78]: 'Steve' == 'Steve'
Out[78]: False
```

其他运算符（如 > 和 <）仅适用于浮点值和整数。为方便起见，你可以将它们链接在一行中，例如 2 < x < 5，这表示 x 大于 2 且小于 5。

你可以使用这些关系来控制程序的行为。下面是一个使用条件语句的示例（我们将在第 10 章中探讨）。此示例比较三个样品的 pH 值，以确定哪个最酸：

```
In [79]: sample1_pH = 1.6

In [80]: sample2_pH = 6.0

In [81]: sample3_pH = 7.8

In [82]: if sample1_pH < sample2_pH:
    ....:     print('Sample 1 is more acidic.')
    ....: else:
    ....:     print('Sample 2 is more acidic.')
Sample 1 is more acidic.
```

在前面的示例中，关系运算符确定打印哪条语句。你还可以链接多个变量的比较，如下所示：

```
In [83]: sample1_pH < sample2_pH < sample3_pH

Out[83]: True
```

`is` 和 `is not` 运算符检查两个对象是否共享相同的标识（换句话说，指向内存中的同一个对象）。这与检查相等性的等于（`==`）和不等于（`!=`）运算符不同。让我们看一个示例：

```
In [84]: x = 1_000_000

In [85]: y = 1_000_000

In [86]: x is y
Out[86]: True

In [87]: x is y
Out[87]: False
```

因为我们给 x 和 y 赋予了大数，它们值相等但不是同一个对象。但是，如果使用小值，由于 Python 使用启动内存缓存，它们将是同一个对象，如第 205 页“链式赋值和驻留”中所述。例如：

```
In [88]: a = 256

In [89]: b = 256

In [90]: a is b
Out[90]: True
```

## 测试你的知识

- 6. 如果 x = 257 且 y = 257，代码 x is y 求值为什么？
  - a. True
  - b. False
- 7. 编写一个代码片段，提示用户输入姓名，然后反向打印姓名。
- 8. 编写一个生成 NameError 的赋值语句。
- 9. 编写一个生成 TypeError 的赋值语句。
- 10. 在控制台中，'hydrogen sulfide'.title() 的输出是什么？
  - a. 'Hydrogen Sulfide'
  - b. 'HYDROGEN SULFIDE'
  - c. AttributeError: 'str' object has no attribute 'title'
  - d. NameError: name 'title' is not defined

## 总结

在本章中，你更深入地了解了变量的工作原理及其用法。你了解了更多关于变量赋值的内容，以及关于如何命名、比较变量和获取用户输入的一些规则和建议。

因为变量只是内存中对象的标签，它们有时会出现意外行为，尤其是在处理可变对象时。这将在下一章中变得明显，下一章将探讨列表、集合和字典等容器数据类型。




# 容器数据类型

![](img/3b0a354c7b79ca72ad906e36596b24ff_252_0.png)

根据 Merriam-Webster，*data* 的形式为复数。如果你在处理数据，那么你就在处理 *collections* 的事物，例如班级中学生的姓名或星系中恒星的光度。你需要一个地方来存放所有这些集合。正因如此，像元组、列表、集合和字典这样的容器数据类型就派上用场了。每种都有特殊用途并自带特殊功能。它们共同将帮助你让老鼠、基因、土壤样本和温度测量值井井有条、受控。

在本章中，我们将探索表 9-1 中列出的内置数据结构，以及它们的一些主要特征。请记住，*可变性* 指的是某物在创建后是否可以被更改（突变）。不可变对象必须被复制到一个新对象，才能更改、追加或删除其值。

| 类别 | 数据类型 | 可变性 | 特性 | 示例 |
|---|---|---|---|---|
| 序列类型 | 元组 | 不可变 | 快速、高效且不可更改 | (2, 5, 'Pluto', 4.56) |
| 序列类型 | 列表 | 可变 | 灵活且拥有众多内置函数 | [2, 5, 'Pluto', 4.56] |
| 集合类型 | 集合 | 可变 | 无重复元素，无快速搜索 | {2, 5, 'Pluto', 4.56} |
| 集合类型 | 冻结集合 | 不可变 | 无重复元素，快速搜索 | frozenset({2, 5, 'Pluto', 4.56}) |
| 映射类型 | 字典 | 可变 | 将唯一键映射到值 | {'key': 'value'} |

让我们先从其中最简单的一种开始，即元组。

### 元组

*元组*（发音为 *TOO-pul*）是固定长度、可迭代、不可变且有序的值序列。这些值通常被称为 *项* 或 *元素*。下面是一个元组示例，其中每个名称代表一个项：

```
('K. L. Putney', 'M. B. Clark', 'S. B. Vaughan')
```

> **NOTE** 可迭代对象是你可以遍历的项的集合，例如字符串、元组、列表和集合。序列是按位置排序的项的集合，作为单个存储单元。

元组与字符串很相似，但字符串只能包含字符，而元组是异构的，可以容纳任何类型的值，包括不同类型的混合。你甚至可以创建元组的元组。

元组的使用频率不如 *列表* 数据类型，且可用于其上的方法也较少。但正如俗话所说，“各有所用。”有时元组优于其他容器类型。

例如，由于它们是不可变的，元组非常适合存储密码等对象。当你使用元组时，其他程序员会明白你不希望这些值发生变化。由于不可变性，元组在内存效率上也优于列表，且元组操作体积更小，因此在处理大量元素时速度稍快。

### 创建元组

元组由用括号括起来的逗号分隔的值序列组成。但 Python 很智能，正如它可以根据上下文识别浮点数和整数等不同数据类型一样，在创建元组时你可以打破规则并省略括号：

```python
In [1]: tup = 1, 2, 3
```

```python
In [2]: tup
Out[2]: (1, 2, 3)
```

不过，大多数时候，你仍希望包含括号，既为了清晰，也为了在使用更复杂的代码时（例如嵌套元组，即存储在元组中的元组）：

```python
In [3]: nested = (1, 2, 3), ('Alice', 'Bob')
```

```python
In [4]: nested
Out[4]: ((1, 2, 3), ('Alice', 'Bob'))
```

由于元组可以容纳单个值，用逗号分隔值比使用括号更重要。要了解原因，请在控制台中输入以下内容并检查对象的类型：

```python
In [5]: what_am_I = (1)
```

```python
In [6]: type(what_am_I)
Out[6]: <class 'int'>
```

在这种情况下，Python 认为你只是输入了带括号的整数！

现在，添加一个尾随逗号：

```python
In [7]: what_am_I = (1,)
```

```python
In [8]: type(what_am_I)
Out[8]: <class 'tuple'>
```

要点是，单项元组需要一个尾随逗号。

### 将其他类型转换为元组

你也可以使用内置的 tuple() 函数将其他数据类型转换为元组。在控制台中输入以下内容：

```python
In [9]: x = tuple('Hello, World!')
```

```python
In [10]: x
Out[10]: ('H', 'e', 'l', 'l', 'o', ',', ' ', 'W', 'o', 'r', 'l', 'd', '!')
```

这段代码将字符串 Hello, World! 转换为元组。请注意，字符串中的每个字符现在都是元组中的独立元素。

由于“tuple”是函数名，你绝不应将其用作变量名。

你也可以使用 tuple() 将列表（由方括号 [] 表示）转换为元组，如下所示：

```python
In [11]: planet_list = ['Venus', 'Earth', 'Mars']

In [12]: planet_tup = tuple(planet_list)

In [13]: planet_tup
Out[13]: ('Venus', 'Earth', 'Mars')
```

在这种情况下，字符串被保留为单词，因为每个字符串在列表中都是独立的项。

### 使用元组

元组可以像字符串一样进行索引和切片（参见第 7 章）。由于元组是不可变的且无法修改，因此它们没有许多内置方法。不过，在使用元组时，你可以利用 Python 标准库中的通用内置函数来增加实用性。其中一些函数和方法列于表 9-2 中。你应使用实际变量名和值替换斜体所示的名称。

表 9-2: 有用的内置函数和元组方法

| 函数 | 描述 | 示例 |
|---|---|---|
| tuple() | 将序列转换为元组 | tuple(seq_name) |
| len() | 返回序列的长度 | len(tuple_name) |
| min() | 返回值最小的序列项 | min(tuple_name) |
| max() | 返回值最大的序列项 | max(tuple_name) |
| 方法 | 描述 | 示例 |
| count() | 返回指定值的计数 | tuple_name.count(value) |
| index() | 返回指定值的位置 | tuple_name.index(value) |

请注意，元组方法是在元组名之后使用点表示法调用的，例如 tuple_name.count(value)。你在上一节中已经见过 tuple() 的用法，那么让我们先从 len() 开始。

### 获取元组长度

创建元组后，它始终具有固定长度。你可以使用内置的 len() 函数来查找此长度。让我们使用上一节中创建的元组来了解其工作原理：

```python
In [14]: len(tup)
Out[14]: 3
```

```python
In [15]: len(nested)
Out[15]: 2
```

第一个结果 3 很直观，因为 tup 中有三个项。但嵌套元组的长度仅为 2，尽管显然存在五个项。

为了了解发生了什么，让我们使用索引来查看每个元组中的第一个项：

```python
In [16]: tup[0]
Out[16]: 1
```

```python
In [17]: nested[0]
Out[17]: (1, 2, 3)
```

括号括起来的值被视为元组中整体项序列中的单个项。如果你需要访问项中的值，可以添加另一个索引。例如，要查看每个嵌套项中的第一个元素，请输入以下内容：

```python
In [18]: nested[0][0]
Out[18]: 1
```

```python
In [19]: nested[1][0]
Out[19]: 'Alice'
```

```python
In [20]: nested[1][0][0]
Out[20]: 'A'
```

如图 9-1 所示。由于第二个嵌套元组中的项是字符串 ('Alice', 'bob')，而这些字符串又由元素（字母）组成，因此你需要索引三个层级才能访问 nested[1] 中的所有元素。第一个索引获取嵌套元组，第二个索引获取嵌套元组中的字符串，第三个索引获取字符串中的字符。

![](img/3b0a354c7b79ca72ad906e36596b24ff_257_0.png)

图 9-1: 索引嵌套元组示例

理解这种行为很重要，以防你想遍历元组以逐个获取其值（我们尚未介绍循环，请见谅）。对于非嵌套元组，这很简单：

```python
In [21]: for i in tup:
   ...:
10
20
30
```

对于嵌套元组，你需要遍历每个嵌套元组中的元素才能访问所有项：

```python
In [22]: for item in nested:
   ...:     for element in item:
   ...:         print(element * 5)
5
10
15
AliceAliceAliceAliceAlice
BobBobBobBobBob
```

“项”和“元素”这两个术语没有特殊含义。你也可以同样轻松地将它们称为“i”和“j”或“Fred”和“George。”

### 获取元组的最小值和最大值

min() 和 max() 函数分别返回元组中的最小值和最大值。下面是一个示例：

```python
In [23]: min(tup)
Out[23]: 1
In [24]: max(tup)
Out[24]: 3
```




这很简单，但如果我们在嵌套元组上尝试一下会怎样？让我们看看会发生什么：

```
In [25]: min(nested)
Traceback (most recent call last):
 File "C:\Users\hanna\AppData\Local\Temp\ipykernel_25576/1378168620.py", line 1, in <module>
 min(nested)
TypeError: '<' not supported between instances of 'str' and 'int'
```

Python会引发TypeError，因为它不知道如何区分最小字符串和最小整数。不过，你可以在字符串元组中找到最小值。看看这个：

```
In [26]: test = ('c', 'bob', 'z')
In [27]: min(test)
Out[27]: 'bob'
```

```
In [28]: test = ('a', 'A')
In [29]: min(test)
Out[29]: 'A'
```

min()和max()函数使用ASCII排序顺序对字符串进行排序。在ASCII表中（参见 https://www.asciitable.com/），特殊字符（如标点符号）排在字母之前，大写字母排在小写字母之前。

许多其他内置函数支持多种数据类型。例如，len()函数适用于字符串、元组、集合、列表和字典。你在第7章学习过的成员运算符也适用于多种类型。下面是一个示例：

```
In [30]: elements = 'carbon', 'calcium', 'oxygen'
In [31]: 'carbon' in elements
Out[31]: True
```

## 解包元组

你可以使用一种称为解包的过程，一次将元组中的值赋给多个变量。假设你编写了一个函数，该函数将笛卡尔坐标(x, y)对作为元组返回。你希望在程序后面使用单独的x和y值。以下是获取这些值的方法：

```
In [32]: coordinates = (45, 160)
In [33]: x, y = coordinates
```

```
In [34]: x
Out[34]: 45
```

```
In [35]: y
Out[35]: 160
```

要使用嵌套元组，请使用相同的括号结构分配变量。让我们重新审视我们的嵌套元组：

```
In [36]: nested = (1, 2, 3), ('Alice', 'Bob'), 549
```

```
In [37]: (a, b, c), (d, e), f = nested
```

```
In [38]: a
Out[38]: 1
```

```
In [39]: e
Out[39]: 'Bob'
```

你不需要获取所有元素。假设你只想获取嵌套元组中的前三个数字。如果你尝试直接获取它们，将引发异常：

```
In [40]: (a, b, c) = nested
Traceback (most recent call last):
File "C:\Users\hanna\AppData\Local\Temp\ipykernel_25576/3799313898.py", line 1, in <module>
(a, b, c) = nested
ValueError: not enough values to unpack (expected 3, got 2)
```

Python要求你解包元组中的每个项目。为了绕过这个问题，你可以使用*_splat_*（或 *_star_*）运算符(*)与无关紧要的变量符号(_)来解包元组。Splat允许任意数量的项目，因此在这种情况下，你告诉Python“获取其余部分”并将它们分配给_：

```
In [41]: (a, b, c), * _ = nested
```

```
In [42]: a
Out[42]: 1
```

```
In [43]: b
Out[43]: 2
```

```
In [44]: c
Out[44]: 3
```

```
In [45]: _
Out[45]: [('Alice', 'Bob'), 549]
```

你不需要使用_中的值。这些值将在Python执行例行垃圾回收时稍后从内存中清除。

## 元组的运算符重载

你可以对元组使用运算符重载，就像对字符串一样。例如，将两个元组相加会生成一个新元组，包含两个元组的值。

```
In [46]: tup1 = 1, 2, 3

In [47]: tup2 = 4, 5, 6

In [48]: tup3 = tup1 + tup2

In [49]: tup3
Out[49]: (1, 2, 3, 4, 5, 6)
```

将乘法运算符与整数一起使用会连接元组的多个副本，以及它们包含的对象引用的副本：

```
In [50]: tup1 * 3
Out[50]: (1, 2, 3, 1, 2, 3, 1, 2, 3)
```

## 元组的意外行为

元组不可变的规则中存在漏洞。例如，如果元组包含可变数据类型，你可以更改元组中的该项。让我们使用可变列表（用方括号括起来；我们将在下一部分详细了解列表）来尝试这一点：

```
In [51]: tup_with_list = (1, 2, ['Alice', 'Bob'], 3)

In [52]: tup_with_list
Out[52]: (1, 2, ['Alice', 'Bob'], 3)

In [53]: tup_with_list[2][1] = 'Steve'

In [54]: tup_with_list
Out[54]: (1, 2, ['Alice', 'Steve'], 3)
```

在此示例中，我们能够将列表中的第二个项目([2] [1])从Bob更改为Steve，尽管元组是不可变的。这属于“你可以做但不应该做”的类别！

## 打印元组

在元组上运行print()可能会令人沮丧，因为默认显示包括逗号和引号：

```
In [55]: names = 'Harry', 'Ron', 'Hermione'
```

```
In [56]: print(names)
('Harry', 'Ron', 'Hermione')
```

要解决这个问题，你可以使用join()字符串方法仅打印元组中的字符串：

```
In [57]: print(' '.join(names))
Harry Ron Hermione
```

在此示例中，我们使用空格（' '）连接元组中的每个项目。你可以使用其他字符来连接项目，例如换行转义序列（\n）：

```
In [58]: print('\n'.join(names))
Harry
Ron
Hermione
```

join()方法仅适用于由字符串组成的序列。要处理混合数据类型，请包含map()内置函数：

```
In [59]: tup = 'Steve', 5, 'a', 5
```

```
In [60]: print(' '.join(map(str, tup)))
Steve 5 a 5
```

你还可以使用splat运算符(*)高效且美观地打印元组：

```
In [61]: print(*tup, sep='\n')
Steve
5
a
5
```

Splat将元组作为输入，并将其展开为函数调用中的位置参数。最后一个参数是打印项目之间使用的分隔符。默认分隔符是空格（sep=' '）。

## 测试你的知识

- 1. 对于 tup = (1, 2, 3)，如果运行此代码会发生什么：tup[3]？
- 2. 如果 test = ('a', '1')，运行 min(test) 的结果是什么？
- 3. 使用索引在 tup = ('Rust', 'R', 'Go', 'Julia'), ('Python') 中隔离字母 "y"。
- 4. 以下哪些是元组的特征？
  - a. 固定长度
  - b. 有序值
  - c. 内容不可更改
  - d. 仅保存整数、浮点数和字符串
- 5. 创建一个包含以下五个项目的“实地考察”元组：探险帽、岩石锤、手持放大镜、徒步靴和太阳镜。然后，编写代码从元组中删除探险帽（因为我不戴那个！）。

## 列表

列表是可变长度、可迭代、可变、有序的值序列。它们看起来像元组，只是用方括号而不是圆括号括起来。

```
['K. L. Putney', 'M. B. Clark', 'S. B. Vaughan']
```

因为列表是可变的，你可以随意更改它们的值。你可以添加项目、更改项目和删除项目。除此之外，列表就像元组一样。它们可以容纳多种数据类型，包括混合类型。你可以对它们进行索引、切片、连接、嵌套、使用内置函数等。列表是Python中的真正主力，你将不断使用它们。

> 列表是可以作为值处理的对象。也就是说，它们可以存储在变量中并传递给函数。如果你听到“列表值”这一术语，请注意它指的是整个列表，而不是其中的某个值。

### 创建列表

要创建列表，请在方括号([])中括起一个值或逗号分隔的值：

```
In [62]: dna_bases = ['adenosine', 'guanine', 'cytosine', 'thymidine']
```

```
In [63]: dna_bases
Out[63]: ['adenosine', 'guanine', 'cytosine', 'thymidine']
```

因为列表是可变的，你可以从空列表开始。例如，你可以设置一个空列表以便在程序后面保存用户输入。具体方法如下：

```
In [64]: empty_list = []
```

你还可以使用内置的list()函数将其他数据类型（如元组和字符串）转换为列表：

```
In [65]: my_tuple = 1, 2, 3
```

```
In [66]: my_tuple
Out[66]: (1, 2, 3)
```

```
In [67]: my_list = list(my_tuple)
```

```
In [68]: my_list
Out[68]: [1, 2, 3]
```

> 注意 因为“list”是函数名，切勿将其用作变量名。

### 使用列表

因为列表是可变的，你可以用它们做比元组多得多的事情，并且它们带有更多内置功能。表9-3总结了列表方法。你需要用自己的名称替换斜体中的名称。此外，你可以将表9-2中的len()、min()和max()内置函数与列表一起使用。

| 方法 | 描述 | 示例 |
|---|---|---|
| append() | 将单个项目添加到列表末尾 | `list_name.append(item)` |
| extend() | 将可迭代项目添加到列表末尾 | `list_name.extend(iterable)` |
| insert() | 在给定索引[i]之前插入项目 | `list_name.insert(i, item)` |
| remove() | 删除列表中值为item的第一个项目 | `list_name.remove(item)` |
| pop() | 删除并返回给定索引处的项目 | `list_name.pop(index)` |
| clear() | 删除列表中的所有项目 | `list_name.clear()` |





| 方法 | 描述 | 示例 |
|---|---|---|
| index() | 返回值等于 item 的第一个项目的索引 | list_name.index(item) |
| count() | 返回某个项目在列表中出现的次数 | list_name.count(item) |
| sort() | 原地对列表项目进行排序 | list_name.sort() |
| reverse() | 原地反转列表项目 | list_name.reverse() |
| copy() | 返回列表的浅拷贝 | list_name.copy() |

列表方法的工作方式与你在第 7 章中学习的字符串方法不同。字符串方法执行任务并返回一个新字符串，而列表方法通常修改列表并返回 None。例如，要对列表进行排序，你应该使用 list_name.sort()，而不是 list_name = list_name.sort()。

注意：所有用于打印元组的方法也适用于列表，因此请参阅第 228 页的“打印元组”。

## 向列表中添加项目

append 方法允许你在列表末尾添加一个项目。

```
In [69]: patroni = ['stag', 'otter', 'dog']
In [70]: patroni.append('doe')
In [71]: patroni
Out[71]: ['stag', 'otter', 'dog', 'doe']
```

要在列表末尾添加多个项目，这些项目需要以可迭代对象的形式存在。让我们尝试向 patroni 列表添加一只苍鹭和一只野兔：

```
In [72]: patroni.extend('heron', 'hare')
Traceback (most recent call last):
  File "C:\\Users\\hanna\\AppData\\Local\\Temp\\ipykernel_24452/4246633803.py", line 1, in <module>
patroni.extend('heron', 'hare')
TypeError: extend() takes exactly one argument (2 given)
```

你会得到一个 TypeError，因为 extend() 方法需要一个参数（括号内的内容，而不是两个。现在，尝试传递一个名称元组，而不是：

```
In [73]: extra_patroni = 'heron', 'hare'
In [74]: patroni.extend(extra_patroni)
In [75]: patroni
Out[75]: ['cat', 'stag', 'otter', 'dog', 'doe', 'heron', 'hare']
```

成功！无论是遍历值并将其中一些添加到列表中，还是添加函数返回的值，append() 和 extend() 都非常有用。

## 向列表中插入值

如果你需要在列表的特定位置（而不仅仅是末尾）插入一个项目，请使用 insert() 方法，并在括号之间传递你想放置项目的前一个索引，然后是该项目，两者之间用逗号分隔。例如，要在 patroni 列表开头添加一个项目，请使用索引 0：

```
In [76]: patroni.insert(0, 'cat')
```

```
In [77]: patroni
```

```
Out[77]: ['cat', 'stag', 'otter', 'dog', 'doe']
```

insert() 方法会移动每个项目的索引以容纳新项目。然而，这在计算上代价高昂，应尽可能避免。

## 从列表中移除项目

如果你想从列表的任何位置移除一个项目，请使用 pop() 方法。让我们移除猫形守护灵。因为 pop() 在移除项目的同时也会返回该项目，我们可以将其赋值给变量等方式使用，不过这不是必须的。让我们来看看：

```
In [78]: Umbridge_patronus = patroni.pop(0)
```

```
In [79]: Umbridge_patronus
```

```
Out[79]: 'cat'
```

```
In [80]: patroni
```

```
Out[80]: ['stag', 'otter', 'dog', 'doe', 'heron', 'hare']
```

现在我们有一个新变量，保存了字符串 cat，而 patroni 列表不再包含该项目。

如果不指定索引，pop() 会移除列表中的最后一个项目。

移除项目的另一种方法是使用 del 运算符（“delete”的缩写）。只需传递索引即可：

```
In [81]: names = ['Harry', 'Ron', 'Hermione', 'Ginny']
```

```
In [82]: del names[1]
```

```
In [83]: names
```

```
Out[83]: ['Harry', 'Hermione', 'Ginny']
```

del 运算符也支持切片：

```
In [84]: del names[:2]
In [85]: names
Out[85]: ['Ginny']
```

你也可以通过在 remove() 方法中指定项目名称来移除它：

```
In [86]: my_list = ['a', 'b', 'c', 'a', 'b', 'c']
In [87]: my_list.remove('a')
In [88]: my_list
Out[88]: ['b', 'c', 'a', 'b', 'c']
```

请注意，只会移除 'a' 的第一个出现。另外，如果指定的项目不存在于列表中，Python 会引发 ValueError。

## 更改列表中项目的值

你可以通过索引更改列表中项目的值。让我们将野兔形守护灵改为狼：

```
In [89]: patroni[5] = 'wolf'
In [90]: patroni
Out[90]: ['stag', 'otter', 'dog', 'doe', 'heron', 'wolf']
```

因为野兔位于列表末尾，我们也可以使用内置的 len() 函数来查找列表末尾并使用其返回值：

```
In [91]: patroni[len(patroni) - 1] = 'wolf'
```

你需要从列表长度中减 1，因为 Python 中的迭代和索引从 0 开始，因此最终索引始终比列表长度少 1。

## 查找列表中项目的索引

与 remove() 方法类似，index() 方法会返回列表中指定项目第一次出现的基于零的索引。如果项目不存在，它也会引发 ValueError。让我们获取 patroni 列表中 dog 的索引：

```
In [92]: patroni
Out[92]: ['stag', 'otter', 'dog', 'doe', 'heron', 'wolf']
In [93]: patroni.index('dog')
Out[93]: 2
```

你也可以对列表使用切片表示法，将搜索限制在特定的子序列中。只需在项目名称后添加可选的 start 和 end 参数即可。不过，返回的索引仍相对于完整序列的开头计算：

```
In [94]: patroni.index('dog', 2, 5)
Out[94]: 2
```

在此示例中，index() 方法查看了索引 2 到 5 之间的项目（从 dog 到 wolf）。

count() 方法返回某个项目在列表中出现的次数：

```
In [95]: my_list.count('b')
Out[95]: 2
```

## 对列表中的值进行排序

sort() 方法会原地对列表进行排序，可以按字母顺序或数字顺序。例如：

```
In [96]: letters = ['c', 'a', 'c', 'b', 'd']
```

```
In [97]: letters.sort()
```

```
In [98]: letters
Out[98]: ['a', 'b', 'c', 'c', 'd']
```

然而，计算机非常死板，事情可能不会如预期进行。如果你尝试对包含不同大小写字母的列表进行字母排序，请注意会发生什么：

```
In [99]: letters_mixed_case = ['C', 'a', 'c', 'B', 'd']
```

```
In [100]: letters_mixed_case.sort()
```

```
In [101]: letters_mixed_case
Out[101]: ['B', 'C', 'a', 'c', 'd']
```

Python 的默认行为是将大写字母放在小写字母之前。因此，这个大小写混合的示例符合 Python 的标准，但可能不是你期望或想要的结果。为了强制 Python 按相同标准比较，你可以使用可选的 key 参数在排序前将所有字符串转换为小写：

```
In [102]: letters_mixed_case.sort(key=str.lower)
```

```
In [103]: letters_mixed_case
Out[103]: ['a', 'B', 'C', 'c', 'd']
```

sort() 方法还带有一个第二个可选参数，用于反转列表中项目的顺序：

```
In [104]: letters_mixed_case.sort(reverse=True)
```

```
In [105]: letters_mixed_case
Out[105]: ['d', 'c', 'a', 'c', 'B']
```

你可以向 sort() 传递一个排序键，以告知它想要按哪个参数排序。在此示例中，我们使用 len 排序键根据字符串长度进行排序：

```
In [106]: my_list = ['longest' , 'long' , 'longer']
```

```
In [107]: my_list.sort(key=len)
```

```
In [108]: my_list
Out[108]: ['long' , 'longer' , 'longest']
```

你甚至可以编写并传递一个自定义函数给 sort() 来进行更复杂的排序。要了解更多信息，请访问 https://docs.python.org/3/howto/sorting.html 上的排序教程。

## 复制的奇特案例

复制列表这一行为揭示了 Python 语言中也许最大的“坑”。给自己倒一杯咖啡，因为这可能是你今天学到的最重要的事情。

请记住，变量名是对对象的引用，而非对象本身！同样，当你使用赋值语句复制对象时，你只复制了对该对象的引用。当这种行为与可变对象结合时，可能会引发混乱。

让我们将一个列表赋值给另一个列表，这看起来是一件简单直接的事情：

```
In [109]: my_patroni = ['cat' , 'hare' , 'doe']
```

```
In [110]: your_patroni = my_patroni
```

```
In [111]: your_patroni
Out[111]: ['cat' , 'hare' , 'doe']
```

你可能会认为 my_patroni 和 your_patroni 是包含相同值的独立列表，但事实并非如此。每个名称都指向内存中的同一个对象。你可以通过检查它们的身份来确认这一点：

```
In [112]: id(my_patroni), id(your_patroni)
Out[112]: (2181240760640, 2181240760640)





它们是同一个对象。因此，如果你修改其中一个，也就修改了另一个：

```
In [113]: my_patroni[0] = 'stag'
```

```
In [114]: my_patroni
Out[114]: ['stag', 'hare', 'doe']

In [115]: your_patroni
Out[115]: ['stag', 'hare', 'doe']
```

修改 my_patroni 中的第一个项也修改了 your_patroni 中的同一项。这种行为可能会让你整夜为调试 Bug 而苦恼。

要正确复制可变对象（如列表），请使用 copy() 方法：

```
In [116]: my_patroni = ['cat', 'hare', 'doe']
```

```
In [117]: your_patroni = my_patroni.copy()
```

```
In [118]: your_patroni
Out[118]: ['cat', 'hare', 'doe']
```

或者，你可以使用切片表示法从头到尾复制整个列表：

```
In [119]: your_patroni = my_patroni[:]
```

无论使用哪种方法，每个列表对象都有独立的标识：

```
In [120]: id(my_patroni), id(your_patroni)
Out[120]: (281240443968, 281240620288)
```

很好，但我们还没结束。切片和 copy() 方法会创建 _浅拷贝_。这意味着，如果列表包含嵌套列表，copy() 只会复制对内部嵌套列表的引用。让我们看一个示例：

```
In [121]: my_patroni = [['cat', 'hare'], ['doe', 'stag']]
```

```
In [122]: your_patroni = my_patroni.copy()
```

```
In [123]: id(my_patroni), id(your_patroni)
Out[123]: (281240513024, 281240710976)
```

如预期，这两个列表具有不同的标识，意味着它们是不同的对象。现在让我们检查索引 0 处第一个嵌套列表的标识：

```
In [124]: id(my_patroni[0]), id(your_patroni[0])
Out[124]: (281240520640, 281240520640)
```

这个内部列表在两个列表中是同一个对象。为了证明这一点，请将此列表中的第一个项更改为 wolf。请记住，第一个索引引用第一个嵌套列表，第二个索引引用此列表中的第一个项。

```
In [125]: my_patroni[0][0] = 'wolf'
```

```
In [126]: my_patroni
Out[126]: [['wolf', 'hare'], ['doe', 'stag']]
```

```
In [127]: your_patroni
Out[127]: [['wolf', 'hare'], ['doe', 'stag']]
```

同样，更改一个列表中的项也更改了另一个列表中的同一项。请注意，此行为仅扩展到嵌套列表。如果你向 my_patroni 列表追加新项，则不会影响 your_patroni：

```
In [128]: my_patroni.append('Manx cat')
```

```
In [129]: my_patroni
Out[129]: [['wolf', 'hare'], ['doe', 'stag'], 'Manx cat']
```

```
In [130]: your_patroni
Out[130]: [['wolf', 'hare'], ['doe', 'stag']]
```

为避免这种行为，你应该导入内置的 copy 模块并使用其 deepcopy() 方法：

```
In [131]: import copy
```

```
In [132]: their_patroni = copy.deepcopy(your_patroni)
```

```
In [133]: their_patroni
Out[133]: [['wolf', 'hare'], ['doe', 'stag']]
```

```
In [134]: id(your_patroni[0]), id(their_patroni[0])
Out[134]: (281240520640, 2818240188368)
```

现在，嵌套列表是独立的对象，你已创建原始对象的真实副本。不再有“量子纠缠”和“鬼魅般的远距作用”了。

代码会略微变慢，但 deepcopy() 将确保你复制任何内部对象引用。这包括列表中每个可能层级的所有可变对象，从而避免查找和修复起来耗时更长的 Bug。

## 检查成员关系

你可以使用 `in` 和 `not in` 关键字检查某个项是否出现在列表中。这些关键字也适用于其他容器数据类型，如下所示：

```
In [135]: my_patroni = ['cat', 'hare', 'doe']
```

```
In [136]: 'hare' in my_patroni
Out[137]: True

In [138]: 'wolf' in my_patroni
Out[138]: False
```

不过，不建议对大型列表这样做。在列表中检查成员关系在计算上开销大，因此速度慢。Python 必须检查列表中的每个值来执行此操作，而在集合和字典等其他集合数据类型中，它可以使用非常快速的哈希表来显著提高性能。为此目的，将列表转换为集合很容易，我们将在本章后面这样做。

## 测试你的知识

- 6. 创建一个名为 patroni 的空列表，然后一次性向其中添加老虎、鲨鱼和鼬鼠。
- 7. 删除之前 patroni 列表中的所有项。
- 8. 向 patroni 列表添加 "shrew" 的错误方式是哪个？
  - a. patroni.append("shrew")
  - b. patroni += ["shrew"]
  - c. patroni = patroni + "shrew"
  - d. patroni = patroni + ["shrew"]
- 9. 为什么不应该使用 patroni += 'shrew'？
  - a. You'll raise TypeError: can only concatenate list (not "str") to list
  - b. 增量运算符仅适用于字符串和数学表达式
  - c. "shrew" 中的每个字母都将成为列表中的单独项
  - d. 没有人会把鼬鼠当作守护神
- 10. J.K. 罗琳的个人守护神是：
  - a. 马恩岛猫
  - b. 杰克罗素梗
  - c. 苍鹭
  - d. 蜂鸟

集合是 *唯一* 元素（不允许重复）的可变、无序、可迭代集合。集合的设计旨在像其数学对照体一样工作，因此支持并集、交集和差集等操作。集合看起来像元组和列表，只是它们用花括号括起来。

```
{'K. L. Putney', 'M. B. Clark', 'S. B. Vaughan'}
```

集合基于一种称为 *哈希表* 的数据结构，这使得在其中添加和搜索元素非常快速（我们在“调试器窗格”一节中介绍过这种数据结构，第 90 页）。深入讨论哈希表超出了本书的范围，但基本上，哈希是一种将键或字符串转换为更短、固定长度值（更易于查找）的过程，这些值存储在哈希表中以便轻松查找。

除了在成员关系测试中比元组和列表快得多之外，集合还允许你通过将这些数据类型转换为集合来高效地删除重复值。另一方面，集合在迭代时稍慢，并且占用更多内存。而且，由于集合是无序的，你无法使用索引访问元素，就像你对元组和列表所做的那样。

## 创建集合

集合由用花括号 ({) 括起来的逗号分隔值序列组成：

```
In [139]: a_set = {1, 2, 3}
```

```
In [140]: a_set
Out[140]: {1, 2, 3}
```

你也可以使用内置的 set() 函数复制集合：

```
In [141]: new_set = set(a_set)
```

```
In [142]: new_set
Out[142]: {1, 2, 3}
```

set() 函数还将其他数据类型转换为集合：

```
In [143]: a_string = 'Hello, World!'
```

```
In [144]: a_set = set(a_string)
```

```
In [145]: a_set
Out[145]: {' ', '!', ',', 'H', 'W', 'd', 'e', 'l', 'o', 'r'}
```

此代码片段将字符串 a_string 转换为集合。请注意，字符串中的每个字符现在都是集合中的单独元素，重复项已被删除，且元素无序。

顺便说一句，要创建空集合，必须使用 set()，而不是 {}，因为后者会创建空字典，这是一种我们将在下一节中介绍的数据结构。

因为“set”是函数名，你绝不应该将其用作变量名。

集合中的元素必须是可哈希的，这意味着它们必须是不可变的。因为 Python 会对集合中的每个元素进行哈希并存储哈希值，如果你就地更改元素，它会再次被哈希，新哈希值将存储在哈希表中的不同位置。这可能导致冲突和元素丢失，从而阻止集合正常工作。

整数、浮点数和字符串是不可变的，由不可变项组成的元组也是如此。你可以使用 hash() 函数检查 Python 中的对象是否可哈希：

```
In [146]: hash('astroLab')
Out[146]: -4570350835965251752
```

因为字符串 'astroLab' 是不可变的，所以它被分配了哈希值。但是，如果你尝试对可变列表这样做，会引发 TypeError。

要在集合中使用可变序列，你首先必须将其转换为元组。在此示例中，我们在将列表分配给集合的同时将其转换为元组：

```
In [147]: my_set = {tuple(['a', 'list'])}
In [148]: my_set
Out[148]: ({'a', 'list'})
```

只有当元组不包含可变项（例如列表）时，这才有效：

```
In [149]: a_tuple = (1, 2, 3, ["Hello, World!"])
In [150]: my_set = set(a_tuple)
Traceback (most recent call last):

File "C:\\Users\\hanna\\AppData\\Local\\Temp\\ipykernel_3856/1713377465.py", line 1, in <module>
my_set = set(a_tuple)

TypeError: unhashable type: 'list'
```

如果元组中有列表，你还需要将它们转换为元组。

由于集合使用哈希表，它们比元组和列表占用更多内存。在控制台中输入以下代码以查看差异：


In [151]: import sys # For system module.
In [152]: a_list = list(range(10000))
In [153]: a_tuple = tuple(a_list)
In [154]: a_set = set(a_list)
In [155]: sys.getsizeof(a_list)
Out[155]: 87616
In [156]: sys.getsizeof(a_tuple)
Out[156]: 80040
In [157]: sys.getsizeof(a_set)
Out[157]: 524504

包含10,000个元素的集合占用的内存大约是同等大小列表的六倍，是元组的6.5倍。

## 使用集合

表9-4列出了用于处理集合的一些常用方法。你应该用自己的变量名替换显示为*斜体*的变量名。除这些方法外，还可以将许多Python内置函数（如`min()`、`max()`和`len()`）用于集合。

表9-4: 有用的内置集合方法

| 方法 | 运算符语法 | 描述 |
|---|---|---|
| `set1.add(item)` | | 将项添加到集合 |
| `set1.clear()` | | 将集合重置为空 |
| `set1.copy()` | | 返回集合的浅拷贝 |
| `set1.difference(set2)` | `set1 - set2` | 返回未共享的项 |
| `set1.difference_update(set2)` | `set1 -= set2` | 将set1设置为不在set2中的项 |
| `set1.discard(item)` | | 从集合中移除选定的项 |
| `set1.intersection(set2)` | `set1 & set2` | 返回两个集合中都有的所有项 |
| `set1.intersection_update(set2)` | `set1 &= set2` | 将set1设置为交集项 |
| `set1.isdisjoint(set2)` | | 如果没有共享项则返回True |

### 表9-4: 有用的内置集合方法（续）

| 方法 | 运算符语法 | 描述 |
|---|---|---|
| `set1.issubset(set2)` | `set1 <= set2` | 如果set2包含set1则返回True |
| `set1.issuperset(set2)` | `set1 >= set2` | 如果set1包含set2则返回True |
| `set_name.pop()` | | 从集合中移除任意元素 |
| `set_name.remove(item)` | | 从集合中移除一项 |
| `set1.symmetric_difference(set2)` | `set1 ^ set2` | 返回set1和set2中未共享的项 |
| `set1.symmetric_difference_update(set2)` | `set1 ^= set2` | 将set1设置为未共享的项 |
| `set1.union(set2)` | `set1 | set2` | 返回两个集合中所有唯一的项 |
| `set1.update(set2)` | `set1 |= set2` | 将set1设置为set1和set2的唯一项 |

运算符语法列表示可与某些方法一起使用的简写语法。这些语法显然不如完整的方法名称易读。

集合是那些不能包含重复项且需要与其他数据集进行比较的数据集的不错选择。假设你正在研究两个农场池塘中的动物群。为了方便，我们将数据集设置得较短，但请想象这是一个更广泛的列表（并使用正确的分类命名）：

```
In [158]: pond1 = {'catfish', 'bullfrog', 'snail', 'planaria', 'turtle'}
In [159]: pond2 = {'bullfrog', 'crayfish', 'snail', 'leech', 'planaria'}
```

接下来，向pond1添加gar：

```
In [160]: pond1.add('gar')
In [161]: pond1
Out[161]: {'bullfrog', 'catfish', 'gar', 'planaria', 'turtle', 'snail'}
```

如果尝试向pond1添加另一条gar，一切看起来都会正常工作，但集合中仍然只会有一个gar条目，因为不允许重复项。

## 查找两个集合之间的差异

假设你已经完成了数据收集，每个集合中的动物太多，无法肉眼比较。没关系；你可以使用difference()方法来查看每个池塘中独有的动物。图9-2使用韦恩图来演示该方法返回的内容。

![](img/3b0a354c7b79ca72ad906e36596b24ff_276_0.png)

```
set1 = {-1, 0, 4, 5, 6}
set2 = {-5, 0, 4, 7, 8}
set1.difference(set2)
{-1, 5, 6}
```

![](img/3b0a354c7b79ca72ad906e36596b24ff_276_1.png)

```
set1 = {-1, 0, 4, 5, 6}
set2 = {-5, 0, 4, 7, 8}
set2.difference(set1)
{-5, 7, 8}
```

图9-2: difference()集合方法

将此应用于我们的池塘集合，得到以下结果：

```
In [162]: pond1_unique_animals = pond1.difference(pond2)
In [163]: pond1_unique_animals
Out[163]: {'catfish', 'gar', 'turtle'}
In [164]: pond2_unique_animals = pond2.difference(pond1)
In [165]: pond2_unique_animals
Out[165]: {'crayfish', 'leech'}
```

因为没有不含乌龟的池塘，这些结果表明你需要再次去pond2进行实地考察。

## 查找两个集合中的重复项

要查看两个池塘共有的动物，请使用intersection()方法，如图9-3所示。

![](img/3b0a354c7b79ca72ad906e36596b24ff_276_2.png)

```
set1 = {-1, 0, 4, 5, 6}
set2 = {-5, 0, 4, 7, 8}
set1.intersection(set2)
{0, 4}
```

图9-3: intersection()集合方法

在我们的池塘数据上使用此方法，得到以下结果：

```
In [166]: pond_common_animals = pond1.intersection(pond2)
```

```
In [167]: pond_common_animals
Out[167]: {'bullfrog', 'planaria', 'snail'}
```

你只需要对pond1执行此操作，因为pond2.intersection(pond1)会得到相同的结果。

## 合并集合

现在，假设你对一个大湖进行采样，发现其中的动物物种比小池塘更多：

```
In [168]: lake1 = {'bream', 'planaria', 'mussel', 'catfish', 'gar', 'snail', 'crayfish',
'turtle', 'bullfrog', 'cottonmouth', 'leech', 'alligator'}
```

你很好奇湖泊环境是否表现得像一个包含相同动物外加少数动物的大池塘。要确定这一点，你首先必须使用union()方法将池塘动物合并到一个集合中，如图9-4所示。

![](img/3b0a354c7b79ca72ad906e36596b24ff_277_0.png)

```
set1 = {-1, 0, 4, 5, 6}
set2 = {-5, 0, 4, 7, 8}
set1.union(set2)
{-5, -1, 0, 4, 5, 6, 7, 8}
```

图9-4: union()集合方法

```
In [170]: pond_animals = pond1.union(pond2)
```

```
In [171]: print(pond_animals)
{'planaria', 'catfish', 'gar', 'snail', 'crayfish', 'turtle', 'bullfrog',
'leech'}
```

> 注意
> 可以使用以下语法一次合并多个集合：set1.union(set2, set3, set4...)。

## 确定一个集合是否是另一个集合的超集

如果湖泊集合包含pond_animals集合中的所有动物，则它被视为超集。图9-5展示了超集和子集的工作原理。

![](img/3b0a354c7b79ca72ad906e36596b24ff_278_0.png)

```
set1 = {1, 2, 3, 4, 5}
set2 = {2, 3, 4}
set1.issuperset(set2)
True
set2.issubset(set1)
True
```

图9-5: `issuperset()`和`issubset()`集合方法

如果在湖泊集合上运行`issuperset()`，它将返回True，表明所有池塘动物都存在于湖泊中：

```
In [172]: lake1.issuperset(pond_animals)
Out[172]: True
```

## 创建冻结集合

内置的`frozenset()`函数接受可迭代对象作为输入并使其不可变。生成的“冻结集合”是一组元素无法添加、移除或更改的集合。

冻结集合主要用作字典键（必须是不可变的）或其他集合中的元素，因为集合不能插入到集合中。冻结集合比集合“更安全”，因为在代码后期意外更改冻结集合中元素的风险不存在。

要创建冻结集合，请向函数传递一个可迭代对象，例如另一个集合：

```
In [173]: a_set = {1, 2, 3}

In [174]: a_frozenset = frozenset(a_set)

In [175]: a_frozenset
Out[175]: frozenset({1, 2, 3})
```

只要不更改冻结集合，就可以在冻结集合上使用与集合相同的函数和方法。交集、差集和并集等数学集合操作都适用于冻结集合。

## 测试你的知识

- 11. 为什么不应该在集合上使用count()？
- 12. 要获取set1和set2中所有不在两者共有的元素，应该使用以下哪项？
  - a. set1.difference(set2)
  - b. set1.intersection(set2)
  - c. set1.symmetric_difference(set2)
  - d. set1.issubset(set2)
- 13. 判断正误：创建空集合的最佳方法是使用set()函数。
- 14. 以下哪个方法不能在冻结集合上使用？
  - a. frozenset1.union(frozenset2)
  - b. len(frozenset1)
  - c. frozenset1.pop()
  - d. frozenset1.copy()

## 字典

字典的缩写，`dict`数据类型是一种按键而非数字索引值的有序、可迭代、可变集合。键可以是几乎任何数据类型，并映射到一个或多个值。字典被认为是存储和访问数据最重要的Python结构。

字典与元组、列表和集合不同，因为它具有键值对。但与集合一样，它由花括号括起来：

```
{'a_key': 'a_value', 'another_key': 'another_value'}
```

键具有集合中元素的相同属性：它们必须是唯一且不可变的，因为它们会被哈希。事实上，集合只是没有对应值的字典键集合。与集合一样，由于使用了哈希过程，字典占用更多内存。

字典键就像语言字典中的单词，而值代表该单词的定义。键可以是多个对象（例如单词对），只要这些多个对象是不可变的（可以使用元组但不能使用列表）。




另一方面，值可以是可变对象。就像语言词典中的一个词可以有多个定义一样，将多个值映射到单个键也是可以的。

因为字典将一个事物与另一个事物关联（或映射），所以当集合中的项目被标记时，它们通常被使用。你可以将它们用作简单的数据库，其数据具有键值关系，例如学生姓名和学生 ID。

## 创建字典

字典由用逗号分隔的键值对组成，并用花括号（{}）括起来。键值对之间用冒号分隔，如下所示：

```
{'hello': 'hola', 'goodbye': 'adios'}
```

冒号的使用将字典与集合区分开来，集合也使用花括号。

现在，让我们创建一个将一些字母映射到其等效摩尔斯电码符号的字典：

```
In [176]: morse = {'e': '.', 'h': '....', 'l': '.-..', 'o': '---', 's': '...'}
```

```
In [177]: morse
Out[177]: {'e': '.', 'h': '....', 'l': '.-..', 'o': '---', 's': '...'}
```

如你所见，字典保留键值对的插入顺序。这主要影响查看字典时的可读性，输入数据时应考虑到这一点。

现在，使用这个 morse 字典，你可以遍历一个单词并将其翻译成摩尔斯电码：

```
In [178]: for letter in 'hello':
    ...:     print(morse[letter])
    ...:
    ...
    ...
    ...
    ...
```

请注意，字典键区分大小写，因此以下代码将引发 KeyError：

```
In [179]: morse['S']
---------------------------------------------------------------------------
KeyError                                  Traceback (most recent call last)

File <C:\\Users\\hanna\\AppData\\Local\\Temp\\ipykernel_6456/1793354668.py>, line 1, in <module>
    morse['S']

KeyError: 'S'
```

如果你正在做类似遍历字典中字母的事情，可以通过将字母转换为小写作为键索引的一部分来避免此错误，如下所示：

```
In [180]: for letter in 'SOSE':
    ...:     print(morse[letter.lower()])
    ...
    ...
```

你也可以使用内置的 dict() 函数来创建字典。这里的一个优势是，你可以使用关键字参数作为键，避免输入那么多单引号：

```
In [181]: frank_sex = dict(bread='good', fire='bad')
```

```
In [182]: frank_sex
Out[182]: {'bread': 'good', 'fire': 'bad'}
```

注意：因为 "dict" 是函数的名称，你绝不应该将其用作变量名。

## 将两个序列合并为字典

你可以将元组或列表等两个序列配对为字典。当然，序列应包含相同数量的项目，并且应适当排序，以便一个列表中的索引 5 与第二个列表中索引 5 处的内容配对。下面是一个将英文单词翻译成西班牙文单词的示例。zip() 内置函数通过映射相似索引逐项配对两个列表：

```
In [183]: english = ['then', 'but', 'cold']
```

```
In [184]: spanish = ['entonces', 'pero', ['frio', 'fria']]
```

```
In [185]: translation = {}
```

```
In [186]: for key, value in zip(english, spanish):
    ...:     translation[key] = value
```

```
In [187]: translation
Out[187]: {'then': 'entonces',
 'but': 'pero',
 'cold': ['frio', 'fria']}
```

因为西班牙语中 cold 一词既有阳性也有阴性，所以这两种形式存储在嵌套列表中（你也可以使用元组以提高内存效率）。你可以使用标准列表索引访问列表中的项目：

```
In [188]: translation['cold'][0]
Out[188]: 'frio'
```

当然，你希望嵌套列表中阳性形式或阴性形式始终排在第一位，这样你就始终使用相同的索引来获取它。或者，你可以嵌套一个字典来指定阳性（m）与阴性（f）：

```
In [189]: english = ["then", "but", "cold"]
In [190]: spanish = ["entonces", "pero", {"m": 'frio', 'f': 'fria'}]
In [191]: translation = {}
In [192]: for key, value in zip(english, spanish):
...:     translation[key] = value
...
In [193]: translation['cold']['f']
Out[193]: 'fria'
In [194]: translation['cold']['m']
Out[194]: 'frio'
```

通过使用字典，你不需要将翻译映射到任意索引，你的代码可读性更高，也更不容易出错。如果你想更简洁，可以使用 translation = dict(zip(english, spanish)) 来构建翻译字典。

## 创建空字典和值

要创建空字典，请使用花括号：

```
In [195]: empty_dict = {}
```

值也可以为空。这对于设置稍后将分配值的占位符键很有用，例如加载新列表或用户提供某些输入时。下面是一个示例：

```
In [196]: empty_dict['color'] = None
In [197]: empty_dict['weight'] = ''
In [198]: empty_dict
Out[198]: {'color': None, 'weight': ''}
```

## 使用字典

表 9-5 总结了一些字典方法。你需要用自己的名称替换斜体中的名称。此外，你可以将许多内置函数（如 len()、min() 和 max()）与字典一起使用。

| Method | Description | Example |
| :--- | :--- | :--- |
| clear() | 删除字典的所有元素 | `dict_name.clear()` |
| copy() | 返回字典的副本 | `dict_name.copy()` |
| fromkeys() | 返回带有指定键和值的字典 | `dict_name = dict.fromkeys(key_tuple, value)` |
| get() | 返回指定键的值 | `dict_name.get(key)` |
| items() | 返回所有键值对的元组 | `dict_name.items()` |
| keys() | 返回字典键的列表 | `dict_name.keys()` |
| pop() | 删除带有指定键的元素 | `dict_name.pop(key)` |
| popitem() | 删除最后插入的键值对 | `dict_name.popitem()` |
| setdefault() | 如果键不存在，则插入指定的键和值；如果键已存在，则返回其值 | `dict_name.setdefault(key, value)` |
| update() | 使用指定键值更新字典 | `dict_name.update({key: value})` |
| values() | 返回字典中值的列表 | `dict_name.values()` |

虽然你可以更改映射到键的值，但没有字典方法允许你向现有键添加值。为此，你需要导入并使用 collections 第三方模块。我们将在第 11 章中介绍 collections 和其他有用的模块。

## 获取字典内容

keys()、values() 和 items() 方法分别以名为 dict_keys、dict_values 和 dict_items 的列表类数据类型返回字典的内容。你可以遍历（循环）这些结构，但除此之外，它们的行为不像真正的列表。它们的工作原理如下：

```
In [199]: chems = dict(HCl='acid', NaOH='base', HNO3='acid')

In [200]: chems.keys()
Out[200]: dict_keys(['HCl', 'NaOH', 'HNO3'])

In [201]: chems.values()
Out[201]: dict_values(['acid', 'base', 'acid'])

In [202]: chems.items()
Out[202]: dict_items([('HCl', 'acid'), ('NaOH', 'base'), ('HNO3', 'acid')])
```

如果你想将此输出用作列表，可以使用 list() 函数将其转换：

```python
In [203]: chems_keys = list(chems.keys())
In [204]: chems_keys
Out[204]: ['HCl', 'NaOH', 'HNO3']
```

与 items() 一起使用时，这将返回键值对元组的列表：

```python
In [205]: list(chems.items())
Out[205]: [('HCl', 'acid'), ('NaOH', 'base'), ('HNO3', 'acid')]
```

## 获取字典键的值

如你所见，如果你只想获取字典中键的值，可以像使用列表索引一样使用键，如下所示：

```python
In [206]: chems['HCl']
Out[206]: 'acid'
```

这工作得很好，直到你请求一个不存在的键，此时 Python 将引发 KeyError。为避免这种情况，请使用 get() 方法，它允许你为不存在的键提供默认值：

```python
In [207]: chems.get('KOH', 'unknown')
Out[207]: 'unknown'
```

传递给 get() 方法的第二个参数（'unknown'）是默认返回值。现在，当你请求缺失的键（如氢氧化钾）时，该方法将返回 'unknown'。

你也可以使用 in 关键字检查键是否存在：

```python
In [208]: 'NaOH' in chems
Out[208]: True
```

## 向字典添加键值对

要向字典添加键值对，可以使用索引方法（参见 In [196] 行：）或使用 update() 方法：

```python
In [209]: chems.update({'KOH': 'base'})
In [210]: chems
Out[210]: {'HCl': 'acid', 'NaOH': 'base', 'HNO3': 'acid', 'KOH': 'base'}
```

要添加多个键值对，请用逗号分隔它们：

```python
In [211]: chems.update({'KOH': 'base', 'Ca(OH)2': 'base'})
```





## 合并字典

你也可以使用 update() 方法将一个字典添加到另一个字典中，但更简洁的方法是使用 ** 运算符。让我们将三个字典链接在一起，构建第四个字典：

```
In [212]: d1 = dict(Harry='good', Draco='bad')
In [213]: d2 = dict(Hermione='good', Tom='bad')
In [214]: d3 = dict(Ron='good', Dolores='bad')
In [215]: d4 = {**d1, **d2, **d3}
```

```
In [216]: d4
Out[216]: {'Harry': 'good',
'Draco': 'bad',
'Hermione': 'good',
'Tom': 'bad',
'Ron': 'good',
'Dolores': 'bad'}
```

## 从字典中删除键值对

要删除键值对，将键传递给 pop() 方法：

```
In [217]: chems.pop('Ca(OH)2')
Out[217]: 'base'
```

```
In [218]: chems
Out[218]: {'HCl': 'acid', 'NaOH': 'base', 'HNO3': 'acid', 'KOH': 'base'}
```

请注意，此方法会返回值，因此如果需要，可以在弹出时将其赋值给变量：

```
In [219]: val = chems.pop('KOH')
In [220]: val
Out[220]: 'base'
```

你也可以使用 del 关键字删除元素；例如，del chems['KOH']。

## 为键创建默认值

setdefault() 方法允许你检查键是否存在，如果不存在，则为该键设置一个值。否则，它将返回该键的值。以下是示例：

```
In [221]: solar_system = {'Sol': 0, 'Mercury': 1, 'Venus': 2, 'Earth': 3}
In [222]: solar_system.setdefault('Mars', 4)
Out[222]: 4
```

```
In [223]: solar_system
Out[223]: {'Sol': 0, 'Mercury': 1, 'Venus': 2, 'Earth': 3, 'Mars': 4}
```

因为键 'Mars' 不存在，该方法添加了该键及其在太阳系中的顺序 4。但是，如果你尝试更改现有键（如 'Earth'），该方法将只返回其值且不做任何更改：

```
In [224]: solar_system.setdefault('Earth', 42)
Out[224]: 3
```

```
In [225]: solar_system
Out[225]: {'Sol': 0, 'Mercury': 1, 'Venus': 2, 'Earth': 3, 'Mars': 4}
```

假设你想统计 Pfizer、Moderna 和 Johnson & Johnson 在 2021 年与冠状病毒相关的文章中被提及的次数。你计划将计数存储在字典中。`fromkeys()` 方法将帮助你通过用相同的初始值填充键来设置此字典。默认值为 `None`，但在此示例中，请使用 0。你需要以元组形式传递键，后跟一个值：

```
In [226]: companies = ('Pfizer', 'Moderna', 'Johnson & Johnson')
```

```
In [227]: company_counts = dict.fromkeys(companies, 0)
```

```
In [228]: company_counts
Out[228]: {'Pfizer': 0, 'Moderna': 0, 'Johnson & Johnson': 0}
```

## 执行反向查找

字典经过优化，可以高效地查找给定键对应的值。但有时你可能想查找对应于给定值的所有键（例如查找与电话号码关联的名称）。没有内置功能来执行“反向查找”，因此你需要定义一个函数来完成该任务。让我们来看一下：

```
In [229]: def lookup_keys(d, v):
    ... keys = []
    ... for k in d:
    ... if d[k] == v:
    ... keys.append(k)
    ... return keys
```

我们尚未介绍函数，因此让我解释一下。我们使用 `def` 关键字定义了一个名为 `lookup_keys` 的函数，该函数有两个参数：`d`（表示字典）和 `v`（表示值）。当你按下 ENTER 时，Python 会自动缩进四个空格，这表示你正在函数内部工作。因为同一个值可以关联多个键，我们创建了一个名为 keys 的空列表来保存键。接下来，我们遍历字典中的键，如果键的值与指定值（v）匹配，则将其追加到列表中。循环结束后，我们使用 return 关键字返回列表，这结束了函数并使列表对程序的其余部分可访问。

让我们使用上一节中的 solar_system 字典来测试该函数。将字典名称和 3（即第三颗行星）作为参数传递：

```
In [230]: lookup_keys(solar_system, 3)
Out[230]: ['Earth']
```

如你所料，反向查找的速度比正向查找慢。

## 打印字典

如果使用 print() 函数打印字典，你将得到用于构建字典的所有大括号、引号和逗号。为了避免这种情况，你可以使用“美化打印”技术。

如果你在网上搜索“美化打印 Python 字典”，你会发现许多方法，例如 pprint()，它们比内置的 print() 函数产生更易读的输出。让我们在这里看看其中一种方法，即 json.dumps() 方法。

json.dumps() 方法将 Python 对象转换为 JSON 字符串。这反过来会将字典格式化为格式优美的 JSON。该方法接受三个用于美化打印的参数：字典名称、一个布尔值（True 或 False），用于指示是否对键进行排序，以及用于缩进的空格数。

在以下示例中，我们导入 json，创建一个字典（d），然后使用 print() 函数和 json.dumps() 打印它。为了比较：

```
In [231]: import json
```

```
In [232]: letter_order = dict(z=26, c=3, a=1, b=2, g=7, t=20)
```

```
In [233]: print(letter_order)
{'z': 26, 'c': 3, 'a': 1, 'b': 2, 'g': 7, 't': 20}
```

```
In [234]: print(json.dumps(letter_order, sort_keys=False, indent=4))
{
    "z": 26,
    "c": 3,
    "a": 1,
    "b": 2,
    "g": 7,
    "t": 20
}
```

JSON 输出比 print() 返回的水平布局更易于消化。但是，它仅适用于 JSON 支持的数据类型，这意味着嵌入式集合和函数将失败。

虽然我们还未涉及此内容，但值得注意的是，你可以使用 for 循环、内置的 sorted() 函数和 print() 来遍历、排序和打印字典。你甚至可以使用 f-strings 将其“美化”，如以下示例所示：

```
In [235]: for k in sorted(letter_order):
   ...:     print(f'{k}: {letter_order[k]}')
   ...: 
a: 1
b: 2
c: 3
g: 7
t: 20
z: 26
```

你可以通过在 print 命令的第一个单引号后添加空格或制表符（\t）来缩进输出，类似于 json.dumps() 方法。试一试。

## 测试你的知识

- 15. 你会使用什么来初始化一个所有值都为空的字典？
  - a. setdefault() 方法
  - b. fromkeys() 方法
  - c. update() 方法
  - d. 内置的 zip() 函数

- 16. 关于字典的哪个陈述是错误的？
  - a. 成员资格搜索非常快。
  - b. 字典经过优化，用于查找给定值的键或键。
  - c. 你可以使用 pprint() 模块美化打印字典。
  - d. 字典比列表更占用内存。

- 17. 创建一个笑话字典，将铺垫语映射到笑点。以下是几个供你开始："你听说过那起绑架案吗？他睡了三个小时。" "我组了一个名为 999 Megabytes 的乐队。" "你永远拿不到演出机会。" "我听说你不得不枪杀你的狗。他生气了吗？" "他对此不太高兴。"

- 18. 在 contacts['Nix', 'Goaty'] = 'goatynix@gmail.com' 中，方括号内保存的是什么数据类型？
  - a. 字符串
  - b. 列表
  - c. 元组
  - d. 集合

## 总结

在本章中，你学习了 Python 中用于处理集合的四种数据类型。元组是一种不可变序列类型，按定义顺序存储由整数索引的对象集合。列表是一种可变序列类型，按定义顺序存储由整数索引的对象集合。集合是一种可变集合类型，存储无序的唯一对象集合。字典是一种可变映射类型，存储由唯一对象（键）组成的有序集合，这些键映射到关联对象（值）。

这些内置数据结构各有用途，也有其自身独特的行为。元组内存高效，是保存对象“安全”的好地方，因为它们在创建后不可更改。列表是可变的，因此灵活且适用于许多任务，尽管成员资格搜索较慢。集合可以用于高效地从数据集中删除重复项，提供非常快速的成员资格搜索，并允许你执行数学集合运算，如并集和交集。字典也提供快速的成员资格搜索，并让你轻松为标记数据设置关联数据库。如果你不确定某种数据类型将如何表现，请花时间在交互式控制台中测试它，然后再将其纳入代码中。

还有很多东西要学习。推导式（我们将在下一章中介绍）为创建列表、集合和字典提供了简写方法。重要模块，如 collections 和 itertools，为处理容器数据类型提供了有用的工具。我们将在第 11 章中介绍这些内容。然后，在第 12 章中，我们将介绍如何将外部数据集加载到列表、集合等中，而不是逐个输入。目前，是时候学习流程控制了。




# 10

# 流程控制

![](img/3b0a354c7b79ca72ad906e36596b24ff_290_0.png)

到目前为止，我们一直关注程序的组成部分，例如表达式、变量和数据类型。我们将其中一些串联成简单的可执行指令，但这些指令大多是线性的；换句话说，它们是按照编写的顺序执行的。更复杂的程序将包含分支指令，这些指令可以跳过整个代码段、跳回开头，或在多个选项中做出决定。为了处理这些情况，你需要一种方法来控制代码的流程。

执行流程是指程序中语句运行的顺序。执行从代码顶部的第一条语句开始，之后语句按顺序读取。但这个顺序不必是从上到下。事实上，大多数程序的流程会像繁忙路口的汽车一样改变方向。

流程控制语句使 Python 能够决定接下来执行哪些指令。你可以将这些语句视为流程图中的菱形，表示需要做出决定才能继续前进（图 10-1）。

![](img/3b0a354c7b79ca72ad906e36596b24ff_291_0.png)

图 10-1：菱形代表流程图中的一个决定。

此流程图评估 number 变量是否大于或等于 3。由此产生的决定会导致代码选择一条路径或另一条路径，这个过程称为分支。

在本章中，我们将讨论 if、else、elif、while、for、break 和 continue 流程控制语句及子句。我们还将探讨监控执行流程的方法，并处理可能发生的任何异常。

## if 语句

if 语句是一种条件语句，也称为关系语句。所有控制语句（包括 if 语句）都以冒号 (:) 结尾，后面跟着一个缩进的代码块。只有当 if 语句的条件为 True 时，这个缩进的子句才会执行。否则，该子句会被跳过。

例如，这段代码片段检查 42 是否小于 2。只有当条件测试为 True 时，它才会打印一条消息：

```
In [1]: if 42 < 2:
   ...:     print("That's crazy!")
In [2]: ...
```

所有 if 语句都必须表达一个 *条件*，即一个为真或假的表达式。此示例使用了比较运算符（`<`）来表达条件。另一种选择是使用布尔值（在第 8 章中介绍）。

如果你运行这段代码，应该会注意到没有任何事情发生。这是因为该语句的求值结果为 False。这没问题，但在大多数情况下，你不希望显式处理 False 的结果，哪怕只是为了表明没有缺少代码。

你可以通过添加 else 子句来实现这一点，如果 if 语句不执行，则执行该子句。图 10-1 中的菱形代表一个 if-else 语句，其工作原理如下：

```
In [3]: number = 2

In [4]: if number < 3:
   ...:     print(number)
   ...: else:
   ...:     print('Out of range.')

2
```

else 子句代表图 10-1 中的 False 分支。如果 if 语句中的条件不满足，它会打印字符串 ‘Out of range.’

## 使用代码块

if 语句和 else 子句下方紧跟的代码行都要缩进。缩进代码告诉 Python 解释器，一组语句属于特定的 *代码块*。这些块作为一个单元执行，并在缩进级别降回零或与包含块相同的级别时结束。

大多数编程语言都使用特定语法来构建代码，例如使用花括号（`{}`）来标记块，使用分号（`;`）来结束行。Python 使用空白字符，因为它在视觉上更易于理解，如图 10-2 所示，该图展示了前面的 if 语句。

```
If number <= 3:
┌─────────────────────┐ Block 1
│print(number)        │
└─────────────────────┘
else:
┌─────────────────────┐ Block 2
│print('Out of range.')│
└─────────────────────┘
```

图 10-2：代码块示例

第一行末尾的冒号会让 Python 知道即将出现一个新的代码块。块中的每一行都必须缩进相同的空格数。在图中，Block 1 是 if 语句条件为 True 时运行的代码。

接下来的 else 子句返回到之前的缩进级别。else 后面的冒号表示另一个块的开始（即 if 语句条件为 False 时运行的块，也就是 Block 2），这也必须缩进。

我们一直在处理单一缩进级别，但块可以包含更深层缩进或嵌套的块。在以下示例中，In [7] 行之后的每个输入行都代表一个新的代码块：

```python
In [5]: genus = 'rattus'

In [6]: species = 'norvegicus'

In [7]: if genus == 'rattus':
    ...:     if species == 'norvegicus':
    ...:         print('The common brown rat.')
```

普通棕色大鼠。

如果你在缩进代码时出错，不用担心。Python 会提醒你。根据错误发生的位置（例如在函数内部或外部），它会引发 SyntaxError 或 IndentationError。

> **注意** 根据 PEP8 风格指南（https://pep8.org/#indentation/），每个缩进级别应使用四个空格，并且优先使用空格而不是制表符。默认情况下，Spyder 文本编辑器会将制表符转换为四个空格，因此你可以降低重复性劳损的风险。你可以在“工具 ▶ 首选项 ▶ 编辑器 ▶ 源代码 ▶ 缩进字符”下找到此选项。

## 使用 else 和 elif 子句

if 语句还带有一个可选子句，称为 elif（“else-if”的缩写），当 if 语句求值为 False 时，它会测试另一个条件。elif 子句允许你检查多个表达式是否为 True，并在任一条件求值为 true 时立即执行一个代码块。然后，你可以使用 else 子句作为最终的“兜底”选项，当之前的任何条件都不满足时运行。

让我们使用 elif 和 else 来比较一个单一变量，该变量表示核反应堆的核心温度（摄氏度），并将其与几种可能的响应进行比较：

```python
In [8]: core = 300

In [9]: if core < 200:
    ...:     print("Core is shut down")
    ...: elif 200 <= core < 300:
    ...:     print("Core is below optimum")
    ...: elif core == 300:
    ...:     print("Core is at optimum")
    ...: elif 300 < core < 1800:
    ...:     print("Core is above optimum")
    ...: else:
    ...:     print("Meltdown! Run for your life!")
```

核心处于最佳状态

代码首先将 300° 摄氏度的最佳工作温度分配给 core 变量。接下来，if 语句测试温度是否低于 200°。如果是，则应关闭核心，因此会打印相应的消息。接下来，一系列 elif 子句会查看其他结果，例如核心温度正好为 300°，并打印相应的响应。最后，如果所有前面的条件都求值为 False，则执行 else 子句。这将捕获大于或等于 1800 的核心值。用 else 子句结束 if 语句块可确保至少执行一个子句，并且你不会得到空响应。

使用 else 子句时，你需要非常小心，确保代码正确处理所有可能的值范围。例如，以下代码会打印熔毁警告，即使核心温度只有 200°。看看你能否找出哪里出了问题：

```
In [10]: core = 200

In [11]: if core < 200:
   ...:     print("Core is shutdown")
   ...: elif 200 < core < 300:
   ...:     print("Core is below optimum")
   ...: elif core == 300:
   ...:     print("Core is at optimum")
   ...: elif 300 < core < 1800:
   ...:     print("Core is above optimum")
   ...: else:
   ...:     print("Meltdown! Run your life!")
Meltdown! Run your life!
```

由于此代码未显式处理正好为 200 的核心值，因此它在 else 子句中被求值，导致出现错误消息和大量不必要的兴奋。

还要确保只有一个条件求值为 True。使用 elif 的一个优点是，如果某个条件求值为 True，程序将执行其对应的块并立即退出语句。这很高效，但如果多个 elif 条件求值为 True，则只有与第一个 True 条件关联的块会执行。

为了说明这一点，以下是一段编写不良的代码，它使用 elif 来递增多个计数变量，这些变量的条件有重叠：

```
In [12]: dogs = ('poodle', 'bulldog', 'husky')

In [13]: cats = ('persian', 'siamese', 'burmese')

In [14]: popular_breeds = ('poodle', 'persian', 'siamese')

In [15]: dog_count = 0
```




In [16]: cat_count = 0

In [17]: popular_breeds_count = 0

In [18]: animal = 'poodle'

In [19]: if animal in dogs:
    ...:     dog_count += 1
    ...: elif animal in cats:
    ...:     cat_count += 1
    ...: elif animal in popular_breeds:
    ...:     popular_breeds_count += 1

In [20]: dog_count
Out[20]: 1

In [21]: cat_count
Out[21]: 0

In [22]: popular_breeds_count
Out[22]: 0

这段代码首先分配狗品种、猫品种和组合热门品种的元组。然后为每个类别分配计数变量，之后将贵宾犬品种分配给 animal 变量。

接下来，一系列条件语句评估 animal 变量。如果它在 dogs 元组中，dog_count 变量加 1。否则，如果它在 cats 元组中，cat_count 变量加 1，然后，如果它只在 popular_breeds 元组中，popular_breeds_count 加 1。

当你运行代码并检查计数时，它们是不正确的。

尽管“poodle”同时存在于 dogs 和 popular_breeds 元组中，但只有 dog_count 变量被更新了。因为第一个 elif 子句评估为 True，if 语句立即终止，热门品种评估从未执行。

## 使用三元表达式

为方便起见，Python 允许你将 if-else 块合并为一个称为三元表达式的单个表达式，其语法如下：

```
true expression if condition else false expression
```

这是一个示例：

```
In [23]: core = 1801

In [24]: 'Run for your lives!' if core >= 1800 else 'So far so good!'
Out[24]: 'Run for your lives!'
```

三元表达式让你以可读性为代价编写简洁的代码。它们只应用于简单直接的条件和表达式。

## 使用布尔运算符

为了进一步帮助你进行比较，Python 提供了 and、or 和 not 运算符。这三个运算符比较布尔值并评估为布尔值。

布尔运算符的可能结果可以用真值表显示，我们在表 10-1 中展示。

### 表 10-1：and/or 运算符的真值表

| 表达式 | 求值结果 |
|---|---|
| True and True | True |
| True and False | False |
| False and True | False |
| False and False | False |
| True or True | True |
| True or False | True |
| False or True | True |
| False or False | False |

如你所见，and 运算符只有在两个布尔值都为 True 时才将表达式评估为 True。or 运算符在任一布尔值为 True 时评估为 True。例如，如果你吃了玉米片或葡萄干麦片，你可以说早餐吃了“谷物”，但除非你同时吃了培根和鸡蛋，否则不能说你吃了“培根和鸡蛋”。

not 运算符只作用于一个表达式或布尔值，并评估相反的布尔值。例如：

```
In [25]: not False
Out[25]: True
```

使用 and、or 和 not，你可以构建更复杂的比较来控制代码的执行流程。在控制台中尝试几个示例：

```
In [26]: 'a' == 'a' and 10 > 2
Out[26]: True
```

```
In [27]: (10 > 2) and (42 > 2) and ('a' == 'b')
Out[27]: False
```

```
In [28]: (10 < 2) or ('a' != 'b')
Out[28]: True
```

Python 将从左到右评估每个表达式，直到得到一个单一的布尔值。然后它将这些布尔值归约为一个单一值，要么是 True，要么是 False。运算顺序如下：
数学运算符 -> 比较运算符 -> not 运算符 -> and 运算符 -> or 运算符

使用布尔运算符，你可以在 if 语句中比较多个变量。下面是一个示例，使用腿的数量和发出的声音来区分动物：

```
In [29]: legs = 4

In [30]: sound = "bark"
```

```
In [31]: if legs == 4 and sound == "bark":
    ...: print('a dog')
    ...: elif legs == 4 and sound == "meow":
    ...: print('a cat')
a dog
```

在前一个示例中，if 语句执行需要两个条件都为 True。在下一个示例中，只需要一个条件为 True：

```
In [32]: today = 'Sunday'
```

```
In [33]: if today in ('Saturday', 'Sunday'):
    ...: print('Enjoy your weekend!')
Enjoy your weekend!
```

如果 today 是星期六或星期日，那么你就在周末，并且会调用 print() 函数。

请注意，使用 if 语句语法时很容易出错。下面的代码看起来合乎逻辑，但无论 today 变量的值如何，它都将评估为 True：

```
In [34]: today = 'Saturday'
```

```
In [35]: if today == 'Saturday' or 'Sunday':
    ...: print('Enjoy your weekend!')
Enjoy your weekend!
```

## 循环

循环允许重复关键字下缩进的某些步骤。重复会持续直到满足某个条件，这使得循环很像 if 语句，但它们可以运行多次。Python 使用 while 和 for 关键字进行循环。它们分别对应条件控制循环和集合控制循环。

while 关键字加上一个条件构成 while 语句。这些语句用于重复执行一段代码，直到给定条件评估为 False。此时，程序中循环后的下一行将被执行。语法如下：

```
while some condition is True:
    do something
```

for 关键字用于重复执行一段代码固定次数，或遍历一系列项目。基本语法如下：

```
for something in something:
    do something
```

当 for 循环遍历完所有项目时，其底层条件变为 False，循环结束并将控制权返回给 for 循环块下的第一行代码。

## while 语句

while 语句测试一个条件并反复执行该块，直到条件为 False（图 10-3）或你使用 break 语句显式结束循环（稍后详述）。事实上，while 循环可以无限运行下去。

![](img/3b0a354c7b79ca72ad906e36596b24ff_298_0.png)

图 10-3：通用 while 循环的流程图

while 循环在执行某个操作直到达到目标时很有用。例如，你可以模拟一群鹿的人口增长，直到人口达到目标值，此时模拟循环可以停止并记录详细信息，例如达到目标所需的时间或成年鹿的平均体重。

一个更简单的示例是测试密码。在以下代码中，我们给用户设定次数来输入正确的值。

```
In [36]: password = ''
```

```
In [37]: count = 0
```

```
In [38]: while password != "Python":
    ...:     password = input("Enter your password: ")
    ...:     count += 1
    ...:     if count > 3:
    ...:         print("No more tries.")
    ...:         break
```

在这个示例中，我们首先创建一个空密码变量并将 count 变量设置为 0。然后我们使用 while 关键字启动一个循环。如果 password 不等于 "Python"，缩进的 while 子句将提示用户输入密码。然后它将 count 变量加 1，并使用 if 语句检查允许的次数是否已超过。如果评估为 True，则告知用户已超过允许的尝试次数，break 关键字结束循环。如果 count 小于或等于 3，循环将继续提示用户输入密码。如果用户输入正确密码，循环将毫无声响地结束。

![](img/3b0a354c7b79ca72ad906e36596b24ff_299_0.png)

图 10-4：密码 while 循环的流程图

循环的每次执行称为一次 *迭代*。while 循环可以无限迭代，因为循环次数在开始时未明确指定。while 循环可以运行一百万次，或在第一次迭代后结束，具体取决于其条件是否满足。

**注意** 如果你的程序陷入无限循环，可以使用 CTRL-C 停止程序并退出。

## 测试你的知识

- 1. 每个新代码块应缩进 ___ 个空格。
- 2. 判断正误：or 运算符只有在 *两个* 布尔值都为 True 时才将表达式评估为 True。
- 3. 编写一个永不结束的 while 循环，然后使用 CTRL-C 停止它。
- 4. 以下哪些值可用于表示 False？
  a. 0
  b. 0.0
  c. F
  d. 以上全部
- 5. 要形成猪拉丁文，取一个以辅音开头的英文单词，将辅音移到末尾，然后加上“ay”。如果单词以元音开头，只需在末尾加上“way”。使用 Spyder 文本编辑器编写一个程序，接受一个单词作为输入，并使用索引和切片返回其猪拉丁文等效形式。保持程序运行，直到用户决定退出。

## for 语句

for 语句允许你执行指定次数的循环。这个次数通常使用内置 range() 函数指定。这个内存高效的函数返回一个均匀间隔的数字序列，默认从 0 开始，并在指定端点之前结束。range() 函数的语法如下：

```
range(start, stop, step).
```

start 和 stop 参数是可选的。如果省略，start 参数默认为 0，step 默认为 1。




这里有一个示例，其中 for 循环使用 range() 来打印五个数字：

```
In [39]: for i in range(5):
   ...:     print(i)
...
0
1
2
3
4
```

请注意，输出中不包含 5。这是因为该函数读取到 stop 值但不包含它。for 语句下方的块是缩进的，与 while 循环一样。

这里有一个示例，使用 range() 的所有三个参数（start、stop、step）来打印从 1 到 6 的每隔一个数字：

```
In [40]: for i in range(1, 6, 2):
   ...:     print(i)
...
1
3
5
```

请注意，前面代码中的 i 是按惯例在遍历数字范围时使用的。任何合法的变量名（例如 num 或 number）都可以。如果你使用 linter 来检查代码，则更倾向于使用下划线（_）；其他名称有时会触发未使用变量警告。

你可以将 range() 与 len() 函数结合使用，以获取任意大小序列的终点。这里有一个示例：

```
In [41]: my_list = ['a', 'b', 'c', 'd', 'e']
In [42]: for i in range(len(my_list)):
   ...:     print(my_list[i])
...
a
b
c
d
e
```

这段代码首先将字母列表赋值给 my_list 变量。在下面的 if 语句中，将由 len() 函数确定的列表长度传递给 range() 函数，以设置迭代次数。每次迭代时，i 的当前值用作列表的索引，并打印相应的字母。

虽然它有效，但这段代码不够 Pythonic。幸运的是，你可以直接在 for 语句中使用可迭代对象。请记住，可迭代对象是可以一次返回一个项目的对象。这些包括 range、list、tuple、string、set 等序列类型。因此，你不需要跟踪可迭代对象的大小或使用运行索引。这里是前面的代码片段

```
In [43]: for item in my_list:
    ...:     print(item)

a
b
c
d
e
```

注意代码读起来几乎就像英语。这已经是最 Pythonic 的了！

> **注意**
> 在遍历列表时，永远不要向列表添加或删除项目。如果要在循环期间更改列表，请将更改追加到新列表。

你甚至可以遍历字符串并打印其字符，而无需使用独立变量来保存字符串：

```
In [44]: for letter in "Python":
    ...:     print(letter)

P
y
t
h
o
n
```

如果在循环期间需要项目的索引，最佳解决方案是使用内置的 enumerate() 函数。该函数为可迭代对象的每个项目添加一个计数器并返回一个 enumerate 对象，从而允许你遍历可迭代对象并跟踪迭代次数。第一个索引值默认从 0 开始，但你可以通过指定起始索引来覆盖它。以下示例从列表数据类型生成带编号的项目列表（从 1 开始）：

```
In [45]: equipment_list = ['binoculars', 'rock hammer', 'hand lens']
```

```
In [46]: for index, item in enumerate(equipment_list, start=1):
    ...:     print(index, item)

1 binoculars
2 rock hammer
3 hand lens
```

enumerate() 的其他用途包括从列表中每隔 n 个项目进行选择、在 n 个项目后结束循环，以及在绘图时使用索引作为线条粗细或符号大小。

## 循环控制语句

循环控制语句用于在循环内部更改正常的执行顺序。之前，你使用 break 语句来中断并结束 while 循环。Python 还使用 continue 和 pass 语句来控制循环。

## break 语句

break 关键字允许你随时退出循环的代码块。常见用法是将 while 设置为 True（while True:），然后在满足条件时“手动”跳出循环。因为 True 始终求值为 true，没有条件可以停止循环，所以你必须使用 break 来强制退出。

在嵌套循环中，break 仅终止其所在的块以及任何内部块。外部循环将继续运行。例如，以下示例包含两个嵌套循环：

```
In [47]: mythbusters = ['Kari', 'Grant', 'Tory']

In [48]: MYTHBUSTERS = ['Adam', 'Jamie']

In [49]: for star in mythbusters:
    ...:     for big_star in MYTHBUSTERS:
    ...:         if big_star == 'Adam':
    ...:             break
    ...:         print(star, big_star)
Kari Adam
Grant Adam
Tory Adam
```

虽然 break 语句中断了内部 for 循环并阻止打印 "Jamie"，但外部循环运行到了完成。

## continue 语句

continue 关键字会立即将控制权返回到循环的开头，跳过其下方的任何循环子句。例如，以下示例使用 while 循环来评估用户的用户名和密码。在 Jupyter Qt 控制台中输入代码，然后使用 SHIFT-ENTER 运行它：

```
In [50]: while True:
    ...:     name = input('Enter your username: ')
    ...:     if name == 'Alice':
    ...:         continue
    ...:     pwd = input('Enter your password: ')
    ...:     if pwd == 'S_Star_Lord':
    ...:         break
    ...:     else:
    ...:         print('That password is incorrect')
```

当然，第一步是获取正确的用户名。如果第一个 if 语句的条件求值为 True（名称不是 "Alice"），continue 语句会中断循环并重新启动序列 1。如果名称通过测试，则跳过 continue 语句，并提示用户输入密码 2。如果他们输入了正确的值，break 语句会结束循环 3。否则，他们会收到错误提示，循环重新开始。

## pass 语句

你可以使用 pass 关键字构建“空”循环，或不执行任何操作的块。这些关键字充当未来代码的占位符，或标记你有意省略某处的位置。举个例子，在这段代码中，我们选择不打印 Python 中的 h：

```
In [51]: word = 'Python'

In [52]: count = 0

In [53]: while count < len(word):
    ...:     if count < 3:
    ...:         print(word[count])
    ...:     elif count == 3:
    ...:         pass
    ...:     else:
    ...:         print(word[count])
    ...:     count += 1
```

这段代码将“Python”赋值给 word 变量，将 0 赋值给 count 变量。当 count 值小于 word 的长度时，循环会打印 word 中按当前 count 值索引的每个字符。但是，如果 count 等于 3，则使用 pass 关键字在不执行任何操作的情况下继续循环。你可以通过仅打印 count < 3 和 count > 3 来完成同样的事情，但事后看来这可能被视为索引错误（参见前面的核心温度示例，行 In [10]–[11]）。通过引用 h 并使用 pass，很明显你知道自己在做什么。你基本上是在说：“我知道这个索引处有一个字母，我是故意不打印它。”

## 使用推导式替换循环

在 Python 中，推导式是一种从现有序列构建新序列（如列表、集合或字典）的方法。例如，你可能希望创建一个新列表，其中包含另一个列表中数字的对数。作为标准循环的替代方案，推导式更快速、更优雅、更简洁。推导式的缺点是你无法在循环中嵌入 print() 函数来帮助跟踪发生了什么。在使用复杂表达式时，它们也可能相当难以阅读，但对于简单表达式，它们无可匹敌。Python 支持列表、字典、集合的推导式，以及我们将在下一章讨论的生成器。

## 列表推导式

使用 `list comprehension` 创建新列表时，将推导式表达式放在方括号中。要使用条件从现有可迭代对象中选择项目，请使用此语法：

```
new_list = [item for item in iterable if item satisfies condition]
```

如果你想在将项目添加到新列表之前修改这些项目或生成新项目，请使用此语法：

```
new_list = [expression for item in iterable if condition]
```

例如，这里有一个示例，它获取一个字符串，遍历它，将每个字母大写，并将大写字母追加到新列表中：

```
In [54]: word = 'Python'
```

```
In [55]: letters = [letter.upper() for letter in word]
```

```
In [56]: letters
Out[56]: ['P', 'Y', 'T', 'H', 'O', 'N']
```

这里，我们将字符串赋值给 word 变量，然后使用列表推导式 `[letter.upper() for letter in word]` 创建了 letters 列表。请注意语法有点反直觉，因为循环变量（letter）出现在它被定义之前。

以下示例从 "Python" 中提取大写 "P"。请注意你可以在推导式中使用 if 语句：

```
In [57]: cap = [letter.upper() for letter in word if letter.isupper()]
```

```
In [58]: cap
Out[58]: ['P']
```

行 In [57] 中的单行列表推导式等效于使用标准 for 循环的以下代码：

```
In [59]: cap = []
```

```
In [60]: for letter in word:
    ...:     if letter.isupper():
    ...:         cap.append(letter)
```

在这种情况下，列表推导式为你节省了三行代码。你还可以使用嵌套 for 循环创建列表推导式，如下所示：

```
In [61]: first = ['Python is ']
```

```
In [62]: last = ['fun', 'easy', 'neat']



In [63]: print([f + ' ' + l for f in first for l in last])
['Python is fun', 'Python is easy', 'Python is neat']

你可以在 https://docs.python.org/3/tutorial/datastructures.html 上查看更多列表推导式示例。

## 字典推导式

字典推导式类似于列表推导式，但它们使用键值对 (k, v) 代替项目，用花括号括起来，并返回字典而不是列表。

你可以在现有字典上使用字典推导式，在这种情况下，你可以根据某个条件从现有字典中选择键值对 (k, v)，或者基于条件对键和/或值使用表达式。一般语法如下：

```
new_dict = {k:v for (k, v) in dictionary if k, v satisfy condition}
```

或者：

```
new_dict = {k-expr:v-expr for (k, v) in dictionary if condition}
```

当在另一种可迭代对象（如列表）上使用字典推导式时，你可以选择和/或更改可迭代对象中的现有项目，以充当新字典中的键值对。语法各不相同，但大致如下：

```
new_dict = {item:item-expr for item in iterable if condition}
```

请注意，表达式可以更改用于键、值或两者的项目。

以下示例从列表中提取偶数，并将其映射为平方：

```
In [64]: inputs = [1, 2, 3, 4, 5, 6]
```

```
In [65]: new_dict = {item:item**2 for item in inputs if item % 2 == 0}
```

```
In [66]: new_dict
Out[66]: {2: 4, 4: 16, 6: 36}
```

这里我们将两个元组（mineral 和 hardness 变量）压缩在一起，创建莫氏著名矿物硬度表的一部分：

```
In [67]: mineral = 'talc', 'gypsum', 'calcite'
```

```
In [68]: hardness = 1, 2, 3
```

```
In [69]: mohs = {m: h for (m, h) in zip(mineral, hardness)}
```

```
In [70]: mohs
Out[70]: {'talc': 1, 'gypsum': 2, 'calcite': 3}
```

请注意，你也可以通过调用内置的 `dict()` 函数来生成 `mohs` 字典，如下所示：

```
In [71]: mohs = dict(zip(mineral, hardness))
```

## 集合推导式

集合推导式用花括号括起来，并返回无序集合。你可以使用以下语法从可迭代对象中选择现有项目：

```
new_set = {item for item in iterable if item satisfies condition}
```

或者，你可以在将项目添加到新集合之前，通过应用基于条件的表达式来更改项目或派生新项目：

```
new_set = {expression for item in iterable if condition}
```

以下示例返回字符串中所有唯一的字符，因为集合不允许重复值（这与 set() 函数相同）：

```
In [72]: pond_animals = ['turtle', 'duck', 'frog', 'turtle', 'snail', 'duck']

In [73]: unique_animals = {animal for animal in pond_animals}

In [74]: unique_animals
Out[74]: {'duck', 'frog', 'snail', 'turtle'}
```

这里我们使用表达式来计算单词长度：

```
In [75]: unique_word_lengths = {len(word) for word in pond_animals}

In [76]: unique_word_lengths
Out[76]: {4, 5, 6}
```

## 处理异常

当 Python 在执行过程中遇到错误时，会发生异常。这会导致它“引发异常”并生成一个表示错误的 Python 对象。如果不立即处理，异常会导致程序终止并显示错误消息。

幸运的是，可以通过流程控制来“捕获”并处理异常。这为你提供了修复问题、重试、提供更有用的错误消息或抑制错误的机会。

## 使用 try 和 except

Python 提供了带有 except 子句的 try 语句，以帮助你处理异常。try 语句允许你隔离可能包含错误并导致程序崩溃的代码。如果代码包含错误，except 子句将通过提供仅在引发异常时执行的代码来处理它。

最简单的异常处理仅仅防止程序不体面地崩溃。它会发出警报并（希望如此）显示一条有用的消息。以下示例旨在处理用户的错误输入：

```
In [77]: try:
    ...:     age = int(input("Enter your age in years: "))
    ...: except:
    ...:     print("Please start again and enter a whole number.")
    ...:
```

请输入你的年龄（岁）：Harry
请重新开始并输入一个整数。

在这个示例中，age 值被转换为整数，因为我们希望年龄是以年为单位的整数。但用户改为输入了字母（Harry），这引发了 ValueError 异常，因为字母无法转换为整数。不过，你看不到这条错误消息，因为我们使用 try 语句捕获了异常，它的作用正是字面意思。它在隔离环境中尝试代码，让我们在程序崩溃之前有机会做些什么。在这里，我们向用户打印了一条消息，因此程序可以比较体面地结束。

在大多数情况下，你希望指定要处理的异常类型，而不是像之前代码片段中那样捕获所有内置异常。你可以在第 183 页的表 7-4 中找到异常类型列表。你也可以在控制台中创建你要查找的错误，并从生成的 Traceback 消息中读取异常名称。

让我们重写之前的代码片段以捕获 ValueError。只需在 except 后面放置适当的异常名称，如下所示：

```
In [78]: try:
    ...:     age = int(input("Enter your age in years: "))
    ...: except ValueError:
    ...:     print("Please start again and enter a whole number.")
    ...:
```

你还可以通过将多个异常类型作为带括号的元组放在 except 后面来捕获它们：

```
In [79]: except (ValueError, TypeError):
```

如果你想为每种错误类型使用不同的消息或采取不同的操作，只需在 try 语句中使用多个堆叠的 except 子句，格式如下：

```
try:
    something...
except ValueError:
    do something...
except TypeError:
    do something else...
```

你还可以将 Python 的错误消息融入到你自己的自定义版本中。异常带有参数，即 Python 描述发生了什么的官方消息。你可以通过在异常类型后指定一个变量（使用关键字 as）来使用参数。以下是一个示例：

```
In [80]: try:
 ...: age = int(input("Enter your age in years: "))
 ...: except ValueError as e:
 ...: print(e)
 ...: print("Please start again and enter a whole number.")
```

```
Enter your age in years: Steve
 invalid literal for int() with base 10: "Steve"
 Please start again and enter a whole number.
```

现在你既拥有了 Python 精确但技术性的解释，又拥有了面向非程序员的更友好说明。最后，你可以在所有 except 子句之后添加一个 else 子句。这样，如果在 try 块的其他地方没有引发异常，你就可以执行某些操作，例如确认操作成功：

```
In [81]: try:
 ...: age = int(input("Enter your age in years: "))
 ...: except ValueError as e:
 ...: print(f"\n{e}")
 ...: print("Please start again and enter a whole number.")
 ...: else:
 ...: print(f"You entered an age of {age} years")
```

```
Enter your age in years: 42
 You entered an age of 42 years
```

## 使用 raise 关键字强制引发异常

Python 的 raise 关键字允许你在发生条件时强制引发指定的异常。你可以使用它来引发内置错误类型或自定义错误。它在验证输入时特别有用，例如强制使用最大值，或者在使用正数时处理负数输入。

要了解如何创建自定义错误，请在 Spyder 的文本编辑器中输入以下内容，并使用任意名称保存：

```
word = input("Enter Harry's last name: ")
if word.lower() != "potter":
    raise Exception("I was looking for Potter!")
```



这里，你从用户处接受一个名字，将其转换为小写，并将其与 "potter" 进行比较。如果名称不匹配，你使用 raise 关键字并调用 Exception 类，向其传递一条自定义消息。
现在，运行文件并在提示时输入 "Houdini"。你应该在控制台中看到以下一般输出（为简洁起见已截断）：

```
Enter Harry's last name: Houdini
Traceback (most recent call last):
  ...
--snip--
File "C:/Users/hanna/file_play/junk.py", line 1, in <module>
    raise Exception("I was looking for Potter!")
Exception: I was looking for Potter!
```

要强制 Python 引发其内置异常之一，请使用内置异常类的名称（参见表 7-4）替换你之前使用的 Exception 类。在此示例中，我们引发 Python 的内置 TypeError 异常：

```
number = 'Steve'
if isinstance(number, int):
    pass
else:
    raise TypeError("Only integers are accepted.")
```

你可以在 https://docs.python.org/3/tutorial/errors.html 上阅读更多关于 raise 的内容。

### 忽略错误

如果你在循环时想要忽略错误怎么办？例如，假设你已使用 Python 的 None 关键字在数据集（data）中定义缺失或空示例值：

```
In [82]: data = [24, 42, 5, 26, None, 101]
```

你不想从数据集中删除这个占位符，因为它包含有价值的信息。它能让你知道数据集不完整，以及缺失数据的位置。但是，如果你尝试遍历数据并对其进行某些操作（例如将每个值除以 2），None 值将引发 TypeError 并导致程序崩溃：

```
In [83]: for sample in data:
   ...:     print(f"{sample / 2}")
   ...: 
12.0
21.0
2.5
13.0
Traceback (most recent call last):
  File "C:\Users\hanna\AppData\Local\Temp\ipykernel_5140/163932511.py", line 2, in <module>
print(f'{sample / 2}')
TypeError: unsupported operand type(s) for /: 'NoneType' and 'int'
```

我们可以组合多个流程控制元素来处理此缺失数据。在此，我们在 for 循环中使用带有 except 子句的 try 语句：

```
In [84]: for sample in data:
    ...:     try:
    ...:         x = sample / 2
    ...:         print(x)
    ...:     except TypeError:
    ...:         print("missing data")
12.0
21.0
2.5
13.0
missing data
50.5
```

现在，循环运行完成并标记出缺失数据的位置。
但是，如果你想完全跳过缺失数据怎么办？例如，你希望将输出传递给某个其他数学运算，而“缺失数据”值会干扰该运算？在这种情况下，请使用 continue 语句，如下所示：

```
In [85]: for sample in data:
    ...:     try:
    ...:         x = sample / 2
    ...:         print(x)
    ...:     except TypeError:
    ...:         continue
12.0
21.0
2.5
13.0
50.5
```

循环现在将缺失值视为不存在，因为它在遇到该值时会继续循环。请记住，continue 会立即将控制权返回到循环的开头。

## 使用日志跟踪执行

要控制程序的流程，你需要知道它在关键位置返回的内容。跟踪这一点的一种方法是使用 print() 函数。这允许你打印输出、变量的数据类型或关于重要步骤的其他有用信息。

print() 函数对小型程序效果很好，但如果你仅用它来质量控制代码，可能会付出代价。为了清理代码和输出，你可能需要稍后返回，删除所有包含 print() 的行，或者将它们注释掉（在行首放置 #），以便它们不运行。

对于大型程序，更好的选择是使用 logging 模块。该模块是随 Python 附带的标准库的一部分，它可以提供关于程序在你选择的任何位置正在执行的操作的自定义报告。五个日志级别允许你按重要性对消息进行分类。这些级别列于表 10-3 中。

### 表 10-3: Python 的日志级别

| 级别 | 函数 | 描述 |
| :--- | :--- | :--- |
| DEBUG | logging.debug() | 用于诊断问题的详细信息 |
| INFO | logging.info() | 确认事物按预期工作 |
| WARNING | logging.warning() | 工作代码中的意外事件或潜在的未来问题 |
| ERROR | logging.error() | 一个错误阻止了代码按预期运行 |
| CRITICAL | logging.critical() | 可能导致程序停止的严重错误 |

需要记录消息的大型程序在控制台中难以编写，因此请在 Spyder 的文本编辑器中输入以下示例，并将其保存为类似 logging.py 的名称。此代码使用 logging 来检查元音计数程序是否正常工作：

```
import logging
logging.basicConfig(level=logging.DEBUG,
                    format='%(asctime)s %(levelname)s - %(message)s')
word = 'scarecrow'
VOWELS = 'aeiouy'
num_vowels = 0
for letter in word:
    if letter in VOWELS:
        num_vowels += 1
        logging.debug("Letter & vowel count = %s-%s", letter, num_vowels)
```

保存文件并按 F5（或单击运行按钮）以执行代码。你应该看到以下一般输出：

```
In [86]: runfile('C:/Users/hanna/spyder-py3/temp.py', wdir='C:/Users/hanna/spyder-py3')
202x-09-27 14:37:30,578 DEBUG - letter & vowel count = s-0
202x-09-27 14:37:30,580 DEBUG - letter & vowel count = c-0
202x-09-27 14:37:30,581 DEBUG - letter & vowel count = a-1
202x-09-27 14:37:30,581 DEBUG - letter & vowel count = r-1
202x-09-27 14:37:30,581 DEBUG - letter & vowel count = e-2
202x-09-27 14:37:30,582 DEBUG - letter & vowel count = r-2
202x-09-27 14:37:30,582 DEBUG - letter & vowel count = c-2
202x-09-27 14:37:30,582 DEBUG - letter & vowel count = o-3
202x-09-27 14:37:30,583 DEBUG - letter & vowel count = w-3
```

让我们看看你做了什么。导入模块后，你使用 basicConfig() 方法来设置和格式化你想要查看的调试信息。DEBUG 级别是最低级别的信息，用于诊断详细信息。在此处添加时间戳 (%(asctime)s) 并非必要，但在调试长时间运行的程序时可能会变得重要。

设置好要计数的单词、元音常量和计数变量后，你开始遍历单词中的字母的 for 循环，并将每个字母与 VOWELS 的内容进行比较。如果字母匹配，你将 num_vowels 计数器加 1。

对评估的每个字母，你使用 logging.debug() 输入要与当前计数一起显示的自定义文本消息。日志输出在控制台中显示。你可以看到时间戳、日志级别和累积元音计数，以及哪些字母更改了计数。在此示例中，只有元音会更改计数，因此程序似乎按预期工作。

你可以将记录的消息重定向到永久文本文件，而不是在屏幕上显示它们。只需在 logging.basicConfig() 函数中使用 filename 关键字，如下所示：

```
logging.basicConfig(filename='vowel_counter_log.txt',
                    level=logging.DEBUG,
                    format='%(asctime)s %(levelname)s - %(message)s')
```

按原样编写，此代码将日志文件保存到与 Python 文件相同的文件夹中。要将其保存到其他位置，你需要指定路径。

print() 函数和 logging 都会减慢程序速度。但是，禁用日志消息更容易。使用 logging.disable() 函数，你可以用一行代码关闭某个级别的所有消息，如下所示：

```
import logging
logging.disable(logging.CRITICAL)
```

将 logging.disable() 放在程序顶部附近，就在 import 语句下方，可以让你轻松找到它，并通过用井号注释掉来开关消息，如下所示：

```
import logging
#logging.disable(logging.CRITICAL)
```

logging.disable() 方法将抑制指定级别及更低级别的所有消息。因为 CRITICAL 是最高级别，你可以使用它来禁用每个级别的消息。这比查找和编辑（或注释掉）多个 print() 调用要容易得多。

有关 logging 模块的更多详细信息，请查看 https://docs.python.org/3/library/logging.html 上的文档。有关基本教程，请访问 https://docs.python.org/3/howto/logging.html。




## 测试你的知识

- 6. 编写一段代码片段，提示用户输入用户名和密码。如果用户名不正确，则不断询问，直到用户输入正确。如果只有密码不正确，则不断要求输入正确的密码，但不要重复请求用户名。

- 7. for 循环只是 while 循环的简洁版本。编写一个 while 循环，使其表现得像 for 循环一样，并打印单词 "Python" 五次。

- 8. 使用列表推导式创建一个包含 1 到 10 之间所有偶数的列表。

- 9. 使用带有 range() 函数的 for 循环，打印从 10 到 0 的 NASA 风格倒计时。

- 10. 一个秘密消息隐藏在以下每个单词的中心："age"、"moody"、"knock"、"adder"、"project"、"stoop"、"blubber"。使用 for 循环来查找并打印该消息。

- 11. 使用文本编辑器编写一个“猜数字”游戏，该游戏随机选择 1 到 100 之间的一个整数（使用 random.randint()），并告诉玩家他们的答案是太大还是太小，直到他们猜中为止。当玩家获胜时通知他们，并显示用了多少次尝试。

- 12. 使用文本编辑器编写一个“幸运饼干”程序，向用户显示一个包含三个选项的菜单：退出、打开一块幸运饼干、或打开一块不幸饼干。创建一个正面幸运语列表和一个有趣的“不幸”列表，并使用 random 模块的 choice() 函数从每个列表中随机选择。将结果打印到屏幕上。

## 摘要

编程的魔力在于程序在执行过程中做出决策的能力。这些决策由评估结果为 True 或 False 的条件来促成。使用比较运算符和布尔运算符配合 if、elif 和 else 等条件语句，你可以控制代码做什么以及何时执行。

缩进（空白字符）用于将代码分隔为功能相似的段落，称为代码块。缩进级别让 Python 知道代码块何时开始和结束。进而，这有助于你控制程序中的执行流程。

while 循环会导致代码反复执行，直到满足某个条件。另一方面，for 循环运行指定的次数，或者直到耗尽容器数据类型（例如列表）中的项目。这两种循环都可以使用 break 语句手动中断，或使用 continue 语句强制跳回开头。

可以使用推导式将 for 循环简化为一行代码。你可以将这些推导式用于列表、集合和字典。对于简单的表达式，推导式不仅比 for 循环更简洁，而且速度也更快。

由于错误可能影响代码的执行流程，Python 提供了带有 except 子句的 try 语句，以帮助你通过抑制错误、修复错误、创建自定义错误消息或让用户重试来处理错误。为了帮助你查找和调试错误及其他问题，Python 提供了 logging 模块。与 print() 函数相比，logging 是监控大型程序执行流程的一种更复杂且更易于管理的方式。

控制流程的另一种方法是编写函数。我们将在下一章中探讨这些重要的“小程序”。

# 11 函数和模块

![](img/3b0a354c7b79ca72ad906e36596b24ff_316_0.png)

函数是一组可重用的指令，用于执行特定任务。当函数完成其任务时，执行流程会返回到更大代码结构中的适当位置。模块是通常由函数组成的程序，用于执行一项任务或一组相关任务。与可以就地定义函数不同，你必须将模块导入 Python 程序才能使用它们。

函数和模块都允许你通过抽象过程来简化代码。抽象是将某个过程的细节移离主程序到一个看似更简单的对象中的行为。之后，你可以通过在一行代码中调用对象的名称来执行该任务。

最好的函数和模块名称简短且具有描述性。它们让你能够浏览程序的主例程并了解正在发生的事情，就像在阅读摘要一样。一个很好的类比是本书的目录。尽管实际章节中隐藏了大量细节，但标题和子标题能让你很好地了解每一章的内容。在之前的章节中，你导入了 math 和 os 等模块，并使用了 print() 和 input() 等内置函数。它们的代码被抽象到你从未见过的地步。你只需调用一个函数，事情就会发生。然而，有时预构建的解决方案要么不可用，要么不足，你需要自己创建函数。通过编写自己的函数来重用代码单元，你可以创建更易读、组织更好且冗余更少的程序。在本章中，你将编写自定义函数和模块，并熟悉其他旨在让你生活更轻松的内置函数和第三方模块。

### 定义函数

在 Python 中编写函数时，你使用 def 关键字，后跟函数名、括号和冒号来定义它。和往常一样，冒号后面的代码必须缩进，缩进的行代表可执行代码。以下是在 Spyder IDE 的 IPython 控制台中的示例：

```
In [1]: def warning():
    ...:     print("WARNING: Converting units from metric to Imperial!")
```

> 注意 在控制台中，你可以按两次 ENTER 或使用 SHIFT-ENTER 来完成函数。在编辑器中，当你返回到与 def 关键字相同的缩进级别时，函数的代码块就结束了。

你现在已将警告消息封装在 warning() 函数中。要再次使用该消息，只需输入函数名和括号来调用函数即可。这样可以省去你反复输入完整消息的麻烦：

```
In [2]: warning()
WARNING: Converting units from metric to Imperial!
```

在函数名中，括号 ()（有时称为调用运算符）让 Python 知道一个对象可以被调用，这是一种花哨的说法，意思是“执行此命令”。和 Python 中的其他一切一样，函数是对象。它们属于函数数据类型：

```
In [3]: type(warning)
Out[3]: function
```

你可以将函数赋值给变量、在其他函数中使用它们、在其他函数中定义它们、从其他函数返回它们作为值，并将它们存储在数据结构中（例如，作为列表中的一个项目）。

根据 Python 的 PEP 8 风格指南（https://pep8.org/），你应该在顶级函数（定义在缩进级别 0 的函数）周围留出两个空行。在函数内部，你应该（适度地）使用空行来指示逻辑部分。

### 使用形参和实参

你可以将输入提交（或传递）给函数，对输入执行某些操作，然后输出（或返回）结果。为此，你在括号内使用形参和实参，并用逗号将它们分开。

形参是由函数定义的一种特殊变量，在调用函数时接收一个值。它们指的是作为输入提供的数据片段，但本身不是数据。例如，以下代码定义了一个函数，在传入质量和加速度形参时，使用著名的公式 F=MA 计算力值：

```
In [4]: def calc_force(mass, acceleration):
    ...:     return mass * acceleration
```

实参是在调用函数时输入的实际数据值。例如，你可以使用以下实参调用 calc_force() 函数：

```
In [5]: calc_force(15000, 9.78033)
Out[5]: 146704.94999999998
```

图 11-1 标识了 calc_force() 函数定义中的形参以及调用时传递给它的实参。

![](img/3b0a354c7b79ca72ad906e36596b24ff_318_0.png)

图 11-1：函数定义使用形参，函数调用使用实参

像 calc_force() 这样返回值的函数称为有返回值的函数。执行操作但不返回值的函数称为无返回值的函数。前一节中的 warning() 函数是无返回值函数的一个示例。





对于有返回值的函数，return 语句会导致执行退出函数，并在调用函数的指令后面的代码点处恢复执行，该点称为其 *返回地址*。return 关键字后面且在同一行上列出的值会传回调用函数的代码。对于 `calc_force()` 函数，这将是 out[5] 行中的值。

return 关键字总是结束函数，并阻止执行函数中任何后续代码。

**注意** 从技术上讲，所有函数都需要求值为一个返回值。无返回值函数通过自动返回 Python 的空值 `None` 来满足此要求，`None` 属于 `NoneType` 数据类型。

## 位置参数和关键字参数

函数参数可分为两种类型：*位置参数* 和 *关键字参数*。位置参数必须按照函数定义中参数的顺序正确输入。如图 11-1 所示，`calc_force()` 函数使用位置参数，即第一个提交的参数对应质量，第二个对应加速度。

关键字（或 *命名*）参数在提交的值之前包含一个关键字和一个等号。这些用于增加清晰度并使函数的意图清晰。以下是使用关键字调用 `calc_force()` 函数的方法：

```python
In [6]: calc_force(mass=15000, acceleration=9.78)
Out[6]: 146700.0
```

**注意** 根据 Python 风格指南，关键字参数中的等号周围不应使用空格。

关键字参数的另一个优点是，您不需要记住定义参数的顺序。在这里，我们按相反顺序输入参数：

```python
In [7]: calc_force(acceleration=9.78, mass=15000)
Out[7]: 146700.0
```

调用函数时，您可以同时输入位置参数和关键字参数。但是，在使用关键字参数后，您不能在同一函数调用中再回到使用位置参数。因此，这段代码有效：

```python
In [8]: calc_force(15000, acceleration=9.78)
Out[8]: 146700.0
```

但这段代码会失败：

```python
In [9]: calc_force(mass=15000, 9.78)

File "C:\Users\hanna\AppData\Local\Temp\ipykernel_3212/3649549750.py", line 1
calc_force(mass=15000, 9.78)
^
SyntaxError: positional argument follows keyword argument
```

您可以在定义函数时将星号 (*) 作为第一个参数，以强制使用关键字参数：

```python
In [10]: def calc_force(*, mass, acceleration):
...
return(mass * acceleration)
```

现在，如果您尝试使用位置参数，Python 将引发异常并告知您不接受位置参数：

```python
In [11]: calc_force(15000, 9.78)
Traceback (most recent call last):
...
File "C:\Users\hanna\AppData\Local\Temp\ipykernel_3212/2133932729.py", line 1, in <module>
calc_force(15000, 9.78)
TypeError: calc_force() takes 0 positional arguments but 2 were given
```

## 使用默认值

您可以为一个或多个参数指定默认值。如果参数通常使用特定值，这可以让您简化函数调用。它还可以引导用户输入一个可接受的值，以防用户不确定输入什么。

默认参数应放在任何非默认参数 *之后*。以下是一个函数示例，如果用户按下 ENTER 键而未响应提示问题，则该函数使用默认值：

```python
In [12]: def default_input(prompt, default=None):
...
prompt = f'{prompt} [{default}]:'
...
response = input(prompt)
...
if not response and default:
...
return default
...
else:
...
return response
```

此函数将提示和默认值作为参数。调用函数时会指定提示和默认值，程序将在方括号中显示默认值 1。response 变量保存用户的输入。如果用户未输入任何内容且存在默认值，则返回默认值 2。否则，返回用户的响应。

让我们使用此函数获取用户的出生国家。对于目前在美国的用户，我们将默认值设置为 "USA"，这样他们只需按下 ENTER 键，而无需输入国家名称。请注意，当存在多种可能的选择（例如 "America"、"United States"、"United States of America"、"US" 等）时，此默认值如何让您控制响应：

```python
In [13]: birth_country = default_input('Enter your country of birth:', 'USA')
Enter your country of birth: [USA]:
```

```python
In [14]: birth_country
Out[14]: 'USA'
```

用户可以通过输入响应来覆盖默认值：

```python
In [15]: birth_country = default_input('Enter your country of birth:', 'USA')
Enter your country of birth: [USA]: Scotland
```

```python
In [16]: birth_country
Out[16]: 'Scotland'
```

在大多数情况下，您会希望避免在 Python 中将字典、集合或列表等可变对象用作默认参数值。这是因为默认可变对象仅在函数定义时初始化一次，而不是在每次调用函数时初始化。这可能会产生意外的输出。以下是一个示例：

```python
In [17]: def dog_breeds(new, current=['bulldog', 'dachshund']):
    ...:     current.append(new)
    ...:     return current
```

```python
In [18]: my_dogs = dog_breeds('pomeranian')
```

```python
In [19]: my_dogs
Out[19]: ['bulldog', 'dachshund', 'pomeranian']
```

```python
In [20]: your_dogs = dog_breeds('poodle')
```

```python
In [21]: his_dogs = dog_breeds('mutt')
```

```python
In [22]: his_dogs
Out[22]: ['bulldog', 'dachshund', 'pomeranian', 'poodle', 'mutt']
```

这里的天真期望是，每个调用 dog_breeds() 函数的人都会从一条斗牛犬和一条腊肠犬开始，然后将他们的狗品种添加到此列表中。但是，因为 current 列表是在函数在 In [17] 行中定义时创建的一次，因此对函数的每次后续调用都会将项目追加到同一个列表中。

## 返回值

当函数返回一个值时，您可以使用赋值语句将结果存储在变量中。例如，以下代码将运行 calc_force() 函数返回的值存储在名为 force 的变量中：

```python
In [23]: force = calc_force(15000, 9.78033)

In [24]: force
Out[24]: 146704.94999999998
```

您甚至可以返回多个值，用逗号分隔。您需要一个变量来保存每个值，如本示例所示，该函数接受一个数字作为参数，并返回该数字的平方和立方：

```python
In [25]: def square_and_cube(a_number):
    ...:     return a_number**2, a_number**3

In [26]: squared, cubed = square_and_cube(2)

In [27]: squared, cubed
Out[27]: (4, 8)
```

最后，函数可以包含多个 return 语句。每个语句在给定条件下执行，一旦其中一个执行，函数即结束。在控制台中尝试一下：

```python
In [28]: def goldilocks(a_number):
    ...:     num = int(a_number)
    ...:     if num > 42:
    ...:         return "too high"
    ...:     elif num < 42:
    ...:         return "too low"
    ...:     else:
    ...:         return "just right!"

In [29]: goldilocks(43)
Out[29]: 'too high'

In [30]: goldilocks(41)
Out[30]: 'too low'

In [31]: goldilocks(42)
Out[31]: 'just right!'
```

在此示例中，goldilocks() 函数接受一个数字作为参数，将其转换为整数，然后将其与 42 进行比较。三种可能的结果（大于、小于或等于）中的每一种都有自己的 return 语句。

## 命名函数

命名函数的准则与命名变量的准则相同（参见第 206 页的“命名变量”）。只要第一个字符不是数字，您就可以使用字母、下划线和数字。所有字符都应为小写，并且应使用下划线分隔单词。您需要避免保留关键字和内置函数的名称。

因为函数执行一个操作，所以良好的命名策略是包含描述操作的动词和名词。一些示例是 reset_password()、register_image() 和 plot_light_curve()。

有关命名和定义函数的更多信息，请访问 https://docs.python.org/3/tutorial/controlflow.html#defining-functions/ 的文档。

## 内置函数

Python 自带多个内置函数，可让您的编码生活更轻松。您已经使用过其中许多，包括 print()、len()、type()、list()、round() 等。

表 11-1 列出了一些使用频率较高的内置函数。

要查看完整列表以及每个函数的详细描述，请访问 https://docs.python.org/3/library/functions.html。

## 表 11-1: 使用频率较高的内置函数

| 函数 | 描述 |
| :--- | :--- |
| abs() | 返回数字的绝对值。 |
| all() | 如果可迭代对象的所有元素都为真，或可迭代对象为空，则返回 True。 |
| any() | 如果可迭代对象的任何元素为真，则返回 True；如果可迭代对象为空，则返回 False。 |
| chr() | 返回表示输入 Unicode 码点的字符串 [chr(97) 返回 'a']。 |
| dict() | 创建一个新的字典对象。 |
| dir() | 不带参数时，返回当前本地作用域中的名称。如果将对象作为参数传递，则返回该对象的属性和方法列表。 |
| enumerate() | 为可迭代对象的每个项添加一个计数器，并返回一个 enumerate 对象。 |
| filter() | 返回可迭代对象中使函数返回 True 的那些元素的迭代器。 |
| float() | 从数字或字符串构造并返回一个浮点数。 |
| frozenset() | 返回一个 frozenset 对象。 |
| hash() | 如果对象具有哈希值，则返回该对象的哈希值。 |





| 函数 | 描述 |
| :--- | :--- |
| help() | 调用内置帮助系统（仅供交互式使用）。 |
| hex() | 将整数转换为带 "0x" 前缀的小写十六进制字符串。 |
| id() | 返回对象的标识。 |
| input() | 使用提示符获取用户输入，并将其作为字符串返回。 |
| int() | 从数字或字符串构造并返回一个整数。 |
| isinstance() | 如果指定对象是指定类型，则返回 True；否则返回 False。 |
| len() | 返回序列或集合（如字符串、列表或集合）中的项目数。 |
| list() | 创建一个新列表对象。 |
| max() | 返回可迭代对象中最大的项目，或两个或多个参数中最大的一个。 |
| min() | 返回可迭代对象中最小的项目，或两个或多个参数中最小的一个。 |
| next() | 从迭代器中检索下一个项目。 |
| open() | 打开文件并返回相应的文件对象。 |
| ord() | 返回字符的 Unicode 码点（ord('a') 返回 97）。 |
| pow() | 返回指定幂次的数值。 |
| print() | 将指定消息打印到屏幕或其他标准输出设备。 |
| range() | 为给定的起始和停止整数生成不可变数字序列。 |
| repr() | 返回包含对象可打印表示形式的字符串。 |
| reversed() | 返回反向迭代器。 |
| round() | 返回四舍五入到小数点后 n 位精度的数字。 |
| set() | 创建一个新集合对象。 |
| sorted() | 从可迭代对象的项目中返回一个新的排序列表（正序或逆序）。 |
| str() | 返回对象的字符串版本。 |
| sum() | 返回可迭代对象中所有项目的总和。 |
| tuple() | 创建一个新元组对象。 |
| type() | 返回对象的类型。 |
| zip() | 并行迭代多个可迭代对象，生成包含每个对象一个项目的元组。 |

在编写自己的代码之前，最好先检查是否存在用于特定任务的内置函数。

## 测试你的知识

1. 当你调用一个接受输入的函数时，你传递给它：
- a. 形参
- b. 对象
- c. 实参
- d. def 关键字

2. 理想情况下，函数名应同时包含：
- a. 名词和下划线
- b. 动词和下划线
- c. 动词和名词
- d. 数字和下划线

3. 不返回值的函数称为：
- a. 有返回值的函数
- b. 空函数
- c. 警告函数
- d. 模块

4. 编写一个函数，接受用户的姓名，然后返回去掉元音的姓名。你需要创建一个元音字符串，遍历姓名中的字母，并将每个字母与元音字符串的内容进行比较。

5. 编写一个函数，仅使用关键字参数计算动量（质量 * 速度）。

## 函数与执行流

像条件语句和循环一样，函数可以导致代码分支或跳转。在以下示例中，我们定义两个函数，并在第二个函数内部调用第一个函数：

```
In [32]: def success():
    ...:     print("You found the number 3!")
    ...
```

```
In [33]: def find_3():
    ...:     for i in range(6):
    ...:         if i == 3:
    ...:             success()
    ...
```

```
In [34]: find_3()
You found the number 3!
```

当你调用 `find_3()` 函数时，执行流会进入该函数。但该函数不会将值和控制权返回给主程序，而是调用另一个函数，该函数理论上可以再调用代码中更高位置定义的另一个函数。

这两个函数的定义不需要按顺序，可以被其他代码隔开，只要函数调用出现在它们的定义 *之后* 即可。在 Spyder 主菜单上，单击 **控制台 ▶ 重启内核**，然后输入以下代码，该代码现在在 `success()` 之前定义了 `find_3()`，中间夹杂了一些其他代码：

```
In [35]: def find_3():
    ...:     for i in range(6):
    ...:         if i == 3:
    ...:             success()
    ...:

In [36]: print("Here's some other code...")
Here's some other code...

In [37]: print("Here's some more code...")
Here's some more code...

In [38]: def success():
    ...:     print("You found the number 3!")

In [39]: find_3()
You found the number 3!
```

如你所见，定义这两个函数的顺序并不重要；重要的是你在定义它们之后才调用 `find_3()`。

## 使用命名空间和作用域

*命名空间* 是名称的集合。在幕后，Python 使用命名空间将名称映射到内存中的相应对象。这使得 Python 能够跟踪当前正在使用的所有名称，并防止 *冲突*，即两个不同的对象共享相同的名称。

不同的、隔离的命名空间（称为作用域）可以在单个程序中同时存在。当你在控制台或文本编辑器中开始编写程序时，你处于 *全局作用域*，所有对象名称共享同一个命名空间。每次定义函数时，你都会进入函数的 *局部作用域*，函数内使用的所有名称共享一个新的命名空间，该命名空间对全局作用域和其他函数的局部作用域均不可见。因此，你可以在一个函数中使用与另一个函数中相同的对象名称，也可以在全局作用域的主程序中使用（参见图 11-2）。

![](img/3b0a354c7b79ca72ad906e36596b24ff_327_0.png)

图 11-2：此程序有一个全局作用域（灰色）和函数内的两个隔离局部作用域（白色）：

让我们来看看作用域在实践中的表现。在控制台中输入以下内容：

```
In [40]: x = 42

In [41]: print(x)
42

In [42]: def local_scope():
   ...:     x = 5
   ...:     print(x)
   ...: 

In [43]: local_scope()
5

In [44]: print(x)
42
```

在之前的代码片段中，你两次使用了相同的变量名（x）而没有出现问题。这是因为第一个 x 位于全局作用域，而第二个 x 安全地存储在函数的局部作用域中。按原样编写，全局作用域无法访问局部作用域中的 x。因此，当你在第 In [44] 行打印 x 时，你会得到全局作用域中的值，尽管 x 在函数中似乎已被重新赋值为 5。函数终止后，Python 会“遗忘”其所有局部变量，因此不会发生名称冲突。

使用作用域对代码进行隔离也有助于调试。更容易追踪错误值的来源，因为函数只能通过传递给它们的参数和返回的值与程序的其余部分进行交互。

## 使用全局变量

在全局作用域中分配的任何变量都对全局作用域和局部作用域可见。为了表示你正在访问全局变量而没有将其作为参数传递给函数，并使其对函数完全可用，你必须使用 _global 语句_ 将其指定为函数内的 _全局变量_，如下所示：

```
In [45]: x = 42
```

```
In [46]: def local_scope():
    ...:     global x
    ...:     x = 5
    ...:     print(x)
```

```
In [47]: local_scope()
5
```

```
In [48]: print(x)
5
```

通过在 `local_scope()` 函数的定义中添加 `global x` 行，你赋予了函数访问全局作用域中 `x` 变量的权限。现在，当你在函数中更改 `x` 的值时，该更改会反映在全局作用域中，打印 `x` 将返回 5，而不是之前的 42。

> 全局空间中的变量可以在函数内部更改，而无需使用 global 语句，前提是它们是可变对象。

由于可以在函数的局部作用域中使用全局变量，你应该避免为局部变量和全局变量使用相同的名称。同样，你应该避免在局部作用域中为变量使用相同的名称。尽管无法在全局或与另一个函数之间共享局部变量，但这可能会令人困惑。为两个不同的事物使用相同的名称很少是个好主意，即使它们永远不会交互。

通常不鼓励使用全局变量，尤其是在大型复杂程序中。想象一下，你有数百行代码和几十个函数。其中一个函数将全局变量更改为错误的值，无论是由于 bug 还是逻辑错误。要找到并纠正这个问题，你必须搜索整个程序，而不是专注于单个函数或函数调用。

> “不要使用全局变量”规则的一个例外是全局常量。可以在程序顶部的全局作用域附近分配常量值。由于常量不应更改值，因此不应向代码引入复杂性。

## 使用 main() 函数

除了短小简单的程序之外，通常的做法是将程序的主代码封装到名为 `main()` 的函数中。该代码通过执行表达式和语句以及调用函数来运行程序的其余部分。将其从全局作用域中移除，使其更容易查找和管理。




你可以在任何地方定义 main() 函数，但通常它位于程序的开头或结尾。如果你的代码和函数名称非常易读，将 main() 放在程序开头可以作为程序功能的良好摘要。

下面是一个使用 main() 函数计算一些统计信息的程序。在 Spyder 文本编辑器中输入以下内容，并将其保存为 main_function_example.py：

```
from random import uniform

def main():
    data = generate_data()
    print(f"{data = }")
    calc_mean(data)
    calc_max_value(data)
    calc_min_value(data)

def generate_data():
    samples = []
    for _ in range(10):
        sample = round(uniform(0.0, 50.0), 1)
        samples.append(sample)
    return samples

def calc_mean(data):
    print(f"{'Mean = ' : <10}{sum(data) / len(data), 1)}")

def calc_max_value(data):
    print(f"{'Max = ' : <10}{max(data)}")

def calc_min_value(data):
    print(f"{'Min = ' : <10}{min(data)}")

main()
```

在这段代码中，我们首先从 random 模块导入 uniform() 方法，以便生成随机浮点数作为数据（在实际生活中，你会将一些数据加载或输入到程序中）。接下来，我们定义 main() 函数。在这种情况下，这个函数所做的全部事情就是调用其他函数。注意它读起来就像程序功能的摘要。

下一个函数 generate_data() 返回一个包含 10 个随机浮点数的列表，这些数来自均匀分布，并四舍五入到一位小数。要使用 uniform 方法，请传递你想要使用的范围的起始值和结束值，在这里是 0.0 和 50.0。接下来的三个函数将此列表作为输入（参数），并分别返回平均值、最大值和最小值。

到目前为止，你只定义了函数。如果你想让程序执行某些操作，需要在执行前调用 main() 函数。

对于如此简单的代码，你可以放弃使用 main() 函数，并将其内容移至被调用函数定义下方的全局作用域。但是，随着代码变得更长、更复杂，main() 函数将帮助你保持代码整洁有序，并使查找和审查程序功能变得容易。

## 高级函数主题

到目前为止，你已经了解了足够多的函数知识，足以应对你将遇到的大多数（如果不是全部）编码问题。不过，总有更多可以学习的内容。本节将简要介绍递归、函数设计、lambda 函数和生成器。递归是一个特别进阶的主题，如果你觉得它有趣或有用，我建议你自行深入阅读。

## 递归

递归是一种强大的编程技术，其中函数会调用自身。虽然递归可以使用更高效的 for 和 while 循环来实现，但这些循环有时会变得复杂且混乱。

对于难题，递归函数可以提供一种更简单、更易读的代码构建方式。你通常会看到递归用于求解阶乘、在斐波那契数列中查找数字，以及使用额外数据（如定期付款）计算贷款的复利。

下面是一个名为 beer() 的递归函数的简单示例。请注意，if 和 else 语句中包含对 beer() 函数的调用。

```
In [49]: def beer(bottles):
    ...:     if bottles == 0:
    ...:         print("No more bottles of beer on the wall")
    ...:     elif bottles == 1:
    ...:         print(f"{bottles} bottle of beer on the wall")
    ...:     else:
    ...:         print(f"{bottles} bottles of beer on the wall")
    ...:         beer(bottles - 1)
```

```
In [50]: beer(3)
3 bottles of beer on the wall
2 bottles of beer on the wall
1 bottle of beer on the wall
No more bottles of beer on the wall
```

这个函数灵感来自著名的 "99 Bottles of Beer" 歌曲。它接受一个数字——表示啤酒瓶数——作为参数，然后更新剩余瓶数并再次调用自身，直到数字达到零。中间的 elif 子句仅用于在只剩一瓶时纠正语法。

if 语句不包含对 beer() 的递归调用，因为这是函数的基础条件（或基础情况）。基础条件是指在满足条件时会结束函数的条件。

你需要一个基础情况，因为递归（如同 while 循环）可能会无限进行下去。要查看示例，请在控制台中输入以下内容：

```
In [51]: def keep_on_keeping_on():
    ...:     print("Somebody stop me!")
    ...:     keep_on_keeping_on()
```

```
In [52]: keep_on_keeping_on()
```

此示例将引发以下异常：

```
RecursionError: maximum recursion depth exceeded while calling a Python object
```

因为 keep_on_keeping_on() 函数不断调用自身，它创建了无限递归，导致栈溢出。当你尝试向内存块写入超过其容量的数据时，就会发生此错误。包含可达的基础情况本可以防止这种情况发生，但如果没有，则会允许过多的递归调用。

为了防止无限递归，Python 解释器将递归深度（即对函数的递归调用次数）限制为默认值。要查看此值，请在控制台中使用系统模块 (sys)，如下所示：

```
In [53]: import sys
```

```
In [54]: print(sys.getrecursionlimit())
3000
```

虽然你可以通过向 sys.setrecursionlimit() 函数传递一个整数来增加此递归限制，但你需要小心操作，因为最高可能限制取决于平台，且高限制仍可能导致崩溃。更好的选择是重写代码，不使用递归。

> 实际递归限制通常比 sys.getrecursionlimit() 返回的值稍小。在我的机器上，尽管限制设置为 3,000，但在 2,967 次调用后会引发 RecursionError。

## 设计函数

在编写函数时，有一种观点认为函数“应该只做一件事”。虽然保持函数简短简单是一个很好的指导原则，但在许多情况下，更长、更复杂的函数是更好的选择。

更长的函数可以在一个框架下合并相关任务，同时减少代码的总行数。因此，在函数中局部增加一点复杂性可以降低程序的整体全局复杂性。

尽管如此，在编写函数时，牢记“只做一件事”的指导原则仍然是个好主意。下面是一个涉及嵌入式 print() 函数的简单示例：

```
In [55]: def area_of_square(side_length):
    ...:     area = side_length**2
    ...:     print(f"Area is {area}")
    ...:     return area
```

```
In [56]: area_of_square(50)
Area is 2500
Out[56]: 2500
```

如果此函数用作程序中的中间步骤——也就是说，你只是计算面积以将其传递给另一个函数——你真的希望它将答案打印到屏幕上吗？不必要的打印会增加程序的运行时间，并可能用不需要的信息弄乱你的屏幕。

另一方面，假设你想获取用户的姓名，将其转换为小写，然后按字母顺序排列字母，以在字典中查找该姓名的变位词。将这些任务拆分为多个函数以遵循“只做一件事”的指导原则，将是愚蠢的。

在他的书 *Python 进阶指南*（No Starch Press, 2021）中，作者 Al Sweigart 建议函数应尽可能简短，但不能过短。它们不应超过 200 行代码，理想情况下应少于 80 行。

## Lambda 函数

还记得你可以使用推导式将 for 循环缩减为一行代码吗？同样，lambda 函数让你能对函数做类似的事情。

一个 *lambda 函数* 是由单个语句组成的一次性、无名函数。它们有时被称为 *匿名函数*，因为它们是使用 `lambda` 关键字定义的，而不是拥有自己的名称。

语法如下：

```
lambda parameter_1, parameter_2: expression
```

紧跟在 lambda 后面的单词和字符被视为参数。表达式位于冒号之后，返回是自动的，无需使用 return 关键字。下面是一个乘两个数的示例：

```
In [57]: multiply = lambda a, b: a * b
```

```
In [58]: multiply(6, 7)
Out[58]: 42
```



Lambda 函数的一大好处是，你可以即时创建它们，而无需进行变量赋值。只需将函数放在括号中，并在末尾添加参数（同样放在括号中）：

```python
In [59]: (lambda a, b: a * b)(6, 7)
Out[59]: 42
```

Lambda 函数通常与内置的 filter() 函数配合使用，从序列中筛选特定元素。Lambda 函数定义了 filter() 函数随后应用于序列的筛选约束。下面是一个示例，我们从列表中返回所有值小于 10 的数字：

```python
In [60]: numbers = [5, 42, 26, 55, 12, 0, 99]
In [61]: filtered = filter(lambda x: x < 10, numbers)
In [62]: print(list(filtered))
[5, 0]
```

请注意，在打印之前，需要将筛选对象转换为列表或元组等其他数据类型。

在数据分析中，当你需要将函数作为参数传递给数据转换函数时，Lambda 函数非常有用。它们还能让你免去输入完整函数定义的麻烦，同时保持代码的可读性。

## 生成器

生成器是一种用于控制循环迭代行为的特殊例程。它允许你一次生成一个值，而不是一次性生成全部值。与之相对，常规函数必须在返回结果之前将整个序列创建在内存中，无论序列大小如何。

生成器使用惰性求值，这意味着它们仅在调用时才计算某个项的值，而无需先将所有内容加载到内存中。因此，生成器对象的内存占用比其他可迭代对象（如列表）更低。

在处理足够大以占用系统大部分（甚至全部）内存的序列时，生成器非常有用。当你只需要使用一次序列时，它们也是不错的选择。

最常见的生成器是内置的 range() 函数，你之前用过它。使用 range() 时，无论将上限设为十还是一万亿，对系统内存都无影响，因为每个数字在需要时生成，然后即被丢弃。

生成器函数的定义方式与常规函数类似，只是使用 yield 语句代替 return 语句。下面是一个示例，它生成序列中每个数字的立方：

```python
In [63]: def cubes(my_number):
    ...
    for i in range(1, my_number + 1):
        yield i**3

In [64]: ...
```

与结束并退出函数的 return 语句不同，yield 语句会挂起函数的执行，并将一个值返回给调用者。稍后，函数可以从中断处继续执行。当生成器到达末尾时，它就“空”了，不能再次调用。

如果你尝试像调用常规函数一样调用生成器函数并传递参数，可能会对结果感到惊讶：

```python
In [65]: cubes(5)

Out[65]: <generator object cubes at 0x0000017FE06834A0>
```

这里的问题是，该函数返回了一种称为生成器对象的迭代器。这个对象在你请求元素之前不会开始执行其代码，例如，在 for 循环中使用它或调用内置的 next() 函数时。

下面是一个示例，它创建一个生成器对象（cube_gen），然后使用 next() 从中获取下一个值。在幕后，生成器在每次调用 next() 函数后暂停，并在再次调用函数时恢复。这会持续到生成器对象耗尽并引发 StopIteration 异常：

```python
In [66]: cube_gen = cubes(5)

In [67]: next(cube_gen)
Out[67]: 1

In [68]: next(cube_gen)
Out[68]: 8

In [69]: next(cube_gen)
Out[69]: 27

In [70]: next(cube_gen)
Out[70]: 64

In [71]: next(cube_gen)
Out[71]: 125

In [72]: next(cube_gen)
File "C:\Users\hanna\AppData\Local\Temp\ipykernel_23936/2492540236.py", line 1, in <module>
    next(cube_gen)
```

### StopIteration

此时，生成器对象为空，不能再次使用。如果你尝试使用 for 循环遍历它，将得不到任何内容：

```python
In [73]: for i in cube_gen:
    ...:     print(1)
```

```python
In [74]:
```

你必须重新创建生成器才能再次使用它：

```python
In [75]: cube_gen = cubes(5)
```

```python
In [76]: for i in cube_gen:
    ...:     print(1)
1
8
27
64
125
```

如果你的生成器使用简单表达式，可以使用生成器表达式更简洁地定义它。生成器表达式很像列表推导式，但不是使用方括号，而是将包含 for 循环的表达式放在括号中：

```python
In [77]: my_gen = (i for i in range(5))
```

```python
In [78]: my_gen
Out[78]: <generator object <genexpr> at 0x0000001C0DC328B0>
```

由于其高效性，生成器表达式常用于 min、max 和 sum 等函数中，以替代列表推导式：

```python
In [79]: sum(x**2 for x in range(500))
Out[79]: 41541750
```

最后，你可以使用类型转换将生成器转换为列表或元组。在这个示例中，我们将生成器表达式包装在内置的 list() 函数中，以将结果转换为列表：

```python
In [80]: my_list = list(range(5))
```

```python
In [81]: my_list
Out[81]: [0, 1, 2, 3, 4]
```

当你使用非常大的序列来生成一个足够小以存储在列表中的较小序列时，可能会执行此操作。

在这里，我们使用内置的 tuple() 函数将结果转换为元组：

```python
In [82]: my_tuple = tuple(i**2 for i in my_list)

In [83]: my_tuple
Out[83]: (0, 1, 4, 9, 16)
```

同样，当你需要从较大的输入序列中高效生成一个相对较小的元组时，可能会执行此操作。

## 测试你的知识

- 6. 生成器函数始终包含哪个关键字？
  - a. return
  - b. main
  - c. yield
  - d. range
- 7. 重写第 295 页“使用 main() 函数”中的 generate_data() 函数，使其使用列表推导式而非 for 循环。
- 8. 编写一个 Lambda 表达式，打印列表 [3, 10, 16, 25, 88, 75] 中 5 的倍数。
- 9. 判断正误：在代码末尾定义 main() 函数的目的是让它能够访问任何前面的函数。
- 10. 要在不将其赋值给变量的情况下运行 Lambda 函数，必须将其括起来：
  - a. 花括号
  - b. 方括号
  - c. 圆括号
  - d. 根本不需要括起来

## 模块

模块是包含相关函数集合的文件——通常用 Python 编写。模块可以嵌入 Python 程序，用于执行常见和专业任务。例如，Python 的标准库包括 os 模块，它提供与操作系统相关的广泛实用程序。它还包括更专业的 math 模块，该模块提供基本数学函数。

与函数一样，模块允许你隐藏不想看到全部血腥细节的代码。事实上，许多模块以及内置函数甚至都不是用 Python 编写的。例如，标准库的 len() 函数是用 C 语言实现的。以下是其部分源代码：

```c
static PyObject * builtin_len(PyObject *module, PyObject *obj) /*clinic end generated code: output=fa7a2700d314dfb6c input=b55598da9e9c9b5J*/ { Py_ssize_t res; res = PyObject_Size(obj); if (res < 0) { assert(PyErr_Occurred()); return NULL; } return PyLong_FromSsize_t(res); }
```

想象一下，每次想要获取列表或字符串的长度时，都必须在程序中包含这样的代码！

通过封装，模块将复杂代码简化为一行函数调用。这反过来又帮助你编写更清晰、更易读的代码。模块本身还允许你将代码分解为更易于访问和维护的功能组。

模块可以节省你的时间、精力甚至金钱，因为大多数第三方模块都是开源的。最重要的是，模块让你能够利用某个领域专家经过实战检验的成果。例如，OpenCV 计算机视觉模块让你能够识别人脸、跟踪对象、处理图像等，即使你对该主题知之甚少。如果没有可用的第三方版本，你也可以编写自己的模块。

### 导入模块

除了标准库中的一些模块外，你需要在使用前导入模块。按照惯例，应将这些导入语句放在 Python 程序的顶部，并在最后一个导入语句后插入一个空行。因此，你可以将导入视为执行流的“源头”。

在顶部导入模块可以轻松查看正在使用哪些模块。这一点很重要，因为用户通常需要在运行程序前安装模块，他们不想在你的代码中进行“模块寻宝”。

让我们使用 random 模块来了解导入过程，该模块允许你使用伪随机数。导入该模块的最简单方法是使用 import 关键字，后跟模块名：

```python
In [84]: import random
```




现在，要使用 random 模块中的函数，你需要使用点号表示法，输入模块名，后跟一个句号，再后跟函数名。下面是一个示例，展示如何使用 choice() 函数从列表中的项目中随机选择：

```
In [85]: planets = ['Mars', 'Venus', 'Jupiter']
```

```
In [86]: planet = random.choice(planets)
```

```
In [87]: planet
Out[87]: 'Venus'
```

你可以一次导入多个函数，使用逗号分隔的值，如下所示：

```
In [88]: from random import choice, randint, shuffle
```

为了避免每次都要输入 random 并使代码行更短，你可以直接导入 choice，在 import 语句中使用 from 关键字：

```
In [89]: from random import choice
```

```
In [90]: planet = choice(planets)
```

```
In [91]: planet
Out[91]: 'Mars'
```

这样更简洁，但可读性稍差，因为你可能会忘记 choice() 来自哪里（不过你随时可以向上滚动到顶部查看）。

减少输入的另一种方法是为模块名使用别名：

```
In [92]: import random as ran
```

```
In [93]: planet = ran.choice(planets)
```

```
In [94]: planet
Out[94]: 'Jupiter'
```

总的来说，我会避免这样做，除非是别名被广泛使用的模块，例如用于 seaborn 绘图库的 sns 和用于 pandas 数据分析库的 pd 等。

同样，永远不要使用 * 通配符来导入模块中的所有函数，如下所示：

```
In [95]: from random import *
```

这基本上表示，“导入 random 模块中可用的所有函数。”你可能在文献或他人代码中遇到这种写法，但这被视为不良实践。它将模块中的所有函数和类导入到你的命名空间。结果，模块中的名称可能会与你定义的函数名称或你导入的其他库的函数名称发生冲突。虽然冲突很少发生，但保持命名空间尽可能整洁是个好习惯，因此应避免使用 import *。

最后，导入多个模块时，最佳实践是将每个模块导入到单独的一行。这样更易读，并允许你按照 Python 标准库 → 第三方模块 → 用户定义模块的首选顺序对模块进行分组。每组之间应用空行分隔，最后一条 import 语句后也应跟一个空行。

如果你担心多个导入的模块可能会使用相同的函数名，请按模块名导入模块——或者为名称使用简短别名——并使用点号表示法调用它们。这样，模块名将明确关联到函数名，避免混淆和冲突。

注意 Python 库是包的集合，而包是模块的集合。因此，这三者的导入方式相同：使用由 import 关键字和正在导入的库、包或模块的名称组成的 import 语句。

## 检查模块

你可以使用内置的 dir() 函数来查看模块中可用的函数。让我们来看看 random 模块，它用于生成随机数。输出很长，所以我在此处进行了截断：

```
In [96]: import random

In [97]: dir(random)
Out[97]:
['BPF',
 ---
 -snip-
 'betavariate',
 'choice',
 'choices',
 'expovariate',
 'gammavariate',
 'gauss',
 'getrandbits',
 'getstate',
 'lognormvariate',
 'normalvariate',
 'paretovariate',
 'randint',
 'random',
 'randrange',
 'sample',
 'seed',
 'setstate',
 'shuffle',
 'triangular',
 'uniform',
 'vonmisesvariate',
 'weibullvariate']
```

要查看每个函数的源代码，可以使用 inspect 模块的 getsource() 方法。让我们来看看 random 模块的 choice() 函数，它用于从序列中随机选择一个元素。请注意，这些模块是开源的，并且会更新和修订，因此你的输出可能看起来不同：

```
In [98]: import inspect
```

```
In [99]: print(inspect.getsource(random.choice))
def choice(self, seq):
    """Choose a random element from a non-empty sequence."""
    try:
        i = self._randbelow(len(seq))
    except ValueError:
        raise IndexError('Cannot choose from an empty sequence') from None
    return seq[i]
```

你可以看到 choice() 只是一个你之前定义过的函数。模块其实并没有什么神奇之处。

如果你只想查看模块的文档，请使用 getdoc() 方法。

```
In [100]: print(inspect.getdoc(random.choice))
Choose a random element from a non-empty sequence.
```

如前所述，Python 标准库中的内置函数是用 C 编写的，因此无法通过 inspect 访问。要查看它们的源代码，你需要从 https://www.python.org/downloads/source/ 下载。

除了检查模块的功能外，查看源代码还可以帮助你学习如何编写自己的自定义函数，以扩展或修改现有模块的功能。

## 编写自己的模块

Python (.py) 文件可以作为模块。导入后，它会变成一个特殊的模块对象，其函数可以使用点号表示法调用。

假设我们正在做一个项目，需要反复求解一元二次方程并计算球体体积。由于这些方程不属于标准 math 模块的一部分，你需要自己实现它们。与其在每个需要执行这些任务的程序中定义这些函数，不如在名为 mymath 的可重用模块中定义一次，并在需要时导入它。文件名用作模块名。

接下来，我们需要确定保存模块的位置。导入模块时，Python 解释器首先会搜索同名的内置模块。如果未找到内置模块，它会在 sys 模块的内置 sys.path 变量给出的目录列表中搜索文件名。根据文档，此路径从以下位置初始化：

- 包含输入脚本的目录（如果未指定文件，则为当前目录）。
- PYTHONPATH（目录名列表，语法与 shell 变量 PATH 相同）。
- 安装相关的默认值（按惯例包括 site-packages 目录，由 site 模块处理）。

今后，我们将使用第一种选项，将自定义模块存储在项目目录中。这对初学者以及科学家和工程师等非开发人员来说，是最简单、最直接的方法。但是，该模块仅可用于从项目目录运行的脚本。要在其他项目中使用该模块，你需要将文件复制到这些目录，或使用前一列表中的其他选项之一。最简单的方法是将路径添加到 PATH 变量，如下所示：

```
In [101]: import sys
In [102]: sys.path.append(r'C:/path/to/my_module')
```

mymath 模块将包含用于求解一元二次方程和计算球体体积的函数。我将把它保存在我们在第 70 页“在现有目录中创建项目”中创建的 spyder_proj_w_env 项目中。如果你不想使用这个项目，可以随意使用第 4 章中的说明创建自己的项目文件夹。

首先，通过 Spyder 的顶部工具栏，依次单击 Projects ▶ Open Project ▶ spyder_proj_w_env 打开项目。你希望看到 Spyder 的文件资源管理器、文本编辑器和 IPython 控制台，如图 4-4 所示。

现在，在文本编辑器中输入以下代码：

```
import math

def quad(a, b, c):
    x1 = (-b - (b*b - 4 * a * c)**0.5) / (2 * a)
    x2 = (-b + (b*b - 4 * a * c)**0.5) / (2 * a)
    return x1, x2

def sphere_vol(r):
    vol = (4 / 3) * math.pi * r**3
    return round(vol, 2)
```

quad() 函数将一元二次方程的标准 a、b 和 c 系数作为参数。然后它计算并返回两个


方程的解。sphere_vol() 函数接受半径作为参数，并返回该半径球体的体积，结果保留两位小数。

mymath 模块导入了内置的 math 模块。这没问题，但要小心编写和导入相互依赖的多个模块。这会导致循环依赖，变得混乱并可能引发 ImportError。

现在，通过顶部工具栏上的“文件 > 另存为”将程序另存为 code 文件夹中的 mymath.py。或者，你也可以将其保存在项目文件夹级别（图 11-3），并仍然可以从 code 文件夹中的脚本访问它。就我个人而言，我不喜欢用单个文件弄乱项目文件夹，因此决定将其放在 code 中。

![](img/3b0a354c7b79ca72ad906e36596b24ff_342_0.png)

图 11-3：mymath.py 模块可以保存在 code 文件夹或主项目文件夹中。

如果你想知道 Python 解释器当前正在哪个文件夹中工作，请导入操作系统模块（os）并使用其 getcwd() 函数返回当前工作目录。控制台中的示例如下：

```
In [103]: import os

In [104]: os.getcwd()
Out[104]: 'C:\\Users\\hanna\\spyder_proj_w_env\\code'
```

因为当前目录是 code 文件夹，所以你不需要指定路径即可导入或访问此文件夹中的其他文件。

现在，让我们在控制台中测试该模块：

```
In [105]: import mymath

In [106]: mymath.quad(2, 5, -3)
Out[106]: (-3.0, 0.5)
```

```
In [107]: mymath.sphere_vol(100)
Out[107]: 4188790.2
```

如果要将 quad() 函数的结果赋值给变量，请记住二次方程有两个解，因此赋值语句中需要使用两个变量：

```
In [108]: soln1, soln2 = mymath.quad(2, 5, -3)
```

```
In [109]: soln1, soln2
Out[109]: (-3.0, 0.5)
```

就这么简单！现在，code 文件夹中的任何程序都可以导入和使用 mymath 模块，就像使用内置模块一样。

> 如果你尝试导入已导入的模块，则不会发生任何事情。因此，如果你修改了模块并想重新导入它，最好的做法是重新启动内核，然后再次导入该模块。事实上，每当 Python 表现异常时，你都应该考虑重新启动内核。就像你的 IT 支持人员喜欢说的：“你尝试过重启吗？”

## 为模块命名

为模块命名时，最佳实践是使用小写字符，并用下划线分隔单词。名称最好只有一个单词，因为带下划线的名称可能会被误认为是变量名。你还应避免使用点（.）和问号（?）等特殊符号。这些符号可能会因 Python 查找模块的方式而引起问题。例如，像 my_module.py 这样的文件名会向 Python 指示，应在名为 my 的文件夹中查找 module.py 文件。

## 编写可独立运行的模块

你在第 307 页“编写自己的模块”中编写的 mymath.py 程序仅定义了两个函数。它作为模块非常好用，但单独使用不太方便，因为没有对函数的调用。因此，让我们将 mymath.py 转换为可独立运行并可作为模块使用的程序。

在 Spyder 中，在文本编辑器中打开 mymath.py，并使用顶部工具栏上的“文件 > 另存为”制作其副本。将新文件命名为 mymath2.py。

现在，在 1 和 2 处添加代码块以定义和调用 main() 函数：

```
import math
```

```
def main():
    a = 2
    b = 5
```

```
c = -3
r = 100
soln1, soln2 = quad(a, b, c)
vol = sphere_vol(r)
print(f'solution1 = {soln1}')
print(f'solution2 = {soln2}')
print(f'sphere volume = {vol}')
```

```
def quad(a, b, c):
    x1 = (-b - (b**2 - 4 * a * c)**0.5) / (2 * a)
    x2 = (-b + (b**2 - 4 * a * c)**0.5) / (2 * a)
    return x1, x2
```

```
def sphere_vol(r):
    vol = (4 / 3) * math.pi * r**3
    return round(vol, 2)
```

```
if __name__ == '__main__':
    main()
```

在 1 处，你定义了一个 main() 函数来运行程序，分配变量作为模块函数的参数，调用两个函数，并打印结果。

为了让 Python 判断程序是以独立模式运行还是作为导入的模块运行，你需要使用特殊的内置 __name__ 变量 2。如果直接运行程序，__name__ 将设置为 __main__，并调用 main() 函数。如果导入程序，__name__ 将设置为模块的文件名，main() 不会被调用，程序也不会执行，直到你调用其中的某个函数，例如 quad() 或 sphere_vol()。

保存程序，并使用 F5 或运行工具栏上的“播放”图标运行它。你应该在控制台中看到以下输出：

```
In [110]: runfile('C:/Users/hanna/spyder_proj_w_env/code/mymath2.py', wdir='C:/Users/hanna/spyder_proj_w_env/code')
solution1 = -3.0
solution2 = 0.5
sphere volume = 4188790.2
```

该程序的运行情况就好像你只是将 main() 作为最后一行调用了一样。

## 内置模块

Python 自带多个内置模块。涵盖所有这些模块超出了本书的范围，但表 11-2 列出了一些常用模块，并附有每个模块的简要描述。你已经使用过其中几个，包括 math、random、logging 和 inspect。我们将在后续章节中介绍其他一些模块。

### 表 11-2：常用内置 Python 模块

| 模块 | 描述 |
| :--- | :--- |
| os | 操作系统任务，如目录和文件的创建、删除、识别当前目录等。 |
| sys | 系统操作和运行时环境任务，如退出程序、获取路径、命令行使用等。 |
| shutil | 用于高级文件操作的 shell 实用程序，如复制、移动、删除目录树等。 |
| inspect | 用于获取有关活动对象（如模块、类、方法、函数、回溯、帧对象和代码对象）的信息的函数。 |
| logging | 一个灵活的事件日志系统，用于监控程序的执行流程。 |
| math | 基本数学运算和常数。 |
| random | 为各种分布实现伪随机数生成器。 |
| statistics | 用于计算数学统计量（如平均数、几何平均数、中位数、众数、协方差等）的函数。 |
| collections | 提供专用容器数据类型，作为 Python 通用内置容器（如字典、列表、集合和元组）的替代方案。有用的工具包括 namedtuple()、deque、defaultdict 和 Counter。 |
| itertools | 创建用于高效循环的迭代器。包括用于压缩、计算笛卡尔积、生成排列和组合、循环等的快速函数。 |
| datetime | 提供用于获取和操作日期和时间的工具。 |
| re | 用于处理正则表达式的工具，正则表达式指定一组匹配字符串。用于搜索和解析文本数据。 |
| http | 收集用于处理超文本传输协议的多个模块。 |
| json | 用于处理 JSON 格式数据的方法。 |
| threading | 用于创建、控制和管理线程（最小的一组编程指令序列），允许程序的不同部分并发运行以提高速度和简单性。 |
| multiprocessing | 允许在给定机器上高效使用多个处理器。 |

了解内置模块是个好主意，这样你就不会发现自己在重复造轮子，重复已有模块。你可以在 https://docs.python.org/3/tutorial/modules.html 找到官方文档。但不要认为你需要记住模块或其内容。针对特定任务进行简单的在线搜索通常会返回有关模块的信息以及完成任务的实际代码示例。

## 测试你的知识

- 11. 编写一个函数，使用方程 F = (G * mass1 * mass2) / radius² 计算重力，其中 G 是引力常数（6.67 x 10⁻¹¹ N·m²/kg²）。将 G 视为全局常量。
- 12. 导入 math 模块并列出其包含的所有函数。
- 13. 导入模块中所有可用函数的首选方法是使用：
  - a. from module import *
  - b. import module
  - c. import module as *
  - d. from module import func1, func2, func3...
- 14. 导入模块时，Python 首先搜索：
  - a. 当前工作目录中同名的模块
  - b. PYTHONPATH 中同名的模块
  - c. site-packages 目录中同名的模块
  - d. 同名的内置模块
- 15. 编写一个函数，接受全局作用域中的变量作为参数。然后，重写该函数以将同一变量用作全局变量。

## 总结

函数是可调用的代码集合，可让你将程序组织成模块化、逻辑化的组。如果发现自己在重复代码，应该停下来编写一个函数。

递归意味着“回溯”，递归函数会反复调用自身。递归函数用于解决可以分解为同类型较小问题的复杂问题，使用循环实现会比较困难。

Lambda 函数是由单个语句组成的一次性、无名函数。对于简单任务，它们省去了定义完整命名函数的麻烦。

生成器是返回一个只能迭代一次的对象的函数。生成器不会一次性计算所有值，而是等待被请求，然后一次产生一个值。因此，生成器的内存占用较低，适用于只需使用一次的大型数据集。




模块是包含一组相关函数的 Python 文件。
模块必须导入到其他 Python 文件中才能使用。模块让你
能够利用他人的专业知识和努力，同时保持你的代码
整洁清晰。你也可以为自己的项目编写自定义模块。

# 12 文件和文件夹

![](img/3b0a354c7b79ca72ad906e36596b24ff_348_0.png)

文件让你以持久且可共享的方式存储数据。没有它们，几乎不可能完成任何实际工作。Python 自带许多用于处理文件、文件夹和目录路径的模块和方法。这些模块和方法让你读写文本文件；在退出程序后保留复杂数据；创建、移动和删除文件夹；以及执行其他系统级任务。

在本章中，我们将使用内置的操作系统（os）、路径库（pathlib）和 shell 实用程序（shutil）模块来处理文件、文件夹和目录路径。然后，我们将使用内置函数打开、读取、写入和关闭文本文件，并使用内置的 pickle、shelf 和 json 模块来保存和存储更复杂的数据类型，例如 Python 列表和字典。最后，我们将探讨打开文件时处理异常的方法。

### 创建新的 Spyder 项目

让我们创建一个新的 Spyder 项目，用于本章。如果你需要复习 Spyder 项目，请参见第 68 页的“使用项目文件和文件夹”。

首先，启动 Spyder（可以从“开始”菜单或 Anaconda Navigator 启动），然后在顶部工具栏中单击“项目 ▶ 新建项目”。在打开的“创建新项目”对话框中（图 12-1），确保“位置”框包含你的主目录，将“项目名称”设置为 file_play，然后单击“创建”按钮。

![](img/3b0a354c7b79ca72ad906e36596b24ff_349_0.png)

图 12-1：Spyder 的“创建新项目”对话框

你现在应该在 Spyder 的“文件资源管理器”窗格中看到这个新文件夹。

### 使用目录路径

在处理文件和文件夹（也称为目录）之前，你需要知道如何找到它们以及将它们保存在哪里。为此，你需要一个地址，也称为目录路径。

目录路径是一串用于在目录结构中唯一标识位置的字符。在 Windows 中，路径以由字母（例如 C:）指定的根目录开头；在基于 Unix 的系统中，则以正斜杠（/）开头。Windows 中的其他驱动器被分配了不同于 C: 的字母；在 macOS 中，它们位于 /volume 下；在 Unix 中，位于 /mnt 下（“mount”的缩写）。

路径名在不同操作系统中显示方式不同。Windows 使用反斜杠（\）分隔文件夹，而 macOS 和 Unix 系统使用正斜杠（/）。在 Unix 中，文件夹和文件名也区分大小写。

如果你试图编写可在任何系统上运行的代码，操作系统之间的这些差异可能会带来问题。如果你在 Windows 中编写程序并输入带有反斜杠的路径名，其他平台将无法识别这些路径。幸运的是，Python 提供了 os 和 pathlib 等标准库模块来帮助你处理此问题。

### 操作系统模块

操作系统（os）模块被描述为“系统相关杂物的抽屉”。表 12-1 总结了该模块中一些最常用的方法。有关方法的完整列表及其使用详情，请访问 https://docs.python.org/3/library/os.html 的文档。

### 表 12-1：有用的 os 模块方法

| Method | Description |
| :--- | :--- |
| os.getcwd() | 返回当前工作目录（cwd）的位置 |
| os.chdir() | 将 cwd 更改为指定路径 |
| os.getsize() | 返回文件的大小（以字节为单位） |
| os.listdir() | 返回指定目录内的文件和文件夹列表（默认为 cwd） |
| os.mkdir() | 根据指定路径创建新目录 |
| os.makedirs() | 根据指定路径创建多个嵌套目录 |
| os.rename() | 重命名指定文件或目录 |
| os.rmdir() | 删除空目录 |
| os.walk() | 生成目录树中的文件名 |
| os.path.join() | 连接路径组件并返回包含连接路径的字符串 |
| os.path.split() | 将路径名拆分为头部和尾部（尾部=最后一个路径组件） |
| os.path.abspath() | 返回指定路径的规范绝对版本 |
| os.path.normpath() | 纠正当前系统使用的路径分隔符 |
| os.path.isdir() | 检查指定路径是否对应现有目录 |
| os.path.isfile() | 检查指定路径是否对应现有文件 |
| os.path.isabs() | 检查指定路径是否为绝对路径 |
| os.path.exists() | 检查指定路径是否存在 |

这些 os 方法中的几个有助于发现你之前不知道的路径名。例如，要确定你当前工作的目录的名称（称为当前工作目录，或 cwd），请导入 os 模块并在控制台中输入以下内容：

```
In [1]: import os

In [2]: os.getcwd()
Out[2]: 'C:\\Users\\hanna\\file_play'
```

在此示例中，你使用了 os.getcwd() 方法来获取当前工作目录的路径（你的路径会不同）。这是一个 Windows 示例，因此反斜杠分隔目录名，而且因为这是一个字符串，反斜杠必须用反斜杠转义（有关转义序列的复习，请参见第 190 页的“转义序列”）。os.getcwd() 方法会为你插入这些反斜杠，但如果你尝试将此路径与其他操作系统一起使用，它们会引起问题。

当进程启动时，当前工作目录会分配给一个 _进程_（程序的运行实例）。对于 Python 程序，当前工作目录始终是包含运行程序的文件夹。

你可以使用 os.chdir() 从当前工作目录移动到另一个目录，如下所示：

```
In [3]: os.chdir('C:\\Users\\hanna')

In [4]: os.getcwd()
Out[4]: 'C:\\Users\\hanna'
```

如你所见，这个新目录成为当前工作目录。

如果你在 Windows 中工作且不想输入双反斜杠，可以在路径名参数字符串前加上 r 将其转换为原始字符串：

```
In [5]: os.chdir(r'C:\Users\hanna')

In [6]: os.getcwd()
Out[6]: 'C:\\Users\\hanna'
```

为了使你的程序与所有操作系统兼容，请使用 os.path.join() 方法，并将其作为单独的字符串传递文件夹名和文件名，不带分隔符字符。os.path 方法知道你正在使用的系统，并返回适当的分隔符。这允许对文件和文件夹名进行与平台无关的操作。这是一个示例：

```
In [13]: path = '/Users/'

In [14]: path2 = os.path.join(path, 'hanna', 'file_play')

In [15]: path2
Out[15]: '/Users/hanna\\file_play'

In [16]: os.chdir(path2)

In [17]: os.getcwd()
Out[17]: 'C:\\Users\\hanna\\file_play'
```

在此代码片段中，你将路径名作为字符串分配给了 path 变量。请注意，你可以在 Windows 中安全地使用正斜杠。接下来，你使用 os.path.join() 方法创建了一个新的路径变量（path2）。尽管 Out[15] 行的输出看起来很乱，但 os.path.join() 方法知道你正在使用哪个操作系统，并根据需要更正分隔符（In[16] - Out[17] 行）。

你还可以使用 os.path.normpath() 获取带有错误分隔符的现有路径，并将其规范化为你正在使用的系统。以下示例将 Unix 正斜杠更改为 Windows 反斜杠：

```
In [18]: path = 'C:/Users/hanna'

In [19]: os.path.normpath(path)
Out[19]: 'C:\\Users\\hanna'
```

### 绝对路径与相对路径

从驱动器到当前文件或文件夹的完整目录路径称为绝对路径。你可以使用称为相对路径的快捷方式，使处理目录更加容易。

相对路径是从当前工作目录的角度解释的：绝对路径以正斜杠或驱动器标签开头，而相对路径则不是。在以下代码片段中，你可以在不输入绝对路径的情况下更改目录，因为 Python 知道当前工作目录中的文件夹：

```
In [20]: import os

In [21]: os.getcwd()
Out[21]: 'C:\\Users\\hanna'

In [22]: os.chdir('file_play')

In [23]: os.getcwd()
Out[23]: 'C:\\Users\\hanna\\file_play'
```

在幕后，相对路径与通往当前工作目录的路径连接，以形成 Out[23] 行中显示的完整绝对路径。

在 Windows、macOS 和 Linux 中，你可以使用点（.）和双点（..）来识别文件夹并节省一些输入。例如，在 Windows 中，. 指当前工作目录，.. 指包含当前工作目录的父目录。你还可以使用点来获取当前工作目录的绝对路径：

```
In [24]: os.path.abspath('.')
Out[24]: 'C:\\Users\\hanna\\file_play'
```

如果你需要访问的文件、文件夹或用户定义的模块与你的代码存储在同一文件夹中，你可以在代码中直接引用该项的名称，而无需路径或“点”快捷方式。以下是



这是一个在 file_play 文件夹中创建多个嵌套文件夹的示例。由于 file_play 是当前工作目录，且这些文件夹将位于其内，因此无需包含文件路径：

```
In [25]: os.makedirs(r'test1/test2/test3')
```

在此示例中，os.makedirs() 方法使用原始字符串创建了三个嵌套文件夹（test1、test2 和 test3）。你现在应该能在 Spyder 项目的文件资源管理器窗格中看到三个文件夹（图 12-2）。

![](img/3b0a354c7b79ca72ad906e36596b24ff_353_0.png)

图 12-2：Spyder 项目中的三个新文件夹

## pathlib 模块

os 模块使用广泛，你应该熟悉其方法和语法。但它将路径视为字符串，这可能很麻烦，并且要求你使用标准库中各处的功能（仅收集和在目录之间移动文件就需要三个模块）。

另一种选择是使用更小巧、更专注的 pathlib 模块。该模块将路径视为对象而非字符串，并在一个地方汇集所需的路径功能。它还与操作系统无关，因此非常适合编写跨平台程序。

该模块的 Path 和 PurePath 类不仅可帮助你处理目录路径，还复制了 os 模块中用于以下任务的有用方法：

- 获取当前工作目录：Path.cwd()
- 创建目录：Path.mkdir()
- 重命名目录：Path.rename()
- 删除目录：Path.rmdir()

> 注意 pathlib 中的 Path 类分为纯路径和具体路径。PurePath 对象表现得像字符串，并提供路径处理操作，例如编辑路径、连接路径、查找父路径等等，但它们不访问文件系统。具体路径继承自 PurePath，既提供纯路径操作，也提供用于对路径对象执行系统调用的新方法。具体路径让你能够访问文件系统以搜索目录、删除目录、写入文件等等。

表 12-2 汇总了 pathlib 模块中一些更有用的方法。要查看完整列表，请访问 https://docs.python.org/3/library/pathlib.html 的文档。该文档还包含各种 os 方法与其对应的 Path 和 PurePath 等价项的完整映射。

### 表 12-2：用于处理路径的有用 Path 和 PurePath 方法

| 方法 | 描述 |
|---|---|
| Path.cwd() | 返回 cwd 的路径对象 |
| Path.exists() | 返回布尔值，指示路径是否指向现有文件或文件夹 |
| Path.home() | 表示用户主目录的路径对象 |
| PurePath.is_absolute() | 返回布尔值，指示路径是否为绝对路径 |
| Path.is_dir() | 如果给定路径指向目录（或符号链接），则返回 True |
| Path.iterdir() | 生成给定目录的内容 |
| PurePath.joinpath() | 将给定路径与其他各参数依次组合 |
| Path.mkdir() | 在给定路径处创建新目录 |
| Path.readlink() | 返回给定符号链接的路径 |
| Path.resolve() | 使路径绝对化，解析任何符号链接；返回新路径 |
| Path.rmdir() | 删除空目录 |
| Path.unlink() | 删除文件或符号链接 |

以下是使用 Path 创建路径变量的方法。首先从模块导入类，如下所示：

```
In [26]: from pathlib import Path
```

```
In [27]: a_path = Path('folder1', 'folder2', 'file1.txt')
```

```
In [28]: a_path
Out[28]: WindowsPath('folder1/folder2/file1.txt')
```

请注意，Path 返回了一个 WindowsPath 对象。如果你使用的是 macOS 或 Linux，应该会看到一个 PosixPath 对象。另请注意，尽管 WindowsPath 对象显示正斜杠，但在幕后它使用正确的 Windows 反斜杠：

```
In [29]: print(a_path)
folder1\\folder2\\file1.txt
```

Path 包含可使代码更易读、更便于编写的方法。假设你想将路径追加到主目录，无需输入完整路径，只需使用 home() 方法获取路径即可：

```
In [30]: home = Path.home()
```

```
In [31]: another_path = Path('home', 'folder1', 'folder2', 'file1.txt')
```

```
In [32]: print(another_path)
C:\Users\hanna\folder1\folder2\file1.txt
```

或者，你可以在一行中完成所有操作，并使用正斜杠而非逗号来分隔路径组件：

```
In [33]: another_path = Path.home() / 'folder1' / 'folder2' / 'file1.txt'
```

```
In [34]: another_path
Out[34]: WindowsPath('C:/Users/hanna/folder1/folder2/file1.txt')
```

如果你使用的是 Windows，请不要担心那些正斜杠。如前所述，路径对象能感知正在使用的平台，并将返回该系统的正确格式。

每个 Path 对象都包含用于处理文件和文件夹的实用属性。这些属性可让你获取诸如路径的主干或文件名或扩展名（后缀）等信息。例如，parent 属性返回给定文件路径的最近祖先。在以下示例中，我们获取 another_path 变量中文本文件的前导路径：

```
In [35]: print(another_path.parent)
C:\Users\hanna\folder1\folder2
```

你可以多次访问此属性，以沿给定文件的祖先树向上遍历，如下所示：

```
In [36]: print(another_path.parent.parent.parent)
C:\Users\hanna
```

如前所述，pathlib 可让你访问移动、重命名和删除文件及文件夹等基本文件系统操作。这些方法在执行前不会发出警告或等待确认，因此使用时务必非常小心。否则，你可能会轻易删除或覆盖想要保留的数据。

## Shell 实用程序模块

内置的 shell 实用程序模块 (shutil) 提供用于处理文件和文件夹的高级函数，例如复制、移动和删除。表 12-3 汇总了几种最常用的方法。要查看所有可用方法及其详细使用说明，请访问 https://docs.python.org/3/library/shutil.html 的文档。

### 表 12-3：有用的 shutil 模块方法

| 方法 | 描述 |
| :--- | :--- |
| copy() | 复制文件（如果包含路径，将复制到新目录） |
| copy2() | 与 copy() 相同，但保留源文件的所有元数据 |
| copytree() | 递归复制根源于源目录的整个目录树到新目标目录，并返回目标目录路径 |
| disk_usage() | 以命名元组形式返回文件系统的磁盘使用统计信息，属性为 total、used 和 free，单位为字节 |
| move() | 将文件或目录移动到另一位置并返回目标 |
| rmtree() | 删除整个目录树（非常危险） |
| make_archive() | 创建归档文件（zip 或 tar）并返回其名称 |

以下示例中，我使用点表示绝对路径，获取系统上的当前磁盘用量：

```
In [37]: import shutil

In [38]: gb = 10**9

In [39]: total, used, free = shutil.disk_usage('.')

In [40]: print(f"Total memory (GB): {total / gb:.2f}")
Total memory (GB): 238.06

In [41]: print(f"Used memory (GB): {used / gb:.2f}")
Used memory (GB): 146.85

In [42]: print(f"Free memory (GB): {free / gb:.2f}")
Free memory (GB): 91.22
```

在下一个示例中，我们将 test2 文件夹移动到 file_play 文件夹下的新位置。为此，我们将当前路径（当前工作目录由点表示），接着是目标路径，传递给 move() 方法（请注意，路径已配置为 Windows 格式）：

```
In [43]: shutil.move('.\\test1\\test2', '.\\')
Out[43]: '.\\test2'
```

你应该能在 Spyder 的文件资源管理器中看到此更新（比较图 12-2 和图 12-3）。子文件夹会随父文件夹一起移动，因此 test3 文件夹仍位于 test2 下方。





![](img/3b0a354c7b79ca72ad906e36596b24ff_357_0.png)

图 12.3：test2 文件夹已移至 file_play 文件夹下方

**NOTE** 使用 shutil 方法时务必小心；未提供任何警告，并可能导致意外行为。rmtree() 方法尤其危险，因为它会永久删除文件夹及其内容。你可能会清除大部分系统，丢失与 Python 项目无关的重要文档，并导致计算机故障！

现在你已经掌握了使用 Python 操作文件和文件夹的方法，是时候开始编写和读取文件了。我们将从简单的文本文件开始，然后再转向更复杂的数据结构。

## 测试你的知识

- 1. '.' 文件夹表示：
  - a. 当前工作目录
  - b. 当前工作目录的父目录
  - c. 绝对路径
  - d. 当前工作目录的子目录

- 2. 你应该特别小心使用哪个方法？
  - a. shutil.move()
  - b. shutil.copytree()
  - c. Path.resolve()
  - d. shutil.rmtree()

- 3. 判断正误：相对目录路径是相对于根目录的。

- 4. 你可以使用 os.path.join() 方法来：
  - a. 将目录路径作为对象而非字符串返回
  - b. 将目录路径作为列表而非字符串返回
  - c. 返回适用于你操作系统的正确路径分隔符
  - d. 纠正你操作系统中现有的路径分隔符

- 5. pathlib 模块将路径视为 ________。

## 使用文本文件

纯文本文件由使用某些标准（例如 ASCII）编码的人类可读字符组成，除空格、制表符和换行符外，不包含任何格式信息。纯文本文件的示例包括文本文件 (.txt)、Python 文件 (.py) 和逗号分隔值文件 (.csv)。纯文本文件是跨平台的。你可以使用 Windows 记事本和 macOS 的 TextEdit 应用打开和读取它们。

Python 的标准库包含用于读取和写入文本文件的内置函数。pathlib 模块也包含用于处理文本文件的方法。在接下来的章节中，我们将首先使用内置函数，然后再了解 pathlib 的替代方案。

### 读取文本文件

使用 Python，你可以通过多种方式从文本文件中读取字符串。例如，你可以读取单个字符、完整行、整个文件等等。为了演示，请打开系统的文本编辑器并输入以下内容。确保在前两行后按下 ENTER：

```
This is the first line.
This is the second line.
This is the third line.
```

将文件另存为 file_play 文件夹中的 lines.txt。

> **NOTE** 你可以双击 Spyder 文件资源管理器中的文本文件来编辑和查看其内容。你也可以使用顶部工具栏上的 File ▶ New file 生成文本文件。使用 Save as 命令选择 .txt 扩展名。

现在，在控制台中输入以下内容以打开、读取并关闭文件：

```
In [44]: f = open('lines.txt', 'r')

In [45]: f
Out[45]: <_io.TextIOWrapper name='lines.txt' mode='r' encoding='cp1252'>
```

在第一行中，我们使用内置 open() 函数打开文件并将其内容分配给 f 变量（“file”的缩写）。open() 函数接受两个参数。第一个是文本文件的名称。由于此文件位于当前工作目录中，你不需要包含路径。对于不在当前工作目录中的文件，你需要传递绝对路径或相对路径。

第二个参数是访问模式，它设置打开的文件中可能的操作类型，例如读取、写入、追加等等。'r' 告诉 Python 你希望以只读方式打开文件。这可以保护文件免受修改。虽然只读是默认模式，但明确包含 'r' 参数可以使你的意图清晰明了。表 12-4 包含 Python 中一些常见的文件访问模式。

| 模式 | 说明 |
| --- | --- |
| 'r' | 从文本文件读取。如果文件不存在，则引发异常。 |
| 'w' | 写入文本文件。创建新文件，否则覆盖现有文件。 |
| 'x' | 写入文本文件，但如果文件已存在则返回错误。 |
| 'a' | 追加到文本文件。如果文件不存在则创建新文件。 |
| 'r+' | 允许读写模式。 |
| 'b' | 添加到用于二进制文件的模式（例如 'rb'）。 |

open() 函数返回了类型为 _io.TextIOWrapper 的文件对象。这是一种类似列表或元组的对象。现在，让我们看看用于读取文件的一些文件对象方法（表 12-5）。这些方法通过点号在文件对象上调用。

| 方法 | 说明 |
| --- | --- |
| close() | 关闭文件。 |
| closed | 属性，如果文件已关闭则返回 True。 |
| read() | 从文件中读取指定数量的字符并返回字符串。 |
| readline() | 从文件中读取指定数量的字符并返回字符串。默认情况下，返回从当前位置到行尾的所有字符。 |
| readlines() | 读取文件中的所有行，并将其作为列表中的项返回。 |
| seek() | 将文件指针的位置更改为文件中的特定位置。 |
| tell() | 返回文件中文件读/写指针的当前位置。 |
| write() | 将指定字符串写入文件。 |
| writelines() | 将指定列表中的字符串写入文件。 |

其中最重要的方法是 close()。在终止进程之前关闭文件是一种良好的做法。如果不关闭文件，你可能会耗尽文件描述符（计算机操作系统中唯一标识打开文件的数字），在 Windows 中锁定文件以防止进一步访问，损坏文件，或者在向文件写入时丢失数据。
要关闭文件，请使用点号调用 close()：

```
In [46]: f.close()
```

只有在文件打开时才能操作文件对象。文件对象关闭后，将无法再对其进行操作。
现在，让我们看看获取文件内容的方法。在以下控制台片段中，再次打开文件并使用 read() 方法读取第一个字符。该方法返回字符串数据类型（记住，在控制台中，你可以使用上下箭头键检索之前的命令）：

```
In [47]: f = open('lines.txt', 'r')
In [48]: f.read(1)
Out[48]: 'T'
```

```
In [49]: f.read(10)
Out[49]: 'his is the'
```

将值 1 传递给 read() 方法返回了文件中的第一个字符。但是将 10 传递给它并未返回文件中的前 10 个字符。这是因为 read() 会记住上次停止的位置。要查找文件中的当前位置，请使用 tell() 方法：

```
In [50]: f.tell()
Out[50]: 11
```

要手动更改文件中指针的位置，请向 seek() 方法传递一个数字，如下所示：

```
In [51]: f.seek(12)
Out[51]: 12
```

```
In [52]: f.read(1)
Out[52]: 'f'
```

```
In [53]: f.close()
```

要从头开始，你必须关闭并重新打开文件，或使用 seek() 返回开头。

如果不指定要读取的字符数量，Python 将返回整个文件。对于小文件这不是问题，但对于非常大的文件可能会成为问题。为了演示读取整个文件，请重新打开文件并不带任何参数调用 read() 方法：

```
In [54]: f = open('lines.txt', 'r')
```

```
In [55]: f.read()
Out[55]: 'This is the first line.\nThis is the second line.\nThis is the third line.'
```

```
In [56]: f.close()
```

请注意，文件对象包含换行转义序列 (\n)。这使其知道如何正确打印行：

```
In [57]: f = open('lines.txt', 'r')
```

```
In [58]: print(f.read())
```

```
This is the first line.
This is the second line.
This is the third line.
In [59]: f.close()
```

你可以使用 readline() 方法一次读取一行，如下所示：

```
In [60]: f = open('lines.txt', 'r')
In [61]: print(f.readline())
This is the first line.
In [62]: print(f.readline())
This is the second line.
In [63]: print(f.readline())
This is the third line.
In [64]: f.close()
```

在这种情况下，"行"由换行转义序列 (\n) 的存在来定义。与 read() 函数一样，readline() 会记住上次停止的位置，因此要从头开始，你必须关闭并重新打开文件。使用 readline() 时要小心。不要假设你传递给它的值表示一行；它实际上表示一个字符，就像 read() 方法一样。事实上，你可以复制 In [48]-[49] 中的结果：

```
In [65]: f = open('lines.txt', 'r')
In [66]: f.readline(1)
Out[66]: 'T'
In [67]: f.readline(10)
Out[67]: 'his is the'
In [68]: f.close()
```

要一次性读取整个文件，可以使用 readlines() 方法。与之前返回字符串的方法不同，此方法将文件读入列表。文件中的每一行都成为列表中的单独项。以下是示例：

```
In [69]: f = open('lines.txt', 'r')
In [70]: lines = f.readlines()
In [71]: lines
Out[71]: lines
['This is the first line.\n',





```
'This is the second line.\n',
'This is the third line.']
```

```
In [72]: f.close()
```

由于输出是一个列表，你可以获取其长度、遍历它，等等，就像处理任何列表一样。

```
In [73]: len(lines)
Out[73]: 3
```

```
In [74]: for line in lines:
    ...:     print(line)
This is the first line.
This is the second line.
This is the third line.
```

在前面的方法中，行尾（EOL）标记被保留。这些是字符编码规范（如 ASCII）使用的控制字符，用于表示文本行的结束。如果你不想要这些，可以使用列表推导式将其去除：

```
In [75]: lines = [line.rstrip() for line in open('lines.txt', 'r')]
```

```
In [76]: lines
Out[76]:
['This is the first line.',
'This is the second line.',
'This is the third line.']
```

将前面的输出与 Out[71] 行中的输出进行比较。换行符（\n）已消失。rstrip() 字符串方法从字符串的右侧删除指定的尾随字符。如果未指定字符，它会删除行末的任何换行符或空白字符。

## 使用 with 语句关闭文件

由于关闭文件非常重要（而且容易被忽略），Python 提供了 with 语句，它会在嵌套代码块之后自动关闭文件。在本示例中，我们使用 with 语句和 open() 函数加载文本文件，然后使用 read() 方法获取文件的完整内容并将其赋值给 lines 变量：

```
In [77]: with open('lines.txt') as f:
    ...:     lines = f.read()
    ...:     print(lines)
This is the first line.
This is the second line.
This is the third line.
```

尽可能在打开文件时使用 with 语句，以确保文件被正确关闭。要检查文件是否已关闭，可以使用其 closed 属性，该属性返回 True 或 False：

```
In [78]: f = open('lines.txt', 'r')

In [79]: f.closed
Out[79]: False

In [80]: f.close()

In [81]: f.closed
Out[81]: True
```

## 写入文本文件

你可以使用文件对象的 write() 和 writelines() 方法将字符串写入文本文件（表 12-5）。让我们使用本人创作的一首俳句来试试。

要写入文件，你首先必须使用写入（'w'）文件访问模式打开它（参见表 12-4）。在控制台中输入以下内容：

```
In [83]: f = open('haiku.txt', 'w')
```

在写入模式下对文件调用 open() 要么创建一个指定名称的新文件（如果不存在），要么完全覆盖同名的现有文件，擦除其内容。在此例中，我们只需输入文件名，因为我们正在向当前工作目录写入。要写入其他位置，需要使用 chdir() 方法更改目录，或在文件名中包含目录路径。

现在我们有了文件对象，可以将字符串写入其中，在需要回车的地方使用换行符：

```
In [84]: f.write('Faraway cloudbanks\n')
Out[84]: 19

In [85]: f.write('That I let myself pretend\n')
Out[85]: 26

In [86]: f.write('Are distant mountains')
Out[86]: 21

In [87]: f.close()
```

输出表示每个字符串中的字符数（包括换行符）。在末尾关闭文件可释放系统资源，并防止你意外向文件写入更多数据。

让我们使用 read() 方法检查是否成功：

```
In [88]: with open('haiku.txt', 'r') as f:
...:     print(f.read())
```

请记住，使用 with 语句打开文件时，它会自动关闭。

逐行输入很麻烦。writelines() 方法允许你将字符串列表写入文件，类似于 readlines() 方法提供将文本文件读入列表的功能。下面的示例将一个新俳句创建为列表，覆盖现有的 haiku.txt 文件，将列表写入文件，然后读取该文件：

```
In [89]: poem = ['In city fields\n',
   ...:     'Contemplating cherry trees\n',
   ...:     'Strangers are like friends\n']
```

```
In [90]: with open('haiku.txt', 'w') as f:
   ...:     f.writelines(poem)
```

```
In [91]: with open('haiku.txt', 'r') as f:
   ...:     print(f.read())
In city fields
Contemplating cherry trees
Strangers are like friends
```

哎呀，我们忘记将俳句归功于大师一茂了。没问题。使用追加（'a'）文件访问模式，你可以向现有文本文件添加字符串，而不会覆盖原始内容：

```
In [92]: with open('haiku.txt', 'a') as f:
   ...:     f.write('\n--Issa')
```

```
In [93]: with open('haiku.txt', 'r') as f:
   ...:     print(f.read())
In city fields
Contemplating cherry trees
Strangers are like friends
--Issa
```

你还可以使用 writelines() 即时生成新文件内容，如下所示：

```
In [94]: with open('a_random_thought.txt', 'w') as f:
   ...:     f.writelines(line for line in poem if line.startswith('C'))
```

```
In [95]: with open('a_random_thought.txt', 'r') as f:
   ...:     print(f.read())
Contemplating cherry trees
```

在本示例中，我们过滤了 poem 列表，以便仅将以 C 开头的行写入新文件。

## 使用 pathlib 读取和写入文本文件

pathlib 模块的 Path 类也提供用于处理文件和文件夹的方法（表 12-6）。这些方法包含 open() 等内置函数，可以使简单的读写练习更加方便（假设你喜欢使用路径对象）。

### 表 12-6：用于处理文件和文件夹的一些有用 Path 方法

| Method | Description |
| :--- | :--- |
| Path.glob() | 为给定模式（如 *.py）生成所有匹配的文件 |
| Path.is_file() | 如果给定路径指向常规文件（或符号链接），则返回 True |
| Path.open() | 基于名称或路径 + 名称打开文件 |
| Path.read_bytes() | 将给定文件的内容作为 bytes 对象返回 |
| Path.read_text() | 将给定文件的内容作为字符串返回并关闭文件 |
| Path.rename() | 重命名文件或目录并返回新路径 |
| Path.replace() | 无条件重命名文件或目录并返回新路径 |
| Path.touch() | 在给定路径创建文件 |
| Path.write_text() | 以文本模式打开指定文件，写入内容，然后关闭文件 |

Path.read_text() 方法在幕后调用 open()，并将文件内容作为字符串返回。它还会自动关闭文件，类似于 with 语句。下面是控制台中的示例，使用前面章节中的 lines.txt 文件：

```
In [96]: from pathlib import Path

In [97]: p = Path('lines.txt')

In [98]: p.read_text()
Out[98]: 'This is the first line.\nThis is the second line.\nThis is the third line.'
```

请注意，你首先必须创建一个路径对象（p）。对于不熟悉 pathlib 的用户来说，与前一节中回顾的更传统的文件打开技术相比，这可能会令人困惑。

现在，让我们在 test1 文件夹中创建一个文件并使用 Path 写入内容。在控制台中输入以下内容：

```
In [99]: path = Path(Path.cwd() / 'test1' / 'another_haiku.txt')

In [100]: lines2 = 'Desolate moors fray\nblack cloudbank, broken, scatters\nin the pines, the graves'
```

```
In [101]: path.write_text(lines2)
Out[101]: 78

In [102]: print(path.read_text())
Desolate moors fray
Black cloudbank, broken, scatters
In the pines, the graves
```

Path.write_text() 方法将字符串作为参数。与 open() 类似，它会覆盖同名的现有文件。与 open() 不同，它不允许使用追加模式。不过，它会自动关闭文件。

你可以在 https://docs.python.org/3/library/pathlib.html 上阅读更多关于 pathlib 的内容。

## 测试你的知识

- 6. 哪些语句或方法会关闭文本文件？
  - a. with 语句
  - b. Path.read_text() 方法
  - c. Path.write_text() 方法
  - d. close() 方法
  - e. 以上全部

- 7. 将前一节中创建的 another_haiku.txt 文件重命名为 haiku_2.txt。使用 os 或 pathlib 模块之一。

- 8. 从第 15 个字符开始打印 haiku.txt 文件。

- 9. 向现有文本文件添加文本时使用哪种文件访问模式？
  - a. w
  - b. r
  - c. a
  - d. b

- 10. 判断正误：os.writelines() 方法将列表写入文件；Path.write_text() 方法将字符串写入文件。

## 处理复杂数据

文本文件方便且流行，但绝非唯一选择。迄今为止我们回顾的各种文件写入方法仅接受



字符串或字符串列表作为输入。但 Python 包含许多不同的数据类型，例如字典，你会在日常工作中使用它们，并且需要一种方法来保存这些数据。

要保存这些其他数据类型，你需要使用数据序列化。此过程将结构化数据（例如 Python 字典）转换为可存储和可共享的格式。该格式保留了从存储中读取或传输时在内存中重建对象所需的信息。此过程称为反序列化。

在本节中，我们将介绍 pickle 和 json 等模块，用于序列化和反序列化数据。pickle 模块是 Python 的原生序列化模块。它将对象转换为称为字节流的有序字节序列（0 和 1）。Pickling 和 unpickling 使我们能够轻松地将数据从一个服务器或系统传输到另一个，然后将其存储在文件或数据库中。

json 模块将 Python 对象转换为称为 JavaScript Object Notation（简称 JSON）的序列化表示，并按需对其进行反序列化。我们在第 9 章中使用 json 来美化打印字典。它适用于几乎所有语言。

这两个模块各有优势和劣势（表 12-7）。Pickling 适用于大多数 Python 对象和数据类型，而 JSON 仅限于某些对象和数据类型。

| 特性 | Pickle | JSON |
|---|---|---|
| 存储格式 | 字节流 | 人类可读的字符串对象 |
| Python 对象 | 所有对象 | 仅限于某些对象 |
| Python 数据类型 | 几乎每种数据类型 | 仅列表、字典、null、布尔值、数字、字符串、数组和 JSON 对象 |
| 兼容性 | 仅限 Python | 与语言无关 |
| 速度 | 相对较慢 | 相对较快 |
| 安全性 | 存在安全问题 | 安全可靠 |

**注意** Pickling 不如使用 JSON 安全。你应该非常小心从未知来源 unpickling 数据，因为它可能包含恶意数据。Pickling 也旨在用于相对短期的数据存储，因为对模块的修订可能不总是向后兼容。

## 对数据进行 Pickling

对某物进行 pickling 意味着将其保存。pickle 模块（https://docs.python.org/3/library/pickle.html）将 Python 数据对象以二进制文件形式进行 pickling。与文本文件不同，人类无法读取二进制文件。

Pickling 很像将字符串写入文件，只不过你写入的是 pickled 对象。访问模式相同，只是添加了表示“二进制”的 'b'（表 12-8）。

## 表 12-8：选定的二进制文件访问模式

| 模式 | 说明 |
|---|---|
| 'rb' | 从二进制文件读取。 |
| 'wb' | 写入二进制文件。根据需要创建或覆盖文件。 |
| 'ab' | 追加到二进制文件。根据需要创建或修改文件。 |

让我们对一些列表进行 pickling。在控制台中，输入以下内容：

```
In [103]: import pickle

In [104]: dragon_prefix = ["Hungarian", "Chinese", "Peruvian"]

In [105]: dragon_suffix = ["Horn tail", "Fireball", "Vipertooth"]

In [106]: f = open('dragons.dat', 'wb')

In [107]: pickle.dump(dragon_prefix, f)

In [108]: pickle.dump(dragon_suffix, f)

In [109]: f.close()
```

导入 pickle 模块并创建两个龙列表后，我们打开了一个名为 dragons.dat 的新二进制文件。接下来，我们使用 pickle.dump() 函数将两个列表存储在此文件中，将列表名和文件对象名作为参数传递。最后，我们关闭了文件（你应该能在 file_play 文件夹中看到它）。

pickle.dump() 函数将每个列表作为单独的对象写入文件。要检索这些对象，我们以二进制模式再次打开文件，并调用 pickle.load() 函数，如下所示：

```
In [110]: f = open('dragons.dat', 'rb')

In [111]: dragon_prefix = pickle.load(f)

In [112]: dragon_suffix = pickle.load(f)

In [113]: print(dragon_prefix)
['Hungarian', 'Chinese', 'Peruvian']

In [114]: print(dragon_suffix)
['Horn tail', 'Fireball', 'Vipertooth']

In [115]: f.close()
```

pickle.load() 函数接受文件对象作为参数并返回（或 unpickle）第一个 pickled 对象，将其分配给变量 dragon_prefix。下一次调用 pickle.load() 返回下一个 pickled 对象。需要注意的是，提取数据时不需要知道列表的原始名称（例如 "dragon_prefix"）。你可以将它们命名为 "poodledoodle" 和 "snickerdoodle"，并且会按相同顺序检索到相同的列表。

但是，如果你想以其他顺序检索 pickled 对象，例如仅检索龙后缀，该怎么办？为此，你需要 shelf 模块，它将 pickling 进一步推进。

## 对 Pickled 数据使用 Shelf

数据库是一种用于存储数据的特殊文件。大多数数据库类似于 Python 字典，它们将键映射到值。然而，与字典不同，数据库在程序结束后仍然存在。

Python 自带 dbm 模块用于创建和更新数据库文件。然而，该模块有一个限制，即其键和值必须是字符串或字节。pickle 模块通过将多种数据类型转换为适合在数据库中使用的字符串，帮助克服这一限制。

由于在数据库中存储非 shelf 对象的需求非常普遍，因此该功能已被整合到一个名为 shelf 的模块中，该模块可帮助你在文件中存储和访问 pickled 对象。它基于 pickle 并实现了一个序列化字典，其中对象与由字符串组成的关联键一起被 pickled。键允许你加载 shelved 数据文件并随机访问由 pickled 对象组成的值。

shelf 模块生成一个 shelf，它是一个持久的、类似字典的对象。虽然可以直接对字典进行 pickling，但使用 shelf 模块更节省内存。

> 由于此过程涉及 pickle 模块，加载 shelf 可能会执行意外代码，因此从不可信来源加载 shelf 是不安全的。

让我们使用上一节中的龙数据来了解 shelving 的工作原理：

```
In [116]: import shelf
In [117]: s = shelf.open('dragon_shelf', 'c')
In [118]: type(s)
Out[118]: shelf.DbfilenameShelf
```

导入模块后，我们使用 shelf.open() 方法在当前工作目录中创建了一个名为 dragon_shelf 的新 shelf，将其分配给变量 s，然后获取了 s 的数据类型。要创建 shelf，我们使用了 'c' 访问模式。其他 shelf 访问模式列于表 12-9 中。

## 表 12-9：Shelf 访问模式

| 模式 | 说明 |
|---|---|
| 'c' | 打开 shelf 以进行读写，如果需要则创建它 |
| 'n' | 创建一个新的空 shelf 以进行读写，如果需要则覆盖 |
| 'r' | 仅打开现有 shelf 以进行读取 |
| 'w' | 打开现有 shelf 以进行读写 |

现在，让我们使用键值对将龙数据添加到 shelf 中。这将在幕后对数据进行 pickling。虽然我们在这里创建列表，但也可以像之前在 pickle.dump() 示例中一样，轻松使用分配给列表的变量名。

```
In [119]: s['prefix'] = ['Hungarian', 'Chinese', 'Peruvian']
In [120]: s['suffix'] = ['Horn tail', 'Fireball', 'Vipertooth']
In [121]: s.close()
```

关闭 shelf 会通过确保内存缓存或缓冲区中的任何数据都写入磁盘来同步数据。然后它通过清除缓存来释放系统资源。

这里需要注意两点：shelf 会自动将 .dat 扩展名添加到文件名，并且它会创建支持 shelf 的其他文件（在图 12-4 中以灰色突出显示）。这些其他文件特定于操作系统。例如，在 macOS 上，你可能只会看到一个名为 dragon_shelf.db 的文件

![](img/3b0a354c7b79ca72ad906e36596b24ff_370_0.png)

## 图 12-4：Windows 中与 dragon_shelf 相关的文件

Spyder 文件资源管理器中的二进制文件在文件图标上包含“01”。文本文件图标使用两条直线。

现在，让我们重新打开 shelf 并检索一些数据：

```
In [122]: s = shelf.open('dragon_shelf', 'r')
```

```
In [123]: type(s['prefix'])
Out[123]: list
```

```
In [124]: print(f"**Dragon suffixes: {s['suffix']}**")
Dragon suffixes: ['Horntail', 'Fireball', 'Vipertooth']
```

```
In [125]: s.close()
```

以只读模式打开 `dragon_shelf` 文件后，你可以看到 prefix 键引用一个列表对象。你也可以先打印 suffix 列表，尽管它是加载到 shelf 中的第二个列表。将此与上一节中的 pickle.load() 方法进行比较，该方法按顺序返回 pickled 对象。

## 使用 with 语句关闭 Shelf

对大量数据进行 shelving 可能会占用大量内存，因此在完成操作后关闭 shelf 很重要。因为这很容易被忽略，Python 允许你在打开 shelf 时使用 with 语句，以便在执行某些操作后自动关闭文件。以下是一个示例：

```
In [126]: with shelf.open('dragon_shelf', 'r') as s:
    ...
    print(type(s['prefix']))
...
<class 'list'>
```

因为 with 语句在其块执行后关闭了 shelf，因此对 s 的后续操作将引发 ValueError：

```
ValueError: invalid operation on closed shelf
```

## 使用 Shelf 方法

Shelf 对象支持字典支持的大多数方法和操作（表 12-10）。这是出于设计考虑，旨在便于从基于字典的脚本过渡到需要持久存储的脚本。

如果你忘记了 shelf 中的键名，或者正在使用未加载的 shelf，可以使用 keys() 方法来检索名称。请注意，需要使用 list() 函数将输出转换为列表：

```
In [127]: with shelf.open('dragon_shelf', 'r') as s:
    ...
    print(list(s.keys()))
['prefix', 'suffix']
```





| 方法 | 描述 |
| :--- | :--- |
| close() | 同步并关闭搁置对象 |
| get() | 返回与键关联的搁置值 |
| items() | 以元组形式返回搁置键值对 |
| keys() | 返回搁置键列表 |
| pop() | 移除指定的搁置键并返回关联的搁置值 |
| sync() | 如果搁置以 writeback 设置为 True 打开，则将缓存中的所有条目写回 |
| update() | 从另一个字典或可迭代对象更新搁置 |
| values() | 返回搁置值列表 |

其他一些方法返回可循环遍历的可迭代对象。以下是使用 items() 方法的示例，该方法以元组形式返回键值对：

```
In [128]: with shelf.open('dragon_shelf', 'r') as s:
    ...:
    ...: print(s.items())
    ...: ItemsView(<shelve.DbfilenameShelf object at 0x0000001D39568AF70>)
```

打印输出会得到一个对象名称，而不是你可能预期的键值对。要获取键值元组，请遍历输出，如下所示：

```
In [129]: with shelf.open('dragon_shelf', 'r') as s:
    ...:     for item in s.items():
    ...:         print(item)
    ...: ('prefix', ['Hungarian', 'Chinese', 'Peruvian'])
    ...: ('suffix', ['Horntail', 'Fireball', 'Vipertooth'])
```

你可以在 https://docs.python.org/3/library/shelve.html 上阅读关于 shelf 及其方法的更多内容。

## 使用 JSON 存储数据

使用 json 模块（https://docs.python.org/3/library/json.html），你可以将数据存储为单个人类可读字符串。以下是以 JSON 格式存储的 Python 字典示例：

```
{'key1': 'value1', 'key2': 'value2', 'key3': 'value3'}
```

它看起来就像一个普通的 Python 字典，只有一点不同：它被单引号括起来，使整个内容成为一个字符串。

与 pickle 和 shelf 相比，json 模块提供了一种更快、更安全的方式来存储和检索复杂的 Python 数据类型。然而，它支持的数据类型比 pickle 少，因为它仅限于字典、列表、null、布尔值、数字（整数和浮点数）、字符串和 JSON 对象。

JSON 还将帮助你访问万维网上的信息。作为一种轻量级数据交换格式，易于人类阅读和机器解析，许多网站的应用程序编程接口（API）使用 JSON 格式传递数据。

## 以 JSON 格式保存数据

要了解 json 的工作原理，让我们为三艘著名航天器的乘员容量创建一个 Python 字典，并以 JSON 格式保存。在控制台中输入以下内容：

```
In [130]: import json

In [131]: crew = dict(Mercury=1, Gemini=2, Apollo=3)

In [132]: crew
Out[132]: {'Mercury': 1, 'Gemini': 2, 'Apollo': 3}

In [133]: capsules_data = json.dumps(crew)

In [134]: capsules_data
Out[134]: '{"Mercury": 1, 'Gemini': 2, 'Apollo': 3}'

In [135]: with open('capsules_data.json', 'w') as f:
    ...:     f.write(capsules_data)
```

json.dumps() 方法将字典转换为 JSON 字符串。你可以使用 open() 函数以写入模式将 JSON 字符串写入持久化文件，就像之前所做的那样。新的 capsules_data.json 文件应该会出现在 Spyder 文件资源管理器窗格中（图 12-5）。

![](img/3b0a354c7b79ca72ad906e36596b24ff_373_0.png)

图 12-5：文件资源管理器窗格中的 capsules_data.json 文件

请注意 Spyder 如何使用特殊图标来标识该文件。由于它是人类可读的，你可以像打开文本文件一样打开它并读取其内容。

## 以 JSON 格式加载数据

现在，让我们打开、加载并使用 JSON 文件。我们将继续在控制台中工作，但以下示例也可以轻松在文本编辑器或 Jupyter Notebook 中编写的保存程序中完成：

```
In [136]: with open('capsules_data.json', 'r') as f:
   ...:     crew = json.load(f)

In [137]: print(f"The Mercury capsule had {crew['Mercury']} seat.")
The Mercury capsule had 1 seat.

In [138]: print(f"The Apollo capsule had {crew['Apollo']} seats.")
The Apollo capsule had 3 seats.
```

## 以 JSON 格式保存元组

JSON 格式中没有元组的概念。如果以 JSON 格式保存元组，你将得到一个列表。在控制台中输入以下内容以查看示例：

```
In [139]: import json

In [140]: t = (1, 2, 3)

In [141]: type(t)
Out[141]: tuple

In [142]: t_json = json.dumps(t)

In [143]: t_json
Out[143]: '[1, 2, 3]'

In [144]: t2 = json.loads(t_json)

In [145]: t2
Out[145]: [1, 2, 3]

In [146]: type(t2)
Out[146]: list
```

在简单情况下，你可以通过将输出转换回元组来处理此问题：

```
In [147]: t2 = tuple(t2)

In [148]: t2
Out[148]: (1, 2, 3)

In [149]: type(t2)
Out[149]: tuple
```

对于更复杂的情况，你可能需要在线搜索如何将元组与 JSON 一起使用。

## 打开文件时捕获异常

读取和写入文件属于用户交互类别，如第 10 章所见，当用户参与时，很多事情可能会出错。在处理文件时，这些包括尝试打开不存在的文件或使用不存在的路径、尝试在没有适当权限的情况下打开文件或文件夹、尝试打开文件夹而不是文件，等等。

这些问题无法在代码中修复，但你可以捕获这些异常并为用户提供一些有用的建议，而不是允许程序崩溃并在屏幕上输出乱码。

大多数常见的文件加载错误都属于名为 OSError 的操作系统异常类。这些包括表 12-1 中显示的错误。

### 表 12-1：与文件加载相关的常见错误

| 类 | 子类 |
|---|---|
| BlockingIOError | |
| ChildProcessError | |
| ConnectionError | BrokenPipeError |
| ConnectionError | ConnectionAbortedError |
| ConnectionError | ConnectionRefusedError |
| ConnectionError | ConnectionResetError |
| FileExistsError | |
| FileNotFoundError | |
| InterruptedError | |
| IsADirectoryError | |
| NotADirectoryError | |
| PermissionError | |
| ProcessLookupError | |
| TimeoutError | |

以下是一个示例，我们使用 OSError 来捕获由不存在的文件（fluffybunnyfeet.lol）抛出的异常。有关使用 try 和 except 的复习，请参见第 10 章。

```
In [150]: try:
    ...:     with open('fluffybunnyfeet.lol', 'r') as f:
    ...:         data = f.read()
    ...:     except OSError as e:
    ...:         print(e)
    ...:     else:
    ...:         print('File successfully loaded.')
    ...:     finally:
    ...:         print('File load process complete.')
[Errno 2] 没有该文件或目录: 'fluffybunnyfeet.lol'
文件加载过程完成。
```

except 子句打印了一条有用的消息，告知用户文件不存在（因为这是 FileNotFoundError）。finally 子句让用户知道文件加载过程已终止。请注意，finally 块无论结果如何都会执行，而 else 代码块仅在成功时执行。

以下是使用我们之前创建的 haiku.txt 文件的成功示例：

```
In [151]: try:
    ...:     with open('haiku.txt', 'r') as f:
    ...:         data = f.read()
    ...:     except OSError as e:
    ...:         print(e)
    ...:     else:
    ...:         print('File successfully loaded.')
    ...:     finally:
    ...:         print('File load process complete.')
文件加载成功。
文件加载过程完成。
```

有关 Python 内置异常的更多信息，请访问 https://docs.python.org/3/library/exceptions.html 的文档。

## 其他存储解决方案

如果你的数据足够复杂，可能需要更强大的存储解决方案。可扩展标记语言（XML）旨在存储和传输小到中等量的数据，并广泛用于共享结构化信息。YAML 是另一种人类可读的数据序列化语言，用于配置文件以及存储或传输数据的应用程序。与 XML 相比，它的语法极简。SQLite 是一个轻量级数据库，可提供零配置的关系数据库管理系统。分层数据格式（HDF5）用于存储大量科学数组数据。介绍这些存储系统超出了本书的范围，但你可以在网上找到关于每种系统的大量信息。





## TEST YOUR KNOWLEDGE

- 11. 判断题：shelve 模块可帮助你在文件中存储和访问 pickled 对象。

- 12. 本章讨论的保存和加载复杂数据的方法中，最安全的是：
  - a. Pickle 序列化
  - b. 同步
  - c. JSON 格式
  - d. Shelve 存储

- 13. 重写本章“使用 JSON 存储数据”部分中的乘员容量程序，使其能自动打印胶囊名称以及根据乘员数量语法正确的“seat”（seat 或 seats）形式。

- 14. 使用控制台探究 JSON 如何处理引号。使用列表 ["don't", "do"] 和 ["don’t", "do"]。

- 15. 用于打开和关闭文件的 Python 内置异常属于哪个异常类？
  - a. IOError
  - b. FileNotFoundError
  - c. PermissionError
  - d. OSError

- 16. 使用 Python 模块将 lines.txt 文件的副本移动到 test1 文件夹，然后将其归档为 ZIP 文件。

## Summary

文件可让你以持久且可共享的方式保存工作——包括在程序中分配的变量。使用文件，你需要了解计算机文件系统的工作原理、如何操作目录路径，以及如何打开、读取和写入文件。

绝对目录路径是指从根目录（例如 Windows 上的 C:\）开始的完整目录路径。相对目录是相对于当前工作目录定义的。你可以使用快捷方式，例如“.”表示绝对目录，“\”表示当前工作目录，以便更轻松地使用目录。

Python 内置的 os、pathlib 和 shutil 模块包含用于处理文件和文件夹的有用高级方法。然而，这些方法在执行时不会发出警告，因此在移动、重命名或删除数据时需要小心。

Python 还有其他用于处理人类可读文本文件的内置工具。要读取文件，必须先使用 open() 函数将其打开为文件对象。然后可以在此对象上调用 read() 和 readlines() 等方法。要写入文件，必须以写入模式打开它，然后调用 write() 和 writelines() 等方法。要在不覆盖现有文件内容的情况下向其中添加数据，必须以追加模式打开它。

使用完文件后应始终关闭它们，以释放系统资源并防止文件被意外覆盖。可以使用 close() 方法手动关闭文件，或通过使用 with 语句打开文件来自动关闭。

更复杂的数据（例如 Python 字典和列表）可以使用 pickle 模块以二进制格式保存，或使用 json 模块以人类可读字符串形式保存。shelve 模块可帮助你在 shelf 文件中存储和访问 pickled 对象，shelf 文件是一个持久的、类字典对象，为每个 pickled 对象分配一个唯一的键名。与 pickling 相比，使用 JSON 格式更快且更安全，但并非所有 Python 对象和数据类型都可以使用 JSON 存储。

虽然了解使用 Python 进行文件和文件夹管理的基本工具很重要，但如果你的工作大部分涉及存储在磁盘上的数据，则需要阅读有关 Python 数据分析库（即 pandas）的内容。该库包含用于将数据从磁盘移入 Python 数据结构并再移回的高级工具。支持多种文件格式，包括 Excel、CSV、TXT、SQL、HTML、JSON、Pickle 和 HDF5。我们将在第 15 章和第 20 章中介绍 pandas。

# OBJECT-ORIENTED PROGRAMMING

![](img/3b0a354c7b79ca72ad906e36596b24ff_380_0.png)

在本入门指南中，你一直在使用围绕执行操作和评估逻辑构建的过程化编程技术编写代码。你学习了如何使用函数和模块组织代码，并使用内置数据类型组织数据。在本章中，你将学习如何使用面向对象编程来定义自己的类型，以组织代码和数据。

面向对象编程（OOP）是一种语言模型，可让你将相关数据与作用于该数据的功能捆绑在一起。数据由属性（类似于变量）组成，这些属性由方法（类似于函数）操作。这些“捆绑体”形成称为类的自定义数据类型。类可帮助你将程序拆分为不同的部分，以处理不同的信息，而不是让所有内容混杂成一团无序的混乱。

类可让你创建具有特定属性和行为的单个 *对象*。使用类模板，你可以高效地“批量生产”多个对象，就像一组蓝图可让你构建同一款汽车的多个版本一样。每辆汽车最初都将具有相同的属性（例如颜色和里程数）和相同的方法（例如加速和刹车），但离开工厂后，这些属性可能会发生变化。有些汽车可能会重新喷漆，其他汽车可能会失去车轮定位并向左偏移，里程数会有所不同，等等。

在本章中，你将学习如何定义创建对象的类、为对象编写属性和方法，然后实例化这些对象。你还将编写从其他类继承属性和方法的类，并使用 dataclasses 来减少代码冗余。本主题的入门介绍应能让你了解 OOP 的基础知识，并体会作为程序员你可以从中获益。

## When to Use OOP

在编写大型复杂程序时，更容易体会 OOP 的优势，因为它可以帮助你将代码结构化为更易于理解的较小部分。它还能减少代码重复，并使代码更易于维护、更新和重用。因此，大多数商业软件现在都使用 OOP 构建。

由于 Python 是一种面向对象编程语言，你已经在使用他人定义的对象和方法。但与 Java 等语言不同，Python 不强制你为自己的程序使用 OOP。它提供了使用过程化或函数式编程等其他方法来封装和分离抽象层的方式。

拥有这种选择很重要。如果在小型程序中实现 OOP，大多数程序都会显得过度设计。引用计算机科学家 Joe Armstrong 的话：“面向对象语言的问题在于，它们带有所有这些随身携带的隐式环境。你想要一根香蕉，但你得到的是一只拿着香蕉和整个丛林的大猩猩！”

作为科学家或工程师，无需 OOP 也能完成大量工作，但这并不意味着应该忽视它。OOP 可以轻松同时模拟许多对象，例如一群鸟或一个星系团。当需要长时间在计算机内存中保留被操作的对象（例如 GUI 按钮或窗口）时，它也非常重要。而且，由于你遇到的大多数科学包都是使用 OOP 构建的，你需要对该范式有超越浅层了解的掌握。

## Creating a New Spyder Project

让我们创建一个新的 Spyder 项目，以便在本章中使用。如果需要复习 Spyder 项目，请参见第 68 页的“使用项目文件和文件夹”。

首先从 *base*（根）环境启动 Spyder（可以从“开始”菜单或 Anaconda Navigator 启动）。在“开始”窗口中，这可能显示为 Spyder (anaconda3)。有关 conda 环境的复习，请参见第 2 章。

接下来，在顶部工具栏上单击 **Projects ▶ 新建项目**。在打开的“创建新项目”对话框（图 13-1）中，确保“位置”框包含你的主目录，将“项目名称”设置为 **oop**，然后单击 **创建** 按钮。

![](img/3b0a354c7b79ca72ad906e36596b24ff_382_0.png)

图 13-1: Spyder“创建新项目”对话框

现在你应该在 Spyder 的“文件资源管理器”窗格中看到这个新文件夹。为方便起见，我们将使用位于 `anaconda3` 文件夹内的默认 conda 环境文件夹来存放第三方库。如果要使用与本项目关联的环境文件夹，请参见第 37 页中“指定环境位置”的说明。

## Defining the Frigate Class

演示 OOP 比谈论它容易得多，因此让我们构建一些可能用于（非常）简单战争游戏模拟器的船舶对象。每种独特的船舶类型都需要自己的类，该类可以生成该船舶类型的多个版本。然后，我们可以独立跟踪和操作每个对象。使用 OOP 时，船舶类、船舶对象以及作用于这些对象的方法之间的关系将清晰、逻辑且紧凑。

让我们先定义一个类来构建最常见的战舰类型，即“护卫舰”（图 13-2）。护卫舰设计用于快速、机动且多用途，可护送并保护较大的舰船免受空中、水面和水下威胁。





![](img/3b0a354c7b79ca72ad906e36596b24ff_383_0.png)

图 13-2：巴西 Tamandaré 级护卫舰

要建造护卫舰，你需要一个虚拟船厂，因此，在你的 `oop` 项目中，打开 Spyder 的文本编辑器，创建一个名为 `ships.py` 的新文件。将其保存到你喜欢的任何位置。

要作为护卫舰的蓝图，使用类语句定义一个 `Frigate` 类。在 class 关键字之后，输入类名，后跟括号：

```
class Frigate(object):
    designation = 'USS'

    def __init__(self, name):
        self.name = name
        self.crew = 200
        self.length_ft = 450
        self.tonnage = 5_000
        self.fuel_gals = 500_000
        self.guns = 2

        self.ammo = self.guns * 300
        self.heading = 0
        self.max_speed = 24
        self.speed = 0
```

根据 PEP 8 风格指南，类名应大写。如果需要使用多个单词，请使用 `CapWords` 约定，即每个新单词大写且中间不带空格（也称为 `CamelCase`）。

`Frigate` 类使用单个参数 `object`。这个 object 参数代表 Python 中所有类型的基类。由于 `object` 是默认参数，在定义类时可以省略显式声明它。

接下来，将字符串 `USS`（即 "United States Ship"）分配给名为 `designation` 的属性。这是舰船的名称前缀。你也可以使用 HMS（"Her Majesty's Ship"）、INS（"Indian Naval Ship"）或任何你偏好的前缀。在 Python 中，属性是与对象关联的任何变量。就像在函数中一样，类为属性创建一个全新的局部命名空间。

类也是对象，因此它们可以拥有自己的属性。类属性对由该类创建的所有对象都通用，其行为有点像全局变量。在此示例中，你建造的所有护卫舰都将拥有 "USS" 标识，例如 "USS Saratoga"。类属性很高效，因为它们允许你在单个位置存储共享属性。

接下来，你定义一个初始化方法，用于设置对象的初始属性值。方法只是定义在类中的函数。`__init__()` 方法是一种特殊的内置方法，Python 在创建新对象时会自动调用它。在此示例中，它接受两个参数：`self` 和对象的名称，即你想为舰船命名的任何名称。

> `__init__()` 方法是一个 dunder（双下划线）方法，意味着其名称前后都有双下划线。也称为魔术方法或特殊方法，它们允许你创建表现得像原生 Python 数据结构（如列表、元组和集合）的类。它们也是运算符重载和其他函数行为自定义的魔力所在。例如，当你调用内置的 `len()` 函数时，幕后会调用一个 `__len__` 方法。

每个类方法的第一个参数（包括 `__init__()`）始终是对类当前实例的引用，按惯例称为 `self`。（新对象称为类的实例，而设置实例初始值和行为的过程称为实例化）。

你可以将 `self` 视为你将赋予对象的实际名称的占位符。如果你创建一个名为 "Intrepid" 的舰船对象，`self` 将变成 Intrepid。`self.speed` 属性将成为 "Intrepid's speed" 的引用。如果你实例化另一个名为 "Indefatigable" 的舰船对象，该对象的 `self` 将变成 Indefatigable。这样，Intrepid 对象的 speed 属性作用域就与 Indefatigable 对象的作用域保持分离。

现在是时候列出护卫舰的一些属性了。你希望给每艘舰船命名，以便能够区分不同的舰船。你还希望指定关键操作和战斗特性的值，例如燃油、航向和速度。由于这些属性与类的实例相关联，它们被称为实例属性，并在 `__init__()` 方法中赋值（例如 `self.name = name`）。

其中一些属性，如舰炮数量和舰船长度，代表每艘舰船共同且不应随时间变化的值。不过，最好不要将这些设为类属性，因为它们可能会发生变化。例如，单艘舰船可能会额外配备一门实验性舰炮，或者其直升机停机坪可能会向船尾延伸。其他属性（如航向和速度）代表预期会变化的占位符。通常，你应该将属性设置为良好的默认值，例如将油箱加满。

> 虽然可以使用方法在以后分配新属性，但最好还是全部在 `__init__()` 方法中初始化它们。这样，所有可用属性都方便地列在易于查找的位置。

花点时间查看初始化方法中的属性列表。为了简洁，我省略了一些在真实模拟中可能需要的属性，例如舰船的当前位置、当前 "健康状态" 以及倒车速度的最大限制。你甚至可能希望为建造和运营舰船添加 "成本" 属性，迫使自己控制在预算内。

还要注意，在分配属性时可以使用表达式，就像使用变量一样。例如，我们假设舰船为每门大炮携带 300 发弹药。

现在让我们定义一些用于驾驶舰船和发射舰炮的方法。

## 定义实例方法

实例方法访问或修改对象的状态。它们必须有一个 `self` 参数来引用当前对象。

让我们定义一个 `helm()` 方法来设置舰船的航向和速度，并将速度限制在最大值。在文本编辑器中，输入以下内容（`def` 语句相对于类定义应缩进四个空格）：

```
def helm(self, heading, speed):
    self.heading = heading
    self.speed = speed
    if self.speed > self.max_speed:
        self.speed = self.max_speed
    print(f"{self.name} heading = {self.heading} degrees")
    print(f"{self.name} speed = {self.speed} knots")
```

除了 `self` 参数外，你还需要向该方法传递一个航向（0 到 359 度之间）和一个速度（以节为单位）。

方法定义中的代码使用作为参数传递给它的值来更新对象的现有属性。要访问和更改属性，请使用点表示法。你以前曾使用此语法来调用 `os` 和 `random` 等模块中的方法。要覆盖在 `__init__()` 方法中最初分配的航向和速度属性，只需将它们设置为等于传递给该方法的值即可。

此时，你需要验证用户输入。为确保速度值不超过舰船的最大速度，请将 `self.speed` 属性与 `self.max_speed` 属性进行比较。如果前者大于后者，则将其设置为等于 `self.max_speed`。通过将航向和速度打印到屏幕上来完成该方法。

现在，让我们定义一个名为 `fire_guns()` 的方法，一次发射所有大炮。你不需要向该方法传递除 `self` 以外的任何参数。

```
def fire_guns(self):
    if self.ammo > self.guns:
        print("BOOM!")
        self.ammo -= self.guns
        print(f"{self.name} ammo remaining = {self.ammo} shells")
    else:
        print("Insufficient ammunition")
```

首先，检查弹药是否耗尽。如果没有耗尽，则打印 "BOOM!"。然后，将 `self.ammo` 属性减去舰炮数量（`self.guns`），并显示剩余弹药数量。否则，打印一条弹药不足的消息。

需要注意的一点是，我们定义的方法不返回任何内容。相反，它们是原地更改属性值。这种行为与在函数中修改全局变量这一不被推荐的技术非常相似（参见第 12 章）。然而，使这些方法可以接受的是，属性存在于类的范围内，而不是在全局命名空间中。由于更改被限制在类的局部命名空间内，因此比使用全局变量更容易跟踪和调试问题。

## 实例化对象并调用实例方法

我们已经定义了 `Frigate` 类和一些用于操作 `Frigate` 对象的方法。现在，让我们实例化一艘舰船并开始使用它。将以下代码（不缩进）添加到 `ships.py` 并保存文件：

```
garcia = Frigate('garcia')
print(f"\n-------------------{Frigate.designation} {garcia.name.upper()}-------------------")
print(f"\nCrew complement = {garcia.crew}")
garcia.fire_guns()
garcia.fire_guns()
garcia.helm(heading=180, speed=30)
```

这段代码首先实例化一个名为 "Garcia" 的新 `Frigate` 对象，并将其分配给 `garcia` 变量。然后，它打印舰船的名称，调用内置的 `upper()` 方法以大写字符打印。

请注意，这段代码通过使用类名（`Frigate.designation`）访问 `designation` 类属性来打印 "USS" 标识。你可能已经注意到，直接输入 "USS" 比访问 `designation` 属性更容易。我们使用此属性是为了演示类属性的工作原理，同时也为了突出类属性的一个常见问题：在许多情况下，你可以找到同样好的替代方案来避免使用它们。

接下来，代码使用点表示法访问 `crew` 属性来打印船员编制。最后，它连续发射两次舰炮，然后更改舰船的方向和速度。

如果你运行该文件，应该会得到以下输出：

```
---------USS GARCIA---------
Crew complement = 200
BOOM!
garcia ammo remaining = 598 shells
BOOM!
```



```
garcia ammo remaining = 596 shells
garcia heading = 180 degrees
garcia speed = 24 knots
```

使用我们的护卫舰类模板，我们可以创建任意数量的舰船。让我们创建另一艘名为“Boone”的舰船。在文本编辑器中，输入以下内容并保存：

```
boone = Frigate("Boone")
print(f"\n------{Frigate.designation} {boone.name.upper()}------")
boone.fire_guns()
boone.fire_guns()
boone.helm(heading=270, speed=1)
```

现在，运行它以查看此输出：

```
------USS BOONE------
BOOM!
Boone ammo remaining = 598 shells
BOOM!
Boone ammo remaining = 596 shells
Boone heading = 270 degrees
Boone speed = 1 knots
```

你现在有两艘使用相似代码但速度和航向不同的舰船。借助护卫舰类和面向对象编程（OOP），你可以轻松创建和跟踪数百艘拥有数十个属性的舰船。

## 测试你的知识

- 1. 面向对象编程通过以下方式使代码更易于阅读、维护和更新：
  - a. 消除对函数的需求
  - b. 减少代码重复
  - c. 使用方法而不是函数
  - d. 给大猩猩提供香蕉

- 2. 从类创建的对象称为什么：
  - a. 子类
  - b. 属性
  - c. 实例
  - d. 方法
- 3. 判断正误：方法是在类中定义并使用点表示法调用的函数。
- 4. 在面向对象编程中，你可以将 self 参数视为：
  - a. 正在调用的类名称的占位符
  - b. 正在调用的方法名称的占位符
  - c. 正在创建的对象名称的占位符
  - d. 以上全部
- 5. 编写一个包含 name、color 和 age 属性以及用于尖叫和“鹦鹉学舌”（重复）输入的方法的 Parrot 类。

## 使用继承定义导弹护卫舰类

如今，军舰上的舰炮在很大程度上已被导弹系统取代（图 13-3）。我们可以通过简单地使用继承技术对现有护卫舰类进行改装，轻松构建新的导弹护卫舰。

![](img/3b0a354c7b79ca72ad906e36596b24ff_388_0.png)

图 13-3：铁公爵号护卫舰正在发射其鱼叉反舰导弹系统

面向对象编程的一个关键概念是继承，它允许你基于现有的父类或祖先类定义新的子类。（从技术上讲，原始类称为基类或超类。新类称为派生类或子类。）新子类继承现有超类的所有属性和方法。这使得通过添加特定于子类的新属性和方法来复制和扩展现有基类变得容易。

让我们创建一个名为 GMFrigate 的新导弹护卫舰类，它继承并修改我们当前的护卫舰类。在 ships.py 程序的底部输入以下内容：

```
class GMFrigate(Frigate):
    ① designation = Frigate.designation

    def __init__(self, name):
        ② Frigate.__init__(Frigate, name)
        self.missiles = 100
        self.ammo = self.guns * 100

    def fire_missile(self):
        if self.missiles > 0:
            print("\nSSSSSSSSSSStttttt!")
            self.missiles -= 1
            print(f"{self.name} missiles remaining = {self.missiles}")
        else:
            print("\nMissiles depleted")
```

要创建子类，请将类语句中的父类（或超类）名称传递给它，在此例中为 Frigate。请记住，当你最初定义 Frigate 时，你将其传递给了 object。这意味着 Frigate 继承自 object 类，而 object 类是所有 Python 的根源。object 类提供了所有派生类可能需要的常用方法的默认实现。现在，通过传递 Frigate 而不是 object，你既获得 object 下的属性和方法，也获得你添加到 Frigate 类中的新属性和方法。

导弹护卫舰将与护卫舰拥有相同的“USS”舰种标识，因此请将 designation 类属性分配给相同的 Frigate 类属性，并使用点表示法引用它 ①。你可以跳过此步骤并在需要时直接使用 Frigate.designation 属性，但通过显式重新分配类属性，你可以增加代码的清晰度。

接下来，我们为 GMFrigate 类定义 __init__() 初始化方法，它与护卫舰类一样，具有 self 和 name 参数。紧接着，我们调用护卫舰类的初始化方法 ②，并向其传递 Frigate 而不是 self，以及一个 name 参数。传入 Frigate 类可让你访问 Frigate.__init__() 方法中的所有属性，因此你不需要重复任何代码，例如船员、吨位、舰炮等。

如果你不为子类定义 __init__() 方法，它将使用父类的 __init__() 方法。如果你想覆盖父类中的某些属性值，或添加新属性，则需要为子类包含一个 __init__() 方法，就像我们在此示例中所做的那样。

我们最初的护卫舰类不允许导弹，因此添加一个新的 self.missile 属性 ③。将导弹数量设置为 100。由于这些导弹占用空间，你可用于其他弹药的空间更少，因此通过将 self.ammo 属性设置为舰炮数量的 100 倍（而非我们之前使用的 300 倍）来覆盖它。请注意，这不会影响直接从原始护卫舰类实例化的舰船的弹药数量；它们将使用超类的弹药设置。

你的舰船需要一种发射导弹的方式，因此请定义一个名为 fire_missile() 的新方法，它的行为将非常类似于你之前定义的 fire_guns()，但一次只发射一枚导弹。

## 实例化新的导弹护卫舰对象

现在你可以实例化一个新的导弹护卫舰。让我们将其命名为“Ticonderoga”：

```
ticonderoga = GMFrigate("Ticonderoga")
print(f"{'-'*30}{ticonderoga.name.upper()}{'-'*30}")
for _ in range(3):
    ticonderoga.fire_guns()
ticonderoga.fire_missile()
ticonderoga.helm(95, 22)
```

此代码生成以下输出：

```
----USS TICONDEROGA----
BOOM!
Ticonderoga ammo remaining = 198 shells
BOOM!
Ticonderoga ammo remaining = 196 shells
BOOM!
Ticonderoga ammo remaining = 194 shells
SSSSSSSSSSSStttttt!
Ticonderoga missiles remaining = 99
Ticonderoga heading = 95 degrees
Ticonderoga speed = 22 knots
```

通过让新类从护卫舰类继承属性和方法，你能够遵循软件开发中的 DRY（“不要重复自己”）原则，旨在减少软件模式的重复。然而，你需要小心不要对护卫舰类进行任何更改，除非你希望这些更改也反映在 GMFrigate 类中。

Python 允许使用多重继承，即子类继承自多个父类。这是通过将父类名称（用逗号分隔）传递给类定义来实现的。如果父类中的方法名称没有重叠，使用多个父类非常简单。当它们重叠时，Python 使用一种称为方法解析顺序（MRO）的过程来对它们进行排序。这可能很棘手，因此在大多数情况下，你会希望坚持使用单继承、无继承，或所有父类都包含不同属性和方法名称的情况。

## 使用 super() 函数进行继承

super() 内置函数在调用基类方法时消除了显式调用基类名称的需要。它适用于单继承和多重继承。例如，在 GMFrigate 类定义中，你在 GMFrigate 类的 __init__() 方法中调用了护卫舰类的 __init__() 方法，如下所示：

```
def __init__(self, name):
    Frigate.__init__(Frigate, name)
```

这使 GMFrigate 类能够从护卫舰类继承。或者，你可以使用 super() 函数，它返回一个代理对象，允许访问基类的方法：

```
def __init__(self, name):
    super().__init__(name)
```

在这种情况下，super() 消除了对护卫舰类进行显式调用的需要。在使用单继承时，super() 只是一种更花哨的方式来引用基类型。它使代码更易于维护。例如，如果你到处都在使用 super() 并想更改基类的名称（例如从 Frigate 改为 Type26Frigate），则只需在定义基类时更改一次名称。

super() 的另一个用途是访问在新类中被覆盖的继承方法。让我们看一个示例，在该示例中，我们定义了一个 Destroyer 类，它包含较小的护卫舰（另一种军舰类别）上的舰炮，以及一些更大的舰炮。在文本编辑器中启动一个新的 super_destroyer.py 文件，然后输入以下内容：

```
class Corvette:
    def fire_guns(self):
        print("boom!")

class Destroyer(Corvette):
    def fire_guns(self):
        super().fire_guns()
        print("BOOM!")
```





首先，我们定义一个 Corvette 类，其中包含发射其火炮的方法。由于这些火炮相对较小，它们会发出小写的 "boom" 声。接下来，我们定义一个 Destroyer 类，它继承自 Corvette 类 1。它有自己的 fire_guns() 方法，用于打印其大型火炮的 "BOOM!"。要发射驱逐舰上可用的小型火炮，请使用 super() 函数 2。因为 "super" 指的是基类，所以它会调用 corvette 类的 fire_guns() 方法。现在，让我们实例化一艘 corvette 和一艘 destroyer 对象并发射它们的火炮：

```
print("----A Corvette----")
corvette = Corvette()
corvette.fire_guns()

print("\n----A Destroyer----")
destroyer = Destroyer()
destroyer.fire_guns()
```

以下是输出。请注意，destroyer 对象打印了两个版本的 "boom"：

```
----A Corvette----
boom
boom!

----A Destroyer----
boom
BOOM!
```

**注意** 使用 super() 有些争议。一方面，它使代码更易于维护。另一方面，它使代码不够显式，这违反了 Python 之禅的格言 "Explicit is better than implicit."。

## 对象中的对象：定义 Fleet 类

回到我们的战争游戏模拟，让我们创建一个 Fleet 类来操作我们一直在实例化的所有船舶对象。没错：使用 OOP，对象可以控制其他对象。

在编辑器中，将以下代码添加到 ships.py 文件的底部：

```
class Fleet:

    def __init__(self, name, list_of_ships):
        self.fleet_name = name
        self.ships = list_of_ships
        self.fleet_heading = 0
        self.fleet_max_speed = 0
        self.fleet_speed = 0
```

此类的初始化方法与 Frigate 类的初始化方法非常相似，只不过现在它有一个用于船舶列表的参数。这将是一个列表数据类型，其项是先前实例化的船舶对象，例如 garcia 和 boone。

现在为该类定义一些方法：

```
def find_fleet_max_speed(self):
    max_speeds = [ship.max_speed for ship in self.ships]
    print(f"{'Maximum ship speed = ':(max_speeds)} knots ")
    self.fleet_max_speed = min(max_speeds)
    print(f"{'Fleet maximum speed = ':(self.fleet_max_speed)} knots")

def fleet_helm(self, heading, speed):
    self.fleet_heading = heading
    self.fleet_speed = speed
    if self.fleet_speed > self.fleet_max_speed:
        self.fleet_speed = self.fleet_max_speed
    print(f"{'self.fleet_name} heading = {self.fleet_heading} degrees")
    print(f"{'self.fleet_name} speed = {self.fleet_speed} knots")
    for ship in self.ships:
        ship.heading = self.fleet_heading
        ship.speed = self.fleet_speed
```

舰队的航行速度不能超过其最慢船舶的速度，因此请定义一个方法来设置舰队的最大速度，就像我们之前为单个船舶所做的那样。第一步是使用列表推导式遍历 self.ships 列表中的船舶，并将 ship.max_speed 属性中找到的最大速度追加到一个名为 max_speeds 的新列表中 ①。

列表完成后，打印它，然后将 self.fleet_max_speed 属性设置为通过对列表调用内置 min() 函数找到的最慢船舶的最大速度 ②。通过打印舰队的最大速度属性来结束该方法。

接下来，定义一个方法来设置舰队的航向和速度。同样，这与我们用于在单个船舶上设置这些值的技术类似。与之前一样，我们将速度限制在最大速度限制内，以防用户输入无效速度 ③。然后，我们打印信息并遍历 self.ships 列表中的每艘船舶，设置其航向和速度。

让我们通过实例化一个由先前创建的 Garcia、Boone 和 Ticonderoga 船舶对象组成的 "Seventh" 舰队来测试 Fleet 类。输入以下内容，然后保存并运行程序：

```
ships = [garcia, boone, ticonderoga]
seventh = Fleet("Seventh", ships)
print(f"{'#Ships in {seventh.fleet_name} fleet:'}")
for ship in seventh.ships:
    print(f"{ship.name.capitalize()}")

seventh.find_fleet_max_speed()
seventh.fleet_helm(42, 28)
print(f"{'garcia helm = {garcia.heading}, {garcia.speed}'}")
print(f"boone helm = {boone.heading, boone.speed}")
print(f"ticonderoga helm = {ticonderoga.heading, ticonderoga.speed}")
```

这将产生以下输出：

```
Ships in Seventh fleet:
Garcia
Boone
Ticonderoga

Maximum ship speeds = [24, 24, 24] knots
Fleet maximum speed = 24 knots

Seventh heading = 42 degrees
Seventh speed = 24 knots

garcia helm = (42, 24)
boone helm = (42, 24)
ticonderoga helm = (42, 24)
```

由于所有船舶都是护卫舰，它们的最大速度没有差异，但如果你有驱逐舰、航空母舰等等，你会在 `max_speeds` 列表中看到一系列不同的值。

使用 Fleet 类及其 `fleet_helm()` 方法，你可以同时为你的船舶分配相同的航向和速度。如果需要，你还可以通过调用单个船舶的 `self.helm()` 方法来覆盖这些设置，如下所示：

```
garcia.helm(heading=50, speed=24)
print(f"garcia helm = {garcia.heading, garcia.speed}")
print(f"boone helm = {boone.heading, boone.speed}")
print(f"ticonderoga helm = {ticonderoga.heading, ticonderoga.speed}")
```

现在，Garcia 的航向与舰队中其余船舶的航向不同：

```
garcia heading = 50 degrees
garcia speed = 24 knots

garcia helm = (50, 24)
boone helm = (42, 24)
ticonderoga helm = (42, 24)
```

## 使用数据类减少代码冗余

Python 3.7 引入的内置 dataclass 模块提供了一种方便的方法，使类更加简洁。尽管主要为存储数据的类而设计，但数据类的工作方式与常规类相同，可以包含与数据交互的方法。一些用例包括银行账户、科学文章内容和员工信息的类。

数据类自带已实现的基本“样板”功能。你可以直接开箱即用地实例化、打印和比较数据类实例，并且类中许多常见操作（例如根据传递给类的参数实例化属性）都可以简化为几条基本指令。

**注意** 如果在类中使用七八个以上的实例属性，代码检查工具通常会发出警告。这似乎与数据类的目的（即存储数据）相矛盾。此外，在科学领域，通常需要许多属性，因此很难遵守此限制。尽管可以忽略检查工具的建议，但你仍应努力限制每个类的实例属性数量以降低复杂度。你可以将一些属性视为类属性，将其他属性移至父类，将一些属性合并为单个属性，等等。

## 使用装饰器

数据类是使用一种名为装饰器的有用且强大的 Python 工具实现的。装饰器是一种旨在包装（封装）另一个函数或类的函数，以修改或增强被包装对象的行为。它允许你在不永久更改对象的情况下修改其行为。装饰器还允许你在对多个函数运行相同过程时避免重复代码，例如检查内存使用、添加日志记录或测试性能。

### 装饰器基础

要了解装饰器的工作原理，让我们定义一个对数字求平方的函数。然后，我们将定义一个对该结果求平方的装饰器函数。在控制台中输入以下内容：

```
In [1]: def square_it(x):
    ...:     return x**2
```

```
In [2]: def square_it_again(func):
    ...:     def wrapper(*args, **kwargs):
    ...:         result = (func(*args, **kwargs))**2
    ...:         return result
    ...:     return wrapper
```

第一个函数 square_it() 接受一个由 x 表示的数字并返回其平方。第二个函数 square_it_again() 将作为第一个函数的装饰器，并且稍微复杂一些。

装饰器函数有一个 func 参数，表示一个函数。因为函数是对象，你可以将函数作为参数传递给另一个函数，甚至可以在函数内部定义函数。当我们调用这个装饰器函数时，会将 square_it() 函数作为参数传递给它。

接下来，我们定义一个名为 wrapper() 的内部函数。因为 square_it() 接受一个参数，我们需要使用特殊的位置参数和关键字参数 *args 和 **kwargs 来设置内部函数以处理参数。





在 wrapper() 函数中，我们调用传递给装饰器的函数（func），对其输出进行平方，将结果数字赋值给 result 变量，并返回 result。最后，我们返回 wrapper() 函数。

要使用 square_it_again 装饰器，调用它，传递要装饰的函数（square_it()），并将结果赋值给变量（square），该变量也表示一个函数：

```
In [3]: square = square_it_again(square_it)
```

```
In [4]: type(square)
Out[4]: Function
```

现在可以调用新函数并传递适当的参数：

```
In [5]: print(square(3))
81
```

在此示例中，我们手动调用了装饰器函数。这演示了装饰器的工作原理，但有点啰嗦和绕弯。在下一节中，我们将探讨使用装饰器的更便捷方法。

## 装饰器语法糖

在计算机科学中，语法糖是指清晰、简洁的语法，它简化了语言，使其对人类使用更“甜美”。装饰器的语法糖是 @ 符号，它后面必须紧跟装饰器函数的名称。下一行必须是被包装的函数或类的定义语句，如下所示：

```
@decorator_func_name
def new_func():
    do something
```

在此示例中，decorator_func_name 代表装饰器函数，new_func() 是被包装的函数。类定义可以替代 def 语句。

为了了解其工作原理，让我们重新创建我们的求平方示例。使用箭头键在控制台中调出之前定义的 square_it_again() 函数。因为我们必须在定义要包装的函数之前调用装饰器，所以与前一个示例相比，我们必须以相反的顺序重写代码。

现在，添加装饰器并在下一行定义 square_it() 函数。请注意，使用 @ 符号时，使用装饰器函数名，不带括号：

```
In [7]: @square_it_again
...: def square_it(x):
...: return x**2
```

要使用装饰后的函数，只需调用它并传递一个数字：

```
In [8]: square_it(3)
Out[8]: 81
```

请注意，使用 @ 装饰器时，我们不需要像第 3 行那样使用 square 函数。

如果装饰器让你有点晕头转向，别担心。如果你能输入 @dataclass，你就可以使用 dataclasses。这个装饰器修改常规 Python 类，以便你可以使用更短、更甜美的语法来定义它们。

## 定义 Ship 类

为了了解 dataclasses 的优势，让我们先定义一个常规类，然后使用 dataclass 重复此练习。我们的目标是创建可在模拟网格上跟踪的通用船舶对象。对于每艘船，我们需要提供名称、分类（如“护卫舰”）、注册国家和位置。

### 将 Ship 定义为常规类

要定义名为 Ship 的常规类，在文本编辑器中输入以下内容，然后将其保存为 ship_tracker.py：

```python
class Ship:
    def __init__(self, name, classification, registry, location):
        self.name = name
        self.classification = classification
        self.registry = registry
        self.location = location
        self.obj_type = 'ship'
        self.obj_color = 'black'
```

这段代码与我们之前定义的 Frigate 类非常相似。不过，这次 __init__() 方法包含更多参数。基于此类实例化对象时，所有这些数据都需要作为参数传递。

请注意，我们被迫重复代码，将每个参数名（如 classification）重复三次：一次作为参数，两次在分配实例属性时。需要传递给方法的数据越多，这种冗余就越大。

除了传递给初始化方法的参数之外，Ship 类还包括两个表示对象类型和颜色的“固定”属性。这些属性使用等号赋值，与常规类一样。由于这些属性对于给定对象始终相同，因此无需将其作为参数传递。

现在，让我们实例化一个新的船舶对象。输入以下内容，保存文件并运行它：

```python
garcia = Ship('Garcia', 'frigate', 'USA', (20, 15))
print(garcia)
```

这在网格位置 (20, 15) 创建了一艘名为 garcia 的美国护卫舰。但是，当你打印该对象时，输出并不十分有用：

```
<__main__.Ship object at 0x0000021F5FF501F0>
```

这里的问题是，打印对象的信息需要定义额外的 dunder 方法，如 `__str__` 和 `__repr__`，它们返回对象的字符串表示，用于信息和调试目的。另一个有用的方法是 `__eq__`，它允许你比较类的实例。Python 中特殊方法的列表很长，但表 13-1 中列出了几个基本示例。

### 表 13-1：基本特殊方法

| 特殊方法 | 描述 |
|---|---|
| `__init__(self)` | 从类初始化对象时调用。 |
| `__del__(self)` | 销毁对象时调用。 |
| `__repr__(self)` | 返回可打印的字符串，供对象在调试中使用。 |
| `__str__(self)` | 返回一个字符串，用于美观地打印关于对象的有用信息。如果未实现，则使用 `__repr__`。 |
| `__eq__(self, other)` | 对两个对象执行等于 (==) 比较。 |

为你编写的每个类定义这些方法可能会成为一种负担，dataclasses 正是为此而生。Dataclasses 自动处理属性和 dunder 方法周围的冗余问题。

### 将 Ship 定义为 Dataclass

现在，让我们再次将 Ship 类定义为 dataclass。在名为 `ship_tracker_dc.py`（意为“ship tracker dataclass”）的新文件中执行此操作：

```python
from math import dist
from dataclasses import dataclass
```

```python
@dataclass
class Ship:
    name: str
    classification: str
    registry: str
    location: tuple
    obj_type = 'ship'
    obj_color = 'black'
```

首先导入 math 和 dataclass 模块。我们将使用 math 中的 dist 方法来计算船舶之间的距离，并使用 dataclass 来装饰我们的 Ship 类。要使用 dataclass，你需要 Python 3.8 或更高版本。

接下来，在 dataclass 前加上 @ 符号，使其成为一个装饰器。在下一行定义 Ship 类，以便装饰器知道它正在包装这个类。

通常，下一步是定义带有 self 和其他参数的 __init__() 方法，但 dataclasses 不需要这样做。初始化在幕后处理，消除了对这段代码的需求。不过，你仍然需要列出属性，但与之前相比冗余要少得多。

对于必须作为参数传递的每个属性，输入属性名，后跟冒号，再后跟类型提示。类型提示（或类型注解）告诉阅读你代码的人预期哪些数据类型。静态分析工具可以使用类型提示来检查代码中的错误。类型提示是在 PEP 484 (https://www.python.org/dev/peps/pep-0484/) 中引入的。

带有类型提示的类变量称为字段。@dataclass 装饰器检查类以查找字段。如果没有类型提示，该属性不会成为 dataclass 中的字段。在此示例中，Ship 类中的所有字段都使用字符串数据类型（str），location 除外，它使用元组（用于一对 x、y 坐标）。有关常见数据类型的提醒，请参见第 184 页的表 7-5。

> 注意 你可以将默认值与类型注解一起使用。例如，location: tuple = (0, 0) 会在创建对象时未指定坐标时，将新的 Ship 对象放置在 x = 0、y = 0 处。但是，使用默认参数时，所有后续参数都必须有默认值。

因为在创建新对象时不需要将 obj_type 和 obj_color 属性作为参数传递，所以我们使用等号而不是冒号来定义它们，并且没有类型提示。通过像在常规类中一样为它们赋值，每个 Ship 对象默认都会被指定为“ship”，并具有一个用于绘图的统一颜色属性。

Dataclasses 可以像常规类一样拥有方法。让我们定义一个计算两艘船之间欧几里得距离的方法。def 语句相对于类定义应缩进四个空格：

```python
def distance_to(self, other):
    distance = round(dist(self.location, other.location), 2)
    return str(distance) + ' ' + 'km'
```

distance_to() 方法将当前船舶对象和另一个船舶对象作为参数。然后它使用内置的 dist 方法获取它们之间的距离。此方法返回两点（x 和 y）之间的欧几里得距离，其中 x 和 y 是该点的坐标。距离作为 str 返回，因此我们可以包含对千米的引用。

现在，在全局作用域中且不带缩进，创建三个船舶对象，并传递以下信息：

```python
garcia = Ship('Garcia', 'frigate', 'USA', (20, 15))
ticonderoga = Ship('Ticonderoga', 'destroyer', 'USA', (5, 10))
kobayashi = Ship('Kobayashi', 'maru', 'Federation', (10, 22))
```





一旦你开始输入 Ship() 类的参数，Spyder 文本编辑器中应该就会出现一个窗口，提示你正确的输入内容（图 13-4）。

```
garcia = Ship('Garcia', 'frigate', 'USA', (20, 15))
ticonderoga = Ship()
Ship:name: str, classification: str, registry: str,
location: tuple
No documentation available
```

图 13-4：Spyder 文本编辑器弹出窗口，显示 Ship 类中参数的名称和数据类型。

因为你在 Python 中创建的类是合法的数据类型，它们的行为与内置数据类型相同。因此，当你创建船舶对象时，Spyder 编辑器将使用类型提示来指导你。在下一章中，我们将学习如何正确地为类编写文档，以便将图 13-4 中的“暂无文档”消息替换为类的一行摘要，例如“用于在网格上跟踪船舶的对象”。

值得指出的是，你不需要为参数使用正确的数据类型。因为 Python 是一种动态类型语言（参见第 7 章第 184 页），你可以将整数作为 classification 参数赋值，程序仍然会运行。下面是一个错误参数以灰色高亮显示的示例（不要将此添加到你的代码中）：

```
test = Ship('Test', 42, 'HMS', (15, 15))
```

> **注意**
> 尽管 Python 解释器会忽略类型提示，但你可以使用第三方静态类型检查工具，例如 Mypy（https://mypy.readthedocs.io/），在程序运行前分析代码并检查错误。

@dataclass 装饰器是一个代码生成器，它会在幕后自动添加方法。其中包括 __repr__ 方法。这意味着当你调用 print(garcia) 时，现在会获得有用的信息：

```
print(garcia)
Ship(name='Garcia', classification='frigate', registry='USA', location=(20, 15))
```

现在，让我们检查数据是否存在且方法正常工作。添加以下行并重新运行脚本：

```
ships = [garcia, ticonderoga, kobayashi]
for ship in ships:
    print(f"The ship ({ship.classification}) {ship.name} is visible.")
    print(f"The ship.name is a {ship.registry} {ship.obj_type}.")
    print(f"The {ship.name} is currently at grid position {ship.location}\n")
print(f"Garcia is {garcia.distance_to(kobayashi)} from the Kobayashi")
```

通过将船舶对象放入列表中，我们可以遍历列表，使用点号访问属性，并打印结果：

```
The frigate Garcia is visible.
Garcia is a USA ship.
The Garcia is currently at grid position (20, 15)

The destroyer Ticonderoga is visible.
Ticonderoga is a USA ship.
The Ticonderoga is currently at grid position (5, 10)

The maru Kobayashi is visible.
Kobayashi is a Federation ship.
The Kobayashi is currently at grid position (10, 22)

Garcia is 12.21 km from the Kobayashi
```

Ship 数据类让你能够实例化一个船舶对象，并在带有类型注解的字段中存储诸如船舶名称和位置等数据。通过减少冗余并自动生成所需的类方法（如 `__init__()` 和 `__repr__()`），`@dataclass` 装饰器让你能够编写更易于阅读和编写的代码。

> 注意 @classmethod 和 @staticmethod 装饰器让你在类中定义不与该类特定实例相关联的方法。这两种装饰器都不常用，通常可以用普通函数替代。不过，你应该了解它们的存在，因为它们在 OOP 教程中经常被提及，在某些情况下很有用。

## 使用 Ship 数据类进行绘图

为了更好地了解如何使用 OOP，让我们将此项目进一步推进，在网格上绘制我们的船舶对象。要绘制船舶，我们将使用 Matplotlib 绘图库。（我们将在书中后面部分更详细地介绍 Matplotlib。）要在基础环境中安装该库，请打开 Anaconda Prompt（Windows）或终端（macOS 或 Linux），并输入以下内容：

```
conda activate base
conda install matplotlib
```

如果出现提示，请输入 y。如果你已经安装了 Matplotlib，也不必担心，因为 Anaconda 会在需要时仅更新该包。

> 注意 如果你在 Spyder 中工作且不确定当前处于哪个 conda 环境，请在控制台中输入 conda info。这将显示活动环境及其路径。

在文本编辑器中，将你的 ship_tracker_dc.py 文件保存或复制到一个名为 ship_display.py 的新文件中，并按以下方式进行编辑：

```
from math import dist
from dataclasses import dataclass
import matplotlib.pyplot as plt
```

```
@dataclass
class Ship:
    name: str
    classification: str
    registry: str
    location: tuple
    obj_type = 'ship'
    obj_color = 'black'

    def distance_to(self, other):
        distance = round(dist(self.location, other.location), 2)
        return str(distance) + ' ' + 'km'
```

```
garcia = Ship('Garcia', 'frigate', 'USA', (20, 15))
ticonderoga = Ship('Ticonderoga', 'destroyer', 'USA', (5, 10))
kobayashi = Ship('Kobayashi', 'maru', 'Federation', (10, 22))
```

```
VISIBLE_SHIPS = [garcia, ticonderoga, kobayashi]
```

```
def plot_ship_dist(ship1, ship2):
    sep = ship1.distance_to(ship2)
    for ship in VISIBLE_SHIPS:
        plt.scatter(ship.location[0], ship.location[1],
                    marker='d',
                    color=ship.obj_color)
        plt.text(ship.location[0], ship.location[1], ship.name)
    plt.plot([ship1.location[0], ship2.location[0]],
             [ship1.location[1], ship2.location[1]],
             color='gray',
             linestyle='--')
    plt.text(ship2.location[0], ship2.location[1] - 2, sep, c='gray')
    plt.xlim(0, 30)
    plt.ylim(0, 30)
    plt.show()
```

```
plot_ship_dist(kobayashi, garcia)
```

首先添加一行来导入 Matplotlib。在实例化三个船舶对象后，将从某一行开始的其余代码替换掉。这一行将三个船舶对象的列表赋值给变量 VISIBLE_SHIPS，该变量表示你在模拟网格上可以看到的船舶。我们将其视为常量，因此采用全大写格式。

接下来，定义一个函数，用于计算两艘船舶（ship1 和 ship2）之间的距离并绘制所有可见船舶。在两艘船舶上调用 Ship 类的 distance_to() 方法，将结果赋值给名为 sep（分离距离）的变量，然后遍历 VISIBLE_SHIPS，将每艘船舶绘制在散点图中。为此，Matplotlib 需要船舶的 x 和 y 位置、标记样式（'d' 表示菱形）以及颜色（ship.obj_color 属性）。请注意，你可以在每个参数关联的逗号后换行，以便获得更易读的“堆叠”输入。

现在，使用 Matplotlib 的 plt.plot() 方法在用于距离测量的两艘船舶之间绘制一条虚线。该方法接受每艘船舶的 x-y 位置、颜色和线条样式。接着使用 plt.text() 方法向图表添加文本。将位置、sep 变量和颜色作为参数传递给它。

通过为图表设置 x 和 y 限制，然后调用 plt.show() 方法显示图表来完成该函数。回到全局作用域，调用该函数并将 kobayashi 和 garcia 船舶对象传递给它。保存并运行文件。你应该会看到图 13-5 所示的图表。

![](img/3b0a354c7b79ca72ad906e36596b24ff_403_0.png)

图 13-5：ship_display.py 程序的输出

将数据和方法捆绑到类中，会产生紧凑且直观的对象，你可以批量操作它们。得益于 OOP，我们可以轻松地在网格上生成和跟踪成千上万艘船舶。

## 使用字段和后初始化处理识别友敌

有时你会想要初始化一个依赖于另一个属性值的属性。由于该其他属性必须已存在，你需要在 __init__ 函数之外初始化第二个属性。幸运的是，Python 自带内置的 __post_init__ 函数，专门为此目的而设计。

让我们基于我们的战争游戏模拟来看一个示例。由于联盟会随时间变化，一艘注册于某个国家的船舶


可能会从盟友变成敌人。虽然 registry 属性是固定的，但其效忠对象不确定，你可能希望在初始化后评估其友敌状态。

要创建一个满足此需求的 Ship 数据类版本，在文本编辑器中输入以下内容，然后将其保存为 ship_allegiance_post_init.py。

```python
from dataclasses import dataclass, field

@dataclass
class Ship:
    name: str
    classification: str
    registry: str
    location: tuple
    obj_type = 'ship'
    obj_color = 'black'
    friendly: bool = field(init=False)

    def __post_init__(self):
        unfriendlies = ('IKS')
        self.friendly = self.registry not in unfriendlies
```

在此示例中，我们首先从 dataclasses 模块导入 dataclass 和 field。field 函数可帮助你更改数据类中属性的各种属性，例如为其提供默认值。

接下来，我们像在 ship_tracker_dc.py 程序中所做的那样初始化 Ship 类，只不过我们添加了一个名为 friendly 的新属性，其数据类型为布尔值，默认值为 False。请注意，我们通过调用 field 函数并使用关键字参数 init 来设置此默认值。

现在我们定义 __post_init__() 方法，以 self 作为参数。

然后，我们将一组不友好的注册表标识符分配给名为 unfriendlies 的变量。最后，通过检查当前对象的 self.registry 属性是否存在于 unfriendlies 元组中，向 self.friendly 属性分配 True 或 False。

让我们通过创建两艘船（一艘友好，一艘不友好）来测试一下。请注意，你不需要向 Ship 类传递 friendly 属性的参数；这是因为它使用默认值，并最终由 __post_init__() 方法决定：

```python
homer = Ship('Homer', 'tug', 'USA', (20, 9))
bortas = Ship('Bortas', 'D5', 'IKS', (15, 25))

print(homer)
print(bortas)
```

这将产生以下结果：

```python
Ship(name='Homer', classification='tug', registry='USA', location=(20, 9), friendly=True)
Ship(name='Bortas', classification='D5', registry='IKS', location=(15, 25), friendly=False)
```

你可能已经注意到，不需要显式调用 `__post_init__()` 方法。这是因为数据类生成的 `__init__()` 代码会在类中定义该方法时自动调用它。

**注意** 继承在数据类中与普通类的工作方式大致相同。需要注意的一点是，数据类以一种方式组合属性，这会阻止在子类包含无默认值属性时使用父类中带有默认值的属性。因此，你希望避免在将用作基类的类上设置字段默认值。

## 使用 __slots__ 优化数据类

如果你使用数据类来存储大量数据，或者预计要从单个类实例化数千到数百万个对象，则应考虑使用类变量 `__slots__`。此特殊属性通过减少内存消耗和访问属性所需的时间来优化类的性能。

普通类在名为 `__dict__` 的内部托管字典中存储实例属性。`__slots__` 变量使用由 C 编程语言实现的高效数组相关数据结构来存储它们。

以下是使用名为 Ship 的标准数据类的示例，接着是使用 `__slots__` 的 ShipSlots 数据类。在文本编辑器中输入此代码，并将其保存为 `ship_slots.py`：

```python
from dataclasses import dataclass

@dataclass
class Ship:
    name: str
    classification: str
    registry: str
    location: tuple

@dataclass
class ShipSlots:
    __slots__ = 'name', 'classification', 'registry', 'location'
    name: str
    classification: str
    registry: str
    location: tuple
```

两个类定义之间的唯一区别在于将属性名称元组分配给 `__slots__` 变量。此变量允许你明确说明预期对象具有哪些实例属性。现在，你不再拥有一个允许在对象创建后向对象添加属性的动态字典（`__dict__`），而是拥有一个静态结构，它为每个使用 `__slots__` 的对象节省了一个字典的开销。由于一次性初始化对象的所有属性被视为良好实践，因此使用 `__slots__` 无法动态添加属性并不一定是一件坏事。

不过，将 `__slots__` 与多重继承一起使用可能会变得棘手。同样，当通过类属性为实例变量提供默认值时，你也希望避免使用它。有关更多注意事项，请参阅 [官方文档](https://docs.python.org/3/reference/datamodel.html#slots) 和 [Stack Overflow 回答](https://stackoverflow.com/questions/472000/usage-of-slots/)。

## 创建类模块

在上一章中，我们使用模块来抽象代码。带有一个或多个类语句的程序也可以充当模块，让你无需在当前代码中定义类即可使用它们。

让我们通过使用上一节中制作的 ship_slots.py 程序来演示一个示例。在控制台中，首先导入 ship_slots 程序：

```
In [9]: import ship_slots as slots
```

现在你可以像在控制台中定义它们一样使用其类：

```
In [10]: garcia = slots.Ship('Garcia', 'frigate', 'USS', (10, 20))
```

```
In [11]: garcia
Out[11]: Ship(name='Garcia', classification='frigate', registry='USS',
 location=(10, 20))
```

如果你正在构建一个完整的战争游戏模拟，创建类模块将非常有用。你可以将各种舰船、舰队和显示类转换为模块化类库，然后在构建单个模拟时导入这些模块。这样，你就可以专注于当前模拟的代码，而无需遇到类语句的“杂乱”。

如果你忘记了类名或每个类接受的参数，只需开始实例化一个新对象。Spyder 将启动一个弹出窗口来提示你这些值（图 13-6 和 13-7）。

![](img/3b0a354c7b79ca72ad906e36596b24ff_406_0.png)

图 13-6：Spyder 弹出窗口，列出了 ship_slots 模块中的类

![](img/3b0a354c7b79ca72ad906e36596b24ff_407_0.png)

图 13-7：Spyder 弹出窗口，列出了 Ship 类使用的参数和数据类型

如果你使用普通类而不是数据类，这些提示将不那么详细。在下一章中，你将学习如何记录类，图 13-7 中的文档注释将很有用。

## 测试你的知识

- 6. super() 内置函数消除了对以下内容的需求：
  - a. 为每个实例属性指定适当的数据类型
  - b. 适用于每个类实例的类属性
  - c. 调用方法时显式调用基类名
  - d. 一个初始化（__init__()）方法

- 7. 数据类是为以下情况设计的：
  - a. 大量接受大量参数的方法
  - b. 属性多但方法少的类
  - c. 接受大量参数的初始化方法
  - d. a 和 b
  - e. b 和 c

- 8. 装饰器的“语法糖”符号是：
  - a. #
  - b. @
  - c. **
  - d. //

- 9. 判断正误：类型提示指定了应与属性一起使用的数据类型。

- 10. 后初始化处理用于：
  - a. 替换类定义中的 __init__() 方法
  - b. 在 __init__() 方法之外初始化属性
  - c. 优化大型数据集的内存使用
  - d. 优化创建许多对象时的处理速度

- 11. 类变量 __slots__ 通过以下方式减少内存占用：
  - a. 替换通常用于存储实例属性的 __dict__ 字典
  - b. 在幕后实现 C
  - c. 使用动态字典而非静态数据结构
  - d. a 和 b
  - e. b 和 c

- 12. 编辑 ship_display.py 程序，使其将 Garcia 移动到网格中，同时持续更新到 Kobayashi 的距离（提示：你需要一个 for 循环）。

## 总结

面向对象编程可以帮助你在减少代码冗余的同时组织代码。类允许你将相关数据以及作用于该数据的函数组合成新的自定义数据类型。

在 OOP 中，函数称为方法。使用类语句定义类时，你会将相关元素耦合在一起，以便数据与方法之间的关系清晰明确，并且适当的方法用于适当的数据。因此，当你拥有多种数据、每种数据对应多个函数，并且代码库日益复杂时，你会希望考虑使用类。

类充当创建对象（也称为类的实例）的模板或工厂。你通过使用函数表示法调用类名来创建对象。与普通函数一样，这种做法会引入新的局部名称作用域，类语句中分配的所有名称都会生成由类的所有实例共享的对象属性。属性存储数据，每个对象的属性可能会随时间变化，以反映对象状态的变化。

类可以从其他类继承属性和方法，从而让你重用代码。在这种情况下，新类是子类或派生类，而预先存在的类是父类或基类。继承的属性和方法可以在子类中被覆盖，以修改或增强继承的行为。使用 super() 函数，你可以在子类中修改了原始方法的情况下，从基类调用原始方法。由于 Python 允许类从多个父类继承，这可能会导致难以理解的复杂代码。

装饰器是修改另一个函数行为而不永久更改被修改函数的函数。它们还可以帮助你避免重复代码。@dataclass 类装饰器装饰


class 语句并使其更加简洁。虽然 dataclasses 是为主要存储数据的类设计的，但它们仍可用作常规类。然而，一个缺点是，与常规类相比，在 dataclasses 中使用多重继承可能更加困难。

__slots__ 类变量可优化内存使用和属性访问速度。然而，它也带来一些限制，包括但不限于初始化后无法动态创建属性，以及使用多重继承时复杂度增加。

您可以将相关的类语句组合并保存为 Python 文件。这些类库随后可以作为模块在其他程序中导入。像 Spyder 这样的 IDE 会提示用户正确的类名、参数、方法和文档，从而无需查看所有类定义代码。

OOP 远不止我们在此所涵盖的内容；毕竟，这是一个庞大的领域。如果您认为自己的项目会从 OOP 中受益，并希望进一步探讨该主题，可以在以下网址找到官方 Python 类教程 https://docs.python.org/3/tutorial/classes.html、官方 dataclass 文档 https://docs.python.org/3/library/dataclasses.html，以及 PEP 557 dataclass 增强提案 https://www.python.org/dev/peps/pep-0557/。

# 14
# 记录您的工作

![](img/3b0a354c7b79ca72ad906e36596b24ff_410_0.png)

Python 以其代码的可读性而闻名，但这种可读性只能帮助您走这么远。为了与他人协作，并提醒自己当初为何这样做，您需要依赖自然的人类语言来传递信息、尽可能清晰地表达意思，或解释程序的目的。Python 通过注释和文档字符串实现这一点。

注释是计算机程序中不可执行的注释。文档字符串（docstring，documentation string 的缩写）是一种未分配给任何变量的多行字符串，用于为 Python 模块、类、方法和函数添加文档。注释和文档字符串共同构成了代码文档。

良好的文档能让您的意图清晰明了，并为未来的用户（包括您自己）节省时间和精力。没有必要对部分代码进行逆向工程，或浪费时间去理解晦涩的参数或缺乏上下文的数字。

适当的文档还可能包括编程过程中吸取的教训，并能标记潜在问题，例如跨操作系统工作时遇到的问题。这些内容能让您传递宝贵知识，并让其他人免于自行发现和处理这些问题。

鉴于控制台中生成的代码通常是临时的，您只需记录 *持久性* 程序，例如在文本编辑器或 Jupyter Notebook 中生成的程序。这类文件会保存到磁盘并被重复使用，有时是几个月后，因此记录任何不明显的意图和假设非常重要。

### 注释

注释是您添加到代码中的备注，用于提醒自己当时在做什么、解释新代码块的目的、标记待办事项，以及暂时“关闭”您不想运行的代码。当其他人需要理解和修改您的工作时，它们尤其有帮助。

注释以井号（#）符号开头，这会告诉 Python 忽略（不执行）同一行上其余的代码。示例如下：

```
#### Step 1: Crop image to 50x50 pixels.
```

在控制台和文本编辑器中，注释的显示颜色与常规代码不同。如果您使用的是“Spyder”语法高亮主题（请参见第 64 页的“配置 Spyder 界面”），注释将显示为灰色，而文档字符串将显示为绿色。

注释可以出现在单行上、跨越多行，或嵌入在一行代码中。后者称为 *行内注释*。

与变量名一样，注释应尽可能简洁，并且需要经过多次迭代才能写好。如果注释太长或太多，它们会变得令人分心，用户可能会忽略它们。如果注释太短且晦涩，其目的就白费了。如果注释缺失，用户可能最终会浪费时间去解读代码。而那个用户可能就是您！

当然，您始终希望避免粗鲁的注释：

```
#### Added this to fix Steve's stupid mistake.
```

这样的注释会冒犯他人，不利于团队合作，并让您显得不专业。

另一个注释错误是违反 DRY（不要重复自己）原则，对已经可读且明确的代码进行赘述。以下是一个冗余注释的示例，它没有增加任何价值，反而制造了视觉噪音：

```
force = mass * acceleration # multiply mass variable by acceleration variable.
```

以下注释不言而喻，没有增加太多价值，反而使代码变得杂乱，因为代码本身很容易理解：

```
#### As Step 1, enter the mass of the object.
mass = 549
#### As Step 2, enter the acceleration of the object.
acceleration = 42
#### As Step 3, calculate Force.
force = mass * acceleration
```

下面这条晦涩的行内注释可能本意是作为临时提醒，但程序员忘记删除它，因此它现在增加的是困惑而非清晰度。

```
acceleration = 42 # Intermediate for now.
```

同样，与代码相矛盾的注释比没有注释更糟糕。因此，您应该保持注释与时俱进，并处理任何代码更改。在实践中这很难做到，这是将注释数量限制在严格必要范围内的一个好理由。

您可以在 https://pep8.org/ 的 Python PEP8 风格指南中找到官方的 Python 注释准则。以下各节将对其中大部分内容进行总结。

### 单行注释

注释通常会占据一行并总结随后的代码，如下所示：

```
#### Use Cartesian product to generate permutations with repetition.
for perm in product([0, 1, 2, 3, 4, 5, 6, 7, 8, 9], repeat=len(combo)):
```

由于用户可能不熟悉内置 itertools 模块中的 product 函数，该注释省去了他们查找的麻烦。

编写单行注释时，应在井号后插入一个空格，并使用带句号的完整句子。如果注释包含多个句子，每个句号后应跟两个空格。除非第一个单词是以小写字母开头的标识符，否则注释应以大写字母开头。

此外，所有注释都应与其所涉及的代码保持相同的缩进级别。例如，因为物质无法达到或超过光速（c），下面的注释解释了将速度变量重新赋值为光速减 0.000001 的目的：

```
if velocity > c:
    # Don't let the ship reach light speed.
    velocity = C - 0.000001
```

由于引用的变量赋值发生在 if 语句块内，因此注释缩进四个空格。

### 多行注释

跨越多行的注释称为 *多行注释* 或 *块注释*。Python 没有针对多行注释的官方语法。一种处理方法是将它们视为一系列以井号开头的单行注释，如下所示：

```
#### This is a really long-winded comment that probably should be
#### shortened or left off or broken up and inserted before various
#### bits of code or in a docstring somewhere.
```

这种方法的缺点是可读性稍差。另一种方法是使用带三引号的多行字符串。之所以可行，是因为 Python 会忽略未分配给变量的字符串。它也更易读：

```
"""
This is a really long-winded comment that probably should be
shortened or left off or broken up and inserted before various
bits of code or in a docstring somewhere.
"""
```

您还可以将三引号与注释放在同一行上，如下所示：

```
"""This is a really long-winded comment that probably should be
shortened or left off or broken up and inserted before various
bits of code or in a docstring somewhere."""
```

如果块注释包含多个段落，请使用空行分隔段落。

块注释会打断代码的连续性，应仅在特殊情况下使用。这些情况包括记录重要的经验教训、添加许可和版权信息，以及插入临时提醒，例如待办事项列表、FIX ME 标记和警告。

### 行内注释

行内注释出现在语句末尾。常见用途是指定度量单位，如下所示：

```
C = 299_792_458 # Speed of light in a vacuum in meters per second.
```

通过在注释中指定值的单位，而不是将该单位包含在变量名中，我们能够使用更简洁的变量名。

行内注释应与代码之间至少留出两个空格，且 # 后应跟一个空格。如果注释无法与代码放在同一行，请改用语句上方的单行或多行注释。





内联注释会分散注意力，应谨慎使用。它们绝不应陈述显而易见的事，而应增加清晰度。例如，有些函数和方法带有非直观的参数值，比如内置 turtle 模块的 screen() 方法，它用于设置绘图窗口。通常，你传入想要的窗口大小（以像素为单位），例如 width=800, height=900，但若要使用整个屏幕，只需传入 1。内联注释可以使这一点变得清晰：

```
screen.setup(width=1.0, height=1.0) # For fullscreen view.
```

内联注释也可以为变量赋值提供上下文：

```
apogee = 25_500 # Highest point in the orbit.
```

或者，内联注释可以提供格式化提示：

```
url1 = https://www.python.org/ # Cut and paste from website address.
```

在此处，注释为用户定义函数中的参数增加了清晰度：

```
trajectory = rocket(dx=25, dy=-100) # Negative y moves down the screen.
```

你可能会想使用远超实际需要的内联注释。在大多数情况下，可以通过使用清晰的对象名称来避免或尽量减少它们。

## 将代码注释掉

因为 Python 会忽略注释，你可以使用 # 符号来阻止某些代码的执行。这可以帮助你通过打开和关闭代码部分来测试和调试代码。

例如，你可能希望程序输出大量信息，但在开发过程中，这些输出会减慢代码速度并遮挡你想要看到的其他输出。在处理代码时，你可以通过将这些行转换为注释来注释掉它们，如下所示：

```
#### print(key_used)
#### print(ciphertext)
#### print(plaintext)
#### print('Program complete.')
```

为方便起见，你可以使用键盘快捷键来高亮并注释掉代码块。在 Spyder 中，你可以通过点击顶部工具栏的 File ▶ Edit 来查看系统的快捷键。例如，在 Windows 中，你可以使用 CTRL-/ 来切换代码的开启和关闭。要注释掉包含说明性注释的代码块，请使用 CTRL-4 注释掉该块，并使用 CTRL-1 将其恢复。

## 测试你的知识

- 1. 内联注释的井号前应有多少个空格？
  - a. 1
  - b. 2
  - c. 0
  - d. 内联注释应使用三引号

- 2. 判断正误：如果使用三引号，多行注释会更易读。

- 3. 在 Python 中，井号（#）表示以下哪项：
  - a. 注释
  - b. 数字
  - c. 不可执行的代码行
  - d. 磅重量

- 4. 使用内联注释的良好替代方案是：
  - a. 多行文档字符串
  - b. 单行注释
  - c. 良好的命名约定
  - d. 谨慎使用常量

## 文档字符串

文档字符串是出现在模块、函数、类或方法定义中的第一条语句的三引号字符串字面量。由于这种位置和三引号的使用，各种帮助工具可以发现并显示文档字符串。

文档字符串通常由一行摘要后跟更详细的描述组成。

```
"""
A one-line summary.
"""
More info such as:
function summaries
method summaries
attribute summaries
exceptions raised
and so on
"""
```

由于摘要行可被自动索引工具使用，它应占一行，并与文档字符串的其余部分用空行分隔。摘要行可以与开头引号在同一行，也可以在下一行。除非整个文档字符串能放在单行上，否则你应将结束引号单独放在一行。文档字符串应缩进到与其第一行引号相同的级别。

当文档字符串设置正确时，你可以使用特殊的 `__doc__` 属性来访问它们。要查看我们在第 12 章中使用的 pickle 模块的示例，请在控制台中输入以下内容：

```
In [1]: import pickle
```

```
In [2]: print(pickle.__doc__)
```

这将显示模块的文档字符串：

```
Create portable serialized representations of Python objects.

See module copyreg for a mechanism for registering custom picklers.
See module pickletools source for extensive comments.

Classes:
Pickler
Unpickler

Functions:
dump(object, file)
dumps(object) -> string
load(file) -> object
loads(string) -> object

Misc variables:
__version__
format_version
compatible_formats
```

你也可以在 Spyder 的帮助窗格中看到这一点，方法是在对象框中键入 `pickle`（图 14-1）。

![](img/3b0a354c7b79ca72ad906e36596b24ff_416_0.png)

图 14-1：在 Spyder 的帮助窗格中显示的 pickle 模块文档字符串

对于简单的函数或方法，文档字符串可以完全由一行摘要组成。尽管此摘要不跨多行，你仍应使用三引号，如下所示：

```
"""Accept number as n and return cube of n."""
```

这大约是文档字符串能做到的最简洁形式，但对于简单函数和你为自己定义的函数来说已经足够。但是，如果你计划处理企业级代码或为开源项目做贡献，你将希望遵循 PEP 257 中的说明，该文档涵盖了文档字符串约定（https://www.python.org/dev/peps/pep-0257/）。其中一些情况可能相当复杂，文档字符串可能长达数屏。

在接下来的章节中，我们将探讨适合单独工作或紧密协作的科学家和工程师的文档字符串约定。在这些情况下，用户更多是应用代码而非修改它，简单的文档字符串应能满足他们的需求。

## 记录模块

模块的文档字符串应放在模块顶部，位于任何 import 语句之上。第一行应描述模块的用途。文档字符串的其余部分通常应列出模块导出的类、异常、函数和任何其他对象，并为每个对象提供一行摘要。这些摘要提供的细节少于对象自身文档字符串中的摘要行也是可以的。

以下是 pickle 模块在实际代码中的文档字符串示例：

```
"""Create portable serialized representations of Python objects."""
```

请参阅模块 copyreg 以了解注册自定义 pickler 的机制。

请参阅模块 pickletools 源代码以查看详尽的注释。

### 类：

- Pickler
- Unpickler

### 函数：

- dump(object, file)
- dumps(object) -> string
- load(file) -> object
- loads(string) -> object

### 杂项变量：

- __version__
- format_version
- compatible_formats

随着模块变得更大、更复杂，其文档字符串可能变得相当技术化。这使得初学者和非开发人员既难以编写也难以阅读。为自己或近期团队编写的程序，更简单的摘要可能更合适。以下是我们在第 11 章中编写的 `mymath.py` 模块的友好模块文档字符串（加粗）：

```
"""
Functions to solve the quadratic equation and get the volume of a sphere.

Functions:
quad(a, b, c) -> soln1, soln2
sphere_vol(radius) -> volume rounded to 2 decimal places
"""
import math

def quad(a, b, c):
    x1 = (-b - (b**2 - 4 * a * c)**0.5) / (2 * a)
    x2 = (-b + (b**2 - 4 * a * c)**0.5) / (2 * a)
    return x1, x2

def sphere_vol(r):
    vol = (4 / 3) * math.pi * r**3
    return round(vol, 2)
```

你可以使用 `__doc__` 获取此文档：

```
In [3]: import my_math

In [4]: print(my_math.__doc__)
```

```
Functions to solve the quadratic equation and get the volume of a sphere.

Functions:
quad(a, b, c) -> soln1, soln2
sphere_vol(radius) -> volume rounded to 2 decimal places
```

同样，内置的 `help()` 函数可以检索此文档字符串，并提供更多信息，包括文件位置：

```
In [5]: help(my_math)
```

```
Help on module my_math:

NAME

my_math - Functions to solve the quadratic equation and get the volume of a sphere.

DESCRIPTION

Functions:

quad(a, b, c) -> soln1, soln2
sphere_vol(radius) -> volume rounded to 2 decimal places
```





```
FUNCTIONS
quad(a, b, c)
sphere_vol(r)
FILE
C:\Users\hanna\spyder_proj_w_env\code\my_math.py
```

这个文档字符串为用户提供了 `my_math` 模块的良好概览。不用担心函数描述有些简略。如你在后面的章节中将看到，函数有自己的文档字符串，你可以在其中详细说明函数的用途、参数、输出等等。

## 记录类

类的文档字符串应遵循与模块级文档字符串相同的模式。它应总结类的行为并列出公共方法和实例变量。任何子类、构造函数和方法都应有自己的文档字符串。你应在记录类的所有文档字符串之后插入一个空行。

以下是 Starship 类的文档字符串示例：

```
class Starship:
"""
A class to represent a starship.
---
Attributes
---
name : str
    name of the ship
torpedoes : int
    number of photon torpedoes
phasers : int
    number of phaser banks
crew : int
    number of crew members
Methods
---
info():
    Print the ship's attributes.

fire_all():
    Return the sum of the weapon attributes as an integer.
"""
```

这个文档字符串很简单，但这没关系，因为文档字符串的主要用途之一是在使用类时提供动态提示（参见图 13-4）。因此，你希望尽可能简洁地呈现信息。

在这种情况下，我们以一行摘要开头，然后列出属性。此列表包括属性名称、其数据类型和简要描述。接下来，我们列出类方法及其各自的一行摘要。

## 记录函数和方法

函数或方法的文档字符串应总结其行为，并记录其参数、返回值、副作用以及引发的任何异常或调用时限制（如适用）。你应指明可选参数和关键字参数。

一般来说，如果你的函数或方法不接受参数且返回单个值，一行摘要应提供足够的文档。此摘要应使用祈使语气；换句话说，使用“Return”而不是“Returns”。

```
def warning():
    """Print structural integrity warning message."""
    print("She canna take it Cap'n! She's gonna blow!")
```

以下是一个更长的文档字符串，用于接受两个单词的函数，如果单词是变位词（由相同字母以不同顺序组成），则返回 True，否则返回 False。它提供了关于函数参数和返回值的信息：

```
def is_anagram(word1, word2):
    """Check if two strings are anagrams and return a Boolean.

    Arguments:
    word1: a string
    word2: a string

    Returns:
    Boolean
    """
    return sorted(word1.lower()) == sorted(word2.lower())

print(is_anagram('forest', 'softer'))
```

以下是此代码的输出。因为“softer”是“forest”的变位词，比较返回 True：

```
In [6]: runfile('C:/Users/hanna/oop/junk.py', wdir='C:/Users/hanna/oop')
True
```

如果函数的参数有默认值，你应该提及它们。以下是使用 tax_rate 参数的示例：

```
def calc_taxes(taxable_income, tax_rate=0.24):
    """
Calculate Federal taxes based on taxable income and rate.

Args:
    taxable_income: int      Income after qualified deductions.
    tax_rate: float          Federal tax rate as decimal value.
                             Defaults to 24% tax bracket.

Returns: int
    Federal taxes owed.
"""
```

## 使用 doctest 保持文档字符串更新

更新程序时很容易忘记编辑相关的文档字符串。借助 doctest 内置模块，你可以在文档字符串中嵌入用法示例，以检查代码与其文档之间是否存在偏差。

doctest 模块会搜索看起来像交互式 Python 会话的文本片段，然后执行这些会话以验证它们是否完全按所示工作。让我们看一个简单的函数，它接收星舰的曲线因子值并将其调整到可接受的操作范围内。粗体高亮的代码表示嵌入的测试用例：

```
def warp(factor):
    """Return input warp factor adjusted to allowable values.

    Args:
        factor: int      warp factor

    Returns: int
        warp factor adjusted to operating limits

    Raise: ValueError
        value value must be float or integer

>>> warp(5)
5
>>> warp(3.5)
3
>>> warp(12)
10
>>> warp(-4)
0
>>> warp(0)
0
>>> warp('ten')
Traceback (most recent call last):
  -
ValueError: factor must be a number
...
if isinstance(factor, (int, float)):
    speed = int(factor)
    if speed < 0:
        speed = 0
    elif speed > 10:
        speed = 10
    return speed
else:
    raise ValueError("factor must be a number")

if __name__ == "__main__":
    import doctest
    doctest.testmod()
```

测试用例检查可接受和不可接受的值。不可接受的值是那些无法通过比较语句的值，例如 12 和 -4。

你可以用多种方式运行 doctest。一种方法是在文本编辑器中按 F5 运行脚本。另一种方法是打开控制台，导入 doctest 模块和你的自定义模块（不带 .py 扩展名），并调用 testmod() 方法，如下所示：

```
In [7]: import doctest
In [8]: import set_warp

In [9]: doctest.testmod(set_warp)
Out[9]: TestResults(failed=0, attempted=6)
```

由于没有测试失败，你得到了测试结果的缩写摘要。如果你返回文档字符串并将 warp(-4) 的预期结果从 0 编辑为 4，那么在重新运行该方法时你会看到以下输出（请先保存脚本）：

```
In [10]: doctest.testmod(set_warp)
**********************************************************************
File "C:\\Users\\hanna\\...\\file_play\\set_warp.py", line 21, in set_warp.warp
Failed example:
    warp(-4)
Expected:
    4
Got:
    0
**********************************************************************
1 items had failures:
   1 of   6 in set_warp.warp
***Test Failed*** 1 failures.
Out[10]: TestResults(failed=1, attempted=6)
```

要打印 doctest 模块尝试的内容、它期望的内容以及它发现的内容的详细日志，请将 verbose=True 传递给 testmod()。以下是无失败情况的结果：

```
In [11]: doctest.testmod(set_warp, verbose=True)
Trying:
warp(5)
Expecting:
ok
5
Trying:
warp(3.5)
Expecting:
3
ok
Trying:
warp(12)
Expecting:
10
ok
Trying:
warp(-4)
Expecting:
0
ok
Trying:
warp(0)
Expecting:
0
ok
Trying:
warp('ten')
Expecting:
Traceback (most recent call last):
...
ValueError: factor must be a number
ok
1 items had no tests:
set_warp
1 items passed all tests:
6 tests in set_warp.warp
6 tests in 2 items.
6 passed and 0 failed.
Test passed.
```

你也可以从 Anaconda 提示符或终端运行 doctest，只需导航到存放 Python 文件的目录，然后使用 `-v` 开关（用于详细模式）运行以下命令：

```
python _your_file_name.py -v
```

若要获得简单摘要，请省略 `-v` 开关。

除了检查模块的文档字符串是否最新外，你还可以使用 doctest 验证测试文件或测试对象中的交互式示例是否按预期工作。这被称为回归测试，可确保先前开发和测试过的软件在更改后仍能正常运行。

你还可以使用 doctest 为软件包编写教程文档，并大量配备输入-输出示例。要了解更多信息，请访问 [Python doctest 文档](https://docs.python.org/3/library/doctest.html)。

## 在 Spyder 代码分析窗格中检查文档字符串

你可以使用 Spyder IDE 检查你的文档字符串是否符合既定准则。结果将显示在代码分析窗格中（该窗格在第 4 章第 85 页介绍过），以及文本编辑器本身中。

## 设置 Spyder 首选项

要设置 Spyder 以检查文档字符串，请在顶部工具栏上单击 工具 ▶ 首选项。在 首选项 窗口中，单击 完成和代码检查。然后，选择 文档字符串样式 选项卡。你应该会看到图 14-2 所示的窗口。确保选中 启用文档字符串样式代码检查 复选框。

![](img/3b0a354c7b79ca72ad906e36596b24ff_424_0.png)

图 14-2：Spyder 的文档字符串样式窗口

用于选择文档字符串代码检查规范的下拉菜单提供三个选项：PEP 257、NumPy 和 Custom。如前所述，PEP 257 是 Python 的官方文档字符串指南，因此我们将在此使用它。

除了 PEP 257 之外，科学界的一些成员使用 NumPy 文档字符串标准（[NumPy 文档字符串标准安装指南](https://numpydoc.readthedocs.io/en/latest/install.html)）。你可以在 [Sphinxcontrib-Napoleon 示例](https://sphinxcontrib-napoleon.readthedocs.io/en/latest/example_numpy.html) 中找到此样式的示例。

你还可以根据 [错误代码](http://www.pydocstyle.org/en/stable/error_codes.html) 选择显示或忽略某些错误。





除了 PEP 257 和 NumPy 之外，还有其他你可以遵循的 docstring 格式。Google 有自己的格式和一份优秀的风格指南（https://google.github.io/styleguide/pyguide.html）。你可以在 https://sphinxcontrib-napoleon.readthedocs.io/en/latest/example-google.html 查看这种风格的示例。此外，reStructuredText 是一种流行的格式，主要与名为 Sphinx 的工具配合使用。Sphinx 使用 docstrings 为 Python 项目生成 HTML 和 PDF 等格式的文档。如果你曾经读过 Python 模块的文档（https://readthedocs.org/），那么你就见识过 Sphinx 的实际效果。

## 运行分析

要了解在 Spyder 中检查 docstring 的实际操作，让我们编写一些 docstring 有问题的代码。打开文本编辑器，输入以下内容，并将其保存为 test_docs.py（你可以在上一章的 00f Spyder 项目中或其他任何地方执行此操作）：

```
class Volcano():
    'A volcano object'
    def __init__(self, name, classification, active):
        """sdfs"""
        self.name = name
        self.classification = classification
        self.active = active

    def erupt(self):
        'lsjlj'
        if self.classification == 'stratovolcano' and self.active is True:
            print("\nRUMBLE!\n")

    def pyroclastic_cloud(self):
        if self.classification == 'stratovolcano' and self.active is True:
            print("\nWHOOSH!\n")

mountain = Volcano('Krakatoa', 'stratovolcano', True)
mountain.erupt()
mountain.pyroclastic_cloud()
```

希望你已经注意到这里的几个文档错误，但如果没有，也不要灰心。Spyder 会为你找到并标记这些问题。首先，在顶部工具栏上单击 Source。这将显示图 14-5 中所示的菜单。

![](img/3b0a354c7b79ca72ad906e36596b24ff_426_0.png)

### 图 14-3：Spyder 顶部工具栏的 Source 菜单

确保选中 Show docstring style warnings 复选框，然后在菜单底部单击 Run code analysis 选项（或按 F8 快捷键）。代码分析窗格应该出现（图 14-4）。

![](img/3b0a354c7b79ca72ad906e36596b24ff_426_1.png)

### 图 14-4：包含与 docstring 相关消息的代码分析窗格

单击 Convention 标题旁边的右向箭头（>）符号，以展开代码和 docstring 的样式消息。在 test_doc.py 示例中，我们缺少两个推荐的 docstring：一个用于整个程序，称为模块 docstring，另一个用于 pyroclastic_cloud 方法。

代码分析窗格中的消息来自代码 linting 工具，对 docstring 的粒度不足。要查看特定的文档错误，请将光标悬停在文本编辑器行号左侧的橙色三角形上（图 14-5）。你将看到多个错误代码及其描述。

![](img/3b0a354c7b79ca72ad906e36596b24ff_427_0.png)

### 图 14-5：第 1 行的代码分析消息

关于缺少模块 docstring 的消息会重复出现，但与代码分析窗格中的错误代码不同。然后，对于 Volcano 类定义，会有消息标记缺少空行、引号使用不正确以及 docstring 末尾需要句点。如果你将光标悬停在第 3 行三角形上（该三角形指 __init__() 方法），你将看到一个显示类似错误的窗口（图 14-6）。

![](img/3b0a354c7b79ca72ad906e36596b24ff_427_1.png)

### 图 14-6：第 3 行的代码分析消息

请注意，该工具检查的是摘要描述的 *存在*，而不是评估描述的 *内容*。像 """sfdsd""" 这样毫无意义的摘要也能通过测试。Spyder 的代码分析工具是确保你的代码及其文档符合 Python 社区标准的绝佳方式。

## 测试你的知识

- 5. 以下哪些可以帮助你访问 docstring？
  - a. __doc__ 特殊属性
  - b. help()
  - c. Spyder 帮助窗格
  - d. 以上全部

- 6. 导入内置 `itertools` 模块并获取其 product() 方法的帮助。

- 7. 哪些 Python 增强提案提供了代码文档指南？
  - a. PEP 248
  - b. PEP 8
  - c. PEP 549
  - d. PEP 257

- 8. 以下哪些使 docstring 对自动帮助工具可访问？
  - a. 使用三引号
  - b. 描述输入和输出数据类型
  - c. 它紧跟在 def 语句之后
  - d. 最后一个三引号后跟一个空格

- 9. Spyder 的代码分析工具可以检查你的 docstring 是否符合：
  - a. PEP 8 规范
  - b. PEP 257 和 Google 规范
  - c. PEP 8 和 Google 规范
  - d. PEP 257 和 NumPy 规范

- 10. 为第 13 章 `ships.py` 程序中定义的 Frigate 类编写一个 docstring。

## 总结

良好的文档可以最大限度地提高代码的可用性及其随时间的可维护性。在 Python 社区中，编写良好的代码等同于文档完善的代码。注释和 docstring 允许你向程序中添加人类语言，以填补关于其目的、含义和可用性的任何解释性空白。

注释代表不可执行的注释，用于标注代码或暂时注释掉行以防止其运行。你应该谨慎使用注释来解释意图、记录重要的编程经验教训、提供警告、包含许可证和版权数据等法律信息、指定单位等等。大多数注释占一行，或放置在行内，并以 # 符号开头。多行注释可以使用三引号以提高可读性。

Docstring 是特殊的三引号字符串，出现在模块顶部或紧跟在 class 或 def 语句之后。它们为用户提供代码功能及其使用方法的概述，并且你可以使用自动帮助工具访问它们。你应该为每个模块、类、方法和函数使用 docstring，并且这些 docstring 应随着代码的变化保持最新。

各种工具可以帮助你检查 docstring 是否最新且格式正确。使用内置的 doctest 模块，你可以在 docstring 中嵌入可测试的用例。这些用例让你检查代码更新是否更改了预期行为。它们还可以为新用户提供示例用例。Spyder IDE 包含一个工具，用于根据 PEP 257 和 NumPy 指南检查你的 docstring。结果显示在代码分析窗格中，以及文本编辑器边缘的问题行旁边。

# 第三部分

### Anaconda 生态系统

Python 科学生态系统非常强大，这意味着它尝试以多种方式满足相同的需求。正如本书介绍中所讨论的，这可能会导致用户面对一个令人眼花缭乱的包和工具迷宫。通过 conda 和 conda-forge 可用的成千上万个 Python 包，很容易让人感到不知所措。

幸运的是，只有少数几个包被认为对科学工作至关重要。这些库构成了科学研究的基本 Python 生态系统，并在图 III-1 中显示（还有一些重叠的、辅助的和竞争的库，例如 PyCharm 和 Spyder 是通过 Anaconda 提供的类似编程工具）。

这个生态系统的核心是 Python。在图 III-1 中，最外层，Anaconda 围绕 Python 和其他库及工具盘绕，以帮助你高效地使用它们。在 Python 和 Anaconda 之间有几个环或层，旨在传达某些库是建立在其他库之上的。

最外层的两个环包含帮助你编写代码、运行代码和查看输出的工具。这些包括（现在已经熟悉的）Jupyter Qt 控制台、Jupyter Notebook、Spyder 和 JupyterLab。

最内层的三个环包含通过 Anaconda 提供的许多科学和绘图库中的一些。我们将在第三部分快速了解其中许多，以便你了解它们的作用、为什么需要它们，以及如何在重叠或竞争的版本之间进行选择。在第四部分，我们将对其中一些更重要的库进行更深入——但并非全面——的深入探讨。





![](img/3b0a354c7b79ca72ad906e36596b24ff_431_0.png)

- NumPy
- 数值 Python
- 多维数组
- 线性代数
- 矩阵运算

- pandas, SciPy, scikit-learn,
- scikit-image, OpenCV,
- PyMV, NLTK, spaCy,
- PyTorch, TensorFlow
- 数据分析
- 机器学习
- 统计学
- 计算机视觉
- 符号计算
- 自然语言处理
- 以及更多

- Matplotlib, seaborn,
- Plotly, Bokeh, Mayavi
- 演示质量绘图
- 仪表盘

- IPython
- Qt 控制台
- Jupyter Notebook

- Spyder, PyCharm, JupyterLab
- 集成开发环境 (IDE)

图 III-1: 科学研究的基本 Python 生态系统（根据 https://indranilsinharoy.com/, 2013）

# 15 科学库

![](img/3b0a354c7b79ca72ad906e36596b24ff_432_0.png)

本章将介绍用于数学、数据分析、机器学习、深度学习、计算机视觉、语言处理、网页抓取和并行处理的核心 Python 库的高级摘要（表 15-1）。我们还将介绍在竞争产品中进行选择的一些准则。在后续章节中，我们将深入探讨其中几个库的功能，并将其应用于实际应用中。

表 15-1 将这些库组织为子类别，列出它们的网站，并对每个库提供简要描述。由于这些库很受欢迎，在许多情况下已经比较成熟，您应该能够轻松在网上和书店中找到每个库的额外指导。

## 表 15-1: Python 关键科学库

| Task | Library | Description | Website |
|---|---|---|---|
| 数学和数据分析 | NumPy | 用于数组的数值计算工具 | https://numpy.org/ |
| 数学和数据分析 | SciPy 库 | 友好且高效的数值例程 | https://www.scipy.org/ |
| 数学和数据分析 | SymPy | 符号数学/计算机代数工具 | https://www.sympy.org/ |
| 数学和数据分析 | Pandas | 数据操作、分析和可视化工具 | https://pandas.pydata.org/ |
| 机器学习和深度学习 | Scikit-learn | 通用机器学习工具包 | https://scikit-learn.org/ |
| 机器学习和深度学习 | TensorFlow | 用于深度学习神经网络的符号数学库 | https://www.tensorflow.org/ |
| 机器学习和深度学习 | Keras | TensorFlow 的更友好封装 | https://keras.io/ |
| 机器学习和深度学习 | PyTorch | 快速高效的人工神经网络 | https://pytorch.org/ |
| 图像处理 | OpenCV | 实时计算机视觉库 | https://opencv.org/ |
| 图像处理 | Scikit-image | 科学图像处理和分析工具 | https://scikit-image.org/ |
| 图像处理 | Pillow | 基本图像处理工具 | https://python-pillow.org/ |
| 语言处理 | NLTK | 符号和统计语言处理库 | http://www.nltk.org/ |
| 语言处理 | spaCy | 快速生产级语言处理库 | https://spacy.io/ |
| 辅助库 | requests | 用于 HTTP 请求的网页抓取工具 | https://pypi.org/project/requests/ |
| 辅助库 | BeautifulSoup | 从 HTML 和 XML 文件中提取文本的工具 | https://www.crummy.com/software/ |
| 辅助库 | re | 用于处理正则表达式的库 | https://docs.python.org/3/library/re.html |
| 辅助库 | Dask | 用于 Python 并行计算的库 | https://dask.org/ |
| 辅助库 | Spark | 面向大数据的 Dask “更重”替代方案 | https://spark.apache.org/ |

## SciPy 栈

SciPy 开源库栈预安装于 Anaconda，包含 NumPy、SciPy 库、Matplotlib、IPython、SymPy 和 pandas（图 15-1）。这些库被称为 Python 中“数值计算和可视化的基石”，是最常用的科学库之一。

![](img/3b0a354c7b79ca72ad906e36596b24ff_434_0.png)

图 15-1: SciPy 生态系统的核心组件（https://SciPy.org 提供）

在以下部分中，我们将对这些库进行高层次的概述。然后，在后续章节中，我们将深入探讨 NumPy、Matplotlib 和 pandas。

## NumPy

NumPy 是 Numerical Python 的缩写，是 Python 专门用于执行数值计算的库。它支持创建大型多维数组和矩阵，并提供大量高级数学函数来操作这些数组。NumPy 被视为 Python 科学计算的基础包，但我也会称其为基础性库，因为许多其他重要库（如 pandas、Matplotlib、SymPy 和 OpenCV）都是在其之上构建的。

NumPy 包含大多数涉及数值数据的科学应用所需的数据结构、算法和“粘合剂”。NumPy 中的操作比 Python 标准库中竞争功能更快、更高效。掌握 NumPy 知识对于使用大多数（如果不是全部）科学 Python 包非常重要，因此我们将在第 18 章更深入地探讨它。

## SciPy

科学库 SciPy 专为数学、科学和工程设计，涵盖科学计算中的许多标准问题领域。它在 NumPy 之上构建并对其进行补充，提供许多用户友好且高效的数值例程，例如数值积分、插值、优化、线性代数、统计、快速傅里叶变换、信号和图像处理以及微分方程求解等例程。它扩展了 NumPy 提供的线性代数例程和矩阵分解，并提供对许多物理常数和换算因子的访问。

## SymPy

SymPy 是一个用于符号数学的开源库。其目标是成为一个功能齐全的 *计算机代数系统 (CAS)*。

虽然大多数计算机代数系统会发明自己的语言，但 SymPy 是用 Python 编写并在 Python 中执行的。这使得熟悉 Python 的人更容易使用它。它还允许您将其用作库。因此，除了在交互式环境中使用 SymPy 之外，您还可以将其导入到自己的 Python 应用程序中，在其中对其进行自动化或扩展。

SymPy 使您能够以符号方式进行各种计算。它可以简化表达式；计算导数、积分和极限；求解方程；处理矩阵；等等。它包括用于绘图、打印（包括数学公式或 LaTeX 的美化输出）、代码生成、物理学、统计学、组合数学、数论、几何学、逻辑学等方面的包。

了解 SymPy 的一个简单方法是考虑无理数 √8，使用 Python 的基本数学库计算：

```python
In [1]: import math
In [2]: math.sqrt(8)
Out[2]: 2.8284271247461903
```

输出是一个被截断的数值答案，因为 √8 无法用有限数字表示。使用 SymPy 时，默认情况下不会对非完全平方数的平方根进行求值；因此，符号结果默认会进行符号简化（例如 2 × √2）：

```python
In [2]: import sympy
...: sympy.pprint(sympy.sqrt(8))
Out[2]: 2*√2
```

如前所述，SymPy 包含许多有用的方法，例如用于求解方程。例如，求解 x² - 2 = 0：

```python
In [3]: import sympy
In [4]: x = sympy.symbols('x')
In [5]: sympy.pprint(sympy.solve(x**2 - 2, x))
[-√2, √2]
```

SymPy 方便地自带了自己的绘图模块：

```python
In [6]: from sympy import symbols, cos
...: from sympy.plotting import plot3d
In [7]: x, y = symbols('x y')
In [8]: plot3d(cos(x * 2) * cos(y * 4) - (y / 4), (x, -1, 1), (y, -1, 1))
```

![](img/3b0a354c7b79ca72ad906e36596b24ff_436_0.png)

要了解更多 SymPy 的功能，请访问 https://docs.sympy.org/latest/tutorial/index.html。

您可能会想，既然有 NumPy 和 SciPy 库，为什么还要使用 SymPy？简短的回答是，SymPy 用于处理代数和进行理论数学或物理学；NumPy 和 SciPy 用于对实际数据进行分析。

## pandas

Python 数据分析库是数据科学中最流行的开源库。它的简称是 pandas，包含旨在促进数据提取、清洗、分析和可视化的数据结构和操作工具。它采用了 NumPy 的重要部分，并与 SciPy、statsmodels、scikit-learn 和 Matplotlib 等其他库配合良好。

此外，pandas 对处理表格数据和常见数据源（如 SQL、关系数据库和 Excel 电子表格）非常有用。它特别适合处理带时间索引的数据，并集成了基于 Python 核心可视化库 Matplotlib 的绘图功能，使可视化数据变得容易。

pandas 中最常见的数据结构是 DataFrame，一种类似电子表格的表格格式，包含列、行和数据。您可以从多种类型的输入构建 DataFrames，如以下示例所示，使用 Jupyter Notebook 从列表的列表构建：

```python
import pandas as pd
data = [["Carbon", 'C', 6], ["Nitrogen", 'N', 7], ["Oxygen", 'O', 8]]
df = pd.DataFrame(data, columns=['Element', 'Symbol', 'Atomic #'])
df
```

| 元素 | 符号 | 原子序数 |
| :--- | :--- | :--- |
| 碳 | C | 6 |
| 氮 | N | 7 |
| 氧 | O | 8 |





使用 DataFrames，你就拥有了 Python 中等效于 Excel 电子表格或 SQL 表的功能。然而，DataFrames 往往更快速、更易于使用且更强大，因为它们是 Python 和 NumPy 生态系统的组成部分。

pandas 库是科学家最重要的库之一，正如老笑话所说，他们花 80% 的时间寻找和准备数据，另外 20% 的时间在抱怨数据。因此，掌握 pandas 是必不可少的，而第 20 章将涵盖一些基础知识，能让你有一个良好的开端。

注意 其他库开始通过保持 pandas 的简洁性，同时解决其一些效率问题（例如无法通过多核处理、GPU 处理或集群计算来扩展项目）来挑战 pandas。Modin 为 pandas 提供了完全的即插即用替代方案，让你在使用 pandas 时能够获得更多优化。Vaex (https://vaex.io/) 通过使用高效的惰性求值和巧妙的内存映射，帮助你在普通硬件上探索和可视化大型数据集。Dask (https://dask.org/) 实现了 pandas 的许多相同方法，并比 Modin 或 Vaex 提供更多功能。Dask 使用起来更复杂，但可以帮助你处理海量数据集并使用计算机集群以提高处理速度。

## 通用机器学习库：scikit-learn

数据分析的一部分是构建和验证 *预测模型*，这些模型利用已知结果来预测未来结果或解释过去的行为。这属于 *机器学习* 的范畴，而机器学习本身是人工智能的一个类别（图 15-2）。机器学习涉及数据集中的模式识别方法，使得机器学习算法能够通过经验自动改进。这些算法基于训练数据构建 *受监督* 模型，以及 *无监督* 模型，在无监督模型中，模型会“自行发现”模式。算法可以使用这些模型来做出决策，而无需被明确编程以此做。

开源的 scikit-learn 库构建于 NumPy、SciPy 和 Matplotlib 之上。作为 Python 程序员的首选通用机器学习工具包，scikit-learn 对于使 Python 成为高效的数据科学工具至关重要。scikit-learn 预安装于 Anaconda 中，且易于使用，是机器学习的绝佳入门点。

![](img/3b0a354c7b79ca72ad906e36596b24ff_438_0.png)

## 人工智能

图 15-2：人工智能的某些分支

如图 15-3 所示，scikit-learn 库包含用于预测性数据分析的软件包，包括分类（支持向量机、随机森林、最近邻等等）、回归、聚类（k-means、谱聚类等等）、降维（主成分分析、矩阵分解、特征选择等）、预处理（特征提取和归一化）以及模型选择（指标、交叉验证和网格搜索）。受监督和无监督方法均有涉及。你可以在第 20 章了解 scikit-learn 的工作原理。

![](img/3b0a354c7b79ca72ad906e36596b24ff_439_0.png)

![](img/3b0a354c7b79ca72ad906e36596b24ff_439_1.png)

图 15-3：使用 scikit-learn 进行回归、分类和聚类分析的示例（感谢 https://scikit-learn.org/）

与 scikit-learn 互补的是一个名为 statsmodels (https://www.statsmodels.org/) 的库，其中包含用于经典统计和经济学的算法。而 scikit-learn 更关注预测，statsmodels 则更多涉及统计推断、p 值和不确定性估计。

## 深度学习框架

深度学习是机器学习的一个分支，超越了 scikit-learn 中包含的方法。深度学习网络不是通过专门用于学习的结构化训练集来修改固定模型的参数，而是能够从非结构化或未标记的数据中进行无监督学习。因此，深度学习系统模仿了人脑在处理数据和创建用于决策的模式时的非线性工作方式。

这些系统中最著名的被称为人工神经网络 (ANNs)。这些网络通常需要进行包含数百万到数十亿个参数的非常复杂的数学运算，只有得益于为视频游戏开发的图形处理单元 (GPU) 的速度和效率，这才成为可能。示例应用包括自动驾驶汽车和 Google 翻译。

专为深度学习设计的 Python 库被称为深度学习 _框架_。这些接口抽象了底层算法的细节，让你能够使用预构建和优化的组件集合快速轻松地定义模型。在众多可用框架中，有三个占据主导地位：TensorFlow、Keras 和 PyTorch。

尽管这三个系统仍在不断发展，但它们已经拥有良好的文档、训练集、教程和支持，你可以指望这三者都能提供强大的深度学习解决方案。

## TensorFlow

Python 最古老、最流行的深度学习框架是一个名为 _TensorFlow_ 的开源库。TensorFlow 由 Google 创建以支持其大规模应用，是一个用于多种机器学习任务的端到端平台。得益于其庞大的用户群、良好的文档以及在所有主要操作系统上运行的能力，TensorFlow 在工业和学术界的各个领域都很受欢迎。你可以在网上找到许多文章，帮助你实现解决复杂问题的方案。你还可以在线完成认证课程。

TensorFlow 功能非常强大，可以通过将计算分布到数百台多 GPU 服务器上来高效处理大型数据集。它提供了大量功能，包括一个名为 _TensorBoard_ 的工具，可帮助你创建易于理解的精美可视化，并从中得出有用的分析结果。

## Keras

尽管 TensorFlow 文档完善并附带指导你的演示，但它仍被认为是最具挑战性的深度学习框架之一，拥有复杂的接口和陡峭的学习曲线。幸运的是，Google 工程师弗朗索瓦·肖莱编写了另一个名为 _Keras_ 的库，它作为 TensorFlow 的接口。尽管它现在已成为 TensorFlow 核心应用程序编程接口 (API) 的一部分，但你也可以以独立方式使用 Keras。

与 TensorFlow 类似，Keras 是开源的，并在所有平台上运行。与 TensorFlow 不同，Keras 是用 Python 编写的，因此更加用户友好。Keras 专为快速原型设计和在较小数据集上进行快速实验而设计，其轻量、简化的接口采用极简主义方法，使构建可与 TensorFlow 协同工作的神经网络变得容易。而且，由于 Keras 可以充当包装器，当你需要使用 Keras 更简单的接口中未包含的功能时，随时可以“降级”到 TensorFlow。

Keras 在 CPU 和 GPU 上都能无缝运行。它主要用于分类、语音识别以及文本生成、摘要和标记。通过最小化操作并使模型易于理解，Keras 是初学者的绝佳深度学习工具。

## PyTorch

PyTorch 由 Facebook 的 AI 研究实验室开发，是 TensorFlow 的直接竞争对手。PyTorch 在所有平台上运行，并最近集成了 Caffe（一个在伯克利开发、面向图像处理领域的流行深度学习框架）。PyTorch 预安装于 Anaconda 中。

PyTorch 正在成为学术研究的首选框架，尽管它在 Facebook、Microsoft 和富国银行等行业巨头中仍被广泛使用。它在原型设计方面表现出色，非常适合更偏向非生产实现的项目。其优势包括灵活性、调试能力和较短的训练时间。

与 TensorFlow 不同，PyTorch 被描述为对 Python 来说更具“原生”感觉，使开发和实现机器学习模型变得容易。其语法和应用非常 Pythonic，并能与 NumPy 等基本库无缝集成。尽管 Keras 在易用性方面似乎占据上风，尤其是对于深度学习新手而言，但 PyTorch 更快、更灵活，并且内存优化更好。

PyTorch 的另一优势是调试。Keras 通过将各种功能封装起来，隐藏了构建神经网络的大量琐碎细节。这意味着你只需几行代码就能构建一个人工神经网络。使用 PyTorch 时，你需要在代码中显式指定更多细节；因此，查找错误变得简单得多。更改权重、偏置和网络层并重新运行模型也更加简单。

总体而言，PyTorch 被认为比 TensorFlow 更易于使用，但比 Keras 更难使用。TensorFlow 的可视化能力也备受推崇。

## 选择深度学习框架

正如马克·吐温所说：“所有概括都是错误的，这一条也不例外。”许多个人和与项目相关的问题都可能影响你选择哪个深度学习框架。尽管如此，如果你在网上搜索得足够多，可以找到一些关于选择深度学习框架的一般性指导：

- 如果你是深度学习的新手，请考虑 Keras，其次是 PyTorch。
- 如果你是新手且属于研究社区，请考虑 PyTorch。
- 如果你是经验丰富的研究人员，可能会更喜欢 PyTorch。
- 想要快速即插即用框架的开发者会更喜欢 Keras。
- 如果你经验丰富并希望获得行业工作，请考虑 TensorFlow。
- 如果你正在处理大型数据集并需要速度和性能，请选择 PyTorch 或 TensorFlow。





- 如果调试是一个问题，请使用 PyTorch，因为可以使用标准 Python 调试器（不过使用 Keras 时，由于界面简单，很少需要调试）。
- 如果需要多后端支持，请选择 Keras 或 TensorFlow。
- Keras 和 TensorFlow 提供更多部署选项，并简化将模型导出到 Web 的流程；使用 PyTorch 时，必须使用 Flask 或 Django 作为后端服务器。
- 为了快速原型开发，请使用 Keras，其次是 PyTorch。
- 如果可视化是优先事项，请选择 Keras 或 TensorFlow。
- 如果您已经在使用 Keras 或 TensorFlow，请对深度神经网络使用 Keras，对机器学习应用使用 TensorFlow。

## 计算机视觉库

计算机视觉是人工智能的一个分支，专注于训练计算机以与人类视觉非常相似的方式来看和处理数字图像和视频。目标是让计算机从图像中获得对世界状态的高层次理解，并返回适当的输出。例如，自动驾驶汽车应该检测到您何时偏离车道，并向您发出警告或自动将汽车转回车道。这需要在图像中检测、跟踪和分类特征。除了自动驾驶汽车之外，常见的应用还包括人脸检测与识别、皮肤癌诊断、事件检测和相机自动对焦。

有许多专门用于计算机视觉和图像处理的 Python 库，但 OpenCV、scikit-image 和 Pillow 这三个库足以满足您的大部分需求。让我们在接下来的部分中快速了解一下这些库。

### OpenCV

OpenCV（Open-Source Computer Vision 的缩写）是世界上最流行的开源计算机视觉库。其重点关注实时应用，例如在流媒体视频中识别人脸，但它可以完成从简单图像编辑到机器学习应用的所有工作。OpenCV 使用 C++ 编写以提高速度，但拥有一个可在 Windows、Linux、Android 和 macOS 上运行的 Python 封装器。

OpenCV 具有模块化结构，包含数千种优化算法，包括用于简单图像处理、视频分析、2D 特征框架、对象检测、对象跟踪、相机标定、3D 重建等的算法。OpenCV 将图像转换为高效的 NumPy 数组，并且由于它是用优化的 C/C++ 编写的，因此可以利用快速多核处理。

OpenCV 已有 20 多年的历史，拥有庞大且支持性强的用户群。谷歌、雅虎、微软、英特尔、IBM、索尼和本田等许多大型公司都在积极使用 OpenCV。得益于其成熟度和受欢迎程度，您可以找到许多书籍和在线教程来帮助您使用该库。

### scikit-image

开源的 scikit-image 库是 SciPy 的图像处理工具箱。其使命是成为 Python 中科学图像分析的 *参考* 库。它随 Anaconda 预安装。

scikit-image 库包含大量用于工业、研究和教育的算法和实用程序。它使用 Python 编写，并且像 OpenCV 一样，通过转换原始图片将 NumPy 数组用作图像对象。虽然它缺少一些用于实时图像处理的复杂 OpenCV 算法，但它仍然拥有许多对科学家有用的算法，包括特征检测和斑点检测。它还包含一些 OpenCV 没有的算法实现。

该库使用相当简单，文档齐全，包含大量示例和用例。所有代码都经过同行评审且质量很高。它为许多机器学习模型提供一致的接口，使学习新模型相对容易。它还提供许多选项（带有合理的默认值）来调整模型以获得最佳性能。您可以在 https://scikit-image.org/docs/stable/auto_examples/ 找到示例画廊。

### PIL/Pillow

Pillow 是 Python 图像库（PIL）的“友好”分支，PIL 是 Python 中用于图像处理的最古老的核心库之一。Pillow 运行在所有主要操作系统上，随 Anaconda 预安装，主要用于基本图像处理。

如果您不需要 OpenCV 或 scikit-image 的功能，Pillow 在 Web 项目中广泛用于图像转换，因为它更轻量且易于使用。它支持大量图像文件类型和预定义的图像增强滤镜，用于锐化、模糊、轮廓、平滑、边缘检测、调整大小、像素操作等。它对于自动处理大量图像特别有用。

### 选择图像处理库

以下是选择用于图像处理的库的一些提示。仅考虑开源库。

- 如果您的工作或研究涉及实时计算机视觉应用，您会想要学习 OpenCV。
- 如果您的数据集包含静态图像和流媒体视频的混合，您应该同时考虑 OpenCV 和 scikit-image。后者的一些方法和实用程序可以补充 OpenCV。有关这两者如何协同工作的简短示例，请访问 Adrian Rosebrock 关于检测低对比度图像的教程（https://www.pyimagesearch.com/2021/01/25/detecting-low-contrast-images-with-opencv-scikit-image-and-python/）。
- 如果您主要处理静态图像，scikit-image 或 Pillow 应该足够，并可以为您节省 OpenCV 的所有“开销”。在这两者之间，如果您经常处理图像并进行相当复杂的分析和处理，scikit-image 会更合适。
- 对于基本图像处理，例如加载图像、裁剪图像或简单过滤，Pillow 应该足够。同样，您可以直接在 NumPy 和 SciPy 的 ndimage 模块中实现大量简单操作。

## 自然语言处理库

自然语言处理（NLP）是语言学和人工智能的一个分支，旨在赋予计算机从书面和口语单词中推导意义的能力。NLP 的一些常见应用包括语音识别；文本转语音转换；机器翻译；聊天机器人；垃圾邮件检测；分词（称为 tokenization）；情感分析；光学字符识别（OCR），即将手写或印刷文本的图像转换为数字文本；当然，还有 Amazon 的 Alexa。

在更流行的 NLP 库中，有 NLTK、spaCy、Gensim、Pattern 和 TextBlob。NLTK 和 spaCy 是通用 NLP 库，将在后续部分中更详细地讨论。其他库（如 Gensim）更加专业，专注于语义分析（检测单词的含义）、主题建模（根据单词统计确定文档的含义）和文本挖掘等子学科。

### NLTK

自然语言工具包（NLTK）是 Python 中最古老、最强大且最流行的 NLP 库之一。NLTK 是开源的，可在 Windows、macOS 和 Linux 上运行。它于 2001 年作为宾夕法尼亚大学计算语言学课程的一部分创建，并在数十位贡献者的帮助下不断发展和扩展。NLTK 随 Anaconda 预安装。

由于它是由学术研究受众设计并为其服务的，NLTK 很通用，但对于快节奏的生产使用来说可能有点慢。它也被认为有点难学，不过这一点在很大程度上得到了其开发者编写的免费且有用的在线教材《使用 Python 进行自然语言处理》（http://www.nltk.org/book/）的缓解。

NLTK 的一个优势是它附带了大量语料库（文本集合）和预训练模型。因此，它可以被视为 NLP 领域学术研究人员的事实标准库。

### spaCy

spaCy 库比 NLTK 更年轻，旨在与 scikit-learn、TensorFlow、PyTorch 等机器学习框架以及 Gensim 等其他 NLP 库协同工作。它被宣传为“工业级”，意味着它可扩展、经过优化，并且对于生产应用来说非常快速。像 NLTK 一样，它拥有出色的文档，并预装了有用的语言模型。其支持社区不如 NLTK 大，但正在迅速增长，并有朝一日可能会在受欢迎程度上超过 NLTK。

### 选择 NLP 库

尽管 NLP 堆栈中有几十个库，但您只需了解其中几个即可在该领域熟练。以下是选择 NLP 库的一些指南：

- 如果您从事学术研究或其他研究工作，您可能会想花时间学习 NLTK。
- spaCy 库将对将 NLP 与机器学习模型结合使用很有帮助。
- 如果您需要高度优化的性能，请考虑 spaCy。
- 如果您只打算抓取网站并分析结果，请考虑 Pattern（https://github.com/clips/pattern/），这是一个具有基本 NLP 功能的专业 Web 矿工。
- 如果您是初学者，或计划在工作中轻度使用 NLP，请考虑 TextBlob（https://textblob.readthedocs.io/en/dev/）。TextBlob 是 NLTK 和 Pattern 库的用户友好型前端，将两者都封装在高级、易于使用的接口中。它适合学习和快速原型开发，随着您变得更加自信，可以添加功能来完善原型。
- 如果您从事主题建模和统计语义学（分析和对文档的相似性进行评分），您可能会想考虑 Gensim（https://radimrehurek.com/gensim/）。Gensim 可以通过将文档流式传输到其分析引擎并对其进行增量无监督学习来处理非常大的文件大小。其内存优化和快速处理速度是通过使用 NumPy 库实现的。Gensim 是一种专业工具，不适用于通用 NLP。
- 如果您想一次对多种语言进行 NLP，请考虑 Polyglot（https://polyglot.readthedocs.io/en/latest/index.html）。





## 辅助库

辅助库可帮助你使用本章讨论的科学库。此处讨论的库可帮助你下载数据、为其使用做准备，并尽可能快地分析数据。

### Requests

数据整理（或清洗）是指将数据从“原始”形式转换为更适合分析的可用格式的过程。这包括检查、纠正、重新映射等过程。你可以使用之前讨论过的 pandas 库完成大量此类工作，但首先你需要获取数据。

鉴于人类知识的大部分都可在线获取，你可能需要一种从万维网上提取数据的方法。请注意，我并非指从在线数据库下载 Excel 电子表格（这很容易），也非指从网页手动复制粘贴文本。我指的是自动提取和处理内容，这一过程称为网页抓取。让我们看看两个开源库来帮助完成此工作：requests 和 Beautiful Soup，以及第三个库 re，它可帮助你清理和纠正数据。

广受信赖的 requests 库旨在使超文本传输协议（HTTP）请求更简单、更人性化。HTTP 是万维网数据通信的基础，其中超文本文档包含指向其他资源的超链接，用户可以例如通过鼠标点击或在网页浏览器中轻触屏幕来轻松访问这些资源。requests 库随 Anaconda 预安装。

让我们看一个示例，在 Jupyter Notebook 中使用 requests 从网站（http://www.analytictech.com/mb021/mlk.htm）抓取马丁·路德·金博士的“我有一个梦想”演讲：

```
import requests

url1 = 'http://www.analytictech.com/mb021/mlk.htm'
page = requests.get(url1)
```

导入 requests 后，你将 URL 地址作为字符串提供。你可以从要提取文本的网站复制并粘贴此地址。requests 库抽象了在 Python 中发出 HTTP 请求的复杂性。get() 方法检索 URL 并将输出分配给 page 变量，该变量引用网页为请求返回的 Response 对象。该对象的 text 属性将网页（包括演讲）作为可读文本字符串保存。

此时，数据采用超文本标记语言（HTML）格式，这是创建网页的标准格式：

```
<!DOCTYPE HTML PUBLIC "-//IETF//DTD HTML//EN">
<html>
<head>
<meta http-equiv="Content-Type"
content="text/html; charset=iso-8859-1">
<meta name="GENERATOR" content="Microsoft FrontPage 4.0">
<title>Martin Luther King Jr.'s 1962 Speech</title>
</head>
<snip>
<p>I am happy to join with you today in what will go down in
history as the greatest demonstration for freedom in the history
of our nation. </p>
--snip--
```

如你所见，HTML 有很多标签，例如 `<head>` 和 `<p>`，用于告知浏览器如何格式化网页。起始标签和结束标签之间的文本称为**元素**。例如，文本 "Martin Luther King Jr.'s 1962 Speech" 是一个标题元素，位于起始标签 `<title>` 和结束标签 `</title>` 之间。段落使用 `<p>` 和 `</p>` 标签进行格式化。
由于这些标签不是原始文本的一部分，在进行任何进一步分析（例如自然语言处理）之前，应将其删除。要删除标签，你需要 Beautiful Soup 库。

### Beautiful Soup

Beautiful Soup 是一个开源 Python 库，用于从 HTML 和 XML 文件中提取可读数据。它随 Anaconda 预安装。

让我们在上一节中 requests 返回的 HTML 文件上使用 Beautiful Soup（简化为 `bs4`）：

```
import bs4
soup = bs4.BeautifulSoup(page.text, 'html.parser')
p_elems = [element.text for element in soup.find_all('p')]
speech = ' '.join(p_elems)
print(speech)
```

导入 bs4 后，我们调用 bs4.BeautifulSoup() 方法并将其传递给包含 HTML 的字符串。soup 变量现在引用一个 BeautifulSoup 对象，这意味着你可以使用 find_all() 方法定位 HTML 文档中段落标签（<p>）之间的演讲。这会生成一个列表，你可以通过将段落元素用空格（' '）连接来将其转换为连续文本字符串。（截断的）结果如下：

```
I am happy to join with you today in what will go down in
history as the greatest demonstration for freedom in the history
of our nation. Five score years ago a great American in whose
symbolic shadow we stand today signed the Emancipation Proclamation.
This momentous decree came as a great beckoning light of hope to
--snip--
```

你现在拥有可以轻松阅读的文本，也可以使用 Python 的众多语言处理工具进行分析。

### 正则表达式

无论你从哪里获取原始数据，它可能包含拼写错误、格式问题、缺失值以及其他阻止你立即使用它的问题。你需要以某种方式对其进行处理，例如重新格式化、替换或删除某些部分，并且你希望批量完成。幸运的是，正则表达式为解析原始文本和执行这些任务提供了各种各样的工具。

正则（或有理）表达式，通常简称为 regex，是一组指定搜索模式的字符。如果你曾在文本编辑器中使用过“查找”或“查找并替换”操作，你可能对这些模式很熟悉。使用模式匹配，regex 帮助你从不想要的文本中隔离并提取想要的文本。

Regex 可以完成那些你通常会交给助手或技术人员的枯燥但重要的工作。例如，它可以扫描与你研究领域相关的文本信息。如果你是一位对地震感兴趣的地震学家，你可以编写程序扫描新闻源中关于这些事件的报道，抓取数据、对其格式化并将其存储在数据库中。

Python 有一个名为 re 的内置模块，你可以使用它来处理正则表达式。让我们看一个示例，你正在文本中搜索 10 位电话号码。在此数据库中，人们以多种方式输入电话号码，例如区号带括号、使用短划线、使用空格等等，但你希望使用 10 个连续数字且不带空格。以下是 re 和 Python 如何帮助你提取和格式化数字：

```
import re

data = "My phone number: (601)437-4455, also my number: (601) 437-4455, \nagain my number: 601-437-4455, still my number: 601.437.4455"

nums = re.findall(r'([\(]?[1-9][0-9] \.\-\)]{10})[0-9]', data)

print(nums)
```

导入 re 并输入数据后，你分配一个名为 nums 的变量并调用 re.findall() 方法。这种语法看起来像某种代码（双关语），就像任何代码一样，你必须知道其诀窍。不深入细节，你基本上是在告诉 findall() 方法以下内容：

- 匹配的文本字符串可能以 ( 符号或数字一到九 [()?[1-9] 开头。
- 中间可以有数字、空格、句点、短划线或括号 [0-9 \.\-\(])]。
- 匹配的字符串必须至少包含 10 个字符 {10}。
- 最后，它必须以零到九之间的数字 [0-9] 结尾。

此次尝试找到了所有输入的数字：

```
['(601)437-4455', '(601) 437-4455', '601-437-4455', '601.437.4455']
```

接下来，你需要使用 re.sub() 方法删除非数字字符，该方法将你提供的字符替换为目标字符。^ 告诉方法查找零到九之间数字以外的所有内容，并将其替换为空，由 '' 表示：

```
nums_nospace = re.sub(r"[^0-9]", "", str(nums))
print(nums_nospace)
```

这会生成一个连续的数字字符串：

```
6014374455601437445560143744556014374455
```

你现在可以使用列表推导式遍历此字符串并提取所需的 10 位数字分组：

```
phone_list = [nums_nospace[x:x+10] for x in range(0, len(nums_nospace), 10)]
print(phone_list)
```

这会生成一个数字列表（作为字符串），格式符合你的要求：

```
['6014374455', '6014374455', '6014374455', '6014374455']
```

这个简单示例既展示了 regex 的强大功能，也体现了其语法令人望而生畏的特性。事实上，regex 可能是 Python 中最不 Pythonic 的东西。幸运的是，由于几乎每个人都在语法方面苦苦挣扎，因此有很多工具、教程、书籍和速查表可供你使用。
你可以在 https://docs.python.org/3/howto/regex.html 和 https://realpython.com/regex-python/ 上找到不错的“操作方法”教程。Al Sweigart 所著的《用 Python 自动化办公：第 2 版》（No Starch Press，2019）第 7 章提供了使用正则表达式进行模式匹配的高级概述，而 Jeffrey Friedl 所著的《精通正则表达式》（O'Reilly，2006）则深入介绍了正则表达式。你可以在许多在线位置找到带有示例的速查表，包括 https://learnexample.github.io/python-regex-cheatsheet/。其他网站，例如 https://regexr.com/ 和 https://www.regexpal.com/，让你可以尝试正则表达式以了解其工作原理。

### Dask

Dask 是一个用 Python 编写的开源并行计算库。它是为扩展 Python 生态系统库（如 pandas、NumPy）



scikit-learn、Matplotlib、Jupyter Notebook 等，从单台计算机到多核机器和分布式集群。Dask 预安装于 Anaconda。

要了解 Dask 提供的优势，让我们先花点时间讨论术语。线程是调度器可以独立管理的最小一组编程指令。并行处理是指将计算任务的不同部分（即线程）分配给两个或多个处理器，以加速程序执行。

过去，计算机的中央处理器（CPU）只有一个微处理器（或核心），一次执行一步代码，就像军队纵队行进一样。如今，计算机至少配备双核 CPU，即一枚芯片上包含两个完整的微处理器，共享一条通往内存和外设的路径。高端工作站可以拥有八个或更多核心。因此，理论上，你的程序不再需要纵队行进；它们可以并排运行。也就是说，如果存在非依赖线程，它们可以同时运行，节省大量时间。

但在并行计算方面，Python 存在局限性。尽管计算机现在拥有多个 CPU，Python 使用全局解释器锁（GIL）来提升单线程性能，鼓励同一时间只有一个线程执行。这阻碍了利用多个 CPU 核心进行更快速计算。

使用 Dask，你可以使用 Python 在多核机器上本地执行并行计算，或在数千台机器上远程执行。而且 Dask 同时管理内存，也能高效地完成此操作。为了保持低内存占用，它将大型数据集存储在磁盘上，并复制数据块进行处理。它还会在生成中间值后尽快丢弃它们。因此，Dask 允许在笔记本电脑上处理 100GB 及更大的数据集，在工作站上处理超过 1TB 的数据集。

Dask 由两部分组成：分布式数据结构（其 API 与 pandas DataFrames 和 NumPy 数组相似）以及任务图/调度器（图 15-4）。它实现了许多与 pandas 相同的方法，这意味着在许多情况下它可以完全替代 pandas。Dask 还提供 NumPy 和 scikit-learn 的替代品，并能够扩展任何 Python 代码。

![](img/3b0a354c7b79ca72ad906e36596b24ff_450_0.png)

图 15-4：Dask 集合生成由调度器执行的图表（图片来源 https://dask.org/）。

Dask 会为你的项目增加额外的复杂性，因此你应主要在拥有大型数据集并需要使用集群计算时才使用它。Dask 的文档非常出色，网上有许多教程可帮助你使用该库。

**注意** 你可能会听说过 Apache Spark，这是一个比 Dask 更成熟且“更重”的替代方案，已成为大数据企业世界中占主导地位且备受信赖的工具。它是一个一体化项目，拥有自己的生态系统，使用 Scala 编写并提供一定的 Python 支持。你可以在 https://docs.dask.org/en/latest/spark.html 找到两个库的比较。总的来说，如果你已经在使用 Python 及其相关库（如 NumPy 和 pandas），你可能更倾向于使用 Dask。

## 摘要

Python 通过其易于使用的核心语言以及构建在其之上的众多库来支持科学工作。这些软件包不仅免费，而且得益于庞大且活跃的用户社区，也健壮、可靠且文档齐全。

你了解了一些最重要、最流行的科学库，包括用于数值和数组计算的 NumPy 和 SciPy；用于数据分析的 pandas；用于机器学习的 scikit-learn；用于神经网络的 Tensorflow、Keras 和 PyTorch；用于计算机视觉的 OpenCV；以及用于语言处理的 NLTK。在第 16 章和第 17 章中，我们将介绍用于处理地理数据和创建可视化的库。在第 18、19、20 和 21 章中，我们将深入探讨 NumPy、Matplotlib、pandas 和 scikit-learn。

# 16 信息可视化、科学可视化和仪表盘库

![](img/3b0a354c7b79ca72ad906e36596b24ff_452_0.png)

数据可视化是科学不可或缺的一部分。人类天生就是视觉动物，以图形方式查看数据比阅读字符串或数字列表更高效、更直观。有效的图表可帮助你清理、准备和探索数据。你可以使用它们来揭示异常值和虚假样本、识别模式并比较数据集。也许最重要的是，它们能帮助你与他人清晰沟通，并以易于消化的方式传达你的想法。难怪图形被称为“通信的巅峰”。

数据可视化是一个非常广泛的类别，涵盖了从用于数据探索和报告的简单图表，到实时运行的复杂交互式 Web 应用程序的一切。使用 Python，你可以轻松覆盖这一范围。事实上，在创建图形方面，Python 面临着“富得流油”的问题。拥有 40 多个不同的绘图库，总有一款适合每个人。但这也是问题的一部分。

浏览 Python 的绘图 API 令人筋疲力尽。用户可能会被所有选择所压倒，这些选择涵盖了广泛的功能，既有独特的也有重叠的。因此，他们通常更关注学习 API，而不是真正的工作：探索他们的数据。事实上，这本书的灵感来自于与其他科学家的交谈，他们对这个问题感到沮丧。

Python 绘图库的另一个问题是，绝大多数库都强迫你编写代码来创建即使是最简单的可视化。将其与 Tableau 或 Excel 等软件进行比较，在后者中，合理且吸引人的图表只需点击几下鼠标即可完成，对用户的认知负担很小。

幸运的是，许多用户有相似的需求，只要稍加预先考虑，你就可以避免走上次优路径。一般来说，这涉及选择一个高级工具，以简洁便捷的方式涵盖最常见的任务，通常是通过在现有工具之上提供更简单的 API 来实现。

在接下来的章节中，我们将广泛了解 Python 中一些最流行、最有用的绘图和仪表盘库。然后，我们将回顾一些逻辑问题，这些问题应该能帮助你找到最适合你需求的绘图库或库。

> **注意** 本章中的绘图示例旨在展示代码的复杂性和生成的图表类型。你不需要运行这些代码片段，因为讨论的许多库并未预安装在 Anaconda 中。但如果你确实想亲自测试它们，可以在产品网页中找到安装说明。我建议你将它们全部安装在专用的 conda 环境中（参见第 2 章），而不是将它们安装在基础环境中。

### 信息可视化和科学可视化库

我们可以将可视化分为三大类：信息可视化（InfoVis）、科学可视化（SciVis）和地理可视化（GeoVis）（图 16-1）。信息可视化（InfoVis，Information Visualization 的缩写）是指数据的 2D 或简单 3D 静态或交互式表示。常见的例子包括统计图表，如饼图和直方图。科学可视化（SciVis，Scientific Visualization 的缩写）是指物理定位数据的图形表示。这些可视化旨在提供对数据的洞察，尤其是当通过新颖和非传统的方式研究数据时。示例包括磁共振成像（MRI）和湍流流体模拟。地理可视化（GeoVis，Geovisualization 的缩写）是指通过静态和交互式可视化分析地理空间数据（地理位置数据）。示例包括卫星图像和地图创建。

![](img/3b0a354c7b79ca72ad906e36596b24ff_454_0.png)

表 16-1 列出了 Python 中一些更重要的信息可视化和科学可视化绘图库。在接下来的章节中，我们将更仔细地查看其中一些库，然后再转向仪表盘库。随后，在第 17 章中，我们将为地理可视化库重复此练习。

### 表 16-1：Python 的主要信息可视化和科学可视化库

| 类型 | 库 | 描述 | 网址 |
| :--- | :--- | :--- | :--- |
| InfoVis | Matplotlib | 出版质量的 2D 和简单 3D 图表 | https://matplotlib.org/ |
| | seaborn | 用于更轻松、更美观图表的 Matplotlib 封装 | https://seaborn.pydata.org/ |
| | pandas | 用于轻松 DataFrame 绘图的 Matplotlib 封装 | http://pandas.pydata.org/ |
| | Altair | 用于小型数据集的简单 2D 图表 | https://altair-viz.github.io/ |
| | ggplot | 带有 pandas 的简单“图形语法”图表 | https://yhat.github.io/ggpy/ |
| | Bokeh | 用于大型或流式数据集的 Web 交互性工具 | https://bokeh.org/ |
| | Chartify | 用于更轻松图表的 Bokeh 封装 | https://github.com/spotify/chartify/ |
| | Plotly | 用于 Web 应用的动态交互式图形 | https://plot.ly/python/ |
| | HoloViews | 可被多个库使用的可视化数据结构 | http://holoviews.org/ |
| | hvPlot | 基于 HoloViews/Bokeh 构建的简单交互式绘图库 | https://hvplot.holoviz.org/ |
| | Datashader | 用于将大型数据集光栅化以便于可视化的工具 | https://datashader.org/ |
| SciVis | VTK | 用于 3D 计算机图形的可视化工具包 | https://vtk.org/ |
| | Mayavi | 具有交互性的 3D 科学可视化工具 | https://docs.enthought.com/mayavi/ |
| | ParaView | 具有交互性的 3D 科学可视化工具 | https://www.paraview.org/ |





如果你好奇我们是如何陷入这场混乱的，请花几分钟时间阅读 James Bednar 的博客文章“Python Data Visualization 2018: Why So Many Libraries?”（https://www.anaconda.com/blog/python-data-visualization-2018-why-so-many-libraries/）。你还应该看看他的书《Python 数据可视化》和 PyViz 网站（https://pyviz.org/），它们旨在帮助用户为自己的用途决定最佳的开源 Python 数据可视化工具，并提供链接、概述、比较、示例和详尽的工具列表。

## Matplotlib

Matplotlib 库是一个开源的综合性库，用于在 Python 中创建出版质量的静态、动画和交互式可视化。这些主要是 2D 图表，例如柱状图、饼图、散点图等，尽管也可以进行一些 3D 绘图（图 16-2）。Matplotlib 已有近 20 年历史，旨在为早期版本的 Python 提供熟悉的类 MATLAB 接口。MATLAB 是一种专有的科学编程语言，在流行程度上已被 Python 取代。

![](img/3b0a354c7b79ca72ad906e36596b24ff_455_0.png)

图 16-2：Matplotlib 图表类型的小样本（由 https://matplotlib.org/ 提供）

Matplotlib 的重点是创建用于出版物的静态图像以及用于数据探索和分析的交互式图形。这些交互式图形使用 Qt 等 GUI 工具包，而不是 Web 应用程序。该库随 Anaconda 预安装。

Matplotlib 是 Python 可视化领域的“王者”、“鼻祖”和“大佬”。它是一个庞大而详尽的库，许多替代产品都构建在其之上，就像其他产品构建在 NumPy（包括 Matplotlib）之上一样。同样，pandas 等库的内部可视化工具也利用 Matplotlib 方法。

Matplotlib 的座右铭是“让容易的事情更容易，让困难的事情成为可能”。它适用于所有操作系统，并处理所有常见的图像格式。它功能广泛，让你可以构建几乎可以想象的任何类型的图表，并且与 pandas、NumPy 和 scikit-learn 等其他流行的科学库兼容性很好，这要归功于 Matplotlib 和 IPython 社区之间的合作。

Matplotlib 是一个功能强大但低级的绘图引擎。这意味着你有大量的灵活性和选项，可以通过逐个组装组件来精确控制图表。但这种自由伴随着复杂性。当创建超出简单图表的任何内容时，你的代码可能会变得丑陋、密集且乏味。

Matplotlib API 的不友好程度在一定程度上因其流行度和成熟度而得到抵消。简单的在线搜索就会得出你想要制作的几乎任何图表的示例代码。其最大的资源无疑是 Matplotlib 画廊（https://matplotlib.org/gallery/index.html），一个用于制作大量各种图表的代码食谱“cookbook”。

Matplotlib 的其他问题在于其图表的外观和“可探索性”。虽然 Matplotlib 图表带有缩放、平移、保存和发布光标位置等交互功能（图 16-3），但与更现代的库中直接可用的功能相比，它们有些过时了。

![](img/3b0a354c7b79ca72ad906e36596b24ff_456_0.png)

图 16-3：外部 Qt 窗口中的 Matplotlib 图表（左）与 Jupyter 笔记本中的内联图表（右）

默认情况下，Matplotlib 的交互性旨在在外部窗口中工作，而不是在与代码相同的屏幕上内联工作。你可以在 Jupyter Notebook 和 JupyterLab 中强制启用内联交互性，但结果可能会出错。例如，保存按钮可能只是打开一个空白网页，而不是下载图表。其他库还提供更智能的光标悬停功能，可以显示有关发布数据的自定义信息。

作为 Matplotlib 统治地位和实用性的证明，许多外部包扩展或构建在 Matplotlib 功能之上（参见 https://matplotlib.org/3.2.1/thirdparty/packages/）。其中两个，mpldatacursor 和 mplcursors，允许你只需几行代码就为图表添加一些交互式数据光标功能。

同样，有一些附加可视化工具包在底层依赖 Matplotlib。最重要的是 seaborn，它旨在简化绘图并生成比 Matplotlib 默认值产生的图表更具吸引力的图表。seaborn 和 pandas 都是 Matplotlib 的封装，这让你可以用更少的代码访问 Matplotlib 的一些方法。

## seaborn

seaborn 库是一个基于 Matplotlib 构建的免费开源可视化库。它提供了一个更高级别（即更易于使用）的界面，用于绘制吸引人且信息丰富的统计图形，例如柱状图、散点图、直方图等。它还带有用于密度估计、置信界和回归函数的内置函数。不出所料，它与 pandas 和 NumPy 中的数据结构集成良好。Seaborn 随 Anaconda 预安装。

seaborn 的一个目标是通过使用面向数据集的绘图函数，使可视化成为探索和理解数据的核心部分。它使默认图表更具吸引力，并支持构建复杂的可视化。它通过使用高级多图网格和不同的调色板来帮助揭示数据模式（访问 https://seaborn.pydata.org/examples/index.html 查看一些示例）。

seaborn 旨在与 pandas 中流行的 DataFrame 对象配合使用，你可以轻松地将列名分配给图表轴。它还被认为比 Matplotlib 更适合制作多维图表。

在以下示例中，最后一行代码生成了一个吸引人的散点图，包括带有 95% 置信区间的线性回归线、边缘直方图和分布：

```
import seaborn as sns
tips = sns.load_dataset("tips")
sns.jointplot(data=tips, x="total_bill", y="tip", kind="reg");
```

![](img/3b0a354c7b79ca72ad906e36596b24ff_457_0.png)

seaborn 的最佳功能之一是 pairplot。这种内置图表类型允许你在一个图中探索整个数据集中的成对关系，并可选择查看直方图、分层核密度估计、散点图等。以下是使用 Palmer Archipelago 数据集创建的 pairplot 示例，用于识别企鹅物种。数据作为 pandas DataFrame 加载（有关 pandas 库的概述，请参见第 15 章中的 pandas 部分）。

```
import seaborn as sns
penguins = sns.load_dataset('penguins')
sns.pairplot(data=penguins, hue='species', markers=['o', 'X', 's']);
```

![](img/3b0a354c7b79ca72ad906e36596b24ff_458_0.png)

另一种内置图表类型 stripplot 是一种散点图，其中一个变量是类别变量。它非常适合比较企鹅物种之间的喙长：

```
sns.set_theme(style='whitegrid')
strip = sns.stripplot(x='bill_length_mm', y='species', data=penguins);
```

![](img/3b0a354c7b79ca72ad906e36596b24ff_458_1.png)

与 Matplotlib 不同，seaborn 允许你在绘图操作*期间*操作数据。例如，你可以通过在 barplot() 方法中调用内置长度函数（len）来计算 penguins 数据集中的体质量样本数量：

```
bar = sns.barplot(data=penguins, x='species', y='body_mass_g', estimator=len)
bar.set(xlabel='Penguin Species', ylabel='Number of Samples');
```

![](img/3b0a354c7b79ca72ad906e36596b24ff_459_0.png)

让我们看看使用 seaborn 自定义图表有多容易。表 16-2 列出了病毒传播头一年左右内受 COVID-19 影响最严重的前 10 个国家（基于病例数）。致死率列列出了每 100 例确诊病例中的死亡人数。每 10 万人口死亡数列根据国家的总人口计算死亡人数。

| 国家 | 地区 | 病例数 | 死亡人数 | 每 10 万人口死亡数 | 致死率 |
|---|---|---|---|---|---|
| 美国 | 北美洲 | 31,197,873 | 562,066 | 171.80 | 0.018 |
| 印度 | 亚洲 | 13,527,717 | 170,179 | 12.58 | 0.013 |
| 巴西 | 拉丁美洲 | 13,482,023 | 353,137 | 168.59 | 0.026 |
| 法国 | 欧洲 | 5,119,585 | 98,909 | 147.65 | 0.019 |
| 俄罗斯 | 亚洲 | 4,589,209 | 101,282 | 70.10 | 0.022 |
| 英国 | 欧洲 | 4,384,610 | 127,331 | 191.51 | 0.029 |
| 土耳其 | 中东 | 3,849,011 | 33,939 | 41.23 | 0.009 |
| 意大利 | 欧洲 | 3,769,814 | 114,254 | 189.06 | 0.030 |
| 西班牙 | 欧洲 | 3,347,512 | 76,328 | 163.36 | 0.023 |
| 德国 | 欧洲 | 3,012,158 | 78,500 | 94.66 | 0.026 |





让我们将表 16-2 保存为逗号分隔值（.csv）文件，并使用 seaborn 查看死亡人数、每 10 万人口中的死亡率和病死率之间的关系：

```python
import pandas as pd
import seaborn as sns

sns.set_style('whitegrid')
df = pd.read_csv('johns_hopkins_covid_stats_apr_2021.csv')
scatter = sns.scatterplot(data=df,
                          x='Deaths',
                          y='Deaths/100K Pop1',
                          hue='Country',
                          style='Country',
                          size='Fatality Rate',
                          sizes=(50, 200))

scatter.legend(loc='center right', bbox_to_anchor=(1.4, 0.5), ncol=1);
```

![](img/3b0a354c7b79ca72ad906e36596b24ff_460_0.png)

导入 pandas 和 seaborn 后，你设置图表样式，使其具有白色背景和网格线。然后，以 .csv 格式的数据被加载为名为 df 的 pandas DataFrame。创建散点图（scatter）只需一条命令。标记颜色（hue）和形状（style）基于国家，其大小反映病死率，大小范围为 50 到 200。你通过创建图例并调用图表来完成。请注意，通过使用表 16-2 中的 DataFrame 列名，代码易于阅读和理解。

尽管 seaborn 是建立在 Matplotlib 之上的抽象层，但它提供对底层 Matplotlib 对象的访问，因此你仍然可以对图表进行精确控制。当然，你需要一定程度了解 Matplotlib，才能以这种方式调整 seaborn 的默认设置。

与 Matplotlib 生成的图表相比，seaborn 图表被认为更具吸引力，因此更适合出版和演示。如果你只需要用更简单的代码和更好的默认设置制作静态图像，它是一个不错的选择。

即使你选择使用 Matplotlib 而不是 seaborn 封装器，你仍然可以导入 seaborn 并使用其主题来改善图表的视觉外观。示例，请参见 https://python-graph-gallery.com/106-seaborn-style-on-matplotlib-plot 和 https://seaborn.pydata.org/generated/seaborn.set_theme.html#highlight-themes。

## pandas 绘图 API

前一章讨论的 pandas 库拥有自己的绘图 API。pandas.plot()（https://pandas.pydata.org/pandas-docs/stable/user_guide/visualization.html）。该 API 已成为创建 2D 图表的事实标准，因为它可以使用 Matplotlib 和许多其他库作为其绘图后端。这使得你可以使用 pandas 学习一组绘图命令，然后将其应用于各种用于静态或交互式图表的库。

在 pandas 中进行绘图可以说是使用 Python 创建可视化的最简单方法。它特别适合用于数据探索的快速“一次性”图表。让我们来看看：

```python
import pandas as pd

female_ht_vs_wt = {'height': [137, 152, 168, 183, 198, 213],
                   'weight': [31.2, 42.5, 58.8, 72.3, 85.5, 108.3]}
df = pd.DataFrame(female_ht_vs_wt)
df.plot(kind='scatter', x='weight', y='height')
df.plot.bar(weight='height');
```

![](img/3b0a354c7b79ca72ad906e36596b24ff_461_0.png)

![](img/3b0a354c7b79ca72ad906e36596b24ff_461_1.png)

导入 pandas 并创建一个包含女性身高与体重测量值的 Python 字典后，我们将字典转换为 pandas DataFrame。最后两行代码即可立即构建两个图表！还有什么比这更简单的呢？

这些图表非常简单，缺乏任何交互性，但别担心，pandas 与其他绘图库配合良好。只需付出很少努力，你就可以切换到替代绘图工具以获得更多功能。通过将 pandas 的绘图后端更改为 HoloViews（我们稍后将讨论的一个库），你可以生成交互式图表，允许你缩放、平移、保存，并将光标悬停在点上以查看其值。以下是代码及其结果示例：

```python
import pandas as pd

pd.options.plotting.backend = 'holoviews'

female_ht_vs_wt = {'height': [137, 152, 168, 183, 196, 213],
                   'weight': [31.2, 45.2, 58.8, 72.3, 84.5, 108.3]}

df = pd.DataFrame(female_ht_vs_wt)
df.plot(kind='scatter', x='weight', y='height')
```

![](img/3b0a354c7b79ca72ad906e36596b24ff_462_0.png)

请注意，尽管更改了绘图库，你不需要更改原始绘图代码中的任何一行。要查看 Pandas .plot() API 的其他一些即插即用替代方案，请参见 https://pyviz.org/high-level/index.html#pandas-plot-api/。

## Altair

Altair 是一个开源的 Python 统计可视化库，与 pandas DataFrames 紧密对齐。它在寻找快速可视化小型数据集的方法的人们中很受欢迎。

Altair 自动处理大量绘图细节，让你专注于想要做什么，而不是按钮操作的“怎么做”部分。与前一节中的女性身高与体重示例类似，你只需将数据列链接到编码通道（例如 x 轴和 y 轴），即可创建图表。但这种易用性也带来了一些缺点。图表的可定制性不如 Matplotlib 制作的图表，并且没有 3D 绘图功能。

另一方面，所有 Altair 图表都可以变得交互式，这意味着你可以缩放、平移、突出显示图表区域、使用所选数据更新链接图表、启用工具提示（允许你将光标悬停在点上以获取详细信息）等等。Altair 可视化需要 JavaScript 前端来显示图表，因此应与 Jupyter 笔记本或带有笔记本支持的集成开发环境（IDE）一起使用。

与 Matplotlib 和其他逐步构建图表且没有中间阶段的命令式绘图库不同，Altair 本质上是声明式的，并生成一个 JSON 格式的图表对象，从中可以重建图表。JSON（JavaScript Object Notation 的缩写）是一种使用人类可读文本来存储和传输数据对象的文件和数据交换格式。因此，Altair 生成的不是由像素组成的图表，而是由数据加可视化规范组成的图表。

由于声明式绘图对象存储你的数据和相关元数据，因此在绘图渲染命令期间操作数据或将其与其他数据并排或叠加可视化非常简单。这也可能导致非常大的可视化文件大小，或将整个数据集存储在 Jupyter 笔记本中。尽管有一些变通方法可以帮助你管理内存和性能问题，但该库的文档建议绘制不超过 5,000 行数据（请参见 https://altair-viz.github.io/user_guide/faq.html#altair-faq-large-notebook/）。

使用 JSON 的另一个缺点是，如果与不可信的服务或不可信的浏览器一起使用，它可能会被黑客攻击。这可能会使托管的 Web 应用程序易受各种攻击的影响。

## Bokeh

Bokeh 是一个开源可视化库，支持从非常大的或流式数据集中创建交互式、可用于 Web 的图表。Bokeh（发音为 "BO-kay"）采用 Python 定义的图表，并自动在 Web 浏览器中使用 HTML 和 JavaScript（用于交互式网页的主导编程语言）将其渲染。它是维护和支持较好的库之一，并随 Anaconda 预安装。

Bokeh 可以输出 JSON 对象、HTML 文档或交互式 Web 应用程序。它具有三级接口，提供对图表的越来越多的控制，从简单快速到极其详细。然而，与 Matplotlib 不同，Bokeh 不为饼图、环形图或直方图等一些常见图表提供高级方法。这需要额外的工作，并使用 NumPy 等其他库。对 3D 绘图的支持也有限。因此，从实际角度来看，Bokeh 的原生 API 主要用于将图表作为 Web 应用程序或基于 HTML/JavaScript 的报告的一部分进行发布，或者在你需要生成高度交互式图表或仪表板时使用。

Bokeh 在 Jupyter 笔记本中工作良好，并允许你使用主题，你可以预先指定希望图表的外观，例如字体大小、坐标轴刻度、图例等等。图表还带有一个工具栏（图 16-4）用于交互，包括缩放、平移和保存。

- 使用平移工具在图表中移动图形。
- 使用框选缩放工具缩放到图表的某个区域。
- 使用滚轮缩放工具使用鼠标滚轮放大和缩小。
- 使用保存工具将图表的当前视图导出为 PNG 文件。
- 使用重置工具将视图返回到图表的默认设置。
- 使用帮助符号了解 Bokeh 中可用的更多工具。

图 16-4：Bokeh 图表工具栏（由 https://bokeh.org/ 提供）

最后，如果你想将数据保留在 pandas 中，可以使用一个名为 Pandas-Bokeh（https://github.com/PatrikHlobil/Pandas-Bokeh/）的库，它直接使用 pandas 数据对象并使用 Bokeh 将其渲染。这比单独使用 Bokeh 提供了更高级、更易于使用的界面。基于 Bokeh 构建的其他高级 API 包括用于绘图的 HoloViews、hvPlot 和 Chartify，以及用于创建仪表板的 Panel。我们将在本章后面介绍其中的大部分内容。

## Plotly

Plotly 是一个用于制作交互式出版质量图形的开源基于 Web 的工具包。它与 Bokeh 类似，构建交互式图表，从 Python 生成所需的 JavaScript。并且像 Bokeh 和 Matplotlib 一样，Plotly 是一个核心 Python 库，多个更高级别的库是在此基础上构建的。

Plotly 图表以 JSON 数据格式存储。这使得它们可移植，并可使用 R、Julia、MATLAB 等其他编程语言的脚本读取。其基于 Web 的可视化可以在 Jupyter 笔记本中显示，保存为独立的 HTML 文件，或集成到 Web 应用程序中。因为 Plotly 使用 JSON，所以它会遭受与 Altair 类似的内存和安全问题（请参见第 429 页的“Altair”）。

与 Matplotlib 和 seaborn 不同，Plotly 专注于在 Python 中创建用于嵌入 Web 应用的动态交互式图形。你可以创建基本图表，以及更独特的等高线图、树状图和 3D 图表（图 16-5）。





![](img/3b0a354c7b79ca72ad906e36596b24ff_465_0.png)

图 16-5：使用 Plotly Express 制作的 3D 散点图

图 16-6 展示了一个 3D 网格示例。您甚至可以在图例和标题中显示 LaTeX 方程。

![](img/3b0a354c7b79ca72ad906e36596b24ff_465_1.png)

图 16-6：在 Plotly/Dash 中绘制为 3D 网格的凉鞋

Plotly 还能识别滑块、过滤器以及鼠悬停和光标点击事件。只需几行代码，您就能创建引人注目的交互式图表，在探索数据集时节省时间，并且可以轻松修改和导出。该工具包还允许对多个来源进行复杂的可视化，这与 Tableau 等产品不同，后者每个图表仅接受一个数据表作为输入。

Plotly 使用 JavaScript 编写，并驱动 Dash（https://dash.plotly.com/introduction），这是一个用于构建 Web 分析应用程序（称为仪表板）的开源 Python 框架。Dash 构建在 Plotly.js 之上，大大简化了在 Python 中构建高度自定义仪表板的过程。这些应用程序在 Web 浏览器中呈现，可以部署到服务器并通过 URL 共享。Dash 是跨平台的，并且已适配移动设备。我们将在“仪表板”一节（第 445 页）中进一步介绍 Dash。

Plotly 还附带一个名为 Plotly Express（https://plotly.com/python/plotly-express/）的高级、更直观的 API，它提供简写语法来一次性创建整个图表。它拥有 30 多个用于创建不同类型图形的函数，每个函数都经过精心设计，旨在尽可能一致且易于学习，让您在数据探索会话中能够轻松地从散点图切换到条形图，再到旭日图，等等。因此，Plotly Express 是使用 Plotly 创建常见图表的推荐起点。

Plotly Express 图表易于设置样式，从而能够实现非常有用的功能。假设您想查看两十年期间的月降雨总量，并了解八月和十月与其他月份相比如何。使用 Plotly Express，您可以轻松突出显示这些月份的折线，使其脱颖而出。借助交互式提示框，您可以切换尖峰线和悬停功能来查询数值（图 16-7）。

![](img/3b0a354c7b79ca72ad906e36596b24ff_466_0.png)

图 16-7：带有突出显示折线、尖峰线和悬停框的 Plotly Express 折线图

Plotly Express 的另一个有用功能是图例是“活”的。单击图例中的某个类别一次，您会暂时将其从图表中移除。单击两次，所有其他折线都会消失，只保留该类别。图 16-8 中就是对八月（Aug）类别进行了此操作。您甚至可以为图表添加动画，以查看事物随时间的变化。这是理清混乱“意面”图表的绝佳方式！

降雨量（英寸）College Station, TX, 2000-2020

![](img/3b0a354c7b79ca72ad906e36596b24ff_467_0.png)

图 16-8：双击图例类别可通过移除其他数据来隔离该类别。

让我们重新审视捕获病毒传播第一年死亡统计数据的 COVID-19 数据集。您需要将以下代码和结果与第 427 页的 seaborn 示例进行比较。

```
import pandas as pd
import plotly.express as px

df = pd.read_csv('johns_hopkins_covid_stats_apr_2021.csv')
fig = px.scatter(df,
                 x='Deaths',
                 y='Deaths/100K Pop',
                 color='Country',
                 size='Fatality Rate',
                 text='Country')
fig.update_layout(showlegend=False)
fig.show()
```

![](img/3b0a354c7b79ca72ad906e36596b24ff_467_1.png)

与之前的 seaborn 代码一样，它非常易读且易于理解。还要注意，Plotly Express 有一个名为 data_frame 的特定参数，毫无疑问地表明它是为使用 pandas 而构建的。

这里的一个不错的功能是，您可以轻松地在标记上方发布国家名称，从而使用一致的标记形状来进行轻松的大小比较。您不会得到与 seaborn 一样的自动“大小”图例，但 Plotly Express 通过自动允许鼠悬停事件来弥补这一点，如英国的图表所示。

Plotly Express 的另一个有用功能是 facet_plot，它允许您按地理区域查看之前的散点图：

```
---snip---
fig = px.scatter(data_frame=df,
                 x='Deaths',
                 y='Deaths/100K Pop',
                 color='Country',
                 size='Fatality Rate',
                 text='Country',
                 facet_col='Region')
fig.update_layout(showlegend=False)
fig.show()
```

![](img/3b0a354c7b79ca72ad906e36596b24ff_468_0.png)

我们通过向 px.scatter() 方法添加单个参数来实现这一点。Plotly Express 主要用于探索性数据分析。您的数据必须采用非常特定的格式（它面向 pandas DataFrames），您自定义图表的整体能力有限，并且可能难以将可视化内容放入演示文稿中。为了能够完成您可能想要做的一切，您可能需要偶尔深入到完整的 Plotly API，或将 Plotly Express 与 Matplotlib 或 seaborn 等其他库结合使用。

还有一个围绕 Plotly 的独立第三方封装库，名为 cufflinks（https://github.com/santosjorge/cufflinks/），它在 Plotly 和 pandas 之间提供绑定。这可以帮助您使用 Pandas.plot() 接口从 pandas DataFrames 创建图表，但输出为 Plotly。

Plotly 和 Plotly Express 都能直接从 pandas DataFrames 构建用于 Web 的图表。您在 Jupyter 笔记本中创建的图表基本上可以复制并粘贴到 Dash 应用程序中，以快速实现仪表板。您可以在 https://plotly.com/python/scientific-charts/ 查看使用 Plotly 构建的一些科学图表示例。

## HoloViews

HoloViews 是一个开源库（请注意，我并未说是绘图库），旨在通过抽象绘图过程来简化可视化。HoloViews 提供了一组声明式绘图对象，这些对象存储您的数据及其关联元数据，从而使交互式数据可视化更加容易。其目标是支持科学研究的整个生命周期，从初始探索到出版，再到工作的复现和新扩展。

HoloViews 允许您将各种容器类型组合成用于视觉探索数据的数据结构。一些示例容器类型包括 Layout（用于将元素并排显示为单独的子图）、Overlay（用于将元素相互叠加显示）和 DynamicMap（用于自动更新并响应用户交互的动态图表）。要了解 DynamicMap 容器，请查看 https://holoviews.org/user_guide/Streaming_Data.html 和 https://holoviews.org/user_guide/Responding_to_Events.html 以观看动画示例。

HoloViews 使用 Matplotlib、Plotly 或 Bokeh 等合适的绘图库作为后端来生成最终图表。这让您可以专注于数据，而不是浪费时间编写绘图代码。作为绘图“中间人”，HoloViews 与 seaborn 和 pandas 等库集成良好，并且特别适用于使用 Datashader 等库可视化大型数据集（高达数十亿条数据，例如 https://holoviz.org/tutorial/Plotting.html）。

Python 绘图未来的一个愿景是使用一组库来简化在 Web 浏览器中处理小型和大型数据集的过程（图 16-9）。这将包括进行探索性分析、制作简单的小部件工具或构建功能齐全的仪表板。

![](img/3b0a354c7b79ca72ad906e36596b24ff_469_0.png)

图 16-9：HoloViz 维护的库 [由 holoviz.org 提供]

在这项协调工作中，HoloViews 和 GeoViews 为 Matplotlib、Bokeh、Datashader、Cartopy 和 Plotly 等库提供了一个单一、简洁且高级的 API。Panel 提供了一种统一的仪表板方法，Datashader 允许绘制非常大的数据集。Param 支持为在笔记本上下文中内外使用小部件而声明与用户相关的参数。这种安排允许您轻松在后端之间切换，而无需为每个新的绘图库学习命令。





认识到一个典型的图形是由许多视觉表示组合而成的对象，HoloViews 使以两种最常见的方式组合元素变得简单：将多个表示串联为单个图形，或在同一组坐标轴内叠加视觉元素。在制作多图图形时，HoloViews 通过自动链接每个图形中的坐标轴和选择来提供帮助。它还适用于创建动态更新的图表，尤其是使用滑块的图表。使用 Bokeh 后端时，您可以将各种小部件与缩放和平移工具结合起来，以帮助数据探索。

让我们来看一个 Jupyter Notebook 示例，该示例改编自 HoloViews 画廊（https://holoviews.org/gallery/index.html），同时使用 HoloViews 和 Panel 来生成图表。对于数据，我们将再次使用 Palmer 群岛数据集，该数据集量化了三种企鹅物种之间的形态变化。得益于 Panel，您将能够使用下拉菜单在单个图表中切换和装饰显示的数据。

```
import seaborn as sns # For access to penguins dataset.
import holoviews as hv
import panel as pn, panel.widgets as pnw
hv.extension('bokeh')
```

```
hv.opts.defaults(hv.opts.Points(height=400, width=500,
legend_position='right',
show_grid=True))
```

```
penguins = sns.load_dataset('penguins')
columns = penguins.columns
discrete = [x for x in columns if penguins[x].dtype == object]
continuous = [x for x in columns if x not in discrete]
```

```
x = pnw.Select(name='X-Axis', value='bill_length_mm', options=continuous)
y = pnw.Select(name='Y-Axis', value='bill_depth_mm', options=continuous)
size = pnw.Select(name='Size', value='None', options=['None'] + continuous)
color = pnw.Select(name='Color', value='None',
options=['None'] + ['species'] + ['island'] + ['sex'])
```

```
@pn.depends(x.param.value, y.param.value,
color.param.value, size.param.value)
```

```
def create_figure(x, y, color, size):
    opts = dict(cmap='Category10', line_color='black')
    if color == 'None':
        opts['color'] = color
    if size == 'None':
        opts['size'] = hv.dim(size).norm() * 20
    return hv.Points(penguins, [x, y], label='{} vs {}'.format(x.title(), y.title())).opts(**opts)
```

```
widgets = pn.WidgetBox(x, y, color, size, width=200)
pn.Row(widgets, create_figure).servable('Cross-selector')
```

导入 seaborn（用于数据）、HoloViews 和 Panel 后，您需要告诉 HoloViews 使用哪个绘图库。Bokeh 是默认库，但您可以通过将行更改为 hv.extension('matplotlib') 或 hv.extension('plotly')，轻松将其更改为 Matplotlib 或 Plotly。大多数情况下，更改后端不需要对其余代码进行任何更改。

下一行 ① 是可选的，但演示了 HoloViews 的一个不错功能：能够为您希望图表呈现的样式设置自己的默认值。在此示例中，您设置了图表大小、图例位置以及所有散点图使用的背景网格。

接下来，加载企鹅数据集，该数据集方便地随 seaborn 库作为 pandas DataFrame 提供。为了为用户提供菜单选项，请遍历 penguins DataFrame 中的列，并将内容分配给名为 discrete 的列表或名为 continuous 的列表。discrete 列表保存对象，例如物种名称、岛屿名称或企鹅的性别。continuous 列表用于数值数据，例如喙长和喙深。

从 ② 开始，您必须指定 Panel 小部件将为 x 轴和 y 轴以及标记大小和颜色显示哪些选项，包括最初显示的默认选项。之后，您定义一个创建图表的函数 ③ 并返回一个 HoloViews Points 元素。最后两行使用菜单小部件创建图表。

该程序的输出如图 16-10 所示。请注意图表左侧的下拉菜单和右侧的交互式工具栏。因为我们将大小和颜色的默认值设置为 'none'，所以所有点看起来都一样。

您现在可以使用菜单小部件按物种为点着色（图 16-11），这将在图表右下角生成一个图例。将大小选项设置为体重质量，可以定性地将第三个测量值纳入 2D 散点图。现在您可以看到，巴布亚企鹅明显比其他两种大。

![](img/3b0a354c7b79ca72ad906e36596b24ff_471_0.png)

图 16-10: 三种不同企鹅物种的喙深与喙长

![](img/3b0a354c7b79ca72ad906e36596b24ff_472_0.png)

图 16-11: 按物种着色并按体重大小调整的喙深与喙长

在图 16-12 中，我们使用下拉菜单更改了数据和大小参数。如您所见，这是一种无需生成大量图表即可交互式探索并熟悉数据集的绝佳方法。

![](img/3b0a354c7b79ca72ad906e36596b24ff_472_1.png)

图 16-12: 按物种着色并按鳍肢长度调整大小的喙长与体重质量

这里的关键点是，代码引用 DataFrame 来创建 HoloViews Points 元素。这个对象基本上是 DataFrame 加上关于 x 轴和 y 轴放置什么内容的知识。这使得 DataFrame 可绘制。但与其他库中的图表对象不同，hv.Points 元素保留了您的原始数据。这使得它在后续处理流水线中可用（有关动态演示，请参阅 HoloViews 展示站 http://holoviews.org/Tutorials/Showcase.html）。

正如 Plotly 拥有 Plotly Express 一样，HoloViz 库拥有 `hvPlot`，这是一个构建在 HoloViews 之上的更简单的绘图替代方案。这个完全交互式的高级 API 补充了主要基于 Matplotlib 构建的库（例如 pandas 和 GeoPandas）提供的主要静态图表，这些库需要额外库的支持才能进行交互式 Web 绘图。它专为 PyData 生态系统及其核心数据容器而设计，这些容器允许用户处理各种数据类型（图 16-13）。

![](img/3b0a354c7b79ca72ad906e36596b24ff_473_0.png)

图 16-13: hvPlot 库为 HoloViews 提供高级绘图 API。

hvPlot 库的基于 Bokeh 的交互式 API 支持平移、缩放、悬停以及可点击/可选择的图例。在以下示例中，hvPlot 与 pandas 配合使用以生成交互式图表：

```
import hvplot.pandas
from bokeh.sampledata.degrees import data as degrees

degrees.hvplot.line(x='Year', y=['Art and Performance',
    'Business', 'Biology',
    'Education', 'Computer Science'],
    value_label='% of Degrees Earned by Women',
    legend='top')
```

这与在 pandas 中绘图一样简单，但请注意图表右侧带有平移、缩放、保存和悬停图标的工具栏。后者允许您使用光标查询图表详细信息，如计算机科学变量的弹出窗口所示。使用原生 pandas 绘图时，这些选项不可用。

有关这些库的更多信息，请查看 HoloViz（https://holoviz.org/），这是一项协调工作，旨在使基于浏览器的 Python 数据可视化更易于使用、更易于学习且更强大。

## Datashader

Datashader 是一个开源库，专为可视化超大型数据集而设计。它不是将整个数据集从 Python 服务器传递到浏览器进行渲染，而是将其光栅化（像素化）为更小的热图或类似图像，然后传输该图像进行渲染。与 Matplotlib 等流行库在仅 10 万个点时就会出现性能问题不同，Datashader 可以处理数亿甚至数十亿个点。例如，图 16-14 绘制了 3 亿个数据点。

![](img/3b0a354c7b79ca72ad906e36596b24ff_474_0.png)

图 16-14: Datashader 根据 2010 年人口普查数据创建的 3 亿个数据点图表（Datashader 提供）

Datashader 使得在标准硬件（例如笔记本电脑）上处理超大型数据集成为可能。尽管计算密集型步骤是用 Python 编写的，但它们会使用名为 Numba（https://numba.pydata.org/）的工具透明地编译为机器代码，并使用 Dask 分布到多个处理器上。

Datashader 文档强调了该工具在绘图预处理阶段的功能。这意味着 Datashader 通常与其他绘图库一起使用，以处理与大型数据集相关的繁重工作。因此，尽管它更侧重于性能和效率，而不是直接生成基本统计图表，但它可以与



其他工具可帮助您绘制大型数据集——例如，在散点图中——通过处理常见的点过度重叠问题，其中分布点的密度被遮挡（图 16-15）。

![](img/3b0a354c7b79ca72ad906e36596b24ff_475_0.png)

图 16-15：Datashader（右侧）很好地处理了过度重叠的点（由 https://holoviews.org/ 提供）。

在另一个示例中，想象您正在使用 Bokeh 将数据直接复制到浏览器中，以便用户即使在没有运行实时 Python 进程的情况下也能与数据交互。如果数据集包含数百万或数十亿个样本，您将遇到 Web 浏览器的限制。但使用 Datashader，您可以将此大型数据集预渲染为固定大小的栅格图像，以捕获数据的分布。Bokeh 的交互式图则可以在缩放和平移时动态重新渲染这些图像，从而更轻松地在 Web 浏览器中处理大型数据集（图 16-16）。

![](img/3b0a354c7b79ca72ad906e36596b24ff_475_1.png)

图 16-16：使用 HoloViews + Bokeh 生成基于 Datashader 的交互式图（由 https://datashader.org/ 提供）。

您可以在 https://examples.pyviz.org/ 的“选区划分”示例中看到 Datashader 的精彩实例。Datashader 与 HoloViews 和多个绘图库协同工作，生成了休斯顿人口地图，按种族进行颜色编码，将绘图变成了精美艺术，具有令人惊叹的水彩风格渲染，必须以彩色查看才能欣赏。

有关将 Datashader 与统计图结合使用的示例，请参见 https://holoviews.org/user_guide/Large_Data.html。Datashader 的联合创建者 Peter Wang 在 https://www.youtube.com/watch?v=J3C2ruxMwV/ 上提供了该库的易于理解的视频概述。

在所有这些示例中，请注意，使用 Datashader 时您会失去一些交互性。您仍然可以缩放和平移，但如果没有特殊支持，鼠标悬停事件等将不再起作用，因为浏览器不会保留所有数据点以供检查。作为回报，您将能够可视化数百万个数据点，而无需看着您的计算机卡顿至停止。

## Mayavi 和 ParaView

一种常见的科学实践是可视化点云，例如您可能在光探测和测距（LIDAR）扫描中发现的点云。像 Matplotlib 这样的通用工作库在一定程度上能够执行此任务，但在交互式可视化点云和其他 3D 图时，性能会迅速下降。例如，如果您尝试与大量样本进行交互，Matplotlib 会很慢，甚至可能导致计算机崩溃。即使 3D 表示成功渲染，它们看起来也不会很好，您可能很难理解所看到的内容。

Datashader 可以在这方面提供帮助，但对于用于物理过程等图形密集型 3D 和 4D 可视化，您需要像 Mayavi（发音为 Ma-ya-vee）这样的专用库，它可以处理*物理定位的*规则和不规则网格数据。这在一定程度上区分了 Mayavi 和 Datashader，因为后者更专注于在*任意空间*中可视化信息，而不一定是三维物理世界。

Mayavi 是一种用于 3D 科学数据可视化的开源、通用、跨平台工具。它从设计之初就考虑了脚本化和可扩展性。您可以将 Mayavi2 导入 Python 脚本，并将其用作类似 Matplotlib 的简单绘图库。它还提供一个可独立使用的应用程序（图 16-17）。

Mayavi2 使用 Python 编写，使用强大的可视化工具包（VTK）库，并通过 Tkinter 提供 GUI。它是跨平台的，可在任何同时提供 Python 和 VTK 的平台上运行（几乎任何 Unix、macOS 或 Windows 系统）。在一定程度上，您可以在 Jupyter 笔记本中使用 Mayavi。要查看一些 Mayavi2 图示例，请访问 https://docs.enthought.com/mayavi/mayavi/auto/examples.html 的画廊。

![](img/3b0a354c7b79ca72ad906e36596b24ff_477_0.png)

图 16-7：用于 3D 可视化的 Mayavi2 应用程序。请注意右下角的 Python 控制台。

Mayavi2 的替代品是 ParaView（图 16-18）。虽然专为 3D 设计，但它也支持 2D，交互性很强，并具有 Python 脚本接口。

![](img/3b0a354c7b79ca72ad906e36596b24ff_477_1.png)

图 16-8：用于 3D 可视化的 ParaView 应用程序。请注意左下角的 Python 控制台。

ParaView 由桑迪亚国家实验室开发，而 Mayavi 是 Enthought 的产品，其 Canopy 发行版是 Anaconda 的直接竞争对手。

## 仪表板

仪表板是一种易于阅读的交互式 GUI，通常以实时呈现。仪表板通常显示在链接到数据库的单个网页上，这允许显示的信息不断更新。示例科学仪表板包括气象站、地震监测和航天器跟踪（图 16-19）。

![](img/3b0a354c7b79ca72ad906e36596b24ff_478_0.png)

图 16-9：NASA 航天器跟踪仪表板（由 https://www.nasa.gov 提供）。

仪表板可以真正提升数据的可用性和交互性，尤其是对非技术用户而言。它们还使数据可以从任何地方访问，只要您有互联网连接。在与外部各方合作或向分散的利益相关者提供结果时，这可能很重要。

仪表板需要执行多种任务，例如分析和可视化数据、监听并接受用户请求，以及通过 Web 服务器返回网页。您可以拼凑不同的库来处理这些任务，也可以直接使用专用的仪表板库。

Python 通过五个主要库支持更高级别的基于 Web 的仪表板：Dash、Streamlit、Voila、Panel 和 Bokeh（表 16-4）。这些库让您可以使用纯 Python 创建仪表板，因此您不需要学习 JavaScript 和 HTML 等底层支持语言。我们之前介绍了 Bokeh，因此这里将重点介绍其他四个。

### 表 16-4：Python 最重要的仪表板库

| 库 | 描述 | 网站 |
| :--- | :--- | :--- |
| Plotly Dash | 高级生产级/企业仪表板 | https://plotly.com/dash/ |
| Streamlit | 从多个绘图库快速轻松地构建 Web 应用 | https://streamlit.io/ |
| Voilà | 将 Jupyter 笔记本渲染为独立 Web 应用 | https://voila.readthedocs.io/ |
| Panel | 与几乎任何库一起构建交互式 Web 应用 | https://panel.holoviz.org/ |
| Bokeh | 用于大型或流式数据集的 Web 交互性 | https://bokeh.org/ |

在快速查看这四个工具之前，请注意，可以在其他库中实现仪表板的某些方面。绘图领域的老牌库 Matplotlib 支持多种 GUI 工具包接口，例如 Qt，可以生成可作为基于 Web 的仪表板替代方案的原生应用程序。虽然几个库使用 JavaScript 来帮助构建仪表板，但 Bokeh (https://bokeh-py.readthedocs.io/) 允许您使用纯 Python 构建它们。您可以将 ipywidgets 与 Jupyter Notebook 一起用于构建仪表板，但您需要使用单独的可部署服务器（例如 Voilà）来共享它。要了解更多信息，PyViz 托管了一个关于仪表板的页面，其中包括博客文章、比较文章链接以及替代或支持工具列表。您可以在 https://pyviz.org/dashboarding/ 找到它。

**注意** 我们之前介绍过的 Bokeh 包含一个小部件和应用库，以及用于图表和仪表板的服务器。它还支持大型数据集的实时流传输。但是，如果您打算使用 Bokeh 开发复杂的数据可视化，您需要一些 JavaScript 知识。Panel 基于 Bokeh 构建，就像 seaborn 基于 Matplotlib 构建一样，同样提供了一个更高级别的工具包来简化仪表板构建。它还支持除 Bokeh 之外的多个绘图库。

## Dash

Dash 是由 Plotly 开发的开源 Python 框架，作为部署 Web 分析应用程序的完整解决方案。Dash 基于 Plotly.js、React.js 和 Flask（一种从零开始构建 Web 应用的低级框架）构建。Dash 应用在 Web 浏览器中渲染，部署到服务器并通过 URL 共享。这使得 Dash 与平台无关且可在移动设备上使用。2020 年，Plotly 发布了 JupyterDash (https://github.com/plotly/jupyter-dash/)，这是一个专为从 Jupyter 环境构建 Dash 应用而设计的新库。

使用 Dash，您可以在短短几个小时内使用纯 Python 构建响应式自定义界面。顺便说一句，响应式意味着网页将在各种设备和屏幕尺寸上呈现良好。Dash 使用简单的模式来抽象掉大部分仪表板构建过程，



例如生成所需的 JavaScript、React 组件、HTML 和服务器 API。事实上，你基本上可以直接将 Plotly 图表从 Jupyter 笔记本复制粘贴到 Dash 应用中。

至于仪表板的外观，Dash 提供了一个吸引人的开箱即用默认样式表，但也允许你轻松添加第三方样式。Dash-bootstrap-components (https://dash-bootstrap-components.opensource.faculty.ai/) 是一个开源库，可更轻松地构建具有复杂、响应式布局的统一样式应用。你也可以使用 Bootswatch themes (https://www.bootstrapcdn.com/bootswatch/) 中的任何主题。这些节省时间的插件将让你轻松构建外观专业的仪表板。

由于其相对成熟、不断扩大的用户社区以及大型企业组织的采用，Dash 现在拥有大量专用模块库、众多仓库以及出色的文档和教程，以帮助构建自定义仪表板。虽然大多数科学家可能旨在生成简单的单页仪表板，但 Dash 还可以构建多页、可扩展、高性能的仪表板，能够在最终布局中融入组织风格指南。这是 Dash 与 Streamlit 和 Voila 等更友好工具的区别特征。

另一方面，Dash 主要为 Plotly 设计，尽管可以使用其他第三方绘图库（参见 https://github.com/plotly/dash-alternative-viz-demo/）。Dash 还要求你使用 HTML 和层叠样式表（CSS）语法，而这并非 Python 用户通常想要做的事情。这导致了更简单工具的开发，例如 Streamlit，我们将在下一节中介绍。

## Streamlit

Streamlit 是一个相对较新的开源库，用于快速构建吸引人的仪表板 Web 应用程序。作为一站式工具，它既处理 Web 服务也处理数据分析。

Streamlit 的简单 API 让你专注于数据分析和可视化，而不是前端和后端技术问题。共享和部署快速简便，学习曲线可以说是 Python 仪表板工具中最短的。因此，Streamlit 的受欢迎程度迅速上升，新功能不断被添加。

虽然 Dash 侧重于生产和企业环境，但 Streamlit 专为快速原型设计而设计。它让你用更少的代码做更多事情，并且与主要为 Plotly 设计的 Dash 不同，Streamlit 让你轻松混合使用来自多个库的图表，包括 Plotly、Altair、Bokeh、seaborn 和 Matplotlib。这让你可以为特定的绘图任务选择最佳工具，并允许贡献的团队成员使用他们偏好的绘图库。

对于现有的 Python 脚本，Streamlit 可以说是将它们快速轻松地转换为交互式仪表板的最佳方式。但是，它不支持 Jupyter Notebook，并且你在将代码移植到 Streamlit 时会遇到一些阻力。另一方面，它与 scikit-learn、TensorFlow/Keras、NumPy、OpenCV、PyTorch、pandas 等主要库高度兼容。如果你对 Streamlit 的设计默认值感到满意且不需要进行大量自定义，它是快速启动仪表板的绝佳选择。

## Voilà

Voilà 是一个开源库，可让你快速将 Jupyter 笔记本转换为可与他人共享的独立交互式仪表板。作为构建在 Jupyter 之上的薄层，它代表一种非常特定的用例，而不是完整的仪表板解决方案。

Voilà 允许与你的项目相关的非技术人员在不必了解 Python 或 Jupyter 或在其计算机上安装它们的情况下使用你的 Jupyter 笔记本。而且，如果你已经拥有一个包含所需所有交互功能的笔记本，那么它是将工作转换为仪表板的最短路径。

Voilà 主要关于渲染。一种常见的方法是使用 bqplot、Plotly 或 ipywidgets 等 Python 库向 Jupyter 笔记本添加交互功能（小部件），所有这些都受到 Voilà 的支持。（我们在第 5 章关于 Jupyter Notebook 中介绍了 ipywidgets。）然后你可能需要格式化笔记本以抑制和隐藏未使用的代码和 Markdown。

Voilà 运行笔记本中的代码，收集输出，并将其转换为 HTML。默认情况下，笔记本代码单元格被隐藏。输出按其在笔记本中出现的顺序垂直显示（图 16-20），但你可以使用小部件布局模板更改单元格输出的位置，例如，将它们拖动到水平配置中。然后将页面保存为 Web 应用程序，页面上的小部件可以访问底层 Jupyter 内核。

此时，仪表板仅在你的计算机上。为了让其他人访问，你需要使用 Binder、Heroku、Amazon Web Services (AWS)、Google Cloud Platform (GCP)、IBM Cloud 或 Microsoft Azure 等公共云计算平台将仪表板部署到云端。

Binder 是一个用于管理数字仓库的免费开源 Web 应用程序，是部署 Voilà 应用程序最易访问的方式之一。用例涉及研讨会、科学工作流以及团队间的精简共享。Heroku (https://www.heroku.com/) 也是技术不太娴熟者和预算有限者的不错选择。它管理支持硬件和服务器基础设施，让你专注于完善你的应用。缺点是，由于网络性能低，应用可能运行缓慢。你可以在 https://voila.readthedocs.io/en/stable/deploy.html 上查看更多部署选项。

Voilà 生成的仪表板与 Streamlit 大致相似，并且在你已准备好 Jupyter 笔记本的前提下，可能更易于使用。Jupyter 爱好者也会欣赏 Voilà 共享 Jupyter 的小部件库，而 Streamlit 则要求你学习自己的一套自定义小部件。你可以在 https://voila-gallery.org/ 上查看一些示例仪表板。

## 2. 受灾最严重的国家

![](img/3b0a354c7b79ca72ad906e36596b24ff_482_0.png)

## 3. 查看你所在国家的曲线

![](img/3b0a354c7b79ca72ad906e36596b24ff_482_1.png)

图 16-20：仪表板元素保留 Jupyter Notebook 布局（https://voila-gallery.org 提供）。

## Panel

Panel 是一个开源 Python 库，可让你通过将用户定义的小部件连接到图表、图像、表格或文本来创建自定义交互式 Web 应用和仪表板。Panel 由 Anaconda 创建和支持，是 HoloViz 统一绘图工具系列的一部分（参见图 16-9），并使用 Bokeh 服务器。

Panel 有助于支持你的整个工作流，因此你永远不需要只承诺一种使用数据和分析的方式，也不需要仅仅为了以不同方式使用代码而重写代码。你可以无缝地从在笔记本中探索数据、创建可重复步骤和讲述故事，过渡到为目标受众创建仪表板，甚至从仪表板创建笔记本。

Panel 会根据 Python 语法自动创建前端，无需你编写 HTML 或使用 CSS 创建样式表。它与 Jupyter Notebook 的集成比 Dash 或 Streamlit 更好。如果你已经在使用 Jupyter Notebook，而 Voilà 对你的需求来说不够灵活，那么 Panel 可以说是下一个选择。

与 Streamlit 类似，Panel 可与多个库的可视化协同工作，包括 Bokeh、Matplotlib、HoloViews 等，使它们单独使用或与控制它们的交互式小部件结合使用时即可立即查看。由于与 HoloViz 系列（包括 GeoViews）集成，Panel 特别适合处理地理空间数据。

Panel 对象是响应式的，会立即更新以反映其状态的变化。这使得组合可查看对象并将它们链接到简单的一次性应用以执行特定探索任务变得容易。然后你可以在更复杂的组合中重用相同的对象来构建更雄心勃勃的应用。你还可以在多个页面之间共享信息，以便构建功能齐全的多页应用。要查看一些示例仪表板以及 Panel 如何与多个绘图库协同工作，请访问 https://panel.holoviz.org/gallery/index.html。

## 选择绘图库

即使是 Python 中最简单的绘图库也需要花费一些时间和精力来学习，因此你不可能现实地全部学会。但是，既然有这么多绘图选择可用，你如何在它们之间做出选择呢？

敷衍的回答是，这取决于你想做什么。但事情不止于此。你需要超越当前的需求来考虑。明年你会做什么？你的队友和客户在使用什么？你如何为长期定位自己，以减少需要学习的库的数量？

以下各节旨在帮助你为自己选择最佳库或库的组合。它们包括我们迄今讨论过的库，并涉及以下标准：

- **数据集大小** 你需要绘制的数据点数量
- **图表类型** 你计划制作的图表类型，从统计图表到复杂的 3D 可视化
- **格式** 你计划呈现数据的方式，例如静态图表、Jupyter 笔记本、交互式仪表板等
- **多功能性** 库的功能范围，例如易用性、制作复杂图表的能力以及仪表板支持
- **成熟度** 库的年龄

对于前四个标准，我们将查看原生的开箱即用功能。虽然通过使用另一个库（例如，以启用交互性）始终可以扩展给定库的功能，但这里假设普通用户希望避免这类复杂情况。

请记住，我们只讨论最流行的绘图库的一个子集。如果你有高度专业化的要求，则需要进行在线搜索以找到最合适的可用工具。





## Size of Dataset

The most important starting consideration for choosing a plotting library is the size of the datasets that you plan to use. In today's world of big data, you can't afford poor performance or memory issues during visualization. Although there are ways to decimate and otherwise manipulate large datasets so that they behave as smaller sets, you generally want to avoid this if possible.

Figure 16-21 presents a rough range of data sizes that you can practically plot with different libraries. These are more relative than absolute, as maximum limits can depend on the type of plot you're making, the hardware you're using, browser performance, whether you're working in a Jupyter notebook, and so on.

![](img/3b0a354c7b79ca72ad906e36596b24ff_484_0.png)

*Including libraries based on Matplotlib (seaborn, pandas, and so on)

Figure 16-21: InfoVis and SciVis libraries versus size of dataset (in number of samples)

Most of the InfoVis libraries we've discussed can plot somewhere between a hundred thousand and a million data points. Bokeh supports both Canvas- and WebGL-based plotting, and the default Canvas plotting limit may be in the hundreds of thousands. But if the WebGL JavaScript API (https://get.webgl.org/) is used for Bokeh, assuming it's supported for the particular type of plot involved, the limit should be similar to that for Matplotlib and Plotly.

The SciVis libraries require Datashader, which renders plots as images. The SciVis libraries Mayavi and ParaView can handle billions of samples using compiled data libraries and native GUI apps. Because HoloViews can use Matplotlib, Bokeh, or Plotly as its plotting backend, as well as use Datashader, it can theoretically cover the whole range shown in Figure 16-21.

## Types of Plots

Knowing the types of plots that you plan to make, along with their degree of interactivity, will help you in selecting the most user-friendly tool for your needs. Figure 16-22 shows the capabilities of plotting libraries, with simple statistical plots on the left and complex 3D visualizations on the right.

| Statistical plots | Images, 2D grids, and meshes | 3D plots and meshes |
|---|---|---|
| pandas | | |
| Altair | | |
| seaborn | | |
| | Bokeh | |
| | Datashader | |
| | Plotly | Plotly* |
| | HoloViews | HoloViews* |
| | Matplotlib | Matplotlib* |
| | Mayavi, ParaView | |

*Some support for 3D surfaces and scatterplots

Figure 16-22: InfoVis and SciVis libraries versus type of plot

All of the InfoVis libraries can handle statistical plotting. Even the SciVis tools Mayavi and ParaView have this capability to some extent, though they’re hardly the best choice. Likewise, although several InfoVis libraries can generate 3D scatterplots (Figure 16-5) and meshes (Figures 16-2 and 16-6), you still need Mayavi or ParaView for high-performance visualization of large and complex 3D plots (such as Figures 16-17 and 16-18). Of the three major plotting libraries, only Bokeh has no built-in 3D capability, though it can be extended by installing other libraries.

## Format

Knowing how you will present your visualizations will help you choose a library while keeping things as simple as possible. With the exception of the specialty products like Mayavi, ParaView, and the dashboarding tools, you can use most libraries to generate static plots and images to print or use in a report. You’ll want to verify that you can output the smooth SVG format if you need it, though most support this option. Figure 16-23 shows more sophisticated options, ranging from Jupyter notebooks to highly interactive web applications viewed in a browser.

| Jupyter Notebook | Export to HTML | Native GUI app, OS-specific/locally run | Stand-alone dashboard/web app |
| :--- | :--- | :--- | :--- |
| Matplotlib* | | Matplotlib* | |
| Mayavi** | | Mayavi, ParaView | |
| Altair | | | |
| Plotly | | | Dash |
| Bokeh | | | Bokeh |
| HoloViews | | | Panel |
| | | | Streamlit |
| | | | Voila |

*Including libraries based on Matplotlib (seaborn, pandas, and so on) **with limitations

Figure 16-23: The InfoVis and SciVis libraries versus publishing format

The dashboarding libraries are displayed so that the simplest, least flexible ones are shifted to the left and the more powerful and customizable are shifted to the right. Voilà, for example, works only with Jupyter Notebook, whereas Dash can produce enterprise-level visualizations. Bokeh operates over WebSockets, a library for maintaining a persistent connection between a client and server, allowing for constantly connected sessions that you can easily use for multiple back-and-forth interactions.

## Versatility

Sometimes organically and sometimes by design, plotting libraries grow into “families” of a sort (Figure 16-24). The Plotly family, for example, has Plotly Express for quick and simple plotting, and Dash for dashboarding. In similar fashion, HoloViews has hvPlot and Panel, and pandas and seaborn make plotting with Matplotlib as easy as possible. With a truly versatile family, you can quickly produce plots using simple syntax, drop down into the core library to add sophisticated elements, and seamlessly share the result as a dashboard on the web.

Even though it’s possible to mix and match these to a point, having to learn the syntax for multiple libraries is not very appealing. Both Plotly and HoloViews give you full built-in soup-to-nuts functionality, but that doesn’t mean you’re limited to just two options. The Matplotlib family can “adopt” a dashboarding library, such as Streamlit, Panel, or Voilà, whereas Charify, Pandas-Bokeh, and hvPlot can serve as an “easy” option for Bokeh.

| Simplicity | Sophistication | Dashboarding |
| :--- | :--- | :--- |
| Altair | | |
| pandas/seaborn | Matplotlib | |
| Plotly Express | Plotly | Dash |
| hvPlot | HoloViews | Panel |
| Charify | Bokeh | Bokeh |
| | Mayavi, ParaView | |

Figure 16-24: Versatility of the InfoVis and SciVis libraries

## Maturity

Figure 16-25 captures the relative age of the plotting libraries. The longer a library has been around, the more likely it is to be reliable, well documented, and have an established user base that produces helpful tutorials, example galleries, and extensions. Over time, users encounter bugs, learn usage patterns, and share their experiences. As a result, you’ll be able to find answers to most questions at help sites like Stack Overflow (https://stackoverflow.com/).

ParaView, Matplotlib, and pandas have been around for a long time, whereas libraries like Voilà and Panel are more recent. Keep in mind that maturity is a somewhat scalable criterion. Widely popular libraries will mature quickly. A good example of this is the newer dashboarding libraries Dash and Streamlit, with rapidly growing user bases constantly adding new features and supplementing the documentation.

![](img/3b0a354c7b79ca72ad906e36596b24ff_488_0.png)

Figure 16-25: Relative age of the InfoVis and SciVis libraries

## Making the Final Choice

Although it's true that the best plotting library might be dependent on your use case as well as your background and skill level, no one wants to jump from tool to tool with each new project. Still, there's a good chance you won't be able to get by with a single visualization library, especially if you need to do a range of things, including visualizing complicated 3D simulations.

If you expect to use Python a lot, you should look for a library, such as Matplotlib, Plotly, or the HoloViz family, that covers as much area as possible in Figures 16-21 through 16-25. These libraries may be more difficult to learn, but it will be worth it in the long run.

The case for learning Matplotlib is always strong due to its maturity, versatility, good integration with the ecosystem, and the fact that so many other libraries are built upon it. As a default plotting tool, it's a safe choice, but if you strongly favor a simpler library, all is not lost. As mentioned previously, Figures 16-21 through 16-24 assume that you're using the *native capability* of the posted libraries. They further assume that you want functionality, like zooming and panning, to work out of the box. But many



其他库只需付出很少努力，就可以*扩展*其原生功能。之前，你已经看到，只需多加一行代码，HoloViews就能为pandas绘图API生成的静态图表添加交互性。

使用Anaconda，安装绘图库并在Jupyter Notebook中尝试它们非常简单。你应该花些时间利用在线教程进行实验。如果你发现自己更喜欢一个相当简单的库，或者一个这里未讨论的库，请搜索能够添加任何缺失功能的库。你可能能够拼凑出一个完美契合你需求的“弗兰肯斯坦”产品。

最后评论：HoloViz概念很有趣。其目标是为Python提供一个统一、一致且面向未来的绘图解决方案。值得认真考虑，尤其是如果你前途漫漫的话。

> **注意** 选择绘图库后，你仍需要选择一种与数据配合使用的图表类型。From Data to Viz网站（https://www.data-to-viz.com/）是一个很好的起点。在这里，你会找到一个决策树，它将帮助你根据数据集的格式确定最合适的图表。你还会找到一个“注意事项”页面，帮助你理解并避免一些最常见的数据展示错误。

## 摘要

在本章中，我们回顾了InfoVis库，用于2D或简单3D的静态或交互式数据表示，以及更复杂的SciVis库，用于物理定位数据的图形表示。由于InfoVis库处理条形图和散点图等常见显示，因此有很多库可供选择。

最流行的InfoVis库是Matplotlib。由于其成熟性和灵活性，其他绘图库（如seaborn）“封装”Matplotlib，以使其更易于使用并提供额外的主题和样式。较新的绘图库（如Bokeh、Plotly和HoloViews）提供了Matplotlib的大部分功能，但也专注于Web应用和交互式仪表板的构建。其他工具（如Datashader）满足高效绘制大量数据的需求。

选择首选绘图库是一个个人决定，受你需要完成的任务以及愿意投入的精力影响。由于大多数用户希望尽可能少地学习软件包，最佳解决方案是选择一个提供广泛图表类型、格式、数据集大小等覆盖范围的绘图“家族”。这需要与成熟（但可能已停止维护）解决方案的价值进行权衡，后者附带大量支持，而较新的、文档较不完善的库则试图提供一种经得起时间考验的无缝、整体方法。

# 17

# 地理可视化库

![](img/3b0a354c7b79ca72ad906e36596b24ff_490_0.png)

地理空间数据是指任何包含地理位置引用的数据，例如纬度和经度、街道地址和邮政编码。它对许多科学领域都很重要，包括地质学、地理学、气象学、气候学、生物学、考古学、人类学、海洋学、经济学和社会学。因此，有许多专门用于处理地理空间数据的Python库。

地理空间数据包括矢量数据和栅格数据（图17-1）。对于矢量数据，空间元素（如多边形、线和点）由x和y坐标表示。示例包括道路中心线、国家边界和星巴克门店位置。栅格数据由行和列的矩阵组成，每个单元格关联一些信息（如像素）。示例包括航空照片和卫星图像。这些数据类型可以作为图层应用于地图，让你仅显示特定任务所需的内容，例如仅使用基于矢量的街道地图进行导航。你还可以使用矢量数据计算距离和面积。

![](img/3b0a354c7b79ca72ad906e36596b24ff_491_0.png)

图17-1：使用矢量和栅格数据的组合表示世界

地理信息系统（GIS）、全球定位系统（GPS）和遥感是用于获取、处理和存储地理空间数据的技术示例。Python的灵活性使其非常适合将来自文件或数据库的这些数据整理成可用的形式。大约在2008年，ArcGIS和QGIS等主要GIS平台采用Python进行脚本编写、工具制作和分析。因此，Python现在是执行地理空间分析的主导计算机语言。和统计可视化一样，有大量Python库旨在帮助你可视化地理空间数据。

### 地理空间库

地理空间库的目的是跟踪和使用空间对象类型（如点和多边形）、空间参考系统（用于将地球曲面投影到平面上）、地理和几何格式（用于准确或快速地测量距离和面积）、常见GIS数据格式（用于输入/输出）、用于加速处理的空间索引以及地图装饰器（如国家边界和海岸线）。大多数库都允许你创建动画，要么通过将帧转换为MP4，要么直接作为实时动画。

表17-1列出了一些更重要和更流行的地理空间库，以及一些专业库。我们将在接下来的章节中对其中几个进行高层次的介绍。

### 表17-1：Python中更重要的地理空间库

| 库 | 描述 | 网站 |
|---|---|---|
| GeoPandas | GIS库，满足“带几何的pandas” | https://geopandas.org/ |
| Cartopy | 用于与Matplotlib一起进行投影感知型绘图的工具 | https://scitools.org.uk/cartopy/ |
| geoplot | Cartopy扩展 [“地理空间的seaborn”] | https://residentmario.github.io/geoplot/ |
| Plotly | 易于使用的交互式地图 | https://plotly.com/python/maps/ |
| folium | 资源占用低的易于使用的交互式地图 | https://python-visualization.github.io/folium/ |
| ipyleaflet | 基于ipywidgets的Jupyter-LeafletJS桥接器 | https://github.com/jupyter-widgets/ipyleaflet/ |
| GeoViews | 使用HoloViews和Cartopy的地理图表 | http://geoviews.org/ |
| KeplerGL | 在Jupyter中可视化大型数据集的工具 | https://docs.kepler.gl/docs/keplergl-jupyter/ |
| pydeck | 针对Jupyter优化的大规模交互性工具 | https://pydeck.gl/ |
| PyGMT | 通用映射工具的Python封装器 | https://www.pygmt.org/ |
| Bokeh | 包括Google Maps在内的响应式图表 | https://docs.bokeh.org/ |
| EarthPy | 用于处理空间数据的辅助函数 | https://earthpy.readthedocs.io/ |
| gmplot | 用于在Google Maps上绘图的类Matplotlib接口 | https://github.com/gmplot/gmplot/ |
| MovingPandas | 用于跟踪和分析移动数据的工具 | https://anitagraser.github.io/movingpandas/ |
| cuSpatial | 用于常见空间操作的GPU加速工具 | https://github.com/rapidsai/cuspatial/ |

**注意** 本章中的绘图示例旨在展示代码的复杂性和生成的图表类型。不希望你运行代码片段，因为大部分讨论的库未预安装到Anaconda中。如果你确实想自行测试，可以在各章节引用的产品网页中找到安装说明。我建议将它们全部安装在专用的conda环境中（参见第2章），而不是将其堆放在基础环境中。

### GeoPandas

GeoPandas是Python中解析地理空间数据最流行的开源库。从名称可以猜到，它扩展了pandas使用的数据类型（参见第403页的“pandas”），并使处理地理空间矢量数据类似于处理表格数据。它还能在Python中实现原本需要专用空间数据库（如PostGIS）才能完成的操作。

GeoPandas中的GeoDataFrame与pandas中的表格DataFrame非常相似，但有一个特殊的“geometry”列用于位置数据（图17-2）。

![](img/3b0a354c7b79ca72ad906e36596b24ff_493_0.png)

图17-2：几何列（方框内）将GeoDataFrame与DataFrame区分开来。

此几何列将绘制所需的几何对象类型（表17-2）和坐标（经度和纬度）捆绑在一起。

| 几何类型 | 描述 |
|---|---|
| Point | 点 |
| MultiPoint | 点集 |
| LineString | 线段 |
| MultiLineString | 连接的线段序列 |
| LinearRing | 封闭的线集合（零面积多边形） |
| Polygon | 由点序列定义的封闭形状 |
| MultiPolygon | 多边形集合 |

GeoPandas不仅使用pandas，还使用几个其他重要的开源库，为处理地理空间数据提供一个简单便捷的框架。它依赖Shapely（https://pypi.org/project/Shapely/）的功能来处理平面几何形状（如街道



中心线或国家边界多边形)，Fiona (https://pypi.org/project/Fiona/) 用于读写地理数据文件格式，pyproj (https://pypi.org/project/pyproj/) 用于处理投影，Matplotlib 用于绘图，descartes (https://pypi.org/project/descartes/) 用于将 Shapely 几何对象与 Matplotlib 集成。

因此，您只需几行代码即可从 GeoSeries 或 GeoDataFrame 绘制地图：

```
import geopandas as gpd
world = gpd.read_file(gpd.datasets.get_path('naturalearth_lowres'))
world.plot();
```

![](img/3b0a354c7b79ca72ad906e36596b24ff_494_0.png)

在此 Jupyter Notebook 示例中，world 变量表示由 GeoPandas 内部全球数据集之一创建的 GeoDataFrame。当然，此简单图表可进一步自定义。您可以传递给 Matplotlib 的样式选项（尤其是用于线条的选项）将与 plot() 方法配合使用。

以下是按国家划分人口的分级统计图示例——区域根据数据值进行着色：

```
import geopandas as gpd
world = gpd.read_file(gpd.datasets.get_path('naturalearth_lowres'))
world = world[world.name != 'Antarctica'] # Omit Antarctica.
world.plot(column='pop_est',
           legend=True,
           legend_kwds={'label': "Population by Country in Billions",
                        'orientation': "horizontal"});
```

![](img/3b0a354c7b79ca72ad906e36596b24ff_495_0.png)

将世界数据加载为 GeoDataFrame 后，过滤数据并重新绘制非常容易。在前一个图中，我们移除了南极洲，因为它没有永久人口。现在让我们通过更改一行代码来查看人口超过 3 亿的国家：

```
world = world[(world.pop_est > 300000000) & (world.name != 'Antarctica')]
```

重新运行代码块仅显示中国、印度和美国：

![](img/3b0a354c7b79ca72ad906e36596b24ff_495_1.png)

历史上，您只能使用 GeoPandas 绘制静态地图。现在，多亏了用于底图的 Contextily (https://github.com/geopandas/contextily) 和用于 Jupyter 中交互式 Matplotlib 图表的 IPYMPL (https://github.com/matplotlib/ipympl)，可以使用 GeoPandas 制作交互式地图。同样，基于 HoloViews 构建的 hvPlot（参见第 16 章）使用基于 Bokeh 的交互式绘图 API，为 pandas 和 GeoPandas 输出添加缩放、平移、查询、滑块和可点击图例（图 17-3）。

![](img/3b0a354c7b79ca72ad906e36596b24ff_496_0.png)

图 17-3：带有工具栏和滑块小部件的交互式 hvPlot [holoviz.org 提供]

安装并导入 Contextily 库后，GeoPandas 可以支持基于瓦片的地图以及前面显示的基于轮廓的地理地图。瓦片地图（或 Web 地图瓦片）是通过在 Internet 上无缝连接数十个单独请求的图像或矢量数据文件在浏览器中显示的地图。Google Maps 中的街道和地形图层是基于瓦片地图的常见示例。Contextily 提供对 OpenStreetMap 和 Stamen 等流行瓦片源的便捷访问，让您添加类似于 Google Maps 的背景（图 17-4）。

![](img/3b0a354c7b79ca72ad906e36596b24ff_496_1.png)

图 17-4：日本东京部分区域的瓦片地图

与 pandas 类似，GeoPandas 在单个核心上运行，但也支持空间索引，这是一种在查询大型地理空间数据集时可显著提升性能的技术。在某些情况下，GeoPandas 可以自动生成空间索引，在其他情况下则可以手动生成，方法是让您在 GeoDataFrame 上调用 sindex 属性。此外，一个名为 geofeather (https://pypi.org/project/geofeather/) 的新库可以显著加快读写标准空间文件格式（例如 shapefile）的速度。

如果您不打算执行复杂的数据转换或处理数百万条记录，GeoPandas 是一个很好的通用工具。使用此工具绘图需要了解相当晦涩的 Matplotlib 语法，并且需要插件来添加交互性。GeoPandas 最适合处理矢量数据，但您也可以使用 rasterio (https://rasterio.readthedocs.io/en/latest/) 执行有限的栅格处理。幸运的是，许多其他地理空间库与 GeoPandas 配合良好，因此您可以选择在 GeoPandas 中组织数据，并使用其他工具进行绘图。

## Cartopy

Cartopy 是一个用于制作地图和执行地理空间分析的开源库。它专为科学家设计，由活跃的开发社区维护。Cartopy 是 Python 标准绘图库 Matplotlib 的扩展，并使用其他库，包括 NumPy、Shapely 和 PROJ.4。

Cartopy 以非常“投影感知”而自豪。也就是说，它可以处理大量投影（图 17-5），并在点、线、矢量、多边形和图像之间在这些投影中进行转换。它还与 GeoPandas 配合良好，让您能够轻松创建制图准确的地图，并且比单独使用 GeoPandas 更容易使用栅格数据。如果您使用 Matplotlib 进行基本绘图，Cartopy 可让您以很少的额外努力将技能扩展到制图领域。

![](img/3b0a354c7b79ca72ad906e36596b24ff_497_0.png)

图 17-5：Cartopy 中可用的众多地图投影中的一些

与许多其他地理空间库一样，您只需几行代码即可制作基本地图：

```
import cartopy.crs as ccrs
import matplotlib.pyplot as plt
ax = plt.axes(projection=ccrs.Robinson())
ax.coastlines()
plt.show()
```

![](img/3b0a354c7b79ca72ad906e36596b24ff_498_0.png)

根据您的设置，Cartopy 可以快速绘制多达一百万个点，但处理更大的数据集时性能会明显下降。您可以在其画廊页面 (https://scitools.org.uk/cartopy/docs/latest/gallery/index.html) 上查看更多 Cartopy 绘图示例，并在 https://scitools.org.uk/cartopy/docs/latest/crs/projections.html 上查看支持的地图投影列表。

## Geoplot

Geoplot 是一个相当新的高级开源地理空间绘图库。作为 Cartopy 和 Matplotlib 的扩展，它声称是地理空间领域的“seaborn”，这意味着它在底层库之上构建，以使映射变得容易。

Geoplot 设计为与 GeoPandas 输入配合良好，并提供一系列易于使用的地理空间可视化（大概是您所需的 90%）。而且，由于 geoplot 基于 Cartopy 构建，它可以利用 Cartopy 的广泛地图投影列表。

geoplot 的一个突出功能是 cartogram，一种主题地图，用于多边形（如省份或州），其地理尺寸被扭曲为与所选变量（如人口、国内生产总值或肥胖率）成比例。在 geoplot 绘图参考页面的以下示例中，您使用 geopandas 和 geoplot 的原生数据集之一 contiguous_usa，可以轻松生成美国各州人口的 cartogram：

```
import geopandas as gpd
import geoplot as gplt
import geoplot.crs as gcrs
contiguous_usa = gpd.read_file(gplt.datasets.get_path('contiguous_usa'))
gplt.cartogram(contiguous_usa, scale='population',
projection=gcrs.AlbersEqualArea(),
color='black');
```

![](img/3b0a354c7b79ca72ad906e36596b24ff_499_0.png)

在此 cartogram 中，人口最多的州加利福尼亚州显示为真实大小。其余州根据其人口的相对大小按比例缩小。

Geoplot 还允许您生成 Sankey 图。这是一种流程图，其中线条和箭头的宽度与所可视化的移动量成比例，例如城市街道上的交通流量（图 17-6）。最著名的 Sankey 图描绘了拿破仑臭名昭著的俄国战役及其从莫斯科撤退。

![](img/3b0a354c7b79ca72ad906e36596b24ff_499_1.png)

图 17-6：华盛顿特区街道按平均每日交通量绘制的 Sankey 图（geoplot 提供）

与 GeoPandas 类似，geoplot 仅制作静态地图。但是，通过一些额外工作，例如将图表写入 HTML 并使用 mplleaflet 库，您可以启用缩放和平移等交互性。

如果您愿意放弃大量设计控制权，Geoplot 可让您轻松制作地图。要超越基本功能并制作高度自定义的地图，您需要熟悉 Matplotlib。而且，尽管核心文档还不错，但 geoplot 的不成熟意味着您可能难以找到匹配特定用例的教程或示例。Geoplot 也处于“维护”状态，没有计划新功能。

## Plotly

在第 16 章中介绍的 Plotly 和 Plotly Express 具有广泛的地理空间数据可视化功能。它们提供许多映射选项，且 Plotly Express API 易于使用。您可以用一行代码制作动画分级统计图，并使用 Dash 将其部署到 Web。

Plotly 地图适用于快速探索数据、识别异常值和识别趋势。您可以使用 GeoPandas 的便利性，或者如果列中有纬度和经度，可以直接从 pandas DataFrame 绘制。以下 Jupyter Notebook 示例使用 Plotly Express，仅用几行代码就将 Plotly 的全球火山数据集转换为高度交互的图表。

```
import pandas as pd
import plotly.express as px

f = "https://raw.githubusercontent.com/plotly/datasets/master/volcano_db.csv"
df = pd.read_csv(f, encoding="iso-8859-1")

fig = px.scatter_geo(data_frame=df,
                     lat="latitude",
                     lon="longitude",
                     hover_name="Type",
                     hover_data={"Country":False,
                                 "Volcano Name":True},
                     symbol="Type",
                     color="Type",
                     projection="orthographic")

fig.show()
```

- 类型
- 盾状火山
- 成层火山
- 破火山口
- 火山场
- 海底火山
- 成层火山
- 盾状
- 复合火山
- 裂缝喷口
- 复合火山
- 火山碎屑盾状火山
- 熔岩穹丘
- 未知
- 火山碎屑锥
- 火山渣锥
- 火山锥
- 火山渣锥
- 熔岩穹丘
- 熔岩锥

![](img/3b0a354c7b79ca72ad906e36596b24ff_501_0.png)

大部分代码由导入库 ① 和在执行实际绘图之前加载数据 ② 组成。在此图中，您可以使用光标抓取并旋转地图，仿佛它是一个真实的三维地球仪。您可以将光标悬停在火山标记上，弹出一个窗口，列出火山类型以及其他信息，如位置、国家和名称。您还可以选择使标记可点击，这样只有在您故意使用鼠标按钮时，弹出窗口才会出现。

如果您查看此图的右上角，将看到一个工具栏，可让您截图、平移、缩放等。这些工具非常有帮助，尤其是在您需要解析紧密排列的数据点时，例如冰岛的众多火山（图 17-7）。

图 17-7：Plotly Express 在适当的缩放级别重新采样数据。

![](img/3b0a354c7b79ca72ad906e36596b24ff_501_1.png)

您还可以使用 Plotly 创建 3D 表面图，其自动工具栏允许围绕多个轴进行旋转。以下是单个火山的示例：

```
import pandas as pd
import plotly.graph_objects as go
df = pd.read_csv(
    "https://raw.githubusercontent.com/plotly/datasets/master/volcano.csv"
)
fig = go.Figure(data=[go.Surface(z=df.values)])
fig.update_layout(
    title='Volcano',
    autosize=False,
    width=600, height=600,
    margin=dict(l=65, r=50, b=65, t=90)
)
fig.show()
```

![](img/3b0a354c7b79ca72ad906e36596b24ff_502_0.png)

## 火山

![](img/3b0a354c7b79ca72ad906e36596b24ff_502_1.png)

与大多数其他地理空间库一样，Plotly 和 Plotly Express 支持基于图块的地图（见图 17-4），用于添加街道、地形、影像等。与 GeoPandas 不同，您可以直接访问这些地图，而无需单独的库，例如 Contextily。

如果您想快速构建交互式图表，可以通过将光标悬停在区域上来查询地图，或者将滑块等用户输入小部件放置与地图相同的屏幕上，那么 Plotly 和 Plotly Express 是可靠的选择。借助 Plotly 的 Dash 库（请参见第 446 页的“Dash”），您可以无缝地将工作转换为仪表板。

## folium

开源的 folium 库可让您使用 Leaflet.js 可视化地图，Leaflet.js 是一个功能强大的 JavaScript 库，用于在大多数移动和桌面平台上构建交互式 Web 映射应用程序。folium 最初于 2013 年发布，非常受欢迎，因此，您可以在互联网上找到大量资料，帮助您学习如何使用它并根据自己的需求对其进行自定义。

使用 folium，您可以从 OpenStreetMap、Mapbox 和 Stamen 等映射服务中选择多个图块集。图块集是栅格或矢量数据的集合，被分割成均匀的正方形图块网格，最多包含 22 个预设缩放级别。它们让您可以毫不费力地制作精美的 Leaflet 地图：

```
import folium
map = folium.Map(location=[29.7, -95.2147])
map
```

![](img/3b0a354c7b79ca72ad906e36596b24ff_503_0.png)

此 Jupyter Notebook 示例默认使用 OpenStreetMap 图块。地图中心的位置坐标为纬度和经度（这可能会让您困惑，因为许多库使用现代的经度-纬度顺序）。您可以使用 LatLong.net（https://www.latlong.net/geo-tools）等工具查询地址的这些值，也可以简单地在线搜索地理特征的坐标。您还可以使用光标查询 folium 地图以获取此信息。此地图也可缩放；当您放大时，将获得越来越详细的信息，直到耗尽可用图块集的缩放级别。

folium 的另一个优势是其对标记的支持。您可能见过这些泪滴形图标，用于在 Google 地图上标识搜索位置。Folium 自带多个预定义标记，还允许您通过使用图像或访问免费图标库来构建自定义标记。您还可以包含带有内容的弹出窗口。让我们看一个示例：

```
import folium

map = folium.Map(location=[37.15, -111.1], tiles='stamen terrain')
folium.Marker(location=[37.1, -111.7],
popup='Water Sample #2',
icon=folium.Icon(color='black')).add_to(map)
map
```

![](img/3b0a354c7b79ca72ad906e36596b24ff_504_0.png)

此代码使用描绘犹他州 Lake Powell 周边区域的“Stamen Terrain”图块。标记代表水质样本的位置，单击它会显示样本编号。

现在让我们重新审视在“Plotly”第 467 页中使用的火山数据集。如果您正在运行代码，可以从 Free onlinewebfonts.com（https://onlinewebfonts.com/fonts）或 Iconfinder（https://iconfinder.com）等网站下载火山图标。

```
import pandas as pd
import folium
from folium import plugins

f = "https://raw.githubusercontent.com/plotly/datasets/master/volcano_db.csv"
df = pd.read_csv(f, encoding="iso-8859-1")
map = folium.Map(tile='Stamen Terrain', control_scale=True)
for index, row in df.iterrows():
volcano_icon = folium.features.CustomIcon('volcano_icon.png',
icon_size=(25, 25))
folium.Marker(location=[row['Latitude'], row['Longitude']],
popup=row['Type'],
icon=volcano_icon,
tooltip=[row['Type'],
         row['Country'],
         row['Volcano Name']])
.add_to(map)
mini_map = folium.Map()
map.add_child(mini_map)
map
```

此脚本生成另一张火山位置世界地图。图 17-8 是此图放大到冰岛的视图，类似于图 17-7。请注意自定义火山图标、地形背景、悬停窗口、右下角的索引地图以及左下角的比例尺。只需几行代码即可完成。

![](img/3b0a354c7b79ca72ad906e36596b24ff_505_0.png)

图 17-8：使用 folium 绘制的冰岛火山

由于 folium 嵌入了大量信息，文件大小可能会变得非常大。例如，前面的代码生成了一个 138MB 的 Notebook 文件。将 folium 与流行的 GeoPandas 库相结合，是可视化地理参照数据的绝佳方法。假设您正在研究法国巴黎周围的城市“热岛”效应。您已记录了城市以东的数千个温度测量值，并使用 GeoPandas 处理这些数据。使用 folium 热图，测量值将根据地图的缩放级别进行聚合或分离（图 17-9）。您还可以添加时间序列，从而可以查看一天、一个月、一年等内的温度变化。借助 folium 的 MarkerCluster 插件，您可以将此技术应用于单个标记。只是不要尝试添加图例；folium 对此功能的支持仅限于分级统计图。

![](img/3b0a354c7b79ca72ad906e36596b24ff_506_0.png)

图 17-9：温度数据热图，缩小视图 [左] 与放大视图 [右]

folium 库的设计旨在实现简洁、高性能和易用性。通过结合 GeoPandas 等 Python 库的数据分析能力与 Leaflet.js 的映射优势，folium 可让您生成具有多层数据表示的地图。包含街道图和地形图等有用背景非常简单，并且有许多插件可用于扩展 folium 的功能（请参见 https://python-visualization.github.io/folium/plugins.html#folium-plugins/）。

## ipyleaflet

ipyleaflet 开源交互式小部件库基于 ipywidgets（https://github.com/jupyter-widgets/ipywidgets/）。与 folium 类似，ipyleaflet 封装了 Leaflet.js，将映射功能带到 Jupyter Notebook 和 JupyterLab。虽然 folium 被认为更易于使用，但 ipyleaflet 被认为更具可定制性，并提供了更多交互途径。

ipyleaflet 中的所有内容（如图块地图和标记）都是交互式的，您可以从 Python 或 Notebook 界面动态更新属性。由于 ipyleaflet 基于 ipywidgets 构建，您可以编写使用小部件来捕获用户输入的程序。

假设您正在编制陆地撞击坑的统计数据。在此示例中，您使用度量控制小部件和鼠标交互式查找乍得共和国 Aorounga 陨石坑的半径和面积：

```
from ipyleaflet import Map, MeasureControl, basemaps

m = Map(basemap=basemaps.OpenTopoMap, center=(19.0933, 19.2431), zoom=11)
measure = MeasureControl(position='bottomleft',
    active_color = 'black',
    primary_length_unit = 'kilometers')

m.add_control(measure)
measure.completed_color = 'red'

m
```


![](img/3b0a354c7b79ca72ad906e36596b24ff_507_0.png)

![](img/3b0a354c7b79ca72ad906e36596b24ff_507_1.png)

点击地图上的方形图标可激活“测量距离和面积”工具。然后，您可以点击两个位置以获取它们之间的线性测量值，或绘制多边形以获取面积，如前面的示例所示。您甚至可以自定义单位。

另一个有趣的控件选项是 SplitMap，它允许您在同一位置比较不同的图层组合。假设您正在研究欧洲的夜景，并好奇是哪个城市造成了明亮的灯光聚集。只需几行代码，您就可以生成一个双层显示来回答这个问题：

```python
from ipyleaflet import Map, basemaps, basemap_to_tiles, SplitMapControl

m = Map(center=(42.6824, 36.5581), zoom=5)
left_layer = basemap_to_tiles(basemaps.Esri.WorldStreetMap)
right_layer = basemap_to_tiles(basemaps.NASAGIBS.ViirsEarthAtNight2012)
control = SplitMapControl(left_layer=left_layer, right_layer=right_layer)
m.add_control(control)
m
```

![](img/3b0a354c7b79ca72ad906e36596b24ff_508_0.png)

前面的代码生成一个“分割”地图，左侧是城市和街道，右侧是夜间卫星视图。您可以抓取屏幕中心的圆形“|||”标记并将其拖动到每一侧，以牺牲另一张地图的代价来扩展其中一张地图（图 17-10）。这样，您无需将一张地图与另一张地图合并或调整上层地图的透明度，就可以在夜间地图下方窥视城市和道路。您还可以放大以查看较小的城市。

![](img/3b0a354c7b79ca72ad906e36596b24ff_508_1.png)

图 17-10: 将 SplitMap 边界拖动到右侧

放大镜是一个特别有趣的功能，它允许您在不更改地图整体缩放级别的情况下查看详细信息。激活后，您只需用光标在地图上移动一个圆圈，即可在圆圈内获得放大视图（图 17-11）。它适用于任何缩放级别和所有可用的基础地图。

![](img/3b0a354c7b79ca72ad906e36596b24ff_509_0.png)

图 17-11: ipyleaflet 中的放大镜选项

许多此类功能，连同标记聚类等功能，在 folium 中也可用，尽管您可能需要使用插件（https://python-visualization.github.io/folium/plugins.html#folium-plugins）来复制在 ipyleaflet 中可以完成的操作。但是，这种功能重叠不包括将用户交互（例如选择）传回 Python 以进行进一步处理的方式，因为 folium 仅提供从 Python 到 JavaScript 地图的单向路径。

**注意** 与 ipyleaflet 类似，Jupyter-gmaps（https://github.com/pbugnion/gmaps/）也基于 Jupyter 交互式小部件框架构建，但它连接的是 Jupyter 和 Google Maps，而不是 Leaflet.js。

## GeoViews：HoloViz 方法

HoloViz 维护的库（在第 16 章中讨论，请参见图 16-9）为处理地理空间数据提供了统一的解决方案。这包括仪表板和其他类型的交互式可视化。在这组开源库中，HoloViews 为地理空间数据提供了大量支持，包括执行基本地球科学工作的能力。

对于更高级的工作，尤其是涉及地图投影的工作，HoloViews 包含一个名为 GeoViews 的专用地理空间库。GeoViews 构建在 HoloViews 之上，地理图表类型基于 Cartopy 库，可以使用 Matplotlib 或 Bokeh 作为绘图后端。

GeoViews 允许您处理大型多维地理数据集，快速可视化子集或组合，并访问底层原始数据。它设计用于与 Iris 和 xarray 库协同工作，并可以接受多种数据格式，包括 NumPy 数组、pandas DataFrames 和 GeoPandas GeoDataFrames。在这些情况下，数据被包装在 HoloViews 或 GeoViews 对象中，该对象提供即时交互式可视化（请参见第 436 页的“HoloViews”）。地理投影使用广泛的 Cartopy 坐标参考系统。

与其他地理空间库一样，GeoViews 让您访问各种有用的数据库、多边形集（例如国家边界）以及街道和地形的瓦片地图。只需几行代码即可制作图表，如官方网页上的这个 Jupyter Notebook 示例所示：

```python
import geoviews as gv
import geoviews.feature as gf
from cartopy import crs

gv.extension('bokeh')
(gf.ocean + gf.land + gf.ocean * gf.land * gf.coastline * gf.borders).opts(
    feature=[], projection=crs.Geostationary(), global_extent=True, height=325
).cols(3)
```

![](img/3b0a354c7b79ca72ad906e36596b24ff_510_0.png)

GeoViews 对 GeoPandas 数据结构的支持允许轻松绘制 shapefile 和分级统计图。以下是使用 GeoPandas 数据集绘制人类人口分级统计图的示例：

```python
import geopandas as gpd
import geoviews as gv
from cartopy import crs

gv.extension('bokeh')
gv.Polygons(gpd.read_file(gpd.datasets.get_path('naturalearth_lowres')),
            vdims=['pop_est', ('name', 'Country')]).opts(width=600,
            projection=crs.Robinson())
```

![](img/3b0a354c7b79ca72ad906e36596b24ff_511_0.png)

最后，这里是一个带有变化的火山示例。因为 GeoViews 是 HoloViz 的一部分，您可以选择使用 hvPlot 进行绘图，我个人觉得它更易于使用（很像 Plotly Express 与 Plotly 的关系）：

```python
import pandas as pd
import holoviews as hv
import hvplot.pandas

f = "https://raw.githubusercontent.com/plotly/datasets/master/volcano_db.csv"
df = pd.read_csv(f, encoding="iso-8859-1")

# Reassign the dataframe with only 3 volcano types:
df = df[(df['Type'] == 'Cone') |
        (df['Type'] == 'Stratovolcano') |
        (df['Type'] == 'Shield volcano')]
marker = hv.dim('Type').categorize({'Cone': 'triangle',
                                    'Shield volcano': 'circle',
                                    'Stratovolcano': 'square'})

size = hv.dim('Type').categorize({'Cone': 6,
                                  'Shield volcano': 5,
                                  'Stratovolcano': 4})

df.hvplot.points('longitude', 'latitude',
                 color='Type',
                 marker=marker,
                 size=size,
                 hover_cols=['Volcano Name'],
                 coastline=True)
```

在这种情况下，除了盾状火山、复式火山和锥状火山之外的所有火山类型都已从 DataFrame 中删除。然后对地图进行了自定义，以使用独特的形状、大小和颜色绘制这些火山类型。虽然此处未显示，但您也可以选择分配默认形状和大小。

请注意右侧的工具栏，其中带有平移、缩放、保存等图标，以及可自定义的悬停窗口。不幸的是，没有工具可以在正射投影中旋转地球，如您在 Plotly Express 中所做的那样，因为它仅使用 Bokeh 而不是 Plotly 作为绘图后端。

GeoViews 的一个主要卖点是，它是一个整体的、面向未来的解决方案的一部分，旨在满足您的所有绘图和制图需求。缺点是，与其他库相比，文档有些有限。

## KeplerGL

KeplerGL JupyterLab 扩展是一个高级开源地理空间库，构建在 Mapbox GL（https://www.mapbox.com/）和 deck.gl（https://deck.gl/）之上。后者是一个由 WebGL（GPU）驱动的框架，用于使用分层方法直观地探索大型数据集。它拥有广泛的图层类型目录，用于位图、图标、点云、网格、等高线、地形等（请参见 https://deck.gl/docs/api-reference/layers/）。

Uber 开发了 KeplerGL（https://kepler.gl/）作为一种基于 Web 的工具，以便不同经验和技能水平的用户更容易地创建有意义的数据可视化。它专为处理大型地理空间数据集而设计，尤其是与移动性相关的数据集。它包括令人印象深刻的功能，包括一个 GUI（图 17-12），允许您拖放数据集、使用内置的时间序列动画、以 3D 可视化、处理数百万个数据点、即时执行空间聚合，并通过调整颜色、更改大小、过滤等来自定义地图。





![](img/3b0a354c7b79ca72ad906e36596b24ff_513_0.png)

图 17-12: 用于自定义地图的 KeplerGL 界面在 JupyterLab 中运行 (KeplerGL 提供)

在 Jupyter 中运行 KeplerGL GUI 时，您可以完全摆脱 Python。您可以将数据文件拖放到浏览器中，使用不同的地图图层对其进行可视化，通过筛选和聚合来探索它，并最终将最终可视化导出为静态地图或动画视频。该网站将引导您完成地图制作工作流 (https://docs.kepler.gl/docs/user-guides/b-kepler-gl-workflow/) 并向您展示如何使用 GUI 友好的菜单 (图 17-13)。

![](img/3b0a354c7b79ca72ad906e36596b24ff_513_1.png)

图 17-13: 用于选择地图图层类型的 KeplerGL 界面菜单 (KeplerGL 提供)

KeplerGL 提供了一组 Mapbox 底图，用于背景，包括陆地、水域、道路、建筑物足迹、3D 建筑和标签。您必须注册 Mapbox，免费计划每月附带 50,000 次地图下载，足以满足大多数小型应用程序的需求。您还受限于使用 CSV、GeoJSON、pandas DataFrame 或 GeoPandas GeoDataFrame 格式的数据，这排除了实时流式传输。

设置和使用 KeplerGL 比其他地理空间库要复杂一些。它在 JupyterLab 中运行，并且（目前）必须使用 Python 的标准包管理器 (pip) 进行安装，而不是使用 conda 或 conda-forge。

## pydeck

pydeck 图形库是一组 Python 绑定，针对 Jupyter Notebook 环境进行了优化，用于使用 deck.gl 制作空间可视化。

如前一节所述，deck.gl 是一个由 WebGL 驱动的框架，用于分层方式直观探索大型数据集。

pydeck 库让您在 Python 中访问完整的 deck.gl 图层目录。您可以在不使用大量 JavaScript 的情况下创建精美的 deck.gl 地图 (图 17-14)，并可以将这些地图嵌入 Jupyter 笔记本或导出为独立的 HTML 文件。该库设计为与流行的 JavaScript 底图提供商协同工作，尤其是 Mapbox，但其他地图瓦片解决方案（如 OpenStreetMap）可能具有不同级别的兼容性。

![](img/3b0a354c7b79ca72ad906e36596b24ff_514_0.png)

图 17-14: 英国人身道路交通事故 (https://pydeck.gl/gallery/hexagon_layer.html)

Pydeck 支持对 2D 和 3D 中数十万个可视化数据点进行大规模更新，例如颜色更改或数据修改。并且，与 ipyleaflet 类似，它支持双向通信，通过该通信，可视化中选定的数据可以传回 Jupyter Notebook 内核。例如，您可以将从政府来源加载到地图中的几何数据传递到 pandas DataFrame。

让我们再次访问我们的火山数据库。以下在 Jupyter 笔记本中输入的代码片段将数据加载为 pandas DataFrame，然后生成一个聚焦于非洲之角的全球地图：

```python
import pandas as pd
import pydeck as pdk

f = "https://raw.githubusercontent.com/plotly/datasets/master/volcano_db.csv"
df = pd.read_csv(f, encoding="iso-8859-1")
layer = pdk.Layer("ScatterplotLayer",
                  df,
                  get_position=['Longitude', 'Latitude'],
                  auto_highlight=True,
                  get_radius=10_000,
                  radius_min_pixels=1,
                  radius_max_pixels=10_000,
                  get_fill_color=[255, 255, 255],
                  pickable=True)
view_state = pdk.ViewState(longitude=42.59, latitude=11.82,
                           zoom=5, min_zoom=1, max_zoom=8,
                           pitch=0, bearing=0)
r = pdk.Deck(layers=[layer],
             initial_view_state=view_state)
r.to_html("scatterplot_layer.html")
```

![](img/3b0a354c7b79ca72ad906e36596b24ff_515_0.png)

导入库并将 CSV 文件读取为 DataFrame 后，您调用 pydeck 的 Layer 方法并选择散点图层 ①。在此过程中，您还将点的半径设为 10 km，将它们着色为白色，并使其“可选取”，以便您可以将光标悬停在每个点上以查看 DataFrame 中的关联数据（如地图上“Dama Ali”火山所示）。

接下来，您需要设置 view_state，它告诉 pydeck 将地图居中在何处、缩放多远，以及俯仰角和方位角 ②。最后两个参数让您生成倾斜视图，如图 17-14 所示。最后，您告诉 pydeck 如何渲染地图并将其保存为 HTML 文件 ③。

如果您玩这个示例几分钟，一些问题会变得明显。要为每种火山分配唯一颜色，您需要使用以下代码在 DataFrame 中创建一个新列：

```python
color_lookup = pdk.data_utils.assign_random_colors(df["Type"])
df["color"] = df.apply(lambda row: color_lookup.get(row["Type"]), axis=1)
```

同样，如果您想要图例，则需要使用 Matplotlib 等外部库来制作一个（搜索 matplotlib.pyplot.colorbar），然后将其渲染在 pydeck 可视化旁边。比较 Plotly Express 和 hvPlot 示例，在这两个示例中，这两项任务要么极其直观，要么完全自动化。

这些问题部分归因于 pydeck 的不成熟，在您阅读本文时可能会得到解决。然而，目前的要点是 pydeck 最适合用于大型数据集的数据分析用例——这也是它擅长的领域。

使用 pydeck，您可以使用 Python 访问 Google Earth Engine (https://earthengine.google.com/)，这是一个用于处理卫星图像和其他地球观测数据的云计算平台。Earth Engine 托管了一个多拍字节的地理空间数据集和卫星图像目录，其中包括可追溯至 40 多年前的历史地球图像。它每天摄取图像，将其存储在公共数据存档中，然后免费提供给学术、非营利、商业和政府用户进行全球规模的数据挖掘。

除了允许访问大量地理空间数据仓库外，Earth Engine 还提供分析大型数据集所需的计算能力、API 和其他工具。根据网站介绍，这些工具提供行星规模的分析能力，使科学家、研究人员和开发人员能够检测变化、绘制趋势图并量化地球表面的差异。

pydeck-earthengine-layer 包装器 (https://github.com/UnfoldedInc/earthengine-layers/tree/master/py/) 使用 Earth Engine API 的 deck.gl 图层将 pydeck 连接到 Google Earth Engine (https://earthengine-layers.com/)。这使得使用 Python 可视化巨大的地理空间数据集成为可能。该 pydeck 包装器于 2020 年发布，可以通过 conda-forge 轻松安装。要使用它，您需要使用启用 Earth Engine 的 Google 帐户进行身份验证（您可以在 https://earthengine.google.com/new_signup/ 注册）。

尽管 Earth Engine 可视化通常基于栅格，但 pydeck 让您能够混合栅格和矢量图形，从而开辟新的可视化机会。您可以添加交互性，例如基于悬停的工具提示，并可以将 Earth Engine 数据解释为地形高度以以 3D 显示它们。您甚至可以使用 Earth Engine 平台 (https://earthengine.google.com/platform/) 上传和操作您自己的数据集。

为了帮助您入门，Earth Engine 自带许多预打包的数据集 (https://developers.google.com/earth-engine/datasets/) 和示例案例研究 (https://earthengine.google.com/case-studies/)。使用 pydeck 和 Earth Engine，您可以监测降雨和洪水、植被变化、森林火灾和森林砍伐、城市蔓延等，而无需将数千张卫星图像下载到您的计算机上。

如果您预计要定期处理“行星规模”数据集，pydeck 是一个绝佳的解决方案。它比 KeplerGL 更容易安装，因为您可以使用 conda-forge。尽管它在处理较小数据集时制作快速简单的图表方面无法与 Plotly Express 或 hvPlot 竞争，但随着产品成熟，这一差距应该开始缩小。

## Bokeh

Bokeh 在第 16 章中介绍，是 Python 的主要绘图库之一。与 Matplotlib 和 Plotly 库一样，它自带地理空间功能 (https://docs.bokeh.org/en/latest/docs/user_guide/geo.html)。

Bokeh 可以接受来自多个来源的地理空间数据，包括 GeoPandas 和 GeoJSON。它还可以使用 Web 墨卡托投影的 XYZ 瓦片服务。使用 gmap() 方法，您可以在 Google 地图上绘制图形，但必须将 Google API 密钥传递给该方法，并且 Bokeh 与 Google 地图的任何使用都必须在 Google 的服务条款范围内。

尽管 Bokeh 让您可以复制其他库中可用的地理空间功能，例如分区图、热图、地图瓦片等，但您可能会发现该过程更加困难。用户的常见抱怨是文档和学习资源有限。初学者也可能会在“中级”API 上遇到困难，这个 API 并不算困难，但也不算容易。这可以通过使用 hvPlot 等高级 API 来一定程度缓解，hvPlot 将 Bokeh 用作其绘图后端。

## 选择 GeoVis 库

到此为止，您可能已经得出结论，在 Python 中选择任何类型的可视化库就像购买新车一样。您永远无法在一个地方获得所有想要的功能，对于每个非常有用的功能，都有一个抵消的限制迫使您做出妥协。

然而，有希望的是：得益于 Contextily、IPYMPL、hvPlot 等“桥接”库，地理空间绘图库之间的界限变得越来越模糊。此外，大多数库都可以与 GeoPandas（Python 解析地理空间数据的主力库）一起使用，Datashader 等库可以帮助绘制大型数据集。

尽管如此，仍有一些重要差异可以帮助您决定使用哪个库或哪些库。如前一章所述，成熟度可以是绘图库之间的区分因素。图 17-15 显示了截至 2022 年各种 GeoVis 库的年龄。此图与图 16-26 采用相同的比例，如果您比较两者，您会发现即使是最古老的 GeoVis 库，其年龄也不到最古老的 InfoVis 和 SciVis 库的一半。





![](img/3b0a354c7b79ca72ad906e36596b24ff_518_0.png)

### 图 17-15：GeoVis 库的相对年龄

尽管如此，围绕 GeoPandas、folium 和 Plotly 等成熟且广泛使用的库的讨论量很大，这意味着你会找到大量关于如何使用它们的材料。它们经过了更多实战检验，你不太可能是第一个遇到令人沮丧的错误或致命限制的人。同时，一些较新的库也有“老骨头”。例如，geoplot 基于 Cartopy 构建，GeoViews 基于 HoloViews 和 Cartopy 构建，这两个库的用户数量都是 GeoViews 本身的 10 倍。一个库是否成熟且被广泛使用，在一定程度上取决于它构建所依赖的库。

为了进一步区分各个库，让我们关注其强项。本书假设大多数科学家希望尽可能抽象掉编程工作，只学习一个 API。为此，图 17-16 中的阴影单元格指示了库的开箱即用的区分特征，这些特征基于开发者声明、在线教程和评论以及我个人经验等多种因素的综合。阴影越深越好，且符合条件的因素已加以标注。没有阴影并不一定意味着某个库缺少该功能，而可能是：1) 该功能在竞争库中处于从属地位，或 2) 其实现需要使用其他附加库。

| 库 | 年龄 | 易用性 | 交互性 | 图块 | CRS 准确性 | 大数据 |
|---|---|---|---|---|---|---|
| GeoPandas | | 成熟 | 成熟用户 | | | |
| Cartopy | | Matplotlib 用户 | | | | |
| geoplot | | Matplotlib 用户 | | | | |
| Plotly | | Plotly Express | | | | |
| folium/pyleaflet | | folium | | | | |
| GeoViews | | hvPlot | | | | |
| Matplotlib | | 包含 GUI | | | | |
| pydeck | | | Earth Engine | | | |
| Bokeh | | | | | | |

### 图 17-16：重要 Python 地理空间库的强项（带限定条件的阴影）

举例来说，Cartopy 的主要卖点之一是其强大的投影系统，允许进行高度精确的制图，并能在参考系统之间执行复杂的数据转换。这并不意味着其他库会把纽约市绘制在大西洋中间，只是意味着在处理投影方面，它们处于 Cartopy 及其构建库的从属地位。因此，如果这项功能对你非常重要，Cartopy、geoplot 和 GeoViews 应该列入你的考虑范围。

folium 和 ipyleaflet 库附带大量易于访问的地图瓦片。GeoPandas 通过 Contextily 库提供对这些瓦片的访问。虽然这不是什么高门槛，但它确实打破了“科学第一，编程第二”的前提。

如果你打算进行大量遥感工作，pydeck 库可轻松连接到拥有 PB 级卫星影像的 Google Earth Engine。

说到易用性，Plotly Express 和 folium 难以匹敌。它们代表了绘图的“甜点位”，在不使用超大数据集的情况下，能把许多事情都做好。要体会这一点，请尝试使用其他库和相同代码量来复制图 17-7 中的 Plotly Express 地图，如第 467 页所示。

如果你已经是 seaborn 和 Matplotlib 用户，应该会发现 GeoPandas、Cartopy 和 geoplot 有些直观。GeoViews 文档有限，但你可以使用 hvPlot（也是 HoloViz 家族的一部分）作为易于使用的“类 Plotly Express”绘图选项（参见第 476 页的“GeoViews：HoloViz 方法”）。

GeoViews 在一定程度上似乎能满足所有要求。它是一个从摇篮到坟墓的一体化全能库，作为统一的 HoloViz 家族的一部分，可能会让你为未来做好充分准备。GeoViews 最初发布于 2016 年，有时间增长其受欢迎程度，并希望其支持文档也能随之完善。

就数据量而言，大多数库绘制几十万个点都没有问题，但面对更大的数据集时，许多库会开始力不从心。这可以通过 Datashader 在一定程度上缓解。虽然 Datashader 严格来说不是地理空间库，但对于处理超大规模地理空间数据集的科学家来说，它是必备库。它将可视化过程分解为多个步骤并并行运行，以便快速为大数据集创建显示。同样，pydeck 可帮助你管理通过 Google Earth Engine 等网站提供的海量数据集。

最后，仅仅因为 GeoPandas 不符合许多条件并不意味着你不会使用它。它仍然是处理地理空间数据最流行的方式。只是有更好的方法来绘制和探索结果。

## 摘要

地理空间数据包含带有地理位置引用的矢量和/或栅格数据。在本章中，我们回顾了用于绘制此类数据的更重要的 Python 库。

解析地理空间数据最流行的开源 Python 库是 GeoPandas，它还带有基于 Matplotlib 构建的绘图功能。由于许多其他包都与 GeoPandas 配合使用，你可能会发现自己正在使用此库来准备数据，同时使用不同的工具来绘制结果。

与第 16 章讨论的 InfoVis 库一样，你对地理空间绘图库的个人选择将很大程度上取决于你需要绘制什么——无论是现在还是未来——以及你愿意投入多少精力。为帮助你选择，图 17-16 提供了主要地理空间库开箱即用区分特征的摘要。不过请记住，使用“填补缺失功能”的“桥接”库，始终有可能拼凑出一套定制的包组合。

# 第四部分

## 必备库

在对科学重要的所有 Python 库中，NumPy、Matplotlib 和 pandas 可以说是最基本的。这三个库构成一个三联画，每个面板都建立在前一个面板之上。它们共同构成了 Python 中大多数科学和数据分析工作的巨大画布。

什么使这些库成为必备库？首先，它们成熟、可靠，并广泛应用于多个学科。作为成熟的库，它们附带庞大的支持网络，包括在线论坛、教程、示例用例，以及大量专门针对每个库的优秀印刷书籍和电子书。此外，它们构成了其他重要库的基础。要在大多数科学和工程领域熟练使用 Python，需要具备一些 NumPy、Matplotlib 和 pandas 的知识。

在接下来的三章中，我们将逐一介绍这些包。由于可以为每个库专门撰写整卷书籍，我们将重点介绍库的用途、对新用户来说已被证明困难或令人沮丧的组件，以及开始将这些包应用于自身项目所需的基本功能。

## NumPy：数值 Python

![](img/3b0a354c7b79ca72ad906e36596b24ff_524_0.png)

NumPy 是 Numerical Python 的缩写，是 Python 用于数值计算的基础库。它扩展了 Python 的数学能力，并构成许多科学和数学包的基础。因此，你需要理解 NumPy，才能有效地使用 Python 的科学库，例如 Matplotlib（用于绘图）和 pandas（用于数据分析）。

NumPy 是开源的，并随 Anaconda 预安装。它扩展了 Python 标准库中的内置工具，后者对于许多数据分析计算来说可能过于简单。使用 NumPy，你可以执行快速操作，包括数学、逻辑、形状操纵、排序、选择、I/O、离散傅里叶变换、基本线性代数、基本统计操作、随机模拟等。

NumPy 的核心是数组数据结构，基本上是一个值的网格。通过使用预编译的 C 代码、多维数组和对数组进行操作的函数，NumPy 加快了较慢运行的



算法并以高效的方式执行高级数学计算。NumPy 还使处理包含数百万样本的大型、统一数据集变得更加容易。

如果你不了解数组，就无法理解 NumPy，因此在本章中，我们将首先关注这些特性，然后再了解该库的一些基本功能。如需进一步学习，请访问官方网站（https://numpy.org/），该网站包含“快速入门”以及更详细的教程和指南。

## 介绍数组

在计算机科学中，数组是一种包含一组相同大小和数据类型的元素（值或变量）的数据结构（在 NumPy 中称为 dtypes）。数组可以通过非负整数元组、布尔值、另一个数组或整数进行索引。

以下是一个由两行三列组成的二维整数数组示例。由于数组使用方括号，它们看起来很像 Python 列表：

```
array([[0, 1, 2],
       [3, 4, 5]])
```

要从该数组中选择一个元素，可以使用标准的索引和切片技术。例如，要选择元素 2，需要先索引行，再索引列，使用 [0][2]（请记住：Python 从 0 开始计数，而不是 1）。

使用数组有多种原因。按索引访问单个元素非常高效，无论数组大小如何，运行时间都是常数。事实上，数组允许你对整个数据块执行复杂计算，而无需循环并逐个访问每个元素。因此，基于 NumPy 的算法运行速度比原生 Python 快几个数量级。

除了速度更快之外，数组还在连续内存块中存储数据，因此比内置的 Python 序列（如列表）占用的内存要小得多。例如，列表基本上是指向（可能）异构 Python 对象的指针数组，这些对象存储在非连续块中，因此比 NumPy 数组紧凑得多。因此，数组通常是可靠且高效地存储数据的首选数据结构。例如，流行的 OpenCV 计算机视觉库将数字图像作为 NumPy 数组进行操作和存储。

## 使用维度和形状描述数组

理解数组需要了解其布局。数组中的维度数是从数组中选择一个元素所需的索引数。你可以将维度视为数组的轴。

数组中的维度数（也称为其秩）可用于描述数组。图 18-1 是一维、二维和三维数组的图形示例。

![](img/3b0a354c7b79ca72ad906e36596b24ff_526_0.png)

数组的形状是一个整数元组，表示数组沿每个维度的大小，从第一个维度（轴 0）开始。图 18-1 中每个数组下方显示了示例形状元组。这些元组中的整数数量等于数组的秩。

一维数组（也称为向量）只有一个轴。这是最简单的数组形式，是 NumPy 中等效于 Python 第一种数据类型的形式。以下是图 18-1 中 1D 数组在 Python 中的示例：

```
array([5, 4, 9])
```

多于一个维度的数组基本上是数组中的数组。同时具有行和列的数组称为 2D 数组。图 18-1 中的 2D 数组形状元组为 (2, 3)，因为其第一个轴（0）的长度为 2，第二个轴（1）的长度为 3。

2D 数组用于表示矩阵。你可能从数学课上记得，这些是数字或代数表达式等元素的矩形网格，按行和列排列并用方括号括起来。矩阵以优雅且紧凑的方式存储数据，尽管包含许多元素，但每个矩阵都被视为一个单元。

以下是图 18-1 中 2D 数组在 Python 中的示例：

```
array([[4.1, 2.0, 6.7],
       [0.3, 9.4, 2.2]])
```

具有三个或更多维度的数组称为张量。如前所述，数组可以有任意数量的维度。以下是图 18-1 中 3D 数组的示例：

```
array([[[0., 1., 1.],
        [0., 1., 1.],
        [1., 1., 0., 1.]],
       [[0., 0., 0., 0.],
        [0., 0., 0., 0.],
        [1., 1., 0., 1.]]])
```

在二维显示中，张量可能难以可视化，但 Python 会尝试帮助你。请注意，空行分隔了构成 3D 网格的两个堆叠矩阵。你还可以通过计算输出开头的方括号数量来确定数组的秩。连续三个方括号意味着你正在处理一个 3D 数组。

## 创建数组

NumPy 通过其 ndarray 类（也称为别名 array）处理数组。ndarray 名称是 N-dimensional 的缩写，因为该类可以处理任意数量的维度。NumPy ndarrays 在创建时具有固定大小，不能像 Python 列表或元组那样增长。更改 ndarray 的大小会创建一个新数组并删除原始数组。

注意：应该知道 numpy.array 与 Python 标准库中的 array.array 不同。后者只是一个一维数组，与 NumPy 数组相比功能有限。

NumPy 自带多个用于创建 ndarray 的内置函数。这些函数允许你直接创建数组，或将现有的序列数据类型（如元组和列表）转换为数组。表 18-1 列出了一些更常见的创建函数。我们将在后续章节中详细介绍其中一些。完整的创建函数列表可在 https://numpy.org/doc/stable/reference/routines.array-creation.html 上找到。

| 函数 | 描述 |
|---|---|
| array | 通过推断或指定 dtype，将输入序列转换（复制）为 ndarray |
| asarray | 类似于 array，但选项更少，默认不创建副本 |
| arange | 类似于内置 range() 函数，但返回 ndarray 而不是列表 |
| linspace | 在指定区间内返回均匀间隔的数字 |
| ones | 生成具有给定形状和 dtype 的全 1 ndarray |
| ones_like | 生成与输入数组具有相同形状和 dtype 的全 1 ndarray |
| zeros | 生成具有给定形状和 dtype 的全 0 ndarray |
| zeros_like | 生成与输入数组具有相同形状和 dtype 的全 0 ndarray |
| empty | 为给定形状的新未填充 ndarray 分配新内存 |
| empty_like | 基于输入数组为新未填充 ndarray 分配新内存 |
| full | 生成具有给定形状和 dtype 的 ndarray，所有值均设置为填充值 |
| full_like | 获取输入数组并生成具有相同形状和 dtype 的填充数组 |
| eye | 返回一个对角线为 1、其他位置为 0 的方形 2D 数组 |
| identity | 类似于 eye，但没有指定对角线索引的选项 |

因为数组必须包含相同类型的数据，所以数组需要知道传递给它的 dtype。你可以选择让函数推断最合适的 dtype（尽管你会想检查结果），或者将 dtype 作为额外参数显式提供。

表 18-2 列出了一些常用的 dtype。Code 列列出了可以以单引号形式传递给函数的简写参数，例如 `dtype='int8'`。受支持数据类型的完整列表，请访问 https://numpy.org/doc/stable/user/basics.types.html。

## 表 18-2：常用 NumPy 数据类型

| 类型 | 代码 | 描述 |
|---|---|---|
| bool | ? | 布尔类型（True 和 False）。 |
| object | O | 任何 Python 对象类型。 |
| string_ | S | 固定长度 ASCII 字符串类型，每个字符 1 字节。n 参数表示最长字符串的长度，例如 'S15'。 |
| unicode_ | U | 固定长度 Unicode 类型，字节数因平台而异。n 参数表示最长长度，例如 'U15'。 |
| int8, uint8 | i1, u1 | 有符号和无符号 8 位（1 字节）整数类型。 |
| int16, uint16 | i2, u2 | 有符号和无符号 16 位整数类型。 |
| int32, uint32 | i4, u4 | 有符号和无符号 32 位整数类型。 |
| int64, uint64 | i8, u8 | 有符号和无符号 64 位整数类型。 |
| float32 | f4 或 f | 单精度浮点类型。 |
| float64 | f8 或 d | 与 Python float 兼容的双精度浮点类型。 |
| float128 | f16 或 g | 扩展精度浮点类型。 |
| complex64 | c8 | 由两个 32 位浮点数表示的复数。 |
| complex128 | c16 | 由两个 64 位浮点数表示的复数。 |
| complex256 | c32 | 由两个 128 位浮点数表示的复数。 |

对于字符串和 Unicode dtype，必须在 dtype 参数中包含最长字符串或 Unicode 对象的长度。例如，如果数据集中最长的字符串有 12 个字符，则分配的 dtype 应为 'S12'。这是必要的，因为所有 ndarray 元素都应具有相同的大小。无法创建可变长度字符串，因此必须确保分配了足够的内存来容纳数据集中的每个可能字符串。在使用 `existing_input` 时，例如将字符串列表转换为数组，NumPy 可以为你进行此计算。

由于 dtype 使用的内存量是自动分配的（或可以输入），NumPy 在创建 ndarray 时知道要分配多少内存。表 18-2 中的选项让你对内存中数据的存储方式有很大控制权，但不要因此感到畏缩。大多数情况下，你只需要知道正在使用的基本数据类型，例如浮点数或整数。




## NumPy如何分配内存

NumPy的精妙之处在于其内存分配方式。下图展示了存储在3x4二维数组（数字从0到11）中的信息，由图底部的“Python View”图表示。你已经熟悉dtype、维度和data等参数，因此让我们专注于内存分配和strides。

![](img/3b0a354c7b79ca72ad906e36596b24ff_529_0.png)

ndarray的值存储在计算机RAM中的连续内存块中，如图中Memory Block图所示。这很高效，因为处理器倾向于将内存中的项目存储为块，而不是随机分散。后者发生在你使用Python数据类型（如列表）存储数据时，列表会跟踪内存中对象的指针，从而产生“开销”，减慢处理速度。

为了帮助NumPy解释内存中的字节，dtype对象存储了关于数组布局的附加信息，例如数据的大小（以字节为单位）和数据的字节顺序。由于示例中使用的是int32 dtype，每个数字占用4字节内存（32位/每字节8位）。Ndarrays带有一个名为strides的属性，它是一个元组，表示遍历数组时在每个维度中需要跨越的字节数。这个元组告诉NumPy如何从连续的内存块转换为图中所示的Python View数组。

在图中，内存块由48字节组成（12个整数，每个4字节），依次存储。数组的strides指示在内存中需要跳过多少字节才能沿某个轴移动到下一个位置。例如，我们需要跳过4字节（1个整数）才能到达下一列，但需要跳过16字节（4个整数）才能移动到下一行的相同位置。因此，该数组的strides为[16, 4]。

## 使用array()函数

创建数组的最简单方法是将一个序列（例如列表）传递给NumPy的array()函数，该序列随后会被转换为ndarray。现在让我们这样做来创建一个1D数组。我们首先使用别名np导入NumPy（这是惯例，可以减少调用NumPy函数所需的输入量）：

```
In [1]: import numpy as np

In [2]: arr1d = np.array([1, 2, 3, 4])

In [3]: type(arr1d)
Out[3]: numpy.ndarray

In [4]: print(arr1d)
[1 2 3 4]
```

你也可以通过将变量传递给array()函数来创建ndarray，如下所示：

```
In [5]: my_sequence = [1, 2, 3, 4]

In [6]: arr1d = np.array(my_sequence)

In [7]: arr1d
Out[7]: array([1, 2, 3, 4])
```

要创建多维数组，请将嵌套序列传递给array()，其中每个嵌套序列的长度相同。下面是一个示例，使用包含三个嵌套列表的列表来创建2D数组：

```
In [8]: arr2d = np.array([[0, 1, 2], [3, 4, 5], [6, 7, 8]])

In [9]: print(arr2d)
[[0 1 2]
 [3 4 5]
 [6 7 8]]
```

每个嵌套列表都变成了2D数组中的一行。要从元组构建相同的数组，需要将行In [8]中的所有方括号[]替换为圆括号()。

**注意** 打印数组时，NumPy会按以下布局显示：最后一个轴从左到右打印，倒数第二个轴从上到下打印，其余轴也从上到下打印，每个切片之间用空行分隔。因此，1D数组作为行打印，2D数组作为矩阵打印，3D数组作为矩阵列表打印。

现在，让我们检查2D数组的一些属性，例如其shape

```
In [10]: arr2d.shape
Out[10]: (3, 3)
```

其维度数

```
In [11]: arr2d.ndim
Out[11]: 2
```

以及其strides：

```
In [12]: arr2d.strides
Out[12]: (12, 4)
```

虽然数组中的项必须是相同的数据类型，但这并不意味着你不能将这些项作为混合序列类型（例如元组和列表）传递给array()函数：

```
In [13]: mixed_input = np.array([[(0, 1, 2), (3, 4, 5), [(6, 7, 8)]])
```

```
In [14]: mixed_input
Out[14]:
array([[(0, 1, 2),
        (3, 4, 5),
        [(6, 7, 8)]]])
```

之所以有效，是因为NumPy读取的是序列中元素的数据类型，而不是序列本身的数据类型。

然而，如果你尝试传递长度不同的嵌套列表，就不会这么幸运了：

```
In [15]: arr2d = np.array([[(0, 1, 2), [3, 4, 5], [(6, 7, 7)]])
```

```
C:\Users\hamma\AppData\Local\Temp\ipykernel_19556/57017835.py:1:
VisibleDeprecationWarning: Creating an ndarray from ragged nested sequences (which is a list-or-tuple of lists-or-tuples or ndarrays with different lengths or shapes) is deprecated. If you meant to do this, you must specify 'dtype=object' when creating the ndarray.
arr2d = np.array([[(0, 1, 2), [3, 4, 5], [(6, 7, 7)]])
```

你可以通过将dtype更改为object来避免此警告，如下所示：

```
In [16]: arr2d = np.array([[(0, 1, 2), [3, 4, 5], [(6, 7, 7)]], dtype='object')
```

```
In [17]: print(arr2d)
[list([0, 1, 2]) list([3, 4, 5]) list([6, 7])]
```

请注意，你现在拥有一个列表对象的一维数组，而不是你想要的整数二维数组。与数学矩阵一样，如果你打算将数组用于数学计算，则数组需要具有_相同的行数和列数_（对此有一定的灵活性，但我们将在“广播”部分讨论）。

现在，让我们看看超过两个维度的数组。`array()`函数将序列的序列转换为二维数组；将序列的序列的序列转换为三维数组；以此类推。因此，要创建3D数组，你需要将多个嵌套序列传递给该函数。下面是一个使用嵌套列表的示例：

```
In [18]: arr3d = np.array([[[0, 0, 0],
   ...:             [1, 1, 1]],
   ...:            [[2, 2, 2],
   ...:             [3, 3, 3]]])

In [19]: arr3d
Out[19]:
array([[[0, 0, 0],
        [1, 1, 1]],

       [[2, 2, 2],
        [3, 3, 3]]])
```

在此示例中，我们传递了一个包含两个嵌套列表的列表，每个嵌套列表又包含两个嵌套列表。请注意输出数组中间有一个空行。这在视觉上分隔了函数创建的两个堆叠的二维数组。

在创建高维数组时，跟踪所有这些括号既麻烦又对视力有害。幸运的是，NumPy提供了创建数组的其他方法，这些方法可能比`array()`函数更方便。我们将在下一节中介绍其中一些方法。

## 使用arange()函数

要创建存储数字序列的数组，NumPy提供了`arange()`函数，它的工作方式类似于Python内置的`range()`函数，只是它返回一个数组，而不是一个不可变的数字序列。

`arange()`函数接受与`range()`类似的参数。在这里，我们创建一个从0到9的整数的一维数组：

```
In [20]: arr1d = np.arange(10)

In [21]: arr1d
Out[21]: array([0, 1, 2, 3, 4, 5, 6, 7, 8, 9])
```

我们还可以添加start、stop和step参数来创建0到10之间偶数的数组：

```
In [22]: arr1d_step = np.arange(0, 10, 2)
```

```
In [23]: arr1d_step
Out[23]: array([0, 2, 4, 6, 8])
```

接下来，我们从5开始序列并在9处停止：

```
In [24]: arr1d_start_5 = np.arange(5, 10)
```

```
In [25]: arr1d_start_5
Out[25]: array([5, 6, 7, 8, 9])
```

与range()始终生成整数序列不同，arange()允许你指定数组中数字的数据类型。在这里，我们使用双精度浮点数：

```
In [26]: arr1d_float = np.arange(10, dtype='float64')
```

```
In [27]: arr1d_float.dtype
Out[27]: dtype('float64')
```

有趣的是，arange()接受浮点数作为step参数：

```
In [28]: arr1d_float_step = np.arange(0, 3, 0.3)
```

```
In [29]: arr1d_float_step
Out[29]: array([0. , 0.3, 0.6, 0.9, 1.2, 1.5, 1.8, 2.1, 2.4, 2.7])
```

> 注意：当将浮点参数与arange()一起使用时，由于浮点精度有限，通常无法预测获得的元素数量。出于此原因，最好使用NumPy的linspace()函数，它将所需元素数量作为参数，而不是step参数。我们将很快介绍linspace()。

使用arange()和reshape()函数，你可以用一行代码创建多维数组——并生成大量数据。arange()函数创建一个一维数组，reshape()函数根据shape参数将此线性数组分成不同的部分。下面是一个使用3D形状元组(2, 2, 4)的示例：

```
In [30]: arr3d = np.arange(16).reshape(2, 2, 4)
```

```
In [31]: print(arr3d)
[[[ 0 1 2 3]
  [ 4 5 6 7]]

[[ 8 9 10 11]
  [12 13 14 15]]]
```




因为数组需要是对称的，形状元组的乘积必须等于数组的大小。在这种情况下，(8, 2, 1) 和 (4, 2, 2) 都可行，但 (2, 3, 4) 会引发错误，因为生成的数组有 24 个元素，而你指定了 16 个（np.arange(16)）：

```
In [32]: arr3d = np.arange(16).reshape(2, 3, 4)
Traceback (most recent call last):
  File "C:\Users\hanna\AppData\Local\Temp\ipykernel_19556/3404575613.py", line 1, in <module>
    arr3d = np.arange(16).reshape(2, 3, 4)
ValueError: cannot reshape array of size 16 into shape (2,3,4)
```

## 使用 linspace() 函数

NumPy 的 linspace() 函数在定义的区间内创建一个均匀间距的数字的 ndarray。它基本上就是 arange() 函数，只不过使用 num（样本数量）参数而不是 step 参数。num 参数决定数组中有多少个元素，函数会计算中间的数字，使它们之间的间隔相同。

假设你想要一个大小为 6、值在 0 到 20 之间的数组。你只需向函数传递 start、stop 和 num 值，如下所示，为清晰起见使用关键字参数：

```
In [33]: np.linspace(start=0, stop=20, num=6)
Out[33]: array([ 0., 4., 8., 12., 16., 20.])
```

这生成了一个包含六个浮点值的一维数组，所有值均匀间距。请注意，停止值（20）包含在数组中。

你可以通过将布尔参数 endpoint 设置为 False 来强制函数不包含端点：

```
In [34]: np.linspace(0, 20, 6, endpoint=False)
Out[34]:
array([ 0. , 3.33333333, 6.66666667, 10. , 13.33333333, 16.66666667])
```

如果你想获取值之间间隔的大小，请将布尔参数 retstep 设置为 True。这将返回步长值：

```
In [35]: arr1d, step = np.linspace(0, 20, 6, retstep=True)
In [36]: step
Out[36]: 4.0
```

默认情况下，linspace() 函数返回 float64 类型。你可以通过传递 dtype 参数来覆盖此设置：

```
In [37]: np.linspace(0, 20, 6, dtype='int64')
Out[37]: array([ 0, 4, 8, 12, 16, 20], dtype=int64)
```

不过，更改数据类型时需要小心，因为由于舍入，结果可能不再是线性空间。

与 arange() 一样，你可以即时重塑数组。这里，我们使用相同的 linspace() 参数生成一个二维数组：

```
In [38]: np.linspace(0, 20, 6).reshape(2, 3)
Out[38]:
array([[ 0., 4., 8.],
       [12., 16., 20.]])
```

可以创建间距不均匀的序列。例如，np.logspace() 函数创建一个对数空间，其中数字在对数尺度上均匀间距。

linspace() 函数让你可以控制数组中的元素数量，在使用 arange() 时这可能很难实现。均匀间距的数组在处理连续变量的数学函数时很有用。同样，当你需要均匀采样对象（例如波形）时，线性空间非常有用。要查看 linspace() 的一些有用示例，请访问 https://realpython.com/np-linspace-numpy/。

就此而言，meshgrid() 函数根据两个给定的一维数组创建一个矩形网格。生成的索引矩阵在每个单元格中保存二维空间中每个点的 x 和 y 坐标。虽然 meshgrid() 在绘制和插值二维数组时很有用，但 mgrid() 函数会调用 meshgrid() 来生成具有多个维度的密集“网格”。

## 创建预填充数组

为方便起见，NumPy 允许你使用预填充的 1、0、随机值或自定义值来创建 ndarrays。你甚至可以创建一个没有预定义值的空数组。当你需要一个用于保存计算结果、训练机器学习应用程序、创建图像掩码、执行线性代数等的结构时，这些数组很常用。

要创建一个零填充数组，只需向 zeros() 函数传递一个形状元组，如下所示：

```
In [39]: np.zeros((3, 3))
Out[39]:
array([[0., 0., 0.],
       [0., 0., 0.],
       [0., 0., 0.]])
```

要创建一个填充 1 的数组，使用 ones() 函数重复此过程：

```
In [40]: np.ones((3, 3))
Out[40]:
array([[1., 1., 1.],
       [1., 1., 1.],
       [1., 1., 1.]])
```

`np.eye()` 函数创建一个数组，其中所有项都等于零，除了 `kth` 对角线，其值等于一：

```
In [41]: np.eye(N=3, M=3, k=0)
Out[41]:
array([[1., 0., 0.],
       [0., 1., 0.],
       [0., 0., 1.]])
```

```
In [42]: np.eye(N=3, M=3, k=1)
Out[42]:
array([[0., 1., 0.],
       [0., 0., 1.],
       [0., 0., 0.]])
```

默认情况下，这些函数返回 float64 值，但你可以使用 dtype 参数（例如 dtype=int）来覆盖此设置。

要使用自定义值和数据类型填充数组，请使用 `full()` 函数，语法如下：

```
In [43]: np.full((3, 3), fill_value=5, dtype='int64')
Out[43]:
array([[5, 5, 5],
       [5, 5, 5],
       [5, 5, 5]], dtype=int64)
```

`empty()` 函数返回一个给定形状的新 ndarray，并用给定数据类型的未初始化（任意）数据填充：

```
In [44]: np.empty((2, 3, 2))
Out[44]:
array([[[ 2.20687562e-312,  2.05833592e-312],
        [ 5.73161496e-322,  0.00000000e+000],
        [ 2.35541533e-312,  2.07955588e-312]],

       [[ 2.05833592e-312,  2.44029516e-312],
        [ 2.35541533e-312,  2.33419537e-312],
        [ 0.00000000e+000,  0.00000000e+000]]])
```

根据文档，`empty()` 不会将数组值设置为零，因此可能比 `zeros()` 函数快一点点。另一方面，它要求用户手动设置数组中的所有值，因此你应谨慎使用它。

最后，你可以使用 NumPy 生成伪随机数数组。对于 0 到 1 之间的浮点值，只需向 random() 传递一个形状元组：

```
In [45]: np.random.random((3,3))
Out[45]:
array([[ 0.16666842,  0.54555604,  0.08931106],
       [ 0.14603673,  0.84008062,  0.67797898],
       [ 0.73535608,  0.36406853,  0.97878511]])
```

此外，你可以生成随机整数、从“标准正态”分布中采样值、原地打乱现有数组的内容等。我们将在本章后面介绍其中一些选项；你可以在 https://numpy.org/doc/stable/reference/random/generator.html 找到官方文档。

## 访问数组属性

作为对象，ndarrays 具有可通过点号访问的属性。我们已经看过其中一些，更多属性列在表 18-3 中。

| 属性 | 描述 |
| :--- | :--- |
| ndim | 数组的轴（维度）数量 |
| shape | 一个整数元组，指示数组在每个维度中的大小 |
| size | 数组中元素的总数 |
| itemsize | 数组中每个元素的字节大小 |
| dtype | 描述数组中元素数据类型的对象 |
| strides | 遍历数组时在每个维度中跨越的字节元组 |

例如，要获取 arr1d 对象的形状，请输入以下内容：

```
In [46]: arr1d = np.arange(0, 4)

In [47]: arr1d.shape
Out[47]: (4,)
```

作为一维数组，只有一个轴，因此只有一个索引。请注意索引后的逗号，它告诉 Python 这是一个元组数据类型，而不仅仅是括号中的整数。

数组的大小是它包含的元素总数。这与 shape 返回的元素乘积相同。要获取数组的大小，请输入以下内容：

```
In [48]: arr1d.size
Out[48]: 4
```

要获取数组的 dtype，请输入：

```
In [49]: arr1d.dtype
Out[49]: dtype('int32')
```

请注意，即使你使用 64 位机器，数字的默认 dtype 也可能是 32 位，例如 int32 或 float32。要确保使用 64 位数字，可以在创建数组时指定 dtype，如下所示（针对 int64）：

```
In [50]: test = np.array([5, 4, 9], dtype='int64')
```

```
In [51]: test.dtype
Out[51]: dtype('int64')
```

要获取数组的 strides，请使用点号访问 strides 属性：

```
In [52]: arr1d.strides
Out[52]: (4,)
```

在数组中使用字符串时，dtype 需要包含最长字符串的长度。NumPy 通常可以自行解决这个问题，如下所示：

```
In [53]: arr1d_str = np.array(['wheat', 'soybeans', 'corn'])
```

```
In [54]: arr1d_str.dtype
Out[54]: dtype('<U8')
```

请注意，unicode (0) dtype 包含数字 8，这是最长字符串项 soybeans 的长度。

要查看每个项占据的数据类型和位数，请对 dtype 调用 name 属性，如下所示：

```
In [55]: arr1d_str.dtype.name
Out[55]: 'str256'
```

在这种情况下，数组中的每个项都是一个占据 256 位（8 个字符 x 32 位）的字符串。这与 itemsize 属性不同，后者仅显示单个字符的字节大小：

```
In [56]: arr1d_str.itemsize
Out[56]: 32





## 测试你的知识

- 1. 以下哪项不是数组的特征？
  - a. 支持小内存占用下的快速计算
  - b. 完全由单一数据类型的元素组成
  - c. 最多可容纳四个维度
  - d. 提供循环的高效替代方案

- 2. 二维数组也称为：
  - a. 线性数组
  - b. 张量
  - c. 阶
  - d. 矩阵

- 3. 步长元组告诉 NumPy：
  - a. 数组中不同数据类型的数量
  - b. 遍历数组时在每个维度上跨越的字节数
  - c. 采样数组时的步长
  - d. 数组的字节大小

- 4. 你获得了一个包含各种大小数字图像的数据集，并要求从每个图像中提取 100 个均匀间隔的像素强度样本。你应使用哪个 NumPy 函数来选择样本位置？
  - a. arange()
  - b. empty()
  - c. empty_like()
  - d. full()
  - e. linspace()

- 5. 编写一个表达式来生成一个包含 100 个零的方阵。

## 对数组进行索引和切片

ndarray 中的元素可以使用索引和切片来访问。这样你既可以提取元素的值，也可以使用赋值语句更改值。数组索引使用方括号 []，与 Python 列表一样。

## 对一维数组进行索引和切片

一维数组从零开始索引，因此第一个索引始终是 0。对于反向索引和切片，第一个值为 -1。图 18-2 描述了数组中五个元素的索引。

```
[0] [1] [2] [3] [4]
+---+---+---+---+---+
|15 |16 |17 |18 |20 |
+---+---+---+---+---+
[-5][-4][-3][-2][-1]
```

图 18-2：一维 ndarray 的索引

如果你熟悉列表索引，那么对一维数组进行索引就不会有任何问题。让我们看一些示例，其中我们使用正索引和负索引来选择元素：

```
In [57]: arr1d = np.array([15, 16, 17, 18, 19, 20])
```

```
In [58]: arr1d[0]
Out[58]: 15
```

```
In [59]: arr1d[-6]
Out[59]: 15
```

```
In [60]: arr1d[-1]
Out[60]: 20
```

要访问数组中每隔一个元素，请包含步长值 2：

```
In [61]: arr1d[::2]
Out[61]: array([15, 17, 19])
```

要一次访问多个元素，请使用逗号分隔的索引数组，如下所示：

```
In [62]: arr1d[[0, 2, 4]]
Out[62]: array([15, 17, 19])
```

选择这些元素后，你可以为它们赋予新值并更改底层数组中的值，如下所示：

```
In [63]: arr1d[[0, 2, 4]] = 0
```

```
In [64]: arr1d
Out[64]: array([ 0, 16, 0, 18, 0, 20])
```

你也可以使用数组切片为一组数组元素赋予新值。在下一个示例中，我们使用切片将前三个元素更改为 100：

```
In [65]: arr1d[:3] = 100

In [66]: arr1d
Out[66]: array([100, 100, 100, 18, 0, 20])
```

在前一个示例中，值 100 被传播到整个切片中。这个过程称为广播。因为数组切片是源数组的视图而不是副本，所以对视图的任何更改都会修改原始数组。在处理非常大的数组时，这很有优势，因为它防止 NumPy 即时创建内存密集型副本。

请注意，即使将数组切片赋值给变量，这种赋值行为也会持续：

```
In [67]: arr1d = np.array([0, 1, 2, 3, 4])

In [68]: a_slice = arr1d[3:]

In [69]: a_slice
Out[69]: array([3, 4])

In [70]: a_slice[0] = 666

In [71]: arr1d
Out[71]: array([ 0, 1, 2, 666, 4])

In [72]: a_slice[:] = 42

In [73]: arr1d
Out[73]: array([ 0, 1, 2, 42, 42])
```

因为切片本身是一个数组，所以它拥有与源数组不同的一组索引。因此，a_slice[:] 对应于 arr1d[3:]。

要创建实际副本而不是视图，请调用 copy() 方法，如下所示：

```
In [74]: a_slice = arr1d[1:3].copy()

In [75]: a_slice[:] = 55

In [76]: a_slice
Out[76]: array([55, 55])

In [77]: arr1d
Out[77]: array([ 0, 1, 2, 42, 42])
```

现在，a_slice 数组与 arr1d 分离，更改其元素不会影响源数组。

或者，你可以先对切片调用 array 函数，然后更改结果：

```
In [78]: a_slice = np.array(arr1d[:])

In [79]: a_slice[:] = 55

In [80]: arr1d
Out[80]: array([0, 1, 2, 42, 42])
```

更改 a_slice 数组对 arr1d 没有影响，因为数组代表独立的对象。

## 对二维数组进行索引和切片

二维数组使用一对值进行索引。这些值对类似于笛卡尔坐标，只是行索引（轴-0 值）位于列索引（轴-1 值）之前，如图 18-3 所示。再次使用方括号。

![](img/3b0a354c7b79ca72ad906e36596b24ff_542_0.png)

图 18-3：二维 ndarray 的索引

让我们创建图 18-3 中的二维数组以进一步研究：

```
In [81]: arr2d = np.arange(1, 10).reshape(3, 3)

In [82]: arr2d
Out[82]: array([[1, 2, 3],
        [4, 5, 6],
        [7, 8, 9]])
```

在二维数组中，索引对中的每个值引用一个一维数组（整行或整列），而不是单个元素。例如，指定整数索引 1 将输出构成二维数组第二行的一维数组：

```
In [83]: arr2d[1]
Out[83]: array([4, 5, 6])
```

对二维数组进行切片也沿着一维数组进行。这里我们对行进行切片，取最后两行：

```
In [84]: arr2d[1:3]
Out[84]:
array([[ 4,  5,  6],
       [ 7,  8,  9]])
```

这产生了一个形状为 (2, 3) 的二维数组。

要获取二维数组中的整列，请使用以下语法：

```
In [85]: arr2d[:, 1]
Out[85]: array([2, 5, 8])
```

冒号 (:) 告诉 NumPy 获取所有行；然后 1 仅选择列 1，使你只得到来自 arr2d 中间列的一维数组。

你也可以使用以下语法提取列，但在这种情况下，你将生成一个形状为 (3, 1) 的二维数组，而不是输出包含列值的一维数组：

```
In [86]: arr2d[:, 1:2]
Out[86]:
array([[2],
       [5],
       [8]])
```

```
In [87]: arr2d[:, 1:2].shape
Out[87]: (3, 1)
```

经验法则是，如果你使用整数索引和切片的混合来切片二维数组，你将得到一个一维数组。如果你沿两个轴进行切片，你将得到另一个二维数组。作为参考，请参见图 18-4，它显示了使用各种表达式对二维数组进行采样的结果。

与一维数组一样，二维切片是你可以用来修改源数组中值的数组视图。在此示例中，我们选择图 18-3 中数组的中间列，并将其所有元素更改为 42。

```
In [88]: a2_slice = arr2d[:, 1]
```

```
In [89]: a2_slice
Out[89]: array([2, 5, 8])
```

```
In [90]: a2_slice[:] = 42
```

```
In [91]: arr2d
Out[91]:
array([[ 1, 42,  3],
       [ 4, 42,  6],
       [ 7, 42,  9]])
```

| 表达式 | 形状 |
|---|---|
| arr2d[0] | (3, ) |
| arr2d[0, :] | (3, ) |
| arr2d[1:, :] | (2, 3) |
| arr2d[1:, 1:] | (2, 2) |
| arr2d[1:, :2] | (2, 2) |
| arr2d[:, 1:] | (3, 2) |

图 18-4：二维 ndarray 的示例切片

要从二维数组中选择单个元素，请指定一对整数作为元素的索引。例如，要获取第二行和第二列交叉处的元素，请输入以下内容：

```
In [92]: arr2d[1, 1]
Out[92]: 42
```

请注意，这种语法是更传统的嵌套列表语法的不那么繁琐的版本，其中每个索引都用方括号括起来：

```
In [93]: arr2d[1][1]
Out[93]: 42
```

## 对高维数组进行索引和切片

对超过两个维度的数组进行索引和切片的关键是将它们视为较低维度数组的堆叠系列。我们将这些堆叠数组称为平面。与二维数组一样，索引三维数组的顺序由其形状元组决定。让我们先看一个形状为 (2, 3, 4) 的三维数组。你可以将形状元组中的第一个值视为二维数组的数量



在该 3D 数组中。接下来的两个数字被视为这些 2D 数组的形状元组，分别表示其行和列。示例如下：

```python
In [94]: arr3d = np.arange(24).reshape(2, 3, 4)

In [94]: arr3d
Out[94]:
array([[[ 0, 1, 2, 3],
        [ 4, 5, 6, 7],
        [ 8, 9, 10, 11]],

       [[12, 13, 14, 15],
        [16, 17, 18, 19],
        [20, 21, 22, 23]]])
```

查看输出时，您应该看到两个形状为 (3, 4) 的独立 2D 数组，一个叠在另一个之上。这些数组在输出中由一个空格以及围绕第二个 2D 数组的一组新方括号来分隔。

因为数组包含两个矩阵，所以形状元组的 3D 组件为 2。这个数字排在第一位，因此您可以将形状元组视为记录平面数、行数和列数。

要了解此工作原理，让我们使用索引来检索数组中的值 20。我们可以使用数组的形状元组（平面、行、列）来指导我们：

```python
In [95]: arr3d[1, 2, 0]
Out[95]: 20
```

首先，我们必须选择第二个 2D 数组，其索引为 1，因为 Python 从 0 开始计数。接下来，我们使用 2 选择了第三行。最后，我们使用 0 选择了第一列。关键是按顺序遍历形状元组。数组的维度将告诉您需要多少个索引（3D 数组需要三个，4D 数组需要四个，以此类推）。

切片也遵循形状元组的顺序。例如，要获取 arr3d 数组下方 2D 数组的视图，您会为平面输入 1，然后使用冒号简写符号来选择其所有行和列：

```python
In [96]: arr3d[1, :, :]
Out[96]:
array([[12, 13, 14, 15],
       [16, 17, 18, 19],
       [20, 21, 22, 23]])
```

供参考，图 18-5 显示了穿过 3D 数组的一些示例切片，以及生成的形状。

| 表达式 | 形状 |
| :--- | :--- |
| arr3d[0, :, :] | (3, 4) |
| arr3d[:, 2, :] | (2, 4) |
| arr3d[:, :, 0] | (2, 3) |
| arr3d[1, :, 0] | (3, ) |

![](img/3b0a354c7b79ca72ad906e36596b24ff_546_0.png)

图 18-5：穿过 3D ndarray 的一些示例切片

一如既往，更改切片中元素的值将更改源数组，除非该切片是副本：

```python
In [97]: arr3d[0, :, :] = 0

In [98]: arr3d
Out[98]:
array([[[ 0, 0, 0, 0],
        [ 0, 0, 0, 0],
        [ 0, 0, 0, 0]],

       [[12, 13, 14, 15],
        [16, 17, 18, 19],
        [20, 21, 22, 23]]])
```

在继续之前，让我们练习对超过三个维度的数组进行索引和切片。例如，请看以下 4D 数组：

```python
In [99]: arr4d = np.arange(24).reshape(2, 2, 2, 3)

In [100]: arr4d
Out[100]:
array([[[[ 0, 1, 2],
         [ 3, 4, 5]],

        [[ 6, 7, 8],
         [ 9, 10, 11]]],

       [[[12, 13, 14],
         [15, 16, 17]],

        [[18, 19, 20],
         [21, 22, 23]]]])
```

请注意，数组以四个方括号开头，并使用两个空行来分隔两个堆叠的 3D 数组。因为我们处理的是 4D 数组，所以要选择元素 20，您需要输入四个索引：

```python
In [101]: arr4d[1, 1, 0, 2]
Out[101]: 20
```

在这里，从左到右，您将 4D 数组索引为 3D 数组；将 3D 数组索引为 2D 数组；将 2D 数组索引为 1D 数组；将 1D 数组索引为单个元素。图 18-6 可能更清楚地展示了这一点，它演示了按顺序逐步进行这些操作。

![](img/3b0a354c7b79ca72ad906e36596b24ff_547_0.png)

图 18-6：将 4D 数组索引到 [1, 1, 0, 2] 处的单个元素

这种排序方式适用于任意数量的维度。最后，对于 4D 数组，其中第四维表示时间，将数组水平排列而不是垂直排列可能很有用（图 18-7）。

![](img/3b0a354c7b79ca72ad906e36596b24ff_547_1.png)

图 18-7：每个 4D 切片都可以表示在不同时间采样的同一 3D 数组。

在这种情况下，每个单个 4D 切片都将表示在不同时间点测量的同一数据集（3D 数组）。因此，要查看第一组测量值，您将输入 arr4d[0, :, :, :]；对于最后一组测量值，您可以输入 arr4d[-1, :, :, :]。

## 布尔索引

除了使用数值索引和切片外，您还可以使用条件和布尔运算符在数组中选择元素。这样可以在不事先知道元素在数组中位置的情况下提取元素。例如，您可能在垃圾填埋场周围有数百个监测井，并且想要找出所有检测到的甲苯污染物高于某个阈值的井。使用布尔索引，您不仅可以识别这些井，还可以根据输出创建新数组。

为示例，以下条件会搜索数组中任何大于或等于四的整数元素：

```python
In [102]: arr1d = np.array([1, 2, 3, 4, 5])
```

```python
In [103]: print(arr1d > 4)
Out[103]: [False False False False True]
```

如您所见，Python 将返回一个布尔值数组，其中条件满足的位置包含 True 值。请注意，此语法适用于任何维度的 ndarray。

NumPy 还可以在幕后使用布尔值，允许您根据条件对 NumPy 数组进行切片：

```python
In [104]: a_slice = arr1d[arr1d > 4]
```

```python
In [105]: a_slice
Out[105]: array([4, 5])
```

比较两个数组也会生成一个布尔数组。在此示例中，我们将 arr_2 中大于 arr_1 中对应值的所有值标记为 True：

```python
In [106]: arr_1 = np.random.randint(3, 4)
```

```python
In [107]: arr_2 = np.random.randint(3, 4)
```

```python
In [108]: arr_2 > arr_1
Out[108]:
array([[ True, True, False, True],
       [True, False, True, False],
       [False, True, True, True]])
```

布尔索引的常见用途是将灰度图像分割为前景和背景段，这一过程称为 _阈值处理_。这会基于截止值生成二值图像。以下示例中，我们创建一个 2D 图像数组，然后对大于 4 的值进行阈值处理：

```python
In [109]: img = np.array([
       [2, 13, 14, 4, 16, 1, 11, 10, 9],
       [11, 14, 12, 3, 15, 1, 10, 12, 11],
       [10, 12, 12, 1, 14, 3, 10, 12, 12],
       [ 9, 11, 16, 0, 4, 2, 3, 12, 10],
       [12, 11, 16, 14, 10, 2, 16, 12, 13],
       [10, 15, 16, 14, 14, 4, 16, 15, 12],
       [13, 17, 14, 10, 14, 1, 14, 15, 10]])
```

```python
In [110]: img_thresh = (img > 4).astype(int)
```

请记住，True 计算结果为 1，False 计算结果为 0。这样我们就可以通过添加 astype() 函数并将其传递给整数数据类型，将布尔数组转换为数值数组。

阈值处理后，新数组中的 0 值应形成数字 4：

```python
In [111]: print(img_thresh)
```

```
[[1 1 1 0 1 1 1]
 [1 1 0 0 1 0 1 1]
 [1 1 0 0 1 0 1 1]
 [1 1 0 0 0 0 1 1]
 [1 1 1 1 0 1 1 1]
 [1 1 1 1 0 1 1 1]
 [1 1 1 1 0 1 1 1]
 [1 1 1 1 0 1 1 1]]
```

要根据布尔数组分配值，您需要根据条件对源数组进行索引，然后分配一个值。在此示例中，我们将数组中值小于 5 的所有元素分配为 0：

```python
In [112]: img[img < 5] = 0
```

```python
In [113]: img
Out[113]:
array([[12, 13, 14, 0, 16, 0, 11, 10, 9],
       [11, 14, 12, 0, 15, 0, 10, 12, 11],
       [10, 12, 12, 0, 14, 0, 10, 12, 12],
       [9, 11, 16, 0, 0, 0, 0, 12, 10],
       [12, 11, 16, 14, 10, 0, 16, 12, 13],
       [10, 15, 16, 14, 14, 0, 16, 15, 12],
       [13, 17, 14, 10, 14, 0, 14, 15, 10]])
```

同样，您可以使用索引更改布尔数组中的整行、列和平面。例如，img[0] = 0 会将 img 数组第一行中的所有元素更改为 0。

在数组中使用布尔值涉及一些特性。使用布尔索引从数组中提取元素默认会创建数据副本，这意味着不需要使用 copy() 函数。布尔数组的另一个特性是，在编写比较语句时，必须将 and 和 or 关键字分别替换为 & 和 | 字符。





## 测试你的知识

6. 创建一个大小为 30、形状为 (5, 6) 的二维 ndarray。然后，对数组进行切片以采样高亮显示的灰色值：

| 0 | 1 | 2 | 3 | 4 | 5 |
|---|---|---|---|---|---|
| 6 | 7 | 8 | 9 | 10 | 11 |
| 12 | 13 | 14 | 15 | 16 | 17 |
| 18 | 19 | 20 | 21 | 22 | 23 |
| 24 | 25 | 26 | 27 | 28 | 29 |

7. 对问题 6 中的数组重新采样，以检索高亮显示的灰色元素：

| 0 | 1 | 2 | 3 | 4 | 5 |
|---|---|---|---|---|---|
| 6 | 7 | 8 | 9 | 10 | 11 |
| 12 | 13 | 14 | 15 | 16 | 17 |
| 18 | 19 | 20 | 21 | 22 | 23 |
| 24 | 25 | 26 | 27 | 28 | 29 |

8. 对 ndarray 进行切片会产生：

- a. 一个新数组对象
- b. 源数组的副本
- c. 源数组的视图
- d. 一个 Python 列表对象

9. 使用标量索引和另一个切片的组合对二维数组进行切片会产生：

- a. 一个二维数组
- b. 一个一维数组
- c. 一个单元素（0D 数组）
- d. 以上都不是

10. 这个数组的秩是多少？

```
array([[[ 0, 1, 2, 3],
        [ 4, 5, 6, 7]],
       [[ 8, 9, 10, 11],
        [12, 13, 14, 15]]],
      [[[16, 17, 18, 19],
        [20, 21, 22, 23]],
       [[24, 25, 26, 27],
        [28, 29, 30, 31]]]])
```

## 操作数组

NumPy 提供了用于处理现有数组的工具。常见的操作包括重塑数组、交换其轴以及合并和拆分数组。这些工具对于旋转、放大和平移图像以及拟合机器学习模型等任务非常有用。

## 塑形与转置

NumPy 自带用于更改数组形状以及转置数组（互换行与列）和交换轴的函数。你已经在使用其中一个函数了，即 reshape() 函数。

使用 reshape() 时需要注意的一点是，与所有 NumPy 赋值一样，它创建的是数组的视图而非副本。在以下示例中，对 arr1d 数组进行重塑只会对数组产生临时更改：

```
In [114]: arr1d = np.array([1, 2, 3, 4])
```

```
In [115]: arr1d.reshape(2, 2)
Out[115]:
array([[1, 2],
       [3, 4]])
```

```
In [116]: arr1d
Out[116]: array([1, 2, 3, 4])
```

当你希望在计算中临时更改数组形状而又不复制任何数据时，这种行为非常有用。

同样，将数组赋值给新变量只是创建了对源数组的另一个引用。在以下示例中，尽管将重塑后的 arr1d 数组赋值给名为 arr2d 的新变量，但更改 arr2d 中的值也会更改 arr1d 中的相应值：

```
In [117]: arr2d = arr1d.reshape(2, 2)
```

```
In [118]: arr2d
Out[118]:
array([[1, 2],
       [3, 4]])
```

```
In [119]: arr2d[0] = 42
```

```
In [120]: arr2d
Out[120]:
array([[42, 42],
       [3, 4]])
```

```
In [121]: arr1d
Out[121]: array([42, 42, 3, 4])
```

显然，这种行为确实可能让你措手不及。如前所述，如果要从现有数组创建一个不同的 ndarray 对象，请使用 copy() 函数。

要就地修改数组而不仅仅是创建视图，请使用 shape() 函数并将形状元组传递给它：

```
In [122]: arr1d.shape = (2, 2)

In [123]: arr1d
Out[123]:
array([[42, 42],
       [3, 4]])
```

将此代码与 In [114] - Out [116] 进行比较。在这里，源数组被永久更改。

## 展平数组

有时，即使你的数据是高维的，你也希望将一维数组作为输入用于某个过程。例如，标准绘图例程通常期望简单的数据结构，如列表或单个扁平数组。同样，图像数据通常在馈送到神经网络的输入层之前转换为一维数组。

将高维数组转换为一维数组称为展平。ravel() 函数允许你这样做，同时创建数组的视图。以下是示例：

```
In [124]: arr2d = np.arange(8).reshape(2, 4)

In [125]: arr2d
Out[125]:
array([[0, 1, 2, 3],
       [4, 5, 6, 7]])

In [126]: arr1d = arr2d.ravel()

In [127]: arr1d
Out[127]: array([0, 1, 2, 3, 4, 5, 6, 7])
```

在展平时创建数组副本，可以使用 ndarray 对象的 flatten() 方法。因为这会生成副本而非视图，所以比 ravel() 稍慢一些。语法如下：

```
In [128]: arr2d.flatten()
Out[128]: array([0, 1, 2, 3, 4, 5, 6, 7])
```

你也可以通过使用 shape() 函数并将其传递给数组中的元素数量，来就地展平原始数组：

```
In [129]: arr2d.shape = (8)

In [130]: arr2d
Out[130]: array([0, 1, 2, 3, 4, 5, 6, 7])
```

请记住，可以通过点号调用数组的 size 属性来获取数组的大小。

## 交换数组的列和行

分析数据时，从多种方式检查数据是件好事。图 18-8 显示了三个德克萨斯城市按月份划分的平均气温数据。你以何种方式呈现数据（按月份或按地点）可能会有所帮助，这取决于你试图回答的问题以及报告中打印信息的可用空间。

| | Wichita Falls | Amarillo | Austin |
|---|---|---|---|
| 一月 | 42 | 37 | 51.1 |
| 二月 | 45.9 | 40.3 | 55 |
| 三月 | 54 | 47.8 | 61.7 |
| 四月 | 62.6 | 56.3 | 69.3 |

| | 一月 | 二月 | 三月 | 四月 |
|---|---|---|---|---|
| Wichita Falls | 42 | 45.9 | 54 | 62.6 |
| Amarillo | 37 | 40.3 | 47.8 | 56.3 |
| Austin | 51.1 | 55 | 61.7 | 69.3 |

图 18-8 三个德克萨斯城市按月份和按城市显示的平均月气温（°F）

就像 Microsoft Excel 允许你轻松互换列和行一样，NumPy 提供了方便的 transpose() 函数来执行此操作：

```
In [131]: arr2d = np.arange(8).reshape(2, 4)
```

```
In [132]: arr2d
Out[132]:
array([[0, 1, 2, 3],
       [4, 5, 6, 7]])
```

```
In [133]: arr2d.transpose()
Out[133]:
array([[0, 4],
       [1, 5],
       [2, 6],
       [3, 7]])
```

这仍然是原始数组的视图。要创建新数组，可以添加 copy() 函数，如下所示：

```
In [134]: arr2d_transposed = arr2d.transpose().copy()
```

对于高维数组，你可以按照所需顺序将轴编号元组传递给 transpose()。让我们转置一个 3D 数组，使轴重新排序，第三轴排在第一位，第一轴排在第二位，第二轴保持不变：

```
In [135]: arr3d = np.arange(12).reshape(2, 2, 3)
```

```
In [136]: arr3d
Out[136]:
array([[[ 0,  1,  2],
        [ 3,  4,  5]],

       [[ 6,  7,  8],
        [ 9, 10, 11]]])
```

```
In [137]: arr3d.transpose((2, 1, 0))
Out[137]:
array([[[ 0,  6],
        [ 3,  9]],

       [[ 1,  7],
        [ 4, 10]],

       [[ 2,  8],
        [ 5, 11]]])
```

交换轴的另一种方法是 swapaxes()。它接受一对轴并重新排列数组，返回数组的视图。以下是示例：

```
In [138]: arr3d
Out[138]:
array([[[ 0,  1,  2],
        [ 3,  4,  5]],

       [[ 6,  7,  8],
        [ 9, 10, 11]]])
```

```
In [139]: arr3d.swapaxes(0, 1)
Out[139]:
array([[[ 0,  2],
        [ 6,  8]],

       [[ 1,  3],
        [ 7,  9]],

       [[ 4,  5],
        [10, 11]]])
```

## 合并数组

NumPy 提供了多个函数，允许你将多个现有数组合并或堆叠到一个新数组中。让我们先创建两个二维数组，第一个由零组成，第二个由一组成：

```
In [140]: zeros = np.zeros((3, 3))
```

```
In [141]: ones = np.ones((3, 3))
```

现在让我们使用 vstack() 函数垂直堆叠这两个数组。这将把第二个数组作为沿轴 0 的新行添加到第一个数组中：

```
In [142]: np.vstack((zeros, ones))
Out[142]:
array([[0., 0., 0.],
       [0., 0., 0.],
       [0., 0., 0.],
       [1., 1., 1.],
       [1., 1., 1.],
       [1., 1., 1.]])
```

hstack() 函数将第二个数组作为新列添加到第一个数组中：

```
In [143]: np.hstack((zeros, ones))
Out[143]:
array([[0., 0., 0., 1., 1., 1.],
       [0., 0., 0., 1., 1., 1.],
       [0., 0., 0., 1., 1., 1.]])
```

row_stack() 和 column_stack() 函数将一维数组堆叠形成新的二维数组。例如：

```
In [144]: x = np.array([1, 2, 3])
In [145]: y = np.array([4, 5, 6])
In [146]: z = np.array([7, 8, 9])
In [147]: np.row_stack((x, y, z))
Out[147]:
array([[1, 2, 3],
       [4, 5, 6],
       [7, 8, 9]])
```

```
In [148]: np.column_stack((x, y, z))
Out[148]:
array([[1, 4, 7],
       [2, 5, 8],
       [3, 6, 9]])
```

你也可以使用深度堆叠函数 dstack((x, y, z)) 沿轴 2 实现列堆叠。此函数类似于 hstack()，不同之处在于它首先将一维数组转换为二维列向量。

## 拆分数组

NumPy 还允许你分割或拆分数组。与合并一样，你可以垂直和水平执行拆分。





以下是使用 vsplit() 函数的示例。首先，让我们创建一个数组：

```
In [149]: source = np.arange(24).reshape((4, 6))

In [150]: source
Out[150]:
array([[ 0,  1,  2,  3,  4,  5],
       [ 6,  7,  8,  9, 10, 11],
       [12, 13, 14, 15, 16, 17],
       [18, 19, 20, 21, 22, 23]])
```

要将源数组垂直（axis=0）对半分割，请将数组和 2 作为参数传递给 vsplit() 函数：

```
In [151]: split1, split2 = np.vsplit(source, 2)

In [152]: split1
Out[152]:
array([[ 0,  1,  2,  3,  4,  5],
       [ 6,  7,  8,  9, 10, 11]])

In [153]: split2
Out[153]:
array([[12, 13, 14, 15, 16, 17],
       [18, 19, 20, 21, 22, 23]])
```

要将源数组水平（axis=1）对半分割，请将数组和 2 作为参数传递给 hsplit()：

```
In [154]: split1, split2 = np.hsplit(source, 2)

In [155]: split1
Out[155]:
array([[ 0,  1,  2],
       [ 6,  7,  8],
       [12, 13, 14],
       [18, 19, 20]])

In [156]: split2
Out[156]:
array([[ 3,  4,  5],
       [ 9, 10, 11],
       [15, 16, 17],
       [21, 22, 23]])
```

在前面的示例中，数组分割必须实现等分。使用 split() 函数，你可以沿某个轴将数组分割成多个数组。你需要将原始数组、要分割的部分的索引以及可选的轴号（默认为轴 0）传递给该函数。例如，要将源数组分割为包含两列、三列和一列的三个数组，请输入以下内容：

```
In [157]: a, b, c = np.split(source, [2, 5], axis=1)

In [158]: a
Out[158]:
array([[ 0,  1],
       [ 6,  7],
       [ 12, 13],
       [ 18, 19]])

In [159]: b
Out[159]:
array([[ 2,  3,  4],
       [ 8,  9, 10],
       [14, 15, 16],
       [20, 21, 22]])

In [160]: c
Out[160]:
array([[ 5],
       [11],
       [17],
       [23]])
```

索引 [2, 5] 告诉 NumPy 沿轴 1 在哪里分割数组。要在行上重复此操作，只需将 axis 参数改为 0 即可。

## 使用数组进行数学运算

既然你已经了解如何创建和操作数组，是时候将它们用于主要目的：数学运算了。NumPy 使用两种内部实现来高效地对数组执行数学运算：向量化和广播。向量化支持等大小数组之间的运算，而广播将此行为扩展到形状不同的数组。

## 向量化

作为 ndarrays 最强大的功能之一，向量化让你无需显式 for 循环即可对数据执行批量操作。这意味着你可以一次性对整个数组应用运算，而无需从中逐个选择元素。

对于等大小数组，算术运算是按元素逐个应用的，如图 18-9 所示。

![](img/3b0a354c7b79ca72ad906e36596b24ff_558_0.png)

图 18-9：涉及等大小数组的数学运算是在对应元素上执行的。

因为循环在幕后通过 C 实现的代码进行，向量化能带来更快的处理速度。让我们看一个示例，对比 Python 中的循环与 NumPy 中的向量化。

首先创建两个数据集，每个包含 100,000 个 0 到 500 之间随机选择的整数。

```
In [161]: data_a = np.random.randint(500, size=100_000)
```

```
In [162]: data_b = np.random.randint(500, size=100_000)
```

现在，创建一个空列表，然后遍历两个数据集，如果 data_a 中的每个项也出现在 data_b 中，就将其追加到列表中：

```
In [163]: shared_list = []
```

```
In [164]: for item in data_a:
    ...:     if item in data_b:
    ...:         shared_list.append(item)
    ...:
```

请注意，这也可以使用列表推导式写成 shared_list = [item for item in data_a if item in data_b]。

取决于你的硬件，这个循环完成可能需要大约五秒钟或更长时间。

以下是列表中的前三个值（你的可能不同，因为这些是随机生成的）：

```
In [165]: shared_list[:3]
Out[165]: [326, 159, 155]
```

让我们使用 NumPy 的 isin() 函数重复此练习。这个优化过的函数将目标数组中的每个元素与另一个数组进行比较并返回一个布尔值。我们可以将其与索引结合，以返回值为 true 的元素：

```
In [166]: data_a[np.isin(data_a, data_b)]
Out[166]: array([326, 159, 155, ..., 136, 416, 307])
```

与之前的标准 Python 循环相比，此计算几乎是瞬间完成的。

向量化还允许编写更简洁、更易读的代码，可以类似于数学表达式。例如，要将两个数组相乘，你可以省略编写嵌套循环，只需写出 `arr1 * arr2`，如下所示：

```
In [167]: arr1 = np.array([[1, 1, 1], [2, 2, 2]])

In [168]: arr1
Out[168]:
array([[1, 1, 1],
       [2, 2, 2]])
```

```
In [169]: arr2 = np.array([[3, 3, 3], [4, 4, 4]])

In [170]: arr2
Out[170]:
array([[3, 3, 3],
       [4, 4, 4]])
```

```
In [171]: arr1 * arr2
Out[172]:
array([[ 3, 3, 3],
       [8, 8, 8]])
```

此行为适用于所有基本算术运算，例如加法、减法、乘法和除法。

## 广播

广播技术允许对形状不同的数组进行运算。要了解其工作原理，请考虑图 18-10，其中一个包含四个元素的一维数组乘以一个包含单个元素的一维数组。

![](img/3b0a354c7b79ca72ad906e36596b24ff_559_0.png)

图 18-10：将一维 ndarray 与标量相乘时的广播示例

如你所见，较小的数组会被拉伸到较大的数组，直到它们形状兼容。形状为 (1,) 的数组变成形状为 (4,) 的数组，其单个值被重复，以便可以进行逐元素乘法。这种行为同样适用于标量与数组之间的运算。

要使广播正常工作，两个数组的维度必须兼容。当两个维度相等或其中一个为 1 时，它们即为兼容。NumPy 通过比较数组形状元组来确定这种兼容性，从末尾（最右侧）维度开始向左比较。例如，要检查不同的 24 元素 3D 数组是否可广播，NumPy 会比较它们的形状元组，如图 18-11 所示。

![](img/3b0a354c7b79ca72ad906e36596b24ff_560_0.png)

图 18-11：检查 3D 数组维度的兼容性（灰色阴影值）

从末尾维度 1 开始，NumPy 确定两组数组都是兼容的，因为至少有一个等于 1。对于下一个比较 2 也是如此，但底部一组在最后一个比较 6 中失败，因为 6 和 3 不相等。因此，我们无法在这两个数组之间执行任何数学运算。

相比之下，在图 18-12 中，二维数组和一维数组是兼容的，因此一维数组可以向下广播以填充缺失的行。

![](img/3b0a354c7b79ca72ad906e36596b24ff_560_1.png)

图 18-12：将二维数组加到一维数组时的广播示例

这允许逐元素相加。根据需要，广播可以沿行、列或平面进行。有关广播的更多信息（包括实际示例），请访问 https://numpy.org/doc/stable/user/basics.broadcasting.html。

## 矩阵点积

在 NumPy 中，数组之间的基本乘法是逐元素执行的。换句话说，一个数组中的每个元素都与第二个数组中的对应元素相乘。这包括二维数组（也称为矩阵）的乘法。

然而，你可能还记得数学课上学过，正确的矩阵乘法涉及对行和列进行运算，而不是元素。这就是矩阵点积，其中第一个矩阵的行与第二个矩阵的列相乘，然后将结果相加，如图 18-13 中灰色阴影值所示。这个过程不仅不是 _逐元素_ 的，而且还不满足交换律，因为 arr1 * arr2 不等于 arr2 * arr1。

![](img/3b0a354c7b79ca72ad906e36596b24ff_561_0.png)

图 18-13：矩阵点积

要以这种方式乘以两个矩阵，NumPy 提供了 dot() 函数。以下是使用图 18-13 中矩阵的示例：

```
In [172]: arr1 = np.array([[0, 1], [2, 3]])

In [173]: arr2 = np.array([[4, 5], [6, 7]])

In [174]: np.dot(arr1, arr2)
Out[174]:
array([[ 6, 7],
       [26, 31]])
```

你也可以使用替代语法 arr1.dot(arr2) 来计算点积。

除了点积之外，NumPy 还附带其他用于执行线性代数的函数。要查看完整列表，请访问 https://numpy.org/doc/stable/reference/routines.linalg.html。

## 递增和递减数组

你可以使用 += 等增量运算符来更改数组中的值，而无需创建新数组。以下是使用一维数组的一些示例：

```
In [175]: arrid = np.array([0, 1, 2, 3])

In [176]: arrid += 10

In [177]: arrid
Out[177]: array([10, 11, 12, 13])

In [178]: arrid -= 10

In [179]: arrid
Out[179]: array([0, 1, 2, 3])

In [180]: arrid *= 2

In [181]: arrid
Out[181]: array([0, 2, 4, 6])
```

在这些情况下，标量值会应用到数组中的每个元素。





## 使用 NumPy 函数

与 Python 标准 math 模块一样，NumPy 自带一组数学函数。这些函数包括通用函数和聚合函数。通用函数（也称为 ufunc）以逐元素的方式运作，并生成与输入大小相同的新数组。聚合函数作用于整个数组并产生单个值，例如数组中元素的总和。

## 通用函数

执行简单逐元素转换（例如取对数或对元素求平方）的通用函数称为一元 ufunc。要使用它们，请调用函数并传入 ndarray，如下所示：

```
In [182]: arr1d = np.array([10, 20, 30, 40])
In [183]: np.log10(arr1d)
Out[183]: array([1. , 1.30103 , 1.47712125, 1.60205999])
In [184]: np.square(arr1d)
Out[184]: array([ 100, 400, 900, 1600], dtype=int32)
```

一些更有用的一元 ufunc 列于表 18-4 中。完整列表可访问 [https://numpy.org/doc/stable/reference/ufuncs.html#ufuncs/](https://numpy.org/doc/stable/reference/ufuncs.html#ufuncs/) 查看。

表 18-4: 有用的 NumPy 一元通用函数

| Function | Description |
| :--- | :--- |
| abs | 计算每个元素的绝对值 |
| fabs | 计算每个元素的绝对值并返回浮点数 |
| all | 测试沿轴的所有数组元素是否计算为 True |
| any | 测试沿轴的任何数组元素是否计算为 True |
| ceil | 计算大于或等于每个元素的最小整数 |
| floor | 计算小于或等于每个元素的最大整数 |
| clip | 将数组中的值限制在指定的 min、max 范围内 |
| round | 将数组中的值四舍五入到指定的小数位数 |
| exp | 计算每个元素的指数（e^x） |
| log, log10, log2 | 按元素计算自然对数、以 10 为底或以 2 为底的对数 |
| rint | 将元素四舍五入到最接近的整数并保留 dtype |
| sign | 计算每个元素的符号（正=1，零=0，负=-1） |
| sqrt | 计算每个元素的平方根 |
| square | 计算每个元素的平方 |
| modf | 以新数组形式返回数组的小数部分和整数部分 |
| isnan | 返回布尔数组，指示 NaN（非数字）值 |
| degrees | 将表示弧度的元素转换为角度 |
| radians | 将表示角度的元素转换为弧度 |
| cos, sin, tan | 计算每个元素的余弦、正弦或正切 |
| cosh, sinh, tanh | 计算每个元素的双曲余弦、双曲正弦或双曲正切 |
| arccos, arcsin, arctan | 按元素计算反三角函数 |
| arccosh, arcsinh, arctanh | 按元素计算反双曲三角函数 |
| sort | arr.sort() 原地排序；np.sort() 返回排序后的副本 |

接受两个数组作为输入并返回单个数组的通用函数称为 *二元 ufuncs*。以下二进制函数查找两个数组中的最大值和最小值，并将其返回到新数组中：

```
In [185]: a = np.array([1, 2, 500])
In [186]: b = np.array([0, 2, -1])
In [187]: np.maximum(a, b)
Out[187]: array([ 1, 2, 500])
In [188]: np.minimum(a, b)
Out[188]: array([ 0, 2, -1])
```

其他一些二进制函数列于表 18-5 中。

| Function | Description |
| :--- | :--- |
| add | 按元素相加数组 |
| subtract | 按元素从第一个参数数组中减去第二个参数数组 |
| multiply | 按元素相乘数组 |
| divide | 按元素相除数组 |
| floor_divide | 相除数组并截断余数 |
| power | 将第一个数组中的元素提升到第二个数组中的幂 |
| maximum, fmax | 按元素返回最大值，fmax 忽略 NaN 值 |
| minimum, fmin | 按元素返回最小值，fmin 忽略 NaN 值 |
| mod | 按元素返回模 |
| copysign | 将第二个数组中值的符号复制到第一个数组中的值 |
| greater | 返回按元素大于比较的布尔数组 |
| greater_equal | 返回按元素大于或等于比较的布尔数组 |
| less | 返回按元素小于比较的布尔数组 |
| less_equal | 返回按元素小于或等于比较的布尔数组 |
| equal | 返回按元素相等比较的布尔数组 |
| not_equal | 返回按元素不等比较的布尔数组 |

有关通用函数的更多信息，请访问：https://numpy.org/doc/stable/user/basics.ufuncs.html。

## 统计方法

NumPy 还带有用于计算整个数组或沿轴数据的统计信息的方法。将数组中的元素归约为单个值可称为聚合或归纳。

让我们使用随机生成的整数的二维数组来试用其中一些方法：

```
In [189]: arr = np.random.randint(100, size=(3, 5))
```

```
In [190]: arr
Out[190]:
array([[85, 77, 0, 10, 24],
       [16, 39, 94, 11, 21],
       [71, 54, 8, 73, 98]])
```

要计算此数组中所有元素的平均值，请使用点表示法在数组上调用 mean()：

```
In [191]: arr.mean()
Out[191]: 45.4
```

您也可以将数组传递给 mean() 函数，如下所示：

```
In [192]: np.mean(arr)
Out[192]: 45.4
```

可选的 axis 参数允许您指定计算统计信息的轴。例如，指定 axis 1 表示计算跨列执行，生成一个与数组行数相同元素数量的一维数组：

```
In [193]: arr.mean(axis=1)
Out[193]: array([39.2, 36.2, 60.8])
```

指定 axis 0 告诉函数沿行计算。在以下示例中，这将生成一个包含五个元素的一维数组，等于列数：

```
In [194]: arr.sum(axis=0)
Out[194]: array([172, 170, 102, 94, 143])
```

这些函数也可以不带 axis 关键字调用：

```
In [195]: arr.mean(1)
Out[195]: array([ 39.2 , 36.2 , 60.8 ])
```

表 18-6 列出了数组的一些有用统计方法。您可以使用整个数组或指定轴。

| Function | Description |
|---|---|
| argmin | 具有最小值的元素的索引 |
| argmax | 具有最大值的元素的索引 |
| count_nonzero | 计算数组中非零值的数量 |
| cumprod | 从索引 1 开始的元素累积乘积 |
| cumsum | 从索引 0 开始的元素累积和 |
| mean | 元素的算术平均值 |
| min | 元素的最小值 |
| max | 元素的最大值 |
| std | 元素的标准差 |
| sum | 元素的总和 |
| var | 元素的方差 |

请注意，NumPy 还带有 apply_along_axis() 聚合函数，允许您将统计函数、轴和数组作为参数提供。

以下是使用前一个数组的示例：

```
In [196]: np.apply_along_axis(np.mean, axis=1, arr=arr)
Out[196]: array([ 37.4 , 31. , 74.4])
```

您也可以定义自己的函数并将其传递给 apply_along_axis()：

```
In [197]: def cube(x):
    ...
    return x ** 3
```

```
In [198]: np.apply_along_axis(cube, axis=1, arr=arr)
Out[198]:
array([[614125, 456533, 0, 1000, 13824],
       [4096, 59319, 830584, 1331, 9261],
       [357911, 157464, 512, 389017, 941192]], dtype=int32)
```

请注意，在这些示例中，您能够在不显式遍历每个元素的情况下处理数组。同样，这是 NumPy 的巨大优势之一。

## 生成伪随机数

NumPy 自带用于从不同类型的概率分布创建数组的函数。这些函数对于生成随机数据以测试机器学习模型、创建具有已知形状或分布的数据分布、为蒙特卡洛模拟随机抽取数据等任务非常有用。它们的速度也比 Python 内置 random 模块中的类似函数快至少一个数量级。

表 18-7 列出了 np.random 中的一些函数。完整列表，请访问 https://numpy.org/doc/stable/reference/random/index.html。

| Function | Description |
| :--- | :--- |
| beta | 从 Beta 分布中抽取样本 |
| binomial | 从二项分布中抽取样本 |
| chisquare | 从卡方分布中抽取样本 |
| gamma | 从 Gamma 分布中抽取样本 |
| normal | 从正态（高斯）分布中抽取随机样本 |
| permutation | 返回一个排列范围或序列的随机排列 |
| power | 从幂函数分布中抽取 |
| rand | 创建一个给定形状的数组，填充来自 [0, 1) 上均匀分布的随机样本 |
| randint | 返回从 low（包含）到 high（不包含）的随机整数 |
| randn | 返回来自“标准正态”分布的样本（或样本） |
| random | 返回半开区间 [0.0, 1.0) 中的随机浮点数 |
| seed | 更改随机数生成器的种子 |
| shuffle | 原地随机排列序列 |
| uniform | 从半开区间 (low, high) 上的均匀分布中抽取样本 |

## 读写数组数据

NumPy 可以以二进制和文本格式从磁盘加载和保存数据。支持的文本格式为 *.txt 和 *.csv。通常，您会希望使用基于 NumPy 构建的 pandas 库来处理文本或表格数据。我们将在第 20 章中介绍 pandas。





以二进制格式存储和检索数据时，NumPy 提供了 save() 和 load() 函数。要将数组保存到磁盘，只需传递文件名和数组作为参数，如下所示：

```
In [199]: arr = np.arange(8).reshape(2, 4)

In [200]: arr
Out[200]:
array([[0, 1, 2, 3],
       [4, 5, 6, 7]])
```

```
In [201]: np.save('my_array', arr)
```

这将生成二进制文件 my_array.npy（.npy 扩展名会自动添加）。

要重新加载此文件，请输入以下内容：

```
In [202]: np.load('my_array.npy')
Out[202]:
array([[0, 1, 2, 3],
       [4, 5, 6, 7]])
```

np.savez() 函数允许您将多个数组保存到单个未压缩的 .npz 格式文件中。提供关键字参数可让您在输出文件中以相应名称存储它们：

```
In [203]: arr1 = np.arange(5)

In [204]: arr2 = np.arange(4)

In [205]: np.savez('array_arch.npz', a=arr1, b=arr2)

In [206]: archive = np.load('arch_arr.npz')

In [207]: archive['a']
Out[207]: array([0, 1, 2, 3, 4])
```

如果将数组指定为位置参数（无关键字），则默认情况下它们的名称将为 arr_0、arr_1 等等。

在存档时压缩数据，请使用 savez_compressed() 函数：

```
In [208]: np.savez_compressed('arch_arr_compressed.npz', a=arr1, b=arr2)
```

如果您确实想要读取文本文件，NumPy 提供了 genfromtxt()（从文本生成）函数。例如，要加载 .csv 文件，您需要将文件路径、分隔值的字符（逗号）以及数据列是否包含标题传递给该函数，如下所示：

```
In [209]: arr = np.genfromtxt('my_data.csv', delimiter=',', names=True)
```

这将生成一个包含记录而非单个项目的 *结构化* 数组。我们尚未讨论结构化数组，因为它们是低级工具，我们将使用 pandas 来执行加载 *.csv* 文件等操作。但是，您可以在 https://numpy.org/doc/stable/user/basics.rec.html 上阅读更多关于结构化数组的内容。

### 测试您的知识

- 11. 为什么此输出数组的前两个元素中有这么多空白：[[ 0, 2, -10000]]？
- 12. 您会使用哪个函数将高维数组展平为一维数组？
  - a. meshgrid()
  - b. vsplit()
  - c. ravel()
  - d. thresh()
- 13. 对于数组 [[0, 1, 2], [3, 4, 5], [6, 7, 8]]，切片 arr2d[:, 2] 会产生什么？
  - a. array([1])
  - b. array([2, 5])
  - c. array([6, 7])
  - d. array([3, 4, 5])
- 14. 在 NumPy 中，数组乘法是如何进行的：
  - a. 按行按列
  - b. 按列按行
  - c. 按元素
  - d. 先按行按行，再按列按列
- 15. 哪个数组可以与形状为 (4, 3, 6, 1) 的数组进行广播？
  - a. [4, 6, 6, 1]
  - b. [1, 6, 3, 1]
  - c. [4, 1, 6, 6]
  - d. [6, 3, 1, 6]

### 摘要

在处理均匀数据集时，NumPy 的 ndarrays 是比 Python 列表等竞争性数据结构更快、更高效的替代方案。无需使用 for 循环即可执行复杂计算，且 ndarrays 所需内存远少于其他 Python 数据类型。

本章涉及了大量 NumPy 基础知识，但仍有更多内容可学习。为了扩展您的 NumPy 知识，我推荐 NumPy 的 "Beyond the Basics"（超越基础）页面（https://numpy.org/doc/stable/user/info/beyond-basics.html）以及 Wes McKinney 所著的《Python for Data Analysis: Data Wrangling with Pandas, NumPy, and IPython，第 2 版》（O'Reilly, 2018）。

在您开始应用 NumPy 之前，您会想查看接下来的两章，关于 Matplotlib 和 pandas。这些库构建在 NumPy 之上，并提供更高级别的封装器，用于执行数据分析和绘图。

# 19

# 揭秘 Matplotlib

![](img/3b0a354c7b79ca72ad906e36596b24ff_570_0.png)

即使在 Python 中可用的大量绘图包中，Matplotlib 也脱颖而出。它于 2003 年推出，旨在为科学和工程提供类似 MATLAB 的绘图界面，如今已主导 Python 中的绘图。它催生了众多可视化插件，例如 seaborn，并为 pandas 等流行的分析工具提供底层绘图功能。掌握 Matplotlib 后，您可以生成快速简单的图表，也可以制作精巧复杂的图表，同时控制显示的每个方面。

Matplotlib 库随 Anaconda 预安装。得益于其成熟度、普及度和开源地位，它拥有一个庞大的支持社区，随时准备为您提供建议和代码示例。最佳资源是著名的 Matplotlib 画廊（https://matplotlib.org/stable/gallery/index.html），其中包含代码“食谱”，可用于制作您能想象的几乎任何类型的图表。

像任何强大的软件一样，正如一位作者所说，Matplotlib 可能“语法繁琐”。最简单的图表很容易，但难度会迅速增加。即使 Matplotlib 画廊等资源提供了有用的代码示例，如果您想要与提供的内容略有不同的东西，您可能会发现自己抓耳挠腮。事实上，许多人通过复制粘贴他人的代码，然后对边缹进行修改，直到得到自己喜欢的东西来使用 Matplotlib。一位用户曾告诉我：“无论我使用多少次 Matplotlib，它总感觉像是第一次！”

幸运的是，您可以通过花时间学习该包的关键方面来极大地缓解这种痛苦。因此，在本章中，我们将学习 Matplotlib 图表的基础知识，包括其两种绘图接口以及制作多面板、动画和自定义图表的方法。掌握这些知识后，您可能会发现 Matplotlib 是一个值得拥抱的工具，而不是回避或勉强使用的工具。

但是，如果您不渴望成为绘图战士，请看看下一章中更简单的 seaborn 封装器。如果 seaborn 超出了您的需求，还有更简单——但不够灵活——的 pandas 绘图选项。

### 图表解剖

理解 Matplotlib 的第一步是掌握其图表中有时令人尴尬的术语。为此，让我们解剖一个图表及其组件。

Matplotlib 中的图表保存在 Figure 对象中（Figure 19-1 左侧）。这是一个空白画布，代表所有图表元素的顶级容器。除了提供绘制图表的画布外，Figure 对象还控制图表大小、宽高比、同一画布上多个图表之间的间距以及将图表输出为图像的功能。

![](img/3b0a354c7b79ca72ad906e36596b24ff_571_0.png)

Figure 19-1: Matplotlib 图表的 Figure、Axes 和 axis 组件

图表本身——即您和我所认为的图形——由 Axes 类表示（Figure 19-1，中心）。此类包括大多数图形元素，例如线条、多边形、标记（点）、文本、标题等，以及作用于它们的方法。它还设置坐标系。Figure 可以包含多个 Axes 对象，但每个 Axes 对象只能属于一个 Figure。

不应将 Axes 对象与 Axis 元素混淆，后者表示图表（例如 x 轴或 y 轴）上的数值（Figure 19-1，右侧）。这包括刻度标记、标签和限制。所有这些元素都包含在 Axes 类中。

Figure 19-1 中的每个组件都存在于层次结构中（Figure 19-2）。最低层包括 Figure 19-1 中的元素，例如每个轴、轴刻度标记和标签以及曲线（Line2D）。最高级别是 Figure 对象，它充当其下所有内容的容器。

![](img/3b0a354c7b79ca72ad906e36596b24ff_572_0.png)

Figure 19-2: Figure 19-1 中图表组件的层次结构

因为 Figure 对象可以容纳多个 Axes 对象，所以 Figure 19-2 中可以有多个 Axes 对象指向 Figure。常见的示例是子图，其中一个 Figure 画布并排容纳两个或多个不同的图表。

### pyplot 和面向对象方法

使用 Matplotlib 进行绘图有两种主要接口。使用第一种（称为 pyplot 方法），您依赖 Matplotlib 的内部 pyplot 模块自动创建和管理 Figure 和 Axes 对象，然后使用 pyplot 方法对其进行操作以进行绘图。pyplot 方法主要用于处理单个图表，减少了您需要知道和编写的代码量。它是类似 MATLAB 的 API，对于快速交互式工作非常方便。

使用第二种方法（称为面向对象样式），您显式创建 Figure 和 Axes 对象，然后在生成的对象上调用方法。这使您对自定义图表和跟踪大型程序中的多个图表拥有最大控制权。如果您先创建 Axes 对象，也更容易理解与其他库的交互。

在接下来的章节中，我们将探讨这两种方法。但是，根据 Matplotlib 文档，为了保持一致性



你应该 _选择一种方法并坚持使用它_。他们建议使用面向对象风格，特别是对于复杂的图表，以及打算作为更大项目一部分重复使用的方法和脚本。

可以肯定的是，初学者觉得 Matplotlib 令人生畏的原因之一，是他们在现有代码中看到了这些方法的混合，例如在 Stack Overflow 等问答网站上。由于这是不可避免的，我建议你通读两种方法的描述，以便你能为自己做出明智的选择，并在旧代码或教程中遇到另一种方法时有所了解。

### 使用 pyplot 方法

要使用 pyplot 方法生成简单图表，请使用 Jupyter Qt 控制台。要从基础环境启动控制台，请打开 Anaconda 提示符（Windows）或终端（macOS 或 Linux）。

首先，运行以下命令（如果提示符名称中包含 "base"，可以忽略此命令）：

```
conda activate base
```

接下来，输入以下内容：

```
jupyter qtconsole
```

现在，将 Matplotlib 的 pyplot 模块导入控制台。为方便起见，并按照惯例，你应该使用别名 plt：

```
In [1]: import matplotlib.pyplot as plt
```

默认情况下，控制台中的图表将 _内联_ 显示（在控制台内）。要启用图表交互性（例如缩放和平移），可以使用魔法命令 `%matplotlib qt`。后续图表将在带有工具栏的外部 Qt 窗口中呈现。要恢复内联绘图，请使用 `%matplotlib inline` 魔法命令。

> **注意**  
> _在 Jupyter Notebook 中，你也可以使用 `%matplotlib notebook` 来启用单元格内交互性。不过，由于渲染在服务器端完成，这可能会导致绘制图表时出现一些延迟。_

现在，导入 NumPy 并使用它生成一个用于绘图的简单一维数组：

```
In [2]: import numpy as np
```

```
In [3]: data = np.arange(5, 10)
```

```
In [4]: data
Out[4]: array([5, 6, 7, 8, 9])
```

要绘制数据，请将其传递给名副其实的 plot() 方法：

```
In [5]: plt.plot(data);
```

行末的分号会抑制 Figure 对象名称的显示，你不需要它。现在你应该在控制台中看到图 19-3。

![](img/3b0a354c7b79ca72ad906e36596b24ff_574_0.png)

图 19-3：简单的自动生成折线图

这里有两点值得注意：我们在代码中没有显式引用 Figure 或 Axes 对象，因为 pyplot 在幕后处理了这些内容。我们也没有指定要在图表中显示哪些元素，包括沿 x 轴和 y 轴显示的刻度和值。相反，Matplotlib 查看了你的数据，并对你想要的图表类型以及如何对其进行注释做出了智能选择。

同样，plot() 方法用于绘制折线图，scatter() 用于绘制散点图，bar() 用于绘制柱状图，hist() 用于绘制直方图，pie() 用于绘制饼图，等等。我们将在接下来的章节中介绍其中许多方法，你也可以访问 https://matplotlib.org/stable/plot_types/index。

这些方法的自动化特性在你想要快速探索数据集时很有用，但生成的图表通常过于简单，不适合用于演示文稿或报告。一个问题是，plt.plot() 等方法的默认配置假设你希望每个轴的大小与输入数据的范围匹配（例如，如果数据限制在 5 到 8 之间，则 x 轴从 5 到 8，而不是 0 到 10）。它还假设你不需要图例、标题或轴标签，并且希望线条和标记以蓝色绘制。情况并不总是如此，因此 pyplot 提供了许多方法来使用标题、轴标签、网格等来美化图表。我们将在下一节介绍这些内容。

## 使用 pyplot 方法创建和操作图表

尽管 pyplot 被认为比面向对象风格更简单，但它仍然可以生成非常精巧的图表。为了演示，让我们使用一些 pyplot 方法来创建比图 19-3 中所示更复杂的图表。

悬链线是链条两端悬挂时所呈现的形状。它是自然界和建筑中常见的形状，例如在风压下的方形帆船以及密苏里州圣路易斯的著名拱门。你可以在控制台窗口中输入以下代码来生成悬链线，其中 cosh(x) 表示 x 值的双曲余弦：

```
In [6]: import numpy as np
In [7]: x = np.arange(-5, 5, 0.1)
In [8]: y = np.cosh(x)
```

现在，让我们使用宽度为 3 的黑色线条绘制悬链线，并添加标题、轴标签、轴值限制和背景网格。请务必在前六行后使用 CTRL-ENTER 以防止过早生成图表。在最后一行之后，你可以按 ENTER。

```
In [9]: plt.title('A Catenary')
    ...: plt.xlabel('Horizontal Distance')
    ...: plt.ylabel('Height')
    ...: plt.xlim(-8, 8)
    ...: plt.ylim(0, 60)
    ...: plt.plot(x, y, lw=3, color='k');
```

对于线条颜色，'k' 表示 "black" 的单字符简写表示法。你可以在 https://matplotlib.org/stable/tutorials/colors/colors.html 上查看更多颜色选项，并在 https://matplotlib.org/stable/api/_as_gen/matplotlib.pyplot.plot.html 上了解更多 plt.plot() 参数。你的输出应该类似于图 19-4。

在 Matplotlib 中，在图表画布上呈现的元素（如标题、图例或线条）称为 Artist 对象。标准图形对象（如矩形、圆形和文本）称为原始 Artist。保存原始元素的对象（如 Figure、Axes 和 Axis 对象）称为容器 Artist。

![](img/3b0a354c7b79ca72ad906e36596b24ff_576_0.png)

图 19-4：悬链线折线图

用于绘图和处理 Artist 的一些常见 pyplot 方法分别列于表 19-1 和表 19-2 中。要查看完整列表，请访问 https://matplotlib.org/stable/api/pyplot_summary.html。单击此在线列表中的方法名称将转到有关方法参数的详细信息，以及示例应用程序。要了解有关 Artist 的更多一般信息，请访问 https://matplotlib.org/stable/tutorials/intermediate/artists.html。

表 19-1：用于创建图表的有用 pyplot 方法

| 方法 | 描述 | 示例 |
| :--- | :--- | :--- |
| bar | 绘制柱状图 | plt.bar(x, height, width=0.8) |
| barh | 绘制水平柱状图 | plt.barh(x, height) |
| contour | 绘制等高线图 | plt.contour(X, Y, Z) |
| contourf | 绘制填充等高线图 | plt.contourf(X, Y, Z, cmap='Greys') |
| hist | 绘制 2D 直方图 | plt.hist(x, bins) |
| pie | 显示饼图 | plt.pie(x=[8, 80, 91], labels=['A', 'B', 'C']) |
| plot | 将数据绘制为线条/标记 | plt.plot(x, y, 'r-+') # 红色十字 |
| polar | 绘制极坐标图 | plt.polar(theta, r, 'bo') # 蓝色圆点 |
| scatter | 绘制散点图 | plt.scatter(x, y, marker='o') |
| stem | 绘制到 y 坐标的垂直线 | plt.stem(x, y) |

表 19-2：用于操作图表的有用 pyplot 方法

| 方法 | 描述 | 示例 |
| :--- | :--- | :--- |
| annotate | 向 Axes 添加文本、箭头 | plt.annotate('text', (x, y)) |
| axis | 设置轴属性（最小值、最大值） | plt.axis([xmin, xmax, ymin, ymax]) |
| axhline | 添加水平线 | plt.axhline(y, loc, lw=5) |
| axvline | 添加垂直线 | plt.axvline(x_loc, lw=3, c='red') |
| close | 关闭图表 | plt.close() |
| draw | 如果交互模式关闭，则更新 | plt.draw() |
| figure | 创建或激活图表 | plt.figure(figsize=(4.0, 6.0)) |
| grid | 添加网格线 | plt.grid() |
| imshow | 将数据显示为图像 | pic = plt.imread('img.png')<br>plt.imshow(pic, cmap='gray') |
| legend | 在 Axes 上放置图例 | plt.plot(data, label='Data')<br>plt.legend() |
| loglog | 在每个轴上使用对数缩放 | plt.loglog() |
| minorticks_off | 从轴中移除次要刻度 | plt.minorticks_off() |
| minorticks_on | 在轴上显示次要刻度 | plt.minorticks_on() |
| savefig | 保存为 .jpg、.png、.pdf 等 | plt.savefig('filename.jpg') |
| semilogx | 在 x 轴上使用对数缩放 | plt.semilogx() |
| semilogy | 在 y 轴上使用对数缩放 | plt.semilogy() |
| set_cmap | 设置颜色映射 | plt.set_cmap('Greens') |
| show | 显示从终端运行或交互模式关闭时的图表 | plt.show() |
| subplot | 在图表上创建子图 | plt.subplot(nrows, ncols, index) |
| text | 向 Axes 添加文本 | plt.text(x, y, 'text') |
| tight_layout | 调整子图中的填充 | plt.tight_layout(pad=3) |
| title | 向 Axes 添加标题 | plt.title('text') |
| xkcd | 启用 xkcd 手绘风格* | plt.xkcd() |
| xlabel | 设置 x 轴标签 | plt.xlabel('text') |
| xlim | 设置 x 轴限制 | plt.xlim(xmin, xmax) |
| xticks | 设置刻度信息 | plt.xticks([0, 2], rotation=30) |
| ylabel | 设置 y 轴标签 | plt.ylabel('text') |
| ylim | 设置 y 轴限制 | plt.ylim(ymin, ymax) |
| yticks | 设置刻度信息 | plt.yticks([0, 2], rotation=30) |

*要获得最佳效果，应安装 Humor Sans 字体。

请注意，表中的代码示例表示简单情况。大多数方法接受许多参数，让你能够针对...精细调整你的图表。

到诸如字体样式和大小、线宽和颜色、旋转角度、爆炸视图等属性，以及更多内容（参见 https://matplotlib.org/stable/api/pyplot__summary.html）。

## 使用子图

迄今为止，我们一直使用单个图形，但有时你会希望将两个图并排比较，或将多个图表捆绑到汇总显示中。针对这些情况，Matplotlib 提供了 subplot() 方法。

要了解其工作原理，让我们先为两个不同的正弦波生成数据。

```
In [10]: time = np.arange(-12.5, 12.5, 0.1)
In [11]: amplitude = np.sin(time)
In [12]: amplitude_halved = np.sin(time) / 2
```

比较这些波形的一种方法是将它们绘制在同一个 Axes 中，如下所示：

```
In [13]: plt.plot(time, amplitude, label='sine1')
...: plt.plot(time, amplitude_halved, lw=3, ls='--', label='sine2')
...: plt.legend();
```

这将生成图 19-5 中的输出。默认情况下，曲线在 Qt 控制台中以不同颜色绘制，但由于这是一本黑白书，我们为 amplitude_halved 数据使用了不同的线宽（lw）和线型（ls），以将其与 amplitude 数据区分开。plt.plot() 中的 label 参数也允许使用图例。有关标记和线型可用字符的列表，请访问 https://matplotlib.org/stable/api/_as_gen/matplotlib.pyplot.plot.html。

![](img/3b0a354c7b79ca72ad906e36596b24ff_578_0.png)

图 19-5：在同一个 Axes 对象中绘制的两个正弦波

如果你要比较多个曲线，单个图表可能会变得杂乱且难以阅读。在这些情况下，你会希望使用由 subplot() 方法创建的单独堆叠图。图 19-6 描述了此方法的语法，其中四个子图（Axes）被放置在一个 Figure 容器中。

![](img/3b0a354c7b79ca72ad906e36596b24ff_579_0.png)

图 19-6：理解 subplot() 方法

子图将按网格排列，传递给 subplot() 方法的前两个参数指定此网格的尺寸。第一个参数表示网格中的行数，第二个参数表示列数，第三个参数是活动子图的索引（在图中以灰色突出显示）。

活动子图是你在调用 plot() 或 scatter() 等方法时当前正在绘制的子图。与 Python 中的大多数事物不同，第一个索引是 1，而不是 0。

Matplotlib 使用一个称为“当前图形”（current figure）的概念来跟踪当前正在处理哪个 Axes。例如，当你调用 plt.plot() 时，pyplot 会创建一个新的“当前图形”Axes 来进行绘制。这就是为什么在处理图表时必须在控制台中按 CTRL-ENTER。一旦你按下 ENTER，图表即完成，并会排队一个新的“当前图形”。在使用多个子图时，index 参数告诉 pyplot 哪个子图代表“当前图形”。

> 为方便起见，你不需要在 subplot() 参数中使用逗号。例如，plt.subplot(223) 的作用与 plt.subplot(2, 2, 3) 相同，尽管它可能可读性较差。

现在，让我们将正弦波绘制为两个单独的堆叠图。过程是调用 subplot() 方法并更改其活动子图参数以更改当前子图。对于每个当前子图，plot() 方法将发布特定于该子图的数据，如下所示：

```
In [14]: plt.subplot(2, 1, 1)
...: plt.plot(time, amplitude, label='sine1')
...: plt.legend(loc='upper right')
...:
...: plt.subplot(2, 1, 2)
...: plt.ylim(-1, 1)
...: plt.plot(time, amplitude_halved, label='sine2')
...: plt.legend(loc='best');
```

请注意，如果你不在第二个图上设置 y 轴限制，pyplot 会自动缩放图表，使两个子图看起来相同。因为我们使用 ylim() 方法手动设置了比例，所以很明显第二个正弦波的振幅是第一个的一半（图 19-7）。

![](img/3b0a354c7b79ca72ad906e36596b24ff_580_0.png)

图 19-7：在两个水平子图中显示的正弦波

这些图表看起来有点拥挤。让我们通过调用 tight_layout() 方法并传递一个 pad 值来给它们留出一些空间。pad 值越大，图表之间的间距越大，尽管可容纳的空间有限制。还有其他参数可用于精细调整显示；例如，可以使用 h_pad 和 w_pad 填充相邻子图边缘之间的高度和宽度。

使用箭头键调出之前的代码，并添加 tight_layout() 方法，如下所示：

```
In [15]: plt.subplot(2, 1, 1)
...: plt.plot(time, amplitude, label='sine1')
...: plt.legend(loc='upper right')
...:
...: plt.subplot(2, 1, 2)
...: plt.ylim(-1, 1)
...: plt.plot(time, amplitude_halved, label='sine2')
...: plt.legend(loc='best')
...:
...: plt.tight_layout(pad=2)
```

这将生成图 19-8 中的图表。现在很清楚哪个 x 轴对应哪个子图。

![](img/3b0a354c7b79ca72ad906e36596b24ff_581_0.png)

图 19-8：在图形上调用 tight_layout() 的结果

你刚刚了解了 subplot() 方法如何让你将图形细分为不同的绘图区域，然后将绘图命令集中在单个子图上。为了帮助你管理更复杂的图表，Matplotlib 提供了 GridSpec 类，我们将在下一节中介绍。

## 测试你的知识

- 1. Axes 对象表示：
  - a. 图表的 x、y 和 z 轴
  - b. 图表的单个元素，例如标题和图例
  - c. 单个图形元素的容器
  - d. 空白画布

- 2. 判断正误：对于复杂的图表，以及打算作为大型项目一部分重复使用的方法和脚本，Matplotlib 文档建议使用面向对象的样式。

- 3. 哪段代码会生成一个宽四列、高三行且第二个子图处于活动状态的子图网格？
  - a. plt.subplot(3, 4, 1)
  - b. plt.subplots(3, 4, 2)
  - c. plt.subplot(4, 3, 2)
  - d. plt.subplot(342)

- 4. `%matplotlib qt` 魔法命令用于：
  - a. 在控制台中启用图形
  - b. 在 Jupyter Notebook 中允许交互式图形
  - c. 打开带有交互式控件的外部窗口
  - d. 在使用外部窗口后恢复内联图形

- 5. 使用以下数据创建一个 Python 字典，记录火箭高度：Atlas: 57，Falcon9: 70，Saturn V: 111，Starship: 120。绘制数据的柱状图，将 y 轴标记为表示米单位的高度，并将柱宽设置为 0.3。

## 使用 GridSpec 构建多面板显示

matplotlib.gridspec 模块包含一个 GridSpec 类，它允许你将 Figure 拆分为一个子区域网格。这反过来又可以帮助你创建宽度和高度不同的子图。生成的 *多面板* 显示对于在演示文稿和报告中汇总信息非常有用。

### 构建火星多面板显示

让我们通过一个示例来学习：想象你正在研究火星上一个古老的湖床。你想总结一些关于赤铁矿、褐铁矿和矾矾石（三种与水成环境相关的含铁矿物）的发现。你已经为一张汇总图（图 19-9）草拟了布局，现在想使用 Matplotlib 来创建它。

![](img/3b0a354c7b79ca72ad906e36596b24ff_582_0.png)

图 19-9：火星研究汇总图的草图（使用表 19-2 中的 xkcd() 方法生成）

如果你想保存代码，可以在 Spyder 文本编辑器或 Jupyter Notebook 中创建此项目，而不是在控制台中。你已经在第 4、5 和 6 章中在这些应用程序里使用过 Matplotlib。如果你在 Jupyter Notebook 中工作，定义图表的所有代码都应包含在同一个单元格中。

首先，如果你还没有这样做，请导入 NumPy 和 Matplotlib：

```python
In [16]: import numpy as np
```

```python
In [17]: import matplotlib.pyplot as plt
```

现在，调用 GridSpec 创建一个 3x3 网格，并将生成的对象赋值给名为 gs（grid spec 的缩写）的变量。在控制台中，在此语句后使用 CTRL-ENTER，因为我们现在将开始定义子图：

```python
In [18]: gs = plt.GridSpec(3, 3)
```

前面的代码创建了一个包含三行三列的网格。要在此网格中放置子图，你需要对 gs 对象进行索引。与 subplot() 方法不同，索引从 0 开始，而不是 1。

图 19-10 显示了子图位置及其网格索引。要放置左上角的子图（用于保存直方图，如图 19-9 所示），请使用 gs[0, :2]。这引用第一行 [0] 和第一、二列 [:-2]。因此，子图跨越第一行的前两列。同样，gs[:2, 2] 跨越第三列的前两行，而 gs[2, 1] 将该子图放置在第三行的中心。

![](img/3b0a354c7b79ca72ad906e36596b24ff_583_0.png)

图 19-10：图 19-9 草图的子图，并标注了它们的 GridSpec 索引

在汇总图中构建子图之前，你需要使用图 19-10 中的索引指定其网格位置。现在让我们为


直方图。由于我们没有真实的火星数据，我们将使用从正态分布中绘制的虚拟数据集（使用 NumPy random.normal() 方法）：

```
plt.subplot(gs[0, :2])
plt.title('Goethite Distribution Location 1')
plt.hist(np.random.normal(0.22, 0.02, size=500), bins=5)
```

np.random.normal() 方法的参数是均值、标准差和从正态分布中抽取的次数。plt.hist() 方法接收此输出，以及直方图的箱数。

这将生成图 19-11 中的图表，但直到整个图表完成后才能看到。由于直方图数据是随机生成的，您的视图可能略有不同。

![](img/3b0a354c7b79ca72ad906e36596b24ff_584_0.png)

图 19-11：直方图子图

接下来，我们将在直方图下方构建等高线图。请注意，我们可以按任意顺序构建子图，但遵循逻辑顺序可以更轻松地稍后返回并编辑代码。一如既往，首先使用 plt.subplot() 在网格上定位子图：

```
plt.subplot(gs[1, :2])
plt.title('Goethite Concentration Location 1')
plt.text(1.3, 1.6, 'O --o-Sample ^')
x, y = np.arange(0, 3, 0.1), np.arange(0, 3, 0.1)
X, Y = np.meshgrid(x, y)
Z = np.absolute(np.cos(X ** 2 + Y) * 2 + np.sin(Y + 3))
plt.contourf(X, Y, Z, cmap='Greys')
plt.colorbar()
```

为了演示在图表上放置文本，添加一个标识样本 A 位置的注释。为此使用的 text() 方法至少需要一个 x,y 位置和一个文本字符串。字符串中的圆圈和线部分（o--）表示指向样本位置的指针。text() 方法还有许多其他参数，包括用于字体大小、颜色和旋转的参数。

接下来，使用 NumPy 生成一些虚拟坐标和网格。`meshgrid()` 方法根据两个给定的一维数组（表示笛卡尔或矩阵索引）创建一个矩形网格。从此网格，我们可以使用方程生成相应的 Z 值。调用 `pyplot.contourf()` 方法并将其传递给坐标和灰色颜色映射，生成填充轮廓。最后发布颜色条。此代码将生成类似于图 19-12 中所示的地图。如果您想更花哨，可以使用箭头艺术家指向样本位置（参见 https://matplotlib.org/stable/tutorials/text/annotations.html#annotating-with-arrow/）。

地点 1 的褐铁矿浓度

![](img/3b0a354c7b79ca72ad906e36596b24ff_585_0.png)

图 19-12：等高线图子图

接下来，我们将生成图 19-9 右上角的散点图。这将绘制地点 1 赤铁矿与褐铁矿浓度的对比图。首先分配网格位置，然后添加标题以及 x 轴和 y 轴的标签。

```
plt.subplot(gs[1:, 2])
plt.title('Loci Goe-Hem Ratio')
plt.xlabel('Hematite mg')
plt.ylabel('Goethite mg')
plt.scatter(np.random.normal(3, 1, 30), np.random.uniform(1, 30, 30))
```

要生成散点图，您将一系列 x, y 值传递给 plt.scatter() 方法。在此示例中，我们将分别使用 NumPy 的正态分布和均匀分布方法随机生成这些值。对于正态方法，参数是均值、标准差和抽取次数。对于均匀方法，它们表示低值和高值以及抽取次数。

这最终将生成图 19-13 中的子图。同样，由于数据是随机生成的，每个散点图都会有所不同。

> 对于包含几千个以上数据点的数据集，将标记类型传递给 plt.plot() 通常比使用 plt.scatter() 效率高得多。原因在于 plt.plot() 将点呈现为克隆，而 plt.scatter() 单独呈现每个点，以便更改标记大小以反映数据值或区分数据集。

![](img/3b0a354c7b79ca72ad906e36596b24ff_586_0.png)

图 19-13：散点图子图

现在，让我们构建三个饼图，记录样本 A、B 和 C 中赤铁矿、褐铁矿和黄铁矾的百分比。我们将这些饼图沿摘要图的底部排列。

每个饼图将使用相同的扇区标签（表示图表中的类别），因此应在一开始就分配这些标签以避免重复代码。此外，我们将使用 plt.pie() 方法的 explode 参数来分离饼图扇区。要指定扇区之间的间隙大小，我们将使用一个名为 explode 的列表，它通过将黄铁矾扇区稍微拉出其余部分来强调它：

```
labels = ['Goethite', 'Hematite', 'Jarosite']
explode = [0.1, 0.1, 0.2]
```

要制作饼图，请将标签（表示图表中的类别）、大小（表示每个类别的百分比）和 explode 列表传递给 plt.pie() 方法：

```
plt.subplot(gs[2, 0])
plt.title("Sample A")
sizes = [35, 55, 10]
plt.pie(sizes, labels=labels, explode=explode)

plt.subplot(gs[2, 1])
plt.title("Sample B")
sizes = [35, 45, 20]
plt.pie(sizes, labels=labels, explode=explode)

plt.subplot(gs[2, 2])
plt.title("Sample C")
sizes = [35, 35, 30]
plt.pie(sizes, labels=labels, explode=explode)
```

通过调用 tight_layout() 方法来完成图表，以在子图之间添加一些间距。在这最后一行之后，如果您在控制台中，请按 ENTER 或 SHIFT-ENTER 以生成最终的多面板图，如图 19-14 所示。

```
plt.tight_layout();
```

![](img/3b0a354c7b79ca72ad906e36596b24ff_587_0.png)

图 19-14：最终多面板摘要图

得益于 Gridspec，摘要显示包含跨越多行和多列的子图。

## 更改子图的宽度和高度

在一定范围内，您可以设置 Gridspec 生成的行和列的宽度和高度。您可以通过 width_ratios 和 height_ratios 参数来实现，这两个参数各接受一个数字列表。只有这些数字之间的比例才重要。例如，要设置我们 3x3 网格中每列的宽度比例，[1, 2, 4] 与 [2, 4, 8] 相同。

为了演示，请输入以下代码以更改我们的火星多面板显示：

```
In [19]: widths = [2, 3, 2]
```

```
In [20]: heights = [2, 10, 3]
```

widths 列表从索引 0 开始处理列宽。heights 列表对行高重复此过程。

现在，调出上一节的代码（如果在控制台中，请使用箭头键），并按如下方式编辑 plt.Gridspec 的调用：

```
In [21]: gs = plt.GridSpec(3, 3, width_ratios=widths, height_ratios=heights)
```

重新运行代码，您应该会看到图 19-15 中的图表。请注意诸如较短的直方图和较高的等高线图等变化。

![](img/3b0a354c7b79ca72ad906e36596b24ff_588_0.png)

图 19-15：具有新行和列宽度和高度的多面板显示

要了解有关 Gridspec 的更多信息并查看一些示例用例，请访问 https://matplotlib.org/stable/api/_as_gen/matplotlib.pyplot.GridSpec.html#matplotlib.pyplot.GridSpec。有关 pyplot 方法的教程，请参见 https://matplotlib.org/stable/tutorials/introductory/pyplot.html。

## 使用面向对象样式

面向对象的绘图样式通常比之前描述的 pyplot 方法需要更多代码，但它可以让您充分利用 Matplotlib。通过显式创建 Figure 和 Axes 对象，您将能够更轻松地控制图表，更好地理解与其他库的交互，创建带有多个 x 轴和 y 轴的图表，等等。

> **注意** 如果您熟悉面向对象编程，您会更欣赏面向对象样式。这种编程范式在第 13 章中介绍。

为了熟悉面向对象样式，让我们重新创建图 19-3 中的简单图表。如果您使用的是 Qt 控制台，请立即重新启动它。





无论采用哪种绘图方式，Matplotlib 的导入语句都保持不变：

```
In [22]: import matplotlib.pyplot as plt
```

```
In [23]: import numpy as np
```

现在，使用 NumPy 重新生成数据集：

```
In [24]: data = np.arange(5, 10)
```

要开始使用面向对象风格，请在控制台中输入以下内容并按 CTRL+ENTER：

```
In [25]: fig, ax = plt.subplots()
```

一旦在程序中看到这行代码，就知道你正在使用面向对象风格。plt.subplots() 方法创建一个 Figure 实例和一组子图（Axes 对象的 NumPy 数组）。如果未指定子图数量，默认返回一个子图。因为返回了两个对象，你需要将结果解包到两个变量中，惯例上称为 fig 和 ax。请记住，使用 pyplot 方式时，这两个实体是在幕后创建的。

要显示图表，添加以下行，然后按 ENTER：

```
...: ax.plot(data);
```

这将生成图 19-16 中的图表，与图 19-3 中的图表相同。

![](img/3b0a354c7b79ca72ad906e36596b24ff_589_0.png)

图 19-16：使用面向对象风格生成的简单折线图

因为你将图表分配给了 fig 变量，所以可以在控制台中只需输入 fig 即可重新生成它：

```
In [26]: fig
```

面向对象的绘图风格其实并不神秘。关键是将 pyplot 创建的 Figure 和 Axes 对象分配给变量。你将不再获得 pyplot 自动化功能的好处，但作为回报，你打开了通往大量对象属性和方法的大门，用于自定义图表。

## 使用面向对象风格创建和操作图表

为了更好地理解面向对象风格，让我们使用它来重新创建第 542 页"使用 pyplot 方法创建和操作图表"中的悬链线示例。为了演示该风格的一些增强功能，我们将强制 y 轴通过图表中心。

如果你使用的是 Qt 控制台，请立即重启内核。然后，导入 NumPy 和 Matplotlib 并重新生成悬链线数据：

```
In [27]: import numpy as np

In [28]: import matplotlib.pyplot as plt

In [29]: x = np.arange(-5, 5, 0.1)

In [30]: y = np.cosh(x)
```

要创建单个图表，请输入以下内容，然后按 CTRL-ENTER（在控制台中）：

```
In [31]: fig, ax = plt.subplots()
```

接下来，调用 Axes 对象的 set() 方法，并向其传递标题、轴标签和轴限制的关键字参数。这是一个便捷方法，可让你一次设置多个属性，而不是为每个属性调用特定方法。你可以使用一行（自动换行），也可以在每个逗号后按 ENTER 以生成更易读的垂直堆叠，如下所示：

```
...: ax.set(title='A Catenary',
...:     xlabel='Horizontal Distance',
...:     ylabel='Height',
...:     xlim=(-8, 8.1),
...:     ylim=(0, 60))
```

现在让我们将 y 轴移到图表中心，而不是沿边放置。在 Matplotlib 中，spines 是连接坐标轴刻度标记并标注绘图数据区域边界的线。这些线的默认位置是在图表周围，刻度和标签沿左边和底边边缘（参见图 19-16）。但 spines 也可以放置在任意位置。使用面向对象风格，我们可以使用 Spine 子类的 set_position() 方法来实现这一点。

以下代码首先将左侧（y）轴移动到 x 轴上的 0 值处。然后，将线宽设置为 2，以便坐标轴与我们稍后将使用的背景网格略有区分：

```
...: ax.spines.left.set_position('zero')
...: ax.spines.left.set_linewidth(2)
```

以下行通过将其颜色设置为 none 来关闭图表的右边界：

```
...: ax.spines.right.set_color('none')
```

接下来的三行分别对底部轴和顶部轴重复此总体过程：

```
...: ax.spines.bottom.set_position('zero')
...: ax.spines.bottom.set_linewidth(2)
...: ax.spines.top.set_color('none')
```

要完成图表，添加背景网格并调用 plot 方法，传入 x 和 y 数据，并将线宽设置为 3，颜色设置为黑色（'k'）：

```
...: ax.grid()
...: ax.plot(x, y, lw=3, color='k');
```

这将生成图 19-17 中的图表。

![](img/3b0a354c7b79ca72ad906e36596b24ff_591_0.png)

图 19-17：使用面向对象风格构建的悬链线折线图

如果你省略与 spines 相关的代码，可以使用与 pyplot 方式基本相同的代码量来复制图 19-4 中的图表。因此，面向对象风格的冗长程度很大程度上与你可以用它做更多事情这一事实有关，而且人们通常会利用这一点。

pyplot 方式中可用的方法在面向对象风格中都有对应方法。不幸的是，方法名称通常不同。例如，pyplot 中的 title() 变为 set_title()，xticks() 变为 set_xticks()。这是选择一种方法并坚持使用的一个好理由。

表 19-3 列出了用于创建面向对象图表的一些更常见方法。你可以在 https://matplotlib.org/stable/plot_types/index.html 和 Matplotlib 画廊中找到其他方法，例如用于制作箱线图、小提琴图等，该画廊之前在本章第 538 页中引用过。

### 表 19-3：创建图表的有用面向对象方法

| 方法 | 描述 | 示例 |
|---|---|---|
| bar | 制作柱状图 | ax.bar(x, height) |
| barh | 制作水平柱状图 | ax.barh(x, height) |
| contour | 绘制等高线图 | ax.contour(X, Y, Z) |
| contourf | 绘制填充等高线图 | ax.contourf(X, Y, Z, cmap='Greys') |
| hist | 制作二维直方图 | ax.hist(x, bins) |
| pie | 显示饼图 | ax.pie([8, 80, 9], labels=['A', 'B', 'C']) |
| plot | 将数据绘制为线条/标记 | ax.plot(x, y, 'r--') # Red crosses |
| polar | 制作极坐标图 | fig, ax = plt.subplots(subplot_kw={'projection': 'polar'}) ax.plot(theta, r, 'bo') # Blue dots |
| scatter | 制作散点图 | ax.scatter(x, y, marker='o') |
| stem | 绘制到 y 坐标的垂直线 | ax.stem(x, y) |

用于操作 Figure 和 Axes 对象的常用方法分别列于表 19-4 和表 19-5 中。在许多情况下，它们的工作方式类似于表 19-2 中的 pyplot 方法，尽管方法名称可能不同。

### 表 19-4：操作 Figure 对象的有用面向对象方法

| 方法 | 描述 | 示例 |
|---|---|---|
| add_subplot | 添加或检索一个 Axes | ax = fig.add_subplot(2, 2, 1) |
| close() | 关闭一个图形 | plt.close(fig2) |
| colorbar | 向 Axes 添加颜色条 | fig.colorbar(image, ax=ax) |
| constrained_layout | 自动调整子图适配 | fig, ax = plt.subplots(constrained_layout=True) |
| gca | 获取当前图形上的当前 Axes 实例 | fig.gca() |
| savefig | 保存为 .jpg、.png、.pdf 等 | fig.savefig('filename.jpg') |
| set_size_inches | 以英寸设置 Figure 大小 | fig.set_size_inches(6, 4) |
| set_dpi | 设置 Figure 每英寸点数 | fig.set_dpi(200) # Default is 100. |
| show | 从终端显示图表或在交互模式关闭时显示 | plt.show() |
| subplots | 创建带有 Axes 的 Figure | fig, ax = plt.subplots(2, 2) |
| suptitle | 向 Figure 添加超标题 | fig.suptitle('text') |
| tight_layout | 自动调整子图适配 | fig.tight_layout() |

### 表 19-5：操作 Axes 对象的有用面向对象方法

| 方法 | 描述 | 示例 |
|---|---|---|
| annotate | 向 Axes 添加文本和箭头 | ax.annotate('text', xy=(5, 2)) |
| axis | 获取或设置坐标轴属性 | ax.axis([xmin, xmax, ymin, ymax]) |
| axhline | 添加水平线 | ax.axhline(y_loc, lw=5) |
| axvline | 添加垂直线 | ax.axvline(x_loc, lw=3, c='red') |
| grid | 添加网格线 | ax.grid() |
| imshow | 将数据显示为图像 | pic = plt.imread('img.png') ax.imshow(pic, cmap='gray') |
| legend | 在 Axes 上放置图例 | ax.plot(data, label='Data') ax.legend() |
| loglog | 在每个轴上使用对数缩放 | ax.loglog() |
| minorticks_on | 在轴上显示次要刻度 | ax.yaxis.get_ticklocs(minor=True) ax.minorticks_on() |
| minorticks_off | 从轴中移除次要刻度 | plt.minorticks_off() |
| semilogx | 在 x 轴上使用对数缩放 | ax.semilogx() |
| semilogy | 在 y 轴上使用对数缩放 | ax.semilogy() |
| set | 一次设置多个属性 | ax.set(title, ylabel, xlim, alpha) |
| set_title() | 设置 Axes 标题 | ax.set_title('text', loc='center') |
| set_xticks() | 设置 x 轴刻度标记 | xticks = np.arange(0, 100, 10) ax.set_xticks(xticks) |
| set_yticks() | 设置 y 轴刻度标记 | yticks = np.arange(0, 100, 10) ax.set_yticks(yticks) |





| 方法 | 描述 | 示例 |
|---|---|---|
| set_xticklabels | 在调用 set_ticks() 后设置 x 轴标签 | labels = ['a', 'b', 'c', 'd'] ax.set_xticklabels(labels) |
| set_yticklabels | 在调用 set_ticks() 后设置 y 轴标签 | ax.set_yticklabels([1, 2, 3, 4]) |
| tick_params | 更改刻度、标签和网格 | ax.tick_params(labelcolor='red') |
| twinx | 共享 x 轴的新 y 轴 | ax.twinx() |
| twiny | 共享 y 轴的新 x 轴 | ax.twiny() |
| set_xlabel() | 设置 x 轴标签 | ax.set_xlabel("text", loc='left') |
| set_ylabel() | 设置 y 轴标签 | ax.set_ylabel("text", loc='top') |
| set_xlim() | 设置 x 轴范围 | ax.set_xlim(-5, 5) |
| set_ylim() | 设置 y 轴范围 | ax.set_ylim(0, 10) |
| set_xscale() | 设置 x 轴刻度 | ax.set_xscale("log") |
| set_yscale() | 设置 y 轴刻度 | ax.set_yscale("linear") |
| text | 向 Axes 添加文本 | ax.text(x, y, "text") |
| xaxis.grid() | 添加 x 轴网格线 | ax.xaxis.grid(True, which='major') |
| yaxis.grid() | 添加 y 轴网格线 | ax.yaxis.grid(True, which='minor') |

如前面 pyplot 部分所述，所有这些表格中的代码示例都代表简单情况。大多数方法接受许多参数，让你可以根据字体样式和大小、线宽和颜色、旋转角度、爆炸视图等属性微调图表。要了解更多信息，请访问 https://matplotlib.org/ 的 Matplotlib 文档。

## 使用子图

与 pyplot 方法类似，面向对象风格支持使用子图（参见第 345 页的“使用子图”）。虽然有多种方法将子图分配给 Figure 和 Axes 对象，但 plt.subplots() 方法很方便，并返回一个 NumPy 数组，让你可以使用标准索引或唯一名称（如 axs[0, 0] 或 ax1）来选择子图。另一个好处是，你可以在绘制任何数据之前预览子图的几何布局。

> 创建子图的面向对象方法拼写为 subplots，而 pyplot 方法使用 subplot。

不带参数调用 plt.subplots() 会生成一个空图（图 19-18）。从技术上讲，这会生成一个 1x1 的 AxesSubplot 对象。

```
In [32]: fig, ax = plt.subplots()
```

![](img/3b0a354c7b79ca72ad906e36596b24ff_595_0.png)

图 19-18：使用面向对象风格的 subplots() 方法生成的空图

生成多个子图类似于 plt.subplot() 方法，只是没有活动子图的索引参数。第一个参数指示行数，第二个参数指定列数。按照惯例，多个 Axes 被赋予复数名称 axes，而不是 ax，以避免与 Axes 的单个实例混淆。

向 plt.subplots() 方法传递两个参数可以控制子图的数量和几何布局。以下代码生成图 19-19 所示的 2x2 子图网格，并将两个 AxesSubplot 对象的列表存储在 axs 变量中：

```
In [33]: fig, axs = plt.subplots(2, 2)
   ...: axs
Out[33]:
array([[<AxesSubplot:>, <AxesSubplot:>],
       [<AxesSubplot:>, <AxesSubplot:>]], dtype=object)
```

![](img/3b0a354c7b79ca72ad906e36596b24ff_595_1.png)

图 19-19：2x2 排列的四个子图

要激活子图，可以使用其索引。在此示例中，我们在第一行的第二个子图上绘图，生成图 19-20：

```
In [34]: fig, axs = plt.subplots(2, 2)
...: axs[0, 1].plot([1, 2, 3]);
```

![](img/3b0a354c7b79ca72ad906e36596b24ff_596_0.png)

图 19-20：使用子图索引 [0, 1] 进行绘图

或者，你可以使用多个 Axes 的元组解包来单独命名和存储子图。每一行子图都需要放在自己的元组中。然后，你可以使用名称而不是不易读的索引来选择子图。以下代码复现图 19-20：

```
In [35]: fig, ((ax1, ax2), (ax3, ax4)) = plt.subplots(2, 2)
...: ax2.plot([1, 2, 3]);
```

最后，subplots() 方法接受其他关键字，包括 figure 关键字，让你可以在图表之间共享轴、调整图形大小和布局等等（图 19-21）：

```
In [36]: fig, axs = plt.subplots(ncols=2,
... nrows=2,
... sharex=True,
... sharey=True,
... figsize=(6, 4),
... tight_layout=True)
```

要了解这些关键字的更多信息，请参阅 https://matplotlib.org/stable/api/_as_gen/matplotlib.pyplot.subplots.html 上的方法文档。

![](img/3b0a354c7b79ca72ad906e36596b24ff_597_0.png)

图 19-21：共享 x 轴和 y 轴的 2x2 子图网格

## 使用 GridSpec 构建多面板显示

matplotlib.gridspec 模块（在第 549 页的“使用 GridSpec 构建多面板显示”中有描述）也适用于面向对象风格。让我们现在使用它来复现图 19-14 中的火星多面板显示。这将让你直接比较 pyplot 和面向对象方法。

### 重建火星多面板显示

要重新开始，请在打开的控制台中重启内核（Kernel ▸ Restart Current Kernel），或退出并重新打开控制台。如果你正在重启，请使用 CTRL-L 清除窗口。要在 Jupyter Notebook 中重启，请使用 Kernel ▸ Restart & Clear Output。

现在，导入 NumPy 和 Matplotlib，并使用 GridSpec 设置 3x3 网格。在控制台中，在 In [39] 行后按 CTRL-ENTER 以防止生成图表（在 Notebook 中，使用 ENTER）：

```
In [37]: import numpy as np
```

```
In [38]: import matplotlib.pyplot as plt
```

```
In [39]: fig = plt.figure()
...: gs = fig.add_gridspec(3, 3)
...
```

接下来，构建直方图子图。将其命名为 ax1，并使用图 19-10 中的网格索引对其进行定位：

```
...: ax1 = fig.add_subplot(gs[0, :2])
...: ax1.set_title(' Goethite Distribution Location 1')
...: ax1.hist(np.random.normal(0.22, 0.02, size=500), bins=5)
```

继续在控制台中使用 CTRL-ENTER，按如下方式构建等高线图：

```
...: ax2 = fig.add_subplot(gs[1, :2])
...: ax2.set_title('Goethite Concentration Location 1')
...: ax2.annotate('o-Sample A', xy=(1.3, 2.6))
...: x, y = np.ogrid[0:3, 0:0.1], np.arange(0, np.arange(0, 3, 0.1)
...: X, Y = np.meshgrid(x, y)
...: Z = np.absolute(np.cos(X * 2 + y) * 2 + np.sin(Y + 3))
...: contour_map = ax2.contourf(X, Y, Z, cmap='Greys')
...: fig.colorbar(contour_map)
...
```

接下来，我们将构建位于显示区域右上角的散点图：

```
...: ax3 = fig.add_subplot(gs[:2, 2])
...: ax3.set_title('Loci Goe-Hem Ratio')
...: ax3.set_xlabel('Hematite mg')
...: ax3.set_ylabel('Goethite mg')
...: ax3.scatter(np.random.normal(3, 1, 30),
...: np.random.uniform(1, 30, 30))
...
```

添加饼图扇区标签和扇区之间间隙的代码。这可以减少代码重复，因为这些变量对所有图表都相同：

```
...: labels = ['Goethite', 'Hematite', 'Jarosite']
...: explode = [0.1, 0.1, 0.2]
...
```

完成图表后，调用 Figure 对象的 tight_layout() 方法，以防止图表互相拥挤。在控制台中按 ENTER 或 SHIFT-ENTER，在 Jupyter Notebook 中按 CTRL-ENTER 以生成显示：

```
...: ax4 = fig.add_subplot(gs[2, 0])
...: ax4.set_title('Sample A')
...: sizes = [35, 55, 10]
...: ax4.pie(sizes, labels=labels, explode=explode)
...
...: ax5 = fig.add_subplot(gs[2, 1])
...: ax5.set_title('Sample B')
...: sizes = [35, 45, 20]
...: ax5.pie(sizes, labels=labels, explode=explode)
...
...: ax6 = fig.add_subplot(gs[2, 2])
...: ax6.set_title('Sample C')
...: sizes = [35, 35, 30]
...: ax6.pie(sizes, labels=labels, explode=explode)
...
...: fig.tight_layout();
```

请注意，与 pyplot 方法的主要区别在于某些方法名称，例如将 `title()` 改为 `set_title()`，以及使用子图名称。生成的显示应与图 19-14 相同，只是随机生成的数据会有一些差异。

要更改子图的宽度和高度，请参阅第 554 页的“更改子图的宽度和高度”部分。此任务对两种绘图方法都适用。

`matplotlib.gridspec` 模块让你对多面板显示中子图的位置有很大的控制权。然而，与 Python 一样，做同一件事有多种方法，我们将在下一部分介绍其中一种替代方案。

## GridSpec 的高级替代方案

Matplotlib 库包含一些使用 GridSpec 的高级替代方案。例如，使用 `subplot_mosaic()` 方法，你可以使用 `upper left` 和 `right` 等逻辑名称来布局网格。然后，你可以使用这些名称来索引轴对象，如下所示：

```
In [40]: fig, axs = plt.subplot_mosaic([['left', 'upper right'],
 ...: ['left', 'lower right']],
 ...: figsize=(4.5, 3.5),
 ...: tight_layout=True)
 ...: axs['upper right'].set_title('upper right')
```

这将生成图 19-22 中的显示。子图按在第 In [40] 行中分配的顺序进行布局。

![](img/3b0a354c7b79ca72ad906e36596b24ff_599_0.png)

图 19-22：使用 plt.subplot_mosaic() 方法创建的子图





要了解有关 subplot_mosaic() 和其他多面板选项的更多信息，请参阅 https://matplotlib.org/stable/tutorials/introductory/usage.html#pxh-gln-tutorials-introduction-usage-py 上的“使用多个图形和坐标轴”部分以及 https://matplotlib.org/stable/tutorials/intermediate/arranging_axes.html 上的“在图形中排列多个坐标轴”部分。

## 嵌入图表

嵌入图表（即图中之图）对于在包含图表的部分显示更多细节、对相同数据进行不同处理、显示数据的地理位置等非常有用。嵌入图表类似于子图，但它是使用不同的技术构建的。

要创建嵌入图表，首先创建一个 Figure 对象，然后使用 add_axes() 方法向其添加 Axes。在控制台或 Notebook 中输入以下代码；如果您在当前会话中已经执行过导入语句，请忽略它们：

```
In [41]: import numpy as np

In [42]: import matplotlib.pyplot as plt

In [43]: %matplotlib inline

In [44]: x = np.arange(0, 25)

In [45]: y = x**3
```

现在，设置 Figure 和 Axes 对象。在此示例中，ax2 表示嵌入图表：

```
In [46]: fig = plt.figure()
    ...:     ax1 = fig.add_axes([0, 0, 1.0, 1.0])
    ...:     ax2 = fig.add_axes([0.1, 0.6, 0.4, 0.3])
    ...:
```

传递给 add_axes() 方法的晦涩列表表示 Axes rect 参数。这定义了矩形 Axes 对象的尺寸。这些值范围从 0 到 1，分别表示矩形的左、底、宽和高。

现在创建主图和嵌入图表：

```
...:     # Main plot
...:     ax1.plot(x, y, 'k-*')
...:     ax1.set_xlabel('x')
...:     ax1.set_ylabel('y')
...:
...:     # Inset plot
...:     ax2.plot(x, np.sin(y), 'r-*')
...:     ax2.set_xlabel('x')
...:     ax2.set_ylabel('y')
...:     ax2.set_title('Sine of Y')
```

您应该得到类似于图 19-23 中所示的图表。

![](img/3b0a354c7b79ca72ad906e36596b24ff_601_0.png)

图 19-23：带有嵌入图表的图表

## 3D 绘图

虽然 Matplotlib 主要用于 2D 绘图，但它包含一个 Axes3D 类，支持 3D 散点图、直方图、曲面、等高线图等。以下是一个示例：

```
In [47]: import numpy as np
    ...: import matplotlib.pyplot as plt
    ...:
    ...: z = np.linspace(0, 200, 1)
    ...: x = z * np.cos(25 * z)
    ...: y = z * np.sin(25 * z)
    ...:
    ...: ax = plt.figure().add_subplot(projection='3d')
    ...: ax.plot(x, y, z, 'black');
```

关键是在创建 Axes 对象时传递 projection='3d' 关键字。如果您觉得更易读，也可以使用这种替代的两行语法：

```
...: fig = plt.figure()
...: ax = plt.axes(projection = '3d')
```

两者都会生成图 19-24 中所示的图表。

![](img/3b0a354c7b79ca72ad906e36596b24ff_602_0.png)

图 19-24：3D 图表

要了解有关 3D 绘图的更多信息，请访问 https://matplotlib.org/stable/tutorials/toolkits/mplot3d.html。

## 动画图表

科学家通常研究海洋洋流和驯鹿迁徙等动态现象。无论是基于实际观测还是模拟行为，能够在图表中可视化运动（这一过程称为动画）的能力，都能带来洞察力并更好地理解这些现象。动画还能增强演示效果，帮助听众更好地理解您想要传达的要点。

如您所料，Matplotlib 提供了多种动画图表的方法。对于简单的动画，您可以通过在循环中迭代来手动更新和绘制变量。为了方便起见以及处理更复杂的动画，您可以使用 matplotlib.animation 模块（https://matplotlib.org/stable/api/animation_api.html）。

动画模块包含 FuncAnimation 类，它通过反复调用函数来动画化可视化。ArtistAnimation 类使用固定的 Artist 对象集（例如预先计算的图像列表）来创建动画。通常，FuncAnimation 更易于使用且效率更高。我们不会在此介绍 ArtistAnimation。

### 使用 for 循环动画图表

动画图表最简单的方法或许就是使用 for 循环。让我们尝试使用第 545 页“使用子图”中的正弦波示例。在控制台中，输入以下代码，第一行后使用 CTRL-ENTER，最后一行后使用 ENTER：

```
In [48]: import numpy as np
    ...: import matplotlib.pyplot as plt
    ...: import time
    ...: %matplotlib qt
    ...:
    ...: t = np.arange(-12.5, 12.5, 0.1)
    ...: amplitude = np.sin(t)
    ...:
    ...: fig, ax = plt.subplots()
    ...: line, = ax.plot(t, amplitude)
    ...: for i in range(30):
    ...:     updated_amp = np.sin(t + i)
    ...:     line.set_ydata(updated_amp)
    ...:     fig.canvas.draw()
    ...:     fig.canvas.flush_events()
    ...:     time.sleep(0.1)
```

像往常一样，首先导入 NumPy 和 Matplotlib，但这次，添加标准库的 time 模块。time.sleep() 方法将允许我们稍后控制动画速度。

我们将在外部 Qt 窗口中显示动画，因此请调用 %matplotlib qt 魔法命令。如果您在 Jupyter Notebook 中工作，可以使用 %matplotlib notebook 命令在笔记本中显示动画。

接下来，重现之前的时间（t）和振幅数据，然后分配 fig 和 ax 变量。要使用 for 循环动画图表，您需要在每次循环迭代之前更新显示的数据。因为我们正在绘制一条线，所以将 Line 变量分配给图表。请注意 line 后面的逗号，这表明这是一个元组解包过程。

启动一个运行 30 次的 for 循环。每次循环时，通过使用方程 np.sin(t + i) 将循环编号（i）添加到 y 数据来将时间序列偏移一秒。将结果分配给 updated_amp 变量。要在绘图前更新线条对象，请调用其 set_ydata() 方法并传递 updated_amp 变量。

要更新已更改但未自动重绘的 Figure 对象，请调用 canvas.draw()。随后调用 canvas_flush_events() 方法，它会清除图表，以便下一次迭代可以从空白屏幕开始。

最后，调用 time.sleep() 方法并传递 0.1。这是暂停程序执行的秒数。随意尝试这个数字以查看对动画的影响；数字越大，动画进行得越慢。

要运行动画，在控制台中按 ENTER；在 Jupyter Notebook 中，按 CTRL-ENTER。要返回内联绘图，请记住使用 %matplotlib inline 魔法命令。

您也可以使用 pyplot 方法完成这种实时动画。以下是一个示例，我们通过添加使用二次方程计算的新点来不断更新散点图。在 Qt 控制台或 Spyder 文本编辑器中运行它：

```
In [49]: import numpy as np
...: import matplotlib.pyplot as plt
...: %matplotlib qt
...:
...: x = 0
...: for i in range(30):
...:     x = x + 1
...:     y = x**2
...:     plt.scatter(x, y)
...:     plt.title("Quadratic Function")
...:     plt.xlabel("x")
...:     plt.ylabel("x-squared")
...:     plt.pause(0.1)
```

请注意使用 plt.pause() 代替 time.sleep()。plt.pause() 方法以秒为参数运行 GUI 事件循环，持续此时间间隔。在暂停之前，活动图形会被更新和显示，GUI 事件循环（如果有）将在暂停期间运行。

动画运行时，x 轴和 y 轴会自动调整以适应不断扩展的图表范围。动画结束时，您应该会看到类似于图 19-25 中所示的图表。

![](img/3b0a354c7b79ca72ad906e36596b24ff_604_0.png)

图 19-25：完成的 pyplot 动画

对于复杂的动画，Matplotlib 文档建议使用 matplotlib.animation 模块而不是 for 循环。我们将在下一节介绍此技术。

### 使用 FuncAnimation 类动画图表

FuncAnimation 类通过反复调用函数来创建动画。它比上一节中使用的 for 循环过程提供了更正式且更灵活的方法。

让我们使用面向对象风格在同一个图表中动画化两条线。在控制台或 Jupyter Notebook 中输入以下内容（如果您使用的是 Notebook，请将 %matplotlib qt 魔法替换为 %matplotlib notebook）：

```
In [50]: import numpy as np
...: import matplotlib.pyplot as plt
...: from matplotlib.animation import FuncAnimation
...: %matplotlib qt
...:
```



...: x = np.arange(-6, 6, 0.02)
...: y = np.sin(2 * x) / x
...: scaler = np.arange(1, 10, 0.1)
fig, ax = plt.subplots()
line1 = ax.plot(x, y, color='k', lw=2)[0]
line2 = ax.plot(x, y, color='r', ls='--')[0]
def animate(frame):
    line1.set_ydata(y / frame)
    line2.set_ydata(y / frame * -0.2)
animated = FuncAnimation(fig, animate, frames=scaler, interval=20)

将 FuncAnimation 从 matplotlib.animation 模块添加到导入中。接下来，使用 NumPy 生成一些用于绘图的数据。scaler 数组将允许你更改 x 和 y 数据，在动画运行时提供新的内容进行打印。

设置 fig 和 ax 对象，然后为每条线条制作图表，将第一条线条的颜色设置为黑色，第二条线条的颜色设置为红色。还要将第一条线条的线宽设置为 2，第二条线条的线条样式设置为虚线。

对于两条线条，在绘图代码末尾添加零索引 [0]。plot 命令返回一系列线条对象，我们只想要序列中的第一个项目。这代表了元组解包方法（line, = ax.plot(t, amplitude)）的替代方案，该方法用于在前一节中为正弦波制作动画。

现在是时候定义一个函数，用于更新数据以创建动画的每一帧。我们将此函数命名为 animate，并带有一个名为 frame 的参数。该参数将接收 scaler 数组，它将由 FuncAnimation() 类中的 frames 参数传递。

在每条线条上使用 set_ydata() 方法，并将其传递给除以 scaler 数组的 y 数据。对于第二条线条，将 scaler 乘以一个负标量，以便 line2 与 line1 看起来不同。

要完成代码，请调用 FuncAnimation() 并传入它将在其上绘图的 Figure 对象（fig）、用户定义的函数（animate）以及 frames 和 interval 参数。frames 参数表示传递给用户定义函数的数据源，用于动画的每一帧。它可以是可迭代对象、整数、生成器函数或 None。interval 参数设置帧之间的延迟时间（以毫秒为单位）。增大此数字会减慢动画速度。

NOTE 你可以直接将标量 NumPy 数组分配给 frames 参数，如下所示：FuncAnimation(fig, animate, frames=np.arange(1, 10, 0.1), interval=20)。虽然这消除了对标量变量的需求，但代码的可读性或许较低。

在控制台中按 ENTER 键，或在 Jupyter Notebook 中按 CTRL-ENTER 运行代码。你应该会看到两个动画线条图，如图 19-26 所示。要停止动画，请单击绘图窗口右上角的 **关闭** 按钮。否则，在调用 `FuncAnimation()` 时，设置 `repeat=False` 以在单次运行后停止动画。

![](img/3b0a354c7b79ca72ad906e36596b24ff_606_0.png)

图 19-26：来自功能动画的屏幕截图

`FuncAnimation()` 中值得一提的可选参数是 fargs。fargs 是 *功能参数* 的缩写，当你的用户定义函数接受多个参数时使用它。第一个参数始终保留给 `FuncAnimation()` 中的 frames 参数，但你可以将后续参数（紧随 frames 之后的参数）作为有序参数元组传递，如下所示：

```
...: ani = FuncAnimation(fig, func, frames=param1, fargs=(param2, param3))
```

最后，要将动画保存为 .gif，请使用 `save()` 方法，并带上可选的每秒帧数 (fps) 和每英寸点数 (dpi) 参数，如下所示：

```
...: animated.save('animation.gif', fps=20, dpi=150)
```

其他受支持的文件格式包括 .avi、.mp4、.mov，其他保存选项包括 to_html5(video) 和 to_jshtml() 方法。要了解有关 FuncAnimation 的方法和参数的更多信息，请访问 https://matplotlib.org/stable/api/_as_gen/matplotlib.animation.FuncAnimation.html。

## 图表样式设置

到目前为止，你在制作图表时通过传递新值来更改默认设置，例如线宽或标记颜色。但是，如果你想要为多个图表 *同时* 设置这些值，使所有线条都着色为黑色，该怎么办？或者，如果你想要 *循环使用* 一组定义好的颜色顺序，该怎么办？

实现此目的的一种方法是在运行时设置参数，使用 rcParams 类的实例。这个类的名称代表 *运行时配置参数*，你可以从笔记本、脚本或控制台中使用 pyplot 方法或面向对象风格运行它。它将设置存储在 `matplotlibrc` rcParams 变量中，该变量是一个类字典对象。

可配置参数列表非常长，你可以通过多种方式查看。要查看有效参数列表，请访问 https://matplotlib.org/stable/api/matplotlib_configuration_api.html#runtime-rcparams。要查看参数的更多详细信息，请运行 `import matplotlib as mpl`，然后运行 `print(mpl.matplotlib_fname())`。这将揭示你计算机上 `matplotlibrc` 文件的路径，然后你可以打开并查看它。

### 更改运行时配置参数

让我们来看一个 pyplot 示例，在其中我们将标准化图形大小，对所有绘制的线条使用黑色，并循环使用两种不同的线条样式。这意味着第一条绘制的线条将始终具有一致的样式，而第二条绘制的线条将具有另一种一致的样式。在控制台中，输入以下内容：

```
In [51]: import numpy as np
     ...: import matplotlib.pyplot as plt
     ...: import matplotlib as mpl
     ...: from cycler import cycler
     ...: %matplotlib inline
     ...:
```

请注意，此处我们将 Matplotlib 导入为 mpl。以这种方式导入 Matplotlib 可让我们访问比 pyplot 模块本身更多的功能。我们还导入 cycler。Cycler 类将允许我们在制作多组数据图表时指定要循环使用的颜色和其他样式属性。你可以在 https://matplotlib.org/stable/tutorials/intermediate/color_cycle.html 上阅读相关内容。

要访问 rcParams 中的属性，请将其视为字典键。你可以通过输入 `mpl.rcParams.keys()` 或访问上一节列出的来源来找到有效参数名。在接下来的三行中，我们设置图形大小、线条颜色和线条样式：

```
...: mpl.rcParams['figure.figsize'] = (5, 4)
...: mpl.rcParams['lines.color'] = 'black'
...: mpl.rcParams['axes.prop_cycle'] = cycler('linestyle', ['-', '--', ':'])
...:
```

> NOTE 你也可以通过 pyplot 设置参数，语法如 `plt.rcParams['lines.color'] = 'black'`。

要循环使用线条样式，请使用 axes.prop_cycle 键，然后将参数 ('linestyle') 和样式列表（实线和点线）传递给 cycler 工厂函数。这些默认值现已为当前会话中你将制作的所有图表重置。最后，生成一些数据并绘制它：

```
...: x = np.arange(0, 15, 0.1)
...: y = np.sin(x)
...:
...: plt.plot(x, y)
...: plt.plot(x, y - 2);
```

通常，这段代码会生成一个包含两条实线的图表，一条蓝色，一条橙色。然而，现在你得到的是两条黑色线条，通过不同的线条样式区分（图 19-27）。

![](img/3b0a354c7b79ca72ad906e36596b24ff_608_0.png)

图 19-27：使用全局图形大小、线条颜色和线条样式参数构建的图表

请注意，如果在之前的图表中绘制三条线，第三条线将循环回到使用实线样式，因此你会得到一条点线和两条实线。如果你想要三种不同的样式，则需要将额外样式添加到 cycler 中。

为方便起见，Matplotlib 自带函数，可使用关键字参数同时修改单个组中的多个设置。以下是一个示例，使用之前的绘图数据，我们首先重置 Matplotlib 的“出厂默认设置”：

```
In [52]: mpl.rcParams.update(mpl.rcParamsDefault)
...
```

现在，让我们使用 rc() 便捷函数将默认线宽更改为 5，线条样式更改为点划线：

```
In [53]: mpl.rc('lines', lw=5, ls='-.')
...: plt.plot(x, y);
```





这将生成图 19-28 中的图表。

![](img/3b0a354c7b79ca72ad906e36596b24ff_609_0.png)

图 19-28：使用便捷函数设置的新绘图参数

如果你只想为特定代码块使用某种样式，style 包提供了一个上下文管理器，用于将你的更改限制在特定作用域内。有关详细信息，请参阅“临时样式” at https://matplotlib.org/stable/tutorials/introductory/customizing.html。

## 创建和使用样式文件

你可以将对 Matplotlib 默认样式的更改保存到文件中。这样，你可以为报告或演示文稿标准化图表，并在项目团队内共享自定义设置。此外，通过预设某些绘图参数并将其封装在外部文件中，还可以减少代码冗余和复杂性。

让我们创建一个简单的样式文件，为图表设置一些标准，例如图表大小和分辨率、背景网格的使用，以及标题、坐标轴标签和刻度标签所使用的字体和大小。在 Spyder 文本编辑器或任何文本编辑器中，输入以下内容：

```
# scientific_style.mplstyle
figure.figsize: 4, 3 # width & height in inches
figure.dpi: 200 # dots per inch
axes.grid: True
font.family: Times New Roman
axes.titlesize: 24
axes.labelsize: 20
tick.labelsize: 16
ytick.labelsize: 16
```

> 注意 有关创建样式文件的指导，请使用计算机上之前提到的 matplotlibrc 文件。你也可以在 https://matplotlib.org/stable/tutorials/introductory/customizing.html 处找到其副本。

为了让 Matplotlib 能够轻松找到此文件，你需要将其保存在特定位置。首先，在控制台中输入以下内容，以查找 `matplotlibrc` 文件的位置：

```
In [54]: import matplotlib as mpl
```

```
In [55]: mpl.matplotlib_fname()
Out[55]: 'C:\\Users\\nnanna\\anaconda3\\lib\\site-packages\\matplotlib\\mpl-data\\matplotlibrc'
```

这将显示 `mpl-data` 文件夹的路径，该文件夹包含 `matplotlibrc` 文件和一个名为 `stylelib` 的文件夹（以及其他内容）。将你的样式文件保存为 `scientific_style.mplstyle` 到 `stylelib` 文件夹中（将 `.txt` 扩展名替换掉）。

> 注意 如果 Matplotlib 后来难以找到此文件，你可能需要重启内核。在控制台中，单击 **内核** > **重启当前内核**。在 Jupyter Notebook 中，单击 **内核** > **重启**。

现在，让我们使用此文件创建一个标准化图表。导入 pyplot 后，使用其 `style.use()` 方法加载样式文件（不带文件扩展名）：

```
In [56]: import matplotlib.pyplot as plt
```

```
In [57]: plt.style.use('scientific_style')
```

接下来，使用面向对象风格生成一个空图表。你应该会看到类似图 19-29 的图表。

```
In [58]: fig, ax = plt.subplots()
...: ax.set_title('Standardized Title')
...: ax.set_xlabel('Standardized X-labels')
...: ax.set_ylabel('Standardized Y-labels');
```

![](img/3b0a354c7b79ca72ad906e36596b24ff_610_0.png)

图 19-29：由样式文件生成的空标准化图表

保存样式文件时，你可能已经注意到 `stylelib` 文件夹中充满了预先存在的 `mplstyle` 文件。这些文件可创建多种不同的图表格式，你可以浏览它们，从中了解如何编写自己的样式文件。在下一节中，我们将使用其中一个文件来覆盖 Matplotlib 的某些默认值。

### 应用样式表

除了允许你自定义自己的图表外，Matplotlib 还提供了可以通过 `style.use()` 导入的预定义 _样式表_。样式表的外观与 _matplotlibrc_ 文件相同，但在其中，你只能设置与图表实际样式相关的 `rcParams`。这使得样式表在不同机器之间具有可移植性，因为无需担心未安装的依赖项。只有少数 `rcParams` 无法重置，你可以在 `https://matplotlib.org/stable/api/style_api.html#matplotlib.style.use/` 处查看这些参数的列表。

你可以在 `https://matplotlib.org/stable/gallery/style_sheets/style_sheets_reference.html` 处查看可用样式表的示例。这些示例以缩略图条的形式呈现，如图 19-30 所示。有些样式表模仿了 seaborn 和 ggplot 等流行的绘图库。

![](img/3b0a354c7b79ca72ad906e36596b24ff_611_0.png)

图 19-30：灰度样式表示例

> **注意**  
> 需要了解的一个重要样式表是 seaborn-colorblind 样式表。该样式表使用“色盲安全”颜色，这些颜色专为 5% 到 10% 患有色盲的人群设计。

让我们尝试使用 Matplotlib 自带的灰度样式表绘制散点图。首先，在控制台或 Jupyter Notebook 中导入 NumPy 和 Matplotlib，然后调用灰度文件：

```
In [59]: import numpy as np
    ...: import matplotlib.pyplot as plt
    ...: 
    ...: plt.style.use('grayscale')
    ...: 
```

现在，生成一些虚拟数据，用于创建两组不同的点云：

```
...: x = np.arange(0, 20, 0.1)
...: noise = np.random.uniform(0, 10, len(x))
...: y = x + (noise * x**2)
...: y2 = x + (noise * x**3)
...: 
```

最后，使用 pyplot 方法设置并执行绘图。两个坐标轴均使用对数坐标。

```
...: plt.title('Grayscale Style Scatterplot')
...: plt.xlabel('Log X')
...: plt.ylabel('Log Y')
...: plt.loglog()
...: plt.scatter(x, y2, alpha=0.4, label='X Cubed')
...: plt.scatter(x, y, markers='*', label='X Squared')
...: plt.legend(loc=(1.01, 0.7));
```

你应该会看到类似图 19-31 中的图表。由于使用了随机生成的数据，点的位置可能会有所不同。

![](img/3b0a354c7b79ca72ad906e36596b24ff_612_0.png)

图 19-31：使用灰度样式表制作的散点图

调用 plt.scatter() 时请注意 alpha 关键字的使用。alpha 属性控制不透明度，让你能够调节线条或标记的透明度。值为 1 表示完全不透明。将一个数据集设置为略微透明有助于解决重叠绘制问题，即一个数据集的标记绘制在其他数据集的标记之上，遮挡了被遮挡的标记。半透明标记在相互堆叠时也会变暗，从而让你可视化数据密度（例如图 19-31 中颜色更深的圆点）。

> 注意  
> 要控制标记的绘制顺序，请在调用 plt.scatter() 时使用 zorder 参数（例如 zorder=z）。zorder 值较高的 Artists 会覆盖 zorder 值较低的 Artists。

回到我们的样式表：如果你打开 grayscale.mplstyle 文件，会发现它与我们在第 576 页“创建和使用样式文件”中制作的 scientific_style.mplstyle 文件非常相似。因此，如果现有样式表不太适合你的需求，你始终可以复制该文件、对其进行编辑，并将其另存为新的样式表！

## 测试你的知识

- 6. 判断正误：操纵坐标轴边框的能力是 pyplot 方法的一个优势。
- 7. 将摘要标题“火星褐铁矿、赤铁矿和黄沥铁矿分布”添加到图 19-14 的显示中。使用你偏好的任意绘图方法。
- 8. 使用以下代码生成三个用于绘图的数据集：np.random.normal(0, 1, 50).cumsum()。生成一排三个子图，并使用 for 循环为每个子图填充不同的数据集。为每个子图指定一个唯一标题，并使用黑色十字绘制数据。
- 9. 使用 np.random.rand(4, 4) 生成一个包含随机数据的二维 NumPy 数组。然后，使用 heat = ax.imshow(data) 绘制热图。使用 for 循环和 30 的范围对热图进行动画处理。
- 10. 使用公式 velocity = 9.81 * time 计算下落物体的速度。让物体下落 15 秒，每秒钟在单个图表中显示其位置和速度，并为每个变量使用不同的 y 轴。

## 总结

本章的目标是介绍强大的 Matplotlib 绘图库，并（希望）解决其一些令人沮丧的方面。主要的混淆来源在于，制作图表有两个主要接口：为了保持一致性，你应该选择其中一个并坚持使用。

pyplot 方法使用隐式的“当前活动” Figure 和 Axes 对象，其中 Figure 是一个空白画布，Axes 包含线条、图例、标题等绘图元素。为了简化绘图，pyplot 在幕后创建这些对象。

pyplot 方法在交互式使用 Matplotlib 和编写小型脚本时效果良好，但在构建较大的应用程序时，更倾向于使用面向对象风格。将 Figure 和 Axes 对象显式分配给变量，有助于你跟踪多个图表，并确保生成它们的代码尽可能清晰。你还将对某些绘图元素拥有更多控制权。

与 pyplot 方法相比，如果你需要更简单、更自动化的绘图，可以使用 seaborn 包，它是封装在 Matplotlib 之上的包。此外，pandas 数据分析包也封装了 Matplotlib，以实现更简便（但不够复杂）的绘图。第 16 章概述了 seaborn 和 pandas 绘图，我们将在下一章中再次探讨它们。




要进一步学习并掌握高级 Matplotlib 功能，请查阅官方网站（https://matplotlib.org/）和 Real Python（https://realpython.com/python-matplotlib-guide/）上的教程和用户指南。您可以在 https://matplotlib.org/cheatsheets/ 上找到实用的速查表。

# 20
# pandas、seaborn 和 scikit-learn

![](img/3b0a354c7b79ca72ad906e36596b24ff_616_0.png)

评估数据并利用其生成预测模型是一种常见的科学实践。在本章中，我们将使用 Python 三个最流行的开源库来解决一个动物学分类问题。采用这种动手实践的基于项目的方法，将展示这些库之间的功能和协同效应，并演示使用 Python 进行科学研究所涉及的内容。

对于数据加载、分析和处理，我们将使用 pandas 包（https://pandas.pydata.org/）。pandas 构建于 NumPy 和 Matplotlib 之上，内部使用基于数组的计算，但语法更简单，使编码和绘图更快速、更轻松、更少出错。与原生 Python 不同，pandas 可以智能地读取表格文本文件数据，识别列、行、标题等。与构建其基础的 NumPy 不同，pandas 可以处理异构数据类型，例如文本和数字的混合。

我们还将使用 seaborn 库（https://seaborn.pydata.org/），它封装了 Matplotlib 以生成更具吸引力且更易于使用的可视化。它在高度可定制但冗长的 Matplotlib 语法和 pandas 的精简简单之间取得了良好的平衡。更棒的是，seaborn 与 pandas 紧密集成，实现无缝绘图和有效的数据探索。

最后，scikit-learn 库（https://scikit-learn.org/）是 Python 的主要通用机器学习工具包。它提供分类、回归、聚类、降维、预处理和模型选择的算法。

在接下来的章节中，您将把这些库应用于实际问题，并观察它们如何协同工作。但是，由于它们的规模和范围庞大，我们无法深入研究每一个。每个库都有整本书专门介绍，而 Wes McKinney 所著《利用 pandas 进行数据分析》（第 2 版）中承认并非详尽无遗的 pandas 概览也少说也有 270 页！

如果您想要完整的了解，我在本章末尾的“总结”部分列出了一些额外资源。您也可以在先前引用的官方网站上找到有用的教程和示例。

### 介绍 pandas Series 和 DataFrame

pandas 库包含专为处理常见数据源（如 Excel 电子表格和 SQL 关系数据库）而设计的数据结构。它的两个主要数据结构是 Series 和 DataFrame。其他库（如 seaborn）旨在与这些数据结构良好集成并提供额外功能，使 pandas 成为任何数据科学项目的绝佳基础。

### Series 数据结构

Series 是一个一维带标签的数组，可以容纳任何类型的数据，例如整数、浮点数、字符串等。由于 pandas 基于 NumPy，Series 对象基本上是两个关联数组。一个数组包含数据点值，可以是任何 NumPy 数据类型。另一个数组包含每个数据点的标签，称为索引（表 20-1）。

表 20-1: Series 对象

| 索引 | 值 |
|---|---|
| 0 | 42 |
| 1 | 549 |
| 2 | ' Steve ' |
| 3 | -66.6 |

与 Python 列表项的索引不同，Series 中的索引不需要是整数。在表 20-2 中，索引是元素的名称，值是它们的原子序数。

表 20-2: 带有有意义索引的 Series 对象

| 索引 | 值 |
|---|---|
| 硅 (Silicon) | 14 |
| 钠 (Sodium) | 11 |
| 氩 (Argon) | 18 |
| 钴 (Cobalt) | 27 |

Series 在很大程度上像 Python 字典，因为索引代表键。因此，它在许多情况下可以作为字典的替代品。另一个有用的特性是，在执行不同 Series 之间的算术运算时，它们会按索引标签对齐，即使标签的顺序不同。

与列表或 NumPy 数组一样，您可以通过指定索引来切片 Series 或选择单个元素。您可以多种方式操作 Series，例如对其进行过滤、执行数学运算以及将其与其他 Series 合并。要查看 Series 对象可用的许多属性和方法，请访问 https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.Series.html。

### DataFrame 数据结构

DataFrame 是一个由两个维度组成的更复杂结构。它是使用表格结构（如电子表格）组织的对象集合，包含列、行和数据（表 20-3）。您可以将其视为带有两个索引数组的有序列集合。每一列代表一个 pandas Series。

表 20-3: DataFrame 对象

| 索引 | 国家 | 州 | 县 | 人口 |
|---|---|---|---|---|
| 0 | 美国 | 阿拉巴马 | 奥托加 | 54,571 |
| 1 | 美国 | 阿拉巴马 | 博尔德温 | 182,265 |
| 2 | 美国 | 阿拉巴马 | 巴伯 | 27,457 |
| 3 | 美国 | 阿拉巴马 | 比布 | 22,915 |

第一个索引（用于行）的工作方式很像 Series 中的索引数组。第二个索引跟踪 Series 标签，每个标签代表一个列标题。DataFrame 也类似于字典；列名构成键，每列中的数据 Series 构成值。与 Series 一样，DataFrame 也带有许多属性和方法。有关更多信息，请参见 https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.DataFrame.html。

通过将索引对象和标签集成到其结构中，您可以轻松操作 DataFrame。在解决分类问题的过程中，我们将探讨其中的一些功能。您也可以通过访问 https://pandas.pydata.org/docs/user_guide/10min.html 上的“10 分钟上手 pandas”教程来快速掌握基础知识。

### 帕尔默企鹅项目

帕尔默企鹅数据集包含来自帕尔默群岛三个岛屿的 342 份南极企鹅观察记录（图 20-1）。该数据集通过 Palmer Station Antarctica LTER（https://pallter.marine.rutgers.edu/）提供。

![](img/3b0a354c7b79ca72ad906e36596b24ff_619_0.png)

图 20-1: 南极洲帕尔默群岛 Dream、Torgersen 和 Biscoe 岛的位置

研究中采样了三种不同的企鹅物种。按体型从大到小排序，它们分别是巴布亚企鹅（Gentoo）、帽带企鹅（Chinstrap）和阿黛丽企鹅（Adélie）（图 20-2）。

![](img/3b0a354c7b79ca72ad906e36596b24ff_619_1.png)

图 20-2: 帕尔默企鹅数据集中的三种企鹅物种，由 Charles Joseph Hullmandel 绘制（Wikimedia Commons 提供）

本项目的目标是根据形态特征（如鳍肢长度和体重）的组合生成一个模型来预测企鹅物种。在机器学习中，这被视为一个分类问题。我们将使用 pandas 加载、探索、验证和清理数据，使用 seaborn 绘制数据，并使用 scikit-learn 生成预测模型。

### 项目大纲

像这样的数据科学项目遵循一系列逻辑步骤，如下所示：

- 1. 界定问题（最关键的一步）。
- 2. 收集原始数据并设置项目。
- 3. 处理数据（通过清理、合并、填充、缩减等）。
- 4. 探索数据。
- 5. 进行深入分析并开发模型和算法。
- 6. 应用模型并展示项目结果。

Jupyter Notebook 非常适合此过程，因为它可以按顺序处理所有步骤，并且基本上是自文档化的。它还可以转换为演示文稿的幻灯片（如第 5 章所述）。

### 设置项目

对于本项目，我们将在专用项目文件夹中使用 Jupyter Notebook。我们将使用直截了当的方法安装 Notebook 和科学及绘图库，换句话说，直接在项目文件夹内的 conda 环境中安装（参见第 5 章）。通常，当您希望使用特定且持久的库或应用程序版本时，会使用这种方法。我们在这里使用它进行练习，因为我们之前一直专注于模块化方法，其中 Notebook 安装在基础环境中。

首先，在用户目录下创建一个名为 penguins 的文件夹。虽然您可以通过 Anaconda Navigator 完成此操作，但命令行更简洁，因此我们将继续使用命令行。

要为项目创建目录，请打开 Anaconda Prompt（Windows）或终端（macOS 或 Linux），然后输入以下内容（使用您自己的目录路径）：

```
mkdir C:\Users\hanna\penguins
mkdir C:\Users\hanna\penguins\notebooks
```




这会创建一个包含 notebooks 子目录的 penguins 目录。接下来，在项目目录下创建一个名为 penguins_env 的 conda 环境，激活它，并安装我们将使用的库（根据需要替换为您自己的路径）：

```
conda create --prefix C:\Users\hanna\penguins\penguins_env
conda activate C:\Users\hanna\penguins\penguins_env
conda install python notebook pandas seaborn
conda install -c conda-forge scikit-learn
```

您现在为项目拥有一个包含 notebook、pandas、python、scikit-learn 和 seaborn 包的 conda 环境。请记住第 2 章中提到的，此环境是隔离的，无法“看到”系统上的其他包，例如 base 环境中的包。

此时，您的 penguins_env 应该已激活，项目目录结构应如图 20-3 所示。我们将直接从 seaborn 加载数据集，因此不需要 data 文件夹。

![](img/3b0a354c7b79ca72ad906e36596b24ff_621_0.png)

图 20-3: penguins 项目的目录结构

要为项目创建笔记本，首先使用 Anaconda Prompt 或终端导航到 notebooks 文件夹：

```
cd C:\Users\hanna\penguins\notebooks
```

要启动 Notebook，请输入以下内容：

```
jupyter notebook
```

您现在应该在浏览器中看到 Jupyter 仪表板。单击 New 按钮并选择 Python[conda env:penguins_env] 来创建新笔记本。新笔记本应该会出现在您的浏览器中。单击 Untitled，将其命名为 penguins_project，然后单击 Save 按钮。准备就绪！

> **注意**
> 如果您将来想使用 Anaconda Navigator 打开笔记本，请启动 Navigator，使用 Environments 选项卡激活 penguins_env，然后单击 Jupyter Notebook 磁贴上的 Launch 按钮。这将打开仪表板，您可以在其中导航到笔记本文件夹并启动 penguins_project.ipynb。如果您想在 JupyterLab 中使用 Notebook，请参阅第 6 章中关于安装 JupyterLab 和启动 Notebook 的说明。

## 导入包并设置显示

在第一个笔记本单元格中，导入 Matplotlib、seaborn 和 pandas。输入以下代码并使用 SHIFT-ENTER 执行，这会自动将您移动到一个新的空白单元格：

```
import matplotlib.pyplot as plt
import seaborn as sns
import pandas as pd

#### Enable multiple outputs per cell:
%config InteractiveShell.ast_node_interactivity = 'all'

#### Set plotting styles
sns.set_style('whitegrid')
sns.set_palette(['black', 'red', 'grey'])
```

> **注意** 通常，我们会在此处执行所有导入，但为了叙述方便，我们将稍后导入 scikit-learn 组件，以便在应用之前讨论它们。

默认情况下，Notebook 每个单元格仅显示一个输出。%config 魔法命令会覆盖此设置，允许我们在单个输出单元格中查看多个输出，例如数据表加上柱状图。

seaborn 的默认配色方案无疑很美（参见 http://seaborn.pydata.org/tutorial/function_overview.html），但在黑白书籍中会失去一些魅力。作为一种折中方案，我们将使用 whitegrid 样式表，并将调色板重置为黑色、红色和灰色，分别对应数据集中的三种企鹅物种。

## 加载数据集

Seaborn 自带一些练习数据集，安装时会自动下载。这些都是存储在 https://github.com/mwaskom/seaborn-data/ 仓库中的逗号分隔值（.csv）文件。如果您需要获取数据集名称，可以在笔记本或控制台中运行 sns.get_dataset_names() 来检索（当然，先导入 seaborn）。

作为一种数据分析工具，pandas 可以读写存储在多种媒体（如文件和数据库）中的数据（表 20-4）。示例语法为 df = pd.read_excel('filename.xlsx') 和 df.to_excel('filename.xlsx')，其中 df 代表 DataFrame。有关更多选项，请访问 https://pandas.pydata.org/docs/reference/io.html。

除了表 20-4 中的方法之外，read_table() 方法还可以读取表格数据，例如值由空格或制表符分隔的文本（.txt）文件。Python 通常可以检测正在使用的分隔符，但您也可以将其作为参数传递，例如，sep='\t' 用于制表符。

| 输入（读取器） | 输出（写入器） |
|---|---|
| read_csv() | to_csv() |
| read_excel() | to_excel() |
| read_hdf() | to_hdf() |
| read_sql() | to_sql() |
| read_json() | to_json() |
| read_html() | to_html() |
| read_stata() | to_stata() |
| read_clipboard() | to_clipboard() |
| read_pickle() | to_pickle() |

除了加载外部数据源之外，您还可以从多种不同类型的输入创建 DataFrame。这些包括 2D ndarrays、列表的列表或元组、字典或系列的列表、现有的 DataFrame 等等。

尽管有所有这些选择，我们将使用 seaborn 的 load_dataset() 方法来加载 penguins 数据集。这种专用方法从 seaborn 仓库读取 CSV 格式的数据集并返回一个 pandas DataFrame 对象。在新单元格中输入以下内容并按 SHIFT-ENTER：

```
#### Load penguins dataset:
df = sns.load_dataset('penguins')
```

> 在本笔记本中，我使用简单的注释，例如 # Load penguins dataset，作为单元格标题。要创建正确的标题，您可以在每个代码单元格之前添加一个 Markdown 单元格，如第 5 章所述。

在前面的代码中，我们将 DataFrame 分配给名为 df 的变量。这很方便，因为名称反映了数据类型。但是，您当然可以使用其他名称，例如 penguins_df。

## 显示 DataFrame 并重命名列

加载数据后，您首先想做的就是查看它。对于 penguins 等较大的数据集，pandas 默认会显示 DataFrame 的部分顶部和部分底部。要查看示例，请输入以下内容，然后按 CTRL-ENTER 执行单元格而不离开它：

```
#### View dataframe head and tail:
df
```

要在可滚动的输出单元格中查看整个 DataFrame，请将此命令放在单元格顶部并重新运行它：pd.set_option('display.max_rows', None)。

调用 DataFrame 会显示所有列以及前五行和最后五行（图 20-4）。尽可能，列名应具有描述性且简短。然而，这并非总是可行，因此让我们练习更改列标题。

| species | island | bill_length_mm | bill_depth_mm | flipper_length_mm | body_mass_g | sex |
|---|---|---|---|---|---|---|
| 0 | Adelie | Torgersen | 39.1 | 18.7 | 181.0 | 3750.0 | Male |
| 1 | Adelie | Torgersen | 39.5 | 17.4 | 186.0 | 3800.0 | Female |
| 2 | Adelie | Torgersen | 40.3 | 18.0 | 195.0 | 3250.0 | Female |
| 3 | Adelie | Torgersen | NaN | NaN | NaN | NaN | NaN |
| 4 | Adelie | Torgersen | 36.7 | 19.3 | 193.0 | 3450.0 | Female |
| ... | ... | ... | ... | ... | ... | ... |
| 339 | Gentoo | Biscoe | NaN | NaN | NaN | NaN | NaN |
| 340 | Gentoo | Biscoe | 46.8 | 14.3 | 215.0 | 4850.0 | Female |
| 341 | Gentoo | Biscoe | 50.4 | 15.7 | 222.0 | 5750.0 | Male |
| 342 | Gentoo | Biscoe | 45.2 | 14.8 | 212.0 | 5200.0 | Female |
| 343 | Gentoo | Biscoe | 49.9 | 16.1 | 213.0 | 5400.0 | Male |

344 行 x 7 列

图 20-4: DataFrame 头部和尾部显示

在同一单元格中，添加以下代码将 sex 标题重命名为 gender。inplace 参数告诉 pandas 修改当前 DataFrame 而不是返回副本。按 CTRL-SHIFT 执行代码并移动到新单元格。

```
#### Rename sex column to 'gender' and verify change:
df.rename(columns={'sex': 'gender'}, inplace=True)
df.head()
```

head() 方法显示 DataFrame 中的前五行，如图 20-5 所示。要查看更多，只需将想要查看的行数作为参数传递给它即可。

| species | island | bill_length_mm | bill_depth_mm | flipper_length_mm | body_mass_g | gender |
|---|---|---|---|---|---|---|
| 0 | Adelie | Torgersen | 39.1 | 18.7 | 181.0 | 3750.0 | Male |
| 1 | Adelie | Torgersen | 39.5 | 17.4 | 186.0 | 3800.0 | Female |
| 2 | Adelie | Torgersen | 40.3 | 18.0 | 195.0 | 3250.0 | Female |
| 3 | Adelie | Torgersen | NaN | NaN | NaN | NaN | NaN |
| 4 | Adelie | Torgersen | 36.7 | 19.3 | 193.0 | 3450.0 | Female |

图 20-5: 将 sex 列标题更改为 gender 后的 DataFrame 头部

在图 20-4 中，输出底部包含行数和列数。您可能会立即注意到一个问题：有 344 行，但我之前说过该数据集有 342 个观测值。这种差异可能是由于两种常见数据集问题之一：重复值或缺失值。





## 检查重复项

数据行意外重复的情况并不罕见。这可能发生在数据集的初始创建过程中、后续编辑中，或在数据传输和转换期间。在开始分析之前，您应该删除这些冗余数据，因为它占用内存、降低处理速度，并因重复值的过度加权而扭曲统计结果。

幸运的是，pandas 自带 `duplicated()` 方法用于查找重复行。在新单元格中，输入以下内容，然后按 CTRL-ENTER：

```
#### Check for duplicate rows:
duplicate_rows = df[df.duplicated(keep=False)]
print("Number of duplicate rows = {len(duplicate_rows)}'")
```

您应该得到以下输出，因为没有重复行：

```
Number of duplicate rows = 0
```

如果数据集中有任何重复项，我们本可以使用 `drop_duplicates()` 方法将其删除，如下所示：

```
df.drop_duplicates(inplace=True)
```

您还可以跨特定列查找重复值。在当前单元格底部，输入以下内容并按 SHIFT-ENTER 执行：

```
#### Check for duplicates across specified columns:
df[df.duplicated(['bill_length_mm', 'bill_depth_mm', 'flipper_length_mm', 'body_mass_g'])]
```

请注意，内部方括号定义了带有列名的 Python 列表，而外部方括号表示用于从 pandas DataFrame 中选择数据的“选择括号”。我们指定了七列中的四列，生成了图 20-6 中的输出。

| | species | Island | bill_length_mm | bill_depth_mm | flipper_length_mm | body_mass_g | gender |
|---|---|---|---|---|---|---|---|
| 339 | Gentoo | Biscoe | NaN | NaN | NaN | NaN | NaN |

图 20-6：具有浮点数据类型四列中重复值的行

稍后您将看到，行 339 是行 3 的重复项（针对指定的四列）。但是，即使这里有重复值，它们也不是我们需要视为重复的那种。相反，它们代表缺失值，我们将在下一节中介绍。

## 处理缺失值

图 20-6 中的重复值由非数字（NaN）值表示。这是所有使用标准 IEEE 浮点表示的系统都识别的一种特殊浮点值。出于计算速度和便利性的考虑，它既是 NumPy 也是 pandas 的默认缺失值标记。NaN 和 Python 内置的 None 值基本可以互换。默认情况下，这些空值不包含在计算中。

## 查找缺失值

缺失数据值会降低统计效力，并在估计参数和进行预测时导致偏差。要查找企鹅 DataFrame 中的缺失值，请在新单元格中输入以下内容，然后按 SHIFT-RETURN：

```
#### Find null values
df.isnull().sum()
df[df.isnull().any(axis=1)]
```

第一个方法对缺失值求和并以表格形式显示结果（图 20-7）。企鹅数据集缺少 11 个性别记录和总共 8 个形态测量值。

```
species    0
island     0
bill_length_mm  2
bill_depth_mm   2
flipper_length_mm 2
body_mass_g     2
gender         11
dtype: int64
```

图 20-7：df.isnull().sum() 的输出

第二个调用会索引任何列中存在缺失值（而非所有列）的 DataFrame。请记住，pandas 是基于 NumPy 构建的，因此 axis 1 指的是列，axis 0 指的是行。您应该得到图 20-8 中所示的结果。

| | species | island | bill_length_mm | bill_depth_mm | flipper_length_mm | body_mass_g | gender |
|---|---|---|---|---|---|---|---|
| 3 | Adelie | Torgersen | NaN | NaN | NaN | NaN | NaN |
| 8 | Adelie | Torgersen | 34.1 | 18.1 | 193.0 | 3475.0 | NaN |
| 9 | Adelie | Torgersen | 42.0 | 20.2 | 190.0 | 4250.0 | NaN |
| 10 | Adelie | Torgersen | 37.8 | 17.1 | 186.0 | 3300.0 | NaN |
| 11 | Adelie | Torgersen | 37.8 | 17.3 | 180.0 | 3700.0 | NaN |
| 47 | Adelie | Dream | 37.5 | 18.9 | 179.0 | 2975.0 | NaN |
| 246 | Gentoo | Biscoe | 44.5 | 14.3 | 216.0 | 4100.0 | NaN |
| 268 | Gentoo | Biscoe | 46.2 | 14.4 | 214.0 | 4650.0 | NaN |
| 324 | Gentoo | Biscoe | 47.3 | 13.8 | 216.0 | 4725.0 | NaN |
| 336 | Gentoo | Biscoe | 44.5 | 15.7 | 217.0 | 4875.0 | NaN |
| 339 | Gentoo | Biscoe | NaN | NaN | NaN | NaN | NaN |

图 20-8：包含缺失数据的所有 DataFrame 行

## 填充和删除缺失值

在尝试从数据集进行分析或构建模型之前，必须处理缺失值。虽然忽略问题是一种可能性，但填充缺失值或将其完全删除（丢弃）要好得多。执行此操作的方法列于表 20-5 中。

| Method | Description |
| :--- | :--- |
| dropna | 取决于参数，根据是否有任何或所有值为 null，删除包含缺失数据的行或列。 |
| fillna | 用常数或插值方法填充缺失值。参数包括 ffill 和 bfill 方法。 |
| ffill | 通过将最后一个有效观察值向前传播来“前向填充”。 |
| bfill | 通过使用下一行或下一列中的值（按指定）替换缺失值来“后向填充”。 |
| isnull | 返回指示缺失/NA 值的布尔值。 |
| notnull | 否定 isnull。 |

使用 fillna() 填充缺失值的选项包括用数据集中的均值、中位数或最常见值替换它们，以免整体统计结果偏斜。例如，要使用某列的均值，您可以使用此语法（不要将此添加到您的项目代码中）：

```
df['col1'] = df['col1'].fillna(df['col1'].mean())
```

> pandas 库试图模仿 R 编程语言，fillna() 方法中的 na 代表 R 中用于缺失数据的 NA（不可用）标记。

当数据集较小且需要考虑每个观测值时，填充缺失数据很重要。如果许多列中只有一列缺少值，您可能不想“丢弃”该行中所有其他有用数据。

因为我们有一个健壮的数据集，且无法轻易插补和替换缺失的性别数据，所以我们将删除带有缺失数据的行。在新单元格中，输入以下内容，然后按 SHIFT-ENTER：

```
#### Drop Null Values
df = df.dropna(how='any')
df.isnull().sum()
```

在调用 dropna() 时使用赋值语句会导致当前 DataFrame (df) 被覆盖。这使得 DataFrame 随时间演变，但请注意，要擦除更改并将 DataFrame 恢复到之前的状态，您需要运行当前单元格上方的所有单元格。向 dropna() 传递 how 参数 any 意味着任何至少有一个缺失值的行都将被删除。

要检查结果，请重新运行 `isnull()` 方法。您应该得到图 20-9 中的输出。

```
species    0
island     0
bill_length_mm    0
bill_depth_mm    0
flipper_length_mm    0
body_mass_g    0
gender    0
dtype: int64
```

![](img/3b0a354c7b79ca72ad906e36596b24ff_628_0.png)

DataFrame 不再包含缺失值。

## 重新索引

重新索引是指使数据沿特定轴符合给定标签集的过程。在标签不存在数据的标签位置，将自动插入缺失值标记。

在上一节中，当我们删除带有空值的行时，也删除了它们对应的索引。要查看结果，请在新单元格中运行以下代码并按 SHIFT-ENTER：

```
#### Check index values after dropping rows.
df.head()
```

如图 20-10 所示，DataFrame 索引（最左侧列）中存在一个间隙，行 3（包含空值）已被删除。

| | species | island | bill_length_mm | bill_depth_mm | flipper_length_mm | body_mass_g | gender |
|---|---|---|---|---|---|---|---|
| 0 | Adelie | Torgersen | 39.1 | 18.7 | 181.0 | 3750.0 | Male |
| 1 | Adelie | Torgersen | 39.5 | 17.4 | 186.0 | 3800.0 | Female |
| 2 | Adelie | Torgersen | 40.3 | 18.0 | 195.0 | 3250.0 | Female |
| 4 | Adelie | Torgersen | 36.7 | 19.3 | 193.0 | 3450.0 | Female |
| 5 | Adelie | Torgersen | 39.3 | 20.6 | 190.0 | 3650.0 | Male |

![](img/3b0a354c7b79ca72ad906e36596b24ff_628_1.png)

要恢复索引，请运行以下内容，然后使用 SHIFT-ENTER 执行单元格。

```
#### After dropping nulls, reindex:
df.reset_index(drop=True, inplace=True)
df.head()
```

在 `reset_index()` 方法中，drop=True 表示旧索引不会作为新列保留在 DataFrame 中，因为没有必要



保留该信息。`inplace=True` 参数表示该方法会调整当前的 DataFrame，而不是返回其副本。作为替代方案，你可以简单地重新赋值 DataFrame，如下所示：

```
df = df.reset_index(drop=True)
```

调用 head() 方法显示索引现在是连续排序的（图 20-11）。

| | species | island | bill_length_mm | bill_depth_mm | flipper_length_mm | body_mass_g | gender |
|---|---|---|---|---|---|---|---|
| 0 | 阿德利 | 托格森 | 39.1 | 18.7 | 181.0 | 3750.0 | 男性 |
| 1 | 阿德利 | 托格森 | 39.5 | 17.4 | 186.0 | 3800.0 | 女性 |
| 2 | 阿德利 | 托格森 | 40.3 | 18.0 | 195.0 | 3250.0 | 女性 |
| 3 | 阿德利 | 托格森 | 36.7 | 19.3 | 193.0 | 3450.0 | 女性 |
| 4 | 阿德利 | 托格森 | 39.3 | 20.6 | 190.0 | 3650.0 | 男性 |

图 20-11: 重新索引后的 DataFrame 头部

Pandas 包含多个其他重新索引函数，例如 `reindex()` 和 `reindex_like()`。你可以在 https://pandas.pydata.org/pandas-docs/stable/reference/frame.html 上找到这些以及其他 DataFrame 函数。有关缺失值的更多信息，请参见 https://pandas.pydata.org/docs/user_guide/missing_data.html。

## 探索数据集

到此为止，你已通过检查重复项、删除缺失值和重新索引 DataFrame 来清理数据。当然，可能仍然存在问题，例如错误的值（比如企鹅体重为一百万克）。捕获并纠正这些问题需要探索数据集，pandas 和 seaborn 提供了多种方法来帮助你完成此过程。这些相同的方法将帮助你理解数据集，以便你可以制定解决项目目标的计划。

## 描述 DataFrame

让我们使用表格和图表的组合来探索 DataFrame。首先，我们将查看正在使用的数据类型和总体统计信息。在新单元格中，输入以下内容，然后按 SHIFT+ENTER：

```
#### Display datatypes and data statistics:
df.dtypes
df.describe(include='all')
```

这将生成图 20-12 所示的输出。

```
species        object
island         object
bill_length_mm    float64
bill_depth_mm     float64
flipper_length_mm float64
body_mass_g       float64
gender            object
dtype: object
```

| | species | island | bill_length_mm | bill_depth_mm | flipper_length_mm | body_mass_g | gender |
|---|---|---|---|---|---|---|---|
| 计数 | 333 | 333 | 333.000000 | 333.000000 | 333.000000 | 333.000000 | 333 |
| 唯一值 | 3 | 3 | NaN | NaN | NaN | NaN | 2 |
| 众数 | 阿德利 | 比斯科 | NaN | NaN | NaN | NaN | 男性 |
| 频数 | 146 | 163 | NaN | NaN | NaN | NaN | 168 |
| 均值 | NaN | NaN | 43.927783 | 17.146865 | 200.969667 | 4207.50757 | NaN |
| 标准差 | NaN | NaN | 5.468698 | 1.969325 | 14.015765 | 805.215802 | NaN |
| 最小值 | NaN | NaN | 32.100000 | 13.100000 | 172.000000 | 2700.000000 | NaN |
| 25% | NaN | NaN | 39.500000 | 15.600000 | 190.000000 | 3550.000000 | NaN |
| 50% | NaN | NaN | 44.500000 | 17.300000 | 197.000000 | 4050.000000 | NaN |
| 75% | NaN | NaN | 48.600000 | 18.700000 | 213.000000 | 4775.000000 | NaN |
| 最大值 | NaN | NaN | 59.600000 | 21.500000 | 231.000000 | 6300.000000 | NaN |

图 20-12: dtypes() 和 describe() 方法的输出

describe() 方法返回 DataFrame 的快速统计概览。传递 all 会生成所有列的统计摘要。如果你省略 include 参数，则只会看到数值列的摘要。

表中存在的 NaN 值表示不适用的值，而非缺失值。例如，你无法对类别特征（如 species）求均值，因此结果显示为 NaN。

统计表不会告诉你数据集中的每个值是否有效，但它确实有助于界定情况有多好或多坏。如果最小值、最大值和均值看起来合理，那么数据集可能是可靠的。

## 使用 countplot 计算观测值

数据表虽然有用，但可能很密集且难以解读。例如，数据是偏向雄性企鹅还是雌性企鹅？信息就在那里，但你需要努力才能提取出来。

在这种情况下，创建数据可视化是有益的。seaborn 库提供了多种用于数据探索的统计图表类型（表 20-6）。你可以在 seaborn 画廊（https://seaborn.pydata.org/examples/index.html）中查看这些示例，并在 https://seaborn.pydata.org/tutorial.html 上找到绘图教程。

## 表 20-6: 有用的 seaborn 绘图方法

| 方法 | 描述 |
|---|---|
| barplot() | 使用高度或长度与所代表值成比例的柱状图来展示类别数据。 |
| boxplot() | 通过四分位数以图形方式表示数值数据的位置、分布和偏斜性。 |
| countplot() | 使用柱状图可视化每个类别箱中的观测值计数。 |
| histplot() | 用于将连续数据分箱并以类别形式显示的一系列柱状图。 |
| jointgrid() | 用于绘制带有边缘单变量图的双变量图的网格。 |
| jointplot() | jointgrid() 的包装器，用于使用预制双变量和单变量图绘制两个变量的 jointgrid()。 |
| lineplot() | 沿数轴显示数据的图形，在响应上方记录的标记指示出现次数。 |
| pairgrid() | 用于绘制数据集中成对关系的子图网格。 |
| pairplot() | pairgrid() 的更易于使用的包装器。 |
| relplot() | 用于使用散点图和折线图可视化统计关系的函数。 |
| scatterplot() | 使用笛卡尔坐标显示两个变量值的图。可以通过标记编码（颜色/大小/形状）加入其他变量。 |
| stripplot() | 一个变量为类别变量的散点图。 |
| swarmplot() | 点不重叠的 stripplot。 |
| violinplot() | boxplot 和核密度估计的组合，显示一个或多个类别变量的多个水平上的定量数据分布。 |

让我们看一个示例，在其中绘制企鹅数量及其性别。在新单元格中，输入以下内容，然后按 SHIFT+ENTER：

```
#### Plot species and gender counts:
sns.countplot(data=df, x='species', hue='gender')
plt.xticks(rotation=45)
plt.legend(loc='best');
```

这将生成图 20-13 所示的输出。

通过可视化数据，我们可以立即看到，绳带企鹅的比例略低，且性别比例接近相等。

![](img/3b0a354c7b79ca72ad906e36596b24ff_632_0.png)

图 20-13: 企鹅物种和性别计数的柱状图

企鹅在 _每个岛屿_ 上的分布情况如何？它们是一个大幸福家庭，还是有些更喜欢某个岛屿？要检查这一点，在新单元格中输入以下代码，然后按 SHIFT+ENTER：

```
#### Count and plot penguin species per island:
sns.countplot(data=df, x='island', hue='species')
plt.legend(loc='best');
```

这段代码统计每个岛屿的企鹅数量，以柱状图形式呈现结果，并根据物种为柱子着色（图 20-14）。

![](img/3b0a354c7b79ca72ad906e36596b24ff_632_1.png)

图 20-14: 按岛屿采样的企鹅数量柱状图，按物种着色

根据图 20-14，我们可以看到，阿德利企鹅生活在所有岛屿上，但绳带企鹅仅分布于梦岛，巴布亚企鹅仅分布于比斯科岛（岛屿位置见图 20-1）。因此，如果你拥有托格森岛的测量数据，那么你知道自己正在处理阿德利企鹅。对于另外两个岛屿，维度空间也有所减小，因为你在两个岛屿上都只需在两个物种之间做出选择。

**注意** 这里的一个假设是每个岛屿都得到了充分采样。我们的意思是，如果某个企鹅物种在特定岛屿的数据集中不存在，那么该物种并不生活在该岛屿上。在实际研究中，你会希望验证这一假设，因为没有证据并不等于没有存在的证据。

统计每个岛屿上各物种数量的另一种方法是结合使用 pandas `get_dummies()` 方法和 `groupby()` 方法。第一种方法将类别变量转换为 `dummy` 变量，即用于表示类别数据的数值变量。第二种方法用于对大量数据进行分组并对这些组计算操作。

在这种情况下，我们希望按岛屿对企鹅物种求 `sum`，因此我们链式调用这些方法，将按岛屿列分组的物种列传递过去，然后跟随 `sum()` 方法。在新单元格中输入以下代码，然后按 SHIFT+ENTER：

```
#### Count penguins per species per island
count_df = (pd.get_dummies(data=df, columns=['species']).groupby(
    'island', as_index=False).sum())
print(count_df.columns)
count_df[['island', 'species_Adelie', 'species_Gentoo', 'species_Chinstrap']]
```

调用 `pivot()` 可让你查看新“虚拟”列的名称（以粗体突出）：

```
Index(["island", "bill_length_mm", "bill_depth_mm", "flipper_length_mm",
       'body_mass_g', "species_Adelie", "species_Chinstrap", "species_Gentoo"],
      dtype='object')
```

代码的最后一行显示 `count_df` DataFrame 中的新列（图 20-15）。

| | 岛屿 | species_Adelie | species_Gentoo | species_Chinstrap |
|---|---|---|---|---|
| 0 | 比斯科 | 44 | 119 | 0 |
| 1 | 梦 | 55 | 0 | 68 |
| 2 | 托格森 | 47 | 0 | 0 |

图 20-15: count_df DataFrame，按企鹅物种对每个岛屿的列求和

检查表格数据的一个优势是，低值和高值一样明显。使用柱状图时，由于柱子很短，非常低的值可能会被误认为是 0。





你可以分别在 https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.get_dummies.html 和 https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.DataFrame.groupby.html 上了解更多有关 get_dummies() 和 groupby() 方法的信息。

## 使用 pairplot 获取全局视图

由于可视化对于理解数据非常有效，seaborn 提供了 pairplot() 方法来绘制数据集中变量之间的两两关系。该方法创建一个坐标轴网格，其中每个变量在单行中共享 y 轴，在单列中共享 x 轴。这样你可以快速发现数据中的模式。

要创建 pairplot，在新单元格中输入以下代码，然后按 SHIFT+ENTER：

```
sns.pairplot(df, hue='species', markers=['o', '*', 'd']);
```

这里的参数分别是 DataFrame 的名称、用于为图表着色的列以及标记类型。你可以在 https://matplotlib.org/stable/api/markers_api.html 上找到标记类型列表。

由于该数据集仅包含四个数值列，因此 pairplot（图 20-16）非常直观且易于理解。

![](img/3b0a354c7b79ca72ad906e36596b24ff_634_0.png)

图 20-16: 企鹅数据集的 pairplot

pairplot 使查看数据分布和关系变得容易。例如，点聚集成独立组的散点图很重要，因为它们表明主成分分析 (PCA) 和 k-近邻等分类策略应该能够区分不同物种。具有线性关系的散点图（如翅膀长度与体重）表明，当已知其中一个特征时，回归技术可以预测另一个特征。

## 使用 scatterplot 深入细节

尽管包含大量信息，但即使是 pairplot 也无法讲述全部故事。例如，性别在确定每个物种的体重和喙长方面起什么作用？要探索这一点，你需要更详细的图表。在新单元格中输入以下内容并按 SHIFT+ENTER：

```
#### Investigate bill length vs. body mass by species by gender:
sns.scatterplot(data=df,
                x='bill_length_mm',
                y='body_mass_g',
                hue='species',
                style='species',
                size='gender')
plt.legend(bbox_to_anchor=(1.3, 1.0));
```

在调用 scatterplot() 时，hue、style 和 size 参数分别控制标记颜色、形状和大小。前两个基于物种，后一个基于性别；因此，代表雌性企鹅的数据点大小与同物种的雄性不同。使用 bbox_to_anchor 参数调用 legend() 可防止图例覆盖在图表上并遮挡部分数据。你应该得到图 20-17 中的结果。

![](img/3b0a354c7b79ca72ad906e36596b24ff_635_0.png)

图 20-17: 按物种着色并按性别调整大小的喙长与体重散点图

该图显示，每个物种的雌性通常比雄性更小，喙更短，体重更低。喙长似乎也与 Adélie 和 Gentoo 物种的体重更强相关，无论性别如何。

你可以在 https://seaborn.pydata.org/generated/seaborn.scatterplot.html 上了解更多有关 scatterplot 的信息。

## 使用 boxplot 和 stripplot 调查分类散点

我们可以使用箱线图和条带图等不同类型的图表进一步探索性别关系。要创建箱线图，在新单元格中输入以下代码并按 SHIFT+ENTER：

```
#### Plot body mass by species by gender:
box = sns.boxplot(x="body_mass_g",
                  y="gender",
                  orient='h',
                  hue='species',
                  data=df)
```

这将生成图 20-18 中的图表。

![](img/3b0a354c7b79ca72ad906e36596b24ff_636_0.png)

图 20-18: 按物种和性别划分的企鹅体重箱线图

箱线图提供了关于数据对称性、分组和偏度的洞察。每个框涵盖数据分布的第一四分位数到第三四分位数，框内的垂直线标记中位数。“须”延伸以显示分布的其余部分，但被视为“异常值”的点除外，这些点由菱形表示。

根据图 20-18 中的箱线图，Adélie 和 Chinstrap 企鹅体型相似且比 Gentoo 企鹅小，且所有物种的雌性通常更小。然而，两性之间存在重叠，这意味着仅凭体重无法可靠地区分雄性和雌性。

seaborn 条带图会发布实际数据点，而不是像箱线图那样对其进行汇总。让我们检查两种物种和性别的喙长测量值。在新单元格中输入以下代码并按 SHIFT+ENTER：

```
#### Plot bill length by species by gender:
strip = sns.stripplot(data=df,
                     x='bill_length_mm',
                     y='gender',
                     hue='species',
                     dodge=True)
```

dodge 参数会移动每个物种的点以减少重叠，使图表更易于阅读（图 20-19）。

![](img/3b0a354c7b79ca72ad906e36596b24ff_637_0.png)

图 20-19: 按物种和性别划分的企鹅喙长条带图

根据该图，我们可以看到 Adélie 企鹅的喙比其他两个物种明显短。性别差异不那么明显，尽管所有物种的雌性企鹅平均喙长往往更短。

## 使用 jointplot 组合视图

企鹅的另一个潜在特征是喙的垂直厚度，称为其深度。你可以在图 20-2 中看到，Gentoo 企鹅有狭窄尖细的喙，而其他两个物种的喙则更圆润。尽管有许多图形比较方法，但让我们尝试使用核密度估计 (KDE) 进行联合图分析。

KDE 图是可视化数据集中观测值分布的一种方法，类似于直方图。但与直方图通过在离散箱中计数观测值来近似数据的基础概率密度不同，KDE 图使用高斯核平滑观测值，从而生成连续密度估计。这使得绘制多个分布时得到的图表更不杂乱、更易于解读。jointplot() 方法允许你使用双变量和单变量 KDE 图绘制两个变量。

在新单元格中输入以下内容，然后按 SHIFT+ENTER：

```
#### Plot bill depth vs. bill length by species:
sns.jointplot(data=df,
              x="bill_length_mm",
              y="bill_depth_mm",
              kind="kde",
              hue="species",
              alpha=0.75);
```

这将生成图 20-20 中的图表。

![](img/3b0a354c7b79ca72ad906e36596b24ff_638_0.png)

图 20-20: 按物种划分的喙深与喙长联合图

从联合图边缘的高斯曲线可以清楚地看出，Adélie 以其较短的喙长而著称，而 Gentoo 以其较浅的喙深而著称。

你可以以多种方式自定义联合图。要查看一些示例，请查看 http://seaborn.pydata.org/generated/seaborn.jointplot.html 上的文档。

## 使用 radviz 可视化多维数据

pandas 库自带基于 Matplotlib 构建的绘图功能。其中包括 radviz()（径向可视化）方法，用于以 2D 格式绘制多维数据集（图 20-21）。

![](img/3b0a354c7b79ca72ad906e36596b24ff_639_0.png)

图 20-21: 汽车数据集的 radviz 图示例

在径向可视化中，DataFrame 中的维度（如企鹅的体重或喙长）均匀分布在圆周上。这些数值列中的数据被归一化为 0 到 1 之间的值，以便所有维度具有相同的权重。然后将这些数据投影到圆形 2D 空间中，仿佛想象中的弹簧将它们固定在圆周上的列标签处。当作用在点上的“弹簧”力之和为零时，即绘制该点。

径向可视化本质上是直观的。维度值相似的点会绘制在中心附近，维度在圆上相对的点也会如此。维度值大于其他值的点会被“拉”向圆的那一侧。企鹅数据集只有四个维度，但 radviz() 方法可以处理更多维度。

要创建径向可视化，在新单元格中输入以下内容，然后按 SHIFT+ENTER：

```
#### Make radial visualization:
sns.set_theme(context='talk')
plt.figure(figsize=(7, 7))
pd.plotting.radviz(df.drop(['island', 'gender'], axis=1),
                   class_column='species',
                   color=['black', 'red', 'grey'],
                   marker='+',
                   alpha=0.7)
plt.legend(loc=(1.01, 0.7));
```

为了获得更美观的 radviz 图，请使用 set_theme() 方法重置默认的 seaborn 绘图参数，并将 context 设置为 'talk'。context 参数控制图表元素（如标签大小和线条粗细）的缩放。基础 context 是 notebook，其他 context



是 paper、talk 和 poster，它们只是 notebook 参数按不同值缩放后的版本。使用 talk 参数可确保图表标签易于阅读。为进一步提高可读性，请手动将图形大小设置为 7" x 7"。

接下来，调用 pandas 的 plotting.radviz() 方法 ②。此方法仅接受一个分类列，名为 class_column，在此示例中将为 species。其余 DataFrame 列被假定为数值列，因此我们必须删除 island 和 gender 列，因为它们不包含数值数据。你可以通过创建 DataFrame 的副本来实现此操作，但由于我们只需要这个修订后的 DataFrame 用于绘图，我们将暂时删除这些列，使用 drop() 方法，同时将 DataFrame 传递给 radviz() 方法。

drop() 方法接受两个参数：列名列表和轴编号，其中 0 表示行，1 表示列。除非你传递 inplace=True 参数，否则 DataFrame 仅在当前操作中发生更改。

由于我们不是使用 seaborn 进行绘图，因此需要提醒 pandas 我们正在使用的配色方案，然后更改标记样式和透明度，以便更容易看到重叠的点。将图例移到一侧也有帮助。请注意，我们可以将 seaborn (sns) 和 Matplotlib 的 plt.plot (plt) 与 pandas 绘图混合使用。这是因为 seaborn 和 pandas 都构建在 Matplotlib 之上。

你应该能看到如图 20-22 所示的图表。

![](img/3b0a354c7b79ca72ad906e36596b24ff_640_0.png)

图 20-22. 企鹅数据集的 Radviz 图

在图中，Gentoo 数据点形成一个偏向体重和翅膀长度的明显簇。体型相似的 Chinstrap 和 Adelie 企鹅主要通过喙长来区分，喙长将 Chinstrap 点“拉”到中心右侧。

Radviz 图是探索数据的另一种方式，随着维度增加，它会变得更加有用。要了解有关 pandas 实现的更多信息，请访问 https://pandas.pydata.org/docs/reference/api/pandas.plotting.radviz.html。

值得注意的是，我们已更改绘图样式。我将继续使用这个新外观，但如果你想返回到之前的 'whitegrid' 样式，则需要在制作更多图表之前在新单元格中输入以下代码：

```
#### Restore theme and palette:
sns.set_theme(context='notebook')
sns.set_style('whitegrid')
sns.set_palette(['black', 'red', 'grey'])
```

## 使用 corr() 量化相关性

pandas DataFrame 类自带 corr() 方法，通过计算列的成对相关性（排除 NA/null 值）来量化数据相关性。当你计划使用回归技术进行预测时，这非常有用。

在新单元格中输入以下内容，然后按 SHIFT-ENTER：

```
correlations = df.corr()
sns.heatmap(correlations, center=1, annot=True);
```

第一行调用 corr() 方法并将结果赋给 correlations 变量。下一行将结果绘制为 seaborn 热图（图 20-23）。center 参数是可选的，它告诉方法在绘制发散数据时，将颜色映射居中的值。值为 1 时，最佳相关性将以黑色绘制。annot 参数会在每个彩色方块中启用图表注释。

![](img/3b0a354c7b79ca72ad906e36596b24ff_641_0.png)

图 20-23: 相关性热图

热图证实并量化了我们在配对图（图 20-16）中注意到的相关性。翅膀长度和体重的相关性最密切，其次是翅膀长度和喙长。

要了解有关 .corr() 方法和 seaborn 热图的更多信息，请访问 https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.DataFrame.corr.html 和 https://seaborn.pydata.org/generated/seaborn.heatmap.html。

## 测试你的知识

- 1. 以下哪些是 pandas Series 或 DataFrame 相对于 NumPy 数组的优势？
  - a. 能够使用异构数据类型
  - b. 能够使用数字或标签作为索引
  - c. 能够加载 Python 字典
  - d. 与表格数据一起使用简便

- 2. 判断题：在 DataFrame 中重命名列后需要重新编制索引。

- 3. 将以下字典转换为 DataFrame，并将最后一列重命名为 'whales'：
  ```
  animals = {'canines': ['husky', 'poodle', 'bulldog'],
  'felines': ['Siamese', 'Persian', 'Maine Coon'],
  'cetaceans': ['humpback', 'sperm', 'right']}
  ```

- 4. 显示上一题中 animals DataFrame 的第一行。

- 5. 翻转 animals DataFrame 的行和列（提示：查找 pandas transpose() 方法）。

## 使用 k-近邻法预测企鹅物种

本项目的目标是开发一个基于 Palmer 群岛数据集对企鹅进行分类的模型。我们的数据探索表明，四种形态特征（喙长和喙深、翅膀长度、体重）在众多图表中形成分离但重叠的簇。这意味着机器学习分类算法应该能够处理这个问题。

从简单开始总是最好的，如果你稍作研究，就会发现 k-近邻（k-NN）是机器学习中最基础、最适合初学者且重要的分类算法之一。它使用距离度量来直观地找到新未知数据点的 k 个最近邻，然后利用这些邻居进行预测。

在图 20-24 中，两个分类类别（A 和 B）的数值数据点被绘制在散点图中。一个新的未标记数据点（*）落在两个簇之间。要对这个新点进行分类，算法的 k 参数已设置为 7。由于最近的大多数点属于类别 B，因此新数据点将被分配给 B。由于这是一个“投票”算法，k 应始终设置为奇数以避免平局。

![](img/3b0a354c7b79ca72ad906e36596b24ff_643_0.png)

除了直观且易于解释之外，k-NN 运行速度快，适用于小型数据集，对噪声具有鲁棒性，并且可以调整以获得更高的精度。它也很通用，因为它可以应用于分类和回归问题。

然而，该算法需要一个密集的数据集，以便点之间不会太远。你拥有的数据维度越多（例如翅膀长度和体重），k-NN 正常工作所需的数据就越多。

此外，k-NN 像其他机器学习算法一样，需要自己的数据准备流程。由于该算法仅使用数值数据，你通常需要将分类值转换为整数，并将数值归一化到 0 和 1 之间。需要归一化，以便数值较大的维度不会扭曲距离计算。

## 将分类数据转换为数值数据

如前所述，k-NN 算法使用数值数据。为了利用重要的非数值数据（例如原产岛屿和性别），你需要将这些值转换为数字。让我们先对 island 列执行此操作，使用我们之前在统计每个岛屿企鹅数量时使用过的 pandas get_dummies() 方法。接下来，我们将手动为 gender 列重复此练习，以便你可以练习 DataFrame 索引。在新单元格中输入以下内容，然后按 SHIFT-ENTER：

```
#### Prepare for k-NN.
#### Add numerical columns for island and gender labels:
knn_df = pd.get_dummies(data=df, columns=['island'])

knn_df['male'] = 0
knn_df.loc[knn_df['gender'] == 'Male', 'male'] = 1

knn_df['female'] = 0
knn_df.loc[knn_df['gender'] == 'Female', 'female'] = 1

knn_df.iloc[:300:30]
```

要使用 get_dummies()，请将其传递给 DataFrame 和要转换的列标签。将结果分配给名为 knn_df 的新 DataFrame。该方法将创建三个新列（每个岛屿一个），其值为 0 或 1，具体取决于 island 列中的值（Biscoe、Dream 或 Torgersen）。

接下来，为了演示目的，我们将使用不同的方法将 gender 列转换为新的 male 和 female 列。我们将为每个类别创建一个新列并用零填充。然后，使用条件语句，我们将找到目标类别存在的行，并将列值更改为 1。例如，雄性企鹅的列将在 gender 列中包含雄性指定的行中包含 1；对于所有其他行，该列将包含 0。

首先创建一个名为 Male 的新列。为该列赋值 0。接下来，使用 pandas 的 loc 索引运算符来选择 knn_df DataFrame 的子集。由于 pandas 可以对行和列同时使用基于标签和基于整数的索引，因此它带有两个索引运算符。loc 运算符用于严格基于标签的索引，而 iloc 运算符处理标签严格为整数的情况。在我们的例子中，列标签（例如 "species"）和行使用整数。

当前操作将 gender 列中的 Male 值转换为 male 列中的 1 值。因此，请选择 gender 列 (knn_df['gender'])，然后使用条件来覆盖上一行中设置的 0 值。你在这里的意思是，“获取 gender 列，如果其值为 Male，则在 male 列中放入 1。”

为 female 列重复此代码，然后通过使用 iloc 运算符在整个 DataFrame 中采样行来检查结果。这就像索引列表一样，我们从开头开始，一直到索引 300，并使用步长 30 来选择每第 30 行。

你应该会得到图 20-24 中的输出。请注意 DataFrame 右侧的五个新列。分类的 island 和 gender 列现在可以被 k-NN 算法使用，因此你可以利用手头的所有数据。





| 物种 | 岛屿 | bill_length_mm | bill_depth_mm | flipper_length_mm | body_mass_g | 性别 | island_Biscoe | island_Dream | island_Torgersen | 雄性 | 雌性 |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 0 | 阿德利 | 39.1 | 18.7 | 181.0 | 3750.0 | 雄性 | 0 | 0 | 1 | 1 | 0 |
| 30 | 阿德利 | 39.2 | 21.1 | 198.0 | 4100.0 | 雄性 | 0 | 1 | 0 | 1 | 0 |
| 60 | 阿德利 | 35.5 | 16.2 | 186.0 | 3350.0 | 雌性 | 1 | 0 | 0 | 0 | 1 |
| 90 | 阿德利 | 38.1 | 19.8 | 190.0 | 3700.0 | 雌性 | 0 | 1 | 0 | 0 | 1 |
| 129 | 阿德利 | 38.2 | 17.0 | 191.0 | 3275.0 | 雌性 | 0 | 0 | 1 | 0 | 1 |
| 150 | 带纹 | 52.7 | 19.8 | 198.0 | 3850.0 | 雄性 | 0 | 1 | 0 | 1 | 0 |
| 180 | 带纹 | 49.7 | 18.6 | 196.0 | 3200.0 | 雄性 | 0 | 1 | 0 | 0 | 0 |
| 210 | 带纹 | 43.5 | 18.1 | 210.0 | 3600.0 | 雌性 | 0 | 1 | 0 | 0 | 1 |
| 240 | 巴布亚 | 47.8 | 15.0 | 215.0 | 5650.0 | 雄性 | 1 | 0 | 0 | 1 | 0 |
| 276 | 阿德利 | 45.8 | 15.0 | 220.0 | 5000.0 | 雄性 | 1 | 0 | 0 | 1 | 0 |

图 20-25. 新 knn_df DataFrame 的示例，其中包含岛屿和性别的新数值列

通过将性别和岛屿数据转换为数字，我们在形态学数据中增加了两个维度。

如果你的目标是预测在海上采样的企鹅的物种，你会希望删除与岛屿相关的列，因为你无法确定企鹅的产地。

## 设置训练和测试数据

k-NN 分类器是一种监督学习算法。这意味着你通过提供一组称为“训练”数据集的示例，向它展示答案应该是什么样子。然而，你不能将所有可用数据都用于训练集，因为你将没有客观的方法来测试结果。因此，你需要随机划分出一个较小的数据子集，用于测试模型的准确性。

作为一种惰性学习算法，k-NN 没有实际的训练阶段来“学习”可应用于新数据的判别函数。相反，它在预测阶段加载（或记忆）数据并与其进行计算。

为方便起见，scikit-learn 作为 sklearn.model_selection 模块的一部分提供了 train_test_split() 方法。在新单元格中，输入以下内容，然后按 SHIFT+ENTER：

```python
#### Break out numerical and target data and split off train and test sets:
from sklearn.model_selection import train_test_split

X = knn_df.select_dtypes(include="number") # Use numerical columns.
y = knn_df['species'] # The prediction target.

#### Split out training and testing datasets:
X_train, X_test, y_train, y_test = train_test_split(X, y,
    test_size=0.25,
    random_state=300)
```

导入模块后，在新 knn_df DataFrame 上调用 pandas select_dtypes() 方法。该方法根据数据类型返回包含或排除列的 DataFrame 子集。我们需要用于 k-NN 算法的数值列，因此将 include 设置为 “number” 并将结果赋给名为 X 的变量。

接下来，将 species 列赋给名为 y 的变量。这表示你试图预测的分类类别。请注意，大写 "X"、小写 "y" 的格式遵循 scikit-learn 文档的惯例。

使用 train_test_split() 方法拆分训练和测试数据。你需要为 X 和 y 的训练及测试解包四个变量。因为我们向该方法传递了 DataFrames，所以它将返回 DataFrames。

这里的一个关键参数是 test_size，表示为完整数据集的比例。默认值为 0.25，即 25%。因此，对于我们的企鹅数据集，这代表 83 个样本（332 × 0.25）。

为避免偏差，train_test_split() 方法在拆分前会随机打乱数据。为了在多次函数调用中获得可复现的输出，你可以向 random_state 参数传递一个整数。按原样编写，此代码可让你生成一组可重复的训练和测试数据。要生成新的随机集，你需要更改 random_state 值或根本不使用它。

虽然在这里为了获得良好结果不需要它，但 train_test_split() 方法带有 stratify 参数，可确保拆分保持原始数据集中每个目标类样本比例。因此，如果原始数据集采样了 25% 的 Class A 和 75% 的 Class B，训练集和测试集将反映此比例。这有助于你避免采样偏差，即样本不能代表真实总体。

要了解有关 train_test_split() 方法的更多信息，请访问 https://scikit-learn.org/stable/modules/generated/sklearn.model_selection.train_test_split.html。

## 归一化数据

训练集和测试集中的每个数值数据列都应归一化到 0 到 1 之间的值。这可以防止数值较大的列对 k-NN 距离测量产生偏差。

由于归一化等列转换是机器学习中的常见操作，scikit-learn 自带 compose 和 preprocessing 两个模块来简化此任务。在新单元格中，输入以下内容，然后按 SHIFT-ENTER：

```python
#### Normalize numerical columns to 0-1:
from sklearn.compose import make_column_transformer
from sklearn.preprocessing import MinMaxScaler

column_transformer = make_column_transformer((MinMaxScaler(),
    ['bill_depth_mm',
    'bill_length_mm',
    'flipper_length_mm',
    'body_mass_g']),
    remainder='passthrough')

X_train = column_transformer.fit_transform(X_train)
```

```python
X_train = pd.DataFrame(data=X_train,
                       columns=column_transformer.get_feature_names_out())
X_train.head()

X_test = column_transformer.fit_transform(X_test)
X_test = pd.DataFrame(data=X_test,
                       columns=column_transformer.get_feature_names_out())
X_test.head()
```

首先导入 `make_column_transformer()` 方法和 `MinMaxScaler()` 方法。第一个方法允许我们转换列数据；第二个方法指定如何执行转换。

要归一化数据，请将其缩放，使最小值和最大值落在 0 到 1 之间。将 `MinMaxScaler()` 方法传递给 `make_column_transformer()` 方法 ①。接下来，将其传递给你想要转换的列；在此例中，即尚未缩放到 0 和 1 的数值列。默认情况下，转换器会丢弃你在前一个参数中未指定的列。为防止这种情况，请将 `remainder` 参数设置为 `passthrough`。

现在你需要通过调用其 `fit_transform()` 方法并传入前一部分创建的 `X_train` 变量来应用转换器。该方法转换数据并连接结果，返回一个数组。要将此数组转换回 DataFrame，请调用 pandas 的 `DataFrame` 类并将其传入 `X_train` 数组 ②。列转换器在转换列的同时也会重命名列，因此对于 columns 参数，请在 `column_transformer` 对象上调用 `get_feature_names_out()` 方法。

调用 `X_train.head()` 查看结果，然后对测试集重复此代码。两个 DataFrame 的头部显示在图 20-26 中。在这两者中，列应具有新名称，所有列都应包含数值数据，且值应介于 0.0 和 1.0 之间。

| numerical_Max_Baths_nm | numerical_Min_Baths_nm | numerical_Paper_rooms_nm | numerical_body_mass_g | numerical_reminder_nM | numerical_Silence |
|---|---|---|---|---|---|
| 0 | 0.321629 | 0.716010 | 0.786619 | 0.777778 | 1.0 |
| 1 | 0.250000 | 0.807547 | 0.350508 | 1.000000 | 1.0 |
| 2 | 0.542538 | 0.175565 | 0.186441 | 0.041667 | 1.0 |
| 3 | 0.157895 | 0.814815 | 0.638298 | 0.714286 | 0.0 |
| 4 | 0.225309 | 0.644191 | 0.644447 | 0.775647 | 1.0 |

| numerical_Max_Baths_nm | numerical_Min_Baths_nm | numerical_Paper_rooms_nm | numerical_body_mass_g | numerical_reminder_nM | numerical_Silence |
|---|---|---|---|---|---|
| 0 | 0.9475 | 0.794203 | 0.228198 | 0.724141 | 0.0 |
| 1 | 0.0000 | 0.000000 | 0.000000 | 1.000000 | 0.0 |
| 2 | 0.6025 | 0.654644 | 0.852706 | 0.686275 | 1.0 |
| 3 | 0.8790 | 0.285714 | 0.975902 | 0.250000 | 0.0 |
| 4 | 0.5025 | 0.422773 | 0.557302 | 0.241379 | 0.0 |

图 20-26：归一化的 X_train 和 X_test DataFrames 的头部 [水平截断显示]。

要了解有关 scikit-learn 列转换器的更多信息，请访问 https://scikit-learn.org/stable/modules/generated/sklearn.compose.make_column_transformer.html。





你现在只有数值型的 DataFrames，可用于训练和测试。X_test 和 y_test DataFrames 让你能够将这些数值数据框关联回物种标签。由于只有七个维度，这是一个低维数据集。在机器学习中常见的高维数据集，可能拥有 100,000 多个特征！

## 运行 k-NN 并检查预测的准确性

此时，数据已准备好与 k-NN 分类器一起使用。是时候给这只企鹅命名了！

在新单元格中，输入以下代码，然后按 SHIFT-ENTER：

```
#### Run k-NN and check accuracy of prediction:
from sklearn.neighbors import KNeighborsClassifier
from sklearn.metrics import accuracy_score

knn = KNeighborsClassifier(n_neighbors=5, p=2)
knn.fit(X_train, y_train)
predictions = knn.predict(X_test)

accuracy = accuracy_score(y_test, predictions)
print(f"Model accuracy = {accuracy}!")
```

要运行 k-NN，需要从 scikit-learn 邻居模块导入 KNeighborsClassifier 类（https://scikit-learn.org/stable/modules/generated/sklearn.neighbors.KNeighborsClassifier.html）。要检查结果，需要从指标模块导入 accuracy_score() 方法。

调用 KNeighborsClassifier 并传入 k 值为 5、p 值为 2。p 值告诉分类器使用欧几里得（即直线）距离度量。这通常适用于异常值较少的低维数据集。

接下来，调用分类器的 fit() 方法进行训练，然后在 X_test 数据集上运行 predict() 方法。这将使用你从训练中留出的测量数据来预测物种。

最后，调用 accuracy_score() 方法并传入 y_test 和 predictions 变量。该方法将比较这两个数据集，并将准确度指标存储在 accuracy 变量中，然后你将其打印（图 20-27）。

![](img/3b0a354c7b79ca72ad906e36596b24ff_648_0.png)

图 20-27: k-NN 模型的准确性

一开始，模型就正确匹配了 X_test 数据集中约 99% 的样本。但不要过于兴奋。它只匹配了企鹅数据集中随机选择的子集中的样本。如果通过将 train_test_split() 方法的 random_state 参数从 300 改为 500 来生成新的测试集并重新运行单元格，你将得到 0.9642857142857143 的准确度。虽然这对于现实世界数据集来说已经是非常好的结果了，但让我们利用这一差异来看看在不同项目中如何处理更大的不匹配。

## 使用交叉验证优化 k 值

监督机器学习的目标是超越训练样本中所见内容进行泛化，以便我们可以可靠地对新数据进行分类。k-NN 分类器使用 k、p 和 weights 等众多超参数来控制学习过程。此外，train_test_split() 方法中的 test_size 和其他参数会对模型结果产生重大影响。你可以将这些参数视为可以旋转的旋钮，用来“调优”或“精确调节”模型拟合。

然而，你必须小心，不要调得过于精细。过拟合是一种常见问题，可能潜伏在看似准确的模型背后（图 20-28）。

![](img/3b0a354c7b79ca72ad906e36596b24ff_649_0.png)

图 20-28: 原始训练集（左侧）与叠加新的不匹配训练集（右侧）的模型拟合示例

在图 20-28 中，左侧图表显示了针对随机训练数据集的三种拟合（过拟合、欠拟合和最佳拟合）。落在这些线条右侧的任何点都将被归类为 B 类。

如果左侧图表代表我们所能拥有的所有数据，那么过拟合模型将是最准确的。但看看当我们选择并设置一个新的训练集时会发生什么（图 20-28 右侧）。有些点保持不变，而其他点发生了变化，过拟合模型不再那么好地匹配数据。另一方面，欠拟合模型既无法对训练数据建模，也无法充分泛化以匹配新数据。

通常，k 值越小，模型对数据的拟合就越“紧密”，且越可能过拟合；k 值越大，模型越可能欠拟合。

在图 20-28 中，更具泛化性的“最佳拟合”模型能够很好地匹配这两个数据集。要实现这种泛化模型，我们需要找到重要超参数的最佳值。但在多维空间中工作时，这不是可以凭直觉得出的。它需要进行迭代调查，多次更改参数并对结果进行表格化和评分。

在接下来的代码中，我们将使用交叉验证（cv，简称）来研究一系列 k 值。这是一种模型验证技术，用于评估统计分析的结果将如何泛化到新的未知数据集。它还有助于标记过拟合等问题。

交叉验证对训练集的不同部分进行重新采样，以创建测试集。为确保对整个训练集进行评估，它会多次重复此采样。在迭代过程中，它会更改超参数（如 k）的值，并根据模型准确度对结果进行评分。确定最优参数后，你将它们输入 k-NN 分类器，并针对与 cv 过程分开保留的测试集进行最终评估（图 20-29）。

![](img/3b0a354c7b79ca72ad906e36596b24ff_650_0.png)

要在我们的企鹅数据集模型上使用交叉验证，在新单元格中输入以下内容，然后按 SHIFT-ENTER：

```
#### Run cross-validation on k:
import numpy as np
from sklearn.model_selection import cross_validate

cv_metrics = {'train_score_ave': [],
              'cv_score_ave': []}

num_neighbors = {'k': np.arange(1, 25)}

for k in num_neighbors['k']:
    knn = KNeighborsClassifier(n_neighbors=k, p=2)
    scores = cross_validate(knn, X_train, y_train, return_train_score=True)
    cv_metrics['cv_score_ave'].append(np.mean(scores['test_score']))
    cv_metrics['train_score_ave'].append(np.mean(scores['train_score']))
```

```
cv_metrics_df = pd.DataFrame(cv_metrics)
cv_metrics_df.insert(loc=0, column='k', value=num_neighbors['k'])
cv_metrics_df.head(10)
```

```
best_k = cv_metrics_df.loc[cv_metrics_df['cv_score_ave'].idxmax()]
print(f"Best k for current training and testing set: ({int(best_k['k'])})")
```

我们将使用 NumPy 创建一系列 k 值进行评估，并对每次 cv 迭代的结果取平均值。cross_validate() 方法位于 scikit-learn model_selection 模块中。

Python 字典非常适合存储测试结果等数据，并且可以轻松转换为 pandas 数据框。导入之后，创建一个名为 cv_metrics 的字典，其中包含每次迭代的平均训练集分数和交叉验证分数的键。这些字典键的初始值为空列表。

接下来，创建一个包含一个键值对的 num_neighbors 字典：k 和一个从 1 到 25 的 1D ndarray。这些表示我们将要测试的 k 值范围。

遍历 num_neighbors 字典，并将当前 k 值传递给 KNeighborsClassifier。然后，调用 cross_validate() 方法，传入 knn 模型和训练数据，并将 return_train_score 参数设置为 True。在每次循环结束时，将分数结果追加到 cv_metrics 字典中相应的键。在过程中，使用 NumPy mean() 方法对每个数据点的分数进行平均。

在循环之外，将 cv_metrics 字典转换为数据框，并将 num_neighbors 字典作为新列添加到数据框的最左侧。为此，请在数据框上调用 insert() 方法，并传入第一列位置（loc=0）、列名以及通过将 num_neighbors 字典的 k 键传递给它来获得的值。最后，调用 head(10) 显示前 10 行。

与其在数据框中滚动查找得分最好的 k 值，不如让 pandas 使用 idxmax() 方法来查找，该方法返回请求轴上最大值首次出现的索引。默认情况下，这是轴 0（行）。打印结果时，你应该看到图 20-30 中的输出。

比较交叉验证分数和训练分数对于了解模型过拟合和欠拟合很有洞察力。然而，对于高维数据集，此过程计算开销很大，并且选择最佳参数不需要训练分数。





| | k | train_score_ave | cv_score_ave |
|---|---|---|---|
| 0 | 1 | 1.000000 | 0.984 |
| 1 | 2 | 0.996900 | 0.988 |
| 2 | 3 | 0.989995 | 0.988 |
| 3 | 4 | 1.000000 | 0.996 |
| 4 | 5 | 1.000000 | 0.996 |
| 5 | 6 | 0.999990 | 0.996 |
| 6 | 7 | 0.977995 | 0.996 |
| 7 | 8 | 0.996900 | 0.996 |
| 8 | 9 | 0.997995 | 0.996 |
| 9 | 10 | 0.997995 | 0.996 |

当前训练集和测试集的最佳 k 值：4

图 20-30：cv_metrics DataFrame 的前 10 行以及最佳 k 值的交叉验证选择

要绘制交叉验证结果，在新单元格中输入以下内容，然后按 SHIFT-ENTER：

```python
#### Plot cross-validation results:
sns.set_palette(['black', 'red', 'grey'])
df_melt = cv_metrics_df.melt('k', var_name='cols', value_name='vals')
sns.lineplot(x='k', y='vals', hue='cols', data=df_melt);
```

第一行重置了我们一直用于保持一致外观的 seaborn 调色板。下一行准备用于绘图的 DataFrame。在 seaborn 中，将多个列与同一 y 轴绘图需要调用 pandas 的 melt() 方法。该方法返回一个新的 DataFrame，将其重塑为长表格，每个列对应一行。要了解宽表格和长表格数据，请参阅 https://seaborn.pydata.org/tutorial/data_structure.html。

有了新的 df_melt DataFrame，你可以调用 seaborn 的 lineplot() 方法来获得图 20-31 中的图表。最上方的曲线表示平均训练得分。

![](img/3b0a354c7b79ca72ad906e36596b24ff_652_0.png)

图 20-31：随 k 值变化的平均训练得分和交叉验证得分对比

如果你打算大量使用 pandas，可以考虑学习其绘图语法。例如，你可以用一行代码重新创建图 20-31：cv_metrics_df.plot.line(x='k')。与 seaborn 或 Matplotlib 相比，这些图表的可定制性较低，但对于数据探索来说已足够。要了解更多信息，请访问 https://pandas.pydata.org/docs/getting_started/intro_tutorials/04-plotting.html。

欠拟合模型的训练准确率和测试准确率都较低，而过拟合模型的训练准确率较高但测试准确率较低。在图 20-31 的左侧（k = 1 时），训练集准确率完美，因为训练数据点仅与自身比较。然而，交叉验证结果不够准确。这表明存在轻微过拟合，这与 k 值较低时的预期一致。

在图表右侧（k 大于 20 时），两条曲线的准确率都会下降。模型试图容纳过多的数据点，正在变得欠拟合。

当 k = 4 时，交叉验证得分达到最高平均准确率，两条曲线开始相遇并相互平行。在这种情况下，k 值在 5 到 10 之间只会增加计算负担，而不会提高模型准确率。

如果你更改 train_test_split() 方法中的 random_state 或 test_size 参数并重新运行代码，你会看到最佳 k 值选择的变化。这是因为模型初始准确率非常高，微妙的随机效应可能产生较大的相对影响，但绝对影响几乎可以忽略不计。

## 使用 GridSearchCV 优化多个超参数

运行交叉验证可能需要时间，因此 scikit-learn 提供了一个名为 GridSearchCV 的便捷类。它接受参数名和值的字典，对其进行交叉验证，并报告结果。文档可在 https://scikit-learn.org/stable/modules/generated/sklearn.model_selection.GridSearchCV.html 查看。

在新单元格中输入以下内容，然后按 SHIFT-ENTER：

```python
from sklearn.model_selection import GridSearchCV

params = {'n_neighbors': np.arange(1, 20),
          'weights': ['uniform', 'distance'],
          'p': [1, 2]}

grid = GridSearchCV(estimator=knn,
               param_grid=params,
               scoring='accuracy',
               verbose=1)

grid_results = grid.fit(X_train, y_train)
print(f"Best parameter values: {grid_results.best_params_}")
```

名为 params 的字典存储了超参数范围。在此示例中，k（n_neighbors）范围是一个 NumPy 数组，而 weights 和 p 参数使用列表。

GridSearchCV 类需要知道你正在使用的 DataFrame（knn）、参数字典的名称（params）、评分指标（accuracy）以及你希望它报告多少详细信息。通过传递 verbose=1，我们抑制了大部分冗长的输出。

拟合模型后，你可以打印 best_params_ 属性来查看结果（图 20-32）。

```
Fitting 5 folds for each of 76 candidates, totalling 380 fits
Best parameter values: {'n_neighbors': 4, 'p': 2, 'weights': 'uniform'}
```

图 20-32：运行 GridSearchCV 的结果

接下来，在新单元格中，将网格搜索识别的最佳参数传递给 KNeighborsClassifier，拟合模型，针对测试数据集进行预测，并评估准确率。这对应于图 20-29 中所示的“重新训练模型”和“最终评估”步骤。

```python
knn = KNeighborsClassifier(n_neighbors=4, p=2, weights='uniform')
knn.fit(X_train, y_train)
predictions = knn.predict(X_test)

accuracy = accuracy_score(y_test, predictions)
print(f"Model accuracy = {accuracy}")
```

你应该得到图 20-33 所示的输出。

```
KNeighborsClassifier(n_neighbors=4)
Model accuracy = 0.9761904761904762
```

图 20-33：应用优化超参数后的模型准确率

你可能会注意到，这个得分比我们最初使用 k=5 得到的得分（图 20-27）要差。这是因为在单个训练-测试数据集上的初始运行相当于一次幸运的掷骰子。使用 k=4 构建的当前模型已在多个数据集上进行了测试，重复使用时应产生与 k=5 相同的平均准确率（见图 20-31），但计算效率更高。

同样，我们只使用了企鹅数据集的 75% 来训练模型。我们怎么知道 80% 不会产生更好的结果呢？要找出答案，你可以使用循环运行 train_test_split() 方法的 test_size 和 random_state 参数的多种组合，并分别建模。

需要测试许多参数和数据集组合，加上内存占用大，使得 k-NN 算法不适合非常大的数据集。除此之外，它有许多优点，包括易于使用、易于理解、训练速度快、通用性强，以及对底层数据分布的假设不敏感。

## 测试你的知识

- 6. 要全面了解数据集，请调用：
  - a. seaborn relplot() 方法
  - b. pandas radviz() 方法
  - c. seaborn pairplot() 方法
  - d. seaborn jointplot() 方法

- 7. k-NN 算法适用于：
  - a. 高维数据集中的分类
  - b. 计算机内存紧张的项目
  - c. 噪声低维数据集中的分类
  - d. 以上全部

- 8. 在 k-NN 算法中使用非常低的 k 值可能导致：
  - a. 运行时间过长
  - b. 欠拟合模型
  - c. 过拟合模型
  - d. 泛化模型

- 9. 在机器学习中，超参数是：
  - a. 由算法自动选择的参数
  - b. 在算法顶层设置的参数
  - c. 用于控制学习过程的可调参数
  - d. 过于兴奋的参数

- 10. 交叉验证用于：
  - a. 针对独立测试集检查模型的准确率
  - b. 从输入的超参数范围中找到最佳超参数
  - c. 检查数据集中的重复样本
  - d. 了解模型的欠拟合和过拟合情况

## 总结

帕默企鹅项目很好地概述了 pandas、seaborn 和 scikit-learn 的工作原理、它们如何协同工作，以及使用它们可以完成什么。不过，到目前为止，你仅仅是初步了解了这些包的庞大程度。为了扩展你的知识，我推荐本章引言中引用的官方库文档以及以下书籍：

- 《利用 Python 进行数据分析：利用 Pandas、NumPy 和 IPython 进行数据处理》，第 2 版，作者 Wes McKinney（O’Reilly Media，2018 年），是 pandas 库创建者提供的不可或缺的指南。

- 《Python 数据科学手册：处理数据的基本工具》，作者 Jake VanderPlas（O’Reilly Media，2016 年），是关于重要 Python 数据科学工具（包括 pandas）的详尽参考书。

- 《利用 Scikit-Learn、Keras 和 TensorFlow 进行机器学习实践：构建智能系统的概念、工具和技术》，第 2 版，作者 Aurélien Géron（O’Reilly Media，2019 年），为机器学习新手提供了实用指导。

尽管企鹅项目涵盖了大量内容，但它没有涉及科学家使用的最重要的结构化数据形式之一：时间序列数据。在下一章也是最后一章中，我们将探讨在程序和图表中加入日期和时间的方法。





# 21

# 使用 Python 和 Pandas 管理日期和时间

![](img/3b0a354c7b79ca72ad906e36596b24ff_658_0.png)

在数学中，时间序列是按时间顺序索引的一系列数据点。它们是科学数据集中的常见组成部分，其中观察是在一段时间内进行的。

虽然你和我将"11/11/1918"识别为日期，但计算机将此值视为字符串。为了智能地处理日历日期以及小时、分钟、秒等，Python 和 pandas 将它们视为特殊对象。这些对象"了解"公历的机制、六十进制（基数 60）时间系统、时区、夏令时、闰年等。

原生 Python 通过其 datetime 模块支持时间序列，而 pandas 则侧重于使用日期数组，例如作为 DataFrame 中的索引或列。除了用于处理固定频率和不规则时间序列的内置工具和算法外，pandas 还使用 datetime 模块。固定频率时间序列中的观察是指以固定间隔（例如每天一次）记录的数据。否则，该时间序列被认为是不规则的。

我们将在此介绍 Python 和 pandas 的方法，目的是让你了解处理时间序列的基础知识，并精通该主题。有关更多详细信息，你可以访问 https://docs.python.org/3/library/datetime.html 了解 Python 的 datetime 模块，以及访问 https://pandas.pydata.org/pandas-docs/stable/user_guide/timeseries.html 了解 pandas 工具。

### Python datetime 模块

Python 内置的 datetime 模块包括 date、time 和组合的 datetime 类型。通过将时间信息视为特定数据类型，Python 知道如何正确高效地操作它。这包括处理时区、夏令时（DST）、闰年以及不同的国际格式化方法。

在本简要介绍中，我们将探讨如何使用时间戳标记时间序列数据，用于特定时间点、由开始和结束时间戳界定的时间间隔；以及固定周期，例如一年。你还可以跟踪经过的时间，例如相对于实验开始的时间。我们还将探讨将 datetime 对象转换为字符串以及再转换回来。

### 获取当前日期和时间

datetime.now() 方法根据计算机时钟返回当前日期和时间。在已安装 NumPy、pandas 和 Matplotlib 的环境中，启动 Jupyter Qt 控制台并输入以下内容（出于显而易见的原因，你将看到不同的日期）：

```python
In [1]: from datetime import date, time, datetime

In [2]: now=datetime.now()

In [3]: now
Out[3]: datetime.datetime(2022, 10, 27, 17, 51, 26, 382489)

In [4]: type(now)
Out[4]: datetime.datetime
```

now() 方法以 ISO 8601 格式（年-月-日）返回日期。ISO 8601 是数字日期的全球标准格式。now 变量表示 datetime 数据类型。用于存储日期和时间信息的其他类型如表 21-1 所示。

表 21-1: Python datetime 模块中的数据类型

| 数据类型 | 描述 |
| :--- | :--- |
| date | 公历日期，格式为年、月、日 |
| datetime | 组合的日期和时间类型 |
| time | 24 小时（军用）时间，包括小时、分钟、秒和微秒 |
| timedelta | 两个 datetime 对象之间的差值，以天、秒和微秒表示 |
| tzinfo | 时区信息 |

要访问 now 对象或任何其他时间戳中的日期和时间数据，请使用其 datetime 属性，通过点号调用：

```python
In [5]: now.day
Out[5]: 27
```

```python
In [6]: now.hour
Out[6]: 17
```

```python
In [7]: now.minute
Out[7]: 51
```

```python
In [8]: now.microsecond
Out[8]: 382489
```

要提取日期和时间对象，请调用同名的 datetime 方法：

```python
In [9]: now.date()
Out[9]: datetime.date(2022, 10, 27)
```

```python
In [10]: now.time()
Out[10]: datetime.time(17, 51, 26, 382489)
```

### 分配时间戳和计算时间差

要将时间戳分配给变量，请以年-月-日-时-分-秒-微秒格式将日期和时间传递给 datetime()：

```python
In [11]: ts = datetime(1976, 7, 4, 0, 0, 1, 1)
```

要将其作为字符串查看，请将变量传递给 Python 内置的 str() 函数：

```python
In [12]: str(ts)
Out[12]: '1976-07-04 00:00:01.000001'
```

如果你不关心时间数据，只需将日期传递给 datetime()：

```python
In [13]: ts = datetime(1976, 7, 4)
In [14]: str(ts)
Out[14]: '1976-07-04 00:00:00'
```

timedelta 对象表示持续时间，或两个日期或时间之间的差值。减去两个 datetime 对象会得出经过的时间。为了演示，让我们计算 Python 创建者 Guido van Rossum 在 2022 年 10 月 28 日的年龄：

```python
In [15]: delta = datetime(2022, 10, 28) - datetime(1956, 1, 31)
In [16]: delta
Out[16]: datetime.timedelta(days=24377)
In [17]: age = delta.days / 365.2425
In [18]: int(age)
Out[18]: 66
```

如果同时包含日期和时间信息，timedelta 对象将显示天、秒和微秒，这些是内部存储的唯一单位：

```python
In [19]: dt1 = datetime(2022, 10, 28, 10, 36, 59, 3)
In [20]: dt2 = datetime(1956, 1, 31, 0, 0, 0, 0)
In [21]: delta = dt1 - dt2
In [22]: delta
Out[22]: datetime.timedelta(days=24377, seconds=38219, microseconds=3)
```

timedelta 对象支持加法、减法、乘法、除法、取模等算术运算。要查看支持的操作完整列表，请访问 https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.Timedelta.html。

### 格式化日期和时间

正如你所见，datetime 对象不太人性化。使用 str() 函数将其转换为字符串有所帮助，但使用 datetime strftime() 方法可以做得更多。

strftime() 方法使用与 C 编程语言（ISO C89）兼容的规范，即指令，前面带有 % 符号。一些最有用的指令列于表 21-2 中。

| 指令 | 描述 | 示例 |
|---|---|---|
| %a | 星期几的缩写名称 | Sun, So, Mon, Mo, Sat, Sa |
| %A | 星期几的全称 | Sunday, Sonntag |
| %d | 两位数的星期几 | 01, 02, ..., 05 |
| %b | 月份的缩写名称 | Jan, Feb, Dec, Dez |
| %B | 月份的全称 | February, Februar |
| %m | 两位数的月份 | 01, 02, ..., 31 |
| %y | 两位数的年份 | 00, 01, ..., 99 |
| %Y | 带世纪的十进制年份 | 0001, ..., 2022, ..., 9999 |
| %H | 24 小时制的小时 | 01, 02, ..., 23 |
| %I | 12 小时制的小时 | 01, 02, ..., 12 |
| %p | 上午或下午 | AM, am, PM, pm |
| %M | 两位数的分钟 | 01, 02, ..., 59 |
| %S | 两位数的秒（60、61 表示闰秒） | 01, 02, ..., 59 |
| %f | 十进制微秒（零填充六位数） | 000000, 000001, ..., 999999 |
| %w | 整数星期几，0 表示星期日 | 0, 1, ..., 6 |
| %W | 年份中的周数（星期一为一周的第一天；第一个星期一之前的天数为第 0 周） | 00, 01, ..., 53 |
| %U | 年份中的周数（星期日为一周的第一天；第一个星期日之前的天数为第 0 周） | 00, 01, ..., 53 |
| %Z | 时区名称（空表示 naive 对象） | (空), UTC, GMT |
| %c | 区域设置的适当日期和时间表示 | Wed Mar 30 09:14:12 2022 |
| %x | 区域设置的适当日期表示 | 07/31/1984, 31.07.1984 |
| %X | 区域设置的适当时间表示 | 13:30:15 |
| %F | %Y-%m-%d 格式的快捷方式 | 2022-03-30 |
| %D | %m/%d/%y 格式的快捷方式 | 03/30/22 |

**粗体** = 区域特定的日期格式化

在控制台中，输入以下内容以查看一些示例格式：

```python
In [23]: now = datetime.now()
```

```python
In [24]: now.strftime('%m/%d/%y %H:%M')
Out[24]: '10/30/22 09:14'
```

```python
In [25]: now.strftime('%x')
Out[25]: '10/30/22'

In [26]: now.strftime('%X, %b %d, %Y')
Out[26]: 'Sunday, October 30, 2022'

In [27]: now.strftime('%c')
Out[27]: 'Sun Oct 30 09:14:00 2022'
```

你可以在 https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.Period.strftime.html 上找到更多格式化指令。

## 将字符串转换为日期和时间

有时，你可能需要从文件导入日期和时间信息，而不是自己创建。如果输入数据是字符串格式，你需要将字符串转换为日期。这基本上与我们在上一节中执行的操作相反，你可以使用 datetime.strptime.parse() 方法或 datetime.strptime() 方法来完成。第三方 dateutil 日期实用程序包扩展了 datetime 模块，并随 pandas 自动安装。

对于控制台日期时间格式，请使用 parse() 方法以方便起见。

```python
In [28]: from dateutil.parser import parse
```

parse() 方法可以处理大多数日期表示形式。如果你先输入月份再输入日期（如美国惯例），它将在 datetime 对象中遵循此约定：

```python
In [29]: parse('Oct 31, 2022, 11:59 PM')
Out[29]: datetime.datetime(2022, 10, 31, 23, 59)
```

对于日期在月份之前的区域设置，请将 dayfirst 参数设置为 True：

```python
In [30]: parse('2/10/2022', dayfirst=True)
Out[30]: datetime.datetime(2022, 10, 2, 0, 0)
```

让我们看一个实际示例。假设你按日期记录了野生动物相机捕捉到的动物类型。你已将数据加载为列表，并希望将字符串格式的日期替换为 datetime 对象：

```python
In [31]: data = ['2022/10/31', 'bobcat',
'2022/11/1', 'fox',
'2022/11/2', ['bobcat', 'opossum']]
```

```python
In [32]: data_dt = data.copy()
```



```
In [33]: for i, date in enumerate(data):
    ...:     if i % 2 == 0:
    ...:         data_dt[i] = parse(date)
```

```
In [34]: data_dt
Out[34]:
[datetime.datetime(2022, 10, 31, 0, 0),
 'bobcat',
 datetime.datetime(2022, 11, 1, 0, 0),
 'fox',
 datetime.datetime(2022, 11, 2, 0, 0),
 ['bobcat', 'opossum']]
```

在这个示例中，我们复制了初始数据列表（data_dt），然后使用内置的 enumerate() 函数遍历数据列表，以同时获取列表中的项目及其索引。如果索引是偶数，即对应日期的位置，我们就在 data_dt 列表中解析了该位置的日期。现在我们既有原始数据，又有日期为 datetime 对象的版本。

虽然 parse() 对常见的已知日期格式很有用，但它无法处理所有情况。对于边缘情况，你需要使用 datetime 模块的 strptime() 方法并传递适当的格式说明。例如，假设你的实验助理使用下划线分隔日期组件输入了一堆日期：

```
In [35]: date = '2022_10_31'
```

parse() 方法无法识别此格式，并会引发错误：ParserError: Unknown string format: 2022_10_31。要处理这种非标准格式，请使用 strptime() 并结合表 21-2 中的指令。请务必将下划线放在相同的相对位置：

```
In [36]: datetime.strptime(date, '%Y_%m_%d')
Out[36]: datetime.datetime(2022, 10, 31, 0, 0)
```

与 parse() 类似，你可以使用 strptime() 转换日期序列。下面是一个使用列表推导式而非 for 循环的示例：

```
In [37]: dates = ('8/11/84', '9/11/84', '10/11/84')
```

```
In [38]: dates_dt = [datetime.strptime(date, '%m/%d/%y') for date in dates]
```

```
In [39]: dates_dt
Out[39]:
[datetime.datetime(1984, 8, 11, 0, 0),
 datetime.datetime(1984, 9, 11, 0, 0),
 datetime.datetime(1984, 10, 11, 0, 0)]
```

有关 dateutil 包的更多信息，请访问 https://pypi.org/project/python-dateutil。

## 使用 datetime 对象绘图

由于长日期标签容易重叠，绘制日期可能会很混乱。此外，标准绘图默认设置在显示刻度时不会考虑适当的时间间隔。要查看使用 Matplotlib 的示例，请在控制台中输入以下内容：

```
In [40]: import datetime as dt
    import numpy as np
    ...: import matplotlib.pyplot as plt

In [41]: dates = [dt.date(2022, 1, 31),
    ...:     dt.date(2022, 2, 28),
    ...:     dt.date(2022, 3, 31),
    ...:     dt.date(2022, 4, 30)]

In [42]: obs = [5, 12, 25, 42]

In [43]: plt.plot(dates, obs);
```

这会产生图 21-1 中所示的无法读取的结果。

![](img/3b0a354c7b79ca72ad906e36596b24ff_665_0.png)

图 21-1：x 轴上的重叠日期标签

在绘图时处理日期，你必须通过导入 matplotlib.dates 模块来告知 Matplotlib 它正在处理 datetime 对象。这个专用模块基于 datetime 和第三方 dateutil 模块构建。在其高级绘图功能中，它可以帮助你使用定位器方法定义时间刻度，这些方法可以查找并理解你正在使用的日期类型，例如月份和年份。

让我们使用 matplotlib.dates 重新构建之前的图表。请记住，在输入代码行时使用 CTRL-ENTER 以防止过早执行。

```
In [48]: import matplotlib.dates as mdates

In [45]: months = mdates.MonthLocator()

In [46]: days = mdates.DayLocator()

In [47]: date_fmt = mdates.DateFormatter('%Y-%m')

In [48]: fig, ax = plt.subplots()
    ...: plt.plot(dates, obs)
    ...: ax.xaxis.set_major_locator(months)
    ...: ax.xaxis.set_major_formatter(date_fmt)
    ...: ax.xaxis.set_minor_locator(days)
```

这会产生图 21-2 中所示的结果。

![](img/3b0a354c7b79ca72ad906e36596b24ff_666_0.png)

图 21-2：格式正确的日期图表

日期标签现在可读了，如果你的视力足够好，还能数出每个月每一天的适当刻度数量。定位器函数也可用于其他单位，例如小时、分钟、秒和星期几。要了解更多信息，请访问模块文档 https://matplotlib.org/stable/api/dates_api.html。

## 创建无时区对象与带时区对象

Python datetime 对象根据是否包含时区信息可分为无时区对象或带时区对象。无时区对象不包含时区信息，无法相对于其他 datetime 对象定位自身。具有时区和夏令时（DST）等元数据知识的带时区对象表示一个特定且明确的时间点，可以相对于其他带时区对象进行定位。

要生成带时区对象，datetime 和 time 对象具有一个可选的时区属性 tzinfo，用于捕获关于协调世界时（UTC）偏移量、时区名称以及是否生效夏令时的信息。

UTC 是格林威治标准时间（GMT）的继任者，代表世界调节时钟和时间的主要时间标准。精度通常以毫秒为单位，但使用卫星信号时可以实现亚微秒精度。UTC 不随季节变化，也不受夏令时影响。通过使用 UTC 工作，你可以放心地共享工作，并消除对繁琐时区及类似校正的需求。

尽管 tzinfo 属性可以保存详细的特定国家时区信息，但 datetime 模块的 timezone 类只能表示与 UTC 具有固定偏移量的简单时区，例如 UTC 本身或北美的 EST 和 EDT 时区。

要访问更详细的时区信息，可以使用第三方 pytz 库（https://pypi.org/project/pytz/），该库由 pandas 封装。要创建带时区的时间戳，请导入 pytz 并将 pytz 库中的时区名称传递给 datetime 方法。可以使用 common_timezones 属性查找这些名称，下面显示了列表中最后 10 个项目：

```
In [49]: import pytz

In [50]: pytz.common_timezones[-10:]
Out[50]:
['Pacific/Wake',
 'Pacific/Wallis',
 'Pacific/Apia',
 'US/Alaska',
 'US/Central',
 'US/Eastern',
 'US/Hawaii',
 'US/Mountain',
 'US/Pacific',
 'UTC']
```

首先，让我们在 UTC 中创建一个带时区的时间戳：

```
In [51]: aware = datetime(2022, 11, 2, 21, 15, 19, 426910, pytz.UTC)

In [52]: aware
Out[52]: datetime.datetime(2022, 11, 2, 21, 15, 19, 426910, tzinfo=<UTC>)
```

请注意，带时区的时间戳具有时区元数据（tzinfo=<UTC>）。

要将现有的无时区时间戳转换为带时区的时间戳，请在 pytz 时区上调用 localize() 方法并将 datetime 对象传递给该方法，如下所示：

```
In [53]: unaware = datetime(2022, 11, 3, 0, 0, 0)

In [54]: aware = pytz.timezone('Europe/London').localize(unaware)

In [55]: aware
Out[55]: datetime.datetime(2022, 11, 3, 0, 0, tzinfo=<DstTzInfo 'Europe/London' GMT0:00:00 STD>)
```

要在一个时区与另一个时区之间转换，可以使用 astimezone() 方法：

```
In [56]: here = datetime(2022, 11, 3, 14, 51, 3,
     tzinfo=pytz.timezone('US/Central'))

In [57]: there = here.astimezone(pytz.timezone('Europe/London'))

In [58]: there
Out[58]: datetime.datetime(2022, 11, 3, 20, 42, 3, tzinfo=<DstTzInfo 'Europe/London' GMT0:00:00 STD>)
```

pytz 库在进行转换时会考虑你所在地区的特殊性，例如夏令时。

**注意** 由于许多 datetime 方法将无时区 datetime 对象视为本地时间，因此最好使用带时区的 datetime 来表示 UTC 时间。因此，创建表示当前 UTC 时间的对象的推荐方法是调用 datetime.now(timezone.utc)。

## 测试你的知识

1. 哪个日期采用了全球标准数字日期格式？
   a. 23-2-2021
   b. 2021-2-23
   c. 2.23.2021
   d. 23/2/21

2. 哪些方法将日期的字符串表示形式转换为 datetime 对象？
   a. strftime()
   b. str()
   c. strptime()
   d. parse()

3. 哪个指令生成格式 '03/30/2022 21:09'？
   a. "%m/%d/%y %H:%M"
   b. "%m/%d/%Y %I:%M"
   c. "%m/%d/%Y %H:%M"
   d. "%m/%d/%y %H:%M"

4. 全球时间标准是什么？
   a. pytz
   b. US/Eastern
   c. UTC
   d. GMT

（未完待续）



5. 哪个方法可以将不带时区信息的 datetime 对象转换为新时区？
a. mdate()
b. parse()
c. timedelta()
d. localize()

## 使用 pandas 处理时间序列和日期功能

如你所料，pandas 具有处理时间序列的广泛功能。此功能基于具有纳秒分辨率的 NumPy `datetime64` 和 `timedelta64` 数据类型。此外，许多其他 Python 库的功能已被整合，并开发了新功能。使用 pandas，你可以加载时间序列；将数据转换为正确的 datetime 格式；生成 datetime 范围；对固定和不规则频率数据进行索引、合并和重采样；以及更多操作。

pandas 库使用四个一般的时间相关概念。它们是日期时间、时间增量、时间跨度和日期偏移（表 21-3）。除了日期偏移，每个时间概念都有一个 `scalar` 类，用于单个观测值，以及一个关联的 `array` 类，用作索引结构。

| 概念 | 标量类 | 数组类 | 数据类型 | 创建方法 |
|---|---|---|---|---|
| 日期时间 | Timestamp | DatetimeIndex | datetime64[ns] [to tz] | to_datetime 或 date_range |
| 时间增量 | Timedelta | TimedeltaIndex | timedelta64[ns] | to_timedelta 或 timedelta_range |
| 时间跨度 | Period | PeriodIndex | period[freq] | Period 或 period_range |
| 日期偏移 | DateOffset | None | None | DateOffset |

一个 `date time` 表示带有时区支持的特定日期和时间。它类似于 Python 标准库中的 `datetime.datetime`。一个 `time delta` 是绝对时间持续时间，类似于标准库中的 `datetime.timedelta`。`Time spans` 是由时间点及其关联频率（每日、每月等）定义的一个时期。一个 `date offset` 表示尊重日历算术的相对时间持续时间。

在接下来的章节中，我们将探讨这些概念以及用于创建它们的方法。如需更多详细信息，可以访问 https://pandas.pydata.org/pandas-docs/stable/user_guide/timeseries.html 上的官方文档。

## 解析时间序列信息

要创建表示特定事件时间的时间戳，请使用 Timestamp 类：

```
In [59]: import pandas as pd

In [60]: ts = pd.Timestamp('2021, 2, 23 00:00:00')

In [61]: ts
Out[61]: Timestamp('2021-02-23 00:00:00')
```

同样，要创建 DateTimeIndex 对象，请使用 DateTimeIndex 类：

```
In [62]: dti = pd.DatetimeIndex(['2022-03-31 14:39:00',
                                   '2022-04-01 00:00:00'])

In [63]: dti
Out[63]: DatetimeIndex(['2022-03-31 14:39:00', '2022-04-01 00:00:00'],
                       dtype='datetime64[ns]', freq=None)
```

对于现有数据，pandas.to_datetime() 方法将标量、类数组、类字典以及 pandas 系列或 DataFrame 对象转换为 pandas datetime64[ns] 对象。这使你可以轻松地从各种来源和格式解析时间序列信息。

要了解我的意思，在控制台中输入以下内容：

```
In [64]: import numpy as np
         ...: from datetime import datetime
         ...: import pandas as pd

In [65]: dti = pd.to_datetime(['2/23/2021',
                               ...: np.datetime64('2021-02-23'),
                               ...: datetime(2022, 2, 23)])

In [66]: dti
Out[66]: DatetimeIndex(['2021-02-23', '2022-02-23', '2022-02-23'],
                       dtype='datetime64[ns]', freq=None)
```

在此示例中，我们将三种不同格式的日期列表传递给了 to_datetime() 方法。这些包括字符串、NumPy datetime64 对象和 Python datetime 对象。该方法返回一个 pandas DatetimeIndex 对象，它将日期一致地存储为 ISO 8601 格式（年-月-日）的 datetime64[ns] 对象。

该方法可以处理时间以及日期：

```
In [67]: dates = [ '2022-3-31 14:39:00',
...:           '2022-4-1 00:00:00',
...:           '2022-4-2 00:00:20',
...:         ]
```

```
In [68]: dti = pd.to_datetime(dates)
```

```
In [69]: dti
Out[69]:
DatetimeIndex(['2022-03-31 14:39:00', '2022-04-01 00:00:00',
'2022-04-02 00:00:20', 'NaT'],
dtype='datetime64[ns]', freq=None)
```

在此示例中，我们传递了日期和时间列表，它们都被正确转换。请注意，我们在列表末尾包含了一个空项（' '）。to_datetime() 方法将此条目转换为 NaT（Not a Time）值，这是 pandas NaN（Not a Number）值的时间戳等效项，你在上一章中了解过该值。

to_datetime() 方法也适用于 pandas DataFrame。让我们看一个示例，假设你已在 Microsoft Excel 中记录了追踪相机拍摄动物图像的日期和时间。你已将电子表格导出为 .csv 文件，现在想使用 pandas 加载和解析它。

要创建 .csv 文件，在记事本或 TextEdit 等文本编辑器中输入以下内容，然后将其另存为 camera_1.csv：

```
Date,Obs
3/30/22 11:43 PM,deer
3/31/22 1:05 AM,fox
4/1/22 2:54 AM,cougar
```

回到控制台，输入以下内容以将文件读取为 DataFrame（将 .csv 文件的路径替换为你的路径）：

```
In [70]: csv_df = pd.read_csv('C:/Users/hanna/camera_1.csv')
```

```
In [71]: csv_df
Out[71]:
| | Date | Obs |
|---|---|---|
| 0 | 3/30/22 11:43 PM | deer |
| 1 | 3/31/22 1:05 AM | fox |
| 2 | 4/1/22 2:54 AM | cougar |
```

要将 Date 列转换为 ISO 8601 格式，请输入以下内容：

```
In [72]: csv_df['Date'] = pd.to_datetime(csv_df['Date'])
```

```
In [73]: csv_df
Out[73]:
| | Date | Obs |
|---|---|---|
| 0 | 2022-03-30 23:43:00 | deer |
| 1 | 2022-03-31 01:05:00 | fox |
| 2 | 2022-04-01 02:54:00 | cougar |
```

这些日期时间记录在美国东部时区，但该信息未编码。要使日期时间具有时区意识，首先进行以下导入：

```
import pytz
```

接下来，将变量分配给 pytz tzfile 对象，然后将变量传递给 localize() 方法：

```
my_tz = pytz.timezone('US/Eastern')
csv_df['Date'] = csv_df['Date'].dt.tz_localize(my_tz)
```

你可以将所有这些操作在一行中完成，但使用 my_tz 变量可以使代码更易读，且不太可能换行。要检查结果，请打印 Date 列：

```
print(csv_df['Date'])
0 2022-03-30 23:43:00-04:00
1 2022-03-31 01:05:00-04:00
2 2022-04-01 02:54:00-04:00
Name: Date, dtype: datetime64[ns, US/Eastern]
```

尽管使用 UTC 是个好主意，但拥有有意义的时间数据也很重要。例如，你可能希望研究这些动物在本地时间何时出没，因此你希望保留记录在美国东部的时间。在这种情况下，你希望基于 Date 列创建一个新的带 UTC 时区信息的列，以便两全其美。由于 Date 列现在知道其时区，你必须使用 tz_convert() 而不是 tz_localize()：

```
csv_df['Date_UTC'] = csv_df['Date'].dt.tz_convert(pytz.utc)
```

打印列以验证转换：

```
print(csv_df[['Date', 'Date_UTC']])
Date Date_UTC
0 2022-03-30 23:43:00-04:00 2022-03-31 03:43:00+00:00
1 2022-03-31 01:05:00-04:00 2022-03-31 05:05:00+00:00
2 2022-04-01 02:54:00-04:00 2022-04-01 06:54:00+00:00
```

> 要从日期时间中删除时区信息以使其变得不带时区信息，请将 tz_convert() 方法传递 none，如下所示：csv_df['Date'] = csv_df['Date'].dt.tz_convert(None)。

最后，如果你查看 csv_df DataFrame 的先前打印输出，你会看到索引值范围从 0 到 2。这是默认情况，但没有理由不能使用 datetime 值作为索引。事实上，在进行绘图等操作时，datetime 索引可能很有帮助。因此，让我们将 Date_UTC 列设为 DataFrame 的索引。在控制台中输入以下内容：

```
In [80]: csv_df = csv_df.set_index('Date_UTC')
Out[80]:
| Date_UTC | Date | Obs |
|---|---|---|
| 2022-03-31 03:43:00+00:00 | 2022-03-31 03:43:00 | deer |
| 2022-03-31 05:05:00+00:00 | 2022-03-31 05:05:00 | fox |
| 2022-04-01 06:54:00+00:00 | 2022-04-01 06:54:00 | cougar |
```

要了解有关 to_datetime() 方法的更多信息，请访问 https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.to_datetime.html。你可以分别在 https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.Series.dt.tz_localize.html 和 https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.Series.dt.tz_convert.html 上找到 dt.tz_localize() 和 dt.tz_convert() 的文档。

## 创建日期范围

具有固定频率的时间序列在科学中经常出现，用于从信号处理中的波形采样到心理学中的目标行为观察，再到经济学中的股票市场走势记录以及交通工程中的交通流量记录等各种工作。不出所料，pandas 自带许多标准频率以及生成、重采样和推断它们的工具。

pandas date_range() 方法返回一个具有固定频率的 DatetimeIndex 对象。要生成由天组成的索引，请传递开始日期和结束日期，如下所示：

```
In [81]: day_index = pd.date_range(start='2/23/21', end='3/1/21')
Out[81]: day_index
DatetimeIndex(['2021-02-23', '2021-02-24', '2021-02-25', '2021-02-26',
               '2021-02-27', '2021-02-28', '2021-03-01'],
              dtype='datetime64[ns]', freq='D')
```

你也可以传递开始日期或结束日期，以及要生成的周期数（例如天数）。在以下示例中，我们从某个观测的时间戳开始，并请求六个周期：

```
In [83]: day_index = pd.date_range(start='2/23/21 12:59:59', periods=6)
In [84]: day_index
Out[84]:
```





DatetimeIndex(['2021-02-23 12:59:59', '2021-02-24 12:59:59',
                   '2021-02-25 12:59:59', '2021-02-26 12:59:59',
                   '2021-02-27 12:59:59', '2021-02-28 12:59:59'],
                  dtype='datetime64[ns]', freq='D')

请注意，这六个日期时间表示从 12:59:59 开始的日期。通常，您会从午夜开始，因此 pandas 提供了一个方便的 `normalize` 参数来进行此调整：

```
In [85]: day_index_normal = pd.date_range(start='2/23/21 12:59:59',
                                              periods=6,
                                              normalize=True)
```

```
In [86]: day_index_normal
Out[86]: DatetimeIndex(['2021-02-23', '2021-02-24', '2021-02-25', '2021-02-26',
                        '2021-02-27', '2021-02-28'],
                       dtype='datetime64[ns]', freq='D')
```

在将其标准化为日期后，输出的 datetime64 对象不再包含时间组件。

默认情况下，`date_range()` 方法假设您需要 _每日_ 频率。不过，还有其他频率可用，其中许多是为商业应用设计的（例如，营业月结束、营业年结束等等）。

表 21-4 列出了与科学更相关的一些时间序列频率。有关完整列表（包括金融频率），请参阅 https://pandas.pydata.org/pandas-docs/stable/user_guide/timeseries.html 中的“日期偏移对象”。

| 频率字符串 | 偏移量类型 | 描述 |
| :--- | :--- | :--- |
| N | Nano | 按纳秒 |
| U | Micro | 按微秒 |
| L or ms | Milli | 按毫秒 |
| S | Second | 按秒 |
| T or min | Minute | 按分钟 |
| H | Hour | 按小时 |
| D | Day | 按日历日 |
| W-MON, W-TUE, ... | Week | 按周，可选地锚定到一周中的某一天 |
| MS | MonthBegin | 按月的第一个日历日 |
| M | MonthEnd | 按月的最后一个日历日 |
| Q | Quarter | 按季度年 |
| AS-JAN, AS-FEB, ... | YearBegin | 按年，锚定到给定月份的第一个日历日 |
| A-JAN, A-FEB, ... | YearEnd | 按年，锚定到给定月份的最后一个日历日 |

要指定偏移量类型，请将表 21-4 中的频率字符串别名作为 `freq` 参数传递。您也可以使用 `tz` 参数指定时区。以下是如何创建参考 UTC 的每小时频率：

```
In [87]: hour_index = pd.date_range(start='2/23/21',
    periods=6,
    freq='H',
    tz='UTC')
```

```
In [88]: hour_index
Out[88]:
DatetimeIndex(['2021-02-23 00:00:00+00:00', '2021-02-23 01:00:00+00:00',
               '2021-02-23 02:00:00+00:00', '2021-02-23 03:00:00+00:00',
               '2021-02-23 04:00:00+00:00', '2021-02-23 05:00:00+00:00'],
              dtype='datetime64[ns, UTC]', freq='H')
```

对于现有时间序列，可以使用 `freq` 属性检索其频率，如下所示：

```
In [89]: hour_index.freq
Out[89]: <Hour>
```

表 21-4 中显示的频率表示 _基_ 频率。可以将这些视为替代频率（例如每两小时一次）的构建块。要创建此新频率，只需在 freq 参数中将整数 2 放在 `H` 之前，如下所示：

```
In [90]: bi_hour_index = pd.date_range(start='2/23/21', periods=6, freq='2H')
```

```
In [91]: bi_hour_index
Out[91]:
DatetimeIndex(['2021-02-23 00:00:00', '2021-02-23 02:00:00',
               '2021-02-23 04:00:00', '2021-02-23 06:00:00',
               '2021-02-23 08:00:00', '2021-02-23 10:00:00'],
              dtype='datetime64[ns]', freq='2H')
```

您还可以通过传递类似 '2H30min' 的频率字符串来组合偏移量，如下所示：

```
In [92]: pd.date_range(start='2/23/21', periods=6, freq='2H30min')
Out[92]:
DatetimeIndex(['2021-02-23 00:00:00', '2021-02-23 02:30:00',
               '2021-02-23 05:00:00', '2021-02-23 07:30:00',
               '2021-02-23 10:00:00', '2021-02-23 12:30:00'],
              dtype='datetime64[ns]', freq='150T')
```

## 创建周期

时间戳将数据与时间点相关联。然而，有时数据在某个 _时间跨度_（例如一个月）内保持不变，您希望将数据与该间隔相关联。

在 pandas 中，一天、一个月、一年等规则时间间隔由 Period 对象表示。使用 period_range() 方法，可以将 Period 对象收集到一个序列中以形成 PeriodIndex。您可以使用 freq 关键字和表 21-4 中的频率别名来指定周期的时间跨度。

假设您想跟踪 2022 年 9 月的每日观测值。首先，使用 period_range() 方法创建一个频率为天的时间跨度：

```
In [93]: p_index = pd.period_range(start='2022-9-1',
    end='2022-9-30',
    freq='D')
```

接下来，创建一个 pandas 系列，并使用 NumPy random.randn() 方法即时生成一些假数据。请注意，数据点的数量必须等于索引中的天数：

```
In [94]: ts = pd.Series(np.random.randn(30), index=p_index)
```

```
In [95]: ts
Out[95]:
2022-09-01 0.412853
2022-09-02 0.350678
2022-09-03 0.086216
---
---
snip---
2022-09-28 1.944123
2022-09-29 0.311337
2022-09-30 0.906780
Freq: D, dtype: float64
```

您现在有了一个按天组织的 2022 年 9 月时间序列。

要按其自身频率移动周期，只需加减一个整数即可。以下是使用年度时间跨度的示例：

```
In [96]: year_index = pd.period_range(2001, 2006, freq='A-DEC')
```

```
In [97]: year_index
Out[97]: PeriodIndex(['2001', '2002', '2003', '2004', '2005', '2006'],
    dtype='period[A-DEC]')
```

```
In [98]: year_index + 10
Out[98]: PeriodIndex(['2011', '2012', '2013', '2014', '2015', '2016'],
    dtype='period[A-DEC]')
```

使用 'A-DEC' 频率表示每年代表 1 月 1 日至 12 月 31 日。加 10 将周期向后移动了 10 年。您只能以这种方式在频率相同的 Period 对象之间进行算术运算。

以下是创建月度周期的示例：

```
In [99]: month_index = pd.period_range('2022-01-01', '2022-12-31', freq='M')
```

```
In [100]: month_index
Out[100]:
PeriodIndex(['2022-01', '2022-02', '2022-03', '2022-04', '2022-05', '2022-06',
               '2022-07', '2022-08', '2022-09', '2022-10', '2022-11', '2022-12'],
              dtype='period[M]')
```

使用 asfreq() 方法，可以将现有周期转换为另一个频率。以下示例将 month_index 变量的周期转换为小时，锚定到每月的第一个小时。

```
In [101]: hour_index = month_index.asfreq('H', how='start')
```

```
In [102]: hour_index
Out[102]:
PeriodIndex(['2022-01-01 00:00', '2022-02-01 00:00', '2022-03-01 00:00',
               '2022-04-01 00:00', '2022-05-01 00:00', '2022-06-01 00:00',
               '2022-07-01 00:00', '2022-08-01 00:00', '2022-09-01 00:00',
               '2022-10-01 00:00', '2022-11-01 00:00', '2022-12-01 00:00'],
              dtype='period[H]')
```

要了解有关 pandas Period 类和 asfreq() 方法的更多信息，请分别访问 https://pandas.pydata.org/docs/reference/api/pandas.Period.html 和 https://pandas.pydata.org/docs/reference/api/pandas.Period.asfreq.html。

## 创建时间增量

timedelta_range() 方法创建 TimedeltaIndex 对象。其行为与 date_range() 和 period_range() 类似：

```
In [103]: pd.timedelta_range(start='1 day', periods = 5)
Out[103]: TimedeltaIndex(['1 days', '2 days', '3 days', '4 days', '5 days'],
             dtype='timedelta64[ns]', freq='D')
```

在电视剧《迷失》中，一个角色必须每 108 分钟输入一次代码并按下按钮，以避免某场未知灾难。使用 timedelta_range() 方法和频率参数，他可以围绕此要求安排自己的一天。假设他上次按下按钮是在午夜，他将无法获得太多不间断的睡眠：

```
In [104]: pd.timedelta_range(start="1 day", end="2 day", freq="108min")
Out[104]:
TimedeltaIndex(['1 days 01:48:00', '1 days 03:36:00',
                '1 days 05:24:00', '1 days 07:12:00', '1 days 09:00:00',
                '1 days 10:48:00', '1 days 12:36:00', '1 days 14:24:00',
                '1 days 16:12:00', '1 days 18:00:00', '1 days 19:48:00',
                '1 days 21:36:00', '1 days 23:24:00'],
               dtype='timedelta64[ns]', freq='108T')





## 使用偏移量移动日期

除了使用频率之外，你还可以导入偏移量并使用它们来移动 Timestamp 和 DatetimeIndex 对象。下面是一个示例，我们导入 Day 类并使用它来移动一个著名的日期：

```
In [105]: from pandas.tseries.offsets import Day

In [106]: apollo_11_moon_landing = pd.to_datetime('1969, 7, 20')

In [107]: apollo_11_splashdown = apollo_11_moon_landing + 4 * Day()
In [108]: print(f"{apollo_11_splashdown.month}/{apollo_11_splashdown.day}")
7/24
```

你还可以导入 DateOffset 类，然后将时间跨度作为参数传递给它：

```
In [109]: from pandas.tseries.offsets import DateOffset

In [110]: ts = pd.Timestamp('2021-02-23 09:10:11')

In [111]: ts + DateOffset(months=4)
Out[111]: Timestamp('2021-06-23 09:10:11')
```

DateOffset 对象的一个好处是它们遵循夏令时（DST）转换。你只需要从 pandas.tseries.offsets 导入适当的类。下面是一个示例，展示如何在美国中部时区跨越春季夏令时转换移动一小时：

```
In [112]: from pandas.tseries.offsets import Hour

In [113]: pre_dst_date = pd.Timestamp('2022-03-13 1:00:00', tz='US/Central')

In [114]: pre_dst_date
Out[114]: Timestamp('2022-03-13 01:00:00-0600', tz='US/Central')

In [115]: post_dst_date = pre_dst_date + Hour()

In [116]: post_dst_date
Out[116]: Timestamp('2022-03-13 03:00:00-0500', tz='US/Central')
```

请注意，最终日期时间（03:00:00）比起始日期时间（01:00:00）晚两个小时，尽管你只移动了一小时。这是因为跨越了夏令时转换。

同样，你可以合并两个时间序列，即使它们位于不同时区。结果将为 UTC，因为 pandas 会自动跟踪每个时间序列的等效 UTC 时间戳。

要查看可用偏移量的完整列表，请访问 [pandas.tseries.offsets.DateOffset 参考文档](https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.tseries.offsets.DateOffset.html)。

## 索引和切片时间序列

在处理时间序列数据时，通常将时间组件作为系列或 DataFrame 的索引，以便你可以针对时间元素进行操作。在这里，我们创建一个系列，其索引表示时间序列，其数据为 0 到 9 的整数：

```
In [117]: ts = pd.Series(range(10), index=pd.date_range('2022',
freq='D',
periods=10))
```

```
In [118]: ts
Out[118]:
2022-01-01 0
2022-01-02 1
2022-01-03 2
2022-01-04 3
2022-01-05 4
2022-01-06 5
2022-01-07 6
2022-01-08 7
2022-01-09 8
2022-01-10 9
Freq: D, dtype: int64
```

尽管索引现在是日期，你仍然可以像使用整数索引一样对系列进行切片和操作。例如，要选择每隔一行，请输入以下内容：

```
In [119]: ts[::2]
```

```
Out[119]:
2022-01-01 0
2022-01-03 2
2022-01-05 4
2022-01-07 6
2022-01-09 8
Freq: 2D, dtype: int64
```

要选择与 1 月 5 日关联的数据，请使用该日期索引系列：

```
In [120]: ts['2022-01-05']
Out[120]: 4
```

方便的是，你不需要以输入时相同的格式输入日期。任何可解释为日期的字符串都可以：

```
In [121]: ts['1/5/2022']
Out[121]: 4
```

```
In [122]: ts['January 5, 2022']
Out[122]: 4
```

重复日期将生成一个 *切片* 的系列，显示与该日期关联的所有值。同样，你将看到使用语法 `dataframe.loc["datetime_index"]` 索引为相同日期的 DataFrame 中的所有行。

此外，如果你有一个包含多年的时间序列，可以根据年份进行索引并检索包含该年份的所有索引和数据。这也适用于其他时间跨度，例如月份。

切片的工作方式相同。你可以使用时间序列中未明确包含的时间戳，例如 `2021-12-31`：

```
In [123]: ts['2021-12-31':'2022-1-2']
Out[123]:
2022-01-01    0
2022-01-02    1
Freq: D, dtype: int64
```

在这种情况下，我们从 2021 年 12 月 31 日开始索引，该日期早于时间序列中的日期。

> NOTE 请记住，pandas 基于 NumPy，因此切片创建视图而不是副本。你对视图执行的任何操作都会更改源系列或 DataFrame。

如果你希望日期时间组件作为数据而不是索引，请在创建系列时省略 index 参数：

```
In [124]: pd.Series(pd.date_range('2022', freq='D', periods=3))
Out[124]:
0   2022-01-01
1   2022-01-02
2   2022-01-03
dtype: datetime64[ns]
```

结果是一个带有整数索引且日期被视为数据的 pandas 系列。

## 重采样时间序列

将时间序列的频率转换为不同频率的过程称为 *重采样*。这可能涉及 *下采样*，即将数据聚合到较低频率，也许是为了减少内存需求或查看数据中的趋势；*上采样*，即移动到较高频率，也许是为了允许在两个分辨率不同的数据集之间进行数学运算；或者简单的重采样，即保持相同频率但更改锚点，例如从一年开始（AS-JAN）到年末（A-JAN）。

在 pandas 中，重采样是通过在 pandas 对象上使用点表示法调用 `resample()` 方法来完成的。其常用参数列于表 21-5 中。要查看完整列表，请访问 [pandas.DataFrame.resample 参考文档](https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.DataFrame.resample.html)。系列和 DataFrame 对象使用相同的参数。

| 参数 | 说明 |
| :--- | :--- |
| freq | DateOffset 或 Timedelta 对象，或字符串，指示重采样频率（例如 'D'、'W'、'Q'、'min'）。 |
| axis | 用于重采样的轴（0 或 'index'，1 或 'columns'）。默认值为 0。 |
| closed | 下采样时，指示哪个区间端点是包含的，即 'right' 或 'left'。默认值取决于 freq 类型。 |
| label | 下采样时，用于标记结果的箱边，即 'right' 或 'left'。默认值取决于 freq 类型。 |
| convention | 仅适用于 PeriodIndex，控制在从低频转换为高频时是使用 freq 的开始还是结束。默认值为 'start'。 |
| kind | 传递 'timestamp' 将结果索引转换为 DatetimeIndex，或传递 'period' 将其转换为 PeriodIndex。默认情况下，保留输入表示形式。 |
| on | 对于 DataFrame，指定用于重采样而非索引的列。该列必须是类 datetime 的。 |

### 上采样

上采样是指重采样到 *较短* 的时间跨度，例如从每天到每小时。这会创建带有 NaN 值的箱，必须填充这些值；例如，使用前向填充和后向填充方法 `ffill()` 和 `bfill()`。这个两步过程可以通过链式调用 resample 和 fill 方法来完成。

为了说明，让我们创建一个带有年度值的玩具数据集并将其扩展到季度值。当生产目标每年上升，但进度必须根据季度生产进行跟踪时，这可能是必要的。在控制台中，输入以下内容：

```
In [125]: import pandas as pd

In [126]: dti = pd.period_range('2021-02-23', freq='Y', periods=3)

In [127]: df = pd.DataFrame({'value': [10, 20, 30]}, index=dti)

In [128]: df.resample('Q').ffill()
```

导入 pandas 后，建立一个名为 `dti` 的年度 PeriodIndex。接下来，创建 DataFrame 并将其值以列表形式的字典传递给它。然后，将 index 参数设置为 `dti` 对象。调用 resample() 方法并将其传递给 `Q` 表示季度，然后调用 `ffill()` 方法，将其链接到末尾。

此代码的结果在图 21-3 中进行了分解，该图从左到右显示了原始 DataFrame、重采样结果和填充结果。原始年度值以粗体显示。

![](img/3b0a354c7b79ca72ad906e36596b24ff_682_0.png)

图 21-3：使用 resample() 后跟 ffill() 将带有年度范围的 DataFrame 重采样到季度范围

resample() 方法构建新的季度索引并将新行填充为 NaN 值。调用 ffill() 将“向前”填充空行。你在这里的意思是，“每年第一季度（Q1）的值是该年内所有季度应使用的值。”

后向填充则相反，并假设每年开始时的值（Q1）应适用于前一年的季度，但不包括前一年的第一季度：

```
In [129]: df.resample('Q').bfill()
```

此代码的执行由图 21-4 描述。同样，原始年度值以粗体显示。

![](img/3b0a354c7b79ca72ad906e36596b24ff_682_1.png)

图 21-4：使用 resample() 后跟 bfill() 将带有年度范围的 DataFrame 重采样到季度范围

在这种情况下，与第一季度关联的值被“后向填充”到前三个季度。然而，你必须小心，因为“剩余”的 NaN 值可能会出现。你可以在图 21-4 右侧 DataFrame 的 value 列末尾看到这些值。最后三个值保持不变，因为没有 2024Q1 数据可用于设置值。





要填充缺失数据，让我们假设数值每个季度增加 10，并使用链接到末尾的 fillna() 方法重新运行代码。传入 40 以填充剩余的空缺：

```
In [130]: df.resample('Q').bfill().fillna(40)
Out[130]:
             value
2021Q1    10.0
2021Q2    20.0
2021Q3    20.0
2021Q4    20.0
2022Q1    30.0
2022Q2    30.0
2022Q3    30.0
2022Q4    30.0
2023Q1    40.0
2023Q2    40.0
2023Q3    40.0
2023Q4    40.0
```

bfill() 和 ffill() 都是 fillna() 方法的同义词。你可以在 https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.DataFrame.fillna.html 上阅读更多相关内容。

## 下采样

下采样是指从较高频率重新采样到较低频率，例如从分钟到小时。由于多个样本必须合并为一个，resample() 方法通常与用于聚合数据的方法链接在一起（参见表 21-6）。

## 表 21-6: pandas 中有用的聚合方法

| 方法 | 描述 |
| :--- | :--- |
| count() | 返回非空值的数量 |
| max() | 返回最大值 |
| mean() | 返回值的算术平均值 |
| median() | 返回值的中位数 |
| min() | 返回最小值 |
| std() | 返回值的标准差 |
| sum() | 返回值的总和 |
| var() | 返回值的方差 |

为了练习下采样，让我们使用来自《大西洋月刊》“新冠追踪项目”的真实世界数据集。该数据集包括从 2020 年 3 月 3 日至 2021 年 3 月 7 日的 COVID-19 统计数据。

为了减小数据集的大小，我们将仅下载得克萨斯州的数据。导航至 https://covidtracking.com/data/download/，向下滚动，然后单击得克萨斯州的链接。为方便起见，我建议将此文件移动到启动 Jupyter Qt 控制台的同一文件夹中；这样在加载数据时就不需要文件路径了。

首先，将数据加载为 pandas DataFrame。输入文件中有许多我们不需要的数据列，因此我们将仅选择 date 和 deathIncrease 列。后一列是当天的 COVID 相关死亡人数。

```
In [31]: df = pd.read_csv("texas-history.csv",
                 usecols=['date', 'deathIncrease'])
```

```
In [132]: df.head()
Out[132]:
        date deathIncrease
0 2021-03-07         84
1 2021-03-06        233
2 2021-03-05        256
3 2021-03-04        315
4 2021-03-03        297
```

通过在 DataFrame 上调用 head() 方法来关注数据的变化情况是个好习惯，该方法默认返回前五行。在这里，我们看到日期按降序排列，但我们通常按升序使用和绘制时间序列数据。因此，调用 pandas sort_values() 方法，传入列名，并将 ascending 参数设置为 True：

```
In [133]: df = df.sort_values('date', ascending=True)
```

```
In [134]: df.head()
Out[134]:
        date deathIncrease
369 2020-03-03         0
368 2020-03-04         0
367 2020-03-05         0
366 2020-03-06         0
365 2020-03-07         0
```

接下来，日期看起来像日期，但真的是吗？检查 DataFrame 的 dtypes 属性以确认：

```
In [135]: df.dtypes
Out[135]:
date        object
deathIncrease int64
dtype: object
```

并非如此。这一点很重要，因为 resample() 方法仅适用于具有类 datetime 索引的对象，例如 DatetimeIndex、PeriodIndex 或 TimedeltaIndex。我们需要更改其类型并将其设置为 DataFrame 的索引，以替换当前的整数值。我们还将删除 date 列，因为我们不再需要它：

```
In [136]: df = df.set_index(pd.DatetimeIndex(df['date'])).drop('date', axis=1)
```

```
In [137]: df.head()
Out[137]:
              deathIncrease
date
2020-03-03   0
2020-03-04   0
2020-03-05   0
2020-03-06   0
2020-03-07   0
```

至此，我们已经整理了数据，使我们的 DataFrame 使用按升序排列日期的 DatetimeIndex。让我们使用 pandas 绘图快速绘制一个图来查看效果，这对于数据探索来说既快速又简单：

```
In [138]: df.plot();
```

这将返回图 21-5 中所示的图表。

![](img/3b0a354c7b79ca72ad906e36596b24ff_685_0.png)

图 21-5. 2020 年 3 月 3 日至 2021 年 3 月 7 日期间得克萨斯州每日 COVID-19 相关死亡人数

图 21-5 中一个非常突出的方面是 2020 年 8 月初附近数值的激增。由于这显然是一个最大值，你可以分别使用 max() 和 idxmax() 方法轻松检索该值及其日期索引：

```
In [139]: print(df.max(), df.idxmax())
deathIncrease 575
dtype: int64
deathIncrease 2020-07-27
dtype: datetime64[ns]
```

这很可能是一个异常值，特别是考虑到 CDC 在这一天只记录了 239 例死亡，这与相邻数据更一致（参见 https://covid.cdc.gov/covid-data-tracker/#trends_dailydeaths/）。今后我们将使用 CDC 的值。要更改 DataFrame，请应用 .loc 索引器，传入日期（索引）和列名，如下所示：

```
In [140]: df.loc["2020-7-27", 'deathIncrease'] = 239
```

```
In [141]: df.plot();
```

激增现象现在消失了，图表看起来更合理，如图 21-6 所示。

![](img/3b0a354c7b79ca72ad906e36596b24ff_686_0.png)

图 21-6: 移除异常激增后的得克萨斯州每日 COVID-19 相关死亡人数

另一个值得注意的地方是曲线的“锯齿”特性，这是由死亡人数的周期性波动引起的。这些波动频率很高，疾病不太可能以这种方式发展。

为了调查这一异常，创建一个包含星期列的新 DataFrame：

```
In [142]: df_weekdays = df.copy()

In [143]: df_weekdays['weekdays'] = df.index.day_name()
```

现在，使用 pandas 的 iloc[] 索引打印出多周的数据：

```
In [144]: print(df_weekdays.iloc[90:115])
```

| 日期 | 每日新增死亡人数 | 星期 |
| :--- | :--- | :--- |
| 2020-06-01 | 6 | 星期一 |
| 2020-06-02 | 20 | 星期二 |
| 2020-06-03 | 36 | 星期三 |
| 2020-06-04 | 33 | 星期四 |
| 2020-06-05 | 21 | 星期五 |
| 2020-06-06 | 31 | 星期六 |
| 2020-06-07 | 11 | 星期日 |
| 2020-06-08 | 0 | 星期一 |
| 2020-06-09 | 23 | 星期二 |
| 2020-06-10 | 32 | 星期三 |
| 2020-06-11 | 35 | 星期四 |
| 2020-06-12 | 19 | 星期五 |
| 2020-06-13 | 18 | 星期六 |
| 2020-06-14 | 19 | 星期日 |
| 2020-06-15 | 7 | 星期一 |
| 2020-06-16 | 46 | 星期二 |
| 2020-06-17 | 33 | 星期三 |
| 2020-06-18 | 43 | 星期四 |
| 2020-06-19 | 35 | 星期五 |
| 2020-06-20 | 20 | 星期六 |
| 2020-06-21 | 17 | 星期日 |
| 2020-06-22 | 10 | 星期一 |
| 2020-06-23 | 28 | 星期二 |
| 2020-06-24 | 29 | 星期三 |
| 2020-06-25 | 47 | 星期四 |

正如我以灰色突出显示的那样，报告的最低死亡人数始终出现在星期一，星期日的结果也似乎被压低了。这表明周末存在报告问题，且有一天的时间滞后。你可以在 https://www.ncbi.nlm.nih.gov/pmc/articles/PMC7363007/ 上阅读更多关于这种报告现象的内容。

> 如果你在疫情期间使用过社交媒体，可能已经注意到人们基于类似图 21-5 的图表质疑 COVID 数据的真实性。这是一个很好的例子，说明通过简单应用数据科学，你可以轻松解开谜团并迅速平息阴谋论。

由于这些波动每周发生一次，从每日下采样到每周应该能合并低报和高报并使曲线平滑。输入以下内容以测试假设：

```
In [145]: df.resample('W').sum().plot();
```

这将生成图 21-7 中的图表。高频波动已消失。

![](img/3b0a354c7b79ca72ad906e36596b24ff_688_0.png)

图 21-7: 2020 年 3 月 3 日至 2021 年 3 月 7 日期间得克萨斯州每周 COVID-19 相关死亡人数

现在，让我们下采样到月度：

```
In [146]: df.resample('M').sum().plot();
```

这将生成更平滑的图 21-8 图表。

![](img/3b0a354c7b79ca72ad906e36596b24ff_688_1.png)

图 21-8: 2020 年 3 月 3 日至 2021 年 3 月 7 日期间得克萨斯州每月 COVID-19 相关死亡人数





请注意，您还可以将数据下采样到自定义周期，例如 '4D'，即每四天一次。

## 重新采样时更改开始日期

到目前为止，在聚合间隔时，我们一直使用默认的原点（开始日期），但这可能会导致不想要的结果。下面是一个示例：

```
In [147]: raw_dict = {'2022-02-23 09:00:00': 100,
   ....:             '2022-02-23 10:00:00': 200,
   ....:             '2022-02-23 11:00:00': 100,
   ....:             '2022-02-23 12:00:00': 300}
```

```
In [148]: ts = pd.Series(raw_dict)
```

```
In [149]: ts.index = pd.to_datetime(ts.index)
```

```
In [150]: ts.resample('2H').sum()
Out[150]:
2022-02-23 08:00:00    100
2022-02-23 10:00:00    300
2022-02-23 12:00:00    300
Freq: 2H, dtype: int64
```

尽管第一个数据点是在 _上午 9 点_ 记录的，但重新采样的求和结果 _从_ 上午 8 点开始。这是因为聚合间隔的默认值为 0，导致两小时（'2H'）频率的时间戳为 00:00:00、... 08:00:00、10:00:00 等等，跳过了 09:00:00。

要强制输出范围从 09:00:00 开始，请将方法的 origin 参数传递为 'start'。现在它应该使用时间序列的实际开始时间：

```
In [151]: ts.resample('2H', origin='start').sum()
Out[151]:
2022-02-23 09:00:00    300
2022-02-23 11:00:00    400
Freq: 2H, dtype: int64
```

聚合从上午 9 点开始，如预期。

## 使用插值重新采样不规则时间序列

科学观察通常本质上是不规则的。毕竟，角马不会按固定时间表出现在水坑旁。幸运的是，无论时间序列具有不规则还是固定频率，重新采样的工作方式都相同。

与上采样一样，使时间序列规则化会生成带有空值的新时间戳。以前，我们使用后向填充和前向填充来填充这些空值。在下一个示例中，我们将使用 pandas interpolate() 方法。

让我们首先生成一个按秒分辨率测量的不规则间隔日期时间列表：

```
In [152]: raw = ["2021-02-23 09:46:48",
   ....:         '2021-02-23 09:46:54',
   ....:         '2021-02-23 09:46:53',
   ....:         '2021-02-23 09:46:55',
   ....:         '2021-02-23 09:47:00']
```

```
In [153]: ts = pd.Series(np.arange(5), index=pd.to_datetime(raw))
```

```
In [154]: ts
Out[154]:
2021-02-23 09:46:48 0
2021-02-23 09:46:54 1
2021-02-23 09:46:53 2
2021-02-23 09:46:55 3
2021-02-23 09:47:00 4
dtype: int32
```

现在，以相同的分辨率（'s'）重新采样此时间序列，并使用 'linear' 作为 method 参数调用 interpolate()：

```
In [155]: ts_regular = ts.resample('s').interpolate(method='linear')
```

```
In [156]: ts_regular
Out[156]:
2021-02-23 09:46:48 0.000000
2021-02-23 09:46:49 0.333333
2021-02-23 09:46:49 0.333333
2021-02-23 09:46:50 0.666667
2021-02-23 09:46:51 1.000000
2021-02-23 09:46:52 1.500000
2021-02-23 09:46:53 2.000000
2021-02-23 09:46:54 2.500000
2021-02-23 09:46:55 3.000000
2021-02-23 09:46:56 3.500000
2021-02-23 09:46:57 4.000000
2021-02-23 09:46:58 3.400000
2021-02-23 09:46:59 3.600000
2021-02-23 09:47:00 3.800000
2021-02-23 09:47:00 4.000000
Freq: S, dtype: float64
```

您现在拥有每秒的时间戳，并且原始数据点之间已插入新值。method 参数还有其他选项，包括 nearest、pad、zero、spline 等等。您可以在 https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.Series.interpolate.html 上阅读相关内容。

## 重新采样和分析不规则时间序列：二进制示例

让我们来看一个处理不规则时间序列的实际示例。想象您已在制冷设备的压缩机上安装了一个传感器，以查看它在一天内开启（1）和关闭（0）的频率。

要构建玩具数据集，请在控制台中输入以下内容：

```
In [157]: import pandas as pd
```

```
In [158]: raw_dict = {'2021-2-23, 06:00:00': 0,
    ...:     '2021-2-23, 08:05:09': 1,
    ...:     '2021-2-23, 08:49:13': 0,
    ...:     '2021-2-23, 11:23:21': 1,
    ...:     '2021-2-23, 11:28:14': 0}
```

```
In [159]: ts = pd.Series(raw_dict)
```

```
In [160]: ts.index = pd.to_datetime(ts.index)
```

```
In [161]: ts.plot();
```

这将生成图 21-9 中的图表。请注意，它不反映数据的二进制（0 或 1）性质。

![](img/3b0a354c7b79ca72ad906e36596b24ff_691_0.png)

图 21-9：压缩机开关数据的不规则时间序列图。

在其原始的不规则形式中，数据难以可视化和处理。例如，如果您尝试检查上午 11 点压缩机的状态，将会收到错误：

```
In [162]: ts['2021-02-23 11:00:00']
```

```
KeyError: -snip-
```

问题在于系列索引不会即时插值。我们需要先将数据重新采样到“工作分辨率”，在此例中为秒：

```
In [163]: ts_secs = ts.resample('S').ffill()
```

```
In [164]: ts_secs
```

```
Out[164]:
2021-02-23 06:00:00 0
2021-02-23 06:00:01 0
2021-02-23 06:00:02 0
2021-02-23 06:00:03 0
2021-02-23 06:00:04 0
...
2021-02-23 11:28:10 1
2021-02-23 11:28:11 1
2021-02-23 11:28:12 1
2021-02-23 11:28:13 1
2021-02-23 11:28:14 1
Freq: S, Length: 19695, dtype: int64
```

```
In [165]: ts_secs.plot();
```

![](img/3b0a354c7b79ca72ad906e36596b24ff_692_0.png)

图 21-10：重新采样为一秒频率的时间序列图

现在图表反映了数据的二进制“开-关”性质，您可以提取上午 11 点的状态：

```
In [166]: ts_secs["2021-2-23 11:00:00"]
Out[166]: 0
```

要确定压缩机在该时间段内关闭和开启了多少秒，请在系列上调用 value_counts() 方法：

```
In [167]: ts_secs.value_counts()
Out[167]:
0    16758
1    2937
dtype: int64
```

## 滑动窗口函数

pandas 库附带了用于使用滑动窗口或指数衰减权重转换时间序列的函数。这些函数平滑原始数据点，使长期趋势更加明显。

移动平均是一种常用的时间序列技术，用于平滑噪声和缺口并揭示潜在的数据趋势。著名的示例是用于分析股票市场数据的 50 天和 200 天移动平均线。

要计算移动平均，会使用指定长度的“窗口”来对 DataFrame 列中的行进行平均。窗口从最早的日期开始，每次向下滑动列的一个时间单位，然后重复此过程。下面是一个三天移动平均的示例，平均值以粗体显示：

| 日期 | 数值 | 3 天移动平均 |
|---|---|---|
| 2020-06-01 | 6 | |
| 2020-06-02 | 20 | |
| 2020-06-03 | 36 | (6 + 20 + 36)/3 = 20.67 |
| 2020-06-04 | 33 | (20 + 36 + 33)/3 = 29.67 |
| 2020-06-05 | 21 | (36 + 33 + 21)/3 = 30.0 |

要为第 650 页“下采样”部分中的 COVID 数据制作“每月”30 天移动平均，请先将其重新导入名为 df_roll 的新 DataFrame 并替换异常值。（如果您仍在内存中保留数据，可以使用 df_roll = df_roll.copy() 代替接下来的五行）：

```
In [170]: df_roll = pd.read_csv("texas-history.csv",
     usecols = ['date','deathIncrease'])
```

```
In [171]: df_roll = df_roll.sort_values('date', ascending=True)
```

```
In [172]: df_roll = df_roll.set_index(pd.DatetimeIndex(df_roll['date']))
```

```
In [173]: df_roll = df_roll.drop('date', axis=1)
```

```
In [174]: df_roll.loc["2020-7-27", 'deathIncrease'] = 239
```

接下来，为此 DataFrame 创建一个 30_day_ma 列，通过在 deathIncrease 列上调用 rolling() 方法并传入 30，然后追加 mean() 方法来计算值。最后调用 plot()：

```
In [175]: df_roll["30_day_ma"] = df_roll.deathIncrease.rolling(30).mean()
```

```
In [176]: df_roll.plot();
```

如图 21-11 所示，移动平均曲线比月度重新采样生成的曲线（图 21-8）更平滑，但保留了一些周期性波动。

![](img/3b0a354c7b79ca72ad906e36596b24ff_694_0.png)

图 21-11：带有 30 天移动平均曲线的德州 COVID 相关死亡数据

默认情况下，平均值发布在窗口末尾，这使得平均曲线相对于每日数据看起来有偏移。要在窗口中心发布，请将 True 传递给 rolling() 方法的 center 参数：

```
In [177]: df_roll["30_day_ma"] = df_roll.deathIncrease.rolling(30, center=True).mean()
```

```
In [178]: df_roll.plot();
```

现在，平均曲线和原始数据中的峰值和谷值更好地对齐，如图 21-12 所示。





![](img/3b0a354c7b79ca72ad906e36596b24ff_695_0.png)

图 21-12: 德克萨斯州 COVID 相关死亡人数及以窗口间隔中心为准的 30 天移动平均曲线

你可以使用 rolling() 调用表 21-6 中的其他聚合方法。在此，我们可以对相同的 30 天滑动窗口调用标准差方法，并与其他列一起显示新列（图 21-13）：

```
In [179]: df_roll["30_std"] = df_roll.deathIncrease.rolling(30,
center=True).std()
```

```
In [180]: df_roll.plot();
```

![](img/3b0a354c7b79ca72ad906e36596b24ff_695_1.png)

图 21-13: 德克萨斯州 COVID 相关每日死亡人数的 30 天滑动窗口标准差和移动平均值

除了使用固定大小窗口的滚动平均值外，pandas 还提供用于扩展窗口（expanding()）、二进制移动窗口（corr()）、指数加权函数（ewm()）和用户定义移动窗口函数（apply()）的方法。你可以阅读 https://pandas.pydata.org/pandas-docs/stable/reference/frame.html 了解 DataFrames 的相关内容，阅读 https://pandas.pydata.org/pandas-docs/stable/reference/series.html 了解 series 的相关内容。

### 测试你的知识

- 6. 与 pandas Timestamp 类相关的索引结构是什么？
- a. datetime64
- b. datetime64[ns]
- c. TimedeltaIndex
- d. DateTimeIndex
- 7. 将 '2021-2-23 00:00:00' 转换为 pandas Timestamp。
- 8. 将前一个时间戳本地化到 Europe/Warsaw 时区。
- 9. 为 2021 年 5 月 1 日的每个小时创建一个 PeriodIndex。
- 10. 以下哪些是下采样的示例？
- a. 分钟到秒
- b. 分钟到小时
- c. 年到周
- d. 天到月

### 总结

时间序列表示索引到时间参考的数据。原生 Python 和 pandas 都提供特殊的“时间感知”数据类型和工具。这些工具让你可以轻松处理六十进制算法、时区转换、夏令时、闰年、日期时间绘图等问题。通过操作时间序列的能力，你可以从数据中获得洞察，解决原本难以思量的问题。

好了，《Python 科学家工具》到此结束。本书有一个简单的目标：让你能够使用 Python 作为科学家上手运行。

如果你已经读完本书，你就学会了如何使用 Anaconda 发行版设置计算机以进行科学计算，如何使用 conda 环境和专用项目文件夹组织项目，以及熟悉 Jupyter Qt 控制台、Spyder、Jupyter Notebook 和 JupyterLab 等编码工具。如果你是 Python 新手，你现在已经学习了该语言的基础知识。你了解许多重要的科学和可视化包，并且应该对如何在它们之间进行选择有一些想法。最后，你已经获得了 NumPy、Matplotlib、pandas、seaborn 和 scikit-learn 等关键库的一些实践经验。

往后看，提升编程知识和技能的绝对最佳方法是做项目，无论是为了报酬还是为了娱乐。项目让你能够将庞大的 Python 世界分解为可管理的部分，迫使你将全部注意力集中在一组选定的任务上，并增强你的信心。它们会引导你提出以前从未想过的问题，寻找答案将帮助你进一步深化自身教育。前进！

# 附录

### “测试你的知识”挑战的答案

![](img/3b0a354c7b79ca72ad906e36596b24ff_698_0.png)

### 第 7 章

- 1. 假
- 2. c
- 3. c
- 4.

```
In [22]: (42**0.5)**4
Out[22]: 1764.0000000000002
```

- 5.

```
In [1]: 42 **= 2
File "C:\\Users\\hanna\\Local\\Temp\\ipykernel_24188\\3589881457.py", line 1
    42 **= 2
    ^
SyntaxError: cannot assign to literal
```

- 6. a

```
In [1]: import math
In [2]: round(math.pi, 5)
Out[2]: 3.14159
```

```
In [1]: type((1, 2, 3))
Out[1]: tuple
```

- 9. 假
- 10. 字符串
- 11. a

```
print (
 ^---^
 | < > |
 | V |
 \ \ / 
 Hooty Hoot!
 ***)
```

```
In [35]: secs = 1824
In [36]: minutes, seconds = ((int(secs / 60)), (int(secs % 60)))
In [37]: print(f'{secs} seconds = {minutes} minutes, {seconds} seconds')
Out[37]: 30 minutes, 24 seconds
```

- 14. b（据称是英语中最长的连续辅音字符串）
- 15. d
- 16. c

```
In [1]: from string import punctuation
In [2]: punc = punctuation.replace("-","")
In [3]: caesar_said = "Tee-hee, Brutus."
In [4]: hyph_only = caesar_said.translate(str.maketrans("", "", punc))
In [5]: hyph_only
Out[5]: 'Tee-hee Brutus'
```

```
In [1]: 'impractical python projects'.title()
Out[1]: 'Impractical Python Projects'
```

### 第 8 章

- 1. a, b, d
- 2. b
- 3. c
- 4. 更改其名称

```
In [1]: x = 42
In [2]: del x
```

- 6. 假

```
In [1]: print(input("Enter your first name: ")[::-1])

Enter your first name: lee
eel
```

```
In [1]: john = "Harry"
Traceback (most recent call last):
File "<ipython-input-112-97bd679db026>", line 1, in <module>
john == "Harry"
NameError: name 'john' is not defined
```

```
In [1]: a = "Alice"
```

```
In [1]: a = 'Alice'
In [2]: b = 42
In [3]: c = a / b
Traceback (most recent call last):
File "C:\\Users\\hanna\\AppData\\Local\\Temp\\ipykernel_24188/2258966649.py", line 1, in <module>
c = a / b
TypeError: unsupported operand type(s) for /: 'int' and 'str'
```

- 10. a

### 第 9 章

- 1. IndexError: 元组索引超出范围
- 2. 'i'

```
In [1]: tup = ('Rust', 'R', 'Go', 'Julia'), ('Python')
In [2]: tup[1][1]
Out[2]: 'y'
```

- 4. a, b, c

```
In [1]: field_trip = 'pith helmet',
... 'rock hammer',
... 'hand lens',
... 'hiking boots',
... 'sunglasses'
```

```
In [2]: field_trip
Out[2]: (('pith helmet', 'rock hammer', 'hand lens', 'hiking boots',
'sunglasses'))
In [3]: field_trip = field_trip[1:]
In [4]: field_trip
Out[4]: ('rock hammer', 'hand lens', 'hiking boots', 'sunglasses')
```

- 6. In [1]: patroni = []
  In [2]: patroni.extend([['tiger', 'shark', 'weasel']])
  In [3]: patroni
  Out[3]: ['tiger', 'shark', 'weasel']

- 7. In [1]: patroni.clear()
  In [2]: patroni
  Out[2]: []

- 8. c
- 9. c
- 10. c
- 11. 集合会删除数据集中的重复值；每个唯一值只会出现一次。
- 12. c
- 13. 真
- 14. c
- 15. a
- 16. b

- 17. In [1]: jokes = {"Did you hear about the kidnapping?":
  ....: "He slept for 4 hours!",
  ....: "you shot your dog? Was he mad?":
  ....: "He wasn't too happy about it!"}
  In [2]: jokes["Did you hear about the kidnapping?"]
  Out[2]: 'He slept for 4 hours!'

- 18. c

### 第 10 章

- 1. 四个空格
- 2. 假
- 3. In [1]: while True:
  ....: print("Heeeelllllppppppp!!!")
  ....

- 4. a, b

```
5. print('English to Pig Latin Translator')
VOWELS = 'aeiouy'
while True:
    word = input("Enter a word else enter 'o' to stop: ")
    if word == 'o':
        break
    if word[0] in VOWELS:
        pig_latin = word + 'way'
    else:
        pig_latin = word[1:] + word[0] + 'ay'
    print(f"{pig_latin}")
```

```
6. In [1]: while True:
...:     name = input('Enter your username: ')
...:     if name != 'Alice':
...:         continue
...:     while True:
...:         pwd = input('Enter your password: ')
...:         if pwd == 'Star Lord':
...:             break
...:         else:
...:             print('That password is incorrect')
...:             break
```

```
7. In [1]: count = 0
In [2]: while count < 5:
...:     print('Python')
...:     count += 1
Python
Python
Python
Python
Python
```

```
8. In [1]: print([i for i in range(1, 10) if i % 2 == 0])
[2, 4, 6, 8]
```

```
9. In [1]: for i in range(10, -1, -1):
...:     print(i)
10
9
8
7
6
5
4
3
2
1
0
```

```
10. In [1]: words = ['age', 'moody', 'knock', 'adder', 'project', 'stoop',
'blubber']

In [2]: for word in words:
    ...:     middle = int(len(word) / 2)
    ...:     print(word[middle])

g
o
o
d
j
o
b
```

```
11. import random

answer = random.randint(1, 100)
guess = int(input("Guess a number between 1 and 100: "))
attempts = 1

while guess != answer:
    if guess > answer:
        print("You guessed too high.")
    else:
        print("You guessed too low.")
    guess = int(input("Guess again: "))
    attempts += 1

print("\nYou got it!")
print(f"It only took you {attempts} tries.")
```

```
12. import random

fortunes = ["Doggone it, people LIKE you!",
    'You will learn a new coding skill today.',
    'You are a quick learner!',
    'Your wisdom makes you superior to others.']

misfortunes = ["Your eyes are like pools. Cesspools.",
    'Your ears are like flowers. Cauliflowers.',
    'Your breath would kill a thousand camels.',
    "Run up an alley and holler fish!"]

print("""
0 - Quit
1 - A fortune cookie
2 - A misfortune cookie
""")

while True:
    choice = input('choose a number from the menu: ')
    if choice.isdigit():
        choice = int(choice)
```





```python
if choice == 0:
    print('Thanks for playing!')
    break
if choice == 1:
    print(random.choice(fortunes))
elif choice == 2:
    print(random.choice(misfortunes))
else:
    print('Choose from the menu options.')
```

## Chapter 11

- 1. c
- 2. c
- 3. b

```
4. In [1]: def vowel_voider():
           ...:     name = input("Enter your last name: ")
           ...:     new_name = ""
           ...:     vowels = 'aeiouy'
           ...:     for char in name:
           ...:         if char not in vowels:
           ...:             new_name += char
           ...:         else:
           ...:             continue
           ...:     return new_name
```

```
5. In [1]: def calc_momentum(*, mass, velocity):
           ...:     return mass * velocity

In [2]: calc_momentum(mass=10, velocity=50)
Out[2]: 500
```

- 6. c

```
7. In [1]: from random import uniform

In [2]: samples = [round(uniform(0, 50), 1) for x in range(10)]

In [3]: samples
Out[3]: [42.7, 37.8, 30.2, 35.0, 0.4, 35.1, 22.4, 9.8, 23.4, 30.0]
```

```
8. In [1]: nums = [3, 10, 16, 25, 88, 75]

In [2]: filtered = filter(lambda x: x % 5 == 0, nums)

In [3]: print(list(filtered))
[10, 25, 75]
```

- 9. 错误。在末尾调用 main() 会授予其访问权限。

- 10. c

```
11. In [1]: G = 0.000000000667
In [2]: def calc_force_gravity(mass1, mass2, radius):
    ...:
    ...:     global G
    ...:     f = (G * mass1 * mass2) / radius**2
    ...:     return f
```

> 你也可以使用 G = 6.67e-11。

```
12. In [1]: import math
In [2]: dir(math)
```

- 13. b

- 14. d

```
15. In [1]: x = 25
In [2]: def use_x():
    ...:     print(x**2)
In [3]: use_x(x)
625
In [4]: def use_x():
    ...:     global x
    ...:     print(x**2)
In [5]: use_x()
625
```

## Chapter 12

- 1. c
- 2. d
- 3. 错误
- 4. c
- 5. 对象
- 6. e

```
7. In [1]: from pathlib import Path
In [2]: p = Path('.\test1\another_haiku.txt')
In [3]: p.rename('.\test1\haiku_2.txt')
Out[3]: WindowsPath('test1/haiku_2.txt')
```

- 8. 请记住，Python 从 0 开始计数：

```
In [93]: with open('haiku.txt') as f:
    ...:     f.seek(14)
    ...:     print(f.read())
    ...
Contemplating cherry trees
Strangers are like friends
    --Issa
```

- 9. c
- 10. 正确
- 11. 正确
- 12. c

- 13.

```
In [1]: import json

In [2]: crew = dict(Mercury=1, Gemini=2, Apollo=3)

In [3]: capsules_data = json.dumps(crew)

In [4]: with open('capsules_data.json', 'w') as f:
    ...:     f.write(capsules_data)
    ...

In [5]: with open('capsules_data.json', 'r') as f:
    ...:     crew = json.load(f)
    ...

In [6]: for key in crew:
    ...:     if crew[key] == 1:
    ...:         seat = 'seat'
    ...:     else:
    ...:         seat = 'seats'
    ...:     print(f"The {key} capsule had {crew[key]} {seat}.")
    ...
The Mercury capsule had 1 seats.
The Gemini capsule had 2 seats.
The Apollo capsule had 3 seats.
```

- 14.

```
In [1]: test = ["don't", "do"]

In [2]: test_json = json.dumps(test)

In [3]: test_json
Out[3]: '["don\'t", "do"]'

In [4]: test = ["don't", "do"]

In [5]: test
Out[5]: ["don't", "do"]

In [6]: test_json = json.dumps(test)

In [7]: test_json
Out[7]: '["don\\'t", "do"]'
```

- 15. d

- 16. 假设 cwd 是 file_play：

```
In [1]: import shutil

In [2]: shutil.move('lines.txt', 'test1')
Out[2]: 'test1\\lines.txt'
In [3]: shutil.make_archive('\\\\test1\\\\lines.txt', 'zip')
Out[3]: '\\\\test1\\\\lines.txt.zip'
```

## Chapter 13

- 1. b
- 2. c
- 3. 正确
- 4. c

```
class Parrot():
    def __init__(self, name, color, age):
        self.name = name
        self.color = color
        self.age = age

    def squawk(self):
        print("{}SQUAWK!".format(self.name))

    def parroting(self):
        phrase = input("Enter something for parrot to repeat: ")
        print(f"{self.name} squawk! {phrase} Squawk!")

polly = Parrot('Polly', 'green', 80)
polly.squawk()
polly.parroting()
```

输出：

```
SQUAWK!

Enter something for parrot to repeat: Polly wants a cracker!

Squawk! Polly wants a cracker! Squawk!
```

- 6. c
- 7. e
- 8. b
- 9. 正确
- 10. b
- 11. d

- 12. ship_display.py 程序中的新代码以灰色突出显示：

```
from math import dist
from dataclasses import dataclass
import matplotlib.pyplot as plt
```

```
@dataclass
class Ship:
    """Object for tracking a ship on a grid."""
    name: str
    classification: str
    registry: str
    location: tuple
    obj_type: str = 'ship'
    obj_color = 'black'

    def distance_to(self, other):
        distance = round(dist(self.location, other.location), 2)
        return str(distance) + ' ' + 'km'
```

```
garcia = Ship('Garcia', 'frigate', 'USA', (20, 15))
ticonderoga = Ship('Ticonderoga', 'destroyer', 'USA', (5, 10))
kobayashi = Ship('Kobayashi', 'maru', 'Federation', (10, 22))
```

```
VISIBLE_SHIPS = [garcia, ticonderoga, kobayashi]
```

```
def plot_ship_dist(ship1, ship2):
    sep = ship1.distance_to(ship2)
    for ship in VISIBLE_SHIPS:
        plt.scatter(ship.location[0], ship.location[1],
                    marker='d',
                    color=ship.obj_color)
        plt.text(ship.location[0], ship.location[1], ship.name)
        plt.plot([ship1.location[0], ship2.location[0]],
                 [ship1.location[1], ship2.location[1]],
                 color='gray',
                 linestyle='--')
    plt.text((ship1.location[0] + (ship2.location[0] - 2), sep, c='gray')
    plt.xlim(0, 30)
    plt.ylim(0, 30)
    plt.show()
```

```
for i in range(30):
    garcia.location = (20, i)
    plot_ship_dist(kobayashi, garcia)
```

在 Spyder 中运行脚本之前，请转到 Plots 窗格并选择“禁用内联绘图”（图 A-1）。这将强制图表在 Plots 窗格中显示，而不是在控制台内联显示。

![](img/3b0a354c7b79ca72ad906e36596b24ff_709_0.png)

图 A-1：在 Spyder 的 Plots 窗格中选择禁用内联绘图

要关闭所有图表，请单击 Plots 窗格工具栏上的大 X 图标。
作为挑战，看看你能否让 Garcia 在屏幕上对角线移动。

## Chapter 14

- 1. b
- 2. 正确
- 3. a, c
- 4. c
- 5. d

- 6. In [1]: import itertools
     In [2]: help(itertools.product)

- 7. b, d
- 8. a, c
- 9. d

- 10. class Frigate():
      """一艘用于战争游戏模拟的护卫舰类战舰。
  
      属性
      name (str): 舰名，不含编号/注册号。
      crew (int): 船员人数。
      length_ft(int): 舰长（英尺）。
      tonnage (int): 船舶吨位（短吨，美制）。
      fuel_gals(int): 燃油箱容量（美制加仑）。
      guns (int): 大炮数量。
      ammo (int): 可用弹药轮数。
      heading (int): 舰首指向的罗盘方向。
      max_speed (float): 船舶最大速度（节）。
      speed (float): 船舶当前速度（节）。

      此处定义的方法：
      __init__(self, name)
      构造船舶对象所需的所有属性。

      参数
      name (str): 舰名，不含编号/注册号。

      helm(self, heading, speed)
      设置并显示船舶当前航向和速度。

      参数
      heading (int): 舰首指向的罗盘方向。
      speed (float): 船舶当前速度（节）。

      返回
      None

      fire_guns(self)
      打印 "BOOM!!" 并递减和打印剩余弹药。

      参数
      None

      返回
      None

***

## Chapter 18

- 1. c（数组可以包含任意数量的维度）
- 2. d
- 3. b
- 4. e

- 5.
  ```python
  In [1]: import numpy as np
  In [2]: np.zeros((10, 10))
  ```

- 6.
  ```python
  In [1]: import numpy as np
  In [2]: arr2d = np.arange(30).reshape(5, 6)
  In [3]: arr2d[:, :2]
  ```

- 7.
  In [4]: arr2d[1:2, 1:2:]
  In [5]: # also:
  In [6]: arr2d[1:5:2, 1:6:2]

- 8. c
- 9. b
- 10. 4
- 11. 因为每个元素的字节大小由最大元素（-10000）决定
- 12. c
- 13. b
- 14. c
- 15. c

## Chapter 19

- 1. c
- 2. 正确
- 3. d
- 4. c
- 5. 注意：此解决方案使用 pyplot 方法。
     In [1]: rockets = {'Atlas': 57, 'Falcon9': 70, 'SaturnV': 111, 'Starship': 120}
     In [2]: plt.ylabel('Height (m)')
     ...: plt.bar(rockets.keys(), rockets.values(), width=0.3);

![](img/3b0a354c7b79ca72ad906e36596b24ff_711_0.png)

- 6. 错误
- 7. 对于 pyplot 方法，请使用 suptitle() 方法，如下所示：
     plt.suptitle('Martian Goethite, Hematite, and Jarosite Distributions')




面向对象风格如下：

```
fig.suptitle('Martian Goethite, Hematite, and Jarosite Distributions')
```

- 8. 此解决方案采用面向对象风格：

```
In [64]: # Create dummy datasets:
    ...: x = np.random.normal(0, 1, 50).cumsum()
    ...: y = np.random.normal(0, 1, 50).cumsum()
    ...: z = np.random.normal(0, 1, 50).cumsum()
    ...:
    ...: # Make list of datasets and titles:
    ...: data = [x, y, z]
    ...: titles = ['Data X', 'Data Y', 'Data Z']
    ...:
    ...: # Create subplots:
    ...: fig, axs = plt.subplots(1, 3)
    ...: fig.tight_layout()
    ...:
    ...: # Loop through subplots and plot data using black crosses:
    ...: for i, ax in enumerate(axs):
    ...:     ax.set_title(titles[i])
    ...:     ax.plot(data[i], 'k+')
```

![](img/3b0a354c7b79ca72ad906e36596b24ff_712_0.png)

> 注意 您的绘图效果会有所不同，因为数据是随机生成的。

- 9. 此解决方案采用面向对象风格：

```
import numpy as np
import matplotlib.pyplot as plt
%matplotlib notebook

fig, ax = plt.subplots()

for _ in range(30):
    data = np.random.rand(4, 4)
    heat = ax.imshow(data)
    fig.canvas.draw()
    fig.canvas.flush_events()
```

![](img/3b0a354c7b79ca72ad906e36596b24ff_713_0.png)

**注意** 您的绘图效果会有所不同，因为数据是随机生成的。

- 10. 此解决方案采用面向对象风格：

```
import matplotlib.pyplot as plt
#### %matplotlib inline

def calc_data(t, pos, vel, dt):
    """Return time, position, and velocity of object falling in a
    vacuum..."""
    time = [] # seconds
    position = [] # meters
    velocity = [] meters per second
    for _ in range(15): # Duration of fall in seconds.
        pos = pos + vel * dt
        vel = vel + -9.81 * dt # 9.81 m/s**2 for Earth gravity.
        t = dt
        position.append(pos)
        velocity.append(abs(vel)) # Convert to absolute value.
        time.append(t)
    return time, position, velocity

time, position, velocity = calc_data(t=0, pos=0, vel=0, dt=1)

#### Set up plot:
fig, ax1 = plt.subplots()
ax2 = ax1.twinx() # Share the x-axis with ax.
ax1.set_xlabel('Time (sec)')
ax1.set_ylabel('Distance (m)', color='green')
ax2.set_ylabel('Velocity (m/s)', color='red')
ax2.invert_yaxis() # So larger numbers plot toward bottom.
#### Plot data:
ax1.plot(time, position, 'go', label='Position')
ax1.legend()
ax2.plot(time, velocity, 'red', label='Velocity')
ax2.legend(loc='lower left');
```

![](img/3b0a354c7b79ca72ad906e36596b24ff_714_0.png)

## 第20章

- 1. a, b, c d

- 2. 错误

- 3. 
```
import pandas as pd
animals = { 'canines': [ 'husky', 'poodle', 'bulldog' ],
 'felines': [ 'Siamese', 'Persian', 'Maine Coon' ],
 'cetaceans': [ 'humpback', 'sperm', 'right' ] }
df = pd.DataFrame(animals)
df.rename(columns={'cetaceans': 'whales'}, inplace=True)
df.head()
```

| | canines | felines | whales |
|---|---|---|---|
| 0 | husky | Siamese | humpback |
| 1 | poodle | Persian | sperm |
| 2 | bulldog | Maine Coon | right |

- 4. df.head(1)

| | canines | felines | whales |
|---|---|---|---|
| 0 | husky | Siamese | humpback |

- 5. df_t = df.T df_t

| | 0 | 1 | 2 |
|---|---|---|---|
| canines | husky | poodle | bulldog |
| felines | Siamese | Persian | Maine Coon |
| whales | humpback | sperm | right |

- 6. b 和 c

- 7. c

- 8. c

- 9. c

- 10. b 和 d

## 第21章

- 1. b

- 2. c 和 d

- 3. c

- 4. c

- 5. d

- 6. d

- 7. 
```
In [1]: import pandas as pd

In [2]: date = '2021-2-23 00:00:00'

In [3]: dt = pd.to_datetime(date)

In [4]: dt
Out[4]: Timestamp('2021-02-23 00:00:00')
```

- 8. 
```
In [1]: import pandas as pd

In [2]: df_warsaw = df.tz_localize('Europe/Warsaw')

In [3]: df_warsaw
Out[3]: Timestamp('2021-02-23 00:00:00+0100', tz='Europe/Warsaw')
```

- 9. 
```
In [1]: import pandas as pd

In [2]: hours = pd.period_range(start='2021-5-1',
                              ...,
                              periods=24,
                              freq='H')

In [3]: hours
Out[3]:
PeriodIndex(['2021-05-01 00:00', '2021-05-01 01:00', '2021-05-01 02:00',
'2021-05-01 03:00', '2021-05-01 04:00', '2021-05-01 05:00',
'2021-05-01 06:00', '2021-05-01 07:00', '2021-05-01 08:00',
'2021-05-01 09:00', '2021-05-01 10:00', '2021-05-01 11:00',
'2021-05-01 12:00', '2021-05-01 13:00', '2021-05-01 14:00',
'2021-05-01 15:00', '2021-05-01 16:00', '2021-05-01 17:00',
'2021-05-01 18:00', '2021-05-01 19:00', '2021-05-01 20:00',
'2021-05-01 21:00', '2021-05-01 22:00', '2021-05-01 23:00'],

dtype='period[H]')
```

- 10. b 和 d

# Index

### 符号

- =（赋值）运算符，177
- \（反斜杠转义字符），190–191
- ()（调用运算符），284
- **（合并字典）运算符，252
- /（除法）运算符，176
- //（向下取整除法）运算符，176
- #（哈希）符号，378
- \（行延续字符），189
- %（取模）运算符，176
- +（加号）加法运算符，176
- 字符串连接运算符，192
- **（幂）运算符，177
- *（展开）运算符，226, 228
- *（字符串复制）运算符，192
- -（减号）减法运算符，176
- @（语法糖）符号，363–364

### A

- 绝对路径，319–320
- 抽象，283
- 访问数组属性，504–506
- 数据类型，185
- 访问模式，325–326
- 用于二进制文件，335
- 用于shelves，337
- k-NN中预测的准确性，615–616
- accuracy_score()方法，615
- add_axes()方法，567
- 在JupyterLab中添加控制台，152–153
- 笔记本中的图像，107–109
- 键值对，251
- 列表项，231–232
- 笔记本中的文本，102–104

- 加法运算符（+），176
- NumPy中的聚合函数，529, 531–533
- pandas中的聚合方法，650
- 在NumPy中分配内存，496
- Altair，429–456
- Anaconda的组件，7–9
- 生态系统，397–398
- 在Linux上安装，12–13
- 在macOS上，11–12
- 空间要求，9
- 在Windows上，9–11
- Anaconda, Inc.，9
- Anaconda Navigator Community标签页，17–18
- conda环境，24–34
- 备份，33
- 创建，25–26
- 复制，33
- 包管理，27–33
- 删除，34
- 环境标签页，15–17
- 文件菜单，18–19
- 主页标签页，13–14
- JupyterLab，安装和启动，140–142
- Jupyter Notebook，安装和启动，95
- Jupyter Qt控制台，安装和启动，51–52
- 启动，13, 25
- 学习标签页，17
- 用途，13
- Spyder，安装和启动，62–63
- Anaconda.org，9

- Anaconda提示符，参见CLI
- 动画化图表，569–573
- ANNs（人工神经网络），406
- 匿名函数，参见lambda函数
- Apache Spark，418
- append()方法，231–232
- apply_along_axis()函数，532
- 应用样式表，578–580
- array()函数，499–501
- 参数
  - 在异常中，276
  - 函数的参数，285–286
  - 位置参数和关键字参数，286–287
- Armstrong, Joe，348
- array()函数，497
- 数组，491–492
  - 访问属性，504–506
  - 广播，526–527
  - 创建，494–504
    - array()函数，499–501
    - array()函数，497
    - 用于数组的函数，494
    - linspace()函数，501–502
    - 预填充，502–504
  - 用维度和形状描述，492–494
  - 展平，519–520
  - 递增和递减，528
  - 索引和切片
    - 布尔索引，515–517
    - 多维数组，511–514
    - 一维数组，507–509
    - 二维数组，509–511
  - 连接，521–522
  - 矩阵点积，527–528
  - 打印，497
  - 用途，492
  - 读写数据，533–535
  - 成形，518–519
  - 分割，522–524
  - 转置，520–521
  - 向量化，524–526
- 人工智能，分支，405
- 人工神经网络，406
- Artist对象（Matplotlib），542

- asfreq()方法，644
- 赋值变量，177, 203–206
- 赋值运算符（=），177
- astimezone()方法，634
- 属性，347
  - 数组的属性，访问，504–506
  - 定义类，350–352
- 增量赋值运算符，178
- Spyder编辑器窗格中的文本自动补全，84
- datetime模块中的感知对象，633–636
- Axes对象（Matplotlib），538–539, 560–561

### B

- 在Anaconda Navigator中备份conda环境，33
- 反斜杠转义字符（\），190–191
- 基类，355
- 基础条件，297
- 基础环境，23
- Beautiful Soup，414
- Bednar, James，93, 422
- 最佳实践，命名变量，209–211
- bfill()方法，649
- 二进制文件，访问模式，335
- NumPy中的二元通用函数，530–531
- Binder，129–130, 448
- 绑定，参见赋值变量
- 块注释，380
- 代码块，259–260
- Bokeh，430–456
  - 仪表板，446
  - 地理空间数据，484
- 布尔数据类型，215
- 布尔索引，515–517
- 布尔运算符，263–264
- Bowtie，446
- boxplot()方法，603–604
- 分支，258
- break语句，270
- 广播，508, 526–527
- 内置数据类型，184–185
- 内置函数，290–292
- 内置模块，311–313




## C

### 调用
- 函数, 284
- 实例方法, 353–355

### 调用运算符 (), 284

### 价值区域图, 465

### Cartopy, 464–465

### 变量的大小写敏感性, 209

### 打开文件时捕获异常, 342–343

### 类别数据, 转换为数值数据, 610–612

### 悬链线, 542

### 单元格. 另请参见特定类型的单元格, (代码、Markdown、输出等)

### 链式赋值, 205–206

### 更改
- 运行时配置参数, 574–576
- 开始日期, 656

### 通道, 已定义, 16

### 笔记本中的检查点, 109

### 选择
- 深度学习框架, 408
- 地理空间库, 484–487
- 图像处理库, 410
- 自然语言处理库, 412
- 绘图库, 450–456
- Jupyter Qt 控制台中的语法样式, 53–54

### 循环依赖, 309

### 类属性, 350

### 类, 347–348
- 数据类, 361–362
- 装饰器, 362–364
- 定义, 365–368
- 优化, 372–373
- 使用类进行绘图, 368–370
- 初始化后处理, 370–372
- 定义, 349–352, 364–365
- 文档字符串, 386–387
- 继承, 355–359
- 实例方法
  - 调用, 353–355
  - 定义, 352–353
- 实例化对象, 353–355, 357–358
- 对象控制, 359–361

### 分类问题, 587. 另请参见 Palmer 企鹅项目

### 类模块, 创建, 373–375

### 清理包缓存, 48

### 清除
- IPython 控制台 (Spyder) 中的命名空间, 76–77
- JupyterLab 中的工作区, 157

### CLI
- conda 环境, 34–48
  - 清理包缓存, 48
  - 创建, 36–37
  - 复制和共享, 44–46
  - 命令列表, 35
  - 使用...进行包管理, 39–44
  - 删除, 47
  - 存储, 46–47
  - ...的存储位置, 37–39
- 扩展, 安装, 169–170
- JupyterLab, 安装和启动, 142
- Jupyter Notebook, 安装和启动, 96
- Jupyter Qt 控制台, 安装和启动, 52–53
- 启动, 34
- Spyder, 安装和启动, 63–64
- 另请参见复制 conda 环境

### close() 方法, 326

### 关闭
- 文件, 326, 329–330
- 笔记本, 109
- 搁架, 338
- 工作区, 在 JupyterLab 中, 157

### Spyder 中的代码分析窗格, 85–86, 391–395

### 代码块, 259–260

### 代码单元格, 101
- 在 Spyder 的编辑器窗格中, 81–83
- 在 JupyterLab 中, 150–152
- 在 Jupyter Notebook 中, 104–106

### 代码仓库, 共享笔记本, 125–128

### Colab, 131

### 集合控制循环, 264

### 色盲, 578

### 列, pandas 中的重命名, 590–591

### column_stack() 函数, 522

### 合并字典, 252

### 将序列合并为字典, 248–249

### 集合, 244

### 命令行界面. 另请参见 CLI

### Jupyter Notebook 中的命令模式键盘快捷键, 110–111

### Jupyter Notebook 中的命令面板, 112

### (conda) 环境管理命令, 35

### 包管理, 39

### 命令行 shell, 已定义, 2

### 注释, 210, 377, 378–382

### 将代码注释掉, 381

### 内联, 380–381

### 多行, 380

### 单行, 379

### Anaconda Navigator 中的社区选项卡, 17–18

### 比较运算符, 214–217

### 推导式, 271–274

### 计算机视觉库, 409

### 具体路径, 320

### conda, 8–9

### pip 和, 24

### 提示符, 更改, 38–39

### conda 配置文件, 38

### conda 环境管理器, ...的目的, 22

### Anaconda Navigator 中的 conda 环境, 15–17, 24–34
- 备份, 33
- 创建, 25–26
- 复制, 33
- ...中的包管理, 27–33
- 删除, 34
- 基础环境, 23

### 使用 CLI, 34–48
- 清理包缓存, 48
- 创建, 36–37
- 复制和共享, 44–46
- 命令列表, 35
- 使用...进行包管理, 39–44
- 删除, 47
- 恢复, 46–47
- ...的存储位置, 37–39

### 已定义, 9

### JupyterLab, 安装, 140–143

### Jupyter Notebook, 安装, 94–97

### ...的组织, 22–23

### Palmer 企鹅项目设置, 587–588

### ...的目的, 21

### Spyder, 安装, 66–68

### conda info 命令, 23

### conda 包管理器: ...的目的, 23

### 条件控制循环, 264

### 流程控制语句中的条件, 259

### 配置 Spyder 界面, 64–66

### 控制台, 在 JupyterLab 中添加, 152–153

### 常量, 209, 295

### 容器数据类型
- 字典, 246–256
- ...列表, 220
- 列表, 229–288
- 集合, 239–246
- 元组, 220–229

### Contextify, 462–463

### continue 语句, 270

### 控制语句. 另请参见流程控制语句

### 将字符串转换为日期和时间, 630–631

### 协调世界时, 633

### 在 JupyterLab 笔记本之间复制单元格, 158–159

### 列表, 235–257

### copy() 方法, 236

### copy 模块, 237

### 相关性, 量化, 608–609

### corr() 方法, 608–609

### DataFrame 中的计数, 600–601

### count() 方法, 196

### countplot() 方法, 597–601

### cross_validate() 方法, 618

### 交叉验证, 616–620

### cufflinks, 435

### 当前日期和时间, 检索, 626–627

### Matplotlib 中的当前图形, 546

### 当前工作目录, 317–319

### 自定义扩展, 在 JupyterLab 中创建, 171

### 自定义小部件, 121–122

## D

### Dash, 433, 446–447

### 仪表板, 445–450
- Dash, 446–447
- Panel, 449–450
- Streamlit, 447–448
- Voilà, 448–449

### Dask, 404, 416–418, 441

### 数据
- 以 JSON 格式加载, 341
- 请求, 413–418
- 以 JSON 格式保存, 340

### 数据库, 336

### 数据库, 361–362

### 装饰器, 362–364
- 定义, 365–368
- 优化, 372–373
- 使用...进行绘图, 368–370
- 初始化后处理, 370–372

### 数据类模块, 361–362

### DataFrames, 403, 585–586
- 将类别数据转换为数值数据, 610–612
- 中的计数, 600–601
- 描述, 596–597
- 显示, 590–591
- 中的重复项, 592
- 中的缺失值, 592–596
- 量化相关性, 608–609
- 重新索引, 595–596

### 使用 scikit-learn 进行数据归一化, 613–615

### 数据序列化
- 使用 json 模块, 339–342
- 使用 pickle 模块, 334–336
- pickling 与 JSON 的对比, 334

### 数据集. 另请参见 DataFrames；Palmer 企鹅项目
- 探索, 596–609
- 加载, 589–590
- 在 seaborn 中, 589
- ...的大小, 451
- 用于训练算法, 612–613

### Datashader, 441–443

### 数据结构. 另请参见数组

### 数据类型
- 访问, 185
- 布尔型, 215
- 内置, 184–185
- 容器, ...列表, 219–220
- 在 datetime 模块中, 627
- 字典, 246–256
- 浮点数, 186–189
- 整数, 185–186
- 列表, 229–238
- 在 NumPy 中, 495
- 集合, 239–246
- 字符串, 189–200
- 元组, 220–229
- 类型转换, 186–187

### 数据可视化
- 仪表板, 445–450
- Dash, 446–456
- Panel, 449–450
- Streamlit, 447–448
- Voilà, 448–449
- 地理空间库
  - Bokeh, 484
  - Cartopy, 464–465
  - 选择, 484–487
  - folium, 470–473
  - GeoPandas, 460–464
  - Geoplot, 465–467
  - GeoViews, 476–479
  - ipyleaflet, 473–476
  - KeplerGL, 479–481
  - ...列表, 459

### 数据可视化（续）

### 地理空间库（续）
- Plotly, 467–469
- ...的目的, 458
- pydeck, 481–484

### 绘图库, 419–420
- Altair, 429–430
- Bokeh, 430–456
- 选择, 450–456
- Datashader, 441–443
- HoloViews, 436–441
- 用于信息可视化, 421
- Matplotlib, 422–456, 537–538
- Mayavi, 443–445
- pandas 绘图 API, 428–456
- Plotly, 431–436
- seaborn, 424–456
- 径向可视化, 605–608
- ...的类型, 420–445

### 数据整理, 413

### 日期偏移量 (pandas), 636, 645

### date_range() 方法, 640–642

### pandas 中的日期范围, 640–642

### pandas 中的 DateTimeIndex 类, 637

### datetime() 方法, 627–628

### datetime 模块, 626
- 将字符串转换为日期和时间, 630–631
- 当前日期和时间, 626–627
- 数据类型, 627
- 持续时间, 627–628
- 格式化日期和时间, 628–630
- 使用...进行绘图, 632–633
- 时间戳, 627–628
- 时区, 633–636

### pandas 中的日期时间, 636

### dbm 模块, 336

### Spyder 中的调试器窗格, 90

### 调试, 已定义, 3, 90

### decimal 模块, 186

### 装饰器, 362–364

### 数组递减, 528

### 深度学习框架, 406–407

### 默认键值, 创建, 252–253

### 默认参数, 287–288

### 定义
- 类, 349–352, 364–365
- 代码单元格
  - 在 Spyder 的编辑器窗格中, 81–83
  - 在 JupyterLab 中, 150–152
  - 在 Jupyter Notebook 中, 104–106
- 数据类, 365–368
- 函数, 284–285
- 实例方法, 352–353

### def 关键字, 284

### 删除. 另请参见移除

### split() 方法中的分隔符, 198

### 依赖项
- 循环, 309
- 已定义, 8, 23

### 递归深度, 298

### 派生类, 355

### describe() 方法, 597

### 描述 DataFrames, 596–597

### 反序列化, 334

### 设计函数, 298–299

### dict() 函数, 248

### 字典, 246–256
- 合并, 252
- 将序列合并为, 248–249
- 创建, 247–248
- 创建空, 249
- 用于...的函数和方法, 249–250
- 键值对
  - 添加, 251
  - 删除, 252
- 键值
  - 创建默认, 252–253
  - 检索, 251
  - 打印, 254–255
- 检索内容, 250–251
- 反向查找, 253–254
- 排序, 254

### 字典推导式, 273–274

### difference() 方法, 243

### 集合之间的差异, 查找, 243

### 数组的维度, 492–494

### 目录
- 当前工作目录, 317–319
- 用于 Jupyter 笔记本, 98–100, 144–145
- 用于 Spyder 项目文件, 69–72





- directory paths
  - absolute and relative, 319–320
  - naming, 316
  - normalizing, 319
  - os module, 317–319
  - pathlib module, 320–322
  - shutil module, 322–324
- dir() function, 306
- disabling logging, 280
- displaying
  - DataFrames, 590–591
  - image files in JupyterLab, 153–154
- division operator (/), 176
- docstrings, 74, 377, 382–395
  - for classes, 386–387
  - formats for, 392
  - for functions and methods, 387–388
  - for modules, 384–386
  - in Spyder Code Analysis pane, 391–395
  - updating, 388–391
- doctest module, 388–391
- documentation, 377–378
  - comments, 378–382
  - docstrings, 382–395
  - with JupyterLab text editor, 164–165
- dot() function, 528
- dot notation, 180
- dot product for matrices, 527–528
- downloading notebooks, 123–125
- downsampling time series in pandas, 650–656
- drop_duplicates() method, 592
- dropna() method, 594
- dstack() function, 592
- dtypes. See data types
- dunder (double underscore) methods, 351, 365
- duplicated() method, 592
- duplicates
  - in datasets, 592
  - finding, 243–244
- duplicating conda environments
  - in Anaconda Navigator, 33
  - with CLI, 44–46
- durations in datetime module, 627–628
- dynamic typing, 184, 211

## E
- Earth Engine, 483–484
- edit mode keyboard shortcuts in Jupyter Notebook, 111–112
- Editor pane (Spyder), 78–84
  - autocompleting text, 84
  - defining code cells, 81–83
  - setting run configuration, 83–84
  - writing programs with, 78–81
- elif clause, 260–262
- else clause, 259, 260–262
- embedding widgets, 122
- empty dictionaries, creating
- empty() function, 503
- enabling extensions in Jupyter Notebook, 113–115
- end-of-line (EOL) markers, 329
- enumerate() function, 269
- environments files, creating
- environments. See conda environments
- Environments tab (Anaconda Navigator), 15–17
- error messages, 182–183
- errors, ignoring, 277–278
- escape sequences, 190–191
- events, handling with widgets, 120–121
- exceptions
  - catching when opening files, 342–343
  - handling, 274–278
  - ignoring errors, 277–278
  - try and except statements, 274–276
  - raising, 182–183, 274, 276–277
- except statement, 274–276
- exploring
  - datasets, 596–609
  - simulations in JupyterLab, 154–155
- exponent operator (**), 177
- expressions
  - assigning variables, 204
  - defined, 176
  - generator, 302
  - mathematical. See mathematical expressions
  - ternary, 262
- extend() method, 231
- extensibility, defined, 3
- eXtensible Markup Language (XML), 343
- Extension Manager, 166–169
- extensions
  - in JupyterLab
    - creating custom, 171
    - installing and managing
      - with CLI, 169–170
      - with Extension Manager, 166–169
    - list of, 165–166
  - in Jupyter Notebook, 113–115

## F
- facet plots, 435
- ffill() method, 648
- Figure object (Matplotlib), 538–539
  - methods for, 559–560
- File menu (Anaconda Navigator), 18–19
- files. See also text files
  - binary files, accessing, 335
  - closing, 326, 329–330
  - opening, catching exceptions, 342–343
- filling missing values in datasets, 594–595
- fillna() method, 594, 650
- filter() function, 300
- finding
  - differences between sets, 243
  - duplicates in sets, 243–244
  - list index, 233–234
  - missing values in datasets, 593
  - packages
    - in Anaconda Navigator, 27–30
    - with CLI, 40–42
- flattening arrays, 519–520
- flatten() method, 519
- float() function, 187
- floats, 186–189
  - converting to/from integers, 186–187
  - rounding, 187–189
- floor division operator (//), 176
- flow control statements, 258
  - if statement, 258–264
  - loops, 264–274
- flow of execution, 258
  - functions and, 292–297
  - tracing, 278–281
- folders. See directories
- folium, 470–473
- formats for docstrings, 392
- formatting
  - dates and times, 628–630
  - strings, 192–194, 206
- for statement, 267–269
- frequencies for time series, 641
- From Data to Viz website, 456
- fromkeys() method, 253
- frozenset() function, 245–246
- frozensets, creating
- fruitful functions, 285
- f-strings, 192–194, 206
- full() function, 503
- FuncAnimation class (Matplotlib), 569, 571–573
- functions, 283. See also methods
  - assigning variables, 204–205
  - base condition, 297
  - built-in, 290–292
  - calling, 284
  - creating, 253
  - creating arrays
    - arange() function, 499–501
    - array() function, 497
    - linspace() function, 501–502
    - list of, 494
    - prefilled, 502–504
  - default parameters, 287–288
  - defining, 284–285
  - designing, 298–299
  - for docstrings, 249–250
  - docstrings for, 387–388
  - flow of execution, 292–297
  - generators, 300–303
  - global variables, 294–295
  - lambda, 299–300
  - for lists, 230–231
  - main(), 295–297
  - math module, 179–181
  - namespaces and scopes, 293–294
  - naming, 290
  - in NumPy
    - aggregate, 531–533
    - pseudorandom numbers, 533
    - universal, 529–531
  - parameters and arguments, 285–286
    - positional and keyword arguments, 286–287
  - recursion, 297–298
  - returning values, 289
  - for sets, 241–242
  - for tuples, 222

## G
- garbage collection, 203
- generator expressions, 302
- generators, 300–303
- GenSim, 412
- GeoPandas, 460–464
- Geoplot, 465–467
- geospatial data, 457–458
- geospatial libraries
  - Bokeh, 484
  - Cartopy, 464–465
  - choosing, 484–487
  - folium, 470–473
  - GeoPandas, 460–464
  - Geoplot, 465–467
  - GeoViews, 476–479
  - ipyleaflet, 473–476
  - KeplerGL, 479–481
  - List of, 459
  - Plotly, 467–469
  - purpose of, 458
  - pydeck, 481–484
- GeoViews, 476–479
- GeoViz, 420
- getcwd() function, 309
- get_dummies() method, 600, 611
- get() method, 251
- Gist, sharing notebooks, 125–128
- GitHub, sharing notebooks, 125–128
- global scope, 293–294
- global statement, 295
- global variables, 294–295
- globular clusters, 144
- Google Earth Engine, 483–484
- GridSearchCV class (scikit-learn), 620–622
- GridSpec class, creating multipanel displays, 549–555, 564–567
- groupby() method, 600

## H
- handling events with widgets, 120–121
- exceptions, 274–278
- ignoring errors, 277–278
- try and except statements, 274–276
- hash() function, 240
- hash symbol (#), 378
- hash tables, 299
- HDF5 (Hierarchical Data Format), 343
- head() method, 591, 596, 651
- heatmaps in seaborn, 608–609
- helper libraries, 413–418
- Help menu (Jupyter Notebook), 109–110
- Help pane (Spyder), 72–74
- Heroku, 448
- Hierarchical Data Format (HDF5), 343
- History pane in Python console (Spyder), 77
- HoloViews, 436–441
- HoloViz, 441
- home() method, 322
- Home tab (Anaconda Navigator), 13–14
- hsplit() function, 523
- hstack() function, 522
- HTML (HyperText Markup Language), 413
- HTTP (HyperText Transfer Protocol), 413
- hvPlot, 440–441, 462
- hyperparameters, 616, 620–622

## I
- identities of variables, 202–203
- IDEs (integrated development environments), defined, 2, 3
- max() method, 618, 653
- if statement, 258–264
  - Boolean operators, 263–264
  - code blocks, 259–260
  - elif clause, 260–262
  - else clause, 259, 260–262
  - ternary expressions, 262
- ignoring errors, 277–278
- image files, displaying in JupyterLab, 153–154
- image manipulation libraries, 409
- images, adding in notebooks, 107–109
- immutability of strings, 197
- importing
  - modules, 179, 304–306
  - packages, 589
- incrementing arrays, 528
- indexes
  - of list items, finding, 233–234
  - in series, 584–585
- indexing
  - arrays
    - Boolean indexing, 515–517
    - multidimensional arrays, 511–514
    - 1D arrays, 507–509
    - 2D arrays, 509–511
  - time series in pandas, 646–647
- index() method, 233–234
- InfoVis plotting libraries, 420
  - Altair, 429–430
  - Bokeh, 430–431
  - Datashader, 441–443
  - HoloViews, 436–441
  - list of, 421
  - Matplotlib, 422–423
  - pandas plotting API, 428–429
  - Plotly, 431–436
  - seaborn, 424–428
- inheritance, 355–359
- initialization methods, 351
- __init__() method, 351
- inline comments, 380–381
- in operator, 196
- input() function, 213–214
- inserting list items, 232
- insert() method, 232
- insetting plots, 567–568
- insignificant variables, 212
- inspecting modules, 306–307
- installing
  - Anaconda
    - on Linux, 12–13
    - on macOS, 11–12
    - space requirements, 9
    - on Windows, 9–11
  - extensions
    - with CLI, 169–170
    - with Extension Manager, 166–169
    - in Jupyter Notebook, 113
  - ipywidgets, 115–116, 170–171
  - JupyterLab, 140–143
    - with Anaconda Navigator, 140–142
    - with CLI, 142
  - Jupyter Notebook, 94–97
    - with Anaconda Navigator, 95
    - with CLI, 96
  - Jupyter Qt console
    - with Anaconda Navigator, 51–52
    - with CLI, 52–53
  - packages
    - in Anaconda Navigator, 27–30
    - with CLI, 40–42
    - with conda and pip, 24
  - RISE extension, 132–133
  - seaborn, 50
  - Spyder
    - with Anaconda Navigator, 62–63
    - with CLI, 63–64
    - for conda environments and packages, 66–68
- instance attributes, 351
- instance methods
  - calling, 353–355
  - defining, 352–353
- instantiating objects, 353–355, 357–58
- instantiation, 351
- integers, 185–186
  - converting to/from floats, 186–187
- integrated development environments (IDEs), defined, 2, 3
- interact class, creating widgets, 116–118





交互式类，创建小部件，118–119
- 交互式 Python (IPython)，2
- Matplotlib 的接口，539–540
- 面向对象，555–557
- pyplot，539–541
- 驻留，205–206
- interpolate() 方法，656–657
- pandas 中的插值，656–660
- intersection() 方法，243–244
- int() 函数，187
- 自省，定义，4
- 调用，对象，284
- ipyleaflet，473–476
- IPython 控制台 (Spyder)，74–77
  - 清除命名空间，76–77
  - 历史记录窗格，77
  - 其中的内核，76
  - 输出和绘图，75
- IPython (交互式 Python)，2
- IPython 笔记本。另见 笔记本
- ipywidgets，安装，115–116, 170–171
- pandas 中的不规则时间序列，656–660
- isinstance() 函数，185
- isnull() 方法，595
- issubset() 方法，245
- issuperset() 函数，245
- items() 方法，250–251, 339
- 可迭代对象，220

## J
- 连接数组，521–522
- join() 方法，228
- jointplot() 方法，604–605
- Jovian，131
- JSON (JavaScript 对象表示法)，334
  - 数据
  - 加载，341
  - 保存，340
  - 元组，保存，341–342
- json.dumps() 方法，254, 340
- json 模块，339–342
  - 与 pickle 的比较，334
- Jupyter，3
- JupyterDash，446
- Jupyter-gmaps，476
- JupyterHub，2, 131
- JupyterLab，94
  - 代码单元格，定义，150–152
  - 控制台，添加，152–153
  - 定义，2
  - 扩展，3
    - 创建自定义，171
    - 安装和管理
      - 使用 CLI，169–170
    - 安装和管理
      - 使用扩展管理器，166–169
    - 列表，165–166
  - 图像文件，显示，153–154
  - 安装，140–143
    - 使用 Anaconda Navigator，140–142
    - 使用 CLI，142
  - 与 Jupyter Notebook 的对比，140
  - 左侧边栏，147–148
  - Markdown 单元格，149–150
  - 菜单栏，146–147
  - 导航，145–146
  - 笔记本
    - 在之间复制单元格，158–159
    - 创建，148
    - 命名，149
    - 打开多个，156
    - 共享，171
    - 项目文件夹，创建，144–145
    - 目的，139
    - 模拟，探索，154–155
    - 单文档模式，160
    - 同步视图，创建，158
  - 文本编辑器
    - 使用其进行文档编写，164–165
    - 在笔记本中运行脚本，163–164
    - 在终端中运行脚本，162–163
    - 编写脚本，161–162
  - 小部件，170–171
  - 工作区
    - 清除，157
    - 关闭，157
    - 保存，156–157

## K
- KerasGL，479–481
- Keras，407–418
- 核密度估计 (KDE)，604
- 内核菜单 (Jupyter Notebook)，检查和运行笔记本，123
- 内核
  - 定义，4
  - 在 IPython 控制台 (Spyder) 中，76
  - 在 Jupyter Qt 控制台中，55
  - 重启，310
- 键盘快捷键
  - 在 Jupyter Notebook 中，110–112
  - 在 Jupyter Qt 控制台中，54–55
- keys() 方法，250–251, 338
- 键值对
  - 添加，251
  - 创建默认值，252–253
  - 移除，252
  - 检索，251
- 关键字参数，286–287
- k-NN (k-最近邻)，609–622
  - 将分类数据转换为数值数据，610–612
  - 归一化数据，613–615
  - 优化
    - 使用交叉验证，616–620
    - 使用 GridSearchCV 类，620–622
  - 预测准确率，615–616
  - 运行，615–616
  - 训练数据集，612–613

## L
- lambda 函数，299–300
- 启动
  - Anaconda Navigator，13, 25
  - CLI，34
  - JupyterLab
    - 使用 Anaconda Navigator，140–142
    - 使用 CLI，142
  - Jupyter Notebook
    - 使用 Anaconda Navigator，95
    - 使用 CLI，96
  - Jupyter Qt 控制台
    - 使用 Anaconda Navigator，51–52
    - 使用 CLI，52–53
  - Spyder
    - 使用 Anaconda Navigator，62–63
    - 使用 CLI，63–64
    - 从“开始”菜单，64
- 惰性求值，300
- “学习”选项卡 (Anaconda Navigator)，17
- 左侧边栏 (JupyterLab)，147–148
- len() 函数，223–224
- 元组长度，223–224
- 库
  - Beautiful Soup，414
  - 用于计算机视觉 (图像处理)，409
  - 仪表板
    - Dash，446–447
    - 列表，446
    - Panel，449–450
    - Streamlit，477–484
    - Voilà，448–449
  - Dask，416–418
  - 深度学习框架，406–407
  - 定义，8
  - 地理空间库
    - Bokeh，484
    - Cartopy，464–465
    - 选择，484–487
    - folium，470–473
    - GeoPandas，460–464
    - Geoplot，465–467
    - GeoViews，476–479
    - ipyleaflet，473–476
    - KeplerGL，479–481
    - 列表，459
    - Plotly，467–469
    - 目的，458
    - pydeck，481–484
  - 辅助库，413–418
  - Keras，407
  - 列表，400
  - 用于机器学习，404–406
  - 用于自然语言处理，411–412
  - NLTK，411–412
  - NumPy，401–418
  - OpenCV，409–410
  - pandas，403–404
  - Pillow，410
  - 绘图库，419–420
    - Altair，429–456
    - Bokeh，430–456
    - 选择，450–456
    - Datashader，441–443
    - HoloViews，436–441
    - Matplotlib，422–456, 537–538
    - Mayavi，443–445
    - pandas 绘图 API，428–456
    - Plotly，431–436
    - seaborn，424–456
  - PyTorch，408
  - 用于正则表达式，415–416
  - requests，413–414
  - scikit-image，410
  - scikit-learn，404–407
  - SciPy，401
  - spaCy，412
  - statsmodels，406
  - SymPy，402–403
  - TensorFlow，407
- 行延续字符 (\)，189
- linplot() 方法，619
- linspace() 函数，501–502
- Linux，Anaconda 安装，12–13
- 列表推导式，272–273
- list() 函数，230, 251
- 列表，229–238
  - 向其中添加项目，231–232
  - 更改项目值，233
  - 检查成员资格，237–238
  - 将数据类型转换为，230
  - 复制，235–237
  - 创建，230
  - 查找项目索引，233–234
  - 用于的函数和方法，230–231
  - 插入项目，232
  - 移除项目，232–233
  - 排序，234–235
- load_dataset() 方法，590
- load() 函数，534
- 加载
  - JSON 格式的数据，341
  - 数据集，589–590
- localize() 方法，634
- 局部作用域，293–294
- logging.disable() 函数，280
- 日志级别，279
- logging 模块，278–281
- 循环控制语句，269–271
- 循环，264–274
  - 动画化图表，569–571
  - break 语句，270
  - continue 语句，270
  - for 语句，267–269
  - pass 语句，271
  - 使用推导式替换，271–274
  - while 语句，265–267

## M
- 机器学习，404
  - 使用 k-NN，609–622
  - 库，404–406
- macOS，Anaconda 安装，11–12
- 魔法命令
  - 定义，57
  - 列表，58
- 魔法方法，351, 365
- __main__() 函数，295–297
- make_column_transformer() 方法，614
- make_trans() 方法，199
- 手动创建小部件，119–120
- 地图。另见 地理空间库
- Markdown 单元格
  - 在其中添加图像，107–109
  - 使用其添加文本，102–104
  - 在 JupyterLab 中，149–150
- 标记，470
- 数学表达式
  - 赋值运算符，177
  - 增强赋值运算符，178
  - 定义，176
  - 数学运算符，176–177
  - math 模块，179–181
  - 优先级，178–179
- math 模块，179–181
- Matplotlib，422–456, 537–538
  - 与 datetime 模块一起使用，632–633
  - 用于的接口，539–540
  - 面向对象，555–557
  - pyplot，539–541
- 多面板显示，使用 GridSpec 类创建，549–555, 564–567
- 图表
  - 3D 图表，568–569
  - 动画，569–573
  - 使用面向对象方法创建，557–561
  - 使用 pyplot 创建，542–545
  - 插图，567–568
  - 样式设置，573–580
  - 子图，545–549, 561–564
  - 术语，538–539
- 矩阵，493
- 矩阵点积，527–528
- max() 函数，224–225
- 元组的最大值，224–225
- max() 方法，653
- Mayavi，443–445
- mean() 函数，531
- median() 方法，619
- 成员运算符，196
- NumPy 中的内存分配，496
- 菜单栏 (JupyterLab)，146–147
- meshgrid() 函数，502
- meshgrid() 方法，552
- 方法解析顺序，358
- 方法，347。另参见 函数
  - 用于字典，249–250
  - 用于的文档字符串，387–388
  - 用于文件对象，326
  - 初始化，351
  - 实例方法，352–355, 353–355
  - 用于列表，230–231
  - 面向对象
    - 用于 Axes 对象，560–561
    - 创建图表，559
    - 用于 Figure 对象，559–560
  - 在 os 模块中，317
  - 在 pandas 中
    - 聚合方法，650
    - 处理缺失值，594
    - I/O 方法，590
  - 在 pathlib 模块中，321, 332
  - 在 pyplot 中
    - 创建图表，543
    - 操作图表，544
  - 在 seaborn 中
    - boxplot()，603–604
    - countplot()，597–601
    - jointplot()，604–605
    - 列表，598
    - pairplot()，601–602




- scatterplot(), 602–603
- stripped(), 603–604
  - 针对集合，241–242
  - 在 shelf 模块中，338–339
  - 在 shutil 模块中，323
- 字符串，196–200
  - 针对元组，222
- mgrid() 函数，502
- Microsoft Azure Notebooks，131
- min() 函数，224–225
- Miniconda，9
- 元组的最小值，224–225
- MinMaxScaler() 方法，614
- 数据集中的缺失值，592–596
- Modin，404
- 安装的模块化方法
  - JupyterLab，142–143
  - Jupyter Notebook，96–97
  - Spyder，66–68
- 模块，283
  - 内置，311–313
  - 类模块，创建，373–375
  - copy，237
  - datetime，361–362
  - datetime，626–636
  - dbm，336
  - decimal，186
  - 已定义，8
  - 文档字符串，384–386
  - doctest，388–391
  - 导入，179，304–306
  - 检查，306–307
  - json，334，339–342
  - logging，278–281
  - math，179–181
  - 命名，310
  - os，317–319
  - pathlib，320–322，332–333
  - pickle，334–336
  - 用途，303–304
  - re，415–416
  - shelf，336–339
  - shutil，322–324
  - 独立模式，310–311
  - string，199
  - 编写，307–310
- 取模运算符 (%), 176

- 移动平均，660–663
- MRO (方法解析顺序)，358
- 多维数组，493
  - 索引和切片，511–514
- 多行注释，380
- Jupyter Qt 控制台中的多行编辑，58–59
- 多个显示，使用 GridSpec 类创建，549–555，564–567
- 多重继承，358
- 多个笔记本，在 JupyterLab 中打开，156
- 可变性，220
  - 可哈希性和，240
  - 元组和，227

## N

- 朴素安装方法
  - JupyterLab，140–142
  - Jupyter Notebook，94–96
  - Spyder，66
- datetime 模块中的 naive 对象，633–636
- 命名空间
  - 在 IPython 控制台 (Spyder) 中清除，76–77
  - 在函数中，293–294
- 命名
  - 目录路径，316
  - 函数，290
  - 模块，310
  - 笔记本
    - 在 JupyterLab 中，149
    - 在 Jupyter Notebook 中，101–102
  - 变量，206–213
- 自然语言处理，411–412
- 自然语言处理工具包，411–412
- 导航
  - JupyterLab，145–146
  - Jupyter Notebook，100–101
- Navigator。另见 Anaconda Navigator
- nbextensions。另见 扩展
- nbviewer，共享笔记本，128–129
- ndarray 类，494。另见 数组
- 嵌套代码块，260
- NLP (自然语言处理)，411–412
- NLTK (自然语言处理工具包)，411–412
- 规范化路径名，319
- scikit-learn 中的数据，613–615
- 笔记本。另见 Jupyter Notebook
  - 关闭，109
  - 代码单元格，定义，104–106
  - 控制台，添加，152–153
  - 在 JupyterLab 之间复制单元格，158–159
  - 在 Jupyter Notebook 中创建，100–101
  - 在 JupyterLab 中，148
  - 图像，添加，107–109
  - Markdown 单元格
    - 添加图像，107–109
    - 添加文本，102–104
  - 在 JupyterLab 中命名，149
  - 在 Jupyter Notebook 中命名，101–102
  - 在 JupyterLab 中打开多个，156
  - 输出单元格，106–107
  - 项目文件夹，创建，98–100，144–145
  - 用途，93–94
  - 在其中运行脚本，163–164
  - 保存，109
  - 共享，122
    - 通过 Binder，129–130
    - 从内核菜单检查和运行，123
    - 使用 Colab，131
    - 下载，123–125
    - 通过 GitHub 和 Gist，125–128
    - 使用 Jovia，131
    - 使用 JupyterHub，131
    - 在 JupyterLab 中，171
    - 通过 Jupyter Notebook Viewer，128–129
    - 使用 Microsoft Azure Notebooks，131
    - 信任，131–132
  - 作为幻灯片
    - 创建，133–136
    - 安装 RISE 扩展，132–133
    - 演讲者备注，136
- 同步视图，创建，158
- 文本，添加，102–104
- not in 运算符，196
- np() 方法，626–627
- np.eye() 函数，503
- np.savez() 函数，534
- Numba，441
- 数值数据，将分类数据转换为，610–612
- NumPy (数值 Python)，401
  - 数组
    - 访问属性，504–506
    - 广播，526–527
    - 创建，494–504
    - 使用维度和形状描述，492–494
    - 展平，519–520
    - 递增和递减，528
    - 索引和切片，506–517
    - 连接，521–522
    - 矩阵点积，527–528
    - 打印，497
    - 用途，492
    - 读取和写入数据，533–535
    - 成形，518–519
    - 分割，522–524
    - 转置，520–521
    - 向量化，524–526
  - 数据类型，495
  - 函数
    - 聚合，531–533
    - 伪随机数，533
    - 通用，529–531
  - 内存分配，496
  - 用途，491–492

## O

- 面向对象方法 (Matplotlib)，555–557
- 多平面显示，564–567
- 图表，557–561
- 对象，348
  - 使用对象控制，359–361
  - 作为实例，351
  - 实例化，353–355，357–358
- 调用，284
- 变量和，202
- 一维数组，493，507–509
- ones() 函数，502
- OOP (面向对象编程)，347
  - 类
    - 定义，349–352，364–365
    - 文档字符串，386–387
    - 继承，355–359
    - 实例方法，352–353
    - 实例化对象，353–355，357–358
    - 类模块，创建，373–375
    - 数据类，361–362
    - 装饰器，362–364
    - 定义，365–368
    - 优化，372–373
    - 使用绘图，368–370
    - 初始化后处理，370–372
    - 对象控制，359–361
    - 何时使用，348
- OpenCV，409–410
- open() 函数，325
- 打开
  - 文件，捕获异常，342–343
  - 在 JupyterLab 中打开多个笔记本，156
- 运算符
  - 赋值，177
  - 增量赋值，178
  - 布尔，263–264
  - 比较，214–217
  - 数学，176–177
  - 成员，196
  - 重载
    - 在字符串中，191–192
    - 在元组中，227
    - 在变量赋值中，204
  - 优先级，178–179
- 优化
  - 数据类，372–373
  - k-NN
    - 使用交叉验证，616–620
    - 使用 GridSearchCV 类，620–622
- os.chdir() 方法，318
- os.getcwd() 方法，317
- os 模块，317–319
- os.mkdir() 方法，319
- os.path.join() 方法，318
- 笔记本中的输出单元格，106–107
- IPython 控制台 (Spyder) 中的输出，75
- 过拟合，616
- 运算符重载
  - 在字符串中，191–192
  - 在元组中，227
  - 在变量赋值中，204

## P

- 程序包缓存，23
  - 清理，48
- 程序包
  - 在 Anaconda Navigator 中，15–17
  - conda 程序包管理器，用途，23
  - 已定义，8
  - 依赖项，已定义，23
  - 查找
    - 在 Anaconda Navigator 中，27–30
    - 使用 CLI，40–42
  - 导入，589
  - 安装
    - 在 Anaconda Navigator 中，27–30
    - 使用 CLI，40–42
    - 使用 conda 和 pip，24
  - 管理
    - 在 Anaconda Navigator 中，27–33
    - 使用 CLI，39–44
  - 删除
    - 在 Anaconda Navigator 中，30–33
    - 使用 CLI，42–44
  - Spyder，安装，66–68
  - 更新
    - 在 Anaconda Navigator 中，30–33
    - 使用 CLI，42–44
- pairplot() 方法，601–602
- pairplots，424
- Palmer 企鹅项目
  - 显示 DataFrames，590–591
  - 中的重复项，592
  - 探索数据集，596–609
  - 导入程序包，589
  - 加载数据集，589–590
  - 中的缺失值，592–596
- Palmer 企鹅项目 (续)
  - 使用进行预测，609–622
  - 用途，586–587
  - 重命名列，590–591
  - 设置，587–588
  - 中的步骤，587
- pandas，403–404，583
  - 聚合方法，650
  - 替代方案，404
  - DataFrames，585–586
    - 将分类数据转换为数值数据，610–612
    - 计数，600–601
    - 描述，596–597
    - 显示，590–591
    - 中的重复项，592
    - 中的缺失值，592–596
    - 量化相关性，608–609
    - 重新索引，595–596
  - 数据集，加载，589–590
  - 绘图 API，428–456
  - 绘图语法，620
  - 径向可视化，605–608
  - 信息资源，623
  - Series，584–585
  - 时间序列，636–637
    - 更改开始日期，656
    - 日期偏移量，645
    - 日期范围，640–642
    - 降采样，650–656
    - 索引和切片，646–647
    - 插值，656–660
    - 解析数据，637–640
    - 重采样，647–663
    - 滑动窗口函数，660–663
    - 时间增量，644
    - 时间跨度，642–644
    - 升采样，648–650
- Pandas-Bokeh，431
- Panel，449–450
- 并行处理，417
- 参数
  - 默认，287–288
  - 函数的，285–286
- ParaView，444
- parse() 方法，630
- 在 pandas 中解析时间序列数据，637–640
- pass 语句，271
- pathlib 模块，320–322
  - 读取和写入文本文件，332–333
- 路径名，316
  - 绝对和相对，319–320
  - 规范化，319
  - os 模块，317–319
  - pathlib 模块，320–322
  - setup 模块，322–324
- Pattern，412
- period_range() 方法，643
- 周期 (pandas)，创建，642–644
- pickle 数据，shelf 存储，336–338
- pickle.dump() 函数，335
- pickle.load() 函数，335
- pickle 模块，334–336
- 饼图，553
- PIL (Python 图像库)，410
- Pillow 库，410
- pip，conda 和，24
- 纯文本文件，325。另见 文本文件
- Plotly，431–436，467–469
- Plotly Express，433–436，467–469
- 图表
  - 使用 datetime 模块，632–633
  - 在 Matplotlib 中
    - 动画，569–573
    - 使用面向对象方法创建，557–561
    - 使用 pyplot 创建，542–545
    - 插图，567–568
    - pyplot 方法，539–541
    - 样式设置，573–580
    - 子图，545–549，561–564
    - 术语，538–539
    - 3D 图表，568–569
    - 类型，452
- 绘图
  - 使用数据类，368–370
  - 在 IPython 控制台 (Spyder) 中，75
- 绘图库，419–420。另见 地理空间库
  - Altair，429–456
  - Bokeh，430–456
  - 选择，450–456




- Datashader, 441–443

- HoloViews, 436–441

- 用于 InfoVis 和 SciVis, 421

- Matplotlib, 422–456, 537–538

- Mayavi, 443–445

- pandas 绘图 API, 428–456

- Plotly, 431–436

- seaborn, 424–456

- plt.pie() 方法, 553

- 加号 (+)
  - 加法运算符, 176
  - 字符串连接运算符, 192

- Polyglot, 412

- pop() 方法, 232–233, 252

- 位置参数, 286–287

- postBuild 文件, 130

- __post_init__ 函数, 370–372
  - dataclasses 中的后初始化处理, 370–372

- 幂运算符 (**), 177

- 优先级, 178–179

- k-NN 预测, 609–622

- predict() 方法, 615

- 预填充数组，创建, 502–504

- print() 函数, 278

- 打印
  - 数组, 497
  - 字典, 254–255
  - 在 Jupyter Qt 控制台中, 56–58
  - 元组, 228–229

- 进程, 318

- Spyder 中的 Profiler 面板, 89–90

- 分析，定义, 4

- Spyder 中的项目文件, 68–72

- 项目文件夹，创建
  - 在 JupyterLab 中, 144–145
  - 在 Jupyter Notebook 中, 98–100

- Spyder 中的 Project 面板, 72

- 在 Spyder 中创建项目, 316, 548–549。另请参阅 Palmer Penguins 项目

- 更改 conda 提示符, 38–39

- NumPy 中的伪随机数, 533

- 纯路径, 320

- pydeck, 481–484

- PyPI (Python 软件包索引), 24

- pyplot, 539–541
  - 多面板显示, 549–555
  - 图表, 542–545
  - 子图, 545–549

- Python。另请参阅 流程控制语句; 函数; 库; 模块; 变量
  - 注释, 210
  - 数据类型, 184–200
  - datetime 模块, 626
    - 将字符串转换为日期和时间, 630–631
    - 当前日期和时间, 626–627
    - 数据类型, 627
    - 持续时间, 627–628
    - 格式化日期和时间, 628–630
    - 使用 datetime 绘图, 632–633
    - 时间戳, 627–628
    - 时区, 635–636
  - 字典, 246–256
  - 文档, 377–378
    - 注释, 378–382
    - 文档字符串, 382–395
  - 错误消息, 182–183
  - 异常处理, 274–278
  - 列表, 229–238
  - 数学表达式, 176–181
  - 对象, 202
  - 保留关键字, 207–209
  - 信息资源, 174
  - 科学生态系统, 397–398
  - 集合, 239–246
  - 标准库, 303
  - 元组, 220–229

- Python 数据分析库。另请参阅 pandas

- 图像库, 410

- Python 软件包索引, 24

- Python 包管理系统。另请参阅 pip

- PyTorch, 408

- pytz 库, 634

## Q
- Qt 控制台。另请参阅 Jupyter Qt 控制台

- Qt，定义, 4

- 量化相关性, 608–609

- 字符串的引号, 189–190

## R
- 径向可视化, 605–608

- radviz() 方法, 605–608

- raise 关键字, 276–277

- 引发异常, 182–183, 274, 276–277

- random() 函数, 504

- NumPy 中的随机数, 533

- range() 函数, 300

- 数组的秩, 492

- 栅格数据, 457

- ravel() 函数, 519

- 原始字符串, 191

- Matplotlib 中的 ReParams 类, 574

- 读取
  - 数组数据, 533–535
  - 文本文件, 325–329
    - 使用 pathlib, 332–333
  - readline() 方法, 328
  - readlines() 方法, 328
  - read() 方法, 327

- 递归, 297–298

- 正则表达式 (regex), 415–416

- 重新索引 DataFrames, 595–596

- 关系运算符。另请参阅 比较运算符

- 相对路径, 319–320

- re 模块, 415–416

- remove() 方法, 233

- 删除
  - conda 环境
    - 在 Anaconda Navigator 中, 34
    - 使用 CLI, 47
  - 键值对, 252
  - 列表项, 232–233
  - 数据集中的缺失值, 594–595
  - 软件包
    - 在 Anaconda Navigator 中, 30–33
    - 使用 CLI, 42–44

- 在 pandas 中重命名列, 590–591

- replace() 方法, 198

- 使用推导式替换循环, 271–274

- 请求数据, 413–414

- requests 库, 413–414

- resample() 方法, 647–650

- 在 pandas 中重采样时间序列, 647–663

- 保留关键字, 207–209

- reset_index() 方法, 595

- reshape() 函数, 518

- 重塑数组, 518–519

- 调整多面板显示大小, 554–555

- Python 信息资源, 174

- 重启内核, 310

- 使用 CLI 恢复 conda 环境, 46–47

- 检索当前日期和时间, 626–627

- 函数的返回地址, 286

- 返回函数值, 289

- return 关键字, 286

- 反向查找, 253–254

- 安装 RISE 扩展, 132–133

- rtree() 方法, 324

- rolling() 方法, 661

- round() 函数, 187–189

- 浮点数舍入, 187–189

- row_stack() 函数, 522

- rstrip() 方法, 329

- 在 Spyder 编辑器窗格中设置运行配置, 83–84

- 运行
  - k-NN, 615–616
  - 脚本
    - 在笔记本中, 163–164
    - 在终端中, 162–163

- 更改运行时配置参数, 574–576

## S
- 桑基图, 466

- save() 函数, 534

- savez_compressed() 函数, 534

- 保存
  - JSON 格式的数据, 340
  - 在 Jupyter Qt 控制台中, 56–58
  - 笔记本, 109
  - JSON 格式的元组, 341–342
  - JupyterLab 中的工作区, 156–157

- scatterplot() 方法, 602–603

- 散点图, 552

- 科学库。另请参阅 库

- 科学 Python 开发 IDE。另请参阅 Spyder

- scikit-image, 410

- scikit-learn, 404–407, 584
  - 交叉验证, 616–620
  - GridSearchCV 类, 620–622
  - k-NN, 609–622
  - 数据归一化, 613–615
  - 预测准确率, 615–616
  - 信息资源, 623
  - 训练数据集, 612–613

- SciPy, 401

- SciPy 栈, 400

- SciVis 绘图库, 420
  - Mayavi, 443–445

- 函数中的作用域, 293–294

- 脚本
  - 运行
    - 在笔记本中, 163–164
    - 在终端中, 162–163
  - 在 JupyterLab 文本编辑器中编写, 161–162

- seaborn, 424–456, 584
  - 数据集
    - 加载, 590
    - 练习数据集, 589
  - 热图, 608–609
  - 安装, 50
  - 方法
    - boxplot(), 603–604
    - countplot(), 597–601
    - jointplot(), 604–605
    - 列表, 598
    - pairplot(), 601–602
    - scatterplot(), 602–603
    - stripplot(), 603–604
  - 信息资源, 623
  - 宽格式和长格式数据, 619

- seek() 方法, 327

- select_dtypes() 方法, 612

- 序列, 220, 248–249

- 序列化
  - 使用 json 模块, 339–342
  - 使用 pickle 模块, 334–336
  - pickling 与 JSON 的比较, 334

- 系列, 584–585

- 集合推导式, 274

- setdefault() 方法, 252–253

- set() 函数, 240

- 集合, 239–246
  - 合并, 244
  - 创建, 239–241
  - 差异, 243
  - 重复项, 243–244
  - frozensets, 245–246
  - 用于集合的函数和方法, 241–242
  - 超集, 245

- shape() 函数, 519, 520

- 数组的形状, 492–494

- 数组塑形, 518–519

- 共享软件包缓存, 23

- 共享
  - conda 环境
    - 使用 CLI, 44–46
  - 笔记本, 122
    - 通过 Binder, 129–130
    - 从内核菜单检查和运行, 123
    - 使用 Colab, 131
    - 下载, 123–125
    - 通过 GitHub 和 Gist, 125–128
    - 使用 Jupyter, 131
    - 使用 JupyterLab, 171
    - 在 JupyterLab 中, 171
    - 通过 Jupyter Notebook Viewer, 128–129
    - 使用 Microsoft Azure Notebooks, 131
    - 信任, 131–132

- shelve 模块, 336–339

- shelve_open() 方法, 336

- 关闭 shelves, 338

- 将 pickled 数据存入 shelve, 336–338

- shutil 模块, 322–324

- JupyterLab 中的侧边栏, 147–148

- 在 JupyterLab 中探索模拟, 154–155

- 单文档模式
  - (JupyterLab), 160

- 单行注释, 379

- 数据集大小, 451

- 切片
  - 数组
    - 多维数组, 511–514
    - 1D 数组, 507–509
    - 2D 数组, 509–511
  - 字符串, 194–196
  - pandas 中的时间序列, 646–647

- 作为幻灯片的笔记本
  - 创建, 133–136
  - 安装 RISE 扩展, 132–133
  - 演讲者备注, 136

- 滑动窗口函数, 660–663

- __slots__ 类变量, 372–373

- sorted() 函数, 254

- 排序
  - 字典, 254
  - 列表, 294–295

- sort() 方法, 294–295

- spaCy, 412

- 空间索引, 463

- 幻灯片的演讲者备注, 136

- Spyder 中的特殊控制台, 77

- 特殊方法, 351, 365

- 创建规范文件, 46

- spines, 557

- split (*) 运算符, 226, 228

- split() 函数, 523

- SplitMap, 474

- split() 方法, 198

- 分割数组, 522–524

- Spyder
  - 代码分析窗格, 85–86, 391–395
  - 配置界面, 64–66
  - 调试器窗格, 90
  - 定义, 2
  - 编辑器窗格, 78–84
    - 自动补全文本, 84
    - 定义代码单元, 81–83
    - 设置运行配置, 83–84
    - 使用 Spyder 编写程序, 78–81
  - 帮助窗格, 72–74
  - 安装
    - 使用 Anaconda Navigator, 62–63
    - 使用 CLI, 63–64
  - 用于 conda 环境和软件包, 66–68
  - IPython 控制台, 74–77
    - 清除命名空间, 76–77
    - 历史记录窗格, 77
    - IPython 控制台中的内核, 76
    - 输出和绘图, 75
  - 启动
    - 使用 Anaconda Navigator, 62–63
    - 使用 CLI, 63–64
    - 从“开始”菜单, 64
  - 性能分析器窗格, 89–90
  - 项目文件和文件夹, 68–72
  - 项目窗格, 72
  - 创建项目, 316, 348–349
  - Spyder 的用途, 61
  - 特殊控制台, 77
  - 变量资源管理器窗格, 86–89

- SQLite, 343

- 堆叠数组, 521–522

- 栈溢出, 298

- 模块的独立模式, 310–311

- Python 标准库, 303

- 更改开始日期, 656

- 启动“开始”菜单 (Spyder), 64

- 语句, 177

- 静态类型, 184

- NumPy 中的统计方法, 531–533

- statsmodels, 406

- 指定 conda 环境的存储位置, 37–39

- Streamlit, 447–448

- strftime() 方法, 628–630

- str() 函数, 190

- 字符串连接运算符 (+), 192

- string 模块, 199

- 字符串复制运算符 (*), 192

- 字符串, 189–200。另请参阅 文本
  - 转换为日期和时间, 630–631
  - 转义序列, 190–191
  - 格式化, 192–194, 206
  - 字符串的不可变性, 197
  - 字符串驻留, 205
  - 成员运算符, 196




方法, 196–200
运算符重载, 191–192
引号, 189–190
原始字符串, 191
切片, 194–196
stripplot() 方法, 603–604
stripplots, 425
strptime() 方法, 631
结构化数组, 535
样式文件, 创建, 576–578
样式表, 应用, 578–580
style.use() 方法, 577
绘图样式设置, 575–580
运行时配置参数, 574–576
样式文件, 576–578
样式表, 578–580
子类, 355
subplot() 方法, 545–549
subplot_mosaic() 方法, 566
Matplotlib 中的子图
  面向对象方法, 561–564
  pyplot, 545–549
subplots() 方法, 561–564
减法运算符 (-), 176
父类, 355
super() 函数, 358–359
超集, 245
swapaxes() 函数, 521
交换数组轴, 520–521
SymPy, 402–403
在 JupyterLab 中创建同步视图, 158
语法糖, 363–364
语法高亮, 53
在 Jupyter Qt 控制台中选择语法样式, 53–54

### T

Jupyter Qt 控制台中的制表符, 55
TensorFlow, 407
张量, 493
终端
  定义, 4
  在其中运行脚本, 162–163
终端窗口。另见 CLI
三元表达式, 202

文本。另见 字符串
  在笔记本中添加, 102–104
  在 Spyder 的编辑器窗格中自动补全, 84
TextBlob, 412
文本编辑器, JupyterLab
  使用它编写文档, 164–165
  运行脚本
    在笔记本中, 163–164
    在终端中, 162–163
  编写脚本, 161–162
文本编辑器, Spyder。另见 编辑器窗格, (Spyder)
文本文件
  关闭, 329–330
  读取, 325–329
  使用 pathlib, 332–333
  写入, 330–331
  使用 pathlib, 332–333
text() 方法, 551
线程, 417
3D 数组。另见 多维数组
3D 图, 568–569
阈值处理, 515
tight_layout() 方法, 547, 554
瓦片地图, 463
timedelta 对象, 627–628
timedelta_range() 方法, 644
时间增量 (pandas), 636, 644
时间序列
  datetime 模块, 626
  将字符串转换为日期和时间, 630–631
  当前日期和时间, 626–627
  数据类型, 627
  持续时间, 627–628
  格式化日期和时间, 628–630
  使用它进行绘图, 632–633
  时间戳, 627–628
  时区, 633–636
  pandas, 636–637
    更改开始日期, 656
    日期偏移量, 645
    日期范围, 640–642
    降采样, 650–656
时间序列 (续)
  pandas (续)
    索引和切片, 646–647
    插值, 656–660
    解析数据, 637–640
    重采样, 647–663
    滑动窗口函数, 660–663
    时间增量, 644
    时间跨度, 636, 642–644
    升采样, 648–650
时间跨度 (pandas), 636, 642–644
Timestamp 类 (pandas), 637
时间戳
  在 datetime 模块中, 627–628
  在 pandas 中, 637
时区
  在 datetime 模块中, 633–636
  在 pandas 中, 639–640
to_datetime() 方法, 637–640
堆栈跟踪, 182
跟踪执行流程, 278–281
训练数据集, 612–613
train_test_split() 方法, 612–613
transpose() 函数, 199
transpose() 函数, 520
转置数组, 520–521
信任笔记本, 131–132
try 语句, 274–276
tuple() 函数, 221–222
元组, 220–229
  将数据类型转换为元组, 221–222
  创建, 221
  用于元组的函数和方法, 222
  长度, 223–224
  最小值和最大值, 224–225
  可变性与元组, 227
  运算符重载, 227
  打印, 228–229
  以 JSON 格式保存, 341–342
  解包, 225–227
2D 数组, 493, 509–511
类型注解, 366–367
类型转换, 186–187
type() 函数, 185
类型提示, 184, 366–367

tz_convert() 方法, 639
tz_localize() 方法, 639

### U

NumPy 中的一元通用函数, 529–530
Unicode, 190
union() 方法, 244
NumPy 中的通用函数, 529–531
元组解包, 225–227
update() 方法, 251
更新
  文档字符串, 388–391
  包
    在 Anaconda Navigator 中, 30–33
    使用 CLI, 42–44
在 pandas 中对时间序列进行升采样, 648–650
用户输入, 213–214
UTC (协调世界时), 633

### V

Vax, 404
value_counts() 方法, 659
values() 方法, 250–251
变量资源管理器窗格 (Spyder), 86–89
变量, 201
  赋值, 177, 203–206
  比较运算符, 214–217
  全局变量, 294–295
  标识, 202–203
  无关变量, 212
  命名, 206–213
  用于用户输入, 213–214
矢量数据, 457
向量化, 524–526
向量, 493
数据可视化
  仪表板, 445–450
    Dash, 446–447
    Panel, 449–450
    Streamlit, 447–448
    Voilà, 448–449
  地理空间库
    Bokeh, 484
    Cartopy, 464–465
    选择, 484–487
    folium, 470–473
    GeoPandas, 460–464
    Geoplot, 465–467
    GeoViews, 476–479
    ipyleaflet, 473–476
    KeplerGL, 479–481
    列表, 459
    Plotly, 467–469
    用途, 458
    pydeck, 481–484
绘图库, 419–420
  Altair, 429–430
  Bokeh, 430–431
  选择, 450–456
  Datashader, 441–443
  HoloViews, 436–441
  用于信息可视化, 421
  Matplotlib, 422–456, 537–538
  Mayavi, 443–445
  pandas 绘图 API, 428–456
  Plotly, 431–436
  seaborn, 424–456
径向可视化, 605–608
可视化类型, 420–445
空函数, 285
Voilà, 448–449
vsplit() 函数, 523
vstack() 函数, 522

### W

彼得·王, 443
网络爬虫, 413
while 语句, 265–267
数学表达式中的空白字符, 179
小部件, 115
  创建
    使用 interact 类, 116–118
    使用 interactive 类, 118–119
    手动创建, 119–120
  自定义, 121–122
  嵌入, 122
  处理事件, 120–121
  安装 ipywidgets, 115–116
  在 JupyterLab 中, 170–171
Windows, Anaconda 安装, 9–11
with 语句
  关闭文件, 329–330
  关闭 shelves, 338
工作区 (JupyterLab)
  清除, 157
  关闭, 157
  保存, 156–157
writelines() 方法, 331
write() 方法, 330
写入
  数组数据, 533–535
  使用 Spyder 的事件窗格, 78–81
  模块, 307–310
  在 JupyterLab 文本编辑器中编写脚本, 161–162
  写入文本文件, 330–331
  使用 pathlib, 332–333

### X

XML (可扩展标记语言), 343

### Y

YAML, 44, 343
yield 语句, 301

### Z

zero() 函数, 502
zip() 函数, 248

《Python Tools for Scientists》将向您介绍可用于科学研究的 Python 工具，包括 Anaconda、Spyder、Jupyter Notebooks、JupyterLab 以及众多 Python 库。您将学习如何使用 Python 执行诸如创建可视化、表示地理空间信息、模拟自然事件和操作数值数据等任务。

使用 Anaconda 构建最佳编程环境后，您将学习如何组织项目，并使用解释器、文本编辑器、笔记本和开发环境来处理代码。在本书快节奏的 Python 入门介绍之后，您将浏览一系列科学工具和库，例如 scikit-learn 和 seaborn，您可以使用它们来操作和可视化数据，或使用机器学习算法对其进行分析。

- 在虚拟环境中创建隔离的项目，构建交互式笔记本，在 Qt 控制台中测试代码，并使用 Spyder 的交互式开发功能
- 使用 Python 的内置数据类型，编写自定义函数和类，并记录您的代码
- 使用基本的 NumPy、Matplotlib 和 pandas 库表示数据
- 使用 Plotly、HoloViews 和 Datashader 等 Python 绘图库来处理大型数据集并创建 3D 可视化

无论您的科学领域是什么，《Python Tools for Scientists》都将向您展示如何选择最佳工具来满足您的研究和计算分析需求。

## 关于作者

李·沃恩 (Lee Vaughan) 是前埃克森美孚 (ExxonMobil) 高级科学家，花费数十年时间构建和审查复杂的计算机模型，开发和测试软件，并培训地球科学家和工程师。Vaughan 也是《Impractical Python Projects》和《Real-World Python》（均由 No Starch Press 出版）的作者。
