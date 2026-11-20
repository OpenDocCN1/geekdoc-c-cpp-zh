

## Let Us C Solutions

### 第19版

### Yashavant Kanetkar

![](img/418ee47257395b664ed4f2b241fb6679_0_0.png)

www.bpbonline.com

2023年第十九修订版
2007年第一版
Copyright © PBP Publications, India
© Let Us C 是 PBP Publications, New Delhi 的注册商标，注册号 1135514
ISBN: 978-93-5511-282-6

版权所有。未经出版商事先书面许可，本出版物的任何部分不得以任何形式或以任何手段存储在检索系统中或复制。

## 责任限制和保证免责声明

本书的作者和出版社已尽力确保书中描述的程序、过程和函数正确。然而，作者和出版社对这些程序或书中包含的文档不作任何种类的明示或暗示担保。在提供、性能或使用这些程序、过程和函数相关的或由此产生的任何事件中，作者和出版社概不承担任何偶然或后果性损害的责任。提到的产品名称仅用于识别目的，可能是其各自公司的商标。

书中提到的所有商标均确认为其各自所有者的财产。

![](img/418ee47257395b664ed4f2b241fb6679_1_0.png)

## 献给

Nalinee 和 Prabhakar Kanetkar

## 关于作者

通过他的书籍以及关于 C、C++、数据结构、VC++、.NET、嵌入式系统等的在线 Quest 视频课程，Yashavant Kanetkar 在过去二十五年中创建、塑造和培养了大量的 IT 职业生涯。Yashavant 的书籍和在线课程在印度和国外培养顶尖 IT 人才方面做出了重大贡献。

Yashavant 的书籍在全球广受认可，数百万学生/专业人士从中受益。他的书籍已被翻译成印地语、古吉拉特语、日语、韩语和中文。他的许多书籍在印度、美国、日本、新加坡、韩国和中国出版。

Yashavant 是 IT 领域备受追捧的演讲者，并在 TEDx、IIT、NIT、IIIT 和全球软件公司举办了研讨会/讲习班。

Yashavant 因其创业、专业和学术卓越，荣获 IIT Kanpur 颁发的“杰出校友奖”。该奖项授予过去 50 年中在其职业和社会改善方面做出重大贡献的 IIT Kanpur 前 50 名校友。

为表彰他对印度 IT 教育的巨大贡献，他连续 5 年获得微软颁发的“最佳 .NET 技术贡献者”和“最有价值专业人士”奖项。Yashavant 拥有 VJTI Mumbai 的 BE 学位和 IIT Kanpur 的 M. Tech. 学位。他目前的任职包括担任 KICIT Pvt. Ltd. 董事和 IIIT, Bangalore 的兼职教员。可以通过 kanetkar@kicit.com 或 http://www.ykanetkar.com 联系他。

## 目录

| 章节 | 页码 |
|---------|------|
| 简介 | vi |
| 0 开始之前 | 1 |
| 1 入门 | 7 |
| 2 C 指令 | 13 |
| 3 决策控制指令 | 25 |
| 4 更复杂的决策制定 | 37 |
| 5 循环控制指令 | 51 |
| 6 更复杂的重复 | 59 |
| 7 分支控制指令 | 69 |
| 8 函数 | 77 |
| 9 指针 | 83 |
| 10 递归 | 91 |
| 11 数据类型再探 | 95 |
| 12 C 预处理器 | 99 |
| 13 数组 | 105 |
| 14 多维数组 | 121 |
| 15 字符串 | 133 |
| 16 处理多个字符串 | 139 |
| 17 结构体 | 145 |
| 18 控制台输入/输出 | 167 |
| 19 文件输入/输出 | 173 |
| 20 输入/输出的更多问题 | 197 |
| 21 位操作 | 203 |
| 22 杂项特性 | 217 |
| 23 定期测试，课程测试 | 223 |

## 简介

对类似《让我们学C语言 解答》一书的首批请求始于《让我们学C语言》第三版发布时。我通过编写此书来回应这些请求。从那以后，我遇到了许多读者，他们说《让我们学C语言》的每个新版本都应该配套两本书——一个新版本的《让我们学C语言 解答》和一个新版本的《让我们学C语言 练习册》。我决定满足这一要求，并从第五版开始同时发布这三本书。

过去18版本书的成功验证了我的信念：如果你有一本书可以让读者交叉核对他创建的解答/程序，那么这将增强他的信心并改善整体语言学习过程。

在本书的所有版本中，有一个人从未厌倦帮助我，那就是 BPB 的 Manish Jain。无论我提出什么请求，他总是同意。

Amol Tambat、Ajay Daga、Prachi Garaye、Amit Mendhe、Vikrant Sahoo、Shoeb Parvez、Monali Nikhare 和 Devshree Satpute 在检查本书多个版本的所有解答方面起了关键作用。非常感谢他们！我重新组织并合理化了《让我们学C语言》第19版的练习。所有这些练习的解答都已包含在本版的《让我们学C语言 解答》中。

## 第零章

### 开始之前

要理解 C 语言并获得使用它的信心，你需要输入本书中的程序，然后指示机器执行它们。要输入任何程序，你需要一个称为编辑器的程序。程序输入后，需要将其转换为机器语言（0 和 1），然后机器才能执行。为了进行此转换，我们需要另一个称为编译器的程序。编译器厂商提供集成开发环境（IDE），它由编辑器和编译器组成。本附录讨论了这些 IDE 及其在线替代方案。

### 集成开发环境（IDE）

有多种 IDE 可用，每种针对不同的处理器和操作系统组合。下面是流行 IDE 的简要描述，以及可以从中下载它们的链接。

### Windows 下的 Turbo C/C++

如果你希望使用 Turbo C/C++，它可在以下网址获取：

https://www.developerinsider.in/download-turbo-c-for-windows-7-8-8-1-and-windows-10-32-64-bit-full-screen/

它非常容易安装，并且支持 Windows 7、8、8.1 和 Windows 10（32/64 位）的全屏/窗口模式。

### Windows 下的 NetBeans

NetBeans 不是编译器。它仅仅是一个 IDE。其 Windows 版本可从以下网址下载：

http://www.netbeans.org

在 Windows 下使用 NetBeans 开发 C 程序时，你还需要安装 Cygwin 软件。Cygwin 附带 GCC 编译器。它可在以下网址获取：

https://www.cygwin.com/

如果在设置 Cygwin 和 NetBeans 时遇到任何困难，以下链接有一个很好的教程：

https://www.wikihow.com/Run-C/%2B%2B-Program-in-Netbeans-on-Windows

### Linux 下的 NetBeans

如果你打算在 Linux 下使用 NetBeans，则不需要 Cygwin，因为大多数 Linux 安装（例如 Ubuntu）都预装了 GCC 编译器。因此，你只需下载并安装适用于 Linux 环境的 NetBeans 即可。

### Windows 下的 Visual Studio

如果你希望使用 Visual Studio Community，它可在以下网址获取：

https://www.visualstudio.com/vs/express/

你可以自由使用上述任何 IDE 来编译本书中的程序。如果你想了解我的个人选择，我更喜欢 NetBeans + Cygwin 或 Visual Studio Community Edition。所有 IDE 都易于使用且免费。

### 在线编译器

随着互联网的普及，如果你愿意，可以完全避免在机器上安装 IDE。使用浏览器，你可以连接到以下任何一个网站来输入、编译和执行你的程序：

https://www.onlinegdb.com/

https://www.tutorialspoint.com/compile_c_online.php

使用在线编译器的局限性是，在使用过程中需要稳定的互联网连接。这些编译器大多使用 gcc 编译器来编译我们的程序。

