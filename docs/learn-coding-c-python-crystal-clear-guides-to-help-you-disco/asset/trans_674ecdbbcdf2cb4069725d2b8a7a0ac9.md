

## 继续编码

![](img/e4c13757d4e90165bf028d9da386af01_141_0.png)

> "首先，解决问题。然后，编写代码。"
> – 约翰·约翰逊（开发者兼作者）

到现在，你应该已经对代码的工作原理有基本了解，并且可以使用 Python 和 C++ 来创建游戏、工具和交互式脚本。尽管如此，你作为程序员的旅程才刚刚开始，因此在本节中，你会找到一些有趣的代码项目来帮助你入门。

在这里，你将发现能够创建 ASCII 艺术动画、在操作系统与代码之间互联变量、在模拟的 80 年代计算机上进行复古编程，以及能够追踪国际空间站绕地球运行的代码。

你还会找到一组需要注意的常见陷阱，以及如何避免它们的方法。之后，接下来去往何处，就取决于你和你的想象力了。

- 142 向 Python 传递变量
- 144 复古编程
- 146 文本动画
- 148 创建加载屏幕
- 150 使用 Python 追踪国际空间站
- 154 使用文本文件进行动画
- 156 常见编程错误
- 158 Python 初学者错误
- 160 C++ 初学者错误

## 向 Python 传递变量

这里有一个有趣的编程教程：如何向 Python 传递系统变量。也就是说，如果你在 Windows 批处理文件或 Linux Bash 脚本中创建一个变量，那么你就可以从 Python 内部使用同一个变量。

### Windows 方式

两个系统完成相同任务的方式略有不同；Windows 稍微简单一些（只需一条命令），因此我们将从它开始。

### 步骤 1

首先，在你的 Python 目录中创建一个示例文件夹，例如将其命名为 batpy。在 batpy 文件夹中，创建一个新文本文件并输入以下内容：

```
@echo off
set /p name=What is your name?
echo Let's try and pass this to a Python script...
python batpy1.py
echo It worked!!
```

![](img/e4c13757d4e90165bf028d9da386af01_143_0.png)

### 步骤 2

这里我们不会深入探讨 Windows 批处理文件的复杂细节。只需知道这段代码会询问用户姓名，将姓名存储为名为 name 的变量，显示一条消息，然后打开我们即将创建的 Python 代码。我们需要将文件保存为批处理文件，点击 文件 > 另存为，将其命名为 batpy1.bat，并将 保存类型 设置为 所有文件。

![](img/e4c13757d4e90165bf028d9da386af01_143_1.png)

### 步骤 3

现在打开 Python 并创建一个新文件。输入以下代码：

```
import os
n = os.environ['name']
print("Your name is... ", n)
```

![](img/e4c13757d4e90165bf028d9da386af01_143_2.png)

### 步骤 4

这里我们使用 OS 模块来利用系统变量。当我们在批处理文件（或 Bash 脚本）中创建变量时，我们将变量内容存储为系统变量。在 Python 中，我们将 n 作为命令 os.environ 的变量内容进行传递。os.environ 调用我们在批处理文件中创建的系统变量 'name'。将代码保存为 batpy1.py。

![](img/e4c13757d4e90165bf028d9da386af01_143_3.png)

### 步骤 5

总结一下：我们有一个名为 batpy1.bat 的批处理文件，它会询问用户姓名，并将信息存储为名为 name 的系统变量。然后它会在屏幕上打印一条消息，运行 Python 代码，最后打印 "It worked!!"。名为 batpy1.py 的 Python 代码使用 OS 模块调用 os.environ['name']，并将其存储为 n。然后它会在消息后打印 n 的值。

![](img/e4c13757d4e90165bf028d9da386af01_144_0.png)

### 步骤 6

进入 Windows 命令提示符并导航到 Batpy 文件夹。要运行 Windows 批处理文件，只需输入命令：
batpy1.bat
按指示输入你的姓名，响应将被传递给 Python，然后返回到批处理文件以结束。

![](img/e4c13757d4e90165bf028d9da386af01_144_1.png)

### Linux 方式

Linux 向 Python 传递变量的版本略有不同，仅仅因为它是 Linux！不过，这很容易，具体做法如下。

### 步骤 1

首先，打开你最喜欢的 Linux 文本编辑器，并输入以下内容：
#!/bin/bash
echo -n "Hello, what is your name? "
read firstname
export firstname
python3 ./batpy1.py
echo
echo
echo -n "It worked!!!"
echo

