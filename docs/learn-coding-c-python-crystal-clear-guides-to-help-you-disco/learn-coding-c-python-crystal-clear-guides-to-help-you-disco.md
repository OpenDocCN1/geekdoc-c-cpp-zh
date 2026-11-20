# 学习编程：C++ & Python：清晰明了的指南，助你探索编程

# 学习编程：C++ & Python

> "大多数优秀程序员编程并非因为期望获得报酬或公众赞誉，而是因为编程本身很有趣。"
> - Linus Torvalds（Linux 内核开发者）

我们生活在一个充满代码的世界里：互联网、我们的汽车、手机、厨房电器、电视等等。无论你走到哪里，几乎每天都会接触到的每样东西背后都有某种形式的代码在驱动，帮助我们人类管理构成数字化生活方式的无数连接设备。

因此，学习编程让我们有机会更好地了解一切是如何运作的，以及它是如何设计为与我们协同工作的。《学习编程：C++ & Python》将帮助你打下坚实基础，从而扩展你对数字世界的了解。在这些页面中，你将发现如何开始编程，编程能为你做什么，以及如何将代码应用于帮助你或仅仅是娱乐你。

学习代码并不困难，但它需要耐心和想象力。那么，让我们开始你的编程之旅，看看它能带你走多远。

## Python 入门

> "你怎么了解这么多关于计算机的知识？"
> "我不知道，那是第一台。"
>
> – 格雷斯·霍珀上将（先驱程序员）
> 当接受大卫·莱特曼采访时

![](img/e4c13757d4e90165bf028d9da386af01_6_0.png)

为什么选择 Python？多年来，得益于其易于使用的界面、高效精简的代码，以及只需几行代码就能快速获得出色结果的事实，Python 一直引领着初学者编程社区。

不过，Python 不仅仅是另一种编程语言。其社区中充满了志同道合的程序员，他们来自各行各业、能力各异，致力于创作出色代码，推动 Python 和编程的未来迈向更高境界。

在本节中，我们将探讨你可以用 Python 做什么，开始所需的条件，以及如何将其安装到你的电脑上。

- 8 为什么选择 Python？
- 10 你可以用 Python 做什么？
- 12 了解 Python
- 14 你需要的设备
- 16 如何在 Windows 上设置 Python
- 18 如何在 Linux 和 macOS 上设置 Python

## 为什么选择 Python？

现代计算机有多种不同的编程语言可供选择，一些语言仍可用于旧的 8 位和 16 位计算机。这些语言中，有些专为科学工作设计，有些则用于移动平台等。那么，为何在众多语言中选择 Python 呢？

### Python 的力量

自最早的家用电脑问世以来，爱好者、用户和专业人士一直熬夜苦干，为了一堆发烫的电路板而辛劳，创造出近乎魔法的东西。

这些编程先驱开辟了新的领域，锤炼出小型程序，使字母 'A' 能在屏幕上滚动。对于习惯了超高清图形和开放世界多人在线游戏的这一代人来说，这听起来可能不算太激动人心。然而，四十多年前，这却是惊人绝妙的。

无论你使用的是 Android 设备、iOS 设备、PC、Mac、Linux、智能电视、游戏机、MP3 播放器、汽车内置 GPS 设备、机顶盒，还是其他成千上万种联网和“智能”设备，背后都离不开编程。

自然而然，这些业余程序员帮助奠定了我们今天所使用的每一项数字技术的基础。有些人后来成为顶尖软件公司的首席开发人员，而另一些人则将现有硬件推向极限，创立了令我们不断惊叹的数十亿英镑游戏帝国。

上述所有数字设备都需要指令来告诉它们该做什么，并允许与之交互。这些指令构成了设备的编程核心，而该核心可以使用多种编程语言构建。

当今使用的语言因情况、平台、设备用途以及设备与环境或用户的交互方式而异。Windows、macOS 等操作系统通常是 C++、C#、汇编语言和某种可视化语言的组合。游戏通常使用 C++，而网页则可以使用 HTML、Java、Python 等众多可用语言。

Python 诞生于二十六年前，已发展成为学习如何编程计算机的理想初学者语言。它非常适合爱好者、极客、学生、教师，以及那些只需在自己或某件外部硬件与计算机之间创建独特交互的人。

更通用的编程用于创建程序、应用、软件或你想称之为的任何东西。它们广泛应用于所有硬件平台，几乎适用于每一种可想象的应用。有些运行速度更快，有些则更容易学习和使用。Python 就是这样一种通用语言。

Python 可免费下载、安装和使用，适用于 Linux、Windows、macOS、MS-DOS、OS/2、BeOS、IBM i 系列机器，甚至 RISC OS。它曾被评为世界五大编程语言之一，并且不断发展，始终领先于硬件和互联网的发展曲线。

Python 被称为高级语言，因为它通过各种数组、变量、对象、算术、子程序、循环以及无数其他交互方式与硬件和操作系统“对话”。虽然它不如可以直接处理内存地址、调用堆栈和寄存器的低级语言那样精简，但其优势在于普遍可访问且易于学习。

那么，为何选择 Python？简单来说，它免费、易学、功能异常强大、普遍接受、高效，并且是极佳的学习和教育工具。

```
//file: Invoke.java
import java.lang.reflect.*;
class Invoke {
    public static void main( String[] args ) {
        try {
            Class c = Class.forName( args[0] );
            Method m = c.getMethod( args[1], new Class[] { } );
            Object ret = m.invoke( null, null );
            System.out.println(
                "Invoked static method: " + args[1]
                + " of class: " + args[0]
                + " with no args\nResults: " + ret );
        } catch ( ClassNotFoundException e ) {
            // Class.forName() can't find the class
        } catch ( NoSuchMethodException e2 ) {
            // that method doesn't exist
        } catch ( IllegalAccessException e3 ) {
            // we don't have permission to invoke that method
        } catch ( InvocationTargetException e4 ) {
            // an exception occurred while invoking that method
            System.out.println(
                "Method threw an: " + e4.getTargetException( ) );
        }
    }
}
```

```
40 LET py=15
70 FOR w=1 TO 10
71 CLS
75 LET by=INT (RND*28)
80 LET bx=0
90 FOR d=1 TO 20
100 PRINT AT px,py;" U "
110 PRINT AT bx,by;"o"
120 IF INKEY$="p" THEN LET py=py+1
130 IF INKEY$="o" THEN LET py=py-1
135 FOR n=1 TO 100: NEXT n
140 IF py<2 THEN LET py=2
150 IF py>27 THEN LET py=27
180 LET bx=bx+1
185 PRINT AT bx-1,by;" "
190 NEXT d
200 IF (by-1)=py THEN LET s=s+1
210 PRINT AT 10,10;"score=";s
220 FOR v=1 TO 1000: NEXT v
300 NEXT w
0 OK, 0: 1
```

BASIC 曾是早期 8 位家用电脑用户学习的入门语言。

```
print(HANGMAN[0])
attempts = len(HANGMAN) - 1

while (attempts != 0 and "-" in word_guessed):
    print(("You have {} attempts remaining").format(attempts))
    joined_word = "".join(word_guessed)
    print(joined_word)

    try:
        player_guess = str(input("\nPlease select a letter between A-Z" + "\n"))
    except:
        print("That is not valid input. Please try again.")
        continue
    else:
        if not player_guess.isalpha(): # check the input is a letter. Also checks a
            print("That is not a letter. Please try again.")
            continue
        elif len(player_guess) > 1: # check the input is only one letter
            print("That is more than one letter. Please try again.")
            continue
        elif player_guess in guessed_letters: # check it letter hasn't been guessed
            print("You have already guessed that letter. Please try again.")
            continue
        else:
            pass

    guessed_letters.append(player_guess)

    for letter in range(len(chosen_word)):
        if player_guess == chosen_word[letter]:
            word_guessed[letter] = player_guess # replace all letters in the chosen
    if player_guess not in chosen_word:
```

Python 是对 BASIC 的更现代诠释，它易于学习，是理想的初学者编程语言。

Java 是一种功能强大的语言，用于网页、机顶盒、电视甚至汽车。

![](img/e4c13757d4e90165bf028d9da386af01_8_0.png)





## 你可以用 Python 做什么？

Python 是一种开源的面向对象编程语言，易于理解和编写，同时又强大且极具可塑性。正是这些特性，使其成为一门非常重要的学习语言。

Python 能够用少量指令创建高度可读的代码，这一能力对我们的现代数字世界产生了相当大的影响。从作为理想的初学者编程语言，到能够创建交互式故事和游戏；从科学应用到人工智能和基于 Web 的应用程序，Python 的唯一限制就是编写代码的人的想象力。

正是 Python 可塑性的设计，使其成为许多不同场景和角色的理想语言。即使是编程世界中某些需要更高效代码的方面，仍然使用 Python。例如，NASA 既将 Python 作为独立语言使用，也将其作为其他编程语言之间的桥梁。这样一来，NASA 科学家和工程师就能在不跨越多个语言障碍的情况下获取所需数据；Python 填补了空白，并提供了完成工作的手段。

你会发现大量这样的例子，Python 正在幕后发挥作用。这就是为什么它是一门如此重要的学习语言。

> 优美胜于丑陋。
> 明了胜于晦涩。
> 简洁胜于复杂。
> 复杂胜于繁琐。
> 扁平胜于嵌套。
> 间隔胜于紧凑。
> 可读性很重要。
> 特殊情况还不够特殊，不足以打破规则。
> 虽然实用胜过纯粹。
> 错误绝不应悄无声息地被忽略。
> 除非明确地将其静默。
> 面对模棱两可，拒绝猜测的诱惑。
> 应当有一种——并最好只有一种——显而易见的方法来做事。
> 虽然这种方法起初可能并不明显，除非你是荷兰人。
> 现在胜于永不。
> 虽然永不通常胜于 *立刻* 现在。
> 如果实现难以解释，那是个坏主意。
> 如果实现易于解释，那可能是个好主意。
> 命名空间是一个绝妙的主意——让我们多多利用它们！

### 大数据

大数据是你在过去几年中很可能接触到的一个热门词汇。基本上，它是指可用于分析以揭示人类、社会和技术之间模式、趋势和交互作用的极大规模数据集。当然，它不仅限于这些领域，大数据目前正在各种行业中使用，从社交媒体到健康与福利，从工程到太空探索及更远的领域。

Python 在大数据领域发挥着重要作用。它被广泛用于分析大量可用的大数据，并根据用户/公司从海量数字中所需的内容提取特定信息。得益于一组出色的数据处理库，Python 使得在数字中找到重要数据，并以人类可读且可用的方式呈现出来，变得轻而易举。

有无数的库和可用模块，能够实现来自超级计算机集群等来源的数据的快速、安全，更重要的是，准确处理。例如，CERN 使用一个自定义的 Python 模块来帮助分析大强子对撞机（LHC）每秒产生的 6 亿次碰撞。另一种语言处理原始数据，但 Python 存在以帮助筛选数据，使科学家能够获得所需内容，而无需学习一种远为复杂的编程语言。

![](img/e4c13757d4e90165bf028d9da386af01_9_0.png)

### 人工智能

人工智能和机器学习是现代计算中最具突破性的两个方面。AI 是用于任何计算过程的统称，其中机器正在做某些智能的事情，以类似于人类的方式工作和反应。机器学习是 AI 的一个子集，为整体 AI 系统提供了从经验中学习的能力。

然而，AI 并不仅仅是创造意图消灭人类文明的自主机器。事实上，AI 可以在各种日常计算应用中找到，其中“机器”，或者更准确地说是代码，需要从某种形式的输入的行为中学习，并预测输入接下来可能需要或会做什么。

该模型可应用于 Facebook、Google、Twitter、Instagram 等等。你是否曾在 Instagram 上查找过某位名人，随后发现你在其他社交媒体平台上的搜索现在专门针对类似的名人？这是在定向广告中使用 AI 的一个典型例子，而背后预测你正在寻找什么的代码和算法，正是 Python。

例如，Spotify 使用基于 Python 的代码（除此之外等）来分析你的音乐习惯，并根据你过去的收听内容提供播放列表。这一切都很聪明，而且展望未来，Python 正处于互联网未来运作方式的最前沿。

![](img/e4c13757d4e90165bf028d9da386af01_10_0.png)

![](img/e4c13757d4e90165bf028d9da386af01_10_1.png)

### 游戏

虽然你不会发现太多使用 Python 编写的三A级游戏，但你可能会惊讶地发现，Python 在许多高排名的现代游戏中被用作附加组件。

Python 在游戏中的主要用途体现为脚本编写，Python 脚本可以为核心游戏引擎添加自定义内容。许多地图编辑器与 Python 兼容，如果你为游戏（例如《模拟人生》）制作任何模组，也会遇到它。

许多可用的在线 MMORPG（大型多人在线角色扮演游戏）游戏将 Python 用作服务器端元素的伴随语言。这些包括：用于查找潜在作弊行为的代码、跨游戏服务器的负载均衡、玩家技能匹配以及检查玩家客户端游戏是否与服务器版本匹配。还有一个可以包含在《我的世界》服务器中的 Python 模块，使服务器管理员能够添加方块、发送消息并自动化游戏中大量的后台复杂性。

### Web 开发

既然早期在有限文本编辑器中进行 HTML 脚本编写的日子，Web 开发已经有了长足进步。如今众多可用的框架和 Web 管理服务意味着构建页面变得越来越复杂。

使用 Python，Web 开发人员能够创建动态且高度安全的 Web 应用程序，从而能够与 Instagram 和 Pinterest 等其他 Web 服务和应用程序进行交互。Python 还允许从其他网站甚至构建在其他网站内的应用程序中收集数据。

![](img/e4c13757d4e90165bf028d9da386af01_10_2.png)

### 无处不在的 Python

正如你所见，Python 是一种相当多功能的编程语言。通过学习 Python，你正在培养一套全面的技能，无论是职业发展还是仅仅作为爱好，都能让你进入下一代计算领域。

无论你在编程之旅中决定走哪条路线，身边有 Python 都会受益匪浅。

![](img/e4c13757d4e90165bf028d9da386af01_10_3.png)

## 了解 Python

Python 是有史以来最伟大的计算机编程语言。它使你能够用一种简洁易懂的语言充分发挥计算机的性能。

### 什么是编程？

在尝试学习一种编程语言之前，了解什么是编程语言很有帮助，Python 也不例外。让我们来看看 Python 是如何诞生的，以及它与其他语言的关系。

### Python

编程语言是计算机遵循的一系列指令。这些指令可以简单到显示你的名字或播放音乐文件，也可以复杂到构建整个虚拟世界。Python 是一种编程语言，由 Guido van Rossum 在 20 世纪 80 年代末于荷兰 Centrum Wiskunde & Informatica (CWI) 构思，作为 ABC 语言的继任者。

Guido van Rossum，Python 之父。

![](img/e4c13757d4e90165bf028d9da386af01_11_0.png)

### 编程食谱

程序就像计算机的食谱。烤蛋糕的食谱可能是这样的：

- 将 100 克自发粉放入碗中。
- 向碗中加入 100 克黄油。
- 加入 100 毫升牛奶。
- 烘烤半小时。

![](img/e4c13757d4e90165bf028d9da386af01_11_1.png)

### 代码

就像食谱一样，程序由你按顺序遵循的指令组成。描述蛋糕的程序可能是这样运行的：

```
bowl = []
flour = 100
butter = 50
milk = 100
bowl.append([flour,butter,milk])
cake.cook(bowl)
```

![](img/e4c13757d4e90165bf028d9da386af01_11_2.png)

### 程序命令

你可能不理解某些 Python 命令，例如 bowl.append 和 cake.cook(bowl)。前者是列表，后者是对象；我们将在本书中介绍两者。需要知道的主要一点是，Python 中的命令易于阅读。一旦你了解命令的作用，就很容易弄清楚程序的工作原理。

![](img/e4c13757d4e90165bf028d9da386af01_11_3.png)





## 高级语言

易于阅读的计算机语言被称为“高级语言”。这是因为它们高高飞越硬件（也称为“金属”）。那些“贴近金属飞行”的语言，如汇编语言，被称为“低级语言”。低级语言的命令读起来有点像这样：msg db ,0xa len equ $ – msg。

![](img/e4c13757d4e90165bf028d9da386af01_12_0.png)

## Python之禅

Python 让你用人类能理解的语言访问计算机的全部功能。其背后是一种称为“Python之禅”的理念。这是一套影响语言设计的20条软件原则。原则包括“优美胜于丑陋”和“简单胜于复杂”。在Python中键入 import this，它将显示所有原则。

![](img/e4c13757d4e90165bf028d9da386af01_12_1.png)

## Python 3 与 Python 2

在典型的计算场景中，由于该语言存在两个活跃版本（Python 2 和 Python 3），Python 变得有些复杂。

## Python的世界

Python 3 是该编程语言的最新版本。但是，如果你深入Python网站并在线调查Python代码，你无疑会遇到Python 2。虽然你可以同时运行Python 3和Python 2，但不推荐这样做。始终选择Python网站发布的最新稳定版本。

![](img/e4c13757d4e90165bf028d9da386af01_12_2.png)

## Python 3.x

2008年，Python 3 随着多项新增和增强功能问世。这些功能提供了更稳定、高效和高效能的编程环境，但遗憾的是，这些新功能中的大部分（如果不是全部）都与Python 2脚本、模块和教程不兼容。虽然起初不受欢迎，但Python 3后来已成为Python编程的前沿。

![](img/e4c13757d4e90165bf028d9da386af01_12_3.png)

## Python 2.x

那么为什么会有两个版本呢？嗯，Python 2 最初于2000年推出，此后采纳了大量模块、脚本、用户、教程等。多年来，Python 2 迅速成为初学者和专家编码的首选编程语言之一，因此它是一个极其宝贵的资源。

![](img/e4c13757d4e90165bf028d9da386af01_12_4.png)

## 3.x 版本胜出

随着Python 3 越来越受欢迎，现在开始使用新功能学习开发并逐步淘汰旧版本是明智之举。许多开发公司，如SpaceX和NASA，使用Python 3 编写重要代码片段。

![](img/e4c13757d4e90165bf028d9da386af01_12_5.png)

## 你需要的设备

你只需很少的硬件或初始资金投入即可学习Python。你不需要一台非常强大的电脑，所需的任何软件都可以免费获得。

### 我们使用的

幸运的是，Python 是一种多平台编程语言，适用于Windows、macOS、Linux、树莓派等。如果你拥有其中一种系统，那么你可以轻松开始使用Python。

![](img/e4c13757d4e90165bf028d9da386af01_13_0.png)

### 电脑

显然，你需要一台电脑来学习如何用Python编程并测试你的代码。你可以在32位或64位处理器上使用Windows（XP及更高版本）、苹果Mac或安装了Linux的PC。

### 集成开发环境（IDE）

集成开发环境（IDE）用于输入和执行Python代码。它使你能够检查程序代码和代码中的值，并提供高级功能。有多种不同的IDE可供选择，所以找到适合你且效果最好的那一个。

### Python软件

macOS和Linux已将Python作为操作系统的一部分预安装，树莓派也是如此。但是，你需要确保运行的是最新版本的Python。Windows用户需要下载并安装Python，我们将在稍后介绍。

![](img/e4c13757d4e90165bf028d9da386af01_13_1.png)

### 文本编辑器

虽然文本编辑器是输入代码的理想环境，但并非绝对必要。你可以直接从IDLE输入和执行代码，但像Sublime Text或Notepad++这样的文本编辑器在输入代码时提供更多高级功能和颜色编码。

### 互联网访问

Python 是一个不断发展的环境，因此新版本通常会引入新概念或更改现有命令和代码结构，使其成为一种更高效的语言。拥有互联网访问权限可以让你保持最新，在你卡住时提供帮助，并让你访问Python 大量的模块。

![](img/e4c13757d4e90165bf028d9da386af01_13_2.png)

### 时间和耐心

尽管其他书籍可能会让你相信相反的情况，但你不会在24小时内成为程序员。学习用Python编程需要时间和耐心。有时你可能会卡住，有时代码会像水一样流淌。理解你正在学习一门全新的东西，你会成功的。

## 树莓派

为什么使用树莓派？树莓派是一台购买价格非常低廉的小型计算机，但为用户提供了一个极佳的学习平台。其主要操作系统Raspbian预安装了最新的Python 以及许多模块和附加组件。

## 树莓派（硬件型号）

树莓派3 是最新版本，配备了更强大的CPU、更多内存以及Wi-Fi和蓝牙支持。你可以花大约32英镑买到一块Pi，或者作为套件的一部分花费50英镑以上，具体取决于你感兴趣的套件。

![](img/e4c13757d4e90165bf028d9da386af01_14_0.png)

## Raspbian

树莓派的主要操作系统是一个基于Debian的Linux发行版，以易于使用的软件包提供了你所需的一切。它专为Pi 精简，是硬件和软件项目、Python编程甚至作为台式计算机的理想平台。

![](img/e4c13757d4e90165bf028d9da386af01_14_1.png)

![](img/e4c13757d4e90165bf028d9da386af01_14_2.png)

## 书籍

我们通过 www.bdmpublications.com 提供几本优秀的树莓派书籍。我们的Pi 书籍涵盖如何购买第一台树莓派、设置和使用它；还有许多出色的逐步项目示例和指南，帮助你充分利用树莓派。

![](img/e4c13757d4e90165bf028d9da386af01_14_3.png)

![](img/e4c13757d4e90165bf028d9da386af01_14_4.png)

## FUZE 项目

FUZE 是一个构建在最新树莓派型号上的学习环境。你可以购买带有电子套件甚至机器人臂的工作站，供你构建和编程。你可以在 www.fuze.co.uk 上找到更多关于FUZE 的信息。

## 在Windows 上设置Python

Windows用户可以通过主Python下载页面轻松安装最新版本的Python。虽然大多数经验丰富的Python开发者可能会避开Windows 作为构建代码的平台，但它仍然是初学者的理想起点。

## 安装Python 3.x

Microsoft Windows 并未预安装Python，因此你需要手动安装。幸运的是，这是一个易于遵循的过程。

- **步骤 1** 首先打开网络浏览器访问 www.python.org/downloads/。查找详细说明Python 3.x 下载链接的按钮。撰写本文时的最新版本是3.7.0，但由于Python 经常更新，这可能是你的不同版本。

![](img/e4c13757d4e90165bf028d9da386af01_15_0.png)

- **步骤 3** 选择“自定义”选项允许你指定某些参数，虽然你可以保留默认值，但养成这种习惯是好的，因为有时（幸运的是，不是Python）安装程序可能包含不需要的附加功能。在第一个可用屏幕上，确保所有框都已勾选，然后单击“下一步”按钮。

![](img/e4c13757d4e90165bf028d9da386af01_15_1.png)

- **步骤 2** 单击3.x 版本的“下载”按钮，并将文件保存到下载文件夹。文件下载完成后，双击可执行文件，Python 安装向导将启动。从这里你有两个选择：立即安装和自定义安装。我们建议选择“自定义安装”链接。

![](img/e4c13757d4e90165bf028d9da386af01_15_2.png)

- **步骤 4** 下一个选项页面包含一些Python 的有趣附加功能。确保“将文件与Python 关联”、“创建快捷方式”、“将Python 添加到环境变量”、“预编译标准库”和“为所有用户安装”选项都已勾选。这些选项会使以后使用Python 更加容易。准备好继续时，单击“安装”。

![](img/e4c13757d4e90165bf028d9da386af01_15_3.png)





### 步骤 5

你可能需要通过 Windows 身份验证通知来确认安装。只需单击“是”，Python 将开始安装。安装完成后，最终的 Python 向导页面将允许你查看最新的发行说明，并关注一些在线教程。

![](img/e4c13757d4e90165bf028d9da386af01_16_0.png)

### 步骤 8

单击 IDLE (Python 3.7 32-bit) 链接将启动 Python Shell，你可以在此开始 Python 编程之旅。如果你的版本较新也无需担心，只要是 Python 3.x，我们的代码即可在你的 Python 3 界面中运行。

![](img/e4c13757d4e90165bf028d9da386af01_16_1.png)

### 步骤 6

不过，在关闭安装向导窗口之前，最好单击盾牌图标旁边的“禁用路径长度限制”链接。这将允许 Python 绕过 Windows 260 字符限制，使你能够执行存储在深层文件夹中的 Python 程序。同样，单击“是”以验证该过程；然后你可以关闭安装窗口。

![](img/e4c13757d4e90165bf028d9da386af01_16_2.png)

### 步骤 9

如果你现在再次单击 Windows 开始按钮，这次键入：CMD，你将看到命令提示符链接。单击它以进入 Windows 命令行环境。要在命令行中进入 Python，你需要键入：python 并按 Enter。

![](img/e4c13757d4e90165bf028d9da386af01_16_3.png)

### 步骤 7

Windows 10 用户现在可以在“开始”按钮的“最近添加”部分中找到已安装的 Python 3.x。第一个链接 Python 3.7 (32-bit) 在单击时将启动 Python 的命令行版本（稍后详细介绍）。要打开 IDE，在 Windows 开始菜单中键入 IDLE。

![](img/e4c13757d4e90165bf028d9da386af01_16_4.png)

### 步骤 10

Python 的命令行版本的工作方式与你在步骤 8 中打开的 Shell 非常相似；请注意三个左指箭头 (>>>)。虽然这是一个完全可行的环境，但不太用户友好，所以暂时离开命令行。输入：exit() 以退出并关闭命令提示符窗口。

![](img/e4c13757d4e90165bf028d9da386af01_16_5.png)

## 在 Linux 和 macOS 上设置 Python

虽然树莓派的操作系统包含最新的稳定版 Python，但其他 Linux 发行版并未预安装 Python 3。如果你不打算使用树莓派，那么以下是如何在 Linux 上检查和安装 Python 的方法。

### Python 企鹅

Linux 是一个非常多功能的操作系统，因此往往难以确定只有一种做事方式。不同的发行版安装软件的方式不同，因此对于本教程，我们将坚持使用 Linux Mint。

### 步骤 1

首先，你需要确定当前 Linux 系统中安装了哪个版本的 Python。首先，从发行版的菜单中进入终端会话，或按下 Ctrl+Alt+T 键。

![](img/e4c13757d4e90165bf028d9da386af01_17_0.png)

### 步骤 2

接下来，在终端屏幕中输入：`python --version`。显示中应显示与 Python 2.x 版本相关的输出。大多数 Linux 发行版默认同时附带 Python 2 和 3，因为仍有大量适用于 Python 2 的代码。现在输入：`python3 --version`。

![](img/e4c13757d4e90165bf028d9da386af01_17_1.png)

### 步骤 3

在我们的例子中，已同时安装 Python 2 和 3。只要安装了 Python 3.x.x，我们教程中的代码即可运行。始终值得检查发行版是否已更新到最新版本，输入：`sudo apt-get update && sudo apt-get upgrade` 以更新系统。

![](img/e4c13757d4e90165bf028d9da386af01_17_2.png)

### 步骤 4

更新和升级完成后，再次输入：`python3 --version` 以查看 Python 3.x 是否已更新，甚至是否已安装。只要你拥有 Python 3.x，你就运行的是最新的主要版本，3. 后面的数字表示补丁和进一步的更新。通常它们不是必需的，但可能包含重要的新元素。

![](img/e4c13757d4e90165bf028d9da386af01_17_3.png)

### 步骤 5

但是，如果你想要最新的前沿版本，你需要从源代码构建 Python。首先，在终端中输入以下命令：

```
sudo apt-get install build-essential checkinstall
sudo apt-get install libreadline-gplv2-dev
libncursesw5-dev libssl-dev libsqlite3-dev tk-dev
libgdbm-dev libc6-dev libbz2-dev
```

![](img/e4c13757d4e90165bf028d9da386af01_17_4.png)

### 步骤 6

打开 Linux 网络浏览器，前往 Python 下载页面：https://www.python.org/downloads。单击 Downloads，然后单击 Python Source 窗口下方的按钮。这将打开一个下载对话框，选择一个位置，然后开始下载过程。

![](img/e4c13757d4e90165bf028d9da386af01_18_0.png)

### 步骤 7

在终端中，输入：`cd Downloads/` 进入 Downloads 文件夹。然后使用：`tar -xvf Python-3.3.Y.tar.xz` 解压下载的 Python 源代码的内容（将 Y 替换为你下载的版本号）。现在使用：`cd Python-3.3.Y/` 进入新解压的文件夹。

![](img/e4c13757d4e90165bf028d9da386af01_18_1.png)

### 步骤 8

```
./configure
sudo make altinstall
```

这可能需要一段时间，具体取决于你的计算机速度。完成后，输入：`python3.7 --version` 以检查最新安装的版本。你现在已安装 Python 3.7，与旧版 Python 3.x.x 和 Python 2 并存。

![](img/e4c13757d4e90165bf028d9da386af01_18_2.png)

### 步骤 9

对于 GUI IDLE，你需要在终端中输入以下命令：

```
sudo apt-get install idle3
```

然后可以使用命令：`idle3` 启动 IDE。请注意，IDE 运行的版本与你从源代码安装的版本不同。

![](img/e4c13757d4e90165bf028d9da386af01_18_3.png)

### 步骤 10

你还需要 PIP (Pip Installs Packages)，这是一个帮助你安装更多模块和扩展的工具。输入：

```
sudo apt-get install python3-pip
```

PIP 安装完成后，使用以下命令检查最新更新：

```
pip3 install --upgrade pip
```

完成后，关闭终端，Python 3.x 将通过发行版菜单中的“编程”部分提供。

![](img/e4c13757d4e90165bf028d9da386af01_18_4.png)

## macOS 上的 Python

在 macOS 上安装 Python 的方式与 Windows 安装非常相似。只需前往 Python 网页，将鼠标指针悬停在 Downloads 链接上，然后从选项中选择 Mac OS X。你将被引导至 Mac 版本的 Python 发行版，以及适用于 OS X 10.9 及更高版本的 macOS 64 位所需安装程序。

## Python 入门

> 软件工程的目的
> 是控制复杂性，而不是制造复杂性。
>
> - Pamela Zave（开发人员、科学家和电信专家）

初学 Python 乍看之下可能有点令人生畏，但该语言的设计初衷就是简单。和大多数事情一样，你需要从慢开始，学习如何获得结果以及如何从代码中得到你想要的东西。

在本节中，我们将介绍核心概念：保存和执行你的代码、变量、数字和表达式、用户输入、条件和循环。

- 22 第一次启动 Python
- 24 你的第一段代码
- 26 保存和执行你的代码
- 28 从命令行执行代码
- 30 数字和表达式
- 32 使用注释
- 34 使用变量
- 36 用户输入
- 38 创建函数
- 40 条件和循环
- 42 Python 模块

## 第一次启动 Python

树莓派提供了学习和编程（尤其是 Python）的最佳全方位解决方案之一。特别是，Raspbian（树莓派推荐的操作系统）预安装了最新的稳定版 Python 3，这使其成为一个极佳的编程平台。

### 启动 Python

我们不会深入介绍如何让树莓派运行起来，关于这个主题已经有大量材料可供参考。但是，一旦你准备好了，启动你的树莓派，准备好开始编程。

### 步骤 1

加载 Raspbian 桌面后，单击菜单按钮，然后依次选择 编程 > Python 3 (IDLE)。这将打开 Python 3 Shell。Windows 和 Mac 用户可以在 Windows 开始按钮菜单中以及通过 Finder 找到 Python 3 IDLE Shell。

![](img/e4c13757d4e90165bf028d9da386af01_21_0.png)

### 步骤 3

例如，在 Shell 中输入：2+2 按下 Enter 后，下一行显示答案：4。基本上，Python 获取了“代码”并生成了相关输出。

![](img/e4c13757d4e90165bf028d9da386af01_21_1.png)

### 步骤 2

Shell 是你可以输入代码并查看你编程到 Python 中的代码的响应和输出的地方。这是一种沙盒，你可以在其中尝试一些简单的代码和进程。

![](img/e4c13757d4e90165bf028d9da386af01_21_2.png)

### 步骤 4

Python Shell 的行为非常像计算器，因为代码基本上是与系统的一系列数学交互。整数（即整数的无限序列）可以轻松相加、相减、相乘等等。

![](img/e4c13757d4e90165bf028d9da386af01_21_3.png)





### STEP 5

虽然这很有趣，但并不特别令人兴奋。相反，试试这个：

```
print("Hello everyone!")
```

就像之前的步骤一样，将其输入到 IDE 中。

![](img/e4c13757d4e90165bf028d9da386af01_22_0.png)

### STEP 8

Python IDLE 是一个可配置的环境。如果你不喜欢颜色的显示方式，可以随时通过 Options > Configure IDE 并单击 Highlighting 选项卡来更改它们。但是，我们不推荐这样做，因为你将看不到与我们的截图相同的内容。

![](img/e4c13757d4e90165bf028d9da386af01_22_1.png)

### STEP 6

这有点像那么回事了，因为你刚刚写出了第一段代码。Print 命令相当不言自明，它用于打印内容。Python 3 要求括号和引号都要有，才能向屏幕输出内容，在这里就是 'Hello everyone!' 部分。

![](img/e4c13757d4e90165bf028d9da386af01_22_2.png)

### STEP 9

就像大多数可用程序一样，无论操作系统如何，都有许多快捷键可用。这里无法一一列出，但在 Options > Configure IDE 下的 Keys 选项卡中，你可以看到当前绑定的列表。

![](img/e4c13757d4e90165bf028d9da386af01_22_3.png)

### STEP 7

你可能已经注意到 Python IDE 中的颜色编码。颜色代表 Python 代码的不同元素。它们是：

- 黑色 – 数据和变量
- 绿色 – 字符串
- 紫色 – 函数
- 橙色 – 命令
- 蓝色 – 用户函数
- 深红色 – 注释
- 浅红色 – 错误消息

| 颜色 | 用途 | 示例 |
| :--- | :--- | :--- |
| 黑色 | 数据和变量 | 23.6 area |
| 绿色 | 字符串 | "Hello World" |
| 紫色 | 函数 | len() print() |
| 橙色 | 命令 | if for else |
| 蓝色 | 用户函数 | get_area() |
| 深红色 | 注释 | #Remember VAT |
| 浅红色 | 错误消息 | SyntaxError: |

### STEP 10

Python IDLE 是一个强大的界面，实际上是使用可用的 GUI 工具包之一用 Python 编写的。如果你想了解 Shell 的方方面面，我们建议你花几分钟查看 www.docs.python.org/3/library/idle.html，它详细介绍了 IDE 的许多功能。

![](img/e4c13757d4e90165bf028d9da386af01_22_4.png)

## 你的第一段代码

基本上，你已经使用之前教程中的 'print("Hello everyone!")' 函数写了你的第一段代码。不过，让我们扩展一下，看看如何输入代码并尝试一些其他 Python 示例。

## 与 Python 互动

对于大多数语言，无论是计算机语言还是人类语言，关键在于将正确的词语应用到正确的情境中。你并非天生就懂这些词语，所以你需要学习它们。

### STEP 1

如果你已经关闭了 Python 3 IDLE，请在你偏好的操作系统版本中重新打开它。在 Shell 中，输入以下熟悉的内容：

```
print("Hello")
```

![](img/e4c13757d4e90165bf028d9da386af01_23_0.png)

### STEP 3

你可以看到，输出的不是数字 4，而是你要求打印到屏幕上的 2+2。引号定义了输出到 IDLE Shell 的内容；要打印 2+2 的总和，你需要去掉引号：

```
print(2+2)
```

![](img/e4c13757d4e90165bf028d9da386af01_23_1.png)

### STEP 2

正如预期的那样，单词 Hello 以蓝色文本出现在 Shell 中，表示来自字符串的输出。这相当简单，不需要太多解释。现在试试：

```
print("2+2")
```

![](img/e4c13757d4e90165bf028d9da386af01_23_2.png)

### STEP 4

你可以继续这样做，向 Shell 打印 2+2、464+2343 等等。更简单的方法是使用变量，我们将在后面更深入地介绍。目前，输入：

```
a=2
b=2
```

![](img/e4c13757d4e90165bf028d9da386af01_23_3.png)

## 保存和执行你的代码

在 IDLE Shell 中工作对于小代码片段来说完全没问题，但它并不是为输入较长的程序清单而设计的。在本节中，你将了解 IDLE 编辑器，你将从今以后在其中工作。

## 编辑代码

你最终会到达一个必须从向 Shell 输入单行代码转向的阶段。相反，IDLE 编辑器将允许你保存和执行 Python 代码。

### STEP 1

首先，打开 Python IDLE Shell，启动后，单击 File > New File。这将打开一个名为 Untitled 的新窗口。这就是 Python IDLE 编辑器，你可以在其中输入创建未来程序所需的代码。

![](img/e4c13757d4e90165bf028d9da386af01_25_0.png)

### STEP 3

你可以看到，IDLE 编辑器中也启用了与 Shell 中相同的颜色编码，使你能够更好地了解代码的运行情况。但是，要执行代码，你需要先保存它。按 F5，将打开一个保存对话框。

![](img/e4c13757d4e90165bf028d9da386af01_25_1.png)

### STEP 2

IDLE 编辑器实际上是一个带有 Python 功能、颜色编码等的简单文本编辑器，与 Sublime 类似。你在其中输入代码，就像在 Shell 中一样，所以以之前教程中的示例为例，输入：

```
print("Hello everyone!")
```

![](img/e4c13757d4e90165bf028d9da386af01_25_2.png)

### STEP 4

单击保存框中的 OK 按钮，并选择保存所有 Python 代码的目标位置。目标位置可以是名为 Python 的专用文件夹，或者你可以随意将其放在任何地方。不过，请记住保持驱动器整洁，以便将来使用。

![](img/e4c13757d4e90165bf028d9da386af01_25_3.png)

### STEP 5

为你的代码输入一个名称，例如 'print hello'，然后单击保存按钮。一旦 Python 代码被保存，它就会被执行，输出将在 IDLE Shell 中详细显示。在这里，就是 'Hello everyone!' 这些词。

