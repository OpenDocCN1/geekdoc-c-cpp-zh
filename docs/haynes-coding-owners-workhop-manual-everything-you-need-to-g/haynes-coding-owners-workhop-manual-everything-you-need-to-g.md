# Haynes 编程拥有者工作坊手册：Python 编程入门所需的一切






![](img/1ce1cfa4b66d7134704755403865ddaf_0_0.png)



![](img/1ce1cfa4b66d7134704755403865ddaf_0_1.png)


使用 Haynes 手册开始编程

由互联网档案馆于 2023 年数字化，资金由 Kahle/Austin 基金会提供


![](img/1ce1cfa4b66d7134704755403865ddaf_4_0.png)


![](img/1ce1cfa4b66d7134704755403865ddaf_5_0.png)

Mike Saunders 是一名计算机记者和软件开发人员，拥有 20 年关于开源软件、Linux 和编程语言的撰写经验。他于 2000 年代初爱上 Python，并经常使用它来处理小任务和大型编程工作。Mike 还撰写了 Haynes Linux 手册。他居住在德国慕尼黑。
















# 简介

仅仅十年前，“编程”这个词还有许多负面含义。大多数人会认为程序员是蜗居在隔间里的苦力，每天盯着屏幕八个小时，敲出无法理解的天书。而那些将编程作为爱好的人呢？难道不就是那些留着胡子、玩龙与地下城的极客吗？

今天，情况完全不同了。编程（或称代码、黑客，或你想怎么称呼都行）已经变得酷了。人们开始意识到，这并非什么黑魔法，不是大众完全无法企及的东西。孩子们在编程，家庭主妇在编程，退休人员在编程——并且做着迷人的工作。程序员谈论自己的职业或爱好时充满自豪，而不再担心会被贴上“那个极客”的标签。

但这是为什么呢？是什么改变了人们的看法？嗯，我们认为有三个关键原因。首先，一些政府开始认识到编程在教育中的重要性。这位作者在英国上学时，回到 80 年代和 90 年代初，IT 是一门纯粹的选修课，很少有孩子学习（那些学了的立刻被贴上极客标签，如前所述）。今天，英国政府正在大力鼓励孩子们尽早学习编程，培养正确的思维方式，从而消除与之相关的污名。课后编程俱乐部（www.codeclub.org.uk）取得了巨大成功。

## 现实生活技能

这也导致了编程流行度上升的第二个原因：人们意识到它教授了宝贵的技能。当你学习编程时，你学到的远不止一堆看起来奇怪的单词和符号——你学会更逻辑地思考，学会将事物分门别类，将它们分解为子组件，并学会以新的方式解决问题。学会编程，你就能更有效地应对许多日常挑战。

最后，一台信用卡大小的计算机极大地推动了编程的普及。数以百万计的树莓派在全球售出，虽然它们可以用于各种任务，但特别适合编程。它们便宜、简单，可以插到电视上，并且开箱即用地配备了本书主题的 Python 编程语言。

## 为什么选择 Python？

但 Python 有什么特别之处？在众多编程语言中，我们为何选择它作为本指南的重点？简而言之，Python 应有尽有。与一些看起来晦涩甚至令人生畏的语言相比，Python 代码易于阅读，且更接近自然人类语言。如果你以前尝试学习编程却被某些语言使用的各种奇怪符号和结构劝退，那么你在这里会感到宾至如归。

同时，Python 不仅仅是新开发者的语言。它已经存在数十年，并不断被改进和完善，拥有大量实际应用作为支撑。Python 被应用于从简单的文本文件排序脚本到大型图形应用程序的方方面面。虽然该语言本身核心简单，但有许多可选模块可用于编写更通用、更强大的程序——我们将在本书后面的章节中看到。

![](img/1ce1cfa4b66d7134704755403865ddaf_7_0.png)

> 越来越多的孩子得益于课后编程俱乐部，从小就开始接触编程。

本书专注于 Python 编程语言，但你学到的技能也可以迁移到其他语言。

## Python

学习编程的美妙之处在于：编程中很少有东西真正特定于某种语言。当然，不同的编程语言有不同的特性和做事方式，但最终它们都在告诉计算机的 CPU（处理器）该做什么。当你读完本书，成为一名高效且知识渊博的 Python 黑客后，你可以轻松应对其他语言——事实上，学习其他语言也是成为更好程序员的好方法。

## 旅程从此开始

所以你即将开始你的旅程。你可能对前方的路感到有些畏惧，尤其是如果你翻到书中的后面几页，瞥了一眼 Python 代码清单，但请不要担心。每个人都能学会编程。这位作者教人们编程已经数十年了。这是你能为大脑、思维方式、新爱好，甚至新职业做的最好的事情之一。那么，让我们开始吧！

![](img/1ce1cfa4b66d7134704755403865ddaf_8_0.png)





# 01. 设置

## 本节内容

- **如何安装 Python** 11
- 在 Windows 上安装
- 在 macOS 上安装
- 在 Linux 上安装
- 在 Raspberry Pi 上安装

- **编写和运行程序** 15
- 在 Windows 上
- 在 macOS 上
- 在 Linux 上（包括 Raspberry Pi）

- **错误消息的含义** 17

在开始我们的编程冒险之前，你需要将 Python 编程语言安装到你的计算机上。如果你已经熟悉你的操作系统，你可能已经注意到 Python 已经预装——在 macOS 和大多数 Linux 发行版中情况确实如此。但是，这些操作系统自带的 Python 版本通常较旧且已过时，而我们想要的是最新、最棒的版本。

请注意，Python 完全免费使用和共享；它是开源软件，因此任何人都可以查看其背后的源代码（人类可读的“配方”），进行修改并将其发送回开发者。确实，读完本书后，你可能会有兴趣窥探 Python 的内部机制，看看是什么让它运转——甚至为语言添加新功能！如果你需要，Python 的完整许可证可在 www.python.org/psf/license/ 在线查阅。如果你完全不了解免费和开源软件的世界，你可能会好奇，为什么像 Python 这样强大且广泛使用的东西是完全免费的。开发者不想从中赚钱吗？谁在没有任何经济回报的情况下做所有的工作？嗯，在开源世界中，核心产品通常是免费的，然后开发者通过销售附加解决方案、文档和支持来赚钱。以 Linux 为例：它完全免费使用和共享，但 Canonical、Red Hat 和 Google（参见 Android）等公司在其基础上构建付费功能和支持合同，并赚取足够的钱来养活开发者。

![](img/1ce1cfa4b66d7134704755403865ddaf_11_0.png)

## 如何安装 Python

不管怎样，我们来安装 Python。因为外面有太多不同版本的 Windows、Linux 和 macOS，很难在一个章节中涵盖每一种可能性——除非占用书的一半篇幅。所以我们在这里只介绍基础知识，这对 99% 的用户来说已经足够了，但如果你碰巧有非常自定义的设置并且无法使其工作，请发送电子邮件至 codingmanual@haynes.co.uk，附上你的操作系统详细信息，我们会指引你正确的方向。

### 在 Windows 上安装

在这里我们使用 Windows 10，但对于其他版本的 Windows，过程应该是相同的（或非常相似）。在你的网络浏览器中，访问 www.python.org/downloads/，然后点击写着“Download Python 3.x”的黄色按钮（.x 后面将跟随最新的版本号）。在本书中我们将使用 Python 3——所以请确保你获取的是该版本，而不是 Python 2。Python 4，或者在你读到本书时可能已经发布的任何其他版本！

然后你将被重定向到一个列出各种 Windows 下载的页面。向下滚动到 Files 部分，点击“Windows x86-64 executable installer”（如果你的 CPU 和 Windows 版本是 64 位，如大多数最新的 PC）或“Windows x86 executable installer”（适用于旧的 32 位 PC）。选择将文件保存到你的硬盘——大约 30MB。

下载完成后，使用 Windows 资源管理器导航到保存文件的文件夹（例如 Downloads），然后双击该文件。如果系统提示你确认运行，只需点击 Run——然后安装程序窗口将出现。

![](img/1ce1cfa4b66d7134704755403865ddaf_12_0.png)

![](img/1ce1cfa4b66d7134704755403865ddaf_13_0.png)

**重要：** 安装程序屏幕底部有一个复选框，写着“Add Python 3.x to PATH”。你需要勾选此框，以确保你可以从命令行运行 Python 程序。

勾选该框后，点击“Install Now”，文件将被复制到你的硬盘上。安装完成后，点击 Close 退出安装程序——搞定！你现在可以删除下载的安装程序文件，并进入下一节学习如何运行 Python 程序。

### 在 macOS 上安装

如果你使用 Mac，你可以立即访问 Python——尽管是一个非常旧的版本（通常是 2.7）。在本书中我们使用 Python 3，这是一个更现代的版本，具有许多有用的功能，所以你需要手动安装该版本。不过，这不是什么大事。首先，在浏览器中访问 www.python.org/downloads/——你应该会看到提供 macOS 最新版本的按钮。点击写着“Download Python 3”的按钮，这将开始下载大约 25MB 的 .pkg 文件。下载完成后，在 Finder 中找到 .pkg 文件（例如在你的 Downloads 文件夹中），双击它以开始安装过程。

点击“Continue”以显示一些技术发行说明；你目前不需要关心这些，所以再次点击“Continue”，然后确认你同意许可证（如前所述，Python 是开源的，所有人都可以免费使用）。然后点击“Install”将文件复制到你的硬盘——此时可能会要求你输入密码。几分钟后，Python 3 将安装在你的系统上，你可以关闭安装程序窗口并删除下载的 .pkg 文件。

### 在 Linux 上安装

Linux 用户的好消息：Python 3 在过去几年发布的几乎每个主要 Linux 发行版中默认都已安装。要检查这一点，打开一个命令行窗口——通常根据你安装的桌面环境被称为 Terminal、XTerm 或 Konsole（它应该在你的程序菜单的某个位置）。

## 欢迎使用 Python 安装程序

此包将为 Mac OS X 10.6 或更高版本安装 Python 3.5.2。

Mac OS X 的 Python 包括 Python 编程语言解释器，以及一组程序，以便 Mac OS X 用户轻松访问它，包括集成开发环境 IDLE。

**重要：** IDLE 和其他使用 tkinter 图形用户界面工具包的程序需要特定版本的 Tcl/Tk 框架。独立窗口工具包。访问 https://www.python.org/download/mac/tcltk/ 以获取当前关于此版本 Python 和 Mac OS X 支持和推荐的 Tcl/Tk 版本的信息。

- 简介
- 读我
- 许可证
- 目标选择
- 安装类型
- 安装
- 摘要

macOS 的 Python 3 以 .dmg 文件形式提供，双击后将启动图形安装程序。

## 安装已成功完成。

安装成功。

软件已安装。

- 简介
- 读我
- 许可证
- 目标选择
- 安装类型
- 安装
- 摘要

一旦你同意开源许可证，Python 3 将被复制到你的硬盘上，然后即可使用。

![](img/1ce1cfa4b66d7134704755403865ddaf_15_0.png)

如果你有一个闲置的 Raspberry Pi 无所事事，来学习 Python 吧！

现在，在命令提示符处输入 'python3' 看看会发生什么。如果一切顺利，你将看到一条显示完整版本号的消息，如下所示：

```
Python 3.4.2 (default, Oct 19 2014, 13:31:11)
[GCC 4.9.1] on linux
Type "help", "copyright", "credits" or "license" for more information.
>>>
>>>
```

恭喜，你已准备好使用 Python！'>>>' 部分是提示符，供你开始输入 Python 指令——但我们暂时不需要它。按 Ctrl+D 退出 Python 并返回命令提示符，在那里你可以关闭窗口。

如果你看不到上述消息，而是收到一条错误消息，这意味着 Python 3 未安装。每个 Linux 发行版都有自己的软件安装方式，所以尝试在你的包管理器中查找 Python 3 并安装它。如果你仍然遇到问题，尝试在你的发行版网站上搜索，或在非常有用的论坛 www.linuxquestions.org/questions/ 上提问。

### 在 Raspberry Pi 上安装

Raspberry Pi 是一个很棒的小型 Python 开发盒子。Raspbian 是 Pi 上最常用的 Linux 发行版，不断更新，因此在你读到本书时可能已经包含 Python 3——所以只需尝试像之前为 Linux 提供的一般说明中那样，输入 'python3' 来运行它。如果你使用的是带有 Python 2 的旧版 Raspbian，你可以在终端窗口中输入以下命令来安装较新版本：

```
sudo apt-get install python3
```

系统会提示你输入密码，然后 Python 3 包将从互联网下载。然后你可以输入 'python3' 来检查它是否已正确安装。





## 设置

## 编写和运行程序

那么，你几乎准备好开始学习 Python 了。但在这本书的其余部分，我们希望完全专注于编程语言本身，而不是操作系统之间的细微差别。因此，我们将在此快速向你展示编写和运行 Python 程序的方法，你可以在开始掌握该语言时使用这些方法。

从一开始需要注意的一件事是：Python 程序是用 **纯文本** 编写的。因此，编写代码时需要使用纯文本编辑器——而不是文字处理器、网页编辑器或类似的东西。一个通常以 .txt 格式保存文件的简单文本编辑器是理想的选择。

### 在 Windows 上

对于初学者程序员来说，编写 Python 代码的最佳工具是历史悠久的记事本文本编辑器，它随每个版本的 Windows 一起提供，可追溯到 1985 年的 1.0 版本。你可以在程序菜单中找到它，或者在较新的 Windows 版本中通过搜索栏找到，所以启动它，然后输入以下文本：

```
print("Test")
```

这是一个非常（非常！）简单的 Python 程序，它在屏幕上打印单词 "Test"。将此文件保存到桌面，文件名为 'test.py'（**不带** .txt 扩展名）。接下来，打开一个

![](img/1ce1cfa4b66d7134704755403865ddaf_16_0.png)

在 Windows 记事本中编辑 Python 程序，并从命令提示符运行。

![](img/1ce1cfa4b66d7134704755403865ddaf_17_0.png)

在 macOS TextEdit 中编辑 Python 程序，并从终端运行。

### 在 macOS 上

Apple 的 macOS 包含一个简单但不错的文本编辑器，我们可以用它来编写 Python 程序——它的名字，说来也巧，叫做 TextEdit。从 Finder 启动它（它在应用程序文件夹中）或通过 Spotlight，然后输入以下文本：

```
print("Test")
```

现在，Python 程序必须以纯文本保存，但你的 TextEdit 版本可能被配置为使用花哨的格式和其他我们不需要的功能。在菜单中，转到“格式”，查看顶部附近是否有一个名为“设为纯文本”的选项，这样你只能看到原始文本，这正是我们想要的。（为了避免为每个编写的 Python 程序都执行此操作，请在菜单中转到 TextEdit > 偏好设置，然后在顶部的“格式”选项下选择“纯文本”。）

接下来，将文件保存为 test.py（不带 .txt 扩展名）到桌面。然后从应用程序文件夹（在实用工具内）或通过 Spotlight 打开终端，这让我们可以使用 macOS 命令行。输入以下命令：

```
cd Desktop
python3 test.py
```

这将把你当前的位置（“cd”表示“更改目录”）切换到 macOS 桌面文件夹，然后运行 Python 3，告诉它执行我们之前保存的 'test.py' 文件的内容。如果将来想要执行不同的 Python 程序，只需相应更改文件名即可。万事俱备，你将看到类似下面截图中的结果。如果它没有按预期工作，请给我们发邮件 (codingmanual@haynes.co.uk)，我们会尽力提供帮助。

### 在 Linux 上（包括树莓派）

Linux 发行版在包含的程序和可用的桌面环境方面差异巨大，因此我们无法在此详细说明。但你需要的两样东西是：访问文本编辑器，以及访问命令行（通常通过名为终端的程序）。你应该能在程序菜单中找到这两者。在文本编辑器中，创建一个包含以下内容的文件：

```
print("Test")
```

将其保存为 'test.py' 到桌面。然后打开一个终端窗口，输入以下内容：

```
cd Desktop
python3 test.py
```

万事俱备，单词 'Test' 应该会出现。如果没有，你可能需要针对你特定的 Linux 发行版获取指导，因此请尝试访问你发行版的网站，或在 www.linuxquestions.org/questions/ 上提问以获取帮助。

在桌面模式下的树莓派上，过程类似——但如果你通过网络使用 SSH 访问你的 Pi，可以使用 Nano 文本编辑器来编写和保存程序。要了解如何使用 Nano，请在网上搜索指南——有一个不错的指南位于 http://tinyurl.com/7djaprl。

命令提示符——也可在程序菜单中或通过搜索栏使用——并输入以下命令：

```
cd desktop
python test.py
```

这将把你当前的位置（“cd”表示“更改目录”）切换到 Windows 桌面目录，然后运行 Python，告诉它执行我们之前保存的 'test.py' 文件的内容。如果将来想要执行不同的 Python 程序，只需相应更改文件名即可。万事俱备，你将看到类似截图中的结果——'Test' 应该会在命令提示符窗口中显示。

请注意，你可以保持记事本打开以编辑你的 'test.py' 文件，同时保持命令提示符窗口也打开，这样你每次保存文件后都可以继续运行程序。在命令提示符中，你还可以按向上箭头键重新显示之前输入的命令，这样你就可以重复使用它，而无需每次手动输入 'python test.py'。

如果你遇到问题，可能在安装过程中错过了“将 Python 3.x 添加到 PATH”复选框，因此请卸载 Python 并重新安装，按照之前提供的步骤操作。如果你仍然卡住，请给我们发邮件 (codingmanual@haynes.co.uk)，我们会尽力提供帮助。

### 文本编辑器选项

