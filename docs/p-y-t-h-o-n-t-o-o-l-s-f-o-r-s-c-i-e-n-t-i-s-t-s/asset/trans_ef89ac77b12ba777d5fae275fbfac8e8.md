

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

## 第二部分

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

