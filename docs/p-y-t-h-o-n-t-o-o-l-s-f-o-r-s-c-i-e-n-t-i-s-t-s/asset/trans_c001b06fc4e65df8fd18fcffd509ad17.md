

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

