

## TELS：从示例中学习文本编辑任务

Ian H. Witten 和 Dan Mo

## 引言

使用交互式文本编辑器的人经常会遇到简单的重复编辑任务，这些任务手动执行既琐碎又乏味，但又难以自动化。当文本缺乏正式结构时，结构化编辑器或简单的键盘宏都无法胜任。定制程序通常不值得考虑：这些任务充满了特殊情况，会推高程序的成本，而该程序可能只使用一次。

图 1–3 说明了三项此类任务。它们都涉及重新格式化文本数据库：地址列表、一组比赛得分和参考文献。每项任务都可以使用具有宏定义功能的编辑器来完成，但这需要仔细的事先规划，并且第一次很难做对。此外，任何编程解决方案都存在过度僵化的问题——在现实中，任务是逐步定义的，并且可能会随着遇到更多示例而扩展。在实践中，人们可能通过手动编辑每个条目来完成此类任务，也许在可行时使用全局查找和替换来执行子任务。

通过示例编程似乎是解决这些问题的自然方法。与其编程任务，用户只需演示任务的示例，

### 图 2. 重新格式化简单数据库

```
Cardinals 5, Pirates 2.
Tigers 3, Red Sox 1.
Red Sox 12, Orioles 4.
Yankees 7, Mets 3.
Dodgers 8, Giants 4.
Brewers 9, Braves 3.
Phillies 2, Reds 1.
```

```
GameScore[winner 'Cardinals'; loser 'Pirates'; scores [5,2]].
GameScore[winner 'Tigers'; loser 'Red Sox'; scores [3,1]].
GameScore[winner 'Red Sox'; loser 'Orioles'; scores [12,4]].
GameScore[winner 'Yankees'; loser 'Mets'; scores [7,3]].
GameScore[winner 'Dodgers'; loser 'Giants'; scores [8,4]].
GameScore[winner 'Brewers'; loser 'Braves'; scores [9,3]].
GameScore[winner 'Phillies'; loser 'Reds'; scores [2,1]].
```

如何执行它，从中合成一个自行执行任务的程序。[Nix 84] 通过仅查看输入和输出，并寻找将输入文本块映射到相应输出块的转换，研究了将“示例”技术应用于文本编辑。虽然这对于图 2 那样严格结构化的任务（取自 Nix 的论文）效果良好，但当面对涉及规则和例外的不那么人为的转换时，如图 1 和 3 所示，它就会失效。相比之下，本文开发的方案采用过程式立场：记录编辑操作并将其概括为一个将输入转换为输出的程序。这似乎为复杂、结构松散的编辑问题提供了更好的潜力，其中可能出现许多不同的情况。

## 逐示例讲解

一种名为 TELS 的文本编辑示例编程原型方案于 1988-89 年设计并构建 [Mo 89]。为了了解系统的运行情况，请考虑图 1 的地址列表重新格式化任务。问题是获取写在单行上的姓名和地址，并重新格式化它们，使姓名、街道地址、城市和邮政编码分别位于不同行，且电话号码不出现。

要以常规方式自动化此任务，人们会为姓名和地址构建一个解析器。解析器需要知道，例如，Calgary 是一个城市；邮政编码和电话号码具有特定的格式；以及

### 图 3. 重新格式化参考文献

```
*Abi-Ezzi, S.S.
*D 1986
*T An implementer's view of PHIGS
*J Computer Graphics and Application
*V 12-23
*D January
*O
*K *
*A Ackley, D.H.
*A Hinton, G.E.
*A Sejnowski, T.J.
*D 1985
*T A learning algorithm for Boltzman machines
*J Cognitive Science
*P 147-169
*K *
*A Addis, T.R.
*A Hinton, G.E.
*D 1987
* . . .
```

```
* . . .
*T A framework for knowledge elicita
*J Proc First European Conference on
*O September
*K *
*A Allen, J.F.
*A Maintenan, J.A.
*D 1986,
*T Planning using a temporal world m
*J Artificial Intelligence
*P March
*K *
*A Allen, J.F.
*D 1983
*T Maintaining knowledge about tempo
*J Comm ACM
*V 26
*P 832-843
*O May
*D May
*K *
```

Abi-Ezzi, S.S. (1986), "PHIGS 的实现者视角", Computer Graphics and Applications, 第 12–23 页, 2 月。
Ackley, D.H., Hinton, G.E. 和 Sejnowski, T.J. (1985), "Boltzman 机器的学习算法", Cognitive Science, 第 9 卷, 第 147–169 页。
Addis, T.R. 和 Hinton, G.E. (1987), "知识获取框架", 第一届欧洲知识获取会议论文集, 9 月。
Allen, J.F. 和 Koomen, J.A. (1986), "使用时间世界模型进行规划", Artificial Intelligence, 3 月。
Allen, J.F. (1983), "关于时间实例的知识维护", Comm ACM, 第 26 卷, 第 832–843 页, 5 月。

城市的象限可以是 N.W.、S.W. 等，并且旨在构成街道地址的一部分；等等。但是，新信息和例外情况不断出现。

例如，在第二个示例中，我们发现套房号应单独占一行（示例 7 中还有公寓号）。我们发现 Banff 虽然会出现在城市列表中，也可以是街道名称的一部分。示例 5 和 6 为电话号码格式带来了新变化。示例 6 中该人的姓氏有一个错误，这不会造成任何困难，但不祥地预示着，如果示例中更关键的部分拼写错误或输入错误，可能会出现问题。

使用 TELS 时，这项工作的处理方式截然不同。用户开始编辑，向系统发出信号表明正在这样做，并以自然的方式编辑第一个块。她在 "Bix,m" 之后的位置（此处使用符号 "m" 使空格字符可见）进行选择并键入 RETURN。她在 "N.W.," 之后的位置进行选择并键入另一个，然后在 "Calgary," 之后进行选择。最后，她选择电话号码 "284-4983" 并再次键入 RETURN 以删除它并插入一个分隔空行。最后，她向系统发出信号表示示例结束。基本上，用户在每个逗号后都键入了 RETURN，但 "N.W." 是特殊的，电话号码也是。

现在 TELS 接管了。它建议在 "Bryce," 之后选择位置并插入 RETURN，用户接受了这些建议。（显示和接受建议的用户界面很简单，并不特别新颖；本文侧重于示例编程方面。）在 "Suite 1," 之后也会发生同样的情况。然后系统建议在 "2741 Banff Blvd.," 之后插入 RETURN，但用户拒绝了，将光标移至 "N.W.," 之后并键入 RETURN。示例的其余部分被正确预测，接下来的两个示例也是如此。但是，在 "Helen|Bonnie" 行上，只选择了电话号码 "(405) 220-6578" 的最后七位数字，用户不得不纠正这一点。下一行又出现问题，RETURN 被建议在 "S.E.," 之前而不是之后；用户再次进行了更正。任务的其余部分被正确执行。

本示例中的文本是我们所说的“半结构化”文本：用户可以识别地址、电话号码等，但系统没有这些概念，只能用字母、分隔符和数字等单位以及它们的组合（如单词、行和段落）来解释用户操作。这与 [Myers 91b] 的方法形成对比，后者从文档结构的内置知识出发，将编辑操作与结构元素相关联——在我们的示例中，即姓名、街道地址等元素。

## 原则

我们的工作基于五条简单的原则，这些原则部分源于一项初步实验，该实验使用了几种不同的编辑任务，所有任务都需要重新格式化半结构化信息块。向 12 名受试者展示了这些任务，并观察他们使用简单的文本编辑器进行工作。

