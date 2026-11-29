
# 关于本书

本书分为两个不同但互补的部分：教程部分和参考部分。每篇教程旨在让您快速了解一个通用主题。另一方面，参考部分则针对特定主题提供聚焦的信息。

## 教程部分
如果您是 SAS Enterprise Guide 的新手，可能想从教程开始。四个教程中的每一个都会带您逐步完成一个完整项目，从启动 SAS Enterprise Guide 到退出前记录您所做的操作。这些教程是独立的，因此您可以按任意顺序学习。对 SAS 或 SAS Enterprise Guide 一无所知的人也应该能在 30 到 45 分钟内完成一篇教程。

## 参考部分
一旦您对 SAS Enterprise Guide 感到得心应手，就可以使用参考部分了。当您需要快速复习如何连接数据表，或需要详细了解如何在查询中筛选数据时，就会查阅这里。参考部分包含 12 章和 93 个主题，涵盖的信息比教程更多，但每个主题仅用两页篇幅，因此您几分钟就能读完。

## 本书使用的数据
本书示例所用数据围绕一个主题：火与冰旅游公司，这是一家虚构公司，提供前往世界各地火山的旅游服务。反复使用少量数据集，可以让您不必为每个示例学习新数据。这些数据集足够小，如果您想运行示例，可以手动输入；但为了更方便，这些数据也可以通过互联网下载。附录 A 包含数据以及如何下载数据文件的说明。

# 致谢

如何仅用印刷文字和静态屏幕截图来描述一个动态且图形化的东西？这是我们在撰写本书时面临的根本挑战。我们在每个环节都费尽心思：寻找最佳、最有用的功能，发现所有可能让软件用户困惑的小问题，并反复推敲句子，努力在两页篇幅的限制内清晰地表达想法。如今这个项目即将完成，我们引用下面这句话来描述我们的感受：

> 天哪！我从未被如此多的言辞所困扰。
> ——威廉·莎士比亚，*《约翰王》*

幸运的是，我们在文字工作上得到了许多帮助。我们要感谢的许多人包括：软件安装团队 David Gray、Chris Hemedinger 和 Shelly Sessoms；技术审稿人 Marilyn Adams、David Bailey、Marie Dexter、Paul Grant、Chris Hemedinger、Rich Papel、Stacey Syphus、Jennifer Tamburro 和 Cynthia Zender；技术出版专员 Candy Farrell；设计师 Patrice Cherry 和 Jennifer Dilley；营销专员 Stacey Hamilton 和 Shelly Goodin；文字编辑 Kathy Underwood；执行编辑 Mary Beth Steinbach；以及主编 Julie Platt。所有这些人都努力工作，确保本书准确且具有吸引力。特别感谢我们的组稿编辑 Stephenie Joyner。

一如既往，我们感谢家人给予的一切。

# 教程部分

- A 开始使用 SAS Enterprise Guide 3
- B 创建报表 39
- C 在查询构建器中使用数据 73
- D 将两个数据表连接在一起 105

> Dimidium facti qui coepit habet.
>
> 良好的开端是成功的一半。
>
> 贺拉斯

# 开始使用 SAS Enterprise Guide

第一篇教程将让您基本了解 SAS Enterprise Guide 如何工作，以及任务可以多快完成。将涵盖以下主题：

- 启动 SAS Enterprise Guide
- SAS Enterprise Guide 窗口快速导览
- 数据类型
- 将数据输入数据网格
- 使用 SAS Enterprise Guide 任务
- 修改任务

本教程的数据来自火与冰旅游公司，这是一家虚构公司，安排前往世界各地火山的旅游。对于每次旅游，公司都会记录火山名称、出发城市、旅游天数和价格。由于这些旅游可能需要一定的体力消耗，公司为每次旅游给出难度等级：简单、中等或具有挑战性。

## 启动 SAS Enterprise Guide

通过双击桌面上的 SAS Enterprise Guide 4.2 图标，或从 Windows 开始菜单中选择 SAS Enterprise Guide 4.2，来启动 SAS Enterprise Guide。启动 SAS Enterprise Guide 后，SAS Enterprise Guide 窗口会在背景中打开，欢迎窗口则位于前景。欢迎窗口允许您选择打开现有项目或新建项目。单击“新建项目”。

> **SAS Enterprise Guide 项目**
>
> SAS Enterprise Guide 将所有工作组织到项目中。一次只能处理一个项目，并且每个项目存储在单个文件中。一个项目将包含您生成的所有报表，以及您使用的所有数据文件的快捷方式。

![](img/caa880643b9b1d677e94baf955919bde_19_0.png)
![](img/caa880643b9b1d677e94baf955919bde_19_1.png)
![](img/caa880643b9b1d677e94baf955919bde_19_2.png)

## SAS Enterprise Guide 窗口

首次启动 SAS Enterprise Guide 时，您的屏幕应该大致如下所示。SAS Enterprise Guide 窗口由几个部分组成：有些可见，有些可能隐藏或暂时关闭。

## 重置 SAS Enterprise Guide 窗口

您的屏幕看起来是这样吗？如果不是，可能是因为有人已经在您的计算机上使用过 SAS Enterprise Guide，并对初始设置做了一些更改。要重置窗口，请从菜单栏选择 **工具 > 选项**。然后单击 **恢复窗口布局**。

![](img/caa880643b9b1d677e94baf955919bde_20_0.png)

## SAS Enterprise Guide 的基本元素

**项目树：** 此窗口以分层树状图显示您的项目。

**工作区：** 这是流程、运行任务的结果、数据网格、SAS 代码、SAS 日志和笔记的容器。

**流程：** 此窗口显示项目的图形化表示。

**资源窗格：** 此窗格显示服务器列表、任务列表、SAS 文件夹或提示管理器窗口。服务器列表窗口显示您在 SAS Enterprise Guide 会话期间可以访问的所有 SAS 服务器。SAS 服务器是安装了 SAS 软件的任何计算机。任务列表显示所有可用任务。SAS 文件夹包含指向您所有存储过程、信息图和项目的链接。提示管理器显示所有可用提示。要在这些窗口之间切换，请单击窗格顶部的图标：[icon] 表示服务器列表，[icon] 表示任务列表，[icon] 表示 SAS 文件夹，或 [icon] 表示提示管理器。

**任务状态（未显示）：** 运行任务时，有关任务进度的消息会出现在任务状态窗口中。要打开任务状态窗口，请从菜单栏选择 **视图 ▶ 任务状态**。

**输入数据** 将数据导入 SAS Enterprise Guide 的方法有很多，SAS Enterprise Guide 可以使用来自多种来源的数据，包括 SAS 数据集、Microsoft Excel 文件和纯文本文件。在本示例中，您只需将数据直接输入 SAS Enterprise Guide。要打开数据网格以便输入数据，请从菜单栏选择 **文件 ▶ 新建 ▶ 数据**。

![](img/caa880643b9b1d677e94baf955919bde_21_0.png)

![](img/caa880643b9b1d677e94baf955919bde_22_0.png)

这会打开新建数据向导。在向导的第一个窗口中，SAS Enterprise Guide 会询问您想如何命名数据表，以及希望将即将输入的数据保存在哪里。最初，数据表的位置设置为 WORK 库，名称为 Data。

![](img/caa880643b9b1d677e94baf955919bde_22_1.png)

> **SAS 数据集还是 SAS 数据表？**
> SAS 数据集和 SAS 数据表是同一回事。这两个术语可以互换使用，您会在本书中看到两者都有使用。