![](img/e4c13757d4e90165bf028d9da386af01_144_2.png)

### 步骤 2

进入终端会话并创建一个名为 batpy 的新目录（mkdir batpy）。将 Bash 脚本保存为 batpy.sh，并从终端使用以下命令使脚本可执行：chmod +x batpy.sh。

![](img/e4c13757d4e90165bf028d9da386af01_144_3.png)

### 步骤 3

现在创建一个新的 Python 文件，并输入以下内容：
import os
n = os.environ['firstname']
print("Your name is... ", n)
将 Python 代码保存为 batpy1.py。

![](img/e4c13757d4e90165bf028d9da386af01_144_4.png)

### 步骤 4

回到终端，输入：./batpy.sh 以运行 Bash 脚本。如你所见，结果与 Windows 相同。主要区别在于使 Bash 脚本可执行，以及向 Bash 文件添加 export firstname 命令。在 Linux 中，你需要在子系统（在此例中为 Python 代码）访问之前导出系统变量。

![](img/e4c13757d4e90165bf028d9da386af01_144_5.png)

## 复古编程

互联网上有一种观点认为，要掌握良好编程技能的基础，你需要了解过去代码是如何编写的。“过去”是一个比较宽泛的说法，但大多指 80 年代的编程。

### 代码的黄金时代

![](img/e4c13757d4e90165bf028d9da386af01_145_0.png)

虽然学习一种几乎已过时的语言如何编程可能看起来有点适得其反，但动手尝试一些复古编程确实有几个令人惊讶的好处。首先，学习旧代码将帮助你构建代码结构，因为无论是昨天开发的语言还是四十年前的语言，代码都需要严格的纪律才能正确运行。其次，循环、子程序等日常编程元素在旧代码中是很好的视觉辅助工具，尤其是 BASIC。最后，这本身就很有趣。

### 进入 BASIC

毫无疑问，最容易上手的复古语言是 BASIC。BASIC（初学者通用符号指令代码）开发于六十年代中期，是一种高级编程语言，其设计侧重于易用性。在计算机开始变得更加普及的时代，设计师 约翰·凯梅尼 和 托马斯·库尔茨 需要一种学生能够快速轻松掌握的语言。可以将 BASIC 视为 Python 的远房亲戚。

![](img/e4c13757d4e90165bf028d9da386af01_145_1.png)

### 贻贝（The Beeb）

![](img/e4c13757d4e90165bf028d9da386af01_145_2.png)

BASIC 的问题在于，在多个 8 位平台上存在大量不同的版本，每个版本在核心 BASIC 函数之外都有其独特的元素。随 Commodore 64 附带的 BASIC 与 ZX Spectrum 或 Atari 家用电脑上的 BASIC 不同，这是由于每个系统的硬件不同。然而，公认的 80 年代最佳、可能也是最广泛使用的 BASIC 形式之一是 BBC BASIC。

BBC BASIC 用于 Acorn BBC Micro 系列计算机，采用基于 MOS 6502 的处理器技术。它是 BASIC 最快速的实现之一，并且得益于内联汇编器，当时的开发者还能够为不同的处理器类型编写代码，例如 Zilog Z80 —— 这是一种出现在 ZX Spectrum 以及许多街机机器中的 CPU。

BBC Micro 由 Acorn Computers 设计和制造——这家公司在历史上负责创建了 ARM CPU，该处理器几乎用于每一部 Android 手机和平板电脑，以及智能电视、机顶盒等设备。BBC Micro 诞生于英国政府寻求在全国范围内用于教育的计算机平台的时代。多家公司投标，但最终因其坚固性、可升级性和教育潜力，被选中的正是 BBC 的计算机素养计划（BBC Micro）。因此，BBC Micro，或亲切地称为 Beeb，成为了 80 年代占据主导地位的教育计算机。

### BeebEm

当然，你可以在 eBay 上搜索一台可用的 BBC Micro 来玩耍，这会很有趣。但是，为了尝试一些复古代码，我们将使用目前可用的最佳 BBC Micro 模拟器之一：BeebEm。

BeebEm 最初由 戴夫·吉尔伯特 于 1994 年为 UNIX 开发，后来移植到 Windows。它现在由 迈克·怀亚特 和 乔恩·韦尔奇 开发，他们维护该模拟器的 Mac 版本，因此可用于 Windows 10、Linux 和 macOS 以及其他平台。

如果你使用 Windows 10，只需导航到 http://www.mkw.me.uk/beebem/index.html，并下载主屏幕上显示的 BeebEM414.exe。

