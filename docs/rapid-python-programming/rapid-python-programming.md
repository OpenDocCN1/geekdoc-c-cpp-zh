# Python 快速编程





# 前言

Python 是少数几种不仅易于



学习，但也非常强大。大多数编程书籍关注读者的技能水平，而不是读者选购本书的主题。阅读由C++编程语言创建者Bjarne Stroustrup编写的``Programming - Principles and Practice Using C++``后，我萌生了写这本书的想法。虽然这里的所有内容都将以不同的方式呈现，但他提出的编程、学习哲学和方法对我影响最大。

程序本质上会向复杂性发展，大多数语言都支持以结构化方式进行设计，即使该语言不是结构化编程语言。Python支持多种范式（如面向对象、命令式和函数式）。Python的设计倾向于简洁的模块化风格，万物松散地被视为对象。

一旦你开始使用Python编程，你就不想使用其他语言了。你甚至可能发现自己正在将其他语言编写的代码转换为Python。Python非常快。你可以将代码编译为字节编译文件或PYC文件。这些预编译的二进制文件执行速度快。方便的是，Python解释器会自动创建字节编译文件，并且可以用其他Python模块进一步扩展。如果你决定将Python用于科学计算或游戏，并且需要更多速度，可以使用“C”语言进一步扩展Python。Python的灵活特性使其成为初学者和专家的绝佳选择。最重要的是，使用Python编程很有趣。

对于经验更丰富的开发者，Python可以在一页速查表中学会。考虑到技能水平和学习风格的差异，我的想法是提供足够的示例来学习这门语言，然后向读者介绍有趣的工具。现实是，初学者只会学到足够编程的知识，然后就会翻阅无数的“Google”页面来理解诸如：解析大文件、操作数据库、进行网络编程、创建图形界面、设计网站、开发游戏，或建模和股票市场分析等任务。我的目标是教会学生足够的知识，让他们有信心直接投入到有趣的内容中。

以下是一些亮点：

- **EasyGUI**

这是一个非常适合新手的章节，为你提供一个图形化编程环境

## Tkinter

既然读者已经掌握了EasyGUI的基础知识，只需再走几步就能在不使用EasyGUI模板的情况下编写Tkinter应用程序。

## WxWidgets

WxWidgets是目前最流行的跨平台GUI库之一。许多流行的高级编程语言都在使用它。

## Network Programming

本章解释了如何使用套接字，并构建客户端和服务器应用程序。

## SQLite

第19章介绍SQLite，这是一个非常轻量级的SQL服务器，相比传统SQL服务器具有许多优势。它非常容易学习，Python也很容易连接到它。

## CGI

Web应用程序开发人员经常会遇到某些限制。客户端可能有一台与服务提供商共置的服务器，该提供商仅支持PHP和CGI。本章解释了如何将Python与CGI结合使用。

## WSGI

Web服务器网关接口。它是Web服务器和应用服务器与Web应用程序通信的规范。

## Pygame

本章介绍Pygame库，如何使用它，简短教程、示例以及部署选项。

# 如何使用本书

学习Python最多只需6章即可相对快速地掌握。我用简单的术语解释一切，并提供练习。为了充分利用本书，建议你亲自输入所有代码。没有比排查自己的代码更能学会如何处理拼写错误的经验了。

# 约定

Python代码片段使用斜体和较小的字体显示。大多数结果或相应输出均采用相同格式。部分代码可能被截断。类似于以下内容的省略号或注释（#...）表示存在非阐述要点所必需的代码区域。

# 代码和勘误

将本书中的示例视为不包含穿插散文的完整程序很有用。你可以在我们的网站上找到本书中所有代码片段的源代码：
http://www.rapidpythonprogramming.com。

书中发现的任何错误的更正都可以在网站上找到。

# 致谢

如果没有我生命中许许多多人的指导和支持，这本书就不可能完成。

感谢我的朋友们，他们在我穿越竞争激烈的计算机技术行业的种种考验和磨难中始终鼓励我。他们总是提醒我要保持专注并相信自己。

感谢Dennis Feick，在过去7年作为程序员的最艰难经济时期，他始终对我家人怀有持久的信任。

感谢我认识并合作过的优秀程序员：Dan White和Daniel Yount在这方面都非常有帮助且鼓舞人心。多年来我很感激他们的指导。与他们合作是一种愉快的经历。

感谢我的家人Rachel、Olaf和Mackenzie，他们一直支持我，忍受了我作为作家在兼职多份工作时的深夜工作、加班和牺牲。

# 作者

William Gunnells从10岁开始就组装电脑。虽然硬件是他的热爱，但他喜欢通过软件利用各种硬件功能。过去30年里，硬件发生了巨大变化。市场想要更小、更快、更好的产品。软件也是如此。Python更小、更快、更好。作为一名拥有25年以上经验的程序员、网络工程师和安全工程师，他从零开始设计和构建使用开源工具的全方位解决方案，以满足目标市场的企业标准。他多样化的背景如下：

### 网络渗透

对缓冲区溢出、竞争条件、协议劫持、重放攻击、隐蔽攻击、网络嗅探、密码破解、拒绝服务攻击、欺骗、隐蔽信道、网络隧道、连接跳转、系统调用劫持和“用户层rootkit”有工作知识。对TCP/IP和网络攻击场景有集中知识。

### 编程

他精通shell脚本（bash、CSH）、C、Perl、Python、PHP、GNU调试器和构建工具（Automake、Autoconf、Libtool）、版本控制（CVS、RCS）、Perforce、GIT和SVN，在大型开发项目中拥有丰富经验。在非对称和对称密码的应用方面经验丰富。他为OpenBSD和Linux可加载内核模块（LKM）开发了自定义代码。有使用Queue、Libnet、Libpcap、Pthreads和Ncurses API的经验。在网络协议的理论和实际实现方面进行了广泛研究：[R]ARP、DNS、IPv4 IPv6、ICMP、GMP、OSPF、RIP、TCP、UDP和SNMP。在Web开发（CMF、CRM、ERP）、Web语言、HTML、Python、PHP、XML、CSS、MySQL、Postgres、Gadfly和SQLite方面拥有丰富经验。

### 网络安全与取证调查：

在AIX、BSD(i)、IRIX、HPUX、Linux、SCO、Solaris、Snort入侵检测系统方面拥有丰富经验。配置和管理Checkpoint、IPF、OpenBSD PF、Iptables、Cisco（ASA、ASAFWSM、ASASM）和Raptor防火墙。他拥有丰富的技术写作经验，记录了许多受威胁场景下的操作系统，拥有企业环境的广泛取证分析和评估经验、调查程序和文档。

- 网站后端开发
- 响应式Web工具开发
- 内容管理系统
- WordPress主题集成
- Drupal主题集成
- 移动平台开发
- 可用性测试
- Django Python集成
- Python开发
- 内容管理框架创建
- 分析
- 社交媒体
- 嵌入式系统开发
- ADC系统开发

闲暇时，他为小合同编写Web应用程序，钻研新技术，并设计赌博软件。

# 1 简介

## 1.1 简介

Python编程社区正在迅速增长。越来越多的人要么迁移到Python，要么将其作为第一门高级编程语言。其多种编程范式的特点使其成为更容易学习的第一门语言，因为它让你从关注语言本身转向更多关注问题解决。Python在多种操作系统（包括嵌入式系统）上具有高度可移植性。它也是`` Open Source''，可以自由分发。

本书可供经验丰富的程序员或绝对初学者使用。





语言的复杂度会逐步递进，但概念将始终保持简单易懂。读者不受任何先前特定概念的限制。所有概念和示例都可以轻松修改和重复使用。你将能够快速上手 Python 的高级特性。

就业市场对新产品开发的快速交付提出了更高要求。Python 也正在游戏市场中成为一股强大力量，在游戏开发周期的各个环节（如渲染、解析、统计和核心开发）中广泛应用。Python 可以通过 C/C++ 轻松扩展以提升速度和性能。它在学术界（科学、数学、工程、模拟及其他计算实验）中被大量使用。Python 最大的卖点是其庞大的预编写工具库。以下是工具亮点，约占实际存在工具的 10%。

- **集成开发环境** - Boa Constructor, 一个跨平台的 Python IDE - EasyEclipse, 一个用于 Python 和其他语言的开源 IDE。
- **应用程序** - BitTorrent 原始客户端及其他衍生版本 - Gajim, 一个即时通讯客户端 - Resolver One, 一个电子表格。
- **Web 应用程序** - 一个 feed 聚合器 (Planet)，一个用户友好的内容管理系统 (Plone)，一个 bug 跟踪系统 (Roundup)。
- **视频游戏** - Civilization 4 使用 python 处理其大部分任务，Eve “online” 使用 Stackless Python。PyGame 拥有大量用纯 Python 编写的游戏。
- **Web 框架** - CherryPy 是一个面向对象的 Web 应用程序服务器和框架，Django 是一个 MVC (模型、视图、控制器) Web 框架，Zope 是一个常用于构建内容管理系统的应用程序服务器。
- **图形框架** - Pygame 为 Simple DirectMedia Layer (SDL) 提供 Python 绑定，Pyglet 是一个用于 Python 的跨平台窗口和多媒体库，PIL (Python Imaging Library) 是一个用于处理图像的模块，Soya 3d 是一个用于 Python 的高级 3D 游戏引擎。
- **GUI 框架** - PyGTK 是一个使用 GTK+ 的流行跨平台 GUI 库，PyQt 是另一个使用 Qt 的跨平台 GUI 库，wxPython 是 wxWidgets 的移植版，也是一个用于 Python 的跨平台 GUI 库。
- **科学包** - BioPython, 一个 Python 分子生物学套件。SciPy 是一个科学和数值例程库。
- **数学库** - matplotlib, 一个提供类似 MATLAB 的绘图和数学函数的扩展。NumPy 是一个语言扩展，添加了对大型快速多维数组和矩阵的支持。
- **额外开发包** - Cheetah, 一个基于 Python 的模板引擎和代码生成工具，mod python 是一个 Apache 模块，允许将 Python 脚本与 Apache Web 服务器直接集成，Twisted 是一个用于 Python 的网络框架。
- **作为脚本语言嵌入** - GIMP- (图形图像处理程序)，Blender, 3D 图形程序，Inkscape 是一个图形程序，Poser 是一个使用 PoserPython 工具集的 3D 渲染和动画软件程序。
- **商业用途** - Google 使用 Python 处理许多任务，包括 Web 应用的后端，Maya 是一个专业的 3D 建模器，NASA 正在使用 Python 实现 CAD/CAE/PDM 存储库和模型管理、集成及转换系统。
- **Python 实现** - IronPython, 用于 .NET 和 Mono 平台的 Python - Jython, 用 Java 编写的 Python - Stackless Python, 具有协程的 Python。

本书的独特之处在于从初级到中级编程的过渡。在本书中，当引入 Web 应用程序和 GUI 等新主题时，这种过渡会发生多次。你将重新审视编程的基础方面，以简化新模块的学习，而不是假设你已经精通之前讨论的技术。最重要的是，你将学习将代码转换为其他编程风格和技术的能力；这将使在重复使用可重用代码时轻松采用任何风格或方法。Python 还有一个名为 PEP (Python Enhancement Program) 的增强计划，其中包含进一步增强 Python 编程语言的潜在提案索引。Python 正在向 3.x 演进，其中包括关于向后兼容性的次要更改。本书末尾的一章将专门介绍兼容性更改和迁移。

### 1.1.1 历史

Python 由 Guido van Rossum 在 20 世纪 80 年代末于荷兰 CWI 创建，是 ABC 编程语言的继任者。Python 被重新设计为多范式编程语言，使程序员能够采用多种编程风格，如面向对象编程、结构化编程、函数式编程、面向切面编程和元编程。

### 1.1.2 安装

强烈建议你使用 Linux 作为学习和使用 Python 的主要平台。不过，你并不受限制。几乎所有事情都可以在 Microsoft Windows™ 或 Apple Macintosh™ 上完成，且问题不大。

### 1.1.3 Windows

访问 http://www.python.org/download，你将找到 Windows 的安装程序。选择所有安装组件。如果你希望在 Microsoft Windows™ 命令行中使用 Python，则需要适当设置 PATH 变量。对于 Windows™ 2000、XP、2003、Vista、2008 等，请单击“控制面板” -> “系统” -> “高级” -> “环境变量”。在“系统变量”部分，单击名为 PATH 的变量，然后选择：编辑并添加；将 C:\Python27 添加到行尾。请选择合适的目录名称。例如：可能是 C:\Python2.7x

### 1.1.4 Linux

大多数 Linux 发行版默认预装了 Python。不过，你可能需要安装额外的包，例如文档。例如，在 Knoppix 或 Debian 上运行以下命令：

```
sudo apt-get install python27-doc
```

选择默认选项后，你将安装 Python 核心文件，包括文档，如交互式帮助和手册页。你可以通过命令行使用“python -V”验证 Python 版本，如下所示。

```
$ python -V
Python 2.7.9
```

### 1.1.5 编辑器

选择编辑器对于脚本的成功开发至关重要。你必须完全熟悉自己的编辑器，并充分了解它如何写入文件。例如，在 Microsoft Windows™ 记事本中编写的脚本，在将文件移植到 Linux 或 BSD 操作系统时可能会出现多个问题。这些文件可能在每条语句上都有回车符问题 Control-M (^M)。你需要手动删除每条语句中的它们，或者进行全文查找和替换，这可能很棘手，因为你需要一个转义码来查找它。转义码是 (0xD) 或 (\x0D)。不过，你可以通过使用兼容的编辑器来避免这些问题。

### 1.1.6 区分大小写

你可能已经注意到 Microsoft Windows™ 不区分大小写。然而，在 Unix 变体操作系统或 Linux 上，执行脚本时需要更加具体。例如，在命令提示符下输入“python”将列出以下内容：

注意：要退出解释器，请按 "Ctrl-D" 然后按回车，或键入“exit()”。

```
$ python
Python 2.7.6 (default, Mar 22 2014, 22:59:56)
[GCC 4.8.2] on linux2
Type "help", "copyright", "credits" or "license" for more information.
>>>
```

大写 Python 将显示如下错误：

```
$ Python -bash: Python: command not found
```

如果你在 iOS 上使用 Python，Apple 接受大写的“Python”，你不会看到错误。

### 1.1.7 其他包

你将在后续章节中根据需要学习如何下载以下包：

- python-doc - 高级面向对象编程的文档。
- python-docutils - Python 文档的实用工具。
- python2.7-doc - 高级面向对象语言的文档。
- python-django - 高级 Python Web 框架 python-gtk2 - GTK+ 小部件集的 Python 绑定。
- python-sqlite - SQLite 2 的 Python 接口（目前已包含在 2.6 中）。
- python-tk - Tkinter - 使用 Python 编写 Tk 应用程序 python-pygame，以及使用 Python2.7x 编写游戏应用程序。
- python-wxWidgets – 使用 Python 编写 Wx 应用程序。
- zope3 – Web 应用程序框架。

### 1.1.8 版本

在本项目开始时，所有应用程序都使用 Python 2.7 版本编译。在本项目完成之前，所有应用程序都使用 Python 2.8 版本编译和测试。代码将在 Python 3.x 中工作，只需进行次要更改，例如：print 语句。这里几乎所有内容都向后兼容，如果你熟悉次要的语法更改，可以轻松地将其转换为 Python 3。不要让 Python 的版本分散你的注意力。这些更改通常非常小。请参见下面的两个示例：

- Python 2.2x 是：print variable。
- Python 3.x 是：print(variable)

- 请访问 http://www.wiki.python.org/moin/Python2orPython3

### 1.1.9 安装和配置

强烈建议你选择自己熟练使用的操作系统。假设你对自己的操作系统以及如何通过命令行执行程序有清晰的理解。

### 1.1.10 Python 交互式提示符

对于 Microsoft Windows™ 用户，Python 交互式解释器可以通过 DOS 提示符或通过“IDLE”（交互式开发环境）程序执行。





要启动交互式解释器，在Windows的命令行或shell提示符，或Linux的xterm，或iOS的Terminal中输入"python"。
应出现以下信息：

```text
knoppix@Microknoppix:~$ python
Python 2.5.2 (r252:60911, Jan 4 2009, 17:40:26) [GCC 4.3.2]
on linux2 Type "help", "copyright", "credits" or "license"
for more information.
>>>
```

你可以立即开始输入你的程序

```python
>>> print 'I am learning python'
I am learning python
>>>
```

请注意python区分大小写。Print会给你一个无效语法错误。

```text
>>> Print 'hello'
File "<stdin>", line 1

    Print 'hello'

          ^

SyntaxError: invalid syntax
>>>
```

要退出解释器，按"Ctrl-D"然后回车，或输入“exit()”。

### 1.1.11 制作Python脚本

你可以使用编辑器创建脚本。如果你使用Microsoft Windows™，我建议你使用IDLE或editpad来创建脚本。你可能需要从 http://www.editpadpro.com 下载editpad。如果你使用Linux，我建议使用VIM作为编辑器或iOS上的Sublime。打开你的编辑器，创建一个新文件，并在编辑器中输入以下内容：

```python
print 'I am learning python'
```

将文件另存为 first.py

文件保存后，你可以在命令行或终端中输入以下内容：

```text
knoppix@Microknoppix:~$ python first.py
I am learning python
knoppix@Microknoppix:~$
```

一个合适的脚本应包括解释器路径、描述、文件名以及可能涉及的其他文件。在Windows™操作系统上使用python时，不需要解释器路径。

```python
#!/usr/bin/python
# program name first.py
print 'I am learning python'
```

使用上图中的信息编辑文件，然后保存并关闭文件。如果你在Linux系统上，需要更改文件权限以使其成为可执行程序。

```text
knoppix@Microknoppix:~$ chmod a+x first.py
```

然后你可以按以下方式执行程序：

```text
knoppix@Microknoppix:~$ ./first.py
I am learning python
knoppix@Microknoppix:~$
```

注意#!哈希或数字符号和感叹号。在Unix或Linux中，它被称为“explode”、“bang”或“sha-bang”，是执行shell或解释器的关键。第一行之后的任何内容都被视为代码或注释。注释使用哈希（#）符号指定。在Windows™上，Python解释器的路径例如为 c:\python27\x\python.exe。你也可以省略第一行中的(#!)。Python内置解释器还有一个名为help()的出色交互功能。要启动交互式解释器，在命令行或shell提示符处输入"python"：

```text
knoppix@Microknoppix:~$ python
Python 2.5.2 (r252:60911, Jan 4 2009, 17:40:26) [GCC 4.3.2] on
linux2 Type "help", "copyright", "credits" or "license"
for more information.
>>> help()
Welcome to Python 2.7! This is the online help utility.
If this is your first time using Python, you should definitely
```

check out the tutorial on the Internet at http://www.python.org/doc/tut/. Enter the name of any module, keyword, or topic to get help on writing Python programs and using Python modules. To quit this help utility and return to the interpreter, just type "quit". To get a list of available modules, keywords, or topics, type "modules", "keywords", or "topics". Each module also comes with a one-line summary of what it does; to list the modules whose summaries contain a given word such as "spam", type "modules spam". help>

在Internet上查看 http://www.python.org/doc/tut/ 中的教程。输入任何模块、关键字或主题的名称，以获取编写Python程序和使用Python模块的帮助。要退出此帮助实用程序并返回到解释器，只需输入"quit"。要获取可用模块、关键字或主题列表，请输入"modules"、"keywords"或"topics"。每个模块还带有一行说明其功能的摘要；要列出摘要中包含给定单词（如"spam"）的模块，请输入"modules spam"。help>

要退出帮助模式，输入'q'，它会将你带回解释器模式>>>。使用此交互式帮助，你可以了解Python中几乎任何内容，例如：

```python
>>> help('str')
```

将打印出“str”或字符串的文档。

要获取模块或关键字列表，请输入'modules'。编译需要一分钟，但会提供模块列表。如果你想了解特定模块，请选择下面显示的两种格式之一。

```python
>>> help('module-name') or
help> module-name.
```

### 1.1.12 总结

在本章中，你学习了如何使用交互式解释器、如何创建和执行脚本，以及如何激活交互式帮助模块。

### 1.1.13 练习

- 1. 使用交互式解释器浏览上面的示例。
- 2. 创建一个脚本来打印所有模块列表，并将该列表重定向到名为"python-modules.txt"的文件。
- 3. 创建另一个脚本来打印print模块，并重定向到名为"python-print.txt"的文件。

# 2 字符串 – 运算符 - 条件

### 2.0.14 字符串

### 单引号

你已经写了你的第一个字符串 print 'I am learning python'。接下来，打开命令提示符或终端，并将以下字符串输入到解释器中：print 'It's my python'。你应该会收到一个错误。这是因为多了一个单引号。现在尝试使用称为反斜杠 (\) 的转义键：print 'It's my python'。如果你需要反斜杠，例如在 'the good \ the bad \ the ugly' 中，只需添加一个额外的转义键 (\)。

```python
>>> print 'the good \ the bad \ the ugly'
```

the good \ the bad \ the ugly

### 双引号

如果需要，在单引号和双引号之间切换，你的脚本可能看起来会好一些。

```python
>>> print "It's your python"
```

It's your python

### 三引号 ("" 或 """)

在进入三引号之前，请记住你也可以创建类似 'this' 的字符串。

```python
>>> 'this'
```

'this'

我们可以创建字符串，但实际上不需要对它做任何事情。解释器会告诉你它是什么。接下来，将以下内容输入到解释器中。（确保在前后各输入3个单引号）。警告：双引号和单引号一起使用会产生不同的错误。

```python
>>> """line 1
... line 2"""
```

'line 1\nline 2'

注意(\n)用于换行。在前面加上print尝试一下，它会将字符串放在两行上。

```python
>>> print """line 1
... line 2"""
line 1
line 2
```

如果你输入"\n"，以下字符串将显示在新行上。

```python
>>> print 'T\nngo'
T
ngo
```