我们在此介绍了操作系统默认包含的精简文本编辑器，但随着你的 Python 技能发展，你可能想要研究具有更多高级功能的其他编辑器。这些功能包括语法高亮（让你的代码看起来五彩缤纷且更易于阅读，就像本书中的代码清单一样）、自动补全（让你不必每次都输入完整命令）以及其他好东西。对于 Windows 用户，我们推荐 Notepad++ (https://notepad-plus-plus.org/)，这是一个专为程序员设计的免费开源编辑器。如果你使用 Mac，一些选项包括 Sublime Text (www.sublimetext.com/) 和 Smultron (www.smultronit.com/)。而在 Linux 上，两个最流行的高级编辑器是 Emacs 和 Vim——你会在它们的包管理器中找到它们。它们需要一段时间来学习，因此你需要查阅一些在线教程，但结果是值得的！

### 错误消息的含义

现在你已经准备好编写、保存和运行 Python 程序了。但在开始编码之前，让我们看看一些常见的错误消息，以便你知道将来如何处理它们。首先：

```
can't open file 'test.py': [Errno 2] No such file or directory
```

这仅仅意味着 Python 找不到你指定的文件——在这里，就是 'test.py'。要么你没有将 'test.py' 保存到任何地方，要么该文件的名称不同，例如 'test.py.txt'，要么你没有在保存文件的同一目录中运行 Python。（请记住前面的 'cd' 命令，切换到 'test.py' 文件所在的位置。）

如果你难以进入保存文件的目录，请尝试在网上搜索针对你特定操作系统的命令行入门介绍。

不过，归根结底，你在运行 Python 之前只需要 'cd' 命令来移动目录。

```
SyntaxError: unexpected character after line continuation character
```

在这种情况下，你可能没有将 Python 程序保存为纯文本（ASCII）文本，而是保存为特定的文字处理器格式，例如富文本格式或办公套件格式。请务必确保你的 Python 程序以纯文本形式存储。

```
can't open file 'test.py': [Errno 13] Permission denied
```

这种情况应该非常罕见，但如果发生，你没有读取你创建的 'test.py' 文件的权限。你需要使用操作系统的文件管理器为你登录的用户启用读取访问权限——有关详细信息，请参阅操作系统的文档。

# 02. Python 基础

## 本节内容

- 将文本打印到屏幕 ... 20
  把所有内容整合在一起
- 什么是变量？ ... 22
  合二为一
- 进行简单数学运算 ... 24
  余数
- 获取输入 ... 25
  字符串和数字
  函数嵌套函数
- 挑战自己 ... 29




当你的编辑器和命令提示符都已准备就绪，你的手指无疑已经跃跃欲试，想要开始编程了。在这本书中，我们将着眼于编程的实践方面——真正地去做事情。当然，你在过程中会学到很多理论和背景知识，但与那些尘封的旧教科书（比如你可能在学校见过的）不同，我们不会在看真正的代码之前，花大量篇幅去解释抽象概念。

不，学习的最佳方式就是实践。所以随着我们逐步深入本书，我们会先展示代码示例，给你时间去探索和尝试，然后再详细讲解，以便你完全理解发生了什么。

自己摆弄代码示例也是个好主意——试着修改一些部分，重新排列几行等等。最坏的情况不过是你的 Python 程序根本无法运行！让我们开始吧。

## PYTHON BASICS

### 将文本打印到屏幕上

这里是你的第一个 Python 程序——严格来说，这还不算第一个，因为你之前已经写过一个来测试 Python 安装了。但真正的编程就从这里开始：

### LISTING 1:

![](img/1ce1cfa4b66d7134704755403865ddaf_21_0.png)

关于这里的格式说明：左侧是行号，你**不应该**将其插入到 Python 代码中——我们在本书中仅将其用作参考。所以你只需要以 'print' 开头、以右括号结尾的那一行。

另外，虽然我们鼓励你输入并尝试本书中的代码清单，但我们理解在某些情况下你可能只想要原始清单；它们都可在 **http://haynes.com/en-gb/codingmanual** 的压缩 zip 归档文件中找到。每个清单都与书中的一一对应——例如，这里的 Listing 1 可以在 'listing1.py' 中找到。还要注意下载文件中的 'README.txt' 文件，其中包含本书编写以来的任何更新，例如针对较新 Python 版本的更新。

总之，回到代码：Listing 1 是一个简单的程序，用于向屏幕打印一些文本。将其保存到你的 'test.py' 文件并运行它，正如预期的那样，'Hello, world!' 会出现在屏幕上。但这里到底发生了什么？从我们在文本编辑器中输入内容到单词出现在屏幕上，这个过程究竟是什么？

嗯，当我们使用 'test.py' 文件运行 Python 时，Python 解释器会启动并查看文件的内容。我们称它为解释器，因为它会扫描人类可读的源代码文件，弄清楚我们想要做什么，然后告诉操作系统 ![](img/1ce1cfa4b66d7134704755403865ddaf_21_1.png) ![](img/1ce1cfa4b66d7134704755403865ddaf_22_0.png) 需要做什么。如果我们想直接与操作系统——甚至硬件——对话，以便在屏幕上显示文本，那将极其复杂。但 Python 为我们完成了所有艰苦的工作。

### 把一切整合在一起

所以我们的程序这里有两部分：一个名为 'print' 的 Python 命令，以及一个参数，即我们随 'print' 命令提供的一段信息。括号的作用是明确显示哪些信息是 print 命令的一部分——没有它们，我们可能不确定哪些文本片段属于哪个命令。

所以这里我们对 Python 说：我们希望你打印某个东西，而要打印的东西在括号内。请注意，我们使用引号来表示我们想要逐字打印一行精确的文本或“字符串”——如果我们删除引号，它的含义就完全不同了。稍后会详细说明。

在 Python 中，每条命令都独占一行。你可以添加任意多条命令。例如，我们可以将上面的程序分成两部分：

> **Tip**
> 你可能会好奇，为什么这个命令是 'print'，而不是更合理的 'display'。毕竟，我们并没有打印任何东西！嗯，这主要是历史原因——许多启发 Python 的编程语言诞生于 1960 年代和 1970 年代，当时图形显示器还不普遍，开发人员使用老式电传打字机，将文本物理地打印到纸卷上。我们进步有多大啊...

### LISTING 2:

```
1 print("Hello,")
2 print("world")
```

瞧——我们刚刚把程序的长度翻了一番！但现在每个单词都在单独一行打印。我们稍后会处理这个问题。

## PYTHON BASICS

### 什么是变量？

编程中最有用、最重要的元素莫过于变量。顾名思义，这是一个可以变化的东西——但这其实说不出个所以然。简单来说，变量是计算机内存中的一个存储空间，我们可以用它来存放经常变化的东西。例如，考虑你的钱包或手包，特别是里面的钱数。我们可以把你的钱包或手包描述为一个变量，说它有时里面有 20 英镑，或者也许有 200 欧元（运气好的时候）。里面的金额会变化，但存储空间——实体钱包或手包——始终保持不变。现在让我们看看这在 Python 中是如何工作的：

### LISTING 3:

```
1 wallet = 10
2 print(wallet)
3 wallet = 200
4 print(wallet)
```

在 Listing 3 的第 1 行中，我们创建了一个新变量——计算机内存中的一个新存储空间——名为 ‘wallet’。在同一行中，使用等号 (=)，也就是 ![](img/1ce1cfa4b66d7134704755403865ddaf_23_0.png) 所称的赋值运算符，我们告诉 Python ‘wallet’ 应该存储数字 10。随后，在第 2 行中，我们使用我们现在熟悉的 ‘print’ 命令，将 ‘wallet’ 变量的内容显示在屏幕上。但等等！这次我们没有使用任何引号。为什么呢？嗯，这次我们不是要打印某一特定行文本——我们实际上并不想把单词 ‘wallet’ 打印到屏幕上。（如果我们想那样做，我们会像之前一样使用引号。）不，我们想打印 ‘wallet’ 变量内部的内容，所以我们只放变量名。因此，第 2 行在屏幕上显示数字 10。在第 3 行中，我们看到在变量创建后仍可以继续使用它们。就我们而言，‘wallet’ 变量在程序结束前始终可用——所以我们可以用它来存储其他数字。在第 3 行中，我们将 ‘wallet’ 更新为包含一个更大的数字，即 200。然后在第 4 行中，我们将该数字打印到屏幕上。

**Tip**

创建变量时，你可以给它们起几乎任何名字（有少数限制：它们必须以字母开头，而不是数字，并且不能与 Python 中使用的任何其他指令和关键字冲突。例如，你不能创建一个名为 ‘print’ 的变量，因为它已经用于显示文本。

### 合二为一

之前我们讨论过在使用 Python 命令时括号的重要性，用于显示哪些信息片段属于特定命令。请看 Listing 4 中的程序：

### LISTING 4:

```
1 wallet = 10
2 purse = 50
3 print(wallet, purse)
```

在这里，你可以看到我们创建了两个名为 ‘wallet’ 和 ‘purse’ 的新变量，然后告诉它们分别存储数字 10 和 50。在第 3 行中，我们向 Python 的 ‘print’ 命令提供了多个参数——即信息片段。我们用逗号分隔它们，然后 Python 在运行程序时会在屏幕上显示 ‘10 50’。正如你在本书中将看到的那样，我们经常向命令提供大量信息，所有信息都整齐地放在括号内，并用逗号分隔。

到目前为止，我们只是将数字放入变量中，但也可以将文本片段（称为字符串）放入其中。这就是引号再次派上用场的地方。你觉得 Listing 5 中会发生什么？

### LISTING 5:

![](img/1ce1cfa4b66d7134704755403865ddaf_24_0.png)

在这里，我们告诉 Python 创建一个名为 ‘myname’ 的新变量，并告诉它存储文本字符串 ‘Bill’。如果我们在这里不使用引号，Python 会感到困惑，认为 ‘Bill’ 实际上是另一个我们尚未使用的变量。但通过提供引号，就很清楚我们想要存储精确的文本字符串 ‘Bill’。这样的字符串通常被称为“字符串常量”。然后，在第 2 行中，我们告诉 ‘print’ 命令显示两件事：一个说 ‘Hello’ 的文本字符串，接着是我们 ‘myname’ 变量的内容。（所以结果是 ‘Hello Bill’，如屏幕截图所示。（Python 在 ‘Hello’ 末尾添加了一个空格——但稍后会详细说明。）

![](img/1ce1cfa4b66d7134704755403865ddaf_24_1.png)




## Python 基础

### 进行简单的数学运算

到目前为止，我们已经使用了像 'wallet' 和 'purse' 这样的数值变量，以及形式为 'myname' 的字符串变量。但到目前为止，我们还没有真正对它们进行任何变化——我们并没有真正将它们作为变量来使用。我们只是把一些数据推入其中，就这样。但当你开始操作变量时，变量才真正活了起来——例如，使用数学运算。查看清单 6：

```
LISTING 6:
1 a = 10
2 b = 5
3 c = a + b
4 print(c)
```

你可能已经猜到了这里发生了什么，但为了清楚起见：我们创建了两个新的数值变量，分别名为 'a' 和 'b'，并将数字 10 和 5 分别存储在其中。接下来，我们创建另一个名为 'c' 的数值变量，并将 'a' 加上 'b'（使用加号）赋值给它。然后我们在屏幕上显示 'c' 的内容——在这种情况下是 15。

> 提示
> 当你编写更复杂的程序时，为变量赋予有用的名称很重要，就像前面提到的 'wallet' 一样。如果你写了大量代码，然后稍后回来查看，可能需要重新阅读以弄清楚它的作用，这时这会很有帮助。但对于短程序，变量仅用于测试，使用 'a' 和 'b' 这样的名称也是可以的，就像我们在清单 6 中所做的那样。

Python 还有许多其他数学运算，除了我们刚刚看过的加号运算。例如，你可以用清单 7 中的所有变体替换清单 6 中的第 3 行：

```
LISTING 7:
1 c = a - b
2 c = a * b
3 c = a / b
4 c = a % b
```

这里第 1 行是减法（减号）运算，所以 10 减 5 的结果当然是 5。第 2 行使用星号字符——通常在键盘上通过 Shift+8 生成——来执行乘法，结果为 50。第 3 行使用正斜杠，表示除法，所以 10 除以 5 的结果是 2。

### 余数

清单 7 中的最后一行，使用百分比（%）运算符，有点特殊。它执行模运算，以找到除法后的余数。要看到它的作用，请将清单 6 中的第一行编辑为使变量 'a' 取值 13 而不是 10。然后在第 3 行中使用模（%）运算符，运行程序并查看结果。会发生什么？

嗯，这次答案是 3。这是因为模运算在执行除法后找到余数。当我们执行 13 模 5 时，我们得到商为 2（因为两个 5 可以放入 13 中）和余数为 3。请注意，可以将多个数学运算组合在一起，但要注意顺序：

```
LISTING 8:
1 a = 10
2 b = 5
3 c = 3
4 d = a + b * c
5 print(d)
```

你猜第 4 行中进行的数学运算结果是什么——存储在 'd' 变量中的内容是什么？你可能会想说 45，这很合理——毕竟，如果你把 'a' 加到 'b'，你得到 15，如果你把它乘以 'c'（3），你得到 45。但是等等！当你运行程序时，你会看到第 5 行打印出 25 而不是... 这归因于所谓的“运算符优先级”。我们不需要在这里担心它，但它基本上表示乘法运算比（或优先于）加法运算更重要。所以在第 4 行，Python 决定先执行 'b * c' 乘法运算，结果为 15，然后将其加到 'a' 中的 10 上。因此结果是 25。

要修复这个问题，并使程序更清晰，我们可以将第一个运算放在括号中，如下所示：

```
LISTING 9:
4 d = (a + b) * c
```

这使得它非常清楚——无论是对我们，还是对 Python 解释器——只有 'a' 加上 'b' 的结果才应该再乘以 'c'。所以我们得到预期的 45。
如果你想将原始数字添加到变量中，有几种方法可以做到，就像在清单 10 中：

```
LISTING 10:
1 a = 10
2 a = a + 5
3 a += 5      Does the same as line 2
4 print(a)
```

这里第 2 行和第 3 行做的是同样的事情：它们获取 'a' 的内容并向其中添加 5。（第 3 行只是第 2 行的简写版本。）所以它们本质上是在说：'a' 应该现在包含已经存储在 'a' 中的任何内容，再加上额外的 5。你可以将简写版本与其他数学运算符一起使用，例如，'a -= 5' 从存储在 'a' 中的任何内容中减去 5。

## Python 基础

### 获取输入

几乎每个有意义的程序都会涉及某种用户输入。这可能是通过键盘按键、鼠标移动或操纵杆移动。除非你只想在屏幕上画些漂亮的图片，否则你需要以某种方式让用户参与进来，所以让我们看看我们的选择。

Python 配备了各种我们可以用于显示和输入文本的指令。我们已经看到了一个，'print'，而它用于从用户那里检索信息的对应物是名为 'input' 的恰如其分的函数。

请注意，在编程术语中，这些指令的技术术语是“函数”——因为它们比简单的指令强大和多功能得多。我们已经看到，你可以将多个参数（数据片段）与 'print' 函数一起使用，例如，如清单 5 所示。（我们将在书中稍后更详细地介绍函数，包括如何创建自己的函数。）

无论如何，回到输入：假设我们想获取用户的姓名，然后使用该姓名向他或她打印一条欢迎消息。我们使用 Python 内置的 'input' 函数，如下所示：

![](img/1ce1cfa4b66d7134704755403865ddaf_26_0.png)

这里我们有 Python 函数将数据发送回给我们的第一个示例。以前，当我们使用 'print' 时，我们只是告诉它该做什么——我们不需要从它那里得到任何东西。但是在这种情况下，使用 'input'，我们实际上想要将用户输入的单词保存到某个地方。而变量正是做这件事的完美场所。

所以在清单 11 中，我们创建一个名为 username 的新文本变量，然后将 'input' 函数的结果赋值给它。这个 input 函数接受一个参数，即在提示输入之前显示的一段文本。所以我们告诉 Python 的 'input' 函数在屏幕上显示 'Enter your name'，然后 'input' 等待用户输入内容并按下 Enter 键。

之后，无论用户输入了什么都存储在 'username' 变量中，程序继续执行第 2 行。在那一行中，我们打印一段文本，后跟 'username' 变量的内容，方式与之前类似。

![](img/1ce1cfa4b66d7134704755403865ddaf_27_0.png)

### 字符串和数字

当然，你可以在代码中使用多个 'input' 函数并将结果一起打印——就像在清单 12 中，我们分别询问用户的名和姓，然后将它们一起打印。

### 清单 12：

```
1 firstname = input("Enter your first name: ")
2 lastname = input("Enter your last name: ")
3 print("Welcome", firstname, lastname)
```

值得记住的是，变量是临时存储空间，可以反复使用。随着你的程序变得更长、更复杂，你可能希望重复使用变量来节省内存。

> 提示
> 当你使用 'print' 函数，并在数据片段（参数）之间放置逗号时，Python 在屏幕上显示它们时会自动在它们之间放置一个空格——就像在清单 12 中。如果你不想要那样，请用加号（+）符号替换逗号——所以 'firstname, lastname' 变成 'firstname+lastname'。这会按原样显示数据，没有任何额外的格式。

例如，你可能有一个名为 'tmp_string'（临时字符串）的文本变量，你用它来存储输入，然后再对其做其他事情。一旦工作完成，你可以在程序的其他地方使用 'tmp_string'，而无需每次都创建新变量。这可以使你的程序更易于阅读，也意味着 Python 需要跟踪的碎片更少。

回到输入：到目前为止，我们一直在处理文本字符串，比如姓名，Python 内置的 'input' 函数在这里做得很好。但是如果我们想使用数字会怎样？你认为清单 13 的问题是什么？

### 清单 13

```
1 a = input("Enter a number: ")
2 b = input("And another: ")
3 print("The sum is", a + b)
```

这看起来应该是合理的——在第 1 行和第 2 行，我们要求用户输入数字，并分别将它们存储在 'a' 和 'b' 变量中。在第 3 行，我们使用 'print' 函数显示一条消息，以及 'a' 和 'b' 的和。但是试一下——在第一个提示处输入 10，在第二个提示处输入 20。你会看到的消息是 'The sum is 1020'。这完全不对！这里发生了什么？我们在 Python 中发现了一个 bug 吗？

嗯，不。这全是因为 Python 仍然认为我们正在处理文本字符串。当我们输入 '10' 和 '20' 时，Python 不将它们视为实际数字，而是将它们视为按键或字母序列——所以是字母 '1' 后跟字母 '0'，或者 '2' 后跟 '0'。Python 只是将字符串连接在一起——在某些情况下这很有用，但在其他情况下则不然。

为了让 Python 知道我们正在处理真实的、特定的数字，我们需要将来自


'int' 函数。而且 Python 有一个专门用于转换的函数，叫做 'int'：

```
LISTING 14:
1 first = input("Enter a number ")
2 second = input("And another ")
3 a = int(first)
4 b = int(second)
5 print("The sum is ", a + b)
```

这里我们要求用户输入两个数字，并将它们存储在 'first' 和 'second' 变量中。此时，Python 不知道（也不在乎）我们输入的数据类型——它目前只是假设一切都是文本字符串。要解决这个问题，我们使用 'int' 函数，它接受一个参数，即一个文本字符串变量，并返回（发送回）一个真正的数字。因此，在第 3 行和第 4 行，我们创建了两个名为 'a' 和 'b' 的新变量，它们分别被赋予 'first' 和 'second' 字符串变量中包含的真实数值。

> **提示**
> 
> 这个 'int' 是什么意思？它是 'integer' 的缩写，是描述整数的数学术语。整数可以是正数或负数，没有小数位，因此可以在不需要极高精度的地方使用。举个例子，年龄或日期——你不会说自己 42.3 岁，或者今天是 3 月 12.8 号。在这些情况下，整数就足够了。

所以，当你运行清单 14 中的程序时，第 3 行和第 4 行中的这两个额外的 'int' 函数负责将文本字符串转换为真正的数字。然后，在第 5 行的 'print' 函数中，我们得到的是真正的数学运算结果，而不是仅仅将两个文本字符串拼在一起。另一种常用的数字类型是浮点数。它类似于整数，但小数点后有数字——例如 3.14159。你也可以在 Python 中使用它们，但需要将第 3 行和第 4 行中的 'int' 部分改为 'float'，然后就可以使用带有小数位的数字了。

## 函数中的函数

到目前为止，我们一直是单独使用函数——'print'、'input' 和 'int'，向它们提供参数，有时会得到一些数据返回。但实际上，可以将一个函数的结果直接传入另一个函数——从而省去中间需要额外变量的麻烦。

例如，回顾一下清单 14：如果我们能立即将第 1 行和第 2 行中 'input' 函数的结果转换为数字，而不是不得不创建额外的 'a' 和 'b' 变量来存储它们，那该多好啊？没错，这当然是可能的，就像在清单 15 中那样：

```
LISTING 15:
1 a = int(input("Enter a number: "))
2 b = int(input("And another: "))
3 print("The sum is ", a + b)
```

这是我们迄今为止最复杂的程序，到处都是括号，可能看起来有点令人困惑。但为了弄清楚它的工作原理，让我们逐行分析第 1 行——并且从右到左，因为 Python 就是这样处理的。

Python 首先运行的是我们指定的文本字符串的 'input' 函数。但是，与清单 14 中直接将 'input' 的结果赋值给变量不同，我们将其直接传入另一个函数，即 'int'。

![](img/1ce1cfa4b66d7134704755403865ddaf_28_0.png)

清单 15 展示了如何将多个字符串输入转换为整数，并显示它们的和。

所以你可以看到，行末的双括号表明我们实际上将 'int' 函数包裹在了 'input' 函数之上。我们在这里同时使用了两个函数——因此行末有两个右括号。所以 'int' 处理 'input' 的结果，将文本字符串转换为整数。然后我们将这个 'int' 函数的结果存储在变量 'a' 中。我们对第 2 行中的第二个数字重复此过程，然后像往常一样在第 3 行打印总和。搞定——清单 15 中的程序比清单 14 更短、更优雅，这意味着我们不需要创建额外变量来处理字符串和数字之间的转换。将一个函数的结果传入另一个函数是 Python（以及大多数其他编程语言）中的常见做法，因此这是一项非常有用的技术。就像学习外语（人类语言）一样，起初可能需要你改变思维方式，但你很快就会习惯的。

> **提示**
> 
> 如果在尝试运行像清单 15 这样组合函数的程序时遇到错误，请确保使用了正确数量的括号。例如，如果一行中有两个左括号，那么该行中某处也应该有两个右括号。即使是经验丰富的程序员有时也会忘记用正确数量的括号结束一行，所以如果你看到错误，首先值得检查这一点！

## 为你的代码添加注释

在本书中，我们使用箭头和解释来描述代码清单中发生的情况。但是，当你编写自己的程序时，你可能希望留下自己的笔记和想法，以便以后回来时能理解你写代码时的意思。

在编程术语中，这种对程序运行没有任何影响的笔记被称为“注释”，Python 会完全忽略它们。

例如，让我们来看看清单 14 中的第 3 行：

```
a = int(first)
```

这是一段简单的代码，但让我们想象一下，我们想在这里添加一个注释，以便以后回来时提醒自己它的作用。我们使用井号（#）符号来实现，如下所示：

```
a = int(first) # Convert input to an integer
```

一旦 Python 看到井号，它就会忽略该行其余的所有文本，直到行尾。然后它像往常一样处理下一行。你可以像上面的示例那样将注释放在代码旁边；但是，如果你有更多要说的，最好将注释放在单独的行上，以描述接下来的代码。

注释不仅在你编写代码时用于记录代码，以便几个月后回来时能理解它，而且对其他人也很有用。如果你正在编写一个更大的程序，并希望与其他人分享你的 Python 代码，以获得改进或错误修复，好的注释将帮助其他人理解你在做什么。不要只描述你在做什么，还要说明你为什么要这么做！

## 挑战自己

在本书每个部分的末尾，我们都会提出几个问题，让你检查是否正确理解了所有内容。如果有疑问，只需回到相应的小节再读一遍！你会在书末的附录部分找到所有答案。

- 1. 变量名称有哪些限制？
- 2. 如果变量 'a' 是一个包含 '123' 的文本字符串，你会如何将其转换为真实数字并存储在变量 'b' 中？
- 3. 什么是浮点数？
- 4. 表达 'a = a + 5' 的简写方式是什么？
- 5. Python 如何解释 '10 + 5 * 3'？

![](img/1ce1cfa4b66d7134704755403865ddaf_30_0.png)

# 03. 改变流程

## 本节内容

- * **Python 中的条件判断** 32
  - * 我们的第一个代码块
  - * 多重比较
  - * 大于、小于、等于或不等于？

- * **更多条件语句** 35
  - * if 的替代方案：elif 和 else

- * **使用循环进行重复** 38
  - * 'while' 循环
  - * 循环中的检查与嵌套循环
  - * 无限循环与跳出
  - * For 循环

- * **挑战自己** 41

到此为止，你已经知道如何编写和运行具有各种功能的 Python 程序：在屏幕上显示文本、获取用户输入、使用变量以及执行数学运算。这些是你编程旅程中至关重要的第一步，但现在我们进入了一个新阶段：根据变量的内容来改变程序的工作方式。

这使我们能够创建比迄今为止编写的程序更加灵活的程序，那些程序仅仅是 Python 解释器遵循的一系列指令。在本节中，你将学习如何根据各种“条件”跳转到程序的不同部分，从而能够对用户输入做更有趣的事情。你还将学习如何自动重复整个指令集——让 Python 为你完成所有繁琐的工作！

## 改变流程

## Python 中的条件判断

生活充满了条件。如果天气好，我就去散步。如果我有足够的钱，我就买一台崭新的笔记本电脑。如果我学习 Python，我会尝试发展程序员的职业生涯。这些都是“条件”——某种状态或我们据此采取行动的情况。事实上，我们在日常生活中经常将多个条件组合在一起：如果天气好，我就去散步；在散步时，如果我身上有足够的钱，我就买个冰淇淋。

编程也是如此：Python（以及大多数其他语言）大量使用 'if' 指令来决定做什么。让我们在清单 16 中看看这是如何运作的：

### 清单 16：

```
a = 1
if a == 2:
    print("a is 2")
print("Program ended")
```

这个简短的程序引入了一堆新概念，所以让我们逐一了解。你已经知道第 1 行的作用：它创建一个名为 'a' 的新变量，并将数字 1 放入其中。第 2 行是空白（有关解释请参见提示框），然后在第 3 行，我们第一次遇到了 Python 的 'if' 指令。

现在，你可能已经能猜出这里发生了什么：我们检查 'a' 变量的内容是否等于数字 2。但是，为什么我们要用两个等号呢？

> **提示**
> 
> 在清单 16 中，你会注意到第 2 行是空白——那它的目的是什么？它对程序没有任何影响，只是空白以帮助分隔不同的代码部分。在 'if' 部分（以及我们稍后将看到的代码循环）周围加上空白行始终是个好主意，以保持清晰并将其与其他代码块区分开。




难道我们不能像第1行那样只用一个吗？嗯，不行。你看，**单个**等号总是表示**赋值**——将数字或文本字符串放入变量中。

如果我们在第3行使用单个等号，就不清楚我们是想执行赋值（把数字2放入'a'）还是执行比较。事实上，使用单个等号时，Python可能会想：啊，这个'if'行是在检查赋值是否有效。Python会感到不确定并显示错误消息。

## 我们的第一个代码块

因此，每当我们执行**比较**，检查左边的变量是否与右边的数字或字符串匹配时，我们总是使用**两个**等号。我们用冒号(:)字符结束'if'行，这告诉Python准备好一段新代码（又称“代码块”），只有在'if'条件为真时才会运行。

但我们要小心：为了告诉Python哪些代码属于这个特定的'if'条件，我们使用缩进——将代码稍微向右移动。这对我们来说更易读，也让Python清楚哪些代码属于哪里。所以在第4行，我们在'print'指令前加上四个空格，只有当'a'包含数字2时，这一行才会运行。

在第6行，我们有一个单独的'print'指令，但因为它没有用空格缩进，也不属于'if'的代码块，Python将始终执行它。所以试着运行程序——它只会显示第6行的文本。然后编辑第1行，使'a'一开始就包含数字2，再运行一次：这时第4行的'print'指令也会被执行。

## 缩进：制表符与空格

本书中我们使用四个空格来缩进代码，因为这是Python开发者推荐的风格。但有些程序员更喜欢使用制表符，在大多数文本编辑器中，制表符通常宽八个空格。如果你更愿意在程序中使用制表符，那也没问题，但最重要的是保持一致！不要在单个代码块中混合使用制表符和空格。

相关地，编码风格不仅在Python中，在许多其他编程语言中也是一个备受争议的问题。变量名应该使用大写字母吗？长注释应该分成多行吗？代码行多长才会变得难以处理？关于这些问题（以及其他问题）的Python官方立场，请参阅www.python.org/dev/peps/pep-0008/上的Python代码风格指南。它涵盖了我们尚未探讨的许多主题，但值得收藏以备日后参考。

## 多重比较

在前一个程序中，我们将变量与数值进行了比较，但也可以比较字符串。除此之外，我们还可以将一个'if'代码块放在另一个之中。这两个特性在清单17中都有演示：

```
LISTING 17:
1 a = 2
2 name = "Bob"
3
4 if a == 2:
5     print("a is 2")
6         if name == "Bob":
7             print("And name is Bob")
```

这是我们第一次遇到“嵌套if”——即一个'if'里面套另一个'if'。当我们运行这个程序时，Python在第4行检查'a'变量是否包含数字2。下面的所有代码都缩进了，作为一个代码块，以清楚地表明它们都属于第4行的'if'语句。

但看看第6行发生了什么：我们接着引入另一个'if'语句，它将'name'变量与字符串'Bob'进行比较。如果该条件为真，我们就打开一个属于第6行'if'的新代码块，并增加一层缩进——八个空格而不是四个。然后我们打印第7行的消息。

所以再看看这里的缩进：第6行的'if'已经是以第4行'if'开始的代码块的一部分了。所以如果'a'不包含2，Python甚至不会查看下面的缩进代码行，由于该代码后面没有内容，Python将结束程序。但是，如果'a'确实包含2，那么第6行的'if'比较将被执行——如果那也匹配，程序中的两个'print'指令都会被执行。下面是一个流程图，以澄清究竟发生了什么：

![](img/1ce1cfa4b66d7134704755403865ddaf_35_0.png)

![](img/1ce1cfa4b66d7134704755403865ddaf_35_1.png)

## 更多、更少、等于，还是不等于？

我们已经看过了'='比较运算符，用于检查两个事物是否相同，但还有其他几种选择。例如，在处理数字时，你可能不想检查变量是否包含某个数字，而是想知道它比该数字大还是小。清单18使用'>'符号来检查变量是否大于某个特定数字：

```
LISTING 18:
1 a = int(input("Enter a number: "))
2 # Greater-than operator
3 if a > 5:
4 print("a is bigger than 5")
```

这里我们要求用户输入一些内容，将字符串转换为数字，然后在第3行执行比较。在这里，我们的意思是：如果'a'变量的内容大于5，则执行以下缩进代码块。如果'a'等于或小于5，则跳过缩进代码块（程序结束）。

清单19展示了你可以在代码中执行的一些其他比较，具体含义在右侧的注释中说明。

```
LISTING 19:
1 if a < 5: # less than
2 if a > 5: # greater than or equal to
3 if a <= 5: # less than or equal to
```

所以如果你在这里执行第2行的比较，并且'a'包含5或任何更大的值，那么你在下面缩进块中添加的代码将被执行。

有时你可能不关心比较是否匹配，或者是否大于或小于——你只想知道某事是否不相等。在Python中，我们为此使用'!='（感叹号等于）运算符，如下所示：

```
LISTING 20:
1 a = int(input("Enter the number 3: "))
2 # Not-equals-to operator
3 if a != 3:
4 print("That was not 3!")
```

这里我们要求用户输入一个数字，并像往常一样将其转换为整数。然后我们进行一个测试：如果用户输入的不是3，我们就打印一条消息。但是，如果用户确实输入了3，那么第4行（以及任何其他后续缩进代码）将不会被执行。

## 改变流程

### 更多条件语句

回到清单17，我们将一个'if'语句嵌套在另一个之中，以检查两个条件是否都为真。但想象一下，你想检查更多条件——也许是三四个，甚至更多。如果你继续将它们相互嵌套，你将需要大量的缩进，代码可能会开始看起来有点奇怪。

幸运的是，有一种更优雅的方法来做到这一点，即在条件语句中使用'and'和'or'运算符。例如，这里是清单17的一个变体，我们使用策略性放置的'and'来连接两个比较：

```
LISTING 21:

a = 2
name = 'Bob'

if a == 2 and name == 'Bob':
    print('A is 2')
    print('And name is Bob')
```

在这个例子中，我们在第4行一起执行两个比较：只有当'a'包含2 **且** 'name'包含'Bob'时，Python才会执行下面的缩进代码。而且因为这一切都在一个'if'操作中完成，我们不需要进行带有多层缩进的单独检查。这要整洁得多，不是吗？

现在，这里的'and'有一个对应词，它的名字是'or'。看看清单22，看看你能不能猜出会发生什么：

```
LISTING 22:

a = 9000
name = 'Bob'

if a == 2 or name == 'Bob':
    print('A is 2')
    print('Or name is Bob')
```

在这里，我们将'a'设置为包含9000，所以它肯定不会匹配第4行的'a == 2'比较。但是，在第4行我们这次使用了'or'——所以Python只关心**其中一个**比较是否为真。因为'name'包含'Bob'，两个比较中有一个是正确的，因此下面的缩进代码块会被执行。

## if的替代方案：elif和else

合并多个'if'操作的另一种方法是使用'elif'，它是'else if'的缩写。基本上意思是：如果第一个'if'操作没有成功，那就尝试另一个'if'。举例来说，假设我们有一个处理体育锦标赛分数并相应给出等级的程序。如果一名球员得到50分或更多，他/她将获得A等级。40–49分是B等级，低于此的是C等级。

可以通过一系列'if'语句来做到这一点，就像我们之前探讨的那样，要么将它们嵌套，要么使用各种'and'和'or'运算符。但使用组合的'if'

### 链接和组织比较

在清单21和22中，我们一起执行了两个比较，但你可以添加任意数量的'and'和'or'运算符。事实上，你可以通过使用括号将一些比较组合在一起，来构建相当强大的比较操作。例如：

```
if (a == 1 and b == 2) or (x == 5 and y == 4):
```

在这种情况下，我们将'a'和'b'的比较捆绑为一个，将'x'和'y'的比较捆绑为另一个。因此，Python将其缩减为两个操作：'a'和'b'是否分别包含1和2，或者'x'和'y'是否分别是3和4。

所以如果你将'a'和'b'改为其他内容，但保持'x'和'y'为3和4，比较仍然为真。反之，如果你保持'a'和'b'包含1和2，但更改'x'和'y'，比较也将为真。




with 'elif' leads to a really clean and understandable program, like in Listing 23:

### 清单 23:

```
score = int(input("Enter score: "))
if score >= 50:
    grade = "A"
elif score >= 40:
    grade = "B"
else:
    grade = "C"
print("Your grade", grade)
```

在从用户那里获取分数后，程序在第 3 行首先要做的就是检查分数是否等于或大于 50。如果是这种情况，我们将字母 'A' 赋值给一个新的 'grade' 变量，整个 'if' 操作即告结束。Python 不会理会这段代码中任何其他 'elif' 或 'else' 操作——它只是跳到下一条与 'if' 无关的代码，即第 10 行。

However, if the score is not equal to or greater than 50 on line 3, we present Python with another 'if' on line 5, as

![](img/1ce1cfa4b66d7134704755403865ddaf_37_0.png)

an alternative. This 'elif' instruction says: OK, the previous 'if' comparison on line 3 didn't work, so we know that the score isn't 50 or above. But it is at least 40? If so, assign the letter 'B' to the 'grade' variable, and skip the 'else' section below – jump ahead to line 10.

然而，如果第 3 行的分数不等于或大于 50，我们在第 5 行向 Python 提供另一个 'if'，作为

![](img/1ce1cfa4b66d7134704755403865ddaf_37_0.png)

一种替代方案。这个 'elif' 指令表示：好的，第 3 行之前的 'if' 比较不成立，所以我们知道分数不是 50 或以上。但它至少是 40 吗？如果是，将字母 'B' 赋值给 'grade' 变量，并跳过下面的 'else' 部分——直接跳到第 10 行。

Now, if the 'elif' on line 5 doesn't match 'either', we provide a default grade in line 7, using 'else'. When put at the end of 'if' and 'elif' operations, this 'else' simply means: perform the following indented code if 'none' of the previous conditions matched. So this 'else' code will only be executed if the score is less than 40. This flowchart clarifies exactly what happens:

![](img/1ce1cfa4b66d7134704755403865ddaf_37_1.png)

现在，如果第 5 行的 'elif' 也不匹配，我们在第 7 行使用 'else' 提供一个默认等级。当放在 'if' 和 'elif' 操作末尾时，这个 'else' 简单表示：如果 'none' 之前的条件都不匹配，则执行以下缩进代码。因此，只有当分数小于 40 时，这个 'else' 代码才会执行。这个流程图准确地说明了发生了什么：

![](img/1ce1cfa4b66d7134704755403865ddaf_37_1.png)

Note that the 'elif' on line 5 only gets executed by the Python interpreter if the previous 'if' on line 3 doesn't match. But what happens if we use a plain 'if' on line 5 instead of 'elif'? Well, it would always be executed – regardless of what happens before, because it starts a new 'if' block. So if the score was 80, then both 'if' operations on lines 3 and 5 would match, and the grade would end up being 'B' as that's the most recent 'if' statement. But by using 'elif' instead, we make sure that the minimum of 50 for 'A' have already been tested for, so by line 5's 'elif' we know the score is definitely 49 or smaller.

请注意，只有当第 3 行之前的 'if' 不匹配时，Python 解释器才会执行第 5 行的 'elif'。但是，如果我们在第 5 行使用普通的 'if' 而不是 'elif'，会发生什么呢？嗯，它将始终被执行——无论之前发生什么，因为它启动了一个新的 'if' 块。所以如果分数是 80，那么第 3 行和第 5 行的两个 'if' 操作都会匹配，最终等级将是 'B'，因为那是最近的 'if' 语句。但通过使用 'elif' 代替，我们确保 'A' 的最小值 50 已经经过测试，因此在第 5 行的 'elif' 中，我们知道分数肯定是 49 或更小。

## 不区分大小写的文本比较

Earlier in this section we performed a few comparisons of text strings – such as in line 6 of Listing 17. But one thing we didn't check for is the case, i.e. whether or not upper- or lower-case characters have been entered. If we change line 2 so that 'Bob' becomes 'bob' all lower case, then it won't match the comparison on line 6, and line 7 won't be executed. Python is very picky about case in situations like this, so we have to be careful.

在本节前面，我们进行了几次文本字符串比较——例如清单 17 的第 6 行。但我们没有检查的一件事是大小写，即是否输入了大写或小写字符。如果我们将第 2 行更改，使 'Bob' 变成全小写的 'bob'，那么它将不匹配第 6 行的比较，第 7 行也不会执行。Python 在此类情况下对大小写非常严格，所以我们必须小心。

However, there's a solution. During the 'if' comparison, we can use a lower-case version of the 'name' variable and compare that with the lower-case 'bob' string, like so:

```
if name.lower() == "bob":
```

不过，有一个解决方案。在 'if' 比较期间，我们可以使用 'name' 变量的小写版本，并将其与小写的 'bob' 字符串进行比较，如下所示：

```
if name.lower() == "bob":
```

This 'lower()' bit that we add on to the 'name' variable is called a method, and we'll explore methods later in the book. But for now, just be aware that it temporarily generates a lower-case string based on the contents of 'name' for comparison (without changing the contents of the variable permanently!).

我们添加到 'name' 变量上的这个 'lower()' 部分称为方法，我们将在本书后面探讨方法。但目前，只需意识到它会根据 'name' 的内容临时生成一个小写字符串用于比较（而不会永久更改变量的内容！）。

So whether the user entered 'Bob', 'BOB' or 'Bob', for the sake of this 'if' comparison the user has entered 'bob'. This gives us something easy to check against – an all-lower-case string – so that we don't have to perform separate checks for every combination of 'Bob', 'bOb' etc.

![](img/1ce1cfa4b66d7134704755403865ddaf_38_0.png)

所以无论用户输入了 'Bob'、'BOB' 还是 'Bob'，就这个 'if' 比较而言，用户输入的都是 'bob'。这给了我们一个易于检查的对象——一个全小写字符串——因此我们不必为 'Bob'、'bOb' 等每种组合进行单独检查。

![](img/1ce1cfa4b66d7134704755403865ddaf_38_0.png)

## 改变流程

### 使用循环进行重复

One thing computers do especially well is repeating a sequence of instructions. Again and again and again. It's not just about speed – although processors do many calculations orders of magnitude faster than our grey matter can – but the main benefit is that computers can't get bored. No matter how trivial the job is, and no matter how many times you tell the computer to repeat it, the job gets done. The computer doesn't lose interest and decide to tackle a different task (well, not at the moment – let's see how artificial intelligence develops over the next few years...). If we want to repeat an instruction in Python, or indeed a big bunch of instructions, there are various commands and tools at our disposal. Some of these simply repeat the instructions until a certain condition is met; others perform more intricate operations, changing variables with each iteration of the process. Every time a bunch of instructions is repeated, we call this a 'loop' – you'll see exactly why we use this term in a moment...

计算机特别擅长的一件事是重复一系列指令。一次又一次，反复重复。这不仅仅是关于速度——尽管处理器执行许多计算的速度比我们的灰质快几个数量级——但主要好处是计算机不会感到无聊。无论工作多么琐碎，无论你告诉计算机重复多少次，工作都会完成。计算机不会失去兴趣并决定去处理不同的任务（好吧，目前还不会——让我们看看未来几年人工智能如何发展……）。如果我们想在 Python 中重复一条指令，或者确实是一大堆指令，我们可以使用各种命令和工具。其中一些只是简单地重复指令，直到满足某个条件；另一些则执行更复杂的操作，在每次迭代中更改变量。每次重复一组指令时，我们称之为 'loop'——你马上就会明白我们为什么使用这个术语……

### The 'while' loop

Of the simplest ways to repeat a set of instructions is to use a 'while' instruction, followed by an indented code block. For instance, let's say we want to display the numbers 1 to 10 on the screen. We could do this using 10 separate 'print' instructions – but that would be rather wasteful. Thanks to 'while', we can do the job in a smaller chunk of code, as you can see in Listing 24:

### 'while' 循环

重复一组指令的最简单方法之一是使用 'while' 指令，后跟一个缩进的代码块。例如，假设我们想在屏幕上显示 1 到 10 的数字。我们可以使用 10 条单独的 'print' 指令来做到这一点——但那会相当浪费。多亏了 'while'，我们可以用更少的代码完成这项工作，如清单 24 所示：

### 清单 24:

```
a = 1

while a <= 10:
    print("a is", a)
    a += 1
```

In this code, we create a variable called 'a' and set its value to 1. Then, on line 3, we start a new loop. This line of code says: while the contents of 'a' are less than or

![](img/1ce1cfa4b66d7134704755403865ddaf_39_0.png)

equal to 10! Consequently, we print the contents of 'a' to the screen in line 4, and then add 1 to 'a' in line 5.

在这段代码中，我们创建一个名为 'a' 的变量并将其值设为 1。然后，在第 3 行，我们启动一个新循环。这行代码表示：当 'a' 的内容小于或

![](img/1ce1cfa4b66d7134704755403865ddaf_39_0.png)

等于 10 时！因此，我们在第 4 行将 'a' 的内容打印到屏幕上，然后在第 5 行给 'a' 加 1。

But what happens at the end of this indented code block? Well, Python jumps (or 'loops') back to line 3, to perform the check again. This time 'a' contains 2, but it's still way less than 10 so Python executes the code block once more, and loops back to the top. Indeed, it keeps doing this until 'a' is 11, at which point the condition in the 'while' instruction on line 3 doesn't match, so the code block doesn't get executed. And as there's nothing after the code block, that's the end of the program. So we have the numbers 1 to 10 on the screen as intended.

但是，这个缩进代码块结束时会发生什么呢？嗯，Python 会跳回（或“循环”）到第 3 行，再次执行检查。这次 'a' 包含 2，但它仍然远小于 10，因此 Python 再次执行代码块，并循环回到顶部。事实上，它会一直这样做，直到 'a' 为 11，此时第 3 行 'while' 指令中的条件不匹配，因此代码块不会执行。由于代码块后面没有内容，程序就结束了。这样，我们就得到了屏幕上预期的 1 到 10 的数字。

Here's a flowchart depicting exactly what happens:

![](img/1ce1cfa4b66d7134704755403865ddaf_39_1.png)

下面是一个准确描述发生情况的流程图：

![](img/1ce1cfa4b66d7134704755403865ddaf_39_1.png)

> When starting a 'while' loop you can use many other comparisons, such as those in Listings 19 and 20. For instance, we could change Listing 24's 'while' line from 'while "a" is less than or equal to 10' to an alternative: 'while "a" is not 11'. For this we'd put 'while a != 11' on line 3, and the program will still output the same results, terminating the loop as soon as 'a' contains 11.

> 启动 'while' 循环时，可以使用许多其他比较，例如清单 19 和 20 中的比较。例如，我们可以将清单 24 的 'while' 行从 'while "a" is less than or equal to 10' 更改为替代方案：'while "a" is not 11'。为此，我们在第 3 行放置 'while a != 11'，程序仍将输出相同的结果，并在 'a' 包含 11 时立即终止循环。

```
C:\Users\mike\Desktop\codingmanual>python listing26.py
Enter 'q' to quit: a
Enter 'q' to quit: c
Enter 'q' to quit: help!
Enter 'q' to quit: 1234567
Enter 'q' to quit: Hmm...
Enter 'q' to quit: q
C:\Users\mike\Desktop\codingmanual>
```

### Checks and loops within loops

### 循环中的检查和循环

It's possible to put multiple 'while' loops inside each other, or add 'if' checks, or indeed any other Python code. Let's modify Listing 24 so that we only display even numbers. What's the best way to do that? One solution is to use the modulo operation to perform a division and get a remainder. If we divide 'a' by 2, and there's no remainder, then clearly 'a' contains an even number. So our new code is in Listing 25:

可以将多个 'while' 循环相互嵌套，或添加 'if' 检查，或者确实是任何其他 Python 代码。让我们修改清单 24，使其仅显示偶数。做到这一点的最佳方法是什么？一个解决方案是使用模运算来执行除法并获取余数。如果我们将 'a' 除以 2，且没有余数，那么显然 'a' 包含一个偶数。因此，我们的新代码在清单 25 中：

### 清单 25:

```
1 a = 1
2
3 while a <= 10:
4     if a % 2 == 0:
5         print("a is", a)
6
7     a += 1
```

Line 4 does all the magic here: we divide the current contents of the 'a' variable by 2, and if there's no remainder (i.e. it's zero) then we know 'a' is an even number. This program prints 2, 4, 6, 8 and 10 to the screen.

第 4 行在这里完成了所有神奇的操作：我们将 'a' 变量的当前内容除以 2，如果没有余数（即为零），那么我们知道 'a' 是偶数。该程序将 2、4、6、8 和 10 打印到屏幕上。

> In Listing 25, we've left line 6 blank for readability, to show that line 7 has nothing to do with the 'if' code beforehand. But because line 7 is still indented with four spaces, Python knows that it's definitely part of the overall 'while' loop.

> 在清单 25 中，我们留空第 6 行以提高可读性，以表明第 7 行与之前的 'if' 代码无关。但是，由于第 7 行仍然缩进了四个空格，Python 知道它肯定是整个 'while' 循环的一部分。

### Infinite loops and breaking out

### 无限循环和跳出

Sometimes you may want to create a loop that carries on being executed forever, until you explicitly tell it to stop. We can use 'while' for this, giving it a condition that is always true. And to break out of the 'while' loop, we can use the aptly named 'break' instruction, like in Listing 26:

有时你可能希望创建一个一直执行的循环，直到你明确告诉它停止。我们可以为此使用 'while'，给它一个始终为真的条件。要跳出 'while' 循环，我们可以使用名副其实的 'break' 指令，如清单 26 所示：

### 清单 26:

```
1 while 1:
2     a = input("Enter 'q' to quit: ")
3
4     if a == "q":
5         break
```

Try running this program – it will keep prompting you to enter a letter, and only stop when you enter 'q'. But what's going on with the odd 'while 1' in line 1? Imagine it as 'while 1 == 1' – so because 1 is always 1, regardless of what happens in the program, the loop is always executed (an 'infinite loop'). The only thing that can stop it is a 'break' command, as we use in line 5.

试着运行这个程序——它会不断提示你输入一个字母，只有在你输入 'q' 时才会停止。但是，第 1 行中奇怪的 'while 1' 是怎么回事呢？把它想象成 'while 1 == 1'——因此，因为 1 始终等于 1，无论程序中发生什么，循环都会始终执行（一个“无限循环”）。唯一能停止它的是 'break' 命令，就像我们在第 5 行使用的那样。

### For loops

### 'for' 循环

Another type of loop is called 'for' and works with a series of numbers or text strings. For each number or string, 'for' executes the loop and when there are no more numbers or strings left, the loop ends. To make this work, we need to create a special type of variable that contains a Python 'list' – a collection of pieces of data – like in Listing 27:

另一种循环称为 'for'，它与一系列数字或文本字符串一起使用。对于每个数字或字符串，'for' 执行循环，当没有更多数字或字符串时，循环结束。要使其工作，我们需要创建一种特殊的变量，其中包含 Python 'list' —— 一组数据片段 —— 如清单 27 所示：



### 清单 27:

```
A Python list (denoted by square brackets)
1 mylist = [1, 10, 100, 500]
2 List item (or element)
3 for a in mylist:
4 print("a is", a)
```

我们将在本书后面更详细地介绍列表，但这里简要概述在'for'循环中使用它们。这里我们创建一个包含四个项目（有时也称为'元素'）的新列表：数字1、10、100和500。要告诉Python这些项目属于一个列表，我们在它们周围加上方括号，并用逗号分隔。

