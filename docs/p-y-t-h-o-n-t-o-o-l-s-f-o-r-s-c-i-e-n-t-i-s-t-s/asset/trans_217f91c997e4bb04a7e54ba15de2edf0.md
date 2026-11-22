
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