使用>>>"""结果会相同。现在是一个带有一些小更改的原始字符串。在解释器中尝试一下。

```python
>>> r'string'
'string'
>>> r'string\string2'
'string\\string2'
>>> r"string\\string2"
'string\\\\string2'
>>> print r"string\\string2"
string\\string2
>>> r'''string\\string2'''
'string\\\\string2'
>>> print r'''string\\string2'''
string\\string2
```

最后一个示例是为了表明，随着脚本未来向复杂性发展，你可以测试你的表达式。随着你的进步，上面的字符串示例会变得更加明显。在3.2.3节中，有一个在同一行print语句中打印字符串、整数或浮点数的示例。

### 2.0.15 变量和赋值

赋值必须以字母（大写或小写）或下划线 (_) 开头。第一个字母或下划线后可以使用数字。以下是一些示例。请逐个尝试以了解效果。

```python
>>> var1=1
>>> print var1
1
>>> a=2
>>> print a
2
>>> b,c=3,4
>>> print b,c
3 4
>>> s = 'string'
>>> print s
string
>>> s
'string'
```

### 2.0.16 运算符、顺序、缩进

这些是最常用的运算符。其余的列在附录中。
表0.1：

### 常用运算符

| 运算符 | 名称 | 示例 |
|---|---|---|
| + | 加法 | 2+2 等于 4 |
| - | 减法 | 4-2 等于 2 |
| * | 乘法 | 2*6 等于 12 |
| / | 除法 | 6/2 等于 3 |
| % | 取模 | 8%3 等于 2 |
| < | 小于 | 8<4 为 false |
| > | 大于 | 8>4 为 true |
| <= | 小于或等于 | 8<=4 为 false |
| >= | 大于或等于 | 8>=4 为 false |
| == | 等于 | x=2; x==2 为 true |
| != | 不等于 | x=2; x!=3 为 true |
| ** | 幂 | 2**2 等于 4, 2**3 等于 8 |

输入以下表达式：

```python
>>> 8+8
16
>>> 8-4
4
>>> 4*2
8
>>> 8/2
4
>>> 2+3*8
26
>>> 2/3
0
>>> 2.0/3.0
```





0.66666666666666663

请注意，在等式 2+3*8 中，乘法优先于加法。你可以通过使用括号来改变顺序，(2+3)*8 结果为 40。另请注意 2/3 结果为 0。由于它是整数，它会返回相应的整数。如果你知道表达式会产生小数位，那么请从一开始就提供小数，否则你会损坏输出。

### 2.0.17 陷阱

你可能已经注意到，通过上面的示例，你可能会遇到许多陷阱。截断和转换是损坏的主要原因。在部署之前，请务必先测试你的工作。

### 2.0.18 整数转换

```python
>>> number=1234
>>> int(number)
1234
>>> int(12.34)
12
>>> round(12.34)
12.0
>>> oct(number)
'02322'
>>> hex(number)
'0x4d2'
>>> print 2**256
11579208923731619542357098500868790785326998466564
0564039457584007913129639936
>>> x=1234567890L
>>> y=3489493838
>>> x+y
4724061728L
>>> x**x
1524157875019052100L
>>> x*y
4308017044747661820L
```

如你所见，“python”原生支持大整数。但是，你可能会看到如上示例中列出的“L”标记。这实际上取决于操作系统。

## 2.1 条件与缩进

### 2.1.1 流程控制 if/else

help("if")
if 语句用于条件执行：请勿输入以下内容。

```
if stmt ::= "if" expression ":" suite
   ("elif" expression ":" suite)*
   ["else" ":" suite]
```

### 2.1.2 for 循环

help("for")
for 语句用于遍历序列（如字符串、元组或列表）或其他可迭代对象的元素。语法如下：

```
for_stmt ::= "for" target_list "in" expression_list ":" suite
   ["else" ":" suite]
```

### 2.1.3 while 循环

while 语句用于在表达式为真时重复执行。同样，语法如下。

```
while_stmt ::= "while" expression ":" suite
   ["else" ":" suite]
```

### 2.1.4 示例

现在我们可以了解一些关于流程和条件的知识。你可以使用交互式解释器，但请记住，如果你提前退出并稍后重新连接，则需要再次重新初始化 x=3 来测试条件。推荐的方法是将此内容输入到名为“conditions.py”的文件中。使用你喜欢的编辑器，使用以下命令运行它：“python ./conditions.py”。

请注意缩进！

```python
x=3
if x < 4:
   print "x is less then 4 x is ",x
if (x < 4 or x > 2):
   print "x is less then 4 and greater than 2, x=", x
    if x == 1:
        print "Item 1 - true value", x
    elif x == 2:
        print "Item 2 - true value", x
    elif x == 3:
        print "Item 3 - true value", x
    else:
        print "Default option if none listed", x
    for i in [1,2,3,4,5,6,7,8,9,10]:
        print "Iteration #", i
    for i in range(5):
        print i # note this prints up to 4
    while (x< 10):
        print "The while iteration is.", x
        x=x+1
```

缩进可以是空格或制表符。无论你选择哪种，都将设置脚本其余部分的缩进级别。运行“conditions.py”后，请随意编辑它并更改值。你可以删除缩进并阅读错误。凭借你所学的知识，你可以计算几乎任何算法。当然，输入函数和方法将完善你的知识，可以在下一章中找到。

### 2.1.5 条件与缩进

你可以使用交互式解释器或继续使用你喜欢的编辑器。将以下数据输入到名为 **“conditions.py”** 的文件中。
**请注意缩进！**

```python
    x=3
    if x < 4:
        print "x is less then 4 x is ",x # notice the space (is ",x)
    if (x < 4 or x > 2):
        print "x is less then 4 and greater then 2, x=", x # notice (x=", x)
    if x == 1:
        print "Item 1 - true value", x
    elif x == 2:
        print "Item 2 - true value", x
    elif x == 3:
        print "Item 3 - true value", x
    else:
        print "Default option if none listed", x
```

结果如下：

- *x 小于 4，x 为 3*
- *x 小于 4 且大于 2，x= 3*
- *项目 3 - 真值 3*

标准迭代：

```python
for i in [1,2,3,4,5]:
    print "Iteration #", i
```

结果：

- *迭代 # 1*
- *迭代 # 2*
- *迭代 # 3*
- *迭代 # 4*
- *迭代 # 5*

遍历范围：

```python
for i in range(5):
    print i # note this prints up to 4
```

结果：

- *0*
- *1*
- *2*
- *3*
- *4*

请注意，它从 0 到 4。你可以通过设置额外参数 range(1,5) 来更改起始位置，这样它将从 1 开始并以 4 结束。

```python
while (x< 10):
    print "The while iteration is.", x
    x=x+1
```

结果为：x 初始化为 **3**

- *while 迭代为。3*
- *while 迭代为。4*
- *while 迭代为。5*
- *while 迭代为。6*
- *while 迭代为。7*
- *while 迭代为。8*
- *while 迭代为。9*

请注意，缩进非常重要，可以是空格或制表符。
你首先选择的将为脚本其余部分设置键或级别。
请更改“conditions.py”中的一些值以获得不同的结果。

### 2.1.6 总结

在本章中，你将学习字符串的工作原理，以及如何将数字或字符串提供给变量和运算符。凭借迄今所学的知识，你可以计算几乎任何算法。但是，如果使用函数（方法），事情会更容易。这将在后续章节中讨论。

### 2.1.7 练习

图 0.1：
温度公式

摄氏度转华氏度公式 c* (9 /5) +32=x
此用例的 python 代码可以简单为 (c*9/5+32)

1. 使用交互式解释器浏览上面的示例。
2. 编写一个程序来计算 20 摄氏度并转换为华氏度。
3. 继续上一个练习，使用变量 'c' 在一行中计算摄氏度转华氏度，在另一行中计算华氏度转摄氏度。
4. 使用交互式解释器浏览上面的示例。
5. 创建一个程序，打印分配给变量 's' 的你的名字。
6. 将你的名字乘以 5，每次打印名字时换行。
7. 继续上一个练习，将变量 5 赋值给 x，并将 's' 乘以 'x'。
8. 使用交互式解释器浏览上面的示例。
9. 仅使用 c=20, c=25, c=30, c=40 打印摄氏度到华氏度的温度列表。
10. 如果温度超过 90 F，打印 (它很热)；如果温度低于 70 F，打印 (它很凉爽)；否则打印 (正好合适)。

# 3 输入 – 数据结构、模块

## 3.1 输入函数

### 3.1.1 input()

创建一个名为 'input.py' 的文件，包含以下两行。使用 'python ./input.py' 执行程序并输入数字 '2'。接下来，再次运行并输入字母 'd'。

```python
#input.py
x = input("Enter a number: ")
print "The square of number is", x*x
```

运行 'python input.py' 时的结果：

```
Enter a number: 2
The square of number is 4
```

再次输入 'python input.py'：

```
Enter a number: d
Traceback (most recent call last):
  File "input.py", line 1, in <module>
    x = input("Enter a number: ")
  File "<string>", line 1, in <module>
NameError: name 'd' is not defined
```

如你所见，'d' 未定义，因此程序崩溃！如果在代码中定义了 'd' 呢？创建一个包含以下内容的新文件并保存为 'input-hack.py'。

```python
#input-hack.py
d=5
x = input("Enter a number: ")
print "The square of number is", x*x
```

运行程序时，你现在可以输入任何数字，当你输入字母 'd' 时，它已经定义并应返回 25。'input()' 函数非常危险，因为它使用 'raw_input' 并使用 'eval()' 将数据转换为数字。再次运行程序并输入 2+2。它应返回 16。

如果将代码从 'x*x' 更改为 'x+x'，并再次使用以下内容运行脚本：



'raw_input()' 如下一个示例所示。你选择的字符串将被复制两次。这是一个警告，建议你不要使用 'input()'，因为它可能会在结果中造成不一致，并提供黑客攻击代码的机会。

### 3.1.2 raw_input()

让我们创建另一个文件 'rawinput.py'

```python
#rawinput.py
x = raw_input("Enter a number or string: ")
print "you entered ", x
```

请测试结果，你会注意到一致性更好。通过检查错误，可以进一步改进：将 'x' 替换为 'x*x'，当你输入一个数字时，你会得到一个 'TypeError'：无法将序列乘以非 int 类型的 'str'。

### 3.1.2.1 猜数程序

```python
#guess.py
number = 10
guess = int(raw_input("Enter a number between 1 & 20: "))
if guess == number:
    print 'Congrats! Correct number is', number
elif guess < number:
    print 'No, try a little higher'
else:
    print 'No, try a little lower'
```

猜数程序将 'raw_input' 包装为名为 'int' 的整数。因此，在你输入数字并按回车后，字符串会被转换为整数。如果你将 'raw_input()' 改为 guess = raw_input("Enter an integer between 1 and 20: ")，'if else' 语句将尝试处理字符串，并默认执行最后的 else 语句。

你可以按照以下方式使用 while 语句包装此代码：

```python
#whileguess.py
number=10
while True:
    guess = int(raw_input('Enter a number between 1 & 20: '))
    if guess == number:
        print 'Congrats! Correct number is', number
        break
    elif guess < number:
        print 'No, try a little higher'
    else:
        print 'No, try a little lower'
```

注意，我添加了 break 语句，如果值为真，它将退出循环。

### 3.1.3 声明函数

最常见的声明函数是一个简单的 'hello' 语句。

```python
#hello.py
def hello():
    print "Hello"
    return
hello()
```

你使用 'hello()' 调用该函数。一个更实用的函数是处理数字的平方。

```python
def square(x):
    return x*x
print square(2) # call the function
```

你可以使用 'raw_input' 扩展此函数。

```python
#inputfunction.py
def square(x):
    return x*x
x = int(raw_input("Enter a number "))
print "input without function ",x
print "input with function ",square(2)
```

这也是局部变量与全局变量的一个温和示例，square 是函数的局部变量，而输入是全局变量。

### 3.1.4 带参数的函数

```python
#function with parameter
#functionpar.py
def areaSquare(a,b):
    return a*b
print areaSquare(2,3)
z=4
y=2
print areaSquare(z,y)
```

### 3.1.5 带默认参数的函数

带默认 'args' 的函数：

```python
#functionarg.py
def tableLeaf(a,b=5):
    return a*b
print tableLeaf(5,10)
print tableLeaf(5)
```

以下是另一种编写方式，可能更容易让其他人理解。

```python
#functionarg.py
def tableLeaf(a,b=5):
    print "area of table.:", a*b
tableLeaf(5,10)
tableLeaf(5)
```

另一个带输入的示例。

```python
#functionarg-input.py
def tableLeaf(a,b=5):
    print "area of table.:", a*b
x = int(raw_input("enter a number: "))
tableLeaf(x)
```

你可以通过添加另一个 'raw_input' 并将其赋值给 'y' 来扩展此功能。然后调用 'tableLeaf(x,y)'。

## 3.2 数据结构

### 3.2.1 help(list)

列表的功能非常广泛，从计算列表中的项目到插入、删除、追加和排序。大约有 50 个属性可用于操作列表。

```python
#mylist.py
mylist = ['cpu', 'monitor', 'printer', 'keyboard', 'mouse']
print 'mylist contains the following:',
for i in mylist:
    print i
print "I have", len(mylist), 'items in mylist'
print "I am adding ink to mylist"
mylist.append('ink')
print "mylist append: ",mylist
mylist.sort()
print "mylist sorted: ",mylist
print "first item in mylist: ",mylist[0]
print "second item in mylist: ",mylist[1]
del mylist[1]
print "removed second item in mylist: ",mylist
```

### 3.2.2 help(tuple)

元组与列表类似，但像字符串一样是不可变的。当你确定它们不会更改时，会使用它们。

```python
#mytuple.py
mytuple = ('pen', 'pencils', 'paper')
print 'mytuple contains: ',mytuple
print 'I have',len(mytuple), 'in mytuple'
drawer = ('ruler', 'paperclips', mytuple)
print 'mytuple and drawer contain: ',drawer
print 'first item in first tuple is : ',drawer[2][0]
```

### 3.2.3 打印语句中的元组

以下属性：“%s” 用于字符串，“%d” 用于整数，“%f” 用于浮点数，默认保留 6 位小数。

```python
#tupleprint.py
book = "Wheel of Time Dragon Reborn"
cost = 45.9
print 'This %s book is %d' % (book, cost)
print 'This %s book is %f' % (book, cost)
print 'This %s book is %6.4f' % (book, cost)
print 'This %s book is %6.2f' % (book, cost)
```

### 3.2.4 字典

help('dict')

字典就像一个地址簿。本示例将使用库存系统。

```python
#inventory.py
inv = {'monitors': 'two', 'printers': 5, 'keyboards':3}
print inv["printers"]
inv["printers"] = 6
print inv["printers"]
print inv
del inv["keyboards"]
print inv
for i,j in inv.iteritems():
    print i,j
```

### 3.2.5 序列

序列的主要特性是能够直接访问索引中的项目或对其进行切片。

```python
#seq.py
x = ["monitor", "keyboard", "cpu", "printer","mouse","paper",
     "cables","laptops"]
print x[0]
print x[0:1]
print x[2:5]
print x[:4]
print x[4:]
print x[-4:]
```

### 3.2.6 关于字符串的更多内容

Python 中的一切都是对象，尤其是字符串。字符串属于类 'str(object)'。

以下是最常用的功能：

- find(...)
- join(...)
- split(...)
- startswith(...)

基本字符串操作：

**请注意缩进！**

```python
#string.py
mystring = "Learning Practical Python"
if 'earning' in mystring:
    print 'found earning'
else:
    print 'did not find string pattern'
if mystring.startswith('Learn'):
    print 'found Learn startswith'
if mystring.find('earn') != -1:
    print 'found earn with find'
change = mystring.split()
print change
delimit = ','
new = delimit.join(change)
print new
comm = new.split(':')
print comm
```

## 3.3 模块

Python 自带大量模块库，可用于从数据库编程、Web 编程到图形和游戏等各种任务。模块是一个包含为重用而定义的函数和变量的文件。最早使用的模块之一是 string 模块，它包含一系列旨在操作字符串的函数。要使用模块，请按以下方式导入它：

```
import string
```

当然，string 是标准库。你可以在另一个文件中构建并保存函数，然后使用 import 加载它们。确保要导入的文件具有 'py' 扩展名。例如，这两个文件：

```python
#hellomodule.py
def hello():
    print "hello"
```

创建另一个文件 'helloprog.py' 并添加以下内容：

```python
#helloprog.py
import hellomodule
hellomodule.hello()
```

然后运行 'python ./helloprog.py'。它应该打印出 'hello'，并且还会创建一个名为 'hellomodule.pyc' 的新文件：'.pyc' 是字节编译文件。它会预编译导入的文件，以便重复使用时加载速度更快。这很有用，因为导入库的加载时间取决于库以及你使用的计算机资源。

### 3.3.1 sys 模块

这是一个重要模块，在处理参数列表时经常使用。

```python
# arg1.py
import sys
print "script name", sys.argv[0]
#print "script arg", sys.argv[1]
#print "script arg list",sys.argv[1:]
```

首先按以下方式运行脚本：*'python ./arg1.py'*。然后取消注释 'sys.argv[1]' 并运行 *python ./arg1.py hello*。取消注释最后的 'sys.argv[1:]' 并运行 *'python ./arg1.py 1 d hello'*。

输出：

```
    script name arg1.py
    script arg hello
    script arg ['1', 'a', 'hello']
```

现在你明白了，列表中的第一个字段本身就是脚本名称。循环可以轻松遍历列表。

```python
# arg.py
import sys
for i in sys.argv:
    print i
```

现在运行它：*'python ./arg.py'*

观察它如何遍历列表中的参数。你可以使用 'if' 语句控制列表。

```python
# arg2.py
import sys
if len(sys.argv) > 1:
    print "Number of arguments:", len(sys.argv)-1
    for i in sys.argv[1:]:
        print i
else:
    print "no arguments..."
```

运行上面的代码：*python ./arg2.py arg1 arg2 hello*





如你所见，它使用的是“大于 1”运算符。列表中总是至少包含一个项目，即文件本身。你需要将文件名与参数分开。为此，你需要使用 -1。

### 3.3.2 实际用法

下面是一个实际示例。**请注意缩进！**

```python
# square.py
import sys
def square(x):
    return x*x
x = int(sys.argv[1])
print 'square is %g'% square(x)
```

按如下方式运行程序：'*python ./square.py 4*'，它应返回 16。但是，如果不带参数运行，它会报错。要修复此问题，你可以轻松地在函数 'def square(x):' 之上将下面的 'if' 语句添加到文件中。无需添加 'else' 标签，因为它已经是隐式的。

```python
#square1.py
import sys
def square(x):
    return x*x
if len(sys.argv) !=2:
    print 'Need an integer'
    sys.exit(1)
x = int(sys.argv[1])
print 'square is %g'% square(x)
```

运行以下命令：'*python ./square1.py 4*'，然后再次运行 '*python ./square1.py*'。

'if' 语句用于判断是否存在参数。如果不相等（'!='）则退出。请记住，'sys.argv[0]' 中的第一个字段是文件本身。如果你选择使用多个整数或字符串，脚本将报错。当你发现自己正在使用另一个程序或脚本与 Python 应用程序通信时，使用 'sys.argv' 非常有用。你会惊讶于这种情况在现实世界中发生的频率。这里的目标是，你可以创建需要参数的程序，如果用户没有输入参数，你的代码会捕获它并打印一条说明如何使用程序的帮助语句。

### 3.3.3 from import

你可以同时使用这两种 'from import' 选项，但请注意，这可能会使你的代码难以阅读。例如 'from sys import argv'，你可以使用 'argv' 而不是 'sys.argv'。你可以一次性导入 sys 中的所有名称，如 'sys.exit, sys.path'，方式如下：`from sys import *`。如果在 Windows 上编译，这也可能使可执行文件变大。如果你遵循像 "PEP 8" 这样的编码风格，则需要明确指定，仅导入你计划使用的模块。

### 3.3.4 测试模块

由于所有模块都是对象，你可以（并且应该）在编写时对其进行测试。请确保使用两个下划线，且下划线之间没有空格。例如：**请注意缩进！**

```python
# amodtest.py
if __name__ == '__main__':
    print 'access directly'
else:
    print 'from import'
```

现在运行 'python ./amodtest.py'。

输出：
access directly

运行交互式提示符，并确认你与 'amodtest.py' 在同一目录下。

```
>>> import amodtest
from import
>>>
```

如你所见，当文件被导入时，'else' 语句会打印，因为它不是直接加载的。更实用的方法如下：

```python
# fmodtest.py
def square(x):
    return x*x
if __name__ == '__main__':
    print "testing square(4) directly", square(4)
```

如果直接运行，它应打印出 16。接下来，让我们构建另一个文件并按如下方式导入它：

```python
# testmodf.py
import fmodtest
print "from import square(16)", fmodtest.square(16)
```

请注意，这将仅打印来自 'amodtest.py' 的模块函数 'def square(x)'，之后不再打印任何内容。

### 3.3.5 总结

到此，你可以构建任何想要的算法。拥有创建自定义函数的能力，使你能够在不导入额外库的情况下创建自定义算法。

### 3.3.6 练习

- 1. 使用交互式解释器浏览上面的示例。
- 2. 将 'whileguess.py' 转换为一个函数，并将其命名为 'guess()'。
- 3. 创建一个函数来计算摄氏度，并在用户输入时将其转换为华氏度。使用 while 循环处理温度，直到用户输入 'x' 以退出。
- 4. 使用以下列表（list="I will master strings"）。使用 for 循环打印单词 'master'。

# 4 文件

## 4.1 文件

文件操作变得简单。

### 4.1.1 基础知识

简单的打开示例：

```python
>>> blah=open("data.txt", "w")
>>> blah.write("I am learning python\nI love python\nPython is great")
>>> blah.close()
>>>
```

### 4.1.2 读取数据的变体

文件 'data.txt' 包含以下内容：

*我正在学习 Python*
我喜欢 Python
Python 很棒

文件 'file1.py' 包含以下内容：

```python
#!/usr/bin/python
# file1.py
blah = open("data.txt", "r")
print blah.readlines()
blah.close()
```

结果：

['I am learning python\n', 'I love python\n', 'python is great\n', '\n']

让我们对 'file2.py' 进行如下修改：

```python
#!/usr/bin/python
# file2.py
blah = open("data.txt", "r")
list = blah.readline()
for i in list:
    print i
blah.close()
```

结果：

I
a
m
l
e
a
r
n
...

这里有个需要记住的地方：'list = blah.read()' 作用相同，只不过输出是分行的。尝试用上面的脚本运行一下，并比较它们的区别。

```python
#!/usr/bin/python
# file2.py
blah = open("data.txt", "r")
list = blah.readlines()
for i in list:
    print i
blah.close()
```

结果：

I am learning python  
I love python  
python is great

再次调整 'file3.py'：

```python
#!/usr/bin/python
#file3.py
blah = open("data.txt", "r")
blah.seek(5)
print blah.readline()
blah.close()
```

结果：

learning python

### 4.1.3 解析文件

在之前的章节中，你学习了在非常有限的基础上解析字符串。

本节将提供一个更详细的示例，说明如何以非常简单的方式解析信息。**请注意缩进！**

```python
#!/usr/bin/python
#parse.py
blah = open("data.txt", "r")
list=blah.readlines()
for i in list:
        if 'love' in i:
                new=i
print "print specific line 'love' in file"
print new
change=new.split()
print "print specific list in file as a list"
print change
print "print specific field in list 'love'"
print change[1]
for i in change:
    if 'python' in i:
            wow=i
print "search for specific field in list 'python' to print wow"
blah.close()
```

结果：

```
print specific line 'love' in file
I love python
print specific list in file as a list
['I', 'love', 'python']
print specific field in list 'love'
love
search for specific field in list 'python' to print
python
```

上面的示例演示了仅打印文件中特定行上特定实例的能力，即使文件中单词 'python' 可能出现多次。

### 4.1.4 二进制文件

简单的二进制文件打开示例：

```python
>>> blabbin = open('binary.txt', 'wb')
>>> blabbin.write('write binary data.')
>>> blabbin.close()
>>>
>>> blabbin = open('binary.txt', 'rb')
>>> print blabbin.read()
>>> blabbin.close()
>>>
```

### 4.1.5 Pickle

`help('pickle')`

现在我们可以读写字符串了，那列表、元组和字典呢？

### 4.1.6 让我们来 Pickle

'Pickle' 与数据库及其他一些 Python 框架一起使用，以协助持久数据操作。

```python
#!/usr/bin/python
#apickle.py
import pickle
filePickle = open('pickleFile.txt', 'w')
list = [ 'I', 'love', 'python', 1,2,3, 'ok' ]
list2 = { 'firstname': 'john', 'lastname': 'doe', 1: 'one'}
pickle.dump(list, filePickle)
pickle.dump(list2, filePickle)
filePickle.close()
```

现在查看 'pickleFile.txt' 的内容。用编辑器打开它并查看文件内部：

```
(lp0
S'I'
p1
aS'love'
p2
aS'python'
p3
aI1
aI2
aI3
aS'ok'
a.
...
```

创建 'Ipickle.py' 并添加以下内容：**请注意缩进！**

```python
#!/usr/bin/python
#Ipickle.py
import pickle
filePickle = open('pickleFile.txt')
list = pickle.load(filePickle)
list # used while in idle screen
for i in list:
        print i
dict = pickle.load(filePickle)
dict # used while in idle screen
for i in dict:
        print i
dict['firstname']
for i, j in dict.iteritems():
        print i, j
filePickle.close()
```

结果：

```
I
love
```





```
python
1
2
3
ok
...
```

### 4.1.7 cPickle

cPickle 是 pickle 的一个更快版本，它是 pickle 的 'C' 编译版本。可以轻松按如下方式导入：

```python
import cPickle as pickle
```

下面是一个示例，其本质上是相同的，但在使用 idle 时，使用 'test1' 或 'print test1' 会产生不同的效果：

```python
>>> import cPickle as pickle
>>>
>>> test1 = ('I love python', 1, [1, 2, 3])
>>> test1
('I love python', 1, [1, 2, 3])
>>>
>>> part1 = pickle.dumps(test1)
>>> part1
"(S'I love python'\np1\n(lp1\nI1\naS'2'\naI3\na\ntp2\n."
>>>
>>> print part1
(S'I love python'
p1
(lp1
I1
aS'2'
aI3
a
tp2
.
>>>
```

### 4.1.8 Python with 语句

使用 'with' 语句可以减少文件流的异常处理，避免使用 'try/finally' 代码块。根据 Python 文档，'with' 语句通过 'try...finally' 块来澄清代码，以确保执行清理代码。语法如下：

```python
with expression [as variable]: with-block
```

将对表达式求值，它应返回支持上下文管理协议 '__enter__()' 和 '__exit__()' 方法的对象。

让我们将数据写入文件：

```python
with open('output.txt', 'w') as f:
    f.write("Usual Hello World!")
```

上述 'with' 语句将在嵌套代码块后自动关闭文件。

#### 4.1.8.1 文件处理模式

表 0.1：
文件模式

| Modes | Description |
| --- | --- |
| r | 仅打开文件以供读取 |
| rb | 仅打开文件以供读取二进制 |
| r+ | 打开文件以供读取和写入 |
| rb+ | 打开二进制文件以供读取和写入 |
| w | 仅打开文件以供写入 |
| wb | 仅打开二进制文件以供写入 |
| a | 打开文件以供追加 |
| ab | 打开二进制文件以供追加 |
| a+ | 打开文件以供追加和读取 |
| ab+ | 打开文件以供追加和读取二进制 |

#### 4.1.8.2 文件属性

表 0.3：
文件属性

| Attribute | Description |
| --- | --- |
| file.closed | 如果已关闭则返回 true |
| file.mode | 返回打开文件的访问模式 |
| file.name | 返回文件名 |
| file.softspace | 如果 print 显式需要空格则返回 false，否则返回 true。 |

示例如下：

```python
#!/usr/bin/python
#fileset.py
f = open("dat.txt", "wb")
print "Name the file: ", f.name
print "Closed or open: ", f.closed
print "mode: ", f.mode
print "Softspace: ", f.softspace
```

另请注意，运行此脚本不需要 'dat.txt'。

> > *结果：*
> > 文件名：dat.txt
> > 已关闭或打开：False
> > 模式：wb
> > 软空格：0

### 4.1.9 深度二进制操作

在处理二进制文件时，Python 存在局限性。你可以处理的最小单位是字节。在处理数据流时，这可能会带来挑战。二进制操作超出了本书的范围，并且需要扎实的计算机软件基础。

但你可以使用位运算符来评估值是 True 还是 False。例如：

```python
>>> x=3
>>> x&1!=0
True
>>> x&2!=0
True
>>> x&3!=0
True
>>> x&4!=0
False
```

#### 4.1.9.1 位字符串操作

此示例使用 base2 将字符串转换为二进制：

```python
>>> print int('001101',2)
13
>>> print int('0000011001',2)
25
```

```python
>>> print "0x%x" % int('0011001',2)
0x25
```

请注意，您不需要使用 8 位。上面的示例有 7 位。然而，个位上的 9 采用了 1001，十位上的下一个 001，组成 19。

转换为字符需要最多 8 位的字符串。

```python
>>> print chr(int('1111001',2))
y
>>> print chr(int('1111011',2))
{
```

字符转换为整数。

```python
>>> print int('1111011',2)
123
>>> ord('{')
123
```

转换单个位的另一种方法。

```python
>>> 1<<0
1
>>> 1<<1
2
>>> 1<<3
8
```

十六进制字符串转换为整数

```python
>>> int('0xff',16)
255
```

Python 3 通过在字符串前添加 b'01011' 来支持二进制字面量，以表示二进制字符串。

以下是 bin()、oct() 和 hex() 转换的示例

```python
>>> x=123
>>> bin(x)
'0b1111011'
>>> oct(x)
'0173'
>>> hex(x)
'0x7b'
>>> format(x,'b')
'1111011'
>>> format(x,'o')
'173'
>>> format(x,'x')
'7b'
```

如上所示，'int()' 对象处理很多内容。*help('int')*

> > class int(object)
> >     int(x=0) -> int 或 long
> >     int(x, base=10) -> int 或 long
> > 
> >     将数字或字符串转换为整数，如果未提供参数则返回 0。
> >     如果 x 是浮点数，转换将向零截断。
> >     如果 x 超出整数范围，函数将返回 long 类型。
> > 
> >     如果 x 不是数字或给定了 base，则 x 必须是字符串或
> >     Unicode 对象，表示给定基数中的整数字面量。
> >     字面量可以前面带有 '+' 或 '-' 并被空格包围。
> >     base 默认为 10。有效基数为 0 和 2-36。基数 0 表示
> >     从字符串解释基数为整数字面量。
> >     >>> int('0b100', base=0)
> >     4

### 4.1.10 二进制结构

'struct' 的打包和解包结构。pack() 和 unpack() 需要一个字符串来定义二进制数据的结构。

```python
#mystruct.py
import struct
# i represents integer
# c represents character
bdata = struct.pack("icc", 42, b'A', b'Z')
print(bdata)
# unpack yields a tuple of data
data = struct.unpack("icc", bdata)
print(data)
```

结果：

(42, 'A', 'Z')

struct 模块在 Python 值和表示为 Python 字符串的 'C' 结构之间执行转换。Pack 和 Unpack 需要字符格式来确定结构：

| Format | Type |
| --- | --- |
| x | 无值 |
| c | char |
| b | 有符号 int |
| B | 无符号 int |
| ? | bool |
| h | short int |
| H | unsigned short |
| i | int |
| I | unsigned int |
| l | long |
| L | unsigned long |
| q | long long |
| Q | unsigned long long |
| f | float |
| d | double |
| s | char[] |
| p | char[] |
| P | void * |

以下是读取解析 JPEG 文件并提取大小的示例：

```python
#readjpg.py
import sys
import binascii
import struct
signature=[
binascii.unhexlify(b'FFD8FFD8'),
binascii.unhexlify(b'FFD8FFE0'),
binascii.unhexlify(b'FFD8FFE1')]
with open(sys.argv[1], 'rb') as file:
first_four_bytes=file.read(4)
if first_four_bytes in signature:
    print("JPEG found.")
    else: print("This is not a JPEG file.")
    print first_four_bytes
    print binascii.hexlify(first_four_bytes)
    second=file.read(1)
while (ord(second) !=0xDA):
    while (ord(second) !=0xFF): second=file.read(1)
    while (ord(second) ==0xFF): second=file.read(1)
    if (ord(second) >=0xC0 and ord(second) <=0xC3):
        print binascii.hexlify(file.read(3))
        print struct.unpack('>HH',file.read(4))
```

### 4.1.11 总结

到此，您已具备使用结构化自顶向下方法编程几乎任何东西的能力。Python 作为高级编程语言效果最佳，不适合用于大量二进制数据的低级操作。本节中的二进制示例仅作为参考，由于复杂性，本书后面将不再讨论或使用。

### 4.1.12 练习

- 编写两个文件。一个库函数，用于打开并解析您的文件，查找下面示例文件中 python 的数量。创建另一个文件来导入该库并打印行 (3-6)，并替换每个关键字 'python' 的实例。

示例文件：

```text
I love python
I will master python
python is the greatest
python pays big money
python will set you free
I will make a python script
python will be my future
All my programs will be replaced with python
only python
python python
```





# 5 异常

## 5.1 异常

毫无疑问，你已经见过自己的程序崩溃。每次崩溃发生时，它都会打印出那熟悉的消息 "Traceback (most recent call last):"，后跟你的文件 'name.py'、行号以及一些额外信息，告诉你程序为什么崩溃。归根结底，检查错误既乏味又枯燥。但是，在软件开发职业生涯中继续前进之前，你必须掌握本节的基础知识。请注意，异常并非防止程序崩溃的绝对答案。代码可能非常复杂，有些问题根本无法预测。让我们看一个示例并使程序崩溃：

```python
#!/usr/bin/python
#tro.py
x=int(raw_input("Enter a number: "))
print x
```

使用任意字母（如 'a'）运行程序，你将得到以下结果：

**请注意缩进！**

```text
Enter a number: a
Traceback (most recent call last):
    File "./tro.py", line 3, in <module>
        x=int(raw_input("Enter a number: "))
ValueError: invalid literal for int() with base 10: 'a'
```

该错误是 ValueError。'raw_input' 被 int() 包装。这一行期望一个整数，而你却用一个字母替换了整数。为了引导用户输入正确类型的数据，我们使用以下信息重写 'tro.py'。

```python
#!/usr/bin/python
#tro1.py
try:
        x=int(raw_input("Enter a number: "))
        print x
except ValueError:
        print "You did not enter a number"
```

另一种写法：

```python
#!/usr/bin/python
#tro2.py
try:
    x=int(raw_input("Enter a number: "))
    print x
except:
    print "You did not enter a number"
```

这将被视为对多个异常的捕获全部。但是，这不是良好的编程实践。建议你了解可能发生的不同类型的异常。为常规代码块设置多个异常非常容易。例如：

```python
#!/usr/bin/python
#try3.py
try:
    x=int(raw_input("Enter a number: "))
    print x
except EOFError: print "why did you exit early"
except ValueError:
    print "You did not enter a number"
```

运行此程序（不要输入数字或字母），然后输入 'Ctrl-d' 退出程序。当你提前退出时，你会触发 EOF 错误或 'End Of File'。

### 5.1.1 抛出异常

有些情况下，你希望程序按预期运行，并在需要时仍然抛出异常。你可以创建自己的异常并自行抛出它们。以下演示了如何抛出自己的异常。不要忘记导入 'sys' 包。

```python
#!/usr/bin/python
#raise.py
import sys
def letterror():
    raise RuntimeError('Force the error')
def main():
    letterror()

main()
```

结果（行号可能略有不同）：

**请注意缩进！**

```text
Traceback (most recent call last):
  File "raise.py", line 7, in <module>
    main()
  File "raise.py", line 6, in main
    letserror()
  File "raise.py", line 4, in letserror
    raise RuntimeError('Force the error')
RuntimeError: Force the error
```

但这看起来不够整洁。以下是一个小修改：

**请注意缩进！**

```python
#!/usr/bin/python
#raise2.py
import sys
def letserror():
    raise RuntimeError('Force the error')
def main(num):
    try:
        letserror()
    except Exception, err:
        sys.stderr.write(str(err))
main(0)
```

你对如何打印错误消息有相当大的控制权。例如，你可以用以下内容替换 'sys.stderr.write'：`sys.stderr.write("%s\n" % str(err))`。对象 'sys.stderr' 是 Unix 标准输入、输出和错误管道的一部分。让我们将其付诸实践。以下是一个更实际的示例：

**请注意缩进！**

```python
#!/usr/bin/python
#raise3.py
import sys
def letserror():
    raise RuntimeError('Force the error')
def main(num):
    try:
        if num < 3:
            letserror()
        else:
            blah=num*num
            print "my number is", blah
    except Exception, err:
        sys.stderr.write("%s your number %s is less than 3\n" % (str(err),num))
main(2)
```

如果将 'main(2)' 改为 '3'，它将对你的数字求平方，但如果小于 '3'（< 3），将引发错误，你可以向用户提供详细解释。

### 5.1.2 finally

finally 块保证会运行，即使 try 块引发异常。这使其非常适合清理或 'close()'。例如：

**请注意缩进！**

```python
#!/usr/bin/python
#raise4.py
import sys
def letserror():
    raise RuntimeError('Force the error')
def main(num):
    try:
        if num < 3:
            letserror()
        else:
            blah=num*num
            print "my number is", blah
    except Exception, err:
        sys.stderr.write("%s your number %s is less than 3\n" % (str(err),num))
    finally:
        print "okay I could close the file or end this etc..."
main(2)
```

你会注意到，无论是否引发错误，finally 块都会运行。

### 5.1.3 最佳实践

以上列出了大量示例。至少，基础异常类 'Exception(Base Exception)' 应该被用作处理多种情况的默认解决方案。尝试使用字母、数字或无数据，以及 'ctrl-z'。

```python
try:
    x=int(raw_input("Enter a number: "))
except Exception, e:
    print e
```

### 5.1.4 忽略异常

添加 'pass'，这是一个空操作。

```python
try:
    x=int(raw_input("Enter a number: "))
except Exception, e:
    pass
```

### 5.1.5 总结

请务必掌握异常处理，因为它在排查代码问题时会帮到你，并且很可能提高你的软件开发质量。本节不需要练习，因为你应该在今后继续实践异常处理的实现。

# 6 面向对象编程

## 6.1 面向对象编程

### 6.1.1 简介

迄今为止，你一直使用函数和语句块以过程式方式创建程序。稍作调整，你可以将函数封装到对象中，并深入理解面向对象编程范式的概念。在不知不觉中，你已经在使用面向对象编程的某些方面，但方式是过程式的。

### 6.1.2 对象

到现在为止，你已经熟悉字符串、整数、字典和函数等特性。这些全都是对象。字符串对象具有方法，提供了操作字符串的更多方式。使用“点语法”你可以访问对象的属性，例如 "string A.lower()"。因此，从一开始我们就一直在访问每个对象的方法。你还可以创建对象的新实例，称为实例化。本质上，它们是“数据类型”，可以使用内置函数 'type' 进行测试。

```text
>>> dat='a string'
>>> print type('dat')
<type 'str'>
```

“点语法”很容易应用。检查你的 'type'，你会发现它是一个类字符串对象或 'str(object)'。以下是一个使用 'type' 轻松测试的类对象示例。不要忘记，在类语句后你仍然需要缩进文本。提示：下划线符号之间没有空格。最后，和往常一样，请注意缩进！

```text
>>> class orphan():
...     def __init__(self):
...         self.arg1=arg1
...
>>> print type(orphan)
<type 'classobj'>
>>>
```

对象通过使用属于对象的变量来存储数据。这些变量作为字段属于对象或类。函数的工作方式相同，它们被称为类的方法。因此，基本上字段和方法是类的属性。

### 6.1.3 self 和类

使用关键字 'class' 创建类，例如 "class orphan():". 使其与函数或（方法）不同的是名称指定符 'self'。'self' 的值是名称本身，指对象本身。可以将 'self' 视为 C++ 中的指针。如果你有一个名为 'blahClass' 的类和一个名为 'blahObj' 的类实例。你调用对象的方法，如 'blahObj.method(arg1)'，Python 会将其转换为



"BlahClass.method(blahObj,arg1)"。即使你有一个没有参数的方法，你仍然必须定义一个带有 self 参数的方法。这是一个实际示例：

```python
#classhello.py
class hello:
    def blah(self):
        print "Hello world, again"
a=hello() #pointer location in memory
a.blah() #print method of class
hello().blah() #another way to access the class
```

如你所见，self 存在且不接受任何参数。

## Results:

*你好世界，再次*
*你好世界，再次*

### 6.1.4 __init__

'__init__' 方法在对象实例化时立即初始化。我们不会调用方法 '__init__'（我们的构造函数）。我们只是向它传递参数。例如：

**请注意缩进！**

```python
#classinit.py
class hello:
    def __init__(self,name):
        self.name=name
    def blah(self):
        print "Hello world, my name is",self.name
a=hello('William')
a.blah()
```

## Results:

*你好世界，我的名字是 William*

现在传递更多参数：

```python
#name.py
class hello:
    def __init__(l,f):
        self.last=l
        self.first=f
    def blah(self):
        print "My first name is ", self.first
        print "My last name is", self.last

a=hello('Doe', 'John')
a.blah()
```

## Results:

我的名字是 John
我的姓是 Doe

这里是另一个示例：

```python
#shop.py
class cart():
    def __init__(self):
        self.food = "beans"
        self.amt = 0
    def buyfood(self,amt):
        self.amt += amt
        print "You purchased",amt,"cans",self.food

checkout = cart()
checkout.buyfood(5)
```

## Results:

你购买了 5 罐豆子

### 6.1.5 析构函数

这是一个析构函数的小示例。虽然我在代码中很少使用析构函数，但它们确实存在并且可能很有用。

```python
#des.py
class Des():
    def __init__(self, x):
        self.x = x
        print self.x, 'ready'
    def __del__(self):
        print self.x-1, 'destroyed'

x = Des(1)
```

## Results:

1 就绪

### 6.1.6 继承

你可以开发一个继承另一个类的值的类。这个示例展示了如何在 'second()' 类中继承 'first()' 类，作为 'class second(first)'：

**请注意缩进！**

```python
#in.py
class first():
    n = 0
    def __init__(self, color='red'):
        self.color = color
    def Hello1(self):
        print "Hello from first class!"
    def Color(self):
        print 'My color from first class', self.color
class second(first):
    def Hello2(self):
        print "Hello from second class!"
    print self.n, "is my favorite number"
a0=first()
a0.Color()
print '____'
a1=first('blue')
a1.Hello1()
a1.Color()
print '____',
a2=second('white')
a2.Hello1()
a2.Hello2()
a2.Color()
```

### 6.1.7 __private

双下划线前缀通过名称改编来处理，以有效地使其在类或对象内部私有。

### 6.1.8 类的 Kung Fu

Python 中的所有类都派生自一个名为 object 的特殊顶层父类，该类可以显式派生，也可以不显式派生。

class KungFu(object):

在 Python 中，从 '超类' 派生的类称为 '子类'。让我们在下面的示例中从父类继承。

```python
#kungfu.py
class KungFu(object):
    mystr = "the master"
    pass
class Master(KungFu):
    pass
teacher=Master.mystr
print teacher
```

## Results:

大师

现在在子类中覆盖属性值。

```python
#kungfu1.py
class KungFu(object):
    mystr = "the master"
class Master(KungFu):
    mystr = "Student is not the master"
teacher=Master.mystr
print teacher
```

## Results:

学生不是大师

在子类中执行父类方法。

```python
#kungfu2.py
class KungFu(object):
    mystr = "the master"
    def crane(self):
        print "crane kick"
class Master(KungFu):
    mystr = "Student is not the master"
teacher=Master()
teacher.crane()
```

## Results:

*鹤式踢腿*

用子类覆盖父类。

```python
#kungfu3.py
class KungFu(object):
    mystr="the master"
    def crane(self):
        print "crane kick"
class Master(KungFu):
    mystr="Student is not the master"
    def crane(self,bstr):
        print "must learn crane kick"
teacher=Master()
teacher.crane(1)
```

## Results:

*必须学习鹤式踢腿*

### 6.1.9 遍历未知对象

我多次发现自己在处理文档不完善的大型应用程序。下面是一个通过子类解析潜在未知对象的实用方法。假设 'class bar' 有很多方法（也许有数千个方法），你想要生成一个列表以便轻松查找。这是一个很好的故障排除练习，可以获取类中包含的方法摘要。

**请注意缩进！**

```python
#!/usr/bin/python
#unknown.py
class bar:
    def blah(self):
        print "cool"
    def strange(self):
        print "wow"
    def nice(self):
        print "very cool now"
    def bazinga(self):
        print "bazinga"
class foo(bar):
    def __iter__(self): # iterate unknown
        return iter(vars(bar)) # vars built-in attr
a=foo()
for i in a:
    print i
```

## Results:

- __module__
- bazinga
- blah
- strange
- __doc__
- nice

当你深入面向对象编程时，为子类化父类以更改属性将会频繁发生，最终你会想要跟踪自己的方法或现有方法，这是一个简短的示例，说明如何从不同角度审视你的工作。

### 6.1.10 多重继承

我不太喜欢使用多重继承或 super。应避免多重继承，并用设计模式取代；如果你打算使用 'super()'，其用法应保持一致。在类层次结构中，super 应该无处不在或无处不在。混合使用 super 和经典调用非常令人困惑，并且不能使事情变得明确。相反，应专注于自定义类，并利用 '__getattr__ '、'__setattr__ ' 和 '__getattribute__ ' 等方法。请不要键入下面的代码，它只是一个示例：使用 IDLE 解释器并键入 help(super)

```
>>>help(super)
class super(object)
| super(type, obj) -> bound super object; requires isinstance(obj, type)
| super(type) -> unbound super object
| super(type, type2) -> bound super object; requires issubclass(type2, type)
| Typical use to call a cooperative superclass method:
| class C(B):
| def meth(self, arg):
etc...
```

### 6.1.11 总结

这些是面向对象编程的基本术语，掌握这些概念将使你能够构建和扩展大型应用程序。

# 7 Python 的酷炫特性

## 7.1 Python 的酷炫特性

### 7.1.1 列表推导式

列表推导式是一项功能，允许你在不为每个可迭代项使用内置函数或过滤器的情况下创建列表。以下是使用基本迭代和过滤器或流程语句填充列表的示例。

```python
#list.py
output=[]
for i in range(10):
    if i > 5:
        output.append(i)
print output
```

以下是使用列表推导式的示例：

```python
#list2.py
output=[i for i in range(10) if i> 3]
print output
```

删除缩进并封装你的语句，使你能够在列表中求值表达式。让我们来看几个更多示例。

```python
#list3.py
square=[i**2 for i in range(10)]
factor=[2**i for i in range(10)]
evenSquare=[x for x in square if x % 2 == 0]
oddSquare=[x for x in square if x % 2 == 1]
print square
print factor
print evenSquare
print oddSquare
```

## Results:

[0, 1, 4, 9, 16, 25, 36, 49, 64, 81]

[1, 2, 4, 8, 16, 32, 64, 128, 256, 512]

[0, 4, 16, 36, 64]

[1, 9, 25, 49, 81]

### 7.1.2 Lambda

Lambda 是在运行时创建的特殊函数或匿名函数。要说明区别，请参见下文。

这是一个常规函数：

```python
#nlam.py
def blah(x): return x*x
print blah(2)
```

这是一个 lambda 函数

```python
#lam.py
blah= lambda x: x*x
print blah(2)
```

它们做完全相同的事情，但 lambda 表达式不包含 return 语句。你可以在任何存在函数的地方放置 lambda 定义，并且不需要将其分配给变量。Lambda 函数是一种风格问题。它们不是必需的，可以使用函数轻松替代。如果你发现自己创建了许多短函数，那么 lambdas 可能是一个有用的解决方案。以下是一个更实际的示例：

```python
#lambda.py
foo=[1,2,3,4,5,6]
print filter(lambda x: x % 2 == 0, foo)
print filter(lambda x: x % 2 == 0, (x for x in range(1,7)))
blah=[x for x in range(1,7) if x%2 == 0]
print blah
```

## Results:

[2, 4, 6]

[2, 4, 6]

[2, 4, 6]

请注意，最后一个表达式已被列表推导式替代。





### 7.1.3 断言

断言常用于调试代码。assert 的格式为 (assert <test>, <message>)。例如。

```python
#assert.py
blah=int(raw_input("enter number greater than 3: "))
assert blah !=3, 'strange why did you enter 3'
```

结果：

```
enter number greater than 3: 3
Traceback (most recent call last):
 File "assert.py", line 9, in <module>
 assert blah !=3, 'strange why did you enter 3'
AssertionError: strange why did you enter 3
```

该语句断言某事为真。如果你输入 '3'，将引发错误，并且断言消息将通过标准输出传递。如果你有一个列表，例如：

```python
list=['hello']
assert len(list) >= 1
```

断言为真且未传递任何消息。你可能需要一个断言来强制某项内容在列表中，因为你可能设计了程序以在列表中至少有一个项目时运行。如果该列表为空，你希望程序以断言消息退出，该消息规定了程序退出的原因。

### 7.1.4 eval

'Eval' 是另一个求值字符串的函数示例。下面的程序还将演示你从来源接收字符串时缺乏信任的问题。

```python
#aaeval.py
a='a'
blah=raw_input("enter numbers: ")
print blah
print "my eval is: " eval(blah)
print "my type is: " type(blah)
```

使用以下来源分 8 次测试此程序：(3, 2.5, a, b, 'b', 2*3, '2*3', "len('hello')")

### 7.1.5 exec

这是在运行时动态执行的。根据你的目标，将 python 与 bash 或其他脚本语言混合使用可能非常有用。

```python
>>> exec 'print "hello"'
```

这是一个更实际的示例：

```python
#exec.py
code = """
def foo(x): return x+1
print 'hello world.'
"""
exec code
print foo(3)
```

结果：

hello world.
4

### 7.1.6 repr

'Repr' 只是显示对象的可打印表示。例如：

```python
#rep.py
i=[]
i.append('blah')
print repr(i)
```

如果你在编码过程中忘记了变量可能是什么，并且需要返回对象的可打印表示，这很有用。如果定义了 '__repr__'，你可以控制级别。

### 7.1.7 switch 或 case

Python 没有像许多其他编程语言那样的 switch 语句（也称为 case 语句）。搜索引擎上的博客会揭示这一点。它并非为该需求而设计。正确使用的 if/else 语句的优雅之处在于提供额外的测试以及相等性检查和默认响应。使用字典不具备这些功能，你可能会发现自己抛出异常不止一次。这是一种可能导致创造性代码的选择，激励你追求改进。下面是一个典型的 'C' 语句示例：请勿输入下面的示例代码。

```c
switch(num){
        case val1: /* code for val1 */
        break;
        case val2: /* code for val2 */
        break;
        default: /* default code nothing chosen */
        break;
}
```

这是一个 bash 中的实际示例，如果你没有安装 'C' 或不了解 'C'，可以测试一下。

```bash
function case1(){
echo "print case1 statement"
}
function case2(){
echo "print case2 statement"
}
function case3(){
echo "print case3 statement"
}
function case4(){
echo "print case4 statement"
}
echo "1) case1"
echo "2) case2"
echo "3) case3"
echo "3) case4"
echo -e "enter number 1-4: "
read blah
case $blah in
1) case1
;;
2) case2
;;
3) case3
;;
4) case4
esac
```

这是一个使用字典创建的 case 或 switch 语句示例：

```python
#case.py
print "0: exit"
print "1: sqr 4"
print "2: list 1-10"
print "3: print even list 1-10"
data=int(raw_input("Enter 0-3: "))
x=4
def exit():
    print "you exited"
def sqr():
    print x*x
def list():
    for x in range(10):
        print x
def even():
    for x in range(1,10):
        if x % 2 == 0:
            print x
blah={0: exit, 1: sqr, 2: list, 3: even }
blah[data]()
```

这可以使用 lambda 重写，但你会遇到额外的限制，例如无法打印语句。不建议在从字典中选择要运行的项目的同时向 lambda 函数传递参数。这违背了 switch 的目的。理念是编写易于理解的代码。Lambda 必须是表达式而不是语句。if-else 仍然是最佳选择。

## 7.2 使用 pass 转换为 OOP

将你的过程式程序转换为面向对象编程风格可以是一个有趣的练习。大多数时候，你只是有一个想法并想立即开始编写代码。请记住，这种方法远远落后于企业应用程序设计的标准，后者会从一开始就使用 'OOP' 对新分类进行原型设计。你的想法有可能发展成需要企业级编程范式的东西。下面的示例在转换过程中保留了代码中的注释。例如，假设你有一个公寓综合体，包含以下内容：

- 10 个带 2 个卧室的单元
- 8 个有顶停车位
- 1 个泳池
- x 个房间
- 15 人

### 计算：

```
rooms=10*2
capacity of filled rooms
uncovered parking
```

理念是先创建变量，然后开始创建计算。

```
unit=10
parking=8
pool=1
rooms=20
people=15
capacity=people/rooms
uncovered=100-(parking/people*100)
rooms=10*2
freerooms=rooms-people
```

现在所有变量都已就位，我们需要将它们打印出来。

```
print "The complex is at %g" % capacity
print "There are %g percent people with uncovered parking" % uncovered
print "We have %g rooms" % rooms
print "We have %g free rooms left" % freerooms
```

创建以下脚本：

```python
#apartment.py
# required information:10 units with 2 bedrooms,
#8 covered parking
#1 pool, x rooms, 15 people
unit=10
parking=8
pool=1
rooms=20
people=15
capacity=float(people)/rooms
uncovered=100-(float(parking)/people*100)
rooms=10*2
freerooms=rooms-people
print "The complex is at %g" % capacity
print "There are %g percent people with uncovered parking" % uncovered
print "We have %g rooms" % rooms
print "We have %g free rooms left" % freerooms
```

### 7.2.1 使用 pass 转换为 OOP

创建名为 complex 的类。接下来，使用 'myCo' 调用方法对象，并用 'myCo.var' 等重命名初始变量... 注意哪些变量未被调用。

```python
#apartment1.py
# required information:10 units with 2 bedrooms,
#8 covered parking
#1 pool, x rooms, 15 people
class complex:
    pass
myCo=complex()
myCo.unit=10
myCo.parking=8
myCo.pool=1
myCo.rooms=20
myCo.people=15
capacity=float(myCo.people)/myCo.rooms
uncovered=100-(float(myCo.parking)/myCo.people*100)
myCo.rooms=10*2
freerooms=myCo.rooms-myCo.people
print "The complex is at %g capacity" % capacity
print "There are %g percent people with uncovered parking" % uncovered
print "We have %g rooms" % myCo.rooms
print "We have %g free rooms left" % freerooms
```

### 7.2.2 转换的初始化方法

创建 '__init__' 方法并添加参数。接下来，将原始变量复制粘贴到 '__init__' 方法块中，然后删除 'MyCo' 并为每个变量添加 self。删除单位值，添加参数名称，最后注释掉原始变量。

```python
#apartment2.py
# required information:10 units with 2 bedrooms,
#8 covered parking
#1 pool, x rooms, 15 people
class complex:
    def __init__(self, unit, parking, pool, rooms, people):
        self.unit=unit
        self.parking=parking
        self.pool=pool
        self.rooms=rooms
        self.people=people
myCo=complex(10,8,1,20,15)
#myCo.unit=10
#myCo.parking=8
#myCo.pool=1
#myCo.rooms=20
#myCo.people=15
#comment out the next two blocks
capacity=float(myCo.people)/myCo.rooms
uncovered=100-(float(myCo.parking)/myCo.people*100)
myCo.rooms=10*2
freeRooms=myCo.rooms-myCo.people
print "The complex is at %g capacity" % capacity
print "There are %g percent people with uncovered parking" % uncovered
print "We have %g rooms" %myCo.rooms
print "We have %g free rooms left "%freeRooms
```

### 7.2.3 最后部分转换

请注意，在工作过程中，你正在注释掉大块代码以供转换。接下来，创建一个计算值的方法和一个打印值的方法。然后将每个变量重命名为 'self.name' 表示法，并初始化 'calc' 方法和 'print' 方法。

```python
#apartment3.py
# required information: 10 units with 2 bedrooms,
#8 covered parking
#1 pool, x rooms, 15 people
class complex:
    def __init__(self, unit, parking, pool, rooms, people):
        self.unit=unit
        self.parking=parking
        self.pool=pool
```





```
self.rooms=rooms
self.people=people
def calc(self):
    self.capacity=float(self.people)/self.rooms
    self.uncovered=100-(float(self.parking)/self.people*100)
    self.rooms=10*2
    self.freerooms=self.rooms-self.people
def result(self):
    print "The complex is at %g capacity" % self.capacity
    print "There are %g percent people with uncovered parking" %
    self.uncovered
    print "We have %g rooms" % self.rooms
    print "We have %g free rooms left " % self.freerooms
myCo=complex(10,8,1,20,15)
myCo.calc() # these are tied together initialize
myCo.result() # these are tied together
#myCo.unit=10
#myCo.parking=8
#myCo.pool=1
#myCo.rooms=20
#myCo.people=15
#comment out the next two blocks
#icapacity=float(myCo.people)/myCo.rooms
#uncovered=100-(float(myCo.parking)/myCo.people*100)
#myCo.rooms=10*2
#freerooms=myCo.rooms-myCo.people
#print "The complex is at %g capacity" % capacity
#print "There are %g percent people with uncovered parking" % uncovered
#print "We have %g rooms" % myCo.rooms
#print "We have %g free rooms left " % freeRooms
```

### 7.2.4 本地测试

完成此操作后，您可以选择在程序末尾添加一个 if 语句，使其更加灵活。这样可以将您的代码导出以供外部使用。

```
if __name__ == "__main__":
    myCo=complex(10,8,1,20,15)
    myCo.calc()
    myCo.result()
```

现在您可以将其导入其他脚本，并/或对现有代码进行微调和定制。

## 7.3 生成器

生成器是一种函数，可以在其主体中的任意点停止并向调用者返回一个值，然后从中断处继续执行。下面是一个简单的函数示例：

```python
#gen1.py
def mygen():
    print "generate"
    yield 1
    print "my"
    yield 2
    print "list"
if __name__=="__main__":
    print mygen()
```

执行时，我们得到以下结果：“<generator object mygen at 0xb788e694>”

上面的十六进制转储生成器将具有不同的寄存器编号。

如果我们应用如下循环，将得到不同的结果：

```python
#gtest1a.py
from gen1 import *
blah=mygen()
for i in blah:
    print i
```

输出：

```
generate
1
my
2
list
```

请注意，'yield' 语句在过去的版本中是一个关键字函数，您需要导入生成器设施。现在，您可以直接在 IDLE 解释器中调用 yield：

```
>>> from gen1 import *
```

```
>>> blah=mygen()
>>> blah.next()
generate
1
>>> blah.next()
my
2
>>> blah.next()
list
Traceback (most recent call last):
File "<stdin>", line 1, in <module>
StopIteration
>>>
```

使用生成器的目标是尽量减少将数据加载到大列表中以消耗大量内存。生成器通常与斐波那契和阶乘序列等算法一起使用。这也需要大量内存和处理速度。下面是一个展示 yield 关键字各种用法的脚本。请注意 yield 或 print 语句打印时的输出。还请注意列表推导式的使用。

```python
#mlist.py
def mlist():
    print "a"
    yield "one"
    print "b"
    yield "two"
    print "c"
    yield "three"
    print "d"
    yield "four"
    print "e"
    yield "five"
    print "f"
    yield "six"
    print "g"
    yield "seven"
    print "h"
for i in mlist():
    print i
```

```python
for x,y in zip([0], mlist()):
    print x, y
for x,y in zip([0,1,2], mlist()):
    print x, y
for x,y in zip([i for j in range(9) if j>5], mlist()):
    print x,y
for x,y in zip([i for j in range(9)], mlist()):
    print x,y
for x,y in zip([i for j in range(9)], mlist()):
    print x
for x,y in zip([i for j in range(9)], mlist()):
    print y
import itertools
list(itertools.islice(mlist(),4))
print "blah"
list(itertools.islice(mlist(),10))
```

下面是另一个使用文件的生成器示例。

```
#blah.txt
Hello world
This is you
how are you
wow more data
this is cool
I can not wait to
jump in
the air
```

生成器脚本 tfile1：

```python
#file1.py
f=open("blah.txt","r")
def mygen(f):
    for i in f.readlines():
        yield i
if __name__=='__main__':
    a=mygen(f)
    for i in a:
        print i
    f.close()
```

tfile2 脚本：

```python
#file2.py
from tfile1 import *
mygen(f)
for x,y in zip([z for z in range(9)], mygen(f)):
    print repr(x),repr(y)
for x,y in zip([z for z in range(9) if z > 5], mygen(f)):
    print x
print "\n"
for x,y in zip([z for z in range(9) if z > 5], mygen(f)):
    print y
print "\n"
for i in mygen(f):
    print i
print list(mygen(f))
f.close()
```

```
Results:
0 'Hello world\n'
1 'This is you \n'
2 'how are you \n'
3 'wow more data\n'
4 'this is cool\n'
5 'I can not wait to \n'
6 'jump in \n'
7 'the air\n'
______
______
[]
```

请注意可以做什么和不可以做什么。还要注意，每个条目都是一个 yield 语句。

## 7.4 线程

Python 具有同时执行多个任务的能力。随着 Python 编程的深入，您可能需要使用多线程来完成工作。示例可能包括解析多个文件、将文件复制到多个服务器，或为多个杂项任务执行杂项工作。然而，根据 Python 脚本语言的创建者 'Guido van Rossum' 的说法，

...

不幸的是，对于大多数凡人来说，线程编程太难做对了……即使在 Python 中——每当有人认真进行线程编程时，他们都会给我发送大量错误报告，其中一半是 Python 解释器中的微妙错误，另一半是他们自己对多线程后果理解中的微妙问题……”

基于此，我打算以最简单的方式介绍线程。我们将利用 Linux 或 Windows 上的 'ping' 工具。以下是 Linux 上的 "ping -h"：

```
Usage: ping [-LRUbdfnqrvVAAD] [-c count] [-i interval] [-w deadline]
[-p pattern] [-s packetsize] [-t ttl] [-I interface]
[-M mtuudisc-hint] [-m mark] [-S sndbuf]
[-T timestamp-options] [-Q tos] [hop1 ...] destination
```

接下来将使用 "ping -c 1 ipaddress"。在开始之前，您需要一个可以 ping 通的 IP 地址和一个不能 ping 通的 IP 地址。在 Linux 上，您可以运行 'ifconfig'（Windows 为 ipconfig）来查看当前分配了哪些地址。

```
ifconfig
lan0 Link encap:Ethernet HWaddr 00:1c:bf:c9:6c:9a
inet addr:10.59.26.111 Bcast:10.59.31.255 Mask:255.255.224.0
inet6 addr: fe80::21c:bfff:fec9:6c9a/64 Scope:Link
UP BROADCAST RUNNING MULTICAST MTU:1500 Metric:1
RX packets:6488 errors:0 dropped:0 overruns:0 frame:0
TX packets:5226 errors:0 dropped:0 overruns:0 carrier:0
collisions:0 txqueuelen:1000
RX bytes:4642005 (4.4 MiB) TX bytes:1031603 (1007.4 KiB)
```

假设 10.59.26.111 是一个可以 ping 通的地址。当我 ping 10.59.26.111 时，我得到以下结果：

```
PING 10.59.26.111 (10.59.26.111) 56(84) bytes of data.
64 bytes from 10.59.26.111: icmp_seq=1 ttl=64 time=0.045 ms
64 bytes from 10.59.26.111: icmp_seq=2 ttl=64 time=0.039 ms
^C
-- 10.59.26.111 ping statistics --
2 packets transmitted, 2 received, 0% packet loss, time 999ms
rtt min/avg/max/mdev = 0.039/0.042/0.045/0.003 ms
```

它将持续 ping 该地址，直到我输入 'Ctrl-C' 以中断。现在，让我们看看当我们 ping 一个不可 ping 通的地址（例如 10.59.26.112）时会发生什么。

```
PING 10.59.26.112 (10.59.26.112) 56(84) bytes of data.
From 10.59.26.111 icmp_seq=2 Destination Host Unreachable
From 10.59.26.111 icmp_seq=3 Destination Host Unreachable
From 10.59.26.111 icmp_seq=4 Destination Host Unreachable
From 10.59.26.111 icmp_seq=6 Destination Host Unreachable
From 10.59.26.111 icmp_seq=7 Destination Host Unreachable
From 10.59.26.111 icmp_seq=8 Destination Host Unreachable
^C
-- 10.59.26.112 ping statistics --
8 packets transmitted, 0 received, +6 errors, 100% packet loss, time 7017ms
pipe 3
```

要理解本节最重要的一点是，您需要知道一个可以成功 ping 通的地址（例如 google 或 yahoo）和一个知道不会 ping 通的地址。您可以使用环回设备（127.0.0.1）和本地以太网设备进行此实验。

让我们创建一个脚本来测试这一点：

```
#!/usr/bin/python
#ping.py
import os
num1=2 # can't ping
num2=1 # can ping
dat="ping -c 1 127.0.0.%d" % num1
dat1="ping -c 1 127.0.0.%d" % num2
a=os.system(dat1)
a=os.system(dat)
```

运行脚本时，您应该得到以下结果：“python ping.py”

```
PING 127.0.0.2 (127.0.0.2) 56(84) bytes of data.
From 127.0.0.1 icmp_seq=1 Destination Host Unreachable
-- 127.0.0.2 ping statistics --
1 packets transmitted, 0 received, +1 errors, 100% packet loss, time 0ms
PING 127.0.0.1 (127.0.0.1) 56(84) bytes of data.
64 bytes from 127.0.0.1: icmp_seq=1 ttl=64 time=0.038 ms
-- 127.0.0.1 ping statistics --
1 packets transmitted, 1 received, 0% packet loss, time 0ms
rtt min/avg/max/mdev = 0.038/0.038/0.038/0.000 ms
```

* 注意：我先从不可访问的地址开始。接下来，我们为此创建一个函数。

```
#ping1.py
import os
num1=2
```



num2=1
dat="ping -c 1 127.0.0.%d" % num1
dat1="ping -c 1 127.0.0.%d" % num2
#a=os.system(dat1)
#a=os.system(dat)
def mythread(x):
    a=os.system(x)
mythread(dat1)
mythread(dat)

运行时我们得到相同的结果。现在，我们将使用 Python 模块 threads。

```
>>> help('threading')
Help on module threading:

NAME
    threading - Thread module emulating a subset of Java's threading model.

FILE
    /usr/lib/python2.6/threading.py

MODULE DOCS
    http://docs.python.org/library/threading

CLASSES
    __builtin__.object
        thread._local
            _Verbose(_builtin__object)
                Thread
    class Thread(_Verbose)
    ...
```

## Ping 测试

```
#python ping2.py
from threading import Thread
import os
num1=2
num2=1
dat="ping -c 1 127.0.0.%d" % num1
dat1="ping -c 1 127.0.0.%d" % num2
def mythread(x):
    a=os.system(x)
a=Thread(target=mythread, args=(dat1,))
c=Thread(target=mythread, args=(dat,))
b=Thread(target=mythread, args=(dat,))
a.start()
b.start()
c.start()
```

## 结果如下

```
PING 127.0.0.2 (127.0.0.2) 56(84) bytes of data.
PING 127.0.0.1 (127.0.0.1) 56(84) bytes of data.
64 bytes from 127.0.0.1: icmp_req=1 ttl=64 time=0.022 ms
--- 127.0.0.1 ping statistics ---
1 packets transmitted, 1 received, 0% packet loss, time 0ms
rtt min/avg/max/mdev = 0.022/0.022/0.022/0.000 ms
PING 127.0.0.1 (127.0.0.1) 56(84) bytes of data.
64 bytes from 127.0.0.1: icmp_req=1 ttl=64 time=0.020 ms
--- 127.0.0.1 ping statistics ---
1 packets transmitted, 1 received, 0% packet loss, time 0ms
rtt min/avg/max/mdev = 0.020/0.020/0.020/0.020 ms
From 127.0.0.1 icmp_seq=1 Destination Host Unreachable
--- 127.0.0.2 ping statistics ---
1 packets transmitted, 0 received, +1 errors, 100% packet loss, time 0ms
```

注意，我首先使用了不可达的地址。当它暂停时，另一个线程会立即启动并触发另一个线程。第一个被 ping 两次的地址有 0% 的丢包率，但第一个线程直到结束才完成。这里是另一种略有不同的线程类型。

```
>>> help('thread')
Help on built-in module thread:
NAME
thread
FILE
(built-in)
MODULE DOCS
http://docs.python.org/library/thread
DESCRIPTION
This module provides primitive operations to write multi-threaded programs.
The 'threading' module provides a more convenient interface.
CLASSES
__builtin__object
lock
exceptions.Exception(exceptions.BaseException)
error
...
```

## Ping 测试 2

```
#ping3.py
import os
import thread
num1=2
num2=1
dat="ping -c 1 127.0.0.%d" % num1
dat1="ping -c 1 127.0.0.%d" % num2
def mythread(x,y):
    a=os.system(x)
    print "thread %s" % t
    lock.release()
lock=thread.allocate_lock()
z=thread.start_new_thread(mythread, ("thread0",dat1,))
v=thread.start_new_thread(mythread, ("thread1",dat,))
```

注意，我们使用不同的语法来启动线程：

```
start_new_thread
start_new_thread(...)
start_new_thread(function, args[, kwargs])
(start_new() is an obsolete synonym)
```

我们可以在其他脚本中使用 while 循环添加更多参数。此脚本可运行，但由于循环逻辑始终为 true，它会冻结。根据计算机的性能能力，它还可能导致计算机死机。让我们看看输出。

```
python ping3.py
-1217881232
-1226269840
PING 127.0.0.1 (127.0.0.1) 56(84) bytes of data.
64 bytes from 127.0.0.1: icmp_req=1 ttl=64 time=0.025 ms
--- 127.0.0.1 ping statistics ---
1 packets transmitted, 1 received, 0% packet loss, time 0ms
rtt min/avg/max/mdev = 0.025/0.025/0.025/0.000 ms
thread thread1
PING 127.0.0.2 (127.0.0.2) 56(84) bytes of data.
From 127.0.0.1 icmp_seq=1 Destination Host Unreachable
--- 127.0.0.2 ping statistics ---
1 packets transmitted, 0 received, +1 errors, 100% packet loss, time 0ms
thread thread0
```

```
^CTraceback (most recent call last):
File 'ping4.py', line 20, in <module>
while 1: pass
KeyboardInterrupt
```

我必须在系统死机前手动中断。看着 CPU 飙升到 100% 很有趣，但由于 while 循环无论结果如何都始终为 true，它永远不会退出。这是一个与 'z' 和 'v' 的迭代有关的逻辑错误。归根结底，处理逻辑问题花费的时间可能远多于处理实际线程问题。

循环也可以让事情变得更简单、更清晰。请记住以下几点。

```
#ping4.py
import threading
def mythread(x):
    print 'Worker: %s' % x
    return
threads=[]
for i in range(3):
    t=threading.Thread(target=mythread,args=(i,))
    threads.append(t)
    t.start()
```

# 8 EasyGUI

## 8.1 EasyGUI

EasyGUI 是快速启动并运行带有友好界面的小程序的方法。本书的目标是直接上手，通过实践学习。到目前为止，我们已使用 Python 编程语言非常快速地创建了一些简单程序。EasyGUI 允许你以线性方式编程，并在需要时弹出输入/输出对话框。你可以从 http://easygui.sourceforge.net/ 下载 'easygui'，或运行 “easy_install easygui”，或运行 “pip install python-easygui”。

下载页面包含一个 zip 文件，其中包含 'easygui.py' 和其他几个文档。我们在这里只需要 'easygui.py'。将此 easygui.py 文件放置与程序相同的目录中。下一步是确保已安装 Tkinter 包。我使用 python-tk

使用 Tkinter 编写 Python 的 'Tk' 应用程序。将 EasyGUI 视为一组充当 'Tkinter' 工具包包装器的函数或方法很有帮助，旨在让你无需了解 'Tkinter' 内部机制即可简化并快速构建 GUI。以下是你的第一个示例：

```
#first.py first graphical app
from easygui import *
msgbox("Hello World. I like EasyGui")
```

### 图 0.1: first.py

仅用两行代码，你就创建了一个图形消息框 'msgbox'。如果直接使用 'Tkinter'，这需要几行更多代码。让我们创建另一个带有图像的脚本。请确保使用 'gif' 图像，而不是 'png' 或 'jpg'，因为没有 python-pil (Python Image Library) 不支持这些格式。你可以稍后安装该库并尝试其他图像格式。

```
#second.py with image jandb.gif
from easygui import *
image="logo.gif"
msgbox("My new Logo",
ok_button="Enter", image=image)
```

### 图 0.2: second.py

最佳示例是 easygui 自带的 'demo.py'。如果没有，请运行以下代码：

```
#demo.py
from easygui import *
import sys
while 1:
    msgbox("Hello, world!")
    msg = "What is your favorite flavor?"
    title = "Ice Cream Survey"
    choices = ["Vanilla", "Chocolate", "Strawberry", "Rocky Road"]
    choice = choicebox(msg, title, choices)
# note that we convert choice to string, in case
# the user canceled the choice, and we got None.
msgbox("You chose: " + str(choice), "Survey Result")
msg = "Do you want to continue?"
title = "Please Confirm"
if ccbox(msg, title): # show a Continue/Cancel dialog
    pass # user chose Continue
else:
    sys.exit(0) # user chose Cancel
```

![](img/500fa2fbde6ba78103d41f877ba6eb8c_87_0.png)

![](img/500fa2fbde6ba78103d41f877ba6eb8c_87_1.png)

![](img/500fa2fbde6ba78103d41f877ba6eb8c_88_0.png)

![](img/500fa2fbde6ba78103d41f877ba6eb8c_88_1.png)

注意，运行 'demo.py' 时，它还会更改 'choices=[]' 的顺序，你可以通过更有创意地调整选择来修复此问题。例如：“choices=['A Vanilla', 'C Chocolate', 'B Strawberry', 'R Rocky Road']”。为了体验更实际的操作，我们将创建一个名为 'data.csv' 的 'csv' 文件以供读取。它将包含以下内容：

| 0a | 0b | 0c | 0d |
|---|---|---|---|
| 1a | 1b | 1c | 1d |
| 2a | 2b | 2c | 2d |

```
#third.py
# call data.csv
from easygui import *
result=[]
blah=open("data.csv", "r")
for i in blah.readlines():
    result.append(i)
textbox("data", "title", result)
# don't forget you can still use console
```





```
print result
blah.close()
```

图 0.4:
third.py

![](img/500fa2fbde6ba78103d41f877ba6eb8c_89_0.png)

另请注意，如果 '.csv' 文件过长，'textbox' 会自动换行。你可以使用 'codebox()'，它不会换行。你也可以不使用循环来执行相同的操作，因为文件本质上一开始就是一个列表。

```python
#fourth.py
from easygui import *
filename="data.csv"
file=open(filename, "r")
text = file.readlines()
file.close()
codebox("Contents" + filename, "Display File", text)
```

总而言之，使用列出的脚本（包括 'easygui' 演示），你足以快速编写基本的 GUI 应用程序。你会发现的局限性包括独特性、设计、框类型、按钮外观、框类型、消息位置、大小和字体。既然你已经了解了 EasyGui，你可以将局限性与为实现这些任务而需要编写的代码量进行权衡，以获得完全的创造控制权。目前，请修改 'easygui.py' 以更改其中一些字体和功能，直到遇到局限性为止。为了在实践中演示本课，请从上一章导入 'apartment.py' 到我们的新程序 'apt.py' 中。首先让我们回顾 'apartment3.py'：

```python
#apartment3.py
# required information:10 units with 2 bedrooms, 8 covered parking
#1 pool, x rooms, 15 people
class complex:
    def __init__(self, unit, parking, pool, rooms, people):
        self.unit=unit
        self.parking=parking
        self.pool=pool
        self.rooms=rooms
        self.people=people
    def calc(self):
        self.capacity=float(self.people)/self.rooms
        self.uncovered=100-(float(self.parking)/self.people*100)
        self.rooms=10*2
        self.freerooms=self.rooms-self.people
    def result(self):
        print "The complex is at %g capacity" % self.capacity
        print "There are %g percent people with uncovered parking" % self.uncovered
        print "We have %g rooms" % self.rooms
        print "We have %g free rooms left" % self.freerooms
if __name__=="__main__":
    myCo=complex(10,8,1,20,15)
    myCo.calc() # these are tied together initialize
    myCo.result() # these are tied together
```

我们需要添加 if 语句以在外部运行此程序。为此，你首先应检查传递给 'textbox' 函数的信息是否为列表形式。现在，我们需要更改那些 print 语句。

```python
#apartment4.py
# required information:10 units with 2 bedrooms, 8 covered parking
#1 pool, x rooms, 15 people
class complex:
    def __init__(self, unit, parking, pool, rooms, people):
        self.unit=unit
        self.parking=parking
        self.pool=pool
        self.rooms=rooms
        self.people=people
    def calc(self):
        self.capacity=float(self.people)/self.rooms
        self.uncovered=100-(float(self.parking)/self.people*100)
        self.rooms=10*2
        self.freerooms=self.rooms-self.people
    def result(self):
        a="The complex is at %g capacity "% self.capacity
        b="There are %g percent people with uncovered parking "% self.uncovered
        c="We have %g rooms "% self.rooms
        d="We have %g free rooms left"% self.freerooms
        data=[a,b,c,d]
        return data
if __name__=="__main__":
    myCo=complex(10,8,1,20,15)
    myCo.calc()
    for i in myCo.result():
        print i
```

我们有能力将程序集成到我们的 'apt.py' EasyGUI 程序中。为了整洁的展示，让我们在列表中的每个对象上添加 \n（换行），以便我们的数据分行显示。

```python
#use and import apartment4.py
#apt.py
from apartment4 import *
from easygui import *
myCo=complex(10,8,1,20,15)
myCo.calc()
data=[]
for i in myCo.result():
    data.append(i+"\n")
textbox("apt data", "Apartment Complex", data)
```

图 0.5: Apartment

![](img/500fa2fbde6ba78103d41f877ba6eb8c_92_0.png)

- 1. 已导入两个程序 'apartment.py' 和 'easygui.py'
- 2. 初始化程序 'myCo'
- 3. 创建列表 data=[]
- 4. 使用循环语句填充列表
- 5. 将 data[] 添加到我们的 'textbox' 中。

集成我们的程序以进行图形输出只需六行代码。唯一缺少的是多行输入框。请随时查看 'easygui' 中下面列出的示例。

```
multenterbox(msg="Fill in values for the fields. "
,title= " "
,fields=()
,values=()
)
```

例如：

```
msg = "Enter your personal information"
title = "Credit Card Application"
fieldNames = ["Name","Street Address","City","State","ZipCode"]
fieldValues = [] # we start with blanks for the values
fieldValues = multenterbox(msg,title,fieldNames)
```

使用上面的示例，让我们将其添加到我们的代码 'extra.py' 中。

```python
#!/usr/bin/python
#use and import apartment4.py
# extra.py
from apartment4 import *
from easygui import *
msg="Enter Fields"
title="Apartment Complex"
fieldNames=["unit","parking","pool","rooms","people"]
fieldValues=[]
fieldValues=multenterbox(msg,title,fieldNames,fieldValues)
fd=fieldValues #print fd[0]
#myCo=complex(10,8,1,20,15)
myCo=complex(int(fd[0]),int(fd[1]),int(fd[2]),int(fd[3]),int(fd[4]))
myCo.calc()
data=[]
for i in myCo.result():
    data.append(i+"\n")
textbox("apt data", "Apartment Complex", data)
```

图 0.6:
Apartment input

![](img/500fa2fbde6ba78103d41f877ba6eb8c_93_0.png)

大约用 '11' 行代码，我们为公寓综合体添加了输入字段。你可以在 'easygui.py' 文件中找到许多其他示例。你可以通过将 'fd=fieldValues' 包装为 'int(fd)' 并将每个字段添加到 'complex()' 来改进此代码。你也可以使用循环来填充这些字段。

### 8.1.1 EasyGui 已停止

Stephen Ferg 于 2013 年退出了该项目，但该项目在 2014 年后又被接手。无论如何，该框架简单且非事件驱动。获取一份代码副本，随意进行你选择的修改。

### 8.1.2 练习

- 1. 使用 'easygui' 计算任意两个整数。
- 2. 使用 'tkinter' 创建一个用于任何整数、字符、单词的查找替换程序。

# 9 Tkinter

## 9.1 Tkinter

如你已经发现，EasyGUI 对于快速项目非常出色。你在这里编写的几乎每段代码，以及你即将编写的一些代码，都可以轻松修改为 EasyGUI 界面，只需付出很少努力。既然你了解了 EasyGui 的基础知识，只需稍加额外工作，就可以高效地直接使用 Tkinter。

### 9.1.1 基础

一个基本列表

```python
#food.py
list= ['milk', 'cheese', 'fruit', 'chicken']
print list
```

下面是我们的食物项目列表。要将其写入 'Tk GUI'，我们导入库并用以下几行代码包装代码：

```python
#fooda.py
from Tkinter import *
root=Tk()
list= ['milk', 'cheese', 'fruit', 'chicken']
print list
root.mainloop()
```

图 0.1:  
fooda.py

![](img/500fa2fbde6ba78103d41f877ba6eb8c_95_0.png)

要关闭程序，你需要使用鼠标单击刚创建的窗口右上角的 'x'。

如你所见，它并没有在窗口中确切显示项目，直到执行 'root.mainloop()' 才会出现。我们需要准备数据，以便插入到 'X' 显示或窗口显示中。

```python
#foodb.py
from Tkinter import *
root=Tk()
listb=Listbox(root)
listb.pack()
list=['milk', 'cheese', 'fruit', 'chicken']
print list
root.mainloop()
```

图 0.2:
foodb.py

![](img/500fa2fbde6ba78103d41f877ba6eb8c_96_0.png)

运行此代码时，你会注意到外观有细微差别。根窗口内有一个 'Listbox'。'listbox.pack()' 将 'listbox' 放入根窗口中以显示。我们现在需要做的就是将列表循环到 'listbox.pack()' 中。

```python
#foodc.py
from Tkinter import *
root=Tk()
listb=Listbox(root)
listb.pack()
list=['milk', 'cheese', 'fruit', 'chicken']
for item in list:
    listb.insert(END, item)
print list
root.mainloop()
```

图 0.3:
foodc.py



### 9.1.2 使用函数简化

![](img/500fa2fbde6ba78103d41f877ba6eb8c_97_0.png)

你现在已基本了解 Tkinter 以及如何使用列表来填充“列表框”。使用方法可以让这变得容易得多。例如：

```python
# simple.py
from Tkinter import *
root=Tk()
def mbutton(mess):
    b=Button(root,text=mess)
    b.pack()
b.mainloop()
mbutton("Press me")
```

图 0.4:
simple.py

![](img/500fa2fbde6ba78103d41f877ba6eb8c_97_1.png)

这更加精致，我们可以通过添加新方法或扩展现有方法来进一步扩展它。

```python
#simplea.py
from Tkinter import *
root=Tk()
def mbutton(mess):
    b=Button(root,text=mess)
    b.pack()
def mlabel(lab):
    l=Label(root, text=lab)
    l.pack()
mbutton("Press me")
mlabel("My Python")
root.mainloop()
```

图 0.5:
simplea.py

![](img/500fa2fbde6ba78103d41f877ba6eb8c_98_0.png)

请注意，我们将 'mainloop' 提取出来，以便两个方法都可以使用它。让我们用三种方法进一步扩展。

```python
#simpleb.py
from Tkinter import *
root=Tk()
def mbutton(mess):
    b=Button(root,text=mess)
    b.pack()
def mlabel(lab):
    l=Label(root, text=lab)
    l.pack()
def tbox():
    t=Text(root)
    t.pack()
mbutton("Press me")
mlabel("My Python")
tbox()
root.mainloop()
```

图 0.6:
simpleb.py

![](img/500fa2fbde6ba78103d41f877ba6eb8c_99_0.png)

接下来，我们应向“列表框”添加数据。

```python
#simplec.py
from Tkinter import *
def mbutton(mess):
    b=Button(root,text=mess)
    b.pack()
def mlabel(lab):
    l=Label(root, text=lab)
    l.pack()
def tbox():
    t=Text(root)
    t.pack()
def lbox(list):
    lb=Listbox(root)
    lb.pack()
    for i in list:
        lb.insert(END, i)
root=Tk()
mbutton("Press me")
mlabel("My Python")
tbox()
lbox(['milk', 'cheese', 'fruit', 'chicken'])
root.mainloop()
```

图 0.7:
simplec.py

tk

Press me

My Python

- milk
- cheese
- fruit
- chicken

请注意，我们将 'root=Tk()' 移到了方法之后。这应该能让你了解该程序的工作逻辑。现在让我们实际使用按钮，并打印一些带颜色的文本。如果你看不到 'asdf'。运行程序并输入它。你可以输入任何你想要的内容。

```python
#simpled.py
from Tkinter import *
def mlabel():
    l=Label(root, text='My Python repeating', fg='red')
    l.pack()
def mbutton(mess,m):
    b=Button(root,text=mess,command=m)
    b.pack()
def tbox():
    t=Text(root)
    t.pack()
def lbox(list):
    lb=Listbox(root)
    lb.pack()
    for i in list:
        lb.insert(END, i)
root=Tk()
mbutton("Press me",mlabel)
#mlabel("My Python")
tbox()
lbox(['milk', 'cheese', 'fruit', 'chicken'])
root.mainloop()
```

图 0.8:
simpled

tk

Press me

aa df
aa df
aa df
aa df
99999999999999

- milk
- cheese
- fruit
- chicken

My Python repeating
My Python repeating
My Python repeating
My Python repeating

### 9.1.3 小部件

到此你应该意识到，纯 Tkinter 非常灵活，并为基本 GUI 编程提供了丰富的功能。以下是你可以使用的小部件简要列表。

| Frame | Label | Entry |
|---|---|---|
| Text | Canvas | Button |
| Radiobutton | Checkbutton | Scale |
| Listbox | Scrollbar | OptionMenu |
| Spinbox | LabelFrame | PanedWindow |

这些小部件的属性是通过关键字参数指定的，如你之前所见，例如 root、text、command 等等。

小部件使用 Place、Pack 和 Grid 等几何管理器进行定位。操作通过资源绑定到事件。资源是关键字参数和 command。让我们来看看一些小部件：

```python
#button.py
from Tkinter import *
root = Tk()
b= Button(root, text = 'python',command='', width = '6', height='6',
activebackground='blue', bg='white', fg='red')
b.pack(padx = 20, pady=20)
root.mainloop()
```

图 0.9:
button.py

![](img/500fa2fbde6ba78103d41f877ba6eb8c_105_0.png)

```python
#canvas.py
from Tkinter import *
root=Tk()
c = Canvas(root, width='80', height = '60', bg='white')
c.pack(padx = 5, pady=5)
s=c.create_line(10,30,10,30,40,10,20,45,30,80)
root.mainloop()
```

图 0.10:
canvas.py

![](img/500fa2fbde6ba78103d41f877ba6eb8c_105_1.png)

```python
#canvaspic.py
from Tkinter import *
root=Tk()
c = Canvas(root, width='275', height='100', bg = 'white')
c.pack(padx=5, pady=5)
photo=PhotoImage(file='jandb.gif')
item=c.create_image(0,0, anchor=N+W,image=photo)
root.mainloop()
```

图 0.11:
canvaspic.py

![](img/500fa2fbde6ba78103d41f877ba6eb8c_106_0.png)

```python
#checkbutton.py
from Tkinter import *
root=Tk()
root.geometry('200x50+250+50')
check=Checkbutton(root,bg = 'white', text = 'Check 1',font=('Helvetica',20))
check.pack()
root.mainloop()
```

图 0.12:
checkbutton.py

![](img/500fa2fbde6ba78103d41f877ba6eb8c_107_0.png)

```python
#entry.py
from Tkinter import *
root=Tk()
entry=Entry(root,bg='white').pack(padx=30,pady=10)
root.mainloop()
```

图 0.13:
entry.py

![](img/500fa2fbde6ba78103d41f877ba6eb8c_107_1.png)

```python
#frame.py
from Tkinter import *
root=Tk()
frame=Frame(root,bg='green', width=200, height=200)
frame.pack(padx=10,pady=10)
root.mainloop()
```

图 0.14:
frame.py

![](img/500fa2fbde6ba78103d41f877ba6eb8c_108_0.png)

```python
#label.py
from Tkinter import *
root=Tk()
label=Label(root, font=("helvetica",15),fg='black', text='python and tkinter')
label.pack(padx=10,pady=10)
root.mainloop()
```

图 0.15:
label.py

![](img/500fa2fbde6ba78103d41f877ba6eb8c_109_0.png)

```python
#listbox.py
from Tkinter import *
root=Tk()
l=Listbox(root,width=10)
l.pack(padx=10,pady=5)
list=['John','Jane','Doe']
for i in list:
    l.insert(END, i)
root.mainloop()
```

图 0.16:
listbox.py

![](img/500fa2fbde6ba78103d41f877ba6eb8c_110_0.png)

```python
#menu.py
from Tkinter import *
root=Tk()
m=Menu(root)
filemenu=Menu(m, tearoff=0)
filemenu.add_command(label='Exit')
m.add_cascade(label='File', menu=filemenu)
root.config(menu=m)
root.mainloop()
```

图 0.17:
menu.py

![](img/500fa2fbde6ba78103d41f877ba6eb8c_111_0.png)

```python
#scroll.py
from Tkinter import *
root=Tk()
f= Frame(root, bg='blue')
mscroll=Scrollbar(f, bg='green')
text = Text(f, width=20, height=10, yscrollcommand=mscroll.set)
mscroll.config(command=text.yview)
mscroll.pack(side = RIGHT, fill=Y)
text.pack()
f.pack()
root.mainloop()
```

图 0.18:
scroll.py

![](img/500fa2fbde6ba78103d41f877ba6eb8c_112_0.png)

### 9.1.4 Entry 小部件深入探讨

Entry 小部件是演示小部件深入分析的完美示例。本示例将逐步将其组合在一起。它也可用作密码输入的构建块。

```python
#ent.py
from Tkinter import *
root=Tk()
root.geometry('200x210+350+70')
ent=Entry(root,bg='white')
ent.pack()
button=Button(root,text='press me',command="")
button.pack()
listb=Listbox(root,bg='blue')
listb.pack()
root.mainloop()
```

图 0.19:
ent.py

![](img/500fa2fbde6ba78103d41f877ba6eb8c_113_0.png)

以上是我们程序的构建块。一个输入框小部件、一个按钮小部件和一个列表框小部件。

```python
#ent1.py
from Tkinter import *
root=Tk()
root.geometry('200x210+350+70')
ent=Entry(root,bg='white')
#ent.pack()
ent.pack(anchor=W)
button=Button(root, text='press me', command='')
#button.pack()
button.pack(pady=20, anchor=E)
listb=Listbox(root,bg='blue')
listb.pack()
root.mainloop()
```

图 0.20:
ent1.py

![](img/500fa2fbde6ba78103d41f877ba6eb8c_114_0.png)

如你所见，我们可以移动小部件，并使用 x 和 y 坐标为其填充内边距。

```python
#ent2.py
from Tkinter import *
def myinsert(): #3
    name = ent.get()
    print name
    listb.insert(END,name)
    ent.delete(0,END)
root=Tk()
root.geometry('200x210+350+70')
ent=Entry(root, bg='white')
ent.pack(anchor=W)
button=Button(root, text='press me', command=myinsert)
button.pack(pady=20, anchor=E)
listb=Listbox(root,bg='blue')
listb.pack()
root.mainloop()
```





图 0.21:
entry2.py

![](img/500fa2fbde6ba78103d41f877ba6eb8c_115_0.png)

### 9.1.5 实际示例

此示例使用 Tkinter 的 grid 几何布局管理器。与使用 pack 相比，Grid 让一切变得更简单。请参考以下示例：

| 标签 1 | 输入框 1 | 图像 |
|---|---|---|
| 标签 2 | 输入框 2 | |
| 按钮 1 | 按钮 2 | 按钮 1<br>按钮 2 |

与使用 pack 相比，使用 grid 可以更轻松地完成此类配置。在下一个示例中，我们将创建一个我每天都在使用的股票市场计算器。

#### 9.1.5.1 股票市场计算器原型

该脚本将根据以下内容计算潜在利润：购买的股票数量。入场价或购买股票的成本，以及退出价或以特定价格出售的股票。

```
#stockproto.py
shares=raw_input("Enter quantity of shares: ")
entry=raw_input("Enter price per share: ")
exit=raw_input("Enter future exit price per share: ")
print "Cost to get in: $%f" % ( int(shares) * float(entry))
print "Exit: $%f" % ( int(shares) * float(exit))
profit = ( (int(shares) * float(exit) ) - (int(shares) * float(entry)) )
print "Profit: $%f" % profit
```

结果：

- 输入股票数量：1000
- 输入每股价格：.020
- 输入未来退出价每股：.030
- 入场成本：$20.000000
- 退出：$30.000000
- 利润：$10.000000

现在我们的原型已完成。我们将为计算器创建一个界面。

```
#stockproto.py
from Tkinter import *
def myinsert():
    shares=e1.get()
    entry=e2.get()
    exit=e3.get()
    cost="Cost to get in: $%.2f" % (int(shares) * float(entry))
    exitresult="Exit: $%.2f" % (int(shares) * float(exit))
    profit=((int(shares) * float(exit)) - (int(shares) * float(entry)))
    profitresult="Profit: $%.2f" % profit
    for item in [cost,exitresult,profitresult]:
        listb.insert(END,item)
def myclear():
    listb.delete(0,END)
root=Tk()
label=Label(root, text="Quantity Shares").grid(row=0)
label2=Label(root,text="Entry Price").grid(row=1)
label3=Label(root,text="Exit Price").grid(row=2)
e1=Entry(root,bg='white')
e2=Entry(root,bg='white')
e3=Entry(root,bg='white')
e1.grid(row=0,column=1)
e2.grid(row=1,column=1)
e3.grid(row=2,column=1)
button=Button(root, text='calculate', command=myinsert)
button.grid(row=3,column=1)
clearb=Button(root, text="clear",command=myclear)
clearb.grid(row=3,column=0)
listb=Listbox(root,bg='light blue')
listb.grid(row=4,column=1, padx=20,pady=20)
root.mainloop()
```

![](img/500fa2fbde6ba78103d41f877ba6eb8c_117_0.png)

当你准备好创建其他项目时，请记住，在添加其他计算之前，使用下面所示的 'root=Tk' 和 mainloop 之间的代码会更容易。

```
root=Tk()
...
...
root.mainloop()
```

'button' 命令指向两个方法：要么使用 'get()' 并执行原型中的计算并填充列表框，要么清除列表框中的内容。

### 9.1.6 练习

与上一章相同，只是使用 Grid 而不是 pack。Grid 是最好的

# 10 WxWidgets

## 10.1 WxWidgets

WxWidgets 是一个广泛支持且可移植的 GUI API。它与 Tkinter 有一些相似之处，但功能更加全面和丰富。WxWidgets 高度依赖 OOP。从 http://wxpython.org 下载并按照说明进行安装。请不要下载 'wx3.0'。搜索 'wx2.8'。本章支持较旧版本的 Wx-widgets，以便与下一节中的 'PythonCard' 兼容。

以下是帮助你入门的小部件对象快速列表：

### 基础小部件

- wx.Window
- wx.Control
- wx.ControlWithItem
- 顶级小部件
- wx.Frame
- wx.MDIParentFrame
- wx.MDIChildFrame
- wx.Dialog
- wx.PopupWindow

### 容器 - 容器包含其他称为子小部件的小部件

- wx.Panel
- wx.Notebook
- wx.ScrolledWindow
- wx.SplitterWindow

### 动态小部件

这些是由用户编辑的小部件。

- wx.Button
- wx.BitmapButton
- wx.Choice
- wx.ComboBox
- wx.CheckBox
- wx.Grid
- wx.ListBox
- wx.RadioBox
- wx.RadioButton
- wx.ScrollBar
- wx.SpinButton
- wx.SpinCtrl
- wx.Slider
- wx.TextCtrl
- wx.ToggleButton

### 静态小部件 - 这些小部件显示用户未编辑的信息。

- wx.Gauge
- wx.StaticText
- wx.StaticBitmap
- wx.StaticLine
- wx.StaticBox

然后你有用于菜单、状态栏和工具栏的小部件。这些是你在应用程序开发中将使用的主要小部件对象。

- wx.MenuBar
- wx.ToolBar
- wx.Statusbar

### 第一步是导入 'wx'。

```
>>> import wx
```

```
>>> help('wx')
```

wx 包的帮助：

名称

wx

文件
/usr/lib/python2.6/dist-packages/
wx-2.6-gtk2-unicode/wx/__init__.py

模块文档
http://docs.python.org/library/wx

描述
#

```
# Name: __init__.py
# Purpose: The presence of this file turns this directory into a
# Python package.
#
#
# Author: Robin Dunn
#
#
# Created: 8-Aug-1998
# RCS-ID: $Id: __init__.py,v 1.11 2005/06/02 03:31:17 RD Exp $
# Copyright: (c) 1998 by Total Control Software
# Licence: wxWindows license
#
```

### 包内容

- __version__
- _animate
- _calendar
- _controls
- _controls_
- _core
- _core_
- gdi
- gdi_
- gizmos
- glcanvas
- grid
- _html
- _media
- _misc
- _misc_
- _stc
- _webkit
- _windows
- _windows_wizard
- xrc
- animate
- build (package)
- calendar
- xrc
- etc...

### 让我们创建一个窗口

```
#firstwx.py
import wx
app=wx.App()
frame=wx.Frame(None, -1, 'first')
frame.Show()
app.MainLoop()
```

以下是创建我们第一个 'wx' 应用程序的结构化方式。让我们将其迁移到一个类中。

```
#secondwx.py
import wx
class Blah(wx.App):
    def OnInit(self):
        frame=wx.Frame(None, -1, "I love python")
        frame.Show(True)
        self.SetTopWindow(frame)
        return 1
app=Blah()
app.MainLoop()
```

'wx.Frame' 是我们的构造函数容器，带有三个参数：None 用于父窗口，标识符 -1 用于窗口，标题为 "I love python"。接下来，我们需要显示框架，并将窗口设置为顶级窗口。如果该函数正确执行，它将具有值 '1'。下一步是初始化 "class: app=Blah()"，我们还需要循环它 'app.MainLoop()'。让我们使用 'PySimpleApp()' 进一步重构代码：注意此类可能已弃用，但仍然有效。

```
>>> help('wx.PySimpleApp')
Help on class PySimpleApp in wx:

class PySimpleApp(class PySimpleApp(App))
 |  A simple application class. You can just create one of these and
 |  then then make your top level windows later, and not have to worry
 |  about OnInit. For example.:
 |
 |  app = wx.PySimpleApp()
 |  frame = wx.Frame(None, title='Hello World')
 |  frame.Show()
 |  app.MainLoop()
 |
 | :see: `wx.App`
 |
 | Method resolution order:
 |  PySimpleApp
 |  App
 |  PyvApp
 |  EvtHandler
 |  Object
 |  __builtin__.__builtin__.__object
 |
 | Methods defined here:
 |
 | OnInit(self)
 |
 | __init__(self, redirect=False, filename=None, useBestVisual=False,
 |         clearSigInt=True)
 |  :see: `wx.App.__init__`
 |
 | ----------------------------------------------------------------------
 | Methods inherited from App:
 |
 | Destroy(self)
 |
 | MainLoop(self)
 |  Execute the main GUI event loop
 |
 | RedirectStdio(self, filename=None)
 |  Redirect sys.stdout and sys.stderr to a file or a popup window.
 |
 | RestoreStdio(self)
 |
 | SetOutputWindowAttributes(self, title=None, pos=None, size=None)
```

### 重构代码：

```
#thirdwx.py
import wx
class Blah(wx.Frame):
    def __init__(self,x,y,z):
        wx.Frame.__init__(self,x,y,z)
        app=wx.PySimpleApp()
        frame=Blah(x=None, y=-1,z="wow")
        frame.Show()
        app.MainLoop()
```

### 添加按钮：

```
#fourthwx.py
import wx
class Blah(wx.Frame):
    def __init__(self,x,y,z):
        wx.Frame.__init__(self,x,y,z)
        panel=wx.Panel(self)
        button=wx.Button(panel,label="press me")
        app=wx.PySimpleApp()
        frame=Blah(x=None, y=-1,z="wow")
        frame.Show()
```

### 让按钮执行类似关闭 Frame 的操作：

```
#fifthwx.py
import wx
class Blah(wx.Frame):
    def __init__(self,x,y,z):
        wx.Frame.__init__(self,x,y,z)
        panel=wx.Panel(self)
        button=wx.Button(panel,label="press me")
        self.Bind(wx.EVT_BUTTON,self.closebutton,button)
        def closebutton(self,event):
            self.Close(True)
        app=wx.PySimpleApp()
        frame=Blah(x=None, y=-1,z="wow")
        frame.Show()
```





### 10.1.1 PythonCard

没有集成开发环境（IDE）开发 GUI 应用程序可能非常乏味。以下是三个支持 python 的 IDE：

- 1. Open Komodo
- 2. PyQT
- 3. Eclipse

Eclipse 是一款非常流行的 IDE，主要用于 Java 或 C 编程。它支持 WxWidgets 和 python。如果您的应用程序达到高度复杂，您可能会发现自己在使用 Eclipse。由于 Eclipse 超出了本书的范围，我宁愿介绍 PythonCard。PythonCard 是一个使用 Python 语言的 GUI 构建工具。“PythonCard 的座右铭是：'简单的事情应该简单，复杂的事情应该是可能的。'”

本书的目标与 PythonCard 的座右铭一致，即快速开发图形应用程序。PythonCard 通过使用资源文件来定义表示（使用字典），从而将表示与应用程序逻辑分开。应用程序逻辑是一个单独的 python 文件。这使开发人员可以专注于应用程序逻辑，而不是小部件的大小、位置、颜色和功能等乏味方面。要开始我们的第一个应用程序，请从 http://pythoncard.sourceforge.net 下载“PythonCard”。

```python
#pcard1.py
from PythonCard import model
class blah(model.Background):
    pass
if __name__=="__main__":
    app=model.Application(blah)
    app.MainLoop()
```

现在如果您尝试运行脚本，会收到错误，因为您需要使用 "resourceEditor" 创建资源文件。

图 0.1：
pycard 模板

![](img/500fa2fbde6ba78103d41f877ba6eb8c_125_0.png)

### 带有 File->Exit 菜单的标准模板

- 文件
- 编辑
- 组件
- 选项
- 视图
- 帮助

### resourceEditor 属性编辑器（作为 supersue

名称：类

属性

名称：

与示例一样，您可以选择一个组件并选择 TextField。将文件保存为 'pcard1.rsrc.py'。当您运行 'pcard1.py' 时，窗口应该显示您新添加的 TextField 条目。

应用程序类是我们为希望处理的每个事件定义方法的地方。方法名很重要，因为它决定执行哪个代码块。方法名的形式是 on_(component_name)_(event name)。

以下是组件列表

- BitmapCanvas
- Button
- Calendar
- CheckBox
- Choice
- CodeEditor
- ComboBox
- Gauge
- Grid
- HtmlWindow
- IEHtmlWindow
- Image
- ImageButton
- List
- MultiColumnList
- Notebook
- PasswordField
- RadioGroup
- Slider
- Spinner
- StaticBox
- StaticLine
- StaticText
- TextArea
- TextField
- ToggleButton
- Tree

事件会自动绑定到每个组件，如下所示：

- gainFocus
- loseFocus
- mouseContextDoubleClick
- mouseContextDown
- mouseContextUp
- mouseDoubleClick
- mouseDown
- mouseDrag
- mouseEnter
- mouseLeave
- mouseMiddleDoubleClick
- mouseMiddleDown
- mouseMiddleUp
- mouseMove
- mouseUp
- timer
- mouseClick
- closefield
- keyPress

每个组件都存在诸如 'backgroundcolor'、命令字符串、字体、'foregroundColor'、名称位置、大小、'toolTip' 和 visible 等属性。PythonCard 随安装包附带了超过“65+”个应用程序示例，其中包含一个 samples 文件，一次性列出所有示例。

### 10.1.2 PythonCard 应用程序

PythonCard 是一个图形化所见即所得工具，用于为您的项目开发 WxWidget 界面。正是 resourceEditor 为每个小部件（如文本字段、按钮等）创建带有正确坐标的 XML 文件。您可以通过将数据作为字典文件传递到每个方法来利用 PythonCard API。让我们创建第一个 pythoncard 应用程序。我们将从一个简单的脚本开始。

```python
# basic file write
#bfile.py
def FileWrite(d):
    f=open('file.txt','a')
    f.write(d)
    f.close()
if __name__=='__main__':
    d=raw_input("enter something: ")
    FileWrite(d)
```

在上面的示例中，我们使用 raw_input 将内容写入文件。逐步验证一切非常重要。以下是一个测试脚本，用于验证文件是否能正确写入。

```python
#test.py
from bfile import *
d=raw_input('enter something: ')
FileWrite(d)
```

运行此脚本后，我们应该看到输入的数据出现在 'file.txt' 中。接下来，我们将其导入新应用程序。

```python
#app.py
from PythonCard import model
from bfile import *
class Minimal(model.Background):
    # pass
    def on_submit_mouseClick(self, event):
        namef = str(self.components.fname.text)
        name1 = str(self.components.lname.text)
        self.components.stest.text=''
        FileWrite(namef)
        FileWrite(name1)
        self.components.fname.text='' # clear text field
        self.components.lname.text='' # clear
        self.components.stest.visible=1
        self.components.stest.text=namef
    if __name__ == '__main__':
        app = model.Application(Minimal)
        app.MainLoop()
```

运行 **资源编辑器** 程序并创建一个事件方法。关键是将组件分配给 'namef' 和 'name1'。文件写入在应用程序中不明显，就像在幕后完成时那样。我们有另外两个组件用于文本字段。最后两个组件在单击 'bsubmit' 按钮后变得可见。当您构建方法时，小部件名称会更改为 'on_bsubmit_mouseClick'。请注意，应用程序在幕后写入 'file.txt'。

图 0.2：
pcard 公寓楼列表

### 公寓楼列表

- 文件

### 公寓楼入住

- 名：
- 姓：
- 房间：
- 提交

在 Firstname: 字段右侧的图像中，有一个名为 'test' 的 StaticText，默认不可见。我们正在使用所有组件进行所有操作。

我们正在将 (self.components.fname.text) 分配给 'namef'...

- 以下是资源文件：

```python
{'application': {'type':'Application',
'name':'Minimal',
'backgrounds': [
{'type': 'Background',
'name':'bgMin',
'title':'Apartment Complex List',
'size': (729, 639),
'menubar': {'type':'MenuBar',
'menus': [
{'type': 'Menu',
'name':'menuFile',
'label':'File',
'items': [
    {'type':'MenuItem',
    'name':'menuFileExit',
    'label':'E&xit\tAlt+X',
    'command':'exit',
    },
    ],
},
],
},
'components': [
    {'type':'StaticText',
    'name':'stest',
    'position':(318, 85),
    'text':'StaticText',
    'visible':False,
    },
    {'type':'Button',
    'name':'bsubmit',
    'position':(120, 231),
    'label':'Submit',
    },
    {'type':'StaticText',
    'name':'sroom',
    'position':(45, 189),
    'font':{'style': 'bold', 'faceName': u'Sans', 'family': 'sansSerif', 'size': 12},
    'text':'Room:',
    },
    {'type':'TextField',
    'name':'room',
    'position':(120, 181),
    },
    {'type':'StaticText',
    'name':'title',
    'position':(210, 13),
    'font':{'style': 'bold', 'faceName': u'Sans', 'family': 'sansSerif', 'size': 14},
    'text':'Apartment Complex Check in',
    },
    {'type':'TextField',
    'name':'lname',
    'position':(120, 128),
    'size':(170, 31),
    },
    {'type':'StaticText',
    'name':'slname',
    'position':(9, 140),
    'font':{'style':'bold', 'faceName': u'Sans', 'family':'sansSerif', 'size': 12},
    'text':'Lastname:',
    },
    {'type':'StaticText',
    'name':'sfame',
    'position':(7, 85),
    'font':{'style':'bold', 'faceName': u'Sans', 'family':'sansSerif', 'size': 12},
    'text':'Firstname:',
    },
    {'type':'TextField',
    'name':'fname',
    'position':(121, 78),
    'size':(170, 31),
    },
] # end components
} # end background
] # end backgrounds
}
```

### 10.1.3 总结：

即使有 IDE，您也可以在 Wx-widgets 上花费大量时间，使您的应用程序更具展示性和复杂性。使用 PythonCard，您有大量示例可供使用和重复使用。PythonCard 符合我们快速应用程序开发和可移植性的标准。

# 11 套接字和数据库

## 11.1 套接字编程

Python 有几个模块可用于访问应用层，例如 FTP、HTTP、Telnet、SSH 等。有时您需要实现自己的应用层协议。为此，我们使用（套接字）。

```python
>>>help('socket')
```



## 描述

本模块提供套接字操作及一些相关函数。
在 Unix 上，它支持 IP（互联网协议）和 Unix 域套接字。
在其他系统上，它仅支持 IP。特定于套接字的函数可作为套接字对象的方法使用。

- 函数：
- socket() – 创建一个新的套接字对象
- socketpair() – 创建一对新的套接字对象 [*]
- fromfd() – 从打开的文件描述符创建套接字对象 [*]
- gethostname() – 返回当前主机名
- gethostbyname() – 将主机名映射到其 IP 号
- gethostbyaddr() – 将 IP 号或主机名映射到 DNS 信息
- getservbyname() – 将服务名和协议名映射到端口号
- getprotobyname() – 将协议名（例如 'tcp'）映射到一个数字
- ntohs(), ntohl() – 将 16 位、32 位整数从网络字节序转换为主机字节序
- htons(), htonl() – 将 16 位、32 位整数从主机字节序转换为网络字节序
- inet_aton() – 将 IP 地址字符串（123.45.67.89）转换为 32 位打包格式
- inet_ntoa() – 将 32 位打包 IP 格式转换为字符串（123.45.67.89）
- ssl() – 安全套接字层支持（仅在配置时可用）
- socket.getdefaulttimeout() – 获取默认超时值
- socket.setdefaulttimeout() – 设置默认超时值
- create_connection() – 连接到一个地址，带有可选超时
- [*] 不在所有平台上都可用！

### 11.1.1 TCP 套接字

让我们从 TCP 服务器开始。下面的示例代码是客户端。在测试客户端文件之前，运行服务器很重要。代码要正常工作，必须同时拥有这两个文件。

```
#tcpc.py
import socket
HOST = 'localhost'
PORT = 8001
s = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
s.connect((HOST, PORT))
data = s.recv(1024)
s.close()
```

远程主机是“host=localhost”，因此在此示例中我们的主机是本地。端口是远程服务器上的 8001，套接字平台是 unix inet，sock stream 或用于数据报的 DGRAM。下面的示例使用 stream。现在，我们需要一个连接对象来绑定到主机/端口并接收 1024 位。然后我们可以观看数据流入缓冲区。现在，我们关闭该对象。下面是服务器：

```
#tcps.py
import socket
HOST = '127.0.0.1'
PORT = 8001
s = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
s.bind((HOST, PORT))
s.listen(1)
conn, addr = s.accept()
print 'Connected by', addr
conn.close()
```

这里的区别在于，我们使用 bind 对象将 IP 地址绑定到端口号。我们使用 accept 对象并将其分配给 'addr' 变量，然后发送一个确认。

- 首先运行 Python 'tcps.py' 服务器。
- 然后打开另一个终端或命令提示符并运行 'tcpcl.py' 客户端程序。

服务器将打印它从客户端端口数据流接收到来自 ('127.0.0.1', 444xx) 或类似内容的连接。这对我们的目的来说不太实用。让我们通过向客户端添加一些内容来发回一些数据。为此，将以下内容添加到最后一行 print 'Received', repr(data)。

```
#tcpcl.py
import socket
HOST = 'localhost'
PORT = 8001
s = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
s.connect((HOST, PORT))
data = s.recv(1024)
s.close()
print 'Received', repr(data)
```

现在再次启动服务器 'tcps.py'，并查看使用客户端连接时的结果（见下文）。你尚未真正接收到数据。服务器需要发送它。为此，我们需要向服务器添加一个 send 对象。

```
#cpc2.py
import socket
HOST = 'localhost'
PORT = 8001
s = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
s.connect((HOST, PORT))
s.send('Hello, world')
data = s.recv(1024)
s.close()
print 'Received', repr(data)
```

现在当你启动服务器并使用客户端连接时，你会注意到客户端打印出它收到了一个确认。要进一步测试你的代码，让客户端向服务器发送一些内容。如果你看到“socket address in use”，你可能需要关闭之前的服务器应用程序并重新启动服务器。

```
#cps2.py
import socket
HOST = '127.0.0.1'
PORT = 8001
s = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
s.bind((HOST, PORT))
s.listen(1)
conn, addr = s.accept()
print 'Connected by', addr
data=conn.recv(1024)
conn.send('Acknowledge')
print data
conn.close()
```

但首先我们必须修改服务器以接收该数据。

```
#cps3.py
import socket
HOST = '127.0.0.1'
PORT = 8001
s = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
s.bind((HOST, PORT))
s.listen(1)
conn, addr = s.accept()
print 'Connected by', addr
while 1:
    data= conn.recv(1024)
    if not data: break
    conn.send(data)
conn.close()
```

现在我们的客户端和服务器应用程序可以高效地相互通信。但是，如果要发送数据流，服务器上的循环可能会工作得更好一些。

客户端如下：

```
#cpc3.py
import socket
HOST = 'localhost'
PORT = 8001
s = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
s.connect((HOST, PORT))
while 1:
    data=raw_input("Text: ")
    if not data:
        break
    else:
        s.send(data)
        print "sent message:", data
s.close()
```

当你运行它时，只要客户端正在发送数据流，服务器就不会断开连接。例如，这是我输入的数据流：

```
Text: wow
send message: wow
Text: working
send message: working
Text: cool
send message: cool
Text:
```

所以客户端正在发送数据流，并将发送数据的结果打印到屏幕上。虽然两个打印语句可能有些多余，我们如何真正确定数据正在发送？为了验证这一点，我们向服务器添加一个打印语句。

```
#cps4.py
import socket
HOST = '127.0.0.1'
PORT = 8001
s = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
s.bind((HOST, PORT))
s.listen(1)
conn, addr = s.accept()
print 'Connected by', addr
while 1:
    data= conn.recv(1024)
    if not data: break
    conn.send(data)
    print 'sent: ', data
conn.close()
```

现在服务器将打印出已发送的数据，并在连接流丢失时中断服务器。我们还可以添加一个异常以实现优雅退出。（这是为了避免 TCPIP 三次握手数据流中的错误。）

### 11.1.2 UDP 套接字

UDP 套接字其实差别不大。例外是三次握手。使用 TCP 时，你需要 TCP 头标志 SYN、SYN/ACK 和 ACK。UDP 不太可靠，但在网络通信的其他方面有优势。它会无论是否有确认都发送数据。下面是一个 UDP 服务器：

```
#server.py
from socket import *
host = "localhost"
port = 8001
buf = 1024
addr = (host,port)
u= socket(AF_INET,SOCK_DGRAM)
u.bind(addr)
while 1:
    data,addr = u.recvfrom(buf)
    if not data:
        break
    else:
        print "Received message:", data
u.close()
```

客户端如下：

```
#client.py
from socket import *
host = "localhost"
port = 8001
buf = 1024
addr = (host,port)
u = socket(AF_INET,SOCK_DGRAM)
msg = "Send messages to server: ";
print "Message sent:", msg
while (1):
    data = raw_input("Text: ")
    if not data:
        break
    else:
        if(u.sendto(data,addr)):
            print "send message:",data
u.close()
```

请注意，这个 UDP 数据流在没有错误的情况下关闭。这是因为它不像 TCPIP 套接字那样有三次握手。你现在有足够的信息来构建利用网络连接的应用程序。

## 11.2 数据库 SQLite

SQLite 是原型设计和构建 SQL 数据库最方便、最快速的方法之一。但是请记住，SQLite 比人们意识到的更强大。它可以非常容易地与 MySQL 或 Postgress 竞争小型数据集。它还具有轻量级和可移植的优势。这里的所有概念都可以非常容易地应用到 MySQL 和 Postgress。

### 11.2.1 SQLite 入门

访问 http://www.sqlite.org 并下载适用于你系统的最新二进制文件。下面是在名为 'mytable.db' 的数据库中创建 '3' 个字段的示例。该表名为 'foo'。

```
./sqlite3 mytable.db
SQLite version 3.6.10
Enter ".help" for instructions
Enter SQL statements terminated with a ";"
```



sqlite> create table foo (id INTEGER PRIMARY KEY, fname VARCHAR(50),
   lname VARCHAR(50));
sqlite> insert into foo values (1,'john','doe');
sqlite> select * from foo
   ...> ;
1|john|doe
sqlite>

如你所见，这非常简单。另请注意，我在“select * from foo”中忘记了分号。我不得不在下一行输入它。以下是可使用的命令列表。

- .help
- .bail ON|OFF 遇到错误后停止。默认 OFF
- .databases 列出附加数据库名称和文件
- .dump ?TABLE? ... 以 SQL 文本格式导出数据库
- .echo ON|OFF 开启或关闭命令回显
- .exit 退出此程序
- .explain ON|OFF 开启或关闭适合 EXPLAIN 的输出模式。
- .header(s) ON|OFF 开启或关闭标题显示
- .help 显示此消息
- .import FILE TABLE 将数据从 FILE 导入到 TABLE
- .indices TABLE 显示 TABLE 上所有索引的名称
- .load FILE ?ENTRY? 加载扩展库
- .mode MODE ?TABLE? 设置输出模式，MODE 为以下之一：
- .csv 逗号分隔值
- column 左对齐列。（参见 .width）
- .html HTML <table> 代码
- .insert TABLE 的 SQL insert 语句
- .line 每行一个值
- .list 由 .separator 字符串分隔的值
- tabs 制表符分隔值
- tcl TCL 列表元素
- .nullvalue STRING 用 STRING 代替 NULL 值打印
- .output FILENAME 将输出发送到 FILENAME
- .output stdout 将输出发送到屏幕
- .prompt MAIN CONTINUE 替换标准提示符
- .quit 退出此程序
- .read FILENAME 执行 FILENAME 中的 SQL
- .schema ?TABLE? 显示 CREATE 语句
- .separator STRING 更改输出模式和 .import 使用的分隔符
- .show 显示各种设置的当前值
- .tables ?PATTERN? 列出匹配 LIKE 模式的表名称
- `.timeout MS` 尝试打开锁定的表，时长为 MS 毫秒
- `.timer ON|OFF` 开启或关闭 CPU 计时器测量
- `.width NUM NUM ...` 设置 "column" 模式的列宽

我们可以使用 ".schema" 查看表的描述。

```
./sqlite3 mytable.db
SQLite version 3.6.10
Enter ".help" for instructions
Enter SQL statements terminated with a ";"
sqlite> .schema
CREATE TABLE foo (id INTEGER PRIMARY KEY, fname VARCHAR(50),
lname VARCHAR(50));
sqlite>
```

我们可以轻松地按如下方式导出数据：

```
sqlite> .mode csv
sqlite> .output data.csv
sqlite> select * from foo;
sqlite> .quit
/home/knoppix:$ cat data.csv
1,john,doe
```

为了进一步强调 SQLite 的强大功能，您可以在命令行中执行查询。

```
./sqlite3 mytable.db "select * from foo;"
```

结果：

```
1|john|doe
```

此功能使 SQLite 非常强大。您可以在 bash 或 AWK 中快速编写脚本。您还可以导入 'OS' 或 'System' 以在外部访问应用程序，并使用 Perl、Python、'C' 或 'C++' 等语言。还提供库，因此您无需在外部调用程序。

### 11.2.2 Python SQLite

从 2.6 版本开始，SQLite 库已包含在核心 Python 包中。让我们创建另一个名为 user.db 的表，类似于上面的入门示例。

```python
#create.py
# create user.db
import sqlite3
con = sqlite3.connect('user.db')
cur = con.cursor()
cur.execute('CREATE TABLE userinfo (id INTEGER PRIMARY KEY, fname
VARCHAR(20),
lname VARCHAR(30))')
con.commit() # comment back
cur.execute('INSERT INTO userinfo (id, fname, lname) VALUES(NULL, "john",
"doe")')
con.commit()
cur.execute('SELECT * FROM userinfo')
print cur.fetchall()
```

列出记录：

```python
#record.py
# list information in table
import sqlite3
con=sqlite3.connect('user.db')
cur=con.cursor()
cur.execute('SELECT * FROM userinfo')
print cur.fetchall()
```

添加新记录：

```python
#record1.py
# list information in table
import sqlite3
con=sqlite3.connect('user.db')
cur=con.cursor()
cur.execute('insert into userinfo(id,fname,lname) VALUES(NULL, "george",
"peterson")')
con.commit()
cur.execute('SELECT * FROM userinfo')
print cur.fetchall()
```

更新记录：

```python
#update.py
# list information in table
import sqlite3
con=sqlite3.connect('user.db')
cur=con.cursor()
cur.execute("update userinfo set lname='bob' where fname='george'")
con.commit()
cur.execute('SELECT * FROM userinfo')
print cur.fetchall()
cur.close()
con.close()
```

请注意，最后一行关闭了游标和连接。

### 11.2.3 练习

- 1. 使用套接字创建一个非常简单的聊天服务器
- 2. 创建包含姓名、电话号码、地址等的家庭通讯录

# 12 CGI, WSGI 框架开发

## 12.1 CGI

CGI 是将应用程序带到 Web 上的快速且粗糙的方法。“公共网关接口”（CGI）是一种 Internet 标准，定义了 Web 服务器软件如何使用编程语言或脚本语言生成页面。Perl 是此用途中最常用的脚本语言。然而，几乎任何语言都可以使用。大多数语言都有可以使用 CGI 的库，甚至 Unix bash 脚本也可以用于构建页面。有关在 Mac 上设置 Apache 的说明，请访问此网址：http://www.cgi101.com/book/connect/mac.html。对于 Windows 或 Linux，请访问 http://www.apache.org

以下是 bash 脚本示例：

```bash
#!/bin/bash
echo "Content-type: text/html\n"
echo "<html>"
echo "<p>Hello world"
echo "</html>"
```

*以下是 Python 脚本示例：*

```python
#!/usr/bin/python
#firstweb.py
print 'Content-type: text/html\n\n'
print "hello world"
```

这里的关键是 "Content-type" 和 "print" 语句。在 Apache Web 服务器中，您可以将文件放在 'cgi-bin' 目录中以执行。您还可以将文件重命名为带有 '.pl' 扩展名，这是 Perl 用于 'cgi-bin' 应用程序的默认扩展名。如果您有权访问 apache "httpd.conf"，则需要将扩展名添加到 'AddType' 处理程序中，例如：

```
    #AddType application/x-httpd-pl .py .pyc
```

'.py' 或 '.pyc' 将允许您在 '/cgi-bin' 目录中执行 Python 应用程序。请使用 “chmod +x script.py” 测试以确保可以执行您的应用程序。以下是使用变量的示例。

```python
#secweb.py
print 'Content-type: text/html\n\n'
var="Hello world"
print """
    <html><head>
    <title> Second Web Page</title>
    </head><body>
    <h1> Message to you: %s</h1>
    </body>
    </html>
    """ % var
```

另请注意，我将大部分内容都放在 print """ """ % var 的引号内。以下是一个简单表单的示例。

```python
#form.py
print "Content-type: text/html\n\n"
print """
    <html>
    <form action="pform.py" method="get">
    First Name: <input type="text" name="fname"> <br>
    Last Name: <input type="text" name="lname">
    <input type="submit" value="Submit">
    </form>
    """
```

但是，您可以将上述表单留在常规 HTML 文件中。请确保在 action 语句中调用正确的文件，*action="pform.py"* 或 *action="/cgi-bin/pform.py"* 。所有这些示例都假设您在 'cgi-bin' 目录中。要执行实际工作，您将使用另一个文件来检索表单中存储的值。

```python
#pform.py
import cgi,cgitb
form=cgi.FieldStorage()
#get data from fields
firstname=form.getvalue('fname')
lastname=form.getvalue('lname')
print "Content-type: text/html\n\n"
print """
    <html>
    <h1>Entries from form</h1>
    <p>First name is: %s
    <p>Last name is: %s
    <hr>
    </html>
    """ % (firstname,lastname)
```

请注意导入 cgi、cgitb 和 FieldStorage() 函数。

```
    >>>help('cgi')
    Help on module cgi:
    NAME
    cgi - Support module for CGI (Common Gateway Interface) scripts.
    FILE
    /usr/lib/python2.6/cgi.py
    MODULE DOCS
    http://docs.python.org/library/cgi
    DESCRIPTION
    This module defines a number of utilities for use by CGI scripts
    written in Python.
    CLASSES
    UserDict.UserDict
    FormContentDict
    FormContent
    SvFormContentDict
    InterpFormContentDict
    FieldStorage
    ...
```

以下是 cgitb

```
    >>>help('cgitb')
    Help on module cgitb:
    NAME
    cgitb - More comprehensive traceback formatting for Python scripts.
```





## FILE
/usr/lib/python2.6/cgitb.py

### MODULE DOCS
http://docs.python.org/library/cgitb

### DESCRIPTION

要启用此模块，请执行：
import cgitb; cgitb.enable()
在脚本顶部。enable() 的可选参数为：
display - 如果为 true，则在 Web 浏览器中显示回溯
logdir - 如果设置，则将回溯写入此目录中的文件
context - 为每个堆栈帧显示的源代码行数
format - 'text' 或 'html' 控制输出格式
默认情况下，回溯会显示但不保存，上下文为 5 行
且输出格式为 'html'（为了与该模块原始用途的向后兼容性）
或者，如果您已捕获异常并希望 cgitb 为您显示它，
请调用 cgitb.handler()。handler() 的可选参数是一个
3 项元组 (etype, evalue, etb)，与 sys.exc_info() 的值类似。
默认处理程序将输出显示为 HTML。

## CLASSES

### HOOK

class Hook
...

非常简单，我们从表单中提取值并将其分配给变量。
以下是检索用户名和密码的示例。

```python
#pform2.py
print "Content-type:text/html\n\n"
print """
<html>
<form action="pform2.py" method="get">
Username: <input type="text" name="username"> <br>
Password: <input type="text" name="password">
<input type="submit" value="Submit">
</form>
"""
```

最好将密码类型更改为 type="hidden"。进行此更改并再次处理表单。

```python
#pform2.py
import cgi,cgitb
#form=cgi.FieldStorage()
#get data from fields
mypass="jpasswd"
def webpage(username,password):
    print """
        <html>
        <h1>Entries from form</h1>
        <p>First name is: %s
        <p>Last name is: %s
        <hr>
        </html>
    """ % (username,password)
def login():
    print "Content-type:text/html\n\n"
    form=cgi.FieldStorage()
    if form.has_key("username") and form.has_key("password"):
        token=form["password"].value
        if (token==mypass):
            webpage(form["username"].value,form["password"].value)
        else:
            print "<h1>Wrong username or password!!!</h1>"
login()
```

您会注意到从 'UserDict' 方法继承的新方法 form.has_key(self,key)。我将其分配给变量 token。如果“mypass == token”的值成立，则将使用 'else' 语句 "Wrong username or password!!!" 处理 webpage() 方法。需要注意：本章不包含 Cookie 和会话。我不太倾向于编写 Cookie 来处理网页的会话管理。我发现当我在编写代码时走到那一步，不如直接迁移到 Django 等 Web 框架，本书中包含了 Django。您可以选择应用最小的加密数据编码，例如 base64。

示例：

```python
decode=base64.b64decode('encoded_string')
```

要加密：

```python
#crypt.py
import base64
print base64.b64encode("mypassword")
```

### 要解密：

```python
#decrypt.py
import base64
print base64.b64decode('bXlwYXNzd29yZA==')
```

如果我想在企业环境中使用此功能，我可能会配置使用 crypt 库以获得更强的安全性。我会将加密密码存储在 SQLite 数据库中，我的会话将由 Python random 库与 'username' 结合控制并仅进行一次身份验证。然后我会携带 'username' 的参数并将会话绑定到每个页面。我曾考虑使用部分密码作为会话，并结合 random() 来弥补 random() 库的弱点，从而增加安全性。如果您在开发中走到了那一步，也许应该选择一个管理身份验证解决方案的 Web 框架，例如 Django。

## 12.2 WSGI

根据 Python 增强提案 (PEP) 333。Web 服务器网关接口 (WSGI) 通过使用回调来工作。应用程序使用一个函数来调用请求：application(environ, start_response)

- environ - 这是一个 Python 字典，包含 CGI 定义的环境变量，包括用于 POST 变量的 "wsgi.input"。
- start_response - 用于返回 HTTP 头的回调。
- start_response(status, response_headers, exc_info=None)
  - status - 这是一个 HTTP 状态字符串
  - response_headers - 包含 2 个元组，标头和键值。
  - exc_info - 异常处理

例如：

```python
#first.py
from cgi import *
def hello(environ, start_response):
    start_response('200 OK', [('Content-Type', 'text/html')])
    return ["<p>Hello World, and good day!!!</p>"]
if __name__ == "__main__":
    from wsgiref.simple_server import make_server
    srv = make_server('localhost', 8080, hello)
    srv.serve_forever()
```

起初看起来可能很奇怪，但它的设计是为了满足广泛的潜在框架和服务器。start_response 将数据写入输出屏幕，如下所示：“python first.py”

打开浏览器并使用以下链接访问网站：http://127.0.0.1:8080

```
localhost.localdomain -- [09/Mar/2011 16:09:59] "GET /favicon.ico HTTP/1.1"
200 35
localhost.localdomain -- [09/Mar/2011 16:10:02] "GET /favicon.ico HTTP/1.1"
200 35
localhost.localdomain -- [09/Mar/2011 16:10:02] "GET / HTTP/1.1" 200 35
```

此处需要注意的关键是独立服务器 wsgiref：

```
help('wsgiref')
wsgiref - wsgiref - a WSGI (PEP 333) Reference Library
FILE
/usr/lib/python2.6/wsgiref/__init__.py
MODULE DOCS
http://docs.python.org/library/wsgiref
DESCRIPTION
Current Contents:
* util – Miscellaneous useful functions and wrappers
* headers – Manage response headers
* handlers – base classes for server/gateway implementations
* simple_server – a simple BaseHTTPServer that supports WSGI
* validate – validation wrapper that sits between an app and a server
to detect errors in either
* handlers – base classes for server/gateway implementations
* simple_server – a simple BaseHTTPServer that supports WSGI
* validate – validation wrapper that sits between an app and a server
to detect errors in either
To-Do:
* cgi_gateway – Run WSGI apps under CGI (pending a deployment standard)
* cgi_wrapper – Run CGI apps under WSGI
* router – a simple middleware component that handles URL traversal
...
```

为了更实际的方法，让我们使用变量创建另一个框架。

```python
#hello.py
from cgi import *
def hello(environ, start_response):
    par= parse_qs(environ.get('QUERY_STRING', ''))
if 'aname' in par:
    aname= escape(par['aname'][0])
else:
    aname= 'World'
    start_response('200 OK', [('Content-Type', 'text/html')])
    return ["<p>Hello %(aname)s!</p>" % {'aname':aname}]
if __name__ == '__main__':
    from wsgiref.simple_server import make_server
    srv = make_server('localhost', 8080, hello)
    srv.serve_forever()
```

在此场景中，我们将查询设置为“par”变量，并计划以字典形式返回该变量。现在可以访问以下地址的网站：

http://127.0.0.1:8080/?aname=William

残酷的现实是，编写 WSGI 应用程序相对容易，但编写框架却异常困难且乏味。您需要考虑许多事情，包括 URL 处理程序。如果有必要为每个 URL（每个页面、文件、媒体）编写代码，正则表达式将有所帮助。您需要编写一个与服务器的接口，用于负载、内存、端口，以及一个“中间件”来处理异常处理、请求和预处理，最后但同样重要的是，调试问题。您还需要某种模板系统，否则所有 HTML 都将被封装在 Python 代码中。媒体集成也很重要，因为 'wsgi' 不太擅长处理媒体。建议让 Apache 等 Web 服务器处理媒体文件。使用 WSGI PEP 333 的 Web 框架示例包括 Django、CherryPy 和 Pylons。应该指出，Python 还有更多框架，包括：Zope、Quixote、Webware、SkunkWeb 等。这些框架各自都有自己的中间件。

### 12.2.1 创建 Web 框架

以下是我称之为“raspberrypi Web 框架”的一段代码的粗糙脚手架。目前它缺少中间件、ORM 和其他错误处理功能。有关此的更多信息可以在以下网址找到：http://github.com/thecount12/raspberryweb。

这是从零开始构建 Web 框架的一个绝佳跳板。A


下方的大段代码已被注释掉。它是如何使用该类的示例。

```python
import re
import traceback
from jinja2 import Template
from jinja2 import Environment, FileSystemLoader, PackageLoader
e = Environment(loader=FileSystemLoader('~/raspberry/web/templates'))
#template=Template("Hello { name}!")
from cgi import parse_qs,escape
class Raspberry:
    """raspberry web framework.
    example:
    class application(Raspberry):
        urls = [
            ("/", "index"),
            ("/hello/(.*)","hello"),
            ("/jinja/(.*)","jinja"),
            ("/tmpl/(.*)","tmpl"),
            ("/tmpl2/(.*)","mpl2")
        ]
    def GET_index(self):
        return "Main Page"
    def GET_hello(self,name):
        return "Hello, %s!" % name
    def GET_jinja(self,name):
        return str(template.render(name="John Doe"))
    def GET_tmpl(self,name):
        Rtemplate=e.get_template('mytemplate.html')
        return str(Rtemplate.render())
    def GET_tmpl2(self,name):
        Rtemplate=e.get_template('mytemp2.html')
        dict={'name':'will','last':'gunn'} #{dict} in template
        return str(Rtemplate.render(dict=dict))
    template/
    mytemp2.html
    {% if dict %}
    <p>{{dict}}
    <p>{{dict.name}}
    <p>{{dict.will}}
{% endif %}
        """
    def __init__(self, environ, start_response):
        self.environ = environ
        self.start = start_response
        self.status = "200 OK"
        self._headers = []
    def header(self, name, value):
        self._headers.append((name, value))
    def __iter__(self):
        try:
            x = self.delegate()
            self.start(self.status, self._headers)
        except:
            headers = [("Content-Type", "text/plain")]
            self.start("500 Internal Error", headers)
            x = "Internal Error:\n\n" + traceback.format_exc()
            # return value can be a string or a list. we should be able to
            # return an iter in both the cases.
            if isinstance(x, str):
                return iter([x])
            else:
                return iter(x)
    def delegate(self):
        path = self.environ['PATH_INFO']
        method = self.environ['REQUEST_METHOD']
        for pattern, name in self.urls:
            m = re.match('^' + pattern + '$', path)
            if m:
                # pass the matched groups as args
                args = m.groups()
                funcname = method.upper() + "_" + name
                func = getattr(self, funcname)
                return func(*args)
        return self.notfound()
    def webinput(self, key):
        data=parse_qs(self.environ['QUERY_STRING'])
        item=data.get(key,["/"])[0] # (key,[]) return list same key
        return escape(item)
    def webpost(self):
        try:
            rbodysize=int(self.environ.get('CONTENT_LENGTH',0))
        except (ValueError):
            rbodysize=0
        request_body=self.environ['wsgi.input'].read(rbodysize)
        d=parse_qs(request_body)
        return d
    def webformat(self,data,key):
        item=data.get(key,["/"])[0]
        return escape(item)
class application(Raspberry):
    ahtml=""" <html><form method="post">
    <p>fname: <input type="text" name="fname">
    <p>lname: <input type="text" name="lname">
    <p><input type="submit" value="Submit"></form>
    </html>
    """
    urls = [
        ("/", "index"),
        ("/hello/(.*)", "hello"),
        ("/jinja/(.*)", "jinja"),
        ("/tmpl/(.*)", "tmpl"),
        ("/tmpl2/(.*)", "tmpl2"),
        ("/storage/(.*)", "storage"),
        ("/storage2/(.*)", "storage2"),
        ("/mypost/", "mypost"),
        ("/mypost2/", "mypost2")
    ]
    def GET_index(self):
        return "Main Page"
    def GET_hello(self, name):
        return "Hello, %s!" % name
    def GET_jinja(self,name):
        return str(template.render(name="John Doe"))
    def GET_tmpl(self,name):
        Rtemplate=e.get_template('mytemplate.html')
        return str(Rtemplate.render(name))

    def GET_tmpl2(self,name):
        Rtemplate=e.get_template('mytemp2.html')
        dict={'name':'will','last':'gunn' #{dict}} in template
        return str(Rtemplate.render(dict=dict))

    def GET_storage(self,name):
        d=parse_qs(self.environ['QUERY_STRING'])
        print d
        print "asdf: %s" % d.get('id',[''])[0]
        print "fort: %s" % d.get('foo',[''])[0]
        return "Storage: %s" % name

    def GET_storage2(self,name):
        f=self.webinput('id')
        print f
        return "hello %s" % f

    def GET_mypost(self):
        return self.thehtml

    def POST_mypost(self): # error if GET does not exist first
        try:
            rbodysize=int(self.environ.get('CONTENT_LENGTH','0'))
        except (ValueError):
            rbodysize=0
        request_body=self.environ['wsgi.input'].read(rbodysize)
        d=parse_qs(request_body)
        print d
        return "strange"

    def GET_mypost2(self):
        return self.thehtml

    def POST_mypost2(self):
        res=self.webpost()
        print res
        firstname=self.webformat(res,'fname')
        lastname=self.webformat(res,'lname')
        print firstname
        print lastname
        return "interesting"
if __name__ == '__main__':
    from wsgiref import simple_server
    httpd = simple_server.make_server('192.168.1.126', 8080, application)
    try:
        httpd.serve_forever()
    except KeyboardInterrupt:
        pass
```

### 12.2.2 总结

创建 Web 框架既有成就感又充满挑战。以下是框架中包含的一些功能。

- Paste 或等效工具
- ORM - SQLAlchemy
- 表单功能
- 改进的模板功能
- 用于 CSS 和 JavaScript 等媒体的 /static/ 开发
- 缓存
- 多线程
- 内存管理

### 12.2.3 练习

- 1. 将 base64 替换为 md5
- 2. 将 SQLite 替换为 MySQL
- 3. 使用表单创建 'username' 和密码身份验证，并将身份验证凭据存储在数据库中。

# 13 Django

## 13.1 Django

在前几章中，你已经学习了关于 Python 和 Web 的大量知识。本章专注于快速构建一个全面的网站，无需承受创建和维护网站时常伴随的重复性编程任务的琐碎与麻烦。要实现这一目标，需要一个 Web 框架。Python 有大量的 Web 框架可供使用。它们通常被称为内容管理框架（CMF），或被理解为内容管理系统（CMS）。

Django 使用模型-视图-控制器（MVC），这是一种通过模型定义和访问数据，但与请求和路由逻辑分离的软件开发方法。该模型也与用户界面（即视图）分离。

MVC 允许组件松散耦合。开发人员可以更改应用程序某部分的 URL，而不影响底层实现。设计人员可以更改页面的 HTML，而无需触及呈现它的 Python 代码。数据库“管理员”可以重命名数据库表，并在单个位置指定更改，而无需对数十个文件运行查找和替换。

### 13.1.1 设置 Django

使用类似 Ubuntu 的基于 Debian 的 Linux 发行版，可以通过 apt 包管理器获取软件包。键入以下命令：`apt-get install python-django`。如果你运行的是 Mac OS，请键入：`pip install Django`。你需要以 root 身份运行上述命令才能生效。

所有网站开发都应在 Apache 之外进行。Apache 的集成将在教程末尾介绍。

### 13.1.2 创建项目

要创建包含项目数据的目录，请先键入以下命令：

```
django-admin.py startproject fooblah
```

fooblah 目录将包含 4 个文件。

- 1. `__init__.py`: Python 模块的占位符
- 2. `manage.py`: 用于启动服务
- 3. `settings.py`: 隐含设置
- 4. `urls.py`: 路径，使用正则表达式进行搜索

然后在 "fooblah" 目录中运行以下命令：

```
python manage.py runserver
```

这将在端口 8000 上启动 Django 框架。默认情况下，你可以访问：


http://127.0.0.1:8000/

更改端口或 IP 地址可以按以下方式完成：在运行命令之前，你需要知道计算机的 IP 地址。你的 IP 地址将与下面看到的不同。

```
python manage.py runserver 8080
```

```
python manage.py runserver 192.168.1.1:8000
```

### 13.1.3 创建视图

下一步是创建视图。通常名称将是 'views.py'，但可以是任何名称。文件的内容才是重要的。在 'fooblah' 目录中。键入以下命令：python manage.py startapp blah

blah

进入“blah”目录并打开 views.py，添加以下内容：

```
#views.py
from django.http import HttpResponse
def hello(request):
    return HttpResponse("My new web view")
```

现在在“fooblah”目录中打开 settings.py，并将“blah”添加到 INSTALLED_APPS，如下所示：

```
INSTALLED_APPS = (
    'django.contrib.admin',
    'django.contrib.auth',
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.messages',
    'django.contrib.staticfiles',
    'django.contrib.flatpages',
    'django.contrib.sites',
    'blah',
)
```

下一步是编辑“fooblah”目录中的 urls.py。

```
#urls.py
from blah.views import hello
#add just below (r'^admin/' etc... don't forget comma ","
url("^hello/$", hello),
```

请注意，我们将 "^hello/$" 匹配到函数 'hello'。要查看页面，在浏览器中打开 http://localhost:8000/hello。如果进入任何其他目录，将会出现 404 错误。让我们向根站点添加一些内容并创建以下函数。

```
#views.py
def newroot(request):
    return HttpResponse("oh wow")
#urls.py
from blahsite.views import newroot
url(r"^$",newroot),
```

### 13.1.4 动态内容：datetime()

为了使网站更加动态，我们将对现有文件进行一些修改。

```
#views.py
import datetime
def mydate(request):
    now = datetime.datetime.now()
    html = "<html><body>The current time is %s.</body></html>" % now
    return HttpResponse(html)
```

```
#urls.py
from blahsite.views import mydate
url(r"^mytime/$", mydate),
```

随时访问网站 http://localhost:8000/mytime。问题是，这仍然是硬编码的，对于快速更改不够灵活。我们需要允许设计人员在不了解 Python 的情况下更改 HTML 页面。

### 13.1.5 模板

我喜欢在将代码交给网页设计人员之前先在本地测试我的模板。完成后，他们可以对 HTML、JS 或 CSS 进行调整。

```
#views.py
from django.template import Template, Context # templatemydate
def templatemydate(request):
    now=datetime.datetime.now()
    t=Template("<html><body>It is now {{ tempdate }}.</body></html>")
</html>")

html=t.render(Context({'tempdate': now})))
```

```
#urls.py
from fooblah.views import templatemydate
url(r"^tempdate/$", templatemydate),
```

### 13.1.6 免费 HTML 开发

我们几乎已经到了图形设计师可以完全自由地设计网站的地步。设计师需要访问并调整 'base.html' 模板。本质上，这就像一个 HTML 模板。你需要编辑 settings.py 并在 "TEMPLATES = [" 下更改以下标记：

```
'DIRS': [],
'DIRS': [os.path.join(BASE_DIR,'django_templates')],
```

你还需要创建一个名为 'django_templates' 的目录，用于包含新的 HTML 文件。这需要放在站点的根目录下。在此示例中，请确保新目录位于 'fooblah' 目录中。

```
#base.html
<html>
<body>
<center><h1>This is my base.html file</h1></center>
I can enter all kinds of strange stuff here
<p>
{% block content %} {% endblock %}
</body></html>
```

任何与 Python 相关的信息都将在以下位置找到：{% block content %} {% endblock %} 。

```
#date2.html
{% extends "base.html" %}
{% block content %}
it is now {{ thedate }}.
<b>
<p>
<pre>
calculate 2+2={{ mcalc}}
</pre>
{% endblock %}
```

### 现在为 'date2.html' 创建视图

```
#views.py
def d2(request):
    calc=2*2
    now=datetime.datetime.now()
    t=get_template('date2.html')
    html=t.render(Context({'thedate': now, 'mcalc':calc}))
    return HttpResponse(html)
```

```
#urls.py
from fooblah.views import d2
url(r'^dt/$',d2),
```

让我们修改根 URL 并使其指向 index.html。不要忘记在 Django_templates 目录中创建 index.html。你还需要导入一个名为 render_to_response 的新库。

```
#views.py
from django.shortcuts import render_to_response
def newroot(request):
    #return HttpResponse("oh wow")
    return render_to_response("index.html")
```

### 13.1.7 管理屏幕

'admin' 屏幕本质上是空的，因为我们尚未添加任何模型（数据库）。为了为 'flatpages' 的管理铺平道路，请将以下内容添加到 settings.py。在大多数情况下，这些是已经存在的默认设置。

```
#settings.py
INSTALLED_APPS=(
    'django.contrib.admin',
```

还要确保 DATABASE_ENGINE 和 _NAME 已设置：

```
DATABASE_ENGINE = 'sqlite3'
DATABASE_NAME = 'whatever.db' , now run: python manage.py migrate
```

它将执行以下行：

```
Applying contenttypes.0001_initial...OK
Applying auth.0001_initial...OK
```

接下来，你需要在 urls.py 中添加条目，尽管默认安装可能已经包含此内容。

```
#urls.py
#uncomment admin
from django.contrib import admin
(r'^admin/', include(admin.site.urls)),
```

现在访问网站 http://127.0.0.1:8000/admin。你将看到用户登录屏幕。将有两个部分，称为 Auth 和 Sites。Auth 包含 Groups 和 Users。Sites 包含 Sites，默认情况下为 example.com。为了建立项目查看应用所需的最终连接，请将以下内容添加到 'settings.py'，然后创建超级用户以便你可以访问管理屏幕。验证你是否在包含 manage.py 的目录中，否则将无法工作。

创建超级用户的代码如下：python manage.py createsuperuser

```
#settings.py
INSTALLED_APPS = (
    'django.contrib.flatpages',
    'django.contrib.sites',
MIDDLEWARE_CLASSES = (
    'django.contrib.flatpages.middleware.FlatpageFallbackMiddleware',
```

还要在 settings.py 中在 ALLOWED_HOSTS =[] 下方添加以下内容，请添加：

```
SITE_ID=1
```

现在运行：python manage.py migrate

你还需要在 'django_templates' 下创建一个名为 'flatpages' 的目录来创建默认模板。在此示例中，我们将使用以下代码作为模板。

```
#default.html
<html>
<body>
{{ flatpage.content }}
</body>
</html>
```

管理页面现在包含 flatpage 部分。让我们在管理屏幕下添加以下三个 flatpage

### /about/ 页面

在 URL 中：/about/
标题：关于任何事物
内容：添加以下 HTML
<center><h1>关于</h1></center>
<p>关于我们的公司!!!
<hr>
<p><a href="/about/"> 关于 </a>
<p><a href="/info">信息</a>
<p><a href="/contact">联系</a>
Sites: example.com

### /contact/ 页面

Sites: example.com
在 URL 中：/contact/
标题：联系
内容：添加以下 HTML
<center><h1>联系</h1></center>
<p>请通过以下号码和电子邮件联系我们的工程师
<hr>
<p><a href="/about/"> 关于 </a>
<p><a href="/info">信息</a>
<p><a href="/contact">联系</a>
Sites: example.com

### /info/ 页面

Sites: example.com
在 URL 中：/info/
标题：信息
内容：添加以下 HTML
<center><h1>信息</h1></center>
<p>这是我的信息页面
<hr>
<p><a href="/about/"> 关于 </a>
<p><a href="/info">信息</a></p>
<p><a href="/contact">联系</a></p>

Sites: example.com

你现在可以访问这些网站：

- http://127.0.0.1:8000/about/
- http://127.0.0.1:8000/contact/
- http://127.0.0.1:8000/info/

你也可以按以下方式使用 base.html：

```
#default.html
{% extends "base.html" %}
```

base.html 通常位于 templates 目录中，而不是 /flatpages 目录。在 base.html 中，你将在 "block content" 语句中添加 {{ flatpage.content }}，如下所示：

```
{% block content %}
{{ flatpage.content }}
{% endblock %}
```

如果你想使用 getbootstrap.com 之类的主题，可以使用 bootstrap、boilerplate 或 grid960.gs 等流行的响应式库将代码集成到 'base.html' 中。例如，此示例使用来自 getbootstrap.com 的轮播主题。下一个静态内容部分包含从 getbootstrap.com 下载的 CSS 文件和/或 JavaScript 文件。你需要编辑文件并更改每个媒体文件的路径。例如：

```
"/static/dist/js/getbootstrap.min.js"
```

### 13.1.8 静态内容

所有媒体（如图像、视频、JavaScript 文件和 CSS 样式表）都将放置在根目录中包含的 'static' 目录中。你还需要按以下方式编辑 settings.py
将这些条目添加到文件底部：

```
STATIC_URL = '/static/'
STATIC_ROOT = 'staticfiles'
```

在 'BASE_DIR' 下方添加此语句：

```
STATICFILES_DIRS=(
```


os.path.join(BASE_DIR,'static'),
)

### 13.1.9 基础博客

以下是基础博客的脚手架。

```python
python manage.py startapp blog
```
#urls.py
from blog.views import blog
url(r'^blog/', blog),
#blog/models.py
class Post(models.Model):
    title=models.CharField(max_length=60)
    body=models.TextField()
    created = models.DateTimeField(auto_now_add=True)
    def __unicode__(self):
        return self.title
```

另外运行以下命令：python manage.py makemigrations python manage.py migrate #settings.py 将 blog 添加到 INSTALLED_APPS

现在您已为博客创建了模型或 'DB'，可以通过运行以下命令激活数据库模型：python manage.py makemigrations python manage.py migrate

SQL 查询的副本可在应用目录 blog/migrations 中找到，供历史参考。在 blog 目录中，找到 admin.py 文件。如果看不到，则创建一个新文件并将其命名为 admin.py。管理界面允许您填充新创建的博客模型。

```python
#blog/admin.py
from django.contrib import admin
from blog.models import Post
class PostAdmin(admin.ModelAdmin):
    search_fields=["title"]
admin.site.register(Post,PostAdmin)
```

现在您已添加 'admin' 标签。访问网站 http://localhost:8080/admin。进入博客并添加新文章！就这么简单！接下来，创建几个测试文章。这将帮助我们在为新博客内容创建视图时验证一切是否正常工作。在下面的代码中，我们为文章创建了一个视图以及 2 个新 HTML 页面（list.html 和 base.html）。

```python
#blog/views.py
from django.core.paginator import Paginator, InvalidPage, EmptyPage
from django.core.urlresolvers import reverse
from blog.models import *
def blog(request):
    """Main listing."""
    posts = Post.objects.all().order_by("-created")
    paginator = Paginator(posts, 2)
    try: page = int(request.GET.get("page", '1'))
    except ValueError: page = 1
    try:
        posts = paginator.page(page)
    except (InvalidPage, EmptyPage):
        posts = paginator.page(paginator.num_pages)
    return render_to_response("list.html", dict(posts=posts,
    user=request.user))
```

```html
#django_templates/base.html
<head>
<title>
{% block title %}MyBlog{% endblock %}
</title>
</head>
<body>
<div id="sidebar"> {% block sidebar %} {% endblock %} </div>
<div id="container">
    <div id="menu">
{% block nav-global %}
<!-- MENU -->
<h3>MyBlog</h3>
{% if user.is_staff %}
<a href="{% url 'admin:index' %}">Admin</a>
<a href="{% url 'admin:blog_post_add' %}">Add post</a>
{% endif %}
{% endblock %}
    </div>
<div id="content">
{% block content %}{% endblock %}
</div>
</div>
</body>
</html>
#django_templates/list.html
{% extends "base.html" %}
{% block content %}
<div class="main">
<!-- Posts -->
<ul>
{% for post in posts.object_list %}
<div class="title">{{ post.title }}</div>
<div class="time">{{ post.created }}</div>
<div class="body">{{ post.body|linebreaks }}</div>
</ul>
{% endfor %}
</ul>
<!-- Next/Prev page links -->
{% if posts.object_list and posts.paginator.num_pages > 1 %}
<div class="pagination" style="margin-top: 20px; margin-left: 0px; ">
<span class="step-links">
{% if posts.has_previous %}
<a href="?">newer entries &lt;&lt;</a>
{% endif %}
<span class="current">
<p>&nbsp;Page {{ posts.number }} of {{ posts.paginator.num_pages }}
</span>
{% if posts.has_next %}
<a href="?">older entries &gt;&gt;</a>
{% endif %}
</span>
</div>
{% endif %}
</div>
<p><a href="#">Back to Blog Frontpage</a>
{% endblock %}
```

现在运行以下命令：python manage.py migrate 和 makemigrations。
然后访问网站 http://localhost:8080/blog

下一节将详细解释博客的工作原理，以及如何为每个博客条目添加评论。该脚本很有用。我编写它是因为为客户构建的每个网站都要重复输入相同的方法，我对此感到厌烦。按以下方式快速启动您的网站：*echo "python manage.py runserver 0.0.0.0:8080" > start.sh*

### 13.1.10 带评论的博客

下一节将把博客拆分为各个部分，我们将为博客插入评论模型，并添加一些缺失的元素，例如 'author'。此特定网站还使用来自 getbootstrap.com 的 Bootstrap CSS 静态 'navbar'。

图 0.1：
博客页面

## Python 新闻

**测试3**

作者：author  
2016年12月2日，凌晨 3:33  

asdfsdf  

评论

**测试2**

作者：author  
2016年12月2日，凌晨 3:33  

asdfsdf  

评论

**测试1**

作者：author  
2016年12月2日，凌晨 3:33  

asdfsdf  

评论

**asdf**

作者：William Gunchells  
2016年12月1日，凌晨 12:40  

dd  

评论

**网站引擎**

作者：William Gunchells  
2016年11月27日，凌晨 3:02  

本网站由 Django 驱动并托管于 Heroku.com。所有媒体文件均托管于 AWS S3 存储。本站点代码可在 github.com/thecount12 上找到。  

评论

返回博客首页

请按以下示例调整 'urls.py' 并添加 'blog'、'post' 和 'comment'：

```python
#urls.py
from blog.views import post
url(r"blog/", blog),
url(r"post/(?d+)/$", post),
url(r"comment/(?d+)/$", add_comment),
)
```

用于创建博客或新闻数据库的模型如下：

```python
#models.py
from django.db import models
class Post(models.Model):
    title=models.CharField(max_length=60)
    body=models.TextField()
    created = models.DateTimeField(auto_now_add=True)
    author = models.CharField(default='author',max_length=60)
    def __unicode__(self):
        return self.title
```

另外运行以下命令：python manage.py makemigrations
python manage.py migrate

```python
#views.py
from django.http import HttpResponseRedirect
def post(request, pk):
    post = Post.objects.get(pk=int(pk))
    comments=Comment.objects.filter(post=post)
    #d = dict(post=post, user=request.user)
    d = dict(post=post, comments=comments,
    form=CommentForm(), user=request.user)
    d.update(csrf(request)) # remove this if csrf not enabled
    return render_to_response("post.html", d)
```

您可以为此模型添加更多功能，例如描述标签或附加日期字段。此模型在创建时使用系统日期。您也可以创建发布日期，或将其设为可选文本输入字段。修改数据库非常简单。添加诸如 'TextField' 的新条目，然后运行。由于您正在修改模型，现在需要运行以下 'sqlmigrate' 命令：

```python
python manage.py sqlmigrate blog 0002
python manage.py makemigrations
python manage.py migrate
```

以上命令是用于为应用迁移模型的命令列表。您需要重新启动服务器。在该应用的 blog 目录中，Django 会创建一个名为 /migrations 的额外目录。您可以查看该目录中特定应用的所有 Python 迁移文件的历史记录。

在每个方法中，'list.html' 和 'post.html' 有几点需要注意。还要注意被注释掉的按 request.user 发布的代码。如果他们是您博客上的注册用户，'post.html' 将允许他们发布文章。但匿名用户可以按照 “d=dict(post=post,comments=comments)” 指定的方式发布评论。如果您想限制评论，可以轻松添加 “user=request.user”。还要注意 'paginator' 以及每页显示多少篇文章。此示例列出了 '5' 篇文章。每个方法的返回语句将对象作为字符串、列表或字典传递。请按以下方式调整您的 list.html。

```html
<!--list.html-->
{% extends "base.html" %}
{% block content %}
    <div class="main">
        <!-- Posts -->
        <ul>
            {% for post in posts.object_list %}
            <div class="title"><h4 style="background-color: #d3d3d3;">{{ post.title }}</h4></div> <ul>
            <div class="time" style="font-size:smaller;"><b>Author: </b><u>{{ post.author}}</u></div>
            <div class="time" style="font-size:smaller;">{{ post.created }}</div>
            <div class="body"><br></div>
            <div class="body" style="font-size:medium;">{{ post.body|safe}}
        </div>
        </ul>
        <div class="commentlink"><a href="/post/{{ post.pk}}">
Comments</a></div>
        {% endfor %}
        </ul>
        <!-- Next/Prev page links -->
        {% if posts.object_list and posts.paginator.num_pages > 1 %}
        <div class="pagination" style="margin-top: 20px; margin-left: 0px; ">
        <span class="step-links">
        {% if posts.has_previous %}
        <a href="?page={{ posts.previous_page_number }}">newer entries
&lt;&lt;</a>
        {% endif %}
<span class="current">
<p>&nbsp;Page {{ posts.number }} of {{ posts.paginator.num_pages }}
</span>

由于我目前正在使用来自 getbootstrap.com 的静态 'navbar'，我的 'blog.html' 是一个非常大的 HTML 文件。最重要的是“block content”的位置。

```
```html
        {% if posts.has_next %}
        <a href="?page={{ posts.next_page_number }}">&gt;&gt; older
entries</a>
        {% endif %}
        </span>
        </div>
        {% endif %}
        </div>
        <p><a href="/blog">Back to Blog Frontpage</a>
{% endblock %}
```
```

来自 'list.html' 的博客内容将加载到这个 Bootstrap 页面中。还要注意 'nav-global' 块语句，如果你是以具有 'admin' 权限的用户身份登录系统，它将加载 'admin' 界面。

用于加载新闻的主博客页面是 'base.html'。你之前应该已经创建过它。下面的示例是对修改版 Bootstrap 的调整。

```
<!-- base.html -->
<head>
<title>
{% block title %}MyBlog{% endblock %}
</title>
</head>
<body>
<div id="sidebar"> {% block sidebar %} {% endblock %} </div>
<div id="container">
<div id="menu">
{% block menu nav-global %}
<h3>MyBlog</h3>
{% if user.is_staff %}
<a href="{% url 'admin:index' %}">Admin</a>
<a href="{% url 'admin:blog_post_add' %}">Add post</a>
{% endif %}
{% endblock %}
</div>
<div id="content">
{% block content %}{% endblock %}
</div>
</body> </html>
```

无需添加评论方法即可安全测试网站。在下面的示例中添加 Comment() 模型。添加 Comment() 模型后，需要运行以下命令。

```
python manage.py sqlmigrate blog 0002
python manage.py makemigrations
python manage.py migrate
```

使用适当的项目编号 000x 可能会有所帮助，具体取决于你对模型所做的更改数量。请注意 Comment() 模型与 Post() 模型之间的关系元素。ForeignKey() 是使两个表建立关系的关键。

```
#models.py
class Comment(models.Model):
    created = models.DateTimeField(auto_now_add=True)
    author = models.CharField(max_length=60)
    body = models.TextField()
    post = models.ForeignKey(Post)
    def __unicode__(self):
        return unicode("%s: %s" % (self.post, self.body[:60]))
```

另外运行以下命令：python manage.py makemigrations
python manage.py migrate

视图也需要进行修改，以适应 Comment() 模型的更改。在 views.py 中，在 post() 方法下方添加以下内容。

```
from django.forms import ModelForm
from django.core.context_processors import csrf
class CommentForm(ModelForm):
    class Meta:
        model = Comment
        exclude = ["post"]
```

在 CommentForm() 下方将 add_comment() 模型添加到 views.py：

```
def add_comment(request, pk):
    p = request.POST
    if p.has_key("body") and p["body"]:
        author = "Anonymous"
        if p["author"]: author = p["author"]
        comment = Comment(post=Post.objects.get(pk=pk))
        cf = CommentForm(p, instance=comment)
        cf.fields["author"].required = False
        comment = cf.save(commit=False)
        comment.author = author
        comment.save()
        #return HttpResponseRedirect(reverse("blog.views.post", args=[pk]))
        #return render_to_response('list.html',pk)
```

接下来是 'post.html'。此页面将显示帖子内容，如果存在评论，也将显示这些评论，并允许你提交新评论。

```
<!-- post.html -->
{% extends "base.html" %}
{% block content %}
<div class="title"><h4>{{ post.title }}</h4></div>
<ul>
<div class="time"><b>Author: </b><u>{{ post.author }}</u></div>
<div class="time">{{ post.created }}</div>
<div class="body">{{ post.body|safe }}</div>
</ul>
{% if comments %}
<p>Comments:</p>
{% endif %}
{% for comment in comments %}
<div class="comment">
<div class="time">{{ comment.created }} | {{ comment.author }}</div>
<div class="body">{{ comment.body|linebreaks }}</div>
</div>
{% endfor %}
<br> <hr>
<div id="addc">Add a comment</div>
<!-- Comment form -->
<form action="/comment/{{post.pk}}/" method="POST">
<div id="cform">
Name: {{ form.author }}
<p>{{ form.body|linebreaks }}</p>
</div>
<div id="submit"><input type="submit" value="Submit"></div>
</form>
{% endblock %}
#urls.py
from blog.view import add_comment
url(r"comment/(\d+)/$",blog.views.add_comment),
```

你现在拥有一个完整的博客系统，具有添加评论和其他附加功能的能力，以及一个无需配置的 'admin' 工具。

### 13.1.11 注册

以下是创建注册模型、表单和视图的快速示例。你可以利用此示例创建任何想要的其他表单，甚至是投票。

运行以下命令：python manage.py startapp reg 请不要忘记切换到正确的目录并编辑 reg 目录中的以下文件。

```
#models.py
class REG(models.Model):
    username=models.CharField(max_length=100)
    email=models.CharField(max_length=100)
    password=models.CharField(max_length=100)
    hint=models.CharField(max_length=100)
    date=models.DateField()
    def __unicode__(self):
        return """Username: %s saved, please wait for approval""" %
(self.username)
```

编辑 settings.py 并将 reg 添加到 INSTALLED_APPS

```
'reg',
```

另外运行以下命令：python manage.py makemigrations
python manage.py migrate

```
#forms.py
# you might need to create this if it doesn't
#exist in the reg directory
from django import forms
from models import REG
class PostReg(forms.ModelForm):
    class Meta:
        model=REG
        fields=('username','email','password','hint',)
```

```
#admin.py
from django.contrib import admin
from models import REG
class RegAdmin(admin.ModelAdmin):
    list_display=["username","email"]
    search_fields=["username"]
admin.site.register(REG,RegAdmin)
```

```
```python
#views.py
from django.shortcuts import render
from forms import PostReg
from django.shortcuts import render_to_response
def newreg(request):
        # use next two lines to view form first before testing if statement
        # form=PostReg()
        # return render(request,'reg.html', {'form':form})
        if request.method == "POST":
            form = PostReg(request.POST)
            if form.is_valid():
                post = form.save(commit=False)
                #post.author = request.user
                post.date = "2015-05-18"
                #use python date libs
                post.save()
                #return redirect('blog.views.post_detail', pk=post.pk)
                return render_to_response("thanks.html")
            else:
                form = PostReg()
                return render(request, 'reg.html', {'form': form})
```
```

```
```python
#urls.py
from reg.views import reg
url(r'^reg/', newreg),
```
```

```
```html
#django_templates/reg.html
{% extends "base.html" %}
{% block content %}
<h1>New post</h1>
<form method="POST" class="post-form">{% csrf_token %}
{{ form.as_p }}
<button type="submit" class="save btn btn-default">Save</button>
</form>
{% endblock %}
```
```

```
```html
#django_templates/thanks.html
{% extends "base.html" %}
{% block content %}
<h1>Thanks for registering</h1>
{% endblock %}
```
```

### 13.1.12 CBV 与 FBV

关于“基于类的视图”与“基于函数的视图”有很多讨论。虽然基于函数的视图更容易编写，但趋势更倾向于“基于类的视图”。你可以在新项目开始时编写基于函数的视图，然后稍后过渡到基于类的视图。CBV 是抽象代码，占用空间较小，有些人认为它更具可重用性。下面的示例将演示一个用户注册表单，该表单还扩展了 Django 内置的核心 User。如果你想了解更多信息，请在你喜欢的论坛（如 reddit）上阅读其他开发者的经验。

```
```python
#root urls.py
import signup.views
url(r"^signup/",signup.views.Signup),
```
```

```
```python
#models.py
from django.contrib.auth.models import User
from django.db.models.signals import post_save
from django.dispatch import receiver
class Profile(models.Model):
    user = models.OneToOneField(User, on_delete=models.CASCADE)
    fullnameandaddress = models.TextField(max_length=500, blank=True)
    location = models.CharField(max_length=30, blank=True)
    birthdate = models.DateField(null=True, blank=True)

@receiver(post_save, sender=User)
def update_user_profile(sender, instance, created, **kwargs):
    if created:
        Profile.objects.create(user=instance)
    instance.profile.save()
```
```

创建模型后，请运行以下命令：

```
```bash
python manage.py makemigrations
```
```





python manage.py migrate

```#forms.py
from django import forms
from django.contrib.auth.forms import UserCreationForm
from django.contrib.auth.models import User
class SignUpForm(UserCreationForm):
    birthdate = forms.DateField(help_text='Required. Format: YYYY-MM-DD')
    class Meta:
        model = User
        fields = ('username', 'birthdate', 'password1', 'password2', )
```

```#views.py
from django.contrib.auth import login, authenticate
from django.shortcuts import render, redirect
from signup.forms import SignUpForm
def Signup(request):
    if request.method == 'POST':
        form = SignUpForm(request.POST)
        if form.is_valid():
            user = form.save()
            user.refresh_from_db() # load the profile
            user.profile.birthdate = form.cleaned_data.get('birthdate')
            user.save()
            raw_password = form.cleaned_data.get('password1')
            user = authenticate(username=user.username,
                                password=raw_password)
            login(request, user)
            return redirect('/')
        else:
            form = SignUpForm()
        return render(request, 'signup.html', {'form': form})
```

```<!-- signup.html -->
{% extends 'base.html' %}
{% block content %}
<h2>Sign up</h2>
<form method="post">
{% csrf_token %}
{{ form.as_p }}
<button type="submit">Sign up</button>
</form>
{% endblock %}
```

```#admin.py
from signup.models import Profile
from django.contrib.auth.admin import UserAdmin
from django.contrib.auth.models import User
class ProfInline(admin.StackedInline):
    model=Profile
class ProfAdmin(admin.ModelAdmin):
    inlines = (ProfInline,)
admin.site.unregister(User)
admin.site.register(User, ProfAdmin)
```

上面的示例是一种非常简化的方法，用于通过添加配置文件模型来扩展 User 库中的模型、表单和视图。admin.py 将使用 'inline' 方法，将该模型合并到 Users 管理界面中。

访问您的网站：http://localhost:8000/admin
选择用户。‘Profile’模型现在将可见，并包含该用户的附加数据。

### 13.1.13 练习

- 1. 使博客正常运行。
- 2. 对模板进行样式调整。
- 3. 在博客站点上使 flatpages 正常运行。
- 4. 通过管理界面添加博客内容。
- 5. 添加评论方法和您自己的自定义功能
- 6. 结合 Bootstrap 和 Django。您可以利用内置库来使用 Bootstrap 工具。

- python-bootstrapform - 为 Django 表单生成 Twitter-Bootstrap 表单输出 - Python 2.x
- python-bootstrapform-doc - 为 Django 表单生成 Twitter-Bootstrap 表单输出 - 文档
- python3-bootstrapform - 为 Django 表单生成 Twitter-Bootstrap 表单输出 - Python 3.x
- pip install django-bootstrap3 - 将模板转换为 Bootstrap 3 代码

# 14 Apache, Heroku, AWS 和云

## 14.1 其他 Django 功能

#### Apache

将 Django 添加到支持 Apache Web Server 的平台上非常容易。下面的示例是名为 thinktank.com 的网站的配置。如果您未安装 Apache，可以跳过此部分。将 thinktank 替换为您的 Django 站点名称。请注意，您正在创建指向完整路径的别名。

```Alias /media/ /home/knoppix/thinktank/media/
Alias /static/ /home/knoppix/thinktank/static/
```

编辑并调整文件 'httpd.conf' 或 'site-enabled' 目录，以及您站点的 name_configuration.conf 文件。

```WSGIScriptAlias / /home/knoppix/thinktank/thinktank/wsgi.py
<Directory /home/knoppix/thinktank>
<Files wsgi.py>
Allow from all
Order allow,deny
</Files>
</Directory>
```

包含在 'wsgi.py' 中：

```import os
from django.core.wsgi import get_wsgi_application
os.environ.setdefault("DJANGO_SETTINGS_MODULE", "thinktank.settings")
application = get_wsgi_application()
```

下面是一个更完整的示例：

```NameVirtualHost *:80
<VirtualHost *:80>
        ServerAdmin webmaster@localhost
        ServerName thinktank.com
        ServerAlias www.thinktank.com
        #DocumentRoot /var/www/thinktank
        <Directory />
        Options FollowSymLinks
        AllowOverride None
</Directory>
<Directory /var/www/>
Options Indexes FollowSymLinks MultiViews
AllowOverride None
Order allow,deny
allow from all
</Directory>
WSGIScriptAlias / /var/www/thinktank/thinktank/wsgi.py/
Alias /static /var/www/thinktank/static/
WSGIDaemonProcess sfoobar user=webdj group=webdj processes=2
threads=24
WSGIProcessGroup sfoobar
```

### 14.1.1 Heroku

发布到 Heroku 也非常简单。首先访问 heroku.com 注册新帐户并阅读基本文档。阅读完基本文档后，返回本节并执行以下步骤：

表 0.1: 安装所需的软件包

| 命令 |
| :--- |
| pip install dj-database-url |
| pip install dj-static |
| pip install static3 |
| pip install gunicorn |

- 1. 在本地 Linux 上创建 Django 站点。设计并测试它。
  - 1. 创建 Procfile 并添加以下内容（请注意末尾的双连字符和单连字符。Procfile 告诉 Heroku 启动哪个进程以正确提供项目。它是一个单行文件，应保存为 Procfile 且无扩展名）：web: gunicorn sitename.wsgi --log-file -
- 2. 创建 requirements.txt 并将以下项目添加到文件中。不要对文件进行编号。
  - Django==1.10 #或更高版本
  - dj-database-url==0.3.0 #您将使用 Heroku PostgreSQL
  - dj-static==0.0.6 # Heroku 静态目录，这是临时的
  - django-toolbelt==0.0.1
  - gunicorn==19.7.0
  - psycopg2==2.5.3
  - static3==0.5.1
  - wsgiref==0.1.2
- 1. 我的一些其他网站使用以下 django-storages==1.4.1、boto==2.34.0 和 awscli==1.10.47，以便我可以将内容存储在 Amazon S3 存储中。创建 requirements 有时可能有点棘手。在某些情况下，我会通过使用 "pip freeze > stable-req.txt" 创建一个额外的 requirements 文件。这将生成我当前系统上所有已安装库版本的列表。然而，我不会使用所有我想发布到 Heroku 的库，但我能够提取我想使用的库的正确版本号。Requirements 文件还会接受诸如 ">" 或 "*" 等额外符号，用于更多版本范围。
- 2. 请注意上述一些值可能会更改。例如（当我开始撰写本章时，我使用的当前版本是 Django==1.8.7。Gunicorn 也会变化，我当时运行的版本是 19.0.0）
- 3. 登录或注册免费 Heroku 站点
- 4. 下载并安装 Heroku 工具带
- 5. heroku login
- 6. 创建新 Git
- 7. 切换到 Django 站点目录，例如 'blah' 或您为 Django 站点命名的任何目录。
- 8. 在该目录中运行以下命令：git init
- 9. heroku git:remote -a heroku_sitename_you_registered
- 10. 使用以下命令部署应用程序。请注意，在部署多个版本或对网站进行更改时，您将多次运行以下 3 个命令。
- 11. git add .
- 12. git commit -am "first upload"
- 13. git push heroku master

该站点应在本地运行并经过测试，但随后您需要连接到 Heroku 并首次运行它。届时，以下两个命令将被多次运行：

```heroku run python manage.py makemigrations
heroku run python manage.py migrate
```

运行“heroku open”。随着您改进站点，步骤 7 到 12 将重复执行。

您还需要在 settings 中注释掉 DATABASES 部分，并按如下方式使用 'dj_database_url'：

```DATABASES={'default':dj_database_url.config()}
```

还需要在 'settings.py' 中导入以下内容：import dj_database_url。

配置的其余部分是确保您已正确设置静态媒体。请记住，存储是临时的。这意味着您可以将文件推送到服务器作为静态文件。稍后添加的媒体文件将被删除。我记得我曾在 Heroku 服务器上多次运行 python manage.py collectstatic 以明确防止我的媒体被清除。我建议使用 AWS S3 存储来维护您的媒体文件。

### 14.1.2 Amazon AWS S3 存储

您需要在 Amazon AWS 上创建帐户并阅读 S3 存储的基本文档。您可以免费使用一名为 'S3' 的存储系统一年。

以下是 Amazon S3 存储的示例。您将把此内容添加到 'settings.py' 的底部。

```AWS_STORAGE_BUCKET_NAME = 'bucket_name_site_name'
AWS_QUERYSTRING_AUTH=False
AWS_ACCESS_KEY_ID = 'access_key'
AWS_SECRET_ACCESS_KEY = 'secret_access_key'
AWS_S3_CUSTOM_DOMAIN = '%s.s3-website-us-west-2.amazonaws.com' % AWS_STORAGE_BUCKET_NAME
STATIC_URL = 'static/'
STATIC_ROOT='staticfiles'
MEDIA_ROOT='media'
MEDIAFILES_LOCATION='media'
MEDIA_URL='https://%s/' % AWS_S3_CUSTOM_DOMAIN
DEFAULT_FILE_STORAGE = "storages.backends.s3boto.S3BotoStorage"
```

在 aws.amazon.com 的 S3 管理控制台中，我创建了一个名为 'bucket_name_site_name' 的存储桶。该存储桶也有权限。我授予我的用户对 'Everyone' 的完全访问权限，具有列表和查看访问权限，但是有一个编辑存储桶策略。





```json
{
  "Version": "2008-10-17",
  "Statement": [
    {
      "Sid": "AllowPublicRead",
      "Effect": "Allow",
      "Principal": {
        "AWS": "*"
      },
      "Action": "S3:GetObject",
      "Resource": "arn:aws:s3:::Mvda194s3/*"
    }
  ]
}
```

上述配置在安全性方面非常薄弱。此配置推荐用于简单存储图片、音频文件和文档。如果需要更高安全性，请运行上述 Git 命令，然后运行 "collectstatic"。请注意，未对 "CORS" 做任何更改。请记住，你在 Heroku 上的存储空间有限。这就是我建议学习使用 AWS 服务的原因。

- 管理员

Django 管理后台功能非常强大，你可能在摸索时已经发现。你可以轻松创建站点、构建模型并导入数据。管理员在创建站点后几分钟内即可仅使用管理界面开始数据操作。你还可以轻松调整管理后台，例如 list_display=[] 和 search_fields=[]，并将表值作为要显示或搜索的列表传递。

- 通用视图

下面是创建数据库模型并显示新数据的一种极快方法：

```python
# add to models.py
class Officer(models.Model):
    Officer = models.CharField(max_length=60)
    Name = models.CharField(max_length=60)
    Phone = models.CharField(max_length=60)
    email = models.CharField(max_length=60)
    upjewel = models.FileField(upload_to="images/")
    def __unicode__(self):
        return self.Officer
```

还需运行以下命令：python manage.py makemigrations
python manage.py migrate

```python
# add to views.py
from django.views.generic import ListView
class listofficer(ListView):
    model = Officer
```

取决于你将此放在哪个模型下，它会在该目录中查找该文件。示例：我的文件位置在：

```text
django_templates/blog/officer_list.html
```

你可以查看日志文件，并将以下内容添加到 officer_list.html。此示例使用 'getbootstrap' 大标题主题。

```html
{% extends "blogbase.html" %}
{% block content %}
<h3>Officers Of 2018</h3>
<ul>
{% for B in object_list %}
<li style="list-style:none;">
<img src="../media/{{B.upjewel}}" height="70" width="70" style="float:left;margin: 0 10px 0 0">
{{B.Officer}}: {{B.Name}}
<br>{{B.Phone}}
<br>{{B.Email}}
<br><br><br>
</li>
{% endfor %}
</ul>
{% endblock %}
```

请注意内联 CSS。这不是推荐的最佳实践，但我想说明美化页面以及使用模型中创建的对象列表内置函数 object_list 提取模型内容并进行迭代是多么简单。将以下内容添加到 urls.py

```python
url(r"officers/", listofficer.as_view()),
# admin.py
from blog.models import Officer
class OfficerAdmin(admin.ModelAdmin):
    display_fields = ['officer']
admin.site.register(Officer, OfficerAdmin)
```

此模型使用 'FileField' 上传图片。你还需要在 'url.py' 中调整 'urlpatterns'，以包含添加媒体文件的功能。

```python
# urls.py
from django.conf import settings
from django.conf.urls.static import static
urlpatterns = [
    url(r"officers/", listofficer.as_view()),
] + static(settings.MEDIA_URL, document_root=settings.MEDIA_ROOT)
```

你的 'urlpatterns' 字段可能非常大，因此你需要做的唯一更改是追加 +static()。你还需要编辑 'settings.py' 并在文件末尾添加以下内容。

```text
MEDIA_ROOT='media'
MEDIA_URL='/media/'
```

在你的 'django' 项目根目录下创建名为 'media/images' 的目录以存储图片文件。先在本地测试，然后执行 'git push' 并远程测试。如果你不使用 AWS，文件将仅临时存储，因为 Heroku 的文件系统是临时性的。上述示例显示了带有文件上传功能的管理界面。

## 1. REST（表述性状态传输）

REST API 已经有很多工具。Django 自带 Rest Framework API 库，或者你可以使用流行的 TastyPie 库。无论哪种方式，Django 天生就设计为 RESTful。以下是在 RESTful 应用中添加、追加、编辑和删除对象的 RESTful URL 设计标签。

- http://localhost:8080/blog
- http://localhost:8080/blog/add
- http://localhost:8080/blog/1
- http://localhost:8080/blog/1/edit
- http://localhost:8080/blog/1/delete

这种简单的设计并不总是容易正确实现。即使使用像 Rest Framework API 或 TastyPie 这样的成熟框架，上述示例中缺少的唯一东西是 simplejson 以及一些序列化或 XML。下面展示了两个示例，说明如何使用 'simplejson'。

```python
from django.http import JsonResponse
def blahview(request):
    data = {}
    return JsonResponse(data)
# and or serialize
# html = render_to_string("blah.html", data)
# serial_data = simplejson.dumps({"html": html})
# return HttpResponse(serial_data, mimetype="application/json")
```

所以如果你遇到困难，可以快速实现自己的 REST 实现，或者使用一个合适的库（强烈推荐）。

# 15 UML

## 15.1 UML

统一建模语言（UML）是面向对象软件工程中使用的一种建模语言。该标准由对象管理组（OMG）制定，OMG 是一个为分布式面向对象系统以及建模程序和流程制定标准的联盟。UML 具有一套可视化模型，用于构建和记录面向对象软件开发系统的工件。共有九种建模图，代表系统开发环境的架构蓝图。

- 用例图
- 类图
- 对象图
- 序列图
- 协作图
- 状态图
- 活动图
- 组件图
- 部署图

### 15.1.1 用例图

用例图从外部观察者的角度描述应用程序。它包含代表参与者的火柴人、代表通信的消息箭头以及代表用例的椭圆。

图 0.1：用例

![](img/500fa2fbde6ba78103d41f877ba6eb8c_189_0.png)

你可以让单个参与者向单个用例或多个用例流程发起多个消息请求。这类图表的好处是演示应用程序功能的场景。

### 15.1.2 类图

类图概述了系统与另一静态类关系之间的关系。类关系包括以下内容：

- 关联 - 通过连接类图的线条指定的两个或多个类之间的关系。
- 聚合 - 由菱形连接到末端表示的关联，表示部分包含整体
- 泛化 - 由三角形表示的链接，指定超类。
- 多重度 - 由 (0..1) 表示零或一个实例，(0..*) 表示无限制，1 表示恰好一个实例，或 (1..*) 表示至少一个实例。

每个图至少应包含一个类、关联和多重度。

图 0.2：类图

![](img/500fa2fbde6ba78103d41f877ba6eb8c_190_0.png)

### 15.1.3 对象图

类图可能非常详细并占用大量空间。从可视化角度来看，它们可能会显得屏幕杂乱，尽管非常有用。对象图是一种精简图，仅列出类及其依赖关系。

图 0.3：对象图

![](img/500fa2fbde6ba78103d41f877ba6eb8c_191_0.png)

### 15.1.4 活动图

序列图、协作图和 '状态图' 已超出本章范围。活动图类似于流程图，显示活动之间如何相互依赖。活动图使用与状态图相同的符号，但状态气泡除外。状态图关注进程转换的单一流程，而不是整体流程。活动的小部件包括以下内容：

- 开始和停止 - 指定为深色圆点
- 活动 - 带圆角的正方形。比状态小部件更圆润。
- 过渡 - 带箭头的线条，连接活动和分支。
- 分支 - 由菱形表示，指示决策。
- 分叉/合并 - 由短粗粗线表示。

图 0.4：活动图





![](img/500fa2fbde6ba78103d41f877ba6eb8c_193_0.png)

组件图和部署图远超本书及本章的范围。

### 15.1.5 Dia 和 UML

Dia 是一款基于 GTK+ 的图表创建程序，适用于 Linux 或 Windows。它类似于 Visio，但非常轻量。其优势在于可以使用 XML 扩展程序的小部件和设计功能。您可以从 http://dia-installer.de/ 下载 dia。对于 Mac 用户，您可能还需要安装 XQuartz。就我们的目的而言，'DIA' 包含一个用于绘制 UML 图的特殊对象。Dia 还包含一个用于 Python 脚本的插件，并包含多个 Python 脚本，用于扩展、转换、操作 'dia' 或与 'dia' 生成或相关的代码。以下是工具栏和画布屏幕：

图 0.5：

DIA

![](img/500fa2fbde6ba78103d41f877ba6eb8c_195_0.png)

让我们来玩转 DIA。从 UML 小部件屏幕中选择类小部件。在屏幕上的任意位置单击。结果应如下所示：

图 0.6: DIA 类小部件

![](img/500fa2fbde6ba78103d41f877ba6eb8c_196_0.png)

下一步是在小部件上右键单击（Mac 用户双击）并选择属性。要删除对象，可以单击对象并输入 (CTRL-X)。屏幕顶部应有五个选项卡，分别标记为 Class、Attributes、Operations、Templates 和 Style。单击 'Class' 选项卡并将文件重命名为 Shop。接下来，选择 Attributes。通过选择 "New" 并在 "Name:" 字段中输入属性名称来创建 4 个属性，列表项如下：fruits、meats、dairy 和 juice。您的屏幕应如下所示：

图 0.7: DIA UML 属性

![](img/500fa2fbde6ba78103d41f877ba6eb8c_198_0.png)

现在选择 Operations 选项卡。创建两个操作。第一个将是 "__init__"。确保可见性为 Private，参数为 fruits、meats、dairy 和 juice。创建另一个名为 'myprint' 的操作，可见性设置为 Public。您的屏幕应如下所示：

图 0.8: DIA UML 操作

![](img/500fa2fbde6ba78103d41f877ba6eb8c_199_0.png)

现在将文件另存为 classshop.dia。下一步是按如下方式转换代码：

```
dia2code -t python classshop.dia.
```

它将在运行 Dia 的同一目录中创建一个名为 Shop.py 的文件。文件以第一个选项卡上的 Class 字段名命名。

```
class Shop:
    """Class Shop
    """
    # Attributes:
    fruits = None # ()
    meats = None # ()
    dairy = None # ()
    juice = None # ()
    # Operations
    def myprint(self):
        """function myprint
        returns
        """
    return None # should raise NotImplementedError()
    def __init__(self, fruits, meats, dairy, juice):
        """function __init__
        fruits:
        meats:
        dairy:
        juice:
        returns
        """
    return None # should raise NotImplementedError()
```

如您所见，它为您提供了类结构。现在只需要重构即可。删除除了属性以外的注释，因为它们是未来代码的示例占位符。不要忘记删除 __init__ 中的多余下划线字符，使其成为 __init__。我通常会将构造函数与 'myprint' 语句互换。以下是重构后的代码：

```python
fruits = None # ()
meats = None # ()
dairy = None # ()
juice = None # ()
def __init__(self, fruits, meats, dairy, juice):
    self.fruits=fruits
    self.meats=meats
    self.dairy=dairy
    self.juice=juice
def myprint(self):
    print "fruit= ", self.fruits
myclass=Shop("apple","steak","eggs","berry")
myclass.myprint()
```

程序 dia2code 远非完美。外面有很多其他 UML 编辑器，但这个是开源的并且支持 python。其理念是使用可视化工具快速原型化某物，然后将其导出为功能代码。还有其他更强大的 UML 工具，但它们也有弱点。成本是主要弱点。另一个是语言兼容性。使用 dia 您有很大的灵活性。您可以在会议上坐下来，在讨论应用程序时立即开始绘制流程图和建模。

代码的可视化方面对于营销目的以及没有编程经验的经理来说变得至关重要。由于网上的文档很少，您可以使用 “dia2uml” 或 “autodia” 逆向工程更多关于 “dia uml” 的详细信息和配置。'Autodia' 将按如下方式创建一个 xml 文件：

```bash
autodia -l python -i Shop.py -o newname.xml
```

然后您可以打开文件：dia newname.xml
您可能会收到诸如 "Taking string value of non-string node" 之类的错误。这些错误发生在您开始初始化类和/或变量时。这些信息足以快速原型化一个应用程序，并为营销目的提供代码的可视化表示。

### 15.1.6 练习

- 1. 优化现有代码。

# 16 游戏编程

## 16.1 游戏编程

您是否曾想过创建一款电脑游戏有多难？
现在您已经有一些编写 python 的实践经验，您可能会想知道
python 是否足以用于构建游戏。答案会是兴奋的
“哦，是的”。虽然您需要耐心地规划、设计，然后编写
游戏的实际代码，并在编码时进行测试。归根结底，这是可以
完成的。您可能希望从一份正式的 GDD（游戏设计
文档）开始，这是对游戏的详细完整描述，通常超过
30 页。它非常类似于书籍提案，但包含更多技术细节。
每个人都应该至少编写一次游戏引擎，以充分体会
商业引擎（如 Unreal、Unity、
Blender 等）所涉及的疯狂之处。在编程几乎任何东西时，理想的做法是
编写可重用的代码。绘制图像或播放声音的方法可以
在您决定创建的每个游戏项目中重复使用。在设计游戏引擎之前，您必须考虑
基本要求和基本限制。一切都应该在 UML 等工具中绘制出来，明确
引擎具体针对的内容。例如，2D 引擎将缺乏 3D 绘制
功能，而 3D 可以绘制出色的图形，但 2D 绘制
过程较慢。引擎应该简单但有效，并具有
模块化设计。模块应分解为 4 个主要部分：
图形、音频、输入和消息传递。
还应牢记，您心中最初的游戏想法将
发生演变。无论您多么聪明或图形技术多么娴熟，都应预期
超过 80% 的想法会发生变化，有时甚至
会发生剧烈变化。这个经典的 80/20 经验法则来自与
许多非常经验丰富的游戏开发者交谈。

### 16.1.1 从哪里开始？

外面有大量面向初学者编写的代码。如果您必须
从头开始，将会遇到许多问题。专家们反复使用相同的
方法；例如 import、initialize、screen、construct
images、load、main loop 等。通常，行业秘诀在于图形
加速和算法。

### 16.1.2 首先！

避免在别人的游戏引擎中进行设计是明智的。该引擎
是专门为他们的游戏开发环境以及他们的想法
或视角而构建的。在使用他们的游戏引擎时，您将受限于他们的
想法。如果您是游戏开发新手，这可能会让人感到沮丧。他们
也可能决定将带有所有花哨功能的引擎作为商业产品出售。您也可以这样做！精通
代码重用非常重要。您应该玩转游戏引擎吗？
绝对应该。事实上，探索并发现这些限制是强制性的。
玩转游戏引擎的行为会为您提供大量想法。Blender 是
一个 3D 图形建模工具的示例，可以将其修改为 3D
游戏引擎环境。使用现有游戏引擎来原型化新游戏想法
可能会很有帮助。

### 16.1.3 图形

有些最好、最令人上瘾的游戏图形平平无奇，但它们
拥有高质量的游戏性。随着您推进想法，图形随时可以改进。

### 16.1.4 游戏程序员的最低要求

- 1. **编程简介** - 我们已经涵盖了一些这些主题。但更重要的是，您需要了解如何解决问题。
- 2. **编程语言** - 学习 C 和 C++ 将是掌握游戏编程的绝佳垫脚石。您在 python 中开发的内容可以轻松转换为 C/C++。首先去除库。但是，如果您利用 SDL 和 OpenGL 等流行的图形库，更改将很少且微妙。您将花更多时间处理解析器和分析器。
- 3. **数据结构和算法** - 这是编程任何东西、任何级别的最重要主题。测试并掌握数组、链表、二叉树、一般树、哈希表和堆，将使您在任何地方都能找到工作。大多数人学习它们，然后忘记它们，



然后勉强被聘为开发人员，许多人转行。

- 4. **编译器** - 我们直面现实，如果你需要它运行得更快，你需要理解诸如词法分析、解析、代码生成和垃圾回收等概念。

- 5. **操作系统** - 你需要知道操作系统的局限性。了解线程、锁、网络通信和设备驱动程序对于多人游戏或读取 DVD-ROM 位数据以及从 3D 卡显示图形来说非常宝贵。

- 6. **人工智能** - 启发式、规划、算法、贝叶斯网络和自然语言解析为你的游戏环境添加现实概念。

- 7. **数据库** - 你必须将这些数据存储在某处。

### 16.1.5 游戏理论

你如何制作出别人想玩的东西？这可能是一项艰巨的任务。游戏公司和市场分析师研究最新趋势来收集这些信息。在主题、地图设计、关卡特性、声音、故事和游戏难度之间存在着微妙的平衡。最终，你希望你的游戏看起来不错且好玩。这意味着你必须在从概念到部署的过程中采取平衡的方法。

### 16.1.6 原型

实际上，你的梦想和想法在你真正开始编写代码之前不会实现。你将开始构建第一个原型，然后是另一个，直到你有几个原型版本。从原型中可以学到很多东西，例如总体概念和如何游玩。你还会发现更多现实情况，例如菜单、屏幕转换以及如何保存或加载游戏。以下是几个需要考虑的菜单：

- 1. 你需要讲故事的人吗？
- 2. 你需要算法专家吗？
- 3. 你需要平面设计师吗？位图、矢量图或两者皆需。
- 4. 你需要音乐家或音响技术员吗？

原型还可以快速告诉你游戏是否值得制作。

需要学习的内容：

- 1. 最佳路径，最短路径。Dijkstra's Bellman-Ford
- 2. 碰撞检测/回避行为
- 3. 抛体运动和向量
- 4. 地图生成，瓦片生成
- 5. 网格设计 像素，坐标系统。
- 6. 算法 -
    - a. Minimax - 是一种决策规则，旨在尽可能减少潜在损失的同时最大化潜在收益。这也可以被视为“最大化最小收益”。

根据 Wikipedia.org，由 John Von Neumann 建立的 Minimax 定理指出：

对于每个具有有限策略的两人零和游戏，存在一个值 V 和每个玩家的混合策略，使得（a）给定玩家 2 的策略，玩家 1 可能获得的最佳回报为 V，（b）给定玩家 1 的策略，玩家 2 可能获得的最佳回报为 -V。

### 16.1.7 零和

如果我们将游戏中的胜负相加，将损失视为负数，我们会发现对于每组选择的策略，总和为零，那么该游戏就是零和游戏。如果存在一组策略使得总和不为零，那么该游戏就不是零和游戏。一个例子是单次抛硬币。

图 0.1：
零和

| | 正面 | 反面 |
|---|---|---|
| 正面 | 1,-1 | -1,1 |
| 反面 | -1,1 | 1,-1 |

## 16.2 Pygame

Pygame 是一套用于编写游戏的跨平台模块。Pygame 是 Simple Direct Media Layer (SDL) 库的替代品。其目标是允许实时计算机游戏开发，而无需进行大量的低级 C 编程来驱动游戏开发的图形元素。这使得游戏开发者可以更多地关注游戏逻辑，而不是底层编程。访问 pygame.org 下载 pygame，或从终端运行 *'pip install pygame'*。

创建游戏的基本概念是用户输入、输出和基本世界模拟。实现此目的的工具如下：

- 1. 输入/输出处理 - 键盘、鼠标和摇杆。
- 2. 屏幕显示 - 形状、绘制、图像位块传输和字体渲染
- 3. 声音 - 音效和音乐
- 4. help('pygame')

### 16.2.1 屏幕初始化

在开始屏幕初始化之前，请注意 pygame.init() 实际上是一个元组。

```python
import pygame
x=pygame.init()
print x
```

结果：(6,0)

```python
import pygame
pygame.init()
while 1: # this loop function will keep the display up.
    screen = pygame.display.set_mode((1024,768))
```

结果：弹出一个空白屏幕

```python
#display1.py
import pygame
pygame.init()
mydisplay=pygame.display.set_mode((800,600))
print pygame.display.set_mode((800,600))
mode=help('pygame.display.set_mode')
display=help('pygame.display')
print mode
```

*打印 display*

结果：在 display_set_mode 的帮助中多次输入 'q' 以循环浏览
以及所有 pygame 显示功能。

### 16.2.2 事件处理

Pygame 中的核心事件如下：

表 0.1：
事件

| 事件 | 描述 |
| --- | --- |
| QUIT | 无 |
| ACTIVEEVENT | 获得,状态 |
| KEYDOWN | unicode,键,修饰键 |
| KEYUP | 键,修饰键 |
| MOUSEMOTION | 位置,相对位置,按钮 |
| MOUSEBUTTON | 位置,按钮 |
| MOUSEBUTTONDOWN | 位置,按钮 |
| VIDEORESIZE | 大小,宽,高 |
| VIDEOEXPOSE | 无 |
| USEREVENT | 代码 |

以下是在屏幕上移动矩形的实际示例。按 Ctrl-C 退出

```python
#pygameEvent1.py
import pygame
white=(255,255,255) # RGB values
black=(0,0,0)
pygame.init()
display=pygame.display.set_mode((800,600))
x=300; y=300
while 1:
    for event in pygame.event.get(): # event handling
        if event.type==pygame.KEYDOWN:
            if event.key == pygame.K_LEFT:
                x -= 10
            if event.key == pygame.K_RIGHT:
                x += 10
display.fill(white) # not rendered yet without update
pygame.draw.rect(display, black, [x, y, 10, 10]) # w,h
pygame.display.update() # always update after graphics
pygame.quit()
quit()
```

图 0.2：
pygame 窗口

![](img/500fa2fbde6ba78103d41f877ba6eb8c_208_0.png)

结果：你可以使用左右方向键移动矩形。如果你为 'y' 复制了相同的步骤，新矩形将向所有方向移动。现在我们实现 'xChange' 和 'yChange' 以防止 'x' 和 'y' 的值超出边界。在测试此功能之前，让我们先对连续运动做一些调整。下面的示例将超出边界。

示例：这允许你向任何方向移动矩形。(x,y) 的位置对应于从显示器左上角开始的笛卡尔坐标系统。

```python
#pygameEvent2.py
import pygame
white=(255,255,255) # RGB values
black=(0,0,0)
pygame.init()
display=pygame.display.set_mode((800,600))
x=300; y=300
xChange=0; yChange=0
clock = pygame.time.Clock()
while 1:
    for event in pygame.event.get(): # event handling
        if event.type==pygame.KEYDOWN:
            if event.key == pygame.K_LEFT:
                xChange = -10
                yChange = 0 # comment out for diagonal
            elif event.key == pygame.K_RIGHT:
                xChange = 10
                yChange = 0
            elif event.key == pygame.K_UP:
                yChange = - 10
                xChange = 0
            elif event.key == pygame.K_DOWN:
                yChange = 10
                xChange = 0
    x += xChange
    y += yChange
    display.fill(white) # not rendered without update
    pygame.draw.rect(display,black,[x,y,10,10]) #w,h
    pygame.display.update()
    clock.tick(10)
pygame.quit()
quit()
```

当事件自动发生且默认为系统时钟时，时钟变得很重要。第一人称射击游戏通常每秒 15 帧 (FPS) 的时钟滴答，而视频剪辑大约为 24-30 (FPS)。确保更新在主循环中且靠近末尾。在此示例中，我将时钟滴答放在 display.update() 之后。在更改事件速率时，这也很重要。有时，更改 (x,y) 值比调整 tick() 更好。

### 16.2.3 边界

延续上一个示例，一条 'if' 语句被注释掉了，它会中断边界循环。如果你取消注释此语句，并注释掉下一个 'if/elif' 语句，游戏循环将中断。

```python
#pygameEvent3.py
import pygame
white=(255,255,255) # RGB values
black=(0,0,0)
pygame.init()
display=pygame.display.set_mode((800,600))
x=300; y=300
xChange=0,yChange=0
clock = pygame.time.Clock()
```





```python
while 1:
    for event in pygame.event.get(): # event handling
        if event.type == pygame.KEYDOWN:
            if event.key == pygame.K_LEFT:
                xChange = -10
                yChange = 0
            elif event.key == pygame.K_RIGHT:
                xChange = 10
                yChange = 0
            elif event.key == pygame.K_UP:
                yChange = -10
                xChange = 0
            elif event.key == pygame.K_DOWN:
                yChange = 10
                xChange = 0
            # if x > 800 or x <= 0 or y >= 600 or y < 0: # border
            # break
            if x == 700:
                xChange = -10
                yChange = 0
            elif x == -10:
                xChange = 0
                yChange = 0
            x += xChange
            y += yChange
            display.fill(white) # not rendered without update
            pygame.draw.rect(display, black, [x, y, 10, 10]) # coords, w,h
            pygame.display.update()
            clock.tick(10)
pygame.quit()
quit()
```

结果：当矩形向右滚动到达位置 '700' 时，它会向相反方向反弹。但是，当矩形到达位置 '10' 时，它会停止一切。这是一个很好的逻辑问题示例。将 'elif' 语句中 'xChange=0' 的值调整为 '10'，现在矩形在按住按键时会持续移动并在屏幕上来回弹跳。

```python
while 1:
    k = pygame.key.get_pressed()
    if k[pygame.K_UP]:
        y -= 10
    if k[pygame.K_DOWN]:
        y += 10
```

### 16.2.4 游戏循环和文本

这个脚本将介绍大多数 pygame 教程所忽略的各种循环。正确使用时，嵌套循环非常强大。启动画面很不错，相同的代码也可以被视为进入另一个关卡或场景的过渡点。

```python
#gameloop1.py
import pygame
white = (255, 255, 255) # RGB values
black = (0, 0, 0)
green = (0, 255, 0)
red = (255, 0, 0)
yellow = (255, 255, 0)
blue = (0, 0, 255)
pygame.init()
display = pygame.display.set_mode((800, 600))
clock = pygame.time.Clock()
font = pygame.font.SysFont(None, 25)
def splash():
    intro = True
    while intro:
        for event in pygame.event.get():
            if event.type == pygame.QUIT:
                pygame.quit()
                quit()
            if event.type == pygame.KEYDOWN:
                if event.key == pygame.K_c:
                    intro = False
                if event.key == pygame.K_q:
                    pygame.quit()
                    quit()
        display.fill(white)
        message("Welcome!!!", black, 300, 300)
        message("Press 'c' to continue or 'q' to Quit", black, 300, 400)
        pygame.display.update()
        clock.tick(15)
def message(msg, color, posx, posy):
    mytext = font.render(msg, True, color)
    display.blit(mytext, [posx, posy])
def game():
    exit = False
    over = False
    x = 300; y = 300
    xChange = 0; yChange = 0
    while not exit: # exit loop
        while over == True: # over loop
            display.fill(blue)
            message("Game over 'c' to continue 'q' to quit", yellow, 300, 300)
            pygame.display.update()
            for event in pygame.event.get():
                if event.type == pygame.QUIT:
                    over = False
                    exit = True
                if event.type == pygame.KEYDOWN:
                    if event.key == pygame.K_q:
                        exit = True
                        over = False
                    if event.key == pygame.K_c:
                        game()
        for event in pygame.event.get(): # event handling
            if event.type == pygame.QUIT:
                exit = True
            k = pygame.key.get_pressed()
            if k[pygame.K_LEFT]:
                xChange = -10
            elif k[pygame.K_RIGHT]:
                xChange += 10
            elif k[pygame.K_UP]:
                yChange -= 10
            elif k[pygame.K_DOWN]:
                yChange += 10
            else:
                xChange = 0
                yChange = 0
        if x == 700: # borders
            xChange = -10
            yChange = 0
        if x == 10:
            xChange = 10
            yChange = 0
        if y == 500:
            yChange = -10
            xChange = 0
        if y == 10:
            over = True
        x += xChange # continue from previous location
        y += yChange
        display.fill(black) # not rendered without update
        message("Move square in any direction...", yellow, 300, 50)
        message("Too far up exits loop...", yellow, 300, 70)
        pygame.draw.rect(display, white, [x, y, 20, 20]) # coords, w,h
        pygame.display.update()
        clock.tick(10)
    pygame.quit()
    quit()
splash()
game()
```

## 图 0.3：Pygame 过渡屏幕

欢迎!!!

按 'c' 继续或按 'q' 退出

向任何方向移动方块...
向上移动太远将退出循环...

![](img/500fa2fbde6ba78103d41f877ba6eb8c_215_0.png)

![](img/500fa2fbde6ba78103d41f877ba6eb8c_216_0.png)

这里引入了几个新内容，例如 font()、message() 和 blit()。还要注意，'x' 和 'y' 需要移到游戏主循环中。

### 16.2.5 图像

在本节中，我们将介绍 image.load() 和 random()。不要忘记 display.update()。

```python
#image1.py
import pygame
import random
white = (255, 255, 255) # RGB values
black = (0, 0, 0)
green = (0, 255, 0)
red = (255, 0, 0)
yellow = (255, 255, 0)
blue = (0, 0, 255)
pygame.init()
display = pygame.display.set_mode((800, 600))
clock = pygame.time.Clock()
font = pygame.font.SysFont(None, 25)
bg = pygame.image.load("gimpbackground.png")
star = pygame.image.load("astor1.png")
def message(msg, color, posx, posy):
    mytext = font.render(msg, True, color)
    display.blit(mytext, [posx, posy])
def game():
    exit = False
    x = 300; y = 300
    xChange = 0; yChange = 0
    boxX = round(random.randrange(0, 800 - 10) / 10.0) * 10.0
    boxY = round(random.randrange(0, 600 - 10) / 10.0) * 10.0
    while not exit: # exit loop
        for event in pygame.event.get(): # event handling
            if event.type == pygame.QUIT:
                exit = True
        k = pygame.key.get_pressed()
        if k[pygame.K_LEFT]:
            xChange -= 10
        elif k[pygame.K_RIGHT]:
            xChange += 10
        elif k[pygame.K_UP]:
            yChange -= 10
        elif k[pygame.K_DOWN]:
            yChange += 10
        else:
            xChange = 0
            yChange = 0
        if x == 700: # borders
            xChange = -10
            yChange = 0
        if x == 10:
            xChange = 10
            yChange = 0
        if y == 500:
            yChange = -10
            xChange = 0
        if y == 10:
            exit = True
        x += xChange # continue from previous location
        y += yChange
        display.fill(black) # not rendered without update
        display.blit(bg, (0, 0))
        message("Move square in any direction...", yellow, 300, 50)
        message("Too far up exits loop...", yellow, 300, 70)
        pygame.draw.rect(display, yellow, [boxX, boxY, 20, 20])
        display.blit(star, [x, y])
        pygame.display.update()
        clock.tick(10)
    pygame.quit()
    quit()
game()
```

### 16.2.6 碰撞检测

当两个 blit 发生碰撞时会发生什么？

```python
#collision.py
import pygame
import random
white = (255, 255, 255) # RGB values
black = (0, 0, 0)
green = (0, 255, 0)
red = (255, 0, 0)
yellow = (255, 255, 0)
blue = (0, 0, 255)
pygame.init()
display = pygame.display.set_mode((800, 600))
clock = pygame.time.Clock()
font = pygame.font.SysFont(None, 25)
bg = pygame.image.load("gimpbackground.png")
star = pygame.image.load('assortstar1.png')
def message(msg, color, posx, posy):
    mytext = font.render(msg, True, color)
    display.blit(mytext, [posx, posy])
def game():
    exit = False
    x = 300; y = 300
    xChange = 0; yChange = 0
    boxX = round(random.randrange(0, 800 - 10) / 10.0) * 10.0
    boxY = round(random.randrange(0, 600 - 10) / 10.0) * 10.0
    while not exit: # exit loop
        for event in pygame.event.get(): # event handling
            if event.type == pygame.QUIT:
                exit = True
        k = pygame.key.get_pressed()
        if k[pygame.K_LEFT]:
            xChange -= 10
        elif k[pygame.K_RIGHT]:
            xChange += 10
        elif k[pygame.K_UP]:
            yChange -= 10
        elif k[pygame.K_DOWN]:
            yChange += 10
        else:
            xChange = 0
            yChange = 0
        if x == 700: # borders
            xChange = -10
            yChange = 0
        if x == 10:
            xChange = 10
            yChange = 0
        if y == 500:
            yChange = -10
            xChange = 0
        if y == 10:
            exit = True
        x += xChange # continue from previous location
        y += yChange
        display.blit(bg, (0, 0))
        message("Move square in any direction...", yellow, 300, 50)
        pygame.draw.rect(display, yellow, [boxX, boxY, 40, 40])
        display.blit(star, [x, y])
        pygame.display.update()
        if x == boxX and y == boxY: # collision
            print("Boom!!!")
            boxX = round(random.randrange(0, 800 - 10) / 10.0) * 10.0
            boxY = round(random.randrange(0, 600 - 10) / 10.0) * 10.0
        clock.tick(10)
    pygame.quit()
    quit()
game()
```





### 16.2.7 游戏的总结部分

- 1. 初始化
  - 1. screen=pygame.display.set_mode()
  - 2. images=pygame.image.load()
  - 3. clock=pygame.time.Clock()
  - 4. key, mouse 等等...
  - 5. 其他...
- 2. 主循环
  - 1. 用户输入
    - 1. 由 clock.tick() 管理
    - 2. 按键事件
    - 3. screen.fill()
  - 2. 模拟
    - 1. 速度，前进，反转，方向
  - 3. 渲染
    - 1. rotate()
    - 2. get_rect()
    - 3. 位置
    - 4. blit()
    - 5. display.flip()

### 16.2.8 游戏引擎架构

在最简单的形式中，架构是本章开头的总结，包含以下新组件。

- Action(运行，驾驶，跳跃，等等...)
- Input()
- game logic(is, else, 等等...)
- camera(update)
- world(update)
- GUI(update)
- Collision(AI)(update)
- Audio()
- Render(绘制)

所有这些都需要在一个网状图中映射出来，其中几乎每个组件都与其他每个组件交互。如果你希望保持一些理智，也应该记录每个组件。当你开始编写每个组件时，它将成为一个用于所有任务的框架类。

现在我们准备从一个组件向另一个组件发送消息。创建一个每个组件都可以引用的总线模块。我会先编写以下类并封装上面的组件。

- class Sprite():
  - update(), checkboundry()
- class ComplexSprite():
  - Wrap() #环绕屏幕
  - Bounce() #弹离屏幕
  - Stop() # 在屏幕边缘停止
  - speed()
  - update()
  - angle()
  - 等等...
- class Scene():
  - init()
  - start/stop()
  - mainloop()
  - update()
  - events()
- class Label():
  - init()
  - update()
- class Multilabel():
  - multi(),long(), update()
- class Button():
  - 等等...
- class scroller():
  - 等等...

### 16.3 创建游戏总结

你希望为游戏引擎原型化尽可能多的功能，以便能更多地关注游戏逻辑而较少关注设计。例如，一个游戏将包含多个“Scene class”指令、游戏玩法、进度、新元素、关卡以及重启或结束。你原型化到引擎中的 80% 的功能可以重复用于同类型的其他游戏，例如“横向卷轴游戏”、“平台游戏”、“顶向下”和“混合游戏”。虽然从 2D 到 3D 游戏有一定的跨度，但概念仍然相同。

# 17 股票市场

## 17.1 股票市场

我已经使用 Python 进行股票市场分析有一段时间了，并与几家首选经纪公司设置了多个账户。尽管如此，无论它们提供什么服务，从一家经纪公司到另一家，总是似乎缺少某些东西。

通常需要从 Scottrade™、Etrade™、Marketfy™、Gurufocus™、Google™、Yahoo™ 或其他服务抓取数据。从这些网站抓取信息完全免费，但如果你计划从这些服务获得的功能中获利，则需要为商业用途注册这些服务。这些公司中的大多数从 Morningstar.com™ 和/或 Bloomberglabs.com™ 获取信息。

#### 17.1.0.1 Yahoo

- 1. query.yahooapis.com 下面的示例使用来自 yahoo.com 的查询 API，Yahoo 返回数据的字典结果。你可以传入一个值列表。

```python
# yahooapis
import json
import urllib
from pprint import pprint
base_url = 'https://query.yahooapis.com/v1/public/yql?'
query = {
    'q': 'select * from yahoo.finance.quote where symbol in
("YHOO","AAPL"),'
    'format': 'json',
    'env': 'store://datatables.org/alltableswithkeys'
}
url = base_url + urllib.urlencode(query)
response = urllib.urlopen(url)
data = response.read().decode('utf-8')
quote = json.loads(data)
print(quote)
print type(quote)
```

## 结果

```text
{u'query': {u'count': 2, u'created': u'2017-01-02T21:56:55Z', u'lang': u'en-US',
 u'results':
 {u'quote': [{u'AverageDailyVolume': u'9973590', u'Change': u'+0.00', u'DaysHigh':
u'39.00',
 u'DaysLow': u'38.43', u'DaysRange': u'38.43 - 39.00', u'LastTradePriceOnly':
u'38.67', u'MarketCapitalization':
u'36.90B', u'Name': u'Yahoo! Inc.', u'StockExchange': u'NMS', u'Symbol': u'YHOO',
u'Volume': u'6432792',
 u'YearHigh': u'44.92', u'YearLow': u'26.15', u'symbol': u'YHOO'},
 {u'AverageDailyVolume': u'28082600', u'Change': u'+0.00', u'DaysHigh':
u'117.20', u'DaysLow': u'115.43', u'DaysRange': u'115.43 - 117.20',
u'LastTradePriceOnly':
u'115.82', u'MarketCapitalization': u'617.59B', u'Name': u'Apple Inc.',
u'StockExchange':
u'NMS', u'Symbol': u'AAPL', u'Volume': u'30586265', u'YearHigh': u'118.69',
u'YearLow':
u'89.47', u'symbol': u'AAPL'}]}} <type 'dict'>
```

- 1. 历史数据

获取历史数据也可以轻松完成。但是不能超过 18 个月。你可以轻松创建一个脚本，通过链接每年前一年的数据来处理 10 年的数据。

```python
#historical.py
import json
import urllib
from pprint import pprint
base_url = 'https://query.yahooapis.com/v1/public/yql?'
query = {
        'q': 'select * from yahoo.finance.historicaldata
              where symbol in ("AAPL") and startDate = "2004-05-10"'
        and endDate="2005-05-10",
        'format': 'json',
        'env': 'store://datatables.org/alltableswithkeys'
}
url = base_url + urllib.urlencode(query)
response = urllib.urlopen(url)
data = response.read().decode('utf-8')
quote = json.loads(data)
pprint(quote)
print type(quote)
```

- 1. 抓取 你也可以为某些数据抓取 finance.yahoo.com，不过建议你查看正在抓取的数据。下面是一些精心放置的打印语句。虽然使用 API 获取指标总是更好，但有时你不得不求助于从网页抓取原始信息。在开始创建下一个脚本之前，你需要下载 'BeautifulSoup'：pip install BeautifulSoup

```python
#scrape.py
import urllib
from BeautifulSoup import *
symbol="AAPL"
url = "http://finance.yahoo.com/q?s=" + symbol + "&ql=1"
htmlfile = urllib.urlopen(url)
htmltext = htmlfile.read()
#print htmltext
soup = BeautifulSoup(htmltext)
#print soup
table=soup.findAll('td')
for row in table:
    print row.text
```

## 结果

- 搜索
- 前收盘价
- 115.82
- 开盘价
- 116.65
- 买价
- 115.48 x 500

| 项目 | 数值 |
|---|---|
| 卖价 | 115.60 x 700 |
| 日范围 | 115.43 - 117.20 |
| 52 周范围 | 89.47 - 118.69 |
| 成交量 | 30,586,265 |
| 平均成交量 | 32,011,239 |
| 市值 | 617.59B |
| Beta | 1.42 |
| 市盈率 (TTM) | 13.94 |
| 每股收益 (TTM) | N/A |
| 财报日期 | N/A |
| 股息与收益率 | 2.28 (1.97%) |
| 除息日 | N/A |
| 1 年目标估计 | N/A |

如上例所示，每个表格项都单独打印在一行。在下面的示例中，我正在搜索一只股票的 EPS，以便根据当前股价和每股收益 (EPS) 计算市盈率。请注意，EPS 带有 TTM (过去十二个月) 符号，意味着 EPS 是最近十二个月的计算结果。网站会不断变化，因此抓取代码需要不断调整，以提取准确结果。

使用查询 API 和财务抓取，创建你想要的值的自定义字典。

```python
#eps.py
import json
import urllib
from pprint import pprint
from BeautifulSoup import *
base_url = 'https://query.yahooapis.com/v1/public/yql?'
def querytool(sql):
    query = {
        'q': sql,
        'format': 'json',
        'env': 'store://datatables.org/alltableswithkeys'
    }
    return query

def getdata(base_url,qtool):
    url = base_url + urllib.urlencode(qtool)
    response = urllib.urlopen(url)
    data = response.read().decode('utf-8')
    quote = json.loads(data)
    return quote

def getEPS(symbol):
    ar=[]
    num=0;token=0
    url = "http://finance.yahoo.com/q?s=" + symbol + "&ql=1"
    htmlfile = urllib.urlopen(url)
    htmltext = htmlfile.read()
    soup = BeautifulSoup(htmltext)
    table=soup.findAll('td')
    for row in table:
        ar.append(row.text)
        num+=1
        if 'P/E' in row.text:
            token=num
    return ar[token]

if __name__=="__main__":
    symbol="AAPL"
    sql='select * from yahoo.finance.quote where symbol in ("%s")' %
    symbol
    Q=querytool(sql)
    stock=getdata(base_url,Q) # returns json or nested dict
    data=stock['query']['results']['quote'] # relevant stock data dictionary
    data['P/E']=getEPS(symbol)
    print data
```


## 结果

{u'年最低': u'89.47', '市盈率': u'', '市值': u'617.59B', u'日高': u'117.20', u'股票代码': u'AAPL', u'日低': u'115.43', u'成交量': u'30586265', u'交易所': u'NMS', u'日范围': u'115.43 - 117.20', u'平均日成交量': u'32082600', u'最后交易价': u'115.82', u'年最高': u'118.69', u'代码': u'AAPL', u'变动': u'+0.00', u'名称': u'Apple Inc.'}

- 1. CSV chartapi.finance.yahoo.com 生成一个您可以下载和解析的 CSV 文件。您还可以提取 'intradata' 指标，并将结果输出保存为名为 AAPL.txt 的文本文件，该文件可在 chart.py 中稍后使用。

```python
# script to grab stock data
#csvdata.py
import urllib
import time
import datetime
stockpull='AAPL' # this can be a list to loop through
def MyStock(stock):
    print "Get stock data", stock
    print str(datetime.datetime.fromtimestamp(time.time()).strftime("%y-%m-%d %H:%M:%S"))
    url="http://chartapi.finance.yahoo.com/instrument/1.0/"+
    stock+"/chartdata;type=quote;range=1y/csv"
    #url="http://chartapi.finance.yahoo.com/instrument/1.0/"+
    stock+"/chartdata;type=quote;range=1d/csv"
    #url="http://chartapi.finance.yahoo.com/instrument/1.0/"+
    stock+"/chartdata;type=quote;range=1d/csv"
    response=urllib.urlopen(url)
    html=response.read()
    print html
MyStock(stockpull)
```

结果生成时间戳、高、低、开盘和成交量：

```csv
20160929,112.1800,113.8000,111.8000,113.1600,35887000
20160930,113.0500,113.3700,111.8000,112.4600,36379100
20161003,112.5200,113.0500,112.2800,112.7100,21701800
20161004,113.0000,114.3100,112.6300,113.0600,29736800
20161005,113.0500,113.6600,112.6900,113.4000,21453100
20161006,113.8900,114.3400,113.1300,113.7000,28779300
20161007,114.0600,114.5600,113.5100,114.3100,24358400
20161010,116.0500,116.7500,114.7200,115.0200,36236000
```

您选择的 'URL' 类型将决定接收到的数据类型。'1y' 等于一年平均值。'10d' 等于 '5' 分钟平均值。

```csv
1483112641,116.1700,116.2700,116.1600,116.2000,177700
1483112940,116.0800,116.1700,116.0500,116.1602,276500
1483113240,116.0600,116.1400,116.0400,116.0850,226500
1483113540,116.2094,116.2300,116.0600,116.0700,222600
1483113841,116.2400,116.2500,116.1700,116.2000,180900
1483114140,116.2299,116.2500,116.1835,116.2403,119900
1483114440,116.1800,116.2600,116.1700,116.2250,166200
1483114740,116.2850,116.3000,116.1899,116.1899,152600
```

您可以按以下方式提取时间和日期：

```python
>>> import calendar
>>> time.gmtime(1483131600)
time.struct_time(tm_year=2016, tm_mon=12, tm_mday=30, tm_hour=21, tm_min=0,
tm_sec=0, tm_wday=4, tm_yday=365, tm_isdst=0)
>>>
```

- 1. 图形 如果您将结果保存到文件，可以使用 Matplotlib 绘制结果。您需要将 intradata 纪元时间转换为标准日期格式。

获取股票数据：

```python
#chart.py
import time
import datetime
import numpy as np
import matplotlib.pyplot as plt
import matplotlib.ticker as mticker
import matplotlib.dates as mdates
mystock='AAPL'
def GData(stock):
    stockFile=stock+".txt"
    date,closep,highp,lowp,openp,volume= np.loadtxt
    (stockFile,delimiter=',',unpack=True,
    converters={0: mdates.strpdate2num('%Y%m%d')})
    fig=plt.figure()
    ax1=plt.subplot(1,1,1) # how much by how much by
    ax1.plot(date,openp)
    ax1.plot(date,highp)
    ax1.plot(date,lowp)
    ax1.plot(date,closep)
    ax1.xaxis.set_major_locator(mticker.MaxNLocator(10)) #max10days
    ax1.xaxis.set_major_formatter(mdates.DateFormatter('%Y-%m-%d'))
    for label in ax1.xaxis.get_ticklabels():
        label.set_rotation(45)
    plt.show()
GData(mystock)
```

## 图 0.1：

Matplotlib 图表

![](img/500fa2fbde6ba78103d41f877ba6eb8c_229_0.png)

Matplotlib 是一个功能极其强大的工具，能够绘制 K 线图和各种其他图表。但是，如果您打算将其用于网页，JavaScript 可能更适合实时图表。Morningstar.com 和 Bloomberg 都提供用于指标和分析的 API。

# 18 结束语

## 18.1 结束语

正如标题所示，这是快速编程。您的最终目标是使用 Python 创建免费、付费或仅供娱乐的程序或应用程序。编程允许您自动化重复性任务，从而腾出精力专注于其他事情。

大多数作者希望您阅读书中的每一个字。虽然这对某些人有效，但我知道您可能不会这样做。很有可能您跳过了大部分内容才来到这里。希望您已经写下了至少几行代码。我的目标是这本书足够灵活，能够吸引初学者和有经验的程序员。书中充满了美味可口的可复用代码片段，这些片段也可在我的 GitHub 上找到。软件工程是一个由简单程序组成的复杂系统，当这些程序组合在一起时，就能实现惊人而有趣的事情。

如果您确实使用了本书中的任何代码，请花一分钟给我发消息，告诉我您的想法！网络空间见。

# 附录 A

### Python Card 使用 OSI BSD 许可证：

开源倡议组织 OSI - BSD 许可证：许可

BSD 许可证

以下是 BSD 许可证模板。要生成您自己的许可证，请将 OWNER、ORGANIZATION 和 YEAR 的值从这里给出的原始值更改为您自己的值。

注意：您可以选择省略第 3 条，仍符合 OSD 规范。2008 年 1 月 9 日，OSI 董事会批准了 FreeBSD 等使用的“简化 BSD 许可证”变体，该变体省略了最后的“不背书”条款，因此大致相当于 MIT 许可证。
历史说明：BSD Unix 上使用的原始许可证有四个条款。广告条款（四个条款中的第三个）要求您在使用该代码的任何产品的广告中承认使用了 U.C. Berkeley 代码。该条款于 1999 年 7 月 22 日被加州大学技术许可办公室主任正式撤销。他表示，第 3 条“在此被完全删除”。四条款许可证未获 OSI 批准。下面的许可证不包含广告条款。

这段前言不是许可证的一部分。

- <OWNER> = 加州大学董事会
- <ORGANIZATION> = 加州大学伯克利分校
- <YEAR> = 1998

在原始 BSD 许可证中，免责声明中短语 "COPYRIGHT HOLDERS AND CONTRIBUTORS" 的两处出现均读作 "REGENTS AND CONTRIBUTORS"。

以下是许可证模板：

```
Copyright (c) <YEAR>, <OWNER>
All rights reserved.
```

在源代码和二进制形式的重新分发和使用中，无论是否进行修改，只要满足以下条件，即获准：源代码的重新分发必须保留上述版权声明、此条件列表和以下免责声明。二进制形式的重新分发必须在随分发提供的文档和/或其他材料中复制上述版权声明、此条件列表和以下免责声明。未经特定的事先书面许可，不得使用 <ORGANIZATION> 的名称或其贡献者的名称来认可或推广从本软件衍生的产品。本软件由版权持有人和贡献者“按原样”提供，任何明示或暗示的担保，包括但不限于对适销性和特定用途适用性的暗示担保，均被否认。在任何情况下，版权持有人或贡献者均不对任何直接、间接、偶然、特殊、惩戒性或后果性损害赔偿（包括但不限于替代商品或服务的采购；使用、数据或利润的损失；或业务中断）负责，无论原因如何，无论基于何种责任理论，无论是合同、严格责任还是侵权（包括疏忽或其他）产生的，即使已被告知发生此类损害的可能性。

# 附录 B

### Pygame 使用 LGPL 许可证：

GNU 宽通用公共许可证 第 2.1 版，1999 年 2 月

版权所有 (C) 1991, 1999 自由软件基金会，地址：美国马萨诸塞州波士顿 59 Temple Place, Suite 330, 02111-1307。允许复制和分发本许可证文档的逐字副本，但不得修改。

[这是首次发布的宽通用公共许可证版本。它也被视为 GNU 图书馆公共许可证第 2 版的继任者，因此版本号为 2.1。]

### 前言

大多数软件的许可证旨在剥夺您共享和修改软件的自由。相比之下，GNU 通用公共许可证旨在保证您共享和修改自由软件的自由，以确保软件对所有用户都是免费的。

本许可证，即宽通用公共许可证，适用于自由软件基金会和其他决定使用它的作者的一些特别指定的软件包——通常是库。您也可以使用它，但我们建议您先仔细考虑，在任何特定情况下，本许可证还是普通通用公共许可证是更好的策略。




基于以下说明。

当我们谈论自由软件时，我们指的是使用自由，而非价格。我们的通用公共许可证旨在确保您拥有分发自由软件副本的自由（如果您愿意，可以为此服务收费）；您可以获得源代码或在需要时获取它；您可以修改软件并在新的自由程序中使用其部分；并且您被告知可以做这些事情。

为保护您的权利，我们需要制定限制，禁止分发者剥夺您这些权利或要求您放弃这些权利。如果您分发库的副本或修改库，这些限制会对您产生某些责任。

例如，如果您分发库的副本，无论是免费还是收费，您都必须将我们授予您的所有权利授予接收者。您必须确保他们也能获得或获取源代码。如果您将其他代码与库链接，您必须向接收者提供完整的目标文件，以便他们在对库进行更改并重新编译后，可以将其与库重新链接。并且您必须向他们展示这些条款，以便他们知道自己的权利。

我们通过两步法保护您的权利：（1）我们对库进行版权登记；（2）我们向您提供此许可证，该许可证赋予您合法许可来复制、分发和/或修改库。

为保护每个分发者，我们想非常明确地说明，免费库没有担保。此外，如果库由他人修改并传递，接收者应知道他们拥有的不是原始版本，以免原始作者的声誉受到他人可能引入的问题的影响。

最后，软件专利对任何自由程序的存在构成持续威胁。我们希望确保公司不能通过从专利持有者处获得限制性许可证来有效限制自由程序的用户。因此，我们坚持要求，为库的任何版本获得的任何专利许可证必须与本许可证规定的完全使用自由一致。

大多数 GNU 软件（包括一些库）受普通 GNU 通用公共许可证的约束。本许可证，即 GNU 宽通用公共许可证，适用于某些指定的库，与普通通用公共许可证有很大不同。我们对某些库使用此许可证，以允许将这些库链接到非自由程序中。当程序与库链接时，无论是静态链接还是使用共享库，两者的组合在法律上被视为组合作品，是原始库的衍生作品。因此，普通通用公共许可证仅在整个组合符合其自由标准时才允许此类链接。宽通用公共许可证允许将其他代码与库链接时采用更宽松的标准。

我们称本许可证为“宽”通用公共许可证，因为它比普通通用公共许可证对用户自由的保护更少。它也使其他自由软件开发者相对于竞争性非自由程序的优势更少。这些劣势是我们对许多库使用普通通用公共许可证的原因。然而，宽许可证在某些特殊情况下提供了优势。

例如，在极少数情况下，可能有特殊需求来鼓励某个库的最广泛使用，使其成为事实标准。为了实现这一点，必须允许非自由程序使用该库。更常见的情况是，自由库的作用与广泛使用的非自由库相同。在这种情况下，将自由库仅限于自由软件几乎没有好处，因此我们使用宽通用公共许可证。在其他情况下，允许在非自由程序中使用特定库，使更多的人能够使用大量自由软件。例如，允许在非自由程序中使用 GNU C 库，使更多的人能够使用整个 GNU 操作系统及其变体 GNU/Linux 操作系统。

尽管宽通用公共许可证对用户自由的保护较少，但它确实确保链接到库的程序的用户拥有使用库的修改版本运行该程序的自由和能力。

复制、分发和修改的精确条款和条件如下。请密切注意“基于库的作品”与“使用库的作品”之间的区别。前者包含源自库的代码，而后者必须与库结合才能运行。

## GNU 宽通用公共许可证复制、分发和修改的条款和条件

### 0.

本许可协议适用于任何软件库或其他程序，其中包含版权持有者或其他授权方放置的声明，表明其可根据本宽通用公共许可证（也称为“本许可”）的条款分发。每个被许可人均称为“您”。“库”是指为便于与应用程序（使用其中一些函数和数据）链接以形成可执行文件而准备的软件函数和/或数据的集合。下文中的“库”指根据这些条款分发的任何此类软件库或作品。“基于库的作品”是指库或版权法下的任何衍生作品：也就是说，包含库或其部分的作品，无论是逐字复制、修改和/或直译成另一种语言。（以下，翻译不受限制地包含在“修改”一词中。）作品的“源代码”是指对作品进行修改的首选形式。对于库，完整源代码是指其包含的所有模块的所有源代码，加上任何相关的接口定义文件，加上用于控制库编译和安装的脚本。除复制、分发和修改以外的活动不受本许可证约束；它们不在其范围内。使用库运行程序的行为不受限制，此类程序的输出仅在其内容构成基于库的作品时才受约束（与使用库作为编写工具无关）。是否成立取决于库的功能以及使用库的程序的功能。

### 1.

您可以按原样复制和分发库的完整源代码的逐字副本，使用任何介质，前提是您在每个副本上醒目且适当地发布适当的版权通知和无担保声明；保持完整所有引用本许可和无任何担保的通知；并随库分发本许可证的副本。**您可以为转移副本的物理行为收取费用，并且可以酌情以收费为交换提供担保保护。**

### 2.

您可以修改您的库副本或其任何部分，从而形成基于库的作品，并根据上述第 1 节的条款复制和分发此类修改或作品，前提是您还满足所有这些条件：

- a) 修改后的作品本身必须是一个软件库。
- b) 您必须使修改的文件带有醒目通知，说明您更改了文件以及任何更改的日期。
- c) 您必须使整个作品根据本许可证的条款免费授予所有第三方许可。
- d) 如果修改后的库中的设施引用了由使用该设施的应用程序提供的函数或数据表（作为设施调用时传递的参数除外），那么您必须真诚努力确保，如果应用程序未提供此类函数或表，该设施仍能运行，并执行其目的中仍然有意义的任何部分。（例如，库中用于计算平方根的函数具有与应用程序完全独立的明确定义的目的。因此，第 2d 款要求此函数使用的任何应用程序提供的函数或表必须是可选的：如果应用程序未提供它，平方根函数仍必须计算平方根。）这些要求适用于修改后的作品整体。如果该作品的可识别部分不是源自库，并且可以合理地被视为独立和分开的作品，那么当您将这些部分作为单独作品分发时，本许可证及其条款不适用于这些部分。但是，当您将相同部分作为基于库的作品整体的一部分分发时，整体的分发必须遵循本许可证的条款，其对其他被许可人的许可扩展到整个整体，从而扩展到每个部分，无论是谁编写的。因此，本节的意图不是声称权利或质疑您对完全由您编写的作品的权利；相反，其意图是行使控制基于库的衍生作品或集合作品分发的权利。此外，将另一项不基于库的作品与库（或基于库的作品）简单地聚集在存储或分发介质的一个卷上，不会使该其他作品受本许可证范围的约束。





### 3.

您可以选择将普通GNU通用公共许可证的条款而非本许可证应用于库的某一副本。为此，您必须修改所有引用本许可证的声明，使其引用普通GNU通用公共许可证第2版，而非本许可证。（如果普通GNU通用公共许可证出现了比第2版更新的版本，则您可以指定该版本。）不要对这些声明做任何其他更改。一旦在某一副本中做出此更改，对于该副本即不可撤销，因此普通GNU通用公共许可证适用于从此副本制作的所有后续副本和衍生作品。当您希望将库的部分代码复制到一个非库程序中时，此选项很有用。

### 4.

您可以根据上述第1节和第2节的条款，以目标代码或可执行形式复制和分发库（或其部分或衍生作品，依据第2节），前提是您随附完整的对应机器可读源代码，该源代码必须按照上述第1节和第2节的条款，在通常用于软件交换的介质上分发。如果通过提供从指定位置复制的访问权限来分发目标代码，那么从同一位置提供等效的源代码复制访问权限即满足分发源代码的要求，即使第三方不被强制随目标代码一起复制源代码。

### 5.

不包含库任何部分衍生作品，但设计为通过与库编译或链接来协同工作的程序，称为“使用库的作品”。此类作品本身并非库的衍生作品，因此不在本许可证范围内。然而，将“使用库的作品”与库链接会创建一个可执行文件，该可执行文件是库的衍生作品（因为它包含库的部分），而不是“使用库的作品”。因此，该可执行文件受本许可证约束。第6节规定了此类可执行文件的分发条款。当“使用库的作品”使用属于库的头文件中的材料时，该作品的目标代码可能是库的衍生作品，即使源代码不是。如果该作品可以在没有库的情况下链接，或者该作品本身就是一个库，则这一点尤其重要。法律并未精确界定此情况成立的阈值。如果此类目标文件仅使用数值参数、数据结构布局和访问器，以及小宏和小内联函数（长度不超过十行），则该目标文件的使用不受限制，无论其在法律上是否为衍生作品。（包含此目标代码加上库部分的可执行文件仍将属于第6节。）否则，如果该作品是库的衍生作品，您可以按照第6节的条款分发该作品的目标代码。包含该作品的任何可执行文件也属于第6节，无论它们是否直接与库本身链接。

### 6.

作为上述各节的例外，您也可以将“使用库的作品”与库合并或链接，以生成包含库部分的作品，并按照您选择的条款分发该作品，前提是该条款允许客户为自身使用修改该作品，并允许为调试此类修改进行逆向工程。您必须在作品的每一份副本中醒目地注明该作品使用了库，并且库及其使用受本许可证约束。您必须提供本许可证的一份副本。如果该作品在执行期间显示版权通知，则必须在其中包含库的版权通知，以及指向用户获取本许可证副本的参考。此外，您必须做以下其中一项：

- a) 随作品附带库的完整对应机器可读源代码，包括用于该作品的任何更改（必须按照上述第1节和第2节分发）；并且，如果该作品是与库链接的可执行文件，则需附带完整的机器可读“使用库的作品”，以目标代码和/或源代码形式，以便用户可以修改库，然后重新链接以生成包含修改后库的修改后可执行文件。（理解修改库中定义文件内容的用户不一定能够重新编译应用程序以使用修改后的定义。）
- b) 使用适合的共享库机制与库链接。适合的机制是指：(1) 在运行时使用用户计算机系统上已存在的库副本，而不是将库函数复制到可执行文件中；以及(2) 如果用户安装了修改后的库版本，该机制仍能正常运行，只要修改后的版本与制作该作品时使用的版本在接口上兼容。
- c) 随作品附带一份书面要约，有效期至少三年，向同一用户提供上述6a小节中指定的材料，收费不得超过执行此分发的成本。
- d) 如果作品的分发是通过提供从指定位置复制的访问权限来进行的，则从同一位置提供等效的访问权限以复制上述指定材料。
- e) 验证用户已经收到这些材料的一份副本，或者您已经向该用户发送了一份副本。对于可执行文件，所需的“使用库的作品”形式必须包括从中复现可执行文件所需的任何数据和实用程序。但是，作为特殊例外，要分发的材料无需包括通常随可执行文件运行的操作系统的主要组件（编译器、内核等）以源代码或二进制形式分发的任何内容，除非该组件本身随可执行文件一起提供。这种要求可能与通常不随操作系统一起提供的其他专有库的许可证限制相矛盾。这种矛盾意味着您不能在分发的可执行文件中同时使用它们和库。

### 7.

您可以将基于库的库设施与不受本许可证约束的其他库设施并置于单个库中，并分发此类组合库，前提是基于库的作品和其他库设施的单独分发以其他方式被允许，并且您做到以下两点：

- a) 随组合库附带同一基于库的作品的一份副本，未与任何其他库设施合并。这必须按照上述各节的条款分发。
- b) 随组合库醒目地注明其中一部分是基于库的作品，并说明在哪里可以找到同一作品的附带非合并形式。

### 8.

除非本许可证明确规定，否则您不得复制、修改、再许可、链接或分发库。任何其他试图复制、修改、再许可、链接或分发库的行为均无效，并将自动终止您根据本许可证获得的权利。但是，根据本许可证从您处收到副本或权利的各方，只要这些各方完全遵守，其许可证就不会被终止。

### 9.

您无需接受本许可证，因为您未签署它。但是，没有其他内容授予您修改或分发库或其衍生作品的权限。如果您不接受本许可证，法律禁止这些行为。因此，通过修改或分发库（或任何基于库的作品），您表明接受本许可证以此类方式行事，并接受其所有关于复制、分发或修改库或基于库的作品的条款和条件。

### 10.

每次您重新分发库（或任何基于库的作品）时，接收者会自动从原始许可人处获得许可，可以按照这些条款和条件复制、分发、链接或修改库。您不得对接收者行使本许可授予的权利施加任何进一步限制。您不负责强制第三方遵守本许可证。

### 11.

如果由于法院判决、专利侵权指控或任何其他原因（不限于专利问题），对您施加了（无论通过法院命令、协议或其他方式）与本许可证条件相矛盾的条件，它们不能免除您遵守本许可证条件的义务。如果您无法以同时满足本许可证项下义务以及任何其他相关义务的方式进行分发，那么作为后果，您根本不得分发库。例如，如果专利许可不允许所有通过您直接或间接收到副本的人免版税重新分发库，那么同时满足该专利许可和本许可证的唯一方法就是完全不分发库。如果本节的任何部分在特定情况下被认定无效或不可执行，则本节其余部分旨在适用，并且本节整体旨在在其他情况下适用。本节的目的不是诱使您



侵犯任何专利或其他财产权利主张，或质疑任何此类主张的有效性；本节的唯一目的是保护由公共许可证实践实现的自由软件分发系统的完整性。许多人基于对该系统一致应用的信赖，向通过该系统分发的广泛软件做出了慷慨贡献；由作者/捐赠者决定是否愿意通过任何其他系统分发软件，被许可人不能强加该选择。本节旨在彻底明确被认为是本许可证其余部分后果的内容。

- 12. 如果在某些国家，由于专利或受版权保护的接口而限制了库的分发和/或使用，则将库置于本许可证下的原始版权持有人可以添加明确的地理分发限制，排除这些国家，从而仅允许在未被排除的国家内或之间进行分发。在这种情况下，本许可证将该限制视为写在本许可证正文中。

- 13. 自由软件基金会可能不时发布较小通用公共许可证的修订版和/或新版本。此类新版本在精神上与当前版本相似，但细节可能有所不同，以解决新问题或顾虑。每个版本都有一个区别性的版本号。如果库指定了适用于它的本许可证的版本号以及“任何后续版本”，则您可以选择遵循该版本或自由软件基金会发布的任何后续版本的条款和条件。如果库未指定许可证版本号，您可以选择自由软件基金会发布的任何版本。

- 14. 如果您希望将库的部分内容纳入其他分发条件与本条件不兼容的自由程序中，请写信给作者请求许可。对于由自由软件基金会拥有版权的软件，请写信给自由软件基金会；我们有时会对此做出例外。我们的决定将由两个目标指导：保持我们所有自由软件衍生品的自由状态，以及普遍促进软件的共享和重用。

## 无担保

- 15. 由于库是免费许可的，在适用法律允许的范围内，库不提供任何担保。除非以书面形式另行说明，否则版权持有人和/或其他各方按“原样”提供库，不提供任何种类的担保，无论是明示的还是暗示的，包括但不限于对适销性和特定用途适用性的暗示担保。关于库的质量和性能的全部风险由您承担。如果库被证明有缺陷，您将承担所有必要的维护、修理或更正费用。

- 16. 除非适用法律要求或以书面形式同意，否则任何版权持有人，或任何根据上述规定可能修改和/或重新分发库的其他各方，均不对您因使用或无法使用库而产生的任何损害（包括但不限于数据丢失或数据不准确、您或第三方遭受的损失，或库与任何其他软件无法协同工作）负责，这包括任何一般、特殊、偶然或后果性损害，即使该持有人或其他各方已被告知此类损害的可能性。

## 条款和条件结束

## 如何将这些条款应用于您的新库

如果您开发一个新库，并希望它尽可能地造福公众，我们建议将其作为自由软件，供每个人重新分发和修改。您可以通过允许根据这些条款（或者，或者，根据普通通用公共许可证的条款）进行重新分发来做到这一点。

要应用这些条款，请将以下通知附加到库中。将它们附加到每个源文件的开头是最安全的，以最有效地传达担保排除；并且每个文件至少应包含“copyright”行以及指向完整通知位置的指针。

```
<one line to give the library's name and a brief idea of what it does.>
Copyright (C) <year> <name of author>
This library is free software; you can redistribute it and/or modify it under the terms of the GNU Lesser General Public License as published by the Free Software Foundation; either version 2.1 of the License, or (at your option) any later version.
This library is distributed in the hope that it will be useful, but WITHOUT ANY WARRANTY; without even the implied warranty of MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE. See the GNU Lesser General Public License for more details.
You should have received a copy of the GNU Lesser General Public License along with this library; if not, write to the Free Software Foundation, Inc., 59 Temple Place, Suite 330, Boston, MA 02111-1307 USA
```

另添加如何通过电子邮件和纸质邮件联系您的信息。
您还应该（如果有必要）让您的雇主（如果您是程序员）或您的学校（如果有）为库签署“版权免责声明”。这是一个示例；修改名称：

Yoyodyne, Inc. 特此声明对由 James Random Hacker 编写的库 'Frob'（一个用于调整旋钮的库）不拥有所有版权权益。

<Ty Coon 的签名>, 1990 年 4 月 1 日 Ty Coon, 副总裁

就这么简单！

# 附录 C

## Python 使用以下许可证。

## Python 2.7.1 的 PSF 许可协议

- 1. 本许可协议由 Python 软件基金会（“PSF”）与以源代码或二进制形式访问和以其他方式使用 Python 2.7.1 软件及其相关文档的个人或组织（“被许可人”）之间签订。

- 2. 受本许可协议条款和条件的约束，PSF 特此授予被许可人一项非独占、免版税、全球性的许可，以复制、分析、测试、公开执行和/或展示、准备衍生作品、分发以及以其他方式单独或在任何衍生版本中使用 Python 2.7.1，但前提是 PSF 的许可协议和 PSF 的版权通知（即 "Copyright © 2001-2010 Python Software Foundation; All Rights Reserved"）保留在 Python 2.7.1 或被许可人准备的任何衍生版本中。

- 3. 如果被许可人准备基于或包含 Python 2.7.1 或其任何部分的衍生作品，并希望根据本协议规定使该衍生作品可供他人使用，则被许可人特此同意在任何此类作品中包含对 Python 2.7.1 所做更改的简要摘要。

- 4. PSF 按“原样”基础向被许可人提供 Python 2.7.1。PSF 不作任何明示或暗示的陈述或担保。例如，但不限于，PSF 不作出且声明不存在任何关于适销性或任何特定用途适用性的陈述或担保，也不对 Python 2.7.1 的使用不会侵犯任何第三方权利作出任何陈述或担保。

- 5. PSF 不对被许可人或任何其他 Python 2.7.1 用户因修改、分发或以其他方式使用 Python 2.7.1 或其任何衍生品而导致的任何偶然、特殊或后果性损害或损失负责，即使已被告知此类可能性。

- 6. 违反本许可协议的条款和条件时，本许可协议将自动终止。

- 7. 本许可协议中的任何内容均不得被视为在 PSF 和被许可人之间创建任何代理、合伙或合资关系。本许可协议不授予使用 PSF 商标或商号的许可，以商标意义背书或推广被许可人或任何第三方的产品或服务。

- 8. 通过复制、安装或以其他方式使用 Python 2.7.1，被许可人同意受本许可协议条款和条件的约束。





## BEOPEN.COM PYTHON 2.x 许可协议

### BEOPEN Python 开源许可协议

### 版本 1

- 1. 本许可协议由 BeOpen.com（“BeOpen”）与个人或组织（“被许可人”）之间签订，BeOpen.com 的办公地址为 160 Saratoga Avenue, Santa Clara, CA 95051，被许可人以源代码或二进制形式访问并使用本软件及其相关文档（“软件”）。
- 2. 根据本 BeOpen Python 许可协议的条款和条件，BeOpen 特此授予被许可人一项非独占、免版税、全球性的许可，以复制、分析、测试、公开执行和/或展示、制作衍生作品、分发，以及单独或在任何衍生版本中以其他方式使用软件，但前提是 BeOpen Python 许可须保留在软件中，无论是单独使用还是在被许可人制作的任何衍生版本中。
- 3. BeOpen 按“原样”向被许可人提供软件。BEOPEN 不作任何明示或暗示的陈述或担保。例如但不限于，BEOPEN 不作任何陈述或担保，并明确否认任何关于适销性或特定用途适用性的陈述或担保，或软件的使用不会侵犯任何第三方权利。
- 4. BEOPEN 不对被许可人或软件的任何其他用户因使用、修改或分发软件或其任何衍生物而导致的任何附带、特殊或间接损害或损失承担责任，即使已被告知可能发生此类情况。
- 5. 本许可协议将在其条款和条件被实质性违反时自动终止。
- 6. 本许可协议应受加利福尼亚州法律管辖并据此解释，不包括法律冲突条款。本许可协议中的任何内容均不得被视为在 BeOpen 和被许可人之间创建任何代理、合伙或合资关系。本许可协议不授予使用 BeOpen 商标或商号的权利，以商标意义背书或推广被许可人或任何第三方的产品或服务。作为例外，http://www.pythonlabs.com/logos.html 上提供的“BeOpen Python”徽标可根据该网页授予的权限使用。
- 7. 通过复制、安装或以其他方式使用软件，被许可人同意受本许可协议条款和条件的约束。

## CNRI PYTHON 1.6.1 许可协议

- 1. 本许可协议由国家研究倡议公司（“CNRI”，办公地址：1895 Preston White Drive, Reston, VA 20191）与个人或组织（“被许可人”）之间签订，被许可人以源代码或二进制形式访问并使用 Python 1.6.1 软件及其相关文档。
- 2. 根据本许可协议的条款和条件，CNRI 特此授予被许可人一项非独占、免版税、全球性的许可，以复制、分析、测试、公开执行和/或展示、制作衍生作品、分发，以及单独或在任何衍生版本中以其他方式使用 Python 1.6.1，但前提是 CNRI 的许可协议和 CNRI 的版权声明（即“Copyright © 1995-2001 Corporation for National Research Initiatives; All Rights Reserved”）须保留在 Python 1.6.1 中，无论是单独使用还是在被许可人制作的任何衍生版本中。或者，作为 CNRI 许可协议的替代，被许可人可以替换以下文本（省略引号）：“Python 1.6.1 的提供受 CNRI 许可协议条款和条件的约束。本协议连同 Python 1.6.1 可通过以下唯一持久标识符（称为句柄）在互联网上找到：1895.22/1013。本协议也可通过以下 URL 从互联网上的代理服务器获取：http://hdl.handle.net/1895.22/1013。”
- 3. 如果被许可人制作基于或包含 Python 1.6.1 或其任何部分的衍生作品，并希望根据此处规定使该衍生作品可供他人使用，则被许可人特此同意在任何此类作品中包含对 Python 1.6.1 所做更改的简要摘要。
- 4. CNRI 按“原样”向被许可人提供 Python 1.6.1。CNRI 不作任何明示或暗示的陈述或担保。例如但不限于，CNRI 不作任何陈述或担保，并明确否认任何关于适销性或特定用途适用性的陈述或担保，或 Python 1.6.1 的使用不会侵犯任何第三方权利。
- 5. CNRI 不对被许可人或 Python 1.6.1 的任何其他用户因修改、分发或以其他方式使用 Python 1.6.1 或其任何衍生物而导致的任何附带、特殊或间接损害或损失承担责任，即使已被告知可能发生此类情况。
- 6. 本许可协议将在其条款和条件被实质性违反时自动终止。
- 7. 本许可协议应受美国联邦知识产权法（包括但不限于联邦版权法）管辖，如果此类美国联邦法律不适用，则受弗吉尼亚州法律管辖，不包括弗吉尼亚州的法律冲突条款。尽管如此，就基于 Python 1.6.1 且包含此前根据 GNU 通用公共许可证（GPL）分发的不可分割材料的衍生作品而言，弗吉尼亚州法律仅就本许可协议第 4、5 和 7 段项下或与之相关的问题管辖本许可协议。本许可协议中的任何内容均不得被视为在 CNRI 和被许可人之间创建任何代理、合伙或合资关系。本许可协议不授予使用 CNRI 商标或商号的权利，以商标意义背书或推广被许可人或任何第三方的产品或服务。
- 8. 通过点击指示位置的“接受”按钮，或通过复制、安装或以其他方式使用 Python 1.6.1，被许可人同意受本许可协议条款和条件的约束。

## 接受

## CWI PYTHON 0.9.0 至 1.2 许可协议

版权所有 © 1991 - 1995，Stichting Mathematisch Centrum Amsterdam, The Netherlands。保留所有权利。

特此授予任何人免费使用、复制、修改和分发本软件及其文档的许可，用于任何目的，前提是上述版权声明出现在所有副本中，并且该版权声明和本许可声明均出现在支持文档中，且未经特定书面事先许可，不得将 Stichting Mathematisch Centrum 或 CWI 的名称用于与软件分发相关的广告或宣传。

[1]