接下来，在第3行，我们设置一个新的'for'循环。这会创建一个名为'a'的新变量，Python会对列表中的每个项目执行循环，每次都将项目复制到'a'中。因此，在循环的第一次迭代中，'a'包含1。在下一次中，'a'包含10，再下一次是100，在最后一次迭代中是500。你可以更改第1行中'mylist'的内容来添加或删除数字，这将改变循环执行的次数。

如你所见，'for'循环比'while'循环更具灵活性：你不再只是固定次数地执行操作，而是可以处理特定的数字。如果你有多个相互对应的列表（就像电子表格中一样），这尤其有用：你可能有一个包含100个姓名的列表（列表也可以包含文本字符串）和一个包含100个分数的列表。然后你可以遍历这些列表来相应地生成成绩。

![](img/1ce1cfa4b66d7134704755403865ddaf_41_0.png)

## 另一种循环选项：范围

你已经看到，'for'循环可以处理现有的数据列表。但是，如果你手头没有任何数据，但仍想基于一系列数字执行循环，该怎么办呢？这时Python的'range'函数就非常有用了。本质上，'range'允许你即时创建一个数字列表——并且你可以直接在'for'循环中使用该列表。请参考清单28，我们就在那里这样做：

### 清单 28:

```
1 for a in range(1, 11):
2 print("a is", a)
```

这与清单24中的工作完全相同——在屏幕上显示1到10的数字——但方式更简洁、更优雅。使用'range'函数时，我们提供两个参数：起始数字，以及循环应结束的数字加1。在该循环的每次迭代中，'a'变量都会获得一个新值——从1开始，到10结束。一旦'a'包含11，循环就结束。

当你对'range'使用两个参数时，变量的内容在每次循环中都会递增——因此在这种情况下，每次循环都会增加1。但是，如果你指定第三个参数，则用于定义每次循环的增量大小（每次应添加多少）。你觉得清单29有什么作用？

### 清单 29:

```
1 for a in range(1, 11, 3):
2 print("a is", a)
3
4 for b in range(0, 10, -1):
5 print("b is", b)
```

在第一个'for'循环中，我们告诉Python在每次循环后向'a'变量添加3——因此它显示数字1、4、7和10。在第二个'for'循环中，我们从10开始范围，以0结束，每次对'b'变量使用-1增量。因此，它按降序显示数字10到1。乍一看可能有点奇怪，但尝试使用不同的数字进行实验，看看你会得到什么结果。

![](img/1ce1cfa4b66d7134704755403865ddaf_42_0.png)

## 挑战自己

1. 要将变量与数字进行比较，哪个是正确的：'if a == 2' 还是 'if a = 2'？
2. 在Python中，缩进应该使用制表符还是空格？
3. 'if a <= 5'是什么意思？
4. 要对字符串变量名进行不区分大小写的比较，应该在其后附加什么？
5. 可以使用什么指令来跳出无限循环？

# 04. 使用函数节省时间

## 本节内容

- 创建简单函数 ... 44
  - 多个函数和循环
- 传递参数 ... 47
  - 变量和多个参数
  - 获取返回数据
- 变量作用域 ... 50
  - 局部 vs 全局
- 内置函数趣味 ... 51
  - exec – 在程序中运行程序
  - chr – 显示花哨字符
  - len – 获取字符串长度
  - pow 和 round – 额外数学函数
- 挑战自己 ... 53

当我们深入第4节时，你的Python技能开始变得相当娴熟。你现在能够编写处理不同类型数据的程序——无论是内置在程序中的数据，还是通过'input'从用户提供的数据——然后使用'if'操作相应地对数据采取行动。此外，你可以通过循环以各种方式重复操作。目前为止一切都好，但现在是时候探索编程的另一个基础，也是大多数主要语言都适用的基础：函数。

在开始处理较大项目时，编程中的模块化至关重要，而函数可以帮助你实现这种模块化。这样一来，你的程序不再是一个巨大的指令列表，中间夹杂着偶尔的'if'、'while'和'for'来改变流程，而是可以将程序的功能拆分为独立的片段，这些片段可以半独立地运行。例如，如果你正在处理一个用于活动报名的程序，你可能希望分离出处理屏幕显示的代码片段、读写驱动器数据的代码片段，等等。

通过将这些任务划分为称为函数的独立、大多自包含的代码块，你可以分别处理它们，鼓励他人处理它们（而无需了解程序其余部分的工作原理），甚至可以在其他程序中重复使用你创建的函数。这就是模块化的全部含义——在编码中这是一个真正的节省时间的方法。我们已经使用过一些Python内置函数，如'print'和'input'，那么让我们来看看如何从头开始创建新函数。

## 使用函数节省时间

### 创建简单函数

理解函数工作原理的最佳方法是看一个实际示例。像往常一样，在文本编辑器中将清单30中的代码输入到'test.py'，然后运行它：

```
LISTING 30:
1 def say_hello():
2     print("Hello")
3
4 say_hello()
```

为了创建可在程序中使用的函数，我们首先需要定义它——因此第1行开头有'def'。这告诉Python：让我们创建一个新函数，并给它命名，在这里是'say_hello'。我们还在名称后面加上开闭括号，原因我们稍后会说明。最后，我们以冒号(:)结束该行，这表示一个缩进代码块的开始，就像我们之前看到的'if'操作和'while'循环一样。

然后函数的代码就开始了！在我们的例子中，我们只是在屏幕上显示一条简单的消息。与所有代码块一样，缩进在这里至关重要：函数的代码必须至少有一级缩进（即四个空格），以将其与其余代码区分开。当然，如果你随后决定在函数中添加'if'操作和循环，你需要相应地添加更多缩进级别。我们的'say_hello'函数显然在第2行结束，因为其后的代码没有缩进。

这里需要非常注意的是，当我们运行这个程序时，Python不会自动执行函数。我们在第1行和第2行所做的只是定义它——即让Python知道它的存在。就Python而言，我们定义了这个函数以供日后使用，但我们可能根本不会使用它。如果这个特定的程序在第2行结束，并且你运行它，则不会发生任何事情。

因此，在第4行，我们执行——或'调用'——我们的函数，以便Python处理它。我们只需放置函数名称及其括号。当Python读取第4行时，它会想：好了，是时候执行先前定义的'say_hello'了。

```
C:\Users\mike\Desktop\codingmanual>python listing30.py
Hello!
C:\Users\mike\Desktop\codingmanual>
```

> **提示**
> 你可以给函数起什么名字？规则与变量非常相似：不能以数字开头，不能包含标点符号，且不应与现有的Python关键字或函数同名。（所以如果你尝试定义一个名为'print'的函数，会遇到很多问题！）最好使用描述性的函数名，单词之间用下划线分隔。例如，获取用户姓名的函数可以称为'get_users_name'。

一旦'say_hello'在第2行结束，Python就会跳回主代码，从第5行开始，但由于我们的代码中不存在第5行，程序就会简单地终止。

### 多个函数和循环

你可以定义任意数量的函数（好吧，直到你的计算机内存耗尽！），并随意调用它们任意次数。在清单31中，我们创建两个函数，在第二个函数中添加一个循环以演示多级缩进，然后进行三次函数调用：

### 清单 31:

```
def say_hello():
    print("Hello!")

def count_to_10():
    for a in range(1, 11):
        print(a)

say_hello()
count_to_10()
say_hello()
```

你已经从本书的前面部分了解了这两个函数内部代码的作用，所以让我们直接跳到第8行，即第一个非函数行——Python正是从这里开始运行程序。我们首先调用'say_hello'，然后调用'count_to_10'，最后再次调用'say_hello'。

结果是屏幕上先显示'Hello!'，然后是1到10的数字，最后再显示一次'Hello!'。

你可能会想：既然函数不会立即执行，为什么它们必须放在顶部？为什么不把主代码放在顶部，然后把函数放在后面呢？嗯，从Python解释器的角度来思考：如果你把主代码放在顶部，程序以对'say_hello'的调用开始，那么Python以前从未见过这个函数。它在哪里？它是Python内置函数吗？它是否在这个代码文件的其他地方，或者是另一个文件？

但是，通过将函数定义放在文件顶部，Python会立即意识到它们，并记住它们的位置以供日后使用。当你在主代码中调用函数时，Python会立即知道在哪里找到该函数——而无需进行搜索。

```
C:\Users\mike\Desktop\codingmanual>python listing31.py
Hello!
1
2
3
4
5
6
7
8
9
10
Hello!
C:\Users\mike\Desktop\codingmanual>
```




## 当一个函数调用另一个函数时

一个函数调用另一个函数不仅是可能的，而且对于我们在本节开头描述的模块化程序设计来说，是非常鼓励的。当然，当你有一个函数调用另一个函数，而那个函数又可能调用另一个函数时，你可以帮助密切关注程序流程。你常常会发现自己离主代码很远——这会使得识别和修复问题变得棘手！

不管怎样，让我们看看实际操作。将清单 51 中的第 1 行和第 2 行改为：

```python
def say_hello():
    count_to_10()
```

再次运行清单 31，你会看到 1 到 10 的成员列表在屏幕上出现三次。我们的'say hello'函数除了调用'count_to_10'之外什么也不做——将代码执行权交给另一个函数。请注意，当'count_to_10'完成时，它会将控制权交回调用它的代码片段。所以当'count_to_10'从'say hello'内部被调用时，当前者完成后，执行会跳回后者。并且因为我们在'say hello'内部不做其他事情，执行随后会跳回主代码（第 9 行）。

你还需要注意的一点是无限递归。如果你在函数内部调用它自身，Python 会不高兴：

```python
def say_hello():
    say_hello()
```

在这种情况下，Python 会尝试执行'say hello'若干次，然后愤怒地放弃并报出类似'RecursionError: maximum recursion depth exceeded'的错误。为什么会这样？这与内存有关：每次你的程序调用'say hello'时，Python 都需要记住函数结束后应该返回哪里。

因为我们不断在函数内部调用同一个函数，每次运行时都需要记住一条新信息，你的电脑最终会内存耗尽！因此 Python 会报错。（请注意，在某些罕见情况下，在函数内部调用自身是有用的，但仅限于非常高级的代码——我们不需要这样做。）

![](img/1ce1cfa4b66d7134704755403865ddaf_47_0.png)

## 使用函数节省时间

### 传递参数

到目前为止，我们的函数相当基础：它们只做一件事，无论如何和何时调用，都做同一件事。这对许多函数来说没问题，但如果你能影响它们的行为，岂不是更有用吗？如果你能发送（或“传递”）数据给它们，让它们处理数据并相应地行动，岂不是太好了？多亏了参数，以及我们之前在函数定义中使用的括号，这完全是可能的。

在清单 32 中，我们有第一个函数示例，它以参数形式从调用代码接收一些数据：

### 清单 32:

```python
def do_greeting(name):
    print("Hello", name)

do_greeting("Bob")
```

这里我们定义了一个名为'do_greeting'的函数，它接受一个参数——即来自调用函数的代码的一段数据。因为我们不知道调用代码会发送什么，所以我们在这里创建了一个名为'name'的新变量，并将其放入括号中。这基本上告诉 Python：每当主代码调用这个

> **提示**
> 我们鼓励你尝试并修改本书中所有代码清单，看看会发生什么，但有个快速提示！当你玩弄清单 32 中的代码时，你可能会想在函数外部使用'do_greeting'中'name'变量的内容，例如在第 4 行之后。但你会收到一条错误消息。这是因为'name'仅在函数内部可访问——我们稍后会解释...

'do_greeting'函数，将发送给它的任何内容放入'name'变量中。

然后，在第 2 行，我们只是打印一条问候语以及变量的内容，就像本书前面看到的那样。现在看第 4 行：这里是我们调用'do_greeting'函数的地方，但与之前的清单中只是空括号不同，这次我们放置了一个发送给函数的文本字符串。

所以当 Python 处理这个程序时，它的思考过程是这样的：“好的，有一个名为'do_greeting'的函数，它接受一段数据，我应该将其放入'name'变量中，然后打印出来。但是程序实际上从哪里开始？啊，在第 4 行，函数外部的第一段代码。程序希望我运行'do_greeting'函数，并将文本'Bob'发送给它。所以我将运行'do_greeting'，并将'Bob'放入'name'变量中。”

### 变量和多个参数

除了发送直接数据，例如清单 32 中的'Bob'文本字符串，我们还可以发送变量的内容。清单 33 显示了一个示例：

### 清单 33:

```python
def do_greeting(name):
    print("Hello", name)

myname = input("Enter your name: ")
do_greeting(myname)
```

在这种情况下，我们使用 Python 内置的'input'函数将用户的名字存入名为'myname'的变量。在第 5 行，我们将该变量的内容发送给'do_greeting'函数。因此，用户在第 4 行输入的任何内容最终都会存储在'do_greeting'的'name'变量中。

当函数处理多个数据片段时，它们会变得特别强大。到目前为止，我们的函数只有一个参数——定义中括号内的一个变量——但我们可以添加更多。请看清单 34，它使用一个接受两个数据片段而不是一个的函数：

### 清单 34:

```python
def add_numbers(x, y):
    print("Sum is:", x + y)

a = int(input("Enter a number: "))
b = int(input("And another: "))

add_numbers(a, b)
```

```
C:\Users\mike\Desktop\codingmanual>python listing34.py
Enter a number: 1
And another: 5
Sum is 6

C:\Users\mike\Desktop\codingmanual>python listing34.py
Enter a number: 50
And another: 200
Sum is 250

C:\Users\mike\Desktop\codingmanual>
```

可以将多个数据片段发送给函数，如清单 34 所示，我们传递了两个整数：

这里第 1 行的函数定义告诉 Python，'add_numbers'应该期望接收**两**个信息片段，并将其存储在新的'x'和'y'变量中。这个函数做了一件微不足道的工作——只是将数字相加并打印结果——但它演示了如何接收和处理多个参数。

所以在第 4 行和第 5 行，我们从用户那里获取两个数字并将其存储在变量'a'和'b'中，然后在第 7 行，我们使用'a'和'b'的内容调用之前定义的'add_numbers'函数。当 Python 运行'add_numbers'时，'a'的内容被放入'x'，'b'的内容被放入'y'。

### 备用方案：默认参数

这是一个有用的技巧：当你定义一个新函数，并将其接收的数据指定给一个变量时，如果调用程序没有显式指定，你可以为该数据设置默认值。理解这一点的最佳方法是查看清单 35：

### 清单 35:

```python
def do_greeting(name = "Unknown user"):
    print("Hello", name)

do_greeting("Bob")
do_greeting()
```

这与我们之前看到的清单 32 非常相似，但我们对函数定义参数部分中的'name'变量进行了详细说明。这里我们告诉 Python，将发送给'do_greeting'的任何内容放入'name'变量中，但如果没有发送任何内容，则将字符串'Unknown user'放入'name'变量中。

所以当主代码执行从第 4 行开始时，我们的'do_greeting'函数按计划输出'Hello Bob'。但是在第 5 行，我们并没有显式地向'do_greeting'提供一个文本字符串，括号里什么都没有。所以当 Python 这次运行'do_greeting'时，函数发现调用代码没有提供参数，而是将'Unknown user'放入'name'变量中。

但这有什么用处呢？有几个好处：如果你编写的函数大部分时间处理默认值，只偶尔需要自定义数据发送给它，你可以设置这样的函数，调用代码会更简洁整洁。（也就是说，大多数对函数的调用不需要大量参数。）请注意，你可以为多个参数指定默认值——无论它们是文本字符串还是数字。

或者，在调试大型程序时，默认值也很有用。即使调用程序忘记提供数据，它们也可以允许函数运行（或至少尝试运行！）。当多人共同开发一个程序，且一名程序员调用另一名程序员编写的函数，而后者可能忘记了确切需要传递哪些参数时，这尤其有用。




## 取回数据

到目前为止，我们的程序只向函数发送数据，并不期望任何返回值。如果你只是想像代码清单中那样在屏幕上显示某些内容，这很合理；但如果你希望函数进行一些处理并将信息交还给主程序，而不显示任何内容，该怎么办？这种技术称为“返回”数据——也就是说，当函数发送回一个“返回值”时。

例如，在清单 34 中，我们的‘add_numbers’函数接受两个参数（数字变量），将它们相加，并在屏幕上显示结果。现在让我们对其进行微调，使其不再自行打印任何内容，而是将结果发送回主程序中的调用代码。

#### 清单 36:

```python
def add_numbers(x, y):
    z = x + y
    return z

a = int(input("Enter a number: "))
b = int(input("And another: "))
c = add_numbers(a, b)
print("Sum is: ", c)
```

在这里，我们修改了‘add_numbers’函数，并引入了一个新变量：‘z’。我们将‘x’和‘y’的和——即发送到函数的两个数字——放入这个‘z’变量中。然后在第 3 行执行“魔法”：我们告诉 Python 将‘z’的内容发送回调用此函数的代码部分。这就是前面提到的“返回值”——因此有‘return’指令。

但我们如何存储从函数发送回的数据呢？看第 8 行：这次我们不仅用函数需要的两个参数调用‘add_numbers’函数，还通过等号 (=) 将结果赋值给一个新的‘c’变量。因此，Python 从右到左处理第 8 行：它运行‘add_numbers’，当该函数完成并通过‘return’指令发送回一个数字时，Python 将该数字放入‘c’中。

函数可以返回数值，就像我们在清单 36 中看到的那样，但你也可以使用文本——选择权完全在你，完全取决于你的程序需求。事实上，函数也可以发送

> 我们在第 36 清单第 8 行使用的技术实际上对我们来说并不完全陌生——我们在清单 11 中首次遇到它，当时是从用户那里获取输入。在这两种情况下，等号 (=) 起着相同的作用；在清单 11 中，我们只是从 Python 内置的‘input’函数获取文本字符串返回值。因此，无论是从我们自己的函数还是 Python 自带的函数获取数据，技术都是相同的。

回多个数据片段（例如，多个数字或文本字符串），但我们将在处理 Python 高级数据类型时再探讨这一点。

无论如何，现在你可以真正开始欣赏函数的强大和灵活了。你正在学习编程的基本构建块，当你开始编写更长的程序时，可以创建函数来执行特定任务。例如，你可能正在处理一些需要定期执行一组复杂数学运算的代码。将所有内容放入函数中，你可以在需要时随时调用它，同时将其与主代码分开。更棒的是，你将来还可以在不同的编程项目中使用该函数。

![](img/1ce1cfa4b66d7134704755403865ddaf_50_0.png)

清单 36 与清单 34 非常相似，但这次我们的函数会发送一个返回值供主代码打印。

## 使用函数节省时间

### 变量作用域

之前我们讨论过模块化的重要性，其中代码片段（例如函数）相互隔离，可以移动和更改而不影响程序的其余部分，并且可以像我们刚才提到的那样复制到其他程序中。但要真正使函数模块化，它需要确保不会意外覆盖其他地方的数据。

回顾一下清单 36：为了清晰起见，我们在‘add_numbers’函数和主代码中使用不同的变量。如果我们尝试重用变量会发生什么？当你运行清单 37 时，猜猜会发生什么：

### 清单 37:

```python
def update_x():
    # Local 'x' variable
    x = 9000

### Global 'x' variable
x = 1

print(x)
update_x()
print(x)
```

这个程序看起来足够简单：当第 4 行开始执行时，我们创建一个新的'x'变量并将其值设为 1。然后我们打印'x'的内容，接着调用我们的'update_x'函数，该函数将'x'设为 9000。当该函数完成后，执行继续在第 7 行，打印出……'1'。这里到底发生了什么？为什么'update_x'没有正确完成它的工作？

### 提示

如果你有一个函数被执行成百上千次，你可能会想知道所有局部变量副本会发生什么——它们是否会永远占用内存？幸运的是，不会。每当 Python 完成函数执行时，所有局部变量都会在内存中被“释放”以腾出空间。如果你想在多次函数调用之间保持变量的值，你需要将其标记为全局，就像我们稍后讨论的那样。

关键在于：每次我们调用'update_x'并执行第 2 行时，它都会创建自己的“局部”'x'变量，该变量与主代码分开。'update_x'对其自身'x'所做的任何事情都不会影响我们在第 4 行主代码中创建的'x'。这样做的原因很简单：它保持了代码的模块化。

想象一个拥有大量函数的大型程序，这些函数使用许多不同的变量。如果这些函数不使用它们自己的变量版本，它们可能会意外覆盖程序其他地方使用的变量——尤其是当程序使用大量常见变量名（如 'a'、'b'、'filename' 等）时。

### 局部 vs 全局

通过做出这种区分，我们可以将函数引入程序中——可能来自另一个程序——并确保它们在被调用时不会践踏我们的数据。如果我们在主代码中有一个对我们至关重要的'x'变量，并且我们调用了由他人编写的、也恰好使用名为'x'的变量的函数，我们就知道我们的数据不会在我们不知情的情况下被更改。（否则，我们将面临极其困难的调试任务！）清单 38 还演示了变量在函数内外的工作方式：

### 清单 38:

```python
def update_x():
    # Local 'x' variable
    x = 9000

    # Local 'a' variable
    a = 10

x = 1
update_x()
print(a)
```

这实际上是一个有问题的程序！你看，它运行到第 7 行，当我们尝试打印'a'变量的内容时。问题是，主代码中没有'a'变量——只有在'update_x'函数内部。但该变量仅特定于该函数，因此在其他任何地方都不可用。

变量可以使用的位置这个概念被称为“变量作用域”：仅在单个函数内可用的变量称为局部变量（就像这里的'a'变量），而可以在任何地方使用（和更新）的变量称为全局变量。你在函数外创建的任何变量默认都是全局的——你不需要指定它。但还有一件事我们尚未涵盖：如果我们想在函数内部使用全局变量，就像清单 37 第 2 行中的'x'一样，而不仅仅是函数自身的变量版本，该怎么办？这需要不同的方法。要告诉 Python 我们确实想使用全局变量，我们添加'global'关键字，如下所示：

### 提示

你可能会想在整个程序中使用全局变量，以避免记住哪些是全局的、哪些是局部的。为什么不把它们全都扔到主代码开头，让函数随心所欲地更新它们呢？当然，在项目初期，当你只有少量变量需要处理时，这可能会节省时间。但随着时间的推移，你可能会发现很久以前编写的函数对代码的其余部分产生不利影响。而且，要在其他地方重用这些函数会更加困难。因此，最佳编程实践是仅在绝对必要时使用全局变量——尽量保持模块化！

### 清单 39:

```python
def update_x():
    # Use global 'x' from line 5, and not a local version
    global x
    x = 9000

x = 1
print(x)
update_x()
print(x)
```

这与清单 37 非常相似，但有一个关键的补充：第 2 行的'global x'。这告诉 Python，此函数中使用的'x'变量应该是其他地方创建的全局变量，而不是局部版本。因此，当运行此程序时，第 6 行首先显示'x'为 1，然后我们对'update_x'的调用更新了在第 5 行创建的全局'x'。到第 8 行运行时，'x'包含 9000。

## 使用函数节省时间

### 与内置函数一起玩耍

现在让我们暂时停止探讨 Python 的工作原理，转而关注语言提供的一些其他内置函数。使用这些函数，我们已经可以开始创建一些相当强大的程序——仅仅玩弄它们也是很有趣的。我们已经使用过一些内置函数，例如'print'和'input'，但还有其他值得探索的函数。让我们看看它们有什么作用。

### exec – 在程序中运行程序

使用'exec'函数，你可以告诉 Python 即时解释和执行文本字符串内的代码。起初这可能听起来有点奇怪，所以请看清单 40，它演示了实际操作：

### 清单 40:

```python
code = ""
x = 1

while code != "exit":
    code = input("Enter some code: ")
    exec(code)
    x += 1
```

在第一行中，我们创建一个名为'code'的全新字符串变量，它是完全空的——因此是两个双引号 ('')





![](img/1ce1cfa4b66d7134704755403865ddaf_53_0.png)

一个 Python 程序在其内部运行 Python 代码！清单 40 展示了如何做到这一点，使用内置的 'exec' 函数。

我们需要提前创建这个，因为当我们在第 4 行开始循环时，我们会检查这个变量的内容。如果我们没有提前创建 'code'，Python 会感到困惑，不确定它从哪里来。

接下来，在第 5 行我们获取用户输入并将其存储在 'code' 变量中。然后第 6 行执行魔法：它告诉 Python 执行 'code' 的内容，就像执行任何其他 Python 代码一样。所以你在提示符处输入的任何内容都会被执行 - 例如，尝试输入 'print' 指令。请注意，'exec' 不会将代码作为完全独立的程序运行，而是作为当前程序的一部分运行 - 所以如果你在输入提示符处输入 'print(x)'，它将显示 'x' 的值，'x' 在每次循环中递增，以演示这是如何工作的。从更实际的角度来看，你可以在程序执行期间使用这样的代码片段进行交互式调试和检查变量。（输入 'exit' 以停止程序。）

### chr – 显示花哨字符

如果你的程序只需要显示常见字符，如字母 A-Z、数字、标点符号等等，使用键盘和普通的 'print' 调用就足够了。但是那些不常用的字符或符号呢，尤其是来自外语的字符？或者近年来变得更常见，但不一定在每个键盘上的字符呢？

欧元符号（€）就是一个很好的例子。如果你需要在程序中输出它，但键盘上没有它，你可能会感到困惑。不过，如果你访问其 Wikipedia 页面 https://en.wikipedia.org/wiki/Euro_sign，你会发现它在 HTML 中可用为

'&#8364;'，这里的数字是 Unicode，一种用于编码和表示文本的标准，我们可以通过 Python 中的 'chr' 函数使用该数字，如下所示：

### LISTING 41:

```
print(chr(8364))
```

> 注意：如果你使用的是 Windows 命令提示符，你需要事先输入 'cmd /K chcp 65001' 才能使其工作（它更改可用的字符集）。

瞧，'€' 符号出现在屏幕上。你可以在 https://en.wikipedia.org/wiki/List_of_Unicode_characters 上发现更多 Unicode 字符 - 但那个页面有点枯燥，所以让我们来点有趣的！让我们显示大量 Unicode 字符：

### LISTING 42:

```
for x in range(32, 1000):
    print(chr(x), end="-")
```

该程序打印从 32 到 1000 的每个 Unicode 字符（更早的字符是不可打印的）。请注意 'print' 函数中的额外参数，它防止 'print' 在每个字符后跳转到新行 - 你可能在自己的程序中发现这很有用。这些 Unicode 字符中的许多来自各种语言，会在你的屏幕上产生有趣的输出，就像在截图中一样。确实，如果之后你的命令提示符有点混乱，因为它被所有字符弄困惑了，只需关闭它并打开一个新的。

![](img/1ce1cfa4b66d7134704755403865ddaf_53_1.png)

当你运行清单 42 时，你会在屏幕上看到大量乱码 - 这些是各种语言的 Unicode 字符。

### len – 获取字符串长度

我们一直在使用字符串变量，主要是使用 'input' 函数，并且通常获取这些字符串的长度很有用 – 即其中有多少个单个字符。假设你绝对需要获取用户的姓名，这意味着他们必须输入一些内容，而不是在 'input' 提示符处直接按 Enter 键输入一个空字符串。你可以使用 'len' 函数这样强制他们输入：

### LISTING 43:

```
length = 0

while length == 0:
    name = input("Enter your name. ")

    length = len(name)
print("Hello", name)
```

在第 3 行，我们设置了一个循环，只要我们在开始时创建的 'length' 变量包含零，循环就会继续运行。在每次 'input' 之后，我们在第 5 行使用 'len' 获取输入字符串的长度。如果用户在 'input' 提示符处直接按了 Enter 键，字符串中没有字符 – 所以长度为零，循环继续。但是，如果用户输入类似 'Bob' 的内容，那是一个三个字母的字符串，所以 'length' 不再包含零，循环停止。然后我们打印姓名。

### pow 和 round – 额外数学函数

最后，让我们通过处理一些非常大的数字来结束本节。Python 有一个名为 'pow' 的函数，它接受两个参数，并返回第一个数字的第二个数字次方。让我们看看它的实际效果：

### LISTING 44:

```
a = int(input("Enter a number: "))
b = int(input("And another: "))

print("a to the power of", b, "is", pow(a, b))
```

这里我们从用户那里获取两个整数，然后在第 4 行启动一个相当复杂的 'print' 函数。我们显示两个变量和一些文本，然后显示 'pow(a, b)' 的结果 – 即显示该函数返回的内容。通过像这样将 'pow' 函数放在 'print' 函数的调用中，我们可以直接使用 'pow' 的结果，而无需将其存储在临时变量中。所以尝试输入数字：10 的 2 次方是 100（10 乘以 10），3 次方是 1000（10 乘以 10 乘以 10），以此类推。然后是一些非常大的数字 – 1000 的 1000 次方，

![](img/1ce1cfa4b66d7134704755403865ddaf_54_0.png)

> 在清单 44 中使用的 'pow' 函数可以生成一些非常巨大的数字。

你会发现 Python 轻松处理结果。你可以输入更大的数字，但到了某个时候，Python 解释器可能会汗流浃背并放弃……然后是 'round'，我们可以将其与浮点数一起使用，以舍入小数位数。尝试运行这个程序：

### LISTING 45:

```
a = float(input("Enter a number: "))

print(round(a, 3))
```

在提示符处，输入一个带有许多小数位的数字，例如 12.12345。在第 2 行，我们使用 'round' 函数获取该数字仅带有三位小数的版本，并显示它。请注意，这不会更改 'a' 的内容，但如果你需要这样做，你可以简单地将 'round' 的结果重新赋值给变量，例如使用 'a = round(a, 3)'。

## 挑战自我

- 1. 你应该在程序的什么位置放置函数定义？
- 2. 函数定义中的括号有什么作用？
- 3. 在名为 'test' 的函数定义中，它接受一个名为 'a' 的数值变量，你如何设置 'a' 默认为 10，即使调用程序没有指定值？
- 4. 你使用什么关键字将数据从函数发送回调用代码？
- 5. 局部变量和全局变量有什么区别？

# 05. 处理数据

## 本节内容

- 什么是数据结构？ 56
  - 使用元素
- 元组的神奇之处 57
  - 混合项目和切片
- 列表和字典 60
  - 即时更改元素
  - 排序、添加和删除元素
  - 字典
  - 实际示例
- 数据和函数 67
  - 任意数字和参数
- 挑战自我 69

随着我们逐步学习本书的每个部分，你正在掌握创建、扩展和维护 Python 程序的宝贵工具和技术。变量、条件、循环和函数都是其中的基本要素，接下来要考虑的是数据。任何有意义的程序都涉及数据，无论是文字处理器（文本数据）、图像编辑器（像素数据）还是网络浏览器（网络数据）。

到目前为止，我们在代码清单中一直使用简单的数据类型，即数值（如整数和浮点数）以及文本字符串。这些非常方便，但 Python 有一些更复杂的数据结构可供我们使用。它们使我们能够更高效地处理数据，根据我们的需求对其进行排列和排序 – 我们还可以像数据库一样将数据片段链接在一起。

## 处理数据

### 什么是数据结构？

早些时候我们谈到变量是内存中的存储空间，我们可以在其中放置经常变化的数据。当我们使用变量存储数字时，这是一个非常简单的过程 – Python 将数字放入内存中的某个空闲空间，并使用变量名跟踪其位置。但是文本字符串呢？这些稍微复杂一些，因为它们不像数字那样是单个项目，而是一系列较小的项目：字符（字母、数字和标点符号）。考虑这个例子。你编写一个 Python 程序，在开始时，创建一个名为 'x' 的变量来存储数字 100，还有一个名为 'mystring' 的变量，其中包含单词 'Hello'。Python 在内存中如何组织这些？嗯，它可能看起来像这样：

这是你计算机内存中发生情况的简化示意图，但它有助于我们理解。在这种情况下，当我们创建 'x' 变量时，Python 在内存中找到一个空闲空间来存储 'x' 的内容 – 碰巧内存位置 7162 处有空闲空间。（将你计算机的内存或 RAM 视为一系列空的存储空间，每个空间都有一个从 1 到你安装的内存容量的编号。）从此以后，每当我们需要使用 'x' 变量中存储的内容时，Python 都会查看计算机内存中位置 7162。如果我们将 'x' 的内容更改为不同的数字，Python 将该不同的数字放入 7162。但是，当我们将字符串存储在变量中时会发生什么呢？如前所述，字符串实际上是字符序列，多个字符无法放入单个内存空间。因此，Python 将字符串放入多个空间中 – 在这种情况下，从位置 7163 开始。我们的字符串是从特定点开始的数据结构。

![](img/1ce1cfa4b66d7134704755403865ddaf_57_0.png)

### 使用元素

所以现在我们知道：'x' 存储在 7162，而 'mystring' 从 7163 开始（但使用多个内存空间）。有了这个知识，我们实际上可以使用方括号访问字符串中的单个字符，或称为“元素”，如下所示：



LISTING 46:

```
mystring = "Hello"
print(mystring[1])
```

> **提示**
>
> 你可能会发现，从零开始计算字符串（以及其他数据结构）中的元素，这听起来既愚蠢又令人困惑。为什么第一个元素不用 1 来表示呢？这背后有很多历史渊源。虽然有些编程语言已经打破常规，从 1 开始计数而非从 0，但 Python 使用的是“传统”系统。就像人类语言的细微差别一样，你只需要习惯它——它很快就会变得自然而然。有关此主题的更多背景信息，请参见 https://en.wikipedia.org/wiki/Zero-based_numbering。

在此之前的程序中，我们一直都在完整地打印字符串。然而这一次，我们使用了方括号来告诉 Python：只打印字符串中的元素 1。所以试着运行这个程序，你会发现它输出的字母是……'e'。

什么？字符串中的第一个字符/元素难道不是 'H' 吗？嗯，不完全是。在 Python 中——就像在许多编程语言中一样——数据结构中的元素是从零开始向上计数的。以 'Hello' 为例，'H' 是元素零，'e' 是元素 1，第一个 'l' 是元素 2，依此类推。所以要打印 'H'，你必须使用 'mystring[0]' 而不是 'mystring[1]'。

所以现在我们知道，Python 中的字符串变量不仅仅是内存中的一个空间，而是实际上一系列空间——一个数据结构——全部保存在同一个变量名下。字符串是相当简单的结构，因为它们只是字符的线性序列，所以让我们继续学习 Python 提供的更灵活的数据结构。

