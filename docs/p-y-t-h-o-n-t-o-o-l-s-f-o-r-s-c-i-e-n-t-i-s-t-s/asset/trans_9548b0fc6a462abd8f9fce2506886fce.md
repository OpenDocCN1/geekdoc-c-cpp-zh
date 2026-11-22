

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

