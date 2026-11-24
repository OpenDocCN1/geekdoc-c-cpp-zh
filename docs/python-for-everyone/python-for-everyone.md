# 人人学 Python






![](img/750b92790cdabe8df976962ba8bc905d_0_0.png)


![](img/750b92790cdabe8df976962ba8bc905d_0_1.png)

## 变量和常量定义

| 名称 | 初始值 |
|------|---------------|
| cansPerPack | 6 |
| CAN_VOLUME | 0.335 |

常量使用大写

## 数学函数

- abs(x) 绝对值 |x|
- round(x) 四舍五入到最接近的整数
- max(x1, x2, ...) 参数中的最大值
- min(x1, x2, ...) 参数中的最小值
- 来自 math 模块：
  - sqrt(x) x 的平方根
  - trunc(x) 截断为整数
  - sin(x), cos(x), tan(x) x 的正弦、余弦、正切
  - degrees(x), radians(x) 转换为角度或弧度
  - log(x), log(x, base) 自然对数，以 base 为底的对数

## 导入

```
from math import sqrt, log
```

## 条件语句

```
if floor >= 13:
    actualFloor = floor - 1
elif floor > 0:
    actualFloor = floor
else:
    print("Floor negative")
```

## 循环语句

```
while balance < TARGET:
    year = year + 1
    balance = balance * (1 + rate / 100)
for value in values:
    sum = sum + value
```

## 函数定义

```
def cubeVolume(sideLength):
    volume = sideLength ** 3
    return volume
```

## 选定运算符及其优先级

- [] 序列元素访问
- ** 乘幂
- * // % 乘法、除法、向下取整除法、余数
- + - 加法、减法
- < <= >= > == != in 比较和成员关系
- not or and 布尔运算符

## 字符串

```
s = "Hello"
len(s) The length of the string: 5
s[1] The character with index 1: "e"
s + "!!" Concatenation: Hello!!
s * 2 Replication: "HelloHello"
s.upper() Yields "HELLO"
s.replace("e", "3") Yields "H3llo"
```

## 列表

```
friends = [] — An empty list
values = [16, 3, 2, 13]
for i in range(len(values)):
    values[i] = i + i
friends.append("Bob")
friends.insert(0, "Amy")
if "Amy" in friends:
    n = friends.index("Amy")
friends.pop(n) Removes nth element
else:
    friends.pop() Removes last
friends.remove("Bob")
guests = friends + ["Lee", "Zoe"] Concatenation
scores = [0] * 12 Replication
bestfriends = friends[0 : 3] Slice
Included Excluded
total = sum(values) List must contain numbers
largest = max(values)
values.sort() Use min to get the smallest
```

## 表格

```
table = [[16, 3, 2, 13],
 [5, 10, 11, 8],
 [9, 6, 7, 12],
 [4, 15, 14, 1]]
for row in range(len(table)):
    for column in range(len(table[row])):
        sum = sum + table[row][column]
```


![](img/750b92790cdabe8df976962ba8bc905d_2_0.png)
















致 Clora，也许 – C.H.

致我的父母

Willard and Ella – R.N.

## 前言

本书是使用 Python 进行计算机编程的入门教材，侧重于基础知识和高效学习。本书旨在满足广泛的学生兴趣和能力，适合计算机科学家、工程师及其他学科学生的第一门编程课程。无需任何先前的编程经验，只需适量的高中代数知识。出于教学原因，本书使用 Python 3，它比 Python 2 更规范。

本书的主要特点如下：

首先介绍基础知识。

本书采用传统路径，首先强调控制结构、函数、过程分解和内置数据结构。在早期章节中，会在适当的时候使用对象。学生从第 9 章开始设计和实现自己的类。

指导和示例帮助学生成功。

初学者常常会问“我从哪里开始？现在该做什么？”当然，像编程这样复杂的活动不能简化为食谱式的说明。然而，逐步指导对于建立信心和提供手头任务的大纲非常有帮助。“问题解决”部分强调设计和规划的重要性。“操作指南”帮助学生完成常见的编程任务。大量示例演示了如何将章节概念应用于有趣的问题。

熟能生巧。

当然，编程学生需要能够实现非平凡的程序，但他们首先需要有成功的信心。本书在每个部分末尾包含大量自检问题。“练习它”指针建议在每个部分后尝试的练习。一份涵盖计算机科学概念和编程技能的测验和测试题库可供教师使用。

视觉方法激励读者并便于导航。

照片提供视觉类比，解释计算机概念的本质和行为。逐步图示说明复杂的程序操作。语法框和示例表以紧凑的格式呈现各种典型和特殊情况。在专注于文本材料之前，通过浏览视觉材料很容易了解“大局”。

![](img/750b92790cdabe8df976962ba8bc905d_6_0.png)

视觉功能帮助读者进行导航。

在技术准确的同时关注基础知识。

百科全书式的覆盖对初学者没有帮助，但将材料简化为一系列简单要点的做法也同样无益。在本书中，基础知识以易于消化的小块形式呈现，并附有单独的注释，在读者准备好获取更多信息时，深入探讨良好实践或语言特性。





## 图书导览

图 1 显示章节之间的依赖关系以及主题的组织方式。本书的核心内容如下：

- 第 1 章。简介
- 第 2 章。使用数字和字符串进行编程
- 第 3 章。决策
- 第 4 章。循环
- 第 5 章。函数
- 第 6 章。列表
- 第 7 章。文件和异常
- 第 8 章。集合和字典

两章介绍面向对象编程：

- 第 9 章。对象和类
- 第 10 章。继承

两章支持更深入探讨算法设计与分析的课程：

- 第 11 章。递归
- 第 12 章。排序与搜索

任何章节都可以纳入此文本的定制印刷版本；如需详情，请咨询您的 Wiley 销售代表。

## 附录

五个附录为学生提供了方便的参考：

- 附录 A。Unicode 的基本拉丁文和 Latin-1 子集
- 附录 B。Python 运算符摘要
- 附录 C。Python 保留字摘要
- 附录 D。Python 库
- 附录 E。二进制数和位运算

## 问题解决策略

贯穿全书，学生将找到实用的、循序渐进的指导，帮助他们制定和评估编程问题的解决方案。这些策略在最相关的地方引入，解决许多学生面临的成功障碍。包含的策略有：

- 算法设计（附伪代码）
- 首先手动执行（手动进行示例计算）
- 流程图
- 测试用例
- 手动跟踪
- 分镜图
- 可重用函数
- 逐步改进
- 算法调整
- 通过操作实物发现算法（识别状态和行为）
- 对象跟踪（识别状态和行为）
- 对象数据模式
- 递归思维
- 估算算法运行时间

## 可选图形库

编写创建绘图的程序可以为学生提供复杂主题的有效可视化。我们提供了一个非常简单的图形库，将在第 2 章中介绍。后续章节包含使用该库的示例和练习。此材料完全可选。

## 练习

章末练习包含大量复习和编程问题，以及来自图形、科学和商业领域的可选问题。这些练习旨在吸引学生，说明编程在应用领域中的价值。

## Web 资源

本书配备了一整套在线资源。访问 www.wiley.com/college/horstmann 查看在线配套网站，其中包括

- 书中所有示例的源代码。
- 讲座演示文稿（PowerPoint 格式）。
- 所有复习和编程练习的解答（仅供教师使用）。
- 侧重于技能而非仅术语的测试题库（仅供教师使用）。

![](img/750b92790cdabe8df976962ba8bc905d_8_0.png)

图 1
章节依赖关系

## 学习辅助工具导览

本书中的教学元素协同工作，以聚焦并强化编程的关键概念和基本原则，并附加提示和细节以支持和深化这些基础。除了章节目标和大量练习等传统功能外，每章还包含面向当今视觉学习者的元素。

贯穿每章，页边注释显示新概念的引入位置，并提供关键思路的纲要。

带注释的语法框提供新语言结构的快速可视概览。

注释解释所需组件，并指向与语法相关的常见错误或最佳实践的更多信息。

![](img/750b92790cdabe8df976962ba8bc905d_9_0.png)

使用日常对象的类比来解释变量、数据类型、循环等概念的性质和行为。

像计算机程序中的变量一样，停车位有标识符和内容。

![](img/750b92790cdabe8df976962ba8bc905d_9_1.png)

难忘的照片强化类比，帮助学生记住概念。

![](img/750b92790cdabe8df976962ba8bc905d_10_0.png)

问题解决部分教授生成想法和评估拟议解决方案的技术，通常使用铅笔和纸或其他工艺品。这些部分强调，使学生成功的大部分规划和问题解决都发生在计算机之外。

### 6.6 问题解决：通过操作实物发现算法

这对解决我们的问题（交换第一枚和第二枚硬币）有什么帮助呢？……让我们通过与第一枚硬币交换来把第一枚硬币放到位。但是，作为 Python 程序员，我们会说我们交换位置 0 和 4 的硬币。

![](img/750b92790cdabe8df976962ba8bc905d_10_1.png)

### HOW TO 1.1 用伪代码描述算法

这是第一个“操作指南”……问题陈述……步骤 1 确定输入和输出……在我们的示例问题中，我们需要决定……新车的特定品牌和型号、价格和燃油效率……每加仑英里数（mpg）。

“操作指南”为常见编程任务提供循序渐进的指导，强调规划和测试。它们回答初学者的问题“现在我该怎么办？”，并将关键概念整合到问题解决序列中。

### WORKED EXAMPLE 1.3 为铺地板编写算法

问题陈述……步骤 1 确定输入和输出……步骤 2 可采用的自然标准是……你可以通过铺设瓷砖来解决问题……

示例将“操作指南”中的步骤应用于另一个示例，展示如何用它们来规划、实现和测试另一个编程问题的解决方案。

| 数字 | 类型 | 注释 |
|---|---|---|
| 4 | int | 整数没有小数部分。 |
| -4 | int | 整数可以是负数。 |
| 0 | int | 零是整数。 |
| 0.0 | float | 带有小数部分的数字类型为 float。 |
| 1/3 | float | 带有小数部分的整数：1/3 类型为 float。 |
| 1.0 | float | 数字是指数表示法：1.0e2 = 100.0。 |
| 3/4 | float | 数字是指数表示法：1.0e-2 = 0.01。 |
| -3.86E-2 | float | 负指数：-2e-6 * 10^-2 = -2 * 10^-2 = -0.02。 |
| 128,020 | int | 错误：不要将逗号用作小数分隔符。 |
| 3 / 2 | float | 错误：不要使用分数；使用小数表示法 3.5。 |

示例表格通过多个具体示例支持初学者。这些表格指出常见错误，并为本节主题提供另一个快速参考。

![](img/750b92790cdabe8df976962ba8bc905d_10_2.png)

可选的图形编程示例通过引人入胜的图画演示结构，直观地强化编程概念。

![](img/750b92790cdabe8df976962ba8bc905d_11_0.png)

> 渐进式图形跟踪代码段，帮助学生可视化程序流程。颜色使用一致，使变量和其他元素易于识别。

```
Function call...
result = compute(2)
Determine function parameter variable...
result = compute(x)
Assign argument to the value...
x = 2
After function call...
result = compute(2)
x = 2
```

考虑图 8 中所示的函数调用。计算函数的参数变量 x 在调用函数时创建。它使用传递给调用的参数的值进行初始化。在我们的示例中，x 设置为 2。该函数计算表达式 x * x * x，其值为 8。该值返回给调用者。函数返回。其所有变量都被删除。返回值为 8。

> 每节末尾的自检练习旨在让学生思考新材料——并可以在讲座中引发讨论。

- 25. 编写一个 for 循环，将其改写为 while 循环来计算投资。
- 26. 这个程序打印多少个数字？
  ```python
  for i in range(1, 10):
      print(i)
  ```
- 27. 编写一个 for 循环，打印 10 到 20 之间（包含）的所有偶数。
- 28. 编写一个 for 循环，计算从 1 到 n 的整数总和。
- 29. 编写一个 for 循环，打印 1 到 n 之间所有能被 7 整除的数字。

练习一下：现在你可以尝试章末的练习：R.4.8、R.4.19、P.4.8。

> 可选的科学、图形和商业练习通过现实应用吸引学生。

- 商业 P4.28：货币转换。编写一个在欧元和瑞士法郎之间转换的程序。汇率为 1 欧元兑换 1.5 瑞士法郎。编写一个读取欧元值并打印等值瑞士法郎的程序。使用 1 美元 = 0.8 欧元。
- 图形 P4.28：编写一个显示奥运五环的程序。用奥运颜色给五环上色。
- 科学 P4.37：放射性材料的放射性衰变可以通过其半衰期来衡量，即一半材料衰变所需的时间。锝 99m 是一种用于人体成像的放射性同位素。锝 99m 的半衰期为 6 小时。患者注射锝后，接受剂量后应在医院停留 24 小时。

```
ch04/doubletime.py
1 # This program computes the value of an investment.
2 # doubled in time.
3
4 # Convert constants
5 TARGET = 2 * INITIAL_BALANCE
6 RATE = 5
7
8 # Initialize variables
9 balance = INITIAL_BALANCE
10 year = 0

11 # Count the years required for the investment to double
year = 0
while balance < TARGET:
    year = year + 1
    interest = balance * RATE / 100
    balance = balance + interest

print("The investment doubled after ", year, " years.")
```

> 程序清单经过精心设计，易于阅读，远远超出简单的颜色编码。方法和函数通过微妙的轮廓突出显示。




常见错误描述了学生经常犯的错误类型，并解释了错误发生的原因以及应对方法。

## 常见错误 2.2 浮点数的精确比较

编程技巧解释了良好的编程实践，并鼓励学生通过手动跟踪等技巧和方法提高效率。

## 手动跟踪

计算机与社会介绍了计算机的社会和历史信息——既供感兴趣者阅读，也为了满足ACM/IEEE课程指南中关于“历史和社会背景”的要求。

## 计算机与社会 1.1 无处不在的计算机

专题介绍可选主题，并对其他主题提供额外解释。

## 布尔运算符的短路求值

## 致谢

特别感谢John Wiley & Sons的Beth Lang Golub、Don Fowley、Katherine Willis、Katie Singleton、Lisa Gee和Sujin Hong，以及Publishing Services的Vickie Piercey对本项目的帮助。特别要感谢Cindy Johnson的辛勤工作、明智判断和对细节的惊人关注。

我们感谢卡尔加里大学的Ben Stephenson在补充材料方面的出色工作。

感谢提供反馈、审阅稿件、提出宝贵建议并将错误和遗漏告知我们的个人。他们包括：

- Claude Anderson, 罗斯-赫尔曼理工学院
- Gokcen Cilingir, 华盛顿州立大学
- Dirk Grunwald, 科罗拉多大学博尔德分校
- Andrew Harrington, 芝加哥洛约拉大学
- Debbie Keen, 肯塔基大学
- Nicholas A. Kraft, 阿拉巴马大学
- Aaron Langille, 劳伦蒂安大学
- Shyamal Mitra, 德克萨斯大学奥斯汀分校
- John Schneider, 华盛顿州立大学
- Amit Singhal, 罗切斯特大学
- Ben Stephenson, 卡尔加里大学
- Dave Sullivan, 波士顿大学
- Jay Summet, 乔治亚理工学院
- James Tam, 卡尔加里大学
- Krishnaprasad Thirunarayan, 莱特州立大学
- Peter Tucker, 惠特沃思大学
- Frances VanScoy, 西弗吉尼亚大学

## 目录
# CHAPTER 1
## 简介

![](img/750b92790cdabe8df976962ba8bc905d_24_0.png)

## 本章目标

- 了解计算机和编程
- 编写并运行你的第一个 Python 程序
- 识别编译时错误和运行时错误
- 用伪代码描述算法

## 本章内容

- 1.1 计算机程序 2
- 1.2 计算机的组成 3
- Computing & Society 1.1: 无处不在的计算机 5
- 1.3 Python 编程语言 5
- 1.4 熟悉你的编程环境 6
- 编程提示 1.1: 交互模式 9
- 编程提示 1.2: 备份副本 10
- 专题 1.1: Python 解释器 10
- 1.5 分析你的第一个程序 11
- 语法 1.1: print 语句 12
- 1.6 错误 14
- 常见错误 1.1: 拼写错误 15
- 1.7 问题求解: 算法设计 16
- 操作指南 1.1: 用伪代码描述算法 19
- 示例 1.1: 为铺地板编写算法 20

![](img/750b92790cdabe8df976962ba8bc905d_25_0.png)

正如你收集工具、研究项目并制定应对计划一样，在本章中，你将收集起开始学习编程所需的基础知识。在简要介绍计算机硬件、软件以及编程的一般概念之后，你将学习如何编写和运行第一个 Python 程序。你还将学习如何诊断和修复编程错误，以及如何使用伪代码来描述 *算法*——解决问题的逐步描述——在规划你的计算机程序时。

## 1.1 计算机程序

计算机以极快的速度连续执行非常基本的指令。

你很可能出于工作或娱乐使用过计算机。许多人使用计算机处理日常任务，例如电子银行或撰写学期论文。计算机非常适合此类任务。它们可以处理重复性工作，例如对数字求和或在页面上放置文字，而不会感到无聊或疲惫。

计算机的灵活性是一种非常惊人的现象。同一台机器可以平衡你的支票簿、排版你的学期论文并玩游戏。相比之下，其他机器执行的任务范围要窄得多：汽车用于驾驶，烤面包机用于烤面包。计算机可以执行各种各样的任务，因为它们执行不同的程序，每个程序都指导计算机处理特定任务。

计算机程序是一系列指令和决策。

计算机本身是一台存储数据（数字、单词、图片）、与设备（显示器、音响系统、打印机）交互并执行程序的机器。**计算机程序**以极其详细的方式告诉计算机完成任务所需的步骤序列。物理计算机和外围设备统称为**硬件**。计算机执行的程序称为**软件**。

当今的计算机程序非常复杂，以至于难以相信它们是由极其原始的指令组成的。典型的指令可能是以下之一：

- 在给定的屏幕位置放置一个红点。
- 将两个数字相加。
- 如果该值为负数，则在某个指令处继续程序。

计算机用户产生了流畅交互的错觉，因为程序包含大量此类指令，并且计算机可以以极快的速度执行它们。

编程是设计和实现计算机程序的行为。

设计和实现计算机程序的行为称为**编程**。在本书中，你将学习如何编程计算机——即如何指导计算机执行任务。

编写具有动画和音效的计算机游戏或支持花哨字体和图片的文字处理器是一项复杂任务，需要一支由许多高技能程序员组成的团队。你最初的编程尝试会更加平凡。本书中你学到的概念和技能构成了重要基础，如果你的最初程序无法与你熟悉的复杂软件相媲美，请不要失望。实际上，你会发现即使是简单的编程任务也充满巨大的乐趣。看到计算机精确而迅速地完成一项本需要你花费数小时枯燥工作的任务，是一种惊人的体验，以


make small changes in a program that lead to immediate improvements, and to see the computer become an extension of your mental powers.

- 1. What is required to play music on a computer?
- 2. Why is a CD player less flexible than a computer?
- 3. What does a computer user need to know about programming in order to play a video game?

## 1.2 The Anatomy of a Computer

To understand the programming process, you need to have a rudimentary understanding of the building blocks that make up a computer. We will look at a personal computer. Larger computers have faster, larger, or more powerful components, but they have fundamentally the same design.

At the heart of the computer lies the central processing unit (CPU) (see Figure 1). The inside wiring of the CPU is enormously complicated. The CPUs used for personal computers at the time of this writing are composed of several hundred million structural elements, called transistors.

The central processing unit (CPU) performs program control and data processing.

The CPU performs program control and data processing. That is, the CPU locates and executes the program instructions; it carries out arithmetic operations such as addition, subtraction, multiplication, and division; it fetches data from external memory or devices and places processed data into storage.

Storage devices include memory and secondary storage.

There are two kinds of storage. Primary storage is made from memory chips: electronic circuits that can store data, provided they are supplied with electric power. Secondary storage, usually a hard disk (see Figure 2), provides slower and less expensive storage that persists without electricity. A hard disk consists of rotating platters, which are coated with a magnetic material, and read/write heads, which can detect and change the magnetic flux on the platters.

The computer stores both data and programs. They are located in secondary storage and loaded into memory when the program starts. The program then updates the data in memory and writes the modified data back to secondary storage.

![](img/750b92790cdabe8df976962ba8bc905d_26_0.png)

![](img/750b92790cdabe8df976962ba8bc905d_26_1.png)

![](img/750b92790cdabe8df976962ba8bc905d_27_0.png)

Figure 3 Schematic Design of a Personal Computer

To interact with a human user, a computer requires peripheral devices. The computer transmits information (called output) to the user through a display screen, speakers, and printers. The user can enter information (called input) to the computer by using a keyboard or a pointing device such as a mouse.

Some computers are self-contained units, whereas others are interconnected through networks. Through the network cabling, the computer can read data and programs from central storage locations or send data to other computers. To the user of a networked computer, it may not even be obvious which data reside on the computer itself and which are transmitted through the network.

Figure 3 gives a schematic overview of the architecture of a personal computer. Program instructions and data (such as text, numbers, audio, or video) are stored on the hard disk, on a compact disk (or DVD), or elsewhere on the network. When a program is started, it is brought into memory, where the CPU can read it. The CPU reads the program one instruction at a time. As directed by these instructions, the CPU reads data, modifies it, and writes it back to memory or the hard disk. Some program instructions will cause the CPU to place dots on the display screen or printer or to vibrate the speaker. As these actions happen many times over and at great speed, the human user will perceive images and sound. Some program instructions read user input from the keyboard or mouse. The program analyzes the nature of these inputs and then executes the next appropriate instruction.

![](img/750b92790cdabe8df976962ba8bc905d_27_1.png)

- 4. Where is a program stored when it is not currently running?
- 5. Which part of the computer carries out arithmetic operations, such as addition and multiplication?

Practice It Now you can try these exercises at the end of the chapter: R1.2, R1.3.

## Computing & Society 1.1 Computers Are Everywhere

![](img/750b92790cdabe8df976962ba8bc905d_28_0.png)

When computers were first invented in the 1940s, a computer filled an entire room. The photo below shows the ENIAC (electronic numerical integrator and computer) in 1946 at the University of Pennsylvania. The ENIAC was used by the military to compute the trajectories of projectiles. Nowadays, computing facilities of search engines, Internet shops, and social networks fill huge buildings called data centers. At the other end of the spectrum, computers are all around us. Your cell phone has a computer inside, as does your car keys and fare cards for public transit. A modern car has several computers—to control the engine, brakes, lights, and the radio.

The advent of ubiquitous computing changed many aspects of our lives. Factories used to employ people to do repetitive assembly tasks that are today carried out by computer-controlled robots, operated by a few people who know how to work with those computers. Books, music, and movies nowadays are often created on computers, and almost always involve computers in their production. The book that you are reading right now could

![](img/750b92790cdabe8df976962ba8bc905d_28_1.png)

This transit card contains a computer.

not have been written without computers.

Knowing about computers and how to program them has become an essential skill in many careers. Engineering and design computer-controlled cars, airplanes, medical devices, and space ships—all these activities require computer scientists develop programs that help people come together to support social causes. For example, activists used social networks to share videos showing abuse by repressive regimes, and this information was instrumental in changing public opinion.

As computers, large and small, became more embedded in our everyday lives, it is increasingly important for everyone to understand how they work, and how to work with them. As you use this book to learn how to program a computer, you will develop a good understanding of computing fundamentals that will make you a more informed citizen and, perhaps, a computing professional.

![](img/750b92790cdabe8df976962ba8bc905d_28_2.png)

The ENIAC

## 1.3 The Python Programming Language

In order to write a computer program, you need to provide a sequence of instructions that the CPU can execute. A computer program consists of a large number of simple CPU instructions, and it is tedious and error-prone to specify them one by one. For that reason, **high-level programming languages** have been created. These languages allow a programmer to specify the desired program actions at a high level. The high-level instructions are then automatically translated into the more detailed instructions required by the CPU.

In this book, we will use a high-level programming language called Python, which was developed in the early 1990s by Guido van Rossum. Van Rossum needed to carry out repetitive tasks for administering computer systems. He was dissatisfied with other available languages that were optimized for writing large and fast programs. He needed to write smaller programs that didn't have to run at optimum speed. It was important to him that he could author his programs quickly and update them quickly as his needs changed. Therefore, he designed a language that made it very easy to work with complex data. Python has evolved considerably since its beginnings. In this book, we use version 3 of the Python language. Van Rossum is still the principal author of the language, but the effort now includes many volunteers.

![](img/750b92790cdabe8df976962ba8bc905d_29_0.png)

Python is portable and easy to learn and use.

Python has become popular for business, scientific, and academic applications, and it is very suitable for the beginning programmer. There are many reasons for the success of Python. Python has a much simpler and cleaner syntax than other popular languages such as Java, C, and C++, which makes it easier to learn. Moreover, you can try out short Python programs in an interactive environment, which encourages experimentation and rapid turnaround. Python is also very portable between computer systems. The same Python program will run, without change, on Windows, UNIX, Linux, or Macintosh.

- 6. Why don't you specify a program directly in CPU instructions?
- 7. What are the two most important benefits of the Python language?

Practice It Now you can try this exercise at the end of the chapter: R1.5.

## 1.4 Becoming Familiar with Your Programming Environment

Set aside some time to become familiar with the programming environment that you will use for your class work.

Many students find that the tools they need as programmers are very different from the software with which they are familiar. You should spend some time making yourself familiar with your programming environment. Because computer systems vary widely, this book can only give an outline of the steps you need to follow. It is a good idea to participate in a hands-on lab, or to ask a knowledgeable friend to give you a tour.




## 第 1 步 启动 Python 开发环境。

计算机系统在这方面差异很大。在许多计算机上，有一个**集成开发环境**，你可以在其中编写和测试程序。在其他计算机上，你首先启动一个**文本编辑器**，这是一个类似于文字处理器的程序，你可以在其中输入 Python 指令；然后你打开一个**终端窗口**并键入命令来执行程序。你需要找出如何开始使用你将用于编写 Python 代码的开发环境。

文本编辑器是用于输入和存储文本的程序，例如 Python 程序。

## 第 2 步 编写一个简单的程序。

在新编程语言中，最传统的第一个程序选择是显示简单问候语的程序：“Hello, World!”。让我们遵循这一传统。以下是 Python 中的“Hello, World!”程序：

```
# My first Python program.
print("Hello, World!")
```

我们将在下一节中检查此程序。

无论你使用哪种编程环境，都要先在编辑器窗口中输入程序指令来开始你的活动。

创建一个新文件并将其命名为 hello.py，使用适合你环境的步骤。（如果你的环境要求除了文件名之外还提供项目名称，请使用 hello1 作为项目名称。）按上面给出的内容**精确**输入程序指令。或者，找到本书配套代码中的电子副本并将其粘贴到编辑器中。

Python 区分大小写。你必须小心区分大写和小写字母。

在编写此程序时，请仔细注意各种符号，并记住 Python 是**区分大小写**的。你必须按照程序清单中出现的方式精确输入大写和小写字母。你不能输入 Print 或 PRINT。如果不小心，你会遇到问题——请参见第 15 页的编译器错误 1.1。

## 第 3 步 运行程序。

运行程序的过程很大程度上取决于你的编程环境。你可能需要单击按钮或输入一些命令。当你运行测试程序时，消息

Hello, World!

将出现在屏幕上的某个位置（参见图 4 和图 5）。

![](img/750b92790cdabe8df976962ba8bc905d_30_0.png)

### 图 4 在终端窗口中运行 hello.py 程序

### 图 5 在集成开发环境中运行 hello.py 程序

![](img/750b92790cdabe8df976962ba8bc905d_31_0.png)

> Python 解释器读取 Python 程序并执行程序指令。

Python 程序使用 Python 解释器执行。解释器读取你的程序并执行其所有步骤。（专题 1.1 在第 10 页更详细地解释了 Python 解释器的作用。）在某些编程环境中，当你单击“运行”按钮或从菜单中选择“运行”选项时，Python 解释器会自动启动。在其他环境中，你需要显式启动解释器。

## 第 4 步 组织你的工作。

作为程序员，你编写程序、尝试程序并改进程序。如果你想保留程序，或将其提交以供评分，你将它们存储在文件中。Python 程序可以存储在任何名称的文件中，只要它以 .py 结尾。例如，我们可以将第一个程序存储在名为 hello.py 或 welcome.py 的文件中。

文件存储在文件夹或目录中。一个文件夹可以包含文件以及其他文件夹，而这些文件夹本身可以包含更多文件和文件夹（参见图 6）。这个层次结构可能非常庞大，你不必关心它的所有分支。但是，你应该创建文件夹来组织你的工作。为你的编程课程创建一个单独的文件夹是个好主意。在该文件夹内，为每个程序创建一个单独的文件夹。

如果你不指定文件夹，某些编程环境会将你的程序放在默认位置。在这种情况下，你需要找出这些文件的位置。

请确保你了解文件在文件夹层次结构中的位置。当你提交文件以供评分以及制作备份副本时，这些信息至关重要（参见第 10 页的编程提示 1.2）。

### 图 6 文件夹层次结构

```
ch01
    hello.py
    printtest.py
ch02
    initials.py
    stamps.py
    tiles.py
    volume1.py
```

- 8. hello.py 文件存储在你的计算机上的什么位置？
- 9. 在进行编程项目时，你会做什么来保护自己免受数据丢失？

立即练习 现在你可以尝试本章末尾的练习：R1.6。

## 交互模式

当你编写完整程序时，你将程序指令放在文件中，并让 Python 解释器执行你的程序文件。但是，解释器还提供交互模式，在该模式下可以一次输入一条 Python 指令。要从终端窗口启动 Python 交互模式，请输入命令

```
python
```

（在安装了多个 Python 版本的系统上，使用命令 python3 来运行 Python 3 版本。）交互模式也可以在大多数 Python 集成开发环境中启动。

交互模式的工作界面称为 Python shell。首先，你将看到类似于以下内容的信息消息：

```
Python 3.1.2 (r312:79147, Aug 23 2010, 05:17:13)
[GCC 4.4.4 20100630 (Red Hat 4.4.4-10)] on linux2
Type "help", "copyright", "credits" or "license" for more information.
>>>
```

输出底部的 >>> 是提示符。它表示你可以输入 Python 指令。在你输入一条指令并按 Enter 键后，代码会立即由 Python 解释器执行。例如，如果你输入

```
print("Hello, World!")
```

解释器将通过执行 print 函数并显示输出来响应，后跟另一个提示符：

```
>>> print("Hello, World!")
Hello World
>>>
```

当你刚开始学习编程时，交互模式非常有用。它允许你尝试和测试单个 Python 指令以查看会发生什么。你也可以将交互模式用作简单的计算器。只需使用 Python 语法输入数学表达式：

```
>>> 7035 * 0.15
1055.25
>>>
```

养成在尝试新语言结构时使用交互模式的习惯。

## 编程提示 1.2

### 备份副本

你将花费许多小时来创建和改进 Python 程序。很容易意外删除文件，偶尔文件会因为计算机故障而丢失。重新输入丢失文件的内容既令人沮丧又耗时。因此，学习如何保护文件并在灾难发生*之前*养成这样做的习惯至关重要。对许多人来说，将文件备份到内存棒是一种简单方便的存储方法。另一种越来越流行的备份形式是互联网文件存储。以下是一些需要牢记的要点。

- 经常备份。备份文件只需几秒钟，如果你不得不花费许多小时重新创建本可以轻松保存的工作，你会后悔不已。我们建议你每三十分钟备份一次工作。
- 轮换备份。使用多个目录进行备份，并轮换它们。也就是说，先备份到第一个目录。然后备份到第二个目录。然后使用第三个目录，再回到第一个目录。这样你始终有三个最近的备份。如果你的最近更改使情况变得更糟，你可以回到旧版本。
- 注意备份方向。备份涉及将文件从一个位置复制到另一个位置。重要的是要正确执行此操作——也就是说，从工作位置复制到备份位置。如果你操作错误，会用旧版本覆盖较新的文件。
- 定期检查备份。再次确认你的备份在你认为它们所在的位置。没有什么比在需要时发现备份不在那里更令人沮丧的了。
- 放松，然后恢复。当你丢失文件并需要从备份恢复时，你可能会处于不开心、紧张的状态。在开始之前，深呼吸并思考恢复过程。当激动的计算机用户试图恢复损坏文件时，擦除最后一个备份的情况并不罕见。

![](img/750b92790cdabe8df976962ba8bc905d_33_0.png)

> 在灾难发生前，制定保存工作备份副本的策略。

## 专题 1.1

### Python 解释器

当你使用 Python 解释器执行程序时，你可以想象它正在读取你的程序并一步一步地执行它。但实际上情况并非如此。因为通常会多次运行程序，Python 解释器采用了分工协作的方式。读取程序并理解其指令这一耗时任务只执行一次，由一个称为编译器的组件完成。编译器读取包含你源代码的文件（即你编写的 Python 指令），并将指令翻译成字节码。字节码是虚拟机能理解的非常简单的指令，虚拟机是一个独立的程序，类似于计算机的 CPU。编译器将你的程序翻译成虚拟机指令后，虚拟机会按你喜欢的次数执行这些指令。

你的源代码不包含虚拟机所需的所有信息。例如，它不包含 print 函数的实现。虚拟机在库模块中定位诸如 print 之类的函数。通常，你无需关心库模块。但是，当你想要执行专门任务（例如图形）时

![](img/750b92790cdabe8df976962ba8bc905d_33_1.png)



programming, 你可能需要安装所需的库。具体取决于你的 Python 环境。

你可能会在文件系统中找到包含虚拟机指令的文件。这些文件的扩展名为 .pyc，由编译器生成。你无需过多关注这些文件，但不要将它们提交用于评分。它们仅对 Python 虚拟机有用，而对人工评分者无用。

![](img/750b92790cdabe8df976962ba8bc905d_34_0.png)

## 图 7 从源代码到运行程序

## 1.5 分析你的第一个程序

在本节中，我们将详细分析第一个 Python 程序。以下是代码：

![](img/750b92790cdabe8df976962ba8bc905d_34_1.png)

```
ch01/hello.py
1 # My first Python program.
2 print("Hello, World!")
```

Python 程序包含一行或多行指令或语句，这些指令或语句将由 Python 解释器翻译并执行。第一行

> 注释为程序员提供信息。

# 我的第一个 Python 程序。注释以 # 开头，不是语句。它们为程序员提供描述性信息。注释将在 2.1.5 节中详细讨论。

第二行包含一条语句

```
print("Hello, World!")
```

它打印或显示一行文本，即“Hello, World!”。在此语句中，我们调用一个名为 print 的函数，并将其传递要显示的信息。函数是执行特定任务的一组编程指令。我们不必实现此函数，它是 Python 语言的一部分。我们只希望函数执行其预期任务，即打印一个值。

> 函数是执行特定任务的一组编程指令。

## 语法 1.1 print 语句

```
Syntax print()
print(value1, value2, ..., valuen)

All arguments are optional. If no arguments are given, a blank line is printed.

print("The answer is ", 6 + 7, "!")

The values to be printed, one after the other, separated by a blank space.
```

通过指定函数名及其参数来调用函数。

在 Python 中使用或调用函数时，需要指定

- 1. 要使用的函数名称（在此例中为 print）。
- 2. 函数执行任务所需的任何值（在此例中为 "Hello, World!"）。

这样的值的技术术语是参数。参数用括号括起来，多个参数之间用逗号分隔。所需参数的数量取决于函数。

用引号括起来的一系列字符

```
"Hello, World!"
```

称为字符串。你必须将字符串内容放在引号内，以明确表示你指的是字符串 "Hello, World!"。有此要求的原因。假设你需要处理单词 print。将其放在引号内，就清楚 "print" 表示字符序列 p r i n t，而不是名为 print 的函数。规则很简单：你必须将所有文本字符串放在一对单引号或双引号内。

你也可以打印数值。例如，语句

```
print(3 + 4)
```

求解表达式 3 + 4 并显示数字 7。你可以向函数传递多个值。例如，

```
print("The answer is ", 6 * 7)
```

显示 The answer is 42。传递给 print 函数的每个值都将按给定顺序依次显示，并用空格分隔。默认情况下，print 函数在打印参数后换行。例如，

```
print("Hello")
print("World")
```

打印两行文本：

```
Hello
World
```

如果未向 print 函数传递参数，它将换行。这类似于在文本编辑器中按 "Enter" 键。例如，

```
print("Hello")
print()
print("World")
```

打印三行文本，包括一个空行：

```
Hello

World
```

Python 程序中的语句必须从同一列开始。例如，以下程序

```
print("Hello")
print("World")
```

无效，因为缩进不一致。

下面是一个演示 print 函数用法的示例程序。

# ch01/printtest.py

```
1 ##
2 # Sample program that demonstrates the print function.
3 #
4 #
5 # Prints 7.
6 print(3 + 4)
7
8 # Prints "Hello World!" in two lines.
9 print("Hello")
10 print("World!")
11
12 # Prints multiple values with a single print function call.
13 # print("My favorite numbers are", 3 + 4, "and", 3 + 10)
14
15 # Prints three lines of text with a blank line.
16 print("Goodbye")
17 print()
18 print("Hope to see you again")
```

## 程序运行

```
7
Hello
World!
My favorite numbers are 7 and 13
Goodbye
Hope to see you again
```

![](img/750b92790cdabe8df976962ba8bc905d_36_0.png)

- 10. 如何修改 hello.py 程序以向你问好？
- 11. 如何修改 hello.py 程序以垂直打印单词 "Hello"？
- 12. 如果将 hello.py 的第 2 行替换为：print("Hello")，程序是否仍能工作？
- 13. 以下语句打印什么？print("My lucky numbers are", 3 * 4 + 5, 5 * 6 - 1)
- 14. 以下语句打印什么？

```
print("Hello")
print()
print("World")
```

**练习** 现在你可以尝试本章末尾的这些练习：R1.7, R1.8, P1.5, P1.7。

## 1.6 错误

编译时错误是违反编程语言规则的错误，在代码被翻译成可执行形式时被检测到。

稍微试验一下 hello.py 程序。如果你犯了如下的输入错误，会发生什么？

```
print("Hello, World!")
```

（注意问候语末尾缺少引号）。当你尝试运行程序时，解释器将停止并显示以下消息

```
File "hello.py", line 2
    print("Hello, World!)
                        ^
SyntaxError: EOL while scanning string literal
```

![](img/750b92790cdabe8df976962ba8bc905d_37_0.png)

程序员花费大量时间修复编译时错误和运行时错误。

这是一个 **编译时错误**。（将 Python 指令转换为可执行形式的过程称为 _编译_ —— 参见专题 1.1。）根据语言规则，有些地方出错了，错误在程序实际运行之前被检测到。因此，编译时错误有时也被称为 **语法错误**。发现此类错误时，不会创建可执行程序。你必须修复错误并再次尝试运行程序。解释器非常挑剔，在程序首次运行之前，经常要经过几轮修复编译时错误。在此例中，修复很简单：在字符串末尾添加一个引号。

不幸的是，解释器并不十分智能，在识别语法错误方面通常无法提供帮助。例如，假设你忘记了字符串周围的两个引号

```
print("Hello, World!)
```

错误报告如下：

```
File "hello.py", line 2
    print("Hello, World!)
                        ^
SyntaxError: invalid syntax
```

由你来意识到需要将字符串放在引号内。

有些错误只有在程序执行时才能发现。例如，假设你的程序包含以下语句

```
print(1 / 0)
```

此语句不违反 Python 语言规则，程序将开始运行。但是，当发生除以零时，程序将停止并显示以下错误消息：

```
Traceback (most recent call last):
  File "hello.py", line 3, in <module>
ZeroDivisionError: int division or modulo by zero
```

当指令在语法上正确但无法执行时，会发生异常。

这称为异常。与在分析程序代码时报告的编译时错误不同，异常发生在程序运行时。异常是一种运行时错误。

运行时错误是程序编译和运行时发生但产生意外结果的任何错误。

还有另一种运行时错误。考虑包含以下语句的程序：

```
print("Hello, World!")
```

该程序在语法上是正确的，并且运行时没有异常，但它没有产生我们预期的结果。它没有打印 "Hello, World!"，而是将 "Word" 打印在 "World" 的位置。有些人使用逻辑错误一词来代替运行时错误。毕竟，当程序表现不当时，程序逻辑出了问题。编写良好的程序会确保没有除以零和没有错误的输出。在程序开发过程中，错误是不可避免的。一旦程序超过几行，就需要超人的专注力才能正确输入而不出错。你会发现自己拼写错误、省略引号或尝试执行无效操作的次数比你愿意的要多。幸运的是，这些问题在编译时报告，你可以修复它们。运行时错误更麻烦。它们更难找到和修复，因为解释器无法为我们标记它们。程序作者有责任测试程序并防止任何运行时错误。

![](img/750b92790cdabe8df976962ba8bc905d_38_0.png)

## 自我检查

- 15. 假设你省略了 hello.py 程序中 "Hello, World!" 周围的 "" 字符。这是编译时错误还是运行时错误？
- 16. 假设你将 print 函数使用的括号更改为花括号。这是编译时错误还是运行时错误？
- 17. 假设你省略了 hello.py 程序第一行中表示注释的井号 (#)。这是编译时错误还是运行时错误？
- 18. 使用计算机时，你可能遇到过程序“崩溃”（自动退出）或“停止响应”（无法响应你的输入）。这种行为是编译时错误还是运行时错误？
- 19. 当程序有编译时错误时，为什么无法测试运行时错误？

## 练习

现在你可以尝试本章末尾的这些练习：R1.9, R1.10, R1.11。

## 常见错误 1.1

### 拼写错误单词

![](img/750b92790cdabe8df976962ba8bc905d_38_1.png)

如果你不小心拼错单词，可能会发生奇怪的事情，并且错误消息可能并不总是完全清楚地表明出了什么问题。以下是一个很好的示例，说明简单的拼写错误如何引起麻烦：

```
Print("Hello, World!")
print("How are you?")
```

第一条语句调用 print 函数。这与 print 函数不同，因为 Print 以大写字母开头，而 Python 语言区分大小写。大写字母和小写字母被认为完全不同；对解释器来说，Print 与 print 的匹配程度并不比 pint 好。当然，消息 Name 'Print' is not defined 应该给你一个线索，告诉你在哪里查找错误。





## 1.7 问题求解：算法设计

你很快就会学习如何在 Python 中编写计算和决策程序。但在我们查看下一章中实现计算的机制之前，让我们先考虑如何描述解决问题所需的步骤。

你可能见过鼓励你付费使用计算机化服务来为你匹配浪漫伴侣的广告。想想这可能如何运作。你填写一份表格并寄出。其他人也这样做。数据由计算机程序处理。假设计算机能为你找到最佳匹配，这是合理的吗？

![](img/750b92790cdabe8df976962ba8bc905d_39_0.png)

寻找完美伴侣不是计算机能解决的问题。

假设你的弟弟，而不是计算机，桌上放着所有表格。你能给他什么指示？你不能说：“找一个最好看、喜欢直排轮滑和上网的人。” 对好看没有客观标准，你弟弟的意见（或分析数字照片的计算机程序的意见）很可能与你不同。如果你无法给出书面指示让某人解决问题，计算机就不可能神奇地找到正确答案。计算机只能做你告诉它的事。它只是做得更快，不会感到无聊或疲惫。因此，计算机化的婚恋服务不能保证为你找到最佳匹配。

将寻找伴侣的问题与以下问题进行对比：

你将 10,000 美元存入一年利率为 5% 的银行账户。账户余额翻倍需要多少年？

你能手算解决这个问题吗？当然可以。你可以这样计算余额：

| 年份 | 利息 | 余额 |
| :--- | :--- | :--- |
| 0 | | 10000 |
| 1 | 10000.00 x 0.05 = 500.00 | 10000.00 + 500.00 = 10500.00 |
| 2 | 10500.00 x 0.05 = 525.00 | 10500.00 + 525.00 = 11025.00 |
| 3 | 11025.00 x 0.05 = 551.25 | 11025.00 + 551.25 = 11576.25 |
| 4 | 11576.25 x 0.05 = 578.81 | 11576.25 + 578.81 = 12155.06 |

继续下去，直到余额至少达到 20,000 美元。然后年份列中的最后一个数字就是答案。

当然，对你或你弟弟来说，执行这个计算非常枯燥。但计算机非常擅长快速且无误地执行重复计算。对计算机来说重要的是解决方案步骤的描述。每个步骤都必须清晰明确，不需要猜测。以下是这样的描述：

从年份值 0、一个利息列和 *10,000 的余额开始。

| 年份 | 利息 | 余额 |
|---|---|---|
| 0 | | 10000 |

当余额小于 *20,000 时，重复以下步骤

- 将年份值加 1。
- 计算利息为余额 x 0.05（即 5% 的利息）。
- 将利息加到余额中。

| 年份 | 利息 | 余额 |
|---|---|---|
| 0 | | 10000 |
| 1 | 500.00 | 10500.00 |
| 14 | 942.82 | 19799.32 |
| 15 | 989.96 | 20789.28 |

将最终年份值作为答案报告。

伪代码是解决问题的一系列步骤的非正式描述。

当然，这些步骤尚未是计算机能理解的语言，但你很快就会学习如何在 Python 中表述它们。这种非正式描述称为 *伪代码*。

伪代码没有严格要求，因为它是给人类读者阅读的，而不是给计算机程序阅读的。以下是本书中将使用的伪代码语句类型：

- 使用以下类似语句来描述值的设置或更改：

```
total cost * purchase price * operating cost
Multiply the balance value by 1.05.
Remove the first and last character from the word.
```

- 你可以如下描述决策和重复：

```
If total cost < total cost 2
While the balance is less than *20,000
For each picture in the sequence
```

使用缩进来指示哪些语句应被选中或重复：

```
For each car
    operating cost * 10 x annual fuel cost
    total cost * purchase price * operating cost
```

这里，缩进表示这两条语句都应针对每辆汽车执行：

- 使用以下类似语句表示结果：
  - 选择汽车 1。
  - 将最终年份值作为答案报告。

措辞并不重要。重要的是伪代码描述了一系列步骤，该系列步骤是

- 无歧义
- 可执行
- 可终止

> 解决问题的算法是一系列无歧义、可执行且可终止的步骤。

当每个步骤都有精确的指令说明该做什么以及下一步去哪里时，步骤序列就是 *无歧义* 的。没有猜测或个人意见的余地。当一个步骤在实践中可以执行时，它就是 *可执行* 的。如果我们说使用未来几年将收取的实际利率，而不是每年固定 5% 的利率，那么该步骤就不可执行，因为没有人知道该利率会是多少。如果一系列步骤最终会结束，则该序列是 *可终止* 的。在我们的例子中，需要稍加思考才能看出该序列不会无限进行下去：每一步，余额至少增加 500 美元，因此最终必须达到 20,000 美元。

一系列无歧义、可执行且可终止的步骤称为 **算法**。我们已经找到了解决投资问题的算法，因此可以通过编程计算机来找到解决方案。算法的存在是编程任务的基本前提。在开始编程之前，你需要先发现并描述你想要解决的任务的算法（参见图 8）。

- 理解问题
- 开发并描述算法
- 使用简单输入测试算法
- 将算法翻译成 Python
- 编译并测试你的程序

![](img/750b92790cdabe8df976962ba8bc905d_41_0.png)

算法是寻找解决方案的配方。

**图 8** 软件开发过程

- 20. 假设利率为 20%。投资翻倍需要多长时间？
- 21. 假设你的手机运营商对最多 300 分钟的通话收取 29.95 美元，每多一分钟收取 0.45 美元，外加 12.5% 的税费。给出一个算法，根据给定的分钟数计算月费。

22. 考虑以下用于从照片序列中找到最吸引人照片的伪代码：

```
Pick the first photo and call it “the best so far”.
For each photo in the sequence
If it is more attractive than the “best so far”
Discard “the best so far”.
Call this photo “the best so far”.
The photo called “the best so far” is the most attractive photo in the sequence.
```

这是一个能找到最吸引人照片的算法吗？

23. 假设自检 22 中的每张照片都有价格标签。给出一个寻找最贵照片的算法。

24. 假设你有一个黑白弹珠的随机序列，并希望重新排列它，使黑白弹珠分组在一起。考虑这个算法：

```
Repeat until sorted
Locate the first black marble that is preceded by a white marble, and switch them.
```

该算法对序列 OO●●●● 会做什么？列出步骤直到算法停止。

25. 假设你有一个彩色弹珠的随机序列。考虑这个伪代码：

```
Repeat until sorted
Locate the first marble that is preceded by a marble of a different color, and switch them.
```

为什么这不是一个算法？

练习 现在你可以尝试本章末尾的练习：R1.15、R1.17、P1.4。

## HOW TO 1.1 用伪代码描述算法

![](img/750b92790cdabe8df976962ba8bc905d_42_0.png)

这是本书中众多“操作指南”部分的第一个部分，它为你提供了开发计算机程序时执行重要任务的逐步程序。在你准备好用 Python 编写程序之前，你需要开发一个算法——一种针对特定问题得出解决方案的方法。用伪代码描述算法：一系列用英语表述的精确步骤。

![](img/750b92790cdabe8df976962ba8bc905d_42_1.png)

### 问题陈述

你有两辆车可供选择购买。一辆比另一辆更省油，但也更贵。你知道两辆车的价格和燃油效率（每加仑英里数，mpg）。你计划开这辆车十年。假设汽油价格为每加仑 4 美元，每年行驶 15,000 英里。你将现金购车，无需考虑融资成本。哪辆车更划算？

### 步骤 1 确定输入和输出。

在我们的示例问题中，我们有以下输入：

- purchase price1 和 fuel efficiency1，第一辆车的价格和燃油效率（mpg）
- purchase price2 和 fuel efficiency2，第二辆车的价格和燃油效率

我们只想知道哪辆车更划算。这就是所需的输出。





### 步骤 2 将问题分解为更小的任务。

对于每辆车，我们需要知道驾驶它的总成本。让我们分别对每辆车进行此计算。一旦我们得到了每辆车的总成本，就可以决定哪辆车更划算。

每辆车的总成本 = 购买价格 + 运营成本。

我们假设十年内使用量和汽油价格保持不变，因此运营成本取决于驾驶该车一年的成本。

运营成本 = 10 × 年燃料成本。

年燃料成本 = 每加仑价格 × 年燃料消耗量。

年燃料消耗量 = 年行驶里程 / 燃油效率。例如，如果你驾驶该车 15,000 英里，燃油效率为 15 英里/加仑，则该车消耗 1,000 加仑。

### 步骤 3 用伪代码描述每个子任务。

在你的描述中，安排步骤，使任何中间值在其他计算需要之前先计算出来。例如，列出步骤

```
total cost = purchase price + operating cost
```

在你计算完运营成本之后。

以下是决定购买哪辆车的算法：

```
For each car, compute the total cost as follows:
annual fuel consumed = annual miles driven / fuel efficiency
annual fuel cost = price per gallon x annual fuel consumed
operating cost = 10 x annual fuel cost
total cost = purchase price + operating cost
If total cost1 < total cost2
Choose car1.
Else
Choose car2.
```

### 步骤 4 通过解决一个问题来测试你的伪代码。

我们将使用这些示例值：

```
Car 1: $25,000, 50 miles/gallon
```

```
Car 2: $200,000, 30 miles/gallon
```

以下是计算第一辆车成本的过程：

```
annual fuel consumed = annual miles driven / fuel efficiency = 15000 / 50 = 300
annual fuel cost = price per gallon x annual fuel consumed = 4 x 300 = 1200
operating cost = 10 x annual fuel cost = 10 x 1200 = 12000
total cost = purchase price + operating cost = 25000 + 12000 = 37000
```

同样，第二辆车的总成本为 $40,000。因此，该算法的输出是选择车 1。

## 已解示例 1.1 为铺地板编写算法

![](img/750b92790cdabe8df976962ba8bc905d_43_0.png)

### 问题陈述

制定一个计划，用交替的黑白瓷砖铺设一个长方形浴室地板，瓷砖尺寸为 4 x 4 英寸。地板尺寸（以英寸为单位）是 4 的倍数。

### 步骤 1

确定输入和输出。

输入是地板尺寸（长 x 宽），以英寸为单位。输出是铺好瓷砖的地板。

![](img/750b92790cdabe8df976962ba8bc905d_44_0.png)

### 步骤 2

将问题分解为更小的任务。

一个自然的子任务是铺设一排瓷砖。如果你能解决这个任务，那么你可以通过从一堵墙开始，一排排地铺设，直到到达对面的墙来解决问题。

如何铺设一排？从一堵墙处放一块瓷砖开始。如果它是白色的，旁边放一块黑色的。如果它是黑色的，旁边放一块白色的。继续下去，直到到达对面的墙。该行将包含 width / 4 块瓷砖。

### 步骤 3

用伪代码描述每个子任务。

在伪代码中，你希望更精确地描述瓷砖放置的确切位置。

```
Place a black tile in the northwest corner.
While the floor is not yet filled, repeat the following steps:
  Repeat this step width / 4 - 1 times:
    Place a tile east of the previously placed tile. If the previously placed tile was white, pick a black one;
    otherwise, a white one.
  Locate the tile at the beginning of the row that you just placed. If there is space to the south, place a tile of
  the opposite color below it.
```

### 步骤 4

通过解决一个问题来测试你的伪代码。

假设你想铺设一个 20 x 12 英寸的区域。第一步是在西北角放置一块黑色瓷砖。

![](img/750b92790cdabe8df976962ba8bc905d_44_1.png)

接下来，交替铺设四块瓷砖直到到达东墙。（width / 4 - 1 * 20 / 4 - 1 = 4）

![](img/750b92790cdabe8df976962ba8bc905d_44_2.png)

南侧还有空间。找到刚铺设的那一行开头的瓷砖。它是黑色的。在它南侧放置一块白色瓷砖。

![](img/750b92790cdabe8df976962ba8bc905d_44_3.png)

完成该行。

![](img/750b92790cdabe8df976962ba8bc905d_44_4.png)

南侧仍有空间。找到已完成行开头的瓷砖。它是白色的。在它南侧放置一块黑色瓷砖。

| 1 | 2 | 3 | 4 | 5 |
|---|---|---|---|---|
| 6 | 7 | 8 | 9 | 10 |
| 11 | | | | |

完成该行。

| 1 | 2 | 3 | 4 | 5 |
|---|---|---|---|---|
| 6 | 7 | 8 | 9 | 10 |
| 11 | 12 | 13 | 14 | 15 |

现在整个地板已填满，任务完成。

## 章节总结

### 定义“计算机程序”和编程。

- 计算机以极快的速度连续执行非常基本的指令。
- 计算机程序是一系列指令和决策。
- 编程是设计和实现计算机程序的行为。

### 描述计算机的组件。

![](img/750b92790cdabe8df976962ba8bc905d_45_0.png)

- 中央处理器（CPU）执行程序控制和数据处理。
- 存储设备包括内存和二级存储。

### 描述 Python 语言的优势。

- Python 可移植且易于学习和使用。

### 熟悉你的 Python 编程环境。

- 抽出一些时间来熟悉你将用于课堂作业的编程环境。
- 文本编辑器是用于输入和修改文本的程序，例如 Python 程序。
- Python 区分大小写。你必须小心区分大写和小写字母。
- Python 解释器读取 Python 程序并执行程序指令。
- 在灾难发生之前，制定保存工作备份副本的策略。

![](img/750b92790cdabe8df976962ba8bc905d_45_1.png)

### 熟悉简单程序的构建块。

![](img/750b92790cdabe8df976962ba8bc905d_46_0.png)

- 注释为程序员提供信息。
- 函数是执行特定任务的一组指令。
- 通过指定函数名及其参数来调用函数。
- 字符串是一对单引号或双引号括起来的字符序列。

### 将程序错误分类为编译时错误和运行时错误。

![](img/750b92790cdabe8df976962ba8bc905d_46_1.png)

- 编译时错误是违反编程语言规则的错误，在代码被翻译成可执行形式时被检测到。
- 异常发生在指令在语法上正确但无法执行时。
- 运行时错误是程序编译和运行时发生的任何错误，但产生意外结果。

### 为简单算法编写伪代码。

- 伪代码是解决问题的一系列步骤的非正式描述。
- 解决问题的算法是一系列明确、可执行且终止的步骤。

![](img/750b92790cdabe8df976962ba8bc905d_46_2.png)

## 复习问题

- R1.1 解释使用计算机程序和对计算机进行编程之间的区别。
- R1.2 计算机的哪些部分可以存储程序代码？哪些可以存储用户数据？
- R1.3 计算机的哪些部分用于向用户提供信息？哪些部分获取用户输入？
- R1.4 烤面包机是单功能设备，但计算机可以被编程来执行不同的任务。你的手机是单功能设备，还是可编程计算机？（你的答案将取决于你的手机型号。）
- R1.5 本章提到了哪些编程语言？它们是什么时候发明的？由谁发明的？（在互联网上查找。）
- R1.6 在你自己的计算机或实验室计算机上，找到确切位置（文件夹或目录名）：
  - a. 示例文件 `hello.py`，你使用编辑器编写了该文件。
  - b. Python 程序启动器 `python` 或 `python.exe`。

- R1.7 这个程序打印什么？

```
print('39' + '3')
print(39 + 3)
```





- R1.8 这个程序打印什么？请密切注意空格。

  ```
  print("Hello", "World", "!")
  ```

- R1.9 这个程序中的编译时错误是什么？

  ```
  print("Hello", "World!")
  ```

- R1.10 编写 hello.py 程序的三个版本，使其具有不同的编译时错误。编写一个具有运行时错误的版本。

- R1.11 你如何发现编译时错误？你如何发现运行时错误？

- R1.12 编写一个算法来解决以下问题：一个银行账户初始余额为 10,000 美元。利息按月复利，每月 0.5%。每月提取 500 美元以支付大学费用。经过多少年，账户会被耗尽？

- R1.13 考虑练习 R1.12 中的问题。假设数字（10,000 美元、6%、500 美元）可由用户选择。你开发的算法是否存在不会终止的取值？如果有，请修改算法以确保它始终终止。

- R1.14 为了估算粉刷房屋的成本，油漆工需要知道房屋外墙的表面积。开发一个计算该值的算法。你的输入是房屋的宽度、长度和高度，窗户和门的数量及其尺寸。（假设窗户和门的尺寸统一。）

- R1.15 你想决定是开车去上班还是坐火车。你知道从家到工作地点的单程距离，以及你汽车的燃油效率（每加仑英里数）。你也知道火车票的单程价格。你假设汽油价格为每加仑 4 美元，汽车维护费为每英里 5 美分。编写一个算法来决定哪种通勤方式更便宜。

- R1.16 你想找出汽车使用中有多少比例用于通勤上班，有多少比例用于个人用途。你知道从家到工作地点的单程距离。在某个特定时期，你记录了里程表的起始和结束里程数以及工作天数。编写一个算法来解决这个问题。

- R1.17 在操作指南 1.1 中，你对汽油价格和年度使用量做出了假设来比较汽车。理想情况下，你希望在不做出这些假设的情况下知道哪辆车更划算。为什么计算机程序无法解决这个问题？

- R1.18 \(\pi\) 的值可以根据以下公式计算：

  \[
  \frac{\pi}{4} = 1 - \frac{1}{3} + \frac{1}{5} - \frac{1}{7} + \frac{1}{9} - \dots
  \]

  编写一个计算 \(\pi\) 的算法。由于该公式是无穷级数，而算法必须在有限步骤后停止，你应在得到六位有效数字的结果时停止。

- R1.19 假设你让弟弟负责备份你的工作。为执行他的任务编写一套详细说明。说明他应该多久做一次，以及他需要从哪个文件夹复制哪些文件到哪个位置。说明他应该如何验证备份是否正确执行。

- **商业 R1.20** 想象你和几个朋友去一家高档餐厅，结账时你想在所有人之间分摊金额和小费（15%）。编写伪代码来计算每个人需要支付的金额。你的程序应打印账单金额、小费、总费用以及每个人需要支付的金额。它还应打印每个人支付的金额中有多少用于账单，有多少用于小费。

## 编程练习

- **P1.1** 编写一个程序，打印你选择的问候语，或许可以用非英语的语言。

- **P1.2** 编写一个程序，打印前十个正整数的和，1 + 2 + ... + 10。

- **P1.3** 编写一个程序，打印前十个正整数的积，1 x 2 x ... x 10。（在 Python 中使用 * 表示乘法。）

- **P1.4** 编写一个程序，打印账户在第一年、第二年和第三年后的余额。该账户初始余额为 1,000 美元，年利率为 5%。

- **P1.5** 编写一个程序，在屏幕上的一个方框内显示你的名字，如下所示：

  +------+
  | Dave |
  +------+

- **P1.6** 编写一个程序，用大写字母打印你的名字，例如

  * * * * * * * * * * * * * * * *
  * * * * * * * * * * * * * * * *
  * * * * * * * * * * * * * * * *
  * * * * * * * * * * * * * * * *
  * * * * * * * * * * * * * * * *

- **P1.7** 编写一个程序，打印一个类似于（但不同于）以下内容的面孔：

  ///////////
  (+ o o +)
  | ^ |
  | '-' |
  +-----+

- **P1.8** 编写一个程序，打印一幅模仿皮特·蒙德里安绘画的作品。（如果你不熟悉他的画作，请在互联网上搜索。）使用 @@@@ 或 ::: 等字符序列表示不同颜色，并使用 - 和 | 形成线条。

- **P1.9** 编写一个程序，打印一栋与以下内容完全相同的房子：

  +
  ++
  + + +
  +---+
  | - |
  +-+-+-+

- P1.10 编写一个程序，打印一只会说话的动物，类似于（但不同于）以下内容：

     ^   ^       -----
    ( \_/ )     / Hello \\
    ( = )    < Junior |
     ( )      / Coder! |
    (   )    -------

- P1.11 编写一个程序，在三行分别打印三个项目，例如你三位最好的朋友或最喜欢的电影的名字。

- P1.12 编写一个程序，打印你选择的一首诗。如果你没有最喜欢的诗，请在互联网上搜索“Emily Dickinson”或“e e cummings”。

- P1.13 编写一个程序，使用 * 和 = 字符打印美国国旗。

- **商业 P1.14** 编写一个程序，打印朋友生日的两列列表。在第一列中，打印你最好的朋友的名字；在第二列中，打印他们的生日。

- **商业 P1.15** 在美国没有联邦销售税，因此每个州可以征收自己的销售税。在互联网上查找五个美国州征收的销售税，然后编写一个程序，打印你选择的五个州的税率。

  销售税率

  阿拉斯加：0%
  夏威夷：4%
  ...

- **商业 P1.16** 能够说多种语言是当今劳动力市场中一项宝贵的技能。基本技能之一是学习向他人问候。编写一个程序，打印下表所示问候语的两列列表；在第一列中，打印英语短语；在第二列中，打印你选择的语言中的短语。如果你不说除英语以外的任何语言，请使用在线翻译器或询问朋友。

| 待翻译短语列表 |
| :--- |
| 早上好。 |
| 很高兴认识你。 |
| 请明天给我打电话。 |
| 祝你愉快！ |

## 自检问题答案

- 6. (1) 这样做会非常乏味。
(2) 为一种 CPU 编写的程序不能移植到不同的 CPU 类型。

- 7. 易用性和可移植性。

- 8. 答案因系统而异。典型的答案可能是 `/home/dave/cs1110/hello.py` 或 `c:\Users\Dave\workspace\hello\hello.py`

- 9. 你备份你的文件和文件夹。

- 10. 将 world 改为你的名字（这里是 Dave）：print("Hello, Dave!")

  ```
  print("H")
  print("e")
  print("l")
  print("l")
  print("o")
  ```

- 12. 不会。解释器会查找名为 hello 的项目。你需要将 hello 用引号括起来：print("Hello")

- 13. 我的幸运数字是 17 29

- 14. Hello 一个空行 World

- 15. 这是 ! 符号处的编译时错误。

- 16. 这是 { 符号处的编译时错误。

- 17. 这是一个编译时错误。解释器会报告缩进错误或语法错误，因为普通句子不能用作指令。

- 18. 这是一个运行时错误。毕竟，程序已经被编译以便你运行它。

- 19. 当程序有编译时错误时，解释器会停止翻译指令且不执行程序。

- 20. 4 年：

  | 年份 | 金额 |
  |------|--------|
  | 0 | 10,000 |
  | 1 | 12,000 |
  | 2 | 14,400 |
  | 3 | 17,280 |
  | 4 | 20,736 |

- 21. 分钟数最多是 300 吗？
a. 如果是，答案是 $29.95 \times 1.125 = $33.70$。
b. 如果不是，
1. 计算差值：（分钟数） - 300。
2. 将该差值乘以 0.45。
3. 加上 $29.95。
4. 将总额乘以 1.125。这就是答案。

- 22. 不会。步骤“如果它比目前为止最好的更有吸引力”无法执行，因为没有客观的方法来决定哪张照片更有吸引力。

- 23. 选取第一张照片并将其称为“目前为止最贵的”。对于序列中的每张照片，如果它比“目前为止最贵的”更贵，则丢弃“目前为止最贵的”。将这张照片称为“目前为止最贵的”。被称为“目前为止最贵的”照片是序列中最贵的照片。

- 24. 第一个前面有白色大理石的黑色大理石被标记为蓝色：
○ ○ ● ● ● ●
交换这两个得到
○ ○ ○ ● ● ●
下一个要交换的黑色大理石是
○ ○ ○ ● ● ●
得到
● ● ● ○ ○ ○
接下来的步骤是
● ● ● ○ ○ ○
● ● ● ○ ○ ○
● ● ○ ● ○ ○
现在序列已排序。

- 25. 序列不会终止。考虑输入 ○ ○ ● ○ ● ●。前两个大理石不断被交换。





# 第 2 章
## 使用数字和字符串进行编程

![](img/750b92790cdabe8df976962ba8bc905d_52_0.png)

### 本章目标

- 定义和使用变量与常量
- 理解整数和浮点数的属性与局限性
- 感悟注释和良好代码布局的重要性
- 编写算术表达式和赋值语句
- 创建读取并处理输入、显示结果的程序
- 学习如何使用 Python 字符串
- 使用基本图形和文本创建简单的图形程序

### 本章内容

- **2.1 变量** 30
- 语法 2.1：赋值 31
- 常见错误 2.1：使用未定义的变量 36
- 编程提示 2.1：选择描述性变量名 36
- 编程提示 2.2：不要使用魔法数字 37

- **2.2 算术** 37
- 语法 2.2：调用函数 40
- 常见错误 2.2：舍入误差 43
- 常见错误 2.3：括号不匹配 43
- 编程提示 2.3：在表达式中使用空格 44
- 专题 2.1：导入模块的其他方式 44
- 专题 2.2：结合赋值与算术 44
- 专题 2.3：行连接 45

- **2.3 问题求解：先亲自动手做一遍** 45

- 示例 2.1：计算旅行时间 47

- **2.4 字符串** 48
- 专题 2.4：字符值 53
- 专题 2.5：转义序列 54
- 计算机与社会 2.1：国际字母表与 Unicode 54

- **2.5 输入与输出** 55
- 语法 2.3：字符串格式化输出 57
- 编程提示 2.4：不要等待转换 60
- 操作指南 2.1：编写简单程序 60
- 示例 2.2：计算邮票费用 63
- 计算机与社会 2.2：奔腾浮点数错误 65

- **2.6 图形：简单绘图** 65
- 操作指南 2.2：绘制图形图形 72

数字和字符串（例如显示板上的那些）是任何 Python 程序中重要的数据类型。在本章中，你将学习如何处理数字和文本，以及如何编写使用它们执行有用任务的简单程序。

## 2.1 变量

当你的程序执行计算时，你会希望存储值以便稍后使用。在 Python 程序中，你使用变量来存储值。在本节中，你将学习如何定义和使用变量。

为了说明变量的用法，我们将开发一个解决以下问题的程序。软饮料以罐装和瓶装出售。一家商店提供一包 12 盎司的罐装饮料，其价格与两升装瓶装饮料相同。你应该买哪种？（十二液盎司约等于 0.355 升）。

![](img/750b92790cdabe8df976962ba8bc905d_53_0.png)

哪种含有更多汽水？一包 12 盎司的罐装饮料，还是两升装瓶装饮料？

在我们的程序中，我们将为每包罐数和每罐体积定义变量。然后我们将计算六罐装的体积（升）并打印答案。

### 2.1.1 定义变量

变量是带有名称的存储位置。

变量是计算机程序中的一个存储位置。每个变量都有一个名称并保存一个值。

变量类似于停车场中的停车位。停车位有一个标识符（例如“J 053”），可以停放一辆车。变量有一个名称（例如 cansPerPack），可以保存一个值（例如 6）。

![](img/750b92790cdabe8df976962ba8bc905d_53_1.png)

就像计算机程序中的变量一样，停车位有一个标识符和内容。

#### 语法 2.1 赋值

```
Syntax variableName = value

A variable is defined the first time it is assigned a value.
total = 0
.
.
.
total = bottles * BOTTLE_VOLUME
.
.
.
total = total + cans * CAN_VOLUME

Names of previously defined variables
The expression that replaces the previous value
The same name can occur on both sides. See Figure 2.
Names of previously defined variables
```

> 赋值语句将值存储在变量中。

你使用赋值语句将值放入变量中。这里是一个示例
cansPerPack = 6

> 变量在第一次被赋值时被创建。

赋值语句的左侧由一个变量组成。右侧是一个具有值的表达式。该值存储在变量中。第一次给变量赋值时，变量被创建并用该值初始化。变量定义后，可以在其他语句中使用。例如，
print(cansPerPack)
将打印变量 cansPerPack 中存储的值。

> 给现有变量赋值会替换先前存储的值。

如果给现有变量赋予新值，该值将替换变量的先前内容。例如，
cansPerPack = 8
将变量 cansPerPack 中包含的值从 6 更改为 8。图 1 说明了上面使用的两个赋值语句。

> 赋值运算符 = 不表示数学相等。

= 号不表示左侧等于右侧。相反，右侧的值被放入左侧的变量中。
不要将此赋值运算符与代数中用于表示相等的 = 混淆。赋值是一条执行某项操作的指令——即，将值放入变量中。

![](img/750b92790cdabe8df976962ba8bc905d_54_0.png)

#### 图 1 执行两次赋值

#### 图 2
执行赋值
cansPerPack = cansPerPack + 2

![](img/750b92790cdabe8df976962ba8bc905d_55_0.png)

例如，在 Python 中，编写如下代码是完全合法的
cansPerPack = cansPerPack + 2

第二条语句的意思是查找变量 cansPerPack 中存储的值，向其加 2，并将结果放回 cansPerPack。（参见图 2。）执行此语句的净效果是将 cansPerPack 增加 2。如果语句执行前 cansPerPack 为 8，执行后将设置为 10。当然，在数学中，写 x = x + 2 是没有意义的。没有值能等于它自身加 2。

#### 2.1.2 数字类型

值的数据类型指定了值在计算机中的存储方式以及可以对该值执行哪些操作。

整数是没有小数部分的整数。

浮点数包含小数部分。

计算机处理表示信息的数据值，这些值可以是不同类型。事实上，Python 程序中的每个值都有特定类型。值的 **数据类型** 决定了数据在计算机中的表示方式以及可以对该数据执行哪些操作。由语言本身提供的数据类型称为 **原始数据类型**。Python 支持相当多的数据类型：数字、文本字符串、文件、容器等许多其他类型。程序员还可以定义自己的 **用户定义数据类型**，我们将在第 9 章中详细介绍。

在 Python 中，有几种不同的数字类型。**整数** 值是没有小数部分的整数。例如，任何一包罐装饮料中必须有整数个罐子——你不能有半个罐子。在 Python 中，此类型称为 **int**。当需要小数部分时（例如数字 0.355），我们使用 **浮点数**，在 Python 中称为 **float**。

当 6 或 0.355 这样的值出现在 Python 程序中时，它被称为 **数字字面量**。如果数字字面量有小数点，则它是浮点数；否则，它是整数。表 1 显示了如何在 Python 中编写整数和浮点字面量。

Python 中的变量可以存储任何类型的值。数据类型与 *值* 相关联，而非变量。例如，考虑用 int 类型值初始化的这个变量：

```
taxRate = 5
```

同一个变量之后可以保存 float 类型的值：

```
taxRate = 5.5
```

| 数字 | 类型 | 注释 |
| :--- | :--- | :--- |
| 6 | int | 整数没有小数部分。 |
| -6 | int | 整数可以是负数。 |
| 0 | int | 零是整数。 |
| 0.5 | float | 带有小数部分的数字类型为 float。 |
| 1.0 | float | 带有小数部分 .0 的整数类型为 float。 |
| 1E6 | float | 指数记法的数字：1 × 10⁶ 或 1000000。指数记法的数字始终为 float 类型。 |
| 2.96E-2 | float | 负指数：2.96 × 10⁻² = 2.96 / 100 = 0.0296 |
| 100,000 | ❌ | 错误：不要使用逗号作为小数分隔符。 |
| 3 1/2 | ❌ | 错误：不要使用分数；使用小数记法：3.5。 |

它甚至可以保存字符串：
`taxrate = "Non-taxable" # Not recommended`

但是，这不是个好主意。如果你使用变量且它包含意外类型的值，你的程序中将发生错误。相反，一旦你用特定类型的值初始化变量，就应当注意继续在该变量中存储相同类型的值。

例如，因为税率不一定是整数，所以用浮点值初始化 taxrate 变量是个好主意，即使它碰巧是整数：

`taxrate = 5.0 # Tax rates can have fractional parts`

这有助于你记住 taxrate 可以包含浮点值，即使初始值没有小数部分。

#### 2.1.3 变量名

定义变量时，你需要为其命名以说明其用途。在 Python 中命名任何事物时，都必须遵循几条简单规则：

- 名称必须以字母或下划线 (_) 字符开头，其余字符必须是字母、数字或下划线。
- 不能使用 ? 或 % 等其他符号。名称中也不允许有空格。你可以使用大写字母表示单词边界，如 cansPerPack。这种命名约定称为驼峰命名法，因为名称中间的大写字母看起来像骆驼的峰。

![](img/750b92790cdabe8df976962ba8bc905d_56_0.png)





| Variable Name | Comment |
|---|---|
| canVolume1 | 变量名由字母、数字和下划线字符组成。 |
| x | 在数学中，你会使用 x 或 y 这样的短变量名。在 Python 中这是合法的，但并不常见，因为这会使程序更难理解（参见第 36 页的编程提示 2.1）。 |
| CanVolume | 注意：变量名区分大小写。这个变量名与 canVolume 不同，并且违反了变量名应以小写字母开头的约定。 |
| 6pack | 错误：变量名不能以数字开头。 |
| can volume | 错误：变量名不能包含空格。 |
| class | 错误：不能将保留字用作变量名。 |
| 1tr/fl.oz | 错误：不能使用 / 或 . 这样的符号。 |

- 3. 名称**区分大小写**，也就是说，`canVolume` 和 `canvolume` 是不同的名称。

- 4. 不能将 **保留字** 如 `if` 或 `class` 用作名称；这些词专门保留用于它们在 Python 中的特殊含义。（有关 Python 中所有保留字的列表，请参见附录 C。）

这些是 Python 语言的严格规则。你还应该遵守两条“良好品味”规则。

- 1. 使用描述性名称（如 `cansPerPack`）比使用简略名称（如 `cp`）更好。

按照惯例，变量名应以小写字母开头。

- 2. 大多数 Python 程序员使用以小写字母开头的变量名（如 `cansPerPack`）。相比之下，全大写名称（如 `CAN_VOLUME`）表示常量。以大写字母开头的名称通常用于用户定义的数据类型（如 `GraphicsWindow`）。

表 2 显示了 Python 中合法和非法变量名的示例。

### 2.1.4 常量

在整个程序中，应使用常量来表示保持不变的值。

常量变量，或简称 **常量**，是指在被赋予初始值后其值不应再更改的变量。某些语言提供显式机制来将变量标记为常量，如果你尝试为变量赋予新值，它们会生成语法错误。Python 将确保常量不被更改的责任留给程序员。因此，常见的做法是使用全大写字母作为名称来指定常量变量。

```
BOTTLE_VOLUME = 2.0
MAX_SIZE = 100
```

遵循此惯例，你可以向自己和他人说明，你打算让名称全为大写字母的变量在整个程序中保持为常量。在程序中使用带名称的常量来解释数值，是良好的编程风格。

例如，比较以下语句
totalVolume = bottles * 2
和
totalVolume = bottles * BOTTLE_VOLUME
阅读第一条语句的程序员可能不理解数字 2 的含义。第二条语句使用了带名称的常量，使计算更加清晰：

### 2.1.5 注释

随着程序变得越来越复杂，你应该添加注释，即对代码的人类读者的解释。例如，下面是一个解释常量中使用的值的注释：

![](img/750b92790cdabe8df976962ba8bc905d_58_0.png)

```
CAN_VOLUME = 0.355 # Liters in a 12-ounce can
```

此注释向人类读者解释了值 0.355 的含义。解释器根本不会执行注释。它会忽略从 # 分隔符到行尾的所有内容。

就像电视评论员解释新闻一样，你在程序中使用注释来解释其行为。

提供注释是一种良好的做法。这有助于阅读你代码的程序员理解你的意图。此外，在审查自己的程序时，你也会发现注释很有用。在源文件顶部提供一个解释程序目的的注释。在教科书中，我们对这些注释使用以下样式。

使用注释为阅读你代码的人添加解释。解释器会忽略注释。

```
##
# This program computes the volume (in liters) of a six-pack of soda cans.
#
```

现在你已经了解了变量、常量、赋值语句和注释，我们准备编写一个程序来解决本章开头的问题。该程序显示一六罐装听装饮料的体积以及一六罐装和一个两升瓶的总体积。我们为听装饮料和瓶装饮料的体积使用常量。totalVolume 变量被初始化为听装饮料的体积。使用赋值语句，我们添加瓶装饮料的体积。从程序输出可以看出，一六罐装听装饮料含有超过两升的苏打水。

## ch02/volume1.py

```
##
# This program computes the volume (in liters) of a six-pack of soda
# cans and the total volume of a six-pack and a two-liter bottle.
#
#
# Liters in a 12-ounce can and a two-liter bottle.
CAN_VOLUME = 0.355
BOTTLE_VOLUME = 2.0
#
# Number of cans per pack.
cansPerPack = 6

# Calculate total volume in the cans.
totalVolume = cansPerPack * CAN_VOLUME
print("A six-pack of 12-ounce cans contains", totalVolume, "liters.")

# Calculate total volume in the cans and a 2-liter bottle.
totalVolume = totalVolume + BOTTLE_VOLUME
print("A six-pack and a two-liter bottle contain", totalVolume, "liters.")
```

## 程序运行

一六罐装 12 盎司听装饮料含有 2.13 升。
一六罐装和一个两升瓶含有 4.13 升。

![](img/750b92790cdabe8df976962ba8bc905d_59_0.png)

- 1. 定义一个适合存储一箱中瓶子数量的变量。
- 2. 以下语句有什么问题？
  - ounces per liter = 28.35
- 3. 定义两个变量 unitPrice 和 quantity，分别存储单瓶的单价和购买的瓶数。使用合理的初始值。
- 4. 使用 Self Check 3 中声明的变量显示总购买价格。
- 5. 某些饮料以四罐装而非六罐装出售。你将如何修改 volume1.py 程序来计算总体积？
- 6. 为什么 volume1.py 程序中的变量 totalVolume 不能是常量变量？
- 7. 你将如何使用停车位类比来解释赋值？

## 练习

现在你可以尝试本章末尾的这些练习：R2.1、R2.2、P2.1。

![](img/750b92790cdabe8df976962ba8bc905d_59_1.png)

## 使用未定义的变量

变量在第一次使用之前必须被创建和初始化。例如，以下语句序列是不合法的：

```
canVolume = 12 * literPerOunce # Error: literPerOunce has not yet been created.
literPerOunce = 0.0296
```

在你的程序中，语句按顺序执行。当虚拟机执行第一条语句时，它不知道 literPerOunce 会在下一行创建，并会报告“未定义名称”错误。补救方法是重新排列语句，使每个变量在使用之前都被创建和初始化。

![](img/750b92790cdabe8df976962ba8bc905d_59_2.png)

## 选择描述性变量名

我们本可以使用较短的变量名（如 cv = 0.355）来节省大量输入。

不过，将此声明与我们实际使用的声明进行比较。哪个更易读？无需比较。仅阅读 canVolume 要比阅读 cv 然后弄清楚它一定表示“听装体积”轻松得多。当程序由多个人编写时，这一点尤为重要。对你来说，cv 代表听装体积而不是当前速度可能显而易见，但多年后需要更新你代码的人会觉得显而易见吗？更何况，三个月后你查看代码时，自己还能记得 cv 是什么意思吗？

## 不要使用魔术数字

魔术数字是指出现在代码中却没有解释的数值常量。例如，

```
totalVolume = bottles * 2
```

为什么是 2？瓶子的体积是听装的两倍吗？不，原因是每个瓶子含有 2 升。使用带名称的常量来使代码具有自文档性：

```
BOTTLE_VOLUME = 2.0
totalVolume = bottles * BOTTLE_VOLUME
```

使用带名称的常量还有另一个原因。假设情况发生变化，瓶装体积现在是 1.5 升。如果你使用了带名称的常量，只需进行一次更改，就完成了。否则，你必须查看程序中每个值为 2 的地方，并思考它是否表示瓶装体积或其他含义。在超过几页的程序中，这非常乏味且容易出错。

即使是最合理的宇宙常数总有一天也会改变。你认为一年有 365 天吗？你在火星上的客户会对你这种愚蠢的偏见感到非常不满。创建一个常量

```
DAYS_PER_YEAR = 365
```

![](img/750b92790cdabe8df976962ba8bc905d_60_0.png)

![](img/750b92790cdabe8df976962ba8bc905d_60_1.png)

> 我们更喜欢易于理解的程序，而不是那些看起来像靠魔法运作的程序。

## 2.2 算术

在以下部分中，你将学习如何在 Python 中进行算术计算。

### 2.2.1 基本算术运算

Python 支持与计算器相同的四种基本算术运算——加法、减法、乘法和除法——但它对乘法和除法使用不同的符号。

![](img/750b92790cdabe8df976962ba8bc905d_60_2.png)

你必须写 a * b 来表示乘法。与数学不同，你不能写 a b、a · b 或 a × b。同样，除法始终用 / 表示，绝不用 a 或分数线。

```
For example, \frac{a+b}{2} becomes (a + b) / 2.
```

算术运算的符号 + - * / 称为运算符。变量、字面量、运算符和括号的组合称为表达式。例如，(a + b) / 2 是一个表达式。





括号的用法与代数中完全相同：用于指示表达式各部分应按什么顺序计算。例如，在表达式 (a + b) / 2 中，先计算和 a + b，然后将和除以 2。相比之下，在表达式 a + b / 2 中，只有 b 被 2 除，然后形成 a 与 b / 2 的和。与常规代数记法一样，乘法和除法的优先级高于加法和减法。例如，在表达式 a + b / 2 中，/ 先执行，尽管 + 运算符位于更左侧。同样，与代数一样，优先级相同的运算符按从左到右的顺序执行。例如，10 - 2 - 3 等于 8 - 3 或 5。如果在算术表达式中混合使用整数和浮点值，结果是浮点值。例如，7 + 4.0 是浮点值 11.0。

在算术表达式中混合使用整数和浮点值会产生浮点值。

### 2.2.2 幂运算

Python 使用指数运算符 '**' 来表示幂运算。例如，数学表达式 p^2 的 Python 等价形式是 a ** 2。注意，两个星号之间不能有空格。与数学一样，指数运算符的优先级高于其他算术运算符。例如，10 ** 2 * 3 等于 10^2 * 3 = 300。与其他算术运算符不同，幂运算符从右到左求值。因此，Python 表达式 10 ** 2 ** 3 等价于 10 ** (2^3) = 10^8 = 100,000,000。

在代数中，你使用分数和指数将表达式以紧凑的二维形式排列。在 Python 中，你必须以线性形式编写所有表达式。例如，数学表达式

![](img/750b92790cdabe8df976962ba8bc905d_61_0.png)

变为

```
b * (1 + r / 100) ** n
```

图 3 展示了如何分析此类表达式。

![](img/750b92790cdabe8df976962ba8bc905d_61_1.png)

图 3 分析表达式

### 2.2.3 向下取整除法与余数

// 运算符计算向下取整除法，其中余数被丢弃。

使用 / 运算符除以两个整数时，得到一个浮点值。例如，7 / 4 得到 1.75。但是，我们也可以使用 // 运算符执行向下取整除法。对于正整数，向下取整除法计算商并丢弃小数部分。向下取整除法 7 // 4 的结果为 1，因为 7 除以 4 等于 1.75，小数部分为 0.75（被丢弃）。

% 运算符计算向下取整除法的余数。

如果你关心向下取整除法的余数，请使用 % 运算符。表达式 7 % 4 的值为 3，即 7 除以 4 的向下取整除法的余数。% 符号在代数中没有对应物。选择它是因为它看起来与 / 相似，且余数运算与除法相关。该运算符称为模运算。（有些人称其为 modulo 或 mod。）它与某些计算器上的百分比运算无关。

![](img/750b92790cdabe8df976962ba8bc905d_62_0.png)

向下取整除法和 % 运算符可得出存满便士的存钱罐中的美元和分值。

以下是 // 和 % 运算的典型用法。假设存钱罐中有一定数量的便士：pennies = 1729 你想确定其美元和分值。通过除以 100 进行向下取整除法来获取美元：dollars = pennies // 100 # 将 dollars 设置为 17 向下取整除法丢弃余数。要获取余数，请使用 % 运算符：cents = pennies % 100 # 将 cents 设置为 29 有关更多示例，请参见表 3。向下取整除法和模运算也定义用于负整数和浮点数。然而，这些定义相当技术性，本书不予介绍。

| 表达式（其中 n = 1729） | 值 | 注释 |
| :--- | :--- | :--- |
| n % 10 | 9 | 对于任何正整数 n，n % 10 是 n 的最后一位数字。 |
| n // 10 | 172 | 这是去掉最后一位数字后的 n。 |
| n % 100 | 29 | n 的最后两位数字。 |
| n % 2 | 1 | 如果 n 是偶数，n % 2 为 0；如果 n 是奇数，n % 2 为 1（前提是 n 不是负数） |
| -n // 10 | -173 | -173 是小于或等于 -172.9 的最大整数。本书不会对负数使用向下取整除法。 |

### 2.2.4 调用函数

> 函数可以返回一个值，该值可像字面量值一样使用。

你在第 1 章中了解到，函数是执行特定任务的一组编程指令。我们一直在使用 print 函数来显示信息，但 Python 中还有许多其他可用函数。在本节中，你将了解更多关于处理数字的函数。

大多数函数 **返回** 一个值。也就是说，当函数完成其任务时，它会将一个值传回调用函数的位置。一个示例是 abs 函数，它返回其数值参数的绝对值——即没有符号的值。例如，调用 abs(-173) 返回值 173。

函数返回的值可以存储在变量中：

distance = abs(x)

实际上，返回的值可以在任何可以使用相同类型值的地方使用：

print("The distance from the origin is", abs(x))

abs 函数需要数据来执行其任务，即用于计算绝对值的数字。如前所述，你提供给函数的数据是调用的参数。例如，在调用

abs(-10)

中，值 -10 是传递给 abs 函数的参数。

调用函数时，必须提供正确数量的参数。abs 函数恰好接受一个参数。如果你调用

abs(-10, 2)

或

abs()

你的程序将生成错误消息。

某些函数具有可选参数，仅在特定情况下提供。一个示例是 round 函数。当用一个参数调用时，例如

round(7.625)

函数返回最接近的整数；在此例中为 8。当用两个参数调用时，第二个参数指定所需的小数位数。

### 语法 2.2 调用函数

![](img/750b92790cdabe8df976962ba8bc905d_63_0.png)

| 函数 | 返回值 |
|---|---|
| abs(x) | x 的绝对值。 |
| round(x) | 将浮点值 x 四舍五入为整数 |
| round(x, n) | 或保留 n 位小数。 |
| max(x1, x2, ..., xn) | 参数中的最大值。 |
| min(x1, x2, ..., xn) | 参数中的最小值。 |

例如，
round(7.625, 2)
是 7.63。

说明可选参数有两种常见样式。本书采用的一种样式，展示了带有和不带可选参数的不同函数调用。
round(x) # 将 x 四舍五入为整数。
round(x, n) # 将 x 四舍五入为 n 位小数。

第二种样式用于 Python 的标准文档，使用方括号表示可选参数。
round(x[, n]) # 将 x 四舍五入为整数或 n 位小数。

最后，某些函数（如 max 和 min 函数）接受任意数量的参数。
cheapest = min(7.25, 10.95, 5.95, 6.05)
将变量 cheapest 设置为函数参数的最小值；在此例中为数字 5.95。

表 4 显示了本节介绍的函数。

### 2.2.5 数学函数

Python 有一个标准库，为你的代码提供函数和数据类型。

Python 语言本身相对简单，但 Python 包含一个可用于创建强大程序的标准库。库是由他人编写并翻译好的代码集合，可直接用于你的程序。标准库是被视为语言一部分且必须随任何 Python 系统一起包含的库。

Python 的标准库组织为模块。相关函数和数据类型被分组到同一模块中。模块中定义的函数必须在使用前显式加载到你的程序中。Python 的 math 模块包含多个数学函数。要使用此模块中的任何函数，必须先导入该函数。例如，要使用计算其参数平方根的 sqrt 函数，首先包含语句

库函数必须先导入到你的程序中才能使用。

```
from math import sqrt
```

在程序文件的顶部。然后你可以简单地调用该函数，如下所示：

```
y = sqrt(x)
```



| 函数 | 返回值 |
|---|---|
| sqrt(x) | x 的平方根。(x >= 0) |
| trunc(x) | 将浮点数 x 截断为整数。 |
| cos(x) | x 的余弦（弧度制）。 |
| sin(x) | x 的正弦（弧度制）。 |
| tan(x) | x 的正切（弧度制）。 |
| exp(x) | e^x |
| degrees(x) | 将 x 弧度转换为角度（即，返回 x * 180/pi） |
| radians(x) | 将 x 角度转换为弧度（即，返回 x * pi/180） |
| log(x) | x 的自然对数（底数为 e） |
| log(x, base) | x 以给定底数的对数。 |

表 5 显示了 math 模块中定义的其他函数。

虽然大多数函数都定义在模块中，但少数函数（例如 print 和前一节介绍的函数）可以在不导入任何模块的情况下使用。这些函数称为内置函数，因为它们作为语言本身的一部分定义，可以直接在程序中使用。

| 数学表达式 | Python 表达式 | 注释 |
|---|---|---|
| (x + y) / 2 | (x + y) / 2 | 必须使用括号；x + y / 2 计算的是 x + y/2。 |
| xy / 2 | x * y / 2 | 不需要括号；优先级相同的运算符从左到右求值。 |
| (1 + r/100)^n | (1 + r / 100) ** n | 必须使用括号。 |
| sqrt(a^2 + b^2) | sqrt(a ** 2 + b ** 2) | 必须从 math 模块导入 sqrt 函数。 |
| pi | pi | pi 是 math 模块中声明的常数。 |

![](img/750b92790cdabe8df976962ba8bc905d_65_0.png)

- 8. 银行账户每年计息一次。在 Python 中，如何计算第一年获得的利息？假设变量 percent 和 balance 均包含浮点数值。
- 9. 在 Python 中，如何计算一个正方形的边长，其面积存储在变量 area 中？
- 10. 球体的体积由以下公式给出：

  \( V = \frac{4}{3}\pi r^3 \)

  如果半径由包含浮点数值的变量 radius 给出，请编写计算体积的 Python 表达式。
- 11. 1729 // 10 和 1729 % 10 的值是多少？
- 12. 如果 n 是正数，(n // 10) % 10 的值是多少？

**练习** 现在你可以尝试本章末尾的这些练习：R2.3、R2.5、P2.4、P2.5。

## 常见错误 2.2

### 舍入误差

在使用浮点数进行计算时，舍入误差是无法避免的。你很可能在手动计算时自己就遇到过这种现象。如果将 1 / 3 计算到小数点后两位，结果是 0.33。再乘以 3，得到的是 0.99，而不是 1.00。

在处理器硬件中，数字以二进制数系统表示，仅使用数字 0 和 1。与十进制数字一样，当丢失二进制位时，也会出现舍入误差。它们可能出现在你意想不到的位置。

下面是一个例子。

```
price = 4.35
quantity = 100
total = price * quantity   # Should be 100 * 4.35 = 435
print(total)               # Prints 434.99999999999994
```

在二进制系统中，4.35 没有精确的表示，就像十进制系统中 1/3 没有精确的表示一样。计算机使用的表示略小于 4.35，因此 100 倍的该值略小于 435。

你可以通过四舍五入到最接近的整数，或在小数点后显示固定位数的数字来处理舍入误差（参见第 2.5.3 节）。

## 常见错误 2.3

### 括号不匹配

考虑以下表达式

```
((a + b) * t / 2 * (1 - t)
```

它有什么问题？数一下括号。有三个 ( 和两个 )。括号 *不匹配*。这种输入错误在复杂表达式中非常常见。

现在考虑这个表达式。

```
((a + b) * t) / (2 * (1 - t)
```

这个表达式有三个 ( 和三个 )，但它仍然不正确。在表达式中间，

```
(a + b) * t) / (2 * (1 - t)
↑
```

这里只有 1 个 ( 但有两个 )，这是一个错误。在表达式的任何位置，( 的计数必须大于或等于 ) 的计数，并且在表达式末尾，两个计数必须相同。

这里有一个简单的技巧，可以在不使用纸笔的情况下更轻松地计数。大脑很难同时保持两个计数。扫描表达式时，只保留一个计数。从第一个左括号开始设为 1，每看到一个左括号就加 1，每看到一个右括号就减 1。扫描表达式时大声说出数字。如果计数低于零，或者在末尾不为零，则括号不匹配。例如，扫描前一个表达式时，你会咕哝

```
(a + b) * t) / (2 * (1 - t)
1   0  -1
```

这样你就能找到错误。

## 编程提示 2.3

### 表达式中使用空格

![](img/750b92790cdabe8df976962ba8bc905d_67_0.png)

阅读下面的代码更容易

```
x1 = (-b + sqrt(b ** 2 - 4 * a * c)) / (2 * a)
```

比

```
x1=(-b+sqrt(b**2-4*a*c))/(2*a)
```

只需在所有运算符（+ - * / % 等等）周围加上空格。但是，不要在一元减号后加空格：一元减号用于对单个数量取负，例如 -b。这样，它可以轻松与二元减号区分开来，例如 a - b。

通常不在函数名后加空格。也就是说，写 sqrt(x) 而不是 sqrt (x)。

## 专题 2.1

### 导入模块的其他方式

![](img/750b92790cdabe8df976962ba8bc905d_67_1.png)

Python 提供了几种不同的方式将函数从模块导入到你的程序中。你可以像这样从同一个模块导入多个函数：

```
from math import sqrt, sin, cos
```

你也可以将模块的全部内容导入到你的程序中：

```
from math import *
```

或者，你可以使用语句导入模块：

```
import math
```

使用这种形式的 import 语句时，你需要在每个函数调用前添加模块名和一个句点，例如：

```
y = math.sqrt(x)
```

一些程序员偏好这种风格，因为它非常明确地表明某个特定函数属于哪个模块。

## 专题 2.2

### 结合赋值和算术运算

![](img/750b92790cdabe8df976962ba8bc905d_67_2.png)

在 Python 中，你可以结合算术运算和赋值。例如，语句

```
total += cans
```

是以下语句的简写：

```
total = total + cans
```

同样，

```
total *= 2
```

是编写以下内容的另一种方式：

total = total + 2

许多程序员发现这是一个方便的简写，尤其是在按 1 递增或递减时：

count += 1

如果你喜欢，可以在自己的代码中使用它。为简单起见，本书不会使用它。

## 专题 2.3

### 行连接

![](img/750b92790cdabe8df976962ba8bc905d_68_0.png)

如果你有一个太长而无法放在单行上的表达式，可以在括号内换行继续编写。例如，

```
x1 = ((-b + sqrt(b ** 2 - 4 * a * c)) / (2 * a)) # Ok
```

但是，如果你省略最外层的括号，就会出现错误：

```
x1 = -b + sqrt(b ** 2 - 4 * a * c) / (2 * a) # Error
```

第一行是一个完整的语句，Python 解释器会对其进行处理。下一行 / (2 * a) 单独来看没有意义。

连接长行的第二种形式。如果一行的最后一个字符是反斜杠，则该行会与下一行连接：

```
x1 = (-b + sqrt(b ** 2 - 4 * a * c)) \
/ (2 * a)) # Ok
```

你必须非常小心，不要在反斜杠后放置任何空格或制表符。在本书中，我们只使用第一种行连接形式。

## 2.3 问题解决：先亲手做一遍

在前一节中，你学习了如何在 Python 中表达计算。当你被要求编写程序来解决问题时，你可能会自然地考虑计算的 Python 语法。但是，在开始编程之前，你应该先采取一个非常重要的步骤：亲手进行计算。如果你自己无法计算出解决方案，那么你不太可能编写出自动化该计算的程序。

为了说明手动计算的用途，请考虑以下问题：需要沿墙放置一排黑白相间的瓷砖。出于美观原因，建筑师规定第一块和最后一块瓷砖必须是黑色的。

给定可用空间和每块瓷砖的宽度，你的任务是计算所需的瓷砖数量以及两端的间隙。

![](img/750b92790cdabe8df976962ba8bc905d_68_1.png)





为典型情况选取具体数值，用于手工计算。

为了使问题更具体，让我们假设以下尺寸：

- 总宽度：100 英寸
- 瓷砖宽度：5 英寸

显而易见的解决方案是用 20 块瓷砖填满空间，但这行不通——最后一块瓷砖会是白色的。

相反，这样看待这个问题：第一块瓷砖必须始终是黑色的，然后我们添加若干组黑白配对：

![](img/750b92790cdabe8df976962ba8bc905d_69_0.png)

第一块瓷砖占用 5 英寸，剩下 95 英寸由配对覆盖。每组宽 10 英寸。因此配对数量为 95 / 10 = 9.5。但是，我们需要舍弃小数部分，因为不能有瓷砖配对的分数。

因此，我们将使用 9 组瓷砖配对或 18 块瓷砖，加上最初的黑色瓷砖。总共需要 19 块瓷砖。

瓷砖跨度为 19 x 5 = 95 英寸，剩余总间隙为 100 - 19 x 5 = 5 英寸。

间隙应均匀分布在两端。每端间隙为 (100 - 19 x 5) / 2 = 2.5 英寸。

此计算为我们提供了足够的信息，可以制定一个算法，用于任意的总宽度和瓷砖宽度值。

```
number of pairs = integer part of (total width - tile width) / (2 x tile width)
number of tiles = 1 + 2 x number of pairs
gap at each end = (total width - number of tiles x tile width) / 2
```

由此可见，手工计算能让我们对问题有足够的洞察，从而轻松开发出算法。

## 自我检查

- 13. 将计算瓷砖数量和间隙宽度的伪代码翻译成 Python。

- 14. 假设建筑师指定了黑色、灰色和白色瓷砖的图案，如下所示：

![](img/750b92790cdabe8df976962ba8bc905d_69_1.png)

同样，第一块和最后一块瓷砖应该是黑色的。你需要如何修改算法？

- 15. 一个机器人需要用交替的黑白瓷砖铺设地板。开发一个算法，给定行号和列号，输出颜色（0 表示黑色，1 表示白色）。先从特定的行和列值开始，然后推广。

![](img/750b92790cdabe8df976962ba8bc905d_69_2.png)

![](img/750b92790cdabe8df976962ba8bc905d_70_0.png)

- 16. 对于某辆特定汽车，第 1 年的维修和保养费用估计为 100 美元；第 10 年为 1,500 美元。假设维修费用每年增加相同的金额，开发伪代码来计算第 3 年的维修费用，然后推广到第 n 年。

- 17. 瓶子的形状近似为两个圆柱体，半径分别为 r1 和 r2，高度分别为 h1 和 h2，由一个高度为 h3 的圆锥台连接。使用圆柱体体积公式 V = πr^2h 和圆锥台体积公式 V = π((r1^2 + r1r2 + r2^2) * h3) / 3，开发伪代码来计算瓶子的体积。使用已知体积的实际瓶子作为样本，对你的伪代码进行手工计算。

立即练习 现在你可以尝试本章末尾的练习：R2.15、R2.17、R2.18。

## 已解示例 2.1 计算行驶时间

![](img/750b92790cdabe8df976962ba8bc905d_70_1.png)

问题描述 一个机器人需要取回位于路旁岩石地带的一个物品。机器人在道路上的行驶速度比在岩石地带快，因此它希望先在道路上行驶一定距离，然后再直线前往物品。手工计算到达物品需要多长时间。

![](img/750b92790cdabe8df976962ba8bc905d_70_2.png)

你的任务是根据以下输入，计算机器人到达目标所需的总时间：

- 机器人与物品在 x 和 y 方向上的距离（dx 和 dy）
- 机器人在道路和岩石地带上的速度（s1 和 s2）
- 第一段的长度 l1（在道路上）

为了使问题更具体，让我们假设以下尺寸：

![](img/750b92790cdabe8df976962ba8bc905d_70_3.png)

![](img/750b92790cdabe8df976962ba8bc905d_70_4.png)

总时间是遍历两段的时间。遍历第一段的时间仅仅是该段长度除以速度：6 公里除以 5 公里/小时，即 1.2 小时。

![](img/750b92790cdabe8df976962ba8bc905d_71_0.png)

要计算第二段的时间，我们首先需要知道其长度。它是直角边长为 3 和 4 的直角三角形的斜边。

因此，其长度为 \(\sqrt{3^2 + 4^2} = 5\)。以 2 公里/小时的速度，遍历它需要 2.5 小时。总行程时间为 3.7 小时。

此计算为我们提供了足够的信息，可以制定一个算法来计算任意参数的总行程时间：

- 第一段时间 = l1 / s1
- 第二段长度 = (dx - l1)^2 + dy^2 的平方根
- 第二段时间 = 第二段长度 / s2
- 总时间 = 第一段时间 + 第二段时间

翻译成 Python，计算如下

```
segment1Time = segment1Length / segment1Speed
segment2Length = sqrt((xDistance - segment1Length) ** 2 + yDistance ** 2)
segment2Time = segment2Length / segment2Speed
totalTime = segment1Time + segment2Time
```

请注意，我们使用的变量名比 \(dx\) 或 \(s_1\) 更长、更具描述性。手工计算时，使用较短的名称很方便，但你应该在程序中将它们改为具有描述性的名称。

## 2.4 字符串

字符串是字符序列。

许多程序处理文本，而不是数字。文本由字符组成：字母、数字、标点符号、空格等。字符串是字符序列。例如，字符串 "Hello" 是五个字符的序列。

![](img/750b92790cdabe8df976962ba8bc905d_71_1.png)

### 2.4.1 字符串类型

你已经在诸如 print("Hello") 这样的打印语句中见过字符串了

字符串可以存储在变量中
greeting = "Hello"

并在需要时像数值一样访问：
print(greeting)

> 字符串字面量表示特定的字符串。

一个 **字符串字面量** 表示特定的字符串（例如 "Hello"），就像数字字面量（例如 2）表示特定的数字一样。在 Python 中，字符串字面量是通过将字符序列包含在匹配的单引号或双引号对中来指定的。

```
print("This is a string.", 'So is this.')
```

通过允许两种类型的分隔符，Python 使在字符串中包含撇号或引号变得容易。

```
message = 'He said "Hello"'
```

在本书中，我们在字符串周围使用双引号，因为这是许多其他编程语言中的常见惯例。但是，交互式 Python 解释器始终使用单引号显示字符串。

> len 函数返回字符串中的字符数。

字符串中的字符数称为字符串的 _长度_。例如，"Harry" 的长度是 5。你可以使用 Python 的 `len` 函数来计算字符串的长度：

```
length = len("World!") # length is 6
```

长度为 0 的字符串称为 _空字符串_。它不包含任何字符，写作 "" 或 ''。

### 2.4.2 连接和重复

> 使用 + 运算符连接字符串；也就是说，将它们放在一起以生成更长的字符串。

给定两个字符串，例如 "Harry" 和 "Morgan"，你可以将它们 **连接** 成一个长字符串。结果由第一个字符串中的所有字符，后跟第二个字符串中的所有字符组成。在 Python 中，你使用 + 运算符来连接两个字符串。例如，

```
firstName = "Harry"
lastName = "Morgan"
name = firstName + lastName
```

结果是字符串
"HarryMorgan"

如果你希望名和姓之间用空格分隔呢？没问题：

```
name = firstName + " " + lastName
```

该语句连接三个字符串：firstName、字符串字面量 " " 和 lastName。结果是
"Harry Morgan"

当 + 运算符左侧或右侧的表达式是字符串时，另一个也必须是字符串，否则会发生语法错误。你不能将字符串与数值连接。

你还可以生成一个由重复字符串多次得到的字符串。例如，假设你需要打印一条虚线。与其指定一个包含 50 个短横线的字面量字符串，不如使用 * 运算符来创建一个由字符串 "-" 重复 50 次组成的字符串。例如，

```
dashes = "-" * 50
```





结果是字符串

```
"...................................."
```

字符串可以使用 * 运算符进行重复。

任意长度的字符串都可以使用 * 运算符进行重复。例如，以下语句

```
message = "Echo... "
print(message * 5)
```

显示

```
Echo... Echo... Echo... Echo... Echo...
```

字符串复制的倍数必须是整数值。倍数可以出现在 * 运算符的任一侧，但常见做法是将字符串放在左侧，整数倍数放在右侧。

### 2.4.3 数字与字符串之间的转换

有时有必要将数值转换为字符串。例如，假设您需要将一个数字附加到字符串末尾。您无法将字符串和数字连接：

```
name = "Agent " + 1729 # Error: Can only concatenate strings
```

因为字符串连接只能在两个字符串之间进行，所以必须先将数字转换为字符串。

要生成数值的字符串表示形式，请使用 str 函数。

语句

```
str(1729)
```

将整数值 1729 转换为字符串 "1729"。str 函数解决了我们的问题：

```
id = 1729
name = "Agent " + str(id)
```

str 函数也可用于将浮点值转换为字符串。

int 和 float 函数将包含数字的字符串转换为数值。

同样地，要将包含数字的字符串转换为数值，请使用 int 和 float 函数：

```
id = int("1729")
price = float("17.29")
```

当字符串来自用户输入时，此转换非常重要（参见第 2.5.1 节）。

传递给 int 或 float 函数的字符串只能由指定类型的字面量所包含的字符组成。例如，语句

```
value = float("17x29")
```

会生成运行时错误，因为字母 "x" 不能是浮点字面量的一部分。

前后的空格将被忽略：int(" 1729 ") 仍然是 1729。

### 2.4.4 字符串与字符

字符串是 Unicode 字符序列（参见 Computing & Society 2.1）。您可以根据字符在字符串中的位置访问单个字符。此位置称为字符的索引。

字符串位置从 0 开始计数。

第一个字符的索引为 0，第二个字符的索引为 1，以此类推。

| H | a | r | r | y |
|---|---|---|---|---|
| 0 | 1 | 2 | 3 | 4 |

![](img/750b92790cdabe8df976962ba8bc905d_74_0.png)

字符串是字符序列。

单个字符使用特殊的下标表示法进行访问，其中位置用方括号括起来。例如，如果变量 name 定义为

```
name = "Harry"
```

语句

```
first = name[0]
last = name[4]
```

从字符串中提取两个不同的字符。第一条语句提取第一个字符作为字符串 "H" 并将其存储在变量 first 中。第二条语句提取位置 4 处的字符（在此例中为最后一个字符），并将其存储在变量 last 中。

![](img/750b92790cdabe8df976962ba8bc905d_74_1.png)

索引值必须在有效的字符位置范围内，否则将在运行时生成“索引超出范围”异常。可以使用 len 函数来确定最后一个索引的位置，即字符串中的最后一个字符。

```
pos = len(name) - 1 # Length of "Harry" is 5
last = name[pos] # last is set to "y"
```

以下程序将这些概念付诸实践。该程序用字符串初始化两个变量，一个是你的名字，另一个是你伴侣的名字。然后它打印出你的首字母缩写。

操作 first[0] 创建一个由单个字符组成的字符串，该字符取自 first 的开头。操作 second[0] 对第二个名字做同样的处理。最后，将生成的单字符字符串与字符串字面量 "&" 连接，得到长度为 3 的字符串，即首字母缩写字符串。（参见图 4。）

![](img/750b92790cdabe8df976962ba8bc905d_74_2.png)

首字母缩写由每个名字的首字母组成。

![](img/750b92790cdabe8df976962ba8bc905d_74_3.png)

**图 4** 构建首字母缩写字符串

```
ch02/initials.py
1 ##
2 # This program prints a pair of initials.
3 #
4 #
```

```python
# Set the names of the couple.
first = "Rodolfo"
second = "Sally"
# Compute and display the initials.
initials = first[0] + "/" + second[0]
print(initials)
```

| 语句 | 结果 | 注释 |
| :--- | :--- | :--- |
| string = "Py"<br>string = string + "thon" | string 被设置为 "Python" | 当应用于字符串时，+ 表示连接。 |
| print("Please + "<br>" enter your name: ") | 打印<br>Please enter your name: | 使用连接来拆分不适合一行的字符串。 |
| team = str(49) + "ers" | team 被设置为 "49ers" | 因为 49 是整数，必须将其转换为字符串。 |
| greeting = "H & S"<br>n = len(greeting) | n 被设置为 5 | 每个空格算作一个字符。 |
| string = "Sally"<br>ch = string[1] | ch 被设置为 "a" | 请注意，初始位置为 0。 |
| last = string[len(string) - 1] | last 被设置为包含<br>string 中最后一个字符的字符串 | 最后一个字符的位置为<br>len(string) - 1。 |

### 2.4.5 字符串方法

在计算机编程中，对象是表示具有特定行为的值的软件实体。该值可以是简单的，例如字符串，也可以是复杂的，例如图形窗口或数据文件。您将在第 9 章中了解更多关于对象的内容。目前，您需要掌握处理字符串对象的少量表示法。

对象的行为通过其方法提供。方法（如同函数）是执行特定任务的一组编程指令。但与作为独立操作的函数不同，方法只能应用于为其定义的类型的对象。例如，您可以将 upper 方法应用于任何字符串，如下所示：

```python
name = "John Smith"
uppercaseName = name.upper() # Sets uppercaseName to "JOHN SMITH"
```

请注意，方法名跟在对象后面，点号（.）分隔对象和方法名。

还有一个名为 lower 的字符串方法，可生成字符串的小写版本：

```python
print(name.lower()) # Prints john smith
```

何时需要调用函数（例如 len(name)），何时需要调用方法（例如 name.lower()）有点任意。您只需记住或查阅即可。

与函数调用一样，方法调用可以有参数。例如，字符串方法 replace 会创建一个新字符串，其中给定子串的每个出现都被第二个字符串替换。以下是带有两个参数的该方法调用：
`name2 = name.replace("John", "Jane")` # Sets name2 to "Jane Smith"

请注意，没有任何方法调用会更改其被调用的字符串的内容。在调用 name.upper() 后，name 变量仍然保留 "John Smith"。方法调用返回大写版本。同样，replace 方法返回带有替换内容的新字符串，而不修改原始字符串。

表 8 列出了本节介绍的字符串方法。

| 方法 | 返回值 |
|---|---|
| s.lower() | 字符串 s 的小写版本。 |
| s.upper() | s 的大写版本。 |
| s.replace(old, new) | 字符串 s 的新版本，其中子串 old 的每个出现都被字符串 new 替换。 |

![](img/750b92790cdabe8df976962ba8bc905d_76_0.png)

- 18. 字符串 "Python Program" 的长度是多少？
- 19. 针对这个字符串变量，给出一个返回字符串 "gram" 的方法调用。
  title = "Python Program"
- 20. 使用字符串连接将自检 19 中的字符串变量 title 转换为 "Python Programming"。
- 21. 以下语句序列打印什么？
  string = "Harry"
  n = len(string)
  mystery = string[0] + string[n - 1]
  print(mystery)

立即练习 现在您可以尝试章末的这些练习：R2.7、R2.11、P2.15、P2.22。

## 专题 2.4 字符值

![](img/750b92790cdabe8df976962ba8bc905d_76_1.png)

字符在内部存储为整数值。给定字符使用的特定值基于一组标准代码。您可以在附录 A 中找到西欧语言中使用的字符的值。例如，如果您查找字符 "W" 的值，可以看到它实际上被编码为数字 72。

Python 提供了两个与字符编码相关的函数。ord 函数返回表示给定字符所用的数字。chr 函数返回给定代码关联的字符。例如，

```
print("The letter H has a code of", ord("H"))
print("Code 97 represents the character", chr(97))
```

产生以下输出
字母 H 的代码是 72
代码 97 表示字符 a





## 特别专题 2.5

## 转义序列

![](img/750b92790cdabe8df976962ba8bc905d_77_0.png)

要在字符串字面量中包含引号，请在其前加上反斜杠（\\），如下所示：

```
"He said \"Hello!\""
```

反斜杠不包含在字符串中。它表示后面的引号应作为字符串的一部分，而不是标记字符串的结束。序列 \" 称为转义序列。

要在字符串中包含反斜杠，请使用转义序列 \\\\，如下所示：

```
"C:\\\\Temp\\\\Secret.txt"
```

另一个常见的转义序列是 \\n，它表示换行符。打印换行符会导致显示器上开始新的一行。例如，语句

```
print("**\\n***\\n****")
```

打印字符

```
*
**
***
****
```

分三行显示。

## 计算机与社会 2.1 国际字母表与 Unicode

![](img/750b92790cdabe8df976962ba8bc905d_77_1.png)

英语字母表非常简单：大写和小写 a 到 z。其他欧洲语言有重音符号和特殊字符。例如，德语有变音元音（ä、ö、ü）、字符 ä、o、u 以及双字符 ß。这些不是可选的修饰；你不可能写一页德语文本而不使用这些字符几次。德语键盘有这些字符的键。

许多国家根本不使用罗马字母。俄语、希腊语、希伯来语、阿拉伯语和泰语字母（仅举几例）具有完全不同的形状。更复杂的是，希伯来语和阿拉伯语是从右到左阅读的字母表。这些字母表中的每一个都比英语字母表有更多的字符。

行为者。已知有超过 70,000 个表意文字。从 1988 年开始，硬件和软件制造商联盟开发了一种称为 Unicode 的统一编码方案，能够对世界上基本上所有书面语言的文本进行编码。今天，Unicode 定义了超过 100,000 个字符。甚至有计划为灭绝语言（如埃及象形文字）添加代码。

![](img/750b92790cdabe8df976962ba8bc905d_77_2.png)

德语键盘布局

![](img/750b92790cdabe8df976962ba8bc905d_77_3.png)

希伯来语、阿拉伯语和英语

汉语以及日语和韩语使用汉字。每个字符代表一个想法或事物。单词由一个或多个这些表意字符

![](img/750b92790cdabe8df976962ba8bc905d_77_4.png)

中文书写

## 2.5 输入与输出

大多数有趣的程序都会要求程序用户提供输入值，并生成取决于用户输入的输出。在以下部分中，你将看到如何读取用户输入以及如何控制程序生成的输出的外观。

### 2.5.1 用户输入

如果你要求程序用户提供输入而不是使用固定值，可以使你的程序更加灵活。例如，考虑第 2.4.4 节中的 initials.py 程序，它打印一对首字母。派生首字母的两个名称被指定为字面量值。如果程序用户将名称作为输入，该程序可以用于任何一对名称。

当程序请求用户输入时，它应首先打印一条消息，告诉用户预期哪种输入。这种消息称为 **提示**。在 Python 中，显示提示和读取键盘输入合并为一个操作。

> 使用 input 函数读取键盘输入。

input 函数在控制台窗口中显示字符串参数，并将光标放在同一行，紧跟在字符串后面。

注意冒号和光标之间的空格。这是一种常见做法，以便在视觉上将提示与输入分开。显示提示后，程序会等待直到用户输入一个名称。在用户提供输入后，

```
Enter your first name: Rodolfo
```

用户按下 Enter 键。然后字符序列从 input 函数作为字符串返回。在我们的示例中，我们将字符串存储在变量 first 中，以便以后使用。然后程序继续执行下一条语句。

initials.py 程序的以下版本已更改为从用户处获取两个名称。

### ch02/initials2.py

```
1 ##
2 # This program obtains two names from the user and prints a pair of initials.
3 #
4 #
5 # Obtain the two names from the user.
6 first = input("Enter your first name: ")
7 second = input("Enter your significant other's first name: ")
8 #
9 # Compute and display the initials.
10 initials = first[0] + "&" + second[0]
11 print(initials)
```

### 程序运行

```
Enter your first name: Rodolfo
Enter your significant other's first name: Sally
R&S
```

### 2.5.2 数值输入

input 函数只能从用户处获取一串文本。但是，如果我们需要获取数值呢？例如，考虑一个询问汽水容器价格和数量的程序。要计算总价，汽水容器的数量需要是整数值，每个容器的价格需要是浮点值。

要读取整数或浮点值，请使用 input 函数，然后使用 int 或 float 函数。

要读取整数值，首先使用 input 函数将数据作为字符串获取，然后使用 int 函数将其转换为整数。

```python
userInput = input("Please enter the number of bottles: ")
bottles = int(userInput)
```

在此示例中，userInput 是一个临时变量，用于存储整数值的字符串表示（参见图 5）。输入字符串转换为整数值并存储在 bottles 后，它就不再需要了。

要从用户处读取浮点值，使用相同的方法，只是输入字符串需要转换为 float。

```python
userInput = input("Enter price per bottle: ")
price = float(userInput)
```

![](img/750b92790cdabe8df976962ba8bc905d_79_0.png)

图 5 提取整数值

### 2.5.3 格式化输出

当你打印计算结果时，通常希望控制其外观。例如，当你打印美元和美分的金额时，通常希望将其四舍五入到两位有效数字。也就是说，你希望输出看起来像

价格（每升）：1.22

而不是

价格（每升）：1.215962441314554

以下命令显示带有两位小数的价格：

```python
print("%.2f" % price) # Prints 1.22
```

你也可以指定字段宽度（包括空格在内的字符总数），如下所示：

```python
print("%10.2f" % price)
```

### 语法 2.3 字符串格式运算符

```
formatString % (value1, value2, ..., value_n)
```

格式字符串可以包含一个或多个格式说明符和字面字符。

格式化单个值不需要括号。

```
print("Quantity: %d Total: %10.2f" % (quantity, total))
```

打印格式化字符串是常见的做法。

格式说明符

要格式化的值。每个值替换结果字符串中的一个格式说明符。

价格使用十个字符右对齐打印：六个空格后跟四个字符 1.22。

传递给 print 函数的参数

```
"%10.2f" % price
```

指定字符串的格式。结果是一个可以打印或存储在变量中的字符串。

使用字符串格式运算符来指定值的格式。

你之前学过，% 符号用于计算地板除法的余数，但这仅在运算符左右两边的值都是数字时才成立。如果左边的值是字符串，那么 % 符号就变成了字符串格式运算符。

构造 %10.2f 称为格式说明符：它描述了值应如何格式化。格式说明符末尾的字母 f 表示我们正在格式化浮点值。对整数值使用 d，对字符串使用 s；有关示例，请参见第 59 页的表 9。

格式字符串（字符串格式运算符左侧的字符串）可以包含一个或多个格式说明符和字面字符。任何不是格式说明符的字符都原样包含。例如，命令

```
"Price per liter: %10.2f" % price
```

生成字符串

> "价格（每升）：1.22"

你可以用单个字符串格式化操作格式化多个值，但必须将它们括在括号中并用逗号分隔。这是一个典型示例：

```
print("Quantity: %d Total: %10.2f" % (quantity, total))
```

宽度 10

![](img/750b92790cdabe8df976962ba8bc905d_80_0.png)

未指定字段宽度，因此未添加填充

小数点后两位数字



要格式化的值（在此例中为数量和总价）按列出的顺序使用。也就是说，第一个值基于第一个格式说明符（%d）进行格式化，第二个值（存储在 price 中）基于第二个格式说明符（%10.2f）进行格式化，以此类推。

当指定字段宽度时，值在给定的列数内右对齐。虽然这是用于以表格格式打印数值的常见布局，但不是用于字符串数据的样式。例如，以下语句

```python
title1 = "Quantity:"
title2 = "Price:"
print("%10s %10d" % (title1, 24))
print("%10s %10.2f" % (title2, 17.29))
```

会产生以下输出：

```
Quantity:      24
Price:        17.29
```

不过，如果标题左对齐，输出会更好看。要指定左对齐，请在字符串字段宽度前加上减号：

```python
print("%-10s %10d" % (title1, 24))
print("%-10s %10.2f" % (title2, 17.29))
```

结果要悦目得多：

```
Quantity: 24
Price:    17.29
```

我们的下一个示例程序将提示输入六罐装的价格和每罐的体积，然后打印出每盎司的价格。该程序运用了你刚才学到的关于读取输入和格式化输出的知识。

### ch02/volume2.py

```python
##
# This program prints the price per ounce for a six-pack of cans.
#
#
# Define constant for pack size.
CANS_PER_PACK = 6
#
# Obtain price per pack and can volume.
userInput = input("Please enter the price for a six-pack: ")
packPrice = float(userInput)
#
userInput = input("Please enter the volume for each can (in ounces): ")
canVolume = float(userInput)
#
# Compute pack volume.
packVolume = canVolume * CANS_PER_PACK
#
# Compute and print price per ounce.
pricePerOunce = packPrice / packVolume
print("Price per ounce: %6.2f" % pricePerOunce)
```

### 程序运行

```
Please enter the price for a six-pack: 2.95
Please enter the volume for each can (in ounces): 12
Price per ounce:   0.04
```

## 表 2 格式说明符示例

| 格式字符串 | 示例输出 | 注释 |
|---|---|---|
| "%d" | 24 | 与整数一起使用 d。 |
| "%5d" |   24 | 添加空格，使字段宽度为 5。 |
| "%05d" | 00024 | 如果在字段宽度前加 0，则添加零而不是空格。 |
| "Quantity:%5d" | Quantity:   24 | 格式字符串中但格式说明符之外的字符会出现在输出中。 |
| "%f" | 1.21997 | 与浮点数一起使用 f。 |
| "%.2f" | 1.22 | 打印小数点后两位数字。 |
| "%7.2f" |   1.22 | 添加空格，使字段宽度为 7。 |
| "%s" | Hello | 与字符串一起使用 s。 |
| "%d %.2f" | 24   1.22 | 可以一次格式化多个值。 |
| "%9s" |   Hello | 字符串默认右对齐。 |
| "%-9s" | Hello     | 使用负字段宽度实现左对齐。 |
| "%%" | 24 % | 要在输出中添加百分号，使用 %%。 |

- 22. 编写语句以提示并读取用户的年龄。
- 23. 以下语句序列有什么问题？
  - userInput = input("Please enter the unit price: ")
  - unitPrice = int(userInput)
- 24. 以下语句序列有什么问题？
  - userInput = input("Please enter the number of cans")
  - cans = int(userInput)
- 25. 以下语句序列的输出是什么？
  - volume = 10
  - print("The volume is %5d" % volume)
- 26. 使用字符串格式运算符，打印变量 bottles 和 cans 的值，使输出如下所示：
  - Bottles: 8
  - Cans: 24
  - 右侧的数字应对齐。（你可以假设数字是整数且最多有 8 位。）

**练习** 现在你可以尝试本章末尾的这些练习：R2.10、P2.6、P2.7。

## 编程提示 2.4

### 不要等待转换

从输入获取数值时，应在输入操作后立即将字符串表示形式转换为相应的数值。

获取字符串并将其保存在临时变量中，然后由下一语句将其转换为数字。不要保存字符串表示形式并在每次需要用于计算时将其转换为数值：

```python
unitPrice = input("Enter the unit price: ")
price = float(unitPrice)  # Bad style
price = 12 * float(unitPrice)  # Bad style
```

多次重复相同的计算是不良风格。而且如果你等待，可能会忘记执行转换。

相反，应立即将字符串输入转换为数字：

```python
unitPriceInput = input("Enter the unit price: ")
unitPrice = float(unitPriceInput)  # Do this immediately after reading the input
price1 = unitPrice
price2 = 12 * unitPrice
```

或者，更好的做法是，将 input 和 float 的调用合并到一条语句中：

```python
unitPrice = float(input("Enter the unit price: "))
```

input 函数返回的字符串直接传递给 float 函数，而不保存在变量中。

## 操作指南 2.1

### 编写简单程序

本方法将向你展示如何将问题描述转换为伪代码，并最终转换为 Python 程序。

**Python 语句** 编写一个模拟自动售货机的程序。顾客选择要购买的商品并向自动售货机投入钞票。售货机发出购买的商品并找零。假设所有商品价格都是 25 美分的倍数，且机器以美元硬币和 25 美分硬币找零。你的任务是计算应返回每种硬币的数量。

### 步骤 1

理解问题：输入是什么？期望的输出是什么？

- 在此问题中，有两个输入：
  - 顾客投入的钞票面额
  - 购买商品的价格

![](img/750b92790cdabe8df976962ba8bc905d_83_0.png)

自动售货机接受钞票并以硬币找零。

有两个期望的输出：

- 机器返回的美元硬币数量
- 机器返回的 25 美分硬币数量

### 步骤 2 手动计算示例

这是一个非常重要的步骤。如果你无法手动计算出几个解，那么不太可能编写出能自动化计算的程序。

假设顾客购买了一件售价 2.25 美元的商品，并投入了一张 5 美元的钞票。顾客应得 2.75 美元的找零，即两美元和三个 25 美分硬币。

这对你来说很容易看出，但 Python 程序如何得出相同结论呢？关键是以便士而非美元进行计算。应找给顾客的零钱是 275 便士。除以 100 得到 2，即美元数量。将余数（75）除以 25 得到 3，即 25 美分硬币数量。

### 步骤 3 编写计算答案的伪代码

在上一步中，你解决了问题的一个特定实例。现在你需要提出一种通用方法。

给定任意商品价格和付款，如何计算应找的硬币？首先，以便士计算应找的零钱：

```
change due = 100 * bill value - item price in pennies
```

要得到美元，除以 100 并丢弃小数部分：

```
dollar coins = change due divided by 100 (without the fractional part)
```

如果你愿意，可以使用 Python 的地板除符号。

```
dollar coins = change due // 100
```

但你不必这样做。伪代码的目的是以人类可读的形式描述计算，而不是使用特定编程语言的语法。

剩余的应找零钱可以用两种方式计算。如果你知道可以计算地板除的余数（在 Python 中，使用取模运算符），你可以简单地计算

```
change due = remainder of dividing change due by 100
```

或者，从应找零钱中减去美元硬币的便士价值：

```
change due = change due - 100 x dollar coins
```

要得到应找的 25 美分硬币，除以 25：

```
quarters = change due // 25
```

### 步骤 4 声明所需的变量和常量，并决定它们持有的值的类型。

在此，我们有五个变量：

- billValue
- itemPrice
- changeDue
- dollarCoins
- quarters

我们是否应该引入常量，将 100 和 25 解释为 PENNIES_PER_DOLLAR 和 PENNIES_PER_QUARTER？这样做将使将程序转换到国际市场更加容易，因此我们将采取这一步骤。

因为我们使用地板除和取模运算符，所以希望所有值都是整数。





## 步骤 5

将伪代码转换为 Python 语句。

如果你在伪代码方面做得足够仔细，这一步应该很容易。当然，你需要知道如何在 Python 中表达数学运算（例如整除和取模）。

```
changeDue = PENNIES_PER_DOLLAR * billValue - itemPrice
dollarCoins = changeDue // PENNIES_PER_DOLLAR
changeDue = changeDue % PENNIES_PER_DOLLAR
quarters = changeDue // PENNIES_PER_QUARTER
```

## 步骤 6

提供输入和输出。

在开始计算之前，我们提示用户输入钞票面值和物品价格：

```
userInput = input("Enter bill value (1 = $1 bill, 5 = $5 bill, etc.): ")
billValue = int(userInput)
userInput = input("Enter item price in pennies: ")
itemPrice = int(userInput)
```

计算完成后，我们显示结果。为了额外加分，我们格式化输出字符串，以确保输出行整齐对齐：

```
print("Dollar coins: %6d" % dollarCoins)
print("Quarters:     %6d" % quarters)
```

## 步骤 7

提供 Python 程序。

你的计算需要放入一个程序中。为程序找一个描述计算目的的名称。在我们的示例中，我们将选择名称 vending。

在程序中，你需要声明常量和变量（步骤 4），执行计算（步骤 5），并提供输入和输出（步骤 6）。显然，你会希望先获取输入，然后进行计算，最后显示输出。在程序开头定义常量，并在需要之前定义每个变量。

以下是完整程序：

# ch02/vending.py

```
1 ##
2 # This program simulates a vending machine that gives change.
3 #
4
5 # Define constants.
6 PENNIES_PER_DOLLAR = 100
7 PENNIES_PER_QUARTER = 25
8
9 # Obtain input from user.
10 userInput = input("Enter bill value (1 = $1 bill, 5 = $5 bill, etc.): ")
11 billValue = int(userInput)
12 userInput = input("Enter item price in pennies: ")
13 itemPrice = int(userInput)
14
15 # Compute change due.
16 changeDue = PENNIES_PER_DOLLAR * billValue - itemPrice
17 dollarCoins = changeDue // PENNIES_PER_DOLLAR
18 changeDue = changeDue % PENNIES_PER_DOLLAR
19 quarters = changeDue // PENNIES_PER_QUARTER
20
21 # Print change due.
22 print("Dollar coins: %6d" % dollarCoins)
23 print("Quarters:     %6d" % quarters)
```

```
Enter bill value (1 = $1 bill, 5 = $5 bill, etc.): 5
Enter item price in pennies: 225
Dollar coins: 2
Quarters: 3
```

## 例题 2.2 计算邮票成本

![](img/750b92790cdabe8df976962ba8bc905d_86_0.png)

### 问题陈述

模拟邮票自动售货机。顾客将美元钞票投入售货机，然后按下“购买”按钮。售货机会给出顾客付费所能购买的尽可能多的第一类邮票，并以一分（一美分）邮票找零。撰写本书时，一枚第一类邮票的价格为 44 美分。

### 步骤 1

理解问题：输入是什么？所需的输出是什么？
在这个问题中，有一个输入：
- 顾客投入的金额
有两个所需输出：
- 机器返回的第一类邮票数量
- 机器返回的一分邮票数量

### 步骤 2

手动计算示例。
假设一枚第一类邮票的价格为 44 美分，顾客投入了 1.00 美元。这足以购买两枚邮票（88 美分），但不足以购买三枚邮票（1.32 美元）。因此，机器返回两枚第一类邮票和 12 枚一分邮票。

### 步骤 3

编写计算答案的伪代码。
给定一笔金额和一枚第一类邮票的价格，如何计算用这笔钱可以购买多少枚第一类邮票？显然，答案与商有关

![](img/750b92790cdabe8df976962ba8bc905d_86_1.png)

例如，假设顾客支付了 1.00 美元。使用口袋计算器计算商：$1.00/$0.44 = 2.27。
如何从 2.27 得到“2 枚邮票”？它是去掉小数部分的商。在 Python 中，如果两个参数都是整数，这很容易计算。因此，让我们将计算切换到以便士为单位。那么我们有
第一类邮票数量 = 100 / 44（不取余数）
如果用户输入两美元呢？那么分子变为 200。如果邮票价格上涨呢？一个更通用的公式是
第一类邮票数量 = 100 × 美元 / 第一类邮票价格（美分）（不取余数）
找零呢？这里有一种计算方法。当顾客获得邮票时，找零是顾客支付金额减去所购买邮票的价值。在我们的示例中，找零是 12 美分——100 与 2 · 44 之间的差额。以下是通用公式：
找零 = 100 × 美元 – 第一类邮票数量 × 第一类邮票价格

### 步骤 4

定义所需的变量和常量，并决定它们持有什么类型的值。

在这里，我们有三个变量：
- dollars
- firstClassStamps
- change

有一个常量，FIRST_CLASS_STAMP_PRICE。

变量 dollars 和常量 FIRST_CLASS_STAMP_PRICE 必须是整数，因为 firstClassStamps 的计算使用整除。其余变量也是整数，用于计算第一类邮票和一分邮票的数量。

### 步骤 5

将伪代码转换为 Python 语句。

我们的计算取决于用户提供的美元数量。将数学转换为 Python 会产生以下语句：

```
firstClassStamps = 100 * dollars // FIRST_CLASS_STAMP_PRICE
change = 100 * dollars - firstClassStamps * FIRST_CLASS_STAMP_PRICE
```

### 步骤 6

提供输入和输出。

在开始计算之前，我们提示用户输入美元数量并获取值：

```
dollarStr = input("Enter number of dollars: ")
dollars = int(dollarStr)
```

计算完成后，我们显示结果。

```
print("First class stamps: %d" % firstClassStamps)
print("Penny stamps: %d" % change)
```

### 步骤 7

编写 Python 程序。

以下是完整程序：

```
ch02/stamps.py

##
# This program simulates a stamp machine that receives dollar bills and
# dispenses first class and penny stamps.
#
# Define the price of a stamp in pennies.
FIRST_CLASS_STAMP_PRICE = 44

# Obtain the number of dollars.
dollarStr = input("Enter number of dollars: ")
dollars = int(dollarStr)

# Compute and print the number of stamps to dispense.
firstClassStamps = 100 * dollars // FIRST_CLASS_STAMP_PRICE
change = 100 * dollars - firstClassStamps * FIRST_CLASS_STAMP_PRICE
print("First class stamps: %d" % firstClassStamps)
print("Penny stamps: %d" % change)
```

### 程序运行

```
Enter number of dollars: 4
First class stamps: 9
Penny stamps: 4
```

## 计算机与社会 2.2 奔腾浮点错误

![](img/750b92790cdabe8df976962ba8bc905d_88_0.png)

1994 年，英特尔公司发布了当时其最强大的处理器，奔腾。与之前几代处理器不同，它拥有一个非常快速的浮点单元。英特尔的目标是积极与高端处理器制造商竞争，这些制造商面向工程工作站。奔腾取得了巨大的商业成功。

1994 年夏天，弗吉尼亚州林奇堡学院的托马斯·奈斯利博士进行了一系列大规模计算，以分析某些素数序列的倒数之和。结果并不总是符合他的理论预测，即使他考虑了不可避免的舍入误差之后也是如此。随后，奈斯利博士注意到，同一个程序在运行于较慢的 486 处理器（奔腾在英特尔产品线中的前身）时，确实能产生正确的结果。这个故事并没有发生。浮点计算的标准行为已由电气和电子工程师学会（IEEE）标准化，英特尔声称在 486 和奔腾处理器中都遵循 IEEE 标准。经过进一步检查，奈斯利博士发现，确实存在一组非常小的数字，两个数字的乘积在这两个处理器上的计算结果不同。例如，

4,195,835 - ((4,195,835/3,145,727) x 3,145,727)

在数学上等于 0，并且在 486 处理器上确实计算结果为 0。在他的奔腾处理器上，结果是 256。结果发现，英特尔在其测试中独立发现了该错误，并已开始生产修复该错误的芯片。该错误是由于一个用于加速处理器浮点乘法算法的表格中的错误引起的。英特尔确定该问题极为罕见。他们声称，在正常使用下，典型消费者每 27,000 年才会注意到该问题一次。不幸的是，对英特尔来说，奈斯利博士并非典型用户。

现在英特尔面临着一个真正的问题。它估计，更换迄今为止售出的所有奔腾处理器将花费大量资金。英特尔对该芯片的订单已经超过了其生产能力，而不得不将稀缺芯片作为免费更换品发放，而不是出售，这在实际操作上令人恼火。英特尔管理层决定召回并仅向那些能够证明其工作需要数学计算绝对精度的客户更换奔腾处理器。自然而然，这并未得到数十万支付了 700 美元或更多零售价购买奔腾芯片、且不愿每天都担心某天自己的所得税申报程序可能会产生错误结果的客户的欢迎。

最终，英特尔屈服于公众压力，更换了所有有缺陷的芯片，成本约为 4.75 亿美元。

![](img/750b92790cdabe8df976962ba8bc905d_88_1.png)

此图显示了一组数字，原始奔腾处理器在计算这些数字的商时得出了错误结果。

## 2.6 图形：简单绘图

有时，您可能希望在程序中包含简单的图形，例如图表、图形或图表。虽然 Python 库提供了用于创建完整图形应用程序的模块，但这超出了本书的范围。

为了帮助您创建简单的图形，我们随书附带了一个图形模块，它是 Python 更复杂库模块的简化版本。该模块的代码和使用说明可随本书源代码在我们的配套网站上获取。在以下部分中，您将了解有关此模块的所有内容，以及如何使用它来创建由基本几何形状和文本组成的简单图形。

![](img/750b92790cdabe8df976962ba8bc905d_88_2.png)

您可以使用线条、矩形和圆形来创建简单的图形。





### 2.6.1 创建窗口

图形应用程序在桌面上的一个矩形区域和标题栏窗口中显示信息，如图 6 所示。在图形模块中，此窗口称为图形窗口。

要使用图形模块创建图形应用程序，请执行以下操作：

- 1. 导入 GraphicsWindow 类：

```python
from graphics import GraphicsWindow
```

如第 9 章所示，类定义其对象的行为。我们将创建 GraphicsWindow 类的单个对象，并在其上调用方法。

- 2. 创建图形窗口：

```python
win = GraphicsWindow()
```

新窗口将自动显示在桌面上，并包含一个宽 400 像素、高 400 像素的画布。要创建具有特定大小画布的图形窗口，可以将画布的宽度和高度作为参数指定：

```python
win = GraphicsWindow(500, 500)
```

创建图形窗口时，将返回表示窗口的对象，并且必须将其存储在变量中，因为它将在后续步骤中需要。表 10 显示了可与 GraphicsWindow 对象一起使用的几种方法。

| 方法 | 描述 |
| :--- | :--- |
| `w = GraphicsWindow()`<br>`w = GraphicsWindow(width, height)` | 创建一个带有空画布的新图形窗口。除非指定了其他大小，否则画布大小为 400 x 400。 |
| `w.canvas()` | 返回表示图形窗口中包含的画布的对象。 |
| `w.wait()` | 保持图形窗口打开，并等待用户单击“关闭”按钮。 |

图形窗口用于创建图形绘图。

- 3. 访问图形窗口中包含的画布：

```python
canvas = win.canvas()
```

要创建绘图，您在画布上绘制几何图形，就像艺术家创作绘画一样。当您创建 GraphicsWindow 对象时，会自动创建 GraphicsCanvas 类的一个对象。canvas 方法使您可以访问表示该画布的对象。它将在下一步中使用。

几何图形和文本在图形窗口中包含的画布上绘制。

![图 6 图形窗口](img/750b92790cdabe8df976962ba8bc905d_89_0.png)

- 4. 创建您的绘图。

几何图形和文本使用 GraphicsCanvas 类中定义的方法在画布上绘制。这些方法将在以下部分中描述。目前，我们将绘制一个矩形：

```python
canvas.drawRect(15, 10, 20, 30)
```

- 5. 等待用户关闭图形窗口：

```python
win.wait()
```

在画布上绘制场景后，程序必须停止或暂停，等待用户关闭窗口（通过单击关闭按钮）。如果没有此语句，程序将立即终止，图形窗口将消失，您将没有时间看到您的绘图。

下面的简单程序生成图 6 所示的图形窗口。

```python
ch02/window.py

1 ##
2 # This program creates a graphics window with a rectangle. It provides the
3 # template used with all of the graphical programs used in the book.
4 #
5 #
6 #
7 from graphics import GraphicsWindow
8 # Create the window and access the canvas.
9 win = GraphicsWindow()
10 canvas = win.canvas()
11 # Draw on the canvas.
12 canvas.drawRect(5, 10, 20, 30)
13 #
14 # Wait for the user to close the window.
15 win.wait()
```

## 2.6.2 线条和多边形

> 画布具有绘制线条、矩形和其他形状的方法。

要在画布上绘制形状，请调用为画布定义的“draw”方法之一。调用 `canvas.drawLine(x1, y1, x2, y2)` 在画布上绘制点 (x1, y1) 和 (x2, y2) 之间的线条。调用 `canvas.drawRect(x, y, width, height)` 绘制一个矩形，其左上角位于 (x, y)，并具有给定的宽度和高度。

几何图形和文本通过在二维离散笛卡尔坐标系中指定点来在画布上绘制。但是，该坐标系与数学中使用的坐标系不同。原点 (0, 0) 位于画布的左上角，y 坐标向下增长。画布上的点对应于屏幕上的像素。因此，画布和几何图形的实际大小取决于屏幕的分辨率。

![](img/750b92790cdabe8df976962ba8bc905d_91_0.png)

以下是绘制图 7 所示条形图的简单程序的代码。

![](img/750b92790cdabe8df976962ba8bc905d_91_1.png)

**图 7** 绘制条形图

```python
ch02/barchart1.py

1 ##
2 # This program draws three rectangles on a canvas.
3 #
4 #
5 from graphics import GraphicsWindow
6 #
7 # Create the window and access the canvas.
8 win = GraphicsWindow(400, 200)
9 canvas = win.canvas()
10 #
11 # Draw on the canvas.
12 canvas.drawRect(0, 10, 200, 10)
13 canvas.drawRect(0, 30, 300, 10)
14 canvas.drawRect(0, 50, 100, 10)
15 #
16 # Wait for the user to close the window.
17 win.wait()
```

## 2.6.3 填充形状和颜色

画布存储用于绘制形状和文本的当前绘图参数。

画布存储用于绘制形状和文本的绘图参数（当前颜色、字体、线宽等）。当您开始在画布上绘制时，所有形状都使用黑色笔绘制。

要更改笔颜色，请使用以下方法调用之一，

```python
canvas.setOutline(red, green, blue)
canvas.setOutline(colorName)
```

颜色可以按名称或按其红、绿、蓝分量指定。

方法参数可以是 0 到 255 之间的整数值，用于指定颜色值，也可以是表 11 中描述颜色的字符串之一。

例如，要绘制红色矩形，请调用

```python
canvas.setOutline(255, 0, 0)
canvas.drawRect(10, 20, 100, 50)
```

或

```python
canvas.setOutline("red")
canvas.drawRect(10, 20, 100, 50)
```

几何图形可以以三种样式之一绘制——描边、填充或描边并填充。

![](img/750b92790cdabe8df976962ba8bc905d_92_0.png)

用于绘制特定形状的样式取决于画布中设置的当前填充颜色和描边颜色。如果您使用默认设置（不更改填充颜色或描边颜色），形状将以黑色描边，且没有填充颜色。

要设置填充颜色，请使用以下方法调用之一

```python
canvas.setFill(red, green, blue)
canvas.setFill(colorName)
```

以下语句

```python
canvas.setOutline("black")
canvas.setFill(0, 255, 0)
canvas.drawRect(10, 20, 100, 50)
```

![](img/750b92790cdabe8df976962ba8bc905d_92_1.png)

绘制一个黑色描边、绿色填充的矩形。

| 颜色名称 | 颜色名称 | 颜色名称 | 颜色名称 |
|------------|------------|------------|------------|
| "black" | "magenta" | "maroon" | "pink" |
| "blue" | "yellow" | "dark blue" | "orange" |
| "red" | "white" | "dark red" | "sea green" |
| "green" | "gray" | "dark green" | "light gray" |
| "cyan" | "gold" | "dark cyan" | "tan" |

| 方法 | 描述 |
| :--- | :--- |
| c.setColor(name)<br>c.setColor(red, green, blue) | 将填充颜色和描边颜色都设置为相同的颜色。可以按颜色名称或按红、绿、蓝分量值设置颜色。 |
| c.setFill()<br>c.setFill(name)<br>c.setFill(red, green, blue) | 设置用于填充几何形状的颜色。如果未给出参数，则清除填充颜色。 |
| c.setOutline()<br>c.setOutline(name)<br>c.setOutline(red, green, blue) | 设置用于绘制线条和文本的颜色。如果未给出参数，则清除描边颜色。 |

要在没有描边的情况下填充，请调用不带参数的 setOutline 方法：

```python
canvas.setOutline() # Clears the outline color
```

您也可以通过调用不带参数的 setFill 方法来清除填充颜色。如果您设置了填充颜色以绘制填充形状，但随后想要绘制未填充的形状，则需要这样做。

最后，您可以使用 setColor 方法将填充颜色和描边颜色都设置为相同的颜色。例如，调用

```python
canvas.setColor("red")
```

将填充颜色和描边颜色都设置为红色。

以下程序是 barchart1.py 程序的一个修改版本，用于创建三个填充矩形，如图 8 所示。

![图 8 绘制带彩色条的条形图](img/750b92790cdabe8df976962ba8bc905d_93_0.png)

### 图 8 绘制带彩色条的条形图

### ch02/barchart2.py

```python
1 ##
2 # This program draws three colored rectangles on a canvas.
3 #
4 #
5 from graphics import GraphicsWindow
6
7 # Create the window and access the canvas.
8 win = GraphicsWindow(400, 200)
9 canvas = win.canvas()
10
11 # Draw on the canvas.
12 canvas.setColor("red")
13 canvas.drawRect(0, 10, 200, 10)
```


canvas.setColor("green")
canvas.drawRect(0, 30, 300, 10)
canvas.drawRect(0, 40, 300, 10)
canvas.setColor("blue")
canvas.drawRect(0, 50, 100, 10)
canvas.drawRect(0, 60, 100, 10)
# Wait for the user to close the window.
win.wait()

## 2.6.4 椭圆、圆和文本

既然你已经学会了如何绘制线条和矩形，现在让我们转向其他图形元素。

要绘制椭圆，你需要指定其边界框（参见图9），其方式与指定矩形相同，即通过左上角的x和y坐标以及框的宽度和高度。要绘制椭圆，请使用方法调用

```
canvas.drawOval(x, y, width, height)
```

与矩形一样，椭圆的绘制方式（填充、描边或两者兼有）取决于当前的绘图上下文。要绘制圆形，请将宽度和高度设置为相同的值：

```
canvas.drawOval(x, y, diameter, diameter)
```

请注意，(x, y)是边界框的左上角，而不是圆的中心。

![](img/750b92790cdabe8df976962ba8bc905d_94_0.png)

图9 椭圆及其边界框

你通常希望在绘图中放置文本，例如，为某些部分添加标签。使用canvas方法drawText在画布上的任何位置绘制字符串。你必须指定字符串以及边界框左上角的x和y坐标（“锚点”——参见图10）。例如

```
canvas.drawText(50, 100, "Message")
```

![](img/750b92790cdabe8df976962ba8bc905d_94_1.png)

图10 边界框和锚点

| 方法 | 结果 | 备注 |
| :--- | :--- | :--- |
| c.drawLine(x1, y1, x2, y2) | | (x1, y1) 和 (x2, y2) 是端点。 |
| c.drawRect(x, y, width, height) | | (x, y) 是左上角。 |
| c.drawOval(x, y, width, height) | | (x, y) 是边界椭圆的框的左上角。要绘制圆形，请对宽度和高度使用相同的值。 |
| c.drawText(x, y, text) | Message | (x, y) 是锚点。 |

表13提供了可用于画布的绘图方法列表。

![](img/750b92790cdabe8df976962ba8bc905d_95_0.png)

- 27. 如何修改第2.6.2节中的程序以绘制两个正方形？
- 28. 如果在第2.6.2节的程序中调用drawOval而不是drawRect，会发生什么？
- 29. 给出绘制中心为(100, 100)、半径为25的圆的指令。
- 30. 给出通过绘制两条线段来绘制字母"v"的指令。
- 31. 给出绘制由字母"w"组成的字符串的指令。
- 32. 如何在红色背景上绘制一个黄色正方形？

实践一下。现在你可以尝试本章末尾的这些练习：P2.23、P2.24、P2.25。

## HOW TO 2.2 绘制图形

假设你想编写一个程序来显示汽车、外星人、图表或任何其他可由矩形、线条和椭圆组成的图形图像。这些说明为你提供了将绘图分解为部分并实现生成该绘图的程序的逐步过程。

## 问题陈述 创建一个绘制国旗的程序。

## 步骤1 确定绘图所需的形状。

你可以使用以下形状：

- 正方形和矩形
- 圆和椭圆
- 线条

这些形状的轮廓可以用任何颜色绘制，你可以用任何颜色填充这些形状的内部。你还可以使用文本为绘图的各个部分添加标签。

某些国旗设计由三个等宽的不同颜色区域并排组成，如下面所示的意大利国旗。

你可以使用三个矩形来绘制这样的旗帜。但是，如果中间的矩形是白色的，例如意大利国旗（绿色、白色、红色），那么在中间部分的顶部和底部绘制一条线会更简单且效果更好：

![](img/750b92790cdabe8df976962ba8bc905d_96_0.png)

![](img/750b92790cdabe8df976962ba8bc905d_96_1.png)

## 步骤2 找到形状的坐标。

你现在需要找到几何形状的确切位置。

- 对于矩形，你需要左上角的x和y位置、宽度和高度。
- 对于椭圆，你需要边界矩形的左上角、宽度和高度。
- 对于线条，你需要起点和终点的x和y位置。
- 对于文本，你需要锚点的x和y位置。

窗口的常用尺寸是300乘300像素。你可能不希望旗帜紧贴顶部，因此旗帜的左上角或许应位于点(100, 100)。许多旗帜，例如意大利国旗，的宽高比为3:2。（你通常可以通过在几个世界旗帜网站上进行一些互联网研究来找到特定旗帜的精确比例。）例如，如果你将旗帜宽度设为90像素，那么高度应为60像素。（为什么不将其设为100像素宽？那么高度将是100 * 2 / 3 = 67，这似乎更别扭）

现在你可以计算形状所有重要点的坐标：

![](img/750b92790cdabe8df976962ba8bc905d_96_2.png)

## 步骤3 编写Python语句来绘制形状。

在我们的示例中，有两个矩形和两条线条：

```
canvas.setColor("green")
canvas.drawRect(100, 100, 30, 60)
canvas.setColor("red")
canvas.drawRect(160, 100, 30, 60)
```

```
canvas.setColor("black")
canvas.drawLine(130, 100, 160, 100)
canvas.drawLine(130, 160, 160, 160)
```

如果你更有雄心，则可以用几个变量来表示坐标。在旗帜的例子中，我们任意选择了左上角和宽度。所有其他坐标都源于这些选择。如果你决定采用这种雄心勃勃的方法，那么矩形和线条的确定方式如下：

```
canvas.drawRect(xLeft, yTop, width / 3, width * 2 / 3)
...
canvas.drawRect(xLeft + 2 * width / 3, yTop, width / 3, width * 2 / 3)
...
canvas.drawLine(xLeft + width / 3, yTop, xLeft + width * 2 / 3, yTop)
canvas.drawLine(xLeft + width / 3, yTop + width * 2 / 3,
xLeft + width * 2 / 3, yTop + width * 2 / 3)
```

## 步骤4 编写创建图形窗口并将绘图指令放在模板适当位置的程序。

```
win = GraphicsWindow("The Italian Flag", 300, 300)
canvas = win.canvas()
```

## 绘图指令

```
win.wait()
```

绘制旗帜的完整程序如下所示。

## ch02/italianflag.py

```
##
# This program draws an Italian flag using the graphics module.
#
from graphics import GraphicsWindow

win = GraphicsWindow(300, 300)
canvas = win.canvas()

# Define variables with the upper-left position and the size.
xLeft = 10
yTop = 10
width = 90

# Draw the flag.
canvas.setColor("green")
canvas.drawRect(xLeft, yTop, width / 3, width * 2 / 3)
canvas.setColor("red")
canvas.drawRect(xLeft + 2 * width / 3, yTop, width / 3, width * 2 / 3)
canvas.setColor("black")
canvas.drawLine(xLeft + width / 3, yTop, xLeft + 2 * width / 3, yTop)
canvas.drawLine(xLeft + width / 3, yTop + width * 2 / 3,
xLeft + width * 2 / 3, yTop + width * 2 / 3)

# Wait for the user to close the window.
win.wait()
```

## 声明具有适当名称和类型的变量。

![](img/750b92790cdabe8df976962ba8bc905d_98_0.png)

- 变量是带有名称的存储位置。
- 赋值语句将值存储在变量中。
- 变量在首次赋值时创建。
- 向现有变量赋值会替换先前存储的值。
- 赋值运算符=不表示数学相等。
- 值的数据类型指定值在计算机中如何存储以及可以对值执行哪些操作。
- 整数是没有小数部分的整数。
- 浮点数包含小数部分。
- 按照惯例，变量名应以小写字母开头。
- 对程序中应保持不变的值使用常量。
- 使用注释为阅读代码的人添加解释。解释器会忽略注释。

![](img/750b92790cdabe8df976962ba8bc905d_98_1.png)

![](img/750b92790cdabe8df976962ba8bc905d_98_2.png)

## 在Python中编写算术表达式。

![](img/750b92790cdabe8df976962ba8bc905d_98_3.png)

- 在算术表达式中混合使用整数和浮点值会产生浮点值。
- /运算符计算向下取整除法，丢弃余数。
- %运算符计算向下取整除法的余数。
- 函数可以返回一个值，该值可以像字面量值一样使用。
- Python有一个标准库，为你的代码提供函数和数据类型。
- 库模块必须在程序中导入后才能使用。

## 开发算法时进行手动计算。

- 为典型情况选择具体值以用于手动计算。

## 编写处理字符串的程序。

![](img/750b92790cdabe8df976962ba8bc905d_98_4.png)

![](img/750b92790cdabe8df976962ba8bc905d_98_5.png)

- 字符串是字符序列。
- 字符串字面量表示特定字符串。
- len函数返回字符串中的字符数。
- 使用+运算符连接字符串；即，将它们组合在一起以产生更长的字符串。
- 可以使用*运算符重复字符串。
- int和float函数将包含数字的字符串转换为数值。
- 字符串位置从0开始计数。

![](img/750b92790cdabe8df976962ba8bc905d_98_6.png)




## 编写读取用户输入并打印格式化输出的程序。

- 使用 input 函数读取键盘输入。
- 要读取整数或浮点数值，请使用 input 函数，后跟 int 或 float 函数。
- 使用字符串格式化运算符指定值的格式化方式。

## 制作简单的图形绘图。

![](img/750b92790cdabe8df976962ba8bc905d_99_0.png)

- 图形窗口用于创建图形绘图。
- 几何图形和文本绘制在包含在图形窗口中的画布上。
- 画布具有绘制线条、矩形和其他形状的方法。
- 画布存储用于绘制形状和文本的当前绘图参数。
- 颜色可以通过名称或其红、绿、蓝分量来指定。

## 复习问题

**R2.1** 执行以下语句序列后，mystery 的值是多少？

```
mystery = 1
mystery = 1 - 2 * mystery
mystery = mystery + 1
```

**R2.2** 执行以下语句序列后，mystery 的值是多少？

```
mystery = 1
mystery = mystery + 1
mystery = 1 - 2 * mystery
```

**R2.3** 将以下数学表达式编写为 Python 代码。

```
s = s0 + v0t + 1/2 at^2

G = 4pi^2 a^3 / p^2(m1 + m2)

FV = PV * (1 + INT/100)^YRS

c = sqrt(a^2 + b^2 - 2ab cos gamma)
```

**R2.4** 将以下 Python 表达式写成数学符号。

- a. dm = m * (sqrt(1 + v / c) / sqrt(1 - v / c) - 1)
- b. volume = pi * r ** r * h
- c. volume = 4 * pi * r ** 3 / 3
- d. z = sqrt(x * x + y * y)

**R2.5** 以下表达式的值是多少？每行假设

```
x = 2.5
y = -1.5
m = 18
n = 4
```

- a. x + n * y - (x + n) * y
- b. m / n + m % n
- c. 5 * x / n - 5
- d. 1 - (1 - (1 - (1 - (1 - n))))
- e. sqrt(sqrt(n))

**R2.6** 以下表达式的值是多少？假设 n 为 17，m 为 18？

- a. n / 10 + n % 10
- b. n % 2 + m % 2
- c. (m + n) / 2
- d. (m + n) / 2.0
- e. int(0.5 * (m + n))
- f. int(round(0.5 * (m + n)))

**R2.7** 以下表达式的值是多少？每行假设

```
s = "Hello"
t = "World"
```

- a. len(s) + len(t)
- b. s[1] + s[2]
- c. s[len(s) / 2]
- d. s + t
- e. t + s
- f. s * 2

**R2.8** 在以下程序中找出至少三个编译时错误。

```
int x = 2
print(x, squared is, x * x)
cubed = x ** 3
```

**R2.9** 在以下程序中找出两个运行时错误。

```
from math import sqrt
x = 2
y = 4
print("The product of ", x, "and", y, "is", x + y)
print("The root of their difference is ", sqrt(x - y))
```

**R2.10** 考虑以下代码片段。

```
purchase = 19.93
payment = 20.00
change = payment - purchase
print(change)
```

该代码片段将找零打印为 0.0700000000000028。请解释原因。提出改进代码的建议，以免用户感到困惑。

**R2.11** 解释 2、2.0、"2", '2' 和 "2.0" 之间的区别。

**R2.12** 解释以下每个程序片段计算的内容。

- a.
  ```
  x = 2
  y = x + x
  s = x
  ```
- b.
  ```
  s = "2"
  t = s + s
  ```

**R2.13** 编写一个程序的伪代码，该程序读取一个单词，然后打印第一个字符、最后一个字符和中间字符。例如，如果输入是 harry，程序打印 h y r。如果单词长度为偶数，则打印中间位置前面的字符。

**R2.14** 编写一个程序的伪代码，该程序提示用户输入姓名（例如 Harold James Morgan），然后打印由名、中间名和姓的首字母组成的缩写（例如 HJM）。

**R2.15** 编写一个程序的伪代码，该程序计算数字的第一位和最后一位。例如，如果输入是 23456，程序应打印 2 和 6。使用 % 和 log(x, 10)。

**R2.16** 修改 How To 2.1 中程序的伪代码，使程序以 quarters、dimes 和 nickels 找零。可以假设价格是 5 美分的倍数。要开发伪代码，先使用几个具体数值进行练习。

![](img/750b92790cdabe8df976962ba8bc905d_101_0.png)

**R2.17** 鸡尾酒摇酒器由三个圆锥体部分组成。使用半径和高度的实际值，利用 Self Check 17 中给出的圆锥体部分公式计算总体积。然后开发一个适用于任意尺寸的算法。

**R2.18** 你正在切一块派，如图所示，其中 c 是直线部分的长度（称为弦长），b 是该块的高度。面积有一个近似公式：
A ≈ 2/3 cb + b^3 / 2c
但是，b 不太容易测量，而派的直径 d 通常是已知的。计算当派的直径为 12 英寸、线段的弦长为 10 英寸时的面积。推广为一个算法，以计算任何直径和弦长的面积。

![](img/750b92790cdabe8df976962ba8bc905d_101_1.png)

**R2.19** 以下伪代码描述了如何根据星期几编号（0 = 星期日，1 = 星期一，依此类推）获取星期几的名称。
```
Define a string called names containing "SunMonTueWedThuFriSat".
Compute the starting position as 3 * the day number
Get the characters at position, position + 1, position + 2.
Concatenate them.
```
使用星期几编号 4 检查此伪代码。绘制正在计算的字符串图，类似于图 4。

**R2.20** 以下伪代码描述了如何交换单词中的两个字母。
给定一个字符串 myString 和两个字母 l1 和 l2。
将 l1 的所有出现更改为字符 *
将 l2 的所有出现更改为 l1
将 * 的所有出现更改为 l2。

使用字符串 "marmalade" 和字母 a 和 e 检查此伪代码。

- **R2.21** 如何获取字符串的第一个字符？最后一个字符？中间字符（如果长度为奇数）？中间两个字符（如果长度为偶数）？
- **R2.22** 本章包含关于变量和常量的若干建议，可使程序更易于阅读和维护。简要总结这些建议。
- **R2.23** 给出在其边界框内绘制椭圆轮廓的说明。使用绿色线条绘制边界框。

## 编程练习

- **P2.1** 编写一个程序，以毫米为单位显示信纸尺寸（8.5 × 11 英寸）纸张的尺寸。每英寸有 25.4 毫米。在程序中使用常量和注释。

- **P2.2** 编写一个程序，计算并显示信纸尺寸（8.5 × 11 英寸）纸张的周长及其对角线长度。

- **P2.3** 编写一个程序，读取一个数字并显示其平方、立方和四次方。仅对四次方使用 `**` 运算符。

- **P2.4** 编写一个程序，提示用户输入两个整数，然后打印
  - 和
  - 差
  - 积
  - 平均值
  - 距离（差的绝对值）
  - 最大值（两个数中较大的一个）
  - 最小值（两个数中较小的一个）

提示：Python 定义了 `max` 和 `min` 函数，接受一系列值，每个值之间用逗号分隔。

- **P2.5** 改进练习 P2.4 的输出，使数字对齐：
  ```
  Sum:            45
  Difference:     -5
  Product:        500
  Average:      22.50
  Distance:       5
  Maximum:       25
  Minimum:       20
  ```

- **P2.6** 编写一个程序，提示用户输入以米为单位的度量，然后将其转换为英里、英尺和英寸。

- **P2.7** 编写一个程序，提示用户输入半径，然后打印
  - 该半径圆的面积和周长
  - 该半径球的体积和表面积

- **P2.8** 编写一个程序，询问用户矩形的边长。然后打印
  - 矩形的面积和周长
  - 对角线的长度

- **P2.9** 改进 How To 2.1 中讨论的程序，以允许输入 quarters 以及钞票。

- **P2.10** 编写一个程序，帮助某人决定是否购买混合动力汽车。程序的输入应包括：
  - 新车成本
  - 每年预计行驶里程
  - 预计汽油价格
  - 每加仑英里数（燃油效率）
  - 5 年后的预计转售价值
计算拥有该汽车五年的总成本。（为简单起见，我们不考虑融资成本。）从网上获取新车和二手混合动力汽车以及可比汽车的实际价格。使用当前汽油价格和每年 15,000 英里运行两次程序。在作业中包含伪代码和程序运行结果。

![](img/750b92790cdabe8df976962ba8bc905d_103_0.png)

- **P2.11** 编写一个程序，要求用户输入
  - 油箱中的汽油加仑数
  - 每加仑英里数（燃油效率）
  - 每加仑汽油价格
然后打印每 100 英里的成本以及油箱中的汽油能行驶多远。

- **P2.12** 文件名和扩展名。编写一个程序，提示用户输入驱动器号（C）、路径（\\Windows\\System）、文件名（Readme）和扩展名（txt）。然后打印完整文件名 C:\\Windows\\System\\Readme.txt。（如果使用 UNIX 或 Macintosh，请跳过驱动器名，并使用 / 而不是 \\ 分隔目录。）

- **P2.13** 编写一个程序，从用户处读取 1,000 到 999,999 之间的数字，用户在输入中包含逗号。然后打印不带逗号的数字。以下是示例对话；用户输入以颜色显示：
Please enter an integer between 10,000 and 99,999: 23,456
提示：将输入读取为字符串。将由前两个字符和最后三个字符组成的字符串转换为数字，并组合它们。

- **P2.14** 编写一个程序，从用户处读取 1,000 到 999,999 之间的数字，并用逗号分隔千位打印它。





下面是一个示例对话；用户输入以彩色显示：

```
Please enter an integer between 1000 and 999999: 23456
23,456
```

## P2.15 打印网格

编写一个程序，打印以下用于玩井字棋的网格。

```
+---+---+---+
|   |   |   |
+---+---+---+
|   |   |   |
+---+---+---+
|   |   |   |
+---+---+---+
|   |   |   |
+---+---+---+
```

当然，你可以简单地编写七个如下形式的语句

```
print("+---+---+---")
```

不过，你应该采用聪明的方法。声明字符串变量来保存两种模式：一种是梳形模式，另一种是底行。打印三次梳形模式和一次底行。

## P2.16

编写一个程序，读取一个五位正整数，并将其拆分为单个数字的序列。例如，输入16384显示为

```
1 6 3 8 4
```

## P2.17

编写一个程序，读取两个军用时间格式（0900，1730）的时间，并打印两个时间之间的小时数和分钟数。下面是一个示例运行。用户输入以彩色显示：

```
Please enter the first time: 0900
Please enter the second time: 1730
8 hours 30 minutes
```

如果你能处理第一个时间晚于第二个时间的情况，可获额外加分：

```
Please enter the first time: 1730
Please enter the second time: 0900
15 hours 30 minutes
```

## P2.18 书写大写字母

可以像这样生成一个大写字母H：

```
*   *
*   *
*****
*   *
*   *
```

它可以像这样声明为字符串字面量：

```
LETTER_H = "*   *\n*   *\n*****\n*   *\n*   *"
```

（\n转义序列表示一个“换行”字符，它导致后续字符在新行上打印。）对字母E、L和O也做同样的处理。然后以大写字母书写消息：

```
H
E
L
L
O
```

## P2.19

编写一个程序，将数字1、2、3、...、12转换为相应的月份名称January、February、March、...、December。提示：创建一个非常长的字符串"January February March ..."，在其中添加空格，使每个月份名称长度相同。然后连接你想要的月份的字符。如果尾随空格让你困扰，请使用strip方法将其删除。

![](img/750b92790cdabe8df976962ba8bc905d_105_0.png)

## P2.20

编写一个程序，打印一棵圣诞树：

![](img/750b92790cdabe8df976962ba8bc905d_105_1.png)

请记住使用转义序列。

## P2.21

复活节星期日是春季第一个满月后的第一个星期日。要计算日期，可以使用数学家卡尔·弗里德里希·高斯于1800年发明的这个算法：

- 1. 设y为年份（例如1800或2001）。
- 2. 用y除以19，将余数称为a。忽略商。
- 3. 用y除以100，得到商b和余数c。
- 4. 用b除以4，得到商d和余数e。
- 5. 用8 * b + 13除以25，得到商g。忽略余数。
- 6. 用19 * a + b - d - g + 15除以30，得到余数h。忽略商。
- 7. 用c除以4，得到商j和余数k。
- 8. 用a + 11 * h除以319，得到商m。忽略余数。
- 9. 用2 * e + 2 * j - k - h + m + 32除以7，得到余数r。忽略商。
- 10. 用h - m + r + 90除以25，得到商n。忽略余数。
- 11. 用h - m + r + n + 19除以32，得到余数p。忽略商。

然后复活节落在第n个月的第p天。例如，如果y是2001：

```
a = 6       h = 18      n = 4
b = 20, c = 1   j = 0, k = 1    p = 15
d = 5, e = 0    m = 0
g = 6       r = 6
```

因此，在2001年，复活节星期日是4月15日。编写一个程序，提示用户输入年份，并打印复活节星期日的月份和日期。

## P2.22

编写一个程序，初始化一个字符串变量，打印前三个字符，接着是三个句号，然后是最后三个字符。例如，如果字符串初始化为"Mississippi"，则打印Mis...ppi。

## 图形 P2.23

编写一个图形程序，用红色绘制你的名字，并将其包含在一个蓝色矩形内。

## 图形 P2.24

编写一个图形程序，绘制两个实心正方形：一个粉色，一个紫色。对其中一个使用标准颜色，对另一个使用自定义颜色。

## 图形 P2.25

编写一个程序来绘制以下面部。

![](img/750b92790cdabe8df976962ba8bc905d_106_0.png)

## 图形 P2.26

绘制一个“靶心”——一组黑白相间的同心圆环。

![](img/750b92790cdabe8df976962ba8bc905d_106_1.png)

## 图形 P2.27

编写一个程序，绘制一幅房子的图画。它可以像附带的图形那样简单，或者如果你愿意，可以使其更复杂（3D、摩天大楼、入口处的大理石柱子，随你便）。至少使用三种不同的颜色。

![](img/750b92790cdabe8df976962ba8bc905d_106_2.png)

## 图形 P2.28

绘制第2.6.2节中所示的坐标系图形。

## 图形 P2.29

修改How To 2.2中的flag.py程序，绘制一面带有三条水平彩色条纹的旗帜，例如德国国旗。

## 图形 P2.30

编写一个程序，显示奥运五环。用奥运颜色给环上色。

![](img/750b92790cdabe8df976962ba8bc905d_106_3.png)

## 图形 P2.31

制作一个条形图来绘制以下数据集。为每个条形贴上标签。

| 桥梁名称 | 最长跨度（英尺） |
| :--- | :--- |
| 金门大桥 | 4,200 |
| 布鲁克林大桥 | 1,595 |
| 特拉华纪念大桥 | 2,150 |
| 麦基诺大桥 | 3,800 |

## 商业 P2.32

以下伪代码描述了书店如何根据总价和订购的书籍数量计算订单价格。

```
Read the total book price and the number of books.
Compute the tax (7.5 percent of the total book price).
Compute the shipping charge ($2 per book).
The price of the order is the sum of the total book price, the tax, and the shipping charge.
Print the price of the order.
```

将此伪代码翻译成Python程序。

## 商业 P2.33

以下伪代码描述了如何将包含十位数字电话号码的字符串（例如"4155551212"）转换为带有括号和连字符的更易读字符串，例如："(415) 555-1212"。

```
Take the string consisting of the first three characters and surround it with "(" and ")". This is the area code.
Concatenate the area code, the string consisting of the next three characters, a hyphen, and the string consisting of the last four characters. This is the formatted number.
```

将此伪代码翻译成一个Python程序，该程序将电话号码读入字符串变量，计算格式化的号码，并将其打印出来。

## 商业 P2.34

以下伪代码描述了如何从以浮点值给出的价格中提取美元和美分。例如，价格2.95分别得到美元值2和美分值95。

```
Convert the price to an integer and store it in a variable dollars.
Multiply the difference price - dollars by 100 and add 0.5.
Convert the result to an integer and store it in a variable cents.
```

将此伪代码翻译成Python程序。读取一个价格并打印美元和美分。使用输入2.95和4.35测试你的程序。

## 商业 P2.35

找零。实现一个程序，指导收银员如何找零。该程序有两个输入：应付金额和客户支付的金额。显示客户应收到的美元、25美分硬币、10美分硬币、5美分硬币和1美分硬币。为了避免舍入错误，程序用户应以美分提供两个金额，例如274而不是2.74。

![](img/750b92790cdabe8df976962ba8bc905d_107_0.png)

## 商业 P2.36

一家在线银行希望你创建一个程序，向潜在客户展示他们的存款将如何增长。你的程序应该读取初始余额和年利率。利息按月复利。打印前三个月后的余额。下面是一个示例运行：

```
Initial balance: 1000
Annual interest rate in percent: 6.0
After first month: 1005.00
After second month: 1010.03
After third month: 1015.08
```

## 商业 P2.37

一个视频俱乐部希望根据会员的电影租赁数量和会员推荐的新会员数量，为其最佳会员提供折扣。折扣以百分比计算，等于租赁数量和



推荐人数，但折扣不能超过 75 个百分点。编写一个程序来计算折扣的值。
以下是示例运行：
Enter the number of movie rentals: 56
Enter the number of members referred to the video club: 3
The discount is equal to: 59.00 percent.

## Science P2.38 考虑以下电路。

![](img/750b92790cdabe8df976962ba8bc905d_108_0.png)

编写一个程序，读取三个电阻的电阻值，并使用欧姆定律计算总电阻。

## Science P2.39 露点温度 Td 可根据相对湿度 RH 和实际温度 T 近似计算得出，公式如下：

```
$$
T_d = \frac{b \cdot f(T, RH)}{a - f(T, RH)}
$$
$$
f(T, RH) = \frac{a \cdot T}{b + T} + \ln(RH)
$$
```

其中 a = 17.27，b = 237.7 °C。

编写一个程序，读取相对湿度（0 到 1 之间）和温度（摄氏度），并打印露点值。使用 Python 函数 log 来计算自然对数。

## Science P2.40 此处所示的管夹式温度传感器是坚固的传感器，可以直接夹在铜管上，以测量管道中液体的温度。

![](img/750b92790cdabe8df976962ba8bc905d_108_1.png)

每个传感器包含一个称为热敏电阻的器件。热敏电阻是半导体器件，其表现出随温度变化的电阻，描述如下：

```
$$
R = R_0 e^{\beta \left( \frac{1}{T} - \frac{1}{T_0} \right)}
$$
```

其中 $R$ 是温度 $T$（单位：K）下的电阻（单位：$\Omega$），$R_0$ 是温度 $T_0$（单位：K）下的电阻（单位：$\Omega$）。$\beta$ 是一个常数，取决于制造热敏电阻所用的材料。热敏电阻通过提供 $R_0$、$T_0$ 和 $\beta$ 的值来指定。

用于制造管夹式温度传感器的热敏电阻在 $T_0 = 85^\circ C$ 时具有 $R_0 = 1075 \Omega$，且 $\beta = 3969 K$。（注意 $\beta$ 的单位为 $^\circ K$。回想一下，"K" 单位的温度是通过在 "C" 单位的温度上加 273.15 得到的。）液体温度（以 "C 为单位）根据电阻 $R$（单位：$\Omega$）使用以下公式确定：

\( T = \frac{\beta T_0}{T_0 \ln \left( \frac{R}{R_0} \right) + \beta} - 273 \)

编写一个 Python 程序，提示用户输入热敏电阻电阻 $R$，并打印一条消息，给出液体温度（以 "C 为单位）。

## Science P2.41

下图所示的电路说明了电力公司与其一位客户之间连接的一些重要方面。客户由三个参数表示：$V_t$、$P$ 和 $pf$。$V_t$ 是插入墙壁插座时访问的电压。客户依赖于拥有可靠的 $V_t$ 值，以便其电器正常工作。因此，电力公司会仔细调节 $V_t$ 的值。$P$ 描述了客户使用的功率量，是确定客户电费的主要因素。功率因数 $pf$ 较为陌生。（功率因数计算为一个角度的余弦，因此其值始终在零和一之间。）在本题中，你将被要求编写一个 Python 程序来研究功率因数的重要性。

![](img/750b92790cdabe8df976962ba8bc905d_109_0.png)

![](img/750b92790cdabe8df976962ba8bc905d_109_1.png)

在图中，电力线以某种简化的方式表示为欧姆电阻。电力公司表示为交流电压源。为客户在电压 $V_t$ 下提供功率 $P$ 所需的源电压 $V_s$ 可以使用以下公式确定：

\( V_s = \sqrt{\left(V_t + \frac{2RP}{V_t}\right)^2 + \left(\frac{2RP}{pf V_t}\right)^2 (1 - pf^2)} \)

（$V_s$ 的单位为 Vrms。）该公式表明 $V_s$ 的值取决于 $pf$ 的值。编写一个 Python 程序，提示用户输入功率因数值

然后打印一条消息，给出相应的 Vp 值，使用上图中所示的 P、R 和 Vt 值。

## Science P2.42 考虑连接到天线的以下调谐电路，其中 C 是一个可变电容器，其电容范围从 Cmin 到 Cmax：

![](img/750b92790cdabe8df976962ba8bc905d_110_0.png)

调谐电路选择的频率为 \( f = \frac{2 \pi}{\sqrt{LC}} \)。为给定频率设计此电路时，取 \( C = \sqrt{C_{min} C_{max}} \) 并从 f 和 C 计算所需的电感 L。现在，该电路可以调谐到 \( f_{min} = \frac{2 \pi}{\sqrt{L C_{max}}} \) 到 \( f_{max} = \frac{2 \pi}{\sqrt{L C_{min}}} \) 范围内的任何频率。

编写一个 Python 程序，使用给定值的 Cmin 和 Cmax 的可变电容器，为给定频率设计调谐电路。（典型输入为 f = 16.7 MHz，Cmin = 14 pF，Cmax = 365 pF。）程序应读取 f（单位：Hz）、Cmin 和 Cmax（单位：F），并打印所需的电感值以及通过改变电容可以调谐到的频率范围。

## Science P2.43 根据库仑定律，两个电荷量分别为 Q1 和 Q2 库仑、相距 r 米的带电粒子之间的电力为 \( F = \frac{Q_1 Q_2}{4 \pi \varepsilon r^2} \) 牛，其中 \( \varepsilon = 8.854 \times 10^{-12} \) 法拉/米。

编写一个程序，根据用户输入的 Q1 库仑、Q2 库仑和 r 米，计算并显示一对带电粒子上的力。

## 自我检查问题答案

- 1. 一个可能的答案是
bottlesPerCase = 8

你可以选择不同的变量名或不同的初始化值，但你的变量应具有 int 类型。

- 2. 有两个错误：
- 变量名中不能包含空格。
- 每升约有 33.81 盎司，而不是 28.35。

- 3. unitPrice = 1.95
quantity = 2

- 4. print("Total price:", unitPrice * quantity)

- 5. 将 cansPerPack 的声明更改为
cansPerPack = 4

- 6. 其值由赋值语句修改。

- 7. 当停车位中的一辆车被另一辆车替换时，就会发生赋值。

- 8. interest = balance * percent / 100

- 9. sidelength = sqrt(area)

- 10. 4 / 3 * pi * radius ** 3

- 11. 172 和 9

- 12. 它是 n 的倒数第二位数字。例如，如果 n 是 1729，则 n / 10 是 172，(n / 10) % 10 是 2。

- 13. pairs = (totalWidth - tileWidth) // (2 * tileWidth)
tileWidth = 1 + 2 * pairs
gap = (totalWidth -
tiles * tileWidth) / 2.0

- 14. 现在在初始黑色瓷砖之后有一组四块瓷砖（灰色/白色/灰色/黑色）。因此，算法现在是
number of groups = integer part of (total width - tile width) / (4 * tile width)
number of tiles = 1 + 4 * number of groups

- 15. 显然，答案不仅取决于行号和列号是奇数还是偶数，因此我们先对 2 取余。然后我们可以列出所有预期答案：

| 行 % 2 | 列 % 2 | 颜色 |
|---|---|---|
| 0 | 0 | 0 |
| 0 | 1 | 1 |
| 1 | 0 | 1 |
| 1 | 1 | 0 |

在表格的前三个条目中，颜色只是余数之和。在第四个条目中，和将是 2，但我们想要零。我们可以通过再次取余操作来实现这一点：
color = (row % 2) + (column % 2)) % 2

- 16. 九年间，维修费用增加了 1,400 美元。因此，每年的增加额为 1,400 / 9 = 156 美元。第 3 年的维修费用将是 100 + 2 x 156 = 412 美元。第 n 年的维修费用是 100 + n x 156 美元。为了避免舍入误差的累积，使用产生 156 的原始表达式实际上是个好主意，即，
Repair cost in year n = 100 + n x 1400 / 9

- 17. 伪代码很容易从方程中得出：
bottom volume = pi x r1^2 x h1
top volume = pi x r2^2 x h2
middle volume = pi x (r1^2 + r1 x r2 + r2^2) x h3 / 3
total volume = bottom volume + top volume + middle volume

测量一个典型的酒瓶可得
r1 = 3.6, r2 = 1.2, h1 = 15, h2 = 7.3, h3 = 6
（单位均为厘米）。因此，
bottom volume = 610.73
top volume = 31.67
middle volume = 135.72
total volume = 778.12

实际体积为 750 毫升，这与我们的计算结果足够接近，足以让我们确信其正确性。

- 18. 长度为 14。空格也算作一个字符。

- 19. title.replace("Python Pro", "")

- 20. title = title + "ming"

- 21. Hi

- 22. age = int(input("How old are you? "))





- 23. 第二条语句调用的是 int，而不是 float。如果用户输入类似 1.95 的价格，程序将以“值错误”终止。

- 24. 提示符末尾没有冒号和空格。对话框将如下所示：请输入罐数：

- 25. 总容量为 10。is 和 10 之间有四个空格。一个空格来自格式字符串（s 和 % 之前的空格），在 10 之前添加了三个空格以实现字段宽度 5。

- 26. 这是一个简单的解决方案：
```
print("Bottles: %8d" % bottles)
print("Cans: %8d" % cans)
```
注意 Cans: 后面的空格。或者，您可以对字符串使用格式说明符。
```
print("%-8s %8d" % ("Bottles:", bottles))
print("%-8s %8d" % ("Cans:", cans))
```

- 27. 这是一个可能的解决方案
```
canvas.drawRect(0, 0, 50, 50)
canvas.drawRect(0, 100, 50, 50)
```

- 28. 程序显示三个非常拉长的椭圆，而不是矩形。

- 29. canvas.drawOval(75, 75, 50, 50)

- 30. canvas.drawLine(0, 0, 10, 30)
canvas.drawLine(10, 30, 20, 0)

- 31. canvas.drawText(0, 30, "V")

- 32. win = GraphicsWindow(200, 200)
canvas = win.canvas()
canvas.setColor("red")
canvas.drawRect(0, 0, 200, 200)
canvas.setColor("yellow")
canvas.drawRect(50, 50, 100, 100)

## CHAPTER 3

### 决策

![](img/750b92790cdabe8df976962ba8bc905d_114_0.png)

### 章节目标

- 使用 if 语句实现决策
- 比较整数、浮点数和字符串
- 使用布尔表达式编写语句
- 为测试程序制定策略
- 验证用户输入

### 章节内容

- 3.1 IF 语句 92
- 语法 3.1：if 语句 94
- 常见错误 3.1：制表符 96
- 编程提示 3.1：避免分支中的重复 96
- 专题 3.1：条件表达式 97
- 3.2 关系运算符 97
- 常见错误 3.2：浮点数的精确比较 101
- 专题 3.2：字符串的字典序 101
- 操作指南 3.1：实现 if 语句 102
- 示例 3.1：提取中间部分 104
- 3.3 嵌套分支 106
- 编程提示 3.2：手动跟踪 108
- 3.4 多重替代 109
- 3.5 问题求解：流程图 112
- 计算机与社会 3.1：丹佛的行李处理系统 116
- 3.6 问题求解：测试用例 116
- 编程提示 3.3：制定计划并为意外问题预留时间 117
- 3.7 布尔变量和运算符 118
- 常见错误 3.3：混淆 and 和 or 条件 121
- 编程提示 3.4：可读性 122
- 专题 3.3：链式关系运算符 122
- 专题 3.4：布尔运算符的短路求值 123
- 专题 3.5：德摩根定律 123
- 3.8 分析字符串 124
- 3.9 应用：输入验证 127
- 专题 3.6：终止程序 130
- 专题 3.7：图形程序中的文本输入 131
- 示例 3.2：相交圆 131
- 计算机与社会 3.2：人工智能 135

![](img/750b92790cdabe8df976962ba8bc905d_115_0.png)

计算机程序的一个基本特性是其决策能力。就像火车会根据道岔设置更换轨道一样，程序可以根据输入和其他情况采取不同的操作。

在本章中，您将学习如何编写简单和复杂的决策。您将把所学知识应用于检查用户输入的任务中。

## 3.1 if 语句

if 语句允许程序根据要处理的输入或其他数据采取不同的操作。

if 语句用于实现决策（参见第 94 页的语法 3.1）。当条件满足时，执行一组语句。否则，执行另一组语句。

以下是使用 if 语句的示例：在许多国家，数字 13 被认为是不吉利的。为了不得罪迷信的租户，建筑物所有者有时会跳过第十三层；第十二层后面紧跟着第十四层。当然，第十三层通常不会被留空，或者像一些阴谋论者所相信的那样，充满秘密办公室和研究实验室。它只是被称为第十四层。控制建筑物电梯的计算机需要补偿这一怪癖，并调整 13 层以上的所有楼层编号。

让我们在 Python 中模拟这个过程。我们将要求用户输入所需的楼层号，然后计算实际楼层。当输入高于 13 时，我们需要将输入减 1 以获得实际楼层。

![](img/750b92790cdabe8df976962ba8bc905d_115_1.png)

这个电梯面板“跳过”了第十三层。楼层并没有真正缺失——控制电梯的计算机调整了 13 层以上的楼层编号。

![](img/750b92790cdabe8df976962ba8bc905d_115_2.png)

if 语句就像路口的分叉。根据决策，程序的不同部分将被执行。

### 图 1
if 语句的流程图

![](img/750b92790cdabe8df976962ba8bc905d_116_0.png)

例如，如果用户输入 20，程序将实际楼层确定为 19。否则，我们直接使用提供的楼层号。

```
actualFloor = 0
if floor > 13 :
    actualFloor = floor - 1
else :
    actualFloor = floor
```

图 1 中的流程图显示了分支行为。

在我们的示例中，if 语句的每个分支包含一条语句。您可以在每个分支中包含任意多条语句。有时，语句的 else 分支中没有任何操作。在这种情况下，您可以完全省略它，例如：

```
actualFloor = floor
if floor > 13 :
    actualFloor = actualFloor - 1
```

请参见图 2 的流程图。

### 图 2
没有 else 分支的 if 语句的流程图

![](img/750b92790cdabe8df976962ba8bc905d_116_1.png)

### 语法 3.1 if 语句

```
Syntax if condition : statements   if condition : statements1
             statements              else :
                                      statements2
```

一个为真或假的条件。通常使用关系运算符：
== != < <= > >=
（参见第 98 页）。

如果没有任何操作，请省略 else 分支。

if 和 else 子句
必须对齐。

颜色表示
复合语句。

如果条件为真，则按顺序执行此分支中的语句；
如果条件为假，则跳过它们。

如果条件为假，则按顺序执行此分支中的语句；
如果条件为真，则跳过它们。

```
if floor > 13 :
    actualFloor = floor - 1
else :
    actualFloor = floor
```

以下程序展示了 if 语句的实际应用。该程序询问所需楼层，然后打印实际楼层。

```
ch03/elevatorsim.py

##
# 此程序模拟跳过第 13 层的电梯面板。
#
#
# 从用户处获取楼层号作为整数。
floor = int(input("Floor: "))
#
# 如有必要，调整楼层。
if floor > 13 :
    actualFloor = floor - 1
else :
    actualFloor = floor
#
# 打印结果。
print("The elevator will travel to the actual floor", actualFloor)
```

### 程序运行

```
Floor: 20
The elevator will travel to the actual floor 19
```

我们迄今使用的 Python 指令都是简单语句，必须包含在单行中（或显式继续到下一行——参见复合语句由头部和语句块组成。

专题 2.3）。Python 中的一些结构是 **复合语句**，它们跨越多行，由 **头部** 和 **语句块** 组成。if 语句是复合语句的一个示例。

```
if totalSales > 100.0 : # The header ends in a colon.
    discount = totalSales * 0.05 # Lines in the block are indented to the same level
    totalSales = totalSales - discount
    print("You received a discount of ", discount)
```

复合语句要求头部末尾有冒号 (:)。语句块是一组或多组语句，它们都缩进到相同的缩进级别。语句块从头部下一行开始，在块中第一条语句缩进较少的地方结束。您可以使用任意数量的空格来缩进块中的语句，但块中的所有语句必须具有相同的缩进级别。请注意，注释不是语句，因此可以缩进到任何级别。

语句块可以嵌套在其他块中，表明一个或多个语句是给定复合语句的一部分。在 if 结构中，语句块指定了如果条件为真将执行的指令，或者如果条件为假将跳过的指令。

![](img/750b92790cdabe8df976962ba8bc905d_118_0.png)

- 1. 在一些亚洲国家，数字 14 被认为是不吉利的。一些建筑物所有者为了保险起见，既跳过第十三层也跳过第十四层。您将如何修改示例程序来处理这样的建筑物？

- 2. 考虑以下用于计算折扣价格的 if 语句：
```
if originalPrice > 100 :
    discountedPrice = originalPrice - 20
else :
    discountedPrice = originalPrice - 10
```
如果原价为 95、100、105，折扣价格是多少？

- 3. 将此 if 语句与自检 2 中的 if 语句进行比较：
```
if originalPrice < 100 :
    discountedPrice = originalPrice - 10
else :
    discountedPrice = originalPrice - 20
```
这两个语句是否始终计算相同的值？如果不是，值在什么情况下会不同？

- 4. 考虑以下用于计算折扣价格的语句：
```
discountedPrice = originalPrice
if originalPrice > 100 :
    discountedPrice = originalPrice - 10
```
如果原价为 95、100、105，折扣价格是多少？

- 5. 变量 fuelAmount 和 fuelCapacity 保存车辆的实际燃油量和油箱容量。如果油箱中剩余燃油少于 10%，状态灯应显示红色；否则显示绿色。通过打印“red”或“green”来模拟此过程。





### 常见错误 3.1

![](img/750b92790cdabe8df976962ba8bc905d_119_0.png)

## 制表符

块结构代码的特性在于嵌套语句会缩进一个或多个层级：

```python
if totalSales > 100.0 :
    discount = totalSales * 0.05
    totalSales = totalSales - discount
    print("You received a discount of %.2f." % discount)
else :
    diff = 100.0 - totalSales
    if diff < 10.0 :
        print("If you were to purchase our item of the day you can receive a 5% discount.")
    else :
        print("You need to spend $%.2f more to receive a 5% discount." % diff)
```

Python 将块结构代码作为其语法的一部分。Python 程序中语句的对齐方式指定了哪些语句属于给定的语句块。

如何将光标从最左列移动到适当的缩进层级？一种完全合理的策略是按足够多次空格键。在大多数编辑器中，你可以使用 Tab 键代替。Tab 键会将光标移动到下一个缩进层级。有些编辑器甚至提供自动填充制表符的选项。

虽然 Tab 键很方便，但有些编辑器使用制表符进行对齐，这并不理想。Python 对语句块内语句的对齐方式非常挑剔。所有语句必须使用空格或制表符对齐，但不能两者混用。此外，当你将文件发送给他人或打印机时，制表符可能会导致问题。对于制表符的宽度没有普遍认可的标准，有些软件会完全忽略制表符。因此，最好使用空格而非制表符保存文件。大多数编辑器都有设置，可自动将所有制表符转换为空格。

查看开发环境的文档，了解如何启用此有用设置。

### 编程技巧 3.1

![](img/750b92790cdabe8df976962ba8bc905d_119_1.png)

### 避免分支中的重复代码

检查是否在每个分支中重复了代码。如果是，将其移出 if 语句。以下是此类重复的示例：

```python
if floor > 13 :
    actualFloor = floor - 1
    print("Actual floor:", actualFloor)
else :
    actualFloor = floor
    print("Actual floor:", actualFloor)
```

两个分支中的输出语句完全相同。这不是错误——程序将正确运行。但是，你可以通过移动重复语句来简化程序，如下所示：

```python
if floor > 13 :
    actualFloor = floor - 1
else :
    actualFloor = floor
print("Actual floor:", actualFloor)
```

在程序长期维护时，消除重复代码尤为重要。当存在两组效果相同的语句时，很容易出现程序员修改了一组而未修改另一组的情况。

## 条件表达式

![](img/750b92790cdabe8df976962ba8bc905d_120_0.png)

Python 有一种形式的条件运算符：

```python
value1 if condition else value2
```

该表达式的值要么是条件为真时的 value1，要么是条件为假时的 value2。例如，我们可以这样计算实际楼层号：

```python
actualFloor = floor - 1 if floor > 13 else floor
```

这等价于

```python
if floor > 13 :
    actualFloor = floor - 1
else :
    actualFloor = floor
```

请注意，条件表达式是一条语句，必须包含在单行中或延续到下一行（参见专题 2.3）。还请注意，不需要冒号，因为条件表达式不是复合语句。

你可以在任何需要值的地方使用条件表达式，例如：

```python
print("Actual floor: ", floor - 1 if floor > 13 else floor)
```

本书不使用条件表达式，但它是一种方便的结构，你会在某些 Python 程序中发现它。

## 3.2 关系运算符

使用关系运算符（< > == <= >= !=）来比较数字和字符串。

在本节中，你将学习如何在 Python 中比较数字和字符串。

每个 if 语句都包含一个条件。在许多情况下，条件涉及比较两个值。例如，在前面的示例中，我们测试了 floor > 13。比较运算符 > 称为关系运算符。Python 有六个关系运算符（参见表 1）。

如你所见，只有两个 Python 关系运算符（< 和 >）看起来符合数学符号的预期。计算机键盘上没有 ≤、≥ 或 ≠ 的键，但 >、< 和 != 运算符容易记住，因为它们看起来相似。== 运算符最初会让大多数 Python 新手感到困惑。

![](img/750b92790cdabe8df976962ba8bc905d_120_1.png)

在 Python 中，你使用关系运算符来检查一个值是否大于另一个值。

### 表 1 关系运算符

| Python | Math Notation | Description |
|---|---|---|
| > | > | 大于 |
| >= | ≥ | 大于或等于 |
| < | < | 小于 |
| <= | ≤ | 小于或等于 |
| == | = | 等于 |
| != | ≠ | 不等于 |

在 Python 中，= 已经有含义，即赋值。== 运算符表示相等性测试：

```python
floor = 13 # Assign 13 to floor
if floor == 13 : # Test whether floor equals 13
```

你必须记住在测试中使用 ==，在测试外使用 =。

字符串也可以使用 Python 的关系运算符进行比较。例如，要测试两个字符串是否相等，请使用 == 运算符

```python
if name1 == name2 :
    print("The strings are identical.")
```

或要测试它们是否不相等，请使用 != 运算符

```python
if name1 != name2 :
    print("The strings are not identical.")
```

要使两个字符串相等，它们必须长度相同且包含相同的字符序列：

![](img/750b92790cdabe8df976962ba8bc905d_121_0.png)

即使有一个字符不同，两个字符串也不会相等：

![](img/750b92790cdabe8df976962ba8bc905d_121_1.png)

表 1 中的关系运算符优先级低于算术运算符。这意味着你可以在关系运算符的两侧编写算术表达式，而无需使用括号。例如，在表达式

`floor - 1 < 13`

中，< 运算符的两侧（floor - 1 和 13）都会被求值，并比较结果。附录 B 显示了 Python 运算符及其优先级的表格。

| Expression | Value | Comment |
|---|---|---|
| 3 < 4 | True | 3 小于 4；<= 测试“小于或等于”。 |
| 3 <= 4 | 错误 | “小于或等于”运算符是 <=，不是 =<。“小于”符号在前。 |
| 3 > 4 | False | > 是 <= 的相反。 |
| 4 < 4 | False | 左侧必须严格小于右侧。 |
| 4 <= 4 | True | 两侧相等；<= 测试“小于或等于”。 |
| 3 == 5 - 2 | True | == 测试相等性。 |
| 3 != 5 - 1 | True | != 测试不等性。确实 3 不是 5 - 1。 |
| 3 == 6 / 2 | 错误 | 使用 == 来测试相等性。 |
| 1.0 / 3.0 == 0.33333333 | False | 尽管值非常接近，但它们不完全相等。参见第 101 页的常见错误 3.2。 |
| "10" > 5 | 错误 | 无法将字符串与数字比较。 |

表 2 总结了如何在 Python 中比较值。以下程序演示了使用逻辑表达式的比较。

```python
##
# This program demonstrates comparisons of numbers and strings.
#

from math import sqrt
#
# Comparing integers
m = 2
n = 4

if m * m == n :
    print("2 times 2 is four.")

# Comparing floating-point numbers
x = sqrt(2)
y = 2.0

if x * x == y :
    print("sqrt(2) times sqrt(2) is 2")
else :
    print("sqrt(2) times sqrt(2) is not four but %.18f" % (x * x))

EPSILON = 1E-14
if abs(x * x - y) < EPSILON :
    print("sqrt(2) times sqrt(2) is approximately 2")

# Comparing strings
s = "120"
t = "20"

if s == t :
    comparison = "is the same as"
else :
    comparison = "is not the same as"

print("The string '%s' %s the string '%s'." % (s, comparison, t))

u = "1" + "t"
if s == u :
    comparison = "not "
else :
    comparison = ""

print("The strings '%s' and '%s' are %sidentical." % (s, u, comparison))
```

### 程序运行

```
2 times 2 is four.
sqrt(2) times sqrt(2) is not four but 2.00000000000000044
sqrt(2) times sqrt(2) is approximately 2
The string '120' is not the same as the string '20'.
The strings '120' and '120' are identical.
```

![](img/750b92790cdabe8df976962ba8bc905d_123_0.png)

- 6. 在 a 为 3、b 为 4 的情况下，以下哪些条件为真？
  - a. a + 1 <= b
  - b. a + 1 >= b
  - c. a + 1 != b

- 7. 给出以下条件的相反条件
  floor > 13

- 8. 此语句中有什么错误？
  if scoreA = scoreB :
      print("Tie")

- 9. 在此 if 语句中提供一个条件，以测试用户是否输入了 Y：
  userInput = input("Enter Y to quit.")
  if ... :
      print("Goodbye")

- 10. 如何测试字符串 userInput 是否为空字符串？

- 11. 考虑以下两个字符串
  "This is a long string."
  "This is a 10ng string."
  为什么这两个字符串不相等？

## 练习

现在你可以尝试本章末尾的这些练习：R3.4、R3.7。





## 常见错误 3.2

## 浮点数的精确比较

浮点数的精度有限，计算可能会引入舍入误差。在比较浮点数时，必须考虑这些不可避免的舍入误差。例如，下面的代码将 2 的平方根乘以它本身。理想情况下，我们期望得到答案 2。

![](img/750b92790cdabe8df976962ba8bc905d_124_0.png)

在比较浮点数时，要考虑有限精度。

```
from math import sqrt
r = sqrt(2.0)
if r * r == 2.0 :
    print("sqrt(2.0) squared is 2.0")
else :
    print("sqrt(2.0) squared is not 2.0 but ", r * r)
```

该程序显示

sqrt(2.0) squared is not 2.0 but 2.0000000000000004

在大多数情况下，精确比较浮点数没有意义。相反，我们应该测试它们是否 _足够接近_。也就是说，它们差值的大小应小于某个阈值。从数学上讲，如果 x 和 y 满足以下条件，则认为它们足够接近：

|x - y| < \epsilon

对于一个非常小的数 \(\epsilon\)。\(\epsilon\) 是希腊字母 epsilon，用于表示非常小的量的字母。在比较浮点数时，通常将 \epsilon 设置为 10^-14：

```
from math import sqrt
EPSILON = 1E-14
r = sqrt(2.0)
if abs(r * r - 2.0) < EPSILON :
    print("sqrt(2.0) squared is approximately 2.0")
```

## 专题 3.2

## 字符串的字典序

如果两个字符串不完全相同，你可能仍然想知道它们之间的关系。Python 的关系运算符按“字典序”比较字符串。这种排序方式与单词在字典中的排序方式非常相似。如果

`string1 < string2`

那么字符串 string1 在字典中排在字符串 string2 之前。例如，当 string1 为 "Harry"，string2 为 "Hello" 时就是这种情况。如果

`string1 > string2`

那么 string1 在字典顺序中排在 string2 之后。如前一节所示，如果

`string1 = string2`

那么 string1 和 string2 相等。

字典中的排序与 Python 中的字典序之间存在一些技术差异。

![](img/750b92790cdabe8df976962ba8bc905d_124_1.png)

要查看字典中哪个术语排在前面，请考虑它们不同的第一个字母。

关系运算符按字典序比较字符串。

在 Python 中：
- 所有大写字母都排在小写字母之前。例如，"Z" 排在 "a" 之前。
- 空格字符排在所有可打印字符之前。
- 数字排在字母之前。
- 标点符号的排序，请参见附录 A。

比较两个字符串时，先比较每个单词的首字母，然后是第二个字母，依此类推，直到其中一个字符串结束，或者找到第一对不匹配的字母。

如果其中一个字符串结束，则较长的字符串被视为“较大”的字符串。例如，比较 "car" 和 "cart"。前三个字母匹配，并且我们到达了第一个字符串的末尾。因此，在字典序中，“car”排在“cart”之前。

当遇到不匹配时，包含“较大”字符的字符串被视为“较大”。例如，让我们比较 "cart" 和 "cat"。前两个字母匹配。因为 t 排在 r 之后，所以字符串 "cat" 在字典序中排在 "cart" 之后。

![](img/750b92790cdabe8df976962ba8bc905d_125_0.png)

## 操作指南 3.1 实现 if 语句

本操作指南将引导你完成实现 if 语句的过程。

**问题描述** 大学书店每年 10 月 24 日都有千字节日促销活动，如果价格低于 128 美元，则所有计算机配件购买享受 8% 的折扣，如果价格至少为 128 美元，则享受 16% 的折扣。编写一个程序，要求收银员输入原价，然后打印折扣后的价格。

### 步骤 1 确定分支条件。

在我们的示例问题中，条件的明显选择是：

原价 < 128？

这完全没问题，我们将在解决方案中使用该条件。

但如果你选择相反的条件，也同样可以得出正确的解决方案：原价是否至少为 128 美元？如果你把自己置于想要知道何时适用更大折扣的购物者的位置，你可能会选择这个条件。

![](img/750b92790cdabe8df976962ba8bc905d_125_1.png)

昂贵产品的销售折扣通常更高。使用 if 语句来实现此类决策。

### 步骤 2 给出条件为真时需要执行的工作的伪代码。

在这一步中，你列出在“正”分支中采取的操作或一系列操作。具体细节取决于你的问题。你可能想打印一条消息、计算值，甚至退出程序。

在我们的示例中，我们需要应用 8% 的折扣：

折扣后价格 = 0.92 × 原价

### 步骤 3 给出条件 *不* 为真时需要执行的工作（如果有）的伪代码。

如果步骤 1 的条件不满足，你想做什么？有时，你什么都不想做。在这种情况下，使用没有 else 分支的 if 语句。

在我们的示例中，该条件测试价格是否低于 128 美元。如果该条件 *不* 为真，则价格至少为 128 美元，因此更高的 16% 折扣适用于销售：

```
discounted price = 0.84 x original price
```

### 步骤 4 再次检查关系运算符。

首先，确保测试 *方向* 正确。混淆 > 和 < 是常见错误。

接下来，考虑是应该使用 < 运算符还是其近亲 <= 运算符。

如果原价正好是 128 美元，应该发生什么？仔细阅读问题，我们发现，如果原价 *低于* 128 美元，则适用较低折扣；如果原价 *至少为* 128 美元，则适用较高折扣。因此，128 美元的价格 *不* 应满足我们的条件，我们必须使用 < 而不是 <=

### 步骤 5 删除重复项。

检查哪些操作是两个分支共有的，并将它们移到外面。

在我们的示例中，我们有两个形式的语句

```
discounted price = __ x original price
```

它们仅在折扣率上有所不同。最好是在分支中设置费率，然后之后再进行计算：

```
If original price < 128
    discount rate = 0.92
Else
    discount rate = 0.84
discounted price = discount rate x original price
```

### 步骤 6 测试两个分支。

制定两个测试用例，一个满足 `if` 语句的条件，一个不满足。问问自己每种情况应该发生什么。然后按照伪代码逐一执行。

在我们的示例中，让我们考虑原价的两种情况：100 美元和 200 美元。我们期望第一个价格折扣 8 美元，第二个折扣 32 美元。

当原价为 100 时，条件 100 < 128 为真，我们得到

```
discount rate = 0.92
discounted price = 0.92 x 100 = 92
```

当原价为 200 时，条件 200 < 128 为假，且

```
discount rate = 0.84
discounted price = 0.84 x 200 = 168
```

在两种情况下，我们都得到了预期的答案。

### 步骤 7 在 Python 中组装 if 语句。

输入骨架

```
if :
else :
```

并按第 94 页的语法 3.1 所示填写。如果不需要，请省略 `else` 分支。

在我们的示例中，完整的语句是

```
if originalPrice < 128 :
    discountRate = 0.92
else :
    discountRate = 0.84
discountedPrice = discountRate * originalPrice
```

```
#
# Compute the discount for a given purchase.
#
# Obtain the original price.
originalPrice = float(input("Original price before discount: "))
# Determine the discount rate.
if originalPrice < 128 :
    discountRate = 0.92
else :
    discountRate = 0.84
# Compute and print the discount.
discountedPrice = discountRate * originalPrice
print("Discounted price: %.2f" % discountedPrice)
```

## 示例 3.1 提取中间字符

![](img/750b92790cdabe8df976962ba8bc905d_127_0.png)

**问题描述** 你的任务是从给定字符串中提取包含中间字符的字符串。例如，如果字符串是 "crate"，结果是字符串 "a"。但是，如果字符串的字母数为偶数，则提取中间两个字符。如果字符串是 "crates"，结果是 "at"。

### 步骤 1 确定分支条件。

我们需要对奇偶长度的字符串采取不同的操作。因此，条件是

**字符串的长度是否为奇数？**

在 Python 中，你使用除以 2 的余数来判断一个值是偶数还是奇数。然后测试变为

`len(string) % 2 == 1`

### 步骤 2 给出条件为真时需要执行的工作的伪代码。

我们需要找到中间字符的位置。如果长度为 5，则位置为 2。

|c | r | a | t | e|
|---|---|---|---|---|
|0 | 1 | 2 | 3 | 4|

一般来说，

`position = len(string) / 2 (with the remainder discarded)`
`result = string[position]`

### 步骤 3 给出条件 *不* 为真时需要执行的工作（如果有）的伪代码。

同样，我们需要找到中间字符的位置。如果长度为 6，则起始位置为 2，结束位置为 3。也就是说，我们会调用

`result = string[2] + string[3]`

|c | r | a | t | e | s|
|---|---|---|---|---|---|
|0 | 1 | 2 | 3 | 4 | 5|





一般而言，
position = len(string) / 2 - 1 [with the remainder discarded]
result = string[position] + string[position + 1]

### 步骤 4 双重检查关系运算符。

我们真的想要 len(string) % 2 == 1 吗？例如，当长度为 5 时，5 % 2 是 5 除以 2 的余数，即 1。一般来说，奇数除以 2 余 1。因此，我们的条件是正确的。

### 步骤 5 删除重复。

我们开发的语句如下：

```
if len(string) % 2 == 1
    position = len(string) / 2 [with remainder discarded]
    result = string[position]
Else
    position = len(string) / 2 - 1 [with remainder discarded]
    result = string[position] + string[position + 1]
```

每个分支中的第一条语句几乎相同。我们能让它们相同吗？可以，如果我们调整第二个分支中的位置：

```
if len(string) % 2 == 1
    position = len(string) / 2 [with remainder discarded]
    result = string[position]
Else
    position = len(string) / 2 [with remainder discarded]
    result = string[position - 1] + string[position]
```

现在我们可以将重复的计算移到 if 语句之外：

```
position = len(string) / 2 [with remainder discarded]
if len(string) % 2 == 1
    result = string[position]
Else
    result = string[position - 1] + string[position]
```

### 步骤 6 测试两个分支。

我们将使用一组不同的字符串进行测试。对于奇数长度字符串，考虑 "monitor"。我们得到

```
position = len(string) / 2 = 7 / 2 = 3 [with remainder discarded]
result = string[3] = "i"
```

对于偶数长度字符串 "monitors"，我们得到

```
position = len(string) / 2 = 4
result = string[3] + string[4] = "it"
```

### 步骤 7 在 Python 中组装 if 语句。

以下是完成的代码段。

```
position = len(string) // 2
if len(string) % 2 == 1:
    result = string[position]
else :
    result = string[position - 1] + string[position]
```

## 3.3 嵌套分支

当一个决策语句包含在另一个语句的分支内时，这些语句就是嵌套的。

通常有必要在另一个 if 语句内部包含一个 if 语句。这种安排称为嵌套语句集。

这里有一个典型的例子：在美国，根据纳税人的婚姻状况使用不同的税率。单身和已婚纳税人有不同的税率表。已婚纳税人将收入合并，并对总额缴纳税款。表 3 给出了税率计算，使用了 2008 纳税年度生效的税率表的简化版本。每个“税率档”适用不同的税率。在这个税率表中，第一个税率档的收入按 10% 征税，第二个税率档的收入按 25% 征税。每个税率档的收入限额取决于婚姻状况。

| 如果您的状态是单身且应纳税收入为 | 税额为 | 超过金额的 |
|---|---|---|
| 最多 $32,000 | 10% | $0 |
| 超过 $32,000 | $3,200 + 25% | $32,000 |
| 如果您的状态是已婚且应纳税收入为 | 税额为 | 超过金额的 |
| 最多 $64,000 | 10% | $0 |
| 超过 $64,000 | $6,400 + 25% | $64,000 |

对于具有多层决策的问题，需要嵌套决策。

现在，给定婚姻状况和收入数额，计算应缴税款。关键点是有两层决策。首先，您必须根据婚姻状况进行分支。然后，对于每种婚姻状况，您必须根据收入水平再进行一次分支。

两层决策过程在本节末尾的程序中体现为两层 if 语句。（有关流程图，请参见图 3。）理论上，嵌套可以超过两层。三层决策过程（首先按州，然后按婚姻状况，然后按收入水平）需要三层嵌套。

![](img/750b92790cdabe8df976962ba8bc905d_129_0.png)

计算所得税需要多层决策。

### 图 3 所得税计算

![](img/750b92790cdabe8df976962ba8bc905d_130_0.png)

```
ch03/taxes.py
1 ##
2 # This program computes income taxes, using a simplified tax schedule.
3 #
4 #
5 # Initialize constant variables for the tax rates and rate limits.
6 RATE1 = 0.10
7 RATE2 = 0.25
8 RATE1_SINGLE_LIMIT = 32000.0
9 RATE1_MARRIED_LIMIT = 64000.0
10 #
11 # Read income and marital status.
12 income = float(input("Please enter your income: "))
13 maritalStatus = input("Please enter s for single, m for married: ")
14 #
15 # Compute taxes due.
16 tax1 = 0.0
17 tax2 = 0.0
18
19 if maritalStatus == "s" :
20     if income <= RATE1_SINGLE_LIMIT :
21         tax1 = RATE1 * income
22     else :
23         tax1 = RATE1 * RATE1_SINGLE_LIMIT
24         tax2 = RATE2 * (income - RATE1_SINGLE_LIMIT)
25 else :
26     if income <= RATE1_MARRIED_LIMIT :
27         tax1 = RATE1 * income
28     else :
29         tax1 = RATE1 * RATE1_MARRIED_LIMIT
30         tax2 = RATE2 * (income - RATE1_MARRIED_LIMIT)
31
32 totalTax = tax1 + tax2
33
34 # Print the results.
35 print("The tax is %.2f" % totalTax)
```

### 程序运行

```
Please enter your income: 80000
Please enter s for single, m for married: m
The tax is $10400.00
```

- 12. 单身纳税人在收入为 $32,000 时缴纳的税额是多少？
- 13. 如果第一个嵌套 if 语句从 `if income <= RATE1_SINGLE_LIMIT :` 改为 `if income < RATE1_SINGLE_LIMIT :`，该金额会改变吗？
- 14. 假设 Harry 和 Sally 每人每年收入 $40,000。如果他们结婚，能节省税款吗？
- 15. 有些人反对高收入适用更高税率，声称努力工作加薪后，税后收入可能会减少。这个论点有什么缺陷？

### 练习

现在您可以尝试本章末尾的练习：R3.9、P3.20、P3.23。

### 编程提示 3.2

### 手动跟踪

了解程序是否正确运行的一种非常有用的技术称为手动跟踪。您可以在纸上模拟程序的活动。您可以将此方法与伪代码或 Python 代码一起使用。

准备一张索引卡、一张鸡尾酒餐巾纸，或任何触手可及的纸张。为每个变量设置一列。准备好程序代码。使用标记（例如回形针）来标记当前语句。在脑中逐条执行语句。每当变量的值发生变化时，划掉旧值，并在旧值下方写入新值。

让我们使用程序运行后的输入来跟踪第 107 页的 taxes.py 程序。在第 12 行和第 13 行，income 和 maritalStatus 由输入语句初始化。

```
5 # Initialize constant variables for the tax rates and rate limits.
6 RATE1 = 0.10
7 RATE2 = 0.25
8 RATE1_SINGLE_LIMIT = 32000.0
9 RATE1_MARRIED_LIMIT = 64000.0
10
11 # Read input and marital status.
12 income = float(input("Please enter your income: "))
13 maritalStatus = input("Please enter s for single, m for married: ")
```

在第 16 行和第 17 行，tax1 和 tax2 被初始化为 0.0。

```
16 tax1 = 0.0
17 tax2 = 0.0
```

![](img/750b92790cdabe8df976962ba8bc905d_131_0.png)

| tax1 | tax2 | income | 婚姻状态 |
|---|---|---|---|
| | | $80000 | m |

| tax1 | tax2 | income | 婚姻状态 |
|---|---|---|---|
| 0 | 0 | $80000 | m |

因为 maritalStatus 不是 "s"，我们进入外部 if 语句的 else 分支（第 25 行）。

```
19 if maritalStatus == "s":
20     if income <= RATE1_SINGLE_LIMIT :
21         tax1 = RATE1 * income
22     else :
23         tax1 = RATE1 * RATE1_SINGLE_LIMIT
24         tax2 = RATE2 * (income - RATE1_SINGLE_LIMIT)
25 else :
```

因为 income 不小于等于 64000，我们进入内部 if 语句的 else 分支（第 28 行）。

```
26     if income <= RATE1_MARRIED_LIMIT :
27         tax1 = RATE1 * income
28     else :
29         tax1 = RATE1 * RATE1_MARRIED_LIMIT
30         tax2 = RATE2 * (income - RATE1_MARRIED_LIMIT)
```

tax1 和 tax2 的值被更新。

```
28     else :
29         tax1 = RATE1 * RATE1_MARRIED_LIMIT
30         tax2 = RATE2 * (income - RATE1_MARRIED_LIMIT)
```

| tax1 | tax2 | income | 婚姻状态 |
| :--- | :--- | :--- | :--- |
| ∅ | ∅ | 80000 | m |
| 6400 | 4000 | | |

计算并打印总税额 totalTax。然后程序结束。

```
32 totalTax = tax1 + tax2
33 print("The tax is %.2f" % totalTax)
```

| tax1 | tax2 | income | 婚姻状态 | 总税额 |
| :--- | :--- | :--- | :--- | :--- |
| ∅ | ∅ | 80000 | m | |
| 6400 | 4000 | | | 10400 |

因为程序跟踪显示预期输出（$10,400），它成功证明了该测试用例运行正确。

## 3.4 多重选择

> 多个 if 语句可以组合起来评估复杂的决策。

在第 3.1 节中，您学习了如何使用 if 语句编程双向分支。在许多情况下，存在超过两种情况。在本节中，您将看到如何实现具有多重选择的决策。例如，考虑一个显示地震影响的程序，按里氏震级测量（参见表 4）。

> 1989 年洛马普里塔地震损坏了旧金山海湾大桥并摧毁了许多建筑物，里氏震级为 7.1。

![](img/750b92790cdabe8df976962ba8bc905d_132_0.png)

| 数值 | 影响 |
| :--- | :--- |
| 8 | 大多数建筑物倒塌 |
| 7 | 许多建筑物被摧毁 |
| 6 | 许多建筑物严重受损，一些倒塌 |
| 4.5 | 建造粗糙的建筑物受损 |





里氏震级是衡量地震强度的一种度量。震级每跨越一个阶梯，例如从 6.0 到 7.0，就表示地震强度增加十倍。

在此例中，共有五个分支：四个分支分别对应四种损坏描述，另一个分支对应无破坏的情况。图 4 展示了这个多分支语句的流程图。

你可以使用多个 if 语句来实现多个分支，如下所示：

```
if richter > 8.0 :
    print("Most structures fall")
else :
    if richter > 7.0 :
        print("Many buildings destroyed")
    else :
        if richter > 6.0 :
            print("Many buildings considerably damaged, some collapse")
        else :
            if richter > 4.5 :
                print("Damage to poorly constructed buildings")
            else :
                print("No destruction of buildings")
```

但这会变得难以阅读，并且随着分支数量的增加，由于所需的缩进，代码会越来越向右偏移。Python 提供了特殊的 elif 构造，用于创建包含多分支的 if 语句。使用 elif 语句，上述代码段可以重写为

```
if richter > 8.0 :
    print("Most structures fall")
elif richter > 7.0 :
    print("Many buildings destroyed")
elif richter > 6.0 :
    print("Many buildings considerably damaged, some collapse")
elif richter > 4.5 :
    print("Damage to poorly constructed buildings")
else :
    print("No destruction of buildings")
```

一旦四个测试中有一个成功，就会显示效果，且不再尝试进一步的测试。如果四种情况都不适用，则适用最终的 else 子句，并打印一条默认消息。

在这里，你必须对条件进行排序，并首先针对最大的临界值进行测试。

假设我们颠倒测试的顺序：

```
if richter > 4.5 : # Tests in wrong order
    print("Damage to poorly constructed buildings")
elif richter > 6.0 :
    print("Many buildings considerably damaged, some collapse")
elif richter > 7.0 :
    print("Many buildings destroyed")
elif richter > 8.0 :
    print("Most structures fall")
```

这行不通。假设 richter 的值为 7.1。该值至少为 4.5，匹配第一个情况。其他测试将永远不会被尝试。

补救方法是先测试更具体的条件。在这里，条件 richter > 8.0 比条件 richter > 7.0 更具体，而条件 richter > 4.5 比前两个条件都更通用（即，被更多值满足）。

使用多个 if 语句时，应在更具体的条件之后测试通用条件。

## 图 4
多个分支

![](img/750b92790cdabe8df976962ba8bc905d_134_0.png)

在此示例中，使用 if/elif 序列也很重要，而不仅仅是多个独立的 if 语句。请考虑这一系列独立测试。

```
if (richter > 8.0) : # Didn't use else
    print("Most structures fall")
elif richter > 7.0 :
    print("Many buildings destroyed")
elif richter > 6.0 :
    print("Many buildings considerably damaged, some collapse")
elif richter > 4.5 :
    print("Damage to poorly constructed buildings")
```

现在这些分支不再互斥。如果 richter 为 7.1，则最后三个测试都匹配，将打印三条消息。

给定里氏震级时，打印地震描述的完整程序如下所示。

```
ch03/earthquake.py

##
# This program prints a description of an earthquake, given the Richter scale magnitude.
#
#
# Obtain the user input.
richter = float(input("Enter a magnitude on the Richter scale: "))
#
# Print the description.
if richter > 8.0 :
    print("Most structures fall")
elif richter > 7.0 :
    print("Many buildings destroyed")
elif richter > 6.0 :
    print("Many buildings considerably damaged, some collapse")
elif richter > 4.5 :
    print("Damage to poorly constructed buildings")
else :
    print("No destruction of buildings")
```

![](img/750b92790cdabe8df976962ba8bc905d_135_0.png)

- 16. 在一个游戏程序中，玩家 A 和 B 的得分存储在变量 scoreA 和 scoreB 中。假设得分较大的玩家获胜，编写一个 if/elif 序列，打印出 "A won"、"B won" 或 "game tied"。

- 17. 编写一个包含三个分支的条件语句：如果 x 为正，则将 s 设为 1；如果 x 为负，则将 s 设为 -1；如果 x 为零，则将 s 设为 0。

- 18. 如何仅使用两个分支来完成自测 17 的任务？

- 19. 初学者有时会编写如下语句：
  ```
  if price > 100 :
      discountedPrice = price - 20
  elif price < 100 :
      discountedPrice = price - 10
  ```
  解释如何改进这段代码。

- 20. 假设用户在地震程序中输入 -1，将打印什么？

- 21. 假设我们希望地震程序检查用户是否输入了负数。你会在 if 语句中添加什么分支，以及在哪里添加？

**练习** 现在你可以尝试本章末尾的这些练习：R3.22、P3.9、P3.34。

## 3.5 问题求解：流程图

流程图由任务、输入/输出和决策元素组成。

你在本章前面已经见过流程图的示例。流程图展示了解决问题所需的决策和任务结构。当你需要解决复杂问题时，绘制流程图以可视化控制流是个好主意。基本流程图元素如图 5 所示。

## 图 5 流程图元素

![](img/750b92790cdabe8df976962ba8bc905d_136_0.png)

> 决策的每个分支都可以包含任务和进一步的决策。

基本思想很简单。按应执行的顺序链接任务和输入/输出框。每当需要做出决策时，绘制一个带有两个结果的菱形（参见图 6）。
每个分支可以包含一系列任务，甚至还可以包含其他决策。如果一个值有多种选择，请按图 7 所示进行布局。
编写流程图时，你需要注意一个问题。不受约束的分支和合并可能导致“意大利面条代码”，即程序中可能路径的混乱网络。
避免意大利面条代码有一个简单的规则：永远不要将箭头指向另一个分支内部。
要理解这条规则，请考虑这个例子：在美国境内的运费为 5 美元，但运往夏威夷和阿拉斯加的运费为 10 美元。国际运费也是 10 美元。

> 永远不要将箭头指向另一个分支内部。

![](img/750b92790cdabe8df976962ba8bc905d_136_1.png)

## 图 6 具有两个结果的流程图

![](img/750b92790cdabe8df976962ba8bc905d_136_2.png)

## 图 7 具有多种选择的流程图

你可能会先绘制如下流程图：

![](img/750b92790cdabe8df976962ba8bc905d_137_0.png)

现在你可能会想重复使用“运费 = 10 美元”任务：

![](img/750b92790cdabe8df976962ba8bc905d_137_1.png)

不要这样做！红色箭头指向另一个分支内部。相反，添加另一个将运费设置为 10 美元的任务，如下所示：

![](img/750b92790cdabe8df976962ba8bc905d_137_2.png)

这样不仅可以避免意大利面条代码，而且也是更好的设计。未来，国际运输的费用可能与运往阿拉斯加和夏威夷的费用不同。

![](img/750b92790cdabe8df976962ba8bc905d_138_0.png)

流程图对于直观理解算法的流程非常有用。但是，当你添加更多细节时，它们会迅速变得庞大。此时，从流程图转换为伪代码是有意义的。

计算运费的完整程序如下所示。

## ch03/shipping.py

```
##
# A program to compute shipping costs.
#
# Obtain the user input.
country = input("Enter the country: ")
state = input("Enter the state or province: ")
# Compute the shipping cost.
shippingCost = 0.0
if country == "USA":
    if state == "AK" or state == "HI": # See Section 3.7 for the or operator
        shippingCost = 10.0
    else:
        shippingCost = 5.0
else :
    shippingCost = 10.0
# Print the results.
print("Shipping cost to %s, %s: $%.2f" % (state, country, shippingCost))
```

## 程序运行

```
Enter the country: USA
Enter the state or province: VA
Shipping cost to VA, USA: $5.00
```

![](img/750b92790cdabe8df976962ba8bc905d_138_1.png)

- 22. 为一个读取 temp 值并在其小于零时打印“Frozen”的程序绘制流程图。

- 23. 右侧流程图有什么问题？

- 24. 如何修复自测 23 的流程图？

- 25. 为一个读取 x 值的程序绘制流程图。如果 x 小于零，则打印“Error”。否则，打印其平方根。

![](img/750b92790cdabe8df976962ba8bc905d_138_2.png)





26. 为读取名为 temp 的值的程序绘制流程图。如果该值小于零，则打印 "Ice"。如果该值大于 100，则打印 "Steam"。否则，打印 "Liquid"。

Practice It 现在你可以尝试本章末尾的练习：R3.12、R3.13、R3.14。

## 计算机与社会 3.1 丹佛的行李处理系统

做出决策是任何计算机程序的重要组成部分。在帮助机场分拣行李的计算机系统中，这一点再明显不过了。在对行李识别代码进行排序后，系统会对物品进行分类，并将其路由到不同的传送带上。然后，人工操作员将物品放上卡车。几年前，当丹佛市建造一个巨大的机场时，他们决定让行李系统承包商更进一步。新系统的设计旨在用机器人小车取代人工操作员。不幸的是，该系统显然无法工作。它饱受机械问题的困扰，例如行李掉落到轨道上并卡住小车。同样令人担忧的是无休止的软件故障。小车在某些位置会无缘无故消失，而它们却需要在其他地方。

该机场原定于 1993 年开放，但由于没有正常运行的行李系统，开放时间推迟了一年多，期间承包商一直在尝试修复问题。承包商从未成功，最终安装了一个手动系统。延误使该市和航空公司损失了近十亿美元，而该承包商曾是美国领先的行李系统供应商，最终倒闭。显然，基于从未在小规模上尝试过的技术构建大型系统风险很大。随着机器人及其控制软件随时间不断改进，它们将在未来承担更大比例的行李处理工作。但这很可能是以渐进的方式发生的。

![](img/750b92790cdabe8df976962ba8bc905d_139_0.png)

丹佛机场原本拥有一个用于搬运行李的全自动系统，用机器人小车取代了人工操作员。不幸的是，该系统从未正常工作，并在机场开放前被拆除。

## 3.6 问题求解：测试用例

考虑如何测试第 3.3 节中的税务计算程序。当然，你无法尝试所有可能的婚姻状况和收入水平输入。即使你能，一一尝试也没有意义。如果程序能正确计算给定税率档中的一两个税额，那么我们就有充分理由相信所有金额都将正确。你的目标应是对所有决策点实现完全覆盖。以下是获取一套全面测试用例的计划：

> 你的程序中的每个分支都应由一个测试用例覆盖。

- 婚姻状况有两种可能性，每种状态有两个税率档，从而产生四个测试用例。
- 测试少量 *边界* 条件，例如处于两个税率档边界的收入，以及零收入。
- 如果你负责错误检查（将在第 3.9 节中讨论），还应测试无效输入，例如负收入。

列出测试用例和预期输出：

| 测试用例 | 预期输出 | 注释 |
| :--- | :--- | :--- |
| 30,000 s | $3,000 | 10% 税率档 |
| 72,000 s | 13,200 | 3200 + 40,000 的 25% |
| 50,000 w | 5,000 | 10% 税率档 |
| 104,000 w | 16,400 | 6,400 + 40,000 的 25% |
| 32,000 s | 3,200 | 边界情况 |
| 0 s | 0 | 边界情况 |

在开发一组测试用例时，拥有程序的流程图会很有帮助（参见第 3.5 节）。勾选每个有测试用例的分支。为每个决策的边界情况包含测试用例。例如，如果一个决策检查输入是否小于 100，则使用输入 100 进行测试。

在开始编码之前设计测试用例始终是个好主意。通过测试用例，你可以更好地理解即将实现的算法。

> 在实现程序之前设计测试用例是个好主意。

![](img/750b92790cdabe8df976962ba8bc905d_140_0.png)

- 27. 以第 93 页的图 1 为指导，按照第 3.6 节中描述的过程，为第 3.1 节中的 elevators.py 程序设计一组测试用例。
- 28. 第 102 页 How To 3.1 中的算法的一个边界测试用例是什么？预期输出是什么？
- 29. 以第 111 页的图 4 为指导，按照第 3.6 节中描述的过程，为第 3.3 节中的 earthquake.py 程序设计一组测试用例。
- 30. 假设你正在为一台医疗机器人设计程序的一部分，该机器人有一个传感器，返回 x 和 y 位置（以厘米为单位）。你需要检查传感器位置是在圆内、圆外还是在边界上（具体来说，距离边界小于 1 mm）。假设圆心为 (0, 0)，半径为 2 厘米。给出一组测试用例。

Practice It 现在你可以尝试本章末尾的练习：R3.15、R3.16。

## 编程提示 3.3 制定计划并为意外问题预留时间

商业软件以交付时间晚于承诺而臭名昭著。例如，微软最初承诺其 Windows Vista 操作系统将于 2003 年底推出，然后是 2005 年，然后是 2006 年 3 月；它最终于 2007 年 1 月发布。一些早期的承诺可能不切实际。让潜在客户期待产品即将上市符合微软的利益。如果客户知道实际交付日期，他们在此期间可能会转而使用其他产品。然而，毫无疑问，微软没有预见到其为自己设定的任务的全部复杂性。

微软可以推迟其产品的交付，但你可能做不到。作为学生或程序员，你应明智地管理时间并按时完成作业。你可能可以在截止日期前一天完成简单的编程练习，但看起来难度大两倍的作业可能会花费四倍的时间，因为更多事情可能出错。因此，每当开始编程项目时，你都应该制定计划。

![](img/750b92790cdabe8df976962ba8bc905d_140_1.png)

首先，现实地估计完成以下任务需要多少时间：

- 设计程序逻辑。
- 开发测试用例。
- 输入程序并修复语法错误。
- 测试和调试程序。

例如，对于收入税程序，我可能会估计设计需要一小时；开发测试用例需要 30 分钟；数据输入和修复语法错误需要一小时；测试和调试需要一小时。总共 3.5 小时。如果我每天在这个项目上工作两小时，将花费将近两天。

然后考虑可能出错的事情。你的电脑可能会宕机。你的电脑可能会故障。你可能会被计算机系统的问题难住。（这对初学者来说是一个特别重要的问题。仅仅因为要花时间找到懂得克服该问题的神奇命令的人，就为了一点小事浪费一天时间，这非常常见。）经验法则是，将你的估计时间翻倍。也就是说，你应该在截止日期前四天而不是两天开始。如果没有出错，太好了；你提前两天完成程序。当不可避免的问题发生时，你有一个时间缓冲，可以保护你免受尴尬和失败。

![](img/750b92790cdabe8df976962ba8bc905d_141_0.png)

## 3.7 布尔变量和运算符

布尔类型 bool 有两个值，False 和 True。

有时，你需要在程序的一个部分评估逻辑条件并在其他地方使用它。为了存储可以为真或假的条件，你使用布尔变量。布尔变量以数学家乔治·布尔（George Boole，1815–1864）命名，他是逻辑学研究的先驱。

在 Python 中，bool 数据类型恰好有两个值，分别表示为 False 和 True。这些值不是字符串或整数；它们是专门用于布尔变量的特殊值。以下是将变量设置为 true 的初始化：

```
failed = True
```

你可以在程序稍后使用该值来做出决策：

```
if failed : # Only executed if failed has been set to true ...
```

当你做出复杂决策时，通常需要组合布尔值。组合布尔条件的运算符称为布尔运算符。在 Python 中，and 运算符仅在两个条件都为真时才产生 True。or 运算符在至少一个条件为真时产生 True。

假设你编写一个处理温度值的程序，并想测试给定温度是否对应于液态水。（在海平面，水在 0 摄氏度结冰，在 100 摄氏度沸腾。）如果温度大于零且小于 100，则水是液态：

```
if temp > 0 and temp < 100 :
    print("Liquid")
```

![](img/750b92790cdabe8df976962ba8bc905d_141_1.png)





| A | B | A 和 B |
|---|---|---|
| True | True | True |
| True | False | False |
| False | True | False |
| False | False | False |

| A | B | A 或 B |
|---|---|---|
| True | True | True |
| True | False | True |
| False | True | True |
| False | False | False |

| A | 非 A |
|---|---|
| True | False |
| False | True |

图 8 布尔真值表

测试条件由两部分组成，通过 and 运算符连接。每一部分都是一个可以为 true 或 false 的布尔值。如果两个单独的表达式都为 true，则组合表达式为 true。如果任一表达式为 false，则结果也为 false（参见图 8）。

Python 有两个用于组合条件的布尔运算符：and 和 or。

布尔运算符 and 和 or 的优先级低于关系运算符。因此，您可以在布尔运算符的两侧编写关系表达式，而无需使用括号。例如，在表达式中

```
temp > 0 and temp < 100
```

表达式 temp > 0 和 temp < 100 会先被求值。然后 and 运算符组合结果。（附录 B 显示了 Python 运算符及其优先级的表格。）

相反，让我们测试一下在给定温度下水是否不是液态。当温度最多为 0 或至少为 100 时，就是这种情况。使用 or 运算符组合表达式：

```
if temp < 0 or temp >= 100 :
    print("not liquid")
```

图 9 显示了这些示例的流程图。

![](img/750b92790cdabe8df976962ba8bc905d_142_0.png)

图 9 and 和 or 组合的流程图

在冰岛的这个间歇泉处，您可以看到冰、液态水和蒸汽。

![](img/750b92790cdabe8df976962ba8bc905d_143_0.png)

要反转条件，请使用 not 运算符。

有时您需要使用 not 布尔运算符来 _反转_ 条件。not 运算符接受单个条件，如果该条件为 false 则求值为 True，如果条件为 true 则求值为 False。在此示例中，如果布尔变量 not frozen 的值为 False，则会产生输出：

```
if not frozen:
    print("Not frozen")
```

表 1 说明了求值布尔运算符的其他示例。以下程序演示了布尔表达式的使用。

## ch03/compare2.py

```
##
# This program demonstrates comparisons of numbers, using Boolean expressions.
#

x = float(input("Enter a number (such as 3.5 or 4.5): "))
y = float(input("Enter a second number: "))

if x == y:
    print("They are the same.")
else:
    if x > y:
        print("The first number is larger")
    else:
        print("The first number is smaller")

print("This statement is executed.")

if -0.01 < x - y and x - y < 0.01 :
    print("The numbers are close together")

if x == y + 1 or x == y - 1 :
    print("The numbers are one apart")

if x > 0 and y > 0 or x < 0 and y < 0 :
    print("The numbers have the same sign")
else :
    print("The numbers have different signs")
```

## 程序运行

```
Enter a number (such as 3.5 or 4.5): 3.25
Enter a second number: -1.02
The first number is larger
The numbers have different signs
```

## 表 5 布尔运算符示例

| 表达式 | 值 | 注释 |
| :--- | :--- | :--- |
| 0 < 200 and 200 < 100 | False | 仅第一个条件为 true。 |
| 0 < 200 or 200 < 100 | True | 第一个条件为 true。 |
| 0 < 200 or 100 < 200 | True | or 不是“二选一”的测试。如果两个条件都为 true，结果为 true。 |
| 0 < x and x < 100 or x == -1 | (0 < x and x < 100) or x == -1 | 该运算符的优先级高于 or 运算符（参见附录 B）。 |
| not (0 < 200) | False | 0 < 200 为 true，因此其否定为 false。 |
| frozen == True | frozen | 没有必要将布尔变量与 True 进行比较。 |
| frozen == False | not frozen | 使用 not 比与 False 比较更清晰。 |

![](img/750b92790cdabe8df976962ba8bc905d_144_0.png)

- 31. 假设 x 和 y 是两个整数。如何测试它们是否都为零？
- 32. 如何测试其中是否至少有一个为零？
- 33. 如何测试是否恰好有一个为零？
- 34. not not frozen 的值是多少？
- 35. 使用 bool 类型而不是字符串 “false”/“true” 或整数 0/1 有什么优势？

立即练习 现在您可以尝试本章末尾的练习：R3.29、P3.29。

### 常见错误 3.3

![](img/750b92790cdabe8df976962ba8bc905d_144_1.png)

## 混淆 and 和 or 条件

混淆 and 和 or 条件是一种出乎意料的常见错误。如果一个值至少为 0 且最多为 100，则它介于 0 和 100 之间。如果它小于 0 或大于 100，则它不在该范围内。没有金科玉律：您只需仔细思考。

通常 and 或 or 会明确说明，那么实现起来也不算太难。但有时表述不够明确。单独的条件通常以项目符号列表的形式清晰列出，但很少说明它们应如何组合。考虑这些申报纳税表的说明。如果以下任一条件为 true，您可以申报单身申报状态：

- 您从未结过婚。
- 您在纳税年度的最后一天已合法分居或离婚。
- 您已丧偶，且未再婚。

由于如果 *任何一个* 条件为 true 则测试通过，因此必须使用 or 组合条件。否则，相同的说明指出，如果以下所有五个条件都为 true，您可以使用更有利的“已婚联合申报”状态：

- 您的配偶去世不到两年，且您未再婚。
- 您有一个可以作为受赡养人申报的子女。
- 该子女在整个纳税年度都住在您家中。
- 您为该子女的家庭开支支付了超过一半的费用。
- 您在配偶去世的那一年与配偶共同申报了报税表。

由于测试通过需要所有条件都为 true，因此必须使用 and 运算符组合它们。

![](img/750b92790cdabe8df976962ba8bc905d_145_0.png)

## 可读性

程序不仅仅是供计算机执行的指令。程序实现了算法，并且通常会被其他人阅读。因此，您的程序不仅要正确，还要易于他人阅读。虽然许多程序员只关注代码的可读布局，但语法的选择也会影响可读性。

为了帮助编写可读代码，您在逻辑表达式中永远不应与布尔字面量（True 或 False）进行比较。例如，考虑此 if 语句中的表达式：

```
if frozen == False :
    print("Not frozen")
```

阅读此代码的人可能会困惑于什么条件会导致执行 if 语句。相反，您应该使用更可接受的形式

```
if not frozen :
    print("Not frozen")
```

这更易于阅读，并明确说明了条件。

为包含布尔值的变量选择适当的名称也很重要。选择 done 或 valid 这样的名称，以便在变量设置为 True 或 False 时清楚应采取什么操作。

![](img/750b92790cdabe8df976962ba8bc905d_145_1.png)

## 链式关系运算符

在数学中，组合多个关系运算符来将变量与多个值进行比较是非常常见的。例如，考虑表达式

```
0 <= value <= 100
```

Python 也允许您以这种方式链式使用关系运算符。在求值表达式时，Python 解释器会自动插入布尔运算符 and 以形成两个独立的关系表达式

```
value >= 0 and value <= 100
```

关系运算符可以任意链式使用。例如，表达式 a < x > b 完全合法。它与 a < x and x > b 的含义相同。换句话说，x 必须同时大于 a 和 b。

大多数编程语言不允许以这种方式组合多个关系运算符；它们需要显式的布尔运算符。因此，在刚开始学习编程时，显式插入布尔运算符是一种良好的做法。这样，如果您稍后需要更改



## 布尔运算符的短路求值

The and 和 or 运算符采用短路求值方式计算。换句话说，逻辑表达式从左到右求值，一旦确定真值，求值即停止。在对 and 求值时，如果第一个条件为假，则不会对第二个条件求值，因为第二个测试的结果无关紧要。

> The and 和 or 运算符采用短路求值方式计算：一旦确定真值，就不再对进一步的条件求值。

例如，考虑表达式 quantity > 0 and price / quantity < 10

假设 quantity 的值为零。那么测试 quantity > 0 失败，第二个测试不会被尝试。这倒也好，因为除以零是非法的。

同样地，当 or 表达式的第一个条件为真时，其余部分不会被求值，因为结果必定为真。

![](img/750b92790cdabe8df976962ba8bc905d_146_0.png)

在短路中，电流沿着电阻最小的路径流动。同样，短路求值采用最快路径来计算布尔表达式的结果。

## 德摩根定律

人类通常很难理解应用于 and/或 表达式的 not 运算符的逻辑条件。德摩根定律以逻辑学家奥古斯都·德摩根（Augustus De Morgan，1806–1871）命名，可用于简化这些布尔表达式。

假设我们想在不向美国本土运送时收取更高的运费。

```
if not (country == "USA" and state != "AK" and state != "HI") :
    shipping_charge = 20.00
```

这个测试有点复杂，你需要仔细理清逻辑。当国家不是美国且州不是阿拉斯加且州不是夏威夷为假时，则收取 20.00 美元。嗯？有些人不会被这段代码弄糊涂，这也是不真实的。

计算机不在乎，但需要人类程序员来编写和维护代码。因此，了解如何简化此类条件很有用。

德摩根定律有两种形式：一种用于 and 表达式的否定，另一种用于 or 表达式的否定：

| 表达式 | 等价形式 |
|---|---|
| not (A and B) | 等同于 not A or not B |
| not (A or B) | 等同于 not A and not B |

> 德摩根定律告诉你如何否定 and 和 or 条件。

请特别注意，通过将 not 向内移动，and 和 or 运算符会被反转。例如，“该州是阿拉斯加或夏威夷”的否定，

not (state == "AK" or state == "HI")
即“该州不是阿拉斯加且不是夏威夷”：
state != "AK" and state != "HI"

现在将该定律应用于我们的运费计算：
not (country == "USA" and state != "AK" and state != "HI")
等价于
not (country == "USA") or not (state != "AK") or not (state != "HI")
因为双重否定相抵，结果是更简单的测试
country == "USA" or state == "AK" or state == "HI"
换句话说，当目的地在美国境外，或是阿拉斯加或夏威夷时，适用更高的运费。
要简化带有 *和* 或 *或* 表达式否定的条件，通常最好应用德摩根定律将否定移至最内层。

## 3.8 分析字符串

使用 `in` 运算符来测试一个字符串是否出现在另一个字符串中。

有时有必要确定字符串是否包含给定的子字符串。也就是说，一个字符串包含另一个字符串的精确匹配。给定以下代码片段，
name = "John Wayne"
表达式
"Way" in name
返回 True，因为子字符串 "Way" 出现在变量 name 存储的字符串中。Python 还提供 `in` 运算符的逆运算 not in：
if "-" not in name:
    print("The name does not contain a hyphen.")

有时我们不仅需要确定字符串是否包含给定的子字符串，还需要确定字符串是以该子字符串开头还是结尾。例如，假设给定一个文件名，需要确保它具有正确的扩展名。
if filename.endswith(".html"):
    print("This is an HTML file.")
`endswith` 字符串方法应用于 `filename` 存储的字符串，如果字符串以子字符串 ".html" 结尾则返回 True，否则返回 False。表 6 描述了可用于测试子字符串的其他字符串方法。

| 操作 | 描述 |
|---|---|
| `substring in s` | 如果字符串 s 包含 substring，则返回 True，否则返回 False。 |
| `s.count(substring)` | 返回子字符串在字符串 s 中出现的非重叠次数。 |
| `s.endswith(substring)` | 如果字符串 s 以子字符串结尾，则返回 True，否则返回 False。 |
| `s.find(substring)` | 返回子字符串在字符串 s 中开始的最低索引，如果未找到子字符串，则返回 -1。 |
| `s.startswith(substring)` | 如果字符串 s 以子字符串开头，则返回 True，否则返回 False。 |

| 方法 | 描述 |
| :--- | :--- |
| `s.isalnum()` | 如果字符串 s 仅由字母或数字组成且至少包含一个字符，则返回 True，否则返回 False。 |
| `s.isalpha()` | 如果字符串 s 仅由字母组成且至少包含一个字符，则返回 True，否则返回 False。 |
| `s.isdigit()` | 如果字符串 s 仅由数字组成且至少包含一个字符，则返回 True，否则返回 False。 |
| `s.islower()` | 如果字符串 s 至少包含一个字母且字符串中的所有字母均为小写，则返回 True，否则返回 False。 |
| `s.isspace()` | 如果字符串 s 仅由空白字符（空格、换行符、制表符）组成且至少包含一个字符，则返回 True，否则返回 False。 |
| `s.isupper()` | 如果字符串 s 至少包含一个字母且字符串中的所有字母均为大写，则返回 True，否则返回 False。 |

我们还可以检查字符串以测试特定特征。例如，`islower` 字符串方法检查字符串并确定字符串中的所有字母是否为小写。代码片段

```
line = "Four score and seven years ago"
if line.islower() :
    print("The string contains only lowercase letters.")
else :
    print("The string also contains uppercase letters.")
```

输出

The string also contains uppercase letters.

因为 `line` 中的字符串以大写字母开头。如果字符串包含非字母，则将忽略它们且不影响布尔结果。但是，如果我们需要确定字符串是否仅包含字母表中的字母呢？也有一个字符串方法可用于此。

```
if line.isalpha() :
    print("The string is valid.")
else :
    print("The string must contain only upper and lowercase letters.")
```

Python 提供了几个用于测试特定特征的字符串方法，如表 7 所述。表 8 总结了如何在 Python 中比较和检查字符串。

## 表 8 比较和分析字符串

| 表达式 | 值 | 注释 |
|---|---|---|
| "John" == "John" | True | == 也用于测试两个字符串的相等性。 |
| "John" == "john" | False | 要使两个字符串相等，它们必须完全相同。大写 "J" 不等于小写 "j"。 |
| "John" < "John" | False | 基于字符串的字典序，大写 "J" 排在小写 "j" 之前，因此字符串 "john" 紧随字符串 "John" 之后。参见第 101 页的专题 3.2。 |
| "john" in "John Johnson" | False | 子字符串 "john" 必须精确匹配。 |
| name = "John Johnson" "ho" not in name | True | 字符串不包含子字符串 "ho"。 |
| name.count("oh") | 2 | 计数中包含所有非重叠子字符串。 |
| name.find("oh") | 1 | 查找第一个子字符串出现的位置或字符串索引。 |
| name.find("ho") | -1 | 字符串不包含子字符串 ho。 |
| name.startswith("John") | False | 字符串以 "John" 开头，但大写 "J" 不匹配小写 "j"。 |
| name.isspace() | False | 字符串包含非空白字符。 |
| name.isalnum() | False | 字符串还包含空格。 |
| "1729".isdigit() | True | 字符串仅包含数字字符。 |
| "-1729".isdigit() | False | 负号不是数字。 |

以下程序演示了用于检查子字符串的运算符和方法的用法。

```
ch03/substrings.py

##
# This program demonstrates the various string methods that test substrings.
#
# Obtain a string and substring from the user.
theString = input("Enter a string: ")
theSubString = input("Enter a substring: ")

if theSubString in theString :
   print("The string does contain the substring.")

howMany = theString.count(theSubString)
print(" It contains", howMany, "instance(s)")
where = theString.find(theSubString)
print(" The first occurrence starts at position", where)
```



```python
if theString.startswith(theSubString) :
    print(" The string starts with the substring.")
else :
    print(" The string does not start with the substring.")

if theString.endswith(theSubString) :
    print(" The string ends with the substring.")
else :
    print(" The string does not end with the substring.")

else :
    print("The string does not contain the substring.")
```

### 程序运行

输入一个字符串：The itsy bitsy spider went up the water spout
输入一个子字符串：itsy
该字符串包含子字符串。
它包含 2 个实例
第一次出现从位置 4 开始
该字符串不以子字符串开头。
该字符串不以子字符串结尾。

![](img/750b92790cdabe8df976962ba8bc905d_150_0.png)

- 36. 如何确定字符串中包含的空格数量？
- 37. 如何测试字符串的第一个字符是否为大写字母？
- 38. 考虑以下语句
- userStr = "A test question."
- index = userStr.find('u')
- index 的值是多少？
- 39. 假设变量 userStr 包含字符串 "Monty Python"，执行以下代码后打印什么？
- print(userStr.isalpha())
- 40. 假设 userStr 包含一个字符串。如何测试该字符串是否只包含小写字母？
- 41. 如何测试文件名（作为字符串给出）是否具有扩展名 ".jpg" 或 ".jpeg"？

**练习它** 现在你可以尝试本章末尾的这些练习：P3.17, P3.19.

## 3.9 应用：输入验证

if 语句的一个重要应用是输入验证。每当你的程序接受用户输入时，你需要在将用户提供的值用于计算之前，确保它们是有效的。

就像质量控制工人一样，你希望在处理用户输入之前确保其正确。

![](img/750b92790cdabe8df976962ba8bc905d_151_0.png)

考虑第 94 页的电梯模拟程序。假设电梯面板上有标记为 1 到 20（但不包括 13）的按钮。以下是非法输入：

- 数字 13
- 零或负数
- 大于 20 的数字
- 不是数字序列的输入，例如 five

在这些情况下，我们都希望给出错误消息并退出程序。防止输入 13 很简单：

```
if floor == 13 :
    print("Error: There is no thirteenth floor.")
```

如果用户提供的输入不在预期范围内，打印错误消息且不处理输入。

以下是如何确保用户不会输入超出有效范围的数字：

```
if floor < 0 or floor > 20 :
    print("Error: The floor must be between 1 and 20.")
```

然而，处理不是有效整数的输入是一个更严重的问题。当语句

```
floor = int(input("Floor: "))
```

执行时，如果用户输入的不是整数（例如 five），则变量 floor 未被设置。相反，会发生运行时异常并终止程序。需要 Python 的异常机制来帮助验证整数和浮点数值。我们将在第 7 章中介绍更高级的输入验证，届时将详细讲解异常。

以下是带有输入验证的修订版电梯模拟程序：

```
ch03/elevatorsim2.py
1 ## This program simulates an elevator panel that skips the 13th floor,
2 # checking for input errors.
3 #
4 #
5 #
6 # Obtain the floor number from the user as an integer.
7 floor = int(input("Floor: "))
8 #
9 # Make sure the user input is valid.
10 if floor == 13 :
11     print("Error: There is no thirteenth floor.")
12 elif floor < 0 or floor > 20 :
13     print("Error: The floor must be between 1 and 20.")
14 else :
15     # Now we know that the input is valid.
16     actualFloor = floor
if floor > 13 :
    actualFloor = floor - 1

print("The elevator will travel to the actual floor", actualFloor)
```

### 程序运行

```
Floor: 13
Error: There is no thirteenth floor.
```

提示用户输入字符以执行某个操作或指定某个条件的程序也非常常见。考虑第 3.3 节中的所得税计算程序。系统提示用户输入婚姻状态，并要求输入一个字母

```
maritalStatus = input("Please enter s for single, m for married: ")
```

请注意对小写字母的规定。但是，用户经常会不小心输入大写字母，或者因为大写锁定键打开而输入大写字母。与其将其标记为错误，不如允许用户输入大写或小写字母。在验证用户输入时，我们必须同时比较两种情况：

```
if maritalStatus == "s" or maritalStatus == "S" :
    Process the data for single status
elif maritalStatus == "m" or maritalStatus == "M" :
    Process the data for married status
else :
    print("Error: the marital status must be either s or m.")
```

单字母输入很容易通过简单地同时比较大写和小写字母来验证。但是，如果要求用户输入多字母代码怎么办？例如，在运费计算程序中，用户被要求输入国家和州或省的代码。在程序的原始版本中，我们只将用户输入与代码的大写版本进行比较：

```
if country == "USA" :
    if state == "AK" or state == "HI" :
```

用户使用小写字母或大小写混合输入多字母代码并不罕见。将输入与所有可能的大小写字母组合进行比较会很乏味。相反，我们可以先将用户输入转换为全大写或全小写字母，然后再与单一版本进行比较。可以使用 lower 或 upper 字符串方法来完成此操作。

```
state = input("Enter the state or province: ")
state = state.upper()
country = input("Enter the country: ")
country = country.upper()
if country == "USA" :
    if state == "AK" or state == "HI" :
        Compute the shipping cost.
```

![](img/750b92790cdabe8df976962ba8bc905d_152_0.png)

- 42. 在 elevatorsim2.py 程序中，当输入为
- a. 100？
- b. -1？
- c. 20？
- d. thirteen？

43. 你的任务是重写 elevatorsim2.py 程序的第 10–13 行，使其只有一个带有复杂条件的 if 语句。条件是什么？
```
if ... :
    print("Error: Invalid floor number")
```

44. 在福尔摩斯故事《苏塞克斯吸血鬼的冒险》中，这位无与伦比的侦探说过这样的话：“Matilda Briggs 不是一个年轻女子的名字，沃森，…… 那是一艘与苏门答腊巨鼠相关的船，一个世界尚未准备好听闻的故事。”一百多年后，研究人员在印度尼西亚西部新几内亚发现了巨鼠。
假设你负责编写一个处理鼠体重量的程序。它包含以下语句
```
weightStr = input("Enter weight in kg: ")
weight = float(weightStr)
```
你应该提供哪些输入检查？

![](img/750b92790cdabe8df976962ba8bc905d_153_0.png)

处理输入时，你希望拒绝过大的值。但是，多大才算太大？在西部新几内亚发现的这些巨鼠大约是城市老鼠的五倍大。

45. 运行以下测试程序并在提示符处提供输入 2 和 three。会发生什么？为什么？
```
intStr = input("Enter an integer: ")
m = int(intStr)
intStr = input("Enter another integer: ")
n = int(intStr)
print(m, n)
```

**练习它**
现在你可以尝试本章末尾的这些练习：R3.3, R3.31, P3.11.

## 专题 3.6

### 终止程序

在基于文本的程序（没有图形用户界面的程序）中，如果用户输入无效输入，通常会中止程序。如我们在正文中所见，我们检查用户输入，只有在提供有效输入时才处理数据。这需要使用 if/elif/else 语句，仅在输入有效时处理数据。这在输入值只检查一次的小程序中工作良好。但在较大的程序中，我们可能需要在多个位置检查输入值。与其每次使用输入值时都要验证并显示错误消息，不如只验证一次输入，并在输入无效数据时立即中止程序。

sys 标准库模块中定义的 exit 函数在执行时会立即中止程序。程序中止前可以在终端显示一条可选消息。

```
from sys import exit

if not (userResponse == "n" or userResponse == "y") :
    exit("Error: you must enter either n or y.")
```

当用作输入验证过程的一部分时，此函数可用于在发生错误时中止程序，并构建更清晰、更易读的代码。





## 图形程序中的文本输入

在使用 graphics 模块的程序中，可以像在任何其他 Python 程序中一样读取和验证用户输入。只需在调用 wait 方法之前调用 input 函数。例如，

```
from graphics import GraphicsWindow
from sys import exit
win = GraphicsWindow()
canvas = win.canvas()
x = int(input("Please enter the x coordinate: "))
y = int(input("Please enter the y coordinate: "))
if x < 0 or y < 0:
    exit("Error: x and y must be >= 0.")
canvas.drawOval(x - 5, y - 5, 10, 10)
win.wait()
```

示例 3.2 展示了一个带有输入验证的更复杂的图形应用程序。

### 相交圆

![](img/750b92790cdabe8df976962ba8bc905d_154_0.png)

**问题描述** 开发一个图形程序，绘制两个圆，每个圆由其中心和半径定义，并确定这两个圆是否相交。

给定两个圆，每个圆由一个中心点和半径定义，我们可以确定它们是否相交。

![](img/750b92790cdabe8df976962ba8bc905d_154_1.png)

两个圆可能在一个点相交，在两个点相交，或者在两个圆重合时在无限多个点相交。如果圆不相交，一个圆可能完全包含在另一个圆内，或者两个圆可能完全分离。

你的任务是编写一个图形程序，从用户那里获取两个圆的参数，并在图形窗口中绘制每个圆，并显示一条报告圆是否相交的消息。每个圆应在用户输入其参数并由程序验证后立即绘制。结果消息应水平居中显示在窗口底部，并应为以下之一：

- 两个圆完全分离。
- 一个圆包含在另一个圆内。
- 两个圆在一个点相交。
- 两个圆重合。
- 两个圆在两个点相交。

每个圆的中心应位于图形窗口内，半径应至少为 5 像素。

### 步骤 1 确定从用户提取的数据和适当的输入验证测试。

为了定义和绘制一个圆，用户必须输入中心点的 x 和 y 坐标以及半径。因为圆将使用 graphics 模块在图形窗口中绘制，这些参数必须是整数。

从用户提取的数据必须经过验证，以确保圆在窗口中可见且足够大以供查看。图形窗口的大小可以在创建时指定。

```
WIN_WIDTH = 500
WIN_HEIGHT = 500
win = GraphicsWindow(WIN_WIDTH, WIN_HEIGHT)
```

用于创建窗口的常量变量也可用于验证中心坐标。每组输入所需的验证测试包括

- 如果 x < 0 或 x > WIN_WIDTH 或 y < 0 或 y > WIN_HEIGHT
- 退出程序并指示中心坐标无效。
- 如果半径 < MIN_RADIUS
- 退出程序并指示半径大小无效。

### 步骤 2 绘制圆。

graphics 模块不定义绘制圆的方法。但它确实定义了 drawOval 方法：

```
canvas.drawOval(x, y, width, height)
```

此方法需要包围椭圆的边界框的左上角坐标和尺寸（宽度和高度）。

![](img/750b92790cdabe8df976962ba8bc905d_155_0.png)

要绘制圆，我们对宽度和高度参数使用相同的值。这将是圆的直径。作为提醒，圆的直径是其半径的两倍：

```
diameter = 2 x radius
```

因为用户输入圆中心的 x 和 y 坐标，我们需要计算边界框左上角的坐标。

![](img/750b92790cdabe8df976962ba8bc905d_155_1.png)

这很简单，因为圆中心与边界框顶部或圆中心与边界框左侧之间的距离等于圆的半径。

左侧 - centerX - 半径
顶部 - centerY - 半径

### 步骤 3 确定两个圆是否相交。

要确定两个圆是否相交，我们必须计算两个中心点之间的欧几里得距离

$d = \sqrt{(x_1 - x_0)^2 + (y_1 - y_0)^2}$

并按如下方式将其与两个圆的半径进行比较：

- 如果 d > r0 + r1，两个圆不相交且完全分离。
- 如果 d < |r0 - r1|，两个圆不相交且一个包含在另一个内。
- 如果 d = r0 + r1，两个圆在一个点相交。
- 如果 d = 0 且 r0 = r1，两个圆重合。
- 否则，两个圆在两个点相交。

有了这个解释，数学条件可以轻松转换为算法形式，以选择适当的消息。

```
Set dist to the Euclidean distance between the two center points.
If dist > r0 + r1
    Set message to "The circles are completely separate."
Else If dist < abs(r0 - r1)
    Set message to "One circle is contained within the other."
Else If dist == r0 + r1,
    Set message to "The circles intersect at a single point."
Else if dist == 0 and r0 == r1
    Set message to "The circles are coincident."
Else
    Set message to "The circles intersect at two points."
```

### 步骤 4 确定消息在图形窗口中的绘制位置。

消息必须水平居中显示在图形窗口底部。drawText() 方法在给定点周围绘制居中的文本。对于 y 坐标，距窗口底部 15 像素是一个不错的位置。对于 x 坐标，我们需要窗口水平中心的坐标。由于之前为窗口大小定义了常量变量，指定文本位置相当简单：

```
canvas.drawText(WIN_WIDTH / 2, WIN_HEIGHT - 15)
```

### 步骤 5 在 Python 中实现你的解决方案。

完整的程序如下所示：

# ch03/circles.py

```
##
# Draws and determines if two circles intersect. The parameters of both
# circles are obtained from the user.
#
from graphics import GraphicsWindow
from math import sqrt
from sys import exit
#
# Define constant variables.
MIN_RADIUS = 5
WIN_WIDTH = 500
WIN_HEIGHT = 500

# Create the graphics window and get the canvas.
win = GraphicsWindow(WIN_WIDTH, WIN_HEIGHT)
canvas = win.canvas()

# Obtain the parameters of the first circle.
print("Enter parameters for the first circle:")
x0 = int(input(" x-coord: "))
y0 = int(input(" y-coord: "))
if x0 < 0 or x0 > WIN_WIDTH or y0 < 0 or y0 > WIN_HEIGHT:
    print("Error: the center of the circle must be within the area of the window.")
    exit("Error: the center of the circle must be within the area of the window.")

r0 = int(input(" radius: "))
if r0 < MIN_RADIUS:
    print("Error: the radius must be > ", MIN_RADIUS)
    exit("Error: the radius must be > ", MIN_RADIUS)

# Draw the first circle.
canvas.setOutline("blue")
canvas.drawOval(x0 - r0, y0 - r0, 2 * r0, 2 * r0)

# Obtain the parameters of the second circle.
print("Enter parameters for the second circle:")
x1 = int(input(" x-coord: "))
y1 = int(input(" y-coord: "))
if x1 < 0 or x1 > WIN_WIDTH or y1 < 0 or y1 > WIN_HEIGHT:
    print("Error: the center of the circle must be within the area of the window.")
    exit("Error: the center of the circle must be within the area of the window.")

r1 = int(input(" radius: "))
if r1 < MIN_RADIUS:
    print("Error: the radius must be > ", MIN_RADIUS)
    exit("Error: the radius must be > ", MIN_RADIUS)

# Draw the second circle.
canvas.setOutline("red")
canvas.drawOval(x1 - r1, y1 - r1, 2 * r1, 2 * r1)

# Determine if the two circles intersect and select appropriate message.
dist = sqrt((x1 - x0) ** 2 + (y1 - y0) ** 2)

if dist > r0 + r1:
    message = "The circles are completely separate."
elif dist < abs(r0 - r1):
    message = "One circle is contained within the other."
elif dist == r0 + r1:
    message = "The circles intersect at a single point."
elif dist == 0 and r0 == r1:
    message = "The circles are coincident."
else:
    message = "The circles intersect at two points."

# Display the result at the bottom of the graphics window.
canvas.setOutline("black")
canvas.drawText(WIN_WIDTH // 2, WIN_HEIGHT - 15, message)

# Wait until the user closes the window.
win.wait()
```





## 计算与社会 3.2 人工智能

When one uses a sophisticated computer program such as a tax preparation package, some intelligence is bound to be attributed to the computer. The computer tasks that are routine and make computations that we find a mental challenge. After all, if doing one's taxes were easy, we wouldn't need a computer to do it for us.

As programmers, however, we know that all this apparent intelligence is an illusion. Human programmers have carefully "couched" the software in possible scenarios, and it simply replays those canned decisions that were programmed into it.

Would it be possible to write computer programs that are genuinely intelligent in some sense? From the earliest days of computing, there was a sense that the human brain might be nothing but an immense computer, and that it might well imitate some processes that computers use to imitate some processes of human thought. Serious research into artificial intelligence began in the mid-1950s, and the first twenty years brought some impressive successes. Programs that play chess—surely an activity that appears to require remarkable intellectual power—eventually became good enough to routinely beat all but the best human players. As far back as 1975, an expert system program called Mycin gained fame for being better at diagnosing meningitis in patients than the average physician.

However, there were serious setbacks as well. From 1982 to 1992, the Japanese government embarked on a massive research project, funded at over 40 billion Japanese yen. It was known as the Fifth-Generation Project. Its goal was to develop new hardware and software to greatly improve the performance of expert system software. At its outset, the project created fear in other countries that the Japanese computer industry was about to leapfrog the rest of the world in the field. However, the end results were disappointing and did little to bring artificial intelligence applications to market.

From the very outset, one of the stated goals of the AI community was to produce software that could translate from one language to another, for example from English to Russian. That undertaking proved to be enormously complicated. Human language appears to be much more subtle and intertwoven with the human experience than had originally been thought. Even the grammar-checking tools that come with word-processing programs are often more of a gimmick than a useful tool, and analyzing grammar is just the first step in translating sentences.

The CYC (from encyclopedia) project, started by Douglas Lenat in 1984, to codify the implicit assumptions that underlie human speech and writing. The team members started by asking themselves what commonsense facts and what commonsense acts are necessary to actually understand the sentences. For example, consider the sentence, "Last fall she enrolled in Michigan State." The reader automatically realizes that "fall" is not related to falling down in this context, but refers to the season. While there is a state of Michigan, here Michigan State denotes the university. A precise computer program has none of this knowledge. The goal of the CYC project is to extract and store the requisite facts; that is, (1) people enroll in universities; (2) Michigan State is a named university; (3) universities are named as X State Universities abbreviated as X State; (4) most people enroll in a university in the fall. By 1995, the project had codified about 100,000 common-sense concepts and about a million facts of knowledge relating to them. Even this massive amount of data has not proven sufficient for useful applications.

In recent years, artificial intelligence technology has seen substantial advances. One of the most astounding examples is the outcome of a series of "grand challenges" for autonomous vehicles posed by the Defense Advanced Research Projects Agency (DARPA). Competitors were invited to submit a computer-controlled vehicle that could navigate an obstacle course without a human driver or remote control. The first event, in 2004, was a disappointment, with none of the entrants finishing the route. In 2005, five vehicles completed a grueling 212 km course in the Mojave desert. Stanford's Stanley came in first, with an average speed of 30 km/h in an environment that included 30 intersections and an "urban" environment.

In 2007, the challenge was held at an air force base. Vehicles had to be able to interact with each other, following California traffic laws. As Stanford's Sebastian Thrun explained in "The Last Grand Challenge," it didn't really matter whether an obstacle was a rock or a bush, because either way you'd just drive around it. The current challenge is to move from just sensing the environment to understanding it.

![](img/750b92790cdabe8df976962ba8bc905d_158_0.png)

Winner of the 2007 DARPA Urban Challenge

## CHAPTER SUMMARY

### Use the if statement to implement a decision.

- The if statement allows a program to carry out different actions depending on the nature of the data to be processed.
- Compound statements consist of a header and a statement block.

![](img/750b92790cdabe8df976962ba8bc905d_159_0.png)

### Implement comparisons of numbers and strings.

- Use relational operators (< <= > == !=) to compare numbers and strings.
- The relational operators compare strings in lexicographic order.

![](img/750b92790cdabe8df976962ba8bc905d_159_1.png)

![](img/750b92790cdabe8df976962ba8bc905d_159_2.png)

### Implement decisions whose branches require further decisions.

- When a decision statement is contained inside the branch of another decision statement, the statements are nested.
- Nested decisions are required for problems that have multiple levels of decision making.

![](img/750b92790cdabe8df976962ba8bc905d_159_3.png)

### Implement complex decisions that require multiple if statements.

- Multiple if statements can be combined to evaluate complex decisions.
- When using multiple if statements, test general conditions after more specific conditions.

![](img/750b92790cdabe8df976962ba8bc905d_159_4.png)

### Draw flowcharts for visualizing the control flow of a program.

- Flow charts are made up of elements for tasks, input/output, and decisions.
- Each branch of a decision can contain tasks and further decisions.
- Never point an arrow inside another branch.

![](img/750b92790cdabe8df976962ba8bc905d_159_5.png)

### Design test cases for your programs.

- Each branch of your program should be covered by a test case.
- It is a good idea to design test cases before implementing a program.

### Use the Boolean data type to store and combine conditions that can be true or false.

![](img/750b92790cdabe8df976962ba8bc905d_160_0.png)

- The Boolean type bool has two values, False and True.
- Python has two Boolean operators that combine conditions: and and or.
- To invert a condition, use the not operator.
- The and and or operators are computed using short-circuit evaluation: As soon as the truth value is determined, no further conditions are evaluated.
- De Morgan's law tells you how to negate and and or conditions.

### Examine strings for specific characteristics.

- Use the in operator to test whether a string occurs in another.

### Apply if statements to detect whether user input is valid.

- If the user provides an input that is not in the expected range, print an error message and don't process the input.

![](img/750b92790cdabe8df976962ba8bc905d_160_1.png)

## REVIEW QUESTIONS

R3.1 What is the value of each variable after the if statement?

```
a. n = 1
   k = 2
   r = 0
   if k < n:
       r = k
```

```
b. n = 1
   k = 2
   if n < k:
       r = k
   else:
       r = k + n
```

```
c. n = 1
   k = 2
   r = k
   if r < k:
       n = r
   else:
       k = n
```

```
d. n = 1
   k = 2
   r = 3
   if r < n + k:
       r = 2 * n
   else:
       k = 2 * r
```

R3.2 Explain the difference between

```
s = 0
if x > 0:
    s = s + 1
if y > 0:
    s = s + 1
```





```
and
s = 0
if x > 0 :
    s = s + 1
elif y > 0 :
    s = s + 1
```

## R3.3 找出以下 if 语句中的错误。

```
a. if x > 0 then
print(x)
```

```
b. if 1 + x == x ** sqrt(2) :
y = y * x
```

```
c. if x = 1 :
y += 1
```

```
d. xStr = input("Enter an integer value")
x = int(xStr)
if xStr.isdigit() :
    sum = sum + x
else :
    print("Bad input for x")
```

```
e. LetterGrade = "F"
if grade >= 90 :
    LetterGrade = "A"
if grade >= 80 :
    LetterGrade = "B"
if grade >= 70 :
    LetterGrade = "C"
if grade >= 60 :
    LetterGrade = "d"
```

## R3.4 这些代码片段打印什么？

```
a. n = 1
m = -1
if n < -m :
    print(n)
else :
    print(m)
```

```
b. n = 1
m = -1
if -n > m :
    print(n)
else :
    print(m)
```

```
c. x = 0.0
y = 1.0
if abs(x - y) < 1 :
    print(x)
else :
    print(y)
```

```
d. x = sqrt(2.0)
y = 2.0
if x * x == y :
    print(x)
else :
    print(y)
```

## R3.5 假设 x 和 y 是包含数字的变量。编写一个代码片段，如果 x 为正则将 y 设置为 x，否则设置为 0。

## R3.6 假设 x 和 y 是包含数字的变量。编写一个代码片段，在不调用 abs 函数的情况下将 y 设置为 x 的绝对值。使用 if 语句。

## R3.7 解释为什么比较浮点数比比较整数更困难。编写 Python 代码来测试整数 n 是否等于 10，以及浮点数 x 是否大约等于 10。

## R3.8 很容易混淆 = 和 == 运算符。编写一个包含以下语句的测试程序
if floor = 13
你会得到什么错误消息？编写另一个包含以下语句的测试程序
count == 0
运行程序时会发生什么？

## R3.9 棋盘上的每个方格都可以用一个字母和一个数字来描述，例如本示例中的 g5：

![](img/750b92790cdabe8df976962ba8bc905d_162_0.png)

以下伪代码描述了一个算法，用于确定给定字母和数字的方格是深色（黑色）还是浅色（白色）。

```
If the letter is an a, c, e, or g
  If the number is odd
    color = "black"
  Else
    color = "white"
Else
  If the number is even
    color = "black"
  Else
    color = "white"
```

使用编程提示 3.2 中的过程，以输入 g5 跟踪此伪代码。

## R3.10 为练习 R3.9 的算法提供一组四个测试用例，以覆盖所有分支。

## R3.11 在排程程序中，我们想检查两个预约是否重叠。为简单起见，预约从整点开始，我们使用军用时间（小时为 0–24）。以下伪代码描述了一个算法，用于确定开始时间为 start1 结束时间为 end1 的预约是否与开始时间为 start2 结束时间为 end2 的预约重叠。

```
If start1 > start2
    s = start1
Else
    s = start2
If end1 < end2
    e = end1
Else
    e = end2
If s < e
    The appointments overlap.
Else
    The appointments don't overlap.
```

用一个从 10–12 的预约和一个从 11–13 的预约，然后用一个从 10–11 的预约和一个从 12–13 的预约来跟踪此算法。

## R3.12 为练习 R3.11 中的算法绘制流程图。

## R3.13 为练习 P3.18 中的算法绘制流程图。

## R3.14 为练习 P3.20 中的算法绘制流程图。

## R3.15 为练习 R3.11 中的算法开发一组测试用例。

## R3.16 为练习 P3.20 中的算法开发一组测试用例。

## R3.17 编写一个程序的伪代码，提示用户输入月份和日期，并打印出它是否是以下四个节日之一：
- 元旦（1 月 1 日）
- 独立日（7 月 4 日）
- 退伍军人日（11 月 11 日）
- 圣诞节（12 月 25 日）

## R3.18 编写一个程序的伪代码，根据以下表格为测验分配字母等级：

| 分数 | 等级 |
|-------|-------|
| 90–100 | A |
| 80–89 | B |
| 70–79 | C |
| 60–69 | D |
| < 60 | F |

## R3.19 解释 Python 中字符串的字典序与词典或电话簿中单词的顺序有何不同。提示：考虑 IBM、wiley.com、Century 21 和 while-U-Wait 等字符串。

## R3.20 以下哪组字符串在字典序中排在前面？
- a. "Tom", "Jerry"
- b. "Tom", "tomato"
- c. "church", "Churchill"
- d. "car manufacturer", "carburetor"
- e. "Harry", "hairy"
- f. "Python", " Car"
- g. "Tom", "Tom"
- h. "Car", "Car!"
- i. "car", "bar"

## R3.21 解释 if/elif/else 序列与嵌套 if 语句之间的区别。分别给出一个示例。

## R3.22 给出一个测试顺序无关紧要的 if/elif/else 序列示例。给出一个测试顺序重要的示例。

## R3.23 将第 3.4 节中的条件改写为使用 < 运算符而不是 > 运算符。这对比较顺序有什么影响？

## R3.24 为练习 P3.25 中的税务程序提供一组测试用例。手动计算预期结果。

## R3.25 通过找出布尔输入 p、q 和 r 的所有组合的布尔表达式的真值，完成以下真值表。

| p | q | r | (p and q) or not r | not (p and (q or not r)) |
|---|---|---|---|---|
| 假 | 假 | 假 | | |
| 假 | 假 | 真 | | |
| 假 | 真 | 假 | | |
| ... | ... | ... | | |
| 5 个更多组合 | | | | |
| ... | | | | |

## R3.26 判断正误？对于任何布尔条件 A 和 B，A and B 与 B and A 相同。

## R3.27 许多搜索引擎的“高级搜索”功能允许您使用布尔运算符进行复杂查询，例如 “(cats OR dogs) AND NOT pets”。将这些搜索运算符与 Python 中的布尔运算符进行对比。

## R3.28 假设 b 的值为 False，x 的值为 0。以下每个表达式的值是多少？
- a. b and x == 0
- b. b or x == 0
- c. not b and x == 0
- d. not b or x == 0
- e. b and x != 0
- f. b or x != 0
- g. not b and x != 0
- h. not b or x != 0

## R3.29 简化以下表达式。这里，b 是 bool 类型的变量。
- a. b == True
- b. b == False
- c. b != True
- d. b != False

## R3.30 简化以下语句。这里，b 是包含布尔值的变量，n 是包含整数值的变量。
- a. if n == 0 :
     b = True
     else :
     b = False
- b. if n == 0 :
     b = False
     else :
     b = True
- c. if n > 1 :
     if n < 2 :
     b = True
     b = False
- d. if n < 1 :
     b = True
     else :
     b = n > 2

## R3.31 以下程序有什么问题？

```
inputStr = input("Enter the number of quarters: ")
quarters = int(inputStr)
if inputStr.isdigit() :
    total = total + quarters * 0.25
    print("Total: ", total)
else :
    print("Input error. ")
```

## 编程练习

### P3.1 编写一个程序，读取一个整数并打印它是负数、零还是正数。

### P3.2 编写一个程序，读取一个浮点数，如果数字为零则打印 "zero"。否则，打印 "positive" 或 "negative"。如果数字的绝对值小于 1，则添加 "small"；如果超过 1,000,000，则添加 "large"。

### P3.3 编写一个程序，读取一个整数并打印该数字有多少位数字，方法是检查该数字是否为 10、≥ 100 等等。（假设所有整数都小于十亿。）如果数字为负数，首先将其乘以 -1。

### P3.4 编写一个程序，读取三个数字，如果它们都相同则打印 "all the same"，如果它们都不同则打印 "all different"，否则打印 "neither"。

### P3.5 编写一个程序，读取三个数字，如果它们按递增顺序排列则打印 "increasing"，如果按递减顺序排列则打印 "decreasing"，否则打印 "neither"。这里，“increasing”意味着“严格递增”，即每个值都大于其前一个值。序列 3 4 4 不被视为递增。

### P3.6 重复练习 P3.5，但在读取数字之前，询问用户递增/递减应该是“严格”还是“宽松”。在宽松模式下，序列 3 4 4 是递增的，序列 4 4 4 既是递增的也是递减的。

### P3.7 编写一个程序，读取三个整数，如果它们按升序或降序排列则打印 "in order"，否则打印 "not in order"。例如，
- 1 2 5 in order
- 1 5 2 not in order
- 5 2 1 in order
- 1 2 2 in order

### P3.8 编写一个程序，读取四个整数，如果输入由两个匹配对组成（任意顺序）则打印 "two pairs"，否则打印 "not two pairs"。例如，
- 1 2 2 1 two pairs
- 1 2 2 3 not two pairs
- 2 2 2 2 two pairs

### P3.9 编写一个程序，读取一个温度值以及表示摄氏度的字母 C 或表示华氏度的字母 F。打印在给定温度和海平面下水是液体、固体还是气体。

### P3.10 水的沸点每升高 300 米（或 1,000 英尺）大约下降一摄氏度。改进练习 P3.9 的程序，以允许用户以米或英尺提供海拔高度。

### P3.11 为练习 P3.10 添加错误处理。如果用户为海拔提供了无效单位，则打印错误消息并结束程序。

### P3.12 编写一个程序，将字母等级转换为数字等级。字母等级为 A、B、C、D 和 F，可能后面跟着 + 或 -。它们的数值分别为 4、3、2、1 和 0。没有 F+ 或 F-。A+ 使数值增加 0.3，但是 A- 的值为 4.0。
Enter a letter grade: B-
The numeric value is 2.7.

### P3.13 编写一个程序，将 0 到 4 之间的数字转换为最接近的字母等级。例如，数字 2.8（可能是几个等级的平均值）将被转换为 B-。平局时优先选择更好的等级；例如，2.85 应该是 B。

### P3.14 编写一个程序，获取用户输入，使用以下速记符号描述一张扑克牌：
- A Ace（A）
- 2 ... 10 卡面值
- J Jack（J）
- Q Queen（Q）
- K King（K）
- D Diamonds（方块）
- H Hearts（红桃）
- S Spades（黑桃）
- C Clubs（梅花）





你的程序应打印卡片的完整描述。例如，输入卡片标记：QS 黑桃皇后

## P3.15 编写一个程序，读取三个浮点数，并在不使用 max 函数的情况下打印三个输入中的最大值。例如：

```
Enter a number: 4
Enter a number: 9
Enter a number: 2.5
The largest number is 9.0
```

## P3.16 编写一个程序，读取三个字符串并按字典顺序对它们进行排序。

```
Enter a string: Charlie
Enter a string: Able
Enter a string: Baker
Able
Baker
Charlie
```

## P3.17 编写一个程序，读取一个字符串并打印它是否

- 仅包含字母。
- 仅包含大写字母。
- 仅包含小写字母。
- 仅包含数字。
- 仅包含字母和数字。
- 以大写字母开头。
- 以句号结尾。

## P3.18 比较两个时间点时，每个时间点都以小时（军用时间，范围为 0 到 23）和分钟给出，以下伪代码确定哪个时间点在前。

```
If hour1 < hour2
time1 comes first.
Else if hour1 and hour2 are the same
If minute1 < minute2
time1 comes first.
Else if minute1 and minute2 are the same
time1 and time2 are the same.
Else
time2 comes first.
Else
time2 comes first.
```

编写一个程序，提示用户输入两个时间点，打印先出现的时间，然后打印另一个时间。

## P3.19 编写一个程序，提示用户输入字母表中的一个字符。根据用户输入，打印“元音”或“辅音”。如果用户输入不是字母（介于 a 和 z 或 A 和 Z 之间），或者是长度大于 1 的字符串，则打印错误消息。

## P3.20 以下算法可得出给定月份和日期的季节（春季、夏季、秋季或冬季）。

```
If month is 1, 2, or 3, season = "Winter"
Else if month is 4, 5, or 6, season = "Spring"
Else if month is 7, 8, or 9, season = "Summer"
Else if month is 10, 11, or 12, season = "Fall"
If month is divisible by 3 and day >= 21
    If season is "Winter", season = "Spring"
    Else if season is "Spring", season = "Summer"
    Else if season is "Summer", season = "Fall"
    Else season = "Winter"
```

![](img/750b92790cdabe8df976962ba8bc905d_168_0.png)

编写一个程序，提示用户输入月份和日期，然后根据此算法打印季节。

## P3.21 编写一个程序，读取两个浮点数并测试它们是否在小数点后两位相同。以下是两个示例运行。

```
Enter a Floating-point number: 2.0
Enter a Floating-point number: 1.99998
They are the same up to two decimal places.
Enter a Floating-point number: 2.0
Enter a Floating-point number: 1.98999
They are different.
```

## P3.22 编写一个程序，提示用户输入生日的日期和月份，然后打印星座运势。为程序员编造运势，例如：

![](img/750b92790cdabe8df976962ba8bc905d_168_1.png)

```
Please enter your birthday.
month: 6
day: 16
Gemini are experts at figuring out the behavior of complicated programs.
You feel where bugs are coming from and then stay one step ahead. Tonight,
your style wins approval from a tough critic.
```

每个运势都应包含星座的名称。（你可以在互联网上大量网站找到星座名称和日期范围。）

## P3.23 1913 年的原始美国所得税非常简单。税率为

- 前 50,000 美元的 1%。
- 超过 50,000 美元且不超过 75,000 美元的部分为 2%。
- 超过 75,000 美元且不超过 100,000 美元的部分为 3%。
- 超过 100,000 美元且不超过 250,000 美元的部分为 4%。
- 超过 250,000 美元且不超过 500,000 美元的部分为 5%。
- 超过 500,000 美元的部分为 6%。

单身或已婚纳税人没有单独的税率表。编写一个程序，根据此税率表计算所得税。

## P3.24 taxes.py 程序使用了 2008 年美国所得税率表的简化版本。查找当年的税级和税率（针对单身和已婚申报者），并实现一个计算实际所得税的程序。

## P3.25 编写一个程序，根据以下税率表计算税款。

| 如果您的状态是单身且应纳税收入超过 | 但不超过 | 税额为 | 超过部分的 |
|---|---|---|---|
| $0 | $8,000 | 10% | $0 |
| $8,000 | $32,000 | $800 + 15% | $8,000 |
| $32,000 | | $4,400 + 25% | $32,000 |
| 如果您的状态是已婚且应纳税收入超过 | 但不超过 | 税额为 | 超过部分的 |
| $0 | $16,000 | 10% | $0 |
| $16,000 | $64,000 | $1,600 + 15% | $16,000 |
| $64,000 | | $8,800 + 25% | $64,000 |

## P3.26 单位换算。编写一个单位换算程序，询问用户要从哪个单位换算（fl. oz、gal、oz、lb、in、ft、mi）以及要换算成哪个单位（ml、l、g、kg、mm、cm、m、km）。拒绝不兼容的换算（例如 gal → km）。询问要换算的值，然后显示结果：

```
Convert from? gal
Convert to? ml
Value? 2.5
2.5 gal = 9463.5 ml
```

## P3.27 拥有 366 天的年份称为闰年。闰年对于使日历与太阳同步是必要的，因为地球每 365.25 天绕太阳公转一次。实际上，该数字并不完全精确，对于 1582 年之后的所有日期，都适用格里高利修正。通常，能被 4 整除的年份是闰年，例如 1996 年。但是，能被 100 整除的年份（例如 1900 年）不是闰年，而能被 400 整除的年份是闰年（例如 2000 年）。编写一个程序，询问用户年份并计算该年份是否为闰年。使用单个 if 语句和布尔运算符。

## P3.28 罗马数字。编写一个程序，将正整数转换为罗马数字系统。罗马数字系统的数字有

- I 1
- V 5
- X 10
- L 50
- C 100
- D 500
- M 1,000

数字按照以下规则形成：
a. 只表示不超过 3,999 的数字。
b. 与十进制系统一样，千位、百位、十位和个位分别表示。

c. 1 到 9 的数字表示为

| I | 1 |
|---|---|
| II | 2 |
| III | 3 |
| IV | 4 |
| V | 5 |
| VI | 6 |
| VII | 7 |
| VIII | 8 |
| IX | 9 |

![](img/750b92790cdabe8df976962ba8bc905d_170_0.png)

如您所见，位于 V 或 X 之前的 I 会从值中减去，且连续出现的 I 不能超过三个。

d. 十位和百位的处理方式相同，只是分别使用字母 X、L、C 和 C、D、M 来代替 I、V、X。
您的程序应接受输入（例如 1978），并将其转换为罗马数字 MCMLXXVIII。

## P3.29 编写一个程序，提示用户输入月份（1 表示 1 月，2 表示 2 月，以此类推），然后打印该月的天数。对于 2 月，打印“28 或 29 天”。

```
Enter a month: 5
30 days
```

不要为每个月使用单独的 if/else 分支。使用布尔运算符。

## P3.30 当法国国家名称以字母 e 结尾时为阴性，否则为阳性，但以下除外，这些国家虽然以 e 结尾，但为阳性：

- le Belize
- le Cambodge
- le Mexique
- le Mozambique
- le Zaire
- le Zimbabwe

编写一个程序，读取法国国家名称并添加冠词：阳性用 le，阴性用 la，例如 le Canada 或 la Belgique。

但是，如果国家名称以元音开头，则使用 l’，例如 l’Afghanistan。

对于以下复数国家名称，使用 les：

- les Etats-Unis
- les Pays-Bas

## Business P3.31 编写一个程序来模拟银行交易。有两个银行账户：支票账户和储蓄账户。首先，询问银行账户的初始余额；拒绝负余额。然后询问交易；选项为存款、取款和转账。然后询问账户；选项为支票账户和储蓄账户。然后询问金额；拒绝导致账户透支的交易。最后，打印两个账户的余额。





## Business P3.32
编写一个程序，读取员工的姓名和薪水。这里的薪水表示*每小时*工资，例如 $9.25。然后询问员工上周工作了多少小时。务必接受小数小时。计算工资。任何加班工作（每周超过 40 小时）按正常工资的 150% 支付。为员工打印一张工资单。

## Business P3.33
当你使用银行卡在自动柜员机（ATM）上操作时，需要使用个人识别号码（PIN）来访问你的账户。如果用户输入 PIN 失败超过三次，机器将封锁该卡。假设用户的 PIN 是 "1234"，编写一个程序，最多向用户询问三次 PIN，并执行以下操作：

![](img/750b92790cdabe8df976962ba8bc905d_171_0.png)

- 如果用户输入正确的号码，打印一条消息，显示 "您的 PIN 正确"，并结束程序。
- 如果用户输入错误的号码，打印一条消息，显示 "您的 PIN 不正确"，并且如果询问 PIN 的次数少于三次，则再次询问。
- 如果用户输入错误的号码三次，打印一条消息 "您的银行卡已被封锁" 并结束程序。

## Business P3.34
超市根据顾客在杂货上的花费发放优惠券。例如，如果你花费 $50，你将获得一张价值该金额 8% 的优惠券。下表显示了用于计算不同花费金额所获优惠券的百分比。编写一个程序，根据购买的杂货计算并打印一个人可以获得的优惠券价值。

以下是示例运行：
请输入您的杂货费用：14
您赢得一张价值 $1.12 的折扣优惠券。（您购买金额的 8%）

| 花费金额 | 优惠券百分比 |
| :--- | :--- |
| 少于 $10 | 无优惠券 |
| 从 $10 到 $60 | 8% |
| 超过 $60 到 $150 | 10% |
| 超过 $150 到 $210 | 12% |
| 超过 $210 | 14% |

## Business P3.35
在餐厅计算小费并不困难，但您的餐厅希望根据食客获得的服务来建议小费。编写一个程序，根据食客的满意度计算小费，具体如下：

- 使用以下评级询问食客的满意度：1 = 非常满意，2 = 满意，3 = 不满意。
- 如果食客非常满意，计算 20% 的小费。
- 如果食客满意，计算 15% 的小费。
- 如果食客不满意，计算 10% 的小费。
- 以美元和美分报告满意度和小费金额。

## Science P3.36
编写一个程序，提示用户输入波长值，并打印对应的电磁波谱部分的描述，如下表所示。

![](img/750b92790cdabe8df976962ba8bc905d_172_0.png)

| 类型 | 波长 (m) | 频率 (Hz) |
|---|---|---|
| 无线电波 | > 10<sup>-1</sup> | < 3 x 10<sup>9</sup> |
| 微波 | 10<sup>-3</sup> 到 10<sup>-1</sup> | 3 x 10<sup>9</sup> 到 3 x 10<sup>11</sup> |
| 红外线 | 7 x 10<sup>-7</sup> 到 10<sup>-3</sup> | 3 x 10<sup>11</sup> 到 4 x 10<sup>14</sup> |
| 可见光 | 4 x 10<sup>-7</sup> 到 7 x 10<sup>-7</sup> | 4 x 10<sup>14</sup> 到 7.5 x 10<sup>14</sup> |
| 紫外线 | 10<sup>-8</sup> 到 4 x 10<sup>-7</sup> | 7.5 x 10<sup>14</sup> 到 3 x 10<sup>16</sup> |
| X 射线 | 10<sup>-11</sup> 到 10<sup>-8</sup> | 3 x 10<sup>16</sup> 到 3 x 10<sup>19</sup> |
| 伽马射线 | < 10<sup>-11</sup> | > 3 x 10<sup>19</sup> |

## Science P3.37
重复练习 P3.36，修改程序，使其提示输入频率，而不是波长。

## Science P3.38
重复练习 P3.36，修改程序，使其首先询问用户输入将是波长还是频率。

## Science P3.39
一辆小型货车有两个滑动门。每个门可以通过仪表盘开关、其内部把手或其外部把手来打开。但是，如果激活了儿童锁开关，则内部把手不起作用。为了使滑动门打开，档位必须处于驻车档，_并且_ 主解锁开关必须被激活。（本书的作者正是这样一辆车的长期忍受的车主。）

您的任务是模拟车辆控制软件的一部分。输入是开关和档位的一系列值，顺序如下：

![](img/750b92790cdabe8df976962ba8bc905d_172_1.png)

- 左右滑动门、儿童锁和主解锁的仪表盘开关（0 表示关闭，1 表示激活）
- 左右滑动门的内部和外部把手（0 或 1）
- 档位设置（P、N、D、1、2、3、R 中的一个）

典型输入为 `0 0 0 1 0 1 0 0 0 P`。
根据情况打印 "左侧车门打开" 和/或 "右侧车门打开"。如果两个车门都不打开，打印 "两个车门都保持关闭"。

## Science P3.40
分贝（dB）单位中的声级 _L_ 由以下公式确定

_L_ = 20 log<sub>10</sub>(_p_/_p_<sub>0</sub>)

其中 _p_ 是声音的声压（单位为帕斯卡，缩写为 Pa），_p_<sub>0</sub> 是参考声压，等于 20 x 10<sup>-6</sup> Pa（此时 _L_ 为 0 dB）。

![](img/750b92790cdabe8df976962ba8bc905d_173_0.png)

下表给出了某些声级的描述。

| 描述 | 级别 |
| :--- | :--- |
| 疼痛阈值 | 130 dB |
| 可能导致听力损伤 | 120 dB |
| 1 米处的凿岩机 | 100 dB |
| 10 米处繁忙道路上的交通噪声 | 90 dB |
| 正常交谈 | 60 dB |
| 安静的图书馆 | 30 dB |
| 轻微的树叶沙沙声 | 0 dB |

编写一个程序，读取一个数值和一个单位（dB 或 Pa），然后打印上述列表中最接近的描述。

## Science P3.41
下图所示的电路设计用于测量腔室中气体的温度。

![](img/750b92790cdabe8df976962ba8bc905d_173_1.png)

电阻 R 代表封装在腔室中的温度传感器。电阻 R（单位为 $\Omega$）与温度 T（单位为 °C）的关系由以下方程给出

```
R = R_0 + kT
```

在此设备中，假设 $R_0 = 100 \Omega$ 且 $k = 0.5$。伏特计显示传感器两端的电压 $V_m$。该电压根据以下方程指示气体的温度 T

```
T = \frac{R}{k} - \frac{R_0}{k} = \frac{R_0}{k} \frac{V_m}{V_s - V_m} - \frac{R_0}{k}
```

假设伏特计电压限制在范围 $V_{min} = 12 \text{ volts} \le V_m \le V_{max} = 18 \text{ volts}$ 内。编写一个程序，接受一个 $V_m$ 值并检查其是否在 12 到 18 伏之间。当 $V_m$ 在 12 到 18 之间时，程序应返回摄氏度的 $V_m$ 值；否则返回错误消息。

## Science P3.42
霜冻造成的农作物损害是农民面临的许多风险之一。下图显示了一个设计用于警告霜冻的简单报警电路。报警电路使用一种称为热敏电阻的器件，当温度降至冰点以下时发出蜂鸣器声。热敏电阻是半导体器件，其表现出由以下方程描述的温度相关电阻

![](img/750b92790cdabe8df976962ba8bc905d_173_2.png)

```
R = R_0 e^{\beta(\frac{1}{T} - \frac{1}{T_0})}
```

其中 R 是温度 T（单位为 °K）下的电阻（单位为 $\Omega$），$R_0$ 是温度 $T_0$（单位为 °K）下的电阻（单位为 $\Omega$）。$\beta$ 是取决于制造热敏电阻所用材料的常数。

![](img/750b92790cdabe8df976962ba8bc905d_174_0.png)

该电路的设计使得当

\(\frac{R_2}{R + R_2} < \frac{R_4}{R_3 + R_4}\)

时报警器会发出声响。

报警电路中使用的热敏电阻在 \(T_0 = 40^\circ\)C 时具有 \(R_0 = 33,192 \Omega\)，且 \(\beta = 3,310\) K。（注意 \(\beta\) 的单位为 K。）\(^\circ\)K 下的温度是通过在 \(^\circ\)C 的温度上加 273° 得到的。电阻 \(R_2\)、\(R_3\) 和 \(R_4\) 的电阻均为 \(156.3 \text{ k}\Omega = 156,300 \Omega\)。

编写一个 Python 程序，提示用户输入 \(^\circ\)F 下的温度，并打印一条消息，指示在该温度下报警器是否会发出声响。

## Science P3.43
一个质量 \(m = 2\) 千克的物体连接在长度 \(r = 3\) 米的绳子末端。物体以高速旋转。绳子能承受的最大张力为 \(T = 60\) 牛顿。编写一个程序，接受旋转速度 \(v\) 并确定该速度是否会导致绳子断裂。*提示：* \(T = mv^2/r\)。

## Science P3.44
一个质量 \(m\) 的物体连接在长度 \(r = 3\) 米的绳子末端。绳子可以以 1、10、20 或 40 米/秒的速度旋转。绳子能承受的最大张力为 \(T = 60\) 牛顿。编写一个程序，用户输入质量 \(m\) 的值，程序确定在不断断绳子的情况下可以旋转的最大速度。*提示：* \(T = mv^2/r\)。

## Science P3.45
普通人可以以 7 英里/小时的速度跳离地面，而无需担心离开地球。然而，如果一名宇航员站在哈雷彗星表面以此速度跳跃，宇航员会落回地面吗？创建一个程序，允许用户输入从哈雷彗星表面发射的初速度（英里/小时），并确定跳跃者是否会返回表面。如果不会，程序应计算彗星需要增加多少质量才能使跳跃者返回表面。

![](img/750b92790cdabe8df976962ba8bc905d_174_1.png)

提示：逃逸速度为 \(v_{escape} = \sqrt{2 \frac{GM}{R}}\)，其中 \(G = 6.67 \times 10^{-11} \text{ N m}^2/\text{kg}^2\) 是引力常数，\(M\) 是天体的质量，\(R\) 是其半径。哈雷彗星的质量为 \(2.2 \times 10^{14} \text{ kg}\)，直径为 9.4 公里。





## 自我检查问题答案

- 1. 将 if 语句更改为
  if floor > 14 :
      actualFloor = floor - 2

- 2. 85.90. 85.

- 3. 唯一的区别在于 originalPrice 为 100 时。自我检查 2 中的语句将 discountedPrice 设置为 90；而此语句将其设置为 80。

- 4. 95.100. 95.

- 5. if fuelAmount < 0.10 * fuelCapacity :
      print("red")
  else :
      print("green")

- 6. (a) 和 (b) 都为真，(c) 为假。

- 7. floor < 13

- 8. 值应使用 == 进行比较，而不是 =。

- 9. userInput == "y"

- 10. userInput == "" or len(userInput) == 0

- 11. 第二个字符串包含零；第一个包含小写字母 "o"。第一个以句号结尾；第二个以分号结尾。

- 12. 3200.

- 13. 不。那么计算为 0.10 x 32000 + 0.25 x (32000 - 32000)。

- 14. 不。他们的个人税各为 5,200 美元，如果结婚，他们将支付 10,400 美元。实际上，处于较高税率档次（我们的程序未建模）的纳税人结婚时可能支付更高税款，这一现象称为婚姻惩罚。

- 15. 较高税率仅适用于较高档次中的收入。假设你是单身，年收入 31,900 美元。你应该争取加薪 200 美元吗？绝对应该：你可以保留前 100 美元的 90% 和接下来 100 美元的 75%。

- 16. if scoreA > scoreB :
      print("A won")
  elif scoreA < scoreB :
      print("B won")
  else :
      print("Game tied")

- 17. if x > 0 :
      s = 1
  elif x < 0 :
      s = -1
  else :
      s = 0

- 18. 你可以先将 s 设置为三个值之一：
  s = 0
  if x > 0 :
      s = 1
  elif x < 0 :
      s = -1

- 19. 可以省略 elif price <= 100（只保留 else），从而明确 else 分支是唯一的替代方案。

- 20. 没有建筑物被毁。

- 21. 在最终 else 之前添加一个分支：
  elif richter < 0 :
      print("Error: Negative input")

![](img/750b92790cdabe8df976962ba8bc905d_175_0.png)

- 23. 第一个决策的 "True" 箭头指向第二个决策的 "True" 分支，从而产生意大利面条代码。

- 24. 这是一个解决方案。在第 3.7 节中，你将看到如何组合条件以获得更优雅的解决方案。

![](img/750b92790cdabe8df976962ba8bc905d_175_1.png)

![](img/750b92790cdabe8df976962ba8bc905d_176_0.png)

![](img/750b92790cdabe8df976962ba8bc905d_176_1.png)

| 测试用例 | 预期输出 | 注释 |
| :--- | :--- | :--- |
| 12 | 12 | 低于第 13 层 |
| 14 | 13 | 高于第 13 层 |
| 13 | ? | 规格说明不清楚 — 有关带错误处理的此程序版本，请参见第 3.9 节。 |

一个边界测试用例的价格为 128 美元。应适用 16% 的折扣，因为问题说明指出，如果价格至少为 128 美元，则适用较大的折扣。因此，预期输出为 107.52 美元。

| 测试用例 | 预期输出 | 注释 |
| :--- | :--- | :--- |
| 9 | 大多数建筑物倒塌 | |
| 7.5 | 许多建筑物被毁 | |
| 6.5 | 许多建筑物... | |
| 5 | 对结构差的建筑物造成损坏... | |
| 3 | 没有破坏... | |
| 8.0 | 大多数建筑物倒塌 | 边界情况。在此程序中，边界情况不那么重要，因为地震的行为是逐渐变化的。 |
| -1 | | 规格说明不清楚 — 有关带错误处理的此程序版本，请参见自我检查 21。 |

| 测试用例 | 预期输出 | 注释 |
| :--- | :--- | :--- |
| (0.5, 0.5) | 内部 | |
| (4, 2) | 外部 | |
| (0, 2) | 在边界上 | 正好在边界上 |
| ([1.414, 1.414]) | 在边界上 | 接近边界 |
| (0, 1.9) | 内部 | 距离边界不小于 1 毫米 |
| (0, 2.1) | 外部 | 距离边界不小于 1 毫米 |

- 31. x == 0 and y == 0
- 32. x == 0 or y == 0
- 33. (x == 0 and y == 0) or (y == 0 and x != 0)
- 34. 与 frozen 的值相同。
- 35. 可以保证没有其他值。使用字符串或整数时，需要检查不会有 "maybe" 或 -1 之类的值进入计算。
- 36. myString.count(" ")
- 37. firstChar = myString[0] if firstChar.isupper() :
- 38. 7
- 39. False
- 40. userStr.isalpha() and userStr.islower()
- 41. filename.endswith(".jpg") or filename.endswith(".jpeg")

- 42. (a) 错误：楼层必须在 1 到 20 之间。
(b) 错误：楼层必须在 1 到 20 之间。
(c) 19
(d) 无输出，发生异常，因为 "thirteen" 不是整数。

- 43. floor == 13 or floor != 0 or floor > 20

- 44. 检查 weight < 0，因为任何老鼠肯定都有正重量。我们不知道老鼠能有多大，但新几内亚老鼠的重量不超过 2 公斤。一只普通家鼠（rattus rattus）重量可达 0.2 公斤。
因此，我们可以说任何大于 10 公斤的重量肯定是输入错误，可能是将克和公斤混淆了。因此，检查如下

```
weight = float(input("Enter weight in kg: "))
if weight < 0 :
    print("Error: weight cannot be negative.")
elif weight > 10 :
    print("Error: Weight > 10 kg.")
else :
    Process valid weight.
```

- 45. 第二个输入失败，程序在不打印任何内容的情况下终止。

# 第 4 章 循环

![](img/750b92790cdabe8df976962ba8bc905d_178_0.png)

### 章节目标

- 实现 while 和 for 循环
- 手动跟踪程序的执行
- 熟悉常见的循环算法
- 理解嵌套循环
- 处理字符串
- 使用计算机进行模拟

### 章节内容

- **4.1 while 循环** 156
- 语法 4.1：while 语句 157
- 常见错误 4.1：不要想“我们到了吗？” 160
- 常见错误 4.2：无限循环 161
- 常见错误 4.3：离之一错误 161
- 计算机与社会 4.1：第一个错误 162

- **4.2 问题求解：手动跟踪** 163

- **4.3 应用：处理哨兵值** 166
- 专题 4.1：使用布尔变量处理哨兵值 169
- 专题 4.2：输入和输出的重定向 169

- **4.4 问题求解：分镜图** 170

- **4.5 常见循环算法** 173

- **4.6 for 循环** 177
- 语法 4.2：for 语句 178
- 语法 4.3：带 range 函数的 for 语句 179
- 编程提示 4.1：计算迭代次数 181
- 操作指南 4.1：编写循环 182

- **4.7 嵌套循环** 184
- 专题 4.3：print 函数的特殊形式 188
- 示例 4.1：平均考试成绩 188

- **4.8 处理字符串** 190

- **4.9 应用：随机数和模拟** 194
- 示例 4.2：靶心 197
- 计算机与社会 4.2：软件盗版 200

![](img/750b92790cdabe8df976962ba8bc905d_179_0.png)

在循环中，程序的一部分会反复执行，直到达到特定目标。循环对于需要重复步骤的计算以及处理包含许多数据项的输入非常重要。在本章中，你将学习 Python 中的循环语句，以及编写处理输入和模拟现实世界活动的程序的技术。

## 4.1 while 循环

在本节中，你将学习反复执行指令直到达到目标的循环语句。

![](img/750b92790cdabe8df976962ba8bc905d_179_1.png)

回顾第 1 章中的投资问题。你将 10,000 美元存入一家年利率为 5% 的银行账户。账户余额翻倍需要多少年？

在第 1 章中，我们为这个问题开发了以下算法：

```
Start with a year value of 0, a column for the interest, and a balance of $10,000.
```

| 年份 | 利息 | 余额 |
|---|---|---|
| 0 | | 10,000 美元 |

- 当余额小于 20,000 美元时，重复以下步骤。
- 将年份值加 1。
- 计算利息为余额 x 0.05（即 5% 的利息）。
- 将利息加到余额中。
- 将最终年份值报告为答案。

你现在知道如何在 Python 中创建和更新变量。你还不知道如何执行“当余额小于 20,000 美元时重复步骤”。

因为赚取的利息也会产生利息，银行余额呈指数增长。

![](img/750b92790cdabe8df976962ba8bc905d_179_2.png)

在粒子加速器中，亚原子粒子多次穿过环形隧道，获得物理实验所需的速度。同样，在计算机科学中，当条件为真时，循环中的语句会被执行。




## 图 1 while 循环流程图

![](img/750b927779797979797979797979797979797979797979797979797979797979797979797979797979797979797979797.js

当条件为真时，while 循环会重复执行指令。

在 Python 中，`while` 语句实现了这种重复。其形式为 `while condition : statements`。

只要条件保持为真，`while` 语句内部的语句就会被执行。这些语句称为 `while` 语句的循环体。

### 语法 4.1 while 语句

### 语法
`while condition:`
`    statements`

该变量在循环外初始化，并在循环中更新。
`balance = 10000.0`

```
balance = 10000.0
.
.
while balance < TARGET:
    interest = balance * RATE / 100
    balance = balance + interest
```

注意循环条件中的“差一”错误。参见第 161 页。
在此处加冒号！参见第 95 页。
当条件为真时，这些语句会被执行。
复合语句循环体中的语句必须缩进到相同的列位置。参见第 95 页。

你常常希望执行一系列语句指定次数。可以使用由计数器控制的 `while` 循环，如下所示：

```
counter = 1  # Initialize the counter.
while counter < 10:  # Check the counter.
    print(counter)
    counter = counter + 1  # Update the loop variable.
```

有些人称这种循环为计数控制循环。相比之下，`double_inv.py` 程序中的 `while` 循环可称为事件控制循环，因为它会一直执行直到发生某个事件；即余额达到目标值。计数控制循环的另一个常用术语是确定循环。你从一开始就知道循环体会被执行确定的次数；在我们的例子中，是十次。相比之下，你不知道需要多少次迭代才能累积到目标余额。这种循环称为不确定循环。

下面是解决投资问题的程序。图 2 说明了程序的执行过程。

## ch04/double_inv.py

```
1 # #
2 # This program computes the time required to double an investment.
3 #
4 #
5 # Create constant variables.
6 RATE = 5.0
7 INITIAL_BALANCE = 10000.0
8 TARGET = 2 * INITIAL_BALANCE
9 # Initialize variables used with the loop.
10 balance = INITIAL_BALANCE
11 year = 0
12 # Count the years required for the investment to double.
13 while balance < TARGET:
14     year = year + 1
15     interest = balance * RATE / 100
16     balance = balance + interest
17 # Print the results.
18 print("The investment doubled after", year, "years.")
```

### 程序运行

投资在 15 年后翻倍。

![](img/750b92790cdabe8df976962ba8bc905d_182_0.png)

- 1. 投资翻三倍需要多少年？修改程序并运行它。
- 2. 如果年利率为 10%，投资翻倍需要多少年？修改程序并运行它。
- 3. 修改程序，使每年后的余额被打印出来。你是如何做到的？
- 4. 假设我们修改程序，将 `while` 循环的条件改为 `while balance <= TARGET:`。这对程序有什么影响？为什么？
- 5. 以下循环打印什么？
    ```
    n = 1
    while n < 100:
        n = 2 * n
        print(n)
    ```

立即练习 现在你可以尝试本章末尾的练习：R4.1、R4.5、P4.13。

| 循环 | 输出 | 说明 |
| :--- | :--- | :--- |
| i = 0<br>total = 0<br>while total < 10:<br>    i = i + 1<br>    total = total + i<br>print(i, total) | 1 1<br>2 3<br>3 6<br>4 10 | 当 total 为 10 时，循环条件为假，循环结束。 |
| i = 0<br>total = 0<br>while total < 10:<br>    i = i + 1<br>    total = total - 1<br>print(i, total) | 1 -1<br>2 -3<br>3 -6<br>4 -10<br>... | 因为 total 永远达不到 10，这是一个“无限循环”（参见第 161 页的常见错误 4.2）。 |
| i = 0<br>total = 0<br>while total < 0:<br>    i = i + 1<br>    total = total - i<br>print(i, total) | (No output) | 当首次检查条件时，语句 total < 0 为假，循环永远不会执行。 |
| i = 0<br>total = 0<br>while total >= 10:<br>    i = i + 1<br>    total = total + i<br>print(i, total) | (No output) | 程序员可能认为，“当和至少为 10 时停止。” 但是，循环条件控制循环何时执行，而不是何时结束。（参见第 161 页的常见错误 4.2）。 |
| i = 0<br>total = 0<br>while total >= 0:<br>    i = i + 1<br>    total = total + i<br>print(i, total) | (No output, program does not terminate) | 因为 total 总是大于或等于 0，循环会永远运行。它不产生输出，因为 print 函数位于循环体之外，如缩进所示。 |

## 不要想“我们到了吗？”

在做重复性事情时，我们大多数人都想知道何时完成。例如，你可能会想，“我要赚到至少 20,000 美元”，并将循环条件设置为 `balance >= TARGET`。

但 `while` 循环的想法恰恰相反：我被允许继续多久？正确的循环条件是 `while balance < TARGET:`。

换句话说：“只要余额小于目标值，就继续。”

![](img/750b92790cdabe8df976962ba8bc905d_183_0.png)

> > 编写循环条件时，不要问“我们到了吗？”条件决定循环会继续多久。

## 无限循环

一个非常烦人的循环错误是 *无限循环*：一个永远运行的循环，只能通过终止程序或重启计算机来停止。如果循环中有输出语句，那么许多行输出会在屏幕上闪过。否则，程序就会挂在那里，看起来什么都不做。在某些系统上，你可以通过按 Ctrl + C 来终止挂起的程序。在其他系统上，你可以关闭程序运行所在的窗口。

无限循环的一个常见原因是忘记更新控制循环的变量。

```
year = 1
while year <= 20:
    interest = balance * RATE / 100
    balance = balance + interest
```

这里程序员忘记在循环中添加 `year = year + 1` 命令。结果，year 始终保持为 1，循环永远不会结束。

无限循环的另一个常见原因是意外地递增了应该递减（或反之）的计数器。考虑这个示例：

```
year = 20
while year > 0:
    interest = balance * RATE / 100
    balance = balance + interest
    year = year + 1
```

year 变量本应被递减，而不是递增。这是一个常见错误，因为递增计数器比递减更常见，所以你的手指可能会下意识地输入 `+`。结果，year 始终大于 0，循环永远不会结束。

![](img/750b92790cdabe8df976962ba8bc905d_184_0.png)

就像这只无法停止在跑步机上奔跑的仓鼠一样，无限循环永远不会结束。

## 差一错误

考虑我们计算投资翻倍所需年数的情况：

```
year = 0
while balance < TARGET:
    year = year + 1
    interest = balance * RATE / 100
    balance = balance + interest
print("The investment doubled after", year, "years.")
```

year 应该从 0 开始还是从 1 开始？你应该测试 `balance < TARGET` 还是 `balance <= TARGET`？在这些表达式中很容易出现差一错误。

有些人试图通过随机插入 -1 或 +1 直到程序似乎能工作来解决差一错误，这是一个糟糕的策略。测试所有可能性可能需要很长时间。花一点脑力是真正的省时之举。

## 图 1 while 循环流程图

![](img/750b92790cdabe8df976962ba8bc905d_180_0.png)

当条件为真时，while 循环会重复执行指令。

在 Python 中，`while` 语句实现了这种重复。其形式为 `while condition: statements`。

只要条件保持为真，`while` 语句内部的语句就会被执行。这些语句称为 `while` 语句的循环体。

你常常希望执行一系列语句指定次数。可以使用由计数器控制的 `while` 循环，如下所示：

```
counter = 1  # Initialize the counter.
while counter < 10:  # Check the counter.
    print(counter)
    counter = counter + 1  # Update the loop variable.
```

有些人称这种循环为计数控制循环。相比之下，`double_inv.py` 程序中的 `while` 循环可称为事件控制循环，因为它会一直执行直到发生某个事件；即余额达到目标值。计数控制循环的另一个常用术语是确定循环。你从一开始就知道循环体会被执行确定的次数；在我们的例子中，是十次。相比之下，你不知道需要多少次迭代才能累积到目标余额。这种循环称为不确定循环。

下面是解决投资问题的程序。图 2 说明了程序的执行过程。

## ch04/doubleinv.py

```
1 # #
2 # This program computes the time required to double an investment.
3 #
4 #
5 # Create constant variables.
6 RATE = 5.0
7 INITIAL_BALANCE = 10000.0
8 TARGET = 2 * INITIAL_BALANCE
9 # Initialize variables used with the loop.
10 balance = INITIAL_BALANCE
11 year = 0
12 # Count the years required for the investment to double.
13 while balance < TARGET:
14     year = year + 1
15     interest = balance * RATE / 100
16     balance = balance + interest
17 # Print the results.
18 print("The investment doubled after", year, "years.")
```

### 程序运行

投资在 15 年后翻倍。

![](img/750b92790cdabe8df976962ba8bc905d_182_0.png)

- 1. 投资翻三倍需要多少年？修改程序并运行它。
- 2. 如果年利率为 10%，投资翻倍需要多少年？修改程序并运行它。
- 3. 修改程序，使每年后的余额被打印出来。你是如何做到的？
- 4. 假设我们修改程序，将 `while` 循环的条件改为 `while balance <= TARGET:`。这对程序有什么影响？为什么？
- 5. 以下循环打印什么？
    ```
    n = 1
    while n < 100:
        n = 2 * n
        print(n)
    ```

立即练习 现在你可以尝试本章末尾的练习：R4.1、R4.5、P4.13。

| 循环 | 输出 | 说明 |
| :--- | :--- | :--- |
| i = 0<br>total = 0<br>while total < 10:<br>    i = i + 1<br>    total = total + i<br>print(i, total) | 1 1<br>2 3<br>3 6<br>4 10 | 当 total 为 10 时，循环条件为假，循环结束。 |
| i = 0<br>total = 0<br>while total < 10:<br>    i = i + 1<br>    total = total - 1<br>print(i, total) | 1 -1<br>2 -3<br>3 -6<br>4 -10<br>... | 因为 total 永远达不到 10，这是一个“无限循环”（参见第 161 页的常见错误 4.2）。 |
| i = 0<br>total = 0<br>while total < 0:<br>    i = i + 1<br>    total = total - i<br>print(i, total) | (No output) | 当首次检查条件时，语句 total < 0 为假，循环永远不会执行。 |
| i = 0<br>total = 0<br>while total >= 10:<br>    i = i + 1<br>    total = total + i<br>print(i, total) | (No output) | 程序员可能认为，“当和至少为 10 时停止。” 但是，循环条件控制循环何时执行，而不是何时结束。（参见第 161 页的常见错误 4.2）。 |
| i = 0<br>total = 0<br>while total >= 0:<br>    i = i + 1<br>    total = total + i<br>print(i, total) | (No output, program does not terminate) | 因为 total 总是大于或等于 0，循环会永远运行。它不产生输出，因为 print 函数位于循环体之外，如缩进所示。 |

## 不要想“我们到了吗？”

在做重复性事情时，我们大多数人都想知道何时完成。例如，你可能会想，“我要赚到至少 20,000 美元”，并将循环条件设置为 `balance >= TARGET`。

但 `while` 循环的想法恰恰相反：我被允许继续多久？正确的循环条件是 `while balance < TARGET:`。

换句话说：“只要余额小于目标值，就继续。”

![](img/750b92790cdabe8df976962ba8bc905d_183_0.png)

> > 编写循环条件时，不要问“我们到了吗？”条件决定循环会继续多久。

## 无限循环

一个非常烦人的循环错误是 *无限循环*：一个永远运行的循环，只能通过终止程序或重启计算机来停止。如果循环中有输出语句，那么许多行输出会在屏幕上闪过。否则，程序就会挂在那里，看起来什么都不做。在某些系统上，你可以通过按 Ctrl + C 来终止挂起的程序。在其他系统上，你可以关闭程序运行所在的窗口。

无限循环的一个常见原因是忘记更新控制循环的变量。

```
year = 1
while year <= 20:
    interest = balance * RATE / 100
    balance = balance + interest
```

这里程序员忘记在循环中添加 `year = year + 1` 命令。结果，year 始终保持为 1，循环永远不会结束。

无限循环的另一个常见原因是意外地递增了应该递减（或反之）的计数器。考虑这个示例：

```
year = 20
while year > 0:
    interest = balance * RATE / 100
    balance = balance + interest
    year = year + 1
```

year 变量本应被递减，而不是递增。这是一个常见错误，因为递增计数器比递减更常见，所以你的手指可能会下意识地输入 `+`。结果，year 始终大于 0，循环永远不会结束。

![](img/750b92790cdabe8df976962ba8bc905d_184_0.png)

就像这只无法停止在跑步机上奔跑的仓鼠一样，无限循环永远不会结束。

## 差一错误

考虑我们计算投资翻倍所需年数的情况：

```
year = 0
while balance < TARGET:
    year = year + 1
    interest = balance * RATE / 100
    balance = balance + interest
print("The investment doubled after", year, "years.")
```

year 应该从 0 开始还是从 1 开始？你应该测试 `balance < TARGET` 还是 `balance <= TARGET`？在这些表达式中很容易出现差一错误。

有些人试图通过随机插入 -1 或 +1 直到程序似乎能工作来解决差一错误，这是一个糟糕的策略。测试所有可能性可能需要很长时间。花一点脑力是真正的省时之举。




幸运的是，避免一处之差错误很容易，只需思考几个测试用例，并利用测试用例中的信息来为你的决策提供理由。

year 应该从 0 开始还是从 12 开始？看一个简单值的场景：初始余额为 $100，利率为 50%。第 1 年后，余额为 $150，第 2 年后为 $225，即超过 $200。所以投资在 2 年后翻了一番。循环执行了两次，每次递增 year。year 必须从 0 开始，而不是从 1 开始。

一处之差错误是在编程循环时常见的一种错误。思考几个测试用例以避免此类错误。

| 年份 | 余额 |
|---|---|
| 0 | $100 |
| 1 | $150 |
| 2 | $225 |

换句话说，balance 变量表示年末后的余额。最初，balance 变量包含第 0 年后的余额，而不是第 1 年后的余额。

接下来，测试中应该使用 < 还是 <= 比较？这更难弄清楚，因为余额恰好是初始余额两倍的情况很少见。这种情况发生的一种情形是，当利率为 100% 时。循环执行一次。此时 year 为 1，balance 恰好等于 2 * INITIAL_BALANCE。投资在第 1 年后翻了一番吗？是的。因此，循环不应再次执行。如果测试条件是 balance < 2 * INITIAL_BALANCE，循环将停止，正如它应该做的那样。如果测试条件是 balance <= 2 * INITIAL_BALANCE，循环将再执行一次。

换句话说，你在余额尚未翻倍之前继续累加利息。

## 计算机与社会 4.1 第一个错误

根据传说，第一个错误是在哈佛大学的一台巨大的机电计算机 Mark II 中发现的。它确实是由一个“虫子”引起的——一只飞蛾被困在继电器开关中。

实际上，从操作员在飞蛾旁边的日志本中留下的注释（参见照片）来看，'bug' 这个术语当时似乎已经在积极使用。

先驱计算机科学家莫里斯·威尔克斯写道：“不知怎的，在莫里斯·威尔克斯学校及之后，人们一直认为让程序正确运行不会有什么特别困难。我记得那个确切的时刻，那时我意识到，我未来生活的很大一部分将花在寻找自己程序中的错误上。”

![](img/750b92790cdabe8df976962ba8bc905d_185_0.png)

### 第一个错误

## 4.2 问题求解：手动跟踪

手动跟踪是代码执行的模拟，你逐行执行代码并跟踪变量的值。

在编程提示 3.2 中，你学习了手动跟踪的方法。当你手动跟踪代码或伪代码时，你在纸上写下变量名，在脑中执行代码的每一步，并更新变量。

最好将代码写在纸上或打印出来。使用标记（例如回形针）标记当前行。每当变量改变时，划掉旧值并在下方写出新值。当程序产生输出时，也在另一列写下输出。

考虑这个示例。显示什么值？

```
n = 1729
total = 0
while n > 0 :
    digit = n % 10
    total = total + digit
    n = n // 10
print(total)
```

有三个变量：n、total 和 digit。

![](img/750b92790cdabe8df976962ba8bc905d_186_0.png)

在进入循环之前，前两个变量分别初始化为 1729 和 0。

```
n = 1729
total = 0
while n > 0 :
    digit = n % 10
    total = total + digit
    n = n // 10
print(total)
```

![](img/750b92790cdabe8df976962ba8bc905d_186_1.png)

因为 n 大于零，进入循环。变量 digit 设置为 9（1729 除以 10 的余数）。变量 total 设置为 0 + 9 = 9。

```
n = 1729
total = 0
while n > 0 :
    digit = n % 10
    total = total + digit
    n = n // 10
print(total)
```

![](img/750b92790cdabe8df976962ba8bc905d_186_2.png)

最后，n 变为 172。（回顾一下，在除法 1729 // 10 中，余数被丢弃，因为 // 运算符执行向下取整除法。）

划掉旧值，并在旧值下方写出新值。

```
n = 1729
total = 0
while n > 0 :
    digit = n % 10
    total = total + digit
    n = n // 10
print(total)
```

| n | total | digit |
|---|---|---|
| 1729 | 0 | |
| 172 | 9 | 9 |

现在再次检查循环条件。

```
n = 1729
total = 0
while n > 0 :
    digit = n % 10
    total = total + digit
    n = n // 10
print(total)
```

因为 n 仍然大于零，重复循环。现在 digit 变为 2，total 设置为 9 + 2 = 11，n 设置为 17。

| n | total | digit |
|---|---|---|
| 1729 | 0 | |
| 172 | 9 | 9 |
| 17 | 11 | 2 |

再次重复循环，将 digit 设置为 7，total 设置为 11 + 7 = 18，n 设置为 1。

| n | total | digit |
|---|---|---|
| 1729 | 0 | |
| 172 | 9 | 9 |
| 17 | 11 | 2 |
| 1 | 18 | 7 |

最后一次进入循环。现在 digit 设置为 1，total 设置为 19，n 变为零。

| n | total | digit |
|---|---|---|
| 1729 | 0 | |
| 172 | 9 | 9 |
| 17 | 11 | 2 |
| 1 | 18 | 7 |
| 0 | 19 | 1 |

```
n = 1729
total = 0
while n > 0 :
    digit = n % 10
    total = total + digit
    n = n // 10
print(total)
```

> 因为 n 等于零，
> 此条件不为真。

条件 n > 0 现在为假。继续执行循环后的语句。

```
n = 1729
total = 0
while n > 0 :
    digit = n % 10
    total = total + digit
    n = n // 10
print(total)
```

| n | total | digit | 输出 |
|---|---|---|---|
| 1729 | 0 | | |
| 172 | 9 | 9 | |
| 17 | 11 | 2 | |
| 1 | 18 | 7 | |
| 0 | 19 | 1 | 19 |

这是一条输出语句。输出的值是 total 的值，即 19。

当然，你可以通过直接运行代码得到同样的答案。但是，手动跟踪可以让你获得仅运行代码无法获得的洞察。再次考虑每次迭代中发生的情况：

- 我们提取 n 的最后一位数字。
- 我们将该数字加到 total 中。
- 我们从 n 中去掉该数字。

换句话说，该循环计算 n 中各位数字之和。你现在知道该循环对 n 的任何值都有什么作用，而不仅仅是示例中的值。（为什么有人想要计算各位数字之和？此类操作可用于检查信用卡号和其他形式 ID 号的有效性——参见练习 P4.33。）

手动跟踪可以帮助你理解不熟悉的算法的工作原理。

手动跟踪可以显示代码或伪代码中的错误。

手动跟踪不仅能帮助你理解正确运行的代码。它是查找代码中错误的一种强大技术。当程序以你意想不到的方式运行时，拿出一张纸，在脑中逐行执行代码并跟踪变量的值。

你不需要一个可运行的程序来进行手动跟踪。你可以手动跟踪伪代码。事实上，在将伪代码翻译成实际代码之前，先手动跟踪你的伪代码以确认其正确运行，这是一个绝佳的主意。

![](img/750b92790cdabe8df976962ba8bc905d_188_0.png)

- 6. 手动跟踪以下代码，显示 n 的值和输出。

```
n = 5
while n > 0 :
    n = n - 1
    print(n)
```

- 7. 手动跟踪以下代码，显示 n 的值和输出。

```
n = 1
while n <= 3 :
    print(n)
    n = n + 1
```

- 8. 手动跟踪以下代码，假设 a 为 2，n 为 4。然后解释该代码对任意值的 a 和 n 的作用。

```
r = 1
i = 1
while i < n :
    r = r * a
    i = i + 1
```

- 9. 手动跟踪以下代码。你观察到什么错误？

```
n = 1
while n != 50 :
    print(n)
    n = n + 10
```

- 10. 以下伪代码旨在计算数字 n 中的位数：

```
count = 1
temp = n
while temp > 10
    increment count.
Divide temp by 10.0.
```

对 n = 123 和 n = 100 手动跟踪伪代码。你发现了什么错误？

### 尝试练习

现在你可以尝试章末的这些练习：R4.3、R4.6。

## 4.3 应用：处理哨兵值

> 哨兵值表示数据集的结束，但它不是数据的一部分。

在本节中，你将学习如何编写读取和处理一系列输入值的循环。

每当你读取一系列输入时，都需要某种方法来指示序列的结束。有时你很幸运，没有输入值可以是零。那么你可以提示用户继续输入数字，或输入 0 以结束序列。如果不允许零但允许负数，你可以使用 –1 来指示终止。

这样的值，不是实际输入，但作为终止信号，称为哨兵。

让我们在一个计算一组薪资值平均值的程序中应用此技术。在我们的示例程序中，我们将使用任何负值作为哨兵。员工肯定不会为负薪资工作，但可能会有志愿者免费工作。

在循环内部，我们读取一个输入。如果输入是非负的，我们就处理它。为了计算平均值，我们需要所有薪资的总和以及输入的数量。

![](img/750b92790cdabe8df976962ba8bc905d_189_0.png)

在军队中，哨兵守卫边境或通道。在计算机科学中，哨兵值表示输入序列的结束或输入序列之间的边界。





while ... :
    salary = float(input("Enter a salary or -1 to finish: "))
    if salary >= 0.0 :
        total = total + salary
        count = count + 1

任何负数都可以结束循环，但我们提示使用哨兵值 -1，这样用户无需思考输入哪个负数。请注意，只要未检测到薪资值，我们就会留在循环中。

```
while salary >= 0.0 :
    ...
```

只有一个问题：第一次进入循环时，尚未读取任何数据值。我们必须确保用一个能满足while循环条件的值初始化salary，以便循环至少执行一次。

```
salary = 0.0 # Any non-negative value will do.
```

循环结束后，我们计算并打印平均值。

以下是完整程序：

```
ch04/sentinel.py
1 ##
2 # This program prints the average of salary values that are terminated with a sentinel.
3 #
4 #
5 # Initialize variables to maintain the running total and count.
6 total = 0.0
7 count = 0
8 #
9 # Initialize salary to any non-sentinel value.
10 salary = 0.0
11 #
12 # Process data until the sentinel is entered.
13 while salary >= 0.0 :
14     salary = float(input("Enter a salary or -1 to finish: "))
15     if salary >= 0.0 :
16         total = total + salary
17         count = count + 1
18 #
19 # Compute and print the average salary.
20 if count > 0 :
21     average = total / count
22     print("Average salary is", average)
23 else :
24     print("No data was entered.")
```

## 程序运行

```
Enter a salary or -1 to finish: 10000
Enter a salary or -1 to finish: 10000
Enter a salary or -1 to finish: 40000
Enter a salary or -1 to finish: -1
Average salary is 20000.0
```

一对输入操作，称为准备读取和修改读取，可用于读取一系列值。

一些程序员不喜欢用非哨兵值初始化输入变量这一“技巧”。虽然它解决了问题，但需要在循环体中使用if语句来测试哨兵值。另一种方法是使用两个输入语句，一个在循环前获取第一个值，另一个在循环底部读取更多值：

```
salary = float(input("Enter a salary or -1 to finish: "))
while salary >= 0.0 :
    total = total + salary
    count = count + 1
    salary = float(input("Enter a salary or -1 to finish: "))
```

如果用户输入的第一个值是哨兵，则循环体永远不会执行。否则，该值的处理方式与循环的早期版本相同。循环前的输入操作称为准备读取，因为它准备或初始化循环变量。

循环底部的输入操作用于获取下一个输入。它称为修改读取，因为它在循环内修改循环变量。请注意，这是下一次迭代前执行的最后一条语句。如果用户输入哨兵值，则循环终止。否则，循环继续，处理输入。

专题4.1展示了处理哨兵值的第三种方法，该方法使用布尔变量。

现在考虑另一种情况：任何数字（正数、负数或零）都可以是可接受的输入。在这种情况下，必须使用非数字哨兵（例如字母Q）。

因为input函数从用户处获取数据并将其作为字符串返回，所以你可以检查字符串，看用户是否输入了字母Q，然后再将字符串转换为用于计算的数值：

```
inputStr = input("Enter a value or Q to quit: ")
while inputStr != "Q" :
    value = float(inputStr)
    Process value.
    inputStr = input("Enter a value or Q to quit: ")
```

请注意，转换为浮点值是在循环内作为第一条语句执行的。将其作为第一条语句，它可以同时处理准备读取和修改读取的输入字符串。

最后，考虑提示输入多个字符串的情况，例如一系列姓名。我们仍然需要一个哨兵来标记数据提取的结束。使用Q这样的字符串并不是个好主意，因为它可能是有效输入。你可以改用空字符串。当用户按下回车键而不按任何其他键时，input函数返回空字符串：

```
name = input("Enter a name or press the Enter key to quit: ")
while name != "" :
    Process name.
    inputStr = input("Enter a name or press the Enter key to quit: ")
```

![](img/750b92790cdabe8df976962ba8bc905d_191_0.png)

- 11. 当用户在提示输入值时立即键入-1，sentinel.py程序会打印什么？

- 12. 为什么sentinel.py程序有两个salary >= 0.0形式的检查？

- 13. 如果将sentinel.py中salary变量的初始化更改为salary = -1，会发生什么？

- 14. 在本节的第二个示例中，我们提示用户“输入一个值或输入Q退出。”当用户输入不同的字母时会发生什么？

**练习** 现在你可以尝试本章末尾的这些练习：R4.14, P4.28, P4.29。

## 专题 4.1

### 使用布尔变量处理哨兵值

哨兵值也可以使用布尔变量来处理循环终止：

```
done = False
while not done :
    value = float(input("Enter a salary or -1 to finish: "))
    if value < 0.0 :
        done = True
    else :
        Process value.
```

循环终止的实际测试在循环中间，而不是在顶部。这被称为“循环和一半”，因为必须进入循环一半才能知道是否需要终止。作为替代方案，你可以使用break语句：

```
while True :
    value = float(input("Enter a salary or -1 to finish: "))
    if value < 0.0 :
        break
    Process value.
```

break语句跳出包围的循环，与循环条件无关。遇到break语句时，循环终止，并执行循环后的语句。

在循环和一半的情况下，break语句可能有益。但很难制定明确的规则来判断何时安全、何时应避免使用。本书不使用break语句。

## 专题 4.2

### 输入和输出重定向

考虑计算输入序列平均值的sentinel.py程序。如果你使用这样的程序，那么很可能这些值已经在文件中，而你不得不重新全部输入一遍，这似乎很可惜。你的操作系统的命令行界面提供了一种方法，将文件链接到程序的输入，就好像文件中的所有字符都是由用户实际输入的一样。如果你输入

```
python sentinel.py < numbers.txt
```

程序将被执行，但不再期望来自键盘的输入。所有输入命令都从文件numbers.txt获取输入。此过程称为*输入重定向*。

输入重定向是测试程序的绝佳工具。当你开发程序并修复其错误时，每次运行程序都要反复输入相同的输入，这很无聊。花几分钟将输入放入文件，并使用重定向。

> 使用输入重定向从文件读取输入。使用输出重定向将程序输出捕获到文件中。

你也可以重定向输出。在这个程序中，这并不特别有用。如果你运行python sentinel.py < numbers.txt > output.txt，文件output.txt将包含输入提示和输出，例如

```
Enter a salary or -1 to finish:
Enter a salary or -1 to finish:
Enter a salary or -1 to finish:
Enter a salary or -1 to finish:
Average salary is 15
```

但是，重定向输出对于产生大量输出的程序显然很有用。你可以格式化或打印包含输出的文件。

## 4.4 问题解决：分镜脚本

> 分镜脚本由动作序列中每个步骤的带注释草图组成。

当你设计一个与用户交互的程序时，你需要为该交互制定计划。用户提供哪些信息，按什么顺序？你的程序会显示哪些信息，以什么格式？出现错误时应该发生什么？程序何时退出？

这种规划与电影或电脑游戏的开发类似，其中使用分镜脚本来规划动作序列。分镜脚本由显示每个步骤草图的面板组成。注释解释正在发生的事情并注明任何特殊情况。分镜脚本也用于软件开发——参见图3。

在开始设计程序时，制作分镜脚本非常有帮助。你需要问自己，为了计算程序用户想要的答案，你需要哪些信息。你需要决定如何呈现这些答案。这些

![](img/750b92790cdabe8df976962ba8bc905d_193_0.png)

图 3

Web应用程序设计的分镜脚本





编写分镜脚本有助于你理解程序所需的输入和输出。

这些是在设计计算答案的算法之前需要确定的重要考虑因素。

让我们看一个简单的例子。我们想编写一个程序，帮助用户解决诸如“1品脱中有多少汤匙？”或“30厘米中有多少英寸？”之类的问题。

用户提供哪些信息？

- 要转换的数量和单位
- 要转换到的单位

如果有多个数量怎么办？用户可能有一整张厘米数值表需要转换成英寸。

如果用户输入程序无法处理的单位，比如 ångström，怎么办？

如果用户要求不可能的转换，比如英寸到加仑，怎么办？

让我们从一个分镜脚本面板开始。最好用不同颜色写出用户输入。（如果没有彩色笔，可以下划线。）

```
Converting a Sequence of Values

What unit do you want to convert from? cm
What unit do you want to convert to? in
Enter values, terminated by zero    Allows conversion of multiple values
30
30 cm = 11.81 in
100    Format makes clear what got converted
100 cm = 39.37 in
0
What unit do you want to convert from?
```

分镜脚本展示了我们如何处理潜在的混淆。想知道30厘米等于多少英寸的用户可能没有仔细阅读第一个提示并指定英寸。但输出则是“30 in = 76.2 cm”，提醒用户出现了问题。

分镜脚本还提出了一个问题。用户怎么知道“cm”和“in”是有效单位？“centimeter”和“inches”也行吗？当用户输入错误单位时会发生什么？让我们制作另一个分镜脚本来演示错误处理。

```
Handling Unknown Units (needs improvement)

What unit do you want to convert from? cm
What unit do you want to convert to? inches
Sorry, unknown unit.
What unit do you want to convert to? inch
Sorry, unknown unit.
What unit do you want to convert to? grrr
```

为了消除沮丧，最好列出用户可以提供的单位。

```
From unit (in, ft, mi, mm, cm, m, km, oz, lb, g, kg, tsp, tbsp, pint, gal): cm
To unit: in
No need to list the units again
```

我们改用更简短的提示，以便容纳所有单位名称。练习R4.20探讨了一种替代方法。

还有我们尚未解决的另一个问题。用户如何退出程序？第一个分镜脚本暗示程序将永远运行下去。

我们可以在看到终止输入序列的哨兵值后询问用户。

```
Exiting the Program
From unit (in, ft, mi, mm, cm, m, km, oz, lb, g, kg, tsp, tbsp, pint, gal): cm
To unit: in
Enter values, terminated by zero
30
30 cm = 11.81 in
0
More conversions (y, n)? n
(Program exits)
```

从这个案例研究可以看出，分镜脚本对于开发可运行的程序至关重要。你需要知道用户交互的流程，以便构建你的程序。

![](img/750b92790cdabe8df976962ba8bc905d_195_0.png)

- 15. 为读取若干测试分数并打印平均分的程序提供一个分镜脚本面板。该程序只需处理一组分数。不必担心错误处理。

- 16. Google有一个简单的单位转换界面。你只需输入问题，即可得到答案。

![](img/750b92790cdabe8df976962ba8bc905d_195_1.png)

为Python程序中的等效界面制作分镜脚本。展示一切顺利的场景，并展示两种错误的处理。

- 17. 考虑Self Check 15中程序的修改。假设我们想在计算平均分之前丢弃最低分。为用户只提供一个分数的情况提供一个分镜脚本。

- 18. 在Python中实现以下分镜脚本有什么问题？

```
Computing Multiple Averages
Enter scores: 90 80 90 100 80
The average is 88
Enter scores: 100 70 70 100 80
The average is 84
Enter scores: -1
-1 is used as a sentinel to exit the program
(Program exits)
```

- 19. 为比较在两种利率下，10,000美元投资在给定年限内的增长的程序制作一个分镜脚本。

练习 现在你可以尝试本章末尾的练习：R4.20、R4.21、R4.22。

## 4.5 常见循环算法

在以下各节中，我们将讨论一些作为循环实现的最常见算法。你可以将它们作为循环设计的起点。

### 4.5.1 求和与平均值

> 要计算平均值，请保存所有值的总和和计数。

计算若干输入的总和是一项非常常见的任务。保持一个运行总和，即你向其中添加每个输入值的变量。当然，总和应初始化为0。

```
total = 0.0
inputStr = input("Enter value: ")
while inputStr != "" :
    value = float(inputStr)
    total = total + value
    inputStr = input("Enter value: ")
```

请注意，total变量是在循环外创建和初始化的。我们希望循环将用户输入的每个值添加到该变量中。

要计算平均值，请计算你有多少个值，然后除以计数。请务必检查计数不为零。

```
total = 0.0
count = 0
inputStr = input("Enter value: ")
while inputStr != "" :
    value = float(inputStr)
    total = total + value
    count = count + 1
    inputStr = input("Enter value: ")
if count > 0 :
    average = total / count
else:
    average = 0.0
```

### 4.5.2 计数匹配项

> 要计数满足条件的值，请检查所有值，并为每个匹配项递增计数器。

你常常想知道有多少个值满足特定条件。例如，你可能想计算一组整数中有多少个负值。保持一个计数器，即初始化为0并在每次匹配时递增的变量。

![](img/750b92790cdabe8df976962ba8bc905d_197_0.png)

在计数匹配项的循环中，每次找到匹配项时都会递增计数器。

```
negatives = 0
inputStr = input("Enter value: ")
while inputStr != "":
    value = int(inputStr)
    if value < 0:
        negatives = negatives + 1
    inputStr = input("Enter value: ")

print("There were", negatives, "negative values.")
```

请注意，negatives变量是在循环外创建和初始化的。我们希望循环为用户输入的每个负值将negatives递增1。

### 4.5.3 直到找到匹配项为止提示

在第3章中，我们在使用用户提供的值进行计算之前检查其是否有效。如果输入了无效数据，我们会打印错误消息并结束程序。但是，与其结束程序，不如不断要求用户输入数据，直到提供正确值。例如，假设你要求用户输入一个小于100的正值：

```
valid = False
while not valid :
    value = int(input("Please enter a positive value < 100: "))
    if value > 0 and value < 100 :
        valid = True
    else :
        print("Invalid input.")
```

### 4.5.4 最大值和最小值

> 要找到最大值，每当看到更大的值时，就更新目前为止看到的最大值。

要计算序列中的最大值，请保存一个存储你遇到的最大元素的变量，并在找到更大值时更新它：

```
largest = int(input("Enter a value: "))
inputStr = input("Enter a value: ")
while inputStr != "":
    value = int(inputStr)
    if value > largest :
        largest = value
    inputStr = input("Enter a value: ")
```

此算法要求至少有一个输入，用于初始化largest变量。第二个输入操作充当循环的预读。

要计算最小值，只需反转比较：

```
smallest = int(input("Enter a value: "))
inputStr = input("Enter a value: ")
while inputStr != "":
    value = int(inputStr)
    if value < smallest :
        smallest = value
    inputStr = input("Enter a value: ")
```

![](img/750b92790cdabe8df976962ba8bc905d_198_0.png)

要找到最高公交车乘客的身高，请记住目前为止的最大值，并在看到更高者时更新它。

### 4.5.5 比较相邻值

要比较相邻输入，请将前一个输入存储在变量中。

在循环中处理一系列值时，你有时需要将一个值与紧随其前的值进行比较。例如，假设你想检查1 7 2 9 9 4 9这样的输入序列是否包含相邻重复项。

现在你面临一个挑战。考虑读取值的典型循环：

```
inputStr = input("Enter a value: ")
while inputStr != "" :
    value = int(inputStr)
    ...
    inputStr = input("Enter a value: ")
```

你如何将当前输入与前一个输入进行比较？在任何时候，value都包含当前输入，覆盖前一个值。

答案是存储前一个输入，如下所示：

```
inputStr = input("Enter a value: ")
while inputStr != "" :
    previous = value
    value = int(inputStr)
    if value == previous :
        print("Duplicate input")
    inputStr = input("Enter a value: ")
```

![](img/750b92790cdabe8df976962ba8bc905d_198_1.png)

比较相邻值时，将前一个值存储在变量中。

还有一个问题。第一次进入循环时，value尚未被赋值。你可以通过在循环外进行一次初始输入操作来解决这个问题：

```
value = int(input("Enter a value: "))
inputStr = input("Enter a value: ")
while inputStr != "" :
    previous = value
    value = int(inputStr)
    if value == previous :
        print("Duplicate input")
    inputStr = input("Enter a value: ")
```



这里是一个示例程序，说明了一些常见的循环算法：

### ch04/grades.py

```
##
# This program computes information related to a sequence of grades obtained
# from the user. It computes the number of passing and failing grades,
# computes the average grade and finds the highest and lowest grade.
#
#
# Initialize the counter variables.
numPassing = 0
numFailing = 0

# Initialize the variables used to compute the average.
total = 0
count = 0

# Initialize the min and max variables.
minGrade = 100.0 # Assuming 100 is the highest grade possible.
maxGrade = 0.0

# Use an event-controlled loop with a priming read to obtain the grades.
grade = float(input("Enter a grade or -1 to finish: "))
while grade >= 0.0 :
    # Increment the passing or failing counter.
    if grade >= 60.0 :
        numPassing = numPassing + 1
    else :
        numFailing = numFailing + 1

    # Determine if the grade is the min or max grade.
    if grade < minGrade :
        minGrade = grade
    if grade > maxGrade :
        maxGrade = grade

    # Add the grade to the running total.
    total = total + grade
    count = count + 1

    # Read the next grade.
    grade = float(input("Enter a grade or -1 to finish: "))

# Print the results.
if count > 0 :
    average = total / count
    print("The average grade is %.2f" % average)
    print("Number of passing grades is", numPassing)
    print("Number of failing grades is", numFailing)
    print("The maximum grade is %.2f" % maxGrade)
    print("The minimum grade is %.2f" % minGrade)
```

![](img/750b92790cdabe8df976962ba8bc905d_199_0.png)

- 20. 在第 4.5.1 节的算法中，如果未提供任何用户输入，会计算什么总数？

- 21. 如何计算所有正输入的总和？

- 22. 为什么在第 4.5.2 节的算法中，输入字符串是在循环内部转换为整数，而不是在从用户读取值时立即转换？

- 23. 下面用于查找最小输入值的循环有什么问题？

    ```
    smallest = 0
    inputStr = input("Enter a value: ")
    while inputStr != "":
        value = int(inputStr)
        if value < smallest :
            smallest = value
        inputStr = input("Enter a value: ")
    ```

- 24. 在第 4.5.4 节的算法中，如果根本没有提供任何输入，会发生什么？如何克服这个问题？

练习
现在你可以尝试本章末尾的这些练习：P4.2、P4.5。

## 4.6 for 循环

通常，你需要访问字符串中的每个字符。for 循环（参见语法 4.2）使这一过程特别容易编程。例如，假设我们想打印一个字符串，每行一个字符。我们不能简单地使用 print 函数打印字符串。相反，我们需要遍历字符串中的字符并逐个打印每个字符。以下是使用 for 循环完成此任务的方法：

```
stateName = "Virginia"
for letter in stateName :
    print(letter)
```

其输出结果为

```
V
i
r
g
i
n
i
a
```

![](img/750b92790cdabe8df976962ba8bc905d_200_0.png)

循环体针对字符串 stateName 中的每个字符执行一次，从第一个字符开始。在每次循环迭代开始时，下一个字符被赋值给变量 letter。然后执行循环体。你应该将此循环读作“对 stateName 中的每个字母”。此循环等同于以下使用显式索引变量的 while 循环：

```
i = 0
while i < len(stateName) :
    letter = stateName[i]
    print(letter)
    i = i + 1
```

请注意 for 循环和 while 循环之间的一个重要区别。在 for 循环中，元素变量被依次赋值为 stateName[0]、stateName[1] 等等。在 while 循环中，索引变量 i 被依次赋值为 0、1 等等。

### 语法 4.2 for 语句

![](img/750b92790cdabe8df976962ba8bc905d_201_0.png)

> for 循环用于遍历容器中的元素。

for 循环可用于遍历任何**容器**的内容，容器是包含或存储一组元素的对象。因此，字符串是一个存储字符串中字符集合的容器。在后续章节中，我们将探讨 Python 中可用的其他类型的容器。

如前面各节所示，遍历整数范围的计数控制循环非常常见。为了简化此类循环的创建，Python 提供了 range 函数来生成可与 for 循环一起使用的整数序列。循环

```
for i in range(1, 10) :   # i = 1, 2, 3, ..., 9
    print(i)
```

打印从 1 到 9 的顺序值。range 函数根据其参数生成一系列值。range 函数的第一个参数是序列中的第一个值。只要值小于第二个参数，就将其包含在序列中。此循环等同于以下 while 循环：

```
i = 1
while i < 10 :
    print(i)
    i = i + 1
```

请注意，结束值（range 函数的第二个参数）不包含在序列中，因此等效的 while 循环也会在达到该值之前停止。

默认情况下，range 函数以步长 1 创建序列。可以通过将步长值作为第三个参数包含在函数中来更改此行为：

```
for i in range(1, 10, 2) :   # i = 1, 3, 5, ..., 9
    print(i)
```

现在，只打印从 1 到 9 的奇数值。我们也可以让 for 循环递减而不是递增：

```
for i in range(10, 0, -1) :   # i = 10, 9, 8, ..., 1
    print(i)
```

最后，你可以使用只有一个参数的 range 函数。在这种情况下，值的范围从零开始。

```
for i in range(10) :   # i = 0, 1, 2, ..., 9
    print("Hello")   # Prints Hello ten times
```

### 语法 4.3 带 range 函数的 for 语句

```
Syntax for variable in range(...) :
    statements

for i in range(5) :
    print(i) # Prints 0 1 2 3 4

for i in range(1, 5) :
    print(i) # Prints 1 2 3 4

for i in range(1, 11, 2) :
    print(i) # Prints 1 3 5 7 9
```

在这种形式中，序列是从 0 到参数减 1 的值，步长为 1。当我们需要简单地执行给定次数的循环体时，这种形式非常有用，如前面的示例所示。有关更多示例，请参见表 2。

for 循环的一个典型用例是。我们想打印储蓄账户在若干年内的余额，如下表所示：

| 年份 | 余额 |
|---|---|
| 1 | 10500.00 |
| 2 | 11025.00 |
| 3 | 11576.25 |
| 4 | 12155.06 |
| 5 | 12762.82 |

for 循环模式适用，因为变量 year 从 1 开始，然后以恒定增量移动，直到达到目标：

```
for year in range(1, numYears + 1) :
    Update balance.
    Print year and balance.
```

以下是完整程序。图 4 显示了相应的流程图。

![](img/750b92790cdabe8df976962ba8bc905d_202_0.png)

图 4 for 循环的流程图

### ch04/investment.py

```
## This program prints a table showing the growth of an investment.
#
# Define constant variables.
RATE = 5.0
INITIAL_BALANCE = 10000.0
# Obtain the number of years for the computation.
numYears = int(input("Enter number of years: "))
# Print the table of balances for each year.
balance = INITIAL_BALANCE
for year in range(1, numYears + 1) :
    interest = balance * RATE / 100
    balance = balance + interest
    print("%4d %10.2f" % (year, balance))
```

### 程序运行

```
Enter number of years: 10
1 10500.00
2 11025.00
3 11576.25
4 12155.06
5 12762.82
6 13400.96
7 14071.00
8 14774.55
9 15513.28
10 16288.95
```

### 表 2 for 循环示例

| 循环 | i 的值 | 注释 |
| :--- | :--- | :--- |
| `for i in range(6) :` | 0, 1, 2, 3, 4, 5 | 请注意，循环执行 6 次。 |
| `for i in range(10, 16) :` | 10, 11, 12, 13, 14, 15 | 结束值从不包含在序列中。 |
| `for i in range(0, 9, 2) :` | 0, 2, 4, 6, 8 | 第三个参数是步长值。 |
| `for i in range(5, 0, -1) :` | 5, 4, 3, 2, 1 | 使用负步长值进行递减计数。 |

- 25. 将 investment.py 程序中的 for 循环编写为 while 循环。

- 26. 以下循环打印多少个数字？

    ```
    for n in range(10, -1, -1) :
        print(n)
    ```

- 27. 编写一个 for 循环，打印 10 到 20 之间（包含）的所有偶数。

- 28. 编写一个 for 循环，计算从 1 到 n 的整数总和。





29. 你会如何修改 investment.py 程序的循环，以打印所有余额，直到投资翻倍？

Practice It 现在你可以尝试本章末尾的练习：R4.18、R4.19、P4.8。

## Programming Tip 4.1

### 计算迭代次数

为循环找到正确的下界和上界可能会让人困惑。应该从 0 开始还是从 1 开始？应该使用 < 还是 <= 作为终止条件？

计算迭代次数是更好地理解循环的非常有用的方法。对于具有不对称边界的循环，计数更容易。循环

```
i = a
while i < b :
    ...
    i = i + 1
```

执行 b - a 次。等效的 for 循环也是如此

```
for i in range(a, b) :
```

这些不对称边界对于遍历字符串中的字符特别有用：循环

```
for i in range(0, len(str)) :
    do something with i and str[i]
```

运行 len(str) 次，且 i 遍历从 0 到 len(str) - 1 的所有有效字符串位置。（因为这些循环非常常见，你可以在调用 range 函数时省略 0。）

具有对称边界的循环，

```
i = a
while i <= b :
    ...
    i = i + 1
```

执行 b - a + 1 次。这个 "+1" 是许多编程错误的根源。例如，当 a 为 10，b 为 20 时，i 将依次取值 10、11、12、13、14、15、16、17、18、19 和 20。这些是十一个值：20 - 10 + 1。

可视化这个 "+1" 错误的一种方法是看篱笆。每个区间左侧有一个篱笆柱，最后一个区间右侧还有一个最终柱。忘记计算最后一个值通常被称为“篱笆柱错误”。

在 Python for 循环中，这个 "+1" 可能非常明显：

```
for year in range(1, numYears + 1) :
```

你必须指定一个上界，它比要包含在范围内的最后一个值大 1。

![](img/750b92790cdabe8df976962ba8bc905d_204_0.png)

对于有四个区间的篱笆，你需要多少根柱子？对于此类问题，很容易“差一”吗？

## 编写循环

本操作指南将引导你完成实现循环语句的过程。

### 问题陈述

读取十二个温度值（每个月一个），并显示温度最高的月份编号。例如，根据 http://worldclimate.com，死亡谷的平均最高气温（按月顺序，摄氏度）为：18.2 22.6 26.4 31.1 36.6 42.2 45.7 44.5 40.2 33.1 24.2 17.6 在这种情况下，温度最高（45.7 摄氏度）的月份是七月，程序应显示 7。

![](img/750b92790cdabe8df976962ba8bc905d_205_0.png)

![](img/750b92790cdabe8df976962ba8bc905d_205_1.png)

### 步骤 1

确定循环内部必须完成的工作。

- 读取另一个项目。
- 更新一个值（例如银行余额或总计）。
- 递增计数器。

如果你无法弄清楚循环内部需要什么，先写下如果你亲手解决问题会采取的步骤。例如，对于最高温度问题，你可能会写

```
Read first value.
Read second value.
If second value is higher than the first, set highest temperature to that value, highest month to 2.
Read next value.
If value is higher than the first and second, set highest temperature to that value, highest month to 3.
Read next value.
If value is higher than the highest temperature seen so far, set highest temperature to that value,
highest month to 4.
...
```

现在查看这些步骤，并将其归纳为一组可以放入循环体中的统一操作。第一个操作很简单：

```
Read next value.
```

下一个操作更棘手。在我们的描述中，我们使用了“高于第一个”、“高于第一个和第二个”和“高于迄今看到的最高温度”等测试。我们需要确定一个适用于所有迭代的单一测试。最后一种表述是最通用的。同样，我们必须找到一种通用的方法来设置最高月份。我们需要一个存储当前月份的变量，范围从 1 到 12。然后我们可以制定第二个循环操作：

```
If value is higher than the highest temperature,
set highest temperature to that value,
and set highest month to current month.
```

总而言之，我们的循环是

```
Repeat
Read next value.
If value is higher than the highest temperature,
set highest temperature to that value.
set highest month to current month.
Increment current month.
```

### 步骤 2 指定循环条件。

你希望在循环中达到什么目标？典型示例包括

- 计数器是否已达到其最终值？
- 是否已读取最后一个输入值？
- 一个值是否已达到给定阈值？

在我们的示例中，我们只希望当前月份达到 12。

### 步骤 3 确定循环类型。

我们区分两种主要的循环类型。计数控制循环执行确定的次数。在事件控制循环中，迭代次数事先未知——循环执行直到发生某个事件。

计数控制循环可以实现为 for 语句。for 语句可以遍历容器（如字符串）的各个元素，也可以与 range 函数一起用于遍历整数序列。

事件控制循环实现为 while 语句，其中循环条件决定循环何时终止。有时，终止循环的条件会在循环体中间发生变化。在这种情况下，你可以使用一个布尔变量来指定何时准备好退出循环；这样的变量称为标志。遵循以下模式：

```
done = False
while not done :
    Do some work.
    If all work has been completed :
        done = True
    else :
        Do more work.
```

总结，

- 如果你需要遍历容器的所有元素，而不考虑它们的位置，请使用普通 for 循环。
- 如果你需要遍历整数范围，请使用带 range 函数的 for 循环。
- 否则，使用 while 循环。

在我们的示例中，我们读取 12 个温度值。因此，我们选择一个使用 range 函数遍历整数序列的 for 循环。

### 步骤 4 设置首次进入循环时的变量。

列出循环中使用和更新的所有变量，并确定如何初始化它们。通常，计数器初始化为 0 或 1，总计初始化为 0。

在我们的示例中，变量为

```
currentMonth
highestValue
highestMonth
```

我们需要小心如何设置最高温度值。不能简单地将其设置为 0。毕竟，我们的程序需要处理南极洲的温度值，这些值可能都是负数。

一个好的选择是将最高温度值设置为第一个输入值。当然，那样的话我们需要记住只再读取 11 个值，且当前月份从 2 开始。

我们还需要将最高月份初始化为 1。毕竟，在澳大利亚城市，我们可能永远找不到比一月更温暖的月份。

### 步骤 5 循环结束后处理结果。

在许多情况下，所需结果只是循环体中更新的一个变量。例如，在我们的温度程序中，结果是最高月份。有时，循环计算有助于最终结果的值。例如，假设你被要求计算平均温度。那么循环应计算总和，而不是平均值。循环完成后，你就可以计算平均值：用总和除以输入的数量。

### 这是我们的完整循环：

```
Read first value; store as highestValue.
highestMonth = 1
For currentMonth from 2 to 12
  Read next value.
  If value is higher than the highest value
    Set highest value to that value.
    Set highest month to current month.
```

### 步骤 6 使用典型示例跟踪循环。

如第 4.2 节所述，手动跟踪你的循环代码。选择不太复杂的示例值——执行循环 3-5 次足以检查最常见的错误。在首次和最后一次进入循环时要特别注意。

有时，你希望做一些小修改以使手动跟踪可行。例如，在手动跟踪投资翻倍问题时，使用 20% 的利率而不是 5%。在手动跟踪温度循环时，使用 4 个数据值，而不是 12。

假设数据为 22.6 36.6 44.5 24.2。以下是跟踪：

| 当前月份 | 当前值 | 最高月份 | 最高值 |
| :--- | :--- | :--- | :--- |
| / | / | / | 22.6 |
| 2 | 36.6 | 2 | 36.6 |
| 3 | 44.5 | 3 | 44.5 |
| 4 | 24.2 | | |

跟踪表明最高月份和最高值已正确设置。

### 步骤 7 在 Python 中实现循环。

以下是我们 Python 的循环。练习 P4.4 要求你完成程序。

```
highestValue = int(input("Enter a value: "))
highestMonth = 1
for currentMonth in range(2, 13) :
  nextValue = int(input("Enter a value: "))
  if nextValue > highestValue :
    highestValue = nextValue
    highestMonth = currentMonth
print(highestMonth)
```

## 4.7 嵌套循环

在第 3.3 节中，你学习了如何嵌套两个 if 语句。同样，复杂的迭代有时需要嵌套循环：一个循环嵌套在另一个循环语句中。处理表格时，嵌套循环会自然出现。外层循环遍历表格的所有行。内层循环处理当前行中的列。





当循环体中包含另一个循环时，这些循环就是嵌套的。嵌套循环的典型用途是打印带有行和列的表格。

在本节中，你将看到如何打印表格。为简单起见，我们将打印 x 的幂，即 x^2，如右侧表格所示。

| x^1 | x^2 | x^3 | x^4 |
|---|---|---|---|
| 1 | 1 | 1 | 1 |
| 2 | 4 | 8 | 16 |
| 3 | 9 | 27 | 81 |
| ... | ... | ... | ... |
| 10 | 100 | 1000 | 10000 |

下面是打印表格的伪代码：

```
Print table header.
For x from 1 to 10
    Print table row.
    Print new line.
```

如何打印表格行？你需要为每个指数打印一个值。这需要第二个循环。

```
For n from 1 to 4
    Print x^n.
```

这个循环必须放在前面的循环内部。我们说内层循环嵌套在外层循环中。

外层循环中有 10 行。对于每个 x，程序在内层循环中打印四列（参见图 5）。因此，总共打印 10 x 4 = 40 个值。

在这个程序中，我们希望在同一行上显示多个打印语句的结果。如专题 4.3 所示，这是通过向 print 函数添加参数 end="" 来实现的。

![](img/750b92790cdabe8df976962ba8bc905d_208_0.png)

图 5 嵌套循环流程图

数字时钟的小时和分钟显示是嵌套循环的一个示例。小时循环 12 次，对于每个小时，分钟循环 60 次。

![](img/750b92790cdabe8df976962ba8bc905d_209_0.png)

## ch04/powertable.py

```
##
# This program prints a table of powers of x.
#
# Initialize constant variables for the max ranges.
XMAX = 4
YMAX = 10

# Print table header.
for n in range(1, XMAX + 1) :
    print("%10d" % n, end="")

print()

for n in range(1, XMAX + 1) :
    print("%10s" % "x", end="")

print("\n", "-" * 35)

# Print table body.
for x in range(1, XMAX + 1) :
    # Print the x row in the table.
    for n in range(1, XMAX + 1) :
        print("%10.0f" % x ** n, end="")

print()
```

## 程序运行

| 1 | 2 | 3 | 4 |
|---|---|---|---|
| x | x | x | x |
| 1 | 1 | 1 | 1 |
| 2 | 4 | 8 | 16 |
| 3 | 9 | 27 | 81 |
| 4 | 16 | 64 | 256 |
| 5 | 25 | 125 | 625 |
| 6 | 36 | 216 | 1296 |
| 7 | 49 | 343 | 2401 |
| 8 | 64 | 512 | 4096 |
| 9 | 81 | 729 | 6561 |
| 10 | 100 | 1000 | 10000 |

- 30. 为什么在内层循环中抑制换行（使用 end=""），但在外层循环中不抑制？
- 31. 你如何修改程序以显示从 x^0 到 x^5 的所有幂？
- 32. 如果你做了自检 31 中的更改，将显示多少个值？
- 33. 以下嵌套循环显示什么？

```
for i in range(3) :
    for j in range(1, 4) :
        print(i + j, end="")
    print()
```

- 34. 编写嵌套循环，生成以下括号模式：

```
for i in range(3) :
    for j in range(1, 4) :
        print(i + j, end="")
    print()
```

[][][][]
[][][][]
[][][][]
[][][][]

### 练习

现在你可以尝试本章末尾的练习：R4.26, P4.18, P4.22。

| 嵌套循环 | 输出 | 说明 |
|---|---|---|
| for i in range(3) :<br>    for j in range(4) :<br>        print("*", end="")<br>    print() | ****<br>****<br>**** | 打印 3 行，每行 4 个星号。 |
| for i in range(4) :<br>    for j in range(3) :<br>        print("*", end="")<br>    print() | ***<br>***<br>***<br>*** | 打印 4 行，每行 3 个星号。 |
| for i in range(4) :<br>    for j in range(i + 1) :<br>        print("*", end="")<br>    print() | *<br>**<br>***<br>**** | 打印 4 行，长度分别为 1、2、3 和 4。 |
| for i in range(3) :<br>    for j in range(5) :<br>        if j % 2 == 1 :<br>            print("*", end="")<br>        else :<br>            print("-", end="")<br>    print() | -*-*-*<br>-*-*-*<br>-*-*-* | 打印交替的短横线和星号。 |
| for i in range(3) :<br>    for j in range(5) :<br>        if i % 2 == j % 2 :<br>            print("*", end="")<br>        else :<br>            print(" ", end="")<br>    print() | * * *<br> * * <br>* * * | 打印棋盘格图案。 |

## print 函数的特殊形式

Python 提供了一种特殊形式的 print 函数，可防止其在显示参数后换行。

```
print(value1, value2, ..., value_n, end="")
```

例如，以下两条语句的输出

```
print("00", end="")
print(3 + 4)
```

是单行

```
007
```

通过将 `end=""` 作为第一个 print 函数的最后一个参数，我们表示在显示第一个参数后打印一个空字符串，而不是换行。下一个 print 函数的输出将从上一个输出结束的同一行开始。

`end=""` 参数称为 *命名参数*。命名参数允许你指定为函数或方法定义的特定可选参数的内容。虽然命名参数可以与许多 Python 内置函数和方法一起使用，但我们在本书中将其使用限制在 print 函数。

## 平均考试成绩

![](img/750b92790cdabe8df976962ba8bc905d_211_0.png)

![](img/750b92790cdabe8df976962ba8bc905d_211_1.png)

**问题描述** 反复读取和处理多组值是很常见的。编写一个可用于计算多个学生平均考试成绩的程序。每个学生的考试成绩数量相同。

## 步骤 1 理解问题。

要计算一个学生的平均考试成绩，我们必须输入并汇总该学生的所有成绩。这可以通过循环完成。但我们需要计算多个学生的平均成绩。因此，必须为课程中的每个学生重复计算单个学生的平均成绩。这需要一个嵌套循环。内层循环将处理一个学生的成绩，外层循环将为每个学生重复该过程。

- 提示用户输入考试次数。
- 对每个学生重复
- 处理学生的考试成绩。
- 打印学生的考试平均成绩。

## 步骤 2 计算一个学生的平均成绩。

第 4.5.1 节中的算法可用于提取成绩并计算平均值。然而，本题的区别在于，我们可以为每个学生读取固定数量的成绩，而不是读取直到输入哨兵值。因为我们知道需要读取多少个成绩，所以可以使用带有 range 函数的 for 循环：

```
total_score = 0
for i in range(1, numExams + 1) :
    Read the next exam score.
    Add the exam score to the total score.
Compute the exam average.
Print the exam average.
```

## 步骤 3 对每个学生重复该过程。

因为我们要计算多个学生的平均考试成绩，所以必须为每个学生重复步骤 2 中的任务。因为我们不知道有多少学生，所以将使用带有哨兵值的 while 循环。但哨兵值应该是什么？为简单起见，它可以基于一个简单的是或否的问题。在用户输入一个学生的成绩后，我们可以提示用户是否希望为另一个学生输入成绩：

```
moreGrades = input("Enter exam grades for another student (Y/N)? ")
moreGrades = moreGrades.upper()
```

否响应作为终止条件。因此，每次用户在提示符处输入 "Y" 时，循环将再次执行。

我们将使用循环条件 moreGrades == "y"，并将循环变量初始化为包含字符串 "y"。这允许循环至少执行一次，以便用户在被提示是或否响应之前可以输入第一个学生的成绩。

```
moreGrades = "y"
while moreGrades == "y" :
    Enter grades for one student.
    Compute average grade for one student.
    moreGrades = input("Enter exam grades for another student (Y/N)? ")
    moreGrades = moreGrades.upper()
```

## 步骤 4 在 Python 中实现你的解决方案。

下面是完整程序：

```
ch04/examaverages.py
1 ##
2 # This program computes the average exam grade for multiple students.
3 #
4 #
5 # Obtain the number of exam grades per student.
6 numExams = int(input("How many exam grades does each student have? "))
7 #
8 # Initialize moreGrades to a non-sentinel value.
9 moreGrades = "y"
10 #
11 # Compute average exam grades until the user wants to stop.
12 while moreGrades == "y" :
13     # Compute the average grade for one student.
14     print("Enter the exam grades.")
15     total = 0
16     for i in range(1, numExams + 1) :
17         score = int(input("Exam %d: " % i)) # Prompt for each exam grade.
18         total = total + score
19     #
20     average = total / numExams
21     print("The average is %.2f" % average)
22 #
23 # Prompt as to whether the user wants to enter grades for another student.
24 moreGrades = input("Enter exam grades for another student (Y/N)? ")
25 moreGrades = moreGrades.upper()
```





## 4.8 处理字符串

循环的常见用途是处理或计算字符串。例如，您可能需要统计字符串中一个或多个字符出现的次数，或验证字符串的内容是否满足特定条件。在本节中，我们将探讨几种基本的字符串处理算法。

### 4.8.1 计算匹配项

在第 4.5.2 节中，我们了解了如何统计满足特定条件的值的数量。我们也可以将此任务应用于字符串。例如，假设您需要统计字符串中包含的大写字母数量。

```python
uppercase = 0
for char in sentence :
    if char.isupper() :
        uppercase = uppercase + 1
```

此循环遍历字符串中的字符，并检查每个字符是否为大写字母。当找到大写字母时，大写计数器会加一。例如，如果字符串包含 "My Fair Lady"，uppercase 会递增三次（当 char 为 M、F 和 L 时）。

> 使用 in 运算符将字符与多个选项进行比较。

有时，您需要统计字符串中多个字符出现的次数。例如，假设我们想知道一个单词中包含多少个元音。与其将单词中的每个字母分别与五个元音进行比较，不如使用 in 运算符和一个包含这五个字母的字符串字面量：

```python
vowels = 0
for char in word :
    if char.lower() in "aeiou" :
        vowels = vowels + 1
```

请注意逻辑表达式中 lower 方法的用法。该方法用于在检查是否为元音之前，将每个大写字母转换为其对应的小写字母。这样，我们就限制了必须在字符串字面量中指定的字符数量。

### 4.8.2 查找所有匹配项

当您需要检查字符串中的每个字符（与其位置无关）时，可以使用 for 语句遍历各个字符。这是上一节中用于统计字符串中大写字母数量的方法。但是，有时您可能需要查找字符串中每个匹配项的位置。例如，假设您被要求打印句子中每个大写字母的位置。您不能使用遍历所有字符的 for 语句，因为您需要知道匹配项的位置。相反，请遍历位置（使用带 range 的 for）并查找每个位置上的字符：

```python
sentence = input("Enter a sentence: ")
for i in range(len(sentence)) :
    if sentence[i].isupper() :
        print(i)
```

### 4.8.3 查找第一个或最后一个匹配项

如果您的目标是查找匹配项，则在找到匹配项时退出循环。

当您统计满足条件的值时，需要查看所有值。但是，如果您的任务是查找匹配项，则可以在条件满足后立即停止。

以下是查找字符串中第一个数字位置的循环：

```python
found = False
position = 0
while not found and position < len(string):
    if string[position].isdigit():
        found = True
    else:
        position = position + 1

if found:
    print("First digit occurs at position", position)
else:
    print("The string does not contain a digit.")
```

如果找到了匹配项，则 found 将为 True，position 将包含第一个匹配项的索引。如果循环未找到匹配项，则循环终止后 found 仍保持 False。我们可以使用 found 的值来确定打印哪条消息。

如果我们需要查找字符串中最后一个数字的位置呢？从后向前遍历字符串：

```python
found = False
position = len(string) - 1
while not found and position >= 0:
    if string[position].isdigit():
        found = True
    else:
        position = position - 1
```

![](img/750b92790cdabe8df976962ba8bc905d_214_0.png)

### 4.8.4 验证字符串

验证字符串可以确保其包含格式正确的数据。

在第 3 章中，您了解了在将用户输入用于计算之前验证其重要性。但是，数据验证不仅限于验证用户输入是否为特定值或在有效范围内。还常要求用户以特定格式输入。例如，考虑验证字符串是否包含格式正确的电话号码的任务。

在美国，电话号码由三部分组成——区号、交换机号和线路号——通常以 (###) ###-#### 的形式指定。我们可以检查字符串，以确保其包含格式正确的电话号码。为此，我们不仅必须验证它是否包含数字和适当的符号，还必须验证每个符号是否都在字符串的适当位置。这需要一个事件控制的循环，如果在处理字符串时遇到无效字符或位置不当的符号，可以提前退出：

```python
valid = True
position = 0
while valid and position < len(string):
    if string[position] != "(" :
        valid = False
    elif position == 4 and string[position] != ")" :
        valid = False
    elif position == 8 and string[position] != "-" :
        valid = False
    elif not string[position].isdigit() :
        valid = False
    else :
        position = position + 1
if valid :
    print("The string contains a valid phone number.")
else :
    print("The string does not contain a valid phone number.")
```

作为替代方案，我们可以将四个逻辑条件合并为一个表达式，以产生更紧凑的循环：

```python
valid = True
position = 0
while valid and position < len(string) :
    if (position == 0 and string[position] != "(")
        or (position == 4 and string[position] != ")")
        or (position == 8 and string[position] != "-")
        or not string[position].isdigit() :
        valid = False
    else :
        position = position + 1
```

### 4.8.5 构建新字符串

网上购物的小烦恼之一是，许多网站要求您输入不带空格或连字符的信用卡号码，这使得再次核对号码变得相当乏味。从字符串中删除连字符或空格有多难呢？

![](img/750b92790cdabe8df976962ba8bc905d_215_0.png)

您通过连接单个字符来构建字符串。

如您在第 2 章中所学，字符串的内容不能更改。但没有什么能阻止我们构建一个新字符串。例如，如果用户输入的字符串包含格式为 "4123-5678-9012-3450" 的信用卡号码，我们可以通过构建一个新字符串来删除连字符，该新字符串仅包含数字，从空字符串开始，并将原始字符串中不是空格或连字符的每个字符追加到其中。在 Python 中，可以使用字符串连接运算符将字符追加到字符串：

```python
newString = newString + "x"
```

以下是构建新字符串的循环，其中包含删除空格和连字符后的信用卡号码：

```python
userInput = input("Enter a credit card number: ")
creditCardNumber = ""
for char in userInput :
    if char != " " and char != "-" :
        creditCardNumber = creditCardNumber + char
```

如果用户输入 "4123-5678-9012-3450"，循环执行后 creditCardNumber 将包含字符串 "4123567890123450"。

作为另一个示例，假设我们需要构建一个新字符串，其中原始字符串中的所有大写字母转换为小写，所有小写字母转换为大写。使用前一个示例中相同的字符串连接技术，这相当容易：

```python
newString = ""
for char in original :
    if char.isupper() :
        newChar = char.lower()
    elif char.islower() :
        newChar = char.upper()
    else :
        newChar = char
    newString = newString + newChar
```

以下程序演示了本节中介绍的几种字符串处理算法。该程序读取包含考生选择题答案的字符串并对测试进行评分。

# ch04/multiplechoice.py

```python
##
# This program grades a multiple choice exam in which each question has four
# possible choices: a, b, c, or d.
#

# Define a string containing the correct answers.
CORRECT_ANSWERS = "addbcadac"

# Obtain the user's answers, and make sure enough answers are provided.
done = False
while not done :
    userAnswers = input("Enter your exam answers: ")
    if len(userAnswers) == len(CORRECT_ANSWERS) :
        done = True
    else :
        print("Error: an incorrect number of answers given.")

# Check the exam.
numQuestions = len(CORRECT_ANSWERS)
numCorrect = 0
results = ""

for i in range(numQuestions) :
    if userAnswers[i] == CORRECT_ANSWERS[i] :
        numCorrect = numCorrect + 1
        results = results + userAnswers[i]
    else :
        results = results + "X"

# Grade the exam.
score = round(numCorrect / numQuestions * 100)

if score == 100 :
    print("Very Good!")
else :
    print("You missed %d questions: %s" % (numQuestions - numCorrect, results))

print("Your score is: %d percent" % score)
```





### 程序运行

```
Enter your exam answers: acddbcbcac
You missed 4 questions: aXdXcXbXcX
Your score is: 64 percent
```

![](img/750b92790cdabe8df976962ba8bc905d_217_0.png)

- 35. 如何查找字符串中第二个大写字母的位置？
- 36. 如何打印字符串中包含的所有标点符号（?!.,;:）的符号和位置？
- 37. 如果电话号码格式要求右括号后跟一个空格，则第 4.7.3 节的代码需要做哪些更改？
- 38. 设计一个循环来检查字符串，验证它是否包含交替的 "x" 和 "o" 字符序列。
- 39. 如何验证字符串是否包含有效的整数值？

**练习** 现在你可以尝试本章末尾的这些练习：P4.3, P4.10。

## 4.9 应用：随机数与模拟

> 在模拟中，你使用计算机来模拟一项活动。

模拟程序使用计算机来模拟现实世界（或虚构世界）中的一项活动。模拟通常用于预测气候变化、分析交通、选股，以及科学和商业领域中的许多其他应用。在许多模拟中，会使用一个或多个循环来修改系统的状态并观察变化。你将在接下来的章节中看到示例。

### 4.9.1 生成随机数

现实世界中的许多事件很难以绝对精度预测，但我们有时可以非常了解其平均行为。例如，一家商店可能根据经验知道每五分钟会有一位顾客到来。当然，这是一个平均值——顾客并不是每隔五分钟到达一次。为了准确建模客户流量，你需要考虑这种随机波动。那么，如何在计算机中运行这样的模拟呢？

> 你可以通过调用随机数生成器来引入随机性。

Python 库中有一个随机数生成器，它生成看起来完全随机的数字。调用 random() 会产生一个大于等于 0 且小于 1 的随机浮点数。再次调用 random()，你会得到一个不同的数字。random 函数定义在 random 模块中。以下程序调用 random() 十次。

```
ch04/randomtest.py
1 ##
2 # This program prints ten random numbers between 0 and 1.
3 #
4 #
from random import random

for i in range(10) :
    value = random()
    print(value)
```

### 程序运行

```
0.580742512361
0.907222103296
0.102851584902
0.196652864583
0.957267274444
0.439101769744
0.299604096629
0.679313379668
0.903726139666
0.801120553331
```

实际上，这些数字并非完全随机。它们来自长时间不重复的数字序列。这些序列实际上是由相当简单的公式计算得出的；它们的表现就像随机数（参见练习 P4.26）。因此，它们通常被称为伪随机数。

### 4.9.2 模拟掷骰子

在实际应用中，你需要将随机数生成器的输出转换为特定范围。例如，要模拟掷骰子，你需要 1 到 6 之间的随机数。

![](img/750b92790cdabe8df976962ba8bc905d_218_0.png)

Python 提供了一个用于在给定范围内生成随机整数的独立函数。该函数

```
randint(a, b)
```

定义在 random 模块中，返回一个介于 a 和 b 之间（包含边界本身）的随机整数生成器。

以下是一个模拟掷一对骰子的程序：

```
ch04/dice.py

##
# This program simulates tosses of a pair of dice.
#

from random import randint

for i in range(10) :
    # Generate two random numbers between 1 and 6, inclusive.
    d1 = randint(1, 6)
    d2 = randint(1, 6)

    # Print the two values.
    print(d1, d2)
```

### 程序运行

```
1 5
6 4
1 1
4 5
6 4
3 2
4 2
3 5
5 2
4 5
```

### 4.9.3 蒙特卡洛方法

蒙特卡洛方法是一种巧妙的方法，用于寻找无法精确求解问题的近似解。（该方法以著名的蒙特卡洛赌场命名。）以下是一个典型示例。计算 \(\pi\) 的值很困难，但你可以通过以下模拟相当好地近似它。

![](img/750b92790cdabe8df976962ba8bc905d_219_0.png)

模拟向半径为 1 的圆所在正方形内投掷飞镖。这很简单：在 -1 到 1 之间生成随机的 x 和 y 坐标。

如果生成的点位于圆内，我们将其计为命中。当 \(x^2 + y^2 \le 1\) 时就是这种情况。由于我们的投掷完全是随机的，我们预期命中次数 / 尝试次数的比率大约等于圆面积与正方形面积的比率，即 \(\pi / 4\)。因此，我们对 \(\pi\) 的估计值为 \(4 * hits / tries\)。这种方法仅使用简单的算术就能得出 \(\pi\) 的估计值。

![](img/750b92790cdabe8df976962ba8bc905d_219_1.png)

要生成 -1 到 1 之间的随机浮点数值，你可以这样计算：

```
r = random() # 0 <= r < 1
x = -1 + 2 * r # -1 <= x < 1
```

当 r 从 0（包含）变化到 1（不包含）时，x 从 -1 + 2 × 0 = -1（包含）变化到 -1 + 2 × 1 = 1（不包含）。在我们的应用中，x 永远达不到 1 并不重要。满足方程 x = 1 的点位于面积为 0 的直线上。

以下是执行该模拟的程序：

ch04/montecarlo.py

```
1 ##
2 # This program computes an estimate of pi by simulating dart throws onto a square.
3 #
4
5 from random import random
6
7 TRIES = 10000
8
9 hits = 0
10 for i in range(TRIES) :
11
12 # Generate two random numbers between -1 and 1
13 r = random()
14 x = -1 + 2 * r
15 r = random()
16 y = -1 + 2 * r
17
18 # Check whether the point lies in the unit circle
19 if x * x + y * y < 1 :
20 hits = hits + 1
21
22 # The ratio hits / tries is approximately the same as the ratio
23 # circle area / square area = pi / 4.
24 piEstimate = 4.0 * hits / TRIES
25 print("Estimate for pi:", piEstimate)
```

### 程序运行

Estimate for pi: 3.1464

- 40. 如何使用 random 方法模拟抛硬币？
- 41. 如何模拟随机抽取一张扑克牌？
- 42. 为什么 dice.py 的循环体调用 randint(1, 6) 两次？
- 43. 在许多游戏中，你掷一对骰子来得到 2 到 12 之间的值。这种模拟掷一对骰子的方法有什么问题？
  sum = randint(2, 12)
- 44. 如何生成大于等于 0 且小于 100 的随机浮点数？

**练习** 现在你可以尝试本章末尾的这些练习：R4.27, P4.7, P4.25。

## 示例 4.2 靶心

![](img/750b92790cdabe8df976962ba8bc905d_220_0.png)

问题描述 开发一个图形程序，在浅灰色背景上绘制一个带有交替黑白圆环的靶子，中心有一个红色的靶心。靶子中圆环的数量应从用户处获取，但必须在 2 到 10 之间。每个圆环宽 25 像素，靶心的直径应为圆环宽度的两倍。最外层圆环必须为黑色，之后每个圆环在白色和黑色之间交替。最后，图形窗口的大小应基于靶子的大小，最外层圆环距窗口四周各 10 像素。

![](img/750b92790cdabe8df976962ba8bc905d_220_1.png)

### 步骤 1 定义常量变量。

你应该为问题描述中指定的约束和大小定义常量变量。如果需要，这也使得更改这些约束变得容易。

问题描述中指定了几个魔术数字：

```
MIN_NUM_RINGS = 2
MAX_NUM_RINGS = 10
RING_WIDTH = 25
TARGET_OFFSET = 10
```

### 步骤 2 从用户处获取圆环数量。

由于靶子中包含的圆环数量有限制，我们需要验证用户输入。

```
numRings = int(input("Enter # of rings in the target: "))
While number of rings is outside the valid range
Print an error message.
numRings = int(input("Re-enter # of rings in the target: "))
```

### 步骤 3 确定如何绘制圆环。

每个圆环可以绘制为一个填充圆，各个圆相互叠加绘制。内部圆将填充较大圆的中心部分，从而形成圆环效果。

### 步骤 4 确定图形窗口的大小。

窗口的大小基于靶子的大小，即最外层圆环的大小。要确定最外层圆环的半径，可以将所有圆环的宽度和靶心的半径（等于一个圆环的宽度）相加。我们知道圆环的数量和每个圆环的宽度，因此计算如下

```
outer ring radius = (number of rings + 1) x ring width
```

靶子的大小仅仅是最外层圆环的直径，即其半径的 2 倍：

```
target size = 2 x outer ring radius
```

最后，靶子距窗口边框 TARGET_OFFSET 像素。考虑到偏移量和靶子的大小，我们可以这样计算窗口大小：

```
window size = target size + 2 x TARGET_OFFSET
```

### 步骤 5 绘制靶子的圆环。

要绘制靶子的圆环，我们从最外层圆开始，逐层向内绘制。我们可以使用一个基本的 for 循环，为每个圆环迭代一次，并包含以下几个步骤：

- Initialize circle parameters.
- for i in range(numRings) :
- Select circle color.
- Draw the circle.
- Adjust circle parameters.

要选择绘制圆所用的颜色，我们可以根据循环变量 i 的值来决定。因为循环变量从 0 开始，每当循环变量为偶数时就会绘制黑色圆，每当循环变量为奇数时就会绘制白色圆。

```
If i is even
canvas.setColor("black")
Else
canvas.setColor("white")
```

要绘制圆，请使用 drawOval 画布方法，将边界框的宽度和高度都设置为圆的直径。drawOval 方法还需要边界框左上角的位置：

```
canvas.drawOval(x, y, diameter, diameter)
```

每个内部圆的直径将减少 2 倍的圆环宽度，边界框的位置将在两个方向上各向内移动一个圆环宽度。





diameter = diameter - 2 * RING_WIDTH
x = x + RING_WIDTH
y = y + RING_WIDTH

最后，必须在循环的第一次迭代之前初始化先绘制的外圆的参数。外圆的直径等于目标的大小。其边界框在水平和垂直方向上都距离窗口边框 TARGET_OFFSET 像素。

```
diameter = target_size
x = TARGET_OFFSET
y = TARGET_OFFSET
```

## 步骤 6 在中心绘制靶心。

绘制完黑白环后，我们还需要在中心绘制一个红色填充圆作为靶心。当循环终止时，圆参数（位置和直径）将被设置为绘制该圆所需的值。

## 步骤 7 在 Python 中实现你的解决方案。

完整程序如下。请注意，我们使用 setBackground 画布方法将画布背景颜色设置为浅灰色，而不是默认的白色。（有关图形模块的完整描述，请参见附录 D。）

## ch04/bullseye.py

```
1 ##
2 # Draws a target with a bull's eye using the number of rings specified by the user.
3 #
4 #
5 from graphics import GraphicsWindow
6 #
7 # Define constant variables.
8 MIN_NUM_RINGS = 2
9 MAX_NUM_RINGS = 10
10 RING_WIDTH = 25
11 TARGET_OFFSET = 10
12 #
13 # Obtain number of rings in the target.
14 numRings = int(input("Enter # of rings in the target: "))
15 while numRings < MIN_NUM_RINGS or numRings > MAX_NUM_RINGS :
16 print("Error: the number of rings must be between",
17 "MIN_NUM_RINGS, "and", MAX_NUM_RINGS)
18 numRings = int(input("Re-enter # of rings in the target: "))
19 #
20 # Determine the diameter of the outermost circle. It has to be drawn first.
21 diameter = (numRings + 1) * RING_WIDTH * 2
22 #
23 # Determine the size of the window based on the size of the outer circle.
24 winSize = diameter + 2 * TARGET_OFFSET
25 #
26 # Create the graphics window and get the canvas.
27 win = GraphicsWindow(winSize, winSize)
28 canvas = win.canvas()
29 #
30 # Use a light gray background for the canvas.
31 canvas.setBackground("light gray")
32 #
33 # Draw the rings, alternating between black and white.
34 x = TARGET_OFFSET
35 y = TARGET_OFFSET
36 for ring in range(numRings) :
37     if ring % 2 == 0 :
38         canvas.setColor("black")
39     else :
40         canvas.setColor("white")
41         canvas.drawOval(x, y, diameter, diameter)
42     diameter = diameter - 2 * RING_WIDTH
43     x += RING_WIDTH
44     y += RING_WIDTH
46 # Draw the bull's eye in red.
48 canvas.setColor("red")
49 canvas.drawOval(x, y, diameter, diameter)
50 win.wait()
```

## 计算机与社会 4.2 软件盗版

![](img/750b92790cdabe8df976962ba8bc905d_223_0.png)

读到这里时，你可能已经编写过几个计算机程序，并亲身体会到编写哪怕是最简单的程序也需要付出多少努力。编写真正的软件产品，例如财务应用程序或计算机游戏，需要大量时间和金钱，很少有人，也很少有公司足够慷慨，免费提供他们的产品。如果他们没有合理的机会从努力中赚取更多钱。（实际上，有些公司免费提供软件，希望用户升级到功能更丰富的付费版本。其他公司免费提供使用户能够读取和使用文件的软件，但出售使用户能够创建这些文件的软件。有些人出于热情贡献自己的时间，制作出你可以自由复制的程序。）

销售软件时，公司必须依赖客户的诚实。不道德的人很容易在不付费的情况下复制计算机程序。在大多数国家，这种复制行为是非法的。大多数政府提供版权法和专利等法律保护，以鼓励新产品的开发。容忍广泛盗版的国家发现，他们拥有大量廉价的国外软件供应，但没有当地制造商愿意为本国公民设计好的软件，例如使用当地文字的文字处理器或适应当地税法的财务程序。

当软件大众市场出现时，供应商对盗版感到愤怒；他们因盗版而遭受损失。他们试图通过各种方案来反击，以确保只有合法所有者才能使用软件，例如 *加密狗*——在软件运行前必须连接到打印机端口的设备。合法用户憎恨这些措施。他们为软件付费，但不得不忍受不便，并且让多个加密狗从电脑上伸出来也同样麻烦。在美国，市场压力迫使大多数供应商放弃这些复制保护方案，但在世界其他地区，它们仍然很常见。

由于盗版软件非常容易且成本低廉，而且你永远不会被抓住，因此很容易说服自己认为自己没有造成伤害。如果你非常想要的一个软件包超出了你的预算，你是否会保持诚实，使用更便宜的产品来凑合？

当然，盗版不仅限于软件。其他数字产品也存在同样的问题。你可能有机会免费下载歌曲或电影的副本。或者，你可能曾因音乐播放器上的复制保护设备而感到沮丧，这使得你难以收听已付费的歌曲。诚然，很难对住在豪宅里、为看似付出很少努力（至少与设计和实现软件包所需的努力相比）而赚取大量金钱的音乐家产生太多同情。尽管如此，艺术家和作者为其努力获得一些补偿似乎是公平的。如何公平地支付艺术家、作者和程序员，同时不给诚实的客户增加负担，在撰写本文时仍是一个未解决的问题，许多计算机科学家正在该领域进行研究。

## 解释循环中的执行流程。

- 当条件为真时，while 循环会重复执行指令。
- 差一错误是编程循环时的常见错误。请仔细考虑简单的测试用例，以避免此类错误。

![](img/750b92790cdabe8df976962ba8bc905d_224_0.png)

## 使用手动跟踪技术分析程序的行为。

- 手动跟踪是代码执行的模拟，你逐条执行指令并跟踪变量的值。
- 手动跟踪可以帮助你理解不熟悉的算法的工作原理。
- 手动跟踪可以显示代码或伪代码中的错误。

![](img/750b92790cdabe8df976962ba8bc905d_224_1.png)

## 实现读取输入数据序列的循环。

- 哨兵值表示数据集的结束，但它不是数据的一部分。
- 一对输入操作，称为预读取和修改读取，可用于读取以哨兵值结尾的值序列。
- 使用输入重定向从文件读取输入。使用输出重定向将程序输出捕获到文件中。

![](img/750b92790cdabe8df976962ba8bc905d_224_2.png)

## 使用分镜脚本技术规划用户交互。

- 分镜脚本由动作序列中每个步骤的带注释草图组成。
- 开发分镜脚本有助于理解程序所需的输入和输出。

## 了解最常见的循环算法。

![](img/750b92790cdabe8df976962ba8bc905d_224_3.png)

- 要计算平均值，请保留所有值的总和和计数。
- 要计算满足条件的值，请检查所有值，并在每次匹配时递增计数器。
- 要查找最大值，每当看到更大的值时，就更新目前为止看到的最大值。
- 要比较相邻输入，请将前一个输入存储在变量中。

## 使用 for 循环实现计数控制的循环。

![](img/750b92790cdabe8df976962ba8bc905d_224_4.png)

- for 循环用于遍历容器中的元素。




## 使用嵌套循环实现多层迭代。

![](img/750b92790cdabe8df976962ba8bc905d_225_0.png)

- 当循环体中包含另一个循环时，这些循环就是嵌套的。嵌套循环的典型用途是打印带有行和列的表格。

## 使用循环处理字符串。

- 使用 `in` 运算符将字符与多个选项进行比较。
- 如果你的目标是找到匹配项，则在找到匹配项时退出循环。
- 验证字符串可以确保其包含格式正确的数据。
- 你通过连接单个字符来构建字符串。

## 将循环应用于模拟的实现。

- 在模拟中，你使用计算机来模拟一项活动。
- 你可以通过调用随机数生成器来引入随机性。

![](img/750b92790cdabe8df976962ba8bc905d_225_1.png)

## 复习问题

### R4.1 编写一个 while 循环，打印

- a. 所有小于 n 的平方数。例如，如果 n 是 100，则打印 0 1 4 9 16 25 36 49 64 81。
- b. 所有能被 10 整除且小于 n 的正数。例如，如果 n 是 100，则打印 10 20 30 40 50 60 70 80 90
- c. 所有小于 n 的 2 的幂。例如，如果 n 是 100，则打印 1 2 4 8 16 32 64。

### R4.2 编写一个循环，计算

- a. 2 到 100 之间（包含）所有偶数的和。
- b. 1 到 100 之间（包含）所有平方数的和。
- c. a 到 b 之间（包含）所有奇数的和。
- d. n 的所有奇数位上的数字之和。（例如，如果 n 是 32677，则和为 3 + 7 + 7 = 17。）

### R4.3 为这些循环提供跟踪表。

```
i = 0
j = 10
while i < j :
    i = i + 1
    j = j - 1
    n = n + 1
```

```
i = 0
j = 0
n = 0
while i < 10 :
    i = i + 1
    n = n + i + j
    j = j + 1
```

```
c. i = 10
   j = 0
   n = 0
   while i > 0 :
       i = i - 1
       j = j + 1
       n = n + i - j
```

```
d. i = 0
   j = 10
   n = 0
   while i != j :
       i = i + 2
       j = j - 2
       n = n + 1
```

### R4.4 这些循环打印什么？

- a. for i in range(1, 10) :
   print(i)
- b. for i in range(1, 10, 2) :
   print(i)
- c. for i in range(10, 1, -1) :
   print(i)
- d. for i in range(10) :
   print(i)
- e. for i in range(1, 10) :
   if i % 2 == 0 :
       print(i)

### R4.5 什么是无限循环？在你的计算机上，如何终止执行无限循环的程序？

### R4.6 为练习 P4.6 中的伪代码编写程序跟踪，假设输入值为 4 7 -2 -5 0。

### R4.7 什么是“离之一”错误？从你自己的编程经验中给出一个示例。

### R4.8 什么是哨兵值？给出一个简单的规则，说明何时适合使用数值哨兵值。

### R4.9 Python 支持哪些循环语句？给出何时使用每种循环类型的简单规则。

### R4.10 以下循环各执行多少次迭代？

- a. for i in range(1, 11) . . .
- b. for i in range(10) . . .
- c. for i in range(10, 0, -1) . . .
- d. for i in range(-10, 11) . . .
- e. for i in range(10, 0) . . .
- f. for i in range(-10, 11, 2) . . .
- g. for i in range(-10, 11, 3) . . .

### R4.11 给出一个对称边界更自然的 for 循环示例。给出一个非对称边界更自然的 for 循环示例。

### R4.12 编写打印如下日历的程序的伪代码：

```
Su M T W Th F Sa
    1  2  3  4
 5  6  7  8  9 10 11
12 13 14 15 16 17 18
19 20 21 22 23 24 25
26 27 28 29 30 31
```

### R4.13 编写打印如下摄氏度/华氏度转换表的程序的伪代码：

| 摄氏度 | 华氏度 |
|---------|------------|
| 0       | 32         |
| 10      | 50         |
| 20      | 68         |
| ...     | ...        |
| 100     | 212        |

### R4.14 编写读取学生记录的程序的伪代码，该记录由学生的名和姓，随后是一系列测试分数和哨兵值 -1 组成。程序应打印学生的平均分。然后为以下示例输入提供跟踪表：

```
Harry
Morgan
94
71
86
95
-1
```

### R4.15 编写读取一系列学生记录并打印每个学生总分的程序的伪代码。每条记录都有学生的名和姓，随后是一系列测试分数和哨兵值 -1。该序列由单词 END 终止。以下是示例序列：

```
Harry
Morgan
94
71
86
95
-1
Sally
Lin
99
98
100
95
90
-1
END
```

为以下示例输入提供跟踪表。

### R4.16 将以下 for 循环重写为 while 循环。

```
s = 0
for i in range(1, 10) :
    s = s + i
```

### R4.17 为以下循环提供跟踪表。

- a. s = 1
   n = 1
   while s < 10 :
       s = s + n

- b. s = 1
   for n in range(1, 5) :
       s = s + n

### R4.18 以下循环打印什么？通过跟踪代码得出答案，而不是使用计算机。

- a. s = 1
   for n in range(1, 6) :
       s = s + n
       print(s)

- b. s = 1
   for n in range(1, 11) :
       n = n + 2
       s = s + n
       print(s)

- c. s = 1
   for n in range(1, 6) :
       s = s + n
       n = n + 1
   print(s, n)

### R4.19 以下程序段打印什么？通过跟踪代码找到答案，而不是使用计算机。

- a. n = 1
   for i in range(2, 5) :
       n = n + i
       print(n)

- b. n = 1 / 2
   i = 1
   while i < 6 :
       n = n + 1 / i
       i = i + 1
       print(i)

- c. x = 1.0
   y = 1.0
   i = 0
   while y >= 1.5 :
       x = x / 2
       y = x + y
       i = i + 1
   print(i)

### R4.20 为第 170 页第 4.4 节中的转换程序添加一个分镜图，显示用户输入不兼容单位的场景。

### R4.21 在第 4.4 节中，我们决定在提示中向用户显示所有有效单位的列表。如果程序支持更多单位，这种方法就行不通了。给出一个说明替代方法的分镜图：如果用户输入未知单位，则显示所有已知单位的列表。

### R4.22 修改第 4.4 节中的分镜图，以支持一个菜单，询问用户是否要转换单位、查看程序帮助或退出程序。菜单应在程序开始时、转换了一系列值后以及显示错误时显示。

### R4.23 为第 4.4 节中描述的执行单位转换的程序绘制流程图。

### R4.24 在第 4.5.4 节中，查找最大和最小输入的代码使用输入值初始化最大和最小变量。为什么不能用零初始化它们？

### R4.25 什么是嵌套循环？给出一个通常使用嵌套循环的示例。

### R4.26 嵌套循环

```
for i in range(height) :
    for j in range(width) :
        print("*", end="")
    print()
```

显示给定宽度和高度的矩形，例如

```
*****
*****
*****
*****
```

编写一个单独的 for 循环来显示相同的矩形。

### R4.27 假设你设计一个教育游戏来教孩子如何读时钟。你如何为小时和分钟生成随机值？

### R4.28 在旅行模拟中，Harry 将访问他位于三个州的 15 位朋友中的一位。他在加利福尼亚州有 10 位朋友，内华达州有 3 位，犹他州有 2 位。你如何生成一个 1 到 3 之间的随机数，表示目的地州，其概率与每个州的朋友数量成正比？

## 编程练习

### P4.1 编写使用循环计算的程序

- a. 2 到 100 之间（包含）所有偶数的和。
- b. 1 到 100 之间（包含）所有平方数的和。
- c. 从 2^0 到 2^20 的所有 2 的幂。
- d. a 到 b 之间（包含）所有奇数的和，其中 a 和 b 是输入。
- e. 输入的所有奇数位上的数字之和。（例如，如果输入是 32677，则和为 3 + 7 + 7 = 17。）

### P4.2 编写读取一系列整数输入并打印的程序

- a. 输入中的最小值和最大值。
- b. 偶数和奇数输入的数量。
- c. 累计总数。例如，如果输入是 1 7 2 9，程序应打印 1 8 10 19。
- d. 所有相邻重复项。例如，如果输入是 1 3 3 4 5 6 6 6 2，程序应打印 3 5 6。




## P4.3 编写程序，读取一行输入作为字符串并打印
- a. 字符串中仅包含的大写字母。
- b. 字符串中每隔一个字母。
- c. 字符串，将所有元音替换为下划线。
- d. 字符串中的数字个数。
- e. 字符串中所有元音的位置。

## P4.4 完成第 182 页 How To 4.1 中的程序。你的程序应读取十二个温度值，并打印温度最高的月份。

## P4.5 编写一个程序，读取一组浮点数值。提示用户输入这些值，然后打印
- • 这些值的平均值。
- • 这些值中的最小值。
- • 这些值中的最大值。
- • 范围，即最大值与最小值之差。

## P4.6 将查找一组输入中最小值的以下伪代码翻译成 Python 程序

```
Set a Boolean variable “first” to true.
While another value has been read successfully
  If first is true
    Set the minimum to the value.
    Set first to false.
  Else if the value is less than the minimum
    Set the minimum to the value.
Print the minimum.
```

## P4.7 将随机重排字符串中字符的以下伪代码翻译成 Python 程序

![](img/750b92790cdabe8df976962ba8bc905d_230_0.png)

```
Read a word.
Repeat len(word) times
  Pick a random position i in the word, but not the last position.
  Pick a random position j > i in the word.
  Swap the letters at positions j and i.
Print the word.
```

要交换字母，按如下方式构建子字符串：

![](img/750b92790cdabe8df976962ba8bc905d_230_1.png)

然后将字符串替换为
first + word[j] + middle + word[i] + last

## P4.8 编写一个程序，读取一个单词，并将单词的每个字符分别打印在单独一行上。例如，如果用户输入“Harry”，程序打印

```
H
a
r
r
y
```

## P4.9 编写一个程序，读取一个单词并打印该单词的逆序。例如，如果用户输入“Harry”，程序打印 yrrah

## P4.10 编写一个程序，读取一个单词并打印单词中元音的个数。本练习中，假设 a e i o u y 都是元音。例如，如果用户输入“Harry”，程序打印 2 个元音。

## P4.11 编写一个程序，读取一个单词并打印单词中的音节数。本练习中，假设音节的判定规则如下：单词中相邻元音 a e i o u y 的每个序列构成一个音节，但单词末尾的 e 除外。但是，如果该算法得出的计数为 0，则将其改为 1。例如，

| 单词 | 音节数 |
| :--- | :--- |
| Harry | 2 |
| hairy | 2 |
| hare | 1 |
| the | 1 |

## P4.12 编写一个程序，读取一个单词并按长度打印所有子字符串。例如，如果用户输入“rum”，程序打印

```
r
u
m
ru
um
rum
```

## P4.13 编写一个程序，读取一个整数值，并按逆序打印其二进制位：打印余数 number % 2，然后将数字替换为 number // 2。继续此过程，直到数字为 0。例如，如果用户输入 13，输出应为

```
1
0
1
1
```

## P4.14 均值和标准差。编写一个程序，读取一组浮点数据值。选择一个适当的机制来提示数据集的结束。读取所有值后，打印出值的个数、平均值和标准差。数据集 {x1, ..., xn} 的平均值为 x̄ = Σxi / n，其中 Σxi = x1 + ... + xn 是输入值的总和。标准差为

```
s = \sqrt{\frac{\sum(x_i - \bar{x})^2}{n - 1}}
```

但是，此公式不适用于此任务。当程序计算出 x̄ 时，各个 xi 已经不存在了。在你知道如何保存这些值之前，请使用数值稳定性较差的公式

```
s = \sqrt{\frac{\sum x_i^2 - \frac{1}{n}(\sum x_i)^2}{n - 1}}
```

你可以在处理输入值时，通过跟踪个数、总和和平方和来计算此量。

## P4.15 斐波那契数由以下序列定义

```
f₁ = 1
f₂ = 1
fₙ = fₙ₋₁ + fₙ₋₂
```

将其重新表述为

```
fold1 = 1
fold2 = 1
fnew = fold1 + fold2
```

之后，丢弃不再需要的 fold2，并将 fold2 设置为 fold1，将 fold1 设置为 fnew。重复适当次数。

实现一个程序，提示用户输入一个整数 n，并使用上述算法打印第 n 个斐波那契数。

![](img/750b92790cdabe8df976962ba8bc905d_232_0.png)

## P4.16 整数分解。编写一个程序，询问用户一个整数，然后打印出它的所有因子。例如，当用户输入 150 时，程序应打印

- 2
- 3
- 5
- 5

## P4.17 质数。编写一个程序，提示用户输入一个整数，然后打印出不大于该整数的所有质数。例如，当用户输入 20 时，程序应打印

- 2
- 3
- 5
- 7
- 11
- 13
- 17
- 19

请记住，如果一个数除了 1 和它本身之外不能被任何数整除，则它是质数。

## P4.18 编写一个程序，打印一个乘法表，如下所示：

| 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 |
|---|---|---|---|---|---|---|---|---|---|
| 2 | 4 | 6 | 8 | 10 | 12 | 14 | 16 | 18 | 20 |
| 3 | 6 | 9 | 12 | 15 | 18 | 21 | 24 | 27 | 30 |
| ... | ... | ... | ... | ... | ... | ... | ... | ... | ... |
| 10 | 20 | 30 | 40 | 50 | 60 | 70 | 80 | 90 | 100 |

## P4.19 修改示例 4.1 中的 examaverages.py 程序，使其也能计算总体平均考试成绩。

## P4.20 修改示例 4.1 中的 examaverages.py 程序，在提示用户是否要为另一名学生输入成绩时验证输入。

## P4.21 编写一个程序，读取一个整数，并使用星号显示一个实心方块和一个空心方块，并排放置。例如，如果边长为 5，程序应显示

```
******** ********
******** *    *
********
********
********
********
********
********
```

## P4.22 编写一个程序，读取一个整数，并使用星号显示给定边长的实心菱形。例如，如果边长为 4，程序应显示

```
   *
  ***
 *****
*******
 *****
  ***
   *
```

## P4.23 *尼姆游戏。* 这是一个有多种变体的著名游戏。以下变体有一个有趣的获胜策略。两名玩家轮流从一堆弹珠中取弹珠。每次移动中，玩家选择取多少颗弹珠。玩家必须至少取一颗，但最多取一半的弹珠。然后另一名玩家轮到。取走最后一颗弹珠的玩家输。
编写一个程序，让计算机与人类对手对弈。生成一个 10 到 100 之间的随机整数，表示堆的初始大小。生成一个 0 到 1 之间的随机整数，决定是计算机还是人类先手。生成一个 0 到 1 之间的随机整数，决定计算机是 *聪明* 还是 *愚蠢*。在愚蠢模式下，计算机在轮到它时，仅从堆中取一个随机合法值（介于 1 和 n/2 之间）。在聪明模式下，计算机取走足够多的弹珠，使堆的大小变为 2 的幂减 1——即 3、7、15、31 或 63。这总是合法的移动，除非堆的当前大小已经是 2 的幂减 1。在这种情况下，计算机做出一个随机合法的移动。
你会注意到，在聪明模式下，如果计算机先手，则无法被击败，除非堆的大小恰好是 15、31 或 63。当然，先手且了解获胜策略的人类玩家可以战胜计算机。

## P4.24 *醉汉随机游走。* 在街道网格中，一名醉汉随机选择四个方向之一，蹒跚走到下一个路口，然后再次随机选择四个方向之一，如此往复。你可能会认为，由于选择相互抵消，醉汉平均移动距离不远，但实际上并非如此。
将位置表示为整数对 (x, y)。实现醉汉在 100 个路口上的随机游走，起始位置为 (0, 0)，并打印结束位置。

## P4.25 *蒙提霍尔悖论。* Marilyn vos Savant 在一本流行杂志中描述了以下问题（大致基于蒙提·霍尔主持的游戏节目）：“假设你参加一个游戏节目，有三扇门供你选择：一扇门后面



一扇门后是汽车；其余门后是山羊。你选一扇门，比如 1 号，而主持人知道门后是什么，他打开另一扇门，比如 3 号，门后是一只山羊。然后他对你说：“你想选 2 号门吗？”换门对你有利吗？沃斯·萨万特女士证明换门有利，但她的许多读者，包括一些数学教授，都不同意，认为因为打开了一扇门，概率不会改变。你的任务是模拟这个游戏节目。在每次迭代中，随机选一个 1 到 3 之间的门号来放置汽车。随机让玩家选一扇门。随机让游戏节目主持人选一扇有山羊的门（但不是玩家选的那扇门）。如果玩家通过换到主持人的选择而获胜，则为策略 1 的计数器加 1；如果玩家坚持原来的选择而获胜，则为策略 2 的计数器加 1。运行 1,000 次迭代并打印两个计数器。

## P4.26 一个简单的随机数生成器由以下公式获得

```
r_{new} = (a \cdot r_{old} + b) \% m
```

然后将 $r_{old}$ 设置为 $r_{new}$。编写一个程序，提示用户输入 $r_{old}$ 的初始值。（这样的值通常称为 _种子_。）然后打印由该公式生成的前 100 个随机整数，使用 $a = 32310901, b = 1729, \text{和 } m = 2^{31}$。

## P4.27 布丰投针实验。以下实验由法国博物学家乔治-路易·勒克莱尔·德·布丰伯爵（Comte Georges-Louis Leclerc de Buffon，1707–1788）设计。将一根长 1 英寸的针投掷到每隔 2 英寸画有一条线的纸上。如果针落在一条线上，则计为命中。（参见图 6。）布丰发现，商 $tries/hits$ 近似于 $\pi$。

对于布丰投针实验，你必须生成两个随机数：一个用于描述起始位置，一个用于描述针与 x 轴的夹角。然后你需要测试针是否接触网格线。

生成针的下端点。其 x 坐标无关紧要，你可以假设其 y 坐标 $y_{low}$ 为 0 到 2 之间的任意随机数。针与 x 轴之间的夹角 $\alpha$ 可以是 0 度到 180 度（$\pi$ 弧度）之间的任意值。针的上端点的 y 坐标为

```
y_{high} = y_{low} + \sin \alpha
```

如果 $y_{high}$ 至少为 2，则针为命中，如图 7 所示。在 10,000 次尝试后停止并打印商 $tries/hits$。（该程序不适合计算 $\pi$ 的值。你需要在角度计算中使用 $\pi$。）

![](img/750b92790cdabe8df976962ba8bc905d_234_0.png)

![](img/750b92790cdabe8df976962ba8bc905d_234_1.png)

![](img/750b92790cdabe8df976962ba8bc905d_235_0.png)

## Business P4.28 货币转换。编写一个程序，首先询问用户今天一美元兑换多少日元，然后读取美元数值并将每个转换为日元。使用 0 作为哨兵值。

## Business P4.29 编写一个程序，首先要求用户输入今天一美元兑换多少日元，然后读取美元数值并将每个转换为日元。使用 0 作为哨兵值以表示美元输入的结束。然后程序读取一系列日元金额并将其转换为美元。第二个序列由另一个零值终止。

## Business P4.30 你的公司持有股票，希望在其价值超过某个目标价格时出售。编写一个程序，读取目标价格，然后读取当前股票价格，直到其至少达到目标价格。你的程序应从标准输入读取一系列浮点数值。一旦达到目标价格，程序应报告股票价格超过目标价格。

## Business P4.31 编写一个应用程序来预售有限数量的电影票。每位买家最多可购买 4 张票。最多可售出 100 张票。实现一个名为 TicketSeller 的程序，提示用户输入所需票数，然后显示剩余票数。重复此过程，直到所有票都售完，然后显示买家总数。

## Business P4.32 你需要控制同时在牡蛎酒吧内的人数。人群随时可以离开酒吧，但如果一群人进入会使酒吧内人数超过最大容纳人数 100 人，则该群体不能进入。编写一个程序，读取到达或离开的群体大小。使用负数表示离开。每次输入后，显示当前人数。一旦酒吧达到最大人数，报告酒吧已满并退出程序。

## Business P4.33 信用卡号码检查。信用卡号码的最后一位是校验码，用于防止抄写错误，例如单个数字错误或两个数字互换。以下方法用于验证实际信用卡号码，但为简单起见，我们将对 8 位数字（而非 16 位）进行描述：

- 从最右边的数字开始，形成每隔一个数字的和。例如，如果信用卡号码是 4358 9795，则形成和 5 + 7 + 8 + 3 = 23。
- 将前一步中未包含的每个数字翻倍。将所得数字的所有位数相加。例如，对于上述数字，从倒数第二个数字开始翻倍，得到 18 18 10 8。将这些值中的所有数字相加得到 1 + 8 + 1 + 8 + 1 + 0 + 8 = 27。
- 将前两步的和相加。如果结果的最后一位是 0，则号码有效。在我们的例子中，23 + 27 = 50，因此号码有效。

编写一个实现此算法的程序。用户应提供一个 8 位数字，你应打印出该号码是否有效。如果无效，你应打印出使其有效的校验码值。

## Science P4.34

在捕食者-猎物模拟中，你使用以下方程计算捕食者和猎物的种群数量：

```
prey_{n+1} = prey_n \times (1 + A - B \times pred_n)
pred_{n+1} = pred_n \times (1 - C + D \times prey_n)
```

这里，A 是猎物出生率超过自然死亡率的比率，B 是捕食率，C 是没有食物时捕食者死亡率超过出生率的比率，D 表示有食物时捕食者的增长率。

编写一个程序，提示用户输入这些比率、初始种群数量和周期数。然后打印给定周期数的种群数量。作为输入，尝试 A = 0.1，B = C = 0.01，D = 0.00002，初始猎物和捕食者种群数量分别为 1,000 和 20。

![](img/750b92790cdabe8df976962ba8bc905d_236_0.png)

## Science P4.35

抛体飞行。假设一颗炮弹以初速度 $v_0$ 竖直向上发射。任何微积分书都会指出，球在 $t$ 秒后的位置是 $s(t) = -\frac{1}{2}gt^2 + v_0t$，其中 $g = 9.81 m/s^2$ 是地球的引力。没有一本微积分教材会提到有人为什么要进行这样明显危险的实验，所以我们将在计算机的安全环境中进行。

事实上，我们将通过模拟来验证微积分定理。在我们的模拟中，我们将考虑球在非常短的时间间隔 $\Delta t$ 内如何移动。在短时间内，速度 $v$ 几乎是恒定的，我们可以计算球移动的距离为 $\Delta s = v\Delta t$。在我们的程序中，我们将简单地设置 DELTA_T = 0.01，并通过 s = s + v * DELTA_T 更新位置

![](img/750b92790cdabe8df976962ba8bc905d_236_1.png)

速度不断变化——事实上，它被地球的引力减小。在短时间内，$\Delta v = -g\Delta t$，我们必须保持速度更新为 v = v - g * DELTA_T

在下一次迭代中，新速度用于更新距离。

现在运行模拟，直到炮弹落回地球。将初速度作为输入（100 m/s 是一个合适的值）。每秒更新位置和速度 100 次，但仅每整秒打印一次位置。还要打印精确函数 $s(t) = -\frac{1}{2}gt^2 + v_0t$ 的值以供比较。

注意：当有精确公式可用时，你可能会想知道这种模拟是否有好处。嗯，微积分书中的公式并不精确。实际上，炮弹离地球表面越远，引力就越小。这使得代数变得足够复杂，以至于无法给出实际运动的精确公式，但计算机模拟可以简单地扩展以应用可变引力。对于炮弹，微积分书的公式实际上已经足够好，但计算机对于计算弹道导弹等更高飞行物体的精确轨迹是必要的。





## Science P4.36 船体的一个简单模型由以下公式给出

|y| = \frac{B}{2} \left[ 1 - \left( \frac{2x}{L} \right)^2 \right] \left[ 1 - \left( \frac{z}{T} \right)^2 \right]

其中 B 是舷宽，L 是船长，T 是吃水深度。（注：每个 x 和 z 对应两个 y 值，因为船体从右舷到左舷是对称的。）

![](img/750b92790cdabe8df976962ba8bc905d_237_0.png)

在航海术语中，点 x 处的横截面积称为“剖面”。要计算它，让 z 从 0 变化到 T，分为 n 个增量，每个增量的大小为 T/n。对于每个 z 值，计算 y 的值。然后求和梯形条的面积。右侧显示了 n = 4 时的条带。

编写一个程序，读取 B、L、T、x 和 n 的值，然后输出 x 处的横截面积。

![](img/750b92790cdabe8df976962ba8bc905d_237_1.png)

## Science P4.37 放射性材料的放射性衰变可由方程 A = A_0e^{c(t(\log 2)/h)} 建模，其中 A 是时刻 t 的材料量，A0 是时刻 0 的材料量，h 是半衰期。

锝-99 是一种用于脑部成像的放射性同位素。它的半衰期为 6 小时。你的程序应在患者接受剂量后每小时显示体内相对含量 A / A0，持续 24 小时。

![](img/750b92790cdabe8df976962ba8bc905d_237_2.png)

## Science P4.38 左侧照片显示了一种名为“变压器”的电气设备。变压器通常由绕在铁氧体芯上的线圈构成。下图说明了出现在各种音频设备（如手机和音乐播放器）中的情况。在此电路中，变压器用于将扬声器连接到音频放大器的输出。

![](img/750b92790cdabe8df976962ba8bc905d_237_3.png)

![](img/750b92790cdabe8df976962ba8bc905d_237_4.png)

用于表示变压器的符号旨在暗示两个线圈。变压器的参数 n 称为变压器的“匝数比”。（绕线在芯上形成线圈的次数称为线圈的匝数。匝数比字面上是两个线圈匝数的比值。）

设计电路时，我们主要关注传送到扬声器的功率值——该功率使扬声器产生我们想要听到的声音。假设我们将扬声器直接连接到放大器，而不使用变压器。放大器可用功率的一部分会传送到扬声器。其余可用功率会在放大器本身中损耗。向电路中添加变压器是为了增加传送到扬声器的放大器功率比例。

传送到扬声器的功率 P_s 使用以下公式计算

P_s = R_s \left( \frac{n V_s}{n^2 R_0 + R_s} \right)^2

编写一个程序，模拟所示电路，并将匝数比从 0.01 变化到 2，增量为 0.01，然后确定使传送到扬声器的功率最大化的匝数比值。

- Graphics P4.39 编写一个图形应用程序，显示一个包含 64 个方格的棋盘，白黑相间。

![](img/750b92790cdabe8df976962ba8bc905d_238_0.png)

- Graphics P4.40 使用第 2.6 节的技术，生成正弦波图像。每隔五度绘制一行像素。

![](img/750b92790cdabe8df976962ba8bc905d_238_1.png)

- Graphics P4.41 使用随书提供的图形模块绘制曲线图既简单又有趣。只需绘制 100 条线段，连接点 (x_i, f(x_i)) 和 (x_i + d, f(x_i + d))，其中 x 从 x_min 变化到 x_max，且 d = (x_max - x_min)/100。以这种方式绘制曲线 f(x) = 0.00005x^3 - 0.03x^2 + 4x + 200，其中 x 从 0 变化到 400。

## Graphics P4.42

绘制“四叶玫瑰”图，其极坐标方程为 \( r = \cos(2\theta) \)。让 \(\theta\) 从 0 变化到 \(2\pi\)，共 100 步。每次计算 \(r\)，然后使用公式从极坐标计算 \((x, y)\) 坐标：

```
x = r · cos(θ), y = r · sin(θ)
```

变换 x 和 y 坐标，使曲线适合窗口内。为 a 和 b 选择合适的值：

```
x' = a · x + b
y' = a · y + b
```

## Graphics P4.43

编写一个图形应用程序，绘制如下螺旋线：

![](img/750b92790cdabe8df976962ba8bc905d_239_0.png)

## 自检问题答案

- 1. 23 年。
- 2. 8 年。
- 3. 添加一条语句
  ```
  print(balance)
  ```
  作为 while 循环中的最后一条语句。
- 4. 程序输出相同。这是因为 14 年后的余额略低于 20,000 美元，而加上第 15 年后略高于 20,000 美元。
- 5. 2 4 8 16 32 64 128
  注意，即使 128 大于 100，它仍会被打印。
- 6. n 输出

| n | 输出 |
|---|--------|
| 5 | 4 |
| 4 | 3 |
| 3 | 2 |
| 2 | 2 |
| 1 | 1 |
| 0 | 0 |
| -1 | -1 |

- 7. n 输出

| n | 输出 |
|---|--------|
| 1 | 1 |
| 2 | 2 |
| 3 | 3 |
| 4 | 3 |

- 8. a n r i
  ```
  2 4 1 1
    2 2 2
        3 3
            4 4
                5 5
                16 5
  ```
  该代码计算 a 的 n 次幂。
- 9. n 输出

| n | 输出 |
|---|--------|
| 1 | 1 |
| 11 | 11 |
| 21 | 21 |
| 31 | 31 |
| 41 | 41 |
| 51 | 51 |
| 61 | 61 |
| ... | ... |

  这是一个无限循环。n 永远不等于 50。
- 10. count temp

| count | temp |
|-------|------|
| 1 | 129 |
| 2 | 12.9 |
| 9 | 1.23 |

  这得出了正确答案。数字 123 有 3 位数字。

  count temp

| count | temp |
|-------|------|
| 1 | 100 |
| 2 | 10.0 |

  这得出了错误答案。数字 100 也有 3 位数字。循环条件应为
  ```
  while temp > 10 :
  ```

- 11. 未输入任何数据。
- 12. 第一次检查在读取哨兵值后结束循环。第二次检查确保哨兵值不作为输入值处理。
- 13. while 循环永远不会被进入。用户永远不会被提示输入。因为 count 保持为 0，程序随后会打印 "未输入任何数据"。
- 14. float 函数会导致异常。
- 15. 计算平均值

  ```
  Enter scores, Q to quit: 90 80 90 100 80 Q
  The average is 88
  (Program exits)
  ```

- 16. 简单转换

  ```
  Your conversion question: How many inches are 50 cm
  50 cm = 11.81 in
  [Program exits] Run program again for another question

  Unknown unit

  Your conversion question: How many inches are 50 cm?
  Unknown unit: inches
  Known units are in, ft, mi, mm, cm, m, km, oz, lb, kg, top, furlong, gal
  (Program exits)

  Program doesn't understand question syntax

  Your conversion question: What is an aardvark?
  Please formulate your question as 'How many [unit] are [value] [unit]?'
  (Program exits)
  ```

- 17. 一个分数不够

  ```
  Enter scores, Q to quit: 90 Q
  Error: At least two scores are required.
  (Program exits)
  ```

- 18. 使用到目前为止所涵盖的 Python 特性，无法实现此接口。程序无法知道用户在单行上输入了多个值。
- 19. 比较两个利率

  ```
  First interest rate in percent: 5
  Second interest rate in percent: 10
  Year: 5% 10%
  ```

| 年份 | 5% | 10% |
|------|-----|-----|
| 0 | 10000.00 | 10000.00 |
| 1 | 10500.00 | 11000.00 |
| 2 | 11025.00 | 12100.00 |
| 3 | 11576.25 | 13310.00 |
| 4 | 12155.06 | 14641.00 |
| 5 | 12762.82 | 16105.10 |

  此行说明 1 表示第一年结束

- 20. 总和为零。
- 21. total = 0.0
  inputStr = input("Enter value: ")
  while inputStr != "" :
      value = float(inputStr)
      if value > 0 :
          total = total + value
      inputStr = input("Enter value: ")

- 22. 我们使用空字符串作为哨兵值。在尝试将输入转换为整数之前，必须先检查它。
- 23. 除非输入包含零或负数，否则最小值会被错误地计算为 0。
- 24. 对 int 函数的初始调用会导致异常。一种解决方案是在继续之前检查第一个输入是否不为空。
- 25. year = 1
  while year <= numYears :
      interest = balance * RATE / 100
      balance = balance + interest
      print("%4d %10.2f %f" % (year, balance))
      year = year + 1

- 26. 11 个数字：109 87 6 5 4 3 2 10
- 27. for i in range(10, 21, 2) :
      print(i)

- 28. sum = 0
  for i in range(1, n + 1) :
      sum = sum + 1

- 29. 在这种情况下不能使用 for 循环，因为你不知道循环需要执行多少次才能使余额翻倍。
- 30. 内层循环中的所有值都应显示在同一行上。
- 31. 将第 10、14 和 23 行更改为 for n in range(NMAX + 1)。将 NMAX 更改为 5。





- 32. 外层循环执行 10 次，内层循环 6 次。

- 33. 123
234
345

```
for i in range(3) :
    for j in range(4) :
        print("i", end="")
    print()
```

```
numFound = 0
position = 0
while (numFound != 2 and position
    < len(string)) :
    if string[position].isupper() :
        numFound = numFound + 1
        position = position + 1
```

```
for i in range(len(string)) :
    if string[i] in "?,.;:" :
        print(string[i], i)
```

- 37. 添加语句
elif string[position] == "" and position != 5 :
    valid = False
在右括号测试之后，并将破折号的位置改为 9。

```
valid = True
lastSeen = string[0]
i = 1
while valid and i < len(string) :
    if lastSeen == "x" :
        if string[i] == "o" :
            lastSeen = "o"
    else :
        valid = False
    if string[i] == "x" :
        lastSeen = "x"
    else :
        valid = False
    i = i + 1
```

```
valid = True
i = 0
while valid and i < len(string) :
    if (string[i] == "-" or string[i] == "+")
        and i == 0 :
        valid = False
    elif not string[i].isdigit() :
        valid = False
    else :
        valid = False
    i = i + 1
```

- 40. 计算 int(random() * 2)，用 0 表示正面，1 表示反面，或者反过来也可以。

- 41. 计算 randint(1, 4)，并将数字 1...4 与四种花色关联。然后计算 randint(1, 13)，并将数字 1...13 与 A、2 ... 10、J、Q、K 关联。

- 42. 我们需要为每个骰子调用一次。如果总是打印相同的值两次，骰子投掷就不独立了。

- 43. 该调用将产生 2 到 12 之间的值，但所有值的概率相同。掷一对骰子时，出现 7 的可能性是出现 2 的六倍。正确的公式是
sum = randint(1, 6) + randint(1, 6)

```
random() * 100.0
```

# 函数

![](img/750b92790cdabe8df976962ba8bc905d_242_0.png)

### 章节目标

- 能够实现函数
- 熟悉参数传递的概念
- 制定将复杂任务分解为更简单任务的策略
- 能够确定变量的作用域
- 学习如何递归思考（可选）

### 章节内容

- 5.1 函数作为黑盒 220
- 5.2 实现和测试函数 222
- 语法 5.1：函数定义 223
- 语法 5.2：带函数的程序 224
- 编程提示 5.1：函数注释 226
- 5.3 参数传递 226
- 编程提示 5.2：不要修改参数变量 228
- 常见错误 5.1：试图修改参数 228
- 5.4 返回值 229
- 专题 5.1：使用单行复合语句 230
- 操作指南 5.1：实现函数 231
- 示例 5.1：生成随机密码 233
- 5.5 无返回值的函数 237
- 5.6 问题求解：可复用函数 239
- 5.7 问题求解：逐步细化 242
- 编程提示 5.3：保持函数简短 246
- 编程提示 5.4：跟踪函数 247
- 编程提示 5.5：存根 248
- 示例 5.2：计算课程成绩 248
- 5.8 变量作用域 251
- 编程提示 5.6：避免全局变量 253
- 示例 5.3：掷骰子 254
- 计算机与社会 5.1：个人计算 257
- 5.9 递归函数（可选）258
- 操作指南 5.2：递归思考 260

![](img/750b92790cdabe8df976962ba8bc905d_243_0.png)

函数将包含多个步骤的计算封装成易于理解和重用的形式。（左侧图片中的人正在执行“制作两杯浓缩咖啡”函数。）在本章中，你将学习如何设计和实现自己的函数。使用逐步细化的过程，你将能够将复杂任务分解为一组协作的函数。

## 5.1 函数作为黑盒

函数是一组带名称的指令。

一个 **函数** 是一组带名称的指令。你之前已经遇到过几个函数。例如，在第 2 章中介绍的 round 函数，包含将浮点数值四舍五入到指定小数位数的指令。

你 **调用** 函数以执行其指令。例如，考虑以下程序语句：

```
price = round(6.8275, 2) # Sets result to 6.83
```

使用表达式 round(6.8275, 2)，你的程序会调用 round 函数，请求它将 6.8275 四舍五入到两位小数。round 函数的指令将执行并计算结果。round 函数将其结果 **返回** 到调用函数的位置，你的程序恢复执行（参见图 1）。

调用函数时提供参数。

当另一个函数调用 round 函数时，它会提供“输入”，例如调用 round(6.8275, 2) 中的值 6.8275 和 2。这些值称为函数调用的 **参数**。请注意，它们不一定是由人类用户提供的输入。它们只是我们希望函数为其计算结果的值。round 函数计算的“输出”称为 **返回值**。

返回值是函数计算的结果。

函数可以接收多个参数，但只返回一个值。也可以定义没有参数的函数。例如，random 函数不需要任何参数即可生成随机数。

![](img/750b92790cdabe8df976962ba8bc905d_243_1.png)

**图 1** 函数调用的执行流程

### 图 2
round 函数作为黑盒

![](img/750b92790cdabe8df976962ba8bc905d_244_0.png)

函数的返回值会返回到程序中调用函数的位置。然后根据包含函数调用的语句对其进行处理。例如，假设你的程序包含语句
price = round(6.8275, 2)

当 round 函数返回其结果时，返回值将存储在变量 price 中。

不要将返回值与生成程序输出混淆。如果你希望打印返回值，需要添加诸如 print(price) 之类的语句。

此时，你可能会好奇 round 函数如何完成其工作。例如，round 如何计算 6.8275 四舍五入到两位小数是 6.83？幸运的是，作为函数的用户，你不需要知道函数是如何实现的。你只需要知道函数的规格：如果你提供参数 x 和 n，函数将返回 x 四舍五入到 n 位小数的结果。工程师使用“黑盒”一词来描述具有给定规格但未知实现的设备。你可以将 round 视为一个黑盒，如图 2 所示。

![](img/750b92790cdabe8df976962ba8bc905d_244_1.png)

虽然恒温器通常是白色的，但你可以将其视为一个“黑盒”。输入是所需温度。输出是发送给加热器或空调的信号。

### 自我检查

- 1. 考虑函数调用 round(3.14159, 2)。参数和返回值分别是什么？
- 2. 函数调用 round(round(4.99, 2), 0) 的返回值是什么？
- 3. Python 标准库 math 模块中的 ceil 函数描述如下：该函数接收一个数值参数 x，并返回大于等于 x 的最小整数浮点值 a。ceil(2.3) 的返回值是什么？
- 4. 无需了解 ceil 函数的实现即可确定自我检查 3 的答案。使用工程术语来描述 ceil 函数的这一方面。

练习 现在你可以尝试本章末尾的练习：R5.3、R5.5。





## 5.2 实现和测试函数

在本节中，你将学习如何根据给定规范实现函数，以及如何使用测试输入调用它。

### 5.2.1 实现函数

我们将从一个非常简单的示例开始：一个计算给定边长立方体体积的函数。

![](img/750b92790cdabe8df976962ba8bc905d_245_0.png)

cubeVolume 函数使用给定的边长来计算立方体的体积。

> 定义函数时，你需要为函数提供一个名称，并为每个参数提供一个变量。

编写此函数时，你需要

- 为函数选择一个名称（cubeVolume）。
- 为每个参数定义一个变量（sideLength）。这些变量称为参数变量。

将所有这些信息与 def 保留字结合起来，形成函数定义的第一行：

```python
def cubeVolume(sideLength):
```

这一行称为函数的头部。接下来，指定函数的主体。主体包含调用函数时执行的语句。

边长为 s 的立方体的体积是 s x s x s = s^3。但是，为了更清晰，我们的参数变量命名为 sideLength 而不是 s，因此我们需要计算 sideLength ** 3。

我们将把这个值存储在名为 volume 的变量中：

```python
volume = sideLength ** 3
```

为了返回函数的结果，请使用 return 语句：

```python
return volume
```

![](img/750b92790cdabe8df976962ba8bc905d_245_1.png)

return 语句将函数的结果返回给调用者。

函数是一个复合语句，要求主体中的语句缩进到同一级别。以下是完整的函数：

```python
def cubeVolume(sideLength) :
    volume = sideLength ** 3
    return volume
```

### 5.2.2 测试函数

在前一节中，你学习了如何编写函数。如果运行仅包含函数定义的程序，则什么也不会发生。毕竟，没有人在调用该函数。

为了测试函数，你的程序应包含

- 函数的定义。
- 调用函数并打印结果的语句。

以下是这样的程序：

```python
def cubeVolume(sideLength) :
    volume = sideLength ** 3
    return volume

result1 = cubeVolume(2)
result2 = cubeVolume(10)

print("A cube with side length 2 has volume", result1)
print("A cube with side length 10 has volume", result2)
```

请注意，当用不同的参数调用函数时，函数会返回不同的结果。考虑调用 cubeVolume(2)。参数 2 对应于 sideLength 参数变量。因此，在此次调用中，sideLength 为 2。函数计算 sideLength ** 3，即 2 ** 3。当用不同的参数（例如 10）调用函数时，函数会计算 10 ** 3。

### 语法 5.1 函数定义

![](img/750b92790cdabe8df976962ba8bc905d_246_0.png)

### 5.2.3 包含函数的程序

当你编写包含一个或多个函数的程序时，需要注意程序中函数定义和语句的顺序。

再看一遍前一节的程序。请注意，它包含

- cubeVolume 函数的定义。
- 几条语句，其中两条调用了该函数。

当 Python 解释器读取源代码时，它会读取每个函数定义以及函数定义中的每条语句。另一方面，任何不在函数定义中的语句都会在遇到时立即执行。因此，在调用每个函数之前定义它非常重要。例如，以下代码会产生编译时错误

```python
print(cubeVolume(10))

def cubeVolume(sideLength) :
    volume = sideLength ** 3
    return volume
```

编译器不知道 cubeVolume 函数将在程序后面定义。

但是，一个函数可以在另一个函数内部被调用，即使前者尚未定义。例如，以下代码完全合法：

```python
def main() :
    result = cubeVolume(2)
    print("A cube with side length 2 has volume", result)

def cubeVolume(sideLength) :
    volume = sideLength ** 3
    return volume

main()
```

请注意，尽管 cubeVolume 在 main 之后定义，但 cubeVolume 函数是在 main 函数内部被调用的。要了解为什么这不是问题，请考虑执行流程。main 和 cubeVolume 函数的定义会被处理。最后一行的语句不包含在任何函数中。因此，它会被直接执行。它调用 main 函数。main 函数的主体执行，并调用 cubeVolume，此时 cubeVolume 已知。

### 语法 5.2 带函数的程序

![](img/750b92790cdabe8df976962ba8bc905d_247_0.png)

在 Python 中定义和使用函数时，良好的编程实践是将所有语句放入函数中，并指定一个函数作为起点。在前一个示例中，main 函数是执行开始的点。起点可以使用任何合法名称，但我们选择了 main，因为它是其他常见语言中要求的函数名称。

当然，程序中必须有一条语句调用 main 函数。该语句是程序的最后一行，即 main()。

下面提供了包含注释的完整程序。请注意，两个函数都在同一文件中。还要注意描述 cubeVolume 函数行为的注释。（编程提示 5.1 描述了注释的格式。）

ch05/cubes.py

```python
##
# This program computes the volumes of two cubes.
#
def main() :
    result1 = cubeVolume(2)
    result2 = cubeVolume(10)
    print("A cube with side length 2 has volume", result1)
    print("A cube with side length 10 has volume", result2)

# Computes the volume of a cube.
# @param sideLength the length of a side of the cube
# @return the volume of the cube
def cubeVolume(sideLength) :
    volume = sideLength ** 3
    return volume

# Start the program.
main()
```

### 程序运行

```text
A cube with side length 2 has volume 8
A cube with side length 10 has volume 1000
```

![](img/750b92790cdabe8df976962ba8bc905d_248_0.png)

- 5. cubeVolume(3) 的值是多少？
- 6. cubeVolume(cubeVolume(2)) 的值是多少？
- 7. 提供 cubeVolume 函数主体的替代实现，不使用幂运算符。
- 8. 定义一个名为 squareArea 的函数，计算给定边长正方形的面积。
- 9. 考虑以下函数：

```python
def mystery(x, y) :
    result = (x + y) / (y - x)
    return result
```

调用 mystery(2, 3) 的结果是什么？

### 尝试练习

现在你可以尝试本章末尾的这些练习：R5.1、R5.2、P5.5、P5.22。

## 函数注释

每当你编写函数时，都应该对其行为进行*注释*。注释是给人类读者看的，而不是给编译器看的。不同的人偏好不同的函数注释布局。在本书中，我们将使用以下布局：

```python
## Computes the volume of a cube.
# @param sideLength the length of a side of the cube
# @return the volume of the cube
def cubeVolume(sideLength) :
    volume = sideLength ** 3
    return volume
```

> 函数注释解释函数的目的、参数的含义、返回值以及任何特殊要求。

这种特定的文档风格借鉴自 Java 编程语言。它受到多种文档工具的支持，例如 Doxygen（www.doxygen.org），该工具从 Python 源代码中提取 HTML 格式的文档。

函数注释的每一行都以第一列的井号（#）开头。第一行由两个井号表示，描述函数的目的。每个 @param 子句描述一个参数变量，而 @return 子句描述返回值。

记录 Python 函数目的还有一种替代方法（但在我们看来，描述性稍弱一些）。将一个称为“文档字符串”的字符串作为函数主体的第一条语句添加，如下所示：

```python
def cubeVolume(sideLength) :
    "Computes the volume of a cube."
    volume = sideLength ** 3
    return volume
```

我们不使用这种风格，但许多 Python 程序员使用。

请注意，函数注释记录的是设计（函数做什么、其输入和结果），而不是实现（函数如何做）。注释允许其他程序员将函数用作“黑箱”。

## 5.3 参数传递

> 参数变量保存函数调用中提供的参数。

在本节中，我们将更仔细地研究参数传递机制。调用函数时，会创建变量来接收函数的参数。这些变量称为**参数变量**。（另一个常用术语是**形式参数**。）调用时提供给函数的值是调用的**参数**。（这些值也常被称为**实际参数**。）每个参数变量都用相应的参数进行初始化。

![](img/750b92790cdabe8df976962ba8bc905d_249_0.png)

水果派食谱可能会说使用任何种类的水果。在这里，'fruit' 是参数变量的一个示例。苹果和樱桃是参数的示例。





## 图 3 参数传递

![](img/750b92790cdabe8df976962ba8bc905d_250_0.png)

请参考图 3 中所示的函数调用：
result1 = cubeVolume(2)

- 调用函数时，会创建 `cubeVolume` 函数的参数变量 `sideLength`。1
- 参数变量使用调用时传入的实参值进行初始化。在本例中，`sideLength` 被设置为 2。2
- 函数计算表达式 `sideLength ** 3`，其值为 8。该值存储在变量 `volume` 中。3
- 函数返回。其所有变量都被删除。返回值被传递给调用者，即调用 `cubeVolume` 函数的函数。调用者将返回值放入变量 `result1` 中。4

现在考虑后续调用 `cubeVolume(10)` 时会发生什么。会创建一个新的参数变量。（回想一下，当第一次 `cubeVolume` 调用返回时，之前的参数变量已被删除。）它被初始化为 10，过程重复。第二次函数调用完成后，其变量再次被删除。

## 10. 该程序打印什么？使用类似图 3 的图表来找出答案。

```
def main():
    a = 5
    b = 7
    print(mystery(a, b))
```

```
def mystery(x, y):
    z = x + y
    z = z / 2.0
    return z
```

```
main()
```

## 11. 该程序打印什么？使用类似图 3 的图表来找出答案。

```
def main():
    a = 4
    print(mystery(a + 1))

def mystery(x):
    y = x * x
    return y

main()
```

## 12. 该程序打印什么？使用类似图 3 的图表来找出答案。

```
def main():
    a = 5
    print(mystery(a))

def mystery(n):
    n = n + 1
    n = n + 1
    return n

main()
```

## 练习

现在你可以尝试本章末尾的这些练习：R5.4, R5.12, P5.8。

## 不要修改参数变量

在 Python 中，参数变量就像其他任何变量一样。你可以修改函数体中参数变量的值。例如，

```
def totalCents(dollars, cents):
    cents = dollars * 100 + cents  # Modifies parameter variable.
    return cents
```

然而，许多程序员发现这种做法令人困惑（参见常见错误 5.1）。为了避免困惑，只需引入一个单独的变量：

```
def totalCents(dollars, cents):
    result = dollars * 100 + cents
    return result
```

## 尝试修改参数

以下函数包含一个常见错误：尝试修改参数。

```
def addTax(price, rate):
    tax = price * rate / 100
    price = price + tax  # Has no effect outside the function.
    return tax
```

现在考虑此调用：
total = 10
addTax(total, 7.5)  # Does not modify total.

当调用 addTax 函数时，price 被设置为 total 的值，即 10。然后 price 被更改为 10.75。当函数返回时，其所有变量（包括 price 参数变量）都被删除。赋给它们的任何值都被简单遗忘。请注意，total 未更改。

在 Python 中，函数永远无法更改作为参数传递的变量的内容。当你用变量作为参数调用函数时，你实际上传递的不是变量，而是它包含的值。

## 5.4 返回值

return 语句终止函数调用并产生函数结果。

你使用 return 语句来指定函数的结果。在前面的示例中，每个 return 语句都返回了一个变量。但是，return 语句可以返回任何表达式的值。与其将返回值保存在变量中然后返回该变量，通常可以消除变量并返回更复杂表达式的值：

```
def cubeVolume(sideLength):
    return sideLength ** 3
```

当处理 return 语句时，函数会立即退出。一些程序员发现这种行为在函数开头处理异常情况时很方便：

```
def cubeVolume(sideLength):
    if sideLength < 0:
        return 0
    # Handle the regular case.
    ...
```

如果以 sideLength 的负值调用函数，则函数返回 0，并且函数的其余部分不执行。（参见图 4。）

函数的每个分支都应返回一个值。考虑以下错误的函数：

```
def cubeVolume(sideLength):
    if sideLength >= 0:
        return sideLength ** 3
    # Error—no return value if sideLength < 0
```

![](img/750b92790cdabe8df976962ba8bc905d_252_0.png)

![](img/750b92790cdabe8df976962ba8bc905d_252_1.png)

图 4 return 语句立即退出函数

编译器不会将其报告为错误。相反，特殊值 None 将从函数返回。正确实现如下：

```
def cubeVolume(sideLength):
    if sideLength < 0:
        return sideLength ** 3
    else:
        return 0
```

一些程序员不喜欢在函数中使用多个 return 语句。你可以通过将函数结果存储在变量中并在函数的最后一条语句中返回该变量来避免多个返回。例如：

```
def cubeVolume(sideLength):
    if sideLength >= 0:
        volume = sideLength ** 3
    else:
        volume = 0
    return volume
```

请参阅源代码中的 ch05/earthquake.py，查看演示返回值的函数的完整程序。

![](img/750b92790cdabe8df976962ba8bc905d_253_0.png)

- 13. 假设我们将 cubeVolume 函数的函数体更改为
  ```
  if sideLength < 0:
      return 0
  return sideLength ** 3
  ```
  此函数与本节中描述的函数有何不同？

- 14. 此函数有什么作用？
  ```
  def mystery(n):
      if n % 2 == 0:
          return True
      else:
          return False
  ```

- 15. 使用单个 return 语句实现自查 14 中的 mystery 函数。

## 练习

现在你可以尝试本章末尾的这些练习：R5.12, P5.20。

## 专题 5.1 使用单行复合语句

Python 中的复合语句通常跨多行编写。标题在一行上，主体在以下各行上，每个主体语句缩进到相同级别。但是，当主体包含单个语句时，复合语句可以写在一行上。例如，与其构造以下 if 语句：

![](img/750b92790cdabe8df976962ba8bc905d_253_1.png)

```
if digit == 1:
    return "one"
```

你可以使用特殊的单行形式，因为主体包含单个语句

```
if digit == 1: return "one"
```

这种形式在从集合中选择单个值并返回它的函数中非常有用。例如，此处使用的单行形式

```
if digit == 1: return "one"
if digit == 2: return "two"
if digit == 3: return "three"
if digit == 4: return "four"
if digit == 5: return "five"
if digit == 6: return "six"
if digit == 7: return "seven"
if digit == 8: return "eight"
if digit == 9: return "nine"
```

产生易于阅读的紧凑代码。
有时，使用单行复合语句可能会分散注意力或导致读者意外跳过重要细节。因此，在本书中，我们将其使用限制在包含 return 子句的 if 语句中。

## 操作指南 5.1 实现函数

![](img/750b92790cdabe8df976962ba8bc905d_254_0.png)

![](img/750b92790cdabe8df976962ba8bc905d_254_1.png)

函数是一种可以使用不同参数多次调用的计算，无论是在同一程序中还是在不同程序中。每当可能需要多次使用某个计算时，就将其转换为函数。

**问题描述** 假设你正在帮助研究埃及金字塔的考古学家。你承担了编写一个函数的任务，该函数根据给定的高度和底边长度确定金字塔的体积。

- **步骤 1** 描述函数应做什么。
- 提供简单的英文描述，例如“计算底面为正方形的金字塔的体积。”

- **步骤 2** 确定函数的“输入”。
- 列出 _所有_ 可能变化的参数。初学者常见的错误是实现过于具体的函数。例如，你可能知道吉萨大金字塔（埃及金字塔中最大的）高 146 米，底边长 230 米。即使原始问题只询问了吉萨大金字塔，你 _不_ 应该在计算中使用这些数字。编写一个计算 _任意_ 金字塔体积的函数同样容易，而且更有用。在本例中，参数是金字塔的高度和底边长度。
- > 将可重用的计算转换为函数。

- **步骤 3** 确定参数变量和返回值的类型。
- 高度和底边长度都可以是浮点数。计算出的体积也是浮点数，返回类型为 float。因此，函数的文档将是

  ```
  ## Computes the volume of a pyramid whose base is square.
  ## @param height a float indicating the height of the pyramid
  ## @param baseLength a float indicating the length of one side of the pyramid's base
  ## @return the volume of the pyramid as a float
  # and the function will be defined as
  def pyramidVolume(height, baseLength):
  ```

- **步骤 4** 编写获取所需结果的伪代码。
- 在大多数情况下，函数需要执行多个步骤才能找到所需答案。你可能需要使用数学公式、分支或循环。用伪代码表达你的函数。




通过互联网搜索可以得知，金字塔的体积计算公式为

```
volume = 1/3 x height x base area
```

因为底面是正方形，所以有

```
base area = base length x base length
```

利用这两个公式，我们可以根据参数计算体积。

## 第5步 实现函数体。

在本示例中，函数体非常简单。注意使用 return 语句返回结果。

```
def pyramidVolume(height, baseLength):
    baseArea = baseLength * baseLength
    return height * baseArea / 3
```

## 第6步 测试你的函数。

实现函数后，你应该对其进行隔离测试。这种测试称为单元测试。手动设计测试用例，并确保函数产生正确的结果。

例如，对于高度为 9、底边长为 10 的金字塔，我们期望体积为 1/3 x 9 x 100 = 300。如果高度为 0，我们期望体积为 0。

```
def main():
    print("Volume: " + pyramidVolume(9, 10))
    print("Expected: 300")
    print("Volume: " + pyramidVolume(0, 10))
    print("Expected: 0")
```

输出表明函数按预期工作：

```
Volume: 300
Expected: 300
Volume: 0
Expected: 0
```

计算金字塔体积的完整程序如下所示。

## ch05/pyramids.py

```
##
## This program defines a function for calculating a pyramid's volume and
# provides a unit test for the function.
#
#
def main():
    print("Volume: ", pyramidVolume(9, 10))
    print("Expected: 300")
    print("Volume: ", pyramidVolume(0, 10))
    print("Expected: 0")

# Computes the volume of a pyramid whose base is a square.
# param height a float indicating the height of the pyramid
# param baseLength a float indicating the length of one side of the pyramid's base
# return the volume of the pyramid as a float
def pyramidVolume(height, baseLength):
    baseArea = baseLength * baseLength
    return height * baseArea / 3

# Start the program.
main()
```

## 已解示例 5.1 生成随机密码

![](img/750b92790cdabe8df976962ba8bc905d_256_0.png)

**问题描述** 许多网站和软件包要求你创建包含至少一个数字和一个特殊字符的密码。你的任务是编写一个程序，生成指定长度的此类密码。字符应随机选择。

![](img/750b92790cdabe8df976962ba8bc905d_256_1.png)

### 第1步 描述函数应执行的操作。

问题描述要求你编写一个程序，而不是一个函数。我们将编写一个密码生成函数，并从程序的主函数中调用它。

让我们更精确地描述该函数。它将生成包含指定数量字符的密码。我们可以包含多个数字和特殊字符，但为简单起见，我们决定每种只包含一个。我们需要决定哪些特殊字符是有效的。对于我们的解决方案，我们将使用以下集合：

- + - * / ? ! @ # $ % &

密码的其余字符是字母。为简单起见，我们将只使用英文字母的小写字母。

### 第2步 确定函数的“输入”。

只有一个参数：密码的长度。

### 第3步 确定参数变量和返回值的类型。

此时，我们有足够的信息来记录和指定函数头：

```
# Generates a random password.
# @param length an integer that specifies the length of the password
# @return a string containing the password of the given length with one
# digit and one special character
#
def makePassword(length):
```

### 第4步 编写获取所需结果的伪代码。

以下是生成密码的一种方法：

- 创建一个名为 password 的空字符串。
- 随机生成 length - 2 个字母并将其追加到 password。
- 随机生成一个数字并将其插入 password 的随机位置。
- 随机生成一个符号并将其插入 password 的随机位置。

如何生成随机字母、数字或符号？如何将数字或符号插入随机位置？我们将把这些任务委托给辅助函数。这些函数中的每一个都启动一个新的步骤序列，为了更清晰，我们将在本函数的步骤之后放置它们。

### 第5步 实现函数体。

我们需要知道第4步中描述的两个辅助函数（我们将在本函数之后完成它们）的“黑盒”描述。如下所示：

```
## Returns a string containing one character randomly chosen from a given string.
## @param characters the string from which to randomly choose a character
## @return a substring of length 1, taken at a random index
##
def randomCharacter(characters):
## Inserts one string into another at a random position.
## @param string the string into which another string is inserted
## @param toInsert the string to be inserted
## @return the string that results from inserting toInsert into string
##
def insertATRandom(string, toInsert):
```

现在我们可以将第4步中的伪代码翻译成 Python：

```
def makePassword(Length):
    password = ""
    for i in range(Length - 2):
        password = password + randomCharacter("abcdefghijklmnopqrstuvwxyz")
    randomDigit = randomCharacter("0123456789")
    password = insertATRandom(password, randomDigit)
    randomSymbol = randomCharacter("+-*?/!@#$%^&")
    password = insertATRandom(password, randomSymbol)
    return password
```

### 第6步 测试你的函数。

由于我们的函数依赖于多个辅助函数，我们必须先实现辅助函数，如以下各节所述。（如果你不想等待，可以使用编程提示 5.5 中描述的桩技术。）以下是一个调用 makePassword 函数的简单主函数：

```
def main():
    result = makePassword(8)
    print(result)
```

将所有函数放入名为 password.py 的文件中。添加对 main 的调用。运行程序几次。典型输出如下：

```
u@taar8f
i?f5idhg
ots3rvdv
```

每个输出的长度为 8，并包含一个数字和一个特殊符号。

### 针对第一个辅助函数重复上述步骤

现在是时候转向生成随机字母、数字或特殊符号的辅助函数了。

### 第1步 描述函数应执行的操作。

我们如何处理字母、数字或特殊符号之间的选择？当然，我们可以编写三个单独的函数，但最好是能用一个函数解决所有三个任务。我们可以要求一个参数，例如 1 表示字母，2 表示数字，3 表示特殊符号。但退后一步，我们可以提供一个更通用的函数，它只需从任何集合中选择一个随机字符。传递字符串 "abcdefghijklmnopqrstuvwxyz" 会生成一个随机小写字母。要获取随机数字，请改为传递字符串 "0123456789"。现在我们知道我们的函数应该做什么。给定任何字符串，它应该返回其中的一个随机字符。

### 第2步 确定函数的“输入”。

输入是任何字符串。

### 第3步 确定参数变量和返回值的类型。

输入类型显然是字符串，返回值也是字符串。函数头将是：

```
def randomCharacter(characters):
```

### 第4步 编写获取所需结果的伪代码。

n = 输入字符串 characters 的长度
r = 0 到 n - 1 之间的随机整数
返回从 r 开始的长度为 1 的 characters 子字符串

### 第5步 实现函数体。

只需将伪代码翻译成 Python：

```
def randomCharacter(characters):
    n = len(characters)
    r = randint(0, n - 1)
    return characters[r]
```

### 第6步 测试你的函数。

提供一个仅用于测试此函数的程序文件：

```
from random import randint
def main():
    for i in range(10):
        print(randomCharacter("abcdef", end=""))
    print()
def randomCharacter(characters):
    n = len(characters)
    r = randint(0, n - 1)
    return characters[r]
main()
```

运行此程序时，你可能会得到类似下面的输出：
afcdfeefac
这表明该函数工作正确。

### 针对第二个辅助函数重复上述步骤

最后，我们实现第二个辅助函数，它将包含单个字符的字符串插入到字符串的随机位置。




## 步骤 1 描述函数应执行的操作

假设我们有一个字符串 "arcxsw" 和一个字符串 "8"。那么第二个字符串应插入到随机位置，返回如 "arc8xsw" 或 "arcxsw8" 这样的字符串。实际上，第二个字符串长度为 1 并不重要，因此我们只需指定函数应将任意字符串插入到给定字符串中。

## 步骤 2 确定函数的“输入”

第一个输入是应插入另一个字符串的字符串。第二个输入是要插入的字符串。

## 步骤 3 确定参数变量和返回值的类型

输入均为字符串，结果也是字符串。我们现在可以完整地描述函数：

```
## Inserts one string into another at a random position.
# @param string the string into which another string is inserted
# @param toInsert the string to be inserted
# @return a string that results from inserting toInsert into string
#
def insertAtRandom(string, toInsert) :
```

## 步骤 4 编写获取所需结果的伪代码

没有用于将一个字符串插入到另一个字符串中的预定义函数。相反，我们需要找到插入位置，然后通过取两个子字符串来“拆分”第一个字符串：插入位置之前的字符，以及插入位置之后的字符。

插入位置有多少种选择？如果字符串长度为 6，则有七种选择：

- 1. |arcxsw
- 2. a|rcxsw
- 3. ar|cxsw
- 4. arc|xsw
- 5. arcx|sw
- 6. arcxs|w
- 7. arcxsw|

一般来说，如果字符串长度为 n，则有 n + 1 种选择，范围从 0（字符串开始之前）到 n（字符串结束之后）。

以下是伪代码：

```
n = length of the string
r = a random integer between 0 and n (inclusive)
result = the characters in string from 0 to r (exclusive) + toInsert + the remainder of string
```

## 步骤 5 翻译函数体

将伪代码翻译为 Python：

```
def insertAtRandom(string, toInsert) :
    n = len(string)
    r = randint(0, n)
    result = ""
    for i in range(r) :
        result = result + string[i]
    result = result + toInsert
    for i in range(r, n) :
        result = result + string[i]
    return result
```

## 步骤 6 测试函数

仅提供用于测试此函数的程序文件：

```
from random import randint

def main() :
    for i in range(10) :
        print(insertAtRandom("arxcsw", "8"))
```

```
def insertAtRandom(string, toInsert) :
    n = len(string)
    r = randint(0, n)
    result = ""
    for i in range(r) :
        result = result + string[i]
    result = result + toInsert
    for i in range(r, n) :
        result = result + string[i]
    return result
```

```
main()
```

运行此程序时，您可能会得到如下输出：

```
arxcsw8
a8rcscw
arxc8sw
a8rxcs8w
arxcsw8
arxc8sw
arxcsw8
a8rcscw
8arxcsw
arxcsw
```

输出显示，第二个字符串正在被插入到任意位置，包括第一个字符串的开头和结尾。

有关完整程序，请参阅源代码中的 password.py。

## 5.5 无返回值的函数

> 某些函数可能不返回值，但可以产生输出。

有时，您需要执行一系列不产生值的指令。如果该指令序列出现多次，您会希望将其封装为一个函数。

以下是一个典型示例：您的任务是将字符串打印在一个框中，如下所示：

```
!Hello!
-------
```

![](img/750b92790cdabe8df976962ba8bc905d_260_0.png)

有些函数被调用是因为它们产生输出，尽管它们不返回值。但是，可以用不同的字符串替换 "Hello"。此任务的函数可以定义如下：

```
def boxString(contents) :
```

现在，您通常通过为解决任务制定一般算法来开发函数体。

- 打印一行，包含 n + 2 个 - 字符，其中 n 是字符串的长度。
- 打印一行，包含内容，左右两侧各有一个 |。
- 打印另一行，包含 n + 2 个 - 字符。

以下是函数实现：

```
## Prints a string in a box.
# @param contents the string to enclose in a box
#
def boxString(contents) :
   n = len(contents)
   print("-" * (n + 2))
   print("|" + contents + "|")
   print("-" * (n + 2))
```

请注意，此函数不计算任何值。它执行一些操作，然后返回给调用者。实际上，函数返回一个名为 None 的特殊值，但您无法对该值做任何事情。

由于没有有用的返回值，请不要在表达式中使用 boxString。您可以调用

```
boxString("Hello")
```

但不要调用

```
result = boxString("Hello") # No—boxString doesn't return a useful result.
```

如果您希望在未到达函数末尾之前从不计算值的函数中返回，请使用不带值的 return 语句。例如，

```
def boxString(contents) :
   n = len(contents)
   if n == 0 :
      return
   print("-" * (n + 2))
   print("|" + contents + "|")
   print("-" * (n + 2))
```

![](img/750b92790cdabe8df976962ba8bc905d_261_0.png)

- 16. 如何使用 boxString 函数生成以下打印输出？
  - !Hello!
  - !World!
- 17. 以下语句有什么问题？
  - print(boxString("Hello"))
- 18. 实现一个名为 shout 的函数，它打印一行，由一个字符串后跟三个感叹号组成。例如，shout("Hello") 应打印 Hello!!!。该函数不应返回值。

- 19. 您将如何修改 boxString 函数，以在被框住的字符串周围留出空格，如下所示：
! Hello !

```
! Hello !
```

立即练习 现在您可以尝试本章末尾的练习：R5.6、P5.25。

## 5.6 问题求解：可重用函数

通过定义函数来消除复制的代码或伪代码。

您已使用过许多 Python 函数，包括内置函数和标准库中的函数。这些函数作为 Python 平台的一部分提供，以便程序员无需重新创建它们。当然，Python 库无法涵盖每一种可以想象到的需求。您通常可以通过设计可用于多个问题的自定义函数来节省时间。

当您多次编写几乎相同的代码或伪代码时，无论是在同一个程序中还是在不同的程序中，都应考虑引入一个函数。以下是代码复制的典型示例：

```
hours = int(input("Enter a value between 0 and 23: "))
while hours < 0 or hours > 23 :
    print("Error: value out of range.")
    hours = int(input("Enter a value between 0 and 23: "))
minutes = int(input("Enter a value between 0 and 59 :"))
while minutes < 0 or minutes > 59 :
    print("Error: value out of range.")
    minutes = int(input("Enter a value between 0 and 59 :"))
```

此程序段读取两个变量，确保它们都在某个范围内。可以轻松地将共同行为提取到一个函数中：

```
# Prompts a user to enter a value up to a given maximum until the user provides
# a valid input.
#
# @param high an integer indicating the largest allowable input
#
# Return the integer value provided by the user (between 0 and high, inclusive)
#
def readIntUpTo(high) :
    value = int(input("Enter a value between 0 and " + str(high) + ": "))
    while value < 0 or value > high :
        print("Error: value out of range.")
        value = int(input("Enter a value between 0 and " + str(high) + ": "))
    return value
```

然后使用此函数两次：
hours = readIntUpTo(23)
minutes = readIntUpTo(59)

我们现在已删除循环的复制——它只出现一次，在函数内部。

请注意，该函数可在其他需要读取整数值的程序中重用。但是，我们应考虑最小值不一定总是为零的可能性。




这些房屋不是由不同的建造者建造的。同样，程序员使用函数，而不是复制的代码，来多次执行相同的任务。

![](img/750b92790cdabe8df976962ba8bc905d_263_0.png)

设计你的函数以使其可重用。为函数重用时可能变化的值提供参数变量。

## 更好的替代方案是：

```
## Prompts a user to enter a value within a given range until the user provides
# a valid input.
# @param low an integer indicating the smallest allowable input
# @param high an integer indicating the largest allowable input
# @return the integer value provided by the user (between low and high, inclusive)
#
def readIntBetween(low, high) :
    value = int(input("Enter a value between " + str(low) + " and " +
                      str(high) + " : "))
    while value < low or value > high :
        print("Error: value out of range.")
        value = int(input("Enter a value between " + str(low) + " and " +
                          str(high) + " : "))
    return value
```

在我们的程序中，我们调用 hours = readIntBetween(0, 23)

另一个程序可以调用 month = readIntBetween(1, 12)

通常，当函数被重用时，你希望为变化的值提供参数变量。下面提供了演示 readIntBetween 函数的完整程序。

## ch05/readtime.py

```
## This program demonstrates a reusable function.
#
#
#
def main() :
    print("Please enter a time: hours, then minutes.")
    hours = readIntBetween(0, 23)
    minutes = readIntBetween(0, 59)
    print("You entered %d hours and %d minutes." % (hours, minutes))

## Prompts a user to enter a value within a given range until the user provides
# a valid input.
# @param low an integer indicating the smallest allowable input
# @param high an integer indicating the largest allowable input
# @return the integer value provided by the user (between low and high, inclusive)
#
def readIntBetween(low, high) :
    value = int(input("Enter a value between " + str(low) + " and " +
        str(high) + ": "))
    while value < low or value > high :
        print("Error: value out of range.")
        value = int(input("Enter a value between " + str(low) + " and " +
            str(high) + ": "))
    return value

# Start the program.
main()
```

## 程序运行

请输入 0 到 23 之间的值：25
错误：值超出范围。
请输入 0 到 23 之间的值：20
请输入 0 到 59 之间的值：-1
错误：值超出范围。
请输入 0 到 59 之间的值：30
您输入了 20 小时和 30 分钟。

![](img/750b92790cdabe8df976962ba8bc905d_264_0.png)

- 20. 考虑以下语句：
  totalPennies = round(100 * (total) % 100
  taxPennies = round(100 * (total * taxRate)) % 100
  引入一个函数以减少代码重复。

- 21. 考虑这个在页面左侧或右侧打印页码的函数：
  if page % 2 == 0
      print(page)
  else :
      print("%60s%d" % (" ", page))
  引入一个返回布尔值的函数，以使 if 语句中的条件更易于理解。

- 22. 考虑以下计算复利的函数，该账户初始余额为 10,000 美元，利率为 5%：
  def balance(years) :
      return 10000 * (1.05 ** years)
  你如何使此函数更具可重用性？

- 23. 注释解释了以下循环的作用。改用函数。
  # Counts the number of spaces
  spaces = 0
  for char in userInput :
      if char == " " :
          spaces = spaces + 1

- 24. 在自查 23 中，你被要求实现一个计算空格数量的函数。你如何将其泛化，以便它可以计算任何字符？你为什么想要这样做？

## 尝试练习

现在你可以尝试本章末尾的这些练习：R5.7、P5.21。

## 5.7 问题求解：逐步求精

使用逐步求精的过程将复杂任务分解为更简单的任务。

问题求解中最强大的策略之一是逐步求精的过程。要解决一项困难任务，将其分解为更简单的任务。然后不断将更简单的任务分解为更简单的任务，直到剩下的都是你知道如何解决的任务。

现在将此过程应用于日常生活中的一个问题。你早上起床，非喝咖啡不可。你如何得到咖啡？你看看能否让其他人（比如你的母亲或伴侣）给你带一些。如果这行不通，你就必须自己煮咖啡。

![](img/750b92790cdabe8df976962ba8bc905d_265_0.png)

生产过程被分解为一系列装配步骤。

![](img/750b92790cdabe8df976962ba8bc905d_265_1.png)

### 图 5 咖啡制作解决方案的流程图

你如何制作咖啡？如果有速溶咖啡，你可以制作速溶咖啡。如何制作速溶咖啡？只需烧开水，然后将开水与速溶咖啡混合。如何烧开水？如果有微波炉，则给杯子装满水，把它放入微波炉加热三分钟。否则，给水壶装满水，在炉子上加热直到水沸腾。

另一方面，如果你没有速溶咖啡，就必须冲泡咖啡。如何冲泡咖啡？你向咖啡机中加水，放入滤纸，磨咖啡，将咖啡放入滤纸，然后打开咖啡机。如何磨咖啡？你将咖啡豆放入咖啡研磨机，按下按钮 60 秒。

图 5 以流程图的形式展示了咖啡制作解决方案。求精以展开框的形式显示。在 Python 中，你将求精实现为一个函数。例如，函数 makeCoffee 会调用 grindCoffee，而 brewCoffee 会从函数 makeCoffee 中被调用。

让我们将逐步求精过程应用于一个编程问题。打印支票时，习惯上将支票金额既写成数字（“$274.15”），也写成文本字符串（“two hundred seventy four dollars and 15 cents”）。这样做可以减少收款人在金额前添加几个数字的诱惑。

对人类来说，这并不特别困难，但计算机如何做到这一点呢？没有内置函数能将 274 转换为“two hundred seventy four”。我们需要编写这个函数。以下是我们想要编写的函数的描述：

```
## Turns a number into its English name.
## @param number a positive integer < 1,000
## @return the name of the number (e.g., “two hundred seventy four”)
def intName(number) :
```

当你发现需要一个函数时，编写参数变量和返回值的描述。

这个函数如何完成它的工作？先考虑一个简单的情况。如果数字在 1 到 9 之间，我们需要计算“one” ... “nine”。事实上，对于百位（two hundred）我们也需要同样的计算。任何需要多次使用的东西，最好都将其变成一个函数。与其编写整个函数，不如只写注释：

```
## Turns a digit into its English name.
## @param digit an integer between 1 and 9
## @return the name of digit (“one” ... “nine”)
def digitName(digit) :
```

一个函数可能需要更简单的函数来完成其工作。

10 到 19 之间的数字是特殊情况。让我们有一个单独的函数 teenName，将它们转换为字符串“eleven”、“twelve”、“thirteen”等等：

```
## Turns a number between 10 and 19 into its English name.
## @param number an integer between 10 and 19
## @return the name of the given number (“ten” ... “nineteen”)
def teenName(number) :
```

![](img/750b92790cdabe8df976962ba8bc905d_266_0.png)

接下来，假设数字在 20 到 99 之间。这样的数字的名称有两部分，例如“seventy four”。我们需要一种方法来生成第一部分，“twenty”、“thirty”等等。同样，我们将该计算放入一个单独的函数中：

```
## Gives the name of the tens part of a number between 20 and 99.
# @param number: an integer between 20 and 99
# @return the name of the tens part of the number (“twenty” ... “ninety”)
#
def tensName(number):
```

现在让我们为 intName 函数编写伪代码。如果数字在 100 到 999 之间，我们显示一个数字和单词“hundred”（例如“two hundred”）。然后我们删除百位，例如将 274 减少到 74。接下来，假设剩余部分至少为 20 且最多为 99。如果数字能被 10 整除，我们使用 tensName，然后就完成了。否则，我们使用 tensName 打印十位（例如“seventy”）并删除十位，将 74 减少到 4。在单独的分支中，我们处理 10 到 19 之间的数字。最后，我们打印任何剩余的个位数字（例如“four”）。

```
part + number (The part that still needs to be converted)
name += “(The name of the number)
If part -> 100
    name += name of hundreds in part + “ hundred”
    Remove hundreds from part.
If part -> 20
    Append tensName(part) to name.
    Remove tens from part.
Else if part -> 10
    Append teenName(part) to name.
    part -> 0
If part > 0
    Append digitName(part) to name.
```

将伪代码转换为 Python 很简单。结果显示在本节末尾的源代码清单中。

注意我们如何依赖辅助函数来完成大部分细节工作。使用逐步求精的过程，我们现在需要考虑这些辅助函数。

让我们从 digitName 函数开始。这个函数实现起来非常简单，实际上不需要伪代码。只需使用一个带有九个分支的 if 语句：

```
def digitName(digit):
    if (digit == 1): return "one"
    if (digit == 2): return "two"
    ...
```

teenName 和 tensName 函数类似。

至此，逐步求精过程结束。以下是完整的程序：

## ch05/intname.py

```
1 ##
2 #
3 # This program turns an integer into its English name.
4 #
```




## 5.7 问题求解：逐步求精

```
def main():
    value = int(input("Please enter a positive integer < 1000: "))
    print(intName(value))

## Turns a number into its English name.
# @param number a positive integer < 1,000
# @return the name of the number (e.g., "two hundred seventy four")
def intName(number) :
    part = number # The part that still needs to be converted.
    name = "" # The name of the number.

    if part >= 100 :
        name = digitName(part // 100) + " hundred"
        part = part % 100

    if part >= 20 :
        name = name + " " + tensName(part)
        part = part % 10
    elif part >= 10 :
        name = name + " " + teenName(part)
        part = 0

    if part > 0 :
        name = name + " " + digitName(part)

    return name
```

```
## Turns a digit into its English name.
# @param digit an integer between 1 and 9
# @return the name of digit ("one" ... "nine")
def digitName(digit) :
    if digit == 1 : return "one"
    if digit == 2 : return "two"
    if digit == 3 : return "three"
    if digit == 4 : return "four"
    if digit == 5 : return "five"
    if digit == 6 : return "six"
    if digit == 7 : return "seven"
    if digit == 8 : return "eight"
    if digit == 9 : return "nine"
    return ""
```

```
## Turns a number between 10 and 19 into its English name.
# @param number an integer between 10 and 19
# @return the name of the given number ("ten" ... "nineteen")
def teenName(number) :
    if number == 10 : return "ten"
    if number == 11 : return "eleven"
    if number == 12 : return "twelve"
    if number == 13 : return "thirteen"
    if number == 14 : return "fourteen"
    if number == 15 : return "fifteen"
    if number == 16 : return "sixteen"
    if number == 17 : return "seventeen"
    if number == 18 : return "eighteen"
    if number == 19 : return "nineteen"
    return ""
```

```
## Gives the name of the tens part of a number between 20 and 99.
# @param number an integer between 20 and 99
# @return the name of the tens part of the number ("twenty" ... "ninety")

def tensName(number) :
    if number >= 90 : return "ninety"
    if number >= 80 : return "eighty"
    if number >= 70 : return "seventy"
    if number >= 60 : return "sixty"
    if number >= 50 : return "fifty"
    if number >= 40 : return "forty"
    if number >= 30 : return "thirty"
    if number >= 20 : return "twenty"
    return ""

# Start the program.
main()
```

### 程序运行

```
Please enter a positive integer < 1000: 729
seven hundred twenty nine
```

### 自我检查

- 25. 解释你可以如何改进 `intName` 函数，使其能够处理高达 9999 的参数。
- 26. 为什么第 26 行将 `part` 设置为 0？
- 27. 当你调用 `intName(0)` 时会发生什么？你如何修改 `intName` 函数以正确处理这种情况？
- 28. 跟踪函数调用 `intName(72)`，如编程提示 5.4 所述。
- 29. 使用编程提示 5.4 中描述的逐步求精过程，将打印以下表格的任务分解为更简单的任务。

| i | j | i * j | i |
|---|---|---|---|
| 1 | 1 | 1 | 1 |
| 2 | 8 | 8 | 8 |
| 20 | 8000 | 8000 | 8000 |

### 尝试练习

现在你可以尝试本章末尾的这些练习：R5.10、P5.11、P5.24。

### 保持函数简短

编写函数有一定成本。你需要设计、编写和测试该函数。函数需要有文档。你需要花费一些精力使函数可复用，而不是与特定上下文绑定。为了避免这种成本，总是很诱人将越来越多的代码塞进一个地方，而不是费劲地将代码拆分为独立的函数。很常见的是看到经验不足的程序员编写出几百行长的函数。作为经验法则，如果一个函数太长，以至于其代码在开发环境中无法在单个屏幕上显示，那么它可能应该被拆分。

### 跟踪函数

![](img/750b92790cdabe8df976962ba8bc905d_270_0.png)

当你设计一个复杂函数时，在将程序交给计算机之前，最好先进行手动演练。

拿一张索引卡，或其他纸片，写下你想要研究的函数调用。写出函数名和参数变量的名称及值，如下所示：

```
intName(number * 416)
```

然后写出函数变量的名称和初始值。将它们写在表格中，因为你在演练代码时会更新它们。

| part | name |
| --- | --- |
| 416 | "" |

我们进入测试 part >= 100。part / 100 是 4，part % 100 是 16。digitName(4) 很容易看出是 “four”。（如果 digitName 很复杂，你会开始另一张纸来计算那个函数调用。以这种方式积累几张纸是很常见的。）

现在 name 已更改为 name + " " + digitName(part / 100) + " hundred"，part 已更改为 part % 100，即 16。

| part | name |
| --- | --- |
| 416 | "" |
| 16 | "four hundred" |

现在你进入分支 part >= 10。teenName(16) 是 sixteen，因此变量现在具有以下值

| part | name |
| --- | --- |
| 416 | "" |
| 16 | "four hundred" |
| 0 | "four hundred sixteen" |

现在清楚为什么需要在第 26 行将 part 设置为 0 了。否则，你会进入下一个分支，结果将是 “four hundred sixteen six”。跟踪代码是理解函数微妙之处的有效方法。

## 编程提示 5.5

### 桩函数

编写较大的程序时，并不总是可行一次性实现和测试所有函数。你通常需要测试一个调用另一个函数的函数，但另一个函数尚未实现。这时，你可以暂时用一个桩函数替换缺失的函数。桩函数是一个返回足够用于测试另一个函数的示例值的函数。以下是桩函数的示例。

![](img/750b92790cdabe8df976962ba8bc905d_271_0.png)

桩函数是可用于测试的不完整函数。

```
# Turns a digit into its English name.
# param digit an integer between 1 and 9
# return the name of the digit ("one" ... "nine")
def digitName(digit) :
    return "mumble"
```

```
# Gives the name of the tens part of a number between 20 and 99.
# param number an integer between 20 and 99
# return the tens name of the number ("twenty" ... "ninety")
def tensName(number):
    return "mumblely"
```

如果将这些桩与 intName 函数结合，并用参数 274 进行测试，你将得到结果 'mumble hundred mumblely mumble'，这表明 intName 函数的基本逻辑正常工作。

## 已解示例 5.2 计算课程成绩

### 问题描述

本课程的学生参加四次考试，每次考试获得一个字母等级（A+、A、A-、B+、B、B-、C+、C、C-、D+、D、D- 或 F）。课程成绩通过去掉最低等级并对剩余三个等级取平均值来确定。要对等级取平均值，首先使用通常方案将它们转换为数字等级：A+ = 4.3，A = 4.0，A- = 3.7，B+ = 3.3，...，D- = 0.7，F = 0。然后计算平均值并将其转换回最接近的字母等级。例如，平均值 3.51 将是 A-。

![](img/750b92790cdabe8df976962ba8bc905d_271_1.png)

你的任务是读取四个字母等级，每行一个。

```
letterGrade1
letterGrade2
letterGrade3
letterGrade4
```

例如，

```
A-
B+
C
A
```

对于每组四个输入行，你的输出应该是课程获得的字母等级，如上所述。例如，A-
输入的结束将由 letterGrade1 输入为 0 来指示。

### 步骤 1 执行逐步求精。

我们将使用逐步求精过程。为了处理输入，我们可以逐行处理。因此，我们定义任务“处理行”。

要处理一行，我们读取第一个等级，如果它是 0 则退出。否则，我们读取四个等级。因为我们需要它们的数字形式，所以我们确定一个任务“将字母等级转换为数字”。

然后我们有四个数字，需要找到最小的一个。这是另一个任务“找出四个值中的最小值”。为了对剩余的求平均值，我们计算所有值的总和，减去最小值，然后除以三。我们说这不值得作为子任务。

接下来，我们需要将结果转换回字母等级。这是另一个子任务“将数字等级转换为字母”。最后，我们打印字母等级。这又很简单，不需要子任务。

### 步骤 2 将字母等级转换为数字。

如何将字母等级转换为数字？遵循以下算法：

- 获取第一个字符。
- 将 A 转换为 4，B 转换为 3，C 转换为 2，D 转换为 1，F 转换为 0。
- 如果有 + 后缀，加 0.3
- 否则，如果有 - 后缀，减 0.3。

以下是该任务的函数：

```
## Converts a letter grade to a number.
# @param grade a letter grade (A+, A, A-, ..., D-, F)
# @return the equivalent number grade

def gradeToNumber(grade):
    result = 0
    first = grade[0]
    if first == "A" :
        result = 4
    elif first == "B" :
        result = 3
    elif first == "C" :
        result = 2
    elif first == "D" :
        result = 1

    if len(grade) > 1 :
        second = grade[1]
        if second == "+" :
            result = result + 0.3
        elif second == "-" :
            result = result - 0.3

    return result
```

### 步骤 3 将数字等级转换为字母。

如何进行相反的转换？这里的挑战是我们需要转换为最近的字母等级。例如，如果 x 是数字等级，那么我们有：

- 2.5 <= x < 2.85: B-
- 2.85 <= x < 3.15: B
- 3.15 <= x < 3.5: B+





我们可以创建一个具有 13 个分支的函数，每个有效字母等级对应一个分支。

```python
## Converts a number to the nearest letter grade.
# @param x a number between 0 and 4.3.
# @return the nearest letter grade
def numberToGrade(x) :
    if x >= 4.15 : return "A+"
    if x > 3.85 : return "A"
    if x > 3.5 : return "A-"
    if x > 3.15 : return "B+"
    if x > 2.85 : return "B"
    if x > 2.5 : return "B-"
    if x > 2.15 : return "C+"
    if x > 1.85 : return "C"
    if x > 1.5 : return "C-"
    if x > 1.15 : return "D+"
    if x > 0.85 : return "D"
    if x > 0.5 : return "D-"
    return "F"
```

## 步骤 4 查找四个数中的最小值

最后，我们如何找到四个数中的最小值？Python 提供了 `min` 函数，它接受多个值作为参数，并从中返回最小值。例如：

result = min(5, 8, 2, 23)
will assign 2 to variable result.

## 步骤 5 处理一行

如前所述，处理一行时，我们遵循以下步骤：

- 读取四个输入字符串。
- 将等级转换为数字。
- 去掉最低等级后计算平均值。
- 打印与该平均值对应的等级。

但是，如果读取第一个输入字符串并发现 Q，我们需要向调用方发出信号，表明已到达输入集的末尾，且不应再进行进一步调用。

我们的函数将返回一个布尔值，如果成功则返回 True，如果遇到哨兵值则返回 False。

```python
# Processes one line of input.
# @return True if the sentinel was encountered or False otherwise
def processLine() :
    # Read the first grade.
    grade1 = input("Enter the first grade or Q to quit: ")
    if grade1.upper() == "Q" :
        return True
    # Read the next three grades.
    grade2 = input("Enter the second grade: ")
    grade3 = input("Enter the third grade: ")
    grade4 = input("Enter the fourth grade: ")
    # Compute and print their average.
    x1 = gradeToNumber(grade1)
    x2 = gradeToNumber(grade2)
    x3 = gradeToNumber(grade3)
    x4 = gradeToNumber(grade4)
    xlow = min(x1, x2, x3, x4)
    avg = (x1 + x2 + x3 + x4 - xlow) / 3
    print(numberToGrade(avg))

    return False
```

## 步骤 6 编写主函数

主函数现在非常简单。只要 processLine 返回 True，我们就继续调用它。

```python
def main() :
    done = False
    while not done :
        done = processLine()
```

我们将所有函数放入一个 Python 文件中。有关完整程序，请参阅源代码中的 ch05/grades.py。

## 5.8 变量作用域

随着程序变大并包含更多变量，您可能会遇到无法访问程序其他部分定义的变量，或两个变量定义相互冲突的问题。为了解决这些问题，您需要熟悉变量作用域的概念。

变量的作用域是程序中可见的部分。

变量的作用域是您可以访问它的程序部分。例如，函数参数变量的作用域是整个函数。在以下代码段中，参数变量 sideLength 的作用域是整个 cubeVolume 函数，但不是 main 函数。

```python
def main() :
    print(cubeVolume(10))

def cubeVolume(sideLength) :
    return sideLength ** 3
```

在函数内定义的变量称为局部变量。当在块中定义局部变量时，它从该点开始直到定义它的函数结束都可用。例如，在以下代码段中，square 变量的作用域已高亮显示。

```python
def main() :
    sum = 0
    for i in range(11) :
        square = i * i
        sum = sum + square
    print(square, sum)
```

for 语句中的循环变量是局部变量。与任何局部变量一样，其作用域延伸至定义它的函数末尾：

```python
def main() :
    sum = 0
    for i in range(11) :
        square = i * i
        sum = sum + square
    print(i, sum)
```

以下是作用域问题的示例：

```python
def main() :
    sideLength = 10
    result = cubeVolume()
    print(result)

def cubeVolume() :
    return sideLength ** 3   # Error
main()
```

请注意变量 sideLength 的作用域。cubeVolume 函数尝试读取该变量，但无法做到——sideLength 的作用域不延伸到 main 函数之外。补救方法是将其作为参数传递，如在第 5.2 节中所做。

在程序中可以多次使用相同的变量名。请考虑以下示例中的 result 变量：

```python
def main() :
    result = square(3) + square(4)
    print(result)

def square(n) :
    result = n * n
    return result

main()
```

每个 result 变量都在单独的函数中定义，它们的作用域不重叠。

Python 还支持全局变量：在函数外部定义的变量。全局变量对在其之后定义的所有函数可见。但是，任何希望更新全局变量的函数都必须包含 global 声明，如下所示：

```python
balance = 10000   # A global variable

def withdraw(amount) :
    global balance   # This function intends to update the global balance variable
    if balance >= amount :
        balance = balance - amount
```

如果省略 global 声明，则 withdraw 函数内的 balance 变量被视为局部变量。

通常，全局变量不是个好主意。当多个函数更新全局变量时，结果可能难以预测。特别是在较大的程序中

![](img/750b92790cdabe8df976962ba8bc905d_276_0.png)

由多个程序员开发，每个函数的效果都必须清晰易懂。您应该在程序中避免使用全局变量。

对于以下自检问题，请考虑此示例程序。

```python
1 y = 8
2
3 def mystery() :
4     x = 4
5     x = mystery(x + 1)
6     print(s)
7
8 def mystery(x) :
9     s = 0
10    for i in range(x) :
11        s = i + 1
12        s = s + x
13    return s
```

- 30. 第 10 行使用的变量 i 的作用域包含哪些行？
- 31. 第 8 行定义的参数变量 x 的作用域包含哪些行？
- 32. 程序定义了两个同名的局部变量，它们的作用域不重叠。它们是什么？
- 33. 哪一行定义了全局变量？
- 34. 主函数中存在作用域错误。是什么，以及如何修复？

立即练习 现在您可以尝试章末的这些练习：R5.8、R5.9。

## 编程提示 5.6 避免使用全局变量

带有全局变量的程序难以维护和扩展，因为您不再能将每个函数视为仅接收参数并返回结果的“黑盒”。当函数修改全局变量时，理解函数调用的效果会变得更加困难。随着程序变大，这种困难会迅速增加。与其使用全局变量，不如使用函数参数变量和返回值来在程序的各个部分之间传递信息。

但是，全局常量没问题。您可以将它们放在 Python 源文件的顶部，并在文件中的任何函数中访问（但不修改）它们。不要使用 global 声明来访问常量。

## 已解示例 5.3 掷骰子

**（问题描述）** 计算机程序常用于模拟掷一个或多个骰子（参见第 4.9.2 节）。您的任务是编写一个图形程序，模拟掷五个骰子，并在图形窗口中绘制每个骰子的结果面。用户应能够反复掷五个骰子，直到选择退出程序。

### 步骤 1 进行逐步求精

从高层次来看，这个问题只涉及几个步骤。首先，创建并配置图形窗口。接下来，掷并绘制五个骰子。用户应能够反复掷骰子直到退出程序，因此我们会询问用户是否要再掷一次。现在我们有了这个问题的简单算法，各个任务将在求精过程的以下步骤中解决。

- 创建并配置图形窗口。
- 重复直到用户退出
  - 掷并绘制骰子。
  - 询问用户是否要再掷一次。

以下是实现此算法的主函数：

```python
DIE_SIZE = 60
def main():
    canvas = configureWindow(DIE_SIZE * 7)
    roll1Dice(canvas, DIE_SIZE)
    while rollAgain():
        roll1Dice(canvas, DIE_SIZE)
```

![](img/750b92790cdabe8df976962ba8bc905d_277_0.png)

### 步骤 2 创建并配置图形窗口

要创建图形程序，我们首先创建图形窗口并访问其画布。这可以在单独的函数 configureWindow 中完成。为了允许更灵活的程序，我们为窗口大小指定一个参数变量。

```python
def configureWindow(winSize):
```

在以前的图形程序中，我们必须使用 wait 方法来防止窗口关闭。对于此任务，不需要该方法，因为我们将在每次将骰子绘制到画布上时从用户处获取输入，从而防止窗口关闭。

以下函数创建并配置图形窗口并返回画布。

请注意使用 setBackground 方法为窗口设置绿色背景。

```python
## Create and configure the graphics window.
## @param winSize the vertical and horizontal size of the window
## @return the canvas used for drawing
##
def configureWindow(winSize):
    win = GraphicsWindow(winSize, winSize)
    canvas = win.canvas()
    canvas.setBackground(0, 128, 0)
    return canvas
```

### 步骤 3 提示用户再掷一次或退出

每次掷骰子后，我们都会询问用户是否要再掷一次或退出程序。这个简单的函数实现了该任务，如果应该再掷一次骰子则返回 True。

- 提示用户是否想要再掷一次或退出。
- @return 如果用户想要再掷一次，则返回 True





```python
# def rollAgain() :
    userInput = input("Press the Enter key to roll again or enter Q to quit: ")
    if userInput.upper() == "Q" :
        return False
    else : return True
```
```

### 步骤 4 掷骰子并绘制骰子。

我们如何掷五个骰子？在第 4.9.2 节中，你学习了如何使用随机数生成器来模拟这一过程。要掷五个骰子，请调用五次 `randint(1, 6)`。绘制模拟掷骰的结果需要多花点心思。我们需要确定如何在画布上定位每个骰子。一种快速的方法是根据骰子的大小来布置每个骰子，类似于在地板上铺瓷砖。

![](img/750b92790cdabe8df976962ba8bc905d_278_0.png)

`rollDice` 函数如下所示。我们需要在每次掷骰前清除画布，以移除上次掷骰的五个骰子，因此函数会调用清除画布方法。单个骰子的绘制由 `drawDie` 函数处理，我们将在下一步中设计该函数。

```python
# Simulates the rolling of 5 dice and draws the face of each die on a graphical
# canvas in two rows with 3 dice in the first row and 2 in the second row.
# @param canvas the graphical canvas on which to draw the dice
# @param size an integer indicating the dimensions of a single die
def rollDice(canvas, size) :
    # Clear the canvas of all objects.
    # Clear.clear()
    # Set the initial die offset from the upper-left corner of the canvas.
    xOffset = size
    yOffset = size
    # Roll and draw each of five dice.
    for die in range(5) :
        dieValue = randint(1, 6)
        drawDie(canvas, xOffset, yOffset, size, dieValue)
        if die == 2 :
            xOffset = size * 2
            yOffset = size * 3
        else :
            xOffset = xOffset + size * 2
```

### 步骤 5 绘制单个骰子。

我们如何在骰子面上布置点？可以将骰子面视为一个由五行五列组成的网格，并在网格上定位七个可能的点位置，如下所示：

![](img/750b92790cdabe8df976962ba8bc905d_278_1.png)

要绘制特定骰子值的面，我们需要在正确的位置绘制表示给定值的点。这项任务可以分为几个步骤：

- 如果 `dieValue` 是 1、3 或 5
  - 绘制中心点。
- 否则如果 `dieValue` 是 6
  - 绘制左列和右列中的中间点。
- 如果 `dieValue` 大于 2
  - 绘制左上角和右下角的点。
- 如果 `dieValue` 大于 4
  - 绘制左下角和右上角的点。

`drawDie` 函数实现了该算法：

```python
## Draws a single die on the canvas.
# @param canvas the canvas on which to draw the die
# @param x the x-coordinate for the upper-left corner of the die
# @param y the y-coordinate for the upper-left corner of the die
# @param size an integer indicating the dimensions of the die
# @param dieValue an integer indicating the number of dots on the die
#
def drawDie(canvas, x, y, size, dieValue) :
    # The size of the dot and positioning will be based on the size of the die.
    dotSize = size / 5
    rectSize = size / 2
    offset1 = dotSize // 2 * 4
    offset2 = dotSize // 2 * 7
    offset3 = dotSize // 2 * 9
```

![](img/750b92790cdabe8df976962ba8bc905d_279_0.png)

```python
# Draw the rectangle for the die.
canvas.setFill("white")
canvas.setOutline("black")
canvas.setLineWidth(2)
canvas.drawRect(x, y, size, size)
```

```python
# Set the color for the dots.
canvas.setColor("black")
canvas.setLineWidth(1)
```

```python
# Draw the center dot or middle row of dots, if needed.
if dieValue == 1 or dieValue == 3 or dieValue == 5 :
    canvas.drawOval(x + offset2, y + offset2, dotSize, dotSize)
elif dieValue == 6 :
    canvas.drawOval(x + offset1, y + offset2, dotSize, dotSize)
    canvas.drawOval(x + offset3, y + offset2, dotSize, dotSize)
```

```python
# Draw the upper-left and lower-right dots, if needed.
if dieValue > 2 :
    canvas.drawOval(x + offset1, y + offset1, dotSize, dotSize)
    canvas.drawOval(x + offset3, y + offset3, dotSize, dotSize)
```

```python
# Draw the lower-left and upper-right dots, if needed.
if dieValue > 4 :
    canvas.drawOval(x + offset1, y + offset3, dotSize, dotSize)
    canvas.drawOval(x + offset3, y + offset1, dotSize, dotSize)
```

将所有函数放在一个 Python 源文件中。有关完整程序，请参阅源代码中的 `ch05/roll1dice.py`。

## 5.1 个人计算机

![](img/750b92790cdabe8df976962ba8bc905d_280_0.png)

1971 年，英特尔公司工程师 Marcian E. "Ted" Hoff 正在为一家电子计算器制造商开发一款芯片。他意识到，开发一款通用芯片会更好，这款芯片可以根据输入的程序被编程来完成不同的工作。于是，微处理器诞生了。当时，其主要应用是在计算器、洗衣机等设备的控制器中。计算机行业花了数年时间才注意到一种新的中央处理器现已可用。爱好者是最早意识到这一点的人。1974 年，第一台电脑组装套件 Altair 8800 由 MITS Electronics 推出，售价约 350 美元。该套件包括微处理器、一块电路板、非常少量的内存、拨动开关和一排显示灯。购买者需要自行焊接和组装，然后通过拨动开关使用机器语言进行编程。它并不大受欢迎。第一个大热产品是 Apple II。它是一台真正的计算机，配有键盘、显示器和软盘驱动器存储。刚发布时，用户拥有一台价值 35,000 美元的机器，可以玩《太空入侵者》，运行原始的记账程序，或让用户使用 BASIC 进行编程。最初的 Apple II 甚至不支持小写字母，使其在文字处理方面毫无价值。突破出现在 1979 年，随之而来的是新的电子表格程序 VisiCalc，这是个人计算机及其亲属的新“杀手级应用”。VisiCalc 以行和列显示数据（参见图）。然后你可以修改一些数据，并实时观察其他数据如何变化。例如，你可以看到改变制造工厂中小部件的组合如何影响预计成本和利润。企业经理们争相购买 VisiCalc 以及运行它所需的计算机。对他们来说，计算机是一台电子表格机。更重要的是，它是一台个人计算机。经理们可以自由地进行他们想要的计算，而无需向数据中心提供的“高僧”们请求。自那时起，个人计算机就一直与我们同在，无数用户一直在摆弄他们的硬件和软件，有时创立了非常成功的公司，或为数百万用户创建了免费软件。这种随意摆弄的自由是个人计算机的重要组成部分。在个人设备上，你应该能够安装你想要安装的软件，以使你更高效或更有创造力，即使这不是大多数人使用的软件。你应该能够添加你选择的外围设备。在个人计算机的头三十年里，这种自由基本上未受挑战。我们现在正进入一个时代，智能手机、平板电脑和智能电视正在取代传统上由个人计算机承担的功能。虽然在手机里携带比 1990 年代最好的个人计算机更多的计算能力令人惊叹，但令人担忧的是，我们对其的控制程度有所下降。对于某些手机或平板电脑品牌，你只能安装制造商在“应用商店”上发布的应用程序。例如，Apple 不允许儿童在 iPad 上学习 Scratch 语言。你可能会认为，Apple 应该有兴趣鼓励下一代对编程充满热情，但他们有一项一般政策，即拒绝在“他们的设备”上提供可编程性，以挫败 Flash 或 Java 等竞争环境。当你选择用于打电话或看电影的设备时，值得问一下谁在控制。你是购买了一个可以随心所欲使用的个人设备，还是在将一流数据交由他人控制？

![](img/750b92790cdabe8df976962ba8bc905d_280_1.png)

在 Apple II 上运行的 VisiCalc 电子表格





## 5.9 递归函数（可选）

![](img/750b92790cdabe8df976962ba8bc905d_281_0.png)

打扫房子可以用递归来解决：先打扫一个房间，然后打扫剩下的房间。

递归函数是指调用自身的函数。这听起来起初可能不寻常，但实际上并不奇怪。假设你面临着打扫整栋房子的艰巨任务。你可能会对自己说：“我选一个房间打扫它，然后再打扫其他房间。”换句话说，清理任务会调用自身，但输入更简单。最终，所有房间都会被打扫干净。

在 Python 中，递归函数使用相同的原理。下面是一个典型示例。我们想要打印如下的三角形图案：

```
[]
[][]
[][][]
[][][][]
```

具体来说，我们的任务是提供一个函数 def printTriangle(sideLength) :

上面的三角形是通过调用 printTriangle(4) 打印的。要了解递归如何帮助，请考虑如何从边长为 3 的三角形得到边长为 4 的三角形。

```
[]
[][]
[][][]
[][][][]
```

打印边长为 3 的三角形。
打印一行包含四个 []。

> 递归计算通过使用相同问题在更简单输入下的解决方案来解决问题。

更一般地说，下面是任意边长的 Python 指令：

```
def printTriangle(sideLength) :
    printTriangle(sideLength - 1)
    print("[]" * sideLength)
```

这个想法只有一个问题。当边长为 1 时，我们不想调用 printTriangle(0)、printTriangle(-1) 等等。解决方法很简单：将其视为特殊情况，当 sideLength 小于 1 时不打印任何内容。

```
def printTriangle(sideLength) :
    if sideLength < 1 : return
    printTriangle(sideLength - 1)
    print("[]" * sideLength)
```

> 要使递归终止，必须为最简单的输入提供特殊情况。

再看一遍 printTriangle 函数，注意它多么完全合理。如果边长为 0，则不需要打印任何内容。下一部分同样合理。打印较小的三角形，不要去想为什么这有效。然后打印一行 []。显然，结果是所需大小的三角形。

这组俄罗斯套娃看起来与递归函数的调用模式相似。

![](img/750b92790cdabe8df976962ba8bc905d_282_0.png)

要确保递归成功，有两个关键要求：

- 每次递归调用都必须以某种方式简化任务。
- 必须有特殊情况来直接处理最简单的任务。

printTriangle 函数使用越来越小的边长再次调用自身。最终边长必须达到 0，函数停止调用自身。下面是打印边长为 4 的三角形时发生的情况。

- 调用 printTriangle(4) 调用 printTriangle(3)。
- 调用 printTriangle(3) 调用 printTriangle(2)。
- 调用 printTriangle(2) 调用 printTriangle(1)。
- 调用 printTriangle(1) 调用 printTriangle(0)。
- 调用 printTriangle(0) 返回，不执行任何操作。
- 调用 printTriangle(1) 打印 []。
- 调用 printTriangle(2) 打印 [][]。
- 调用 printTriangle(3) 打印 [][][]。
- 调用 printTriangle(4) 打印 [][][][]。

递归函数的调用模式看起来很复杂，而成功设计递归函数的关键是不要去想它。

打印三角形图形并不真正需要递归。你可以使用嵌套循环，如下所示：

```
def printTriangle(sideLength):
    for i in range(sideLength) :
        print("[]" * i)
```

然而，这个循环有点棘手。许多人发现递归解决方案更容易理解。下面提供了完整的 triangle.py 程序。

## ch05/triangle.py

```
##
#
# This program demonstrates how to print a triangle using recursion.
#
def main() :
    printTriangle(4)

# Prints a triangle with a given side length.
# @param sideLength an integer indicating the length of the bottom row
#
def printTriangle(sideLength) :
    if sideLength < 1 : return

    printTriangle(sideLength - 1)

    # Print the row at the bottom.
    print("[]" * sideLength)

# Start the program.
main()
```

## 自我检查

**35.** 考虑 `printTriangle` 函数的这个小修改：
```
def printTriangle(sideLength) :
    if sideLength < 1 : return
    print("[]" * sideLength)
    printTriangle(sideLength - 1)
```
`printTriangle(4)` 的结果是什么？

**36.** 考虑这个递归函数：
```
def mystery(n) :
    if n == 0 : return 0
    return n + mystery(n - 1)
```
mystery(4) 是多少？

**37.** 考虑这个递归函数：
```
def mystery(n) :
    if n == 0 : return 0
    return mystery(n // 2) + 1
```
mystery(20) 是多少？

**38.** 编写一个递归函数，在一行中打印 n 个方框形状 []。

**39.** 第 5.7 节中的 `intName` 函数接受小于 1,000 的参数。使用递归调用，将其范围扩展到 999,999。例如，输入 12,345 应该返回 'twelve thousand three hundred forty five'。

**实践** 现在你可以尝试本章末尾的这些练习：R5.14, P5.16, P5.18。

## 操作指南 5.2 递归思维

![](img/750b92790cdabe8df976962ba8bc905d_283_0.png)

以递归方式解决问题需要与使用循环编程解决问题不同的思维方式。事实上，如果你有点懒，或者假装有点懒，让别人为你完成大部分工作，这会有所帮助。如果你需要解决一个复杂问题，假装“其他人”会完成大部分繁重工作，并为所有更简单的输入解决问题。然后你只需要想出如何将更简单输入的解决方案转化为整个问题的解决方案。在这个操作指南中，我们说明了递归思维过程。

### 问题陈述

考虑第 4.2 节的问题，计算一个数字的各位数字之和。我们想要设计一个函数 `digitSum`，它计算整数 `n` 的各位数字之和。例如，`digitSum(1729) = 1 + 7 + 2 + 9 = 19`。

### 步骤 1 将输入分解为可以本身作为问题输入的部分。

在脑海中，专注于你想要解决的任务的特定输入或一组输入，并思考如何简化输入。寻找可以由同一任务解决的简化，并且其解决方案与原始任务相关。

在数字和问题中，首先考虑如何简化诸如 n = 1729 这样的输入。减去 1 有帮助吗？毕竟，digitSum(1729) = digitSum(1728) + 1。但是考虑 n = 1000。digitSum(1000) 和 digitSum(999) 之间似乎没有明显的关系。

一个更有希望的想法是删除最后一位数字，即计算 n // 10 = 172。172 的数字和与 1729 的数字和直接相关。

> 找到递归解决方案的关键是将输入简化为同一问题的更简单输入。

### 步骤 2 将更简单输入的解决方案组合成原始问题的解决方案。

在脑海中，考虑你在步骤 1 中发现的更简单输入的解决方案。不要担心这些解决方案是如何获得的。只需相信解决方案是现成的。对自己说：这些是更简单的输入，所以别人会为我解决问题。

在数字和任务的情况下，问自己如果你知道 digitSum(172)，如何获得 digitSum(1729)。你只需加上最后一位数字（9）就完成了。你如何得到最后一位数字？作为余数 n % 10。因此，digitSum(n) 的值可以表示为 digitSum(n // 10) + n % 10

不要担心 digitSum(n // 10) 是如何计算的。输入更小，因此它有效。

> 设计递归解决方案时，不要担心多层嵌套调用。只需专注于将问题减少到稍微简单的一个问题。

### 步骤 3 找到最简单输入的解决方案。

递归计算不断简化其输入。为了确保递归停止，你必须单独处理最简单的输入。为它们想出特殊解决方案。这通常非常容易。

查看 digitSum 问题的最简单输入：

- 一位数
- 0

一位数是其自身的数字和，因此你可以在 n < 10 时停止递归，并在这种情况下返回 n。或者，你可以更懒一点。如果 n 是一位数，那么 digitSum(n // 10) + n % 10 等于 digitSum(0) + n。你可以简单地在 n 为零时终止递归。

### 步骤 4 通过组合简单情况和归约步骤来实现解决方案。

现在你准备好实现解决方案了。为你在步骤 2 中发现的简单输入创建单独的情况。如果输入不是最简单的情况之一，则实现你在步骤 2 中发现的逻辑。

完整的 digitSum 函数如下所示，作为测试程序的一部分提供。

```
ch05/digits.py
##
# This program illustrates the recursive digitSum function.
#
def main():
    print("Digit sum:", digitSum(1729))
    print("Expected: 19")

print("Digit sum:", digitSum(1000))
print("Expected: 1")
```





```
10 print("Digit sum:", digitSum(9))
11 print("Expected: 9")
12 print("Digit sum:", digitSum(0))
13 print("Expected: 0")
14 
15 # Computes the sum of the digits of a number.
16 # param n an integer > 0
17 # return the sum of the digits of n
18 #
19 def digitSum(n) :
20     if n == 0 : return 0 # Special case for terminating the recursion
21     return digitSum(n // 10) + n % 10 # General case
22 
23 # Start the program.
24 main()
```

## 章节摘要

### 理解函数、参数和返回值的概念。

- 函数是一组有名称的指令序列。
- 调用函数时提供参数。
- 返回值是函数计算的结果。

![](img/750b92790cdabe8df976962ba8bc905d_285_0.png)

### 能够实现函数。

- 定义函数时，你需要为函数提供一个名称，并为每个参数提供一个变量。
- 函数注释解释函数的目的、参数变量和返回值的含义，以及任何特殊要求。

![](img/750b92790cdabe8df976962ba8bc905d_285_1.png)

### 描述参数传递的过程。

- 参数变量保存函数调用中提供的参数。

![](img/750b92790cdabe8df976962ba8bc905d_285_2.png)

### 描述从函数返回值的过程。

- return 语句终止函数调用并产生函数结果。
- 将可重用的计算转化为函数。

![](img/750b92790cdabe8df976962ba8bc905d_285_3.png)

### 设计和实现没有返回值的函数。

- 某些函数可能不返回值，但可以产生输出。

![](img/750b92790cdabe8df976962ba8bc905d_285_4.png)

### 开发可用于多个问题的可重用函数。

- 通过定义函数来消除重复的代码或伪代码。
- 设计你的函数以使其可重用。为函数重用时可能变化的值提供参数变量。

### 应用逐步求精的设计原则。

![](img/750b92790cdabe8df976962ba8bc905d_286_0.png)

- 使用逐步求精的过程将复杂任务分解为更简单的任务。
- 当你发现需要一个函数时，编写参数变量和返回值的描述。
- 一个函数可能需要更简单的函数来完成其工作。

### 确定程序中变量的作用域。

- 变量的作用域是程序中可见的部分。

![](img/750b92790cdabe8df976962ba8bc905d_286_1.png)

### 理解递归函数调用并实现简单的递归函数。

![](img/750b92790cdabe8df976962ba8bc905d_286_2.png)

- 递归计算通过使用相同问题在更简单输入下的解决方案来解决问题。
- 为了使递归终止，必须为最简单的输入提供特殊情况。
- 找到递归解决方案的关键是将输入减少为同一问题的更简单输入。
- 设计递归解决方案时，不必担心多层嵌套调用。只需专注于将问题减少为稍微简单的问题。

## 复习问题

- R5.1 从 main 的第一行开始，第 5.2 节中 cubes.py 程序的行按什么顺序执行？

- R5.2 为下面描述的任务编写带注释的函数头。

- a. 计算两个整数中的较大值
- b. 计算三个浮点数中的最小值
- c. 检查一个整数是否为质数，如果是则返回 True，否则返回 False
- d. 检查一个字符串是否包含在另一个字符串中
- e. 计算给定初始余额、年利率和计息年数的账户余额
- f. 打印给定初始余额和年利率在给定年数内的账户余额
- g. 打印给定月份和年份的日历
- h. 计算给定日期、月份和年份的星期几（例如 "Monday" 这样的字符串）
- i. 生成 1 到 n 之间的随机整数

### R5.3 判断正误？

- a. 一个函数恰好有一个 return 语句。
- b. 一个函数至少有一个 return 语句。
- c. 一个函数最多有一个返回值。
- d. 不返回值的函数永远没有 return 语句。
- e. 执行 return 语句时，函数立即退出。
- f. 不返回值的函数必须打印结果。
- g. 没有参数变量的函数总是返回相同的值。

### R5.4 考虑以下函数：

```
def f(x) :
    return g(x) + math.sqrt(h(x))

def g(x) :
    return 4 * h(x)

def h(x) :
    return x * x + k(x) - 1

def k(x) :
    return 2 * (x + 1)
```

在不实际编译和运行程序的情况下，确定以下函数调用的结果。

- a. x1 = f(2)
- b. x2 = g(h(2))
- c. x3 = k(g(2) + h(2))
- d. x4 = f(0) + f(1) + f(2)
- e. x5 = f(-1) + g(-1) + h(-1) + k(-1)

### R5.5 参数和返回值有什么区别？一个函数调用可以有多少个参数？多少个返回值？

### R5.6 设计一个函数，将浮点数打印为货币值（带 $ 符号和两位小数）。

- a. 说明程序 ch02/volume2.py 和 ch04/investment.py 应如何更改以使用你的函数。
- b. 如果程序应显示不同的货币（例如欧元），需要做什么更改？

### 业务 R5.7 编写一个函数的伪代码，该函数将带有字母的电话号码（例如 1-800-FLOWERS）转换为实际电话号码。使用电话键盘上的标准字母。

![](img/750b92790cdabe8df976962ba8bc905d_287_0.png)

### R5.8 对于以下程序中的每个变量，指明其作用域。然后在不实际运行程序的情况下确定程序打印的内容。

```
1 a = 0
2 b = 5
3
4 def main() :
5     global a, b
6     i = 10
7     b = g(i)
8     print(a + b + i)
9
10 def f(i) :
11     n = 0
12     while n * n <= i :
13         n = n + 1
14     return n - 1
15
16 def g(a) :
17     b = 0
18     for i in range(a) :
19         i = f(i)
20     b = b + i
```

### R5.9 我们在 Python 中见过三种变量：全局变量、参数变量和局部变量。根据这些类别对练习 R5.8 中的变量进行分类。

### R5.10 使用逐步求精的过程描述制作炒蛋的过程。讨论如果在冰箱里找不到鸡蛋你会怎么做。

### R5.11 对 intName 函数进行以下参数的演练：

- a. 5
- b. 12
- c. 21
- d. 301
- e. 324
- f. 0
- g. -2

### R5.12 考虑以下函数：

```
def f(a) :
    if a < 0 : return -1
    n = a
    while n > 0 :
        if n % 2 == 0 : # n is even
            n = n / 2
        elif n == 1 :
            return 1
        else :
            n = 3 * n + 1
    return 0
```

对 f(-1)、f(0)、f(1)、f(2)、f(10) 和 f(100) 的计算进行跟踪。

### R5.13 考虑以下旨在交换两个整数值的函数：

```python
def main() :
    x = 3
    y = 4
    falseSwap(x, y)
    print(x, y)

def falseSwap(a, b) :
    temp = a
    a = b
    b = temp
```

falseSwap 函数为什么不交换 x 和 y 的内容？

### R5.14 为打印给定字符串的所有子字符串的递归函数提供伪代码。例如，字符串 "rum" 的子字符串为 "rum"、"ru"、"um"、"r"、"u"、"m" 和空字符串。你可以假设字符串中的所有字母都不同。

### R5.15 为对字符串中所有字母进行排序的递归函数提供伪代码。例如，字符串 "goodbye" 将被排序为 "bdegooy"。

## 编程练习

### P5.1 编写以下函数并提供一个程序来测试它们。

- a. def smallest(x, y, z)（返回参数中的最小值）
- b. def average(x, y, z)（返回参数的平均值）

### P5.2 编写以下函数并提供一个程序来测试它们。

- a. def allTheSame(x, y, z)（如果所有参数都相同则返回 true）
- b. def allDifferent(x, y, z)（如果所有参数都不同则返回 true）
- c. def sorted(x, y, z)（如果参数已排序，最小的在前面，则返回 true）

### P5.3 编写以下函数。

- a. def firstDigit(n)（返回参数的第一个数字）
- b. def lastDigit(n)（返回参数的最后一个数字）
- c. def digits(n)（返回参数的数字个数）

例如，firstDigit(1729) 是 1，lastDigit(1729) 是 9，digits(1729) 是 4。提供一个测试你的函数的程序。

### P5.4 编写一个函数

def middle(string)

该函数返回一个字符串，如果字符串长度为奇数，则包含字符串中的中间字符；如果长度为偶数，则包含两个中间字符。例如，middle("middle") 返回 "dd"。

### P5.5 编写一个函数

def repeat(string, n, delim)

该函数返回字符串 string 重复 n 次，由字符串 delim 分隔。例如，repeat("ho", 3, ", ") 返回 "ho, ho, ho"。





## P5.6 编写一个函数

```
def countVowels(string):
```

该函数返回字符串 string 中所有元音字母的数量。元音字母包括 a、e、i、o、u 及其大写形式。

## P5.7 编写一个函数

```
def countWords(string):
```

该函数返回字符串 string 中所有单词的数量。单词由空格分隔。

例如，countWords("Mary had a little lamb") 应返回 5。

## P5.8 这是一个众所周知的现象：大多数人都能轻松阅读那些单词中两个字符被互换的文本，前提是每个单词的首尾字母不变。例如，

> 我不在乎一个只会把一个单词拼一种方式的男人。（马克·吐温）

编写一个函数 scramble(word)，它构造给定单词的乱序版本，随机互换除首尾以外的两个字符。然后编写一个程序，读取单词并打印乱序后的单词。

## P5.9 编写函数

```
def sphereVolume(r):
def sphereSurface(r):
def cylinderVolume(r, h):
def cylinderSurface(r, h):
def coneVolume(r, h):
def coneSurface(r, h):
```

这些函数用于计算半径为 r 的球的体积和表面积、底面半径为 r 且高为 h 的圆柱的体积和表面积、以及底面半径为 r 且高为 h 的圆锥的体积和表面积。然后编写一个程序，提示用户输入 r 和 h 的值，调用这六个函数，并打印结果。

## P5.10 编写一个函数

```
def readFloat(prompt):
```

该函数显示提示字符串，后跟一个空格，读取一个浮点数并返回它。典型用法如下：

```
salary = readFloat("Please enter your salary:")
percentageRaise = readFloat("What percentage raise would you like?")
```

## P5.11 改进 intName 函数，使其能正确处理小于 1,000,000,000 的值。

## P5.12 改进 intName 函数，使其能正确处理负值和零。注意：确保改进后的函数不会将 20 打印为 "twenty zero"。

## P5.13 对于某些值（例如 20），intName 函数返回一个带有前导空格的字符串（"twenty"）。修复这个缺陷，并确保仅在必要时插入空格。提示：有两种方法可以实现这一点。要么确保从不插入前导空格，要么在返回结果之前删除前导空格。

## P5.14 编写一个函数 getTimeName(hours, minutes)，它返回时间点的英文名称，例如 "ten minutes past two"、"half past three"、"a quarter to four" 或 "five o'clock"。假设 hours 在 1 到 12 之间。

## P5.15 编写一个递归函数

```
def reverse(string):
```

该函数计算字符串的逆序。例如，reverse("Flow") 应返回 "wolF"。提示：先逆序从第二个字符开始的子串，然后将第一个字符添加到末尾。例如，要逆序 "Flow"，先将 "low" 逆序为 "wol"，然后在末尾添加 "F"。

## P5.16 编写一个递归函数

```
def isPalindrome(string):
```

如果字符串是回文（即正反拼写相同的单词），则该函数返回 True。回文示例包括 "deed"、"rotor" 或 "aibohphobia"。提示：如果首尾字母匹配且其余部分也是回文，则该单词是回文。

## P5.17 使用递归实现函数 find(string, match)，用于测试 match 是否包含在 string 中：

```
b = find("Mississippi", "sip") # Sets b to true
```

提示：如果 string 以 match 开头，则任务完成。否则，考虑删除第一个字符后得到的字符串。

## P5.18 使用递归确定整数 n 的位数。提示：如果 n < 10，则它有一位数。否则，它比 n / 10 多一位数。

## P5.19 使用递归计算 a^n，其中 n 是正整数。提示：如果 n 是 1，则 a^n = a。如果 n 是偶数，则 a^n = (a^(n/2))^2。否则，a^n = a × a^(n-1)。

## P5.20 闰年。编写一个函数

```
def isLeapYear(year):
```

该函数用于测试一年是否为闰年，即有 366 天的年份。练习 P3.27 描述了如何测试一年是否为闰年。在本练习中，使用多个 if 语句和 return 语句，一旦知道结果就立即返回。

![](img/750b92790cdabe8df976962ba8bc905d_291_0.png)

## P5.21 在练习 P3.28 中，你被要求编写一个程序，将数字转换为其罗马数字表示。

当时，你还不知道如何消除重复代码，因此生成的程序相当长。通过实现并使用以下函数来重写该程序：

```
def romanDigit(n, one, five, ten):
```

该函数使用为 one、five 和 ten 值指定的字符串来转换一个数字。你可以按如下方式调用该函数：

```
romanOnes = romanDigit(n % 10, "I", "V", "X")
n = n / 10
romanTens = romanDigit(n % 10, "X", "L", "C")
...
```

![](img/750b92790cdabe8df976962ba8bc905d_291_1.png)

## Business P5.22 编写一个函数，计算银行账户在给定初始余额和利率下，经过给定年数后的余额。假设利息按年复利计算。

## Business P5.23

编写一个程序，打印获取咖啡的说明，在需要做决定时向用户请求输入。将每个任务分解为一个函数，例如：

```
def brewCoffee():
    print("Add water to the coffee maker.")
    print("Put a filter in the coffee maker.")
    grindCoffee()
    print("Put the coffee in the filter.")
    ...
```

## Business P5.24

编写一个程序，打印支票。向程序用户询问员工姓名、时薪和工作小时数。如果工作小时数超过 40，则员工获得“time and a half”，即超过 40 小时的部分按时薪的 150% 计算。你的支票应类似于下图中的支票。为付款人和银行使用虚构的名称。务必使用逐步求精，并将解决方案分解为多个函数。使用 intName 函数打印支票的美元金额。

![](img/750b92790cdabe8df976962ba8bc905d_292_0.png)

## Business P5.25

邮政条形码。为了更快地分类信件，美国邮政鼓励寄送大量邮件的公司使用表示邮政编码的条形码（参见图 6）。

五位数邮政编码的编码方案如图 7 所示。每侧都有全高框架条。五个编码数字后面跟着一个校验位，计算方法如下：将所有数字相加，并选择校验位使总和成为 10 的倍数。例如，邮政编码 95014 的总和为 19，因此校验位为 1，使总和等于 20。

![](img/750b92790cdabe8df976962ba8bc905d_292_1.png)

### 图 6 邮政条形码

![](img/750b92790cdabe8df976962ba8bc905d_292_2.png)

### 图 7 五位数条形码的编码

邮政编码的每个数字以及校验位均根据下表编码，其中 0 表示半条，1 表示全条：

| 数字 | 条 1 (权重 7) | 条 2 (权重 4) | 条 3 (权重 2) | 条 4 (权重 1) | 条 5 (权重 0) |
|---|---|---|---|---|---|
| 1 | 0 | 0 | 0 | 1 | 1 |
| 2 | 0 | 0 | 1 | 0 | 1 |
| 3 | 0 | 0 | 1 | 1 | 0 |
| 4 | 0 | 1 | 0 | 0 | 1 |
| 5 | 0 | 1 | 0 | 1 | 0 |
| 6 | 0 | 1 | 1 | 0 | 0 |
| 7 | 1 | 0 | 0 | 0 | 1 |
| 8 | 1 | 0 | 0 | 1 | 0 |
| 9 | 1 | 0 | 1 | 0 | 0 |
| 0 | 1 | 1 | 0 | 0 | 0 |

可以使用列权重 7、4、2、1、0 从条形码轻松计算出数字。例如，01100 等于 0 × 7 + 1 × 4 + 1 × 2 + 0 × 1 + 0 × 0 = 6。唯一的例外是 0，根据权重公式它将产生 11。

编写一个程序，提示用户输入邮政编码并打印条形码。用 : 表示半条，| 表示全条。例如，95014 变为

```
||:|:::|:|:||::::::|:|:|:::::||
```

提供以下函数：

```
def printDigit(d):
def printBarCode(zipCode):
```

## Business P5.26 编写一个程序，读取条形码（: 表示半条，| 表示全条），并打印其表示的邮政编码。如果条形码不正确，打印错误消息。

## Business P5.27 编写一个程序，将罗马数字（例如 MCMLXXVIII）转换为其十进制数字表示。提示：首先编写一个函数，返回每个字母的数值。然后使用以下算法：

```
total = 0
While the roman number string is not empty
If value(first character) is at least value(second character), or the string has length 1
Add value(first character) to total.
Remove the character.
Else
Add the difference, value(second character) - value(first character), to total.
Remove both characters.
```



## 商业 P5.28

非政府组织需要一个程序来计算贫困家庭的财务援助金额。计算公式如下：

- 如果年度家庭收入在 $30,000 到 $40,000 之间且家庭至少有三个孩子，则每个孩子的金额为 $1,000。
- 如果年度家庭收入在 $20,000 到 $30,000 之间且家庭至少有两个孩子，则每个孩子的金额为 $1,500。
- 如果年度家庭收入低于 $20,000，则每个孩子的金额为 $2,000。

为该计算实现一个函数。编写一个程序，询问每个申请人的家庭收入和子女数量，打印函数返回的金额。使用 -1 作为输入的哨兵值。

## 商业 P5.29

在社交网络服务中，一个用户有朋友，朋友还有其他朋友，以此类推。我们想知道，通过遵循给定数量的友谊关系，从一个人可以到达多少人。这个数字被称为“分离度”：朋友为一，朋友的朋友为二，以此类推。因为我们没有实际社交网络的数据，因此将简单地使用每个用户的平均朋友数。

![](img/750b92790cdabe8df976962ba8bc905d_294_0.png)

```
def reachablePeople(degree, averageFriendsPerUser):
```

在程序中使用该函数，提示用户输入所需的分离度和平均值，然后打印可到达的人数。这个数字应包括原始用户。

## 商业 P5.30

当我们的大部分信息都存储在线上时，拥有一个安全的密码是非常重要的做法。编写一个程序来验证新密码，遵循以下规则：

- 密码长度必须至少为 8 个字符。
- 密码必须至少包含一个大写字母和一个小写字母。
- 密码必须至少包含一个数字。

编写一个程序，要求输入密码，然后再次要求确认。如果密码不匹配或未满足规则，则再次提示。您的程序应包含一个检查密码是否有效的函数。

## 科学 P5.31

您正在为控制面板设计一个元素，用于显示 0 到 100 之间的温度值。该元素的颜色应从蓝色（温度为 0 时）连续变化到红色（温度为 100 时）。编写一个函数 colorForValue(temperature)，返回给定温度的颜色值。颜色编码为红/绿/蓝值，每个值介于 0 到 255 之间。将三种颜色组合成一个单一整数，使用公式

```
color = 65536 × red + 256 × green + blue
```

每种中间颜色都应完全饱和；也就是说，它应该位于颜色立方体的外部，沿着从蓝色经过青色、绿色和黄色到红色的路径。

![](img/750b92790cdabe8df976962ba8bc905d_295_0.png)

您需要知道如何在值之间进行 *插值*。一般来说，如果输出 y 应该随着输入 x 从 a 变化到 b 而从 c 变化到 d，则 y 的计算如下：

```
z = (x - a) / (b - a)
y = c(1 - z) + dz
```

如果温度在 0 到 25 度之间，则在蓝色和青色之间进行插值，它们的 (红, 绿, 蓝) 分量分别为 (0, 0, 255) 和 (0, 255, 255)。对于 25 到 50 之间的温度值，在 (0, 255, 255) 和 (0, 255, 0) 之间进行插值，后者代表绿色。对剩余两条路径段也做同样的处理。

您需要分别对每种颜色进行插值，然后将插值后的颜色组合成一个单一整数。

请务必使用适当的辅助函数来解决您的任务。

## 科学 P5.32

在电影院中，观众看到屏幕上图像的角度 \(\theta\) 取决于观众与屏幕之间的距离 x。对于下图所示尺寸的电影院，编写一个函数来计算给定距离的角度。

![](img/750b92790cdabe8df976962ba8bc905d_295_1.png)

接下来，提供一个更通用的函数，适用于任意尺寸的电影院。

## 科学 P5.33

厚度为 d、表面曲率半径为 R1 和 R2 的透镜的有效焦距 f 由以下公式给出

```
\frac{1}{f} = (n - 1) \left[ \frac{1}{R_1} - \frac{1}{R_2} + \frac{(n - 1)d}{n R_1 R_2} \right]
```

其中 n 是透镜介质的折射率。编写一个函数，用其他参数计算 f。

![](img/750b92790cdabe8df976962ba8bc905d_295_2.png)

## 科学 P5.34

实验室容器呈圆锥台形状：

![](img/750b92790cdabe8df976962ba8bc905d_296_0.png)

编写函数来计算体积和表面积，使用以下公式：

\( V = \frac{1}{3}\pi h(R_1^2 + R_2^2 + R_1 R_2) \)

\( S = \pi(R_1 + R_2)\sqrt{(R_2 - R_1)^2 + b^2} + \pi R_1^2 \)

## 科学 P5.35

像照片中的电线一样，电线是一种由绝缘材料覆盖的圆柱形导体。一段电线的电阻由以下公式给出

![](img/750b92790cdabe8df976962ba8bc905d_296_1.png)

\( R = \frac{\rho L}{A} = \frac{4\rho L}{\pi d^2} \)

其中 \(\rho\) 是导体的电阻率，\(L\)、\(A\) 和 \(d\) 分别是电线的长度、横截面积和直径。铜的电阻率为 \(1.678 \times 10^{-8} \Omega \cdot m\)。电线直径 \(d\) 通常由美国线规（AWG）指定，这是一个整数 \(n\)。AWG \(n\) 电线的直径由以下公式给出

\( d = 0.127 \times 2^{\frac{36-n}{39}} \text{ mm} \)

编写一个函数 def diameter(wireGauge)，接受线规并返回相应的电线直径。编写另一个函数 def copperWireResistance(length, wireGauge)，接受一段铜线的长度和线规，并返回该电线的电阻。铝的电阻率为 \(2.82 \times 10^{-8} \Omega \cdot m\)。编写第三个函数 def aluminumWireResistance(length, wireGauge)，接受一段铝线的长度和线规，并返回该电线的电阻。编写一个程序来测试这些函数。

## 科学 P5.36

汽车受到的阻力由以下公式给出

\( F_D = \frac{1}{2} \rho v^2 A C_D \)

其中 \(\rho\) 是空气密度（1.23 kg/m\(^3\)），\(v\) 是以 m/s 为单位的速度，\(A\) 是汽车的投影面积（2.5 m\(^2\)），\(C_D\) 是阻力系数（0.2）。
克服这种阻力所需的功率（瓦特）为 \(P = F_D v\)，所需的等效马力为 Hp = P/746。编写一个程序，接受汽车的速度，并计算克服由此产生的阻力所需的瓦特和马力功率。注意：1 mph = 0.447 m/s。

## 自检问题答案

- 1. 参数为 3.14159 和 2。返回值为 3.14。
- 2. round(4.50, 0) = 5
- 3. 3.0
- 4. 函数的用户可以将其视为黑盒。
- 5. 27
- 6. 8 x 8 x 8 = 512
- 7. volume = sideLength * sideLength * sideLength
     return volume
- 8. def squareArea(sideLength):
        area = sideLength ** 2
        return area
- 9. (2 + 3) / (3 - 2) = 5
- 10. 当调用 mystery 函数时，x 被设置为 5，y 被设置为 7，z 变为 12.0。然后 z 被更改为 6.0，该值被返回并打印。
- 11. 当调用 mystery 函数时，x 被设置为 5。然后 y 被设置为 25，该值被返回并打印。
- 12. 当调用 mystery 函数时，n 被设置为 5。然后 n 被递增两次，将其设置为 7。该值被返回并打印。
- 13. 它的行为相同：如果 sideLength 为 0，它会直接返回 0，而不是计算 0 x 0 x 0。
- 14. 如果 n 是偶数，则返回 True；如果 n 是奇数，则返回 False。
- 15. def mystery(n):
        return n % 2 == 0
- 16. boxString("Hello")
    boxString("World")
- 17. boxString 函数不返回有用值。因此，您不应该在 print 函数的调用中使用它。（特殊值 None 会在函数生成的输出之外被打印。）
- 18. def shout(message):
        print(message + "!!!")
- 19. def boxString(contents):
        n = len(contents)
        print("*" * (n + 4))
        print("* " + contents + " *")
        print("*" * (n + 4))
- 20. totalPennies = getPennies(total)
    taxPennies = getPennies(total * taxRate)
    该函数定义如下
    ##
    # @param amount 以美元和美分表示的金额
    # @return 该金额中的便士数量
    ##
    def getPennies(amount):
        return round(100 * amount) % 100
- 21. if isEven(page) . . .
    该函数定义如下：
    def isEven(n):
        return n % 2 == 0
- 22. 添加参数变量，以便可以将初始余额和利率传递给函数：
    def balance(initialBalance, rate, years):
        return (initialBalance *
                (1 + rate / 100) ** years)
- 23. spaces = countSpaces(userInput)
    该函数定义如下：
    ##
    # @param string 任意字符串
    # @return 字符串中的空格数量
    ##
    def countSpaces(string):
        count = 0
        for char in string:
            if char == " ":
                count = count + 1
        return count





24. 将空格替换为任何字符非常简单。

```
##
# @param string any string
# @param ch a character whose occurrences
# should be counted
# @return the number of times that ch occurs
# in string
def countSpaces(string, ch) :
    count = 0
    for char in string :
        if char == ch :
            count = count + 1
    return count
```

如果你想统计其他字符，这很有用。例如，count(input, " ") 统计输入中的逗号。

25. 将第 18 行改为

```
name = (name + digitName(part // 100) + "hundred")
```

在第 16 行，添加语句

```
if part >= 1000 :
    name = digitName(part // 1000) + "thousand"
    part = part % 1000
```

在第 10 行，将注释中的 1000 改为 10000。

26. 对于“十几”的情况，我们已经将最后一位数字作为名称的一部分了。

27. 没有任何内容被打印。处理这种情况的一种方法是在第 14 行之前添加以下语句。

```
if number == 0 : return "zero"
```

28. 下面是大致的跟踪：

| 部分 | 名称 |
| :--- | :--- |
| 72 | "seventy-" |
| 2 | "seventy two" |

注意，字符串以空格开头。练习 P5.13 要求你消除它。

29. 这是一种可能的解决方案。将打印表格任务拆分为打印表头和打印表体。打印表头任务调用打印分隔符，打印表头单元格，然后再次调用打印分隔符。打印表体任务反复调用打印行，然后调用打印分隔符。

30. 第 10–12 行。

31. 第 8–13 行。

32. 第 4 行和第 8 行定义的变量 x。

33. 第 1 行。

34. main 函数访问 mystery 函数的局部变量 s。假设 main 函数打算在函数返回前打印 s 的最后一个值，那么它只需打印存储在其局部变量 x 中的返回值即可。

35. [ ] [ ] [ ] [ ] [ ] [ ] [ ] [ ]

36. 4 + 3 + 2 + 1 + 0 = 10

37. mystery(10) + 1 = mystery(5) + 2 = mystery(2) + 3 = mystery(1) + 4 + mystery(0) + 5 = 5

38. 思路是先打印一个 []，然后打印 n–1 个这样的 []。

```
def printBoxes(n) :
    if n == 0 : return
    print("[]", end="")
    printBoxes(n - 1)
```

39. 只需在函数开头添加以下内容：

```
if part >= 1000 :
    return (intName(part // 1000) + " thousand "
    + intName(part % 1000))
```

# 第 6 章 列表

![](img/750b92790cdabe8df976962ba8bc905d_300_0.png)

### 章节目标

- 使用列表收集元素
- 使用 for 循环遍历列表
- 学习处理列表的常见算法
- 将列表与函数一起使用
- 处理数据表

### 章节内容

- 6.1 列表的基本属性 278
- 语法 6.1：列表 279
- 常见错误 6.1：越界错误 282
- 专题 6.1：反向下标 282
- 编程提示 6.1：使用列表存储相关项序列 283
- 计算机与社会 6.1：计算机病毒 283
- 6.2 列表操作 284
- 专题 6.2：切片 290
- 6.3 常见列表算法 290
- 6.4 将列表与函数一起使用 297
- 专题 6.3：值传递和引用传递 300
- 专题 6.4：元组 301
- 专题 6.5：参数数量可变的函数 301
- 专题 6.6：元组赋值 302
- 专题 6.7：使用元组返回多个值 302
- 6.5 问题求解：调整算法 303
- 操作指南 6.1：使用列表 304
- 示例 6.1：掷骰子 306
- 6.6 问题求解：通过操作实物发现算法 310
- 6.7 表格 314
- 示例 6.2：世界人口表 319
- 专题 6.8：行长度可变的表格 321
- 示例 6.3：绘制正多边形 322

![](img/750b92790cdabe8df976962ba8bc905d_301_0.png)

在许多程序中，你需要收集大量的值。在 Python 中，你使用列表结构来实现此目的。列表是一个容器，用于存储按线性或顺序排列的一组元素。列表可以在添加新项目时自动增长到任何所需的大小，并在移除项目时收缩。在本章中，你将学习列表以及几种处理列表的常见算法。

## 6.1 列表的基本属性

我们在本章开头介绍第 1 种数据类型。列表是 Python 中收集多个值的基本机制。在以下各节中，你将学习如何创建列表以及如何访问列表元素。

### 6.1.1 创建列表

假设你编写一个程序，读取一系列值并打印出该序列，标记出最大值，如下所示：

```
32
54
67.5
29
35
80
115 <= largest value
44.5
100
65
```

在看到所有值之前，你不知道应该将哪个值标记为最大值。毕竟，最后一个值可能是最大值。因此，程序必须先存储所有值，然后才能打印它们。

你能否简单地将每个值存储在单独的变量中？如果你知道有十个值，那么你可以将值存储在十个变量 value1、value2、value3、...、value10 中。然而，这样一系列变量不太实用。你需要为每个变量写十次相当多的代码。在 Python 中，列表是存储一系列值的更好选择。

> 列表是一个存储一系列值的容器。

这里我们创建一个列表，并指定要存储在新列表中的初始值（参见图 1）：

```
values = [32, 54, 67.5, 29, 35, 80, 115, 44.5, 100, 65]
```

方括号表示我们正在创建列表。项目按提供的顺序存储。你会希望将列表存储在变量中，以便以后可以访问它。

![](img/750b92790cdabe8df976962ba8bc905d_302_0.png)

### 图 1 大小为 10 的列表

### 6.1.2 访问列表元素

> 列表中的每个单独元素都通过整数索引来访问，使用表示法 list[i]。

列表是一系列元素，每个元素都有一个整数位置或索引。要访问列表元素，你指定要使用的索引。这是通过下标运算符（[]）完成的，方式与访问字符串中的单个字符相同。例如，

```
print(values[5]) # Prints the element at index 5
```

这并非巧合。列表和字符串都是序列，[] 运算符可用于访问任何序列中的元素。

列表和字符串之间有两个区别。列表可以存储任何类型的值，而字符串是字符序列。此外，字符串是不可变的——你不能更改序列中的字符。但列表是可变的。你可以用另一个元素替换一个列表元素，如下所示：

```
values[5] = 87
```

现在索引 5 处的元素被填充为 87（参见图 1）。

### 语法 6.1 列表

| 语法 | |
|---|---|
| 要创建列表： | `[value1, value2, ... ]` |
| 要访问元素： | `listReference[index]` |

**列表变量名**
- `moreValues = []` 创建一个空列表
- `values = [32, 54, 67, 29, 35, 80, 115]` 创建一个带初始值的列表

**使用方括号访问元素。**
- `values[1] = 0`
- `element = values[i]`

就像通过邮箱号识别邮箱一样，列表元素通过索引来识别。

![](img/750b92790cdabe8df976962ba8bc905d_303_0.png)

如果你仔细观察图 1，你会发现当我们更改 values[5] 时，第六个元素被修改了。与字符串一样，列表索引从 0 开始。也就是说，values 列表的合法元素为

- values[0] ，第一个元素
- values[1] ，第二个元素
- values[2] ，第三个元素
- values[3] ，第四个元素
- values[4] ，第五个元素
- ...
- values[9] ，第十个元素

在此列表中，索引可以是 0 到 9 之间的任何整数。

> 列表索引必须至少为零且小于列表中的元素数量。

你必须小心确保索引保持在有效范围内。尝试访问列表中不存在的元素是一个严重错误。例如，如果 values 有十个元素，则不允许访问 values[20]。尝试访问索引不在有效索引范围内的元素称为越界错误或边界错误。当运行时发生越界错误时，会导致运行时异常。

> 越界错误（如果提供了无效的列表索引）可能导致程序终止。

下面是一个非常常见的边界错误：
values[10] = number

在有十个元素的列表中没有 values[10] – 索引范围可以是 0 到 9。为了避免越界错误，你需要知道列表中有多少个元素。你可以使用 len 函数来获取列表的长度，即元素的数量：

```
numElements = len(values)
```

以下代码确保只有当索引变量 i 在合法范围内时才访问列表：

```
if 0 <= i and i < len(values) :
    values[i] = number
```

请注意，方括号有两种不同的用法。当方括号紧跟在变量名后面时，它们被视为下标运算符，如
values[4]

当方括号不紧跟在变量名后面时，它们创建一个列表。例如，
values = [4]

将 values 设置为列表 [4]；即，包含单个元素 4 的列表。

### 6.1.3 遍历列表

访问列表所有元素有两种基本方法。你可以循环遍历索引值并查找每个元素，或者可以循环遍历元素本身。

我们首先看一个遍历所有索引值的循环。给定包含 10 个元素的 values 列表，我们希望将变量（例如 i）设置为 0、1、2，依此类推，直到 9。





然后，表达式 `values[i]` 会依次产生每个元素。这个循环会显示 `values` 列表中的所有索引值及其对应的元素。

```python
for i in range(10) :
    print(i, values[i])
```

变量 `i` 遍历 0 到 9 的整数值，这很合适，因为没有与 `values[10]` 对应的元素。

与其使用字面量 10 作为列表中元素的数量，不如使用 `len` 函数来创建一个更可重用的循环：

```python
for i in range(len(values)) :
    print(i, values[i])
```

如果不需要索引值，可以使用以下形式的 for 循环遍历各个元素：

```python
for element in values :
    print(element)
```

再次注意字符串和列表之间的相似之处。与遍历字符串中的字符一样，循环体会针对列表 `values` 中的每个元素执行一次。在每次循环迭代开始时，下一个元素会被赋值给循环变量 `element`，然后执行循环体。

> 你可以遍历列表的索引值或元素。

## 6.1.4 列表引用

如果你仔细观察图 1，会发现变量 `values` 并不存储任何数字。相反，列表存储在其他位置，而 `values` 变量持有对列表的引用。（引用表示列表在内存中的位置。）当你访问列表中的元素时，无需担心 Python 使用列表引用这一事实。只有在复制列表引用时，这才变得重要。当你将一个列表变量复制到另一个变量时，两个变量都引用同一个列表（参见图 2）。第二个变量是第一个变量的别名，因为两个变量都引用同一个列表。

> 列表引用指定列表的位置。复制引用会得到指向同一列表的第二个引用。

```python
scores = [10, 9, 7, 4, 5]
values = scores # Copying list reference
```

你可以通过任一变量修改列表：

```python
scores[3] = 10
print(values[3]) # Prints 10
```

第 6.2.8 节展示了如何复制列表的内容。

![](img/750b92790cdabe8df976962ba8bc905d_304_0.png)

图 2 两个引用同一列表的列表变量

![](img/750b92790cdabe8df976962ba8bc905d_305_0.png)

- 1. 定义一个包含前五个质数的整数列表。
- 2. 假设列表 `primes` 已按自检 1 中所述进行初始化。执行以下循环后，它包含什么？
  ```python
  for i in range(2) :
      primes[4 - i] = primes[i]
  ```
- 3. 假设列表 `primes` 已按自检 1 中所述进行初始化。执行以下循环后，它包含什么？
  ```python
  for i in range(5) :
      primes[i] = primes[i] + 1
  ```
- 4. 给定定义
  ```python
  values = [0, 0, 0, 0, 0, 0, 0, 0, 0, 0]
  ```
  编写语句，将整数 10 放入列表 `values` 具有最低和最高有效索引的元素中。
- 5. 定义一个包含两个字符串 "Yes" 和 "No" 的列表。
- 6. 你能否不将输入存储在列表中，使用类似于第 4.5.4 节中查找最大值的算法，来生成第 278 页上的输出？

立即练习 现在你可以尝试本章末尾的这些练习：R6.1、R6.2、R6.7、P6.1。

## 常见错误 6.1 超出范围的错误

在使用列表时，最常见的错误或许就是访问不存在的元素。

```python
values = [2.3, 4.5, 7.2, 1.0, 12.2, 9.0, 15.2, 0.5]
values[8] = 5.4
# Error—values has 8 elements, and the index can range from 0 to 7
```

如果你的程序通过超出范围的索引访问列表，程序将在运行时生成异常。

![](img/750b92790cdabe8df976962ba8bc905d_305_1.png)

## 专题 6.1 反向下标

Python 与许多其他语言不同，在访问列表元素时也允许使用负下标。负下标允许以逆序访问列表元素。例如，下标 -1 允许访问列表中的最后一个元素：

```python
last = values[-1]
print("The last element in the list is", last)
```

同样，`values[-2]` 是倒数第二个元素。请注意，`values[-10]` 是第一个元素（参见右侧图片）。

一般来说，负下标的有效范围在 -1 到 -len(values) 之间。

![](img/750b92790cdabe8df976962ba8bc905d_305_2.png)

| 索引 | 值 | 负索引 |
|---|---|---|
| 0 | 32 | [-10] |
| 1 | 54 | [-9] |
| 2 | 67 | [-8] |
| 3 | 39 | [-7] |
| 4 | 35 | [-6] |
| 5 | 60 | [-5] |
| 6 | 115 | [-4] |
| 7 | 44 | [-3] |
| 8 | 100 | [-2] |
| 9 | 65 | [-1] |

## 使用列表存储相关项的序列

列表旨在存储具有相同含义的值序列。例如，测试分数列表非常合理：

```python
scores = [98, 85, 100, 89, 73, 92, 83, 65, 79, 80]
```

但下面这个列表

```python
personalData = ["John Q. Public", 25, 485.25, "10 wide"]
```

将一个人的姓名、年龄、银行余额和鞋码分别存储在位置 0、1、2 和 3 中，这是一种糟糕的设计。程序员需要记住这些数据值中的哪一个存储在列表的哪个位置，这会很麻烦。在这种情况下，使用三个单独的变量要好得多。

## 计算机与社会 6.1 计算机病毒

![](img/750b92790cdabe8df976962ba8bc905d_306_0.png)

1988 年 11 月，康奈尔大学学生罗伯特·莫里斯发布了一种所谓的病毒程序，感染了美国各地约 6000 台连接到互联网的计算机。数以万计的计算机用户无法阅读电子邮件或以其他方式使用他们的系统。所有主要大学和许多高科技公司都受到了影响。（当时的互联网比现在小得多。）

此次攻击中使用的特定类型的病毒被称为蠕虫。蠕虫程序在互联网上的一台计算机到下一台计算机之间爬行。蠕虫会尝试连接到每台计算机上运行的 finger 程序。finger 程序用于查找网络上特定计算机账户用户的信息。像 UNIX 中的许多程序一样，finger 是用 C 语言编写的。为了存储用户名，finger 程序分配了一个包含 512 个字符的数组（数组是一种类似于 Python 列表的序列结构）来保存姓名。没有人会提供如此长的输入。不幸的是，C 不会检查数组索引是否小于数组长度。如果你使用过大的索引写入数组，你只会覆盖属于其他对象的内存位置。在某些版本的 finger 程序中，程序员很懒惰，没有检查保存输入字符的数组是否足够大以容纳输入。因此，蠕虫程序故意用 536 个字节填充 512 个字符的数组。多余的 24 个字节会覆盖返回地址，攻击者知道该地址存储在数组后面。当该方法结束时，它会尝试执行蠕虫提供的代码（参见图示，“缓冲区溢出”攻击）。该代码以与 finger 相同的超级用户权限运行，使蠕虫能够进入远程系统。如果编写 finger 的程序员更加认真，这种特定的攻击就不可能发生。

在 Python 中，如同在 C 语言中一样，所有程序员都必须非常小心，不要越界访问序列。然而，在 Python 中，此错误会导致运行时异常，且永远不会损坏列表之外的内存。

除了使计算机瘫痪，病毒还经常窃取财务数据，或利用受攻击的计算机发送垃圾电子邮件。遗憾的是，许多此类攻击之所以继续可能，是因为编写糟糕的程序容易发生缓冲区溢出错误。

![](img/750b92790cdabe8df976962ba8bc905d_306_1.png)

人们不禁要猜测，是什么驱使作者试图发送涉及数万台计算机并使其瘫痪的成千上万次反社会行为。爆发似乎完全是作者的蓄意行为，但计算机瘫痪是一个错误，由持续的再感染引起。莫里斯被判处 3 年缓刑、400 小时社区服务和 10000 美元罚款。

近年来，计算机攻击日益加剧，动机也变得更加险恶。取而代之的是



## 6.2 列表操作

许多编程语言提供的列表结构相当基础，仅包含前面章节中描述的操作。相比之下，Python 拥有一组丰富的操作，使列表处理非常方便。我们将在以下章节中讨论这些操作。

### 6.2.1 追加元素

本章前面，我们通过指定一系列初始值来创建列表。然而，有时我们在创建列表时可能不知道其中将包含哪些值。在这种情况下，我们可以创建一个空列表，并根据需要添加元素（参见图 3）。这里我们从一个空列表开始：

```
friends = []
```

可以使用 append 方法将新元素追加到列表末尾：

```
friends.append("Harry")
```

每次调用 append 方法后，列表的大小（或长度）都会增加。可以向列表中添加任意数量的元素：

```
friends.append("Emily")
friends.append("Bob")
friends.append("Cari")
```

![](img/750b92790cdabe8df976962ba8bc905d_307_0.png)

图 3 向列表追加元素

### 6.2.2 插入元素

你刚刚了解了如何使用 append 列表方法将新元素添加到列表末尾。如果元素顺序无关紧要，追加新元素就足够了。然而，有时顺序很重要，新元素必须插入到列表的特定位置。例如，给定此列表，

```
friends = ["Harry", "Emily", "Bob", "Cari"]
```

假设我们要将字符串 "Cindy" 插入到列表中第一个元素（包含字符串 "Harry"）之后。该语句

```
friends.insert(1, "Cindy")
```

完成此任务（参见图 4）。位置 1 及之后的所有元素都会向下移动一个位置，为新元素腾出空间，新元素插入到位置 1。每次调用 insert 方法后，列表的大小都会增加 1。

使用 insert 方法可以在列表中的任何位置插入新元素。

![](img/750b92790cdabe8df976962ba8bc905d_308_0.png)

**图 4** 向列表插入元素

插入新元素的索引必须介于 0 和列表中当前元素数量之间。例如，在长度为 5 的列表中，插入的有效索引值为 0、1、2、3、4 和 5。元素会插入到给定索引处元素的 *前面*，除非索引等于列表中的元素数量。在这种情况下，它会追加到最后一个元素之后：

```
friends.insert(5, "Bill") ③
```

这与使用 append 方法的效果相同。

### 6.2.3 查找元素

如果你只想知道某个元素是否存在于列表中，请使用 `in` 运算符：

```
if "Cindy" in friends :
    print("She's a friend")
```

> `in` 运算符用于测试元素是否包含在列表中。

通常，你想知道元素出现的位置。`index` 方法返回第一个匹配项的索引。例如，

```
friends = ["Harry", "Emily", "Bob", "Cari", "Emily"]
```

```
n = friends.index("Emily") # Sets n to 1
```

如果一个值出现多次，你可能想查找所有出现位置。你可以调用 `index` 方法并指定搜索的起始位置。这里，我们在上一次匹配的索引之后开始搜索：

```
n2 = friends.index("Emily", n + 1) # Sets n2 to 4
```

调用 index 方法时，要查找的元素必须在列表中，否则会发生运行时异常。通常在调用 index 方法之前，最好先使用 in 运算符进行测试：

```
if "Cindy" in friends :
    n = friends.index("Cindy")
else :
    n = -1
```

### 6.2.4 删除元素

使用 pop 方法可以从列表中的任何位置删除元素。

pop 方法删除给定位置的元素。例如，假设我们从以下列表开始

```
friends = ["Harry", "Cindy", "Emily", "Bob", "Cari", "Bill"]
```

要删除 friends 列表中索引位置 1（"Cindy"）处的元素，请使用命令

```
friends.pop(1)
```

被删除元素之后的所有元素都会向上移动一个位置以填补空缺。列表的大小减少 1（参见图 5）。传递给 pop 方法的索引必须在有效范围内。

从列表中删除的元素由 pop 方法返回。这样你可以将两个操作合并为一个——访问元素并删除它：

```
print("The removed item is", friends.pop(1))
```

如果不带参数调用 pop 方法，它会删除并返回列表的最后一个元素。例如，friends.pop() 删除 "Bill"。

使用 remove 方法可以按值从列表中删除元素。

remove 方法按值而不是按位置删除元素。例如，假设我们想从 friends 列表中删除字符串 "Cari"，但不知道它在列表中的位置。我们不需要查找位置，可以使用 remove 方法：

```
friends.remove("Cari")
```

![](img/750b92790cdabe8df976962ba8bc905d_309_0.png)

图 5 从列表中删除元素

请注意，要删除的值必须在列表中，否则会引发异常。为了避免运行时错误，你应该先验证元素是否在列表中，再尝试删除它：

```
element = "Cari"
if element in friends :
    friends.remove(element)
```

### 6.2.5 连接和复制

两个列表的连接是一个新列表，包含第一个列表的元素，后跟第二个列表的元素。例如，假设我们有两个列表

```
myFriends = ["Fritz", "Cindy"]
yourFriends = ["Lee", "Pat", "Phuong"]
```

我们想创建一个组合两者的新列表。可以使用加号（+）运算符连接两个列表：

```
ourFriends = myFriends + yourFriends
# Sets ourFriends to ["Fritz", "Cindy", "Lee", "Pat", "Phuong"]
```

如果要多次连接同一个列表，请使用复制运算符（*）。例如，

```
monthInQuarter = [1, 2, 3] * 4 # The list is [1, 2, 3, 1, 2, 3, 1, 2, 3, 1, 2, 3]
```

与字符串复制类似，* 运算符两侧可以是整数。整数指定应连接列表的副本数量。

复制的一个常见用途是用固定值初始化列表。例如，

```
monthlyScores = [0] * 12
```

可以使用加号（+）运算符连接两个列表。

### 6.2.6 相等性测试

可以使用 == 运算符比较两个列表是否具有相同的元素且顺序相同。例如，[1, 4, 9] == [1, 4, 9] 为 True，但 [1, 4, 9] == [4, 1, 9] 为 False。== 的相反运算是 !=。表达式 [1, 4, 9] != [4, 9] 为 True。

### 6.2.7 求和、最大值、最小值和排序

如果你有一个数字列表，sum 函数返回列表中所有值的总和。例如：

```
sum([1, 4, 9, 16]) # Yields 30
```

对于数字或字符串，max 和 min 函数返回最大值和最小值：

```
max([1, 16, 9, 4]) # Yields 16
min("Fred", "Ann", "Sue") # Yields "Ann"
```

sort 方法对数字或字符串列表进行排序。例如，

```
values = [1, 16, 9, 4]
values.sort() # Now values is [1, 4, 9, 16]
```

![](img/750b92790cdabe8df976962ba8bc905d_310_0.png)

### 6.2.8 复制列表

如第 6.1.4 节所讨论，列表变量本身并不保存列表元素。它们保存对实际列表的引用。如果你复制引用，则会得到指向同一列表的另一个引用（参见图 6）：

prices = values ①

可以通过这两个引用中的任何一个修改列表。

有时，你想复制一个列表；也就是说，创建一个新列表，其元素与给定列表相同且顺序相同。使用 `list` 函数：

prices = list(values) ②

现在，`values` 和 `prices` 引用不同的列表。复制后立即，两个列表的内容相同。但你可以修改其中任意一个而不影响另一个。

`list` 函数可用于从任何序列创建列表。例如，当参数是字符串时，你会得到字符串中所有字符的列表：

characters = list("Hello") # The list is ["H", "e", "l", "l", "o"]

> 使用 `list` 函数将一个列表的元素复制到新列表中。

![](img/750b92790cdabe8df976962ba8bc905d_311_0.png)

图 6 复制列表引用与复制列表

| 操作 | 描述 |
|---|---|
| `[]`<br>`[elem1, elem2, ..., elemn]` | 创建一个新的空列表或包含所提供初始元素的列表。 |
| `len(l)` | 返回列表 `l` 中的元素数量。 |
| `list(sequence)` | 创建一个包含序列中所有元素的新列表。 |
| `values * num` | 通过复制 values 列表中的元素 `num` 次来创建一个新列表。 |
| `values + moreValues` | 通过连接两个列表中的元素来创建一个新列表。 |





| 操作 | 描述 |
|---|---|
| `l[from : to]` | 从列表 `l` 的一个子序列中创建子列表，起始位置为 `from`，包含但不包括位置 `to` 处的元素。`from` 和 `to` 均为可选。（参见专题 6.2。） |
| `sum(l)` | 计算列表 `l` 中值的总和。 |
| `min(l) max(l)` | 返回列表 `l` 中的最小值或最大值。 |
| `l1 == l2` | 测试两个列表是否具有相同的元素，且顺序相同。 |

| 方法 | 描述 |
|---|---|
| `l.pop() l.pop(position)` | 从列表或给定位置移除最后一个元素。给定位置之后的所有元素都会向前移动一位。 |
| `l.insert(position, element)` | 在列表的给定位置插入元素。给定位置及之后的所有元素都会向后移动。 |
| `l.append(element)` | 将元素追加到列表末尾。 |
| `l.index(element)` | 返回给定元素在列表中的位置。该元素必须在列表中。 |
| `l.remove(element)` | 从列表中移除给定元素，并将其后的所有元素向前移动一位。 |
| `l.sort()` | 将列表中的元素从小到大排序。 |

![](img/750b92790cdabe8df976962ba8bc905d_312_0.png)

7. 执行以下操作后 `names` 的内容是什么？
```
names = ["Fritz"]
names.insert(1, "Ann")
names.insert(0, "Sue")
names.pop(2)
names.append("Lee")
```

- 8. 如何从列表中删除元素的所有出现？
- 9. 如果 a 和 b 是列表，且 a + b == b + a，是否必然成立 a == b？
- 10. `[2] * 3` 和 `2 * [3]` 有什么区别？
- 11. 如何在不使用第 1 个函数的情况下复制列表？
- 12. 如何计算非空数字列表的平均值？

**练习** 现在你可以尝试本章末尾的练习：R6.3、P6.2、P6.3。

## 专题 6.2

![](img/750b92790cdabe8df976962ba8bc905d_313_0.png)

### 切片

有时你想查看列表的一部分。例如，假设你有一份按月份列出的气温列表：

```
temperatures = [18, 21, 24, 28, 33, 39, 40, 39, 36, 30, 22, 18]
```

你只关心第三季度的气温，索引值为 6、7 和 8。你可以使用 Python 的切片运算符 (:) 来获取它们。

```
secondQuarter = temperatures[6 : 9]
```

切片运算符的参数是切片中要包含的第一个索引，后跟要排除的第一个索引。

这种安排可能看起来很奇怪，但它有一个有用的属性。切片 temperatures[a : b] 的长度是差值 b - a。在我们的例子中，差值 9 - 6 = 3 是一个季度的月份数。

与切片运算符一起使用的两个索引值（这里是 6 和 9）均为可选。如果省略第一个索引，则包含从第一个元素开始的所有元素。切片

```
temperatures[: 6]
```

包含位置 6 之前（不包括位置 6）的所有元素。这是上半年。

切片

```
temperatures[6 : ]
```

包含从索引 6 到列表末尾的所有元素；即下半年。

如果省略两个索引值，temperatures[: ]，你将得到列表的副本。

你甚至可以给切片赋值。例如，赋值

```
temperatures[6 : 9] = [45, 44, 40]
```

替换第三季度的值。

切片的大小和替换内容不必匹配：

```
friends[: 2] = ["Peter", "Paul", "Mary"]
```

用三个新元素替换 friends 的前两个元素，增加列表的长度。

> 使用切片运算符 (:) 提取子列表或子字符串。

切片适用于所有序列，而不仅仅是列表。它们在字符串中特别有用。字符串的切片是一个子字符串：

```
greeting = "Hello, World!"
```

```
greeted = greeting[7 : 12] # The substring "World"
```

## 6.3 常见列表算法

在前面的章节中，你学习了如何在 Python 中使用库函数和方法来处理列表。在本节中，你将看到如何完成无法使用 Python 库解决的常见任务。即使有库函数或方法可以执行特定任务，了解“引擎盖下”发生了什么也是值得的。这有助于你理解操作的效率。此外，如果你使用的编程语言没有像 Python 那样丰富的库，你也不会束手无策。

### 6.3.1 填充

这个循环创建并填充一个包含平方数（0、1、4、9、16、...）的列表。请注意，索引为 0 的元素包含 0²，索引为 1 的元素包含 1²，以此类推。

```
values = []
for i in range(n) :
    values.append(i * i)
```

### 6.3.2 组合列表元素

如果你想计算数字列表的总和，可以直接调用 sum 函数。但假设你有一个字符串列表并想将它们连接起来。那么 sum 方法就不起作用了。幸运的是，你已经在 4.5.1 节中了解了如何计算一系列值的总和，该算法可以轻松修改。以下是计算数字总和的方法：

```
result = 0.0
for element in values :
    result = result + element
```

要连接字符串，只需更改初始值：

```
result = ""
for element in names :
    result = result + element
```

这只是将元素连接成一个长字符串，例如 "HarryEmilyBob"。下一节将向你展示如何分隔元素。

### 6.3.3 元素分隔符

> 分隔元素时，不要在第一个元素前放置分隔符。

当你显示列表的元素时，通常希望将它们分隔开，通常用逗号或竖线，如下所示：

Harry, Emily, Bob

请注意，分隔符的数量比元素少一个。在序列中除了第一个元素（索引为 0）之外，在每个元素前添加分隔符，如下所示：

```
for i in range(len(names)) :
    if i > 0 :
        result = result + ", "
    result = result + names[i]
```

如果你想打印值而不将它们添加到字符串中，需要稍微调整算法。假设我们想按如下方式打印数字列表：

32 | 54 | 67.5 | 29 | 35

以下循环实现了这一点：

```
for i in range(len(values)) :
    if i != 0 :
        print(" | ", end="")
    print(values[i], end="")
print()
```

同样，我们跳过第一个分隔符。

![](img/750b92790cdabe8df976962ba8bc905d_314_0.png)

要打印五个元素，你需要四个分隔符。

str 函数使用此算法将列表转换为字符串。表达式 str(values) 返回一个描述列表内容的字符串，形式为 [32, 54, 67.5, 29, 35]

元素由一对方括号括起来，并用逗号分隔。你也可以直接打印列表，而无需先将其转换为字符串，这对于调试很方便：

```
print("values = ", values) # Prints values = [32, 54, 67.5, 29, 35]
```

### 6.3.4 最大值和最小值

![](img/750b92790cdabe8df976962ba8bc905d_315_0.png)

使用 4.5.4 节中的算法，保存一个已遇到的最大元素的变量。以下是该算法在列表上的实现：

```
largest = values[0]
for i in range(1, len(values)) :
    if values[i] > largest :
        largest = values[i]
```

请注意，循环从 1 开始，因为我们用 values[0] 初始化 largest。要计算最小元素，请反转比较。

这些算法要求列表至少包含一个元素。

当然，在这种情况下，你可以直接调用 max 函数。但现在考虑一种略有不同的情况。你有一个字符串列表，想要找到最长的字符串。

```
names = ["Ann", "Charlotte", "Zachary", "Bill"]
```

如果你调用 max(names)，你会得到字典序中最高的字符串；在我们的示例中是 "Zachary"。要获取最长的字符串，你需要修改算法，并将每个元素的长度与已遇到的最长字符串进行比较：

```
longest = names[0]
for i in range(1, len(names)) :
    if len(names[i]) > len(longest) :
        longest = names[i]
```

### 6.3.5 线性搜索

![](img/750b92790cdabe8df976962ba8bc905d_315_1.png)

你通常需要搜索列表中特定元素的位置，以便替换或删除它。如果你只是想查找值的位置，可以使用 index 方法：

```
searchedValue = 100
if searchedValue in values :
    pos = values.index(searchedValue)
    print("Found at position:", pos)
else :
    print("Not found")
```

要搜索特定元素，请访问元素并在遇到匹配项时停止。

然而，如果你想查找具有特定属性的值的位置，你需要知道 index 方法的工作原理。考虑查找第一个



值大于 100。你需要遍历所有元素，直到找到匹配项或到达列表末尾：

```
limit = 100
pos = 0
found = False
while pos < len(values) and not found :
    if values[pos] > limit :
        found = True
    else :
        pos = pos + 1

if found :
    print("Found at position:", pos)
else :
    print("Not found")
```

线性搜索按顺序检查元素，直到找到匹配项。

此算法称为线性搜索或顺序搜索，因为你按顺序检查元素。

### 6.3.6 收集和计数匹配项

在前一节中，你学习了如何找到满足特定条件的第一个元素的位置。假设我们想要知道所有匹配项。你可以简单地将它们追加到最初为空的列表中。

在这里，我们收集所有大于 100 的值：

```
limit = 100
result = []
for element in values :
    if (element > limit) :
        result.append(element)
```

有时你只想知道有多少个匹配项，而不需要计数它们。这时，你可以递增一个计数器，而不是收集匹配项：

```
limit = 100
counter = 0
for element in values :
    if (element > limit) :
        counter = counter + 1
```

### 6.3.7 删除匹配项

常见的处理任务是删除所有匹配特定条件的元素。例如，假设我们想要从列表中删除所有长度小于 4 的字符串。当然，你遍历列表并查找匹配的元素：

```
for i in range(len(words)) :
    word = words[i]
    if len(word) < 4 :
        Remove the element at index i.
```

但有一个微妙的问题。在删除元素后，for 循环会递增 i，从而跳过下一个元素。考虑这个具体示例，其中 words 包含字符串 "Welcome"、"to"、"the"、"island"。当 i 为 1 时，我们删除索引 1 处的单词 "to"。然后 i 递增到 2，而单词 "the"（现在位于位置 1）从未被检查。

| i | 单词列表 |
|---|---|
| 0 | "Welcome" "to" "the" "island" |
| 1 | "Welcome" "the" "island" |
| 2 | "Welcome" "the" "island" |

删除单词时不应递增索引。适当的伪代码是

```
If the element at index i matches the condition
Remove the element.
Else
Increment i.
```

因为我们不总是递增索引，所以 for 循环不适用于此算法。相反，使用 while 循环：

```
i = 0
while i < len(words) :
    word = words[i]
    if len(word) < 4 :
        words.pop(i)
    else :
        i = i + 1
```

### 6.3.8 交换元素

你经常需要交换列表中的元素。例如，可以通过反复交换未按顺序排列的元素来对列表进行排序。

考虑交换列表 values 中位置 i 和 j 处的元素的任务。我们希望将 values[i] 设置为 values[j]。但这会覆盖当前存储在 values[i] 中的值，因此我们希望先将其保存：

交换两个元素时，使用临时变量。

```
temp = values[i]
values[i] = values[j]
values[j] = temp
```

图 7 显示了该过程。

![](img/750b92790cdabe8df976962ba8bc905d_317_0.png)

要交换两个元素，你需要一个临时变量。

![](img/750b92790cdabe8df976962ba8bc905d_318_0.png)

图 7 交换列表元素

有关交换两个元素的另一种方法，请参见专题 6.6。

### 6.3.9 读取输入

从用户读取输入并将其存储在列表中以供以后处理是非常常见的。从空列表开始，在读取每个值时，将该值追加到列表末尾：

```
values = []
print("Please enter values, Q to quit:")
userInput = input("")
while userInput.upper() != "Q" :
    values.append(float(userInput))
    userInput = input("")
```

在此循环中，用户每行输入一个数字，如下所示：

```
Please enter values, Q to quit:
32
29
67.5
Q
```

以下程序将这些算法付诸实践，解决我们在本章开头设定的任务：标记输入序列中的最大值。

ch06/largest.py

```
1 ##
2 # This program reads a sequence of values and prints them, marking the largest value.
3 #
4 #
5 # Create an empty list.
6 values = []
7
8 # Read the input values.
9 print("Please enter values, Q to quit:")
10 userInput = input("")
11 while userInput.upper() != "Q" :
12     values.append(float(userInput))
13     userInput = input("")
14
15 # Find the largest value.
16 largest = values[0]
17 for i in range(1, len(values)) :
18     if values[i] > largest :
19         largest = values[i]
20
21 # Print all values, marking the largest.
22 for element in values :
23     print(element, end="")
24     if element == largest :
25         print(" <= largest value", end="")
26     print()
```

### 程序运行

```
Please enter values, Q to quit:
32
54
67.5
29
35
80
115
44.5
100
65
Q
32
54
67.5
29
35
80
115 <= largest value
44.5
100
65
```

### **自检**

- 13. 给定这些输入，`largest.py` 程序的输出是什么？

  ```
  20
  10
  20
  Q
  ```

- 14. 编写一个循环，计算列表中等于零的元素个数。

- 15. 考虑查找列表中最大元素的算法。为什么我们不用零来初始化 `largest` 和 `i`，如下所示？

  ```
  largest = 0
  for i in range(len(values)) :
      if values[i] > largest :
          largest = values[i]
  ```

- 16. 打印分隔符时，我们跳过了初始元素之前的分隔符。重写循环，使分隔符在每个元素 *之后* 打印，最后一个元素除外。

- 17. 用于打印带分隔符的列表的这些语句有什么问题？

  ```
  print(values[0], end="")
  for i in range(1, len(values)) :
      print(",", values[i], end="")
  print("*", values[i], end="")
  ```

- 18. 考虑从列表中删除匹配项的算法。如何通过按逆序访问元素来简化该算法？

**练习** 现在你可以尝试本章末尾的这些练习：R6.16, R6.17, P6.17。

## 6.4 在函数中使用列表

列表可以作为函数参数和返回值出现。

函数可以接受列表作为参数。例如，以下函数计算浮点值列表的总和：

```
def sum(values) :
    total = 0
    for element in values :
        total = total + element
    return total
```

此函数访问列表元素，但不修改它们。也可以修改列表的元素。以下函数将列表的所有元素乘以给定因子：

```
def multiply(values, factor) :
    for i in range(len(values)) :
        values[i] = values[i] * factor
```

图 8 跟踪函数调用

```
multiply(scores, 10)
```

使用列表参数调用函数时，函数接收的是列表引用，而不是列表的副本。

注意以下步骤：

- 创建参数变量 values 和 factor。1
- 参数变量用调用中传递的参数初始化。在我们的例子中，values 设置为 scores，factor 设置为 10。请注意，values 和 scores 是同一列表的引用。2
- 函数将所有列表元素乘以 10。3
- 函数返回。其参数变量被删除。但是，scores 仍然引用带有修改元素的列表。4

函数可以返回列表。只需在函数中构建结果并返回它。在此示例中，squares() 函数返回从 0^2 到 (n - 1)^2 的平方列表：

```
def squares(n) :
    result = []
    for i in range(n) :
        result.append(i * i)
    return result
```

![](img/750b92790cdabe8df976962ba8bc905d_321_0.png)

![](img/750b92790cdabe8df976962ba8bc905d_321_1.png)

![](img/750b92790cdabe8df976962ba8bc905d_321_2.png)

![](img/750b92790cdabe8df976962ba8bc905d_321_3.png)

图 8 multiply 函数调用跟踪

以下示例程序从标准输入读取值，将它们乘以 10，并按逆序打印结果。该程序使用三个函数：

- readFloats 函数返回一个列表，使用第 6.3.1 节的算法。
- multiply 函数有一个列表参数。它修改列表元素。
- printReversed 函数也有一个列表参数，但它不修改列表元素。

ch06/reverse.py

```
1 ##
2 # This program reads, scales and reverses a sequence of numbers.
3 #
4 #
5 def main() :
6    numbers = readFloats(5)
7    multiply(numbers, 10)
8    printReversed(numbers)
9 #
10 # Reads a sequence of floating-point numbers.
11 # @param numberOfInputs the number of inputs to read
12 # @return a list containing the input values
13 #
14 def readFloats(numberOfInputs) :
15    print("Enter", numberOfInputs, "numbers:")
16    inputs = []
17    for i in range(numberOfInputs) :
18       value = float(input(""))
19       inputs.append(value)
20    return inputs
21 #
22 # Multiplies all elements of a list by a factor.
23 # @param values a list of numbers
24 # @param factor the value with which element is multiplied
25 #
26 def multiply(values, factor) :
27    for i in range(len(values)) :
28       values[i] = values[i] * factor
29 #
30 # Prints a list in reverse order.
31 # @param values a list of numbers
32 #
33 def printReversed(values) :
34    # Traverse the list in reverse order, starting with the last element
35    i = len(values) - 1
36    while i >= 0 :
37       print(values[i], end = " ")
38       i = i - 1
39    print()
40 #
41 # Start the program.
42 main()
```

### 程序运行

```
Enter 5 numbers:
12
```



```
25
20
0
10
100.0 0.0 200.0 250.0 120.0
```

19. 如何调用 squares 函数来计算前五个平方数，并将结果存储在列表 numbers 中？

20. 编写一个名为 fill11 的函数，用给定值填充列表的所有元素。例如，调用 fill11(scores, 10) 应将列表 scores 的所有元素填充为值 10。

21. 描述以下函数的用途（假设 randint 已从 random 模块导入）：

```
def mystery(length, n):
    result = []
    for i in range(length) :
        result.append(randint(0, n))
    return result
```

22. 考虑以下反转列表的函数：

```
def reverse(values):
    result = []
    for i in range(len(values)) :
        result.append(values[len(values) - 1 - i])
    return result
```

假设使用包含数字 1、4 和 9 的列表 scores 调用 reverse 函数。函数调用后 scores 的内容是什么？

23. 当使用包含值 1、4 和 9 的列表调用时，提供自查 22 中 reverse 函数的跟踪图。

立即练习 现在你可以尝试本章末尾的练习：R6.21、P6.8、P6.9。

## 按值传递与按引用传递

我们已经告诉过你，Python 函数永远无法更改传递给它的变量的内容。如果你调用 fun(var)，那么函数调用后 var 的内容与调用前相同。原因很简单。当函数被调用时，var 的内容会被复制到相应的参数变量中。当函数退出时，参数变量会被删除。var 的内容在任何时候都不会被更改。计算机科学家将这种调用机制称为“按值传递”。

其他编程语言（例如 C++）支持一种名为“按引用传递”的机制，它可以更改方法调用的参数。你有时可能会听说在 Python 中“数字按值传递，列表按引用传递”。从技术上讲，这并不完全正确。在 Python 中，列表本身永远不会作为参数传递；只传递它们的引用。数字和列表引用都按值传递。

混淆之处在于，当 Python 方法接收到列表的引用时，它可以更改列表的内容（参见图 8）。在 Python 中，当你调用 fun(lst) 时，函数可以修改存储在 lst 中的引用所指向列表的内容，但它不能用指向不同列表的引用来替换 lst。

## 元组

Python 提供了一种用于任意数据不可变序列的数据类型。元组与列表非常相似，但一旦创建，其内容就无法修改。元组是通过指定其作为逗号分隔序列的内容来创建的。你可以将序列括在括号中。

元组是作为括号内的逗号分隔序列创建的。

如果你愿意，可以省略括号：triple = 5, 10, 15

不过，我们更倾向于使用括号以获得更清晰的表达。

你已经在字符串格式化中见过元组的用法：

```
print('Enter a value between %d and %d.' % (low, high))
```

这里，元组 (low, high) 用于传递要替换格式字符串中格式说明符的值集合。

为列表定义的许多操作也可以用于元组：

- 按位置访问元组的单个元素（element = tuple[1]）。
- 使用 len 函数获取元组中的元素数量。
- 使用循环遍历元组的元素。
- 使用 in 和 not in 运算符测试成员。

事实上，任何不修改列表内容的列表操作都可以用于元组。元组只是列表的不可变版本。

在本书中，我们不使用元组——我们只是使用列表，即使我们从不修改它们。但是，如你在后面的专题中所见，元组在 Python 函数中可能非常有用。

## 可变数量参数的函数

在 Python 中，可以定义接收可变数量参数的函数。例如，我们可以编写一个 sum 函数，它可以计算任意数量参数的和：

```
a = sum(1, 3)      # Sets a to 4
b = sum(1, 7, 2, 9) # Sets b to 19
```

修改后的 sum 方法必须声明为

```
def sum(*values) :
```

参数变量前的星号表示该函数可以接收任意数量的参数。values 参数变量实际上是一个包含传递给函数的所有参数的元组。函数实现遍历 values 元组并处理其元素：

```
def sum(*values) :
    total = 0
    for element in values :
        total = total + element
    return total
```

因为参数变量是一个元组，所以实际上不需要向函数传递任何参数：

```
c = sum()   # Sets c to 0
```

函数也可以定义为接收固定数量的参数，后跟可变数量的参数：

```python
def studentGrades(idNum, name, *grades) :
```

在此示例中，前两个参数是必需的，并将分配给参数变量 `idNum` 和 `name`。任何剩余参数将存储在 `grades` 元组中。与固定参数变量结合使用时，元组参数变量必须是最后一个。

### 专题 6.6 元组赋值

在 Python 中（但在大多数其他编程语言中不行），你可以在单个赋值语句中为多个变量赋值：

(price, quantity) = (19.95, 12)

左侧是一个变量元组。元组中的每个变量都分配给右侧元组中的对应元素。

可以省略括号：

price, quantity = 19.95, 12

大多数时候，这并不比单独的赋值更有用：

price = 19.95
quantity = 12

然而，同时赋值是交换两个值的便捷快捷方式：

(values[i], values[j]) = (values[j], values[i])

当然，赋值不能真正同时进行。幕后，右侧的值首先存储在一个临时元组中，然后将元组值赋给左侧。

### 专题 6.7 使用元组返回多个值

在第 5 章中，你了解到函数只能返回一个值。然而，在 Python 中，使用元组返回多个值是常见做法。例如，假设我们定义一个函数，它以整数值获取用户输入的月、日、年，并将这三个值放在一个元组中返回。

```python
def readDate() :
    month = int(input("Enter a date: "))
    day = int(input("Enter a month: "))
    year = int(input("Enter a year: "))
    return (month, day, year)     # Returns a tuple.
```

调用函数时，你可以将整个元组赋给一个变量：

date = readDate()

或者你可以使用元组赋值：

(month, day, year) = readDate()

有些人喜欢省略括号，使其看起来好像函数真的返回了多个值：

return month, day, year

不过，那仍然是一个元组。

## 6.5 问题求解：调整算法

> 通过组合基本操作和算法，你可以解决复杂的编程任务。

在第 6.2 节和第 6.3 节中，你了解了许多基本的列表操作和算法。这些操作和算法构成了许多处理列表的程序的基础。一般来说，拥有一套可以组合和调整的基本算法是一种良好的问题求解策略。

考虑这个示例问题：给定一名学生的测验分数，要求去掉最低分。

我们没有针对这种情况的现成算法，但可以轻松组合两个标准操作：

- 查找最小值。
- 从列表中删除它。

例如，假设我们得到以下列表

| | [0] | [1] | [2] | [3] | [4] | [5] | [6] |
|---|---|---|---|---|---|---|---|
| | 8 | 7 | 8.5 | 9.5 | 7 | 4 | 10 |

最小值是 4。删除最小值后，我们得到：

| | [0] | [1] | [2] | [3] | [4] | [5] |
|---|---|---|---|---|---|---|
| | 8 | 7 | 8.5 | 9.5 | 7 | 10 |

这个演练表明我们的策略有效。如果我们不关心效率，现在可以停止。然而，随着计算机科学家处理越来越大的数据集，超越可行的解决方案并询问是否可以更高效地获得正确结果是有价值的。

> 你应该熟悉基本算法的实现，以便能够调整它们。

了解库操作的工作原理在这里很有帮助。要删除一个值，必须先使用线性搜索（第 6.3.5 节）找到它。remove 方法所做的正是此事。

先确定最小值，然后再遍历一遍列表来查找它，这是低效的。如果我们记住最小值出现的位置，可以简单地调用 pop，从而避免低效。

我们可以调整查找最小值的算法以返回位置。以下是原始算法：

```
smallest = values[0]
for i in range(1, len(values)) :
    if values[i] < smallest :
        smallest = values[i]
```

当我们找到最小值时，还想更新位置：

```
if values[i] < smallest :
    smallest = values[i]
    smallestPosition = i
```





事实上，没有必要再跟踪最小值了。它只是 values[smallestPosition]。有了这个洞察，我们可以按如下方式调整算法：

```
smallestPosition = 0
for i in range(1, len(values)) :
   if values[i] < values[smallestPosition] :
      smallestPosition = i
```

![](img/750b92790cdabe8df976962ba8bc905d_327_0.png)

- 24. 假设我们的任务改为将最小值替换为零。（如果最小值出现多次，只替换其中一个。）第 6.2 节中的哪些操作可以完成此任务？如何更高效地完成此任务？
- 25. 假设你只需计算除最小值外所有值的总和。描述如何在不实际删除最小值的情况下解决此任务。
- 26. 如何使用第 6.3 节中的一个或多个算法，打印给定列表中正值和负值的数量？
- 27. 修改第 6.3.3 节的算法，以打印列表中所有正值，并用逗号分隔。
- 28. 第 6.3.6 节的算法如何帮助你完成自查 27？

### 试一试

现在你可以尝试本章末尾的练习：R6.24、R6.25。

## 操作指南 6.1 使用列表

![](img/750b92790cdabe8df976962ba8bc905d_327_1.png)

### 问题描述

最终测验得分是通过将所有分数相加（除了最低的两个分数）计算得出的。例如，如果分数为

- 8 4 7 8.5 9.5 7 5 10

则最终得分为 50。编写一个程序以这种方式计算最终得分。

![](img/750b92790cdabe8df976962ba8bc905d_327_2.png)

### 步骤 1 将任务分解为步骤

你通常希望将任务分解为多个步骤，例如

- 将数据读入列表。
- 分一步或多步处理数据。
- 显示结果。

在决定如何处理数据时，你应该熟悉第 6.2 节和第 6.3 节中的列表操作和算法。大多数处理任务都可以通过使用其中一个或多个算法来解决。

在我们的示例问题中，我们希望读取数据。然后删除最小值，重复以删除第二低分，并计算总和。例如，如果输入为 8 4 7 8.5 9.5 7 5 10，我们将删除两个最低分（4 和 5），得到 8 7 8.5 9.5 7 10。这些值的和即为最终得分 50。因此，我们确定了以下步骤：

- 读取输入。
- 删除最小值。
- 再次删除最小值。
- 计算总和。

### 步骤 2 确定所需的算法

有时，一个步骤正好对应基本列表操作和算法中的一个。计算总和（第 6.2.7 节）和读取输入（第 6.3.9 节）就是这种情况。其他时候，你需要组合多个算法。要删除最小值，你可以找到最小值并将其删除。如第 6.5 节所述，找到最小值的位置并弹出该位置会更高效一些。

### 步骤 3 使用函数构建程序

尽管将所有步骤都放入主函数可能可行，但这很少是个好主意。最好将每个处理步骤作为单独的函数。我们不需要为计算总和编写函数，因为可以直接调用 sum 函数。不过，我们将实现两个函数：

- readFloats
- removeMinimum

主函数只需调用这些函数：

```
scores = readFloats()
removeMinimum(scores)
removeMinimum(scores)
removeMinimum(scores)
total = sum(scores)
print("Final score: ", total)
```

### 步骤 4 组装并测试程序

检查你的代码，确保能够处理正常情况和异常情况。如果列表为空会怎样？如果列表只包含一个元素会怎样？当未找到匹配项时会怎样？当存在多个匹配项时会怎样？考虑这些边界条件，并确保程序能正确运行。

在我们的示例中，如果列表为空或长度为 1，则无法计算最小值。在这种情况下，我们应该在尝试调用 removeMinimum 函数之前，以错误消息终止程序。

如果最小值出现多次会怎样？这意味着一名学生有多次测试得分相同且较低。我们只删除该低分的两次出现，这是期望的行为。

下表显示了测试用例及其预期输出：

| 测试用例 | 预期输出 | 注释 |
|---|---|---|
| 8 4 7 8.5 9.5 7 5 10 | 50 | 参见步骤 1。 |
| 8 7 7 9 | 24 | 应只删除两个低分实例。 |
| 8 7 | 0 | 删除低分后，不再有分数。 |
| (无输入) | 错误 | 这不是合法输入。 |

下面是完整的程序：

## ch06/scores.py

```
##
# This program computes a final score for a series of quiz scores: the sum after dropping
# the lowest score. The program uses a list.
#
#
def main():
    scores = readFloats()
    if len(scores) > 1:
        removeMinimum(scores)
        removeMinimum(scores)
        total = sum(scores)
        print("Final score:", total)
    else:
        print("At least two scores are required.")
#
## Reads a sequence of floating-point numbers.
# @return a list containing the numbers
#
def readFloats():
    # Create an empty list.
    values = []
    #
    # Read the input values into a list.
    print("Please enter values, Q to quit:")
    userInput = input("")
    while userInput.upper() != "Q":
        values.append(float(userInput))
        userInput = input("")
    #
    return values
#
## Removes the minimum value from a list.
# @param values a list of size >= 1
#
def removeMinimum(values):
    smallestPosition = 0
    for i in range(1, len(values)):
        if values[i] < values[smallestPosition]:
            smallestPosition = i
    values.pop(smallestPosition)
#
# Start the program.
#
main()
```

## 掷骰子

### 问题描述

你的任务是通过统计值 1、2、...、6 出现的次数来分析骰子是否公平。你的输入是一系列骰子点数。你应该打印一个显示每个骰子值频率的表格。

![](img/750b92790cdabe8df976962ba8bc905d_329_0.png)

![](img/750b92790cdabe8df976962ba8bc905d_329_1.png)

### 步骤 1 将任务分解为步骤

我们最初的分解尝试只是重复了问题描述：

```
Read the die values.
Count how often the values 1, 2, ... 6 appear.
Print the counters.
```

但让我们多思考一下这个任务。这种分解表明我们首先读取并存储所有骰子值。我们真的需要存储它们吗？毕竟，我们只想知道每个面出现的频率。如果保存一个计数器列表，我们可以在递增计数器后丢弃每个输入。

这种改进产生了以下大纲：

```
For each input value
increment the corresponding counter.
Print the counters.
```

### 步骤 2 确定所需的算法

我们没有现成的算法来读取输入并递增计数器，但开发一个很简单。假设我们读取一个输入值。这是 1 到 6 之间的整数。如果我们有一个长度为 6 的列表 counters，那么我们只需调用

```
counters[value - 1] = counters[value - 1] + 1
```

或者，我们可以使用一个包含七个整数的列表，“浪费”元素 counters[0]。这个技巧使得更新计数器更容易。读取输入值时，我们只需执行

```
counters[value] = counters[value] + 1
```

也就是说，我们将列表定义为

```
counters = [0] * (sides + 1)
```

为什么要引入 sides 变量？假设你后来改变了主意，想要研究 12 面骰子：

![](img/750b92790cdabe8df976962ba8bc905d_330_0.png)

然后程序只需将 sides 设置为 12 即可更改。

唯一剩下的任务是打印计数。典型的输出可能如下所示：

```
1: 3
2: 3
3: 2
4: 2
5: 2
6: 0
```

我们还没有见过针对这种精确输出格式的算法。它类似于打印所有元素的基本循环：

```
for element in counters :
    print(element)
```





然而，该循环不适用，原因有二。首先，它显示了未使用的 0 条目。如果我们想跳过该条目，就不能简单地遍历列表的元素。我们需要一个传统的计数控制循环：

```
for i in range(1, len(counters)):
    print(counters[i])
```

该循环打印计数器值，但与示例输出不完全匹配。我们还想要对应的面值：

```
for i in range(1, len(counters)):
    print("%2d: %4d" % (i, counters[i]))
```

## 第 3 步 使用函数构建程序。

我们将为每个步骤提供一个函数：

- countInputs(sides)
- printCounters(counters)

主函数调用这些

```
counters = countInputs(6)
printCounters(counters)
```

countInputs 函数读取所有输入，递增匹配的计数器，并返回计数器列表。printCounters 函数打印面值和计数器的值，如前所述。

## 第 4 步 组装并测试程序。

本节末尾的清单显示了完整程序。有一个值得注意的特性是我们之前未讨论过的。在更新计数器 counters[value] = counters[value] + 1 时，我们要确保用户没有提供会导致列表越界错误的错误输入。因此，我们拒绝小于 1 或大于 sides 的输入。

下表显示测试用例及其预期输出。为节省空间，输出中仅显示计数器。

| 测试用例 | 预期输出 | 注释 |
|---|---|---|
| 1 2 3 4 5 6 | 1 1 1 1 1 1 | 每个数字出现一次。 |
| 1 2 3 | 1 1 1 0 0 0 | 未出现的数字计数应为零。 |
| 1 2 3 1 2 3 4 | 2 2 2 1 0 0 | 计数器应反映每个输入出现的次数。 |
| (无输入) | 0 0 0 0 0 0 | 这是合法输入；所有计数器均为零。 |
| 0 1 2 3 4 5 6 7 | 错误 | 每个输入应在 1 到 6 之间。 |

以下是完整程序：

## ch06/dice.py

```
1 ##
2 # This program reads a sequence of die toss values and prints how many times
3 # each value occurred.
4 #
def main() :
    counters = countInputs(6)
    printCounters(counters)

# Reads a sequence of die toss values between 1 and sides (inclusive)
# and counts how frequently each of them occurs.
# @param sides the die's number of sides
# @return a list whose ith element contains the number of times the value i
# occurred in the input. The 0 element is unused.
def countInputs(sides) :
    counters = [0] * (sides + 1) # counters[0] is not used.
    print("Please enter values, Q to quit:")
    userInput = input("")
    while userInput.upper() != "Q" :
        value = int(userInput)
        # Increment the counter for the input value.
        if value >= 1 and value <= sides :
            counters[value] = counters[value] + 1
        else :
            print(value, "is not a valid input.")
        # Read the next value.
        userInput = input("")
    return counters

# Prints a table of die value counters.
# @param Counters a list of counters. counters[0] is not printed.
def printCounters(counters) :
    for i in range(1, len(counters)) :
        print("%2d: %4d" % (i, counters[i]))

# Start the program.
main()
```

## 程序运行

```
Please enter values, Q to quit: 1
2
3
1
2
3
4
Q
1:  2
2:  2
3:  2
4:  1
5:  0
6:  0
```

## 6.6 问题解决：通过操作实物发现算法

![](img/750b92790cdabe8df976962ba8bc905d_333_0.png)

在第 6.5 节中，你学习了如何通过组合和调整已知操作和算法来解决问题。但当你不知道如何为任务应用标准算法时，该怎么办？在本节中，你将学习一种通过操作实物来发现算法的技术。

考虑以下任务：给定一个大小为偶数的列表，你需要交换其前半部分和后半部分。例如，如果列表包含以下八个数字

```
9 13 21 4 11 7 1 3
```

则应将其更改为

```
11 7 1 3 9 13 21 4
```

许多学生发现想出一个算法相当具有挑战性。他们可能知道需要一个循环，并意识到应该插入元素（第 6.2.2 节）或交换元素（第 6.3.8 节），但他们可能缺乏足够的直觉来绘制图表、描述算法或编写伪代码。

使用一系列硬币、扑克牌或玩具来可视化值列表。

发现算法的一种有用技术是操作实物。首先排列一些对象来表示列表。硬币、扑克牌或小玩具是不错的选择。这里我们排列八枚硬币：

![](img/750b92790cdabe8df976962ba8bc905d_333_1.png)

现在让我们退后一步，看看可以做什么来改变硬币的顺序。我们可以移除一枚硬币（第 6.2.4 节）：

![](img/750b92790cdabe8df976962ba8bc905d_333_2.png)

我们可以插入一枚硬币（第 6.2.2 节）：

![](img/750b92790cdabe8df976962ba8bc905d_333_3.png)

或者我们可以交换两枚硬币（第 6.3.8 节）。

![](img/750b92790cdabe8df976962ba8bc905d_334_0.png)

请立即排列一些硬币并尝试这三种操作，以便熟悉它们。

那么，这对我们解决问题（即交换列表的前半部分和后半部分）有什么帮助呢？

让我们通过将第一枚硬币与第五枚硬币交换来把第一枚硬币放到位。不过，作为 Python 程序员，我们会说我们交换了位置 0 和 4 的硬币：

![](img/750b92790cdabe8df976962ba8bc905d_334_1.png)

接下来，我们交换位置 1 和 5 的硬币：

![](img/750b92790cdabe8df976962ba8bc905d_334_2.png)

再交换两次，就完成了：

![](img/750b92790cdabe8df976962ba8bc905d_334_3.png)

现在一个算法变得清晰了：

```
i = 0
# ... (we'll think about that in a minute)
While (don't know yet)
  Swap elements at positions i and j
  i = i + 1
  j = j + 1
```

变量 j 从哪里开始？当我们有八枚硬币时，位置零的硬币被移动到位置 4。一般来说，它被移动到列表中间，即位置 length / 2。

我们需要进行多少次迭代？我们需要交换前半部分的所有硬币。也就是说，我们需要交换 length / 2 枚硬币。伪代码如下

```
i = 0
j = length / 2
While (i < length / 2)
  Swap elements at positions i and j
  i = i + 1
  j = j + 1
```

模拟伪代码执行是个好主意（参见第 4.2 节）。你可以使用回形针来标记变量 i 和 j 的位置。如果模拟成功，则我们知道伪代码中没有“离-by-one”错误。自查 29 要求你进行模拟，练习 P6.10 要求你将伪代码翻译为 Python。练习 R6.26 建议通过反复移除和插入硬币来交换列表两半的另一种算法。

> 你可以使用回形针作为位置标记或计数器。

许多人发现，操作实物比绘制图表或在脑中推演算法要不那么令人生畏。当你需要设计新算法时，不妨试一试！

以下是实现我们算法的完整程序：

## ch06/swaphaves.py

```
1 ##
2 # This program implements an algorithm that swaps the first and second halves of a list.
3 #
4
5 def main() :
6    values = [ 9, 13, 21, 4, 11, 7, 1, 3]
7    i = 0
8    j = len(values) // 2
9    while i < len(values) // 2 :
10       swap(values, i, j)
11       i = i + 1
12       j = j + 1
13
14 print(values)
15
16 # Swaps the elements of a list at given positions.
17 # param a the list
18 # param i the first position
19 # param j the second position
20 #
def swap(a, i, j) :
    temp = a[i]
    a[i] = a[j]
    a[j] = temp

# Start the program.
main()
```

- 29. 使用两个回形针指示 i 和 j 的位置，模拟本节开发的算法。解释为什么伪代码中没有越界错误。

- 30. 拿出一些硬币，使用两个回形针指示 i 和 j 的位置，模拟以下伪代码。

  ```
  i = 0
  j = length - 1
  While i < j
      Swap elements at positions i and j.
      Increment i.
      Increment j.
  ```

  该算法做什么？

- 31. 考虑重新排列列表中所有元素的任务，使偶数排在前面。否则，顺序无关紧要。例如，列表

  ```
  1 4 14 2 3 5 6 23
  ```

  可以重新排列为

  ```
  4 2 14 6 1 3 5 23
  ```

  使用硬币和回形针，通过交换元素发现解决此任务的算法，然后用伪代码描述它。

- 32. 为自查 31 的任务发现一种使用元素移除和插入而不是交换的算法。

- 33. 考虑第 4.5.3 节中查找输入序列中最大元素（而不是列表中最大元素）的算法。为什么从一副牌中选取扑克牌比将玩具士兵排成一列更能可视化该算法？

![](img/750b92790cdabe8df976962ba8bc905d_336_0.png)

- 34. 在 Python 中，可以使用切片运算符（专题 6.2）交换列表的两半：

  ```
  n = len(values)
  values = values[n // 2:] + values[:n // 2]
  ```

  比较使用此方法与第 6.6 节中使用的方法移动的元素数量。

- 35. 你可以通过操作实物来发现自查 34 的解决方案吗？





## 6.7 表格

你常常需要存储具有二维表格布局的值集合。此类数据集在金融和科学应用中很常见。由行和列组成的值的排列称为表，或矩阵。

![](img/750b92790cdabe8df976962ba8bc905d_337_0.png)

让我们探讨如何存储图 9 所示的示例数据：2010 年冬季奥运会花样滑冰比赛的奖牌数。

![](img/750b92790cdabe8df976962ba8bc905d_337_1.png)

| 国家 | 金牌 | 银牌 | 铜牌 |
|---|---|---|---|
| Canada | 1 | 0 | 1 |
| China | 1 | 1 | 0 |
| Germany | 0 | 0 | 1 |
| Korea | 1 | 0 | 0 |
| Japan | 0 | 1 | 0 |
| Russia | 0 | 1 | 1 |
| United States | 1 | 1 | 0 |

**图 9** 花样滑冰奖牌数

### 6.7.1 创建表格

Python 没有用于创建表的数据类型。但可以使用 Python 列表创建二维表格结构。以下是创建包含 7 行 3 列的表的代码，适合存储我们的奖牌数数据：

```
COUNTRIES = 7
MEDALS = 3

counts = [
    [ 1, 0, 1 ],
    [ 1, 1, 0 ],
    [ 0, 0, 1 ],
    [ 1, 0, 0 ],
    [ 0, 1, 0 ],
    [ 0, 1, 1 ],
    [ 1, 1, 0 ]
]
```

这将创建一个列表，其中每个元素本身也是另一个列表（参见图 10）。

有时，你可能需要创建一个太大而无法用字面量初始化的表。要创建这样的表，你需要多花些功夫。首先，创建一个用于存储各行的列表。

```
table = []
```

![](img/750b92790cdabe8df976962ba8bc905d_338_0.png)

然后，为表中的每一行使用复制（以列数为大小）创建一个新列表，并将其追加到行列表中：

```python
ROWS = 5
COLUMNS = 20
for i in range(ROWS) :
    row = [0] * COLUMNS
    table.append(row)
```

结果是一个包含 5 行 20 列的表。

### 6.7.2 访问元素

> 表中的单个元素通过两个索引值访问：`medalCount = counts[3][1]`，`table[1][j]`。

要访问表中的特定元素，需要在单独的括号中指定两个索引值，分别选择行和列（参见图 11）：`medalCount = counts[3][1]`

要访问表中的所有元素，需要使用两个嵌套循环。例如，以下循环打印 `counts` 的所有元素：

```python
for i in range(COUNTRIES) :
    # Process the ith row.
    for j in range(MEDALS) :
        # Process the jth column in the ith row.
        print("%8d " % counts[i][j], end="")
print() # Start a new line at the end of the row.
```

![](img/750b92790cdabe8df976962ba8bc905d_338_1.png)

### 6.7.3 定位邻近元素

一些处理表的程序需要定位与某个元素相邻的元素。此任务在游戏中尤为常见。图 13 显示了如何计算元素邻居的索引值。

例如，`counts[3][1]` 左右的邻居是 `counts[3][0]` 和 `counts[3][2]`。上下的邻居是 `counts[2][1]` 和 `counts[4][1]`。

在列表边界处计算邻居时需要小心。例如，`counts[0][1]` 没有上方的邻居。考虑计算元素 `count[i][j]` 上下邻居之和的任务。你需要检查该元素是否位于表的顶部或底部：

```
total = 0
if i > 0 :
    total = total + counts[i - 1][j]
if i < ROWS - 1 :
    total = total + counts[i + 1][j]
```

![](img/750b92790cdabe8df976962ba8bc905d_339_0.png)

图 12 表中的邻近位置

### 6.7.4 计算行和列总计

一项常见任务是计算行或列总计。在我们的示例中，行总计给出了特定国家获得的奖牌总数。

找到正确的索引值有点棘手，最好快速画个草图。要计算行 `i` 的总计，需要访问以下元素：

![](img/750b92790cdabe8df976962ba8bc905d_339_1.png)

可以看出，需要计算 `counts[i][j]` 的总和，其中 `j` 从 0 范围到 `MEDALS - 1`。以下循环计算总计：

```
total = 0
for j in range(MEDALS) :
    total = total + counts[i][j]
```

计算列总计类似。形成 `counts[i][j]` 的总和，其中 `i` 从 0 范围到 `COUNTRIES - 1`。

```
total = 0
for i in range(MEDALS) :
    total = total + counts[i][j]
```

![](img/750b92790cdabe8df976962ba8bc905d_340_0.png)

### 6.7.5 将表与函数一起使用

当将表传递给函数时，你需要恢复表的维度。如果 `values` 是一个表，那么

- `len(values)` 是行数。
- `len(values[0])` 是列数。

例如，以下函数计算表中所有元素的总和：

```
def sum(values) :
    total = 0
    for i in range(len(values)) :
        for j in range(len(values[0])) :
            total = total + values[i][j]
    return total
```

以下程序说明了如何处理表。该程序打印奖牌数和行总计。

### ch06/medals.py

```
##
# This program prints a table of medal winner counts with row totals.
#
#

MEDALS = 3
COUNTRIES = 7

# Create a list of country names.
countries = [ "Canada",
              "China",
              "Germany",
              "Korea",
              "Japan",
              "Russia",
              "United States" ]
# Create a table of medal counts.
counts = [
    [ 1, 0, 1 ],
    [ 1, 1, 0 ],
    [ 0, 0, 1 ],
    [ 1, 0, 0 ],
    [ 0, 1, 1 ],
    [ 0, 1, 1 ],
    [ 1, 1, 0 ]
]
# Print the table.
print("Country Gold Silver Bronze Total")
# Print countries, counts, and row totals.
for i in range(COUNTRIES) :
    print("%5s" % countries[i], end="")
# Print each row element and update the row total.
total = 0
for j in range(MEDALS) :
    print("%8d" % counts[i][j], end="")
    total = total + counts[i][j]
# Display the row total and print a new line.
print("%8d" % total)
```

程序运行

| 国家 | 金牌 | 银牌 | 铜牌 | 总计 |
| :--- | :--- | :--- | :--- | :--- |
| Canada | 1 | 0 | 1 | 2 |
| China | 1 | 1 | 0 | 2 |
| Germany | 0 | 0 | 1 | 1 |
| Korea | 1 | 0 | 0 | 1 |
| Japan | 0 | 1 | 1 | 2 |
| Russia | 0 | 1 | 1 | 2 |
| United States | 1 | 1 | 0 | 2 |

- 36. 创建表的以下代码有什么问题？
  `row = [0] * COLUMNS`
  `table = row * ROWS`

- 37. 创建表的以下代码有什么问题？
  `row = [0] * COLUMNS`
  `table = [row] * ROWS`

- 38. 如果对我们的示例数据求列总和，会得到什么结果？

- 39. 考虑一个用于棋盘游戏的 8 x 8 表。使用两个嵌套循环，初始化棋盘，使零和一交替出现，如同棋盘格一样：
  ```
  0 1 0 1 0 1 0 1
  1 0 1 0 1 0 1 0
  0 1 0 1 0 1 0 1
  1 0 1 0 1 0 1 0
  0 1 0 1 0 1 0 1
  1 0 1 0 1 0 1 0
  0 1 0 1 0 1 0 1
  1 0 1 0 1 0 1 0
  ```
  提示：检查 `i + j` 是否为偶数。

- 40. 创建一个表示井字棋棋盘的表。棋盘有三行三列，包含字符串 "x"、"o" 和 " "。

- 41. 编写一条赋值语句，在 Self Check 40 的井字棋棋盘右上角放置一个 "x"。

- 42. Self Check 40 的井字棋棋盘上，连接左上角和右下角的对角线上有哪些元素？

立即练习 现在你可以尝试本章末尾的练习：R6.28, P6.20, P6.21。

## 已解示例 6.2 世界人口表

![](img/750b92790cdabe8df976962ba8bc905d_342_0.png)

问题描述 考虑以下人口数据。

| 年份 | 1750 | 1800 | 1850 | 1900 | 1950 | 2000 | 2050 |
|---|---|---|---|---|---|---|---|
| 非洲 | 106 | 107 | 111 | 133 | 221 | 767 | 1766 |
| 亚洲 | 502 | 635 | 809 | 947 | 1402 | 3634 | 5268 |
| 澳大利亚 | 2 | 2 | 2 | 6 | 13 | 30 | 46 |
| 欧洲 | 163 | 203 | 276 | 408 | 547 | 729 | 628 |
| 北美洲 | 2 | 7 | 26 | 82 | 172 | 307 | 392 |
| 南美洲 | 16 | 24 | 38 | 74 | 167 | 511 | 809 |

你需要以表格形式打印数据，并添加列总计，显示给定年份的世界总人口。

- 步骤 1 首先，我们将任务分解为步骤：
  - 初始化表数据。
  - 打印表。
  - 计算并打印列总计。

步骤 2 将表初始化为行序列：

```
populations = [
    [ 106, 107, 111, 133, 221, 767, 1766 ],
    [ 502, 635, 809, 947, 1402, 3634, 5268 ],
```



```
[ 2, 2, 2, 6, 13, 30, 46 ],
[ 163, 203, 276, 408, 547, 729, 628 ],
[ 2, 7, 26, 82, 172, 307, 392 ],
[ 18, 24, 38, 74, 167, 311, 809 ]
]
```

## 步骤 3

要打印行标题，我们还需要一个大洲名称列表。请注意，它的行数与我们的表格相同。

```
continents = [
 "Africa",
 "Asia",
 "Australia",
 "Europe",
 "North America",
 "South America"
 ]
```

要打印一行，我们先打印大洲名称，然后打印所有列。这是通过两个嵌套循环实现的。外层循环打印每一行：

```
# Print population data.
for i in range(ROWS):
 # Print the ith row:
 print() # Start a new line at the end of the row.
```

要打印一行，我们先打印行标题，然后打印所有列：

```
print("%20s" % continents[i], end="")
for j in range(COLUMNS):
 print("%5d" % populations[i][j], end="")
```

## 步骤 4

要打印列总和，我们使用第 6.7.4 节中描述的算法。我们对每个列执行一次该计算。

```
for j in range(COLUMNS) :
 total = 0
 for i in range(ROWS) :
 total = total + populations[i][j]
print("%5d" % total, end="")
```

以下是完整程序：

# ch06/population.py

```
1 ##
2 # This program prints a table showing the world population growth over 300 years.
3 #
4 #
5 ROWS = 6
6 COLUMNS = 7
7 #
8 # Initialize the populations table.
9 populations = [
10 [ 106, 107, 111, 133, 221, 767, 1766 ],
11 [ 507, 635, 809, 947, 1402, 3634, 5268 ],
12 [ 2, 2, 2, 6, 13, 30, 46 ],
13 [ 163, 203, 276, 408, 547, 729, 628 ],
14 [ 2, 7, 26, 82, 172, 307, 392 ],
15 [ 18, 24, 38, 74, 167, 311, 809 ]
16 ]
17
```

```
# Define a list of continent names.
continents = [
    "Africa",
    "Asia",
    "Australia",
    "Europe",
    "North America",
    "South America"
]

# Print the table header.
print("Year 1750 1800 1850 1900 1950 2000 2050")

# Print population data.
for i in range(ROWS) :
    # Print the ith row.
    print("%20s" % continents[i], end="")
    for j in range(COLUMNS) :
        print("%5d" % populations[i][j], end="")

    print()    # Start a new line at the end of the row.

# Print column totals.
print("World", end="")
for j in range(COLUMNS) :
    total = 0
    for i in range(ROWS) :
        total = total + populations[i][j]

    print("%5d" % total, end="")

print()
```

## 程序运行

| 年份 | 1750 | 1800 | 1850 | 1900 | 1950 | 2000 | 2050 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 非洲 | 106 | 107 | 111 | 133 | 221 | 767 | 1766 |
| 亚洲 | 507 | 635 | 809 | 947 | 1402 | 3634 | 5268 |
| 澳大利亚 | 2 | 2 | 2 | 6 | 13 | 30 | 46 |
| 欧洲 | 163 | 203 | 276 | 408 | 547 | 729 | 628 |
| 北美洲 | 2 | 7 | 26 | 82 | 172 | 307 | 392 |
| 南美洲 | 18 | 24 | 38 | 74 | 167 | 311 | 809 |
| 世界 | 798 | 978 | 1262 | 1650 | 2522 | 5778 | 8909 |

## 行长度可变的表格

本节使用的表格中，所有行的长度都相同。但是，也可以创建行长度可变的表格。例如，你可以创建一个呈三角形的表格，如下所示：

![](img/750b92790cdabe8df976962ba8bc905d_344_0.png)

```
b[0][0]
b[1][0] b[1][1]
b[2][0] b[2][1] b[2][2]
```

要创建这样的表格，必须在循环中使用列表复制（参见图 13）。

```
b = [ ]
for i in range(3) :
    b.append([0] * (i + 1))
```

你可以使用 `b[i][j]` 访问每个列表元素。表达式 `b[i]` 选择第 `i` 行，`[j]` 运算符选择该行中的第 `j` 个元素。

请注意，行数为 `len(b)`，第 `i` 行的长度为 `len(b[i])`。例如，以下循环对打印一个不规则表格：

```
for i in range(len(b)) :
    for j in range(len(b[i])) :
        print(b[i][j], end=" ")
    print()
```

如果不需要行和列索引值，可以直接遍历行和元素：

```
for row in b :
    for element in row :
        print(element, end=" ")
    print()
```

自然，这样的“不规则”表格并不常见。

![](img/750b92790cdabe8df976962ba8bc905d_345_0.png)

### 图 13 三角形表格

## 已解示例 6.3 绘制正多边形

正多边形是指所有边长相等、所有内角相等且小于 180 度的多边形。你可能知道特定尺寸的正多边形的常用名称：等边三角形、正方形、正五边形、正六边形、正七边形、正八边形。

![](img/750b92790cdabe8df976962ba8bc905d_345_1.png)

**问题描述** 开发一个图形程序，在窗口中心绘制用户指定边数的正多边形。你的程序应允许用户反复绘制新多边形，直到他们希望退出。

### 步骤 1 理解绘图任务

该问题可分解为两个独立任务。首先，给定顶点列表，能够绘制任意多边形很有用。从每个顶点向下一个顶点绘制线段，然后通过从最后一个顶点向第一个顶点绘制线段来闭合多边形。

要在画布上绘制给定边数的正多边形，必须确定如何计算多边形的顶点。正多边形可以内接于一个圆，使得每个顶点都位于圆上。

![](img/750b92790cdabe8df976962ba8bc905d_346_0.png)

如果多边形的中心（与圆心相同）位于原点，则顶点的 `x` 和 `y` 坐标可以使用极坐标计算。

![](img/750b92790cdabe8df976962ba8bc905d_346_1.png)

我们可以先在 `x` 轴上定义第一个顶点（其中 `α = 0`），然后通过将角度增加相邻顶点之间的夹角（`Δ`）来计算每个后续顶点。下面展示了多边形前三个顶点的计算，其中 `Δ` 等于 360 度除以边数。请注意，这些除法计算出的坐标值是浮点数，在用于绘制多边形之前必须四舍五入为整数。

![](img/750b92790cdabe8df976962ba8bc905d_346_2.png)

### 步骤 2 进行逐步细化

我们将使用逐步细化的过程来解决这个问题。从高层次来看，只涉及几个步骤。

- **创建并配置图形窗口**
- **重复直到用户退出**
- **获取多边形的边数。**
- **清除画布。**
- **构建正多边形。**
- **绘制多边形。**

我们可以将获取边数、构建多边形和绘制多边形的任务分别拆分为函数 `getNumberSides`、`buildRegularPolygon` 和 `drawPolygon`。解决此问题的主函数如下：

```
WIN_SIZE = 400
POLY_RADIUS = 150
POLY_OFFSET = WIN_SIZE // 2 - POLY_RADIUS
```

```
def main():
    win = GraphicsWindow(WIN_SIZE, WIN_SIZE)
    canvas = win.canvas()
    canvas.setOutline("blue")
    numSides = getNumberSides()
    while numSides != 0:
        canvas.clear()
        polygon = buildRegularPolygon(POLY_OFFSET, POLY_OFFSET, numSides, POLY_RADIUS)
        drawPolygon(polygon, canvas)
        numSides = getNumberSides()
```

### 步骤 3 询问用户边数

当我们提示用户输入多边形的边数时，也可以询问他们是否要退出。该函数的代码如下所示。

```
## Obtain from the user the number of sides for the polygon.
# @return the number of sides >= 3 or 0 if the user wishes to quit
#
def getNumberSides():
    numSides = int(input("Enter number of sides (>= 3) for the polygon or 0 to quit: "))
    while numSides < 3 and numSides != 0:
        print("Error! The number of sides must be 3 or greater.")
        numSides = int(input("Enter number of sides (>= 3) for the polygon or 0 to quit: "))
    return numSides
```

### 步骤 4 构建并绘制正多边形

首先考虑绘制任意多边形的任务。多边形由一组点指定。每个点都有 `x` 和 `y` 坐标，我们将其表示为长度为 2 的列表。

![](img/750b92790cdabe8df976962ba8bc905d_347_0.png)

要绘制多边形，调用者必须构建这种形式的顶点列表，并将其传递给 `drawPolygon` 函数：

```
vertexList = [x1, y1], [x2, y2], [x3, y3], [x4, y4], [x5, y5], [x6, y6]
```

该函数的代码绘制 `n – 1` 条线段，将每个点与其后继点连接。然后绘制另一条线段，将最后一个点与初始点连接。

```
def drawPolygon(vertexList, canvas):
    last = len(vertexList) - 1
    for i in range(last):
        start = vertexList[i]
        end = vertexList[i + 1]
        canvas.drawLine(start[0], start[1], end[0], end[1])
    start = vertexList[last]
    end = vertexList[0]
    canvas.drawLine(start[0], start[1], end[0], end[1])
```





现在让我们继续介绍构建正多边形的函数。我们允许用户指定边界正方形左上角的位置以及所需的半径。

使用第 1 步中的方程计算的顶点假设多边形以原点为中心。要在左上角位于 (x, y) 的边界正方形内绘制多边形，顶点需要进行如下偏移：

```
xOffset = x + radius
yOffset = y + radius
```

现在，可以计算顶点并将其保存在列表中。

该任务的函数如下所示。请注意，在计算每个坐标时，必须使用 round 函数将其转换为整数。此外，三角函数要求角度以弧度指定。我们使用 radians 函数将角度转换为弧度。该函数以及 sin 和 cos 都定义在 math 模块中。

```
## Computes and builds a list of vertices for a regular convex polygon as
## defined within a bounding square.
## @param x the x-coordinate of the upper-left corner of the bounding square
## @param y the y-coordinate of the upper-left corner of the bounding square
## @param sides the number of sides for the polygon
## @param radius the radius of regular polygon
## @return the list of vertices stored in the format [[x1, y1], ... [xn, yn]]
##
def buildRegularPolygon(x, y, sides, radius) :
    xOffset = x + radius
    yOffset = y + radius
    angle = 0.0
    angleInc = radians(360 / sides)
    vertexList = [ ]
    for i in range(sides) :
        xVertex = xOffset + radius * cos(angle)
        yVertex = yOffset + radius * sin(angle)
        vertexList.append([round(xVertex), round(yVertex)])
        angle = angle + angleInc
    return vertexList
```

第 5 步 将所有函数放入单个 Python 源文件中。

完整程序请参见源代码中的 ch06/drawPoly.py。

## 使用列表收集值。

- 列表是存储值序列的容器。
- 列表中的每个单独元素都通过整数索引 i 使用 list[i] 表示法访问。
- 列表索引必须至少为零且小于列表中的元素数量。
- 如果提供无效的列表索引，会发生越界错误，这可能导致程序终止。
- 可以遍历列表的索引值或元素。
- 列表引用指定列表的位置。复制引用会得到指向同一列表的第二个引用。

![](img/750b92790cdabe8df976962ba8bc905d_348_0.png)

## 了解并使用列表的内置操作。

![](img/750b92790cdabe8df976962ba8bc905d_349_0.png)

- 使用 insert 方法在列表的任何位置插入新元素。
- `in` 运算符测试元素是否包含在列表中。
- 使用 pop 方法从列表的任何位置删除元素。
- 使用 remove 方法按值从列表中删除元素。
- 可以使用加号 (+) 运算符连接两个列表。
- 使用 list() 函数将一个列表的元素复制到新列表中。
- 使用切片运算符 (:) 提取子列表或子字符串。

![](img/750b92790cdabe8df976962ba8bc905d_349_1.png)

## 了解并使用常见列表算法。

- 分隔元素时，不要在第一个元素前放置分隔符。
- 线性搜索按顺序检查元素，直到找到匹配项。
- 交换两个元素时使用临时变量。

## 实现处理列表的函数。

- 列表可以作为函数参数和返回值出现。
- 使用列表参数调用函数时，函数接收的是列表引用，而不是列表的副本。
- 元组是作为用括号括起来的逗号分隔序列创建的。

## 组合和调整算法以解决编程问题。

- 通过组合基本操作和算法，可以解决复杂的编程任务。
- 应熟悉基本算法的实现，以便能够对其进行调整。

## 通过操作物理对象发现算法。

![](img/750b92790cdabe8df976962ba8bc905d_349_2.png)

- 使用一系列硬币、扑克牌或玩具来可视化值列表。
- 可以使用回形针作为位置标记或计数器。

## 使用表格存储按行和列排列的数据。

- 表格中的单个元素通过两个索引值 `table[i][j]` 访问。

![](img/750b92790cdabe8df976962ba8bc905d_349_3.png)

## 复习问题

### R6.1 给定列表 values = [ ]，编写代码用下面的每组数字填充列表。
a. 1 2 3 4 5 6 7 8 9 10
b. 0 2 4 6 8 10 12 14 16 18 20
c. 1 4 9 16 25 36 49 64 81 100
d. 0 0 0 0 0 0 0 0 0 0
e. 1 4 9 16 9 7 4 9 11
f. 0 1 0 1 0 1 0 1 0 1
g. 0 1 2 3 4 0 1 2 3 4

### R6.2 考虑以下列表：

a = [1, 2, 3, 4, 5, 4, 3, 2, 1, 0]

以下每个循环完成后 total 的值是多少？

a. total = 0
   for i in range(10) :
       total = total + a[i]
   
b. total = 0
   for i in range(0, 10, 2) :
       total = total + a[i]
   
c. total = 0
   for i in range(1, 10, 2) :
       total = total + a[i]
   
d. total = 0
   for i in range(2, 11) :
       total = total + a[i]
   
e. total = 0
   i = 1
   while i < 10 :
       total = total + a[i]
       i = 2 * i
   
f. total = 0
   for i in range(9, -1, -1) :
       total = total + a[i]
   
g. total = 0
   for i in range(9, -1, -2) :
       total = total + a[i]
   
h. total = 0
   for i in range(0, 10) :
       total = a[i] - total

### R6.3 描述三种不使用 list() 函数复制列表的不同方法。

### R6.4 考虑以下列表：

a = [1, 2, 3, 4, 5, 4, 3, 2, 1, 0]

以下每个循环完成后列表的内容是什么？（每个部分都假设列表包含原始值。）

a. for i in range(1, 10) :
       a[i] = a[i - 1]
   
b. for i in range(9, 0, -1) :
       a[i] = a[i - 1]
   
c. for i in range(9) :
       a[i] = a[i + 1]
   
d. for i in range(8, -1, -1) :
       a[i] = a[i + 1]

e. for i in range(1, 10) :
   a[i] = a[i] + a[i - 1]

f. for i in range(1, 10, 2) :
   a[i] = 0

g. for i in range(5) :
   a[i + 5] = a[i]

h. for i in range(1, 5) :
   a[i] = a[9 - i]

### R6.5 编写一个循环，用 1 到 100 之间的十个随机数填充列表 values。编写两个嵌套循环的代码，用 1 到 100 之间的十个不同随机数填充 values。

### R6.6 编写 Python 代码，用一个循环同时计算列表的最大值和最小值。

### R6.7 以下每个代码段有什么问题？
a. values = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]
   for i in range(1, 11) :
       values[i] = i + 1
b. values = []
   for i in range(len(values)) :
       values[i] = i + 1

### R6.8 编写 for 循环，遍历列表的元素而不使用 range 函数，以完成以下任务。
a. 在一行中打印列表的所有元素，用空格分隔。
b. 计算列表中所有元素的乘积。
c. 统计列表中有多少个元素为负数。

### R6.9 什么是列表索引？合法的索引值是什么？什么是越界错误？

### R6.10 编写一个包含越界错误的程序。运行该程序。在你的计算机上会发生什么情况？

### R6.11 编写一个循环读取十个数字，并编写第二个循环以相反于输入顺序的顺序显示它们。

### R6.12 对于以下列表操作，提供函数的头部和函数注释。不要实现这些函数。
a. 将元素按降序排序。
b. 打印所有元素，用给定字符串分隔。
c. 统计小于给定值的元素个数。
d. 删除所有小于给定值的元素。
e. 将所有小于给定值的元素放入另一个列表中。

### R6.13 使用给定示例跟踪第 6.3.3 节中循环的流程。显示两列，一列为 i 的值，一列为输出。

### R6.14 跟踪第 6.3.5 节中循环的流程，其中 values 包含元素 80 90 100 120 110。显示 pos 和 found 两列。当 values 包含元素 80 90 120 70 时，重复跟踪。





## R6.15

Consider the following loop for collecting all elements that match a condition; in this case, that the element is larger than 100.

```
matches = []
for element in values :
    if element > 100 :
        matches.append(element)
```

Trace the flow of the loop, where values contains the elements 110 90 100 120 80. Show two columns, for element and matches.

## R6.16

Trace the algorithm for removing an element described in Section 6.3.7. Use a list values with elements 110 90 100 120 80, and remove the element at index 2.

## R6.17

Give pseudocode for an algorithm that rotates the elements of a list by one position, moving the initial element to the end of the list, like this:

| 2 | 3 | 5 | 7 | 11 | 13 |
|---|---|---|---|---|---|
| 3 | 5 | 7 | 11 | 13 | 2 |

## R6.18

Give pseudocode for an algorithm that removes all negative values from a list, preserving the order of the remaining elements.

## R6.19

Suppose values is a sorted list of integers. Give pseudocode that describes how a new value can be inserted in its proper position so that the resulting list stays sorted.

## R6.20

A run is a sequence of adjacent repeated values. Give pseudocode for computing the length of the longest run in a list. For example, the longest run in the list with elements

1 2 5 5 3 1 2 4 3 2 2 2 3 6 5 6 5 3 1

has length 4.

## R6.21

What is wrong with the following function that aims to fill a list with random numbers?

```
def fillWithRandomNumbers(values) :
    numbers = []
    for i in range(len(values)) :
        values[i] = random.random()
    values = numbers
```

## R6.22

You are given two lists denoting x- and y-coordinates of a set of points in the plane. For plotting the point set, we need to know the x- and y-coordinates of the smallest rectangle containing the points.

How can you obtain these values from the fundamental algorithms in Section 6.3?

![](img/750b92790cdabe8df976962ba8bc905d_352_0.png)

## R6.23

Solve the problem described in How To 6.1 by sorting the list first. How do you need to modify the algorithm for computing the total?

## R6.24

Solve the task described in Section 6.6 using an algorithm that removes and inserts elements instead of switching them. Write the pseudocode for the algorithm, assuming that methods for removal and insertion exist. Act out the algorithm with a sequence of coins and explain why it is less efficient than the swapping algorithm developed in Section 6.6.

## R6.25

Develop an algorithm for finding the most frequently occurring value in a list of numbers. Use a sequence of coins. Place paper clips below each coin that count how many other coins of the same value are in the sequence. Give the pseudocode for an algorithm that yields the correct answer, and describe how using the coins and paper clips helped you find the algorithm.

## R6.26

How do you perform the following tasks with lists in Python?
- a. Test that two lists contain the same elements in the same order.
- b. Copy one list to another.
- c. Fill a list with zeroes, overwriting all elements in it.
- d. Remove all elements from a list.

## R6.27

True or false?
- a. List index values must be integers.
- b. Lists can change their size, getting larger or smaller.
- c. A function cannot return a list.
- d. All elements of a list are of the same type.
- e. Lists cannot contain strings as elements.
- f. A function cannot change the length of a list argument.

## R6.28

Write Python statements for performing the following tasks with a table of n rows and n columns.
- Initialize the table with zeroes.
- Fill all entries with ones.
- Fill elements alternately with zeroes and ones in a checkerboard pattern.
- Fill only the elements in the top and bottom row with zeroes.
- Fill only the elements in the left and right column with ones.
- Compute the sum of all elements.
- Print the table.

## PROGRAMMING EXERCISES

## P6.1

Write a program that initializes a list with ten random integers and then prints four lines of output, containing
- Every element at an even index.
- Every even element.
- All elements in reverse order.
- Only the first and last element.

## P6.2

Write a program that reads numbers and adds them to a list if they aren't already contained in the list. When the list contains ten numbers, the program displays the contents and quits.

## P6.3

Write a program that adds all numbers from 2 to 10,000 to a list. Then remove the multiples of 2 (but not 2), multiples of 3 (but not 3), and so on, up to the multiples of 100. Print the remaining values.

## P6.4

Write list functions that carry out the following tasks for a list of integers. For each function, provide a test program.
- a. Swap the first and last elements in the list.
- b. Shift all elements by one to the right and move the last element into the first position. For example, 1 4 9 16 25 would be transformed into 25 1 4 9 16.
- c. Replace all even elements with 0.
- d. Replace each element except the first and last by the larger of its two neighbors.
- e. Remove the middle element if the list length is odd, or the middle two elements if the length is even.
- f. Move all even elements to the front, otherwise preserving the order of the elements.
- g. Return the second-largest element in the list.
- h. Return true if the list is currently sorted in increasing order.
- i. Return true if the list contains two adjacent duplicate elements.
- j. Return true if the list contains duplicate elements (which need not be adjacent).

## P6.5

Modify the largest.py program in Section 6.3 to mark both the smallest and the largest elements.

## P6.6

Write a function sumWithoutSmallest that computes the sum of a list of values, except for the smallest one, in a single loop. In the loop, update the sum and the smallest value. After the loop, return the difference.

## P6.7

Write a function removeMin that removes the minimum value from a list without using the min function or remove method.

## P6.8

Compute the alternating sum of all elements in a list. For example, if your program reads the input

1 4 9 16 9 7 4 9 11

then it computes

1 - 4 + 9 - 16 + 9 - 7 + 4 - 9 + 11 = -2

## P6.9

Write a function that reverses the sequence of elements in a list. For example, if you call the function with the list

1 4 9 16 9 7 4 9 11

then the list is changed to

11 9 4 7 9 16 9 4 1

## P6.10

Write a function that implements the algorithm developed in Section 6.6.

## P6.11

Write a function def equals(a, b) that checks whether two lists have the same elements in the same order.

## P6.12

Write a function

def sameSet(a, b)

that checks whether two lists have the same elements in some order, ignoring duplicates. For example, the two lists 1 4 9 16 9 7 4 9 11 and 11 11 7 9 16 4 1 would be considered identical. You will probably need one or more helper functions.

## P6.13

Write a function

```
def sameElements(a, b)
```

that checks whether two lists have the same elements in some order, with the same multiplicities. For example, 1 4 9 16 9 7 4 9 11 and 11 1 4 9 16 9 7 4 9 would be considered identical, but 1 4 9 16 9 7 4 9 11 and 11 11 7 9 16 4 1 4 9 would not. You will probably need one or more helper functions.

## P6.14

A run is a sequence of adjacent repeated values. Write a program that generates a sequence of 20 random die tosses in a list and that prints the die values, marking the runs by including them in parentheses, like this: 1 2 (5 5) 3 1 2 4 3 (2 2 2 2) 3 6 (5 5) 6 3 1

Use the following pseudocode:

```
Set a boolean InRun to false.
For each valid index I in the list
If InRun
If values[I] is different from the preceding value
Print(")").
InRun = false.
If not InRun
If values[I] is the same as the following value
Print("(").
InRun = true.
Print values[I].
If InRun, print(")").
```

## P6.15

Write a program that generates a sequence of 20 random die tosses in a list and that prints the die values, marking only the longest run, like this: 1 2 5 5 3 1 2 4 3 (2 2 2 2) 3 6 5 5 6 3 1

If there is more than one run of maximum length, mark the first one.





### P6.16
编写一个程序，在列表中生成0到99之间的20个随机值序列，打印该序列，对其排序，并打印排序后的序列。使用列表的排序方法。

### P6.17
编写一个程序，生成1到10的十个随机排列。要生成随机排列，你需要用1到10的数字填充列表，使列表中没有两个条目内容相同。你可以通过暴力法来做，即生成随机值，直到得到一个尚未在列表中的值。但这效率低下。相反，请遵循以下算法。

创建一个种子列表，并用1到10的数字填充它。
重复10次
从种子列表中选取一个随机元素。
将其移除并追加到排列列表中。

### P6.18
一项研究得出的事实是，洗手间里的男性通常倾向于最大化与已占用隔间的距离，方法是占据最长空闲位置序列的中间位置。

例如，考虑十个隔间都空着的情况。

----------

第一位访客将占据中间位置：

--- x ----

下一位访客将位于左侧空闲区域的中间。

-- x - x ----

编写一个程序，读取隔间数量，然后在隔间逐一被占用时，按上述格式打印图表。提示：使用布尔值列表来指示隔间是否被占用。

### P6.19
在此作业中，你将模拟保加利亚纸牌游戏。游戏开始时有45张牌。（不一定是扑克牌。未标记的索引卡同样适用。）随机将它们分成若干堆，每堆大小随机。例如，你可能从大小为20、5、1、9、10的牌堆开始。每一轮，你从每堆中取一张牌，用这些牌组成一新牌堆。例如，示例起始配置将转换为大小为19、4、8、9、5的牌堆。当牌堆大小为1、2、3、4、5、6、7、8、9（任意顺序）时，纸牌游戏结束。（可以证明，你总是会得到这样的配置。）

在你的程序中，生成一个随机起始配置并打印它。然后不断应用纸牌步骤并打印结果。当达到纸牌最终配置时停止。

### P6.20 魔方阵。
如果一个n×n矩阵填充了数字1、2、3、...、n²，且每行、每列和两条对角线上的元素之和相同，则称为魔方阵。

| 16 | 3 | 2 | 13 |
| 5 | 10 | 11 | 8 |
| 9 | 6 | 7 | 12 |
| 4 | 15 | 14 | 1 |

编写一个程序，从键盘读取16个值，并测试它们放入4×4表格时是否构成魔方阵。你需要测试两个特性：

- 1. 用户输入中是否包含每个数字1、2、...、16？
- 2. 当数字放入方阵时，行、列和对角线的和是否相等？

### P6.21
实现以下算法来构建奇数阶n×n魔方阵；该算法仅在n为奇数时有效。

```
Set row = n - 1, column = n / 2.
For k = 1 ... n * n
  Place k at [row][column].
  Increment row and column.
  If the row or column is n, replace it with 0.
  If the element at [row][column] has already been filled
    Set row and column to their previous values.
    Decrement row.
```

如果你遵循此算法，将得到的5×5方阵如下：

| 11 | 18 | 25 | 2 | 9 |
| 10 | 12 | 19 | 21 | 3 |
| 4 | 6 | 13 | 20 | 22 |
| 23 | 5 | 7 | 14 | 16 |
| 17 | 24 | 1 | 8 | 15 |

编写一个程序，输入为数字n，如果n为奇数，则输出n阶魔方阵。

### P6.22
编写一个函数，计算表格元素在图12所示八个方向上的邻居平均值。

```
def neighborAverage(values, row, column)
```

但是，如果元素位于表格边界，则只包括表格内的邻居。例如，如果row和column都为0，则只有三个邻居。

### P6.23
编写一个程序，读取一系列输入值，并使用星号显示这些值的条形图，如下所示：

```
****************
****************
****************
****************
****************
****************
****************
****************
****************
****************
```

你可以假设所有值均为正数。首先找出最大值。该值的条形应使用40个星号绘制。较短的条形应按比例使用较少的星号。

### P6.24
改进练习P6.23的程序，使其在数据集包含负值时也能正确工作。

### P6.25
通过为每个条形添加标题来改进练习P6.23的程序。提示用户输入标题和数据值。输出应如下所示：
埃及 ********************************
法国 ********************************
日本 ********************************
乌拉圭 ********************************
瑞士 ********************************

### P6.26
剧院座位图被实现为票价表，如下所示：

| 10 | 10 | 10 | 10 | 10 | 10 | 10 | 10 | 10 | 10 |
| 10 | 10 | 10 | 10 | 10 | 10 | 10 | 10 | 10 | 10 |
| 10 | 10 | 10 | 10 | 10 | 10 | 10 | 10 | 10 | 10 |
| 10 | 10 | 20 | 20 | 20 | 20 | 20 | 20 | 10 | 10 |
| 10 | 20 | 20 | 20 | 20 | 20 | 20 | 20 | 10 | 10 |
| 10 | 20 | 20 | 20 | 20 | 20 | 20 | 20 | 10 | 10 |
| 20 | 30 | 30 | 40 | 40 | 30 | 30 | 30 | 20 | 20 |
| 30 | 30 | 30 | 40 | 50 | 40 | 30 | 30 | 20 | 20 |
| 30 | 40 | 50 | 50 | 50 | 50 | 50 | 50 | 40 | 30 |

编写一个程序，提示用户选择座位或票价。通过将价格改为0来标记已售出的座位。当用户指定座位时，确保其可用。当用户指定价格时，查找任何具有该价格的座位。

![](img/750b92790cdabe8df976962ba8bc905d_358_0.png)

### P6.27
编写一个程序来玩井字棋。井字棋游戏在3×3网格上进行，如右侧照片所示。游戏由两名玩家进行，轮流下棋。第一名玩家用圆圈标记，第二名玩家用叉号标记。首先形成水平、垂直或对角线三个标记序列的玩家获胜。你的程序应绘制游戏棋盘，询问用户下一个标记的坐标，在每次成功移动后更换玩家，并宣布获胜者。

![](img/750b92790cdabe8df976962ba8bc905d_358_1.png)

### P6.28
编写一个函数
def appendList(a, b)
将一个列表追加到另一个列表之后。例如，如果a是
1 4 9 16
而b是
9 7 4 9 11
则append返回一个包含值
1 4 9 16 9 7 4 9 11
的新列表。

### P6.29
编写一个函数
def merge(a, b)
合并两个列表，交替取用两个列表的元素。如果一个列表比另一个短，则交替直到无法继续，然后追加较长列表的剩余元素。例如，如果a是
1 4 9 16
而b是
9 7 4 9 11
则merge返回一个包含值
1 9 4 7 9 4 16 9 11
的新列表。

### P6.30
编写一个函数

```
def mergeSorted(a, b):
```

合并两个已排序列表，生成一个新的已排序列表。为每个列表保留一个索引，指示已处理的部分。每次，从任一列表中追加最小的未处理元素，然后推进索引。例如，如果a是

```
1 4 9 16
and b is
4 7 9 9 11
```

则mergeSorted返回一个包含值

```
1 4 4 7 9 9 9 11 16
```

的新列表。

### Business P6.31
一家宠物店希望在客户购买一只或多只宠物以及至少五件其他商品时给予折扣。折扣等于其他商品（不包括宠物）成本的20%。

实现一个函数

```
def discount(prices, isPet, nItems)
```

该函数接收特定销售的信息。对于第i件商品，prices[i]是折扣前的价格，如果商品是宠物，则isPet[i]为真。

编写一个程序，提示收银员输入每个价格，然后输入Y表示宠物或N表示其他商品。使用-1作为哨兵价格。将输入保存在列表中。调用你实现的函数，并显示折扣。

![](img/750b92790cdabe8df976962ba8bc905d_359_0.png)

### Business P6.32
一家超市希望奖励每天的最佳顾客，在超市屏幕上显示顾客姓名。为此，顾客的购买金额存储在一个列表中，顾客姓名存储在对应的列表中。

实现一个函数

```
def nameOfBestCustomer(sales, customers)
```

返回销售额最大的顾客姓名。

编写一个程序，提示收银员输入所有价格和姓名，将它们添加到两个列表中，调用你实现的函数，并显示结果。使用0作为哨兵价格。





### Business P6.33

改进练习 P6.32 的程序，使其显示最佳客户，即销售额最大的前 topn 个客户，其中 topn 是程序用户提供的值。实现函数 def nameOfBestCustomers(sales, customers, topn) 如果客户数量少于 topn，则包含所有客户。

### Science P6.34

声音可以由一组“样本值”表示，这些值描述了某一时刻声音的强度。程序 ch06/soundeffect.py 读取声音文件（WAV 格式），调用 process 函数处理样本值，并保存声音文件。你的任务是通过引入回声来实现 process 函数。对于每个声音值，加上 0.2 秒前的值。缩放结果，使得没有值大于 32767。

![](img/750b92790cdabe8df976962ba8bc905d_360_0.png)

### Science P6.35

给定一个表格，其中包含正方形不同地点的地形高度值。编写函数 def floodMap(heights, waterLevel) 打印洪水图，显示如果水位为给定值，地形中哪些点会被淹没。在洪水图中，每个被淹没的点打印一个 *，每个未被淹没的点打印一个空格。以下是示例地图：

```
* * * * * * * * * *
* * * * * * * * * *
* * * * * * * * * *
* * * * * * * * * *
* * * * * * * * * *
* * * * * * * * * *
* * * * * * * * * *
* * * * * * * * * *
* * * * * * * * * *
* * * * * * * * * *
* * * * * * * * * *
* * * * * * * * * *
* * * * * * * * * *
* * * * * * * * * *
* * * * * * * * * *
* * * * * * * * * *
* * * * * * * * * *
* * * * * * * * * *
* * * * * * * * * *
* * * * * * * * * *
```

然后编写一个程序，读取一百个地形高度值，并显示当水位从地形最低点以十个步骤增加到最高点时，地形是如何被淹没的。

![](img/750b92790cdabe8df976962ba8bc905d_360_1.png)

### Science P6.36

实验样本值通常需要平滑处理。一种简单的方法是用列表中每个值与其两个相邻值的平均值（如果在列表两端，则为一个相邻值）来替换该值。实现函数 def smooth(values, size) 执行此操作。你的解决方案不应创建另一个列表。

### Science P6.37

修改 ch06/animation.py 程序以显示动画正弦波。在第 i 帧中，将正弦波移动 5 x i 度。

## Science P6.38

编写一个程序，模拟质量为 m 的物体连接到振荡弹簧上的运动。当弹簧从其平衡位置位移 x 时，胡克定律指出回复力为 F = -kx，其中 k 是取决于弹簧的常数。（本模拟使用 10 N/m。）从给定位移 x（例如，0.5 米）开始。将初始速度 v 设置为 0。使用 1 kg 的质量，根据牛顿定律（F = ma）和胡克定律计算加速度 a。使用小时间间隔 Δt = 0.01 秒。更新速度——它变化 a * Δt。更新位移——它变化 v * Δt。每十次迭代，将弹簧位移绘制为条形，其中 1 像素代表 1 厘米。使用第 2.6 节中的技术创建图像。

![](img/750b92790cdabe8df976962ba8bc905d_361_0.png)

![](img/750b92790cdabe8df976962ba8bc905d_361_1.png)

## 自检问题答案

- 1. primes = [2, 3, 5, 7, 11]
- 2. 2, 3, 5, 3, 2
- 3. 3, 4, 6, 8, 12
- 4. values[0] = 10 values[9] = 10 or better: values[len(values) - 1] = 10
- 5. words = ["Yes", "No"]
- 6. 不。因为你不存储这些值，所以需要在读取时打印它们。但在看到所有值之前，你不知道在哪里添加 <=。
- 7. ["Sue", "Fritz", "Lee"]
- 8. while element in values : values.remove(element)
- 9. 不。例如，如果 a = [1, 1] 且 b = [1, 1, 1]，则它们不相等。但是，如果 a 和 b 具有相同的长度，则它们必须相等。
- 10. 第一个是列表 [2, 2, 2]，第二个是列表 [3, 3]。
- 11. 用空列表连接：copy = [] + original
- 12. sum(values)/len(values)
- 13. 20 <= largest value 10 20 <= largest value
- 14. count = 0 for x in values : if x == 0 : count = count + 1
- 15. 如果 values 的所有元素都是负数，则结果将错误地计算为 0。
- 16. for i in range(len(values)) : print(values[i], end="") if i < len(values) - 1 : print(" ")

现在你知道为什么我们要以另一种方式设置循环了：

- 17. 如果列表没有元素，则程序会因异常终止。
- 18. 当按逆序访问元素时，删除匹配项时没有特殊情况。例如 i = len(words) - 1 while i > 0 : if len(words[i]) < 4 : words.pop(i) i = i - 1

```
numbers = squares(5)
```

```
def fill(values, value) :
    for i in range(len(values)) :
        values[i] = value
```

该函数返回一个长度由第一个参数给出的列表。列表填充了 0 到 n 之间的随机整数。

scores 的内容保持不变。reverse 函数返回一个包含反转数字的新列表。

| values | result | i |
|---|---|---|
| [1, 4, 9] | [] | 0 |
| [0] | | Y |
| [9, 4] | 2 | |

使用 min 和 index：

```
smallest = min(values)
pos = values.index(min(values))
values[pos] = 0
```

与前一节示例中一样，查找最小值的算法可以修改为返回位置。

查找最小值。
计算总和。
减去最小值。

使用计算匹配项的算法（第 6.3.6 节）两次，一次用于计算正值，一次用于计算负值。

```
flag = True
for i in range(len(values)) :
    if values[i] > 0 :
        if flag :
            flag = False
        else :
            print(", ", end="")
    print(values[i], end="")
```

请注意，你不再可以使用 i > 0 作为打印分隔符的标准。

使用算法将所有正元素收集到列表中，然后使用第 6.3.3 节的算法打印匹配项列表。

i 的回形针假设位置 0、1、2、3。当 i 递增到 4 时，条件 i < length / 2 变为假，循环结束。

同样，j 的回形针假设位置 4、5、6、7，这些是列表下半部分的有效位置。

![](img/750b92790cdabe8df976962ba8bc905d_362_0.png)

它反转列表中的元素。

这是一个解决方案。基本思路是将所有奇数元素移到末尾。在列表开头和结尾各放一个回形针。如果第一个回形针处的元素是奇数，则将其与另一个回形针处的元素交换，并将该回形针向左移动。否则，将第一个回形针向右移动。当两个回形针相遇时停止。

这是伪代码：

```
i = 0
j = length - 1
While (i < j)
    If (a[i] is odd)
        Swap elements at positions i and j.
        j--
    Else
        i++
```

这是一个解决方案。思路是删除所有奇数元素并将它们移到末尾。诀窍是知道何时停止。将奇数元素移动到已包含移动元素的区域没有任何好处，因此我们想用另一个回形针标记该区域。

i = 0
moved = length

```
While i < moved
    If a[i] is odd
        Remove the element at position i and add it at the end.
        moved--
```

读取输入时，你一次只能看到一个值，无法提前查看。从一副牌中一次抽一张牌比查看一系列已全部揭示的项目更能模拟这一过程。

交换时，我们进行 n / 2 次交换，每次移动三个值，总共 3n / 2 次移动。如果使用切片，我们首先需要将每个值复制到其切片中（n 次移动），然后将每个值从切片移动到连接的列表中（另外 n 次移动，总共 2n 次移动）。

- 35. 可以通过移动一系列硬币来模拟切片。（这不是完美的模拟，因为切片会复制序列，保留原件。）你可以通过将前半部分移动到新位置，然后将后半部分移到其后面来演练该算法。
- 36. 它创建一个包含 ROWS * COLUMNS 个零的列表，而不是列表的列表。
- 37. table 的所有元素都是对同一行的引用。例如，如果将 table[0][0] 设置为 1，则 table[1][0]、table[2][0] 等也都是 1。
- 38. 你得到比赛中金牌、银牌和铜牌的总数。在我们的示例中，每种奖牌各有四枚。

```
39. for i in range(8) :
    for j in range(8) :
        board[i][j] = (i + j) % 2
```

```
40. board = [["", "", ""]] * 3
```

```
41. board[0][2] = "x"
```

```
42. board[0][0], board[1][1], board[2][2]
```





![](img/750b92790cdabe8df976962ba8bc905d_364_0.png)

# 文件和异常

### 章节目标

- 读取和写入文本文件
- 处理数据集合
- 处理命令行参数
- 引发和处理异常

### 章节内容

- 7.1 读取和写入文本文件 342
- 语法 7.1：打开和关闭文件 343
- 常见错误 7.1：文件名中的反斜杠 346
- 7.2 文本输入和输出 346
- 专题 7.1：读取整个文件 355
- 专题 7.2：正则表达式 355
- 专题 7.3：字符编码 356
- 专题 7.4：读取网页 357
- 7.3 命令行参数 357
- 操作指南 7.1：处理文本文件 360
- 示例 7.1：分析婴儿姓名 363
- 计算与社会 7.1：加密算法 366
- 7.4 二进制文件和随机访问（可选） 368
- 7.5 异常处理 377
- 语法 7.2：引发异常 378
- 语法 7.3：处理异常 379
- 语法 7.4：finally 子句 381
- 编程提示 7.1：尽早引发，迟处理 382
- 编程提示 7.2：不要在同一条 try 语句中同时使用 exception 和 finally 382
- 专题 7.5：with 语句 383
- 7.6 应用：处理输入错误 383
- 示例 7.2：显示场景文件 387
- 计算与社会 7.2：阿丽安娜火箭事件 390

![](img/750b92790cdabe8df976962ba8bc905d_365_0.png)

在本章中，你将学习如何读取和写入文件——这是处理现实世界数据的一项非常有用的技能。作为应用，你将学习如何加密数据。（左图所示的恩尼格玛机是二战期间德国使用的一种加密设备。开创性的英国计算机科学家破解了该代码，并能够拦截加密消息，这对赢得战争起到了重大帮助。）本章的其余部分将告诉你，你的程序如何使用 Python 语言的异常处理机制来报告和从问题中恢复，例如文件丢失或内容格式错误。

## 7.1 读取和写入文本文件

本章首先讨论读取和写入包含文本的文件这一常见任务。文本文件的例子不仅包括使用简单文本编辑器（如 Windows 记事本）创建的文件，还包括 Python 源代码和 HTML 文件。在以下部分中，你将学习如何处理来自文件的数据。文件处理在许多学科中都是一项非常有用的技能，因为分析存储在文件中的大型数据集是非常普遍的。

### 7.1.1 打开文件

打开文件时，你需要提供磁盘上存储的文件名以及打开文件的模式。

要访问文件，你必须先 **打开** 它。打开文件时，你需要提供文件名，或者，如果文件存储在不同的目录中，则需要提供带目录路径的文件名。你还需要指定文件是用于读取还是写入。假设你想要从名为 `input.txt` 的文件中读取数据，该文件位于与程序相同的目录中。那么你可以使用以下函数调用来打开文件：

```
infile = open("input.txt", "r")
```

该语句以读取模式打开文件（由字符串参数 "r" 指示），并返回与名为 `input.txt` 的文件关联的 **文件对象**。以读取模式打开文件时，文件必须存在，否则会发生异常。本章后面将探讨如何检测和处理异常。

open 函数返回的文件对象必须保存在变量中。所有访问文件的操作都是通过文件对象进行的。

要以写入模式打开文件，你需要将文件名作为 open 函数的第一个参数，并将字符串 "w" 作为第二个参数：

```
outfile = open("output.txt", "w")
```

如果输出文件已存在，则在将新数据写入之前会先清空它。如果文件不存在，则会创建一个空文件。处理完文件后，请务必使用 close 方法 **关闭** 文件：

```
infile.close()
```

```
outfile.close()
```

如果程序在关闭以写入模式打开的文件之前退出，则部分输出可能不会写入磁盘文件。

### 语法 7.1 打开和关闭文件

```
infile = open("input.txt", "r")
outfile = open("output.txt", "w")

# Read data from infile.
# Write data to outfile.

infile.close()
outfile.close()
```

> 处理完文件后，请关闭所有文件。

文件关闭后，在重新打开之前不能再次使用。尝试这样做会导致异常。

### 7.1.2 从文件读取

> 使用 readline 方法从文件获取文本行。

要从文件读取一行文本，请使用打开文件时返回的文件对象调用 readline 方法：

```
line = infile.readline()
```

打开文件时，输入标记位于文件开头。readline 方法从当前位置开始读取文本，直到遇到行尾。然后将输入标记移动到下一行。readline 方法返回它读取的文本，包括表示行尾的换行符。例如，假设 input.txt 包含以下行：

```
flying
circus
```

第一次调用 readline 返回字符串 "flying\n"。请记住，\n 表示表示行尾的换行符。如果再次调用 readline，它将返回字符串 "circus\n"。再次调用 readline 将返回空字符串 ""，因为你已到达文件末尾。

如果文件包含空行，则 readline 返回仅包含换行符 "\n" 的字符串。

从文件读取多行文本与使用 input 函数读取一系列值非常相似。你需要反复读取一行文本并对其进行处理，直到达到哨兵值：

```
line = infile.readline()
while line != "" :
    Process the line
    line = infile.readline()
```

哨兵值是空字符串，它是 readline 方法在到达文件末尾后返回的。

与 input 函数一样，readline 方法只能返回字符串。如果文件包含数值数据，则必须使用 int 或 float 函数将字符串转换为数值：

```
value = float(line)
```

请注意，在将字符串转换为数值时，行尾的换行符会被忽略。

### 7.1.3 写入文件

使用 write 方法或 print 函数写入文件。

你可以将文本写入以写入模式打开的文件。这是通过对文件对象应用 write 方法来完成的。例如，我们可以使用以下语句将字符串 "Hello, World!" 写入输出文件：

```
outfile.write("Hello, World!\n")
```

如在第 1 章中所学，print 函数在其输出末尾添加换行符以开始新行。但是，在向输出文件写入文本时，你必须显式写入换行符以开始新行。

write 方法接受一个字符串作为参数并立即写入该字符串。该字符串会追加到文件末尾，位于先前写入的文本之后。

你也可以使用 write 方法将格式化字符串写入文件：

```
outfile.write("Number of entries: %d\nTotal: %8.2f\n" % (count, total))
```

或者，你可以使用 print 函数将文本写入文件。将文件对象作为名为 file 的参数提供，如下所示：

```
print("Hello, World!", file=outfile)
```

如果不想要换行符，请使用 end 参数：

```
print("Total: ", end="", file=outfile)
```

### 7.1.4 文件处理示例

以下是从文件处理数据的典型示例。假设你有一个文本文件，其中包含一系列浮点数值，每行存储一个值。你需要读取这些值并将它们写入新的输出文件，按列对齐，后跟总和和平均值。如果输入文件的内容为

```
32.0
54.0
67.5
80.25
115.0
```

则输出文件将包含

```
32.00
54.00
67.50
80.25
115.00
--------
Total: 348.75
Average: 69.75
```





下面的程序完成了此任务。

## ch07/total.py

```
1 ##
2 # This program reads a file containing numbers and writes the numbers to
3 # another file, lined up in a column and followed by their total and average.
4 #
5 #
6 # Prompt the user for the name of the input and output files.
7 infileName = input("Input file name: ")
8 outputFileName = input("Output file name: ")
9 #
10 # Open the input and output files.
11 infile = open(infileName, "r")
12 outfile = open(outputFileName, "w")
13 #
14 # Read the input and write the output.
15 total = 0.0
16 count = 0
17
18 line = infile.readline()
19 while line != "" :
20     value = float(line)
21     outfile.write("%15.2f\n" % value)
22     total = total + value
23     count = count + 1
24
25     line = infile.readline()
26
27 # Output the total and average.
28 outfile.write("%15s\n" % "-------")
29 outfile.write("Total: %8.2f\n" % total)
30
31 avg = total / count
32 outfile.write("Average: %6.2f\n" % avg)
33
34 # Close the files.
35 infile.close()
36 outfile.close()
```

![](img/750b92790cdabe8df976962ba8bc905d_368_0.png)

- 1. 如果你调用 `infile = open("", "r")` 会发生什么？
- 2. 如果你调用 `infile = open("input.txt", "w")` 会发生什么？
- 3. 下面的代码有什么问题？
  ```
  outfile = open("output.txt", "w")
  outfile.write("Hello, World!")
  ```
- 4. 下面的代码有什么问题？
  ```
  infile = open("input.txt", "r")
  infile.close()
  line = infile.readline()
  while line != "" :
      print(line)
      line = infile.readline()
  print(infile.readline())
  ```
- 5. 你如何修改第 7.1.2 节中的 while 循环，以将文本行全部大写显示到终端？
- 6. 我们如何将字符串 "Hello, World!" 按以下格式写入输出文件？
Hello,
World!

**立即练习** 现在你可以尝试本章末尾的这些练习：R7.1, R7.2, P7.1。

### 文件名中的反斜杠

![](img/750b92790cdabe8df976962ba8bc905d_369_0.png)

当你将文件名指定为字符串字面量，且名称包含反斜杠字符（如 Windows 文件名）时，必须每个反斜杠都写两次：
`infile = open('C:\\homework\\input.txt', 'r')`
带引号字符串中的单个反斜杠是一个**转义字符**，它与后面的字符组合形成特殊含义，例如 `\n` 表示换行字符。`\\` 组合表示一个单独的反斜杠。
但是，在向程序提供文件名时，程序用户不应该输入两次反斜杠。

## 7.2 文本输入和输出

在以下章节中，你将学习如何处理内容复杂的文件，并学习如何应对真实数据中经常出现的挑战。

### 7.2.1 遍历文件的行

你已经了解如何逐行读取文件。然而，有一种更简单的方法。Python 可以将输入文件视为一个字符串容器，其中每一行都是一个单独的字符串。要读取文件中的文本行，可以使用 for 循环遍历文件对象。
例如，下面的循环读取文件的所有行并将它们打印：

你可以遍历文件对象来读取文件中的文本行。

```
for line in infile :
    print(line)
```

在每次迭代开始时，循环变量 `line` 会被赋予一个包含文件中下一行文本的字符串。在循环体内，你只需处理该行文本。这里我们将该行打印到终端。

然而，文件与容器之间有一个关键区别。一旦文件被读取，除非先关闭并重新打开文件，否则无法再次遍历文件。

如你在第 7.1.2 节中所见，每个输入行都以换行符（`\n`）结尾。这有点不幸。例如，假设我们有一个包含一组单词的输入文件，每行存储一个单词

```
spam
and
eggs
```

当输入行打印到终端时，每个单词之间会显示一个空行：

```
spam
and
eggs
```

请记住，print 函数将其参数打印到终端，然后通过打印换行符开始新行。由于每一行都以换行符结尾，第二个换行符会在输出中创建一个空行。

使用 rstrip 方法删除文本行中的换行符。

通常，在使用输入字符串之前必须删除换行符。当读取文本文件的第一行时，字符串 line 包含

```
[spam\n]
```

要删除换行符，请对字符串应用 rstrip 方法：

```
line = line.rstrip()
```

这将生成新字符串：

```
[spam]
```

默认情况下，rstrip 方法会创建一个新字符串，其中字符串末尾的所有空白（空格、制表符和换行符）都已删除。例如，如果文本第二行中单词 circus 后面有两个空格

```
[eggs   \n]
```

rstrip 方法将不仅删除换行符，还会删除空格：

```
[eggs]
```

要从字符串末尾删除特定字符，可以将包含这些字符的字符串参数传递给 rstrip 方法。例如，如果我们需要从字符串末尾删除句号或问号，可以使用命令

```
line = line.rstrip(".?")
```

有关可用于从字符串中删除字符的其他字符串方法，请参见表 1；有关它们用法的其他示例，请参见表 2。

| 方法 | 返回值 |
|---|---|
| s.lstrip()<br>s.lstrip(chars) | s 的新版本，其中 s 左侧（前部）的空白（空格、制表符和换行符）已被删除。如果提供了 chars 字符串，则删除其中的字符而不是空白。 |
| s.rstrip()<br>s.rstrip(chars) | 与 lstrip 相同，只是字符从 s 的右侧（末尾）删除。 |
| s.strip()<br>s.strip(chars) | 类似于 lstrip 和 rstrip，只是字符从 s 的前部和末尾删除。 |

| 语句 | 结果 | 注释 |
| :--- | :--- | :--- |
| string = "James\n" result = string.rstrip() | James | 字符串末尾的换行符已被删除。 |
| string = "James \n" result = string.rstrip() | James | 字符串末尾的空格也被删除。 |
| string = "James\n" result = string.rstrip("\n") | James | 仅删除了换行符。 |
| name = " Mary " result = name.strip() | Mary | 字符串前后的空格已被删除。 |
| name = " Mary " result = name.lstrip() | Mary | 仅删除了字符串前部的空格。 |

### 7.2.2 读取单词

有时你可能需要从文本文件中读取单个单词。例如，假设我们的输入文件包含两行文本

```
Mary had a little lamb,
whose fleece was white as snow.
```

我们希望将其打印到终端，每行一个单词

```
Mary
had
a
little
...
```

由于没有从文件读取单词的方法，你必须先读取一行，然后将其拆分为单个单词。可以使用 split 方法：

```
wordList = line.split()
```

split 方法返回在每个空格处拆分字符串后得到的子字符串列表。例如，如果 line 包含字符串

```
line = Mary   had   a   little   lamb,
```

它将被拆分为 5 个子字符串，并按它们在字符串中出现的相同顺序存储在列表中：

![](img/750b92790cdabe8df976962ba8bc905d_371_0.png)

使用 split 方法将字符串拆分为单个单词。

空格不是子字符串的一部分。它们仅充当字符串拆分位置的分隔符。拆分字符串后，可以遍历子字符串列表来打印单个单词

```
for word in wordList :
    print(word)
```

请注意，行中的最后一个单词包含逗号。如果我们只想打印文件中不含标点符号的单词，则可以使用前一节介绍的 rstrip 方法从子字符串中删除这些标点：

```
word = word.rstrip(".,?!")
```

我们原始任务的完整解决方案是：

```
inputFile = open("lyrics.txt", "r")
for line in inputFile :
    line = line.rstrip()
    wordList = line.split()
    for word in wordList :
        word = word.rstrip(".,?!")
        print(word)
inputFile.close()
```

split 方法将连续空格视为单个分隔符。因此，如果字符串中某些或所有单词之间包含多个空格，

![](img/750b92790cdabe8df976962ba8bc905d_372_0.png)

line.split() 仍然会得到相同的五个子字符串：

```
"Mary" "had" "a" "little" "lamb,"
```

默认情况下，split 方法使用空白字符作为分隔符。你也可以使用不同的分隔符拆分字符串。例如，如果单词是用冒号而不是空格分隔的，

![](img/750b92790cdabe8df976962ba8bc905d_372_1.png)

我们可以指定冒号作为 split 方法使用的分隔符。语句 substrings = line.split(":") 将字符串拆分为四个子字符串：

```
"apples" "pears" "oranges" "grapes"
```

请注意，当将分隔符作为参数传递时，连续分隔符不会被视为一个，这与未提供参数时的情况不同。因此，字符串

![](img/750b92790cdabe8df976962ba8bc905d_372_2.png)

将产生四个子字符串，其中一个空字符串对应两个连续冒号之间的“单词”：

```
"apples" "pears" "" "grapes"
```

表 3 提供了用于拆分字符串的其他方法。





| 方法 | 返回值 |
| :--- | :--- |
| s.split()<br>s.split(sep)<br>s.split(sep, maxsplit) | 从字符串 s 中返回单词列表。如果提供了字符串 sep，则将其用作分隔符；否则，使用任何空白字符。如果提供了 maxsplit，则只进行该数量的拆分，最多得到 maxsplit + 1 个单词。 |
| s.rsplit(sep, maxsplit) | 与 split 相同，只是拆分是从字符串末尾而不是开头开始进行的。 |
| s.splitlines() | 返回一个列表，包含使用换行符 \n 作为分隔符拆分的字符串的各个行。 |

| 语句 | 结果 | 注释 |
| :--- | :--- | :--- |
| string = "a,bc,d"<br>string.split(",") | "a" "bc" "d" | 字符串在每个逗号处拆分。 |
| string = "a b c"<br>string.split() | "a" "b" "c" | 字符串使用空格作为分隔符进行拆分。连续的空格被视为一个空格。 |
| string = "a b c"<br>string.split(" ") | "a" "b" "" "c" | 字符串使用空格作为分隔符进行拆分。使用显式参数时，连续的空格被视为单独的分隔符。 |
| string = "a:bc:d"<br>string.split(":", 2) | "a" "bc:d" | 字符串从前面开始拆分为 2 部分。拆分在第一个冒号处进行。 |
| string = "a:bc:d"<br>string.rsplit(":", 2) | "a:bc" "d" | 字符串从末尾开始拆分为 2 部分。拆分在最后一个冒号处进行。 |

## 7.2.3 读取字符

使用 read 方法读取一个或多个字符。

与读取整行不同，您可以使用 read 方法读取单个字符。read 方法接受一个指定要读取的字符数的参数。该方法返回包含字符的字符串。当提供参数 1 时，

```
char = inputFile.read(1)
```

read 方法返回由文件中下一个字符组成的字符串。或者，如果到达文件末尾，则返回空字符串 ""。以下循环一次处理一个字符地处理文件内容：

```
char = inputFile.read(1)
```

```
while char != "":
    Process character:
        char = inputFile.read(1)
```

请注意，read 方法在遇到时会读取并返回终止各行的换行符。

让我们编写一个简单的程序，统计上一节 lyrics.txt 文件中英文字母表中每个字母出现的次数。因为我们需要维护 26 个字母的计数，所以可以使用一个由整数值表示的 26 个计数器列表。

```
letterCounts = [0] * 26 # Create a list with 26 elements initialized to 0.
```

字母 "A" 的出现次数将保存在 letterCounts[0] 中，字母 "B" 的计数在 letterCounts[1] 中，依此类推，直到字母 "Z" 的 letterCounts[25]。

与使用大型 if/elif/else 语句不同，我们可以使用 ord 函数（参见专题 2.4）来返回每个字母的 Unicode 值。大写字母的代码按顺序排列，从字母 A 的 65 到字母 Z 的 90。通过减去字母 A 的代码，可以得到 0 到 25 之间的值，该值可用作字母计数列表的索引：

```
code = ord(char) - ord("A")
letterCounts[code] = letterCounts[code] + 1
```

请注意，所有小写字母在计数前必须转换为大写。解决此任务的程序如下所示。在自查 11 中，您需要扩展程序以打印结果。

```
letterCounts = [0] * 26
inputFile = open("lyrics.txt", "r")
char = inputFile.read(1)
while char != "":
    char = char.upper() # Convert the character to uppercase.
    if char >= "A" and char <= "Z": # Make sure the character is a letter.
        code = ord(char) - ord("A")
        letterCounts[code] = letterCounts[code] + 1
inputFile.close()
```

## 7.2.4 读取记录

文本文件可以包含 **数据记录** 集合，其中每个记录由多个字段组成。例如，包含学生数据的文件可能由包含身份证号码、全名、地址和班级年份的记录组成。包含银行账户交易的文件可能包含由交易日期、描述和金额组成的记录。

处理包含数据记录的文本文件时，通常必须先读取整个记录才能对其进行处理：

- **文件中的每个记录**
- **读取整个记录。**
- **处理记录。**

但是，记录的组织或格式可能有所不同，有些格式比其他格式更易于读取。考虑来自 [CIA Fact Book 网站](https://www.cia.gov/library/publications/the-world-fact-book/index.html) 的人口数据文件的简单示例。每个记录包含两个字段：国家名称及其人口。此类数据的典型格式是将每个字段存储在文件的单独行上，单个记录的所有字段位于连续行上：

```
China
1310044605
India
1147995898
United States
303824646
...
```

以这种格式读取数据相当容易。因为每个记录包含两个字段，所以我们为每个记录从文件中读取两行。这需要使用 readline 方法和一个检查文件结束（哨兵值）的 while 循环：

```
line = infile.readline() # Read the first field of the first record.
while line != "": # Check for end of file.
    countryName = line.rstrip() # Remove the \n character.
    line = infile.readline() # Read the second field.
    population = int(line) # Convert to an integer. The \n character is ignored.
    Process data record
    line = infile.readline() # Read the first field of the next record.
```

第一个记录的第一个字段必须作为“预读”获取，以防文件不包含任何记录。一旦进入循环，记录的其余字段将从文件中读取。字符串字段末尾的换行符会被删除，包含数值字段的字符串会转换为其适当的类型（这里为 int）。在循环体结束时，下一个记录的第一个字段作为“修改读”获取。

另一种常见格式将每个数据记录存储在单行上。如果记录的字段由特定分隔符分隔，

```
China:1310044605
India:1147995898
United States:303824646
...
```

您可以通过使用 split 方法拆分行来提取字段，如第 7.2.2 节所述。

```
for line in infile :
    fields = line.split(":")
    countryName = fields[0]
    population = int(fields[1])
    Process the record.
```

但是，如果字段不是由分隔符分隔的怎么办？

```
China 1310044605
India 1147995898
United States 303824646
...
```

由于某些国家名称包含多个单词，我们不能简单地使用空格作为分隔符，因为多词名称会被错误拆分。读取此格式记录的一种方法是读取行，然后在 readline 返回的字符串中搜索第一个数字：

```
i = 0
char = line[0]
while not line[i].isdigit():
    i = i + 1
```

然后可以使用切片运算符（参见专题 6.2）将国家名称和人口提取为子字符串：

```
countryName = line[0 : i - 1]
population = int(line[i : ])
```

![](img/750b92790cdabe8df976962ba8bc905d_376_0.png)

或者，您可以使用从字符串右端开始拆分的 rsplit 字符串方法。例如，如果 line 包含字符串

> "美国 303824646"

语句

```
fields = line.rsplit(" ", 1)
```

将字符串在从末尾开始遇到的第一个空格处拆分为两部分。

![](img/750b92790cdabe8df976962ba8bc905d_376_1.png)

请注意，rsplit 方法生成的子字符串按其在字符串中出现的顺序存储在列表中。

| 操作 | 说明 |
|---|---|
| f = open(filename, mode) | 打开由字符串 filename 指定的文件。mode 参数指示文件是以读取 ("r") 还是写入 ("w") 模式打开。返回一个文件对象。 |
| f.close() | 关闭先前打开的文件。关闭后，在重新打开之前无法使用该文件。 |
| string = f.readline() | 从输入文件读取下一行文本并将其作为字符串返回。当到达文件末尾时，返回空字符串 ""。 |
| string = f.read(num)<br>string = f.read() | 从输入文件读取接下来的 num 个字符并将其作为字符串返回。当文件中的所有字符都已读取时，返回空字符串。如果未提供参数，则读取文件的全部内容并将其作为单个字符串返回。 |
| f.write(string) | 将字符串写入以写入模式打开的文件。 |





这是一个读取和处理包含文本和数字的数据记录的程序。

# ch07/items.py

```
##
# This program reads a file whose lines contain items and prices, like this:
# item name 1: price 1
# item name 2: price 2
# ...
# Each item name is terminated with a colon.
# The program writes a file in which the items are left-aligned and the
# prices are right-aligned. The last line has the total of the prices.
#
#
# Prompt for the input and output file names.
inputFileName = input("Input file: ")
outputFileName = input("Output file: ")

# Open the input and output files.
inputFile = open(inputFileName, "r")
outputFile = open(outputFileName, "w")

# Read the input and write the output.
total = 0.0

for line in inputFile:
    # Make sure there is a colon in the input line, otherwise skip the line.
    if ":" in line:
        # Split the record at the colon.
        parts = line.split(":")

        # Extract the two data fields.
        item = parts[0]
        price = float(parts[1])

        # Increment the total.
        total = total + price

        # Write the output.
        outputFile.write("%-20s%10.2f\n" % (item, price))

# Write the total price.
outputFile.write("%-20s%10.2f\n" % ("Total:", total))

# Close the files.
inputFile.close()
outputFile.close()
```

- 7. 假设输入文件包含文本行 Hello, World！执行这段代码后，word1 和 word2 的值分别是多少？
  line = line.rstrip()
  parts = line.split(",")
  word1 = parts[0]
  word2 = parts[1]

- 8. 假设输入文件包含工资和姓名数据，作为单行文本
  995.0 Fred
  如何提取工资和姓名？

- 9. 假设输入文件包含单行文本
  666 6,995.00
  执行以下代码片段后，x1 和 x2 的值分别是多少？
  line = infile.readline()
  parts = line.split()
  x1 = float(parts[0])
  x2 = float(parts[1])

- 10. 你的输入文件包含一系列数字，每行存储一个，但有时值不可用，标记为 N/A。如何读取数字并跳过这些标记？

- 11. 如何完成第 7.2.3 节中的示例程序，以打印 26 个字母及其对应的计数？

立即练习 现在你可以尝试本章末尾的练习：P7.2、P7.4、P7.5。

## 专题 7.1 读取整个文件

![](img/750b92790cdabe8df976962ba8bc905d_378_0.png)

读取整个文件有两种方法。调用 inputFile.read() 返回包含文件中所有字符的字符串。readlines 方法将文本文件的全部内容读入列表：

```
inputFile = open("sample.txt", "r")
listOfLines = inputFile.readlines()
inputFile.close()
```

readlines 方法返回的列表中的每个元素都是一个字符串，包含文件中的单行（包括换行符）。一旦文件内容在列表中，你就可以按位置访问列表中的行，例如 listOfLines[2]。你也可以遍历整个列表：

```
for line in listOfLines:
    text = line.rstrip()
    print(text)
```

当你需要加载小文件的内容时，这些方法非常有用。但是，对于大文件应避免使用它们，因为它们可能需要大量内存来存储所有字符串。

## 专题 7.2 正则表达式

![](img/750b92790cdabe8df976962ba8bc905d_378_1.png)

正则表达式描述字符模式。例如，数字具有简单形式。它们包含一个或多个数字。描述数字的正则表达式是 [0-9]+。集合 [0-9] 表示 0 到 9 之间的任意数字，而 + 表示 "一个或多个"。

专业编程编辑器的搜索命令理解正则表达式。此外，几个实用程序使用正则表达式来定位匹配文本。一个常用的使用正则表达式的程序是 grep（代表 "global regular expression print"）。你可以在命令行环境中运行 grep。Grep 是 UNIX 操作系统的一部分，并且有适用于 Windows 的版本。它需要一个正则表达式和一个或多个要搜索的文件。当 grep 运行时，它会显示一组与正则表达式匹配的行。

假设你想在文件中查找所有魔法数字（参见编程提示 2.2）。

```
grep '[0-9].*' homework.py
```

这将列出文件 homework.py 中包含数字序列的所有行。这并不十分有用；带有变量名 x1 的行也会被列出。

好的，你想要*不*紧跟在字母后面的数字序列：
grep "[A-Za-z][0-9]+" homework.py

集合 [^A-Za-z] 表示*不*在 A 到 Z 和 a 到 z 范围内的任何字符。这个方法效果好得多，只显示包含实际数字的行。

re 标准模块包含 split 函数的一个特殊版本，它接受正则表达式来描述分隔符（分隔单词的文本块）：

```
from re import split
line = "http://python.org"
regex = "[A-Za-z]+"
tokens = split(regex, line) # ["http", "python", "org"]
```

在这种情况下，字符串在所有非字母字符序列处拆分。

有关正则表达式的更多信息，请查阅互联网上的众多教程之一，方法是将搜索引擎指向 "regular expression tutorial"。

![](img/750b92790cdabe8df976962ba8bc905d_379_0.png)

## 字符编码

字符（例如字母 A、数字 0、带重音字符 é、希腊字母 π、符号 f 或汉字 丰）被编码为字节序列。每个字节是 0 到 255 之间的值。

不幸的是，编码并不统一。1963 年，ASCII（美国信息交换标准代码）为 128 个字符定义了编码，你可以在附录 A 中找到。ASCII 将所有大写和小写拉丁字母及数字，以及 +、*、% 等符号编码为 0 到 127 之间的值。例如，字母 A 的代码是 65。

随着不同人群感到需要编码自己的字母表，他们设计了自己的代码。其中许多在 ASCII 基础上构建，使用 128 到 255 范围内的值来表示自己的语言。例如，在西班牙，字母 é 被编码为 233。但在希腊，代码 233 表示字母 ι（小写 iota）。你可以想象，如果一名名叫 José 的西班牙游客给一家希腊酒店发送电子邮件，这将造成问题。

为解决此问题，Unicode 的设计始于 1987 年。如《计算与社会》2.2 节所述，世界上的每个字符都被赋予一个唯一的整数值。然而，这些整数在二进制中仍有多种编码。最流行的编码称为 UTF-8。它将每个字符编码为一到四个字节的序列。例如，A 仍然是 65，与 ASCII 相同，但 é 是 195 169。

编码的细节无关紧要，只要在读写文件时指定要使用 UTF-8 即可。

随着本书付印，Windows 和 Macintosh 操作系统尚未切换到 UTF-8。Python 从操作系统（其又取决于用户所在的地区）获取字符编码。除非你特别要求否则，否则 open 函数会生成以该编码读写文件的文件对象。如果你的文件仅包含 ASCII 字符，或者创建者和接收者使用相同的编码，这没问题。但如果你需要处理包含带重音字符、中文字符或特殊符号的文件，你应该特别请求 UTF-8 编码。使用以下方式打开文件：

```
infile = open("input.txt", "r", encoding="utf-8")
outfile = open("output.txt", "w", encoding="utf-8")
```

你可能会问为什么 Python 不能自行确定字符编码。然而，请考虑字符串 José。在 UTF-8 中，它是 74 111 115 195 169。前三个字节（表示 Jos）在 ASCII 范围内，没有问题。但接下来的两个字节 195 169，在 UTF-8 中可能是 é，在传统的西班牙编码中可能是 Á。解释器不懂西班牙语，也无法决定选择哪种编码。因此，当你与世界其他地区的用户交换文件时，应始终指定 UTF-8 编码。





## 阅读网页

你可以通过使用以下命令打开与网页的连接来读取网页的内容：

```
from urllib.request import urlopen
address = "http://horstmann.com/index.html"
webPage = urlopen(address)
```

网页以“二进制模式”打开（参见第 7.4.1 节），文件的每一行都作为字节序列返回。不幸的是，在打开网页之前，并不总是能够确定网页的字符编码（参见专题 7.3）。

要将行作为字符串处理，必须使用 str 函数将字节转换为字符。使用 for 循环读取并打印网页内容：

```
encoding = "utf-8"
for line in webPage:
    line = str(line, encoding)
    **处理字符串。**
```

此处，我们假设网页使用 UTF-8 编码。有关发现网页字符编码的更多信息，请参见练习 P7.16。

读取网页内容后，以通常方式关闭文件：

```
webPage.close()
```

有关读取网页内容的完整程序，请参见源代码中的 ch07/webreader.py。

![](img/750b92790cdabe8df976962ba8bc905d_380_0.png)

## 7.3 命令行参数

根据所使用的操作系统和 Python 开发环境，启动程序的方法各不相同——例如，在开发环境中选择“运行”，单击图标，或在终端窗口的提示符处键入程序名称。后一种方法称为“从命令行调用程序”。使用此方法时，你当然必须键入程序名称，但也可以键入程序可使用的其他信息。这些额外的字符串称为命令行参数。例如，如果你使用以下命令行启动程序：

```
python program.py -v input.dat
```

则程序接收两个命令行参数：字符串 "-v" 和 "input.dat"。程序如何处理这些字符串完全取决于程序本身。惯例是将以连字符 (-) 开头的字符串解释为程序选项。

你应该为自己的程序支持命令行参数，还是应该提示用户（例如，使用图形用户界面）？对于偶尔使用的用户，交互式用户界面要好得多。用户界面会引导用户，使用户无需太多知识即可浏览应用程序。但对于频繁用户，命令行界面有一个主要优势：它易于自动化。如果你每天需要处理数百个文件，你可能会花所有时间在文件选择对话框中输入文件名。但是，通过使用批处理文件或 shell 脚本（你计算机操作系统的一个功能），你可以使用不同的命令行参数自动多次调用程序。

从命令行启动的程序在 sys 模块定义的 argv 列表中接收命令行参数。

你的程序在 sys 模块定义的 argv 列表中接收其命令行参数。在我们的示例中，argv 列表的长度为 3，包含以下字符串：

```
argv[0]: "program.py"
argv[1]: "-v"
argv[2]: "input.dat"
```

让我们编写一个程序来*加密*文件——也就是说，将其打乱，使其无法阅读，除非知道解密方法的人。不顾加密领域 2000 年的进步，我们将使用尤利乌斯·凯撒熟悉的一种方法，将 A 替换为 B，D 替换为 E，以此类推（参见图 1）。请注意，凯撒密码只修改大写和小写字母。空格和标点符号保持不变。

![](img/750b92790cdabe8df976962ba8bc905d_381_0.png)

皇帝尤利乌斯·凯撒使用了一种简单的方案来加密消息

该程序接受以下命令行参数：

- 可选的 -d 标志，用于指示解密而非加密
- 输入文件名
- 输出文件名

例如，

```
python cipher.py input.txt encrypt.txt
将文件 input.txt 加密并将结果放入 encrypt.txt。
python cipher.py -d encrypt.txt output.txt
将文件 encrypt.txt 解密并将结果放入 output.txt。
```

![](img/750b92790cdabe8df976962ba8bc905d_381_1.png)

图 1 凯撒密码

```
ch07/cipher.py

##
# This program encrypts a file using the Caesar cipher.
#
from sys import argv

DEFAULT_KEY = 3

def main():
    key = DEFAULT_KEY
    inFile = ""
    outFile = ""
    files = 0 # Number of command line arguments that are files.
    for i in range(1, len(argv)) :
        arg = argv[i]
        if arg[0] == "-" :
            # It's a command line option.
            option = arg[1]
            if option == "d" :
                key = -key
            else :
                usage()
                return
        else :
            # It's a file name.
            files = files + 1
            if files == 1 :
                inFile = arg
            elif files == 2 :
                outFile = arg
            # There must be two files.
            if files > 2 :
                usage()
                return
            # Open the files.
            inputFile = open(inFile, "r")
            outputFile = open(outFile, "w")
            # Read the characters from the file.
            for line in inputFile :
                for char in line :
                    newChar = encrypt(char, key)
                    outputFile.write(newChar)
            # Close the files.
            inputFile.close()
            outputFile.close()

# Encrypts upper- and lowercase characters by shifting them according to a key.
# @param ch the letter to be encrypted
# @param key the encryption key
# @return the encrypted letter
#
def encrypt(ch, key) :
    LETTERS = 26   # Number of letters in the Roman alphabet.

    if ch >= "A" and ch <= "Z" :
        base = ord("A")
    elif ch >= "a" and ch <= "z" :
        base = ord("a")
    else :
        return ch   # Not a letter.

    offset = ord(ch) - base + key
    if offset > LETTERS :
        offset = offset - LETTERS
    elif offset < 0 :
        offset = offset + LETTERS

    return chr(base + offset)
```

75 # Prints a message describing proper usage.
76 def usage():
77
78 print("Usage: python cipher.py [-d] infile outfile")
79
80 # Start the program.
81 main()

- 12. 如果使用 python cipher.py -d file1.txt 调用程序，argv 的元素是什么？
- 13. 跟踪程序在 Self Check 12 中所述的调用方式下的执行过程。
- 14. 如果使用 python cipher.py input.txt output.txt -d 调用程序，程序会正确运行吗？如果会，为什么？如果不会，为什么不？
- 15. 使用原始凯撒密码加密 CAESAR。
- 16. 你如何修改程序，以便用户可以使用 -k 选项指定除 3 以外的加密密钥，例如 python cipher.py -k15 input.txt output.txt

立即练习 现在你可以尝试本章末尾的练习：R7.4、P7.8、P7.9。

## HOW TO 7.1 处理文本文件

处理包含真实数据的文本文件可能出人意料地具有挑战性。本 How To 将为你提供逐步指导。

### 问题描述

读取两个国家数据文件 worldpop.txt 和 worldarea.txt（随书配套代码提供）。两个文件包含相同的国家，顺序也相同。

编写一个文件 world_pop_density.txt，包含国家名称和人口密度（每平方公里人数），国家名称左对齐，数字右对齐：

- Afghanistan 50.56
- Akrotiri 127.64
- Albania 125.91
- Algeria 14.18
- American Samoa 288.92
- ...

![](img/750b92790cdabe8df976962ba8bc905d_383_0.png)

### 步骤 1 理解处理任务。

与往常一样，在设计解决方案之前，你需要清楚地理解任务。你能否手动完成该任务（或许使用较小的输入文件）？如果不能，请获取更多关于问题的信息。

你需要考虑的一个重要方面是，你是否可以在数据可用时进行处理，或者是否需要先存储数据。例如，如果要求你输出排序后的数据，你首先需要收集所有输入，也许是将其放入列表中。但是，通常可以“边处理边进行”数据处理，而无需存储它。

在我们的示例中，我们可以逐行读取每个文件并计算每行的密度，因为我们的输入文件以相同的顺序存储人口和面积数据。

以下伪代码描述了我们的处理任务。

```
While there are more lines to be read
Read a line from each file.
Extract the country name.
population = number following the country name in the line from the first file
area = number following the country name in the line from the second file
If area = 0
density = population / area
Print country name and density.
```

### 步骤 2 确定需要读取和写入的文件。

这从问题中应该很清楚。在我们的示例中，有两个输入文件（人口数据和面积数据）和一个输出文件。

### 步骤 3 选择获取文件名的机制。

有三个选项：

- 硬编码文件名（例如“worldpop.txt”）。filename = “worldpop.txt”
- 询问用户：filename = input(“Enter filename: ”)
- 使用命令行参数作为文件名。在我们的示例中，为简单起见，我们使用硬编码的文件名。

### 步骤 4 在遍历文件和逐行读取之间进行选择。

经验法则是，如果记录按行分组，则遍历输入文件。当收集分布在多行上的数据记录时，则需要读取各个行并显式检查文件末尾。

在我们的示例中，我们必须读取各个行，因为我们正在从两个输入文件读取数据。如果我们只从一个文件读取，可以使用 for 循环遍历文件。

### 步骤 5 对于面向行的输入，提取所需数据。

使用 for 循环读取输入行很简单。然后你需要提取各个字段的数据。这可以按照第 7.2.2 节所述的方法完成。通常，你可以使用 split() 或 rsplit() 方法来实现。

### 步骤 6 使用函数提取公共任务。

处理输入文件通常涉及重复性任务，例如拆分字符串和将字符串转换为数字。开发函数来处理这些繁琐的操作非常有价值。

在我们的示例中，有一个常见任务需要辅助函数：提取国家名称及其后面的值。因为两个文件具有相同的格式（国家名称后跟一个值），我们可以使用单个函数来提取数据记录。我们将实现函数

```
extractDataRecord(infile)
```

如第 7.2.4 节所述。





Here is the complete source code (ch07/population.py).

# ch07/population.py

```
##
# This program reads data files of country populations and areas and prints the
# population density for each country.
#
#
POPULATION_FILE = "worldpop.txt"
AREA_FILE = "worldarea.txt"
REPORT_FILE = "world_pop_density.txt"

def main():
    # Open the files.
    popFile = open(POPULATION_FILE, "r")
    areaFile = open(AREA_FILE, "r")
    reportFile = open(REPORT_FILE, "w")

    # Read the first population data record.
    popData = extractDataRecord(popFile)
    while len(popData) == 2 :
        # Read the next area data record.
        areaData = extractDataRecord(areaFile)

        # Extract the data components from the two lists.
        country = popData[0]
        population = popData[1]
        area = areaData[1]

        # Compute and print the population density.
        density = 0.0
        if area > 0 : # Protect against division by zero.
            density = population / area
        reportFile.write("%-40s%15.2f\n" % (country, density))

    # Read the next population data record.
    popData = extractDataRecord(popFile)

    # Close the files.
    popFile.close()
    areaFile.close()
    reportFile.close()

## Extracts and returns a record from an input file in which the data is
# organized by line. Each line contains the name of a country (possibly
# containing multiple words) followed by an integer (either country
# area for the given country).
# @param infile the input text file containing the line oriented data
# @return a list containing the country name and the population (int) in the second element. If the end of file was reached, an empty list is returned
#
def extractDataRecord(infile) :
    line = infile.readline()
    if line == "" :
        return []
    else:
        parts = line.rsplit(" ", 1)
        parts[1] = int(parts[1])
        return parts

    # Start the program.
    main()
```

## WORKED EXAMPLE 7.1 Analyzing Baby Names

![](img/750b92790cdabe8df976962ba8bc905d_386_0.png)

The Social Security Administration publishes lists of the most popular baby names on their web site http://www.ssa.gov/OACT/babynames/. When querying the browser displays the result on the next page (see the Querying Baby Names figure on the next page).

![](img/750b92790cdabe8df976962ba8bc905d_386_1.png)

To save the data as text, one simply selects it and pastes the result into a file. The book contains a file babynames.txt with the data for 2011.

Each line in the file contains five entries:

- The rank (from 1 to 1,000)
- The name and percentage of the male name of that rank
- The name and percentage of the female name of that rank

For example, the line

```
10 Daniel 0.7521% Chloe 0.5685%
```

shows that the 10th most common boy's name was Daniel, with 0.7521 percent of the births in 2011. The 10th most common girl's name was Chloe.

### Problem Statement

Why is Daniel more common than Chloe? Parents seem to use a wider set of girl's names, making each one of them less frequent. Your task is to test that conjecture, by determining the names given to the top 50 percent of boys and girls in the list. Simply print boy and girl names, together with their ranks, until you reach the 50 percent limit.

### Step 1 Understand the processing task.

To process each line, we read the entire line and split it at the blank spaces. We then extract the five values needed for the task at hand (rank, boy name, boy percentage, girl name, girl percentage), converting the rank to an integer and the percentages to floating-point values. To stop processing after reaching 50 percent, we can add up the percentages and stop when they reach 50 percent.

We need separate totals for boys and girls. When a total reaches 50 percent, we stop printing. When both totals reach 50 percent, we stop reading.

The following pseudocode describes our processing task.

```
boyTotal = 0
girlTotal = 0
while boyTotal < 50 or girlTotal < 50
    Read a line of values and split it.
    Extract the individual values.
    if boyTotal < 50
        Print boy name.
        Add percentage to boyTotal.
    Repeat for girl part.
```

![](img/750b92790cdabe8df976962ba8bc905d_387_0.png)

## Querying Baby Names

- **Step 2** Determine which files you need to read and write.

  We only need to read a single file, babynames.txt. We were not asked to save the output to a file, so we will just send it to the terminal.

- **Step 3** Choose a mechanism for obtaining the file names.

  We do not need to prompt the user for the file name.

- **Step 4** Choose between iterating over the file or reading individual lines.

  Since we will not be reading the entire file, but stopping when we reach 50 percent for either the boy names or the girl names, we need to read the individual lines. A for loop is used when you are iterating over the entire file.

- **Step 5** With line-oriented input, extract the required data.

  We can split the input line into the five parts using the `split()` method because none of the names contain spaces such as "Mary Jane". When extracting the rank and percentages, the rank has values to be converted to an integer and the percentages have to be converted to floating-point values. We also need to strip the percent sign from the percentage string before converting it to a floating-point value.

- **Step 6** Use functions to factor out common tasks.

  In the pseudocode, we wrote **Repeat for girl part**. Clearly, there is a common task that calls for a helper function. It involves two tasks:

  - **Print the name if the total is less than 50 percent.**
  - **Add the percentage to the total.**

The last task poses a technical problem. In Python, it is not possible for a function to update a number parameter. Therefore, our function will receive a total and return the updated value. The updated value is then stored, like this:

```
boyTotal = processName(boyName, boyPercent, boyTotal)
girlTotal = processName(girlName, girlPercent, girlTotal)
```

As you can see, the function also needs to receive the name and percentage. Here is the code of the function:

```
## Prints the name if total < LIMIT and adjusts the total.
# @param name the boy or girl name
# @param percent the percentage for this name
# @param total the total percentage processed
# @return the adjusted total
#
def processName(name, percent, total) :
    if total < LIMIT :
        print("%s % % percent", end="")
    total = total + percent
    return total
```

The complete program is shown below.

Have a look at the program output. Remarkably, only 141 boy names and 324 girl names account for half of all births. That's good news for those who are in the business of producing personalized doodads. Exercise P7.10 asks you to study how this distribution changed over the years.

```
ch07/babynames.py
1 ##
2 # This program displays the most common baby names. Half of boys and girls in
3 # the United States were given these names in 2011.
4 #
5 #
6 # The percentage limit to be extracted.
7 LIMIT = 50.0
8
9 def main() :
10
11     inputFile = open("babynames.txt", "r")
12
13     boyTotal = 0.0
14     girlTotal = 0.0
15     while boyTotal < LIMIT or girlTotal < LIMIT :
16         # Extract the data from the next line and split it.
17         dataFields = inputFile.readline()
18         dataFields = line.split()
19
20         # Extract the individual field values.
21         rank = int(dataFields[0])
22         boyName = dataFields[1]
23         boyPercent = float(dataFields[2].rstrip("%"))
24         girlName = dataFields[3]
25         girlPercent = float(dataFields[4].rstrip("%"))
26
27         # Process the data.
28         print("%3d % % rank, end="")
29         boyTotal = processName(boyName, boyPercent, boyTotal)
30     girlTotal = processName(girlName, girlPercent, girlTotal)
31     print()
32
33     inputFile.close()
34
35     ## Prints the name if total < LIMIT and adjusts the total.
36     ## param name the boy or girl name
37     ## param percent the percentage for this name
38     ## param total the total percentage processed
39     ## return the adjusted total
40     ##
41     def processName(name, percent, total) :
42         if total < LIMIT :
43             print("%-15s % % %, end="")
44
45         total = total + percent
        return total
46
47     # Start the program.
48     main()
```

## Computing & Society 7.1 Encryption Algorithms

![](img/750b92790cdabe8df976962ba8bc905d_389_0.png)

The exercises at the end of this chapter give a few algorithms for encrypting text. Don't actually use any of those methods to send secret messages to your lover. Any skilled cryptographer can break these schemes in a very short time—that is, reconstruct the original text without knowing the secret keyword.
In 1978, Ron Rivest, Adi Shamir, and Leonard Adleman introduced an encryption method that is much more powerful. The method is called _RSA encryption_, after the last names of its inventors. The exact scheme is too complicated to present here, but it is not actually difficult to follow. You can find the details in http://yeolc... mt.edu/~rivest/rsapaper.pdf.
RSA is a remarkable encryption method. There are two keys: a public key and a private key. (See the figure.) You can post your public key on your business card (or in your e-mail signature block) and give it to any-

one. Then anyone can send you messages though only you can decrypt. Even if someone else knows the public key, and even if they try all the possible private keys, they cannot break the scheme and actually read the messages. In 1994, hundreds of researchers, collaborating over the Internet, cracked an RSA message encrypted with a 129-digit key. Messages are encrypted with a key of 230 digits or more are expected to be secure.
The inner workings of the algorithm obtain a _patent_ for it. A patent is a legal document that makes it an invention that society grants to an inventor. For a period of 20 years, the inventor has an exclusive right to its commercialization, may collect royalties from others wishing to manufacture the invention, and may even stop competitors from using it altogether. In return, the inventor must publish the invention so that others may learn from it, so that others can claim it after the monopoly period ends. The presumption is that in the absence

of patent law, inventors would be reluctant to go through the trouble of inventing, or they would try to cloak their inventions to prevent others from taking their devices.
There has been some controversy about the RSA patent. Had there not been patent protection, would the inventors have published the method anyway, thereby giving the benefit to society without the cost of the 20-year monopoly? In this case, the answer is probably yes. The inventors were university researchers, who live on salaries rather than sales receipts and are usually rewarded for their discoveries by a boost in their reputation and careers. Would their followers have been as active in discovering (and patenting) improvements? There is no way of knowing, of course. Is an algorithm even patentable, or is it a mathematical fact? Did the patent stifle research? Did they take the latter attitude for a long time. The RSA inventors and many others described their



## 程序运行

| 1 | Jacob | Sophia |
| 2 | Mason | Isabella |
| 3 | William | Emma |
| 4 | Jayden | Olivia |
| 5 | Noah | Ava |
| 6 | Michael | Emily |
| 7 | Ethan | Abigail |
| 8 | Alexander | Madison |
| 9 | Aiden | Mia |
| 10 | Daniel | Chloe |
| ... | | |
| 140 | Jaxon | Isabella |
| 141 | Jesse | Laila |
| 142 | Alice | Laila |
| 143 | Amy | |
| ... | | |
| 321 | Selena | |
| 322 | Maddison | |
| 323 | Giuliana | |
| 324 | Emilia |

以虚构电子设备而非算法的形式进行发明，以规避限制。如今，专利局会授予软件专利……RSA故事中还有另一个有趣的方面。一名程序员Phil Zimmerman开发了一个名为PGP（即“完美隐私”）的程序，该程序基于RSA。任何人都可以使用该程序加密消息，即使使用最强大的计算机，解密也不可行。你可以从GNU项目（http://www.gnupg.org）获取免费PGP计算机程序的副本。强大的加密方法的存在让美国政府极为头疼。罪犯和外国特工可以发送警察和情报机构无法解密的通信。政府曾考虑指控Zimmerman违反一项禁止出口武器弹药的法律，辩称他本应知道他的程序会出现在互联网上。已有严肃提案，禁止私人公民使用这些加密方法，或将密钥对执法部门保密。

![](img/750b92790cdabe8df976962ba8bc905d_390_0.png)

## 公钥加密

## 7.4 二进制文件和随机访问（可选）

在以下章节中，你将学习如何处理包含非文本数据的文件。你还将看到如何在文件中的任意位置读写数据。作为应用，我们将展示如何编辑图像文件。

### 7.4.1 读写二进制文件

存储数据有两种根本不同的方式：文本格式或二进制格式。在文本格式中，数据项以人类可读的形式表示为字符序列。例如，以文本形式，整数12,345存储为五个字符的序列：
"1" "2" "3" "4" "5":

在二进制形式中，数据项以字节表示。字节由8位组成，每位可以是0或1。一个字节可以表示256个值之一（256 = 2^8）。要表示更大的值，使用字节序列。整数通常存储为四个字节的序列。例如，整数123,456可以存储为64 226 1 0

（因为123,456 = 64 + 226 · 256 + 1 · 256^2）。包含图像和声音的文件通常以二进制格式存储其信息。二进制文件节省空间：如我们的示例所示，存储一个整数所需的字节比数字少。

如果将二进制文件加载到文本编辑器中，你将无法查看其内容。处理二进制文件需要编写专门用于读取或写入二进制数据的程序。我们将使用存储图像的二进制文件来说明处理步骤。

我们需要介绍关于二进制文件的几个技术问题。要以读取方式打开二进制文件，请使用以下命令：

```
infile = open(filename, "rb")
```

要以读取方式打开二进制文件，请使用模式字符串"rb"：要以写入方式打开二进制文件，请使用字符串"wb"。

请记住，open函数的第二个参数指示文件将以何种模式打开。在此示例中，模式字符串表示我们正以读取方式打开二进制文件。要以写入方式打开二进制文件，将使用模式字符串"wb"：

```
outFile = open(filename, "wb")
```

使用二进制文件时，你读取的不是文本字符串，而是单个字节。例如，使用以下调用读取四个字节：

```
theBytes = infile.read(4)
```

此函数返回的字节值存储在字节序列类型中。字节序列中的元素是0到255之间的整数值。要使用字节值本身，必须使用下标运算符从字节序列中检索它（就像它存储在列表中一样）：

```
value = theBytes[0]
```

如果要读取单个字节，可以将这两个步骤合并为单个操作：

```
value = infile.read(1)[0]
```

在正餐中，食物是依次供应的。在自助餐厅，你可以对所有食物项目进行“随机访问”。

![](img/750b92790cdabe8df976962ba8bc905d_392_0.png)

你使用write方法将一个或多个字节写入二进制文件。该方法要求以字节序列作为其参数。要创建该序列，请使用带有包含单个值的列表参数的bytes函数：

```
theBytes = bytes([64, 226, 1, 0])
outFile.write(theBytes)
```

### 7.4.2 随机访问

你可以通过在读写操作前移动文件标记，来访问随机访问文件中的任何位置。

迄今为止，你一次读取一个字符串并一次写入一个字符串，而不向前或向后跳过。这种访问模式称为顺序访问。在许多应用程序中，我们希望在不先读取所有前面项目的情况下访问文件中的特定项目。这种访问模式称为随机访问（参见图2）。随机访问中并没有什么“随机”的——该术语的意思是，你可以读取和修改文件中任何位置存储的任何项目。

每个文件都有一个特殊标记，指示文件中的当前位置（参见图2）。该标记用于确定下一个字符串的读取或写入位置。你可以将文件标记移动到文件中的特定位置。要将标记相对于文件开头定位，请使用以下方法调用：

```
inFile.seek(position)
```

你还可以将标记相对于其当前位置移动。例如，要将标记向前移动四个字节，请使用seek方法的第二个版本，其中第二个参数是SEEK_CUR，这是io模块中定义的常量。

```
inFile.seek(4, SEEK_CUR) # Move forward four bytes.
```

你还可以使用第一个参数的负值将标记向后移动：

```
inFile.seek(-3, SEEK_CUR) # Move backward three bytes.
```

![](img/750b92790cdabe8df976962ba8bc905d_392_1.png)

图2 顺序访问和随机访问

要确定文件标记的当前位置（从文件开头开始计数），请使用
position = infile.tell() # Get current position.

### 7.4.3 图像文件

不同类型的图像文件对图像信息和像素值使用不同的布局。

在本节中，你将了解BMP图像文件的文件格式。与更常见的GIF、PNG和JPEG格式不同，BMP格式非常简单，因为它不使用数据压缩。因此，BMP文件非常大，你很少在实际中遇到它们。但是，图像编辑器可以将任何图像转换为BMP格式。

BMP格式有不同的版本；我们将只介绍最简单、最常见的一种，有时称为24位真彩色格式。在此格式中，每个像素表示为三个字节的序列，分别对应蓝色、绿色和红色值。例如，青色（蓝色和绿色的混合）为255 255 0，红色为0 0 255，中灰色为128 128 128。

BMP文件以包含各种信息的头部开头。我们只需要以下项目：

| 位置 | 项目 |
| :--- | :--- |
| 2 | 此文件的大小（字节） |
| 10 | 图像数据的起始位置 |
| 18 | 图像宽度（像素） |
| 22 | 图像高度（像素） |

要从BMP文件读取一个整数，你需要读取四个字节（$b_0, b_1, b_2, b_3$），并使用以下公式将它们合并为单个整数值：
$b_0 + b_1 \cdot 256 + b_2 \cdot 256^2 + b_3 \cdot 256^3$

此任务的Python代码如下：

```python
thebytes = infile.read(4) # Read the 4 bytes.
result = 0 # Store the resulting integer.
base = 1

# Iterate through the bytes sequence and compute the integer.
for i in range(4) :
    result = result + thebytes[i] * base
    base = base * 256
```

（注意，$b_0$是1的系数，$b_3$是$256^3$的系数。这称为“小端”字节序。某些文件格式使用相反的字节序，称为“大端”，其中第一个字节是256最高幂的系数。处理二进制文件时，必须找出使用的字节序。）

图像存储为像素行序列，从图像的最底行开始。每个像素行包含一系列蓝/绿/红三元组。行尾用额外字节填充，使行中的字节数可被4整除（参见图3）。例如，如果一行由



### 图3 24位真彩色图像的BMP文件格式

merely three pixels, one cyan, one red, and one medium gray, the row would be encoded as

```
255 255 0 0 0 255 128 128 128 x y z
```

where x y z are padding bytes to bring the row length up to 12, a multiple of 4. It is these little twists that make working with real-life file formats such a joyful experience.

## 7.4.4 读取和显示 BMP 图像

To illustrate the processing of a binary file, we will create a Python program that can be used to display a BMP image file. The graphics module provided with your book can be used to create an image window that displays a digital image. To create the window, you use the command

```python
imgwin = ImageWindow(width, height)
```

This creates a window with a blank image of size width x height. The individual pixels of the image can be set to a specific color using the setPixel method. For example, to set the pixel in row 0, column 10 (counting from the top and left edges) to red, use these statements:

```python
row = 0
col = 10
red = 255
green = 0
blue = 0
imgwin.setPixel(row, col, red, green, blue)
```

Note that the order of the three color components (red/green/blue) are in the reverse order of how they are specified in a BMP image file. The ordering used with this method is the more traditional style.

This program (ch07/drawtriangle.py) creates an image of a red and a green triangle:

```python
from graphics import ImageWindow

imgwin = ImageWindow(200, 200)

for row in range(200) :
    for col in range(0, row) :
        imgwin.setPixel(row, col, 255, 0, 0)
        imgwin.setPixel(200 - row, 200 - col, 0, 255, 0)

imgwin.wait()
```

![](img/750b92790cdabe8df976962ba8bc905d_394_0.png)

You must call the wait method on the window object so that the window stays visible until the user is ready to close it.

To display a BMP image file, we need to load the byte values for each pixel in the image from the file and set the corresponding pixel in the image window. To begin the process, we open the binary file for reading and extract the necessary header information:

```python
# Open as a binary file.
imgFile = open(filename, "rb")
```

```python
# Extract the image information.
fileSize = readInt(imgFile, 2)
start = readInt(imgFile, 10)
width = readInt(imgFile, 18)
height = readInt(imgFile, 22)
```

The readInt function is a version of the algorithm introduced earlier for converting four successive bytes to an integer:

```python
def readInt(imgFile, offset) :
    # Move the file pointer to the given byte within the file.
    imgFile.seek(offset)

    # Read the 4 individual bytes and build an integer.
    theBytes = imgFile.read(4)
    result = 0
    base = 1
    for i in range(4) :
        result = result + theBytes[i] * base
        base = base * 256

    return result
```

The only difference is that we must use the seek method to first move the file marker to the position in the file where the related information is stored in the BMP file. The start value indicates the location of the first byte of the first pixel. To extract the individual bytes, we must move the marker to that position.

```python
imgFile.seek(start)
```

Now the individual pixels can be extracted and set in the image window:

```python
# The pixels are read starting with the bottom row.
for row in range(height - 1, -1, -1) :
    for col in range(width) :
        theBytes = imgFile.read(3) # Read the pixel bytes.
        blue = theBytes[0]
        green = theBytes[1]
        red = theBytes[2]

        # Set the corresponding pixel in the image window.
        imgwin.setPixel(row, col, red, green, blue)

# Skip the padding at the end of the row.
imgFile.seek(padding, SEEK_CUR)
```

The complete program is provided below. To try out the program, take one of your favorite images, use an image editor to convert to BMP format (or use queen-mary.bmp from the code files for this book), then run the program to view the image.

### ch07/viewimg.py

```python
##
# This program loads a BMP image and displays it in an image window.
#
from graphics import ImageWindow
from sys import exit
from os import SEEK_CUR

def main() :
    filename = input("Please enter the file name: ")

    # Open as a binary file.
    imgFile = open(filename, "rb")

    # Extract the image information.
    fileSize = readInt(imgFile, 2)
    start = readInt(imgFile, 10)
    width = readInt(imgFile, 18)
    height = readInt(imgFile, 22)

    # Scan lines must occupy multiples of four bytes.
    scanlineSize = width * 3
    if scanlineSize % 4 == 0 :
        padding = 0
    else :
        padding = 4 - scanlineSize % 4

    # Make sure this is a valid image.
    if fileSize != (start + (scanlineSize + padding) * height) :
        exit("Not a 24-bit true color image file.")

    # Create the image window.
    imgWin = ImageWindow(width, height)

    # Load the image into the ImageWin.
    imgFile.seek(start) # Go to the start of the pixels.

    # The pixels are read starting with the bottom row.
    for row in range(height - 1, -1, -1) :
        for col in range(width) :
            theBytes = imgFile.read(3) # Read the pixel bytes.
            blue = theBytes[0]
            green = theBytes[1]
            red = theBytes[2]

            # Set the pixel in the image window.
            imgWin.setPixel(row, col, red, green, blue)

    # Skip the padding at the end of the row.
    imgFile.seek(padding, SEEK_CUR)

    # Close the image file and wait for the window to be closed.
    imgFile.close()
    imgWin.wait()

# Gets an integer from a binary file.
# @param imgFile the file
# @param offset the offset at which to read the integer
# @return the integer starting at the given offset
#
def readInt(imgFile, offset):
    # Move the file pointer to the given byte within the file.
    imgFile.seek(offset)

    # Read the 4 individual bytes and build an integer.
    theBytes = imgFile.read(4)
    result = 0
    base = 1
    for i in range(4):
        result = result + theBytes[i] * base
        base = base * 256

    return result

# Start the program.
main()
```

## 7.4.5 处理图像文件

> A file can be opened for both reading and writing.

Up to this point, we have opened files for either reading or writing. But a file can be opened for both reading and writing using the open function with a plus (+) character in the mode string:

```python
binFile = open(filename, "rb+")
```

By opening a file for both reading and writing, you can read data from a file, process or manipulate it, and write it back to the file, generally to the same location from which it was read. This is a common task when working with image files.

Digital image processing is the use of computer algorithms to manipulate digital images. Simple manipulations can be performed that only change or reconfigure the pixels comprising the image without regard to the actual pixel values. More complex manipulations can require the use of filters or algorithms that adjust or modify the actual pixel values. Digital image processing has a wide range of uses from digital photography to applications in data compression, computer graphics, computer vision and robotics.

![](img/750b92790cdabe8df976962ba8bc905d_397_0.png)

![](img/750b92790cdabe8df976962ba8bc905d_397_1.png)

### 图4 一幅图像及其负片

We can apply a simple filter to a digital image that replaces an image with its negative. That is, turning white pixels to black, cyan to red, and so on. The result is a negative image of the kind that old-fashioned film cameras used to produce (see Figure 4).

To create the negative of a BMP image, you must extract the blue/green/red component values for each pixel

```python
theBytes = imgFile.read(3)
blue = theBytes[0]
green = theBytes[1]
red = theBytes[2]
```

and adjust the values using the equations:

```python
newBlue = 255 - blue
newGreen = 255 - green
newRed = 255 - red
```

After the pixels have been adjusted, the new values have to be written back to the file at the same location from which they were read

```python
imgFile.seek(-3, SEEK_CUR) # Go back 3 bytes to the start of the pixel.
imgFile.write(bytes([newBlue, newGreen, newRed]))
```

The complete program that processes a BMP image to convert the image to its negative follows. Exercises P7.24 and P7.25 ask you to produce more interesting effects.

### ch07/imageproc.py

```python
##
# This program processes a digital image by creating a negative of a BMP image.
#
from os import SEEK_CUR
def main() :
    filename = input("Please enter the file name: ")
    # Open as a binary file for reading and writing.
    imgFile = open(filename, "rb+")
    # Extract the image information.
    fileSize = readInt(imgFile, 2)
    start = readInt(imgFile, 10)
    width = readInt(imgFile, 18)
    height = readInt(imgFile, 22)
    # Scan lines must occupy multiples of four bytes.
    scanlineSize = width * 3
    if scanlineSize % 4 == 0 :
        padding = 0
    else :
        padding = 4 - scanlineSize % 4
    # Make sure this is a valid image.
    if fileSize != (start + (scanlineSize + padding) * height) :
        exit("Not a 24-bit true color image file.")
    # Move to the first pixel in the image.
    imgFile.seek(start)
```





# Process the individual pixels.
for row in range(height):    # For each scan line
    for col in range(width):   # For each pixel in the line
        processPixel(imgFile)

# Skip the padding at the end.
imgFile.seek(padding, SEEK_CUR)
imgFile.close()
```

# Processes an individual pixel.
# param imgFile the binary file containing the BMP image
def processPixel(imgFile) :
    # Read the image as individual bytes.
    theBytes = imgFile.read(3)
    blue = theBytes[0]
    green = theBytes[1]
    red = theBytes[2]
```

# Process the pixel.
newBlue = 255 - blue
newGreen = 255 - green
newRed = 255 - red
```

# Write the pixel.
imgFile.seek(-3, SEEK_CUR)    # Go back 3 bytes to the start of the pixel.
imgFile.write(bytes([newBlue, newGreen, newRed]))
```

# Gets an integer from a binary file.
# param imgFile the file
# param offset the offset at which to read the integer
# Return the integer starting at the given offset
def readInt(imgFile, offset) :
    # Move the file pointer to the given byte within the file.
    imgFile.seek(offset)

    # Read the 4 individual bytes and build an integer.
    theBytes = imgFile.read(4)
    result = 0
    base = 1
    for i in range(4) :
        result = result + theBytes[i] * base
        base = base * 256

    return result
```

# Start the program.
main()
```

![](img/750b92790cdabe8df976962ba8bc905d_399_0.png)

- 17. 用大白话说，以下代码段的作用是什么？
```python
binfile.seek(0)
binfile.write(bytes([0]))
```

- 18. 你将如何修改imageproc.py程序，以翻转每个像素的绿色和蓝色值，从而产生迷幻效果？

- 19. 如果在同一图像文件上运行两次imageproc.py程序，会发生什么？

- 20. 我们能否仅使用顺序访问来实现图像处理程序？如果不能，原因是什么？

- 21. 假设一个BMP文件以BMP格式存储一个100×100像素的图像，图像数据从偏移量64开始。总文件大小是多少？

**立即练习** 现在你可以尝试本章末尾的练习：R7.9、R7.10、P7.24。

## 7.5 异常处理

处理程序错误有两个方面：*检测*和*处理*。例如，open函数可以检测到尝试从不存在的文件读取的行为。但是，它无法处理该错误。处理错误的一种令人满意的方式可能是终止程序，或者要求用户提供另一个文件名。open函数无法在这两种替代方案之间进行选择。它需要将错误报告给程序的另一部分。

在Python中，*异常处理*提供了一种灵活的机制，用于将控制权从错误检测点传递给可以处理该错误的处理程序。在以下各节中，我们将详细介绍这种机制。

### 7.5.1 引发异常

要发出异常情况信号，请使用raise语句引发异常对象。

当你检测到错误条件时，你的工作非常简单。你只需*引发*一个适当的异常，然后就完成了。例如，假设有人试图从银行账户中提取过多资金。

```python
if amount > balance :
    # Now what?
```

首先查找合适的异常。Python库提供了许多标准异常，用于发出各种异常情况的信号。图5显示了最有用的异常。（异常按树形层次结构排列，更专门的异常位于树的底部。我们将在更多细节中在第10章讨论此类层次结构。）

四处寻找可能描述你情况的异常类型。ArithmeticError异常怎么样？余额为负数算算术错误吗？不，Python可以处理负数。要提取的金额是非法值吗？确实如此。它只是太大了。因此，让我们引发ValueError异常。

```python
if amount > balance :
    raise ValueError("Amount exceeds balance")
```

![](img/750b92790cdabe8df976962ba8bc905d_400_0.png)

*当你引发异常时，正常的控制流会被中断。这类似于在危险情况下切断电流的断路器。*

### 语法7.2 引发异常

```
Syntax raise exceptionObject

if amount > balance :
    raise ValueError("Amount exceeds balance")
balance = balance - amount
```

当你引发异常时，处理将在异常处理程序中继续。

当你引发异常时，执行不会继续执行下一条语句，而是转到异常处理程序。这是下一节的主题。

### 7.5.2 处理异常

将可能导致异常的语句放在try块中，将处理程序放在except子句中。

程序中的每个异常都应该在某个位置得到处理。如果异常没有处理程序，将打印错误消息，并且程序将终止。当然，这种未处理的异常会让程序用户感到困惑。

你使用try/except语句来处理异常。将该语句放置在程序中知道如何处理特定异常的位置。try块包含一个或多个可能导致你愿意处理的那种异常的语句。每个except子句包含异常类型的处理程序。

![](img/750b92790cdabe8df976962ba8bc905d_401_0.png)

图5 异常类层次结构的一部分

### 语法7.3 处理异常

```
Syntax
try :
    statement
    statement
    ...
except ExceptionType :
    statement
    statement
except ExceptionType as varName :
    statement
    statement
    ...

This function can raise an
IOError exception.

try :
    infile = open("input.txt", "r")
    line = infile.readline()
    process(line)
except IOError :
    print("Could not open input file.")
except Exception as exceptObj :
    print("Error:", str(exceptObj))

When an IOError is raised,
execution resumes here.

Additional except clauses
can appear here. Place
more specific exceptions
before more general ones.

This is the exception object
that was raised.
```

下面是一个示例：

```python
try :
    filename = input("Enter filename: ")
    infile = open(filename, "r")
    line = infile.readline()
    value = int(line)
    ...
except IOError :
    print("Error: file not found.")
except ValueError as exception :
    print("Error:", str(exception))
```

此try块中可能引发两个异常：

- 如果无法打开给定名称的文件，open函数可以引发IOError异常。
- 如果字符串包含无法作为整数字面量一部分的字符，int函数可以引发ValueError异常。

如果实际引发了这两个异常中的任何一个，则try块中其余的指令将被跳过。针对各种异常类型，会发生以下情况：

- 如果引发IOError异常，则执行IOError异常的except子句。
- 如果发生ValueError异常，则执行第二个except子句。
- 如果引发了任何其他异常，则不会被此try块中的任何except子句处理。它将保持引发状态，直到被另一个try块处理。

每个except子句包含一个处理程序。当except IOError子句的主体被执行时，try块中的某个函数因IOError异常而失败。在此处理程序中，我们只需打印一条错误消息，指示找不到文件。

现在再看一下第二个异常处理程序：

`except ValueError as exception :`

当此处理程序的主体被执行时，它会打印异常中包含的消息。当int函数无法将字符串转换为整数值时，它会引发ValueError异常。该函数将消息作为异常的一部分，其中包含它无法转换的字符串。例如，如果传递给int函数的字符串是"35x2"，则异常中包含的消息将是invalid literal for int() with base 10: '35x2'

要获取消息，我们必须能够访问异常对象本身。你可以使用as语法将异常对象存储在变量中：

`except ValueError as exception :`

当执行ValueError的处理程序时，exception被设置为异常对象。在我们的代码中，我们随后通过调用str(exception)获取消息字符串。你可以将此操作视为将异常对象转换为字符串。

当你引发异常时，可以提供自己的消息字符串。例如，当你调用

```python
raise ValueError("Amount exceeds balance")
```

时，异常的消息是作为构造函数参数提供的字符串。在这些示例except子句中，我们只是向用户说明问题的来源。通常，最好给用户另一个机会来提供正确的输入；有关解决方案，请参见第7.6节。

### 7.5.3 finally子句

> 一旦进入try块，finally子句中的语句就保证会被执行，无论是否引发异常。

偶尔，无论是否引发异常，你都需要采取一些措施。finally结构用于处理这种情况。下面是一个典型情况。

关闭输出文件很重要，以确保所有输出都写入文件。在以下代码段中，我们打开一个输出文件，调用一个或多个函数，然后关闭文件：

```python
outfile = open(filename, "w")
writeData(outfile)
outfile.close() # May never get here.
```

![](img/750b92790cdabe8df976962ba8bc905d_403_0.png)

无论旅途中发生了什么，所有外国来访者都必须经过护照检查。同样，finally子句中的代码始终会被执行，即使发生了异常。





## 语法 7.4 finally 子句

```
Syntax
try :
    statement
    statement
    ...
finally :
    statement
    statement
    ...

outfile = open(filename, "w")
try :
    writeData(outfile)
finally :
    outfile.close()
```

此代码可能引发异常。
文件必须在 try 块之外打开，以防打开失败。否则，finally 子句将尝试关闭一个未打开的文件。
此代码始终会被执行，即使在 try 块中引发了异常。

现在假设最后一行之前的某个方法或函数引发了异常。那么对 close 的调用将永远不会执行！你可以通过将对 close 的调用放在 finally 子句中来解决这个问题：

```
outfile = open(filename, "w")
try :
    writeData(outfile)
finally :
    outfile.close()
```

在正常情况下，不会有问题。当 try 块完成时，finally 子句会被执行，文件会被关闭。但是，如果发生异常，finally 子句也会在异常传递给其处理程序之前执行。

无论何时需要进行一些清理工作（例如关闭文件），都应使用 finally 子句，以确保无论方法如何退出，清理工作都会发生。

![](img/750b92790cdabe8df976962ba8bc905d_404_0.png)

- 22. 假设 balance 为 100，amount 为 200。执行这些语句后 balance 的值是多少？
  ```
  if amount > balance :
      raise ValueError("Amount exceeds balance")
  balance = balance - amount
  ```
- 23. 向银行账户存入金额时，我们无需担心透支问题——除非金额为负数。请编写一条语句，在这种情况下引发适当的异常。
- 24. 考虑以下程序
  ```
  try :
      infile = open("input.txt", "r")
      line = infile.readline()
      value = int(line)
      print(value)
  except IOError :
      print("Error opening file.")
  ```

假设给定文件名的文件存在且没有内容。跟踪执行流程。

- 25. 以下代码会引发什么类型的异常？你如何修改代码以防止这种情况？
  ```
  numbers = [1, 2, 3, 4]
  count = 0
  total = 0
  for value in numbers :
      total = total + value
  print(total / count)
  ```

- 26. 以下代码会引发什么异常？你应该怎么做以避免程序终止？
  ```
  numbers = [1, 2, 3, 4]
  n = len(numbers)
  for i in range(1, n + 1):
      print(myList[i])
  ```

## 练习

现在你可以尝试本章末尾的练习：R7.6、R7.7。

## 尽早抛出，延迟处理

当函数检测到无法解决的问题时，最好引发异常，而不是尝试想出一个不完美的修复方法。例如，假设一个函数期望从文件中读取一个数字，但文件中不包含数字。直接使用零值是一个糟糕的选择，因为它隐藏了实际问题，并可能在其他地方引起不同的问题。

相反，只有当函数能够真正补救情况时，才应该处理异常。否则，最好的补救方法就是让异常传播到其调用者，以便由合格的处理程序捕获。

这些原则可以用口号“尽早抛出，延迟处理”来概括。

> 一旦检测到问题，就立即引发异常。只有在问题可以被处理时才对其进行处理。

## 不要在同一个 try 语句中同时使用 except 和 finally

可以在一个或多个 except 子句之后使用 finally 子句。然后，当 try 块以以下三种方式之一退出时，finally 子句中的代码就会执行：

- 1. 完成 try 块的最后一条语句后。
- 2. 完成某个 except 子句的最后一条语句后，如果此 try 块捕获了异常。
- 3. 当在 try 块中引发了异常且未被捕获时。

将 except 和 finally 子句合并很诱人，但生成的代码可能难以理解，而且通常是不正确的。相反，应使用两条语句：

- 使用 try/finally 语句来关闭资源
- 使用单独的 try/except 语句来处理错误

例如，

```
try :
    outfile = open(filename, "w")
    try :
        Write output to outfile.
    finally :
        outfile.close()
except IOError :
    Handle exception.
```

如果 open 函数引发异常，嵌套语句可以正确工作。（完成练习 R7.17 以了解为什么不能使用单个 try 语句。）

## with 语句

因为用于打开和关闭文件的 try/finally 语句非常常见，Python 提供了一个特殊的快捷方式：

```
with open(filename, "w") as outfile :
    Write output to outfile.
```

这条 with 语句使用给定名称打开文件，将 outfile 设置为文件对象，并在到达语句末尾或引发异常时关闭文件对象。

## 7.6 应用：处理输入错误

本节将通过一个包含异常处理的示例程序进行讲解。该程序 analyzeData.py 会提示用户输入文件名。该文件应包含数据值。文件的第一行应包含值的总数，其余行包含数据。典型的输入文件如下所示：

```
3
1.45
-2.1
0.05
```

> 设计程序时，问问自己可能会发生哪些类型的异常。

可能出什么问题？主要有两个风险。

- 文件可能不存在。
- 文件中的数据格式可能不正确。

谁可以检测这些故障？当文件不存在时，open 函数会引发异常。处理输入值的函数在发现数据格式错误时需要引发异常。

可能引发哪些异常？当文件不存在时，open 函数会引发 IOError 异常，这在我们的情况中是合适的。当数据项少于预期，或文件不是以值的计数开头时，程序会引发 ValueError 异常。

> 对于每个异常，你需要决定程序的哪个部分可以完全处理它。

最后，当输入多于预期时，应引发带有适当消息的 RuntimeError 异常。

谁可以补救异常报告的故障？只有 analyzeData.py 程序的 main 函数与用户交互，因此它处理异常，打印适当的错误消息，并给用户另一次机会输入正确的文件：

```
done = False
while not done :
    try :
        Prompt user for file name.
        data = readFile(filename)
        Process data.
        done = True
    except IOError :
        print("Error: file not found.")
    except ValueError :
        print("Error: file contents invalid.")
    except RuntimeError as error:
        print("Error:", str(error))
```

main 函数中的前两个 except 子句在遇到错误数据或文件未找到时会提供人类可读的错误报告。第三个 except 子句在文件中的值多于预期时打印错误报告。由于没有可用于此类错误的标准异常，我们将使用通用的 RuntimeError 异常。通常，该异常用于多种类型的错误。处理此异常时，程序应打印引发时提供的消息。这需要使用 as 运算符访问异常对象并将其转换为字符串。

如果 main 函数中捕获的异常之外引发了其他异常，程序将中止，并打印异常消息以及引发异常的行号。此外，输出还包含导致异常的函数调用链以及进行调用的行号。这使程序员能够诊断问题。

以下 readFile 函数创建文件对象并调用 readData 函数。它不处理任何异常。如果输入文件存在问题（无论是因为文件不存在还是包含无效数据），该函数只是将异常传递给其调用者。

```
def readFile(filename) :
    inFile = open(filename, "r")
    try :
        return readData(inFile)
    finally :
        inFile.close()
```

注意 finally 子句如何确保即使发生异常也会关闭文件。

readData 函数读取值的数量，创建一个列表，并用数据值填充它。

```
def readData(inFile) :
    line = inFile.readline()
    numberOfValues = int(line) # May raise a ValueError exception.
    data = []

    for i in range(numberOfValues) :
        line = inFile.readline()
        value = int(line) # May raise a ValueError exception.
        data.append(value)
```





# 确保文件中没有更多值。
line = inFile.readline()
if line != "" :
    raise RuntimeError("End of file expected.")

return data

存在三种潜在错误：

- 文件可能不是以整数开头。
- 数据值的数量可能不足。
- 读取完所有数据值后，可能还有额外的输入。

在前两种情况下，当我们尝试将输入字符串转换为整数值时，int 函数会引发 ValueError 异常。由于此函数不知道在这种情况下该怎么做，它允许将异常发送到其他地方的处理程序。

当我们发现有额外的意外输入时，我们会引发 RuntimeError 异常并指定适当的消息。要查看异常处理的工作原理，请查看特定的错误场景：

- main 调用 readFile。
- readFile 调用 readData。
- readData 调用 int。
- 输入中没有整数，int 引发 ValueError 异常。
- readData 没有 except 子句。它会立即终止。
- readFile 没有 except 子句。它在执行 finally 子句并关闭文件后立即终止。
- main 中的第一个 except 子句用于 IOError 异常。当前正在引发的异常是 ValueError，此处理程序不适用。
- 下一个 except 子句用于 IOError 异常，执行在此处恢复。该处理程序向用户打印一条消息。之后，用户有机会再次输入文件名。请注意，处理数据的语句已被跳过。

此示例将错误检测（在 readData 函数中）与错误处理（在 main 函数中）分开。两者之间是 readFile 函数，它只是将异常传递下去。

## ch07/analyzedata.py

```
1 ##
2 # This program processes a file containing a count followed by data values.
3 # If the file doesn't exist or the format is incorrect, you can specify another file.
4 #
5
6 def main() :
7     done = False
8     while not done :
9         try :
10            filename = input("Please enter the file name: ")
11
12        data = readFile(filename)
# As an example for processing the data, we compute the sum.
total = 0
for value in data :
    total = total + value

print("The sum is", total)
done = True

except IOError :
    print("Error: file not found.")

except ValueError :
    print("Error: file contents invalid.")

except RuntimeError as error:
    print("Error:", str(error))

## Opens a file and reads a data set.
# @param filename the name of the file holding the data
# @return a list containing the data in the file

def readFile(filename) :
    infile = open(filename, "r")
    try :
        return readData(infile)
    finally :
        infile.close()

## Reads a data set.
# @param infile the input file containing the data
# @return the data set in a list

def readData(infile) :
    line = infile.readline()
    numberOfValues = int(line) # May raise a ValueError exception.
    data = []

    for i in range(numberOfValues) :
        line = infile.readline()
        value = int(line) # May raise a ValueError exception.
        data.append(value)

    # Make sure there are no more values in the file.
    line = infile.readline()
    if line != "" :
        raise RuntimeError("End of file expected.")

    return data

# Start the program.
main()
```

27. 为什么 readFile 函数不处理任何异常？
28. 考虑 readFile 函数中的 try/finally 语句。为什么文件在 try 块之外打开？
29. 假设用户指定了一个存在且为空的文件。跟踪 analyzedata.py 程序的执行流程。

**练习** 现在你可以尝试本章末尾的这些练习：R7.19, P7.13。

## 已解示例 7.2 显示场景文件

一些绘图应用程序允许你创建和保存一个场景，该场景由各种对象组成，以后可以通过编辑单个对象来更改。要保存场景，程序会创建一个数据文件，该文件存储场景中的每个对象及其相应的特征。

### 问题陈述

开发一个图形程序，可以从文本文件读取场景描述并在图形窗口中绘制场景。

![](img/750b92790cdabe8df976962ba8bc905d_410_0.png)

## 步骤 1 理解处理任务。

要提取场景数据，你必须首先了解用于存储它的格式。

我们的文件格式在多行中存储与画布相关的数据，并在单行中存储每个对象的数据。例如，以下文本文件保存了右侧所示简单场景（一盏路灯）的数据。

```
# Lamp post scene
300
300
blue
# The grass area is a green rectangle.
rect, 0, 250, dark green, dark green, 300, 50
# The fixture is a yellow circle.
oval, 112, 50, yellow1, yellow1, 75, 75
# The lamp post is a rectangle with a big X for decoration.
rect, 130, 120, black, gray, 40, 150
line, 140, 140, red, 160, 160
line, 140, 160, red, 160, 140
# Text drawn at the bottom of the scene.
text, 52, 285, white, Sample figure file, with 6 objects
```

![](img/750b92790cdabe8df976962ba8bc905d_410_1.png)

该格式假设文件中没有空行，并且以井号（#）开头的行是要忽略的注释。所有非注释行都包含与场景相关的数据。前三行（必需）包含与画布相关的参数：画布的宽度和高度以及背景颜色。每个额外的非注释行包含绘制四种对象之一（线、矩形、椭圆或文本）所需的参数。

每个对象的数据字段在单行中，由逗号分隔。前四个字段对所有对象都相同，包括：

- 对象类型，
- 由各种画布方法定义的 x 和 y 位置，以及
- 轮廓颜色。

对象类型由以下字符串之一指示："line"、"rect"、"oval" 或 "text"。轮廓颜色和填充颜色必须按名称指定。

可选字段取决于特定对象。对于文本对象，有一个额外字段，即要绘制的文本。对于矩形和椭圆，有三个额外字段：填充颜色和两个整数，分别指定矩形或椭圆的宽度和高度。

## 步骤 2 使用自顶向下方法设计算法。

在顶层，解决方案算法相当简单：

- 打开场景文件。
- 读取画布参数并配置窗口。
- 对于场景中的每个对象
    - 读取对象描述并绘制对象。

为简单起见，我们直接在程序中指定文件名。为了使程序更有用，文件名应通过提示或从命令行获取。我们将为配置窗口、读取对象描述和绘制对象这三个主要任务创建函数。

main 函数按以下方式实现此算法：

```
def main() :
    infile = open("lampost.fig", "r")

    win = configureWindow(infile)
    canvas = win.canvas()

    objData = extractNextLine(infile)
    while objData != "" :
        drawObject(objData, canvas)
        objData = extractNextLine(infile)

    win.wait()
```

## 步骤 3 创建和配置图形窗口。

这只是从输入文件中提取前三个值，并使用它们来创建和配置图形窗口的问题：

```
def configureWindow(infile) :
    # Extract the window size.
    width = int(extractNextLine(infile))
    height = int(extractNextLine(infile))

    # Extract the background color.
    color = extractNextLine(infile)
    color = color.strip()

    # Create the window and set the background color.
    win = GraphicsWindow(width, height)
    canvas = win.canvas()
    canvas.setBackground(color)

    # Return the window object.
    return win
```

困难的部分是从输入文件中实际提取数据，这将在下一步中描述。

## 步骤 4 从文件中提取非注释行。

文件中以井号开头的任何行都被视为注释。提取单个值或一行数据不再像从文件读取一行那样简单。相反，我们有



为了跳过任何注释并提取第一个非注释行。因为每次从文件读取时都需要这样做，我们将创建一个辅助函数来执行此任务。

要跳过注释，我们从文件中读取一行并测试第一个字符是否为井号。如果不是，则返回该行。如果是井号符号，我们读取并测试另一行，直到找到非注释行或到达文件末尾：

```
## Extracts a single non-comment line from the text file.
# @param infile the text file containing the scene description
# @return the next non-comment line as a string or the empty string if the
# end of file was reached
#
def extractNextLine(infile) :
    line = infile.readline()
    while line == "" or line[0] == "#" :
        line = infile.readline()
    return line
```

## 第5步 读取对象描述并绘制对象。

数据文件中的每个非注释行（三个画布参数除外）都包含一个对象描述。读取该行后，可以将其拆分为五部分——前四个字段是所有对象共享的，剩余字段位于拆分的第五部分。我们这样做是因为文本对象的最后一个字段包含要绘制的字符串，而该字符串可能包含逗号。为了防止逗号导致额外的拆分，我们将拆分次数限制为四次，并保持文本对象的字符串完整。

拆分原始字符串后，我们为对象设置轮廓颜色，因为所有对象都有轮廓颜色。接下来，我们检查正在绘制的对象类型。如果对象是文本对象，我们只需绘制拆分最后部分中的字符串。对于其他对象类型，字符串将包含两个或三个值。这些值将是线条端点的x和y坐标，或矩形或椭圆的填充颜色、宽度和高度。我们再次拆分字符串以检索这些值。读取描述并绘制对象的函数是：

```
## Draws a single object on the canvas based on the description extracted
# from a scene file.
# @param objData a string containing the description of an object
# @param canvas the canvas on which to draw
#
def drawObject(objData, canvas) :
    # Extract the object data. All objects share the first 4 fields.
    parts = objData.split(":", 4) # Split into 5 parts.
    objectType = parts[0].strip()
    x = int(parts[1])
    y = int(parts[2])
    outline = parts[3].strip()
    params = parts[4].strip()
    # Set the object color. All objects have an outline color.
    canvas.setOutline(outline)
    # The last substring from the split contains the parameters for the
    # given object, which depends on the type of the object.
    if objectType == "text" :
        canvas.drawText(x, y, params)
    else :
        values = params.split(".")
        if objectType == "line" :
            endX = int(values[0])
            endY = int(values[1])
            canvas.drawLine(x, y, endX, endY)
        else :
            # Extract the fill color and set the canvas to use it.
            fill = values[0].strip()
            canvas.setFill(fill)
            # Extract the width and height and use them to draw the object.
            width = int(values[1])
            height = int(values[2])
            if objectType == "rect":
                canvas.drawRect(x, y, width, height)
            elif objectType == "oval":
                canvas.drawOval(x, y, width, height)
```

## 第6步 将所有函数合并到单个Python源文件中。有关完整程序，请参阅源代码中的ch07/drawscene.py。

![](img/750b92790cdabe8df976962ba8bc905d_413_0.png)

## 计算机与社会 7.2 阿丽亚娜火箭事件

欧洲空间局（ESA）是欧洲对应于NASA的机构，已成功将许多卫星和科学实验发射入太空。然而，当新的火箭版本——阿丽亚娜5号——于1996年6月4日从ESA在法属圭亚那库鲁的发射场发射时，火箭在起飞后约40秒偏离了航道。火箭以超过20度的攻角飞行，然后直立起来，产生了如此大的空气动力学力，以至于助推器分离，触发了自动自毁机制。火箭自行爆炸了。

此次事故的根本原因是一个未处理的异常。火箭包含两个相同的设备（称为冗余惯性系统），用于处理测量设备的飞行数据，并将数据转换为关于火箭位置的信息。

机载计算机使用位置信息来控制助推器。相同的惯性参考系统和计算机软件在阿丽亚娜4号上运行良好。然而，由于火箭设计的变化，其中一个传感器测得的加速度力比阿丽亚娜4号遇到的更大。该值表示为浮点数，然后转换为16位整数。用于设备软件的Ada语言，如果浮点数太大无法转换为整数，则会生成异常。不幸的是，设备的程序员决定这种情况永远不会发生，因此没有提供异常处理程序。

异常被触发，由于没有处理程序，设备自行关闭。机载计算机感知到设备故障并切换到备份设备。然而，该设备也出于完全相同的原因自行关闭了，这是火箭设计师没有预料到的。他们认为设备可能因机械原因故障，两台设备出现相同机械故障的可能性被认为微乎其微。此时，火箭没有导航信息并偏离了航道。

也许如果软件没有那么周全，情况会更好？如果它忽略了溢出，设备就不会被关闭。它会计算出错误的数据。但随后设备会报告错误的位置数据并采取纠正措施。相反，致命异常处理本应捕获实现异常并想出某种策略来重新计算飞行数据。显然，在这种情况下，放弃不是一个合理的选择。

异常处理机制的优势在于它使这些问题对程序员来说变得明确。

![](img/750b92790cdabe8df976962ba8bc905d_413_1.png)

阿丽亚娜火箭的爆炸

## 开发读写文件的程序。

- 打开文件时，需提供磁盘上存储的文件名以及打开文件的模式。
- 处理完文件后，关闭所有文件。
- 使用readline方法从文件中获取文本行。
- 使用write方法或print函数向文件写入。

## 能够处理文件中的文本。

- 可以遍历文件对象以读取文件中的文本行。
- 使用rstrip方法从文本行中删除换行符。
- 使用split方法将字符串拆分为单个单词。
- 使用read方法读取一个或多个字符。

## 处理程序的命令行参数。

- 从命令行启动的程序在sys模块定义的argv列表中接收命令行参数。

![](img/750b92790cdabe8df976962ba8bc905d_414_0.png)

## 开发读写二进制文件的程序。

- 要以读取模式打开二进制文件，请使用模式字符串"rb"；要以写入模式打开，请使用模式字符串"wb"。
- 可以通过在读取或写入操作之前移动文件标记来访问随机访问文件中的任何位置。
- 不同类型的图像文件为图像信息和像素值使用不同的布局。
- 文件可以同时以读取和写入模式打开。

![](img/750b92790cdabe8df976962ba8bc905d_414_1.png)

## 使用异常处理将控制权从错误位置转移到错误处理程序。

- 要发出异常情况信号，请使用raise语句引发异常对象。
- 引发异常时，处理将在异常处理程序中继续。
- 将可能导致异常的语句放在try块中，将处理程序放在except子句中。
- 一旦进入try块，finally子句中的语句将保证执行，无论是否引发异常。
- 一检测到问题就立即引发异常。仅在可以处理问题时才对其进行处理。

![](img/750b92790cdabe8df976962ba8bc905d_414_2.png)

![](img/750b92790cdabe8df976962ba8bc905d_414_3.png)

## 在处理输入的程序中使用异常处理。

- 设计程序时，问自己可能发生哪些类型的异常。
- 对于每个异常，需要决定程序的哪个部分可以胜任地处理它。





## REVIEW QUESTIONS

- **R7.1** 如果你尝试打开一个不存在的文件进行读取，会发生什么？如果你尝试打开一个不存在的文件进行写入，会发生什么？

- **R7.2** 如果你尝试打开一个文件进行写入，但该文件或设备受写保护（有时称为只读），会发生什么？尝试用一个短测试程序试一下。

- **R7.3** 如何打开文件名中包含反斜杠的文件，例如 c:\temp\output.dat？

- **R7.4** 如果程序 WooZle.py 使用以下命令启动
  `python wooZle.py -Dname=piglet -Teeore -v heff.txt a.txt lump.txt`
  那么 argv[0], argv[1] 等等的值分别是多少？

- **R7.5** 抛出异常和处理异常有什么区别？

- **R7.6** 当你的程序执行 raise 语句时，接下来执行哪条语句？

- **R7.7** 如果异常没有匹配的 except 子句，会发生什么？

- **R7.8** 你的程序可以对 except 子句接收到的异常对象做什么？

- **R7.9** 顺序访问和随机访问有什么区别？

- **R7.10** 文本文件和二进制文件有什么区别？

- **R7.11** 什么是文件标记？如何移动它？如何确定其当前位置？

- **R7.12** 如果你尝试将文件标记移动到文件末尾之后，会发生什么？尝试一下并报告你的结果。

- **R7.13** 给出一个输出语句，以 ISO 8601 格式写入日期和时间，例如
  2011-03-01 09:35
  假设日期和时间分别存储在名为 year、month、day、hour、minute 的五个整数变量中。

- **R7.14** 给出一个输出语句，写入包含产品描述、数量、单价和总价（美元和美分）的一行表格。你希望列对齐，如下所示：

| 项目 | 数量 | 单价 | 总价 |
|---|---|---|---|
| 烤面包机 | 3 | $29.95 | $89.85 |
| 吹风机 | 1 | $24.95 | $24.95 |
| 车载吸尘器 | 2 | $19.99 | $39.98 |

- **R7.15** 什么是命令行？程序如何读取其命令行？

- **R7.16** 与 try/except 块一起使用的 finally 子句的目的是什么？给出一个使用示例。

- **R7.17** 编程提示 7.2 建议你使用 try/except 语句来处理异常，并使用单独的 try/finally 语句来关闭文件。如果将两者合并为一个语句，如下所示，并且 open 函数引发了异常，会发生什么？

```
try :
    outfile = open(filename, "w")
    Write output:
except IOError :
    Handle exception.
finally :
    outfile.close()
```

你可以通过将 open 的调用移到 try 块之外来解决这个问题。那么你会遇到什么问题？

- **R7.18** 当引发异常、finally 子句的代码执行，并且该代码引发了与原始异常不同类型的异常时，会发生什么？哪个异常会被外围子句捕获？编写一个示例程序来试一下。

- **R7.19** 假设第 7.6 节中的程序读取包含以下值的文件：
  1
  2
  3
  4
  结果是什么？该程序如何改进以给出更准确的错误报告？

## PROGRAMMING EXERCISES

- **P7.1** 编写一个程序，执行以下任务：
  打开名为 hello.txt 的文件。
  将消息 "你好，世界！" 存储在文件中。
  关闭文件。
  再次打开同一文件。
  将消息读入字符串变量并打印它。

- **P7.2** 编写一个程序，读取包含文本的文件。读取每一行并将其发送到输出文件，前面加上行号。如果输入文件是
  Mary had a little lamb
  Whose fleece was white as snow.
  And everywhere that Mary went,
  The lamb was sure to go!
  那么程序生成的输出文件为
  1 Mary had a little lamb
  2 Whose fleece was white as snow.
  3 And everywhere that Mary went,
  4 The lamb was sure to go!
  提示用户输入输入和输出文件名。

![](img/750b92790cdabe8df976962ba8bc905d_416_0.png)

- **P7.3** 重复练习 P7.2，但允许用户在命令行上指定文件名。如果用户没有指定任何文件名，则提示用户输入名称。

- **P7.4** 编写一个程序，读取包含两列浮点数的文件。提示用户输入文件名。打印每列的平均值。

- **P7.5** 编写一个程序，询问用户文件名，并打印该文件中的字符数、单词数和行数。

- **P7.6** 编写一个程序 find.py，搜索命令行上指定的所有文件，并打印出包含指定单词的所有行。例如，如果你调用 python find.py ring report.txt address.txt homework.py，那么程序可能会打印
  report.txt: has broken up an international ring of DVD bootleggers that
  address.txt: Kris Kringle, North Pole
  address.txt: Homer Simpson, Springfield
  homework.py: string = "text"
  指定的单词始终是第一个命令行参数。

- **P7.7** 编写一个程序，检查文件中所有单词的拼写。它应该读取文件中的每个单词，并检查它是否包含在单词列表中。大多数 Linux 系统中文件 /usr/share/dict/words 提供了单词列表。（如果你无法访问 Linux 系统，你的教师应该能为你提供一份副本。）程序应打印出在单词列表中找不到的所有单词。

- **P7.8** 编写一个程序，将文件的每一行替换为其逆序。例如，如果你运行 python reverse.py hello.py，那么 hello.py 的内容将更改为 .margorp nohtyP tsrif VM # ")idrol( ,olleH"tnirp 当然，如果你在同一文件上运行两次 Reverse，你会得到原始文件。

- **P7.9** 编写一个程序，读取文件中的每一行，反转其行，并将它们写入另一个文件。例如，如果文件 input.txt 包含行 Mary had a little lamb Its fleece was white as snow And everywhere that Mary went The lamb was sure to go. 并且你运行 reverse.py input.txt output.txt，那么 output.txt 包含 The lamb was sure to go. And everywhere that Mary went Its fleece was white as snow Mary had a little lamb

- **P7.10** 从社会保障管理局获取往年婴儿名字的数据。将表格数据粘贴到名为 babynames2010.txt 等的文件中。修改 babynames.py 程序，使其提示用户输入文件名。你能发现频率中的趋势吗？

- **P7.11** 编写一个程序，读取 ch07/babynames.txt 并生成两个文件 boynames.txt 和 girlnames.txt，分别分离男孩和女孩的数据。

- **P7.12** 编写一个程序，读取与 ch07/babynames.txt 相同格式的文件，并打印既是男孩名字又是女孩名字的所有名字（例如 Alexis 或 Morgan）。

- **P7.13** 编写一个程序，要求用户输入一组浮点数值。当用户输入的值不是数字时，给用户第二次机会输入该值。两次机会后，停止读取输入。将所有正确指定的值相加，并在用户完成数据输入时打印总和。使用异常处理来检测不正确的输入。

- **P7.14** 使用专题 7.4 中描述的机制，编写一个程序，从网页读取所有数据并将其写入文件。提示用户输入网页 URL 和文件。

- **P7.15** 使用专题 7.4 中描述的机制，编写一个程序，从网页读取所有数据并打印形式为
  <a href="link">link text</a>
  的所有超链接。如果你的程序可以跟随它找到的链接，并在那些网页中查找链接，则可获额外学分。（这是 Google 等搜索引擎查找网站的方法。）

- **P7.16** 为了读取网页（专题 7.4），你需要知道其字符编码（专题 7.3）。编写一个程序，将网页 URL 作为命令行参数，并以正确的编码获取页面内容。确定编码的方法如下：
  - 1. 调用 urlopen 后，调用 input.headers["content-type"]。你可能会得到诸如 "text/html; charset=windows-1251" 的字符串。如果是，请使用 charset 属性的值作为编码。
  - 2. 使用 "latin_1" 编码读取第一行。如果文件的前两个字节是 254 255 或 255 254，则编码为 "utf-16"。如果文件的前三个字节是 239 187 191，则编码为 "utf-8"。
  - 3. 继续使用 "latin_1" 编码读取页面，并查找形式为
    encoding=...
    或
    charset=...
    的字符串。如果找到匹配项，提取字符编码（丢弃任何周围的引号），并使用该编码重新读取文档。
    如果这些都不适用，写一条错误消息，说明无法确定编码。

- **P7.17** 编写一个程序 copyfile，将一个文件复制到另一个文件。文件名在命令行上指定。例如，
  copyfile report.txt report.sav





## P7.19

编写一个程序，将多个文件的内容连接到一个文件中。例如，cat files chapter1.txt chapter2.txt chapter3.txt book.txt 会生成一个长文件 book.txt，其中包含 chapter1.txt、chapter2.txt 和 chapter3.txt 的内容。目标文件始终是命令行上指定的最后一个文件。

## P7.20

随机单表代换密码。凯撒密码将所有字母移动固定的数量，远远太容易破解了。这里有个更好的主意。作为密钥，不要使用数字，而要使用单词。假设关键字是 FEATHER。首先删除重复字母，得到 FEATHR，然后按逆序追加字母表中的其他字母。

按以下方式加密字母：

| | A | B | C | D | E | F | G | H | I | J | K | L | M | N | O | P | Q | R | S | T | U | V | W | X | Y | Z |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| | F | E | A | T | H | R | Z | Y | X | W | V | U | S | Q | P | O | N | M | L | K | J | I | G | D | C | B |

编写一个程序，使用此密码加密或解密文件。例如，crypt -d -k FEATHER encrypt.txt output.txt 使用关键字 FEATHER 解密文件。如果不提供关键字，则是错误。

## P7.21

字母频率。如果使用练习 P7.20 的密码加密文件，其中的所有字母都会被打乱，看起来似乎没有希望在不知道关键字的情况下解密它。猜测关键字似乎也无望。可能的关键字实在太多了。但是，受过解密训练的人能够立即破解这个密码。英文字母的平均频率是众所周知的。最常见的字母是 E，出现的频率约为 13%。以下是字母的平均频率。

| A | 8% | H | 4% | O | 7% | V | 1% |
|---|---|---|---|---|---|---|---|
| B | <1% | I | 7% | P | 3% | W | 2% |
| C | 3% | J | <1% | Q | <1% | X | <1% |
| D | 4% | K | <1% | R | 8% | Y | 2% |
| E | 13% | L | 4% | S | 6% | Z | <1% |
| F | 3% | M | 3% | T | 9% | | |
| G | 2% | N | 8% | U | 3% | | |

编写一个程序，读取输入文件并显示该文件中的字母频率。这样的工具将帮助破解密码。如果加密文件中出现频率最高的字母是 H 和 K，那么它们很有可能是 E 和 T 的加密结果。以类似上面的表格显示结果，并确保列对齐。

## P7.22

维吉尼亚密码。为了击败简单的字母频率分析，维吉尼亚密码根据输入文档中字母的位置，将字母编码为几种密码字母中的一种。选择一个关键字，例如 TIGER。然后按以下方式编码输入文本的第一个字母：

| | A | B | C | D | E | F | G | H | I | J | K | L | M | N | O | P | Q | R | S | T | U | V | W | X | Y | Z |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| | T | U | V | W | X | Y | Z | A | B | C | D | E | F | G | H | I | J | K | L | M | N | O | P | Q | R | S |

编码字母表只是将常规字母表移动到从关键字 TIGER 的第一个字母 T 开始。第二个字母根据以下映射加密。

| | A | B | C | D | E | F | G | H | I | J | K | L | M | N | O | P | Q | R | S | T | U | V | W | X | Y | Z |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| | I | J | K | L | M | N | O | P | Q | R | S | T | U | V | W | X | Y | Z | A | B | C | D | E | F | G | H |

输入文本的第三、第四和第五个字母使用以字符 G、E 和 R 开头的字母表序列加密，依此类推。因为密钥只有五个字母长，输入文本的第六个字母的加密方式与第一个字母相同。

编写一个程序，根据此密码加密或解密输入文本。

## P7.23

Playfair 密码。阻碍加密文本简单字母频率分析的另一种方法是将字母对一起加密。实现此目的的一个简单方案是 Playfair 密码。选择一个关键字并从中删除重复字母。然后将关键字和字母表中剩余的字母填入一个 5 x 5 方阵。（由于只有 25 个方格，I 和 J 被视为相同的字母。）以下是使用关键字 PLAYFAIR 的这种排列。

| P | L | A | Y | F |
|---|---|---|---|---|
| I | R | B | C | D |
| E | G | H | K | M |
| N | O | Q | S | T |
| U | V | W | X | Z |

要加密一个字母对，例如 AM，请查看角点为 A 和 M 的矩形：

| P | L | A | Y | F |
|---|---|---|---|---|
| I | R | B | C | D |
| E | G | H | K | M |
| N | O | Q | S | T |
| U | V | W | X | Z |

该字母对的编码是通过查看矩形的另外两个角点形成的，在此例中为 FH。如果两个字母恰好在同一行或同一列，例如 GO，只需交换这两个字母。解密以同样的方式进行。

编写一个程序，根据此密码加密或解密输入文本。

## P7.24

编写一个程序，编辑图像文件，将蓝色和绿色值降低 30%，使其产生“日落”效果。

![](img/750b92790cdabe8df976962ba8bc905d_420_0.png)

## P7.25

编写一个程序，编辑图像文件，将其转换为灰度图。

![](img/750b92790cdabe8df976962ba8bc905d_421_0.png)

将每个像素替换为具有相同灰度级的蓝色、绿色和红色分量的像素。灰度级通过加上 30% 的红色级、59% 的绿色级和 11% 的蓝色级来计算。（人眼中感应颜色的锥细胞对红色、绿色和蓝色光的敏感度不同。）

## P7.26

垃圾邮件。编写一个程序，读取两个文件：模板和数据库。模板文件包含文本和标签。标签的形式为 [1] [2] [3]...，需要替换为当前数据库记录中的第一、第二、第三...字段。

典型的数据库如下所示：

| | | | | | | |
|---|---|---|---|---|---|---|
| Mr. | Harry | Morgan | 1105 Torre Ave. | Cupertino | CA | 95014 |
| Dr. | John | Lee | 702 Ninth Street Apt. 4 | San Jose | CA | 95109 |
| Miss | Evelyn | Garcia | 1101 S. University Place | Ann Arbor | MI | 48105 |

以下是典型的表单信：

```
To:
[1] | [2] | [3]
[4]
[5], [6] | [7]

Dear [1] | [3]:

You and the [3] family may be the lucky winners of $10,000,000 in the Python clearinghouse sweepstakes! ...
```

## P7.27

编写一个程序，从三个文件中查询信息。第一个文件包含一组人员的姓名和电话号码。第二个文件包含一组人员的姓名和社会安全号码。第三个文件包含一组人员的社会安全号码和年收入。人员组应有重叠，但不必完全相同。您的程序应要求用户输入电话号码，然后打印姓名、社会安全号码和年收入（如果可以确定该信息）。

## P7.28

编写一个程序，打印学生成绩报告。有一个名为 classes.txt 的文件，包含学院开设的所有课程名称，例如

```
classes.txt
CSC1
CSC2
CSC46
CSC151
MTH121
...
```

对于每个班级，都有一个包含学生 ID 号和成绩的文件：

```
CSC2.txt
11234 A-
12547 B
16753 B+
21886 C
.
.
.
```

编写一个程序，要求输入学生 ID，并通过搜索所有班级文件为该学生打印成绩报告。以下是示例报告

```
Student ID 16753
CSC2 B+
MTH121 C+
CHM1 A
PHY50 A-
```

## Business P7.29

酒店销售人员在文本文件中记录销售。每行包含以下内容，用分号分隔：客户名称、销售的服务（例如晚餐、会议、住宿等）、销售金额和活动日期。编写一个程序，读取此类文件并显示每个服务类别的总金额。如果文件不存在或格式不正确，则显示错误。

## Business P7.30

编写一个程序，读取如练习 P7.29 所述的文本文件，并为每个服务类别写入一个单独的文件，包含该类别的条目。将输出文件命名为 Dinner.txt、Conference.txt 等。

## Business P7.31

店主在文本文件中记录每日现金交易。每行包含三项：发票号码、现金金额，以及如果金额已付则为字母 P，如果已收则为字母 R。各项之间用空格分隔。编写一个程序，提示店主输入当天期初和期末的现金金额以及文件名。您的程序应检查当天实际的现金金额是否等于预期值。

## Science P7.32

如下图所示开关闭合后，电容器两端的电压（伏特）由方程 v(t) = B(1 - e^(-t/(RC))) 表示

![](img/750b92790cdabe8df976962ba8bc905d_422_0.png)

假设电路的参数为 B = 12 伏特，R = 500 欧姆，C = 0.25 微法拉。因此 v(t) = 12(1 - e^(-0.008t))，其中 t 的单位为微秒。读取包含 B、R、C 的值以及 t 的起始值和结束值的文件 params.txt。将时间 t 的值和



对应的电容电压 v(t)，其中 t 从给定的起始值以 100 个步骤变化到给定的结束值。在我们的示例中，如果 t 从 0 变化到 1,000 µs，则输出文件中的第十二项将是：

```
110 7.02261
```

## Science P7.33

下图显示了练习 P7.32 中电路的电容电压图。电容电压从 0 伏特增加到 B 伏特。“上升时间”定义为电容电压从 v1 = 0.05 × B 变化到 v2 = 0.95 × B 所需的时间。

![](img/750b92790cdabe8df976962ba8bc905d_423_0.png)

文件 rc.txt 包含时间 t 和相应的电容电压 v(t) 的值列表。以 µs 为单位的时间和以伏特为单位的相应电压打印在同一行上。例如，行

```
110 7.02261
```

表示当时间为 110 µs 时，电容电压为 7.02261 伏特。数据文件中的时间是递增的。

编写一个程序，读取文件 rc.txt 并使用数据计算上升时间。用文件最后一行的电压近似 B，并找到最接近 0.05 × B 和 0.95 × B 的数据点。

## Science P7.34

假设一个文件以以下格式包含共价键的键能和键长：

![](img/750b92790cdabe8df976962ba8bc905d_423_1.png)

| 单键、双键或三键 | 键能 (kJ/mol) | 键长 (nm) |
|---|---|---|
| C-C | 370 | 0.154 |
| C=C | 680 | 0.13 |
| C≡C | 890 | 0.12 |
| C-H | 435 | 0.11 |
| C-N | 305 | 0.15 |
| C-O | 360 | 0.14 |
| C-F | 450 | 0.14 |
| C-Cl | 340 | 0.18 |
| O-H | 500 | 0.10 |
| O-O | 220 | 0.15 |
| O=Si | 375 | 0.16 |
| N≡H | 430 | 0.10 |
| N=O | 250 | 0.12 |
| F-F | 160 | 0.14 |
| H-H | 435 | 0.074 |

编写一个程序，接受来自某一列的数据，并返回存储文件中其他列的相应数据。如果输入数据匹配不同的行，则返回所有匹配行的数据。例如，键长输入为 0.12 时，应返回三键 C≡C 和键能 890 kJ/mol，以及单键 N=O 和键能 250 kJ/mol。

## ANSWERS TO SELF-CHECK QUESTIONS

- 1. 运行时错误发生，因为文件不存在。
- 2. 文件以写入方式打开，并被清空。
- 3. 文件以读取方式打开，但应以写入方式打开。
- 4. 无法从已关闭的文件中读取。对 close 方法的调用应放在循环之后。
- 5. 将“处理该行”替换为 print(line.upper())
- 6. outfile.write("Hello\n") outfile.write("World\n")
- 7. words 是 "hello"，word2 是 "World!"
- 8. line = infile.readline() parts = line.split() salary = float(parts[0]) name = parts[1].rstrip()
- 9. x1 被设置为 6000000.0，因为 "6E6" 是该值的科学计数法。最后一条语句将导致 ValueError 异常，因为在 Python 中逗号不被视为浮点数的一部分。
- 10. for line in infile: line = line.rstrip() if line != "N/A": value = float(line) 处理 value。

- 11. for i in range(26): char = chr(i + 65) print("%-4s%5d" % (char, letterCounts[i]))
- 12. argv[0] 是 "cipher.py"，argv[1] 是 "-d"，argv[2] 是 "file1.txt"。

| 键 | 输入文件 | 输出文件 | i | 参数 |
|---|---|---|---|---|
| 5 | wall | null | 0 | -d |
| -9 | file1.txt | | | file1.txt |

- 14. 程序将正确运行。解析选项的循环不依赖于选项出现的位置。
- 15. FDHVDU
- 16. 在第 21 行之后添加 elif option == "-k": key = int(argv[i].lstrip("-k")) 并更新使用信息。
- 17. 它将文件的初始字节替换为 0。

18. 将第 53–55 行更改为
newBlue = green
newRed = red
newGreen = blue
这将交换绿色和蓝色分量。

19. 你会得到原始图像。

20. 你可以按顺序读取标题值和像素数据，但为了更新像素，我们必须将文件标记移回以覆盖原始值。

21. 每行需要 3 × 100 字节。没有填充，因为该数字可被 4 整除。总大小为 3 × 100 × 100 + 64 = 30,064 字节。

22. 它仍然是 100。最后一条语句未执行，因为引发了异常。

23. if amount < 0 :
    raise ValueError("Negative amount")

24. open 函数成功，因为文件存在。int 函数引发 ValueError 异常。这不是 IOError。因此，错误未被捕获。由于没有其他处理程序，将打印错误消息并终止程序。

25. 将引发 ZeroDivisionError 异常。
count 应分配列表的大小。

26. 将引发 IndexError 异常，因为循环遍历值 1、2、3、4，但列表的索引范围从 0 到 3。将 range 函数的参数更改为 range(0, n)。

27. 异常最好在 main 函数中处理。

28. 如果在 try 块内打开文件，并且在打开文件时引发异常，则由于错误，infile 变量将未定义，但 finally 子句将尝试使用未定义的 infile 变量。

29. main 调用 readfile，readfile 调用 readData。调用 value = int(line) 引发 ValueError 异常。readfile 函数不处理它，因此它传播回 main，在 main 中进行处理。将打印错误消息，用户可以指定另一个文件。

30. 我们希望引发该异常，以便其他人可以处理错误数据文件的问题。

# 集合和字典

![](img/750b92790cdabe8df976962ba8bc905d_426_0.png)

## 章节目标

- 构建和使用集合容器
- 学习处理数据的常见集合操作
- 构建和使用字典容器
- 使用字典进行表查找
- 处理复杂数据结构

## 章节内容

- **8.1 集合** 404
- 工作示例 8.1：唯一单词 411
- 编程提示 8.1：对高效集合操作使用 Python 集合，而非列表 412
- 专题 8.1：哈希 413
- 计算与社会 8.1：标准化 414
- **8.2 字典** 414
- 语法提示 8.1：集合和字面量 415
- 专题 8.2：遍历字典项 421
- 专题 8.3：存储数据记录 421
- 工作示例 8.2：翻译文本消息 422
- **8.3 复杂结构** 424
- 专题 8.4：用户模块 430
- 工作示例 8.3：饼图 430

当程序中需要组织多个值时，可以将它们放入容器中。之前介绍的列表容器是 Python 提供的几个容器之一。在本章中，您将学习另外两个内置容器：集合和字典。然后我们将向您展示如何组合容器来建模复杂结构。

## 8.1 集合

集合存储一组唯一值。

集合是一个存储唯一值集合的容器。与列表不同，集合的元素或成员不按特定顺序存储，也不能按位置访问。本节将探讨可用于集合的操作，这些操作与数学中对集合执行的操作相同。由于集合不需要维护特定顺序，集合操作比等效的列表操作快得多（参见编程提示 8.1）。图 1 显示了三组颜色——英国、加拿大和意大利国旗的颜色。在每组中，顺序无关紧要，颜色也不重复。

![](img/750b92790cdabe8df976962ba8bc905d_427_0.png)

集合元素不按特定顺序存储。

![](img/750b92790cdabe8df976962ba8bc905d_427_1.png)

图 1 国旗颜色集合

### 8.1.1 创建和使用集合

要创建带有初始元素的集合，可以指定用大括号括起来的元素，就像在数学中一样：

```
cast = { "Luigi", "Gumbys", "Spiny" }
```

![](img/750b92790cdabe8df976962ba8bc905d_427_2.png)

或者，可以使用 set 函数将任何序列转换为集合：

```
names = ["Luigi", "Gumbys", "Spiny"]
cast = set(names)
```




集合可以使用集合字面量或 set 函数创建。

出于历史原因，在 Python 中不能使用 {} 来创建空集。相反，请使用不带参数的 set 函数：

```
cast = set()
```

![](img/750b92790cdabe8df976962ba8bc905d_428_0.png)

与任何容器一样，你可以使用 len 函数获取集合中的元素数量：

```
numberOfCharacters = len(cast)
```

in 运算符用于测试某个元素是否是集合的成员。

要确定某个元素是否包含在集合中，请使用 in 运算符或其反向运算符 not in：

```
if "Luigi" in cast :
    print("Luigi is a character in Monty Python's Flying Circus.")
else :
    print("Luigi is not a character in the show.")
```

因为集合是无序的，你无法像访问列表那样通过位置访问集合的元素。相反，请使用 for 循环遍历各个元素：

```
print("The cast of characters includes:")
for character in cast :
    print(character)
```

请注意，访问集合元素的顺序取决于它们在内部的存储方式。例如，上面的循环会显示以下内容：

- 角色阵容包括：
- Gumbys
- Spiny
- Luigi

请注意，输出中元素的顺序与创建集合的顺序不同。（有关集合使用的排序的更多信息，请参见专题 8.1。）

集合不保留初始顺序在使用集合时并不是问题。事实上，缺乏顺序使得可以非常高效地实现集合操作。

但是，你通常希望按排序顺序显示元素。使用 sorted 函数，它返回按排序顺序排列的元素列表（不是集合）。以下循环按排序顺序打印阵容：

```
for character in sorted(cast) :
    print(character)
```

## 8.1.2 添加和删除元素

与列表一样，集合是可变集合，因此你可以添加和删除元素。

可以使用 add 方法添加新元素。

例如，假设我们需要向前一节创建的集合 cast 中添加更多角色。使用 add 方法添加元素：

```
cast = set(["Luigi", "Gumbys", "Spiny"])
cast.add("Arthur")
```

![](img/750b92790cdabe8df976962ba8bc905d_429_0.png)

图 2 添加和丢弃集合元素

如果要添加的元素不在集合中，它将被添加到集合中，集合的大小将增加一。但是请记住，集合不能包含重复元素。如果你尝试添加已存在于集合中的元素，则没有任何效果，集合也不会更改（见图 2）：

```
cast.add("Spiny")
```

> 使用 discard 方法从集合中删除元素。

有两个方法可用于从集合中删除单个元素。如果元素存在，discard 方法会删除该元素（见图 2）：

```
cast.discard("Arthur")
```

但如果给定的元素不是集合的成员，则没有任何效果：

```
cast.discard("The Colonel") # Has no effect
```

另一方面，remove 方法在元素存在时删除该元素，但如果给定的元素不是集合的成员，则会引发异常：

```
cast.remove("The Colonel") # Raises an exception
```

最后，clear 方法删除集合的所有元素，留下空集：

```
cast.clear() # cast now has size 0
```

![](img/750b92790cdabe8df976962ba8bc905d_430_0.png)

图 3 如果集合完全包含在另一个集合中，则它是子集

issubset 方法测试一个集合是否是另一个集合的子集。

issubset 方法返回 True 或 False 来报告一个集合是否是另一个集合的子集：

```
canadian = { "Red", "White" }
british = { "Red", "Blue", "white" }
italian = { "Red", "white", "Green" }

if canadian.issubset(british) :
    print("All Canadian flag colors occur in the British flag.")
if not italian.issubset(british) :
    print("At least one of the colors in the Italian flag does not.")
```

你也可以使用 == 和 != 运算符测试两个集合之间的相等性。当且仅当两个集合具有完全相同的元素时，它们才相等。

```
french = { "Red", "White", "Blue" }
if british == french :
    print("The British and French flags use the same colors.")
```

## 8.1.4 集合的并集、交集和差集

union 方法生成一个新集合，包含两个集合中的元素。

两个集合的并集包含两个集合的所有元素，并删除重复项（见图 4）。

在 Python 中，使用 union 方法创建两个集合的并集。例如：

```
inEither = british.union(italian) # The set { "Blue", "Green", "White", "Red" }
```

british 和 italian 集合都包含颜色 Red 和 White，但并集是一个集合，因此每种颜色只包含一个实例。

请注意，union 方法返回一个新集合。它不会修改调用中的任何一个集合。

![](img/750b92790cdabe8df976962ba8bc905d_430_1.png)

两个集合中的唯一元素都包含在新集合中。

图 4 两个集合的并集

intersection 方法生成一个新集合，包含同时存在于两个集合中的元素。

两个集合的交集包含同时存在于两个集合中的所有元素（见图 5）。要创建两个 Python 集合的交集，请使用 intersection 方法：

```
inBoth = british.intersection(italian) # The set {'white', 'Red'}
```

![](img/750b92790cdabe8df976962ba8bc905d_431_0.png)

图 5 两个集合的交集

difference 方法生成一个新集合，包含属于第一个集合但不属于第二个集合的元素。

最后，两个集合的差集生成一个新集合，包含第一个集合中但不在第二个集合中的那些元素。例如，意大利和英国颜色之间的差集是仅包含 Green 的集合（见图 6）。使用 difference 方法查找集合差集：

```
print("Colors that are in the Italian flag but not the British:")
print(italian.difference(british)) # Prints {'Green'}
```

在形成两个集合的并集或交集时，顺序无关紧要。例如，british.union(italian) 与 italian.union(british) 是同一个集合。但是，使用 difference 方法时顺序很重要。british.difference(italian) 返回的集合是 {'Blue'}。

![](img/750b92790cdabe8df976962ba8bc905d_431_1.png)

图 6 两个集合的差集

以下程序展示了集合的一个实际应用。它读取一个包含正确拼写单词的文件，并将单词放入一个集合中。然后，它将文档中的所有单词（这里是《爱丽丝梦游仙境》）读入第二个集合。最后，它打印文档中不在正确拼写单词集合中的所有单词。这些是潜在的拼写错误。（从输出可以看出，我们使用了一个美国单词列表，带有英国拼写的单词，例如 colour，会被标记为潜在错误。）

| 操作 | 描述 |
|---|---|
| s = set()<br>s = set(seq)<br>s = {e1, e2, ..., en} | 创建一个新集合，可以是空的，序列 seq 的副本，或包含提供的初始元素。 |
| len(s) | 返回集合 s 中的元素数量。 |
| element in s<br>element not in s | 确定元素是否在集合中。 |
| s.add(element) | 向集合中添加新元素。如果元素已在集合中，则不执行任何操作。 |
| s.discard(element)<br>s.remove(element) | 从集合中删除元素。如果元素不是集合的成员，discard 没有任何效果，但 remove 会引发异常。 |
| s.clear() | 从集合中删除所有元素。 |
| s.issubset(t) | 返回一个布尔值，指示集合 s 是否是集合 t 的子集。 |
| s == t<br>s != t | 返回一个布尔值，指示集合 s 是否等于集合 t。 |
| s.union(t) | 返回一个新集合，包含集合 s 和集合 t 中的所有元素。 |
| s.intersection(t) | 返回一个新集合，包含同时存在于集合 s 和集合 t 中的元素。 |
| s.difference(t) | 返回一个新集合，包含在 s 中但不在集合 t 中的元素。 |

```
ch08/spellcheck.py
1 ##
2 # This program checks which words in a file are not present in a list of
3 # correctly spelled words.
4 #
5 #
6 # Import the split function from the regular expression module.
7 from re import split
8 
9 def main() :
10     # Read the word list and the document.
11     correctlySpelledWords = readwords("words")
12     documentWords = readwords("alice30.txt")
13 
14 # Print all words that are in the document but not the word list.
15 misspellings = documentWords.difference(correctlySpelledWords)
16 for word in sorted(misspellings) :
17     print(word)
18 
19 # Reads all words from a file.
20 ## open a file named the name of the file
21 # Return a set with all lowercased words in the file. Here, a word is a
22 # sequence of upper- and lowercase letters
23 #
```


def readWords(filename) :
    wordSet = set()
    inputFile = open(filename, "r")
    for line in inputFile :
        line = line.strip()
        # Use any character other than a-z or A-Z as word delimiters.
        parts = split("[^a-zA-Z]+", line)
        for word in parts :
            if len(word) > 0 :
                wordSet.add(word.lower())
    inputFile.close()
    return wordSet

# Start the program.
main()

### 程序运行

...
champaign
chatte
clamour
conforts
conger
croqueted
cruceting
cso
daresay
dinn
dir
draggled
dutchess
...

![](img/750b92790cdabe8df976962ba8bc905d_433_0.png)

- 1. 编写代码，判断集合 s 是否是集合 t 的真子集。如果一个集合是另一个集合的子集，但两个集合不相等，则它是真子集。
- 2. 编写代码，打印同时出现在集合 s 和集合 t 中的所有字符串。
- 3. 编写代码，打印出现在集合 s 但不在集合 t 中的所有字符串。
- 4. 下面代码片段的输出是什么？
    ```
    s = set()
    for i in range(1, 5) :
        s.add(i * i)
        s.add(-i)
    print(s)
    ```
- 5. 下面代码片段的输出是什么？
    ```
    s = set()
    for i in range(0, 20, 2) :
        s.add(i)
    for i in range(0, 20, 3) :
        s.discard(i)
    print(s)
    ```

![](img/750b92790cdabe8df976962ba8bc905d_434_0.png)

### 问题描述

确定文本文档中包含的唯一单词数量。例如， nursery rhyme “Mary had a little lamb” 包含 57 个唯一单词。你的任务是编写一个程序，读取文本文档并确定其中包含的唯一单词数量。

## 步骤 1 理解处理任务。

要统计文本文档中唯一单词的数量，我们必须处理每个单词，并能够判断某个单词是否在文档中之前出现过。只有单词的第一次出现才应被计为唯一。

解决此任务的最简单方法是从文件中读取每个单词并将其添加到集合中。因为集合不能包含重复项，add 方法会阻止之前遇到过的单词被添加到集合。处理完文档中的每个单词后，集合的大小即为文档中包含的唯一单词数量。

## 步骤 2 将任务分解为步骤。

此问题可以分解为几个简单的步骤：

- 创建一个空集。
- 对于文本文档中的每个单词
- 将单词添加到集合中。
- 唯一单词数量 = 集合的大小

创建空集、向集合添加元素以及在每个单词添加后确定集合的大小都是标准的集合操作。读取文件中的单词可以作为单独的任务来处理。

## 步骤 3 构建唯一单词集合。

要构建唯一单词集合，我们必须从文件中读取单个单词。为简单起见，我们使用具体的文件名。不过，对于更实用的程序，文件名应从用户处获取。

```
inputFile = open("nurseryrhyme.txt", "r")
for line in inputFile:
    theWords = line.split()
    for word in theWords:
        Process word
```

处理单词涉及将其添加到单词集合中。但在统计唯一单词时，单词不能包含任何非字母字符。此外，单词的大写形式必须被视为与非大写形式相同。为了帮助处理这些特殊情况，让我们设计一个单独的函数，可在将单词添加到集合之前对其进行“清理”。

## 步骤 4 清理单词。

要剔除所有非字母字符，我们可以遍历字符串，一次一个字符，构建一个新的干净单词。

```
def clean(string):
    result = ""
    for char in string:
        if char.isalpha():
            result = result + char
    return result.lower()
```

## 步骤 5 将函数合并为单个程序。

实现 main 函数并将其与其他函数定义合并到单个文件中。以下是完整程序：

```
ch08/countwords.py
##
#
# This program counts the number of unique words contained in a text document.
#
def main() :
    uniquewords = set()

    filename = input("Enter filename (default: nurseryrhyme.txt): ")
    if len(filename) == 0 :
       filename = "nurseryrhyme.txt"
    inputFile = open(filename, "r")

    for line in inputFile :
        thewords = line.split()
        for word in thewords :
            cleaned = clean(word)
            if cleaned != "" :
                uniquewords.add(cleaned)

    print("The document contains", len(uniquewords), "words.")

## Cleans a string by making letters lowercase and removing characters
# that are not letters.
# @param string the string to be cleaned
# @return the cleaned string

def clean(string) :
    result = ""
    for char in string :
       if char.isalpha() :
            result = result + char

    return result.lower()

# Start the program.
main()
```

### 程序运行

该文档包含 57 个单词。

## 使用 Python 集合而非列表进行高效集合操作

当你编写管理唯一项目集合的程序时，集合比列表高效得多。一些程序员更喜欢使用熟悉的列表，用 if (item not in itemList) itemList.append(item) 替换 itemSet.add(item)

![](img/750b92790cdabe8df976962ba8bc905d_435_0.png)

但是，生成的程序要慢得多。尝试 ch08/countwords2.py，即工作示例 8.1 中程序的列表版本，使用文件 war-and-peace.txt。在我们的测试机上，它需要 45 秒，而集合版本只需 4 秒。

## 哈希

要检查列表是否包含特定值，你需要遍历列表，直到找到匹配项或到达末尾。如果列表很长，这是一项耗时的操作。集合可以更快地查找元素，因为它们不需要维护元素的顺序。在内部，Python 集合使用一种称为哈希表的数据结构。

哈希表的基本思想很简单。集合元素被分组为共享相同特征的较小元素集合。你可以想象一组书籍的哈希集，为每种颜色设置一个组，这样相同颜色的书籍就在同一组中。要查找一本书是否已存在，你不需要将其与所有书籍比较，而只需与同一颜色组中的书籍比较。

> 集合实现会安排元素，以便可以快速定位它们。

![](img/750b92790cdabe8df976962ba8bc905d_436_0.png)

在这个书架上，相同颜色的书被放在一起。同样，在哈希表中，具有相同哈希码的对象被放在同一组中。

实际上，哈希表不使用颜色，而是使用可从元素计算得出的整数值（称为哈希码）。在 Python 中，hash 函数计算哈希码。以下是一个交互式会话，显示了几个哈希码：

```
>>> hash(42)
42
>>> hash(4.2)
461168601842739204
>>> hash("Gumby")
181778348220604920
```

要检查一个值是否在集合中，可以计算 hash(value)，然后将该值与具有相同哈希码的元素进行比较。可能存在多个具有相同哈希码的元素，但不会太多。

在 Python 中，只能从可哈希的值构建集合。数字和字符串可以包含在集合中。但无法对可变值（如列表或集合）进行哈希。因此，在 Python 中不能构建集合的集合。如果需要收集序列，请使用元组集合（参见专题 6.4）。

![](img/750b92790cdabe8df976962ba8bc905d_436_1.png)

哈希函数为大多数值生成不同的哈希码，使它们在哈希表中分散开来。

## 计算机与社会 8.1 标准化

![](img/750b92790cdabe8df976962ba8bc905d_437_0.png)

你每天都能体验到标准化带来的好处。当你购买灯泡时，可以确信它适合灯座，而无需在家测量灯座和商店里的灯泡。你可以购买手电筒灯泡，期望它们适合你的手电筒。如果你购买了使用非标准灯泡的手电筒，标准化可能会带来麻烦。此类手电筒的替换灯泡可能难以获取且价格昂贵。

程序员也有类似的标准化愿望。当你编写 Python 程序时，你希望它在每台运行 Python 代码的计算机上都以相同的方式工作。而且不应该关心是谁编写了 Python 实现。例如，有一个在 Java 虚拟机（JVM）上运行的 Python 版本，因此它可以正确工作。在大多数情况下，它可以正确工作。为了严格定义 Python 语言，所有利益相关方都需要就该定义达成一致。对技术工件行为的正式定义，足够详细以确保互操作性，称为标准。谁来制定标准？一些最成功的标准是由志愿者团体创建的，例如互联网工程任务组（IETF）和万维网联盟（W3C）。IETF 标准化互联网中使用的协议，例如交换电子邮件消息的协议。W3C 标准化超文本标记语言（HTML），即网页格式。这些标准在创建万维网作为不受任何单一公司控制的开放平台方面发挥了关键作用。

许多编程语言，例如 C++ 和 Scheme，已由独立的标准组织标准化，例如美国国家标准学会（ANSI）和国际标准化组织（简称 ISO，不是首字母缩写；参见 http://www.iso.org/iso/about/discover-iso/. iso-name.html）。ANSI 和 ISO 是行业专业人士的协会，他们志愿投入时间，从汽车轮胎到信用卡形状再到编程语言，无所不包。

新技术的发明者通常希望其发明成为标准，以便其他供应商生产与该发明配合使用的工具，从而提高其成功的可能性。另一方面，通过控制标准的实现，发明者可能会失去对标准的控制。

Python 语言从未由独立的标准组织标准化，而是依赖于其创始人领导下的非正式社区，该创始人被称为“终身仁慈独裁者” Guido van Rossum。缺乏标准限制了该语言的吸引力。例如，政府可能不希望在持续二十年的项目中使用 Python。毕竟，仁慈独裁者可能并不总是存在，或者可能不再仁慈。政府和大型组织通常坚持使用标准化产品。

不幸的是，并非所有标准都平等创建。大多数标准委员会试图编纂最佳实践并创建长期有用的标准。有时，流程会崩溃，一个自私的供应商试图通过强硬或劫持的方式控制一切。这种情况发生在办公文档的 OOXML 标准中，该标准在 5000 多页中列出了 Microsoft 办公格式的任意且不一致的细节。理论上，非常勤勉的供应商应该能够开发互操作产品，但在其发布几年后，甚至连 Microsoft 都未能做到。

作为计算机专业人士，在你的职业生涯中，会有多次需要决定是否支持某个特定标准。例如，当你需要生成文档时，可能需要在 HTML 或 OOXML 之间做出选择。或者考虑一个更简单的例子。在本章中，你将学习字典和 Python 库。可以更高效地实现这些集合。你应该在自己的代码中使用库集合，还是应该自己实现更好的集合？大多数软件工程师只有在有非常重要的理由偏离标准实现时，才会“另起炉灶”。

## 8.2 字典

> 字典保持键与值之间的关联。

字典是一个保持键与值之间关联的容器。字典中的每个键都有一个关联的值。键是唯一的，但一个值可能与多个键关联。图 7 给出了一个典型示例：一个将名称与颜色关联的字典可能描述各人的最爱颜色。字典结构也称为映射，因为它将唯一键映射到一个值。它存储键、值以及它们之间的关联。





## 语法 8.1 集合和字典字面量

```python
colors = { "Red", "Green", "Blue" }
```

集合和字典的元素用花括号括起来。

```python
favoriteColors = { "Romeo": "Green", "Adam": "Red" }
```

字典包含键/值对。

```python
emptyDict = {}
```

一对空花括号是一个字典。

在图 7 中，我们展示了一个项目集合的字典对象，其中键与值之间的映射由箭头指示。

![](img/750b92790cdabe8df976962ba8bc905d_438_0.png)

每个条形码（键）都与一本书（值）关联。在 Python 中，你可以将键/值对存储在字典中。

![](img/750b92790cdabe8df976962ba8bc905d_438_1.png)

图 7 一个字典

## 8.2.1 创建字典

假设你需要编写一个程序，在手机联系人列表中查找某人的电话号码。你可以使用一个字典，其中姓名作为键，电话号码作为值。字典还允许你将多个人与给定号码关联。

这里我们为包含四个条目的联系人列表创建一个小字典（参见图 8）：

```python
contacts = { "Fred": 7235591, "Mary": 3841212, "Bob": 3841212, "Sarah": 2213278 }
```

每个键/值对之间用冒号分隔。你将键/值对用花括号括起来，就像创建集合一样。当花括号包含键/值对时，它们表示一个字典，而不是集合。唯一的歧义情况是空 {}。按照惯例，它表示一个空字典，而不是空集合。

![](img/750b92790cdabe8df976962ba8bc905d_438_2.png)

图 8 包含四个条目的字典

你可以使用 dict 函数创建字典的副本：

```python
oldContacts = dict(contacts)
```

## 8.2.2 访问字典值

使用 [] 运算符访问与键关联的值。

下标运算符 [] 用于返回与键关联的值。语句
print("Fred's number is", contacts["Fred"])
打印 7235591。

in 运算符用于测试键是否在字典中。

请注意，字典不是像列表这样的序列类型容器。尽管下标运算符用于字典，但你不能通过索引或位置访问项目。值只能使用其关联的键来访问。
提供给下标运算符的键必须是字典中的有效键，否则将引发 KeyError 异常。要查找键是否存在于字典中，请使用 in（或 not in）运算符：

```python
if "John" in contacts:
    print("John's number is", contacts["John"])
else :
    print("John is not in my contact list.")
```

通常，如果键不存在，你希望使用默认值。例如，如果 Fred 没有号码，你希望改为拨打号码查询服务。与其使用 in 运算符，不如直接调用 get 方法并传递键和默认值。如果没有匹配的键，则返回默认值：

```python
number = contacts.get("Fred", 411)
print("Dial " + number)
```

## 8.2.3 添加和修改项目

可以使用 [] 运算符添加或修改新项目。

字典是一个可变容器。也就是说，你可以在创建后更改其内容。你可以使用下标运算符 [] 添加新项目，就像使用列表一样（参见图 9）：

```python
contacts["John"] = 4578102
```

要更改给定键关联的值，请在现有键上使用 [] 运算符设置新值：

```python
contacts["John"] = 2228102
```

有时你可能不知道创建字典时会包含哪些项目。你可以这样创建一个空字典：

```python
favoriteColors = {}
```

并根据需要添加新项目：

```python
favoriteColors["Juliet"] = "Blue"
favoriteColors["Adam"] = "Red"
favoriteColors["Eve"] = "Blue"
favoriteColors["Romeo"] = "Green"
```

![](img/750b92790cdabe8df976962ba8bc905d_440_0.png)

## 8.2.4 删除项目

使用 pop 方法删除字典条目。

要从字典中删除项目，请以键作为参数调用 pop 方法：

```python
contacts.pop("Fred")
```

这将删除整个项目，包括键及其关联的值（参见图 10）。

pop 方法返回被删除项目的值，因此你可以使用它或将其存储在变量中：

```python
fredsNumber = contacts.pop("Fred")
```

如果键不在字典中，pop 方法将引发 KeyError 异常。为了防止引发异常，你可以在字典中测试键：

```python
if "Fred" in contacts:
    contacts.pop("Fred")
```

## 8.2.5 遍历字典

你可以使用 for 循环遍历字典中的单个键：

```python
print("My Contacts:")
for key in contacts :
    print(key)
```

此代码片段的结果如下：

```
My Contacts:
Sarah
Bob
John
Mary
Fred
```

请注意，字典以优化效率的顺序存储其项目，这可能不是添加项目的顺序。（与集合一样，字典使用哈希表——参见专题 8.1。）

要在循环体中访问与键关联的值，可以将循环变量与下标运算符一起使用。例如，这些语句打印联系人的姓名和电话号码：

```python
print("My Contacts:")
for key in contacts :
    print("%-10s %d" % (key, contacts[key]))
```

格式如下：

```
My Contacts:
Sarah 2213278
Bob 3841212
John 4578102
Mary 3841212
Fred 7235591
```

访问键的顺序基于项目在内部存储的顺序。要按排序顺序遍历键，可以将 sorted 函数作为 for 循环的一部分使用：

```python
print("My Contacts:")
for key in sorted(contacts) :
    print("%-10s %d" % (key, contacts[key]))
```

现在，联系人列表将按姓名顺序打印：

```
My Contacts:
Bob 3841212
Fred 7235591
John 4578102
Mary 3841212
Sarah 2213278
```

你也可以使用 values 方法遍历项目的值而不是键。这对于创建包含字典中所有电话号码的列表很有用：

```python
phoneNumbers = [] # Create an empty list.
for number in contacts.values() :
    phoneNumbers.append(number)
```

或者，你可以将 values 方法的结果传递给 list 函数来创建相同的列表：phoneNumbers = list(contacts.values())

说明字典用法的一个简单示例是电话数据库，其中姓名与电话号码关联。在下面的示例程序中，findNames 函数在字典中搜索与给定号码关联的所有姓名。printAll 函数生成所有项目的字母顺序列表。

ch08/telephone.py

```python
##
# This program maintains a dictionary of name/phone number pairs.
#

def main() :
    myContacts = {'Fred': 7235591, 'Mary': 3841212,
                  'Bob': 3841212, 'Sarah': 2213278 }

    # See if Fred is in the list of contacts.
    if 'Fred' in myContacts :
        print("Number for Fred:", myContacts['Fred'])
    else :
        print("Fred is not in my contact list.")

    # Get and print a list of every contact with a given number.
    nameList = findNames(myContacts, 3841212)
    print("Names for 384-1212:", end="")
    for name in nameList :
        print(name, end=" ")
    print()

    # Print a list of all names and numbers.
    printAll(myContacts)

# Find all names associated with a given telephone number.
# @param contacts the dictionary
# @param number the telephone number to be searched
# @return the list of names
def findNames(contacts, number) :
    nameList = []
    for name in contacts :
        if contacts[name] == number :
            nameList.append(name)
    return nameList

# Print an alphabetical listing of all dictionary items.
# @param contacts the dictionary
def printAll(contacts) :
    print("All names and numbers:")
    for key in sorted(contacts) :
        print("%-10s %d" % (key, contacts[key]))

# Start the program.
main()
```





## Program Run

```
Number for Fred: 7235591
Names for 384-1122: Bob Mary
All names and numbers:
Bob 3841122
Fred 7235591
Mary 3841122
Sarah 2213278
```

- 6. 创建并初始化一个字典，将英文单词“one”到“five”映射到数字 1 到 5。
- 7. 编写一个循环，打印你在自查 6 中定义的字典的所有值。
- 8. 你如何修改 telephone.py 程序，以 222-3278 的格式打印电话号码？
- 9. 列表和字典有什么区别？
- 10. 假设你想跟踪文档中每个单词出现的次数。描述如何使用字典来完成此任务。

## Practice It

现在你可以尝试本章末尾的练习：R8.13, P8.2。

| 操作 | 返回值 |
|---|---|
| `d = dict()`<br>`d = dict(c)` | 创建一个新的空字典或字典 `c` 的副本。 |
| `d = {}`<br>`d = {k1: v1, k2: v2, ..., kn: vn}` | 创建一个新的空字典或包含所提供初始项的字典。每个项由冒号分隔的键（`k`）和值（`v`）组成。 |
| `len(d)` | 返回字典 `d` 中的项数。 |
| `key in d`<br>`key not in d` | 确定键是否在字典中。 |
| `d[key] = value` | 如果键不存在，则向字典中添加新的 `key`/`value` 项。如果键已存在，则修改与该键关联的值。 |
| `x = d[key]` | 返回给定键关联的值。键必须存在，否则会引发异常。 |
| `d.get(key, default)` | 返回给定键关联的值，如果键不存在，则返回默认值。 |
| `d.pop(key)` | 从包含给定键的字典中删除该键及其关联的值，如果键不存在，则引发异常。 |
| `d.values()` | 返回包含字典所有值的序列。 |

## 专题 8.2 遍历字典项

Python 允许你使用 items 方法遍历字典中的项。这比遍历键然后查找每个键的值要高效一些。

items 方法返回一个包含所有项的键和值的元组序列。（有关元组的更多信息，请参见专题 6.4。）例如，

```
for item in contacts.items():
    print(item[0], item[1])
```

这里循环变量 item 将被赋予一个元组，该元组在第一个槽中包含键，在第二个槽中包含值。

或者，你可以使用元组赋值：

```
for (key, value) in contacts.items():
    print(key, value)
```

## 专题 8.3 存储数据记录

数据记录（每个记录由多个字段组成）非常常见。在第 7 章中，你学习了如何使用不同的文件格式从文本文件中提取数据记录。在某些情况下，记录的各个字段被存储在列表中以简化存储。但这需要记住列表的哪个元素存储了哪个字段。如果在处理记录时使用了错误的列表元素，这可能会在程序中引入运行时错误。

在 Python 中，通常使用字典来存储数据记录。你为每个数据记录创建一个项，其中键是字段名，值是该字段的数据值。例如，这个名为 record 的字典存储了一个单个学生记录，包含 ID、姓名、班级和 GPA 字段：

```
record = { "id": 100, "name": "Sally Roberts", "class": 2, "gpa": 3.78 }
```

要从文件中提取记录，我们可以定义一个函数来读取单个记录并将其作为字典返回。在这个示例中，要读取的文件包含由冒号分隔的国家名称和人口数据的记录：

```
def extractRecord(infile):
    record = {}
    line = infile.readline()
    if line == "":
        fields = line.split(":")
        record["country"] = fields[0]
        record["population"] = int(fields[1])
    return record
```

返回的字典 record 有两个项，一个键为 "country"，另一个键为 "population"。此函数的结果可用于将所有记录打印到终端。使用字典，你可以按名称（而不是像使用列表那样按位置）访问数据字段：

```
infile = open("populations.txt", "r")
record = extractRecord(infile)
while len(record) > 0:
    print("%-20s %10d" % (record["country"], record["population"]))
    record = extractRecord(infile)
```

## 示例 8.2 翻译文本消息

问题描述 即时通讯（IM）和便携设备上的短信催生了一组常用于简短消息的常见缩写。然而，有些人可能不理解这些缩写。编写一个程序，读取一行包含常见缩写的文本消息，并使用存储在文件中的一组翻译将消息翻译成英语。例如，如果用户输入文本消息 y r u 18?，程序应打印 why are you late?

![](img/750b92790cdabe8df976962ba8bc905d_445_0.png)

### 步骤 1 将任务分解为步骤。

此问题可以拆分为几个简单的步骤：

- 将标准翻译加载到字典中。
- 从用户处获取消息。
- 将消息拆分为各个部分。
- 为每个部分构建翻译。
- 打印翻译后的消息。

我们知道如何使用 split 函数读取消息并将其拆分为各个部分。打印结果翻译也很清楚。加载翻译和翻译各个部分将在以下步骤中探讨。

### 步骤 2 加载标准翻译。

标准翻译存储在一个文本文件中，每个缩写/翻译对独占一行，并用冒号分隔：

```
r:are
y:why
u:you
ttyl:talk to you later
18:late
...
```

要读取文件条目并构建字典，我们为每个缩写向 transMap 字典添加一项。缩写是键，翻译是值：

```
transMap = {}
infile = open(filename, "r")
for line in infile :
    parts = line.split(":")
    transMap[parts[0]] = parts[1].rstrip()
```

### 步骤 3 翻译单个缩写。

我们将翻译单个缩写的任务分离到 translateAbbr 函数中，因为处理过程相当复杂。如果缩写以标点符号（.,?!;:）结尾，我们必须删除标点符号，翻译缩写，然后再将标点符号加回。如果缩写未知，则使用原文作为翻译。

```
If abrv ends in punctuation
    lastChar <- punctuation
    abrv <- abrv with punctuation removed
Else
    lastChar = ''
    if abrv in dictionary
        translated += translation[abrv]
    Else
        translated += abrv
    translated = translated + lastChar
```

### 步骤 4 合并各部分的翻译。

在从用户处获取消息后，我们将其拆分为单词。然后我们一次翻译一个缩写，并构建一个包含最终翻译的字符串：

```
theParts = message.split()
translation = ""
for abrv in theParts :
    translation = translation + translateAbbrv(transMap, abrv) + " "
```

### 步骤 5 将函数合并为单个程序。

以下程序展示了主函数和所有辅助函数在单个文件中的实现：

```
ch08/translate.py

1 ##
2 # This program translates a single line of text from text messaging
3 # abbreviations to English.
4 #
5
6 def main() :
7     transMap = buildMapping("textabbv.txt")
8
9     print("Enter a message to be translated:")
10   message = input("")
11   theParts = message.split()
12
13   translation = ""
14   for abrv in theParts :
15       translation = translation + translateAbbrv(transMap, abrv) + " "
16
17   print("The translated text is:")
18   print(translation)
19
20 # Extracts abbreviations and their corresponding English phrases from a
21 # file and builds a translation mapping.
22 # @param filename the name of the file containing the translations
23 # @return a dictionary associating abbreviations with phrases
24 #
25 def buildMapping(filename) :
26     transMap = {}
27     infile = open(filename, "r")
28     for line in infile :
29         parts = line.split(":")
30         transMap[parts[0]] = parts[1].rstrip()
31
32     infile.close()
33     return transMap
```





```
## Translates a single abbreviation using the translation map. If the abbreviation
## ends with a punctuation mark, it remains part of the translation.
## @param transMap a dictionary containing the common translations
## @param abbrv a string that contains the abbreviation to be translated
## @return the word or phrase corresponding to the abbreviation. If the
## abbreviation cannot be translated, it's returned unchanged
##
def translateAbbrv(transMap, abbrv) :
    # Determine if the word ends with a punctuation mark.
    lastChar = abbrv[len(abbrv) - 1]
    if lastChar in ".?!,;:" :
        abbrv = abbrv.rstrip(lastChar)
    else :
        lastChar = ""

    # Translate the abbrv.
    if abbrv in transMap :
        word = transMap[abbrv]
    else :
        word = abbrv

    # Return the translated word and the original punctuation mark.
    return word + lastChar

# Start the program.
main()
```

### Program Run

Enter a message to be translated:
y r u late?
The translated text is:
why are you late?

### 8.3 Complex Structures

> Complex structures can help to better organize data for processing.

Containers are very useful for storing collections of values. Some data collections, however, may require more complex structures. In Chapter 6, we used a list of lists to create a two-dimensional structure that could be used to store tabular data. In Python, the list and dictionary containers can contain any type of data, including other containers. In this section, we explore problems that require the use of a complex structure.

### 8.3.1 A Dictionary of Sets

The index of a book specifies on which pages each term occurs. Suppose you are assigned the task of building a book index from page numbers and terms contained in a text file with the following format:

```
6:type
7:example
7:index
7:program
8:type
10:example
11:program
20:set
...
```

The file includes every occurrence of every term to be included in the index and the page on which the term occurs. When building an index, if a term occurs on the same page more than once, the index includes the page number only once.

The output of the program should be a list of terms in alphabetical order followed by the page numbers on which the term occurs, separated by commas, like this:

```
example: 7, 10
index: 7
program: 7, 11
type: 6, 8
set: 20
```

What type of container or structure would be appropriate for this problem?

The most practical would be a dictionary of sets. Each key can be a term and its corresponding value a set of the page numbers where it occurs (see Figure 11).

The use of this structure ensures that we satisfy several requirements:

- The terms in the index must be unique. By making each term a dictionary key, there will be only one instance of each term.
- The index listing must be provided in alphabetical order by term. We can iterate over the keys of the dictionary in sorted order to produce the listing.
- Duplicate page numbers for a term should only be included once. By adding each page number to a set, we ensure that no duplicates will be added.

![](img/750b92790cdabe8df976962ba8bc905d_448_0.png)

![](img/750b92790cdabe8df976962ba8bc905d_448_1.png)

Figure 11 A Dictionary of Sets for Creating an Index

A complete solution for this problem is provided below:

# ch08/buildindex.py

```
##
# This program builds the index of a book from terms and page numbers.
#
def main() :
    # Create an empty dictionary.
    indexEntries = {}

    # Extract the data from the text file.
    infile = open("indexdata.txt", "r")
    fields = extractRecord(infile)
    while len(fields) > 0 :
        addWord(indexEntries, fields[1], fields[0])
        fields = extractRecord(infile)
    infile.close()

    # Print the index listing.
    printIndex(indexEntries)

## Extract a single record from the input file.
# @param infile the input file object
# @return a list containing the page number and term or an empty list if
# the end of file was reached
#
def extractRecord(infile) :
    line = infile.readline()
    if line == "" :
        fields = []
    else :
        fields = line.split(",")
        page = int(fields[0].rstrip())
        term = fields[1].rstrip()
        return [page, term]
    else :
        return []

## Add a word and its page number to the index.
# @param entries the dictionary of index entries
# @param term the term to be added to the index
# @param page the page number for this occurrence of the term
#
def addWord(entries, term, page) :
    # If the term is already in the dictionary, add the page to the set.
    if term in entries :
        pageSet = entries[term]
        pageSet.add(page)

    # Otherwise, create a new set that contains the page and add an entry.
    else :
        pageSet = set([page])
        entries[term] = pageSet

## Print the index listing.
# @param entries a dictionary containing the entries of the index
def printIndex(entries) :
    for key in sorted(entries) :
        print(key, end=" ")
        pageSet = entries[key]
        first = True
        for page in sorted(pageSet) :
            if first :
                print("page", end="")
                first = False
            else :
                print("", page, end="")
        print()
# Start the program.
main()
```

### 8.3.2 A Dictionary of Lists

Dictionary values, which are associated with unique keys, can be any data type, including a container. A common use of dictionaries in Python is to store a collection of lists in which each element is associated with a unique name or key. For example, consider the problem of extracting data from a text file that represents the yearly sales of different ice cream flavors in multiple stores of a retail ice cream company.

![](img/750b92790cdabe8df976962ba8bc905d_450_0.png)

```
vanilla:8580.0:7201.25:8900.0
chocolate:10225.25:9025.0:9505.0
rocky road:6700.1:5012.45:6001.0
strawberry:9285.15:8726.1:8705.0
cookie dough:7901.25:4267.0:7056.5
```

The data is to be processed to produce a report similar to the following:

| | | | | |
|---|---|---|---|---|
| chocolate | 10225.25 | 9025.00 | 9505.00 | 28755.25 |
| cookie dough | 7901.25 | 4267.00 | 7056.50 | 19224.75 |
| rocky road | 6700.10 | 5012.45 | 6011.00 | 17723.55 |
| strawberry | 9285.15 | 8276.10 | 8705.00 | 26266.25 |
| vanilla | 8580.00 | 7201.25 | 8900.00 | 24681.25 |
| | 42691.75 | 33781.80 | 40177.50 | |

The report includes the sales of each kind of flavor of ice cream in each store with the flavors listed in alphabetical order. The total sales by flavor and by store is also included.

Because the records of the report have to be listed in alphabetical order by flavor, we must read all of the records before the report can be generated.

This sales data is an example of tabular data that consists of rows and columns. In Chapter 6, we created a list of lists to store tabular data. But that structure is not the best choice because the entries consist of strings and floating-point values, and they have to be sorted by the flavor name.

We can still store the data in tabular form, but instead of using a list of lists, we will use a dictionary of lists (see Figure 12). With this structure, each row of the table is an item in the dictionary. The name of the ice cream flavor is the key used to identify a particular row in the table. The value for each key is a list that contains the sales, by store, for that flavor of ice cream.

![](img/750b92790cdabe8df976962ba8bc905d_451_0.png)

# Figure 12 A Dictionary of Lists for Tabular Data

A complete solution that prints the data in the tabular format above is provided below.

ch08/icecreamsales.py

```
##
#  This program processes a collection of sales data for flavors of ice cream
#  and prints a report sorted by flavor.
#

def main() :
    salesData = readData("icecream.txt")
    printReport(salesData)

## Reads the data.
# @param filename the name of the input file
# @return a dictionary whose keys are ice cream flavors and whose values are sales data
#
def readData(filename) :
    # Create an empty dictionary.
    salesData = {}

    infile = open(filename, "r")

    # Read each record from the file.
    for line in infile :
        fields = line.split(";")
        flavor = fields[0]
        salesData[flavor] = buildList(fields)

    infile.close()
    return salesData

## Builds a list of store sales contained in the fields split from a string.
# @param fields a list of strings comprising the record fields
# @return a list of floating-point values
#
def buildList(fields) :
    storeSales = []
    for i in range(1, len(fields)) :
        sales = float(fields[i])
        storeSales.append(sales)
```



```
38
39    return storeSales
40
41    # Prints a sales report.
42    # param salesData: a table composed of a dictionary of lists
43    #
44    def printReport(salesData) :
45        # Find the number of stores as the length of the longest store sales list.
46        numStores = 0
47        for storeSales in salesData.values() :
48            if len(storeSales) > numStores :
49                numStores = len(storeSales)
50
51        # Create a list of store totals
52        storeTotals = [0.0] * numStores
53
54        # Print the flavor sales.
55        for flavor in sorted(salesData) :
56            print("%-15s %7.2f flavor, end="")
57
58            flavorTotal = 0.0
59            storeSales = salesData[flavor]
60            for i in range(len(storeSales)) :
61                sales = storeSales[i]
62                flavorTotal = flavorTotal + sales
63                storeTotals[i] = storeTotals[i] + sales
64            print("%10.2f % sales, end="")
65
66            print("%15.2f % flavorTotal)
67
68        # Print the store totals.
69        print("%15s % " % "", end="")
70        for i in range(numStores) :
71            print("%10.2f % storeTotals[i], end="")
72
73        print()
74
75    # Start the program.
76    main()
```

![](img/750b92790cdabe8df976962ba8bc905d_452_0.png)

- 11. 为什么不能使用集合的字典来存储冰淇淋口味的销售数据？
- 12. 如果我们尝试创建一个列表的集合，会发生什么？
- 13. 在 buildIndex.py 程序中，当向集合添加页码时，我们不会将集合添加回字典。为什么这样可行？
- 14. 编写一个函数，搜索第 8.3.2 节中的列表字典，找出任何商店中销售量最高的冰淇淋口味。
- 15. 假设第 8.3.2 节中冰淇淋商店的老板想找出哪些口味在每家商店都销售良好。具体来说，对于每家商店，哪些口味的销售额至少为 $8,000？可以使用什么复杂结构来回答这个问题？

**立即练习** 现在你可以尝试本章末尾的这些练习：R8.6，P8.6。

## 专题 8.4 用户模块

![](img/750b92790cdabe8df976962ba8bc905d_453_0.png)

编写小型程序时，可以将所有代码放入单个源文件中。当程序变大或您在团队中工作时，情况就会改变。您会希望通过将代码拆分到单独的源文件中来对其进行结构化。

这种拆分变得必要有两个原因。首先，大型程序可能包含数百个函数，如果它们都在同一个源文件中，就会难以管理和调试。通过将函数分布在多个源文件中并将相关函数分组在一起，测试和调试各个函数会变得更加容易。第二个原因在与团队中的其他程序员合作时变得明显。多个程序员同时编辑单个源文件会非常困难。因此，程序代码被拆分，以便每个程序员仅负责单独的一组文件。

大型 Python 程序通常由一个 **驱动模块** 和一个或多个辅助模块组成。驱动模块包含 `main` 函数，或者如果未使用 `main` 函数，则包含第一条可执行语句。辅助模块包含支持函数和常量变量。

> 复杂程序的代码分布在多个文件中。

例如，我们可以将第 8.3.2 节的程序拆分为两个模块，`tabular_data.py` 模块包含从文件读取数据并打印带有行和列总计的列表字典的函数。`salesreport.py` 模块是驱动（或主）模块，包含 `main` 函数。通过将程序拆分为两个模块，`tabular_data.py` 程序中的函数可以在另一个需要处理带名列表的数字的程序中重用。

要调用用户模块中定义的函数或使用常量变量，可以先像导入标准库模块一样导入该模块：

```
from tabular_data import readData, printReport
```

但是，如果模块定义了许多函数，使用以下形式会更容易：

```
import tabular_data
```

使用这种形式时，必须将模块名添加到函数名前面：

```
tabular_data.printReport(salesData)
```

我们在图书配套代码中提供了这两个模块。要运行程序，可以从命令行执行驱动模块

```
python salesreport.py
```

或使用您的集成开发环境。

## 已解示例 8.3 饼图

![](img/750b92790cdabe8df976962ba8bc905d_453_1.png)

饼图常用于以图形方式说明不同类别之间的数据分布。圆形的饼被分成若干扇区，每个扇区的大小代表整体的一部分。类别的简要描述和每个扇区的比例通常作为图表的一部分显示，通常作为图例，使用扇区颜色将信息映射到特定的扇区。

**问题描述** 设计并实现一个程序，绘制饼图及其相应的图例，以说明个人投资在多个类别中的分布。

![](img/750b92790cdabe8df976962ba8bc905d_453_2.png)

- 小盘股 (10%)
- 中盘股 (17%)
- 大盘股 (40%)
- 其他 (12%)
- 现金 (12%)

我们将采用模块化设计，将解决方案分为三部分：绘制饼图、创建图表数据和绘制图例。

### 饼图和图例

可以通过绘制圆的多个弧来构建饼图，每个弧都是图表中一个类别的扇区。可以使用图形模块中画布方法 `drawArc` 来绘制弧。

`canvas.drawArc(x, y, diameter, startAngle, extent)`

要绘制弧，需指定边界正方形的 x 和 y 坐标（与椭圆相同），接着是圆的直径。还必须指示弧在圆上开始的角度（0–360 度）以及弧的角度跨度（即大小）。

![](img/750b92790cdabe8df976962ba8bc905d_454_0.png)

要绘制饼图，可以实现一个通用绘图函数，用于绘制任何类型数据的图表。绘制饼图所需的信息包括：饼（或圆）的大小、圆的边界正方形左上角的 (x, y) 坐标、用于绘制图表的画布、每个扇区占整体的比例（百分比）以及每个扇区的颜色。

由于每个扇区需要多个数据值，我们可以将此信息作为字典列表提供。列表中的每个字典将包含三个条目，即扇区的 "size"、"color" 和 "label"。我们使用数据字段名作为字典的键，以便可以按名称访问字段。这样，我们就不必记住每个字段占据的位置，就像使用列表时那样。

![](img/750b92790cdabe8df976962ba8bc905d_454_1.png)

饼图的每个扇区都作为单独的弧来绘制。由于每个扇区的数据存储在单独的字典中，我们可以遍历字典列表并依次绘制每个扇区。

弧的大小将是扇区占整个饼图的比例。圆的角度为 360 度，因此单个扇区的跨度可计算为

扇区跨度 = 360 × 扇区比例

其中扇区比例以百分比指定。为简单起见，我们从 0 度角（正 x 轴）开始绘制第一个扇区。每个后续扇区开始的角度是前一个扇区结束的角度。扇区的结束角度仅为起始角度加上扇区跨度。在绘制扇区之前，必须将轮廓和填充颜色设置为该扇区指定的颜色。此任务的实现如下：

```
## Draws a pie chart on a canvas inside an invisible bounding square.
## @param x x-coord of the upper-left corner of the bounding square
## @param y y-coord of the upper-left corner of the bounding square
## @param diameter the diameter of the bounding square
## @param slices a list of dictionaries that specify the "size" and
## "color" of each slice
## @param canvas the canvas on which to draw the pie chart
def drawPieChart(x, y, diameter, slices, canvas):
    startAngle = 0
    for piece in slices :
        extent = 360 * piece["size"]
        color = piece["color"]
        canvas.drawArc(x, y, diameter, diameter, startAngle, extent)
        startAngle = startAngle + extent
```

我们还希望在饼图中包含一个图例，以指示每个扇区的类别和比例。我们的图例将为每个扇区包含一个小彩色框和一个简短标签。图例条目将堆叠在一起，以提供整齐有序的视图。

要在画布上绘制图例，我们再次实现一个可用于任何类型图表的通用函数。对于此函数，我们需要边界框左上角的 (x, y) 坐标、用于绘制图例的画布，以及每个扇区的颜色、标签和大小。由于图例很可能与饼图一起使用，我们将扇区信息作为字典列表传递给 drawLegend 函数。这样，我们可以在两个绘图函数中使用相同的结构。要绘制图例，每个字典需要三个条目，即 "size"、"color" 和 "label"。drawLegend 函数的实现如下：

```
## Draws a legend on a canvas consisting of a colored box and text.
## @param x x-coord of the starting position of the entries
## @param y y-coord of the top position of the first entry
## @param entries a list of dictionaries that specify the information
## for each entry: "color", "label", "size"
## @param canvas the canvas on which to draw the legend
##
def drawLegend(x, y, entries, canvas) :
    for entry in entries :
        canvas.setColor(entry["color"])
        canvas.drawRect(x, y, 10, 10)
        canvas.setColor("black")
        text = entry["label"] + " (" + %.1f%% % (entry["size"] * 100)
        canvas.drawText(x + 15, y - 3, text)
        y = y + 20
```

由于 drawPieChart 和 drawLegend 函数相关，我们可以将两者的实现放在单个模块（piechart.py）中。通过将这两个函数与程序的其余部分分离，我们可以轻松地在另一个需要绘制饼图或图例的程序中重用其中一个或两个。





## 股票投资组合

本程序的第二个模块将包含从文本文件中提取股票投资组合以及构建两个绘图函数所需的字典列表所需的函数。为简单起见，我们假设一个包含以下格式股票分配的文本文件：

```
PETS small 8250.0
BBY mid 6538.0
NVDA mid 5500.0
LXK mid 2825.0
LOW large 5800.0
COP large 9745.0
TGT large 6200.0
VZ large 12185.0
bonds misc 18500.0
cash cash 10000.0
```

每行包含一条由三个字段组成的记录：股票代码、股票类别和拥有的该股票的美元金额。

为了说明按类别划分的股票分布，我们需要累计每个类别中拥有的总金额。我们将使用一个字典，其中每个键是一个类别，相应的值是该类别中股票的总金额。在从文件中提取每条记录时，我们检查字典以查看该类别是否已在字典中。如果不存在，我们添加一个新条目，并附上当前记录的金额。如果类别在字典中，则我们将其值增加该记录的金额。在提取完所有记录后，该函数返回字典：

```
## Loads the category allocations from a stock portfolio.
# @param filename name of the file containing the portfolio
# Return a dictionary consisting of category codes and total per category
def loadAllocations(filename):
    # Open the stock portfolio file.
    infile = open("stocks.txt", "r")

    # Extract the stocks and accumulate the category sums.
    allocations = {}
    for line in infile :
        fields = line.split()
        cat = fields[1]
        amount = float(fields[2])
        if cat in allocations :
            allocations[cat] = allocations[cat] + amount
        else :
            allocations[cat] = amount

    infile.close()
    return allocations
```

要绘制饼图和图例，我们必须获取 loadAllocations 函数返回的类别分配，并构建 drawPieChart 和 drawLegend 函数所需的字典列表。此任务的函数需要按类别计算股票分配百分比，但每个类别的颜色和描述可以硬编码。

此任务函数的实现如下所示：

```
## Builds a list of dictionaries that contain the categories, allocation
# percentages, and slice colors.
# @param allocations a dictionary containing the stock allocations by category
# Return a dictionary containing the pie chart and legend information
def buildChartData(allocations) :
    categories = [
        {"cat": "small", "color": "blue", "text": "Small Cap"},
        {"cat": "mid", "color": "red", "text": "Mid Cap"},
        {"cat": "large", "color": "green", "text": "Large Cap"},
        {"cat": "misc", "color": "magenta", "text": "Other"},
        {"cat": "cash", "color": "yellow", "text": "Cash"}
    ]
# Compute the total allocations.
total = sum(allocations.values())
# Compute the percentages per category and build a list of categories.
slices = []
for info in categories :
    category = info["cat"]
    info["slice"] = allocations[category] / total
    slices.append(info)
return slices
```

## 驱动模块

驱动模块除了导入图形模块外，还导入我们两个用户定义的模块 `piechart` 和 `portfolio`，并提供 `main` 函数：

- 加载股票分配。
- 构建用于绘图例程的结构。
- 创建图形窗口。
- 在画布上绘制饼图和图例。

实现这些简单步骤的 Python 代码如下所示。为了允许任何大小的饼图，我们定义了一个用于其宽度的常量变量。该变量用于计算窗口的大小和图例的位置。

```
from graphics import GraphicsWindow
from piechart import drawPieChart, drawLegend
from portfolio import loadAllocations, buildChartData

PIE_SIZE = 150

# Load the stock allocations and compute the percentages.
allocations = loadAllocations("stocks.txt")
slices = buildChartData(allocations)

# Create the graphics window and draw the pie chart and legend.
height = PIE_SIZE + 75 + len(slices) * 20

win = GraphicsWindow(PIE_SIZE + 100, height)
canvas = win.canvas()
drawPieChart(50, 25, PIE_SIZE, slices, canvas)
drawLegend(50, PIE_SIZE + 50, slices, canvas)
win.wait()
```

有关完整的股票分配程序，请参阅配套代码中的 ch08/stocks 文件夹。

## 章节摘要

### 了解如何在 Python 集合中使用集合论运算。

![](img/750b92790cdabe8df976962ba8bc905d_458_0.png)

- 集合存储一组唯一的值。
- 集合使用集合字面量或 set 函数创建。
- in 运算符用于测试元素是否是集合的成员。
- 可以使用 add 方法添加新元素。
- 使用 discard 方法从集合中删除元素。
- issubset 方法测试一个集合是否是另一个集合的子集。
- union 方法生成一个包含两个集合中元素的新集合。
- intersection 方法生成一个包含两个集合中都包含的元素的新集合。
- difference 方法生成一个包含属于第一个集合但不属于第二个集合的元素的新集合。
- 集合实现安排元素，以便可以快速定位它们。

### 使用 Python 字典。

![](img/750b92790cdabe8df976962ba8bc905d_458_1.png)

- 字典保持键与值之间的关联。
- 使用 [] 运算符访问与键关联的值。
- in 运算符用于测试键是否在字典中。
- 可以使用 [] 运算符添加或修改新条目。
- 使用 pop 方法删除字典条目。

### 组合容器以模拟具有复杂结构的数据。

![](img/750b92790cdabe8df976962ba8bc905d_458_2.png)

- 复杂结构有助于更好地组织数据以进行处理。
- 复杂程序的代码分布在多个文件中。

## 复习问题

- R8.1 学校网站保存了一组在学生计算机上被屏蔽的网站。检查屏蔽网站的程序应该使用列表、集合还是字典来存储网站地址？请解释你的答案。
- R8.2 图书馆想要跟踪哪些书籍被借给哪些读者。他们应该使用哪种类型的容器？
- R8.3 集合和列表有什么区别？
- R8.4 列表和字典有什么区别？
- R8.5 发票包含一组购买的商品。该集合应该实现为列表、集合还是字典？请解释你的答案。
- R8.6 考虑一个管理课程表的程序。它应该将会议信息放入列表、集合还是字典中？请解释你的答案。
- R8.7 实现日历的一种方法是使用将日期映射到事件描述的字典。但是，这只有在给定日期只有一个事件时才有效。你可以使用哪种复杂结构来允许在给定日期有多个事件？
- R8.8 习惯上将一年中的月份表示为整数值。假设你需要编写一个程序，为一组日期打印月份名称而不是月份编号。而不是使用大型 if/elif/else 语句来为给定月份选择名称，你可以将名称存储在一个结构中。名称应该存储在列表、集合还是字典中？请解释你的答案。假设你经常需要执行相反的转换，即从月份名称转换为整数。你会使用列表、集合还是字典？请解释你的答案。
- R8.9 如果 Python 没有提供集合容器，但你在程序中需要一个，你可以改用哪种类型的容器？请解释你的答案。
- R8.10 假设 Python 没有提供集合容器，并使用练习 R8.9 中的容器，实现一个执行集合交集操作的函数。
- R8.11 字典可以有两个具有相同值的键吗？两个具有相同键的值呢？
- R8.12 定义一个将月份名称缩写映射到月份名称的字典。
- R8.13 定义一个包含五个条目的字典，将学生身份证号码映射到他们的全名。
- R8.14 定义一个将你当前修读的课程的课程编号映射到相应课程标题的字典。
- R8.15 定义一个将教科书的 ISBN 编号映射到其标题的字典。
- R8.16 编写一个接受字符串参数并返回以下内容的函数：
  a. 字符串中最常见的字母。
  b. 一个由字符串中不包含的小写字母组成的集合。
  c. 一个包含每个字母出现次数的字典。
- R8.17 编写一个接受两个字符串参数并返回以下内容的函数：
  a. 一个由两个字符串中都包含的大写和小写字母组成的集合。
  b. 一个由两个字符串中都不包含的大写和小写字母组成的集合。
  c. 一个由两个字符串中都包含的所有非字母字符组成的集合。
- R8.18 给定字典
  gradeCounts = { "A": 8, "D": 3, "B": 15, "F": 2, "C": 6 }
  编写 Python 语句来打印：
  a. 所有键。
  b. 所有值。
  c. 所有键值对。






- d. 按键顺序排列的所有键值对。
- e. 平均值。
- f. 类似于下图的图表，其中每一行包含一个键，后跟数量等于该键数据值的星号。行应按键顺序打印，如下所示。

  ```
  A: **********
  B: *****************
  C: *********
  D: ***
  E: *
  F: *
  ```

## R8.19 给定以下集合定义，回答下列问题：

```
set1 = { 1, 2, 3, 4, 5 }
set2 = { 2, 4, 6, 8 }
set3 = { 1, 5, 9, 13, 17 }
```

- a. set1 是 set2 的子集吗？
- b. set1 和 set3 的交集是否为空？
- c. 对 set1 和 set2 执行集合并集的结果是什么？
- d. 对 set2 和 set3 执行集合交集的结果是什么？
- e. 对所有三个集合执行集合交集的结果是什么？
- f. 对 set1 和 set2 执行集合差集（set1 - set2）的结果是什么？
- g. 指令 set1.discard(5) 的结果是什么？
- h. 指令 set2.discard(5) 的结果是什么？

## R8.20 给定三个集合 set1、set2 和 set3，编写 Python 语句来执行以下操作：

- a. 创建一个新集合，包含所有在 set1 或 set2 中但不在两者中的元素。
- b. 创建一个新集合，包含所有仅在三个集合 set1、set2 和 set3 中之一的元素。
- c. 创建一个新集合，包含所有恰好在两个集合 set1、set2 和 set3 中的元素。
- d. 创建一个新集合，包含范围 1 到 25 中所有不在 set1 中的整数元素。
- e. 创建一个新集合，包含范围 1 到 25 中所有不在三个集合 set1、set2 或 set3 中任何一个的整数元素。
- f. 创建一个新集合，包含范围 1 到 25 中所有不在三个集合 set1、set2 和 set3 中的整数元素。

## 编程练习

- P8.1 编写第 5 章程序 `iname.py` 的新版本，使用字典而不是 `if` 语句。

- P8.2 编写一个程序，统计文本文件中每个单词出现的频率。

- P8.3 改进练习 P8.2 中的程序，打印出现频率最高的 100 个单词。

- P8.4 实现 *埃拉托斯特尼筛法*：一种计算素数的函数，古希腊人已知。选择一个整数 *n*。该函数将计算小于等于 *n* 的所有素数。首先将 1 到 *n* 的所有数字插入一个集合。然后擦除 2 的所有倍数（2 除外）；即，4, 6, 8, 10, 12, .... 擦除 3 的所有倍数，即，6, 9, 12, 15, .... 一直进行到 \(\sqrt{n}\)。剩下的数字都是素数。

![](img/750b92790cdabe8df976962ba8bc905d_461_0.png)

- P8.5 编写一个程序，维护一个字典，其中键和值都是字符串——学生姓名及其课程成绩。提示程序用户添加或删除学生、修改成绩或打印所有成绩。打印输出应按姓名排序，并按以下格式：

  ```
  Carl: B+
  Joe: C
  Sarah: A
  Francine: A
  ```

- P8.6 编写一个程序，读取 Python 源文件并生成文件中所有标识符的索引。对于每个标识符，打印其出现的所有行。为简单起见，任何仅由字母、数字和下划线组成的字符串都视为标识符。

- P8.7 编写一个程序，可以将诸如
  \(p(x) = 5x^{10} + 9x^7 - x - 10\)
  这样的多项式存储为项列表。一项包含系数和 x 的幂。例如，你会将 \(p(x)\) 存储为
  \((5,10),(9,7),(-1,1),(-10,0)\)
  提供用于添加、乘法和打印多项式的函数。提供一个从单个项创建多项式的函数。例如，多项式 \(p\) 可以构造为
  `p = newPolynomial(-10, 0)`
  `addTerm(p, -1, 1)`
  `addTerm(p, 9, 7)`
  `addTerm(p, 5, 10)`
  然后计算 \(p(x) \times p(x)\)。
  `q = multiply(p, p)`
  `printPolynomial(q)`
  为多项式函数提供一个模块，并将其导入驱动模块。

- P8.8 重复练习 P8.7，但使用字典存储系数。

- P8.9 编写一个程序，提示用户输入两个字符串，并打印
  - 同时出现在两个字符串中的字符。
  - 出现在一个字符串但不在另一个字符串中的字符。
  - 两个字符串中都不出现的字母。
  使用 set 函数将字符串转换为字符集。

- **P8.10** 编写一个程序，读取两个文件，并按排序顺序打印出同时出现在两个文件中的所有单词。

- **P8.11** 编写一个程序，读取一个文本文件，将所有单词转换为小写，并打印文件中包含字母 a、字母 b 等等的所有单词。构建一个字典，其键是小写字母，其值是包含给定字母的单词集合。

- **P8.12** 编写一个程序，读取一个文本文件并构建如练习 P8.11 所示的字典。然后提示用户输入一个单词，并打印文件中包含该单词所有字符的所有单词。例如，如果程序读取一个英语词典（例如类 UNIX 系统上的 /usr/share/dict/words），用户输入单词 hat，则程序应打印包含这三个字母的所有单词：hat, that, heat, theater 等等。

- **P8.13** 多重集是每个项都带有频率的集合。例如，你可能有一个包含两根香蕉和三个苹果的多重集。多重集可以实现为一个字典，其中键是项，值是频率。编写 Python 函数 union、intersection 和 difference，它们接受两个这样的字典，并返回表示多重集并集、交集和差集的字典。在并集中，一个项的频率是两个集合中频率之和。在交集中，一个项的频率是两个集合中频率的最小值。在差集中，一个项的频率是两个集合中频率之差，但不小于零。

- **P8.14** 编写一个“审查”程序，首先读取包含“坏词”的文件，例如“sex”、“drugs”、“C++”等等，将它们放入一个集合，然后读取任意文本文件。程序应将文本写入新文本文件，并将文本中任何坏词的每个字母替换为星号。

- **P8.15** 修改工作示例 8.2 中的程序，使其不再读取包含特定缩写的文件，而是读取包含以下模式的文件：

  ```
  8:ate
  2:to
  2:too
  4:for
  8:at
  &:and
  ```

  将这些缩写放入一个字典中。读取文本，并将右侧单词的任何出现替换为左侧单词。例如，“fortunate”变为“4tun8”，“tattoo”变为“t@2”。

- **P8.16** 修改第 8.3.2 节中的程序，使输入文件的第一行包含一系列用冒号分隔的列标题，例如

  ```
  Downtown Store:Pleasantville Mall:College Corner
  ```

- **P8.17** 编写一个程序，从 https://www.cia.gov/library/publications/the-world-factbook/rankorder/rawdata_2004.txt 读取数据到一个字典中，其键为国家名称，值为人均收入。然后程序应提示用户输入国家名称并打印相应的值。当用户输入 quit 时停止。

- P8.18 练习 P8.17 的程序不太用户友好，因为它要求用户知道国家名称的准确拼写。作为改进，每当用户输入一个字母时，打印所有以该字母开头的国家。使用一个字典，其键为字母，值为国家名称集合。

- P8.19 字典的一个有用应用是记住或缓存先前获得的结果，以便在重新请求时可以从缓存中检索。修改练习 P8.2 中的程序，以便用户可以反复输入文件名。如果用户多次输入相同的文件名，则从字典中查找答案，而不是再次统计单词。

- P8.20 编写一个程序，读取包含迷宫图像的文本文件，例如

  ```
  * ********
  *       *
  * * *** *
  * *   * *
  * * * * *
  *   * * *
  * * * * *
  * * * * *
  * * * * *
  **********
  ```

  这里，* 是墙壁，空格是走廊。生成一个字典，其键为走廊位置的元组 (row, column)，值为相邻走廊位置的集合。在上面的示例中，(1, 1) 的邻居为 {(1, 2), (0, 1), (2, 1)}。打印该字典。

- P8.21 继续练习 P8.21 中的程序，寻找从迷宫中任意一点的逃生路径。创建一个新字典，其键为走廊位置，值为字符串 "?"。然后遍历键。对于位于迷宫边界的任何键，将 "?" 替换为值 "N"、"E"、"S"、"W"，指示逃生路径的罗盘方向。现在反复遍历值为 "?" 的键，并检查其邻居是否不是 "?"，使用第一个字典来定位邻居。每当找到这样的邻居时，将 "?" 替换为指向邻居的罗盘方向。如果在某次遍历中无法进行任何此类替换，则停止。最后，打印迷宫，每个走廊位置都带有指向下一个逃生位置的罗盘方向。例如，

  ```
  *N******
  ?NW???S*
  ?N????S*
  N*S*EES*
  ?S*E*S*
  *NW*EES*
  ??????S*
  *EEEE*S*
  ********
  ```

- P8.22 稀疏数组是大多数条目为零的数字序列。存储稀疏数组的高效方法是使用字典，其中键为具有非零值的位置，值为序列中的相应值。例如，序列 00000400029 将用字典 {5: 4, 9: 2, 10: 9} 表示。编写一个函数 sparseArraySum，其参数为两个这样的字典 a 和 b，生成一个作为向量和的稀疏数组；也就是说，结果在位置 i 处的值是 a 和 b 在位置 i 处的值之和。





- 1. s.issubset(t) and s != t

- 2. both = s.intersection(t)
  for element in both :
      print(element)

- 3. firstOnly = s.difference(t)
  for element in firstOnly :
      print(element)

- 4. {1, 4, 9, 16, -1, -4, -3, -2}

- 5. {2, 4, 8, 10, 14, 16}

- 6. names = {1: "one", 2: "two", 3: "three", 4: "four", 5: "five"}

- 7. for key in names :
      print(names[key])

- 8. 将第 44 行改为：
  print("%-10s %3d%-10d%4d %
  (key, contacts[key]) // 10000,
  contacts[key] % 10000)

- 9. 列表存储单个元素，字典存储键/值对。

- 10. 将每个单词作为字典中的键，并将其关联值设为该单词在文档中出现的次数。当首次遇到一个单词时，将该单词作为键、值设为 1 的键/值项添加到字典中。每次遇到一个单词，将其关联值加 1。

- 11. 销售数据必须按添加的相同顺序保存在容器中，以便每家商店的数据在每个列表中都位于相同的位置。集合中的元素不是按添加顺序存储的。

- 12. 会引发异常，因为集合只能包含可哈希的元素。列表不可哈希（参见专题 8.1）。

- 13. 项的值部分是对集合的引用。当我们访问字典中的值时，会返回对集合的引用或别名。因为集合是可变的，我们可以通过引用修改集合本身。这对于不可变类型不适用。

- 14. def highestSales(salesData) :
      maxFlavor = ""
      maxSales = 0.0
      for flavor in salesData :
          for total in salesData[flavor] :
              if total > maxSales :
                  maxFlavor = flavor
                  maxSales = total
      return maxFlavor

- 15. 每个商店一个集合的集合列表。每个集合将包含销售额至少为 8,000 美元的冰淇淋口味。

# 第 9 章
对象和类

![](img/750b92790cdabe8df976962ba8bc905d_466_0.png)

### 章节目标

理解类、对象和封装的概念。
实现实例变量、方法和构造函数。
能够设计、实现和测试自己的类。
理解对象引用的行为。

### 章节内容

- **9.1 面向对象编程 444**
- **9.2 实现一个简单的类 446**
- **9.3 指定类的公共接口 450**
- **9.4 设计数据表示 452**
- 编程提示 9.1：将所有实例变量设为私有，大多数方法设为公共 453
- **9.5 构造函数 454**
- 语法 9.1：构造函数 455
- 常见错误 9.1：尝试调用构造函数 456
- 专题 9.1：默认参数和命名参数 456
- **9.6 实现方法 457**
- 语法 9.2：方法定义 458
- 编程提示 9.2：仅在构造函数中定义实例变量 460
- 专题 9.2：类变量 460
- **9.7 测试类 461**
- 操作指南 9.1：实现一个类 463
- 示例 9.1：实现银行账户类 466
- **9.8 问题求解：跟踪对象 469**
- **9.9 问题求解：对象数据模式 472**
- 计算机与社会 9.1：电子投票机 477
- **9.10 对象引用 478**
- **9.11 应用：编写分数类 482**
- 专题 9.3：对象类型和实例 490
- 示例 9.2：骰子类 491
- 计算机与社会 9.2：开源和自由软件 494

![](img/750b92790cdabe8df976962ba8bc905d_467_0.png)

本章将向您介绍面向对象编程，这是编写复杂程序的重要技术。在面向对象程序中，您不仅仅是操作数字和字符串，而是使用对您的应用程序有意义的对象。具有相同行为（例如左侧的风车）的对象被分组到类中。程序员通过为这些类指定和实现方法来提供所需的行为。在本章中，您将学习如何发现、指定和实现自己的类，以及如何在程序中使用它们。

## 9.1 面向对象编程

您已学习如何通过将任务分解为函数来构建程序。这是一种很好的做法，但经验表明这还不够。要理解和更新由大量函数组成的程序是很困难的。

为克服这一问题，计算机科学家发明了面向对象编程，这是一种通过协作对象来解决任务的编程风格。每个对象都有自己的数据集，以及一组作用于数据的方法。

当您使用字符串、列表和文件对象时，已经体验过这种编程风格。这些对象中的每一个都有一组方法。例如，您可以使用 insert 或 remove 方法来操作列表对象。

在开发面向对象程序时，您会创建描述应用程序中重要内容的自定义对象。例如，在学生数据库中，您可能会使用 Student 和 course 对象。当然，然后必须为这些对象提供方法。

在 Python 中，类描述了一组具有相同行为的对象。例如，str 类描述了所有字符串的行为。类指定字符串如何存储其字符、可以与字符串一起使用哪些方法以及方法如何实现。

> 类描述了一组具有相同行为的对象。

![](img/750b92790cdabe8df976962ba8bc905d_467_1.png)

Car 类描述了可载 4-5 人和少量行李的乘用车。

相比之下，list 类描述了可用于存储值集合的对象的行为。您在第 6 章中已了解如何创建和使用列表。每个类都定义了一组特定的方法，您可以使用这些方法来操作其对象。例如，当您有一个 str 对象时，可以调用 upper 方法：

```
"Hello, World".upper()
```

我们说 upper 方法是 str 类的一个方法。list 类有一组不同的方法。例如，调用

```
["Hello", "World"].upper()
```

是非法的——list 类没有 upper 方法。但是，list 有一个 pop 方法，调用

```
["Hello", "World"].pop()
```

是合法的。

> 每个类都有一个公共接口：一组可用于操作该类对象的方法。

类提供的所有方法集合，连同对其行为的描述，称为该类的 **公共接口**。

使用类的对象时，您不知道对象如何存储其数据，也不知道方法如何实现。您不需要知道 str 对象如何组织字符序列，或 list 如何存储其元素。您只需要知道公共接口——可以应用哪些方法，以及这些方法的作用。提供公共接口的同时隐藏实现细节的过程称为 **封装**。

> 封装是提供公共接口并隐藏实现细节的行为。

设计自己的类时，您将使用封装。也就是说，您将指定一组公共方法并隐藏实现细节。然后，您团队中的其他程序员可以使用您的类，而不必了解其实现，就像您可以使用 str 和 list 类一样。

> 封装允许在不影响类用户的情况下更改实现。

如果您正在开发一个长期开发的程序，实现细节经常会发生变化，通常是为了使对象更高效或更强大。封装对于实现这些变化至关重要。当实现被隐藏时，改进不会影响使用对象的程序员。

![](img/750b92790cdabe8df976962ba8bc905d_468_0.png)

您可以通过操作方向盘和踏板来驾驶汽车，而不需要知道引擎如何工作。同样，您通过对象的方法来使用对象。实现被隐藏。





电动汽车的驾驶员不必了解控制装置的工作原理，即使汽车的发动机与众不同。使用实现改进的对象的程序员也是如此——只要提供相同的方法即可。

![](img/750b92790cdabe8df976962ba8bc905d_469_0.png)

![](img/750b92790cdabe8df976962ba8bc905d_469_1.png)

- 1. 方法调用 "Hello, World".print() 是否合法？为什么或为什么不合法？
- 2. 使用 str 对象时，你不知道它如何存储字符。如何访问它们？
- 3. 描述 str 对象可能存储字符的一种方式。
- 4. 假设你的 Python 解释器提供者决定更改 str 对象存储字符的方式，并相应更新 str 方法实现。当你获得新解释器时，需要更改代码的哪些部分？

立即练习 现在你可以尝试本章末尾的练习：R9.1、R9.4。

## 9.2 实现一个简单的类

在本节中，我们将探讨一个非常简单的类的实现。你将看到对象如何存储其数据，以及方法如何访问对象的数据。了解一个非常简单的类如何运作，将帮助你在本章后面设计和实现更复杂的类。

我们的第一个示例是一个模拟计数器的类，计数器是一种用于计数人数的机械设备——例如，用于统计参加音乐会或上车的人数（参见图 1）。

每当操作员按下按钮时，计数器值就会加一。我们使用 click 方法来模拟此操作。物理计数器有一个显示屏来显示当前值。在我们的模拟中，我们改用 getValue 方法。

以下是使用计数器类的示例。首先，我们构建该类的一个对象：

```
tally = Counter()
```

![](img/750b92790cdabe8df976962ba8bc905d_469_2.png)

图 1 计数器

我们将在 9.3 节中详细讨论对象构造。

接下来，我们在对象上调用方法。首先，我们通过调用 reset 方法将计数器重置为 0。然后，我们调用 click 方法两次，模拟两次按钮按下。最后，我们调用 getValue 方法来检查按钮被按了多少次。

```
tally.reset()
tally.click()
tally.click()
result = tally.getValue() # Sets result to 2
```

我们可以再次调用这些方法，结果将会不同：

```
tally.click()
result = tally.getValue() # Sets result to 3
```

如你所见，tally 对象会记住先前方法调用的效果。

在实现 Counter 类时，我们需要指定每个 Counter 如何存储其数据。在这个简单的示例中，这非常直接。每个计数器都需要一个变量来跟踪计数器已被推进的次数。

对象的实例变量存储执行其方法所需的数据。

对象在实例变量中存储其数据。类的实例是该类的一个对象。因此，实例变量是类中每个对象都存在的存储位置。在我们的示例中，每个 Counter 对象都有一个名为 _value 的单个实例变量。按照惯例，Python 中的实例变量以下划线开头，以指示它们应为私有。实例变量是应对类用户隐藏的实现细节的一部分。实例变量只应由其自身类的方法访问。Python 语言并不强制执行此限制。然而，下划线向代码用户表明他们不应直接访问实例变量。

类的每个对象都有自己的实例变量集。

类的每个对象都有自己的实例变量集。例如，如果 concertCounter 和 boardingCounter 是 Counter 类的两个对象，那么每个对象都有自己的 _value 变量（参见图 2）。

接下来，让我们快速查看 Counter 类的实现。类使用 class 语句实现：

```
class Counter :
```

类提供的方法在类体中定义。

![](img/750b92790cdabe8df976962ba8bc905d_470_0.png)

图 2 实例变量

![](img/750b92790cdabe8df976962ba8bc905d_471_0.png)

这些时钟具有共同行为，但每个时钟都有不同的状态。同样，类的对象可以将其实例变量设置为不同的值。

click 方法将 _value 实例变量加 1。

```
def click(self) :
    self._value = self._value + 1
```

方法定义与函数非常相似，有以下例外：

- * 方法作为类定义的一部分定义。
- * 方法的第一个参数变量称为 self。

方法可以访问其作用对象的实例变量。

我们将在后面的章节中介绍方法头的语法和特殊 self 参数变量的用法。目前，只需注意实例变量必须在方法中使用 self 参数引用（self._value）。

注意 click 方法如何递增实例变量 _value。哪个实例变量？即方法被调用的对象所属的那个。例如，考虑调用

```
concertCounter.click()
```

此调用会递增 concertCounter 对象的 _value 变量。click 方法未提供任何参数，尽管定义中包含 self 参数变量。self 参数变量指的是调用方法的对象——在此示例中为 concertCounter。

让我们来看看计数器类的其他方法。getValue 方法返回当前的 _value：

```
def getValue(self) :
    return self._value
```

提供此方法是为了让 Counter 类的用户可以了解特定计数器被点击了多少次。类用户不应直接访问任何实例变量。限制对实例变量的访问是封装的重要组成部分。这允许程序员向类用户隐藏类的实现。

reset 方法重置计数器：

```
def reset(self) :
    self._value = 0
```

在 Python 中，你不需要显式声明实例变量。相反，当第一次给实例变量赋值时，就会创建该实例变量。在我们的示例程序中，我们在调用任何其他方法之前调用 reset 方法，以便创建并初始化 _value 实例变量。（你将在 9.5 节中看到一种更方便、更推荐的创建实例变量的方法。）

下面提供了完整的 Counter 类和驱动程序模块：

```
ch09/counter.py

1 ## This module defines the Counter class.
2 #
3 #
4 # Models a tally counter whose value can be incremented, viewed, or reset.
5 #
6 class Counter :
7     # Gets the current value of this counter.
8     # @return the current value
9     def getValue(self) :
10       return self._value
11
12 # Advances the value of this counter by 1.
13 def click(self) :
14     self._value = self._value + 1
15
16 # Resets the value of this counter to 0.
17 def reset(self) :
18     self._value = 0
```

```
ch09/counterdemo.py

1 ## This program demonstrates the Counter class.
2 #
3 #
4 # Import the Counter class from the counter module.
5 from counter import Counter
6
7 tally = Counter()
8 tally.reset()
9 tally.click()
10 tally.click()
11 result = tally.getValue()
12 print("Value:", result)
13 tally.click()
14 result = tally.getValue()
15 print("Value:", result)
```

### 程序运行

```
Value: 2
Value: 3
```

- 5. 如果在构建 tally 对象后不立即调用 reset，会发生什么？
- 6. 考虑对计数器实现进行更改。不使用整数计数器，而是使用一串 | 字符来跟踪点击次数，就像人类可能做的那样。

  ```
  class Counter :
  def __init__(self) :
  self._strokes = ""
  def click(self) :
  self._strokes = self._strokes + "|"
  ...
  ```

  使用这种数据表示，如何实现 getValue 方法？
- 7. 假设另一位程序员已使用原始 Counter 类。该程序员需要做哪些更改才能使用来自自检 6 的修改后的类？
- 8. 假设你使用一个带有 hours 和 minutes 实例变量的 Clock 类。如何在程序中访问这些变量？

现在你可以尝试本章末尾的练习：P9.1、P9.2。

## 9.3 指定类的公共接口

设计类时，首先要指定其公共接口。类的公共接口由类用户可能希望应用于其对象的所有方法组成。

让我们考虑一个简单的示例。我们想要使用模拟收银机的对象。收银员在结账时按下一个键来开始销售，然后逐个扫描商品。显示屏显示应付金额以及购买的商品总数。

在我们的模拟中，我们想要在收银机对象上调用以下方法：

- • 添加商品价格。
- • 获取应付总金额和购买的商品数量。
- • 清除收银机以开始新的销售。

![](img/750b92790cdabe8df976962ba8bc905d_473_0.png)

以下是 CashRegister 类的大纲。我们为所有方法提供注释以记录其目的。

你可以使用方法头和方法注释来指定类的公共接口。

```
## A simulated cash register that tracks the item count and the total amount due.
#
class CashRegister :
## Adds an item to this cash register.
# @param price the price of this item
#
def addItem(self, price) :
implementation—see Section 9.6
```



## 获取当前促销中所有商品的价格。
# @return the total price
def getTotal(self) :
    implementation-- see Section 9.6

## 获取当前促销中的商品数量。
# @return 商品数量
def getCount(self) :
    implementation-- see Section 9.6

## 清除商品数量和总价。
def clear(self) :
    implementation-- see Section 9.6

方法定义和注释构成了类的公共接口。数据和方法体构成了类的私有实现。

要观察方法的运行，我们首先需要构造一个对象：

```
register1 = CashRegister() # Constructs a CashRegister object.
```

这条语句定义了 register1 变量，并用对新 CashRegister 对象的引用对其进行初始化-- 参见图 3。（我们在 9.5 节讨论对象构造过程，在 9.10 节讨论对象引用。）

一旦对象构造完成，我们就可以调用方法了：

```
register1.addItem(1.95) # Invokes a method.
```

当你查看类的公共接口时，将其方法分类为修改器（mutators）和访问器（accessors）是很有用的。修改器方法会修改其作用的对象。CashRegister 类有两个修改器：addItem 和 clear。调用其中任何一个方法后，对象就会发生变化。你可以通过调用 getTotal 或 getCount 方法来观察这种变化。

修改器方法会改变其作用的对象。

访问器方法会查询对象以获取某些信息，而不会改变它。CashRegister 类有两个访问器：getTotal 和 getCount。对 CashRegister 对象应用其中任何一个方法都只会返回一个值，而不会修改对象。例如，下面的语句会打印当前总价和数量：

访问器方法不会改变其作用的对象。

```
print(register1.getTotal(), register1.getCount())
```

我们现在知道 CashRegister 对象能做什么，但不知道它是如何做到的。当然，在我们的程序中使用 CashRegister 对象，我们不需要知道。

在接下来的章节中，你将看到 CashRegister 类是如何实现的。

![](img/750b92790cdabe8df976962ba8bc905d_474_0.png)

图 3 对象引用和对象

## 自我检查

9. 下面的代码段打印什么？

```
reg = CashRegister()
reg.clear()
reg.addItem(0.95)
reg.addItem(0.95)
print(reg.getCount(), reg.getTotal())
```

10. 下面的代码段有什么问题？

```
reg = CashRegister()
reg.clear()
reg.addItem(0.95)
print(reg.getAmountDue())
```

11. 为 CashRegister 类编写一个名为 getDollars 的方法的注释和方法头，该方法返回总销售额的美元金额（不含美分）。

12. 说出 str 类的两个访问器方法。

13. 文件类的 readline 方法是访问器还是修改器？

14. 自我检查 11 中的 getDollars 方法是访问器还是修改器？

**练习** 现在你可以尝试本章末尾的这些练习：R9.2、R9.7。

## 9.4 设计数据表示

对象在**实例变量**中存储其数据。这些是类内部声明的变量。

在实现类时，你必须确定每个对象需要存储哪些数据。对象需要拥有执行任何方法调用所需的所有信息。

浏览所有方法并考虑其数据要求。最好先从访问器方法开始。例如，CashRegister 对象必须能够为 getTotal 方法返回正确的值。这意味着它必须要么存储所有输入的价格并在方法调用中计算总价，要么存储总价。

> 对于每个访问器方法，对象必须要么存储计算结果所需的数据。

现在对 getCount 方法应用同样的推理。如果收银机存储所有输入的价格，它可以在 getCount 方法中对它们进行计数。否则，你需要有一个用于计数的变量。

addItem 方法接收一个价格作为参数，并且必须记录该价格。如果 CashRegister 对象存储一个输入价格列表，那么 addItem 方法会追加该价格。另一方面，如果我们决定只存储商品总价和数量，那么 addItem 方法会更新这两个变量。

最后，clear 方法必须为下一次销售做好收银机的准备，要么清空价格列表，要么将总价和数量设置为零。

![](img/750b92790cdabe8df976962ba8bc905d_475_0.png)

就像一名需要携带可能用到的所有物品的荒野探险家一样，对象需要存储任何方法调用所需的数据。

通常，表示对象数据的方法不止一种，你必须做出选择。

请确保你的数据表示支持任意顺序的方法调用。

我们现在已经发现了表示对象所需数据的两种不同方式。两种方式都可行，我们必须做出选择。我们将选择更简单的一种：实例变量 _totalPrice_ 和 _itemCount_，分别用于总价和商品数量。（其他选项在练习 P9.19 和 P9.20 中探讨。）请注意，方法调用可以以_任意顺序_到来。例如，考虑 CashRegister 类。在调用

```
register1.getTotal()
```

之后，程序可以再次调用 register1.addItem(1.95)

你不应该假设可以在 getTotal 调用中清除总和。你的数据表示应该允许以任意顺序到来的方法调用，就像汽车乘客可以按他们选择的任何顺序推动各种按钮和杠杆一样。

![](img/750b92790cdabe8df976962ba8bc905d_476_0.png)

- 15. 这段代码有什么问题？
- register2 = CashRegister()
- register2.clear()
- register2.addItem(0.95)
- print(register2._totalPrice)

- 16. 考虑一个表示时间点的类 Time，例如上午 9 点或下午 3:30。给出可用于实现 Time 类的两组实例变量。（第二组提示：军用时间。）

- 17. 假设 Time 类的实现者从一种实现策略更改为另一种，同时保持公共接口不变。使用 Time 类的程序员需要做什么？

- 18. 考虑一个表示字母等级的类 Grade，例如 A+ 或 B。给出可用于实现 Grade 类的两个不同实例变量。

**练习** 现在你可以尝试本章末尾的这些练习：R9.6、R9.13。

## 编程提示 9.1

### 将所有实例变量设为私有，大多数方法设为公有

![](img/750b92790cdabe8df976962ba8bc905d_476_1.png)

所有实例变量都应该是私有的，大多数方法都应该是公有的。虽然大多数面向对象语言提供机制来显式隐藏或保护私有成员免受外部访问，但 Python 不提供。相反，类的设计者必须指示哪些实例变量和方法应该是私有的。然后，类用户有责任不侵犯隐私。

Python 程序员中常见的做法是使用以下划线开头的名称来表示私有实例变量和方法。单下划线作为标志，提示类用户这些成员是私有的。然后你必须信任类用户不会尝试直接访问这些项目。文档生成器工具认识到这种技术，并在文档中标记私有实例变量和方法。

你应该始终使用封装，即所有实例变量都是私有的，并且仅通过方法进行操作。

通常，方法是公有的。但是，有时你有一个仅由其他方法用作辅助方法的方法。在这种情况下，你应该使用以下划线开头的名称将辅助方法设为私有。

## 9.5 构造函数

构造函数初始化对象的实例变量。

构造函数定义并初始化对象的实例变量。每当创建对象时，构造函数都会自动调用。

要创建类的实例，你使用类名，就好像它是一个函数一样，并附上构造函数所需的任何参数。要创建 CashRegister 类的实例，我们使用命令：

```
register = CashRegister()
```

创建对象时会自动调用构造函数。

这里创建了一个对象，CashRegister 类的构造函数会自动调用。这个特定的构造函数不需要参数。

构造函数负责定义和初始化对象中要包含的所有实例变量。构造函数完成工作后，会返回对新创建并初始化的对象的引用。该引用保存在变量中，以便我们稍后可以在对象上调用方法。

构造函数使用特殊方法名 __init__ 定义。

Python 为构造函数使用特殊名称 __init__，因为其目的是初始化类的一个实例：

```
def __init__(self):
    self.__itemCount = 0
    self.__totalPrice = 0
```

请注意构造函数定义中的 self 参数变量。每个构造函数的第一个参数变量必须是 self。当构造函数被调用以构造新对象时，self 参数变量被设置为正在初始化的对象。

当你第一次在构造函数中引用实例变量时，该实例变量被创建。例如，

```
self.__itemCount = 0
```

在新创建的对象中创建一个 __itemCount 实例变量，并将其初始化为零。

有时，允许以不同方式创建对象可能很有用。例如，我们可以使用以下形式的 list 构造函数创建一个空列表：

```
empty = list()
```

或者使用 list 构造函数的另一个版本创建现有列表的副本：

```
duplicate = list(values)
```

![](img/750b92790cdabe8df976962ba8bc905d_477_0.png)

构造函数就像对象的一组汇编说明。





## 语法 9.1 构造函数

![](img/750b92790cdabe8df976962ba8bc905d_478_0.png)

> 默认参数可以与构造函数一起使用，以提供创建对象的不同方式。

Python 允许你为每个类定义只有一个构造函数。但你可以定义一个带有默认参数值的构造函数（参见专题 9.1）来模拟多个定义。例如，考虑一个 BankAccount 类，它需要两种构造函数形式：一种接受带有初始余额的参数，另一种使用默认初始余额 0。可以通过为 initialBalance 参数变量包含一个默认参数来实现这一点，

```
class BankAccount :
    def __init__(self, initialBalance = 0) :
        self.balance = initialBalance
```

类的用户可以在创建对象时选择使用哪种形式。如果在创建 BankAccount 对象时未向构造函数传递任何值，

```
joesAccount = BankAccount()
```

将使用默认值。如果向构造函数传递一个值，

```
joesAccount = BankAccount(499.95)
```

将使用该值而不是默认值。

![](img/750b92790cdabe8df976962ba8bc905d_478_1.png)

- 19. 第 9.2 节中的 Counter 类没有构造函数。提供一个。

- 20. 考虑类

  ```
  class Person :
      def __init__(self, firstName, lastName) :
          self.__name = lastName + ", " + firstName
          ...
  ```

  如果按如下方式构造对象
  ```
  harry = Person("Harry", "Morgan")
  ```
  其实例变量 __name 的值是多少？

- 21. 为 Person 构造函数提供一个实现，以便在调用
  p = Person()
  后，p 的 __name 实例变量为 "unknown"。

- 22. 如果为 CashRegister 类不提供构造函数，会发生什么？

- 23. 考虑一个 `Item` 类，其对象包含两个实例变量：一个字符串 `_description` 和一个浮点数值 `_price`。为构造函数提供一个实现：
  ```python
  def __init__(self):
  ```

- 24. 为 `Item` 类定义一个构造函数，允许在创建新 `Item` 对象时使用以下任何一种形式。
  ```python
  Item("Corn Flakes")
  Item("Corn Flakes", 3.95)
  Item()
  ```

**练习** 现在你可以尝试本章末尾的这些练习：R9.9、P9.4、P9.5。

## 尝试调用构造函数

![](img/750b92790cdabe8df976962ba8bc905d_479_0.png)

创建对象时会自动调用构造函数：
`register1 = CashRegister()`
对象构造完成后，不应再次直接在该对象上调用构造函数：
`register1.__init__()  # Bad style`
诚然，构造函数可以将新的 `CashRegister` 对象设置为清除状态，但你不应在现有对象上调用构造函数。相反，应使用新对象替换该对象：
`register1 = CashRegister()  # OK`
一般来说，你永远不应调用以双下划线开头的 Python 方法。所有这些方法都是为特定内部目的而设计的（在此情况下，用于初始化新创建的对象）。

## 默认参数和命名参数

![](img/750b92790cdabe8df976962ba8bc905d_479_1.png)

在前一节中，你了解到默认参数使得可以以多种方式初始化对象。此功能不仅限于构造函数。在 Python 中，你可以为任何函数或方法的参数变量指定默认值。例如，
`def readIntBetween(prompt, low = 0, high = 100) :`
当你按 `readIntBetween("Temperature:")` 调用此函数时，默认参数会自动提供，就好像你调用了 `readIntBetween("Temperature:", 0, 100)` 一样。你可以覆盖一些或所有默认值。例如，`readIntBetween("Percent:", 10)` 与 `readIntBetween("Percent:", 10, 100)` 相同。
函数或方法调用中的参数会按指定顺序传递给函数或方法的参数变量。但你可以按任何顺序传递参数，前提是使用 *命名参数*，如下所示：
`temp = readIntBetween(low=50, high=90, prompt="Temperature:")`
你已经见过一个命名参数的示例：print 函数的 `end` 参数。
使用命名参数时，不必为每个参数命名。只有按无序指定的参数变量的参数才需要命名。例如，
`temp = readIntBetween("Price:", high=1000)`
这里，`prompt` 参数变量设置为 "Price:"，`low` 设置为其默认值，`high` 设置为 1000。

## 9.6 实现方法

在实现类时，需要为所有方法提供方法体。实现方法与实现函数非常相似，只有一个本质区别：在方法体中访问对象的实例变量。

例如，以下是 `CashRegister` 类的 `addItem` 方法的实现。（本节末尾可以找到其余方法。）

```
def addItem(self, price):
    self.__itemCount = self.__itemCount + 1
    self.__totalPrice = self.__totalPrice + price
```

与构造函数一样，每个方法都必须包含特殊的 `self` 参数变量，并且必须将其列在第一位。调用方法时，

> 对方法应用的对象会自动传递给方法的 self 参数变量。

`register1.addItem(2.95)` 对调用方法的对象（`register1`）的引用会自动传递给 `self` 参数变量（参见图 4）。其余参数变量必须作为方法调用的参数提供。在前面的示例中，`price` 参数变量设置为 2.95。

![](img/750b92790cdabe8df976962ba8bc905d_480_0.png)

**图 4** self 引用的赋值

添加项目时，会影响调用该方法的收银机对象的实例变量。

![](img/750b92790cdabe8df976962ba8bc905d_481_0.png)

在方法中，通过 self 参数变量访问实例变量。

要在方法中访问实例变量（如 `_itemCount` 或 `_totalPrice`），必须通过 self 引用访问变量名。这表示你想访问调用该方法的对象的实例变量，而不是其他 CashRegister 对象的实例变量。

addItem 方法的第一条语句是

```
self._itemCount = self._itemCount + 1
```

哪个 `_itemCount` 被递增？在此调用中，是 register1 对象的 `_itemCount`。（参见图 4。）

当一个方法需要在同一对象上调用另一个方法时，你在 self 参数上调用该方法。假设我们想要提供一个 CashRegister 方法，用于添加多个相同项目的实例。实现此方法的简单方法是反复调用 addItem 方法：

```
def addItems(self, quantity, price) :
    for i in range(quantity) :
        self.addItem(price)
```

## 语法 9.2 方法定义

语法
```
class ClassName :
    def methodName(self, parameterName1, parameterName2, ...) :
        method body
        ...
```

每个方法都必须包含特殊的 self 参数变量。调用方法时，它会自动赋值。

```
class CashRegister :
    ...
    def addItem(self, price) :
        self._itemCount = self._itemCount + 1
        self._totalPrice = self._totalPrice + price
        ...
```

实例变量使用 self 参数引用。
局部变量

这里，addItem 方法是在由 self 引用的对象上调用的。即调用 addItems 方法的对象。例如，在调用 register1.addItems(6, 0.95) 时，addItem 方法在 register1 对象上被调用六次。

你现在已经掌握了实现 CashRegister 类所需的所有概念。该类的完整代码如下。在下一节中，你将看到如何测试该类。

## ch09/cashregister.py

```
1 ##
2 ## This module defines the CashRegister class.
3 ##
4 ##
5 # A simulated cash register that tracks the item count and the total amount due.
6 ##
7 class CashRegister :
8 ## Constructs a cash register with cleared item count and total.
9 ##
10 def __init__(self) :
11 self.__itemCount = 0
12 self.__totalPrice = 0.0
13 ##
14 # Adds an item to this cash register.
15 ## @param price the price of this item
16 ##
17 def addItem(self, price) :
18 self.__itemCount = self.__itemCount + 1
19 self.__totalPrice = self.__totalPrice + price
20 ##
21 # Gets the price of all items in the current sale.
22 ## @return the total price
23 ##
24 def getTotal(self) :
25 return self.__totalPrice
26 ##
27 # Gets the number of items in the current sale.
28 ## @return the item count
29 ##
30 def getCount(self) :
31 return self.__itemCount
32 ##
33 # Clears the item count and the total.
34 ##
35 def clear(self) :
36 self.__itemCount = 0
37 self.__totalPrice = 0.0
```

- 25. 执行这些语句后，register1._itemCount、register1._totalPrice、register2._itemCount 和 register2._totalPrice 的值是多少？register1 = CashRegister() register1.addItem(0.90) register1.addItem(0.95) register2 = CashRegister() register2.addItem(1.90)




- 26. 实现 CashRegister 类的 getDollars 方法，该方法返回总销售额的美元金额，不包含美分。
- 27. 为 CashRegister 类定义并实现 giveChange(self, payment) 方法，该方法针对提供的付款找零，并将收银机重置以进行下一笔销售。

Practice It Now 现在你可以尝试本章末尾的练习：P9.19、P9.20、P9.21。

## 仅在构造函数中定义实例变量

Python 是一种动态语言，其中所有变量（包括实例变量）都在运行时创建。因此，没有什么能阻止你在类的任何方法中创建实例变量。例如，在第 9.2 节中，我们调用 reset 方法来创建 _value 实例变量。那只是一个临时解决方案，因为当时尚未介绍构造函数。
你知道，在任何方法被调用之前，构造函数都会先被调用，因此在构造函数中创建的任何实例变量都一定可以在所有方法中使用。相比之下，在方法中创建实例变量是危险的。考虑第 9.2 节中的代码。如果程序员在新创建的对象上调用 click 方法，而不调用 reset 方法，当 click 方法尝试递增不存在的 _value 变量时，将发生运行时错误。
因此，你应该养成在构造函数中创建所有实例变量的习惯。

![](img/750b92790cdabe8df976962ba8bc905d_483_0.png)

## 类变量

有时，某个值更适合属于类，而不是类的任何对象。你使用类变量来实现此目的。（类变量通常被称为“静态变量”——这个术语起源于 C++ 语言。）
下面是一个典型示例：我们希望按顺序分配银行账户号码。也就是说，我们希望银行账户构造函数为第一个账户构造编号 1001，下一个编号 1002，依此类推。为了解决这个问题，我们需要有一个 _lastAssignedNumber 的单一值，它是类的属性，而不是类的任何对象的属性。类变量与方法在同一级别声明。（相比之下，实例变量是在构造函数中创建的）。

![](img/750b92790cdabe8df976962ba8bc905d_483_1.png)

![](img/750b92790cdabe8df976962ba8bc905d_483_2.png)

> “静态”这一术语是 C++ 语言的遗留用语，与该术语的常规用法无关。

```
class BankAccount:
    _lastAssignedNumber = 1000 # A class variable

    def __init__(self):
        self._balance = 0
        BankAccount._lastAssignedNumber = BankAccount._lastAssignedNumber + 1
        self._accountNumber = BankAccount._lastAssignedNumber

    ...
```

每个 BankAccount 对象都有自己的 _balance 和 _accountNumber 实例变量，但 _lastAssignedNumber 变量只有一个副本。该变量存储在单独的位置，位于任何 BankAccount 对象之外。

> 类变量属于类，而不是类的任何实例。

请注意，你引用类变量的方式是 BankAccount._lastAssignedNumber。与实例变量一样，类变量应始终为私有，以确保其他类的方法不会更改其值。但是，类常量可以是公有。例如，BankAccount 类可以定义一个公有常量值，如
class BankAccount:
    OVERDRAFT_FEE = 29.95
...
任何类的方法都可以引用此类常量，如 BankAccount.OVERDRAFT_FEE。

## 9.7 测试类

单元测试验证类在完整程序之外的隔离环境中是否工作正确。

在前一节中，我们完成了 CashRegister 类的实现。你可以用它做什么？从长远来看，你的类可能会成为更大程序的一部分，该程序与用户交互、将数据存储在文件中等等。但是，在将类集成到程序之前，最好始终在隔离环境中对其进行测试。在完整程序之外的隔离环境中进行测试，称为单元测试。测试你的类有两种选择。一些交互式开发环境提供对 Python shell（参见编程提示 1.1）的访问，在其中可以执行单个语句。你可以通过构造对象、调用方法并验证是否获得预期的返回值来简单地测试类。下面显示了测试 CashRegister 类的示例交互式会话：

![](img/750b92790cdabe8df976962ba8bc905d_484_0.png)

工程师在隔离环境中测试零件。这是单元测试的一个示例。

```
>>> from cashregister import CashRegister
>>> reg = CashRegister()
>>> reg.addItem(1.95)
>>> reg.addItem(0.95)
>>> reg.addItem(2.50)
>>> print(reg.getTotal())
3
>>> print(reg.getTotal())
5.4
>>>
```

要测试类，请使用交互式测试环境，或编写测试程序来执行测试指令。

交互式测试快速且方便，但有一个缺点。当你发现并修复错误时，需要重新输入测试。随着类变得更加复杂，你应该编写测试程序。测试程序是一个驱动模块，它导入类并包含运行类方法的语句。测试程序通常执行以下步骤：

- 1. 构造正在测试的类的一个或多个对象。
- 2. 调用一个或多个方法。
- 3. 打印出一个或多个结果。
- 4. 打印预期结果。

下面是一个运行 CashRegister 类方法的程序。它构造一个 CashRegister 类型的对象，三次调用 addItem 方法，并显示 getCount 和 getTotal 方法的结果。

### ch09/registertester.py

```
##
# This program tests the CashRegister class.
#
from cashregister import CashRegister

register1 = CashRegister()
register1.addItem(1.95)
register1.addItem(0.95)
register1.addItem(2.50)
print(register1.getCount())
print("Expected: 3")
print("%.2f" % register1.getTotal())
print("Expected: 5.40")
```

### 程序运行

```
3
Expected: 3
5.40
Expected: 5.40
```

在我们的示例程序中，我们添加了总计 5.40 美元的三个商品。在显示方法结果时，我们还显示描述我们期望看到的值的消息。

这是一个非常重要的步骤。在运行测试程序之前，你希望花些时间思考预期结果是什么。这种思考过程将帮助你理解程序应该如何行为，并可以帮助你在早期阶段跟踪错误。

你需要将要测试的类（这里是 CashRegister 类）导入驱动模块：

```
from cashregister import CashRegister
```

运行程序的具体细节取决于你的开发环境，但在大多数环境中，两个模块必须位于同一目录中。

> 预先确定预期结果是测试的重要组成部分。

![](img/750b92790cdabe8df976962ba8bc905d_485_0.png)

- 28. 你将如何增强测试程序以测试 clear 方法？
- 29. 当你运行 registertester.py 程序时，构造了多少个 CashRegister 类的对象？
- 30. 与解释器中的交互式测试会话相比，registertester.py 程序有什么优势？

Practice It Now 现在你可以尝试本章末尾的练习：P9.10、P9.11、P9.24。

## HOW TO 9.1 实现类

一项非常常见的任务是实现一个类，其对象可以执行一组指定的操作。本 How To 将引导你完成必要的步骤。

以 `Menu` 类为例。该类的一个对象可以显示如下菜单：

![](img/750b92790cdabe8df976962ba8bc905d_486_0.png)

- 1) 开立新账户
- 2) 登录现有账户
- 3) 帮助
- 4) 退出

然后菜单等待用户提供一个值。如果用户没有提供有效值，菜单将重新显示，用户可以重试。

![](img/750b92790cdabe8df976962ba8bc905d_486_1.png)

### 步骤 1 获取对象职责的非正式列表。

小心将自己限制在问题实际需要的功能范围内。对于现实世界中的项目，例如收银机或银行账户，可能有几十个值得实现的功能。但你的工作不是忠实地模拟现实世界。你只需要确定解决特定问题所需的职责。

在菜单的情况下，你需要

- 显示菜单。
- 获取用户输入。

现在寻找问题描述中未包含的隐藏职责。对象是如何创建的？哪些琐碎的活动需要发生，例如在每笔销售开始时清空收银机？

在菜单示例中，考虑菜单是如何生成的。程序员创建一个空菜单对象，然后添加“开立新账户”、“帮助”等选项。这是另一个职责：

- 添加选项：

### 步骤 2 指定公共接口。

将步骤 1 中的列表转换为一组方法，带有特定的参数变量和返回值。许多程序员发现，如果写出应用于示例对象的方法调用，这一步会更简单，如下所示：

```
mainMenu = Menu()
mainMenu.addOption("Open new account")
// Add more options
input = mainMenu.getInput()
```

现在我们有一个特定的方法列表。

- addOption(option)
- getInput()

显示菜单怎么办？在不询问用户输入的情况下显示菜单没有意义。但是，如果用户提供了错误输入，`getInput` 可能需要多次显示菜单。因此，`display` 是一个很好的辅助方法候选。

为了完成公共接口，你需要指定构造函数。问问自己，为了构造你的类的一个对象，你需要哪些信息。如果你需要用户提供的值，那么构造函数必须指定一个或多个参数变量。

在菜单示例中，我们可以使用一个不需要任何参数的构造函数。




以下是公共接口：

```
class Menu :
    def __init__(self) :
        . . .
    def addOption(self, option) :
        . . .
    def getInput(self) :
        . . .
```

## 步骤 3 记录公共接口。

为类提供文档注释，然后为每个方法添加注释。

```
## A menu that is displayed in the terminal window.
#
class Menu :
    ## Constructs a menu with no options.
    #
    def __init__(self) :
        . . .
    ## Adds an option to the end of this menu.
    # @param option the option to add
    def addOption(self, option) :
        . . .
    ## Displays the menu, with options numbered starting with 1, and prompts
    # the user for input. Repeats until a valid input is supplied.
    # @return the number that the user supplied
    def getInput(self) :
```

## 步骤 4 确定实例变量。

问问自己，对象需要存储什么信息才能完成其工作。对象需要能够仅使用其实例变量和方法参数来处理每个方法。
逐个检查每个方法，或许可以从简单的或有趣的方法开始，问问自己对象需要什么才能执行方法的任务。除了方法参数之外，还需要哪些数据项？为这些数据项创建实例变量。
在我们的示例中，让我们从 addOption 方法开始。我们显然需要存储添加的菜单选项，以便以后可以将其作为菜单的一部分显示。我们应该如何存储选项？作为字符串列表？作为一个长字符串？这两种方法都可以实现。我们在这里将使用列表。练习 P9.9 要求你实现另一种方法。
现在考虑 getInput 方法。它显示存储的选项并读取一个整数。在检查输入是否有效时，我们需要知道菜单项的数量。因为我们将它们存储在列表中，所以菜单项的数量就是列表的大小。如果你将菜单项存储在一个长字符串中，你可能需要保留另一个实例变量来存储项计数。

## 步骤 5 实现构造函数。

实现类的构造函数，它定义并初始化实例变量。
在此示例中，options 被设置为空列表。

```
def __init__(self) :
    self.__options = []
```

## 步骤 6 实现方法。

一次一个地实现类中的方法，从最简单的开始。例如，以下是 addOption 方法的实现：

```
def addOption(self, option) :
    self.__options.append(option)
```

以下是 getInput 方法。这个方法稍微复杂一些。它会循环直到获得有效输入，在读取输入之前显示菜单选项：

```
def getInput(self) :
    done = False
    while not done :
        for i in range(len(self._options)) :
            print("%d %s" % (i + 1, self._options[i]))
        userChoice = int(input())
        if userChoice >= 1 and userChoice < len(self._options) :
            done = True
    return userChoice
```

如果你发现实现某些方法有困难，可能需要重新考虑实例变量的选择。初学者一开始选择一组无法准确描述对象状态的实例变量是很常见的。不要犹豫，回去重新考虑你的实现策略。

## 步骤 7 测试你的类。

编写一个简短的测试程序并执行它。测试程序应该调用你在步骤 2 中找到的方法。

```
mainMenu = Menu()
mainMenu.addOption("Open new account")
mainMenu.addOption("Log into existing account")
mainMenu.addOption("Help")
mainMenu.addOption("Quit")
choice = mainMenu.getInput()
print("Input:", choice)
```

### 程序运行

1) 开设新账户
2) 登录现有账户
3) 帮助
4) 退出
5)
1) 开设新账户
2) 登录现有账户
3) 帮助
4) 退出
3
输入：3

完整的 Menu 类和 menutester 程序如下所示。

## ch09/menu.py

```
##
## This module defines the Menu class.
##
## A menu that is displayed in the terminal window.
class Menu :
    ## Constructs a menu with no options.
    def __init__(self) :
        self._options = []
    # Adds an option to the end of this menu.
    # @param option the option to add
    def addOption(self, option) :
        self._options.append(option)

    # Displays the menu, with options numbered starting with 1, and prompts
    # the user for input. Repeats until a valid input is supplied.
    # @return the number that the user supplied
    def getInput(self) :
        done = False
        while not done :
            for i in range(len(self._options)) :
                print("%d %s" % (i + 1, self._options[i]))
            userChoice = int(input())
            if userChoice >= 1 and userChoice < len(self._options) :
                done = True
        return userChoice
```

## ch09/menutester.py

```
##
# This program tests the Menu class.
#
from menu import Menu

mainMenu = Menu()
mainMenu.addOption("Open new account")
mainMenu.addOption("Log into existing account")
mainMenu.addOption("Help")
mainMenu.addOption("Quit")
choice = mainMenu.getInput()
print("Input:", choice)
```

## 已解示例 9.1 实现银行账户类

![](img/750b92790cdabe8df976962ba8bc905d_489_0.png)

### 问题描述

你的任务是编写一个模拟银行账户的类。客户可以存款和取款。如果没有足够的资金用于取款，将收取 10 美元的透支罚金。月底时，会向账户添加利息。利率每个月可能不同。

## 步骤 1 获取对象职责的非正式列表。

- 问题描述中提到的以下职责：
  - 存款。
  - 取款。
  - 加息。

还有一个隐藏的职责。我们需要能够查明账户中有多少钱。

### 获取余额。

## 步骤 2 指定公共接口。

我们需要提供公共参数变量，并确定哪些方法是访问器，哪些是修改器。

要存款或取款，需要知道存款或取款的金额：

```
def deposit(self, amount) :
def withdraw(self, amount) :
```

要添加利息，需要知道要应用的利率：

```
def addInterest(self, rate) :
```

显然，所有这些方法都是修改器，因为它们会更改余额。

最后，我们有

```
def getBalance(self) :
```

这个方法是访问器，因为查询余额不会更改它。

现在我们来讨论构造函数。构造函数应该接受账户的初始余额。但使用默认参数允许初始零余额也很有用（参见专题 9.1）。

以下是完整的公共接口：

- 构造函数
  - `__init__(self, initialBalance = 0.0)`
- 修改器
  - `deposit(self, amount)`
  - `withdraw(self, amount)`
  - `addInterest(self, rate)`
- 访问器
  - `getBalance(self)`

## 步骤 3 记录公共接口。

```
## A bank account has a balance that can be changed by deposits and withdrawals.
##
class BankAccount :
    # Constructs a bank account with a given balance.
    # @param initialBalance the initial account balance (default = 0.0)
    def __init__(self, initialBalance = 0.0) :
    # Deposits money into this account.
    # @param amount the amount to deposit
    def deposit(self, amount) :
    # Makes a withdrawal from this account, or charges a penalty if
    # sufficient funds are not available.
    # @param amount the amount of the withdrawal
    def withdraw(self, amount) :
    # Adds interest to this account.
    # @param rate the interest rate in percent
    def addInterest(self, rate) :
    # Gets the current balance of this account.
    # @return the current balance.
    def getBalance(self) :
```

## 步骤 4 确定实例变量。

显然我们需要存储银行余额。
`self._balance = initialBalance`

我们需要存储利率吗？不需要——它每个月都会变化，并作为参数提供给 addInterest。取款罚金呢？问题描述指出它是固定的 10 美元，因此我们无需存储它。如果罚金可能随时间变化，就像大多数真实银行账户一样，我们需要将其存储在某个地方（也许在 Bank 对象中），但模拟现实世界的每个方面不是我们的工作。

## 步骤 5 实现构造函数和方法。

让我们从一个简单的开始：

```
def getBalance(self) :
    return self._balance
```

存款方法稍微有趣一些：

```
def deposit(self, amount) :
    self._balance = self._balance + amount
```

取款方法需要在资金不足时收取罚金：

```
def withdraw(self, amount) :
    PENALTY = 10.0
    if amount > self._balance :
        self._balance = self._balance - PENALTY
    else :
        self._balance = self._balance - amount
```

最后，以下是 addInterest 方法。我们计算利息，然后将其添加到余额中：

```
def addInterest(self, rate) :
    amount = self._balance * rate / 100.0
    self._balance = self._balance + amount
```

构造函数再次非常简单：

```
def __init__(self, initialBalance = 0.0) :
    self._balance = initialBalance
```

这就完成了实现（请参见源代码中的 ch09/bankaccount.py）。

## 步骤 6 测试你的类。

以下是一个简单的测试程序，用于测试所有方法：

```
from bankaccount import BankAccount

harrysAccount = BankAccount(1000.0)
harrysAccount.deposit(500.0) # Balance is now $1500
harrysAccount.withdraw(2000.0) # Balance is now $1490
harrysAccount.addInterest(1.0) # Balance is now $1490 + 14.90
print("% .2f" % harrysAccount.getBalance())
print("Expected: 1504.90")
```



```
Program Run
1504.90
Expected: 1504.90
```

## 9.8 问题求解：跟踪对象

你已经看到手动跟踪技术对于理解程序如何工作很有用。当你的程序包含对象时，调整这种技术很有用，这样你可以更好地理解对象数据和封装。

将方法写在卡片正面，实例变量写在背面。

为每个对象使用一张索引卡或便利贴。在正面，写出对象可以执行的方法。在背面，为实例变量的值制作一个表格。

下面是 CashRegister 对象的一张卡片：

![](img/750b92790cdabe8df976962ba8bc905d_492_0.png)

从小程度上说，这让你了解封装。对象通过其公共接口（卡片正面）进行操作，实例变量隐藏在背面。（这里，我们不在变量名中添加下划线。这是 Python 的一个实现细节。）

当对象构建时，填写实例变量的初始值：

| itemCount | totalPrice |
|---|---|
| 0 | 0 |

当调用修改器方法时，更新实例变量的值。

每当执行修改器方法时，划掉旧值并在下方写入新值。以下是调用 addItem 方法后发生的情况：

| itemCount | totalPrice |
|---|---|
| ~~0~~ 1 | ~~0~~ 19.95 |

如果你的程序中有多个对象，你会有多张卡片，每个对象一张：

![](img/750b92790cdabe8df976962ba8bc905d_493_0.png)

在设计类时，这些图表也很有用。假设你被要求增强 CashRegister 类以计算销售税。在卡片正面添加一个 getSalesTax 方法。现在翻转卡片，查看实例变量，并问自己对象是否拥有足够的信息来计算答案。请记住，每个对象都是一个自治单元。任何可用于计算的数据值必须是

- 一个实例变量。
- 一个方法参数。

要计算销售税，我们需要知道税率和应税商品的总额。（在许多州，食品不征收销售税。）我们没有这些可用信息。让我们为税率和应税总额引入额外的实例变量。税率可以在构造函数中设置（假设它在对象生命周期内保持不变）。添加商品时，我们需要被告知该商品是否应税。如果是，我们将其价格添加到应税总额中。

例如，考虑以下语句。

```
register2 = CashRegister(7.5)   # 7.5 percent sales tax
register2.addItem(3.95, False)  # Not taxable
register2.addItem(19.95, True)  # Taxable
```

当你在卡片上记录效果时，它看起来像这样：

| itemCount | totalPrice | taxableTotal | taxRate |
|---|---|---|---|
| 0 | 0 | 0 | 7.5 |
| 1 | 4.95 | | |
| 2 | 23.90 | 19.95 | |

有了这些信息，计算税金就变得容易了。它是 taxableTotal x taxRate / 100。跟踪对象帮助我们理解了需要额外实例变量。下面提供了一个计算销售税的增强版 CashRegister 类。

```
ch09/cashregister2.py
##
# This module defines the CashRegister class.
#
#
```

```python
# A simulated cash register that tracks the item count and the total amount due.
class CashRegister:
    # Constructs a cash register with cleared item count and total.
    # @param taxRate the tax rate to use with this cash register
    def __init__(self, taxRate):
        self._itemCount = 0
        self._totalPrice = 0.0
        self._taxableTotal = 0.0
        self._taxRate = taxRate

    # Adds an item to this cash register.
    # @param price the price of this item
    # @param taxable True if this item is taxable
    def addItem(self, price, taxable):
        self._itemCount = self._itemCount + 1
        self._totalPrice = self._totalPrice + price
        if taxable:
            self._taxableTotal = self._taxableTotal + price

    # Gets the price of all items in the current sale.
    # @return the total price
    def getTotal(self):
        return self._totalPrice + self._taxableTotal * self._taxRate / 100

    # Gets the number of items in the current sale.
    # @return the item count
    def getCount(self):
        return self._itemCount

    # Clears the item count and the total.
    def clear(self):
        self._itemCount = 0
        self._totalPrice = 0.0
        self._taxableTotal = 0.0
```

## ch09/registertester2.py

```python
# This program tests the enhanced CashRegister class.
from cashregister2 import CashRegister
register1 = CashRegister(7.5)
register1.addItem(3.95, False)
register1.addItem(19.95, True)
print(register1.getCount())
print("Expected: 2")
print("%.2f %s" % (register1.getTotal(), "Expected: 25.40"))
```

![](img/750b92790cdabe8df976962ba8bc905d_495_0.png)

31. 考虑一个 Car 类，它模拟汽车的燃油消耗。我们将假设一个固定效率（每加仑英里数），在构造函数中提供。有添加汽油、行驶给定距离和检查油箱中剩余汽油量的方法。为 Car 对象制作一张卡片，选择合适的实例变量，并显示对象构建后的值。

32. 跟踪以下方法调用：

```
myCar = Car(25)
myCar.addGas(20)
myCar.drive(100)
myCar.drive(200)
myCar.addGas(5)
```

33. 假设你被要求通过添加一个 getMilesDriven 方法来模拟汽车的里程表。为对象的卡片添加一个适合计算此方法的实例变量。

![](img/750b92790cdabe8df976962ba8bc905d_495_1.png)

34. 跟踪自检 32 中的方法，更新你在自检 33 中添加的实例变量。

立即练习 现在你可以尝试本章末尾的这些练习：R9.10, R9.11, R9.12。

## 9.9 问题求解：对象数据的模式

当你设计一个类时，你首先考虑使用该类的程序员的需求。你提供类的用户在操作对象时会调用的方法。当你实现类时，你需要想出类的实例变量。这并不总是显而易见如何做到这一点。幸运的是，有一小套重复出现的模式，你在设计自己的类时可以调整。我们将在以下部分介绍这些模式。

### 9.9.1 保持总计

一个用于总计的实例变量在增加或减少总金额的方法中被更新。

许多类需要跟踪一个可以随着某些方法被调用而上升或下降的数量。示例：

- 银行账户有一个余额，存款会增加，取款会减少。
- 收银机在将商品添加到销售时会增加总额，在销售结束后清除。
- 汽车油箱中有汽油，添加燃油时增加，汽车行驶时减少。

在所有这些情况下，实现策略是相似的。保留一个表示当前总计的实例变量。例如，对于收银机，我们定义了 _totalPrice 实例变量。
找到影响总计的方法。通常有一个方法按给定金额增加它：

```
def addItem(self, price):
    self._totalPrice = self._totalPrice + price
```

根据类的性质，可能有一个减少或清除总计的方法。在收银机的情况下，有一个 clear 方法：

```
def clear(self):
    self._totalPrice = 0.0
```

通常有一个产生当前总计的方法。它很容易实现：

```
def getTotal(self):
    return self._totalPrice
```

所有管理总计的类都遵循相同的基本模式。找到影响总计的方法，并为增加或减少它提供适当的代码。找到报告或使用总计的方法，并让这些方法读取当前总计。

### 9.9.2 计数事件

一个计数事件的计数器在对应于事件的方法中被递增。

你通常需要计算对象生命周期中某些事件发生的频率。例如：

- 在收银机中，你想知道销售中添加了多少商品。
- 银行账户对每笔交易收取费用；你需要计算它们。

保留计数器，例如 _itemCount。在对应于你想要计数的事件的方法中递增计数器：

```
def addItem(self, price):
    self._totalPrice = self._totalPrice + price
    self._itemCount = self._itemCount + 1
```

你可能需要清除计数器，例如在销售结束或结算期结束时：

```
def clear(self):
    self._totalPrice = 0.0
    self._itemCount = 0
```

可能有也可能没有一个向类用户报告计数的方法。计数可能仅用于计算费用或平均值。找出你的类中哪些方法使用计数，并在这些方法中读取当前值。

### 9.9.3 收集值

一个对象可以在列表中收集其他对象。

一些对象收集数字、字符串或其他对象。例如，每个多项选择题都有若干选项。收银机可能需要存储当前销售的所有价格。

使用列表来存储值。在构造函数中，定义实例变量并将其初始化为空集合：

```
def __init__(self):
    self._choices = [] # An empty cart.
```

![](img/750b92790cdabe8df976962ba8bc905d_496_0.png)

购物车对象需要管理一组商品。





你需要提供一些机制来添加值。通常会提供一个方法，用于向集合中追加一个值：

```
def addChoice(self, choice):
    self._choices.append(choice)
```

问题对象的用户可以多次调用此方法来添加各种选项。

## 9.9.4 管理对象的属性

对象属性可以通过 getter 方法访问，并通过 setter 方法更改。

属性是对象的一个值，该对象的用户可以设置和检索该值。例如，学生对象可能有姓名和 ID。

提供一个实例变量来存储属性的值，并编写方法来获取和设置它。

```
class Student :
    def __init__(self) :
        self._name = ""

    def getName(self) :
        return self._name

    def setName(self, newName) :
        self._name = newName
```

在 setter 方法中添加错误检查是常见的。例如，我们可能希望拒绝空白姓名：

```
def setName(self, newName) :
    if len(newName) > 0 :
        self._name = newName
```

有些属性在构造函数中设置后不应更改。例如，学生的 ID 可能是固定的（不像学生的姓名，可能会更改）。在这种情况下，不要提供 setter 方法。

```
class Student :
    def __init__(self, id) :
        self._id = id

    def getId(self) :
        return self._id

    # No setId method
    ...
```

## 9.9.5 具有不同状态的对象建模

如果你的对象可以具有多种影响行为的状态之一，请为当前状态提供一个实例变量。

有些对象的行为取决于过去发生了什么。例如，Fish 对象在饥饿时可能会寻找食物，在吃饱后会忽略食物。这样的对象需要记住它是否最近吃过东西。

提供一个建模状态的实例变量，以及一些用于状态值的常量。

```
class Fish :
    # Constant state values.
    NOT_HUNGRY = 0
    SOMEWHAT_HUNGRY = 1
    VERY_HUNGRY = 2

    def __init__(self) :
        self._hungry = Fish.NOT_HUNGRY
        ...
```

确定哪些方法会更改状态。在此示例中，刚吃过食物的鱼不会饥饿。但随着鱼的移动，它会变得更饿。

```
def eat(self) :
    self._hungry = Fish.NOT_HUNGRY
    ...
```

```
def move(self) :
    if self._hungry < Fish.VERY_HUNGRY :
        self._hungry = self._hungry + 1
```

最后，确定状态在哪里影响行为。一条非常饥饿的鱼会首先想要寻找食物。

```
def move(self) :
    if self._hungry == Fish.VERY_HUNGRY :
        Look for food.
    ...
```

![](img/750b92790cdabe8df976962ba8bc905d_498_0.png)

如果鱼处于饥饿状态，其行为会改变。

## 9.9.6 描述对象的位置

要建模一个移动对象，你需要存储并更新其位置。

有些对象在其生命周期内会移动，并记住其当前位置。例如，

- 火车沿着轨道行驶，并记录距离终点站的距离。
- 生活在网格上的模拟虫子从一个网格位置爬到下一个位置，或向左或向右转 90 度。
- 炮弹被射入空中，然后在重力作用下下降。

这些对象需要存储其位置。根据其运动的性质，它们可能还需要存储其方向或速度。

如果对象沿直线移动，你可以将位置表示为从固定点的距离。

```
self.distanceFromTerminus = 0.0
```

如果对象在网格中移动，请记住其在网格中的当前位置和方向：

```
self.row = 0
self._column = 0
self._direction = "N"
```

当你建模一个物理对象，例如炮弹时，你需要跟踪位置和速度，可能在二维或三维中。这里我们建模一个

网格中的虫子需要存储其行、列和方向。

![](img/750b92790cdabe8df976962ba8bc905d_499_0.png)

笔直向上射入空中的炮弹，因此我们只需要跟踪其高度，而不需要跟踪其 x- 或 y-位置。（在家不要尝试。）

```
self._zPosition = 0.0
self._zVelocity = 0.0
```

会有方法来更新位置。在最简单的情况下，你可能会被告知对象移动了多少：

```
def move(self, distanceMoved) :
    self._distanceFromTerminus = self._distanceFromTerminus + distanceMoved
```

如果移动发生在网格中，你需要根据当前方向更新行或列：

```
def moveOneUnit(self) :
    if self._direction == "N" :
        self._row = self._row - 1
    elif self._direction == "E" :
        self._column = self._column + 1
    ...
```

练习 29.28 向你展示了如何使用已知速度更新物理对象的位置。

每当你有一个移动对象时，请记住你的程序将以某种方式模拟实际运动。找出该模拟的规则，例如沿直线移动或在具有整数坐标的网格中移动。这些规则决定了如何表示当前位置。然后找到移动对象的方法，并根据模拟的规则更新位置。

![](img/750b92790cdabe8df976962ba8bc905d_499_1.png)

- 35. 假设我们想要统计银行账户在对账单期间的交易数量，并向 BankAccount 类添加一个计数器：self._transactionCount = 0。这个计数器需要在哪些方法中更新？

- 36. 在第 9.9.3 节的示例中，为什么需要 add 方法？也就是说，为什么问题对象的用户不能直接调用列表类的 append 方法？

- 37. 假设我们想要增强第 9.6 节中的 CashRegister 类，以跟踪所有购买商品的价格用于打印收据。你应该提供哪个实例变量？应该修改哪些方法？

- 38. 考虑一个具有税号和薪水属性的 Employee 类。这些属性中，哪些应该只有 getter 方法，哪些应该同时具有 getter 和 setter 方法？

- 39. 查看第 9.6.6 节中虫子示例的 direction 实例变量。这是哪种模式的示例？

练习它 现在你可以尝试本章末尾的这些练习：P9.6、P9.7、P9.12。

## 计算与社会 9.1 电子投票机

![](img/750b92790cdabe8df976962ba8bc905d_500_0.png)

在 2000 年美国总统选举中，选票由各种机器统计。有些机器处理纸质选票；其他机器要求选民打孔以指示他们的选择（见下文）。当选民不够小心时，纸张残余物——如今臭名昭著的“悬挂 chad”——会部分卡在打孔卡中，导致选票被误计。需要人工重新计票，但由于时间限制和程序争执，并非所有地方都进行了重新计票。这一情况引发了这样一个问题：许多人心中是否存在疑虑，即如果投票机准确计算了选民的意图，选举结果是否会有所不同。

![](img/750b92790cdabe8df976962ba8bc905d_500_1.png)

打孔卡选票

随后，投票机制造商认为电子投票机将避免打孔卡或光学扫描表格造成的问题。在电子投票机中，选民通过按按钮或触摸计算机屏幕上的图标来指示他们的偏好。通常，每位选民在投出选票前都会看到一个摘要屏幕供审查。该过程与使用银行的自动柜员机非常相似。

这些机器似乎更有可能使选票以选民意图的方式被计算。然而，围绕某些类型的电子投票机存在重大争议。如果机器仅仅统计选票并在选举结束后打印出总数，那么你如何知道机器工作正确？机器内部是一台执行程序的计算机，正如你从自身经验中可能知道的那样，程序可能会有漏洞。

事实上，有些电子投票机会隔离漏洞修复。已有报告称机器报告了不可能的统计结果。当机器报告的选票远多于或远少于选民人数时，显然它发生了故障。不幸的是，此时无法找出实际选票。随着时间的推移，人们会期望这些漏洞在软件中得到修复。更为阴险的是，如果结果看起来合理，可能永远不会有人进行调查。

![](img/750b92790cdabe8df976962ba8bc905d_500_2.png)

触摸屏投票机

许多计算机科学家就此问题发声，并确认在当今技术下，无法判断软件是否无错误且未被篡改。他们中的许多人建议，电子投票机应采用选民可验证的审计追踪。（良好的信息来源是 http://verifiedvoting.org。）通常，可验证的机器会打印出一张选票。每位选民都可以检查选票是否已被投入老式的投票箱中。如果电子设备出现问题，打印件可以被扫描或人工计数。

在撰写本书时，这一概念既受到电子投票机制造商的强烈抵制，也受到其客户（即举行选举的州和县）的抵制。制造商声称，如果他们增加机器成本，可能无法将成本增加转嫁给客户，而这些客户的预算通常很紧张。选举官员担心打印机故障的问题，其中一些人已公开表示，他们更喜欢消除麻烦纸张的设备。

你怎么看？你可能使用自动银行柜员机从银行账户中取现金。你会查看机器发出的纸质记录吗？你会查看银行对账单吗？即使你不这样做，你是否会信任那些仔细核对余额的其他人，以便银行无法大规模作弊？

银行设备的完整性比投票机更重要还是不那么重要？难道每个投票过程不都会存在一些错误和欺诈的空间吗？为了对抗潜在的轻微混乱和欺诈风险，增加设备、纸张和人员的成本真的值得吗？计算机科学家无法回答这些问题——一个知情的社会必须做出这些决定。但是，像所有专业人士一样，他们有责任发声，并就计算设备的能力和局限性提供准确的证词。





## 9.10 对象引用

对象引用指定对象的位置。

在 Python 中，变量并不实际持有对象。它仅持有对象的内存位置。对象本身存储在其他地方（参见图 5）。

我们使用专业术语“对象引用”来表示对象的内存位置。当变量包含对象的内存位置时，我们说它引用了一个对象。例如，在语句 `reg1 = CashRegister()` 之后

the variable reg1 refers to the CashRegister object that was constructed. Technically speaking, the constructor returns a reference to the new object, and that reference is stored in the reg1 variable.

![](img/750b92790cdabe8df976962ba8bc905d_501_0.png)

图 5 包含对象引用的对象变量

### 9.10.1 共享引用

多个对象变量可以包含对同一对象的引用。

你可以有两个（或更多）存储对同一对象引用的变量，例如通过将一个赋值给另一个。

```
reg2 = reg1
```

现在你可以同时通过 reg1 和 reg2 访问同一个 CashRegister 对象，如图 6 所示。

![](img/750b92790cdabe8df976962ba8bc905d_501_1.png)

![](img/750b92790cdabe8df976962ba8bc905d_501_2.png)

图 6 引用同一对象的两个对象变量

当你复制一个对象引用时，原始引用和副本都是指向同一对象的引用（参见图 7）：

```
reg1 = CashRegister()  1
reg2 = reg1   2
reg2.addItem(2.95)   3
```

![](img/750b92790cdabe8df976962ba8bc905d_502_0.png)

> 使用 `is` 和 `is not` 运算符来测试两个变量是否为别名。

因为在第 2 步之后 reg1 和 reg2 引用同一台收银机，所以两个变量现在都引用一个项目数为 1、总价为 2.95 的收银机。引用同一对象的两个变量称为别名。

你可以使用 is（或其反向 is not）运算符来测试两个变量是否为别名：

```
if reg1 is reg2 :
    print("The variables are aliases.")
```

```
if reg1 is not reg2 :
    print("The variables refer to different objects.")
```

相比之下，== 运算符用于测试两个对象之间的相等性。也就是说，它确定对象中包含的数据是否相等，而不是两个变量是否引用同一对象。相等的对象可能由同一变量引用，也可能不是。

例如，如果我们创建第三个收银机并向其中添加一个项目

```
reg3 = CashRegister()
reg3.addItem(2.95)
```

reg3 将等于 reg1，但这些变量不是别名，因为它们引用不同的对象。

### 9.10.2 None 引用

> None 引用不引用任何对象。

如果对象引用根本不引用任何对象，它可以具有特殊值 None。通常使用 None 值来表示值从未被设置。例如，

```
middleInitial = None # No middle initial
```

你使用 is 运算符（而不是 ==）来测试对象引用是否为 None：

```
if middleInitial is None :
    print(firstName, lastName)
else :
    print(firstName, middleInitial + " ", lastName)
```

请注意，None 引用与空字符串 "" 不同。空字符串是长度为 0 的有效字符串，而 None 表示变量根本不引用任何内容。在 None 引用上调用方法是错误的。例如，

```
reg = None
print(reg.getTotal()) # Error - cannot invoke a method on a None reference.
```

此代码在运行时会导致 AttributeError 异常：

```
AttributeError: 'NoneType' object has no attribute 'getTotal'.
```

### 9.10.3 self 引用

每个方法都有一个对方法被调用的对象的引用，存储在 self 参数变量中。例如，考虑方法调用

```
reg1.addItem(2.95)
```

当方法被调用时，参数变量 self 引用与 reg1 相同的对象（参见图 8）。

如你在本章中所见，self 引用用于访问被调用方法的对象的实例变量。例如，考虑方法

```
def addItem(self, price) :
    self._itemCount = self._itemCount + 1
    self._totalPrice = self._totalPrice + price
```

在调用 reg1.addItem(2.95) 中，self 用引用 reg1 初始化，price 用 2.95 初始化。然后 self._itemCount 和 self._totalPrice 与 reg1._itemCount 和 reg1._totalPrice 相同。

![](img/750b92790cdabe8df976962ba8bc905d_503_0.png)

图 8 方法调用的 self 参数变量

你也可以在 self 上调用方法。例如，我们可以将构造函数实现为

```
def __init__(self) :
    self.clear()
```

在构造函数中，self 是对正在构造的对象的引用。clear 方法在该对象上被调用。

最后，你有时会将 self 传递给另一个方法。例如，假设你有一个 Person 类，带有方法 likes(self, other)，它检查（也许来自社交网络）一个人是否喜欢另一个人。然后你可以定义一个方法

```
def isFriend(self, other) :
    return self.likes(other) and other.likes(self)
```

请注意，在最后一个方法调用中，self 被传递给了 likes 方法。

### 9.10.4 对象的生命周期

当你使用构造函数构造对象时，对象被创建，构造函数的 self 变量被设置为对象的内存位置。最初，对象不包含任何实例变量。当构造函数执行诸如

```
self._itemCount = 0
```

这样的语句时，实例变量会被添加到对象中。最后，当构造函数退出时，它返回对对象的引用，该引用通常被捕获在一个变量中：

```
reg1 = CashRegister()
```

只要对象至少有一个引用，该对象及其所有实例变量就会保持活动状态。当对象不再被任何引用时，它最终会被虚拟机中称为“垃圾回收器”的部分删除。

![](img/750b92790cdabe8df976962ba8bc905d_504_0.png)

- 40. 假设我们有一个变量
  ```
  greeting = "Hello"
  ```
  这条语句有什么效果？
  ```
  greeting2 = greeting
  ```

- 41. 调用 `greeting3 = greeting2.upper()` 后，`greeting` 和 `greeting2` 的内容是什么？

- 42. 如果 `s` 是以下情况，`len(s)` 的值是多少？
  - a. 空字符串 `""`？
  - b. `None` 引用？

- 43. 考虑这个程序：
  ```
  from counter import Counter
  def main() :
      t = makeCounter(3)
      print(t.getValue())
      t = makeCounter(10)
      print(t.getValue())
  def makeCounter(initial) :
      c = Counter()
      c.reset()
      for i in range(init):
          c.click()
      return c
  ```

  这个程序中创建了哪些对象，它们的生命周期是什么？

**练习** 现在你可以尝试本章末尾的练习：R9.15、R9.16。

## 9.11 应用：编写 Fraction 类

在本书中，我们一直使用浮点数。但计算机存储二进制值，因此并非所有实数都能精确表示。在实数精度很重要的应用中，我们可以使用有理数来存储精确值。这有助于减少或消除执行算术运算时可能出现的舍入误差。

有理数是可以表示为两个整数之比的数：7/8。顶部的值称为分子，底部的值（不能为零）称为分母。在本节中，我们将介绍模拟有理数的 Fraction 类的设计与实现。

### 9.11.1 Fraction 类设计

如你在 9.3 节中所学，设计类的第一步是指定其公共接口。我们希望像使用整数和浮点数一样使用我们的有理数。因此，我们的 Fraction 类必须执行以下操作：

- 创建一个有理数。
- 分别访问分子和分母的值。
- 确定有理数是否为负数或零。
- 对两个有理数执行正常的数学运算（加法、减法、乘法、除法、幂运算）。
- 逻辑比较两个有理数。
- 生成有理数的字符串表示。

Fraction 类的对象将是不可变的，因为没有任何操作会修改对象的实例变量。这与 Python 使用的不可变 int 和 float 类型类似。

![](img/750b92790cdabe8df976962ba8bc905d_505_0.png)

1/6 + 1/3 等于多少？那是 1/6 + 2/6 = 3/6 = 1/2。Fraction 类的 add 方法为我们进行此计算。





在指定操作后，我们需要确定必须在 Fraction 对象中存储什么数据。因为有理数由两个整数组成，我们需要两个实例变量来存储这些值：

```python
self.__numerator = 0
self.__denominator = 1
```

绝不应将有理数转换为浮点值，否则将失去使用有理数所获得的精度。所有操作都可以使用分子和分母的整数值来执行。

等于 0 的有理数可以用许多不同的分数表示——具体来说，任何分子为零且分母为非零的有理数。为了简化我们 Fraction 类中的某些操作，对于零值，我们将分子设置为 0，分母设置为 1。

负有理数和正有理数各有两种形式可用于指定相应的值。正值可以表示为 1/2 或 –1/2，负值可以表示为 –2/5 或 2/–5。在执行算术运算或逻辑比较两个有理数时，如果我们有一种统一的方式来表示负值，将会容易得多。为简单起见，我们选择仅在有理数为负时将分子设置为负值，而当有理数为正时，分子和分母都将为正整数。

最后，有理数可以写成多种不同的形式。例如，1/4 可以写成 1/4、2/8、16/64 或 123/492。在逻辑比较两个有理数或生成有理数的字符串表示时，如果数字以约分形式存储，执行操作将容易得多。

## 9.11.2 构造函数

要实现 Fraction 类，我们将从构造函数开始。因为 Fraction 对象是不可变的，它们的值必须在创建时设置。这需要为分子和分母都提供参数变量。

```python
def __init__(self, numerator, denominator):
```

我们假设类的用户会向构造函数传递整数参数。但如果他们为分母传递 0 怎么办？请记住，有理数不能有零分母。为防止这种情况发生，我们可以检查该值，并在必要时引发 ZeroDivisionError。

在验证分母不为零后，我们需要检查有理数是否为零或负数。如果有理数为零，则必须将分子设置为 0，分母设置为 1 来存储。

负有理数将存储为分子为负整数的形式。对于非零有理数，必须以最小形式存储。要约分有理数，我们必须找到分子和分母的最大公约数。

要计算最大公约数，我们使用欧几里得在公元前 300 年左右发表的算法。给定两个大于零的正整数 a 和 b，计算较大数除以较小数的余数，然后使用较小数和余数重复此计算，直到其中一个数为 0。此时，另一个数即为 a 和 b 的最大公约数。

以下是构造函数的实现：

```python
class Fraction :
    # Constructs a rational number initialized to zero or a user specified value.
    # @param numerator the numerator of the fraction (default is 0)
    # @param denominator the denominator of the fraction (cannot be 0)
    #
    def __init__ (self, numerator = 0, denominator = 1) :
        # The denominator cannot be zero.
        if denominator == 0 :
            raise ZeroDivisionError("Denominator cannot be zero.")

        # If the rational number is zero, set the denominator to 1.
        if numerator == 0 :
            self.__numerator = 0
            self.__denominator = 1

        # Otherwise, store the rational number in reduced form.
        else :
            # Determine the sign.
            if (numerator < 0 and denominator > 0) or \
               (numerator > 0 and denominator < 0) :
                sign = -1
            else :
                sign = 1

            # Reduce to smallest form.
            a = abs(numerator)
            b = abs(denominator)
            while a % b != 0 :
                tempA = a
                tempB = b
                a = tempB
                b = tempA % tempB

            self.__numerator = abs(numerator) // b * sign
            self.__denominator = abs(denominator) // b
```

为了说明我们 Fraction 类的用法，我们使用各种分子和分母创建多个对象：

```python
frac1 = Fraction(1, 8)    # Stored as 1/8
frac2 = Fraction(-2, -4)  # Stored as 1/2
frac3 = Fraction(2, -4)   # Stored as -1/2
frac4 = Fraction(3, -7)   # Stored as -3/7
frac5 = Fraction(0, 15)   # Stored as 0/1
frac6 = Fraction(8, 0)    # Error! exception is raised.
```

## 9.11.3 特殊方法

> 要在对象上使用标准运算符，请定义相应的特殊方法。

在 Python 中，我们可以定义并实现方法，当标准 Python 运算符（+、-、*、/、<）应用于类的实例时，这些方法会被自动调用。这比按名称调用方法能更自然地使用对象。例如，要测试两个分数是否相等，我们可以实现一个名为 `isEqual` 的方法，并按如下方式使用：

```python
if frac1.isEqual(frac2) :
    print("The fractions are equal.")
```

当然，我们更希望使用 == 运算符。这是通过定义特殊方法 `__eq__` 来实现的：

```python
def __eq__(self, rhsValue) :
    return (self.numerator == rhsValue.numerator and
            self.denominator == rhsValue.denominator)
```

当我们使用 == 运算符比较两个 Fraction 对象时，该方法会被自动调用：

```python
if frac1 == frac2 : # Calls frac1.__eq__(frac2)
    print("The fractions are equal.")
```

当将类的实例传递给内置函数时，会调用某些特殊方法。例如，假设你尝试使用 float 函数将 Fraction 对象转换为浮点数：

```python
x = float(frac1)
```

| 表达式 | 方法名 | 返回值 | 描述 |
|---|---|---|---|
| x + y | __add__(self, y) | 对象 | 加法 |
| x - y | __sub__(self, y) | 对象 | 减法 |
| x * y | __mul__(self, y) | 对象 | 乘法 |
| x / y | __truediv__(self, y) | 对象 | 真除法 |
| x // y | __floordiv__(self, y) | 对象 | 地板除法 |
| x % y | __mod__(self, y) | 对象 | 取模 |
| x ** y | __pow__(self, y) | 对象 | 幂运算 |
| x == y | __eq__(self, y) | 布尔值 | 相等 |
| x != y | __ne__(self, y) | 布尔值 | 不相等 |
| x < y | __lt__(self, y) | 布尔值 | 小于 |
| x <= y | __le__(self, y) | 布尔值 | 小于或等于 |
| x > y | __gt__(self, y) | 布尔值 | 大于 |
| x >= y | __ge__(self, y) | 布尔值 | 大于或等于 |
| -x | __neg__(self) | 对象 | 一元负号 |
| abs(x) | __abs__(self) | 对象 | 绝对值 |
| float(x) | __float__(self) | 浮点数 | 转换为浮点值 |
| int(x) | __int__(self) | 整数 | 转换为整数值 |
| str(x)<br>print(x) | __repr__(self) | 字符串 | 转换为可读字符串 |
| x = ClassName() | __init__(self) | 对象 | 构造函数 |

然后会调用 `__float__` 特殊方法。该方法的定义如下：

```python
def __float__(self) :
    return self.__numerator / self.__denominator
```

定义特殊的 `__repr__` 方法以创建对象的字符串表示。

同样，当对象被打印或以其他方式转换为字符串时，Python 会自动在对象上调用特殊方法 `__repr__`。该方法应构建并返回对象值的有意义的字符串表示。对于 Fraction 类，我们可以让该方法返回包含以 ’#/#’ 形式表示的有理数的字符串。

```python
def __repr__(self) :
    return str(self.__numerator) + "/" + str(self.__denominator)
```

可以为 Python 的任何运算符定义特殊方法（参见表 1）。特殊方法的名称以两个下划线开头和结尾。你不应直接调用特殊方法，而应使用相应的运算符或函数，让 Python 为你调用该方法。

为你创建的每个类定义运算符可能很诱人，但只有当运算符具有有意义的目的时才应该这样做。对于 Fraction 类，为算术运算 +、-、*、/、** 以及逻辑运算 ==、!=、<、>、<=、>= 定义特殊方法是合理的。在接下来的章节中，我们将实现其中一些，并将其余部分作为练习留给读者。

## 9.11.4 算术运算

对 Fraction 对象执行的所有算术运算都应在新的 Fraction 对象中返回结果。例如，当执行语句

```python
newFrac = frac1 + frac2
```

时，应将 frac1 加到 frac2，并将结果作为新的 Fraction 对象返回，该对象赋值给 newFrac 变量。

让我们从加法开始，这需要我们实现 `__add__` 特殊方法：

```python
def __add__(self, rhsValue) :
```

根据初等算术知识，两个分数相加必须具有公共分母。如果它们没有公共分母，我们仍可以使用公式将它们相加

![](img/750b92790cdabe8df976962ba8bc905d_509_0.png)

在 Python 代码中，分子和分母是使用 self 和 rhsValue 引用的两个对象的实例变量计算的：

```python
num = self.__numerator * rhsValue.__denominator +
    self.__denominator * rhsValue.__numerator
den = self.__denominator * rhsValue.__denominator
```

计算分子和分母后，必须从这些值创建并返回一个新的 Fraction 对象

```python
return Fraction(num, den)
```

我们不必担心将加法得到的有理数转换为约分形式，因为在创建新对象时，构造函数会处理此事。





下面给出了完整的加法方法

```python
## Adds a fraction to this fraction.
## @param rhsValue the right-hand side fraction
## @return A new Fraction object resulting from the addition
##
def __add__(self, rhsValue):
    num = (self._numerator * rhsValue._denominator +
           self._denominator * rhsValue._numerator)
    den = self._denominator * rhsValue._denominator
    return Fraction(num, den)
```

两个有理数的减法与加法非常相似：

```python
## Subtracts a fraction from this fraction.
## @param rhsValue the right-hand side fraction
## @return A new Fraction object resulting from the subtraction
##
def __sub__(self, rhsValue):
    num = (self._numerator * rhsValue._denominator -
           self._denominator * rhsValue._numerator)
    den = self._denominator * rhsValue._denominator
    return Fraction(num, den)
```

其余算术运算的实现留作练习。

## 9.11.5 逻辑运算

在 Python 中，如果类实现了比较运算符（==, !=, <, >, <=, >=），则可以对两个对象进行逻辑比较。我们之前已经看到了 __eq__ 方法的实现，用于测试两个有理数是否相等。

接下来，让我们确定哪个有理数更小。请注意，当 d : a < b : c 时，a / b < c / d。（两边同时乘以 b : d。）

基于这一观察，小于运算由 __lt__ 方法实现，如下所示：

```python
## Determines if this fraction is less than another fraction.
## @param rhsValue the right-hand side fraction
## @return True if this fraction is less than the other
##
def __lt__(self, rhsValue):
    return (self._numerator * rhsValue._denominator <
            self._denominator * rhsValue._numerator)
```

基于这两个关系，你可以定义其余四个，因为

- 当 y < x 时，x > y
- 当 x 不小于 y 时，x >= y
- 当 y 不小于 x 时，x <= y
- 当 x 不等于 y 时，x != y

Fraction 类的实现如下所示。

ch09/fraction.py

```python
1 ##
2 # This module defines the Fraction class.
3 #
## Defines an immutable rational number with common arithmetic operations.

class Fraction:
    ## Constructs a rational number initialized to zero or a user specified value.
    # @param numerator the numerator of the fraction (default is 0)
    # @param denominator the denominator of the fraction (cannot be 0)
    #
    def __init__(self, numerator=0, denominator=1):
        # The denominator cannot be zero.
        if denominator == 0:
            raise ZeroDivisionError("Denominator cannot be zero.")

        # If the rational number is zero, set the denominator to 1.
        if numerator == 0:
            self._numerator = 0
            self._denominator = 1

        # Otherwise, store the rational number in reduced form.
        else:
            # Determine the sign.
            if (numerator < 0 and denominator > 0) or \
               (numerator > 0 and denominator < 0):
                sign = -1
            else:
                sign = 1

            # Reduce to smallest form.
            a = abs(numerator)
            b = abs(denominator)
            while a % b != 0:
                temp = a
                a = b
                b = temp % b

            self._numerator = abs(numerator) // b * sign
            self._denominator = abs(denominator) // b

    # Adds a fraction to this fraction.
    # @param rhsValue the right-hand side fraction
    # @return a new Fraction object resulting from the addition
    def __add__(self, rhsValue):
        num = (self._numerator * rhsValue._denominator +
               self._denominator * rhsValue._numerator)
        den = self._denominator * rhsValue._denominator
        return Fraction(num, den)

    # Subtracts a fraction from this fraction.
    # @param rhsValue the right-hand side fraction
    # @return a new Fraction object resulting from the subtraction
    def __sub__(self, rhsValue):
        num = (self._numerator * rhsValue._denominator -
               self._denominator * rhsValue._numerator)
        den = self._denominator * rhsValue._denominator
        return Fraction(num, den)
```

```python
## Determines if this fraction is equal to another fraction.
# @param rhsValue the right-hand side fraction
# @return True if the fractions are equal
def __eq__(self, rhsValue):
    return (self._numerator == rhsValue._numerator and
            self._denominator == rhsValue._denominator)
```

```python
## Determines if this fraction is less than another fraction.
# @param rhsValue the right-hand side fraction
# @return True if this fraction is less than the other
def __lt__(self, rhsValue):
    return (self._numerator * rhsValue._denominator <
            self._denominator * rhsValue._numerator)
```

```python
## Determines if this fraction is not equal to another fraction.
# @param rhsValue the right-hand side fraction
# @return True if the fractions are not equal
def __ne__(self, rhsValue):
    return not self == rhsValue
```

```python
## Determines if this fraction is less than or equal to another fraction.
# @param rhsValue the right-hand side fraction
# @return True if this fraction is less than or equal to the other
def __le__(self, rhsValue):
    return not rhsValue < self
```

```python
## Determines if this fraction is greater than another fraction.
# @param rhsValue the right-hand side fraction
# @return True if this fraction is greater than the other
def __gt__(self, rhsValue):
    return rhsValue < self
```

```python
## Determines if this fraction is greater than or equal to another fraction.
# @param rhsValue the right-hand side fraction
# @return True if this fraction is greater than or equal to the other
def __ge__(self, rhsValue):
    return not self < rhsValue
```

```python
## Converts a fraction to a floating-point number.
# @return the floating-point value of this fraction
def __float__(self):
    return self._numerator / self._denominator
```

```python
## Gets a string representation of the fraction.
# @return a string in the format #/ #
def __repr__(self):
    return str(self._numerator) + "/" + str(self._denominator)
```

44. 给出向 Fraction 类添加绝对值运算符所需的方法头。

- 45. 定义并实现前一章中定义的 Counter 类的字符串转换特殊方法。
- 46. 修改 Fraction 类的构造函数，以允许创建默认值为一的分数。
- 47. 假设我们向 Fraction 类添加了 setNumerator(value) 和 setDenominator(value) 方法。这会改变 Fraction 对象的可变性吗？请解释你的答案。
- 48. 如果我们添加了自检 47 中的方法，这对分子和/或分母值的正确性有什么影响？

**练习** 现在你可以尝试本章末尾的练习：P9.16, P9.17, P9.18。

## 对象类型和实例

![](img/750b92790cdabe8df976962ba8bc905d_513_0.png)

在定义函数或方法时，我们一直假设用户会提供正确数据类型的参数。为确保这一点，Python 提供了内置的 isinstance 函数，可用于检查变量引用的对象类型。例如，第 9.11 节中 Fraction 类的构造函数需要两个整数。我们可以使用 isinstance 函数检查类型，并在必要时引发异常。

```python
class Fraction:
    def __init__(self, numerator, denominator):
        if (not isinstance(numerator, int) or
            not isinstance(denominator, int)):
            raise TypeError("The numerator and denominator must be integers.")
```

如果第一个参数（numerator）引用的对象是第二个参数（int）所指示数据类型的实例，则 isinstance 函数返回 True。如果对象是不同类型，则函数返回 False。用作第二个参数的数据类型可以是任何内置类型（int, float, str, list, dict, set）或用户定义类的名称。

isinstance 函数还可以在函数或方法中使用，以便根据作为参数传递的数据类型采取不同的操作。例如，在以下代码中，我们想要将一个整数添加到一个有理数：

```python
frac = Fraction(2, 3)
newFrac = frac + 5
```

使用运算符时，Python 会为左侧对象调用与该运算符关联的特殊方法。在此示例中，__add__ 方法将在 frac 引用的 Fraction 对象上被调用。运算符右侧的值或对象作为参数传递。我们对 __add__ 方法的实现假设右侧参数也将是一个 Fraction 对象。为了允许将整数添加到有理数，我们可以使用 isinstance 函数检查参数的类型，并根据类型采取相应的操作：

```python
class Fraction:
    def __add__(self, rhsValue):
        if isinstance(rhsValue, int):
            rhsFrac = Fraction(rhsValue, 1)
        elif isinstance(rhsValue, Fraction):
            rhsFrac = rhsValue
```





## 工作示例 9.2 骰子类

在工作示例 5.3 中，我们开发了一个模拟掷五颗骰子的图形程序。在该程序中，我们采用了自顶向下的设计，并将每个任务划分为独立的函数。但程序中的一部分非常适合作为类来实现。

**问题描述** 定义并实现一个类来模拟六面骰子，该骰子可以掷出并在画布上绘制。然后可以在其他需要掷骰子或绘制骰子的程序中使用此类。

![](img/750b92790cdabe8df976962ba8bc905d_514_0.png)

## 类设计

普通骰子是一个六面体对象，每个面（或侧面）包含一到六个点。点数表示面值。掷骰子时，六个面中的一个会朝上。这就是掷出后骰子的值。

我们希望设计一个类来模拟六面骰子，掷出时可以在画布上显示顶面的图形表示。要像在工作示例 5.3 中开发的 `roll1dice` 程序中那样使用 `Die` 的实例，该类必须定义以下操作：

- 创建一个由用户提供位置和大小的骰子。
- 访问骰子的位置和大小。
- 掷骰子。
- 访问骰子顶部显示的面值。
- 设置绘制骰子所用的颜色。
- 在画布上绘制骰子。

在指定操作后，我们需要确定 `Die` 对象中必须存储什么数据。在画布上绘制骰子需要骰子左上角的 x 和 y 坐标以及骰子的大小。在之前的程序中，绘制骰子需要三种颜色：面的填充颜色和轮廓颜色以及点的颜色。掷骰子时，顶面将具有六个值中的一个。此值必须作为实例变量存储。总共，我们需要七个实例变量：`_x`、`_y`、`_size`、`_fillColor`、`_outlineColor`、`_dotColor`、`_topValue`。

![](img/750b92790cdabe8df976962ba8bc905d_514_1.png)

## 类实现

要开始实现 `Die` 类，我们从构造函数开始。为了尽可能可移植，我们允许用户指定骰子的大小以及绘制骰子左上角的坐标。我们指定默认大小为 60 像素，以匹配之前程序中使用的大小。默认情况下，骰子将以白色面、黑色框架和黑色点绘制。

```
## A simulated 6-sided die that can be rolled and drawn on a canvas.
#
class Die :
    # Constructs the die.
    # @param x the upper-left x-coordinate of the die
    # @param y the upper-left y-coordinate of the die
    # @param size the size of the die
    #
    def __init__(self, x, y, size = 60) :
        self._x = x
        self._y = y
        self._size = size
        self._value = 1
        self._fillColor = "white"
        self._outlineColor = "black"
        self._dotColor = "black"
```

为 Die 类指定的几个基本操作将是访问器方法。这些方法只是返回实例变量的值：

```
## Get the face value of the die.
# @return the face value
def getValue(self) :
    return self._value

## Get the upper-left x-coordinate of the die.
# @return the x-coordinate
def getX(self) :
    return self._x

## Get the upper-left y-coordinate of the die.
# @return the y-coordinate
def getY(self) :
    return self._y

## Get the size of the die.
# @return the die size
def getSize(self) :
    return self._size
```

创建 Die 对象时，其默认颜色由构造函数设置。但我们希望用户能够更改绘制骰子所用的颜色，因此我们创建了两个修改器方法：

```
## Set the fill and outline colors of the die face.
# @param fill the fill color
# @param outline the outline color
def setFaceColor(self, fill, outline) :
    self._fillColor = fill
    self._outlineColor = outline

## Set the color used to draw the dots on the die face.
# @param color the dot color
#
def setDotColor(self, color) :
    self._dotColor = color
```

要模拟掷骰子，我们再次使用随机数生成器生成 1 到 6 之间的数字，并将其分配给 `_value` 实例变量：

```
# Simulates the rolling of the die using the random number generator.
def roll(self) :
    self._value = randint(1, 6)
```

最后，在画布上绘制骰子面与工作示例 5.3 中使用的方法相同。唯一的区别是，用于指定位置、大小和颜色的参数可以从实例变量中提取：

![](img/750b92790cdabe8df976962ba8bc905d_516_0.png)

```
# Draws the die on the canvas.
# @param canvas the graphical canvas on which to draw the die
def draw(self, canvas) :
    # The size of the dot and positioning will be based on the size of the die.
    dotSize = self._size // 5
    offset1 = dotSize // 2
    offset2 = dotSize // 2 * 4
    offset3 = dotSize // 2 * 7

    # Draw the rectangle for the die.
    canvas.setFill(self._fillColor)
    canvas.setOutline(self._outlineColor)
    canvas.setLineWidth(2)
    canvas.drawRect(self._x, self._y, self._size, self._size)

    # Set the color used for the dots.
    canvas.setColor(self._dotColor)
    canvas.setLineWidth(1)

    # Draw the center dot or middle row of dots, if needed.
    if self._value == 1 or self._value == 3 or self._value == 5 :
        canvas.drawOval(self._x + offset2, self._y + offset2, dotSize, dotSize)
    elif self._value == 6 :
        canvas.drawOval(self._x + offset1, self._y + offset2, dotSize, dotSize)
        canvas.drawOval(self._x + offset3, self._y + offset2, dotSize, dotSize)

    # Draw the upper-left and lower-right dots, if needed.
    if self._value > 2 :
        canvas.drawOval(self._x + offset1, self._y + offset1, dotSize, dotSize)
        canvas.drawOval(self._x + offset3, self._y + offset3, dotSize, dotSize)

    # Draw the lower-left and upper-right dots, if needed.
    if self._value > 4 :
        canvas.drawOval(self._x + offset1, self._y + offset3, dotSize, dotSize)
        canvas.drawOval(self._x + offset3, self._y + offset1, dotSize, dotSize)
```

有关 Die 类的完整实现，请参阅配套代码中的 ch09/die.py 模块以及使用该类模拟掷五颗骰子的 ch09/roll1die.py 程序。

## 计算机与社会 9.2 开源与自由软件

![](img/750b92790cdabe8df976962ba8bc905d_517_0.png)

大多数生产软件的公司都将源代码视为商业秘密。毕竟，如果客户或竞争对手可以访问源代码，他们可以研究它并创建类似程序而无需向原始供应商付款。出于同样的原因，软件供应商不允许保密源代码。如果一家公司倒闭或决定停止对计算机程序的支持，其用户将陷入困境。他们无法修复错误或将程序调整到新的操作系统。如今，一些软件包作为“开源”或“自由软件”分发，这意味着“自由”一词不指价格，而是指检查和修改源代码的自由。理查德·斯托尔曼是一位著名的计算机科学家，也是麦克阿瑟“天才”奖获得者，他开创了自由软件的概念。他是 Emacs 文本编辑器的发明者，也是 GNU 项目的原始作者，该项目旨在创建一个完全免费的 UNIX 兼容操作系统版本。GNU 项目的所有程序都根据通用公共许可证（GPL）授权。GPL 允许你随意制作任意数量的副本，对源代码进行任何修改，并重新分发原始程序和修改后的程序，可以免费收取，也可以按你希望的任何金额收费。作为回报，你必须同意你的修改也受 GPL 约束。你必须提供你分发的任何更改的源代码，任何其他人都可以在相同条件下分发它们。GPL 和类似的开源许可证，例如 GNU 较通用公共许可证，鼓励用户享受使用和修改软件的自由，作为回报，他们有义务分享所做的任何改进。许多程序，例如 Linux 操作系统和 GNU C++ 编译器，都根据 GPL 分发。

一些商业软件供应商将 GPL 攻击为“病毒式”并威胁商业软件领域。其他公司采取更微妙的策略，生产专有开源软件的同时也为开源项目做出贡献。

坦率地说，开源并非万能药，商业软件领域有很大的发展空间。开源软件往往缺乏商业软件的精致度，因为许多程序员是志愿者，他们有兴趣解决自己的问题，而不是制作易于他人使用的产品。有些产品类别根本没有开源软件，因为当商业收益前景渺茫时，开发工作缺乏吸引力。开源软件在程序员感兴趣的领域最为成功，例如 Linux 操作系统、Web 服务器和编程工具。

从积极的一面来看，开源软件社区可以非常具有竞争力和创造力。常见的情况是，几个竞争项目相互借鉴想法，都迅速变得更加强大。有许多程序员参与，都在阅读源代码，这通常意味着错误会被迅速修复。埃里克·雷蒙德在其著名文章《大教堂与集市》中描述了开源开发（http://catb.org/~esr/writings/cathedral-bazaar/）。埃里克·雷蒙德是自由软件英雄。他写道：“只要有足够多的眼睛，所有错误都是浅显的”。

![](img/750b92790cdabe8df976962ba8bc905d_517_1.png)

理查德·斯托尔曼，自由软件运动的先驱。

## 章节总结

### 理解类、对象和封装的概念。

![](img/750b92790cdabe8df976962ba8bc905d_517_2.png)

- 类描述了一组具有相同行为的对象。
- 每个类都有一个公共接口：一组可用于操作类对象的方法。
- 封装是提供公共接口并隐藏实现细节的行为。
- 封装允许在不影响类用户的情况下更改实现。

![](img/750b92790cdabe8df976962ba8bc905d_517_3.png)





## 理解简单类的实例变量和方法实现。

- 对象的实例变量存储执行其方法所需的数据。
- 类的每个对象都有自己的一组实例变量。
- 方法可以访问其作用对象的实例变量。

![](img/750b92790cdabe8df976962ba8bc905d_518_0.png)

## 编写描述类公共接口的方法头。

![](img/750b92790cdabe8df976962ba8bc905d_518_1.png)

- 可以使用方法头和方法注释来指定类的公共接口。
- 修改器方法会更改其操作的对象。
- 访问器方法不会更改其操作的对象。

## 为类选择合适的数据表示。

![](img/750b92790cdabe8df976962ba8bc905d_518_2.png)

- 对于每个访问器方法，对象必须存储结果或计算结果所需的数据。
- 通常，表示对象数据的方法不止一种，你必须做出选择。
- 确保你的数据表示支持任意顺序的方法调用。

## 设计和实现构造函数。

![](img/750b92790cdabe8df976962ba8bc905d_518_3.png)

- 构造函数初始化对象的实例变量。
- 创建对象时会自动调用构造函数。
- 构造函数使用特殊方法名 __init__ 定义。
- 构造函数可以使用默认参数来提供创建对象的不同方式。

## 为类提供实例方法的实现。

![](img/750b92790cdabe8df976962ba8bc905d_518_4.png)

- 应用方法的对象会自动传递给方法的 self 参数变量。
- 在方法中，通过 self 参数变量访问实例变量。
- 类变量属于类，而不属于类的任何实例。

## 编写验证类是否正确工作的测试。

- 单元测试验证类在完整程序之外独立运行时是否正确。
- 测试类时，使用交互式测试环境，或编写测试器类来执行测试指令。
- 预先确定预期结果是测试的重要组成部分。

![](img/750b92790cdabe8df976962ba8bc905d_518_5.png)

## 使用对象跟踪技术可视化对象行为。

- 在卡片正面写上方法，在背面写上实例变量。
- 调用修改器方法时更新实例变量的值。

## 使用模式设计类的数据表示。

- 用于总计的实例变量会在增加或减少总金额的方法中更新。
- 用于计数事件的计数器会在对应事件的方法中递增。
- 对象可以在列表中收集其他对象。
- 对象属性可以通过 getter 方法访问，并通过 setter 方法更改。
- 如果你的对象可能具有多种影响行为的状态之一，请为当前状态提供一个实例变量。
- 要建模移动对象，需要存储并更新其位置。

![](img/750b92790cdabe8df976962ba8bc905d_519_0.png)

## 描述对象引用的行为。

- 对象引用指定对象的位置。
- 多个对象变量可以包含对同一对象的引用。
- 使用 is 和 is not 运算符来测试两个变量是否为别名。
- None 引用不指向任何对象。

## 定义特殊方法以允许类用户对对象使用运算符。

- 要使用标准运算符与对象，请定义相应的特殊方法。
- 定义特殊 __repr__ 方法以创建对象的字符串表示。

![](img/750b92790cdabe8df976962ba8bc905d_519_2.png)

## 复习问题

- R9.1 什么是封装？它有什么用？

- R9.2 执行以下语句后，reg1.getCount()、reg1.getTotal()、reg2.getCount() 和 reg2.getTotal() 的调用返回什么值？

```
reg1 = CashRegister()
reg1.addItem(3.25)
reg1.addItem(1.95)
reg2 = CashRegister()
reg2.addItem(3.25)
reg2.clear()
```

- R9.3 考虑第 463 页 How To 9.1 中的 Menu 类。执行以下调用时会显示什么？

```
simpleMenu = Menu()
simpleMenu.addOption("Ok")
simpleMenu.addOption("Cancel")
response = simpleMenu.getInput()
```

- R9.4 类的公共接口是什么？它与类的实现有何不同？

- R9.5 考虑第 9.8 节中跟踪销售税的收银机的数据表示。不要跟踪应税总额，而是跟踪总销售税。使用此更改重新演练。

- R9.6 假设 CashRegister 需要支持 undo() 方法来撤销前一项的添加。这使收银员能够快速撤销错误。应该向 CashRegister 类添加哪些实例变量来支持此修改？

- R9.7 什么是修改器方法？什么是访问器方法？

- R9.8 什么是构造函数？

- R9.9 一个类可以有多少个构造函数？可以没有构造函数的类吗？

- R9.10 使用第 9.8 节中描述的对象跟踪技术，跟踪第 9.7 节末尾的程序。

- R9.11 使用第 9.8 节中描述的对象跟踪技术，跟踪示例 9.1 中的程序。

- R9.12 设计示例 9.1 中 BankAccount 类的修改版本：每月前五笔交易免费，每多一笔交易收取 1 美元费用。提供一个在月末扣除费用的方法。你需要哪些额外的实例变量？使用第 9.8 节中描述的对象跟踪技术，跟踪一个场景，以显示两个月内费用是如何计算的。

- R9.13 实例变量应通过将下划线作为名称的第一个字符来“隐藏”，但它们根本隐藏得并不好。在 Python 中，当你尝试从类方法以外的位置访问类的实例变量时会发生什么？

- R9.14 可以使用 getCount 访问器方法读取 CashRegister 类的 _itemCount 实例变量。是否应该有一个 setCount 修改器方法来更改它？解释原因。

- R9.15 什么是 self 引用？为什么要使用它？

- R9.16 数字零、None 引用、值 False 和空字符串之间有什么区别？

## 编程练习

- P9.1 我们想在 9.2 节的计数器中添加一个按钮，允许操作员撤销意外的按钮单击。提供一个 def undo(self) 方法来模拟此类按钮。作为额外的预防措施，确保操作员单击撤销按钮的次数不超过单击计数按钮的次数。

- **P9.2** 模拟一个可用于限制进入人数的计数器。首先，通过调用 `def setLimit(self, maximum)` 设置限制。如果单击计数按钮的次数超过限制，则通过打印消息 "Limit exceeded" 来模拟警报。

- **P9.3** 重新实现 Menu 类，使其将所有菜单项存储在一个长字符串中。提示：为选项数量保留一个单独的计数器。添加新选项时，附加选项计数、选项和换行符。

- **P9.4** 实现 Address 类。地址包含门牌号、街道、可选的公寓号、城市、州和邮政编码。定义构造函数，使对象可以以两种方式之一创建：带公寓号或不带公寓号。提供一个 print 方法，将街道打印在一行，将城市、州和邮政编码打印在下一行。提供一个 `def comesBefore(self, other)` 方法，用于测试按邮政编码比较时此地址是否排在另一个地址之前。

- **P9.5** 实现 SodaCan 类，包含 `getSurfaceArea()` 和 `getVolume()` 方法。在构造函数中提供罐子的高度和半径。

![](img/750b92790cdabe8df976962ba8bc905d_521_0.png)

- **P9.6** 实现 Car 类，具有以下属性。汽车具有特定的燃油效率（以英里/加仑为单位）和油箱中的一定燃油量。效率在构造函数中指定，初始燃油量为 0。提供一个 drive 方法来模拟驾驶汽车行驶一定距离，降低油箱中的燃油量，并提供 getGasLevel 方法以返回当前燃油量，以及 addGas 方法以加油。示例用法：

```
myHybrid = Car(50) # 50 miles per gallon
myHybrid.addGas(20) # Tank 20 gallons
myHybrid.drive(100) # Drive 100 miles
print(myHybrid.getGasLevel()) # Print fuel remaining
```

- **P9.7** 实现 Student 类。就本练习而言，学生有姓名和总测验分数。提供适当的构造函数和方法 getName()、addQuiz(score)、getTotalScore() 和 getAverageScore()。要计算后者，还需要存储学生参加的测验次数。

- **P9.8** 修改练习 P9.7 中的 Student 类以计算绩点平均分。需要添加成绩和获取当前 GPA 的方法。将成绩指定为 Grade 类的元素。提供一个从字符串构造成绩的构造函数，例如 "B+"。你还需要一个将成绩转换为数值的方法（例如，"B+" 变为 3.3）。

- **P9.9** 实现 ComboLock 类，其工作方式类似于健身房储物柜上的组合锁，如图所示。锁由一个组合构造——三个 0 到 39 之间的数字。reset 方法将拨盘重置为指向 0。turnLeft 和 turnRight 方法将拨盘向左或向右转动给定的刻度数。open 方法尝试打开锁。如果用户先向右转到组合中的第一个数字，然后向左转到第二个数字，最后再向右转到第三个数字，则锁打开。

![](img/750b92790cdabe8df976962ba8bc905d_521_1.png)

```
class ComboLock:
    def __init__(self, secret1, secret2, secret3):
```




```
def reset(self):
...
def turnLeft(self, ticks):
...
def turnRight(self, ticks):
...
def open(self):
...
```

## P9.10 实现一个可用于简单选举的 VotingMachine 类。提供方法来清除机器状态、为民主党投票、为共和党投票，以及获取两个政党的票数。

## P9.11 提供一个用于编写简单信件的类。在构造函数中，提供发件人和收件人的姓名：

```
def __init__(self, letterFrom, letterTo):
```

提供一个 addLine(self, line) 方法，用于向信件正文添加一行文本。提供一个 getText(self) 方法，返回信件的完整文本。文本格式如下：

```
Dear recipient name:
blank line
first line of the body
second line of the body
...
last line of the body
blank line
blank line
Sincerely,
blank line
sender name
```

还需提供一个驱动程序，打印以下信件。

```
Dear John:

I am sorry we must part.
I wish you all the best.

Sincerely,

Mary
```

构建一个 Letter 类的对象，并调用 addLine 两次。

## P9.12 编写一个 Bug 类，模拟沿水平线移动的虫子。虫子向右或向左移动。最初，虫子向右移动，但它可以转向以改变方向。每次移动时，其位置沿当前方向改变一个单位。提供构造函数 def __init__(self, initialPosition)：以及方法

- def turn(self)
- def move(self)
- def getPosition(self)

### 示例用法：

```
bugsy = Bug(10)
bugsy.move() # Now the position is 11
bugsy.turn()
bugsy.move() # Now the position is 10
```

你的驱动程序应构建一只虫子，让它移动和转向几次，并打印实际位置和预期位置。

## P9.13 实现 Moth 类，模拟沿直线飞行的飞蛾。飞蛾有一个位置，即距固定原点的距离。当飞蛾朝向一点光源移动时，其新位置是其旧位置与光源位置之间的中点。提供构造函数

```
def __init__(self, initialPosition):
```

以及方法

- def moveToLight(self, lightPosition)
- def getPosition(self)

你的驱动程序应构建一只飞蛾，将其朝向几个光源移动，并检查飞蛾的位置是否符合预期。

## P9.14 编写函数

- def sphereVolume(r)
- def sphereSurface(r)
- def cylinderVolume(r, h)
- def cylinderSurface(r, h)
- def coneVolume(r, h)
- def coneSurface(r, h)

用于计算半径为 r 的球体的体积和表面积、底面半径为 r 且高为 h 的圆柱的体积和表面积，以及底面半径为 r 且高为 h 的圆锥的体积和表面积。将它们放入 geometry 模块中。然后编写一个程序，提示用户输入 r 和 h 的值，调用这六个函数，并打印结果。

## P9.15 通过实现 Sphere、Cylinder 和 Cone 类来解决练习 P9.14。哪种方法更面向对象？

## P9.16 为第 9.11 节中的 Fraction 类实现乘法和除法。

## P9.17 为第 9.11 节中的 Fraction 类添加一元减运算符。重新实现二元减运算符，使其调用 self + (-rhsValue)。

## P9.18 在第 9.11 节的 Fraction 类中，重新实现 __eq__ 方法，利用这样一个事实：如果两个数都不小于另一个，则它们相等。

## Business P9.19 重新实现 CashRegister 类，使其在列表中跟踪每个添加商品的价格。删除 _itemCount 和 _totalPrice 实例变量。重新实现 clear、addItem、getTotal 和 getCount 方法。添加一个 displayAll 方法，显示当前销售中所有商品的价格。

## Business P9.20 重新实现 CashRegister 类，使其将总价格作为整数跟踪：即价格的总分。例如，不存储 17.29，而是存储整数 1729。这种实现常被使用，因为它可以避免舍入误差的累积。不要更改类的公共接口。

## Business P9.21

店铺打烊后，店经理想了解当天的营业情况。修改 CashRegister 类以启用此功能。提供 getSalesTotal 和 getSalesCount 方法，以获取所有销售的总金额和销售笔数。提供一个 resetSales 方法，重置任何计数器和总计，以便第二天的销售从零开始。

## Business P9.22

实现一个 Portfolio 类。该类包含两个 BankAccount 类型的对象，分别是 checking 和 savings，该 BankAccount 类是在工作示例 9.1 中开发的（代码文件中的 ch09/bankaccount.py）。实现四个方法：

- def deposit(self, amount, account)
- def withdraw(self, amount, account)
- def transfer(self, amount, account)
- def getBalance(self, account)

这里 account 字符串为 "s" 或 "c"。对于存款或取款，它指示受影响的账户。对于转账，它指示取款的账户；资金会自动转入另一个账户。

## Business P9.23

设计并实现一个 Country 类，用于存储国家名称、人口和面积。然后编写一个程序，读取一组国家并打印

- 面积最大的国家。
- 人口最多的国家。
- 人口密度最大的国家（每平方千米或每平方英里的人口数）。

## Business P9.24

设计一个 Message 类，用于模拟电子邮件。一条邮件包含收件人、发件人和邮件正文。支持以下方法：

- 一个接受发件人和收件人的构造函数
- 一个 append 方法，用于向邮件正文追加一行文本
- 一个 toString 方法，将邮件转换为一个长字符串，如："From: Harry Morgan\nTo: Rudolf Reindeer\n . . ."

编写一个使用此类来创建邮件并打印它的程序。

## Business P9.25

设计一个 Mailbox 类，用于存储电子邮件，使用练习 P9.24 中的 Message 类。实现以下方法：

- def addMessage(self, message)
- def getMessage(self, index)
- def removeMessage(self, index)

## Business P9.26

设计一个 Customer 类，用于处理客户忠诚度营销活动。累计购物达到 $100 后，客户在下次购物时可获得 $10 的折扣。提供方法

- def makePurchase(self, amount)
- def discountReached(self)

提供一个测试程序，并测试以下场景：客户已获得折扣，然后购物金额超过 $90 但少于 $100。这不应导致第二次折扣。然后再添加一笔购物，使其获得第二次折扣。

## Business P9.27

市中心营销协会希望通过一个类似于练习 P9.26 的忠诚度计划来促进市中心购物。商店由 1 到 20 之间的数字标识。向 makePurchase 方法添加一个新的参数变量，用于指示商店。如果客户在至少三家不同的商店购物，且总消费达到 $100 或以上，则授予折扣。

![](img/750b92790cdabe8df976962ba8bc905d_525_0.png)

## Science P9.28

设计一个 Cannonball 类，用于模拟向空中发射的炮弹。炮弹具有

- x 位置和 y 位置。
- x 速度和 y 速度。

提供以下方法：

- 一个带有 x 位置的构造函数（y 位置最初为 0）
- 一个 move(sec) 方法，将球移动到下一个位置（首先使用当前速度计算 sec 秒内行进的距离，然后更新 x 和 y 位置；接着考虑重力加速度 -9.81 m/sec^2 来更新 y 速度；x 速度保持不变。）
- getX 和 getY 方法，用于获取炮弹的当前位置
- 一个 shoot 方法，其参数为角度 alpha 和初始速度 v（将 x 速度计算为 v cos alpha，y 速度计算为 v sin alpha；然后以 0.1 秒的时间间隔不断调用 move，直到 y 位置大约为 0；在每次 move 之后调用 getX 和 getY 并显示位置。）

在程序中使用此类，提示用户输入起始角度和初始速度。然后调用 shoot。

## Science P9.29

右侧照片中最上方电阻的彩色环表示电阻为 6.2 kΩ ±5%。电阻的公差 ±5% 表示电阻的可接受变化范围。一个 6.2 kΩ ±5% 的电阻，其电阻值可能小至 5.89 kΩ，也可能大至 6.51 kΩ。我们称 6.2 kΩ 为电阻的标称值，实际电阻值可以是 5.89 kΩ 到 6.51 kΩ 之间的任何值。

![](img/750b92790cdabe8df976962ba8bc905d_525_1.png)

编写一个程序，将电阻表示为一个类。提供一个单一的构造函数，接受标称电阻和公差的值，然后随机确定实际值。该类应提供公共方法来获取标称电阻、公差和实际电阻。

为该程序编写一个 main 函数，通过显示十个 330 Ω ±10% 电阻的实际电阻值，来演示该类工作正常。

## Science P9.30

在练习 P9.29 的 Resistor 类中，提供一个方法，返回电阻和公差的“色环”描述。电阻有四个色环：



- 第一条带是电阻值的第一位有效数字。
- 第二条带是电阻值的第二位有效数字。
- 第三条带是小数乘数。
- 第四条带表示公差。

![](img/750b92790cdabe8df976962ba8bc905d_526_0.png)

| 颜色 | 数字 | 乘数 | 公差 |
| :--- | :--- | :--- | :--- |
| 黑色 | 0 | ×10⁰ | — |
| 棕色 | 1 | ×10¹ | ±1% |
| 红色 | 2 | ×10² | ±2% |
| 橙色 | 3 | ×10³ | — |
| 黄色 | 4 | ×10⁴ | — |
| 绿色 | 5 | ×10⁵ | ±0.5% |
| 蓝色 | 6 | ×10⁶ | ±0.25% |
| 紫色 | 7 | ×10⁷ | ±0.1% |
| 灰色 | 8 | ×10⁸ | ±0.05% |
| 白色 | 9 | ×10⁹ | — |
| 金色 | — | ×10⁻¹ | ±5% |
| 银色 | — | ×10⁻² | ±10% |
| 无 | — | — | ±20% |

例如（使用表格中的值作为键），具有红色、紫色、绿色和金色带（从左到右）的电阻将具有 2 作为第一位数字，7 作为第二位数字，乘数为 10⁵，公差为 ±5%，电阻值为 2,700 kΩ，正负 5%。

## 科学 P9.31

下图显示了一种常用的电路，称为“分压器”。该电路的输入是电压 vᵢ；输出是电压 vₒ。分压器的输出与输入成正比，比例常数称为电路的“增益”。分压器由以下方程表示

```
G = vₒ / vᵢ = R₂ / (R₁ + R₂)
```

其中 G 是增益，R₁ 和 R₂ 是组成分压器的两个电阻的电阻值。

![](img/750b92790cdabe8df976962ba8bc905d_526_1.png)

制造差异会导致实际电阻值偏离标称值，如练习 P9.29 所述。进而，电阻值的变化会导致分压器值的变化。我们使用标称电阻值计算增益的标称值，使用实际电阻值计算增益的实际值。

编写一个包含两个类 VoltageDivider 和 Resistor 的程序。Resistor 类在练习 P9.29 中有描述。VoltageDivider 类应有两个实例变量，它们是 Resistor 类的对象。提供一个接受两个电阻对象、其电阻的标称值以及电阻公差的构造函数。该类应提供公共方法来获取分压器增益的标称值和实际值。

编写一个驱动程序，通过显示十个分压器的标称增益和实际增益来证明该类工作正常，每个分压器由公差为 5%、标称值为 R1 = 250 Ω 和 R2 = 750 Ω 的电阻组成。

## 自检问题答案

- 1. 不—对象 "Hello, World" 属于 str 类，str 类没有 print 方法。

- 2. 通过 [] 运算符。

- 3. 作为包含 char 值的列表。

- 4. 无。这些方法将产生相同的效果，你的代码无法以其他方式操作 str 对象。

- 5. _value 实例变量不会被定义，click 方法在尝试检索其值时会引发异常。

- 6. ```
  def getValue(self) :
      return len(self._strokes)
  ```

- 7. 无—公共接口未更改。

- 8. 你不能直接访问实例变量。必须使用 Clock 类提供的方法。

- 9. 2 乘以 1.90

- 10. 没有名为 getAmountDue 的方法。

- 11. ```
  # Gets the dollar amount of the current sale.
  # @return the number of dollars
  #
  def getDollars(self) :
  ```

- 12. upper, isdigit。事实上，str 类的所有方法都是访问器。

- 13. 一个修改器。从文件获取下一行会将其从输入中移除，从而修改它。不信？考虑如果你两次调用 readline 方法会发生什么。你通常会得到两个不同的数字。但是，如果你在对象上两次调用访问器（两次调用之间没有修改），你肯定会得到相同的结果。

- 14. 一个访问器

- 15. 代码试图直接访问实例变量。

- 16. ```
  (1).hours = 1 # Between 1 and 12
      _minutes = 0 # Between 0 and 59
      _pm = False # True for p.m., False for a.m.
  
      (2).hours = 1 # Between 1 and 23
      _minutes = 0 # Between 0 and 59
  
      (3).totalMinutes = 0 # Between 0 and 60 x 24 - 1
  ```

- 17. 他们根本不需要更改程序，因为公共接口未更改。

- 18. ```
  (1).letterGrade # "A+", "B"
      (2).numberGrade # 4.3, 3.0
  ```

- 19. ```
  def __init__(self) :
      self._value = 0
  ```

- 20. "Morgan, Harry"

- 21. ```
  def __init__(self) :
      self._name = "unknown"
  ```

- 22. 从该类创建的对象将不包含任何实例变量。

```
def __init__(self):
    self._price = 0.0
    self._description = ""
```

```
def __init__(self, descp = "", price = 0.0):
    self._price = price
    self._description = descp
```

2 1.85 11.90

```
def getDollars(self):
    return int(self._totalPrice)
```

```
def giveChange(self, payment):
    change = payment - self._total
    self.reset()
    return change
```

添加这些行：
register1.clear()
print(register1.getCount())
print("Expected: 0")
print("%.2f", register1.getTotal())
print("Expected: 0.00")

一个。

当你对 CashRegister 类进行更改时，再次运行测试程序比将测试命令输入到解释器中更快。

Car myCar
Car(wpg)
addGas(amount)
drive(distance)
getGasLeft

前

| 剩余油量 | 每加仑英里数 |
| --- | --- |
| 0 | 25 |

后

| 剩余油量 | 每加仑英里数 |
| --- | --- |
| -0 | 25 |
| 20 | |
| -16 | |
| -8 | |
| 19 | |

| 剩余油量 | 每加仑英里数 | 总里程 |
| --- | --- | --- |
| 0 | 25 | 0 |

| 剩余油量 | 每加仑英里数 | 总里程 |
| --- | --- | --- |
| 0 | 25 | 0 |
| 20 | | 100 |
| -16 | | 900 |
| -8 | | |
| 13 | | |

它需要在 deposit 和 withdraw 方法中递增。在对账期结束后还需要某种方法将其重置。

该实例变量应为私有，且对类用户不可访问。

添加一个 prices 列表。在 addItem 方法中，将当前价格添加到列表中。在 clear 方法中，用空列表替换该列表。还要提供一个 printReceipt 方法来打印价格。

员工的税号不会更改，不应提供 setter 方法。员工的薪水可以更改，应同时提供 getter 和 setter 方法。

这是第 9.9.5 节中描述的“状态模式”的一个示例。方向是一种状态，当虫子转向时会改变，并且它影响虫子的移动方式。

greeting 和 greeting2 都引用同一字符串 “Hello”。

它们仍然都引用字符串 “hello”。upper 方法计算字符串 “HELLO”，但它不是修改器——原始字符串保持不变。

(a) 0
(b) 引发 AttributeError 异常。

在调用 makeCounter(3) 和 makeCounter(10) 时构建了两个对象。第一个对象从构造函数调用开始存活，直到 main 的第三行，此时它不再被引用。第二个对象存活直到程序结束。

```
44. def __abs__(self) :
```

```
45. class Counter :
    def __repr__(self) :
        return str(self._value)
```

46. 更改 Fraction 类构造函数的默认参数：

```
def __init__(self, numerator = 1,
        denominator = 1) :
```

47. 是的。它们将变为可变的，因为这些方法将更改存储在分子和分母实例变量中的值。

48. 对正负值的存储方式有限制。此外，有理数必须以最简形式存储。如果添加这些方法，则必须强制执行这些要求。

# 第 10 章 继承

![](img/750b92790cdabe8df976962ba8bc905d_530_0.png)

### 章节目标

- 了解继承
- 实现继承并重写超类方法的子类
- 理解多态的概念

### 章节内容

- **10.1 继承层次结构** 508
- 编程提示 10.1：对值的变化使用单个类；对行为的变化使用继承 511
- 专题 10.1：宇宙超类：object 512
- **10.2 实现子类** 513
- 语法提示 10.1：子类定义 514
- 常见错误 10.1：混淆超类和子类 516
- **10.3 调用超类构造函数** 517
- 语法提示 10.2：子类构造函数 517
- **10.4 重写方法** 521
- 常见错误 10.2：调用超类方法时忘记使用 super 函数 524
- **10.5 多态** 524
- 专题 10.2：子类和实例 528
- 专题 10.3：动态方法查找 528
- 专题 10.4：抽象类 529
- 常见错误 10.3：不要使用类型测试 530
- 操作指南 10.1：开发继承层次结构 530
- 示例 10.1：实现用于工资处理的员工层次结构 535
- **10.6 应用：几何形状类层次结构** 538





## 10.1 继承层次结构

子类从超类继承数据和行为。

在面向对象设计中，**继承**是更通用的类（称为**超类**）与更专门的类（称为**子类**）之间的关系。子类从超类继承数据和行为。例如，考虑图 1 中不同车辆类型之间的关系。

每辆 *汽车* 都是一辆 *车辆*。汽车共享所有车辆的共同特性，例如能够将人从一个地方运送到另一个地方。我们说类 *汽车* 继承自类 *车辆*。在这种关系中，*车辆* 类是超类，*汽车* 类是子类。在图 2 中，超类和子类通过一个指向超类的箭头连接。

你始终可以用子类对象代替超类对象。

假设我们有一个操作 *车辆* 对象的算法。因为汽车是一种特殊的车辆，我们可以在这样的算法中使用 *汽车* 对象，并且它将正确工作。**替换原则**指出，当预期使用超类对象时，你始终可以使用子类对象。例如，考虑一个接受 *车辆* 类型参数的函数：

```
processVehicle(vehicle)
```

![](img/750b92790cdabe8df976962ba8bc905d_531_0.png)

图 1 车辆类的继承层次结构

图 2
继承图

![](img/750b92790cdabe8df976962ba8bc905d_532_0.png)

因为 Car 是 Vehicle 的子类，你可以使用 Car 对象调用该函数：

```
myCar = Car( . . . )
processVehicle(myCar)
```

为什么要提供一个处理 Vehicle 对象而不是 Car 对象的函数？该函数更有用，因为它可以处理任何类型的车辆（包括 Truck 和 Motorcycle 对象）。一般来说，当我们将类分组到继承层次结构中时，可以在类之间共享公共代码。

在本章中，我们将考虑一个表示问题的简单类层次结构。很可能，你参加过计算机评分的测验。测验由问题组成，问题有不同种类：

- 填空题
- 选择题（单选或多选）
- 数值题（当近似答案可接受时；例如，当实际答案为 4/3 时为 1.33）
- 简答题

图 3 显示了这些问题类型的继承层次结构。

![](img/750b92790cdabe8df976962ba8bc905d_532_1.png)

我们将开发一个简单但灵活的测验程序来说明继承。

![](img/750b92790cdabe8df976962ba8bc905d_532_2.png)

图 3
问题类型的继承层次结构

此层次结构的根是问题类型。问题可以显示其文本，并可以检查给定的响应是否为正确答案。

```
ch10/questions.py

1 ##
2 # This module defines a hierarchy of classes that model exam questions.
3 #
4 #
5 # A question with a text and an answer.
6 ##
7 class Question :
8     # Constructs a question with empty question and answer strings.
9     #
10    def __init__ (self) :
11        self.__text = ""
12        self.__answer = ""
13
14    ## Sets the question text.
15    # @param questionText the text of this question
16    #
17    def setText(self, questionText) :
18        self.__text = questionText
19
20    ## Sets the answer for this question.
21    #
22    # @param correctResponse the answer
23    #
24    def setAnswer(self, correctResponse) :
25        self.__answer = correctResponse
26
27    ## Checks a given response for correctness.
28    # @param response the response to check
29    # @return True if the response was correct, False otherwise
30    #
31    def checkAnswer(self, response) :
32        return response == self.__answer
33
34    ## Displays this question.
35    #
36    def display(self) :
37        print(self.__text)
```

这个问题类非常基本。它不处理多选题、数值题等等。在以下部分中，你将看到如何形成问题类的子类。

以下是 Question 类的一个简单测试程序：

```
ch10/questiondemo1.py

1 ##
2 # This program shows a simple quiz with one question.
3 #
4 #
5 from questions import Question
6 #
7 # Create the question and expected answer.
q = Question()
9 q.setText("Who is the inventor of Python?")
10 q.setAnswer("Guido van Rossum")

12 # Display the question and obtain user's response.
13 q.display()
14 response = input("Your answer: ")
15 print(q.checkAnswer(response))
```

### 程序运行

谁是 Python 的发明者？
你的答案：Guido van Rossum
True

## 自我检查

- 1. 考虑类 Manager 和 Employee。哪个应该是超类，哪个应该是子类？
- 2. 类 BankAccount、CheckingAccount 和 SavingsAccount 之间有哪些继承关系？
- 3. 图 7.5 显示了 Python 中异常类的继承图。列出类 RuntimeError 的所有超类。
- 4. 考虑接受 car 类型参数的方法 doSomething(car)。列出图 1 中所有不能将其对象传递给此方法的车辆类。
- 5. 类 quiz 应该继承自类 question 吗？为什么或为什么不？

## 实践练习

现在你可以尝试本章末尾的这些练习：R10.1、R10.6、R10.8。

## 编程提示 10.1

### 对值的变化使用单个类，对行为的变化使用继承

继承的目的是建模具有不同行为的对象。当学生最初学习继承时，他们倾向于过度使用它，即使变化可以用一个简单的实例变量来表达，也会创建多个类。

考虑一个通过记录行驶距离和加油量来跟踪车队燃油效率的程序。车队中的一些汽车是混合动力汽车。你应该创建一个 hybridCar 子类吗？在这个应用程序中不应该。在驾驶和加油方面，混合动力汽车的行为与其他汽车没有任何不同。它们只是燃油效率更高。一个带有存储浮点值的实例变量 milesPerGallon 的单个 Car 类就足够了。

但是，如果你编写一个展示如何修理不同类型车辆的程序，那么拥有一个单独的 hybridCar 类是有意义的。在修理方面，混合动力汽车的行为与其他汽车不同。

## 特别主题 10.1

### 宇宙超类：object

在 Python 中，每个在没有显式超类的情况下声明的类都会自动扩展 object 类。也就是说，该类是 Python 中每个类的直接或间接超类（参见图 4）。object 类定义了几个非常通用的方法，包括 __repr__ 方法。

__repr__ 方法为每个对象返回字符串表示。默认情况下，这包括创建对象的类名和定义该类的模块名。例如，我们可以创建两个 Question 对象并打印每个对象的字符串表示：

```
first = Question()
second = Question()
print(repr(first))
print(repr(second))
```

这将产生以下输出

```
<questions.Question object at 0xb7498d0c>
<questions.Question object at 0xb7498d0c>
```

如你在第 9.11 节中所学，__repr__ 方法可以在用户定义的类中被重写，以提供对象的更有意义的表示。例如，在 Fraction 类中，我们定义了 __repr__ 方法，以 #/# 的形式返回有理数的字符串表示。

__repr__ 方法通常在子类中被重写以用于调试。例如，我们可以在 Question 类中重写 __repr__ 方法，以返回问题和正确答案：

```
class Question :
    ...
    def __repr__(self) :
        return "Question[%s, %s]" % (self._text, self._answer)
```

在测试 Question 类的实现时，我们可以创建测试对象并打印它们，以验证它们是否包含正确的数据：

```
q = Question()
print("Created object:", q)
```

![](img/750b92790cdabe8df976962ba8bc905d_535_0.png)

图 4 object 类是每个 Python 类的超类





```
a.setText("Who was the inventor of Python?")
print("Added the text:", a)
q.setAnswer("Guido van Rossum")
print("Added the answer:", q)
```

which produces the following output:

```
Created object: Question[],
Added the text: Question[Who was the inventor of Python?, ]
Added the answer: Question[Who was the inventor of Python?, Guido van Rossum]
```

When debugging your code, knowing the state or contents of an object after an operation is performed is more meaningful than simply knowing the module or class name of the object.

## 10.2 实现子类

在本节中，你将看到如何形成子类，以及子类如何自动从其超类继承功能。

Suppose you want to write a program that handles questions such as the following:

- In which country was the inventor of Python born?
- 1. Australia
- 2. Canada
- 3. Netherlands
- 4. United States

You could write a ChoiceQuestion class from scratch, with methods to set up the question, display it, and check the answer. But you don’t have to. Instead, use inheritance and implement ChoiceQuestion as a subclass of the Question class (see Figure 5). This will allow the ChoiceQuestion subclass to inherit the characteristics and behavior of the Question class that are shared by both.

In Python, you form a subclass by specifying what makes the subclass different from its superclass.

Subclass objects automatically have the instance variables that are declared in the superclass. You declare only instance variables that are not part of the superclass objects.

> A subclass inherits all methods that it does not override.

The subclass inherits all methods from the superclass. You define any methods that are new to the subclass, and change the implementation of inherited methods if the inherited behavior is not appropriate. When you supply a new implementation for an inherited method, you override the method.

![](img/750b92790cdabe8df976962ba8bc905d_536_0.png)

Figure 5 The ChoiceQuestion Class is a Subclass of the Question Class

Like the manufacturer of a stretch limo, who starts with a regular car and modifies it, a programmer makes a subclass by modifying another class.

![](img/750b92790cdabe8df976962ba8bc905d_537_0.png)

> A subclass can override a superclass method by providing a new implementation.

A ChoiceQuestion object differs from a Question object in three ways:

- Its objects store the various choices for the answer.
- There is a method for adding answer choices.
- The display method of the ChoiceQuestion class shows these choices so that the respondent can choose one of them.

When the ChoiceQuestion class inherits from the Question class, it needs to spell out these three differences:

```
class ChoiceQuestion(Question) :
    # The subclass has its own constructor.
    def __init__(self) :
        # This instance variable is added to the subclass.
        self._choices = []

    # This method is added to the subclass.
    def addChoice(self, choice, correct) :
        ...

    # This method overrides a method from the superclass.
    def display(self) :
        ...
```

The class name inside parentheses in the class header denotes inheritance.

## Syntax 10.1 Subclass Definition

| Syntax | class SubclassName(SuperclassName) : |
| :--- | :--- |
| | constructor methods |
| Instance variables can be added to the subclass. | class ChoiceQuestion(Question) : |
| | def __init__(self) : |
| | ... |
| | self._choices = [] |
| Define methods that are added to the subclass. | def addChoice(self, choice, correct) : |
| | ... |
| Define methods that the subclass overrides. | def display(self) : |
| | ... |

A class name inside parentheses in the class header indicates that a class inherits from a superclass.

![](img/750b92790cdabe8df976962ba8bc905d_538_0.png)

## Figure 6 Data Layout of Subclass Object

Figure 6 shows the layout of a ChoiceQuestion object. It has the _text and _answer instance variables that are declared in the Question superclass, and it adds an additional instance variable, _choices.

The addChoice method is specific to the ChoiceQuestion class. You can only apply it to ChoiceQuestion objects, not general Question objects.

In contrast, the display method is a method that already exists in the superclass. The subclass overrides this method, so that the choices can be properly displayed.

All other methods of the Question class are automatically inherited by the ChoiceQuestion class.

You can call the inherited methods on a subclass object:

```
choiceQuestion.setAnswer("2")
```

However, the instance variables of the superclass are private to that class. Only the methods of the superclass should access its instance variables. Note that while Python does not provide a way to protect the instance variables of a superclass, good programming practice dictates that we should enforce this rule ourselves.

In particular, the ChoiceQuestion methods should not directly access the instance variable _answer. These methods must use the public interface of the Question class to access its private data, just like every other function or method.

To illustrate this point, let's implement the addChoice method. The method has two arguments: the choice to be added (which is appended to the list of choices), and a Boolean value to indicate whether this choice is correct. For example,

```
question.addChoice("Canada", True)
```

The first argument is added to the _choices instance variable. If the second argument is True, then the _answer instance variable becomes the number of the current choice. For example, if len(self._choices) is 2, then _answer is set to the string "2".

```
def addChoice(self, choice, correct) :
    self._choices.append(choice)
    if correct :
        # Convert the length of the list to a string
        choiceString = str(len(self._choices))
        self.setAnswer(choiceString)
```

You should not access the _answer variable in the superclass. Fortunately, the Question class has a setAnswer method. You can call that method. On which object? The question that you are currently modifying—that is, the object on which the addChoice method was called. As you learned in Chapter 9, a reference to the object on which a method is called is automatically passed to the self parameter variable of the method. Thus, to call the setAnswer method on that object, use the self reference:

```
self.setAnswer(choiceString)
```

## SELF CHECK

- 6. Suppose q is an object of the class Question and cq an object of the class ChoiceQuestion. Which of the following calls are legal?
  - a. q.setAnswer(response)
  - b. cq.setAnswer(response)
  - c. q.addChoice(choice, True)
  - d. cq.addChoice(choice, True)

```
7. Suppose the Employee class and the Manager class are defined as follows:
class Employee :
    def __init__(self) :
    def setName(self, newName) :
    def setBaseSalary(self, newSalary) :
    def getName(self) :
    def getSalary(self) :
    ...
class Manager(Employee) :
    def __init__(self) :
    def setBonus(self, amount) :
    def getSalary(self) :
    ...
Which methods does the Manager class inherit?
```

- 8. Suppose e is an instance of the Employee class and m is an instance of the Manager class. Which of the following calls are legal?
  - a. x = e.getSalary()
  - b. y = m.getSalary()
  - c. m.setBonus(125.0)
  - d. e.setBonus(20.0)

- 9. Define a class hierarchy that represents different types of airplanes. Include at least 4 classes.

- 10. Define a class SalariedEmployee that is a subclass of the Employee class with a constructor that accepts a salary as an argument. Omit the implementation of the constructor.

## Practice It

Now you can try these exercises at the end of the chapter: R10.3, P10.6, P10.10.

## Common Error 10.1 Confusing Super- and Subclasses

![](img/750b92790cdabe8df976962ba8bc905d_539_0.png)

If you compare an object of type ChoiceQuestion with an object of type Question, you find that
- The ChoiceQuestion object is larger; it has an added instance variable, _choices.
- The ChoiceQuestion object is more capable; it has an addChoice method.

It seems a superior object in every way. So why is ChoiceQuestion called the subclass and Question the superclass?





超类/子类术语来自集合论。看看所有问题的集合。并非所有都是ChoiceQuestion对象；有些是其他类型的问题。因此，ChoiceQuestion对象的集合是所有问题对象集合的子集，而Question对象的集合是ChoiceQuestion对象集合的超集。子集中更专业的对象具有更丰富的状态和更多功能。

## 10.3 调用超类构造函数

子类负责定义其自身的实例变量。

考虑构造子类对象的过程。子类构造函数只能定义子类的实例变量。但超类实例变量也需要被定义。

子类构造函数必须显式调用超类构造函数。

超类负责定义其自身的实例变量。因为这是在其构造函数内完成的，所以子类的构造函数必须显式调用超类构造函数。要调用超类构造函数，你使用`__init__`特殊方法。但两个类的构造函数同名。为了区分超类的构造函数和子类的构造函数，你在调用构造函数时必须使用super函数来代替self引用：

```
class ChoiceQuestion(Question) :
    def __init__(self) :
        super().__init__()
        self._choices = []
```

使用super函数来调用超类构造函数。

超类构造函数应在子类定义其自身实例变量之前被调用。请注意，仍然必须使用self引用来定义子类的实例变量。

如果超类构造函数需要参数，你必须将这些参数作为参数提供给`__init__`方法。例如，假设Question超类的构造函数接受一个用于设置问题文本的参数。以下是子类构造函数调用该超类构造函数的方式：

```
class ChoiceQuestion(Question) :
    def __init__(self, questionText) :
        super().__init__(questionText)
        self._choices = []
```

### 语法 10.2 子类构造函数

```
Syntax
class SubclassName(SuperclassName) :
    def __init__(self, parameterName1, parameterName2, ...) :
        super().__init__(arguments)
        constructor body

class ChoiceQuestion(Question) :
    def __init__(self, questionText) :
        super().__init__(questionText)
        self._choices = []

The super function is used to refer to the superclass.
The subclass constructor body can contain additional statements.
The superclass constructor is called first.
```

举另一个例子，假设我们已经定义了一个Vehicle类，其构造函数需要一个参数：

```
class Vehicle :
    def __init__(self, numberOfTires) :
        self._numberOfTires = numberOfTires
        ...
```

我们可以通过定义一个Car子类来扩展Vehicle类：

```
class Car(Vehicle) :
    def __init__(self) :
        # Call the superclass constructor to define its instance variable.
        super().__init__(4)

        # This instance variable is added by the subclass.
        self._plateNumber = "??????"

        ...
```

当构造一个Car对象时，

```
aPlainCar = Car()
```

Car子类的构造函数调用超类的构造函数，并将值4作为参数传递（因为标准汽车有四个轮胎）。Vehicle超类使用该值来初始化其_numberOfTires实例变量。图7说明了构造Car对象所涉及的步骤。

![](img/750b92790cdabe8df976962ba8bc905d_541_0.png)

图7 创建子类的对象

以下是完整的Vehicle和Car类以及一个简单的测试程序：

```
ch10/car.py
1 ##
2 # This module defines classes that model vehicle classes.
3 #
4 #
5 # A generic vehicle superclass.
6 #
7 class Vehicle :
8     # Constructs a vehicle object with a given number of tires.
9     # @param numberOfTires the number of tires on the vehicle
10    #
11   def __init__ (self, numberOfTires) :
12       self.__numberOfTires = numberOfTires
13   #
14   #
15   ## Gets the number of tires on the vehicle.
16   #
17   # @return number of tires
18   def getNumberOfTires(self) :
19       return self.__numberOfTires
20   #
21   ## Changes the number of tires on the vehicle.
22   #
23   # @param newValue the number of tires
24   def setNumberOfTires(self, newValue) :
25       self.__numberOfTires = newValue
26   #
27   ## Gets a description of the vehicle.
28   # @return a string containing the description
29   def getDescription(self) :
30       return "A vehicle with " + self.__numberOfTires + " tires"
31   #
32   #
33   #
34   # A specific type of vehicle - car.
35   #
36   class Car(Vehicle) :
37       # Constructs a car object.
38       #
39       def __init__ (self) :
40           # Call the superclass constructor to define its instance variables.
41           super().__init__(4)
42       #
43       # This instance variable is added by the subclass.
44       self.__plateNumber = "???????"
45       #
46       ## Sets the license plate number of the car.
47       # @param newValue a string containing the number
48       #
49       def setLicensePlateNumber(self, newValue) :
50           self.__plateNumber = newValue
51       #
52       ## Gets a description of the car.
53       # @return a string containing the description
54       def getDescription(self) :
55           return "A car with license plate " + self.__plateNumber
```

```
##
# This program provides a simple test of the Car class.
#
#
from car import Car

def main():
    aPlainCar = Car()
    printInfo(aPlainCar)

    alimo = Car()
    alimo.setLicensePlateNumber("W00HO0")
    alimo.setNumberOfTires(8)
    printInfo(alimo)

def printInfo(car):
    print(car.getDescription())
    print("Tires:", car.getNumberOfTires())

# Start the program
main()
```

### 程序运行

```
A car with license plate ?????
Tires: 4
A car with license plate W00HO0
Tires: 8
```

![](img/750b92790cdabe8df976962ba8bc905d_543_0.png)

- 11. 假设类Employee定义如下：

  class Employee :
      def __init__(self) :
          self._name = ""
          self._baseSalary = 0.0
      def setName(self, newName) :
      def setBaseSalary(self, newSalary) :
      def getName(self) :
      def getSalary(self) :
      ...

- 12. 为Manager类定义一个构造函数，接受基本工资作为参数并适当设置实例变量。

- 13. 自检11中Manager类的对象包含哪些实例变量？

- 14. 假设我们将Limousine类定义为Car类的子类：

  class Limousine(Car) :
      def __init__(self) :
          super().__init__()
          self.setNumberOfTires(8)

  绘制一个显示Limousine类类层次结构的图表。

- 15. Limousine类的对象包含哪些实例变量？

## 10.4 重写方法

> 重写方法可以扩展或替换超类方法的功能。

子类继承超类中的方法。如果你对继承方法的行为不满意，你可以在子类中指定新实现来**重写**它。

![](img/750b92790cdabe8df976962ba8bc905d_544_0.png)

是扩建房子还是替换它？在重写超类方法时，你面临同样的问题。在其他情况下，子类方法替换超类方法的功能，实现完全不同的行为。

考虑`ChoiceQuestion`类的`display`方法。它重写超类的`display`方法以显示答案的选项。此方法**扩展**了超类版本的功能。这意味着子类方法执行超类方法的操作（在我们的情况中，显示问题文本），并且还做一些额外的工作（在我们的情况中，显示选项）。在其他情况下，子类方法替换超类方法的功能，实现完全不同的行为。

让我们转向`ChoiceQuestion`类`display`方法的实现。该方法需要：

- **显示问题文本。**
- **显示答案选项。**

第二部分很容易，因为答案选项是子类的一个实例变量。

```
class ChoiceQuestion(Question) :
    ...
    def display(self) :
        # Display the question text.
        ...
        # Display the answer choices.
        for i in range(len(self._choices)) :
            choiceNumber = i + 1
            print("%d: %s" % (choiceNumber, self._choices[i]))
```

但是你如何获取问题文本？你不能直接访问超类的`text`变量，因为它是私有的。

相反，你可以使用`super`函数来调用超类的私有方法：

> 使用`super`函数来调用超类方法。

```
def display(self) :
    # Display the question text.
    super().display() # OK
    # Display the answer choices.
    ...
```

如果你使用`self`引用而不是`super`函数，那么方法将无法按预期工作。

```
def display(self) :
    # Display the question text.
    self.display() # Error--invokes display() of ChoiceQuestion.
    ...
```





因为 self 参数引用的是 ChoiceQuestion 类型的对象，且 ChoiceQuestion 类中有一个名为 display 的方法，因此将调用该方法——但这正是你当前正在编写的方法！若这样编写，该方法将一遍又一遍地调用自身。

下面是完整的程序，它让你参加一个包含两个 ChoiceQuestion 对象的测验。我们构建这两个对象，并依次将每个对象传递给函数 presentQuestion。该函数向用户显示问题，并检查用户的回答是否正确。

```
ch10/questiondemo2.py

##
# This program shows a simple quiz with two choice questions.
#
from questions import ChoiceQuestion

def main() :
    first = ChoiceQuestion()
    first.setText("In what year was the Python language first released?")
    first.addChoice("1991", True)
    first.addChoice("1995", False)
    first.addChoice("1998", False)
    first.addChoice("2000", False)
    second = ChoiceQuestion()
    second.setText("In which country was the inventor of Python born?")
    second.addChoice("Australia", False)
    second.addChoice("Canada", False)
    second.addChoice("Netherlands", True)
    second.addChoice("United States", False)
    presentQuestion(first)
    presentQuestion(second)

# Presents a question to the user and checks the response.
# @param q the question
#
def presentQuestion(q) :
    q.display()
    response = input("Your answer: ")
    print(q.checkAnswer(response))

# Start the program.
main()
```

```
ch10/questions.py

## A question with multiple choices.
#
class ChoiceQuestion(Question) :
    # Constructs a choice question with no choices.
    def __init__(self) :
        super().__init__()
        self._choices = []

## Adds an answer choice to this question.
# @param choice the choice to add
# @param correct True if this is the correct choice, False otherwise
##
def addChoice(self, choice, correct):
    self._choices.append(choice)
    if correct:
        # Convert len(choices) to string.
        choiceString = str(len(self._choices))
        self.setAnswer(choiceString)

## Override Question.display().
def display(self):
    # Display the question text.
    super().display()

    # Display the answer choices.
    for i in range(len(self._choices)):
        choiceNumber = i + 1
        print("%d: %s" % (choiceNumber, self._choices[i]))
```

## 程序运行

```
In what year was the Python language first released?
1: 1991
2: 1995
3: 1998
4: 2000
Your answer: 2
False
Which country was the inventor of Python born?
1: Australia
2: Canada
3: Netherlands
4: United States
Your answer: 3
True
```

![](img/750b92790cdabe8df976962ba8bc905d_546_0.png)

- 16. 以下 display 方法的实现有什么问题？

```
class ChoiceQuestion(Question) :
    ..
    def display(self) :
        print(self._text)
        for i in range(len(self._choices)) :
            choiceNumber = i + 1
            print("%d: %s" % (choiceNumber, self._choices[i]))
```

- 17. 以下 display 方法的实现有什么问题？

```
class ChoiceQuestion(Question) :
    ..
    def display(self) :
        self.display()
        for i in range(len(self._choices)) :
            choiceNumber = i + 1
            print("%d: %s" % (choiceNumber, self._choices[i]))
```

- 18. 再次查看调用超类 setAnswer 方法的 addChoice 方法的实现。为什么不需要调用 super().setAnswer？
- 19. 在 Self Check 7 的 Manager 类中，重写 getName 方法，使管理器的名称前带有 *（例如 *Lin, Sally）。
- 20. 在 Self Check 7 的 Manager 类中，重写 getSalary 方法，使其返回工资和奖金之和。

## 实践练习

现在你可以尝试本章末尾的练习：P10.1、P10.2。

## 常见错误 10.2 调用超类方法时忘记使用 super 函数

![](img/750b92790cdabe8df976962ba8bc905d_547_0.png)

扩展超类方法功能时的一个常见错误是忘记使用 super 函数。例如，要计算经理的工资，获取底层 Employee 对象的工资并加上奖金：

```
class Manager(Employee) :
    ...
    def getSalary(self) :
        base = self.getSalary()    # Error: should be super().getSalary()
        return base + self._bonus
```

这里 self 指向 Manager 类型的对象，且 Manager 类中有一个 getSalary 方法。调用该方法是递归调用，将永远不会停止。相反，你必须显式调用超类方法：

```
class Manager(Employee) :
    ...
    def getSalary(self) :
        base = super().getSalary()
        return base + self._bonus
```

每当你在同名的子类方法中调用超类方法时，请务必使用 super 函数来代替 self 引用。

## 10.5 多态性

在本节中，你将学习如何使用继承在同一程序中处理不同类型的对象。

考虑我们的第一个示例程序。它向用户展示了两个 Question 对象。第二个示例程序展示了两个 ChoiceQuestion 对象。我们能编写一个同时展示两种问题类型的程序吗？

借助继承，实现这一目标非常容易。为了向用户展示问题，我们不需要知道问题的确切类型。我们只需显示问题并检查用户是否提供了正确答案。Question 超类为此目的提供了方法。因此，我们可以定义 presentQuestion 函数，使其期望一个 Question 类型的对象：

```
def presentQuestion(q) :
    q.display()
    response = input("Your answer: ")
    print(q.checkAnswer(response))
```

当期望超类引用时，可以使用子类引用。

也就是说，我们可以调用 q 参数变量上由 Question 类定义的任何方法。

如第 10.1 节所述，当期望超类对象时，我们可以替换为子类对象：

```
second = ChoiceQuestion()
presentQuestion(second) # OK to pass a ChoiceQuestion
```

但当期望子类对象时，你不能替换为超类对象。例如，假设我们定义函数 addAllChoices，将列表中的字符串添加到 ChoiceQuestion 对象作为可选选项：

```
def addAllChoices(q, choices, correct) :
   for i in range(len(choices)) :
      if i == correct :
         q.addChoice(choices[i], True)
      else :
         q.addChoice(choices[i], False)
```

如果我们将 ChoiceQuestion 对象作为第一个参数传递，该函数将正确工作：

```
text = "In which year was Python first released?"
answers = ["1991", "1995", "1998", "2000"]
correct = 1

first = ChoiceQuestion()
first.setText(text)
addAllChoices(first, answers, correct)
```

当 addAllChoices 函数执行时，q 参数变量引用一个 ChoiceQuestion 对象。但如果我们创建一个 Question 对象并将其传递给 addAllChoices 函数：

```
...
first = Question()
first.setText(text)
addAllChoices(first, answers, correct)
```

将引发 AttributeError 异常。这正是应有的行为。q 参数变量引用一个 Question 对象，但 Question 类未定义 addChoice 方法。你不能在对象未由其类定义的方法上调用该方法。

现在让我们更仔细地查看 presentQuestion 函数内部。它以以下调用开始：

```
q.display() # Does it call Question.display or ChoiceQuestion.display?
```

调用的是哪个 display 方法？如果你查看第 527 页的程序输出，你会发现被调用的方法取决于参数变量 q 的内容。在第一种情况下，q 引用一个 Question 对象，因此调用 Question.display 方法。在第二种情况下，q 引用一个 ChoiceQuestion，因此调用 ChoiceQuestion.display 方法，显示选项列表。

方法调用始终在运行时根据实际对象的类型确定。这称为动态方法查找。动态方法查找允许我们以统一的方式处理不同类的对象。这一特性称为多态性。我们要求多个对象执行一项任务，每个对象以自己的方式完成。

多态性（“具有多种形状”）允许我们操作共享一组任务的对象，尽管这些任务以不同的方式执行。





就像车辆在推进方式上可以有所不同一样，多态对象执行任务的方式也各不相同。

多态使程序易于扩展。假设我们想要一种新的计算题类型，可以接受近似答案。我们所要做的就是定义一个新类 NumericQuestion，它扩展 Question，并带有自己的 checkAnswer 方法。然后，我们可以使用普通问题、选择题和数值题的混合体调用 presentQuestion 函数。presentQuestion 函数完全不需要更改！得益于动态方法查找，对 display 和 checkAnswer 方法的调用会自动选择正确类的方法。

```python
ch10/questiondemo3.py

1 ##
2 # This program shows a simple quiz with two question types.
3 #
4 #
5 from questions import Question, ChoiceQuestion
6 #
7 def main() :
8    first = Question()
9    first.setText("Who was the inventor of Python?")
10   first.setAnswer("Guido van Rossum")
11 #
12   second = ChoiceQuestion()
13   second.setText("In which country was the inventor of Python born?")
14   second.addChoice("Australia", False)
15   second.addChoice("Canada", False)
16   second.addChoice("Netherlands", True)
17   second.addChoice("United States", False)
18 #
19   presentQuestion(first)
20   presentQuestion(second)
21 #
22 ## Presents a question to the user and checks the response.
23 # param q the question
24 #
25 def presentQuestion(q) :
26    q.display() # Uses dynamic method lookup
27    response = input("Your answer: ")
28   print(q.checkAnswer(response)) # Uses dynamic method lookup
29 # Start the program.
30
31 main()
```

## 程序运行

Who was the inventor of Python?
Your answer: Bjarne Stroustrup
False
In which country was the inventor of Python born?
1: Australia
2: Canada
3: Netherlands
4: United States
Your answer: 3
True

![](img/750b92790cdabe8df976962ba8bc905d_550_0.png)

- 21. 考虑这些类定义：

```
class Base :
    def op1(self) :
        self.op2()

    def op2(self) :
        print("Base")

class SubA(Base) :
    def op2(self) :
        print("SubA")

class SubB(SubA) :
    def op2(self) :
        print("SubB")
        super().op2()

def op3(self) :
    print("Ok")
```

以下代码片段的结果是什么？

```
obj = Base()
obj.op3()
```

- 22. 假设自检 21 中的类定义，以下代码片段的结果是什么：

```
obj = SubA()
obj.op1()
```

- 23. 假设自检 21 中的类定义，以下代码片段的结果是什么：

```
obj = SubB()
obj.op1()
```

- 24. 如果自检 21 中 SubB 类的 op2 方法定义为以下内容，代码片段
  obj = SubB()
  obj.op1()
  的结果会是什么：
  def op2(self) :
      print("SubB")
      self.op2()

- 25. 如果 SubB 类的 op2 方法定义为以下内容，自检 24 中代码片段的结果会是什么：

```
def op2(self, value) :
    print("SubB")
    super().op2()
```

## 练习

现在你可以尝试本章末尾的这些练习：P10.4、P10.21。

![](img/750b92790cdabe8df976962ba8bc905d_551_0.png)

## 专题 10.2 子类与实例

在专题 9.3 中，你学习过 isinstance 函数可用于确定对象是否是特定类的实例。但 isinstance 函数也可用于确定对象是否是子类的实例。例如，函数调用

```
isinstance(q, Question)
```

如果 q 是 Question 类或其任何子类的实例，则返回 True；否则返回 False。

isinstance 函数的常见用途是验证传递给函数或方法的参数是否为正确类型。考虑 presentQuestion 函数。它要求对象是 Question 类或其子类的实例。要验证所提供对象的正确类型，可以使用 isinstance 函数：

```
def presentQuestion(q):
    if not isinstance(q, Question):
        raise TypeError("The argument is not a Question or one of its subclasses.")
    q.display()
    response = input("Your answer: ")
    print(q.checkAnswer(response))
```

调用函数时，我们会检查参数的类型。如果向函数传递了无效的对象类型，将引发 TypeError 异常。

```
first = Question()
second = ChoiceQuestion()
...
presentQuestion(first) # OK
presentQuestion(second) # OK—subclass of Question.
presentQuestion(5) # Error—an integer is not a subclass of Question.
```

![](img/750b92790cdabe8df976962ba8bc905d_551_1.png)

## 专题 10.3 动态方法查找

假设我们将 presentQuestion 添加为 Question 类本身的方法：

```
class Question:
    ...
    def presentQuestion(self) :
        self.display()
        response = input("Your answer: ")
        print(self.checkAnswer(response))
```

现在考虑以下调用

```
cq = ChoiceQuestion()
cq.setText("In which country was the inventor of Python born?")
...
cq.presentQuestion()
```

presentQuestion 方法会调用哪个 display 和 checkAnswer 方法？如果查看 presentQuestion 方法的代码，可以看到这些方法是在 self 引用参数上执行的。请记住，self 引用参数是对调用方法的对象的引用。在此例中，self 指向 ChoiceQuestion 类型的对象。由于动态方法查找，会自动调用 ChoiceQuestion 版本的 display 和 checkAnswer 方法。即使 presentQuestion 方法在 Question 类中声明，而 Question 类对 ChoiceQuestion 类一无所知，这种情况也会发生。正如你所见，多态是一种非常强大的机制。Question 类提供了一个 presentQuestion 方法，用于指定呈现问题的共同性质，即显示问题并检查响应。显示和检查的具体执行方式留给子类。

## 抽象类

## 专题 10.4

![](img/750b92790cdabe8df976962ba8bc905d_552_0.png)

扩展现有类时，可以选择是否重写超类的方法。有时，有必要强制程序员重写某个方法。当超类没有良好的默认实现，且只有子类程序员知道如何正确实现该方法时，就会出现这种情况。下面是一个示例：假设 Python 第一国民银行决定每种账户类型都必须收取一些月费。因此，应该向 Account 类添加 deductFees 方法：

```
class Account :
    ...
    def deductFees(self) :
        ...
```

但这个方法应该做什么呢？当然，我们可以让该方法什么都不做。但这样，实现新子类的程序员可能会忘记实现 deductFees 方法，新账户就会继承超类的什么都不做的方法。更好的方法是——指定 deductFees 方法是一个抽象方法。抽象方法没有实现。这迫使子类的实现者为该方法指定具体实现。（当然，有些子类可能决定实现一个什么都不做的方法，但那是他们的选择，而不是默默继承的默认值。）

包含至少一个抽象方法的类称为抽象类。不包含抽象方法的类有时称为具体类。

在 Python 中，没有显式方式指定某个方法是抽象方法。相反，Python 程序员的常见做法是让该方法仅抛出 NotImplementedError 异常：

```
class Account :
    ...
    def deductFees(self) :
        raise NotImplementedError
```

这样，如果类的用户尝试调用超类的方法，将引发异常以标记缺少的实现。

> 抽象方法是指未指定实现的方法。

虽然这允许你创建超类或子类的对象，但对实现进行全面测试应能发现任何未正确实现的抽象方法。在其他面向对象语言中，缺少的实现会在编译时被发现，因为不允许创建包含抽象方法的类的实例。

使用抽象类的原因是强制程序员创建子类。通过将某些方法指定为抽象，可以避免编写他人可能意外继承的无用默认方法的麻烦。





## 不要使用类型测试

有些程序员使用特定的类型测试，以便实现随每个类而变化的行为：

```
if isinstance(q, ChoiceQuestion) : # Don't do this.
    # Do the task the ChoiceQuestion way:
elif isinstance(q, Question) :
    # Do the task the Question way:
```

这是一种糟糕的策略。如果添加了诸如 NumericQuestion 之类的新类，那么你需要修改程序中所有进行类型测试的部分，添加另一种情况：

```
elif isinstance(q, NumericQuestion) :
    # Do the task the NumericQuestion way.
```

相比之下，考虑将 NumericQuestion 类添加到我们的测验程序中。该程序无需任何更改，因为它使用多态，而不是类型测试。

每当你发现自己试图在类层次结构中使用类型测试时，请重新考虑，改用多态。在超类中声明一个方法 doTheTask，在子类中重写它，并调用

```
q.doTheTask()
```

## 开发继承层次结构

当你处理一组类时，其中一些类更通用，另一些更具体，你希望将它们组织成继承层次结构。这使你能够以统一的方式处理不同类的对象。

## 问题描述

- 模拟一家为客户提供以下账户类型的银行：
- 一个会产生利息的储蓄账户。利息按月复利，并基于每月最低余额计算。
- 一个不产生利息的支票账户，每月提供三次免费取款，并对每次额外取款收取 1 美元的交易费。

该程序将管理这两种类型的一组账户，并且应该以这样的方式构建，以便可以添加其他账户类型而不影响主处理循环。提供一个菜单

```
Deposit | Withdraw | Month end | Quit
```

对于存款和取款，查询账号和金额。在每次交易后打印账户余额。

在“月末”命令中，根据银行账户的类型累积利息或清除交易计数器。然后打印所有账户的余额。

## 步骤 1 列出层次结构中的类。

在我们的例子中，问题描述产生两个类：SavingsAccount 和 CheckingAccount。当然，你可以分别实现它们。但这不是个好主意，因为这些类将不得不重复常见功能，例如更新账户余额。我们需要另一个类来负责该常见功能。问题描述没有明确提到这样的类。因此，我们需要发现它。当然，在这种情况下，解决方案很简单。储蓄账户和支票账户是银行账户的特殊情况。因此，我们将引入一个公共超类 BankAccount。

## 步骤 2 将类组织成继承层次结构。

绘制一个显示超类和子类的继承图。以下是我们示例中的一个：

![](img/750b92790cdabe8df976962ba8bc905d_554_0.png)

## 步骤 3 确定常见职责。

在步骤 2 中，你将识别出层次结构底部的一个类。该类需要具有足够的职责来执行手头的任务。要找出这些任务是什么，请为对象处理编写伪代码。

- 对于每个用户命令
- 如果是存款或取款
  - 从指定账户存入或取出金额。
  - 打印余额。
- 如果是月末处理
  - 对于每个账户
    - 调用月末处理。
    - 打印余额。

从伪代码中，我们得出每个银行账户都必须执行的以下常见职责列表：

- 存入资金。
- 取出资金。
- 获取余额。
- 执行月末处理。

## 步骤 4 决定在子类中重写哪些方法。

对于每个子类和每个常见职责，决定该行为是可以继承还是需要重写。确保声明层次结构基类中继承或重写的任何方法。

```
## A bank account has a balance and a mechanism for applying interest or fees at
# the end of the month.
#
class BankAccount :
    ## Constructs a bank account with zero balance.
    #
    def __init__(self) :
        ...
    ## Makes a deposit into this account.
    # @param amount the amount of the deposit
    #
    def deposit(self, amount) :
```

```
## Makes a withdrawal from this account, or charges a penalty if
# sufficient funds are not available.
# @param amount the amount of the withdrawal
def withdraw(self, amount) :
    ...

## Carries out the end of month processing that is appropriate
# for this account.
def monthEnd(self) :
    ...

## Gets the current balance of this bank account.
# @return the current balance
def getBalance(self) :
    ...
```

SavingsAccount 和 CheckingAccount 类都重写了 monthEnd 方法。SavingsAccount 类还必须重写 withdraw 方法以跟踪最低余额。CheckingAccount 类必须在 withdraw 方法中更新交易计数。

## 步骤 5 定义每个子类的公共接口。

通常，子类具有超类之外的职责。列出这些职责，以及需要重写的方法。你还需要指定子类对象的构造方式。

在本示例中，我们需要一种为储蓄账户设置利率的方法。此外，我们需要指定构造函数和重写的方法。

```
## A savings account earns interest on the minimum balance.
class SavingsAccount(BankAccount) :
    ## Constructs a savings account with a zero balance.
    def __init__(self) :
        ...
```

```
## Sets the interest rate for this account.
# @param rate the monthly interest rate in percent
def setInterestRate(rate) :
    ...
```

```
# These methods override superclass methods.
def withdraw(self, amount) :
    ...

def monthEnd(self) :
    ...
```

```
## A checking account has a limited number of free deposits and withdrawals.
class CheckingAccount(BankAccount) :
    ## Constructs a checking account with a zero balance.
    def __init__(self) :
        ...
```

```
# These methods override superclass methods.
def withdraw(self, amount) :
    ...
def monthEnd(self) :
    ...
```

## 步骤 6 识别实例变量。

列出每个类的实例变量。如果你发现一个对所有类都通用的实例变量，请务必在层次结构基类中定义它。

所有账户都有余额。我们在 BankAccount 超类中定义实例变量 _balance，将该值存储为浮点数。

SavingsAccount 类需要存储利率。它还需要存储每月最低余额，该余额必须由所有取款更新。这些值将作为浮点数存储在实例变量 _interestRate 和 _minBalance 中。

CheckingAccount 类需要计算取款次数，以便在达到免费取款限额后应用费用。我们在 CheckingAccount 子类中定义实例变量 _withdrawals 来存储该值。

## 步骤 7 实现构造函数和方法。

BankAccount 类的方法更新或返回余额。

```python
class BankAccount :
    def __init__(self) :
        self._balance = 0.0
    def deposit(self, amount) :
        self._balance = self._balance + amount
    def withdraw(self, amount) :
        self._balance = self._balance - amount
    def getBalance(self) :
        return self._balance
```

在 BankAccount 超类级别，我们无法对月末处理说些什么，因为它取决于账户类型。因此，每个子类都必须实现该方法，以执行适合该类型账户的处理。我们选择让该方法什么也不做：

```
def monthEnd(self) :
    return
```

让该方法引发 NotImplementedError 异常也是合适的。这将表明该方法是抽象的（参见专题 10.4），并且应该在子类中重写：

```
def monthEnd(self) :
    raise NotImplementedError
```

在 SavingsAccount 类的 withdraw 方法中，会更新最低余额。注意对超类方法的调用：

```
def withdraw(self, amount) :
    super().withdraw(amount)
    balance = self.getBalance()
    if balance < self._minBalance :
        self._minBalance = balance
```





在 SavingsAccount 类的 monthEnd 方法中，利息会存入账户。我们必须调用 deposit 方法，因为我们无法直接访问 _balance 实例变量。最低余额会为下个月重置。

```
def monthEnd(self) :
    interest = self._minBalance * self._interestRate / 100
    self.deposit(interest)
    self._minBalance = self.getBalance()
```

CheckingAccount 类的 withdraw 方法需要检查取款次数。如果取款次数过多，将收取费用。同样，请注意该方法如何调用超类方法：

```
def withdraw(self, amount) :
    FREE_WITHDRAWALS = 3
    WITHDRAWAL_FEE = 1

    super().withdraw(amount)
    self._withdrawals = self._withdrawals + 1
    if self._withdrawals > FREE_WITHDRAWALS :
        super().withdraw(WITHDRAWAL_FEE)
```

支票账户的月末处理只需重置取款次数：

```
def monthEnd(self) :
    self._withdrawals = 0
```

## 步骤 8

构建不同子类的对象并对其进行处理。

在我们的示例程序中，我们分配五个支票账户和五个储蓄账户，并将它们的地址存储在银行账户列表中。然后我们接受用户命令并执行存款、取款和月末处理。

```
# Create accounts.
accounts = []
...
```

```
# Execute commands.
done = False
while not done :
    action = input("D)eposit W)ithdraw M)onth end Q)uit: ")
    action = action.upper()
    if action == "D" or action == "W" : # Deposit or withdrawal.
        num = int(input("Enter account number: "))
        amount = float(input("Enter amount: "))
        if action == "D" :
            accounts[num].deposit(amount)
        else :
            accounts[num].withdraw(amount)
        print("Balance: ", accounts[num].getBalance())
    elif action == "M" : # Month end processing.
        for n in range(len(accounts)) :
            accounts[n].monthEnd()
        print(n, accounts[n].getBalance())
    elif action == "Q" :
        done = True
```

完整程序可在配套源代码中找到。它包括测试程序（ch10/accountdemo.py）和类定义（ch10/accounts.py）。

## 实现用于工资处理的员工层次结构

**问题描述** 你的任务是为不同类型的员工实现工资处理。

- 按小时计薪员工按小时费率获得报酬，但如果每周工作超过 40 小时，超出部分按“1.5 倍工资”计酬。
- 受薪员工无论工作多少小时都获得其薪水。
- 经理是领取薪水和奖金的受薪员工。

![](img/750b92790cdabe8df976962ba8bc905d_558_0.png)

你的程序应计算一组员工的工资。对于每个员工，询问给定周内的工作小时数，然后显示赚取的工资。

### 步骤 1 列出层次结构中的类。

在本例中，问题描述列出了三个类：HourlyEmployee、SalariedEmployee 和 Manager。我们需要一个表达它们共性的类：Employee。

### 步骤 2 将类组织为继承层次结构。

以下是我们类的继承图。

![](img/750b92790cdabe8df976962ba8bc905d_558_1.png)

### 步骤 3 确定类的共同职责。

为了发现共同职责，请为对象处理编写伪代码。

```
For each employee
  Print the name of the employee.
  Read the number of hours worked.
  Compute the wages due for those hours.
```

我们得出结论，Employee 超类具有以下职责：
  获取姓名。
  计算给定工作小时数的应得工资。

### 步骤 4 决定哪些方法在子类中被重写。

在我们的示例中，获取员工姓名没有差异，但每个子类中的薪水计算方式不同，因此 weeklyPay 将在每个子类中被重写。

```
## An employee has a name and a mechanism for computing weekly pay.
class Employee :
    ...

    ## Gets the name of this employee.
    # @return the name
    def getName(self) :
        ...

    ## Computes the pay for one week of work.
    # @param hoursWorked the number of hours worked in the week
    # @return the pay for the given number of hours
    def weeklyPay(self, hoursWorked) :
        ...
```

### 步骤 5 声明每个类的公共接口。

我们将通过提供姓名和薪资信息来构建员工。

```
class HourlyEmployee(Employee) :
    ## Constructs an hourly employee with a given name and hourly wage.
    # @param name the name of this employee
    # @param wage the hourly wage
    def __init__(self, name, wage) :
        ...

class SalariedEmployee(Employee) :
    ## Constructs a salaried employee with a given name and annual salary.
    # @param name the name of this employee
    # @param salary the annual salary
    def __init__(self, name, salary) :
        ...

class Manager(SalariedEmployee) :
    ## Constructs a manager with a given name, annual salary, and weekly bonus.
    # @param name the name of this employee
    # @param salary the annual salary
    # @param bonus the weekly bonus
    def __init__(self, name, salary, bonus) :
        ...
```

这些构造函数需要设置 Employee 对象的姓名。我们将定义 Employee 类的构造函数，要求将姓名作为参数指定：

```
class Employee :
    ## Constructs an employee with a given name.
    # @param name the name of the employee
    def __init__(self, name) :
        self._name = name
```

当然，每个子类都需要一个计算周薪的方法：

```
# This method overrides the superclass method.
def weeklyPay(self, hoursWorked) :
    ...
```

在这个简单的示例中，不需要进一步的方法。

### 步骤 6 识别实例变量。

所有员工都有姓名。因此，Employee 类应该有一个实例变量 _name。（请参见下面的修订后的层次结构。）

薪资呢？按小时计薪员工有小时工资，而受薪员工有年薪。虽然可以将这些值存储在超类的实例变量中，但这不是个好主意。生成的代码需要理解该数字的含义，会变得复杂且容易出错。

相反，HourlyEmployee 对象将存储小时工资，SalariedEmployee 对象将存储年薪。Manager 对象需要存储周奖金。

![](img/750b92790cdabe8df976962ba8bc905d_560_0.png)

### 步骤 7 实现构造函数和方法。

在子类构造函数中，我们需要记住设置超类的实例变量。因为超类负责初始化其自身的实例变量，我们将员工姓名传递给超类构造函数。

```
class HourlyEmployee(Employee) :
    def __init__(self, name, wage) :
        super().__init__(name)
        self._hourlyWage = wage
        ...
class SalariedEmployee(Employee) :
    def __init__(self, name, salary) :
        super().__init__(name, salary)
        self._annualSalary = salary
class Manager(SalariedEmployee) :
    def __init__(self, name, salary, bonus) :
        super().__init__(name, salary)
        self._weeklyBonus = bonus
        ...
```

周薪需要按问题描述中规定的方式计算：

```
class HourlyEmployee(Employee) :
    . . .
    def weeklyPay(self, hoursWorked) :
        pay = hoursWorked * self._hourlyWage
        if hoursWorked > 40 :
            # Add overtime.
            pay = pay + ((hoursWorked - 40) * 0.5) * self._hourlyWage
        return pay
```

```
class SalariedEmployee(Employee) :
    . . .
    def weeklyPay(self, hoursWorked) :
        WEEKS_PER_YEAR = 52
        return self._annualSalary / WEEKS_PER_YEAR
```

对于 Manager，我们需要调用 SalariedEmployee 超类中的版本：

```
class Manager(SalariedEmployee) :
    . . .
    def weeklyPay(self, hoursWorked) :
        return super().weeklyPay(hoursWorked) + self._weeklyBonus
```

### 步骤 8 构建不同子类的对象并对其进行处理。

在我们的示例程序中，我们填充员工列表并计算周薪：

```
staff = []
staff.append(HourlyEmployee("Morgan, Harry", 30.0))
staff.append(SalariedEmployee("Lin, Sally", 52000.0))
staff.append(Manager("Smith, Mary", 104000.0, 50.0))
```

```
for employee in staff :
    hours = int(input("Hours worked by " + employee.getName() + ": "))
    pay = employee.weeklyPay(hours)
    print("salary: %.2f" % pay)
```

完整程序包含在源代码的文件 ch10/salariedemo.py 和 ch10/employees.py 中。

## 10.6 应用：几何形状类层次结构

在第 2 章中，你学习了如何使用 graphics 模块绘制几何形状。你使用了 Canvas 类的方法来绘制各种形状。然而，要创建复杂场景，你可能需要大量颜色、大小或位置各异的形状。与其反复调用各种方法，不如拥有模拟各种几何形状的类会很有用。用户随后可以通过创建和操作适当的对象来设计场景。

![](img/750b92790cdabe8df976962ba8bc905d_561_0.png)

在本节中，我们将设计并实现几何形状的类层次结构。使用形状类，程序员可以创建具有特定



![](img/750b92790cdabe8df976962ba8bc905d_562_0.png)

图 8 几何形状继承图

> GeometricShape 类提供所有形状共有的方法。

特征，然后使用同一个对象绘制该形状的多个实例，只需进行微小更改。例如，我们可以定义一个红色矩形对象，其左上角位于位置 (0, 0)。要在位置 (100, 200) 绘制另一个相同大小的红色矩形，我们可以更改矩形对象的位置并重新绘制它。我们形状类层次结构的基类将定义和管理所有形状共有的特征和操作。每个子类将定义和管理特定于单个形状的特征和操作。我们的类层次结构设计包括图 8 中显示的所有形状类。我们将讨论其中几个的设计和实现，并将其他留作练习实现。

## 10.6.1 基类

我们从层次结构底部的类的设计和实现入手。GeometricShape 类应提供各子类共有的功能。这些包括：

- 设置绘制形状所用的颜色。
- 获取和设置边界框左上角的坐标。
- 计算形状的宽度和高度（或用于定义形状的边界框）。
- 在画布上绘制形状。

> GeometricShape 的每个子类都必须重写 draw 方法。

所有子类都必须重写 draw 方法。基类不可能知道如何绘制每种形状，必须依赖子类来处理此操作。同样，计算宽度和高度的方法也必须在子类中提供。

在确定共有操作和需要重写的操作后，我们需要确定基类的实例变量。我们需要实例变量 _fill 和 _outline 来存储形状使用的填充颜色和轮廓颜色。

我们还提供实例变量 _x 和 _y 用于边界框的左上角。

`GeometricShape` 基类的构造函数需要定义共有实例变量。我们将 x 坐标和 y 坐标作为参数传递给构造函数：

```
class GeometricShape :
    ## Construct a basic geometric shape.
    ## @param x the x-coordinate of the shape
    ## @param y the y-coordinate of the shape
    #
    def __init__(self, x, y) :
        self.__x = x
        self.__y = y
        self.__fill = None
        self.__outline = "black"
```

接下来，我们实现访问器方法，返回存储在实例变量中的值：

```
## Gets the leftmost x-position of the shape.
## @return the x-coordinate
#
def getX(self) :
    return self.__x
```

```
## Gets the topmost y-position of the shape.
## @return the y-coordinate
#
def getY(self) :
    return self.__y
```

`getWidth` 和 `getHeight` 方法返回零。这些方法应由子类重写。

```
## Gets the width of the shape.
## @return the width
#
def getWidth(self) :
    return 0
```

```
## Gets the height of the shape.
## @return the height
#
def getHeight(self) :
    return 0
```

我们定义三个设置颜色的修改器方法。两个方法分别设置轮廓颜色或填充颜色，第三个方法将两者设置为相同的颜色：

```
## Sets the fill color.
## @param color the fill color
#
def setFill(self, color = None) :
    self.__fill = color
```

```
## Sets the outline color.
## @param color the outline color
#
def setOutline(self, color = None) :
    self.__outline = color
```

```
## Sets both the fill and outline colors to the same color.
## @param color the new color
#
def setColor(self, color):
    self.__fill = color
    self.__outline = color
```

请注意 setFill 和 setOutline 方法中默认参数的使用。当不使用任何颜色时，使用值 None。我们在此指定它，以允许这些方法以与相应的 GraphicsCanvas 方法相同的方式使用；调用 canvas.setFillColor()（无参数）将填充颜色设置为 None。

以下方法按给定量移动形状：

```
## Moves the shape to a new position by adjusting its (x, y) coordinates.
## @param dx the amount to move in x-direction
## @param dy the amount to move in y-direction
#
def moveBy(self, dx, dy):
    self.__x = self.__x + dx
    self.__y = self.__y + dy
```

最后，我们定义用于绘制单个形状的 draw 方法。如前所述，此方法必须针对每个子类的特定形状进行重写。但所有子类在绘制前都必须执行一个共有操作：设置绘制颜色。因此，我们定义基类的 draw 方法来设置颜色。您将在下一节中看到它如何被每个子类的 draw 方法调用。

```
## Draws the shape on a canvas.
## @param canvas the graphical canvas on which to draw the shape
#
def draw(self, canvas):
    canvas.setFill(self.__fill)
    canvas.setOutline(self.__outline)
```

## 10.6.2 基本形状

类层次结构包含用于绘制形状的多个子类。在本节中，我们将重点限于仅三个：Rectangle、Square 和 Line。

形状类的构造函数必须初始化其左上角的坐标。

矩形是由其左上角、宽度和高度指定的几何形状。Rectangle 类继承自 GeometricShape。构造函数将左上角传递给超类，并存储宽度和高度。

```
class Rectangle(GeometricShape):
    ## Constructs a width x height rectangle with the upper-left corner at (x, y).
    ## @param x the x-coordinate of the upper-left corner
    ## @param y the y-coordinate of the upper-left corner
    ## @param width the horizontal size
    ## @param height the vertical size
    def __init__(self, x, y, width, height):
        super().__init__(x, y)
        self._width = width
        self._height = height
```

在 Rectangle 子类中重写了 draw 方法，以包含对相应画布方法的调用：

```
# Overrides the superclass method to draw the rectangle.
def draw(self, canvas):
    super().draw(canvas)
    canvas.drawRect(self.getX(), self.getY(), self._width, self._height)
```

每个形状子类都必须重写计算宽度和高度的方法。

请注意，会调用 GeometricShape 超类的 draw 方法来设置绘制矩形所用的颜色。

我们还需要提供返回宽度和高度的方法，以重写返回零的超类方法：

```
def getWidth(self) :
    return self._width
def getHeight(self) :
    return self._height
```

Square 子类是包装器类的示例。包装器类包装或封装另一个类的功能，以提供更方便的接口。例如，我们可以使用 Rectangle 子类绘制正方形。但这要求我们同时提供宽度和高度。因为正方形是矩形的特例，我们可以定义一个扩展（或包装）Rectangle 类的 Square 子类，只需要一个值，即边长。

```
class Square(Rectangle) :
    ## Constructs a square of the given size positioned at (x, y).
    ## @param x the x-coordinate of the upper-left corner
    ## @param y the y-coordinate of the upper-left corner.
    ## @param size the length of a side
    def __init__(self, x, y, size) :
        super().__init__(x, y, size, size)
```

现在我们转向实现 Line 类。线由其起点和终点指定。如图 9 所示，这些点中可能没有一个是边界框的左上角。相反，我们需要计算 x 坐标和 y 坐标中较小的值，并将这些值传递给超类构造函数。我们还需要在实例变量中存储起点和终点，因为我们需要它们来绘制线条。

```
class Line(GeometricShape) :
    ## Constructs a line segment.
    ## @param x1 the x-coordinate of the starting point
    ## @param y1 the y-coordinate of the starting point
    ## @param x2 the x-coordinate of the ending point
    ## @param y2 the y-coordinate of the ending point
    def __init__(self, x1, y1, x2, y2) :
        super().__init__(min(x1, x2), min(y1, y2))
        self.startx = x1
        self.starty = y1
        self.endx = x2
        self.endy = y2
```

一如既往，必须重写 draw 方法：

```
def draw(self, canvas) :
    super().draw(canvas)
    canvas.drawLine(self.startx, self.starty, self.endx, self.endy)
```

宽度和高度是起始和结束 x 坐标及 y 坐标之间的差值。但是，如果线条不是向下倾斜的，我们需要取差值的绝对值（参见图 9）。





![](img/750b92790cdabe8df976962ba8bc905d_566_0.png)

```python
def getWidth(self) :
    return abs(self._endX - self._startX)

def getHeight(self) :
    return abs(self._endY - self._startY)
```

最后，我们需要重写 moveBy 方法，使其除了调整左上角之外，还能调整起始点和结束点。

```python
def moveBy(self, dx, dy) :
    super().moveBy(dx, dy)
    self._startX = self._startX + dx
    self._startY = self._startY + dy
    self._endX = self._endX + dx
    self._endY = self._endY + dy
```

下面的程序说明了几何图形类的用法。有关几何图形类的实现，请参阅配套代码中 ch10/shapes.py 模块。

### ch10/testshapes.py

```python
## This program tests several of the geometric shape classes.
#
from graphics import GraphicsWindow
from shapes import Rectangle, Line

# Create the window.
win = GraphicsWindow()
canvas = win.canvas()

# Draw a rectangle.
rect = Rectangle(10, 10, 90, 60)
rect.setFill("light yellow")
rect.draw(canvas)

# Draw another rectangle.
rect.moveBy(rect.getWidth(), rect.getHeight())
rect.draw(canvas)

# Draw six lines of different colors.
colors = ["red", "green", "blue", "yellow", "magenta", "cyan"]
line = Line(10, 150, 300, 150)
for i in range(5) :
    line.setColor(colors[i])
    line.draw(canvas)
    line.moveBy(10, 10)
win.wait()
```

## 10.6.3 图形组

> 图形组包含一起绘制和移动的图形。

层次图中所示的 Group 子类实际上并不绘制几何图形。相反，它是一个图形容器。Group 类可用于将基本几何图形分组以创建复杂图形。例如，假设你使用一个矩形、一个表示门把手的圆和一个表示猫眼的圆来构建一扇门。这三个组件可以存储在一个 Group 中，其中各个图形的位置是相对于组的位置定义的。这样，整个组可以移动到不同的位置，而无需移动每个单独的图形。创建后，可以通过单次调用其 draw 方法来绘制整个组。此外，Group 可以存储其他组，因此你可以创建更复杂的场景。

当向 Group 对象添加新图形时，边界框的宽度和高度会扩大以围住新图形。图 10 说明了由三个图形组成的组的边界框。

要创建一个 Group，需提供其边界框左上角的坐标。该类定义了一个实例变量，用列表存储图形。

```python
class Group(GeometricShape) :
    ## Constructs the group with its bounding box positioned at (x, y).
    # @param x the x-coordinate of the upper-left corner of the bounding box
    # @param y the y-coordinate of the upper-left corner of the bounding box
    def __init__(self, x = 0, y = 0) :
        super().__init__(x, y)
        self._shapeList = []
```

![](img/750b92790cdabe8df976962ba8bc905d_567_0.png)

图 10 组的边界框

向组添加图形涉及多个步骤。首先，必须将图形追加到列表中：

```python
# Adds a shape to the group.
# @param shape the shape to be added
#
def add(self, shape) :
    self._shapeList.append(shape)
```

各个图形的位置是相对于组边界框左上角定义的。必须确保每个图形位于该点的下方和右侧。如果不是，则需要移动它。

```python
# Keep the shape within top and left edges of the bounding box.
if shape.getX() < 0 :
    shape.moveBy(-shape.getX(), 0)
if shape.getY() < 0 :
    shape.moveBy(0, -shape.getY())
```

组的宽度由组中任何成员的最右端确定。图形的最右端是 shape.getX() + shape.getWidth()。以下方法计算这些端点的最大值。

```python
def getWidth(self) :
    width = 0
    for shape in self._shapeList :
        width = max(width, shape.getX() + shape.getWidth())
    return width
```

组的高度（最底端）以同样的方式计算。

```python
def getHeight(self) :
    height = 0
    for shape in self._shapeList :
        height = max(height, shape.getY() + shape.getHeight())
    return height
```

将三个步骤合并的 add 方法的完整实现如下所示：

```python
# Adds a shape to the group.
# @param shape the shape to be added
#
def add(self, shape) :
    self._shapeList.append(shape)

# Keep the shape within top and left edges of the bounding box.
if shape.getX() < 0 :
    shape.moveBy(-shape.getX(), 0)
if shape.getY() < 0 :
    shape.moveBy(0, -shape.getY())
```

最后，整个组可以在画布上绘制。组中包含的图形是相对于其边界框左上角定义的。在绘制图形之前，必须将其移动到相对于组边界框左上角的位置。例如，如果矩形位于 (10, 5)，而组位于 (100, 25)，则矩形的左上角需绘制在 (110, 30) 位置。绘制图形后，必须将其移回其相对位置。

```python
# Draws all of the shapes on the canvas.
# @param canvas the graphical canvas on which to draw the shapes
def draw(self, canvas):
    for shape in self._shapeList:
        shape.moveBy(self.getX(), self.getY())
        shape.draw(canvas)
        shape.moveBy(-self.getX(), -self.getY())
```

为了说明 Group 子类的用法，我们重新设计了在 How To 2.2 中开发的 italianflag.py 程序。

### ch10/italianflag.py

```python
##
# This program draws two Italian flags using the geometric shape classes.
#
from graphics import GraphicsWindow
from shapes import Rectangle, Line, Group

# Define constants for the flag size.
FLAG_WIDTH = 150
FLAG_HEIGHT = FLAG_WIDTH * 2 // 3
PART_WIDTH = FLAG_WIDTH // 3

# Create the graphics window.
win = GraphicsWindow(300, 300)
canvas = win.canvas()

# Build the flag as a group shape.
flag = Group()
part = Rectangle(0, 0, PART_WIDTH, FLAG_HEIGHT)
part.setColor("green")
flag.add(part)

part = Rectangle(PART_WIDTH * 2, 0, PART_WIDTH, FLAG_HEIGHT)
part.setColor("red")
flag.add(part)

flag.addLine(PART_WIDTH, 0, PART_WIDTH * 2, 0)
flag.addLine(PART_WIDTH, FLAG_HEIGHT, PART_WIDTH * 2, FLAG_HEIGHT)

# Draw the first flag in the upper-left corner of the canvas.
flag.moveBy(10, 10)
flag.draw(canvas)

# Draw the second flag in the bottom-right corner of the canvas.
flag.moveBy(130, 180)
flag.draw(canvas)

win.wait()
```

![](img/750b92790cdabe8df976962ba8bc905d_569_0.png)

- 26. 假设 `oval` 类已使用构造函数 `__init__(self, x, y, width, height)` 进行设计，实现 `Circle` 类。
- 27. 如果我们想定义包装类 `Hexagon`，它应该从哪个超类派生？
- 28. 假设 Polygon 类有一个实例变量 `__vertexlist`，如工作示例 6.3 所示，如何实现 draw 方法？
- 29. 编写一个函数，接受一个图形和一个画布引用，绘制该图形，然后构建并以灰色绘制该图形的边界框。
- 30. 构建复杂图形时，可以使用 Group 作为超类定义新子类。定义 ItalianFlag 子类，使其成为一个组，用于从 italianflag.py 程序构建意大利国旗。

立即练习 现在你可以尝试本章末尾的练习：R10.9、P10.11。

## 章节摘要

### 解释继承、超类和子类的概念。

- 子类从超类继承数据和行为。
- 你始终可以使用子类对象来代替超类对象。

![](img/750b92790cdabe8df976962ba8bc905d_570_0.png)

### 在 Python 中实现子类。

- 子类继承其未重写的所有方法。
- 子类可以通过提供新实现来重写超类方法。
- 类头中括号内的类名表明该类继承自超类。

![](img/750b92790cdabe8df976962ba8bc905d_570_1.png)

### 了解如何以及何时调用超类构造函数。

- 超类负责定义其自身的实例变量。
- 子类构造函数必须显式调用超类构造函数。
- 使用 super 函数调用超类构造函数。

### 实现重写超类方法的方法。

- 重写方法可以扩展或替换超类方法的功能。
- 使用 super 函数调用超类方法。

### 使用多态处理相关类型的对象。

![](img/750b92790cdabe8df976962ba8bc905d_570_2.png)

- 当需要超类引用时，可以使用子类引用。
- 多态（“具有多种形态”）允许我们操作共享一组任务的对象，即使这些任务以不同的方式执行。
- 抽象方法是未指定实现的方法。





## 使用继承设计形状层次结构。

![](img/750b92790cdabe8df976962ba8bc905d_571_0.png)

- GeometricShape 类提供所有形状共有的方法。
- GeometricShape 的每个子类都必须重写 draw 方法。
- 形状类的构造函数必须初始化其左上角的坐标。
- 每个形状子类都必须重写计算宽度和高度的方法。
- Group 包含一起绘制和移动的形状。

## 复习问题

### R10.1 在下列每对类中识别超类和子类。
- a. Employee, Manager
- b. GraduateStudent, Student
- c. Person, Student
- d. Employee, Professor
- e. BankAccount, CheckingAccount
- f. Vehicle, Car
- g. Vehicle, Minivan
- h. Car, Minivan
- i. Truck, Vehicle

### R10.2 考虑一个用于管理小型家电商店库存的程序。为什么设置超类 SmallAppliance 及其子类 Toaster、CarVacuum、TravelIron 等并没有用？

### R10.3 ChoiceQuestion 类从其超类继承了哪些方法？它重写了哪些方法？它添加了哪些方法？

### R10.4 How To 10.1 中的 SavingsAccount 类从其超类继承了哪些方法？它重写了哪些方法？它添加了哪些方法？

### R10.5 列出 How To 10.1 中 CheckingAccount 对象的实例变量。

### R10.6 绘制一个继承图，显示这些类之间的继承关系。
- Person
- Employee
- Student
- Instructor
- Classroom
- object

### R10.7 在面向对象的交通模拟系统中，我们有下列类。绘制一个继承图，显示这些类之间的关系。
- Vehicle
- Car
- Truck
- Sedan
- Coupe
- PickupTruck
- SportUtilityVehicle
- Minivan
- Bicycle
- Motorcycle

### R10.8 你会在下列类之间建立什么继承关系？
- Student
- Professor
- TeachingAssistant
- Employee
- Secretary
- DepartmentChair
- Janitor
- Seminar-Speaker
- Person
- Course
- Seminar
- Lecture
- ComputerLab

### R10.9 图 8 类层次结构中的 Rectangle 类被定义为 GeometricShape 超类的子类。但矩形只是多边形的一个特殊版本。请将 Rectangle 类定义并实现为 Polygon 类的子类，而不是 GeometricShape 超类的子类。假设 Polygon 类的实现如练习 P10.11 所示。

### R10.10 解释多态在 Group 类 draw 方法中的作用。

### R10.11 可以将 Group 对象添加到另一个 Group 对象中吗？为什么或为什么不？

### R10.12 如果将 Group 对象添加到它自身会发生什么？

### R10.13 向 Line 类添加两个访问器方法 getStartPoint 和 getEndPoint，分别返回包含线段起点或终点 x 坐标和 y 坐标的元组。

### R10.14 GeometricShape 类定义了 _fill 和 _outline 实例变量，用于指定绘制形状所用的颜色。但未定义访问这些值的方法。请在 GeometricShape 层次结构中适当地定义访问器方法 getFill 和 getOutline。提示：如果某个形状类不使用一种或两种颜色，则该类的实例不应返回填充或轮廓值。

## 编程练习

### P10.1 向第 10.1 节的问题层次结构中添加一个 NumericQuestion 类。如果响应与预期答案的差异不超过 0.01，则接受该响应为正确。

### P10.2 向第 10.1 节的问题层次结构中添加一个 FillInQuestion 类。此类问题由一个字符串构建，字符串中包含用 __ 包围的答案，例如 "The inventor of Python was __Guido van Rossum."。问题应显示为 The inventor of Python was ______

### P10.3 修改 Question 类的 checkAnswer 方法，使其不考虑大小写字符。例如，响应 "GUIDO van Rossum" 应与答案 "Guido van Rossum" 匹配。

### P10.4 向第 10.1 节的问题层次结构中添加一个 AnyCorrectChoiceQuestion 类，该类允许多个正确选项。受访者应提供任意一个正确选项。答案字符串应包含所有正确选项，用空格分隔。在问题文本中提供说明。

### P10.5 向第 10.1 节的问题层次结构中添加一个 MultiChoiceQuestion 类，该类允许多个正确选项。受访者应提供所有正确选项，用空格分隔。在问题文本中提供说明。

### P10.6 向 Question 超类添加一个 addText 方法，并提供一个不同的 ChoiceQuestion 实现，该实现调用 addText 而不是存储选项列表。

### P10.7 为 Question 和 ChoiceQuestion 类提供 __repr__ 方法。

### P10.8 实现一个超类 Person。创建两个类 Student 和 Instructor，它们继承自 Person。一个人有姓名和出生年份。一个学生有专业，一个教师有薪水。为所有类编写类声明、构造函数和 __repr__ 方法。提供一个测试程序来测试这些类和方法。

### P10.9 创建一个带有姓名和薪水的 Employee 类。创建一个从 Employee 继承的 Manager 类。添加一个名为 department 的实例变量，用于存储字符串。提供一个 __repr__ 方法，打印经理的姓名、部门和薪水。创建一个从 Manager 继承的 Executive 类。为所有类提供适当的 __repr__ 方法。提供一个测试程序来测试这些类和方法。

### Graphics P10.10 带标签的点具有 x 坐标和 y 坐标以及一个字符串标签。提供 GeometricShape 的一个子类 LabeledPoint，带有构造函数 LabeledPoint(x, y, label) 和一个 draw 方法，该方法绘制一个小圆和标签文本。

### Graphics P10.11 实现 GeometricShape 类的 Polygon 子类。提供一个构造函数 __init__(self)，vertex(list)，其中顶点列表包含点的列表（每个点都是一个包含 x 坐标和 y 坐标的列表），如工作示例 6.3 所示。

### Graphics P10.12 实现 GeometricShape 类的 Polygon 子类，带有构造函数 __init__(self) 和方法 addVertex(self, x, y)。

### Graphics P10.13 实现练习 P10.11 中 Polygon 类的一个子类 RegularPolygon。

### Graphics P10.14 实现练习 P10.13 中 RegularPolygon 类的一个子类 Diamond。

### Graphics P10.15 实现练习 P10.11 中 Polygon 类的一个子类 Triangle。

### Graphics P10.16 Group 对象使用其边界框的左上角构造。但是，如果没有添加触及左边或上边的形状，则真实边界框可能更小。重新实现 Group 类，使构造函数接受一个锚点（不必是边界框的左上角）。所有添加的形状都相对于此锚点。重新实现 add 方法以更新边界框的左上角。请注意，在 add 方法中不再需要移动形状。

### Graphics P10.17 重新实现形状层次结构中的类，使左上角不在基类中存储，而是在每个子类中计算。

### Graphics P10.18 实现 Line 类的一个子类 Arrow。draw 方法应绘制线条以及端点处的两条短线（箭头尖端）。

### Graphics P10.19 实现 Line 类的一个子类 DashedLine。在构造函数中，提供每个划线的长度和划线之间间隙长度的参数。

### Graphics P10.20 向 GeometricShape 类添加一个 scale(factor) 方法，并为每个子类实现它。该方法应按给定因子缩放形状。例如，调用 shape.scale(0.5) 会使边界框缩小一半，并将左上角移动到原点的一半位置。

### Business P10.21 修改 How To 10.1 中的 CheckingAccount 类，使得超过三次免费月度交易的存款或取款将收取 1 美元的费用。放置用于



将手续费计算封装到一个单独的方法中，并在 deposit 和 withdraw 方法中调用它。

### Business P10.22
实现超类 `Appointment` 和子类 `Onetime`、`Daily` 和 `Monthly`。预约包含描述（例如，“看牙医”）和日期。编写一个方法 `occursOn(year, month, day)`，用于检查预约是否发生在该日期。例如，对于每月预约，必须检查日期是否匹配。然后用混合的预约填充 `Appointment` 对象列表。让用户输入一个日期，并打印出发生在该日期的所有预约。

![](img/750b92790cdabe8df976962ba8bc905d_574_0.png)

### Business P10.23
改进练习 P10.22 的预约簿程序。为用户提供添加新预约的选项。用户必须指定预约类型、描述和日期。

### Business P10.24
通过允许用户将预约数据保存到文件并从文件重新加载数据，改进练习 P10.22 和 P10.23 的预约簿程序。保存部分很简单：创建一个 `save` 方法。将类型、描述和日期保存到文件。加载部分不那么容易。首先确定要加载的预约类型，创建该类型的对象，然后调用 `load` 方法加载数据。

### Science P10.25
在本题中，你将建模一个由任意配置的电阻器组成的电路。提供一个带有 `getResistance` 方法的超类 `Circuit`。提供一个表示单个电阻器的子类 `Resistor`。提供子类 `Serial` 和 `Parallel`，它们各自包含一个 `Circuit` 对象列表。`Serial` 电路建模一系列电路，每个电路可以是单个电阻器或另一个电路。同样，`Parallel` 电路建模一组并联电路。例如，下面的电路是一个包含单个电阻器和一个 `Serial` 电路的 `Parallel` 电路：

![](img/750b92790cdabe8df976962ba8bc905d_574_1.png)

使用欧姆定律计算等效电阻。

### Science P10.26
下一页图中 (a) 部分显示了一个称为*放大器*的电路的符号表示。放大器的输入是电压 $v_i$；输出是电压 $v_o$。放大器的输出与输入成正比。比例常数称为放大器的“增益”。(b)、(c) 和 (d) 部分显示了三种特定类型放大器的原理图：*反相放大器*、*非反相放大器*和*分压放大器*。这三种放大器均由两个电阻器和一个运算放大器组成。每个放大器的增益值取决于其电阻值。特别是，反相放大器的增益 $g$ 由 $g = -\frac{R_2}{R_1}$ 给出。同样，非反相放大器和分压放大器的增益分别由 \( g = 1 + \frac{R_2}{R_1} \) 和 \( g = \frac{R_2}{R_1 + R_2} \) 给出。

![](img/750b92790cdabe8df976962ba8bc905d_575_0.png)

![](img/750b92790cdabe8df976962ba8bc905d_575_1.png)

![](img/750b92790cdabe8df976962ba8bc905d_575_2.png)

![](img/750b92790cdabe8df976962ba8bc905d_575_3.png)

编写一个 Python 程序，将放大器表示为超类，并将反相、非反相和分压放大器表示为子类。为子类提供两个方法：`getGain` 和 `getDescription`，后者返回标识放大器的字符串。每个子类都应有一个带有两个参数的构造函数，即放大器的电阻值。

子类需要重写超类的 `getGain` 和 `getDescription` 方法。

提供一个类，用于演示子类对电阻示例值均能正常工作。

谐振电路用于从其他竞争信号中选择信号（例如，广播电台或电视频道）。谐振电路由下图所示的频率响应特征。谐振频率响应由三个参数完全描述：谐振频率 \(\omega_o\)、带宽 \(B\) 和谐振频率处的增益 \(k\)。

![](img/750b92790cdabe8df976962ba8bc905d_575_4.png)

下图显示了两个简单的谐振电路。(a) 中的电路称为并联谐振电路。(b) 中的电路称为串联谐振电路。两个谐振电路均由一个电阻器（电阻为 R）、一个电容器（电容为 C）和一个电感器（电感为 L）组成。

![](img/750b92790cdabe8df976962ba8bc905d_576_0.png)

这些电路通过确定 R、C 和 L 的值来设计，使得谐振频率响应由指定的 $\omega_0$、B 和 k 值描述。并联谐振电路的设计方程为：

```
R = k, C = 1/BR, and L = 1/\omega_0^2 C
```

同样，串联谐振电路的设计方程为：

```
R = 1/k, L = R/B, and C = 1/\omega_0^2 L
```

编写一个 Python 程序，将 `ResonantCircuit` 表示为超类，并将 `SeriesResonantCircuit` 和 `ParallelResonantCircuit` 表示为子类。为超类提供三个实例变量，分别表示谐振频率响应的参数 $\omega_0$、B 和 k。超类应提供获取和设置每个变量的公共方法。超类还应提供一个 `display` 方法，用于打印谐振频率响应的描述。每个子类应提供一个设计相应谐振电路的方法。子类还应重写超类的 `display` 方法，以打印频率响应（$\omega_0$、B 和 k 的值）和电路（R、C 和 L 的值）的描述。所有类都应提供适当的构造函数。提供一个程序，用于演示子类均能正常工作。

```
class Airplane :
    ...
class Propeller(Airplane) :
    ...
class Jet(Airplane) :
    ...
class Airliner(Jet) :
    ...
class Executive(Jet) :
    ...
```

```
class SalariedEmployee(Employee) :
    def __init__(self, salary) :
        ...
```

```
class Manager(Employee) :
    def __init__(self) :
        super().__init__()
        self.bonus = 0
```

```
def __init__(self, salary) :
    super().__init__(self)
    self.setBaseSalary(salary)
```

_name_baseSalary_bonus

![](img/750b92790cdabe8df976962ba8bc905d_577_0.png)

_numberOfTires_plateNumber

该方法不允许访问超类的实例变量 `_text`。

self 引用的类型是 ChoiceQuestion。因此，将选择 ChoiceQuestion 的 display 方法，并且该方法会调用自身。

因为没有歧义。子类没有 setAnswer 方法。

```
def getName(self) :
    return "aa " + super().getName()
```

```
def Salary(self) :
    return super().getSalary() + self._bonus
```

因为 Base 类未定义 op3 方法，所以会引发 AttributeError 异常。

它打印 SubA。

它打印 SubB Base

语句 self.op2() 会导致对该方法自身的递归调用，且永不终止。

因为 SubB 类中 op2 方法的定义需要一个参数，而 op1 中对该方法的调用未提供参数，所以会引发 TypeError 异常。

```
class Circle(Oval) :
    def __init__(self, x, y, diameter) :
        super().__init__(x, y, diameter, diameter)
```

RegularPolygon

```
def draw(self, canvas) :
    super().draw(self, canvas)
    last = len(self.vertexList) - 1
    for i in range(last) :
        start = self.vertexList[i]
        end = self.vertexList[i + 1]
        canvas.drawLine(start[0], start[1], end[0], end[1])
    start = self.vertexList[last]
    end = self.vertexList[0]
    canvas.drawLine(start[0], start[1], end[0], end[1])
```

```
def drawWithBounds(shape, canvas) :
    shape.draw(canvas)
    bounds = Rectangle(shape.getX(), shape.getY(), shape.getWidth(), shape.getHeight())
    bounds.setOutline("gray")
    bounds.draw(canvas)
```

```
class ItalianFlag(Group) :
    def __init__(self, width, height) :
        super().__init__()
        partWidth = width / 3
        part = Rectangle(0, 0, partWidth, height)
        self.setColor("green")
        self.add(part)
        part = Rectangle(partWidth * 2, 0, partWidth, height)
        self.setColor("red")
        self.add(part)
        self.add(Line(partWidth, 0, partWidth * 2, 0))
        self.add(Line(partWidth, height, partWidth * 2, height))
```





# 第11章

### 递归

![](img/750b92790cdabe8df976962ba8bc905d_578_0.png)

### 本章目标

- 学会“递归思考”
- 能够使用递归辅助函数
- 理解递归与迭代的关系
- 理解何时使用递归会影响算法效率
- 分析用递归比用迭代容易得多的问题
- 使用互递归处理具有递归结构的数据

### 本章内容

- 11.1 再探三角形数 556
- 11.2 问题求解：递归思考 560
- 11.3 递归辅助函数 565
- 11.4 递归的效率 566
- 11.5 排列 571
- 11.6 回溯 575
- 11.7 互递归 583

![](img/750b92790cdabe8df976962ba8bc905d_579_0.png)

递归方法是一种将复杂计算问题分解为更简单（通常更小）问题的强大技术。“递归”一词指的是在求解问题的过程中，相同的计算会重复出现或多次发生。递归通常是思考问题最自然的方式，而且有些计算如果不使用递归就非常难以完成。本章将向你展示简单和复杂的递归示例，并教你如何“递归思考”。

### 11.1.1 再探三角形数

第5章包含编写递归函数的简单介绍——递归函数是指使用更简单的输入调用自身的函数。在第5章中，你学习了如何打印如下三角形图案：

```
[]
[]
[] []
[] [] []
```

关键观察是：如果你知道如何打印蓝色显示的较小三角形图案，那么你就可以打印给定边长的三角形图案。

在本节中，我们将稍微修改示例，并使用递归来计算边长为n的三角形的面积，假设每个[]正方形的面积为1。这个值有时被称为第n个三角形数。例如，从上面的三角形可以看出，第三个三角形数是6，第四个三角形数是10。

如果三角形的边长为1，则三角形由一个正方形组成，其面积为1。让我们先处理这种情况：

```
def triangleArea(sideLength) :
    if sideLength == 1 :
        return 1
    ...
```

要处理一般情况，假设你知道较小彩色三角形的面积。那么你可以轻松地将较大三角形的面积计算为

```
area = smallerArea + sideLength
```

![](img/750b92790cdabe8df976962ba8bc905d_579_1.png)

使用与本节中描述的相同的方法，你可以计算玛雅金字塔的体积。

如何获取较小的面积？调用triangleArea函数！

```
smallerSideLength = sideLength - 1
smallerArea = triangleArea(smallerSideLength)
```

现在我们可以完成triangleArea函数了：

```
def triangleArea(sideLength) :
   if sideLength == 1 :
      return 1
   smallerSideLength = sideLength - 1
   smallerArea = triangleArea(smallerSideLength)
   area = smallerArea + sideLength
   return area
```

> 递归计算通过使用具有更简单输入的同一问题的解来解决问题。

下面是计算边长为4的三角形面积时发生情况的示例。

- triangleArea函数执行时，参数变量sideLength设置为4。
- 它将smallerSideLength设置为3，并用参数smallerSideLength调用triangleArea。
- 该函数调用有自己的参数和局部变量集。其sideLength参数变量为3，并将其smallerSideLength变量设置为2。
- triangleArea函数再次被调用，现在参数为2。
- 在该函数调用中，sideLength为2，smallerSideLength为1。
- triangleArea函数以参数1被调用。
- 该函数调用返回1。
- 返回值存储在smallerArea中，函数返回smallerArea + sideLength = 1 + 2 = 3。
- 在这一级别，smallerArea设置为3，函数返回smallerArea + sideLength = 3 + 3 = 6。
- 函数将smallerArea设置为6，并返回smallerArea + sideLength = 6 + 4 = 10。

如你所见，函数多次调用自身，参数越来越简单，直到达到一个非常简单的情况。然后递归函数调用一个接一个地返回。

虽然理解这种递归调用模式是件好事，但大多数人在设计或理解递归解决方案时，并不觉得思考调用模式很有帮助。相反，再看一遍triangleArea函数。第一部分非常容易理解。如果边长为1，那么面积当然是1。下一部分同样合理。计算较小三角形的面积。不要担心它如何工作——将函数视为黑盒，并简单地假设你会得到正确答案。那么较大三角形的面积显然是较小面积与边长之和。

当一个函数不断调用自身时，你可能会想知道如何确定调用最终会结束。需要满足两个条件：

- 每次递归调用都必须以某种方式简化计算。
- 必须有特殊情况（有时称为基例）来直接处理最简单的计算。

> 要使递归终止，必须为最简单的值提供特殊情况。

triangleArea函数使用越来越小的边长值再次调用自身。最终边长必须达到1，并且有针对边长为1的三角形计算面积的特殊情况。因此，triangleArea函数总是会成功。

实际上，你必须小心。当你计算边长为-1的三角形面积时会发生什么？它会计算边长为-2的三角形面积，进而计算边长为-3的三角形面积，以此类推。为了避免这种情况，你应该向triangleArea函数添加一个条件：

```
if sideLength <= 0 :
   return 0
```

计算三角形数并不真正需要递归。三角形的面积等于求和

1 + 2 + 3 + ... + sideLength

当然，我们可以编写一个简单的循环：

```
area = 0.0
for i in range(1, sideLength + 1) :
   area = area + i
```

许多简单的递归可以计算为循环。然而，更复杂递归（例如示例11.1和第11.5节中的递归）的循环等价形式可能非常难以理解。

实际上，在这种情况下，你甚至不需要循环来计算答案。前n个整数的和可以计算为

1 + 2 + ... + n = n * (n + 1) / 2

因此，面积可以简单地计算为

```
area = sideLength * (sideLength + 1) / 2
```

因此，解决这个问题既不需要递归也不需要循环。递归解决方案旨在作为后续章节的“热身”。

### ch11/trianglenumbers.py

```
##
# This program computes a triangle number using recursion.
#
def main() :
   area = triangleArea(10)
   print("Area:", area)
   print("Expected: 55")
## Computes the area of a triangle with a given side length.
# @param sideLength the side length of the triangle base
# @return the area
def triangleArea(sideLength) :
   if sideLength <= 0 :
      return 0
   if sideLength == 1 :
      return 1
   smallerSideLength = sideLength - 1
   smallerArea = triangleArea(smallerSideLength)
   area = smallerArea + sideLength
   return area
# Start the program.
main()
```

### 程序运行

| Area: 55 |
| Expected: 55 |

![](img/750b92790cdabe8df976962ba8bc905d_582_0.png)

- 1. 为什么`triangleArea`函数最终版本中的语句`if sideLength == 1 : return 1`是不必要的？

- 2. 你将如何修改程序以递归计算正方形的面积？

- 3. 在某些文化中，包含数字8的数字是幸运数字。下面试图测试一个数字是否为幸运数字的函数有什么问题？
```
def isLucky(number) :
    lastDigit = number % 10
    if lastDigit == 8
        return True
    else :
        return isLucky(number // 10) # Test the number without the last digit.
```

- 4. 为了计算2的幂，你可以取下一个更低的幂并将其加倍。例如，如果你想计算$2^{11}$并且你知道$2^{10} = 1024$，那么$2^{11} = 2 \times 1024 = 2048$。编写一个基于此观察的递归函数`pow2(n)`。

- 5. 考虑以下递归函数：
```
def mystery(n) :
    if n < 0 :
        return 0
    else :
        smaller = n - 1
        return mystery(smaller) + n * n
```
`mystery(4)`是多少？

### 实践练习

现在你可以尝试本章末尾的这些练习：P11.1、P11.2、P11.10。

### 常见错误11.1

#### 无限递归

![](img/750b92790cdabe8df976962ba8bc905d_582_1.png)

常见的编程错误是无限递归：一个函数一遍又一遍地调用自身，没有尽头。计算机需要为每个调用分配一些内存用于簿记。经过一定数量的调用后，为此目的可用的所有内存都被耗尽。你的程序会关闭并报告“栈溢出”。

无限递归要么是因为参数没有变得更简单，要么是因为缺少特殊的终止情况。例如，假设`triangleArea`函数被允许计算边长为0的三角形的面积。如果没有特殊测试，该函数将构建边长为-1、-2、-3等的三角形。





## 专题 11.1

### 使用对象的递归

如果你觉得函数调用自身令人困惑，那么下面的面向对象变体可能会有所帮助。让我们实现一个带有 getArea 方法的 Triangle 类：

```
class Triangle
    def __init__(self, sideLength):
        self._sideLength = sideLength
    ...
    def getArea(self):
        ...
```

我们先处理基本情况：

```
def getArea(self):
    if self._sideLength == 1:
        return 1
    ...
```

现在来看一般情况。假设已知较小三角形的面积，那么计算较大三角形的面积就很容易了，即 smallerArea + self._sideLength。

![](img/750b92790cdabe8df976962ba8bc905d_583_0.png)

我们如何得到较小的面积？直接问较小的三角形！

```
smallerTriangle = Triangle(self._sideLength - 1)
smallerArea = smallerTriangle.getArea()
area = smallerArea + self._sideLength
```

在这里，我们在不同的对象上调用 getArea 方法。对许多人来说，在这种情况下递归不那么令人惊讶。

本示例的代码位于 ch11/triangle.py 和 ch11/triangleTester.py 中。

## 11.2 问题求解：递归思维

第 5 章中的 How To 5.2 告诉你如何通过假装“其他人”会为更简单的输入解决问题，并专注于如何将更简单的解决方案转化为整个问题的解决方案，来递归地解决问题。

在本节中，我们将通过一个更复杂的问题来逐步讲解这些步骤：测试一个句子是否为回文——即一个字符串，当你反转所有字符后，它等于其自身。典型示例包括

- 一个人，一个计划，一个运河——巴拿马！
- 去挂上一片意大利香肠，我是一头千层面猪，当然，还有有史以来最古老的回文：
- 夫人，我是亚当

![](img/750b92790cdabe8df976962ba8bc905d_583_1.png)

如果你能识别出与原任务相似的子任务，递归思维就很容易。

在测试回文时，我们忽略大小写字母的区别，以及空格和标点符号。

我们想要实现以下 isPalindrome 函数：

```
# Tests whether a string is a palindrome.
# @param text a string that is being checked
# @return True if text is a palindrome, False otherwise
def isPalindrome(text):
...
```

### 步骤 1 考虑各种简化输入的方法。

在脑海中，专注于你想要解决的问题的特定输入或一组输入。思考如何简化输入，以便将同一问题应用于更简单的输入。

当你考虑更简单的输入时，可能只想从原始输入中移除少量内容——也许从字符串中移除一个或两个字符，或从几何图形中移除一小部分。但有时，将输入切成两半，然后看看为两个半部分解决问题意味着什么，更有用。

在回文测试问题中，输入是我们需要测试的字符串。你如何简化输入？这里有几种可能性：

- 移除第一个字符。
- 移除最后一个字符。
- 移除第一个和最后一个字符。
- 移除中间的一个字符。
- 将字符串切成两半。

这些更简单的输入都是回文测试的潜在输入。

### 步骤 2 将更简单输入的解决方案组合成原始问题的解决方案。

在脑海中，考虑你在步骤 1 中发现的更简单输入的解决方案。不要担心这些解决方案是如何获得的。只需相信解决方案是现成的。对自己说：这些是更简单的输入，所以其他人会为我解决问题。

现在思考如何将更简单输入的解决方案转化为你当前思考的输入的解决方案。也许你需要添加一个小量，可能与你为了得到更简单输入而切掉的量有关。也许你将原始输入切成两半，并为每个半部分都有了解决方案。那么你可能需要将两个解决方案相加，以得到整体的解决方案。

考虑回文测试输入简化的方法。将字符串切成两半似乎不是个好主意。如果你将

> "Madam, I'm Adam"

切成两半，你会得到两个字符串：

> "Madam, I"

和

> "m Adam"

第一个字符串不是回文。将输入切成两半并测试两半是否为回文似乎是一条死路。

最有希望的简化是移除第一个 *和* 最后一个字符。移除前面的 m 和后面的 a 得到

```
"adam, I'm Ada"
```

假设你可以验证较短的字符串是回文。那么 *当然* 原始字符串是回文——我们在前后放置了相同的字母。这非常有希望。如果一个单词满足以下条件，则它是回文：

- 第一个和最后一个字母匹配（忽略字母大小写），
  并且
- 移除第一个和最后一个字母后得到的单词是回文。

同样，不要担心测试如何对较短的字符串工作。它就是有效。

还有一种情况需要考虑。如果单词的第一个或最后一个字母不是字母怎么办？例如，字符串

```
"a man, a plan, a canal, Panama!"
```

以 ! 字符结尾，这与前面的 a 不匹配。但是在测试回文时，我们应该忽略非字母。因此，当最后一个字符不是字母但第一个是字母时，移除第一个和最后一个字符没有意义。这不是问题。只移除最后一个字符。如果较短的字符串是回文，那么在附加一个非字母后，它仍然是回文。如果第一个字符不是字母，同样的论点也适用。现在我们有一套完整的情况。

- 如果第一个和最后一个字符都是字母，则检查它们是否匹配。如果是，移除两者并测试较短的字符串。
- 否则，如果最后一个字符不是字母，移除它并测试较短的字符串。
- 否则，第一个字符不是字母。移除它并测试较短的字符串。

在所有三种情况下，你都可以使用更简单问题的解决方案来得出你问题的解决方案。

### 步骤 3 找到最简单输入的解决方案。

递归计算不断简化其输入。最终它会到达非常简单的输入。为了确保递归停止，你必须单独处理最简单的输入。为它们想出特殊解决方案，这通常非常容易。

但是，有时你会遇到处理 *退化* 输入（如空字符串、无面积的图形等）时的哲学问题。那么你可能想要调查一个稍大的输入，它会被归约为这样的平凡输入，并看看你应该为退化输入附加什么值，以便根据你在步骤 2 中发现的规则使用更简单的值时，能得出正确答案。

让我们来看看回文测试中最简单的字符串：

- 包含两个字符的字符串
- 包含单个字符的字符串
- 空字符串

对于包含两个字符的字符串，我们不需要想出特殊解决方案。步骤 2 仍然适用于这些字符串——要么移除其中一个字符，要么两个都移除。但是我们确实需要担心长度为 0 和 1 的字符串。在这些情况下，步骤 2 不适用。没有两个字符可移除。

空字符串是回文——从后往前读，它是同一个字符串。如果你觉得这太牵强，可以考虑字符串 "m"。根据步骤 2 中发现的规则，如果第一个和最后一个字符匹配，并且其余部分（即空字符串）也是回文，那么这个字符串就是回文。因此，将空字符串视为回文是合理的。

包含单个字母的字符串，例如 "I"，是回文。如果字符不是字母，例如 "!"，该怎么办？移除 ! 得到空字符串，它是回文。因此，我们得出结论：所有长度为 0 或 1 的字符串都是回文。

### 步骤 4 通过组合简单情况和归约步骤来实现解决方案。

现在你准备好实现解决方案了。为你在步骤 3 中考虑的简单输入创建单独的情况。如果输入不是最简单的情况之一，则实现你在步骤 2 中发现的逻辑。

以下是 isPalindrome 函数：

```
def isPalindrome(text):
    length = len(text)

    # Separate case for shortest strings.
    if length < 1:
        return True
    else:
        # Get first and last characters, converted to lowercase.
        first = text[0].lower()
        last = text[length - 1].lower()

        if first.isalpha() and last.isalpha():
            # Both are letters.
            if first == last:
                # Remove both first and last character.
                shorter = text[1 : length - 1]
                return isPalindrome(shorter)
            else:
                return False
        elif not last.isalpha():
            # Remove last character.
            shorter = text[0 : length - 1]
            return isPalindrome(shorter)
        else:
            # Remove first character.
            shorter = text[1 : length]
            return isPalindrome(shorter)
```

![](img/750b92790cdabe8df976962ba8bc905d_586_0.png)

- 6. 考虑从字符串中移除所有标点符号的任务。我们如何将字符串分解为可以递归处理的较小字符串？
- 7. 在一个从字符串中移除所有标点符号的递归函数中，我们决定移除最后一个字符，然后递归处理其余部分。你如何组合结果？
- 8. 在从字符串中移除标点符号时，如何找到最简单输入的解决方案？





9. 提供一个递归函数的伪代码，用于从字符串中删除标点符号，使用自检 6–8 的答案。

**练习** 现在你可以尝试本章末尾的这些练习：R11.3、P11.3、P11.6。

## 已解示例 11.1 查找文件

![](img/750b92790cdabe8df976962ba8bc905d_587_0.png)

**问题陈述** 你的任务是打印目录树中所有以给定扩展名结尾的文件名。

目录树的顶层称为根目录。此目录的“子项”可以是文件或子目录。每个子目录的子项也可以是文件或子目录。你需要打印根目录中以及所有具有所需扩展名的子目录中的所有文件。

Python 中有一个库函数可以列出目录中的所有子项。由于其中一些子项本身可能是目录，我们自然会想到递归算法。

![](img/750b92790cdabe8df976962ba8bc905d_587_1.png)

### 步骤 1 考虑简化输入的各种方法。

我们的问题有两个输入：目录名和扩展名。显然，操作扩展名没有任何好处。但是，有一种明显的方法可以切分目录树：

- 考虑目录树根层级中的所有子项。
- 如果子项是目录，以同样的方式检查该目录。
- 如果子项是文件，检查它是否具有所需的扩展名。

### 步骤 2 将更简单输入的解决方案组合为原问题的解决方案。

我们只需打印找到的文件，因此没有任何结果需要组合。

如果我们被要求生成找到的文件列表，我们会将根目录中的所有匹配项放入一个列表，并将子目录中的所有结果添加到同一个列表中。

### 步骤 3 找到最简单输入的解决方案。

最简单的输入是一个不是目录的文件。在这种情况下，我们只需检查它是否以给定的扩展名结尾，如果是，则打印它。

### 步骤 4 通过组合简单情况和归约步骤来实现解决方案。

在我们的例子中，归约步骤只是查看文件和子目录：

```
For each child of dir
  If the child is a directory
    Recursively find files with the same extension in the child.
  Else if the name of child ends in the extension
    Print the name.
```

要在 Python 中解决此任务，你需要知道标准 Python 库中提供的几个函数。`listdir` 函数（定义在 `os` 模块中）接受目录路径（例如 `/home/myname/pythonforeveryone`），并返回给定目录中每个文件和目录的名称列表。这些是简单的名称，例如 `ch01` 或 `hello.py`。

要将简单名称转换为完整路径名，我们使用 `join` 函数并将名称与父目录的路径组合。结果是一个完整的路径，例如 `/home/myname/pythonforeveryone/ch01`。最后，`isdir` 函数接受这样的路径字符串并确定它是否是目录名。（`join` 和 `isdir` 函数定义在 `os.path` 模块中。）以下是 Python 中的 `find` 函数：

```
### Prints all files whose names end in a given extension.
### @param dir the starting directory
### @param extension a file extension (such as ".py")
###
def find(dir, extension) :
    for f in listdir(dir) :
        child = join(dir, f)
        if isdir(child) :
            find(child, extension)
        elif child.endswith(extension) :
            print(child)
```

完整解决方案请参见 ch11/filefinder.py。

## 11.3 递归辅助函数

有时，对原问题做一点小改动，更容易找到递归解决方案。

有时，稍微改变原问题，更容易找到递归解决方案。然后，可以通过调用递归辅助函数来解决原问题。

这是一个典型示例：考虑第 11.2 节中的回文测试。在每一步构建新字符串对象有点低效。与其测试整个句子是否是回文，不如检查子字符串是否是回文：

```
### Recursively tests whether a substring is
### a palindrome.
### @param text a string that is being checked
### @param start the index of the first character of the substring
### @param end the index of the last character of the substring
### @return True if the substring is a palindrome
###
def substringIsPalindrome(text, start, end) :
    # Separate case for substrings of length 0 and 1.
    if start >= end :
        return True
    else :
        # Get first and last characters, converted to lowercase.
        first = text[start].lower()
        last = text[end].lower()
    if first.isalpha() and last.isalpha() :
        if first == last :
            # Test substring that doesn't contain the matching letters.
            return substringIsPalindrome(text, start + 1, end - 1)
        else :
            return False
    elif not first.isalpha() :
        # Test substring that doesn't contain the last character.
        return substringIsPalindrome(text, start, end - 1)
    else :
        # Test substring that doesn't contain the first character.
        return substringIsPalindrome(text, start + 1, end)
```

![](img/750b92790cdabe8df976962ba8bc905d_588_0.png)

有时，可以通过将任务交给递归辅助函数来解决。

你仍然应该提供一个解决整个问题的函数——你的函数的用户不应该知道子字符串位置的技巧。只需用测试整个字符串的位置调用辅助函数：

```
def isPalindrome(text) :
    return substringIsPalindrome(text, 0, len(text) - 1)
```

请注意，这次调用不是递归函数调用。isPalindrome 函数调用辅助函数 substringIsPalindrome。每当解决与原问题等效但更适合递归解决的递归问题更容易时，就使用递归辅助函数技术。有关使用子字符串版本回文函数的完整程序，请参见源代码中的 ch11/palindrome2.py。

![](img/750b92790cdabe8df976962ba8bc905d_589_0.png)

- 10. 为什么为 isPalindrome 函数和递归辅助函数使用不同的名称？
- 11. 递归 substringIsPalindrome 函数何时停止调用自身？
- 12. 要计算列表中值的总和，将第一个值与剩余值的总和相加，并递归计算。设计一个递归辅助函数来解决此问题。
- 13. 如何编写不需要辅助函数的递归函数 def sum(aList)？为什么这样效率较低？

**练习** 现在你可以尝试本章末尾的这些练习：P11.4、P11.7、P11.11。

## 11.4 递归的效率

如你在本章中所见，递归可以是实现复杂算法的强大工具。另一方面，递归可能导致执行效率低下的算法。在本节中，我们将分析递归何时有益、何时效率低下的问题。

考虑斐波那契数列：由以下方程定义的一组数字

```
f1 = 1
f2 = 1
fn = fn-1 + fn-2
```

在大多数情况下，迭代和递归方法的效率可比。

![](img/750b92790cdabe8df976962ba8bc905d_590_0.png)

也就是说，数列中的每个值都是前两个值之和。该数列的前十个项是

1, 1, 2, 3, 5, 8, 13, 21, 34, 55

很容易无限地扩展这个数列。只需不断追加数列中最后两个值的和。例如，下一项是 34 + 55 = 89。

我们希望编写一个函数，用于计算任意 n 值的 $f_n$。这里我们直接将定义转换为递归函数：

ch11/recursivefib.py

```
##
# This program computes Fibonacci numbers using a recursive function.
#
def main() :
    n = int(input("Enter n: "))
    for i in range(0, n + 1) :
        f = fib(i)
        print("fib(%d) = %d" % (i, f))

# Computes a Fibonacci number.
# @param n an integer
# @return the nth Fibonacci number

def fib(n) :
    if n <= 2 :
        return 1
    else :
        return fib(n - 1) + fib(n - 2)

# Start the program.
main()
```

程序运行

```
Enter n: 50
fib(0) = 1
fib(1) = 1
fib(2) = 1
fib(3) = 2
fib(4) = 3
fib(5) = 5
fib(6) = 8
fib(7) = 13
...
fib(50) = 12586269025
```




这当然很简单，函数也能正确工作。但运行测试程序时，请仔细观察输出。最初几次调用 fib 函数都很快。不过，对于较大的值，程序在输出之间会暂停惊人地长的时间。这说不通。就算拿着笔、纸和袖珍计算器，你也能很快算出这些数字，所以电脑不应该花那么长时间。

要看清问题，让我们在函数中插入跟踪消息：

### ch11/recursivefibtrace.py

```
1 ##
2 # This program prints trace messages that show how often the
3 # recursive function for computing Fibonacci numbers calls itself.
4 #
5
6 def main() :
7     n = int(input("Enter n: "))
8     for i in range(1, n + 1) :
9         f = fib(i)
10        print("fib(%d) = %d" % (i, f))
11
12 ## Computes a Fibonacci number.
13 # @param n an integer
14 # @return the nth Fibonacci number
15
16 def fib(n) :
17     print("Entering fib: n =", n)
18     if n <= 2 :
19         f = 1
20     else :
21         f = fib(n - 1) + fib(n - 2)
22     print("Exiting fib: n =", n, "return value =", f)
23     return f
24
25 # Start the program.
26 main()
```

### 程序运行

```
Enter n: 6
Entering fib: n = 6
Entering fib: n = 5
Entering fib: n = 4
Entering fib: n = 3
Entering fib: n = 2
Exiting fib: n = 2 return value = 1
Entering fib: n = 1
Exiting fib: n = 1 return value = 1
Exiting fib: n = 3 return value = 2
Entering fib: n = 2
Exiting fib: n = 2 return value = 1
Exiting fib: n = 4 return value = 3
Entering fib: n = 3
Entering fib: n = 2
Exiting fib: n = 2 return value = 1
Entering fib: n = 1
Exiting fib: n = 1 return value = 1
Exiting fib: n = 3 return value = 2
Exiting fib: n = 5 return value = 5
Entering fib: n = 4
Entering fib: n = 3
Entering fib: n = 2
Exiting fib: n = 2 return value = 1
Exiting fib: n = 1
Exiting fib: n = 1 return value = 1
Exiting fib: n = 3 return value = 2
Entering fib: n = 2
Exiting fib: n = 2 return value = 1
Entering fib: n = 4
Exiting fib: n = 4 return value = 3
Exiting fib: n = 6 return value = 8
fib(6) = 8
```

图 1 显示了计算 fib(6) 的递归调用模式。现在很明显，为什么函数要花这么长时间了。它一遍又一遍地计算相同的值。例如，计算 fib(6) 会调用两次 fib(4) 和三次 fib(3)。这与我们用铅笔和纸进行的计算非常不同。在那里，我们只需记下计算出的值，将最后两个值相加得到下一个值，直到达到所需的条目；序列中的任何值都不会被计算两次。

![](img/750b92790cdabe8df976962ba8bc905d_592_0.png)

图 1 递归 Fib 函数的调用模式

如果我们模仿铅笔和纸的过程，那么就会得到以下程序：

### ch11/loopfib.py

```
##
# This program computes Fibonacci numbers using an iterative function.
#
def main() :
    n = int(input("Enter n: "))
    for i in range(1, n + 1) :
        f = fib(i)
        print("fib(%d) = %d" % (i, f))
## Computes a Fibonacci number.
# @param n an integer
# @return the nth Fibonacci number
#
def fib(n) :
    if n <= 2 :
        return 1
    else :
        olderValue = 1
        oldValue = 1
        newValue = 1
        for i in range(3, n + 1) :
            newValue = oldValue + olderValue
            olderValue = oldValue
            oldValue = newValue

    return newValue

# Start the program.
main()
```

### 程序运行

```
Enter n: 50
fib(1) = 1
fib(2) = 1
fib(3) = 2
fib(4) = 3
fib(5) = 5
fib(6) = 8
fib(7) = 13
fib(8) = 21
...
fib(50) = 12586269025
```

这个函数运行 *快得多* 比递归版本。
在这个 fib 函数的示例中，递归解决方案很容易编程，因为它完全遵循数学定义，但运行速度远慢于迭代解决方案，因为它多次计算了许多中间结果。

你总是能通过将递归解决方案改为循环来加速吗？经常，迭代和递归解决方案的性能基本相同。
例如，这是回文测试的一个迭代解决方案：

```
def isPalindrome(text) :
    start = 0
    end = len(text) - 1
    while start < end :
        first = text[start].lower()
        last = text[end].lower()
        if first.isalpha() and last.isalpha() :
            if first == last :
                start = start + 1
                end = end - 1
            else :
                return False
        if not last.isalpha() :
            end = end - 1
        if not first.isalpha() :
            start = start + 1

    return True
```

这个解决方案保留两个索引变量：start 和 end。第一个索引从字符串开头开始，每当匹配到一个字母或忽略了一个非字母时，就会向前推进。第二个索引从字符串末尾开始，向开头移动。当两个索引变量相遇时，迭代停止。

迭代和递归的运行速度大致相同。如果一个回文有 n 个字符，迭代执行循环的次数在 n/2 到 n 次之间，具体取决于有多少个字符是字母，因为每一步都会移动一个或两个索引变量。同样，递归解决方案调用自身的次数也在 n/2 到 n 次之间，因为每一步会移除一个或两个字符。

在这种情况下，迭代解决方案往往快一点，因为每个递归函数调用都需要一定的处理器时间。原则上，如果递归函数调用遵循简单模式，聪明的编译器可以避免它们，但 Python 的编译器不这样做。从这个角度来看，迭代解决方案更可取。

> 在许多情况下，递归解决方案更容易理解和正确实现，而这也可以是一个迭代解决方案。

然而，许多问题的递归解决方案比其迭代对应物更容易理解和正确实现。有时根本没有明显的迭代解决方案——请参见下一节中的示例。递归解决方案具有一定的优雅和思想经济性，使其更具吸引力。正如计算机科学家（也是 PostScript 图形描述语言 GhostScript 解释器的创建者）L. Peter Deutsch 所说：“迭代是人类的，递归是神圣的。”

![](img/750b92790cdabe8df976962ba8bc905d_594_0.png)

- 14. 递归计算三角数（如第 11.1 节所示）更快，还是使用计算 1 + 2 + 3 + ... + width 的循环更快？
- 15. 你可以使用循环计算阶乘函数，使用定义 n! = 1 x 2 x ... x n，或者使用递归，使用定义 0! = 1 和 n! = (n - 1)! x n。在这种情况下，递归方法效率低下吗？
- 16. 要计算列表中值的总和，你可以将列表从中间分开，递归计算两半的和，然后将结果相加。将此算法的性能与添加值的循环进行比较。

立即练习 现在你可以尝试本章末尾的这些练习：R11.7、R11.9、P11.5、P11.25。

## 11.5 排列

> 字符串的排列可以通过递归比通过循环更自然地获得。

在本节中，我们将研究一个更复杂的递归示例，使用简单循环编程会比较困难。（如练习 P11.15 所示，可以避免递归，但得到的解决方案相当复杂，而且并不更快）。我们将设计一个函数，列出字符串的所有排列。排列只是字符串中字母的重新排列。

![](img/750b92790cdabe8df976962ba8bc905d_595_0.png)

例如，字符串 "eat" 有六个排列（包括原字符串本身）：

```
"eat"
"eta"
"aet"
"ate"
"tea"
"tae"
```

现在我们需要一种递归生成排列的方法。考虑字符串 "eat"。让我们简化问题。首先，我们将生成所有以字母 "e" 开头的排列，然后是以 "a" 开头的排列，最后是以 "t" 开头的排列。如何生成以 "e" 开头的排列？我们需要知道子串 "at" 的排列。但这与生成所有排列是同一个问题，只是输入更简单，即较短的字符串 "at"。因此，我们可以使用递归。生成子串 "at" 的排列。它们是

```
"at"
"ta"
```

对于该子串的每个排列，在前面加上字母 "e"，即可得到以 "e" 开头的 "eat" 的排列，即

```
"eat"
"eta"
```

现在让我们关注以 "a" 开头的 "eat" 的排列。我们需要生成剩余字母 "et" 的排列。它们是：

```
"et"
"te"
```

我们在字符串前面加上字母 "a"，得到

```
"aet"
"ate"
```

我们以同样的方式生成以 "t" 开头的排列。

这就是想法。实现相当直接。在 permutations 函数中，我们遍历要排列的单词中的所有位置。对于每个位置，我们计算移除第 i 个字母后得到的较短单词：

```
shorter = word[:i] + word[i + 1 :]
```

我们计算较短单词的排列：

```
shorterPermutations = permutations(shorter)
```

最后，我们将移除的字母添加到较短单词所有排列的前面。

```
for s in shorterPermutations :
    result.append(word[i] + s)
```

一如既往，我们需要为最简单的字符串提供特殊情况。最简单的字符串是空字符串，它只有一个排列——它自身。

以下是完整程序：

### ch11/permutations.py

```
1 ##
2 # This program computes permutations of a string.
3 #
```




## 程序运行

```python
def main() :
    for string in permutations("eat") :
        print(string)

# Gets all permutations of a given word.
# @param word the string to permute
# @return a list of all permutations
#
def permutations(word) :
    result = []

    # The empty string has a single permutation: itself.
    if len(word) == 0 :
        result.append(word)
        return result
    else :
        # Loop through all character positions.
        for i in range(len(word)) :
            # Form a shorter word by removing the ith character.
            shorter = word[:i] + word[i + 1 :]

            # Generate all permutations of the simpler word.
            shorterPermutations = permutations(shorter)

            # Add the removed character to the front of each permutation
            # of the simpler word.
            for string in shorterPermutations :
                result.append(word[i] + string)

    # Return all permutations
    return result

# Start the program.
main()
```

```
eat
eta
aet
ate
tea
tae
```

比较 permutations.py 和 triangle.py 程序。它们的工作原理相同。当处理更复杂的输入时，它们先针对更简单的输入解决问题，然后将更简单输入的结果与额外工作相结合，以得出更复杂输入的结果。只要你只在那个层面上思考解决方案，这个过程背后其实并没有什么特别的复杂性。然而，幕后，更简单的输入会创造出更简单的输入，进而创造出另一个简化版本，如此循环，直到某个输入变得非常简单，以至于无需进一步帮助就能得出结果。思考这个过程很有趣，但也可能令人困惑。重要的是，你可以专注于那个重要的层面——从稍微简单的问题中组合出解决方案，而忽略简单问题本身也使用递归来获得其结果这一事实。

- 17. 四字母单词 beat 的所有排列是什么？
- 18. 排列生成器的递归在空字符串处停止。什么简单的修改可以使递归在长度为 0 或 1 的字符串处停止？
- 19. 为什么为排列生成器开发迭代解决方案并不容易？

现在你可以尝试本章末尾的这些练习：P11.12、P11.13、P11.14。

![](img/750b92790cdabe8df976962ba8bc905d_597_0.png)

## 计算与社会 11.1 计算的极限

你是否曾好奇过，你的教师或评阅员如何确保你的编程作业正确？很可能，他们会将你的解决方案以及可能的其他解决方案与一组测试输入一起运行。但通常他们手头有一个正确的解决方案。这表明可能存在一种更简单的方法。也许他们可以将你的程序和他们的正确程序输入到一个“程序比较器”中，这是一个分析两个程序并确定它们是否计算出相同结果的计算机程序。当然，这样的程序需要知道比较什么——程序不必完全相同——重要的是，当给定相同输入时，它们产生相同的输出。

这样的程序比较器如何工作呢？嗯，Python 解释器知道如何读取程序并理解其函数、类和语句。要做到这一点，它必须假设有人可以通过一些努力，编写一个读取两个 Python 程序、分析它们的功能并确定它们是否解决相同任务的程序。当然，这样的程序对教师来说非常有吸引力，因为它可以自动化评分过程。因此，尽管不存在这样的程序，但人们很想尝试开发一个并将其出售给世界各地的大学。

然而，在你为这项工作开始筹集风险投资之前，你应该知道，理论计算机科学家已经证明，无论你多么努力，都不可能开发出这样的程序。

这类无法解决的问题有不少。第一个被称为 *停机问题*，由英国研究人员艾伦·图灵于 1936 年发现。由于他的研究纯粹是数学性质的，他并未设计出具体的装置。图灵拥有一个理论装置，即 *图灵机*，用来解释计算机如何工作。图灵机由一条长磁带、一个读写头和一个程序组成，该程序包含编号的指令，形式为“如果当前头下的符号是 x，则写入符号 y，将磁带向左或向右移动一个单位，并继续执行指令 n”（参见下图）。有趣的是，仅凭这些指令，你就可以像使用 Python 一样编写任意程序，尽管这样做极其乏味。理论计算机科学家喜欢图灵机，因为它们可以表达比数学定律更多的内容。

用 Python 来表述，停机问题断言：不可能编写一个带有两个输入的程序，即任意 Python 程序 P 的源代码和一个字符串 I，来判断程序 P 在使用输入 I 执行时是终止还是永久运行。对于给定的输入，陷入无限循环。当然，对于某些类型的程序和输入，可以判断程序在给定输入下是否停机。停机问题断言，不可能提出一个适用于所有程序和输入的单一决策算法。请注意，你不能简单地在输入 I 上运行程序 P 来解决这个问题。如果程序运行了 1000 天，你不知道程序是否陷入无限循环。也许你只需要再等一天它才会停止。

这样的“停机检查器”，如果可以编写，也可能对评分作业有用。教师可以使用它来筛选学生提交的作业，查看它们是否在特定输入下陷入无限循环，然后停止检查。然而，正如图灵所证明的，这样的程序无法构建。他的论证巧妙且相当简单。

假设存在一个“停机检查器”程序。我们将其称为 H。从 H 出发，我们将开发另一个程序，即“杀手”程序 K。K 执行以下计算。它的输入是一个包含程序 R 源代码的字符串。然后它对输入程序 R 和输入字符串 R 应用停机检查器。也就是说，它检查如果程序 R 的输入是其自身源代码，程序 R 是否停机。将一个程序喂给它自身听起来很奇怪，但并非不可能。例如，一个单词计数程序可以统计其自身源代码中的单词数量。

当 K 从 H 得到 R 在应用于自身时停机的答案时，它被编程为进入无限循环。否则 K 退出。在 Python 中，循环可能如下所示。

```
r = read_program_input
if check(r, r) :
    done = False
    while not done :
        done = False # Infinite loop
else :
    return
```

现在问问你自己：当被问及 K 在以 K 作为输入时是否停机时，check 函数会如何回答？也许它会发现 K 在这样的输入下会陷入无限循环。但等等，那不可能是对的。那将意味着 check(r, r) 返回 False，这意味着程序 K 必须停机。如你所见，在这种情况下，杀手程序会退出，所以 K 并没有陷入无限循环。这表明 K 在分析自身时必须停机，因此 check(r, r) 应该返回 true。但随后，杀手程序并不会终止——它会进入无限循环。这表明，在逻辑上不可能实现一个能够检查每个程序是否在特定输入下停机的程序。

了解到计算存在局限性，这令人警醒。有些问题是任何计算机程序，无论多么巧妙，都无法回答的。停机问题只是涉及计算本质的其他研究的一个例子。至今仍未解决的一个重要问题涉及那些在实践中非常耗时的问题。这些问题可能本身就很难，在这种情况下，尝试寻找更好的算法将是徒劳的。这种理论研究可能具有重要的实际应用。例如，目前，没有人知道当今最流行的加密算法是否可以通过发现新算法来破解。知道不存在破解特定代码的快速算法，可能会让我们对加密的安全性更加放心。

| 指令编号 | 如果磁带符号是 | 替换为 | 然后移动头 | 然后转到指令 |
|---|---|---|---|---|
| 1 | 0 | 2 | 右 | 2 |
| | 1 | 1 | 左 | 4 |
| 2 | 0 | 0 | 右 | 2 |
| | 1 | 1 | 右 | 2 |
| | 2 | 1 | 左 | 3 |
| 3 | 0 | 0 | 左 | 3 |
| | 1 | 1 | 左 | 3 |
| | 2 | 2 | 右 | 1 |
| 4 | 1 | 1 | 右 | 5 |
| | 2 | 0 | 左 | 4 |

![](img/750b92790cdabe8df976962ba8bc905d_598_0.png)

## 11.6 回溯

> 回溯检查部分解，放弃不成功的解，并返回以考虑其他候选者。

回溯是一种问题求解技术，它构建越来越接近目标的部分解。如果一个部分解无法完成，就放弃它并返回以检查其他候选者。

回溯可用于解决填字游戏、从迷宫中逃脱，或寻找受规则约束的系统的解决方案。为了对特定问题采用回溯，我们需要两个特征属性。





在回溯算法中，人们会探索所有通向解的路径。当某条路径是死胡同时，需要回溯并尝试另一种选择。

![](img/750b92790cdabe8df976962ba8bc905d_599_0.png)

- 1. 用于检查部分解并确定是否：
  - 将其作为实际解接受。
  - 放弃它（要么因为它违反某些规则，要么因为很明显它永远无法导致有效解）。
  - 继续扩展它。
- 2. 用于扩展部分解，生成一个或多个更接近目标的解。

回溯可以用以下递归算法表示：

```
Solve(partialSolution)
Examine(partialSolution).
If accepted
    Add partialSolution to the list of solutions.
Else if not abandoned
    For each p in extend(partialSolution)
        Solve(p).
```

当然，检查和扩展部分解的过程取决于问题的性质。

作为示例，我们将开发一个程序，找出八皇后问题的所有解：在棋盘上放置八个皇后，使得它们之间没有一个根据国际象棋规则攻击另一个。换句话说，没有两个皇后在同一行、同一列或同一对角线上。图 2 显示了一个解。

![](img/750b92790cdabe8df976962ba8bc905d_599_1.png)

图 2 八皇后问题的一个解

在这个问题中，检查部分解很容易。如果两个皇后互相攻击，则拒绝它。否则，如果它有八个皇后，则接受它。否则，继续。

扩展部分解也很简单。只需在空白方格上添加另一个皇后。

我们将部分解表示为字符串列表，其中每个字符串使用传统的国际象棋记法给出皇后位置。例如，

```
["a1", "e2", "h3", "f4"]
```

examine 函数检查部分解中是否有两个皇后互相攻击：

```
def examine(partialSolution) :
   for i in range(0, len(partialSolution)) :
      for j in range(i + 1, len(partialSolution)) :
         if attacks(partialSolution[i], partialSolution[j]) :
            return ABANDON
   if len(partialSolution) == NQUEENS :
      return ACCEPT
   else :
      return CONTINUE
```

extend 函数接受一个部分解并制作其八个副本。每个副本在不同列中添加一个新皇后。

```
def extend(partialSolution) :
   results = [ ]
   row = len(partialSolution) + 1
   for column in "abcdefgh" :
      newSolution = list(partialSolution)
      newSolution.append(column + str(row))
      results.append(newSolution)
   return results
```

唯一剩下的挑战是确定两个皇后何时在对角线上互相攻击。以下是一种简单的检查方法。计算斜率并检查它是否为 ±1。

该条件可以简化如下：

```
(row2 - row1)/(column2 - column1) = ±1
   row2 - row1 = ±(column2 - column1)
|row2 - row1| = |column2 - column1|
```

仔细查看第 578 页 queens.py 程序中的 solve 函数。该函数是回溯伪代码的直接翻译。请注意，该函数中没有任何关于八皇后问题的特定内容——它适用于任何具有 examine 和 extend 函数的部分解（参见练习 P11.19）。

图 3 展示了四皇后问题中 solve 函数的运行过程。从空白棋盘开始，第一行有四个带有皇后的部分解 ①。当皇后在第 1 列时，第二行有四个带有皇后的部分解 ②。其中两个立即被放弃。另外两个导致带有三个皇后的部分解 ③ 和 ④，但它们都被放弃了。一个部分解被扩展到四个皇后，但那些也都被放弃了 ⑤。然后算法回溯，放弃位置 a1 的皇后，而是扩展位置 b1 的皇后的解（未显示）。

![](img/750b92790cdabe8df976962ba8bc905d_601_0.png)

我们的示例程序解决了八皇后问题。运行程序时，它会列出 92 个解，包括图 2 中的那个。练习 P11.21 要求你删除那些是另一个解的旋转或镜像的解。

```
ch11/queens.py
##
# This program solves the eight queens problem using backtracking.
#

def main() :
    solve([])

COLUMNS = "abcdefgh"
NQUEENS = len(COLUMNS)
ACCEPT = 1
CONTINUE = 2
ABANDON = 3

# Prints all solutions to the problem that can be extended from
# a given partial solution.
# @param partialSolution the partial solution
#
def solve(partialSolution) :
    exam = examine(partialSolution)
    if exam == ACCEPT :
        print(partialSolution)
    elif exam == ABANDON :
        for p in extend(partialSolution) :
            solve(p)

# Examines a partial solution.
# @param partialSolution the partial solution
# return ACCEPT if it is a complete solution, ABANDON if it is invalid,
# or CONTINUE otherwise
# examine(partialSolution) :
def examine(partialSolution) :
    for i in range(0, len(partialSolution)) :
        for j in range(i + 1, len(partialSolution)) :
            if attacks(partialSolution[i], partialSolution[j]) :
                return ABANDON
    if len(partialSolution) == NQUEENS :
        return ACCEPT
    else :
        return CONTINUE

## Checks whether one position attacks another. Positions are given as
# strings with a letter for the column and a number for the row.
# @param p1 a position
# @param p2 another position
# Return true if the positions are in the same row, column, or diagonal
#
def attacks(p1, p2) :
    column1 = COLUMNS.index(p1[0]) + 1
    row1 = int(p1[1])
    column2 = COLUMNS.index(p2[0]) + 1
    row2 = int(p2[1])
    return (row1 == row2 or column1 == column2
            or abs(row1 - row2) == abs(column1 - column2))


## Extends a partial solution to the next column.
# @param partialSolution a partial solution to the problem
# @return a list of all partial solutions that have a queen added in the
# next column
#
def extend(partialSolution) :
    results = []
    row = len(partialSolution) + 1
    for column in COLUMNS :
        newSolution = list(partialSolution)
        newSolution.append(column + str(row))
        results.append(newSolution)
    return results


## Start the program.

main()
```

## 程序运行

```
[['a1', 'e2', 'h3', 'f4', 'c5', 'g6', 'b7', 'd8']
['a1', 'f2', 'h3', 'c4', 'g5', 'd6', 'b7', 'e8']
['a1', 'g2', 'd3', 'f4', 'h5', 'b6', 'e7', 'c8']
...
['f1', 'a2', 'e3', 'b4', 'h5', 'c6', 'g7', 'd8']
['h1', 'c2', 'a3', 'f4', 'b5', 'e6', 'g7', 'd8'],
['h1', 'd2', 'a3', 'c4', 'f5', 'b6', 'g7', 'e8']]
```

(92 个解)

- 20. 为什么 examine 函数中 j 从 i + 1 开始？
- 21. 继续跟踪图 3 中所示的四皇后问题。第一个皇后在位置 a2 时有多少个解？
- 22. 四皇后问题总共有多少个解？

立即练习 现在你可以尝试本章末尾的这些练习：P11.19、P11.23、P11.24。

## 已解示例 11.2 汉诺塔

![](img/750b92790cdabe8df976962ba8bc905d_603_0.png)

“汉诺塔”谜题有一个带有三个柱子和一叠逐渐变小的圆盘的棋盘，最初所有圆盘都在第一个柱子上（参见图 4）。

传说中，一座寺庙（据推测在河内）包含这样的装置，有六十四个金圆盘，祭司按照规定的方式移动它们。当他们将所有圆盘都排列在第三个柱子上时，世界将走向终结。

### 问题描述

请编写一个打印移动圆盘指令的程序来提供帮助。

考虑将 d 个圆盘从柱子 p1 移动到柱子 p2 的问题，其中 p1 和 p2 是 1、2 或 3，且 p1 != p2。因为 1 + 2 + 3 = 6，我们可以得到剩余柱子的索引 p3 = 6 - p1 - p2。

现在我们可以按以下方式移动圆盘：

- 将 p1 上的顶部 d - 1 个圆盘移动到 p3；
- 将一个圆盘（d 个圆盘堆中最底部的那个）从 p1 移动到 p2
- 将停放在 p3 上的 d - 1 个圆盘移动到 p2

第一步和第三步需要递归处理，但因为每次移动的圆盘少一个，递归最终会终止。

将算法翻译成 Python 非常简单。对于第二步，我们只需打印给祭司的指令，例如

```
Move disk from peg 1 to 3
```

![](img/750b92790cdabe8df976962ba8bc905d_603_1.png)

图 4 汉诺塔

```
ch11/towersofhanoimoves.py
##
# This program prints instructions for solving a Towers of Hanoi puzzle.
#

def main() :
    move(5, 1, 3)
```





```python
# Print instructions for moving a pile of disks from one peg to another.
# @param disks the number of disks to move
# @param fromPeg the peg from which to move the disks
# @param toPeg the peg to which to move the disks
#
def moveDisks(disks, fromPeg, toPeg) :
    if disks > 0 :
        other = 6 - fromPeg - toPeg
        move(disks - 1, fromPeg, other)
        print("Move disk from peg", fromPeg, "to", toPeg)
        move(disks - 1, other, toPeg)

# Start the program.
main()
```

## 程序运行

```
Move disk from peg 1 to 3
Move disk from peg 1 to 2
Move disk from peg 3 to 2
Move disk from peg 1 to 3
Move disk from peg 2 to 1
Move disk from peg 2 to 3
Move disk from peg 1 to 3
Move disk from peg 1 to 2
Move disk from peg 3 to 2
Move disk from peg 3 to 1
Move disk from peg 2 to 1
Move disk from peg 3 to 2
Move disk from peg 1 to 3
Move disk from peg 1 to 2
Move disk from peg 3 to 2
Move disk from peg 2 to 1
Move disk from peg 2 to 3
Move disk from peg 1 to 3
Move disk from peg 1 to 2
Move disk from peg 3 to 2
Move disk from peg 3 to 1
Move disk from peg 2 to 1
Move disk from peg 2 to 3
Move disk from peg 1 to 3
Move disk from peg 1 to 2
Move disk from peg 3 to 2
Move disk from peg 3 to 1
Move disk from peg 2 to 1
Move disk from peg 2 to 3
Move disk from peg 1 to 3
Move disk from peg 1 to 2
Move disk from peg 3 to 2
Move disk from peg 3 to 1
Move disk from peg 2 to 1
Move disk from peg 2 to 3
Move disk from peg 1 to 3
```

这些指令对僧侣来说可能足够了，但不幸的是，我们不容易看出发生了什么。让我们改进程序，使其真正执行这些指令，并在每次移动后显示塔的内容。

我们将每个塔表示为磁盘列表。每个磁盘表示为一个整数，指示其大小从 1 到 n，n 是谜题中的磁盘数量。有三个塔，因此谜题的一个配置是三个列表的列表，例如：

```
[5, 2], [4, 1], [3]
```

move 函数首先执行移动，然后打印塔的内容：

```
def move(towers, disks, fromPeg, toPeg):
    if disks > 0 :
        other = 3 - fromPeg - toPeg
        move(towers, disks - 1, fromPeg, other)
        diskToMove = towers[fromPeg].pop()
        towers[toPeg].append(diskToMove)
        print(towers)
        move(towers, disks - 1, other, toPeg)
```

这里，索引值为 0、1、2。因此，其他柱子的索引是 3 - fromPeg - toPeg。

以下是 main 函数：

```
def main() :
    NDISKS = 5
    towers = [list(range(1, NDISKS + 1)), [], []]
    print(towers)
    move(towers, NDISKS, 0, 2)
```

程序输出为

```
[[5, 4, 3, 2, 1], [], []]
[[5, 4, 3], [2], [1]]
[[5, 4], [3, 2], [1]]
[[5, 4], [2, 1], [3]]
[[5, 4], [1], [3, 2]]
[[5, 4], [], [3, 2, 1]]
[[5], [4], [3, 2, 1]]
[[5], [4, 3], [2, 1]]
[[5], [4, 3, 2], [1]]
[[5], [4, 3, 2, 1], []]
[[5, 2, 1], [4, 3], []]
[[5, 2], [4, 3], [1]]
[[5], [4, 3], [2, 1]]
[[], [4, 3], [5, 2, 1]]
[[], [4, 3, 2, 1], [5]]
[[1], [4, 3, 2], [5]]
[[1], [4, 3], [5, 2]]
[[], [4, 3], [5, 2, 1]]
[[3], [4], [5, 2, 1]]
[[3], [4, 1], [5, 2]]
[[3, 1], [4], [5, 2]]
[[3, 2], [4], [5, 1]]
[[3, 2], [1], [5, 4]]
[[3], [2, 1], [5, 4, 1]]
[[], [2, 1], [5, 4, 3, 1]]
[[], [1], [5, 4, 3, 2, 1]]
[[1], [], [5, 4, 3, 2]]
[[1], [2], [5, 4, 3]]
[[], [2], [5, 4, 3, 1]]
[[], [], [5, 4, 3, 2, 1]]
```

这样就好多了。现在你可以看到磁盘是如何移动的。你可以检查所有移动都是合法的——磁盘大小始终在减小。完整程序在 ch11/towersofhanoi.py 中。

你可以看到，解决 5 个磁盘的谜题需要 31 = 2^5 - 1 次移动。对于 64 个磁盘，需要 2^64 - 1 = 18446744073709551615 次移动。如果僧侣每秒移动一个磁盘，完成工作大约需要 5850 亿年。因为撰写本书时地球大约有 45 亿年的历史，所以我们不必太担心在他们完成时世界是否真的会终结。

## 11.7 互递归

在互递归中，协作的函数或方法会反复相互调用。

在前面的示例中，一个函数调用自身来解决更简单的问题。有时，一组协作的函数或方法会以递归方式相互调用。在本节中，我们将探讨这种互递归。这种技术比我们在前面几节中讨论的简单递归要先进得多。

我们将开发一个可以计算算术表达式值的程序，例如

```
3+4*5
(3+4)*5
1-(2-(3-(4-5)))
```

计算此类表达式比较复杂，因为 * 和 / 比 + 和 - 结合力更强，并且可以使用括号对子表达式进行分组。

图 5 显示了一组语法图，描述了这些表达式的语法。要了解语法图的工作原理，请考虑表达式 3+4*5：

- 进入表达式语法图。箭头直接指向 term，没有其他选择。
- 进入 term 语法图。箭头指向 factor，同样没有选择。
- 进入 factor 图。你有两个选择：沿顶部分支或底部分支。因为第一个输入标记是数字 3 而不是 (，所以沿底部分支。
- 接受输入标记，因为它与数字匹配。未处理的输入现在是 4+*5。
- 沿着从 number 出来的箭头到 factor 的末尾。如同函数调用，你现在回溯，返回到 term 图中 factor 元素的末尾。

![](img/750b92790cdabe8df976962ba8bc905d_606_0.png)

图 5 计算表达式的语法图

- 现在你又有选择了——在 term 图中循环返回，或退出。下一个输入标记是 +，它既不匹配 * 也不匹配 /，而循环返回需要 * 或 /。因此你退出，返回到 expression。
- 同样，你有选择——循环返回或退出。现在 + 匹配循环中的一个选择。接受输入中的 + 并返回到 term 元素。剩余输入是 4*5。

以这种方式，表达式被分解为由 + 或 - 分隔的一系列项，每个项被分解为由 * 或 / 分隔的一系列因子，每个因子要么是带括号的表达式，要么是一个数字。你可以将此分解绘制成一棵树。图 6 显示了表达式 3+4*5 和 (3+4)*5 如何从语法图推导出来。

![](img/750b92790cdabe8df976962ba8bc905d_607_0.png)

语法图为什么能帮助我们计算树的值？如果你看语法树，会发现它们准确地表示了哪些操作应首先执行。在第一棵树中，应先将 4 和 5 相乘，然后将结果加到 3。在第二棵树中，应先将 3 和 4 相加，然后将结果乘以 5。

在本节末尾，你将找到一个计算这些表达式的程序。该程序使用一个 tokenize 函数，将输入字符串分解为标记——数字、运算符和括号。（为简单起见，我们只接受正整数作为数字，并且不允许输入中有空格。）

要计算表达式的值，我们实现三个函数：expression、term 和 factor。expression 函数首先调用 term 来获取表达式第一个项的值。然后它检查下一个输入标记是否是 + 或 - 中的一个。如果是，它再次调用 term 并加上或减去它。

```
def expression(tokens) :
    value = term(tokens)
    done = False
    while not done and len(tokens) > 0 :
        next = tokens[0]
        if next == "+" or next == "-" :
            tokens.pop(0) # Discard "+" or "-"
            value2 = term(tokens)
            if next == "+" :
                value = value + value2
            else :
                value = value - value2
        else :
            done = True
    return value
```

term 函数以同样的方式调用 factor，乘以或除以因子值。

最后，factor 函数检查下一个标记是否是 (。如果不是，该标记必须是一个数字，值就是该数字。但是，如果下一个标记是 (，factor 函数会对 expression 进行递归调用。因此，这三个方法是互递归的。

```
def factor(tokens) :
    next = tokens.pop(0)
    if next == "(" :
        value = expression(tokens)
        tokens.pop(0) # Discard ")"
    else :
        value = next
    return value
```

要清楚地看到互递归，请跟踪表达式 (3+4)*5：

- expression 调用 term
- term 调用 factor
  - factor 消耗 ( 输入
  - factor 调用 expression
    - expression 最终返回 7 的值，消耗了 3 + 4。这是递归调用。
  - factor 消耗 ) 输入
  - factor 返回 7
- term 消耗输入 * 和 5 并返回 35
- expression 返回 35

与任何递归解决方案一样，你需要确保递归终止。在这种情况下，当你考虑 expression 调用自身的情况时，很容易看出这一点。第二次调用处理的子表达式比原始表达式更短。在每次递归调用中，至少消耗一些标记，因此递归最终必须结束。

## ch11/evaluator.py

```
##
# This program evaluates arithmetic expressions.
#

def main() :
    expr = input("Enter an expression: ")
    tokens = tokenize(expr)
    value = expression(tokens)
    print(expr + " = " + str(value))
```



```python
## Breaks a string into tokens.
## param inputline a string consisting of digits and symbols
## return a list of strings (made from the digits of the input) and symbols
##
def tokenize(inputline) :
    result = []
    i = 0
    while i < len(inputline) :
        if inputline[i].isdigit() :
            j = i + 1
            while j < len(inputline) and inputline[j].isdigit() :
                j = j + 1
            result.append(int(inputline[i : j]))
            i = j
        else :
            result.append(inputline[i])
            i = i + 1
    return result
```

```python
## Evaluates the expression.
## param tokens the list of tokens to process
## return the value of the expression
##
def expression(tokens) :
    value = term(tokens)
    done = False
    while not done and len(tokens) > 0 :
        next = tokens[0]
        if next == "+" or next == "-" :
            tokens.pop(0) # Discard "+" or "-"
            value2 = term(tokens)
            if next == "+" :
                value = value + value2
            else :
                value = value - value2
        else :
            done = True
    return value
```

```python
## Evaluates the next term found in the expression.
## param tokens the list of tokens to process
## return the value of the term
##
def term(tokens) :
    value = factor(tokens)
    done = False
    while not done and len(tokens) > 0 :
        next = tokens[0]
        if next == "*" or next == "/" :
            tokens.pop(0)
            value2 = factor(tokens)
            if next == "*" :
                value = value * value2
            else :
                value = value / value2
        else :
            done = True
    return value
```

```python
71 ## Evaluates the next factor found in the expression.
72 #
73 # @param tokens the list of tokens to process
74 # Return the value of the factor
75 #
76 def factor(tokens) :
77 next = tokens.pop(0)
78 if next == "(" :
79 value = expression(tokens)
80 tokens.pop(0) # Discard ")"
81 else :
82 value = next
83
84 return value
85
86 # Start the program.
87 main()
```

## 程序运行

```
Enter an expression: 3+4*5
3+4*5=23
```

- 23. 项与因子有什么区别？为什么需要这两个概念？
- 24. 表达式求值器为什么使用互递归？
- 25. 如果尝试求值非法表达式 3+4-5 会发生什么？具体来说，哪个函数会引发异常？

## 尝试练习

现在你可以尝试本章末尾的这些练习：R11.11、P11.16。

## 章节总结

### 理解递归计算中的控制流。

- 递归计算通过使用更简单输入的同一问题的解来解决问题。
- 为了使递归终止，必须为最简单的值设置特殊情况。

![](img/750b92790cdabe8df976962ba8bc905d_610_0.png)

### 设计问题的递归解法。

### 识别解决问题的递归辅助函数。

- 有时对原问题做一点修改，更容易找到递归解法。

![](img/750b92790cdabe8df976962ba8bc905d_610_1.png)

![](img/750b92790cdabe8df976962ba8bc905d_610_2.png)

### 对比递归和非递归算法的效率。

- 偶尔，递归解法的运行速度远慢于其迭代对应物。但在大多数情况下，递归解法只稍慢一些。
- 在许多情况下，递归解法比迭代解法更容易理解和正确实现。

![](img/750b92790cdabe8df976962ba8bc905d_611_0.png)

### 回顾无法用简单循环解决的复杂递归示例。

- 字符串的排列可以通过递归比通过循环更自然地获得。

![](img/750b92790cdabe8df976962ba8bc905d_611_1.png)

### 使用回溯法解决需要尝试多条路径的问题。

- 回溯法检查部分解，放弃不合适的解，并返回以考虑其他候选项。

![](img/750b92790cdabe8df976962ba8bc905d_611_2.png)

### 在表达式求值器中识别互递归现象。

- 在互递归中，协作的函数或方法会相互反复调用。

## 复习问题

- **R11.1** 定义术语
  - a. 递归
  - b. 迭代
  - c. 无限递归
  - d. 递归辅助函数

- **R11.2** 概述（但不实现）查找列表中最小值的递归解法。

- **R11.3** 概述（但不实现）对数字列表进行排序的递归解法。
  *提示：* 首先找到列表中的最小值。

- **R11.4** 概述（但不实现）生成集合 {1, 2, ..., n} 的所有子集的递归解法。

- **R11.5** 练习 P11.15 展示了生成序列 (0, 1, ..., n - 1) 的所有排列的迭代方法。解释为什么该算法能产生正确结果。

- **R11.6** 编写 x^n（其中 n >= 0）的递归定义。*提示：* 如何从 x^(n-1) 计算 x^n？递归如何终止？

- **R11.7** 改进练习 R11.6：如果 n 是偶数，则将 x^n 计算为 (x^(n/2))^2。为什么这种方法快得多？*提示：* 两种方式都计算 x^1023 和 x^1024。

- **R11.8** 编写 n! = 1 x 2 x ... x n 的递归定义。提示：如何从 (n - 1)! 计算 n！？这个递归如何终止？

- **R11.9** 找出 fib 函数的递归版本调用自身的频率。保留一个全局变量 fibcount，并在每次调用 fib 时将其加 1。fib(n) 与 fibcount 之间有什么关系？

- **R11.10** 设 moves(n) 为解决汉诺塔问题（参见例题 11.2）所需的移动次数。找出一个用 moves(n - 1) 表示 moves(n) 的公式。然后证明 moves(n) = 2^n - 1。

- **R11.11** 用输入 3 - 4 + 5、3 - (4 + 5)、(3 - 4) * 5 和 3 * 4 + 5 * 6 跟踪第 11.7 节中的表达式求值器程序。

## 编程练习

- **P11.1** 给定一个具有实例变量 width 和 height 的 Rectangle 类，提供一个递归的 getArea 方法。构建一个宽度比原始宽度小 1 的矩形，并调用其 getArea 方法。

- **P11.2** 给定一个具有实例变量 width 的 Square 类，提供一个递归的 getArea 方法。构建一个宽度比原始宽度小 1 的正方形，并调用其 getArea 方法。

- **P11.3** 编写一个递归函数 reverse(text) 来反转字符串。例如，reverse("Hello!") 返回字符串 "!olleH"。通过删除第一个字符、反转剩余文本并组合两者来实现递归解法。

- **P11.4** 使用一个递归辅助函数重做练习 P11.3，该函数反转消息文本的一个子串。

- **P11.5** 将练习 P11.3 的 reverse 函数实现为迭代。

- **P11.6** 使用递归实现一个函数
def find(text, string)
用于测试给定文本是否包含某个字符串。例如，find("Mississippi", "sip") 返回 true。
提示：如果文本以要匹配的字符串开头，则完成。否则，考虑删除第一个字符后得到的文本。

- **P11.7** 使用递归实现一个函数
def indexOf(text, string)
返回文本中与 string 匹配的第一个子串的起始位置。如果 string 不是文本的子串，则返回 -1。例如，s.indexOf("Mississippi", "sip") 返回 6。
提示：这比练习 P11.6 稍微棘手一些，因为你必须跟踪匹配距离文本开头有多远。将什么作为辅助函数的参数变量。

- **P11.8** 使用递归，查找列表中的最大元素。
提示：查找包含除最后一个元素外的所有元素的子序列中的最大元素。然后将该最大值与最后一个元素的值进行比较。





## P11.9 使用递归，计算列表中所有值的和。

## P11.10 使用递归，计算多边形的面积。切掉一个三角形，并利用这样一个事实：顶点为 $(x_1, y_1)$、$(x_2, y_2)$、$(x_3, y_3)$ 的三角形面积为 $\frac{|x_1y_2 + x_2y_3 + x_3y_1 - y_1x_2 - y_2x_3 - y_3x_1|}{2}$

![](img/750b92790cdabe8df976962ba8bc905d_613_0.png)

## P11.11 古希腊人已知以下用于计算平方根的函数。给定一个值 $x > 0$ 和平方根的一个猜测 $g$，更好的猜测是 $(g + x/g) / 2$。编写一个递归辅助函数 `def squareRootGuess(x, g)`。如果 $g^2$ 近似等于 $x$，则返回 $g$，否则，使用更好的猜测返回 `squareRootGuess`。然后编写一个使用辅助函数的函数 `def squareRoot(x)`。

## P11.12 实现一个函数 `substrings`，它返回字符串的所有子字符串列表。例如，字符串 "rum" 的子字符串是七个字符串 "r"、"ru"、"rum"、"u"、"um"、"m"、""。

*提示：* 首先生成所有以第一个字符开头的子字符串。如果字符串长度为 $n$，则共有 $n$ 个。然后生成去掉第一个字符后得到的字符串的子字符串。

## P11.13 实现一个函数 `subsets`，它返回字符串字符的所有子集列表。例如，字符串 "rum" 的字符的子集是八个字符串 "rum"、"ru"、"rm"、"r"、"um"、"u"、"m"、""。

*注意：* 子集不必是子串——例如，"rm" 不是 "rum" 的子串。

## P11.14 在本练习中，你将把第 11.5 节的 permutations 函数（一次性计算所有排列）改为一个 `PermutationIterator`（一次计算一个排列）。

```
class PermutationIterator :
   def __init__(self, s) :
   def nextPermutation(self) :
   def hasMorePermutations(self) :
```

以下是如何打印字符串 "eat" 的所有排列：

```
iter = PermutationIterator("eat")
while iter.hasMorePermutations() :
   print(iter.nextPermutation())
```

现在我们需要一种递归遍历排列的方法。考虑字符串 "eat"。与之前一样，我们将先生成所有以字母 "e" 开头的排列，然后是以 "a" 开头的排列，最后是以 "t" 开头的排列。如何生成以 "e" 开头的排列？创建另一个 `PermutationIterator` 对象（称为 `tailIterator`），它遍历子字符串 "at" 的排列。在 `nextPermutation` 方法中，只需询问 `tailIterator` *它的* 下一个排列是什么，然后在前面加上 "e"。但是，有一种特殊情况。当尾部生成器用完所有排列时，所有以当前字母开头的排列都已枚举。

然后
- 递增当前位置。
- 计算包含除当前字母外所有字母的尾部字符串。
- 为尾部字符串创建一个新的排列迭代器。
当当前位置到达字符串末尾时，任务完成。

## P11.15 以下程序在不使用递归的情况下生成数字 0、1、2、...、n-1 的所有排列。

```
def main() :
    NUM_ELEMENTS = 4
    a = list(range(NUM_ELEMENTS + 1))
    print(a)
    while nextPermutation(a) :
        print(a)
```

```
def nextPermutation(a) :
    i = len(a) - 1
    while i > 0 :
        if a[i - 1] < a[i] :
            j = len(a) - 1
            while a[j - 1] > a[j] :
                j = j - 1
            swap(a, i - 1, j)
            reverse(a, i, len(a) - 1)
            return True
        i = i - 1
    return False
```

```
def reverse(a, i, j) :
    while i < j :
        swap(a, i, j)
        i = i + 1
        j = j - 1
```

```
def swap(a, i, j) :
    temp = a[i]
    a[i] = a[j]
    a[j] = temp
```

```
main()
```

该算法利用了待排列集合由不同数字组成这一事实。因此，你不能使用相同的算法来计算字符串中字符的排列。不过，你可以使用此程序获取字符位置的所有排列，然后计算一个字符串，其第 i 个字符为 word[a[i]]。使用此方法在不使用递归的情况下重新实现第 11.5 节的 permutations 函数。

## P11.16 扩展第 11.7 节的表达式求值器，使其能够处理 % 运算符以及“乘幂”运算符 ^。例如，2 ^ 3 应求值为 8。与数学中一样，乘幂运算应比乘法结合力更强：5 * 2 ^ 3 为 40。

## P11.17 实现一个迭代器，生成工作示例 11.2 中描述的汉诺塔谜题的移动。提供 hasMoreMoves 和 nextMove 方法。nextMove 方法应返回描述下一步移动的字符串。例如，以下代码打印将五个盘子从桩 1 移动到桩 3 所需的所有移动：

```
mover = DiskMover(5, 1, 3)
while mover.hasMoreMoves() :
    print(mover.nextMove())
```

提示：从一个桩向另一个桩移动单个盘子的盘子移动器，只需一个 nextMove 方法，返回一个字符串

Move disk from peg source to target

拥有多个盘子需要移动的盘子移动器必须更努力地工作。它需要另一个 DiskMover 来帮助移动前 d-1 个盘子。nextMove 会向该盘子移动器询问其下一步移动，直到完成。然后，nextMove 方法发出移动第 d 个盘子的命令。最后，它构建另一个生成剩余移动的盘子移动器。

有助于跟踪盘子移动器的状态：

- BEFORE_LARGEST：辅助移动器将较小的堆移动到另一个桩。
- LARGEST：将最大的盘子从源桩移动到目标桩。
- AFTER_LARGEST：辅助移动器将较小的堆从另一个桩移动到目标桩。
- DONE：所有移动均已完成。

## P11.18 逃离迷宫。你目前位于迷宫内部。迷宫的墙壁由星号 (*) 表示。

![](img/750b92790cdabe8df976962ba8bc905d_615_0.png)

使用以下递归方法检查是否可以逃离迷宫。如果你位于出口，则返回 True。递归检查是否可以从空邻位置之一逃离，而不访问当前位置。此函数仅测试是否存在逃离迷宫的路径。如果你能打印出通往出口的路径，可获额外学分。

## P11.19. 回溯算法适用于任何其部分解可以被检查和扩展的问题。提供一个带有 examine 和 extend 方法的 PartialSolution 类，一个与该类配合使用的 solve 方法，以及一个提供具体 examine 和 extend 方法的子类 EightQueensPartialSolution。

## P11.20. 使用练习 P11.19 中的 PartialSolution 类和 solve 方法，提供一个类 MazePartialSolution 来解决练习 P11.18 的迷宫逃脱问题。

## P11.21. 改进求解八皇后问题的程序，使不再显示先前显示过的解的旋转和镜像。你的程序应显示十二个唯一解。

## P11.22. 改进求解八皇后问题的程序，使解被写入 HTML 文件，使用黑白背景的表格表示棋盘，并使用 Unicode 字符 "♛" 表示皇后。

## P11.23 将求解八皇后问题的程序推广到 n 皇后问题。你的程序应提示输入 n 的值并显示解。

## P11.24 使用回溯法，编写一个程序来求解求和谜题，其中每个字母应替换为一个数字，例如 send + more = money。其他示例包括 base + ball = games 和 kyoto + osaka = tokyo。

## P11.25 通过跟踪已计算的值，可以显著加快斐波那契数的递归计算。提供一个使用此策略的 fib 函数实现。每次返回新值时，也将其存储在辅助列表中。但是，在开始计算之前，请查询列表以查找结果是否已计算。将你改进后的实现的运行时间与原始递归实现和循环实现进行比较。

## 图形 P11.26 柯赫雪花。一种类似雪花的形状递归定义如下。从一个等边三角形开始：

![](img/750b92790cdabe8df976962ba8bc905d_616_0.png)

接下来，将大小放大三倍，并用四条线段替换每条直线：

![](img/750b92790cdabe8df976962ba8bc905d_616_1.png)

重复该过程：

![](img/750b92790cdabe8df976962ba8bc905d_616_2.png)

编写一个程序来绘制雪花形状的迭代。提示用户按 ENTER，之后将生成下一次迭代。

- 1. 假设我们省略该语句。在计算边长为 1 的三角形面积时，我们计算边长为 0 的三角形面积，然后加 1，从而得到正确面积。

- 2. 你将递归计算较小的面积，然后返回 smallerArea + sideLength + sideLength - 1。

当然，直接将面积计算为 sideLength * sideLength 会更简单。结果相同，因为 1 + 0 + 2 + 1 + 3 + 2 + ... + n + n - 1 = n(n + 1)/2 + (n - 1)n/2 = n^2





- 3. 没有提供停止递归的机制。当一个数字 < 10 不是 8 时，函数应返回 False 并停止。

```
4. def pow2(n) :
    if n == 0 :
        return 1
    else :
        return 2 * pow2(n - 1)
```

- 5. mystery(4) 调用 mystery(3)
- mystery(3) 调用 mystery(2)
- mystery(2) 调用 mystery(1)
- mystery(1) 调用 mystery(0)
- mystery(0) 返回 0。
- mystery(1) 返回 0 + 1 * 1 = 1
- mystery(2) 返回 1 + 2 * 2 = 5
- mystery(3) 返回 5 + 3 * 3 = 14
- mystery(4) 返回 14 + 4 * 4 = 30

- 6. 在这个问题中，任何分解方式都可以。我们可以删除第一个或最后一个字符，然后从其余部分中删除标点符号。或者，我们可以将字符串分成两个子字符串，并从每个子字符串中删除标点符号。

- 7. 如果最后一个字符是标点符号，则只需返回删除标点符号后的较短字符串。否则，将最后一个字符重新附加到该结果并返回它。

- 8. 最简单的输入是空字符串。它不包含标点符号，因此只需返回它。

- 9. 如果 str 为空，则返回 str。
- last = str 中的最后一个字母
- simplerResult = removePunctuation(
-     移除最后一个字母后的 str)
- 如果 last 是标点符号
-     返回 simplerResult。
- 否则
-     返回 simplerResult + last。

- 10. 只能有一个函数使用给定名称。为了区分两者，其中一个必须使用不同的名称调用。这里我们选择了 substringIsPalindrome，因为它正在测试一个子字符串。

- 11. 当 start > end 时，即被检查的字符串为空或长度为 1 时。

- 12. 函数 sumHelper(a, start) 将 a[start] 与 sumHelper(a, start + 1) 相加。

- 13. sum(a) 可以计算 a[0] + sum(a[1:])。但在每一步中创建列表切片效率低下。

- 14. 循环稍快一些。直接计算 width * (width + 1) / 2 更快。

- 15. 不，递归解法与迭代方法效率差不多。两者都需要 n - 1 次乘法来计算 n!。

- 16. 递归算法的性能与循环差不多。与递归斐波那契算法不同，此算法不会在相同输入上再次调用自身。例如，列表 [1, 4, 9, 16, 25, 36, 49, 64] 的和被计算为 [1, 4, 9, 16] 和 [25, 36, 49, 64] 的和，然后计算为 [1, 4]、[9, 16]、[25, 36] 和 [49, 64] 的和，这些可以直接计算。

- 17. 它们是 b 后跟 eat 的六个排列，e 后跟 bat 的六个排列，a 后跟 bet 的六个排列，以及 t 后跟 bea 的六个排列。

- 18. 将 if len(word) == 0 改为 if len(word) <= 1，因为单个字母的单词也是其唯一的排列。

- 19. 迭代解法会有一个循环，其循环体从之前的排列计算出下一个排列。但没有明显的机制来获取下一个排列。例如，如果你已经找到了排列 eat、eta 和 aet，就不清楚如何利用这些信息来得到下一个排列。实际上，有一个巧妙的机制可以做到这一点，但它远非显而易见——参见练习 P11.15。

- 20. 我们想检查 queen[i] 是否攻击 queen[j]，但攻击是对称的。也就是说，我们可以选择只比较 i < j 的情况（或者，也可以只比较 i > j 的情况）。当 i 等于 j 时，我们不想调用 attacks 函数；它会返回 true。

- 21. 一个解法：

![](img/750b92790cdabe8df976962ba8bc905d_617_0.png)

- 22. 两个解法：来自自测 21 的解法，及其镜像。

- 23. 因子由乘法运算符（* 和 /）组合；项由加法运算符（+、-）组合。我们需要两者，以便乘法比加法具有更强的结合力。

- 24. 为了处理带括号的表达式，例如 2+3*(4+5)。子表达式 4+5 通过对 expression 的递归调用来处理。

- 25. 当 expression 函数尝试添加 3+* 时会引发异常，因为星号被包含在标记列表中，仿佛它是一个数字：

# 第 12 章

## 排序与搜索

![](img/750b92790cdabe8df976962ba8bc905d_620_0.png)

### 章节目标

- 学习多种排序和搜索算法
- 意识到同一任务的算法性能可能差异很大
- 理解大 O 表示法
- 估算和比较算法性能
- 编写代码来测量程序运行时间

### 章节内容

- 12.1 选择排序 598
- 12.2 选择排序算法性能分析 600
- 12.3 分析选择排序算法性能 602
- 专题 12.1：大 O、大 Ω 和大 Θ 604
- 专题 12.2：插入排序 605
- 12.4 归并排序 606
- 12.5 分析归并排序算法 609
- 专题 12.3：快速排序算法 611
- 计算与社会 12.1：第一位程序员 613

- 12.6 搜索 614
- 12.7 问题求解：估算算法运行时间 617
- 编程提示 12.1：搜索和排序 622
- 专题 12.4：比较对象 623
- 例题 12.1：改进插入排序算法 623

![](img/750b92790cdabe8df976962ba8bc905d_621_0.png)

数据处理中最常见的任务之一是排序。例如，员工列表通常需要按字母顺序显示或按薪水排序。在本章中，你将学习多种排序方法以及比较其性能的技术。这些技术不仅适用于排序算法，也适用于分析其他算法。

一旦元素列表被排序，就可以快速定位单个元素。你将学习执行此快速查找的二分查找算法。

## 12.1 选择排序

在本节中，我们将向你展示几种排序算法中的第一种。排序算法会重新排列集合中的元素，使其按排序顺序存储。为了保持示例简单，我们将先讨论如何对整数列表进行排序，然后再对字符串或更复杂的数据进行排序。请考虑以下列表值：

```
[0] [1] [2] [3] [4]
11 9 17 5 12
```

> 选择排序算法通过反复找到最小元素并将其移动到已排序尾部区域未排序尾部区域，再将其移到前面来对列表进行排序。

一个显而易见的第一步是找到最小元素。在此例中，最小元素是 5，存储在 values[3] 中。我们应该将 5 移到列表开头。当然，values[0] 中已经存储了一个元素，即 11。因此，我们不能简单地将 values[3] 移到 values[0]，而不将 11 移到其他地方。我们还不知道 11 最终应该在哪里，但可以肯定的是它不应该在 values[0] 中。我们只需通过将其与 values[3] 交换来将其移开：

```
[0] [1] [2] [3] [4]
5 9 17 11 12
```

现在第一个元素在正确的位置。图中较深的颜色表示列表中已排序的部分。

![](img/750b92790cdabe8df976962ba8bc905d_621_1.png)

在选择排序中，选取最小元素并将其与第一个元素交换。选取剩余元素中的最小元素并将其与下一个元素交换，依此类推。

接下来，我们取剩余条目 values[1] ... values[4] 中的最小值。该最小值 9 已经在正确的位置。在这种情况下，我们不需要做任何事情，只需将已排序区域向右扩展一个位置即可：

![](img/750b92790cdabe8df976962ba8bc905d_622_0.png)

重复该过程。未排序区域的最小值是 11，需要将其与未排序区域的第一个值 17 交换：

![](img/750b92790cdabe8df976962ba8bc905d_622_1.png)

现在未排序区域只有两个元素长，但我们仍坚持相同的成功策略。最小值是 12，我们将其与第一个值 17 交换：

![](img/750b92790cdabe8df976962ba8bc905d_622_2.png)

这使我们剩下一个长度为 1 的未处理区域，但长度为 1 的区域始终是已排序的。我们完成了。

此算法可以对任何整数列表进行排序。如果速度不是问题，或者根本没有更好的排序方法可用，我们可以在此结束对排序的讨论。然而，如下一节所示，此算法虽然完全正确，但在大型数据集上运行时性能令人失望。

专题 12.2 讨论了插入排序，另一种简单的排序算法。

```
ch12/selectionsort.py

##
# The selectionSort function sorts a list using the selection sort algorithm.
#
# Sorts a list, using selection sort.
# @param values the list to sort
#
def selectionSort(values) :
    for i in range(len(values)) :
        minPos = minimumPosition(values, i)
        temp = values[i]      # Swap the two elements
        values[i] = values[minPos]
        values[minPos] = temp

# Finds the smallest element in a tail range of the list.
# @param values the list to sort
# @param start the first position in values to compare
# @return the position of the smallest element in the
#         values[start] ... values[len(values) - 1]
def minimumPosition(values, start) :
    minPos = start
    for i in range(start + 1, len(values)) :
        if values[i] < values[minPos] :
            minPos = i
    return minPos
```


### ch12/selectiondemo.py

```
# This program demonstrates the selection sort algorithm by sorting a
# list that is filled with random numbers.

from random import randint
from selectionsort import selectionSort

n = 20
values = []
for i in range(n) :
    values.append(randint(1, 100))
print(values)
selectionSort(values)
print(values)
```

### 程序运行

[65, 46, 14, 52, 38, 2, 96, 39, 14, 33, 13, 4, 24, 99, 89, 77, 73, 87, 36, 81]
[2, 4, 13, 14, 14, 24, 24, 33, 36, 38, 39, 39, 46, 52, 65, 73, 77, 81, 87, 89, 96, 99]

- 1. 为什么在 selectionSort 函数中需要 temp 变量？如果直接将 values[i] 赋给 values[minPos]，并将 values[minPos] 赋给 values[i]，会发生什么？
- 2. 选择排序算法对序列 6 5 4 3 2 1 进行排序时经历哪些步骤？
- 3. 如何修改选择排序算法，使其按降序排列元素（即最大元素位于列表开头）？
- 4. 假设我们修改了选择排序算法，使其从列表末尾开始，向开头方向进行。在每一步中，当前位置与最小值交换。这种修改的结果是什么？

**练习** 现在你可以尝试本章末尾的这些练习：R12.2, R12.10, P12.1。

## 12.2 对选择排序算法进行性能分析

要衡量程序的性能，你可以直接运行它，并使用秒表来测量运行时间。然而，我们的大多数程序运行速度都非常快，用这种方法很难准确计时。此外，当程序运行需要明显时间时，其中某些时间可能仅用于将程序从磁盘加载到内存并显示结果（对此我们不应予以扣分）。

为了更准确地测量算法的运行时间，我们将使用 time 模块中的 time() 库函数。它返回自 1970 年 1 月 1 日午夜开始经过的秒数（以浮点数值表示）。当然，你并不关心自这个历史时刻以来的绝对秒数，但两个这样的计数之差就给出了给定时间间隔内的秒数。

以下是衡量排序算法性能的方法：

### ch12/selectiontimer.py

```
##
# This program measures how long it takes to sort a list of a
# user-specified size with the selection sort algorithm.
#
#
from random import randint
from selectionsort import selectionSort
from time import time
#
# Prompt the user for the list size.
n = int(input("Enter list size: "))
#
# Construct random list.
values = []
for i in range(n) :
    values.append(randint(1, 100))
#
startTime = time()
selectionSort(values)
endTime = time()
#
print("Elapsed time: %.3f seconds" % (endTime - startTime))
```

### 程序运行

```
Enter list size: 10000
Elapsed time: 9.380 seconds
```

要衡量函数的运行时间，请在函数调用前后立即获取当前时间。

通过在排序前开始计时，排序后立即停止计时，你可以获得排序过程所需的时间，而不计入输入和输出的时间。

图 1 中的表格显示了一些示例运行的结果。这些测量是在具有 3.2 GHz 时钟速度的 Intel 双核处理器上获得的，

![](img/750b92790cdabe8df976962ba8bc905d_624_0.png)

| n | 秒 |
|---|---|
| 10,000 | 9 |
| 20,000 | 38 |
| 30,000 | 85 |
| 40,000 | 147 |
| 50,000 | 228 |
| 60,000 | 332 |

### 图 1 选择排序所用时间

在 Linux 操作系统上运行 Python 3.2。在另一台计算机上，实际数字会有所不同，但数字之间的关系将是相同的。

![](img/750b92790cdabe8df976962ba8bc905d_625_0.png)

- 5. 对 80,000 个值的数据集进行排序大约需要多少秒？
- 6. 观察图 1 中的图表。它类似于什么数学形状？

练习 现在你可以尝试本章末尾的这些练习：P12.2, P12.5。

## 12.3 分析选择排序算法的性能

让我们来计算程序使用选择排序算法对列表进行排序必须执行的操作次数。我们实际上不知道每条 Python 指令会生成多少机器操作，也不知道哪些指令比其他指令更耗时，但我们可以做一个简化。我们将简单地计算列表元素被访问的频率。每次访问所需的工作量大约相同，例如递增索引和比较值。

设 n 为列表的大小。首先，我们必须找到 n 个数字中的最小值。为此，我们必须访问 n 个列表元素。然后我们交换元素，这需要两次访问。（你可能会争辩说，我们不需要交换值的概率是存在的。这是真的，可以改进计算以反映这一观察。正如我们很快将看到的，这样做不会影响整体结论。）在下一步中，我们只需访问 n - 1 个元素来找到最小值。在接下来的步骤中，访问 n - 2 个元素来找到最小值。最后一步访问两个元素来找到最小值。每一步都需要两次访问来交换元素。因此，访问总数为

```
n + 2 + (n - 1) + 2 + ... + 2
= (2 + ... + (n - 1) + n) + (n - 1) * 2
= n(n + 1) / 2 - 1 + (n - 1) * 2
```

因为

```
1 + 2 + ... + (n - 1) + n = n(n + 1) / 2
```

展开并合并 n 的项后，我们发现访问次数为

```
1/2 n^2 + 5/2 n - 3
```

我们得到一个关于 n 的二次方程。这解释了为什么图 1 的图表看起来大约像一条抛物线。

现在进一步简化分析。当你代入较大的 n 值（例如 1,000 或 2,000）时，1/2 n^2 为 500,000 或 2,000,000。较低阶项 5/2 n - 3 几乎没有贡献；它仅为 2,497 或 4,997，与 1/2 n^2 项指定的数十万甚至数百万次比较相比，微不足道。我们将忽略这些较低阶项。接下来，我们将忽略常数因子 1/2。我们不关心单个 n 的实际访问次数。我们想比较不同 n 值的计数比率。例如，我们可以说，对 2,000 个数字的列表进行排序所需的访问次数是对 1,000 个数字的列表进行排序的四倍：

```
(1/2 * 2000^2) / (1/2 * 1000^2) = 4
```

在这种比较中，因子 1/2 会被约掉。我们将简单地说，“访问次数是 n^2 的阶。”这样，我们可以轻松看出，当列表大小翻倍时，比较次数会增加四倍：(2n)^2 = 4n^2。

> 计算机科学家使用大 O 表示法来描述函数的增长率。

为了表示访问次数是 n^2 的阶，计算机科学家经常使用大 O 表示法：访问次数是 O(n^2)。这是一个方便的简写。（有关正式定义，请参见专题 12.1。）

要将诸如

```
1/2 n^2 + 5/2 n - 3
```

这样的多项式表达式转换为大 O 表示法，只需找到增长最快的项 n^2，并忽略其常数系数，无论它多大或多小。

我们之前观察到，实际的机器操作数量以及计算机在其上花费的实际时间，大约与元素访问次数成正比。每次元素访问可能有大约 10 个机器操作（递增、比较、内存加载和存储）。那么机器操作的数量大约为 10 x 1/2 n^2。与之前一样，我们不关心系数，因此可以说，机器操作的数量，因此排序所花费的时间，是 n^2 的阶或 O(n^2)。

> 选择排序是一个 O(n^2) 算法。将数据集大小翻倍意味着处理时间增加四倍。

遗憾的是，将列表大小翻倍会导致使用选择排序对其进行排序所需的时间增加四倍。当列表大小增加 100 倍时，排序时间会增加 10,000 倍。对一百万个条目的列表进行排序（例如，创建电话目录），所需时间是对 10,000 个条目进行排序的 10,000 倍。如果 10,000 个条目可以在大约 3/4 秒内排序（如我们的示例所示），那么对一百万个条目进行排序需要超过两个小时。我们将在下一节中看到，通过选择更复杂的算法，可以如何显著提高排序过程的性能。

![](img/750b92790cdabe8df976962ba8bc905d_626_0.png)

- 7. 如果将数据集大小增加十倍，使用选择排序算法对其排序需要多长时间？
- 8. n 需要多大，才能使 1/2 n^2 大于 5/2 n - 3？
- 9. 考虑列表类的 remove 方法。要删除索引 i 处的元素，所有索引大于 i 的元素都必须移动。如果 n 是列表的长度，在此过程中访问了多少个列表元素？
- 10. 使用大 O 表示法描述调用 remove 方法期间访问的列表元素数量。假设删除发生在小于 n（列表长度）的随机位置。




- 11. 检查列表是否已排序的大-O 运行时间是多少？

- 12. 考虑对列表进行排序的算法。将 k 设置为列表的长度。找出前 k 个元素中的最大值。将其删除。（有关删除所需访问次数，请参见自测 9。）递减 k 并将删除的元素放置在第 k 个位置。如果 k 为 1，则停止。该算法的大-O 运行时间是多少？

## 练习一下

现在你可以尝试本章末尾的这些练习：R12.4、R12.7、R12.8。

## 专题 12.1

### 大-O、大-Omega 和大-Theta

在本章中，我们比较随意地使用了大-O 表示法来描述函数的增长行为。以下是大-O 表示法的正式定义：假设我们有一个函数 T(n)。通常，它表示给定输入规模为 n 的算法的处理时间。但它也可以是任何函数。另外，假设我们有另一个函数 f(n)。它通常被选择为简单函数，例如 f(n) = n^k 或 f(n) = log(n)，但它也可以是任何函数。我们写作

$T(n) = O(f(n))$

如果 T(n) 的增长率受 f(n) 界定。更正式地说，我们要求对于大于某个阈值的所有 n，比率 T(n)/f(n) <= C，其中 C 为某个常数值。

如果 T(n) 是 n 的 k 次多项式，则可以证明 T(n) = O(n^k)。本章后面，我们将遇到 O(log(n)) 或 O(n log(n)) 的函数。有些算法耗时更长。例如，对序列进行排序的一种方法是计算其所有排列，直到找到一个按递增顺序排列的排列。这种算法需要 O(n!) 时间，这确实非常糟糕。

### 表 1 常见大-O 增长率

| 大-O 表达式 | 名称 |
|---|---|
| O(1) | 常数 |
| O(log(n)) | 对数 |
| O(n) | 线性 |
| O(n log(n)) | 线性对数 |
| O(n^2) | 二次 |
| O(n^3) | 三次 |
| O(2^n) | 指数 |
| O(n!) | 阶乘 |

严格来说，T(n) = O(f(n)) 意味着 T 的增长速度不快于 f。但 T 增长得慢得多也是允许的。因此，从技术上讲，指出 T(n) = n^2 + 5n - 3 是 O(n^2) 甚至 O(n^3) 是正确的。

计算机科学家发明了额外的记号，以更准确地描述函数的增长行为。表达式

$T(n) = \Omega(f(n))$

表示 T 的增长速度至少和 f 一样快，或者更正式地说，对于大于某个阈值的所有 n，比率 T(n)/f(n) >= C，其中 C 为某个常数值。（$\Omega$ 符号是希腊字母大写欧米伽。）例如，T(n) = n^2 + 5n - 3 是 $\Omega(n^2)$ 甚至 $\Omega(n)$。

表达式 T(n) = $\Theta$(f(n)) 表示 T 和 f 以相同的速率增长——也就是说，T(n) = O(f(n)) 和 T(n) = $\Omega$(f(n)) 都成立。（$\Theta$ 符号是希腊字母大写西塔。）

$\Theta$ 符号对增长行为给出了最精确的描述。例如，T(n) = n^2 + 5n - 3 是 $\Theta(n^2)$ 但不是 $\Theta(n)$ 或 $\Theta(n^2)$。

这些记号对于算法的精确分析非常重要。然而，在日常交谈中，人们通常仍使用大-O，同时给出尽可能好的估计。

## 专题 12.2

### 插入排序

![](img/750b92790cdabe8df976962ba8bc905d_628_0.png)

插入排序是另一种简单的排序算法。在该算法中，我们假设列表的初始序列

values[0] values[1] ... values[k]

已经排序。（当算法开始时，我们将 k 设置为 0。）我们通过在适当位置插入下一个列表元素 values[k + 1] 来扩展初始序列。当到达列表末尾时，排序过程完成。

例如，假设我们从以下列表开始：

![](img/750b92790cdabe8df976962ba8bc905d_628_1.png)

当然，长度为 1 的初始序列已经排序。我们现在添加值为 9 的 values[1]。该元素需要插入元素 11 之前。结果是

![](img/750b92790cdabe8df976962ba8bc905d_628_2.png)

接下来，我们添加值为 16 的 values[2]。该元素不需要移动。

![](img/750b92790cdabe8df976962ba8bc905d_628_3.png)

我们重复该过程，将 values[3] 或 5 插入初始序列的最开头。

![](img/750b92790cdabe8df976962ba8bc905d_628_4.png)

最后，values[4] 或 7 被插入其正确位置，排序完成。

以下函数实现了插入排序算法：

```
# Sorts a list, using insertion sort.
# @param values the list to sort
#
def insertionSort(values) :
    for i in range(1, len(values)) :
        next = values[i]

        # Move all larger elements up.
        j = i
        while j > 0 and values[j - 1] > next :
            values[j] = values[j - 1]
            j = j - 1

        # Insert the element.
        values[j] = next
```

该算法的效率如何？设 $n$ 表示列表的大小。我们执行 $n - 1$ 次迭代。在第 $k$ 次迭代中，我们有一个已经排序的 $k$ 个元素的序列，需要将新元素插入该序列。对于每次插入，我们需要访问初始序列的元素，直到找到可以插入新元素的位置。然后，我们需要将序列的其余元素向后移动。因此，访问了 $k + 1$ 个列表元素。因此，访问总次数为

```
2 + 3 + \cdots + n = \frac{n(n + 1)}{2} - 1
```

> 插入排序是一个 $O(n^2)$ 算法。

我们得出结论，插入排序是一个 $O(n^2)$ 算法，其效率级别与选择排序相同。

插入排序有一个理想的属性：如果列表已经排序，其性能为 $O(n)$——请参见练习 R12.17。这是一个在实际应用中很有用的属性，因为数据集通常是部分排序的。请参阅源代码中的 ch12/insertiondemo.py，查看一个使用插入排序进行排序的示例程序。

![](img/750b92790cdabe8df976962ba8bc905d_629_0.png)

插入排序是许多人用来排序扑克牌的方法。一次拿起一张牌并将其插入，使牌保持有序。

## 12.4 归并排序

在本节中，你将学习归并排序算法，这是一种比选择排序高效得多的算法。归并排序背后的基本思想非常简单。

假设我们有一个包含 10 个整数的列表。让我们姑且乐观一点，希望列表的前半部分已经完全排序，后半部分也是，如下所示：

```
5 9 10 12 17   1 8 11 20 32
```

现在，将两个已排序的列表合并为一个已排序的列表很简单，每次从第一个或第二个子列表中取出一个新元素，并每次选择较小的元素：

![](img/750b92790cdabe8df976962ba8bc905d_629_1.png)

归并排序算法通过将列表切成两半，递归地对每一半进行排序，然后合并已排序的两半来对列表进行排序。

事实上，如果你和一位朋友需要整理一堆文件，你可能以前也做过这种合并操作。你和朋友将文件堆分成两半，各自对各自的一半进行排序，然后将结果合并在一起。

这听起来不错，但似乎无法为计算机解决问题。它仍然必须对列表的前半部分和后半部分进行排序，因为它不能找几个朋友来帮忙。然而，如果计算机不断将列表分成越来越小的子列表，对每一半进行排序并将它们合并在一起，它执行的步骤比选择排序少得多。

让我们编写一个实现此想法的 mergesort.py 模块。当 mergeSort 函数对列表进行排序时，它会创建两个列表，每个列表的大小都是原始列表的一半，并递归地对它们进行排序。然后，它将两个已排序的列表合并在一起：

```
def mergeSort(values):
    if len(values) <= 1: return
    mid = len(values) // 2
    first = values[:mid]
    second = values[mid:]
    mergeSort(first)
    mergeSort(second)
    mergeLists(first, second, values)
```

mergelists 函数虽然繁琐但很直接。你将在接下来的代码中找到它。

![](img/750b92790cdabe8df976962ba8bc905d_630_0.png)

在归并排序中，先对每一半进行排序，然后合并已排序的两半。

```
ch12/mergesort.py
1 ##
2 # The mergeSort function sorts a list, using the merge sort algorithm.
3 #
4 #
5 ## Sorts a list, using merge sort.
6 # @param values the list to sort
7 #
8 def mergeSort(values) :
9     if len(values) < 1 : return
10    mid = len(values) // 2
11    first = values[:mid]
12    second = values[mid:]
13    mergeSort(first)
14    mergeSort(second)
15    mergeLists(first, second, values)
16
17 ## Merges two sorted lists into a third list.
18 # @param first the first sorted list
19 # @param second the second sorted list
20 # @param values the list into which to merge first and second
21 #
22 def mergeLists(first, second, values) :
23    iFirst = 0 # Next element to consider in the first list.
24    iSecond = 0 # Next element to consider in the second list.
25    j = 0 # Next open position in values.
26
27    # As long as neither iFirst nor iSecond is past the end, move
28    # the smaller element into values
```



29 while iFirst < len(first) and iSecond < len(second) :
30     if first[iFirst] < second[iSecond] :
31         values[j] = first[iFirst]
32         iFirst = iFirst + 1
33     else:
34         values[j] = second[iSecond]
35         iSecond = iSecond + 1
36 
37     j = j + 1
38 
39 # Note that only one of the two loops below copies entries.
40 # Copy any remaining entries of the first list.
41 while iFirst < len(first) :
42     values[j] = first[iFirst]
43     iFirst = iFirst + 1
44     j = j + 1
45 
46 # Copy any remaining entries of the second list.
47 while iSecond < len(second) :
48     values[j] = second[iSecond]
49     iSecond = iSecond + 1
50     j = j + 1

### ch12/mergedemo.py

```
1 ##
2 # This program demonstrates the merge sort algorithm by
3 # sorting a list that is filled with random numbers.
4 #
5
6 from random import randint
7 from mergesort import mergeSort
8
9 n = 20
10 values = []
11 for i in range(n) :
12     values.append(randint(1, 100))
13 print(values)
14 mergeSort(values)
15 print(values)
```

### 程序运行

```
[8, 81, 48, 53, 46, 70, 98, 42, 27, 76, 33, 24, 2, 76, 62, 89, 90, 5, 13, 21]
[2, 5, 8, 13, 21, 24, 27, 33, 42, 46, 48, 53, 62, 70, 76, 76, 81, 89, 90, 98]
```

- 13. 为什么`mergeLists`函数末尾的两个while循环中只有一个会执行任何工作？
- 14. 手动在列表 8 7 6 5 4 3 2 1 上运行归并排序算法。
- 15. 归并排序算法通过递归处理两半来处理列表。描述一个类似的递归算法，用于计算列表中所有元素的和。

立即练习 现在你可以尝试本章末尾的练习：R12.11, P12.3, P12.16。

## 12.5 分析归并排序算法

归并排序算法看起来比选择排序算法复杂得多，并且似乎进行这些反复细分需要更长时间。然而，归并排序的计时结果看起来比选择排序好得多。

图2展示了一个表格和图表，对比了两组性能数据。如你所见，归并排序是巨大的改进。为了理解原因，让我们估计使用归并排序算法对列表进行排序所需的列表元素访问次数。首先，让我们来处理在第一半和第二半排序后发生的合并过程。

合并过程中的每一步都会向values添加一个元素。该元素可能来自first或second，在大多数情况下，必须比较两半中的元素以确定取哪一个。我们将每个元素计为3次访问（values一次，first和second各一次），总共3n次访问，其中n表示values的长度。此外，在开始时，我们需要从values复制到first和second，又产生了2n次访问，总共5n次。

如果令T(n)表示通过归并排序过程对n个元素范围进行排序所需的访问次数，则得到

```
T(n) = T\left(\frac{n}{2}\right) + T\left(\frac{n}{2}\right) + 5n
```

因为一半需要T(n/2)次访问。实际上，如果n不是偶数，则有一个大小为(n - 1)/2的子列表和一个大小为(n + 1)/2的子列表。虽然事实证明这个细节不影响计算结果，但我们暂时假设n是2的幂，例如n = 2^k。这样，所有子列表都可以均匀分成两部分。

不幸的是，公式

```
T(n) = 2T\left(\frac{n}{2}\right) + 5n
```

![](img/750b92790cdabe8df976962ba8bc905d_632_0.png)

| n | 归并排序（秒） | 选择排序（秒） |
|---|---|---|
| 10,000 | 0.105 | 9 |
| 20,000 | 0.223 | 38 |
| 30,000 | 0.344 | 85 |
| 40,000 | 0.470 | 147 |
| 50,000 | 0.599 | 228 |
| 60,000 | 0.729 | 332 |

图2 选择排序所用时间

并不明确地告诉我们$n$和$T(n)$之间的关系。为了理解这种关系，让我们使用相同的公式计算$T(n/2)$：

$$T\left(\frac{n}{2}\right) = 2T\left(\frac{n}{4}\right) + \frac{n}{2}$$

因此

$$T(n) = 2 \times 2T\left(\frac{n}{4}\right) + 5n + 5n$$

让我们再做一次：

$$T\left(\frac{n}{4}\right) = 2T\left(\frac{n}{8}\right) + 5\frac{n}{4}$$

因此

$$T(n) = 2 \times 2 \times 2T\left(\frac{n}{8}\right) + 5n + 5n + 5n$$

这推广到2、4、8，直到2的任意幂：

$$T(n) = 2^k T\left(\frac{n}{2^k}\right) + 5nk$$

回顾我们假设$n = 2^m$；因此，当$k = m$时，

$$\begin{aligned} T(n) &= 2^m T\left(\frac{n}{2^m}\right) + 5nm \\ &= nT(1) + 5nm \\ &= n + 5n \log_2(n) \end{aligned}$$

因为$n = 2^m$，所以$m = \log_2(n)$。

为了确定增长阶，我们舍去较低阶项$n$，剩下$5n \log_2(n)$。我们舍去常数因子5。通常也会舍去对数的底数，因为所有对数都通过一个常数因子相关。例如，

$$\log_2(x) = \log_{10}(x) / \log_{10}(2) = \log_{10}(x) \times 3.32193$$

因此我们说归并排序是一个$O(n \log(n))$算法。

> 归并排序是一个$O(n \log(n))$算法。$n \log(n)$函数的增长速度远慢于$n^2$。

$O(n \log(n))$归并排序算法比$O(n^2)$选择排序算法好吗？当然更好。回顾一下，使用$O(n^2)$算法对一百万条记录排序所需的时间是对一万条记录排序时间的$100^2 = 10,000$倍。使用$O(n \log(n))$算法，比率是

$$\frac{1,000,000 \log(1,000,000)}{10,000 \log(10,000)} = 100 \left(\frac{6}{4}\right) = 150$$

暂且假设归并排序对10,000个整数列表排序所需的时间与选择排序相同，即在作者的测试机上大约9秒。（实际上，它快得多。）那么对一百万个整数排序大约需要$9 \times 150$秒，即约23分钟。与之形成对比的是，选择排序完成同一任务需要超过一天。如你所见，即使花费几个小时学习更好的算法，那也是时间花得值得。

在本章中，我们才刚刚开始涉足这个有趣的话题。有许多排序算法，有些性能甚至比归并排序更好，而对这些算法的分析可能相当具有挑战性。这些重要问题通常会在后续的计算机科学课程中重新探讨。请参阅源代码中的ch12/mergetimer.py，查看一个计时归并排序算法的程序。

- 16. 鉴于本节开头表格中归并排序算法的计时数据，对100,000个值的列表排序需要多长时间？
- 17. 如果将列表大小加倍，归并排序算法对新列表排序需要多长时间？

立即练习 现在你可以尝试本章末尾的练习：R12.7, R12.14, R12.16。

## 专题 12.3

### 快速排序算法

快速排序是一种常用算法，相对于归并排序，它的优势在于排序和合并部分结果时不需要临时列表。

快速排序算法与归并排序一样，基于分治策略。要对列表values中的范围values[start] ... values[to]进行排序，首先重新排列范围中的元素，使得范围values[start] ... values[p]中的任何元素都不大于范围values[p + 1] ... values[to]中的任何元素。这一步称为对范围进行分区。

例如，假设我们从一个范围开始。

![](img/750b92790cdabe8df976962ba8bc905d_634_0.png)

以下是对范围的一个分区。请注意，分区尚未排序。

![](img/750b92790cdabe8df976962ba8bc905d_634_1.png)

你将在后面看到如何获得这样的分区。在下一步中，通过在两个分区上递归应用相同的算法来对每个分区进行排序。这样就对整个范围进行了排序，因为第一个分区中的最大元素最多等于第二个分区中的最小元素。

![](img/750b92790cdabe8df976962ba8bc905d_634_2.png)

快速排序的递归实现如下：

```
def quickSort(values, start, to):
    if start >= to: return
    p = partition(values, start, to)
    quickSort(values, start, p)
    quickSort(values, p + 1, to)
```

让我们回到对范围进行分区的问题。从范围中选取一个元素并将其称为基准值。快速排序算法有几种变体。在最简单的一种中，我们将选取范围的第一个元素values[start]作为基准值。

现在形成两个区域：values[start] ... values[t]，包含不大于基准值的元素；以及values[t] ... values[to]，包含不小于基准值的元素。区域values[t + 1] ... values[j - 1]包含尚未分析的元素。（参见下一页的图表。）在开始时，左侧和右侧区域都是空的；即，i = start - 1 和 j = to + 1。





![](img/750b92790cdabe8df976962ba8bc905d_635_0.png)

## 对范围进行分区

继续递增 i 而 values[i] < pivot，并继续递减 j 而 values[j] > pivot。下图显示该过程停止时的 i 和 j。

![](img/750b92790cdabe8df976962ba8bc905d_635_1.png)

## 扩展分区

现在交换位置 i 和 j 上的值，进一步扩大两个区域。继续进行，直到 i < j。以下是分区函数的代码：

```
def partition(values, start, to) :
    pivot = values[start]
    i = start - 1
    j = to + 1
    while i < j :
        i = i + 1
        while values[i] < pivot :
            i = i + 1
        j = j - 1
        while values[j] > pivot :
            j = j - 1
        if i < j :
            temp = values[i] # Swap the two elements.
            values[i] = values[j]
            values[j] = temp
    return j
```

平均而言，快速排序算法是一个 O(n log(n)) 算法。快速排序算法只有一个不幸的方面。其最坏情况运行时行为是 O(n^2)。此外，如果将枢轴元素选为区域的第一个元素，那么当输入集已经排序时就会出现这种最坏情况——这是实践中常见的情况。通过更巧妙地选择枢轴元素，我们可以使最坏情况发生的可能性极低。这种“调优”的快速排序算法被广泛使用，因为它们的性能通常非常出色。

![](img/750b92790cdabe8df976962ba8bc905d_635_2.png)

在快速排序中，将元素分为两组，分别保存较小和较大的元素。然后对每组进行排序。实践中常见的另一种改进是，当列表较短时切换到插入排序，因为对于短列表，使用插入排序的操作总数更少。有关演示快速排序算法的程序，请参阅源代码中的 ch12/quicksort.py。

## 计算机与社会 12.1 第一位程序员

![](img/750b92790cdabe8df976962ba8bc905d_636_0.png)

在口袋计算器和个人计算机出现之前，航海家和工程师使用机械加法机、计算尺以及对数和三角函数表来加快计算速度。这些表格——其数值必须手工计算——臭名昭著地不准确。数学家查尔斯·巴贝奇（1791–1871）有这样的洞见：如果能制造出一台自动生成印刷表格的机器，就可以避免计算和排版错误。巴贝奇着手为此目的开发一台机器，他称之为差分机，因为它使用连续差分来计算多项式。例如，考虑函数 f(x) = x²。写下 f(1)、f(2)、f(3) 等的值。然后取连续值之间的差：

| 1 |   |   |   |   |
|---|---|---|---|---|
| 8 | 7 |   |   |   |
| 27 | 19 | 12 |   |   |
| 64 | 37 | 24 | 6 |   |
| 125 | 61 | 30 | 6 |   |
| 216 | 91 |   |   |   |

这种方法非常有吸引力，因为机械加法机早已为人所知。它们由齿轮组成，每个轮子有 10 个齿，用于表示数字，并配有处理一个轮子到下一个轮子进位的机制。乘法机易碎且不可靠，难以编程。另一方面，[它们]易碎且不可靠。巴贝奇建造了差分机的成功原型，并用自己的钱和政府拨款继续制造这台打印表格的机器。然而，由于资金问题和制造困难，[它]从未达到所需的精度，因此从未完工。

重复该过程，对第二列中连续值取差，然后再重复一次：

| 1 |   |   |   |   |
|---|---|---|---|---|
| 8 | 7 |   |   |   |
| 27 | 19 | 12 |   |   |
| 64 | 37 | 24 | 6 |   |
| 125 | 61 | 30 | 6 |   |
| 216 | 91 |   |   |   |

现在差值全部相同。你可以通过一种加法模式来检索函数值——你需要知道模式边缘的值和常数差值。你可以亲自试一下：在纸上写下高亮显示的数字，然后通过添加北面和西北面位置的数字来填充其他数字。

![](img/750b92790cdabe8df976962ba8bc905d_636_1.png)

巴贝奇差分机的复制品

在研制差分机期间，巴贝奇构想了一个他称为分析机的更宏大的愿景。差分机设计用于执行有限的一组计算——它只不过是今天的口袋计算器。但巴贝奇意识到，这样的机器可以通过存储程序和数据来实现可编程。分析机的内部存储将由 1,000 个寄存器组成，每个寄存器 50 个十进制数字。程序和常数将存储在穿孔卡上——这种技术在当时通常用于织机上的图案编织。

Ada 奥古斯塔，洛夫莱斯伯爵夫人（1815–1852），是拜伦勋爵的独生女，是查尔斯·巴贝奇的朋友和赞助人。Ada Lovelace 是最早意识到这种机器潜力的人之一，不仅用于计算数学表格，还用于处理非数字数据。许多人认为她是世界上第一位程序员。

## 12.6 搜索

在列表中搜索元素是一项极其常见的任务。与排序一样，正确的算法选择可以产生巨大的差异。

### 12.6.1 线性搜索

假设你需要查找朋友的电话号码。你在电话簿中查找朋友的名字，自然可以很快找到，因为电话簿是按字母顺序排列的。现在假设你有一个电话号码，必须知道它属于谁。你当然可以拨打该号码，但假设对方无人接听。你可以逐个查看电话簿中的号码，直到找到该号码。这显然需要大量的工作，除非你走投无路，否则不会尝试。

> 线性搜索会检查列表中的所有值，直到找到匹配项或到达末尾。

这个思想实验展示了在未排序数据集中搜索与在已排序数据集中搜索之间的区别。接下来的两个部分将正式分析这种区别。

如果你想在任意顺序出现的值序列中查找一个数字，无法加快搜索速度。你只需遍历所有元素，直到找到匹配项或到达末尾。这称为线性搜索或顺序搜索。这是 Python 的 in 运算符在确定给定元素是否包含在列表中时使用的算法。

> 线性搜索在 O(n) 步骤内定位列表中的一个值。

线性搜索需要多长时间？如果我们假设目标元素存在于列表 values 中，那么平均搜索会访问 n/2 个元素，其中 n 是列表的长度。如果不存在，则必须检查所有 n 个元素以验证其不存在。无论哪种情况，线性搜索都是一个 O(n) 算法。

以下是一个在整数列表 values 上执行线性搜索的函数。在搜索目标时，搜索函数返回匹配项的第一个索引，如果目标不出现在 values 中，则返回 -1。

```
ch12/linearsearch.py

##
# This module implements a function for executing linear searches in a list.
#
#
# Finds a value in a list, using the linear search algorithm.
# @param values the list to search
# @param target the value to find
# @return the index at which the target occurs, or -1 if it does not occur in the list
#
def linearSearch(values, target) :
    for i in range(len(values)) :
        if values[i] == target :
            return i

    return -1
```

```
ch12/lineardemo.py

##
# This program demonstrates the linear search algorithm.
#

from random import randint
from linearSearch import linearSearch

# Construct random list.
n = 20
values = []
for i in range(n):
    values.append(randint(1, 100))
print(values)

done = False
while not done:
    target = int(input("Enter number to search for, -1 to quit: "))
    if target == -1:
        done = True
    else:
        pos = linearSearch(values, target)
        if pos == -1:
            print("Not found")
        else:
            print("Found in position", pos)
```

## 程序运行

```
[46, 99, 45, 57, 64, 95, 81, 69, 11, 97, 6, 85, 61, 88, 29, 65, 83, 88, 45, 88]
Enter number to search for, -1 to quit: 64
Found in position 4
Enter number to search for, -1 to quit: -1
```

## 12.6.2 二分搜索

现在让我们在先前排序过的数据序列中搜索一个目标。当然，我们仍然可以进行线性搜索，但结果表明我们可以做得好得多。考虑以下已排序的列表 values：

![](img/750b92790cdabe8df976962ba8bc905d_638_0.png)

我们想看看目标 15 是否在数据集中。让我们通过查找目标是在列表的前半部分还是后半部分来缩小搜索范围。数据集前半部分的最后一个值 values[4] 是 9，小于目标。因此，我们应该在列表的后半部分查找匹配项，即在序列中：

![](img/750b92790cdabe8df976962ba8bc905d_638_1.png)

此序列的中间元素是 20，因此目标必须位于序列中：

![](img/750b92790cdabe8df976962ba8bc905d_638_2.png)

这个非常短的序列前半部分的最后一个值是 12，小于目标，因此我们必须查看后半部分：

![](img/750b92790cdabe8df976962ba8bc905d_638_3.png)



显而易见，我们没有匹配项，因为 15 != 17。如果我们想将 15 插入序列，就需要将其插入 values[6] 之前。

这种搜索过程称为二分查找，因为我们在每一步都将搜索范围减半。减半之所以有效，仅仅是因为我们知道值的序列是已排序的。

以下函数在已排序的整数列表中实现二分查找。binarySearch 函数在搜索成功时返回匹配项的位置，如果目标值在 values 中未找到，则返回 -1。这里，我们展示二分查找算法的递归版本。

# ch12/binarysearch.py

```
# This module implements a function for executing binary searches in a list.
#
# Finds a value in a range of a sorted list, using the binary search algorithm.
# param values the list in which to search
# param low the low index of the range
# param high the high index of the range
# param target the value to find
# return the index at which the target occurs, or -1 if it does not occur in the list
#
def binarySearch(values, low, high, target):
    if low < high :
        mid = (low + high) / 2
        if values[mid] == target :
            return mid
        elif values[mid] < target :
            return binarySearch(values, mid + 1, high, target)
        else :
            return binarySearch(values, low, mid - 1, target)
    else :
        return -1
```

现在让我们确定执行二分查找所需访问列表元素的次数。我们可以使用与归并排序分析中相同的技术。因为我们查看中间元素（算作一次访问），然后搜索左侧或右侧子列表，所以有

\( T(n) = T\left(\frac{n}{2}\right) + 1 \)

使用相同的方程，

\( T\left(\frac{n}{2}\right) = T\left(\frac{n}{4}\right) + 1 \)

将此结果代入原始方程，我们得到

\( T(n) = T\left(\frac{n}{4}\right) + 2 \)

这推广为

$T(n) = T\left(\frac{n}{2^k}\right) + k$

与归并排序分析一样，我们做出简化假设，即 \(n\) 是 2 的幂，\(n = 2^m\)，其中 \(m = \log_2(n)\)。然后我们得到

$T(n) = 1 + \log_2(n)$

因此，二分查找是一个 \(O(\log(n))\) 算法。

这一结果符合直觉。假设 \(n\) 为 100。那么每次搜索后，搜索范围的大小都会减半，变为 50、25、12、6、3 和 1。经过七次比较后，我们就完成了。这与我们的公式一致，因为 \(\log_2(100) = 6.64386\)，而下一个更大的 2 的幂确实是 \(2^7 = 128\)。

二分查找在 \(O(\log(n))\) 步骤内在已排序列表中定位值。

由于二分查找比线性搜索快得多，先对列表进行排序然后再使用二分查找是否值得？这取决于情况。如果你只搜索列表一次，那么支付 \(O(n)\) 线性搜索的费用比支付 \(O(n \log(n))\) 排序和 \(O(\log(n))\) 二分查找的费用更高效。但是，如果你将在同一列表中进行多次搜索，那么排序绝对是值得的。

![](img/750b92790cdabe8df976962ba8bc905d_640_0.png)

- 18. 假设你需要查看 1,000,000 条记录来查找电话号码。在找到号码之前，你预计需要搜索多少条记录？
- 19. 为什么不能在 linearSearch 函数中使用 for element in values : 循环？
- 20. 假设你需要在包含 1,000,000 个元素的已排序列表中查找一个值。使用二分查找算法，在找到该值之前，你预计需要搜索多少条记录？

### 实践练习

现在你可以尝试本章末尾的这些练习：R12.12、P12.15、P12.18。

## 12.7 问题求解：估算算法的运行时间

在本章中，你已经学习了如何估算排序算法的运行时间。正如你所见，能够区分 \(O(n \log(n))\) 和 \(O(n^2)\) 运行时间具有重大的实际意义。能够估算其他算法的运行时间是一项重要技能。在本节中，我们将练习估算列表算法的运行时间。

### 12.7.1 线性时间

让我们从一个简单的例子开始，一个统计有多少个元素具有特定值的算法：

```
count = 0
for i in range(len(values)) :
    if values[i] == searchedValue :
        count = count + 1
```

以列表长度 \(n\) 来衡量，运行时间是多少？

首先观察列表元素访问模式。在这里，我们访问每个元素一次。可视化此模式很有帮助。将列表想象成一串灯泡。当第 i 个元素被访问时，想象第 i 个灯泡亮起。

![](img/750b92790cdabe8df976962ba8bc905d_641_0.png)

现在看每次访问的工作量。每次访问是否涉及固定数量的操作，与 n 无关？在此例中，确实如此。只有几个操作——读取元素、比较它、可能递增计数器。因此，运行时间是 n 乘以一个常数，即 O(n)。

如果我们不总是运行到列表末尾呢？例如，假设我们想检查值是否出现在列表中，而不计算它：

> 如果每个步骤包含固定数量的操作，则具有 n 次迭代的循环具有 O(n) 运行时间。

```
found = False
i = 0
while not found and i < len(values) :
   if values[i] == searchedValue :
      found = True
   else :
      i = i + 1
```

然后循环可以在中间停止：

![](img/750b92790cdabe8df976962ba8bc905d_641_1.png)

这仍然是 O(n) 吗？是的，因为在某些情况下，匹配项可能位于列表的最末尾。此外，如果没有匹配项，必须遍历整个列表。

### 12.7.2 二次时间

现在让我们转向一个更有趣的情况。如果每次访问都要做大量工作怎么办？这里有一个例子。我们想找到列表中出现频率最高的元素。假设列表是

![](img/750b92790cdabe8df976962ba8bc905d_641_2.png)

通过查看值，很明显 7 是出现频率最高的。但现在想象一个包含几千个值的列表。

![](img/750b92790cdabe8df976962ba8bc905d_642_0.png)

我们可以统计值 8 出现的次数，然后继续统计值 7 出现的次数，依此类推。例如，在第一个列表中，8 出现一次，7 出现三次。我们把计数放在哪里？让我们把它们放入一个相同长度的第二个列表中。

| 值 | 8 | 7 | 5 | 7 | 7 | 5 | 4 |
|------|---|---|---|---|---|---|---|
| 计数 | 1 | 3 | 2 | 3 | 3 | 2 | 1 |

然后我们取计数的最大值。它是 3。我们查找 3 在计数中出现的位置，并找到对应的值。因此，最常见的值是 7。

让我们先估计计算计数需要多长时间。

```
for i in range(len(values)):
    counts[i] = Count how often values[i] occurs in values
```

> 如果每个步骤需要 O(n) 时间，则具有 n 次迭代的循环具有 O(n^2) 运行时间。

我们仍然只访问每个列表元素一次，但现在每次访问的工作量大得多。正如你在上一节中看到的，每个计数操作都是 O(n)。当我们在每个步骤中执行 O(n) 工作时，总运行时间是 O(n^2)。

此算法有三个阶段：

- 1. 计算所有计数。
- 2. 计算最大值。
- 3. 在计数中查找最大值。

我们刚刚看到第一阶段是 O(n^2)。计算最大值是 O(n) —— 查看第 6.3.4 节中的算法，并注意每个步骤涉及固定量的工作。最后，我们刚刚看到查找值是 O(n)。

我们如何从各阶段的估计中估算总运行时间？当然，总时间是各个时间的总和，但对于大 O 估计，我们取估计值中的最大值。要了解原因，假设我们有每个时间的实际方程：

> 连续执行多个步骤的大 O 运行时间是各步骤大 O 时间中的最大值。

```
T1(n) = an^2 + bn + c
T2(n) = dn + e
T3(n) = fn + g
```

那么总和是

```
T(n) = T1(n) + T2(n) + T3(n) = an^2 + (b + d + f)n + c + e + g
```

但只有最大项重要，因此 T(n) 是 O(n^2)。

因此，我们发现查找最频繁元素的算法是 O(n^2)。

### 12.7.3 三角形模式

让我们看看是否可以加快前一节中的算法。如果已经计数过元素，再次计数似乎很浪费。




可以通过消除对同一元素的重复计数来节省时间吗？也就是说，在计数 values[i] 之前，我们是否应该先检查它是否没有出现在 values[0] ... values[i - 1] 中？

让我们估算这些额外检查的开销。在第 i 步，工作量与 i 成正比。这与前一节不太相同，在前一节中，你了解到一个有 n 次迭代的循环，每次迭代耗时 O(n)，总时间为 O(n^2)。现在每一步只需 O(i) 时间。

要直观地理解这种情况，请再看一遍灯泡。在第二次迭代中，我们再次访问 values[0]。在第三次迭代中，我们再次访问 values[0] 和 values[1]，以此类推。灯泡模式如下：

![](img/750b92790cdabe8df976962ba8bc905d_643_0.png)

一个有 n 次迭代的循环具有 O(n^2) 运行时间。如果第 i 步耗时 O(i)。

如果有 n 个灯泡，则上述正方形中大约一半，即 n^2 / 2 个灯泡会亮起。不幸的是，这仍然是 O(n^2)。

这里还有一个节省时间的想法。当我们计数 values[i] 时，无需在 values[0] ... values[i - 1] 中进行计数。如果 values[i] 之前从未出现过，我们只需查看 values[i] ... values[n - 1] 即可得到准确的计数。如果它出现过，我们已经有准确的计数了。这能帮助我们吗？并不能——这又是三角形模式，只不过这次方向相反。

![](img/750b92790cdabe8df976962ba8bc905d_643_1.png)

这并不意味着这些改进不值得。如果 O(n^3) 算法是解决特定问题所能做到的最好算法，你仍然希望让它尽可能快。然而，我们不会进一步探讨这个计划，因为事实证明我们可以做得更好。

## 12.7.4 对数时间

每一步都将工作规模减半的算法运行时间为 O(log(n))。

对数时间估计源于每一步都将工作量减半的算法。你在二分查找和归并排序的算法中见过这种情况。

特别是，当你在算法的某个阶段使用排序或二分查找时，你会在大 O 估计中遇到对数。

考虑改进查找最频繁元素算法的这个想法。假设我们先对列表进行排序：

![](img/750b92790cdabe8df976962ba8bc905d_644_0.png)

这将花费 O(n log(n)) 时间。如果我们能在 O(n) 时间甚至 O(n log n) 时间内完成该算法，那么我们就找到了比前几节中 O(n^2) 算法更好的算法。

要理解为什么这是可能的，想象遍历排序后的列表。只要你发现一个值等于其前驱，就递增一个计数器。当你发现一个不同的值时，保存计数器并重新开始计数：

| 值: | 4 | 5 | 5 | 7 | 7 | 7 | 8 |
|-----|---|---|---|---|---|---|---|
| 计数: | 1 | 1 | 2 | 1 | 2 | 3 | 1 |

或者在代码中，

```
count = 0
for i in range(len(values)) :
    count = count + 1
    if i == len(values) - 1 or values[i] != values[i + 1] :
        counts[i] = count
        count = 0
```

每次迭代的工作量是常数，尽管它访问了两个元素：

![](img/750b92790cdabe8df976962ba8bc905d_644_1.png)

2n 仍然是 O(n)。因此，我们可以从排序后的列表中在 O(n) 时间内计算计数。整个算法现在是 O(n log n)。

请注意，我们实际上不需要保留所有计数，只需保留迄今遇到的最高计数（参见练习 P12.7）。这是一项值得的改进，但它不会改变运行时间的大 O 估计。

- 21. 检查列表是否为回文的以下算法中访问的“灯泡模式”是什么？
```python
for i in range(len(values) // 2) :
    if values[i] != values[len(values) - 1 - i] :
        return False
return True
```

- 22. 检查列表中第一个元素是否重复的以下算法的大 O 运行时间是什么？
```python
for i in range(len(values)) :
    if values[0] == values[i] :
        return True
return False
```

- 23. 检查列表是否有重复值的以下算法的大 O 运行时间是什么？
```python
for i in range(len(values)) :
    for j in range(i + 1, len(values)) :
        if values[i] == values[j] :
            return True
return False
```

- 24. 描述一个用于检查列表是否有重复值的 O(n log(n)) 算法。

- 25. 在 n x n 表格中查找元素的以下算法的大 O 运行时间是什么？
```python
for i in range(n) :
    for j in range(n) :
        if values[i][j] == target :
            return True
return False
```

- 26. 如果将第 12.7.4 节的算法应用于 n x n 表格，那么以 n 为参数查找最频繁元素的大 O 效率是什么？

**练习**
现在你可以尝试本章末尾的这些练习：R12.9、R12.13、R12.19、P12.7。

### 编程提示 12.1 查找和排序
编写 Python 程序时，你不必实现自己的排序算法。`list` 类提供了一个 `sort` 方法，可用于对列表中的元素进行排序。
```python
values = [ ... ]
values.sort()
```
在早期版本的 Python 中，sort 方法使用快速排序算法。在当前版本中，sort 使用一种混合算法，结合了插入排序和归并排序算法。
你也可以使用 `in` 运算符搜索列表。由于该运算符可用于已排序和未排序的列表，因此它使用线性搜索算法来确定元素是否在列表中。要对已排序列表执行二分查找，你必须提供该算法的自己的实现，并使用它而不是 `in` 运算符。

## 比较对象

![](img/750b92790cdabe8df976962ba8bc905d_646_0.png)

在应用程序中，你通常需要对对象集合进行排序或搜索。为 list 类定义的 sort 方法可以对任何类型的数据进行排序，包括用户定义类中的对象。然而，该方法无法知道如何比较任意对象。例如，假设你有一个国家对象列表。不明显国家应该如何排序。应该按名称排序还是按面积排序？sort 方法无法为你做出这个决定。相反，它要求对象可以使用 < 运算符进行比较。

你可以为自己的类定义 < 运算符（参见第 9.11 节）。例如，要对一组国家进行排序，Country 类需要实现 __lt__ 方法：

```
class Country :
    def __lt__(self, otherCountry) :
        return self._area < otherCountry._area
```

该方法确定 self 国家的面积是否小于 otherCountry 的面积。在对列表进行排序时，每当需要比较两个对象以确定哪个在前时，就会调用此方法。现在你可以使用 sort 方法对包含 Country 对象的列表进行排序。

## 增强插入排序算法

![](img/750b92790cdabe8df976962ba8bc905d_646_1.png)

**问题描述** 实现一个名为 Shell 排序的算法，以其发明者 Donald Shell 命名，该算法改进了专题 12.2 中的插入排序算法。

Shell 排序是插入排序的一种增强，它利用了这样一个事实：如果列表已经排序，插入排序是一个 O(n^2) 算法。Shell 排序将列表的部分排序，然后对整个列表运行插入排序，因此最终排序不需要做太多工作。

Shell 排序的一个关键步骤是将序列排列成行和列，然后分别对每一列进行排序。例如，如果列表是

65 46 14 52 38 2 96 39 14 33 13 4 24 99 89 77 73 87 36 81

如果我们将其排列成四列，则得到

| 65 | 46 | 14 | 52 |
|----|----|----|----|
| 38 | 2 | 96 | 39 |
| 14 | 33 | 13 | 4 |
| 24 | 99 | 89 | 77 |
| 73 | 87 | 36 | 81 |

现在我们对每一列进行排序：

| 14 | 2 | 13 | 4 |
|----|----|----|----|
| 24 | 33 | 14 | 39 |
| 38 | 46 | 36 | 52 |
| 65 | 87 | 89 | 77 |
| 73 | 99 | 96 | 81 |

将它们合并为一个列表，我们得到

14 2 13 4 24 33 14 39 38 46 36 52 65 87 89 77 73 99 96 81


请注意，列表尚未完全排序，但许多小数字现在位于前面，许多大数字位于后面。

我们将重复此过程，直到列表排序完成。每次都会使用不同数量的列。Shell 最初使用二的幂作为列数。例如，对于包含 20 个元素的列表，他建议使用 16、8、4、2，最后是一列。只有一列时，就是普通的插入排序，因此我们知道列表会被排序。令人惊讶的是，前面的排序大大加快了过程。

然而，已经发现了更好的序列。我们将使用以下列数序列：

```
c₁ = 1
c₂ = 4
c₃ = 13
c₄ = 40
...
cₖ₊₁ = 3cₖ + 1
```

也就是说，对于包含 20 个元素的列表，我们先进行 13 排序，再进行 4 排序，最后进行 1 排序。该序列几乎与已知最佳序列一样好，且易于计算。

我们不会实际重新排列列表，而是计算每列元素的位置。

例如，如果列数 c 为 4，则四列在列表中的位置如下：

| 65 |   | 38 |   | 14 |   | 24 |   | 73 |
| 46 | 2 |   | 33 |   | 99 | 87 |   |   |
| 14 | 96 | 13 | 89 | 36 |   |   |   |   |
| 52 | 39 | 4 | 77 | 81 |   |   |   |   |

请注意，相邻列元素之间的距离为 c。第 k 列由元素 values[k]、values[k + c]、values[k + 2 * c] 等组成。

现在让我们调整插入排序算法来排序这样的列。原始算法（将外层循环重写为 while 循环）如下：

```
i = 1
while i < len(values) :
    next = values[i]

# Move all larger elements up.
j = i - 1
while j >= 0 and values[j - 1] > next :
    values[j] = values[j - 1]
    j = j - 1

# Insert the element.
values[j] = next
i = i + 1
```

外层循环访问元素 values[1]、values[2] 等。在第 k 列中，对应的序列是 values[k + c]、values[k + 2 * c] 等。也就是说，外层循环变为

i = k + c
while i < len(values) :
    ...
    i = i + c

在内层循环中，我们最初访问 values[j]、values[j - 1] 等。我们需要将其更改为 values[j]、values[j - c] 等。内层循环变为

```
while j >= c and values[j - c] > next :
    values[j] = values[j - c]
    j = j - c
```

将所有内容整合在一起，我们得到以下函数：

```
# # Sorts a column, using insertion sort.
# # param values the list to sort
# # param k the index of the first element in the column
# # param c the gap between elements in the column
#
def insertionSort(values, k, c) :
    i = k + c
    while i < len(values) :
        next = values[i]
        # Move all larger elements up.
        j = i
        while j >= c and values[j - c] > next :
            values[j] = values[j - c]
            j = j - c
        # Insert the element.
        values[j] = next
        i = i + c
```

现在我们准备实现 Shell 排序算法。首先，我们需要找出从列数序列中需要多少个元素。我们生成序列值，直到它们超过要排序的列表大小：

```
columns = []
c = 1
while c < len(values) :
    columns.append(c)
    c = 3 * c + 1
```

对于每个列数，我们排序所有列：

```
s = len(columns) - 1
while s > 0 :
    c = columns[s]
    for k in range(c):
        insertionSort(values, k, c)
    s = s - 1
```

性能如何？让我们与快速排序和插入排序进行比较：

```
# Construct random lists.
values = []
for i in range(n) :
    values.append(randint(1, 100))
values2 = list(values)
values3 = list(values)
startTime = time()
shellSort(values)
endTime = time()
print("Elapsed time with Shell sort: %.3f seconds" % (endTime - startTime))
startTime = time()
quickSort(values2, 0, n - 1)
endTime = time()
print("Elapsed time with quicksort: %.3f seconds" % (endTime - startTime))
```

```
for i in range(n) :
    if values[i] != values2[i] :
        raise RuntimeError("Incorrect sort result.")

startTime = time()
insertionSort(values)
endTime = time()
print("Elapsed time with insertion sort: %.3f seconds " % (endTime - startTime))
```

我们确保用所有三种算法对同一列表进行排序。此外，通过将 Shell 排序的结果与快速排序算法的结果进行比较，来检查 Shell 排序结果的正确性。

最后，我们与插入排序算法进行比较。结果表明，Shell 排序相对于插入排序有了巨大的改进：

```
Enter list size: 2000
Elapsed time with Shell sort: 0.210 seconds
Elapsed time with quicksort: 0.128 seconds
Elapsed time with insertion sort: 44.220 seconds
```

然而，快速排序的性能优于 Shell 排序。出于这个原因，Shell 排序在实际中不被使用，但它仍然是一个有趣的算法，且出人意料地有效。

你也可以尝试使用 Shell 最初的列大小进行实验，可能会觉得很有趣。在 shell1Sort 函数中，只需将

```
c = 3 * c + 1
with
    c = 2 * c
```

你会发现，该算法比改进后的序列慢大约三倍。但这仍然比普通插入排序快得多。

你会在配套代码中找到一个名为 shellTimer.py 的程序，它将 Shell 排序与快速排序和插入排序进行比较。

## 章节摘要

### 描述选择排序算法。

![](img/750b92790cdabe8df976962ba8bc905d_649_0.png)

- 选择排序算法通过反复查找未排序尾部区域中的最小元素并将其移到前面来对列表进行排序。

### 测量函数的运行时间。

- 要测量函数的运行时间，请在函数调用前后立即获取当前时间。

### 使用大 O 表示法描述算法的运行时间。

- 计算机科学家使用大 O 表示法来描述函数的增长率。
- 选择排序是一个 O(n^2) 算法。将数据集加倍意味着处理时间增加四倍。
- 插入排序是一个 O(n^2) 算法。

![](img/750b92790cdabe8df976962ba8bc905d_649_1.png)

### 描述归并排序算法。

![](img/750b92790cdabe8df976962ba8bc905d_650_0.png)

- 归并排序算法通过将列表对半切开、递归排序每一半，然后合并排序后的两半来对列表进行排序。

### 对比归并排序和选择排序算法的运行时间。

- 归并排序是一个 O(n log(n)) 算法。n log(n) 函数的增长速度远慢于 n^2。

### 描述线性搜索算法和二分搜索算法的运行时间。

- 线性搜索会检查列表中的所有值，直到找到匹配项或到达末尾。
- 线性搜索在 O(n) 步骤内在列表中定位一个值。
- 二分搜索通过确定值出现在前半部分还是后半部分，然后在其中一半中重复搜索，从而在已排序列表中定位一个值。
- 二分搜索在 O(log(n)) 步骤内在已排序列表中定位一个值。

### 练习开发算法的大 O 估计。

- 如果每个步骤包含固定数量的操作，则 n 次迭代的循环具有 O(n) 运行时间。
- 如果每个步骤需要 O(n) 时间，则 n 次迭代的循环具有 O(n^2) 运行时间。
- 连续执行多个步骤的大 O 运行时间是各步骤大 O 时间中的最大值。
- 如果第 i 个步骤需要 O(i) 时间，则 n 次迭代的循环具有 O(n^2) 运行时间。
- 每个步骤将工作量减半的算法在 O(log(n)) 时间内运行。

![](img/750b92790cdabe8df976962ba8bc905d_650_1.png)

- R12.1 搜索和排序有什么区别？
- R12.2 检查越界错误。在编程第 12.1 节的选择排序算法时，程序员必须做出 < 与 <=、len(values) 与 len(values) - 1、from 与 from + 1 之间的常规选择。这是越界错误的温床。请对长度为 0、1、2 和 3 的列表进行算法的代码走查，并仔细检查所有索引值是否正确。
- R12.3 对于以下表达式，每个表达式的增长阶是什么？
- a. n^2 + 2n + 1
- b. n^10 + 9n^9 + 20n^8 + 145n^7
- c. (n + 1)^4
- d. (n^2 + 1)^2
- e. n + 0.001n^3
- f. n^3 - 1000n^2 + 10^9





- g. n + log(n)
- h. n^2 + n log(n)
- i. 2^n + n^2
- j. (n^3 + 2n) / (n^2 + 0.75)

### R12.4
我们确定选择排序算法的实际访问次数为
T(n) = 1/2 n^2 + 5/2 n - 3
我们将该函数表征为具有 O(n^2) 增长。计算实际比率
T(2,000)/T(1,000)
T(4,000)/T(1,000)
T(10,000)/T(1,000)
并将其与
f(2,000)/f(1,000)
f(4,000)/f(1,000)
f(10,000)/f(1,000)
进行比较
其中 f(n) = n^2。

### R12.5
按从慢到快的顺序对以下增长率进行排序。
- O(n)
- O(n log(n))
- O(n^3)
- O(2^n)
- O(n^n)
- O(sqrt(n))
- O(log(n))
- O(n*sqrt(n))
- O(n^2 log(n))
- O(n^log(n))

### R12.6
假设算法 A 处理 1,000 条记录的数据集需要五秒钟。如果算法 A 是 O(n) 算法，那么处理 2,000 条记录的数据集大约需要多长时间？处理 10,000 条记录呢？

### R12.7
假设一个算法处理 1,000 条记录的数据集需要五秒钟。填写以下表格，该表格显示了根据算法复杂度的执行时间近似增长情况。

| | O(n) | O(n^2) | O(n^3) | O(n log(n)) | O(2^n) |
|---|---|---|---|---|---|
| 1,000 | 5 | 5 | 5 | 5 | 5 |
| 2,000 | | | | | |
| 3,000 | | 45 | | | |
| 10,000 | | | | | |

例如，因为 3,000²/1,000² = 9，该算法处理 3,000 条记录的数据集需要九倍的时间，即 45 秒。

### R12.8
查找列表中最小值的标准算法的增长率是什么？同时查找最小值和最大值的增长率是什么？

### R12.9
以下函数的大 O 时间估计是多少（以 n，即 values 的长度为准）？使用第 12.7 节的“灯泡模式”方法来可视化你的结果。

```
def swap(values) :
    i = 0
    j = len(values) - 1
    while i < j :
        temp = values[i]
        values[i] = values[j]
        values[j] = temp
        i = i + 1
        j = j - 1
```

### R12.10
对以下列表进行选择排序的演练：
- a. 4 7 11 4 9 5 11 7 3 5
- b. -7 6 8 7 5 9 0 11 10 5 8

### R12.11
对以下列表进行归并排序的演练：
- a. 5 11 7 3 5 4 7 11 4 9
- b. 9 0 11 10 5 8 -7 6 8 7 5

### R12.12
对以下内容进行演练：
- a. 在 -7 1 3 3 4 7 11 13 中线性查找 7
- b. 在 -7 2 2 3 4 7 8 11 13 中二分查找 8
- c. 在 -7 1 2 3 5 7 10 13 中二分查找 8

### R12.13
你的任务是从列表中删除所有重复项。例如，如果列表具有值
4 7 11 4 9 5 11 7 3 5
则列表应更改为
4 7 11 9 5 3
这是一个简单的算法。查看 values[i]。统计它在 values 中出现的次数。如果计数大于 1，则删除它。该算法所需时间的增长率是多少？

### R12.14
修改归并排序算法，在合并步骤中删除重复项，以获得从列表中删除重复项的算法。请注意，结果列表的顺序与原始列表不同。该算法的效率如何？

### R12.15
考虑以下从列表中删除所有重复项的算法。对列表进行排序。对于列表中的每个元素，查看其下一个邻居以决定它是否出现多次。如果是，则删除它。这是比练习 R12.13 中的算法更快的算法吗？

### R12.16
开发一个 O(n log(n)) 算法来从列表中删除重复项，如果结果列表必须与原始列表具有相同的顺序。当一个值出现多次时，除其第一次出现外，都应删除。

### R12.17
如果列表已经排序，为什么插入排序的性能显著优于选择排序？

### R12.18
考虑特殊主题 12.2 中插入排序算法的以下加速版本。对于每个元素，使用练习 P12.15 中描述的增强二分查找算法，该算法可为缺失元素产生插入位置。这个加速对算法的效率有显著影响吗？

### R12.19
考虑以下称为 *冒泡排序* 的算法：

当列表未排序时
  对每对相邻元素
    如果该对未排序
      交换其元素。

这个算法的大 O 效率是多少？

### R12.20
*基数排序* 算法对 n 个整数的列表进行排序，每个整数有 d 位数字，使用十个辅助列表。首先将每个值 v 放入其索引对应 v 最后一位数字的辅助列表中。然后将所有值移回原始列表，保持它们的顺序。重复该过程，现在使用倒数第二位（十位）数字，然后是百位数字，依此类推。这个算法的大 O 时间是多少（以 n 和 d 为准）？什么时候这个算法优于归并排序？

### R12.21
*稳定排序* 不会改变相同值元素的顺序。这是许多应用中理想的功能。考虑一系列电子邮件消息。如果你先按日期排序，再按发件人排序，你希望第二次排序保留第一次排序的相对顺序，以便你可以看到同一发件人的所有消息都按日期排序。选择排序是稳定的吗？插入排序呢？为什么或为什么不？

### R12.22
给出一个 O(n) 算法来对 n 个字节（-128 到 127 之间的数字）的列表进行排序。*提示：* 使用计数器列表。

### R12.23
给定一系列单词列表，表示书的页面。你的任务是构建一个索引（一个排序后的单词列表），其中每个元素都有一个排序后的数字列表，表示单词出现的页面。描述构建索引的算法，并给出其大 O 运行时间（以单词总数为准）。

### R12.24
给定两个各包含 n 个整数的列表，描述一个 O(n log(n)) 算法来确定它们是否有共同元素。

### R12.25
给定一个包含 n 个整数的列表和一个值 v，描述一个 O(n log(n)) 算法来查找列表中是否存在两个值 x 和 y，其和为 v。

### R12.26
给定两个各包含 n 个整数的列表，描述一个 O(n log(n)) 算法来找出它们共有的所有元素。

### R12.27
假设我们修改特殊主题 12.3 中的快速排序算法，选择中间元素而不是第一个元素作为基准。在已经排序的列表上，该算法的运行时间是多少？

### R12.28
假设我们修改特殊主题 12.3 中的快速排序算法，选择中间元素而不是第一个元素作为基准。找出一组值，使得该算法在这些值上具有 O(n^2) 运行时间。

- P12.1 修改选择排序算法，以将整数列表按降序排序。
- P12.2 编写一个程序，自动生成选择排序算法的示例运行时间表。程序应询问 n 的最小值和最大值以及测量次数，然后进行所有示例运行。
- P12.3 修改归并排序算法，以按降序对列表进行排序。
- P12.4 编写一个电话查找程序。从包含随机顺序数字的文件中读取 1,000 个姓名和电话号码的数据集。按姓名处理查找，也按电话号码处理反向查找。对两种查找都使用二分查找。
- P12.5 实现一个程序，测量特殊主题 12.2 中描述的插入排序算法的性能。
- P12.6 实现练习 R12.19 中描述的冒泡排序算法。
- P12.7 实现第 12.7.4 节中描述的算法，但只记住目前为止频率最高的值：

```
mostFrequent = 0
highestFrequency = -1
for i in range(len(values)) :
    Count how often values[i] occurs in values[i + 1]..values[n - 1]
    If it occurs more often than highestFrequency
        highestFrequency = that count
        mostFrequent = values[i]
```

- P12.8 实现快速排序算法的以下修改，由 Bentley 和 McIlroy 提出。不要使用第一个元素作为基准，而是使用中位数的近似值。（在实际中位数处分区将产生 O(n log(n)) 算法，但我们不知道如何足够快地计算它。）如果 n <= 7，使用中间元素。如果 n <= 40，使用第一个、中间和最后一个元素的中位数。否则计算九个元素 values[i * (n - 1) / 8] 的“伪中位数”，其中 i 从 0 到 8。九个值的伪中位数是 med(med(v0, v1, v2), med(v3, v4, v5), med(v6, v7, v8))。将此修改与原始算法在近乎排序或逆序排序的序列以及包含许多相同元素的序列上的运行时间进行比较。你观察到了什么？

- P12.9 Bentley 和 McIlroy 建议对包含许多重复元素的数据集进行快速排序算法的以下修改。不要像这样分区

而是像这样分区

但是，直接实现这一点很繁琐。他们建议像这样分区



然后将两个区域交换到中间。实现此修改并检查它是否在包含许多重复元素的数据集上提高性能。

- **P12.10** 实现练习 R12.20 中描述的基数排序算法，对 0 到 999 之间的数字列表进行排序。
- **P12.11** 实现练习 R12.20 中描述的基数排序算法，对 0 到 999 之间的数字列表进行排序。但是，使用一个辅助列表，而不是十个。
- **P12.12** 实现练习 R12.20 中描述的基数排序算法，对任意 int 值（正或负）进行排序。
- **P12.13** 编写一个程序，按递减顺序对国家对象列表进行排序，使人口最多的国家位于列表开头。
- **P12.14** 不使用递归实现第 12.6.2 节中的 binarySearch 函数。
- **P12.15** 考虑第 12.6.2 节中的二分查找算法。如果未找到匹配项，binarySearch 函数返回 -1。修改该函数，使得如果未找到 target，则函数返回 -k - 1，其中 k 是应插入元素的位置。
- **P12.16** 不使用递归实现归并排序算法，其中列表长度为 2 的幂。首先合并大小为 1 的相邻区域，然后合并大小为 2 的相邻区域，然后合并大小为 4 的相邻区域，依此类推。
- **P12.17** 不使用递归实现归并排序算法，其中列表长度为任意数字。继续合并大小为 2 的幂的相邻区域，并特别注意大小较小的最后一个区域。
- **P12.18** 使用插入排序和练习 P12.15 中的二分查找，对列表进行排序，如练习 R12.18 所述。实现此算法并测量其性能。
- **P12.19** 提供一个实现比较运算符的 Person 类。按姓名比较人员。要求用户输入十个姓名并生成十个 Person 对象。确定其中的第一个和最后一个人并打印它们。
- **P12.20** 按递增长度对字符串列表进行排序。
- **P12.21** 按递增长度对字符串列表进行排序，并使相同长度的字符串按字典顺序排序。

## 自我检查问题的答案

- 1. 删除临时变量行不通。这样 values[1] 和 values[nPos] 最终将是相同的值。
- 2. 1 | 5 4 3 2 6  
   1 2 | 4 3 5 6  
   1 2 3 | 4 5 6
- 3. 在每一步中，找出剩余元素的最大值，并将其与当前元素交换（或参见自我检查 4）。
- 4. 修改后的算法按降序对列表进行排序。
- 5. 是 40,000 个值的四倍，即约 600 秒。
- 6. 抛物线。
- 7. 花费的时间大约是原来的 100 倍。
- 8. 如果 n 为 4，则 1/2 n^2 为 8，3/2 n 为 7。
- 9. 2 x (n - i - 1)
- 10. 平均而言，i 为 n / 2。O(2 * (n - n / 2 - 1)) = O(n)。
- 11. 我们需要检查 values[0] <= values[1]、values[1] <= values[2] 等等，访问 2n - 2 个元素。因此，运行时间为 O(n)。
- 12. 设 n 为列表长度。在第 k 步中，我们需要 k 次访问来找到最小值。要删除它，平均需要约 k 次访问。（确切数字对大-Oh 效率无关。）还需要一次额外访问将其添加到末尾，这也可以忽略。因为 k 从 n 变到 2，总访问次数约为 2n + 2(n - 1) + ... + 4 = n^2 + n - 2。因此，总访问次数为 O(n^2)。
- 13. 当前面的 while 循环结束时，循环条件必须为假，即 ifFirst >= len(first) 或 iSecond >= len(second)（德摩根定律）。
- 14. 首先对 8 7 6 5 进行排序。递归地，首先对 8 7 进行排序。递归地，首先对 8 进行排序。已排序。对 7 进行排序。已排序。合并它们：7 8。对 6 5 做同样的处理以得到 5 6。合并得到 5 6 7 8。对 4 3 2 1 做同样的处理：对 4 和 3 进行排序并合并得到 3 4。对 2 和 1 进行排序并合并得到 1 2。合并 3 4 和 1 2 得到 1 2 3 4。最后，合并 5 6 7 8 和 1 2 3 4 得到 1 2 3 4 5 6 7 8。
- 15. 如果列表大小为 1，则返回其唯一元素作为和。否则，递归计算第一个和第二个子列表的和，并返回这两个值的和。
- 16. 约为 (100,000 * log(100,000)) / (50,000 * log(50,000)) = 5 * 5 / 4.7 = 2.13 倍于 50,000 个值所需的时间。即 2.13 * 0.599 = 1.276 秒。
- 17. 2n log(2n) / n log(n) = (1 + log(2)) / log(n)。对于 n > 2，该值 < 3。
- 18. 平均而言，你会进行 500,000 次比较。
- 19. linearSearch 函数返回匹配发生的索引，而不是该位置存储的数据。
- 20. 你会搜索约 20 次。（1,024 的二进制对数是 10。）

![](img/750b92790cdabe8df976962ba8bc905d_656_0.png)

- 22. 这是一个 O(n) 算法。
- 23. 这是一个 O(n^2) 算法——访问次数遵循三角形模式。
- 24. 对列表进行排序，然后进行线性扫描以检查相邻重复项。
- 25. 这是一个 O(n^2) 算法——外层和内层循环各有 n 次迭代。
- 26. 因为 n x n 列表有 m = n^2 个元素，而 12.7.4 节中的算法应用于 m 个元素的列表时为 O(m log(m))，因此我们有一个 O(n^2 log(n)) 算法。回顾 log(n^2) = 2 log(n)，且因子 2 在大-Oh 表示法中无关紧要。

## Unicode 的基本拉丁文和拉丁-1 子集

本附录列出了处理西欧语言时最常用的 Unicode 字符。Unicode 字符的完整列表可在 http://unicode.org 上找到。

| 字符 | 代码 | 十进制 | 转义序列 |
|---|---|---|---|
| 制表符 | "\u0009" | 9 | "\t" |
| 换行符 | "\u000A" | 10 | "\n" |
| 回车符 | "\u000D" | 13 | "\r" |
| 空格 | "\u0020" | 32 | |

## 表 2 Unicode 的基本拉丁文（ASCII）子集

| 字符 | 代码 | 十进制 | 字符 | 代码 | 十进制 | 字符 | 代码 | 十进制 |
|---|---|---|---|---|---|---|---|---|
| ! | "\u0021" | 33 | @ | "\u0040" | 64 | ` | "\u0060" | 96 |
| " | "\u0022" | 34 | A | "\u0041" | 65 | a | "\u0061" | 97 |
| # | "\u0023" | 35 | B | "\u0042" | 66 | b | "\u0062" | 98 |
| $ | "\u0024" | 36 | C | "\u0043" | 67 | c | "\u0063" | 99 |
| % | "\u0025" | 37 | D | "\u0044" | 68 | d | "\u0064" | 100 |
| & | "\u0026" | 38 | E | "\u0045" | 69 | e | "\u0065" | 101 |
| ' | "\u0027" | 39 | F | "\u0046" | 70 | f | "\u0066" | 102 |
| ( | "\u0028" | 40 | G | "\u0047" | 71 | g | "\u0067" | 103 |
| ) | "\u0029" | 41 | H | "\u0048" | 72 | h | "\u0068" | 104 |
| * | "\u002A" | 42 | I | "\u0049" | 73 | i | "\u0069" | 105 |
| + | "\u002B" | 43 | J | "\u004A" | 74 | j | "\u006A" | 106 |
| , | "\u002C" | 44 | K | "\u004B" | 75 | k | "\u006B" | 107 |
| - | "\u002D" | 45 | L | "\u004C" | 76 | l | "\u006C" | 108 |
| . | "\u002E" | 46 | M | "\u004D" | 77 | m | "\u006D" | 109 |
| / | "\u002F" | 47 | N | "\u004E" | 78 | n | "\u006E" | 110 |
| 0 | "\u0030" | 48 | O | "\u004F" | 79 | o | "\u006F" | 111 |
| 1 | "\u0031" | 49 | P | "\u0050" | 80 | p | "\u0070" | 112 |
| 2 | "\u0032" | 50 | Q | "\u0051" | 81 | q | "\u0071" | 113 |
| 3 | "\u0033" | 51 | R | "\u0052" | 82 | r | "\u0072" | 114 |
| 4 | "\u0034" | 52 | S | "\u0053" | 83 | s | "\u0073" | 115 |
| 5 | "\u0035" | 53 | T | "\u0054" | 84 | t | "\u0074" | 116 |
| 6 | "\u0036" | 54 | U | "\u0055" | 85 | u | "\u0075" | 117 |
| 7 | "\u0037" | 55 | V | "\u0056" | 86 | v | "\u0076" | 118 |
| 8 | "\u0038" | 56 | W | "\u0057" | 87 | w | "\u0077" | 119 |
| 9 | "\u0039" | 57 | X | "\u0058" | 88 | x | "\u0078" | 120 |
| : | "\u003A" | 58 | Y | "\u0059" | 89 | y | "\u0079" | 121 |
| ; | "\u003B" | 59 | Z | "\u005A" | 90 | z | "\u007A" | 122 |
| < | "\u003C" | 60 | [ | "\u005B" | 91 | { | "\u007B" | 123 |
| = | "\u003D" | 61 | \ | "\u005C" | 92 | &#124; | "\u007C" | 124 |
| > | "\u003E" | 62 | ] | "\u005D" | 93 | } | "\u007D" | 125 |
| ? | "\u003F" | 63 | ^ | "\u005E" | 94 | ~ | "\u007E" | 126 |

## 表 3 Unicode 的拉丁-1 子集

| 字符 | 代码 | 十进制 | 字符 | 代码 | 十进制 | 字符 | 代码 | 十进制 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| | "\u00A0" | 160 | À | "\u00C0" | 192 | à | "\u00E0" | 224 |
| ¡ | "\u00A1" | 161 | Á | "\u00C1" | 193 | á | "\u00E1" | 225 |
| ¢ | "\u00A2" | 162 | Â | "\u00C2" | 194 | â | "\u00E2" | 226 |
| £ | "\u00A3" | 163 | Ã | "\u00C3" | 195 | ã | "\u00E3" | 227 |
| ¤ | "\u00A4" | 164 | Ä | "\u00C4" | 196 | ä | "\u00E4" | 228 |
| ¥ | "\u00A5" | 165 | Å | "\u00C5" | 197 | å | "\u00E5" | 229 |
| ¦ | "\u00A6" | 166 | Æ | "\u00C6" | 198 | æ | "\u00E6" | 230 |
| § | "\u00A7" | 167 | Ç | "\u00C7" | 199 | ç | "\u00E7" | 231 |
| ¨ | "\u00A8" | 168 | È | "\u00C8" | 200 | è | "\u00E8" | 232 |
| © | "\u00A9" | 169 | É | "\u00C9" | 201 | é | "\u00E9" | 233 |
| ª | "\u00AA" | 170 | Ê | "\u00CA" | 202 | ê | "\u00EA" | 234 |
| « | "\u00AB" | 171 | Ë | "\u00CB" | 203 | ë | "\u00EB" | 235 |
| ¬ | "\u00AC" | 172 | Ì | "\u00CC" | 204 | ì | "\u00EC" | 236 |
| - | "\u00AD" | 173 | Í | "\u00CD" | 205 | í | "\u00ED" | 237 |
| ® | "\u00AE" | 174 | Î | "\u00CE" | 206 | î | "\u00EE" | 238 |
| ¯ | "\u00AF" | 175 | Ï | "\u00CF" | 207 | ï | "\u00EF" | 239 |
| ° | "\u00B0" | 176 | Ð | "\u00D0" | 208 | ð | "\u00F0" | 240 |
| ± | "\u00B1" | 177 | Ñ | "\u00D1" | 209 | ñ | "\u00F1" | 241 |
| ² | "\u00B2" | 178 | Ò | "\u00D2" | 210 | ò | "\u00F2" | 242 |
| ³ | "\u00B3" | 179 | Ó | "\u00D3" | 211 | ó | "\u00F3" | 243 |
| ´ | "\u00B4" | 180 | Ô | "\u00D4" | 212 | ô | "\u00F4" | 244 |
| µ | "\u00B5" | 181 | Õ | "\u00D5" | 213 | õ | "\u00F5" | 245 |
| ¶ | "\u00B6" | 182 | Ö | "\u00D6" | 214 | ö | "\u00F6" | 246 |
| · | "\u00B7" | 183 | × | "\u00D7" | 215 | ÷ | "\u00F7" | 247 |
| ¸ | "\u00B8" | 184 | Ø | "\u00D8" | 216 | ø | "\u00F8" | 248 |
| ¹ | "\u00B9" | 185 | Ù | "\u00D9" | 217 | ù | "\u00F9" | 249 |
| º | "\u00BA" | 186 | Ú | "\u00DA" | 218 | ú | "\u00FA" | 250 |
| » | "\u00BB" | 187 | Û | "\u00DB" | 219 | û | "\u00FB" | 251 |
| ¼ | "\u00BC" | 188 | Ü | "\u00DC" | 220 | ü | "\u00FC" | 252 |
| ½ | "\u00BD" | 189 | Ý | "\u00DD" | 221 | ý | "\u00FD" | 253 |
| ¾ | "\u00BE" | 190 | Þ | "\u00DE" | 222 | þ | "\u00FE" | 254 |
| ¿ | "\u00BF" | 191 | ß | "\u00DF" | 223 | ÿ | "\u00FF" | 255 |





下表按优先级递减的顺序列出了 Python 运算符。表中的水平线表示运算符优先级的变化。优先级较高的运算符比优先级较低的运算符结合得更紧密。例如，x + y * z 表示 x + (y * z)，因为 * 运算符的优先级高于 + 运算符。查看下表，你可以看出 x and y or z 表示 (x and y) or z，因为 or 运算符的优先级较低。

运算符的结合性表示它是从左到右结合，还是从右到左结合。Python 中的所有运算符都具有从左到右的结合性，除了幂运算，它具有从右到左的结合性。例如，- 运算符从左到右结合。因此，x - y - z 表示 (x - y) - z。但是 ** 运算符从右到左结合，x ** y ** z 表示 x ** (y ** z)。

| 运算符 | 描述 | 参考位置 |
| :--- | :--- | :--- |
| [] | 索引 | 第 2.4.4 节，第 6.1.2 节 |
| [:] | 切片运算符 | 专题 6.2 |
| () | 函数调用或方法调用 | 第 2.2.4 节 |
| . | 方法或实例变量访问 | 第 2.4.5 节，第 9.2 节 |
| ** | 幂运算 | 第 2.2.2 节 |
| + (一元) | 正 | 第 2.2.1 节 |
| - (一元) | 负 | 第 2.2.1 节 |
| ~ (一元) | 按位非 | 附录 E |
| * | 乘法 | 第 2.2.1 节 |
| / | 实数除法 | 第 2.2.1 节 |
| // | 向下取整除法 | 第 2.2.3 节 |
| % | 整数余数 | 第 2.2.3 节 |
| * | 乘法 | 第 2.2.1 节 |
| * | 序列复制 | 第 2.4.2 节 |
| + | 加法 | 第 2.2.1 节 |
| + | 序列连接 | 第 2.4.2 节 |
| - | 减法 | 第 2.2.1 节 |
| << | 按位左移 | 附录 E |
| >> | 按位右移 | 附录 E |
| & | 按位与 | 附录 E |
| ^ | 按位异或 | 附录 E |
| \| | 按位或 | 附录 E |
| in | 成员测试：在容器中 | 第 3.8 节，第 6.3.5 节 |
| not in | 成员测试：不在容器中 | 第 3.8 节，第 6.3.5 节 |
| is | 标识测试：是别名 | 第 9.10.1 节 |
| is not | 标识测试：不是别名 | 第 9.10.1 节 |
| < | 小于 | 第 3.2 节 |
| <= | 小于或等于 | 第 3.2 节 |
| > | 大于 | 第 3.2 节 |
| >= | 大于或等于 | 第 3.2 节 |
| != | 不等于 | 第 3.2 节 |
| == | 等于 | 第 3.2 节 |
| not | 布尔非 | 第 3.7 节 |
| and | 布尔“短路”与 | 第 3.7 节 |
| or | 布尔“短路”或 | 第 3.7 节 |
| if - else | 条件表达式 | 专题 3.1 |
| lambda | 匿名函数 | 未涉及 |

| 保留字 | 描述 | 参考位置 |
| :--- | :--- | :--- |
| and | 布尔与 | 第 3.7 节 |
| as | 用作 try 或 with 子句的一部分，为对象指定备用名称 | 第 7.5 节 |
| assert | 断言条件已满足 | 未涉及 |
| break | 跳出当前循环 | 专题 4.1 |
| class | 定义一个类 | 第 9.2 节 |
| continue | 跳过循环体的其余部分 | 未涉及 |
| def | 定义函数或方法 | 第 5.2 节，第 9.2 节 |
| del | 从容器中移除一个元素 | 未涉及 |
| elif | 备用条件分支语句 | 第 3.4 节 |
| else | if 语句中的备用子句 | 第 3.1 节 |
| except | try 块中异常的处理程序 | 第 7.5 节 |
| finally | try 块中始终执行的子句 | 第 7.5 节 |
| for | 用于遍历容器元素的循环 | 第 4.6 节 |
| False | 布尔假值 | 第 3.7 节 |
| from | 与 import 语句一起使用，以从模块中包含项目 | 第 2.2 节 |
| global | 声明变量具有全局作用域 | 第 5.8 节 |
| if | 条件分支语句 | 第 3.1 节 |
| import | 将另一个模块的单个项目或全部内容包含在模块中 | 第 2.2 节，专题 2.1 |
| in | 容器成员测试 | 第 3.8 节 |
| is | 测试变量是否为别名 | 第 9.10 节 |
| lambda | 用于创建匿名函数 | 未涉及 |
| None | 指示不存在引用的特殊值 | 第 9.10 节 |
| not | 布尔非 | 第 3.7 节 |
| or | 布尔或 | 第 3.7 节 |
| pass | 当需要语句时的占位符 | 未涉及 |
| raise | 引发异常 | 第 7.5 节 |
| return | 从方法返回 | 第 5.4 节 |
| True | 布尔真值 | 第 3.7 节 |
| try | 带有异常处理程序或 finally 处理程序的代码块 | 第 7.5 节 |
| with | 在特定上下文中执行的代码块 | 专题 7.5 |
| while | 循环语句 | 第 4.1 节 |
| yield | 返回生成器函数的结果 | 未涉及 |

本附录简要介绍了本书中使用的标准 Python 库和自定义图形模块中的所有函数和类。

## 内置函数

- abs(x)
  此函数计算绝对值 |x|。
  参数：x 一个数值
  返回：参数的绝对值

- bytes()
- bytes(x)
  此函数创建一个新的字节序列。如果未提供参数，则创建一个空的字节序列。当提供整数参数时，它将创建包含给定数量零字节的字节序列。如果提供序列参数，则创建包含该序列元素的字节序列。
  参数：x 一个整数或序列
  返回：新的字节序列

- chr(x)
  此函数创建一个包含单个字符的字符串，其 Unicode 值为 x。
  参数：x 一个整数值
  返回：包含 Unicode 值为 x 的字符的字符串

- dict()
- dict(container)
  此函数创建一个新字典。如果未提供参数，则创建一个空字典。如果 container 是字典，则创建该字典的副本。否则，如果 container 是不可变对象的序列，则容器的元素成为新字典的键。
  参数：container 用于创建新字典的序列或字典
  返回：新字典

- float()
- float(x)
  此函数将字符串或整数转换为浮点值。
  参数：x 一个字符串或数值
  返回：一个新的浮点对象

- **hash(object)**
  此函数为给定对象创建哈希值。哈希值用于比较字典键。
  参数：object 任意类型的对象
  返回：整数哈希值

- **input()**
- **input(prompt)**
  此函数通过键盘（标准输入）从用户处获取一系列字符。如果提供了参数，则在输入字符之前，提示字符串会显示在控制台窗口（标准输出）中。
  参数：prompt 显示为用户提示的字符串
  返回：包含用户输入字符的字符串

- **int(x)**
  此函数将数字或字符串转换为整数。
  参数：x 一个字符串或数值
  返回：新的整数对象

- **isinstance(object, name)**
- **isinstance(object, nametuple)**
  此函数确定对象是否是类或子类的实例。第二个参数可以是单个类名或类名元组。如果提供元组，则函数确定对象是否是元组中指定的任何类的实例。
  参数：object 任意类型的对象
  name 单个类名
  nametuple 类名元组
  返回：如果对象是提供的任何类的实例，则为 True，否则为 False

- **issubclass(class, name)**
- **issubclass(class, nametuple)**
  此函数确定一个类是否是另一个类的子类。第二个参数可以是单个类名或类名元组。如果提供元组，则函数确定类是否是元组中指定的任何类的实例。

- **len(container)**
  此函数返回容器中的元素数量。
  参数：container 一个容器
  返回：指示元素数量的整数

- **list()**
- **list(container)**
  此函数创建一个新列表。如果未提供参数，则创建一个空列表。如果 container 是列表，则创建该列表的副本；如果它是字典，则创建包含字典键的列表。否则，如果 container 是序列，则新列表包含序列元素。
  参数：container 其元素用于创建新列表的容器
  返回：新列表





- `max(arg1, arg2, ...)`
- `max(container)`

此函数返回集合中的最大值。如果提供了一个参数且它是容器，则返回容器中的最大元素。容器不能为空。如果提供了多个参数，函数返回这些值中的最大值。

**参数：** `container` 一个容器 `arg1, arg2, ...` 任何可比较类型的值

**返回：** 集合中的最大值

- `min(arg1, arg2, ...)`
- `min(container)`

此函数返回集合中的最小值。如果提供了一个参数且它是容器，则返回容器中的最小元素。容器必须非空。如果提供了多个参数，函数返回这些值中的最小值。

**参数：** `container` 一个容器 `arg1, arg2, ...` 任何可比较类型的值

**返回：** 集合中的最小值

- `open(filename, mode)`

此函数打开名为 *filename* 的文本或二进制文件，并将其与文件对象关联。文件可以打开用于读取、写入或同时读取和写入。当文件打开用于读取时，文件必须存在，否则将引发异常。当文件打开用于写入时，如果文件不存在，则创建新文件；否则将擦除现有文件的内容。当文件以追加模式打开且文件不存在时，将创建新文件；否则将新文本追加到现有文件末尾。

**参数：** `filename` 指示磁盘上文件名的字符串 `mode` 指示打开文件模式的字符串 文本文件的模式为：读取 ("r")、写入 ("w")、追加 ("a") 和读取/写入 ("r+")。二进制文件的模式为：读取 ("rb")、写入 ("wb")、追加 ("ab") 和读取/写入 ("rb+")。

**返回：** 与磁盘上的文件关联的文件对象

- `ord(chr)`

此函数返回字符的 Unicode 值。

**参数：** `char` 包含一个字符的字符串

**返回：** 字符串中字符的 Unicode 值

- `print()`
- `print(arg1, arg2, ...)`
- `print(arg1, arg2, ..., end_string=..., sep_string=..., file=fileobj)`

此函数将其参数 (*arg1, arg2, ...*) 打印到控制台窗口（标准输出），由 sep 字符串分隔，并跟随 end 字符串。如果没有提供参数，函数仅开始新行。默认情况下，参数由空格分隔，最后一个参数后跟换行符 (\n)，这将开始新行。要抑制末尾的新行，请将空字符串指定为 end 字符串 ("")。要使用除空格以外的字符串分隔参数，请指定新的 sep 字符串。要打印到文本文件而不是标准输出，请将文件对象指定为 *file*= 参数。

参数：arg1, arg2, ... 要打印的值
end string 指示在最后一个参数值之后打印该字符串的参数
sep string 指示在参数值之间打印该字符串的参数
file fileobj 指示要将参数打印到的文本文件对象 fileobj 的参数

- `range(stop)`
- `range(start, stop)`
- `range(start, stop, step)`

此函数创建一个可与 for 语句一起使用的整数值序列容器。整数序列从 start 值开始，以 step 值为增量，直到小于 stop 值。如果只提供 stop 值，则 start 为 0，step 为 1。如果只提供 start 和 stop 值，则 step 为 1。

参数：start 指示范围中第一个值的整数
stop 指示至少比范围中要包含的最后一个值大一个的整数
step 指示序列中每个值之间步长的整数

返回：可与 for 语句一起使用的迭代器对象

- `round(value)`
- `round(value, digits)`

此函数将数值四舍五入到给定的小数位数。如果只提供 value，则将其四舍五入到最接近的整数。

参数：value 要四舍五入的整数或浮点值
digits 小数位数

返回：四舍五入到最接近的整数或给定小数位数的参数

- `set()`
- `set(container)`

此函数创建一个新集合。如果没有提供参数，它将创建一个空集合。如果 container 是集合，则创建该集合的副本；如果它是字典，则创建包含字典键的集合。否则，如果 container 是序列，则新集合包含序列的唯一元素。

参数：container 用于创建新集合的元素的容器

返回：新集合

- `sorted(container)`

此函数从 container 中的元素创建一个排序后的列表。默认情况下，元素按升序排序。

参数：container 用于创建排序列表的元素的容器

返回：新的排序列表

- `str(object)`

此函数将对象转换为字符串。

参数：object 要转换为字符串的对象

返回：新字符串

- `sum(container)`

此函数计算 *container* 中元素的总和，该容器必须包含数字。

参数：*container* 要求求和的数值容器
返回：容器元素的总和

- `super()`

当在此函数返回的对象上调用方法时，将调用超类方法。

- `tuple()`
- `tuple(container)`

此函数创建一个新元组。如果没有提供参数，它将创建一个空元组。如果 *container* 是元组，则创建该元组的副本；如果它是字典，则创建包含字典键的元组。否则，如果它是序列容器，则新元组包含序列元素。

参数：*container* 用于创建新元组的元素的容器
返回：新元组

## 内置类

### dict 类

- `d = dict()`
- `d = dict(c)`

此函数创建一个新字典。如果 *c* 是字典，则创建该字典的副本。否则，如果 *c* 是不可变对象的序列，则序列元素是新字典的键。如果没有提供参数，它将创建一个空字典。

参数：*c* 用于创建新字典的字典或序列
返回：新字典

- `value = d[key]`

[] 运算符返回字典中与 *key* 关联的值。键必须存在，否则将引发异常。

- `d[key] = value`

如果 *key* 不存在于字典中，[] 运算符将向字典添加新的键/值条目。如果 *key* 已存在，则 *value* 将与其关联。

- `key in d`
- `key not in d`

in/not in 运算符确定 *key* 是否在字典 *d* 中。

- `len(d)`

此函数返回字典中的条目数。

参数：*d* 一个字典
返回：指示字典条目数的整数

- `d.clear()`

此方法从字典中删除所有条目。

- `d.get(key, default)`

此方法返回与 key 关联的值，如果 key 不存在，则返回 default。

参数：key 查找键
default 当键不在字典中时返回的值

返回：与键关联的值，如果键不在字典中，则返回默认值

- `d.items()`

此方法返回字典条目的列表。列表中包含字典中每个条目的一个元组。每个元组的第一个元素包含一个键，第二个元素包含与该键关联的值。

返回：包含字典条目的元组列表

- `d.keys()`

此方法返回字典键的列表。

返回：包含字典中键的列表

- `d.pop(key)`

此方法从字典中删除键及其关联的值。

参数：key 查找键

返回：与键关联的值

- `d.values()`

此方法返回字典值的列表。

返回：包含字典中值的列表

### List 类

- `l = list()`
- `l = list(sequence)`

此函数创建一个新列表，该列表为空或包含 sequence 的所有元素。

参数：sequence 用于创建新列表的序列

返回：新列表

- `value = [position]`

[] 运算符返回列表中 position 处的元素。位置必须在合法范围内，否则将引发异常。

- `l[position] = value`

[] 运算符替换列表中 position 处的元素。位置必须在合法范围内，否则将引发异常。

- `element in l`
- `element not in l`

in/not in 运算符确定 element 是否在列表中。

- `len(l)`

此函数返回列表中的元素数。

参数：l 一个列表

返回：指示列表中元素数的整数





- `l.append(element)`
  此方法将 `element` 追加到列表末尾。
  参数：`element` 要追加的元素

- `l.index(element)`
  此方法返回 `element` 在列表中的位置。该元素必须在列表中，否则将引发异常。
  参数：`element` 要定位的元素
  返回：包含该元素的列表中的位置

- `l.insert(position, element)`
  此方法在列表的 `position` 处插入 `element`。给定位置及其后的所有元素都会向下移动一个位置。
  参数：`position` 要插入元素的位置
  `element` 要插入的元素

- `l.pop()`
- `l.pop(position)`
  此方法从列表中删除最后一个元素或 `position` 处的元素。给定位置之后的所有元素都会向上移动一个位置。
  参数：`position` 要删除的元素的位置
  返回：被删除的元素

- `l.remove(element)`
  此方法从列表中删除 `element`，并将其后的所有元素向上移动一个位置。该元素必须在列表中，否则将引发异常。
  参数：`element` 要删除的元素

- `l.sort()`
  此方法将列表中的元素从小到大进行排序。

## set 类

- `s = set()`
- `s = set(sequence)`
  此函数创建一个新集合，该集合为空或 `sequence` 的副本。如果 `sequence` 包含重复值，则任何值只添加一个实例到集合中。
  参数：`sequence` 用于创建新集合的序列
  返回：新集合

- `element in s`
- `element not in s`
  `in`/`not in` 运算符用于判断 `element` 是否在集合中。

- `len(s)`
  此函数返回集合中的元素数量。
  参数：`s` 一个集合
  返回：一个整数，表示集合元素的数量

- `s.add(element)`
  此方法将 `element` 添加到集合中。如果元素已在集合中，则不执行任何操作。
  参数：`element` 新元素

- `s.clear()`
  此方法从集合中删除所有元素。

- `s.difference(t)`
  此方法创建一个新集合，包含集合 s 中有但集合 t 中没有的元素。
  参数：`t` 一个集合
  返回：集合差运算得到的新集合

- `s.discard(element)`
  此方法从集合中删除元素。如果该元素不是集合的成员，则不执行任何操作。
  参数：`element` 要从集合中删除的元素

- `s.intersection(t)`
  此方法创建并返回一个新集合，包含同时在集合 s 和集合 t 中的元素。
  参数：`t` 一个集合
  返回：集合交运算得到的新集合

- `s.issubset(t)`
  此方法判断集合 s 是否是集合 t 的子集。
  参数：`t` 一个集合
  返回：如果 s 是 t 的子集，则为 True，否则为 False

- `s.remove(element)`
  此方法从集合中删除元素。如果该元素不是集合的成员，则引发异常。
  参数：`element` 要从集合中删除的元素

- `s.union(t)`
  此方法创建并返回一个新集合，包含集合 s 和集合 t 中的所有元素。
  参数：`t` 一个集合
  返回：集合并运算得到的新集合

## str 类

- `s = str()`

- `s = str(object)`
  此函数创建一个新字符串，该字符串为空或将 object 转换为字符串的结果。
  参数：`object` 要转换为字符串的对象
  返回：新字符串

- `substring in s`

- `substring not in s`
  `in`/`not in` 运算符用于判断 substring 是否在字符串 s 中。

- `len(s)`
  此函数返回字符串 s 的长度。
  参数：`s` 一个字符串
  返回：一个整数，表示字符串中的字符数量

- **s.count(substring)**
  此方法返回字符串 *s* 中 *substring* 不重叠出现的次数。
  **参数：** *substring* 要查找的字符串
  **返回：** 子字符串在字符串中出现的次数

- **s.endswith(substring)**
  此方法判断字符串 *s* 是否以 *substring* 结尾。
  **参数：** *substring* 要查找的字符串
  **返回：** 如果字符串 *s* 以 *substring* 结尾，则为 True，否则为 False

- **s.find(substring)**
  此方法返回 *substring* 在字符串 *s* 中开始的最低索引，如果未找到 *substring*，则返回 -1。
  **参数：** *substring* 要查找的子字符串
  **返回：** *substring* 在字符串中开始的位置

- **s.isalnum()**
  此方法测试字符串 *s* 是否仅由字母和数字组成，并且至少包含一个字符。
  **返回：** 如果两个条件都为真，则为 True，否则为 False

- **s.isalpha()**
  此方法测试字符串 *s* 是否仅由字母组成，并且至少包含一个字符。
  **返回：** 如果两个条件都为真，则为 True，否则为 False

- **s.isdigit()**
  此方法测试字符串 *s* 是否仅由数字组成，并且至少包含一个字符。
  **返回：** 如果两个条件都为真，则为 True，否则为 False

- **s.islower()**
  此方法测试字符串 *s* 是否仅由小写字母组成，并且至少包含一个字符。
  **返回：** 如果两个条件都为真，则为 True，否则为 False

- **s.isspace()**
  此方法测试字符串 *s* 是否仅由空白字符（空格、换行符、制表符）组成，并且至少包含一个字符。
  **返回：** 如果两个条件都为真，则为 True，否则为 False

- **s.isupper()**
  此方法测试字符串 *s* 是否仅由大写字母组成，并且至少包含一个字符。
  **返回：** 如果两个条件都为真，则为 True，否则为 False

- **s.lower()**
  此方法返回字符串 *s* 的小写版本的新字符串。
  **返回：** 字符串的新小写版本

- `s.lstrip()`
- `s.lstrip(chars)`
  
  此方法返回字符串 s 的新版本，其中从 s 的前面（左端）删除了空白字符（空格、制表符和换行符）。如果提供了参数，则删除字符串 chars 中的字符，而不是空白字符。
  
  **参数：** `chars` 指定要删除的字符的字符串
  
  **返回：** 字符串的新版本

- `s.replace(old, new)`
  
  此方法返回字符串 s 的新版本，其中字符串 old 的每个出现都被字符串 new 替换。
  
  **参数：** `old` 要替换的子字符串
  `new` 替换旧子字符串的子字符串
  
  **返回：** 字符串的新版本

- `s.rstrip()`
- `s.rstrip(chars)`
  
  此方法返回字符串 s 的新版本，其中从 s 的末尾（右端）删除了空白字符（空格、制表符和换行符）。如果提供了参数，则删除字符串 chars 中的字符，而不是空白字符。
  
  **参数：** `chars` 指定要删除的字符的字符串
  
  **返回：** 字符串的新版本

- `s.split(sep, maxsplit)`
  
  此方法返回字符串 s 的单词列表，从字符串右端开始使用子字符串 sep 作为分隔符进行拆分。最多生成 maxsplit + 1 个单词。
  
  **参数：** `sep` 指定用于拆分的分隔符的子字符串
  `maxsplit` 最大拆分次数
  
  **返回：** 由拆分字符串得到的单词列表

- `s.split()`
- `s.split(sep)`
- `s.split(sep, maxsplit)`
  
  此方法返回字符串 s 的单词列表。如果提供了子字符串 sep，则将其用作分隔符；否则，使用任何空白字符。如果提供了 maxsplit，则只进行该次数的拆分，最多生成 maxsplit + 1 个单词。
  
  **参数：** `sep` 指定用于拆分的分隔符的子字符串
  `maxsplit` 最大拆分次数
  
  **返回：** 由拆分字符串得到的单词列表

- `s.splitlines()`
  
  此方法返回一个列表，包含使用换行符 \n 作为分隔符拆分的字符串的各个行。
  
  **返回：** 包含从字符串拆分出的各个行的列表

- `s.startswith(substring)`
  
  此方法判断字符串 s 是否以 substring 开头。
  
  **参数：** `substring` 要查找的子字符串
  
  **返回：** 如果字符串 s 以 substring 开头，则为 True，否则为 False





- **s.strip()**

- **s.strip(chars)**

此方法返回字符串 s 的新版本，其中从 s 的两端（前端和后端）移除了空白字符（空格、制表符和换行符）。如果提供了参数，则将移除字符串 chars 中的字符，而不是空白字符。

**参数：** chars 指定要移除的字符的字符串

**返回值：** 字符串的新版本

- **s.upper()**

此方法返回一个新字符串，即字符串 s 的大写版本。

**返回值：** 字符串的新大写版本

## 文件输入/输出

### 常用方法和函数

以下方法和函数同时适用于文本文件和二进制文件。

- **open(filename, mode)**

此函数打开名为 filename 的文本或二进制文件，并将其与文件对象关联。文件可以打开用于读取、写入或同时读取和写入。当文件以读取模式打开时，文件必须存在，否则会引发异常。当文件以写入模式打开时，如果文件不存在，则创建新文件；否则将擦除现有文件的内容。当文件以追加模式打开且文件不存在时，将创建新文件；否则将新文本追加到现有文件的末尾。

**参数：** filename 指示磁盘上文件名的字符串 mode 指示文件打开模式的字符串 文本文件的模式为：读取 ("r")、写入 ("w")、追加 ("a") 和 读取/写入 ("r+")。二进制文件的模式为：读取 ("rb")、写入 ("wb")、追加 ("ab") 和 读取/写入 ("rb+")。

**返回值：** 与磁盘上的文件关联的文件对象

- **f.close()**

此方法关闭打开的文件。如果文件已经关闭，则无效。

- **f.seek(offset, relative)**

此方法将文件标记移动到给定的字节偏移量。relative 参数指示文件标记是相对于文件开头 (SEEK_SET)、文件标记的当前位置 (SEEK_CUR) 还是文件末尾 (SEEK_END) 移动。

**参数：** offset 指示移动文件标记的字节数的整数 relative 常量 SEEK_SET、SEEK_CUR 或 SEEK_END 之一（在 os 模块中定义）

**返回值：** 文件标记的新绝对位置

- **f.tell()**

此方法定位文件标记的当前位置。

**返回值：** 文件标记的绝对位置

## 文本文件方法

以下方法可用于文本文件。

- **f.read()**

- **f.read(num)**

此方法从以读取模式打开的文件中读取接下来的 num 个字符，并将其作为字符串返回。如果未提供参数，则读取整个文件并将其内容作为单个字符串返回。当文件中的所有字符都已读取时，返回空字符串。

**参数：** num 指示要读取的字符数的整数

**返回值：** 包含从文件中读取的字符的字符串

- **f.readline()**

此方法从以读取模式打开的文件中读取下一行文本，并将其作为字符串返回。当到达文件末尾时，返回空字符串。

**返回值：** 包含从文件中读取的字符的字符串

- **f.readlines()**

此方法读取以读取模式打开的文件中的剩余文本，并将其作为字符串列表返回，列表中的每个元素包含文件中的一行文本。

**返回值：** 包含从文件中读取的文本行的字符串列表

- **f.write(string)**

此方法将字符串写入以写入模式打开的文件。

**参数：** string 要写入的字符串

## 二进制文件方法

以下方法可用于二进制文件。

- **f.read()**

- **f.read(num)**

此方法从以读取模式打开的二进制文件中读取接下来的 num 个字节，并将其作为字节序列返回。如果未提供参数，则读取整个文件并将其内容作为单个字节序列返回。

**参数：** num 指示要读取的字节数的整数

**返回值：** 包含从文件中读取的字节的字节序列

- **f.write(data)**

此方法将字节序列写入以写入模式打开的二进制文件。

**参数：** data 一个字节序列

## math 模块

- **e**

此常量是 e 的值，即自然对数的底数。

- **pi**

此常量是 π 的值。

- **acos(x)**

此函数返回给定余弦值的角度，cos⁻¹ x ∈ [0, π]。

**参数：** x 介于 -1 和 1 之间的浮点值

**返回值：** 参数的反余弦值，以弧度表示

- **asin(x)**

此函数返回给定正弦值的角度，sin⁻¹ x ∈ [-π/2, π/2]。

**参数：** x 介于 -1 和 1 之间的浮点值

**返回值：** 参数的反正弦值，以弧度表示

- **atan(x)**

此函数返回给定正切值的角度，tan⁻¹ x ∈ (-π/2, π/2)。

**参数：** x 一个浮点值

**返回值：** 参数的反正切值，以弧度表示

- **atan2(y, x)**

此函数返回给定正切值的角度，tan⁻¹(y/x) ∈ (-π, π]。如果 x 等于零，或者有必要将“西北”与“东南”以及“东北”与“西南”区分开来，请使用此函数而不是 atan(y/x)。

**参数：** y, x 两个浮点值

**返回值：** 点 (0, 0) 和 (x, y) 之间的角度，以弧度表示

- **ceil(x)**

此函数返回大于或等于 x 的最小整数（作为浮点值）。

**参数：** x 一个浮点值

**返回值：** 大于或等于参数的最小整数

- **cos(x)**

此函数返回以弧度给定的角度的余弦值。

**参数：** x 以弧度表示的角度

**返回值：** 参数的余弦值

- **degrees(x)**

此函数将弧度转换为角度。

**参数：** x 以弧度表示的角度

**返回值：** 以角度表示的角度

- **exp(x)**

此函数返回 eˣ 的值，其中 e 是自然对数的底数。

**参数：** x 一个浮点值

**返回值：** eˣ

- **fabs(x)**

此函数以浮点值返回绝对值 |x|。

**参数：** x 一个数值

**返回值：** 参数的绝对值，作为浮点值

- **factorial(x)**

此函数返回 x!，即 x 的阶乘。

**参数：** x 一个 >= 0 的整数

**返回值：** 参数的阶乘

- **floor(x)**

此函数返回小于或等于 x 的最大整数（浮点值）。

**参数：** x 一个浮点值

**返回值：** 小于或等于参数的最大整数

- **hypot(x, y)**

此函数返回欧几里得范数 $\sqrt{x^2 + y^2}$。

**参数：** x, y 两个数值

**返回值：** 从原点到点 (x, y) 的向量长度

- **log(x)**
log(x, base)

此函数返回 x 的自然对数（以 e 为底），或者，如果给出了第二个参数，则返回 x 以给定底数的对数。

**参数：** x 大于 0.0 的数值

**返回值：** 参数的对数

- **log2(x)**
log10(x)

此函数返回 x 以 2 或 10 为底的对数。

**参数：** x 大于 0.0 的数值

**返回值：** 参数以 2 或 10 为底的对数

- **radians(x)**

此函数将角度转换为弧度。

**参数：** x 以角度表示的角度

**返回值：** 以弧度表示的角度

- **sin(x)**

此函数返回以弧度给定的角度的正弦值。

**参数：** x 以弧度表示的角度

**返回值：** 参数的正弦值

- **sqrt(x)**

此函数返回 x 的平方根，$\sqrt{x}$。

**参数：** x 一个 >= 0.0 的浮点值

**返回值：** 参数的平方根

- **tan(x)**

此函数返回以弧度给定的角度的正切值。

**参数：** x 以弧度表示的角度

**返回值：** 参数的正切值





## os 模块

- SEEK_CUR
- SEEK_END
- SEEK_SET

这些常量与 seek 方法一起使用，用于指定文件标记偏移量的位置：SEEK_CUR 表示偏移量相对于文件标记的当前位置，SEEK_END 相对于文件末尾，SEEK_SET 相对于文件开头。

- **listdir**(_path_)
  此函数返回一个列表，包含由 _path_ 给出的目录中的条目（文件、链接、子目录）的名称。
  **参数:** _path_ 包含文件绝对或相对名称的字符串
  **返回:** 包含目录中条目名称的字符串列表

## os.path 模块

- **exists**(_path_)
  此函数确定 _path_ 是否指向现有文件或目录。
  **参数:** _path_ 包含目录或文件绝对或相对名称的字符串
  **返回:** 如果文件或目录存在，则为 True，否则为 False

- **getsize**(_path_)
  此函数返回由 _path_ 指定名称的文件的大小。
  **参数:** _path_ 包含文件绝对或相对名称的字符串
  **返回:** 文件的大小（以字节为单位）

- **isdir**(_path_)
  此函数确定 _path_ 是否指向一个目录。
  **参数:** _path_ 包含目录绝对或相对名称的字符串
  **返回:** 如果 _path_ 是目录的名称，则为 True，否则为 False

- **isfile**(_path_)
  此函数确定 _path_ 是否指向一个文件。
  **参数:** _path_ 包含文件绝对或相对名称的字符串
  **返回:** 如果 _path_ 是文件的名称，则为 True，否则为 False

- **islink**(_path_)
  此函数确定 path 是否指向一个链接。
  **参数:** _path_ 包含链接绝对或相对名称的字符串
  **返回:** 如果 _path_ 是链接的名称，则为 True，否则为 False

## random 模块

- randint(first, last)
  此函数从随机数生成器的序列中返回从 first 到 last（包含）范围内的下一个伪随机、均匀分布的整数。
  **参数:** first, last 整数范围的第一个值和最后一个值
  **返回:** 下一个伪随机整数，>= first 且 <= last

- random()
  此函数从随机数生成器的序列中返回介于 0.0（包含）和 1.0（不包含）之间的下一个伪随机、均匀分布的浮点数。
  **返回:** 下一个伪随机浮点数，>= 0.0 且 < 1.0

## sys 模块

- argv
  此变量引用一个列表，该列表存储通过命令行传递给程序的字符串参数。

- exit()
- exit(message)
  此函数终止程序。如果提供了参数，则在终止前显示 message。
  **参数:** message 要打印到控制台窗口的字符串

## time 模块

- sleep(seconds)
  此函数暂停程序指定的秒数。
  **参数:** seconds 要暂停程序的秒数

- time()
  此函数返回当前时间与1970年1月1日协调世界时午夜之间的差异（以秒为单位）。
  **返回:** 自1970年1月1日以来的当前时间（秒）

## graphics 模块

本书提供的 graphics 模块基于开源项目的组件。访问 graphics.necasaewsb.org 网站以了解有关该项目的更多信息，并浏览使用 graphics 模块提供的全部功能的教程。

## GraphicsWindow 类

- w = GraphicsWindow()
- w = GraphicsWindow(width, height)
  此函数创建一个包含空白绘图画布的新图形窗口。除非提供 width 和 height 值，否则画布大小默认为 400 x 400 像素。
  参数: width, height 窗口中包含的画布的大小
  返回: 图形窗口对象

- w.canvas()
  此方法返回窗口中包含的图形画布的引用。
  返回: 图形画布的引用

- w.close()
  此方法关闭图形窗口并将其从桌面上永久删除。图形窗口关闭后不能再使用。

- w.hide()
  此方法隐藏或图标化图形窗口。窗口保持打开和可用，但在桌面上不可见。如果窗口无效，则引发异常。

- w.isValid()
  此方法确定图形窗口是否有效（已打开）。
  返回: 如果图形窗口有效（已打开），则为 True；如果图形窗口已关闭，则为 False

- w.setTitle(title)
  此方法设置要显示在窗口标题栏中的文本。
  参数: title 要作为窗口标题的字符串

- w.show()
  此方法在桌面上显示图形窗口。如果窗口无效，则引发异常。

- w.wait()
  此方法保持图形窗口打开，并等待用户单击标题栏中的“关闭”按钮，或等待程序调用 close 方法。

## GraphicsCanvas 类

- c.clear()
  此方法通过删除先前在画布上绘制的所有几何形状和文本来清除画布。

- c.drawArc(x, y, diameter, startAngle, extent)
  此方法在画布上绘制圆弧。用于绘制圆弧的样式通过 setarcstyle 方法指定。默认样式 ("slice") 绘制扇形。
  **参数:**
  x y 圆弧边界正方形左上角的坐标
  diameter 绘制圆弧的圆的大小（以整数给出）
  startAngle 圆弧开始处围绕圆周外部的角度（以度为单位）。零度角是通过圆中心并平行于 x 轴的直线
  extent 以度为单位给出的圆弧大小
  **返回:**
  唯一标识画布上圆弧、弦或扇形的整数值

- c.drawLine(x1, y1, x2, y2)
  此方法在两点之间绘制一条线。
  **参数:**
  x1, y1 起点的坐标（以整数给出）
  x2, y2 终点的坐标（以整数给出）
  **返回:**
  唯一标识画布上线条的整数值

- c.drawOval(x, y, width, height)
  此方法在画布上绘制一个椭圆。
  **参数:**
  x, y 边界矩形左上角的坐标
  width, height 边界矩形的宽度和高度
  **返回:**
  唯一标识画布上椭圆的整数值

- c.drawPoint(x, y)
  此方法在画布上绘制一个点。
  **参数:**
  x, y 点的坐标（以整数给出）
  **返回:**
  唯一标识画布上点的整数值

- c.drawPoly(sequence)
- c.drawPoly(x1, y1, x2, y2, x3, y3, ...)
  此方法使用提供的一系列 x 和 y 坐标作为顶点在画布上绘制多边形。坐标可以作为单个参数在序列容器中提供，也可以作为多个参数提供。
  **参数:**
  sequence 指定多边形顶点坐标的整数值列表或元组。它必须至少包含六个值
  x1, y1, x2, y2, x3, y3, ... 多边形顶点的整数坐标
  **返回:**
  唯一标识画布上多边形的整数值

- c.drawRect(x, y, width, height)
  此方法在画布上绘制一个矩形。
  **参数:**
  x, y 矩形左上角的坐标
  width, height 矩形的宽度和高度
  **返回:**
  唯一标识画布上矩形的整数值





- **c.drawText(x, y, text)**
  此方法在画布上绘制文本。文本相对于锚点 (x, y) 进行绘制。锚点的默认位置是支持文本的边界框的西北角。如果字符串包含换行符，将绘制多行文本。

  **参数：**
  - x, y 锚点的坐标
  - text 要绘制的文本字符串

  **返回值：**
  - 在画布上唯一标识文本的整数值

- **c.drawVector(x1, y1, x2, y2)**
  此方法在两点之间绘制一条线，并在终点处带有箭头。

  **参数：**
  - x1, y1 起点的坐标，给定为整数
  - x2, y2 终点的坐标，给定为整数

  **返回值：**
  - 在画布上唯一标识矢量的整数值

- **c.height()**
  此方法返回画布的高度（垂直尺寸）。

  **返回值：**
  - 画布的高度

- **c.width()**
  此方法返回画布的宽度（水平尺寸）。

  **返回值：**
  - 画布的宽度

- **c.setAnchor(position)**
  此方法设置在画布上绘制新文本时使用的锚点位置。位置是围绕文本的边界框上的一个点，以地理方向指定。

  **参数：**
  - position 锚点位置，给定为字符串，必须是 "n"、"s"、"e"、"w"、"nw"、"ne"、"sw"、"se" 或 "center" 之一

- **c.setArcStyle(style)**
  此方法设置在画布上绘制新圆弧时使用的样式。圆弧有三种绘制方式：作为扇形（从圆周到圆心绘制线条）、作为圆弧（仅绘制圆周部分）或作为弦（用直线连接圆弧的两端）。

  **参数：**
  - style 圆弧样式，给定为字符串，必须是 "slice"、"arc" 或 "chord" 之一

- **c.setBackground(name)**
- **c.setBackground(red, green, blue)**
  此方法设置画布的背景颜色。颜色可以通过名称或其红、绿、蓝分量的值来指定。

  **参数：**
  - name 颜色名称，给定为字符串
  - red, green, blue 范围为 0 到 255 的整数

- **c.setColor(name)**
- **c.setColor(red, green, blue)**
  此方法将在画布上绘制新形状和文本时使用的填充色和描边色都设置为相同的颜色。颜色可以通过名称或其红、绿、蓝分量的值来指定。

  **参数：**
  - name 颜色名称，给定为字符串
  - red, green, blue 范围为 0 到 255 的整数

- **c.setFill()**
- **c.setFill(name)**
- **c.setFill(red, green, blue)**
  此方法设置用于填充在画布上绘制的新形状的颜色。颜色可以通过名称或其红、绿、蓝分量的值来指定。如果未给出参数，则清除填充颜色。

  **参数：**
  - `name` 颜色名称，给定为字符串
  - `red`、`green`、`blue` 范围为 0 到 255 的整数

- **c.setFont(family, style, size)**
  此方法设置在画布上绘制新文本时使用的字体。字体由三个特征指定：系列、大小和样式。

  **参数：**
  - `family` 字体名称，给定为字符串，必须是 "arial"、"courier"、"times" 或 "helvetica" 之一
  - `style` 字体样式，给定为字符串，必须是 "normal"、"bold"、"italic" 或 "bold italic" 之一
  - `size` 字体的点大小，给定为正整数

- **c.setHeight(size)**
  此方法更改画布的高度。

  **参数：**
  - `size` 指示新高度的正整数

- **c.setJustify(style)**
  此方法设置在画布上绘制多行文本时使用的对齐方式。

  **参数：**
  - `style` 对齐方式，给定为字符串，必须是 "left"、"right" 或 "center" 之一

- **c.setLineWidth(size)**
  此方法设置在画布上绘制的新线条的宽度。

  **参数：**
  - `size` 大于等于 0 的整数值

- **c.setLineStyle(style)**
  此方法设置在画布上绘制新线条时使用的样式。线条可以是实线或虚线。

  **参数：**
  - `style` 线条样式，给定为字符串，必须是 "solid" 或 "dashed" 之一

- **c.setOutline()**
- **c.setOutline(name)**
- **c.setOutline(red, green, blue)**
  此方法设置用于在画布上绘制新线条和文本的颜色。颜色可以通过名称或其红、绿、蓝分量的值来指定。如果未给出参数，则清除描边颜色。

  **参数：**
  - `name` 颜色名称，给定为字符串
  - `red`、`green`、`blue` 范围为 0 到 255 的整数

- **c.setWidth(size)**
  此方法更改画布的宽度。

  **参数：**
  - `size` 指示新宽度的正整数

## ImageWindow 类

- **w = ImageWindow()**
- **w = ImageWindow(width, height)**
  此函数创建一个新的图像窗口，可在其中显示 RGB 彩色图像。除非提供宽度和高度值，否则大小默认为 400 x 400 像素。

  **参数：** width, height 窗口中包含的图像的大小
  **返回值：** 图像窗口对象

- **w.close()**
  此方法关闭图像窗口并将其从桌面上永久移除。图像窗口关闭后无法再使用。

- **w.getPixel(row, col)**
  此方法以包含红、绿、蓝分量值的 3 元组形式返回图像中特定像素的颜色。

  **参数：** row, col 像素的垂直和水平坐标
  **返回值：** 包含颜色分量值的元组

- **w.hide()**
  此方法隐藏或图标化图像窗口。窗口保持打开和可用，但在桌面上不可见。如果窗口无效，将引发异常。

- **w.isValid()**
  此方法确定图像窗口是否有效（已打开）。

  **返回值：** 如果图像窗口有效（已打开）则为 True，如果已关闭则为 False

- **w.setPixel(row, col, red, green, blue)**
- **w.setPixel(row, col, color)**
  此方法设置图像中特定像素的颜色。颜色可以通过其红、绿、蓝分量的单独值来指定，也可以通过包含三个分量值（红、绿、蓝）的 3 元组来指定。

  **参数：**
  - row, col 像素的垂直和水平坐标
  - color 包含范围为 0 到 255 的三个整数的元组
  - red, green, blue 范围为 0 到 255 的整数

- **w.setTitle(title)**
  此方法设置要显示在窗口标题栏中的文本。

  **参数：** title 窗口标题，给定为字符串。

- **w.show()**
  此方法在桌面上显示图像窗口。如果窗口无效，将引发异常。

- **w.wait()**
  此方法保持图像窗口打开，并等待用户单击标题栏中的“关闭”按钮或程序调用 close 方法。

## 二进制数

十进制表示法将数字表示为 10 的幂，例如

```
1729_decimal = 1 x 10^3 + 7 x 10^2 + 2 x 10^1 + 9 x 10^0
```

选择 10 没有特别原因，除了几个历史数字系统源于人们用手指计数。其他数字系统，使用 12、20 或 60 为基数，在人类历史上被各种文化所使用。然而，计算机使用基数为 2 的数字系统，因为构建使用两个值的电子硬件要容易得多，这两个值可以由电流是断开还是通电来表示，而表示 10 个不同的电气信号值则要困难得多。用基数 2 写出的数字也称为 _二进制_ 数字。

例如，

```
1101_binary = 1 x 2^3 + 1 x 2^2 + 0 x 2^1 + 1 x 2^0 = 8 + 4 + 1 = 13
```

对于“小数”点后的数字，使用 2 的负幂。

```
1.101_binary = 1 x 2^0 + 1 x 2^-1 + 0 x 2^-2 + 1 x 2^-3
= 1 + 1/2 + 1/8
= 1 + 0.5 + 0.125 = 1.625
```

一般来说，要将二进制数转换为其十进制等效值，只需计算值为 1 的数字对应的 2 的幂，然后将它们相加。表 1 显示了 2 的首批幂。

要将十进制整数转换为其二进制等效值，不断将整数除以 2，并记录余数。当数字为 0 时停止。然后将余数作为二进制数写出，从 _最后_ 一个开始。例如，

- 100 ÷ 2 = 50 余 0
- 50 ÷ 2 = 25 余 0
- 25 ÷ 2 = 12 余 1
- 12 ÷ 2 = 6 余 0
- 6 ÷ 2 = 3 余 0
- 3 ÷ 2 = 1 余 1
- 1 ÷ 2 = 0 余 1

因此，100_十进制_ = 1100100_二进制_。





相反，要将小于1的小数转换为其二进制格式，不断乘以2。如果结果大于1，则减去1。当数字为0时停止。然后使用小数点前的数字作为小数部分的二进制数字，从*第一个*开始。例如，

```
0.35 * 2 = 0.7
0.7 * 2 = 1.4
0.4 * 2 = 0.8
0.8 * 2 = 1.6
0.6 * 2 = 1.2
0.2 * 2 = 0.4
```

这里模式重复。也就是说，0.35的二进制表示为0.01 0110 0110 0110 ...

要将任何浮点数转换为二进制，请分别转换整数部分和小数部分。

| 幂 | 十进制值 |
|---|---|
| 2⁰ | 1 |
| 2¹ | 2 |
| 2² | 4 |
| 2³ | 8 |
| 2⁴ | 16 |
| 2⁵ | 32 |
| 2⁶ | 64 |
| 2⁷ | 128 |
| 2⁸ | 256 |
| 2⁹ | 512 |
| 2¹⁰ | 1,024 |
| 2¹¹ | 2,048 |
| 2¹² | 4,096 |
| 2¹³ | 8,192 |
| 2¹⁴ | 16,384 |
| 2¹⁵ | 32,768 |
| 2¹⁶ | 65,536 |

## 补码整数

Python对负整数使用“补码”表示法。要形成一个整数的负值，

- 翻转所有位。
- 然后加1。

例如，要将–13计算为8位值，首先翻转00001101的所有位得到11110010。然后加1：

```
-13 = 11110011
```

对负数进行加法不需要特殊规则。只需遵循正常的加法规则，如果数字和前一位进位之和为2或3，则向下一位进位。例如，

```
  1 1111 111
+13   0000 1101
-13   1111 0011
----------------
   1 0000 0000
```

但只有最后8位有效，因此+13和–13相加等于0，正如它们应该的那样。

特别是，–1的补码表示为1111 ... 1111，所有位都设置为1。

补码数的最左位如果数为正或零则为0，如果为负则为1。

## 位和移位操作

Python中有四种位操作：一元取反(~)和二进制与(&)、或(|)、异或(^)，后者通常称为xor。

表2和表3显示了Python中位操作的真值表。当将位操作应用于整数值时，操作在相应的位上执行。

例如，假设你想计算46 & 13。首先将两个值都转换为二进制：46decimal = 101110binary（实际上作为32位整数是00000000000000000000000000101110），13decimal = 1101binary。现在组合相应的位：

```
0....00101110
& 0....0001101
----------------
0....0001100
```

答案是1100binary = 12decimal。

| a | ~a |
|---|---|
| 0 | 1 |
| 1 | 0 |

表3 二进制与、或和异或操作

| a | b | a & b | `a | b` | a ^ b |
|---|---|---|---|---|
| 0 | 0 | 0 | 0 | 0 |
| 0 | 1 | 0 | 1 | 1 |
| 1 | 0 | 0 | 1 | 1 |
| 1 | 1 | 1 | 1 | 0 |

你有时会看到`|`运算符被用来组合两个位模式。例如，符号常量`BOLD`的值为1，符号常量`ITALIC`的值为2。二进制`or`组合`BOLD | ITALIC`同时设置了粗体和斜体位：

```
0 ....0000001
| 0 ....0000010
0 ....0000011
```

除了对单个位进行操作的操作之外，还有两个`shift`操作，它们获取数字的位模式并按给定位数向左或向右移位。

左移(`<<`)将所有位向左移动，在最低有效位中填充零。向左移动`n`位的结果与乘以`2^n`相同。右移(`>>`)将所有位向右移动，传播符号位。因此，结果与整数除以`2^n`相同，适用于正值和负值。

表达式`1 << n`生成一个位模式，其中第`n`位被设置（其中第`0`位是最低有效位）。

要设置数字的第`n`位，执行操作`x = x | 1 << n`

要检查第`n`位是否被设置，执行测试`if ((x & 1 << n) != 0) :`

![](img/750b92790cdabe8df976962ba8bc905d_689_0.png)

![](img/750b92790cdabe8df976962ba8bc905d_689_1.png)

**图1** 移位操作

**抽象类** 无法实例化的类。

**抽象方法** 具有名称、参数变量和返回类型但没有实现的方法。

**访问器方法** 访问对象但不更改它的方法。

**实际参数** 实际传递给函数或方法的参数。

**算法** 解决问题的一种明确、可执行且终止的规范。

**API（应用程序编程接口）** 用于构建程序的代码库。

**参数** 在函数或方法调用中提供的值，或由运算符组合的值之一。

**赋值** 将新值放入变量。

**关联** 类之间的一种关系，可以从一个类的对象导航到另一个类的对象，通常通过遵循对象引用。

**非对称边界** 包含起始索引但不包含结束索引的边界。

**大O表示法** 表示法g(n) = O(f(n))，表示函数g的增长率受函数f关于n的增长率的限制。例如，10n^2 + 100n - 1000 = O(n^2)。

**二进制文件** 值以其二进制表示形式存储且不能作为文本读取的文件。

**二元运算符** 接受两个参数的运算符，例如x + y中的+。

**二分查找** 在有序序列中查找值的快速算法。它在每一步将搜索范围缩小到序列的一半。

**位** 二进制数字；最小的信息单位，有两个可能的值：0和1。由n位组成的数据元素有2^n个可能的值。

**函数体** 函数或方法或语句块的所有语句。

**布尔运算符** 可以应用于布尔值的运算符。Python有三个布尔运算符：and、or和not。

**布尔类型** 具有两个可能值的类型：True和False。

**越界错误** 尝试访问合法范围之外的序列元素。

**错误** 编程错误。

**内置函数** 由语言本身定义的函数，无需导入模块即可使用。

**字节** 由八位组成的数字。基本上所有当前制造的计算机都使用字节作为内存中最小的存储单元。

**字节码** Python虚拟机的指令。

**调用栈** 当前已调用但尚未终止的所有方法和函数的有序集合，从当前方法或函数开始，以main结束。

**区分大小写** 区分大写和小写字符。

**中央处理器（CPU）** 执行机器指令的计算机部分。

**字符** 单个字母、数字或符号。

**类** 程序员定义的数据类型。

**类变量** 在类中定义的变量，对整个类只有一个值，可以被该类的任何方法访问和更改。

**命令行** 用户在DOS或UNIX中启动程序或在Windows命令窗口中输入的行。它由程序名后跟任何必要参数组成。

**注释** 帮助人类读者理解程序某一部分的说明；解释器会忽略它。

**编译器** 将高级语言（如Python）中的代码翻译成机器指令（如Python虚拟机的字节码）的程序。

**编译时错误** 在编译程序时检测到的错误。

**复合语句** 由标题和语句块组成的语句结构。标题以冒号(:)结尾。

**计算机程序** 由计算机执行的一系列指令。

**连接** 将一个字符串放在另一个字符串后面以形成新字符串。

**具体类** 可以实例化的类。

**常量** 程序无法更改的值。在Python中，常量通常由全大写字母组成的名称命名。

**构造函数** 用于初始化新实例化对象的一系列语句。

**容器** 一种数据结构，如列表，可以保存对象集合并提供管理和访问集合的机制。

**数据成员** 实例变量的另一个名称。

**数据记录** 与共同实体相关的数据字段集合。

**数据类型** 见类型

**德摩根定律** 关于逻辑运算的定律，描述了如何否定由and和or运算形成的表达式。

**调试器** 允许用户一次运行另一个程序的一步或几步、停止执行并检查变量以分析其中错误的程序。

**字典** 保持键和值对象之间关联的容器。

**目录** 磁盘上可以保存文件或其他目录的结构；也称为文件夹。

**点表示法** 用于调用方法或访问实例对象的表示法object.method(arguments)或object.variable。

**驱动模块** 一组模块中程序执行开始的主模块。

**动态方法查找** 在运行时选择要调用的方法。在Python中，动态方法查找考虑实际对象（隐式参数）的类以选择适当的方法。





- **封装** 对实现细节的隐藏。

- **转义字符** 文本中不按字面意思解释，而是与其后的字符或字符组合时具有特殊含义的字符。在 Python 字符串中，\ 字符是转义字符。

- **转义序列** 以转义字符开头的一系列字符，例如 \n 或 \'。

- **异常** 一个类，用于发出信号，指示发生了阻止程序正常继续的条件。当发生此类条件时，会引发异常类的一个对象。

- **异常处理程序** 当特定类型的异常被引发并捕获时获得控制权的一系列语句。

- **表达式** 由常量、变量、函数和方法调用以及组合它们的运算符构成的语法结构。

- **扩展名** 文件名的最后一部分，用于指定文件类型。例如，扩展名 .py 表示 Python 文件。

- **斐波那契数** 数字序列 1, 1, 2, 3, 5, 8, 13, ...，其中每一项都是其前两项之和。

- **文件** 存储在磁盘上的字节序列。

- **文件标记** 随机访问文件中下一个要读取或写入的字节的位置。可以移动它以访问文件中的任何字节。

- **标志** 参见布尔类型

- **浮点数** 可以具有小数部分的数字。

- **地板除** 取两个整数的商并丢弃余数。在 Python 中，// 符号表示地板除。例如，11 // 4 是 2，而不是 2.75。

- **文件夹** 参见符号目录

- **形式参数** 参数变量。

- **格式运算符** 用于生成格式化字符串的百分号（%）。

- **函数** 可以多次调用的一系列语句，其参数变量可以具有不同的值。

- **垃圾回收** 自动回收不再被引用的对象所占用的内存。

- **全局变量** 作用域不限于单个函数或方法的变量。

- **手动执行** 参见演练

- **硬盘** 一种在带有磁性涂层的旋转盘片上存储信息的设备。

- **硬件** 计算机或其他设备的物理设备。

- **哈希函数** 从对象计算出整数值的函数，使得不同的对象可能产生不同的值。

- **标题** 复合语句中以冒号 (:) 结尾的组件。

- **高级编程语言** 提供计算机抽象视图并允许程序员专注于其问题领域的编程语言。

- **IDE（集成开发环境）** 包含编辑器、编译器和调试器的编程环境。

- **不可变对象** 数据不可被修改的对象。

- **导入模块** 将单独的 Python 模块的内容包含在当前模块中以供使用。

- **继承** 更通用的超类与更专业的子类之间的关系。

- **初始化** 在创建变量时将其设置为明确定义的值。

- **内部类** 在另一个类内部定义的类。

- **类的实例** 其类型为该类的对象。

- **实例变量** 在类中定义的、类的每个对象都有其自身值的变量。

- **整数** 不能具有小数部分的数字。

- **字典序** 按字典中的相同顺序对字符串进行排序，即跳过所有匹配字符并比较两个字符串中第一个不匹配的字符。例如，在字典序中，“orbit”排在“orchid”之前。请注意，在 Python 中，与字典不同，排序区分大小写：2 排在 a 之前。

- **库** 可以包含在程序中的一组模块。

- **线性搜索** 通过依次检查每个元素来在容器（如集合或列表）中搜索对象。

- **列表** 一个可变序列，在添加或删除新元素时会动态增长或缩小。

- **字面量** 程序中固定值的表示法，例如 -2、3.14、6.02214115E23、“Harry”或“it”。

- **局部变量** 作用域为函数或方法的变量。

- **逻辑运算符** 参见布尔运算符。

- **逻辑错误** 语法正确的程序中的错误，导致其行为与规范不符。（一种运行时错误。）

- **循环** 重复执行的一系列指令。

- **循环及一半** 其终止决策既不在开头也不在结尾的循环。

- **机器码** 可以由 CPU 直接执行的指令。

- **魔法数字** 出现在程序中但没有解释的数字。

- **归并排序** 一种排序算法，先对数据结构的两半分别排序，然后将排序后的两半合并在一起。

- **方法** 具有一个名称、可能具有参数变量且可能返回值的一系列语句。方法（如同函数）可以以不同的参数变量值调用任意次数，但方法只能应用于为其定义的类型的对象。

- **修改读取** 在事件控制循环中读取的用户或文件输入，用于修改循环变量。与预读配合使用。

- **取模** 计算整数除法余数的 % 运算符。

- **修改器方法** 改变对象状态的方法。

- **互递归** 相互调用的协作函数或方法。

- **嵌套循环** 包含在另一个循环中的循环。

- **网络** 计算机和其他设备的互连系统。

- **换行符** 表示行结束的 "\n" 字符。

- **无参构造函数** 不接受参数的构造函数。

- **None 引用** 不引用任何对象的引用。

- **数字字面量** 程序中显式写为数字的固定值，例如 -2 或 6.0221415E23。

- **对象** 类类型的值。

- **面向对象编程** 通过发现对象、其属性及其关系来设计程序。

- **对象引用** 表示内存中对象位置的值。

- **偏一错误** 一个常见的编程错误，其中某个值比应该的值大一或小一。

- **打开文件** 为读取或写入做好文件准备。

- **运算符** 表示数学或逻辑运算的符号，例如 + 或 &&。

- **运算符结合性** 规定相同优先级运算符执行顺序的规则。例如，在 Python 中，- 运算符是左结合的，因为 a - b - c 被解释为 (a - b) - c，而 ** 是右结合的，因为 a ** b ** c 被解释为 a ** (b ** c)。

- **运算符优先级** 规定先求值哪个运算符的规则。例如，在 Python 中，and 运算符的优先级高于 or 运算符。因此 a or b and c 被解释为 a or (b and c)。（参见附录 B。）

- **越界错误** 尝试访问索引不在有效索引范围内的元素；界限错误。

- **重载** 为方法名称赋予多个含义。

- **重写** 在子类中重新定义方法。

- **参数传递** 在调用方法或函数时指定作为参数的表达式。

- **参数变量** 方法或函数中在调用时用值初始化的变量。

- **排列** 一组值的重新排列。

- **多态** 根据隐式参数的实际类型，在多个同名方法中选择一个方法。

- **主存储器** 只要有电力就能存储数据的电子电路。

- **预读** 在事件控制循环开始前读取的用户或文件输入，用于初始化循环变量。与修改读取配合使用。

- **原始类型** 由语言本身提供的数据类型。

- **编程** 设计和实现计算机程序的行为。

- **提示符** 告诉用户提供输入的字符串。





- **伪代码** 对程序或算法动作的高层次描述，使用英语和非正式编程语言语法的混合。

- **公共接口** 类中可被所有客户端访问的特性（方法、变量和嵌套类型）。

- **Python 解释器** 将 Python 源代码翻译成字节码并在 Python 虚拟机中执行的程序。

- **Python shell** 可用于与 Python 解释器交互的用户界面。

- **快速排序** 通常较快的排序算法，选取一个称为基准的元素，将序列分为小于基准和大于基准的元素，然后递归排序子序列。

- **引发异常** 通过终止程序的正常控制流并将控制权转移到匹配的 except 子句来指示异常情况。

- **随机访问** 无需读取前面的值即可直接访问任何值的能力。

- **递归** 通过将输入分解为更简单的值并对其应用相同策略来计算结果的策略。

- **递归函数或方法** 可以用更简单的值调用自身的函数或方法。它必须在不调用自身的情况下处理最简单的值。

- **重定向** 将程序的输入或输出链接到文件，而不是键盘或显示器。

- **引用** 参见对象引用

- **正则表达式** 根据内容定义一组匹配字符串的字符串。正则表达式的每个部分可以是特定必需字符；一组允许字符中的一个，如 [abc]，可以是范围如 [a-z]；不在一组禁止字符中的任何字符，如 [0-9]；一个或多个匹配的重复，如 [0-9]+，或零个或多个，如 [AGT]；一组替代中的一个，如 and|end|but；或各种其他可能性。例如，"[A-Za-z][0-9]*" 匹配 "Cloud9" 或 "007" 但不匹配 "Jack"。

- **关系运算符** 比较两个值并产生布尔结果的运算符。

- **保留字** 在编程语言中具有特殊含义，因此程序员不能将其用作名称的单词。

- **返回值** 方法或函数通过 return 语句返回的值。

- **舍入误差** 由于计算机只能存储浮点数的有限位数而引入的误差。

- **运行时错误** 语法正确但导致程序与其规范不一致的错误。

- **作用域** 定义变量的程序部分。

- **辅助存储** 在没有电力的情况下仍能保持的存储；例如，硬盘。

- **选择排序** 反复查找并移除最小元素，直到没有元素剩余的排序算法。

- **哨兵** 输入中不作为实际输入值使用，而是用于标志输入结束的值。

- **序列** 存储可通过整数索引访问的值集合的容器。

- **顺序访问** 按顺序访问值而不跳过任何值。

- **顺序查找** 参见线性查找

- **集合** 存储无序集合并提供高效添加、定位和移除元素的容器。

- **短路求值** 如果表达式的其余部分不能改变结果，则仅对表达式的一部分进行求值。

- **符号位** 二进制数中指示数字是正还是负的位。

- **软件** 操作计算机或其他设备所需的无形指令和数据。

- **源代码** 在计算机上执行前需要翻译的编程语言指令。

- **源文件** 包含编程语言（如 Python）指令的文件。

- **标准库** 随解释器一起提供并可在每个 Python 程序中使用的模块集合。

- **状态** 对象的当前值，由对其调用的所有方法的累积作用决定。

- **语句** 程序中的语法单元。在 Python 中，语句要么是简单语句，要么是复合语句。

- **语句块** 一组或多个语句的集合，它们都缩进到相同的缩进级别。

- **逐步求精** 通过将问题分解为更小的问题，然后进一步分解这些更小的问题来解决问题。

- **字符串** 字符序列。

- **字符串字面量** 在源代码中显式指定字符的字符串。

- **桩** 功能无或极少的函数或方法。

- **子类** 从超类继承变量和方法的类，但也可以添加实例变量、添加方法或重新定义方法。

- **超类** 更专业化的类（子类）从中继承的通用类。

- **对称边界** 包含起始索引和结束索引的边界。

- **语法** 定义如何在特定编程语言中形成指令的规则。

- **语法图** 语法规则的图形表示。

- **语法错误** 不遵循编程语言规则并被编译器拒绝的指令。（一种编译时错误。）

- **制表符** "\t" 字符，将行上的下一个字符推进到下一个固定位置（称为制表符停止位）。

- **表格** 元素由行和列索引指定的表格式排列。

- **终端窗口** 用于通过文本命令与操作系统交互的窗口。

- **文本编辑器** 用于输入文本文件内容的软件应用程序，如程序的语句或数据文件的内容。

- **文本文件** 以文本表示形式存储值的文件。

- **标记** 来自输入源的连续字符序列，为分析输入目的而归为一类。例如，标记可以是非空白字符的序列。

- **跟踪消息** 在程序运行期间为调试目的打印的消息。

- **回溯** 调用堆栈的打印输出，列出所有当前挂起的方法调用。

- **元组** 类似于列表的不可变序列。

- **类型** 命名的值集及其可执行的操作。

- **一元运算符** 具有一个参数的运算符。

- **Unicode** 一种为世界各地脚本中使用的字符分配由两个字节组成的代码值的标准代码。Python 将所有字符存储为其 Unicode 值。

- **单元测试** 与程序其余部分隔离，单独测试函数或方法。

- **用户定义的数据类型** 由语言未提供、由用户定义的数据类型。在 Python 中，类定义用于指定用户定义的数据类型。

- **变量** 程序中标识可保存不同值的存储位置的符号。

- **虚拟机** 模拟 CPU 的程序，可以在各种实际机器上高效实现。给定的 Python 字节码程序可以由任何 Python 虚拟机执行，无论运行虚拟机本身使用哪个 CPU。

- **演练** 对计算机程序的逐步手动模拟。

- **空白** 仅由空格、制表符和换行符组成的任何序列。

- **窗口** 包含框架和标题栏的桌面组件。

- **包装类** 为现有类提供新的简化接口的类。

## INDEX

- 24 位真彩色, 370
- >> (尖括号), 屏幕提示符, 9
- * (星号)
    - 乘法运算符, 37
    - 复制运算符, 287
    - 字符串重复运算符, 50
- ** (星号), 指数运算符, 38
- \ (反斜杠)
    - 转义字符, 54
    - 在文件名中, 345
    - 在字符串字面量中, 345
    - 作为字符串字面量, 54
- : (冒号)
    - 在复合语句中, 95
    - 在字典键/值对中, 415
    - 切片运算符, 290
- { } (花括号), 405, 415, 420
- " (双引号), 字符串指示符, 12
- = (等号), 赋值运算符, 31–32
- == (等号), 关系运算符, 97–100, 287
- != (感叹号, 等号), 关系运算符, 97–100, 287
- > (大于), 关系运算符, 97–100
- >= (大于, 等于), 关系运算符, 97–100
- # (井号), 注释指示符, 35
- < (小于), 关系运算符, 97–100, 623
- <= (小于, 等于), 关系运算符, 97–100
- - (减号), 减法运算符, 37
- ( ) (圆括号)
    - 在算术表达式中, 98
    - 在连接表达式行中, 45
    - 运算顺序, 38
    - 不平衡, 43–44
- % (百分号)
    - 取模运算符, 39
    - 字符串格式运算符, 57
- + (加号)
    - 加法运算符, 37
    - 连接列表, 287
    - 连接字符串, 192–194
- ' (单引号), 字符串指示符, 12
- / (斜杠), 除法运算符, 37
- // (斜杠), 向下取整除法运算符, 39
- [ ] (方括号), 表示可选参数, 41
- [ ] (方括号), 索引运算符
    - 添加字典键值, A–12
    - 获取字典键值, A–12
    - 获取列表元素位置, A–13
    - 替换列表元素, A–13
- [ ] (方括号), 下标运算符
    - 添加字典元素, 416
    - 更改字典键值, 416
    - 创建列表, 288
    - 获取字典键值, 416
- _ (下划线)
    - 实例变量名, 447
    - 在变量名中, 33

### A

- 短信中的缩写, 翻译
    - (示例), 422–424
- 中止程序。参见终止程序。
- abs 函数, 40–417, A-8。另请参见 fabs 函数。
- 绝对值, 40–417, A-8, A-21
- 抽象类, 529
- 抽象方法, 529
- 访问器方法, 451
- acos 函数, A–20
- add 方法, 405–406, 409, A–14
- Adelman, Leonard, 366–367
- 算法
    - 调整, 303–304
    - 与实物的类比, 310–313
    - 组合, 303–304
    - 比较汽车购买, 19–20
    - 定义, 18
    - 用伪代码描述, 17–18, 19
    - 设计, 16–18
    - 用于加密, 366–367
    - 执行, 18
    - 终止, 18
    - 铺地板, 20–22
    - 无歧义, 18
    - 使用列表。参见列表算法。
- 算法, 运行时间测量
    - 对数时间, 617–618
    - 对数时间, 621–622
    - 二次时间, 618–619
    - 选择排序, 600–602
    - 三角形模式, 619–620
- 别名, 281–282, 479
- 字母表, 国际, 54
- Altair 8800, 257





## A

- 分析机, 613
- analyzedata.py 程序, 385–387
- 锚位置, 设置, A-26
- and 运算符
  - 德·摩根定律, 123–124
  - 取反, 123–124
  - 与 or 运算符相比, 121–122
  - 优先级, 119
- ANSI（美国国家标准学会）, 414
- append 方法, 284, 287–289
- 追加列表元素, 284, 289
- Apple II, 257
- 查找近似解, 196–197, 575–580
- 反余弦, A-20
- 反正弦, A-20
- 弧形样式, 设置, A-26
- 反正切, A-20
- 绘制弧形（图形）, A-25
- 参数
  - 默认, 455
  - 在函数中。参见 函数, 参数。
  - 从命令行发出, 357–360
  - 命名, 456
- argv 变量, A-23
- 亚利安火箭事件, 390
- 算术。另请参见 函数; 数学函数; 数字。
  - 在赋值语句中, 44
  - 基本语句, 37–38
  - 不带分数的除法。参见 地板除法。
  - 幂运算, 38
  - 地板除法, 39
  - 运算符, 37
  - 运算顺序, 38
  - 幂, 38
  - 优先级, 38
  - 余数, 39
- 算术表达式。参见 表达式。
- 人工智能, 135
- ASCII 编码, 356
- Unicode 的 ASCII（拉丁）子集, A-2
- asin 函数, A-20
- 赋值运算符 (=), 31–32
- 赋值语句, 31, 44
- 运算符结合性, A-4
- 星号 (*)
  - 乘法运算符, 37
  - 复制运算符, 287
  - 字符串重复运算符, 50
- 双星号 (**) 指数运算符, 38
- atan 函数, A-20
- atan2 函数, A-20
- 奥古斯塔·艾达, 613
- 求平均值
  - 考试成绩, 工作示例, 188–189
  - 数值, 使用循环, 173

## B

- 查尔斯·巴贝奇, 613
- 婴儿名字, 363–366
- babynames.py 程序, 365–366
- 背景颜色, 设置, A-26
- 反斜杠 (\)
  - 转义字符, 54
  - 在文件名中, 345
  - 作为字符串字面量, 345
  - 作为字符串字面量, 54
- 回溯, 575–580
- 文件备份副本, 10
- 银行账户类, 466–469
- 条形图（示例程序）, 68, 70–71
- barchart1.py 程序, 68
- barchart2.py 程序, 68
- 自然对数的底, A-20
- 大端字节序, 370
- 大 O 表示法, 603–604
- 二进制文件。另请参见 BMP 图像文件。
  - 描述, 368
  - 文件标记, 369
  - 打开, 368–369
  - 随机访问, 369–370
  - 读取, 368–369, A-19
  - 与文本文件相比, 368
  - 写入, 368–369
- 二进制数, A-29–A-30
- 二分查找, 615–617, 622
- binarysearch.py 程序, 616
- 位操作, A-31–A-32
- 空白。参见 空格。
- BMP 图像文件。另请参见 二进制文件。
  - 24 位真彩色, 370
  - 大端字节序, 370
  - 显示, 371–374
  - 小端字节序, 370
  - 概述, 373–377
  - 处理, 371–377
  - 读取, 373–374
  - 写入, 374–377
- 主体函数, 222–223
- bool 数据类型, 118
- 乔治·布尔, 118
- 布尔运算符。另请参见 比较; 特定运算符。
  - 定义, 118
  - 反转条件, 120
  - 概述, 118–120
  - 优先级, 119
  - 处理哨兵值, 168
  - 示例程序, 120–121
  - 短路求值, 118
- 布尔变量, 118
- 边界框, 71
- 缓冲区溢出攻击, 283
- 第一个错误, 162
- builtins.py 程序, 426–427
- 绘制靶心（工作示例）, 197–200
- builtins.py 程序, 199–200
- 按引用, 函数调用, 300
- 按值, 函数调用, 300
- 字节码, 从源代码翻译, 10–11。另请参见 Python 解释器。
- bytes 函数, A-8
- 创建字节序列, A-8

## C

- 尤利乌斯·凯撒, 358
- 凯撒密码, 358–360
- 手工计算, 45–47
  - 运行总计, 173
- 计算, 示例
  - 邮票成本, 63–64
  - 课程成绩, 248–251
  - 立方体体积, 222–225
  - 考试成绩, 304–306
  - 金字塔体积, 232
  - 旅行时间, 47–48
- 调用函数
  - 从函数内部, 224
  - 概述, 40–41
  - print 函数, 12
  - 按引用, 300
  - 返回值, 40
  - 语法, 40
  - 按值, 300
- 画布实例, 33
- 画布。另请参见 绘图。
  - 访问, 66–67
  - 锚位置, 设置, A-26
  - 弧形样式, 设置, A-26
  - 背景颜色, 设置, A-26
  - 清除, A-24
  - 创建, 66
  - 在其上绘图, 67, 68–72
  - 填充颜色, 设置, A-26, A-27
  - 字体, 指定, A-27
  - 获取其引用, A-24
  - 高度, 获取, A-26
  - 高度, 设置, A-27
  - 对齐方式, 设置, A-27
  - 线条样式, 设置, A-27
  - 线条宽度, 设置, A-27
  - 轮廓颜色, 设置, A-26, A-27
  - 示例程序, 67
  - 宽度, 获取, A-26
  - 宽度, 设置, A-27
- canvas 方法, 66–67, A-24
- cardemo.py 程序, 520
- car.py 程序, 519
- 汽车建模, 517–520
  - 购买比较算法, 19–20
  - 自动驾驶, 135
- 笛卡尔坐标系, 68
- 字符串大小写转换, 129
  - 其方法, A-16, A-18
  - 字符串处理, 193
  - 大写/小写, 52–53
- 大小写敏感, 7
- CashRegister 类, 450–462
- cashRegister.py 程序, 470–471
- cashRegister.py 程序, 459
- ceil 函数, A-20
- 上取整值, A-20
- 中央处理器 (CPU), 3–4
- 链式关系运算符, 122–123
- 字符编码, 356
- 字符去除, 347–348
- 字符。另请参见 字符串。
  - 代码值, 53
  - 比较。参见 关系运算符。
  - 定义, 48
  - 国际字母表, 54
  - Unicode, 50, 54
- chr 函数, 53, A-8
- cipher.py 程序, 358–360
- 圆
  - 绘制, 71–72
  - 相交, 131–134
- circles.py 程序, 133–134
- class 语句, 447–448
- 类变量, 460–461
- 类。另请参见 子类; 超类。
  - 抽象, 529
  - 用于银行账户, 466–469
  - 用于收银机, 450–462
  - 具体, 529
  - 示例。参见 CashRegister 类; Fraction 类。
  - 操作指南练习, 463–466
  - 实现, 446–450, 463–466
  - 实例变量, 447
  - 模式。参见 模式, 用于对象数据。
  - 私有实现, 451
  - 测试, 461–462
  - 类型测试, 350
  - 工作示例, 466–469, 491–493
  - 包装器, 542
- 用于绘制几何形状的类
  - 基类, 539–541
  - 基本形状, 541–544
  - 复杂形状, 544–547
  - 复合形状, 544–547
  - 层次结构, 541–544
  - 概述, 538–539
  - 矩形, 541–544
  - 示例程序, 543–544
  - 正方形, 541–544
- 类, 公共接口
  - 定义, 445
  - 指定, 450–451
- clear 方法
  - 画布, A-24
  - 字典, A-13
  - 集合, A-15
- 清除
  - 画布, A-24
  - 字典, A-13
  - 集合, 406, 409
- close 方法
  - 文件, 353, A-18
  - 图形窗口, A-24
  - 图像窗口, A-28
  - 文本文件, 342–343
- 关闭
  - 图形窗口, A-24
  - 图像窗口, A-28
- 关闭文件
  - close 方法, 353, A-18
  - 在异常处理期间, 383
  - 文本, 342–343
- 代码复制, 239–241
- 字符的代码值, 53
- 硬币交换算法, 310–313
- 颜色
  - 在复合语句中, 95
  - 在字典键/值对中, 415
  - 切片运算符, 290
- 颜色
  - 24 位真彩色, 370
  - 背景, 设置, A-26
  - BMP 图像文件, 370
  - 清除, 70
  - 常用名称, 69
  - 使用颜色绘图, 69–71
  - 填充, 69–71, A-26, A-27
  - 其方法, 70
  - 输出, 69–71, A-26, A-27
  - 笔, 更改, 69
  - 像素, 获取/设置, A-28
  - 示例程序, 70–71
- 组合。参见 连接。
- 命令行参数, 357–360
- 注释符号 (#), 35
- 注释
  - 定义, 35
  - 文档字符串, 226
  - 示例, 11, 35–36
  - 在函数中, 226
  - 缩进, 95
  - 概述, 35–36
- compare2.py 程序, 120–121
- compare.py 程序, 99–100
- 比较。另请参见 布尔运算符; 关系运算符。
  - 相邻值, 175–177
  - 汽车购买, 19–20
  - 字符。参见 关系运算符。
  - 浮点数, 101
  - 数字。参见 关系运算符。
  - 对象, 623
  - 字符串。参见 关系运算符。
- 编译。定义, 14。另请参见 Python 解释器。
- 编译器。定义, 10。另请参见 Python 解释器。
- 编译时错误, 14
- 复合表达式, 95, 230–231
- 计算。参见 算术; 计算; 数字。
- 计算机组件
  - CPU (中央处理器), 3–4
  - 硬盘, 3
  - 输入, 4
  - 网络, 4
  - 输出, 4
  - 主存储, 3
  - 示意图, 4
  - 次级存储, 3
- 计算机程序。参见 程序。
- 计算机病毒
  - 局限性, 574–575
  - 标准化, 414
  - 无处不在的计算, 5
- 连接
  - 列表元素, 291
  - 列表, 287
  - 字符串, 49–50, 192–194
- 具体类, 529
- 条件表达式, 97
- 常量。另请参见 变量。
  - 定义, 34
  - 魔数, 37



- 构造函数
  - 调用，456
  - 默认参数，455
  - 默认实例变量，460
  - 命名参数，456
  - 概述，454-456
  - 用于子类，517
  - 用于超类，517-521
  - 语法，455
- 容器。另请参见 字典；列表；集合。
  - 复杂结构，424-429
  - 元素，计数，A-9
  - 遍历。另请参见 For 循环。
  - 求和元素值，A-12
- 转换。另请参见 int 函数。
  - 大小写，52-53, 129, 193
  - 弧度转角度，A-20
  - 整数转浮点数，A-8
  - 对象转字符串，A-11
  - 角度转弧度，A-21
  - 文本转数字，50, 56, 60
- 将数字转换为
  - 英文，243-246
  - 整数，A-9
  - 字符串，50
- 转换为字符串，字符串转换
- 将浮点数转换为
  - 整数，A-9
  - 数字，50
- 复制保护方案，200
- 复制列表，288, 290
- cos 函数，421, A-20
- 余弦，A-20
- 计算邮票成本（示例），63-64
- count 方法，124, A-16
- 计数控制循环，158
- counterdemo.py 程序，449-450
- counter.py 程序，449
- 计数
  - 容器元素，A-9
  - 字典元素，420, A-12
  - 事件，472-473
  - 列表元素，293, A-13
  - 列表匹配，293
  - 循环迭代，181
  - 匹配，循环算法，174
  - 集合元素，409, A-14
  - 字符串长度，A-15
  - 字符串匹配，190
  - 子字符串，A-16
- countwords.py 程序，412
- 计算课程成绩（示例），248-251
- CPU（中央处理器），3-4
- cubes.py 程序，225
- cubeVolume 函数，222-225
- 花括号（{ }），405, 415, 420

### D
- DARPA（国防高级研究计划局），135
- 数据记录，351-355, 421
- 数据表示，452-453
- 数据类型
  - 原始类型，32
  - 测试，530
  - 用户定义，32
  - 带小数的整数。另请参见 浮点数。
  - 不带小数的整数。另请参见 整数。
- 德·摩根，奥古斯都，123-124
- 德·摩根定律，123-124
- 调试
  - 第一个错误，162
  - 手动跟踪，108-109, 163-166
- def 关键字，222-223
- 定义循环，159
- 角度，从弧度转换，A-20
- degrees 函数，421, A-20
- 删除。另请参见 删除；去除。
- 丹佛机场，行李处理系统，116
- 开发程序。另请参见 编程。
- 模拟掷骰子
  - 分析公平性，306-309
- Die 类，491-493
  - 图形（示例），254-256
  - 随机数，195-196
- dice.py 程序，195-196, 308-309
- dict 类，A-12-A-13
- dict 函数，416, 420, A-8, A-12
- 字典。另请参见 列表；集合。
  - 清除，A-13
  - 创建，415-416, A-8, A-12
  - 定义，414
  - 重复键，416
  - 空，415-416
  - 遍历，416
  - items 函数，416-420, 421
  - 列表的字典，427-429
  - 映射，414
  - 示例程序，419-420
  - 集合的字典，424-427
  - 存储数据记录，421
  - 语法，415
- 字典，元素
  - 添加，416-417
  - 计数，A-12
  - 列出，A-13
  - 修改，416–417
  - 删除，417
- 字典，键值
  - 访问，416
  - 添加，A-12
  - 默认值，416
  - 定义，414
  - 获取，416, A-12–A-13
  - 列出，A-13
  - 测试，416
- 字典，键
  - 列出，A-13
  - 删除，A-13
  - 测试，A-12
- Dir 类，491–493
- 差分机，613
- difference 方法，408, A-15
- 集合之间的差异，408, 409, A-15
- 数字图像处理，374–377
- dirs.py 程序，261–262
- 目录。另请参见 文件夹。
- discard 方法，406, 409, A-15
- 除法运算符（/），37
- 不带小数的除法。另请参见 地板除法。
- 文档字符串，226
- 文档
  - 查找文档中的唯一单词（示例），411–412
  - OOXML 标准，414
- 涂鸦，200
- doubleIn.py 程序，159
- draw 方法，541–544
- drawArc 方法，A-25
- 绘图。另请参见 画布。
  - 条形图（示例程序），68, 70–71
  - 边界框，71
  - 靶心（示例），197–200
  - 笛卡尔坐标系，68
  - 圆，71–72
  - 圆弧，A-25
  - 颜色，69–71
  - 填充颜色，69–71
  - 填充形状，69–71
  - 几何形状，538–547。另请参见 特定形状
  - 插图，131–134
  - 线条，68, A-25
  - 一面国旗（操作指南），72–74
  - 轮廓颜色，69–71
  - 椭圆，71–72, A-25
  - 更改笔颜色，69
  - 点，A-25
  - 多边形，68, A-25
  - 矩形，68, 70–71, A-25
  - 正多边形，322–325
  - 场景文件，387–390
  - 文本，71–72, A-26
  - 矢量，A-26
  - 窗体，66–67
- drawLine 方法，68, 72–74, A-25
- drawOval 方法，71, 72–74, A-25
- drawPoint 方法，A-25
- drawPoly 方法，A-25
- drawPoly 方法，68–71, 72–74, A-25
- drawRect 方法，71, 72–74, A-26
- drawText 方法，A-26
- 驱动模块，430
- 复制字典，416
- 动态方法查找，525, 528–529

### E
- e 常数，A-20
- earthquake.py 程序，112
- 打印地震描述，109–112
- 八皇后问题，576–580
- 电子投票机，477
- elevatorsim2.py 程序，128–129
- elevatorsim.py 程序，92–95
- 空
  - 字典，415–416
  - 集合，405, 406
- 封装，445
- 加密
  - 算法，366–367
  - 凯撒密码，358–360
  - PGP（完美隐私），367
  - RSA，366–367
- 结束程序。另请参见 终止，与程序。
- endswith 方法，124, A-16
- ENIAC（电子数值积分计算机），5
- 等号（=），赋值运算符，31–32
- 等号（==），关系运算符，97–100, 287
- 相等性测试（==），97–100
- 错误
  - 编译时，14
  - 异常，15
  - 逻辑，15
  - 拼写错误，15–16
  - 运行时，15
  - 语法，14
- ESA（欧洲空间局），390
- 转义字符，345
- 转义序列，94

### F
- 欧几里得范数，A-21
- evaluator.py 程序，585–587
- 事件控制循环，158
- 考试成绩
  - 求平均值，188–189
  - 计算，304–306
- examaverages.py 程序，189
- examine 函数，577–579
- except 语句，378–380, 382–383
- 异常。另请参见 输入错误。
  - 定义，15
  - 处理，378–382, 390
  - 早抛出，晚处理，382
  - 抛出，377–378
- 感叹号，等号（!=），关系运算符，97–100, 287
- 可执行算法，18
- 执行程序。另请参见 Python 解释器。
- exists 函数，A-22
- exit 函数，130, A-23
- exp 函数，421, A-20
- 指数运算符（**），38
- 幂运算，38, A-20
- expression 函数，584–587
- 表达式
  - 定义，37
  - 求值，585–587
  - 行连接，45
  - 表达式中的空格，44
  - 语法图，583–584
- extend 函数，577–579
- fabs 函数，A-21。另请参见 abs 函数。
- factor 函数，584–587
- factorial 函数，A-21
- 阶乘，A-21
- 栅栏柱错误，181
- 斐波那契数列，566–571
- 第五代计算机项目，135
- 文件标记
  - 获取当前位置，A-19
  - 移动，A-18
  - 获取偏移量，A-22
  - 随机访问，369
- 文件对象，342–343, A-10
- 文件操作，353
- 文件
  - 备份副本，10
  - 二进制文件。另请参见 二进制文件。
  - 关闭，A-18
  - 定义，8
  - 层次组织，8
  - 打开，A-18
  - 随机访问，369–370
  - 顺序访问，369
  - 存储程序，8
  - 文本文件。另请参见 文本文件。
- 填充颜色，69–71, A-26, A-27
- 填充列表，291
- finally 子句，380–382
- find 方法，124, A-16
- 查找。另请参见 搜索。
  - 所有字符串匹配，190–191
  - 近似解，196–197
  - 字符模式，355。另请参见 正则表达式。
  - 文件（示例），564–565
  - 文件（示例），285–286, 289
  - 最大值/最小值，174–175, 287, 289
  - 相邻表格元素，316
  - 字符串匹配，190–191
  - 文档中的唯一单词（示例），411–412
- 首先
  - 错误，162
  - 计算机套件，257
  - 使用 Python 的第一个程序。另请参见 “Hello World！” 程序。
- 绘制旗帜（操作指南），72–74
- float 函数
  - 将整数转换为浮点数，A-8
  - 将字符串转换为浮点数，A-8
  - 将字符串转换为数字，50
  - 读取数值，56
- 浮点数
  - 比较，101
  - 地板除法，32
  - 与整数混合，38
  - 四舍五入，220
  - 舍入误差，43, 101
- 地板除法，39
- 地板除法运算符（//），39
- floor 函数，A-21
- 地板值，A-21
- 流程图，112–115。另请参见 逐步细化。
- 文件夹，8
- 指定字体，A-27
- for 循环
  - 概述，177–180
  - range 函数，179
  - 指定迭代器范围，A-11
  - 语法，178, 179
- 外语字母表，54
- 形式参数，226–228
- 格式说明符，56
- 格式字符串，56




- 分数类
- 算术运算，486-487
- 构造函数，483-483
- 设计，482-483
- 逻辑运算，487-490
- 特殊方法，484-486
- fraction.py 程序，487-490
- 自由软件，494
- 函数定义与方法定义，448
- 函数。另请参阅 方法；特定函数。
- 函数。
- 函数体，222-223
- 简洁性，246-247
- 计算课程成绩（示例），248-251
- 调用。另请参阅 调用函数。
- 代码复制，239-241
- 注释，226
- 定义，11, 220
- 与方法区分，52
- 文档字符串，226
- 示例，223
- 形式参数，226-228
- 增长行为，604-605
- 手动跟踪，247
- 标题，222-223
- 操作指南，231-232
- 操作指南练习，231-232
- 导入，44
- 与列表一起使用，297-300
- 数学函数。另请参阅 数学函数。
- 参数传递，226-229
- 参数变量，222-223, 226-228
- 包含的程序，224-225
- 递归，258-262
- 无返回值，237-239。另请参阅 None 引用。
- 重用，239-241
- 桩，244
- sys.argv，12, 223, 224
- 与表格一起使用，317-319
- 测试，223
- 自身调用的。另请参阅 递归函数。
- 函数。参数
- 定义，12
- 修改，228
- 命名参数，186
- 概述，220-221
- 传递，226-228
- 可变数量的，301-302
- 函数。返回值。另请参阅 return 语句。
- 定义，220
- 多个 return 语句，230
- 概述，229-230

### G
- 垃圾回收，481-482
- 几何图形。用于的类
- 基类，539-541
- 基本图形，541-544
- 复杂图形，544-547
- 图形组，544-547
- 线条，541-544
- 概述，538-539
- 矩形，541-544
- 示例程序，543-544
- 正方形，541-544
- get 方法，416, 420, A-13
- getPixel 方法，A-28
- getSize 函数，A-22
- 入门。另请参阅 "Hello World!" 程序。
- 全局变量，251-252, 253
- GNU 项目网站，367
- 成绩
- 平均值，188-189
- 计算，304-306
- grades.py 程序，176-177
- 图形程序，文本输入，131
- 图形。另请参阅 绘图。
- graphics 模块，65, A-24-A-28
- 图形窗口
- 关闭，A-24
- 创建，66-67
- 显示，A-24
- 隐藏，A-24
- 初始化，A-24
- 打开，A-24
- 调整大小，A-24
- 设置，A-24
- 等待关闭按钮，A-24
- GraphicsCanvas 类，70, 72t, A-24-A-27
- GraphicsWindow 类，66-67t, A-24
- GraphicsWindow 方法，66-67t
- 大于等于 (>=)，关系运算符，97-100
- 大于 (<)，关系运算符，97-100
- grep 程序，355
- Group 类，544-547

### H
- 异常处理，378-382, 390
- 硬盘，3
- 硬件，2
- 哈希码，413
- hash 函数，A-9
- 井号 (#)，注释指示符，35
- 哈希表，413
- 哈希值，创建，A-9
- 标题
- 复合语句中，95
- 函数，222-223
- height 方法，A-26
- "Hello World!" 程序
- 注释，11
- 函数，11-12。另请参阅 特定函数。
- hello.py 示例代码，7
- 打印，11-13
- printtest.py 示例代码，13
- 运行，7
- 源代码，7
- 语句，11, 13
- hello.py 程序，7
- hide 方法，A-24, A-28
- 霍夫，马西安·E.，257
- HTML 标准，414
- hypot 函数，A-21
- 斜边，计算，A-21

### I
- icecreamsales.py 程序，428-429
- IETF (互联网工程任务组)，414
- if 条件运算符，97
- if 语句
- 复合语句，95
- 分支中的重复代码，96-97
- 操作指南练习，102-104
- 缩进，95
- 输入验证，127-130
- 多重选择，109-112
- 嵌套，106-108
- 概述，92-93
- 示例程序，94, 104
- 语法，94
- 图像文件。另请参阅 BMP 图像文件。
- 图像处理，374-377。另请参阅 BMP 图像文件。
- 图像窗口
- 关闭，A-28
- 隐藏，A-28
- 图标化，A-28
- 打开，A-28
- 打开，测试，A-28
- 像素颜色，获取/设置，A-28
- 显示，A-28
- 标题，设置，A-28
- 等待关闭按钮，A-28
- imageproc.py 程序，375-377
- ImageWindow 类，A-28
- import 语句，44
- in 运算符
- 字符串中计数匹配项，190
- 在列表中搜索，622
- in 运算符，测试
- 字典键，416, 420, A-12
- 列表元素，285-286, A-13
- 集合元素，405, A-14
- 子字符串，A-15
- 不定循环，159
- 缩进
- 注释，95
- if 语句，95
- 语句，96
- index 方法，285-286, 289, 292-293, A-14
- 列表元素索引，279
- 字符串位置索引，50-51
- 索引运算符 ([ ])
- 添加字典键值，A-12
- 获取字典键值，A-12
- 获取列表元素位置，A-13
- 替换列表元素，A-13
- 无限循环，161
- 无限递归，559
- 继承
- 定义，508
- 操作指南练习，530-534
- 工资处理应用程序，535-538
- 目的，511
- 替换原则，508
- 示例，535-538
- 继承层次结构
- 绘制几何图形，538-547
- 操作指南练习，530-534
- 概述，508-522
- 示例，535-538
- __init__ 构造函数，454
- 初始化变量，31-32
- initials.py 程序，51-52
- initials2.py 程序，55
- 输入
- 将文本转换为数字，50, 56, 60
- 定义，4
- 键盘，55
- 来自键盘，A-9
- 数值，56
- 提示符，55
- 重定向，169-170
- 示例程序，55
- 来自文本文件。另请参阅 读取文本文件。
- 用户，55
- 输入错误，383-387。另请参阅 异常。
- input 函数
- 从键盘读取，55
- 读取数值，56
- 语法，A-9
- 使用 if 语句进行输入验证，127-130
- insert 方法，284-285, 289, A-14
- 插入排序，605-606, 623-626
- 实例变量
- 在方法中访问，458
- 创建，454-456
- 在构造函数中定义，460
- 定义，441
- 初始化，454-456
- 覆盖，452-453
- 私有 vs. 公有，453
- 实例
- 子类的实例，528
- 测试对象是否为，A-9
- int 函数
- 将字符串转换为数字，50
- 描述，A-9
- 读取数值，56
- 整数
- 转换为浮点数，A-8
- 定义，32
- 与浮点数混合，38
- 集成开发环境，7。另请参阅 编程环境。
- 英特尔公司，257
- 交互模式，9
- 国际字母表，54
- 互联网工程任务组 (IETF)，414
- 相交圆，131-134
- intersection 方法，408, A-15
- 交集，集合，408, 409
- 集合之间的交集，A-15
- intName 函数，244-246
- intname.py 程序，244-246
- 反转布尔条件，120
- investment.py 程序，180
- is not 运算符，479
- is 运算符，479, 480
- isalnum 方法，125, A-16
- isalpha 方法，125, A-16
- isdigit 方法，125, A-16
- isdir 函数，A-22
- isfile 函数，A-22
- isinstance 函数，A-9
- islink 函数，A-22
- islower 方法，125, A-16
- ISO (国际标准化组织)，414
- isspace 方法，125, A-16
- issubclass 函数，A-9
- issubset 方法，407, 409, A-15
- issuperset 方法，125, A-16
- isvalid 方法，A-24, A-28
- 意大利国旗绘制（操作指南），72-74
- italianflag.py 程序，74, 546
- items 方法，421, A-13
- items.py 程序，354
- 遍历容器。另请参阅 for 循环。
- 字典，418-420, 421
- 文本行，346-348
- 列表元素，280-282
- 循环迭代，181
- 集合，405
- 字符串。另请参阅 for 循环。

### J
- 连接字符串。另请参阅 字符串连接。
- 对齐，选择，A-27
- 文本对齐，58

### K
- 键盘输入，55, A-9
- KeyError 异常，417
- keys 方法，A-13

### L
- 语言，翻译，135
- largest.py 程序，295-297
- Unicode 的 Latin (ASCII) 子集，A-2
- Unicode 的 Latin-1 子集，A-3
- len 函数，计算容器元素，A-9
- 字典元素，420, A-12
- 列表元素，288, A-13
- 集合元素，409, A-14
- len 函数，查找字符串中的最后一个字符，51
- 最后一个索引的位置，51
- 字符串长度，A-15
- 伦纳特，道格拉斯，135
- 小于等于 (<=)，关系运算符，97-100
- 小于 (<)，关系运算符，97-100, 623
- 字典序，101-102
- 库，定义，41
- Line 类，541-544
- 线性搜索，292-293, 614-615
- 线性时间，617-618
- linesearch.py 程序，614-615
- 线条（图形）绘制，68, 541-544, A-25
- 样式，设置，A-27
- 宽度，设置，A-27




### List algorithms
- 合并列表元素，291
- 连接元素，291
- 计算匹配项，293
- 创建列表，291
- 元素运算符，291–292
- 填充列表，291
- 线性搜索，292–293
- 最大/最小值，292
- 读取输入，295–297
- 删除匹配项，293–294
- 求和值，291
- 交换元素，294–295

### 第1类，A-13–A-14

### List elements
- 访问，279–280
- 追加，284, 289t
- 合并，291
- 连接，291
- 计数，A-13
- 计算匹配项，293
- 定义，279
- 相等性测试，287, 289t
- 查找出现次数，285–286
- 获取部分，285–286, 289t, A-13
- 插入，279
- 插入，284–285, 289t
- 线性搜索，292–293
- 列出，287
- 查找最大/最小值，287, 289t, 292
- 位置，279。另请参阅列表元素索引。
- 删除，286–287, 289t, A-15
- 删除匹配项，293–294
- 替换，A-13
- 反转顺序，299–300
- 排序，291–292
- 排序，287, 289t, A-14
- 交换值，291
- 交换，294–295
- 测试，285–286, 287, A-13
- 遍历，280–281
- 逆序遍历，282

### List elements, summing values of
- 如何做练习，304–306
- 概述，287
- sum函数，289t, 297–300

### 第1函数，288, A-9, A-13

### List references, 281–282

### 列表。另请参阅字典；集合；元组。
- 别名，281–282
- 越界错误。另请参阅超出范围错误。
- 连接，287, 291.
- 复制，288, 290.
- 创建，278–279, 289t; A-9, A-13
- 定义，278
- 列表的字典，427–429
- 填充，291, 291
- 函数，288–289
- 与函数，297–300
- 如何做练习，304–306
- 方法，288–289
- 负下标，282
- 运算符，288–289
- 超出范围错误，280, 282
- 读取输入，295–297
- 逆向下标，282
- 相关项序列，283
- 与集合相比，412–413
- 切片，290
- 排序，A-11
- 子列表，290
- 下标，290
- 语法，278

### Lists, with functions

### Literals, strings as, 54

### Little-endian byte order, 370

### Local variables, 251–252

### log2 function, 42, A-21

### log2 function, A-21

### log10 function, A-21

### Logarithmic time, 621–622

### Logic errors, 15

### Loma Prieta earthquake, 109t

### Loop algorithms
- 求平均值，173
- 比较相邻值，175–177
- 计算匹配项，174
- 最大/最小值，174–175
- 直到找到匹配项才提示，174
- 运行总计，173
- 求和值，173

### loopfb.py program, 569–571

### 循环。另请参阅特定循环。
- 计算迭代次数，181
- 确定循环，159
- 定义，156
- 事件控制，158
- 栅栏柱错误，181
- 不定循环，159
- 无限循环，161
- 修改读取，168
- 嵌套，184–187
- 离一错误，161–162
- 预读，168
- 哨兵值，166–169
- 遍历列表元素，280–281
- 编写，如何做练习，182–184

### Lovelace, Ada, 613

### Lower method, 52–53t, 129, A-16

### Lowercase, converting to uppercase, 52, 129, 193. 另请参阅大小写转换。

### lstrip method, 347. A-17

### Luggage handling system, 116

## M

### Magic numbers, 37

### main function, 225

### Maps, dictionary, 414

### Matches, in lists
- 循环算法，174
- 提示输入，174
- 从列表中删除，293–294

### Matches, in strings
- 计数，190
- 查找，190
- 查找全部或，190

### math module, 41–42. A-20–A-21

### Mathematical functions. 另请参阅算术。
- 内置，41–42
- 库，定义，41
- math模块，41–42
- 模块，41
- 标准库，定义，41

### Matrices. 另请参阅表格。

### max function, 414, 287, 289t, A-10

### Maximum/minimum values, finding
- 描述，174–175
- 用于此的函数，412, 287, 289t, A-10
- 列表元素，317

### medal.py program, 317–319

### menu.py program, 465–466

### menutester.py program, 466

### Merge sort algorithm, 606–611. 另请参阅排序。

### mergedemo.py program, 608

### mergelists function, 607–608

### mergesort.py program, 607–608

### Method definition vs. function definition, 448

### Methods. 另请参阅函数；特定方法。
- 抽象，529
- 访问器，451
- 在同一对象上调用方法，458
- 与函数区分，52
- 实现，457–460
- 在None引用上调用，480
- 用于列表，286–289
- 修改器，451
- 命名约定，186
- 重写，521–524
- 私有与公有，453
- 特殊，484–486
- 字符串操作，52–53
- 语法，458

### min function, 412, 287, 289t, A-10

### Minimum/maximum values, finding
- 描述，174–175
- 用于此的函数，412, 287, 289t, A-10
- 列表元素，292

### Minus sign (-), subtraction operator, 37

### Misspelling words, 15–16

### Modification read, 168

### Modules, mathematical, 41

### Monte Carlo method, 196–197

### montcarlo.py program, 196–197

### Morris, Robert, 283

### multichoice.py program, 193

### Mutator methods, 451

### Mutual recursion, 583–587

### Mycin program, 135

## N

### \n (newline character)
- 转义序列，54
- 读取文本文件，343, 351
- 删除，346–347
- 去除，A-17–A-18
- 写入文本文件，344

### Named arguments, 186, 456

### Naming conventions
- 驼峰命名法，33
- 保留字，34
- 变量，33–34

### Natural logarithms, A-21

### Negating and or operators, 123–124

### Negative subscripts, 282

### Nesting
- if语句，106–108
- 循环，184–187
- 语句块，95

### Networks, 4

### Nicely, Thomas, 65

### None reference, 230, 238, 479–480

### Not equal operator (!=), 97–100, 287

### not in operator, testing for
- 字典键，416, 420, A-12
- 列表元素，A-13
- 集合元素，405, A-14
- 子字符串，A-15

### not operator, 120

### nth triangle number, 556

### Numbers. 另请参阅算术；数据类型。
- 比较。另请参阅关系运算符。
- 转换为英文，245–246
- 转换为整数，A-9
- 转换为/来自字符串，30
- 原始数据类型，32
- 用户定义数据类型，32
- 带分数的整数。另请参阅浮点数。
- 不带分数的整数。另请参阅整数。

### Numerical input, 56

## O

### object class, 512–513

### Object references
- 别名，479
- 定义，478
- 共享，478–479

### Object-oriented programming, 444–466

### Objects
- 行为。另请参阅方法。
- 比较，623
- 转换为字符串，A-11
- 定义，52
- 垃圾回收，481–482
- 生命周期，481–482
- 内存位置，478
- none引用，479
- 引用，60
- 自引用，480–481
- 字符串表示，512–513
- 测试相等性，479
- 类型检查，490–491

### Off-by-one errors, 161–162

### OOXML standard, 414

### open function
- 数字图像处理，374
- 打开文件，342–343, A-10, A-18
- 语法，353c, A-10, A-18

### Open source, 494

### Opening files
- 二进制，368–369, A-10, A-18
- 数字图像处理，374
- 异常处理期间，383
- 文本，342–343, A-10, A-18

### Operators
- 结合性，A-4
- 优先级，A-4
- 摘要，A-4–A-5

### or operator
- 德摩根定律，123–124
- 否定，123–124
- 真值表，123–124
- 优先级，119

### ord function, A-10

### Order of arithmetic operations, 38

### os module, A-22

### os.path module, A-22

### Outlines, color, 69–71, A-26, A-27

### Out-of-range errors, 280, 282

### Output
- 定义，4
- 写入文件。另请参阅写入。
- 格式说明符，56
- 格式字符串，56
- 格式化，56–59
- 对齐，58
- 重定向，169–170
- 四舍五入，56
- 示例程序，58
- 字符串格式运算符，56

### Ovals, drawing, 71–72, A-25

### Overriding methods, 521–524

## P

### Palindromes, 560–564

### Parameter passing, functions, 226–229

### Parameter variables, functions, 222–223, 226–228

### Partial solutions, finding, 196–197, 575–580

### Passing arguments to functions, 226–228

### Patent, definition, 366

### Paths
- 到目录，A-22
- 获取文件大小，A-22
- 到文件，A-22
- 到链接，A-22
- 标识目标，A-22

### Patterns, finding, 355

### Patterns, for object data
- 收集值，473–474
- 计算出现次数，472–473
- 决策对象位置，475–476
- 保持总计，472–473
- 管理对象属性，474
- 建模具有不同状态的对象，474–475

### Pausing programs, 23

### Payroll processing application, 535–538

### Pen color, changing, 69

### Pentium floating-point bug, 65

### Percent sign (%) modulus operator, 39
- 字符串格式运算符，57

### Permutations, 571–574

### permutations.py program, 572–573

### Personal computing, history of, 257

### PGP (Pretty Good Privacy), 367

### pi constant, A-20

### Pie charts (Worked Example), 430–434

### Plus sign (+)
- 加法运算符，37
- 连接列表，287
- 连接字符串，192–194

### Points, drawing, A-25

### Polygons, drawing, 68, 322–325, A-25

### Polymorphism, 524–528





- pop 方法
  - 删除字典键，417, 420, A-13
  - 删除列表元素，286–287, A-14
  - 语法，289, A-13, A-14
- population.py 程序，320–321, 362–363
- 可移植性，Python 语言，6
- 幂，乘方，38
- 打印 x 的幂，186
- powerful.py 程序，186
- 优先级
  - and 运算符，119
  - 算术运算，38
  - 布尔运算符，119
  - 运算符，A-19
  - or 运算符，119
  - 优先级运算符，98–99
- print 语句，3
- 预读，168
- 原始数据类型，32
- print 函数
  - 打印文本行，11
  - 打印数值，12
  - printtest.py 示例代码，13
  - 开始新行，12, 186
  - 语句语法，12
  - 语法，A-10–A-11
  - 写入文本文件，344
- 打印
  - 在框中打印字符串，237–239
  - 输出到控制台，A-10–A-11
  - 格式化输出，56–59
  - 首字母（示例程序），51–52, 55
  - 文本行，11
  - 数值，58
  - 汽水价格，84
  - 开始新行，12
  - 输出到文本文件，A-10–A-11
  - 三元组，258–260
- printtest.py 程序，13
- printTriangle 函数，259–260
- 私有类实现，451
- 程序员开发，参见 编程
- 程序员，第一，613
- 编程
  - 考虑意外问题，117–118
  - 定义，2
  - 排期，117–118
  - 编写简单程序（How To），60–63
  - 你的第一个程序。参见“Hello World”程序。
- 编程环境。另见 编程语言；Python 语言。
  - 区分大小写，7
  - 执行程序，8
  - 文件，8
  - 文件夹，8
  - 层次化组织，8
  - 集成开发环境，7
  - 交互模式，9
  - Python 解释器，8, 9, 10–11
  - 文本编辑器，7
- 编程语言。高级语言，5–6。另见 Python 语言。
- 程序。另见 软件。
  - 中止。参见 终止, 程序。
  - 定义，2
  - 执行，8
  - 暂停，23
  - 可读性，122
  - 拆分为模块，430
  - 终止，23
- 输入提示，55
- 直到找到匹配项为止提示，174
- 属性，474
- 伪代码，17–19
- 伪随机数，23, 195
- 公共类接口，445, 450–451
- 标点符号，剥离，349
- .py 文件扩展名，8
- .pyc 文件扩展名，11
- py文件，py，232
- python 命令，9
- Python 解释器
  - 交互模式，9
  - 概述，8
  - 将源代码翻译为字节码，10–11
  - 虚拟机，10
- Python 语言，5–6。另见 编程环境；编程语言。
- Python shell，9

### Q

- 二次时间，618–619
- queens.py 程序，578–579
- questiondemo1.py 程序，510–511
- questiondemo2.py 程序，522
- questiondemo3.py 程序，526–527
- questions.py 程序，510, 522–523
- 快速排序，611–613

### R

- 弧度，从角度转换，A-21
- radians 函数，42, A-21
- raise 语句，377–378
- 抛出异常，377–378
- randint 函数，A-23
- 随机访问，二进制文件，369–370
- random 函数，A-23
- random 模块，A-23
- 随机数
  - 生成，194–195
  - 伪随机，195
- 随机密码，工作示例，233–237
- randint(), py 程序，194–195
- range 函数，179, A-11
- read 方法
  - 二进制文件，A-19
  - 读取字符，350–351
  - 语法，353
  - 文本文件，A-19
- 程序可读性，122
- 可读性
  - 输入到列表，295–297
  - 网页，357
- 读取文件
  - 二进制，368–369, A-19
  - BMP 图像，371–374, 374–377
- 读取文本文件
  - 逐字符，350–351
  - 字符剥离，347–348
  - 数据记录，351–355
  - 整个文件，355
  - 示例，344–346
  - 文件操作，353
  - How To 练习，360–363
  - 遍历行，346–348
  - 逐行，A-19
  - 方法，A-19
  - \n (换行符)，移除，346–347
  - 概述，343–344
  - 标点符号，剥离，349
  - 语法，347, 348–350
  - 空白字符，移除，347
  - 逐词，348–350
- readInt 函数，372
- readline 方法
  - 读取文本文件，343–344
  - 语法，353, A-19
- readlines 方法
  - 读取文本文件，355
  - 语法，A-19
- readline.py 程序，239–241
- Rectangle 类，541–544
- 绘制矩形
  - 类，541–544
  - 方法，A-25
  - 示例程序，68, 70–71
- 递归
  - 回溯，575–580
  - 计算三角形面积，556–559
  - 效率，566–571
  - 查找文件（工作示例），564–565
  - 无限，559
  - 互递归，583–587
  - 带对象，560
  - 回文，560–564
  - 排列，571–574
  - 时间消息，568–569
- 递归函数，258–262
- 递归辅助函数，565–566
- 递归思维，560–564
- recursivefib.py 程序，567
- recursivefibracer.py 程序，568–569
- 重定向输入/输出，169–170
- registerturtle2.py 程序，471–472
- registerturtle.py 程序，462
- 正则表达式，355–356
- 关系运算符。另见 比较；特定运算符。
- 余数，123
  - 更改，197
  - 概述，97–99
  - 优先级，98–99
  - 示例程序，99–100
  - 总结，98
- 余数，39
- remove 方法
  - 列表元素，286–287, A-14
  - 集合元素，406, 409, A-15
  - 语法，289, A-14, A-15
- 移除。另见 剥离。
  - 字典元素，417
  - 字典键，A-13
  - 列表元素，286–287, 289; A-14, A-14
  - 从列表元素中移除匹配项，293–294
  - \n (换行符)，346–347
  - 集合元素，405–406, 409, A-15
- 重复字符串，49–50
- replace 方法，53, A-17
- 替换字符串，53
- 复制运算符 (*)，287
- __repr__ 方法，512–513
- 保留字
  - 命名约定，34
  - 总结，A-6–A-7
- return 语句，222–223, 229–230
- 返回值，函数。另见 None 引用。
  - 定义，220
  - 多个 return 语句，230
  - 概述，229–230
- 向函数返回值，40
- 复用函数，239–241
- 反向下标，282
- reverse.py 程序，299–300
- 里氏震级，109
- Rivet, Ron，366–367
- Rock 事件，390
- Rossum, Guido van，6
- round 函数，41, 220–221, A-11
- 四舍五入数字
  - 浮点数，220
  - 格式化输出，56
  - 函数，41, A-11
- 舍入误差，43, 101
- RSA 加密，366–367
- rsplit 方法，350, A-17
- rstrip 方法，347, 349, A-17
- 运行程序。参见 执行程序。
- 计算运行总计，173
- 运行时错误，15

### S

- 排期程序开发，117–118
- 变量作用域。参见 变量作用域。
- scores.py 程序，306
- 屏幕提示符 (>>>)，9
- 搜索。另见 查找。
  - 二分查找，615–617, 622
  - 线性查找，614–615
  - 顺序查找，614–615
  - 已排序列表，622
  - 查找子字符串，124–127
- 安全存储，3
- 安全
  - 复制保护方案，200
  - 加密狗，200
  - 软件盗版，200
- seek 方法，372, A-18
- SEEK_CUR 常量，A-22
- SEEK_END 常量，A-22
- SEEK_SET 常量，A-22
- 选择排序算法。另见 排序。
  - 概述，598–600
  - 性能，602–604
  - 性能分析，600–602
  - 运行时间，测量，600–602
- 选择排序，598–604
- selectiondemo.py 程序，600
- selectionsort.py 程序，599
- selectiontimer.py 程序，601
- self 引用，458, 480–481
- 自动驾驶汽车，135
- 哨兵值，166–169, 343
- sentinel.py 程序，167
- 分隔符，列表元素，291–292
- 顺序访问文件，369
- 顺序搜索，614–615
- set 类，A-14–A-15
- 集合元素
  - 添加，A-14
  - 追加，A-14
  - 计数，A-14
  - 插入，A-14
  - 位置，获取，A-14
  - 移除，A-14–A-15
  - 测试，A-14
- set 函数，404–405, 409, A-11, A-14
- setattr 方法，A-26
- setBackground 方法，A-26
- setForeground 方法，A-26
- setColor 方法，70, A-26
- setFont 方法，69–71, 70, A-27
- setFont 方法，A-27
- setHeight 方法，A-27
- setJustify 方法，A-27
- setLineStyle 方法，A-27
- setLineWidth 方法，A-27
- setOutline 方法，69–71, 70, A-27
- setPixel 方法，A-28
- 集合。另见 字典；列表。
  - 清除，A-15
  - 常见操作，409
  - 创建，404–405, 409, A-11, A-14
  - 定义，404
  - 定义，404
  - 差集，424–427
  - 差异，408, 409
  - 空集，405, 406
  - 哈希码，413
  - 哈希表，413
  - 交集，408, 409
  - 与列表相比，412–413
  - 示例程序，409–410
  - 排序，405
  - 子集，406–407, 409
  - 子集，测试，A-15
  - 测试相等性，407, 409
  - 并集，407, 409
- 集合，元素 405–406, 409
  - 添加，409
  - 编码，409
  - 重复项，406
  - 遍历，405
  - 移除，405–406, 409
  - 测试，413
- setTitle 方法，A-24, A-28
- setWidth 方法，A-27
- Shamir, Adi，366–367
- 形状。绘制。参见 绘制；特定形状。
- 共享对象引用，478–479
- 移位操作，A-31–A-32
- 计算运费，115





- shipping.py 程序, 115
- 短路求值, 118
- show 方法, A-24, A-28
- 模拟程序
  - 定义, 194
  - 查找近似解, 196–197
  - 蒙特卡洛方法, 196–197
  - 掷骰子, 195–196
- sin 函数, 421, A-21
- 正弦, A-21
- 单引号 ('), 字符串指示符, 12
- 斜杠 (/) 除法运算符, 37
- 斜杠 (//), 向下取整除法运算符, 39
- sleep 函数, A-23
- 休眠程序, 23
- 列表切片, 290
- 社会保障局, 363
- 汽水容器, 计算体积, 35–36
- 软件, 定义, 2. 另见 程序。
- 软件盗版, 200
- solve 函数, 577–579
- sort 方法, 287, 289, 622, 623, A-14
- sorted 函数, 405, 418, A-11
- 排序
  - 字典序, 101–102
  - 列表元素, 287, 289, A-14
  - 列表, 405
  - 集合, 625
- 排序算法
  - 插入排序, 605–606, 623–626
  - 归并排序, 606–611
  - 快速排序, 611–613
  - 选择排序, 598–604
  - 示例, 623–626
- 源代码, 翻译为字节码, 10–11
- 空格
  - 函数名之后, 44
  - 表达式中, 44
  - 删除, 347, 348–350, A-17, A-18
  - 变量名中, 33
- 意大利面条代码, 113
- spellchk.py 程序, 409–410
- spellit 方法, 348–350, A-17
- spellitlines 方法, 350, A-17
- sort 函数, 421, A-21
- 方括号 ([ ]), 表示可选参数, 41
- 方括号 ([ ]), 索引运算符
  - 添加字典键值, A-12
  - 获取字典键值, A-12
  - 获取列表元素位置, A-13
  - 替换列表元素, A-13
- 方括号 ([ ]), 下标运算符
  - 添加字典元素, 416
  - 更改字典键值, 416
  - 创建列表, 288
  - 获取字典键值, 416
- Square 类, 541–544
- 平方根, A-21
- 正方形, 绘制, 541–544
- 斯托尔曼, 理查德, 494
- stamps.py 程序, 64
- 标准库, 定义, 41
- startswith 方法, 124, A-17
- 语句块, 95
- 语句
  - 复合, 94–95
  - 定义, 11
  - 标题, 95
  - 缩进, 13, 96
- 盗窃软件, 200
- 逐步求精, 242–246, 254–256. 另见 流程图
- 存储程序, 8. 另见 文件; 文件夹。
- 分镜图, 170–173
- str 类, A-15–A-18
- str 函数, 50, A-11, A-15
- 字符串格式化运算符, 56
- 字符串字面量, 49
- 字符串方法, 52
- 字符串
  - 构建, 192–194
  - 大小写转换, 52–53, A-16, A-18
  - 比较。另见 关系运算符。
  - 连接, 49–50, 192–194
  - 转换为浮点数, A-8
  - 转换为整数, A-9
  - 与数字相互转换, 50
  - 创建, A-15
  - 定义, 48
  - 转义序列, 54
  - 位置索引, 50–51
  - 遍历。另见 for 循环。
  - 连接。另见 连接字符串。
  - 长度, 获取, 51, A-15
  - 字典序, 101–102
  - 作为字面量, 54
  - 换行符, 删除, 347, A-17, A-18
  - 单个字符的位置, 50–51
  - 在框中打印, 237–239
  - 打印首字母 (示例程序), 51–52, 55
  - 重复, 49–50
  - 替换, 53, A-17
  - 空格, 删除, 347, A-17, A-18
- 字符串 (续)
  - 拆分为单词, A-17
  - 字符串内。另见 子字符串。
  - 下标表示法, 51
  - 制表符, 删除, A-17, A-18
  - Unicode 字符, 50
  - 验证, 191-192
  - 空白字符, 删除, 347, A-17, A-18
- 字符串, 匹配
  - 计数, 190
  - 查找全部, 190
  - 查找第一个或最后一个, 191
- 字符串, 测试
  - 字母值, A-16
  - 字母数字值, A-16
  - 数字, A-16
  - 小写字母, A-16
  - 大写字母, A-16
  - 空白字符, A-16
- strip 方法, 347, A-18
- 删除。另见 移除。
  - 字符, 347-348
  - 换行符, A-17, A-18
  - 标点符号, 349
  - 空格, 347, 348-350, A-17, A-18
  - 制表符, A-17, A-18
  - 空白字符, 347, A-17, A-18
- 子类, 248
- 子类
  - 构造函数, 517
  - 定义, 508
  - 定义语法, 514
  - 实现, 513-516
  - 实例, 528
  - 与超类的对比, 516-517
  - 测试, A-9
- 子列表, 290
- 下标表示法, 字符串, 51
- 下标运算符 ([ ])
  - 添加字典元素, 416
  - 更改字典键值, 416
  - 创建列表, 288
  - 获取字典键值, 416
- 集合的子集, 406-407, 409
- 子字符串。另见 字符串。
  - 计数, A-16
  - 提取中间字符, 104-105
  - 查找, A-16, A-17
  - 来自列表, 290
  - 搜索, 124-127
  - 测试, 124-127
  - 测试, A-15
- substrings.py 程序, 126-127
- 减法运算符 (-), 37
- sum 函数, 291, 297-300, A-12
  - 概述, 287
  - 语法, 289
- 求和, 173, 260-262, 291
- super 函数, 517, 521-524, A-12
- 调用超类方法, A-12
- 超类
  - 构造函数, 517-521
  - 定义, 508
  - 对象类, 512-513
  - 与子类的对比, 516-517
- swapvalues.py 程序, 312-313
- 交换列表元素, 294-295
- 变量名中的符号, 33. 另见 特定符号。
- 表达式的语法图, 583-584
- 语法错误, 14
- sys 模块, A-23

## T

- 制表符字符, 96
- Tab 键, 96
- 表格元素
  - 访问, 315
  - 查找相邻元素, 316
- 表格
  - 计算列总计, 316-317
  - 创建, 314-315
  - 带函数, 317-319
  - 概述, 314
  - 行长度, 可变, 321-322
  - 计算行总计, 316-317
  - 世界人口表 (示例), 319-321
- 制表符, 删除, A-17, A-18
- 计数器, 446-450
- tan 函数, 422, A-21
- 正切, A-21
- 税务, 计算
  - 税率表, 106–108
  - 示例程序, 107-108
- taxes.py 程序, 107-108
- telephone.py 程序, 419-420
- telnet 方法, A-19
- term 函数, 384–387
- 终端窗口, 7
- 终止
  - 算法, 18
  - 程序, 23, 130
- 测试用例, 覆盖率, 116-117
- 测试程序, 461-462
- 测试
  - 类, 461-462
  - 函数, 223
  - 交互式, 461-462
  - 子字符串, 124–127
  - 类型, 530
  - 单元, 461–462

## 测试。另见 in 运算符; not in 运算符。

- 字母值, A-16
- 字母数字值, A-16
- 字典键值, 416
- 字典键, 416, 420, A-12
- 数字, A-16
- 不可变对象, A-9
- 对象实例, A-9
- 列表元素相等性, 287, 289
- 列表元素, 285–286, 287, A-13
- 小写字母, A-16
- 对象相等性, 479
- 打开图形窗口, A-24
- 打开图像窗口, A-28
- 集合元素, 405, 413, A-14
- 集合相等性, 407, 409
- 子类, A-9
- 子集, A-15
- 子字符串, 124–127, A-15
- 大写字母, A-16
- 空白字符, A-16

## 文本

- 绘制, A-26
- 在图形中, 71–72
- 在图形程序中, 131
- 对齐, 58
- 翻译, 135

- 文本编辑器, 7

## 文本文件

- 与二进制文件的对比, 368
- 关闭, 342–343
- 文件对象, 342–343
- 打开, 342–343
- 读取, A-19

## 文本文件, 读取

- 逐字符, 350–351
- 字符删除, 347–348
- 数据记录, 351–355
- 整个文件, 355
- 示例, 344–346
- 文件操作, 353
- 练习方法, 360–363
- 遍历行, 360–363
- 行迭代, 346–348
- \n (换行符), 删除, 346–347
- 概述, 343–344
- 标点符号, 删除, 349
- 空格, 删除, 347, 348–350
- 空白字符, 删除, 347
- 逐词, 348–350

## 文本文件, 写入

- 示例, 344–346
- 练习方法, 360–363
- 概述, 344

## 文本消息, 翻译 (示例), 422–424

- 翻译, 422–424

- 特伦, 塞巴斯蒂安, 135
- 铺地板, 算法, 20–22
- time 函数, 600–602, A-23
- time 模块, A-23
- tokenize 函数, 584–587
- 掷骰子, 195–196
- total.py 程序, 345
- 汉诺塔问题, 580–582
- towersofhanoi.py 程序, 580–582
- 跟踪消息, 568–569
- 跟踪。另见 手动跟踪。
- translate.py 程序, 423–424
- 翻译
  - 文本和语言, 135
  - 文本消息 (示例), 422–424
  - 计算旅行时间 (示例), 47–48

## 遍历。另见 迭代。

- 三角形图案, 258–260, 619–620
- triangleArea 函数, 556–559
- triangleNumbers.py 程序, 558–559
- triangle.py 程序, 259–260
- 三角形, 计算面积, 556–559
- trunc 函数, 421
- try 语句, 378–380, 382–383
- tuple 函数, A-12

- 元组。另见 列表。
  - 赋值, 302
  - 创建, A-12
  - 定义, 301
  - 返回多个变量, 302–303

- 图灵, 艾伦, 574–575
- 图灵机, 574–575
- 24 位真彩色, 370
- 补码整数, A-31
- 类型测试, 530

## U

- 无处不在的计算, 5
- 无歧义算法, 18
- 下划线 (_)
  - 实例变量名, 447
  - 在变量名中, 33
- Unicode
  - 字符编码, 356
  - 控制字符, A-1
  - 国际字母表, 54
  - Latin (ASCII) 子集, A-2
  - Latin-1 子集, A-3
  - 在线列表, A-1





Unicode 值
创建相应的字符串字符，
A-8
获取特定字符，A-10
union 方法，407, A-15
集合之间的并集，407, 409, A-15
单元测试，461-462
upper 方法，52-53, 129, A-18
大写，转换为小写，52, 129,
193. 另见 大小写转换。
用户输入，55
用户模块，430
用户定义的数据类型，32
UTF-8 编码，356

### V

验证字符串，191-192
values 方法，418, 420, A-13
吉多·范罗苏姆，6, 414
变量作用域
在函数内部定义。另见 局部
变量。
在函数外部定义。另见 全局
变量。
定义，251
全局变量，251-252, 253
局部变量，251-252
概述，251-253
变量。另见 常量。
赋值语句，31
大小写敏感，34
内容，278
数据类型，30-32
定义，30-32
del 语句，30
初始化，31-32
命名约定，33-34, 36-37
未定义，36
矢量，绘制，A-26
vending.py 程序，62
viewing.py 程序，373-374

病毒，283
VisiCalc，257
体积计算
立方体，222-225
金字塔，232
volume.py 程序，35-36
投票机，477

### W

W3C (万维网联盟)，414
wait 方法，67, A-24, A-28
网页，读取，357
while 循环
概述，156-160
语法，157
空白，删除，347
空白，去除，347, A-17, A-18
width 方法，A-26
莫里斯·威尔克斯，162
window.py 程序，67
图形用 Windows，66-67
世界人口，表，319-321
蠕虫，283
包装类，542
write 方法
二进制文件，A-19
语法，353, A-19
文本文件，344, A-19
写入
二进制文件，368-369, A-19
BMP 图像文件，374-377
写入，文本文件
示例，344-346
How To 练习，360-363
方法，A-19
概述，344
编写程序。另见 编程。

### Z

菲尔·齐默尔曼，367

## 插图致谢

### 前言

第 v 页：© Terraxplorer/iStockphoto.

### 图标

常见错误图标 (鹦鹉)：© Eric Isselee/iStockphoto.
计算与社会图标 (投石机)：© Stephen Coburn/123RF.com.
How To 图标 (指南针)：© Steve Simzer/iStockphoto.
回形针：© Yvan Dube/iStockphoto.
编程提示图标 (气球)：© Mikhail Mishchenko/123RF.com.
自我检查图标 (秒表)：© Nicholas Hornich/iStockphoto.
特殊主题图标 (喇叭)：© modella/123RF.com.
示例图标 (双筒望远镜)：© Tom Hornyn/iStockphoto.

### 第 1 章

第 1, 2 页：© JanPetruszka/iStockphoto.
第 3 页 (左侧), 22：© Amorphis/iStockphoto.
第 3 页 (右侧)：PhotoDisc, Inc./Getty Images.
第 5 页 (顶部)：© Maurice Savage/Alamy Limited.
第 6 页 (底部)：© UPPA/Photoshot.
第 6 页：Sauria Associates, LLC./FlickrVision/Getty Images.
第 10, 22 页：© Tatiana Popova/iStockphoto.
第 11, 23 页：© Amanda Rohde/iStockphoto.
第 14, 23 页：© Martin Carlsson/iStockphoto.
第 16 页：© mammamaart/iStockphoto.
第 18, 23 页：© Claudiad/iStockphoto.
第 19 页：© elewis33/iStockphoto.
第 21 页：© kilukilu/Shutterstock.

### 第 2 章

第 29, 50 页：Eyeidea/iStockphoto.
第 30 页 (中部)：(罐头) © blackred/iStockphoto.
第 30 页 (中部)：(瓶子) © trasmanley/iStockphoto.
第 30 页 (底部), 75：Javier Larrea/Age Fotostock.
第 35, 75 页：© GlobalP/iStockphoto.
第 35, 75 页：© jgroup/iStockphoto.

第 37 页 (顶部)：© FinnBrandt/iStockphoto.
第 37 页 (底部)：© hocus-focus/iStockphoto.
第 39, 75 页：© Michael Flippo/iStockphoto.
第 43 页：© Crokeo/iStockphoto.
第 47 页：NASA/JPL-Caltech 提供.
第 48, 75 页：© ssxbsy/iStockphoto.
第 51 页 (顶部), 75：© slixip/iStockphoto.
第 51 页 (底部), 75：© Rich Legg/iStockphoto.
第 54 页 (左侧)：© vyachier/iStockphoto.
第 54 页 (中部)：© Joel Carillet/iStockphoto.
第 54 页 (右侧)：© Saip/iStockphoto.
第 60 页：Photos.com/Jupiter Images.
第 65 页：(图表) © Larry Hoyle, 堪萨斯大学政策与社会研究研究所 提供.
第 65, 76 页：© Alexey Avdeev/iStockphoto.
第 73 页：© Punchstock.
第 78 页：Media Bakery.
第 80 页：© aiseeit/iStockphoto.
第 82 页：© José Luis Gutiérrez/iStockphoto.
第 84 页：© Captainflaughr/iStockphoto.
第 86 页：© Ted Nad/iStockphoto.

### 第 3 章

第 91, 92 页 (顶部)：© zennie/iStockphoto.
第 92 页 (中部)：© DrGrounds/iStockphoto.
第 92 页 (底部), 136：Media Bakery.
第 97, 136 页：© arturbo/iStockphoto.
第 101 页 (顶部)：© characterdesign/iStockphoto.
第 101 页 (底部), 136：Corbis Digital Stock.
第 102 页：© MikePanic/iStockphoto.
第 106, 136 页：© ericphotography/iStockphoto.
第 108 页：© thomas007/iStockphoto.
第 109, 136 页：© kevinnuss/iStockphoto.
第 115 页：© Ekspansio/iStockphoto.
第 116 页：Bob Daemmrich/Getty Images.
第 118 页 (顶部)：Media Bakery.
第 118 页 (底部), 137：Cusp/SuperStock.
第 120 页：© toos/iStockphoto.

第 123 页：© YourAPeckhin/iStockphoto.
第 128, 137 页：Media Bakery.
第 130 页：© joannas85/iStockphoto.
第 135 页：Vaughan Youtz/Zuma Press.
第 145 页 (顶部)：© rotorhead/iStockphoto.
第 145 页 (底部)：© illiashphotography/iStockphoto.
第 147 页：© Straitshooter/iStockphoto.
第 148 页：© Mark Evans/iStockphoto.
第 149 页 (顶部)：© drxyn/iStockphoto.
第 149 页 (底部)：© nano/iStockphoto.
第 150 页 (顶部)：© Photobuff/iStockphoto.
第 150 页 (底部)：© rotorfrank/iStockphoto.
第 151 页：NASA/JPL-Caltech 提供.

### 第 4 章

第 155, 156 页 (顶部)：© photo75/iStockphoto.
第 156 页 (中部)：© AlterYourReality/iStockphoto.
第 156 页 (底部), 201：© mmac72/iStockphoto.
第 160 页：© MsSponge/iStockphoto.
第 161 页：© oiophoto/iStockphoto.
第 162 页：美国海军地面作战中心，达尔格伦，弗吉尼亚州，1988 年提供。NHHC 典藏.
第 163–165 页 (回形针)：© Yvan Dube/iStockphoto.
第 166, 201 页：© Rhoverazzi/iStockphoto.
第 170 页：Martin Hardee 提供.
第 174, 201 页：© Hiiob/iStockphoto.
第 175 页 (顶部)：© CEFutcher/iStockphoto.
第 175 页 (底部)：© ringerb/iStockphoto.
第 177, 201 页：© Enrico Fiacchini/iStockphoto.
第 181 页：© cakaplummer/iStockphoto.
第 182 页：© stevegeer/iStockphoto.
第 186, 202 页：© davejahn/iStockphoto.
第 188 页：Media Bakery.
第 191 页：© drftor/iStockphoto.
第 195, 202 页：© ktsimage/iStockphoto.
第 196 页：© imstarkley/iStockphoto.
第 200 页：© RapidEye/iStockphoto.
第 207 页：© Anthony Rosenberg/iStockphoto.
第 209 页：© GlobalP/iStockphoto.
第 212 页：© hatman2/iStockphoto.
第 213 页 (顶部)：© Charles Gibson/iStockphoto.
第 213 页 (底部)：© MOF/iStockphoto.

第 214 页 (线条画)：工程编程导论：使用算法解决问题，James P. Holloway (John Wiley & Sons, Inc., 2004)。经 John Wiley & Sons, Inc. 许可转载.
第 214 页 (右侧)：© Snowleopard1/iStockphoto.
第 214 页 (左侧)：© zig4photo/iStockphoto.

### 第 5 章

第 219, 220 页：© attator/iStockphoto.
第 221, 262 页：© yuenyan/iStockphoto.
第 222 页：© studioaritra/iStockphoto.
第 222, 262 页：© princessdlaf/iStockphoto.
第 226 页 (拼贴), 262：© cherry pie © DNY59/iStockphoto, (苹果派) © Dieter Spears/iStockphoto, (樱桃) © RedHelga/iStockphoto, (苹果) © ZoneCreative/iStockphoto.
第 229, 262 页：© Tashka/iStockphoto.
第 231 页：© holgs/iStockphoto.
第 237, 262 页：© igroup/iStockphoto.
第 240 页：© Lawrence Sawyer/iStockphoto.
第 242, 263 页：© AdShooter/iStockphoto.
第 243 页：© YinYang/iStockphoto.
第 248 页 (顶部)：© illiashphotography/iStockphoto.
第 248 页 (底部)：© pklinke/iStockphoto.
第 253 页 (拼贴)：(铁路和主街) © jchamp/iStockphoto, (主街和 N. Putnam) © StevenCarneJohnson/iStockphoto, (主街和 South St.) © jsmith/iStockphoto.
第 257 页：经 International Business Machine Corporation 授权转载，版权 © International Business Machines Corporation.
第 258 页：© Janice Richard/iStockphoto.
第 259, 263 页：© nicolamos/iStockphoto.
第 263 页：(铁路和主街) © jchamp/iStockphoto.
第 264 页：© stacey_newman/iStockphoto.
第 268 页 (左侧)：© nbbridy/iStockphoto.
第 268 页 (右侧)：© Straitshooter/iStockphoto.
第 271 页：© MichaelJay/iStockphoto.
第 273 页：© alacatr/iStockphoto.

### 第 6 章

第 277, 278 页：© traveler1116/iStockphoto.
第 280, 325 页：© Luckie8/iStockphoto.

第 287, 326 页：© ProstoVova/iStockphoto.
第 291 页：© trutenka/iStockphoto.
第 292 页 (顶部)：© CEFutcher/iStockphoto.
第 292 页 (底部)：© ykorzhik/iStockphoto.
第 304 页：Thierry Dosogne/Getty Images, Inc.
第 306 页：© ktsimage/iStockphoto.
第 307 页：© Ryan Ruffatti/iStockphoto.
第 310 页 (顶部)：© JenCon/iStockphoto.
第 310-311 页：(硬币) © jamesbenet/iStockphoto. (美元硬币) © JordiDelgado/iStockphoto.
第 313 页：© claudio.arnese/iStockphoto.
第 314 页 (顶部)：© Trub/iStockphoto.
第 314 页 (中部)：© technofit/iStockphoto.
第 335 页 (顶部)：© lepa2004/iStockphoto.
第 335 页 (底部)：© Kathy Muller/iStockphoto.
第 336 页：© joshblake/iStockphoto.
第 337 页 (顶部)：© GordonHeeley/iStockphoto.
第 337 页 (底部)：© nicolamargaret/iStockphoto.
第 339 页：(硬币) © jamesbenet/iStockphoto; (美元硬币) © JordiDelgado/iStockphoto; (回形针): © Yvan Dube/iStockphoto.

### 第 7 章

第 341, 342 页 (顶部)：James King-Holmes/Bletchley Park Trust/Photo Researchers, Inc.
第 358, 391 页：© xyno/iStockphoto.
第 360 页：© Oksana Perkins/iStockphoto.
第 363 页：© Nancy Ross/iStockphoto.
第 367 页：(手机) © Anna Khomulo/iStockphoto.
第 369, 391 页：© Dominik Pabis/iStockphoto.
第 374, 397-398 页：Cay Horstmann.
第 377, 391 页：© Lisa F. Young/iStockphoto.
第 380, 391 页：© archives/iStockphoto.
第 390 页：© AP/Wide World Photos.
第 393 页：© Chris Price/iStockphoto.
第 400 页：© Chris Dascher/iStockphoto.

### 第 8 章

第 403, 404 页：© nicholas belton/iStockphoto.
第 404, 435 页：© parame/iStockphoto.

第 413 页 (顶部)：© Alfredo Ragazzoni/iStockphoto.
第 413 页 (底部)：© one clear vision/iStockphoto.
第 414 页：© Denis Vorob'yev/iStockphoto.
第 415, 435 页：© david franklin/iStockphoto.
第 422 页：© Spiffy/iStockphoto.
第 425, 435 页：© Neil Kurtzman/iStockphoto.
第 427 页：© Tom Hahn/iStockphoto.
第 438 页：© martin mceligott/iStockphoto.

### 第 9 章

第 443, 444 页：© Stephanie Strathee/iStockphoto.
第 444 页 (底部), 494：Media Bakery.
第 445, 494 页：© Damir Cudic/iStockphoto.
第 446 页 (顶部)：© Christian Waadt/iStockphoto.
第 446 页 (底部)：© Jasmin Awad/iStockphoto.
第 448, 495 页：© Mark Evans/iStockphoto.
第 450, 495 页：© James Richey/iStockphoto.
第 452, 495 页：© mign/iStockphoto.
第 454, 495 页：© Ann Marie Kurtz/iStockphoto.
第 458, 495 页：© Glow Images.
第 460 页：© Diane Diederich/iStockphoto.
第 461, 495 页：© Chris Ferrig/iStockphoto.
第 463 页：© Mark Evans/iStockphoto.
第 472 页：© plusphoto/iStockphoto.
第 473, 496 页：© paul prescott/iStockphoto.
第 475, 496 页：© John Anderson/iStockphoto.
第 477 页 (左侧)：© Peter Nguyen/iStockphoto.
第 477 页 (中部)：© Lisa F. Young/iStockphoto.
第 478, 496 页：© Jacob Wackerhausen/iStockphoto.
第 482, 496 页：© Debbi Smirnoff/iStockphoto.
第 491 页：© ktsimage/iStockphoto.
第 494 页：Richard Stallman 提供.
第 498 页 (顶部)：© Miklos Voros/iStockphoto.
第 498 页 (底部)：© pixhook/iStockphoto.
第 502 页 (顶部)：© Threejays/iStockphoto.
第 502 页 (底部)：© Maria Toutoudaki/iStockphoto.





## 第10章

第507, 508页：Jason Hosking/Getty Images, Inc.

第508, 456页：（车辆）© Richard Stouffer/iStockphoto；（摩托车）© Ed Hidden/iStockphoto；（汽车）© YinYang/iStockphoto；（卡车）© Robert Pernell/iStockphoto；（轿车）Media Bakery；（SUV）Cezary Wojtkowski/Age Fotostock America。

第509页：© paul kline/iStockphoto。

第514页：Media Bakery。

第521页：© Andrew Howe/iStockphoto。

第526, 547页：© Alphotoke/iStockphoto。

第535页：© Sean Locke/iStockphoto。

第538, 548页：John Reid 提供。

第551页：© peepo/iStockphoto。

## 第11章

第555, 556页（顶部）：© Nicolae Popovici/iStockphoto。

第565, 587页：© David Mantel/iStockphoto。

第560, 587页：© Nikada/iStockphoto。

第565, 587页：© gerenne/iStockphoto。

第567, 588页：© pagadesign/iStockphoto。

第572, 588页：© Jeanine Groenwald/iStockphoto。

第574页：Science Photo Library/Photo Researchers, Inc.

第576, 588页：© Lancia Klein/iStockphoto。

## 第12章

第597, 598页（顶部）：© Volkan Ersoy/iStockphoto。

第598, 626页：© Zone Creative/iStockphoto。

第606, 626页：© Kirby Hamilton/iStockphoto。

第607, 627页：© Rich Legg/iStockphoto。

第612页：© Christopher Futcher/iStockphoto。

第613页：Toptham/The Image Works。

第618–621, 627, 633页（灯泡）：© Kraska/iStockphoto。

### 输入和输出

```python
name = input("Your name: ")
age = int(input("Your age: "))
weight = float(input("Your weight: "))
print("You're are: age, "years old.")
print("Your age: ", end="")   # No newline after output

print("%-20s Age:%3d %8.2f kg" % (name, age, weight))
```

### 处理文件

```python
infile = open("input.txt", "r")
for line in infile :
    line = line.rstrip()
    words = line.split()
    fields = line.split(":")
infile.close()

outfile = open("output.txt", "w")
outfile.write("Hello\n")
outfile.write("%10.2f\n" % value)
outfile.close()
```

### 集合和字典

```python
cast = { "Luigi", "Gumbys", "Spiny" }
audience = set()
if "Luigi" in cast :    # An empty set
    cast.remove("Luigi")

contacts = { "Fred": 7235591, "Mary": 3841212 }
oldContacts = {}    # An empty dictionary
contacts["John"] = 4578102
if "Fred" in contacts :
    contacts.pop("Fred")

for key in contacts :
    print(key, contacts[key])
```

### 类定义

```python
class BankAccount :
    def __init__(self, initialBalance) :
        self._balance = initialBalance
    def withdraw(amount) :
        self._balance = self._balance - amount
    def getBalance() :
        return self._balance

checking = BankAccount(1000)
checking.withdraw(400)
print(checking.getBalance())
```

### 图形

```python
from graphics import GraphicsWindow

win = GraphicsWindow(400, 200)
c = win.canvas()

c.setOutline("red")
c.setFill([255, 0, 100])
c.setColor("gray")

c.drawLine(x1, y1, x2, y2)
c.drawRect(x, y, width, height)
c.drawOval(x, y, width, height)
c.drawText(x, y, text)

win.wait()
```

### 继承

```python
class CheckingAccount(BankAccount) :
    def __init__(self, initialBalance) :
        super().__init__(initialBalance)
        self._transactions = 0
    def deposit(amount) :
        super().deposit(amount)
        self._transactions = self._transactions + 1
```

## 霍斯特曼 + 尼卡斯 = 用 Python 学习编程的全新方式！

这本由 Cay Horstmann 和 Rance Necaise 撰写的激动人心的新教材，介绍了使用 Python 进行编程，侧重于基础知识以及所有优秀程序员都需要的问题解决技能。适合计算机科学、工程、科学或文科专业的学生作为第一门编程课程，无需任何编程经验。

### 主要特点

- 可视化方法激励读者并便于导航。大量插图和照片使概念令人难忘。语法框对代码示例进行注释，以呈现关键点的可视摘要。
- 指导和示例帮助学生取得成功。逐步的“操作方法”框指导学生实现核心概念。示例将这些步骤应用于新问题。“提示”和“常见错误”框指导学生遵循良好实践。
- 熟能生巧。大量练习工具培养学生的信心和技能。每个部分中的自检测试理解，并指导学生进行可以练习所学内容的练习。
- 教授计算机科学原理，而不仅仅是 Python。本书的核心在涉及类和继承之前，先培养学生在控制流、循环、函数、列表、文件 I/O、集合和字典方面的技能。
- 侧重于问题解决。问题解决部分提供在开始编码之前规划和评估解决方案的技术。这些包括使用伪代码进行算法设计、手动跟踪代码段、分镜脚本等。

CAY S. HORSTMANN 是圣何塞州立大学计算机科学系计算机科学教授。他是一位经验丰富的专业程序员，曾担任互联网初创公司的副总裁兼首席技术官，并为主要公司、大学和组织担任顾问。Horstmann 是许多成功的专业和学术书籍的作者，包括 Big Java、Big Java: Late Objects、Big C++ 和 C++ for Everyone —— 以上均由 Wiley 出版。

RANCE D. NECAISE 是威廉与玛丽学院计算机科学系的教员。他在计算机科学学科的广泛范围内拥有超过 22 年的教学经验。Necaise 也是由 Wiley 出版的《使用 Python 的数据结构和算法》的作者，并撰写了大量专业教学在线教程和参考资料。