## 处理数据

### 元组的魔力

元组是一种结构，它允许我们将多个数据片段归组在一个名称下。要创建元组，我们用括号括住数据，并用逗号分隔每个数据片段——每个元素，如下所示：

清单 47:

```
mytuple = (10, 9000)
print(mytuple[0])
print(mytuple[1])
```

清单 48:

```
mytuple = (10, 'awesome')
print(mytuple[0])
print(mytuple[1])
```

牢记数据结构中的元素是从零开始向上计数的，你可能可以猜出这个程序在屏幕上打印什么：10 和 9000。但元组特别有用的地方在于，你可以在其中混合不同类型的数据，例如数字和文本字符串：

你可能已经开始看到元组的实际用途了，但让我们看一个具体的例子。假设你正在开发一个使用星期的程序。你不想将这些名称硬编码到程序中——即每当一周的第一天出现时都使用 'Monday'——因为你可能想将程序的界面翻译成其他语言。

处理这个问题的一种方法是在程序开始时创建字符串变量，使得 'day1' 包含 'Monday'，'day2' 包含 'Tuesday'，依此类推。这样，你的程序在需要显示星期时可以使用这些变量，而代码不在乎你之后是否将 'Monday' 改为 'Lundi' 或 'Montag' 或其他任何内容。

目前为止，一切都好。但现在考虑一下你将如何处理这些数据。尝试创建一个程序，用户输入一个星期的数字，程序显示该星期的名称。使用我们概述的 'day1'、'day2' 等变量，它看起来像这样：

清单 49:

```
1 day1 = "Monday"
2 day2 = "Tuesday"
3 day3 = "Wednesday"
4 day4 = "Thursday"
5
6 x = int(input("Enter a day number: "))
7
8 if x == 1:
9     print(day1)
10 elif x == 2:
11     print(day2)
12 elif x == 3:
13     print(day3)
14 elif x == 4:
15     print(day4)
```

为了节省书中的空间，我们在这个程序中甚至没有实现所有星期——但即使只有前四个，你也可以看到代码变得非常重复。把所有这些星期捆绑到一个元组中，以便在一个名称下访问它们，并使用元素来表示特定的星期，难道不是更合理吗？清单 50 显示了前一个程序的基于元组的版本，但这次包含了所有星期，而且它也**大大**更短！

![](img/1ce1cfa4b66d7134704755403865ddaf_59_0.png)

在清单 50 中，我们使用元组来存储一周的星期，然后通过它们的元素编号来访问它们。

> **提示**
>
> 你可能会注意到在清单 50 中，我们将元组的内容分成了两行。这只是为了让书中的内容更易读，这当然是有效的 Python。但是，在你自己的程序中，通常最好将所有内容保持在一行上，并让你的文本编辑器完成换行和使内容易于阅读的工作。

清单 50:

```
1 days = ("Monday", "Tuesday", "Wednesday",
2     "Thursday", "Friday", "Saturday", "Sunday")
3
4 x = int(input("Enter a day number: "))
5
6 print("That day is", days[x - 1])
```

这更优雅，不是吗？我们不需要所有的 'if' 语句；也不需要一整套单独的变量。我们将所有内容放在一个元组中，并在需要时使用它的元素。请记住，元素是从零开始计数的，因此第 5 行上的 'x-1'：如果用户输入 '1' 表示星期一，它实际上是我们元组中的元素零，所以在获取正确元素之前，我们要从用户输入的数字中减去 1。

### 混合项目和切片

如我们所提到的，元组可以包含混合项目：有些元素可以是数字，有些可以是文本字符串。如果我们想对元组中的所有元素执行操作，可以使用前面在书中介绍过的 'for' 循环，如下所示：

清单 51:

```
1 mytuple = (1, "Hello", 9000)
2
3 print(mytuple)
4
5 for x in mytuple:
6     print(x)
```

在看循环之前，关于第 3 行的快速说明：你会看到它打印出所有元组数据，包括逗号和引号，就像我们在第 1 行中准备的那样。这只是为了让你看到 Python 如何存储元组。但这本身并不特别有用，所以如果我们想实际使用元组中包含的项目，而不需要额外的格式，我们需要以另一种方式来处理。第 5 行和第 6 行上的 'for' 循环独立显示元素：循环第一次执行时，'x' 包含元组的元素零，在这种情况下是数字 1。在循环的下一次迭代中，'x' 包含 'Hello'，依此类推。当元组的所有元素都已显示时，'for' 循环结束——因此在这个示例中循环运行三次。有时你可能不想对元组的所有元素执行循环，而是只想对其中一部分执行。果然，Python 有一种方法可以使用“切片”来做到这一点。本质上，切片是一组元素，可以从特定位置开始或结束。看看这段代码：

清单 52:

```
mytuple = (100, 350, 720, 2500, 7800, 9000)

for x in mytuple[0:3]:
    print(x)
```

这里我们在方括号内使用冒号字符来指定一个范围：从元素零到元素 3（总共 4 个元素）。但 Python 在这里只打印三个数字——100、350 和 720！

那到底是怎么回事呢？嗯，就像 'for' 循环中的范围一样，切片中的最后一个数字只是说明循环何时结束，而不是说它应该在循环的另一次迭代中被使用。所以在这种情况下，Python 显示元组的元素零、1 和 2，当 'for' 循环到达元素 3 时，它结束循环并继续进行下一步。

清单 52 中的代码可以稍微简化如下：

清单 53:

```
mytuple = (100, 350, 720, 2500, 7800, 9000)

for x in mytuple[:3]:
    print(x)
```

在这里，在第 3 行的方括号中，通过省略切片的开始，我们告诉 Python 显示元组的前三个元素（包含），因此输出与之前相同。如果我们将 '[:3]' 改为 '[3:]'，那么循环将遍历**最后**三个数字，因此我们会在屏幕上看到 2500、7800 和 9000。

关于切片的最后一点：它们也可以用于文本字符串，而不仅仅是元组，并且可以接受第三个参数，指定在每次循环迭代中跳过多少个元素。让我们看看它的实际应用：

![](img/1ce1cfa4b66d7134704755403865ddaf_60_0.png)

清单 54:

```
mystring = "Python is totally awesome!"

for x in mystring[::4]:
    print(x)
```

这里我们创建了一个文本字符串，其中每个元素都是一个字符。在第 3 行的 'for' 循环中，我们没有指定开始或结束——因此冒号字符周围没有数字——所以 Python 将遍历每个元素。但是！范围后面的数字 4 告诉 Python 在每次 'for' 循环迭代后跳过 4 个元素。因此，第一次迭代显示 'P'，第二次显示 'o'，第三次显示 't'，依此类推。字符串、元组、切片和 'for' 循环在一起使用时非常强大，所以尝试用不同的组合和参数进行实验。

![](img/1ce1cfa4b66d7134704755403865ddaf_60_1.png)





## 列表和字典

直到现在，关于元组还有一件事我们没提到：它们的内容不能更改。你不能把它们当作变量集合来处理，所以像这样的代码根本不可能：

```
LISTING 55:
1 mytuple = (1, 2, 3)
2 mytuple[0] = 9000
```

尝试运行这个程序，Python 会无可奈何地告诉你，'tuple' 对象不支持项赋值。从编程术语来说，我们说元组是“不可变”的，即一旦创建，其状态就无法更改。既然你已经发现了这一点，你可能会想元组有什么用——毕竟，如果数据不能更改，数据结构还有什么意义呢？

嗯，像元组这样不可更改的数据可以被 Python 极快地处理。但 Python 还有一个非常相似的数据结构，叫做列表，它提供了与元组许多相同的功能，但额外增加了修改其中数据的能力。从外观来看，最显著的区别是列表使用方括号定义，而元组使用圆括号：

```
LISTING 56:
1 mylist = [100, 350, 220, 2500, 7800, 9000]
2
3 print("Single element")
4 print(mylist[0]) Elements are counted from zero onwards
5
6 print("Whole list")
7 for x in mylist:
8     print(x)
9
10 print("Last 3 elements.")
11
12 for x in mylist[-3:]:
13     print(x)
```

除了在第 1 行使用方括号定义列表之外，这里的大部分代码现在对你来说应该都很熟悉了，
![](img/1ce1cfa4b66d7134704755403865ddaf_62_0.png)
基于我们用于元组的技术。第 11 行 'for' 循环中的 '[-3]' 是一个新技巧：它是最后三个项目的切片。如果后面没有额外的冒号，Python 会认为我们指的是倒数第三个元素，而不是一个切片，这在 'for' 循环中没有意义，因此它只会显示错误。所以这里的冒号是必不可少的，以明确我们想要遍历一个切片。

### 列表中的列表

你可能会想知道是否可以将一个列表嵌入到另一个列表中——答案是可以的，Python 允许这样做。这些“子列表”使用起来可能有点棘手，但也可以非常有用于管理复杂类型的数据。要创建一个子列表（有时称为“嵌套列表”），我们在方括号内使用方括号，如下所示：

```
LISTING 57:
1 mylist = [ [1, 2, 3], ["Bob", "Bill"] ]
2
3 print(mylist[0][2])
4 print(mylist[1][0:1])
5
6 for x in mylist[0]:
7     print(x)
```

在第 1 行，你可以看到我们用一个左方括号开始一个列表，然后紧接着又用一个左方括号开始一个子列表。这个子列表包含 1、2 和 3——然后我们用一个右方括号关闭它，再打开另一个包含 'Bob' 和 'Bill' 的列表。

第 3 行和第 4 行演示了如何访问子列表的单个元素。在第 3 行，我们告诉 Python：查看子列表零（即第一个子列表，因为我们像往常一样从零开始计数）并显示元素 2（第三个元素，同样从零开始计数）。这会在屏幕上打印 '3'。在第 4 行，我们选择子列表编号 1（第二个子列表）并选择元素零，这会显示 'Bob'。最后，在第 6 行，我们使用一个 'for' 循环来显示子列表零中的所有项目，因此我们得到 '1'、'2' 和 '3'。

甚至可以将子列表放入其他子列表中——但那是另一天的事了！总而言之，在你开始编写高级程序之前，可能不会使用像这样的复杂数据结构，但了解它们是非常值得的。

### 即时更改元素

如果你需要更改列表中的一个元素，应该怎么做？你可以简单地使用赋值将一个值放入该元素中，例如 'mylist[3] = 20' 将 'mylist' 的元素 3 设置为 20。但在循环中，这有点复杂，因为你未必知道循环在任何给定时刻正在处理列表中的哪个元素。

假设你想使用 'for' 循环将列表中的所有数字翻倍。你可能会想尝试这样做：

### 清单 58：

```
mylist = [20, 60, 500, 1200, 9000]

for x in mylist:
    x = x * 2

print(mylist)
```

这里的问题是，在第 3 行的 'for' 循环的每次迭代中，'mylist' 中当前元素的值会被复制到 'x' 变量中。因此，在 'for' 循环的第一次迭代中，'x' 变为 20，将这个 'x' 改为其他值对列表的实际内容没有影响。这个 'x' 只是一个独立变量，在循环的每次迭代中都会采用一个新值。

因此，我们需要换一种方法。在 'for' 循环中，我们需要更改正在处理的列表元素的实际内容，而不仅仅是那个临时的 'x' 变量。为了做到这一点，我们需要跟踪正在处理列表中的哪个元素。幸运的是，Python 有一个非常实用的 'enumerate' 函数，正好可以帮助处理这种情况：

### 清单 59：

```
mylist = [20, 60, 500, 1200, 9000]
Variable that starts from zero and counts up by 1 each loop iteration
for counter, x in enumerate(mylist):
    print("Counter is: ", counter)
    print("x is: ", x)
    mylist[counter] = x * 2

print(mylist)
```

![](img/1ce1cfa4b66d7134704755403865ddaf_62_1.png)

在这里，第 3 行，我们创建了一个带有变化的新 'for' 循环：我们不仅在每次迭代中将当前 'mylist' 元素的内容放入 'x'，还使用一个名为 'counter' 的变量，它跟踪我们在列表中进行到了哪里。

这样来看：当循环开始并运行 'enumerate' 时，'counter' 包含 0（'mylist' 的元素零），'x' 包含 20。在循环的下一次迭代中，'counter' 包含 1，'x' 包含 60。在下一次中，'counter' 包含 2，'x' 包含 500。以此类推。因此，现在我们在每次迭代中都将值放入 'x'，但得益于 'counter'，我们也可以准确跟踪自己在列表中的位置。

第 4 行和第 5 行对于循环的运行不是必需的；它们只是向你展示运行程序时发生了什么。第 6 行完成翻倍的神奇操作：它将 'x' 的当前值乘以 2，并将结果放回 'mylist' 的相应位置。

![](img/1ce1cfa4b66d7134704755403865ddaf_63_0.png)

### 排序、添加和删除元素

在对列表进行大量操作后，你可能希望将数据排序成合理的顺序，尤其是如果你打算从中生成报告或将其保存到磁盘（本书后面会详细介绍）。这非常容易：只需使用列表的名称，然后在后面添加 '.sort()'，如下所示：

### 清单 60：

```
mylist = [9000, 20, 500, 60, 1200]
### Sort the specified list numerically
mylist.sort()
for x in mylist:
    print(x)
```

这会将 'mylist' 中的数字重新排列回数字顺序，就像在清单 59 开头时一样。你也可以在字符串变量上使用这个特殊的 '.sort()' 功能，但要小心！默认情况下，Python 优先处理大写字母而不是小写字母。因此，如果你有一个包含 'My'、'name'、'is' 和 'Bill' 的列表，并尝试使用与清单 60 中相同的代码对其进行排序，Python 将按以下顺序显示它们：'Bill My is name'。

显然，'is' 应该排在 'My' 之前，但如前所述，大写字母优先，因此 Python 将它们放在前面。要纠正这一点，我们需要在 '.sort()' 代码中添加一些额外信息，如下所示：

### 清单 61：

```
mylist = ["My", "name", "is", "Bill"]
### Do a case-insensitive string sort
mylist.sort(key=str.lower)
for x in mylist:
    print(x)
```

这里第 3 行的 'key=str.lower' 添加告诉 Python 不区分大小写地进行排序——因此结果是 'Bill is My name'，如预期。

向列表添加元素和删除元素非常简单。要在末尾添加内容，我们只需使用列表名称，后跟 '.append()'，并在括号内放入项目，如下所示：

### 清单 62：

```
mylist = [20, 60, 500, 1200, 9000]
### Add this element to end of the list
mylist.append(10)
print(mylist)
```

你可以使用这个 '.append()' 功能不仅向列表添加额外的独立项目，还可以添加另一个列表。不过要小心：如果在括号中使用 '.append()' 并放入一个列表，它将作为一个 **子列表** 包含在内。要简单地用另一个列表的内容扩展一个列表的内容，我们使用 '.extend()'，例如 'mylist.extend(motherlist)'。在这种情况下，'motherlist' 中的所有项目都会添加到 'mylist' 的末尾。

在许多场景中，你不仅想将项目添加到列表末尾，而是想将其放在某个特定位置。为此，我们可以使用 'insert()'，它有两个参数：列表中的位置和要添加的元素数据。其工作原理如下：

### 清单 63：

```
mylist = [20, 60, 500, 1200, 9000]
### Position - insert before this element
mylist.insert(1, 10)
print(mylist)
```





再次提醒，不要忘记我们对列表和元组中的元素从零开始计数。所以在第 3 行，我们告诉 Python 在元素 1（即列表中的第二个元素 60）之前插入值 10。这里的结果是，列表随后包含 20、10、60、500 等等。

要删除项目，我们有几个可用的功能。我们可以告诉 Python 在列表中搜索特定值，并删除它看到的第一个实例。考虑这段代码：

```
LISTING 64:
1 mylist = [10, 20, 60, 500, 1200, 9000]
2
3 mylist.remove(500)
4 print(mylist)
```

遍历列表并删除带有此值的第一个元素

之后，列表包含 20、60、1200 和 9000。但是，如果列表中包含多个 500，而你想全部删除它们怎么办？你可以直接复制粘贴 'remove' 代码，但如果你正在处理一个非常长的列表，并且不确定里面有多少个包含 500 的元素，你可能会有点不知所措。

幸运的是，有一个解决方案。（确实，有多种解决方案，这在 Python 中很常见，但这里我们将专注于一个简单直接的方法。）使用 'mylist.count(x)'，其中 'x' 是我们要搜索的值，我们可以找出列表中有多少个 'x' 的实例。然后，我们可以将该数字用于 'for' 循环，结合 range 来遍历列表，直到删除所有实例。让我们取 Listing 64 中的列表，向其中添加几个 500，看看这是如何工作的：

```
LISTING 65:
1 mylist = [500, 20, 60, 500, 1200, 500, 9000, 500]
2
3 for x in range(0, mylist.count(500)):
4     mylist.remove(500)
5
6 print(mylist)
```

从零开始
循环次数等于列表中 500 出现的次数
删除包含 500 的元素

你会记得本书前面介绍过的 range 功能，它为 'for' 循环提供一组数字进行迭代。在这种情况下，我们告诉 'for' 运行循环的次数等于 'mylist.count(500)' 返回的次数——换句话说，就是 500 在列表中出现的次数。然后，在第 4 行，我们在循环的每次迭代中删除元素。因此，最终结果是所有 500 都被删除。

要根据元素在列表中的位置而不是其内容来删除元素，我们可以使用 'pop()'。这也会告诉我们元素在被删除前包含什么，如果我们想用它做其他事情，这很有用。让我们看看它的实际操作——并使其交互式：

```
LISTING 66:
1 mylist = [10, 20, 60, 500, 1200, 9000]
2 print(mylist)
3
4 x = int(input("Enter an element to remove: "))
5     # Store results from pop() here
6 y = mylist.pop(x)
7
8 print("I'll continue!", y)
```

从列表中删除此位置的元素

在这里，我们像往常一样以一个列表开始。然后让用户输入一个对应列表中位置的数字，并删除该位置的元素——将其从列表中“弹出”。但是！我们还将其旧值存储在 'y' 变量中，以后可以使用。因此，当你运行此程序时，如果输入 0（零），它将显示 10，即列表中的第零个元素。如果输入 1，你将看到 20，以此类推。

![](img/1ce1cfa4b66d7134704755403865ddaf_64_0.png)

## 字典

我们已经看到，元组和列表是在单个名称下将数据片段分组在一起的非常有用的方式。但是，这两种数据类型都有一个局限性：你需要使用数字来引用其中的单个元素。在许多情况下这没问题，但如果每个项目都有自己的名称，难道不是更有用吗？

这时 Python 的字典就派上用场了。它们与元组和列表很相似，但我们可以为元素提供自定义名称，然后使用这些名称来引用特定元素——而不是仅仅使用数字。让我们以公司员工为例，首先列出他们的电话分机号。在这段代码的第一行，我们创建一个字典，其中每个名称都有一个数字：

```
LISTING 67:
employees = {"Bob": 1234, "Steve": 5678, "Mike": 9012}
print(employees["Steve"])
```

要创建字典，我们使用花括号。在其中，我们放置由冒号 (:) 连接的 '键' 和 '值' 对。键是我们用来引用字典中元素的东西，值是它们的数据。因此，Listing 67 的第 1 行创建了一个包含名为 'Bob'、'Steve' 和 'Mike' 的三个元素的字典。它们分别包含值 1234、5678 和 9012。（请注意，字典可以包含数字和字符串的混合数据——后者通常需要用双引号括起来。）在第 3 行，我们告诉 Python 打印字典中的一个元素。但是！与元组或列表不同，我们不需要在此处为元素指定数字。相反，我们可以提供一个名称，这对于许多类型的数据来说更有用且更易于处理。因此，当我们告诉 Python 显示名为 'Steve' 的 'employee' 字典元素时，它会打印与之匹配的数字——在此例中为 5678。让我们看看可以对字典执行的更多操作。与列表一样，我们可以更改数据

> 提示
> 在这里，我们使用字符串作为字典中的键名，但你也可以使用数字（省略双引号）作为键。请注意，键名必须是唯一的——如果你最终得到一个包含多个共享相同键名的项目的列表，你的程序几乎肯定会包含难以调试的错误。

```
LISTING 68:
employees = {"Bob": 1234, "Steve": 5678, "Mike": 9012}
employees["Bob"] = 7654
print(employees["Bob"])
del employees["Steve"]
employees["John"] = 5432
print(employees)
```

在这里，我们创建与 Listing 67 中相同的字典，但在第 3 行，我们更改键为 'Bob' 的元素中存储的数字。在第 6 行，我们从字典中删除 'Steve' 元素，在第 7 行，我们告诉 Python 添加一个新元素，其键为 'John'，值为 5432。这里的最后一行代码显示字典——显示其键和值——因此你可以看到最终结果，包含项目 'Bob'、'John' 和 'Mike'。

要查明字典是否包含特定元素，我们可以将 'in' 关键字与字典名称和键结合使用。这使我们能够开始构建更高级的程序，例如在 Listing 69 中，我们从用户那里获取员工姓名，然后显示相应的电话号码：

### 清单 69：

```
LISTING 69:
1 employees = {'Bob': 1234, 'Steve': 5678, 'Mike': 9012}
2
3 text = ''
4
5 while text != 'q':
6     text = input("Enter a name, or 'q' to quit: ")
7
8     if text in employees:
9         print(employees[text])
10    else:
11        print('Not found')
```

在这里，我们在第 5 行开始一个循环，它获取用户输入，并在仅输入 'q' 时结束循环（和程序）。如果用户输入一个名称（区分大小写），我们在第 8 行检查它是否匹配 employees 字典中的键，使用前述的 'in' 关键字。如果找到键——也就是说，如果用户输入 'Bob'、'Steve' 或 'Mike'，则显示相应的值。否则，程序打印一条 'Not found' 消息。

## 一个实际示例

根据我们迄今所学的一切，我们现在可以构建一个有用的小型员工目录程序，如 Listing 70 所示。我们目前还不知道的一件事是如何从磁盘加载和保存数据——但我们将在本书后面介绍这一点。目前，我们创建几个 'stub' 加载和保存函数，它们不执行任何操作，但提醒我们以后需要用可用代码填充它们。（在编码中，使用 'XXX' 表示需要关注的事物很常见——这使得在编辑器中搜索这些事物变得容易。）所以，这是我们完全功能（除了加载/保存）的程序。我们打印一条欢迎消息，要求用户输入一个单字母命令，然后执行相应的操作：

### 清单 70：

```
LISTING 70:
1 def load_data(filename):
2     print("XXX NOT IMPLEMENTED")
3
4 def save_data(filename):
5     print("XXX NOT IMPLEMENTED")
6
7 employees = {'Bob': 1234, 'Steve': 5678, 'Mike': 9012}
8 text = ''
9
10 while text != 'q':
11     print("\n--- Employee Directory Tool 1.0 ---")
12     print("Enter 'f' to find, 'a' to add, 'd' to delete,")
13     print("'l' to load, 's' to save, 'q' to quit")
14     text = input("Your option: ")
15
16     if(text == 'f'):
17         text = input("Enter name: ")
18         if(text in employees):
19             print("Number:", employees[text])
20         else:
21             print('Not found')
22
23     elif(text == 'a'):
24         text = input("Enter new name: ")
25         num = int(input("Enter number: "))
26         employees[text] = num
27
28     elif(text == 'd'):
29         text = input("Enter name: ")
30         if(text in employees):
31             del employees[text]
32         else:
33             print('Not found')
34
35     elif(text == 'l'):
36         text = input("Enter filename to load: ")
37         load_data(text)
38
39     elif(text == 's'):
40         text = input("Enter filename to save: ")
41         save_data(text)
```

呼——这是我们迄今为止最长的程序！但它也是最实用的，在现实场景中演示了我们所涵盖的许多内容。你应该能够理解它，但我们会注意几件事。





```
-- Employee Directory Tool 1.0 ---
Enter 'f' to find, 'a' to add, 'd' to delete,
'l' to load, 's' to save, 'q' to quit
Your option: a
Enter new name: Kevin
Enter number: 9876
-- Employee Directory Tool 1.0 ---
Enter 'f' to find, 'a' to add, 'd' to delete,
'l' to load, 's' to save, 'q' to quit
Your option: f
Enter name: Mike
Number: 9012
-- Employee Directory Tool 1.0 ---
Enter 'f' to find, 'a' to add, 'd' to delete,
'l' to load, 's' to save, 'q' to quit
Your option:
```

使用清单70，我们将迄今所学的一些技能和技巧应用到一个可扩展至实际使用的正式程序中。

首先，如果我们有加载和保存文件的能力，可能会在开头询问用户文件名。但由于目前还缺少这个功能（暂时！），我们在第7行直接在代码中设置了字典。

然后在第10行启动一个'while'循环，打印一些信息文本作为简单的用户界面。注意第11行带反斜杠的'\n'部分——这只是表示换行符，因此在界面中提供了一些间距。每次循环运行时，它都会显示帮助文本，因此额外的空行在屏幕上将内容分隔开一些，使程序输出更易读。

以下的'if'和'elif'代码块使用我们之前练习过的技术来搜索、添加和删除字典中的项目。最后两个'elif'部分处理文件加载和保存，我们甚至使用'input'来获取文件名，从而完成主代码。之后我们只需填充'load_data'和'save_data'例程的代码即可——不需要在主代码中添加更多内容。这就是模块化的实际应用，正如我们之前讨论过的。

所以试着运行这个程序——你可以搜索员工（区分大小写）、添加新员工和删除现有员工。为了本书，我们保持了用户界面和输入文本的简洁，但你可以添加更多信息丰富的反馈和错误消息。

## 遍历字典

在某些情况下，你可能希望对字典执行循环，遍历项目并获取每个项目的键名和值。使用'for'循环，在字典名称后添加'items()'，并将结果放回两个变量中，就可以轻松实现，如下所示：

```
LISTING 71:

1 employees = {'Bob': 1234, 'Steve': 5678, 'Mike': 9012}
2
3 for name, number in employees.items():
4     print('Call: ', name, 'on', number)
```

第3行的这个'for'循环只是遍历字典中的所有项目，将键放入'name'变量，值放入'number'变量。因此，第一次运行此循环时，'name'包含'Bob'，'number'包含1234。第二次迭代时，'name'包含'Steve'，'number'包含5678，以此类推。

## 数据与函数

在本书前面，当我们学习函数时，我们看到可以从函数中获取数据。清单36展示了使用'return'关键字的示例。对于你创建的许多函数，它们只需要返回一条数据——例如文件名或错误编号。但随着你创建更复杂的程序，你可能需要函数接受或返回不同数量的数据，这正是我们现在要探讨的内容。函数返回多条数据的最简单方法是用逗号分隔它们，就像我们在清单72中所做的那样。

### 清单 72：

```python
def my_func():
    return 50, 9000

x, y = my_func()
print(x)
print(y)
```

这里第2行的'return'返回两个值，50和9000，第4行这些值分别放入'x'和'y'变量中。当然，你可以根据需要添加更多返回值和变量——这完全取决于你的程序想要实现什么。

但是，如果你需要从函数返回大量值呢？使用单独的变量会变得很麻烦，尤其是当你只是暂时使用它们，却不得不不断想出新名称时！幸运的是，这时我们的老朋友元组就派上用场了。函数可以在括号中返回一系列值，将它们变成一个元组，调用代码可以使用一个名称来访问它。这就是我们在这里所做的：

### 清单 73：

```python
def my_func():
    return (50, 9000, 200)

mytuple = my_func()
print(mytuple[0])
print(mytuple[1])
print(mytuple[2])
```

因此，在这里第2行，通过将返回值放在括号中，我们将它们打包成一个单一的数据类型——元组。这意味着我们可以使用一行代码访问其中的所有内容，就像我们在第4行所做的那样，然后在第6到8行，我们使用方括号访问元组的各个元素（再次记住，零指的是元组中的第一个元素——在这里是50）。

请记住，元组不能更改，正如我们之前讨论过的，所以如果你想修改返回的数据，最好使用列表。而且，正如我们所见，元组和列表在其他方面几乎具有相同的特性——所以在清单73中，你可以通过将第2行的圆括号替换为方括号，将元组改为列表。（你可能还想将第4行的名称改为'mylist'之类的，以避免混淆。）

因此，函数可以返回单个值、分别指定的多个值，或者元组、列表甚至字典。牢记我们之前讨论过的变量作用域，以便函数内部的变量不会读取其他地方使用的全局变量，你现在可以创建处理和返回大量数据的高级函数，所有内容都模块化良好，绝不会干扰主程序代码。不过，我们还可以用函数和数据做一些其他事情...

### 任意数量的参数

我们迄今创建的每个函数在定义时都采用特定数量的参数。回顾清单32：它接受一个参数，'name'。清单34接受两个参数，'x'和'y'。在大多数编程工作中，你会确切知道函数需要做什么以及应该接受多少个参数。但是，如果函数可以接受不同数量的参数——有时一个，有时几个，有时十个或更多——那通常很有用。

例如，考虑一个接受一系列数字并返回其平均值的函数。调用该函数的代码有时可能只想发送少量数字给函数，或者有时是一个较大的数据集。通过使用任意参数长度标记，即星号（*）符号，我们可以编写一个欣然接受不同数量参数的函数。这里我们可以看到它的实际运作：

![](img/1ce1cfa4b66d7134704755403865ddaf_69_0.png)

### 清单 74：

```
def average(*numbers):
    result = sum(numbers) / len(numbers)
    return result

x = average(10, 20, 30)
print(x)

x = average(10, 20, 30, 40, 50)
print(x)
```

星号将其变成一个元组

你可以看到，在我们的'average'函数中只有一个参数，名为'numbers'，但在其前面放置星号后，我们将其变成一个元组引用。因此，传递给函数的所有数字——无论数量多少——都被放入元组中。在第2行，我们使用几个内置例程生成这些数字的平均值：我们计算元组中所有数字的总和，然后除以元组的长度（即它包含的元素数量）。最后，在第3行，我们将该结果返回给调用代码。

在第5行和第8行，你可以看到我们两次调用'average'函数，每次传递不同数量的参数。多亏了元组引用，函数不会因此感到困惑，并欣然完成工作。但是，如果你想将元组或列表传递给函数，而不是像我们在第5行和第8行那样传递单独的值，该怎么办呢？

要做到这一点，你不能只是将元组或列表作为参数发送——这会让Python非常困惑，因为函数期望一系列独立的数字。相反，我们必须再次使用星号符号，但这次是在调用代码中。让我们看看清单75中这是如何工作的：

### 清单 75：

```
def average(*numbers):
    result = sum(numbers) / len(numbers)
    return result

mytuple = (10, 20, 30)
x = average(*mytuple)
print(x)

mylist = [10, 20, 30, 40, 50]
x = average(*mylist)
print(x)
```

在将元组项发送给函数之前解包它们

希望到这个时候，你开始对Python的结构和语法感到相当熟悉。不过，有些事情可能会让你困惑，比如符号偶尔被重复用于不同目的。例如，我们已经看到星号（*）可以表示乘法、任意函数参数和元组/列表解包。为什么要重复使用？Python设计师难道不能用别的东西，比如一个大的'MULTIPLY'关键字吗？这当然是可能的，但可以说这会让代码看起来相当丑陋。最终，上下文清楚地说明了每个符号的作用，因此它的作用变得自然而然。这很像人类语言，单词和声音的含义会根据上下文和句子中的位置而有很大不同，但我们（大多数时候）能理解它们。

这里第6行和第9行的星号告诉Python在将元组和列表发送给函数之前将其展开或“解包”为单独的项目。这是必不可少的，因为函数期望单独的数字，而不是另一种数据类型。如果没有星号，你会从Python得到“unsupported operand type(s)”消息，程序将无法工作——但有了星号，一切都很清楚，无论是对开发者还是对辛勤工作的Python解释器。

- 1. 如果字符串变量'mystring'包含'Hello'，你将如何引用包含字母'o'的元素？
- 2. 元组和列表之间有什么区别？
- 3. 如果'mylist'是一个名称列表，你想不区分大小写地对其进行排序，你会怎么做？
- 4. 如果你有一个名为'employees'的字典，如何删除键为'Bob'的项目？
- 5. 你将如何定义一个名为'summary'的函数，它接受任意数量的值在'data'中？





# 06. 保存你的结果

## 本节内容

- **将数据保存到文件** 72
  - 保存技巧和窍门
- **读取文本和二进制** 75
  - 处理结构化数据
  - 读取二进制文件
- **搜索文件** 79
  - 查找和更改位置
- **处理 Python 数据** 82
  - JSON 替代方案
- **挑战自己** 85

回到 20 世纪 80 年代初，许多家用电脑都没有提供加载或存储数据的方式。一旦你把机器从箱子里取出，就必须手动输入想要运行的任何程序或游戏——通常是从书籍或杂志上的清单中输入。对于小型程序，这并不算什么麻烦；事实上，手动输入程序是学习编程语言的好方法，就像我们在本书前面建议的那样。

不管怎样，大多数超出简单演示和游戏的程序都需要某种方式来加载和存储数据，而这正是我们将在本节中探讨的内容。如你可能已经从 Python 中习惯的那样，该语言内置了大量有用的例程和功能，使这一过程变得相当简单。

## 保存你的结果

### 将数据保存到文件

我们之前曾以字符串和数值变量的形式处理过数据——但如何将这些数据保存到磁盘上的文件中呢？你可能还记得本书前面提到的“内置函数的乐趣”小节，但我们在那里没有包含的一个函数是“open”。这是 Python 用于访问文件的函数，而且非常易于使用。我们只需要指定一个文件名，以及打开文件的模式。

我们使用单个字符参数来设置此模式：'r' 用于读取数据，'w' 用于写入数据（如果文件已存在则覆盖原文件），以及 'a' 用于将数据追加到现有文件的末尾。让我们看看清单 76 中是如何工作的：

```
LISTING 76:
1 myfile = open("hello.txt", "w")
2
3 myfile.write("Hello, world!")
4
5 myfile.close()
```

