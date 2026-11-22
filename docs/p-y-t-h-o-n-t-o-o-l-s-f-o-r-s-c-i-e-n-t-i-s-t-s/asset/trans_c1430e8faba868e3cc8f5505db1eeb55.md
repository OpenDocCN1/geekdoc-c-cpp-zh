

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
# coding: utf-8

# # Old Faithful geyser eruption dataset
# ### (Weisberg (2005) in "Applied Linear Regression*")

# In[1]:
get_ipython().run_line_magic('matplotlib', 'inline')
import pandas as pd
import seaborn as sns

df = sns.load_dataset('geyser') # Times are in minutes.
display(df.head())
df = df.rename(columns={'kind': 'eruption_cycle'})

# In[2]:
sns.violinplot(x=df.eruption_cycle, y=df.duration, inner=None);

# ![title](https://www.nps.gov/npgallery/GetAsset/39375C9-1D08-871B-0EF60E81E9C76D40/proxy/hires)
```

如果你在 Spyder 中打开此 geyser.py 文件并运行它，你将看到表格形式的 DataFrame 输出和小提琴图，但看不到标题或 Old Faithful 的图像。