![](img/e4c13757d4e90165bf028d9da386af01_26_0.png)

### STEP 8

让我们扩展代码，输入之前教程中的一些示例：

```
a=2
b=2
name="David"
surname="Hayward"
print(name, surname)
print (a+b)
```

如果你现在按 F5，系统会再次要求你保存文件，因为它已从之前进行过修改。

![](img/e4c13757d4e90165bf028d9da386af01_26_1.png)

### STEP 6

绝大多数 Python 代码的编写方式都是如此。将其输入到编辑器中，按 F5，保存代码，然后查看 Shell 中的输出。有时会有所不同，具体取决于你是否请求了单独的窗口，但基本流程就是这样。除非另有说明，否则我们将在本书中使用此流程。

![](img/e4c13757d4e90165bf028d9da386af01_26_2.png)

### STEP 9

如果你单击 OK 按钮，文件将被新的代码条目覆盖并执行，输出将显示在 Shell 中。对于仅这几行代码来说不是问题，但如果你要编辑较大的文件，覆盖可能会成为问题。相反，请在编辑器中使用 File > Save As 来创建备份。

![](img/e4c13757d4e90165bf028d9da386af01_26_3.png)

### STEP 7

如果你打开保存的 Python 代码的文件位置，可以看到它以 .py 扩展名结尾。这是默认的 Python 文件名。你创建的任何代码都将是 whatever.py，从众多互联网 Python 资源站点下载的任何代码也将是 .py。只需确保代码是为 Python 3 编写的即可。

![](img/e4c13757d4e90165bf028d9da386af01_26_4.png)

### STEP 10

现在创建一个新文件。关闭编辑器，从 Shell 中打开一个新实例（File > New File）。输入以下内容并将其保存为 hello.py：

```
a="Python"
b="is"
c="cool!"
print(a, b, c)
```

你将在下一个教程中使用这段代码。

![](img/e4c13757d4e90165bf028d9da386af01_26_5.png)





## 从命令行执行代码

虽然本书中我们一直在使用 GUI IDLE，但了解一下 Python 的命令行处理方式也是值得的。我们已经知道 Python 有一个命令行版本，但它也可用于执行代码。

### 掌控代码

使用我们在上一教程中创建的、名为 hello.py 的代码，让我们看看如何在命令行级别运行在 GUI 中制作的代码。

- ### 步骤 1

在 Linux 中，Python 通过命令行执行代码有两种可能方式。一种是使用 Python 2，另一种则使用 Python 3 库等等。不过首先，请进入你操作系统的命令行或终端。

![](img/e4c13757d4e90165bf028d9da386af01_27_0.png)

- ### 步骤 3

现在你已在命令行，可以启动 Python 了。对于 Python 3，你需要输入命令 python3 并按回车。这将把你带入命令行版本的 Shell，光标是熟悉的三个右指箭头（>>>）。

![](img/e4c13757d4e90165bf028d9da386af01_27_1.png)

- ### 步骤 2

和之前一样，我们使用的是树莓派：Windows 用户需要点击“开始”按钮并搜索 CMD，然后点击搜索返回的命令行；macOS 用户可以通过点击 前往 > 实用工具 > 终端 来访问命令行。

![](img/e4c13757d4e90165bf028d9da386af01_27_2.png)

- ### 步骤 4

从此处你可以输入之前查看过的代码，例如：

```
a=2
print(a)
```

你可以看到它的工作方式完全相同。

![](img/e4c13757d4e90165bf028d9da386af01_27_3.png)

### 步骤 5

现在输入：`exit()` 以退出命令行 Python 会话并返回到命令提示符。进入你保存上一教程代码的文件夹，并列出其中的可用文件；希望你应该能看到 hello.py 文件。

![](img/e4c13757d4e90165bf028d9da386af01_28_0.png)

### 步骤 8

从 Python 2 命令行运行 Python 3 代码的结果相当明显。虽然它不会以任何方式报错，但由于 Python 3 处理 Print 命令的方式与 Python 2 不同，结果并不如我们所期望。暂时使用 Sublime，打开 hello.py 文件。

![](img/e4c13757d4e90165bf028d9da386af01_28_1.png)

### 步骤 6

在你要运行的代码所在的同一文件夹中，在命令行中输入以下内容：

```
python3 hello.py
```

这将执行我们创建的代码，提醒你它是这样的：

```
a="Python"
b="is"
c="cool!"
print(a, b, c)
```

![](img/e4c13757d4e90165bf028d9da386af01_28_2.png)

### 步骤 9

由于 Sublime Text 不适用于树莓派，你将暂时离开树莓派，并使用 Sublime 作为示例，表明你不一定需要使用 Python IDE。打开 hello.py 文件，修改它以包含以下内容：

```
name=input("What is your name? ")
print("Hello,", name)
```

![](img/e4c13757d4e90165bf028d9da386af01_28_3.png)

### 步骤 7

当然，由于这是 Python 3 代码，使用了 Python 3 独有的语法和布局，它仅在使用 python3 命令时才有效。如果你愿意，可以尝试使用 Python 2 进行同样的操作，输入：

```
python hello.py
```

![](img/e4c13757d4e90165bf028d9da386af01_28_4.png)

### 步骤 10

保存 hello.py 文件并返回到命令行。现在使用以下命令执行新保存的代码：

```
python3 hello.py
```

结果将是原始的 "Python is cool!" 语句，加上新增的 input 命令，它会询问你的名字，并在命令窗口中显示它。

![](img/e4c13757d4e90165bf028d9da386af01_28_5.png)

## 数字与表达式

我们已经看到一些 Python 的基本数学表达式，例如简单的加法等等。现在让我们深入探讨，看看 Python 作为计算器有多强大。你可以在 IDLE Shell 或编辑器中工作，随你喜欢。

### 这全都是数学，伙计

利用 Python 的数学能力，你可以获得一些非常令人印象深刻的结果；与大多数（如果不是全部）编程语言一样，数学是代码背后的驱动力。

### 步骤 1

打开 Python 3 的 GUI 版本，如前所述，你可以使用 Shell 或编辑器。暂时，你将使用 Shell 来热身我们的数学肌肉，我们相信这是一个位于大脑后部的小腺体（或者不是）。

![](img/e4c13757d4e90165bf028d9da386af01_29_0.png)

### 步骤 3

你可以使用所有常见的数学运算：除法、乘法、括号等等。尝试几个，例如：

```
1/2
6/2
2+2*3
(1+2)+(3*4)
```

![](img/e4c13757d4e90165bf028d9da386af01_29_1.png)

### 步骤 2

在 Shell 中输入以下内容：

```
2+2
54356+34553245
99867344*2734484221
```

你可以看到 Python 可以处理一些相当大的数字。

![](img/e4c13757d4e90165bf028d9da386af01_29_2.png)

### 步骤 4

你无疑已经注意到，除法会产生一个小数。在 Python 中，这些被称为浮点数，或浮点运算。但是，如果你需要整数而不是小数答案，那么你可以使用双斜杠：

```
1//2
6//2
```

等等。

![](img/e4c13757d4e90165bf028d9da386af01_29_3.png)

### 步骤 5

你还可以使用一个运算来查看除法后剩下的余数。例如：

```
10/3
```

将显示 3.333333333，这当然是 3.3 循环小数。如果你现在输入：

```
10%3
```

这将显示 1，这是 10 除以 3 后剩下的余数。

![](img/e4c13757d4e90165bf028d9da386af01_30_0.png)

### 步骤 8

这将显示为 '0b11'，将整数转换为二进制并在前面添加前缀 0b。如果你想删除 0b 前缀，那么你可以使用：

```
format(3, 'b')
```

Format 命令将一个值（数字 3）转换为由格式规范（'b' 部分）控制的格式化表示。

![](img/e4c13757d4e90165bf028d9da386af01_30_1.png)

### 步骤 6

接下来我们有幂运算符，或者说如果你想专业一点，就是乘方。要计算某个数的幂，你可以在键盘上使用双乘号或双星号：

```
2**3
```

```
10**10
```

本质上，它是 2x2x2，但我们确信你已经了解数学运算符的基础知识。这就是在 Python 中计算它的方法。

![](img/e4c13757d4e90165bf028d9da386af01_30_2.png)

### 步骤 9

布尔表达式是一个逻辑语句，要么为真，要么为假。我们可以使用这些来比较数据并测试它是否等于、小于或大于。在新文件中尝试一下：

```
a = 6
b = 7
print(1, a == 6)
print(2, a == 7)
print(3, a == 6 and b == 7)
print(4, a == 7 and b == 7)
print(5, not a == 7 and b == 7)
print(6, a == 7 or b == 7)
print(7, a == 7 or b == 6)
print(8, not (a == 7 and b == 6))
print(9, not a == 7 and b == 6)
```

![](img/e4c13757d4e90165bf028d9da386af01_30_3.png)

### 步骤 7

数字和表达式远不止这些。Python 有许多内置函数来处理数字集合、绝对值、复数以及大量数学表达式和勾股定理绕口令。例如，要将数字转换为二进制，请使用：

```
bin(3)
```

![](img/e4c13757d4e90165bf028d9da386af01_30_4.png)

### 步骤 10

执行步骤 9 中的代码，你将看到一系列 True 或 False 语句，具体取决于两个定义值（6 和 7）的结果。这是你所学内容的延伸，也是编程的重要组成部分。

![](img/e4c13757d4e90165bf028d9da386af01_30_5.png)

## 使用注释

编写代码时，流程、每个变量的作用、整个程序将如何运行等等，都在你脑子里。另一位程序员可以逐行跟踪代码，但随着时间的推移，它可能变得难以阅读。

### 注释！

程序员使用一种方法来保持代码可读性，即对某些部分进行注释。例如，如果使用了一个变量，程序员会注释它应该做什么。这只是良好的实践。

### 步骤 1

首先创建一个新的 IDLE 编辑器实例（文件 > 新建文件），并创建一个简单的变量和打印命令：

```
a=10
print("The value of A is,", a)
```

保存文件并执行代码。

![](img/e4c13757d4e90165bf028d9da386af01_31_0.png)

### 步骤 3

重新保存代码并执行它。你可以看到，尽管添加了额外的行，IDLE Shell 中的输出仍然与之前相同。简单来说，井号（#）表示程序员可以插入的一行文本，用来告知自己和他人正在发生什么，而用户不会察觉。

![](img/e4c13757d4e90165bf028d9da386af01_31_1.png)

### 步骤 2

运行代码将返回一行：The value of A is, 10 到 IDLE Shell 窗口，这是我们预期的。现在，添加一些你通常在代码中看到的注释类型：

```
### Set the start value of A to 10
a=10
### Print the current value of A
print("The value of A is,", a)
```

![](img/e4c13757d4e90165bf028d9da386af01_31_2.png)

### 步骤 4

让我们假设我们创建的变量 A 是游戏中的生命值。每次玩家死亡时，该值减少 1。程序员可以插入类似这样的例程：

```
a=a-1
print("You've just lost a life!")
print("You now have", a, "lives left!")
```

![](img/e4c13757d4e90165bf028d9da386af01_31_3.png)






### STEP 5

虽然我们知道变量 A 还活着，而且玩家刚刚失去了一条生命，但普通观众或查看代码的人可能不知道。假设代码有两万行长，而不是仅仅我们的七行。你可以看到注释是多么有用。

![](img/e4c13757d4e90165bf028d9da386af01_32_0.png)

### STEP 8

行内注释是跟在一段代码后面的注释。以我们上面的例子为例，我们不必将代码插入单独的一行，可以使用：

```
a=10 # Set the start value of A to 10
print("The value of A is,", a) # Print the current value of A
a=a-1 # Player lost a life!
print("You've just lost a life!")
print("You now have", a, "lives left!") # Inform player, and display current value of A (lives)
```

![](img/e4c13757d4e90165bf028d9da386af01_32_1.png)

### STEP 6

基本上，新代码连同注释可能如下所示：

```
### Set the start value of A to 10
a=10
### Print the current value of A
print("The value of A is,", a)
### Player lost a life!
a=a-1
### Inform player, and display current value of A (lives)
print("You've just lost a life!")
print("You now have", a, "lives left!")
```

![](img/e4c13757d4e90165bf028d9da386af01_32_2.png)

### STEP 9

注释，即井号，也可以用来注释掉你不希望在程序中执行的代码部分。例如，如果你想删除第一个 print 语句，你会使用：

```
### print("The value of A is,", a)
```

![](img/e4c13757d4e90165bf028d9da386af01_32_3.png)

### STEP 7

你可以以不同的方式使用注释。例如，块注释是一大段文本，详细说明代码中发生了什么，例如告诉代码读者你计划使用哪些变量：

```
### This is the best game ever, and has been
### developed by a crack squad of Python experts
### who haven't slept or washed in weeks. Despite
### being very smelly, the code at least
### works really well.
```

![](img/e4c13757d4e90165bf028d9da386af01_32_4.png)

### STEP 10

你也可以使用三个单引号来注释掉块注释或多行注释部分。将它们放在你想要注释的区域之前和之后，以便它们起作用：

```
"""
This is the best game ever, and has been developed
by a crack squad of Python experts who haven't
slept or washed in weeks. Despite being very
smelly, the code at least works really well.
"""
```

![](img/e4c13757d4e90165bf028d9da386af01_32_5.png)

## Working with Variables

我们已经在 Python 代码中看到了一些变量示例，但了解它们的工作原理以及 Python 如何创建和向变量分配某些值始终是有价值的。

### VARIOUS VARIABLES

在本教程中，你将使用 Python 3 IDLE Shell。如果你还没有，请打开 Python 3 或关闭之前的 IDLE Shell 以清除任何旧代码。

### STEP 1

在某些编程语言中，你需要使用美元符号来表示字符串，即由多个字符组成的变量，例如某人的姓名。在 Python 中这不是必需的。例如，在 Shell 中输入：name="David Hayward"（或使用你自己的名字，除非你也叫 David Hayward）。

![](img/e4c13757d4e90165bf028d9da386af01_33_0.png)

### STEP 3

你以前看到过，变量可以使用加号在变量名之间进行连接。在我们的示例中，我们可以使用：print (name + ": " + title)。引号中间的部分允许我们添加冒号和一个空格，因为变量在连接时没有空格，所以我们需要手动添加它们。

![](img/e4c13757d4e90165bf028d9da386af01_33_1.png)

### STEP 2

你可以通过发出 type() 命令来检查正在使用的变量类型，将变量名放在括号内。在我们的示例中，这将是：type (name)。添加一个新的字符串变量：title="Descended from Vikings"。

![](img/e4c13757d4e90165bf028d9da386af01_33_2.png)

### STEP 4

你还可以在另一个变量中组合变量。例如，要将 name 和 title 变量组合到一个新变量中，我们使用：character=name + ": " + title。然后输出新变量的内容，如：print (character)。数字存储为不同的变量：age=44 type (age) 正如我们所知，它们是整数。

![](img/e4c13757d4e90165bf028d9da386af01_33_3.png)

### STEP 5

但是，你不能在同一命令中组合字符串和整数类型变量，就像你对一组相似变量所做的那样。你需要将其中一个转换为另一个，或者反之亦然。当你尝试组合两者时，你会得到一条错误消息：

```
print (name + age)
```

![](img/e4c13757d4e90165bf028d9da386af01_34_0.png)

### STEP 8

当你想要处理用户输入的数字时，这会带来一点问题，因为 age + 10 不会起作用，因为它是字符串变量和整数。相反，你需要输入：

```
int(age) + 10
```

这将把 age 字符串转换为可处理的整数。

![](img/e4c13757d4e90165bf028d9da386af01_34_1.png)

### STEP 6

这个过程称为类型转换。Python 代码是：

```
print (character + " is " + str(age) + " years old.")
```

或者你可以使用：

```
print (character, "is", age, "years old.")
```

请注意，在最后一个示例中，引号中的单词之间不需要空格，因为逗号将 print 的每个参数分别对待。

![](img/e4c13757d4e90165bf028d9da386af01_34_2.png)

### STEP 9

类型转换在处理浮点数运算时也很重要；请记住：带有小数点的数字。例如，输入：

```
shirt=19.99
```

现在输入 type(shirt)，你会发现 Python 已将该数字分配为“浮点数”，因为该值包含小数点。

![](img/e4c13757d4e90165bf028d9da386af01_34_3.png)

### STEP 7

类型转换的另一个例子是当你向用户请求输入时，例如姓名。例如，输入：

```
age= input ("How old are you? ")
```

来自 Input 命令的所有数据都存储为字符串变量。

![](img/e4c13757d4e90165bf028d9da386af01_34_4.png)

### STEP 10

在组合整数和浮点数时，Python 通常将整数转换为浮点数，但如果反过来应用，值得记住的是 Python 不会返回精确值。在将浮点数转换为整数时，Python 将始终向下舍入到最近的整数，称为截断；在我们的例子中，19.99 变成了 19，而不是 19.99。

![](img/e4c13757d4e90165bf028d9da386af01_34_5.png)

## User Input

我们之前在一些示例中已经看到了与代码的基本用户交互，因此现在是时候专注于如何从用户那里获取信息，然后存储和呈现它了。

### USER FRIENDLY

你想要从用户那里获得的输入类型将很大程度上取决于你正在编写的程序类型。例如，游戏可能会要求输入角色的姓名，而数据库可以要求输入个人详细信息。

### STEP 1

如果还没有，请打开 Python 3 IDLE Shell，并在编辑器中启动一个新文件。让我们从非常简单的东西开始，输入：

```
print("Hello")
firstname=input("What is your first name? ")
print("Thanks.")
surname=input("And what is your surname? ")
```

![](img/e4c13757d4e90165bf028d9da386af01_35_0.png)

### STEP 3

现在我们已经将用户的姓名存储在几个变量中，我们可以随时调用它们：

```
print("Welcome", firstname, surname, ". I hope you're well today.")
```

![](img/e4c13757d4e90165bf028d9da386af01_35_1.png)

### STEP 2

保存并执行代码，正如你无疑已经猜到的那样，在 IDLE Shell 中，程序会要求你输入名，并将其存储为变量 firstname，然后是姓；也存储在其自己的变量（surname）中。

![](img/e4c13757d4e90165bf028d9da386af01_35_2.png)

### STEP 4

运行代码，你可以看到一个小问题，姓后面的句点前面有一个空格。为了消除它，我们可以在代码中用加号代替逗号：

```
print("Welcome", firstname, surname+". I hope you're well today.")
```

![](img/e4c13757d4e90165bf028d9da386af01_35_3.png)






### 步骤 5

你不必始终在输入命令中包含引用文本。例如，你可以询问用户的名字，并在下一行获取输入：

```python
print("Hello. What's your name?")
name = input()
```

![](img/e4c13757d4e90165bf028d9da386af01_36_0.png)

### 步骤 6

上一步的代码通常被认为比在输入命令中包含大量文本要整洁一些，但这并非一成不变的规则，因此在这些情况下随你喜好。在此基础上扩展代码，尝试如下：

```python
print("Halt! Who goes there?")
name = input()
```

![](img/e4c13757d4e90165bf028d9da386af01_36_2.png)

### 步骤 7

这或许是一个文本冒险游戏的不错开端？现在你可以在此基础上扩展，并利用用户的原始输入来丰富游戏：

```python
if name == "David":
    print("Welcome, good sir. You may pass.")
else:
    print("I know you not. Prepare for battle!")
```

![](img/e4c13757d4e90165bf028d9da386af01_36_4.png)

### 步骤 8

你在这里创建的是一个条件，我们很快就会讲解。简而言之，我们使用用户的输入并将其与条件进行比较。因此，如果用户输入 David 作为他们的名字，卫兵将允许他们无阻碍地通过。否则，如果他们输入的名字不是 David，卫兵将向他们发起战斗挑战。

![](img/e4c13757d4e90165bf028d9da386af01_36_1.png)

### 步骤 9

正如你之前所学，任何来自用户的输入自动都是字符串，因此你需要应用类型转换（TypeCast）才能将其转换为其他类型。这为输入命令创造了一些有趣的扩展。例如：

```python
### Code to calculate rate and distance
print("Input a rate and a distance")
rate = float(input("Rate: "))
```

![](img/e4c13757d4e90165bf028d9da386af01_36_3.png)

### 步骤 10

为了完成速率和距离代码，我们可以添加：

```python
distance = float(input("Distance: "))
print("Time:", (distance / rate))
```