很简单，对吧？在第 1 行，我们打开一个名为 'hello.txt' 的文件——如果该文件不存在，Python 会从头创建一个空白文件。但是，如果它已存在，则会被打开，并且其中所有现有数据都会被删除，以便我们可以向其中写入新数据。这里的 'open' 返回一个文件对象，我们将其存储在 'myfile' 中。对象是我们将在本书后面介绍的主题，但它们就像是带有额外功能的超级增强变量。所以现在，只需将 'myfile'（或你为文件对象使用的任何名称）视为引用你打开的特定文件的一种方式。

在第 3 行，我们使用 'write' 告诉我们的 'myfile' 对象我们想要在其中存储一些数据。这就像典型的 'print' 命令一样，我们在括号和双引号中指定要存储的内容。因此，在这种情况下，我们将文本 'Hello, world!' 存储在文件中。不过，我们还没有完全完成——重要的是要告诉 Python 我们已经使用完这个文件，并希望确保所有数据都已完全保存并且文件已关闭。所以我们在第 5 行这样做，之后，除非再次打开它，否则我们无法对 'myfile' 对象做任何其他操作。

运行此程序，虽然屏幕上不会有任何输出，但你会在文件管理器中看到一个 'hello.txt' 文件与代码一起出现。在文本编辑器中查看它，它将按预期显示 'Hello, world!'！就这样——只需三行代码就将数据保存到了文件中！

```
C:\Users\mike\Desktop\codingmanual>python listing76.py
C:\Users\mike\Desktop\codingmanual>type hello.txt
Hello, world!
C:\Users\mike\Desktop\codingmanual>
```

使用 Windows 上的 'type' 命令（或 macOS 和 Linux 上的 'cat'），我们可以查看运行清单 76 后 'hello.txt' 中的内容。

### 保存技巧和窍门

请注意，我们使用的 'write' 函数只是将数据作为字符流保存到文件中——它不关心格式。所以看看当你这样做时会发生什么：

**LISTING 78:**

```
myfile = open("hello.txt", "w")
myfile.write("Hello, world!")
myfile.write("We're learning coding.")
myfile.write("Pretty cool, right?")
myfile.close()
```

你可能会预期这里的第 3、4 和 5 行会向我们的 'hello.txt' 文件添加单独的行，但实际上所有数据最终都会被捆绑在一起：'Hello, world! We're learning coding.'

### 处理文件错误

在清单 76 中，我们在与程序本身相同的文件夹（即目录）中创建了 'hello.txt' 文件，因此我们应该在那里拥有写入权限——换句话说，作为普通用户，我们应该被允许在那里保存文件。但是，如果你尝试在不允许的位置保存文件会发生什么呢？管理员（或你操作系统上的 'root' 用户）可以更改任何地方的文件，但是当你以普通用户帐户登录时，你可以更改的东西是有限的。这是为了防止恶意软件和其他可疑程序试图感染关键系统文件。

要了解这是如何工作的，请确保你以普通用户帐户登录，然后更改清单 76 第 1 行中的文件名：如果你在 Windows 上，将其更改为 'C:\Windows\hello.txt'——对于 macOS 或 Linux，使用 '/hello.txt'（开头的正斜杠）。在这两种情况下，我们都在修改程序，使其尝试将文件保存到普通用户无法触及的位置：Windows 上的特殊 C:\Windows 文件夹，或其他操作系统上的根 (/) 文件夹。现在，当你运行代码时，它会在第 1 行停止执行并出现 'Permission denied' 错误。

这很好——它防止我们的程序尝试造成任何损害。但是，通常你不希望程序仅仅在此阶段终止，而是希望它自行处理错误并继续。我们可以使用一种称为“异常处理”的技术来实现这一点，它看起来像这样：

**LISTING 77:**

```
try:
    myfile = open("C:\Windows\hello.txt", "w")
except OSError as err:
    print(err)
    print("Moving on...")
```

这是针对 Windows 的——如上所述，在 macOS 或 Linux 上将文件名更改为 '/hello.txt'。这里的 'try' 和 'except' 部分及其缩进代码，帮助我们在不终止程序的情况下捕获错误。Python 尝试第 2 行中的 'open' 代码，如果成功，则跳转到第 6 行的下一个主代码；但是，如果无法打开文件，则会生成一个 'OSError'，我们在第 3 行自行处理它。我们将确切的错误消息放入 'err' 并显示它，然后继续执行第 6 行的代码。

使用这种技术，你可以尝试执行文件操作，然后在失败时优雅地处理它们，而不需要 Python 直接关闭整个程序。例如，你可以要求用户提供另一个文件名，或者如果你要将数据保存到那里，可以要求他们插入外部设备。

很酷，对吧？要修复这个问题，我们可以添加我们在本书前面遇到的换行符 (\n)。将这些添加到我们想要在第 3、4 和 5 行保存的每个文本字符串的末尾——即在最终双引号之前——然后再次运行程序。这一次，每个 'write' 操作都会将文本存储在单独的行上。

在写入文件后使用 'close' 函数很重要，但是如果你在长段代码中同时处理多个打开的文件，并且不确定哪些文件需要在某些点关闭呢？有一个非常 Python 风格的解决方案，它使用——如你可能已经猜到的——缩进代码块。它看起来像这样：

**LISTING 79:**

```
1 with open('hello.txt', 'w') as myfile:
2     myfile.write('Hello, world!\n')
3     myfile.write("We're learning coding.\n")
4
5 print('Program ending.')
```

在这里，第 1 行中，我们像往常一样打开文件，但通过将其放在 'with' 关键字之后，并添加 'as myfile' 和冒号，我们设置了 'myfile' 以在随后的缩进代码中使用。'myfile' 只会在缩进代码块的生命周期内存在——很像我们在本书前面探索的局部变量。因此，在第 2 和 3 行，我们向文件写入一些数据，但然后代码块结束。这里发生了什么？Python 在继续执行第 5 行之前会自动关闭文件。一旦缩进停止且代码块结束，我们就无法再访问 'myfile' 了（除非我们重新打开它）。

> **提示**
>
> 如果你想将数据写入现有文件的末尾，而不先删除其内容，请在调用 'open' 时使用 'a'（追加）作为写入模式参数。要尝试此操作，请编辑清单 79，将第一行中的 'w' 改为 'a'，然后运行程序几次。当你现在查看 'hello.txt' 文件的内容时，你会发现每次运行程序时，它都会继续在文件末尾添加行。

![](img/1ce1cfa4b66d7134704755403865ddaf_75_0.png)

![](img/1ce1cfa4b66d7134704755403865ddaf_75_1.png)





## 读取文本和二进制

现在我们已经处理好了保存数据的问题，让我们来看看如何从磁盘加载数据。访问文件的实际过程非常相似，我们可以优雅地处理错误（例如文件丢失），方法是使用本节前面“处理文件错误”框中描述的 'try' 和 'except' 功能。以下是访问文件以读取数据的方法：

```
LISTING 80:
1 try:
2 myfile = open("hello.txt", "r")  # Open in read-only mode
3 print("File opened")
4 except OSError as err:
5 print("File couldn't be opened.")
6 print(err)
```

因此，如果你在与本程序代码同一目录下有一个 'hello.txt' 文件并运行它，你应该会看到 'File opened' 消息。不过，尝试将第 2 行中的文件名更改为不存在的文件，你会发现从第 4 行开始的异常处理程序会立即生效。总的来说，这里有一种合理的打开文件以读取数据的方法，以防出现问题时有备用方案。

现在让我们来看看如何从文件中提取数据并使用它。对于此示例，请确保 'hello.txt' 包含几行文本——内容无所谓。只需输入三四行可供 Listing 81 中程序使用的文本即可：

```
LISTING 81:
1 try:
2 myfile = open("hello.txt", "r")
3 # Go through each line in the file
4 for text_line in myfile:
5 print(text_line, end="")  # Don't add newline characters
6 myfile.close()
7 except OSError as err:
8 print("File couldn't be opened.")
9 print(err)
```

这里我们以只读模式打开 'hello.txt' 文件，然后在第 4 行启动一个 'for' 循环。该循环只是遍历文件中的每一行文本，在每次循环迭代中将每一行放入 'text_line' 变量中。因此，如果 'hello.txt' 包含三行文本，该循环将运行三次——首先是文本第 1 行，然后是第 2 行，最后是第 3 行。

请注意我们 'print' 函数调用中的额外 'end' 参数；我们早在 Listing 42 中就使用过它，用来阻止 'print' 在显示的每一行后添加换行符。由于文本文件本身已经包含换行符，因此这里不需要 'print' 再添加自己的换行符（否则会出现双倍行距——尝试删除 'end' 参数看看）。

## 一次性读取整个文件

在 Listing 81 中，我们通过创建 'myfile' 对象并在 'for' 循环中逐行提取行来处理文本文件。但是，如果你想一次性读取整个文件，有哪些选项呢？向 'hello.txt' 添加一些随机文本行，然后尝试以下内容：

```
LISTING 82:
1 text_data = open("hello.txt", "r").read()
2
3 print(text_data)
```

这里第 1 行末尾的 'read()' 告诉 Python 从文件中读取所有数据，并将其放入 'text_data' 字符串变量中。这是原始数据，因此包括换行符以及在普通文本意义上不可见的其他字符。此外，一旦 Python 以这种方式读取了文件，它会自动关闭文件，因此你不需要手动关闭。

如果你想一次性读取整个文件，但需要将数据拆分为单独的行，这也是可能的。要实现这一点，请将 Listing 82 第 1 行中的 'read()' 更改为 'readlines()'，它返回一个列表而不是简单的文本字符串。然后你可以像这样遍历列表：

```
LISTING 83:
1 text_list = open("hello.txt", "r").readlines()
2
3 for line in text_list:
4 print(line, end="")
```

因此，一旦这里执行了第 1 行，'text_list' 就是一个包含文件中所有行的列表。因此，'text_list[0]' 包含第一行，'text_list[1]' 包含第二行，以此类推。使用 'for' 循环，我们可以遍历文件中的所有行，在此示例中将它们打印出来（并向 'print' 添加 'end' 参数，以避免在文件中已有的换行符之上再打印额外的换行符）。

在逗号处拆分行，这会以列表形式给出结果。然后我们可以使用此列表的内容来填充 'employee' 字典。听起来很难？实际上做起来相当快，如 Listing 84 所示：

## 使用结构化数据

如果你的程序只需要处理简单的纯文本行，那么恭喜你——你现在拥有所需的所有工具和技能！但有时你需要处理更多结构化数据，提取所需的部分而忽略其余部分。让我们来看看历史悠久的逗号分隔值（CSV）格式，它常用于在不同电子表格程序之间交换数据。在 CSV 文件中，每一行就像电子表格中的一行，每一列都由逗号分隔。

让我们回到我们的员工目录示例。在 Python 程序所在的同一文件夹中创建一个名为 'data.txt' 的新文本文件，并将以下内容放入其中：

```
Mike, 1234
Bob, 4567
Steve, 8910
```

这就是三行，每行包含一个姓名和一个分机号，由逗号分隔。这是一个简单的 CSV 文件——现在我们将探讨如何在 Python 代码中处理它。

我们希望程序读取此文件，遍历每一行，并为每一行获取两条信息（姓名和号码）。我们可以通过拆分

![](img/1ce1cfa4b66d7134704755403865ddaf_77_0.png)

### LISTING 84:

```
1 employees = {}
2 try:
3     myfile = open('data.txt', 'r')
4     for text_line in myfile:
5         mylist = text_line.split(',')
6         employees[mylist[0]] = int(mylist[1].rstrip())
7     myfile.close()
8     print(employees)
9 except OSError as err:
10     print('File couldn't be opened.')
11 print(err)
```

这里我们创建一个空字典，然后打开先前创建的 'data.txt' 文件。在第 6 行，我们启动一个 'for' 循环，遍历文件中的每一行。每处理一行时，我们在第 7 行执行一个 'split' 操作：这会根据逗号的位置将 'text_line' 的内容拆分为多个部分，并将结果作为列表返回。

因此，当第 7 行正在处理 'text_line' 变量中的 'Mike, 1234' 时，'split' 操作将 'Mike' 放入 'mylist[0]'（列表中的第一个项目），并将 1234 放入 'mylist[1]'。逗号本身会被 'split' 操作丢弃。这一切都很好——我们已经成功读取数据，并将其解析为比纯文本更结构化的格式。

接下来呢？在第 8 行，我们通过将姓名（键）和号码（值）放入字典来填充它。如前面所见，要向字典添加项目，我们只需提供键和值——不需要执行任何特定的插入函数。因此，在循环的第一次迭代中，我们将 'mylist[0]'（'Mike'）作为键添加到字典中，并将 'mylist[1]'（1234）作为其值，使用 'int' 将其从文本字符串转换为适当的整数。

请注意这里对值的 'rstrip()' 操作——它会从数字末尾删除多余数据（例如换行符）。我们其实不需要这样做，因为 Python 足够智能，能够从字符串中提取数值并忽略多余内容，但在使用前清理数据仍是良好做法。

总之，当 'for' 循环完成后，文件中的所有三行都已处理，我们的字典也已填充。我们通过关闭文件并在屏幕上显示字典内容来结束，以便你可以查看是否正确。这是一个使用 Python 将纯文本文件解析为可用于处理的数据格式的非常实用的示例，你可以在自己的程序中对其进行扩展。

### 提示

得益于 Listing 84 第 7 行中使用的 'split'，我们还可以处理许多其他类型的数据。例如，逗号分隔文件的常见替代方案是制表符分隔文件。编辑 'data.txt'，不要使用逗号来分隔姓名和号码，而是按制表符键。然后编辑第 7 行，将 'split' 中的 ',' 部分更改为 '\t'（反斜杠-t）。这告诉 Python 在遇到制表符字符时拆分数据，因此你会得到相同的结果。如你所见，'\t' 和 '\n' 是表示文本文件中通常不可见但用于添加间距的字符的有用方式。

## 读取二进制文件

虽然文本文件非常适合读取、处理和存储人类可读的数据，但在某些情况下，你可能还需要处理二进制数据。这是计算机眼中的数据——一系列数字——通常对我们人类的眼睛来说并不有意义。例如，考虑网站上的图像：它是一个由数百或数千个数字组成的文件，描述每个点的颜色、图像的宽度、使用的颜色数量等等。你的网络浏览器读取图像文件中的二进制数据，对其进行处理，并将其转换为屏幕上正确的点序列。

图像文件理论上可以用人类可读的文本创建，包含无数行类似“在 X 和 Y 坐标处放置一个红点”的内容，但这将极其浪费且耗时。因此，改用二进制。在你的网络浏览器中，访问任何网站并将一张小图片保存到硬盘（右键单击并选择“另存为”）。将其与你的 Python 程序一起保存为 'image.dat'——在这种情况下，我们不关心扩展名或文件格式。只需确保图片小于 100KB，以免 Python 处理时间过长！

接下来，输入并运行以下程序：

### LISTING 85:

```
### Read file in binary mode
1 mydata = open("image.dat", "rb").read()
2     # Go through each byte in the file
3 for x in mydata:
4     print(x, end=" ")
    # Print value of each byte
    # (followed by a space)
```

在这种情况下，我们以 'rb'（读取二进制）模式打开文件，然后使用 'for' 循环遍历其中的每个字节。但是，什么是字节？它是表示文件中单个数据片段的最简单方式。一个字节可以包含 0 到 255 之间的值——在此基础上，1024 个字节是一个千字节，1024 个千字节是一个兆字节，1024 个兆字节是一个吉字节。

因此，如果你下载的图像文件正好是 3 千字节（KB），它将包含 3 乘以 1024 或 3072 个字节——即 3072 个 0 到 255 之间的数字。在 Listing 85 的 'for' 循环中，我们遍历文件中的每个字节并在屏幕上显示其数值。如果我们尝试以文本格式打印 'image.dat' 的内容，屏幕上只会显示毫无意义的数据和奇怪的字符，因为该文件不打算作为纯文本处理。通过以人类可读的格式显示数字，我们可以看到每个字节包含什么，即使这些值目前对我们来说意义不大。

对于大文件，你可能不想一次性全部读取——尤其是在试图节省内存时。可以按需从文件中加载单个字节，尽管这稍微复杂一些：

![](img/1ce1cfa4b66d7134704755403865ddaf_78_0.png)





清单 86:

```
with open("image.dat", "rb") as myfile:
    # Read one byte from the file
    byte = myfile.read(1)
    # If it's an empty byte, we've reached the end of the file
    while byte != b"":
        # Display numeric value for content of byte
        print(ord(byte), end=" ")
        # Continue reading until file ends
        byte = myfile.read(1)
```

在第2行，'read' 操作从文件中读取一个字节，并返回一种称为字节对象的特殊数据类型。我们需要使用特定的格式来处理它，因此在第3行我们检查它是否为空，在引号前使用 'b' 以明确我们正在处理字节。如果字节为空，则表示已到达文件末尾——因此循环停止。否则，在第4行和第5行，我们使用 'ord' 以人类可读的格式打印字节中包含的值，从文件中获取另一个字节并继续循环。

这里我们正在进入相当高级的领域，归根结底，你对二进制数据的用途将完全取决于你最终编写的具体程序。解释如何解析各种图像、声音和视频格式远远超出了本书的范围（仅其中许多格式的规格说明就比这本指南还要大！），但现在你已经掌握了基础知识，以后可以随时研究特定文件格式的结构。

## 从命令行获取文件名

到目前为止，我们一直在使用硬编码到程序中的文件名。但在许多情况下，你希望用户提供文件名，通常是在运行程序时。例如，如果用户输入 'python test.py data.txt'，那么他/她正在将 'data.txt' 作为额外参数提供，告诉程序处理它。那么，我们如何在 Python 代码中获取这些信息呢？嗯，我们需要向操作系统（OS）寻求一些帮助。操作系统可以告诉刚刚启动的 Python 程序在命令行中给出了哪些额外参数。为此，我们告诉 Python 我们需要访问一些系统（'sys'）信息，将所有命令行参数（又称 'arguments'）放入一个我们可以使用的列表中。这就是我们在这里所做的：

清单 87:

```
import sys

if len(sys.argv) == 1:
    print("No filename specified")
    sys.exit()

try:
    infile_data = open(sys.argv[1], "r").read()
    print(file_data)
except OSError as err:
    print("File couldn't be opened.")
    print(err)
```

在第1行，我们将一个附加的 Python 功能块导入到程序中，这使我们能够访问一些系统信息和服务。（我们将在本书后面详细介绍 'import' 到底做什么，敬请期待！）完成此操作后，'sys.argv' 包含用户在运行程序时在命令行中输入的参数列表。这里有一点非常重要需要注意：列表中的第一个项目，'sys.argv[0]'，是程序本身的名称——即 'test.py' 或 'listing87.py' 或你为其命名的任何名称。这意味着用户在 'python test.py' 之后输入的第一个实际文件名最终会出现在 'sys.argv[1]' 中。如果用户在运行程序时添加了更多参数，它们将出现在 'sys.argv[2]'、'sys.argv[3]' 等等中。因此，为了查明用户是否提供了额外的文件名参数，我们在第2行进行检查：如果 'sys.argv' 列表中只有一个项目，那只是 Python 程序本身的名称，这意味着用户没有指定文件名。在这种情况下，我们打印一条消息并退出回到操作系统（错误代码为1，以防操作系统需要它——我们通常用1表示错误，0表示程序运行成功后退出）。但是，如果 'sys.argv' 列表中有多个项目，则意味着用户添加了一个文件名；如前所述，这将出现在 'sys.argv[1]' 中。因此，从第7行开始，我们尝试打开和读取此文件，如果文件无法读取或不存在，则会出错退出。

![](img/1ce1cfa4b66d7134704755403865ddaf_80_0.png)

## 保存你的结果

### 在文件中搜索

如果你需要在文件中查找特定信息，Python 提供了几种方法。首先，创建一个名为 'data.txt' 的纯文本文件，包含以下四行内容：

```
Fly me to the moon
Let me play among the stars
Let me see what spring is like
On a Jupiter and Mars
```

假设你的程序需要找出单词 'spring' 在这个文件中的位置。如果我们逐行检查，可以使用以下方法：

清单 88:

```
1 text_list = open("data.txt", "r").readlines()
2
3 for counter, line in enumerate(text_list):
4

5 loc = line.find("spring")
6

7 if loc != -1:
8     print("Found on line", counter + 1, "position", loc)
```

我们在清单59中介绍过 'enumerate'，它允许我们遍历列表的同时跟踪当前处于哪个项目。因此，在这个循环的第一次迭代中，'counter' 包含 0 —— 指的是 'text_list[0]'，即文件中的第一行。在下一次迭代中，'counter' 变为 1，以此类推。并且在每次循环迭代中，文本内容都会放入我们的 'line' 字符串变量中。

代码的第4行在这里起到了关键作用：它在 'line' 字符串变量中搜索文本 'spring'，如果找到，则返回其位置（即在多少个字符之后）。如果找不到 'spring'，'loc' 将获得值 -1。因此，我们可以在第6行检查这一点，然后在第7行打印位置（如果找到了 'spring'）。

> **提示**
> 想要在搜索时忽略大小写吗？这也是可能的：最佳方法是在数据文件的小写版本中搜索小写字符串。这样，所有内容都变为小写，因此会找到所有匹配项。为此，请将清单88第4行中的 'line.find' 修改为：'line.lower().find' —— 这会生成 'line' 中文本的小写版本。（请注意，这并不会永久更改 'line' 的内容——仅用于此次比较。）之后在括号内使用小写字符串，你就可以不区分大小写地查找数据。

请注意，在这种情况下，我们将 'counter' 变量加1，因为尽管正如我们所知，Python 从零开始计数列表中的项目，但人类倾向于从1开始计数文本行。所以试着运行这段代码，更改第4行中要搜索的内容，然后查看结果。

![](img/1ce1cfa4b66d7134704755403865ddaf_81_0.png)

## 查找并更改你的位置

让我们暂时回到二进制文件——具体来说，就像我们在清单86中所做的那样，一次加载一个字节。在处理文件的过程中，Python 会跟踪我们正在读取的确切字节，即我们在文件中的位置。我们可以让 Python “告诉”我们这些信息，并且如果需要，确实可以跳转到文件中的不同位置。

在以下示例中，我们再次使用 'image.dat' 文件。我们要求用户输入一个数字（0到255之间），我们的程序将显示文件中哪些字节包含该数字——换句话说，该数字出现在文件中的哪个位置。此外，我们要求用户输入一个 'offset'，即我们开始搜索的位置。因此，如果文件大小为100KB，即大约100,000个字节，如果我们为 offset 输入50,000，Python 将只在该点之后开始搜索（文件的后半部分）。让我们看看这是如何工作的：

清单 89:

```
1 num = int(input("Enter a number to find in
2 image.dat: "))
3 offset = int(input("Enter an offset to search from: "))
4

5 with open("image.dat", "rb") as myfile:
6     myfile.seek(offset)

7

8 byte = myfile.read(1)
9 while byte != b"":
10     if ord(byte) == num:
11         print(num, "found at position", myfile.tell() - 1)
12     byte = myfile.read(1)
```

这里一小段代码中包含了大量功能，所以让我们逐一分析。首先，我们从用户那里获取两个整数数值——要搜索的数字，以及搜索应开始的文件中的 offset。接下来，我们以只读二进制模式打开 'image.dat'，然后在第5行，我们 'seek' 或跳转到用户指定的位置。第一次测试此程序时，请为 offset 使用 0（零），然后尝试更改它以查看其带来的差异。

在第7行，我们从文件当前 offset 处读取一个字节，并将其存储在我们的 'byte' 变量中，为接下来的循环做准备。请注意，每次使用 'read' 时，Python 都会更新其针对文件的内部位置计数器。当我们想要知道这个位置时，我们要求 Python “告诉”我们，如第10行所示。由于 'read' 会递增位置，因此在第10行使用 'tell' 时，其位置现在位于找到数字之后。所以我们从结果中减去1，以获得找到数字的真实位置。

尝试搜索0到255之间的任何数字，这个程序将向你显示确切哪些字节包含这些数字。然后尝试更改 offset 以删除早期字节中的结果。

> **提示**
> 你知道 'seek' 会更改文件中后续 'read' 操作的当前位置。但是，如果你想回到文件开头并从那里重新开始读取呢？答案很简单：只需将 offset 指定为零——即使用 'myfile.seek(0)'。





让我们用一个相当高级（但可能有用）的技巧来结束本小节，将其添加到你的 Python 技能集中。在清单 89 中，我们搜索字节——即 0 到 255 之间的数字——但许多程序处理的数字要大得多。鉴于所有文件都由字节组成，它们如何表示大于 255 的数字？答案是：它们一次处理多个字节。一个字节可能包含，比如说，24，而接下来的字节包含 183。把它们放在一起，你就得到了一个更大的数字。（请注意，这个更大的数字不仅仅是字节的总和——情况比这更复杂。在这里，我们只专注于搜索。）

两个字节合起来可以包含 0 到 65535 之间的数字。所以，如果我们想修改清单 89 来处理双字节数字（通常称为“字”），我们需要做一些改变。首先，我们需要一次读取两个字节而不是一个；此外，我们需要告诉 Python 当这两个字节被合并为一个数字时该如何解释它们：

### 清单 90:

```
num = int(input("Enter a number to find in image.dat: "))
with open("image.dat", "rb") as myfile:    # Read two bytes
    bytes = myfile.read(2)
while bytes := myfile.read(2):
    # Convert result into integer number
    if int.from_bytes(bytes, byteorder="little") == num:
        print(num, "found at position", myfile.tell()-2)
        bytes = myfile.read(2)
```

为了保持此清单的简洁，我们删除了在清单 89 中使用的偏移量代码部分。在第 4 行，我们读取两个字节而不是一个，并将它们存储在我们的 'bytes' 变量中。然后，在第 6 行，我们要求 Python 创建这两个字节的整数表示，以便与我们的 'num' 变量进行比较。

现在，将两个（或更多）字节合并为一个数字的方法因 CPU 架构而异。这是另一个话题（如果你感兴趣，可以在网上搜索“字节序”），但这可能会相当复杂，所以我们所需要做的就是在从字节生成整数时将字节顺序设置为“小端”——这是 32 位和 64 位 PC 及 Mac，以及大多数 Raspberry Pi 设置的常规做法。

最后，我们在第 7 行显示位置。请记住，此时 'tell' 返回的是我们要查找的数字之后的位置，因为 'read(2)' 在返回数据后将位置向后移动了两个字节，所以我们需要在这里减去 2 才能得到找到数字的原始位置。

你可能会好奇，为什么字节和字包含这样不寻常的值。为什么字节的最大值是 255，而字的最大值是 65535？要理解这一点，你需要深入研究二进制计数系统。这是超出本书范围的主题，对于绝大多数 Python 编程工作来说也不需要，但如果你感兴趣，可以查看 http://ryanstutorials.net/binary-tutorial/ —— 或者尝试在网上搜索“二进制入门”或类似的术语。

![](img/1ce1cfa4b66d7134704755403865ddaf_82_0.png)

## 保存你的结果

### 处理 Python 数据

回到清单 84，我们研究了以逗号分隔值（CSV）格式加载结构化数据。当你需要处理文本和数字时，可以在程序中使用这种方法，但将数据切割并组织成正确的格式可能有点麻烦。如果你只是想快速将一些 Python 数据保存到磁盘，稍后再读取呢？幸运的是，有一种优雅的方法可以做到这一点——它叫做“腌制（pickling）”。

是的，这个名字很奇怪，但别在意：pickling 是将 Python 数据对象（如列表或字典）转换为可存储在文件中并能快速读回的紧凑二进制形式的过程。与纯文本文件相比，它有一些缺点——即你无法在常用文本编辑器中直接编辑腌制后的 Python 数据——但它非常易于使用，不需要任何复杂的解析技术。它的工作原理如下：

### 清单 91:

```
import pickle

employees = {"Bob": 1234, "Steve": 5678, "Mike": 9012}

with open("employees.p", "wb") as myfile:
    pickle.dump(employees, myfile)
```

如前所述，我们将在本书稍后介绍 ‘import’ —— 在这里我们只需要知道，我们向 Python 程序添加了腌制数据的功能。因此，我们创建一个字典，然后打开（如果不存在则创建）一个名为 ‘employees.p’ 的文件，以二进制写入模式 (‘wb’) 进行写入。你可以在这里使用任何喜欢的文件名；我们建议添加 ‘.p’ 扩展名以保持一致性，这样你总是知道 ‘.p’ 文件包含腌制后的数据。

试着运行这个程序——当然，它不会显示任何内容，但你会在代码旁边得到那个 ‘employees.p’ 文件。现在用 macOS 或 Linux 上的 ‘less employees.p’ 查看该文件，或者在 Windows 上将扩展名重命名为 ‘.txt’ 并尝试在记事本中打开它。你看到了什么？大部分是乱码，也许夹杂着一些人类可读的数据，比如字典中的名称。这种格式是为 Python 优化的，即使它在我们看来毫无意义。

![](img/1ce1cfa4b66d7134704755403865ddaf_83_0.png)

> 如果你在运行清单 91 后尝试查看 ‘employees.p’ 的内容，你会看到一些奇怪的字符——这是因为它是二进制数据，不是供我们这些凡人阅读的。

我们已经看到 pickle 的 ‘dump’ 例程用于保存数据——但加载呢？让我们从刚才创建的 ‘employees.p’ 文件中取回字典：

### 清单 92:

```
import pickle

with open("employees.p", "rb") as myfile:

    employees = pickle.load(myfile)

print(employees)
```

这次，我们以二进制读取模式打开文件（因此第 3 行是 ‘rb’），然后使用 pickle 的 ‘load’ 例程提取数据并将其放入 ‘employees’ 中。从现在起，‘employees’ 是一个字典，我们可以像往常一样检查和操作它——并且，如前所述，腌制也可以用于列表。

## JSON 替代方案

如果你近年来一直关注 Web 开发领域，你可能已经听说过 JSON，也称为“JavaScript 对象表示法”。这是一种用于存储数据的纯文本格式，在 Web 开发者中变得非常流行——很大程度上是因为 JavaScript 在 Web 浏览器和 Web 服务器上都很火。JSON 让你以易于在 JavaScript 中处理的方式存储数据，而 Python 包含一个用于处理它的模块。

事实上，它几乎和腌制一样。以下是保存字典的方法：

### 清单 93:

```
import json
employees = {"Bob": 1234, "Steve": 5678, "Mike": 9012}

with open("employees.json", "w") as myfile:
    json.dump(employees, myfile)
```

此代码与清单 91 的主要区别在于，我们将 'json' 功能导入程序，并且在打开文件进行写入时，我们只使用 'w' 表示纯文本——没有 'b'，因为我们不是在写入二进制数据。JSON 是纯文本且人类可读（尽管复杂的数据手动处理起来可能比较困难），如果你在运行此程序后查看 ‘employees.json’ 的内容，你可能会惊讶...

> **提示**
> 在清单 93 中，我们展示了如何将 Python 对象的 JSON 表示保存或“转储”到文件中。但如果你只是想在屏幕上显示 JSON 版本，也许是为了调试目的，该怎么办？为此，请使用 'json.dumps'，额外的 's' 指的是字符串——换句话说，生成一个包含 JSON 数据的字符串。例如，如果你在清单 93 中添加 'print(json.dumps(employees))'，你就会看到这一点。如果你有大量数据并希望使其更易于阅读，可以添加缩进，如下所示：'print(json.dumps(employees, indent=4))'，这将以四个空格的倍数添加缩进。

它看起来就像第 3 行的字典定义！（好吧，项目的顺序可能略有不同。）Python 的列表和字典与 JSON 在格式上有很多共同点，但也存在一些细微差别，因此务必始终转换为正确的格式，而不要仅仅因为看起来相似就假设可以读取数据。

要加载 JSON 数据，请使用与清单 92 相同的过程，相应地将 'pickle' 改为 'json'，并以文本读取模式 ('r') 打开文件。但让我们也看看读取更复杂 JSON 数据的示例，其中项目包含多个子项。

以下是一个在线商店目录的 JSON 列表，包含两个项目——两者都是视频游戏控制台。第一个项目的标识符或 'id' 为 1，名为 SNES（超级任天堂，如果你还记得的话！），价格为 199。此项目还包含一个捆绑的 'games' 子列表——即 'Mario' 和 'Zelda'。

与此同时，第二个项目的 'id' 为 2，是一款带有价格和捆绑游戏的世嘉 Mega Drive。

```
[
    {
        "id": 1,
        "name": "SNES",
        "price": 199,
        "games": [
            "Mario",
            "Zelda"
        ]
    },
    {
        "id": 2,
        "name": "Mega Drive",
        "price": 149,
        "games": [
            "Sonic",
            "Columns"
        ]
    }
]
```

如果你从 Haynes 网站 http://haynes.com/en-gb/codingmanual 下载了包含所有清单的 zip 文件，你会在 'data.json' 中找到此数据。请注意此处的缩进：它不是必需的，但有助于显示数据的结构。

由于此数据是项目列表，我们使用方括号打开。每个项目都像 Python 字典，因此它们使用花括号打开和关闭——我们用逗号分隔项目，如你在中间位置所见。对于每个项目中的 'games' 字典条目，我们有



列表，因此使用方括号。总的来说，它与我们之前使用过的 Python 数据结构非常相似，希望你能不费太多周折就理解它。

下面是一个读取此 'data.json' 文件的程序，返回数据中第一个项目的价格（请记住，我们从零开始计数项目，因此第一个项目是 SNES）：

清单 94：

```python
import json
with open("data.json", "r") as myfile:
    mydata = json.load(myfile)
print(mydata[0]["price"])
```

从项目零获取 'price' 字典键的值

第 6 行在这里完成了所有神奇的操作：我们使用多组方括号来缩小数据范围。第一组告诉 Python 查看数据中的第一个项目（项目零），第二组告诉它获取该项目中 'price' 键的值。但让我们尝试一个更实际的例子——如何编写一个程序，提示用户输入一个 ID，然后相应地打印该项目的详细信息？

清单 95：

