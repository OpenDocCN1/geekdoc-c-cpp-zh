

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

## 启动 Navigator

在 Windows 中，转到“开始”菜单并单击 Anaconda Navigator 桌面应用。在 macOS 中，打开 Launchpad 然后单击 Anaconda Navigator 图标。在 Linux 中，打开终端窗口并输入 anaconda-navigator。

Navigator 启动时，会自动检查是否有新版本。如果你看到一个询问是否要更新 Navigator 的“更新应用程序”消息框，请单击“是”。要回顾 Navigator 界面，请参见第 1 章。

## 创建新环境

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

