# 迁移和树：结构化操作语义学入门指南












汉斯·许特尔是丹麦奥尔堡大学计算机科学系副教授。





# 前言

# 关于本书

这是一本关于结构化操作语义的书；更准确地说，这是一本描述如何使用这种语义方法来描述常见编程语言构造并对程序行为进行推理的书。

本文源自作者在奥尔堡大学计算机科学各学位课程中向所有学生讲授的“语法与语义”课程所使用的长达 10 年以上的讲义。最初是一份 10 页的丹麦语笔记，现已成为一本英文教材。

本书还包含相关材料的章节，即类型系统、指称语义以及理解递归定义所需数学的简要介绍。

# 相关工作

本作品受 Plotkin (1981) 讲义的启发（该讲义同样撰写于丹麦），其中首次提出了这种编程语言语义方法。

结构化操作语义主题也出现在后来的几本书中，这里我将提及其中三本。

Reynolds (1999) 的著作是一本优秀的教材，涵盖了与本书部分相同的主题，但同时使用了指称语义和公理语义以及结构化操作语义。

Winskel (1993) 的著作是另一本非常好的教材，涵盖了与 Reynolds 著作许多相同的主题。

最后，我应该提到 Nielson 和 Nielson (2007)，它介绍了



并阐释了指称语义、公理语义和结构化操作语义，然后介绍了这些语义如何与静态程序分析相关联。

你现在正在阅读的这本书与刚才提到的那些书在三个重要方面有所不同。首先，主题完全是结构化操作语义。其次，Reynolds 和 Winskel 都较早地引入了域理论；本书旨在发展结构化操作语义的理论，并使用数学前提较为基础的方法来加以运用。第三，与 Nielsons 的书不同，本书的重点不是程序分析。相反，它关注的是如何使用操作语义来描述编程语言的常见特征。

# 你需要预先了解的内容

本文*并非*旨在作为编程入门；如果你是抱有这种期望的读者，可能会感到失望！理想的读者应该已经有使用 C、Java 或 Pascal 等高级命令式编程语言进行编程的经验。

编程语言语义学是一门数学理论。因此，读者也应具备一定的数学成熟度。特别是，你应该熟悉离散数学的基本概念——集合、函数和图，以及归纳证明和反证法等证明技巧。第 2 章对其中一些材料进行了简要概述。有几本很好的教材可作为补充参考；我特别推荐 Velleman 的书（Velleman, 2006）。

# 阅读本书的途径

本书分为四部分。在以本书为主要教材的任何课程中，前两部分都必须讲授，因为前四章的内容对于理解本书其余部分的材料是必要的。之后，存在以下依赖关系：

- 第 7 章和第 9 章相互独立，但都扩展了在第 6 章中引入的语言，
- 第 8 章假设读者了解在第 5 章中引入的并行算子，
- 第 10 章关于过程和块的小步语义，也假设读者了解第 6 章，
- 第 11 章假设读者了解第 8 章和第 10 章，最后
- 第 15 章假设读者了解第 14 章的内容。

## 问题与思考

要学习一门数学学科，当然应该仔细阅读文本，但也要学会应用内容。因此，文本中散布着不少问题。经验法则是，问题会出现在文本中变得相关的地方。我选择这种方法，是因为我希望你，读者，能够关注问题与其出现的上下文之间的联系。你可以在不解决问题的情况下阅读大部分文本，但我鼓励你尽可能多地解决问题。在某些地方，我放置了对理解文本很重要的问题，并且它们会被相应地标记。

我还引入了我称之为 **片刻思考** 的小问题。这里的想法是让你仔细思考刚才读过的内容。请_不要_在找到这些小问题的答案之前阅读文本。

## 相关资源

本书有自己的网站 http://www.operationalsemantics.net，其中包含更多信息，包括小问题的提示。该网站还包含本书丹麦语版本 _Pilen ved traekets rod_ 的信息，包括如何获取副本。

## 致谢

本书源于我多年的教学经历，因此，首先，我要感谢多年来与本教材的各个版本共同生活并提出许多有用意见的学生，他们的意见帮助改进和塑造了本书的内容和形式。

其次，我想感谢那些多年来启发我反思教授数学学科和一般教学任务的人：Jens Friis Jørgensen、Steffen Lauritzen、Finn Verner Jensen、Anette Kolmos、Helle Alrø 和 Ole Skovsmose。

第三，我想感谢所有帮助我使本书成为现实的人。
我的感谢归于那些友好地允许我使用第 1 章中图片的人和组织，以及来自剑桥大学出版社的 David Tranah，感谢他的鼓励。
许多同事阅读了手稿的部分内容，并向我提供了大量重要反馈。特别感谢 Denis Bertelsen、Morten Dahl、Ulrich Fahrenberg、Morten Kühnrich、Michael Pedersen、Willard Rafnsson，以及最后但同样重要的是 Gordon Plotkin。

在纯粹个人的层面上，还有其他人也值得感谢。多年来，通过我在人权活动和音乐方面的课外活动，以及最近通过我现在拥有的姐妹和兄弟的大家庭，我结识了许多鼓舞人心的人。我很感激能认识你们所有人。

最后，也是最重要的是，我想感谢我的妻子 Maria 和我们的女儿 Nadia，感谢她们出现在我的生命中。此书献给你们。

# 关于插图

- 第 4 页的 Alfred Tarski 图片由 George M. Bergman 提供，并根据 GNU 自由文档许可证经 Wikimedia Commons 许可使用。
- 第 7 页的 Dana Scott 图片经 Dana Scott 许可使用。
- 第 7 页的 Christopher Strachey 图片经 Martin Campbell-Kelly 许可使用。
- 第 8 页的 Gordon Plotkin 图片经 Gordon Plotkin 许可使用。
- 第 9 页的 Robin Milner 图片经 Robin Milner 许可使用。
- 第 9 页的 Tony Hoare 图片经 Tony Hoare 许可使用。
- 第 10 页的 Joseph Goguen 图片经 Healfdine Goguen 许可使用。
- 第 12 页的 Ariane 5 图片经 ESA/CNES 许可使用，并为 @AFP/Patrick Hertzog，1996 年。
- 第 14 页的 Mars Climate Orbiter 图片经 NASA 许可使用。



# 第一部分

背景

# 语义学问题

本章的目的是让读者了解那些推动并至今仍在激励计算机科学重要领域——编程语言语义学——研究的应用和问题领域。

## 1.1 语义学是意义的研究

编程语言语义学是研究*描述和推理程序行为的数学模型和方法*。
单词*语义学*源自希腊语¹，最初用于语言学。在这里，人们区分了*句法*，即语言结构的研究，*语义学*，即意义的研究，以及*语用学*，即语言使用的研究。

在计算机科学中，我们对句法和语义做出了类似的区分。我们感兴趣的语言是非常广义上的*编程语言*。程序的“意义”是其行为，因此编程语言语义学是编程语言理论中专门研究*程序行为*的部分。

编程语言语义学仅关注程序行为的纯内部方面，即运行中程序内部发生的情况。程序语义学不声称能够处理程序行为的其他方面——例如，程序是否用户友好或有用。

在本书中，当我们谈论语义学时，我们指的是*形式语义学*，
理解为一种依赖于精确数学定义的语义学方法。

![](img/2628ca4176a9a3de8ffeaec24d9f2b8a_22_0.png)

图 1.1 阿尔弗雷德·塔斯基

形式语义学在二十世纪初于数理逻辑的背景下产生。数理逻辑的一个早期目标是为数学语言（包括真理概念）提供精确的数学描述。该领域的重要贡献者是逻辑学家阿尔弗雷德·塔斯基（图 1.1）（Tarski, 1935）。

编程语言语义学中许多最初的洞见和大量基本术语都可以追溯到塔斯基的工作。例如，重要的组合性概念——即复合语言术语的意义应使用其直接组成部分的意义来定义——归功于他。同样，我们需要使用另一种语言，即元语言，来定义目标语言的语义，这一洞见也是如此。

## 1.2 编程语言历史中的例子

编程语言语义学领域诞生于20世纪60年代末。它源于编程语言设计者和实现者在尝试描述新旧编程语言中的各种构造时遇到的许多问题。

### 1.2.1 ALGOL 60

编程语言 ALGOL 60 首次记录于1960年的一篇论文（Backus 和 Naur, 1960），现在通常简称为“ALGOL 60 报告”。ALGOL 60 在许多方面都是编程语言演进中的里程碑。

首先，该语言是一组著名研究人员非常仔细工作的结果，包括 John Backus（FORTRAN 的创建者）、John McCarthy（Lisp 的创建者）和 Peter Naur（他成为第一位丹麦计算机科学教授）。后来在他们的职业生涯中，Backus、McCarthy 和 Naur 都因其在编程语言方面的工作而获得了 ACM 图灵奖。

其次，ALGOL 60 启发了许多后来的语言，其中包括 Pascal 和 Modula。

第三，ALGOL 60 是第一个语法被正式定义的编程语言。使用的记法是上下文无关文法的一种变体，后来被称为 Backus-Naur 范式（BNF）。

然而，就 ALGOL 60 的语义而言，Backus 和他的同事们不得不依赖非常详细的英文描述，因为当时尚不存在程序行为的一般数学理论。事实证明，即使是一群杰出的研究人员（他们大多是数学家），在没有形式化的程序行为数学理论可用时，也无法避免不精确。因此，1963 年，ALGOL 60 委员会发布了 ALGOL 60 报告的修订版（Backus 和 Naur, 1963），试图解决自原始 ALGOL 60 报告发表以来发现的歧义并纠正错误。

然而，这远非故事的结束。1967 年，Donald E. Knuth 发表了一篇论文（Knuth, 1967），指出了 ALGOL 60 中仍然存在的许多问题。

这样的一个问题涉及过程中的全局变量。图 1.2 说明了问题的性质。过程 awkward 是一个返回整数值的过程。

```
integer procedure awkward
begin comment x is a global variable
x := x+1
awkward := 3
end awkward
```

图 1.2 一个 ALGOL 60 过程。其预期行为是什么？





过程 awkward 操纵全局变量的值，因此具有副作用。但是，ALGOL 60 报告并未解释副作用是否允许在过程中出现。因此，也没有解释如果算术表达式包含副作用，应如何对其求值。

让我们考虑一个值为 5 的全局变量 x，并假设我们现在想求表达式 x+awkward 的值。我们应该在求值 awkward 之前还是之后求值 x？如果先求值 x，表达式的值将是 8；如果在调用 awkward 之后再求值 x，我们得到的值是 9！

Knuth 论文的一个后果是，ALGOL 60 委员会重新回到绘图板上以消除歧义。发现这些问题花费了这么长时间的主要原因是，语言设计者没有精确的数学标准来检查语言的所有方面是否都已定义。

### 1.2.2 Pascal

Pascal 是 Algol 家族的后代，由 Niklaus Wirth 创建，并首次在与 Kathleen Jensen 合著的一本书中记录（Jensen and Wirth, 1975）。从那时起，Pascal 一直是世界各地计算机科学学位课程中常见的入门语言。

尽管在阐述语言特性时非常谨慎，Pascal 也饱受非正式语义所带来问题的困扰。特别是，在解释作用域规则方面存在问题——事实上，书中对作用域规则几乎没有解释。文中提到了全局变量；然而，文本中任何地方都没有解释什么是全局变量，更不用说它的作用域应该是什么了。也没有任何规则规定变量必须在使用前声明！

所有现有的 Pascal 实现都假设这一点（指针变量除外），但先声明后使用的约定并不是该语言原始定义的一部分。

## 1.3 Different approaches to program semantics

程序语义学数学理论的发展受到上述示例等例子的激励。提供这种数学理论有几种方法，结果发现它们是相关的。

![](img/2628ca4176a9a3de8ffeaec24d9f2b8a_25_0.png)

图 1.3 达纳·斯科特（左）和克里斯托弗·斯特雷奇（右）

指称语义学是对程序行为的第一个数学描述；它兴起于20世纪60年代末（Strachey, 1966, 1967; Scott and Strachey, 1971），由达纳·斯科特和克里斯托弗·斯特雷奇（图 1.3）开创，当时他们都在牛津大学工作。

在指称语义学中，程序的行为通过定义一个函数来描述，该函数为语言中的每个构造赋予含义。语言构造的含义称为其指称。通常，对于命令式程序，指称将是一个状态转换，即描述如何从变量的初始值得到程序中变量最终值的函数。

结构操作语义学——本书的主要主题——诞生于20世纪80年代初，由戈登·普洛特金（图 1.4）提出，他在1980年于奥胡斯大学休假期间撰写的一组讲义中首次阐述了自己的想法（Plotkin, 1981）。一个重要的早期贡献来自罗宾·米尔纳（图 1.5），他使用普洛特金的方法为进程演算 CCS（通信系统演算）（Milner, 1980）提供了带标签的语义学。Plotkin (2004) 详细介绍了该领域的起源和早期历史。

![](img/2628ca4176a9a3de8ffeaec24d9f2b8a_26_0.png)

图 1.4 戈登·普洛特金

在结构操作语义学中，通过定义一个转换系统来指定程序的行为，其转换关系描述程序的求值步骤。这种方法的一个基本动机是，可以对并发程序给出简单的描述；以前对即使是简单的并行编程语言进行语义描述的尝试都使用了指称语义学，并且结果相当复杂。

这种方法的一个关键洞察，也是我们将在本书中反复提到的一点，是可以以结构化的方式描述语法实体（如程序）的求值步骤，即基于抽象语法的归纳定义。

公理语义学由托尼·霍尔（Hoare, 1969; Apt, 1981）（图 1.6）提出，和指称语义学一样，它是20世纪60年代末的产物。这里通过数理逻辑来描述语言构造。更准确地说，定义了一组规则，描述在语言构造执行前后必须成立的断言。

代数语义学与指称语义学相关，使用通用代数来描述程序的行为（Goguen, 1981; Goguen and Malcolm, 1996）。OBJ 规范语言背后的研究集体成员，以约瑟夫·古根（图 1.7）为突出贡献者，一直是这种方法发展中的重要人物。

这些编程语言语义学的四种方法并非竞争对手。相反，它们相互补充。某些方法在特定情况下比其他方法更合适。例如，使用结构操作语义学来描述

![](img/2628ca4176a9a3de8ffeaec24d9f2b8a_27_0.png)

图 1.5 罗宾·米尔纳

![](img/2628ca4176a9a3de8ffeaec24d9f2b8a_27_1.png)

图 1.6 托尼·霍尔

并行和非确定性程序行为，比使用指称语义学要容易得多。

有许多精确的数学结果阐明了这四种方法之间的关系。
在本书中，我们在第15章中给出了这样的一个结果的示例，在该章中我们

![](img/2628ca4176a9a3de8ffeaec24d9f2b8a_28_0.png)

图 1.7 约瑟夫·古根

表明，Bims 语言的结构操作语义学和指称语义学在非常精确的意义上是等价的。

## 1.4 Applications of program semantics

程序语义学领域在需要精确描述程序行为的情况下证明是非常有用的。以下是一些突出的例子。

### 1.4.1 Standards for implementation

编程语言的形式语义学并非旨在替代入门编程教科书中关于编程构造的非正式描述。形式语义学服务于一个非常不同的目的，即充当任何实现都必须遵循的标准。

第1.2节中提到的例子都帮助计算机科学家认识到，只有精确的语义定义才能对编程语言的所有方面提供详尽且与实现无关的描述。如果一个人是该语言的“超级用户”，其任务是实现解释器或编译器，或者一般来说，创建依赖于语言的编程环境，那么这样的描述就特别必要。形式语义定义的一个突出例子是 Standard ML 的操作语义学（Milner et al., 1997），由罗宾·米尔纳、罗伯特·哈珀、大卫·麦克奎恩和马兹·托夫特提出。后来，大量工作致力于为 Java 和 C# 提供合适的形式语义学；现在既有 Java（Alves-Foss, 1999）的指称语义学和操作语义学，也有 C#（Börger et al., 2005）的指称语义学和操作语义学。

### 1.4.2 Generating interpreters and compilers

编程语言语义的精确定义将规定该语言中程序应如何执行。因此，构建一个编译器/解释器生成器是一个自然的步骤，当给定某种语言 L 的语义定义时，它将为 L 生成编译器（或解释器）。

这样的编译器/解释器生成器已经存在多年。最早的此类系统基于指称语义学（Mosses, 1976; Paulson, 1982）；后来的系统也使用了结构操作语义学的变体（Pettersson, 1999; Diehl, 2000; Chalub and Braga, 2007）。一般来说，其想法并非取代标准编译器实现本身，而是为语言开发者提供一个工具。

在本书附录 B 中，我们给出了一些小示例，描述如何直接从结构操作语义学创建解释器。

### 1.4.3 Verification and debugging – lessons learned

当今许多软件系统都是安全关键的，这意味着执行错误可能产生非常不愉快且深远的后果。人们当然希望能够预测此类事件，以防止它们发生。

在自然科学中，使用数学模型使科学家和工程师能够以很高的精度预测许多事件。工程师使用基于物理学的数学理论来设计桥梁，使其不会坍塌；气象学家使用大气的数学模型来进行天气预报。

同样，我们希望使用基于数学的理论来以精确的方式对程序的行为进行推理。编程语言语义学使这成为可能。

以下示例演示了如果安全关键软件不接受此类分析，可能会发生什么。





## Ariane 5

阿丽亚娜5号火箭的发射是软件错误后果的臭名昭著的例子。

阿丽亚娜5号是由欧洲空间局（ESA）开发的助推火箭。ESA 花了 10 年时间开发阿丽亚娜5号，预算超过 600 万欧元。目标是制造一枚能够将最多 6 吨有效载荷送入地球同步轨道的助推火箭（ESA, 2001）。

1996 年 6 月 4 日，第一枚阿丽亚娜5号发射——参见图 1.8。ESA 对这枚新火箭寄予厚望，因此它携带了四颗昂贵的卫星。

图 1.8 展示了发射过程，也展示了起飞后 39 秒发生的事情：火箭爆炸，整个有效载荷被摧毁。没有保险覆盖这四颗卫星的损失。

爆炸的原因是机载控制软件中的一个错误。该程序旨在跟踪多个飞行数据，其中包括火箭的水平速度。为此，程序的某些部分使用了 16 位。这部分软件是旧版软件，曾用于阿丽亚娜5号的前身——阿丽亚娜4号。然而，阿丽亚娜5号是一枚功率更大、能够达到更高速度的火箭。出于这个原因，控制软件的另一部分将垂直速度表示为 64 位数字（Board, 1996）。

这一设计缺陷的后果触目惊心：每当程序试图将 64 位数字存储为 16 位数字时，就会导致运行时错误。如果该程序在台式计算机上运行，

![](img/2628ca4176a9a3de8ffeaec24d9f2b8a_30_0.png)

图 1.8 阿丽亚娜5号首航的开始与结束

唯一的后果将是运行时环境报告运行时错误，随后程序异常终止。（一个能够区分两种数字表示的类型系统本可以帮助防止此错误在运行时发生。）

然而，这是一款用于助推火箭机载计算机的软件。毫不奇怪，ESA 已采取预防措施：如果火箭的主计算机故障，另一台完全相同的计算机将接管。不幸的是，这台其他计算机运行的是完全相同的程序！

更糟糕的是，包含错误的控制软件部分在起飞时甚至不是必需的。程序这一部分的目的仅仅是确保如果发生意外情况，可以轻松恢复倒计时。

## The Mars Climate Orbiter

如果软件经过系统分析，涉及航天器的另一个软件错误也本可预防。

该软件用于火星气候轨道器，这是一艘无人空间探测器，原本计划绕火星运行并拍摄红色星球的天气现象照片。图 1.9 展示了 NASA 的原意。

发射本身取得了成功！火星气候轨道器于 1999 年 9 月到达火星，机上的计算机将使用机载发动机将探测器置于稳定的低轨道。

事情却出现了不同的情况。NASA 与轨道器失去了无线电联系，并于 1999 年 9 月 23 日报告称探测器已失踪，他们将停止搜寻。

> 我们原本计划以大约 150 千米（93 英里）的高度接近这颗行星。我们以为自己正在这样做，但在审查到达前最后六到八小时的数据后，我们发现实际接近高度要低得多。实际高度似乎大约为 60 千米（37 英里）。我们仍在努力弄清楚发生了什么。（喷气推进实验室, 1999）

1999 年 11 月，NASA 查明了发生的事情（NASA, 1999），解释简单得令人震惊：机载软件的某些部分使用英里（英制单位的一部分，如今几乎只在美国使用）来表示飞船的高度，而软件的其他部分使用千米（国际单位制的一部分，当今世界上几乎所有其他国家都在使用，

![](img/2628ca4176a9a3de8ffeaec24d9f2b8a_32_0.png)

图 1.9 火星气候轨道器

包括英国）。一个能够表示这种度量单位区别的类型系统在这里本可以非常有用。

如今，NASA 致力于开发查找和预防软件错误的方法，这些技术都基于编程语言语义学。

## 软件验证方法与工具

幸运的是，在上述两个案例中，没有人员伤亡，但后果代价极其昂贵。这两个故事的共同寓意是，为了防止人员伤亡和/或昂贵设备的损失，必须对安全关键软件的行为进行系统而彻底的分析。

自 20 世纪 90 年代初以来，人们投入了大量精力来创建可以分析和调试软件的方法和软件工具。这些方法和工具都基于编程语言语义学理论。

其中最著名的此类工具包括由贝尔实验室 Unix 团队成员开发的 SPIN（Holzmann, 1990）、在斯坦福研究所开发的 PVS（Owre et al., 1992）、由 Inmos 公司与牛津大学研究人员共同开发的 FDR（Roscoe, 1995），以及在乌普萨拉大学和奥尔堡大学开发的 UPPAAL（Bengtsson et al., 1995）。

## 1.4.4 编程语言的原理

本书的一个重要目标是展示如何使用结构化操作语义学对编程语言的原理进行系统阐述。

本书其余部分讨论的所有编程语言都是简单的玩具语言，旨在说明特定方面。实际编程语言包含大量方面，所有这些方面都很重要；然而，如果我们同时引入所有这些方面，表述将变得过于复杂，对读者没有帮助。

编程语言理论的研究为编程语言领域中发现的许多现象提供了系统的、希望是优雅的阐述。例如，通过研究编程语言语义学，我们能够看到指针、引用参数和面向对象语言中的引用等看似无关的现象如何在同一个简单框架内被描述。对底层原理的这种更深入的理解可以帮助语言设计师创建更好的编程语言以及更好的解释器和编译器。

# 2 数学预备知识

本章旨在简要介绍本书其余部分使用的数学概念。具有集合论和数学归纳法先验知识的读者也应阅读本章，以熟悉本书其余部分将使用的符号。

### 2.1 数学归纳法

在计算机科学中，我们经常使用数学归纳法来证明定理。当我们想要证明以下形式的定理时，这种简单的证明技术非常有用：

对于每个自然数 $k \ge c$，都有……

数学归纳法的基本思想是证明定理在 $k = c$ 时成立，并且随着计数递增而保持成立。策略如下。

- 1. 基础情况表明定理对最小情况（即 $k = c$ 的情况）成立。
- 2. 归纳步骤表明，如果我们假设定理对任意 $k$（其中 $k \ge c$）成立，那么它对 $k + 1$ 也成立。

以下是使用这种证明技术的一个小示例。

### 定理 2.1

对于每个自然数 $k \ge 1$，由以下定义的和 $S(k)$

$S(k) = 1 + \dots + k = \sum_{i=1}^k i$

满足 $S(k) = k(k+1)/2$。




证明。这是一个形如“对于每个自然数 $k$”的陈述，因此我们对 $k$ 进行归纳。

**基本情形** – $k = 1$: 我们有 $\sum_{i=1}^k i = 1$ 且 $1(1+1)/2 = 1$，因此结果对基本情形成立。

**归纳步骤** – 假设对 $k$ 成立，证明对 $k + 1$ 成立: 此处我们的归纳假设为 $S(k) = k(k+1)/2$。我们现在必须证明 $S(k+1) = (k+1)(k+2)/2$。和 $S(k+1)$ 可写为

$S(k+1) = 1 + \cdots + k + (k+1) = \overbrace{1 + \cdots + k}^{S(k)} + (k+1)$.

现在注意，该和的前 $k$ 项加起来等于 $S(k)$。根据归纳假设，我们有 $S(k) = k(k+1)/2$，因此

$S(k+1) = \frac{k(k+1)}{2} + (k+1)$.

然后，通分后，我们有

$S(k+1) = \frac{k(k+1)}{2} + \frac{2(k+1)}{2} = \frac{(k+1)(k+2)}{2}$,

这就是我们需要证明的。

有时使用一种称为**强归纳原理**的数学归纳法变体会比较方便。要证明“对于每个自然数 $k \ge c$ 我们有……”这一主张对所有 $k$ 成立，我们按以下步骤进行。

- 1. 在基本情形中，我们证明对 $k = c$ 的主张成立。
- 2. 在步骤中，我们假设主张对所有 $k' \le k$ 成立，并证明对 $k + 1$ 的主张成立。

## 2.2 逻辑符号

在本书余下部分，我们使用标准的逻辑符号，尽管方式相当非正式，也就是说，我们并不固定某个必须在其中进行陈述的特定逻辑。

### 2.2.1 布尔连接词

有时我们使用布尔连接词 \(\wedge\)（与）、\(\vee\)（或）和 \(\neg\)（非）。最重要的是要记住，逻辑“或” \(\vee\) 要求它所连接的逻辑陈述中*至少有一个*为真，整个陈述才为真。因此，

\(2 + 2 = 4 \vee 3 + 1 = 4\)

为真，下式亦然：

\(2 + 2 = 5 \vee 2 + 2 = 4\),

但

\(2 + 2 = 5 \vee 2 + 2 = 3\)

不为真。

### 2.2.2 量词

我们经常使用谓词逻辑中熟知的两个量词。

- *全称量词* \(\forall\) 用于表示“对于所有”。例如，我们可以写

\(\forall x.2x = x + x\),

其预期含义是对于所有数 $x$，$2x$ 等于 $x + x$。

- *存在量词* \(\exists\) 用于表示“存在”。我们可以使用存在量词来写，例如

\(\exists y.y > 0\),

其预期含义是存在一个数 $y$，其严格大于 0。

我们还可以*混合量词*，这使我们可以写，例如

\(\forall x.\exists y.y + y = x.\) (2.1)

**思考一下 2.2** (2.1) 的预期含义是什么？

## 2.3 集合

集合是任意的对象集合。人们可以说，例如，所有整数的集合、所有计算机科学专业学生的集合或所有非洲国家的集合。集合的成员称为其元素。在集合中，每个元素恰好出现一次。

集合可以通过在花括号内列出其元素来描述。如果 $x$ 是集合 $A$ 的元素，我们写 $x \in A$。如果 $x$ 不是集合 $A$ 的成员，我们写 $x \notin A$。

**示例 2.3** {1, 2, 42} 是一个元素为整数 1、2 和 42 的集合。{a, b, 47, Sweden} 是一个元素为字母 a 和 b、整数 47 和国家 Sweden 的集合。我们有 1 ∈ {1, 2, 42}，但也有 3 ∉ {1, 2, 42}。

通常，人们通过定义元素应来自的全集以及元素必须满足的条件来定义集合。这称为集合抽象。

**示例 2.4** 设 $N$ 为自然数集合。集合抽象 {n ∈ N | ∃i ∈ N.n = i^2} 表示完全平方数的集合。

**思考一下 2.5** 我们还如何称呼以下集合？{n ∈ N | ∀i ∈ N : if n ≠ i, i > 1 and n > 1 then n/i ∉ N}。

当我们使用量词时，有时通过对集合进行量化来限制量化范围，因此我们可以写，例如

```
∀x ∈ N.x + x ≥ x. (2.2)
```

**思考一下 2.6** (2.2) 的预期含义是什么？

在本书余下部分，我们几乎总是用**粗体**并以**大写**字母开头来写集合。集合的元素永远不会用粗体书写，且除少数例外外仅用小写。因此 **EnvV** 表示一个集合，而 **envv** 是集合的一个元素。

集合可以进行比较。符号 **A ⊆ B** 表示集合 **A** 的每个元素也属于集合 **B**（**A** 被称为 **B** 的一个*子集*）。更正式地说：**A ⊆ B** 如果且仅如果，对于每个 $x$，只要 $x \in \mathbf{A}$，则也有 $x \in \mathbf{B}$。

两个集合 **A** 和 **B** 相等，当且仅当它们包含相同的元素，即 $x \in \mathbf{A}$ 当且仅当 $x \in \mathbf{B}$。因此，**A = B** 当且仅当 **A ⊆ B** 且 **B ⊆ A**。

## 2.4 集合运算

从旧集合构建新集合有一些常见方法——这些被称为集合运算。

### 2.4.1 并集

设 $A$ 和 $B$ 为任意集合。集合 $A \cup B$ 定义为恰好包含在 $A$ 或 $B$ 中（或两者中）的元素的集合：

A ∪ B = {x | x ∈ A or x ∈ B}.

$A \cup B$ 称为 $A$ 和 $B$ 的并集。

**示例 2.7** 设 $A = \{1, 2\}$ 且 $B = \{2, 3\}$。则 $A \cup B = \{1, 2, 3\}$。

**思考一下 2.8** 设 $A$ 为含 $m$ 个元素的有限集，$B$ 为含 $n$ 个元素的有限集。并集 $A \cup B$ 最多有多少个元素？

### 2.4.2 交集

设 $A$ 和 $B$ 为集合。集合 $A \cap B$ 定义为恰好包含同时在 $A$ 和 $B$ 中的元素的集合：

A ∩ B = {x | x ∈ A and x ∈ B}.

$A \cap B$ 称为 $A$ 和 $B$ 的交集。

**示例 2.9** 设 $A = \{1, 2\}$ 且 $B = \{2, 3\}$。则 $A \cap B = \{2\}$。

**思考一下 2.10** 设 $A$ 为含 $m$ 个元素的有限集，$B$ 为含 $n$ 个元素的有限集。交集 $A \cap B$ 最多有多少个元素？

### 2.4.3 幂集

设 $A$ 为集合。则 $P(A)$ 是 $A$ 的所有子集的集合：

P(A) = {C | C ⊆ A}.

$P(A)$ 称为 $A$ 的幂集。有时人们会看到另一种幂集的记法，即 $2^A$。在本书中，我们将始终使用 $P(A)$。

**示例 2.11** 设 $A = \{1, 2\}$。则 $P(A) = \{\emptyset, \{1\}, \{2\}, \{1, 2\}\}$。

**思考一下 2.12** 设 **A** 为含 $m$ 个元素的有限集。$\mathcal{P}(\mathbf{A})$ 将恰好有多少个元素？

### 2.4.4 笛卡尔积

设 **A** 和 **B** 为集合。则 $\mathbf{A} \times \mathbf{B}$ 表示有序对的集合，其第一个坐标是 **A** 的元素，第二个坐标是 **B** 的元素：

\(\mathbf{A} \times \mathbf{B} = \{(a, b) \mid a \in \mathbf{A}, b \in \mathbf{B}\}.\)

$\mathbf{A} \times \mathbf{B}$ 称为 **A** 和 **B** 的笛卡尔积。

**示例 2.13** 设 $\mathbf{A} = \{1, 2\}$ 且 $\mathbf{B} = \{2, 3\}$。则
\(\mathbf{A} \times \mathbf{B} = \{(1, 2), (1, 3), (2, 2), (2, 3)\}.\)

可以定义任意多个集合的笛卡尔积。设 $A_1, \dots, A_k$ 为 $k$ 个集合的族。则 $A_1 \times \cdots \times A_k$ 是所有 $k$ 元组的集合，其第 $i$ 个坐标属于 $A_i$：

\(A_1 \times \cdots \times A_k = \{(a_1, \dots, a_k) \mid a_i \in A_i \text{ for } 1 \le i \le k\}.\)

如果用于形成乘积的集合是同一个集合，我们将 \(\overbrace{\mathbf{A} \times \cdots \times \mathbf{A}}^{k \text{ times}}\) 写为 $\mathbf{A}^k$。

**思考一下 2.14** 设 **A** 为含 $m$ 个元素的有限集，**B** 为含 $n$ 个元素的有限集。$\mathbf{A} \times \mathbf{B}$ 中有多少个元素？

## 2.5 关系

关系是一个元组的集合，所有元组都取自同一个笛卡尔积。设 $A_1, \dots, A_k$ 为一组集合。则 $A_1, \dots, A_k$ 之间的一个 $k$ 元关系是 $A_1 \times \cdots \times A_k$ 的任意子集。如果 $k=2$，我们称该关系为*二元关系*。

有些关系是众所周知的，并使用中缀记法，因此我们写例如 $2 < 3$ 而不是 $(2, 3) \in <$。

我们现在将此记法推广到任意二元关系：如果我们有一个二元关系 $R$ 且 $(a, b) \in R$，我们将改写 $aRb$。

**示例 2.15** 设 $\mathbf{A} = \{1, 2\}$ 且 $\mathbf{B} = \{2, 3\}$。则 $R = \{(1, 2), (2, 2)\}$ 是 **A** 和 **B** 之间的一个二元关系。这里 $1R2$ 和 $2R2$，但 $1R3$ *不* 成立。




我们常对一种特殊的关系感兴趣。等价关系是任何与等号（=）共享某些属性的关系。

**定义 2.16** 设 $R$ 是集合 $\mathbf{A}$ 上的一个二元关系，即 $R \subseteq \mathbf{A} \times \mathbf{A}$。若满足以下条件，则称 $R$ 为 $\mathbf{A}$ 上的等价关系：

- $R$ 是自反的，即当 $x \in \mathbf{A}$ 时总有 $xRx$
- $R$ 是对称的，即当 $x, y \in \mathbf{A}$ 时 $xRy$ 蕴含 $yRx$
- $R$ 是传递的，即当 $x, y, z \in \mathbf{A}$ 时，若 $xRy$ 且 $yRz$，则也有 $xRz$

**思考一下 2.17** 设 $\mathbf{A}$ 为人集合。设 $p_1$ 和 $p_2$ 为任意两人，若 $p_1$ 和 $p_2$ 有相同的父母，则记作 $p_1 \bowtie p_2$。证明 $\bowtie$ 是一个等价关系。

**思考一下 2.18** 设 $\mathbf{A}$ 为人集合。设 $p_1$ 和 $p_2$ 为任意两人，若 $p_1$ 和 $p_2$ 至少有一个共同的父母，则记作 $p_1 \equiv p_2$。$\equiv$ 是一个等价关系吗？

## 2.6 函数

函数 $f$ 是一种特殊的二元关系。设 $\mathbf{A}$ 和 $\mathbf{B}$ 为集合。则从 $\mathbf{A}$ 到 $\mathbf{B}$ 的一个函数是 $\mathbf{A}$ 和 $\mathbf{B}$ 之间的一个二元关系，它为每个元素 $a \in \mathbf{A}$ 指定一个唯一的元素 $b \in \mathbf{B}$。

若 $f$ 是从 $\mathbf{A}$ 到 $\mathbf{B}$ 的函数，我们常简单地写作 $f : \mathbf{A} \rightarrow \mathbf{B}$。我们有时说 $f$ 具有类型 $\mathbf{A} \rightarrow \mathbf{B}$。

若 $f : \mathbf{A} \rightarrow \mathbf{B}$，我们称 $\mathbf{A}$ 为 $f$ 的定义域，称 $\mathbf{B}$ 为 $f$ 的值域或陪域。我们常写 dom($f$) 和 ran($f$) 分别表示 $f$ 的定义域和值域。

若 $f : \mathbf{A} \rightarrow \mathbf{B}$ 且 $f$ 将元素 $x$ 映射到元素 $y$，我们写作 $f(x) = y$。这里 $x$ 称为函数的参数。有时我们省略括号，简单地写作 $fx = y$。

我们常通过给参数赋值来定义函数。

**示例 2.19** 由赋值 $t(1) = 2$、$t(2) = 3$ 和 $t(7) = 2$ 定义的关系 $t$ 是一个函数，其 dom($t$) = $\{1, 2, 7\}$ 且 ran($t$) = $\{2, 3\}$。

**示例 2.20** 由赋值 $t(1) = 7$、$t(1) = 8$ 和 $t(2) = 7$ 定义的关系 $t$ 不是一个函数，因为它并未为每个参数给出唯一的值；特别是，参数 1 被赋予了两个不同的值。

**思考一下 2.21** 设关系 $t$ 由赋值 $t(1) = 1$、$t(2) = 1$、$t(3) = 1$ 定义。$t$ 是从 $\{1, 2, 3\}$ 到 $\{1, 2, 3\}$ 的函数吗？

### 2.6.1 偏函数和全函数

在程序语义学中，我们常考虑满足函数唯一性条件但可能不为每个参数赋值的类函数对象。

从 A 到 B 的偏函数是一个二元关系 f，使得对于每个参数 a，至多存在一个值 b 使得 f(a) = b。我们再次称 A 为 f 的定义域，B 为 f 的值域。我们写作 f : A -> B。

请注意，上述条件意味着某些参数可能不产生值。如果一个偏函数实际上为其定义域中的每个参数都产生一个值，则称其为全函数。

**示例 2.22** 考虑由赋值 f(1) = 2、f(2) = 3 和 f(4) = 2 给出的关系。f 则是从 {1, 2, 3, 4} 到 {1, 2, 3, 4} 的一个偏函数，因为它满足值的唯一性条件，但 f(3) 未定义。

**思考一下 2.23** 找出一个不是全函数且定义域为实数集的偏函数。

**思考一下 2.24** 全函数是偏函数吗？

### 2.6.2 定义函数

人们常通过提供一个表达式来定义函数 f，该表达式给定参数 x 时定义如何求得 f(x)。

**示例 2.25** 函数 f（其中 dom(f) = N 且 ran(f) = N）由 f(x) = x + 1 定义，它将每个自然数映射到其直接后继。

### 2.6.3 函数空间

设 A 和 B 为集合。则 A -> B 表示从 A 到 B 的函数集合：

```
A -> B = {f | f : A -> B}.
```

我们称这个集合为从 A 到 B 的函数空间。因此，我们也可以写作 f \in A -> B 而非 f : A -> B。

**示例 2.26** 假设 A = {1, 2} 且 B = {2, 3}。则有 A → B = {f₁, f₂, f₃, f₄}，其中

- f₁(1) = 2, f₁(2) = 2;
- f₂(1) = 3, f₂(2) = 3;
- f₃(1) = 3, f₃(2) = 2;
- f₄(1) = 2, f₄(2) = 3。

**思考一下 2.27** 设 A = {a, b, c} 且 B = {x, y, z}。求 A → B。

**思考一下 2.28** 设 A 为含 m 个元素的有限集，B 为含 n 个元素的有限集。A → B 中有多少个元素？

我们也可以定义偏函数空间——如果 A 和 B 是集合，则 A → B 表示从 A 到 B 的偏函数集合。

A → B = {f | f : A → B}.

**思考一下 2.29** 同前，设 A = {a, b, c} 且 B = {x, y, z}。求 A → B。

# 第二部分

## 首批示例

# 基本原理

在本章中，我们将遇到结构化操作语义的首批示例，即算术表达式和布尔表达式的大步语义和小步语义。这些示例规模较小，但仍能引入我们在本书余下部分将使用的原理。

结构化操作语义是语法导向的，因此我们首先介绍抽象语法的概念。我们在本章中使用抽象语法来介绍语言 Bims，它构成了本书中考虑的几乎所有微型编程语言的核心。

本章余下部分专门介绍结构化操作语义的基础。一个核心概念是转换系统。转换系统使用转换规则来定义。

本章的最后一节简要探讨了如何现在表述和证明结构化操作语义的属性。我们将在后续章节中回到这个话题。

### 3.1 抽象语法

为了描述程序的行为，我们必须首先介绍程序的结构，即其语法。在程序语义学中，我们不关心语法分析——那是解析理论的一部分。相反，我们关心抽象语法的概念，它将允许我们描述程序的基本结构。换句话说，抽象语法不涉及运算符优先级等问题。

编程语言的抽象语法定义如下。

- 我们假设有一组*语法范畴*。
- 对每个语法范畴，我们给出一组有限的*构成规则*，用于定义该范畴的元素如何构建。这些构成规则以无上下文产生式规则的形式给出。

### 3.1.1 语言 Bims 及其抽象语法

本书余下大部分内容考虑一种名为 Bims 的微型语言的扩展。¹ Bims 使用语句、算术表达式、布尔表达式、变量和数字。

Bims 的这些基本实体中的每一个都由 Table 3.1 中给出的一个语法范畴表示。为了表示语法范畴的任意元素，我们使用元变量。在 Table 3.1 中，S 是语句的元变量，b 是布尔表达式的元变量，等等。我们谈论元变量是为了明确，例如 x 表示任意变量，而不是 y 或 z 这样的实际变量。为了避免混淆，我们经常使用下标来区分变量的出现——b1、b2 等。

我们通过一组构成规则来定义语法范畴中成员的结构。这些规则也可以在 Table 3.1 中找到。构成规则是巴科斯-纳尔范式风格的产生式规则。

请注意，我们没有为 Num 和 Var 提供构成规则；我们将假设 Num 的元素是使用十进制表示法书写的数字，而 Var 的元素是拉丁字母字符串。然而，我们还需要一种符号来谈论数字所表示的实体，即数值。出于这个原因，我们将在本章余下部分给数字加下划线。因此，10 是用十进制表示法书写的数字，而 10 是数值十（对应许多人拥有的脚趾数量）。

在 Aexp 的构成规则中

```
a ::= n | x | a₁ + a₂ | a₁ * a₂ | a₁ - a₂ | (a₁)
```

我们有多个右侧。算术表达式 a 可以是例如数字 n、变量 x 或求和表达式 a1 + a2。在这条规则中，右侧 n 被称为语法范畴的简单元素，而右侧 a1 + a2 被称为复合元素，因为它由较小的元素构建而成。我们称 a1 和 a2 为 a1 + a2 的直接组成部分。请注意，我们在构成规则中使用元变量的下标仅是为了能够区分同一元变量的不同出现。

> **思考一下 3.1（重要）** 直接组成部分是什么

¹ 基本命令式语句。





## 语法范畴

- n \in Num – 数值
- x \in Var – 变量
- a \in Aexp – 算术表达式
- b \in Bexp – 布尔表达式
- S \in Stm – 语句

## 形成规则

```
S ::= x:=a | skip | S1;S2 | if b then S1 else S2 |
     while b do S
b ::= a1 = a2 | a1 < a2 | ¬b1 | b1 ∧ b2 | (b1)
a ::= n | x | a1+a2 | a1*a2 | a1-a2 | (a1)
```

### 表 3.1 Bims 的抽象语法

以下算术表达式的组成成分是什么？

```
(3+4)*(14*9).
```

为什么它们不是 3、4、14 和 9？

请注意，由于我们区分了数字和数值，我们写 * 来表示这个乘法符号是一个语法构造子，可用于形成复合算术表达式，而不表示数字的乘法。

如果函数的定义域是一个语法范畴，我们使用粗方括号来括起其参数。例如，在第 14 章中我们将引入一个函数 S，其参数为 Stm 的任意成员。我们随后写 S[while b do S] 来表示对 S 的应用。

Bims 是一种非常小的编程语言，但众所周知，所有可计算函数都可以在仅具有 Bims 特性的语言中表示（Jacopini 和 Böhm, 1966）。因此，Bims 被认为是图灵完备的。2

## 3.1.2 一些有用的约定

我们引入了一些约定，使在 Bims 中编写表达式和语句稍微容易一些。

- 在布尔表达式中，我们将使用不等号 $\neq$，以便可以写出 $a_1 \neq a_2$。这应被读作 $\neg(a_1 = a_2)$ 的简写。

- 在算术表达式中，我们假设 $*, +$ 和 $-$ 的正常运算符优先级，因此例如 $x * y + z$ 应读作 $x + (y * z)$。

- 在语句中，我们假设分号运算符是左结合的。因此 $S_1; S_2; S_3$ 应读作 $S_1; (S_2; S_3)$，即其直接组成成分为 $S_1$ 和 $S_2; S_3$ 的语句。

## 3.2 过渡系统

结构化操作语义定义了一个过渡系统。

过渡系统是一种特殊的有向图。图的顶点称为配置。它们对应于程序及其当前状态的快照。边称为过渡。它们对应于程序的步骤。有些配置没有从它们出发的过渡；这种配置称为终端配置。

过渡是一对 $(\gamma, \gamma')$，其中 $(\gamma, \gamma')$ 表示我们可以从配置 $\gamma$ 在一步内到达配置 $\gamma'$。换句话说，过渡集合在配置集合上形成一个二元关系，因此我们谈论这个二元关系。

我们得到以下定义。

定义 3.2 过渡系统是一个三元组 $(\Gamma, \rightarrow, T)$，其中 $\Gamma$ 是配置集合，$\rightarrow$ 是过渡关系，是 $\Gamma \times \Gamma$ 的子集，而 $T \subseteq \Gamma$ 是终端配置集合。

示例 3.3 考虑第 31 页图 3.1 中的过渡系统。这里过渡系统的组成部分如下：

```
$\Gamma = \{\gamma_1, \gamma_2, \gamma_3, \gamma_4\}$
$\rightarrow = \{(\gamma_1, \gamma_2), (\gamma_1, \gamma_4), (\gamma_2, \gamma_3)\}$
$T = \{\gamma_3, \gamma_4\}$
```

有时可以将过渡系统定义为类似图 3.1 的图片。然而，这仅对于具有有限多个配置的过渡系统可行。在典型的编程语言语义描述中，每个可能程序的每个可能中间状态都会有一个配置，每个可能程序步骤都会有一个过渡。因此，在下一节中我们将引入一种系统方法来定义描述编程语言构造行为的过渡系统。这种方法利用语言中构造的结构，因此得名 _结构化操作语义_。

![](img/2628ca4176a9a3de8ffeaec24d9f2b8a_49_0.png)

### 图 3.1 一个非常小的过渡系统

## 3.3 大步语义与小步语义

有两种操作语义，以不同方式描述计算。在 _大步语义_ 中，单个过渡 $\gamma \to \gamma'$ 描述从配置 $\gamma$ 开始的整个计算，且 $\gamma'$ 始终是终端配置。在 _小步语义_ 中，单个过渡 $\gamma \to \gamma'$ 描述较大计算的单个步骤，且 $\gamma'$ 不必是终端配置。

在本书中，我们将考虑这两种语义，因为两者都有其合理性和优势。在某些情况下，大步语义的优势在于更容易表述。在其他情况下，特别是涉及并行性概念的语言中，小步语义是最自然的选择。

## 3.4 算术表达式的操作语义

结构化操作语义的首批示例涉及算术表达式，即语法范畴 **Aexp**。

在本章中，我们做出简化假设，即算术表达式不包含变量，也就是说，它们可以使用以下形成规则构建：

```
a ::= n | a_1 + a_2 | a_1 * a_2 | a_1 - a_2 | (a_1)
```

在下一章中，我们将展示如何引入变量。

### 3.4.1 Aexp 的大步语义

我们的第一个结构化操作语义将是大步语义。在我们的过渡系统中，每个过渡都将对应于算术表达式的完整求值。

因此，过渡的形式为 \(a \rightarrow v\)，其中 \(a \in \mathbf{Aexp}\) 且 \(v \in \mathbb{Z}\)。以下是第一个示例。考虑表达式 (2+3)*(4+9)。要对该表达式求值，我们必须先求直接组成成分 (2+3) 和 (4+9) 的值，然后将这些中间结果相乘。

由于我们将 \(a \rightarrow v\) 视为“表达式 \(a\) 求值为值 \(v\)”，我们可以写出

```
If \(a_1 \rightarrow v_1\) and \(a_2 \rightarrow v_2\) then \(a_1 + a_2 \rightarrow v\) where \(v = v_1 + v_2\).
```

我们通常用以下方式书写：

```
\(\frac{a_1 \rightarrow v_1 \quad a_2 \rightarrow v_2}{a_1 + a_2 \rightarrow v} \quad \text{where } v = v_1 + v_2. \quad (3.1)\)
```

规则 (3.1) 是我们的第一个过渡规则示例。断言 \(a_1 + a_2 \rightarrow v\) 称为规则的结论，断言 \(a_1 \rightarrow v_1\) 和 \(a_2 \rightarrow v_2\) 称为规则的前提。条件 \(v = v_1 + v_2\) 称为侧条件。

我们现在可以为乘法表达式、带括号的表达式和数值制定类似的过渡规则。

规则见表 3.2。

在数值规则 [NUMss] 中，我们假设存在一个语义函数 \(\mathcal{N} : \mathbf{Num} \rightarrow \mathbb{Z}\)，它为每个数值给出其值的数字，例如 \(\mathcal{N}[3] = 3\) 和 \(\mathcal{N}[-42] = -42\)。请注意，该规则没有前提。这种规则称为公理。

这些规则共同为我们提供了可能过渡的定义，因此规则集定义了过渡关系 \(\rightarrow\)：\(a\) 求值为值 \(v\) 当且仅当

| 规则 | 前提 | 结论 |
|------|------|------|
| [PLUSBSS] | a1 -> v1, a2 -> v2 | a1 + a2 -> v 其中 v = v1 + v2 |
| [MINUSBSS] | a1 -> v1, a2 -> v2 | a1 - a2 -> v 其中 v = v1 - v2 |
| [MULTBSS] | a1 -> v1, a2 -> v2 | a1 * a2 -> v 其中 v = v1 * v2 |
| [PARENTBSS] | a1 -> v1 | (a1) -> v1 |
| [NUMBSS] | — | n -> v 如果 N[n] = v |

### 表 3.2 Aexp 的大步过渡规则

可以通过从公理出发并使用过渡规则直到到达结论 $a \to v$ 来证明断言 $a \to v$。

## 定义结构化操作语义

我们现在有一个由过渡系统 $(\Gamma, \to, T)$ 给出的 **Aexp** 的大步语义，其中配置集合 $\Gamma = \mathbf{Aexp} \cup \mathbb{Z}$，过渡关系 $\to$ 由表 3.2 的规则定义，终端配置集合为 $T = \mathbb{Z}$。

这是我们结构化操作语义的第一个示例，之后我们给出的所有示例都将遵循相同的模式。结构化操作语义假设我们已给出抽象语法，然后按如下方式定义过渡系统 $(\Gamma, \to, T)$。

- 首先，确定过渡应具有的格式。我们过渡系统中的所有过渡都必须遵守此格式。

- 接下来，我们定义配置集合 $\Gamma$ 并定义终端配置子集 $T \subseteq \Gamma$。

- 最后，我们通过一组过渡规则定义过渡关系 $\to$。当且仅当可以使用过渡规则从公理证明过渡存在时，该过渡才存在。

请注意，表 3.2 中的我们的过渡规则是语法导向的，这意味着对于我们语法范畴中的每个形成规则，我们都有若干针对它的过渡规则。我们始终提出此要求。





## 如何构建推导树

我们可以使用表 3.2 中的规则来得出存在转换 \((2+3)*(4+9) \to 65\) 的结论。我们通过使用转换规则来证明其存在。首先，根据规则 [NUMBSS] 我们知道 \(2 \to 2\) 且 \(3 \to 3\)。根据规则 [PLUSBSS]，我们因此得出 \(2+3 \to 5\)。根据规则 [PARENTBSS]，我们有 \((2+3) \to 5\)。同样，根据规则 [NUMBSS] 我们知道 \(4 \to 4\) 且 \(9 \to 9\)，进而使用规则 [PLUSBSS]，我们得到转换 \(4+9 \to 13\)。然后，应用 [PARENTBSS] 这给出了 \((4+9) \to 13\)。最后，使用 [MULTBSS] 我们得到了所需的转换 \((2+3)*(4+9) \to 65\)。

上述转换存在性的证明通常以推导树的形式呈现，如图 3.2 所示。

**定义 3.4** (推导树) 假设给定一个有限的转换规则集 \(R\)，并令 \(A \subseteq R\) 为公理集。*推导树*是一个有限节点标记树，其节点按如下方式由转换标记。

- 1. 所有叶节点均由 \(A\) 的成员标记
- 2. 一个由 \(C\) 标记的节点，若存在 \(R\) 中形式为下述的转换规则，则其后代节点由 \(P_1, ..., P_n\) 标记

  ```
  \(\frac{P_1, ..., P_n}{C}\)
  ```

推导树通常采用自顶向下的过程构建，从根节点开始，因为人们通常关心确定转换的结果——在此例中，即算术表达式求值的结果。

例如，假设我们想求 \((2+3)*(4+9)\) 的求值结果。这等同于询问是否存在某个值 \(v\) 使得转换 \((2+3)*(4+9) \to v\) 存在。这进而等同于询问是否存在一棵根节点标记为 \((2+3)*(4+9) \to v\) 的推导树。

这样的树能存在吗？如果存在，我们在构建结束时必须使用规则 [MULTBSS] 来得出

```
\(\frac{(2+3) \to v_1 \quad (4+9) \to v_2}{(2+3)*(4+9) \to v} \quad \text{where } v = v_1 \cdot v_2\)
```

对某些 \(v_1\) 和 \(v_2\)。我们现在必须找到 \(v_1\) 和 \(v_2\)，因此需要为 \((2+3) \to v_1\) 和 \((4+9) \to v_2\) 构建推导树，其中 \(v = v_1 \cdot v_2\)。

如果存在一棵根节点标记为 \((2+3) \to v_1\) 的树，作为其构建的最后一步，我们必须使用规则 [PARENTBSS] 并以前提 \(2+3 \to v_1\)，使得

```
\(\frac{2 \to 2 \quad 3 \to 3}{2+3 \to 5} \qquad \frac{4 \to 4 \quad 9 \to 9}{4+9 \to 13}\)
\(\frac{(2+3) \to 5 \quad (4+9) \to 13}{(2+3)*(4+9) \to 65}\)
```

图 3.2 针对 \((2+3)*(4+9) \to 65\) 的大步转换的推导树

```
\(\frac{2+3 \to v_1}{(2+3) \to v_1}\)
```

那么我们如何找到转换 \(2+3 \to v_1\) 呢？这只能通过使用 [PLUSBSS] 来得出：

```
\(\frac{2 \to v_{11} \quad 3 \to v_{12}}{2+3 \to v_1} \quad \text{where } v_1 = v_{11} + v_{12}.\)
```

但根据 [NUMBSS]，我们立即得到 \(2 \to 2\) 且 \(3 \to 3\)，因此 \(v_{11} = 2\) 且 \(v_{12} = 3\)。

我们现在所需做的就是为 \((4+9) \to v_2\) 构建一棵推导树，且此构建完全类似。最终的推导树见于图 3.2。

总结一下，构建推导树的基本思想是应用以下递归策略。

- 1. 找到一个语法结构与待求转换（其边界条件为真）相匹配的转换规则。
- 2. 为规则的所有前提构建推导树（若存在此类前提）。若不存在前提（即我们正在考察一个公理），则终止此分支。
- 3. 若多个转换规则均可与该转换匹配，则对所有此类规则尝试递归过程，直至某一规则成功。

请注意，规则具有结构性变得非常重要。特别是，我们希望规则是 *组合性* 的。若规则的前提仅使用结论中所发现语法结构的直接组成部分，则该规则是组合性的。

## 示例 3.5 规则

```
\frac{a_2 \vdash a_1 \to v}{a_1 * a_2 \to v}
```

不具备组合性，如果我们尝试应用它，它将毫无用处。

## 片刻思考 3.6 上述规则为何无用？

## 问题 3.7 考虑 Aexp 的大步语义。是否存在转换 (4+3)*8 -> v？若存在，请通过递归构建推导树并以此方式确定 v。

## 问题 3.8 是否存在转换 (3+12)*(4*(5*8)) -> v？若存在，请通过递归构建推导树并以此方式确定 v。

## 片刻思考 3.9 我们不希望存在 7 -> 7 这样的转换。我们做了什么来确保此类转换被排除？

### 3.4.2 Aexp 的小步语义

定义算术表达式结构化操作语义还有另一种方法。在此方法中，转换代表计算的单个步骤。因此，所得语义称为小步语义。

转换现在形式为 a => v 或 a => a'，其中 a => a' 应理解为“在一步中，a 求值为中间结果 a'”。a' 此处称为中间配置，而 v 再次表示终端配置。

如果我们允许值直接出现在中间结果中，表述会变得更容易一些。我们通过扩展 Aexp 的形成规则来实现这一点，使得值成为 Aexp 的元素：

```
a ::= n | a_1 + a_2 | a_1 * a_2 | a_1 - a_2 | (a_1) | v.
```

我们的小步语义定义了转换系统，其中 Gamma = Aexp U Z，=> 由表 3.3 中的规则定义，且 T = Z。

与大步语义的区别可以通过一个示例来说明。例如，我们现在有转换

```
(3+12)*(4*(5*8)) => (3+12)*(4*(5*8)) (3.2)
```

| 规则 | 定义 |
| :--- | :--- |
| [PLUS-1SSS] | a1 => a1' / a1 + a2 => a1' + a2 |
| [PLUS-2SSS] | a2 => a2' / a1 + a2 => a1 + a2' |
| [PLUS-3SSS] | v1 + v2 => v where v = v1 + v2 |
| [MULT-1SSS] | a1 => a1' / a1 * a2 => a1' * a2 |
| [MULT-2SSS] | a2 => a2' / a1 * a2 => a1 * a2' |
| [MULT-3SSS] | v1 * v2 => v where v = v1 . v2 |
| [SUB-1SSS] | a1 => a1' / a1 - a2 => a1' - a2 |
| [SUB-2SSS] | a2 => a2' / a1 - a2 => a1 - a2' |
| [SUB-3SSS] | v1 - v2 => v where v = v1 - v2 |
| [PARENT-1SSS] | a1 => a1' / (a1) => (a1') |
| [PARENT-2SSS] | (v) => v |
| [NUMSSS] | n => v if N[n] = v |

表 3.3 Aexp 的小步转换规则

以及以下转换

(3+12) * (4 * (5 * 8)) => (3+12) * (4 * (5 * 8))   (3.3)

以及转换

(3+12) * (4 * (5 * 8)) => (15) * (4 * (5 * 8)).   (3.4)

**问题 3.10** 为转换 (3.2)、(3.3) 和 (3.4) 构建推导树。

总而言之，这给出了 *转换序列*

(3+12) * (4 * (5 * 8)) => (3+12) * (4 * (5 * 8))
=> (3+12) * (4 * (5 * 8))
=> (15) * (4 * (5 * 8))。

如果对所有中间配置不感兴趣，人们可以写成

```
(3+12)*(4*(5*8)) =>^3 (15)*(4*(5*8))
```

其中 =>^3 应读作“在 3 步内求值为”。我们现在通过对 k 进行归纳来定义关系 \(\Rightarrow^k\) 以使其精确。

若 k = 0，则没什么可发生的，所以 \(\gamma \Rightarrow^0 \gamma\)。若 k = n + 1，\(\gamma \Rightarrow^{(n+1)} \gamma'\) 意味着我们在一步内到达新配置 \(\gamma''\)，并从此处在 n 个转换步骤内到达 \(\gamma'\)。这导出以下正式定义。

**定义 3.11** 设 (Gamma, =>, T) 为转换系统。k 步转换闭包 =>^k 通过归纳定义如下

```
gamma =>^0 gamma for all gamma
gamma =>^(k+1) gamma' if for some gamma'' : gamma => gamma'' and gamma'' =>^k gamma'.
```

我们写 gamma =>* gamma' 表示存在某个 k 使得 gamma =>^k gamma'。

**问题 3.12** 找到一个 v 使得 (2+3)*(4+9) =>* v。请记住为各个转换构建推导树。

## 3.5 证明性质

由于我们的方法具有结构性，我们可以使用基于数学归纳法的证明技巧来证明结构化操作语义的性质。

### 3.5.1 确定性

我们希望表 3.2 中的大步语义是确定性的，即，

```
if a -> v1 and a -> v2 then v1 = v2, (3.5)
```

因为这样我们就知道算术表达式的求值总是会产生唯一值。

要证明这一点，我们必须表明主张 (3.5) 对所有转换成立。由于转换存在当且仅当它是某棵推导树的根，因此若我们能证明性质 (3.5) 对所有推导树的根成立，则可证明我们的主张。由于推导树是使用转换规则构建的，这进而等同于证明该性质对所有公理成立，并由所有其他转换规则保持。

这实际上只是对自然数 h 的普通数学归纳，其中 h 是转换的推导树的高度。基础情形



h = 0 corresponds to the case where a transition is concluded directly from an axiom, and the inductive step corresponds to the case where a transition was concluded by a rule with a premise.

The proof technique hinted at here is therefore called *transition induction*. We shall return to it in Chapter 5.

### 定理 3.13 表 3.2 的大步语义是确定的。

We would also like our small-step semantics of Table 3.3 to be deterministic. That is, we want it to be the case that if a => a1 and a => a2 then a1 = a2. However, this is *not* the case. Consider for example the transitions 2+3 => 2+3 and 2+3 => 2+3.

### 问题 3.14 为 Aexp 提出一个确定的替代小步语义。

On the other hand, we can show that our small-step semantics is 'eventually deterministic' in the sense that the eventual value found by an evaluation is unique:

### 定理 3.15 对于转换系统 (Aexp ∪ Z, =>, Z)，其中 => 由表 3.3 中的规则定义，对于所有 Aexp 中的 a，如果 a =>* v1 且 a =>* v2，则 v1 = v2。

The above theorem tells us that a property holds for *all transition sequences*. One can prove properties of this kind by induction in the length of transition sequences. This is therefore also an application of normal mathematical induction and is another proof technique that we return to later.

## 3.6 布尔表达式的语义

Let us complete the picture by presenting an operational semantics of Bexp. Boolean expressions evaluate to a truth value, that is, either #t or #f.

We consider a big-step semantics given by the transition system (Bexp ∪ {#t, #f}, ->b, {#t, #f}), where ->b is defined by the rules in Table 3.4.

When we evaluate a Boolean expression, we will need to evaluate the arithmetic expressions that may occur in it. Consequently, the semantics of Bexp refers to the semantics of Aexp: many of the rules refer to the evaluation of arithmetic expressions. To be able to tell transition relations apart, we let ->a denote the transition relation for Aexp defined in Table 3.2.

| 规则 | 推理 | 条件 |
| :--- | :--- | :--- |
| [EQUALS-1BSS] | a₁ →ₐ v₁, a₂ →ₐ v₂ <br> a₁ = a₂ →ᵦ tt | 如果 v₁ = v₂ |
| [EQUALS-2BSS] | a₁ →ₐ v₁, a₂ →ₐ v₂ <br> a₁ = a₂ →ᵦ ff | 如果 v₁ ≠ v₂ |
| [GREATERTHAN-1BSS] | a₁ →ₐ v₁, a₂ →ₐ v₂ <br> a₁ < a₂ →ᵦ tt | 如果 v₁ < v₂ |
| [GREATERTHAN-2BSS] | a₁ →ₐ v₁, a₂ →ₐ v₂ <br> a₁ < a₂ →ᵦ ff | 如果 v₁ ≮ v₂ |
| [NOT-1BSS] | b →ᵦ tt <br> ¬b →ᵦ ff | |
| [NOT-2BSS] | b →ᵦ ff <br> ¬b →ᵦ tt | |
| [PARENTH-BBSS] | b₁ →ᵦ v <br> (b₁) →ᵦ v | |
| [AND-1BSS] | b₁ →ᵦ tt, b₂ →ᵦ tt <br> b₁ ∧ b₂ →ᵦ tt | |
| [AND-2BSS] | b₁ →ᵦ ff <br> b₁ ∧ b₂ →ᵦ ff | i ∈ {1, 2} |

表 3.4 Bexp 的大步转换规则

The rules reflect our intuitive understanding. For instance, rules [NOT-1BSS] and [NOT-2BSS] tell us that if b evaluates to tt, then ¬b must evaluate to ff - and conversely. The rules [AND-1BSS] and [AND-2BSS] tell us that b1 ∧ b2 evaluates to tt exactly when both b1 and b2 evaluate to tt.

### 问题 3.16 提出 Bexp 的小步语义。

## 3.7 操作语义的要素

In this chapter we have seen the first examples of structural operational semantics. They include a big-step semantics and a small-step semantics for arithmetic expressions.

An operational semantics describes computations in the form of a transition system. The transition relation → is normally defined by a set of transition rules. A transition \(\gamma \Rightarrow \gamma'\) exists exactly when it is possible to find it from the transition rules by constructing a derivation tree.

The difference between a big-step semantics and a small-step semantics lies in the amount of information contained in a single transition. In a big-step semantics a single transition describes the entire computation leading from start configuration \(\gamma\) to terminal configuration \(\gamma'\). In a small-step semantics, we capture the computation leading from start configuration \(\gamma\) to terminal configuration \(\gamma'\) by a *transition sequence*.

In both cases, we prove the existence of a single transition by constructing a derivation tree.

Figure 3.3 shows the difference.

![](img/2628ca4176a9a3de8ffeaec24d9f2b8a_59_0.png)

图 3.3 小步转换序列各步骤的推导树与大步转换的推导树之间的比较

In the chapter that follows, we shall see an operational semantics of statements in **Bims** – or rather, there will be both a big-step and a small-step semantics, and as it turns out, they are equivalent in a very precise sense.

To summarize, a structural operational semantics consists of the following.

- 语言抽象语法的定义，包括
  - 语言中使用的语法范畴列表
  - 对于每个语法范畴，一组形成规则。
- 附加集合和辅助函数的定义（如需要）。
- 所有转换系统的定义。对于每个转换系统 $(\Gamma, \rightarrow, T)$，必须有
  - 配置集合 $\Gamma$ 和终端配置集合 $T$ 的定义
  - 定义转换关系 $\rightarrow$ 的语法导向转换规则集合

Appendix A contains a complete definition of the language **Bip**, which is an extension of **Bims** with blocks and procedures.

In the rest of the book, beginning with the treatment of extensions of **Bims** in Chapter 5, we often extend the syntax of **Bims** in a very simple way that does not influence the constructs known already. In these cases we often describe only the new features.

# 基本命令语句

In this chapter we present a big-step semantics and a small-step semantics of statements in Bims. In the big-step semantics, a transition represents the execution of an entire statement, while in the small-step semantics a transition will represent a single execution step.

Statements may modify the values of program variables, and for this reason we introduce a simple model of program states.

After the presentation of the two operational semantics we explore their properties. In particular, we formulate two results which together show that the semantics agree in the expected way – namely that the state change represented by a big-step transition corresponds to the state change of a corresponding transition sequence in the small-step semantics. The proof techniques that we shall use to prove this correspondence result are forms of mathematical induction.

## 4.1 程序状态

In our abstract syntax of Bims the formation rules for Aexp tell us that arithmetic expressions may contain variables:

```
a ::= n | x | a1 * a2 | a1 / a2 | a1 - a2 | (a1)
```

and the formation rules for Stm tell us that statements may modify variables:

```
S ::= x := a | skip | S1 ; S2 | if b then S1 else S2 | while b do S
```

Consequently, we need to be able to describe how variables are bound to values. We do this by introducing the notion of a state which records the values of the variables that occur.

### 定义 4.1（状态）状态是一个偏函数$^1$ s : Var $\to$ Z。

In other words, a state tells us the values of variables, so if sx = v this means that variable x has value v. (Recall that sx is the application of function s to the argument x.)

In Chapter 6 we shall introduce a more advanced notion of program state that will allow us to describe concepts such as references and procedures. For now, we view variables as bound directly to their values.

A moment's thought 4.2 Why should we think of states as partial and not total functions?

### 定义 4.3 状态集合称为 States，定义为

```
States = Var $\to$ Z.
```

We often represent a state by listing its contents. Consider for instance the state $s \in \mathbf{States}$ given by sx = 2, sy = 5 and sz = 9. This state can be represented by the list

```
$[x \mapsto 2, y \mapsto 5, z \mapsto 9]$.
```

### 定义 4.4（状态更新）设 s 为一个状态。更新后的状态 $s[x \mapsto v]$（“s 其中 x 现在绑定到 v”）是状态 $s'$，给出如下

```
$s'[y] = \begin{cases} sy & \text{if } y \neq x \\ v & \text{if } y = x. \end{cases}$ (4.1)
```

We are going return to this update notation in other, similar settings in the chapters that follow.

### 4.1.1 Aexp 的新大步操作语义

Now that we have introduced a notion of state we can present a big-step semantics of all of Aexp. This semantics is given by the transition system (Aexp $\cup \mathbb{Z}, \to_a, \mathbb{Z}$). Here transitions are of the form

```
$s \vdash a \to_a v$
```

and should be read as 'in state s the expression a evaluates to the value v'. Table 4.1 contains the new transition rules defining $\to_a$. The key axiom is [VARass], since this is where we look up the value of a variable, and for this we need the state.





| 规则 | 推理 |
|---|---|
| [PLUS_BSS] | \(\frac{s \vdash a_1 \rightarrow_a v_1 \quad s \vdash a_2 \rightarrow_a v_2}{s \vdash a_1 + a_2 \rightarrow_a v}\) where \(v = v_1 + v_2\) |
| [MINUS_BSS] | \(\frac{s \vdash a_1 \rightarrow_a v_1 \quad s \vdash a_2 \rightarrow_a v_2}{s \vdash a_1 - a_2 \rightarrow_a v}\) where \(v = v_1 - v_2\) |
| [MULT_BSS] | \(\frac{s \vdash a_1 \rightarrow_a v_1 \quad s \vdash a_2 \rightarrow_a v_2}{s \vdash a_1 * a_2 \rightarrow_a v}\) where \(v = v_1 \cdot v_2\) |
| [PARENT_BSS] | \(\frac{s \vdash a_1 \rightarrow_a v_1}{s \vdash (a_1) \rightarrow_a v_1}\) |
| [NUM_BSS] | \(s \vdash n \rightarrow_a v\) if \(\mathcal{N}[n] = v\) |
| [VAR_BSS] | \(s \vdash x \rightarrow_a v\) if \(sx = v\) |

表 4.1 Aexp 的大步骤过渡规则

### 4.1.2 Bexp 的新大步骤运行语义

同样，我们现在可以给出所有 Bexp 的大步骤语义，即包含变量的布尔表达式。

这里我们定义过渡系统 \((\text{Bexp} \cup \{\text{tt}, \text{ff}\}, \rightarrow_b, \{\text{tt}, \text{ff}\})\)，其中过渡形式为 \(s \vdash b \rightarrow_b v\)，其中 \(v\) 是 \(\text{tt}\) 或 \(\text{ff}\)。过渡关系 \(\rightarrow_b\) 由表 4.2 中的规则定义。

## 4.2 语句的大步语义

我们现在可以展示 Bims 中语句的大步骤语义。

### 4.2.1 Stm 的过渡系统

由于语句现在可以改变变量的值，过渡必须表示潜在的状态变化。因此，大步骤语义的过渡形式为

\(\langle S, s \rangle \rightarrow s'\)

并应按如下解释：如果在状态 \(s\) 中执行语句 \(S\)，我们得到最终状态 \(s'\)。因此，配置要么是初始配置 \((S, s)\)，其中 \(S \in \text{Stm}\)，\(s \in \text{States}\)，要么是终端配置 \(s\)，其中 \(s \in \text{States}\)。

| 规则 | 推理 | 条件 |
| :--- | :--- | :--- |
| [EQUAL-1-BSS] | \(\frac{s \vdash a_1 \to_a v_1 \quad s \vdash a_2 \to_a v_2}{s \vdash a_1 = a_2 \to_b \text{tt}}\) | if \(v_1 = v_2\) |
| [EQUAL-2-BSS] | \(\frac{s \vdash a_1 \to_a v_1 \quad s \vdash a_2 \to_a v_2}{s \vdash a_1 = a_2 \to_b \text{ff}}\) | if \(v_1 \neq v_2\) |
| [GREATERTHAN-1-BSS] | \(\frac{s \vdash a_1 \to_a v_1 \quad s \vdash a_2 \to_a v_2}{s \vdash a_1 < a_2 \to_b \text{tt}}\) | if \(v_1 < v_2\) |
| [GREATERTHAN-2-BSS] | \(\frac{s \vdash a_1 \to_a v_1 \quad s \vdash a_2 \to_a v_2}{s \vdash a_1 < a_2 \to_b \text{ff}}\) | if \(v_1 \nless v_2\) |
| [NOT-1-BSS] | \(\frac{s \vdash b \to_b \text{tt}}{s \vdash \neg b \to_b \text{ff}}\) | |
| [NOT-2-BSS] | \(\frac{s \vdash b \to_b \text{ff}}{s \vdash \neg b \to_b \text{tt}}\) | |
| [PARENT-BSS] | \(\frac{s \vdash b_1 \to_b v}{s \vdash (b_1) \to_b v}\) | |
| [AND-1-BSS] | \(\frac{s \vdash b_1 \to_b \text{tt} \quad s \vdash b_2 \to_b v_2}{s \vdash b_1 \wedge b_2 \to_b v_2}\) | |
| [AND-2-BSS] | \(\frac{s \vdash b_1 \to_b \text{ff}}{s \vdash b_1 \wedge b_2 \to_b \text{ff}}\) | \(i \in \{1, 2\}\) |

表 4.2 Bexp 的大步骤过渡规则

总结，我们的过渡系统是 \((\Gamma, \rightarrow, T)\)，其中

\(\Gamma = \text{(Stm} \times \text{States)} \cup \text{States},\)
\(T = \text{States}\)

且 \(\rightarrow\) 由表 4.3 中的规则定义。

现在是时候对每个过渡规则进行非正式解释了。

公理 [ASSBss] 告诉我们，在起始状态 \(s\) 中，赋值语句 \(x := a\) 将产生一个新的、修改后的状态 \(s[x \to v]\)，其中 \(v\) 是在状态 \(s\) 中对 \(a\) 求值的结果。

[SKIPBss] 也是一个公理。这个公理告诉我们，skip 语句不能修改状态。

严格来说，规则 [ASSBss] 是逻辑学家所说的公理模式，即同一形式的公理实例集合。对于 [ASSBss] 它

| 规则 | 过渡规则 |
| :--- | :--- |
| [ASSBSS] | \(\langle x := a, s \rangle \to s[x \mapsto v]\) where \(s \vdash a \to_a v\) |
| [SKIPBSS] | \(\langle \text{skip}, s \rangle \to s\) |
| [COMPBSS] | \(\frac{\langle S_1, s \rangle \to s'' \quad \langle S_2, s'' \rangle \to s'}{\langle S_1; S_2, s \rangle \to s'}\) |
| [IF-TRUEBSS] | \(\frac{\langle S_1, s \rangle \to s'}{\langle \text{if } b \text{ then } S_1 \text{ else } S_2, s \rangle \to s'}\) if \(s \vdash b \to_b \text{tt}\) |
| [IF-FALSEBSS] | \(\frac{\langle S_2, s \rangle \to s'}{\langle \text{if } b \text{ then } S_1 \text{ else } S_2, s \rangle \to s'}\) if \(s \vdash b \to_b \text{ff}\) |
| [WHILE-TRUEBSS] | \(\frac{\langle S, s \rangle \to s'' \quad \langle \text{while } b \text{ do } S, s'' \rangle \to s'}{\langle \text{while } b \text{ do } S, s \rangle \to s'}\) if \(s \vdash b \to_b \text{tt}\) |
| [WHILE-FALSEBSS] | \(\langle \text{while } b \text{ do } S, s \rangle \to s\) if \(s \vdash b \to_b \text{ff}\) |

表 4.3 Stm 的大步骤过渡规则

描述对于每个赋值语句都会发生某个状态变化。例如，我们从 [ASSBSS] 得到 \(\langle x := 7, s \rangle \to s[x \to 7]\)。事实上，我们将考虑的所有公理和过渡规则在此意义上都是模式。

规则 [COMPBSS] 描述了在起始状态 \(s\) 中执行 \(S_1\) 和 \(S_2\) 的顺序组合的效果。首先，我们在起始状态 \(s\) 中执行 \(S_1\)。这产生一个新状态 \(s''\)，它是控制权传递给语句 \(S_2\) 时的起始状态。在状态 \(s''\) 中执行 \(S_2\) 的结果给出了状态 \(s'\)，它是整个复合语句的结果。

规则 [IF-FALSEBSS] 表达如下：在状态 \(s\) 中，我们必须对布尔条件 \(b\) 求值。如果 \(b\) 求值为 \(\text{ff}\)，则执行 \(\text{if } b \text{ then } S_1 \text{ else } S_2\) 的效果就是在状态 \(s\) 中执行 \(S_2\) 的效果。同样，规则 [IF-TRUEBSS] 表示我们必须在状态 \(s\) 中对布尔条件 \(b\) 求值，并且执行该语句的效果就是在起始状态 \(s\) 中执行 \(S_1\) 的效果。

同样，有两条规则描述 \(\text{while}\) 语句的效果。规则 [WHILE-FALSEBSS] 表示，如果条件 \(b\) 在状态 \(s\) 中求值为 \(\text{ff}\)，则 \(\text{while } b \text{ do } S\) 给出最终状态 \(s\)——我们永远不会进入循环。

表 4.3 中的所有规则都是结构性的，因为它们是语法导向的。此外，我们迄今描述的每条规则在第 35 页的意义上都是组合性的，即前提中的过渡仅使用结论中提到的语法片段的直接组成部分。换句话说，使用此类规则，我们可以通过找到语句直接组成部分所做的状态变化来找到复合语句的状态变化。

然而，规则 (WHILE-TRUEBss) 无法做到组合性。这是因为前提中出现了 **while b do S**。原因在于，我们对 **while** 循环执行的语义描述本质上是 *递归* 的——我们先对条件求值来执行循环。如果 \(b\) 求值为 true，我们执行循环体，然后重新进入循环。

### 4.2.2 关于构建推导树

大步骤过渡规则描述了任意 **Bims** 语句的预期行为，事实上，过渡 \(\langle S, s \rangle \rightarrow s'\) 的推导树包含了在起始状态 \(s\) 中执行语句 \(S\) 的所有信息。

### 一个大示例

我们现在将逐步讲解一个大示例，旨在说明为过渡构建推导树的方法。一如既往，阅读文本时最好准备好铅笔和纸。

我们考虑语句

```
S = i:=6; while i ≠ 0 do (x:= x + i;i:= i-2)
```

并让 \(s\) 为由 \(sx = 5\) 给出的状态。是否存在过渡 \(\langle S, s \rangle \rightarrow s'\)？如果有，\(s'\) 是什么？通过构建推导树，我们可以找到 \(s'\)。在此过程中，我们将发现计算的所有中间状态，正如我们现在将看到的那样。

我们定义过渡关系 \(\rightarrow\) 为从公理出发，由过渡规则可以得出的那些过渡。因此，如果存在过渡 \(\langle S, s \rangle \rightarrow s'\)，这 *按定义* 告诉我们必须存在一棵推导树，其根标记为过渡

```
$\langle \text{i:=6; while i} \neq 0 \text{ do (x:= x + i;i:= i-2)}, s \rangle \rightarrow s'$.
```

我们现在将使用先前概述的自顶向下递归策略来构建这个推导。

由于我们的过渡规则是语法导向的，根过渡必须



已使用规则 [COMP_BSS] 得出结论，因为语句 S 是顺序组合。

```
\frac{\langle i:=6, s \rangle \to s'' \quad \langle \text{while } i \neq 0 \text{ do } (x:=x+i; i:=i-2), s'' \rangle \to s'}{\langle i:=6; \text{while } i \neq 0 \text{ do } (x:=x+i; i:=i-2), s \rangle \to s'}
```

其中 $s''$ 是待寻找的新中间状态。我们如何得出以下转换？

```
\langle i:=6, s \rangle \to s'',
```

```
\langle \text{while } i \neq 0 \text{ do } (x:=x+i; i:=i-2), s'' \rangle \to s'.
```

再次根据定义，必须存在两个推导树，其根由这些转换标记。

根据 Aexp 的大步语义，我们可以看到存在转换 $s \vdash 6 \to_a 6$，因此公理 [ASS_BSS] 因此告诉我们

```
\langle i:=6, s \rangle \to s[i \mapsto 6].
```

所以 $s'' = s[i \mapsto 6]$。我们现在离找到状态 $s'$ 更近了一步。由于我们的转换规则是语法导向的，(4.3) 必须使用 [WHILE-TRUE_BSS] 或 [WHILE-FALSE_BSS] 之一得出结论。因此，这里我们必须检查两个规则的边界条件。根据 Bexp 的大步语义，我们可以看到 $s'' \vdash i \neq 0 \to_b \text{tt}$，因此规则必须是 [WHILE-TRUE_BSS]：

```
\langle x:=x+i; i:=i-2, s'' \rangle \to s^{(3)}
\langle \text{while } i \neq 0 \text{ do } (x:=x+i; i:=i-2), s^{(3)} \rangle \to s'
\langle \text{while } i \neq 0 \text{ do } (x:=x+i; i:=i-2), s'' \rangle \to s'
```

其中 $s^{(3)}$ 是另一个待寻找的中间状态。我们现在将问题归约为寻找以下转换的推导树：

```
\langle x:=x+i; i:=i-2, s'' \rangle \to s^{(3)}
```

和

```
\langle \text{while } i \neq 0 \text{ do } (x:=x+i; i:=i-2), s^{(3)} \rangle \to s'.
```

转换 (4.4) 必须使用 [COMP_BSS] 得出结论：

```
\frac{\langle x:=x+i, s'' \rangle \to s^{(4)} \quad \langle i:=i-2, s^{(4)} \rangle \to s^{(3)}}{\langle x:=x+i; i:=i-2, s'' \rangle \to s^{(3)}}
```

其中 $s^{(4)}$ 是另一个待寻找的中间状态。但是 Aexp 的大步语义允许我们找到第一个赋值语句的右侧——我们得到 $s'' \vdash x + i \to_a 11$（检查这一点确实成立！）。因此，使用公理 [ASS_BSS]，我们得到

```
\langle x := x + i, s'' \rangle \to s''[x \mapsto 11]
```

由此我们现在看到 $s^{(4)} = s''[x \mapsto 11] = s[i \mapsto 6, x \mapsto 11]$。利用我们对 $s^{(4)}$ 的新知识，我们从 [ASS_BSS] 和 Aexp 的大步语义（告诉我们 $s^{(4)} \vdash i - 2 \to_a 4$）得到

```
\langle i := i - 2, s^{(4)} \rangle \to s^{(4)}[i \mapsto 4]
```

因此 $s^{(3)} = s^{(4)}[i \mapsto 4] = s[i \mapsto 4, x \mapsto 11]$。

我们现在来看转换 (4.5)；这个转换必须使用 [WHILE-TRUE_BSS] 或 [WHILE-FALSE_BSS] 得出结论。这里 Bexp 的大步语义告诉我们 $s^{(3)} \vdash i \neq 0 \to_b \text{tt}$，因此我们知道我们必须应用了 [WHILE-TRUE_BSS]。

```
\langle x := x + i; i := i - 2, s^{(3)} \rangle \to s^{(5)}
\langle \text{while } i \neq 0 \text{ do } (x := x + i; i := i - 2), s^{(3)} \rangle \to s'
\langle \text{while } i \neq 0 \text{ do } (x := x + i; i := i - 2), s^{(3)} \rangle \to s'
```

现在我们必须确定以下转换是如何得出的：

```
\langle x := x + i; i := i - 2, s^{(3)} \rangle \to s^{(5)} (4.6)
```

和

```
\langle \text{while } i \neq 0 \text{ do } (x := x + i; i := i - 2), s^{(5)} \rangle \to s', (4.7)
```

得出结论。首先，我们考虑 (4.6)。这个转换必须使用 [COMP_BSS] 得出结论：

```
\frac{\langle x := x + i, s^{(3)} \rangle \to s^{(6)} \quad \langle i := i - 2, s^{(6)} \rangle \to s^{(5)}}{\langle x := x + i; i := i - 2, s^{(3)} \rangle \to s^{(5)}}
```

其中 $s^{(6)}$ 是待寻找的新中间状态。两个前提都必须使用 [ASS_BSS] 和 Aexp 的大步语义得出结论，因此我们首先得到

```
\langle x := x + i, s^{(3)} \rangle \to s^{(3)}[x \mapsto 15],
```

由此我们看到 $s^{(6)} = s^{(3)}[x \mapsto 15]$，接下来发现

```
\langle i := i - 2, s^{(6)} \rangle \to s^{(6)}[i \mapsto 2].
```

我们得到 $s^{(5)} = s^{(6)}[i \mapsto 2] = s^{(3)}[x \mapsto 15, i \mapsto 2] = s[x \mapsto 15, i \mapsto 2]$。这里我们使用了对 $s^{(3)}$ 的知识。

接下来，我们考虑 (4.7)。这个转换必须使用 [WHILE-TRUE_BSS] 或 [WHILE-FALSE_BSS] 得出结论。这里 **Bexp** 的大步语义告诉我们 $s^{(5)} \vdash i \neq 0 \to_b \text{tt}$，因此我们再次面临 [WHILE-TRUE_BSS] 的应用：

```
\frac{\langle x := x + i; i := i - 2, s^{(5)} \rangle \to s^{(7)} \quad \langle \text{while } i \neq 0 \text{ do } (x := x + i; i := i - 2), s^{(7)} \rangle \to s'}{\langle \text{while } i \neq 0 \text{ do } (x := x + i; i := i - 2), s^{(5)} \rangle \to s'}
```

这次我们需要为以下转换寻找推导树：

```
\langle x := x + i; i := i - 2, s^{(5)} \rangle \to s^{(7)} (4.8)
```

和

```
\langle \text{while } i \neq 0 \text{ do } (x := x + i; i := i - 2), s^{(7)} \rangle \to s'. (4.9)
```

与之前一样，我们首先考虑 (4.8)。在这种情况下，我们同样面临一个必须使用 [COMP_BSS] 得出结论的转换。这里我们有

```
\frac{\langle x := x + i, s^{(5)} \rangle \to s^{(8)} \quad \langle i := i - 2, s^{(8)} \rangle \to s^{(7)}}{\langle x := x + i; i := i - 2, s^{(5)} \rangle \to s^{(7)}}
```

其中 $s^{(8)}$ 是一个中间状态。从 [ASS_BSS] 和 **Aexp** 的大步语义（告诉我们 $s^{(5)} \vdash x + i \to_a 17$）我们看到

```
\langle x := x + i, s^{(5)} \rangle \to s^{(5)}[x \mapsto 17]
```

由此，既然我们现在可以得出 $s^{(8)} \vdash i - 2 \to_a 0$，我们看到

```
\langle i := i - 2, s^{(8)} \rangle \to s^{(8)}[i \mapsto 0]
```

因此 $s^{(7)} = s^{(5)}[x \mapsto 17, i \mapsto 0]$。现在考虑转换 (4.9)。由于这里 $s^{(7)} \vdash i \neq 0 \to_b \text{ff}$，转换 (4.9) 必须使用 [WHILE-FALSE_BSS] 得出结论。这使我们得出

```
\langle \text{while } i \neq 0 \text{ do } (x := x + i; i := i - 2), s^{(7)} \rangle \to s^{(7)}.
```

换句话说，$s' = s^{(7)}$，因此 $s' = s^{(5)}[x \mapsto 17, i \mapsto 0] = s[x \mapsto 17, i \mapsto 0]$。这结束了推导树的构建，因此我们有转换

```
\langle S, s \rangle \to s[x \mapsto 17, i \mapsto 0].
```

### 问题 4.5（重要！）
绘制我们刚刚构建的推导树。状态出现在哪里？

刚才给出的例子说明了一些重要点。

首先，请注意，推导树的构建可以使用一个简单的算法完成——我们检查 $S$ 的结构，然后考虑所有结论包含与 $S$ 具有相同结构的语句的规则。规则之间的选择是通过检查边界条件来做出的。为此，我们需要评估每个候选规则的边界条件。

接下来，请注意，在构建 $\langle S, s \rangle \to s'$ 的推导树时，我们最初不知道 $s'$。但是，最终我们会发现 $s'$ 是什么。在某些情况下，如上面的例子所示，我们引入带有 *中间状态* 的转换，然后需要找到它们。这通过为新目标寻找推导树来完成。反过来，这将引入更多中间状态。

推导树的构建很容易实现，因此生成的算法可以被视为一个 *解释器*。

### 问题 4.6（重要！）
设状态 $s$ 由 $sx = 3$ 和 $sy = 4$ 给出。为转换 $\langle S, s \rangle \to s'$ 构建推导树，其中 $S = x := y; y := 3; x := x + 3$，找到 $s'$。不要为可能涉及的任何 **Aexp**-转换 $s \vdash a \to_a v$ 构建推导树。

### 问题 4.7（重要！）
设 $S = i := 1; \mathbf{while} (\neg x = 0) \mathbf{do} (i := 1 * x; x := x-1)$。为转换 $\langle S, s \rangle \to s'$ 构建推导树，其中 $sx = 3$，找到 $s'$。

## 大步语义中的终止

鉴于我们的大步语义，我们现在可以定义程序员使用的两个非正式概念的正式对应物。

我们说，语句 $S$ 从起始状态 $s$ 开始执行终止，如果存在一个状态 $s'$ 使得 $\langle S, s \rangle \to s'$。此外，我们说 $S$ 在 $s$ 上 *永远循环*，如果不存在一个状态 $s'$ 使得 $\langle S, s \rangle \to s'$。

我们说 $S$ *总是终止*，如果 $S$ 对所有 $s \in \mathbf{States}$ 都终止，并且 $S$ *总是永远循环*，如果 $S$ 对所有 $s \in \mathbf{States}$ 都永远循环。

### 问题 4.8（重要！）
设 $S = \mathbf{while} 0=0 \mathbf{do} \mathbf{skip}$。证明 $S$ 总是永远循环。*提示：* 设 $s$ 为任意状态，并通过归纳证明对于所有 $n \ge 0$，$\langle S, s \rangle \to s'$ 没有高度为 $n$ 的推导树。





| 规则 | 定义 |
| :--- | :--- |
| [ASSSSS] | \(\langle x := a, s \rangle \Rightarrow s[x \mapsto v]\) 其中 \(s \vdash a \rightarrow_a v\) |
| [SKIPSSS] | \(\langle \text{skip}, s \rangle \Rightarrow s\) |
| [COMP-1SSS] | \(\frac{\langle S_1, s \rangle \Rightarrow \langle S'_1, s' \rangle}{\langle S_1; S_2, s \rangle \Rightarrow \langle S'_1; S_2, s' \rangle}\) |
| [COMP-2SSS] | \(\frac{\langle S_1, s \rangle \Rightarrow s'}{\langle S_1; S_2, s \rangle \Rightarrow \langle S_2, s' \rangle}\) |
| [IF-TRUESSS] | \(\frac{}{\langle \text{if } b \text{ then } S_1 \text{ else } S_2, s \rangle \Rightarrow \langle S_1, s \rangle}\) 其中 \(s \vdash b \rightarrow_b \text{tt}\) |
| [IF-FALSESSS] | \(\frac{}{\langle \text{if } b \text{ then } S_1 \text{ else } S_2, s \rangle \Rightarrow \langle S_2, s \rangle}\) 其中 \(s \vdash b \rightarrow_b \text{ff}\) |
| [WHILESSS] | \(\langle \text{while } b \text{ do } S, s \rangle \Rightarrow \langle \text{if } b \text{ then } (S; \text{while } b \text{ do } S) \text{ else skip}, s \rangle\) |

表 4.4 Stm 的小步态转换规则

## 4.3 Bims 中语句的小步语义

我们现在将考虑 Bims 的一种非常不同的操作语义，即小步态语义。在这里，一个转换将描述单个执行步骤。

现在有两种转换：\(\langle S, s \rangle \Rightarrow s'\) 和 \(\langle S, s \rangle \Rightarrow \langle S', s' \rangle\)。第一种转换将表示单步终止，而第二种转换表示，通过执行语句 \(S\) 的单个步骤，我们将到达中间配置 \(\langle S', s' \rangle\)，在那里我们仍需执行 \(S'\)，且变量具有状态 \(s'\) 描述的值。

我们定义转换系统 \((\Gamma, \Rightarrow, T)\)，其中

\[
\Gamma = (\text{Stm} \times \text{States}) \cup \text{States}, \qquad T = \text{States}
\]

并且 \(\Rightarrow\) 由表 4.4 的转换规则定义。

小步态语义与大步态语义之间的区别在顺序组成 \(S_1; S_2\) 的转换规则中变得非常明显。[COMP-1SSS] 说明如下：如果执行 \(\langle S_1, s \rangle\) 的第一步的结果是 \(\langle S'_1, s' \rangle\)，那么结果配置是 \(\langle S'_1; S_2, s' \rangle\)。[COMP-2SSS] 描述了当 \(S_1\) 在单步内运行完成时会发生什么——控制权随后在状态 \(s'\) 下转移到 \(S_2\)。

公理 [IF-TRUESSS] 和 [IF-FALSESSS] 表明，执行条件语句的第一步在于测试其布尔条件。

[WHILESSS] 规则描述，我们通过首先将 while 循环展开为条件语句来执行它。循环条件的测试作为新条件语句的第一步发生。

请注意，我们小步态语义中转换的推导树非常低。

### 问题 4.9

找出从 \(\langle S, s \rangle\) 开始的转换序列中的所有转换（如果有的话），其中
`S = if x > 3 then (x := 3*x; y := 4) else skip`
且状态 \(s\) 由 \(s(x) = 4\) 给出。你应该为序列中的每个转换构建一棵推导树。

### 小步语义中的终止

在问题 4.8 中，我们看到语句 while 0=0 do skip 总是无限循环，即在大步态语义中不会产生转换。在我们的小步态语义中，非终止以不同的方式表现出来：对于任何状态 \(s\)，我们的语句都会导致一个无限转换序列。

\(\langle \text{while 0=0 do skip}, s \rangle \Rightarrow^3 \langle \text{while 0=0 do skip}, s \rangle \dots \quad (4.10)\)

### 问题 4.10（重要！）

通过为序列中的每个转换构建推导树，证明我们确实得到了 (4.10) 中假设的转换序列。

因此，在我们的小步态语义中，我们将说 \(S\) 从起始状态 \(s\) 终止，如果存在一个状态 \(s'\) 使得 \(\langle S, s \rangle \Rightarrow^* s'\)。同样，我们说 \(S\) 在 \(s\) 上无限循环，如果存在一个无限转换序列

\(\langle S, s \rangle \Rightarrow \langle S_1, s_1 \rangle \dots\)

并且如果 \(S\) 对于每个起始状态都无限循环，则 \(S\) 总是无限循环。反之，如果 \(S\) 从每个起始状态都终止，则 \(S\) 总是终止。

我们的例子暗示了大步态语义和小步态语义之间的联系，即大步态语义中的非终止与小步态语义中的非终止一致。事实上，在下一节中，我们将展示一个更强的结果，即我们的两种语义是等价的。

## 4.4 两种语义的等价性

在本节中，我们将制定并证明一系列定理，这些定理共同建立了我们 Bims 的大步态语义和小步态语义之间的精确对应关系。

同时，我们的证明将展示两种重要的归纳技术的强大威力。

我们的第一个结果表明，我们 Bims 的小步态语义至少与我们的大步态语义一样强。换句话说，我们的小步态语义可以模拟我们的大步态语义。

### 定理 4.11

设 \(S \in \text{\textit{Stm}}\) 且 \(s \in \text{\textit{States}}\)。如果 \(\langle S, s \rangle \to s'\)，则 \(\langle S, s \rangle \Rightarrow^* s'\)。

在证明此定理之前，我们需要关于我们小步态语义的以下引理。

### 引理 4.12

设 \(S_1, S_2 \in \text{\textit{Stm}}\) 且 \(s \in \text{\textit{States}}\)。如果 \(\langle S_1, s \rangle \Rightarrow^* s'\)，则 \(\langle S_1; S_2, s \rangle \Rightarrow^* \langle S_2, s' \rangle\)。

_证明_ 如果 \(\langle S_1, s \rangle \Rightarrow^* s'\)，我们知道存在一个 \(k\) 使得 \(\langle S_1, s \rangle \Rightarrow^k s'\)。因此，我们表明对于所有 \(k \in \mathbb{N}\)，如果 \(\langle S_1, s \rangle \Rightarrow^k s'\)，则 \(\langle S_1; S_2, s \rangle \Rightarrow^k \langle S_2, s' \rangle\)。证明通过对 \(k\) 进行归纳进行。这种证明策略称为 _转换序列长度上的归纳_。

\(k=0\)：由于不存在长度为 0 的转换序列，我们的引理空洞地成立。

**假设对** \(k\) **成立，证明对** \(k+1\)：我们现在考虑一个任意的转换序列 \(\langle S_1, s \rangle \Rightarrow^{k+1} s'\)，并必须表明我们随后有 \(\langle S_1; S_2, s \rangle \Rightarrow^{k+1} \langle S_2, s' \rangle\)。我们的转换序列 \(\langle S_1, s \rangle \Rightarrow^{k+1} s'\) 可以写成 \(\langle S_1, s \rangle \Rightarrow \langle S'_1, s'' \rangle \Rightarrow^k s'\)，其中 \(S'_1\) 为某个语句，\(s''\) 为某个状态。根据我们的归纳假设，我们有 \(\langle S'_1; S_2, s'' \rangle \Rightarrow^k \langle S_2, s'' \rangle\)。通过应用前提为 \(\langle S_1, s \rangle \Rightarrow \langle S'_1, s'' \rangle\) 的 [COMP-1SSS]，我们得到 \(\langle S_1; S_2, s \rangle \Rightarrow \langle S_1; S_2, s'' \rangle\)。因此，我们得到转换序列

\(\langle S_1; S_2, s \rangle \Rightarrow \langle S'_1; S_2, s'' \rangle \Rightarrow^k \langle S_2, s' \rangle\)

其长度为 \(k+1\)，正如所要求的。

我们现在可以证明我们的定理了。

_定理 4.11 的证明_ 我们必须表明定理的主张在我们的大步态语义中 _对所有转换_ 都成立。由于转换存在当且仅当它有推导树，我们必须证明我们的主张对所有推导树的根都成立。这等同于表明主张对所有简单推导树都成立，即那些直接从公理构建的推导树，并且在每次应用转换规则时都被保留。这就是称为转换归纳的证明原则；它实际上等同于对 \(k\) 进行归纳，其中 \(k\) 是我们推导树的高度。

证明现在通过考虑每个转换规则来进行。

- **[ASSbss]** 假设 \(\langle S, s \rangle \to s'\) 直接从公理 [ASSbss] 得出。那么我们必须有 \(S\) 是 \(x := a\)，对于某个值 \(v\)，\(s \vdash a \rightarrow_a v\)，并且 \(\langle S, s \rangle \to s[x \mapsto v]\)。但小步态规则 [ASSSSS] 告诉我们 \(\langle S, s \rangle \to s[x \mapsto v]\)。

- **[SKIPbss]** 假设 \(\langle S, s \rangle \to s'\) 直接从公理 [SKIPbss] 得出。那么我们必须有 \(S\) 是 skip 并且 \(\langle S, s \rangle \to s\)。从规则 [SKIPSSS] 我们现在看到 \(\langle S, s \rangle \Rightarrow s\)。

- **[COMPbss]** 假设 \(\langle S_1; S_2, s \rangle \to s''\) 是使用规则得出的
  \[
  \frac{\langle S_1, s \rangle \to s' \quad \langle S_2, s' \rangle \to s''}{\langle S_1; S_2, s \rangle \to s''}.
  \]

  根据我们的归纳假设，定理的主张对规则的前提成立。即，

  \[
  \langle S_1, s \rangle \Rightarrow^* s' \text{ 且 } \langle S_2, s' \rangle \Rightarrow^* s''.
  \]

  通过应用引理 4.12，我们得到

  \[
  \langle S_1; S_2, s \rangle \Rightarrow^* \langle S_2, s' \rangle
  \]

  因此，我们有 \(\langle S_1; S_2, s \rangle \Rightarrow^* s'\)。

- **[IF-FALSEbss]** 假设 \(\langle \text{if } b \text{ then } S_1 \text{ else } S_2, s \rangle \to s'\) 是使用规则得出的
  \[
  \frac{\langle S_1, s \rangle \to s'}{\langle \text{if } b \text{ then } S_1 \text{ else } S_2, s \rangle \to s'}
  \]
  其中 \(s \vdash b \rightarrow_b \text{ff}\)。规则 [IF-FALSESSS] 告诉我们
  \[
  \langle \text{if } b \text{ then } S_1 \text{ else } S_2, s \rangle \Rightarrow \langle S_2, s \rangle.
  \]
  根据我们的归纳假设，主张对规则的前提成立，因此我们必须有 \(\langle S_2, s \rangle \Rightarrow^* s'\)，并且我们现在得到转换序列 \(\langle \text{if } b \text{ then } S_1 \text{ else } S_2, s \rangle \Rightarrow^* s'\)。

- **[IF-TRUEbss]** 与前一种情况类似。





**[当-真_bss]** 假设 ⟨while b do S, s⟩ → s' 是使用以下规则得出的

\(\frac{\langle S, s \rangle \to s'' \quad \langle \text{while } b \text{ do } S, s'' \rangle \to s'}{\langle \text{while } b \text{ do } S, s \rangle \to s'}\)

其中 s \vdash b \to \mathit{tt}. 凭借我们的归纳假设，定理的主张对规则的前提成立，因此我们得到

⟨S, s⟩ ⇒* s'' 且 ⟨while b do S, s''⟩ ⇒* s'

并且我们再次可以应用引理 4.12，这次得到

⟨S; while b do S, s⟩ ⇒* s'

但因为 s \vdash b \to \mathit{tt} 我们可以使用规则 [IF-TRUE_SSS] 和 [WHILE_SSS] 将其扩展为过渡序列

⟨while b do S, s⟩ ⇒* ⟨if b then (S; while b do S) else skip, s⟩
⇒ ⟨S; while b do S, s⟩
⇒* s'.

**[当-假_bss]** 假设 ⟨while b do S, s⟩ → s 是因为 s \vdash b → ff 而得出的。但然后从 [WHILE_SSS] 和 [IF-FALSE_SSS] 我们得到过渡序列

⟨while b do S, s⟩ ⇒* ⟨if b then (S; while b do S) else skip, s⟩
⇒ ⟨skip, s⟩
⇒ s.

我们的第二个结果告诉我们，Bims 的大步语义能够描述我们小步语义中所有终止的过渡序列。

**定理 4.13** 设 S ∈ Stm 且 s ∈ States。如果 ⟨S, s⟩ ⇒* s' 则 ⟨S, s⟩ → s'.

我们再次需要一个引理。

**引理 4.14** 对所有 S1, S2 ∈ Stm, s ∈ States, s'' ∈ States，如果 ⟨S1; S2, s⟩ ⇒^k s''，则存在 s' ∈ States 和 k1, k2，使得 ⟨S1, s⟩ ⇒^{k1} s' 且 ⟨S2, s'⟩ ⇒^{k2} s''，其中 k = k1 + k2。

**稍作思考 4.15** 思考上述引理中的陈述。从编程直觉的角度来看，它告诉我们什么？

**引理 4.14 的证明** 对过渡序列 $\langle S_1; S_2, s \rangle \Rightarrow^k s'$ 的长度进行归纳，即对 $k$ 进行归纳。

$k=0$: 不存在长度为 0 的过渡序列，因此在这种情况下引理的主张空洞地成立。

**假设对 n 成立，证明对 n + 1 成立：** 我们现在考虑 $\langle S_1; S_2, s \rangle \Rightarrow^{n+1} s'$。那么存在一个配置 $\gamma$，使得 $\langle S_1; S_2, s \rangle \Rightarrow \gamma \Rightarrow^n s'$。过渡 $\langle S_1; S_2, s \rangle \Rightarrow \gamma$ 必须是使用 [COMP-1sss] 或 [COMP-2sss] 得出的，也就是说，它可以是形式 $\langle S_1; S_2, s \rangle \Rightarrow \langle S_1'; S_2, s'''\rangle$，其中 $\gamma = \langle S_1'; S_2, s'''\rangle$，或者它可以是形式 $\langle S_1; S_2, s \rangle \Rightarrow \langle S_2, s'''\rangle$ 与 $\gamma = \langle S_2, s'''\rangle$。

在第一种情况下，我们将使用规则 [COMP-1sss]:

```
\frac{\langle S_1, s \rangle \Rightarrow \langle S_1', s'''\rangle}{\langle S_1; S_2, s \rangle \Rightarrow \langle S_1'; S_2, s'''\rangle}
```

在这种情况下，我们有 $\langle S_1; S_2, s \rangle \Rightarrow \langle S_1; S_2, s'''\rangle \Rightarrow^n s'$。归纳假设现在告诉我们，存在 $k_{11}, k_{21}$ 和一个状态 $s'$，使得 $n = k_{11} + k_{21}$ 且 $\langle S_1', s'''\rangle \Rightarrow^{k_{11}} s'$ 以及 $\langle S_2, s'\rangle \Rightarrow^{k_{21}} s'$。但由于 $\langle S_1, s \rangle \Rightarrow \langle S_1', s'''\rangle$，我们得到 $\langle S_1, s \rangle \Rightarrow^{k_{11}+1} s'$。现在我们可以选择 $s' = s'$ 和 $k_1 = k_{11} + 1, k_2 = k_{21}$。

对于另一种情况，我们使用了规则 [COMP-2sss]:

```
\frac{\langle S_1, s \rangle \Rightarrow s'''}{\langle S_1; S_2, s \rangle \Rightarrow \langle S_2, s'''\rangle}
```

但这意味着 $\langle S_2, s'''\rangle \Rightarrow^n s''$，在这里我们可以选择 $s' = s''$ 和 $k_1 = 1, k_2 = n$。

**定理 4.13 的证明** 我们再次处理的是“对于所有有限过渡序列，情况是……”这类主张，因此我们必须证明对于所有自然数 $k$，$(S, s) \Rightarrow^k s'$ 蕴含 $(S, s) \Rightarrow s'$。换句话说，我们再次使用对过渡序列长度的归纳。这次我们将使用强归纳原理：我们假设我们的主张对所有 $k' \le k$ 成立，并证明对 $k + 1$ 的主张。

$k=0$: 不存在长度为 0 的过渡序列，因此在这种情况下引理的主张空洞地成立。

**假设对 $k' \le k$ 成立，证明对 $k + 1$ 成立：** 我们现在考虑一个长度为 $k + 1$ 的过渡序列

```
$\langle S, s \rangle \Rightarrow^{k+1} s', \quad (4.11)$
```

它实际上是形式 \(\langle S, s \rangle \Rightarrow \langle S', s'' \rangle \Rightarrow^k s'\)。证明的其余部分取决于过渡 \(\langle S, s \rangle \Rightarrow \langle S', s'' \rangle\) 的精确性质，特别是用于得出这个初始过渡的过渡规则。

我们这里只展示两种情况。

第一种情况是 \(\langle S, s \rangle \Rightarrow \langle S', s'' \rangle\) 可能是使用 [COMP-2sss] 得出的。但那么我们有 \(S = S_1; S_2\) 和 \(S' = S_2$。通过将引理 4.14 应用于过渡序列 (4.11)，我们得出结论：存在自然数 \(k_1, k_2\) 和一个状态 \(s'''\)，使得 \(k + 1 = k_1 + k_2\) 且

\(\langle S_1, s \rangle \Rightarrow^{k_1} s''' \text{ 且 } \langle S_2, s''' \rangle \Rightarrow^{k_2} s'\).

我们现在可以应用归纳假设，它给出

\(\langle S_1, s \rangle \rightarrow s''' \text{ 且 } \langle S_2, s''' \rangle \rightarrow s'$.

现在剩下的就是使用 [COMPBSS]。

我们考虑的第二种情况是 \(\langle S, s \rangle \Rightarrow \langle S', s'' \rangle\) 是使用规则 [WHILEsss] 得出的。过渡序列 (4.11) 如下所示：

\(\langle \text{while } b \text{ do } S, s \rangle \Rightarrow \langle \text{if } b \text{ then } (S; \text{ while } b \text{ do } S) \text{ else skip}, s \rangle\)
\(\Rightarrow^k s''$.

我们现在可以对过渡序列的最后部分应用归纳假设，因为它的长度是 \(k$。这里我们得到

\(\langle \text{if } b \text{ then } (S; \text{ while } b \text{ do } S) \text{ else skip}, s \rangle \rightarrow s''$.

进一步的分析取决于 \(b$ 的值。首先考虑 \(s \vdash b \rightarrow_\mathbb{B} \text{ff}$ 的情况。在小步语义中，[IF-FALSEsss] 说

\(\langle \text{if } b \text{ then } (S; \text{ while } b \text{ do } S) \text{ else skip}, s \rangle \Rightarrow \langle \text{skip}, s \rangle\).

在大步语义中，我们从 [IF-FALSEBSS] 得到

\((\text{skip}, s) \rightarrow s''$

\(\frac{(\text{skip}, s) \rightarrow s''}{\langle \text{if } b \text{ then } (S; \text{ while } b \text{ do } S) \text{ else skip}, s \rangle \rightarrow s''}$

并且 (SKIPBSS) 现在告诉我们实际上 \(s'' = s$。所以这里我们有，如果 \(\langle \text{while } b \text{ do } S, s \rangle \Rightarrow s''$ 则 \(\langle \text{while } b \text{ do } S, s \rangle \rightarrow s'$.

接下来，考虑 \(s \vdash b \to \text{tt}$ 的情况。在小步语义中，我们从 [IF-TRUE_BSS] 得到

```
⟨if b then (S; while b do S) else skip, s⟩
⇒ ⟨(S; while b do S), s⟩
```

和过渡序列

```
⟨(S; while b do S), s⟩ ⇒^(k-1) s''
```

凭借我们的归纳假设，我们现在知道存在一个大步过渡

```
⟨(S; while b do S), s⟩ → s''
```

这个过渡的推导树必须是使用 [COMP_BSS] 得出的，所以我们有

```
⟨S, s⟩ → s''' and ⟨while b do S, s'''⟩ → s''
```

并且由于我们假设 \(s \vdash b \to \text{tt}$，规则 [WHILE-TRUE_BSS] 告诉我们

```
⟨while b do S, s⟩ → s''
```

正如所期望的那样。

## 4.5 两个重要的证明技巧

在本章中，我们遇到了两个常用于结构化操作语义的重要证明技巧。它们如下。

**过渡归纳** 如果我们想要证明形式为“对所有过渡 P 成立”的主张，其中 P 是某个属性，我们就使用这种技巧。我们的步骤如下。

- 对每个公理，证明 P 成立。
- 对每个过渡规则，证明该规则保持 P，也就是说，如果我们假设 P 对规则中的所有前提成立，那么 P 也将对其结论成立。

如前所述，这实际上是对 k 进行归纳，其中 k 是我们推导树的高度。





## 基于转换序列长度的归纳

我们对小步语义使用这种技术，如果我们想要证明形式为“对于所有转换序列，$P$ 都成立”的主张。这也是一种通常意义上的归纳，即我们通过对 $k$ 进行归纳，来证明“对于所有 $k$，对于每个长度为 $k$ 的转换序列，$P$ 都成立”这一主张。

**问题 4.16** 证明定理 4.13 的其余情况。

**片刻思考 4.17** 为什么基于转换序列长度的归纳对于大步语义的性质来说不是一种非常有用的证明技术？

**问题 4.18** 使用合适的证明技术，证明语句的大步语义是 *确定性* 的，也就是说，对于任何语句 $S$ 和状态 $s$，如果 $\langle S, s \rangle \to s'$ 且 $\langle S, s \rangle \to s''$，则 $s' = s''$。（你可以假设算术表达式和布尔表达式的大步语义是确定性的。）

**问题 4.19** 描述一个 *小步语义* 的确定性意味着什么。然后，使用合适的证明技术，证明语句的小步语义是确定性的。

本章展示的等价性结果令人欣慰：我们的大步语义和小步语义在非常精确的意义上是一致的。这使得我们在想要对 **Bims** 进行推理时，可以自由地在两种语义之间选择。然而，不得忘记，这些结果仅适用于本章所介绍的语义。我们并非在处理一个声称每种大步语义都将等价于同一语言的每种小步语义的结果。这样的结果不可能为真。

**问题 4.20** 为 **Bims** 定义一种“病态”的大步语义，使其与本章介绍的 **Bims** 的小步语义不等价。

相反，我们的结果应被视为一个已实现的目标：我们给出了 **Bims** 语句的两种描述，它们在明确定义的意义上是一致的。总的来说，这是语言设计工作的一个合理要求。

# 第三部分

## 语言构造

# 控制结构

在本章中，我们将在 Bims 的环境下研究一些额外的控制结构。

首先，我们考虑两种著名的循环结构，即 repeat-循环 和 for-循环，以及它们的大步语义。然后我们将探讨非确定性和并发。这里，大步语义和小步语义之间的差异变得至关重要。

在非确定性的情况下，大步语义捕获所谓的 _天使式非确定性_，而小步语义捕获 _恶魔式非确定性_。

在并发的情况下，我们几乎没有选择：大步语义将毫无用处。

当我们考虑 _非终止_ 计算时，两种操作语义风格之间的另一个差异变得清晰。这些计算可以在小步语义中直接描述，但在大步语义中则不能。

本章中我们使用的一个重要概念是 _语义等价_，它为“具有相同行为”这一非正式概念提供了形式化的数学理解。

## 5.1 一些一般性假设

以下所考虑的控制结构都是 Bims 中语句语法范畴 Stm 的扩展。在每种情况下，新的大步语义都假设一个转换系统 $(\Gamma, \rightarrow, T)$，其中

```
$\Gamma = (\text{Stm} \times \text{States}) \cup \text{States},$
$T = \text{States}$
```

其中 $\rightarrow$ 由表 4.3 的转换规则以及为新增控制结构添加的新规则共同定义。

同样，在我们的小步语义中，我们考虑一个转换系统 \((\Gamma, \Rightarrow, T)\)，其中

\(\Gamma = (\text{Stm} \times \text{States}) \cup \text{States},\)
\(T = \text{States}\)

其中 $\Rightarrow$ 由表 4.4 的转换规则以及为新增控制结构添加的新规则共同定义。

## 5.2 循环结构

在本节中，我们将描述命令式编程语言中两种著名循环结构的语义：repeat-循环 和 for-循环。

### 5.2.1 Repeat-循环

首先，我们考虑扩展 Bims 以支持 repeat-循环。我们向 Stm 的构造规则添加以下内容：

\(S ::= \dots \mid \text{repeat } S \text{ until } b.\)

repeat S until b 的非正式语义很简单：先执行循环体 S，然后才检查条件 b。如果 b 求值为 true，则退出循环。如果 b 求值为 false，则再次执行循环。

我们可以通过表 5.1 的大步转换规则来捕捉这种非正式描述。请注意边界条件，[REPEAT-TRUE_BSS] 中的 \(s' \vdash b \to_\mathbb{B} \text{\textit{tt}}\) 和 [REPEAT-FALSE_BSS] 中的 \(s' \vdash b \to_\mathbb{B} \text{\textit{ff}}\)。由 S 执行产生的状态 \(s'\) 的存在捕捉了这样的直觉：我们在循环体执行后检查条件 b。

**问题 5.1** 为转换构建推导树——从而找到最终状态 \(s'\)：

\(\langle \text{repeat y:=y*x; x:=x-1 until x=1, s} \rangle \to s',\)

其中初始状态 s 由 s(x) = 4, s(y) = 1 给出。

严格来说，repeat-循环并非必需。有一些编程经验的读者可能会注意到，与其写 repeat S until b，不如直接写 S: while \(\neg b\) do S。事实上，以下定理成立。

**定理 5.2** 对于所有 \(s \in \text{States}\)，\(\langle \text{repeat S until b, s} \rangle \to s'\) 当且仅当 \(\langle S; \text{while } \neg b \text{ do S, s} \rangle \to s'\)。

```
[REPEAT-TRUE_BSS]
\frac{\langle S, s \rangle \to s'}{\langle \text{repeat } S \text{ until } b, s \rangle \to s'}
\text{if } s' \vdash b \to_\mathbb{B} \text{tt}
```

```
[REPEAT-FALSE_BSS]
\frac{\langle S, s \rangle \to s' \quad \langle \text{repeat } S \text{ until } b, s' \rangle \to s''}{\langle \text{repeat } S \text{ until } b, s \rangle \to s''}
\text{if } s' \vdash b \to_\mathbb{B} \text{ff}
```

表 5.1 repeat-循环的大步转换规则

证明。要证明这一点，我们必须分别证明两个蕴含。在两种情况下，我们都将使用转换归纳。这里，这最容易被视为对推导树高度的归纳。

**仅当部分：** 我们证明，如果存在转换 `(repeat S until b, s) -> s'`，那么也可以找到转换 `(S, while ¬b do S, s) -> s'`。设 n 为 `(repeat S until b, s) -> s'` 的推导树高度。我们现在对 n 进行归纳。

n = 0：高度为 0 的唯一推导树是通过应用公理 [ASS_BSS]、[SKIP_BSS] 或 [WHILE-FALSE_BSS] 之一得到的。这些都不是转换

```
(repeat S until b, s) -> s'.
```

因此，在这种情况下，主张空洞地成立。

**假设对于** $n' \le n$ **成立，证明对于** $n + 1$：现在假设转换 `(repeat S until b, s) -> s'` 有一个高度为 n + 1 的推导树。可用于完成此推导树的唯一规则是 [REPEAT-TRUE_BSS] 和 [REPEAT-FALSE_BSS]。首先考虑 [REPEAT-TRUE_BSS]。这里我们有

```
\frac{\langle S, s \rangle \to s'}{\langle \text{repeat } S \text{ until } b, s \rangle \to s'} \text{ where } s' \vdash b \to_\mathbb{B} \text{tt}.
```

由此可得 $s' \vdash \neg b \to_\mathbb{B} \text{ff}$，并通过应用规则 [WHILE-FALSE_BSS]，我们现在得到

```
\langle \text{while } \neg b \text{ do } S, s' \rangle \to s'.
```

然后，通过应用 [COMP_BSS] 我们得到

\(\langle S;\text{while }\neg b\text{ do }S,s\rangle \rightarrow s'\).

接下来，考虑 [REPEAT-FALSE_BSS]。这里我们有

\(\frac{\langle S,s\rangle \rightarrow s' \quad \langle\text{repeat }S\text{ until }b,s'\rangle \rightarrow s''}{\langle\text{repeat }S\text{ until }b,s\rangle \rightarrow s''}\) where \(s'\vdash\neg b\to_\mathbb{B}\text{ff}\).

由此可得 \(s'\vdash\neg b\to_\mathbb{B}\text{tt}\)。对于

\(\langle\text{repeat }S\text{ until }b,s'\rangle \rightarrow s''\)

具有高度 \(n\)。根据我们的归纳假设，我们因此得到

\(\langle S;\text{while }\neg b\text{ do }S,s'\rangle \rightarrow s''\).

此转换的推导树必定是通过最终应用 [COMP_BSS] 结束的，因此在此规则出现的前提中，我们必须有转换

\(\langle S,s'\rangle \rightarrow s'''\quad\langle\text{while }\neg b\text{ do }S,s'''\rangle \rightarrow s''\).

由于 \(s'\vdash\neg b\to_\mathbb{B}\text{tt}\)，我们现在可以将这两个转换作为 [WHILE-TRUE_BSS] 的前提，并得到

\(\langle\text{while }\neg b\text{ do }S,s'\rangle \rightarrow s''\).

此转换和 \(\langle S,s\rangle \rightarrow s'\) 可以作为 [COMP_BSS] 的前提，我们得到

\(\langle S;\text{while }\neg b\text{ do }S,s\rangle \rightarrow s''\)

正如所期望的那样。

**如果部分：** 这里，我们证明，如果存在转换 \(\langle S;\text{while }\neg b\text{ do }S,s\rangle \rightarrow s'\)，那么存在转换 \(\langle\text{repeat }S\text{ until }b,s\rangle \rightarrow s'\)。设 \(n\) 为 \(\langle S;\text{while }\neg b\text{ do }S,s\rangle \rightarrow s'\) 的推导树高度。证明现在对 \(n\) 进行归纳。

\(n=0\)：高度为 0 的唯一推导树是通过应用公理 [ASS_BSS]、[SKIP_BSS] 或 [WHILE-FALSE_BSS] 之一找到的。然而，这些都不能为转换 \(\langle S;\text{while }\neg b\text{ do }S,s\rangle \rightarrow s'\) 提供推导树。因此，这种情况空洞地成立。





假设对于 \( n' \le n \) 成立，证明对于 \( n+1 \) 成立：现在我们假设 \(\langle S; \text{while } \neg b \text{ do } S, s \rangle \to s'\) 有一个高度为 \( n+1 \) 的推导树。用于得出该推导树构造结论的唯一规则是 [COMPBSS]。那么我们有

\(\frac{\langle S, s \rangle \to s'' \quad \langle \text{while } \neg b \text{ do } S, s'' \rangle \to s'}{\langle S; \text{while } \neg b \text{ do } S, s \rangle \to s'}\)

证明的其余部分取决于 \( b \) 的真值。首先，假设 \( s'' \vdash b \rightarrow \text{ff} \)。那么我们有 \( s'' \vdash \neg b \rightarrow \text{tt} \)，因此转换 \(\langle \text{while } \neg b \text{ do } S, s'' \rangle \to s'\) 必须通过应用 [WHILE-TRUEBSS] 来得出，并且我们必须有

\(\frac{\langle S, s'' \rangle \to s''' \quad \langle \text{while } \neg b \text{ do } S, s''' \rangle \to s'}{\langle \text{while } \neg b \text{ do } S, s'' \rangle \to s'}\)

通过应用规则 [COMPBSS]，前提为 \(\langle S, s'' \rangle \to s'''\) 和 \(\langle \text{while } \neg b \text{ do } S, s'' \rangle \to s'\)，我们得到 \(\langle S; \text{while } \neg b \text{ do } S, s'' \rangle \to s'\)。

\(\langle S; \text{while } \neg b \text{ do } S, s'' \rangle \to s'\)。

但是，由于该转换的推导树高度为 \( n \)，根据我们的归纳假设，我们有转换 \(\langle \text{repeat } S \text{ until } b, s'' \rangle \to s'\)。

\(\langle \text{repeat } S \text{ until } b, s'' \rangle \to s'\)。

我们已经知道 \(\langle S, s \rangle \to s''\)，并且在假设 \( s'' \vdash b \rightarrow \text{ff} \) 时已经找到 \(\langle \text{repeat } S \text{ until } b, s'' \rangle \to s'\)。因此，我们可以应用 [REPEAT-FALSEBSS] 并得到 \(\langle \text{repeat } S \text{ until } b, s \rangle \to s'\)。

另一种情况是 \( s'' \vdash b \rightarrow \text{tt} \)。在这里，我们必须使用规则 [WHILE-FALSEBSS] 来得出转换 \(\langle \text{while } \neg b \text{ do } S, s'' \rangle \to s'\)，因此我们有 \( s' = s'' \)。这意味着我们可以将 [REPEAT-TRUEBSS] 应用于前提 \(\langle S, s \rangle \to s'\)，并得到

\(\langle \text{repeat } S \text{ until } b, s \rangle \to s'\)

正如所期望的那样。

### 片刻思考 5.3

在上述证明中，我们有时使用了一个特定的事实，即 \( s \vdash b \rightarrow \text{ff} \) 当且仅当 \( s \vdash \neg b \rightarrow \text{tt} \)。我们怎么知道这是事实？

## 5.3 语义等价

定理 5.2 是关于语句 *语义等价* 的结果的一个示例。人们通常有兴趣证明两个程序具有相同的行为，而语义等价的概念正是在此变得重要。以下是会出现这种需求的一些情况。

- 我们有同一底层算法的两种不同实现，使用相同的编程语言编写。如果两种实现具有相同的行为，我们就有更多理由相信该算法已被正确实现。

- 我们有一个程序的旧版本和一个新的优化版本。同样，我们希望这两个程序具有相同的行为。

- 我们有一个用某种高级语言编写的程序和通过编译高级程序获得的机器码版本。如果我们的编译器是正确的，这两个程序必须具有相同的行为。

语义等价是“相同行为”概念的正式版本。直观地讲，根据大步语义，如果两个语句从相同的初始状态运行时总是导致相同的最终状态，则它们具有相同的行为。以下定义捕捉了这一点。

**定义 5.4** (大步语义等价) 设 \((\Gamma, \rightarrow, T)\) 为我们大步语义的 **Bims** 的转换系统。我们说 \(S_1\) 和 \(S_2\) 在大步语义中是 *语义等价* 的，记作 \(S_1 \sim_{bss} S_2\)，如果对于所有 \(s \in \mathbf{States}\) 我们有

\(\langle S_1, s \rangle \rightarrow s'\) 当且仅当 \(\langle S_2, s \rangle \rightarrow s'\)。

在接下来的章节中，我们有时会提及其他语义等价概念。在第 8.5 节中，我们将介绍重要的双模拟等价概念。

定理 5.2 告诉我们 *repeat S until b ~bss while ~b do S*。本章的其余部分将提供一些语义等价的语句示例，以及一些不等价的示例。

正如名称所暗示的，语义等价是一个 *等价关系*。

**定理 5.5** \(\sim_{bss}\) *是 **Stm** 上的一个等价关系*。

证明 我们必须表明我们的关系 \(\sim_{bss}\) 满足定义 2.16 的三个条件。

- 对于每个语句 \(S\) 和每个状态 \(s\)，显然 \(\langle S, s \rangle \rightarrow s'\) 当且仅当 \(\langle S, s \rangle \rightarrow s'\)。这证明了 \(\sim_{bss}\) 是 *自反* 的。

- 接下来，假设 \( S_1 \sim_{bss} S_2 \)。根据定义，这意味着对于每个状态 \( s \)，我们有 \( \langle S_1, s \rangle \rightarrow s' \) 当且仅当 \( \langle S_2, s \rangle \rightarrow s' \)。这立即告诉我们 \( \langle S_2, s \rangle \rightarrow s' \) 当且仅当 \( \langle S_1, s \rangle \rightarrow s' \)，即 \( S_2 \sim_{bss} S_1 \)。这证明了 \( \sim_{bss} \) 是对称的。

- 最后，假设 \( S_1 \sim_{bss} S_2 \) 且 \( S_2 \sim_{bss} S_3 \)。那么对于每个状态 \( s \)，我们有 \( \langle S_1, s \rangle \rightarrow s' \) 当且仅当 \( \langle S_2, s \rangle \rightarrow s' \)，并且 \( \langle S_2, s \rangle \rightarrow s' \) 当且仅当 \( \langle S_3, s \rangle \rightarrow s' \)。同样，很容易看出这意味着 \( \langle S_1, s \rangle \rightarrow s' \) 当且仅当 \( \langle S_3, s \rangle \rightarrow s' \)，即 \( S_1 \sim_{bss} S_3 \)。这证明了 \( \sim_{bss} \) 是传递的。

也可以为小步语义定义语义等价的概念。直觉与之前相同，即两个语句在给定相同初始状态时若产生相同最终状态，则它们具有相同的行为。然而，这里我们需要考虑 *终止转换序列*，即形式为 \( \langle S, s \rangle \Rightarrow^* s' \) 的序列。

**定义 5.6** (小步语义等价) 设 \( (\Gamma, \Rightarrow, T) \) 为 **Bims** 小步语义给出的转换系统。我们说 \( S_1 \) 和 \( S_2 \) 在小步语义中是 *语义等价* 的，记作 \( S_1 \sim_{bss} S_2 \)，如果对于所有 \( s \in \text{\textbf{States}} \) 我们有
\( \langle S_1, s \rangle \Rightarrow^* s' \text{ 当且仅当 } \langle S_2, s \rangle \Rightarrow^* s' \)。

### 问题 5.7
证明 \( \sim_{bss} \) 是一个等价关系。

### 问题 5.8
给出重复循环的小步语义，并表明在你的语义中我们有 \(\text{repeat } S \text{ until } b \sim_{bss} S; \text{while } \neg b \text{ do } S\)。

### 问题 5.9
某些编程语言有一个通用循环结构 \(\text{loop } S_1: \text{ exit on } b; S_2 \text{ end}\)，其预期含义如下。首先执行 \( S_1 \)，然后检查 \( b \) 的真值。如果 \( b \) 求值为真，则退出循环。如果 \( b \) 求值为假，则执行 \( S_2 \) 并再次执行循环。为这个循环结构给出大步语义。提出一些关于语义等价的合理结果，将我们的新循环结构与重复结构和 while 结构联系起来。

### 5.3.1 For 循环

与重复循环和 while 循环不同，for 循环提供了有界迭代的概念。我们的抽象语法为 **Stm** 添加了以下形成规则：

\( S ::= \cdots \mid \text{for } x := n_1 \text{ to } n_2 \text{ do } S \)。

[FOR-1BSS]
\(\frac{\langle S, s[x \mapsto v_1] \rangle \rightarrow s'' \quad \langle \text{for } x := n_1 \text{ to } n_2 \text{ do } S, s'' \rangle \rightarrow s'}{\langle \text{for } x := n_1 \text{ to } n_2 \text{ do } S, s \rangle \rightarrow s'}\)
if \( v_1 \le v_2 \) where \( v_1 = \mathcal{N}[[n_1]], v_2 = \mathcal{N}[[n_2]] \text{ and } n_1 = \mathcal{N}^{-1}(v_1 + 1) \)

[FOR-2BSS]
\(\frac{\langle \text{for } x := n_1 \text{ to } n_2 \text{ do } S, s \rangle \rightarrow s[x \mapsto v_1]}{\text{if } v_1 > v_2 \text{ where } v_1 = \mathcal{N}[[n_1]], v_2 = \mathcal{N}[[n_2]]}\)

表 5.2 for 循环的大步转换规则

这个循环结构背后的直觉是，x 的初始值设置为 v1，即数值 n1 的值。如果 v1 <= v2，其中 v2 是 n2 的值，我们执行循环体 S 并将 x 的值加 1。我们以这种方式继续，直到 v1 > v2。for 循环终止后立即，变量 x 具有值 v2 + 1。

在我们的大步语义中，我们使用函数 N : Num -> Z，它返回与数字对应的数值，以及其逆函数 N^-1 : Z -> Num，它返回给定数值对应的数字。

当然，我们也可以为 for 循环给出小步语义，扩展我们对 Bims 的小步语义。

### 问题 5.10
执行此操作；为 for 循环给出小步转换规则。

### 问题 5.11
可以想象一个更通用的 for 循环版本，语法为 for x := a1 to a2 do S。思考这种形式的循环结构应该做什么，并为此版本定义大步和小步转换规则。

### 问题 5.12
在前一个问题中，可以选择在循环执行之前评估 for 循环的边界，也可以在每次遍历循环体之后评估边界。为这两种选项都给出大步语义。

## 5.4 异常终止

有时人们可能希望描述一个程序不成功地终止。我们可以通过引入一个新语句 abort 来捕捉这一点，其预期行为是，给定一个初始状态，不返回任何最终状态。




我们对 Stm 的构造规则现在扩展为

```
S ::= ... | abort.
```

有了这个扩展，我们就可以编写如下内容（假设 Bims 的扩展允许整数除法）：

```
if ~(x=0) then x := 1/x else abort.
```

直观地讲，形如 (abort, s) 的配置不会有任何转换。在我们的大步语义和小步语义中，这都很容易捕捉，因为根据定义，当且仅当可以使用转换规则得出结论时，转换才存在。因此，abort 没有转换规则。

鉴于此，显然不可能出现 abort ~_bss skip 或 abort ~_sss skip 的情况。

### 稍作思考 5.13 为什么不行？

我们在 Bims 的大步语义中已经见过其他没有转换的语句示例。一个例子是 while 0=0 do skip。由此我们得出 while 0=0 do skip ~_bss abort。因此，我们的大步语义不区分异常终止和无限循环。在我们的小步语义中，同样的等价性成立，即 while 0=0 do skip ~_sss abort。

### 稍作思考 5.14 为什么成立？

另一方面，小步语义中对两种非终止来源的捕捉方式不同。while 0=0 do skip 从 s 开始产生一个无限转换序列，而从 (abort, s) 唯一的转换序列是长度为 0 的序列，即 (abort, s) => (abort, s)。

这意味着，如果我们使用不同的语义等价概念，即一个语句的各个转换必须由另一个语句的各个转换来匹配，那么我们就可以区分异常终止和无限循环。双模拟等价（参见第 8.5 节）的概念将使我们能够做到这一点。

## 5.5 非确定性

另一个扩展是非确定性。在这里，非确定性应被视为在不同执行分支之间自由选择的能力。如果一个分支未被选中，那么它就简单地消失。在 Bims 中，我们可以将非确定性作为一个 or-语句引入：

\( S ::= \cdots \mid S_1 \text{ or } S_2. \)

\( S_1 \text{ or } S_2 \) 此时应读作“程序可以选择执行 \( S_1 \) 或 \( S_2 \)”。这被称为有界非确定性，因为在单个转换步骤中的潜在选择数量是有界的。

非确定性是一种通常不出现在编程语言中的语言构造，因为它难以实现。如何实现真正的自由选择？在实际实现中，有界非确定性可以使用随机数生成器作为“抛硬币”来实现。另一方面，非确定性在算法规范中很有用，并且在某些并行计算形式主义中，如 CSP (Hoare, 1988) 和 CCS (Milner, 1989)，它是一个核心特性。

为非确定性提供操作语义是简单直接的。表 5.3 包含了 or-语句的大步转换规则。

| 规则 | 转换 |
| :--- | :--- |
| [or-1BSS] | \(\frac{\langle S_1, s \rangle \to s'}{\langle S_1 \text{ or } S_2, s \rangle \to s'}\) |
| [or-2BSS] | \(\frac{\langle S_2, s \rangle \to s'}{\langle S_1 \text{ or } S_2, s \rangle \to s'}\) |

表 5.3 or-语句的大步转换规则

表 5.3 的规则捕捉了这样的直觉：执行 \( S_1 \text{ or } S_2 \) 的效果将是执行 \( S_1 \) 的效果或执行 \( S_2 \) 的效果。

### 示例 5.15

我们有如下转换

```
\(\langle x:= 1 \text{ or } (x:=2; x:= x+3), s \rangle \to s[x \mapsto 1]\)
```

和

```
\(\langle x:= 1 \text{ or } (x:=2; x:= x+3), s \rangle \to s[x \mapsto 5].\)
```

我们也可以给出非确定性的小步语义。这里的想法是，执行 \( S_1 \text{ or } S_2 \) 的第一步是在 \( S_1 \) 和 \( S_2 \) 之间进行选择。规则如表 5.4 所示。

### 示例 5.16

根据我们的小步语义，我们得到如下转换序列

```
\(\langle x:= 1 \text{ or } (x:=2; x:= x+3), s \rangle \Rightarrow^* s[x \mapsto 1]\)
```

| 规则 | 转换 |
| :--- | :--- |
| [or-1sss] | <S1 or S2, s> => <S1, s> |
| [or-2sss] | <S1 or S2, s> => <S2, s> |

表 5.4 or-语句的小步转换规则

和

```
<(x := 1) or (x:=2; x:= x+3), s> =>* s[x \mapsto 5].
```

两种语义对非确定性提供了不同的解释。考虑语句 (x := 1) or while (0=0) do skip。由于对于状态集 States 中的任何 s, s'，都不存在转换 (while (0=0) do skip, s) -> s'，因此唯一适用的规则是 [or-1sss]，因此我们有如下转换

```
<(x := 1) or while (0=0) do skip, s> -> s[x \mapsto 1].
```

因此可以说，我们的大步语义抑制了无限循环，即不幸的选择不会导致转换。这被称为天使式非确定性。

小步语义不抑制无限循环。这里我们有两个转换序列。一个是

```
<(x := 1) or while (0=0) do skip, s> => (x := 1, s) => s[x \mapsto 1].
```

另一个是无限序列

```
<(x := 1) or while (0=0) do skip, s> => (while (0=0) do skip, s) => ...
```

因此，不幸的选择在我们的小步语义中也会导致转换。这被称为恶魔式非确定性。

因此，一个非常现实的问题是：我们希望在语义中描述什么？在某些编程语言和某些情况下，无限循环可能非常可取。例如，可以将操作系统视为一个永不应该终止的计算。

如果有人想要推理非终止计算的属性，那么这意味着必须能够描述此类计算的存在。

### 问题 5.17

将语句 morph(x) 引入 Bims。该语句导致一种无界非确定性；完成后，变量 x 的值将是一个任意整数。给出 morph 语句的大步语义和小步语义。如果 Bims 中已经有 or-语句可用，那么该语句是必要的补充吗？

## 5.6 并发

作为我们的最后一个示例，我们将简要地看一下非通信并行性——与例如 CSP (Hoare, 1988) 和 CCS (Milner, 1989) 中发现的基于通道的并发（也是第 8 章的重点）相对。在 Bims 中，我们按如下方式引入 par-语句：

```
S ::= ... | S1 par S2.
```

S1 par S2 的预期含义是 S1 和 S2 并行执行。

由此我们的意思是，两个语句的执行是交错的。这意味着语句

```
x:=1 par (x:=2; x:= x+3)
```

可能会给我们 x 的三个不同值，即 1、4 和 5。如果我们先执行语句 x:=1，最终我们会得到 x 的值为 5。另一方面，如果我们先执行 x:= 2，然后执行 x:=1，最后执行 x:= x+3，我们得到 4。

### 稍作思考 5.18

我们如何得到 x 的最终值为 1？我们可以通过表 5.5 的小步转换规则来捕捉这一点。规则 [PAR-1sss] 和 [PAR-2sss] 涵盖左侧并行组件 S1 进行一步的情况。如果组件在一步内终止，它就消失。规则 [PAR-3sss] 和 [PAR-4sss] 是类似的，适用于右侧组件。

### 示例 5.19

我们可以使用表 5.5 的规则来找到转换序列

```
<x:= 1 par (x:=2; x:= x+3), s> => (<x:=2; x:= x+3), s[x \mapsto 1]>
=> (x:= x+3, s[x \mapsto 2])
=> s[x \mapsto 5]
```

和

```
<x:= 1 par (x:=2; x:= x+3), s> => (x:= 1 par (x:= x+3), s[x \mapsto 2])
=> (x:= x+3, s[x \mapsto 1])
=> s[x \mapsto 4]
```

和

```
<x:= 1 par (x:=2; x:= x+3), s> => (x:= 1 par (x:= x+3), s[x \mapsto 2])
=> (x:= 1, s[x \mapsto 5])
=> s[x \mapsto 1].
```

| 规则 | 推理规则 |
| :--- | :--- |
| [PAR-1SSS] | \(\frac{\langle S_1, s \rangle \Rightarrow \langle S'_1, s' \rangle}{\langle S_1 \mathbf{par} S_2, s \rangle \Rightarrow \langle S'_1 \mathbf{par} S_2, s' \rangle}\) |
| [PAR-2SSS] | \(\frac{\langle S_1, s \rangle \Rightarrow s'}{\langle S_1 \mathbf{par} S_2, s \rangle \Rightarrow \langle S_2, s' \rangle}\) |
| [PAR-3SSS] | \(\frac{\langle S_2, s \rangle \Rightarrow \langle S'_2, s' \rangle}{\langle S_1 \mathbf{par} S_2, s \rangle \Rightarrow \langle S_1 \mathbf{par} S'_2, s' \rangle}\) |
| [PAR-4SSS] | \(\frac{\langle S_2, s \rangle \Rightarrow s'}{\langle S_1 \mathbf{par} S_2, s \rangle \Rightarrow \langle S_1, s' \rangle}\) |

表 5.5 par-语句的小步语义

| 规则 | 推理规则 |
| :--- | :--- |
| [PAR-1BSS] | \(\frac{\langle S_1, s \rangle \to s' \quad \langle S_2, s' \rangle \to s''}{\langle S_1 \mathbf{par} S_2, s \rangle \to s''}\) |
| [PAR-2BSS] | \(\frac{\langle S_2, s \rangle \to s' \quad \langle S_1, s' \rangle \to s''}{\langle S_1 \mathbf{par} S_2, s \rangle \to s''}\) |

表 5.6 par-语句大步转换规则的一次尝试

并行算子的大步语义会是什么样子？一种尝试是使用表 5.6 的转换规则。

但是，这里缺少了一些东西！现在无法描述各个步骤的交错。表 5.6 的规则告诉我们，要么先执行完所有的 \(S_1\) 再执行 \(S_2\)，要么反之。这是因为大步语义的原子步骤对应于整个语句的执行。换句话说，如果我们想要描述并行计算，大步语义将毫无用处。

### 问题 5.20

考虑新语句 **原子** \(S\) **结束**，其直观含义是 \(S\) 应该不可分割地执行，即 \(S\) 的执行不允许与任何其他命令的执行交错。




例如，命令

```
(x:= 1) par atomic (x:=2; x:= x+3) end
```

现在只能产生 1 或 5 作为 x 的最终值。为原子语句提供小步语义，在新规则中不要调用 Bims 的大步语义，也不要引用传递闭包 =>*。提示：尝试在新规则中捕获 =>* 的定义。

当然，我们将并行计算理解为仅仅是交错的观点有其局限性，因为它简单地声称我们将并行计算归约为非确定性。如果 Bims 中同时有 par 和 or，那么我们将有

```
x:= 1 par (x:=2; x:= x+3) ~_{ss}
```

- (x:=1;x:=2;x:=x+3)
- 或 (x:=2;x:=1;x:=x+3)
- 或 (x:=2;x:=x+3;x:=1).

然而，请注意，我们并不总能用这种方式解释掉并行组合。要了解这一点，请考虑例如命令

```
(while b1 do S1) par (while b2 do S2).
```

## 片刻思考 5.21

使用上面暗示的想法，尝试找到一个带有 or 构造但没有 par 构造的语句，它在语义上等价于

```
(while (0 = 0) do x := x + 4) par (while (17 = 17) do y := y + 3).
```

你观察到了什么？

## 问题 5.22

建议一种 par 语句的替代小步语义，允许并行组件进行同步步骤。讨论如何处理共享变量的更新。

在本章中，我们将探讨 Bip，它是带有块和过程的 Bims 扩展，并定义该语言的大步语义。语义将取决于我们对作用域规则的选择，因此我们需要引入程序状态的更精细概念。因此，我们引入环境-存储模型和过程环境的概念。在第 10 章中，我们将描述如何为 Bip 提供小步语义。

## 6.1 Bip 的抽象语法

Bims 的语法范畴也存在于 Bip 中；然而，我们现在引入三个额外范畴：

- Pnames – 过程名称范畴
- DecV – 变量声明范畴
- DecP – 过程声明范畴

我们用 p, q ... 表示 Pnames 的元素，用 D_V 表示 DecV 的元素，用 D_P 表示 DecP 的元素。Aexp 和 Bexp 的构造规则与 Bims 中相同。Stm、DecV 和 DecP 的构造规则如下所示。这里 epsilon 既表示空变量声明，也表示空过程声明。

```
S ::= x := a | skip | S1 ; S2 | if b then S1 else S2 |
    while b do S | begin D_V D_P S end | call p
D_V ::= var x := a; D_V | epsilon
D_P ::= proc p is S; D_P | epsilon
```

因此，Bip 中有两条新语句。

- 块的形式为 begin D_V D_P S end。块是一条带有局部变量声明 D_V、局部过程声明 D_P 和主体 S 的语句。
- 过程调用 call p 调用名为 p 的过程。

意图是，在块中声明的变量和过程只应在块本身内可用。请注意，所有变量在声明时都会被赋予一个初始值，即算术表达式 a 的值。

过程调用的含义将取决于作用域规则，即在过程执行期间哪些变量和过程是已知的。

在本章中，过程将没有参数，因为参数传递不是此处开发的重点。我们在第 7 章中处理参数传递。

## 6.2 环境-存储模型

我们现在引入程序状态的更精细描述。这一想法最初源于 Scott 和 Strachey 关于指称语义的工作（Strachey, 1966, 1967; Scott, 2000）。

在第 4 章中，我们介绍了变量绑定的第一个模型，即简单状态模型，其中状态 s 是一个偏函数 s : Var -> Z。然而，这个模型没有描述变量实际上绑定到计算机内存中的存储单元。因此，当我们需要对副作用或引用等程序构造等现象给出简洁描述时，简单状态模型将不够用。

环境-存储模型描述了程序执行期间变量如何实际绑定：每个变量绑定到一个存储单元，存储单元的内容是变量的值。

因此，在环境-存储模型中，程序状态描述了变量绑定到哪些存储位置以及各个单元中找到哪些值。

- 变量环境是一个函数，它告诉我们每个变量绑定到哪个存储位置。换句话说，变量环境对应于符号表。
- 存储是一个函数，它告诉我们每个存储位置找到哪个值。换句话说，存储对应于内存内容的完整描述。

在环境-存储模型中，存储单元称为 *位置*。位置的集合称为 **Loc**。我们用 $l$ 表示 **Loc** 的任意元素。在以下内容中，我们始终假设 **Loc** = $\mathbb{N}$，即位置是自然数。

由于我们希望描述新位置可以分配给新变量，我们引入一个特殊指针 next，它绑定到下一个可用位置。

总而言之，我们得到以下定义。

### 定义 6.1

变量环境的集合是从变量到位置的偏函数集合：

```
`EnvV = Var \cup \{next\} \rightarrow Loc.`
```

我们用 $env_V$ 表示 EnvV 的任意成员。

### 片刻思考 6.2

为什么变量环境应该是 *偏* 函数？

此外，我们将假设存在一个函数

```
`new : Loc \rightarrow Loc`
```

它对每个位置返回其后继（无论该后继位置是否可用）。

由于我们假设 **Loc** = $\mathbb{N}$，我们可以按如下方式定义 new

```
`new l = l + 1.`
```

在我们的模型中，值是整数，因此我们有以下定义。

### 定义 6.3

存储的集合是从位置到值的偏函数集合：

```
`Sto = Loc \rightarrow \mathbb{Z}.`
```

我们用 $sto$ 表示 Sto 的任意元素。

我们再次引入更新环境和存储的表示法。对于环境，我们写 $env_V[x \mapsto l]$ 来表示由以下给出的环境 $env'_V$

```
`env'_V y = \begin{cases} env_V y & \text{if } y \neq x \\ l & \text{if } y = x. \end{cases}` (6.1)
```

### 片刻思考 6.4

为存储定义更新表示法 $sto[l \mapsto v]$。

![](img/2628ca4176a9a3de8ffeaec24d9f2b8a_100_0.png)

图 6.1 变量环境和存储示例

示例 6.5 图 6.1 显示了一个变量环境和存储的示例。这里我们有三个变量，x、y 和 z。env_V 是 Var ∪ {next} 和 Loc 之间由箭头描述的函数。从这些箭头我们可以看到：x 绑定到位置 l1。变量 y 和 z 都绑定到位置 l2——因此，如果这两个变量中的一个被更新，另一个也会被更新。下一个空闲位置是 l3。没有其他变量绑定到任何位置。sto 是 Loc 和 Z 之间由箭头描述的函数。这个函数告诉我们，位置 l1 的内容是 8，位置 l2 的内容是 1964。所有其他位置的内容都是未定义的。

### 片刻思考 6.6

示例 6.5 中变量 x 的值是多少？z 的值是多少？

将环境-存储模型与第 4 章的简单状态模型相关联是简单直接的。那是状态是一个函数 s : Var → Z 的模型。

在这里，每对 (env, sto) 都通过函数复合 sto ∘ env 产生一个状态；变量 x 的值 v 可以表示为 v = sto(env x)

到目前为止，我们只定义了变量绑定的一个模型。我们还需要过程环境的概念，以便描述过程的绑定。然而，过程绑定的模型将取决于我们选择的作用域规则，因此过程环境的定义推迟到 6.6 节。





## 6.3 算术表达式和布尔表达式

语句和声明的语义都依赖于算术表达式的语义，且算术表达式可能包含变量。因此，由于我们有了变量绑定的新模型，需要重新定义算术表达式和布尔表达式的语义。

接下来，我们将定义算术表达式的大步语义。算术表达式的转换系统为 $(\mathbf{Aexp} \cup \mathbb{Z}, \rightarrow_a, \mathbb{Z})$，其中 $\rightarrow_a$ 由表 6.1 中的规则定义。所有转换均形式为 $env, sto \vdash a \rightarrow_a v$，必须理解为“给定 $env$ 中已知的变量和 $sto$ 的存储内容，算术表达式 $a$ 求值为值 $v$”。

与第 4 章中给出的 Aexp 语义的本质区别在于规则 [VAR-BIP_BSS]，因为我们现在通过先找到变量的位置，再确定该位置的内容来查找变量的值。

**片刻思考 6.7** 我们还需要布尔表达式的新语义。为什么？

**问题 6.8** 在环境-存储模型下，给出利用 Aexp 新语义的布尔表达式的新大步语义。

| 规则 | 推理 |
| :--- | :--- |
| [PLUS-BIP_BSS] | $\frac{env, sto \vdash a_1 \rightarrow_a v_1 \quad env, sto \vdash a_2 \rightarrow_a v_2}{env, sto \vdash a_1 + a_2 \rightarrow_a v}$ where $v = v_1 + v_2$ |
| [MINUS-BIP_BSS] | $\frac{env, sto \vdash a_1 \rightarrow_a v_1 \quad env, sto \vdash a_2 \rightarrow_a v_2}{env, sto \vdash a_1 - a_2 \rightarrow_a v}$ where $v = v_1 - v_2$ |
| [MULT-BIP_BSS] | $\frac{env, sto \vdash a_1 \rightarrow_a v_1 \quad env, sto \vdash a_2 \rightarrow_a v_2}{env, sto \vdash a_1 * a_2 \rightarrow_a v}$ where $v = v_1 \cdot v_2$ |
| [PARENT-BIP_BSS] | $\frac{env, sto \vdash a_1 \rightarrow_a v_1}{env, sto \vdash (a_1) \rightarrow_a v_1}$ |
| [NUM-BIP_BSS] | $env, sto \vdash n \rightarrow_a v$ if $\mathcal{N}[n] = v$ |
| [VAR-BIP_BSS] | $env, sto \vdash x \rightarrow_a v$ if $env \ x = l$ and $sto \ l = v$ |

表 6.1 使用环境-存储模型的 Aexp 大步操作语义

## 6.4 声明

块 begin $D_V$ $D_P$ $S$ end 的执行首先在 $D_V$ 中声明变量，在 $D_P$ 中声明过程，然后才能执行 $S$。因此，我们需要定义 **DecV** 和 **DecP** 的操作语义。

### 6.4.1 声明变量

任何非空变量声明都会修改变量环境，因为新变量将绑定到新位置。然而，变量声明也会修改存储，因为新位置将被初始化为包含新变量的初始值。

描述变量声明的转换关系 $\rightarrow_{DV}$ 定义了大步语义。这是合理的，因为我们知道为新声明的变量分配新地址空间是一个 *不可分割* 的操作——编译器会一次性为所有程序变量分配地址。

我们的变量声明语义由转换系统 $(\Gamma_{DV}, \rightarrow_{DV}, T_{DV})$ 给出，其配置定义为

$\Gamma_{DV} = (\mathbf{DecV} \times \mathbf{EnvV} \times \mathbf{Sto}) \cup (\mathbf{EnvV} \times \mathbf{Sto}), \quad T_{DV} = \mathbf{EnvV} \times \mathbf{Sto}.$

此处的转换格式为 $(Dv, env, sto) \rightarrow_{DV} (env'_V, sto')$。定义转换关系 $\rightarrow_{DV}$ 的规则在表 6.2 中给出。

我们现在解释定义 $\rightarrow_{DV}$ 的规则。规则 [VAR-DECL-BSS] 表示，我们相对于 $env$ 和 $sto$ 执行变量声明 $\mathbf{var}\ x := a; D_V$，方法是先求出表达式 $a$ 的值 $v$。然后，我们通过将 $x$ 绑定到 $l$（其中 $l$ 是下一个可用位置）并将下一个指针绑定到位置 \( l \) 之后的位置来更新 $env$ 中的变量绑定。该位置通过将 new 函数应用于 next 来确定。最后，通过让位置 \( l \) 包含值 $v$ 来更新 $sto$。规则 [EMPTY-VAR-BSS] 表示空声明既不会改变变量环境也不会改变存储。

| 规则 | 定义 |
| :--- | :--- |
| [VAR-DECL-BSS] | \(\frac{\langle D_V, env'', sto[l \mapsto v] \rangle \rightarrow_{DV} (env'_V, sto')}{\langle \mathbf{var}\ x := a; D_V, env, sto \rangle \rightarrow_{DV} (env'_V, sto')}\) where \(env_V, sto \vdash a \rightsquigarrow v\) and \(l = env\) next and \(env'' = env[x \mapsto l][\text{next} \mapsto \text{new } l]\) |
| [EMPTY-VAR-BSS] | \(\langle \epsilon, env, sto \rangle \rightarrow_{DV} (env, sto)\) |

表 6.2 变量声明的大步语义

### 6.4.2 声明过程

过程声明更新我们的过程环境。过程环境保存关于过程名称绑定的信息。与变量声明的情况一样，声明应被视为不可分割的操作，因此我们再次给出大步语义。

我们的语义由转换系统 \( (\Gamma_{DP}, \rightarrow_{DP}, T_{DP}) \) 给出，其配置定义为

\(\Gamma_{DP} = (\mathbf{DecP} \times \mathbf{EnvP}) \cup \mathbf{EnvP},\)
\(T_{DP} = \mathbf{EnvP}.\)

转换形式为 \( envv \vdash \langle D_P, envp \rangle \rightarrow_{DP} envp';\) 我们需要假设这种格式，因为某些作用域规则将要求我们检索在声明过程时已知的变量绑定信息。在这些情况下，过程声明的结果将取决于已知的变量环境。

我们将定义 \(\rightarrow_{DP}\) 的转换规则推迟到第 6.6 节，因为它们依赖于我们对过程环境的定义，而该定义又取决于我们选择的作用域规则。

## 6.5 语句

我们现在可以介绍语言中除过程调用外所有语句的大步语义。过程调用的语义取决于我们对作用域规则的选择，将在第 6.6 节中介绍。

语句的效果是存储可能会发生变化。这是因为语句可能通过赋值修改涉及变量的值。另一方面，语句不应修改变量环境。

> **片刻思考 6.9** 为什么语句不应修改变量环境？

因此，我们在这里定义转换系统 \( ((\mathbf{Stm} \times \mathbf{Sto}) \cup \mathbf{Sto}, \rightarrow, \mathbf{Sto}).\)

转换形式为

$envv, envp \vdash (S, sto) \to sto'$

应按如下理解：“给定变量绑定 $envv$ 和过程绑定 $envp$，语句 $S$ 的执行将把存储 $sto$ 修改为新存储 $sto$。” 除过程调用外，所有语句的规则如表 6.3 所示。

让我们现在解释转换规则的预期含义。

规则 [ASS-BIPISS] 描述了在环境-存储模型中如何更新变量：我们通过求值 $a$ 来执行 $x := a$ 以获取其值 $v$，然后通过在变量环境中查找，找到与 $x$ 关联的位置。最后，我们将 $l$ 的内容更新为 $v$。

规则 [BLOCK-BIPISS] 描述了块的执行。请注意前提如何调用多个其他转换关系。第一个前提，$\langle D_V, envv, sto \rangle \to_{DP} \langle env'_v, sto' \rangle$，表示我们执行 $D_V$ 的变量声明，从而更新我们的变量环境和存储。第二个前提，$env'_v \vdash \langle D_P, envp \rangle \to_{DP} envp'$，描述了我们执行 $D_P$ 中的过程声明，从而更新我们的过程环境。第三个也是最后一个前提，$env'_v, envp' \vdash (S, sto') \to sto'$，描述了在给定新绑定的情况下执行块体 $S$。

> **片刻思考 6.10** 规则 [BLOCK-BIPISS] 如何体现局部声明的变量和过程提供的绑定是真正局部的，即仅在块体 S 中可知？

## 6.6 作用域规则

环境-存储模型为我们提供了一种很好的方式来解释不同种类的作用域规则。

在 Bip 中，作用域规则告诉我们在过程调用执行期间哪些绑定是有效的。有两种作用域规则。动态作用域规则使用调用过程时已知的绑定，而静态作用域规则使用声明过程时已知的绑定。当今大多数编程语言使用某种形式的静态作用域规则，但少数语言（如 Emacs Lisp 和一些其他 Lisp 方言）坚持使用动态作用域规则。

不同的作用域规则会导致对同一段代码的不同解释。考虑图 6.2 中的示例语句。

如果我们假设完全动态作用域规则，即对变量和过程都使用动态作用域规则，这意味着在执行期间



[ASS-BIP-BSS]
\( env_v, env_p \vdash \langle x := a, sto \rangle \to sto[l \mapsto v] \)
where \( env_v, sto \vdash a \to_a v \) and \( env_v.x = l \)

[SKIP-BIP-BSS]
\( env_v, env_p \vdash \langle skip, sto \rangle \to sto \)

[COMP-BIP-BSS]
\( env_v, env_p \vdash \langle S_1, sto \rangle \to sto'' \)
\( env_v, env_p \vdash \langle S_2, sto'' \rangle \to sto' \)
\( \overline{env_v, env_p \vdash \langle S_1; S_2, sto \rangle \to sto'} \)

[IF-TRUE-BIP-BSS]
\( env_v, env_p \vdash \langle S_1, sto \rangle \to sto' \)
\( \overline{env_v, env_p \vdash \langle if \ b \ then \ S_1 \ else \ S_2, sto \rangle \to sto'} \)
if \( env_v, sto \vdash b \to_b \ tt \)

[IF-FALSE-BIP-BSS]
\( env_v, env_p \vdash \langle S_2, sto \rangle \to sto' \)
\( \overline{env_v, env_p \vdash \langle if \ b \ then \ S_1 \ else \ S_2, sto \rangle \to sto'} \)
if \( env_v, sto \vdash b \to_b \ ff \)

[WHILE-TRUE-BIP-BSS]
\( env_v, env_p \vdash \langle S, sto \rangle \to sto'' \)
\( env_v, env_p \vdash \langle while \ b \ do \ S, sto'' \rangle \to sto' \)
\( \overline{env_v, env_p \vdash \langle while \ b \ do \ S, sto \rangle \to sto'} \)
if \( env_v, sto \vdash b \to_b \ tt \)

[WHILE-FALSE-BIP-BSS]
\( env_v, env_p \vdash \langle while \ b \ do \ S, sto \rangle \to sto \)
if \( env_v, sto \vdash b \to_b \ ff \)

[BLOCK-BIP-BSS]
\( \langle D_V, env_v, sto \rangle \to_{DV} \langle env'_v, sto'' \rangle \)
\( env'_v \vdash \langle D_P, env_p \rangle \to_{DP} env'_p \)
\( env'_v, env'_p \vdash \langle S, sto'' \rangle \to sto' \)
\( \overline{env_v, env_p \vdash \langle begin \ D_V \ D_P \ S \ end, sto \rangle \to sto'} \)

表 6.3 Bip 语句（过程调用除外）的大步转换规则

```
begin
    var x:= 0;
    var y:= 42
    proc p is x:= x+3;
    proc q is call p;
    begin
        var x:= 9;
        proc p is x:= x+1;
        call q;
        y:=x
    end
end
```

图 6.2 行为取决于作用域规则选择的 Bip 语句示例

过程 q 我们知道在调用 q 时已知的变量和过程。因此变量 y 最终的值为 10。

如果我们假设变量采用动态作用域规则，过程采用静态作用域规则，那么在执行 q 期间，我们知道调用 q 时存在的变量，但知道的是声明 q 时的过程。在这里，y 的最终值将是 12。

如果我们假设完全静态作用域规则，即变量和过程都采用静态作用域规则，这意味着在执行 q 期间，我们只知道声明 q 时已知的变量和过程。在这里，y 的最终值变为 9。

### 6.11 片刻思考 如果我们假设另一种混合作用域规则，即变量采用静态作用域规则而过程采用动态作用域规则，y 的最终值是多少？

### 6.12 片刻思考 静态和动态作用域规则各有什么优缺点？你认为为什么当今大多数编程语言都采用静态作用域规则？

在本节的其余部分，我们将描述 Bip 的操作语义将如何根据不同的作用域规则选择而变化。唯一可见的差异在于过程声明和调用的规则，因此还涉及过程环境的不同定义。

### 6.6.1 完全动态作用域规则

当我们假设完全动态作用域规则时，只有调用时已知的绑定才重要。因此，在声明过程时，我们只需要记住过程的主体。因此，可能过程环境集合 EnvP 的定义由以下给出

**EnvP = Pnames -> Stm.** (6.2)

过程声明的转换规则如表 6.4 所示。

[PROC-BIP_BSS]
\( env_v \vdash \langle D_P, env_P \mid p \rightarrow S \rangle \rightarrow_{DP} env_P' \)
\( env_v \vdash [\text{proc } p \text{ is } S \text{ ; } D_P, env_P] \rightarrow_{DP} env_P' \)

[PROC-EMPTY-BIP_BSS]
\( env_v \vdash (\epsilon, env_P) \rightarrow_{DP} env_P \)

表 6.4 过程声明的转换规则（假设完全动态作用域规则）

当我们调用过程 p 时，我们使用当前绑定执行 p 的主体。我们通过在过程环境中查找来获取 p 的主体。因此，调用 p 的规则如表 6.5 所示。

[CALL-DYN-DYN_BSS]
\( env_v, env_P \vdash (S, sto) \to sto' \)
\( env_v, env_P \vdash [\text{call } p, sto] \to sto' \)
where \( env_P(p) = S \)

表 6.5 过程调用的转换规则（假设完全动态作用域规则）

**问题 6.13** 将大步语义应用于图 6.2 中的语句，从而得出表 6.4 和 6.5 的规则产生预期结果的结论。

### 6.6.2 混合作用域规则

人们当然可以想象动态和静态作用域规则的混合。在本节中，我们考虑变量采用动态作用域规则而过程采用静态作用域规则的情况。在这里，我们必须使用调用时已知的变量绑定和声明 p 时已知的过程绑定来调用过程 p。

```
EnvP = Pnames → Stm × EnvP (6.3)
```

转换规则 →DP 描述了如何从过程声明创建过程环境，可以在表 6.6 中找到。

| 规则 | 表达式 |
| :--- | :--- |
| [PROC-BIPBSS] | env_v ⊢ (D_P, env_P[p → (S, env_P)]) →DP env'_P <br> env_v ⊢ < proc p is S ; D_P, env_P > →DP env'_P |
| [PROC-EMPTY-BIPBSS] | env_v ⊢ (ε, env_P) →DP env_P |

表 6.6 假设混合作用域规则（变量动态，过程静态）的过程声明转换规则

我们现在描述过程调用的行为。由于我们假设变量采用动态作用域规则，我们必须使用调用时已知的变量绑定，但使用声明 p 时生效的过程绑定来执行名为 p 的过程的主体。p 的主体和声明时生效的绑定可以通过在过程环境中查找来找到。调用 p 的规则如表 6.7 所示。

请注意，过程 p 的主体 S 可能包含对 call p 的出现。但是，在执行 S 期间，我们只能使用声明 p 之前立即生效的过程绑定 env'_P。因此，过程调用不能是递归的。

在第 7.3 节中，我们将考虑递归过程调用，并展示如何在我们的设置中表达它们。

**问题 6.14** 将语句的大步转换规则应用于图 6.2 中的语句，从而展示表 6.6 和 6.7 的规则产生预期结果。

[CALL-DYN-STAT_BSS]
\( env_v, env_p \vdash (S, sto) \to sto' \)
\( env_v, env_p \vdash \langle \text{call } p, sto \rangle \to sto' \)
where \( env_P(p) = (S, env'_P) \)

表 6.7 假设混合作用域规则（变量动态，过程静态）的过程调用转换规则

### 递归定义的集合

定义 (6.3) 定义过程环境集合 **EnvP** 是一个*递归*定义，因为 **EnvP** 是用其自身定义的。这样的定义是否有意义并不立即明显。是否存在一个满足此定义方程的集合 **EnvP**？对于某些定义方程，这似乎是不可能的。要看清这一点，我们需要了解一点集合论。

在集合论中，一个*集合*的*基数*表示集合的大小。如果存在一个集合 *A* 与集合 *B* 的一个真子集之间的双射，但不存在 *A* 与 *B* 之间的双射，则说集合 *B* 的基数严格大于另一个集合 *A*。如果 *A* 和 *B* 是有限集合，则当 *B* 比 *A* 拥有更多元素时，这种情况就会发生。

现在考虑以下定义集合 *D* 的方程：

```
D = D -> D. (6.4)
```

通过使用称为*对角线法*的证明技术（参见例如 Sipser (2005)），可以证明对于任何 *D* 的选择，集合 D -> D 将具有比集合 D *严格更大的基数*，而这当然是一个矛盾。因此，对诸如 (6.4) 这样的方程的处理将需要对等式、集合和函数空间进行新的解释。

由此产生的数学理论起源于 Dana Scott (Scott, 1976) 的见解，并被称为*域理论*。域理论非常有趣，但也超出了本书的范围。参见例如 Gierz *et al.* (2003) 和 Amadio and Curien (1998)。

幸运的是，(6.3) 中的定义并不成问题，因为 **EnvP** 只出现在 -> 的右侧，并且我们只考虑具有*有限支持*的过程环境，即仅为有限多个参数值定义的偏函数。

我们将在第 15 章再次讨论递归定义。





### 6.6.3 完全静态作用域规则

当我们使用完全静态作用域规则时，过程调用 call p 的执行只能使用 p 声明时已知的变量绑定和过程绑定。

这意味着这些绑定必须由过程环境记住，因此集合 EnvP 定义为

**EnvP = Pnames -> Stm x EnvV x EnvP.** (6.5)

我们再次注意到 EnvP 是递归定义的。

对于过程声明的转移关系 ->DP 的转移规则，如表 6.8 所示。

| Rule | Definition |
| :--- | :--- |
| [PROC-BIPBSS] | `envV |- (DP, envP[p -> (S, envV1, envP)]) ->DP envP'`<br>`envV |- [proc p is S ; DP, envP] ->DP envP'` |
| [PROC-EMPTY-BIPBSS] | `envV |- (epsilon, envP) ->DP envP` |

表 6.8 假设完全静态作用域规则的过程声明转移规则

当我们使用完全静态作用域规则时，在调用过程 p 时，必须使用 p 声明时已知的变量绑定和过程声明来执行 p 的主体 S。但是，还需要另一个重要的修改。next 指针现在必须指向调用时空闲的下一个位置；否则，如果 S 内部有过程声明，我们就有覆盖由在 p 之后声明的全局变量使用的位置内容的风险。

**思考片刻 6.15** 给出一个简单的例子，说明我们需要以这种方式修改 next。

**问题 6.16** 将大步语义应用于图 6.2 的语句，从而表明表 6.8 和 6.9 的规则产生预期结果。

**问题 6.17** 还有另一种我们未曾考虑的混合作用域规则的可能选择。为 **Bip** 的一个版本给出大步语义，该版本对变量采用 *静态作用域规则*，对过程采用 *动态作用域规则*。

**问题 6.18** 通过引用（指针）扩展 **Bip**。描述扩展的抽象语法和合适的大步语义。

# 7 参数

在本章中，我们将注意力转向参数传递。我们向 Bip 添加带单个参数的过程，并展示如何修改上一章的大步语义以处理三种参数传递方式：按引用传递、按值传递和按名传递。共同的底层编程语言将被称为 Bump。1

我们还考虑另一种现象，本可以在上一章中考虑，但通常在使用参数传递时才出现，即递归过程。

## 7.1 语言 Bump

语言 Bump 是 Bip 的一个小扩展；唯一的区别是过程始终有一个参数。我们根据参数机制的选择，考虑 Bump 的三种变体，语法有微小修改。

### 7.1.1 Bump 的语法

让我们从下一节将要考虑的 Bump 版本开始，即考虑按引用传递的版本。

```
S ::= x := a | skip | S_1; S_2 | if b then S_1 else S_2 |
while b do S | begin D_V D_P S end | call p(y)
D_V ::= var x := a; D_V | epsilon
D_P ::= proc p(var x) is S; D_P | epsilon
```

1 Bip 使用一元参数。

### 7.1.2 关于我们语义的基本假设

在整个过程中，我们将假设环境-存储模型，该模型将程序状态描述为两个映射的对：一个变量环境 env_V，取自集合

EnvV = Var U {next} -> Loc

和一个存储 sto，取自集合

Sto = Loc -> Z.

为了不使事情过于复杂，我们只考虑具有一个参数的过程。将本章给出的说明推广到具有多个参数的过程是完全简单的。

当我们声明一个过程时，需要记住形式参数的名称以建立此关联。因此，我们的过程环境应定义如下：

EnvP = Pnames -> Stm x Var x EnvV x EnvP.

这里，Var 组件表示形式参数。

鉴于过程环境集合的这一新定义，我们还需要修改过程声明的语义。

描述声明如何构建过程环境的 ->Dp 转移规则可以在表 7.1 中找到。

重要的是要注意，我们对 EnvP 的定义完全独立于我们对参数机制的选择，仅反映我们对作用域规则的选择，并且必须记住形式参数的名称。

我们的大步语义将是具有完全静态作用域规则的 Bip 大步语义版本的扩展。过程声明的规则将被更改；这一更改是统一的，适用于所有三种参数机制。

对于语句，过程调用的语义取决于我们对参数机制的选择。对于本章考虑的每种选择，我们展示如何修改过程调用的规则 [CALL-STAT-STATBSS]。所有其他转移规则保持不变。

我们语句的转移系统将采用 \((\Gamma, \rightarrow, T)\) 的形式，其中

\(\Gamma = (\text{Stm} \times \text{Sto}) \cup \text{Sto}, \quad T = \text{Sto}.\)

## 7.2 按引用传递

按引用传递参数机制在多种编程语言中已知，包括 Pascal、C、C++ 和 C#——但不包括 Java，Java 使用按值传递。

按引用传递的基本思想是形式参数是实际参数地址的引用。这意味着实际参数必须是一个变量。

以过程声明为例

```
proc p(var x) is x := x+1
```

以及随后的调用 call p(y)。调用完成后，y 的值将增加 1。这意味着形式参数 x 表示一个与 y 具有相同地址的变量。在环境-存储模型的设置下，这意味着 x 和 y 必须绑定到同一个位置。

因此，按引用传递参数机制将形式参数与实际参数的位置关联起来。

语句的新大步语义与 Bip 的不同之处仅在于一条规则，即调用规则 [CALL-RBSS]。（但请记住，过程声明的语义也如前一节所述重新定义。）

[CALL-RBSS]
\( env'_v[x \mapsto l][\text{next} \mapsto l'], env'_p \vdash \langle S, sto \rangle \to sto' \)
-----------------------------------------------
\( env_v, env_p \vdash \langle \text{call } p(y), sto \rangle \to sto' \)
where \( env_p p = (S, x, env'_v, env'_p) \),
and \( l = env_v y \)
and \( l' = env_y \text{ next} \)

表 7.2 调用按引用传递过程的转移规则

新的调用规则如表 7.2 所示。它描述了以下内容。我们首先在 \( env_p \) 下查找 \( p；以这种方式，我们找到过程主体 \( S \)、声明时已知的环境 \( env'_v \) 和 \( env'_p \) 以及形式参数 \( x \)。然后通过在 \( env_v \) 中查找来检索实际参数 \( y \) 的位置。最后，我们在声明时环境 \( env'_v \) 中执行主体 \( S \)——但我们必须记住更新它，使得 \( x \) 现在与 \( l \) 关联，\( l \) 是 \( y \) 的位置，并且下一个空闲位置是 \( env_v \) 的下一个空闲位置。

## 7.3 关于递归和非递归过程调用

表 7.2 的转移规则不允许 \( p \) 递归调用自身。在主体 \( p \) 中出现的任何 call \( p \) 都将引用某个名为 \( p \) 的其他过程。请记住，过程主体 \( S \) 正在过程环境 \( env'_p \) 中执行，该环境仅知道在 \( p \) 声明之前立即已知的过程。

考虑图 7.1 的示例语句。这里名为 \( \mathbf{f} \) 的过程包含一个过程调用 \(\mathbf{call } \mathbf{f}(z)\)。如果我们尝试使用 [CALL-RBSS] 在这种情况下找到一个转移，我们会遇到问题，因为边界条件要求名称 \( \mathbf{f} \) 必须在 \( env_p \) 中已知——事实并非如此。

**问题 7.1** (重要) 设 \( S_1 \) 表示图 7.1 中的语句，并设 \( env_v \) 和 \( env_p \) 为空环境；即，对于所有 \( x \in \mathbf{Var} \)，我们有 \( env_v x = \mathbf{undef} \)，对于所有 \( p \in \mathbf{Pnames} \)，我们有 \( env_p p = \mathbf{undef} \)。尝试为转换构建推导树

```
\( env_v, env_p \vdash \langle S_1, sto \rangle \to sto' \)。
```

仅进行到构建达到 \( \mathbf{f} \) 主体内第一次 \( \mathbf{f} \) 调用的部分为止。





begin
  var y:= 0;
  var x:=1;
  proc f(var x) is
  begin
    var z:= x-1;
    y:= y*x;
    if x > 1 then
      call f(z)
    else
      skip
    end
  y:=4;
  call f (y);
  z:= y
end

## 图 7.1 带有递归调用的 Bump 语句

幸运的是，解决方案很简单：我们为 p 添加一个绑定到 env'_p，使得 p 与调用 p 的正确版本所需的信息相关联。这在 [CALL-R-RECBSS] 中有所体现，如表 7.3 所示。

### 问题 7.2（重要）

再次考虑图 7.1 中的语句，并设 env_V 和 env_P 为空环境，但现在假设过程调用的转换规则为 [CALL-R-RECBSS]。尝试为转换 env_V, env_P |- <S1, sto> -> sto' 构建推导树。

同样，继续进行构建，直到到达 f 过程体内第一次调用 f 的部分。

这里需要注意的是，由于我们坚持对过程使用静态作用域规则，因此需要修改过程调用规则。如果我们选择了过程的动态作用域规则，则无需进行任何修改。p 过程体内的所有对 p 的调用都会自动变成递归调用。

### 片刻思考 7.3

当我们假设过程使用动态作用域规则时，为什么 p 过程体内的所有对 p 的调用总是递归调用？

[CALL-R-RECBSS]
\(\frac{env_v'[x \mapsto l][next \mapsto l'], env_v'p \vdash \langle S, sto \rangle \to sto'}{env_v, env_p \vdash \langle call \, p(y), sto \rangle \to sto'}\)
where \(env_p = (S, x, env_v', env_v'p), env_v \, y = l\)
and \(l' = env_v \, next\)
and \(env_v'p = env_v \, p[+\mapsto (S, x, env_v', env_v'p)]\)

表 7.3 允许递归调用的过程调用修订转换规则

## 7.4 按值调用

另一种众所周知的参数传递机制是按值调用。在此，Bump 的语法变为

```
S ::= x := a | skip | S_1; S_2 | if b then S_1 else S_2 |
    while b do S | begin D_V D_P S end | call p(a)
D_V ::= var x := a; D_V | \epsilon
D_P ::= proc p(x) is S; D_P | \epsilon
```

现在实际参数是一个算术表达式 a。形式参数 x 然后被视为过程体中的局部变量，在过程调用 call p(a) 中，x 的初始值是实际参数 a 的值。

以过程 proc p(x) is x := x + 1 和随后的调用 call p(y + 2) 为例。在此，我们必须先求出 y + 2 的值；该值随后成为执行 p 过程体时 x 的初始值。

过程声明的语义与按引用调用所用的语义相同。同样，对整体语义的唯一变更是修改过程调用规则。

表 7.4 包含规则的两个版本：一个版本中 p 的调用不能是递归的，另一个版本中 p 内部对 p 的所有调用都变成递归调用。

两个规则的边界条件是相同的。通过在 env_p 中查找，我们发现 p 绑定到 (S, x, env_v', env_v'p)。首先，我们必须求值实际参数 a 以获得值 v。接下来，我们找到下一个可用位置 l。该位置随后将被分配给形式参数 x。在位置 l 中，我们现在放置值 v。请注意，由于我们在此更新 next，因此无需以早先考虑过的调用规则版本中所必需的方式进一步修改 next。最后，我们可以使用声明时已知的绑定来执行过程体 S。

### 问题 7.4

表 7.4 的转换规则表明我们将形式参数视为局部变量。因此，可以在过程体内为形式参数赋予新值。我们如何改变程序状态模型，以赋予按值调用的那个版本语义，其中形式参数被视为不可变的局部常量？结果的操作语义会是什么样子？提示：首先找出如何将声明常量引入 Bump 语言。

### 问题 7.5

参数传递机制按值-结果调用介于按值调用和按引用调用之间。在此，为形式参数分配一个新位置（如按值调用的情况），并将单元内容初始化为保存实际参数的值。但是，在过程调用完成后，实际参数的位置将被更新为保存形式参数位置中找到的最终值（如按引用调用的情况）。为该参数传递机制描述一个过程调用转换规则。提示：首先，你需要就参数传递机制的语法达成一致。实际参数可以是什么？

### 问题 7.6

在 Bump 中，过程不是互相递归的（为什么？）。修改 Bump 的大步语义，使得互相递归成为可能。用一个合适的例子说明我们的想法。提示：定义环境更新表示法的扩展是个好主意，这样可以表达多个过程的绑定可以同时更新。

## 7.5 按名调用

ALGOL 60 语言（另见第 1.2.1 节）有很多需要回答的问题。它相对于当时占主导地位的编程语言 FORTRAN 是一项明显的改进。此外，ALGOL 60 是第一个其语法由无上下文文法定义的编程语言。巴克斯-瑙尔范式（BNF）以 ALGOL 60 报告的编辑者约翰·巴克斯和彼得·瑙尔（Backus and Naur, 1963）命名。各种后继语言——包括 Algol W、Algol 68、Pascal、Modula 以及最近的 Oberon——都直接基于 ALGOL 60 的思想，还有几种其他语言深受 ALGOL 家族特性的启发。

[CALL-V-BSS]
\(\frac{envv'_v [x \mapsto l][next \mapsto new l], env'_p \vdash \langle S, sto[l \mapsto v] \rangle \to sto'}{envv, envp \vdash \langle call\ p(a), sto \rangle \to sto'}\)
where \(envp\ p = (S, x, envv', envp'), envv, sto \vdash a \to_a v\) and \(l = envv\ next\)

[CALL-V-RECBSS]
\(\frac{envv'_v [x \mapsto l][next \mapsto new l], env'_p[p \mapsto (S, x, envv', envp')] \vdash \langle S, sto[l \mapsto v] \rangle \to sto'}{envv, envp \vdash \langle call\ p(a), sto \rangle \to sto'}\)
where \(envp\ p = (S, x, envv', envp'), envv, sto \vdash a \to_a v\) and \(l = envv\ next\)

表 7.4 使用按值调用的过程调用转换规则

ALGOL 60 有两种参数传递机制：按值调用和按名调用。在本节中，我们考虑按名调用，并沿着迄今所见的思路，将其形式描述推导为结构操作语义。

### 7.5.1 按名调用的非正式描述

在 ALGOL 60 报告发表时，作者无法使用形式语义的方法。如我们在第 1 章中所见，指称语义直到 20 世纪 60 年代末才出现，而结构操作语义还要近二十年才问世。因此，ALGOL 60 报告不得不求助于英语。以下是瑙尔及其同事给出的按名调用语义：

[过程调用] 的效果将等同于在执行过程 [调用] 时对程序执行以下操作的效果：过程体中任何形式 [名参数标识符] 都将被相应的实际参数所替换，如果后者是表达式则需用括号括起来，但 [出现在赋值语句左侧的表达式] 除外。通过此过程插入的标识符与过程体中已存在的其他标识符之间可能出现的冲突，将通过对所涉及的形式或局部标识符进行适当的系统性更改来避免。最后，按上述方式修改后的过程体将被插入以替代过程 [调用] 并执行。如果过程从过程体中任何 [自由] 标识符的作用域之外的位置被调用，则通过此过程体替换过程插入的标识符与在过程语句位置有效的声明标识符之间的冲突，将通过对后者标识符进行适当的系统性更改来避免。（Backus and Naur, 1963）

感到困惑了吗？让我们将按名调用引入 Bump，并以符合 ALGOL 60 报告要求的方式，为这个 20 世纪 60 年代的遗留物提供结构操作语义。

我们的抽象语法现在为

```
S ::= x := a | skip | S1; S2 | if b then S1 else S2 |
    while b do S | begin Dv Dp S end | call p(a)

Dv ::= var x := a; Dv | ε

Dp ::= proc p(name x) is S; Dp | ε
```

基本思想是，在过程调用 call p(a) 中，我们在语法上将 p 过程体内形式参数 x 的每个出现替换为实际参数 a（按照 Backus and Naur (1963) 的做法，将 a 放入括号中）。我们将此写作 S[x ← a]。请注意，这是一件



与环境和存储的更新记法完全不同。语法替换，将在稍后定义，是语句上的一个算子。通过对语句执行语法替换，我们得到一个修改后的语句，其中所有x的自由出现都被算术表达式a所替换。

因此，按名调用参数机制在语法层面建立形式参数与实际参数之间的关联，而我们之前考虑过的参数机制则在语义层面建立关联。

### 7.5.2 一个强参数机制

请注意，当我们使用按名调用作为参数机制时，可能永远不需要求实际参数的值。一个简单的例子是 proc p(name x) is skip。如果p使用按值调用，我们将不得不求实际参数的值。然而，由于我们使用按名调用，我们只需要在实际参数出现替换后的位置对其求值——在这里，形式参数在p的函数体中不存在。

另一个有趣的后果是，我们可以利用每个实际参数出现都必须单独求值这一事实。在图7.2中，我们利用这一点来计算\(\sum_{i=1}^{10} i^2\)，即前10个正整数的平方和。这里的技巧在于，形式参数temp被i*i替换。每次遍历过程findsum的主循环时，i*i都会重新求值。这种编程技术被称为Jensen装置，以其发明者、丹麦编程先驱Jørn Jensen命名。

### 7.5.3 作用域规则

我们首先必须确定是应采用静态作用域规则还是动态作用域规则。让我们再看一下Algol 60报告中的摘录：

> > 最后，如上所述修改后的过程体被插入到过程[调用]的位置并执行。如果过程从过程体中任何[自由标识符]作用域之外的位置被调用，则通过此过程体替换插入的标识符与在过程语句位置有效的标识符声明之间的冲突，将通过对后者标识符进行适当的系统性更改来避免。(Backus and Naur, 1963)

在这里，没有明确提到在过程调用执行期间哪些绑定应当生效。一方面，要求过程体被插入到调用的位置，并且

```
begin
var lo := 1;
var i := lo;
var sum := 0;
proc findsum (name term) is
    var hi := 10;
    var temp := 0;
    begin
    while not (i > hi) do
        begin
        temp := temp + term;
        i := i+1
        end
    sum := temp
    end;
call findsum (i*i)
end
```

图7.2 利用按名调用计算和\(\sum_{i=1}^{10} i^2\)

仅凭这一点本身将指示动态作用域规则。另一方面，描述还要求，任何可能出现的标识符（即过程名和变量）之间的冲突，都必须通过对调用位置可用的标识符进行系统性重命名来处理。这表明我们应该假设静态作用域规则。

与其他参数机制的情况一样，我们必须记住形式参数的名称，因此过程环境的集合定义为

**EnvP = Pnames** \(\rightarrow\) **Stm** \(\times\) **Var** \(\times\) **EnvV** \(\times\) **EnvP** 。

过程声明的规则可以在表7.5中找到。

过程调用的新规则在表7.6中给出；请注意，根据此规则，只能进行非递归调用。

### 7.5.4 定义语法替换

现在所缺少的只是一个精确的定义，说明如何用实际参数替换形式参数，即 \(S[x \mapsto a]\) 的定义。这个定义证明相当复杂。

```
[PROCBSS] \n \frac{env \vdash \langle Dp, envp[p \mapsto \langle S, x, envv, envp \rangle] \rangle \rightarrow_{Dp} envp'}{envv \vdash \langle proc p(name) x is S ; Dp, envp \rangle \rightarrow_{Dp} envp'}
```

```
[PROC-EMPTYBSS] envv \vdash \langle \epsilon, envp \rangle \rightarrow_{Dp} envp
```

**表7.5 假设完全静态作用域规则的按名调用过程声明的转换规则**

```
[CALL-NBSS] \n \frac{envv', envp' \vdash \langle S[x \mapsto a], sto \rangle \rightarrow sto'}{envv, envp \vdash \langle call p(a), sto \rangle \rightarrow sto'} \n where envp p = \langle S, x, envv', envp' \rangle
```

**表7.6 使用按名调用的过程调用转换规则**

## 算术表达式和布尔表达式

由于算术表达式和布尔表达式可能包含形式参数的出现，并且可能出现在语句中，我们首先需要为这两个语法类别定义语法替换。

基本思想很简单：\(a'[x \mapsto a]\) 是通过将 \(a'\) 中所有 \(x\) 的出现替换为 \(a\) 得到的结果，其中 \(a\) 现在被*括在括号中*。如果 \(a'\) 是变量 \(x\)，结果将是 \(a\)。如果 \(a'\) 是其他变量或数字，则不做任何更改，结果是 \(a'\)。如果 \(a'\) 是复合表达式，我们在每个直接组成部分中用 \(a\) 替换 \(x\)。换句话说，替换的定义将在 \(a'\) 的结构上是递归的，并且不依赖于 \(a\) 的结构。完整的定义可以在定义7.7中找到。

本节中的替换算子都是后缀算子：当替换作用于复合项时，我们有时会在应用替换的项周围放置竖线 \(\parallel\)。因此，\(\parallel a_1 + a_2 \parallel [y \mapsto a]\) 应该被读作将替换应用于 *整个* 表达式 \(a_1 + a_2\)。

### 定义7.7（算术表达式中的替换）

语法替换对Aexp按组合方式定义如下

```
x[y ↦ a] = \begin{cases} (a) & \text{if } x = y, \\ x & \text{if } x \neq y \end{cases}
n[y ↦ a] = n,
(a_1)[y ↦ a] = (a_1[y ↦ a])
||a_1 * a_2||[y ↦ a] = a_1[y ↦ a] * a_2[y ↦ a]
||a_1 / a_2||[y ↦ a] = a_1[y ↦ a] / a_2[y ↦ a]
||a_1 - a_2||[y ↦ a] = a_1[y ↦ a] - a_2[y ↦ a].
```

### 示例7.8

我们有

```
||(2+x) - z||[z ↦ (3+x)] = ||(2+x)||[z ↦ (3+x)] - z[z ↦ (3+x)]
= (2+x)[z ↦ (3+x)] - (3+x)
= (2+x) - (3+x).
```

### 片刻思考 7.9

||y * ((4-9) * x)|| [x ↦ (x-3)] 是什么？（应用定义！）

我们可以使用定义7.7来定义布尔表达式的语法替换。

### 定义7.10（布尔表达式中的替换）

算术表达式的语法替换对Bexp按组合方式定义如下

```
||a_1 = a_2||[y ↦ a] = a_1[y ↦ a] = a_2[y ↦ a]
(a_1)[y ↦ a] = (a_1[y ↦ a])
||a_1 < a_2||[y ↦ a] = a_1[y ↦ a] < a_2[y ↦ a]
||b_1 ∧ b_2||[y ↦ a] = b_1[y ↦ a] ∧ b_2[y ↦ a]
||¬b_1||[y ↦ a] = ¬b_1[y ↦ a].
```

## 语句和声明

我们终于来到语句中替换的定义。由于语句可以包含声明，我们还需要定义替换如何作用于声明。

这里的替换定义更为复杂，因为我们需要考虑ALGOL 60定义的以下部分：

通过对涉及的形式或局部标识符进行适当的系统性更改，将避免通过此过程插入的标识符与过程体中已存在的其他标识符之间可能出现的冲突。(Backus and Naur, 1963).

定义的这一部分旨在避免引入名称冲突。如果在过程内声明的局部变量与实际参数中出现的全局变量共享名称，则会发生名称冲突。图7.3给出了这种现象的一个例子。在这里，过程p包含一个局部声明的变量y，它与周围块中找到的变量y同名。此外，过程还包含一个局部声明的过程，其形式参数也称为x。

考虑以下示例，其中p的体是语句

```
begin
    var y := 3;
    var z := 2;
    proc q (name x) is
        begin
            y := x+2;
        end;
    z := (z+x)*y;
    call q(z)
end
```

执行替换 S[x → y+4] 的结果是什么？我们不能以天真的方式执行此替换。如果我们这样做，我们将得到

```
begin
    var y := 3;
    var z := 2;
    proc q (name x) is
        begin
            y := (y+4)+2
        end;
    z := (z+(y+4))*y;





```
begin
    var y:=2;
    proc p(name x) is
        begin
            var y := 3;
            var z := 2;
            proc q(name x) is begin y:= x+2 end;
            z := (z+x)*y;
            call q(z);
        end
    call p(y*4)
end
```

图 7.3 一个 Bump 语句，显示由于定义不正确的替换而可能发生名称冲突的位置

```
call q(z)
```

```
end
```

但这引入了一个 *名称冲突*：我们不再区分全局 y 和局部 y，并且错误地实例化了局部过程 q 的参数 x（该过程尚未被调用）。

解决此问题的办法是要求所有 *变量和参数* 必须 *唯一命名*。毕竟，重要的是变量所表示的内容。事实上，变量（和过程）根本不需要名称。我们完全可以用一个索引来指定变量，该索引描述变量出现在哪个块中。图 7.3 中最内层的 y 可以赋予索引 11（第 3 层第一个块中声明的第一个变量），而最外层的 y 将获得索引 1（最外层级别声明的第一个变量）。这种索引原则被称为 *de Bruijn 索引*，以荷兰逻辑学家 W. de Bruijn 命名。然而，在我们的处理中，我们不会采取这条路线。

当我们在语句上定义语法替换时，需要注意一些语句，即块 begin Dv Dp S end，包含声明。我们在块 begin Dv Dp S end 中将 y 替换为 a，方法是在变量声明 Dv 中将 y 替换为 a，在过程声明 $D_P$ 中将 y 替换为 a，最后在块体 $S$ 中将 $y$ 替换为 $a$。

在变量声明中将 $y$ 替换为 $a$ 包括将每个单独声明的右侧中的 $y$ 替换为 $a$。因此，这要求我们避免名称冲突——如果块包含名为 $y$ 的局部变量的声明，我们必须将这个局部 $y$ 重命名为新名称 $z$，然后在块的其余部分中将 $y$ 替换为 $z$。这种对绑定变量出现的系统性重命名在文献中称为 *alpha 转换*。

我们将在第 8.6 节中在 $\pi$-演算的背景下以及在第 12.3 节中在 $\lambda$-演算的背景下再次讨论 alpha 转换，因为名称冲突的同一问题也在这些上下文中出现。

### 定义 7.11（变量声明中的替换）

变量声明中的语法替换 **DecV** 通过归纳定义如下

\(\|\text{var } x := a'; D_V\|[y \mapsto a] = \left\{ \begin{array}{ll} \text{\textbf{var }} x := a'[y \mapsto a]; D_V[y \mapsto a] & \text{if } x \neq y \\ \text{\textbf{var }} z := a'[y \mapsto a]; D_V[y \mapsto z] & \text{if } x = y \end{array} \right.\)
\(\epsilon[y \mapsto a] = \epsilon\)

其中 $z$ 是一个新鲜变量名。

### 问题 7.12

在本节中，我们假设块中的所有变量都是两两不同的。情况未必如此。我们应如何修改定义以反映这一点？

在过程声明中将 $y$ 替换为 $a$ 也包括在每个正在声明的过程中将 $y$ 替换为 $a$，这是我们需要防止名称冲突的另一个地方：如果过程 $p$ 有一个名为 $y$ 的参数，我们 *不应* 在 $p$ 的体中执行替换。

请注意，以下定义假设替换已为语句定义；这将在下面完成。

### 定义 7.13（过程声明中的替换）

过程声明 **DecP** 中算术表达式的语法替换通过归纳定义如下

```
||proc p(name x) is S; Dp || [y -> a] = {
  proc p(name y) is S; Dp[y -> a]   if x = y
  proc p(name x) is S[y -> a]; Dp[y -> a]   if x != y
}
\epsilon[y -> a] = \epsilon.
```

我们现在终于能够为语句定义替换了。将 a 替换为 y 的定义也相当微妙；如果局部声明的变量与表达式 a 中出现的变量共享名称，我们必须重命名局部变量。然而，我们必须记住在整个块中这样做，因此块的定义中将有两个子句，具体取决于是否出现同名的局部变量。

### 定义 7.14（语句中的替换）

语句的语法替换按组合方式定义，如表 7.7 所示。

## 7.6 参数传递机制比较

在本章中，我们已经看到三种不同的参数传递机制。

按名调用的语义比按引用调用或按值调用的语义复杂得多，因为我们需要在语法层面将实际参数与形式参数关联起来，因此需要定义一种避免名称冲突的语法替换概念。

另一方面，按名调用是比另外两种更强大的参数传递机制。在按名调用下，过程调用有时会成功，而如果假设采用另外两种参数传递机制中的任何一种，则会导致运行时错误。

再考虑过程 proc p(name x) is skip。过程调用 call p(1/0) 不会导致运行时错误，因为 1/0 永远不会被求值。如果我们采用按名调用作为参数传递机制，就会发生这种情况。

此外，我们在这里考虑的是带有绑定构造的语言中出现的复杂性。编程语言绝非唯一此类语言。

| 语句 | 替换结果 |
|------|----------|
| `x:=a''` | `x:=a''[y |-> a]` |
| `skip` | `skip` |
| `S1; S2` | `S1[y |-> a]; S2[y |-> a]` |
| `if b then S1 else S2` | `if b[y |-> a] then S1[y |-> a] else S2[y |-> a]` |
| `while b do S` | `while b[y |-> a] do S[y |-> a]` |
| `begin var x := a'; Dv Dp S end` | `begin var z := a'[y |-> a] ; Dv' Dp' S' end`<br>其中 z 是新鲜的，且 Dv', Dp' 和 S' 由以下给出<br>= ||begin Dv [x |-> z] Dp [x |-> z] S[x |-> z] end||(y |-> a)<br>如果 x = y 或 x 出现在 a 中 |
| `begin var x := a'; Dv' Dp' S' end` | `begin var x := a'[y |-> a] Dv Dp S end`<br>其中 Dv', Dp' 和 S' 由以下给出<br>begin Dv' Dp' S' end<br>= ||begin Dv Dp S end||(y |-> a)<br>如果 x != y 且 x 不出现在块中 |
| `begin Dp S end` | `begin Dp [y |-> a] S[y |-> a] end` |
| `call p(a'')` | `call p(a''[y |-> a])` |

表 7.7 语句中的替换

我们从普通数学符号的领域中知道类似的例子。一个众所周知的绑定构造是积分中的微分 $dx$，例如

$$\int_0^{\frac{\pi}{2}} \sqrt{y} \sin^2 x \, dx.$$

这里，微分 $dx$ 表示我们必须对 $x$ 进行积分，且 $y$ 是一个自由变量。

绑定构造在数学中所起作用的另一个例子是谓词逻辑中的量词 $\exists$ 和 $\forall$（参见第 2.2.2 节），它们允许我们编写诸如下面的公式

$$\forall x.x + y = 4.$$

在谓词逻辑的正式处理中，公式内的所有替换定义都必须以与本章中针对按名调用所展示的完全相似的方式避免名称冲突。

### 思考片刻 7.15

举出数学、编程语言及其他领域中绑定构造的其他示例。

# 并发通信进程

在第 5 章中，我们看到了如何使用结构化操作语义来描述并行程序。并发行为被解释为单个并行组件步骤的非确定性交错，因此为了描述这一点，我们采用小步语义。

然而，第 5 章中考虑的语言构造仅允许并行组件通过读取和修改共享变量的值进行通信。在本章中，我们将探讨并发进程之间通信的其他范式。

我们将在第 8.1 节中考虑的第一种语言非常类似于进程演算 CSP (Hoare, 1988) 和 CCS (Milner, 1989)。后续章节中考虑的语言都是这种语言的变体。

本章第 8.5 节专门介绍并发进程行为等价性领域，特别是双模拟的概念。

CSP 和 CCS 是进程演算的早期示例，双模拟等价的概念在这里变得突出。进程演算是一种旨在能够描述和推理并发进程行为的简单记法。本章的最后一节描述了一种更新且非常重要的进程演算，它催生了大量研究。这种进程演算，即 $\pi$-演算，是一种富有表现力且简单的进程演算，允许描述诸如引用和引用传递等现象。

## 8.1 基于通道的通信 – Cab

我们首先扩展 Bump，添加通过通道进行通信的并发进程——由此产生的语言称为 Cab。





一个程序现在由一组并行进程（即语句）组成，这些进程可以使用通道进行通信。进程可以使用通道发送或接收值。

Cab的语法范畴包括Bims的语法范畴，以及程序范畴Proc和通道范畴Channels。我们令元变量c遍历Channels的元素，令p遍历Proc。

Cab的抽象语法扩展了Bims的抽象语法，如下所示：

```
p ::= par(S1, ..., Sn)
S ::= ... | c?x | c!a
```

这里，我们假设在并行组成par(S1, ..., Sn)中，任意两个并行组件Si和Sj（其中1 <= i, j <= k且i != j）是变量独立的。由此我们的意思是，一个组件中的任何变量都不出现在另一个组件中。这将确保并行组件可以相互不干扰地执行。

还要注意，语法允许我们表达任意数量进程的并行组成。

针对基于通道的通信，有两条新语句：c?x表示在通道c上接收一个值并将其绑定到x；c!a表示将算术表达式a的值发送到通道c上。

## 8.2 全局行为与局部行为

在以下各节中，我们将描述Cab的变体及其语义。所有语义共有的是一种两级的操作语义观点，这与我们选择的通信方式完全无关。

理解两级语义最简单的方法或许是借用化学领域的隐喻。程序可以被视为一种“溶液”，由“分子”组成，这些分子通过会合进行反应。2 这种化学隐喻最初由Gerard Berry和Gerard Boudol在其关于所谓化学抽象机（Chemical Abstract Machine）的工作中提出（Berry and Boudol, 1992），以下叙述受其工作中核心思想的启发。

因此，我们可以考虑两个行为层次。

局部行为：在局部层面，我们描述单个进程（即“分子”）的行为。当分子的行为与其他分子无关时，该分子表现出局部（分子）行为。这里，仅影响单个分子。

**全局行为：** 在全局层面，我们描述进程之间的交互。当分子（进程）与另一个分子“反应”时，该分子表现出全局行为；“溶液”发生变化。这里，影响多个分子。

为了不使表述复杂化，我们这里将回到程序状态的简单模型，即我们考虑状态 $s : \mathbf{Var} \rightarrow \mathbb{Z}$。

## 8.3 Cab中的同步通信

我们的第一套语义使用*同步通信*——参与通信的两个进程都必须准备好进行交换。换句话说，进程$p_1$和$p_2$之间的通信可以发生，条件是$p_1$能够在通道$c$上发送一个值$v$，且$p_2$能够在通道$c$上接收一个值。这称为*会合*。

### 8.3.1 局部行为

在我们的局部层面转换系统$(\Gamma_l, \Rightarrow, T)$中，配置集定义为$\Gamma_l = (\mathbf{Stm} \times \mathbf{States}) \cup \mathbf{States}$，终端配置由$T = (\mathbf{Stm} \times \mathbf{States}) \cup \mathbf{States}$给出。

与**Bims**一样，我们的转换形式为$\langle S, s \rangle \Rightarrow_l \langle S', s' \rangle$和$(S, s) \Rightarrow_l s'$。定义$\Rightarrow_l$的规则如表8.1所示，与**Bims**的小步语义规则完全相似。

### 8.3.2 全局行为——程序语义

我们现在几乎准备好描述全局层面的行为了，包括会合。如上所述，当两个进程同意使用通道交换值时，就会发生会合。因此，我们的语义必须能够描述单个进程的通信能力。

### *功能语义*

**定义8.1（标记转换系统）** 标记转换系统是一个三元组$\mathcal{G} = (\Gamma, A, \stackrel{\alpha}{\rightarrow})$，其中$\Gamma$是一组*配置*，$A$是一组标签，$\rightarrow \subseteq \Gamma \times A \times \Gamma$是标记转换关系。只要\((\gamma_1, a, \gamma_2) \in \rightarrow$，我们就写作$\gamma_1 \xrightarrow{a} \gamma_2$。

| 规则 | 转换 | 条件 |
| :--- | :--- | :--- |
| [ASSL-LSSS] | $\langle x := a, s \rangle \Rightarrow_t s[x \mapsto v]$ | 其中 $s \vdash a \rightarrow_a v$ |
| [SKIPL-SSS] | $\langle \mathsf{skip}, s \rangle \Rightarrow_t s$ | |
| [COMP-1L-SSS] | $\frac{\langle S_1, s \rangle \Rightarrow_t \langle S'_1, s' \rangle}{\langle S_1; S_2, s \rangle \Rightarrow_t \langle S'_1; S_2, s' \rangle}$ | |
| [COMP-2L-SSS] | $\frac{\langle S_1, s \rangle \Rightarrow_t s'}{\langle S_1; S_2, s \rangle \Rightarrow_t \langle S_2, s' \rangle}$ | |
| [IF-TRUEL-SSS] | $(\mathsf{if}\ b\ \mathsf{then}\ S_1\ \mathsf{else}\ S_2, s) \Rightarrow_t \langle S_1, s \rangle$ | 如果 $\mathcal{B}[b]s = \mathsf{tt}$ |
| [IF-FALSEL-SSS] | $(\mathsf{if}\ b\ \mathsf{then}\ S_1\ \mathsf{else}\ S_2, s) \Rightarrow_t \langle S_2, s \rangle$ | 如果 $\mathcal{B}[b]s = \mathsf{ff}$ |
| [WHILEL-SSS] | $\langle \mathsf{while}\ b\ \mathsf{do}\ S, s \rangle \Rightarrow_t (\mathsf{if}\ b\ \mathsf{then}\ (S;\mathsf{while}\ b\ \mathsf{do}\ S)\ \mathsf{else}\ \mathsf{skip}, s)$ | |

表8.1 定义局部转换的转换规则

**问题8.2（重要）** 有限状态自动机和下推自动机可以被视为标记转换系统。为什么？配置和转换关系是什么？

在我们的功能语义中，标记转换语义在标记转换系统$(\Gamma_c, A, \xrightarrow{})$中给出。标签集是$A = \mathbf{Channels} \times \mathbb{Z}$；因此这里一个标签表示一个通信能力。我们的配置是$\Gamma_c = (\mathsf{Stm} \times \mathbf{States}) \cup \mathbf{States}$，转换形式为$\langle S, s \rangle \xrightarrow{c!v} \langle S', s' \rangle$和$\langle S, s \rangle \xrightarrow{c?v} \langle S', s' \rangle$。

我们应将$\langle S, s \rangle \xrightarrow{c?v} \langle S', s' \rangle$读作：‘从配置$\langle S, s \rangle$我们可以通过在通道$c$上接收值$v$到达配置$\langle S', s' \rangle$。’同样，我们应将$\langle S, s \rangle \xrightarrow{c!v} \langle S', s' \rangle$读作：‘从配置$\langle S, s \rangle$我们可以通过在通道$c$上发送值$v$到达配置$\langle S', s' \rangle$。’

| 规则 | 转换 | 条件 |
| :--- | :--- | :--- |
| [INPUT-C-sss] | $\langle c?x.S, s \rangle \xrightarrow{c?v} \langle \text{skip}, s[x \mapsto v] \rangle$ | 对所有 $v \in \mathbb{Z}$ |
| [OUTPUT-C-sss] | $\langle c!a.S, s \rangle \xrightarrow{c!v} \langle \text{skip}, s \rangle$ | 其中 $s \vdash a \rightarrow_a v$ |
| [COMP-C-sss] | $\frac{\langle S_1, s \rangle \xrightarrow{\alpha} \langle S'_1, s' \rangle}{\langle S_1; S_2, s \rangle \xrightarrow{\alpha} \langle S'_1; S_2, s' \rangle}$ | 其中 $\alpha \in \{c?v, c!v\}$ |

表8.2 定义功能语义的规则

定义$\rightarrow$的规则如表8.2所示。我们现在介绍最重要规则的内容。

公理[INPUT-C-sss]应读作：准备好接收值的进程将接受任意值。输出公理[OUTPUT-C-sss]指出，准备好发送特定值的进程可以执行此操作。该值通过求算术表达式$a$得到。

**问题8.3** 证明，如果$\langle S, s \rangle \xrightarrow{c!v} \langle S, s' \rangle$，则有$s = s'$。换句话说，状态不会因为提供了一个能力而改变。

### 定义会合的规则

我们现在可以描述全局语义；这里，我们将并行组件的系统视为一种‘溶液’，其中的‘分子’可能相互作用。

我们的程序转换系统是$\langle \Gamma_g, T_g, \Rightarrow_g \rangle$，旨在捕捉通信如何发生。我们的通信要么是Proc $\times$ States的元素——起始配置——要是形式为$\{|S_1, \dots, S_n|\}$的‘溶液配置’，其中‘溶液’中的每个‘分子’$S_i$都是一个进程。

更准确地说，令$\mathcal{M}(\text{Stm})$表示所有语句的$多重集^3$的集合。因此，我们有$\Gamma_g = (\text{Proc} \times \text{States}) \cup \mathcal{M}(\text{Stm})$和$T_g = \{\emptyset\} \times \text{States}$。转换关系$\Rightarrow_g$由表8.3中的转换规则定义。请注意，在规则[COMMG-C-sss]中，我们不要求并行组件$\langle S_j, s \rangle$的索引$i$小于$j$，只要求它们不同；如果两个组件具备适当的能力，则可以在任何两个组件之间双向通信。

3 多重集是元素可以出现多次的集合。一个示例是$\{\{1, 1, 2, 3, 5, 2\}\}$——这与多重集$\{\{1, 2, 3, 5\}\}$不同。





| 规则 | 定义 |
|---|---|
| [START-G-SS] | (par(S1, ..., Sn), s) =>_g ((S1, ..., Sn|_s), s) |
| [LOCAL-1G-SSS] | ((S1, s) =>_1 (S1', s')) / ((| ..., S1, ..., |, s) =>_g ((| ..., S1', ..., |, s')) |
| [LOCAL-2G-SSS] | ((S1, s) =>_1 s') / ((| ..., S1, ..., |, s) =>_g ((| ..., |, s')) |
| [COMM-G-SS] | ((S1, s) =>_1^c (S1', s'), (Sj, s) =>_j^c (Sj', s)) / ((| ..., S1, ..., Sj, ..., |, s) =>_g ((| ..., S1', ..., Sj', ..., |, s')) |

表 8.3 同步通信：全局层的转换规则

## 问题 8.4 设语句 S1、S2 和 S3 如下给出

```
S1 : x1 := 1;
   c?x2;
   if x1 = x2 then x1 := x1 + 1;
        a!x1
   else x2 := x2 + 1;
        b!x2

S2 : z1 := 5;
   z2 := 1;
   c!z2

S3 : r := 7;
   c!r + 2;
   a?r
```

找出从状态 s 开始的 par(S1, S2, S3) 的所有计算步骤，其中 sx1 = sx2 = sr = sz1 = sz2 = 0。

从本节及后续章节的语义可以看出，并行程序通常是非确定性的，因此，即使在已知程序会终止的环境下，也会存在复杂性：对于给定的初始状态和给定的语句，可能存在多个最终状态。

## 8.4 其他通信模型

文献中描述了若干其他通信进程模型；本节专门介绍其中一些。

### 8.4.1 异步 Cab

在会合中，参与通信的进程必须在通信时 *同步*。然而，可以设想另一种通信方式，即 *异步* 并发，其中进程仍通过通道进行通信，但将值发送到一个 *介质* 中，消息在被接收前可以无限期地驻留其中。

我们可以说，介质是集合 Media 的一个元素，而该集合是一个抽象数据类型，具有以下操作：

- put : Z × Channels × Media → Media
- get : Channels × Media → Z
- remove : Channels × Media → Media
- isempty : Channels × Media → {t, f}.

我们可以将介质视为一组“等候室”，每个通道对应一个（或者视为一个单一的等候室，其中每个值都标记有通道）。输出将一个值放入等候室；输入从等候室中检索一个值。这些操作的预期工作方式如下：

- put(v, c, m) 将值 v 放置在介质 m 的通道 c 上
- get(c, m) 从介质 m 的通道 c 读取一个值
- remove(c, m) 从介质 m 中移除一个值并将其放置在通道 c 上
- isempty(c, m) 当且仅当介质 m 在通道 c 上不包含任何值时返回 t

介质通常实现为队列，在这种情况下，上述操作只是队列上的相应操作。

在我们的语义中，本地层与全局层之间的连接现在受到影响，因为我们对通信能力的理解变得不同了。

### *异步通信能力*

在以下内容中，我们将假设我们的介质具有无限容量，即它可以包含任意多个值。

| 规则 | 定义 |
|---|---|
| [INPUT_L-SSS] | \langle c?x, s, m \rangle \xrightarrow{c?x} \langle skip, s[x \to v], remove(c, m) \rangle if isempty(c, m) = f and v = get(c, m) |
| [OUTPUT_L-SSS] | \langle c!a, s, m \rangle \xrightarrow{c!v} \langle skip, s, put(v, c, m) \rangle where s + a \to_a v |
| [COMPL_L-SSS] | \frac{\langle S_1, s, m \rangle \xrightarrow{a} \langle S_1', s', m' \rangle}{\langle S_1; S_2, s, m \rangle \xrightarrow{a} \langle S_1'; S_2, s', m' \rangle} where \alpha \in \{c?cv, c!v\} |

表 8.4 异步通信：通信能力

我们的转换系统是 \((\Gamma_c, T, \rightarrow_c)\)，其中 \(\Gamma_c = \text{Stm} \times \text{States} \times \text{Media}\)，转换形式如下

\(\langle S, s, m \rangle \xrightarrow{c^{?v}} \langle S', s', m' \rangle\)

和

\(\langle S, s, m \rangle \xrightarrow{c^{!v}} \langle S', s', m' \rangle\)

定义 \(\rightarrow_c\) 的规则在表 8.4 中给出。

### 全局层

全局层转换规则的唯一变化是由于现在涉及一个介质。令 \(m_0\) 表示空介质。参见表 8.5。

### 问题 8.5 找出从 par(S1, S2, S2) 开始的所有转换，如问题 8.4 所定义，现在假设为异步通信。首先假设介质 m 是一个队列。然后重复此练习，这次假设介质是一个栈。

### 问题 8.6 为异步通信定义一个操作语义，其中介质的容量是有界的。

| 规则 | 定义 |
|---|---|
| [startg] | (par(S1,...,Sn),s) =>g ({S1,...,Sn},s,m0) |
| [LOCAL-1G-SSS] | (S1,s) =>t (S1',s')   (<... S1 ...>,s,m) =>g (<... S1' ...>,s',m) |
| [LOCAL-2G-SSS] | (<S1,s> => s'   (<... S1 ...>,s,m) =>g (<... >,s',m) |
| [COMM-1G-SSS] | (S1,s,m) <=>t (S1',s',m')   (<... S1 ...>,s,m) =>g (<... S1' ...>,s',m') |
| [COMM-2G-SSS] | (S1,s,m) <=>t (S1',s',m')   (<... S1 ...>,s,m) =>g (<... S1' ...>,s',m') |

表 8.5 异步通信：全局层

### 8.4.2 隐式并行

Cab 中的并发模型并没有什么神圣不可侵犯之处。同样可以设想一种略有不同的语言 Pif，其语法是 Bins 的以下扩展：

```
S ::= ... | fork(S1)
```

新语句 fork(S) 表示创建一个新的并行组件 S。这种并发理解可以在许多编程语言中找到，包括 C 和函数语言 Concurrent ML (Reppy, 1992)，也类似于 Unix 中使用的进程 fork 概念。

在这种环境下，可以设想同步和异步两种通信版本。在两种情况下，我们只需修改全局层的语义。在两种情况下，我们都用以下规则替换规则 [STARTG]

```
{{fork(S1); S2 ... }} =>g {{S2,S1,...}}
```

在此规则中，并行组件 fork(S1); S2 转变为两个并行组件，其中一个继续执行语句 S2，另一个继续执行新 fork 的语句 S1。

4 通过 fork 引入的并行。

### 问题 8.7 找出从 fork(S1); (fork(S2); S3) 和从 fork(S1; (fork(S2); S3)) 的所有转换，其中 S1、S2 和 S3 又如问题 8.4 所定义，

## 8.5 双模拟等价

在第 5 章中，我们在 Bims 的环境下引入了语义等价的概念。我们应该如何在本章的环境下定义语义等价？我们选择与定义 2.16 和 5.6 所采用的不同的方法。这些定义的核心假设是只有终止计算才感兴趣；如果两个语句在任何初始状态下都导致相同的最终状态，则它们在语义上是等价的。

然而，并行程序通常不应该终止。操作系统和控制软件是 _响应式系统_ 的示例，即高度并行的、与环境交互且不应该终止的系统。

通信能力是我们修订后的语义等价定义的关键。如果说两个程序 _始终_ 具有相同的通信能力，那么它们表现出相同的行为，这似乎是合理的——也就是说，每当两个等价程序使用了相同的通信能力时，它们仍然保持等价。

**定义 8.8** 设 \((\Gamma, A, \xrightarrow{a})\) 为一个带标签的转换系统。_双模拟_ 是一个关系 \(R \subseteq \Gamma \times \Gamma\)，满足以下条件。如果 \(xRy\)，则对于所有 \(a \in A\)，我们有以下情况。

- 如果 \(x \xrightarrow{a} x'\)，则存在一个 \(y'\) 使得 \(y \xrightarrow{a} y'\) 且 \(x'Ry'\)。
- 如果 \(y \xrightarrow{a} y'\)，则存在一个 \(x'\) 使得 \(x \xrightarrow{a} x'\) 且 \(x'Ry'\)。

如果对于 \(\Gamma\) 上的某个双模拟 \(R\) 有 \(xRy\)，则我们说 \(x\) 和 \(y\) 是双模拟的，并写作 \(x \sim y\)。

这个定义告诉我们，如果我们能找到一个“表现良好”的关系，使得后继配置可以保持在其中，那么两个程序就是等价的。

**问题 8.9** 证明 \(\sim\) 是一个等价关系。提示：这里需要两个辅助定义：如果 \(R\) 是 \(\Gamma\) 上的一个二元关系，则其逆关系 \(R^{-1}\) 定义为 \(R^{-1} = \{(y, x) | xRy\}\)。如果 \(R_1\) 和 \(R_2\) 是 \(\Gamma\) 上的二元关系，我们定义它们的复合为 \(R_1 \circ R_2 = \{(x, z) | \exists y : xRy, yRz\}\)。现在只需（为什么？）证明以下内容

- 恒等关系是一个双模拟。
- 如果 \(R\) 是一个双模拟，那么 \(R^{-1}\) 也是。
- 如果 \(R_1\) 和 \(R_2\) 是双模拟，那么 \(R_1 \circ R_2\) 也是。





## 8.6 作为数据的通道 – $\pi$-演算

在本节中，我们简要介绍 $\pi$-演算。这是一种用于并发的非常不同的语言，其中通道名称是一等公民值。

### 8.6.1 引用的进程演算

如果在通信中发送的不仅仅是简单值，还包括通道名称，会怎样？$\pi$-演算由罗宾·米尔纳、约阿希姆·帕罗和大卫·沃克（Milner et al., 1992a,b）提出，作为一种允许 precisely that 的进程演算。由此产生的演算允许人们表达和推理那些通信模式可能动态变化的并发系统的行为，即进程在交互过程中其互连可以改变的进程。下面是一个非常简单的例子。

Alice 可以访问资源 $R$，它可以是，例如，一个物理设备或程序库。她可以通过在通道 $r$ 上与 $R$ 通信来使用 $R$。假设 Alice 希望让 Bob 也能使用该资源。她有一个用于与 Bob 通信的通道 $b$。Alice 在该通道上输出名称 $r$，Bob 然后可以使用该通道向 $R$ 发送请求（其名称为 $d$）。作为转移，在 $\pi$-演算中表示如下：

```
$\overline{b}.A_1 \mid b(x).\overline{x}d.B_1 \mid R \xrightarrow{\tau} A_1 \mid \overline{x}d.B_1 \mid R.$
```

这里，$r$ 被以两种不同的方式使用。首先，$r$ 被视为在 Alice 和 Bob 之间传输的数据对象的名称。接下来，$r$ 被视为与 $R$ 通信所使用的通信通道的名称。

引用传递的概念在通信环境中有许多对应物——不仅限于计算机参与的情况。例如，电话通话的主题可能是一个电话号码。

事实上，引用传递的概念非常通用，$\pi$-演算的各种版本已被成功用于描述多种多样的现象，例如面向对象程序（Sangiorgi, 1998; Walker, 1991）、加密协议（Abadi and Gordon, 1999）、生化过程（Regev et al., 2001）以及人类组织中的工作流程（Puhlmann and Weske, 2005）。

### 8.6.2 语法

$\pi$-演算有两个语法范畴：

- *进程*的语法范畴 **进程**，其中 \(P \in \mathbf{进程}$（有时我们也使用 $Q$ 作为进程的元变量）
- 名称的语法范畴，其中 \(n, x, c \in \mathbf{名称}$；我们假设 **名称** 是一个可数无穷集\(^5\)

构成规则如下

```
P ::= (\(\nu n\))P_1 | P_1 | P_2 | \overline{x}y.P_1 | x(y).P_1
| if x_1 = x_2 then P_1 | if x_1 \neq x_2 then P_1 | !P_1 | 0
```

这些构造的直观解释如下。*限制*构造 $(\nu n)$ 声明一个新名称 $n$，其作用域为 $P_1$。$P_1 \mid P_2$ 是进程 $P_1$ 和 $P_2$ 的*并行组合*。进程 $\overline{x}y.P_1$ 在名为 $x$ 的通道上输出名称 $y$ 并继续作为 $P_1$，而进程 $x(y).P_1$ 在通道 $x$ 上输入一个名称，并用它在随后的 $P_1$ 中实例化 $y$。我们有两个名称相等性测试。在 $\text{if } x_1 = x_2 \text{ then } P_1$ 中，如果 $x_1$ 和 $x_2$ 是相同的名称，则执行 $P_1$，否则进程终止。在 $\text{if } x_1 \neq x_2 \text{ then } P_1$ 中，只有当 $x_1$ 和 $x_2$ 是不同的名称时，才执行 $P_1$。最后，*复制*构造 $!P_1$ 表示一个可以始终启动进程 $P_1$ 的新副本的进程。$\mathbf{0}$ 进程无法执行任何操作。

请注意，在 $\pi$-演算中，没有变量赋值、没有循环和没有顺序组合。进程只能传递名称。另一方面，名称现在是一个非常通用的概念；名称可以代表通道或变量。事实证明，这种看似受限的名称传递设置实际上是非常强大的。要看到这一点，请记住，我们不需要物理上转移资源（例如第 8.6.1 节中的 $R$）来使其他人能够使用它——转移资源的“钥匙”就足够了。

\(^5\) 如果集合 $M$ 是无穷的，并且存在 $M$ 与自然数之间的双射 \(f : M \to \mathbb{N}\)，则称 $M$ 为*可数无穷*。

这一观察已被精确化，并帮助确立了关于 $\pi$-演算的第一个主要结果之一，即可以通过编码使用它来实现 $\lambda$-演算（Milner, 1992）。

### 8.6.3 一个微小示例

这是一个包含三个并行组件的微小 $\pi$-演算进程 $P$：

```
\((\nu a)(\overline{a}.0 \mid a(w).\overline{w}.0) \mid (\nu d)x(z).\overline{z}d.0.\) (8.1)
```

请注意，限制构造如何描述名称的作用域。

- 三个组件都知道名称 $x$ 和 $e$；这些名称不在任何限制的作用域下，据说在 $P$ 中是*自由*的。
- 组件 $P_1$ 和 $P_2$ 都知道名称 $a$，并且 $a$ 据说在 $P_1 \mid P_2$ 中是*绑定*的。
- 组件 $P_3$ 知道 $d$；$d$ 在 $P_3$ 中是绑定的。

进程 $P$ 可以通过通道 $x$ 进行通信；在此次通信后，$P_1$ 变为空进程并应消失。另一方面，$P_3$ 现在知道名称 $a$，并且由于 $z$ 实例化为 $a$，$P_3$ 可以在通道 $a$ 上发送 $d$。换句话说，$x$ 的*作用域*作为*通信的结果*被扩展。$\pi$-演算的语义必须能够表达这种现象，这被称为*作用域外溢*。

### 8.6.4 自由名称和绑定名称

我们看到，$\pi$-演算中有两个绑定构造，即输入前缀 $x(y).P$ 和限制构造 $(\nu x)P$。两者都在延续 $P$ 中绑定名称 $x$。

基于这一观察，我们可以使自由名称和绑定名称的概念精确化。

### 定义 8.10 进程 $P$ 的自由名称集归纳定义如下

```
fn((νx)P₁) = fn(P₁) \ {x}
fn(P₁ | P₂) = fn(P₁) ∪ fn(P₂)
fn(\overline{x}y.P₁) = {x, y} ∪ fn(P₁)
fn(x(y).P₁) = {x} ∪ fn(P₁) \ {y}
fn(if x₁ = x₂ then P₁) = {x₁, x₂} ∪ fn(P₁)
fn(if x₁ ≠ x₂ then P₁) = {x₁, x₂} ∪ fn(P₁),
fn(!P₁) = fn(P₁).
fn(0) = ∅
```

### 定义 8.11 进程 $P$ 的绑定名称集归纳定义如下

```
bn((νx)P₁) = bn(P₁) ∪ {x}
bn(P₁ | P₂) = bn(P₁) ∪ bn(P₂)
bn(\overline{x}y.P₁) = bn(P₁)
bn(x(y).P₁) = {y} ∪ bn(P₁)
bn(if x₁ = x₂ then P₁) = bn(P₁)
bn(if x₁ ≠ x₂ then P₁) = bn(P₁)
bn(!P₁) = bn(P₁).
bn(0) = ∅
```

### 思考片刻 8.12 使用定义检查 $e$ 在 (8.1) 中的 $P$ 中是自由的，且 $a$ 是绑定的。

请注意，一个名称可以在同一个进程中既是自由的又是绑定的！另一个例子说明了这一点：

$\underline{x(y).(\overline{z}z.\mathbf{0} \mid b(w).\mathbf{0})}_{P_1} \quad \underline{(\nu b)\overline{x}b.\mathbf{0}}_{P_2}.$ (8.2)

这里，名称 $b$ 在 $P_1$ 中是自由的，在 $P_2$ 中是绑定的；显然，这两个名称出现应该被视为引用不同的通道。我们不希望以下内容成为 $x$ 通道上通信的结果：

$(\overline{b}z.\mathbf{0} \mid b(w).\mathbf{0}),$ (8.3)

因为否则我们就可以在 $b$ 通道上进行通信。

### 思考片刻 8.13 为什么自由名称和绑定名称的定义告诉我们 $b$ 既是自由的又是绑定的？





我们需要处理这个现象，它被称为 *作用域侵入*。我们的解决方案是 *重命名* $b$ 的绑定出现为另一个不同的名称，这将消除混淆。注意与第 7.5 节中按名调用处理中名称冲突的处理的相似之处。如果我们将绑定的 $b$ 重命名为 $d$，它在 (8.2) 中任何地方都不出现，因此是一个 *新鲜名称*，我们得到

$$ \underbrace{x(y).(\bar{y}z.\mathbf{0} \mid b(w).\mathbf{0})}_{P_1} \mid \underbrace{(\nu d)\bar{d}d.\mathbf{0}}_{P_2}. \quad (8.4) $$

在沿名为 $x$ 的信道进行通信后，得到的进程是

$$ (\nu d)(\bar{d}z.\mathbf{0} \mid b(w).\mathbf{0}), \quad (8.5) $$

它不能进行通信。这种对绑定名称的系统性重命名称为 *α 转换*。我们将在第 12 章再次讨论此问题，届时我们将在 $\lambda$-演算的处理中引入相同的概念（该概念最初正是在此产生）。如果进程 $P_1$ 可以通过对某些绑定名称（可能一个也没有）的系统性重命名从进程 $P_2$ 得到，我们写作 $P_1 \equiv_\alpha P_2$。

### 8.6.5 结构一致性

我们在表 8.6 中引入结构一致性的概念。这不是行为等价；相反，正如名称所暗示的，其目的是定义哪些进程具有“相同的结构”。

第一条规则 [ALPHA_STR] 描述，α-可转换的进程必须被视为具有相同的结构。

公理 [PAR-COMMUTE_STR] 和 [PAR-ASSOC_STR] 合起来告诉我们，并行组合的顺序无关紧要，而 [PAR-ABSORB_STR] 告诉我们空的并行组件无关紧要。

从代数的角度来看，这三个公理告诉我们，进程集在并行组合下形成一个 *带吸收律的交换半群*，其中 $\equiv$ 用于识别项。从并行编程的角度来看，这三个公理告诉我们，一个进程可以被视为“分子”的“溶液”，类似于化学抽象机（Berry and Boudol, 1992）中并行系统的看法。

公理 [RES-ABSORB_STR] 和 [RES-COMMUTE_STR] 告诉我们，对空进程的限制可以省略，且连续限制的顺序无关紧要。

两个核心公理是 [REPLICATE_STR] 和 [EXTEND_STR]。复制规则 [REPLICATE_STR] 告诉我们，复制进程 $!P$ 应该被视为

| 规则 | 表达式 |
| :--- | :--- |
| [ALPHA_STR] | $\frac{P_1 =_a P_2}{P_1 \equiv P_2}$ |
| [PAR-COMMUTE_STR] | $P_1 \mid P_2 \equiv P_2 \mid P_1$ |
| [PAR-ASSOC_STR] | $P_1 \mid (P_2 \mid P_3) \equiv (P_1 \mid P_2) \mid P_3$ |
| [PAR-ABSORB_STR] | $P_1 \mid \mathbf{0} \equiv P_1$ |
| [RES-ABSORB_STR] | $(\nu x)\mathbf{0} \equiv \mathbf{0}$ |
| [RES-COMMUTE_STR] | $(\nu x)(\nu y)P \equiv (\nu y)(\nu x)P$ |
| [RES-IF_STR] | $(\nu x)(\text{if } x = y \text{ then } P_1) \equiv \text{if } x = y \text{ then } (\nu x)P_1$, if $x \neq y$ |
| [RES-IFNOT_STR] | $(\nu x)(\text{if } x \neq y \text{ then } P_1) \equiv \text{if } x \neq y \text{ then } (\nu x)P_1$, if $x \neq y$ |
| [REPLICATE_STR] | $!P_1 \equiv P_1 \mid !P_1$ |
| [EXTEND_STR] | $((\nu x)P_1) \mid P_2 \equiv (\nu x)(P_1 \mid P_2)$ if $x \notin \text{fn}(P_2)$ |
| [REFLEX_STR] | $P_1 \equiv P_1$ |
| [SYMM_STR] | $\frac{P_1 \equiv P_2}{P_2 \equiv P_1}$ |
| [TRANS_STR] | $\frac{P_1 \equiv P_2 \quad P_2 \equiv P_3}{P_1 \equiv P_3}$ |
| [MATCH-CONG_STR] | $\frac{P_1 \equiv P_1'}{\text{if } x = y \text{ then } P_1 \equiv \text{if } x = y \text{ then } P_1'}$ |
| [MISMATCH-CONG_STR] | $\frac{P_1 \equiv P_1'}{\text{if } x \neq y \text{ then } P_1 \equiv \text{if } x \neq y \text{ then } P_1'}$ |
| [PAR-CONG_STR] | $\frac{P_1 \equiv P_2}{P \mid P_1 \equiv P \mid P_2}$ |
| [NEW-CONG_STR] | $\frac{P_1 \equiv P_2}{(\nu x)P_1 \equiv (\nu x)P_2}$ |
| [REPLICATE-CONG_STR] | $\frac{P_1 \equiv P_2}{!P_1 \equiv !P_2}$ |

与进程 $P \mid !P$ 相同，其中 $P$ 的一个出现作为独立的并行组件存在。[EXTEND_STR] 告诉我们，绑定名称的作用域可以扩展而不会造成任何危害。其余规则定义了 $\equiv$ 的封闭属性。规则 [REFLEX_STR]、[SYMM_STR] 和 [TRANS_STR] 表明结构一致性是一个等价关系（定义 2.16），而其余规则（从 [PAR-CONG_STR] 开始）合起来表明结构一致性是并行组合、限制和复制的兼容关系，即被 $\pi$-演算的这些构造所保留。

### 8.6.6 语义

我们现在拥有介绍 $\pi$-演算语义所需的一切。事实上，我们介绍两种语义：归约语义，它简单但无法描述通信能力；以及本章其他地方见过的标记语义。

在我们的两种语义中，我们写 $P\{y/x\}$ 表示 $P$，其中所有自由出现的名称 $x$ 都被名称 $y$ 替换，且不会发生自由出现和绑定出现的 $y$ 之间的名称冲突。

**问题 8.14** 给出替换操作 $P\{y/x\}$ 的归纳定义。

### 归约语义

在归约语义中，配置只是来自 **进程集** 的进程项。转换形式为 $P \rightarrow P'$，我们称这样的转换为 *归约*。

表 8.7 的规则定义了归约关系。[COMMRED] 告诉我们，在信道 $z$ 上的通信中，输出名称 $y$ 被接收，输入名称 $x$ 被实例化为它。[PARRED] 告诉我们，如果一个并行组件可以归约，那么整个系统也可以。[RESRED] 告诉我们，允许在名称的作用域内进行归约。规则 [MATCHRED] 和 [MISMATCHRED] 描述条件进程何时可以继续。最后，[STRRED] 告诉我们，具有相同结构的进程也具有相同的归约。正是 [STRRED] 与公理 [EXTEND_STR] 的共同使用，将使我们能够描述作用域挤出。

现在很容易解释进程 (8.1) 的行为。首先，由于 $a \notin \text{fn}((\nu d)x(z).\overline{z}d.0)$，我们可以使用 [EXTEND_STR]，然后是 [SYMM_STR] 和 [PAR-CONG_STR]，得到

$(\nu a)(\overline{a}a.0 \mid a(w).\overline{w}e.0) \mid (\nu d)x(z).\overline{z}d.0 \equiv (\nu a)(\overline{a}a.0 \mid (\nu d)x(z).\overline{z}d.0 \mid a(w).\overline{w}e.0).$

| 规则 | 表达式 |
| :--- | :--- |
| [COMMRED] | \(\overline{z}y.P_1 \mid z(x).P_2 \rightarrow P_1 \mid P_2\{y/x\}\) |
| [PARRED] | \(\frac{P_1 \rightarrow P'_1}{P_1 \mid P \rightarrow P'_1 \mid P}\) |
| [RESRED] | \(\frac{P_1 \rightarrow P'_1}{(\nu x)P_1 \rightarrow (\nu x)P'_1}\) |
| [STRRED] | \(\frac{P_1 \equiv Q_1 \quad Q_1 \rightarrow Q'_1 \quad Q'_1 \equiv P'_1}{P_1 \rightarrow P'_1}\) |
| [MATCHRED] | \(\text{if } x=x \text{ then } P_1 \rightarrow P_1\) |
| [MISMATCHRED] | \(\text{if } x \neq y \text{ then } P_1 \rightarrow P_1\) |

### 表 8.7 \(\pi\)-演算归约语义的规则

我们再次使用 [EXTEND_STR] 得到

\((\nu a)(\overline{a}a.\mathbf{0} \mid (\nu x)(\nu z).\overline{z}d.\mathbf{0} \mid a(w).\overline{w}e.\mathbf{0}) \equiv (\nu a)(\nu d)(\overline{a}a.\mathbf{0} \mid x(z).\overline{z}d.\mathbf{0} \mid a(w).\overline{w}e.\mathbf{0})\)。

请注意，我们现在已将限制尽可能向外推。通过 [COMMRED] 我们可以得到 $\overline{a}a.\mathbf{0} \mid x(z).\overline{z}d.\mathbf{0} \rightarrow \mathbf{0} \mid (\overline{z}d.\mathbf{0})\{a/z\} \equiv \overline{a}d.\mathbf{0}$。然后，通过 [PARRED]，我们有

$\overline{a}a.\mathbf{0} \mid x(z).\overline{z}d.\mathbf{0} \mid a(w).\overline{w}e.\mathbf{0} \rightarrow \overline{a}d.\mathbf{0} \mid a(w).\overline{w}e.\mathbf{0}$

我们现在应用 [RESRED] 两次得到

$(\nu a)(\nu d)(\overline{a}a.\mathbf{0} \mid x(z).\overline{z}d.\mathbf{0} \mid a(w).\overline{w}e.\mathbf{0}) \rightarrow (\nu a)(\nu d)(\overline{a}d.\mathbf{0} \mid a(w).\overline{w}e.\mathbf{0})$。

**问题 8.15** 使用表 8.6 和 8.7 中的定义，找出下一步归约。

### 标记语义

我们的标记语义也有来自 **进程集** 的进程项作为配置。标签现在必须描述通信能力，因此标签集由以下构造规则给出

\(\alpha ::= \tau \mid \overline{a}x \mid a(x) \mid \overline{a}\nu x\)。





前三种情况与本章前面见过的情况类似。标签 \(\tau\) 表示由通信产生的 _内部_ 动作。\(\bar{a}x\) 表示输出动作，\(a(x)\) 表示输入动作。第四个标签 \(\bar{a}\nu x\) 是所谓的 _绑定输出_，它描述名称 \(x\) 是一个被发送到作用域之外的绑定名称。

我们可以按如下方式定义标签的绑定名称和自由名称：

```
bn(\(\tau\)) = \(\emptyset\)
bn(\(\bar{a}x\)) = \(\emptyset\)
bn(\(a(x)\)) = \(\{x\}\)
bn(\(\bar{a}\nu x\)) = \(\{x\}\)
```

and

```
fn(\(\tau\)) = \(\emptyset\)
fn(\(\bar{a}x\)) = \(\{a, x\}\)
fn(\(a(x)\)) = \(\{a\}\)
fn(\(\bar{a}\nu x\)) = \(\{a\}\)
```

定义标记过渡关系的规则如表 8.8 所示。有些规则需要进一步解释。规则 [STR_LAB] 在精神上与归约语义的对应规则相似；在这里，我们用它来说明结构相同的进程具有相同的能力。规则 [PREFIX_LAB] 告诉我们标签是如何产生的。

在规则 [PAR_LAB] 中，我们看到一个有趣的边界条件，即 \(\text{bn}(\alpha) \cap \text{fn}(Q) = \emptyset\)。这是必要的，因为否则我们可能会引入名称冲突。一个说明这一点的简单示例是

```
\(a(x).\bar{x}e.\mathbf{0} \mid x(z).\mathbf{0}\)。
```

我们有 \(a(x).\bar{x}e.\mathbf{0} \xrightarrow{a(x)} \bar{x}e.\mathbf{0}\)。如果我们允许标记过渡

```
\(a(x).\bar{x}e.\mathbf{0} \mid x(z).\mathbf{0} \xrightarrow{a(x)} \bar{x}e.\mathbf{0} \mid x(z).\mathbf{0}\)，
```

我们现在就可以在名称 \(x\) 上进行通信了 - 但是 \(a(x).\bar{x}e.\mathbf{0}\) 中的 \(x\) 是一个绑定名称，因此必须与 \(x(z).\mathbf{0}\) 中的自由名称 \(x\) 不同。

在规则 [RES_LAB] 中，我们看到受限名称 \(x\) 是局部的。每当我们想要描述作用域挤出时，诀窍是将此规则与 [COMM_LAB] 和 [STR_LAB] 一起使用。下面是一个小示例。考虑形式的进程

| 规则 | 推导 |
| :--- | :--- |
| [STR_LAB] | \( P_1 \equiv Q_1, Q_1 \xrightarrow{\alpha} Q'_1, Q'_1 \equiv P'_1 \)<br>\( P_1 \xrightarrow{\alpha} P'_1 \) |
| [PREFIX_LAB] | \( \alpha.P \xrightarrow{\alpha} P \) |
| [MATCH_LAB] | \( P \xrightarrow{\alpha} P' \)<br>如果 \( x=x \) 则 \( P \xrightarrow{\alpha} P' \) |
| [MISMATCH_LAB] | \( P \xrightarrow{\alpha} P' \)<br>如果 \( x \neq y \) 则 \( P \xrightarrow{\alpha} P' \) |
| [PAR_LAB] | \( P \xrightarrow{\alpha} P' \)<br>\( P \mid Q \xrightarrow{\alpha} P' \mid Q \)<br>如果 \( \text{bn}(\alpha) \cap \text{fn}(Q) = \emptyset \) |
| [COMM_LAB] | \( P \xrightarrow{\bar{u}\langle x \rangle} P', Q \xrightarrow{u(x)} Q' \)<br>\( P \mid Q \xrightarrow{\tau} P\{u/x\} \mid Q \) |
| [RES_LAB] | \( P \xrightarrow{\alpha} P', x \notin \alpha \)<br>\( (\nu x)P \xrightarrow{\alpha} (\nu x)P' \) |

表 8.8 \(\pi\)-演算的标记语义规则

\(a(x).P \mid (\nu u)\bar{u}u.Q,\)

其中 \(P\) 和 \(Q\) 是任意进程，并且我们假设 \(u \notin \text{fn}(P)\)。在此，根据 [COMM_LAB] 我们有

\(a(x).P \mid \bar{u}u.Q \xrightarrow{\tau} P\{u/x\} \mid Q,\)

并且根据 [RES_LAB] 我们看到

\((\nu u)(a(x).P \mid \bar{u}u.Q) \xrightarrow{\tau} (\nu u)(P\{u/x\} \mid Q).\)

根据 [STR_LAB] 我们现在得到，因为 \((\nu u)(a(x).P \mid \bar{u}u.Q) \equiv a(x).P \mid (\nu u)(\bar{u}u.Q)\)，即

\(a(x).P \mid (\nu u)(\bar{u}u.Q) \xrightarrow{\tau} (\nu u)(P\{u/x\} \mid Q),\)

其中 \(u\) 的作用域在 \(\tau\)-过渡后现已扩展。

### 将两种语义关联起来

在本文前面，我们已经见过等价语义的示例。在这里，我们期望归约语义描述与 τ-标记过渡相同的通信。确实，情况正是如此。可以证明以下定理。

**定理 8.16** *对于任意进程 P，P → P' 当且仅当 P \xrightarrow{\tau} P'.*

**问题 8.17** 证明这一等价性结果。证明涉及分别证明两个含义，并使用两种语义的过渡规则进行归纳。

关于 π-演算有大量研究，本节仅能浅尝辄止。我们将希望进一步阅读的读者引向两本关于 π-演算的优秀著作：Milner 关于进程演算（特别是 π-演算）的入门著作（Milner, 1999）；以及 Sangiorgi 和 Walker (2001)，该书详细介绍了 π-演算基本理论的许多方面，例如行为等价（包括双模拟等价的版本）和类型系统。

# 结构化声明

在本章中，我们对结构化声明进行了一般性处理。这使我们能够说明 C 类语言中的结构体和面向对象语言中的对象等语言构造。

在第 9.2 节中，我们描述了 Bur¹ 的大步语义。然后，在第 9.3 节中，我们考虑 Coat，一种带有类和动态生成对象的小型面向对象语言。

## 9.1 记录

在本章中，我们将使用术语 record 来表示结构化声明。我们将允许记录内部包含记录声明。此外，记录可以同时包含变量和过程；这与 C 和 Pascal 等语言形成对比，后者仅允许在结构化声明中声明变量。通过允许过程声明作为记录的一部分，我们现在可以将记录视为对象。变量则对应对象的局部变量，过程对应对象方法。后来，在第 9.3 节中，我们将扩展这种理解，以便我们可以谈论作为类的动态生成实例的对象。

在图 9.1 中，我们看到一个带有嵌套记录声明的程序示例。该程序由一个块组成，该块包含一个记录 r1，其中包含变量 x、过程 p 和记录 r2 的声明。记录 r2 包含两个变量 y 和 z 的声明。在执行声明后，调用 r1 中的过程 p，并执行一个变量赋值，修改 r1 中的 x，另一个赋值通过添加 r1 中 x 的值然后再添加 30 来修改 r2 中的变量 y。

¹ 使用记录的 Bip。

```
begin
  record r1 =
    var x := 4;
    proc p is x := x +4;
    record r2 =
      var y := 5;
      var z := 3
    end;
  end;
call r1.p;
r1.r2.y := r1.r2.y + r1.x + 30
end
```

图 9.1 带有嵌套记录声明的程序

## 9.2 语言 Bur

Bur 是带有记录声明和允许引用记录组件的构造的 Bip 扩展。

### 9.2.1 Bur 的抽象语法

Bur 的语法范畴包括 Bip 的语法范畴以及以下重要补充：

- 记录声明的 DecR 范畴
- 记录声明的 Rnames 范畴
- 广义变量的 Gvar 范畴
- 广义过程名称的 Gpnames 范畴。

我们令 $D_R$ 范围覆盖 DecR，并令 $r_1, r_2, ...$ 范围覆盖 Rnames。此外，我们令 $X$ 范围覆盖 Gvar。广义变量 $r_1.r_2 ... r_n.x$ 是由记录名称序列 $r_1.r_2 ... r_n$ 后跟变量名 $x$ 组成的序列。广义变量 $r_1.r_2 ... r_n.x$ 指的是在记录 $r_{n-2}$ 中出现的记录 $r_{n-1}$ 中出现的记录 $r_n$ 中找到的变量 $x$。同样，我们引入广义过程名称 $r_1.r_2 ... r_n.p$ 并令 $P$ 范围覆盖 Gpnames。

Bur 的构造规则如下所示；请注意，广义变量可以出现在算术表达式中。

```
X ::= r | r.X
P ::= p | r.P
a ::= n | X | a1 + a2 | a1 * a2 | a1 - a2 | (a1)
b ::= a1 = a2 | a1 > a2 | ¬b1 | b1 ∧ b2
S ::= X := a | skip | S1; S2 | if b then S1 else S2
    | while b do S | begin Dv Dp Dr S end | call P
Dv ::= var x := a; Dv | ε
Dp ::= proc p is S; Dp | ε
Dr ::= record r = Dv Dp Dr end; Dr | ε
```

### 9.2.2 环境

根据环境-存储模型，变量的值存储在与该变量关联的位置中。与以前一样，我们因此令

```
EnvV = Var ∪ {next} ↦ Loc
```

和

```
Sto = Loc ↦ Z.
```

由于我们现在还可以声明记录，因此还需要跟踪记录绑定。为此，我们使用记录环境。记录环境的集合称为 EnvR。

给定记录名称 r 时，记录环境必须保存记录 r 内绑定的变量、过程和记录的信息。因此，记录环境集合 EnvR 的适当定义是

```
EnvR = Rnames ↦ EnvV × EnvP × EnvR.
```

请注意，此定义是递归的（EnvP 的定义也将是如此）。

我们假设静态作用域规则，出于此原因，每个过程名称 p 必须能够检索在声明 p 时已知的变量、过程和记录。因此，EnvP 的适当定义是

```
EnvP = Pnames ↦ EnvV × EnvP × EnvR.
```



[gvar-1-bss]
\( env'_R, env'_V \vdash X \rightarrow l \)
\( env_R, env_V \vdash r.X \rightarrow l \)
where \( env_R r = (env'_V, env_V p, env'_R) \)

[gvar-1-bss]
\( env_R, env_V \vdash x \rightarrow l \)
where \( env_V x = l \)

表 9.1 广义变量的转换规则

### 9.2.3 转换规则

我们现在描述 Bur 的语义。请注意，所有转换规则都受到影响，因为广义变量可以出现在语法类别 Aexp、Bexp、Stm、DecV 和 DecR 的元素中，并且广义过程名称可以出现在语句中。

### 广义变量

广义变量是指出现在记录中的变量。由于变量的值存储在一个位置中，广义变量的语义必须描述如何找到这个位置。因此，转换的形式为

\( env_R, env_V \vdash X \rightarrow l \).

请注意，转换既依赖于变量环境，也依赖于记录环境。转换规则在表 9.1 中给出。

### 算术表达式

我们现在重新定义算术表达式的语义，以便能够捕捉广义变量的存在。算术表达式的值现在可以依赖于记录环境。

> **片刻思考 9.1** 为什么算术表达式的值可以依赖于记录环境？

因此，转换的形式为

\( env_R, env_V, sto \vdash a \rightarrow v \).

转换规则在表 9.2 中给出。

[GVARBSS]
\frac{env_R, env_V \vdash X \rightarrow l}{env_R, env_V, sto \vdash X \rightarrow_a v} \quad \text{where } sto l = v

[PLUSBSS]
\frac{env_R, env_V, sto \vdash a_1 \rightarrow_a v_1 \quad env_R, env_V, sto \vdash a_2 \rightarrow_a v_2}{env_R, env_V, sto \vdash a_1 + a_2 \rightarrow_a v} \quad \text{where } v = v_1 + v_2

[MINUSBSS]
\frac{env_R, env_V, sto \vdash a_1 \rightarrow_a v_1 \quad env_R, env_V, sto \vdash a_2 \rightarrow_a v_2}{env_R, env_V, sto \vdash a_1 - a_2 \rightarrow_a v} \quad \text{where } v = v_1 - v_2

[MULTBSS]
\frac{env_R, env_V, sto \vdash a_1 \rightarrow_a v_1 \quad env_R, env_V, sto \vdash a_2 \rightarrow_a v_2}{env_R, env_V, sto \vdash a_1 * a_2 \rightarrow_a v} \quad \text{where } v = v_1 \cdot v_2

[PARENTBSS]
\frac{env_R, env_V, sto \vdash a_1 \rightarrow_a v_1}{env_R, env_V, sto \vdash (a_1) \rightarrow_a v_1}

[NUMBSS]
\frac{}{env_R, env_V, sto \vdash n \rightarrow_a v} \quad \text{where } \mathcal{N}[n] = v

表 9.2 算术表达式的转换规则

### 布尔表达式

布尔表达式可以比较算术表达式，并且，由于这些算术表达式现在可能出现广义变量，布尔表达式的语义也需要考虑这一点。

### 问题 9.2

定义布尔表达式的大步语义。

### 变量声明

变量声明也依赖于记录环境，因为声明 var x := a 中的变量必须用 a 的值进行初始化。此处的转换形式为

env_R \vdash \langle D_V, env_V \rangle \rightarrow_{DV} env'_V.

转换规则在表 9.3 中给出。

[VAR-DECL-BSS]
env_R |- (D_V, env'_V, sto[l |-> v]) ->_DV (env'_V, sto')
env_V |- <var x := a; D_V, env_V, sto> ->_DV (env'_V, sto')
where env_R, env_V, sto |- a ->_a v
and l = env_V next
and env'_V = env_V [x -> l][next -> new l]

[EMPTY-VAR-DECL-BSS] env_R |- <epsilon, env_V, sto> ->_DV (env_V, sto)

表 9.3 变量声明的转换规则

### 过程声明

由于我们假设静态作用域规则，每个声明的过程 p 必须与声明 p 时已知的变量、过程和记录相关联。规则在表 9.4 中给出。

[PROC-BSS]
env_V, env_R |- (D_P, env'_P) ->_DP env'_P
env_V, env_R |- <proc p is S ; D_P, env_V> ->_DP env'_P
where env'_P = env_P [p |-> (S, env_V, env_V, env_R)]

[PROC-EMPTY-BSS] env_V |- <epsilon, env_V> ->_DP env_V

表 9.4 过程声明的转换规则

### 广义过程名称

广义过程名称是指在记录内部声明的过程。因此，广义过程名称的语义必须告诉我们，在给定一个广义过程名称时，如何检索过程的主体及其相关绑定。

转换的形式为

env_R, env_V |- P -> (S, env'_V, env'_P, env'_R).

规则在表 9.5 中给出。

[GPROC-1-BSS]
\(\frac{env'_R, env'_P \vdash P \rightarrow (S, env''_V, env''_P, env''_R)}{env_R, env_P \vdash r.P \rightarrow (S, env''_V, env''_P, env''_R)}\)
where \(env_R = (env'_V, env'_P, env'_R)\)

[GPROC-2-BSS]
\(env_R, env_P \vdash p \rightarrow (S, env''_V, env''_P, env''_R)\)
where \(env_P = (S, env''_V, env''_P, env''_R)\)

表 9.5 广义过程名称的转换规则

### 记录声明

记录声明将更新记录环境，还将更新变量环境，即 next 指针现在将指向一个新位置。

因此，转换的形式为

<D_R, env_R, env_V> ->_DR <D'_R, env'_V>.

转换规则在表 9.6 中给出。

[RECORD-BSS]
\(env_R \vdash (D_V, env_V) \rightarrow env'_V\)
\(env_R, env_V \vdash \langle D_P, env_P \rangle \rightarrow env'_P\)
\(\langle D_R, env_R, env_V \rangle \rightarrow_{DR} (env'_R, env''_V)\)
\(\frac{(D_R, env_R \vdash r \rightarrow (env'_R, env''_V, env''_P)), env''_V \rightarrow_{DR} (env'''_R, env'''_V)}{\langle \text{record } r = D_V \; D_P \; D_R \; \text{end}; D'_R, env_R, env_V \rangle \rightarrow_{DR} (env'''_R, env'''_V)}\)

[EMPTY-BSS]
\(\langle \epsilon, env_R, env_V \rangle \rightarrow_{DR} (env_R, env_V)\)

表 9.6 记录声明的转换规则

### 语句

在语句的语义中，最重要的变化是我们现在可以修改广义变量的值。

与以前一样，语句可以修改存储，因为语句可能会改变变量的值。由于语句可以修改和检查变量的值（包括记录内部的变量）并调用过程（包括记录局部的过程），语句语义中的转换必须依赖于变量、过程和记录的环境。

因此，转换的形式为

\(env_R, env_V, env_P \vdash (S, sto) \rightarrow sto'\).

转换规则在表 9.7 中给出。

[ASSBSS]

env_R, env_V, env_P |- (X := a, sto) -> sto[l |-> v]

where env_R, env_V, sto |- a ->_a v
and env_R, env_V |- X -> l

[SKIPBSS]

env_R, env_V, env_P |- (skip, sto) -> sto

[COMPBSS]

env_R, env_V, env_P |- (S_1, sto) -> sto'
--------------------------------
env_R, env_V, env_P |- (S_2, sto') -> sto''
--------------------------------
env_R, env_V, env_P |- (S_1; S_2, sto) -> sto''

[IF-TRUEBSS]

env_R, env_V, env_P |- (S_1, sto) -> sto'
--------------------------------
env_R, env_V, env_P |- (if b then S_1 else S_2, sto) -> sto'

if env_R, env_V, sto |- b ->_b tt

[IF-FALSEBSS]

env_R, env_V, env_P |- (S_2, sto) -> sto'
--------------------------------
env_R, env_V, env_P |- (if b then S_1 else S_2, sto) -> sto'

if env_R, env_V, sto |- b ->_b ff

[WHILE-SANDBSS]

env_R, env_V, env_P |- (S, sto) -> sto''
--------------------------------
env_R, env_V, env_P |- (while b do S, sto'') -> sto'
--------------------------------
env_R, env_V, env_P |- (while b do S, sto) -> sto'

if env_V, sto |- b ->_b tt

[WHILE-FALSEBSS]

env_V, env_P |- (while b do S, sto) -> sto

if env_V, sto |- b ->_b ff

[BLOCKBSS]

env_R |- (D_V, env_V, sto) ->_DV (env'_V, sto'')
env'_V |- (D_R, env_R) ->_DR (env'_R, env''_V)
env''_V |- (D_P, env_P) ->_DP env'_P
env'_R, env'_V, env'_P |- (S, sto'') -> sto'
--------------------------------
env_R, env_V, env_P |- (begin D_V D_P D_R S end, sto) -> sto'

[CALLBSS]

env'_R, env'_V, env'_P |- (S, sto) -> sto'
--------------------------------
env_R, env_V, env_P |- (call P, sto) -> sto'

where env_R, env_V |- P -> (S, env'_R, env'_V, env'_P)

表 9.7 Bur 中语句的转换规则





## 9.3 基于类的语言 Coat

到目前为止，我们只是展示了结构化声明如何用于描述简单对象。然而，几乎所有面向对象编程语言都有类的概念。在本节中，我们概述了语言 Coat 的大步语义，Coat 是一种带有对象的基于类的语言。

### 9.3.1 语法

Coat 语言是 Bims 的扩展，具有多个语法范畴，其中许多与上一节熟悉的相同：

- n ∈ Num – 数值的范畴
- x ∈ Var – 变量的范畴
- X ∈ EVar – 扩展变量的范畴
- a ∈ Aexp – 算术表达式的范畴
- b ∈ Bexp – 布尔表达式的范畴
- m ∈ Mnames – 方法名的范畴
- M ∈ EMnames – 扩展方法名的范畴
- o ∈ Onames – 对象名的范畴
- O ∈ Oseq – 对象序列的范畴
- OE ∈ Oexp – 对象表达式的范畴
- e ∈ Cnames – 类名的范畴
- D_V ∈ DecV – 变量声明的范畴
- D_M ∈ DecM – 方法声明的范畴
- D_O ∈ DecO – 对象声明的范畴
- D_C ∈ DecC – 类声明的范畴
- S ∈ Stm – 语句的范畴
- S ∈ Prog – 程序的范畴

2 类、对象，仅此而已。

构成规则如下：

```
A ::= n | X | a1 +a2 | a1 *a2 | (a1)
b ::= a1 = a2 | a1 < a2 | ¬b1 | b1 ∧ b2 | (b1)
S ::= X := a | skip | S1; S2 | if b then S1 else S2
    | while b do S | call M | o := OE
O ::= ε | O, o
OE ::= O | new c.O
M ::= OE.m
X ::= OE.x
Dv ::= var x := a; Dv | ε
Dm ::= method m is S; Dm | ε
Do ::= object o := O; Do | ε
Dc ::= class c is Dv Dm Do end; Dc | ε
P ::= Dv Dc Do S
```

Coat 语法中最显著的新特性如下。

- 引入 *程序* $P$ 和 *类声明* $Dc$。程序 $P$ 由一系列声明后跟一个语句 $S$ 组成。声明如下：首先，全局变量声明 $Dv$，接着，类声明 $Dc$（其中可能提及全局变量），最后，对象声明 $Do$。这些对象必须通过动态对象创建作为类的实例来创建。
- 使用 `new c` 引入 *动态创建的对象*。这将创建类 $c$ 的一个新实例。
- 我们引入 *对象路径表达式* $OE$：这些描述了一条对象名称路径，该路径描述了通往对象变量或方法的路径。注意，路径中的第一个对象可以使用 `new` 构造动态创建。否则，对象路径是一个对象序列，即已知对象名称的序列。

示例 9.3 图 9.2 展示了一个 Coat 程序示例。在该示例中，我们声明了以下内容。

- 三个全局变量，x、y 和 w。
- 一个类 *tiny*，带有一个实例变量 z 和一个名为 *increase* 的方法。该方法更新全局变量 y 的值，并将其加到实例 z 上。
- 一个对象 *increaser*，它是类 *tiny* 的一个实例。

```
var x:= 3;
var y:= 2;
var w:= 45;

class tiny is
  var z is x+3;
  method increase is
    y:= x+y;
    z:= z*y

end;

object increaser:= new tiny;

v:= (new tiny).z
call tiny.increase;
w:= w + increaser.z
```

图 9.2 一个 Coat 程序示例

程序体首先为全局变量 w 赋予新值。这是通过动态创建类 tiny 的新实例，然后使用该动态创建对象中找到的 z 的值来完成的。在程序体的第二行中，对象 tiny 调用方法 increase。最后，w 再次被赋予新值，这次是通过增加 increaser 对象中实例 z 的值。

## 问题 9.4 w 的最终值是多少？y 呢？

## 9.3.2 环境与存储

在接下来的语义中，我们扩展环境-存储模型，使对象名称绑定到位置。位置将包含对象中发现的绑定信息。

在扩展模型中，我们遵循标准做法，通过环境来跟踪变量、对象和方法的绑定。变量与位置绑定，与之前一样，因此变量环境的集合再次由以下给出

```
EnvV = Var -> Loc.
```

与之前一样，我们假设有一个特殊的 next 指针和一个函数 new : Loc -> Loc，它返回后继位置。然而，我们不能将 next 指针与变量环境关联，因为对象声明也可以分配新位置。相反，我们将此信息保存在存储中（见下文）。

我们假设静态作用域规则，因此 *Coat* 语义的 *方法环境* 与本章之前见过的过程环境非常相似。我们有

**EnvM** = **Mnames** \(\rightarrow\) **Stm** \(\times\) **EnvV** \(\times\) **EnvM** \(\times\) **EnvO**.

思考片刻 9.5 当我们有静态作用域规则时，为什么以这种方式定义 EnvM？

每个对象名称都指向一个位置。该位置包含对象的变量绑定信息、对象所属类的名称以及以 *对象环境* 形式的其局部对象绑定。我们不需要存储对象方法的信息，因为这些方法对于给定类的所有实例都是共用的。

最后，我们需要跟踪下一个空闲位置。由于变量声明和对象声明都可能导致使用新位置，因此将此信息保存在存储组件中比保存在任何环境中都更自然。然后我们可以写 e.g. \(l = sto\) 来表示 \(l\) 是下一个空闲位置。

总之，我们有以下定义。

**EnvO** = **Onames** \(\rightarrow\) **Loc**,

**Sto** = **Loc** \(\cup\) {next} \(\rightarrow\) **EnvV** \(\times\) **Cnames** \(\times\) **EnvO** \(\cup \mathbb{Z} \cup\) **Loc**.

在本节其余部分，我们经常写 **envMO** 来代替长三元组 \((env_V, env_M, env_O)\)，并相应地使用上标和破折号，因此例如 \(env_{MO}'\) 代表 \((env'_V, env'_M, env'_O)\)。如果我们只考虑例如对 \((env_V, env_O)\)，我们写 **envVO**。

我们通过使用一个 *类库* 来跟踪类。类库 lib 是属于由以下定义的集合 **Lib** 的函数

**Lib** = **Cnames** \(\rightarrow\) **DecV** \(\times\) **DecM** \(\times\) **DecO**

换句话说，我们将每个类名称与其变量、方法和局部对象的声明关联起来。

## 9.3.3 过渡系统与过渡规则

在本节中，我们介绍了 *Coat* 语义的要点。鼓励读者补充其余规则。

[CLASSBSS] \frac{env_{VMO} \vdash (D_C, lib'') \to lib'}{env_{VMO} \vdash \langle class\ c\ is\ Dv\ Dm\ Do\ end;\ D_C, lib\rangle \to lib'}\quad where\ lib'' = lib[c \to (Dv, env_{VM}, Do, env_{VMO})] \\
[NONEBSS] \frac{}{env_{VMO} \vdash \langle \epsilon, lib\rangle \to lib}

表 9.8 类声明的语义

类声明更新类库。因此，描述类声明的过渡形式如下

```
env_V, env_M \vdash (D_C, lib) \to lib'
```

我们的类声明过渡系统是

```
(DecC \times Lib \cup Lib, \to, Lib),
```

其中过渡关系由表 9.8 中的规则定义。

变量声明稍微复杂一些，因为它们可能有副效应。简单的变量声明 var x := a 更新变量环境和存储，但我们还需要知道对象声明才能求值 a，因为 a 可能包含扩展变量的出现。方法环境对于声明本身不是必需的，但当变量声明作为动态创建对象实例化的一部分发生时，我们可能需要传递它。我们将在处理对象表达式时发现原因。

因此，过渡形式如下

```
env_{VM} \vdash \langle D_V, env_V, sto \rangle \to \langle env'_V, sto' \rangle
```

我们的变量声明过渡系统是

```
(DecV \times EnvV \times Sto \cup EnvV \times Sto, \to, EnvV \times Sto).
```

过渡规则在表 9.9 中给出。

方法声明更新方法环境。因此，描述方法声明的过渡形式如下

```
env_{VO} \vdash \langle D_M, env_M \rangle \to env'_M
```





[VARBSS]
\(env_{VMO}, lib \vdash a \to v\)
-----------------------------------
\(env_{VMO} \vdash \langle D_V, env_{V'}, sto' \rangle \to (env_{V'}, sto')\)
where \(env_{V'} = env_V[x \mapsto l]\)
and \(sto' = sto[l \mapsto v][next \mapsto new l]\)

[NONEBSS] \(env_{VMO} \vdash \langle \epsilon, env_V, sto \rangle \to (env_V, sto)\)

## 表 9.9 变量声明的语义

[NONEBSS] \(env_M \vdash \langle \epsilon, env_M \rangle \to env_M\)

[METHODBSS]
\(env_M \vdash \langle D_M, env'_M \rangle \to env'_M\)
-----------------------------------
\(env_M \vdash \langle \text{method } m \text{ is } S; D_M, env_M \rangle \to env'_M\)
where \(env''_M = env_M[m \mapsto (S, env_V, env_M, env_O)]\)

## 表 9.10 方法声明的语义

我们方法声明的转移系统为
\((DecM \times EnvM \cup EnvM, \to, EnvM)\)。
转移规则如表 9.10 所示。

对象声明的语义涉及新对象的创建，且转移必须相对于类库。此外，将使用新位置来存储已声明的对象。因此，转移的形式为
\(lib \vdash \langle D_O, env_O, sto \rangle \to env'_O, sto'\)
而转移系统为
\((DecO \times EnvO \times Sto \cup Sto, \to, EnvO \times Sto)\)。
转移规则如表 9.11 所示。此处的重要规则是 [OBJECTBSS]。每当声明一个对象 o 时，我们首先需要在类库中查找类 c 的对象内容。然后执行这些声明，并向环境中添加一个新位置。在这个位置中，我们放置通过执行局部变量、方法和对象的声明所获得的环境。

对象序列至关重要，因为这些是告诉我们在哪里找到方法和实例变量的路径。求值对象序列的结果是一个环境三元组，它描述了在路径末端找到的子对象中成立的绑定。

因此，我们看到转移的形式为
```
env_{VMO}, sto \vdash O \to env_{VMO}'
```
而转移系统为
```
(Oexp \cup EnvV \times EnvM \times EnvO, \to, EnvV \times EnvM \times EnvO).
```
转移规则如表 9.12 所示。

对象表达式 对象表达式的值是对象表达式路径末端成立的环境三元组 env_{VMO}，连同一个修改后的存储。

因此转移的形式为
```
env_{VMO}, lib \vdash (OE, sto) \to (env_{VMO}', sto')
```
而我们的转移系统为
```
(Oexp \times Sto \cup Sto, \to, Sto).
```

| 规则 | 判断 |
|------|------|
| [NONE-SEQBSS] | \(env_{VMO}, sto \vdash e \to env_{VMO}\) |
| [SOME-SEQBSS] | \(env_{VMO}, sto \vdash O \to env_{VMO}''\) |
| | \(env_{VMO}, sto \vdash O.o \to env_{VMO}'\) |
| | where \(env_{VMO}''(o) = l\) |
| | and \(sto(l) = env_{VMO}'\) |

## 表 9.12 对象序列的语义

对象表达式的语义如表 9.13 所示。

对象表达式的求值可以修改存储，因为对象表达式可以以动态创建的对象开头，该对象通常需要使用新位置。要了解这一点，请考虑规则 [NEWBSS]。这里，第一个前提 \(env_O \vdash (D_V, env_{VMO}', sto) \to (env'', sto')\) 描述了执行类的局部声明。局部变量需要绑定到新位置。

请注意，对于对象表达式 new c.O，规则 [SEQ-EXPBSS] 然后表 9.12 中的规则 [NONE-SEQBSS] 最终将被调用以返回一个环境三元组。由于我们希望在对象表达式的求值中返回所有三个组件，env_M 组件必须作为对象序列语义中的一个假设存在，尽管当序列的规则被单独看待时，方法环境似乎不是必需的。

算术表达式具有大步语义，几乎与之前一样。转移的形式为
```
env_{VMO}, lib, sto \vdash a \to v,
```
因此转移系统为
```
(Aexp, \to, \mathbb{Z}),
```
显著的修改是扩展变量的规则；在这里我们可以动态创建一个对象并返回其一个实例变量的值。因此求值必须相对于类库 lib。请注意，求值此类扩展变量可能导致的任何存储修改在 [EVARBSS] 的结论中被丢弃。此规则可见于表 9.14。

## 思考一下 9.6 为什么丢弃存储修改？

```
[SEQ-EXPBSS]
\frac{env_{VMO}, sto \vdash O \to env_{VMO}'}{env_{VMO}, lib \vdash (O, sto) \to (env_{VMO}', sto')}
```

```
[NEW-EXPBSS]
\begin{aligned}
&env'_V \vdash (D_V, env'_V, sto) \to (env'_V, sto') \\
&env'_V, env'_M \vdash (D_M, env'_M) \to env''_M \\
&lib \vdash (D_O, env_O, sto) \to (env'_O, sto'') \\
&env''_{VMO}, lib, sto'' \vdash O \to env'_{VMO}
\end{aligned}
\frac{}{env_{VMO}, lib \vdash (new c.O, sto) \to (env'_{VMO}, sto')}
\text{where lib } c = (D_V, D_M, D_O, env_{VMO}^1)
\text{and } sto'' = sto'[l \mapsto env_{VMO}']
```

## 表 9.13 对象表达式的语义

```
[EVARBSS]
\frac{env_{VMO}, lib \vdash (OE, sto) \to (env_{VMO}', sto')}{env_{VMO}, lib \vdash (OE.x, sto) \to v}
\text{where } env'_V(x) = l \text{ and } sto'(l) = v
```

## 表 9.14 求值扩展变量（在算术表达式的语义中）

## 问题 9.7 完成 Aexp 语义的定义。

## 问题 9.8 给出 Bexp 语义的定义。

语句修改存储。语句的执行可能需要查询所有形式的绑定，因此转移的形式为
```
env_{VMO}, lib \vdash \langle S, sto \rangle \to sto'
```
这里，有三个有趣的转移规则，即表 9.15 中所示的规则。

规则 [CALL-METHODBSS] 描述了方法调用 call m 的行为。这里我们首先需要检索由对象路径表达式 M 引用的方法体。我们通过求值前缀 OE，然后在从 OE 的求值中获得的方法环境中查找 m 来做到这一点。最后，我们可以使用声明时已知的环境来执行方法 m 的体。

[CALL-METHODBSS]
\(env_{VMO}, lib \vdash (OE, sto) \to (env_{VMO}', sto'')\)
\(env_{VMO}'', lib \vdash (S, sto'') \to sto'\)
-----------------------------------------
\(env_{VMO}, lib \vdash \langle call M, sto \rangle \to sto'\)
where \(M = OE.m\)
and \(env_{VMO}'(m) = (S, env_{VMO}'')\)

[VAR-ASSIGNBSS]
\(env_{VMO}, lib \vdash (O, sto) \to (env_{VMO}'', sto')\)
\(env_{VMO}, lib \vdash (a, sto') \to v\)
-----------------------------------------
\(env_{VMO}, lib \vdash \langle X := a, sto \rangle \to sto'[l \mapsto v]\)
where \(X = O.x\)
and \(env_{VMO}''(x) = l\)
and \(sto'(l) = v\)

[OBJ-ASSIGNBSS]
\(env^1_V[next \mapsto new l] \vdash (D_V, env^1_V, sto) \to (env''_V, sto'')\)
\(env''_V, env^1_M \vdash \langle D_M, env^1_M \rangle \to env''_M\)
\(env_{VMO}, lib \vdash (D_O, env_{VMO}, sto) \to (env'_{VMO}, sto'')\)
-----------------------------------------
\(env_{VMO}, lib \vdash \langle o := new c, sto \rangle \to sto'\)
where \(lib c = (D_V, D_M, D_O, env_{VMO}^1)\)
and \(sto' = sto''[l \mapsto env'_{VMO}]\)
and \(l = env_O(o)\)

## 表 9.15 语句的重要转移规则

## 思考一下 9.9

许多面向对象语言允许对象调用其任何自身方法。为什么在给定的语义中不可能？

规则 [VAR-ASSIGNBSS] 要求我们首先找到扩展变量 X 所引用的位置。这与我们刚才描述的类似；主要区别是扩展变量不能以动态创建的对象开头，因为这没有意义。

在规则 [OBJ-ASSIGNBSS] 中，我们首先查找关于类 c 的信息，即声明 c 时已知的初始环境 env^1_V 和 env^1_M，以及在任何对象实例中必须进行的声明 D_V、D_M 和 D_O。然后我们执行这些声明；请注意，next 指针必须更新以指向赋值时的下一个空闲位置。





## 问题 9.10 在 Stm 的语义中找出剩余的转换规则

有了现有的内容，程序很容易描述。转换的形式为

```
env_V, env_M, env_O, lib |- (P, sto) -> sto'
```

而转换系统为

```
(Prog × Sto ∪ Sto, →, Sto).
```

定义转换关系的转换规则 [PROGRAMBSS] 给于表 9.16 中。

```
[PROGRAMBSS]
env_O^0 |- <Dv, env_V^0, sto> -> (env_V, sto^(1))
env_V, env_M^0, env_O^0 |- <Dc, lib^0> -> lib
env_V, env_M^0, env_O^0, lib |- <D_O, sto^(1)> -> (env_O, sto^(2))
env_V, env_M^0, env_O |- <S, sto^(2)> -> sto'
---------------------------------------------
env_V, env_M, env_O, lib |- <Dv Dc D_O S, sto> -> sto'
```

表 9.16 程序的转换规则

该规则有四个前提，分别描述如下。

- 1. 首先，使用空变量环境作为初始环境，声明在 $D_V$ 中找到的全局变量。
- 2. 然后，使用全局变量绑定和空方法及对象环境，从空类库中声明类。
- 3. 然后，使用全局变量绑定和新找到的类库，声明在 $D_O$ 中找到的全局对象。方法环境必须为空，因为不存在全局方法。
- 4. 最后，使用我们现在拥有的绑定执行语句 $S$。

## 问题 9.11 将对象表达式 self 添加到 Coat 的语法中

方法体中出现的方法调用 `call self m` 的预期解释是：调用同一对象内名为 `m` 的方法。修改语义，使得对象内的所有方法都能以这种方式互相调用。

# 块与过程（2）

在第 6 章中，我们见到了语言 **Bip** 的大步语义，它扩展了 **Bims**，添加了块和过程。在本章中，我们介绍 **Bip** 的小步语义。该语义扩展了第 4.3 节中给出的 **Bims** 语义，更准确地说是表 4.4 中给出的语句的小步语义。同样，我们将考虑如何捕捉各种作用域规则的选择。

## 10.1 运行时栈

与之前一样，我们假设第 6.2 节中引入的环境-存储模型。变量环境的集合由以下给出

```
EnvV = Var ∪ {next} → Loc.
```

存储的集合定义为

```
Sto = Loc → ℤ.
```

与第 6 章一样，过程环境的定义将取决于我们对作用域规则的选择。我们将稍后回到此问题。

一个重要的变化是由于小步语义中的配置表示语句执行的中间状态。

在第 6 章的大步语义中，转换的形式为

```
env, envp |- (S, sto) → sto′
```

并且转换描述了整个语句的执行，而现在我们必须描述单独的执行步骤。单个步骤可能是过程调用或块的开始，因此可能涉及新的临时绑定。换句话说，转换现在应具有形式

```
⟨S, bindings⟩ ⟣ ⟨S′, new bindings⟩.
```

这将要求我们跟踪当前生效的绑定。我们通过引入运行时栈的概念来实现这一点。运行时栈 envl 是 (envv, envp) 对的列表，即 envl 是运行时栈集合 Envl 的一个元素：

```
Envl = (EnvV × EnvP)*;
```

这里 (EnvV × EnvP)* 表示所有元素属于集合 EnvV × EnvP 的列表的集合。

运行时栈的顶元素是当前生效的对 (envv, envp)。每当进入新作用域，即每当进入块或调用过程时，我们就将一个新对 (envv', envp') 压入运行时栈顶。这样的对与编译器构造中使用的活动记录概念密切对应。我们通过写 envl = (envv, envp) : envl' 来表示运行时栈 envl 的顶部是 (envv, envp)，其中 envl' 为某个栈。

## 10.2 声明

变量和过程声明的语义将与第 6 章的大步语义相同。这是合理的选择，因为声明应被视为在单个步骤中执行的不可分割动作——当声明被执行时，我们为所有提到的变量分配存储，并记录过程体代码的地址。

请注意，转换关系定义于简单变量环境，即不定义于运行时栈。这将足够，因为声明的语义仅在进入块时被调用，并且当时仅为了创建一个新的、更新的环境以置于运行时栈顶。换句话说，我们可以简单地重用第 6.4 节中找到的定义。

## 10.3 语句

与往常一样，在小步语义中，配置是程序的瞬时描述，包含关于程序剩余待执行部分的信息，以及关于当前生效绑定的信息。

### 10.3.1 求值上下文

由于我们现在考虑运行时栈，我们需要指示程序的 *活动部分*，即使用运行时栈顶绑定的程序部分。如果 S 是活动部分，我们通过将其封装为 **active S end** 来表示这一点。我们称其为 *求值上下文*。

我们的抽象语法将现在包括求值上下文的语法范畴 **EvCxt**，并让 C 范围于求值上下文集合。

构成规则现在为

```
C ::= active C end | x := a | skip | C1; C2 |
      if b then C1 else C2 | while b do C |
      begin Dv Dp C end | call p

Dv ::= var x := a; Dv | ε
Dp ::= proc p is C; Dp | ε
```

在我们的语句语义中，配置为

- (C, sto, envl)，即中间配置；C 是可能包含 active-封装的语句
- (sto, envl)，即终端配置。

我们的转换系统现在变为

```
((EvCxt × Sto) ∪ (Sto × Envl), →, Sto × Envl)
```

而转换的形式为

```
(C, sto, envl) => (sto', envl');
```

=> 实际上是关联包含求值上下文的配置的转换关系。然而，这也告诉我们语句的行为，因为语句只是不含 active-封装的求值上下文。

### 10.3.2 语句的转换规则

过程调用的转换规则取决于我们对作用域规则的选择。定义 => 的所有其他规则都与作用域规则的选择无关，并可在表 10.1 中找到。

> **思考片刻 10.1.** 为什么过程调用的规则是语句语义中唯一依赖作用域规则选择的转换规则？

```
[ASSSS]
(x := a, sto, envl) => (sto[l |-> v], envl)
where envl = (envv, envp) : envl'
and l = envv x
and envv, sto |- a ->a v

[SKIPSS]
(skip, sto, envl) => (sto, envl)

[COMP-1SS]
(C1, sto, envl) => (C1', sto', envl')
<C1; C2, sto, envl> => <C1'; C2, sto', envl'>

[COMP-2SS]
(C1, sto, envl) => (sto', envl')
<C1; C2, sto, envl> => (C2, sto', envl')

[IF-TRUESS]
(if b then C1 else C2, sto, envl) => (C1, sto, envl)
if envv, sto |- b ->b tt where envl = (envv, envp) : envl'

[IF-FALSESS]
(if b then C1 else C2, sto, envl) => (C2, sto, envl)
if envv, sto |- b ->b ff where envl = (envv, envp) : envl'

[WHILESS]
(while b do C, sto, envl) =>
(if b then (C; while b do C) else skip, sto, envl)

[BLOCK-1SS]
(Dv, envv, sto) |-D (sto', envv')
envv' |- (Dp, envp) |-Dp envp'
(begin Dv Dp C end, sto, envl) => (active C end, sto', envl')
where envl' = (envv', envp') : envl
and envl = (envv, envp) : envl''

[BLOCK-2SS]
<C, sto, envl> => (C', sto', envl')
(active C end, sto, envl) => (active C' end, sto', envl')

[BLOCK-3SS]
<C, sto, envl> => (sto', (envv, envp) : envl')
(active C end, sto, envl) => (sto', envl')
```

表 10.1 除过程调用外的语句转换规则

来自 **Bims** 小步语义的规则仅与表 4.4 中的规则略有修改。修改量为变化



布尔表达式和算术表达式的求值现在必须相对于运行时栈顶的变量环境进行（参见这些规则的边界条件）。

## 块的转换规则

有三条规则共同描述块的行为。规则 [BLOCK-1] 描述进入块时发生的情况：我们声明变量和过程，将更新后的环境放在运行时栈顶，并将块的主体放在一个活动封装中。块的另外两条规则描述求值上下文的行为。[BLOCK-2] 表示求值上下文通过执行其内容的一步来执行一步，而 [BLOCK-3] 描述块执行结束时会发生什么。由于块现已终止，必须从运行时栈中移除最顶层的环境对。

## 过程调用

过程调用的语义取决于我们对作用域规则的选择，即在执行过程主体期间我们假设哪些变量和过程绑定。我们在此仅限于两种最常见的选择：

- 变量和过程的静态作用域规则
- 变量和过程的动态作用域规则

在变量和过程的静态作用域规则下，过程环境必须保存每个变量在声明时已知的变量和过程绑定的信息。这意味着我们的过程环境集合由 (6.5) 给出：

**EnvP = Pnames → Stm × EnvV × EnvP.**

当我们调用过程 p 时，必须使用 p 声明时生效的绑定来更新运行时栈。

每当调用过程时，必须检索过程主体及其相关的声明时环境。这是通过在运行时栈顶的过程环境中查找来完成的。我们将声明时环境放在运行时栈顶，并封装过程主体。

一如既往，过程调用有两条规则——一条允许递归调用，另一条不允许递归调用。如果我们调用允许递归调用的过程，还必须添加一个绑定，使过程知晓自身的存在（参见第 7.3 节）。

转换规则如表 10.2 所示。

表 10.2 假设静态作用域规则的过程调用转换规则

```
[CALL] <call p,sto,env> => <active C end,sto,(env'_v,env'_p):envl>
where envp p = (C,env'_v,env'_p)
and envl = (env_v,env_p) : envl'
[CALL-REC] (call p,sto,env) => (active C end,sto,(env'_v,env'_p[p -> (C,env'_v,env'_p)]) : envl)
where envp p = (C,env'_v,env'_p)
and envl = (env_v,env_p) : envl'
```

在变量和过程的动态作用域规则下，过程环境只需包含每个过程主体的信息。因此过程环境集合再次由 (6.2) 给出：

```
EnvP = Pnames -> Stm.
```

在此，调用过程时无需更新运行时栈，因为没有引入新的绑定。我们甚至不需要将过程主体放在求值上下文中。转换规则如表 10.3 所示。

> 片刻思考 10.2 如果假设动态作用域规则，为什么没有必要将过程主体放在求值上下文中？

此外，当我们假设变量和过程的动态作用域规则时，不需要特殊规则来允许递归调用。由于我们选择的作用域规则，在过程 p 主体内对 p 的任何调用都被视为对 p 本身的递归调用。

> 片刻思考 10.3 为什么会这样？

问题 10.4 给出捕获第 6 章中“混合”作用域规则的转换规则。

> 片刻思考 10.5 你预期本章介绍的小步语义与第 6 章的大步语义之间会成立哪个定理？

```
[CALL_SS] <call p, sto, env> => <C sto, env>
where env_p = C
```

表 10.3 假设动态作用域规则的过程调用转换规则

# 并发面向对象语言

本章我们将考虑一种名为 Cola 的微型面向对象语言，它受到 Emerald (Hutchinson et al., 1987) 的启发。在 Cola 中，对象并发执行，对象 $o_1$ 可以通过调用在 $o_2$ 中找到的方法与另一个对象 $o_2$ 通信。这称为远程过程调用。

我们的语义是一种小步语义，结合了第 8 章和第 10 章的思想。

## 11.1 Cola 语言

关于 Cola，我们做出以下简化假设：

- 对象是“孤儿”——没有类的概念
- 对象不包含子对象
- 方法没有参数
- 方法不包含局部方法。

此外，我们将假设对象的静态作用域规则，因此对象 $o$ 中的任何方法只知道 $o$ 内部找到的变量和方法。

### 11.1.1 抽象语法

Cola 的抽象语法扩展了 Bims 的抽象语法。我们有以下语法范畴及其相关元变量：

```
$D_O \in \mathbf{DecO}$ – Object declarations
$D_M \in \mathbf{DecM}$ – Method declarations
$D_V \in \mathbf{DecV}$ – Variable declarations
```

1 并发面向对象语言。

- \( o \in \mathbf{Onames} \) - 对象名
- \( m \in \mathbf{Mnames} \) - 方法名
- \( x \in \mathbf{Var} \) - 变量
- \( S \in \mathbf{Stm} \) - 语句
- \( a \in \mathbf{Aexp} \) - 算术表达式
- \( b \in \mathbf{Bexp} \) - 布尔表达式

形成规则如下

```
D_O ::= object o is D_M; S end; D_O | \epsilon
D_V ::= var x := a; D_V | \epsilon
D_M ::= method m is D_V; S; D_M | \epsilon
S ::= x := a | skip | S_1; S_2 | if b then S_1 else S_2 |
    while b do S | begin D_V S end | o?m | o!m |
    active S end | serve o S end | wait o end
```

两条新语句是 o?m 和 o!m；从所选的记法可以看出，这些语句与第 8 章中描述的通信原语相关。语句 o?m 是远程过程调用，即调用对象 o 中找到的方法 m 的请求。语句 o!m 允许另一个对象 o 调用对象 o 中的方法 m。（我们将稍后更详细地解释这些语句。）

在我们的语义中，需要三种求值上下文：active S end 出现在执行局部块时，serve o S end 出现在执行对象 o 调用的方法时，wait o end 出现在我们等待对象 o 完成其执行的我们请求服务的方法时。后两种求值上下文始终同时出现，如我们稍后将看到。

### 11.1.2 与 Cola 的会合

正如抽象语法的形成规则所指示，Cola 程序由一系列对象声明组成。每个对象包含一系列方法声明和一个主体（即一条语句）。程序的执行由已声明对象的并发执行组成。

对象的执行即执行其主体。主体可能包含对其他对象中方法的请求。

让我们考虑对象 o1 请求使用对象 o2 中找到的方法 m 的情况。如我们所见，我们通过语句表达这一点

$o_2!m$。只有在 $o_2$ 允许的情况下，即当语句 $o_1!m$ 被执行时，方法 $m$ 才能执行。当两个对象都准备就绪时，远程过程调用可以进行。这是 Cola 版本的 *会合*（参见第 8 章）。$m$ 的主体被执行，并且只有在完成后——且只有那时——$o_1$ 和 $o_2$ 才会完成会合并继续。

## 11.2 并发行为的小步语义

如同第 8 章，我们将并发行为描述为 *交错*，即并行组件轮流执行单个计算步骤。概念上，我们可以认为并行组件共享对单个处理器的访问。

同样，我们的语义是非确定性的，因为它不描述如何安排此访问；调度的描述留给实际实现。

### 11.2.1 环境

如同第 10 章中 *Bims* 的小步语义，*Cola* 的语义将利用运行时栈的概念来描述执行期间任何给定点生效的绑定。同样，我们将使用第 6 章中引入的环境-存储模型。

此外，我们需要引入 *方法环境* 来描述方法绑定。方法环境与第 6 章的过程环境非常相似；方法环境集合由以下给出

```
EnvM = Mnames -> Stm x EnvV.
```

由于我们不允许在方法内声明方法，运行时栈只是变量环境的列表，即运行时栈 *envl* 是以下集合的一个元素

```
Envl = EnvV*.
```

栈顶元素是当前生效的变量环境。我们写 *envl = env_v : envl'* 表示运行时栈 *envl* 以 *env_v* 作为其栈顶元素。

## 11.3 转换系统

在 *Cola* 的操作语义中，我们需要三个转换系统来描述对象的行为。






- 一个描述局部行为的局部转换系统 \((\Gamma_l, \Rightarrow_l, T_l)\)

- 一个描述对象通信能力的标记转换系统 \((\Gamma_c, \{\xleftrightarrow{a} \mid a \in A\}, T_c)\)。标记集 \(A\) 定义为
  \(A = \text{Onames} \times \text{Onames} \times \text{Mnames} \times \{?, !\}\)

- 一个描述全局行为的全局转换系统 \((\Gamma_g, \Rightarrow_g, T_g)\)。这是通过引用其他两个转换系统中的转换来完成的。

此外，我们还需要描述声明的语义。

### 11.3.1 声明

由于语句可能包含局部声明，我们也需要说明声明的语义。与 **Bip** 的语义一样，我们给出变量声明的大步语义，同样只需考虑单个变量环境如何被声明修改。我们将语义的细节留给读者作为练习。

**问题 11.1** 定义变量声明的转换规则。

### 11.3.2 局部转换系统

局部转换系统描述单个对象的行为。其形式为 \((\Gamma_l, \Rightarrow_l)\)。

中间配置是对象的瞬时描述，即对象尚未执行的语句、其存储及其运行时栈。终端配置描述执行对象的结果，即运行时栈和存储。因此
\(\Gamma_l = (\text{Stm} \times \text{Sto} \times \text{Envl}) \cup (\text{Sto} \times \text{Envl})\)。

定义 \(\Rightarrow_l\) 的转换规则本质上是 **Bims** 的小步规则。参见表 11.1。

### 11.3.3 标记转换系统

我们使用标记转换系统 \((\Gamma_c, \mathcal{A}_c, \{\xleftrightarrow{a} \mid a \in A_c\})\) 来描述对象之间的通信。其配置集 \(\Gamma_c\) 简单地是语句和对象名的对的集合，
\(\Gamma_c = (\text{Stm} \cup \{\epsilon\}) \times \text{Onames}\)。

[ASSLOCAL-SSS] \(\langle x := a, sto, envl \rangle \Rightarrow_l (sto[l \mapsto v], envl)\)
其中 \(envl = env_v : env'_l\), \(l = env_v x\)
且 \(env_v, sto \vdash a \rightsquigarrow v\)

[SKIPLOCAL-SSS] \(\langle \text{skip}, sto, envl \rangle \Rightarrow_l (sto, envl)\)

[COMP-1LOCAL-SSS]
\(\frac{\langle S_1, sto, envl \rangle \Rightarrow_l \langle S'_1, sto', envl' \rangle}{\langle S_1; S_2, sto, envl \rangle \Rightarrow_l \langle S'_1; S_2, sto', envl' \rangle}\)

[COMP-2LOCAL-SSS]
\(\frac{\langle S_1, sto, envl \rangle \Rightarrow_l \langle sto', envl' \rangle}{\langle S_1; S_2, sto, envl \rangle \Rightarrow_l \langle S_2, sto', envl' \rangle}\)

[IF-TRUELOCAL-SSS]
\(\langle \text{if } b \text{ then } S_1 \text{ else } S_2, sto, envl \rangle \Rightarrow_l \langle S_1, sto, envl \rangle\)
如果 \(env_v, sto \vdash b \rightsquigarrow \text{tt}\)，其中 \(envl = env_v : envl'\)

[IF-FALSELOCAL-SSS]
\(\langle \text{if } b \text{ then } S_1 \text{ else } S_2, sto, envl \rangle \Rightarrow_l \langle S_2, sto, envl \rangle\)
如果 \(env_v, sto \vdash b \rightsquigarrow \text{ff}\)，其中 \(envl = env_v : envl'\)

[WHILELOCAL-SSS]
\(\langle \text{while } b \text{ do } S, sto, envl \rangle \Rightarrow_l\)
\((\text{if } b \text{ then } (S; \text{while } b \text{ do } S) \text{ else skip}, sto, envl)\)

[BLOCK-1LOCAL-SSS]
\(\frac{\langle D_V, env_v, sto \rangle \rightarrow_D \langle sto', env'_v \rangle}{\langle \text{begin } D_V; S, sto, envl \rangle \Rightarrow_l \langle \text{active } S \text{ end}, sto', envl' \rangle}\)
其中 \(envl' = env'_v : envl\)
且 \(envl = env_v : envl''\)

[BLOCK-2LOCAL-SSS]
\(\frac{\langle S, sto, envl \rangle \Rightarrow_l \langle S', sto', envl' \rangle}{\langle \text{active } S \text{ end}, sto, envl \rangle \Rightarrow_l \langle \text{active } S' \text{ end}, sto', envl' \rangle}\)

[BLOCK-3LOCAL-SSS]
\(\frac{\langle S, sto, envl \rangle \Rightarrow_l \langle sto', env_v : envl' \rangle}{\langle \text{active } S \text{ end}, sto, envl \rangle \Rightarrow_l \langle sto', envl' \rangle}\)

表 11.1 局部转换系统的转换规则

转换上的标签描述通信能力：谁想要通信，涉及哪个方法，该方法属于哪个对象，以及我们处理的是请求还是许可。

[CALL_C] \quad \langle o_1 ? m, o_2 \rangle \xrightarrow{o_1.o_2.m.?} \langle \epsilon, o_2 \rangle \\
[ACCEPT_C] \quad \langle o_1 ! m, o_2 \rangle \xrightarrow{o_1.o_2.m.!} \langle \epsilon, o_2 \rangle \\
[COMP_C] \quad \frac{\langle S_1, o_1 \rangle \xrightarrow{o_1.o_2.m.d} \langle S'_1, o_1 \rangle}{\langle S_1; S_2, o_1 \rangle \xrightarrow{o_1.o_2.m.d} \langle S'_1; S_2, o_1 \rangle}
\quad \text{其中 } d \in \{?, !\}

表 11.2 标记转换系统的转换规则

因此，一个标签是一个三元组 \((o_1, o_2, d)\)，其中 \(o_1\) 和 \(o_2\) 是对象名，\(d \in \{?, !\}\) 是一个方向，

\(A_c = \mathbf{Onames} \times \mathbf{Onames} \times \mathbf{Mnames} \times \{?, !\}.\)

下面的转换
\(\langle S, o_1 \rangle \xrightarrow{o_1.o_2.m.?} \langle S', o_1 \rangle\)

应读作：对象 \(o_1\) 请求使用对象 \(o_2\) 中找到的方法 \(m\)。转换
\(\langle S, o_1 \rangle \xrightarrow{o_1.o_2.m.!} \langle S', o_1 \rangle\)

应读作：对象 \(o_1\) 被允许使用对象 \(o_2\) 中找到的方法 \(m\)。

定义标记转换关系的大部分规则可以在表 11.2 中找到。

**问题 11.2** 表 11.2 中缺少的唯一规则是求值上下文的规则。定义它。对于哪些求值上下文我们需要一条规则？

**问题 11.3** 为什么表 11.2 中没有例如 if- 和 while- 语句的规则？

### 11.3.4 全局转换系统

全局转换系统的形式为 \((\Gamma_g, \Rightarrow)\)。集合 \(\Gamma_g\) 包含三种配置：

- 初始配置是对象声明

[START_G]
D_O =>_g (S(D_O), sto_0)
where
S(e) = empty
S(object o is D_M ; S end; D_O) =
{ |(S, envl_0, upd_M (D_M, env_M^empty, o), v)| } ∪ S(D_O)

表 11.3 全局层级（1）- 初始化的转换规则

- 中间配置是由对应于并行组件的一组配置和一个由所有对象共享的存储组成的瞬时描述。

- 终端配置是存储，因为运行程序的结果将是一个修改后的存储。

因此^2

\(\Gamma_g = \mathbf{DecO} \cup (\mathcal{P}(\mathbf{Stm} \times \mathbf{EnvI} \times \mathbf{EnvM} \times \mathbf{Onames}) \times \mathbf{Sto})\)

请注意，中间配置包含每个存在对象的子配置，但这些子配置不是在 \(\Gamma_l\) 中找到的配置，因为它们不包含 Sto 的元素，因为存储现在被视为全局组件。

转换规则分为三类。表 11.3 描述了如何创建包含并行对象的“解”。在这里，我们使用一个辅助函数 S，它通过遍历对象声明列表来创建解。env_M^empty 表示空方法环境，envl_0 表示空运行时栈，sto_0 表示空存储。

**问题 11.4（重要）** 表 11.3 中的 upd_M 是一个用于更新方法环境的辅助函数。找出其定义域和值域，并给出其正式定义；你需要定义一个类似的函数，从方法局部的变量声明中提取变量环境。

其余规则描述初始化后程序的行为。首先，我们需要描述一个独立运行的对象会导致“解”发生变化（在 [LOCAL_I] 中表达）。这就是交错发生的地方

2 请记住，如果 M 是一个集合，则 P(M) 表示 M 的幂集，参见第 2.4.3 节。





| Rule | Definition |
| :--- | :--- |
| `[LOCAL1_G]` | `<S1, envl1, sto> =>g <S1', envl1', sto'>`<br>`(([S1, envl1, envM1, o1, ...], sto) =>g`<br>`(([S1', envl1', envM1, o1, ...], sto')` |
| `[LOCAL2_G]` | `<S1, envl, sto> =>g <envl, sto'>`<br>`(([S1, envl1, envM1, o1, ...], sto) =>g ([...], sto')` |

表 11.4 全局层级（2）的转换规则 - 全局与局部行为之间的连接

在我们的语义中以 *非确定性* 的形式出现；如果多个对象能够继续，则其中任何一个都能够这样做。

我们还需要一条表达已终止对象消失的规则；这就是规则 [LOCAL2G]。

其余规则描述远程过程调用如何影响“解”；它们可以在表 11.4 和表 11.5 中找到。

综合来看，这些规则描述了如果两个对象达成一致，则可以进行会合。这是使用标记转换来捕获的。

当调用对象等待方法可用时，会合开始；这就是 [BOUNJOUR_GLOBAL_SSS] 的内容。调用对象被封装，包含方法 m 的对象开始在求值上下文中执行 m 的方法体。

请注意这与第 10 章表 10.1 中过程调用的规则 [CALL_SSS] 相似。还要注意，求值上下文携带参与会合的另一个对象的名称，以便我们可以确定会合预计何时结束。

[MAINTAINANT_GLOBAL_SSS] 描述了求值上下文的行为。最后，规则 [AU_REVOIR_GLOBAL_SSS] 表示运行时栈的顶部元素被移除，并且求值上下文的封装在方法调用结束后立即消失。正是在这条规则中，我们看到了求值上下文包含远程调用中两个对象名称的重要性。

- **问题 11.5** 我们可以将简单的类概念引入 **Cola** 从而得到语言 **Ble++**（类似于第 9 章的 **Cola**）。让我们引入两个新的语法范畴：

[BOUNJOUR_GLOBAL_SSS]
--------------------------------------------------------------------------------
<S_1, o_1> ==>^{o1.o2.m} <S'_1, o_1>   <S_2, o_2> ==>^{o2.o1.m!} <S'_2, o_2>
--------------------------------------------------------------------------------
(({|(wait o_2 S'_1.envl_1.envl^M_1.o_1), (serve o_1 S end: S'_2.envl^2_2.envl^2_2.o_2)...|}, sto)) =>_o
(({|(wait o_2 S'_1.envl_1.envl^M_1.o_1), (serve o_1 S end: S'_2.envl^2_2.envl^2_2.o_2)...|}, sto)
where envl^m_1 m = (S_1.envl_2)
and envl^2_2 = envl_2 : envl_2

[MAINTAINANT_GLOBAL_SSS]
--------------------------------------------------------------------------------
<S_1, envl_1, sto> => <S'_1, envl'_1, sto'>
--------------------------------------------------------------------------------
(({|(serve o_2 S end: S.envl_1.envl^M_1.o_1)...|}, sto)) =>_o
(({|(serve o_2 S'_1 end: S.envl'_1.envl^M_1.o_1)...|}, sto')

[AU_REVOIR_GLOBAL_SSS]
--------------------------------------------------------------------------------
<S_1, envl, sto> =>_o <envl, sto'>
--------------------------------------------------------------------------------
(({|(serve o_2 S end: S.envl_1.envl^M_1.o_1), (wait o_1 S_2.envl_2.envl^2_2.o_2)...|}, sto)) =>_o
(({|(S.envl_1.envl_1.o_1), (S_2.envl_2.envl^2_2.o_2)...|}, sto')
where envl_1 = envl' : envl_1

表 11.5 全局层级（3）的转换规则 - 会合

$P \in \mathbf{Prog}$ – 程序
$D_C \in \mathbf{DecC}$ – 类声明
我们现在得到

```
P ::= D_V D_C D_O S
D_C ::= class c is D_M; end; D_C | \epsilon
D_O ::= o : c; D_O | \epsilon
```

– 其余部分与之前相同。程序现在由全局变量声明序列、类声明序列、这些类的实例声明序列和一个最终语句组成。通过扩展 **Cola** 的语义来定义 **Ble++** 的小步操作语义。*提示*：一个“分子”现在应包含对象分子所属类的名称，而不是方法环境。方法的定义现在从类库中检索（当然也应该定义类库）。

- **问题 11.6** 扩展 **Cola** 的语法，加入局部声明，使得对象可以包含子对象，方法可以包含子方法。修改 **Cola** 的语义以捕获这一点。*提示*：一个“分子”现在必须包含关于其“父分子”的信息，并且这也必须体现在通信能力的标记转换系统中。

- **问题 11.7** 扩展 **Cola** 中的方法，加入参数传递。*提示*：会合规则和方法环境集的定义必须修改。（还有其他需要修改的内容吗？）

# 函数式编程语言

本章简要介绍函数式编程语言及其结构操作语义。

在前几个节中，我们将探讨此类编程语言的特征（第 12.1 节）及其起源（第 12.2 节）。然后，在第 12.3 节中，我们简要介绍函数式编程语言的理论基础，即 $\lambda$-calculus。

最后，在第 12.4 节中，我们介绍语言 **Flan**，它是 ML 的一个子集，并展示如何为其赋予大步和小步语义。

## 12.1 什么是函数式编程语言？

在 C、Java、Pascal 和 **Bims** 等语言中，变量赋值是核心语言构造。这些语言中的程序本质上是一个高度结构化的变量赋值序列，用于更改存储的内容。具有这一核心特征的语言称为 *命令式* 语言。环境-存储模型非常适合命令式语言的语义，这并不特别令人惊讶。

然而，存在采用非常不同方法的编程语言。**函数式编程语言**是基于表达式的语言——函数式程序本质上是函数声明的集合，而不是语句序列。函数 $f$ 是在普通数学意义上的函数——给定参数 $x$，应用 $f(x)$ 的值仅取决于 $x$ 的值。

函数的方法体是一个表达式，可以由函数应用、变量和常量值构成。函数本身可以是一个值，函数的参数和结果值也可以是函数。

**纯函数式语言**仅具有这些特征，即没有赋值。Haskell (Peyton Jones, 2003) 是此类函数式语言的突出示例。非纯函数式语言向语言语法中添加了命令式特性，如赋值和命令式输入/输出语句。著名的非纯函数式语言包括 ML 家族的成员——Standard ML (SML/NJ, 2002; Paulson, 1996; Hansen and Rischel, 1999) 和 OCaml (Hickey, 2007)——以及 Lisp 的众多方言。然而，在非纯函数式语言中，通常可以将命令式特性的使用降至最低，或完全避免使用它们。

作为第一个示例，让我们看看求两个自然数最大公约数的欧几里得算法的两种不同实现。

首先，考虑 Standard ML 实现。在通常的数学表述中，函数 gcd 通常定义为

gcd(m, n) = { n if m = 0; gcd(n mod m, m) otherwise.

计算 gcd 的程序在 Standard ML 中可能如下所示：

```
fun gcd (m,n) = if m = 0 then n else gcd (n mod m,n)
```

请注意与原始定义的高度相似性。在命令式语言 Pascal (Jensen and Wirth, 1975) 中，可以编写以下实现：

```
function gcd(m,n: integer): integer
var prevm : integer
begin
  while m <> 0 do
    begin prevm := m; m:= n mod m;
    n := prevm
    end;
  gcd := n
end
```

这个小示例显示了编程风格的一个重要区别：函数式程序依赖递归，而命令式程序使用迭代。

纯函数式语言是引用透明的——在给定作用域内，表达式的所有出现都具有相同的含义。命令式编程语言并非如此。请考虑以下微小程序片段作为示例：

```
x := 1;
```



```
x := x + 1;
y := x;
```

这里变量 x 没有唯一含义，这是因为存在赋值语句。请注意，这并非我们在数学中对变量的看法；以二次方程 \(x^2 - 4x + 3 = 0\) 为例。没有人会按如下方式求解这个方程：'首先，x 是 5，然后是 7，因为 \(5^2 - 4 \cdot 7 + 3 = 0\)'。我们始终假设 x 在整个方程中代表同一个数字。

## 12.2 历史背景

函数式编程最早在20世纪50年代问世，当时John McCarthy发明了Lisp编程语言。Lisp（过去和现在都是）一个概念上简单的语言：数据是原子列表，而程序是函数定义的集合，每个定义本身也是一个列表。

在随后的岁月里，人们大量研究将函数作为计算模型以及定义程序语义的手段；后者导致了_表示语义_，即第14章的主题。1964年，Peter Landin设计了SECD机器（Landin, 1964），作为可计算函数求值的数学描述。这样一来，SECD机器预示了结构化操作语义。

两年后，Landin提出了语言ISWIM（If you See What I Mean）（Landin, 1966）。ISWIM是一种抽象编程语言，从未被实现。

ISWIM既有函数式核心，也有命令式特性，是语言ML的主要灵感来源。ML代表MetaLanguage，因为ML最初被构思为用于定理证明器LCF（Logic for Computable Functions）（Gordon _et al._, 1978）的辅助语言。1977年，ML语言的第一个实现问世。

1978年，John Backus获得了ACM图灵奖。在他的图灵讲座（Backus, 1978）中，他提出了一种名为FP（Functional Programming）的语言，其核心思想是_高阶函数_，即将函数作为参数并可以将函数作为结果返回的函数。

函数式语言社区中有两条主要的分界线：一是在非纯/纯语言之间，另一是在严格/惰性语言之间。严格语言采用按值调用参数机制，而惰性语言使用惰性求值，这是按名调用概念的一种变体。

虽然ML是一种非纯、严格的语言，但到20世纪80年代中期，已有十几种纯、惰性的函数式编程语言。其中最著名的是Miranda。然而，Miranda解释器是专有软件。1987年，达成了强烈共识，认为应成立一个委员会来为这类语言定义开放标准。结果就是语言Haskell，其第一个版本于1990年定义（Hudak et al., 2007）。

最近，微软开发了语言F#（Microsoft, 2009）。该语言是ML的一个变体，与OCaml大体兼容，并将作为.NET框架中完全支持的语言以及Visual Studio的一部分进行分发。

今天，ML方言有两大主要分支：一种以Standard ML（Milner et al., 1997）为基础，另一种以CAML（Hickey, 2007; INRIA, 1995-2005）为基础。

## 12.3 \(\lambda\)-演算

\(\lambda\)-演算为函数式编程语言提供了理论基础；它是逻辑学家Alonzo Church（1932; 1936; 1941）在20世纪30年代构思的可计算函数理论，他在形式逻辑基础方面的工作中将\(\lambda\)-演算引入为可计算函数的语言。

令 \(\lambda\)-**表达式** 为 \(\lambda\)-表达式的语法范畴，并令 \(e \in \lambda\)-**表达式**。\(\lambda\)-演算的抽象语法随后由构造规则给出

\(e ::= x \mid \lambda x.e_1 \mid e_1 e_2\)。

\(\lambda\)-演算的基本直觉是，其表达式表示控制结构。此外，语法使得描述高阶函数变得非常简单。

我们令 \(x\) 取值于一个无限变量集。抽象 \(\lambda x.e_1\) 表示一个具有参数 \(x\) 和主体 \(e_1\) 的函数。将 \(x\) 视为形式参数，将 \(e_1\) 视为过程主体。例如，\(\lambda x.x\) 可以被视为恒等函数。请注意，抽象的语法允许抽象的主体是任何 \(\lambda\)-表达式——因此抽象的主体本身也可以是一个抽象。因此，函数的返回值可以是一个函数。

还要注意，\(\lambda\)-演算中的函数是匿名的；函数在使用前不必声明。

应用 \(e_1 e_2\) 表示将函数 \(e_1\) 应用于参数 \(e_2\)。请注意，这种语法允许 \(\lambda\)-表达式以任何 \(\lambda\)-表达式作为参数，因此函数可以将函数作为参数。应用是左结合的，因此 \(e_1e_2e_3\) 表示 \((e_1e_2)e_3\)。

我们通常在表达式中加入括号，以指示应用的其他优先级选择，并且还会省略重复的 \(\lambda\)，例如，\(\lambda x.\lambda y.x\) 变为 \(\lambda xy.x\)。

一个重要的概念是*自由*变量和*约束*变量。

### 定义 12.1

\(\lambda\)-表达式中*自由变量*的集合由函数 \(FV : \lambda\text{\textbf{表达式}} \to \mathcal{P}(\text{\textbf{变量}})\) 定义，定义如下

```
FV(x) = {x}
FV(e1e2) = FV(e1) \cup FV(e2)
FV(\lambda x.e1) = FV(e1) \\ {x}
```

同样，我们可以通过函数 \(BV : \lambda\text{\textbf{表达式}} \to \mathcal{P}(\text{\textbf{变量}})\) 定义 \(\lambda\)-表达式中*约束变量*的集合，定义如下

```
BV(x) = \emptyset
BV(e1e2) = BV(e1) \cup BV(e2)
BV(\lambda x.e1) = BV(e1) \cup {x}
```

### 问题 12.2

求下列 \(\lambda\)-表达式中的自由变量和约束变量：

- 1. \(\lambda x.xxy\)
- 2. \(\lambda xyz.zx(yz)\)
- 3. \(\lambda xy.z\)

### 片刻思考 12.3 \(\lambda\)-演算中是否存在作用域规则？

### 片刻思考 12.4

变量能否在同一个表达式中既是自由变量又是约束变量？

\(\lambda\)-演算的操作语义由转移系统 \((\lambda\text{\textbf{表达式}}, \to, \lambda\text{\textbf{表达式}})\) 给出，是一种小步语义。只有一条规则，即 \(\beta\)-约简。该规则描述了当 \(e_1\) 是抽象时，如何对应用 \(e_1e_2\) 进行求值：参数（实际参数）\(e_2\) 替换 \(e_1\) 主体中出现的每个形式参数。

```
[BETA] (\lambda x.e1)e2 -> e1[x \mapsto e2].
```

### 片刻思考 12.5 这是哪种参数机制？

替换的定义有些复杂，因为我们必须避免捕获自由变量。请将此与第7.5节按名调用设置中替换的复杂定义进行比较。

### 定义 12.6 \( e_1[x \mapsto e_2] \)，将 \( e_2 \) 替换为 \( e_1 \) 中变量 \( x \) 的所有自由出现，按 \( e_1 \) 的结构归纳定义如下

```
(e'e'')[x \mapsto e_2] = e'[x \mapsto e_2]e''[x \mapsto e_2]

y[x \mapsto e_2] = \begin{cases} y & \text{if } y \neq x \\ e_2 & \text{if } y = x \end{cases}

(\lambda y.e')[x \mapsto e_2] = \begin{cases} \lambda y.e' & \text{if } y = x \\ \lambda y.(e'[x \mapsto e_2]) & \text{if } y \neq x \text{ and } y \notin FV(e_2) \\ \lambda z.((e'[y \mapsto z])[x \mapsto e_2]) & \text{if } y \neq x \text{ and } y \in FV(e_2) \end{cases}
```

其中 \( z \) 是一个新鲜变量，即 \( z \neq x \)、\( z \notin FV(e_2) \) 且 \( z \notin FV(\lambda y.e') \)。

### 问题 12.7 执行以下替换：

- 1. \( (\lambda x.xx)[x \mapsto xx] \)
- 2. \( (\lambda x.yx)[z \mapsto y] \)
- 3. \( (\lambda x.x)(\lambda y.yx)[x \mapsto xy] \)
- 4. \( ((\lambda x.yx)y)[x \mapsto \lambda x.yy] \)

我们常常希望重命名约束变量；在替换的定义中，这是必不可少的，因为我们需要防止名称冲突。这种约束变量重命名的概念也称为α转换（参见第7.5.4节，第109页），并由以下规则定义

```
[ALPHA] \quad \lambda x.e \rightarrow \lambda y.e[x \mapsto y] \quad y \notin FV(e).
```

### 问题 12.8 使用[ALPHA]和[BETA]规则约简 \( (\lambda yz.y)p(\lambda x.x) 。接下来，尝试约简 \( (\lambda x.xx)(\lambda x.xx) \)。

### 12.3.1 应用\(\lambda\)-演算

Church（1936）的一个早期重要结果是，\(\lambda\)-演算是一种通用计算模型。非正式地说，这意味着任何算法都可以在其中表达，即 \(\lambda\)-演算是图灵完备的。\(^1\) 另一方面，在这种非常简单的语言中表达算法非常乏味。因此，通常的做法是用数据值（例如整数）和基本函数（例如整数算术）扩展抽象语法。所得语言称为*应用\(\lambda\)-演算*。

令 \( c \in \lambda\text{-Con} \)，其中 \(\lambda\text{-Con}\) 是一组*常量*。那么构造规则为

```
c ::= x \mid \lambda x.e_1 \mid e_1 e_2 \mid c.
```

\(^1\) 另见第29页的脚注。





函数式编程语言本质上只是一种应用的 \(\lambda\)-演算。

我们现在必须描述常量的行为。我们可以 *either* 通过添加一些描述常量预期行为的规则来做到这一点，例如

```
[PLUSCONST] Plus n1 n2 -> N[n1] + N[n2]
```

或者引入一个函数 apply，该函数对每个常量 c 返回将 c 应用于其参数的结果。

规则 [PLUSCONST] 对应于令

```
apply(Plus, n1, n2) = N[n1] + N[n2].
```

在以下内容中，我们将使用后一种方法。

## 12.4 Flan - 一种简单的函数式语言

我们现在介绍 Flan，这是一种严格的、纯函数式编程语言，是 ML 的一个子集。

### 12.4.1 抽象语法

令 Fexp 表示 Flan 程序（或表达式，如果你愿意）的语法范畴，令 Fcon 表示 Flan 常量的语法范畴，令 Var 表示变量集合。

令 e ∈ Fexp，c ∈ Fcon 且 f, x ∈ Var。形成规则如下

```
e ::= x | c | (e1, e2) | e1 e2 | if e0 then e1 else e2 |
      fn x.e | let x = e1 in e2 | letrec x = e1 in e2

c ::= n | True | False | Plus | Times | Minus | Equal | Not | IsZero
```

fn x.e 表示具有参数 x 和主体 e 的函数。函数应用通过表达式的并置表示，因此所有函数都恰好有一个参数。与 λ-演算的相似性是非常刻意的 - Flan 只是扩展了局部声明、条件语句和对子的应用 λ-演算。

局部声明可以是递归的或非递归的。如果 letrec x = e1 in e2 在 e1 中出现 x，我们将此视为对 x 的递归调用。但在声明 let x = e1 in e2 中，如果 x 出现在 e1 中，则情况并非如此 - 在这里，e1 中找到的 x 必须在其他地方声明，这才有意义。

### 示例 12.9 阶乘函数 n! = n · (n − 1) ··· 1 可以在 Flan 中实现为

```
fn y. letrec fac = fn x.
   if IsZero(x) then 1
   else Times x (fac (Minus x 1))
in
   fac y
```

### 示例 12.10 Flan 函数

```
fn f. fn x. let twice =
   g (g x)
in
   twice f
```

定义了一个函数，该函数将函数 f 作为参数，并返回一个函数，该函数将 f 应用于其参数两次。

### 12.4.2 Flan 的大步语义

在我们的大步语义中，转换形式为 env ⊢ e → v，其中 env ∈ Env。这应当这样读：给定环境 env 中的绑定，表达式 e 求值为值 v。在我们的环境中，我们保留当前已知的绑定。因此这里

Env = Var → Values

值集合 Values 包含以下内容：

- Fcon 中的所有常量都是值，因此 Fcon ⊆ Values
- 所有闭包 ⟨x, e, env⟩ 都是值
- 所有递归闭包 ⟨f, x, e, env⟩ 都是值。

换句话说，我们有

Values = Fcon ∪ Fexp × Fexp ∪ Var × Var × Fexp × Fexp × Env.

正如该定义所示，环境集合再次被递归定义。注意其与第 6.6.3 节中 EnvP 定义的相似之处。

在以下转换规则中，环境在我们对 [VARfun-bss] 中的变量求值时发挥作用（我们在环境中查找值），当我们在 [LET-FUN-bss] 中到达局部声明时（我们将局部变量及其值的信息添加到环境中），以及当我们

| 规则 | 定义 |
|------|------|
| [VARFUN-BSS] | env ⊢ x -> v where env x = v |
| [CONSTFUN-BSS] | env ⊢ c -> c |
| [PAIRFUN] | env ⊢ e1 -> v1 env ⊢ e2 -> v2 / env ⊢ (e1, e2) -> (v1, v2) |
| [APP-1FUN-BSS] | env ⊢ e1 -> (x, e, env') env ⊢ e2 -> v env'[x ↦ v] ⊢ e -> v' / env ⊢ e1 e2 -> v' |
| [APP-2FUN-BSS] | env ⊢ e1 -> c env ⊢ e2 -> v' where apply(c, v) = v' / env ⊢ e1 e2 -> v' |
| [IF-1FUN-BSS] | env ⊢ e0 -> True env ⊢ e1 -> v / env ⊢ if e0 then e1 else e2 -> v |
| [IF-2FUN-BSS] | env ⊢ e0 -> False env ⊢ e2 -> v / env ⊢ if e0 then e1 else e2 -> v |
| [FNFUN-BSS] | env ⊢ fn x.e -> <x, e, env> |
| [LETFUN-BSS] | env ⊢ e1 -> v env[x ↦ v] ⊢ e2 -> v' / env ⊢ let x = e1 in e2 -> v' |
| [LETRECFUN-BSS] | env ⊢ e1 -> <x, e, env'> env[f ↦ <f, x, e, env'>] ⊢ e2 -> v2 / env ⊢ letrec f = e1 in e2 -> v2 |
| [APP-3FUN-BSS] | env ⊢ e1 -> <f, x, e, env'> env ⊢ e2 -> v env'[x ↦ v, f ↦ <f, x, e, env'>] ⊢ e -> v' / env ⊢ e1 e2 -> v' |

表 12.1 Flan 的大步语义

到达递归局部声明 [LETRECFUN-BSS]（我们还需要添加关于递归函数名称的信息）。

我们的转换系统是 (Fexp ∪ Values, ->, Values)。-> 的规则可以在表 12.1 中找到。

### 问题 12.11

在 Flan 中编写 gcd 程序，并通过为合适的大步转换构建推导树来找到 gcd(3,2)。

### 问题 12.12

表 12.1 的语义是按值调用语义。修改语义使其成为按名调用语义，并

| 规则 | 语义 |
|------|------|
| [PAIR-1-FUN-SSS] | e1 => e1'<br>(e1, e2) => (e1', e2) |
| [PAIR-2-FUN-SSS] | e2 => e2'<br>(e1, e2) => (e1, e2') |
| [LET-1-FUN-SSS] | e1 => e1'<br>let x = e1 in e2 => let x = e1' in e2 |
| [LET-2-FUN-SSS] | let x = v in e2 => e2[x -> v] |
| [APP-1-FUN-SSS] | e2 => e2'<br>e1 e2 => e1 e2' |
| [APP-2-FUN-SSS] | e1 => e1'<br>v e1 => v e1' |
| [APP-3-FUN-SSS] | (fn x.e) v => e[x -> v] |
| [APP-4-FUN-SSS] | c v => apply(c, v) |

表 12.2 Flan 的部分小步语义

通过适当的程序示例表明两种语义不等价。

### 问题 12.13 在 SML 中实现 Flan 的大步语义。

### 12.4.3 Flan 的小步语义

当然，也可以为 Flan 给出小步语义。这里的转换系统是 (Fexp ∪ Values, =>, Values)，其中 => 由表 12.2 中的规则定义 - 以及条件语句和递归局部声明的规则，此处未展示。在该语义中，我们使用替代而不是环境；我们将替代的定义留给读者作为练习。

请注意，小步语义让人联想到应用 λ-演算的归约规则。还要注意，我们的语义是按值调用语义，因为应用的参数必须是一个值（并应用于抽象），应用本身才能归约。

### 问题 12.14 给出 Flan 中替代的归纳定义。提示：该定义在精神上与 λ-演算中的替代定义相似。

### 问题 12.15 将缺失的规则添加到表 12.2 中！

### 一瞬间的思考 12.16 我们如何修改表 12.2 的语义以使其成为 Flan 的按名调用语义？

## 12.5 进一步阅读

函数式编程语言提供了编程语言语义与编程语言设计和实现之间相互作用的良好示例。

编程语言语义的一个重要主题是 *types*，这里的许多核心见解源于对函数式编程语言的研究。在第 13 章中，我们描述了 **Flan** 的类型系统。

在 20 世纪 90 年代，研究人员试图将并行编程的概念整合到函数式编程中。两个突出的例子是 Concurrent ML (Reppy, 1992) 和 Facile (Giacalone *et al.*, 1989)。两者都基于 Standard ML，使用其实现和类型系统。此外，两者都具有同步的、基于通道的通信，类似于第 8 章中使用的通信，作为进程间通信的手段。

# PART IV

# 相关主题

# 类型化编程语言

在本章中，我们将探讨类型。我们为第 7 章中介绍的命令式语言 **Bump** 提供了一个类型系统，并为第 12 章中的函数式语言 **Flan** 提供了另一个类型系统。我们表明，在我们拥有的运行时语义下，这两个类型系统都是健全的。由此我们的意思是，类型正确的程序永远不会出现类型系统旨在防止的运行时错误。

本章仅旨在作为简短的介绍；对于编程语言类型系统的非常彻底的处理，强烈推荐 Pierce 的优秀书籍 (Pierce, 2002)。

## 13.1 类型系统

当今大多数编程语言都包含某种类型系统，该系统定义了一种对语法实体进行分类的方法。一些语言（如 C）具有非常简单的类型系统，而其他语言，尤其是 ML 家族语言（Milner *et al.*, 1997; INRIA, 1995–2005）和 Haskell (Peyton Jones, 2003) 等函数式语言，具有非常强大的类型系统。

### 13.1.1 类型系统有什么用？

引入类型概念的第一个非常重要的原因是，某些运行时错误可以通过简单的编译时分析来避免。考虑一个简单的表达式

```
7 + (2=3) .
```

直觉上，这应该说不通。7 是一个数字，将求值为整数 7，而 (2=3) 是一个布尔表达式，将求值为一个



真值。如果 *Bump* 解释器尝试对上述表达式求值，将导致运行时错误。

因此，如果我们为每个表达式赋予一个类型，该类型要么是整数类型 Int，要么是真值类型 Bool，并且要求在求和表达式 a₁ + a₂ 中两个子表达式都必须具有类型 Int，那么我们就可以立即排除像上面那样不幸的示例。类型的使用在计算机和网络安全的程序分析环境中已变得重要。

引入类型概念的另一个原因是，编译时的数据分类有助于更好的内存分配和更高的效率。例如，浮点数、布尔值、整数和字符串具有不同的内存需求。

引入类型的第三个原因是可读性。如果大型程序的变量根据其类型进行标记，且其过程/方法/函数根据其参数和返回值的类型进行标记，那么通常更易于阅读。

### 13.1.2 类型系统的组成部分

类型系统的概念起源于逻辑。最初，该思想由伯特兰·罗素和阿尔弗雷德·诺斯·怀特海在 *数学原理*（Russell and Whitehead, 1910）中提出，以处理集合论基础中的悖论。对编程语言理论尤其重要的后续发展是 Church 的 λ-演算类型系统（Church, 1940）。

本章的介绍将揭示，定义类型系统的方式在许多方面与定义结构化操作语义的方式相似。特别是，在这两种情况下，定义都是语法导向的，并包含一组规则。

类型系统的定义必须包含以下内容。

- 对 *类型* 语法范畴的定义。
- 对编程语言中每个语法范畴的元素，定义 *类型判断* 的形式。
- 对每个语法范畴的元素，定义一组 *类型规则*，用于定义有效的类型判断。

### 13.1.3 类型检查与类型推断

传统上，类型系统通过 *类型检查* 对程序进行分类：给定程序 P 中数据实体的类型赋值，检查 $P$ 是否类型正确，即不包含类型错误。类型编程语言的实现将类型检查器作为解析和翻译过程的早期部分。因此，类型系统的一个自然要求是类型检查是一个 *有效* 的概念，这意味着存在一个算法，可以确定程序 $P$ 是否类型正确。

在 Milner（Milner, 1978）的开创性工作之后，*类型推断* 的概念变得越来越重要。类型推断可以被视为类型检查的逆问题：给定一个程序 $P$，我们能否构造一个类型赋值，使 $P$ 类型正确？许多函数式语言的实现，包括 ML 家族（Milner *等人*，1997; INRIA, 1995-2005; Hickey, 2007）和 Haskell（Peyton Jones, 2003），都将类型推断作为核心方面。

## 13.2 类型化的 **Bump**

在本节中，我们将描述一个针对 **Bump** 的类型系统。在本节结束时，我们将描述一个将我们的语义与类型系统的属性联系起来的结果。

### 13.2.1 抽象语法

为了更好地说明发生的情况，我们在此用表达式的语法范畴 **Exp**（由 $e$ 遍历）替换了语法范畴 **Aexp** 和 **Bexp**。此外，我们要求变量声明包含类型信息。

在以下内容中，$T$ 将遍历类型的语法范畴 **Types**。我们将在第 13.2.3 节中定义 **Types** 的元素。

```
e ::= e1 = e2 | e1 < e2 | ~e1 | e1 /\ e2 | (e1)
| n | x | e1+e2 | e1*e2 | e1-e2 | (e1)
Dv ::= T var x := e; Dv | epsilon
S ::= x := e | skip | S1; S2 | if e then S1 else S2
| while e do S | begin Dv Dp S end | call p(e)
Dv ::= T var x := e; Dv | epsilon
Dp ::= proc p(T x) is S; Dp | epsilon
```

[plus-bump_bs]
env_v, sto |- e1 ->_t v1   env_v, sto |- e2 ->_t v2
-----------------------------------------------
env_v, sto |- e1+e2 ->_t v
where v = v1 + v2

[minus-bump_bs]
env_v, sto |- e1 ->_t v1   env_v, sto |- e2 ->_t v2
-----------------------------------------------
env_v, sto |- e1-e2 ->_t v
where v = v1 - v2

[mult-bump_bs]
env_v, sto |- e1 ->_t v1   env_v, sto |- e2 ->_t v2
-----------------------------------------------
env_v, sto |- e1*e2 ->_t v
where v = v1 . v2

[parent-bump_bs]
env_v, sto |- e1 ->_t v1
-----------------------
env_v, sto |- (e1) ->_t v1

[num-bump_bs]
env_v, sto |- n ->_t v if N[[n]] = v

[var-bump_bs]
env_v, sto |- x ->_t v if env_v x = l and sto l = v

表 13.1 Expr（算术部分）的大步操作语义

### 13.2.2 语义

Bump 的语义做了略微修订，因为我们现在只有一个表达式的语法范畴，并且现在可以有布尔值变量。

对于表达式，我们定义转换系统

```
(Exp U Z U {tt, ff}, ->, Z U {tt, ff}),
```

其中，转换关系由表 13.1 中的规则以及布尔运算的附加规则定义。后者规则在此未展示，但非常直观。

### 13.2.3 Bump 中的类型

类型的语法范畴称为 Types，由 T 遍历。该范畴的一个子集是基类型集，由元变量 B 遍历。我们在以下内容中提出的类型规则将保证表达式的类型始终是基类型。

声明或语句的类型将简单地是 ok；我们说该声明或语句是类型正确的。

```
[ASS-BUMP_BSS]
env_v, env_p |- <x := e, sto> ->_e sto[l |-> v]
where env_v, sto |- e ->_e v and env_v x = l

[SKIP-BUMP_BSS]
env_v, env_p |- <skip, sto> ->_e sto

[COMP-BUMP_BSS]
env_v, env_p |- <S_1, sto> ->_e sto''
env_v, env_p |- <S_2, sto''> ->_e sto'
---------------------------------------
env_v, env_p |- <S_1; S_2, sto> ->_e sto'

[IF-TRUE-BUMP_BSS]
env_v, env_p |- <S_1, sto> ->_e sto'
---------------------------------------
env_v, env_p |- <if e then S_1 else S_2, sto> ->_e sto'
if env_v, sto |- e ->_e tt

[IF-FALSE-BUMP_BSS]
env_v, env_p |- <S_2, sto> ->_e sto'
---------------------------------------
env_v, env_p |- <if e then S_1 else S_2, sto> ->_e sto'
if env_v, sto |- e ->_e ff

[WHILE-TRUE-BUMP_BSS]
env_v, env_p |- <S, sto> ->_e sto''
env_v, env_p |- <while e do S, sto''> ->_e sto'
-----------------------------------------------
env_v, env_p |- <while e do S, sto> ->_e sto'
if env_v, sto |- e ->_e tt

[WHILE-FALSE-BUMP_BSS]
env_v, env_p |- <while e do S, sto> ->_e sto'
if env_v, sto |- e ->_e ff

[BLOCK-BUMP_BSS]
<D_V, env_v, sto> ->_DV (env_v', sto'')
env_v' |- <D_P, env_p> ->_DP env_p'
env_v', env_p |- <S, sto''> ->_e sto'
-----------------------------------------
env_v, env_p |- <begin D_V D_P S end, sto> ->_e sto'
```

表 13.2 Bump 语句的大步转换规则（过程调用除外）

过程的类型是复合类型 x : B -> ok，其读法如下：如果我们知道形式参数的类型是 B，那么过程的主体将是类型正确的。

总而言之，类型的构造规则为

B ::= Int | Bool

T ::= B | x : B -> ok.

### 13.2.4 类型环境

在带有变量的语言的操作语义中，我们必须跟踪变量的值。这是通过使语义相对于 Bump 的状态来完成的，或者，在后续扩展的情况下，通过变量环境和存储来完成。

在我们现在提出的类型系统中，我们使用类似的记法：类型环境跟踪变量和过程名称的类型。

**定义 13.1** (类型环境) 类型环境是一个偏函数 \( E : \text{Var} \cup \text{Pnames} \rightarrow \text{Types} \)。

**定义 13.2** (类型环境的更新) 我们写 \( E[x \mapsto T] \) 表示由以下定义的类型环境 \( E' \)：

```
E'(y) = \begin{cases} E(y) & \text{if } y \neq x \\ T & \text{if } y = x . \end{cases}
```

### 13.2.5 类型赋予

我们现在描述类型系统的核心，即定义如何将类型赋予语法实体的规则。我们需要描述如何为每个语法范畴进行此类型赋予。

### 表达式的类型规则

类型判断 \( E \vdash e : T \) 应读为：在类型环境 \( E \) 的类型绑定下，$e$ 具有类型 $T$。

我们通过表 13.3 中的规则定义类型判断。一个基本的类型规则是 (VAREXP)，因为这是调用类型环境以查找 $x$ 类型的规则。

### 声明的类型规则

在非空声明的类型规则中，我们定义辅助函数 \( E(D_V, E) \) 和 \( E(D_P, E) \)，它们返回在从类型环境 \( E \) 开始时，由声明 \( D_V \) 或 \( D_P \) 生成的更新类型环境。该函数定义如下：


### 表 13.3 Bump 表达式的类型规则

| 规则 | 前提 | 结论 |
|------|------|------|
| [SUBSEXP] | E |- e1 : Int<br>E |- e2 : Int | E |- e1 - e2 : Int |
| [NUMEXP] | — | E |- n : Int |
| [ADDEXP] | E |- e1 : Int<br>E |- e2 : Int | E |- e1 + e2 : Int |
| [VAREXP] | E(x) = T | E |- x : T |
| [MULTEXP] | E |- e1 : Int<br>E |- e2 : Int | E |- e1 * e2 : Int |
| [PARENEXP] | E |- e1 : T | E |- (e1) : T |
| [EQUALEXP] | E |- e1 : T<br>E |- e2 : T | E |- e1 = e2 : Bool |
| [ANDEXP] | E |- e1 : Bool<br>E |- e2 : Bool | E |- e1 /\ e2 : Bool |
| [NEGEXP] | E |- e1 : Bool | E |- ¬e1 : Bool |

### 表 13.4 Bump 中变量和过程声明的类型规则

| 规则 | 前提 | 结论 |
|------|------|------|
| [EMPTYDEC] | — | E |- ε : ok |
| [VARDEC] | E[x ↦ T] |- D_V : ok<br>E |- a : T | E |- var T x := a; D_V : ok |
| [PROCDEC] | E[p ↦ (x : T → ok)] |- D_P : ok | E |- proc p(T x) is S; D_P : ok |

```
E(ε, E) = E
E(var T x; D_V, E) = E(D_V, E[x ↦ T])
E(proc p(T x) is S; D_P, E) = E(D_P, E[p ↦ (x : T) → ok]).
```

请注意，在检查其余声明时，我们会为正在声明的变量或过程添加一个类型假设。

## 语句的类型规则

类型规则如表 13.5 所示。在规则 [BLOCKSTM] 中，我们需要在已添加来自局部声明的类型假设的类型环境中对块体进行类型检查。

### 表 13.5 Bump 语句的类型规则

| 规则 | 前提 | 结论 |
|------|------|------|
| [SKIPSTM] | — | E |- skip : ok |
| [ASSSTM] | E |- x : T<br>E |- a : T | E |- x := a : ok |
| [IFSTM] | E |- e : Bool<br>E |- S1 : ok<br>E |- S2 : ok | E |- if e then S1 else S2 : ok |
| [WHILESTM] | E |- e : Bool<br>E |- S : ok | E |- while e do S : ok |
| [COMPSTM] | E |- S1 : ok<br>E |- S2 : ok | E |- S1;S2 : ok |
| [BLOCKSTM] | E |- D_V : ok<br>E_1 |- D_P : ok<br>E_2 |- S : ok | E |- begin D_V D_P S end : ok |
| [CALLSTM] | E |- p : (x : T → ok)<br>E |- e : T | E |- call p(e) : ok |

其中 E_1 = E(D_V, E)
且 E_2 = E(D_P, E_1)

### 13.2.6 安全性质

每个类型系统都应当是安全的。由此我们意味着，如果一个项是良类型的，那么该项的某些性质被保证成立。在我们的情况中，我们期望，除此之外，如果 E |- e : T，那么 e 将求值为类型 T 所表示的集合中的一个值。此外，例如，我们期望，在 while 循环 while b do S 中，b 将求值为一个真值。

为反映这一点，我们必须精确定义类型所表示的内容。基础类型应当表示集合。类型 Int 表示集合 Z，类型 Bool 表示真值集合 {tt, ff}。令 set(T) 表示与类型 T 对应的集合。

我们还需要精确说明，类型环境 E 的绑定应与环境-存储对中发现的值绑定相对应。例如，如果 x 的类型为 Int，那么 x 的位置应包含一个整数值。

**定义 13.3**（变量的一致性）如果对于任意变量 x，当 E(x) = T 时，env_V(x) = l 且 sto(l) = v，其中 v ∈ set(T)，则一对 (env_V, sto) 与类型环境 E 一致。

**定理 13.4**（表达式的安全性）假设 (env_V, sto) 与类型环境 E 一致，且 E |- e : T。则 env_V, sto |- e -> v 且 v ∈ set(T)。

**证明** 这是一个对所有良类型项陈述性质的结果。因此，我们通过对 E |- e : T 的推导树深度进行归纳来证明此定理。

n = 0：此处需考虑两种情况。

- 如果 E |- e : T 是使用 [VAREXP] 得出的，那么对于某个变量 x，e = x，并且由于 E 与 (env_V, sto) 一致，我们有 sto(env_V(x)) = v，其中 v ∈ set(T)。所需性质现在立即可见成立。
- 如果 E |- e : Int，则 e 是某个数值 n，且 env_V, sto |- e ->_e v，其中 N[n] = v。由于 N : Aexp -> Z，我们有 v ∈ Z。由于 Z = set(Int)，因此此处性质成立。

假设对所有 j <= n 成立，证明 n + 1：假设 E |- e : T 的推导树高度为 n + 1，则必须使用了上述基础情况未涵盖的某条规则。我们必须逐一考虑每条规则。所有情况都类似，因此此处仅给出其中一种情况的证明。

假设 [ADDEXP] 是最后使用的规则。E |- e_1 + e_2 : Int 的推导树高度为 j_1 <= n，E |- e_2 : Int 的推导树高度为 j_2 <= n。根据归纳假设，我们有 env_V, sto |- e_1 ->_e v_1，其中 v_1 ∈ Z，以及 env_V, sto |- e_2 ->_e v_2，其中 v_2 ∈ Z。根据转换规则 [PLUS-BUMP-SS]，我们有 env_V, sto |- e_1 + e_2 ->_e v_1 + v_2，显然 v_1 + v_2 ∈ Z 且 Z = set(Int)，正如我们需要证明的那样。

**定理 13.5**（变量声明的安全性）假设 (env_V, sto) 与类型环境 E 一致，且 E |- D_V : ok。则

- <D_V, sto, env_V> -> (env'_V, sto')，其中 (env'_V, sto') 与 E 一致
- |-_E <D_V, sto, env_V> != wrong。

**证明** 这是一个对所有良类型变量声明陈述性质的结果。因此，我们通过对 $E \vdash D_V : \text{ok}$ 的推导树深度进行归纳来证明此定理。要表明一个配置不会导致 wrong，我们表明错误谓词定义中的条件不适用。

### 表 13.6 变量声明的错误谓词

| 规则 | 条件 |
|------|------|
| [DECLERROR] | ⊢_E (x := e; D_V, sto, env_V) → wrong 如果 E(x) = T 但 env_V, sto ⊢+_E e → v 其中 v ∉ set(T) 或 ⊢+_E (D_V, env_V, sto) → wrong |

$n=0$：此处唯一的情况是 [EMPTYDEC]。由于 $\langle \epsilon, sto, env_V \rangle \to env_V$ 且错误谓词未为空声明定义，结果立即成立。

假设对 $j \le n$ 成立，证明 $n+1$：如果推导树高度为 $n+1$，则最后一条规则必须是 [VARDEC]。根据定理 13.4，我们有 $env_V, sto \vdash a \to_e v$，其中 $v \in \text{set}(T)$。我们现在看到，$E[x \mapsto T]$ 与 $(env_V[x \mapsto l, next \mapsto new\ l], sto[l \mapsto v])$ 一致，因此可以应用归纳假设。归纳假设指出，当 $\langle D_V, sto[l \mapsto v], env_V[x \mapsto l, next \mapsto new\ l] \rangle \langle env'_V, sto' \rangle$ 时，$E[x \mapsto T]$ 与 $(env'_V, sto')$ 一致。那么，显然 $E$ 也与 $(env_V, sto')$ 一致。此外，根据归纳假设，我们有 $\vdash_E \langle D_V, sto, env_V \rangle \neq \text{wrong}$，因此错误谓词的条件不适用。证明完成。

**定义 13.6**（过程名称的一致性）如果对于任意过程名称 $p$，当 $E(p) = x : T \to \text{ok}$ 时，$env_P = (x, S, env'_V, env'_P)$ 且 $E, x : T \vdash S : \text{ok}$，则过程环境 $env_P$ 与类型环境 $E$ 一致。

**定理 13.7**（过程声明的安全性）设 $env_V$ 为变量环境。假设存在一个 $sto$，使得 $(env_V, sto)$ 与类型环境 $E$ 一致，且 $E \vdash D_P : \text{ok}$。则 $env_V \vdash \langle D_P, env_P \rangle \to env'_P$，其中 $env'_P$ 与 $E$ 一致。

**证明** 此证明留给读者作为练习。

**问题 13.8** 证明定理 13.7。

### 表 13.7 语句的错误谓词

| 规则 | 条件 |
|------|------|
| [ASSERROR] | env_V, env_P ⊢_E (x := e, sto) → wrong 如果 E(x) = T 但 env_V, sto ⊢_E e → v 其中 v ∉ set(T) |
| [COMPERROR] | env_V, env_P ⊢_E (S1;S2, sto) → wrong 如果 env_V, env_P ⊢_E (S1, sto) → wrong 或 env_V, env_P ⊢_E (S1, sto) → sto' 但 env_V, env_P ⊢_E (S2, sto') → wrong |
| [IFERROR] | env_V, env_P ⊢_E (if e then S1 else S2, sto) → wrong 如果 env_V, sto ⊢_E e → v 其中 v ∉ {tt, ff} 或 env_V, sto ⊢_E e → # 但 env_V, env_P ⊢_E (S1, sto) → wrong 或 env_V, sto ⊢_E e → ff 但 env_V, env_P ⊢_E (S2, sto') → wrong |
| [WHILEERROR] | env_V, env_P ⊢_E (while e do S, sto) → wrong 如果 env_V, sto ⊢_E e → v 其中 v ∉ {tt, ff} 或 env_V, sto ⊢_E e → # 但 env_V, env_P ⊢_E (S, sto) → wrong 或 env_V, sto ⊢_E e → # 且 env_V, env_P ⊢_E (S, sto) → sto' 但 env_V, env_P ⊢_E (while e do S, sto') → wrong |
| [BLOCKERROR] | env_V, env_P ⊢_E (begin D_V D_P S end, sto) → wrong 如果 env_V, env_P ⊢_E (S, sto) → wrong 或 ⊢_E (D_V, sto, env_V) → wrong |
| [CALLERROR] | env_V, env_P ⊢_E (call p(e), sto) → wrong 如果 E(p) = T → ok 但 env_V, sto ⊢_E e → v 其中 v ∉ set(T) |

我们的类型系统的主定理指出，良类型语句不会导致某些类型的错误。为了精确说明在我们的设置中什么是错误，我们在表 13.7 中定义了一个错误谓词。其思想是，如果语句 S 将错误类型的值赋给变量，或者 S 中出现的表达式不是良类型的，那么语句 S 会导致错误。

由于语句包含变量初始化的变量声明，我们还需要在变量声明上定义一个错误谓词。该定义可在表 13.6 中找到，它使用了与赋值类似的条件。




定理 13.9（语句安全性）假设 $(env_V, sto)$ 和 $env_P$ 与类型环境 $E$ 一致，且 $E \vdash S : \text{ok}$。那么，如果 $env_V, env_P \vdash \langle S, sto \rangle \to sto'$，则 $E$ 与 $(env_V, sto')$ 一致，且 $env_V, env_P \vdash \langle S, sto \rangle \not\to \text{wrong}$。

证明 在本定理中，我们陈述了所有转换的一个性质，因此证明通过对转换 $env_V, env_P \vdash \langle S, sto \rangle \to sto'$ 的推导树高度进行归纳。

$n = 0$: 这里有两种情况需要考虑。

- 如果使用了 [SKIP-BUMPss]，结论立即成立，因为 $env_V, env_P \vdash \langle \text{skip}, sto \rangle \to sto$ 且错误谓词对 skip 未定义。

- 如果使用了 [ASS-BUMPss]，则 $S$ 为 $x := e$ 且 $E \vdash e : T$，其中 $E(x) = T$。但根据定理 13.4，我们有 $env_V, sto \vdash e \to v$ 且 $v$ 属于 $\text{set}(T)$，因此错误谓词不适用。此外，由此还可得出，对 $(env_V, sto[t \mapsto v])$ 与 $E$ 一致。

假设对 $j \le n$ 成立，证明对 $n + 1$：下面我们只描述两种情况，即调用了关于类型系统的先前定理的情况。其余情况均类似或更简单，读者可将其作为练习自行完成。

- 考虑规则 [WHILE-TRUE-BUMPss]。这里前提告诉我们，对于某个 $sto'$，有 $env_V, env_P \vdash \langle S, sto \rangle \to sto'$，且 $env_V, env_P \vdash \langle \text{while } e \text{ do } S, sto' \rangle \to sto''$。由于 $E \vdash \text{while } e \text{ do } S : \text{ok}$，我们有 $E \vdash S : \text{ok}$，因此根据归纳假设，我们有 $env_V, env_P \vdash \langle S, sto \rangle \not\to \text{wrong}$ 和 $env_V, env_P \vdash \langle \text{while } e \text{ do } S, sto' \rangle \not\to \text{wrong}$。因此，在这种情况下，错误谓词的任何条件都不会成立，所以我们得出 $env_V, env_P \vdash \langle \text{while } e \text{ do } S, sto \rangle \not\to \text{wrong}$。此外，根据归纳假设，我们有 $E$ 与 $(env_V, sto')$ 一致，且与 $(env_V, sto')$ 一致；后者是剩余需要证明的部分。

- 考虑规则 [BLOCK-BUMPss]。在这种情况下，前提告诉我们以下内容：$\langle Dv, env_V, sto \rangle \to_{Dv} (env_V', sto'')$，即 $env_V' \vdash \langle Dp, env_P \rangle \to env_P'$，以及 $env_V', env_P \vdash \langle S, sto'' \rangle \to sto'$。用于得出该代码块类型正确的类型规则只能是 [BLOCKstm]。归纳假设随后告诉我们，对 $(env_V', sto'')$ 与 $E1$ 一致，$env_V'$ 与 $E2$ 一致，且 $(env_V', sto')$ 与 $E2$ 一致。由于 $env_V'$ 扩展了 $env_V$，且 $E2$ 扩展了 $E$，为至少变量集合 $\text{dom}(env_V') \setminus \text{dom}(env_V)$ 中的变量提供了绑定，因此我们得到 $E$ 与 $(env_V, sto')$ 一致。

要证明错误谓词不成立，首先注意，根据定理 13.5，$E$ 与 $(env_V, sto'')$ 一致，根据定理 13.6，$E$ 与 $env_P'$ 一致。然后我们可以使用归纳假设得出 $env_V', env_P \vdash_E (S, sto'') \neq \mathbf{wrong}$。因此，错误谓词的条件不适用。

### 13.2.7 类型系统的局限性

我们的类型系统捕获了一类运行时错误，但需要付出代价。某些可以无问题执行的语句会被类型系统拒绝。

我们说，语句 $S$ 相对于类型环境 $E$、$(env_V, env_P)$ 和 $sto$ 是安全的，如果 $env_V, env_P \vdash_E (S, sto) \neq \mathbf{wrong}$。

很容易找到相对于 $E$ 类型不正确但相对于 $E$ 以及任何与 $E$ 一致的 $(env_V, env_P)$ 和 $sto$ 都是安全的语句示例。一个简单的例子是由以下给出的语句 $S$：

```
begin
  var x := 42
  if 0=1
  then
    x := true
  else
    x := 44
end
```

很容易看出 $E \not\vdash S : \mathbf{ok}$。这种性质的语句类，即安全但类型不正确的语句，构成了所谓类型系统的 *松弛*。参见图 13.1。

类型系统有松弛不应过于令人失望。即使是小语言 **Bump** 也是图灵完备的（参见第 29 页），因此，很容易证明判断一个语句是否类型正确是可判定的，而判断一个语句是否安全是不可判定的。

这一性质——类型检查可处理而安全性检查不可处理——应当成立，前提是类型系统合理且所考虑的编程语言是图灵完备的。

![](img/2628ca4176a9a3de8ffeaec24d9f2b8a_216_0.png)

图 13.1 类型系统是对安全性的过近似

**思考时刻 13.10** 我们如何检查某个 **Bump** 语句在某个类型环境 $E$ 中是否类型正确？

## 13.3 类型化 Flan

我们现在为函数式语言 **Flan** 描述一个类型系统。这里我们使用该语言的 *小步语义*。

### 13.3.1 语法

令 **Fexp** 表示 **Flan** 程序（或表达式，如果你愿意）的语法范畴，令 **Fcon** 表示 **Flan** 常量的语法范畴，并令 **Var** 表示变量集合。

令 $e \in \mathbf{Fexp}$、$c \in \mathbf{Fcon}$ 且 $x, f \in \mathbf{Var}$。首先，我们考虑局部声明为非递归的 **Flan** 版本。形成规则如下：

```
e ::= x | c | (e1, e2) | e1 e2 | if e0 then e1 else e2 |
    fn x.e | let x = e1 in e2 | letrec x = e1 in e2
c ::= n | Plus | Times | Minus | Equal | IsZero
    | True | False | Not | First | Second
```

### 13.3.2 类型系统

类型集合 *类型* 这次由以下形成规则给出：

$T ::= \text{Int} \mid \text{Bool} \mid T_1 \to T_2 \mid T_1 \times T_2.$

核心思想是，如果一个表达式表示一个函数，该函数接受类型 $T_1$ 的参数并返回类型 $T_2$ 的值，则该表达式具有函数类型 $T_1 \to T_2$。此外，如果一个表达式表示一个对，其第一个分量具有类型 $T_1$ 且第二个分量具有类型 $T_2$，则该表达式具有对类型 $T_1 \times T_2$。

我们还假设存在一个签名 $\sigma$，它为常量分配类型。例如，我们将假设 $\sigma(\text{Plus}) = \text{Int} \times \text{Int} \to \text{Int}$ 且 $\sigma(\text{True}) = \text{Bool}$。

类型判断的形式为

$E \vdash e : T,$

其中 $E$ 是一个 *类型环境*，即 $E$ 是一个偏函数 $E : \text{Var} \to \text{Types}$，为变量分配类型。如果 $E$ 是空类型环境，我们简单地写作 $\vdash e : T$。

类型规则在表 13.8 中给出。这里我们解释最有趣的规则。规则 [VAR_FUN] 特别重要，因为这是展示类型环境所起作用的规则：要查找变量的类型，请在类型环境中查找。在应用规则 [APP_FUN] 中，我们要求表达式 $e_1$ 表示一个函数，即具有类型 $T_1 \to T_2$；并且 $e_2$ 是一个有效参数，即具有类型 $T_1$。在抽象规则 [ABS_FUN] 中，我们表达，如果当参数已知具有类型 $T_1$ 时，函数体 $e$ 具有结果类型 $T_2$ 且类型正确，则函数 `fn x.e` 是类型正确的并具有函数类型 $T_1 \to T_2$。

非递归 let 定义的规则 [LET_FUN] 说明，我们必须能够为局部定义的 $x$ 赋予某些类型 $T_1$，然后在假设 $x$ 具有类型 $T_1$ 的前提下能够对函数体 $e_2$ 进行类型推导。递归 let 定义的类型规则将在第 13.3.5 节中介绍。

### 13.3.3 语义

如前所述，**Flan** 包含一种经过少量语法糖处理的简单类型应用 $\lambda$-演算版本。我们现在介绍 **Flan** 的小步语义。

在我们的语义中，值是函数和常量。

**定义 13.11** 值 $v$ 是由以下给出的任意表达式

| 规则 | 前提 | 结论 |
| :--- | :--- | :--- |
| [VAR_FUN] | $E(x) = T$ | $E \vdash x : T$ |
| [PAIR_FUN] | $E \vdash e_1 : T_1$  $E \vdash e_2 : T_2$ | $E \vdash (e_1, e_2) : T_1 \times T_2$ |
| [APP_FUN] | $E \vdash e_1 : T_1 \to T_2$  $E \vdash e_2 : T_1$ | $E \vdash e_1 e_2 : T_2$ |
| [ABS_FUN] | $E[x \to T_1] \vdash e : T_2$ | $E \vdash \text{fn } x.e : T_1 \to T_2$ |
| [IF_FUN] | $E \vdash e_0 : \text{Bool}$  $E \vdash e_1 : T$  $E \vdash e_2 : T$ | $E \vdash \text{if } e_0 \text{ then } e_1 \text{ else } e_2 : T$ |
| [LET_FUN] | $E \vdash e_1 : T_1$  $E, x : T_1 \vdash e_2 : T_2$ | $E \vdash \text{let } x = e_1 \text{ in } e_2 : T_2$ |
| [CONST_FUN] | | $E \vdash c : T$ if $\sigma(c) = T$ |

### 表 13.8 Flan 的类型规则

形成规则：

$v := e \mid \text{fn } x.e \mid x$

转换规则在表 13.9 中给出。在某些规则中，我们需要执行替换。为了定义替换，我们需要确保不会错误地捕获变量。情况与第 7.5 节相同，在那里我们必须避免名称冲突。

为了说明这种微妙之处，请考虑表达式 $e = \text{fn } y.\text{Minus } x \text{ y}$ 和值 $v = \text{Plus } y \text{ y}$。$e[x \to v]$ 是什么？如果我们天真地将函数 $e$ 的函数体中所有出现的 $x$ 替换为 $\text{Plus } y \text{ y}$，我们将得到 $\text{fn } y.\text{Minus } y (\text{Plus } y \text{ y})$，这显然不是我们想要的。

问题源于两个 $y$ 之间的混淆，就像在 $\lambda$-演算中一样，解决方案是对 $e$ 中出现的 $y$ 的绑定出现应用 $\alpha$-转换进行重命名（参见第 12.3 节，第 176 页）。首先，让我们定义自由变量和绑定变量的概念（参见第 12.3 节）。

**定义 13.12** （自由变量）表达式的自由变量集合



| 规则 | 语义 |
| :--- | :--- |
| [PAIR1FUN-SSS] | e1 => e1'<br>(e1, e2) => (e1', e2) |
| [PAIR2FUN-SSS] | e2 => e2'<br>(e1, e2) => (e1, e2') |
| [LET1FUN-SSS] | e1 => e1'<br>let x = e1 in e2 => let x = e1' in e2 |
| [LET2FUN-SSS] | let x = v in e2 => e2[x ↦ v] |
| [LETREC1FUN-SSS] | e1 => e1'<br>letrec f = e1 in e => letrec f = e1' in e |
| [LETREC2FUN-SSS] | letrec f = v in e => e[f ↦ (letrec f = v in v)] |
| [IF1FUN-SSS] | e => e'<br>if e0 then e1 else e2 => if e' then e1 else e2 |
| [IF2FUN-SSS] | if tt then e1 else e2 => e1 |
| [IF3FUN-SSS] | if ff then e1 else e2 => e2 |
| [APP1FUN-SSS] | e2 => e2'<br>e1 e2 => e1 e2' |
| [APP2FUN-SSS] | e1 => e1'<br>e1 v => e1' v |
| [APP3FUN-SSS] | (fn x.e) v => e[x ↦ v] |
| [APP4FUN-SSS] | c(e) => apply(c, e) 如果 apply(c, e) 已定义 |

### 表 13.9 Flan 的小步语义

定义如下

```
fv(x) = {x}
fv(c) = ∅
fv((e1, e2)) = fv(e1) ∪ fv(e2)
fv(if e0 then e1 else e2) = fv(e0) ∪ fv(e1) ∪ fv(e2)
fv(fn x.e) = fv(e) ∖ {x}
fv(let y = e1 in e2) = fv(e1) ∪ fv(e2) ∖ {y}
fv(letrec y = e1 in e2) = fv(e1) ∪ fv(e2) ∖ {y}
```

### **定义 13.13** (绑定变量) 表达式的绑定变量集定义如下

```
bv(x) = ∅
bv(c) = ∅
bv((e1, e2)) = bv(e1) ∪ bv(e2)
bv(if e0 then e1 else e2) = bv(e0) ∪ bv(e1) ∪ bv(e2)
bv(fn x.e) = bv(e) ∪ {x}
bv(let y = e1 in e2) = bv(e1) ∪ bv(e2) ∪ {y}
bv(letrec y = e1 in e2) = bv(e1) ∪ bv(e2) ∪ {y}
```

### **定义 13.14** 如果 fv(e) = ∅，则表达式 e 是闭合的。

现在我们可以以系统的方式处理名称冲突的问题。

### **定义 13.15** (无混淆表达式) 如果 Flan 表达式 e 的自由变量集与绑定变量集不相交，即 fv(e) ∩ bv(e) = ∅，则称 e 是无混淆的。

每个 Flan 表达式都可以通过对绑定名称进行 α-转换（参见第 12.3 节）来轻松重写为无混淆表达式，使得它们互不相同，并且与自由名称也互不相同。因此，在以下内容中可以安全地假设 Flan 表达式是无混淆的。

### **定义 13.16** (替换) 在表达式 e 中将自由变量 x 替换为值 v 的操作定义如下（其中 z 表示一个新鲜变量）：

```
y[x ↦ v] = y
x[x ↦ v] = v
(e1, e2)[x ↦ v] = (e1[x ↦ v], e2[x ↦ v])
(if e0 then e1 else e2)[x ↦ v] = if e0[x ↦ v] then e1[x ↦ v] else e2[x ↦ v]
(fn y.e)[x ↦ v] = (fn y.e[y ↦ z]) if y ∈ bv(v) and z fresh
(fn y.e)[x ↦ v] = (fn y.e[y ↦ z]) if y ∉ bv(v)
(let y = e1 in e2)[x ↦ v] = let y = e1[x ↦ v] in e2[x ↦ v]
(letrec y = e1 in e2)[x ↦ v] = letrec y = e1[x ↦ v] in e2[x ↦ v]
```

### 13.3.4 类型系统的性质

现在我们可以分析 Flan 的类型系统。前两部分仅涉及 Flan⁻，即不包含递归声明的子语言。我们将在 13.3.5 节中讨论 letrec 声明。

### 主题归约

我们的第一个结果是一个通常称为主题归约属性的保持结果；它指出，一个类型正确的表达式 e 在小步归约后仍然是类型正确的。

该结果的证明通过对类型判断 E ⊢ e : T 的推导树进行归纳来进行。一个复杂之处在于，函数应用的结果可能涉及替换操作。因此，我们首先需要证明：在类型正确的表达式 e 中，若将变量 x 替换为同类型的值 v（且 x 不在 v 中自由出现），则得到的表达式 e[x ↦ v] 仍然是类型正确的。

以下重要引理的内容即为此。

### **引理 13.17** (替换引理) _假设 e 是一个 Flan⁻ 表达式，且 E[x ↦ T₁] ⊢ e : T，并且对于值 v 且 x ∉ fv(v) 有 E ⊢ v : T₁。那么 E ⊢ e[x ↦ v] : T，其中 x ∉ dom(E)。_

**证明** 证明通过对类型判断 E ⊢ e : T 的推导树结构进行归纳。许多情况相似，因此此处仅考虑两种情况，其余情况留作练习。

- **[varfun]:** 此处，e = x。由于 x[x ↦ v] = v 且 E ⊢ v : T₁，此情形立即成立。

- **[absfun]:** 此处，e = fn y.e₁。由于我们仅考虑无混淆表达式，可知 y ≠ x 且 e[x ↦ v] = fn y.e₁[x ↦ v]。根据归纳假设，有 E[y ↦ T₁] ⊢ e₁[x ↦ v]，其中 x ∉ dom(E)。使用 [ABSFUN] 规则，可得 E ⊢ (fn y.e₁)[x ↦ v]。

### **问题 13.18** 证明替换引理的其余情形。

现在我们可以证明以下定理。

### **定理 13.19** (主题归约) _假设 e 是一个 Flan⁻ 表达式，且 E ⊢ e : T 以及 e → e'。那么也有 E ⊢ e' : T。_

**证明** 我们通过对 e → e' 的推导树进行归纳来证明。此处不包含所有情形，因为它们都很简单。其余情形留给读者作为练习。

- **pair1:** 假设 $E \vdash (e_1, e_2) : T$。通过应用类型规则 [PAIRFUN]，可得出 $T = T_1 \times T_2$ 且 $E \vdash e_1 : T_1$。根据归纳假设，有 $E \vdash e'_1 : T_1$，并通过应用类型规则 [PAIRFUN]，前提为 $E \vdash e'_1 : T_1$ 和 $E \vdash e_2 : T_2$，可得 $E \vdash (e'_1, e_2) : T$，正如所期望的那样。

- **app3** 假设 $E \vdash (\text{fn } x.e)v : T$。通过应用类型规则 [ABSFUN] 和 [APPFUN]，可得出 $T = T_2$，$E, x : T_1 \vdash e : T_2$ 且 $E \vdash v : T_1$。根据引理 13.17，可得 $E \vdash e[x \mapsto v] : T_2$。

### **问题 13.20** 完成定理 13.19 的证明。

### **终止性**

我们将为 **Flan**⁻ 展示的安全性质涉及终止性。

即使没有 **letrec**，我们也能表达无限行为。然而，这会带来一些复杂性。考虑由以下给出的表达式 $e_\infty$

$e_\infty = (\text{fn } x.x)(\text{fn } x.x).$

显然，$e_\infty$ 不是一个值，并且从小步语义中也很容易看出

$e_\infty \Rightarrow e_\infty.$

这意味着存在一个无限的归约序列

$e_\infty \Rightarrow e_\infty \Rightarrow e_\infty \Rightarrow e_\infty \cdots .$

$e_\infty$ 能否被类型正确？答案是否定的。我们现在将建立一个定理，其后果是 $e_\infty$ 不能被类型正确！

我们的定理指出，在片段 **Flan**⁻ 中任何类型正确的程序都将终止。

### **定义 13.21** (终止性) 如果存在一个值使得 $e \Rightarrow^* v$，则记作 $e \downarrow$。

### **定理 13.22** 设 $e \in \mathbf{Flan}^-$ 且假设 $e$ 是闭合的。如果对于某个类型 $T$ 有 $E \vdash e : T$，则 $e \downarrow$。

为了证明这个定理，我们考虑 **Flan**⁻ 的一个略作修改的版本。

基本观察是，if-then-else 表达式和 let 声明都是可以消除的语法糖。

我们可以通过引入一个新常量 Cond 来消除 if e0 then e1 else e2 构造，其中 Cond(e0, e1, e2) 的预期行为由以下规则定义

```
apply(Cond, (tt, (e1, e2))) = e1,
apply(Cond, (ff, (e1, e2))) = e2.
```

Cond 的类型为 (Bool x T x T) -> T，对任意 T 成立。事实上，我们应将 Cond 视为一族常量，每种类型对应一个。1

此外，我们可以通过改写为 (fn x => e1)e2 来消除所有局部声明 let x = e1 in e2。

如果令 T(e) 表示通过上述变换得到的表达式 e 的版本，可以证明该变换保持终止性和类型正确性。

### **引理 13.23** 对于任何 Flan⁻ 表达式 e，有

- T(e) ⇒* v 当且仅当 e ⇒* v
- E ⊢ T(e) : T 当且仅当 E ⊢ e : T。

### **问题 13.24** 证明上述引理。

从现在起，我们考虑一个不包含 if-then-else 或 let 声明的 Flan⁻ 版本，并表明在这种更简单的语言中，类型正确的表达式总是终止。

我们如何证明定理 13.22？当然，如果能对 e 的结构进行归纳证明将是理想的。然而，这并不明显该如何进行。原因在于，归约步骤可能通过复制表达式使得结果表达式的结构更加复杂。

### **问题 13.25** 尝试通过对 e 的结构进行归纳来证明定理 13.22。会发生什么？

相反，我们引入一个按类型索引的归约性谓词 Red_T(e)，定义如下

- 对于任何常量 c，Red_T(c)
- 对于任何其他表达式 e
  - Red_int(e) 当且仅当 e ↓
  - Red_Bool(e) 当且仅当 e ↓





- Red_{T1 -> T2}(e) 当且仅当 e ↓ 并且，每当 Red_{T1}(e1) 时，就有 Red_{T2}(e e1)。
- Red_{T1 x T2}(e) 当且仅当 e ↓ 且 Red_{T1}(First e) 且 Red_{T2}(Second e)。

这种技术是 *逻辑关系* 方法的一个示例，该方法最初由 Tait (Tait, 1967, 1975) 引入，以证明简单类型 $\lambda$-演算中的终止性。逻辑关系是一组按类型索引的集合族，而 Red_T(e)-集合族正是这样一个族。

接下来证明的思路是：若表达式 e 类型正确，则它是可约的。注意，逆命题 *不* 成立！

### 片刻思考 13.26
找出一个可约但类型不正确的表达式示例。

要证明类型正确的表达式是可约的，我们首先需要证明两个结果。首先，我们必须证明可约表达式会终止。其次，我们必须证明可约性在小步语义的转换中被保留。

这些结果中的第一个直接从我们的谓词定义中得出。

### 引理 13.27
若 Red_T(e)，则 e ↓。

接下来是保持性结果，其表述如下。

### 引理 13.28
若 ⊢ e : T 且 e ⇒ e'，则 Red_T(e) 当且仅当 Red_T(e')。

**证明** 若 e 是常量，结果立即成立。对于其他任何表达式，我们对类型 T 的结构进行归纳。

T = Int：此处无需证明，因为对任意表达式 e 都有 Red_Int(e)。

T = Bool：同样，此例无需证明。

T = T1 -> T2：我们假设该引理对 T1 和 T2 都成立，并分别证明每个蕴含式。首先，假设 Red_{T1 -> T2}(e)，并令 e1 为任意满足 Red_{T1}(e1) 的表达式。按定义，这意味着 Red_{T2}(e e1)。小步语义告诉我们 e e1 => e' e1，根据归纳假设，我们得到 Red_{T2}(e' e1)。由于 e1 是任意的，我们得出 Red_{T1 -> T2}(e')。这证明了一个蕴含式。

逆蕴含式类似。假设 Red_{T1 -> T2}(e')，并令 e1 为任意满足 Red_{T1}(e1) 的表达式。按定义，这意味着 Red_{T2}(e' e1)。小步语义再次告诉我们 e e1 => e' e1，根据归纳假设，我们得到 Red_{T2}(e e1)。由于 e1 是任意的，我们得出 Red_{T1 -> T2}(e)，证毕。

$T = T_1 \times T_2$：与之前一样，我们假设该引理对 $T_1$ 和 $T_2$ 都成立，并分别证明两个蕴含式。首先假设 $\text{Red}_{T_1 \times T_2}(e)$。按定义，这意味着 $\text{Red}_{T_1}(\text{First } e)$ 和 $\text{Red}_{T_2}(\text{Second } e)$。我们知道 $e \Rightarrow e'$ 蕴含 $\text{First } e \Rightarrow \text{First } e'$ 且 $\text{Second } e \Rightarrow \text{Second } e'$。根据类型规则 [CONSTFUN]，我们知道 $\vdash \text{First } e : T_1$ 且 $\vdash \text{Second } e : T_2$。凭借归纳假设，我们有 $\text{Red}_{T_1}(\text{First } e')$ 和 $\text{Red}_{T_2}(\text{Second } e')$。但这进而蕴含 $\text{Red}_{T_1 \times T_2}(e')$。逆蕴含式完全类似，因此此处省略。

终止性结果直接由以下结果得出，该结果指出可约性谓词在替换下封闭：若表达式 $e$ 类型正确且可约，并且我们用可约且类型正确的表达式替换其所有自由变量，则得到的表达式也将是可约的。

### 定理 13.29
假设 $v_1, \dots, v_k$ 是闭值，且对 $1 \le i \le k$ 有 $\vdash v_i : T_i$ 与 $\text{Red}_{T_i}(v_i)$。令 $e$ 为满足 $\text{fv}(e) = \{x_1, \dots, x_k\}$ 的表达式，并假设 $[x_1 \mapsto T_1, \dots, x_k \mapsto T_k] \vdash e : T$。则有 $\text{Red}_T(e[x_1 \mapsto v_1, \dots, x_k \mapsto v_k])$。

**证明** 由于这是关于所有类型正确表达式的定理，证明是对 $n$（即 $[x_1 \mapsto T_1, \dots, x_k \mapsto T_k] \vdash e : T$ 的推导树深度）的归纳。

$n = 0$：此处我们考虑两个公理。

- [varfun]：此例立即成立，因为 $e = x$ 且 $e[x \mapsto v] = v$，并且我们已假设 $\text{Red}_T(v)$。

- [constfun]：此例也立即成立，因为对任意常量 $c$ 都有 $\text{Red}_T(c)$，且 $\text{fv}(v) = \emptyset$。

假设对 $n$ 成立，证明对 $n + 1$：此处有三条规则需要处理。

- [absfun]：此处有 $e = \text{fn } x.e'$，且 $[x_1 \mapsto T_1, \dots, x_k \mapsto T_k] \vdash e : U_1 \to U_2$，同时还知道 $[x_1 \mapsto T_1, \dots, x_k \mapsto T_k], x \mapsto U_1] \vdash e' : U_2$。我们现在必须证明 $\text{Red}_{U_1 \to U_2}(e)$。为此，我们必须证明：对任意满足 $\text{Red}_{U_1}(e_1)$ 的 $e_1$，都有 $\text{Red}_{U_2}(e \ e_1)$。因此，令 $e_1$ 为任意满足 $\text{Red}_{U_1}(e_1)$ 的表达式。根据引理 13.27，我们知道存在一个值 v 使得 e_1 =>* v。

现在令 v_1, ..., v_k 为满足 ⊢ v_i : T_i 且 Red_{T_i}(v_i) 的值（1 <= i <= k）。凭借归纳假设，Red_{U_2}(e'[x_1 |-> v_1, ..., x_k |-> v_k, x |-> v])。

根据小步语义，我们看到

```
(fn x.e'[x_1 |-> v_1, ..., x_k |-> v_k])e_1 =>*
e'[x_1 |-> v_1, ..., x_k |-> v_k, x |-> v]
```

并且引理 13.28 得出

```
Red_{U_2}((fn x.e'[x_1 |-> v_1, ..., x_k |-> v_k])e_1)
```

由于 e_1 是任意的，此例成立。

- [app_fun]：此例中 e = e_1 e_2。我们有 [x_1 |-> T_1, ..., x_k |-> T_k] |- e_1 : U_1 -> U_2 且 [x_1 |-> T_1, ..., x_k |-> T_k] |- e_2 : U_1。我们必须证明 Red_{U_2}(e[x_1 |-> v_1, ..., x_k |-> v_k])。

为提高此例其余证明部分的可读性，下文将替换 [x_1 |-> v_1, ..., x_k |-> v_k] 简写为 sigma。

凭借归纳假设，我们现在有 Red_{U_1 -> U_2}(e_1 sigma) 和 Red_{U_1}(e_2)。但是，根据 Red_{U_1 -> U_2}(e_1 sigma) 的定义，对所有满足 Red_{U_1}(e') 的 e'，都有 Red_{U_2}(e_1 sigma e')，因此特别有 Red_{U_2}(e_1 sigma e_2 sigma)。然后，由于 (e_1 sigma e_2 sigma) = (e_1 e_2) sigma，我们得到 Red_{U_2}((e_1 e_2) sigma)，这正是我们要证明的。

- [pair_fun]：此处 e = (e_1, e_2)，且 [x_1 |-> T_1, ..., x_k |-> T_k] |- e : U_1 x U_2，同时还知道 [x_1 |-> T_1, ..., x_k |-> T_k] |- e_1 : U_1 和 [x_1 |-> T_1, ..., x_k |-> T_k] |- e_2 : U_2。同样，下文将替换 [x_1 |-> v_1, ..., x_k |-> v_k] 简写为 sigma。

现在我们必须证明 Red_{U_1 x U_2}(e sigma)。我们知道 e sigma = (e_1 sigma, e_2 sigma)。凭借归纳假设，我们有 Red_{U_1}(e_1 sigma) 和 Red_{U_2}(e_2 sigma)。根据小步语义，First (e_1 sigma, e_2 sigma) => e_1 sigma，因此根据引理 13.28 得到 Red_{U_1}(First (e_1 sigma, e_2 sigma))。同样地，我们可以得出 Red_{U_2}(Second (e_1 sigma, e_2 sigma))。基于这些以及可约性谓词的定义，我们现在得到 Red_{U_1 x U_2}(e sigma)。

### 表 13.10 letrec 的类型规则

| [LETRECFUN] | E, x: T1 ⊢ e1 : T1 | E, x: T1 ⊢ e2 : T2 |
|---|---|---|
| | | E ⊢ letrec x = e1 in e2 |

### 13.3.5 类型正确的递归

如果我们希望在类型系统中处理潜在的无限行为，就需要引入 letrec 构造并为其提供合适的类型规则。该规则见表 13.10。

在递归 let 定义中，x 可能出现在 e1 中，且这些 x 的出现必须是对 e1 的递归调用。因此在 [LETRECFUN] 中，我们进一步要求 e1 在假设 x 也具有类型 e1 的前提下具有类型 T1。

## 13.4 类型多态与类型推断

本章描述的类型系统相当薄弱；许多合理的程序仍无法类型化。大量研究致力于开发和理解更强大的类型系统及其实现技术。在本简短的最后一节中，我们简要概述了其中两项进展。有兴趣的读者可再次参阅 Pierce (2002) 以获取更多细节。

在函数式程序设计中，类型多态的概念至关重要。考虑恒等函数

```
fn x.x
```

在 Flan 中。它的类型是什么？显然，恒等函数可以接受任意类型 T 的参数并返回类型 T 的参数。因此，我们可以说恒等函数对所有类型 T 都具有类型 T -> T。这种类型被称为多态类型，这相当于在我们的类型语言中引入类型变量（由 alpha 取值）和全称量化的概念。那么恒等函数的类型可以写为 forall alpha. alpha -> alpha。

另一项进展是类型推断，即研究如何自动找出给定程序中所有实体的类型。

在一篇开创性论文中，Robin Milner 阐述了这两个概念；他描述了



一种用于具有多态类型的函数式编程语言的类型推断算法（Milner, 1978）。这项工作构成了随后关于多态类型函数式编程语言（如 ML 家族和 Haskell 中的语言）工作的基石。

近年来，已有工作将 Milner 的思想扩展到其他类型的编程语言，涉及传统的命令式语言。

本章简要介绍了指称语义的一般原则。我们通过给出 Bims 的指称语义来实现这一点。事实证明，while 循环的语义存在一个问题，因为显而易见的语义不是组合性的。然而，在本章末尾，我们找到了绕过这一非组合性问题的方法。

## 14.1 背景

指称语义是 20 世纪 60 年代的产物，基于 Christopher Strachey 和 Dana Scott 的开创性见解（Strachey, 1966, 1967; Scott and Strachey, 1971）。此后，大量工作致力于为现有编程语言（如 Algol 60、Pascal、Smalltalk 和 Lisp）提供指称语义。

指称语义还被证明是在 Ada、CHILL 和 Lucid 等语言的设计与实现中特别有用的工具（Schmidt, 1986）。

指称语义在静态程序分析中也很有用，静态程序分析是基于对程序文本的分析来研究正确性属性（与基于对程序行为的分析相对）。

静态分析的简单示例涉及代码优化方法。以下是两个示例。

考虑所谓的常量折叠问题：何时可以将涉及变量的表达式替换为常量？例如，常量折叠问题的解将使我们能够得出结论，在语句

```
x := 7; y:= x + x + 26
```

中，变量 y 始终具有值 40。

或者考虑符号分析。在上面的示例中，我们看到 y 始终将正整数作为其值。这种信息可用于优化编译期间生成的代码。考虑 Bims 片段

```
x := 7; y:= x + x + 26; while y < 0 do...
```

在这里，我们不需要为 while 循环的主体生成代码。

静态程序分析的思想是定义一种非标准语义，以捕获我们想要分析的属性——例如整数变量的符号。这种非标准语义是一种指称语义，其中表达式的含义是其符号，程序的含义是安全或不安全这两个值之一。如果我们愿意，也可以给出结构操作语义；静态程序分析的思想并不特定于指称语义。

Nielson 和 Nielson (2007) 的书是静态程序分析中指称语义的应用及其有用性的良好入门。

指称语义的另一个优势是它将程序描述为可计算函数；这使得在函数式编程语言中实现指称语义的定义变得非常容易。Moses 于 1975 年开发的先驱系统 SIS (Moses, 1975) 利用了这一观察。

出于同样的原因，描述函数式编程语言的指称语义也相当容易。

指称语义也有缺点。特别是，使用这种语义很难对非确定性和并发性提供简单的描述；这一困难是发展结构操作语义的动机之一。

## 14.2 $\lambda$-符号

在本章和下一章中，我们将大量关注函数。出于这个原因，为函数建立一种方便的符号很重要。我们选择的符号，$\lambda$-符号，直接受 $\lambda$-演算 启发（见第 12 章）。带参数 $x$ 和主体 $e$ 的函数写作抽象 $\lambda x.e$。如果函数 $f$ 的定义域是集合 $A$ 且值域是集合 $B$，则称函数 $f$ 具有类型 $A \rightarrow B$。

示例 14.1 中，$\lambda z.3 + z$ 表示一个类型为 $\mathbb{Z} \rightarrow \mathbb{Z}$ 的函数。该函数将 3 加到其参数上。$\lambda x.x \cdot x$ 表示一个类型为 $\mathbb{Z} \rightarrow \mathbb{Z}$ 且对其参数求平方的函数。

$\lambda$-表达式的主体总是尽可能向右延伸，即 $\lambda x.x + 1$ 是 $\lambda x.(x + 1)$ 而不是 $(\lambda x.x) + 1$。

因此，$\lambda$-符号 只是函数的另一种表示法。其优势之一是我们不需要命名函数。另一个更重要的优势（继承自 $\lambda$-演算）是，我们现在可以表达高阶函数，即将函数作为参数和/或返回函数的函数。

### 示例 14.2 $\lambda x.\lambda y.x + y$ 表示接受参数 $x$ 并返回接受参数并将 $x$ 加到它上面的函数的函数。因此，$\lambda x.\lambda y.x + y$ 具有类型 $\mathbb{Z} \to (\mathbb{Z} \to \mathbb{Z})$。

### 问题 14.3 对于以下每个 $\lambda$-表达式，描述其预期含义并找出其类型：

- 1. $\lambda x.x - 2$
- 2. $\lambda x.-x$
- 3. $\lambda f.\lambda x.f(f(x + 3)) + 1$
- 4. $\lambda s.\lambda(x, v).v.[s \mapsto v]$

如同在 $\lambda$-演算 中，我们将 $\lambda$-表达式应用于参数写作两者的并置。

### 示例 14.4 例如，

```
$(\lambda x.x + 45)9 = 54, \qquad (14.1)$
$(\lambda x.\lambda y.x + y)3 = \lambda y.3 + y. \qquad (14.2)$
```

有时使用 _条件表达式_ 很方便，这里我们使用简单的 _如果... 那么 ... 否则 ..._ 表示法。所以

```
$\lambda x.\text{if } x > 0 \text{ then } 1 \text{ else } -1$
```

表示一个类型为 $\mathbb{Z} \to \{-1, 1\}$ 的函数，如果参数为正则返回 1，否则返回 -1。

如果函数不对所有参数定义（因此是偏函数），我们用 **未定义** 表示缺失情况。

### 示例 14.5 类型为 $\mathbb{R} \nrightarrow \mathbb{R}$ 的函数，

```
$\lambda x.\text{if } x \ge 0 \text{ then } \sqrt{x} \text{ else } \mathbf{undef}$
```

是平方根函数（当被视为实数上的函数时，它是一个偏函数）。

## 14.3 基本思想

指称语义的核心思想是，语义定义定义一个 *语义函数* $\mathcal{SF}$，它将语法范畴 $\mathbf{Syn}$ 中的每个元素分配给一个 *指称*，即 *语义范畴* $\mathbf{Sem}$ 的元素：

```
$\mathcal{SF} : \mathbf{Syn} \to \mathbf{Sem}.$
```

因此，语言中的每个语法范畴都必须有一个语义函数。$\mathcal{SF}$ 必须通过语法导向且最好也是组合性的定义来指定。

我们现在通过展示 Bims 的算术和布尔表达式的指称语义来使这一想法具体化。

### 14.3.1 Aexp 的指称语义

让我们从给出没有变量的算术表达式的指称语义开始，即由形成规则给出的 $\mathbf{Aexp}$ 元素：

```
$a ::= n \mid a_1 + a_2 \mid a_1 * a_2 \mid a_1 - a_2 \mid (a_1)$
```

算术表达式的指称是其值，是一个整数。这意味着语义范畴是整数集合 $\mathbb{Z}$。我们的语义函数称为 $\mathcal{A}^-$，其类型是

```
$\mathcal{A}^- : \mathbf{Aexp} \to \mathbb{Z}.$
```

我们现在通过定义函数对 $\mathbf{Aexp}$ 的每个构造如何作用来定义 $\mathcal{A}^-$。这里，我们再次使用函数 $\mathcal{N} : \mathbf{Num} \to \mathbb{Z}$，其值是给定数字的整数值。

```
$\mathcal{A}^-[[n]] = \mathcal{N}[[n]]
\mathcal{A}^-[[a_1 + a_2]] = \mathcal{A}^-[[a_1]] + \mathcal{A}^-[[a_2]]
\mathcal{A}^-[[a_1 * a_2]] = \mathcal{A}^-[[a_1]] \cdot \mathcal{A}^-[[a_2]]
\mathcal{A}^-[[a_1 - a_2]] = \mathcal{A}^-[[a_1]] - \mathcal{A}^-[[a_2]]
\mathcal{A}^-[[(a)]] = \mathcal{A}^-[[a]].$
```

示例 14.6 让我们尝试找到 $\mathcal{A}^-[[(3+4)*(9-4)]]$。通过直接应用


根据 \(\mathcal{A}^-\) 的定义，我们得到

```
\(\mathcal{A}^-[[(3+4)*(9-4)]] = \mathcal{A}^-[[(3+4)]] \cdot \mathcal{A}^-[[(9-4)]]\)
\(= \mathcal{A}^-[[3+4]] \cdot \mathcal{A}^-[[9-4]]\)
\(= (\mathcal{A}^-[[3]] + \mathcal{A}^-[[4]]) \cdot (\mathcal{A}^-[[9]] - \mathcal{A}^-[[4]])\)
\(= (3+4) \cdot (9-4)\)
\(= 7 \cdot 5\)
\(= 35.\)
```

从上述示例可以看出，拥有一个 _组合式的_ 定义有多么重要，即一个满足以下条件的定义：复合元素的指称可以通过确定其直接组成部分的指称来确定。这为我们寻找指称提供了一种分治策略。

当存在变量时，算术表达式的值将取决于变量的值，即程序状态。因此，算术表达式的指称现在是一个从状态到值的函数：

```
\(\mathcal{A} : \mathbf{Aexp} \to (\mathbf{States} \to \mathbb{Z})\)
```

我们对 \(\mathcal{A}\) 的定义变为

```
\(\mathcal{A}[n] = \lambda s.\mathcal{N}[n]\)
\(\mathcal{A}[x] = \lambda s.sx\)
\(\mathcal{A}[a_1+a_2] = \lambda s.\mathcal{A}[a_1]s + \mathcal{A}[a_2]s\)
\(\mathcal{A}[a_1*a_2] = \lambda s.\mathcal{A}[a_1]s \cdot \mathcal{A}[a_2]s\)
\(\mathcal{A}[a_1-a_2] = \lambda s.\mathcal{A}[a_1]s - \mathcal{A}[a_2]s\)
\(\mathcal{A}[(a)] = \lambda s.\mathcal{A}[a]s.\)
```

### 示例 14.7 设 \(s_1 \in \mathbf{States}\) 由 \([x \mapsto 3, y \mapsto 14]\) 给出。则

```
\(\mathcal{A}[x+2]s_1 = (\lambda s.(\mathcal{A}[x]s + \mathcal{A}[2]s))s_1\)
\(= (\lambda s.((\lambda s.sx)s + ((\lambda s.\mathcal{N}[2])s))s_1\)
\(= (s_1x) + 2\)
\(= 3 + 2 = 5.\)
```

### 问题 14.8 设 \(s \in \mathbf{States}\) 由 \([x \mapsto 3, y \mapsto 14]\) 给出。通过应用定义，求 \(\mathcal{A}[((x*x)-2)*(y-3*x)]s\) 和 \(\mathcal{A}[((3+42)+x*x)]y\)。

## 14.3.2 Bexp 的指称语义学

Bexp 由以下构成规则给出

```
b ::= a1 = a2 | a1 < a2 | ¬b1 | b1 ∧ b2 | (b1).
```

Bexp 的指称语义学应取决于 Aexp 的指称语义学。由于算术表达式可能作为布尔表达式的一部分出现，因此布尔表达式的指称也必须取决于程序状态。

因此，我们的语义范畴是集合 States -> {tt, ff}，我们的语义函数 B 的类型为

```
B : Bexp -> (States -> {tt, ff})
```

并定义为

```
B[a1 = a2] = λs.if (A[a1]s = A[a2]s) then tt else ff
B[a1 < a2] = λs.if (A[a1]s < A[a2]s) then tt else ff
B[¬b1] = λs.if (B[b1]s = tt) then ff else tt
B[b1 ∧ b2] = λs.if (B[b1]s = tt) and (B[b2]s = tt) then tt else ff
B[(b1)] = λs.B[b1]s.
```

### 一瞬间的思考 14.9

设状态 s1 ∈ States 由以下给出

```
s = [x ↦ 14, y ↦ 3, z ↦ 11].
```

使用定义，求 B[x = y+z ∧ ¬(y < 5)]s1 的值。

## 14.4 语句的指称语义学

我们现在终于准备好定义 Bims 中语句的指称语义学了。

### 14.4.1 语句的指称

语句的指称应该是什么？语句可以改变变量的值，而变量的值由程序状态给出。

因此，给定一个初始状态，语句将产生一个最终状态。

因此，语句的指称应该是状态集上的一个函数。有时语句不会产生最终状态。这种情况发生在语句无法终止时。这意味着语句的指称应该是状态集上的一个偏函数，即类型为 States -> States 的函数。语义函数 S 的类型因此为

$\mathcal{S} : \text{Stm} \rightarrow (\text{States} \rightarrow \text{States})$.

类型为 $\text{States} \rightarrow \text{States}$ 的函数通常称为 *状态转换*。

### 一瞬间的思考 14.10

解释为什么我们不希望 $\mathcal{S}$ 的类型为

$\mathcal{S} : \text{Stm} \rightarrow \text{States}$.

同时解释为什么我们不希望 $\mathcal{S}$ 的类型为

$\mathcal{S} : \text{Stm} \rightarrow (\text{States} \rightarrow \text{States})$.

现在让我们考虑 **Bims** 的每个语言构造，以了解其指称应该是什么。

首先，让我们找到与 `skip` 对应的状态转换。语句 `skip` 不会改变状态，因此其指称应简单地是恒等函数 $\lambda s.s$。

赋值语句 $x := a$ 在给定状态 $s$ 时，将返回一个状态，该状态与 $s$ 相同，只是 $x$ 现在具有 $a$ 的值（其中 $a$ 在状态 $s$ 中求值）。因此，$x := a$ 的指称应为函数 $\lambda s.s[x \mapsto (\mathcal{A}[a]s)]$。

顺序组成 $S_1 ; S_2$ 将首先根据 $S_1$ 的状态转换改变状态，然后根据 $S_2$ 的状态转换改变状态。因此，如果初始状态是 $s$，则最终状态将是 $\mathcal{S}[S_2](\mathcal{S}[S_1]s)$。这意味着 $S_1 ; S_2$ 的指称应为 $\lambda s.\mathcal{S}[S_2](\mathcal{S}[S_1]s)$。这仅仅是 *函数组合* $\mathcal{S}[S_2] \circ \mathcal{S}[S_1]$。

条件语句 `if b then S1 else S2` 根据 $b$ 的值，会导致与 $S_1$ 或 $S_2$ 的状态转换相对应的状态改变。因此，条件语句的指称为 $\lambda s.\text{if } [[b]]s = \text{tt} \text{ then } \mathcal{S}[S_1]s \text{ else } \mathcal{S}[S_2]s$。

我们在状态 $s$ 中执行循环 `while b do S`，首先在状态 $s$ 中检查条件 $b$。如果 $b$ 求值为真，则必须在初始状态 $s$ 中执行 $S$，然后重新进入循环。否则，什么都不发生，最终状态就是 $s$。

总而言之，这导致了 $\mathcal{S}$ 的以下定义：

```
S[skip] = λs.s
S[x := a] = λs.s[x ↦ (A[a]s)]
S[S1; S2] = S[S2] ∘ S[S1]
S[if b then S1 else S2] = λs.if (B[b]s = tt) then S[S1]s else S[S2]s
S[while b do S] = λs.if (B[b]s = tt) then (S[while b do S] ∘ S[S])s else s.
```

### 示例 14.11 让我们求

```
S[if x > 3 then (x := 3*x; y := 4) else skip] =
λs.if (B[x > 3]s = tt) then S[x := 3*x; y := 4]s else S[skip]s =
λs.if (sx > 3) then (S[y := 4] ∘ S[x := 3*x])s else s =
λs.if (sx > 3) then s[x ↦ 3 * sx][y ↦ 4] else s.
```

### 一瞬间的思考 14.12

为什么本章有一节关于 λ-表示法？

### 问题 14.13

设 S 为语句

```
x := 3; y := 0; if (y > x) then y := 3*y else x:= 42
```

并设 s 由 sx = 4 给出。求 S[S]s。

### 问题 14.14

设 S 为语句

```
i:= 1; while (x > 0) do (i:= i * x; x:= x-1)
```

尝试求 S[S]。设 s 由 sx = 3 给出。求 S[S]s。

### 14.4.2 S 定义中的微妙之处

S 的定义是 *非组合式的*：在 *while b do S* 的指称定义的右侧，我们有一个 *while b do S* 的出现。其后果是，对于涉及 while 循环的任何语句，使用定义来查找其指称变得困难。

事实上，有人可能会问 while 循环的指称是否定义良好。提出这个问题的一种略有不同的说法是：给定一个 while 循环 while b do S，是否存在一个状态转换 f : States -> States，满足以下条件？

$f = \lambda s.if(\mathcal{B}[b]s = tt) then (f \circ \mathcal{S}[S])s else s.$ (14.3)

幸运的是，答案是肯定的。一般来说，可能有多个 f 满足 (14.3)。事实上，可能有无限多个。那么我们应该选择哪一个呢？

考虑语句

```
while ¬(x=0) do x:= x-1.
```

S[while ¬(x=0) do x:= x-1] 是什么？考虑两个状态转换

- $f_1 = \lambda s.if(sx \ge 0) then s[x \mapsto 0] else \text{undef}$
- $f_2 = \lambda s.s[x \mapsto 0]$

我们可以证明 f1 和 f2 都满足 (14.3)。这里我们考虑 f1 的情况。这导出了方程

$\lambda s.if(sx \ge 0) then s[x \mapsto 0] else \text{undef} = \lambda s.if(sx \neq 0) then ((\lambda s.if(sx \ge 0) then s[x \mapsto 0] else \text{undef}) \circ (\lambda s.s[x \mapsto sx - 1]))s else s.$

将左侧的函数称为 $f'_1$，右侧的函数称为 $f''_1$。我们现在必须证明 $f'_1 = f''_1$。两个函数相等，当且仅当它们对任意参数返回相同的值。这里，这意味着对于所有 $s \in \text{States}$，我们有 $f'_1 s = f''_1 s$。需要考虑三种情况：$sx > 0$ 的状态、$sx = 0$ 的状态和 $sx < 0$ 的状态。首先考虑 $sx = 0$ 的情况。这里我们看到

$f'_1 s = s[x \mapsto 0]$

并且

$f''_1 s = s.$

但由于 $sx = 0$，我们有 $s = s[x \mapsto 0]$。接下来考虑 $sx > 0$ 的情况。这里我们有

$f'_1 s = s[x \mapsto 0]$

并且

$f''_1 s = (\lambda s.s[x \mapsto 0])s[x \mapsto sx - 1] = s[x \mapsto 0].$




第三种情况，即 sx < 0 时，情况类似。

### 问题 14.15 证明 sx < 0 的情况。

### 问题 14.16（重要）证明 f2 也满足 (14.3)。

那么我们应该选择哪种状态变换？f1 还是 f2？直观上，while ¬(x=0) do x:= x-1 对应如下：如果我们从 x 具有非负值的状态开始，我们最终会到达 x 具有值 0 的状态，而如果我们从 x 具有负值的状态开始，则最终状态未定义，因为循环的执行永远不会终止。因此 f1 是 while ¬(x=0) do x:= x-1 的表示的最佳选择。其他状态变换“说得太多”。

因此，虽然一般来说可能有不止一个满足 (14.3) 的变换，但我们应始终选择在以下意义下最小的那个：它不提供不必要的信息。

方程 (14.3) 可以从不同角度来看。让我们定义一个函数 F : (States → States) → (States → States)，定义如下

```
F = λf.λs.if (B[[b]]s = tt) then f ∘ S[[s]]s else s.
```

求解 (14.3) 相当于求一个使得 f = F(f) 的 f。

在数学中，给定函数 g : D → D 时，我们称满足 x = g(x) 的 x 为 g 的不动点。因此，while b do S 的表示应该是 F 的不动点，并且应该是一个最小函数，我们需要对“最小”有一个良好的定义。

如果我们能建立合理的定义和条件来保证 F 确实具有这样的不动点，那么我们可以将 while 循环的语义定义为这样的不动点。

为此建立必要的数学工具是下一章的主题。

## 14.5 进一步阅读

有一些较老的书籍主要关注表示语义。Stoy 在牛津大学与 Christopher Strachey 合作，是第一本关于该主题的书的作者 (Stoy, 1977)。几年后，Gordon 写了一篇相当简短的文本 (Gordon, 1979)，其重点是应用，不描述数学基础。Schmidt (1986) 和 Allison (1987) 提供了两个更偏技术的论述。

许多更近期且侧重点更广的书籍都有专门章节介绍表示语义。其中包括 Winskel (1993) 和 Nielson 与 Nielson (2007) 的书籍。后者还描述了表示语义在静态程序分析中的应用。

递归定义出现在理论计算机科学和数学的许多不同语境中，是研究编程语言语义和程序验证的核心。

在本书的最后一章中，我们将介绍一个一般结果，它将使我们能够

- 为递归定义的最小解的存在性和唯一性建立充分条件
- 找到一种方法来计算满足这些条件的任何递归定义的最小解

作为一个重要的应用，我们现在可以证明在第 4 章中介绍的 Bims 的大步语义与在第 14 章中找到的 Bims 的表示语义是等价的。我们将在第 15.8 节中完成此证明。

## 15.1 第一个示例

在本节中，我们将介绍一个递归定义的示例并分析其属性。我们将看到

- 可以将递归定义视为一个方程
- 满足递归定义的对象是这个底层方程的解。

### 15.1.1 递归定义的语言

我们通过以下递归定义定义语言 $L_S$：

```
$L_S = \{a\}L_S\{b\} \cup \{c\} \cup L_S.$ (15.1)
```

这个定义乍看之下并不像看起来那么晦涩。因为我们本可以使用上下文无关文法 \( (V, \Sigma, R, S) \) 来定义 \( L_S \)，其中 \( V = \{S\} \)，\( \Sigma = \{a, b, c\} \)，且 \( R \) 的产生式规则由以下给出

\( S \to aSb \mid c \mid S. \) (15.2)

注意 (15.2) 的文法如何对应 (15.1) 中的定义。

### 15.1.2 计算一个解

我们现在将介绍一种系统的方法来寻找满足 (15.1) 的语言 \( U \)。正是这种方法将成为本章其余部分的核心。

基本思想是使用以下过程。

- 1. 首先用解的最小候选 \( U_0 \) 实例化定义的右侧。
- 2. 这给出了解的一个新候选 \( U_1 \)。现在用 \( U_1 \) 实例化定义的右侧。这又给出了另一个解候选 \( U_2 \)。
- 3. 继续这样做：通过用 \( U_i \) 实例化定义的右侧来获得一个新的解候选 \( U_{i+1} \)。

该过程给出了一组解候选：

\( U_0, U_1, U_2, U_3 \dots \)

序列的极限是最小解 \( U \)。重要的是要注意，*序列可能是无限的*。

在我们的示例中，解的最小候选是空语言 \( \emptyset \)。

我们现在有

\( U_1 = \{a\}U_0\{b\} \cup \{c\} \cup U_0 = \{c\} \),
\( U_2 = \{a\}U_1\{b\} \cup \{c\} \cup U_1 = \{c, acb\} \),
\( U_3 = \{a\}U_2\{b\} \cup \{c\} \cup U_2 = \{c, acb, aacbb\} \),
\(\dots\)

并且我们看到这些语言形成一个关于包含关系递增的序列：

\( U_0 \subseteq U_1 \subseteq U_2 \subseteq U_3 \dots \)

换句话说，这是一个*递增序列*。序列 $\{U_0, U_1, U_2, ...\}$ 的极限是什么？它必须是序列中任何语言的超集。极限的一个好候选是语言

$U = \{a^i cb^i \mid i \ge 0\}$.

如果我们用 U 实例化 (15.1)，我们得到

$\{c\} \cup \{a\}U\{b\} \cup U = \{c\} \cup \{a^{i+1} c b^{i+1} \mid i \ge 0\} = \{a^i cb^i \mid i \ge 0\} = U$,

所以 U 是方程 (15.1) 的一个解。

### 15.1.3 存在性和唯一性

我们刚刚看到了计算与递归定义相关的方程的解的一种方法。然而，这样的方程可能有许多解。在我们的示例中，另一个解是

$L''_S = \{w \in \Sigma^* \mid \exists n \ge 0.w = a^n c b^n\} \cup \{w \in \Sigma^* \mid \exists n \ge 0.w = a^n c b^n\}$.

### 问题 15.1 证明 $L''_S$ 确实是 (15.1) 的解。证明 (15.1) 实际上有无穷多个解。提示：尝试 $L''_S 的一些变体。

然而，$L''_S$ 不是一个合理的解——它包含定义中未提及的形式为 $a^n c b^n$ 的字符串。在某种意义上，$L''_S$ 'tells us more than we want'。

相反，我们感兴趣的是一个最小解。

## 15.2 递归定义指定一个不动点

每个递归定义都有如下形式

$X = F(X), \quad (15.3)$

其中 X 是要定义的对象（被定义项），右侧 F(X) 是定义属性（定义项）。

如果我们知道 X 是某个集合 D 的成员，我们可以将右侧 F(X) 视为 D 上的一个函数，即 $F : D \to D$。我们称 D 为解域。

### 定义 15.2（不动点）设 D 为任意集合，设 $f : D \to D$ 为 D 上的任意函数。如果 $f(x) = x$，我们说 $x \in D$ 是 f 的不动点。

换句话说，函数 $f$ 的不动点是被 $f$ 保持不变的点。

因此，说 $X$ 满足 (15.3) 等同于说 $X$ 是右侧函数 $F$ 的不动点，我们的探索就变成了计算函数的不动点。

## 15.3 不动点定理

在本节中，我们将制定并证明一个非常重要的定理，即定理 15.3。

这个定理使用了许多我们需要定义的新概念。接下来各节的目标是定义这些概念。

> 定理 15.3（不动点定理）如果 $(D, \sqsubseteq)$ 是一个 cpo 且 $f : D \to D$ 是一个连续函数，那么 f 关于序 $\sqsubseteq$ 有一个最小不动点。这个不动点，称为 $x^*$，由以下给出

```
$x^* = \lim \{f^i(\perp) \mid i \ge 0\},$ (15.4)
```

其中 $\perp$ 是 $D$ 的底元素。

### 15.3.1 完全偏序集（Cpos）

在本书中，cpo 代表完全偏序集。

### 偏序集

偏序集是配备了一个关系 $\sqsubseteq$ 的集合，该关系与数字上的关系 $\le$（小于或等于）具有共同的属性。

我们称之为偏序集，因为我们不要求集合中的所有元素在 $\sqsubseteq$ 下都可比。

> 定义 15.4（偏序集）设 $D$ 为一个集合，称为点集，并设 $\sqsubseteq$ 为 $D$ 上的一个二元关系。如果满足以下条件，则对 $(D, \sqsubseteq)$ 称为偏序集：

- 1. 对所有 $d \in D$，$d \sqsubseteq d$（$\sqsubseteq$ 是自反的）
- 2. 对所有 $d_1, d_2 \in D$：如果 $d_1 \sqsubseteq d_2$ 且 $d_2 \sqsubseteq d_1$，则 $d_1 = d_2$（$\sqsubseteq$ 是反对称的）。
- 3. 对所有 $d_1, d_2, d_3 \in D$：如果 $d_1 \sqsubseteq d_2$ 且 $d_2 \sqsubseteq d_3$，则 $d_1 \sqsubseteq d_3$（$\sqsubseteq$ 是传递的）。

如果对所有 $d_1, d_2 \in D$ 都有 $d_1 \sqsubseteq d_2$ 或 $d_2 \sqsubseteq d_1$，则偏序集 $(D, \sqsubseteq)$ 是全序集。





![](img/2628ca4176a9a3de8ffeaec24d9f2b8a_244_0.png)

图 15.1 偏序集 $(\mathbb{N}, \le)$ 的哈塞图的一部分

### 偏序集的示例

偏序集在数学的许多不同场景中出现。

**示例 15.5** 设 $\mathbb{R}$ 为实数集，$\le$ 按通常方式定义。那么很容易证明 $(\mathbb{R}, \le)$ 是一个偏序集：我们检查定义的三个性质。显然对于所有 $x \in \mathbb{R}$ 都有 $x \le x$。同样显而易见的是，对于任何 $x, y \in \mathbb{R}$，若 $x \le y$ 且 $y \le x$，则 $x = y$。另外，若 $x \le y$ 且 $y \le z$，则 $x \le z$。$(\mathbb{R}, \le)$ 也是一个全序集（任意两个数字都可比较）。

**示例 15.6** 设 $\mathbb{N}$ 为自然数集，$\le$ 按通常方式定义。那么 $(\mathbb{N}, \le)$ 是一个偏序集。证明过程与前一个示例完全相同。

偏序集通常以哈塞图的形式给出。哈塞图是一个有向无环图（DAG），其顶点对应于点，其边对应于序关系。点越小，在图中越靠近底部。图 15.1 给出了一个示例。

**示例 15.7** 设 $\Sigma$ 为一个字母表，$u$ 和 $v$ 为 $\Sigma$ 上的字符串。若存在 $w \in \Sigma^*$ 使得 $uw = v$，则称 $u \sqsubseteq v$。此时 $(\Sigma^*, \sqsubseteq)$ 是一个偏序集。这里给出的序关系通常称为 *前缀序*，因为 $u \sqsubseteq v$ 当且仅当 $u$ 是 $v$ 的前缀。

### 问题 15.8
证明示例 15.7 中定义的 $(\Sigma^*, \sqsubseteq)$ 是一个偏序集。它也是一个全序集吗？

### 递增序列与极限

在我们的设定中，极限是一个递增序列的 *最小上界*。

**定义 15.9** 设 $(D, \sqsubseteq)$ 为一个偏序集。$D$ 中的一个 *递增序列* 是点的一个子集 $Y \subseteq D$，其中 $Y = \{y_1, y_2, y_3 \dots \}$，且对所有 $i \ge 1$ 有 $y_i \sqsubseteq y_{i+1}$。

在偏序集的文献中，递增序列常被称为 *链*。

**定义 15.10** 设 $(D, \sqsubseteq)$ 为一个偏序集，且 $Y \subseteq D$ 为任意点集。若对所有 $y \in Y$ 都有 $y \sqsubseteq x$，则称点 $x$ 为 $Y$ 的一个 *上界*。

**定义 15.11** (极限) 设 $Y$ 是 $(D, \sqsubseteq)$ 中的一个递增序列。若点 $x \in D$ 满足以下条件，则称其为 $Y$ 的一个 *极限*：

- \(x\) 是 \(Y\) 的一个上界
- 对 \(Y\) 的每个上界 \(z\)，都有 \(x \sqsubseteq z\)。

若存在，我们记 \(Y\) 在 \(D\) 中的极限为 \(\lim Y\) 或 \(\lim_{y \in Y} y\)。

**示例 15.12** 设 $(\mathbb{N}, \le)$ 为通常序关系下的自然数集。那么 42 是集合 $\{9, 17, 23, 38\}$ 的一个上界。

注意，递增序列的极限是唯一的。假设 $x_1$ 和 $x_2$ 都是 $Y$ 的极限，则根据定义 15.11 的第二个条件，由于 $x_1$ 是极限，有 $x_1 \sqsubseteq x_2$；由于 $x_2$ 是极限，有 $x_2 \sqsubseteq x_1$。但由于偏序是反对称的，故 $x_1 = x_2$。

**稍作思考 15.13** 上面示例中的集合的最小上界是什么？

**示例 15.14** 再次考虑 $(\mathbb{R}, \le)$，并设 $Y$ 为自然数集，即 $Y = \{1, 2, 3, 4, \dots \}$。那么 $Y$ 没有上界，因此 $\lim Y$ 未定义。

**示例 15.15** 设 $\mathbb{Q}$ 为有理数集，考虑递增序列
\(Y = \{x_i \mid x_i \text{ 是小数部分为 }\pi\text{ 的前 } i \text{ 位小数的数}, i \ge 0 \}\)。

那么 3.1415927、3.2 和 4 等数都是 $Y$ 的上界。然而，$Y$ 在 $\mathbb{Q}$ 中没有极限——大于或等于 $Y$ 中任意数的最小数是 $\pi$，它不是有理数。

如果我们将 $Y$ 视为集合 $\mathbb{R}$ 中的递增序列，则有 $\lim Y = \pi$。

注意，这个例子还表明，递增序列的极限不一定是序列的一个元素。

### 完备偏序集——定义

完备偏序集 $(D, \sqsubseteq)$ 是一个偏序集，具有最小点，且每个递增序列的极限都在 $D$ 内。

**定义 15.16** (完备偏序集) 偏序集 $(D, \sqsubseteq)$ 是一个完备偏序集 (_cpo_) 当且仅当

- 对每个递增序列 \( Y \subseteq D \) 的极限 \( \lim Y \) 存在
- 存在一个 _最小元_ \( \bot \in D \)（也称为 _底元素_），即一点 \( \bot \)，使得对所有 \( d \in D \) 都有 \( \bot \sqsubseteq d \)

**问题 15.17** 证明 cpo 恰好有一个底元素。即，若存在两个底元素，则它们相等。

**问题 15.18** 证明 \( \lim \emptyset = \bot \)。即，证明定义 15.16 的第二个条件实际上是多余的。

**示例 15.19** \( (\mathbb{R}, \le) \) 不是 _cpo_。例如，递增序列 \( \{1, 2, 3, 4, 5, ...\} \) 没有极限。同样，由示例 15.15 可知，\( (\mathbb{Q}, \le) \) 也不是 _cpo_。

### 15.3.2 cpo 上的连续函数

当我们为函数计算定点时，需要要求该函数是 _连续的_。在此设定中，函数连续是指它 _尊重极限_。其后果是，只有当函数的定义域和值域均按定义 15.16 为 cpo 时，谈论函数的连续性才有意义。

**稍作思考 15.20** 当我们讨论连续性时，为什么需要假设定义域和值域都是 cpo？

我们要求连续函数是 _单调的_。单调函数尊重序关系。

**定义 15.21** (单调函数) 设 \((D, \sqsubseteq)\) 为一个偏序集。函数 \(f : D \to D\) 是 _单调的_，当且仅当每当 \(d_1 \sqsubseteq d_2\) 时，也有 \(f(d_1) \sqsubseteq f(d_2)\)。

**稍作思考 15.22** 此处的单调性定义与微积分中使用的定义有何不同？

单调函数满足一个良好的性质：它们将递增序列映射为递增序列。

**引理 15.23** 设 \((D, \sqsubseteq)\) 为一个偏序集，\(f : D \to D\) 为一个单调函数。若 \(Y = \{d_1, d_2, \dots\}\) 是一个递增序列，则序列 \(f(Y) = \{f(d_1), f(d_2), \dots\}\) 也是递增的。

**问题 15.24** 证明引理 15.23。

连续函数是 _尊重递增序列极限的_ 单调函数。

**记号 15.25** 若 \(Y\) 是点集，则记 \(f(Y)\) 为所得函数值的集合：
\(f(Y) = \{f(y) \in D \mid y \in Y\}.\)

使用此记号时，我们可以这样理解连续性：函数 \(f\) 是连续的，当且仅当可以将 \(f\) “移到 lim 下面”。

**定义 15.26** (连续函数) 设 \((D, \sqsubseteq)\) 为一个 cpo，\(f : D \to D\) 为一个单调函数。若对每个递增序列 \(Y\)
\(f(\lim Y) = \lim f(Y)\) (15.5)
则称 \(f\) 是 _连续的_。

注意，引理 15.23 将保证 (15.5) 右侧的极限定义良好。

我们的连续性定义实际上是对实数上函数的众所周知的连续性概念的扩展。实值函数若图像没有“空洞”，则其保持极限，因此是连续的。

**稍作思考 15.27** 为什么保持极限是“通常”连续性概念的适当重述？

### 15.3.3 证明定点定理

所有必要的定义现已就绪，我们能够证明定理 15.3。





由于我们关注不动点，因此只考虑定义域和值域重合的函数才有意义。此类函数对某个集合 \( D \) 具有类型 \( D \to D \)，称为内函数。

### 片刻思考 15.28 我们为何只关注内函数？

让我们首先回顾不动点的定义。

### 定义 15.29（不动点）
设 \( f : D \to D \) 为一个内函数。\( f \) 的一个*不动点*是一个 \( x \in D \)，使得 \( f(x) = x \)。

### 记号 15.30
\( f^i d \) 将表示函数 \( f \) 对参数 \( d \) 已应用了 \( i \) 次。因此 \( f^0 d = d \) 且 \( f^{i+1} d = f(f^i d) \)。

### 引理 15.31
设 \( (D, \sqsubseteq) \) 为偏序集，设 \( f : D \to D \) 为单调函数。则对于任何 \( i \) 的取值，函数 \( f^i \) 都是单调的，即，若 \( d_1 \sqsubseteq d_2 \)，则 \( f^i d_1 \sqsubseteq f^i d_2 \)。

证明 对 \( i \) 进行归纳。若 \( d_1 \sqsubseteq d_2 \)，我们立即可得 \( d_1 = f^0 d_1 \sqsubseteq f^0 d_2 = d_2 \)。现在假设若 \( d_1 \sqsubseteq d_2 \)，则 \( f^i d_1 \sqsubseteq f^i d_2 \)。我们现在必须证明对 \( i + 1 \) 也成立。由于 \( f \) 是单调的，我们得到 \( f(f^i d_1) \sqsubseteq f(f^i d_2) \)，证明完成。\(\square\)

下面的引理至关重要。它告诉我们，通过反复将单调函数作用于 cpo 的底元素，我们形成一条递增链。

### 引理 15.32
设 \( (D, \sqsubseteq) \) 为 cpo，设 \( f : D \to D \) 为单调函数，并设 \(\bot\) 为 \( D \) 的底元素。则集合

\(\{f^i \bot \mid i \ge 0\} = \{\bot, f(\bot), f^2(\bot), \dots \}\)

是一个递增序列。

证明 我们集合 \(\{f^i(\bot) \mid i \ge 0\}\) 中的第 \( i \) 个元素是 \( f^i(\bot) \)。很容易看出 \( f^i(\bot) \sqsubseteq f^{i+1}(\bot) \)。因为由于 \(\bot \sqsubseteq f \bot\)，引理 15.31 告诉我们 \( f^i \bot \sqsubseteq f^{i+1} \bot \)。\(\square\)

接下来是不动点定理及其证明。

### 定理 15.51（最小不动点的存在性）
若 \( (D, \sqsubseteq) \) 为 cpo 且 \( f : D \to D \) 为连续函数，则 \( f \) 相对于 \(\sqsubseteq\) 将有一个最小不动点，记作 \( x^* \)。不动点 \( x^* \) 作为极限得到

\( x^* = \lim \{f^i \bot \mid i \ge 0\}, \quad (15.6) \)

其中 \(\bot\) 是 \( D \) 的底元素。

证明 首先注意到，引理 15.32 以及假设 $(D, \sqsubseteq)$ 为 cpo 意味着 (15.6) 中的极限定义良好。

该定理本身包含两个主张，因此有两个主张需要证明。

- 我们必须证明 $x^*$ 确实是 $f$ 的一个不动点。
- 我们必须证明 $x^*$ 是 $f$ 的最小不动点。

首先我们必须证明 $x^*$ 是一个不动点。根据定义，若 $f(x^*) = x^*$，则 $x^*$ 是一个不动点。我们使用 (15.6) 来验证这一点：

```
f(x^*) = f(\lim\{f^j \perp \mid i \ge 0\}) (15.7)
= \lim\{f^{j+1} \perp \mid i \ge 0\} (15.8)
= \lim\{f^j \perp \mid j \ge 1\} (15.9)
```

要从 (15.7) 推导到 (15.8)，我们利用了 $f$ 的连续性将 $f$ 移到 lim 下方。另外，由于 \(\perp\) 是 \( D \) 的最小元素，对于任何递增序列 \( Y \)，我们有 \(\lim(\{\perp\} \cup Y) = \lim Y\)。因此，特别是

```
\lim\{f^j \perp \mid j \ge 1\} = \lim(\{f^j \perp \mid j \ge 1\} \cup \{\perp\}) (15.10)
= \lim\{f^j \perp \mid j \ge 0\} (15.11)
= x^* (15.12)
```

这正是我们想要的。

接下来，我们必须证明 $x^*$ 是最小不动点。设 \( d \) 为任意不动点。要证明 \( x^* \) 是最小不动点，只需证明 \( x^* \sqsubseteq d \)。

由于 \(\perp\) 是 \( D \) 的最小元素，我们有 \(\perp \sqsubseteq d\)。因为 \( f \) 是单调的且 \( d \) 是不动点，根据引理 15.31，对于所有 \( i \ge 0 \)，我们有 \( f(\perp) \sqsubseteq f(d) = d \)。因此 \( d \) 是集合 \( \{f^i \perp \mid i \ge 0\} \) 的一个上界，从而得到 \( \lim\{f^i \perp \mid i \ge 0\} \sqsubseteq d \)，即 \( x^* \sqsubseteq d \)，正如所要证明的那样。

## 15.4 如何应用不动点定理

定理 15.3 非常有用。如果给定一个递归定义

```
X = F(X)
```

我们可以在将定义的解计算为 \( F \) 的不动点形式时，采用以下策略。

- 首先证明候选解的集合可以描述为一个 cpo \( (D, \sqsubseteq) \)。为此，你必须先找到 \( D \) 和 \( \sqsubseteq \)，然后证明 \( (D, \sqsubseteq) \) 确实满足 cpo 所需的条件。
  - 接下来，证明右侧函数 \( F \) 是连续的。为此，你首先证明 \( F \) 是单调的，然后证明 \( F \) 保持 \( (D, \sqsubseteq) \) 中递增序列的极限。
  - 最后，通过应用定理 15.3 计算 \( F \) 的最小不动点 \( x^* \)。

定理 15.3 只是数学中众多不动点定理中的一个。不动点定理不仅在理论计算机科学中重要，在数学经济学和理论物理等领域也同样重要。数学中最著名的不动点定理可能是 1910 年布劳威尔（Brouwer）的不动点定理（初级介绍参见 Shashkin (1991)）。

如果我们反转所有概念，而谈论递减序列、最大下界、顶元素、递减序列和反连续函数（保持递减序列极限的函数），我们将得到关于*最大*不动点的对偶结果。

### 片刻思考 15.2 这个对偶不动点定理长什么样？

## 15.5 cpo 的示例

在本节中，我们将考虑计算机科学中经常出现的两种 cpo。我们分别称它们为*子集 cpo*和*函数空间 cpo*。在第 15.6 节中，我们将看看这两种 cpo 上的一些函数示例。

### 15.5.1 子集 cpo

有些 cpo 以*集合*为其点，并使用集合包含 \( \subseteq \) 作为序关系。我们将此类 cpo 称为*子集 cpo*。我们现在来看一些有趣的例子。

### 幂集 cpo

设 \( S \) 为任意集合。那么，如果按集合包含关系对 \( S \) 的幂集的元素进行排序，我们就有 \( (\mathcal{P}(S), \subseteq) \) 是一个 cpo。

### 定理 15.3
对于任意集合 \( S \)，\( (\mathcal{P}(S), \subseteq) \) 是一个偏序集。

证明 *自反性：* 对于任何 \( S' \in \mathcal{P}(S) \)，显然有 \( S' \subseteq S' \)。*反对称性：* 若 \( S_1 \subseteq S_2 \) 且 \( S_2 \subseteq S_1 \)，我们立即得到 \( S_1 = S_2 \)。*传递性：* 假设 \( S_1 \subseteq S_2 \) 且 \( S_2 \subseteq S_3 \)。设 \( x \in S_1 \)。由于 \( S_1 \subseteq S_2 \),

![](img/2628ca4176a9a3de8ffeaec24d9f2b8a_251_0.png)

图 15.2 \( (\mathcal{P}(\{1, 2, 3\}), \subseteq) \) 的 Hasse 图

则 \( x \in S_2 \)。另外，由于 \( S_2 \subseteq S_3 \)，我们有 \( x \in S_3 \)。也就是说，若 \( x \in S_1 \) 则 \( x \in S_3 \)，因此 \( S_1 \subseteq S_3 \)。\(\square\)

然而，\( (\mathcal{P}(S), \subseteq) \) 并非全序集。一个简单的反例是任何具有两个或更多元素的集合 \( S \)。设 \( x, y \in S \)，其中 \( x \neq y \)。既不是 \( \{x\} \subseteq \{y\} \)，也不是 \( \{y\} \subseteq \{x\} \)。

### 示例 15.4
设 \( S = \{1, 2, 3\} \)。\( (\mathcal{P}(S), \subseteq) \) 的 Hasse 图如图 15.2 所示。

### 示例 15.5
设 \( S = \{1, 2, 3\} \) 并考虑偏序集 \( (\mathcal{P}(S), \subseteq) \)。集合 \( \{\emptyset, \{1\}, \{1, 3\}\} \) 是一个递增序列。另一方面，\( \{\emptyset, \{1\}, \{1, 3\}, \{2\}\} \) 不是一个递增序列。

### 片刻思考 15.6
上述示例中，为什么 \( \{\emptyset, \{1\}, \{1, 3\}\} \) 是一个递增序列？为什么 \( \{\emptyset, \{1\}, \{1, 3\}, \{2\}\} \) 不是一个递增序列？

### 定理 15.7
对于任意集合 \( S \)，\( (\mathcal{P}(S), \subseteq) \) 是一个 cpo。

**证明** 我们必须证明 \( \mathcal{P}(S) \) 有一个最小元素，并且每个递增序列都有一个属于 \( \mathcal{P}(S) \) 的极限。第一个性质很容易得到；最小元素是 \( \emptyset \)，因为对于所有 \( S' \in \mathcal{P}(S) \)，都有 \( \emptyset \subseteq S' \)。在 \( (\mathcal{P}(S), \subseteq) \) 中，递增序列的极限是什么？回顾一下，



这里的递增序列是指集合序列 \( Y = \{M_1, M_2, \dots \} \)，使得对所有 \( i \) 都有 \( M_i \subseteq M_{i+1} \)。接下来，回顾这个 \( Y \) 的极限是最小集合 \( M \)，使得对所有 \( M_i \in Y \) 都有 \( M_i \subseteq M \)。并集 \( \bigcup_i M_i \) 满足此要求，因此我们有 \( \lim_{M_i \in Y} M_i = \bigcup_i M_i \).

### 片刻思考 15.8

再次考虑示例 15.5 中的递增序列 \( Y = \{\emptyset, \{1\}, \{1, 3\}\} \)。\(\lim Y\) 是什么？

### 问题 15.9

设 \( S \) 为任意集合，并定义 \(\sqsubseteq\) 为“逆包含”，即当 \( S_2 \subset S_1 \) 时有 \( S_1 \sqsubseteq S_2 \)。证明 \( (\mathcal{P}(S), \sqsubseteq) \) 是一个 cpo（首先检查它是一个偏序集）。

### \(\Sigma\) 上的语言 cpo

子集 cpo 的一个重要示例是某个给定字母表上的语言集合。设 \(\Sigma\) 为一个字母表。那么 \(\Sigma^*\) 是 \(\Sigma\) 上的所有字符串的集合。\(\Sigma\) 上的语言是 \(\Sigma\) 上的字符串集合，因此 \(\Sigma\) 上的所有语言的集合是 \(\mathcal{P}(\Sigma^*)\)。

本节的结果告诉我们，\( (\mathcal{P}(\Sigma^*), \sqsubseteq) \) 是一个 cpo。

### 15.5.2 函数空间 cpo

其他 cpo 的点是部分函数。定义域为 \( A \)、值域为 \( B \) 的函数集合通常称为从 \( A \) 到 \( B \) 的函数空间，因此此类 cpo 通常被称为 *函数空间 cpo*。

### 从 \( A \) 到 \( B \) 的部分函数 cpo

设 \( A \) 和 \( B \) 为集合。那么 \( A \rightarrow B \) 表示定义域为 \( A \)、值域为 \( B \) 的部分函数集合。我们现在证明 \( A \rightarrow B \) 可以被视为一个 cpo。

### 定义 15.10

设 \( f : A \rightarrow B \) 为一个部分函数。\( f \) 的 *图* 是由以下定义的对的集合

\[
\text{graph}(f) = \{(a, b) \mid f(a) = b\}.
\]

现在很容易为部分函数定义一个序关系。

### 定义 15.11

在 \( A \rightarrow B \) 上定义序关系 \(\sqsubseteq\) 为

\[
f_1 \sqsubseteq f_2 \text{ if } \text{graph}(f_1) \subseteq \text{graph}(f_2).
\]

这里的直觉是，如果使用 \( f_2 \) 代替 \( f_1 \) 能够获得至少与使用 \( f_1 \) 相同的结果，那么 \( f_1 \) 就“小于”\( f_2 \)。注意，如果 \( f_1 \) 和 \( f_2 \) 碰巧是 *全函数*，则 \( f_1 \sqsubseteq f_2 \) 意味着 \( f_1 = f_2 \)。

### 示例 15.12

设 \( A = B = \mathbb{Z} \) 并考虑

\[
f_1(n) = \text{if } n \text{ is even then } 0 \text{ else } \text{undef}
\]

和

\[
f_2(n) = 0.
\]

我们有 \( f_1 \sqsubseteq f_2 \)，因为

\[
\text{graph}(f_1) = \{(n, 0) \mid n \text{ is even}\}, \quad \text{graph}(f_2) = \{(n, 0) \mid n \in \mathbb{Z}\}.
\]

### 引理 15.13

\( (A \to B, \sqsubseteq) \) 是一个偏序集。

证明 我们已通过 \(\subseteq\) 定义了 \(\sqsubseteq\)。设 \(\mathcal{G}\) 表示 \( A \to B \) 中函数的图的集合。由于 \( (\mathcal{G}, \sqsubseteq) \) 是一个子集 cpo，我们立即得到 \( (A \to B, \sqsubseteq) \) 是一个偏序集。

### 引理 15.14

\( (A \to B, \sqsubseteq) \) 是一个 cpo。

证明 我们必须表明，对于任何递增序列 \( Y \)，极限 \(\lim Y\) 是有定义的。这等同于说，如果 \( Y = \{f_0, f_1, \dots \} \) 是 \( A \to B \) 中的一个函数集合，且 \( f_0 \sqsubseteq f_1 \sqsubseteq \dots \)，那么存在一个 \( A \to B \) 中的函数 \( f \)，使得对任意 \( f_i \in Y \) 都有 \( f_i \sqsubseteq f \)，并且对于任何其他上界 \( g \) 都有 \( f \sqsubseteq g \)。这个极限就是满足 \(\text{graph}(f) = \bigcup_i \text{graph}(f_i)\) 的函数 \( f \)。

显然，这样的函数确实存在，因为 \( Y \) 中的所有函数在它们的值上是一致的：如果 \( f_i(a) = b' \) 且 \( f_j(a) = b'' \) 且 \( i \le j \)，那么我们有 \( b' = b'' \)，因为 \(\text{graph}(f_i) \subseteq \text{graph}(f_j)\)。也不难让人信服，\( f \) 实际上是 \( Y \) 的一个上界。如果 \( f(a) = b \) 有定义，那必定是因为存在某个 \( f_i \in Y \) 使得 \( f_i(a) = b \)。但由于 \( Y \) 的所有成员在它们的值上是一致的，我们有对所有 \( f_j \in Y \) 都有 \( f_j \sqsubseteq f \)。同样，很容易看出 \( f \) 是最小上界，因为它的图包含了 \( Y \) 中函数所知的恰好那些值。

cpo \( (A \to B, \sqsubseteq) \) 的最小元是完全未定义函数 \( f_\bot \)，由以下给出

\[
f_\bot(n) = \text{undef}.
\]

### \(\mathbb{N}\) 上的部分函数 cpo

以上现在告诉我们，\(\mathbb{N}\) 上的部分函数集合 \(\mathbb{N} \to \mathbb{N}\) 是一个 cpo，如果我们使用上面给出的序关系。

### 状态变换 cpo

状态变换 f 是集合 States \(\to\) States 的一个元素，因此我们可以使用上面定义的序关系将状态变换集合视为一个 cpo。

## 15.6 连续函数示例

### 15.6.1 关于函数复合的一个有用定理

在考察递归定义时，最困难的方面通常是证明右侧函数是连续的。这里以下结果通常非常有用。

### 定理 15.15

两个连续函数的复合是一个连续函数：如果函数 \(f : D \to D\) 和 \(g : D \to D\) 是连续的，那么复合 \(g \circ f : D \to D\) 也是连续的。

### 问题 15.16

证明定理 15.15

### 15.6.2 上下文无关文法

文法 (15.2) 定义了字母表 \(\{a, b, c\}\) 上的一种语言，因此候选解的定义域必须是 \(\{a, b, c\}\) 上的所有语言的集合。这个集合是 \(\mathcal{P}(\{a, b, c\}^*)\)，并可以按 \(\subseteq\) 进行排序。在 15.5.1 节中，我们看到这个解定义域确实满足 cpo 所需的条件。

右侧函数 \(F\) 必须是 (15.1)，其中 \(F\) 的递归调用被“抽象化”：

\[
F(X) = \{a\}X\{b\} \cup \{c\} \cup X
\]

\(F\) 是使用串联和集合并集定义的，因此定理 15.15 告诉我们，如果我们想证明 \(F\) 是连续的，只需证明这两个运算是连续的。我们省略了此证明，并邀请读者自行填充细节。

### 问题 15.17

证明串联函数 \(\circ\) 在 cpo \((\mathcal{P}(\Sigma^*), \subseteq)\) 上关于其每个参数都是连续函数。换句话说，对于任何语言 \(L\)，证明函数

\[
f_1(X) = X \circ L
\]

\[
f_2(X) = L \circ X
\]

都是连续的。首先证明每个函数都是单调的。

### 问题 15.18

证明并集函数 \(\cup\) 在 cpo \((\mathcal{P}(\Sigma^*), \subseteq)\) 上关于其每个参数都是连续函数。以问题 15.17 的相同方式进行，首先建立单调性。

### 15.6.3 自然数上的递归函数

以下是自然数上的一个递归函数：

\[
g(n) = \text{if } (n=0) \text{ then } 1 \text{ else } n \cdot g(n-2)
\]

我们可以将此定义改写为

\[
g(n) = f(n) \text{ where } f(n) = \text{if } (n=0) \text{ then } 1 \text{ else } n \cdot f(n-2).
\]

候选解的定义域 \(D\) 是什么？我们正在寻找自然数上的递归函数，且该函数不必对所有参数都有定义。因此 \(D\) 必须是自然数上的部分函数集合 \(\mathbb{N} \to \mathbb{N}\)，并按 15.5.2 节中定义的序关系 \(\sqsubseteq\) 进行排序。

右侧函数 \(F\) 是什么？它是

\[
F(f) = h \text{ where } h(n) = \text{if } (n=0) \text{ then } 1 \text{ else } n \cdot f(n-2).
\]

换句话说，\(F\) 是自然数上函数的函数，因此 \(F\) 的类型是 \((\mathbb{N} \to \mathbb{N}) \to (\mathbb{N} \to \mathbb{N})\)。

我们现在证明 \(F\) 是连续的。这要求我们首先建立以下引理。

### 引理 15.19

\(F\) 是单调的。

证明 假设 \(f_1 \sqsubseteq f_2\)。我们必须证明 \(F(f_1) \sqsubseteq F(f_2)\)。我们有

\[
F(f_1) = h_1 \text{ where } h_1(n) = \text{if } (n=0) \text{ then } 1 \text{ else } n \cdot f_1(n-2)
\]

和

\[
F(f_2) = h_2 \text{ where } h_2(n) = \text{if } (n=0) \text{ then } 1 \text{ else } n \cdot f_2(n-2).
\]

我们现在证明 \(h_1 \sqsubseteq h_2\)，方法是表明对于所有 \(n \in \mathbb{N}\)，如果 \(h_1(n) = k\) 则也有 \(h_2(n) = k\)。如果 \(n=0\)，则 \(h_1(n) = h_2(n) = 1\)。如果 \(n \neq 0\)，则 \(h_1(n) = n f_1(n-2)\) 且 \(h_2(n) = n f_2(n-2)\)。如果 \(h_1(n)\) 在 \(n \neq 0\) 时有定义，则 \(f_1(n-2)\) 有定义。此外，由于 \(f_1 \sqsubseteq f_2\)，\(f_2(n-2)\) 有定义，因此在这种情况下 \(h_2(n)\) 也有定义。





### 引理 15.20 $F$ 是连续的。

证明 令 $Y = \{f_0, f_1, \dots\}$ 为 $(\mathbb{N} \to \mathbb{N}, \sqsubseteq)$ 中的一个递增序列。根据引理 15.14 的证明可知，$\lim Y$ 是函数

\( f(n) = \begin{cases} f_i(n) & \text{若存在 } f_i \in Y \text{ 使得 } f_i(n) \text{ 已定义} \\ \underline{\text{未定义}} & \text{否则。} \end{cases} \) (15.13)

现在考虑 $F$-值的递增序列 $FY = \{F f_i \mid f_i \in Y\}$。我们知道 $\lim FY$ 存在，且是由函数 $h$ 定义的

\( h(n) = \begin{cases} (F f_i)(n) & \text{若存在 } (F f_i) \in FY \text{ 使得 } (F f_i)(n) \text{ 已定义} \\ \underline{\text{未定义}} & \text{否则。} \end{cases} \)

这又等价于

\( h(n) = \begin{cases} (F f_i)(n) & \text{若存在 } f_i \in Y \text{ 使得 } f_i(n) \text{ 已定义} \\ \underline{\text{未定义}} & \text{否则。} \end{cases} \) (15.14)

根据定义，当 $F f = h$ 时 $F$ 是连续的。我们通过计算 $F f$ 和 $h$ 并检查它们是否一致来证明这是成立的。

对于任意的 $f_i \in Y$，我们有

\( (F f_i)(n) = \text{若 } n = 0 \text{ 则 } 1 \text{ 否则 } n \cdot f_i(n - 2). \)

将其代入 (15.14) 得

\( h(n) = \begin{cases} 1 & \text{若 } n = 0 \\ n \cdot f_i(n - 2) & \text{若 } n > 0 \text{ 且存在 } f_i \in Y \text{ 使得 } f_i(n - 2) \text{ 已定义} \\ \underline{\text{未定义}} & \text{否则} \end{cases} \) (15.15)

当我们考察条件“若存在 $f_i \in Y$ 使得 $f_i(n - 2)$ 已定义”并回顾 (15.13) 中 $f$ 的定义时，我们看到上述内容等价于

\( (\lim FY)(n) = \begin{cases} 1 & \text{若 } n = 0 \\ n \cdot f(n - 2) & \text{若 } n > 0 \text{ 且 } f(n - 2) \text{ 已定义} \\ \underline{\text{未定义}} & \text{否则。} \end{cases} \) (15.16)

我们有函数 $F(\lim Y)$ 由

\( (F f)(n) = \text{若 } n = 0 \text{ 则 } 1 \text{ 否则 } n \cdot f(n - 2), \) (15.17)

给出，但这等价于

\( (F(\lim Y))(n) = \begin{cases} 1 & \text{若 } n = 0 \\ n \cdot f(n - 2) & \text{若 } n > 0 \text{ 且 } f(n - 2) \text{ 已定义} \\ \underline{\text{未定义}} & \text{否则,} \end{cases} \) (15.18) 这正是 (15.16)！

### 15.6.4 表示语义

根据第 15.5.2 节可知，状态变换集合 States \(\to\) States 可以看作一个 cpo，其中 \(\perp\) 是状态变换 \(\lambda s.\text{undef}\)。我们只需证明函数 \(F : \text{States} \to \text{States}\) 由

\(F = \lambda f.\lambda s.\text{若 } (\mathcal{B}[b]s = t) \text{ 则 } (f \circ \mathcal{S}[S])s \text{ 否则 } s,\) (15.19)

给出是连续的，这里我们使用了 while 循环语义的定义。此处省略证明；细节是直接的。

### **问题 15.21** 证明 (15.19) 中的函数 \(F\) 是连续的（记得先证明单调性）。

已知 \(F\) 是连续的，定理 15.3 保证 \(F$ 的最小不动点存在。而 while 循环的最终语义版本为

\(\mathcal{S}[\text{while } b \text{ do } S] = f^*\)
其中 \(f^*\) 是 \(F$ 的不动点
其中 \(F = \lambda f.\lambda s.\text{若 } (\mathcal{B}[b]s = t) \text{ 则 } (f \circ \mathcal{S}[S])s \text{ 否则 } s,\)

我们现在更仔细地观察 $f^*$ 对应的状态变换，并通过一个示例来做到这一点。让我们考虑语句

```
while ¬(x=0) do x:= x-1.
```

这里我们有

\(F^0 \perp = \perp = \lambda s.\text{未定义}\)
\(F^1 \perp = \lambda s.\text{若 } (sx \neq 0) = t \text{ 则 } (\lambda s.\text{未定义} \circ \mathcal{S}[x:= x-1])s \text{ 否则 } s,\)
\(= \lambda s.\text{若 } (sx \neq 0) = t \text{ 则 } \text{未定义 否则 } s\)
\(F^2 \perp = \lambda s.\text{若 } (sx \neq 0) = t \text{ 则}\)
\(((\lambda s.\text{若 } (sx \neq 0) = t \text{ 则 } \text{未定义 否则 } s) \circ \mathcal{S}[x:= x-1])s \text{ 否则 } s\)
\(= \lambda s.\text{若 } (sx \neq 0) = t \text{ 则 } \text{未定义 否则 } \mathcal{S}[x:= x-1]s.\)

上述推理可以继续，结果表明 $F^k \perp$ 是描述 while 循环最多遍历 $k$ 次的状态变换。

根据定理 15.3，我们看到我们的 while 循环的语义是所有这些近似的极限——即与所有 $F^k \perp$ 近似一致的状态变换。这是描述循环 *任意* 次遍历的状态变换。

## 15.7 不动点计算示例

在本节，即最后一节中，我们将使用前两节中的 cpo 和函数来展示如何计算最小不动点。

### 15.7.1 语言的递归定义

在第 15.5.1 节中，我们看到 $(\mathcal{P}(\Sigma^*), \subseteq)$ 是一个 cpo，且该 cpo 的最小元素是 $\emptyset$。再次考虑与 (15.1) 对应的函数 $f_S : \mathcal{P}(\Sigma^*) \to \mathcal{P}(\Sigma^*)$：

```
\( f_S(X) = \{a\} \cdot X \cdot \{b\} \cup \{c\} \cup X. \)
```

如果我们定义函数 $f_1(X) = \{a\} \cdot X$、$f_2(X) = X \cdot \{b\}$、$f_3(X) = X \cup \{c\}$ 和 $f_4(X) = X \cup X$，则有 $f_S = f_1 \circ f_3 \circ f_2 \circ f_1$。

我们现在可以应用定理 15.15，它告诉我们只需证明 $f_1, f_2, f_3$ 和 $f_4$ 是连续的（可以通过解决问题 15.17 和 15.18 来建立）。

定理 15.3 告诉我们 $f_S$ 有一个由 $x_S^* = \bigcup \{f_S^i \emptyset \mid i \ge 0\}$ 给出的最小不动点。我们有

```
\( f_S^0 \emptyset = \emptyset \)
\( f_S^1 \emptyset = \{c\} \)
\( f_S^2 \emptyset = \{acb\} \cup \{c\} = \{a^i c b^i \mid i \le 1\} \)
```

归纳论证告诉我们，一般来说

```
\( f_S^k \emptyset = \{a^i c b^i \mid i < k\} . \)
```

因此 $f_S^k \emptyset$ 描述了可以使用少于 $k$ 个推导步骤的语法规则推导出的字符串集合。这对应于推导关系 $\Rightarrow^k$。

### 15.7.2 自然数上的函数

让我们现在回到第 15.6.3 节中的示例。我们希望找到递增序列 $\{\perp, F^1(\perp), F^2(\perp), \dots \}$ 的极限。我们可以通过应用 $F$ 的定义来找到序列的元素：

```
F^0(\bot) = f_0
           where f_0(n) = undef,
F^1(\bot) = F(F^0(\bot))
           = f_1
           where f_1(n) = if n = 0 then 1 else undef,
F^2(\bot) = F(F^1(\bot))
           = f_2
           where f_2(n) = if n = 0 then 1 else
           if n - 2 = 0 then n else undef,
F^3(\bot) = F(F^2(\bot))
           = f_3
           where f_3(n) = if n = 0 then 1 else
           if n - 2 = 0 then n else
           if n - 2 - 2 = 0 then n \cdot (n - 2) else undef
...
```

这些项应该使我们相信，一般来说 $F^m(\bot)$ 由

```
F^m(\bot) = f  where
```

```
f(n) = if n is even and n \le m then \prod_{i=1}^{n \div 2} 2i else \mathbf{undef}. (15.20)
```

给出，这确实是可以通过对 $m$ 进行归纳来证明的。

### **问题 15.22** 通过对 $m$ 进行归纳来证明 (15.20)。基本情况和归纳步骤都需要另一个归纳论证，这次是对 $n$ 进行归纳。

从 (15.20) 我们可以看到，$F^m(\bot)$ 函数的递增序列的极限正是函数 $g_1$，由

```
g_1(n) = if n is even then \prod_{i=1}^{n \div 2} 2i else \mathbf{undef}.
```

给出。

## 15.8 等价性结果

在本节中，我们展示关于最小不动点的结果最终如何允许我们证明 **Bims** 的操作语义和表示语义是等价的。

### 15.8.1 表达式语义的等价性

我们的首个结果表达算术表达式和布尔表达式的大步语义与相应的表示语义一致。

### 引理 15.23 $\mathcal{A}[a]s = v$ 当且仅当 $s \vdash a \rightarrow_a v$。

证明 对 $a$ 的结构进行归纳。此处仅展示两种情况；其余情况类似或更简单。

$a = x$: 我们有 $\mathcal{A}[a]s = sx$ 且 $s \vdash a \rightarrow_a v$ 其中 $sx = v$。

$a = a_1 + a_2$: 根据归纳假设，我们有 $\mathcal{A}[a_1]s = v_1$ 当且仅当 $s \vdash a_1 \rightarrow_a v_1$ 且 $\mathcal{A}[a_2]s = v_2$ 当且仅当 $s \vdash a_2 \rightarrow_a v_2$。但 $\mathcal{A}[a_1 + a_2]s = \mathcal{A}[a_1]s + \mathcal{A}[a_2]s = v_1 + v_2$ 且 $s \vdash a_1 + a_2 \rightarrow_a v$ 其中 $v = v_1 + v_2$，此种情况由此得证。$\square$

### 引理 15.24 $\mathcal{B}[b]s = v$ 当且仅当 $s \vdash b \rightarrow_b v$。

### **问题 15.25** 证明该引理。

### 15.8.2 语句语义的等价性

对于表达式，等价性结果证明起来并不困难。对于语句，我们需要做更多工作。

### 定义 15.26 我们定义状态变换 $\mathcal{S}_{\text{sos}}$ 为

$\mathcal{S}_{\text{sos}}[S]s = s'$ 如果 $\langle S, s \rangle \rightarrow s'$。

等价性结果简单地说 $\mathcal{S}_{\text{sos}}$ 和 $\mathcal{S}$ 是同一个函数。

### 定理 15.27 对于每个语句 $S$ 和状态 $s$ 我们有 $\mathcal{S}_{\text{sos}}[S]s = \mathcal{S}[S]s$。

该定理的证明更为复杂，因为操作语义和表示语义都不是组合性的。出于这个原因，我们无法通过结构归纳来证明结果。相反，我们必须使用表示语义作为不动点的刻画。

要证明 $\mathcal{S}_{\text{sos}}[S] = \mathcal{S}[S]$，只需证明

### 引理 15.28 $\mathcal{S}_{\text{sos}}[S] \subseteq \mathcal{S}[S]$

和

### 引理 15.29 $\mathcal{S}[S] \subseteq \mathcal{S}_{\text{sos}}[S]$





其中 $\sqsubseteq$ 是定义 15.11 中状态变换函数上的偏序关系：

$f_1 \sqsubseteq f_2$ if for all $s$, whenever $f_1 s = s'$ then also $f_2 s = s'$

我们首先证明引理 15.28。为此，我们需要以下简单的引理。

### **引理 15.30** 我们有

$\mathcal{S}[\text{while } b \text{ do } S] = \mathcal{S}[\text{if } b \text{ then } S; \text{while } b \text{ do } S \text{ else skip}]$.

证明。我们有

$\mathcal{S}[\text{while } b \text{ do } S] = f,$

其中 $f$ 是函数的最小不动点

$\lambda g.\lambda s.\text{if } \mathcal{B}[b]s \text{ then } (g \circ \mathcal{S}[S])s \text{ else } s.$

所以

$\mathcal{S}[\text{while } b \text{ do } S] = \lambda s.\text{if } \mathcal{B}[b]s \text{ then } ((\mathcal{S}[\text{while } b \text{ do } S]) \circ \mathcal{S}[S])s \text{ else } s.$

通过应用 $\mathcal{S}$ 定义的子句，我们也有

$\mathcal{S}[\text{if } b \text{ then } S; \text{while } b \text{ do } S \text{ else skip}] = \lambda s.\text{if } \mathcal{B}[b]s \text{ then } ((\mathcal{S}[\text{while } b \text{ do } S]) \circ \mathcal{S}[S])s \text{ else } s$

我们现在可以证明引理 15.28。

证明。该引理指出，每当 $\langle S, s \rangle \to s'$ 时，我们就有 $\mathcal{S}[S]s = s'$。因此，这是关于大步语义所有转换的陈述，故证明是通过对转换规则进行归纳证明。

- [skip_bss]: 我们有 $\langle \text{skip}, s \rangle \to s$ 且 $\mathcal{S}[\text{skip}] = \lambda s.s$，所以 $\mathcal{S}[\text{skip}]s = s$。

- [ass_bss]: 假设 $\langle x := a, s \rangle \to s[x \mapsto v]$，其中 $s \vdash a \to v$。我们有 $\mathcal{S}[x := a] = \lambda s.s[x \mapsto \mathcal{A}[a]s]$。然后根据引理 15.23，我们有 $\mathcal{A}[a]s = v$，因此得到 $\mathcal{S}[x := a]s = s[x \mapsto v]$，如所期望。

- [comp_bss]: 假设 $\langle S_1; S_2, s \rangle \to s'$。我们必须证明 $\mathcal{S}[S_1; S_2]s = s'$。该转换源于

$$ \frac{\langle S_1, s \rangle \to s'' \quad \langle S_2, s'' \rangle \to s'}{\langle S_1; S_2, s \rangle \to s'} $$

根据我们的归纳假设，我们得到 $\mathcal{S}[S_1]s = s''$ 和 $\mathcal{S}[S_2]s'' = s'$。但随后我们有 $\mathcal{S}[S_2](\mathcal{S}[S_1]s) = s'$，这完成了证明的这一情况，因为 \(\mathcal{S}[S_1; S_2] = \lambda s.(\mathcal{S}[S_2] \circ \mathcal{S}[S_1])s\)。

- [if-true_bss]: 我们在此考虑状态 \(s\)，其中 \(s \vdash b \to_b \text{tt}$。由于引理 15.24 成立，我们有 \(\mathcal{B}[b]s = \text{tt}$。我们有
\[\frac{\langle S_1, s \rangle \to s'}{\langle \text{if } b \text{ then } S_1 \text{ else } S_2, s \rangle \to s'}.\]
并且根据我们的归纳假设 \(\mathcal{S}[S_1]s = s'$。由于按定义我们还有
\(\mathcal{S}[\text{if } b \text{ then } S_1 \text{ else } S_2] = \lambda s.\text{if } (\mathcal{B}[b]s = \text{tt}) \text{ then } \mathcal{S}[S_1]s \text{ else } \mathcal{S}[S_2]s\)
我们现在得到 \(\mathcal{S}[\text{if } b \text{ then } S_1 \text{ else } S_2]s = s'$，如所期望。

- [if-false_bss]: 此情况与前一情况相似，因此省略。

- [while-true_bss]: 我们在此考虑状态 \(s\)，其中 \(s \vdash b \to_b \text{tt}$。由于引理 15.24 成立并根据引理 15.30，我们有 \(\mathcal{S}[\text{while } b \text{ do } S]s = \mathcal{S}[S; \text{while } b \text{ do } S]s$。我们有
\[\frac{\langle S, s \rangle \to s'' \quad \langle \text{while } b \text{ do } S, s'' \rangle \to s'}{\langle \text{while } b \text{ do } S, s \rangle \to s'}.\]
根据我们的归纳假设，我们有 \(\mathcal{S}[S]s = s''$ 和 \(\mathcal{S}[\text{while } b \text{ do } S]s'' = s'$。这意味着 \(\mathcal{S}[\text{while } b \text{ do } S](\mathcal{S}[S]s) = s'$，所以我们得到 \(\mathcal{S}[S; \text{while } b \text{ do } S]s = s'$，正如我们要证明的。

- [while-false_bss]: 我们现在考虑状态 \(s\)，其中 \(s \vdash b \to_b \text{ff}$。同样，由于引理 15.24 成立并根据引理 15.30，我们有 \(\mathcal{S}[\text{while } b \text{ do } S]s = \mathcal{S}[\text{skip}]s$。我们有
\(\langle \text{while } b \text{ do } S, s \rangle \to s,\)
这完成了此情况。\(\square\)

要证明引理 15.29，我们需要一种不同的策略。首先，我们需要展示关于连续函数的以下一般结果。

### **定理 15.31** 假设 \((D, \sqsubseteq)$ 是一个 cpo，且 \(f : D \to D$ 是一个具有最小不动点 \(x^*$ 的连续函数。如果点 \(d \in D$ 满足 \(fd \sqsubseteq d$，则 \(x^* \sqsubseteq d$。

**证明** 我们表明对于所有 \(i \ge 0$，\(f^i \sqsubseteq d$，因为这样我们就有 \(\lim f^i \sqsubseteq x^* \sqsubseteq d$。证明通过对 \(i$ 进行归纳。

$i=0: f^0 \perp=\perp$, and obviously $\perp \sqsubseteq d$.

**假设对于** $i$，**证明对于** $i+1$: 我们假设 $f^i \sqsubseteq d$。由于 $f$ 是单调的，我们有 $f(f^i \perp) \sqsubseteq fd$。但 $f(f^i \perp) = f^{i+1} \perp$ 并且，由于 $fd \sqsubseteq d$，结果成立。

$\square$

满足 $fd \sqsubseteq d$ 的点 $d$ 通常称为 *前不动点*，因为 $fd$ 在 $d$ '之前'。

### **引理 15.29 的证明。** 我们现在通过对 $S$ 的结构进行归纳。困难的情况是 while 循环；我们展示此情况和另外两种情况。其余情况简单直接，留作练习。

$S = \mathbf{skip}$: 我们必须证明 $\mathcal{S}[\mathbf{skip}] \sqsubseteq \mathcal{S}_{sos}[\mathbf{skip}]$。所以设 $s$ 为任意状态。我们有 $\mathcal{S}[\mathbf{skip}]s = (\lambda s.s)s = s$ 并且必须表明随后也有 $\mathcal{S}_{sos}[\mathbf{skip}]s = s$。但这从转换规则 [SKIP$_{\text{BSS}}$] 立即显而易见。

$S = x := a$: 我们必须表明 $\mathcal{S}[x := a] \sqsubseteq \mathcal{S}_{sos}[x := a]$。我们有 $\mathcal{S}[x := a] = \lambda s.s[x \mapsto \mathcal{A}[a]]s$：我们必须表明，如果 $\mathcal{S}[x := a]s = s'$，则 $\mathcal{S}_{sos}[x := a]s = s'$。设 $s$ 为任意状态。我们有 $\mathcal{S}[x := a]s = s[x \mapsto \mathcal{A}[a]]s$。根据引理 15.23，我们有 $\mathcal{A}[a]s = v$ 当且仅当 $s \vdash a \rightarrow v$。由于 $\mathcal{S}_{sos}[x := a]s = s'$，其中 $\langle x := a, s \rangle \rightarrow s'$，并且 $s' = s[x \mapsto v]$，其中 $s \vdash a \rightarrow v$，此种情况下的结果现在成立。

$S = \mathbf{while} \ b \ \mathbf{do} \ S$: 我们必须表明 $\mathcal{S}[\mathbf{while} \ b \ \mathbf{do} \ S] \sqsubseteq \mathcal{S}_{sos}[\mathbf{while} \ b \ \mathbf{do} \ S]$。我们有

$\mathcal{S}[\mathbf{while} \ b \ \mathbf{do} \ S] = f^*$，

其中 $f^*$ 是以下式子的最小不动点

$F = \lambda f.\lambda s.\text{if } \mathcal{B}[b]s = \text{tt} \text{ then } (f \circ \mathcal{S}[S])s \text{ else } s$.

令 $f_{sos}$ 表示状态变换 $\mathcal{S}_{sos}[\mathbf{while} \ b \ \mathbf{do} \ S]$。我们必须表明 $f^* \sqsubseteq f_{sos}$，我们可以通过表明 $F f_{sos} \sqsubseteq f_{sos}$ 来做到这一点，因为随后结果将由定理 15.31 得出。我们有

$F f_{sos} = \lambda s.\text{if } \mathcal{B}[b]s = \text{tt} \text{ then } f_{sos}(\mathcal{S}[S]s) \text{ else } s$.

现在假设 $(F f_{sos})s = s'$。从 $\sqsubseteq$ 的定义中，我们看到我们需要表明随后也有 $f_{sos}s = s'$。

由于 $(F f_{sos})s = s'$，并且由于 $F$ 的定义涉及 $\mathcal{S}[S]s$，我们必须对某个状态 $s_1$ 有 $\mathcal{S}[S]s = s_1$ 并且 $(F f_{sos})s = f_{sos}s_1$。现在有两个子情况，取决于布尔表达式 $b$ 的值。

- 如果 $\mathcal{B}[b]s = \text{ff}$，则 $(F f_{sos})s = s$，因此此处 $s' = s$。根据引理 15.24，我们有 $s \vdash b \rightarrow_{\text{ff}} \text{ff}$，因此转换规则 [WHILE-FALSE$_{\text{BSS}}$] 适用，我们得到 $\langle \text{while } b \text{ do } S, s \rangle \to s$。但随后我们有 $f_{sos}s = s$。

- 如果 $\mathcal{B}[b]s = \text{tt}$，则 $(F f_{sos})s = f_{sos}(\mathcal{S}[S]s) = f_{sos}s_1$。根据引理 15.24，我们有 $s \vdash b \rightarrow_{\text{tt}} \text{tt}$。我们知道 $f_{sos}s_1 = s'$。根据我们的归纳假设，我们知道 $\mathcal{S}_{sos}[S]s = s_1$。由于 $f_{sos}s_1 = s'$，我们有转换 $\langle \text{while } b \text{ do } S, s_1 \rangle \to s'$ 并且转换规则 [WHILE-TRUE$_{\text{BSS}}$] 可以应用。我们得出结论，必须存在转换 $\langle \text{while } b \text{ do } S, s \rangle \to s'$。但这随后意味着 $f_{sos}s = s'$。

## 15.9 其他应用

本章介绍的数学工具有许多其他应用。在以下内容中，我们将简要介绍其中一些。

### 15.9.1 程序的逻辑属性

程序验证的一个著名方法是将程序属性描述为逻辑公式，并且以递归方式定义此类属性通常是自然的。

让我们概括一个非常简单的例子。假设我们想描述 **Bims** 程序的某个属性最终将成立（它甚至可能现在就成立）。例如，我们可能想描述我们的程序最终将终止，这意味着存在若干步骤，之后程序将已经终止。

在此，我们对程序步骤的定义将引用 **Bims** 的小步语义。

令 $Q$ 表示我们希望最终成立的属性，并让我们写 $\bigcirc F$ 如果逻辑公式 $F$ 可以在下一个程序步骤后得到保证成立：

```
\(\langle S, s \rangle \text{ satisfies } \bigcirc F\)
if there exists a $\gamma$ such that $\langle S, s \rangle \Rightarrow \gamma$ where $\gamma$ satisfies $F$
```





然后我们可以通过递归方式定义属性“$Q$ 最终为真”，记作 $EFQ$，如下

$$EFQ = Q \vee \circ EFQ.$$

因为要么 $Q$ 当前为真，要么在下一步之后 $Q$ 最终将为真。

因此，我们可以通过递归定义的公式来指定程序属性。然后可以使用定理 15.3 来计算满足 $EFQ$ 的程序配置集合。

算子 $\circ$ 被称为*模态*；具有此类算子的逻辑被称为模态逻辑，并在计算机科学中变得非常重要。考虑带有递归声明的模态逻辑的想法可以追溯到 Dana Scott 和 Jaco de Bakker 于 1969 年的未发表笔记；此后，该领域的重要发展始于 1980 年代及以后。这个时代两项特别重要的发展归功于 Dexter Kozen (1982)，他引入了所谓的命题 $\mu$-演算，以及 Emerson 和 Clarke (1980)，他们独立于 Kozen 设计了一种既包含最小固定点也包含最大固定点的模态逻辑。

### 15.9.2 递归定义的程序等价

定理 15.3 的“对偶”版本讨论了*最大*固定点的存在性，并在程序等价性研究中有应用。因为双模拟等价的定义 8.8 提到了最大双模拟关系，并且这可以递归定义。让我们在此回顾该定义。

定义 15.32 设 $\Gamma = (\Gamma, A, \xrightarrow{a})$ 为一个标记迁移系统。双模拟是满足以下条件的关系 $R \subseteq \Gamma \times \Gamma$。

如果 $xRy$ 则对于所有 $a \in A$ 都有

- 1. 如果 $x \xrightarrow{a} x'$，则存在一个 $y'$ 使得 $y \xrightarrow{a} y'$，且 $x'Ry'$。
- 2. 如果 $y \xrightarrow{a} y'$，则存在一个 $x'$ 使得 $x \xrightarrow{a} x'$，且 $x'Ry'$。

如果对于 $\Gamma$ 上的某个双模拟 $R$ 有 $xRy$，则我们说 $x$ 和 $y$ 是双模拟等价的（或双相似），并记作 $x \sim y$。

换一种说法，我们通过以下递归定义定义了关系 $\sim$。

定义 15.33 设 $\mathcal{G} = (\Gamma, A, \xrightarrow{a})$ 为一个标记迁移系统。那么 $\sim$ 是满足以下条件的最大关系 $\sim \subseteq \Gamma \times \Gamma$：

如果 $xRy$ 则对于所有 $a \in A$ 都有

- 1. 如果 \( x \xrightarrow{\alpha} x' \)，则存在一个 \( y' \) 使得 \( y \xrightarrow{\alpha} y' \)，且 \( x' \sim y' \)。
- 2. 如果 \( y \xrightarrow{\alpha} y' \)，则存在一个 \( x' \) 使得 \( x \xrightarrow{\alpha} x' \)，且 \( x' \sim y' \)。

给定一个标记迁移系统后，我们可以使用定理 15.3 的对偶版本来计算 \(\sim\)：这已被应用于设计用于检查进程等价性的高效算法。

### 15.9.3 递归定义的集合

在第 6 章中，我们见过以下集合的定义

EnvP = Pnames → Stm × EnvP

为了能够求解此类递归方程，我们需要在 cpos 之间定义一个序关系 \(\sqsubseteq\)，以便可以说 cpo \( D_1 \) “小于”另一个 cpo \( D_2 \)。

如果能做到这一点，我们就可以计算递归定义的最小解。

然而，cpos 的类不能以通常的意义成为一个 cpo。因为，如果它是，就会产生一个悖论——cpos 的类将自身作为一个成员！

因此，我们需要推广 cpo 的概念并推广定理 15.3。这可以使用一门称为范畴论的数学分支来完成；我们在此不详细描述这种方法的细节，而是参考 (Gierz et al., 2003)。

### 15.10 进一步阅读

本章所呈现的结果可以追溯到 Tarski 的工作，并且是*域理论*的一小部分，该领域既涉及纯数学也涉及理论计算机科学。

目前关于域理论已有大量文献，但两本较新的书籍值得特别提及。Gierz et al. (2003) 的著作清晰地阐述了域的数学理论，而 Amadio 和 Curien (1998) 的全面教材则非常彻底地探讨了域理论与 \(\lambda\)-演算的关系。

Bradford 和 Stirling (2001) 的综述章节中可以找到关于带有递归的模态逻辑的良好介绍。最后，推荐 Aceto et al. (2007) 的著作，因其详细且清晰地阐述了双模拟等价的固定点刻画。

# 附录 A

## **Bip** 的大步语义

在本章中，我们假设变量和过程采用静态作用域规则，介绍了语言 **Bip** 的完整大步语义。以下描述包含完整语义定义所需的所有元素，即

- 包含以下内容的抽象语法
  - 所有语法范畴的名称
  - 每个语法范畴的构成规则
- 额外集合和辅助函数的定义
- 所有迁移系统的定义；对于每个迁移系统
  - 配置集合和终端配置集合的定义
  - 通过一组迁移规则定义迁移关系

## A.1 抽象语法

### A.1.1 语法范畴

- \( n \in \mathbf{Num} \) – 数字
- \( x \in \mathbf{Var} \) – 变量
- \( a \in \mathbf{Aexp} \) – 算术表达式
- \( b \in \mathbf{Bexp} \) – 布尔表达式
- \( S \in \mathbf{Stm} \) – 语句
- \( p \in \mathbf{Pnames} \) – 过程名称
- \( DV \in \mathbf{DecV} \) – 变量声明
- \( DP \in \mathbf{DecP} \) – 过程声明

### A.1.2 构成规则

我们不呈现数字或变量的构成规则。

```
a ::= n | a_1 + a_2 | a_1 * a_2 | (a_1)
b ::= a_1 = a_2 | a_1 < a_2 | ¬b_1 | b_1 ∧ b_2 | (b_1)
S ::= x := a | skip | S_1; S_2 | if b then S_1 else S_2
    | while b do S | begin Dv Dp S end | call p
Dv ::= var x := a; Dv | ε
Dp ::= proc p is S; Dp | ε
```

## A.2 额外集合和辅助函数

我们假设存在一个函数 N : Num → Z，对于每个数字 n ∈ Num 返回 n 的值。

变量环境的集合是从变量到位置的偏函数的集合：

```
EnvV = Var ∪ {next} → Loc.
```

这里，next 是指向下一个可用位置的特殊指针。我们用 env_V 表示 EnvV 的任意成员。

函数 new : Loc → Loc 对于任何位置返回其后继（无论该后继位置是否可用）。

存储的集合是从位置到值的偏函数的集合。

```
Sto = Loc → Z.
```

我们用 sto 表示 Sto 的任意元素。

我们再次引用更新环境和存储的表示法。对于环境，我们写 env_V[x ↦ l] 表示由以下给出的环境 env'_V：

```
env'_V y = { env_V y if y ≠ x
           l      if y = x. } (A.1)
```

存储、过程环境等也存在类似的更新表示法。

我们假设变量和过程采用静态作用域规则，因此过程环境的集合由以下给出：

```
EnvP = Pnames → Stm × EnvV × EnvP. (A.2)
```

我们让 env_P 遍历 EnvP。

## A.3 迁移系统

我们的操作语义不为 Num 或 Var 定义迁移系统。

### A.3.1 Aexp 的迁移系统

($\Gamma_{\mathbf{Aexp}}, \rightarrow_a, T_{\mathbf{Aexp}}$) 如下定义。

### *配置*

$\Gamma_{\mathbf{Aexp}} = \mathbf{Aexp} \cup \mathbb{Z}$.

### *终端配置*

$T_{\mathbf{Aexp}} = \mathbb{Z}$.

此迁移系统中的迁移关系相对于环境-存储对，因此形式为

$env, sto \vdash a \rightarrow_a v$.

$\rightarrow_a$ 定义为在 Table A.1 的规则下闭合的最小关系。

### A.3.2 Bexp 的迁移系统

($\Gamma_{\mathbf{Bexp}}, \rightarrow_b, T_{\mathbf{Bexp}}$) 如下定义。

### *配置*

$\Gamma_{\mathbf{Bexp}} = \mathbf{Bexp} \cup \{tt, ff\}$.

### *终端配置*

$T_{\mathbf{Bexp}} = \{tt, ff\}$.

此迁移系统中的迁移关系相对于环境-存储对，因此形式为

$env, sto \vdash b \rightarrow_b t$.

$\rightarrow_b$ 定义为满足 Table A.2 规则的最小关系。





[PLUS-BIP_BSS]
env_V, sto |- a1 ->_a v1 env_V, sto |- a2 ->_a v2
-----------------------------------------
env_V, sto |- a1 + a2 ->_a v
where v = v1 + v2

[MINUS-BIP_BSS]
env_V, sto |- a1 ->_a v1 env_V, sto |- a2 ->_a v2
-----------------------------------------
env_V, sto |- a1 - a2 ->_a v
where v = v1 - v2

[MULT-BIP_BSS]
env_V, sto |- a1 ->_a v1 env_V, sto |- a2 ->_a v2
-----------------------------------------
env_V, sto |- a1 * a2 ->_a v
where v = v1 * v2

[PARENT-BIP_BSS]
env_V, sto |- a1 ->_a v1
---------------------
env_V, sto |- (a1) ->_a v1

[NUM-BIP_BSS]
---------------------
env_V, sto |- n ->_a v if N[[n]] = v

[VAR-BIP_BSS]
---------------------
env_V, sto |- x ->_a v
if env_V x = l and sto l = v

表 A.1 Aexp 的大步操作语义

### A.3.3 DecV 的转换系统

变量声明的语义由转换系统 \((\Gamma_{\mathbf{DecV}} : \rightarrow_{DV}, T_{\mathbf{DecV}})\) 给出。

### 配置

\(\Gamma_{DV} = (\mathbf{DecV} \times \mathbf{EnvV} \times \mathbf{Sto}) \cup (\mathbf{EnvV} \times \mathbf{Sto}), \quad T_{DV} = \mathbf{EnvV} \times \mathbf{Sto}.\)

### 终端配置

\(T_{\mathbf{DecV}} = \mathbf{EnvV} \times \mathbf{Sto}.\)

### 转换关系

转换形式如下

\(\langle D_V, env_V, sto \rangle \rightarrow_{DV} \langle env'_V, sto' \rangle.\)

且转换关系 \(\rightarrow_{DV}\) 定义为满足表 A.3 中规则的最小关系。

| 规则 | 推理规则 |
|---|---|
| [EQUALS-1-BSS] | \(\frac{env_V, sto \vdash a_1 \rightarrow_a v_1 \quad env_V, sto \vdash a_2 \rightarrow_a v_2}{env_V, sto \vdash a_1 = a_2 \rightarrow_b \text{tt}}\) 当 \(v_1 = v_2\) |
| [EQUALS-2-BSS] | \(\frac{env_V, sto \vdash a_1 \rightarrow_a v_1 \quad env_V, sto \vdash a_2 \rightarrow_a v_2}{env_V, sto \vdash a_1 = a_2 \rightarrow_b \text{ff}}\) 当 \(v_1 \neq v_2\) |
| [GREATERTHAN-1-BSS] | \(\frac{env_V, sto \vdash a_1 \rightarrow_a v_1 \quad env_V, sto \vdash a_2 \rightarrow_a v_2}{env_V, sto \vdash a_1 < a_2 \rightarrow_b \text{tt}}\) 当 \(v_1 < v_2\) |
| [GREATERTHAN-2-BSS] | \(\frac{env_V, sto \vdash a_1 \rightarrow_a v_1 \quad env_V, sto \vdash a_2 \rightarrow_a v_2}{env_V, sto \vdash a_1 < a_2 \rightarrow_b \text{ff}}\) 当 \(v_1 \nless v_2\) |
| [NOT-1-BSS] | \(\frac{env_V, sto \vdash b \rightarrow_b \text{tt}}{env_V, sto \vdash \neg b \rightarrow_b \text{ff}}\) |
| [NOT-2-BSS] | \(\frac{env_V, sto \vdash b \rightarrow_b \text{ff}}{env_V, sto \vdash \neg b \rightarrow_b \text{tt}}\) |
| [PARENT-BSS] | \(\frac{env_V, sto \vdash b_1 \rightarrow_b v}{env_V, sto \vdash (b_1) \rightarrow_b v}\) |
| [AND-1-BSS] | \(\frac{env_V, sto \vdash b_1 \rightarrow_b \text{tt} \quad env_V, sto \vdash b_2 \rightarrow_b \text{tt}}{env_V, sto \vdash b_1 \wedge b_2 \rightarrow_b \text{tt}}\) |
| [AND-2-BSS] | \(\frac{env_V, sto \vdash b_1 \rightarrow_b \text{ff}}{env_V, sto \vdash b_1 \wedge b_2 \rightarrow_b \text{ff}}\) (\(i \in \{1, 2\}\)) |

表 A.2 \(\rightarrow_b\) 的大步转换规则

### A.3.4 DecP 的转换系统

我们的语义由转换系统 \((\Gamma_{\mathbf{DecP}}, \rightarrow_{DP}, T_{\mathbf{DecP}})\) 给出。

### 配置

\(\Gamma_{DP} = (\mathbf{DecP} \times \mathbf{EnvP}) \cup \mathbf{EnvP},\)
\(T_{DP} = \mathbf{EnvP}.\)

[VAR-DECLBSS]
(Dv, envv'', sto[l |-> v]) ->_DV (envv', sto')
(var x := a; Dv, envv, sto) ->_DV (envv', sto')
where envv, sto |- a ->_a v
and l = envv next
and envv'' = envv[x |-> l][next |-> new l]

[EMPTY-VARBSS]
(e, envv, sto) ->_DV (envv, sto)

表 A.3 变量声明的大步语义

### 终端配置

T_DecP = EnvP.

### 转换关系

转换形式如下

env |- <Dp, envp> ->_Dp envp'

且转换关系 ->_Dp 定义为满足表 A.4 中转换规则的最小关系。

[PROC-BIPBSS]
env |- (Dp, envp[p |-> (S, envv, envp)]) ->_Dp envp'
env |- (proc p is S ; Dp, envp) ->_Dp envp'

[PROC-EMPTY-BIPBSS]
env |- (e, envp) ->_Dp envp

表 A.4 过程声明的转换规则（假设完全静态作用域规则）

### A.3.5 Stm 的转换系统

此处我们有转换系统 (Gamma_Stm, ->_T, T_Stm)。

### 配置

Gamma_Stm = Stm × Sto ∪ Sto.

### 终端配置

$T_{\mathbf{Stm}} = \mathbf{Sto}$.

### 转换关系

转换相对于变量环境和过程环境，因此形式如下

$env_V, env_P \vdash \langle S, sto \rangle \to sto'$.

转换关系 $\to$ 是满足表 A.5 中规则的最小关系。

[ASS-BIP_BSS]
env_v, env_p |- <x := a, sto> -> sto[l |-> v]
where env_v, sto |- a ->_a v and env_v x = l

[SKIP-BIP_BSS]
env_v, env_p |- <skip, sto> -> sto

[COMP-BIP_BSS]
env_v, env_p |- <S_1, sto> -> sto''
env_v, env_p |- <S_2, sto''> -> sto'
---------------------------------------
env_v, env_p |- <S_1; S_2, sto> -> sto'

[IF-TRUE-BIP_BSS]
env_v, env_p |- <S_1, sto> -> sto'
---------------------------------------
env_v, env_p |- <if b then S_1 else S_2, sto> -> sto'
if env_v, sto |- b ->_b tt

[IF-FALSE-BIP_BSS]
env_v, env_p |- <S_2, sto> -> sto'
---------------------------------------
env_v, env_p |- <if b then S_1 else S_2, sto> -> sto'
if env_v, sto |- b ->_b ff

[WHILE-TRUE-BIP_BSS]
env_v, env_p |- <S, sto> -> sto''
env_v, env_p |- <while b do S, sto''> -> sto'
-----------------------------------------------
env_v, env_p |- <while b do S, sto> -> sto'
if env_v, sto |- b ->_b tt

[WHILE-FALSE-BIP_BSS]
env_v, env_p |- <while b do S, sto> -> sto
if env_v, sto |- b ->_b ff

[BLOCK-BIP_BSS]
<D_V, env_v, sto> ->_DV (env_v', sto'')
env_v', <D_P, env_p> ->_DP env_p'
env_v', env_p' |- <S, sto''> -> sto'
---------------------------------------
env_v, env_p |- <begin D_V D_P S end, sto> -> sto'

[CALL-STAT-STAT_BSS]
env_v'[next |-> l], env_p' |- <S, sto> -> sto'
env_v, env_p |- <call p, sto> -> sto'
where env_p p = (S, env_v', env_p') and l = env_v next

# 附录 B

## 在 SML 中实现语义定义

本章描述了如何在 SML 中实现结构化操作语义，从而构建一个原型解释器。我们将研究 **Bims** 的操作语义及其带有 repeat-until 循环、非确定性和并行性的扩展。

以下介绍以 Standard ML 为起点（NJ-SML, 2002；Moscow ML, 2002），但该设置易于适应其他函数式语言，如 Ocaml（Hickey, 2007）或 Haskell（Peyton Jones, 2003）。

## B.1 抽象语法

语言的抽象语法可以通过 SML 中的 datatype 声明轻松捕获。对于每个语法范畴，我们引入一个 datatype，其形成规则通过每个规则的 datatype 构造函数来捕获。我们还需要就基本语法范畴 **数字** 和 **变量** 的元素表示达成一致。

对比下面带有 repeat-until 循环的 **Bims** 抽象语法版本，

- n ∈ Num – 数字
- x ∈ Var – 变量
- a ∈ Aexp – 算术表达式
- b ∈ Bexp – 布尔表达式
- S ∈ Stm – 语句

S ::= x:=a | skip | S1;S2 | if b then S1 else S2 |
while b do S | repeat S until b
b ::= a1 = a2 | a1 < a2 | ~b1 | b1 /\ b2 | (b1)
a ::= n | x | a1+a2 | a1*a2 | a1-a2 | (a1)

使用以下 SML datatype 声明

```
type Var = string;
```

```
datatype aexp = N of int | V of var |
    Add of aexp * aexp |
    Mult of aexp * aexp |
    Sub of aexp * aexp |
    Parent of aexp;
```

```
datatype bexp = TRUE | FALSE |
    Eq of aexp * aexp |
    Le of aexp * aexp |
    Neg of bexp |
    And of bexp * bexp;
```

```
datatype stmt = Ass of var * aexp | Skip |
    Comp of stm * stm |
    If of bexp*stm*stm |
    While of bexp * stm |
    Repeat of stm * bexp
```

程序

```
x := 4;
y := 2;
repeat
  x := x+y
until x = y
```

可以表示为 datatype 值

```
Comp ( (Ass ("x", (N 4))),(Comp (Ass ("y", (N 2))),
    ((Ass
        ((Repeat
            ( "x" ,(Add ((V "x"),(V "y"))))),
            (Eq (Add (V "x") (V "y"))))))
```





一个明显的补充是构建一个解析器，以 Bims 源代码作为输入并返回相应的数据类型值。

## B.2 过渡系统

我们以一种略微间接的方式表示过渡系统。让我们先考虑算术表达式的大步语义，然后再考虑语句的语义。

### B.2.1 程序状态

我们将程序状态集表示为从变量到整数的函数的数据类型。这变为

```
type Z = int
type T = bool
type States = Var -> Z
```

程序状态 [x |-> 3, y |-> 0] 描述为

```
fun s_init "x" = 3
  | s_init "y" = 0
```

### B.2.2 算术和布尔表达式的语义

我们用函数来描述过渡关系 ->_a

```
a_val :: aexp -> (States -> Z)
```

定义如下

a_val a s = v 当 s |- a ->_a v 时。

在 ->_a 的定义中的每个过渡规则都由 a_val 定义中的一个子句表示。例如，规则

```
[MULTbss] s |- a1 ->a v1   s |- a2 ->a v2
---------------------------------------- where v = v1 . v2
s |- a1 * a2 ->a v
```

变为

...

(* a_val 的其他子句 *)

```
a_val (Mult (a1, a2)) s = (a_val a1 s) * (a_val a2 s)
```

如果我们想找到算术表达式求值得到的值，我们可以将 a_val 应用于一个算术表达式和一个状态，例如

```
(* other clauses for a_val *)
a_val (Add ((N 2), (N 2))) s_init
```

## B.3 语句的大步语义

我们必须首先定义配置集。我们通过声明数据类型 config 来实现这一点

```
datatype config = Inter of Stm * States |
   Terminal of States
```

语句大步语义的实现遵循与算术表达式语义实现相同的思想。我们通过定义函数 bss_stm 来实现过渡关系 ->，给出如下

```
bss_stm S = s' if <S, s> -> s'.
```

bss_stm 的定义中必须为每个过渡规则提供一个子句。例如，规则

```
[COMPBSS] <S1, s> -> s'' <S2, s''> -> s'
-----------------------------
      <S1;S2, s> -> s'
```

变为

```
(* other clauses for bss_stm *)
```

```
bss_stm (Inter ((Comp (ss1, ss2)), s)) =
let val Terminal s' = bss_stm (Inter (ss1, s))
    val Terminal s'' = bss_stm (Inter (ss2, s'))
in Terminal s''
end;
```

要模拟 Bims 程序的执行，我们将 bss_stm 应用于一个配置。

**问题 B.1（重要）** 实现一个描述 **Aexp** 语义中推导树的 SML 数据类型，并定义一个函数 **maketree**，对于任何给定的配置 \(\langle S, s \rangle\)，如果存在这样的树，则返回根为 \(\langle S, s \rangle \Rightarrow s'\) 的推导树。

## B.4 语句的小步语义

实现 **Bims** 小步语义背后的思想与实现大步语义所用的思想完全类似。我们将过渡关系 \(\Rightarrow\) 实现为函数 **sss_stmt**，给出如下

```
sss_stmt S = \gamma if \langle S, s \rangle \Rightarrow \gamma.
```

与之前一样，过渡规则变为函数定义中的子句。规则

```
[COMP-1sss] \frac{\langle S_1, s \rangle \Rightarrow \langle S'_1, s' \rangle}{\langle S_1; S_2, s \rangle \Rightarrow \langle S'_1; S_2, s \rangle}

[COMP-2sss] \frac{\langle S_1, s \rangle \Rightarrow s'}{\langle S_1; S_2, s \rangle \Rightarrow \langle S_2, s' \rangle}
```

变为

```
sss_stmt (Inter (Comp (ss1, ss2)) s) =
case sss_stmt (Inter (ss1, s)) of
  Inter (ss1',s') => Inter (Comp (ss1', ss2)) s',
| Terminal s' => Inter (ss2,s'));
```

请注意，规则的侧边条件如何对应 case 构造。

**问题 B.2** 实现 **Aexp** 的小步语义。

## B.5 并行性

当我们实现描述具有非确定性语言的过渡规则时——例如 **Bims** 的非确定性选择或并行组合扩展——我们必须以某种不同的方式进行。

考虑扩展了并行组合的 **Bims** 语义。这里我们实现函数 **sss_stmt**:

sss_stm <S, s> = {γ | (S, s) => γ}。

也就是说，对于任何给定的配置，我们计算*所有可能的直接后继配置的集合*。SML 中没有集合类型，因此我们定义 `sss_stm` 使其返回所有直接后继配置的*列表*。

考虑规则

```
[PAR-1-sss] <S1, s> => <S1', s'> / <S1 par S2, s> => <S1' par S2, s'>
```

```
[PAR-2-sss] <S1, s> => s' / <S1 par S2, s> => <S2, s'>
```

```
[PAR-3-sss] <S2, s> => <S2', s'> / <S1 par S2, s> => <S1 par S2', s'>
```

```
[PAR-4-sss] <S2, s> => s' / <S1 par S2, s> => <S1, s'>
```

这些共同在 `sss_stm` 的定义中产生以下子句。我们定义辅助函数 *左合并* 和 *右合并*。它们分别将左组件和右组件的后继配置列表与另一个并行组件的后继列表组合成一个新的配置列表。

```
local
fun leftcombine (Inter (ss1,s1) :: l1) ss2 =
    (Inter (Par (ss1,ss2),s1)) :: (leftcombine l1 ss2)
  | leftcombine ( (Terminal s1) :: l1) ss2 =
    (Inter (ss2,s1)) :: (leftcombine l1 ss2)
  | leftcombine [] ss2 = []
```

```
fun rightcombine ss1 (Inter (ss2,s2)) :: l2) =
(Inter (Par (ss1,ss2),s2)) :: (rightcombine ss1 l2)
| rightcombine ss1 ( (Terminal s2) :: l2) =
(Inter (ss1,s2)) :: (rightcombine ss1 l2)
| rightcombine ss1 [] = []
```

```
in
...
(* other clauses for sss_stm *)
sss_stm (Inter ((Par (ss1, ss2)), s)) =
let val ss1parts = (sss_stm (Inter (ss1, s)))
val ss2parts = (sss_stm (Inter (ss1, s)))
val ss1results = leftcombine ss1parts ss2
val ss2results = rightcombine ss1 ss2parts
in ss1results @ ss2results
end;
end;
```

# 参考文献

- Abadi, M., and Gordon, A. D. 1999. 加密协议演算：spi 演算。*信息与计算*，**148**(1), 1–70.
- Aceto, L., Ingólfsdóttir, A., Larsen, K.G., and Srba, J. 2007. *响应系统：建模、规范与验证*. 剑桥：剑桥大学出版社.
- Aczel, P. 1988. *非良基集合*. CSLI 讲义，第 14 卷。斯坦福：语言与信息研究中心.
- Allison, L. 1987. *指称语义实用介绍*. 剑桥：剑桥大学出版社.
- Alves-Foss, J. (编). 1999. *Java 的形式语法与语义*. 计算机科学讲义，第 1523 卷。柏林：Springer-Verlag.
- Amadio, R. M., and Curien, P.-L. 1998. *域与 Lambda 演算*. 剑桥：剑桥大学出版社.
- Apt, K. R. 1981. Hoare 逻辑十年：综述 – 第 1 部分。*ACM 程序设计语言与系统事务*，**3**(4).
- Backus, J. 1978. 编程能否摆脱 von Neumann 风格？*ACM 通讯*，**21**(8), 613–641.
- Backus, J., and Naur, P. 1960. 算法语言 ALGOL 60 报告。*ACM 通讯*，**3**, 299–314.
- Backus, J., and Naur, P. 1963. 算法语言 ALGOL 60 修订报告。*ACM 通讯*，**6**(1), 1–20.
- Bengtsson, J., Larsen, K. G., Larsson, F., Pettersson, P., and Yi, W. 1995. UPPAAL - 实时系统自动验证工具套件。收录于 Alur, R., Henzinger, T. A., and Sontag, E. D. (编), *混合系统*。计算机科学讲义，第 1066 卷。柏林：Springer-Verlag。页 232–243。
- Berry, G., and Boudol, G. 1992. 化学抽象机。*理论计算机科学*，**96**(1), 217–248.
- Board, Ariane 501 Inquiry. 1996. *报告*. `http://esamultimedia.esa.int/docs/esa-x-1819eng.pdf`.
- Börger, E., Fruja, N. G., Gervasi, V., and Stärk, R. F. 2005. C# 语义的高级模块化定义。*理论计算机科学*，**336**(2–3), 235–284.
- Bradfield, J., and Stirling, C. 2001. 模态逻辑与 mu-演算：导论。收录于 Bergstra, J. A., Ponse, A., and Smolka, S. A. (编), *过程代数手册*。阿姆斯特丹：Elsevier Science。第 1.4 章。





Chahub, F., and Braga, C. 2007. Maude MSOS 工具. 理论计算机科学电子笔记, 176(4), 133–146.

Church, A. 1932. 逻辑基础的一组公设. 数学年刊, 33, 346–366.

Church, A. 1936. 初等数论中一个不可解的问题. 美国数学杂志, 58(2), 345–363.

Church, A. 1940. 简单类型理论的一个公式化. 符号逻辑杂志, 5(2), 56–68.

Church, A. 1941. Lambda 转换演算. (AM-6) (数学研究丛书). Princeton, NJ: Princeton University Press.

Diehl, S. 2000. 面向自然语义的编译器和抽象机生成. 计算形式方面, 12(2), 71–99.

Emerson, E. A., and Clarke, E. M. 1980. 使用不动点表征并行程序的正确性属性. 第 169–181 页，载于第 7 届自动机、语言和编程研讨会论文集. London: Springer-Verlag.

ESA. 2001. Ariane 5. http://esapub.esrin.esa.br/br2001/Ariane-5.pdf.

Giacalone, A., Mishra, P., and Prasad, S. 1989. Facile：并发与函数式编程的对称集成. 并行编程国际杂志, 18(2), 121–160.

Gierz, G., Hofmann, K. H., Keimel, K., Lawson, J. D., Mislove, M., and Scott, D. S. 2003. 连续格与域. 数学及其应用百科全书, 第 93 卷. Cambridge: Cambridge University Press.

Goguen, J., and Malcolm, G. 1996. 命令式程序的代数语义. Cambridge, MA: MIT Press.

Gordon, M. J. C. 1979. 编程语言的指称描述：导论. Berlin: Springer-Verlag.

Gordon, M. J. C., Milner, R., Morris, L., Newey, M. C., and Wadsworth, C. P. 1978. LCF 中交互式证明的元语言. 第 119–130 页，载于程序设计语言原理.

Guessarian, I. 1981. 代数语义. 计算机科学讲义, 第 99 卷. Berlin: Springer-Verlag.

Hansen, M. R., and Rischel, H. 1999. 使用 Standard ML 的编程导论. New York, NY: Addison-Wesley.

Hickey, J. 2007. Objective Caml 导论. Cambridge University Press.

Hoare, C. A. R. 1969. 计算机编程的公理基础. 计算机协会通讯, 12(10), 576–580.

Hoare, C.A.R. 1985. 通信顺序进程. New York, NY: Prentice-Hall.

Holzmann, G. J. 1990. 计算机协议的设计与验证. Prentice-Hall.

Hudak, P., Hughes, J., Peyton-Jones, S., and Wadler, P. 2007. Haskell 简史：优雅地惰性求值. 载于 HOPL III：第三届 ACM SIGPLAN 编程语言历史会议论文集. New York, NY: ACM.

Hutchinson, N. C., Raj, R. K., Black, A. P., Levy, H. M., and Jul, E. 1987 (10 月). Emerald 编程语言报告. 技术报告 87/22. Datalogisk Institut, Københavns Universitet.

INRIA. 1995–2005. Caml 语言.

Jacopini, G., and Böhm, C. 1966. 流程图、图灵机及仅具有两个形成规则的语言. 计算机协会通讯, 9, 366–371.

# 参考文献

Jensen, K., and Wirth, N. 1975. PASCAL 用户手册与报告. 第二版. 计算机科学讲义, 第 18 卷. Berlin: Springer-Verlag.

Knuth, D. E. 1967. ALGOL 60 中剩余的问题点. 计算机协会通讯, 10, 611–18.

Kozen, D. 1982. 命题 \(\mu\)-演算的研究结果. 第 348–359 页，载于 Nielsen, M., 和 Schmidt, E. M. (编), ICALP. 计算机科学讲义, 第 140 卷. Springer-Verlag.

Landin, P. J. 1964. 表达式的机械求值. 计算机杂志, 6(4), 308–320.

Landin, P. J. 1966. 接下来的 700 种编程语言. 计算机协会通讯, 9(3), 157–166.

Jet Propulsion Laboratories. 1999 (9 月). NASA 火星气候轨道器被认为已丢失.

Microsoft. 2009. F#. http://msdn.microsoft.com/fsharp.

Milner, R. 1978. 编程中的类型多态性理论. 计算机与系统科学杂志, 17, 348–375.

Milner, R. 1980. 通信系统演算. 计算机科学讲义. Berlin: Springer-Verlag.

Milner, R. 1989. 通信与并发. Prentice-Hall International.

Milner, R. 1992. 函数即进程. 计算机科学中的数学结构, 2(2), 119–141.

Milner, R. 1999. 通信与移动系统：\(\pi\)-演算. Cambridge: Cambridge University Press.

Milner, R., Parrow, J., and Walker, D. 1992a. 移动进程演算，I. 信息与计算, 100(1), 1–40.

Milner, R., Parrow, J., and Walker, D. 1992b. 移动进程演算，II. 信息与计算, 100(1), 41–77.

Milner, R., Tofte, M., Harper, R., and MacQueen, D. 1997. Standard ML 定义（修订版）. Cambridge, MA: MIT Press.

Moscow ML. 2002. Moscow ML 主页. http://www.dina.kvl.dk/~sestoft/mosml.html.

Mosses, P. D. 1975. 数学语义与编译器生成. 博士论文, Oxford University.

Mosses, P. D. 1976. 使用指称语义进行编译器生成. 第 436–441 页，载于 Mazurkiewicz, A. W. (编), MFCS. 计算机科学讲义, 第 45 卷. Berlin: Springer-Verlag.

NASA. 1999. 事故调查委员会 I 阶段报告. ftp://ftp.hq.nasa.gov/pub/pao/reports/1999/MCO_report.pdf.

Nielson, F., and Nielson, H. R. 2007. 带应用的语义：入门. Berlin: Springer-Verlag.

NJ-SML. 2002. Standard ML. http://cm.bell-labs.com/cm/cs/what/smlnj/index.html.

Owre, S., Rushby, J. M., and Shankar, N. 1992. PVS：一个原型验证系统. 第 748–752 页，载于 Kapur, D. (编), CADE. 计算机科学讲义, 第 607 卷. Berlin: Springer-Verlag.

Park, D.M.R. 1981. 并发与无穷序列上的自动机. 第 167–183 页，载于 Deussen, P. (编). 第 5 届 GI 会议论文集. 计算机科学讲义, 第 104 卷. Berlin: Springer-Verlag.

Paulson, L. 1982. 面向语义的编译器生成器. 第 224–233 页，载于 POPL '82：第 9 届 ACM SIGPLAN-SIGACT 编程语言原理研讨会论文集. New York, NY: ACM.

Paulson, L. C. 1996. 面向工作程序员的 ML. Cambridge: Cambridge University Press.

Pettersson, M. 1999. 编译自然语义. 计算机科学讲义, 第 1549 卷. Berlin: Springer-Verlag.

Peyton Jones, S. 2003. Haskell 98 语言与库：修订报告. Cambridge: Cambridge University Press.

Pierce, B. C. 2002. 类型与编程语言. Cambridge, MA: MIT Press.

Plotkin, G. 1981. 运算语义的结构化方法. 技术报告 FN-19. 奥胡斯大学计算机科学系. 转载于逻辑与代数编程杂志, 60–61, 17–139 (2004).

Plotkin, G. 2004. 结构化运算语义的起源. 逻辑与代数编程杂志, 60–61, 3–15.

Puhlmann, F., and Weske, M. 2005. 使用 \(\pi\)-演算形式化工作流模式. 第 153–168 页，载于 van der Aalst, W. M. P., Benatallah, B., Casati, F., 和 Curbera, F. (编), 业务流程管理. 计算机科学讲义, 第 3649 卷. Berlin: Springer-Verlag.

Regev, A., Silverman, W., and Shapiro, E. Y. 2001. 使用 \(\pi\)-演算过程代数表示和模拟生物化学过程. 第 459–470 页，载于太平洋生物计算研讨会.

Reppy, J.H. 1992. 高阶并发. 博士论文, 康奈尔大学计算机科学系.

Reynolds, J. C. 1999. 编程语言理论. Cambridge: Cambridge University Press.

Roscoe, A. W. 1995. 使用 CSP 和 FDR 建模和验证密钥交换协议. 第 98–107 页，载于 CSFW. New York, NY: IEEE Computer Society.

Russell, B., and Whitehead, A. N. 1910. 数学原理. Cambridge: Cambridge University Press.

Sangiorgi, D. 1998. 类型化对象到类型化 \(\pi\)-演算的诠释. 信息与计算, 143(1), 34–73.

Sangiorgi, D., and Walker, D. 2001. \(\pi\)-演算：移动进程理论. Cambridge: Cambridge University Press.

Schmidt, D. A. 1986. 指称语义：语言开发的方法论. Boston, MA: Allyn & Bacon, Inc.

Scott, D., and Strachey, C. 1971. 迈向计算机语言的数学语义. 编程研究组技术专著 PRG-6. 牛津大学计算机实验室.

Scott, D. S. 2000. 对 Strachey 及其工作的一些反思. 高阶与符号计算, 13(1/2), 103–114.

Scott, Dana. 1976. 数据类型作为格. 工业与应用数学学会计算机杂志, 5(3), 522–587.

Shashkin, Y. 1991. 不动点. New York, NY: American Mathematical Society.

Sipser, M. 2005. 计算理论导论. 第二版. Florence, KY: Course Technology.

Stoy, J. E. 1977. 指称语义：Scott-Strachey 编程语言理论方法. Cambridge, MA: MIT Press.





- Strachey, C. 1966. 走向形式语义学. 第198–220页，收录于《计算机编程形式语言描述语言》。阿姆斯特丹：北荷兰出版社。

- Strachey, C. 1967. 编程语言基本概念. 讲义，国际计算机编程暑期学校，哥本哈根。重印于《高阶与符号计算》，13(1/2)，1–49（2000）。

- Tait, W. 1967. 有限型泛函的内涵解释 I. 《符号逻辑杂志》，32(2)，198–212。

- Tait, W. 1975. 种理论的可实现性解释. 第240–251页，收录于 Parikh, R. (编), 《逻辑学术讨论会》. 数学讲义，第453卷. 柏林：施普林格-维尔格.

- Tarski, A. 1935. 形式化语言中的真理概念. 《哲学研究》，1，261–405.

- Velleman, D. J. 2006. 如何证明它：一种结构化方法. 第二版. 剑桥：剑桥大学出版社.

- Walker, D. 1991. 面向对象编程语言的π-演算语义学. 第532–547页，收录于 Ito, T., 和 Meyer, A. R. (编), TACS. 计算机科学讲义，第526卷. 柏林：施普林格-维尔格.

- Winskel, G. 1993. 编程语言形式语义学. 剑桥，马萨诸塞州：麻省理工出版社.

# Index

- λ演算, 174, 248
- 抽象, 174
- 应用, 174
- 应用, 176
- 绑定, 175
- 自由变量, 175
- 操作语义学, 175
- 替换, 176
- 变量, 174
- λ记法, 212
- 抽象, 212
- 应用, 212
- 条件表达式, 213
- 高阶函数, 213
- 偏函数, 213
- 表达式类型, 212
- π演算
- 抽象, 转换, 127
- 绑定名称, 125, 126, 131
- 自由名称, 125, 131
- 作用域外溢, 125
- 作用域入侵, 127
- 语义学, 129
- 标记语义学, 130
- 归约语义学, 129
- 结构一致性, 127
- 替换, 129
- 抽象语法, 27
- 实际参数, 95, 104
- 代数语义学, 8
- ALGOL 60, 5, 100, 211
- 按名调用, 52
- 其中的问题, 102
- α转换, 109, 127, 176
- 反对称, 225
- 阿丽亚娜5号, 12
- 公理语义学, 8
- 巴库斯，约翰, 5, 100, 173
- 基本类型, 188, 192
- 行为
- 全局, 115
- 局部, 114, 115
- 贝里，热拉尔, 114
- 双模拟语义学, 31, 32, 41
- Bims, 28
- Stm 的大步语义学, 45
- 示例, 48
- Stm 的小步语义学, 53
- 绑定构造, 110
- 绑定构造, 125
- Bip, 79
- Aexp 的语义学, 83
- Bexp 的语义学, 83
- Stm 的语义学, 85
- 声明的语义学, 84
- 双模拟, 247
- 双模拟等价, 70, 247
- 块, 80
- 邦多尔，热拉尔, 114
- Bump, 94
- Cab, 113
- 按名调用, 100
- 按引用调用, 96
- 按值调用, 99
- 信道, 91
- CCS, 7, 113
- 链, 227
- 信道, 113
- 化学抽象机器, 114
- 化学抽象机器, 127
- 丘奇，阿隆佐, 174
- 选择, 123
- 声明, 142, 143
- Coat, 134, 142
- Cola, 161
- 通信
- 异步, 119
- 同步, 115
- 完备偏序集, 225
- 复合类型, 189
- 复合元素, 28
- 组合性, 35, 215, 218
- 非组合性规则示例, 36, 48
- 并发, 76
- 大步语义学尝试, 77
- 小步语义学, 77
- 配置, 30, 33
- 终止, 30, 33
- 无混淆, 202
- 连接词, 18
- 与, 18
- 非, 18
- 或, 18
- 常量, 176
- 常量折叠问题, 211
- 连续函数, 228, 229
- 复合, 236
- 示例, 236
- exp, 225
- 示例, 232
- 函数空间, 234
- 幂集, 232, 233
- 子集, 232
- CSP, 113
- 德·巴克尔，雅科, 247
- 德布鲁因索引, 108
- 声明, 142
- 类, 143, 146
- 方法, 147, 161
- 对象, 147, 161
- 过程, 85
- 带参数, 96
- 记录, 134
- 变量, 84, 161
- 指称语义学, 214
- 语句的, 216
- 指称语义学, 7, 211, 239
- Aexp 的, 214
- Bexp 的, 216
- Stm 的, 216
- x Stm, 218
- 与结构操作语义学的等式语义学, 10, 241
- 推导树, 34
- 构造, 48-52
- 确定性, 38, 61
- 域理论, 91, 248
- Emerald, 161
- 自态函数, 230
- 环境, 163
- 方法环境, 163
- 对象环境, 145
- 过程环境, 82
- 记录环境, 136
- 类型环境, 199
- 变量环境, 80
- 变量环境, 81, 144, 154
- 环境-存储模型, 80
- 更新记法, 81
- 对象的环境-存储模型, 144
- 等价关系, 22, 70
- 大步和小步语义学的, 55
- 等价关系, 22, 70
- 求值上下文, 156
- 定点, 224, 230
- 定理, 225, 229, 230
- 应用, 231
- Flat, 177
- 大步语义学, 178, 179
- 有界变量, 202
- 闭包, 178
- 自由变量, 201
- 递归闭包, 178
- 小步语义学, 180, 199, 201
- for循环, 71
- for循环, 95
- 形式参数, 104
- 构成规则, 28
- 函数, 22
- 偏, 23
- 全, 23
- 函数空间, 23
- 函数式编程语言, 171
- 非纯函数式编程语言, 172
- 纯函数式编程语言, 171
- 广义过程名, 139
- 广义变量, 137
- Haskell, 174
- 哈斯图, 226, 233
- 直接成分, 28
- 命令式语言, 171
- 初始代数, 121
- 递增序列, 227
- 归纳, 16
- 在转换序列长度上, 55
- 交错, 163
- 詹森，耶恩, 103
- 克努斯，D. E., 5
- 科泽，德克斯特, 247
- 标记转换系统, 247
- 最小上界, 227
- 最小元, 228
- 最小下界, 227
- Lisp, 227
- Lisp, 172, 173, 211
- 位置, 81
- 程序逻辑, 246
- 逻辑关系, 206
- 无限循环
- 在大步语义学中, 52
- 在小步语义学中, 54
- 火星气候轨道器, 13
- 麦卡锡，约翰, 5
- 元变量, 28
- 方法
- 声明, 146
- 环境, 146
- 方法环境, 163
- 米尔纳，罗宾, 123, 209
- ML, 173, 177
- OCaml, 172, 174
- 标准ML, 172, 174
- 模态逻辑, 277
- 模型, 247
- 单调函数, 228, 229
- 名称冲突, 107–109, 127, 129, 131, 176
- 瑙，彼得, 5, 100
- new, 81
- next, 81, 145
- 非确定性, 73
- 角度, 65, 75
- 双模拟, 74
- 有界, 74
- 恶魔式, 65, 75
- 小步语义学, 75
- 非组合性, 218
- 对象
- 声明, 147
- 动态创建, 143, 144
- 路径表达式, 143
- 序列, 148
- 参数
- 实际, 95, 104
- 形式, 95, 104
- 机制, 95
- 参数, 94
- 窄化, 100
- 引用, 96
- 值, 99
- 帕罗，约阿希姆, 123
- 偏函数
- cpo, 234, 235
- 偏序, 225
- 执行, 226
- 哈斯图, 226
- Pascal, 5, 6, 100, 172, 211
- Pf, 121
- 多态类型, 205, 209
- 幂
- cpo, 232, 233
- 定点, 245
- 前缀序, 227
- 前提, 32
- 过程调用, 80
- 动态作用域规则
- 大步语义学, 89
- 混合作用域规则
- 大步语义学, 91
- 递归, 90, 97, 98, 158
- 移除, 161, 162
- 静态作用域规则
- 大步语义学, 93
- 小步语义学, 159
- 过程声明
- 动态作用域规则, 89
- 混合作用域规则, 90
- 静态作用域规则, 92
- 过程环境, 25, 104
- 对于大步语义学, 85, 95, 104
- 对于混合作用域规则, 89
- 对于静态作用域规则, 90
- 对于静态作用域规则, 92
- 进程演算, 113, 123
- 通过……证明
- 基于转换序列长度的归纳, 61
- 通过……证明
- 基于转换序列长度的归纳, 58
- 数学归纳法, 16
- 转换归纳, 39, 56, 60
- 量词
- 存在, 18
- 全称, 18
- 记录, 134, 135
- 递归定义, 222, 224
- 定义函数, 224
- 定义, 224
- 关于 EnvP, 91, 248
- 关于 N 上的函数, 237, 240
- 关于语言, 222, 224, 236, 240
- 关于集合, 242
- 缩窄, 223
- 解, 223
- 递归定义的集合, 91
- 引用透明, 172
- 自反, 22, 225
- 关系, 21
- 二元, 21
- 余数, 114, 162
- repeat循环, 66
- 运行时栈, 154, 155, 163
- 罗素，伯特兰, 186
- 安全, 192
- 作用域规则
- 根据 ALGOL 60 报告, 103
- 动态, 86, 89, 159
- 大步语义学, 89
- 异常, 88
- 混合, 90
- 静态, 86, 92, 158
- 斯科特，达纳, 7, 80, 211, 247
- SECD 机器, 173




- 语义范畴, 214
- 语义等价, 70
- 语义函数, 214
- 集合, 19
  - 基数, 91
  - 笛卡尔积, 21
  - 相等, 19
  - 交集, 20
  - 幂集, 20, 167
  - 子集, 19
  - 并集, 20
  - 集合抽象, 19
- 侧条件, 32
- 副作用, 197
- 小步语义, 31, 36, 41
- 标准 ML, 172
- 状态, 44
  - 更新, 44
- 状态变换, 217, 220
- 完全偏序集, 296
- 语义学, 81, 154
- 克里斯托弗·斯特雷奇, 7, 80, 211
- 结构化操作语义, 8
  - 与指称语义的等价性, 10, 241
- 结构化声明, 134
  - 对象, 134
  - 记录, 134
  - 结构体, 134
- 替换, 129
  - 对 Aexp, 105
  - 对 Bexp, 106
  - 在 Bump 中按名调用, 104
  - 在 DecP 中, 109
  - 在 Stm 中, 109
  - 在 Stm 中, 110
- 瑞典, 19
- 对称, 22
- 语法范畴, 27, 28
- A. 塔斯基, 4
- 终止配置, 30, 33
- 终止
  - 在小步语义中, 54
  - 在大步语义中, 52
- 全序集, 225
- 转移, 30
- 转移归纳, 56
- 转移规则, 27, 32, 33
  - 结论, 32
  - 前提, 32
  - 侧条件, 32
- 转移序列, 37
- 转移系统, 27, 30
  - 配置, 30
  - 定义, 30
  - 全局, 164, 166
  - 标签, 115, 164
  - 局部, 164
  - 终止配置, 30
- 传递, 22, 225
- 类型, 186
  - 检查, 186, 187
  - 推导, 193, 194, 203
  - 环境, 190
  - 更新, 187
  - 推断, 187, 209
  - 判断, 186, 190, 199, 203
  - 规则, 186
  - 安全, 192
  - Bump, 193, 195
- 类型环境, 199
- 类型系统, 185
  - 对 Bump, 188
  - 对 Flan, 198
- 松弛, 197
- 上界, 227
- 验证, 11
  - 工具, 14
- 大卫·沃克, 123
- 类型正确, 187, 188
- while 循环, 187
  - 大步语义, 47
  - 指称语义, 217, 218
  - 指称语义, 239
  - 作为不动点的语义, 239
  - 小步语义, 53
- A. N. 怀特海, 186
- 尼克劳斯·维尔特, 6