```python
import json
with open("data.json", "r") as myfile:
    mydata = json.load(myfile)
id_to_find = int(input("Enter an item ID: "))
result = [myitem for myitem in mydata if myitem["id"] == id_to_find]
if len(result) > 0:
    print("Name:", result[0]["Name"])
print("Price:", result[0]["price"])
print("Games:", end=" ")
for games in result[0]["games"]:
    print(games, end=" ")
print()
else:
    print("Not found!")
```

![](img/1ce1cfa4b66d7134704755403865ddaf_85_0.png)

```
C:\Users\mike\Desktop\codingmanual>python listing95.py
Enter an item ID: 1
Name: SNES
Price: 199
Games: Mario Zelda

C:\Users\mike\Desktop\codingmanual>python listing95.py
Enter an item ID: 123
Not found!

C:\Users\mike\Desktop\codingmanual>
```

下面是运行清单 95 并搜索项目时发生的情况，此时已将 JSON 数据转换为字典列表。

### 提示

虽然 JSON 在近年来变得非常流行，但许多应用和服务仍在使用老派可靠的 XML：可扩展标记语言。XML 的外观和工作方式与 HTML 非常相似，但它可以用于以结构化且可查看的格式存储多种类型的数据。在 Python 程序中使用 XML 的最简单方法之一是通过 Untangle 模块，该模块在 http://docs.python.org/guide/untangle/latest/scenarios/xml/ 中有描述。它将 XML 转换为 Python 数据对象，然后你可以使用该对象来访问节点和属性。

哇——这是一个相当复杂的程序，但它让我们学到了很多关于搜索和处理更复杂结构化数据的知识。这里最重要的一点是，'data.json' 包含一个单一列表，由方括号表示，而该列表又包含两个字典：一个用于 SNES，一个用于 Mega Drive。

因此，在从用户处获取 ID 后，我们在第 8 行执行搜索魔法。这对我们来说是一种新技术，但它被称为“列表推导式”，可以让我们从一个列表生成另一个列表。我们知道从文件加载的 'mydata' 列表包含两个字典——因此第 8 行生成一个新列表，其中包含 **仅** 那些 'id' 键值与我们从用户处获取的数字匹配的字典。

但这是如何工作的呢？嗯，我们希望包含匹配字典条目的列表存储在 'result' 中，因此我们将其放在行首。然后我们用方括号打开一个列表，但与通常的一系列项目不同，我们在列表内部执行一个 'for' 循环！'for myitem in mydata' 部分遍历数据中的每个项目（每个字典），并将内容存储在 'myitem' 中。'if' 部分每次都会检查 'mydata' 中的 'id' 键，看它是否与 'id_to_find' 数字匹配。如果匹配，我们就将 'myitem' 返回到 'result'——这就是该行中第一个 'myitem' 所做的事情。

这些列表推导式乍一看可能相当难以理解，但将它们拆分成单独的部分会有所帮助：开头有 'myitem'，即返回到 'result' 的数据。还有 'for myitem in mydata' 循环，以及 'if myitem...' 比较。因此，在单行中有三件事在同时进行——全部被打包在一起。

最后，我们根据键打印相应的字典值。因为 'result' 是一个包含单个字典的列表，我们需要使用 'result[0]' 来引用列表中的该字典。与往常一样，真正熟悉代码的最佳方法就是动手尝试——试着修改 JSON 文件中的数据，添加新项目，并搜索其他值（例如 price）。有了这些知识，你已经可以开始构建相当高级的数据处理工具了。

## 挑战自己

- 1. 在 Python 中，用什么字符序列来表示换行符？
- 2. 以二进制模式打开文件进行写入时，使用什么代码？
- 3. 从文件读取二进制字节时，使用什么命令切换到文件中的特定位置？
- 4. 当两个字节组合成一个字时，它们可以包含的值范围是多少？
- 5. 如果用户在运行我们的程序时输入了文件名参数，我们如何在代码中访问它？

# 07.

## 进一步使用模块

### 本节内容

- 什么是模块？88
  - 来自 'sys' 的更多好东西
- 随 Python 捆绑 90
  - 'os' 模块
  - 'time' 模块
  - 'math' 和 'random' 模块
  - 'socket' 模块
- 实用额外模块 95
  - 使用 Pillow 进行图像处理
  - 使用 Pygame 编写游戏
  - 使用 Tkinter 开发图形用户界面 (GUI) 应用程序
- 挑战自己 101

到这个阶段，你的 Python 知识已经变得相当高级了——事实上，你已经掌握了该语言的大部分核心功能。你可以对数据执行数学运算，获取用户输入，设置循环和条件，构建自己的函数，读取和保存文件，处理列表和字典，以及更多内容。

所有这些都可以使用标准的“开箱即用”Python 安装来实现，但该语言的功能远不止于此。为了保持低内存需求和高性能，Python 不会在未明确请求的情况下预加载额外功能。核心语言精简高效，这意味着它可以在非常普通的硬件上运行。事实上，Python 常常在嵌入式设备中承担繁重的工作。也许你一直垂涎的那款崭新的联网冰箱，就是使用 Python 脚本来订购杂货的...

## 进一步使用模块

### 什么是模块？

简单来说，模块是存储在单独文件中的一段 Python 代码。当你想要使用该文件中包含的函数和数据时，你会将其“导入”到自己的 Python 代码中。我们在上一节已经这样做过几次了——例如，当我们使用 'import sys' 来访问系统服务，以及使用 'import json' 以便调用处理 JSON 数据的函数时。'sys' 和 'json' 模块包含在标准 Python 安装中，因此我们需要时随时可用。

你可能会问：我们程序员为什么必须在代码开头手动“导入”这些模块？Python 自己不能完成所有艰苦的工作吗？嗯，如前所述，Python 默认力求内存友好。它无法预先猜测你在特定程序中可能需要哪些功能，如果每次运行程序时都加载所有包含的模块，将占用更多内存。因此，Python 的方法是提供基础功能，仅在代码明确请求时才加载额外功能。

让我们更详细地看一下模块，特别是 'sys'，我们在清单 87 中使用过它。在那里，'sys' 模块为我们提供了两个有用的东西：命令行参数（又称“参数”），以及一个名为 'exit' 的函数，用于以错误码或成功码终止程序，该代码随后交还给操作系统。请注意，当我们使用 'import sys' 时，随后在使用其功能时都必须指定 'sys'，例如 'sys.argv' 或 'sys.exit'。导入模块还有另一种方法，如下所示：



**提示**

Python 安装自带的模块文档非常详尽，至少作为参考是足够的——但在自学时，文档就不那么出色了。（这就是本书的作用！）但为了日后参考，如果你需要获取模块提供的数据和函数列表，可以在 https://docs.python.org 上查到。例如，‘sys’ 的文档位于 https://docs.python.org/library/sys.html —— 有些地方非常技术化，但如果你需要确切了解函数接受或返回什么参数，它会有所帮助。

### 清单 96:

```
from sys import argv, exit

if len(argv) == 1:
    print("No filename specified")
    exit(1)
```

这与清单 87 中的前五行完成相同的工作，但第一行使用 ‘from’ 来非常明确地选择我们想要的功能：‘argv’ 和 ‘exit’。然后我们可以直接使用它们，而无需在前面加上 ‘sys.’。在某些情况下这很有用，但为了保持一致性，在本节中我们将使用 ‘import sys’ 方式，以明确哪个模块提供哪些功能。

### 来自 ‘sys’ 的更多好东西

‘sys’ 模块还提供了一些我们可以在程序中使用的实用额外功能。如果你想确定运行代码所使用的操作系统，可以使用 ‘sys.platform’ —— 它包含一个字符串，Windows 为 ‘win32’（即使是 64 位版本的 Windows），Linux 为 ‘linux’，macOS 为 ‘darwin’。（Darwin 是苹果公司在 2000 年赋予 macOS 开源内核的名称。）

还有 ‘sys.version_info’，它是一个元组，包含：主版本号、次版本号、微（或修订）版本号以及发布级别。例如，如果你运行的是 Python 3.5.2，主版本是 3，次版本是 5，微版本是 2。一般来说，当 Python 开发者对语言进行重大更改时，会提升主版本号；较小的更改和新功能会增加次版本号。微版本仅用于修复错误和安全补丁。

发布级别是一个字符串，包含 ‘alpha’、‘beta’、‘candidate’ 或 ‘final’。前三个表示仍在开发者处理中的 Python 版本——因此，如果你想确保程序仅在稳定、正式发布的 Python 版本上运行，可以像本代码最后两行那样进行检查：

### 清单 97:

```
import sys

print("Running on:", sys.platform)

print("Python version: ", end="")
# Separate the version numbers with dots
print(sys.version_info[0], sys.version_info[1], sep=".")

if sys.version_info[3] != "final":
    print("Error: please use a released version of Python")
    sys.exit(1)
```

这里我们打印正在运行的操作系统，以及 Python 的主版本号和次版本号，然后检查元组中的第四个元素（从零开始计数的元素 3），以确保它显示 ‘final’——如果不是，则退出。稍后我们将看到，你可以使用 ‘sys’ 中的这些有用数据，根据所使用的操作系统执行不同的操作。

![](img/1ce1cfa4b66d7134704755403865ddaf_90_0.png)

## 用模块做更多事情

### 随 Python 一起提供

我们刚刚了解的 ‘sys’ 模块仅是常规 Python 安装中提供的众多模块之一。还有许多其他模块可以探索，因此在本小节中，我们将介绍一些最有用的模块，并向你展示如何使用它们。

### ‘os’ 模块

从名称你可能已经猜到，这允许你的 Python 程序与操作系统（OS）交互。它包含的一个特别实用的例程是 os.system，它允许你执行一条命令——就像在常规命令行中一样。例如，假设我们想在程序开始时清除屏幕。Python 没有提供特定的方法来做到这一点，因为这更多是操作系统特定的工作，所以让我们让操作系统来做吧。

但随后我们遇到了一个小问题：不同的操作系统使用不同的命令来清除屏幕。在 Windows 命令提示符中我们使用 'cls'，而在 macOS 和 Linux 中命令是 'clear'。不过，有解决方案！我们可以使用 'sys.platform' 来查看正在运行的操作系统，然后执行相应的命令：

### 清单 98:

```
import sys, os

print("Clearing screen...")

if sys.platform == "win32":
    os.system("cls")
else:
    os.system("clear")

print("Done!")
```

请注意，第 1 行我们通过逗号分隔同时导入多个模块。在第 5 行，我们检查 Python 代码是否在 Windows 上执行；如果不是，那么很可能是 macOS 或 Linux，两者都使用 'clear' 命令。（Python 也可以在其他操作系统上运行，例如 Amiga OS，但绝大多数用户使用 Windows、macOS 或 Linux。）

来自 ‘os’ 模块的另一个有用例程是：获取正在执行 Python 程序的窗口大小。如果你的程序在屏幕上做了大量工作，你可能希望确保命令行窗口在开始时足够大，以免输出显示混乱。‘os.get_terminal_size’ 函数返回一个包含两个数字的元组：屏幕的字符宽度（即字符列数）和以行计的高度。

### 清单 99:

```
import os

width, height = os.get_terminal_size()

print("Window width:", width)
print("Window height:", height)
```

有关 ‘os’ 函数的完整列表（包括管理文件的例程），请参阅 https://docs.python.org/3/library/os.html 上的 Python 文档。

![](img/1ce1cfa4b66d7134704755403865ddaf_91_0.png)

### ‘time’ 模块

想让程序暂停指定的秒数吗？导入 ‘time’ 模块并使用其 ‘sleep’ 例程。你甚至可以指定浮点数（例如 0.5 或 0.2）来暂停不到一秒的时间。下面是实际效果：

### 清单 100:

```
import time

print("Counting to 10 seconds...")

for x in range(1, 11):
    time.sleep(1)
    print(x)
```

在 Python 代码中获取当前时间和日期有几种方法。最简单的是使用 ‘time’ 模块的 ‘strftime’（字符串格式化时间）例程来生成包含所需详细信息的自定义文本字符串。以下是获取 24 小时制 ‘小时:分钟’ 格式时间的方法：

### 清单 101:

```
import time

mytime = time.strftime("%H %M")

print(mytime)
```

你可能会问：我们发送给 ‘strftime’ 的字符串参数内部那些奇怪的格式是什么意思——那些百分号有什么作用？它们告诉 ‘strftime’ 用相关数据替换它们。这里的 ‘%H’ 会被转换为当前小时，‘%M’ 会被转换为分钟。

**提示** ‘strftime’ 例程非常适合生成包含大量详细信息的详细人类可读字符串，但如果你只需要以数字格式获取单个信息，也可以做到。只需使用 ‘int’ 将结果转换为整数。例如，要获取当前小时的原始数字，请执行以下操作：‘hour = int(time.strftime("%H"))’

因此，如果我们在下午两点半运行此代码，‘mytime’ 将包含字符串 ‘14:30’。

你可以使用许多其他符号来自定义结果：‘%S’ 表示秒，‘%A’ 表示星期几（例如 ‘Saturday’），‘%B’ 表示月份名称（例如 ‘March’），‘%m’ 表示 1 到 12 之间的月份数字，‘%Y’ 表示年份，‘%Z’ 表示时区（例如 ‘GMT’）。如果你需要在字符串中放入实际的 ‘%’ 字符，只需将两个连在一起使用：‘%%’。

### ‘math’ 和 ‘random’ 模块

‘math’ 模块配备了一组三角函数：‘math.cos(x)’ 返回 x 弧度的余弦（你可以使用数字或变量），‘math.tan(x)’ 返回 x 弧度的正切，等等——有关完整列表，请参见 https://docs.python.org/3/library/math.html。此外，该模块提供了一组 ‘常数’，即不变的数字，例如 π（pi）。

下面是一个根据用户输入的半径计算圆面积的程序。在现实数学中，我们知道面积是半径的平方乘以 π，因此在 Python 中我们这样做：

### 清单 102:

```
import math

radius = int(input("Enter circle radius "))

print("Area is", round((radius ** 2) * math.pi, 2))
```

你可以看到，第 5 行中的 ‘**’ 幂运算符生成半径的平方（2 次幂），我们对结果进行四舍五入以使其更易读。

现在让我们进入随机数的主题，如果你在编写游戏，这尤其有用。想象你正在编写敌方飞船的移动：如果你让它始终遵循相同的路径，玩家很容易就能确定它的去向并相应地将其击毁。然而，加入一些随机移动后，游戏会变得困难得多（敌人看起来也更逼真！）。

要获取随机数，我们使用名副其实的 ‘random’ 模块。不过，在使用第一个随机数之前，我们需要为随机数生成器 ‘播种’——即对其进行初始化。之后，我们可以使用 ‘random.randint’



后跟一组数字范围，以在该范围内生成一个数字：

### 清单 103：

```
import random
random.seed()
print("100 random numbers between 1 and 10")
for x in range(0, 100):
    print(random.randint(1, 10), end="")
print("")
```

随机数的典型用途是在生成某个数字时执行特定操作。回到我们的敌方飞船示例，假设它位于屏幕顶部，左右移动，而玩家位于底部（类似《太空入侵者》风格）。我们希望敌人偶尔在屏幕上向**下**移动，但不是按固定间隔——我们想让玩家感到惊喜！

因此，每当敌人左右移动时，都应该有一个随机机会让它同时向下移动。我们可以将此机会设置为其常规移动的 20%，方法是生成 1 到 5 之间的数字，仅当出现 1 时才向下移动。该程序包含一个循环，模拟敌人移动 20 次，20% 的时间（5 次中 1 次）显示“向下移动”，其余时间显示“保持静止”：

![](img/1ce1cfa4b66d7134704755403865ddaf_93_0.png)

### 清单 104：

```
import random
random.seed()
for x in range(1, 21):
    print("Move:", x, end="")
    myrandom = random.randint(1, 5)
    if myrandom == 1:
        print(" - moving down")
    else:
        print(" - staying still")
```

运行此程序几次，你会发现结果总是不同的（或者至少应该如此，但与所有随机事物一样，有可能出现相同的结果集！）。平均而言，“向下移动”消息大约会出现 20% 的时间，但会有所不同。

你可以将随机数用于各种用途——从元组或列表中选择元素，在扑克游戏中从牌组中选择卡片，等等。有关其他与随机相关的例程列表，请参见 **https://docs.python.org/3/library/random.html**。

> **提示**
> 
> ‘random.randint’ 的替代方案是 ‘random.randrange’，它接受三个参数：起始数字、结束数字以及可能结果之间的间隔——因此，如果你想在 1 到 20 之间生成一个奇数随机数，可以使用 ‘random.randrange(1, 20, 2)’。末尾的 2 表示：在 1 之后，直到下一个可能结果（即 3）之前应有 2 的间隔。然后再间隔 2，下一个可能结果是 5，以此类推...

## 'socket' 模块

网络编程本身就是一个完整的主题，足以写一整本书，但我们将在此展示基础知识，你日后可配合其他模块用于特定任务。如果你希望 Python 程序能访问网络上的另一台计算机——无论是家庭或办公室的局域网，还是全球互联网——则需要与该计算机上的一个‘socket’建立连接。

以网页浏览为例。当你启动浏览器并访问 http://haynes.com 等网站时，你的计算机会与托管 Haynes 网站的计算机上的某个 socket 建立网络连接。现在，你的计算机和托管 Haynes 网站的计算机（Web 服务器）可以通过网络相互通信，两台计算机都在发送和接收数据。

你的 Web 浏览器通过向 Web 服务器说：“你好，我是一个 Web 浏览器。能否请你发送根（/）页面数据？”来启动此过程。Haynes Web 服务器处理请求并返回 HTML、CSS 和其他数据。当用户在浏览器中点击链接时，此过程会重复，但你的浏览器会请求特定页面，而不仅仅是根（/）起始页。

下面是一个完成此任务的 Python 程序。它连接到互联网 Web 服务器上的网络 socket，通过 socket 发送和接收数据，并将结果打印到屏幕上：

### 清单 105：

```
1 import socket
2 # Prepare a network socket connection
3 mysock = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
4 # Connect to NetBSD's web server computer on port 80
5 mysock.connect(("www.netbsd.org", 80))
6 # Send a request for the base (/) page
7 mysock.send(b"GET / HTTP/1.0\n\n")
8 # Receive 1024 bytes (1 kilobyte)
9 res = mysock.recv(1024)
10 # of data from the server
11 while res != b"":
12     print(res)
13     res = mysock.recv(1024)
```

在第 3 行，我们创建一个名为‘mysock’的新 socket 连接并提供几个参数；你不需要关心它们的含义（这会变得非常复杂！），但它们足以与另一台机器建立简单连接。

![](img/1ce1cfa4b66d7134704755403865ddaf_94_0.png)

下面是一个非常简陋的 Python Web 浏览器（准确说是 HTML 获取器）。来自清单 105，显示构成 www.netbsd.org 的 HTML 代码。它演示了如何连接到远程系统。

在第 5 行，我们将此 socket 连接到互联网上的特定计算机——即托管 NetBSD 网站 www.netbsd.org 的服务器。我们连接到该计算机的 80 端口，该端口用于发送网站数据。（其他端口用于电子邮件、消息传递和其他服务。）

本示例中为何选用 NetBSD 网站？因为它是一个简单的网页，旨在供许多不同的浏览器和计算机读取，因此与我们的代码配合良好。运行程序时，你可以尝试将其更改为其他网站（无需‘http://’前缀），但结果会有所不同。至少使用 NetBSD 网站时，我们能获取到可理解的 HTML。

> 在清单 105 中，第 5 行上的双括号（“(”和“)”）可能会让你有点困惑。‘mysock.connect’ 函数显然需要两个参数——要连接的计算机和端口号——那么为什么不能像往常一样在一对括号中指定它们呢？这是因为‘connect’函数期望将这些参数作为元组接收。我们知道元组内的值由括号包围，因此内层括号用于元组本身。外层括号则像往常一样用于向函数传递参数。

因此，我们已通过互联网连接到托管 NetBSD 网站的计算机，端口为 80。在第 7 行，我们以字节序列形式发送请求，要求 NetBSD Web 服务器使用 HTTP 1.0 版本向我们发送根（/）页面。你可以将（/）页面更改为其他内容，例如 /docs/，以获取不同的数据。是的，我们实际上正在创建一个极其简陋的 Web 浏览器！

发送请求后，我们需要在 socket 上监听返回的数据。这就是第 9 行所做的：我们等待 Web 服务器发送回 1024 字节的数据，将其接收到我们的 'res' 字符串变量中，然后启动一个循环。在此循环中，我们打印获取的数据，请求更多数据，并在 Web 服务器没有更多数据可发送（即整个页面已发送完毕）时停止循环。试一下——你会看到大量 HTML 数据，如果你在正常的 Web 浏览器中访问 www.netbsd.org，你会看到格式良好的版本。

现在你已经知道如何通过网络连接到另一台计算机，并发送和接收数据。你传输的具体数据将取决于你想要使用的网络协议——如前所述，这些都是独立书籍的主题。不过，为了开开胃，请参见 https://en.wikipedia.org/wiki/Lists_of_network_protocols 查看列表，然后给自己泡杯好茶——那里有大量阅读材料。

## 创建你自己的模块

创建自己的模块非常简单，当你开始编写更长、更强大的程序时，强烈建议这样做。你会发现自己在程序之间重复使用大量代码片段，虽然复制粘贴函数是一种方法，但它有局限性。如果你有五个程序都包含你创建的相同 'process_data' 函数，然后你在函数中发现了一个错误，你该怎么办？你需要在每个使用它的程序中更新 'process_data'——当然，这远非理想。将代码放在一个所有程序都可以访问的独立模块中要好得多。这样代码只有一份副本，如果你在模块中更新它，所有使用该模块的程序都会立即受益。模块实际上只是 Python 文件，因此要了解它们的工作原理，请创建一个名为 'mymodule.py' 的文件，内容如下：

### 清单 106：

```
1 def greet_user(name):
2     print("Hi there", name)
3
4 cool_number = 9000
```

这段代码没有做任何重要的事情，但它设置了一个函数和一个变量。如果你单独运行这段代码，什么也不会发生——所以让我们将其用作模块。回到你的 'test.py' 代码，输入以下内容：

### 清单 107：

```
1 import mymodule
2
3 mymodule.greet_user("Bob")
4
5 print(mymodule.cool_number)
```

很简单，对吧？我们导入 'mymodule' 模块，注意不需要 '.py' 扩展名，并且该文件必须与我们正在处理的代码位于同一目录中。然后我们调用该模块中的 'greet_user' 函数，并显示其 'cool_number' 变量。





## 用模块做更多事情

### 实用的额外模块

我们已经探索了Python自带的一些有用模块，但互联网上还有由其他开发者创建的数百个其他模块，都可供下载。它们涵盖了你在Python中能想象到的几乎所有事情，从操作图像和创作音乐到制作游戏和开发图形用户界面。更棒的是，你可以用单条命令获取其中的大多数——而不必在网站上搜寻下载链接。

Python的内置模块管理器名为'Pip'，可让你以最小的努力下载和安装第三方附加模块。你只需输入'pip3 install'，后跟模块名称即可。请注意，许多模块实际上是包含其他支持软件（如库）的模块集合，这些统称为'packages'。这里我们将介绍一些最佳模块和包。

### 使用Pillow进行图像操作

Pillow基于名为'PIL'（Python Imaging Library，Python图像库）的模块，可用于操作图像文件并对其执行操作。你可以在命令提示符处输入'pip3 install pillow'来获取它——方便的是，Windows、macOS和Linux上的命令相同。要了解其工作原理，请在网上找到一张PNG图像，并将其保存为与Python代码同一目录下的'image.png'。然后运行以下代码：

### 清单 108:

```
from PIL import Image

orig_pic = Image.open('image.png')

print("Format:", orig_pic.format)
print("Width:", orig_pic.size[0])
print("Height:", orig_pic.size[1])
```

这里我们从PIL导入'Image'函数，然后在第3行打开先前下载的'image.png'文件。此后，'orig_pic'可用于引用图像数据。我们称其为'orig_pic'（原始图像数据），以防我们之后制作副本进行修改。例如，'orig_pic.format'是一个包含图像格式（'PNG'、'JPEG'等）的字符串，而

'orig_pic.size'是一个包含两个数字的元组，分别表示宽度和高度。

让我们看一个更实际的示例。在Listing 109中，我们要求用户输入文件名，然后向图像添加一个效果（模糊），将其缩小为缩略图大小，并以JPEG格式保存结果：

### 清单 109:

```
import sys

from PIL import Image, ImageFilter

thumbnail_size = (100, 100)

filename = input("Enter an image file: ")
try:
    orig_pic = Image.open(filename)
except OSError as err:
    print("Unable to load image:", err)
    sys.exit(1)

print("Processing...")

blurred_pic = orig_pic.filter(ImageFilter.BLUR)

blurred_pic.thumbnail(thumbnail_size)

new_filename = filename.split(".")[0]

blurred_pic.save(new_filename + ".jpeg")
```

这次我们还从PIL导入了'ImageFilter'例程以及'Image'，从用户处获取文件名，并尝试打开它。如果无法打开文件，我们使用异常处理程序显示消息，并使用'sys.exit'终止程序。

但是，如果可以打开文件，那么图像数据就在'orig_pic'中。在第16行，我们向图像数据应用模糊滤镜，并将结果存储在'blurred_pic'中。然后，在第17行，我们根据第4行元组中指定的尺寸将'blurred_pic'缩小。请注意，在此处图像比例保持不变：如果图像的宽度大于高度，则其宽度将减小到100像素，高度则减少较少。现在，我们希望以JPEG格式保存结果，使用原始文件名并添加'.jpeg'扩展名。如果我们只是在原始文件名末尾添加'.jpeg'，看起来会有点丑——例如'image.png.jpeg'。我们只想得到'image.jpeg'，因此在第19行我们对文件名使用'split'，以句点字符（'.'）作为分隔符生成多个字符串。如果用户在开始时输入了'image.png'，那么'split'结果中的第0个元素将是'image'，而第1个元素将是'png'扩展名。我们只需要第0个元素，因此将其放入新文件名字符串中。最后，我们将'blurred_pic'图像数据保存到新文件，并添加'.jpeg'作为扩展名。试试看——当然，也可以尝试调整参数！你可以使用的其他一些效果包括EDGE_ENHANCE、EMBOSS、SMOOTH和SHARPEN。你可以使用Pillow裁剪图像、执行几何变换、

![](img/1ce1cfa4b66d7134704755403865ddaf_97_0.png)

Pillow可用于向图像添加效果并生成缩略图——就像我们在Listing 109中所做的那样（图片已放大以显示缩略图的分辨率）。

操作颜色等，更多内容请参阅非常详细的手册：https://pillow.readthedocs.io/en/latest/handbook/，了解所有详细信息。

### 提示

一旦你尝试过本节介绍的模块，可能会迫不及待地想要深入探索，尤其是如果你已经在为自己的程序制定计划的话。Python wiki上有一个很好的列表：https://wiki.python.org/moin/UsefulModules，它按类别组织，方便查找相关模块。

### 使用Pygame编写游戏

我们知道，阅读本书的许多读者都对视频游戏开发感兴趣。这很有趣，很刺激，如果你的游戏成为广为人知的热门游戏，这还可以是一份相当赚钱的职业！现代游戏使用多种编程语言编写，但无论你选择哪种语言，核心概念都是相同的。这里我们将专注于2D游戏——因此，利用我们在这里积累的知识，你可以创建射击类游戏、横向卷轴平台游戏和其他类型。（哦，如果你对游戏完全不感兴趣，阅读这一小节仍然非常值得，因为它介绍了一些更多的Python技巧和技术。）

有一个名为Pygame的出色模块，我们可以安装它，它提供了许多用于处理屏幕和键盘的有用例程，以及用于加载图像、在屏幕上显示图像、播放声音等功能。要安装它，请输入'pip3 install pygame'——该模块将从互联网下载并复制到你的Python安装中。然后像这样测试它是否正常工作：

### 清单 110:

```
import pygame
# Start Pygame
# this is
# required!
pygame.init()
# Create a new
game screen
# with resolution
# specified as a tuple
screen = pygame.display.set_mode((640, 480))
# Fill screen with colour tuple in RGB format
screen.fill((0, 255, 0))
# Render all changes to
the screen
pygame.display.flip()
# Pause for 3000
milliseconds (3 seconds)
pygame.time.wait(3000)
```

每个Pygame程序在开始时都必须包含对'pygame.init'的调用，但我们不需要指定任何参数。在第5行，我们创建一个新屏幕（桌面上的一个窗口），分辨率以像素（点）为单位，在元组中指定。因此，此处我们的屏幕宽640像素，高480像素。从这一点开始，我们可以使用'screen'对象来引用此屏幕。

在第6行，我们用绿色填充此屏幕，仅为了测试渲染过程是否正常工作。元组中的数字采用RGB（红、绿、蓝）格式，为0到255之间的字节值。因此，0、255、0表示无红色、最大绿色和无蓝色——用丰富的绿色填充屏幕。

但我们还没有完全完成！出于性能原因，Pygame不会实际显示你执行的所有图形操作，直到你调用其'flip'例程，因此我们在第7行这样做。最佳做法是在调用'flip'之前先积累一批屏幕操作，而不是在每个操作后都执行一次。最后，为了让我们能看到结果，我们在最后一行暂停执行3000毫秒（3秒）。当程序结束时，Pygame会清理并关闭屏幕。

现在我们知道如何使用Pygame了，让我们来看看一些游戏元素。在这个示例中，我们让一个球在屏幕上弹跳——如果你想自己制作球的图像，它应该宽32像素、高32像素，带有透明背景，名为'ball.bmp'，并放置在与代码相同的目录中。（不过，你会在示例代码的zip文件中找到一个示例'ball.bmp'。）

### 清单 111:

```
import pygame, sys
pygame.init()
screen = pygame.display.set_mode((640, 480))
ball = pygame.image.load("ball.bmp")
ball_x = 10
ball_y = 10
ball_x_speed = 7
ball_y_speed = 7
while 1:
    for event in pygame.event.get():
        if event.type == pygame.QUIT:
            sys.exit()
    ball_x += ball_x_speed
    ball_y += ball_y_speed
    if ball_x > 610: ball_x_speed = -7
    if ball_y > 450: ball_y_speed = -7
    if ball_x < 0: ball_x_speed = 7
    if ball_y < 0: ball_y_speed = 7
    screen.fill((0, 255, 0))
    screen.blit(ball, (ball_x, ball_y))
    pygame.display.flip()
    pygame.time.wait(10)
```

这是我们迄今为止最大的程序之一，而且功能很多！在第7行，我们加载'ball.bmp'图像并将其存储在'ball'中以供将来使用。在第8至9行，我们设置了一些变量：它们包含球在屏幕上的X（水平）和Y（垂直）位置，以像素为单位。在Pygame中，这些位置从左上角开始，因此X位置为20、Y位置为300的含义是：距屏幕左侧边缘20像素，距顶部300像素（从零开始）。

第10和11行为我们的球创建起始速度。





我们的游戏在一个循环中运行，对于循环的每一次迭代，我们将这些数字分别加到球的 X 和 Y 位置上。这意味着 X 和 Y 位置每次增加 7，这使得球在屏幕上向右向下移动。我们在主代码中设置这些速度变量而不是硬编码数字的原因是，这样我们可以在球碰到边缘时更改它们，就像我们稍后要做的那样...

在第 13 行，我们启动一个无限循环，随后进行 Pygame '事件' 检查。本质上，Python 中的 '事件' 是由于用户或操作系统而发生的事情——例如按下按键或关闭窗口。在第 14 到 15 行，我们检查是否生成了任何事件，如果事件类型为 'QUIT'，则表示用户已关闭窗口。在这种情况下，我们退出程序。

第 18 行和第 19 行负责移动球的工作。每次执行循环时，我们将 'ball_x_speed' 变量的内容加到球的 X（水平）位置上，并对 Y（垂直）位置做同样的处理。因为我们将两个速度值都设置为 7，所以每次循环球向右移动 7 像素，向下移动 7 像素。但是，当球碰到边缘时，我们如何让它反弹呢？

这就是第 21 到 24 行的妙处。这些代码检查球的水平和垂直位置，并说：如果球在屏幕上超过 610 像素，则将每次循环加到其位置上的数字更改为 -7。

提示

在清单 111 的第 21 到 24 行中，你可以看到我们将 'if' 语句及其后续操作压缩到单行中，而不是在下方使用缩进。这纯粹是外观上的改变，在本书中很有用，可以节省一些空间，但如果你有很多后面跟着简短代码的 'if' 语句，可能希望在自己的程序中采用这种做法。

一旦 'ball_x_speed' 变为 -7，该数字就会在每次循环中加到 'ball_x' 上，这相当于从 'ball_x' 减去 7。这会让球向后移动，即在屏幕上向左移动！

不过，当屏幕宽 640 像素时，我们为什么要在 610 像素处检查呢？嗯，请记住球本身宽 32 像素、高 32 像素。'ball_x' 和 'ball_y' 值指的是球的左上角——所以如果我们将第 21 行改为在 640 像素处检查，球会在反弹前跑出屏幕。通过在 610 像素处检查，球在反弹时仍然几乎完全可见（因为 610 + 32 = 642）。

第 22 到 24 行的其他检查也是同样的道理：如果球碰到屏幕边缘，则反转其速度——让球永远反弹。在第 26 行和第 27 行，我们每次循环用一种颜色填充屏幕（以覆盖之前的图像数据），然后使用 'blit' 在元组指定的坐标处绘制球。接着我们 '翻转' 显示以显示新数据，并添加一个暂停，以防游戏运行得太快。由于循环永远运行，程序只有在关闭窗口时才会结束。

![](img/1ce1cfa4b66d7134704755403865ddaf_99_0.png)

多亏了 Pygame，我们只需几行代码就可以开始创建游戏——这是一个反弹球的示例，如清单 111 所示。

## 使用 Tkinter 的图形（GUI）应用程序

在 Python 中创建图形用户界面（GUI）的方法多得多，多得多（我们说多了吗？）。令人恼火的是，其中大多数都特定于操作系统，或者需要复杂的安装程序——但有一个解决方案。Python 包含自己的简单图形工具包，虽然不如一些更强大的工具包那么花哨，但它能让我们相对容易地创建点击式应用程序。该工具包的名字是 'Tkinter'，下面是一个实际示例：