保存并执行代码，输入一些数字。使用 float(input() 元素，我们告诉 Python 输入的任何内容都是浮点数而不是字符串。

![](img/e4c13757d4e90165bf028d9da386af01_36_5.png)

## 创建函数

现在你已经掌握了变量和用户输入的使用，下一步是处理函数。你已经使用过一些函数，例如 print 命令，但 Python 允许你定义自己的函数。

### 酷炫函数

函数是你输入到 Python 中以执行某项操作的命令。它是一小段自包含的代码，接收数据、对其进行处理，然后返回结果。

- **步骤 1** 函数处理的不仅仅是数据。它们可以在 Python 中执行各种有用的操作，例如对数据排序、将项目从一种格式转换为另一种格式以及检查项目的长度或类型。基本上，函数是一个后跟括号的短单词。例如，len()、list() 或 type()。

![](img/e4c13757d4e90165bf028d9da386af01_37_0.png)

- **步骤 2** 函数接收数据，通常是一个变量，根据函数被编程执行的操作对其进行处理，并返回最终值。被处理的数据放在括号内，因此如果你想知道单词 antidisestablishmentarianism 中有多少个字母，你可以输入：len("antidisestablishmentarianism")，数字 28 将被返回。

![](img/e4c13757d4e90165bf028d9da386af01_37_2.png)

- **步骤 3** 你可以以类似的方式将变量传递给函数。假设你想知道某人姓氏的字母数量，你可以使用以下代码（对于此示例，请进入文本编辑器）：

```python
name = input("Enter your surname: ")
count = len(name)
print("Your surname has", count, "letters in it.")
```

按 F5 并保存代码以执行它。

![](img/e4c13757d4e90165bf028d9da386af01_37_1.png)

- **步骤 4** Python 内置了几十个函数，在此有限的空间内无法一一介绍。但是，要查看 Python 3 可用的内置函数列表，请导航至 www.docs.python.org/3/library/functions.html。这些是预定义的函数，但由于用户创建了更多函数，它们并非唯一可用的函数。

![](img/e4c13757d4e90165bf028d9da386af01_37_3.png)

### 步骤 5

可以通过模块向 Python 添加其他函数。Python 拥有大量可用的模块，可以覆盖众多编程任务。它们添加函数，并可在需要时导入。例如，要使用高级数学函数，请输入：

```python
import math
```

输入后，你将可以访问 Math 模块的所有函数。

![](img/e4c13757d4e90165bf028d9da386af01_38_0.png)

### 步骤 6

要使用模块中的函数，请输入模块名称，后跟一个句点，然后是函数名称。例如，使用 Math 模块，既然你刚刚将其导入 Python，你可以使用平方根函数。要执行此操作，请输入：

```python
math.sqrt(16)
```

你可以看到代码呈现为 module.function(data)。

![](img/e4c13757d4e90165bf028d9da386af01_38_1.png)

### 锻造函数

有许多由其他 Python 程序员创建的不同函数可以导入，你无疑将来会遇到一些优秀的示例；你也可以使用 def 命令创建自己的函数。

### 步骤 1

选择文件 > 新建文件进入编辑器，让我们创建一个名为 Hello 的函数，用于向用户问好。

输入：

```python
def Hello():
    print("Hello")
Hello()
```

按 F5 保存并运行脚本。你可以在 Shell 中看到 Hello，输入 Hello()，它将返回新函数。

![](img/e4c13757d4e90165bf028d9da386af01_38_2.png)

### 步骤 2

现在让我们扩展函数以接受一个变量，例如用户的名字。将你的脚本编辑为：

```python
def Hello(name):
    print("Hello", name)
Hello("David")
```

这将接受变量 name，否则它将打印 Hello David。在 Shell 中，输入：name = "Bob"，然后：Hello(name)。你的函数现在可以通过它传递变量。

![](img/e4c13757d4e90165bf028d9da386af01_38_4.png)

### 步骤 3

要进一步修改，请删除脚本最后一行 Hello("David")，并按 Ctrl+S 保存新脚本。关闭编辑器并创建一个新文件（文件 > 新建文件）。输入以下内容：

```python
from Hello import Hello
Hello("David")
```

按 F5 保存并执行代码。

![](img/e4c13757d4e90165bf028d9da386af01_38_3.png)

### 步骤 4

你刚刚所做的是从保存的 Hello.py 程序导入 Hello 函数，然后用它向 David 打招呼。模块和函数的工作原理就是这样：你导入模块，然后使用函数。尝试这个，并对其进行修改以获取额外学分：

```python
def add(a, b):
    result = a + b
    return result
```

![](img/e4c13757d4e90165bf028d9da386af01_38_5.png)

## 条件和循环

条件和循环使程序变得有趣；它们可以很简单，也可以相当复杂。你如何使用它们很大程度上取决于程序试图实现什么；它们可能是游戏中剩余的生命数量，或者只是显示一个倒计时。

### 真条件

一开始保持条件简单，可以使学习编程成为一种更愉快的体验。那么，让我们先检查某事是否为 TRUE，如果不是，则执行其他操作。

### 步骤 1

让我们创建一个新的 Python 程序，要求用户输入一个单词，然后检查它是否是四个字母的单词。从文件 > 新建文件开始，并从输入变量开始：

```python
word = input("Please enter a four-letter word: ")
```

![](img/e4c13757d4e90165bf028d9da386af01_39_0.png)

### 步骤 2

现在我们可以创建一个新变量，然后使用 len 函数并将 word 变量传递给它，以获取用户刚刚输入的字母总数：

```python
word = input("Please enter a four-letter word: ")
word_length = len(word)
```

![](img/e4c13757d4e90165bf028d9da386af01_39_1.png)

### 步骤 3

现在你可以使用 if 语句来检查 word_length 变量是否等于四，如果符合规则，则打印友好的确认信息：

```python
word = input("Please enter a four-letter word: ")
word_length = len(word)
if word_length == 4:
    print(word, "is a four-letter word. Well done.")
```

双等号（==）表示检查某事是否等于另一事。

![](img/e4c13757d4e90165bf028d9da386af01_39_2.png)

### 步骤 4

IF 末尾的冒号告诉 Python，如果该语句为真，则执行冒号后缩进的所有内容。接下来，将光标移回编辑器开头：

```python
word = input("Please enter a four-letter word: ")
word_length = len(word)
if word_length == 4:
    print(word, "is a four-letter word. Well done.")
else:
    print(word, "is not a four-letter word.")
```

![](img/e4c13757d4e90165bf028d9da386af01_39_3.png)





### STEP 5

按 F5 保存代码并执行。在 Shell 中输入一个四个字母的单词开始，你应该会收到返回消息，表明该单词是四个字母。现在再次按 F5 并重新运行程序，但这次输入一个五个字母的单词。Shell 将显示它不是一个四个字母的单词。

![](img/e4c13757d4e90165bf028d9da386af01_40_0.png)

### STEP 6

现在扩展代码以包含另一个条件。最终，它可能会变得相当复杂。我们已添加针对三个字母单词的条件：

```
word=input("Please enter a four-letter word: ")
word_length=len(word)
if word_length == 4:
    print (word, "is a four-letter word. Well done.")
elif word_length == 3:
    print (word, "is a three-letter word. Try again.")
else:
    print (word, "is not a four-letter word.")
```

![](img/e4c13757d4e90165bf028d9da386af01_40_1.png)

### LOOPS

循环在外观上与条件语句非常相似，但在操作上有些不同。循环会多次运行相同的代码块，通常在条件的支持下进行。

#### STEP 1

让我们从一个简单的 While 语句开始。与 IF 类似，它会检查某事是否为 TRUE，然后运行缩进的代码：

```
x = 1
while x < 10:
    print (x)
    x = x + 1
```

![](img/e4c13757d4e90165bf028d9da386af01_40_2.png)

#### STEP 3

For 循环是另一个示例。For 用于遍历一系列数据，通常是存储在方括号内的变量列表。例如：

```
words=["Cat", "Dog", "Unicorn"]
for word in words:
    print (word)
```

![](img/e4c13757d4e90165bf028d9da386af01_40_3.png)

#### STEP 2

if 和 while 的区别在于，当 while 到达缩进代码的末尾时，它会返回并检查语句是否仍为 true。在我们的示例中，x 小于 10。每次循环时，它打印 x 的当前值，然后将该值加一。当 x 最终等于 10 时，它停止。

![](img/e4c13757d4e90165bf028d9da386af01_40_4.png)

#### STEP 4

For 循环也可以在倒计时示例中使用 range 函数：

```
for x in range (1, 10):
    print (x)
```

这里不需要 x=x+1 部分，因为 range 函数会在使用的第一个和最后一个数字之间创建一个列表。

![](img/e4c13757d4e90165bf028d9da386af01_40_5.png)

## Python Modules

我们之前提到过模块，（Math 模块）但由于模块是充分利用 Python 的重要组成部分，因此值得花更多时间来了解它们。在此示例中，我们使用的是 Python 3 的 Windows 版本。

### MASTERING MODULES

将模块视为导入到 Python 代码中的扩展，以增强和扩展其功能。有无数个模块可用，正如我们所见，你甚至可以制作自己的模块。

### STEP 1

虽然 Python 内置的函数很好，但功能有限。然而，使用模块可以让我们制作更复杂的程序。如您所知，模块是被导入的 Python 脚本，例如 import math。

![](img/e4c13757d4e90165bf028d9da386af01_41_0.png)

### STEP 3

结果是在 IDLE Shell 中出现错误，因为 Pygame 模块在 Python 中未被识别或未安装。要安装模块，我们可以使用 PIP（Pip Installs Packages）。关闭 IDLE Shell 并进入命令提示符或 Terminal 会话。在提升的管理员命令提示符中，输入：

```
pip install pygame
```

![](img/e4c13757d4e90165bf028d9da386af01_41_1.png)

### STEP 2

某些模块，尤其是在 Raspberry Pi 上，默认包含，Math 模块就是一个典型的示例。遗憾的是，其他模块并不总是可用。在非 Pi 平台上，一个很好的示例是 Pygame 模块，它包含许多有助于创建游戏的函数。尝试：import pygame。

![](img/e4c13757d4e90165bf028d9da386af01_41_2.png)

### STEP 4

PIP 安装需要提升的权限，因为它在不同位置安装组件。Windows 用户可以通过开始按钮搜索 CMD，右键单击结果，然后单击以管理员身份运行。Linux 和 Mac 用户可以使用 Sudo 命令，例如 sudo pip install package。

![](img/e4c13757d4e90165bf028d9da386af01_41_3.png)

### STEP 5

关闭命令提示符或 Terminal 并重新启动 IDLE Shell。当您现在输入 `import pygame` 时，模块将无任何问题导入到代码中。您会发现，从互联网下载或复制的大多数代码都会包含一个模块，主流的、独特的，这些通常是执行错误的来源，因为它们缺失。

![](img/e4c13757d4e90165bf028d9da386af01_42_0.png)

### STEP 8

您可以在代码中导入多个模块。要扩展我们的示例，请使用：`import random` `import math` `for i in range(5):` `print(random.randint(1, 25))` `print(math.pi)`

![](img/e4c13757d4e90165bf028d9da386af01_42_1.png)

### STEP 6

模块包含在您自己的代码中实现特定结果所需的额外代码，正如我们之前实验过的那样。例如：`import random` 导入随机数生成器模块的代码。然后您可以使用此模块创建类似：`for i in range(10):` `print(random.randint(1, 25))` 的内容。

![](img/e4c13757d4e90165bf028d9da386af01_42_2.png)

### STEP 9

结果是一串随机数，后跟从 Math 模块函数(math.pi) 提取的 Pi 值。您还可以使用 from 和 import 命令从模块中提取某些函数，例如：`from random import randint` `for i in range(5):` `print(randint(1, 25))`

![](img/e4c13757d4e90165bf028d9da386af01_42_3.png)

### STEP 7

保存并执行此代码后，将显示 1 到 25 之间的十个随机数。您可以调整代码以显示更多或更少的数字，并从更大或更小的范围内显示。例如：`import random` `for i in range(25):` `print(random.randint(1, 100))`

![](img/e4c13757d4e90165bf028d9da386af01_42_4.png)

### STEP 10

这有助于创建更精简的编程方法。您也可以使用 import module*，它将导入命名模块中定义的所有内容。然而，这通常被视为资源浪费，但它确实有效。最后，模块可以作为别名导入：`import math as m` `print(m.pi)` 当然，添加注释有助于告诉其他人正在发生什么。

![](img/e4c13757d4e90165bf028d9da386af01_42_5.png)

## Working with Data

![](img/e4c13757d4e90165bf028d9da386af01_43_0.png)

> "软件开发中最重要的单一方面是清楚你正在尝试构建什么。"
> 
> – Bjarne Stroustrup（C++ 的开发者和创建者）

数据就是一切。有了它，您可以按照自己的要求显示、控制、添加、删除、创建和操作 Python。在接下来的页面中，我们将探讨如何创建列表、元组、字典和多维列表，以及如何使用它们来打造激动人心且有用的程序。

此外，您将学习如何使用日期和时间函数、向系统中的文件写入数据，甚至创建图形用户界面，这将把您的编程技能提升到新水平，并带来新的项目构思。

- 46 列表
- 48 元组
- 50 字典
- 52 拆分和连接字符串
- 54 格式化字符串
- 56 日期和时间
- 58 打开文件
- 60 写入文件
- 62 异常
- 64 Python 图形

![](img/e4c13757d4e90165bf028d9da386af01_44_0.png)

## Lists

列表是您在 Python 中会遇到的最常见的数据结构类型之一。列表只是一组项目（或者如果您愿意，称为数据），可以整体访问，也可以单独访问（如果需要）。

![](img/e4c13757d4e90165bf028d9da386af01_45_0.png)

### WORKING WITH LISTS

### STEP 1

列表是一系列称为项目的数据值。您创建列表名称，后跟等号，然后是方括号和用逗号分隔的项目；请注意，字符串使用引号：

```
numbers = [1, 4, 7, 21, 98, 156]
mythical_creatures = ["Unicorn", "Balrog", "Vampire", "Dragon", "Minotaur"]
```

![](img/e4c13757d4e90165bf028d9da386af01_45_1.png)

### STEP 3

您还可以通过在项目编号前使用减号来访问或索引列表中的最后一个项目 [-1]，或倒数第二个项目 [-2]，依此类推。尝试引用列表中不存在的项目，例如 [10]，将返回错误：

```
numbers[-1]
mythical_creatures[-4]
```

![](img/e4c13757d4e90165bf028d9da386af01_45_2.png)

### STEP 2

定义列表后，您可以通过引用其名称后跟一个数字来调用每个项目。列表将第一个项目条目作为 0，后跟 1、2、3，依此类推。例如：

```
numbers
```

要调用列表的全部内容。

```
numbers[3]
```

要调用列表中从零开始的第三个项目（在此例中为 21）。

![](img/e4c13757d4e90165bf028d9da386af01_45_3.png)

### STEP 4

切片与索引类似，但您可以通过用冒号分隔项目编号来检索列表中的多个项目。例如：

```
numbers[1:3]
```

将输出 4 和 7，即项目编号 1 和 2。请注意，返回的值不包括第二个索引位置（即 numbers[1:3] 不会返回 4、7 和 21）。

![](img/e4c13757d4e90165bf028d9da386af01_45_4.png)





### 步骤 5

你可以更新现有列表中的项目，删除项目，甚至将列表合并在一起。例如，要合并两个列表，可以使用：

```
everything = numbers + mythical_creatures
```

然后使用以下命令查看合并后的列表：

```
everything
```

![](img/e4c13757d4e90165bf028d9da386af01_46_0.png)

### 步骤 8

你可以通过在 Shell 中输入 dir(list) 来查看列表可以执行的操作。输出内容为可用函数，例如，insert 和 pop 用于在特定位置添加和删除项目。要在索引位置 4 插入数字 62：

```
numbers.insert(4, 62)
```

要删除它：

```
numbers.pop(4)
```

![](img/e4c13757d4e90165bf028d9da386af01_46_1.png)

### 步骤 6

可以通过以下方式向列表添加项目：

```
numbers=numbers+[201]
```

或者对于字符串：

```
mythical_creatures=mythical_creatures+["Griffin"]
```

或者使用 append 函数：

```
mythical_creatures.append("Nessie")
```

```
numbers.append(278)
```

![](img/e4c13757d4e90165bf028d9da386af01_46_2.png)

### 步骤 9

你也可以使用 list 函数将字符串拆分为其组成部分。例如：

```
list("David")
```

这会将名字 David 拆分为 'D', 'a', 'v', 'i', 'd'。然后可以将其传递给一个新列表：

```
name=list("David Hayward")
```

```
name
```

```
age=[44]
```

```
user = name + age
```

```
user
```

![](img/e4c13757d4e90165bf028d9da386af01_46_3.png)

### 步骤 7

删除项目有两种方法。第一种是按项目编号：

```
del numbers[7]
```

或者，按项目名称：

```
mythical_creatures.remove("Nessie")
```

![](img/e4c13757d4e90165bf028d9da386af01_46_4.png)

### 步骤 10

基于此，你可以创建一个程序来将某人的姓名和年龄存储为列表：

```
name=input("What's your name? ")
```

```
lname=list(name)
```

```
age=int(input("How old are you: "))
```

```
lage=[age]
```

```
user = lname + lage
```

合并后的姓名和年龄列表称为 user，可以通过在 Shell 中输入 user 来调用。尝试一下，看看你能做什么。

![](img/e4c13757d4e90165bf028d9da386af01_46_5.png)

## 元组

元组与列表非常相似。但是，列表可以被更新、删除或以某种方式更改，而元组保持不变。这称为不可变，非常适合存储固定数据项。

### 不可变元组

拥有元组的原因因程序的预定用途而异。通常，元组用于特殊用途，但也可用于例如冒险游戏中，用于存储非玩家角色的名称。

### 步骤 1

元组的创建方式与列表相同，但在此示例中，你使用圆括号而不是方括号。例如：

```
months=("January", "February", "March", "April",
"May", "June")
months
```

![](img/e4c13757d4e90165bf028d9da386af01_47_0.png)

### 步骤 3

你可以创建分组元组到包含多组数据的列表中。例如，这里有一个名为 NPC（非玩家角色）的元组，包含冒险游戏中的角色名称及其战斗评级：

```
NPC=[("Conan", 100), ("Belit", 80), ("Valeria",
95)]
```

![](img/e4c13757d4e90165bf028d9da386af01_47_1.png)

### 步骤 2

与列表一样，命名元组中的项目可以根据其在数据范围中的位置进行索引，即：

```
months[0]
months[5]
```

但是，任何尝试删除或添加到元组的操作都会在 Shell 中导致错误。

![](img/e4c13757d4e90165bf028d9da386af01_47_2.png)

### 步骤 4

这些数据项中的每一个都可以通过在 Shell 中输入 NPC 作为整体访问；或者可以根据其位置 NPC[0] 进行索引。你还可以索引 NPC 列表中的单个元组：

```
NPC[0][1]
```

将显示 100。

![](img/e4c13757d4e90165bf028d9da386af01_47_3.png)

### 步骤 5

值得注意的是，当引用列表中的多个元组时，索引与常规略有不同。你可能会期望角色 Valeria 的 95 战斗评级为 NPC[4][5]，但实际上不是。实际上是：

```
NPC[2][1]
```

![](img/e4c13757d4e90165bf028d9da386af01_48_0.png)

### 步骤 8

现在将元组解包为两个相应的变量：

```
(name, combat_rating)=NPC
```

现在可以通过输入 name 和 combat_rating 来检查值。

![](img/e4c13757d4e90165bf028d9da386af01_48_1.png)

### 步骤 6

| | |
|---|---|
| 0 | 1, 1 |
| 0, 0 | 2 |
| 0, 1 | 2, 0 |
| 1 | 2,1 |
| 1, 0 | |

这当然意味着索引遵循以下规则：

正如你所想象，当你需要处理大量元组数据时，这会变得有点令人困惑。

![](img/e4c13757d4e90165bf028d9da386af01_48_2.png)

### 步骤 9

请记住，与列表一样，你也可以使用负数对元组进行索引，负数从数据列表末尾向后计数。对于我们的示例，使用包含多个数据项的元组，你将使用以下方式引用 Valeria 角色：

```
NPC[2][-0]
```

![](img/e4c13757d4e90165bf028d9da386af01_48_3.png)

### 步骤 7

元组虽然使用一种称为解包的功能，其中存储在元组中的数据项被分配给变量。首先创建包含两个项目（名称和战斗评级）的元组：

```
NPC=("Conan", 100)
```

![](img/e4c13757d4e90165bf028d9da386af01_48_4.png)

### 步骤 10

你可以使用 max 和 min 函数来查找由数字组成的元组中的最高值和最低值。例如：

```
numbers=(10.3, 23, 45.2, 109.3, 6.1, 56.7, 99)
```

数字可以是整数和浮点数。要输出最高值和最低值，请使用：

```
print(max(numbers))
print(min(numbers))
```

![](img/e4c13757d4e90165bf028d9da386af01_48_5.png)

## 字典

列表非常有用，但 Python 中的字典是处理数据项的更技术性的方式。起初可能有点难掌握，但你很快就能将它们应用到自己的代码中。

### 键值对

字典类似于列表，但每个数据项都以一对形式出现，称为键（Key）和值（Value）。键部分必须是唯一的，可以是数字或字符串，而值可以是任何你喜欢的数据项。

### 步骤 1

假设你想在 Python 中创建一个电话簿。你会创建字典名称，并在花括号中输入数据，用冒号分隔键和值 Key:Value。例如：

```
phonebook={"Emma": 1234, "Daniel": 3456, "Hannah": 6789}
```

![](img/e4c13757d4e90165bf028d9da386af01_49_0.png)

### 步骤 3

与列表和元组一样，你可以通过给字典命名（本示例中为 phonebook）来检查字典的内容。这将以类似于列表的方式显示你输入的数据项，你现在无疑对此很熟悉。

![](img/e4c13757d4e90165bf028d9da386af01_49_1.png)

### 步骤 2

与大多数列表、元组等一样，字符串需要用引号（单引号或双引号）括起来，而整数可以保持不变。请记住，值可以是字符串或整数，你只需要将相关的那个括在引号中：

```
phonebook2={"David": "0987 654 321"}
```

![](img/e4c13757d4e90165bf028d9da386af01_49_2.png)

### 步骤 4

使用字典的好处是，你可以输入键来索引值。使用前面步骤中的电话簿示例，你可以输入：

```
phonebook["Emma"]
phonebook["Hannah"]
```

![](img/e4c13757d4e90165bf028d9da386af01_49_3.png)

### 步骤 5

向字典添加内容也很简单。你可以通过添加新的键和值项来包含新的数据项条目，如下所示：

```
phonebook["David"] = "0987 654 321"
phonebook
```

![](img/e4c13757d4e90165bf028d9da386af01_50_0.png)

### 步骤 8

接下来，你需要定义用户输入和变量：一个用于姓名，另一个用于电话号码（为了保持简单，避免冗长的 Python 代码）：

```
name=input("Enter name: ")
number=int(input("Enter phone number: "))
```

![](img/e4c13757d4e90165bf028d9da386af01_50_1.png)

### 步骤 6

你也可以通过发出 del 命令并跟随项目的键来从字典中删除项目；值也会被删除，因为两者作为一对数据项协同工作：

```
del phonebook["David"]
```

![](img/e4c13757d4e90165bf028d9da386af01_50_2.png)

### 步骤 9

请注意，我们将数字保留为整数而不是字符串，尽管值可以是整数或字符串。现在你需要将用户输入的变量添加到新创建的空字典中。使用与步骤 5 相同的过程，你可以输入：

```
phonebook[name] = number
```

![](img/e4c13757d4e90165bf028d9da386af01_50_3.png)

### 步骤 7

更进一步，如何创建一段代码，提示用户输入字典的键和值项？创建一个新的编辑器实例，从在新的空白字典中编码开始：

```
phonebook={}
```

![](img/e4c13757d4e90165bf028d9da386af01_50_4.png)

### 步骤 10

现在，当你保存并执行代码时，Python 会要求输入姓名和号码。然后它会将这些条目插入到 phonebook 字典中，你可以通过在 Shell 中输入以下内容来测试：

```
phonebook
phonebook["David"]
```

如果号码需要包含空格，则需要将其设为字符串，因此请删除 input 中的 int 部分。

![](img/e4c13757d4e90165bf028d9da386af01_50_5.png)





## 分割和连接字符串

在使用 Python 处理数据时，尤其是来自用户输入的数据，你无疑会遇到长字符串集合。Python 编程中一项有用的技能是能够分割这些长字符串，以便更好地阅读。

### 字符串理论

你已经了解了一些列表函数，使用 .insert、.remove 和 .pop，但也有可以应用于字符串的函数。

- **步骤 1** 字符串函数库中的主要工具是 .split()。使用它，你可以根据括号内的参数拆分数据字符串。例如，这是一个包含三个项目的字符串，每个项目之间用空格分隔：

```python
text="Daniel Hannah Emma"
```

![](img/e4c13757d4e90165bf028d9da386af01_51_0.png)

- **步骤 3** 请注意，text.split 部分包含括号、引号，然后是一个空格，接着是闭合引号和括号。空格是分隔符，表示每个列表项条目之间用空格分隔。同样，CSV（逗号分隔值）内容包含逗号，因此你会使用：

```python
text="January,February,March,April,May,June"
months=text.split(",")
months
```

![](img/e4c13757d4e90165bf028d9da386af01_51_1.png)

- **步骤 2** 现在让我们将字符串转换为列表，并相应地拆分内容：

```python
names=text.split(" ")
```

然后输入新列表的名称 names，以查看三个项目。

![](img/e4c13757d4e90165bf028d9da386af01_51_2.png)

- **步骤 4** 你之前已经看到如何使用名称将字符串拆分为单个字母列表：

```python
name=list("David")
name
```

返回的值是 'D'、'a'、'v'、'i'、'd'。虽然在一般情况下这似乎有点无用，但例如创建拼写游戏时可能会很方便。

![](img/e4c13757d4e90165bf028d9da386af01_51_3.png)

- **步骤 5** .split 函数的相反操作是 join，你可以将字符串中的独立项目全部连接起来，形成一个单词或仅仅是项目组合，具体取决于你编写的程序。例如：

```python
alphabet="".join(["a","b","c","d","e"])
alphabet
```

这将在 Shell 中显示 'abcde'。

![](img/e4c13757d4e90165bf028d9da386af01_52_0.png)

- **步骤 8** 与 .split 函数一样，分隔符不必是空格，也可以是逗号、句点、连字符或任何你喜欢的字符：

```python
colours=["Red", "Green", "Blue"]
col=".".join(colours)
col
```

![](img/e4c13757d4e90165bf028d9da386af01_52_1.png)

- **步骤 6** 因此，你可以将 .join 应用于步骤 4 中创建的名称所拆分的名称，再次组合字母以形成名称：

```python
name="".join(name)
name
```

我们已将字符串重新连接起来，并保留了名为 name 的列表，将其传递给 join 函数。

![](img/e4c13757d4e90165bf028d9da386af01_52_2.png)

- **步骤 9** 有一些有趣的函数可以应用于字符串，例如 .capitalize 和 .title。例如：

```python
title="conan the cimmerian"
title.capitalize()
title.title()
```

![](img/e4c13757d4e90165bf028d9da386af01_52_3.png)

- **步骤 7** 使用 .join 函数的一个好例子是，当你有一个想要组合成句子的单词列表时：

```python
list=["Conan", "raised", "his", "mighty", "sword", "and", "struck", "the", "demon"]
text=" ".join(list)
text
```

请注意 join 函数前引号之间的空格（步骤 6 的 .join 中没有引号）。

![](img/e4c13757d4e90165bf028d9da386af01_52_4.png)

- **步骤 10** 你还可以在字符串上使用逻辑运算符，即 'in' 和 'not in' 函数。这些函数使你能够检查字符串是否包含（或不包含）一系列字符：

```python
message="Have a nice day"
"nice" in message
"bad" not in message
"day" not in message
"night" in message
```

![](img/e4c13757d4e90165bf028d9da386af01_52_5.png)

## 格式化字符串

使用数据、创建列表、字典和对象时，你通常可能想要打印结果。将字符串与数据合并很容易，尤其是在 Python 3 中，因为早期版本的 Python 倾向于使事情变得复杂。

### 字符串格式化

自 Python 3 以来，字符串格式化已成为一个更整洁的过程，使用 .format 函数结合花括号。与早期版本相比，这是一种更合理、更规范的方法。

- **步骤 1** Python 中的基本格式化是使用花括号将每个变量调用到字符串中：

```python
name="Conan"
print("The barbarian hero of the Hyborian Age is: {}".format(name))
```

![](img/e4c13757d4e90165bf028d9da386af01_53_0.png)

- **步骤 3** 你当然也可以将整数加入其中：

```python
number=10000
print("{} of {} was a skilled mercenary, and thief too. He once stole {} gold from a merchant.".format(name, place, number))
```

![](img/e4c13757d4e90165bf028d9da386af01_53_1.png)

- **步骤 2** 请记住用两组括号关闭 print 函数，因为你将变量包裹在一组括号中，而将 print 函数包裹在另一组括号中。你可以在单个 print 函数中包含多个字符串格式化情况：

```python
name="Conan"
place="Cimmeria"
print("{} hailed from the North, in a cold land known as {}".format(name, place))
```

![](img/e4c13757d4e90165bf028d9da386af01_53_2.png)

- **步骤 4** 这里有许多不同的方法来应用字符串格式化；其他方法可能要复杂得多。这完全取决于你希望从程序中获得什么。关于字符串格式化，一个经常参考的好地方是 Python Docs 网页，网址为 www.docs.python.org/3.1/library/string.html。在这里，你会找到大量帮助。

![](img/e4c13757d4e90165bf028d9da386af01_53_3.png)

- **步骤 5** 有趣的是，你可以使用字符串格式化函数引用列表。你需要在列表名称前放置一个星号：

```python
numbers=1, 3, 45, 567546, 3425346345
print("Some numbers: {}, {}, {}, {}, {}".format(*numbers))
```

![](img/e4c13757d4e90165bf028d9da386af01_54_0.png)

- **步骤 8** 你也可以以同样的方式打印用户输入的内容：

```python
name=input("What's your name? ")
print("Hello {}.".format(name))
```

![](img/e4c13757d4e90165bf028d9da386af01_54_1.png)

- **步骤 6** 与列表索引一样，使用字符串格式化调用列表也适用此规则。你可以根据每个项目的位置（从 0 到存在的数量）对其进行索引：

```python
numbers=1, 4, 7, 9
print("More numbers: {3}, {0}, {2}, {1}.".format(*numbers))
```

![](img/e4c13757d4e90165bf028d9da386af01_54_2.png)

- **步骤 9** 你可以扩展这个简单的代码示例，以显示用户输入姓名的首字母：

```python
name=input("What's your name? ")
print("Hello {}.".format(name))
lname=list(name)
print("The first letter of your name is a {0}.".format(*lname))
```

![](img/e4c13757d4e90165bf028d9da386af01_54_3.png)

- **步骤 7** 正如你可能猜到的，你可以在单个列表中混合字符串和整数，以便在 .format 函数中调用：

```python
characters=["Conan", "Belit", "Valeria", 19, 27, 20]
print ("{0} is {3} years old. Whereas {1} is {4} years old.".format(*characters))
```

![](img/e4c13757d4e90165bf028d9da386af01_54_4.png)

- **步骤 10** 你还可以调用一对列表，并在同一个 print 函数中单独引用它们。回顾步骤 7 的代码，你可以这样修改它：

```python
names=["Conan", "Belit", "Valeria"]
ages=[25, 21, 22]
```

创建两个列表。现在你可以调用每个列表以及各个项目：

```python
print("{0[0]} is {1[0]} years old. Whereas {0[1]} is {1[1]} years old.".format(names, ages))
```

![](img/e4c13757d4e90165bf028d9da386af01_54_5.png)

## 日期和时间

使用数据时，访问时间通常很方便。例如，你可能想要为条目添加时间戳，或查看用户何时登录系统以及登录时长。幸运的是，得益于 Time 模块，获取日期和时间很容易。

### 时间领主

Time 模块包含帮助你检索当前系统时间、从字符串读取日期、格式化时间和日期等功能的函数。

- **步骤 1** 首先你需要导入 Time 模块。它是 Python 3 内置的模块，因此你不需要进入命令提示符并 pip 安装它。导入后，你可以使用简单的命令调用当前时间和日期：

```python
import time
time.asctime()
```

![](img/e4c13757d4e90165bf028d9da386af01_55_0.png)

- **步骤 3** 你可以通过输入以下内容来查看时间呈现的结构：

```python
time.localtime()
```

输出显示如下：'time.struct_time(tm_year=2017, tm_mon=9, tm_mday=7, tm_hour=9, tm_min=6, tm_sec=13, tm_wday=3, tm_yday=250, tm_isdst=0)'；这显然取决于你当前的时间，而不是本书编写时的时间。

![](img/e4c13757d4e90165bf028d9da386af01_55_1.png)

- **步骤 2** 时间函数被分为九个元组，这些元组像任何其他元组一样被分为索引项，如下面的屏幕截图所示。

| 索引 | 字段 | 值 |
|---|---|---|
| 0 | 4 位年份 | 2016 |
| 1 | 月份 | 1 到 12 |
| 2 | 日期 | 1 到 31 |
| 3 | 小时 | 0 到 23 |
| 4 | 分钟 | 0 到 59 |
| 5 | 秒 | 0 到 61（60 或 61 为闰秒） |
| 6 | 星期 | 0 到 6（0 为星期一） |
| 7 | 一年中的天数 | 1 到 366（儒略日） |
| 8 | 日光节约时间 | -1, 0, 1，-1 表示库确定 DST |

- **步骤 4** Time 模块中内置了许多函数。其中最常见的一个是 .strftime()。使用它，你可以呈现广泛的参数，因为它将时间元组转换为字符串。例如，要显示当前星期几，可以使用：

```python
time.strftime("%A")
```

![](img/e4c13757d4e90165bf028d9da386af01_55_2.png)





### 步骤 5

这自然意味着你可以将各种函数融入到自己的代码中，例如：

```python
time.strftime("%a")
time.strftime("%b")
time.strftime("%b")
time.strftime("%H")
time.strftime("%H%M")
```

![](img/e4c13757d4e90165bf028d9da386af01_56_0.png)

### 步骤 8

你在上一节末尾看到过，在计算用户想要的任意小数位数圆周率Pi的代码中，你可以在Python中计时某个特定事件。取上面的代码并稍作修改，加入：

```python
start_time=time.time()
```

然后是：

```python
endtime=time.time()-start_time
```

![](img/e4c13757d4e90165bf028d9da386af01_56_1.png)

### 步骤 6

注意最后两个条目，带有%H和%H%M，如你所见，这些分别是小时和分钟，正如最后一个条目所示，将它们作为%H%M输入不会在Shell中正确显示时间。你可以轻松通过以下方式纠正这一点：

```python
time.strftime("%H:%M")
```

![](img/e4c13757d4e90165bf028d9da386af01_56_2.png)

### 步骤 9

输出将类似于下面的截图。计时器函数需要位于输入语句的任一侧，因为变量名就是在那时创建的，具体取决于用户登录花了多长时间。然后时间长度将作为endtime变量显示在代码的最后一行。

![](img/e4c13757d4e90165bf028d9da386af01_56_3.png)

### 步骤 7

这意味着你将能够显示当前时间或某事发生的时间，例如用户输入他们的名字。在编辑器中尝试此代码：

```python
import time
name=input("Enter login name: ")
print("Welcome", name, "\\d")
print("User:", name, "logged in at", time.strftime("%H:%M"))
```

尝试进一步扩展它以包括日期、月份、年份等等。

![](img/e4c13757d4e90165bf028d9da386af01_56_4.png)

### 步骤 10

Time模块可以做很多事情；其中一些也相当复杂，例如显示自1970年1月1日以来的秒数。如果你想深入了解Time模块，那么在Shell中输入：help(time)以显示Time模块的当前Python版本帮助文件。

![](img/e4c13757d4e90165bf028d9da386af01_56_5.png)

## 打开文件

在Python中，你可以在程序中读取文本文件和二进制文件。你也可以写入文件，这是我们接下来要探讨的内容。读取和写入文件使你能够从程序中输出和存储数据。

### 打开、读取和写入

在Python中，你创建一个文件对象，类似于创建变量，只是使用open()函数传入文件。文件通常分类为文本或二进制。

### 步骤 1

首先在系统的文本编辑器中输入一些文本。文本编辑器最好，而不是文字处理器，因为文字处理器包含背景格式和其他元素。在我们的示例中，我们有罗伯特·E·霍华德的诗《西米里安》。你需要将文件保存为poem.txt。

![](img/e4c13757d4e90165bf028d9da386af01_57_0.png)

### 步骤 3

如果你现在在Shell中输入poem，你将得到关于你刚刚要求打开的文本文件的一些信息。你现在可以使用poem变量来读取文件的内容：

```python
poem.read()
```

请注意，文本中的\n条目表示新行，就像你之前使用的那样。

![](img/e4c13757d4e90165bf028d9da386af01_57_1.png)

### 步骤 2

你使用open()函数将文件作为对象传入变量。你可以随意命名文件对象，但你需要告诉Python你要打开的文本文件的名称和位置：

```python
poem=open("/home/pi/Documents/Poem.txt")
```

![](img/e4c13757d4e90165bf028d9da386af01_57_2.png)

### 步骤 4

如果你第二次输入poem.read()，你会注意到文本已从文件中删除。你需要再次输入：poem=open("/home/pi/Documents/Poem.txt")来重新创建文件。但是这次，输入：

```python
print(poem.read())
```

这次，\n条目被新行和可读文本所取代。

![](img/e4c13757d4e90165bf028d9da386af01_57_3.png)

### 步骤 5

就像列表、元组、字典等等一样，你能够索引文本的单个字符。例如：

```python
poem.read(5)
```

显示前五个字符，而再次输入：

```python
poem.read(5)
```

将显示接下来的五个字符。输入(1)将一次显示一个字符。

![](img/e4c13757d4e90165bf028d9da386af01_58_0.png)

### 步骤 8

进一步扩展这一点，你可以使用readlines()获取文本的所有行并将它们存储为多个列表。这些可以存储为一个变量：

```python
poem=open("/home/pi/Documents/Poem.txt")
lines=poem.readlines()
lines[0]
lines[1]
lines[2]
```

![](img/e4c13757d4e90165bf028d9da386af01_58_1.png)

### 步骤 6

同样，你可以使用readline()函数一次显示一行文本。例如：

```python
poem=open("/home/pi/Documents/Poem.txt")
poem.readline()
```

将显示文本的第一行，而使用：

```python
poem.readline()
```

将再次显示下一行文本。

![](img/e4c13757d4e90165bf028d9da386af01_58_2.png)

### 步骤 9

你还可以使用for语句将文本行读回给我们：

```python
for lines in lines:
    print(lines)
```

由于这是Python，还有其他方法可以产生相同的输出：

```python
poem=open("/home/pi/Documents/Poem.txt")
for lines in poem:
    print(lines)
```

![](img/e4c13757d4e90165bf028d9da386af01_58_3.png)

### 步骤 7

你可能已经猜到，你可以将readline()函数传入变量，从而允许你在需要时再次调用它：

```python
poem=open("/home/pi/Documents/Poem.txt")
line=poem.readline()
line
```

![](img/e4c13757d4e90165bf028d9da386af01_58_4.png)

### 步骤 10

让我们想象一下，你想要一次打印一个字符，就像旧式点阵打印机一样。你可以使用Time模块结合你在这里学到的内容。尝试此代码：

```python
import time
poem=open("/home/pi/Documents/Poem.txt")
lines=poem.read()
for lines in lines:
    print(lines, end="")
    time.sleep(.15)
```

输出很有趣，并且可以轻松地融入到你自己的代码中。

![](img/e4c13757d4e90165bf028d9da386af01_58_5.png)

## 写入文件

在Python中读取外部文件的能力当然很方便，但写入文件更好。使用write()函数，你能够将程序的结果输出到文件中，然后可以将其read()回Python。

### 写入和关闭

write()函数比read()稍微复杂一些。除了文件名，你还必须包含一个访问模式，它决定相关文件是以读取模式还是写入模式打开。

### 步骤 1

首先打开IDLE并输入以下内容：

```python
t=open("/home/pi/Documents/text.txt","w")
```

将目标从/home/pi/Documents更改为你自己的系统。此代码将使用变量“t”以写入模式创建一个名为text.txt的文本文件。如果该位置没有该名称的文件，它将创建一个。如果已经存在，它将覆盖它，所以要小心。

![](img/e4c13757d4e90165bf028d9da386af01_59_0.png)

### 步骤 2

你现在可以使用write()函数向文本文件写入内容。这与read()的工作方式相反，是写入行而不是读取行。尝试此代码：

```python
t.write("You awake in a small, square room. A single table stands to one side, there is a locked door in front of you.")
```

请注意109。这是你输入的字符数。

![](img/e4c13757d4e90165bf028d9da386af01_59_1.png)

### 步骤 3

但是，实际的文本文件仍然是空白的（你可以通过打开它来检查）。这是因为你已经将文本行写入了文件对象，但尚未将其提交到文件本身。write()函数的一部分是你需要将更改提交到文件；你可以通过输入以下内容来完成：

```python
t.close()
```

![](img/e4c13757d4e90165bf028d9da386af01_59_2.png)

### 步骤 4

如果你现在用文本编辑器打开文本文件，你可以看到你创建的行已写入文件。这为我们提供了一些有趣的可能性的基础：也许是创建你自己的日志文件，甚至是冒险游戏的开端。

![](img/e4c13757d4e90165bf028d9da386af01_59_3.png)





### 步骤 5

要扩展此代码，可以使用 'a' 重新打开文件，以访问或追加模式打开。这会将任何文本添加到原始行末尾，而不是擦除文件并创建新文件。例如：

```
t=open("/home/pi/Documents/text.txt","a")
t.write("\n")
t.write(" You stand and survey your surroundings.
On top of the table is some meat, and a cup of
water.\n")
```

![](img/e4c13757d4e90165bf028d9da386af01_60_0.png)

### 步骤 8

您可以将变量传递到在 Python 中创建的文件。也许您想将圆周率 Pi 的值写入文件。您可以从 Math 模块调用 Pi，创建一个新文件，并将 Pi 的输出传入新文件：

```
import math
print("Value of Pi is: ",math.pi)
print("\nWriting to a file now...")
```

![](img/e4c13757d4e90165bf028d9da386af01_60_1.png)

### 步骤 6

您可以继续逐行扩展文本，每行末尾都加上换行符 (\n)。完成后，使用 t.close() 结束代码，并在文本编辑器中打开文件以查看结果：

```
t.write("The door is made of solid oak with iron strips. It's bolted from the outside, locking you in. You are a prisoner!\n")
t.close()
```

![](img/e4c13757d4e90165bf028d9da386af01_60_2.png)

### 步骤 9

现在让我们创建一个名为 pi 的变量，并将其赋值为圆周率 Pi：

```
pi=math.pi
```

您还需要创建一个新文件来写入 Pi：

```
t=open("/home/pi/Documents/pi.txt","w")
```

请记得将文件位置更改为您自己的系统设置。

![](img/e4c13757d4e90165bf028d9da386af01_60_3.png)

### 步骤 7

使用 open() 函数时，需要考虑多种文件访问类型。每种类型都取决于文件的访问方式，甚至光标的位置。例如，r+ 以读写方式打开文件，并将光标放在文件开头。

![](img/e4c13757d4e90165bf028d9da386af01_60_4.png)

### 步骤 10

最后，您可以使用字符串格式化来调用变量并将其写入文件，然后提交更改并关闭文件：

```
t.write("Value of Pi is: {}".format(pi))
t.close()
```

从结果可以看出，您可以将任何变量传递到文件中。

![](img/e4c13757d4e90165bf028d9da386af01_60_5.png)

## 异常

编码时，您自然会遇到一些无法控制的问题。假设您要求用户除以两个数字，而他们试图除以零。这会创建一个错误并中断您的代码。

### 异常对象

与其停止代码的执行流程，不如说 Python 包含用于处理代码中意外错误的异常对象。您可以通过创建可能发生异常的条件来应对错误。

### 步骤 1

您可以通过尝试将一个数字除以零来轻松创建异常错误。这将报告 ZeroDivisionError: Division by zero 消息，如屏幕截图所示。ZeroDivisionError 部分是异常类，此类有很多。

![](img/e4c13757d4e90165bf028d9da386af01_61_0.png)

### 步骤 3

您可以使用 raise 异常函数在 Python 中创建自己的错误处理代码。假设您的代码让您在宇宙中 warp 跳跃，但过多的 warp 跳跃会导致 warp 核心破裂。为了防止游戏因 warp 核心超新星爆炸而退出，您可以创建自定义异常：

```
raise Exception("warp core breach")
```

![](img/e4c13757d4e90165bf028d9da386af01_61_1.png)

### 步骤 2

大多数异常在 Python 遇到代码中固有错误时会自动引发。但是，您可以创建自己的异常，这些异常旨在包含潜在错误并对其做出反应，而不是让代码失败。

![](img/e4c13757d4e90165bf028d9da386af01_61_2.png)

### 步骤 4

要捕获代码中的任何错误，可以将潜在错误包含在 try: 块中。该块由 try、except、else 组成，代码保存在 try: 中，如果发生异常则执行某些操作，否则执行其他操作。

![](img/e4c13757d4e90165bf028d9da386af01_61_3.png)

### 步骤 5

例如，使用除以零错误。您可以创建一个异常，使代码能够处理错误，而不会因为问题而导致 Python 退出：

```python
try:
    a=int(input("Enter the first number: "))
    b=int(input("Enter the second number: "))
    print(a/b)
except ZeroDivisionError:
    print("You have tried to divide by zero!")
else:
    print("You didn't divide by zero. Well done!")
```

![](img/e4c13757d4e90165bf028d9da386af01_62_0.png)

### 步骤 8

当然，您可以通过将 "r" 只读实例更改为 "w" 写入实例来快速修复问题。如您已知，这将创建文件并写入内容，然后将更改提交到文件。最终结果将报告一组不同的情况，在此例中，即代码成功执行。

![](img/e4c13757d4e90165bf028d9da386af01_62_1.png)

### 步骤 6

您可以使用异常来处理各种有用的任务。沿用我们之前教程中的示例，假设您想打开文件并向其中写入内容：

```python
try:
    txt = open("/home/pi/Documents/textfile.txt", "r")
    txt.write("This is a test. Normal service will shortly resume!")
except IOError:
    print ("Error: unable to write the file. Check permissions")
else:
    print ("Content written to file successfully. Have a nice day.")
    txt.close()
```

![](img/e4c13757d4e90165bf028d9da386af01_62_2.png)

### 步骤 9

您也可以使用 finally: 块，其工作方式类似，但不能与 else 一起使用。沿用步骤 6 中的示例：

```python
try:
    txt = open("/home/pi/Documents/textfile.txt", "r")
    try:
        txt.write("This is a test. Normal service will shortly resume!")
    finally:
        print ("Content written to file successfully. Have a nice day.")
        txt.close()
except IOError:
    print ("Error: unable to write the file. Check permissions")
```

![](img/e4c13757d4e90165bf028d9da386af01_62_3.png)

### 步骤 7

显然，这行不通，因为文件 textfile.txt 是以只读方式打开的（即 "r" 部分）。因此，在这种情况下，Python 不会告诉您做错了什么，而是您使用 IOError 类创建了一个异常，告知用户权限不正确。

![](img/e4c13757d4e90165bf028d9da386af01_62_4.png)

### 步骤 10

与之前一样，由于您使用了 "r" 只读权限，将会发生错误。如果将其更改为 "w"，则代码将在不在 IDLE Shell 中显示错误的情况下执行。不用说，第一次就将异常代码写对可能有点棘手。不过，多加练习，您就会掌握诀窍。

![](img/e4c13757d4e90165bf028d9da386af01_62_5.png)

## Python 图形

无论是作为游戏还是程序，在屏幕上处理文本都很棒，但总会有一段时间，加入一些图形表示也并非坏事。Python 3 有多种方式可以包含图形，而且功能出乎意料地强大。

### 图形化

您可以绘制简单的图形、线条、正方形等等，也可以使用众多可用的 Python 模块之一，来呈现一些壮观的效果。

### 步骤 1

学习 Python 图形的最佳图形模块之一是 Turtle。顾名思义，Turtle 模块基于许多学校使用的海龟机器人，这些机器人可以被编程在地板上的一张大纸上绘制图案。Turtle 模块可以通过 `import turtle` 导入。

![](img/e4c13757d4e90165bf028d9da386af01_63_0.png)

### 步骤 3

命令 turtle.circle(50) 用于在屏幕上绘制圆，其中 50 是大小。如果您愿意，可以尝试不同的大小，例如 100、150 及更大；您可以通过输入 `turtle.circle(50, 180)` 来绘制弧，其中大小为 50，但您告诉 Python 只绘制圆的 180°。

![](img/e4c13757d4e90165bf028d9da386af01_63_1.png)

### 步骤 2

让我们先绘制一个简单的圆。新建文件，然后输入以下代码：

```python
import turtle
turtle.circle(50)
turtle.getscreen()._root.mainloop()
```

与往常一样，按 F5 保存代码并执行。现在将打开一个新窗口，'Turtle' 将绘制一个圆。

![](img/e4c13757d4e90165bf028d9da386af01_63_2.png)

### 步骤 4

圆代码的最后一部分告诉 Python 保持绘图窗口打开，以便用户可以单击关闭它。现在，让我们制作一个正方形：

```python
import turtle
print("Drawing a square...")
for t in range(4):
    turtle.forward(100)
    turtle.left(90)
turtle.getscreen()._root.mainloop()
```

您可以看到，我们插入了一个循环来绘制正方形的边。

![](img/e4c13757d4e90165bf028d9da386af01_63_3.png)





### STEP 5

你可以在方块代码中添加新行来增加一些颜色：

```
turtle.color("Red")
```

然后你甚至可以通过输入以下命令将角色更改为实际的海龟：

```
turtle.shape("turtle")
```

你还可以使用命令 `turtle.begin_fill()` 和 `turtle.end_fill()` 来用所选颜色填充方块；本例中为红色轮廓，黄色填充。

![](img/e4c13757d4e90165bf028d9da386af01_64_0.png)

### STEP 6

你可以看到，Turtle 模块可以绘制出相当不错的形状，并且随着你开始掌握其工作原理，会变得稍微复杂一些。输入此示例：

```
from turtle import *
color('red', 'yellow')
begin_fill()
while True:
    forward(200)
    left(170)
    if abs(pos()) < 1:
        break
end_fill()
done()
```

这是一种不同的方法，但非常有效。

![](img/e4c13757d4e90165bf028d9da386af01_64_1.png)

### STEP 7

显示图形的另一种方法是使用 Pygame 模块。Pygame 有多种方式可以帮助你将图形输出到屏幕，但目前让我们看看如何显示预定义图像。首先打开浏览器并找到一张图像，然后将其保存到保存 Python 代码的文件夹中。

![](img/e4c13757d4e90165bf028d9da386af01_64_2.png)

### STEP 8

现在让我们通过导入 Pygame 模块来获取代码：

```
import pygame
pygame.init()
img = pygame.image.load("RPi.png")
white = (255, 255, 255)
w = 900
h = 450
screen = pygame.display.set_mode((w, h))
screen.fill((white))
screen.blit(img,(0,0))
pygame.display.flip()
while True:
    for event in pygame.event.get():
        if event.type == pygame.QUIT:
            pygame.quit()
```

### STEP 9

在上一步中，你导入了 pygame，启动了 pygame 引擎，并要求其导入我们保存的树莓派徽标图像，保存为 RPi.png。接下来，你定义了用于显示图像的窗口背景颜色和窗口大小（根据实际图像尺寸）。最后，你有一个用于关闭窗口的循环。

```
w = 900
h = 450
screen = pygame.display.set_mode((w, h))
screen.fill((white))
screen.blit(img,(0,0))
pygame.display.flip()
while True:
    for event in pygame.event.get():
        if event.type == pygame.QUIT:
            pygame.quit()
```

### STEP 10

按 F5 保存并执行代码，你的图像将在新窗口中显示。随意尝试颜色、大小等，并花时间查看 Pygame 模块中的众多函数。

![](img/e4c13757d4e90165bf028d9da386af01_64_3.png)

## Using Modules

> 优秀的代码简短、简单且对称；挑战在于找出如何做到这一点。
> – Sean Parent（开发者兼作者）

![](img/e4c13757d4e90165bf028d9da386af01_65_0.png)

Python 模块只是一个由 Python 创建的源文件，其中包含自定义类、函数和全局变量所需的唯一代码。你可以绑定和引用模块以扩展功能，然后创建更加精彩的 Python 程序。想看看如何更好地使用这些模块为你的代码增添一些额外内容吗？那么请继续阅读，了解它们如何用于打造精彩代码。

- 68 日历模块
- 70 使用 Math 模块
- 72 OS 模块
- 74 随机模块
- 76 Tkinter 模块
- 78 Pygame 模块
- 82 基础动画
- 84 创建你自己的模块

## Calendar Module

除了 Time 模块之外，Calendar 模块在代码中执行时可以产生一些有趣的结果。它远不止是以类似 Time 模块的格式显示日期，你实际上可以调用日历类型的显示。

### WORKING WITH DATES

Calendar 模块内置于 Python 3 中。但是，如果出于某种原因它未安装，你可以作为 Windows 管理员使用 `pip install calendar` 添加它，或者为 Linux 和 macOS 使用 `sudo pip install calendar`。

### STEP 1

启动 Python 3 并输入：`import calendar` 以调用模块及其固有函数。一旦加载到内存中，首先输入：

```python
sep=calendar.TextCalendar(calendar.SUNDAY)
sep.prmonth(2019, 9)
```

![](img/e4c13757d4e90165bf028d9da386af01_67_0.png)

### STEP 3

在 Calendar 模块中有许多函数在你编写自己的代码时可能会引起你的兴趣。例如，你可以显示两个特定年份之间的闰年数量：

```python
leaps=calendar.leapdays(1900, 2019)
print(leaps)
```

结果是 29，从 1904 年开始算起。

![](img/e4c13757d4e90165bf028d9da386af01_67_1.png)

### STEP 2

你可以看到，2019 年 9 月的日期以日历形式显示。当然，你可以将第二行中的 2019, 9 更改为任何你想要的年份和月份，例如生日（1973, 6）。第一行将 TextCalendar 配置为从周日开始一周；如果你更喜欢，可以选择周一。

![](img/e4c13757d4e90165bf028d9da386af01_67_2.png)

### STEP 4

你甚至可以将该特定示例改编成一段可运行的、用户交互式的 Python 代码：

```python
import calendar
print(">>>>>>>>Leap Year Calculator<<<<<<<<\n")
y1=int(input("Enter the first year: "))
y2=int(input("Enter the second year: "))
leaps=calendar.leapdays(y1, y2)
print("Number of leap years between", y1, "and", y2, "is:", leaps)
```

![](img/e4c13757d4e90165bf028d9da386af01_67_3.png)

### STEP 5

你还可以创建一个程序，显示给定年份中的所有天、周和月：

```
import calendar
year=int(input("Enter the year to display: "))
print(calendar.prcal(year))
```

我们确信你会同意，这是一段非常实用的代码。

![](img/e4c13757d4e90165bf028d9da386af01_68_0.png)

### STEP 6

有趣的是，我们还可以使用简单的 `for` 循环列出一个月中的天数：

```
import calendar
cal=calendar.TextCalendar(calendar.SUNDAY)
for i in cal.itermonthdays(2019, 6):
    print(i)
```

![](img/e4c13757d4e90165bf028d9da386af01_68_1.png)

### STEP 7

你可以看到，起初代码产生了一些零。这是由于一周的起始日（本例中为周日）加上上个月的重叠天数所致。这意味着天数计数将从 2019 年 6 月 1 日星期六开始，总共 30 天，正如输出正确显示的那样。

![](img/e4c13757d4e90165bf028d9da386af01_68_2.png)

### STEP 8

你还可以打印单独的月份或星期几：

```
import calendar
for name in calendar.month_name:
    print(name)
```

```
import calendar
for name in calendar.day_name:
    print(name)
```

![](img/e4c13757d4e90165bf028d9da386af01_68_3.png)

### STEP 9

Calendar 模块还允许我们以 HTML 编写函数，以便你可以在网站上显示它。让我们先创建一个新文件：

```
import calendar
cal=open("/home/pi/Documents/cal.html", "w")
c=calendar.HTMLCalendar(calendar.SUNDAY)
cal.write(c.formatmonth(2019, 1))
cal.close()
```

此代码将创建一个名为 cal 的 HTML 文件，用浏览器打开它，它将显示 2019 年 1 月的日历。

![](img/e4c13757d4e90165bf028d9da386af01_68_4.png)

### STEP 10

当然，你可以修改它以将给定年份显示为网页日历：

```
import calendar
year=int(input("Enter the year to display as a webpage: "))
cal = open("/home/pi/Documents/cal.html", "w")
cal.write(calendar.HTMLCalendar(calendar.MONDAY).formatyear(year))
cal.close()
```

此代码要求用户输入一个年份，然后创建必要的网页。请记住更改你的文件目标路径。

![](img/e4c13757d4e90165bf028d9da386af01_68_5.png)

## Using the Math Module

你将遇到的更常用模块之一是 Math 模块。如前所述，数学是编程的支柱，Math 模块在你的代码中有着数量惊人的用途。

### E = MC²

Math 模块提供了大量数学函数的访问权限，从简单地显示 Pi 的值，到帮助你创建复杂的 3D 形状。

### STEP 1

Math 模块内置于 Python 3 中；因此无需 PIP 安装。与其他模块一样，你可以通过在 Shell 中输入 `import math`，或作为编辑器中代码的一部分来导入模块的函数。

```python
import math
```

![](img/e4c13757d4e90165bf028d9da386af01_69_0.png)

### STEP 3

如你无疑已经知道，如果你知道模块中各个函数的名称，可以专门导入它们。例如，Floor 和 Ceil 函数分别将浮点数向下和向上取整：

```python
from math import floor, ceil
floor(1.2) # returns 1
ceil(1.2) # returns 2
```

![](img/e4c13757d4e90165bf028d9da386af01_69_1.png)

### STEP 2

导入 Math 模块将使你能够访问模块的代码。从那里，你可以通过使用 `math` 后跟要调用的函数名称来调用 Math 中的任何可用函数。例如，输入：

```python
math.sin(2)
```

这将显示 2 的正弦值。

![](img/e4c13757d4e90165bf028d9da386af01_69_2.png)

### STEP 4

在导入 Math 模块时，也可以像 Python 中提供的其他模块一样为其重命名。这通常可以节省时间，但不要忘记添加注释，以便查看你代码的其他人知道你做了什么：

```python
import math as m
m.trunc(123.45) # Truncate removes the fraction
```

![](img/e4c13757d4e90165bf028d9da386af01_69_3.png)





### STEP 5

虽然这并非常见做法，但可以从模块中导入函数并重命名。在本示例中，我们从 math 导入 floor 并将其重命名为 f。虽然在使用冗长代码时，此过程可能会很快变得令人困惑：

```python
from math import floor as f
f(1.2)
```

![](img/e4c13757d4e90165bf028d9da386af01_70_0.png)

### STEP 8

为了进一步提高精度，在涉及数字时，可以使用 exp 和 expm1 函数来计算精确值：

```python
from math import exp, expm1
exp(1e-5) - 1 # value accurate to 11 places
expm1(1e-5) # result accurate to full precision
```

![](img/e4c13757d4e90165bf028d9da386af01_70_1.png)

### STEP 6

导入 math 模块的所有函数可以通过输入以下内容完成：

```python
from math import *
```

虽然这当然很方便，但开发者社区通常不推荐这样做，因为它会占用不必要的资源，且不是高效的编码方式。不过，如果这对你有效，那么大可放心使用。

![](img/e4c13757d4e90165bf028d9da386af01_70_2.png)

### STEP 9

这种精度水平确实非常令人印象深刻，但大部分情况下相当小众。可能等于 2.71828 的两个值是 e 和 Pi，其中 e 是数值常数 2.71828。

```python
import math
print(math.e)
print(math.pi)
```

![](img/e4c13757d4e90165bf028d9da386af01_70_3.png)

### STEP 7

有趣的是，math 模块中的某些函数比其他函数更准确，或者更确切地说，旨在返回更准确的值。例如：

```python
sum([.1, .1, .1, .1, .1, .1, .1, .1, .1, .1])
```

将返回 0.999999999 的值。而：

```python
fsum([.1, .1, .1, .1, .1, .1, .1, .1, .1, .1])
```

返回 1.0 的值。

![](img/e4c13757d4e90165bf028d9da386af01_70_4.png)

### STEP 10

通过 math 模块可用的数学函数资源非常丰富，涵盖从因数到无穷、幂到三角函数以及角度转换因子到常数的所有内容。查看 https://docs.python.org/3/library/math.html# 以获取可用 math 模块函数列表。

![](img/e4c13757d4e90165bf028d9da386af01_70_5.png)

## OS 模块

OS 模块允许你直接与操作系统中内置的命令进行交互。命令因你运行的操作系统而异，因为有些适用于 Windows，而有些适用于 Linux 和 macOS。

### 进入系统

OS 模块的主要功能之一是能够列出、移动、创建、删除并以其他方式与系统上存储的文件进行交互，使其成为备份代码的理想模块。

- ### STEP 1
你可以使用一些简单的函数来启动 OS 模块，以查看它如何与 Python 运行的操作系统环境进行交互。如果你使用的是 Linux 或 Raspberry Pi，请尝试：

```python
import os
home=os.getcwd()
print(home)
```

![](img/e4c13757d4e90165bf028d9da386af01_71_0.png)

- ### STEP 3
Windows 的输出不同，因为那是由系统确定的 Python 当前工作目录；正如你所料，`os.getcwd()` 函数要求 Python 检索当前工作目录。Linux 用户将看到与 Raspberry Pi 类似的内容，macOS 用户也是如此。

![](img/e4c13757d4e90165bf028d9da386af01_71_1.png)

- ### STEP 2
打印变量 home 返回的结果是系统上当前用户的主文件夹。在我们的示例中，那是 /home/pi；它将根据你登录的用户名和使用的操作系统而有所不同。例如，Windows 10 将输出：C:\Program Files (x86)\Python36-32。

![](img/e4c13757d4e90165bf028d9da386af01_71_2.png)

- ### STEP 4
OS 模块的另一个有趣元素是它能够启动主机系统上安装的程序。例如，如果你想在 Python 程序中启动 Chromium 浏览器，可以使用以下命令：

```python
import os
browser=os.system("/usr/bin/chromium-browser")
```

![](img/e4c13757d4e90165bf028d9da386af01_71_3.png)

### STEP 5

`os.system()` 函数允许与外部程序交互；你甚至可以使用此方法调用之前的 Python 程序。显然，你需要知道完整路径和程序文件名才能成功运行。但是，你可以使用以下内容：

```python
import os
os.system('start chrome "https://www.youtube.com/feed/music"')
```

![](img/e4c13757d4e90165bf028d9da386af01_72_0.png)

### STEP 6

在步骤 5 的示例中，我们使用了 Windows 以展示所有平台。在这种情况下，我们打开了 YouTube 的音乐信息流页面，因此可以打开特定页面：

```python
import os
os.system('chromium-browser "http://bdmpublications.com/"')
```

![](img/e4c13757d4e90165bf028d9da386af01_72_1.png)

### STEP 7

请注意上一步示例中单引号和双引号的使用。单引号包围了启动 Chromium 的命令，而双引号打开指定页面。你甚至可以使用变量在同一浏览器中调用多个选项卡：

```python
import os
a=("chromium-browser \"http://bdmpublications.com/\"")
b=("chromium-browser \"http://www.google.co.uk\"")
os.system(a + b)
```

![](img/e4c13757d4e90165bf028d9da386af01_72_2.png)

### STEP 8

操作目录（如果你愿意，也称为文件夹）的能力是 OS 模块的最佳功能之一。例如，要创建新目录，可以使用：

```python
import os
os.mkdir("NEW")
```

这将在当前工作目录中创建一个新目录，名称根据 mkdir 函数中的对象命名。

![](img/e4c13757d4e90165bf028d9da386af01_72_3.png)

### STEP 9

你还可以通过输入以下内容重命名已创建的任何目录：

```python
import os
os.rename("NEW", "OLD")
```

要删除它们：

```python
import os
os.rmdir("OLD")
```

![](img/e4c13757d4e90165bf028d9da386af01_72_4.png)

### STEP 10

另一个与 OS 配合使用的模块是 shutil。你可以将 shutil 模块与 OS 和 time 一起使用，创建带时间戳的备份目录，并将文件复制到其中：

```python
import os, shutil, time
root_src_dir = r'/home/pi/Documents'
root_dst_dir = '/home/pi/backup/' + time.asctime()
for src_dir, dirs, files in os.walk(root_src_dir):
    dst_dir = src_dir.replace(root_src_dir, root_dst_dir, 1)
    if not os.path.exists(dst_dir):
        os.makedirs(dst_dir)
    for file_ in files:
        src_file = os.path.join(src_dir, file_)
        dst_file = os.path.join(dst_dir, file_)
        if os.path.exists(dst_file):
            os.remove(dst_file)
        shutil.copy(src_file, dst_dir)
print(">>>>>>>>>Backup complete<<<<<<<<<")
```

![](img/e4c13757d4e90165bf028d9da386af01_72_5.png)

## Random 模块

random 模块是你在 Python 编程生涯中可能会多次遇到的模块之一；顾名思义，它旨在创建随机数字或字母。然而，它并非真正的随机，但足以满足大部分需求。

### 随机数字

random 模块中有许多函数，应用后可以创建一些有趣且非常有用的 Python 程序。

- ### STEP 1
与其他模块一样，在使用本教程中将要介绍的任何函数之前，你需要先导入 random。让我们先简单地打印一个 1 到 5 之间的随机数：

```python
import random
print(random.randint(0,5))
```

![](img/e4c13757d4e90165bf028d9da386af01_73_0.png)

- ### STEP 4
然而，random 模块不仅用于数字。你可以使用它从列表中随机选择一个条目，列表可以包含任何内容：

```python
import random
random.choice(["Conan", "Valeria", "Belit"])
```

这将随机显示我们冒险者的名字之一，这是文本冒险游戏的绝佳补充。

![](img/e4c13757d4e90165bf028d9da386af01_73_1.png)

- ### STEP 2
在我们的示例中，返回的数字是四。但是，多次输入 print 函数，它将显示给定数字集合（零到五）中的不同整数值。总体效果虽然是伪随机，但对于普通程序员在代码中使用来说已足够。

![](img/e4c13757d4e90165bf028d9da386af01_73_2.png)

- ### STEP 3
对于更大的数字集合，包括浮点值，你可以使用乘号扩展范围：

```python
import random
print(random.random() *100)
```

将显示 0 到 100 之间的浮点数，大约有十五位小数。

![](img/e4c13757d4e90165bf028d9da386af01_73_3.png)

- ### STEP 5
你可以通过让 random.choice() 从混合变量列表中选择，来进一步扩展前面的示例。例如：

```python
import random
lst=["David", 44, "BDM Publications", 3245.23, "Pi", True, 3.14, "Python"]
rnd=random.choice(lst)
print(rnd)
```

![](img/e4c13757d4e90165bf028d9da386af01_73_4.png)





### STEP 6

有趣的是，你还可以使用 Random 模块中的一个函数来打乱列表中的项目，从而为方程增加一点随机性：

```python
random.shuffle(lst)
print(lst)
```

这样，你可以在显示列表中的随机项目之前不断地打乱列表。

![](img/e4c13757d4e90165bf028d9da386af01_74_0.png)

### STEP 7

使用 shuffle，你可以创建一个完全随机的数字列表。例如，在给定范围内：

```python
import random
lst=[[] for i in range(20)]
random.shuffle(lst)
print(lst)
```

不断打乱列表，你每次都可以从 0 到 20 中获得不同的项目选择。

![](img/e4c13757d4e90165bf028d9da386af01_74_1.png)

### STEP 8

你还可以使用 start、stop、step 循环，从给定范围内按步长选择一个随机数：

```python
import random
for i in range(10):
    print(random.randrange(0, 200, 7))
```

结果会有所不同，但你大致了解它的工作原理。

![](img/e4c13757d4e90165bf028d9da386af01_74_2.png)

### STEP 9

让我们使用一段示例代码，模拟抛掷一枚虚拟硬币一万次，并统计它落在正面或反面的次数：

```python
import random
output={"Heads":0, "Tails":0}
coin=list(output.keys())
for i in range(10000):
    output[random.choice(coin)]+=1
print("Heads:", output["Heads"])
print("Tails:", output["Tails"])
```

![](img/e4c13757d4e90165bf028d9da386af01_74_3.png)

### STEP 10

这里有一段有趣的代码。使用包含 46 万个单词的文本文件，你可以从文件中随机抓取用户指定数量的单词（文本文件位于：www.github.com/dwyl/english-words）：

```python
import random
print(">>>>>>>>>Random Word Finder<<<<<<<<<")
print("\nUsing a 466K English word text file I can pick any words at random.\n")
wds=int(input("\nHow many words shall I choose? "))
with open("/home/pi/Downloads/words.txt", "rt") as f:
    words = f.readlines()
    words = [w.rstrip() for w in words]
print("-----------------------------------")
for w in random.sample(words, wds):
    print(w)
print("-----------------------------------")
```

![](img/e4c13757d4e90165bf028d9da386af01_74_4.png)

## Tkinter Module

虽然从命令行甚至 Shell 运行代码完全没问题，但 Python 的功能远不止于此。Tkinter 模块使程序员能够设置图形用户界面与用户交互，而且它出人意料地强大。

## GETTING GUI

Tkinter 易于使用，但你可以用它做更多的事情。让我们先看看它的工作原理，并写一些代码。很快你就会发现这个模块有多么强大。

### STEP 1

Tkinter 通常内置于 Python 3 中。但是，如果在输入 `import tkinter` 时可用，那么你需要从命令提示符使用 `pip install tkinter` 进行安装。我们可以开始以不同于之前的方式导入模块，以节省输入并一次性导入它们的所有内容：

```python
import tkinter as tk
from tkinter import *
```

![](img/e4c13757d4e90165bf028d9da386af01_75_0.png)

### STEP 3

理想的方法是将 `mainloop()` 添加到代码中以控制 Tkinter 事件循环，但我们很快就会讲到。你刚刚创建了一个 Tkinter 小部件，还有几个我们可以尝试：

```python
btn=Button()
btn.pack()
btn["text"]="Hello everyone!"
```

第一行专注于新创建的窗口。点击回到 Shell 并继续输入其他行。

![](img/e4c13757d4e90165bf028d9da386af01_75_1.png)

### STEP 2

不建议使用星号从模块导入所有内容，但通常不会造成任何伤害。让我们先创建一个基本的 GUI 窗口，输入：

```python
wind=Tk()
```

这将创建一个小型的基本窗口。此时除了点击角落的 X 关闭窗口外，别无他事。

![](img/e4c13757d4e90165bf028d9da386af01_75_2.png)

### STEP 4

你可以将上述内容合并到一个新文件中：

```python
import tkinter as tk
from tkinter import *
btn=Button()
btn.pack()
btn["text"]="Hello everyone!"
```

然后添加一些按钮交互：

```python
def click():
    print("You just clicked me!")
btn["command"]=click
```

![](img/e4c13757d4e90165bf028d9da386af01_75_3.png)

### STEP 5

保存并执行第 5 步的代码，将出现一个带有 "Hello everyone!" 的窗口。如果你点击 "Hello everyone!" 按钮，Shell 将输出文本 "You just clicked me!"。这很简单，但展示了只需几行代码就能实现什么。

![](img/e4c13757d4e90165bf028d9da386af01_76_0.png)

### STEP 6

你还可以在 Tkinter 窗口中同时显示文本和图像。但是，仅支持 GIF、PGM 或 PPM 格式。所以在使用代码之前，请找到一张图像并将其转换。下面是一个使用 BDM 出版社标志的示例：

```python
from tkinter import *
root = Tk()
logo = PhotoImage(file="/home/pi/Downloads/BDM_logo.gif")
w1 = Label(root, root.title("BDM Publications"), image=logo).pack(side="right")
content = """ From its humble beginnings in 2004,
the BDM brand quickly grew from a single publication
produced by a team of just two to one of the biggest
names in global bookazine publishing, for two simple
reasons. Our passion and commitment to deliver the
very best product each and every volume. While
the company has grown with a portfolio of over 250
publications delivered by our international staff,
the foundation that it has been built upon remains
the same, which is why we believe BDM isn't just
the first choice it's the only choice for the smart
consumer. """
w2 = Label(root,
justify=LEFT,
padx = 10,
text=content).pack(side="left")
root.mainloop()
```

### STEP 7

之前的代码相当冗长，主要是因为 content 变量中包含了公司网站 BDM 关于页面的一部分。你显然可以更改 content、root.title 和 图像以满足你的需求。

![](img/e4c13757d4e90165bf028d9da386af01_76_1.png)

### STEP 8

你也可以创建单选按钮。试试：

```python
from tkinter import *
root = Tk()
v = IntVar()
Label(root, root.title("Options"), text="""Choose
a preferred language:""",
justify = LEFT, padx = 20).pack()
Radiobutton(root,
text="Python",
padx = 20,
variable=v,
value=1).pack(anchor=W)
Radiobutton(root,
text="C++",
padx = 20,
variable=v,
value=2).pack(anchor=W)
mainloop()
```

### STEP 9

你还可以创建复选框，并配合按钮向 Shell 输出：

```python
from tkinter import *
root = Tk()
def var_states():
    print("Warrior: %d,\nMage: %d" % (var1.get(),
    var2.get()))
Label(root, root.title("Adventure Game"),
text=">>>>>>>>>Your adventure role<<<<<<<<<").
grid(row=0, sticky=N)
var1 = IntVar()
Checkbutton(root, text="Warrior", variable=var1).
grid(row=1, sticky=W)
var2 = IntVar()
Checkbutton(root, text="Mage", variable=var2).
grid(row=2, sticky=W)
Button(root, text='Quit', command=root.destroy).
grid(row=3, sticky=W, pady=4)
Button(root, text='Show', command=var_states).
grid(row=3, sticky=E, pady=4)
mainloop()
```

### STEP 10

第 9 步的代码向 Tkinter 引入了一些新的几何元素。请注意 sticky=N、E 和 W 参数。这些参数描述了复选框和按钮的位置（北、东、南、西）。row 参数将它们放在不同的行上。试着玩一玩，看看会得到什么结果。

![](img/e4c13757d4e90165bf028d9da386af01_76_2.png)

## Pygame Module

我们已经简要了解了 Pygame 模块，但还有很多东西需要探索。Pygame 是为了帮助 Python 程序员创建图形或文本游戏而开发的。

### PYGAMING

Pygame 不是 Python 的内置模块，但使用树莓派的人已经安装了它。其他人需要从命令提示符使用 `pip install pygame` 进行安装。

### STEP 1

自然，在能够使用 Pygame 模块之前，你需要先将其加载到内存中。完成后，Pygame 要求用户在使用任何函数之前先对其进行初始化：

```python
import pygame
pygame.init()
```

![](img/e4c13757d4e90165bf028d9da386af01_77_0.png)

### STEP 2

让我们创建一个简单的游戏就绪窗口，并为其设置标题：

```python
gamewindow=pygame.display.set_mode((800,600))
pygame.display.set_caption("Adventure Game")
```

你可以看到，在输入第一行后，你需要点击回到 IDE Shell 以继续输入代码；此外，你可以将窗口标题更改为任何你喜欢的内容。

![](img/e4c13757d4e90165bf028d9da386af01_77_1.png)

### STEP 3

不幸的是，你无法在不关闭 Python IDLE Shell 的情况下关闭新创建的 Pygame 窗口，这不太实用。出于这个原因，你需要在编辑器（新建 > 文件）中工作，并创建一个 True/False while 循环：

```python
import pygame
from pygame.locals import *
pygame.init()
gamewindow=pygame.display.set_mode((800,600))
pygame.display.set_caption("Adventure Game")
running=True
while running:
    for event in pygame.event.get():
        if event.type==QUIT:
            running=False
            pygame.quit()
```

![](img/e4c13757d4e90165bf028d9da386af01_77_2.png)




### STEP 4

如果 Pygame 窗口仍然无法关闭，请不要担心，这只是 IDLE（由 Tkinter 编写）与 Pygame 模块之间的差异。如果通过命令行运行代码，它可以完美关闭。

![](img/e4c13757d4e90165bf028d9da386af01_78_0.png)

### STEP 5

现在你将对代码进行一些调整，在 while 循环中运行主 Pygame 代码；这样会使代码更整洁、更易于跟随。我们已下载要使用的图形，并需要为 pygame 设置一些参数：

```
import pygame
pygame.init()
running=True
while running:
    gamewindow=pygame.display.set_mode((800,600))
    pygame.display.set_caption("Adventure Game")
    black=(0,0,0)
    white=(255,255,255)
    img=pygame.image.load("/home/pi/Downloads/sprite1.png")
    def sprite(x,y):
        gamewindow.blit(img, (x,y))
    x=(800*0.45)
    y=(600*0.8)
    gamewindow.fill(white)
    sprite(x,y)
    pygame.display.update()
    for event in pygame.event.get():
        if event.type==pygame.QUIT:
            running=False
```

![](img/e4c13757d4e90165bf028d9da386af01_78_1.png)

### STEP 6

让我们快速浏览一下代码更改。我们定义了两种颜色，黑色和白色，以及它们各自的 RGB 颜色值。接下来，我们加载了名为 sprite1.png 的下载图像，并将其分配给变量 img；还定义了一个 sprite 函数，Blit 函数将允许我们最终移动图像。

```
import pygame
from pygame.locals import *
pygame.init()
running=True
while running:
    gamewindow=pygame.display.set_mode((800,600))
    pygame.display.set_caption("Adventure Game")
    black=(0,0,0)
    white=(255,255,255)
    img=pygame.image.load("/home/pi/Downloads/sprite1.png")
    def sprite(x,y):
        gamewindow.blit(img, (x,y))
    x=(800*0.45)
    y=(600*0.8)
    gamewindow.fill(white)
    sprite(x,y)
    pygame.display.update()
    for event in pygame.event.get():
        if event.type==QUIT:
            running=False
pygame.quit()
```

### STEP 7

现在我们可以再次更改代码，这次在 while 循环中包含一个移动选项，并添加移动屏幕上 sprite 所需的变量：

```
import pygame
from pygame.locals import *
pygame.init()

running=True

gamewindow=pygame.display.set_mode((800,600))
pygame.display.set_caption("Adventure Game")
black=(0,0,0)
white=(255,255,255)
img=pygame.image.load("/home/pi/Downloads/sprite1.png")

def sprite(x,y):
    gamewindow.blit(img, (x,y))

x=(800*0.45)
y=(600*0.8)
xchange=0
imgspeed=0
while running:
    for event in pygame.event.get():
        if event.type==QUIT:
            running=False

        if event.type == pygame.KEYDOWN:
            if event.key==pygame.K_LEFT:
                xchange=-5
            elif event.key==pygame.K_RIGHT:
                xchange=5
        if event.type==pygame.KEYUP:
            if event.key==pygame.K_LEFT or event.key==pygame.K_RIGHT:
                xchange=0

    x += xchange

    gamewindow.fill(white)
    sprite(x,y)
    pygame.display.update()

pygame.quit()
```

![](img/e4c13757d4e90165bf028d9da386af01_79_0.png)

### STEP 8

复制代码，并使用键盘上的左右箭头键，你可以将 sprite 移动到屏幕底部。现在，看起来你正在制作一款经典街机 2D 横向卷轴游戏的雏形。

```
import pygame
from pygame.locals import *
pygame.init()

running=True

gamewindow=pygame.display.set_mode((800,600))
pygame.display.set_caption("Adventure Game")
black=(0,0,0)
white=(255,255,255)
img=pygame.image.load("/home/pi/Downloads/sprite1.png")

def sprite(x,y):
    gamewindow.blit(img, (x,y))

x=(800*0.45)
y=(600*0.8)
xchange=0
imgspeed=0
while running:
    for event in pygame.event.get():
        if event.type==QUIT:
            running=False

        if event.type == pygame.KEYDOWN:
            if event.key==pygame.K_LEFT:
                xchange=-5
            elif event.key==pygame.K_RIGHT:
                xchange=5
        if event.type==pygame.KEYUP:
            if event.key==pygame.K_LEFT or event.key==pygame.K_RIGHT:
                xchange=0

    x += xchange

    gamewindow.fill(white)
    sprite(x,y)
    pygame.display.update()

pygame.quit()
```

### STEP 9

现在你可以实现一些添加并利用一些之前的教程代码。新元素是 Subprocess 模块，其中一个函数允许我们从一个 Python 脚本中启动另一个脚本；我们将创建一个名为 pygamext.py 的新文件：

- pygame.display.flip()
- clock.tick(60)
- continue
- break
- pygame.quit()

```
import pygame
import time
import subprocess
pygame.init()
screen = pygame.display.set_mode((800, 250))
clock = pygame.time.Clock()
font = pygame.font.Font(None, 25)
pygame.time.set_timer(pygame.USEREVENT, 200)
def text_generator(text):
    tmp = ''
    for letter in text:
        tmp += letter
        if letter != ' ':
            yield tmp
class DynamicText(object):
    def __init__(self, font, text, pos, autoreset=False):
        self.done = False
        self.font = font
        self.text = text
        self.gen = text_generator(self.text)
        self.pos = pos
        self.autoreset = autoreset
        self.update()
    def reset(self):
        self._gen = text_generator(self.text)
        self.done = False
        self.update()
    def update(self):
        if not self.done:
            try: self.rendered = self.font.render(next(self._gen), True, (0, 128, 0))
            except StopIteration:
                self.done = True
                time.sleep(10)
                subprocess.Popen("python3 /home/pi/Documents/Python\\ Code/pygame1.py 1", shell=True)
    def draw(self, screen):
        screen.blit(self.rendered, self.pos)
text=("A long time ago, a barbarian strode from the frozen north. Sword in hand...")
message = DynamicText(font, text, (65, 120), autoreset=True)
while True:
    for event in pygame.event.get():
        if event.type == pygame.QUIT: break
        if event.type == pygame.USEREVENT: message.update()
    else:
        screen.fill(pygame.color.Color('black'))
        message.draw(screen)
```

![](img/e4c13757d4e90165bf028d9da386af01_80_0.png)

### STEP 10

运行此代码时，将显示一个又长又窄的 Pygame 窗口，介绍文本将向右滚动。暂停十秒后，它将启动主游戏 Python 脚本，你可以在其中移动战士 sprite。总体效果相当不错，但总有改进的空间。

![](img/e4c13757d4e90165bf028d9da386af01_80_1.png)

## Basic Animation

Python 的模块使创建形状、显示图形并相应地对其进行动画处理变得相对容易。然而，在代码中正确实现动画可能是一个棘手的元素。有多种不同的方法可以实现相同的最终结果，我们将在此展示其中一个示例。

## LIGHTS, CAMERA, ACTION

Tkinter 模块是学习在 Python 中进行动画的理想起点。当然，外面有更好的自定义模块，但 Tkinter 足够好用，可以让你掌握所需内容。

### STEP 1

让我们制作一个弹跳球动画。首先，我们需要创建一个画布（窗口）和要动画化的球：

```
from tkinter import *
import time

gui = Tk()
gui.geometry("800x600")
gui.title("Pi Animation")
canvas = Canvas(gui,
width=800,height=600,bg='white')
canvas.pack()

ball1 = canvas.create_oval(5,5,60,60, fill='red')
gui.mainloop()
```

### STEP 2

保存并运行代码。你将看到一个空白窗口出现，窗口左上角有一个红色的球。虽然这很棒，但它并不十分生动。

让我们添加以下代码：

```
a = 5
b = 5

for x in range(0,100):
    canvas.move(ball1,a,b)
    gui.update()
    time.sleep(.01)
```

![](img/e4c13757d4e90165bf028d9da386af01_81_0.png)

### STEP 3

将新代码插入 ball1 = canvas.create_oval(5,5,60,60, fill='red') 行和 gui.mainloop() 行之间。保存并运行。你现在将看到球从动画窗口的左上角移动到右下角。你可以通过修改 time.sleep(.01) 行来改变球穿过窗口的速度。尝试 (.05)。

![](img/e4c13757d4e90165bf028d9da386af01_81_1.png)

### STEP 4

canvas.move(ball1,a,b) 行是将球从一个角移动到另一个角的部分；显然 a 和 b 都等于 5。我们已经可以稍微更改一些东西，例如球的大小和颜色，使用行：ball1 = canvas.create_oval(5,5,60,60, fill='red')，并且可以将 a 和 b 的值更改为其他值。

```
ball1 = canvas.create_oval(7,7,60,60, fill='red')
a = 8
b = 3

for x in range(0,100):
    canvas.move(ball1,a,b)
    gui.update()
    time.sleep(.05)
```


### 步骤 5

让我们看看能否让球在窗口中弹跳，直到你关闭程序。

```
xa = 5
ya = 10
while True:
    canvas.move(ball1,xa,ya)
    pos=canvas.coords(ball1)
    if pos[3] >=600 or pos[1] <=0:
        ya = -ya
    if pos[2] >=800 or pos[0] <=0:
        xa = -xa
    gui.update()
    time.sleep(.025)
```

### 步骤 6

删除你在第 2 步中输入的代码，并将第 5 步中的代码插入到其位置；同样，位于 ball1 = canvas.create_oval(5,5,60,60, fill='red') 和 gui.mainloop() 行之间。保存代码并正常运行。如果你输入的代码正确，则会看到红球在窗口边缘弹跳，直到你关闭程序。

### 步骤 7

弹跳动画在 While True 循环中进行。首先，在循环之前我们有 xa 和 ya 的值，分别为 5 和 10。pos=canvas.coords(ball1) 行获取球在窗口中的位置值。当它到达窗口的边界（800 或 600）时，会将值设为负数；从而在屏幕上移动球。

![](img/e4c13757d4e90165bf028d9da386af01_82_0.png)

### 步骤 8

然而，Pygame 是一个用于制作高级动画的更好模块。首先，创建一个新文件并输入：

```
import pygame
from random import randrange
MAX_STARS = 250
STAR_SPEED = 2
def init_stars(screen):
    """ Create the starfield """
    global stars
    stars = []
    for i in range(MAX_STARS):
        # A star is represented as a list with this format: [X,Y]
        star = [randrange(0,screen.get_width() - 1),
                randrange(0,screen.get_height() - 1)]
        stars.append(star)
def move_and_draw_stars(screen):
    """ Move and draw the stars """
    global stars
    for star in stars:
        star[1] += STAR_SPEED
        if star[1] >= screen.get_height():
            star[1] = 0
            star[0] = randrange(0,639)
        screen.set_at(star,(255,255,255))
```

### 步骤 9

现在添加以下内容：

```
def main():
     pygame.init()
     screen = pygame.display.set_mode((640,480))
     pygame.display.set_caption("Starfield Simulation")
     clock = pygame.time.Clock()
     init_stars(screen)
     while True:
         # Lock the framerate at 50 FPS
         clock.tick(50)
         # Handle events
         for event in pygame.event.get():
             if event.type == pygame.QUIT:
                 return
         screen.fill((0,0,0))
         move_and_draw_stars(screen)
         pygame.display.flip()
if __name__ == "__main__":
     main()
```

![](img/e4c13757d4e90165bf028d9da386af01_82_1.png)

### 步骤 10

保存并运行代码。你会同意，模拟的星空代码看起来非常出色。想象一下，这可能是某个游戏代码的开端，甚至是演示文稿的开始？使用 Pygame 和 Tkinter 的组合，你的 Python 动画将看起来非常精彩。

![](img/e4c13757d4e90165bf028d9da386af01_82_2.png)

## 创建你自己的模块

如果将大型程序拆分为较小的部分，并按需导入所需部分作为模块，则大型程序会更易于管理。学习如何构建自己的模块也能更容易地理解它们的工作原理。

### 构建模块

模块是包含代码的 Python 文件，使用 .py 扩展名保存。然后使用熟悉的 import 命令将它们导入 Python。

### 步骤 1

让我们先创建一组基本数学函数。将数字乘以 2、3，或者对数字进行平方或乘幂（power）。在 IDLE 中创建一个新文件并输入：

```
def timestwo(x):
    return x * 2
def timesthree(x):
    return x * 3
def square(x):
    return x * x
def power(x,y):
    return x ** y
```

![](img/e4c13757d4e90165bf028d9da386af01_83_0.png)

### 步骤 2

在上述代码下方，输入用于调用代码的函数：

```
print (timestwo(2))
print (timesthree(3))
print (square(4))
print (power(5,3))
```

将程序另存为 basic_math.py 并执行它以获取结果。

![](img/e4c13757d4e90165bf028d9da386af01_83_1.png)

### 步骤 3

现在，你将把函数定义从程序中移出到一个单独的文件中。选中函数定义，然后选择“编辑” > “剪切”。选择“文件” > “新文件”，并在新窗口中使用“编辑” > “粘贴”。现在你有两个单独的文件，一个包含函数定义，另一个包含函数调用。

![](img/e4c13757d4e90165bf028d9da386af01_83_2.png)

### 步骤 4

如果你现在再次尝试执行 basic_math.py 代码，将显示错误“NameError: name 'timestwo' is not defined”。这是因为代码不再能访问函数定义。

![](img/e4c13757d4e90165bf028d9da386af01_83_3.png)

### 步骤 5

返回到包含函数定义的新建窗口，然后单击“文件” > “另存为”。将此文件命名为 minimath.py，并将其保存到与原始 basic_math.py 程序相同的位置。现在关闭 minimath.py 窗口，使 basic_math.py 窗口保持打开。

![](img/e4c13757d4e90165bf028d9da386af01_83_4.png)

### 步骤 6

返回 basic_math.py 窗口：在代码顶部输入：

```
from minimath import *
```

这将把函数定义作为模块导入。按 F5 保存并执行程序以查看效果。

![](img/e4c13757d4e90165bf028d9da386af01_84_0.png)

### 步骤 7

现在你可以进一步使用代码来使程序更高级，充分利用新创建的模块。通过创建用户可选择的基本菜单来包含一些用户交互。

```
print("Select operation.\n")
print("1.Times by two")
print("2.Times by Three")
print("3.Square")
print("4.Power of")
choice = input("\nEnter choice (1/2/3/4):")
```

![](img/e4c13757d4e90165bf028d9da386af01_84_1.png)

### 步骤 8

现在我们可以添加用户输入，以获取代码将要处理的数字：

```
num1 = int(input("\nEnter number: "))
```

这将把用户输入的数字保存为变量 num1。

![](img/e4c13757d4e90165bf028d9da386af01_84_2.png)

### 步骤 9

最后，你现在可以创建一系列 if 语句来确定对数字执行什么操作，并利用新创建的函数定义：

```
if choice == '1':
    print(timestwo(num1))
elif choice == '2':
    print(timesthree(num1))
elif choice == '3':
    print(square(num1))
elif choice == '4':
    num2 = int(input("Enter second number: "))
    print(power(num1, num2))
else:
    print("Invalid input")
```

![](img/e4c13757d4e90165bf028d9da386af01_84_3.png)

### 步骤 10

请注意，对于最后一个可用选项“乘幂”，我们添加了第二个变量 num2。这会将第二个数字传递给名为 power 的函数定义。保存并执行程序以查看效果。

![](img/e4c13757d4e90165bf028d9da386af01_84_4.png)

## 什么是 AVAXHOME？

## AVAXHOME

最大的互联网门户，为你提供各种内容：全新书籍、热门电影、新鲜杂志、热门游戏、最新软件、最新音乐发行。

无限满足，低价一览
廉价持续访问热门媒体
保护你的下载免受“老大哥”监控
比种子追踪器更安全

18 年无缝运营，用户满意

- 所有语言
- 全新内容
- 一个网站

![](img/e4c13757d4e90165bf028d9da386af01_86_0.png)

AvaxHome - 你的终极之地

我们拥有满足你所有需求的一切。只需打开 https://avxlive.icu

# C++ 简介

![](img/e4c13757d4e90165bf028d9da386af01_87_0.png)

> 按代码行数衡量编程进度，就像按重量衡量飞机制造进度一样。
> - 比尔·盖茨（微软联合创始人）

![](img/e4c13757d4e90165bf028d9da386af01_88_0.png)

C++ 是一种出色的高级编程语言，广泛应用于多种技术中。从你喜爱的移动应用、主机和 PC 游戏，到整个操作系统，都是以 C++ 为核心，并配合一系列软件开发工具包和自定义库开发而成。

C++ 是你日常使用的大多数事物背后的驱动力，这使得它成为一种复杂且异常强大的语言，要掌握它并非易事。在本节中，我们将探讨如何在计算机上安装 C++ IDE 和编译器。

- 88 为什么选择 C++？
- 90 你需要的设备
- 92 如何在 Windows 上设置 C++
- 94 如何在 Mac 上设置 C++
- 96 如何在 Linux 上设置 C++
- 98 其他可安装的 C++ IDE





## 为什么选择 C++？

![](img/e4c13757d4e90165bf028d9da386af01_89_0.png)

C++ 是当今最流行的编程语言之一。该语言最初称为 C with Classes，于 1983 年更名为 C++。它是原始 C 语言的扩展，是一个通用的面向对象（OOP）环境。

### C 无处不在

由于该语言可能非常复杂，且功能强大、性能出色，C++ 常用于开发游戏、程序、设备驱动程序甚至整个操作系统。

追溯到 1979 年，家用计算黄金时代的开端，C++（或者更确切地说是 C with Classes）是丹麦计算机科学家 Bjarne Stroustrup 在撰写博士论文期间的心血之作。Stroustrup 的计划是进一步完善原始 C 语言，该语言自七十年代初以来在计算机实验室以及那些无法使用大型机和大型计算数据中心的普通人中广泛使用。

C++ 在 80 年代的开发者中证明很受欢迎，因为它是一个更容易上手的环境，更重要的是，它与原始 C 语言有 99% 的兼容性。这意味着它可以超越主流领域使用。

C++ 在数字世界中的影响深远。许多程序、应用程序、游戏甚至操作系统都是使用 C++ 编写的。例如，Adobe 的所有主要应用程序，如 Photoshop、InDesign 等，都是使用 C++ 开发的。你会发现，你用来上网冲浪的浏览器是用 C++ 编写的，Windows 10、Microsoft Office 以及 Google 搜索引擎的核心也是如此。Apple 的 macOS 大部分是用 C++ 编写的（根据功能不同，会混合一些其他语言），NASA、SpaceX 甚至 CERN 等机构都使用 C++ 来完成各种应用程序、程序、控制以及无数其他计算任务。

> C++ 代码比 Python 代码快得多。

```cpp
#include<iostream>
using namespace std;
void main()
{
char ch;
cout<<"Enter a character to check it is vowel or not";
cin>>ch;
switch(ch)
{
case 'a': case 'A':
cout<<ch<<" is a Vowel";
break;
case 'e': case 'E':
cout<<ch<<" is a Vowel";
break;
case 'i': case 'I':
cout<<ch<<" is a Vowel";
break;
case 'o': case 'O':
cout<<ch<<" is a Vowel";
break;
case 'u': case 'U':
cout<<ch<<" is a Vowel";
break;
}
```

> Microsoft 的 Visual Studio 是学习 C++ 的一个很棒的免费环境。

![](img/e4c13757d4e90165bf028d9da386af01_90_0.png)

C++ 也极其高效，在各方面表现都很好，并且是对核心 C 语言更易上手的扩展。相比于 Python、BASIC 等其他语言，这种更高的性能使其成为现代计算的理想开发环境，因此上述公司广泛使用它。

虽然 Python 是一门很棒的编程入门语言，但 C++ 让开发者进入了一个更广阔的编程世界。通过掌握 C++，你可能会发现自己正在为 Microsoft、Apple 等公司开发代码。通常，C++ 开发者的薪资高于某些其他语言的程序员，并且由于其通用性，C++ 程序员可以在不同工作和公司之间转换，而无需重新学习任何特定内容。不过，Python 是一门更容易入门的语言。如果你完全是编程新手，我们建议你从 Python 开始，花些时间掌握编程结构，以及通过编程解决问题的许多方法和途径。一旦你能轻松启动电脑，甚至双手被绑在背后也能写出 Python 程序，那么就可以转向 C++ 了。当然，没有什么能阻止你直接跳入 C++；如果你觉得自己有能力，那就大胆去做吧。

使用 C++ 和使用 Python 一样容易，你只需要一套合适的工具来与计算机进行 C++ 通信，就可以开始你的旅程了。C++ IDE 是免费的，即使是功能极其强大的 Microsoft Visual Studio 也可以免费下载和使用。你可以在任何操作系统上开始学习 C++，无论是 macOS、Linux、Windows 甚至移动平台。

就像 Python 一样，回答“为什么选择 C++”这个问题的答案是：因为它快速、高效，并且是你经常使用的大多数应用程序的开发语言。它是前沿技术，是一门值得掌握的绝佳语言。

> 事实上，你正在使用的操作系统就是用 C++ 编写的。

![](img/e4c13757d4e90165bf028d9da386af01_90_1.png)

## 你需要的设备

学习 C++ 不需要投入大量资金，也不需要拥有一整个计算机实验室。只要你有一台相当现代的计算机，其他一切都可以免费获得。

### C++ 环境搭建

由于大多数（如果不是全部）操作系统的核心都有 C++，因此无论你目前使用什么操作系统，都可以学习 C++ 编程。

![](img/e4c13757d4e90165bf028d9da386af01_91_0.png)

- ### 计算机

  除非你喜欢在纸上手写 C++ 代码（许多老牌程序员过去常这么做），否则计算机是必不可少的组件。PC 用户可以使用任何最近的 Linux 发行版或 Windows 操作系统，Mac 用户则使用最新的 macOS。

![](img/e4c13757d4e90165bf028d9da386af01_91_1.png)

- ### 集成开发环境（IDE）

  与 Python 一样，IDE 用于输入和执行你的 C++ 代码。许多 IDE 附带扩展和插件，有助于更好地工作或增加额外功能。通常，IDE 会根据所使用的核心操作系统提供增强功能，例如针对 Windows 10 进行了增强。

![](img/e4c13757d4e90165bf028d9da386af01_91_2.png)

- ### 编译器

  编译器是一个将 C++ 语言转换为计算机可理解的二进制代码的程序。虽然某些 IDE 自带编译器，但其他 IDE 则没有。Code::Blocks 是我们最喜欢的 IDE，它作为软件包的一部分附带了 C++ 编译器。稍后将详细介绍。

![](img/e4c13757d4e90165bf028d9da386af01_91_3.png)

- ### 文本编辑器

  有些程序员更喜欢使用文本编辑器来组装 C++ 代码，然后再通过编译器运行。基本上，你可以使用任何文本编辑器编写代码，只需将其保存为 .cpp 扩展名即可。不过，Notepad++ 是目前最好的代码文本编辑器之一。

![](img/e4c13757d4e90165bf028d9da386af01_91_4.png)

- ### 互联网接入

  虽然在未连接互联网的计算机上学习编程完全可能，但这极其困难。你需要安装相关软件、保持其更新、安装任何额外组件或扩展，并在编程时寻求帮助。所有这些都需要互联网接入。

- ### 时间和耐心

  是的，与 Python 一样，你需要投入大量时间来学习 C++ 编程。遗憾的是，除非你是天才，否则这不可能一夜之间，甚至一周之内就实现。一名优秀的 C++ 程序员花了多年时间磨练技艺，所以请保持耐心，从小事做起，不断学习。

## 操作系统特定需求

C++ 可以在任何操作系统上运行，但是，将所有必要组件集合在一起对新手来说可能令人困惑。以下是针对 C++ 的一些操作系统特定信息。

### LINUX

Linux 用户很幸运，因为他们的操作系统已经自带了编译器和文本编辑器。任何文本编辑器都允许你输入 C++ 代码，保存为 .cpp 扩展名后，使用 g++ 进行编译。

![](img/e4c13757d4e90165bf028d9da386af01_92_0.png)

### WINDOWS

如前所述，一个好的 IDE 是 Microsoft 的 Visual Studio。不过，更好的 IDE 和编译器是 Code::Blocks，它大约每年发布两次新版本，并定期保持更新。否则，Windows 用户可以在 Notepad++ 中输入代码，然后使用 MinGW 进行编译——Code::Blocks 使用的就是它。

![](img/e4c13757d4e90165bf028d9da386af01_92_1.png)

### 树莓派

树莓派的操作系统是 Raspbian，基于 Linux。因此，你可以使用文本编辑器编写代码，然后像在其他任何 Linux 发行版中一样使用 g++ 进行编译。

![](img/e4c13757d4e90165bf028d9da386af01_92_2.png)

### MAC

Mac 用户需要下载并安装 Xcode 才能本地编译 C++ 代码。macOS 的其他选项包括 Netbeans、Eclipse 或 Code::Blocks。注意：最新的 Code::Blocks 不适用于 Mac，原因是缺乏 Mac 开发者。

![](img/e4c13757d4e90165bf028d9da386af01_92_3.png)

![](img/e4c13757d4e90165bf028d9da386af01_92_4.png)





## 在 Windows 上设置 C++

Windows 用户在 C++ 编程方面有丰富的选择。有大量可用的 IDE 和编译器，包括来自 Microsoft 的 Visual Studio。然而，就我们而言，最适合入门的 C++ IDE 是 Code::Blocks。

### CODE::BLOCKS

Code::Blocks 是一个免费的 C++、C 和 Fortran IDE，功能丰富且易于通过插件扩展。它易于使用，自带编译器，并且背后拥有活跃的社区。

### 步骤 1

首先访问 Code::Blocks 下载网站，网址为 www.codeblocks.org/downloads。从那里，点击“下载二进制版本”链接，即可进入适用于 Windows 的最新可下载版本。

![](img/e4c13757d4e90165bf028d9da386af01_93_0.png)

### 步骤 2

在那里你可以看到，有几个 Windows 版本可供下载。你想要下载的那个文件名以当前版本号结尾并带有 mingw-setup.exe。撰写本文时，该文件为：codeblocks-17.12mingw-setup.exe。区别在于，mingw-setup 版本包含来自 TDM-GCC（一个编译器套件）的 C++ 编译器和调试器。

![](img/e4c13757d4e90165bf028d9da386af01_93_2.png)

### 步骤 3

找到文件后，点击行末的 Sourceforge.net 链接，将出现下载通知窗口；点击“保存文件”以开始下载并将可执行文件保存到你的 PC。找到下载的 Code::Blocks 安装程序并双击启动。按照屏幕上的说明开始安装。

![](img/e4c13757d4e90165bf028d9da386af01_93_1.png)

### 步骤 4

一旦你同意许可条款，即可选择安装选项。你可以选择较小的安装，省略一些组件，但我们建议你选择“完整”选项，即默认选项。

![](img/e4c13757d4e90165bf028d9da386af01_93_3.png)

### 步骤 5

接下来为 Code::Blocks 文件选择安装位置。这由你决定，但默认位置通常已足够（除非你有特殊要求）。当你点击“下一步”时，安装开始；安装完成后，会弹出通知询问你是否现在启动 Code::Blocks，因此点击“是”。

![](img/e4c13757d4e90165bf028d9da386af01_94_0.png)

### 步骤 6

Code::Blocks 首次加载时，会自动检测你系统中可能已安装的任何 C++ 编译器。如果你没有安装任何编译器，请点击首个检测到的选项：GNU GCC 编译器，然后点击“默认”按钮将其设置为系统的 C++ 编译器。准备好继续时，点击“确定”。

![](img/e4c13757d4e90165bf028d9da386af01_94_1.png)

### 步骤 7

程序启动后，会出现另一条消息，告知你 Code::Blocks 目前不是 C++ 文件的默认应用程序。你有两个选择：保持现状，或允许 Code::Blocks 关联所有 C++ 文件类型。同样，我们建议你选择最后一个选项，即将 Code::Blocks 与每种受支持的文件类型关联。

![](img/e4c13757d4e90165bf028d9da386af01_94_2.png)

### 步骤 8

在 Code::Blocks 中可以做很多事情，因此你需要深入探索并找到一个好的 C++ 教程，以帮助你充分利用它。不过，首先，点击“文件” > “新建” > “空文件”。这将创建一个新的空白窗口供你输入代码。

![](img/e4c13757d4e90165bf028d9da386af01_94_3.png)

### 步骤 9

在新窗口中，输入以下内容：

```
#include <iostream>
int main()
{
/*My first C++ program
std::cout << "Hello World!\n";
}
```

注意 Code::Blocks 如何自动插入大括号和引号。

![](img/e4c13757d4e90165bf028d9da386af01_94_4.png)

### 步骤 10

点击“文件” > “另存为”，并将代码保存为 .cpp 扩展名（例如 helloworld.cpp）。Code::Blocks 会更改视图以根据 C++ 标准进行颜色编码。要执行代码，请点击屏幕顶部的“生成并运行”图标。它是一个绿色播放图标，旁边有一个黄色齿轮。

![](img/e4c13757d4e90165bf028d9da386af01_94_5.png)

## 在 Mac 上设置 C++

在 Mac 上开始 C++ 编码，你需要安装 Apple 的 Xcode。这是一个免费的全功能 IDE，旨在创建原生 Apple 应用。不过，它也可以相对轻松地用于创建 C++ 代码。

### XCODE

Apple 的 Xcode 主要面向用户使用 Swift 或 Objective-C 为 macOS、iOS、tvOS 和 watchOS 应用程序开发应用，但你也可以将其用于 C++。

### 步骤 1

首先在 Mac 上打开 App Store，路径为 Apple 菜单 -> App Store。在搜索框中输入 Xcode 并按回车。App Store 窗口中会出现许多建议，但你需要点击的是第一个选项，即 Xcode。

![](img/e4c13757d4e90165bf028d9da386af01_95_0.png)

### 步骤 2

花点时间浏览应用的信息，包括兼容性，以确保你拥有正确的 macOS 版本。Xcode 需要 macOS 10.12.6 或更高版本才能安装和运行。

![](img/e4c13757d4e90165bf028d9da386af01_95_2.png)

### 步骤 3

准备就绪后，点击“获取”按钮，它将变为“安装 App”。输入你的 Apple ID，Xcode 将开始下载和安装。这可能需要一些时间，具体取决于你的互联网连接速度。

![](img/e4c13757d4e90165bf028d9da386af01_95_1.png)

### 步骤 4

安装完成后，点击“打开”按钮启动 Xcode。点击“同意”以接受许可条款，并输入密码以允许 Xcode 对系统进行更改。完成这些操作后，Xcode 将开始安装其他组件。

![](img/e4c13757d4e90165bf028d9da386af01_95_3.png)

### 步骤 5

现在一切都已安装完毕，包括其他组件，Xcode 将启动，显示版本号以及三个选项和你最近处理过的任何项目；不过，对于全新安装，此处显示为空白。

![](img/e4c13757d4e90165bf028d9da386af01_96_0.png)

### 步骤 6

首先点击“创建新 Xcode 项目”；这将打开一个模板窗口，供你选择要为其开发代码的平台。点击 macOS 选项卡，然后是“命令行工具”选项，最后点击“下一步”继续。

![](img/e4c13757d4e90165bf028d9da386af01_96_1.png)

### 步骤 7

填写各个字段，但请确保底部的“语言”选项设置为 C++。只需从下拉列表中选择它即可。填写完字段并确保 C++ 是所选语言后，点击“下一步”按钮继续。

![](img/e4c13757d4e90165bf028d9da386af01_96_2.png)

### 步骤 8

下一步会询问在哪里为你未来的所有代码创建 Git 仓库。在 Mac 上选择一个位置，或选择网络位置，然后点击“创建”按钮。完成所有这些操作后，你就可以开始编码了。左侧窗格详细列出了你正在编码的 C++ 程序中使用的文件。点击列表中的 main.cpp 文件。

![](img/e4c13757d4e90165bf028d9da386af01_96_3.png)

### 步骤 9

你可以看到，Xcode 已经为你自动完成了一个基本的 Hello World 程序。这里的区别在于，int main() 函数现在包含多个函数，布局也略有不同。这只是 Xcode 利用你 Mac 上可用的内容。

![](img/e4c13757d4e90165bf028d9da386af01_96_4.png)

### 步骤 10

当你想要运行代码时，点击“产品” > “运行”。系统可能会要求你在 Mac 上启用开发者模式；这是为了授权 Xcode 在每次会话中无需密码即可执行功能。当程序执行时，输出将显示在 Xcode 窗口底部。

![](img/e4c13757d4e90165bf028d9da386af01_96_5.png)

## 在 Linux 上设置 C++

Linux 是一个出色的 C++ 编码环境。大多数 Linux 发行版都预装了基本组件，例如编译器，而文本编辑器非常适合输入代码，包括颜色编码；还有大量额外软件可供你使用。

### LINUX++

本教程将使用全新安装的 Linux Mint。有关 Linux Mint 的更多信息，请参阅本书的下一节。

### 步骤 1

确保 Linux 准备好运行你的 C++ 代码的第一步是检查系统和软件是否为最新版本。打开终端并输入：`sudo apt-get update && sudo apt-get upgrade`。按回车并输入密码。这些命令会更新整个系统以及任何已安装的软件。

![](img/e4c13757d4e90165bf028d9da386af01_97_0.png)

### 步骤 2

大多数 Linux 发行版都预装了开始 C++ 编码所需的所有必要组件。不过，检查一下是否一切齐全总是值得的，因此仍在终端中，输入：`sudo apt-get install build-essential` 并按回车。如果你拥有正确的组件，则不会安装任何内容；但如果缺少某些组件，则该命令会安装它们。

![](img/e4c13757d4e90165bf028d9da386af01_97_2.png)

### 步骤 3

惊人的是，就这样。一切已准备就绪，你可以开始编码了。以下是如何让你的第一个 C++ 程序运行起来。在 Linux Mint 中，主要的文本编辑器是 Xed，可以通过点击菜单并在搜索栏中输入 Xed 来启动。点击右侧窗格中的“文本编辑器”按钮以打开 Xed。

![](img/e4c13757d4e90165bf028d9da386af01_97_1.png)

### 步骤 4

在 Xed 或你可能使用的任何其他文本编辑器中，输入构成你的 C++ Hello World 程序的代码行。提醒一下，它是：

```cpp
#include <iostream>
int main()
{
//My first C++ program
std::cout << "Hello World!\n";
}
```

![](img/e4c13757d4e90165bf028d9da386af01_97_3.png)





### STEP 5

当你输入完代码后，点击 File > Save As，选择要保存程序的文件夹。将文件命名为 `helloworld.cpp`，或任何其他名称，只要扩展名为 `.cpp` 即可。点击 Save 继续。

![](img/e4c13757d4e90165bf028d9da386af01_98_0.png)

### STEP 6

首先你可以看到，Xed 已自动将其识别为 C++ 文件，因为文件扩展名现已设置为 `.cpp`。代码中已应用颜色编码，如果你打开文件管理器，还可以看到文件图标上带有 C++ 标记。

![](img/e4c13757d4e90165bf028d9da386af01_98_2.png)

### STEP 7

代码现已保存，再次进入终端。你需要导航到刚才保存的 C++ 文件所在的位置。我们的示例位于 Documents 文件夹中，因此可以通过输入 `cd Documents` 来导航至该位置。请记住，Linux 终端区分大小写，因此必须正确输入任何大写字母。

![](img/e4c13757d4e90165bf028d9da386af01_98_4.png)

### STEP 8

在执行 C++ 文件之前，需要先对其进行编译。在 Linux 中，通常使用 `g++`（一个开源 C++ 编译器），由于你现在与 C++ 文件位于同一文件夹中，请进入终端，输入 `g++ helloworld.cpp` 并按回车键。

![](img/e4c13757d4e90165bf028d9da386af01_98_1.png)

### STEP 9

代码由 `g++` 编译时会有短暂停顿，只要代码中没有错误，你就会回到命令提示符。代码编译过程创建了一个新文件。如果在终端中输入 `ls`，你可以看到除了 C++ 文件外，还有 `a.out`。

![](img/e4c13757d4e90165bf028d9da386af01_98_3.png)

### STEP 10

`a.out` 文件是编译后的 C++ 代码。要运行代码，请输入 `./a.out` 并按回车键。屏幕上将显示 'Hello World!'。不过，`a.out` 并不十分友好。要在编译后为其命名其他名称，可以使用以下命令重新编译：`g++ helloworld.cpp -o helloworld`。这将创建一个名为 `helloworld` 的输出文件，可使用 `./helloworld` 运行。

![](img/e4c13757d4e90165bf028d9da386af01_98_5.png)

## Other C++ IDEs to Install

## 其他可安装的 C++ IDE

如果你想尝试使用 C++ 代码的不同方法，那么有很多选项可供你选择。Windows 是 C++ IDE 最普及的平台，但 Mac 和 Linux 用户也有很多选择。

### DEVELOPING C++

### C++ 开发

以下是十个值得了解的优秀 C++ IDE。你可以根据喜好安装其中一个或全部，但请找到最适合你的那个。

### ECLIPSE

### ECLIPSE

Eclipse 是一款非常流行的 C++ IDE，为程序员提供丰富的功能。它拥有出色、简洁的界面，易于使用，并适用于 Windows、Linux 和 Mac。访问 www.eclipse.org/downloads/ 下载最新版本。如果遇到问题，请点击“Need Help”链接获取更多信息。

![](img/e4c13757d4e90165bf028d9da386af01_99_0.png)

### CODELITE

### CODELITE

CodeLite 是一款免费开源的 IDE，会定期更新，适用于 Windows、Linux 和 macOS。它轻量、简单且功能强大。你可以访问 www.codelite.org/ 了解更多信息以及如何下载和安装。

![](img/e4c13757d4e90165bf028d9da386af01_99_1.png)

### GNAT

### GNAT

GNAT 编程工作室（GPS）是一款功能强大且直观的 IDE，支持测试、调试和代码分析。社区版免费，而专业版收费；不过，社区版适用于 Windows、Mac、Linux，甚至树莓派。你可以访问 www.adacore.com/download 获取它。

![](img/e4c13757d4e90165bf028d9da386af01_99_2.png)

### NETBEANS

### NETBEANS

NetBeans 是另一个流行的选择。这是另一款功能丰富、使用愉悦的优秀 IDE。NetBeans IDE 包含用于 C++ 的基于项目的模板，让你能够构建带有动态库和静态库的应用程序。访问 www.netbeans.org/features/cpp/index.html 了解更多信息。

![](img/e4c13757d4e90165bf028d9da386af01_99_3.png)

### VISUAL STUDIO

### VISUAL STUDIO

Microsoft 的 Visual Studio 是一款庞大的 C++ IDE，允许你为 Windows、Android、iOS 和 Web 创建应用程序。社区版可免费下载和安装，但其他版本提供免费试用期。访问 www.visualstudio.com/ 查看它能为你做什么。

![](img/e4c13757d4e90165bf028d9da386af01_100_0.png)

### ANJUTA

### ANJUTA

Anjuta DevStudio 是一款仅适用于 Linux 的 IDE，具备通常只在付费软件开发工作室中才能找到的一些高级功能。它拥有 GUI 设计器、源代码编辑器、应用程序向导、交互式调试器等众多功能。访问 www.anjuta.org/ 获取更多信息。

![](img/e4c13757d4e90165bf028d9da386af01_100_1.png)

### QT CREATOR

### QT CREATOR

这款跨平台 IDE 旨在为桌面和移动环境创建 C++ 应用程序。它附带代码编辑器以及用于测试和调试的集成工具，还可部署到你选择的平台。它不是免费的，但在需要购买之前提供试用期：www.qt.io/qt-features-libraries-apis-tools-and-ide/。

![](img/e4c13757d4e90165bf028d9da386af01_100_2.png)

### MONODEVELOP

### MONODEVELOP

这款出色的 IDE 允许开发者为所有主要平台上的桌面和 Web 应用程序编写 C++ 代码。它拥有高级文本编辑器、集成调试器和可配置的工作台，可帮助你编写代码。它适用于 Windows、Mac 和 Linux，可免费下载和使用：www.monodevelop.com/。

![](img/e4c13757d4e90165bf028d9da386af01_100_3.png)

### DEV C++

### DEV C++

尽管名字五彩缤纷，Bloodshed Dev C++ 仍是一款较旧的 IDE，仅适用于 Windows 系统。不过，许多用户称赞其简洁的界面以及简单的编码和编译方式。虽然已有一段时间没有多少更新，但如果你想要与众不同，它绝对值得考虑：www.bloodshed.net/devcpp.html。

![](img/e4c13757d4e90165bf028d9da386af01_100_4.png)

### U++

### U++

Ultimate++ 是一款跨平台 C++ IDE，通过智能且积极地使用 C++ 来实现代码的快速开发。对于初学者来说，它是一款强大的 IDE，但其复杂性背后隐藏着足以让开发者为之倾倒的美感。访问 www.ultimatepp.org/index.html 了解更多信息。

![](img/e4c13757d4e90165bf028d9da386af01_100_5.png)

## C++ Fundamentals

## C++ 基础知识

> "控制复杂性是
> 计算机编程的
> 精髓。"
>
> - Brian Kernighan
> （UNIX 共同开发者兼作者）

![](img/e4c13757d4e90165bf028d9da386af01_101_0.png)

![](img/e4c13757d4e90165bf028d9da386af01_102_0.png)

在本节中，你将开始了解 C++ 代码的结构，以及如何编译和执行该代码。这些是 C++ 的核心基础知识，将教你使用注释、变量、数据类型和字符串等基础内容，以及如何使用 C++ 数学运算。

这些是 C++ 程序的构建基础。有了它们，你将能够编写自己的代码、向屏幕输出内容，以及存储和检索数据。

- 102 你的第一个 C++ 程序
- 104 C++ 程序结构
- 106 编译与执行
- 108 使用注释
- 110 变量
- 112 数据类型
- 114 字符串
- 116 C++ 数学

## Your First C++ Program

## 你的第一个 C++ 程序

此前你可能已经学习过 Mac 和 Linux 的示例，但从现在起，你将完全在 Windows 和 Code::Blocks 中工作。让我们开始编写你的第一个 C++ 程序，迈出进入更广阔编程世界的第一步。

### HELLO, WORLD!

### HELLO, WORLD！

在编程中，第一段输入的代码通常会向屏幕输出‘Hello, World!’字样。有趣的是，这可以追溯到 1968 年，当时使用一种名为 BCPL 的语言。

### STEP 1

### 步骤 1

如前所述，本书其余部分的 C++ 代码将使用 Windows 10 和最新版本的 Code::Blocks。首先启动 Code::Blocks。打开后，点击 File > New > Empty File，或在键盘上按 Ctrl+Shift+N。

![](img/e4c13757d4e90165bf028d9da386af01_103_0.png)

### STEP 2

### 步骤 2

现在你可以看到一个空白屏幕，标签页标记为 Untitled1，主 Code::Blocks 窗口左上角显示数字 1。首先在主窗口中单击，使光标位于数字 1 旁边，然后输入：

```
#include <iostream>
```

![](img/e4c13757d4e90165bf028d9da386af01_103_1.png)

### STEP 3

### 步骤 3

目前这看起来并不多，而且更难以理解，但我们会在适当的时候讲解。现在点击 File > Save File As。在硬盘上创建或找到一个合适的位置，在“文件名”框中将其命名为 helloworld.cpp。点击“保存为类型”框并选择 C/C++ 文件。点击“保存”按钮。

![](img/e4c13757d4e90165bf028d9da386af01_103_2.png)

### STEP 4

### 步骤 4

你可以看到 Code::Blocks 现已更改颜色编码，识别出该文件现在是 C++ 代码。这意味着可以从 Code::Blocks 存储库中自动选择代码。删除 #include <iostream> 行并重新输入。你可以看到自动选择框出现。

![](img/e4c13757d4e90165bf028d9da386af01_103_3.png)





### STEP 5

命令的自动选择非常实用，可以避免潜在的拼写错误。按 Return 键到达第 3 行，然后输入：
int main()
注意：括号之间没有空格。

![](img/e4c13757d4e90165bf028d9da386af01_104_0.png)

### STEP 8

再次注意颜色编码的变化。在上一步行尾按 Return 键，然后输入：
std::cout << "Hello, world!\n";

![](img/e4c13757d4e90165bf028d9da386af01_104_1.png)

### STEP 6

在 int main() 下一行输入一个左花括号：
{
在英式英国键盘布局上，按住 Shift 并按 P 右侧的键即可完成。

![](img/e4c13757d4e90165bf028d9da386af01_104_2.png)

### STEP 9

与之前一样，Code::Blocks 会自动补全你输入的代码，包括在你输入第一个引号后立即插入闭合引号。不要忘记行末的分号；这是 C++ 程序中最重要的元素之一，我们将在下一节解释原因。目前，将光标移动到闭合花括号处并按 Return 键。

![](img/e4c13757d4e90165bf028d9da386af01_104_3.png)

### STEP 7

注意，Code::Blocks 已经在几行下方自动创建了相应的闭合花括号，将两者配对，并添加了轻微的缩进。这是由于 C++ 的结构，也是代码主体输入的位置。
现在输入：

```
//My first C++ program
```

![](img/e4c13757d4e90165bf028d9da386af01_104_4.png)

### STEP 10

目前你只需要做这些。虽然看起来可能不那么惊人，但 C++ 最好是分小部分来吸收。目前不要执行代码，因为你需要先了解 C++ 程序的结构；然后你就可以构建并运行代码。目前，点击 Save，即那个单个软盘图标。

![](img/e4c13757d4e90165bf028d9da386af01_104_5.png)

## C++ 程序的结构

C++ 具有非常明确的结构和工作方式。即使漏掉分号这样小的东西，整个程序也将无法编译和执行。许多专业程序员都曾因结构松散而吃过苦头。

### #INCLUDE <C++ 结构>

学习编程基础时，你开始理解程序的结构。命令可能因语言而异，但你将开始看到代码的工作原理。

C++ 由丹麦学生 Bjarne Stroustrup 于 1979 年发明，作为其博士论文的一部分。最初 C++ 被称为 C with Classes，它为已经流行的 C 编程语言添加了功能，并通过新结构使其成为更用户友好的环境。

Bjarne Stroustrup，C++ 发明者。

![](img/e4c13757d4e90165bf028d9da386af01_105_0.png)

### #INCLUDE

C++ 程序的结构非常精确。每个 C++ 代码都以一个指令开始：#include <>. 该指令指示预处理器包含一段标准 C++ 代码。例如：#include <iostream> 包含 iostream 头文件以支持输入/输出操作。

```
#include <iostream>
```

### INT MAIN()

int main() 启动一个函数的声明，该函数是名为 'main' 的一组代码语句。所有 C++ 代码都从 main 函数开始，无论它实际上位于代码中的哪个位置。

```
#include <iostream>
int main()
```

### 花括号

左花括号（花括号）是你可能以前没有遇到过的东西，尤其是如果你习惯使用 Python。左花括号表示 main 函数的开始，并包含属于该函数的所有代码。

```
#include <iostream>
int main()
{
}
```

### 注释

以双斜杠开头的行是注释。这意味着它们不会在代码中执行，并且会被编译器忽略。注释旨在帮助你，或帮助查看你代码的另一位程序员，解释正在发生的事情。有两种类型的注释：/* 用于多行注释，// 用于单行。以双斜杠开头的行是注释。这意味着它们不会在代码中执行，并且会被编译器忽略。

![](img/e4c13757d4e90165bf028d9da386af01_106_0.png)

### <<

这里使用的两个尖括号是插入运算符。这意味着尖括号后面的任何内容都将插入到 std::cout 语句中。在这里，它们是单词 'Hello, world'，在你编译和执行代码时将显示在屏幕上。

![](img/e4c13757d4e90165bf028d9da386af01_106_1.png)

### STD

虽然 std 代表完全不同的含义，但在 C++ 中它表示 Standard。它是 C++ 中标准命名空间的一部分，涵盖了许多不同的语句和命令。你可以从代码中省略 std:: 部分，但必须在开头声明：using namespace std；不能两者都用。例如：

```
#include <iostream>
using namespace std;
```

![](img/e4c13757d4e90165bf028d9da386af01_106_2.png)

### 输出

接下来，“Hello, world!” 部分是我们希望在执行代码时出现在屏幕上的内容。你可以输入任何喜欢的内容，只要它在引号内即可。括号不是必需的，但某些编译器坚持要求它们。\n 部分表示要插入一个新行。

![](img/e4c13757d4e90165bf028d9da386af01_106_3.png)

### COUT

在此示例中，我们使用 cout，它是标准命名空间的一部分，这就是它存在的原因，因为你要求 C++ 从该特定命名空间使用它。Cout 表示 Character OUTput，它将某些内容显示或打印到屏幕上。如果省略 std::，则必须在代码开头声明它，如前所述。

![](img/e4c13757d4e90165bf028d9da386af01_106_4.png)

### 分号和右花括号

最后你可以看到，函数代码块中的行（注释除外）以分号结尾。这标志着语句的结束，C++ 中的所有语句末尾都必须有一个分号，否则编译器无法构建代码。最后一行有闭合花括号，表示 main 函数的结束。

![](img/e4c13757d4e90165bf028d9da386af01_106_5.png)

## 编译和执行

你已经创建了第一个 C++ 程序，现在了解了其结构背后的基础知识。让我们实际开始行动，编译并执行（或如果你喜欢，运行）程序，看看效果如何。

### 来自 C++ 的问候

从 Code::Blocks 编译和执行 C++ 代码非常简单；只需点击一个图标并查看结果。具体操作如下。

### STEP 1

打开 Code::Blocks（如果尚未打开），加载之前保存的 Hello World 代码。确保没有可见错误，例如 std::cout 行末缺少分号。

![](img/e4c13757d4e90165bf028d9da386af01_107_0.png)

### STEP 3

首先点击 Build 图标，即黄色齿轮。此时，你的代码已通过 Code::Blocks 编译器运行并检查是否有错误。你可以通过查看底部窗格来查看 Build 的结果。任何关于代码质量的消息都会显示在这里。

![](img/e4c13757d4e90165bf028d9da386af01_107_1.png)

### STEP 2

如果你的代码与我们截图中的类似，那么请查看屏幕顶部的菜单栏。在最顶层菜单的 Fortran 条目下，你可以看到一组图标：一个黄色齿轮、一个绿色播放按钮，以及齿轮/播放按钮组合。这些分别是 Build、Run、Build and Run 功能。

![](img/e4c13757d4e90165bf028d9da386af01_107_2.png)

### STEP 4

现在点击 Run 图标，即绿色播放按钮。屏幕上会出现一个命令行框，显示单词：Hello, world!，后跟执行代码所用的时间，并提示你按任意键继续。做得好，你刚刚编译并执行了第一个 C++ 程序。

![](img/e4c13757d4e90165bf028d9da386af01_107_3.png)

### STEP 5

在命令行框中按任意键将其关闭，返回到 Code::Blocks。让我们稍微修改一下代码。在 #include 行下方，输入：

```
using namespace std;
```

然后，删除 cout 行中的 std:: 部分；如下所示：

```
cout << "Hello, world!\n";
```

![](img/e4c13757d4e90165bf028d9da386af01_108_0.png)

### STEP 6

为了将新更改应用到代码中，你需要重新编译、构建并再次运行它。不过，这次你可以直接点击 Build/Run 图标，即组合的黄色齿轮和绿色播放按钮。

![](img/e4c13757d4e90165bf028d9da386af01_108_1.png)

### STEP 7

正如我们在前面页面中提到的，如果你在代码开头已经声明了 using namespace std;，就不需要 std::cout 了。我们本可以一开始就直接点击 Build/Run 图标，但了解可用选项是值得的。你还可以看到，通过构建和运行，文件已被保存。

![](img/e4c13757d4e90165bf028d9da386af01_108_2.png)

### STEP 8

在代码中故意制造一个错误。从 cout 行中删除分号，使其变为：

```
cout << "Hello, world!\n"
```

![](img/e4c13757d4e90165bf028d9da386af01_108_3.png)

### STEP 9

现在再次点击 Build and Run 图标以应用对代码的更改。这次 Code::Blocks 由于你插入的错误而拒绝执行代码。在屏幕底部的 Log 窗格中，你会收到错误通知，在此情况下为：Expected ‘;’ before ‘}’ token，表示缺少分号。

![](img/e4c13757d4e90165bf028d9da386af01_108_4.png)

### STEP 10

替换分号，并在 cout 行下方向代码中添加一行：

```
cout << "And greetings from C++!\n";
```

\n 只是在输出文本的最后一行下方添加一个新行。构建并运行代码，以展示你的成果。

![](img/e4c13757d4e90165bf028d9da386af01_108_5.png)





## 使用注释

虽然注释在构成游戏、应用程序甚至整个操作系统的众多代码行中可能看起来是一个次要元素，但实际上它们可能是最重要的因素之一。

### 注释的重要性

代码中的注释基本上是人类可读的描述，详细说明代码在特定点正在做什么。它们听起来可能不太重要，但没有注释的代码是编程中许多令人沮丧的领域之一，无论你是专业人士还是初学者。

简而言之，所有代码都应该以有效描述一行、一节或单个元素的目的的方式进行注释。你应该养成尽可能多地注释的习惯，想象一下，一个对编程一无所知的人可以拿起你的代码，仅通过阅读你的注释就理解它将要做什么。

在专业环境中，注释对代码的成功以及最终公司的成功至关重要。在一个组织中，许多程序员与工程师、其他开发人员、硬件分析师等一起在团队中工作。如果你是为公司编写定制软件的团队的一员，那么当出问题时，你的注释可以帮助节省大量时间，另一名团队成员可以接手并跟踪线索以定位问题。

设身处地地想，你的工作是找出程序哪里出了问题。该程序包含超过800,000行代码，分布在多个不同的模块中。你很快就会意识到，需要原始程序员以良好注释的形式提供一点帮助。

![](img/e4c13757d4e90165bf028d9da386af01_109_0.png)

最好的注释总是简洁明了，并逻辑地关联代码，详细说明程序到达这一行或这一节时会发生什么。你不需要对每一行都加注释。例如：if x==0 这种情况不需要你注释“如果x等于零，则执行某事”，这对读者来说是显而易见的。但是，如果x等于零会对用户的程序产生重大影响，例如，他们已经没有生命值了，那么这当然需要加注释。

即使代码是你自己的，你也应该像要公开与他人分享一样编写注释。这样，你可以回到该代码，并始终理解你做了什么、哪里出错了，或者哪里表现出色。

注释是良好的实践，一旦你了解在需要的地方如何添加注释，你很快就会像本能一样去做。

```
DEFB	26h, 30h, 32h, 26h, 30h, 32h, 0, 0, 32h, 72h, 73h, 32h, 72h, 73h, 32h
DEFB	60h, 61h, 32h, 4Ch, 4Dh, 32h, 4Ch, 99h, 32h, 4Ch, 4Dh, 32h, 4Ch, 4Dh
DEFB	32h, 4Ch, 99h, 32h, 5Bh, 5Ch, 32h, 5Bh, 57h, 32h, 33h, 0CDh, 32h, 33h
DEFB	34h, 32h, 33h, 34h, 32h, 33h, 0CDh, 32h, 40h, 41h, 32h, 66h, 67h, 64h
DEFB	66h, 67h, 32h, 72h, 73h, 64h, 4Ch, 4Dh, 32h, 56h, 57h, 52h, 60h, 0CBh
DEFB	19h, 80h, 0, 19h, 80h, 81h, 32h, 80h, 0CBh, 0FFh

T858C:
DEFB	80h, 72h, 66h, 60h, 56h, 66h, 56h, 56h, 51h, 60h, 51h, 51h, 56h, 66h
DEFB	56h, 56h, 80h, 72h, 66h, 60h, 56h, 66h, 56h, 56h, 51h, 60h, 51h, 51h
DEFB	56h, 56h, 56h, 56h, 80h, 72h, 66h, 60h, 56h, 66h, 56h, 56h, 51h, 60h
DEFB	51h, 51h, 56h, 66h, 56h, 56h, 80h, 72h, 66h, 60h, 56h, 66h, 56h, 40h
DEFB	56h, 66h, 80h, 60h, 66h, 56h, 56h, 56h, 56h

;	Game restart point
;
START:	XOR	A
	LD	(SHEET), A
	LD	(KEMP), A
	LD	(DEMO), A
	LD	(8845B), A
	LD	(854B), A	;Initial lives count
	LD	(NOMEN), A
	LD	HL, T45SC
	SET	0, (HL)
	LD	HL, SCREEN
	LD	DE, SCREEN+1
	LD	BC, 17FFh	;Clear screen image
	LD	(HL), 0
	LDIR
	LD	HL, 0A000h	;Title screen bitmap
	LD	DE, SCREEN
	LD	BC, 4096
	LDIR
	LD	HL, SCREEN + 800h + 1*32 + 29
	LD	DE, MANDAT+64
	LD	C, 0
	CALL	DRWFIX
	LD	HL, 0FC00h	;Attributes for the last room
	LD	DE, ATTR	;(top third)
	LD	BC, 256
	LDIR
	LD	HL, 09E00h	;Attributes for title screen
	LD	BC, 512	;(bottom two-thirds)
	LDIR
	LD	BC, 31
	XOR	A

R8621:
IN	E, (C)
OR	E
DJNZ	R8621	;$-03
AND	20h
JR	NZ, R862F	;+$07
LD	A, 1
LD	(KEMP), A

R862F:
LD	IY, T846E
CALL	C92DC
JP	NZ, 18684
XOR	A
LD	(EUGHST), A
```

## C++ 注释

在C++中，注释涉及使用双正斜杠'/'，或正斜杠和星号'/*'。你已经看过一些简短的示例，但这就是它们的工作方式。

### 步骤 1

以Hello World代码为例，你可以使用双正斜杠轻松注释代码的不同部分：

```
//My first C++ program
cout << "Hello, world!\n";
```

![](img/e4c13757d4e90165bf028d9da386af01_110_0.png)

### 步骤 4

注释时要小心，尤其是块注释。很容易忘记添加结束星号和正斜杠，从而使注释块内的任何代码失效。

![](img/e4c13757d4e90165bf028d9da386af01_110_1.png)

### 步骤 2

不过，你也可以在代码行末尾添加注释，以更好地描述正在发生的事情：

```
cout << "Hello, world!\n"; //This line outputs the words 'Hello, world!'. The \n denotes a new line.
```

注意，你不必在注释末尾加分号。这是因为它是编译器会忽略的代码行。

![](img/e4c13757d4e90165bf028d9da386af01_110_2.png)

### 步骤 5

显然，如果你尝试构建和执行代码，它会报错，抱怨缺少结束代码块的花括号'}'。如果你犯过几次这个错误，那么回去修正会很费时。幸运的是，Code::Blocks中的颜色编码有助于区分注释和代码。

![](img/e4c13757d4e90165bf028d9da386af01_110_3.png)

### 步骤 3

你可以使用正斜杠和星号来注释掉多行：

```
/* This comment can
cover several lines
without the need to add more slashes */
```

只需记住用相反的星号和正斜杠结束块注释。

![](img/e4c13757d4e90165bf028d9da386af01_110_4.png)

### 步骤 6

如果你使用块注释，在C++中最好在注释块的每一行新行上添加一个星号。这也有助于你在继续编写代码之前记住关闭注释块：

```
/* This comment can
* cover several lines
* without the need to add more slashes */
```

![](img/e4c13757d4e90165bf028d9da386af01_110_5.png)

## 变量

使用C++时，变量与Python略有不同。在Python中，你可以简单地说明‘a’等于10，然后变量就被赋值了。然而，在C++中，变量在使用前必须声明其类型。

### 变量声明

你可以通过代码中的语句声明C++变量。你可以声明几种不同类型的变量。其工作原理如下。

### 步骤 1

打开一个新的空白C++文件，输入通常的代码头：

```cpp
#include <iostream>
using namespace std;
int main()
{
}
```

![](img/e4c13757d4e90165bf028d9da386af01_111_0.png)

### 步骤 3

你可以构建和运行代码，但它除了将值10和5存储到整数a和b之外，不会做太多事情。要输出变量的内容，请添加：

```cpp
cout << a;
cout << "\n";
cout << b;
```

cout << "\n"; 部分只是在10和5的输出之间放置一个新行。

![](img/e4c13757d4e90165bf028d9da386af01_111_1.png)

### 步骤 2

先从简单开始，创建两个变量a和b，一个值为10，另一个值为5。你可以使用数据类型int来声明这些变量。在花括号内，输入：

```cpp
int a;
int b;
a = 10;
b = 5;
```

![](img/e4c13757d4e90165bf028d9da386af01_111_2.png)

### 步骤 4

当然，你可以声明一个新变量，将其命名为result，并输出一些简单的算术：

```cpp
int result;
result = a + b;
cout << result;
```

按照屏幕截图将上述内容插入代码中。

![](img/e4c13757d4e90165bf028d9da386af01_111_3.png)

### 步骤 5

你可以在声明变量的同时为其赋值。你输入的代码可以如下所示：

```
int a = 10;
int b = 5;
int result = a + b;
cout << result;
```

![](img/e4c13757d4e90165bf028d9da386af01_112_0.png)

### 步骤 8

上一步创建了变量StartLives，它是一个全局变量。例如，在游戏中，玩家的生命值会根据表现好坏而增加或减少。当玩家重新开始游戏时，StartLives会恢复到默认状态：3。这里我们分配了3条生命，然后减去1，还剩下2条生命。

![](img/e4c13757d4e90165bf028d9da386af01_112_1.png)

### 步骤 6

特定于C++，你还可以使用以下方法在声明变量时立即为其赋值：

```
int a (10);
int b (5);
```

然后，从C++ 2011标准开始，使用花括号：

```
int result {a+b};
```

![](img/e4c13757d4e90165bf028d9da386af01_112_2.png)

### 步骤 9

现代C++编译器比大多数程序员所认为的要智能得多。虽然有许多可为变量声明的数据类型，但你实际上可以使用auto功能：

```
#include <iostream>
using namespace std;
auto pi = 3.141593;
```

```
int main()
{
    double area, radius = 1.5;
    area = pi * radius * radius;
    cout << area;
}
```

![](img/e4c13757d4e90165bf028d9da386af01_112_3.png)

### 步骤 7

你可以创建全局变量，即在任何函数外部声明并在整个代码中任何函数内使用的变量。你迄今使用的是局部变量：在函数内使用的变量。例如：

```
#include <iostream>
using namespace std;
int StartLives = 3;
int main ()
{
    startLives = StartLives - 1;
    cout << StartLives;
}
```

![](img/e4c13757d4e90165bf028d9da386af01_112_4.png)

### 步骤 10

这里有几个新元素：首先，除非你进入Settings > Compiler并勾选标记为'Have G++ follow the C++11 ISO C++ Language Standard [-std=c++]'的框，否则auto不会起作用。然后，新数据类型double，即双精度浮点值。启用C++11，然后构建和运行代码。结果应为7.06858。

![](img/e4c13757d4e90165bf028d9da386af01_112_5.png)





## 数据类型

Variables, as we've seen, store information that the programmer can then later call up, and manipulate if required. Variables are simply reserved memory locations that store the values the programmer assigns, depending on the data type used.
变量，如我们所见，存储程序员稍后可以调用并在需要时操作的信息。变量只是保留的内存位置，用于存储程序员根据所使用的数据类型分配的值。

### THE VALUE OF DATA
### 数据的价值

There are many different data types available for the programmer in C++, such as an integer, floating point, Boolean, character and so on. It's widely accepted that there are seven basic data types, often called Primitive Built-in Types; however, you can create your own data types should the need ever arise within your code.
C++为程序员提供了许多不同的数据类型，例如整数、浮点数、布尔值、字符等。广泛接受的观点是存在七种基本数据类型，通常称为原生内置类型；不过，如果代码中有需要，你可以创建自己的数据类型。

The seven basic data types are:
七种基本数据类型如下：

| TYPE | COMMAND |
|---|---|
| 整数 | Integer |
| 浮点数 | float |
| 字符 | char |
| 布尔 | bool |
| 双精度浮点数 | double |
| 宽字符 | wchar_t |
| 无值 | void |

These basic types can also be extended using the following modifiers: Long, Short, Signed and Unsigned. Basically this means the modifiers can expand the minimum and maximum range values for each data type. For example, the int data type has a default value range of -2147483648 to 2147483647, a fair value, you would agree.
这些基本类型也可以使用以下修饰符进行扩展：Long、Short、Signed 和 Unsigned。基本上，这意味着修饰符可以扩展每种数据类型的最小值和最大值范围。例如，int 数据类型的默认值范围为 -2147483648 到 2147483647，这是一个相当不错的范围，你同意吗？

- Unsigned int = 0 到 4294967295
- Signed int = -2147483648 到 2147483647
- Short int = -32768 到 32767
- Unsigned Short int = 0 到 65,535
- Signed Short int = -32768 到 32767
- Long int = -2147483647 到 2147483647
- Signed Long int = -2147483647 到 2147483647
- Unsigned Long int = 0 到 4294967295

Naturally you can get away with using the basic type without the modifier, as there's plenty of range provided with each data type. However, it's considered good C++ programming practise to use the modifiers when possible.
当然，你可以不使用修饰符直接使用基本类型，因为每种数据类型都提供了足够的范围。但是，在可能的情况下使用修饰符被认为是良好的 C++ 编程实践。

There are issues when using the modifiers though. Double represents a double-floating point value, which you can use for incredibly accurate numbers but those numbers are only accurate up to the fifteenth decimal place. There's also the problem when displaying such numbers in C++ using the cout function, in that cout by default only outputs the first five decimal places. You can combat that by adding a cout.precision() function and adding a value inside the brackets, but even then you're still limited by the accuracy of the double data type. For example, try this code:
不过，使用修饰符时也存在问题。double 表示双精度浮点值，可用于极其精确的数字，但这些数字仅精确到小数点后第十五位。在 C++ 中使用 cout 函数显示此类数字时也存在问题，因为 cout 默认只输出小数点后前五位。你可以通过添加 cout.precision() 函数并在括号内添加一个值来解决这个问题，但即便如此，你仍然受 double 数据类型精度的限制。例如，尝试此代码：

![](img/e4c13757d4e90165bf028d9da386af01_113_0.png)

![](img/e4c13757d4e90165bf028d9da386af01_113_1.png)

Build and run the code and as you can see the output is only 3.14159, representing cout's limitations in this example.
构建并运行代码，如你所见，输出仅为 3.14159，这体现了本示例中 cout 的局限性。

You can alter the code including the aforementioned cout.precision function, for greater accuracy. Take precision all the way up to 22 decimal places, with the following code:
你可以修改代码，包含前述的 cout.precision 函数，以获得更高精度。使用以下代码将精度提高到小数点后 22 位：

```
#include <iostream>
using namespace std;
double PI = 3.141592653589793238463;

int main()
{
cout.precision(22);
cout << PI;
}
```

This is mainly due to the conversion from binary in the compiler and that the IEEE 754 double precision standard occupies 64-bits of data, of which 52-bits are dedicated to the significant (the significant digits in a floating-point number) and roughly 3.5-bits are taken holding the values 0 to 9. If you divide 53 by 3.5, then you arrive at 15.142857 recurring, which is 15-digits of precision.
这主要是由于编译器中的二进制转换，以及 IEEE 754 双精度标准占用 64 位数据，其中 52 位专门用于有效数字（浮点数中的有效数字），大约 3.5 位用于保存 0 到 9 的值。如果你将 53 除以 3.5，则得到 15.142857 循环小数，即 15 位精度。

To be honest, if you're creating code that needs to be accurate to more than fifteen decimal places, then you wouldn't be using C++, you would use some scientific specific language with C++ as the connective tissue between the two languages.
老实说，如果你创建的代码需要精确到小数点后十五位以上，那么你就不会使用 C++，而会使用某种科学特定语言，并以 C++ 作为两种语言之间的连接组织。

You can create your own data types, using an alias-like system called typedef. For example:
你可以使用称为 typedef 的别名系统创建自己的数据类型。例如：

![](img/e4c13757d4e90165bf028d9da386af01_114_0.png)

![](img/e4c13757d4e90165bf028d9da386af01_114_1.png)

Again, build and run the code; as you can see from the command line window, the number represented by the variable PI is different to the number you've told C++ to use in the variable. The output reads the value of PI as 3.141592653589793115998, with the numbers going awry from the fifteenth decimal place.
再次构建并运行代码；如你从命令行窗口所见，变量 PI 表示的数字与你告诉 C++ 在变量中使用的数字不同。输出将 PI 的值读取为 3.141592653589793115998，数字从小数点后第十五位开始出错。

![](img/e4c13757d4e90165bf028d9da386af01_114_2.png)

![](img/e4c13757d4e90165bf028d9da386af01_114_3.png)

```
#include <iostream>
using namespace std;
typedef int metres;

int main()
{
    metres distance;
    distance = 15;
    cout << "distance in metres is: " << distance;
}
```

![](img/e4c13757d4e90165bf028d9da386af01_114_4.png)

This code when executed creates a new int data type called metres. Then, in the main code block, there's a new variable called distance, which is an integer; so you're basically telling the compiler that there's another name for int. We assigned the value 15 to distance and displayed the output: distance in metres is 15.
执行此代码时会创建一个名为 metres 的新 int 数据类型。然后，在主代码块中，有一个名为 distance 的新变量，它是整数；因此你基本上是在告诉编译器 int 还有另一个名称。我们将值 15 赋给 distance 并显示输出：distance in metres is 15。

It might sound a little confusing to begin with but the more you use C++ and create your own code, the easier it becomes.
起初可能听起来有点令人困惑，但你使用 C++ 和创建自己的代码越多，就越容易。

## 字符串

Strings are objects that represent and hold sequences of characters. For example, you could have a universal greeting in your code ‘Welcome’ and assign that as a string to be called up wherever you like in the program.
字符串是表示和保存字符序列的对象。例如，你可以在代码中有一个通用问候语‘Welcome’，并将其作为字符串分配，以便在程序中需要的任何位置调用。

### STRING THEORY
### 字符串理论

There are different ways in which you can create a string of characters, which historically are all carried over from the original C language, and are still supported by C++.
创建字符串有不同的方法，这些方法在历史上都源自原始 C 语言，并且仍然受到 C++ 的支持。

### STEP 1
### 步骤 1

To create a string you use the char function. Open a new C++ file and begin with the usual header:
要创建字符串，你使用 char 函数。打开一个新的 C++ 文件，以通常的头文件开始：

```
#include <iostream>
using namespace std;
int main ()
{
}
```

![](img/e4c13757d4e90165bf028d9da386af01_115_0.png)

### STEP 3
### 步骤 3

Build and run the code, and ‘Welcome’ appears on the screen. While this is perfectly fine, it’s not a string. A string is a class, which defines objects that can be represented as a stream of characters and doesn’t need to be terminated like an array. The code can therefore be represented as:
构建并运行代码，‘Welcome’会出现在屏幕上。虽然这完全没问题，但它不是字符串。字符串是一个类，它定义可以表示为字符流的对象，并且不需要像数组那样以空字符终止。因此，代码可以表示为：

```
#include <iostream>
using namespace std;
int main ()
{
 char greet[] = "Welcome";
 cout << greet << "\n";
}
```

![](img/e4c13757d4e90165bf028d9da386af01_115_1.png)

### STEP 2
### 步骤 2

It’s easy to confuse a string with an array. Here’s an array, which can be terminated with a null character:
很容易将字符串与数组混淆。这是一个数组，可以用空字符终止：

```
#include <iostream>
using namespace std;
int main ()
{
 char greet[8] = {'W', 'e', 'l', 'c', 'o', 'm', 'e', '\0'};
 cout << greet << "\n";
}
```

![](img/e4c13757d4e90165bf028d9da386af01_115_2.png)

### STEP 4
### 步骤 4

In C++ there’s also a string function, which works in much the same way. Using the greeting code again, you can enter:
在 C++ 中还有一个 string 函数，其工作方式大致相同。再次使用问候代码，你可以输入：

```
#include <iostream>
using namespace std;
int main ()
{
 string greet = "Welcome";
 cout << greet << "\n";
}
```

![](img/e4c13757d4e90165bf028d9da386af01_115_3.png)

### STEP 5
### 步骤 5

There are also many different operations that you can apply with the string function. For instance, to get the length of a string you can use:
使用 string 函数还可以应用许多不同的操作。例如，要获取字符串的长度，你可以使用：

```
#include <iostream>
using namespace std;
int main ()
{
    string greet = "Welcome";
    cout << "The length of the string is: ";
    cout << greet.size() << "\n";
}
```

![](img/e4c13757d4e90165bf028d9da386af01_116_0.png)

### STEP 6
### 步骤 6

You can see that we used greet.size() to output the length, the number of characters there are, of the contents of the string. Naturally, if you call your string something other than greet, then you need to change the command to reflect this. It's always stringname.operation. Build and run the code to see the results.
你可以看到，我们使用 greet.size() 输出长度，即字符串内容中的字符数量。当然，如果你将字符串命名为非 greet，则需要更改命令以反映这一点。始终是 stringname.operation。构建并运行代码以查看结果。

![](img/e4c13757d4e90165bf028d9da386af01_116_1.png)

### STEP 7
### 步骤 7

You can of course add strings together, or rather combine them to form longer strings:
你当然可以将字符串相加，或者更确切地说，将它们组合成更长的字符串：

```
#include <iostream>
using namespace std;
int main ()
{
    string greet1 = "Hello";
    string greet2 = ", world!";
    string greet3 = greet1 + greet2;
    cout << greet3 << "\n";
}
```

![](img/e4c13757d4e90165bf028d9da386af01_116_2.png)

### STEP 8
### 步骤 8

Just as you might expect, you can mix in an integer and store something to do with the string. In this example, we created int length, which stores the result of string.size() and outputs it to the user:
正如你所期望的，你可以混合整数并存储与字符串相关的内容。在此示例中，我们创建了 int length，它存储 string.size() 的结果并将其输出给用户：

```
#include <iostream>
using namespace std;
int main ()
{
    int length;
    string greet1 = "Hello";
    string greet2 = ", world!";
    string greet3 = greet1 + greet2;
    length = greet3.size();
    cout << "The length of the combined strings is: " << length << "\n";
}
```

### STEP 9
### 步骤 9

Using the available operations that come with the string function, you can manipulate the contents of a string. For example, to remove characters from a string you could use:
使用 string 函数附带的可用操作，你可以操作字符串的内容。例如，要从字符串中删除字符，你可以使用：

```
#include <iostream>
using namespace std;
int main ()
{
    string strg ("Here is a long sentence in a string.");
    cout << strg << '\n';
    strg.erase(10,5);
    cout << strg << '\n';
    strg.erase(strg.begin()+8);
    cout << strg << '\n';
    strg.erase(strg.begin()+9, strg.end()-9);
    cout << strg << '\n';
}
```

### STEP 10
### 步骤 10

It's worth spending some time playing around with the numbers, which are the character positions in the string. Occasionally, it can be hit and miss whether you get it right, so practice makes perfect. Take a look at the screenshot to see the result of the code.
花些时间摆弄这些数字（即字符串中的字符位置）是值得的。偶尔，你是否正确可能是不确定的，所以熟能生巧。查看截图以查看代码的结果。

![](img/e4c13757d4e90165bf028d9da386af01_116_3.png)





## C++ 数学

Programming is mathematical in nature and as you might expect, there’s plenty of built-in scope for some quite intense maths. C++ has a lot to offer someone who’s implementing mathematical models into their code. It can be extremely complex or relatively simple.

### C++ = MC²

The basic mathematical symbols apply in C++ as they do in most other programming languages. However, by using the C++ Math Library, you can also calculate square roots, powers, trig and more.

### 步骤 1

C++'s mathematical operations follow the same patterns as those taught in school, in that multiplication and division take precedence over addition and subtraction. You can alter that though. For now, create a new file and enter:

```cpp
#include <iostream>
using namespace std;

int main ()
{
    float numbers = 100;

    numbers = numbers + 10; // This adds 10 to the initial 100

    cout << numbers << "\n";

    numbers = numbers - 10; // This subtracts 10 from the new 110

    cout << numbers << "\n";
}
```

![](img/e4c13757d4e90165bf028d9da386af01_117_0.png)

### 步骤 2

While simple, it does get the old maths muscle warmed up. Note that we used a float for the numbers variable. While you can happily use an integer, if you suddenly started to use decimals, you would need to change to a float or a double, depending on the accuracy needed. Run the code and see the results.

![](img/e4c13757d4e90165bf028d9da386af01_117_2.png)

### 步骤 3

Multiplication and division can be applied as such:

```cpp
#include <iostream>
using namespace std;

int main ()
{
    float numbers = 100;

    numbers = numbers * 10; // This multiplies 100 by 10

    cout << numbers << "\n";

    numbers = numbers / 10; // And this divides 1000 by 10

    cout << numbers << "\n";
}
```

![](img/e4c13757d4e90165bf028d9da386af01_117_1.png)

### 步骤 4

Again, execute the simple code and see the results. While not particularly interesting, it’s a start into C++ maths. We used a float here, so you can play around with the code and multiply by decimal places, as well as divide, add and subtract.

![](img/e4c13757d4e90165bf028d9da386af01_117_3.png)

### 步骤 5

The interesting maths content comes when you call upon the C++ Math Library. Within this header are dozens of mathematical functions along with further operations. Everything from computing cosine to arc tangent with two parameters, to the value of PI. You can call the header with:

```cpp
#include <iostream>
#include <cmath>
using namespace std;

int main ()
{

}
```

![](img/e4c13757d4e90165bf028d9da386af01_118_0.png)

### 步骤 6

Start by getting the square root of a number:

```cpp
#include <iostream>
#include <cmath>
using namespace std;

int main ()
{
    float number = 134;

    cout << "The square root of " << number << " is: " << sqrt(number) << "\n";
}
```

![](img/e4c13757d4e90165bf028d9da386af01_118_2.png)

### 步骤 7

Here we created a new float called number and used the sqrt(number) function to display the square root of 134, the value of the variable, number. Build and run the code, and your answer reads 11.5758.

![](img/e4c13757d4e90165bf028d9da386af01_118_4.png)

### 步骤 8

Calculating powers of numbers can be done with:

```cpp
#include <iostream>
#include <cmath>
using namespace std;

int main ()
{
    float number = 12;

    cout << number << " to the power of 2 is " <<
    pow(number, 2) << "\n";
    cout << number << " to the power of 3 is " <<
    pow(number, 3) << "\n";
    cout << number << " to the power of 0.8 is " <<
    pow(number, 0.8) << "\n";
}
```

![](img/e4c13757d4e90165bf028d9da386af01_118_1.png)

### 步骤 9

Here we created a float called number with the value of 12, and the pow(variable, power) is where the calculation happens. Of course, you can calculate powers and square roots without using variables. For example, pow (12, 2) outputs the same value as the first cout line in the code.

![](img/e4c13757d4e90165bf028d9da386af01_118_3.png)

### 步骤 10

The value of Pi is also stored in the cmath header library. It can be called up with the M_PI function. Enter cout << M_PI; into the code and you get 3.14159; or you can use it to calculate:

```cpp
#include <iostream>
#include <cmath>
using namespace std;

int main ()
{
    double area, radius = 1.5;

    area = M_PI * radius * radius;

    cout << area << "\n";
}
```

![](img/e4c13757d4e90165bf028d9da386af01_118_5.png)

## C++ 输入/输出

![](img/e4c13757d4e90165bf028d9da386af01_119_0.png)

> "The best programs are written so that computing machines can perform them quickly, and so that human beings can understand them clearly."
> 
> – Donald E. Knuth
> (Computer scientist, mathematician and author)

There's a satisfying feeling when you program code that asks the user for input, then uses that input to produce something that the user can see. Even if it's simply asking for someone's name, and displaying a personal welcome message, it's a big leap forward.

User interaction, character literals, defining constants, and file input and output are all covered in the following pages. All of which will help you to better understand how a C++ program works.

- 120 User Interaction
- 122 Character Literals
- 124 Defining Constants
- 126 File Input/Output

![](img/e4c13757d4e90165bf028d9da386af01_120_0.png)

## 用户交互

There’s nothing quite as satisfying as creating a program that responds to you. This basic user interaction is one of the most taught aspects of any language and with it you’re able to do much more than simply greet the user by name.

![](img/e4c13757d4e90165bf028d9da386af01_121_0.png)

### 你好，DAVE

You have already used cout, the standard output stream, throughout our code. Now you’re going to be using cin, the standard input stream, to prompt a user response.

### 步骤 1

Anything that you want the user to input into the program needs to be stored somewhere in the system memory, so it can be retrieved and used. Therefore, any input must first be declared as a variable, so it’s ready to be used by the user. Start by creating a blank C++ file with headers.

![](img/e4c13757d4e90165bf028d9da386af01_121_1.png)

### 步骤 2

The data type of the variable must also match the type of input you want from the user. For example, to ask a user their age, you would use an integer like this:

```cpp
#include <iostream>
using namespace std;

int main ()
{
    int age;
    cout << "what is your age: ";
    cin >> age;

    cout << "\nYou are " << age << " years old.\n";
}
```

![](img/e4c13757d4e90165bf028d9da386af01_121_3.png)

### 步骤 3

The cin command works in the opposite way from the cout command. With the first cout line you’re outputting ‘What is your age’ to the screen, as indicated with the chevrons. Cin uses opposite facing chevrons, indicating an input. The input is put into the integer age and called up in the second cout command. Build and run the code.

![](img/e4c13757d4e90165bf028d9da386af01_121_2.png)

### 步骤 4

If you’re asking a question, you need to store the input as a string; to ask the user their name, you would use:

```cpp
#include <iostream>
using namespace std;

int main ()
{
    string name;
    cout << "what is your name: ";
    cin >> name;

    cout << "\nHello, " << name << ". I hope you're well today?\n";
}
```

![](img/e4c13757d4e90165bf028d9da386af01_121_4.png)

### 步骤 5

The principal works the same as the previous code. The user’s input, their name, is stored in a string, because it contains multiple characters, and retrieved in the second cout line. As long as the variable ‘name’ doesn’t change, then you can recall it wherever you like in your code.

![](img/e4c13757d4e90165bf028d9da386af01_122_0.png)

### 步骤 6

You can chain input requests to the user but just make sure you have a valid variable to store the input to begin with. Let’s assume you want the user to enter two whole numbers:

```cpp
#include <iostream>
using namespace std;

int main ()
{
    int num1, num2;

    cout << "Enter two whole numbers: ";
    cin >> num1 >> num2;

    cout << "you entered " << num1 << " and " <<
    num2 << "\n";
}
```

![](img/e4c13757d4e90165bf028d9da386af01_122_1.png)

### 步骤 7

Likewise, inputted data can be manipulated once you have it stored in a variable. For instance, ask the user for two numbers and do some maths on them:

```cpp
#include <iostream>
using namespace std;

int main ()
{
    float num1, num2;

    cout << "Enter two numbers: \n";
    cin >> num1 >> num2;

    cout << num1 << " + " << num2 << " is: " <<
    num1 + num2 << "\n";
}
```

![](img/e4c13757d4e90165bf028d9da386af01_122_2.png)

### 步骤 8

While cin works well for most input tasks, it does have a limitation. Cin always considers spaces as a terminator, so it’s designed for just single words not multiple words. However, getline takes cin as the first argument and the variable as the second:

```cpp
#include <iostream>
using namespace std;

int main ()
{
    string mystr;
    cout << "Enter a sentence: \n";
    getline(cin, mystr);

    cout << "Your sentence is: " << mystr.size() <<
    " characters long.\n";
}
```

![](img/e4c13757d4e90165bf028d9da386af01_122_3.png)

### 步骤 9

Build and execute the code, then enter a sentence with spaces. When you’re done the code reads the number of characters. If you remove the getline line and replace it with cin >> mystr and try again, the result displays the number of characters up to the first space.

![](img/e4c13757d4e90165bf028d9da386af01_122_4.png)

### 步骤 10

Getline is usually a command that new C++ programmers forget to include. The terminating white space is annoying when you can’t figure out why your code isn’t working. In short, it’s best to use getline(cin, variable) in future:

```cpp
#include <iostream>
using namespace std;

int main ()
{
    string name;
    cout << "Enter your full name: \n";
    getline(cin, name);

    cout << "\nHello, " << name << "\n";
}
```

![](img/e4c13757d4e90165bf028d9da386af01_122_5.png)





## 字符字面量

在 C++ 中，字面量是一个定义后在整个代码中保持不变的对象或变量。但是，字符字面量是由反斜杠定义的，例如你在 cout 语句末尾用来表示换行的 \n。

### 转义序列

在类似 cout 语句的场景中使用时，字符字面量也被称为转义序列代码。它们允许你插入引号、警报、换行符等更多内容。

### 步骤 1

创建一个新的 C++ 文件并输入相关头文件：

```cpp
#include <iostream>
using namespace std;
int main ()
{
}
```

![](img/e4c13757d4e90165bf028d9da386af01_123_0.png)

### 步骤 3

如果你想在 cout 语句中插入语音引号，就必须使用反斜杠，因为它本身已经使用了引号：

```cpp
#include <iostream>
using namespace std;
int main ()
{
    cout << "Hello, user. This is how to use \"quotes\".";
}
```

![](img/e4c13757d4e90165bf028d9da386af01_123_1.png)

### 步骤 2

你已经体验过 \n 字符字面量，它会在调用处放置换行。该行：cout << "Hello\n" << "I'm a C++\n" << "Program\n"; 输出三行文本，每行都从上一个 \n 之后开始。

![](img/e4c13757d4e90165bf028d9da386af01_123_2.png)

### 步骤 4

甚至有一个字符字面量可以触发警报。在 Windows 10 中，使用 \a 时会发出通知提示音。尝试这段代码，并调大音量。

```cpp
#include <iostream>
using namespace std;
int main ()
{
    cout << "ALARM! \a";
}
```

![](img/e4c13757d4e90165bf028d9da386af01_123_3.png)

## 实用图表

可供选择的字符字面量（即转义序列代码）有很多。因此，我们认为为你提供一份实用图表会很好，以便在需要插入代码时参考。

| 转义序列代码 | 字符 |
|---|---|
| `\\` | 反斜杠 |
| `\'` | 单引号 |
| `\"` | 双引号（语音标记） |
| `\?` | 问号 |
| `\a` | 警报/警铃 |
| `\b` | 退格 |
| `\f` | 换页 |
| `\n` | 新行 |
| `\r` | 回车 |
| `\t` | 水平制表符 |
| `\v` | 垂直制表符 |
| `\0` | 空字符 |
| `\uxxxx` | Unicode (UTF-8) |
| `\Uxxxxxxxx` | Unicode (UTF-16) |

### Unicode 字符 (UTF-8)

Unicode 字符是跨所有平台标准的符号或字符。例如，版权符号，可以通过键盘输入 Unicode 代码，然后按 ALT+X 来输入。对于版权符号，请输入：00A9 Alt+X。在 C++ 代码中，你会输入：

```cpp
#include <iostream>
using namespace std;
int main ()
{
cout << "\u00A9";
}
```

![](img/e4c13757d4e90165bf028d9da386af01_124_0.png)

### Unicode 字符表

可用 Unicode 字符的完整列表可在 www.unicode-table.com/en/ 上找到。将鼠标悬停在字符上，即可查看在 C++ 中输入的唯一代码。虽然一开始看可能有点令人不知所措，但请将页面加入书签，因为随着你深入学习 C++（以及字符字面量），可能需要不时回来查阅。另外，该表还会显示不同语言的字符，例如藏语或苏丹语。这意味着你的代码可以真正实现通用。

![](img/e4c13757d4e90165bf028d9da386af01_124_1.png)

## 定义常量

常量是代码中的固定值。它们可以是任何基本数据类型，但正如名称所示，它们的值在整个代码中保持不变。在 C++ 中定义常量有两种独立的方法：#define 预处理器和 const。

### #DEFINE

预处理器是编译器在编译代码之前对信息进行预处理的指令。#include 是预处理器，#define 也是。

### 步骤 1

你可以使用 #define 预处理器在代码中定义所需的任何常量。首先创建一个新的 C++ 文件，并包含常规头文件：

```cpp
#include <iostream>
using namespace std;
int main ()
{
}
```

![](img/e4c13757d4e90165bf028d9da386af01_125_0.png)

### 步骤 3

注意定义的常量使用大写字母，将所有常量定义为大写被视为良好的编程实践。这里，赋值分别为 50、40 和 60，让我们来调用它们：

```cpp
#include <iostream>
using namespace std;
#define LENGTH 50
#define WIDTH 40
#define HEIGHT 60
int main ()
{
    cout << "Length is: " << LENGTH << "\n";
    cout << "Width is: " << WIDTH << "\n";
    cout << "Height is: " << HEIGHT << "\n";
}
```

![](img/e4c13757d4e90165bf028d9da386af01_125_1.png)

### 步骤 2

现在假设你的代码中有三个不同的常量：长度、宽度和高度。你可以这样定义它们：

```cpp
#include <iostream>
using namespace std;
#define LENGTH 50
#define WIDTH 40
#define HEIGHT 60
int main ()
{
}
```

![](img/e4c13757d4e90165bf028d9da386af01_125_2.png)

### 步骤 4

构建并运行代码。正如预期，它显示了创建的每个常量的值。值得注意的是，使用 #define 关键字定义常量时不需要分号。

![](img/e4c13757d4e90165bf028d9da386af01_125_3.png)

### 步骤 5

你也可以将其他元素定义为常量。例如，在 cout 语句中不使用 \n 来表示换行，而是可以在代码开头定义它：

```cpp
#include <iostream>
using namespace std;
#define LENGTH 50
#define WIDTH 40
#define HEIGHT 60
#define NEWLINE '\n'
int main ()
{
cout << "Length is: " << LENGTH << NEWLINE;
cout << "Width is: " << WIDTH << NEWLINE;
cout << "Height is: " << HEIGHT << NEWLINE;
}
```

![](img/e4c13757d4e90165bf028d9da386af01_126_0.png)

### 步骤 8

定义常量的另一种方法是使用 const 关键字。将 const 与数据类型、变量和值一起使用：const 类型 变量 = 值。以圆周率 Pi 为例：

```cpp
#include <iostream>
using namespace std;
int main ()
{
const double PI = 3.14159;
cout << "The value of Pi is: " << PI << endl;
}
```

![](img/e4c13757d4e90165bf028d9da386af01_126_1.png)

### 步骤 9

因为你在 main 代码块中使用 const，所以需要在行尾加上分号。两者皆可，只要名称和值不冲突即可，但值得注意的是 #define 不需要内存，因此如果你在固定内存限制下编码，#define 是最佳选择。

![](img/e4c13757d4e90165bf028d9da386af01_126_2.png)

### 步骤 6

构建并执行代码后，其作用与之前完全相同，使用新常量 NEWLINE 在 cout 语句中插入换行。顺便说一句，创建换行常量并不是个好主意，除非你让它比 \n 甚至 endl 命令更短。

![](img/e4c13757d4e90165bf028d9da386af01_126_3.png)

### 步骤 7

定义常量是在代码开头初始化基础值的好方法。你可以定义游戏有三条命，甚至定义 PI 的值，而无需调用 C++ 数学库：

```cpp
#include <iostream>
using namespace std;
#define PI 3.14159
int main ()
{
cout << "The value of Pi is: " << PI << endl;
}
```

![](img/e4c13757d4e90165bf028d9da386af01_126_4.png)

### 步骤 10

const 的工作方式与 #define 非常相似。你可以创建静态整数，甚至换行符：

```cpp
#include <iostream>
using namespace std;
int main()
{
const int LENGTH = 50;
const int WIDTH = 40;
const char NEWLINE = '\n';
int area;
area = LENGTH * WIDTH;
cout << "Area is: " << area << NEWLINE;
}
```

![](img/e4c13757d4e90165bf028d9da386af01_126_5.png)

## 文件输入/输出

标准 iostream 库为 C++ 程序员提供了 cin 和 cout 输入输出功能。但是，要读取和写入文件，你需要使用另一个名为 fstream 的 C++ 库。

### 文件流

fstream 库中用于打开文件、读取和写入文件的两种主要数据类型是 ofstream 和 ifstream。它们的工作原理如下。

### 步骤 1

第一个任务是创建一个新的 C++ 文件，并在常规头文件之外包含新的 fstream 头文件：

```cpp
#include <iostream>
#include <fstream>
using namespace std;
int main ()
{
}
```

![](img/e4c13757d4e90165bf028d9da386af01_127_0.png)

### 步骤 3

我们在步骤 2 的屏幕截图中包含了注释，以帮助你理解过程。你创建了一个名为 name 的字符串来存储用户输入的姓名。你还创建了一个名为 name.txt 的文本文件（使用 ofstream newfile 和 newfile.open 行），询问用户姓名并将其存储，然后将数据写入文件。

![](img/e4c13757d4e90165bf028d9da386af01_127_1.png)

### 步骤 2

首先，向用户询问姓名并将该信息写入文件。你需要常规字符串来存储姓名，并使用 getline 接收用户的输入。

```cpp
#include <iostream>
#include <fstream>
using namespace std;
int main ()
{
    string name;
    ofstream newfile;
    newfile.open("name.txt");
    cout << "Enter your name: " << endl;
    getline(cin, name);
    newfile << name << endl;
    newfile.close();
}
```

### 步骤 4

要读取文件内容并将其输出到屏幕，需要稍微不同的操作。首先，需要创建一个字符串变量来存储文件内容（逐行），然后打开文件，使用 getline 逐行读取文件并将这些行输出到屏幕。最后，关闭文件。

```cpp
string line;
ifstream newfile ("name.txt");
cout << "Contents of the file: " << endl;
getline(newfile, line);
cout << line << endl;
newfile.close();
```

![](img/e4c13757d4e90165bf028d9da386af01_127_2.png)





### 步骤 5

上面的代码非常适合打开只有一两行的文件，但如果有多行该怎么办？这里我们打开了罗伯特·E·霍华德（Robert E Howard）的诗歌《Cimmeria》的文本文件：

```cpp
string line;
ifstream newfile ("c:\\users\\david\\Documents\\Cimmeria.txt");
cout << "Cimmeria, by Robert E Howard: \n" << endl;
while (getline(newfile, line))
cout << line << endl;
newfile.close();
```

![](img/e4c13757d4e90165bf028d9da386af01_128_0.png)

### 步骤 6

你无疑可以看到，我们包含了一个 while 循环，这在几页后会介绍。这意味着，只要文本文件中还有可读取的行，C++ 就会使用 getline 读取它们。一旦所有行都被读取，输出就会显示在屏幕上，文件也会被关闭。

![](img/e4c13757d4e90165bf028d9da386af01_128_1.png)

### 步骤 7

你也可以看到，文本文件 Cimmeria.txt 的位置不在与 C++ 程序相同的文件夹中。当我们创建第一个 name.txt 文件时，它被写入到代码所在的同一文件夹；这是默认行为。要指定另一个文件夹，你需要使用双反斜杠，如字符常量/转义序列代码所示。

![](img/e4c13757d4e90165bf028d9da386af01_128_2.png)

### 步骤 8

正如你所料，你可以将几乎任何内容写入文件，以便在记事本中阅读，或通过 C++ 代码在控制台中读取：

```cpp
string name;
int age;
ofstream newfile;
newfile.open("name.txt");
cout << "Enter your name: " << endl;
getline(cin, name);
newfile << name << endl;
cout << "\nHow old are you: " << endl;
cin >> age;
newfile << age << endl;
newfile.close();
```

![](img/e4c13757d4e90165bf028d9da386af01_128_3.png)

![](img/e4c13757d4e90165bf028d9da386af01_128_4.png)

### 步骤 9

步骤 8 的代码再次有所不同，但仅在添加 age 整数时有所不同。请注意，我们使用了 cin >> age，而不是之前的 getline(cin, variable)。这样做的原因是 getline 函数处理字符串，而不是整数；因此，当你使用的数据类型不是字符串时，请使用标准 cin。

![](img/e4c13757d4e90165bf028d9da386af01_128_5.png)

### 步骤 10

这里有一个练习：看看你能否创建代码，将几个不同的元素写入文本文件。你可以包含用户的姓名、年龄、电话号码等。甚至可以是圆周率 Pi 的值和各种数学元素。这都是很好的练习。

![](img/e4c13757d4e90165bf028d9da386af01_128_6.png)

## 循环与决策

> "程序最重要的属性是它是否实现了用户的意图。"
> - C.A.R. Hoare（计算机科学家，Quicksort 的开发者）

![](img/e4c13757d4e90165bf028d9da386af01_129_0.png)

循环和重复是任何编程语言中最重要的因素之一。良好地使用循环将创建一个完全按照你意图运行的程序，并交付所需的结果，而不会出现问题或错误。

如果没有代码中的循环和决策事件，你的程序将永远无法为用户提供任何选择。正是这种对选择的理解，提升了你作为程序员的技能，并能编写出更好的代码。

- 130 While 循环
- 132 For 循环
- 134 Do... While 循环
- 136 If 语句
- 138 If... Else 语句

## While 循环

While 循环的功能是在某个条件保持为真时重复执行一条语句或一组语句。当 While 循环开始时，它会先测试循环的条件和其中的语句，然后再执行循环的其余部分。

### 真或假？

While 循环是 C++ 代码循环中最流行的形式之一。它们会在条件为真时反复运行循环内的代码。一旦条件为假，代码将正常继续。

### 步骤 1

清除你迄今所做的一切，创建一个新的 C++ 文件。目前不需要任何额外的头文件，因此按常规添加标准头文件：

```cpp
#include <iostream>
using namespace std;

int main ()
{

}
```

![](img/e4c13757d4e90165bf028d9da386af01_131_0.png)

### 步骤 3

首先你需要创建一个条件，因此使用一个名为 num 的变量并将其值设为 1。现在创建 while 循环，声明只要 num 小于 30，循环就为真。在循环中，num 的值会被显示并加 1，直到它大于 30。

![](img/e4c13757d4e90165bf028d9da386af01_131_1.png)

### 步骤 2

创建一个简单的 while 循环。输入以下代码，构建并运行（我们在屏幕截图中添加了注释）：

```cpp
{
 int num = 1;

 while (num < 30 )
 {
   cout << "Number: " << num << endl;
   num = num + 1;
 }

 return 0;
}
```

![](img/e4c13757d4e90165bf028d9da386af01_131_2.png)

### 步骤 4

我们在这里介绍了一些新元素。第一个是 while 循环的开始和结束花括号。这是因为我们的循环是一个复合语句，即一组语句；请注意，while 语句后面没有分号。你现在还有 return 0，这是结束代码的一种简洁且首选的方式。

```cpp
int num = 1; // Create the condition

while (num < 30 ) // The condition remains true While num is less than 30
{
  cout << "Number: " << num << endl; // Displays the current value of num
  num = num + 1; // Adds 1 to the value of num
}

return 0; // Correctly closes the code and finishes the program
```

### 步骤 5

如果你不需要看到 num 值不断增加，你可以省略复合 while 语句，而是直接将 num 自身相加直到达到 30，然后显示该值：

```cpp
{
 int num = 1;

 while (num < 30 )
   num++;

 cout << "Number: " << num << endl;

 return 0;
}
```

### 步骤 6

重要的是要记住，不要在 while 语句末尾添加分号。为什么呢？嗯，正如你所知，分号代表 C++ 代码行的结束。如果你在 while 语句末尾放置一个分号，你的循环将永远卡住，直到你关闭程序。

![](img/e4c13757d4e90165bf028d9da386af01_132_0.png)

### 步骤 7

在我们的示例中，如果执行代码，num 的值将是 1，如 int 语句所设置。当代码遇到 while 语句时，它读取当 1 小于 30 的条件为真时，循环。分号关闭了该行，因此循环重复；但它永远不会给 num 加 1，因为它不会继续执行复合语句。

![](img/e4c13757d4e90165bf028d9da386af01_132_1.png)

### 步骤 8

你可以操纵 while 语句，根据循环内的代码显示不同的结果。例如，要逐字阅读诗歌《Cimmeria》，你将输入：

```cpp
#include <iostream>
#include <fstream>
using namespace std;
int main ()
{
   string word;
   ifstream newfile ("C:\\users\\david\\Documents\\Cimmeria.txt");
   cout << "Cimmeria, by Robert E Howard: \n" << endl;
   while (newfile >> word)
   {
      cout << word << endl;
   }
   return 0;
}
```

### 步骤 9

你可以进一步扩展代码，使诗歌的每个单词每秒出现一次。为此，你需要引入一个新库 <windows.h>。这是一个仅适用于 Windows 的库，在其中你可以使用 Sleep() 函数：

```cpp
#include <iostream>
#include <fstream>
#include <windows.h>
using namespace std;
int main ()
{
   string word;
   ifstream newfile ("C:\\users\\david\\Documents\\Cimmeria.txt");
   cout << "Cimmeria, by Robert E Howard: \n" << endl;
   while (newfile >> word)
   {
      cout << word << endl;
      Sleep(1000);
   }
   return 0;
}
```

![](img/e4c13757d4e90165bf028d9da386af01_132_2.png)

### 步骤 10

Sleep() 以毫秒为单位工作，因此 Sleep(1000) 是一秒，Sleep(10000) 是十秒，以此类推。将睡眠函数（及其所需的头文件）与 while 循环相结合，使你能够编写一些有趣的倒计时代码。

```cpp
#include <iostream>
#include <windows.h>
using namespace std;
int main ()
{
   int a = 10;
   while (a != 0)
   {
      cout << a << endl;
      a = a - 1;
      Sleep(1000);
   }
   cout << "\nBlast Off!" << endl;
   return 0;
}
```



## For 循环

在某些方面，for 循环的工作方式与 while 循环非常相似，尽管其结构不同。for 循环分为三个阶段：初始化器、条件和增量步骤。一旦设置完成，循环就会重复自身，直到条件变为假。

## 循环的循环

for 循环的初始化阶段只执行一次，这设置了循环的引用点。循环会计算条件以判断其为真还是假，然后执行增量。随后循环重复第二和第三阶段。

### 步骤 1

创建一个新的 C++ 文件，包含标准头文件：

```cpp
#include <iostream>
using namespace std;
int main ()
{
}
```

### 步骤 2

从简单开始，创建一个从 1 计数到 30 的 for 循环，并在每次增量时将值显示到屏幕上：

```cpp
{
//For Loop Begins
for( int num = 1; num < 30; num = num +1 )
{
cout << "Number: " << num << endl;
}
return 0;
}
```

### 步骤 3

在了解 for 循环的过程时，首先创建一个名为 num 的整数并将其赋值为 1。接下来，设置条件，在此例中是 num 小于 30。最后一个阶段是创建增量；这里是 num 的值加 1。

```cpp
{
//For Loop Begins
for( int num = 1; num < 30; num = num +1 )
```

### 步骤 4

循环之后，你在花括号（大括号）中创建了一个复合语句，用于显示整数 num 的当前值。每次 for 循环重复自身时，即循环的第二和第三阶段，它会加 1，直到条件 <30 为假。随后循环结束，代码继续，并以 return 0 干净地结束。

### 步骤 5

在 C++ 中，for 循环是一个相当整洁的包，全部包含在其自身的括号内，而循环外的其他元素如下所示。如果你想创建一个 10 秒倒计时，可以使用：

```cpp
#include <iostream>
#include <windows.h>
using namespace std;
int main ()
{
//For Loop Begins
for( int a = 10; a != 0; a = a -1 )
{
cout << a << endl;
Sleep(1000);
}
cout << "\nBlast Off!" << endl;
return 0;
}
```

### 步骤 6

使用倒计时代码时，不要忘记包含 windows.h 库，以便可以使用 Sleep 命令。构建并运行代码；在命令控制台中，你可以看到数字 10 到 1 每秒倒计时一次，直到达到零并出现 Blast Off!。

### 步骤 9

以下是一个 for 循环示例，用于显示用户输入数字的乘法表。对学生很有用：

```
{
int n;
cout << "Enter a number to view its times table: ";
cin >> n;
for (int i = 1; i <= 12; ++i) {
    cout << n << " x " << i << " = " << n * i << endl;
}
return 0;
}
```

### 步骤 7

当然，你可以在 for 循环中包含更多内容，包括一些用户输入：

```
int i, n, fact = 1;
cout << "Enter a whole number: ";
cin >> n;
for (i = 1; i <= n; ++i) {
    fact *= i;
}
cout<< "\nFactorial of "<< n <<" = "<< fact << endl;
return 0;
```

### 步骤 10

整数 i 的值可以从 12 扩展到你想要的任何数字，在此过程中显示一个非常大的乘法表（或一个小的）。当然，for 循环中的数据类型不必是整数；只要有效，它就可以工作。

```
for ( float i = 0.00; i < 1.00; i += 0.01)
{
    cout << i << endl;
}
return 0;
```

### 步骤 8

步骤 7 的代码在构建并运行时，会要求输入一个数字，然后通过 for 循环显示该数字的阶乘。用户的数字存储在整数 n 中，随后是循环。整数 i 用于检查条件是否为真或假，每次加 1 并将其与用户的数字 n 进行比较。

## Do... While 循环

do... while 循环与 for 或 even while 循环略有不同。for 和 while 都在循环开始处（或循环顶部，如果你愿意）设置并检查条件的状态。然而，do... while 循环与 while 循环类似，但它在循环底部检查条件。

## DO 循环

do... while 循环的好处是它保证至少运行一次。其结构是：do，后跟语句，while 条件为真。它的工作原理如下。

### 步骤 1

从一个新的空白 C++ 文件开始，输入标准头文件：

```
#include <iostream>
using namespace std;
int main ()
{

}
```

### 步骤 3

现在，让我们看看 do... while 循环的结构。首先创建一个名为 num 的整数，值为 1。现在 do... while 循环开始。循环体内的代码至少执行一次，然后检查条件是否为真或假。

```
// Create integer with the value of 1
int num = 1;

// Do... While loops begins
do
{
    cout << "Number: " << num << endl; // Display the current value of num
    num = num + 1; // Adds 1 to the value of num
}
while (num < 30 ); // Tests the condition of num (true or false)
```

### 步骤 2

从一个简单的数字计数开始：

### 步骤 4

如果条件为真，则执行循环。这会持续到条件为假。当条件被表达为假时，循环终止，代码继续。这意味着你可以创建一个循环，代码会持续运行直到用户输入某个字符。

```
{
int num = 1;

do
{
    cout << "Number: " << num << endl;
    num = num + 1;
}
while (num < 30 );

return 0;
}
```

### 步骤 5

如果你想编写代码，将用户输入的数字相加，直到用户输入零：

```
{
float number, sum = 0.0;
cout << "***** Program to execute a Do... While loop continuously *****" << endl;
cout << "\nEnter 0 to stop and display the sum of all the numbers entered\n" << endl;
cout << "\n-------------------------------------------\n" << endl;
do {
cout<<"\nPlease enter a number: ";
cin>>number;
sum += number;
}
while(number != 0.0);
cout<<"Total sum of all numbers: "<<sum;
return 0;
}
```

### 步骤 8

最后，while 语句检查变量 number 的条件。如果用户输入了零，则循环终止；否则它会无限继续。当用户最终输入零时，会显示 sum 的值，即所有用户输入的总值。随后循环和程序结束。

### 步骤 9

使用之前使用过的倒计时和 Blast Off! 代码，do... while 循环看起来如下：

```
{
int a = 10;
do
{
cout << a << endl;
a = a - 1;
}
while ( a != 0 );
cout << "\nBlast Off!" << endl;
return 0;
}
```

### 步骤 6

步骤 5 的代码工作原理如下：分配了两个浮点变量，number 和 sum，两者值均为 0.0。有一组简短的用户说明，然后 do... while 循环开始。

```
{
float number, sum = 0.0;
cout << "***** Program to execute a Do... While loop continuously *****" << endl;
cout << "\nEnter 0 to stop and display the sum of all the numbers entered\n" << endl;
cout << "\n-------------------------------------------\n" << endl;
```

### 步骤 7

在此示例中，do... while 循环要求用户输入一个数字，该数字被分配给浮点变量 number。计算步骤使用第二个浮点变量 sum，每次用户输入新值时，它都会添加 number 的值。

```
do {
cout << "\nPlease enter a number: ";
cin >> number;
sum += number;
```

### 步骤 10

使用 do... while 循环的主要优势在于它是退出条件循环；而 while 循环是入口控制循环。因此，如果你的代码需要一个至少执行一次的循环（例如，用于检查游戏中的生命数量），那么 do... while 循环非常合适。





## If 语句

决策语句 ‘if’ 可能是任何编程语言中最常用的语句之一，无论是 C++、Python、BASIC 还是其他任何语言。它代表代码中的一个分支点：如果某个条件为真，则执行此操作；如果为假，则执行那个操作。

### 仅使用 IF

if 语句在其语句中使用布尔表达式。如果布尔表达式为真，则执行语句中的代码。否则，则改为执行语句后的代码。

- ### 步骤 1
  首先，像往常一样，创建一个新的 C++ 文件并输入相关的标准头文件：

  ```cpp
  #include <iostream>
  using namespace std;
  int main ()
  {
  ```

  ![](img/e4c13757d4e90165bf028d9da386af01_137_0.png)

- ### 步骤 2
  当你使用基于数字的条件时，if 最容易解释：

  ```cpp
  {
  int num = 1;
  if ( num < 30 )
  {
  cout << "The number is less than 30." << endl;
  }
  cout << "Value of number is: " << num << endl;
  return 0;
  }
  ```

- ### 步骤 3
  这里发生了什么？首先，创建了一个名为 num 的整数并赋值为 1。接下来是 if 语句，在此示例中，我们指示代码：如果 num 的值（即条件）小于 30，则应执行花括号内的代码。

  ![](img/e4c13757d4e90165bf028d9da386af01_137_1.png)

- ### 步骤 4
  第二条 cout 语句显示 num 的当前值，程序安全终止。如果将 num 的初始值从 1 改为 31，很容易看出 if 语句的工作原理。

  ![](img/e4c13757d4e90165bf028d9da386af01_137_2.png)

  ![](img/e4c13757d4e90165bf028d9da386af01_137_3.png)

- 步骤 5
  当你将值更改为 30 以上的任何值，然后构建并运行代码时，你会看到输出到屏幕的唯一一行是第二条 cout 语句，显示 num 的当前值。这是因为初始 if 语句为假，因此它忽略了花括号内的代码。

  ![](img/e4c13757d4e90165bf028d9da386af01_138_0.png)

- 步骤 7
  步骤 6 中的代码简单但有效。首先，我们创建了一个名为 temp 的浮点数变量，然后是一个 do...while 循环，提示用户输入当前温度。

  ```cpp
  {
      float temp;

      do
      {
          cout << "\nEnter the temperature (or -10000 to exit): " << endl;
          cin >> temp;
      }
  ```

- 步骤 6
  你可以在 do...while 循环中包含一个 if 语句。例如：

  ```cpp
  {
      float temp;

      do
      {
          cout << "\nEnter the temperature (or -10000 to exit): " << endl;
          cin >> temp;
          if (temp <= 0 )
          {
              cout << "\nBrrrrr, it's really cold!" << endl;
          }
          if (temp > 0 )
          {
              cout << "\nAt least it's not freezing!" << endl;
          }
      } while ( temp != -10000 );
      cout << "\nGood bye\n" << endl;
      return 0;
  }
  ```

- 步骤 8
  第一个 if 语句检查用户输入的值是否小于或等于零。如果是，则输出 'Brrrr, it's really cold!'。否则，如果输入大于零，则代码输出 'At least it's not freezing!'。

  ```cpp
  do
  {
      cout << "\nEnter the temperature (or -10000 to exit): " << endl;
      cin >> temp;
      if (temp <= 0 )
      {
          cout << "\nBrrrrr, it's really cold!" << endl;
      }
      if (temp > 0 )
      {
          cout << "\nAt least it's not freezing!" << endl;
      }
  }
  ```

- 步骤 9
  最后，如果用户输入值 -10000（这冷得不可能，因此是不现实的值），do...while 循环将终止，并向屏幕显示友好的 'Good bye'。

  ```cpp
  {
      float temp;

      do
      {
          cout << "\nEnter the temperature (or -10000 to exit): " << endl;
          cin >> temp;
          if (temp <= 0 )
          {
              cout << "\nBrrrrr, it's really cold!" << endl;
          }
          if (temp > 0 )
          {
              cout << "\nAt least it's not freezing!" << endl;
          }
      } while ( temp != -10000 );
      cout << "\nGood bye\n" << endl;
      return 0;
  }
  ```

  ![](img/e4c13757d4e90165bf028d9da386af01_138_1.png)

- 步骤 10
  正确使用 if 非常强大。只需记住，如果条件为真，则代码执行花括号内的内容。否则，它会继续其欢快的进程。看看你还能用 if 和循环组合想出什么。

  ![](img/e4c13757d4e90165bf028d9da386af01_138_2.png)

## If...Else 语句

在代码中使用 if 语句有一种更好的方法，即 if...else。if...else 的工作方式与标准 if 语句非常相似。如果布尔表达式为真，则执行花括号内的代码。否则，则改用下一组花括号内的代码。

### 如果是，否则否

在 if...else 语句中，根据结果可以执行两段代码。一旦你习惯了它的结构，就很容易可视化。

### 步骤 1

从一个新的 C++ 文件和标准头文件开始：

```cpp
#include <iostream>
using namespace std;
int main ()
{
}
```

![](img/e4c13757d4e90165bf028d9da386af01_139_0.png)

### 步骤 3

代码的第一行创建了一个名为 num 的整数并赋值为 1。if 语句检查 num 的值是否小于三十，如果是，则向控制台输出 "The number is less than 30!"。

![](img/e4c13757d4e90165bf028d9da386af01_139_1.png)

### 步骤 2

让我们扩展上一页 If 语句中的代码：

```cpp
{
int num = 1;
if ( num < 30 )
{
cout << "The number is less than 30!" << endl;
}
else
{
cout << "The number is greater than 30!" << endl;
}
return 0;
}
```

![](img/e4c13757d4e90165bf028d9da386af01_139_2.png)

### 步骤 4

if 的 else 伴随语句检查数字是否大于 30，如果是，则向控制台显示 "The number is greater than 30!"；最后，代码圆满终止。

![](img/e4c13757d4e90165bf028d9da386af01_139_3.png)

### 步骤 5

你可以更改代码中 num 的值，也可以通过要求用户输入一个值来改进代码：

```cpp
{
int num;
cout << "Enter a number: ";
cin >> num;
if ( num < 30 )
{
cout << "The number is less than 30!" << endl;
}
else
{
cout << "The number is greater than 30!" << endl;
}
return 0;
}
```

### 步骤 6

代码的工作方式与你预期的相同，但如果你想在用户输入数字 30 时显示某些内容，该怎么办？试试这个：

```cpp
{
   int num;
   cout << "Enter a number: ";
   cin >> num;
   if ( num < 30 )
   {
      cout << "The number is less than 30!" << endl;
   }
   else if ( num > 30 )
   {
      cout << "The number is greater than 30!" << endl;
   }
   else if ( num == 30 )
   {
      cout << "The number is exactly 30!" << endl;
   }
   return 0;
}
```

![](img/e4c13757d4e90165bf028d9da386af01_140_0.png)

### 步骤 7

代码中的新增内容称为嵌套 if...else 语句。这允许你检查多个条件。在此示例中，如果用户输入小于 30、大于 30 或正好是 30 的数字，则会向他们呈现不同的结果。

![](img/e4c13757d4e90165bf028d9da386af01_140_1.png)

### 步骤 8

你可以进一步创建一个双人数字猜谜游戏。首先创建变量：

```cpp
int num, guess, tries = 0;
cout << "****** Two-player number guessing game ******" << endl;
cout << "\nPlayer One, enter a number for Player Two to guess: " << endl;
cin >> num;
cout << string(50, '\n');
```

### 步骤 9

cout << string(50, '\n') 行会清除屏幕，这样玩家二就看不到输入的数字。现在你可以创建一个 do...while 循环，并与 if...else 一起使用：

```cpp
do
{
   cout << "\nPlayer Two, enter your guess: ";
   cin >> guess;
   tries++;
   if (guess > num)
   {
      cout << "\nToo High!\n" << endl;
   }
   else if (guess < num)
   {
      cout << "\nToo Low!\n" << endl;
   }
   else if (guess == num)
   {
      cout << "Well done! You got it in " << tries << " guesses!" << endl;
   }
} while (guess != num);
return 0;
```

![](img/e4c13757d4e90165bf028d9da386af01_140_2.png)

### 步骤 10

找一个第二个玩家，然后构建并运行代码。玩家一输入要猜的数字，然后玩家二可以猜尽可能多的次数来猜中正确数字。想让它更难吗？也许可以使用小数。

![](img/e4c13757d4e90165bf028d9da386af01_140_3.png)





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

#### 步骤 1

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

#### 步骤 2

进入终端会话并创建一个名为 batpy 的新目录（mkdir batpy）。将 Bash 脚本保存为 batpy.sh，并从终端使用以下命令使脚本可执行：chmod +x batpy.sh。

![](img/e4c13757d4e90165bf028d9da386af01_144_3.png)

#### 步骤 3

现在创建一个新的 Python 文件，并输入以下内容：
import os
n = os.environ['firstname']
print("Your name is... ", n)
将 Python 代码保存为 batpy1.py。

![](img/e4c13757d4e90165bf028d9da386af01_144_4.png)

#### 步骤 4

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

### BBC（The Beeb）

![](img/e4c13757d4e90165bf028d9da386af01_145_2.png)

BASIC 的问题在于，在多个 8 位平台上存在大量不同的版本，每个版本在核心 BASIC 函数之外都有其独特的元素。随 Commodore 64 附带的 BASIC 与 ZX Spectrum 或 Atari 家用电脑上的 BASIC 不同，这是由于每个系统的硬件不同。然而，公认的 80 年代最佳、可能也是最广泛使用的 BASIC 形式之一是 BBC BASIC。

BBC BASIC 用于 Acorn BBC Micro 系列计算机，采用基于 MOS 6502 的处理器技术。它是 BASIC 最快速的实现之一，并且得益于内联汇编器，当时的开发者还能够为不同的处理器类型编写代码，例如 Zilog Z80 —— 这是一种出现在 ZX Spectrum 以及许多街机机器中的 CPU。

BBC Micro 由 Acorn Computers 设计和制造——这家公司在历史上负责创建了 ARM CPU，该处理器几乎用于每一部 Android 手机和平板电脑，以及智能电视、机顶盒等设备。BBC Micro 诞生于英国政府寻求在全国范围内用于教育的计算机平台的时代。多家公司投标，但最终因其坚固性、可升级性和教育潜力，被选中的正是 BBC 的计算机素养计划（BBC Micro）。因此，BBC Micro，或亲切地称为 Beeb，成为了 80 年代占据主导地位的教育计算机。

### BeebEm

当然，你可以在 eBay 上搜索一台可用的 BBC Micro 来玩耍，这会很有趣。但是，为了尝试一些复古代码，我们将使用目前可用的最佳 BBC Micro 模拟器之一：BeebEm。

BeebEm 最初由 戴夫·吉尔伯特 于 1994 年为 UNIX 开发，后来移植到 Windows。它现在由 迈克·怀亚特 和 乔恩·韦尔奇 开发，他们维护该模拟器的 Mac 版本，因此可用于 Windows 10、Linux 和 macOS 以及其他平台。

如果你使用 Windows 10，只需导航到 http://www.mkw.me.uk/beebem/index.html，并下载主屏幕上显示的 BeebEM414.exe。





![](img/e4c13757d4e90165bf028d9da386af01_146_0.png)

## 50 print

BBC BASIC 还具有一些有趣的内置功能，例如 PI 的值：

```
1 REM Area of a circle
2 CLS
20 Input "Enter the radius: " r
30 let area = PI*r*r
40 print "The area of your circle is: "; area
50 print ""
```

下载后，启动可执行文件并按照屏幕上的说明进行安装。Linux 用户可以在以下网址找到安装文件以及完整说明：http://beebem-unix.bbcmicro.com/download.html。MacOS 用户可以从以下网址获取所需的一切：http://www.g7jjf.com/。

## BBC BASIC

安装并启动后，BeebEm 将显示默认的 BBC 系统启动画面，并伴随几声提示音。那些在 80 年代曾在英国学校上学的人肯定会记得这个设置。

![](img/e4c13757d4e90165bf028d9da386af01_146_1.png)

在 BASIC 中，我们使用行号来确定哪些代码行按顺序运行。例如，要在屏幕上打印内容，我们可以输入：

```
10 print "hello"
```

输入上述内容后，按 Enter 键，然后输入：

```
run
```

![](img/e4c13757d4e90165bf028d9da386af01_146_2.png)

当然，我们还可以扩展代码，加入变量、多行打印语句等等：

```
1 CLS
10 Input "Hello, what's your name? " n$
20 print
30 print "Hi, " n$ " I hope you're well today."
```

输入 RUN 来执行代码，你也可以输入 LIST 来查看已输入的代码。

![](img/e4c13757d4e90165bf028d9da386af01_146_3.png)

如你所见，变量的处理方式与 Python 非常相似，单独的一条 print 语句会显示一个空行，而 CLS 会清除屏幕——这与 Python 中配合 OS 模块的用法以及在 Windows 运行时的情况类似。我们还可以进行一些数学运算，并操作变量：

```
1 CLS
10 input "how old are you? " a
20 print
30 if a > 40 print "You're over 40 years old."
40 if a < 40 print "You're under 40 years old."
```

你会注意到，带有美元符号（$）的变量表示字符串，变量后面没有后缀或带有井号（#）表示浮点小数；整数带有 % 字符，字节带有 & 符号。第 50 行 Print 后面的单引号表示一个空行，每个单引号对应一个空行，而第 1 行的 REM 是注释，因此会被 BASIC 编译器忽略。

![](img/e4c13757d4e90165bf028d9da386af01_146_4.png)

毋庸置疑，使用 BBC BASIC 既能学到很多知识，又能玩得开心。这是一个适合雨天的项目，也是向孩子们展示的有趣内容——这就是我们 80 年代的玩法，孩子们！

你可以访问多个网站来学习 BBC BASIC，例如 http://archive.retro-kit.co.uk/bbc.nvg.org/docs.php3.html。看看你能用 BBC BASIC 或其他适用于不同系统的 BASIC 类型创造出什么，并告诉我们你的成果。

## 其他系统

当然，你不必局限于 BBC Micro 来玩转一些复古代码。如果你是用 Commodore 64 长大的，可以尝试 VICE，即 C64 模拟器。同样，ZX Spectrum 也有大量适用于各种现代系统的优秀模拟器可供玩耍。事实上，多年来生产的几乎每一台 8 位或 16 位机器都能找到模拟器。每个模拟器都有其独特的视角和编码细节，所以不妨找几个试试，看看你能创造出什么。

![](img/e4c13757d4e90165bf028d9da386af01_146_5.png)

## 文本动画

只需一些简单的文本和少量 Python 知识，你就能做出令人惊讶的东西。结合你已学到的内容，我们可以从命令行创建一些有趣的动画效果。

### 最终倒计时

![](img/e4c13757d4e90165bf028d9da386af01_147_0.png)

一直数到 10。这需要一些时间，但最终是值得的。当然，你也可以采取不同的方法，亲自设计数字。

过程的下一步是初始化代码设置并启动倒计时：

```
### Initialise settings
start = 10
message = ">>  BLAST OFF!!  <<"
### Start the countdown
for counter in range(start, 0, -1):
    if counter == 10:
        ten()
    elif counter == 9:
        nine()
    elif counter == 8:
        eight()
    elif counter == 7:
        seven()
    elif counter == 6:
        six()
    elif counter == 5:
        five()
    elif counter == 4:
        four()
    elif counter == 3:
        three()
    elif counter == 2:
        two()
    elif counter == 1:
        one()
    time.sleep(1)
os.system('cls' if os.name == 'nt' else 'clear')
```

让我们从一些示例代码开始，这些代码将显示从十开始的大型倒计时，然后清除屏幕并显示一条消息。代码本身很简单，但很长。你需要先导入 OS 和 Time 模块，然后开始创建显示数字的函数：

```
def one ():
    print("""
    111111
    1.....1
    1.....1
    1.....1
    1.....1
    1.....1
    1.....1
    1.....1
    1.....1
    1.....1
    111.....111
    111.....111
    111.....111
    11111111111
    """)
def two ():
    print("""
    2222222222222
    2.....2.....2.....2
    2.....2.....2.....2
    2.....2.....2.....2
    2.....2.....2.....2
    2.....2.....2.....2
    2222.....222
    22.....2222
    22.....2222
    2.....2.....2
    2.....2.....2
    2.....2.....2
    2222222222222
    """)
def three ():
    print("""
    3333333333333
    3.....3.....3.....3
    3.....3.....3.....3
    3.....3.....3.....3
    3.....3.....3.....3
    3333333.....3.....3
    3.....3.....3.....3
    3.....3.....3.....3
    3.....3.....3.....3
    3333333333333
    """)
```

最后，我们可以添加消息显示：

```
### Display the message
print("v^^v^^v^^v^^v^^v^^v^^v^^v^^v^^v^^v")
print("<    >")
print(message)
print("<    >")
print("v^^v^^v^^v^^v^^v^^v^^v^^v^^v^^v^^v")
print("\n\n\n")
```

完整代码可以在我们的代码仓库中查看：https://bdmpublications.com/code-portal，你可以自由将其复制到自己的 Python IDLE 中并按需使用。最终效果相当不错，值得添加到你自己的 Python 游戏或演示文稿中。

![](img/e4c13757d4e90165bf028d9da386af01_147_1.png)

要扩展代码或使其更易于使用，你可以始终将数字函数放在自己的 Python 代码中，例如将其命名为 Count.py，然后在名为 Countdown.py 的新 Python 文件开头导入 Count，同时导入 OS 和 Time 模块：

```
import os
import time
import count
```

接下来，你需要在倒计时部分指定导入的代码：

```
### Start the countdown
for counter in range(start, 0, -1):
    if counter == 10:
        count.ten()
    elif counter == 9:
        count.nine()
    elif counter == 8:
        count.eight()
    elif counter == 7:
        count.seven()
    elif counter == 6:
        count.six()
    elif counter == 5:
        count.five()
    elif counter == 4:
        count.four()
    elif counter == 3:
        count.three()
    elif counter == 2:
        count.two()
    elif counter == 1:
        count.one()
```

这将从导入的 Count.py 中提取函数并将其打印到屏幕上。

### 火箭发射

在之前的倒计时示例基础上，我们可以创建一个动画火箭，在打印“Blast Off!!”消息后发射。该代码大致如下：

```
def Rocket():
    distanceFromTop = 20
    while True:
        os.system('cls' if os.name == 'nt' else 'clear')
        print("\n" * distanceFromTop)
        print("\n \\\n")
        print("\n ||\n")
        print("\n ||\n")
        print("\n //\\ \n")
        time.sleep(0.2)
        os.system('cls' if os.name == 'nt' else 'clear')
        distanceFromTop -= 1
        if distanceFromTop < 0:
            distanceFromTop = 20
### Launch Rocket
Rocket()
```

这里我们创建了一个名为 Rocket 的新函数，它利用 distanceFromTop 变量，产生类似 ASCII 火箭起飞并向上滚动的效果。

要使用它，请将其添加到之前的倒计时代码末尾，并在“Blast Off!!”消息末尾添加以下行：

```
print("\n\n\n\n\n")
input("Press Enter to launch rocket...")
```

这样可以先显示你的消息，然后当用户按下 Enter 键时，火箭就会发射。

同样，完整代码可以在代码仓库中找到：https://bdmpublications.com/code-portal。

### 滚动骰子

除了火箭动画及其倒计时之外，另一种有趣的基于文本的动画是滚动骰子。

滚动骰子可以作为冒险游戏中的绝佳动画，玩家掷骰子以查看自己的得分与敌人相比如何。掷出最高点数者赢得该回合，输者的生命值会随之下降。这是一种古老的战斗序列，主要用于《龙与地下城》桌游和《战斗奇幻》小说中，但效果很好。

制作骰子滚动动画所需的代码如下：

```
import os
import time
from random import randint
die = [" \n0 \n "] #1
die.append(" 0\n \n0 ") #2
die.append("0 \n0 \n0 ") #3
die.append("0 0\n \n0 0") #4
die.append("0 0\n0 \n0 0") #5
die.append("0 0\n0\n0 0") #6
def dice():
    for roll in range(0,15):
        os.system('cls' if os.name == 'nt' else 'clear')
        print("\n")
        number = randint(0,5)
        print(die[number])
        time.sleep(0.2)
### Main Code Begins
dice()
```

你可能需要调整 0 的条目，以便让虚拟骰子上的点对齐。完成后，你就可以将此函数添加到冒险游戏代码中，并在你的角色或情况需要运气、战斗或机会掷骰子元素时调用它。

![](img/e4c13757d4e90165bf028d9da386af01_148_0.png)





## 创建加载屏幕

如果你想为你的 Python 代码添加一些额外的东西，不妨考虑加入一个加载屏幕。加载屏幕是一段简短的介绍，或一幅艺术作品，会在代码主体部分之前出现。

### 加载

![](img/e4c13757d4e90165bf028d9da386af01_149_0.png)

回到80年代，在8位家用计算机时代，加载屏幕常用于在游戏从磁带加载时显示游戏封面。图像通常会逐行加载自身，然后在加载光栅条在屏幕边缘舞动时自行填充颜色。

加载屏幕是整体包装的一部分，也是让玩家投入到整个游戏体验中的重要环节。一些加载屏幕带有动画，或在游戏加载时显示剩余时间的倒计时，而另一些甚至还包含某种可玩的小游戏。关键在于：加载屏幕不仅是计算机历史中艺术性的一部分，更是即将运行的程序的介绍。虽然如今加载屏幕在现代游戏中可能已不再常见，但我们仍可以将它们加入到自己的 Python 内容中。无论是为了好玩，还是为了增添一点复古风格的趣味。

### 屏幕

在 Python 中创建加载屏幕非常简单。你有几种可选方案：可以创建一个 tkinter 窗口并显示图像，稍作停顿后再启动主代码，或者选择基于控制台的 ASCII 艺术版本，逐行加载。让我们来看看后者，了解它的工作原理。

首先你需要一些 ASCII 艺术，可以在网上查找大量示例，或使用图片转 ASCII 艺术转换器将你拥有的任何图片转换为 ASCII。得到 ASCII 艺术后，将其放入新建文件夹中的一个普通文本文件里。

保存文件，暂且将其命名为 screens.txt。

### 冒险时光

在加载屏幕中使用 ASCII 艺术、文本图像的一个好例子是编写文本冒险游戏时。一旦你确立了故事、创建了角色、事件等等，就可以轻松地将一些设计精良的 ASCII 艺术融入你的游戏。想象在游戏中遇到一条龙，并以 ASCII 形式显示它的形象。然后你可以逐行加载图像，并继续编写其余的冒险代码。这绝对值得一试，肯定会为你的游戏增添一些额外的趣味。

### 代码

启动 Python，将以下代码输入到新文件中：

```python
import os
import time
def loading_screen(seconds):
    screens=open("screens.txt", 'r')
    for lines in screens:
        print(lines, end='')
        time.sleep(seconds)
    screens.close()
#Main Code Start
os.system('cls' if os.name == 'nt' else 'clear')
loading_screen(.5)
print ("\nYour code begins here...")
```

```python
percent = (loading * 100) // seconds
print("\n")
print("Loading...")
print("<" + ("-" * loading) + (" " * (seconds - loading)) + "> " + str(percent) + "%")
print("\n")
time.sleep(1)
os.system('cls' if os.name == 'nt' else 'clear')
#Main Code Start
loading_bar(10)
print ("\nYour code begins here...")
```

这段代码非常简单：导入 OS 和 Time 模块，然后创建一个名为 loading_screen 的 Python 函数，带有 (seconds) 选项。在函数内部，以只读方式打开包含 ASCII 艺术的文本文件，并创建一个 For 循环来逐行读取文本文件。接下来，打印这些行——顺便说一句，lines, end="" 元素会去除文本文档中的换行符，如果没有它，你最终会得到双倍行距的显示。加入以秒为单位的计时，并关闭文本文件缓冲区。

代码的最后部分，#Main Code Start，是你清除屏幕（Windows 上为 CLS，Linux 和 macOS 上为 Clear）并调用函数的地方，同时输出每行写入屏幕所需等待的秒数——在这里，是 0.5 秒。

将代码保存为 screens.py，放入命令提示符或终端中执行。屏幕将被清除，文本文件中的 ASCII 艺术将逐行加载，从而创建加载屏幕效果。

![](img/e4c13757d4e90165bf028d9da386af01_150_0.png)

正在加载...

![](img/e4c13757d4e90165bf028d9da386af01_150_1.png)

另一种受欢迎的介绍屏幕是简单的加载动画，显示“加载中”字样，随后跟随一些字符和程序加载的百分比。虽然你的 Python 代码加载可能不需要太长时间，但这种效果很有趣。

在 Python 中创建一个新文件，输入以下代码：

```python
import os
import time
def loading_bar(seconds):
    for loading in range(0,seconds+1):
```

这段代码的工作方式与之前的非常相似，区别在于它不是从文本文件读取，而是运行一个 for 循环，打印“Loading...”，随后跟随某种动画，以及一个百分比计数器；每秒清除屏幕并显示新结果。它很简单，是的，但在设计上相当有效。

### 合二为一

如何将我们刚才看过的两个元素结合起来？让我们先从 Loading... 进度条开始，然后是加载屏幕。之后，你可以加入自己的代码并继续你的程序。以下是代码：

```python
import os
import time
def loading_bar(seconds):
    for loading in range(0,seconds+1):
        percent = (loading * 100) // seconds
        print("\n")
        print("Loading...")
        print("<" + ("-" * loading) + (" " * (seconds - loading)) + "> " + str(percent) + "%")
        print("\n")
        time.sleep(1)
        os.system('cls' if os.name == 'nt' else 'clear')
def loading_screen(seconds):
    screens=open("screens.txt", 'r')
    for lines in screens:
        print(lines, end='')
        time.sleep(seconds)
    screens.close()
#Main Code Start
loading_bar(10)
os.system('cls' if os.name == 'nt' else 'clear')
loading_screen(.5)
print ("\nYour code begins here...")
```

你当然可以在代码中随时随地调用这些函数，它们会按预期在开头显示。请记住，将 ASCII 文本文件放在与 Python 代码相同的文件夹中，或者在代码的 screens=open("screens.txt", 'r') 部分指向文本文件的位置。

## 使用 Python 追踪国际空间站

在过去十年左右的众多惊人人类成就中，国际空间站名列前茅。各国之间的这一 incredible 合作，在太空中进行着至关重要的实验，同时也对我们自己的星球进行观察。

### 勇往直前...

![](img/e4c13757d4e90165bf028d9da386af01_151_0.png)

确实，国际空间站是我们大多数人认为的合作所能成就的值得借鉴的典范。NASA 等机构在国际空间站上使用大量 Python 代码，帮助自动化例程，并充当中间链接，将一种语言的代码翻译成另一种语言，再转换为人类可读的格式。如果你正在考虑从事太空事业，那么学习 Python 是必备技能。虽然我们无法向你透露国际空间站所使用代码的所有细节，但我们可以看一个有趣的 Python 脚本，它将追踪国际空间站，显示船上宇航员的数量，每五秒更新一次空间站的当前纬度和经度，同时显示你当前的纬度和经度。在单个屏幕上显示所有这些信息可能会变得有点杂乱，因此在此示例中，我们将把所有这些细节分布在三个屏幕上：一个文本文档窗口——显示宇航员和你当前的纬度和经度，一个命令行（或终端窗口）——显示国际空间站绕地球运行时不断更新的纬度和经度，以及一个最终的大窗口，显示世界地图，并附带一个代表国际空间站的图标，该图标会随着其运行而更新。感兴趣吗？继续阅读。

### 图形

首先，我们需要获取一张世界地图和一张国际空间站图片，用作图标，该图标将根据空间站在地表移动时的位置进行更新。在此处快速搜索“世界地图”会有所帮助。寻找一张相当大的地图，我们在这个示例中使用的是 1280 x 700，并且最好带有国家名称——如果你是在与年轻人一起使用，这有助于将国家形状与名称对应起来。

![](img/e4c13757d4e90165bf028d9da386af01_151_1.png)

![](img/e4c13757d4e90165bf028d9da386af01_151_2.png)

![](img/e4c13757d4e90165bf028d9da386af01_151_3.png)

接下来，寻找一个国际空间站图标。由于这将是国际空间站位置的图形表示，我们需要图片足够小，以免淹没地图上的位置，但又要足够醒目，以便在地图加载时能看见。我们选择了一个 32 x 22 像素的图片。如果你找不到这么小的图片，也不必太担心，你可以随时在 Paint 或 GIMP 等图像编辑应用中调整大小。

由于我们将使用 tkinter 的组件 Turtle，下载的图片需要转换为 GIF，因为这是默认且推荐的图像格式。你可以轻松在网上查找转换器，但在 Windows 10 中使用 Paint，或使用跨平台的 GIMP，都足够了。





![](img/e4c13757d4e90165bf028d9da386af01_152_0.png)

在图片编辑器应用中加载图片，选择“另存为”，分别将其命名为 map 和 iss，并点击 GIF 作为图片格式。请记住，在将 ISS 图片保存为 GIF 之前，也要调整其大小。

## 代码

这里使用的代码利用一个开源 API（应用程序编程接口）来在线检索关于国际空间站状态的实时数据。API 通过提供程序员可以提取并在其自身代码中与之交互的原始数据，使应用程序能够相互通信。在此例中，所涉及的 API 是一个基于 Web 的原始数据集合，以 JSON（JavaScript 对象表示法）格式存储——这是一个易于访问和使用的数据交换接口。

为了让 Python 能够与提供的 JSON 数据进行交互，它需要使用 urllib.request 和 json 模块。我们还将使用一个名为 geocoder 的新模块，该模块将根据用户的 IP 地址获取其当前纬度和经度。两个 JSON API 位于：http://api.open-notify.org/astros.json 和 http://api.open-notify.org/iss-now.json。其中一个包含关于国际空间站上宇航员的数据，另一个包含关于国际空间站当前经纬度位置的数据。

![](img/e4c13757d4e90165bf028d9da386af01_152_1.png)

![](img/e4c13757d4e90165bf028d9da386af01_152_2.png)

让我们先将代码分解成易于消化的小块：

```python
import json, turtle, urllib.request, time, webbrowser
import geocoder # need to pip install geocoder for your lat/long to work.
```

首先，我们需要导入代码中使用的模块：json、turtle、urllib.request、time 和 webbrowser。json 和 urllib.request 模块处理从 API 提取的数据，turtle 将显示图形，而 time 你已经了解。webbrowser 模块将在默认文本文件应用程序中打开文本文件——尽管其名称可能暗示其他含义。geocoder 模块是一个新元素，你需要使用以下命令安装它：pip install geocoder。Geocoder 可以根据用户的 IP 地址检索其位置，因为每个 ISP 都会有一个特定地理位置的 IP。

```python
#Retrieve the names of all the astronauts currently on board the ISS, and own lat/long - write to a file and display
url = "http://api.open-notify.org/astros.json"
response = urllib.request.urlopen(url)
result = json.loads(response.read())
a=open("iss.txt","w")
a.write("There are currently " + str(result["number"]) + " astronauts on the ISS:\n\n")
people = result["people"]
for p in people:
    a.write(p["name"] + " - on board" + "\n")
g=geocoder.ip('me') # need to pip install geocoder, and import as in the headers above
a.write("\nYour current Lat/Long is: " + str(g.latlng)) # prints your current lat/long in the text file.
a.close()
webbrowser.open("iss.txt")
```

本节将使用 json 和 urllib.request 模块从包含国际空间站上宇航员姓名的 API 提取数据。然后它将创建一个名为 iss.txt 的新文本文件，在其中写入“国际空间站上目前有 X 名宇航员...”并按姓名列出他们。本节的第二部分将使用 geocoder 模块根据你的 IP 地址检索当前纬度和经度，并将该信息写入包含宇航员姓名的文本文件末尾。最后一行，webbrowser.open("iss.txt") 将使用 webbrowser 模块在系统默认的文本文件阅读应用程序中打开并显示新写入的文本文件。

```python
#Setup world map in Turtle
screen = turtle.Screen()
screen.setup(1280, 720)
screen.setworldcoordinates(-180, -90, 180, 90)
#Load the world map image
screen.bgpic("map.gif")
screen.register_shape("iss.gif")
iss = turtle.Turtle()
iss.shape("iss.gif")
iss.setheading(45)
iss.penup()
```

代码的这一部分设置了包含世界地图和国际空间站图标的图形窗口。首先，我们使用本教程开始时下载的世界地图图像的分辨率（1280 x 720）来设置 turtle 屏幕。screen.setworldcoordinates 语法将标记屏幕的边界，创建画布四个角的 x 和 y 坐标，以便国际空间站图标可以在世界地图上自由移动，并在到达边缘时自动回绕到另一侧。国际空间站图标被设置为 turtle 笔形状，移动时呈 45 度角。

```python
while True:
    #Load the current status of the ISS in real-time
    url = "http://api.open-notify.org/iss-now.json"
    response = urllib.request.urlopen(url)
    result = json.loads(response.read())

    #Extract the ISS location
    location = result["iss_position"]
    lat = location["latitude"]
    lon = location["longitude"]

    #Output Latitude and Longitude to the console
    lat = float(lat)
    lon = float(lon)
    print("\nLatitude: " + str(lat))
    print("Longitude: " + str(lon))

    #Update the ISS location on the map
    iss.goto(lon, lat)
    #refresh every 5 seconds
    time.sleep(5)
```

以下是完整的代码：

```python
import json, turtle, urllib.request, time, webbrowser
import geocoder # need to pip install geocoder for your lat/long to work.

#Retrieve the names of all the astronauts currently on board the ISS, and own lat/long - write to a file and display
url = "http://api.open-notify.org/astros.json"
response = urllib.request.urlopen(url)
result = json.loads(response.read())
a=open("iss.txt","w")
a.write("There are currently " + str(result["number"]) + " astronauts on the ISS:\n\n")

people = result["people"]

for p in people:
    a.write(p["name"] + " - on board" + "\n")

g=geocoder.ip('me') # need to pip install geocoder, and import as in the headers above
a.write("\nYour current Lat/Long is: " + str(g.latlng)) # prints your current lat/long in the text file.
a.close()
webbrowser.open("iss.txt")

#Setup world map in Turtle
screen = turtle.Screen()
screen.setup(1280, 720)
screen.setworldcoordinates(-180, -90, 180, 90)
#Load the world map image
screen.bgpic("map.gif")
screen.register_shape("iss.gif")
iss = turtle.Turtle()
iss.shape("iss.gif")
iss.setheading(45)
iss.penup()

while True:
    #Load the current status of the ISS in real-time
    url = "http://api.open-notify.org/iss-now.json"
    response = urllib.request.urlopen(url)
    result = json.loads(response.read())

    #Extract the ISS location
    location = result["iss_position"]
    lat = location["latitude"]
    lon = location["longitude"]

    #Output Latitude and Longitude to the console
    lat = float(lat)
    lon = float(lon)
    print("\nLatitude: " + str(lat))
    print("Longitude: " + str(lon))

    #Update the ISS location on the map
    iss.goto(lon, lat)
    #refresh every 5 seconds
    time.sleep(5)
```

现在是代码的最后一部分：这里我们从国际空间站状态 API 收集位置数据，提取 JSON 文件中的纬度和经度元素。然后代码将纬度和经度数据打印到控制台/终端，将数据从浮点数转换为字符串以便正确打印。最后一部分将使用纬度和经度作为变量 lat 和 lon，每五秒更新一次地图上的国际空间站图标。

![](img/e4c13757d4e90165bf028d9da386af01_153_0.png)

在系统中创建一个新文件夹，命名为 ISSTrack（例如），并将两个图形文件以及 Python 代码本身放入其中。

## 运行代码

最好从命令行或终端执行此代码。清理桌面，进入命令行并导航到保存代码和两个图形文件的位置。使用以下命令之一启动代码：python ISSTrack.py 或 Python3 ISSTrack.py（取决于你的系统以及你为 Python 代码命名的文件）。

代码将与你已打开的命令行窗口一起启动两个额外窗口。一个将是包含宇航员姓名以及你当前纬度和经度的文本文件，另一个将是带有国际空间站图标的世界地图，图标位于国际空间站当前轨道所在的位置。命令行窗口将开始滚动显示国际空间站不断变化的纬度和经度。

![](img/e4c13757d4e90165bf028d9da386af01_154_0.png)





## 使用文本文件制作动画

Python中的动画可以使用Tkinter和Pygame等模块来处理，不过，实现不错的最终效果不止一种。通过一些巧妙的文本文件读取代码，我们可以创建命令行动画。

### ASCII动画

假设你想创建一个动画ASCII“生日快乐”Python脚本，让“Happy”和“Birthday”这两个词交替出现。具体做法如下。

### 步骤 1

首先，我们需要创建一些类ASCII文本，访问 http://patorjk.com/software/taag。这是一个由Patrick Gillespie创建的在线文本转ASCII生成器。首先在文本框中输入Happy，结果将在主窗口中显示。你可以使用文本框旁边的下拉菜单更改字体；我们选择了Big。

![](img/e4c13757d4e90165bf028d9da386af01_155_0.png)

### 步骤 2

现在，在你电脑的Python代码目录中创建一个文件夹（暂时命名为Test），然后打开Windows 10电脑上的记事本，或者如果你使用的是Linux，则打开当前安装的文本编辑器。点击ASCII生成器网页底部的“选择并复制”按钮，将内容粘贴到文本编辑器中。

![](img/e4c13757d4e90165bf028d9da386af01_155_2.png)

### 步骤 3

将文本文件保存为1.txt（你可以随意命名，但目前为方便起见，1.txt就足够了）。将文件保存在新创建的Test文件夹中。保存后，对单词“Birthday”执行完全相同的操作。你可以从ASCII生成器中选择新字体，或添加额外字符，准备好后，将文件保存为2.txt。

![](img/e4c13757d4e90165bf028d9da386af01_155_1.png)

### 步骤 4

打开Python并创建一个新文件。在这个示例中，我们需要导入OS和Time模块，然后添加一行代码来清除屏幕上的任何内容。如果你使用的是Windows，则使用CLS命令；如果是Linux，则使用Clear命令。我们可以创建一个简单的if/else语句来处理该命令。

![](img/e4c13757d4e90165bf028d9da386af01_155_3.png)

### 步骤 5

接下来，我们需要创建一个要打开的文本文件名列表，然后在终端中打开它们进行显示。

```python
filenames = ["1.txt", "2.txt"]
frames = []
for name in filenames:
    with open(name, "r", encoding="utf8") as f:
        frames.append(f.readlines())
```

![](img/e4c13757d4e90165bf028d9da386af01_156_0.png)

### 步骤 6

打开文本文件时我们使用了UTF8标准，因为作为文本文件中的文本，ASCII艺术通常需要将文件保存为UTF兼容格式——这是由于所使用的字符。现在我们可以添加一个循环来显示1.txt，然后是2.txt，在显示每个文件后清除屏幕，从而创造出动画的错觉。

![](img/e4c13757d4e90165bf028d9da386af01_156_1.png)

### 步骤 7

将Python代码保存在与文本文件相同的文件夹中，然后进入终端或命令提示符。导航到相关文件夹，并输入命令：

```
python NAME.py
```

其中NAME是你保存的Python代码的任意名称。

![](img/e4c13757d4e90165bf028d9da386af01_156_3.png)

### 步骤 8

以下是完整代码：

```python
import os, time
os.system('cls' if os.name == 'nt' else 'clear')
filenames = ["1.txt", "2.txt"]
frames = []
for name in filenames:
    with open(name, "r", encoding="utf8") as f:
        frames.append(f.readlines())
for i in range(10):
    for frame in frames:
        print("".join(frame))
        time.sleep(1)
        os.system('cls' if os.name == 'nt' else 'clear')
```

### 步骤 9

从代码中的循环可以看出，我们使用了与之前相同的CLS和Clear if/else语句。同样，如果你在Windows上运行，OS模块将使用CLS命令；否则，如果你使用的是Linux或Mac，Clear命令将正确工作。如果你愿意，也可以改用Try/Except语句。

![](img/e4c13757d4e90165bf028d9da386af01_156_2.png)

### 步骤 10

你可以通过添加系统/终端颜色来让事情变得更有趣一些。你需要查找想要的颜色的系统代码。我们示例中的代码将Windows命令行变为黑色背景上的绿色文本，然后在代码结束时将其改回黑色背景上的白色文本。无论如何，这都是你Python代码的一个有趣补充。

![](img/e4c13757d4e90165bf028d9da386af01_156_4.png)

## 常见编码错误

当你开始做一件新事物时，难免会犯错误，这纯粹是由于缺乏经验，而这些错误本身就是伟大的老师。然而，即使是专家也会偶尔出错。关键是尽可能从中学习。

### X=错误，打印Y

程序员需要注意许多陷阱，多到无法在此一一列举。能够识别错误并修复它，就是你开始进入更高级领域、成为更好程序员的时候。每个人都会犯错，即使是拥有三十多年经验的程序员也是如此。从这些基本的常见错误中学习，有助于打下更好的编程基础。

### 小块学习

能像《黑客帝国》电影中的尼奥一样工作该多好。只需请求，你的操作员将其加载到你的记忆中，你就能立刻了解关于该主题的一切。遗憾的是，我们做不到。第一个主要陷阱是有人试图学习太多、太快。所以，要分小块学习编程，并花时间。

![](img/e4c13757d4e90165bf028d9da386af01_157_0.png)

### 简单变量

为变量起有意义的名称是消除常见编码错误的必须。使用字母表中的字母是可以的，但当代码指出x变量有问题时会发生什么呢？将变量命名为lives、money、player1等并不太困难。

```
var points = 1023;
var lives = 3;
var totalTime = 45;
write("Points: "+points);
write("Lives: "+lives);
write("Total Time: "+totalTime+" secs");
write("--------------------------------");
var totalScore = 0;
write("Your total Score is: "+totalScore);
```

### //注释

使用注释。这是一个简单的概念，但给代码加注释可以在你下次查看时节省很多麻烦。插入注释行可以帮助你快速筛选出导致问题的代码部分；如果你需要审查一段旧代码，这也很有用。

```
orig += 2;
target += 2;
--n;
}
#endif
if (n == 0)
return;
// Loop unrolling. Here be dragons.
// (n & (~3)) is the greatest multiple of 4 r
// In the while loop ahead, orig will move ov
// increments (4 elements of 2 bytes) .
// end marks our barrier for not falling outs
char const * const end = orig + 2 * (n & (~3)
// See if we're aligned for writing in 64 or
#if ACE_SIZEOF_LONG == 8 &&
!((defined( amd64 ) || defined( x86_64
```

### 提前规划

虽然一大早醒来决定编写一个经典文本冒险游戏很棒，但如果没有一个好的计划，这并不总是实际可行的。小段代码可以在不经过太多思考和规划的情况下编写，但更长、更深入的代码需要一个良好的工作计划来遵循，并帮助解决错误。

![](img/e4c13757d4e90165bf028d9da386af01_157_1.png)

## 用户错误

用户输入往往是代码中令人瘫痪的错误。例如，当用户本应输入年龄数字时，却输入了字母。通常，用户在输入中输入的内容过多，会溢出某些内部缓冲区，从而导致代码崩溃。要注意用户输入，并明确说明需要他们提供什么。

```
Enter an integer number
aswdfdsf
You have entered wrong input
s
You have entered wrong input
!"£$%^&*
You have entered wrong input
sdfsdf213213123
You have entered wrong input
123234234234234234
You have entered wrong input
12
the number is: 12
Process returned 0 (0x0)   execution time : 21.495 s
Press any key to continue.
```

## 备份

始终备份你的工作，并为所做的任何更改创建次要备份。如果有良好的备份可以回退，那么当出问题时，错误是可以纠正的。从你中断的地方开始，比从头开始要容易得多。

![](img/e4c13757d4e90165bf028d9da386af01_158_0.png)

## 不要重复造轮子

你很容易花几天时间试图弄明白一段代码以实现给定结果，这令人沮丧且往往浪费时间。虽然自己解决问题同样有成就感，但通常同样的代码在互联网上的某个地方已经存在。不要试图重复造轮子，看看是否有人已经先做过了。

![](img/e4c13757d4e90165bf028d9da386af01_158_1.png)

## 安全数据

如果你编写代码来处理用户名和密码或其他此类敏感数据，请确保数据不是明文。学习如何创建一个函数来加密敏感数据，然后再将其输入到可以传输或存储数据的例程中，以防止他人查看。

![](img/e4c13757d4e90165bf028d9da386af01_158_2.png)

## 求助！

寻求帮助是我们大多数人过去都曾挣扎过的事情。我们请求帮助的人会嘲笑我们吗？我是在浪费每个人的时间吗？默默忍受是一种常见的错误。但是，只要你以正确的方式提问，遵守任何论坛规则并保持礼貌，那么你的问题就不愚蠢。

![](img/e4c13757d4e90165bf028d9da386af01_158_3.png)

## 数学

如果你的代码进行多次计算，则需要确保其背后的数学是可靠的。有成千上万的例子表明，程序基于糟糕的数学编码提供了错误数据，这可能会产生灾难性的影响，具体取决于代码设定的功能。简而言之，请仔细检查你的代码公式。

```
set terminal x11
set output
rmax = 5
max = 100
complex (x, y) = x * {i, 0} + y * {0, 1}
mandel (x, y, n) = abs (z) > rmax || n == 100? n : mandel (x, y, z + complex (x, y), n + 1)
set xrange [-0.5:0.5]
set yrange [-0.5:0.5]
set size square
set samples 200
set isosample 200
set pm3d map
set palette rgbformulae 33,13,10
z = #F
b= #F
plot mandel(-a/100,-b/100,complex(x,y,0)) notitle
```



## Python 初学者常见错误

Python 是一门相对容易上手的语言，初学者有充足的空间找到编程的感觉。然而，与其他任何编程语言一样，很容易犯一些会导致代码无法运行的常见错误。

### DEF 初学者(MISTAKES=10)

以下是大多数初学者容易犯的十个常见 Python 编程错误。能够识别这些错误将为你未来省去许多麻烦。

### 版本

这增加了初学者进入编程时已经面临的困惑，Python 有两个可供下载和使用的活跃语言版本。有 Python 2.7.x 版本和 Python 3.6.x 版本。3.6.x 版本是最新的，也是我们推荐开始学习的版本。但是，2.7.x 版本的代码并不总是与 3.6.x 版本的代码兼容，反之亦然。

![](img/e4c13757d4e90165bf028d9da386af01_159_0.png)

### 缩进、制表符和空格

Python 在显示代码时使用精确的缩进。缩进表示该部分的代码是上一条语句的一部分，而不是与代码的其他部分相关联的内容。使用四个空格来创建缩进，而不是 Tab 键。

```
MOVESPEED = 11
MOVE = 1
SHOOT = 15

### set up counting
score = 0

### set up font
font = pygame.font.SysFont('calibri', 50)

def makelayer():
    player = pygame.Rect(370, 635, 60, 25)
    return player

def maininvaders(invaders):
    y = 0
    for i in invaders:
        i = 0
        for j in range(11):
            invader = pygame.Rect(75+x, 75+y, 50, 20)
            i.append(invader)
            x += 60
        y += 60
    return invaders

def makewalls(walls):
    wall1 = pygame.Rect(60, 520, 120, 30)
    wall2 = pygame.Rect(246, 520, 120, 30)
    wall3 = pygame.Rect(432, 520, 120, 30)
    wall4 = pygame.Rect(618, 520, 120, 30)
    walls = [wall1, wall2, wall3, wall4]
```

### 互联网

每个程序员都曾在某个时候上网复制一些代码插入到自己的程序中。使用他人代码本身没有问题，但在盲目地在自己的电脑上运行之前，你需要知道代码是如何工作的以及它的作用是什么。

![](img/e4c13757d4e90165bf028d9da386af01_159_1.png)

### 注释

我们再次提到注释。它是编程中一个非常重要的因素，即使你是唯一会查看代码的人，你也需要添加注释来说明发生了什么。这是丢失生命的函数吗？写个注释来帮助你，或任何其他人，了解发生了什么。

```
### set up pygame
pygame.init()
mainClock = pygame.time.Clock()

### set up the window
width = 800
height = 700
screen = pygame.display.set_mode((width, height), 0, 32)
pygame.display.set_caption('caption')

### set up movement variables
moveLeft = False
moveRight = False
moveUp = False
moveDown = False

### set up direction variables
DOWNLEFT = 1
DOWNRIGHT = 3
```

### 计数循环

请记住，在 Python 中，循环不会计算 range 中指定的最后一个数字。因此，如果你希望循环从 1 计数到 10，则需要使用：

```
n = list(range(1, 11))
```

这将返回 1 到 10。

![](img/e4c13757d4e90165bf028d9da386af01_160_0.png)

### 冒号

初学者常忘在结构化语句末尾添加冒号，例如：

```
class Hangman:
def guess(self, letter):
```

诸如此类。冒号是分隔代码的标志，并创建后续代码所属的缩进。

![](img/e4c13757d4e90165bf028d9da386af01_160_1.png)

### 区分大小写

Python 是一种区分大小写的编程语言，因此你需要检查分配的任何变量。例如，Lives=10 是一个与 lives=10 不同的变量，在代码中调用错误的变量可能会导致意外结果。

![](img/e4c13757d4e90165bf028d9da386af01_160_2.png)

### 运算符

使用错误的运算符也是常见的错误。例如，在对两个值进行比较时，你需要使用相等运算符（双等号，==）。使用单个等号（=）是赋值运算符，它将值赋给变量（例如，lives=10）。

![](img/e4c13757d4e90165bf028d9da386af01_160_3.png)

### 括号

每个人都会忘记在语句末尾添加应该加上的那个额外括号。Python 依赖于程序中闭合括号与打开括号数量相等，因此代码中的任何错误都可能是由于你忘记数括号造成的；包括方括号。

![](img/e4c13757d4e90165bf028d9da386af01_160_4.png)

### 操作系统

为多个平台编写代码很困难，尤其是当你开始使用操作系统的外部命令时。例如，如果你的代码需要清除屏幕，那么在 Windows 上你会使用 cls，而在 Linux 上你需要使用 clear。你需要通过捕获错误并发出替代命令来解决这个问题。

![](img/e4c13757d4e90165bf028d9da386af01_160_5.png)

## C++ 初学者常见错误

C++ 开发者可能会遇到许多陷阱，尤其是因为这是一门更复杂且往往难以掌握的语言。初学者需要一步步学习 C++，并在继续之前消化所学内容。

### VOID(C++, 错误)

诚然，不仅仅是 C++ 初学者会犯我们在这些页面上概述的那种错误，即使是经验丰富的程序员也难免偶尔出错。以下是一些应尽量避免的常见问题。

### 未声明的标识符

一个常见的 C++ 错误，坦白说也是大多数编程语言的常见错误，就是当你尝试输出一个不存在的变量时。在屏幕上显示 x 的值没问题，但前提是你已经告诉编译器 x 的初始值是什么。

![](img/e4c13757d4e90165bf028d9da386af01_161_0.png)

### STD 命名空间

引用标准库在初学者的代码中很常见，但如果你漏掉了语句中的 std:: 元素，代码在编译时会出错。你可以通过添加来解决这个问题：

```
using namespace std;
```

放在 #include 部分下方，之后就可以直接使用 cout、cin 等等。

![](img/e4c13757d4e90165bf028d9da386af01_161_1.png)

### 分号

请记住，C++ 程序的每一行都必须以分号结尾。如果没有，编译器会将缺少分号的行与下一行带有分号的行视为同一行。这在尝试编译时会造成各种问题，所以不要忘记分号。

![](img/e4c13757d4e90165bf028d9da386af01_161_2.png)

### GCC 或 G++

如果你在 Linux 上编译，无疑会遇到 gcc 和 g++。简而言之，gcc 是 GNU 编译器集合（或曾经被称为 GNU C 编译器），而 g++ 是编译器的 GNU ++（C++ 版本）。如果你在编译 C++，则需要使用 g++，因为会使用不正确的编译器驱动程序。

![](img/e4c13757d4e90165bf028d9da386af01_161_3.png)

### 注释（再次）

确实，从不在代码中添加注释的错误又回来了。正如我们之前所抱怨的，代码中缺乏可读的标识符使得回顾代码的工作原理变得非常困难，无论是对你自己还是对他人。多使用注释。

```
#include <iostream>
#include <vector>
#include <algorithm>
using namespace std;

int main()
{
	vector<double> v;
	double d;
	while((cin>>d) v.push_back(d); // read elements
	if (!cin.eof()) // check if input failed
		cerr << "Format error\n"; // error return
		return 1;
	}
	cout << "read " << v.size() << " elements\n";
	reverse(v.begin(),v.end());
	cout << "elements in reverse order\n";
	for (int i = 0; i<v.size(); ++i) cout << v[i] << '\n';
	return 0; // success return
}
```

### 引号

缺少引号是各级用户都容易犯的错误。请记住，引号需要将字符串以及任何将输出到屏幕或文件的内容括起来，例如。大多数编译器错误都是由于代码中缺少引号造成的。

![](img/e4c13757d4e90165bf028d9da386af01_162_0.png)

### 额外分号

虽然每行 C++ 代码末尾都需要分号，但这条规则也有例外。分号需要位于每个完整语句的末尾，但有些代码行不是完整语句。例如：

- #include
- if 语句
- switch 语句

如果听起来令人困惑，不用担心，编译器会告诉你哪里出错了。

```
// Program to print positive number entered by the user
// If user enters negative number, it is skipped

#include <iostream>
using namespace std;

int main()
{
	int number;
	cout << "Enter an integer: ";
	cin >> number;

	// checks if the number is positive
	if ( number > 0)
	{
		cout << "You entered a positive integer: " << number << endl;
	}

	cout << "This statement is always executed.";
	return 0;
}
```

### 过多的花括号

花括号，或称花括号，是代码块周围的开始和结束标记。因此，每个 { 都必须有一个 }。在编写代码时，很容易漏掉或多写其中一个对应的花括号；通常是在文本编辑器中编写时，因为 IDE 会自动为你添加它们。

```
#include <iostream>
using namespace std;

int main()
{
	int x;
	string mystring = "This is a string!\n";
	cout << "What's the value of x? ";
	cin >> x;
	cout << x;
	{
		cout << "\\n\\n";
		cout << mystring;
	}
}
```

### 初始化变量

在 C++ 中，变量默认不会初始化为零。这意味着如果你创建一个名为 x 的变量，它可能会被赋予 0 到 18,446,744,073,709,551,616 之间的随机数，这在方程中使用可能会很困难。创建变量时，先给它赋值为零：x=0。

```
#include <iostream>
using namespace std;

int main()
{
	int x;
	x=0;
	cout << x;
}
```

### A.OUT

在 Linux 上编译时的一个常见错误是编译后忘记为 C++ 代码命名。在终端中编译时，你输入：

```
g++ code.cpp
```

这会编译 code.cpp 文件中的代码并创建一个可以通过 ./a.out 执行的 a.out 文件。但是，如果 a.out 中已经有代码，它会被覆盖。使用：

```
g++ code.cpp -o nameofprogram
```

![](img/e4c13757d4e90165bf028d9da386af01_162_1.png)




# 从新手到专家，掌握你的技术

要继续了解更多关于树莓派与编程的内容，请访问我们的网站：www.bdmpublications.com

### 免费技术指南

![](img/e4c13757d4e90165bf028d9da386af01_163_0.png)

![](img/e4c13757d4e90165bf028d9da386af01_163_1.png)

![](img/e4c13757d4e90165bf028d9da386af01_163_2.png)

![](img/e4c13757d4e90165bf028d9da386af01_163_3.png)

![](img/e4c13757d4e90165bf028d9da386af01_163_4.png)

### 技术指南独家优惠

- 印刷版与数字版
- 包含最新更新
- 逐步教程与指南
- 由 BDM 专家制作

![](img/e4c13757d4e90165bf028d9da386af01_163_5.png)

![](img/e4c13757d4e90165bf028d9da386af01_163_6.png)

### 此外还有特别优惠和奖励内容

当您订阅我们的月度通讯时！

## 今天就在 Readly 上发现更多我们的完整手册...

- 完整 iPhone 11 手册
- 完整 iPhone 11 Pro 手册
- 完整 iPhone 11 Pro Max 手册
- 完整 iPhone iOS 13 手册
- 完整 iPadOS 手册
- 完整 Instagram 手册
- 完整 WhatsApp 手册
- 完整云计算手册
- 完整 Android 手册
- 完整 Samsung Galaxy 手册
- Essential AppleUser 杂志
- Essential AppleUser 杂志
- 完整互联网安全手册
- 完整 Windows 10 手册
- 完整 GoPro 手册
- 完整摄影手册
- 完整黑白摄影手册
- 完整户外摄影手册
- 完整风景摄影手册
- 完整 Lightroom 手册
- Photoshop Lightroom 老年版
- 黑白摄影 老年版
- Mac 老年版
- Samsung Galaxy 老年版
- 智能手机与平板电脑 老年版

# 学习编程：C++ 与 Python

学习编程是你在这个不断变化的数字世界中可以采用的最有用的技能之一。发现代码如何影响、驱动和控制计算的方方面面，可以带来更好的职业前景、精通 IT，以及更好地理解我们的设备如何与外部世界通信。

《学习编程：C++ 与 Python》将带你使用当今最实用且强大的两种编程语言，经历学习编程的初级阶段。Python 是一种完美的初学者语言：易于学习，同时又高效有效。C++ 是编程的强力引擎，有了它，你可以创造出伟大的事物。

那么，加入我们，一起开始学习如何编程吧。

![](img/e4c13757d4e90165bf028d9da386af01_165_0.png)

### Python

Python 可以在网站的后台找到，帮助控制从互联网到 NASA、国际空间站上的一切。它是一种简单但极其高效的编程语言，你可以在几小时内学会基础知识。掌握 Python，你就掌握了 AI、大数据和互联网的未来。

### Python 的威力

在此部分，你将学习如何使用 Python 众多命令和例程中的核心选项来创建自己的代码，并可对其进行扩展和改进，以应用于现实世界。我们将探讨使用变量、用户输入、循环、Python 模块，甚至 Python 图形。

### C++

Windows、macOS、Linux、PlayStation 和 Xbox 游戏，它们都有一个共同点：每个的核心都在于 C++ 代码。C++ 功能强大、速度快，可以控制技术中一些更复杂的元素。难怪 C++ 是就业市场上最抢手的编程语言之一。从这里开始你的 C++ 冒险之旅，看看它会带你去往何方。

### 使用 C++ 进行开发

了解如何安装 C++ IDE 和编译器，如何开始使用 C++ 编码，并掌握字符串、数据类型、用户交互、文件输入和输出、循环以及决策制定概念等元素。本书将帮助你迈出 C++ 的第一步。

### 继续编程

我们为你准备了一些精彩的编程项目，供你深入钻研。包括可将变量从命令行传递给 Python 的代码、使用 ASCII 艺术制作的动画、用于实时追踪国际空间站的代码，甚至还有一些复古编程，带来一点老派乐趣，在《学习编程：C++ 与 Python》中，每个人都能找到适合自己的内容。