### LISTING 112:

```python
from tkinter import *

root_win = Tk()

my_label = Label(root_win, text = "Shiny GUI app!")
my_label.pack()

root_win.mainloop()
```

创建 GUI 应用程序时，我们需要熟悉一些术语。你首先要创建的是主窗口，所有操作都在此进行；这被称为 '根' 窗口，我们在第 3 行创建一个新窗口并将其存储在 'root_win' 对象中。

然后我们想在窗口中放入一些东西，例如按钮、文本输入字段、滑块和其他 '小部件'。在第 5 行，我们使用 Tkinter 的 'Label' 例程添加一个非常简单的小部件——一个文本标签。它接受两个参数：第一个是应放置标签的窗口，第二个是标签上的实际文本。在第 6 行，我们使用 'pack' 将标签实际添加到窗口中。不过，为什么它被称为 'pack' 呢？如果你

![](img/1ce1cfa4b66d7134704755403865ddaf_100_0.png)

在一个窗口中有很多小部件，想想把它们都“打包”进去吧。

最后，在根窗口设置好并放入文本标签后，我们调用窗口的 'mainloop' 例程来启动应用程序。该例程显示窗口并等待来自操作系统的事件，例如鼠标单击和键盘按键。在这个简单的应用程序中，我们自己不处理任何事件，但如果用户关闭窗口，'mainloop' 会终止程序。试着运行这段代码——窗口默认非常小，所以请调整大小以展示它的全部风采。

现在，让我们继续看一个更复杂、更实用的示例。早在清单 102 中，我们编写了一个命令行

![](img/1ce1cfa4b66d7134704755403865ddaf_100_1.png)

程序，用于根据半径计算圆的面积——那么我们如何在图形应用程序中实现这一点呢？我们需要一种方法让用户输入一个数字，然后相应地显示结果。这意味着我们需要一个文本输入框（用于半径）、一个用于显示结果的按钮，以及窗口中显示结果的位置。哦，我们还需要一些文本标签来向用户显示当前情况。

### LISTING 113:

```python
import ...
from ... import *

# This is run whenever the
# Calculate button is clicked
def calc_area(*args):

    area_result = (float(radius.get()) ** 2) * math.pi

    area.set(round(area_result, 2))

root_win = Tk()

root_win.title('Area calculator')

root_win.geometry('200x100')

radius = StringVar()

radius.set('0')

area = StringVar()

area_label = Label(root_win, text = "Area: ") \
    grid(column = 1, row = 1)

area_value = Label(root_win, textvariable = area) \
    grid(column = 2, row = 1)

# The Tkinter string variable to show

radius_label = Label(root_win, text = "Radius: ") \
    grid(column = 1, row = 2)

radius_entry = Entry(root_win, width = 7, textvariable = \
    radius, grid(column = 2, row = 2)

calc_button = Button(root_win, text = "Calculate", \
    command = calc_area) grid(column = 2, row = 3)

# Function to run when button is clicked

root_win.mainloop()
```

这个程序中有很多内容，所以让我们逐步分析。在第 1 行和第 2 行，我们告诉 Python 我们想要使用 Math 和 Tkinter 模块中的例程，在第 4 到 6 行，我们有一个计算圆面积的函数定义——我们稍后会回到此处。在第 8 行，我们创建一个新的根窗口；然后在第 9 行和第 10 行为其设置一些额外参数：窗口标题及其大小（以像素为单位的宽度和高度）。

第 12 行引入了一些新内容。我们创建一个字符串变量，但不是以通常的 Python 方式，即简单地将字符串的原始内容放在双引号中，而是使用 Tkinter 的 'StringVar' 例程。我们为什么要这样做？如果使用普通字符串变量，每当它们在 Python 代码中更改值时，图形用户界面不会自动更新。因此，我们需要使用特殊的 'StringVar' 字符串，它们与 Tkinter 按钮和标签深度集成，这些按钮和标签会自动在屏幕上更新。

因此，在第 12 到 14 行，我们创建 'radius' 和 'area' 字符串变量，并将前者设置为 '0'。前者将用于存储用户输入的半径值——而后者将根据半径实时计算。接下来，在第 16 行，我们创建一个新的文本标签，类似于清单 112，但带有一些额外功能。这里的反斜杠 (\\) 字符用于将长行拆分为两行——因此第 16 行和第 17 行实际上属于同一行。我们拆分了

> **提示**
>
> 将 'grid' 添加到我们的标签、文本输入框和按钮定义中，有助于以合适的结构在窗口中定位项目，但它还有另一个好处：我们不需要像清单 112 中那样使用额外的 'pack' 指令来确保小部件出现。因此，在几乎所有情况下，你都会想要使用 'grid' 来同时组织 GUI 并使代码更简洁。





为了在书中更好地排版而将它们分开，但你可以删除反斜杠，使得 'grid.' 直接紧跟在第 16 行的 'area' 后面。

现在，这个我们添加到标签定义中的 'grid' 部分是什么意思？基本上，它定义了标签应该放置在 'root.win' 的哪个位置。把根窗口想象成由行和列组成的电子表格：使用 'grid' 我们告诉 Tkinter 我们希望这个标签位于第一行第一列，即左上角。

第 19 行与第 16 行类似，但我们不是指定要显示的文本字符串，而是指定一个文本变量——即在第 14 行创建的（最初为空的）'area' Tkinter 字符串变量。我们将其放在与前一个标签相同的行，即屏幕顶部，但这次在第二列。效果是，这个文本变量出现在左侧 'Area:' 标签的右侧。

第 22 行设置了另一个标签，这次是用于半径，位于第二行——所以它在上述两个标签下方。然后在第 25 行，我们设置了一个 'Entry'，这是一个文本输入框，用户可以在其中输入内容。我们指定它应该宽 7 个字符，并且结果应存储在第 12 行创建的 'radius' 变量中。

最后，在第 28 行，我们使用 'Button' 创建一个带有文本 'Calculate' 的可点击按钮，并注意这里的第三个参数：'command = calc_area'。这告诉 Tkinter 当用户单击按钮时应运行哪个函数……现在你可以明白为什么我们之前定义了 'calc_area' 函数了。每次用户单击 'Calculate' 按钮时，'calc_area' 都会被执行。

让我们来看看 'calc_area' 内部：我们不需要传递给函数的参数，所以可以忽略开头的 '**args' 部分。在第 5 行，我们想要获取 'radius' 字符串变量的内容，将其转换为浮点数，然后使用 'math.pi' 进行计算。但要小心！因为 'radius' 是一个特殊的 Tkinter 字符串变量，我们需要使用 'radius.get()' 来查看它包含的内容。同样，在第 6 行，我们使用 'area.set()'，并将结果向下舍入到两位小数，以更新用作标签的 'area' 变量。

经过所有这些设置之后，第 31 行启动程序——试试看，你就会看到不同的部分是如何拼合在一起的，它们在窗口中是如何布局的，以及程序是如何工作的。尝试更改项目的行和列位置、窗口大小以及其他修改。

现在你知道如何创建按钮并将它们链接到函数，你可以创建一些相当高级的 GUI 应用程序。有关 Tkinter 的更多信息，包括可用的各种小部件，请从这里开始浏览：https://wiki.python.org/moin/Tkinter.

## 其他 GUI 选项

如前所述，Tkinter 的优点在于在 Windows、macOS 和 Linux 上开箱即用，因此你不需要安装大量额外组件并摆弄复杂的命令。它适用于许多 GUI 应用程序，但如果你需要更多功能，值得探索一些替代方案。

最流行的跨平台工具包（用于构建图形界面的一组小部件）之一是 Qt，在 Python 中使用它有两种方式：PyQt (https://wiki.python.org/moin/PyQt) 和 PySide (https://wiki.qt.io/PySide)。Qt 得到很好的维护和文档记录，并在网上拥有活跃的支持社区，因此如果你想要制作在多个操作系统上运行良好的精美应用程序，它是一个不错的选择。

另一个替代方案是 wxPython (www.wxpython.org)，它基于 C++ 程序常用的 wxWidgets 工具包。查看 https://wiki.wxpython.org/Getting%20Started 上的优秀指南——你可以看到它在许多方面与 Tkinter 非常相似。

有关更多 GUI 工具包的想法，请参见 https://wiki.python.org/moin/GuiProgramming。该页面还列出了集成开发环境（或 IDE），它们类似于文本编辑器或电子表格，可帮助你使用自动补全和语法高亮等实用功能编写 Python 代码。

## 挑战自己

- 1. Python 程序如何确定其运行所在的操作系统？
- 2. 要使操作系统运行 'test.exe'，你应该怎么做？
- 3. 如何生成 20 到 90 之间（包含）的随机数？
- 4. 使用 Pygame 时，在绘图操作后我们必须始终做什么，以确保结果在屏幕上可见？
- 5. 如何创建自己的模块？

# 独树一帜的类

## 本节内容

- 什么是类？ 105
- Getter、Setter 和逻辑 107
  - 将逻辑转移到类中
- 继承 109
- 使用 slots 110
- 挑战自己 111

在这本书的最后一部分，我们将注意力转向许多编程语言中常见但常被误解或忽视的一个特性：面向对象编程（即 OOP）。然而，在深入细节之前，我们需要退后一步，思考一下它为什么重要。在这本书中，我们不断提到的一个东西是什么，程序员应该始终追求？

你可能已经猜到了：模块化。我们已经看到，组织良好的函数、模块以及对变量作用域的仔细关注，如何帮助我们创建由“构建块”组成的程序。我们可以在多个程序中重复使用功能，并创建可以随时调用的通用函数和模块，而无需确切知道它们的工作原理。OOP 在模块化方面也发挥着同样重要的作用——所以让我们来探索它。

![](img/1ce1cfa4b66d7134704755403865ddaf_105_0.png)

## 独树一帜的类

### 什么是类？

当我们使用函数编写程序时，可以在函数中包含局部变量，并根据发送给它们的数据（参数）使它们执行不同的操作。这很好，但想象一下，如果我们可以在需要时为这些函数制作单独的副本，每个副本都有自己的一组变量和数据，并且与其他函数整齐地分开。不仅如此，还想象一下，如果我们可以在这些函数内部添加子函数。

在 OOP 中，‘类’ 类似于函数；但与正常函数在程序整个执行期间存在并可被使用不同，在 OOP 中，我们必须先创建‘对象’（包含类的数据），然后才能使用它们。听起来有点奇怪？看看这个：

### 清单 114:

```
class MyClass:
    def say_hello(self):
        print("Hello!")

x = MyClass()
x.say_hello()

y = MyClass()
y.say_hello()
```

这里有一些新术语，让我们逐一了解。在第 1 行，我们设置了一个‘类定义’——有点像我们之前使用过的函数定义。但单独的类定义本身不做任何事情；它只是一个模板。（将其与我们可以从主代码中直接调用的函数进行比较。）在这个类定义内部，我们创建了一个名为‘say_hello’的简单函数——请注意，类内部的函数称为‘方法’。

如前所述，这只是一个模板；我们不能

> 提示
>
> 你可能已经注意到，我们的类名以大写字母开头。这不是强制性的，但这是良好的做法，有助于你在较大的程序中导航。当你遇到像清单 114 中第 5 行这样的代码行时，你会立即从大写字母知道它正在创建类的实例，而不仅仅是运行一个普通的函数。

还不能使用这个类。为了将其变成有用的东西，我们必须创建它的一个‘实例’——一个真正的、可工作的版本。这就是我们在第 5 行所做的。这里的‘MyClass()’看起来像函数调用，但因为它是类而不是函数，所以我们创建‘MyClass’的一个实例并将结果放入‘x’。那么‘x’现在是什么？它不仅仅是一个普通变量，而是一个‘对象’，包含类定义的任何变量和函数。

第 6 行演示了这一点：‘x’ 有其自己的类定义的‘say_hello()’函数副本，因此通过在对象名后使用点（.），我们可以访问其函数（其方法）。然后看看我们在第 8 行和第 9 行所做的：我们重复之前所做的，但这次我们有一个名为‘y’的独立对象。这两个对象都是我们在开始时定义的类模板的实例，但它们在内存中独立存在，并可用于不同目的。

现在，因为清单 114 中的类定义现在做的是同样的事情并且不接受任何数据，所以创建它的多个实例意义不大——所以让我们来看看带有可更改变量和数据的类。我们可以在类中使用一种特殊方法，它在创建类的新实例时自动执行：‘__init__’（即‘init’两侧各有两个下划线字符）。

让我们回到我们的员工目录示例，这次为每个员工创建对象，而不是使用普通的数据结构。当我们



创建每个对象时，我们可以将数据传递给 '__init__' 方法并设置局部变量，如下所示：

```
LISTING 115:

class Employee:
    # This method is run automatically
    # when objects are created
    def __init__(self, passed_name, passed_number):
        self.name = passed_name      # from the main code
        # Parameter passed
        # Instance variable (aka attribute)
        self.number = passed_number

    def show(self):
        print("Name:", self.name)
        print("Number:", self.number)

first = Employee("Bob", 1234)
second = Employee("Steve", 5678)

first.show()
second.show()
```

因此，当我们在此处在第 10 行和第 11 行创建类的新实例时，我们指定的参数会自动传入 "__init__" 方法，并可作为 "passed_name" 和 "passed_number" 变量使用（但我们可以在那里随意命名它们）。

不过，类定义其余部分中所有这些 'self' 是怎么回事？这用于引用对象自身的变量副本。如果我们在此处省略 'self'，Python 只会认为我们正在创建一个仅在此特定方法中使用的临时变量，而不会在其他地方使用。但 'self' 部分告诉 Python，这是一个应在对象的所有方法中存储和共享的变量。正因为如此，我们的 'first' 对象拥有自己的 'name' 和 'number' 变量（即属性），而 'second' 对象则拥有这些变量的其他副本。

创建类的实例后，我们可以使用点 (.) 分隔符修改其属性，就像调用函数一样。例如，尝试将此代码片段添加到清单 115 的末尾：

```
first.name = 'Mike'
first.number = 9000
first.show()
```

这里我们更新了创建实例时设置的值，并再次显示它们。

## 类变量 – 所有实例共用

如清单 115 所示，'self' 指的是类特定实例拥有的变量。但也可以创建 '类变量'，它们在类的所有实例之间共享——即从该类实例化的所有对象。再看我们的员工目录示例，假设我们想跟踪已创建了多少名员工。我们可以在主代码中使用一个单独的变量来实现这一点，但为了模块化，我们希望在类本身内部完成此操作。

我们通过在类内部（在任何方法之前）声明变量来实现这一点。其工作原理如下：

```
LISTING 116:

class Employee:
    employee_count = 0

    def __init__(self, passed_name, passed_number):
        self.name = passed_name
        self.number = passed_number
        Employee.employee_count += 1

    def show(self):
        print("Name:", self.name)
        print("Number:", self.number)

first = Employee("Bob", 1234); first.show()
second = Employee("Steve", 5678); second.show()
third = Employee("Mike", 9000); third.show()

print("Number of employees:", Employee.employee_count)
```

在这里，第 2 行我们创建了一个名为 'employee_count' 的类变量并将其设置为零。该值由类的所有实例共享。然后，每次创建实例并执行 '__init__' 时，该变量都会加 1。请注意，我们必须在其前面加上 'Employee.' 以明确我们指的是类变量，而不是 '__init__' 中的临时变量。

在第 13 到 15 行，我们创建了类的新实例——请注意在同一行代码中创建然后运行 'show' 方法的快捷方式。最后，在第 17 行，我们显示类 'employee_count' 变量——由于它不绑定到特定实例，我们只需在其前面加上 'Employee.'。

## Getter、Setter 与逻辑

创建类的实例并有了可操作的对象后，您可以轻松地在主代码中设置其内部属性——例如 `first_number = 9000`。但有时，如果类能在将值分配给属性之前对值进行一些检查，那会很有用。这样，类可以确保只接收有效数据，从而使类（及其实例）更加健壮可靠。

下面是一个名为 MyClass 的简单类示例，它具有一个名为 'num' 的数值变量属性。通过 `__init__` 方法，我们在创建实例时使用传递给它的值创建一个 'num' 属性，然后通过 `@property` 和 `@num.setter`，我们创建在主代码分别 `获取` 和 `设置` 'num' 值时激活的方法：

### 清单 117：

```
class MyClass:
    def __init__(self, num_passed):
        # Create 'num' attribute and set its value
        self.num = num_passed

    @property
    def num(self):
        # Method called whenever the program gets the value of 'num'
        print("Getting number...")
        return self.__num

    @num.setter
    def num(self, num_passed):
        # Method called whenever the program sets the value of 'num'
        print("Setting number...")
        if num_passed > 1000:
            print("Rounding to 1000")
            self.__num = 1000
        else:
            self.__num = num_passed

x = MyClass(123)
print(x.num)
x.num = 9000
print(x.num)
```

到现在，第 1 到 3 行应该很熟悉了，它们为从该类实例化的每个对象提供一个名为 'num' 的属性。目前为止一切正常……但这里发生了一些特别的事情！每次 'num' 属性获得新值时（包括在 `__init__` 期间创建时），`@num.setter` 下方的方法都会自动调用。

这意味着我们可以在方法中引入一些逻辑，在将值应用到 'num' 之前（如果需要）修改该值——在我们的情况中，如果原始传递值大于 1000，则向下取整。但为什么我们在这里设置 'self.__num'（带两个下划线），而不是直接设置 'self.num' 呢？嗯，如果在自身的 setter 中尝试设置 'num'，会导致无限循环，setter 方法会被永远调用！因此，我们改用带两个下划线的私有变量，这些下划线表示它只应在类内部使用，而不应从外部访问。

理解此工作原理的最佳方法是考虑代码流程：当在第 19 行创建对象时，执行跳转到第 2 行，传递的数字为 '123'。在第 3 行，当我们尝试设置 'num' 时，执行跳转到第 11 行，同样传递 '123'。从此，我们设置了一个名为 '__num' 的私有变量，用于存储 'num' 的原始内容，并执行一些逻辑，如果数字大于 1000 则将其向下取整。

setter 完成后，执行继续在下方的主代码块中，即第 20 行。通过访问 'x.num'（即我们 'x' 对象的 'num' 属性），我们触发 getter，它从第 6 行开始。这将返回我们之前设置的 '__num' 私有变量的值。因此，在主代码中任何尝试使用 'x.num' 的操作都会导致执行 getter 或 setter，两者都使用类的私有 '__num' 变量。但从主代码的角度来看，我们不关心类内部发生了什么——我们只知道可以访问和设置 'x.num'。类会在内部完成所有工作。

![](img/1ce1cfa4b66d7134704755403865ddaf_108_0.png)

## 将逻辑转移到类中

改善程序模块化和可靠性的另一种方法是将逻辑从主代码中移出，自行移入类中。回顾清单 111 中的弹球演示——我们如何使该代码更加面向对象，并将管理球移动的工作放在类本身内部？请看下面：

> **提示**
> 
> 如果你想尝试，可以像这样创建一个球列表：'ball = [Ball(30,30), Ball(200,100), Ball(500, 400)]'——然后在循环中更新和渲染它们：'ball[n].update()'，其中 'n' 是当前球的编号，对 'render' 也做同样的操作。这样，主循环可以独立于列表中的球的数量工作。

![](img/1ce1cfa4b66d7134704755403865ddaf_109_0.png)

在清单 118 中，我们为弹球演示添加了面向对象特性——这意味着我们可以轻松添加更多球，因为处理它们的逻辑已被放入类中。我们可以使用这些类随意创建更多球对象。

### 清单 118：

```python
import pygame, sys

class Ball:
    # Set up ball with initial position,
    # speed and image
    def __init__(self, x, y):
        self.ball_x = x
        self.ball_y = y
        self.ball_x_speed = 7
        self.ball_y_speed = 7
        self.ball_pic = pygame.image.load("ball.bmp")

    def update(self):
        # Update ball position and speed
        self.ball_x += self.ball_x_speed
        self.ball_y += self.ball_y_speed
        if self.ball_x > 610: self.ball_x_speed = -7
        if self.ball_y > 450: self.ball_y_speed = -7
        if self.ball_x < 0: self.ball_x_speed = 7
        if self.ball_y < 0: self.ball_y_speed = 7

    def render(self):
        # Draw ball on the screen
        screen.blit(self.ball_pic, (self.ball_x, self.ball_y))

pygame.init()

screen = pygame.display.set_mode((640, 480))

ball1 = Ball(30, 30)
ball2 = Ball(200, 100)
ball3 = Ball(500, 400)

while 1:
    for event in pygame.event.get():
        if event.type == pygame.QUIT:
            sys.exit()

    screen.fill((90, 230, 90))

    ball1.update()
    ball1.render()
    ball2.update()
    ball2.render()
    ball3.update()
    ball3.render()

    pygame.display.flip()
    pygame.time.wait(10)
```

这可能比清单 111 中的程序更长，但它有一个巨大的好处，即：球现在是一个对象，而不是被硬编码到主代码中。确实，它



这意味着我们可以创建并为多个球制作动画，在这个增强程序中我们确实如此！

我们的 'Ball' 类有三个方法。'__init__' 用于设置初始起始位置，该位置通过主代码中的参数提供。在这个方法中，我们还设置球的初始速度，以及用于显示它的图像（'ball.bmp'）。因此，每次我们创建 'Ball' 的实例时，都会设置好这些数据。

接下来，我们在游戏的每个循环中调用每个球的第二个方法 - 'update'。这会相应地更新球的位置和速度，并且因为它是在类中 **内部** 完成而不是在主代码中，所以它是按球逐个处理的。我们创建的每个球都有自己的属性和方法，因此所有球都独立工作。最后，我们有一个 'render' 方法来显示球；我们可以把它放在主代码中，但最好将其放在类中，以防我们以后想添加更多效果或更改渲染过程。

现在，我们的主代码更短、更优雅。在第 28 到 30 行，我们创建三个带有起始位置的球，然后启动主循环。与之前一样，我们检查用户是否关闭了窗口；否则，我们填充屏幕并通过调用三个球的 'update' 和 'render' 方法来处理它们。因为所有球都有不同的起始位置，所以它们独立移动 - 试着添加更多球和起始位置。

## 独一无二的类 继承

在 OOP 中我们接下来要看的概念叫做继承。这与通过遗嘱获得金钱或财产无关，而是类建立在其他类之上的一种方式，'继承' 它们的方法和属性。你为什么要这样做呢？嗯，考虑一下如何处理大量非常相似但又有几个关键差异的数据类型——并且你想使用 OOP 来处理这些数据。你可以为每种数据类型创建单独的独立类，但会有大量代码重复，而且效率不高。

因此，更好的方法是定义一个具有共同元素的 '基类'，然后定义从基类继承特征的 '子类'。这是一个很好的例子：想象你正在编写一个涉及多种不同车辆类型的游戏或模拟，并且你想为每种车辆类型提供自己的类。哪些属性是它们共有的？

所有车辆在屏幕上都会有 X 和 Y 位置，以及速度。所有车辆可能还有用于在屏幕上移动和渲染它们的常见方法，就像清单 118 中的球一样。所有这些都可以放入 'Vehicle' 基类中——然后我们可以开始考虑特定车辆类型的子类。例如，'挖掘机' 需要 'Vehicle' 类的所有功能，但还会 **另外** 拥有仅挖掘机才能执行的特定方法，例如 'dig'。同样，直升机类也可能需要基于 'Vehicle' 类，但需要自己的 'z_pos'（高度）变量，因为它可以离开地面。看看这个：

```
LISTING 119:
1 class Vehicle:
2 def __init__(self, x, y):
3 self.x_pos = x
4 self.y_pos = y
5 self.x_speed = 0
6 self.y_speed = 0
7
8 def update(self):
9 print("Moving...")
10 self.x_pos += self.x_speed
11 self.y_pos += self.y_speed
12
13 def render(self):
14 print("Drawing...")
15 Inherit methods and attributes from Vehicle class
16 class Digger(Vehicle):
17 def __init__(self, x, y):
18 Vehicle.__init__(self, x, y)
19 Initialise the 'Vehicle' bits first...
20 def dig(self):
21 Then add this 'dig' method, specific to this 'Digger' class
22 print("Digging...")
class Helicopter(Vehicle):
    def __init__(self, x, y, height):
        Vehicle.__init__(self, x, y)
        self.z_pos = height

car = Vehicle(10, 20)
car.update()
car.render()

digger = Digger(50, 90)
digger.dig()

chopper = Helicopter(200, 400, 50)
chopper.update()
```

清单 119 演示了如何让一个类继承另一个类，但你也可以让类从多个类继承——只需在类定义的括号中用逗号分隔地列出它们即可。不过请注意，这会使你的程序变得非常复杂且难以调试，因此只有在绝对需要时才这样做！

为了保持此处代码清单简短并专注于继承，我们省略了任何游戏/模拟逻辑——我们只是添加了几个 'print' 指令来显示正在发生的情况。第 1 行创建的 'Vehicle' 类很简单，遵循了我们之前讨论的原则。它有一些将对所有车辆共有的属性和方法。

不过在第 16 行，我们做了一些不同的事情：在类名旁边，我们在括号中添加我们想要 '继承' 的类的名称。因此，'Digger' 类现在拥有 'Vehicle' 的所有属性和方法，而无需我们单独编写它们。这真是个省时的好方法！不过，我们需要确保调用 'Vehicle' 类自身的 '__init__' 例程——这就是我们在第 18 行所做的，传递我们接收到的值。在第 20 行，我们定义了一个名为 'dig' 的方法，该方法仅特定于此类。'Vehicle' 基类的普通实例将无法使用此方法；只有 'Digger' 的实例可以。

第 23 行的 'Helicopter' 类也继承自 'Vehicle'，并运行该类的 '__init__' 例程，但还添加了其自身的 'z_pos' 属性变量，用于跟踪车辆的高度。只有从 'Helicopter' 实例创建的对象才能使用此属性——普通车辆或挖掘机不行。在第 28 到 36 行，我们展示了这是如何工作的：如果你尝试 'car.dig()'，你会得到一个错误，并且你可以看到在第 35 行创建 'Helicopter' 对象时需要传递三个参数。最后一行只是演示我们仍然可以使用 'Vehicle' 基类的 'update' 方法，因为 'Helicopter' 继承了它。

## 独一无二的类 使用 slots

为了结束本节，我们将看一种对对象拥有更多控制权的方法——具体来说，就是它们可以拥有的属性。通常，当你创建对象时，你可以在程序运行过程中向它们添加额外属性，即使它们不在类定义本身中。这里有一个演示此操作的程序：

```
class MyClass:
    def __init__(self, passed_number):
        self.number = passed_number

x = MyClass(10)
print(x.number)
x.text = "Hello"
print(x.text)
print(x.__dict__)
```

我们像往常一样设置了一个新的类定义，其中包含一个名为 'number' 的单个属性。当我们在第 5 行创建此类的实例时，我们为该属性设置了值 10。到目前为止，一切都好——但是第 8 行会发生什么？在这里，我们为这个类的实例创建了一个 **新** 属性，一个文本字符串属性，尽管类定义没有指定它。

现在，这没问题；对于你的许多程序来说，能够即时创建新属性是一种好处。但是，也有一些缺点：属性存储在字典中，处理需要时间，而且对 RAM 不是很高效。这个特定于对象的字典称为 '_dict_'（每边两个下划线），在清单 120 中我们展示了它的内容：{‘number’: 10, ‘text’: ‘Hello’}。

为了提高性能并节省内存，你可以告诉 Python **不** 使用字典来存储实例属性。相反，你可以指定确切允许哪些属性，这样就不能创建其他属性。这是通过使用 'slots' 实现的，它的工作原理如下：

### 清单 121：

```
class MyClass(object):
    __slots__ = ('number', 'name')

    def __init__(self, passed_number):
        self.number = passed_number

x = MyClass(0)
print(x.number)

x.name = 'Bob'
print(x.name)

x.text = "Hello"
```

与清单 120 相比，这里有两个主要更改：在第 1 行，我们指定 'MyClass' 应该继承自通用的 'object' 类，在第 2 行，我们设置我们的 '_slots_'（两边都有现在熟悉的双下划线），指定此类实例中确切允许哪些属性。因此，我们说 'number' 和 'name' 是允许的——其他都不行。

在从第 6 行开始的主代码中，我们创建了那些 'number' 和 'name' 属性——但看看第 12 行发生了什么。在这里，我们试图创建一个名为 'text' 的新实例属性，但 Python 不喜欢这样做；它会以错误终止程序：“AttributeError: ‘MyClass’ object has no attribute ‘text’。”

如前所述，使用 slots 来指定属性可以带来性能改进和内存节省。你不会在像清单 120 和 121 这样的小型简单程序中注意到这一点，但如果你正在编写一个创建数千个对象并需要快速处理它们的更复杂的应用程序，使用 slots 而不是默认字典可以带来改变。

作为一个例子，这里有一个来自酒店评论网站工程师的博客文章，该网站广泛使用 Python。仅通过使用 slots 并添加一行代码，该工程师在他的 Web 服务器上节省了超过 9GB（是的，千兆字节！）的 RAM：**http://tech.oyster.com/save-ram-with-python-slots/**。

## 挑战自己

- 1. 类定义中的函数称为什么？
- 2. 我们如何快速区分函数调用和创建新类的实例？
- 3. ‘__init__’ 方法有什么特别之处？
- 4. 什么是 ‘setter’？
- 5. 什么是 ‘class variable’？

## 书的结束——但你的编程生涯的开始

至此，我们来到了（至少本书主要部分的结束——不要错过这些示例程序和进一步阅读的资源）。我们详细探讨了 Python，现在你拥有了开始编写自己的程序所需的技能、技巧和知识。或者，如果你想在现有的 Python 项目上工作，你现在可以理解和修改他人的代码——当然，前提是代码写得好！

我们 Hayes 希望你觉得这本书有用、有趣且充满乐趣，并祝你在新的编程爱好或职业生涯中一切顺利。如果你对我们提供的解释或代码清单有任何疑问，可以联系我们 codingmanual@haynes.co.uk —— 或者如果你只是想告诉我们你正在用新的 Python 知识做什么，我们很乐意听到你的消息。

祝编程愉快！





# 09.

## 示例程序

- 在本节中
- 击球游戏 ...... 114
- 员工目录 ...... 116
- 文本编辑器 ...... 120
- 标题 ...... 120

本书中的大部分代码清单都简短精炼，以便你在学习 Python 的特定功能和技巧时，不会被无关的冗余内容分散注意力。不过，你可能渴望看到一些完整的程序，因此我们在此包含了几个供你研究、修改和在此基础上开发。

所有这些程序都使用本书中介绍的技术，但作为完整示例，并在代码后附带了一些我们会解释的额外片段。我们希望它们能激发你开始编写自己的应用，并欢迎你随意获取任何代码片段并重复使用！

## 示例程序

### 击球游戏

你可以在包含代码清单的 zip 文件中找到此程序（http://haynes.com/en-gb/codingmanual）：它名为 'batandball.py'，你还会在旁边找到球和球拍图像。这是一个简单的演示，详细阐述了我们在清单 111 中创建的简单弹球演示。

不过，这次我们通过在屏幕底部添加一个球拍来稍微增加趣味性。使用光标键将球拍向左和向右移动，并尽量让球留在屏幕上——这样你的分数就会不断上升，并在左上角显示。如果你没接住球，球从屏幕底部掉出去，游戏就结束了！

```
1 import pygame, sys, random
2
3 pygame.init()
4
5 screen = pygame.display.set_mode((640, 480))
6
7 # Set up a new font
8 font = pygame.font.Font(None, 36)
9
10 score = 0
11
12 ball = pygame.image.load("ball.bmp")
13 ball_x = 10
14 ball_y = 10
15 ball_x_speed = 7
16 ball_y_speed = 7
17
18 bat = pygame.image.load("bat.bmp")
19 bat_x = 260
20 bat_y = 430
21
22 while 1:
23 for event in pygame.event.get():
24 if event.type == pygame.QUIT:
25 sys.exit()
26
27 score += 1
28
29 # Check for arrow key presses.
30 # and move bat accordingly.
31 pressed = pygame.key.get_pressed()
32 if pressed[pygame.K_RIGHT] and bat_x < 512:
33 bat_x += 15
34 if pressed[pygame.K_LEFT] and bat_x > 0:
35 bat_x -= 15
36
37 ball_x += ball_x_speed
38 ball_y += ball_y_speed
39
40 # Collision detection code
41 if ball_x > bat_x and ball_x < bat_x + 112 and ball_y > 400:
42 ball_y_speed = -(random.randint(5, 15))
43
44 if ball_x > 610: ball_x_speed = -(random.randint(5, 15))
45 if ball_y < 450: break
46 if ball_x < 0: ball_x_speed = random.randint(5, 15)
47 if ball_y < 0: ball_y_speed = random.randint(5, 15)
48
49 screen.fill((240, 255, 255))
50
51 # Generate and render score text
52 scoretext = font.render("Score: " + str(score), 1, (30, 30, 30))
53 screen.blit(scoretext, (10, 10))
54
55 screen.blit(ball, (ball_x, ball_y))
56 screen.blit(bat, (bat_x, bat_y))
57
58 pygame.display.flip()
59 pygame.time.wait(10)
60
61 print("Your score was:", score)
```

![](img/1ce1cfa4b66d7134704755403865ddaf_116_0.png)

在此我们介绍了几个要点。在第 8 行，我们设置了一个字号为 36 的字体。请注意，我们将名称设置为 'None'，这告诉 Pygame 使用任何可用的字体（其默认字体）。这是确保你的游戏完全跨平台的好方法——即它们可以在 Windows、macOS 和 Linux 上运行而不会出现任何问题。如果你开始尝试使用特定于系统的字体，以后可能会遇到困难。

第 31 到 35 行处理用户输入。我们检查用户是否按下了左或右光标键，然后分别将球拍向左或向右移动 15 像素。我们还进行了一些检查，以确保球拍不能完全移出屏幕。有关可以在 Pygame 中扫描的键的完整列表，请参见 www.pygame.org/docs/ref/key.html。

第 41 和 42 行负责碰撞检测；也就是说，检查球是否击中了球拍，如果是，则将球的垂直速度改为负值。看看这里的代码，你可以看到我们检查球的位置是否在球拍顶部附近，同时要记住球宽 32 像素，球拍宽 128。这个碰撞检测代码非常简单，没有考虑球来的角度——但它能完成任务。

还要注意在第 42、44、46 和 47 行使用随机数来生成球的速度。这纯粹是为了让游戏更有趣，因为玩家不会知道球碰到墙壁后会如何反弹！在第 42 和 44 行，我们生成 -5 到 -15 之间的负速度，而在其他行上，我们生成 5 到 15 之间的正速度。与弹球演示一样，这些值会在主游戏循环的每次迭代中添加到球的位置上。

在第 52 和 53 行，我们生成分数文本字符串（包括 'score' 变量的内容）并显示它。最后，一旦游戏结束，我们就在命令行上打印最终得分。

## 示例程序

### 员工目录

我们在本书中几次使用了员工目录示例——现在是时候创建一个完整的程序了，使用 OOP、pickling、列表、数据存储以及我们探索的许多其他技术。你可以在 zip 文件中找到它，名为 'employeedir.py'，请浏览一下，然后查看此处清单下方的解释。要运行此程序，你需要安装 'dill' 模块，因此请先输入此命令：'pip3 install dill'。

```
1 import sys, os
2
3 import dill as pickle
4
5 class Employee(object):
6     def __init__(self, passed_name, passed_number, passed_comment):
7         self.name = passed_name
8         self.number = passed_number
9         self.comment = passed_comment
10
11    def find(self, search_term):
12        if self.name.lower().find(search_term.lower()) != -1:
13        elif self.number.lower().find(search_term.lower()) != -1:
14        elif self.comment.lower().find(search_term.lower()) != -1:
15        else:
16            return 0
17
18    def show(self):
19        print("Name: ", self.name)
20        print("Number: ", self.number)
21        print("Comment: ", self.comment)
22
23    def load_data(filename):
24        try:
25            global employees
26            file_data = open(filename, "rb")
27            employees = pickle.load(file_data)
28            print("\nData loaded - hit enter to continue...")
29            file_data.close()
30        except OSError as err:
31            print("File couldn't be opened.")
32            print(err)
33            sys.exit(1)
34
35 def save_data(filename):
36    try:
37        global employees
38        file_data = open(filename, "wb")
39        pickle.dump(employees, file_data)
40        file_data.close()
41        print("\nData saved - hit enter to continue...")
42    except OSError as err:
43        print("File couldn't be saved.")
44        print(err)
45        input("\nHit enter to continue...")
46
47 employees = []
48 choice = 0
49
50 if len(sys.argv) == 1:
51     print("No filename specified - starting with empty data.")
52     input("Hit enter to continue...")
53 else:
54     load_data(sys.argv[1])
55
56 while choice != 6:
57     if sys.platform == "win32":
58         os.system("cls")
59     else:
60         os.system("clear")
61
62     print("===== Employee Directory Manager 2.0 =====")
63     print("1. List employees")
64     print("2. Add employee")
65     print("3. Delete employee")
66     print("4. Search employees")
67     print("5. Save data")
68     print("6. Exit")
69
70     choice = int(input("\nEnter your choice: "))
71
72     if choice == 1:
73         for x in range(0, len(employees)):
74             print("\nEmployee number: ", x + 1)
75             employees[x].show()
76         input("\nHit enter to continue...")
77
78     elif choice == 2:
79         name = input("\nEnter employee name: ")
80         number = input("Enter employee number: ")
81         comment = input("Enter employee comment: ")
82         employees.append(Employee(name, number, comment))
```



```
87 input("\nEmployee added - hit enter to continue...")
88 ...
89 elif choice == 3:
90 number = int(input("\nEnter employee number to remove: "))
91 if number > len(employees):
92 input("No such employee! Hit enter to continue...")
93 else:
94 del employees[number - 1]
95 input("\nEmployee removed - hit enter to continue...")
96 ...
97 elif choice == 4:
98 search_term = input("\nEnter a name, number or comment: ")
100 for x in range(0, len(employees)):
101 result = employees[x].find(search_term)
102 if result == 1:
103 print("\nEmployee number:", x + 1)
104 employees[x].show()
105 input("\nHit enter to continue...")
106 ...
107 elif choice == 5:
108 filename = input("\nEnter a filename: ")
109 save_data(filename)
```

routines, but the Dill versions will be used instead.

在这个程序中，每个员工都是一个对象；类定义包含三个属性，分别用于员工的姓名、编号和注释（程序用户想要添加的任何额外数据）。此外，每个对象都有一个 'find' 方法，它接受一个搜索参数。如果在员工数据的任何位置找到搜索参数，则该方法返回 1；否则返回 0（零）。还有一个 'show' 方法，它只是显示员工的详细信息。

我们定义例程来使用 pickle 加载和保存数据，执行一些检查并显示按回车键继续的提示（'input' 例程非常适合此目的——我们可以直接丢弃它返回的数据）。然后我们设置 'employees' 列表，它将是一个类实例列表，并启动主循环。程序根据其运行的操作系统清除屏幕，然后显示菜单并相应地响应选择。

查看第 76 到 80 行：我们设置了一个循环，遍历列表中的每个对象，并调用其 'show' 方法。对于用户来说，员工编号从 1 开始（因此第 78 行有 '+ 1'），但我们在内部知道 Python 列表是从零开始的。程序的其余部分应该相当简单——所以为什么不尝试修改它呢？你可以添加一个菜单项和一段代码来修改现有员工，询问员工编号，然后询问更新后的详细信息。或者，你可以添加另一个菜单项，提供显示特定范围员工的功能，例如从 5 开始到 10 结束。

'Dill' 模块提供与 pickle 相同的功能，但对于存储类和对象实例更加灵活。我们在第 2 行导入它，但使用 'as' 更改了程序中对它的引用方式。这样我们就可以使用熟悉的 'pickle.load' 和 'pickle.dump'

![](img/1ce1cfa4b66d7134704755403865ddaf_118_0.png)

这个现成的员工目录工具建立在本书贯穿始终的技术之上，并可以扩展以支持更多数据和功能。

## 示例程序

### 文本编辑器

你将在 zip 文件中找到下一个示例程序 'texteditor.py' —— 正如你可能从名字猜到的那样，它是一个文本编辑器。没错，得益于 Tkinter，我们可以实现一个可用的编辑器，具有文件加载和保存功能、可点击的菜单和其他功能，全部仅需 43 行代码（如果删除我们出于美观原因添加的空行，甚至更少）。

![](img/1ce1cfa4b66d7134704755403865ddaf_119_0.png)

```
from Tkinter import *
from Tkinter import scrolledtext
from Tkinter import filedialog
from Tkinter import messagebox
import sys

def open_file():
    file = filedialog.askopenfile(mode = "r")
    if file != None:
        text.delete("1.0", END)
        text.insert("1.0", file.read())
        file.close()

def save_file():
    file = filedialog.asksaveasfile(mode = "w")
    if file != None:
        file.write(text.get("1.0", END))
        file.close()

def about_dialog():
    messagebox.showinfo("About", "Version 1.0\nEnjoy!")

def exit_app():
    sys.exit(0)

root_win = Tk()
root_win.title("Text Editor")
root_win.geometry("640x480")

main_menu = Menu(root_win)
root_win.config(menu = main_menu)

file_menu = Menu(main_menu)
main_menu.add_cascade(label="File", menu = file_menu)
file_menu.add_command(label="Open", command = open_file)
file_menu.add_command(label="Save", command = save_file)
file_menu.add_command(label="About", command = about_dialog)
file_menu.add_command(label="Exit", command = exit_app)

text = scrolledtext.ScrolledText(root_win, width = 80, height = 30)
text.pack(fill = "both", expand = "yes")

root_win.mainloop()
```

让我们从第 26 行开始，这是执行的起点：我们创建一个新的根窗口并相应地设置其大小和尺寸。在第 30 和 31 行，我们创建一个新菜单并将其应用到根窗口。目前这只是一个空菜单栏，因此在第 33 和 34 行，我们在菜单栏中创建一个新项——一个 'File' 菜单。然后，从第 35 到 38 行，我们向这个 'File' 菜单添加条目，使用 'command' 参数将菜单条目与我们在文件前面定义的函数关联起来。

第 40 行在我们的根窗口内创建一个新的文本输入小部件，而第 41 行将其打包到根窗口中，指定它应该填充窗口，并在用户调整窗口大小时进行扩展。因此，我们最终得到一个填满整个窗口的文本输入框——当然，Windows 和大多数 Linux 发行版顶部的菜单栏除外。

现在我们可以查看与菜单项关联的函数了：在第 8 行，我们弹出一个对话框并要求用户选择要打开的文件；然后我们可以访问这个文件，即我们的 'file' 对象。如果打开文件成功，我们希望在添加新文本之前删除文本输入小部件中任何现有内容——所以第 10 行就是这么做的。这里的 '1.0' 指的是文本小部件内容的第一行和第一个字符，这意味着我们又要学习另一个荒谬的编号系统！没错，在 Tkinter 术语中，行号从 1 开始计数，行上的字符从零开始计数。你只需要习惯它……

因此，在第 10 行，我们从文件的开头删除到 'END'，这是一个特殊关键字，表示文件的末尾。然后在第 11 行，我们将文件的内容插入到文本区域的开头。对于保存文件，过程类似；从第 14 行开始，我们弹出一个对话框来选择要保存的文件名，然后使用 'text.get' 连同数据的开始和结束位置来获取输入小部件中的所有文本并将其写入文件。

最后，在第 21 行，对于 'About' 菜单项，我们弹出一个带有两个参数的简单对话框：标题和要显示的文本。请注意，我们可以使用 '\n' 换行符来分隔对话框内的行。就这样！我们在这里了解了 Tkinter 的更多功能，因此一旦你探索完这个程序并想要编写更多图形应用程序，请访问 https://wiki.python.org/moin/Tkinter 查看详细的资源、技巧和指南列表。

![](img/1ce1cfa4b66d7134704755403865ddaf_120_0.png)

### 标题

我们的最终程序演示了如何从互联网检索和解析信息。回到第 105 个清单中，我们创建了一个非常简单的网页‘浏览器’，它从 Web 服务器拉取 HTML 数据并在屏幕上显示——但我们并没有对数据本身做任何处理。我们基本上只是检索了一堆字节并将其打印出来。

这一次，我们将把接收到的数据处理成更易读的形式。为了实现这一点，我们将从流行的 Reddit 讨论网站获取一批标题，用户在那里发布文章链接，然后就这些文章进行讨论。首先，如果你以前从未去过 Reddit，请访问 https://www.reddit.com/r/worldnews/ 了解它的样子——你将看到一份关于世界新闻事件的标题列表，这些标题链接到各种网站上的文章。在每个标题下方，你会看到一个指向评论的链接，Reddit 用户在那里讨论新闻。

除了 Reddit 的 'worldnews' 板块（一个板块也被称为 'subreddit'）之外，还有其他板块。例如，https://www.reddit.com/r/unitedkingdom/ 用于关于英国的文章和讨论，而 https://www.reddit.com/r/python/ 则涵盖 Python 编程语言。

现在，我们将编写一个程序，从 subreddit 提取一批标题并显示它们，每 60 秒更新一次标题，以防有新标题发布。如果你有多显示器设置，可以将运行此程序的窗口放在显示器的角落，以便在工作的同时跟踪事件。或者，如果你特别有雄心，可以设置一个带有小型 LCD 显示屏的树莓派来显示标题。（有关更多树莓派项目，请参阅 https://haynes.com/en-gb/raspberry-pi-2-manual/ 的 Haynes 手册。）

如果你在 Web 浏览器中访问 'worldnews' subreddit 并查看 HTML 源代码，你会发现它非常复杂——那么我们如何从中提取标题呢？解决方案是使用该 subreddit 的 RSS ‘feed’ 或数据。RSS（富站点摘要）是一种基于 XML 的数据格式，仅包含网页的基本内容，并且比 HTML、CSS 和 JavaScript 的庞大混合体要容易处理得多。

你可以看看 RSS 长什么样：在浏览器中访问 https://www.reddit.com/r/worldnews/.rss（注意末尾的 '.rss'）并再次查看源代码。它全在一行上，所以你需要滚动一下，但你可以看到它简单得多。最重要的是，它包含我们可以为标题显示程序提取的元素：标题和链接。

下面是这个程序。要解析 RSS，我们需要 'feedparser' 模块，所以请事先使用 'pip3 install feedparser' 安装它。你将在 zip 文件中找到这个程序，文件名为 'headlines.py' —— 我们为其添加了一些额外功能，可选择显示链接并根据特定主题过滤标题。

```
import feedparser, time
import sys, os

subreddit = input("Enter the subreddit (eg 'worldnews') to view: ")
no_of_items = int(input("How many headlines do you want to show?"))
show_urls = input("Show URLs as well? y/n: ")
filter = input("Enter a word or term you want to filter out: ")

while 1:
    if sys.platform == "win32":
        os.system("cls")
    else:
        os.system("clear")

    myfeed = feedparser.parse("http://www.reddit.com/r/" + subreddit + ".rss")

    if len(myfeed['entries']) == 0:
        print("Subreddit not valid")
        sys.exit()

x = 1

for post in myfeed.entries:
    if len(filter) > 0:
        if post.title.lower().find(filter.lower()) == -1:
            print(post.title)
            if show_urls == "y":
                print(post.link)
    else:
        print(post.title)
        if show_urls == "y":
            print(post.link)
    x += 1
    if x > no_of_items:
        break

time.sleep(60)
```





![](img/1ce1cfa4b66d7134704755403865ddaf_122_0.png)

导入所需的模块后，我们在第 4 到 7 行向用户提出几个问题。‘filter’部分要求输入应被过滤掉的单词或术语——因此包含该文本的标题将不会显示。

在第 9 行，我们设置一个无限循环，然后在第 10 到 13 行，我们使用特定于操作系统的例程清除屏幕，如前所述。第 15 行和第 16 行实际上属于同一行代码，但使用反斜杠字符分开，以便在此书中获得更好的格式。这些行完成关键工作：它们告诉 'feedparser' Python 模块检索用户指定的子版块的 RSS 数据，然后将其存储在我们的 'myfeed' 对象中。但是，如果用户输入了不存在或为空的子版块，'myfeed' 中将没有项目，因此我们应该退出——这正是我们在第 18 到 20 行检查的内容。

第 22 行设置一个名为 'x' 的临时计数器变量，我们使用它来确保只显示用户在第 5 行输入的标题数量。（Reddit 的 RSS 源最多包含 25 个标题，因此如果用户输入更高的数字，将不会产生影响。）在处理每个标题时，我们递增这个 'x' 变量，并在 'x' 大于用户输入的 'no_of_items' 值时结束显示。

第 24 到 36 行设置一个带有多级缩进的循环。该循环遍历 'myfeed' 数据中的每个 Reddit 帖子（消息），然后获取标题（'post.title'）和链接（'post.link'）。我们检查用户是否在第 25 行输入了要过滤掉的单词，如果是，我们检查标题是否在第 26 行包含该单词。如果不包含，我们显示标题，并可选地在下方括号中显示链接。

如果用户没有输入任何过滤词，将执行第 31 到 33 行的缩进代码。最后，在第 38 行，我们使程序暂停一分钟，然后第 9 行的无限循环开始下一次迭代，并从子版块检索一组更新的标题。

许多网站提供 RSS 源，因此您可以自定义此程序，从互联网提取各种数据，对其进行解析并以不同方式显示。例如，您可以制作天气应用，或访问体育数据并显示结果。尝试在网上搜索 'weather RSS' 或 'sports RSS' 以找到一些源，有关 'feedparser' 模块的更多信息，请参阅 https://pythonhosted.org/feedparser/ 上的文档。

# 10. 附录

## 本节内容

- 挑战答案 124
- 有用资源 125
- 索引 126

## 附录

### 挑战答案

### 第 02 节

- 1. 必须以字母开头，且不能使用现有的函数或关键字名称
- 2. 'b = int(a)'
- 3. 带有小数点的数字，例如 1.234
- 4. 'a += 5'
- 5. 25；它将 5 乘以 3，然后将结果加到 10 上。要得到另一个结果 45，请使用 '(10 + 5) * 3'，以便先执行加法

### 第 03 节

- 1. 'if a == 2' – 双等号表示比较。单个等号表示赋值
- 2. 大多数 Python 程序员偏好使用空格（例如每个缩进级别四个空格），但这无关紧要。最重要的是保持一致！
- 3. 如果 'a' 小于或等于 5
- 4. '.lower()'
- 5. 'break'

### 第 04 节

- 1. 在开头，以便 Python 在主代码尝试调用它们之前就知道它们的存在
- 2. 它们包含参数——传递给函数的数据。这些数据随后可作为函数内部的变量访问
- 3. 'def test(a = 10)'
- 4. 'return'
- 5. 局部变量仅在创建它们的函数内部可访问；全局变量可以在其他函数和主代码中访问

### 第 05 节

- 1. 'mystring[4]' – 请记住，遍历元素时我们从零开始计数！
- 2. 元组使用圆括号定义且其内容不可更改；列表使用方括号定义且其内容可更改
- 3. 'mylist.sort(key=str.lower)'
- 4. 'del employees["Bob"]'
- 5. 'def summary(*data):'

### 第 06 节

- 1. '\n'
- 2. 'wb'
- 3. 'seek(offset)'
- 4. 0 到 65535（包含）
- 5. 导入 'sys' 模块，它将位于 'sys.argv[1]' 中

### 第 07 节

- 1. 导入 'sys' 模块并检查 'sys.platform' – 对于 Windows 它是 'win32'，对于 Linux 它是 'linux'，对于 macOS 它是 'darwin'
- 2. 导入 'os' 模块并执行 'os.system("test.exe")'
- 3. 导入 'random' 模块并使用 'random.randint(20, 90)'
- 4. 执行 'display.flip()'
- 5. 将变量和函数定义放在单独的文件中，例如 'mymodule.py'，然后在主代码文件中使用 'import mymodule'

### 第 08 节

- 1. 方法
- 2. 在良好的编码实践中，所有类名都以大写字母开头
- 3. 每当创建类的新实例时，它都会被调用
- 4. 每当设置/更改某个属性时自动调用的方法
- 5. 在类的所有实例之间共享的变量

## 有用资源

以下是一份在开始编写更长的 Python 程序时可能有帮助的网站列表。

## Python 语言

- www.python.org – Python 的主要网站，提供下载、文档和邮件列表（用于讨论和获取帮助）
- https://wiki.python.org/moin/ – Python 的 wiki，提供更多指南和文档的链接，包括非英语语言
- https://wiki.python.org/moin/Applications – 用 Python 编写的应用程序精选；如果您想向现有项目贡献代码，这很有用
- https://github.com/trending/python – 流行的开源 Python 应用程序；大量可供查看和复制的代码（如果许可证允许！）
- http://snippets.readthedocs.io/en/latest/ – ‘代码片段’（简短的 Python 代码片段）集合，解释如何完成各种任务

## 社区

- www.reddit.com/r/Python/ – Reddit 上的一个社区，Reddit 是一个国际讨论板；适合寻求帮助和分享技巧与想法
- www.reddit.com/r/raspberry_pi/ – 类似于上述内容，涉及一些 Python 内容，但主要关注树莓派
- 树莓派
- http://python-forum.io/ – 讨论论坛，您可以在其中从其他 Python 程序员那里获得帮助并分享代码片段
- www.python.org/community/irc/ – IRC（互联网中继聊天）频道，用于与其他 Python 开发者进行实时文本讨论

## 材料

- https://search.creativecommons.org – Creative Commons 搜索，用于为您的项目查找可重复使用的媒体（图像、音乐、视频）
- http://tango.freedesktop.org/Tango_Icon_Library – 一组吸引人且可重复使用的图标（参见 ‘tango-icon-theme’ 下载）
- http://opengameart.org – 可用于游戏和多媒体软件的可重复使用图像
- http://ccmixter.org – 您可以在游戏中使用的 Creative Commons 音乐

## 索引

管理员 73
和（运算符）35
Amiga OS 90
Android 10
追加（文件）74
追加（列表）参见 data
ASCII 文本 17
赋值 22-23, 25

球拍球游戏 114
二进制数参见 data
代码中的空行 32
按钮 99-101
字节 77, 80-81

不区分大小写的字符串排序 62
cat（命令）73
cd（命令）16, 17
chr（函数）52
圆，面积 91, 99
类 105-111
属性 106-111, 117
基类 109
定义 105, 117
泛型 111
获取 107
继承 109-110
初始化 105
实例 105
逻辑 107-109
方法 37, 105-111
对象 72, 97, 105-111, 117, 119
self 106
设置 107
槽 110-111
子类 109
变量 106
私有 107
clear/cls（命令）90
关闭（文件）72, 74
代码块 33
Code Club 6

碰撞检测 115
比较 32-37
不区分大小写 37
链式比较 35
等于 34
小于 34
大于 34
多重 33
不等于 34
命令行（提示符）12, 14, 15, 16, 17, 78
参数（实参）78
注释 28
条件语句参见 comparisons 和 if
CPU（中央处理器）7
CSS（层叠样式表）93, 120
CSV（逗号分隔值）76, 77

Darwin（macOS）89
数据 56-85
二进制数 77-78, 80
字典 63-66, 76, 82
键 64
混合数据 64
特定于对象 111
值 64
元素 40, 56-57, 60
更改 61
排序、添加和删除 62-63
位置在 80
处理 82-85
JSON 格式 83-85
列表 39-40, 60-63, 92, 108, 116
追加 62
推导式 85
元素 40, 61-63
子列表 60, 62
解包 69
偏移量 80
打开（加载）72, 75
ord 78
解析 77, 78, 82
序列化 82, 116
转储例程 82, 117
加载例程 82, 117
读取 75, 80
二进制读取 77-78
读取行 75
只读模式 75, 80
搜索 79-81
忽略大小写 79
定位 80
存储 116
结构化数据 76
结构 56-57
切片 59, 60-61
分割 76
元组 57-59, 67, 69, 92
元素 61
不可变 60
解包 69
单词 81
写入（保存）72-74, 83
日期和时间（当前）91
字典参见 data
Dill（模块）参见 模块
教育，编程在 6
元素参见 data
elif 35-37, 65
else 35-37
Emacs 文本编辑器 17
嵌入式设备 88
员工目录程序 116
end（print 参数）52, 75
enumerate（函数）61-62, 79
等号 22
错误消息 17
属性错误 111
文件错误 73
权限被拒绝 73
递归错误 46
事件 98




- 异常处理 73, 75
- exec (函数) 51-52
- extend (列表) 62
- filedialog (Tkinter) 118-119
- 文件名 78, 82
- split 95
- Finder (mac) 16
- 翻转例程 97
- 浮点数 27, 53
- 流程图 34, 36, 38
- 字体 115
- for 循环 参见循环
- 函数 25, 27, 44-53
  - 调用 (执行) 44
  - 创建 (定义) 44
  - 传回结果 28
  - 无限递归 47
  - 多个 45
- 千兆字节 77
- 图形用户界面 (GUI)
  - 应用程序 99-101
  - PyQt 101
  - PySide 101
  - Tkinter 99-101
  - 工具包构想 101
  - wxPython 101
- 井号 28
- 头条新闻程序 120
- '你好，世界！' 20
- HTML (超文本标记语言)
  - 85, 93, 120-121
- 集成开发环境 (IDE)，列表 101
- if (比较) 32-37, 58, 65
  - 嵌套 33
- 图像处理 95
- import (模块) 参见模块
- 缩进 33, 83
  - 制表符 vs 空格 33
- 索引 (列表) 63
- init 参见类
- 输入 25-28
- 插入 (列表) 62
- 实例 参见类
- 整数 (int) 27, 28, 76
- 项目 (字典) 66
- Javascript 82, 120
- JPEG 文件格式 95
- 标签 参见Tkinter
- len (函数) 53
- Linux 10, 11, 89
  - 论坛 14
  - 在 Linux 上安装 Python 12
- 列表 参见数据
- 加载 参见数据
- 循环 38-40, 45 和全书
  - for 39-40, 58, 59, 61, 63, 66, 75, 76, 77, 85
    - 跳出 39
    - 无限 39, 98, 120-121
    - range 40
  - while 38-39
- macOS 10, 11, 15
  - 命令行 16
  - 在 macOS 上安装 Python 12
  - 制作纯文本 (文本编辑器) 16
- 恶意软件 73
- math (模块) 参见模块
- 数学运算符 24-25
  - 优先级 24
  - 简写 25
- 兆字节 77
- 内存 22, 56
- messagebox (Tkinter) 118-119
- 方法 参见类
- 模块化 44, 46, 50, 66, 104, 106
- 模块 6, 88-101
  - 创建 94
  - Dill 116-117
  - 文档 (一般) 89
  - feedparser 120-121
    - 文档 121
  - 导入 78, 82, 83
  - 管理 95
  - math 91, 100
    - 文档 91
  - os 90
    - 文档 90
  - Pillow (PIL) 95
    - 文档 96
  - Pygame 96-99, 115
  - random 91-92
    - 文档 92
  - socket 93
  - sys 78, 88
    - 文档 89
  - time 91
  - Tkinter 99-101, 118-119
    - 文档 101, 119
  - Untangle 85
    - 文档 85
- 取模运算 39
- Nano 文本编辑器 17
- NetBSD 93
- 网络编程 93
- 网络协议 94
- 换行符 65-66, 74, 75-76, 119
- Notepad 文本编辑器 15, 16
- Notepad++ 文本编辑器 17
- 面向对象编程 (OOP)
  - 104, 116
- 对象 参见类
- 偏移量 参见数据
- 打开 (文件) 参见数据
- 开源软件 10
- 操作系统 11, 15, 20, 78
- or (运算符) 35
- ord (数据) 参见数据
- OSError 参见异常处理
- os (模块) 参见模块
- pack 参见Tkinter
- 参数 21, 23
  - 任意数量的 67
  - 默认 48
  - 多个 47-48
  - 传递 47-49, 105
- PATH，将 Python 3.x 添加到 12
- 选取 参见数据
- pillow (模块) 参见模块
- Pip 模块管理器 95
- 纯文本编辑器 15
- 点击式应用程序 99
- pop (列表) 83
- 端口 (网络) 93
- pow (函数) 53
- print 20-21 和全书 参数 26
- 处理器 38
- PyGame (模块) 参见模块 Python
- 2.7 (版本) 12
- 3 (版本) 11, 12
  - 社区资源 125
  - 安装 11-14
    - Linux 12
    - MacOS 12
    - 树莓派 14
    - Windows 11
  - 解释器 20, 37, 45
  - 许可证 10
  - 发布级别 89
  - 设置 10-17
  - 代码风格指南 33
  - 版本号 89
  - 为何选择 6
  - 编写和运行程序 15
- random (模块) 参见模块 随机数 92
- range 40
- 树莓派 6, 120
  - 命令行 17
  - 在树莓派上安装 Python 14
- Raspbian 操作系统 14
- 原始文本 16
- 读取权限 17
- 读取 (文件) 参见数据 Readit (网站) 120-121
- 余数 39
- 删除多余数据 76
- 重复 38-40
- return (数据) 49, 67
- RGB 颜色值 97
- 富文本格式 17
- root 用户 73
- 根窗口 参见Tkinter
- round (函数) 53
- RSS (富站点摘要) 120-121 解析 120-121
- 保存 (文件) 参见数据 scrolledtext (Tkinter) 118-119
- 查找 参见数据 睡眠例程 91
- 切片 参见数据 SlickEdit 文本编辑器 17
- 槽 参见类 Socket (模块) 参见模块
- 源代码 (Python) 20
- 空格 (缩进) 33
- split (数据) 参见数据 Spotlight (mac) 16
- 电子表格 76
- SSH 17
- 存储介质 72
- strftime (格式化字符串时间) 91
- 字符串 21, 23, 26, 57
  - 字面量 23
  - 命名规则 23
  - 变量 23
- StringVar 例程 (Tkinter) 100
- 桩函数 65
- Sublime 文本编辑器 17
- sys (模块) 参见模块
- 制表符分隔文件 77 另请参见 CSV
- 制表符 (缩进) 33
- 终端 12
- 文本编辑器 15-17
  - 高级功能 17
  - 自动补全 17
  - Python 程序 118-119
  - 语法高亮 17
- 文本输入框 (Tkinter) 118-119
- TextEdit 16
- time (模块) 参见模块
- Tkinter (模块) 参见模块
- 三角函数 91 另请参见 math (模块)
- try 参见异常处理
- 元组 参见数据
- type (命令) 73
- Unicode 标准 52
- Untangle (模块) 参见模块
- 变量 22-23 和全书
  - 赋值 22-23, 25
  - 类 106
  - 全局 50-51
  - 列表 39-40
  - 局部 50-51, 105
  - 数值 24, 26
  - 作用域 50-51
  - 字符串 24, 26
- 视频游戏开发 96
  - Pygame 参见模块
- Vim 文本编辑器 17
- 网页浏览器 93
- 网页编辑器 15
- 网页服务器 120-121
- while 循环 38-39, 65
- 窗口 参见图形用户界面
- Windows (Microsoft) 11, 15, 89
  - 资源管理器 11
  - 在 Windows 上安装 Python 11
- with (关键字) 74
- 单词 (数据) 参见数据
- 文字处理器 15
- 写入 (文件) 参见数据
- XML (可扩展标记语言) 85
  - 转换为 Python 数据对象 85
- XTerm 12
- ZX Spectrum (Sinclair) 72

无论您的兴趣领域是什么，Haynes 都能满足您...

从涵盖当今道路上 95% 汽车的汽车保养与维修手册，到技术书籍和修复手册……涵盖从超级摩托车到踏板车的摩托车保养与维修手册及摩托车技术书籍……面向骑行者的手册包括《自行车书》和公路骑行……面向家庭的书籍包括管道手册、阁楼改造手册和家居维修……面向军事和航空的书籍，包括《D 日手册》和皇家海军潜艇手册……面向太空的书籍，包括《月球车手册》和哈勃空间望远镜手册……最后但同样重要的是，面向一般娱乐的书籍，包括《僵尸生存手册》和千年鹰号手册……

本页面展示的所有书籍可通过摩托车经销商、汽车配件店、自行车店、邮购渠道和书店等多种途径购买。我们持续更新与发展的政策意味着书目不断增加。如需了解完整书目的最新信息，请访问我们的网站。

www.haynes.com Haynes Publishing, Sparkford, Yeovil, Somerset BA22 7JJ, UK 电话 (01963) 440635

![](img/1ce1cfa4b66d7134704755403865ddaf_130_0.png)
![](img/1ce1cfa4b66d7134704755403865ddaf_130_1.png)
![](img/1ce1cfa4b66d7134704755403865ddaf_130_2.png)
![](img/1ce1cfa4b66d7134704755403865ddaf_130_3.png)
![](img/1ce1cfa4b66d7134704755403865ddaf_130_4.png)
![](img/1ce1cfa4b66d7134704755403865ddaf_130_5.png)
![](img/1ce1cfa4b66d7134704755403865ddaf_130_6.png)
![](img/1ce1cfa4b66d7134704755403865ddaf_130_7.png)
![](img/1ce1cfa4b66d7134704755403865ddaf_130_8.png)
![](img/1ce1cfa4b66d7134704755403865ddaf_130_9.png)
![](img/1ce1cfa4b66d7134704755403865ddaf_130_10.png)
![](img/1ce1cfa4b66d7134704755403865ddaf_130_11.png)
![](img/1ce1cfa4b66d7134704755403865ddaf_130_12.png)
![](img/1ce1cfa4b66d7134704755403865ddaf_130_13.png)
![](img/1ce1cfa4b66d7134704755403865ddaf_130_14.png)
![](img/1ce1cfa4b66d7134704755403865ddaf_130_15.png)
![](img/1ce1cfa4b66d7134704755403865ddaf_130_16.png)
![](img/1ce1cfa4b66d7134704755403865ddaf_130_17.png)

$19.99 / US$30.95 / CAN$36.95

## 编程

### 计算机编程 (初学者及以上)

![](img/1ce1cfa4b66d7134704755403865ddaf_133_0.png)
![](img/1ce1cfa4b66d7134704755403865ddaf_133_1.png)
![](img/1ce1cfa4b66d7134704755403865ddaf_133_2.png)

《编程手册》教您成为一名优秀程序员所需的一切。无论您是为了学校、工作还是仅仅作为爱好而想提升编程技能，这本全面指南介绍了能让您从初学者成长为经验丰富的开发者的工具、术语和概念。简单的解释和逐步指南带领您了解 Python 编程语言的特性，为您提供在现实世界中编写代码所需的一切。《编程手册》包含 121 个带注释的代码清单，展示语言特性并激励您编写自己的程序。

- 简介 – 什么是编程，为什么它很重要，以及为什么它越来越流行
- 设置 – 安装 Python 以及如何编写和运行程序
- Python 基础 – 打印文本、进行数学运算和获取输入
- 改变流程 – 条件语句和使用循环进行重复
- 函数 – 重用代码、传递参数和理解变量作用域
- 数据 – 结构、元组、列表和字典
- 加载和保存 – 从磁盘获取数据并在其中搜索
- 模块 – Python 内置、附加模块和创建自己的模块
- 类 – 发现面向对象编程的强大功能

此外：
- 示例程序 (演示书中的技术)
- 附录 (挑战答案、有用资源链接)

Haynes Publishing
Sparkford, Yeovil,
Somerset BA22 7JJ, UK
Tel. 01963 440633
Tel: +44 1963 440635
网站：www.haynes.com

Mike Saunders 是一名 IT 记者、图书作者和培训师，多年来一直在使用 Python 编程。他撰写了 Haynes Linux 手册，并广泛为计算机杂志撰写关于 Python 的文章。

US $30.95 / CAN $36.95
ISBN-13: 978-1-7852-1118-3
9 781785 211188
