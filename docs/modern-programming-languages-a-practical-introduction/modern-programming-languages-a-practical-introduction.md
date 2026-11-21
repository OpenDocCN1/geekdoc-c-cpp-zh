# 现代编程语言 实践指南


致

John Galloway McCubbin

1931–2000

## 第 10 章 作用域
### 10.1 简介 .................................................... 148
### 10.2 定义与作用域 ......................................... 149
### 10.3 使用块的作用域 ........................................... 151
### 10.4 使用带标签命名空间的作用域 ............................. 154
### 10.5 使用原始命名空间的作用域 ........................... 157
### 10.6 动态作用域 ............................................... 159
### 10.7 关于分离编译的一些说明 ........................... 161
### 10.8 总结 ...................................................... 162

- 习题 ............................................................ 162
- 进一步阅读 .................................................... 164

## 第 11 章 第四次审视 ML
### 11.1 简介 .................................................... 165
### 11.2 枚举 .................................................... 166
### 11.3 带参数的数据构造子 ........................... 167
### 11.4 带参数的类型构造子 ........................... 169
### 11.5 递归定义的类型构造子 ....................... 171
### 11.6 总结——告别 ML ................................... 176

- 习题 ............................................................ 177
- 进一步阅读 .................................................... 179

## 第 12 章 变量的内存位置
### 12.1 简介 .................................................... 181
### 12.2 活动特定变量 ............................... 182

- 其他类型的变量 ......................................... 183

### 12.3 活动记录 ............................................ 184
### 12.4 活动记录的静态分配 ..................... 185
### 12.5 活动记录的动态栈 ........................ 187
### 12.6 处理嵌套函数定义 ........................ 194
### 12.7 作为参数的函数 ....................................... 198
### 12.8 长寿命函数 .......................................... 200
### 12.9 总结 ...................................................... 202

- 习题 ............................................................ 203

## 第 13 章 初探 Java 205
### 13.1 简介 ....................................205
### 13.2 思考对象 ........................206
### 13.3 简单表达式与语句 ...........208

- 常量与类型 ............................208
- 整数算术运算符 ...............210
- 实数算术运算符 ..................210
- 字符串连接 .......................211
- 比较运算符 ...........................211
- 布尔运算符 ..............................212
- 带副作用的运算符 ....................212
- 方法调用 ...................................216
- 对象创建表达式 ....................218
- 结合性、优先级，.....................
- 强制类型转换，以及诸如此类 .........................218
- 表达式语句 ..........................219
- 复合语句 ............................220
- 声明语句 .........................221
- if 语句 ...............................222
- while 语句 ............................222
- return 语句 ...........................223

### 13.4 类定义 ...............................223
### 13.5 关于引用与指针 .................229
### 13.6 Java 语言系统入门 ...231
### 13.7 总结 ....................................233

- 习题 ............................................233
- 进一步阅读 ......................................236

## 第 14 章 内存管理 237
### 14.1 简介 ....................................237
### 14.2 使用 Java 数组的内存模型 ..............238
### 14.3 栈 ..........................................240
### 14.4 堆 ...........................................244

- 首次适配机制 ..........................245
- 合并空闲块 .........................250
- 快速列表与延迟合并 .............252
- 碎片化 ..................................254
- 其他堆机制 ..........................255

### 14.5 当前堆链接 ..............................257

- 追踪当前堆链接 .....................257
- 堆压缩............................................260
- 垃圾回收.........................................261

### 14.6 总结............................................265

- 习题....................................................265
- 进一步阅读............................................268

## 第 15 章 再探 Java ........................ 269
### 15.1 简介 ......................................... 269
### 15.2 实现接口 .............................. 269
### 15.3 扩展类 .................................... 274
### 15.4 扩展与实现 ........................... 280
### 15.5 多重继承及如何在没有它的情况下生存 .... 281
### 15.6 泛型一瞥 ................................... 283
### 15.7 总结 ........................................... 288

- 习题 ................................................. 288

## 第 16 章 面向对象 ........................... 297
### 16.1 简介 ......................................... 297
### 16.2 面向对象编程 .......................... 298

- 面向对象的 ML ................................... 298
- 非面向对象的 Java ............................. 302
- 摘要 .............................................. 306

### 16.3 各式各样的面向对象语言特性 ... 306

- 类 .............................................. 306
- 原型 ........................................... 307
- 继承 .......................................... 308
- 封装 ........................................ 309
- 多态 ......................................... 310

### 16.4 总结 ........................................... 312

- 习题 ................................................. 313
- 进一步阅读 ........................................... 316

## 第 17 章 第三次审视 Java ......................... 318
### 17.1 简介 ......................................... 318
### 17.2 可抛出类 .................................... 319
### 17.3 捕获异常 .................................. 321
### 17.4 抛出异常 ........................ 326
### 17.5 受检异常 ......................... 329
### 17.6 错误处理 ............................. 332

- 仅前置条件 ........................ 333
- 全定义 .......................... 334
- 致命错误 .............................. 335
- 错误标记 ............................ 336
- 抛出异常 ....................... 339

### 17.7 finally .................................... 342
### 17.8 总结——告别 Java ................ 343

- 习题 ....................................... 344
- 进一步阅读 ................................. 356

## 第 18 章 参数 357
### 18.1 简介 ............................... 357
### 18.2 对应关系 ............................. 358
### 18.3 按值传递 ................................... 359
### 18.4 按结果传递 .................................. 362
### 18.5 按值-结果传递 ............................ 364
### 18.6 按引用传递 ............................... 366
### 18.7 按宏展开传递 ......................... 371
### 18.8 按名传递 .................................... 374
### 18.9 按需传递 .................................... 376
### 18.10 规范问题 ...................... 378
### 18.11 总结 ................................ 379

- 习题 ....................................... 379

## 第 19 章 初探 Prolog 382
### 19.1 简介 ............................... 382
### 19.2 构建基础——Prolog 项 ........... 383
### 19.3 Prolog 语言系统入门 .... 385
### 19.4 规则 ...................................... 389
### 19.5 Prolog 的两面 .................... 393
### 19.6 关于项解释的一些说明 ........... 395
### 19.7 运算符 .................................. 395
### 19.8 列表 ...................................... 397

- 列表的特殊表示法 ................ 397





- append 和其他灵活谓词 ...... 398
- reverse 和其他不灵活谓词 .... 401
- 匿名变量 .................... 403
### 19.9 否定与失败 ................. 404
### 19.10 Prolog 擅长什么 ............. 406
### 19.11 结论 ........................ 409
- 练习 ............................... 410
- 建议阅读 ......................... 413

## 第 20 章 再探 Prolog
### 20.1 引言 ....................... 414
### 20.2 统一 ........................ 415
- 出现检查 ........................ 417
### 20.3 过程视角 .................. 418
- 回溯 ............................ 419
- 替换 ............................ 419
### 20.4 实现视角 ............. 421
- 分辨步骤 ..................... 421
- Prolog 解释器 .................. 422
- 收集替换 ............ 424
### 20.5 抽象视角 – 证明树 ..... 425
- 证明树定义 ................... 426
- 无限证明树 .................... 427
- 变量重命名 ....................... 429
### 20.6 Prolog 的轻松一面 ......... 431
- 带引号的原子作为字符串 ................. 431
- write 和 read .......................... 432
- assert 和 retract ...................... 433
- 切割 ................................. 434
- 冒险游戏 ....................... 435
### 20.7 结论 ......................... 442
- 练习 ............................... 443

## 第 21 章 成本模型
### 21.1 引言 ....................... 445
### 21.2 列表的成本模型 ............. 446
### 21.3 函数调用的成本模型 .... 451
### 21.4 Prolog 搜索的成本模型 ..... 458
### 21.5 数组的成本模型 ............ 459
### 21.6 虚假成本模型 ....................................465
### 21.7 结论 ................................................467
- 练习 ........................................................468

## 第 22 章 第三次探讨 Prolog
### 22.1 引言 ..............................................471
### 22.2 数值计算 ...................................471
- 数值求值 ........................................473
- 数值比较 .....................................474
- 示例 ....................................................475
### 22.3 问题空间搜索 ..................................478
- 背包问题 ....................................478
- 八皇后问题 ..............................484
### 22.4 结论——告别 Prolog ......................489
- 练习 ........................................................489
- 建议阅读 ................................................491

## 第 23 章 形式语义
### 23.1 引言 ..............................................493
### 23.2 语言一 ............................................494
- 解释器 ..............................................495
- 自然语义 ......................................498
### 23.3 语言二——添加变量 ....................499
- 解释器 ..............................................500
- 自然语义 ......................................502
- 关于错误 ................................................503
### 23.4 语言三——添加函数 ...................504
- 解释器 ..............................................504
- 自然语义 ......................................508
- 关于错误 ................................................509
- 关于求值顺序 .........................510
### 23.5 其他形式语义 ....................511
- 操作语义 ...................................511
- 公理语义 .....................................512
- 直示语义 ..................................514
### 23.6 结论 ................................................515
- 练习 ........................................................516
- 建议阅读 ................................................519

## 第 24 章 编程语言的历史
### 24.1 引言 ....................................................521
### 24.2 编程史前 .............................521
- 巴比伦程序员的故事 ...................522
- 穆罕默德·阿尔·花拉子密的故事 .........................523
- 奥古斯塔·艾达，洛夫莱斯伯爵夫人的故事 ........................................523
### 24.3 早期编程语言 ...............................525
- Plankalkül 的故事 ...............................525
- Fortran 的故事 ........................................527
- Lisp 的故事 ...........................................530
- Algol 的故事 ..........................................534
- Smalltalk 的故事 ......................................537
### 24.4 本书涉及的语言 ....................................540
- Prolog 的故事 .........................................540
- ML 的故事 .............................................542
- Java 的故事 ...........................................543
### 24.5 结论 ................................................546
- 建议阅读 .............................................547
- 后记.........................................................550
- 索引..............................................................551

## 前言

本书向已掌握至少一种语言基本编程的学生介绍多种编程语言的概念。它适合用于计算机科学和计算机工程专业的本科课程。它涵盖了 ACM《计算机科学课程2008》中出现的编程语言领域的所有知识单元，并深入介绍了核心单元。它在三种不同的编程范式中提供编程练习。从哲学上讲，它与 ACM 报告完全一致，该报告在 3.2.4 节中强调了这一新建议：

> 计算机科学专业人员经常为不同目的使用不同的编程语言，并且必须能够随着领域的发展在职业生涯中学习新语言。因此，学生必须认识到学习和应用新编程语言的好处。学生还必须认识到，编程范式的选择可以显著影响人们思考问题和表达问题解决方案的方式。为此，我们相信所有学生都必须学习在多个范式中进行编程。

本书包含两种截然不同类型的章节：实用章节和理论章节。实用章节是三种截然不同的编程语言——ML、Java 和 Prolog——的自包含入门教材，其中至少两种语言对几乎所有这个水平的学生来说都是新语言。学生将快速了解每种语言在语言学上独特的部分，并获得足够的简单编程练习来熟悉该语言的编程范式。所有这些语言都有优秀的免费实现，可在多种平台上使用，包括 Windows、Unix 和 Macintosh；本书的网站 http://www.webber-labs.com/mpl.html 上有关于如何获取它们的说明。

理论章节介绍编程语言的基本原理。它们与实用章节交错排列，顺序使得可以使用新学语言中的示例来说明思想，并在理论主题与编程实践的相关性最明显时涵盖理论主题。例如，第 23 章通过从用 Prolog 编写的简单解释器开始来处理形式语义。这些解释器自然导向使用大步操作语义的语言定义。这就是为什么形式语义在书中出现得如此之晚：只有在 Prolog 教程结束时，学生才准备好从 Prolog 练习进入这个相关的抽象主题。

本书以入门级别编写。它旨在对使用任何语言完成基本 CS1/CS2 序列的大多数学生来说易于理解（而且有趣！）。该主题其他书籍的一个常见缺陷是它们假设太多：比目标受众中大多数学生实际拥有的更多计算背景、更多数学成熟度以及对抽象和分类的更多天然兴趣。做出此类假设非常诱人，因为编程语言理论中许多有趣的部分对这个水平的学生来说不可及。但这对大多数学生并不有利。一个学期有足够多的材料，而无需诉诸要求了解计算机体系结构、操作系统、形式语言和自动机、数理逻辑或归纳证明技术的主题。使用本书的课程不必放在长长的先修课程链的末尾。这使得它在各种 CS/CE 课程中都很有用。

由于其叙述性、基于教程的组织，只要时间允许，按顺序使用本书教学很容易。如果学生已经知道其中一种语言（最可能是 java），可以跳过或浏览几个教程章节，为更深入地覆盖其他章节或引入额外材料腾出空间。如果必须跳过更多章节，最重要的章节依赖关系大致如下表所示：

| 章节 | 依赖的章节 |
|---|---|
| 1: 编程语言 | |
| 2: 定义程序语法 | |
| 3: 语法与语义的交汇 | 2 |
| 4: 语言系统 | |
| 5: 初探 ML | 2, 3 |
| 6: 类型 | 4 |
| 7: 再探 ML | 2, 3, 5 |
| 8: 多态 | 4, 6 |





- 9: ML 第三次探讨 2, 3, 5, 7
- 10: 作用域 4
- 11: ML 第四次探讨 2, 3, 5, 7, 8, 9
- 12: 变量的内存位置 4, 5, 7, 9
- 13: Java 初探 2, 3
- 14: 内存管理 2, 3, 13
- 15: Java 第二次探讨 2, 3, 13
- 16: 面向对象 2, 3, 5, 7, 9, 13, 15
- 17: Java 第三次探讨 2, 3, 13, 15
- 18: 参数 2, 3, 13
- 19: Prolog 初探 2, 3
- 20: Prolog 第二次探讨 2, 3, 19
- 21: 成本模型 2, 3, 4, 5, 13, 19, 20
- 22: Prolog 第三次探讨 2, 3, 19, 20
- 23: 形式语义 2, 3, 4, 5, 7, 9, 10, 12, 19, 22.2
- 24: 编程语言简史 杂项

特别是，第 11、14、21 和 22 章可以跳过，对其他章影响不大。如果学期末时间紧迫，最好跳过第 21 和 22 章（22.2 除外），而不是第 23 或 24 章。第 23 章回顾并阐明了前面章节中的许多重要概念。第 24 章放在最后，并非因为编程语言史不重要，而是因为当学生理解一些正在讲述其历史的概念时，这部分内容更有趣。

这种基本组织在本书第一版中效果良好，第二版也没有偏离它。但第二版在许多方面进行了更新，每一章都有所改动。在某些章节中，改动较小：例如，修正了第一版读者报告的大约五十处勘误。在其他章节中，改动更为显著。例如，所有 ML、Java 和 Prolog 的示例和练习都已重新测试，并根据需要进行了修改，以反映这些语言的当前版本：

- Standard ML of New Jersey, Version 110.70
- SWI-Prolog, Version 5.8.3
- Java, JDK 6.0 Compliant

特别是 Java 自 2003 年第一版以来有了显著增长。Java 的一些新增特性涉及过于高级的领域，不影响本书，但其他一些对初学者也很重要。第一版曾推测如何将参数多态添加到 Java；本版给出了以泛型形式将其添加到 Java 的示例。SWI-Prolog 系统的发展也很显著，现在更符合 ISO 标准。第一版避免介绍 Prolog 中的 cut 构造；本版以有限的方式介绍了它，并在多个示例和练习中使用它。

本书的网站位于 http://www.webber-labs.com/mpl.html。那里的材料包括每章的完整幻灯片、用于下载和安装免费语言系统的有用链接，以及文本和练习中所有较大的代码示例。还有关于联系作者报告缺陷和访问仅限教师的额外材料的说明。

## Acknowledgments

在本书持续开发期间，我的家人给予了非常大的支持，尤其是我的妻子 Kelly 和我的孩子 Fern 和 Fox。谢谢，亲爱的人们。

20 世纪 80 年代初，我参与了一个了不起的程序员团队：达特茅斯学院 Kiewit 计算中心的学生和工作人员。我欠达特茅斯学院学生编写系统软件这一独特传统的人情。我在 Kiewit 的导师是 Philip D. L. Koch，他是一组极其优美程序的作者，包括一个大型机操作系统和一个出色的 PL/I 编译器。那是我对编程语言兴趣的开始。

我感谢威斯康星大学—密尔沃基分校、西伊利诺伊大学和蒙茅斯学院的学生们，他们忍受了我出于好意的实验，并在多年间帮助我开发出本书所基于的课程。

我感谢我的出版商 Jim Leisy，与我合作第二版的制作编辑 Tom Sumner，编辑并排版第一版的 Stephanie Welch，以及在 Franklin, Beedle & Associates 给予支持的 Jaron Ayres。

许多人通过阅读并评论本书早期草稿提供了帮助：威斯康星大学—密尔沃基分校的 John Tang Boyland；唤醒森林大学的 Daniel Canas；坦普尔大学的 Frank Friedman；波士顿大学的 Assaf Khoury；加州州立大学长滩分校的 Shui Lam；休斯顿大学的 Ernst Leiss；Allegheny 学院的 Mike Morton 和 Robert Roos；Covenant 学院的 Randy Smith；以及威斯康星大学—密尔沃基分校的 K. Vaidavan。特别感谢 Randy Smith，他在 Covenant 学院的课堂上使用了早期草稿，并给了我许多有用的反馈。还要感谢所有报告第一版缺陷的人，尤其是 Gustavus Adolphus 学院的 Max Hailperin，他对第一版的评论非常有帮助。

当然，剩余的缺陷完全是我自己的责任。

![](img/59c71329d91531d37012d04b9ebf1704_22_0.png)

## Chapter 1 Programming Languages

### 1.1 Introduction

计算机程序是实用的魔法。编写程序就是构建一个复杂而优美的咒语；运行程序就是欣喜地发现魔法确实有效！即使程序没有完全按照你的意图运行，它也会做点什么，而这比大多数其他咒语要强。实用魔法的乐趣吸引了许多初学者投身计算机编程，并继续回报有经验的程序员。至少作者在 30 年的编程实践后，并未觉得这种乐趣有所减弱。

本书关于编程语言。它对三种语言：ML、Java 和 Prolog¹ 进行了教程式介绍。这些语言彼此非常不同。了解它们中的一点，能让你从三个广泛分离的

1. 最古老语言的公开定义通常将其名称全大写：FORTRAN、COBOL 和 BASIC。较新的定义，即使是旧语言的方言，通常也使用混合大小写：Fortran。本书遵循的惯例是，对作为单词发音的名称（如 Java 和 Prolog）使用混合大小写，仅对作为字母序列发音的名称（如 ML，发音为 "em el"）使用全大写。

分离的点，从中三角测量编程语言的原理。这三种语言在各种平台上都有优秀的免费实现，因此你可以享受摆弄它们的乐趣。教程章节与哲学章节交替出现，后章更抽象地讨论编程语言的重要概念。尽管这些章节比较抽象，但并不特别数学化。编程语言当然拥有有趣而优雅的数学，但不必朝那个方向深入，也有很多关于编程语言值得欣赏的地方，因为并非所有读者都能或愿意跟进。

在继续阅读之前，请注意：本书假设你已经很好地掌握至少一种编程语言——水平通常达到大学生两学期学习后的程度。你掌握哪种语言并不重要。但如果你以前从未编程过，这里不是开始学习编程的正确地方。

本章余下部分解释了是什么让编程语言成为如此有趣的主题：惊人的多样性、奇特的争议、引人入胜的演变，以及与计算机其他分支的众多联系。

### 1.2 The Amazing Variety

使编程语言如此迷人的因素之一是它们的多样性。以下是对四种非常不同的语言的快速浏览，包括本书的三种核心语言。

### Imperative Languages

以下是 C 语言的一个示例，C 是一种命令式语言。这是一个计算非负整数阶乘的函数。

```
int fact(int n) {
    int sofar = 1;
    while (n > 0) sofar *= n--;
    return sofar;
}
```

这个示例展示了命令式语言的两个特征：赋值和迭代。C 语句 `sofar *= n--;` 是对变量 `sofar` 的赋值。该变量有一个当前值，每次赋值时都会改变。该语句还会影响 `n`，将其当前值减一。`while` 循环反复执行该语句。最终，`n` 的当前值应该-



变为零，循环将停止。由于变量的值随时间而变化，程序语句的执行顺序至关重要。

对大多数 C 程序员来说，这些想法如此基础，以至于不加审视。当然，执行顺序至关重要；当然，变量有当前值，可以通过赋值来更改。但是，有许多语言没有这些概念；没有赋值语句，没有迭代，也没有变量可变的“当前值”这一概念。

### 函数式语言

下面是用 ML 语言实现的同一个函数：

```
fun fact x =
  if x <= 0 then 1 else x * fact(x - 1);
```

这展示了函数式程序的两个显著特征：递归和单值变量。对 ML 程序员来说，递归就像对 C 程序员来说的迭代一样自然。

下面是另一种函数式语言 Lisp 中的同一个函数：

```
(defun fact (x)
  (if (<= x 0) 1 (* x (fact (- x 1)))))
```

如你所见，Lisp 具有独特的语法。这种语法差异是表面的。深入来看，Lisp 的 fact 函数和 ML 的 fact 函数彼此之间的联系，远比它们与 C 的 fact 函数的联系更紧密：它们都采用函数式风格编写，没有赋值或迭代。

与 C 版本相比，这些示例看起来很优雅，但这种比较并不完全公平。阶乘函数正是函数式语言最擅长处理的那类事物。还有其他类型的操作（例如，矩阵乘法）能更好地展示命令式语言的优势。

### 逻辑编程语言

如果阶乘函数对 ML 来说最自然，那么对 Prolog 来说也许最不自然。尽管如此，下面是 Prolog 中的实现：

```
fact(X,1) :-
  X =:= 1.
  !
fact(X,Fact) :-
  X > 1,
  NewX is X - 1,
  fact(NewX,NF),
  Fact is X * NF.
```

前三行给出了一条规则，允许 Prolog 系统得出结论：当 X 等于 1 时，X 的阶乘为 1。剩下的五行给出了一种更通用的方法，得出结论：X 的阶乘是某个值 Fact。它们说，“要证明 X 的阶乘是 Fact，你必须做以下事情：证明 X 大于 1，证明 NewX 比 X 小 1，证明 NewX 的阶乘是 NF，并证明 Fact 是 X 乘以 NF。” 用关于逻辑推理的规则来表达程序，是逻辑编程的显著特征。它不太适合计算数学函数，但在某些问题领域中它确实大放异彩，你将从第 19 章开始看到。

### 面向对象语言

在 Java 中，阶乘函数看起来几乎与 C 中的一样。但 Java 是一种面向对象语言，这意味着除了是命令式语言之外，它还使使用对象来解决编程问题变得更加容易。对象是一小捆数据，知道如何对自身执行操作。例如，这是一个 Java 定义，用于定义持有整数值并知道如何报告该值及其阶乘的对象：

```
public class MyInt {
    private int value;
    public MyInt(int value) {
        this.value = value;
    }
    public int getValue() {
        return value;
    }
    public MyInt getFact() {
        return new MyInt(fact(value));
    }
    private int fact(int n) {
        int sofar = 1;
        while (n > 1) sofar *= n--;
        return sofar;
    }
}
```

与其他示例相比，这个面向对象示例看起来有些冗长，但同样，这种比较并不完全公平。面向对象风格有助于保持大型程序的组织性；它在非常小的示例中并不占优势。

你现在已经见过四种语言家族的示例：命令式语言（如 C）、函数式语言（如 ML）、逻辑编程语言（如 Prolog）和面向对象语言（如 Java）。稍加努力，你可以将任何语言归入这四类中的一种。但这四类并未明确定义，对语言进行分类的最佳方式也不总是清晰。有很多语言跨越了这些边界。事实上，语言有很多种分类，而不仅仅是这四种。语言曾被分类为应用式、并发式、约束式、声明式、定义式、过程式、脚本式、单赋值式等等。一些现代语言设计有意尝试结合一个或多个家族的特性。这种多范式语言包括 JavaScript、OCaml、Python 和 Ruby。

有些编程语言如此独特，将它们归入某个语言家族毫无意义。以 Forth 为例。下面是 Forth 中的一个阶乘函数：

```
: FACTORIAL
1 SWAP BEGIN ?DUP WHILE TUCK * SWAP 1- REPEAT ;
```

Forth 是一种面向栈的语言，类似于面向页面的图形语言 PostScript。Forth 单词 SWAP 交换栈顶的两个元素。Forth 可以被称为命令式语言，但它与大多数其他命令式语言几乎没有共同之处。考虑 APL。下面是一个计算 X 阶乘的 APL 表达式：

```
× / ⍳ X
```

APL 因使用包含许多普通键盘上没有的符号的大字符集而闻名。上述表达式通过将 X 扩展为 1 到 X 的数字向量，然后将它们全部相乘来工作。（在实际中，你不会在 APL 那样写这个表达式，因为你可以直接写 ! X 来表示 X 的阶乘。）APL 可以被称为函数式语言，但它与大多数其他函数式语言几乎没有共同之处。

### 1.3 奇怪的争议

有些研究领域似乎天生就具有争议性。进化、大爆炸、人类性——任何经常出现在《纽约时报》科学版上的主题都必然会引发争论。但是编程语言呢？我们的研究领域很少进入大众媒体，相对较少的人了解或关心它。尽管如此，奇怪的是，编程语言的研究充满了激烈的辩论。

首先，每种语言都有其拥护者，热切地为他们最喜欢的语言的优点辩护，反对所有其他语言。一些 ML 拥护者与 Haskell 拥护者剑拔弩张。Forth 拥护者会感到遗憾，但并不惊讶地发现，他们又拿起了一本忽略他们最喜欢语言的书。一些 Prolog 拥护者无法理解为什么逻辑编程没有被普遍采用。一些 Fortran 拥护者确信，他们的语言不仅是第一种，也是最重要的高级语言。

在特定语言的拥护者中，还存在另一种激烈的辩论。编程语言的标准通常由国际委员会制定。利益相关者是谁？谁有资格参与此类决策？语言的下一个官方版本中将包含什么，又将不包含什么？语言标准的发展可能异常缓慢、复杂且充满争吵。

对我们更感兴趣的是关于基本定义的频繁分歧。我们已经使用过至少一个备受争议的术语：面向对象。一种语言必须具备哪些属性才能被认为是面向对象的？本书回避了这个问题，只对面向对象语言给出了非正式的描述。它通常避免对这类术语给出严格定义，原因有二。首先，假装存在一个定义是不完全诚实的，因为实际上存在许多相互竞争且相互冲突的定义。其次，严格定义没有用处；“面向对象”的严格定义唯一的用途就是煽动党派辩论（我的语言是面向对象的，而你的语言不是！）。就本书而言，非正式描述更有用。有些语言比其他语言更面向对象；这类事情留给读者判断。²

2. 在数学界，一种激烈而晦涩的争论有时被称为“青蛙-老鼠之战”。阿尔伯特·爱因斯坦曾著名地将一场关于数学基础的激烈辩论（涉及数学家 David Hilbert 和 L. E. J. Brouwer）称为“Frosch-Maus-Krieg”（即青蛙-老鼠之战）。这个术语来自一个古老且广为流传的寓言；它出现在《伊利亚特》的希腊化时期戏仿作品 Batrachomyomachia 中（同样是青蛙-老鼠之战）。围绕编程语言的奇怪争议往往具有青蛙-老鼠之战的特质。

### 1.4 有趣的演变

人们不断发明新语言。嗯，也许并非完全是新的——语言设计师在之前语言的思想基础上构建。但是，新语言的设计师可以自由发挥，因为不存在与现有代码兼容性的问题。有些新语言被广泛使用，而另一些则默默无闻。无论是否被使用，新语言都可以提供构成下一代语言基础的思想。

大部分语言发明是缓慢且渐进的。几乎所有语言，即使是相对较新的语言，也会发展出多种方言。这门历史悠久的语言



如前所述，提到了 Fortran；事实上，并不存在所谓的 Fortran。只有 IBM 上最初的 Fortran 设计和实现，可追溯至 20 世纪 50 年代中期。存在一系列标准：Fortran II、Fortran III、Fortran IV、Fortran 66、Fortran 77、Fortran 90、Fortran 95、Fortran 2003，或许还有 Fortran 2008。新标准缓慢取代旧标准，甚至可能永远不会取代；许多 Fortran 程序员仍在使用 Fortran 77。对于每种方言，不同平台可能有不同的实现，各自以不同方式解释该方言的标准。此外，还有许多特殊用途的方言。例如，有十几种或更多 Fortran 方言添加了用于并行编程的构造。

3. 标准委员会通常会乐观地命名标准。Fortran 90 标准曾被修订为 Fortran 82、8x 和 88，之后才作为 Fortran 90 发布（是在 1991 年！）。目前预计 Fortran 2008 标准将于 2010 年发布。

无论是突然还是逐渐地，编程语言都在变化。与自然语言相比，它们变化得很快。如果你继续编程，几乎肯定需要反复学习新方言和新语言。永远只有一种最喜欢的编程语言会更容易，就像穿旧衣服一样舒适。由于这不可行，至少我们可以欣赏编程语言故事的展开。

### 1.5 众多连接

本书讨论的是语言，而非如何编写优美的程序。然而，它常常需要涉及编程风格问题，因为语言在此问题上从不中立。每种语言都偏爱某种编程风格——一种特定的算法问题求解方法。编程语言与编程实践之间的联系会影响两者。

从一个方向来看，语言引导程序员采用特定的编程风格。面向对象语言（如 Java）引导程序员采用使用对象的风格；函数式语言（如 ML）引导程序员采用使用许多小函数的风格；逻辑语言（如 Prolog）引导程序员采用将问题表述为在逻辑定义的解空间中搜索的风格。为你所使用的语言编写不自然的风格总是可能的，但很少是个好主意。你可以在 ML 中编写带有循环和赋值的命令式程序（虽然本书不会教你怎么做！）。你可以编写不创建任何对象、只是将大量普通命令式代码打包到单个大类定义中的 Java 程序。在 Java 或任何支持递归的语言中，你可以编写避免迭代和赋值的函数式程序。这不自然，也通常不明智，但可以做到。这些是例外证明规则的例子。当你以对语言不自然的风格编码，当你与范式对抗时，你可以感觉到语言在与你作对。

从另一个方向来看，编程实践常常引导程序员产生新的编程语言理念。例如，递归和条件表达式被引入 Lisp，因为 Lisp 的设计师 John McCarthy 发现他在开发的人工智能应用中需要它们。类和对象被引入 Simula，因为 Simula 的设计师 Kristen Nygaard 和 Ole-Johan Dahl 在实现大型模拟时需要它们。第 24 章有更多这类编程语言历史故事。

编程语言不仅与编程实践相关，还与计算机科学的许多其他分支相关。语言演进既推动又受硬件演进推动。形式语言和自动机理论——计算机科学中更具数学性的部分之一——在编程语言的定义和实现中有许多应用。操作系统与语言系统紧密交互。每个应用领域——人工智能、网络、数据库管理、商业应用、数值处理等等——都为编程语言设计问题贡献了自己的观点。

### 1.6 关于应用程序编程接口的一句话

当今的商业编程语言都由大量预定义代码的标准化库支持。这样的库称为 API（应用程序编程接口）。API 可能包括实现基本数据结构（栈、队列、哈希表等）、二维和三维图形、图形用户界面、网络和文件输入/输出、加密和安全以及许多其他服务的代码。了解 API 包含什么以及如何使用它，可能是一名在职程序员专业知识的重要部分。语言的印刷规格说明书在书架上占用的空间通常远少于其 API 文档。

我们在此提及 API 是为了将其搁置一旁。它们非常重要，但不是本书的主题。本书的教程章节介绍了基本的 ML、Java 和 Prolog 编程——足以让你解决简单的练习。但要开发大规模应用程序，你还需要了解 API。本书不涵盖此内容。

### 1.7 结论

本章解释了作者热爱编程语言的一些原因。许多人会跳过此类书籍的入门章节，期望它会笼统而枯燥——充满关于他们尚不了解细节的主题的泛泛之谈。本章也不例外，但至少它简短这一优点。

本章还介绍了本书的组织结构：教程章节与理论章节相结合。本书除第一篇和最后一篇外，所有章节末尾都有练习。许多章节都有建议进一步阅读的章节。本章没有。下一章是第一篇理论章节。它讨论编程语言语法的定义。（教程章节从第 5 章的 ML 开始。）

![](img/59c71329d91531d37012d04b9ebf1704_31_0.png)

## 第 2 章 定义程序语法

### 2.1 简介

关于编程语言的最简单问题通常是形式问题。表达式、语句或函数定义长什么样？注释如何界定？分号放在哪里？这类问题属于编程语言语法问题。

> 编程语言的语法是语言定义中描述程序外观（即其形式和结构）的部分。

更困难的问题通常是行为问题。给定的表达式、语句或函数做什么？它如何工作？运行时可能出什么问题？这类问题属于编程语言语义问题。

> 编程语言的语义是语言定义中描述程序做什么（即其行为和含义）的部分。

本章介绍用于定义编程语言语法的形式语法。（定义编程语言语义的一种形式技术将在第 23 章介绍。）本章结束时，你应该能够理解这些语法，并为自己编写简单的语法。

### 2.2 英语语法示例

让我们从一个熟悉语言（英语）的语法示例开始。冠词可以是单词 a 或 the。我们使用符号 <A> 表示冠词，并按如下方式表达定义：

```
<A> ::= a | the
```

名词可以是单词 dog、cat 或 rat：

```
<N> ::= dog | cat | rat
```

名词短语是一个冠词后跟一个名词：

```
<NP> ::= <A> <N>
```

动词可以是单词 loves、hates 或 eats：

```
<V> ::= loves | hates | eats
```

句子是一个名词短语，后跟一个动词，再后跟另一个名词短语：

```
<S> ::= <NP> <V> <NP>
```

将它们全部组合起来，你就得到了一个定义无标点英语小子集的语法：

```
<S> ::= <NP> <V> <NP>
<NP> ::= <A> <N>
<V> ::= loves | hates | eats
<N> ::= dog | cat | rat
<A> ::= a | the
```

这样的语法如何定义一种语言？将语法视为一组说明如何构建树的规则。将 <S> 放在树的根上，语法告诉如何在树中的任何点（节点）添加子节点。这样的树称为分析树。按照惯例，分析树向下生长绘制，根在顶部，如下所示：



![](img/59c71329d91531d37012d04b9ebf1704_33_0.png)

解析树中每个节点的子节点必须遵循语法专门允许的形式。例如，一个 <NP> 节点必须有子节点 <A> 和 <N>，因为语法中只有一条针对 <NP> 的规则，即 <NP> ::= <A> <N>。检查上面的树；你会发现，每个拥有一个或多个子节点的节点都遵循语法的一条规则。

从左到右读取树的边缘，你会得到语法定义的语言中的一个句子。对于上面的解析树，它是句子“the dog loves the cat”。下面是一个遵循相同语法的不同解析树。句子“a cat eats the rat”也属于该语言。

![](img/59c71329d91531d37012d04b9ebf1704_33_1.png)

语法定义的语言是由语法生成的解析树边缘所能形成的所有字符串的集合。

### 2.3 编程语言的语法示例

下面是一个带有三个变量的简单表达式语言的语法示例。

```
<exp> ::= <exp> + <exp> | <exp> * <exp> | ( <exp> ) | a | b | c
```

该语法规定，表达式可以是两个表达式的和、两个表达式的积、用括号括起来的表达式，或者是变量 a、b 或 c 中的一个。因此，我们的语言包括诸如下面这样的表达式：

```
a
a + b
a + b * c
( a + b ) * c
```

下面是该最后一个表达式 (( a + b ) * c) 的解析树：

![](img/59c71329d91531d37012d04b9ebf1704_34_0.png)

与我们的第一个语法不同，这个语法定义了一种无限语言；表达式可以任意长。这是一个递归语法——解析树中一个 <exp> 节点可以作为另一个 <exp> 节点的后代出现。

为给定字符串（相对于给定语法）找到解析树称为对该字符串进行解析。语言系统必须解析它们运行的每个程序。有许多用于高效解析的有趣算法，但我们在这里不会深入探讨。（在第 17 章中，你将有机会使用执行解析的程序。）有时，语法允许同一字符串有几种不同的解析树。在第 3 章中，我们将看到为什么这是一个问题以及如何处理它。目前，我们的目标仅仅是定义语言。只要语法为给定的标记字符串生成至少一棵解析树，该字符串就属于该语言。

### 2.4 语法的定义：巴克斯-瑙尔范式

现在你已经看到了两个具体示例，让我们回过头来定义语法的所有部分。语法有四个重要部分：标记集、非终结符集、产生式集和一个称为起始符号的特定非终结符号。以下是我们英语语法中的四个部分：

![](img/59c71329d91531d37012d04b9ebf1704_35_0.png)

标记是语法的最小单位。它们是我们选择不将其视为由更小部分组成的字符串和符号。在我们的示例中，我们选择将单词 cat 视为一个标记，就像在编程语言中，人们选择将关键字（如 if）、名称（如 fred）和运算符（如 :=）视为单个标记一样。

非终结符号是用尖括号括起来的字符串，例如 <NP>。语法的非终结符号通常对应不同种类的语言构造。英语有句子和名词短语等构造；编程语言有语句和表达式等构造。语法将一个非终结符号指定为解析树的根：起始符号。

产生式由左部、分隔符 ::= 和右部组成。产生式的左部是一个单一的非终结符号；右部是一个或多个项目的序列，每个项目可以是标记或非终结符号。产生式给出了构建解析树的一种可能方式；它允许左部的非终结符号在解析树中按顺序将右部的符号作为其子节点。

左部具有相同非终结符号的产生式可以写成缩写形式：左部、分隔符 ::=，以及用特殊符号 | 分隔的右部。这种缩写形式仅出于方便而使用 | 分隔右部。它与完整形式等价，在完整形式中，每个产生式都单独写出。例如，下面是简单表达式语言的语法：

```
<exp> ::= <exp> + <exp> | <exp> * <exp> | ( <exp> )
| a | b | c
```

下面是不使用 | 符号的另一种写法：

```
<exp> ::= <exp> + <exp>
<exp> ::= <exp> * <exp>
<exp> ::= ( <exp> )
<exp> ::= a
<exp> ::= b
<exp> ::= c
```

关于语法的最后一个细节：特殊非终结符号 <empty> 有时用于语法需要生成空字符串（即不含任何标记的字符串）的情况。例如，带有可选 else 部分的 if-then 语句可以这样定义：

```
<if-stmt> ::= if <exp> then <stmt> <else-part>
<else-part> ::= else <stmt> | <empty>
```

这种编写语法的形式由 John Backus 和 Peter Naur 于 1960 年左右开发。他们关于 Algol 语言（Algol 60）开发的报告使用这种语法来描述语法。他们用于语法的记法现在称为巴克斯-瑙尔范式（BNF）。迄今为止的语法示例都使用了 BNF，并且在整本书中将继续使用。

### 2.5 编写语法

编写语法有点像编写程序；它使用一些相同的思维肌肉。程序是一个有限的、结构化的、机械的事物，它指定了潜在无限的运行时行为集合。要编写程序，你必须能够想象你正在编写的代码在执行时会如何展开。同样，语法是一个有限的、结构化的、机械的事物，它指定了一种潜在无限的语言。要编写语法，你必须能够想象你正在编写的产生式在构建解析树时会如何展开。BNF 语法足够简单，但为编程语言构造编写 BNF 定义需要练习。别担心——学习编写语法不像学习编程那么困难！

编写语法最重要的建议是：分而治之。

在编写语法时，如同编程一样，将问题分解为更简单的子问题非常重要。让我们以 Java 为例：定义局部变量的 Java 语句。以下是三条这样的语句：

```
float a;
boolean a,b,c;
int a=1, b, c=1+2;
```

这些语句由一个类型名组成，后跟一个或多个正在声明的变量名列表。变量名之间用逗号分隔。语句以分号结尾。每个变量名后面可以跟一个等号和一个表达式；这种语法用于指定用于初始化变量的值。

我们的目标是创建一个 BNF 语法来定义这些 Java 语句的语言。我们将使用 <var-dec> 作为起始符号。我们的第一步是将问题分解为更小的部分。主要组件是类型名、变量列表和最后的分号。类型名和变量列表需要进一步阐述，因此我们将为它们使用非终结符号。这给出了一个产生式：

```
<var-dec> ::= <type-name> <declarator-list> ;
```

对于类型名，我们可以只列出 Java 的原始类型。（对于完整的 Java 语法，你还需要在这里允许类名、接口名和数组类型，但我们将跳过那部分。）

```
<type-name> ::= boolean | byte | short | int
| long | char | float | double
```

现在我们剩下定义声明符列表的问题。这仍然相当复杂，因此我们将再次分解问题。声明符列表是一个或多个声明符的列表，用逗号分隔。我们可以这样写：

```
<declarator-list> ::= <declarator>
| <declarator> , <declarator-list>
```

这个递归规则表示，声明符列表要么是一个单一的声明符，要么是一个声明符，后跟一个逗号，后跟一个（更小的）声明符列表。请注意，这始终至少给出一个声明符，并在声明符之间提供逗号。

这留给我们定义声明符这个更小的问题。它是一个变量名，后面可选地跟一个等号和一个表达式。我们可以这样写：

```
<declarator> ::= <variable-name> | <variable-name> = <expr>
```

对于完整的 Java 语法，你需要允许变量名后跟一对方括号，作为声明数组的一种方式，并且你需要允许数组



initializers on the right-hand side of the equal sign. In addition, of course, we still need parts of the grammar here to define legal variable names and legal expressions, but we will end this example here.

One more important piece of advice about writing a grammar: test it as you would test a program. In our Java example, we started with a list of statements in the language. We could now test the grammar to make sure these statements could be parsed and to make sure illegal examples could not be parsed. Don't forget this step when you are doing the grammar-writing exercises at the end of the chapter.

### 2.6 词法结构和短语结构

The grammars seen so far have defined a language in terms of tokens, like names, keywords, and operators. Nevertheless, a program is usually stored not as a sequence of such tokens, but as a simple text file. A text file is just one long sequence of characters—letters, numbers, spaces, tabs, end-of-line markers, and so on. How should such a sequence of characters be divided into tokens?

A grammar whose tokens are not individual characters, but meaningful chunks like names, keywords, and operators, is incomplete. It defines the *phrase structure* of the language by showing how to construct parse trees with tokens at the leaves, but it does not define the *lexical structure* of the language by showing how to divide the program text into these tokens.

It is possible to combine the two parts by writing a single grammar whose tokens are individual characters. This is almost never done, because such grammars are horribly ugly and hard to read. For example, most modern programming languages allow white space—spaces, tabs, end-of-line markers, and so on—between tokens. A definition of such a language, going all the way down to the level of individual characters, would have to mention this white space in virtually every production. Our definition for the `if-then` statement would end up looking like this:

```
<if-stmt> ::= if <white-space> <expr> <white-space>
           then <white-space>
           <stmt> <white-space> <else-part>
<else-part> ::= else <white-space> <stmt> | <empty>
```

To make matters worse, white space is required between some tokens (most languages treat `then p` differently from `thenp`, but not between others (most languages treat `a+b` the same as `a + b`). Don't forget comments too; in most modern languages, comments can occur in the middle of a line, like white space. A grammar could specify this character-by-character level of detail, but it would be very tedious to read and to write.

Most modern language definitions specify the lexical structure and the phrase structure separately. Sometimes the lexical structure is defined informally, since it is usually much simpler than the phrase structure, but more often the lexical structure and the phrase structure are specified by two separate grammars. A token-level grammar (specifying the phrase structure) defines a program as a sequence of tokens. A character-level grammar (specifying the lexical structure) defines a text file as a sequence of program elements like tokens and white space. A character-level grammar might look like this:

```
<program-file> ::= <end-of-file> | <element> <program-file>
<element> ::= <token> | <one-white-space> | <comment>
<one-white-space> ::= <space> | <tab> | <end-of-line>
<token> ::= <name> | <operator> | <constant> | ...
```

(This is an incomplete example, of course. You would go on to define all of these non-terminal symbols, down to the character level.) As you can see, there are no phrase-level language constructs, no expressions or statements; the grammar just specifies how a file is to be divided into a sequence of tokens and other elements.

These two separate parts of the syntax definition are usually reflected in the implementation of language systems. A component called the scanner (or lexer) reads an input file and converts it to a stream of tokens, discarding the white space and comments. Then another component called the parser reads the stream of tokens and forms the parse tree.

We can distill a piece of wisdom from the history of programming-language design and implementation: separating lexical structure from phrase structure is a good idea. It makes language definitions easier to write, it makes language systems easier to implement, and it even makes languages easier for people to read. Some early languages had features that made the separation of lexical structure from phrase structure very difficult. For example, some early languages, including dialects of Fortran and Algol, allow spaces anywhere—even in the middle of a keyword. Some languages, including dialects of Fortran and PL/1, allow variable names to be the same as keywords. These features make compiling these languages considerably trickier, since scanning and parsing cannot be cleanly separated.

Regarding older languages, one historical aspect of lexical structure should be mentioned. The end-of-line markers in a program file are usually treated as white space in modern languages. They have no more significance than a space or a tab. They could be replaced with spaces, making the file one very long line, without causing any problems other than the headache someone would get from trying to read it.

Since the end-of-line markers have no special significance, it follows that the column numbers have no special significance either. The fact that a character occurs in the sixth column rather than the seventh makes no difference in most modern languages. In some older languages, column positions are very significant. Languages that were popular when punched cards were still widely used often have a fixed-format lexical structure. This means that some columns in each line have special significance. In earlier dialects of Fortran, for example, there was one statement per card (we would now say "one statement per line"), and the first few columns were reserved for the statement label. Cobol also used a fixed-format lexical structure, as did Basic. The first languages that abandoned this column-oriented approach were advertised as being free-format. Today, since most modern languages are free-format (including the modern dialects of Fortran, Cobol, and Basic), few people bother to make this distinction.

Although one can theoretically write a whole program as a single line of text in a free-format language like Java, it is never a good idea. In Java, as in most other languages, good style requires that lines be divided and indented in a way that corresponds to the structure of the program. Also although such languages are free-format in principle, they are not so in practice. In a few modern language designs, this kind of meaningful indentation is now a formal part of the language definition. A popular recent example is the Python programming language.

### 2.7 其他语法形式

There are many different ways of writing a grammar. They all capture the same basic ideas, but with different notational conventions. This section describes several different notations for grammars.

### BNF

BNF (Backus-Naur Form) has many minor variations. Some people use = or → instead of ::=. Some people use a distinct typeface for terminal symbols, as we have done in our examples. Some people leave out the angle brackets, relying on the typeface to show the difference between tokens and non-terminal symbols. Some people use single quotation marks around tokens. This is an especially good idea when the token is the same as one of the BNF special characters <, >, |, or ::=. (These special characters are called metasymbols of the grammar; they are part of the language of the definition, not part of the language being defined.)

### EBNF

A few more metasymbols can be added to BNF to help with common patterns of language definition. For example, `[`, `]`, `{`, `}`, `(` and `)` might be added:

- `[ something ]` in the right-hand side of a production means that the `something` inside is optional.
- `{ something }` in the right-hand side of a production means that the `something` inside can be repeated any number of times (zero or more).
- Parentheses are used to group things on the right-hand side so that `|`, `[`, `]` and `{` and `}` can be used in the same production unambiguously.

With these new metasymbols, some common patterns can be defined more simply than with plain BNF. For example, an `if-then` statement with an optional `else` part might be defined like this:

```
<if-stmt> ::= if <expr> then <stmt> [else <stmt>]
```

Remember that the square brackets are not part of the language being defined; they are metasymbols that make the `else` part optional. A list of zero or more statements, each ending with a semicolon, might have a definition like this:

```
<stmt-list> ::= { <stmt> ; }
```

Again, the curly brackets are not part of the language being defined; they are metasymbols that allow the `<stmt> ;` part to repeat zero or more times. A list of zero or more things, each of which can be either a statement or a declaration and each ending with a semicolon, might have a definition like this:

```
<thing-list> ::= { ( <stmt> | <declaration> ) ; }
```

The parentheses are metasymbols; they make it clear that the `;` token is not part of the choice permitted by the `|` metasymbol.

Plain BNF can define all these patterns easily enough, but extra metasymbols like those above can make the grammar easier to read. Much like the `|` metasymbol from plain BNF, the new metasymbols allow you to express a collection of productions succinctly. They also add a new wrinkle, however: they add cases where it is commonly necessary to distinguish between metasymbols and tokens. For example, consider this production:

```
<mystery1> ::= a [1]
```

Are the square brackets part of a single token (so the language defined contains the single string `a [1]`), or are they metasymbols (so the language defined contains the two strings `a` and `a1`)? This question can be resolved by specifying that when-



只要元符号被用作标记，就必须用单引号括起来。（当然，这也使得单引号本身成为元符号。）因此，在前一个示例中，我们知道那两个方括号被用作元符号，因为它们没有加引号；如果我们想定义仅包含字符串 a [1] 的语言，就必须这样写：

```
<mystery2> ::= 'a [1] '
```

以这种方式扩展 BNF 的任何语法都称为 EBNF（扩展 BNF）。已使用过许多变体。以下是 Java 定义中的一段摘录。尽管记法看起来完全不同，你仍然可以看到 EBNF 的思想。特别是下标 opt，其作用类似于我们的方括号，表示语法的可选部分。

```
WhileStatement:
    while ( Expression ) Statement
DoStatement:
    do Statement while ( Expression ) ;
BasicForStatement:
    for ( ForInitopt ; Expressionopt ; ForUpdateopt ) Statement
```

### 语法图

表达语法的另一种方式是图形化，使用语法图。语法图使用有向图来显示每个非终结符号的产生式。图中任何路径都给出了向分析树添加子节点的合法方式。

对于简单的 BNF 风格产生式，相应的语法图只是一串方框（用于非终结符号）和椭圆（用于终结符号）。例如，像这样的产生式：

```
<if-stmt> ::= if <expr> then <stmt> else <stmt>
```

将被表示为如下的语法图：

![](img/59c71329d91531d37012d04b9ebf1704_42_0.png)

对于指定可选部分的 EBNF 产生式，语法图显示一条绕过该部分的路径。例如，else 部分可以设为可选，如下所示：

![](img/59c71329d91531d37012d04b9ebf1704_43_0.png)

当一个非终结符号有多个产生式时，语法图使用分支。例如，考虑前面的表达式示例语法：

```
<expr> ::= <expr> + <expr> | <expr> * <expr> | ( <expr> )
| a | b | c
```

这六个产生式可以在如下的语法图中捕获：

![](img/59c71329d91531d37012d04b9ebf1704_43_1.png)

你可以看出为什么语法图有时被称为铁路图。语法图也可以有循环。这些有点像 EBNF 的花括号，因为循环在图中的路径上可以重复零次或多次。例如，这个 EBNF 产生式指定由加号分隔的一个或多个加数：

```
<exp> ::= <addend> { + <addend> }
```

这个语法图指定相同的内容：

![](img/59c71329d91531d37012d04b9ebf1704_43_2.png)

在日常使用中，语法图易于阅读。它们常用于编程语言的基础性、教程式描述中。语法图的一个缺点是，它们使得很难准确说明生成的分析树长什么样。（我们将在第 3 章中看到，确切知道分析树长什么样为什么很重要。）语法图的另一个缺点是，很难使其可机读。有一些软件工具可以自动生成语言系统中解析语言的部分代码。此类工具需要机器可读的语法作为输入，而不是语法图。

### 正式的、无上下文文法

理论计算机科学的一个分支叫做 _形式语言_，它研究形式文法。关于形式语言的书籍和大学课程使用的记法与迄今所示略有不同，如下所示：

```
S → aSb | X
X → cX | ε
```

在形式语言中，我们一直看到的这种文法被称为 _无上下文文法_。它们被称为“无上下文”，是因为分析树中节点的子节点仅取决于该节点的非终结符号，而不取决于树中相邻节点的上下文。其他类型的文法包括 _正规文法_，其表达能力较弱，以及 _上下文相关文法_，其表达能力更强。¹

1. 通常，正规文法的表达能力正好适合定义编程语言的词法结构，而无上下文文法的表达能力正好适合定义短语结构。

### 2.8 结论

用于编程语言语法的记法有许多变体，但它们大多只是表面功夫。其底层思想是相同的。文法用于定义编程语言的语法，既包括词法结构层面——将程序文本划分为有意义的标记——也包括短语结构层面——将标记组织成分析树，以显示程序的有意义结构（其表达式、语句、声明等）是如何组织的。

理论与实践之间在这里存在着强大的联系。词法结构与短语结构之间的划分在语言系统的实现中得到了体现。事实上，如果文法处于恰当的形式，它们可以被输入到解析器生成器中，后者会自动生成语言系统中扫描和解析语言的那些部分。当你编写文法时，你有几类潜在的受众：新手用户，他们只想了解合法程序长什么样；高级用户和语言系统实现者，他们需要一个精确、详细的定义来依据工作；以及自动工具，它们会从你的文法中自动推导出其他程序。

或许更重要的是，文法对语言设计有积极的影响。当你将 BNF 之前的语言（如早期的 Fortran）与 BNF 之后的语言进行对比时，就能看到这种影响。一种具有简单、可读、简洁文法的语言具有简单、易记的短语结构。这使得语言更容易学习和使用。

## 练习

练习 1 为下面的每种语言给出一个 BNF 文法。例如，“由零个或多个串联的字符串 ab 组成的所有字符串集合”的一个正确答案将是这个文法：

```
<S> ::= ab <S> | <empty>
```

通常有许多正确答案。

- a. 由零个或多个 a 组成的所有字符串集合。
- b. 由一个大写字母后跟零个或多个额外字符组成的所有字符串集合，每个额外字符要么是大写字母，要么是 0 到 9 的数字之一。
- c. 由一个或多个 a 组成的所有字符串集合。
- d. 由一个或多个数字组成的所有字符串集合。（每个数字是 0 到 9 的字符之一。）
- e. 由零个或多个 a 组成的所有字符串集合，每个 a 后面都有一个分号。
- f. 由关键字 begin 组成的所有字符串集合，后跟零个或多个语句，每个语句后都有一个分号，然后是关键字 end。对语句使用非终结符 <statement>，不要为其给出产生式。
- g. 由一个或多个 a 组成的所有字符串集合，每个 a 后面都有一个分号。
- h. 由关键字 begin 组成的所有字符串集合，后跟一个或多个语句，每个语句后都有一个分号，然后是关键字 end。对语句使用非终结符 <statement>，不要为其给出产生式。
- i. 由一个或多个 a 组成的所有字符串集合，每个 a 与下一个 a 之间有一个逗号。（第一个 a 之前和最后一个 a 之后不应有逗号。）
- j. 由一个开括号（符号 [）组成的所有字符串集合，后跟一个由逗号分隔的一个或多个数字的列表，然后是一个闭括号（符号 ]）。
- k. 由零个或多个 a 组成的所有字符串集合，每个 a 与下一个 a 之间有一个逗号。（第一个 a 之前和最后一个 a 之后不应有逗号。）
- l. 由一个开括号（符号 [）组成的所有字符串集合，后跟一个由逗号分隔的零个或多个数字的列表，然后是一个闭括号（符号 ]）。

练习 2 为练习 1 中的每种语言给出一个 EBNF 文法。尽可能使用 EBNF 扩展来简化文法。特别是，应尽可能从文法中消除显式递归。不要忘记在将任何 EBNF 元符号用作标记时，在其周围加上单引号。

练习 3 为练习 1 中的每种语言给出一个语法图。在语法图中使用分支和循环，使其尽可能清晰。

练习 4 考虑前面的简单表达式文法：

```
<exp> ::= <exp> + <exp> | <exp> * <exp> | ( <exp> )
| a | b | c
```

假设该语言的词法结构允许表达式中任何地方出现任意数量的空格。给出一个 BNF 文法，在字符级别上显式定义这一点，使用一个文法同时捕获短语结构和词法结构。例如，你的文法应能生成 (a+b) 和 ( a + b )。在文法中使用单引号括起来的空格 ' ' 来表示空格字符。

## 延伸阅读

关于形式语言的主题，作者（毫不脸红地）推荐这本优秀的入门读物：

Webber, Adam Brooks. 《形式语言：实用介绍》（Formal Language: A Practical Introduction）。Wilsonville, OR: Franklin, Beedle & Associates, 2008。





如果你对高效解析算法感兴趣，可以尝试任何关于编译器构造的书籍。这本书是如此经典，以至于它甚至有个绰号；因为封面上的插图，它被称为“龙书”。

阿尔弗雷德·V. 阿霍、拉维·塞西和杰弗里·D. 乌尔曼。《编译器：原理、技术与工具》。波士顿，马萨诸塞州：艾迪生-韦斯利，1985 年。

前面引用的 Java 语言定义出自

詹姆斯·高斯林、比尔·乔伊、盖伊·斯蒂尔和吉拉德·布拉查。《Java™ 语言规范，第三版》。波士顿，马萨诸塞州：艾迪生-韦斯利，2005 年。

曾有过偶尔（未成功）的尝试来标准化编程语言语法的形式。本文是一个有趣的历史示例：

尼克劳斯·维尔特。《关于语法定义记号不必要多样性我们能做什么？》。《ACM 通讯》，1977 年 11 月。

最近的一次尝试是 EBNF 的 ISO 标准：ISO/IEC 14977:1996，可从 ISO 在线购买。（该标准的最终文档无法在线免费获取，尽管你可以在各种网站上找到其草稿。）尽管存在此标准，大多数语言定义仍在使用临时 EBNF。

## 第 3 章 语法与语义的交汇

### 3.1 引言

上一章展示了如何使用语法来定义编程语言的语法。语法是构建语法树的一组规则；语法定义的语言是根据这些规则构建的语法树的边缘集合。然而，语法树不仅仅是边缘。请考虑以下三个语法：

```
G1: <subexp> ::= a | b | c | <subexp> - <subexp>
G2: <subexp> ::= <var> - <subexp> | <var>
    <var> ::= a | b | c
G3: <subexp> ::= <subexp> - <var> | <var>
    <var> ::= a | b | c
```

G1 最易读。你可以看出它生成的语言包含一个或多个 a、b 或 c，它们之间用减号分隔。G2 和 G3 稍难理解。但如果你仔细思考，会发现它们生成的语言完全相同。从这个意义上说，这三个语法是等价的。但是，尽管这三个语法生成的语法树边缘相同，但这些语法树的内部结构却截然不同。这确实是一个重要的区别。

例如，字符串 a - b - c 属于这三个语法生成的语言。但请比较 G2 为该字符串生成的语法树与 G3 生成的语法树：

![](img/59c71329d91531d37012d04b9ebf1704_49_0.png)

![](img/59c71329d91531d37012d04b9ebf1704_49_1.png)

两个不同的语法树似乎代表不同的计算。G2 的语法树在一个子树中计算 b-c，然后从 a 中减去该结果，就像在计算表达式 a-(b-c) 一样。G3 的语法树在一个子树中计算 a-b，然后从该结果中减去 c，就像在计算表达式 (a-b)-c 一样。当然，这两种不同的计算可能产生不同的结果：(1-2-3 = 4，但 1-(2-3) = 2。如果我们使用语法树的结构来确定执行哪种计算，那么这两个语法之间的区别就非常重要。（G1 也不同。它可以为这两种计算生成语法树！）

上一章忽略了语法树的内部结构，而专注于边缘上的标记字符串。从纯粹的语法角度来看，这完全足够。但现在我们开始考虑程序语义。如果我们无法说明 a - b - c 是表示 a-(b-c) 还是 (a-b)-c，那么我们的语言将毫无用处。语义必须是明确的。既然我们希望每个语法树的结构与其生成的字符串的语义相对应，那么我们的语法不仅要定义语言的语法，还必须生成与语言所需语义相对应的唯一语法树。

### 3.2 运算符

本章中的许多示例都将使用运算符，因此让我们先从一些运算符术语开始。

现代编程语言始终包含某种通用语法来调用预定义的、封装的操作——函数调用、过程调用、方法调用等等。几乎所有现代编程语言还包括针对加法、减法、乘法和除法等常用简单操作的特殊语法。运算一词既指用于指定这些操作的标记（如 + 和 *），也指操作本身。并非所有运算符都是预定义的；有些语言允许程序定义新的运算符。并非所有运算符都与单个标记关联；有些语言有多部分运算符。

运算符的输入称为其操作数。例如，在表达式 1+2 中，运算符是 +，操作数是 1 和 2。不同的运算符接受不同数量的操作数。一元运算符接受单个操作数；例如，ML 语言使用标记 ~ 作为一元求否运算符，因此表达式 ~a 的值是通过对操作数 a 求否计算得出的。二元运算符接受两个操作数；例如，许多语言使用标记 + 作为二元加法运算符，如表达式 a+b。偶尔你会看到三元运算符，它接受三个操作数；例如，Java 表达式 a?b:c 的值是 b 或 c，具体取决于 a 是真还是假。

在大多数现代编程语言中，二元运算符使用中缀表示法，这只是意味着它们写在两个操作数之间，如 a+b。但你有时会看到前置二元运算符，写在操作数之前，如表达式 + a b，以及后置二元运算符，写在操作数之后，如表达式 a b +。当然，一元运算符不能是中缀的；它们要么是前置的，如 ~a，要么是后置的，如 Java 表达式 a++（它递增 a）。

### 3.3 优先级

以下语法将作为更长示例的起点。它生成一种简单的表达式语言，使用三个变量、括号以及二元中缀运算符 + 和 *，分别表示加法和乘法。

```
G4: <exp> ::= <exp> + <exp>
             | <exp> * <exp>
             | ( <exp> )
             | a | b | c
```

从纯粹的语法角度来看，语法 G4 没问题，但其语法树存在几个问题。第一个问题是运算符优先级问题。

考虑表达式 a + (b * c)。这明确指定了一个特定的计算：a 加上 b 和 c 的乘积。语法 G4 为该表达式生成单个语法树，这与该计算完全对应：根节点是 + 运算符，左子树是 a，右子树是 b * c。但是表达式 a + b * c 呢？它是指定 a + (b * c) 还是 (a + b) * c？在大多数语言中，它指定 a + (b * c)，我们说乘法运算符的优先级高于加法运算符。

不幸的是，语法 G4 可以为 a + b * c 生成两个不同的语法树，一个对应 a + (b * c)，另一个对应 (a + b) * c。以下是 (a + b) * c 的语法树：

![](img/59c71329d91531d37012d04b9ebf1704_51_0.png)

假设我们希望 a + b * c 表示 a + (b * c)，就像大多数语言中那样，我们必须以某种方式修改 G4 以消除这个树。这个修改后的语法展示了如何做到这一点：

```
G5: <exp> ::= <exp> + <exp> | <mulexp>
    <mulexp> ::= <mulexp> * <mulexp>
             | ( <exp> )
             | a | b | c
```

新语法生成与之前相同的语言，但现在它强制语法树将 * 运算符置于 + 运算符之下，如下所示：

![](img/59c71329d91531d37012d04b9ebf1704_52_0.png)

G5 的语言只有两个优先级别：* 在较高级别，+ 在较低级别。一般来说，一种语言可能有许多不同优先级别的运算符。关于这些优先级别含义的粗略直觉是，高优先级运算符在低优先级运算符之前执行，就像加了括号一样。更详细的理解，如上例所示，与语法树相关：除非显式加括号，否则语法不允许低优先级运算符出现在高优先级运算符的子树中。

为了解决 G4 的优先级问题，我们必须向语法中添加第二个非终结符 <mulexp>。对于具有更多优先级别的语言，构造方法类似：我们需要为每个优先级别使用不同的非终结符。例如，如果我们想将 ** 添加到语言中作为指数运算符，其优先级高于 * 或 +，我们可以这样修改语法：

```
<exp> ::= <exp> + <exp> | <mulexp>
<mulexp> ::= <mulexp> * <mulexp> | <powexp>
<powexp> ::= <powexp> ** <powexp>
         | ( <exp> )
         | a | b | c
```

请注意，我们最终得到一串非终结符，从 <exp> ::= <mulexp> 到 <mulexp> ::= <powexp>。这条链中的非终结符按优先级排序，从最低（<exp>）到最高（<powexp>）。你可以将此方法推广到处理任意数量的优先级别。





不同的语言对如何将运算符组织成优先级别有不同的看法。C 语言有 15 个优先级别；Pascal 有五个；Smalltalk 对所有二元运算符只有一个优先级别。说 Smalltalk 只有一个优先级别，其实是一种狡猾的说法，意思是 Smalltalk 中根本没有优先级；因为没有任何二元运算符的优先级高于另一个，所以优先级无关紧要。Pascal 的五个优先级别容易记住，但 Pascal 表达式的语法树有时反直觉。例如，这个 Pascal 表达式展示了初学者常见的错误：

```
a <= 0 or 100 <= a
```

由于 `or` 运算符的优先级高于 `<=`，子表达式 `0 or 100` 会先被求值，从而导致错误。这个例子对人类读者来说直观清晰，但 Pascal 并不是以直观清晰的方式解析它。如果能使用像 Pascal 那样简单的一组优先级规则，来使表达式以直观清晰的方式被解析，那将很好。但不幸的是，要让计算机以符合人类直觉的方式运行，通常需要一套复杂的规则。C 使用 15 个优先级别的复杂优先级方案，能够合理地解析大多数表达式。但 C 有一个不同的问题：它的优先级规则如此复杂，以至于大多数 C 程序员无法全部记住。例如，很少有 C 程序员能准确告诉你这个完全由优先级决定的表达式表示什么计算：

```
a = b < c ? * p + b * c : 1 << d ()
```

当然，几乎所有语言都允许你添加不必要的括号来使表达式更易读。即使是相对简单的表达式，加上显式括号也会更易读。例如，比较 `a+b*c+d` 与 `a + (b*c) + d`；第一种形式可以读，但第二种形式读起来更省力。

## 3.4 结合性

语法 G5 仍然有一个问题。对于表达式 `a+b+c`，它生成两个不同的语法树：

![](img/59c71329d91531d37012d04b9ebf1704_54_0.png)

第一个语法树对应 a+(b+c)，第二个对应 (a+b)+c。当然，在这种情况下，两种不同的计算产生相同的结果。但一般来说，选择可能很重要；如前面所见，a-(b-c) 的结果与 (a-b)-c 不同。一种语言的语法必须为每个表达式只生成一个语法树。当一个表达式包含一系列未加括号且都处于同一优先级别的操作，例如 a+b+c，应该选择哪个语法树？在大多数语言中，表达式 a+b+c 指定 (a+b)+c，我们说 + 运算符是左结合的。同样，在大多数语言中，* 运算符也是左结合的，因此表达式 a*b*c 被理解为 (a*b)*c。

假设我们希望我们的语言也这样工作，那么语法 G5 需要修复，以消除两个运算符的右结合语法树。这个修改就能奏效：

```
G6: <exp> ::= <exp> + <mulexp> | <mulexp>
<mulexp> ::= <mulexp> * <rootexp> | <rootexp>
<rootexp> ::= ( <exp> ) |
| a | b | c
```

新的语法 G6 生成与之前相同的语言，但它现在强制语法树向左生长，如下所示：

![](img/59c71329d91531d37012d04b9ebf1704_55_0.png)

关于左结合含义的粗略直觉是：一系列左结合运算符（在同一优先级别且没有显式括号）从左到右求值。更详细的理解，如上例所示，与语法树有关：语法不允许左结合运算符在没有显式括号的情况下，作为同一优先级别另一个运算符的右子节点出现在语法树中。

请注意，在 G6 中，产生式只在运算符的一侧是递归的。G5 有产生式 <exp> := <exp> + <exp>。这条规则在 + 运算符的左右两侧都递归地使用了非终结符 <exp>。这允许语法树向左或向右生长。G6 使用这个产生式代替：<exp> := <exp> + <mulexp>。这只在运算符的左侧是递归的。一般来说，一种语言中的每个运算符可以是左结合或右结合。要使运算符左结合，语法中需要左递归产生式；要使运算符右结合，语法中需要右递归产生式。

大多数语言中的大多数二元中缀运算符都是左结合的，但偶尔也有例外。例如，在 Java 中，等号被视为执行赋值的运算符。表达式 a=1 有一个值（1）和一个副作用（将值 1 赋给变量 a）。= 运算符是右结合的。这显然是合适的，因为它允许表达式 b=a=1 将 1 简洁地赋给 b 和 a。另一个例子是 ML 中的 :: 运算符。这个运算符用于将新元素附加到列表的前面。ML 表达式 1 :: [2, 3, 4] 求值为列表 [1, 2, 3, 4]。:: 运算符是右结合的。同样，这显然是合适的，因为它允许表达式 1 :: 2 :: [3, 4] 简洁地求值为列表 [1, 2, 3, 4]。右结合运算符的另一个例子是 Fortran 中的幂运算符 **。有些语言还有非结合运算符。例如，在 Prolog 中，表达式 1 < 2 < 3 无法解析，因为 < 是非结合的。需要显式括号，如表达式 1 < (2 < 3)。（即使有括号，这个表达式也是无意义的且无法求值，但没有括号它甚至无法解析。）

## 3.5 其他歧义

语法 G4 和 G5 为同一字符串生成了两个不同的语法树。这样的语法被称为歧义语法。

如果一种语法允许为同一字符串构建两个不同的语法树，那么它就是歧义的。

语法树的结构应该反映程序的含义，因此语法当然应该是无歧义的。前两个部分展示了如何消除与优先级和结合性相关的歧义。得到的语法 G6 是无歧义的。目前为止一切都好。但是，尽管优先级和结合性是表达式的重要关注点，其他编程语言结构也可能有歧义语法。

例如，考虑悬挂 else 的情况——这是一个经典问题，出现在许多不同的语言中，包括 Pascal、PL/I 和 C 系列语言。这是一个简单语言的语法，包含一个带有可选 else 部分的 if-then-else 语句：

```
<stmt> ::= <if-stmt> | s1 | s2
<if-stmt> ::= if <expr> then <stmt>
           | if <expr> then <stmt> else <stmt>
<expr> ::= e1 | e2
```

（为了举例，这个语法将 s1 和 s2 视为语句，将 e1 和 e2 视为表达式。）这个语法是歧义的，因为它为语句 if e1 then if e2 then s1 else s2 生成了以下两个语法树：

![](img/59c71329d91531d37012d04b9ebf1704_57_0.png)

![](img/59c71329d91531d37012d04b9ebf1704_57_1.png)

第一个语法树将 else 部分与第一个 if 放在一起。也就是说，它将语句分组为：if e1 then (if e2 then s1) else s2。第二个语法树将 else 部分与第二个 if 放在一起。也就是说，它将语句分组为：if e1 then (if e2 then s1 else s2)。这种差异对程序的行为有重要影响。哪一个是正确的？大多数语言将悬挂 else 问题解决为支持上面的第二个语法树。（通常的惯例是，else 部分总是与最近的未匹配 if 部分一起。）

要修复歧义，我们必须以相当微妙的方式修改语法。我们将首先创建一个新的非终结符 <full-stmt>，它生成与原始 <stmt> 相同的所有语句，但每个 if 语句都要求有 else 部分：

```
<full-stmt> ::= <full-if> | s1 | s2
<full-if> ::= if <expr> then <full-stmt> else <full-stmt>
```

现在我们将在原始语法的仅一个位置替换这个新的非终结符：

```
<stmt> ::= <if-stmt> | s1 | s2
<if-stmt> ::= if <expr> then <full-stmt> else <stmt>
```





```
| if <expr> then <stmt>
<expr> ::= e1 | e2
```

我们使用 <full-stmt> 是因为语法只有在所有更近的 if 部分都已匹配时，才能将 else 部分与 if 部分匹配。这为该语句产生了一棵唯一的语法分析树：

![](img/59c71329d91531d37012d04b9ebf1704_58_0.png)

像上面这样正确组织语法，可以消除悬挂else歧义。然而，悬挂else既给人们也给语法带来问题。一连串的if-then-else语句可能非常难以阅读，尤其是当部分else部分存在而另一部分不存在时。有些语言使用不同的语法来处理条件执行，这种语法不受悬挂else问题的影响，并且对人们来说更易读。在Algol中，then部分不允许是另一个if语句。如果你想使用一个，必须将其包含在begin/end对中。在Ada中，每个if语句都以end if结束，这防止了else部分悬挂。Python编程语言通过要求嵌套if语句必须缩进来解决悬挂else问题。

## 3.6 杂乱的语法

我们已经看到如何从语法中消除一些歧义。然而，这需要付出代价。有歧义的G4只使用一个非终结符<expr>，它自然对应表达式。修复后的、无歧义的G6使用三个非终结符。这两个额外的非终结符仅用于消除语法中歧义的技术问题。它们实际上使G6对人们来说比G4更难阅读。同样，消除悬挂else歧义的语法比原始语法难读得多。在每种情况下，我们都是通过向语法中添加额外的非终结符或冗余产生式来消除歧义，从而使语法变得杂乱。这可能是正确的选择，也可能不是。

前一章提到，语法有几种不同的受众：初学者用户，他们只想了解合法程序长什么样；高级用户和语言系统实现者，他们需要精确、详细的定义来工作；以及自动工具，它们会自动从你的语法中推导出其他程序。这些不同受众的需求之间存在张力。

自动工具希望语法是完整且无歧义的。只要这些工具能为每个程序生成正确且唯一的语法分析树，它们对语法中的杂乱不敏感。我们这里不会探讨解析算法，但事实证明，更高效的算法要求语法遵循某些规则。专为自动解析器生成器和解析工具设计的语法，可能比我们展示的语法有更多的杂乱，只是为了确保它们遵循这些规则。

但自动工具并不是语法的唯一受众。人们希望语言定义易于阅读。实际上，保留语法中的歧义，但用英语说明结合性、优先级和悬挂else等内容应如何处理，可能会使语法更易读。

有些语言定义采用一种方法，有些采用另一种。有些语言定义两者都做：提供一个为人们阅读而设计的简单语法，并附有英语说明；还提供一个为解析工具使用而设计的更杂乱的语法。

## 3.7 语法分析树和EBNF

EBNF扩展可以用来更清晰地表达表达式语言。例如，BNF语法G6包含以下产生式：

```
<exp> ::= <exp> + <multexp> | <multexp>
```

这两个产生式允许一个或多个<multexp>变成的内容的序列，由加号分隔。在EBNF中，这可能更易读，如下所示：

```
<exp> ::= <multexp> { + <multexp> }
```

EBNF对人们来说可能更易读。但虽然它消除了语法中一些令人困惑的递归，它也往往会模糊语法分析树的结构。对于表达式a+b+c，EBNF语法会产生什么样的语法分析树？人们可以尝试建立约定——声明按照惯例，上述形式的任何EBNF产生式都暗示左结合性——但这种约定有许多变体，并且没有广泛接受的标准。

阅读EBNF语言定义时，重要的是要弄清楚作者使用什么方法来定义运算符的结合性。

下面是一个更完整的示例：我们修改后的语法G6，使用了EBNF扩展。

```
G7: <exp> ::= <multexp> { '+' <multexp> }
    <multexp> ::= <rootexp> { '*' <rootexp> }
    <rootexp> ::= '(' <exp> ')'
    | a | b | c
```

请注意，通过使用EBNF扩展，我们已经从语法中消除了所有显式递归。不再有任何产生式，其中相同的非终结符同时出现在左侧和右侧。另外，请注意，标记'('和')'现在被加引号了。如果'|'、'['、']'、'{'和'}'作为所定义语言中的标记出现，你也必须对它们做同样的处理，因为（如我们在前一章中看到的），这些都是EBNF的元符号。

然而，最重要的是，请注意，如果没有对两个二元运算符的预期结合性进行一些说明，这个语法是不完整的。为了使定义更严谨，我们可以添加一条说明，说明该语言中所有运算符都是左结合的。或者，我们可以添加一条说明，解释在所有形式为 <b> <op> <b> 的右侧中，运算符 op 应被视为左结合。

## 3.8 抽象语法树

任何实际规模较大的语言的语法通常都有许多非终结符。对于解析工具所需的杂乱但无歧义的语法来说，这一点尤其正确。正如我们所看到的，这些非终结符指导构建与特定计算对应的唯一语法分析树。然而，一旦确定了该计算，非终结符本身就不再感兴趣了。

语言系统通常存储一个称为*抽象语法树*或AST的语法分析树的缩写版本。AST没有通用定义——细节因每个语言系统而异——但通常每个操作都有一个节点，每个操作数都有一个子树。例如，这是来自我们无歧义语法G6的表达式a+b+c的语法分析树：

![](img/59c71329d91531d37012d04b9ebf1704_61_0.png)

虽然解析器会经历找到这个语法分析树所需的所有步骤，但它实际上不会在内存中构建它的显式表示。相反，它可能会构建一个像这样的AST：

![](img/59c71329d91531d37012d04b9ebf1704_61_1.png)

许多语言系统将AST用作程序的内部表示。类型检查和其他后解析步骤可以在AST上进行。编译器可以将AST作为机器码生成器的输入，而解释器可以通过遍历AST并执行每个节点所需的操作来解释程序。第23章再次讨论了AST，既作为一些小型解释器的输入，也作为一些形式语义定义的起点。

## 3.9 结论

本章表明，语法不仅可以定义语言的语法。通过为每个程序定义一个唯一的语法分析树——其结构与程序指定的计算相对应的语法分析树——语法也可以开始定义语义。语法分析树和AST是语法与语义交汇的地方。

我们现在必须放弃如何正式定义编程语言的问题。定义它们的语法是容易的部分。在了解一些编程语言语义概念，并通过一些ML、Java和Prolog编程体验它们之后，我们将在第23章回到正式定义编程语言语义的问题。

## 练习

练习1 从语法G6开始，如下所示：

```
G6: <exp> ::= <exp> + <multexp> | <multexp>
<multexp> ::= <multexp> * <rootexp> | <rootexp>
<rootexp> ::= ( <exp> )
| a | b | c
```

按以下方式修改它：

- a. 添加减法和除法运算符（- 和 /），使用惯常的优先级和结合性。
- b. 然后在优先级上介于 + 和 * 之间添加一个左结合的运算符 %。
- c. 然后添加一个优先级低于所有其他运算符的右结合运算符 =。

练习2 为练习1中的每种语言提供一个EBNF语法。尽可能使用EBNF扩展来简化语法。包括读者所需的任何说明，以使运算符的结合性清晰。

练习3 证明下列每个语法都是歧义的。（要证明一个语法是歧义的，你必须证明它可以为同一字符串生成两棵语法分析树。）

- a. 语法G4，如下所示：

   G4: <exp> ::= <exp> + <exp>
   | <exp> * <exp>
   | ( <exp> )
   | a | b | c

- b. 这个语法：

   <person> ::= <woman> | <man>
   <woman> ::= wilma | betty | <empty>
   <man> ::= fred | barney | <empty>

- c. 用于平衡括号字符串的以下语法。（任何数量的不同种类平衡括号的语言称为Dyck语言。这种语言在形式语言理论中扮演着有趣的角色。）

   <S> ::= <S> <S> | ( <S> ) | ()




- d. 这个语法：

```
S ::= <round> <square> | <outer>
<round> ::= ( <round> ) | ()
<square> ::= [ <square> ] | []
<outer> ::= ( <outer> ) | ( <inner> )
<inner> ::= ) <inner> | [ ] | { }
```

练习 4 对于练习 3 中的每个语法（最后一个除外），为同一种语言给出一个无歧义语法。（该练习中的最后一个语法是固有歧义语法的经典示例——无法修复！）

# 延伸阅读

如果你对语法与有用解析树之间的接口感兴趣，没有比龙书更好的参考资料了，该书在上一章中提到过：

> Aho, Alfred V., Ravi Sethi, and Jeffrey D. Ullman. 《编译原理：原理、技术与工具》（Compilers: Principles, Techniques and Tools）. Boston, MA: Addison-Wesley, 1985.

如果你对上下文无关语法的理论方面感兴趣，有很多关于形式语言的优秀书籍。另一本优秀的经典教材是

> Hopcroft, John E., and Jeffrey D. Ullman. 《自动机理论、语言与计算导论》（Introduction to Automata Theory, Languages, and Computation）. Boston, MA: Addison-Wesley, 1979.

有必要提醒你的是，尽管书名中有“简介”一词，但这本书深奥且技术性强——不适合大多数人作为床头读物。

# 第 4 章
语言系统

![](img/59c71329d91531d37012d04b9ebf1704_64_0.png)

### 4.1 简介

要使编程语言的魔力变得实用——使程序能够运行——是语言系统的工作。语言系统由许多部分组成，其中一些最重要的部分是隐藏的。即使你已经熟悉至少一个语言系统，你可能也不知道幕后发生了什么来使你的编程魔力发挥作用。本章介绍语言系统的一些基本概念。

### 4.2 经典序列

集成开发环境是一种语言系统，它为程序员提供了一个用于编辑、运行和调试程序的单一界面。这是一种极好的便利，今天许多程序员从未使用过其他东西。但为了更好地理解语言系统，我们必须从更老派的东西开始。让我们看一个非集成语言系统的示例，一种组件完全分离的语言系统，这样我们就可以看到运行程序所涉及的经典步骤序列。

要举出这样的例子而不涉及处理器、内存架构和操作系统的各种细节是很难的。为了避免所有这些细节，这个示例是人工和通用的。没有任何语言系统完全像这样工作，但它代表了早期程序员使用的那种非集成语言系统。

在这个通用的非集成语言系统中，程序员首先使用编辑器创建一个文本文件，即源文件，其中包含程序。这个示例程序使用类 C 语言，调用函数 fred 100 次，每次传递 i 从 1 到 100 的每个值。

```
int i;
void main() {
    for (i=1; i<=100; i++)
        fred(i);
}
```

程序不能以这种形式由硬件运行。源文件必须首先由编译器处理。编译器的工作是将程序翻译成低级语言。非集成编译器将程序从原始高级语言翻译成汇编语言，类似于这样：

```
i:    data word 0
main: move 1 to i
t1:   compare i with 100
      jump to t2 if greater
      push i
      call fred
      add 1 to i
      go to t1
t2:   return
```

汇编语言程序中的每一行要么表示一段数据（如 data word 0），要么表示处理器的一条指令（如 move 1 to i）。

在第一种商业高级编程语言（1957 年的 Fortran）开发之前，程序员直接在汇编语言中开发完整程序。今天，直接汇编语言编程仅用于那些非常罕见的情况，即编译器无法为你做某事；例如，当编译器不为处理器生成特殊用途指令，或编译器生成的代码不够快或不够小时。

汇编语言程序更接近于可由硬件直接执行，但还没有达到。指令仍然是文本格式，仍然可供人类阅读，但硬件需要以其自身更紧凑的二进制格式接收指令。汇编语言程序还包含名称——i、main、t1、t2 和 fred。硬件对这些名称一无所知。在程序运行之前，它们都必须转换为内存地址。汇编器处理汇编语言程序，将每条指令转换为机器的二进制格式，即其 *机器语言*。生成的 *目标文件* 不再可供人类阅读，但可以像这样描绘：

![](img/59c71329d91531d37012d04b9ebf1704_66_0.png)

在这张图中，非文本区域（显示为 "■■■"）表示文件的机器语言部分。如你所见，目标文件主要是机器语言，但并非完全是。

汇编器设法消除了一些名称。例如，跳转到局部标签（如 go to t1）变成相对跳转：回退 5 条指令。但是，如插图所示，有些名称无法由汇编器解析。汇编器不知道变量 i 将放置在计算机内存的哪个位置，也不知道名为 fred 的函数的任何信息。这些名称无法由汇编器解析为实际内存地址，因此汇编器的输出仍然不能由硬件直接执行。

下一步由一种称为链接器或链接编辑器的系统软件执行。链接器的工作是收集和组合程序的所有不同部分。在示例中，有一个对名为 fred 的函数的引用。链接器必须找到 fred 的定义并将那段代码添加到程序中。函数 fred 是单独编译的；它甚至可能用另一种语言编写。它可能在系统库中，也可能在程序员的某个库中。在某些系统中，链接器可能能够将 main 和 fred 合并为一个代码块，完全解析对 fred 的调用。在其他系统中，链接器可能将它们作为单独的块保留，这些块可以加载到不同的地址，如下所示：

```
i: [ 0 ]

main: [block] [block]
[block] [block]
[block] [block]
[block] [block]
[block] [block]
[block] [block]
[block] [block]
[block] [block]

fred: [block] [block]
[block] [block]
```

链接器的输出存储在一个名为 `executable` 的文件中。尽管这个文件被称为“可执行文件”，但它可能仍不完全是机器语言。在程序运行之前，实际上还有一个隐藏的处理步骤。每次用户运行程序时，系统 `loader` 负责将程序加载到内存中。加载器添加程序所需的任何最后修饰，然后启动它。

这个示例假设了一种非常简单的内存架构，其中系统内存被组织成一个单一的大型字数组。这个大型数组中每个字的索引就是该字的 `address`。在程序加载之前，语言系统不知道程序将放置在这个数组中的哪个位置。加载器为可执行文件中的每个块在内存数组中找到一个位置。然后是加载器的最后修饰：对名称 `i` 和 `fred` 的引用可以替换为这些块的实际内存地址。结果在计算机内存中看起来如下：

![](img/59c71329d91531d37012d04b9ebf1704_68_0.png)

在这张插图中，main 块加载在地址 20，fred 块加载在地址 60，i 块加载在地址 80。实际地址无关紧要；重要的是每个部分都被加载到某个位置，并且对该部分的所有引用都已解析。现在程序可以由硬件直接执行。

总结一下，这就是语言系统步骤的经典序列：

![](img/59c71329d91531d37012d04b9ebf1704_68_1.png)

编译器之后的所有步骤可能由多种不同语言共享。如果系统在设计时考虑到这种兼容性，不同语言的编译器可以生成可一起汇编、链接和加载的代码。这允许程序的不同部分使用不同语言开发。

- 1. 通常，内存在插图中绘制为底部低地址、顶部高地址。但为了与之前的插图保持一致，此插图颠倒了该惯例。




### Optimization

编译器生成的代码通常会自动进行优化，以使其运行更快、占用更少内存，或两者兼顾。对生成代码的优化并非新发明，而是可以追溯到1957年第一个Fortran编译器。习惯于用汇编语言编写程序的程序员，常常对Fortran编译器使用了许多他们自己用来提高代码效率的相同技巧而印象深刻。自那时起，编译器变得更加精巧了。

以下是大多数现代编译器都能完成的一种优化示例。请考虑这段Java代码片段：

```
int i = 0;
while (i < 100) {
    a[i++] = x**x*x;
}
```

这将数组元素a[0]到a[99]初始化为x**x*x的值。代码显然会反复计算表达式x**x*x的值。这将是时间的浪费。由于x的值在循环内不变（假设它是局部变量），更高效的做法是这样：

```
int i = 0;
int temp = x**x*x;
while (i < 100) {
    a[i++] = temp;
}
```

这种优化称为循环不变量外提，大多数现代编译器都会自动完成。这类编译器从上述两段源代码片段生成相同的高效代码。（因此，在源代码中手动进行此优化是对程序员时间的浪费——这一点将在第21章中再次讨论。）

循环不变量外提是大多数现代编译器能完成的众多优化之一。其中一些优化（如循环不变量外提）会添加变量；另一些则会删除变量。有些会重新组织代码；有些会在不同位置添加代码的专用副本；有些会删除不必要的代码片段。经过所有这些优化后，源代码与目标代码之间的联系往往相当复杂。像“为这条语句生成了什么汇编语言代码？”这样的简单问题，可能会有一个复杂的答案。在优化过程中，该语句可能被移动、修改，甚至被删除。

### 4.3 Variations on the Classical Sequence

现代语言系统常以重要方式修改经典序列。本节将探讨其中的一些变体。

### Hiding the Steps

对经典序列的一个明显变体是隐藏某些中间步骤。许多语言系统允许程序员使用单个命令完成整个序列，或至少是编译-汇编-链接部分。中间阶段被隐藏起来。

例如，Unix系统上的gcc命令用于运行GNU C编译器。假设源文件名为main.c。通常，输入命令gcc main.c会编译、汇编并链接程序，生成名为a.out的可执行文件。虽然这个简单的命令隐藏了中间步骤，但它们仍然存在，并且可以稍加努力逐一执行。你可以使用命令gcc main.c -S指示编译器仅执行第一步，生成名为main.s的汇编语言文件。然后你可以在该文件上运行汇编器（使用命令as main.s -o main.o），创建名为main.o的目标文件。最后，你可以使用ld命令运行链接器。（ld命令的参数取决于链接器要使用的系统库的位置。参见练习10。）

许多现代编译器包含汇编器的所有功能。这类编译器可以直接生成目标代码，完全跳过汇编语言阶段。

### Integrated Development Environments

集成开发环境为编辑、运行和调试提供单一界面。除了呈现单一界面的优势外，集成环境还可以在每个步骤中增加功能。例如，如果编辑器了解编程语言的结构，编辑会更加方便。集成编辑器可以自动提供缩进、字体和颜色，使程序文本更易于阅读。在某些集成环境中，编辑器提供源代码控制功能以跟踪版本并协调协作。源代码可能存储在数据库中，而不是单独的文本文件中。目标代码也可能存储在集成语言系统管理的数据库中；这使得链接更加方便。当程序由许多分别编译的部分构建时，当只有少数部分发生更改时，如何重建程序始终是一个问题。对于非常大的程序，从头重新编译和链接整个程序可能成本过高。当然，更改的部分需要重新编译，但其他可能依赖于它们的部分也需要重新编译。对于某些语言，像Unix make实用程序这样相对简单的非集成工具足以管理重建过程。在其他语言中，单独编译之间的依赖关系可能很复杂，甚至是循环的，可能需要特定于语言的工具来很好地分析依赖关系。集成开发环境可以自动处理重建。语言系统中从集成中获益最大的部分是我们尚未讨论的一部分：调试器。调试器将在下文进一步讨论。

### Interpreters

来做一个小思想实验。看看下面这段虚构的命令式语言代码片段。它会打印什么？

```
x := 14;
y := 49;
while x != y do
   if x < y then y := y - x else x := x - y;
   print x
```

当你想明白后，回想一下你为找到答案所遵循的步骤。如果你和大多数人一样，你会在脑海中或在纸上跟踪程序指定的步骤。你会看到最初x是14，y是49；x和y不相等，所以循环体执行；并且x < y，所以循环体将y更改为35。你回到循环顶部，看到x和y仍然不相等，依此类推。你实际上在脑海中执行了程序，而没有经历语言系统的任何类似经典序列的过程。简而言之，你解释了程序。（或者，也许你识别出了寻找最大公约数的欧几里得算法，并立即得出程序打印数字7的结论。如果是这样，那很好。尽管如此，这仍然说明了这一点。你没有将程序翻译成机器语言然后执行；你只是选择了另一种更深层的解释程序的方式。）

执行程序指定的步骤，而不先将该程序翻译成另一种语言，这是程序可以做到的。这样的程序称为该语言的解释器。（我们将在第23章中用Prolog实现一些小型解释器。）通常，解释程序的语言系统运行速度远慢于编译程序的系统。编译需要更多的前期时间，但它会生成在硬件速度下运行的机器语言程序。解释会立即开始运行（甚至可能在程序检查语法错误之前），但每个步骤都必须在软件中处理。

这听起来像是一个简单的区别，不是吗？编译器将程序翻译成机器语言，而解释器在不翻译的情况下执行程序。事实上，区别远没有那么简单。存在结合两种方法的语言系统设计光谱。为了对此获得视角，让我们考虑虚拟机。

### Virtual Machines

与生成准备在计算机处理器上运行的机器语言代码不同，语言系统可能会生成一种没有硬件支持的语言的代码。语言系统可能仍然执行完整的语言系统步骤经典序列，但结果将是虚拟机机器语言中的“可执行”代码。

运行此类程序需要虚拟机的软件模拟器。这个模拟器执行虚拟机语言程序指定的步骤。这听起来熟悉吗？应该熟悉——虚拟机模拟器实际上只是另一种解释器。但是现在，语言系统不是直接解释高级程序，而是将其编译成低级语言，然后解释该语言。虚拟机的低级语言称为中间代码。

为什么要增加这一步，而不直接编译成物理机器语言呢？一个优势是，中间代码的解释器可以在许多不同的机器上实现。这样，编译后的代码就是平台无关的——它在不同的硬件平台上运行方式相同。当然，你可以编译成物理机器语言，然后为该机器编写模拟器以在其他系统上运行。但这样的模拟器很难编写。物理机器语言旨在允许高效的硬件实现；高效的软件模拟则是另一回事。中间代码是在考虑软件模拟的情况下设计的。中间代码系统的另一个优势是其安全性。因为被解释的程序从不控制物理处理器，所以更容易限制它能造成多少损害。虚拟机的模拟器可以在正在执行的程序试图做不该做的事情时进行干预。

Java语言系统通常编译为中间代码。一种特定的中间代码，称为Java虚拟机，由许多不同物理机器上的许多不同解释器支持。例如，几乎每个Web



浏览器有一个Java虚拟机的解释器。当你访问包含Java小应用程序的网页时，该小应用程序是一个Java字节码文件——一种采用Java虚拟机机器语言格式的文件。浏览器通过解释其字节码来运行该小应用程序。Java绝非采用这种方法的第一种语言，但它无疑是当今最成功的一种。其跨平台执行和增强安全性这两大优势，对于Web浏览应用程序来说具有独特的吸引力。

通过改变中间语言的设计，我们可以创建一整套语言系统解决方案：

- 如果我们将中间语言设定为与高级语言相同，那么就得到了纯解释器。不过，这通常不是语言系统的良好设计，因为一些成本相对较低的预处理步骤可以生成更易于解释的程序。
- 大多数解释系统至少会对程序进行标记化，将其转换为第2章中描述的标记序列。标记化后的程序会剔除所有注释和空白字符，并识别出所有关键字和标点符号。标记化任务只需执行一次，即使在循环体和其他重复执行的部分也是如此。标记化形式是一种中间语言，尽管其级别还不够低，不能称为已编译。
- 我们可以将源语言编译为较低级别的中间语言，例如Java虚拟机的字节码。虽然它通常被解释，但Java字节码的级别足够低，因此可以在硬件中实现它（或其大部分内容）。
- 如果我们将中间语言设定为与物理机器语言相同，那么就得到了标准的编译语言系统。

真实机器在硬件中实现，而虚拟机在软件中实现。这听起来非常明确，但软件与硬件之间的界限并没有你想象的那么清晰。例如，在现代处理器中，某些罕见或特别复杂的指令缺失于硬件中是很常见的；缺失的指令会被处理器捕获并在软件中模拟。处理器硬件中还包含另一个对程序员完全隐藏的翻译步骤也是常见的：处理器可能使用一系列内部微指令来实现每条指令。更令人困惑的是，Java虚拟机虽然通常在软件中实现，但也有几种硬件实现。在撰写本文时，几家不同的制造商已经开发出可直接执行Java字节码的芯片。中间代码架构仍然被称为Java虚拟机，尽管它现在作为真实机器存在。

### 延迟链接

在经典序列中，有一个主要的复杂问题：延迟链接步骤，以便库函数的代码*不*包含在调用它们的程序的可执行文件中。有多种不同的方法可以实现这一点，不幸的是，还有许多不同的名称。

Microsoft Windows系列操作系统支持两种不同的延迟链接方式。许多不同的Windows语言系统为程序员提供了使用此内置延迟链接支持的选项。用于延迟链接的函数库存储在以`.dll`结尾的特殊名称的文件中，这是*动态链接库*的缩写。Windows系统支持的一种延迟链接称为*加载时动态链接*。在这种方法中，加载器查找`.dll`文件，并在程序开始运行之前将程序与其所需的所有库函数链接。如果这些库函数正被另一个应用程序使用，则它们可能已经在内存中。另一种较少使用的延迟链接称为*运行时动态链接*。为此，程序必须在运行时显式调用以查找`.dll`文件并加载该库中的单个函数。

各种Unix操作系统也支持两种延迟链接方式，原则上与两种Windows方式相似。许多不同的Unix语言系统为程序员提供了使用此内置延迟链接支持的选项。用于延迟链接的函数库存储在以`.so`（代表“共享对象”）结尾并后跟版本号的特殊名称的文件中。在一种延迟链接方式中，`.so`文件称为*共享库*，并在程序开始运行之前由加载器将其链接到程序。在另一种延迟链接方式中，`.so`文件称为*动态加载库*，程序必须在运行时显式调用以查找库并加载函数。

无论运行在Windows、Unix还是任何其他平台上，Java语言系统通常都有自己的延迟链接方案。Java系统在程序首次调用库函数时加载并链接它们。（嗯，它们实际上并不是*函数*；更准确地说，它们是*方法*以及包含它们的类。但我们将从第13章开始了解更多关于Java的内容。）这会自动发生，作为程序尝试调用函数的副作用。Java类加载器除了基本加载和链接之外，还要执行大量工作。类通常是通过Internet从远程站点加载的。由于系统无法信任正在加载的类实际上是由正确的Java编译器创建的，因此必须对其进行彻底检查。类加载器验证每个已加载类的字节码，确保其符合Java虚拟机的要求。

延迟链接有几个潜在优势：

- 多个程序可以共享一个库函数的副本。使用经典链接时，每个使用库函数的程序都会将该函数的副本链接进去。这会使程序的可执行文件占用更多的磁盘空间，并在运行时占用更多的内存。使用延迟链接时，磁盘上可以有一个共享副本，内存中也可以有一个共享副本。
- 库函数可以独立于程序进行更新。如果在库函数中发现缺陷，可以在库中替换它，而无需更改任何使用它的程序。这些程序在下次运行时会自动使用修复后的代码。³
- 一些延迟链接方法避免加载从未被调用的函数。这可以减少程序的加载时间。这一点很重要，因为加载时间可能占程序感知运行时间的很大一部分；例如，一个简单的Java小应用程序通过Internet连接传输所花的时间可能远多于实际运行时间。此外，某些类型的程序（如文字处理器）通常拥有大量很少使用的功能集合。因此，只有在需要时才加载实现这些功能的代码是合理的。

3. 实际上，这被证明是一把双刃剑。它允许库更新同时修复许多应用程序中的缺陷，而无需重新编译它们。它也允许库更新同时在许多应用程序中引入缺陷。此类问题可能难以诊断。

### 性能分析

编译器使用许多技巧来生成高效代码。其中一些技巧要求编译器对程序可能的运行时行为做出猜测。给定的分支大多数情况下会走向哪个方向？程序的哪些部分将被执行得最频繁？编译器无法完美回答此类问题，但有时可以做出合理的猜测。例如，当程序包含嵌套循环时，编译器可能会猜测最内层循环中的代码将执行得最频繁。然后它可以将资源集中在使该最内层循环高效上。

与其对程序的运行时行为做出猜测，不如某些系统使用性能分析信息来提高编译代码的质量。其思路是编译程序两次。第一次之后，程序会被链接、加载、运行并进行性能分析。性能分析收集关于程序运行时行为的统计信息



该程序；例如，程序的每个片段被执行了多少次。在第二遍中，编译器使用剖析信息来帮助生成更好的代码。

### 动态编译

“动态编译”一词涵盖了许多不同的技术，它们有一个共同点：部分编译在程序开始运行后进行。

动态编译的一个简单版本是仅在实际调用函数时才编译该函数。

更复杂的版本首先解释程序，并仅编译那些似乎被频繁调用的片段。

更复杂的版本以多步骤的方式将运行和编译相结合。

当今更快的 Java 虚拟机实现就是这样工作的。

正如我们已经看到的，Java 源代码被编译为中间代码，然后中间代码被解释。

但是，系统可能决定将这部分中间代码进一步编译为本地处理器的机器语言。

稍后，系统可能决定对编译后的代码执行优化步骤。

动态编译的一个响亮名称是即时（JIT）编译。

这是编程语言系统中一个活跃的研究领域。

![](img/59c71329d91531d37012d04b9ebf1704_76_0.png)

### 4.4 绑定时间

以下是经典序列的示例程序：

```
int i;
void main() {
  for (i=1; i<=100; i++)
    fred(i);
}
```

该程序的许多标记都是名称：int、i、void、main、for 和 fred。

每个名称都有一个或多个需要确定的属性。

与类型 int 关联的值集是什么？

fred 的类型是什么？

main 的编译代码的内存位置是什么？

i 的值是什么？

将属性与名称关联的行为称为绑定。

不同属性的绑定发生在不同的时间，并且有一种标准的方法来描述这些时间，参照经典序列。

### 语言定义时间

有些属性在定义语言时绑定。

例如，在 C 语言中，关键字 void 和 for 的含义是语言定义的一部分。

所有符合 C 语言标准的 C 语言系统实现都必须以相同的方式处理这些名称。

### 语言实现时间

有些属性被有意或无意地留在语言定义之外，由每个语言实现自行决定。

在 C 语言中，int 的取值范围取决于实现。

每个 C 编译器可以选择在该机器上最自然的 int——通常是 16 位、32 位或 64 位二进制补码数字。

在 ML 中，int 的精确含义也取决于实现。

（在 Java 中，int 的范围在语言定义时绑定。所有 Java 系统都必须将 int 实现为 32 位。）

语言实现还可能引入不属于正式语言规范的限制。

例如，实现可能会对名称的最大长度、数组维度的最大数量或嵌套函数定义的嵌套层数的最大数量施加限制。

### 编译时间

许多属性可以由编译器确定。

在示例程序中，i 的类型在编译时绑定。

（在像 C 这样的静态类型语言中，所有变量的类型都在编译时绑定。我们将在第 6 章中了解更多相关内容。）

此外，对 i 的每个引用在编译时都绑定到 i 的匹配定义，在我们的示例中这是一个微不足道的练习，但在在不同位置声明许多名为 i 的不同变量的较大程序中则不然。

（我们将在第 10 章中了解更多关于引用如何绑定到定义的内容。）

### 链接时间

如前所示，链接器查找库函数的定义以匹配程序中的每个引用。

在示例中，fred 的定义在链接时绑定到程序的 fred 引用。

### 加载时间

加载器在程序每次开始运行之前对其进行最后处理。

在示例中，main、fred 和 i 的内存地址在加载时绑定。

### 运行时

当然，大部分动作发生在程序实际运行时。

在示例中，变量 `i` 采用一系列值。

我们可以说，这些值在运行时绑定到 `i`。

关于绑定时间最重要的区别之一是属性是在程序开始运行之前还是之后绑定。

术语 *早期绑定* 指的是运行时之前的所有时间；*晚期绑定* 是运行时绑定的另一种说法。

早期绑定通常使事情更快、更安全：在运行时需要做的事情更少，出错的可能性也更小。

晚期绑定通常留下更多的运行时灵活性。

不同语言对此权衡做出不同的决定。

这些绑定时间中的一些仅对遵循经典序列的语言系统有意义。

在纯解释器中没有编译时间。

使用动态加载时，*链接时间* 和 *加载时间* 这两个术语不太有用。

每种高级语言都有不同的绑定时间影响。

语言定义可以直接为某些属性指定绑定时间。

例如，Java 定义不仅规定所有局部变量在被引用之前必须被赋值，还规定必须在编译时检查此属性。

（这意味着没有纯 Java 解释器可以符合此规范。）

在其他情况下，语言定义可能暗示关于绑定时间的某些内容，而没有明确指定。

例如，在 Lisp 中，存储在变量中的值的类型有时无法在运行时之前确定。

虽然在编译时绑定某些变量类型的 Lisp 编译器没有问题，但它必须准备好在运行时绑定其他变量。

### 4.5 调试器

大多数语言系统包含 *调试器*，这些工具可以帮助程序员查找程序缺陷。

一些语言系统提供用于程序事后分析的简单工具。

当此类语言系统中的程序遇到致命缺陷时，它会生成 *核心转储*，将其内存副本写入文件。

语言系统工具随后从转储文件中提取有意义的信息：问题发生的位置、导致该位置的函数调用 *回溯*、该位置的变量值等等。

更高级的调试工具允许程序员在程序运行时查看此类数据。

交互式调试器可以让程序员控制程序的执行，允许程序员逐步执行代码、在程序到达给定点时捕获它、即时检查和修改变量值等等。

集成语言系统可以提供更多调试功能，例如在程序仍在运行时编辑和重新编译程序的部分。

调试器使用可执行程序，但必须用原始源程序的术语来表达一切。

这是一个棘手的问题。

调试工具不能只说：“问题发生在地址 4096 的指令处。”

相反，它应该说类似：“问题发生在函数 fred 的第 7 行。”

它不能只说：“内存字 8192 是 0。”

相反，它应该说类似：“i 的值是 0。”

调试工具如何获取源程序中变量和函数名称的信息？

在集成开发环境中，这些信息很容易访问。

在非集成系统中，源程序名称字典通常包含在可执行文件中，仅供调试器方便使用。

如前一章所述，现代编译器使用各种优化，削弱了源级代码与机器级代码之间的联系。

这意味着随着编译器变得更加复杂，使用更多优化技巧，调试器也必须变得更加复杂。

实际上，调试器必须隐藏编译器所做的工作，让程序员有直接调试源代码的印象。

### 4.6 运行时支持

如果程序对库函数进行显式调用，预期链接器会将该代码包含在可执行文件中。

有趣的是，即使程序没有显式引用，通常也会包含一些额外代码。

这种运行时支持代码是任何语言系统中一个重要的隐藏参与者。

运行时支持所需的内容取决于语言和语言系统。

以下是一些常见组件：

- 启动处理。首先运行的通常不是高级程序本身。相反，首先运行一些运行时支持代码。它按高级代码期望的方式设置处理器和内存。

- 异常处理。如果出了问题——例如，如果程序尝试除以零——程序应该怎么做？语言可能包含异常处理，例如 Java 中的 try 语句（将在第 17 章中更详细地讨论）。这种异常处理需要在运行时找到适当的异常处理程序，查找它的隐藏代码是运行时支持的一部分。如果异常在语言中未被捕获，运行时系统



程序终止前可能仍希望采取一些操作，例如写出核心转储。（在某些系统上，核心转储由操作系统而不是程序写出。）

- 内存管理。ML、Java 和 Prolog 等一些编程语言隐式地需要大量的内存管理。每当 Java 程序创建一个对象时，必须为该对象分配内存。每当 ML 程序向列表添加一个元素时，必须分配内存。每当调用一个函数时，必须为其局部变量分配内存。当程序使用完这段内存后，应该以某种方式重用该内存。内存管理是运行时支持中如此重要的一部分，以至于我们将用整整一章来讨论它，即第 14 章。

- 操作系统接口。大多数程序会就键盘和鼠标输入等事项与操作系统进行通信。程序与操作系统之间的接口可能要求程序具有特殊的结构并执行特殊的操作，即使程序对这些输入不感兴趣也是如此。这种通信是运行时支持的任务。

- 并发执行。Ada 和 Java 等一些语言包含对编写多线程程序的支持。其他语言在语言层面没有支持并发执行的结构，但通过 API 调用允许并发。对并发编程技术（以及支持它们的架构、语言级和 API 设计）的研究是计算机科学中非常重要的一个分支。本书不再进一步讨论它，但在此仅指出，线程间通信和同步以及线程的创建和销毁等操作通常需要运行时支持。

### 4.7 结论

本章探讨了编程语言系统的经典序列：编辑、编译、汇编、链接、加载和运行。它展示了现代语言系统偏离经典序列的一些方式。它定义了相对于经典序列的名称属性的绑定时间。最后，它探讨了编程语言系统的另外两个部分：调试器和运行时支持。

编程语言与编程语言系统并不相同，保持这两个概念的区分很重要。一些有趣且有影响力的编程语言设计（如 Algol 语言）很少，甚至从未被完全实现。相反，一个非常好的语言系统可以使即使设计不佳的语言也变得更加易于使用。

语言系统提出了许多有趣的实现难题，理应有自己的一本书。尽管如此，它们在本书中有一章。为什么？因为语言实现的难题与编程语言设计的难题相互作用。编程语言不仅要根据编写程序的舒适程度来评判，还要根据其实现的高效性和简洁性来评判。语言设计会带来特定的实现问题；例如，Java 需要垃圾回收（将在第 14 章中更详细地讨论），ML 需要编译时类型推断，而 Fortran 需要链接器的特殊配合（如果你做第 9 练习，就会看到这一点）。对语言系统的经验也会反馈到未来的语言设计中。编程语言领域最重要的年度会议之一反映了这种联系。它是名为 PLDI（编程语言设计与实现）的年度计算机协会（ACM）会议。

## 练习

### 练习 1

选择你熟悉的任何编程语言。对于六个绑定时间中的每一个——语言定义时间、语言实现时间、编译时间、链接时间、加载时间和运行时间——说明该语言中在该时间绑定的一件事，并解释它是如何绑定的以及为什么在那个时间绑定。（如果语言中在某个给定的绑定时间没有任何内容被绑定，请解释原因。）

### 练习 2

（适用于已经了解 C 或 C++ 的读者）在 C 或 C++ 程序中，以下各项的绑定时间是什么？尽可能精确地说明绑定时间（语言定义时间、语言实现时间、编译时间、链接时间、加载时间或运行时间）。解释以下各项是如何绑定的以及为什么在那个时间绑定。

- a. 函数中局部变量在内存中的位置。
- b. 关键字 while 的含义。
- c. 类型为 int 的变量在内存中的大小。
- d. 全局静态变量在内存中的位置。
- e. printf 函数的代码。
- f. 函数中局部变量的类型。
- g. 赋给变量的值。
- h. 指针在内存中的大小。

### 练习 3

（适用于已经了解 Java 的读者）在 Java 程序中，以下各项的绑定时间是什么？尽可能精确地说明（语言定义时间、语言实现时间、编译时间、链接时间、加载时间或运行时间）。解释以下各项是如何绑定的以及为什么在那个时间绑定。

- a. 方法中局部变量在内存中的位置。
- b. 类中非静态字段在内存中的位置。
- c. 关键字 while 的含义。
- d. 类型为 int 的变量在内存中的大小。
- e. 类的字节码。
- f. 当执行形式为 a.m() 的方法调用时使用的方法 m 的定义，其中 a 是对象的引用。
- g. 函数中局部变量的类型。
- h. 赋给变量的值。
- i. 引用在内存中的大小。

### 练习 4

假设编译器的目标汇编语言针对整数有以下五条指令：

```
load address, reg
add reg, reg, reg
sub reg, reg, reg
mul reg, reg, reg
store reg, address
```

在这些指令中，address 是静态变量的名称（其实际地址将由加载器填充）。reg 是整数寄存器的名称，即处理器内部的一种特殊超快内存位置。目标汇编语言有三个整数寄存器：r1、r2 和 r3。load 指令将给定内存地址中的整数加载到给定寄存器中。add 指令将第二个寄存器加到第一个寄存器，并将结果放入第三个寄存器。sub 指令用第一个寄存器减去第二个寄存器，并将结果放入第三个寄存器。mul 指令将第一个寄存器乘以第二个寄存器，并将结果放入第三个寄存器。store 指令将给定寄存器中的整数存储到给定内存地址。例如，编译器可能将赋值语句 result := offset+(width*n) 翻译为：

```
load width,r1
load n,r2
mul r1,r2,r1
load offset,r2
add r2,r1,r2
store r1,result
```

使用此汇编语言，给出以下赋值语句的翻译。尽可能少地使用指令。

- a. net := gross - costs
- b. volume := (length * width) * height
- c. cube := (x * x) * x
- d. final := ((a - abase) * (b - bbase)) * (c - cbase)

（这是 load/store 架构的一个示例。许多现代微处理器实现了类似的架构，尽管通常拥有更多寄存器。）

### 练习 5

假设编译器的目标汇编语言针对整数有以下五条指令：

- push address
- add
- sub
- mul
- pop address

在这些指令中，address 是静态变量的名称（其实际地址将由加载器填充）。机器维护一个整数栈，可以增长到任意大小。push 指令将给定内存地址中的整数压入栈顶。add 指令将栈顶整数与栈中次顶整数相加，弹出两者，并将结果压入栈。sub 指令用栈中次顶整数减去栈顶整数，弹出两者，并将结果压入栈。mul 指令将栈顶整数乘以栈中次顶整数，弹出两者，并将结果压入栈。pop 指令从栈中弹出一个整数并将其存储到给定内存地址。例如，编译器可能将赋值语句 result := offset+(width*n) 翻译为：

- push offset
- push width
- push n
- mul
- add
- pop result

使用此汇编语言，给出练习 4 中赋值语句的翻译。尽可能少地使用指令。





(这是栈架构的一个示例。此类架构在过去曾在硬件中实现过，但当今最著名的示例是虚拟的——Java 虚拟机。)

练习 6 给出一个类似于练习 4 中的赋值语句的示例，该语句由于寄存器不足无法翻译成练习 4 的汇编语言。（如果允许编译器在内存中发明和使用额外变量，则任何此类语句都可以翻译，但不允许这样做。）将你的语句翻译成练习 5 的汇编语言。

练习 7 创建一种与练习 4 的汇编语言匹配的机器语言。也就是说，给出指令集的二进制编码，使每条可能的指令都有唯一的位串编码。假设地址需要 16 位。选择一种简单（因此可以在硬件中高效实现）但不浪费空间的编码。不同的指令不必长度相同，只要机器语言程序是无歧义的即可。展示你为每条指令使用的格式。展示将此汇编语言程序翻译成你的机器语言：

```
load width, r1
load n, r2
mul r1, r2, r1
load offset, r2
add r2, r1, r1
store r1, result
```

练习 8 创建一种与练习 5 的汇编语言匹配的机器语言。也就是说，给出指令集的二进制编码，使每条可能的指令都有唯一的位串编码。假设地址需要 16 位。选择一种简单（因此可以在硬件中高效实现）但不浪费空间的编码。不同的指令不必长度相同，只要机器语言程序是无歧义的即可。展示你为每条指令使用的格式。展示将此汇编语言程序翻译成你的机器语言：

```
push offset
push width
push n
mul
add
pop result
```

练习 9 调查 Fortran 中的 COMMON 关键字。描述 Fortran 公用块的工作原理并给出一个示例。如果两个同名的命名公用块包含不同的变量，会发生什么？空白公用块和命名公用块有什么区别？链接器需要做什么才能使这种语言结构工作？

练习 10 在 Unix 系统上创建此文件，将其命名为 main.c：

```
int main() {
    return 0;
}
```

弄清楚如何将其编译、汇编和链接成可执行程序，不要使用像 cc main.c 这样的单步命令，而是使用单独的步骤进行编译、汇编和链接。展示所需的精确命令。（提示：如果卡住了，请查看 cc 命令上的 -v 标志。）打印、比较并提交以下结果：

- a. 汇编语言文件 main.s。
- b. 反汇编文件 main.o 的结果（使用 dis 命令）。
- c. 反汇编最终 a.out 文件的结果（使用 dis 命令）。

这三份打印结果截然不同。你如何解释这些差异？

练习 11 为了完成链接器的工作，它不仅仅需要汇编后的代码。例如，它需要知道在汇编代码中哪些地方有需要解析的名称引用，哪些地方有可能在其他文件中需要的名称定义。

使用命令 elfdump main.o 来检查练习 10 中创建的文件 main.o。elfdump 工具显示文件头，随后是各个部分。elfdump 的输出量很大，初看起来晦涩难懂。你不必弄清楚输出中每个部分的具体含义——除非你想弄清楚！只需查看它并回答一些简单的问题：

- a. 第一个部分名为 .text，包含从 main.c 编译的实际代码。其他部分的名称是什么？
- b. 哪些部分实际包含数据（即，具有非零的部分大小字段 sh_size）？
- c. 哪个部分包含名称定义？那里定义了哪些名称？

## 第 5 章 ML 初探

![](img/59c71329d91531d37012d04b9ebf1704_86_0.png)

### 5.1 简介

本章是对 Standard ML 的介绍。ML 语言族有多种方言。本书使用的是 Standard ML 方言；从现在起，它将简称为 ML。ML 是更流行的函数式语言之一，一些大型商业项目已使用 ML 开发。但我们说实话：你可能永远不会看到雇主招聘具备 ML 技能的人。学习 ML 的目的不是为了丰富你的简历，而是为了扩展你的编程语言意识。通过学习 ML，你将获得新的视角——它与通常的流行命令式语言截然不同。谁知道呢？你可能会发现 ML 正是适合你的语言，甚至可能选择在自己的商业项目中使用它。

本章是实践性的。书中有许多简短的 ML 示例。你可能会发现，在学习过程中输入示例很有帮助。你应该尽可能多地完成练习。到本章结束时，你应该能够在 ML 中编写简单的表达式和函数定义，并使用多种 ML 类型，包括元组和列表。

### 5.2 开始使用 ML 语言系统

你需要一个 ML 语言系统来尝试示例并解决练习。本书中的示例是使用 SML/NJ（新泽西标准 ML）制作的，这是一个优秀、免费、开源的 ML 语言系统。如果你是在有组织的课程中阅读本书，你的老师可能会给你在本地系统上运行 ML 的说明。如果没有，或者如果你想要自己的副本，你可以轻松地在自己的 Unix 或 Windows 系统上下载和安装 SML/NJ。本书的网站提供了下载 SML/NJ 的最新链接。

像大多数函数式语言系统一样，SML/NJ 以交互模式运行：它提示你输入一个表达式，你输入一个，它对你的表达式求值，它打印出值，然后整个循环重复。当我们第一次在我们的系统上运行 SML/NJ 时，它打印出以下内容：

```
Standard ML of New Jersey
-
```

连字符是它的提示符；它现在正在等待输入。下面，我们通过输入一个 ML 表达式，后跟一个分号，再后跟 Enter 键，添加到了会话中。（为了更易读，输入以粗体显示，以便与 ML 的输出区分开来。Enter 键不显示——默认每个输入行末尾都有。）

```
Standard ML of New Jersey
- 1 + 2 * 3;
val it = 7 : int
-
```

ML 已对表达式求值，打印了结果，并提示输入另一个表达式。

ML 的响应可能比你预期的更详细。当然，1+2*3 的值应该是 7，但 ML 打印的不止这些。首先，它还打印了类型（int）。正如我们将看到的，ML 试图为每个表达式推断类型。当然，任何人都能看出 1+2*3 的类型必须是什么，但 ML 的类型系统非常富有表现力，其类型推断异常强大。你可能会好奇为什么它打印 val it = 7 而不是仅仅打印 7。解释的一部分是，ML 维护一个名为 it 的变量，其值始终是最后输入的表达式的值。其余的解释将不得不等到我们了解更多关于 ML 的内容。

1. 它还在这一行打印版本号和构建日期信息。这在你的系统上可能不同。本书中的示例已在版本 110.70 上进行测试。

输入行末尾的分号非常重要。当你刚开始尝试 ML 时，很容易忘记它。如果你忘记了，会发生以下情况：

```
- 1 + 2 * 3
=
```

ML 假设你尚未完成要对其求值的表达式。（表达式可以占多行。）它用字符 = 提示进一步输入。最终，当输入以 ML 等待的分号结束时，ML 会对整个内容求值：

```
- 1 + 2 * 3
=
it
val it = 7 : int
-
```

### 5.3 常量

让我们先看看最简单的表达式——常量。下面的示例显示 ML 对一些数值常量求值。这些常量说明了两种数值类型，int 和 real。

```
- 1234;
val it = 1234 : int
- 123.4;
val it = 123.4 : real
```

整数和实数常量的语法是常规的，有一个重要的例外：ML 使用波浪号符号 (~) 作为求负运算符。因此，数字 -1 在 ML 中写为 ~1。

下一个示例显示 ML 常量 true 和 false，它们是 ML 的 bool 类型的两个值。

```
- true;
val it = true : bool
- false;
val it = false : bool
```





关于它们，没什么别的可说的，但现在是指出 ML 是区分大小写的好时机。对于布尔值 true，你必须写 true，而不是 TRUE 或 True 或其他任何东西。

现在来看一些字符串和字符（ML 类型 string 和 char）：

```
- "fred";
val it = "fred" : string
- "H";
val it = "H" : string
- #"H";
val it = #"H" : char
```

字符串常量，如 "fred"，用双引号括起来（即，前后各一个双引号字符——不是两个单引号字符！）。要在字符串内启用特殊字符，ML 支持与 Java 和 C 相同的转义序列；例如，\t 表示制表符，\n 表示换行符，或 \\" 表示在不结束字符串的情况下插入一个引号。如示例所示，单字符字符串常量和字符常量之间有区别。要获取字符常量，请在引号字符前加上 # 符号。

### 5.4 运算符

下一个示例展示了 ML 的基本算术运算符。

```
- ~ 1 + 2 - 3 * 4 div 5 mod 6;
val it = ~1 : int
- ~ 1.0 + 2.0 ~ 3.0 * 4.0 / 5.0;
val it = ~1.4 : real
```

整数二元运算符，包括加法（+）、减法（-）和乘法（*），都是标准的。对于整数除法，ML 提供了两个运算符，分别写作 div 和 mod。div 运算符计算整数商（忽略余数），而 mod 返回整数除法后的余数。与常量一样，ML 使用波浪号作为否定运算符。要习惯这一点需要一点练习，因为大多数语言都将减号符号既用作一元运算符（用于否定），也用作二元运算符（用于减法）。

对于实数，ML 使用相同的运算符，+、-、* 和 -。还有一个实数除法运算符（/）。对于字符串，有一个连接运算符（^）：

```
- "bibity" ^ "bobity" ^ "boo";
val it = "bibitybobityboo" : string
```

然后是排序比较运算符：小于（<）、大于（>）、小于或等于（<=）和大于或等于（>=）。它们可以应用于字符串、字符、整数或实数的对。

```
- 2 < 3;
val it = true : bool
- 1.0 <= 1.0;
val it = true : bool
- #"a" >= #"a";
val it = true : bool
- "abc" >= "abd";
val it = false : bool
```

应用于字符串时，比较测试字母顺序。由于 "abc" 在字典中会排在 "abd" 之前，表达式 "abc" >= "abd" 为假。

两个更基本的比较运算符是相等性测试（=）和不等性测试（<>）。ML 的一些（但不是全部）类型可以使用这些运算符进行相等或不等性测试；这些类型称为相等类型。迄今为止我们看到的所有类型都是相等类型，实数除外。在 ML 中，无法对实数进行相等性测试。原因是计算机中的大多数实数运算都会被舍入到计算机硬件的有限精度。由于这种舍入，在数学上应该产生相等值的两个计算，在计算机上通常会产生略有不同的值。这意味着，在任何编程语言中，比较两个实数以查看它们是否完全相等通常都是一个错误。在 ML 中，犯这个错误更加困难，因为 ML 不允许你直接比较实数的相等性。（如果你确实想这样做，仍然可以通过结合 <= 测试和 >= 测试来间接实现。）

对于布尔值，ML 有逻辑或（orelse）、逻辑与（andalso）和逻辑非（not）运算符。例如：

```
- 1 < 2 orelse 3 > 4;
val it = true : bool
- 1 < 2 andalso not (3 < 4);
val it = false : bool
```

如果第一个操作数足以决定结果，orelse 和 andalso 运算符不会求值第二个操作数。如果 orelse 的第一个操作数为 true，则整个结果为 true，因此 ML 不会费心去求值第二个操作数。这不仅仅是一种优化。编写一个程序来测试是否对两个操作数都进行求值很容易；只需让第二个操作数是求值会导致错误的东西，然后看看是否发生错误。

```
- true orelse 1 div 0 = 0;
val it = true : bool
```

求值表达式 1 div 0 应该会导致错误，但没有错误发生，因为该表达式未被求值。像这样的运算符称为短路运算符。（要准确地说，orelse 和 andalso 在 ML 中并不真正是运算符。它们只是关键字。所有真正的 ML 运算符都会对所有操作数求值。但为了保持简单，我们将继续称它们为运算符。）迄今为止看到的运算符都是左结合的，并分为以下六个优先级别：

![](img/59c71329d91531d37012d04b9ebf1704_91_0.png)

ML 还有其他运算符和优先级别，并允许程序定义新运算符并指定其优先级。但是，本书不需要任何其他运算符。

### 5.5 条件表达式

如果你最熟悉的语言是命令式语言，那么你可能已经熟悉 if-then 和 if-then-else 语句。但是，你可能没有使用过类似 ML 条件表达式的 if-then-else 表达式：

```
- if 1 < 2 then #"x" else #"y";
val it = #"x" : char
- if 1 > 2 then 34 else 56;
val it = 56 : int
- (if 1 < 2 then 34 else 56) + 1;
val it = 35 : int
```

条件表达式具有以下语法：

```
<conditional-expression> ::=
    if <expression> then <expression> else <expression>
```

if 部分中的 <expression> 必须具有 bool 类型，then 部分中的 <expression> 必须与 else 部分中的 <expression> 具有相同的类型。如果 if 部分中的 <expression> 为 true，则求值 then 部分中的 <expression> 并将其作为整个 <conditional-expression> 的值。否则，求值 else 部分中的 <expression> 并将其作为整个 <conditional-expression> 的值。与上面描述的 orelse 和 andalso 运算符一样，条件表达式是短路的。只求值实际需要的部分。

### 5.6 类型转换和函数应用

以下是 ML 中类型错误的示例：

```
- 1 * 2;
val it = 2 : int
- 1.0 * 2.0;
val it = 2.0 : real
- 1.0 * 2;
Error: operator and operand don't agree [literal]
  operator domain: real * real
  operand:         real * int
  in expression:
  1.0 * 2
```

前两个表达式求值正确。我们已经看到，* 运算符以及 + 和 - 等其他运算符作用于不同类型的对。当同一个运算符对不同类型的操作数工作方式不同时，它被称为重载。第 8 章将进一步讨论重载。+ 运算具有一个适用于 int 值对的定义和另一个适用于 real 值对的定义。但是，它没有适用于第一个操作数为 real 且第二个操作数为 int 的情况的定义，因此上面示例中的第三个表达式会导致类型错误。

在许多语言（包括 Java）中，像 1.0 * 2 这样的混合类型表达式会在乘法之前将整数操作数转换为实数，从而不出错地处理。ML 不这样工作。它具有预定义函数，程序可以使用这些函数将值从一种类型转换为另一种类型，但它从不自动执行此类转换。

以下是 ML 的一些预定义转换函数：

| Function | Parameter Type | Result Type | Notes |
| :--- | :--- | :--- | :--- |
| real | int | real | 将整数转换为实数。 |
| floor | real | int | 向下舍入。 |
| ceil | real | int | 向上舍入。 |
| round | real | int | 四舍五入到最接近的整数。 |
| trunc | real | int | 截断小数点后的部分，实际上是向零舍入。 |
| ord | char | int | 查找给定字符的 ASCII 码。 |
| chr | int | char | 查找具有给定 ASCII 码的字符。 |
| str | char | string | 将字符转换为单字符字符串。 |

（请注意，real 在 ML 中既用作预定义函数的名称，也用作类型的名称。）下一个示例展示了这些转换函数的工作情况。

```
- real (123);
val it = 123.0 : real
- floor (3.6);
val it = 3 : int
- floor 3.6;
val it = 3 : int
- str #"a";
val it = "a" : string
```

你是否注意到，在示例中间我们不再在函数参数周围使用括号了？在 ML 中调用函数，只需写出函数名，后跟其参数。你可以在名称、参数或两者周围写括号，但推荐的 ML 风格是避免使用括号。这是 ML 语法中一个重要且相当不寻常的地方。表达式 f (1)、(f) 1、(f) (1) 和 f 1 都具有相同的值——即函数 f 在用参数 1 调用时返回的值。

如果 ML 对函数应用的优先级和结合性不是你想要的，你可能需要在函数应用中使用括号。函数应用具有非常高的优先级，高于我们迄今看到的任何其他内容。例如，表达式 f a+1 是通过将 f 应用于 a，然后将 1 加到



结果。如果你想将 f 应用于值 a+1，必须使用括号来指明：f (a+1)。另外，函数应用是左结合的（原因在第 9 章会变得清晰）。所以，如果你想计算 f (g (1))，就必须这样写，或者至少写成 f (g 1)。表达式 f g 1 不会做同样的事情。

### 5.7 变量定义

The val keyword is used to define a new variable and bind it to a value.

```
- val x = 1 + 2 * 3;
val x = 7 : int
- x;
val it = 7 : int
- val y = if x = 7 then 1.0 else 2.0;
val y = 1.0 : real
```

Variable names defined with val should consist of a letter, followed by zero or more additional letters, digits, and/or underscores. As observed before, ML is case sensitive, so the variable x and the variable X are two different things.

You can use val to redefine an existing variable, giving it a new value and even a new type:

```
- val fred = 23;
val fred = 23 : int
- fred;
val it = 23 : int
- val fred = true;
val fred = true : bool
- fred;
val it = true : bool
```

It is not particularly useful to redefine variables like this, but it is mentioned here because val definitions do look a little like the assignment statements used in imperative languages. Do not be deceived. When you give a new definition of a variable, it does not assign a new value to the variable. It does not alter or overwrite the previous definition. It only adds a new definition on top of the previous one. When we get around to writing larger programs, this distinction becomes very important. Any part of the program that was using the old definition before you redefined it is still using the old definition afterwards. A new definition with val does not have side effects on other parts of the program.

We can now give the full answer to a question we skirted previously: when you type an expression into ML, why does it respond with a line beginning with val it =? The reason is that the ML language system actually expects keyboard input to be a series of definitions, such as `val` definitions. If you just type an expression `exp`, rather than a definition, as we have in most of the examples of this chapter, ML treats it as if you had typed `val it = exp`. This makes a new instance of a variable named `it` and binds it to the value of your expression. Thus, the variable always has the value of the last expression typed.

### 5.8 垃圾回收

Sometimes, for no apparent reason, the SML/NJ language system prints a line that looks like this:

```
GC #0.0.0.0.1.3: (0 ms)
```

If you have been trying the examples in this chapter, you may have seen a line like this in the middle of ML's normal output. This message is what SML/NJ says when it is performing garbage collection, reclaiming pieces of memory that are no longer being used. Chapter 14 discusses garbage collection further. Depending on your installation, you may or may not see these messages. If you do see them, you can just ignore them.

### 5.9 元组和列表

Most languages allow functions to be called with a list of parameters, such as `f (1, 2, 3)`. Putting `(1, 2, 3)` together in parentheses groups the parameters together into an ordered parameter list that is passed to the function. An ordered collection of values of different types is sometimes called a `tuple`. ML supports tuples in a more general way than most languages. It allows tuples as expressions anywhere, not just for parameter lists.

```
val barney = (1 + 2, 3.0 * 4.0, "brown");
val barney = (3,12.0,"brown") : int * real * string
- val point1 = ("red", (300, 200));
val point1 = ("red",(300,200)) : string * (int * int)
```

A tuple in ML is formed just by putting two or more expressions, separated by commas, inside parentheses. As the second expression above shows, tuples can even contain other tuples.

In the example above, the type of barney is reported by ML to be `int * real * string`. Obviously, the symbol `*` is not being used as a multiplication operator in this case. Instead, it is being used as a `type constructor`. Given any two ML types a and b, a * b is the ML type for tuples of two things, the first of type a and the second of type b. Parentheses are significant in tuple types; `string * (int * int)` is not the same as `(string * int) * int`, and neither is the same as `string * int * int`.

To extract the 1st element of a tuple v in ML, write the expression `#i v`. Tuple positions are numbered from left to right, starting with 1.

```
- #2 barney;
  val it = 12.0 : real
  - #1 (#2 point1);
  val it = 300 : int
```

One final observation about tuples: they can have any length greater than one, but there is no such thing as a tuple of one. If you write a single expression inside parentheses, like `(1+2)`, the parentheses just serve to group the operations in the usual way. No tuple is constructed.

In addition to tuples, ML has lists. One important difference between a tuple and a list is that all the elements of a list must be of the same type. Lists are formed using square brackets instead of parentheses. They can contain any number of elements.

```
- [1, 2, 3];
  val it = [1,2,3] : int list
  - [1.0, 2.0];
  val it = [1.0, 2.0] : real list
  - [true];
  val it = [true] : bool list
```

In the example above, the type of `[1, 2, 3]` is reported to be `int list`. Here, `list` is another type constructor. Given any ML type `a`, the type `a list` applies to lists of things of type `a`. Lists can contain any type of element, even tuples and other lists, as long as every element of the list has the same type.

```
- [(1, 2), (1, 3)];
  val it = [(1,2),(1,3)] : (int * int) list
  - [[1, 2, 3], [1, 2]];
  val it = [[1,2,3],[1,2]] : int list list
```

Is the difference between a tuple and a list clear? Consider the next example, which shows a tuple of three integers and a list of three integers.

```
- val x = (1, 2, 3);
  val x = (1,2,3) : int * int * int
  - val y = [1, 2, 3];
  val y = [1,2,3] : int list
```

The variable x is a tuple of three integers, and the variable y is a list of three integers. Note their different types as determined by ML. Although x and y look similar, the kinds of things you can do with them in ML are very different. In particular, a function that can take x as its parameter will apply only to tuples of three integers (values of type `int * int * int`). On the other hand, a function that can take y as its parameter will apply to all lists of integers—`int list` is the type of any list of integers, no matter what its length. The right choice depends on the problem being solved.

The empty list in ML can be written either as `nil` or just as `[]`. The empty list in ML has some slight peculiarities. Unlike with all other list constants, ML cannot tell the exact type of `[]`. Is it the empty list of integers? The empty list of strings?

```
- [];
val it = [] : 'a list
- nil;
val it = [] : 'a list
```

ML gives the type for the empty list as `'a list`. Names beginning with an apostrophe, like `'a` in this example, are type variables. A type variable stands for a type that is unknown. The type `'a list` might be translated into English as “a list of elements, type unknown.” A useful predefined function called `null` tests whether a list is empty:

```
- null [];
val it = true : bool
- null [1, 2, 3];
val it = false : bool
```

It is also possible to test whether a list is empty by comparing it for equality with the empty list, as in the expression `x = []`. But the function `null` is preferred for this, for reasons that will be described in the next section.

The `@` operator in ML is used to concatenate two lists, which of course must have the same type:

```
- [1, 2, 3] @ [4, 5, 6];
val it = [1,2,3,4,5,6] : int list
```

The `@` operator does for lists what the `^` operator does for strings. Both the parameters of `@` must be lists. The expression `1 @ [2, 3]` is incorrect. You would either have to write `[1] @ [2, 3]` or use a different operator, the `cons` operator, which is written as `::` (a double colon). Informally, you can think of the `cons` operator as gluing a new element onto the front of a list; for example, `1 :: [2, 3]` evaluates to the list `[1, 2, 3]`.

```
- val x = #"c" :: [];
```





```
- val x = [#"c"];
val x = [#"c"] : char list
- val y = [#"b", #"c"];
val y = [#"b", #"c"] : char list
- val z = [#"a", y];
val z = [#"a", [#"b", #"c"]] : char list
```

乍一看，@ 运算符似乎比 cons 运算符更有用。事实上，cons 运算符使用得更频繁。这有两个原因。首先，它可以自然地用于一次构造一个元素的列表的递归函数中。其次，它更高效（如第 21 章所示）。有不少语言提供类似 :: 的运算符来构造列表。这种运算符最早是在 Lisp 语言中引入的，在那里它被称为 cons（construct 的缩写）。这个名称已经变得通用，现在任何类似 ML 的 :: 的运算符都被称为 cons 运算符。³

与 ML 中大多数运算符不同，cons 运算符是右结合的。事实证明，这是该操作最自然的结合性。例如，你会期望 1 :: 2 :: 3 :: [1] 求值为列表 [1, 2, 3]，而它确实如此。如果 :: 是左结合的，1 :: 2 :: 3 :: [1] 将是一个错误，因为最左边的 1 :: 2 的第二个操作数甚至不是列表。

用于提取列表部分的两个重要函数是 hd 和 tl（它们是 head 和 tail 的缩写）。

```
- val z = 1 :: 2 :: 3 :: [] ;
val z = [1,2,3] : int list
- hd z;
val it = 1 : int
- tl z;
val it = [2,3] : int list
- tl (tl z);
val it = [3] : int list
- tl (tl (tl z));
val it = [] : int list
```

如你所见，hd 函数返回列表的第一个元素，tl 函数返回第一个元素之后的列表剩余部分。尝试计算空列表的 hd 或 tl 是错误的。

虽然 ML 中的字符串与字符列表不同，但它们显然有很多共同点。explode 函数将 string 类型的值转换为 char 列表，implode 函数则执行相反的转换。

3. 经过持续接触，许多人发现自己会将 cons 当作动词使用——将某物 cons 到列表上意味着将其附加到前面，而 cons 一个列表意味着通过一次将东西 cons 到它上面来构建列表。

### 5.10 函数定义

到目前为止，ML 语言系统看起来像一个计算器；你输入内容，它对其求值。接下来的 ML 部分是使其更像编程语言而不那么像计算器的第一步。要在 ML 中定义新函数，你需要给出一个 fun 定义，如下所示：

```
fun firstChar s = hd (explode s);
val firstChar = fn : string -> char
- firstChar "abc";
val it = #"a" : char
```

这个函数 firstChar 接受一个字符串参数并返回其第一个字符。fun 定义的语法非常简单：

```
<fun-def> ::= fun <function-name> <parameter> = <expression> ;
```

<function-name> 是正在定义的函数的名称。它可以是任何合法的 ML 名称。最简单的 <parameter> 只是一个变量名，如 firstChar 示例所示。<expression> 是任何 ML 表达式。<expression> 的值是函数返回的值。（这是 ML 中函数定义合法语法的一个子集。第 7 章将进一步讨论此问题。）

请注意，ML 在无需告知的情况下自行推断出了 firstChar 的类型，就像它一贯对表达式所做的那样。该类型 string -> char 描述的是接受字符串参数并返回字符结果的函数。ML 知道参数 s 必须是字符串，因为 explode 函数被应用于它，并且它知道结果必须是字符，因为 hd 在应用于字符列表时返回的就是字符。

-> 符号是另一个类型构造符，如同 * 和 list。给定任意两种类型 a 和 b，a -> b 是接受类型 a（定义域类型）的参数并返回类型 b（值域类型）结果的函数的类型。

要编写接受多个输入值的函数，可以使用元组参数。例如，这里有一个返回两个整数值整数商的函数：

```
- fun quot(a, b) = a div b;
val quot = fn : int * int -> int
- quot (6, 2);
val it = 3 : int
```

它看起来像许多其他语言中常见的参数列表，但请记住，ML 处理元组值的方式要通用得多。考虑这个示例：

```
- val pair = (6, 2);
val pair = (6,2) : int * int
- quot pair;
val it = 3 : int
```

在这里，我们将变量 pair 定义为元组 (6, 2)，然后调用函数 quot 并传递该元组。这表明函数调用中的参数列表并无特殊之处。它们只是元组。每个 ML 函数都只接受一个参数——该参数可以是元组，但无论你是在调用函数时构建元组（如 quot (6, 2)），还是传递已经构建好的元组（如 quot pair），对 ML 来说都没有区别。

你已经学习了足够的 ML 来使用函数完成大量工作。例如，这里有一个计算非负整数阶乘的函数：

```
- fun fact n =
= if n = 0 then 1
= else n * fact(n - 1);
val fact = fn : int -> int
- fact 5;
val it = 120 : int
```

请注意，定义跨越了多行。像大多数现代语言一样，ML 不在意换行符出现在哪里。它们仅存在是为了使函数定义更易读。我们本可以把整个定义放在一行上。

前一个示例是递归函数定义。fact 函数有一个基础情况（if n = 0 then 1），它说明对最小合法输入应返回什么值。它还有一个递归情况（else n * fact (n - 1)），在该情况下函数调用自身，但使用更接近基础情况的值。在 ML 和其他函数式语言中，递归的使用比大多数命令式语言要频繁得多。命令式语言大量使用迭代：while 循环、for 循环等等。函数式语言大量使用递归。在 ML 中编写迭代函数是可能的，但很少这样做。本书完全不会使用 ML 的迭代结构。

下一个函数将列表中所有元素相加：

```
- fun listsum x =
= if null x then 0
= else hd x + listsum(tl x);
val listsum = fn : int list -> int
- listsum [1, 2, 3, 4, 5];
val it = 15 : int
```

listsum 函数定义说明了 ML 中递归函数的一种常见模式。当列表为空时适用基础情况，而递归调用传递列表的 tl。这样一来，listsum 先用 x 调用，然后递归地用 tl x 调用，接着用 tl (tl x) 调用，一直到空列表。这样 listsum 就有机会查看列表的每个元素（使用 hd x）。每当你编写需要对列表每个元素执行某个操作的函数时，都可以考虑这种模式。

ML 中一个有用的预定义函数是 length 函数，它计算列表的长度。下一个示例展示了其实现：

```
- fun length x =
= if null x then 0
= else 1 + length (tl x);
val length = fn : 'a list -> int
- length [true, false, true];
- length [4.0, 3.0, 2.0, 1.0];
val it = 4 : int
```

关于这个函数定义的一个有趣之处是 ML 为其推断的类型：'a list -> int。如前所示，'a 是一个类型变量。length 的输入是未知类型元素的列表。这是一个多态函数的示例——它允许不同类型的参数。我们不必为每种列表类型编写专门的长度计算函数，一个用于布尔列表，另一个用于实数列表，等等。这个 length 函数适用于所有类型的列表。ML 函数通常最终会变成多态的。使它们变成多态并没有什么特殊技巧。这个示例不需要使用任何特殊语法。ML 只是以通常的方式推断出了类型。

现在我们可以回答前一节提出的问题：为什么应该使用测试 null x 而不是 x = []。请看如果 length 使用测试 x = [] 定义会发生什么：

```
- fun badlength x =
= if x = [] then 0
= else 1 + badlength (tl x);
val badlength = fn : 'a list -> int
- badlength [true, false, true];
```





```ml
val it = 3 : int
- badlength [4.0, 3.0, 2.0, 1.0];
Error: operator and operand don't agree
[equality type required]
```

ML 为 badlength 推导的类型是 ''a list -> int。这与 length 的类型有一点区别——多了一个关键的双引号。以双引号开头的类型变量，如 ''a，仅限于可相等性测试的类型。badlength 函数适用于大多数类型的列表，但不适用于实数列表，因为实数无法进行相等性测试。问题的根源在于测试 x = []。正因为这个测试，ML 采用了 x 的元素必须可相等性测试的限制。这就是为什么你应该使用 null x 而不是 x = []；它避免了这种不必要的类型限制。

让我们再看一个 ML 中递归函数的示例。这个函数用于反转列表。

```ml
- fun reverse L =
= if null L then nil
= else reverse(tl L) @ [hd L];
val reverse = fn : 'a list -> 'a list
- reverse [1, 2, 3];
val it = [3,2,1] : int list
```

用英语来说，这个函数定义可能会这样表述：“空列表的逆序是空列表，而任何其他列表的逆序是将第一个元素追加到其余部分逆序后得到的列表。” 用英语来说也并不更容易理解，对吧？

### 5.11 ML 类型和类型注解

到目前为止，我们已经见过 ML 类型 int、real、bool、char 和 string。我们还见过三个类型构造符：* 用于构造元组类型，list 用于构造列表类型，-> 用于构造函数类型。

当这三个类型构造符组合成更复杂的类型时，list 具有最高优先级，而 -> 具有最低优先级。例如，类型 int * int list 与 int * (int list) 相同——即第一个元素是整数、第二个元素是整数列表的对类型。整数对列表的类型必须写成 (int * int) list，使用括号来克服 list 类型构造符的较高优先级。

ML 已经发现并写出了所有类型，因此学习如何自己编写它们可能看起来是浪费时间。但实际上，知道如何做到这一点很重要，因为你偶尔需要在 ML 程序中编写 ML 类型。有时 ML 的类型推断需要一点帮助，类型注解是必需的。考虑这个函数：

```ml
- fun prod(a, b) = a * b;
   val prod = fn : int * int -> int
```

ML 是如何为这个函数确定类型 int * int -> int 的？为什么不是 real * real -> real？乘两个实数的函数难道不应该写得完全一样吗？

ML 对 prod 中 a 和 b 的类型一无所知，只知道对它们应用了 * 运算符。* 运算符可以应用于整数或实数。当没有其他线索时，ML 使用 * 的默认类型，即 int * int -> int。（+ 和 - 运算符也是如此。）如果你想定义 prod 使其适用于实数，你必须给 ML 一个更明确的线索：一个类型注解。以下是一种做法：

```ml
- fun prod(a:real, b:real) : real = a * b;
   val prod = fn : real * real -> real
```

类型注解只是一个冒号后跟一个 ML 类型。上面的示例有三个类型注解，用于确定 a、b 和返回值的类型。

与大多数语言不同，ML 允许在任何变量或表达式后使用类型注解。例如，我们可以给 ML 以下任意一个替代子句：

- `fun prod(a, b) : real = a * b;`
- `fun prod(a : real, b) = a * b;`
- `fun prod(a, b : real) = a * b;`
- `fun prod(a, b) = (a : real) * b;`
- `fun prod(a, b) = a * b : real;`
- `fun prod(a, b) = (a * b) : real;`
- `fun prod((a, b) : real * real) = a * b;`

这些都可以正常工作并完成相同的事情。任何地方的一个提示都足以帮助 ML 决定类型。但是，尽管 ML 对这些都一视同仁，原始示例可能是最好的，因为它最易读。事实上，增强可读性可能是使用 ML 类型注解的主要原因。ML 通常可以在没有帮助的情况下推断出类型，但人类读者会感激他或她能得到的所有帮助！本书谨慎使用类型注解。这之所以足够，仅仅是因为示例较小并在文本中有所描述。对于较大的 ML 项目，更成熟的 ML 编程风格会更多地使用类型注解。许多 ML 程序员为每个 fun 定义提供类型注解，如上面的示例所示。有些 ML 编程风格更进一步，在代码中的变量定义处也提供类型注解。

### 5.12 结论

本章讨论了 ML 语言。介绍了语言的以下部分：

- ML 类型 int、real、bool、char 和 string 以及如何编写每种类型的常量。
- ML 运算符 ~、+、-、*、/、div、mod、/、^、:、@、<>, <、>、>=、=、<>, <>, not、andalso 和 orelse。
- 条件表达式。
- 函数应用。
- 预定义函数 real、floor、ceil、round、trunc、chr、ord、str、hd、tl、explode、implode 和 null。
- 使用 val 定义新的变量绑定。
- 使用 (x, y, ..., z) 构造元组，并使用 #n 进行选择。
- 使用 [x, y, ..., z] 构造列表。
- 类型构造符 *、list 和 ->。
- 使用 fun 定义函数，包括以元组作为参数、多态函数和递归函数。
- 类型注解。

这些 ML 内容足以完成接下来的练习。

## 练习

在本章中，我们一直以交互模式使用 SML/NJ 语言系统。对于较长的示例，将函数定义存储在文件中更合理。一旦创建了包含定义的文件，就可以使用预定义的 use 函数将其加载到 ML 会话中。例如，如果你在当前目录中创建了一个名为 assign1.sml 的文件，可以运行 ML 语言系统并在提示符后键入 use "assign1.sml";。ML 语言系统将读取文件的内容，就像你逐行输入一样。use 完成后，你可以继续输入交互式 ML 表达式，例如，测试文件中定义的函数。

- **练习 1** 编写一个类型为 int -> int 的函数 cube，返回其参数的立方。
- **练习 2** 编写一个类型为 real -> real 的函数 cuber，返回其参数的立方。
- **练习 3** 编写一个类型为 'a list -> 'a 的函数 fourth，返回列表的第四个元素。你的函数对少于四个元素的列表无需表现良好。
- **练习 4** 编写一个类型为 int * int * int -> int 的函数 min3，返回三个整数中的最小值。
- **练习 5** 编写一个类型为 'a * 'b * 'c -> 'a * 'c 的函数 red3，通过删除第二个元素将三元组转换为二元组。
- **练习 6** 编写一个类型为 string -> char 的函数 thirds，返回字符串的第三个字符。你的函数对长度小于 3 的字符串无需表现良好。
- **练习 7** 编写一个类型为 'a list -> 'a list 的函数 cycle1，其输出列表与输入列表相同，但将列表的第一个元素移到末尾。例如，cycle1 [1,2,3,4] 应返回 [2,3,4,1]。
- **练习 8** 编写一个类型为 real * real * real -> real list 的函数 sort3，返回三个实数的列表，按升序排列，最小的在前。
- **练习 9** 编写一个类型为 'a list -> 'a list 的函数 del3，其输出列表与输入列表相同，但删除第三个元素。你的函数对长度小于 3 的列表无需表现良好。
- **练习 10** 编写一个类型为 int -> int 的函数 sqsum，接受一个非负整数 n 并返回 0 到 n 之间所有整数的平方和。你的函数对小于零的输入无需表现良好。
- **练习 11** 编写一个类型为 'a list * int -> 'a list 的函数 cycle，接受一个列表和一个整数 n 作为输入，返回相同的列表，但将第一个元素循环移到列表末尾 n 次。（使用之前练习中的 cycle1 函数。）例如，cycle ([1,2,3,4,5,6],2) 应返回列表 [3,4,5,6,1,2]。





Exercise 12 编写一个类型为 real * int -> real 的函数 pow，用于将实数提升到整数幂。如果整数幂为负数，你的函数无需表现良好。

Exercise 13 编写一个类型为 int list -> int 的函数 max，返回整数列表中最大的元素。如果列表为空，你的函数无需表现良好。提示：编写一个辅助函数 maxhelper，其第二个参数为目前为止看到的最大元素。然后你可以通过定义 fun max x = maxhelper (tl x, hd x) 来完成此练习；

Exercise 14 编写一个类型为 int -> bool 的函数 isPrime，当且仅当其整数参数为质数时返回 true。如果参数为负数，你的函数无需表现良好。

Exercise 15 编写一个类型为 'a list * ('a -> bool) -> 'a list 的函数 select，它接受一个列表和一个函数 f 作为参数。你的函数应该将 f 应用于列表的每个元素，并返回一个新列表，其中仅包含原列表中 f 返回 true 的那些元素。（新列表中的元素可以按任意顺序给出。）例如，求值 select ( [1,2,3,4,5,6,7,8,9,10] , isPrime) 应该得到类似 [7,5,3,2] 的列表。这是高阶函数的一个示例，因为它将另一个函数作为参数。我们将在第 9 章中详细了解高阶函数。

## 进一步阅读

这是一本帮助你深入了解 ML 的好书：

Ullman, Jeffrey D. Elements of ML Programming. Upper Saddle River, NJ: Prentice Hall, 1998.

它涵盖了本章中看到的基础知识、后续章节中将看到的更高级内容，以及没有时间讨论的更高级内容。

## 第 6 章
## 类型

### 6.1 简介

你在编写的每个程序中都使用了类型。即使不知道你使用过哪些语言，也可以相当有把握地做出这一说法，因为无论以何种方式，类型在几乎所有编程语言中都很重要。1 你至少非常熟悉一个类型系统：你最常使用的编程语言的类型系统。你可能对其基本类型规则以及违反这些规则所导致的错误类型非常熟悉。简而言之，你已经对类型有了大量具体的知识。

本章以更抽象的方式探讨类型。

1. 当然有例外，但不多。如果一种语言在某些值上有无意义的操作（例如对实数进行实数加法），在其他值上也有无意义的操作（例如对实数进行整数加法），那么类型就是图景的一部分。该描述涵盖了几乎所有现代高级语言；它甚至涵盖了现代处理器的大多数机器语言，这些语言对不同类型的操作数有单独的算术指令。只有在所有操作对所有值都有意义的语言才可被视为无类型；BCPL（Java 的祖先）便是一个例子。

本章的两个主要部分探讨两个基本问题：什么是类型，类型用于什么？为了探讨什么是类型，6.2 节展示了一个类型的动物园，即对不同编程语言中许多不同类型的导览，围绕编程语言类型与数学集合之间有趣的联系组织。为了探讨类型用于什么，6.3 节概述了现代编程语言中使用类型的许多方式。

### 6.2 类型的动物园

存在许多不同的编程语言（而且每分钟都诞生一种新语言！），每种语言中都使用许多不同的类型。类型如同地球上的野兽般多种多样，试图研究所有类型都是一项枯燥的工作。

本节仅展示几个有趣的样本，仅使用几种不同语言中的示例。这里的组织原则是编程语言类型与数学集合之间有趣的联系。数学中几乎每种构造集合的方式，在某些编程语言中都作为构造类型的方式出现。

### 类型即集合

本章中最重要的五个词是：“类型即集合。”当你声明一个变量具有某种类型时，你是在说该变量可以取的值是某个集合的元素。例如，考虑 Java 语言中的这个定义：

```
int n;
```

即使你不了解 Java，也可能会猜到变量 n 不能取诸如字符串“Hello there”或实数 3.14 这样的值。该定义说明 n 只能取自某个集合的值——int 集合，它有点像数学中的整数集合（但不完全相同，如下所示）。

类型是一组值的集合。该集合的所有元素共享一种常见的表示：它们以相同的方式编码在计算机内存中。例如，int 集合的所有元素可能使用 32 位二进制编码表示，而 char 集合的所有元素可能使用 8 位 ASCII 编码表示。

类型的所有元素还共享另一件事：语言为它们支持的操作集合。例如，在 ML 中（如同许多语言），减去任意两个 int 值是合法的，但减去两个字符串值是不合法的。减法对 int 类型的所有值对都受支持。

在下一节中我们将考察一些常见类型时，不仅会查看每种类型的值集合，还会查看其表示和受支持的操作集合。

### 原始类型与构造类型

每个类型系统都从原始类型开始，例如 ML 的 int 和 real。此外，现代语言为程序员提供了一种方式，以原始类型为基础定义构造类型。

> 程序可以使用但无法自行定义的任何类型都是该语言中的原始类型。程序可以自行定义的任何类型（使用原始类型）都是构造类型。

例如，以下是 ML 中名为 intpair 的新 ML 类型的定义：

```
type intpair = int * int;
```

这定义了一个构造类型，即 int 值对的集合。一旦 ML 语言系统处理了此定义，它就会将 intpair 识别为合法的类型名。另一方面，int 是 ML 的原始类型。ML 程序不可能为 int 类型制作出像原始类型一样工作的自定义定义。

通常，语言中的预定义类型是原始类型，但并非总是如此。例如，在 ML 中，有预定义类型 bool。ML 程序使用 bool 而无需为其提供定义。但它不被视为 ML 的原始类型，因为 ML 程序可以为其自身定义一个与预定义 bool 完全相同的类型（第 11 章展示了如何做到这一点）。上述构造类型的定义为此提供了一个漏洞。程序可以自行定义的类型是构造类型，即使程序被允许假设该定义已经给出。

每种编程语言的定义都描述了该语言的原始类型。在某些情况下，定义确切说明了每种原始类型的集合必须是什么。在其他情况下，定义留出了一些余地，以便不同的实现可以选择不同的集合。

作为第一种语言的示例，考虑 Java。显示包含 Java 程序的网页的浏览器应产生与另一个浏览器相同的结果，无论是哪个浏览器以及运行在什么样的计算机上。Java 的设计者希望定义该语言，使 Java 程序在不同平台上运行完全相同。为了帮助实现这一点，Java 语言定义确切说明了每种原始类型的集合必须是什么。例如，int 必须始终是可以使用 32 位有符号字表示的所有整数的集合；即介于 -2^31 和 2^31-1 之间（包含）的整数集合。2

ML 和 C 是允许不同实现以不同方式定义原始类型的语言。这样做的一个原因是允许不同的编译器为不同处理器生成高效的机器语言代码。针对 64 位处理器的 C 编译器可能会选择一个大的 int 集合以匹配较大的字长，而针对 32 位处理器的 C 编译器可能会选择一个较小的 int 集合以匹配较小的字长。当然，这种差异对程序是可见的；编写一个仅在具有特定字长的机器上工作的 C 程序实在太容易了。为了帮助程序员编写可移植程序，API 通常提供一种方式让程序找出原始类型的确切定义。在 C 环境中，名为 limits.h 的标准头文件定义了 INT_MIN 和 INT_MAX 等常量。在 ML 中，程序可以检查 Int.minInt 和 Int.maxInt 的值。（ML 中的 int 类型甚至可能实现为支持无界范围的整数，仅受可用内存限制。在这种情况下，Int.maxInt 的值为 NONE，因为没有预定义的最大 int。）

由于一种语言通常只有相对较少的原始类型，一个庞大且富有表现力的类型系统必须使用构造类型来构建。下面讨论的所有类型都是构造类型。大多数现代语言都有一组足够富有表现力的类型构造子，可以构造无限多个类型。

### 枚举

在数学中，构造集合的最简单方法是显式列出其所有元素。例如，如果我们想要 1 到 5 的数字集合，可以直接写 [1,2,3,4,5]。或者，如果我们想要原色集合，可以直接写 {red, green, blue}。同样，许多编程语言允许程序员通过列出类型的所有元素来定义称为枚举的新类型。以下是一些示例（按 C、Ada、Pascal 和 ML 的顺序）：

```
enum coin {penny, nickel, dime, quarter};
type GENDER is (MALE, FEMALE);
type primaryColors = (red, green, blue);
datatype day = M | Tu | W | Th | F | Sa | Su;
```

2. Java 程序在不同平台上应显示相同，但这一想法臭名昭著地难以实现甚至难以接近。这不仅仅是制定严格语言定义的问题。更深层的困难在于使众多应用程序编程接口在不同平台上以相同的方式工作。





在每种情况下，代码片段一次性进行多个定义。它定义新的命名常量（如 nickel）并将新类型定义为这些常量的集合（如 coin）。

枚举的元素如何表示？最常见的方法是为每个元素使用不同的整数：penny = 0，nickel = 1，dime = 2，依此类推。有些语言将此表示暴露给程序员，而有些则隐藏它。

Pascal 是一种暴露部分整数表示的语言。在 Pascal 中，枚举具有足够的整数类似属性，可以用作 for 循环的索引。这段 Pascal 代码三次调用过程 P，分别传递原色 red、green 和 blue：

```
for C := red to blue do P(C)
```

将这种方法推向极端的语言是 C。在 C 中，枚举的元素被视为 int 类型的常量。因此，编写表达式 penny+nickel 是合法的。按当前定义这样做意义不大（penny+nickel 将求值为 0+1 = 1），但 C 甚至允许程序员指定用于表示枚举中每个元素的整数：

```
enum coin {penny=1, nickel=5, dime=10, quarter=25};
```

ML 走向了另一个极端，完全隐藏实现。在 ML 中，你对枚举元素能做的几乎只有测试它们是否相等。例如，使用上面的定义，这个函数判断给定的一天是否是周末：

```
fun isWeekend x = (x = Sa orelse x = Su);
```

由于不支持除相等性测试以外的任何操作，程序无法得知元素是如何表示的。

Java 使用与 C 类似的语法支持枚举，但采用非常不同的实现。符合其面向对象设计，Java 将枚举实现为类，并将枚举的每个元素实现为该类的对象。我们将在后续章节中了解更多关于对象和类的内容。

### 元组

两个集合 A 和 B 的笛卡尔积，写作 A x B，是所有对的集合，其中对的第一个元素来自集合 A，第二个元素来自集合 B。例如，

[1,2]x[r,g,b]=[(1,r),(2,r),(1,g),(2,g),(1,b),(2,b)]

通过重复应用，我们可以生成不仅是对，还有三元组、四元组，以及一般的 n 元组。

少数几种语言具有简单的元组类型。以下是 ML 中元组类型的示例：

```ml
type irpair = int * real;
```

这定义了一个新类型 irpair，它由一对值组成，第一个是 int，第二个是 real。

许多其他语言支持带有命名组件的元组。这些类型更常被称为记录或结构类型。以下是 C 中定义的记录类型示例，接着是 ML 中定义的类似记录类型：

```c
struct complex {
  double rp;
  double ip;
};
```

```ml
type complex = {
  rp : real,
  ip : real
}
```

此记录类型使用两个实数表示一个复数，一个用于实部，一个用于虚部。这些记录类型与纯元组的唯一区别是，在记录类型中每个元素都有一个名称。对于具有组件值的值类型，如元组、记录、数组、字符串和列表，称为聚合类型。对于不是由较小组件值构建的值类型，如原始类型和枚举，称为标量类型。

元组类型的一种自然表示方式是将元组元素的表示在内存中并排放置。但这引发了一系列关于表示的进一步问题。元素按什么顺序放置？它们之间是否有间隙（也许是为了出于效率原因将元素对齐到字边界）？程序员可见的是其中任何部分还是全部？

如你可能已经猜到的，ML 向程序员隐藏了元组的表示。对元组允许的唯一操作（比较两个元组是否相等除外）是提取元素。如果是纯元组，此提取按编号进行：

```ml
fun getFirstPart (x : irpair) = #1 x;
```

或者如果是记录，则按名称提取：

```ml
fun getip (x : complex) = #ip x;
```

因此，ML 程序所能观察到的只是，构建元组时放入的值在提取元素时又会出来。ML 程序无法得知元组在内存中是如何表示的。

C 程序可以确切地知道元组是如何表示的。C 语言标准仔细定义了表示中哪些部分在所有 C 系统中必须相同，哪些部分在不同实现中可以不同。例如，标准要求所有 C 实现按声明顺序将记录的元素放在内存中（位字段除外），并将第一个元素放在记录开头，其前没有间隙。但是，元素之间可能存在实现相关的间隙，位字段的布局完全取决于实现。

### 数组、字符串和列表

集合 A^n 是所有长度为 n、每个位置都有来自 A 的元素的向量的集合。集合 A* 是所有任意长度、每个位置都有来自 A 的元素的向量的集合。这些向量集合只是前面已考虑的元组集合的进一步示例——A* 只是写 A x A x ... x A（n 次笛卡尔积）的另一种方式——但它们值得花更多时间，因为相应的数组类型尤为重要。向量集合在理论上是一个简单的想法，但它导致了编程语言类型的惊人多样性。几乎所有语言都支持某种数组类型，但细节因语言而异。

例如，考虑数组索引。Java 像之前的 C 一样，始终使用整数索引 0 到 n-1 来索引 n 个元素的数组。a[0] 将引用数组 a 的第一个元素。ML 是另一种从零开始使用整数索引的语言（尽管数组类型在 ML 程序中很少使用，在本书的 ML 程序中根本不使用）。

其他一些语言允许更大的灵活性。在 Pascal 及其许多后代语言中，数组可以使用多种类型进行索引，包括整数、字符、枚举和子范围，低索引和高索引由程序员选择。例如，一个想要为字母表中的每个字母保留一个计数器的 Pascal 程序可能会使用这样的定义：

```
type
  LetterCount = array['a'..'z'] of Integer;
var
  Counts: LetterCount;
```

类型 `LetterCount` 是使用小写字母 `a` 到 `z` 索引的 26 个整数数组的集合。变量 `Counts` 是该类型的数组。`Counts['a']` 将访问字母 `a` 的计数。

索引问题只是数组基本概念的众多变体之一。数组类型是否仅包含特定大小的数组（如 Pascal 和集合 A^n 中），还是包含所有大小的数组（如 Java 和集合 A* 中）？除了索引，数组还支持哪些其他操作？特别是，对数组值支持的操作是否包括重新设置维数，使其变大或变小？是否存在单独的、也许是原始的字符串类型，它不同于字符数组？是否存在单独的、也许是原始的列表类型？数组可以有多个维度吗，维度数量有任何限制吗？数组元素本身可以是数组吗，数组的数组与二维数组不同吗？元素在内存中按什么顺序放置，尤其是对于高维数组？数组类型有多少种不同的实现，就有多少个对上述问题的答案。

### 联合

两个集合 A 和 B 的并集，写作 A ∪ B，是所有在 A 或 B（或两者）中的元素的集合。两个类型的并集是一个同样自然的想法，出现在许多不同的编程语言中。以下是 C 中名为 `element` 的联合类型，它可以是整数或实数：

```
union element {
    int i;
    float f;
};
```

这是 ML 中的相关联合类型：

```
datatype element =
    I of int |
    F of real;
```

类型的并集比集合的并集更复杂。我们仍然需要考虑类型将如何表示以及将支持哪些操作。

假设，如上面的示例所示，我们有一个可以是整数或实数的值。我们如何表示它？当然，如果它是整数，我们可以使用整数表示；如果它是实数，可以使用实数表示。C 语言就是这样做的。联合有足够的内存空间来容纳整数或实数，以较大者为准。这种方法的一个缺点是，通过查看类型 `element` 的值，无法判断它应该是整数还是实数；它只是一块内存，可能



作为整数具有合法解释，并作为（完全不同的）实数具有合法解释。考虑使用 `element` 类型的此 C 示例：

```
union element e;
e.i = 100;
float x = e.f;
```

在这里，联合变量 e 保存整数值 100，而实数变量 x 的最终值将是将整数 100 的内存表示当作实数的内存表示来处理的结果。（这取决于机器，但它几乎肯定不是实数 100.0。）这种类型更改通常是编程错误，但 C 允许这样做。它总有可能不是错误。也许程序员有充分的理由，想看看如果将整数 100 解释为实数，它是什么样子。有些人珍视 C 的宽容性。

其他人更喜欢在类型方面更严格的语言，以便在编译时捕获更多错误。ML 说明了表示联合的一种更严格的方法。在此示例中，ML `element` 类型的每个值都携带其内部类型，因此 ML 可以在运行时判断它是整数还是实数。此外，在 ML 程序中，任何使用类型 `element` 值的地方都必须说明如果该值是整数 _且_ 如果它是实数时该怎么做。因此，在运行时无法将它们混淆。此函数从 `element` 中提取实数值：

```
fun getReal (F x) = x
  | getReal (I x) = real x;
```

请注意，我们必须说明如果参数是整数元素，则应返回什么实数值。省略此项会导致 ML 语言系统发出警告消息。

另一种有趣的方法，也是 C 和 ML 两极之间的一种中间方式，是多种语言（包括 Ada 和 Modula-2）支持的 _有判别联合_。其思想是将联合作为包含枚举的记录的一部分来支持。枚举字段的值决定联合部分的内部类型。以下是 Ada 中的示例：

```
type DEVICE is (PRINTER, DISK);

type PERIPHERAL(Unit: DEVICE) is
  record
    HoursWorking: INTEGER;
    case Unit is
      when PRINTER =>
        Line_count: INTEGER;
      when DISK =>
        Cylinder: INTEGER;
        Track: INTEGER;
    end case;
  end record;
```

第一个定义创建名为 DEVICE 的枚举类型，第二个创建名为 PERIPHERAL 的记录类型。PERIPHERAL 包含一个名为 Unit 的成员，类型为 DEVICE。Unit 的值决定记录其余部分中存在哪些联合元素。这比 C 的方法稍微安全一些，因为语言系统可以检查，在使用任何联合字段时，枚举的值是否适合该用途。

### 子类型

构造集合的另一种方法是指定现有集合的某个子集。同样，某些语言允许定义子类型，其元素是某个现有类型元素的子集。Pascal 有一种称为子范围的专门子类型。例如，此 Pascal 片段将 digit 定义为整数的子集：

```
type digit = 0..9;
```

Ada 支持一种更通用的子类型。回顾之前的 Ada 记录类型 PERIPHERAL 的定义。它是有判别联合的一个示例，并且根据相关外设是打印机还是磁盘，可以具有不同的字段。因此，集合 PERIPHERAL 包含一些打印机和一些磁盘。使用子类型，我们可以定义一个仅包含打印机的 PERIPHERAL 的类型，如下所示：

```
subtype PRINTER_UNIT is PERIPHERAL (PRINTER);
```

Lisp 支持一种通用的子类型，允许任何 Lisp 函数充当选择子类型成员的谓词。例如：

```
(declare (type (and integer (satisfies evenp)) x))
```

这将变量 x 声明为偶数整数。它说 x 的类型是 integer 的子类型，仅包括整数集合中使函数 evenp 返回 true 的那些元素。

表示子类型的一种明显方法是使用与超类型相同的表示。但也可以为子类型优化表示。例如，Pascal 类型 digit 可以放入一个字节中，而 Ada 类型 PRINTER_UNIT 不需要为仅适用于磁盘的字段预留空间。（它甚至可能不需要存储 Unit 字段，因为该字段必须始终具有值 PRINTER。）

子类型允许的操作通常包括超类型允许的所有操作。此外，还可以定义仅对子类型有意义的进一步操作。例如，如果一个整数是数字之一，则可以将其转换为单个字符。因此，在 Pascal 中我们可以定义一个新函数，如下所示：

```
function toChar(X: Digit) : Char;
```

这是一个重要的小思考：子类型是值的子集，但可以支持操作的 *超集*。这是面向对象语言的一个关键思想。在面向对象语言中，类就像一种构造类型，既包含数据也包含对该数据的操作，并将它们捆绑在一起。子类是一种子类型。它包括超类类型对象的子集，但支持操作的超集。我们将从第 13 章开始了解更多关于面向对象语言的内容。

### 函数类型

对于任意两个集合 A 和 B，数学符号 A -> B 指的是所有函数的集合，这些函数的输入来自集合 A（函数的 *定义域*），输出来自集合 B（函数的 *值域*）。大多数编程语言都有类似的函数类型概念，即指定函数定义域和值域的类型。以下 C 示例声明了一个函数，其输入是一对字符，输出是一个单个整数：

```
int f(char a, char b) {
 return a==b;
 }
```

请注意，函数 f 的定义域实际上是一对。C 通常不支持这种纯元组类型，但像许多语言一样，它在参数列表的特殊情况下确实依赖它们。

以下是 ML 中的类似示例：

```
fun f (a : char, b : char) = (a = b);
```

ML 为该函数推断的类型是 char * char -> bool。这个类型几乎与数学函数类型完全一样——即输入为一对字符、输出为布尔值的函数集合。

语言在支持的函数操作种类（超出简单函数调用）方面差异很大。你能将函数存储在变量中吗？数组元素呢？你能将函数值作为参数传递吗？从函数中返回它呢？有用于组合函数的运算符吗？我们对较简单的数据类型都视这些为理所当然；例如，对于整数，我们期望任何现代语言对所有这些问题都回答肯定。但对于函数，情况则截然不同。大多数语言仅支持少量的函数操作。支持最多函数操作的语言（出乎意料！）是函数式语言。ML 是其中之一。第 9 章将探讨 ML 对函数的一些高级操作。

### 6.3 类型的用途

类型在编程语言中以多种不同的方式使用。本节将看一些示例。

### 类型注解

许多语言要求，或至少允许，类型注解。仅考虑本书的三种关键语言：Java 要求为每个变量定义，其中包含类型注解；ML 允许将类型注解附加到变量和函数之外的任意表达式；而只有 Prolog 根本不允许类型注解。

某些语言（包括 Perl、许多 Basic 方言和早期的 Fortran 方言）偶尔使用具有内在类型的变量——即由变量名决定类型的变量。在 ANSI Basic 中，名称 $S$ 自动将变量声明为数值，而名称 $S\$$ 自动将其声明为字符串。像这样对类型进行编码的变量名是一种超紧凑的类型注解。

使用类型注解时，程序员向语言系统提供显式类型信息。如下文所述，此类型信息可用于多种不同的方式。但是，即使语言系统根本不使用类型信息，类型注解仍然可能很有价值，仅仅因为它们使程序更易于人们阅读。它们充当一种基本的文档形式。因此，说 Prolog 不允许类型注解可能是错误的；它允许注释中包含任何内容，而文档完善的 Prolog 程序肯定会至少大致描述每个变量的类型。

- 3. 通常认为 ML 和其他函数式语言具有头等函数，这意味着这些语言将函数值视为与任何其他类型的值一样，拥有同样丰富的操作词汇。某些命令式语言（如 Algol 68）和某些多范式语言（如 Python）也可以说具有头等函数。




### 类型推断

类型注解是类型信息的一个来源。大多数语言系统也会从其他来源收集类型信息。常量通常具有类型。Java 中的整数常量 10 具有类型 int，但 Java 中的整数常量 10L 具有类型 long；Java 中的实数常量 1.0 具有类型 double，但 Java 中的实数常量 1.0F 具有类型 float。

此外，表达式具有类型。在许多语言中，简单表达式的类型仅取决于其操作数的类型（而不取决于实际值），因此可能在运行程序之前推断每个表达式的类型。例如，在 Java 中，如果变量 a 具有类型 double，那么表达式 a * 0 也具有类型 double（值将为 0.0），因为 Java 规定，如果二元运算符的至少一个操作数是 double 类型，则结果是 double 类型。（在其他语言中，例如 Lisp，简单表达式的类型取决于操作数的值，因此并不总能事先确定。）

ML 将类型推断的想法发挥到极致。它试图为每个表达式推断类型，即使没有任何类型注解。ML 允许类型注解，但这些注解很少必要，主要用于提高可读性。

### 类型检查

考虑 ML 表达式 not x。这将逻辑补运算符 not 应用于变量 x 的值。在求值表达式之前，需要进行一个明显的一致性检查：x 的值究竟是不是布尔值？如果不是——比如说，它是整数或字符串——那么对它应用逻辑补运算就没有意义了。这种一致性检查称为类型检查。只有少数语言（例如 Bliss 和 BCPL）没有类型检查，并且会愉快地将任何运算符应用于任何值。几乎所有现代语言都会进行大量的类型检查，要么是静态的，要么是动态的。

静态类型检查在运行程序之前为一切确定类型——每个变量、每个函数和每个表达式。语言系统从注解或类型推断中获取类型信息——通常来自两者——并试图拼凑出一致的图景。如果此阶段存在任何问题，语言系统会生成错误消息且不运行程序。例如，如果 x 的静态类型是 string，而 not 的静态类型是 bool -> bool，那么表达式 not x 将导致编译时类型错误。静态类型检查在运行程序之前捕获许多潜在错误。大多数程序员都赞赏这一点。许多现代语言（包括 ML 和 Java）都是静态类型检查的。

动态类型检查是在运行时执行的同一种测试。语言系统运行程序而不预测是否会出现类型错误。然而，在实际应用任何运算之前，它会检查操作数以确保类型合适。这仍然是类型检查——系统不会将运算应用于不合适的操作数，而是生成运行时错误消息。为了执行这种运行时类型检查，语言系统必须以某种方式能够识别值的类型。这意味着程序执行时出现的所有数据、所有值都需要打上类型标记。维护这种运行时类型信息代价高昂。这使得动态类型检查的程序难以像静态类型检查的程序那样高效执行。尽管有这些缺点，一些程序员喜欢动态类型检查提供的更大自由度，并被使用这种类型检查风格的语言（如 Lisp 和 Prolog）所吸引。

静态类型检查与动态类型检查之间的划分并不像迄今听起来的那样明确。许多语言系统实际上实现了静态和动态类型检查的混合。子类型的使用可能导致大部分静态类型检查的语言回退到运行时类型信息。例如，编译器可能知道函数形式参数的静态类型。但该变量的实际运行时值——特定调用中传递的实际参数——可能属于子类型。程序运行时，可能需要知道对象的最精确类型。如果是这样，每个子类型值都必须以某种方式标记其最精确类型，就像在动态类型检查的语言中一样。这在面向对象语言中尤其常见。

在光谱的另一端，大部分动态类型检查的语言仍然可以支持类型注解和类型推断，并从中受益。例如，Common Lisp 允许类型注解。来自这些注解的信息，连同类型推断得出的信息，可以被 Lisp 系统用于决定程序某些部分的静态类型。这反过来又有助于系统更高效地执行程序，因为它可以避免那些部分的高动态类型检查开销。

确实需要运行时类型信息的语言可能包含赋予程序员显式访问该信息的结构。例如，Java 程序可以使用 instanceof 运算符显式测试对象是否属于各种类型。Modula-3 语言支持 typecase 语句，该语句根据对象的类型进行分支。

类型检查（无论是静态还是动态）的目的是防止将运算应用于不正确类型的操作数。在某些语言中，这种预防足够强，足以构成一种保证；语言系统进行的类型检查非常彻底，以至于没有任何类型不正确的运算应用能够逃过检测。具有此属性的语言（如 ML 和 Java）被称为强类型语言。许多流行语言未能做到强类型；它们在类型检查中存在“漏洞”，这些漏洞为语言增加了灵活性，但削弱了保证。例如，我们在本章前面看到过，C 的联合类型可以用于将一种类型的运算应用于另一种类型的值。非正式地说，我们可以通过查看不同语言有多少此类漏洞来比较类型检查的强度。Java 是强类型的，Pascal 稍弱，而 C 明显更弱。

### 类型等价性问题

刚才讨论的许多类型用途都要求语言系统决定两个类型是否相同。例如，考虑静态类型检查：一种语言可能只允许将 a 赋值给 b，前提是 a 和 b 的静态类型相同。不同语言以不同方式决定这个类型等价性问题。

考虑 ML 中的这个示例：

```
type irpair1 = int * real;
type irpair2 = int * real;
fun f (x : irpair1) = #1 x;
```

这段代码定义了两个名为 irpair1 和 irpair2 的类型，然后定义了一个函数 f，该函数接受类型为 irpair1 的参数。如果尝试用类型为 irpair2 的值调用 f，会发生什么？答案取决于 ML 如何决定类型等价性问题。显然，名称 irpair1 与名称 irpair2 不同，因此从这个意义上说，它们是两个不同的类型。名称等价性是类型等价性规则，它规定只有当两个类型具有相同名称时，它们才等价。在名称等价性下，f 不能接受类型为 irpair2 的值。

另一方面，尽管 irpair1 和 irpair2 名称不同，但它们的构造方式完全相同。类型为 irpair1 的值是对，其第一个元素是 int，第二个元素是 real。irpair2 也是如此。它是使用与 irpair1 完全相同的方式，由相同的原始类型使用相同的类型构造函数构建而成的。结构等价性规定，只有当两个类型由相同的原始类型使用相同的类型构造函数按相同顺序构造时，它们才等价。在结构等价性下，f 可以接受类型为 irpair2 的值。ML 对此示例实际就是这样做的；它在这里使用结构等价性。

另一个示例，请考虑 Pascal 中的这些定义：

```
var
Counts1: array['a'..'z'] of Integer;
Counts2: array['a'..'z'] of Integer;
```



这段代码声明了两个名为 Counts1 和 Counts2 的数组。可以说，它即时构建了数组的类型，而不停下来为类型命名。如果尝试将 Counts2 赋值给 Counts1，会发生什么？答案取决于 Pascal 如何回答类型等价问题。在结构等价下，该赋值是合法的，因为两个类型是以相同方式构建的。但在名称等价下，该赋值是非法的，因为两个类型甚至都没有名称。大多数 Pascal 系统在本例中实际就是这样做的。

### 6.4 结论

类型是集合，数学中集合的构建方式与编程语言中类型的构建方式之间存在密切联系。本章中的示例展示了现代编程语言中类型的一些用法。

贯穿本章，关于类型的一个重要问题反复出现：其表示中有多少部分暴露给程序员？C 语言暴露了大部分表示，早期相关语言如 B 和 BLISS 以及后来的相关语言如 C++ 也是如此。喜欢这类语言的人将其视为一种优势——当有用、高效或有趣时，能够穿透类型抽象并直接操作底层表示的能力。其他语言则对程序员隐藏了更多的表示。术语“抽象类型”有时用于描述仅根据其支持的操作来定义类型，而不包含任何实现细节的情况。我们已经看到 ML 的类型相当抽象。喜欢这类语言的人将其视为一种优势：类型的简洁数学接口使编写正确程序并证明其正确性变得更加容易。

如章开头所述，这里要描述的类型系统实在太多，无法一一详述。甚至连整齐分类的类型系统也太多了。像静态类型检查与动态类型检查、名称等价与结构等价、或类型标注与类型推断这样的分类，以及像抽象类型和一等函数类型这样的标签，听起来非常明确，但在实践中并非如此。对类型及其用途的这次快速浏览，应该已经让你感受到它们奇妙的多样性。

## 练习

### 练习 1

设 X 和 Y 为任意两个集合，|X| 和 |Y| 为它们的大小。
下列各集合的大小是多少？如果无法精确确定答案，尝试给出上界和下界。

- a. X U Y
- b. X \ Y
- c. X^c
- d. X^c
- d. X^c

### 练习 2

给出下列各集合对应的 ML 类型：

- a. [true,false]
- b. [true,false] -> [true,false]
- c. [(true,true), (true,false), (false,true), (false,false)]

### 练习 3

调查并报告这些数组种类。充分描述你的发现，不要忘记讨论表示问题和支持的操作。

- a. 语言 SNOBOL4 中的数组。
- b. Perl 中的关联数组。
- c. APL 中的数组。

### 练习 4

假设有三个变量 X、Y 和 Z，它们的类型如下：

- X: 能被 3 整除的整数
- Y: 能被 12 整除的整数
- Z: 整数

对于下列每个赋值，除了类型外一无所知变量的值，请回答语言系统在程序运行前能否判断该赋值是否安全？为什么或为什么不？

- a. X := Y
- b. Y := X
- c. Y := Y + 1
- d. Z := X
- e. X := Z
- f. X := X + 3
- g. X := X + Y

### 练习 5

基于集合交集和集合补集设计编程语言类型构造子。它们的表示和支持的操作集会是什么样？你认为编程语言通常为什么没有这样的类型？

## 第 7 章

再看 ML

![](img/59c71329d91531d37012d04b9ebf1704_124_0.png)

### 7.1 简介

本章继续介绍 ML 编程语言。它将讨论 ML 模式，这是语言中非常重要的一部分。你已经在不知不觉中使用了简单的 ML 模式。以更高级的方式使用模式，你可以编写出既更紧凑又更易读的函数。本章还将展示如何使用 let 表达式为函数定义局部变量。

### 7.2 你已知的模式

ML 模式是语言中非常重要的一部分。你已经见过几种简单的模式。例如，你已经看到 ML 函数只接受一个参数，就像这个简单的平方函数中的参数 n 一样：

```
fun f n = n * n;
```

你还看到如何使用元组来指定具有多个输入的函数，就像这个简单的乘法函数中的两个元素的元组 (a, b) 一样：

```
fun f (a, b) = a * b;
```

如果你最熟悉的语言是 C、C++ 或 Java，你可能需要摆脱一个重要的误解。在前面的示例中，n 和 (a, b) 看起来像参数和参数列表，但实际上它们是 ML 中的模式。ML 会自动尝试将值与其模式匹配，并根据是否匹配采取相应操作。例如，模式 n 匹配任何参数，而模式 (a, b) 匹配任何两个元素的元组。模式出现在 ML 语法的多个不同部分，而不仅仅是函数参数中。重要的是开始将它们视为模式，而不仅仅是简单的参数列表。

模式不仅用于匹配数据，还用于引入新变量。模式 n 匹配任何参数并引入一个绑定到该参数值的变量 n。模式 (a, b) 匹配任何两个元素的元组并引入两个变量 a 和 b，它们分别绑定到该元组的两个组件。ML 支持比这两个简单示例强大得多的模式，但它们都通过匹配数据和引入新变量来工作。

### 7.3 更多简单模式

ML 中最简单的模式是 _，即下划线字符。它是一个匹配任何内容且不引入任何新变量的模式。下面的示例展示了一个接受一个参数并忽略其值的函数 f。如果参数的值无关紧要，请使用 _ 模式来匹配参数而不引入变量。

```
- fun f _ = "yes";
val f = fn : 'a -> string
- val f 34.5;
val it = "yes" : string
- f [];
val it = "yes" : string
```

现在可以将函数 f 应用于任何类型的任何参数。（函数的类型 'a -> string 表示其输入可以是任何类型，输出始终是字符串。）函数 f 忽略其参数并始终返回字符串值 "yes"。该函数也可以不带下划线定义，如下所示：

```
fun f x = "yes";
```

这将引入一个未使用的变量 x。在 ML 中，如同大多数语言一样，如果你不打算使用变量，应避免引入变量。

下划线模式匹配一切。在另一个极端，你可以创建只匹配单一内容（即常量）的模式。下一个示例定义了一个函数 f，仅当其参数是整数常量 0 时才有效：

```
- fun f 0 = "yes";
Warning: match nonexhaustive
  0 => ...
val f = fn : int -> string
- f 0;
val it = "yes" : string
```

如果将函数 f 应用于常量 0，它将返回字符串值 "yes"。该函数的其他应用均未定义。几乎任何常量都可以用作模式。唯一的限制是它必须是可等性测试的类型。不能使用实常量作为模式。

ML 语言系统将 f 的类型显示为 int -> string，但给出了警告消息 "match nonexhaustive"。语言系统在警告我们，我们定义 f 时没有使用覆盖整个域类型（在此例中为整数）的模式。因此，我们以可能导致运行时错误的方式定义了 f。如果在不是 0 的整数值上调用 f，它将无法工作。

```
- f 0;
val it = "yes" : string
- f 1;
uncaught exception Match [nonexhaustive match failure]
```

### 7.4 复杂模式

任何模式列表都是合法的模式。例如，这个函数从两个元素的列表中选择并返回第一个元素：

```
- fun f [a, _] = a;
Warning: match nonexhaustive
  a :: ... :: nil => ...
val f = fn : 'a list -> 'a
- f [#"e", #"g"];
val it = #"e" : char
```

在示例中，[a, _] 是 f 参数的模式。请注意方括号——这是一个列表，而不是元组。模式 [a, _] 匹配恰好包含两个元素的任何列表，并引入变量 a（绑定到列表的第一个元素）。同样，这是一个非穷尽的函数定义；域包括任何类型的列表，但如果列表的元素多于或少于两个，函数将失败。




cons 运算符（ :: ）也可以出现在模式中。任何模式的 cons 都是合法的模式。例如，

```
- fun f ( x :: xs ) = x;
Warning: match nonexhaustive
x :: xs => ...
val f = fn : 'a list -> 'a
- f [ 1, 2, 3 ];
val it = 1 : int
```

模式 x :: xs 匹配任何非空列表，并引入变量 x（绑定到列表的头元素）和 xs（绑定到列表的尾部）。x :: xs 周围的括号并非真正属于模式的一部分，但由于优先级原因是必要的。函数应用的优先级高于 cons，因此如果没有括号，ML 会将 f x :: xs 解释为 (f x) :: xs，这不是我们想要的。这个示例产生了另一个非穷尽的函数定义。这个定义几乎是穷尽的——它匹配域类型的几乎每个参数——但会在空列表上失败。

### 7.5 迄今为止 ML 模式的总结

以下是 ML 中模式的一种小型语言：

- 变量是匹配任何内容并绑定到它的模式。
- 下划线（ _ ）是匹配任何内容的模式。
- 常量（等价类型）是仅匹配该常量值的模式。
- 模式元组是匹配任何大小正确的元组的模式，其内容匹配子模式。
- 模式列表是匹配任何大小正确的列表的模式，其内容匹配子模式。
- 模式 cons 是匹配任何非空列表的模式，其头和尾匹配子模式。

你可以轻松地为 ML 模式语言提供 BNF 语法（参见练习 1）。

### 7.6 为函数使用多个模式

ML 允许你为函数的参数指定多个模式，并为每个模式提供替代的函数体。以下是一个示例：

```
fun f 0 = "zero"
  | f 1 = "one";
```

这定义了一个类型为 `int -> string` 的函数，它有两个不同的函数体：一个用于参数为 0 的情况，另一个用于参数为 1 的情况。这个定义仍然是非穷尽的，因为它没有针对任何其他整数的替代方案。

以下是 ML 函数定义的一般语法，允许多个模式。函数定义可以包含一个或多个由 `|` 标记分隔的函数体。

```
<fun-def> ::= fun <fun-bodies> ;
<fun-bodies> ::= <fun-body> | <fun-body> '|' <fun-bodies>
```

每个函数体重复函数名，但为参数提供不同的模式和不同的表达式：

```
<fun-body> ::= <fun-name> <pattern> = <expression>
```

相同的 `<fun-name>` 必须在每个替代方案中重复。¹ 这样的替代模式可以有重叠的模式。例如，这是合法的：

```
fun f 0 = "zero"
  | f _ = "non-zero";
```

在这里，函数 `f` 有一个覆盖常量 0 的替代方案，还有一个覆盖所有值的替代方案。模式重叠，那么当调用函数时，ML 会执行哪个替代方案呢？ML 按列出的顺序尝试模式，并使用第一个匹配的模式。

### 7.7 模式匹配风格

以下两个函数定义是等价的：

```
fun f 0 = "zero"
  | f _ = "non-zero";

fun f n =
  if n = 0 then "zero"
  else "non-zero";
```

1. 这是多余的。从语言解释器的角度来看，反复重复函数名并不增加任何信息，而且会增加额外的工作，因为解释器必须每次都检查函数名是否相同。然而，重复函数名确实使函数定义对人们来说更易于阅读。

第一个采用模式匹配风格；第二个完成了同样的事情，但不提供替代模式。许多 ML 程序员更喜欢模式匹配风格，因为它通常能产生更简洁、更易读的函数。

这个不使用模式匹配风格的示例曾在第 5 章中使用过：

```
fun fact n =
 if n = 0 then 1
 else n * fact(n - 1);
```

它可以写成模式匹配风格，如下所示：

```
fun fact 0 = 1
 | fact n = n * fact(n - 1);
```

这更易读，因为它清楚地将基本情况与递归情况分开。以下是另一个不使用模式匹配风格的早期示例：

```
fun reverse L =
 if null L then nil
 else reverse(tl L) @ [hd L];
```

它可以写成模式匹配风格，如下所示：

```
fun reverse nil = nil
 | reverse (first :: rest) = reverse rest @ [first];
```

这展示了使用模式匹配的另一个优势。通过匹配复合模式 (first :: rest)，我们可以提取列表的头和尾，而无需显式应用 hd 和 tl 函数。这使代码更简短、更易读。（不过，它不会更快。无论哪种情况，ML 语言系统都必须找到列表的头和尾。）

操作列表的函数通常与这个 reverse 函数具有相同的结构：一个用于基本情况（nil）的替代方案，一个用于递归情况（first :: rest）的替代方案，并使用列表的尾（rest）进行递归调用。任何需要访问列表所有元素的函数都将具有类似的递归结构。假设我们想要计算列表中所有元素的和。

```
fun f nil = 0
 | f (first :: rest) = first + f rest;
```

看，函数定义遵循了相同的结构？它只是说空列表中元素的和为 0，而非空列表中元素的和为第一个元素加上其余部分的和。假设我们想要计算布尔值列表中有多少个 true 值：

```
fun f nil = 0
  | f (true :: rest) = 1 + f rest
  | f (false :: rest) = f rest;
```

归纳情况被分为两部分，一部分用于第一个元素为 true 的情况，另一部分用于第一个元素为 false 的情况。但你仍然可以看到其底层结构。

再举一个例子。假设我们想要创建一个新的整数列表，其中每个整数都比原始列表中的大 1：

```
fun f nil = nil
  | f (first :: rest) = first + 1 :: f rest;
```

这种相同的模式匹配结构出现在本章末尾的许多练习中。

ML 中的模式很强大，但有一个重要限制：同一个变量名在模式中不能出现多次。例如，假设你想要编写一个处理对的函数，如果两个元素相等则做一件事，如果不相等则做另一件事。你可能会尝试这样写：

```
fun f (a, a) = ... for pairs of equal elements
  | f (a, b) = ... for pairs of unequal elements
```

但是模式 (a, a) 是非法的，因为它多次使用了同一个变量名。编写此函数的唯一方法是使用非模式匹配风格：

```
fun f (a, b) =
    if (a = b) then ... for pairs of equal elements
    else ... for pairs of unequal elements
```

模式出现在 ML 程序的许多地方。例如，你可以在 val 定义中使用模式，如下所示：

```
- val (a, b) = (1, 2.3);
  val a = 1 : int
  val b = 2.3 : real
- val a :: b = [1, 2, 3, 4, 5];
  val a = 1 : int
  val b = [2,3,4,5] : int list
```

请注意，在最后一个示例中，模式 a :: b 不涵盖所有列表——特别是，它不涵盖空列表。在其他上下文中这可能会引起问题，但在这里没有害处，因为与模式匹配的列表不是空列表。

后续章节将展示使用模式的其他 ML 构造。

### 7.8 局部变量定义

到目前为止，我们只使用了两种变量定义：顶层的 `val` 定义和由函数参数模式定义的变量。在 ML 中，可以使用 `let` 表达式来创建额外的局部变量定义。`let` 表达式如下所示：

```
<let-exp> ::= let <definitions> in <expression> end
```

<definitions> 部分是任意数量的定义序列，例如 `val` 定义，这些定义仅在 <let-exp> 内有效。<expression> 在给定定义生效的环境中进行求值。然后将 <expression> 的值用作整个 <let-exp> 的值。以下是一个示例：

```
- let val x = 1 val y = 2 in x + y end;
val it = 3 : int;
- x;
Error: unbound variable or constructor: x
```

该表达式在 x 为 1、y 为 2 的环境中求值 x + y。该值 3 是整个 `let` 表达式的值。`x` 的定义不是永久的。它是局部于 `let` 表达式的。在 `let` 表达式中 `let` 和 `in` 之间定义的变量仅从定义点到 `end` 可见。

为了可读性，你通常不会将 `let` 表达式写在同一行上。相反，你会将其拆分并缩进，如下所示：

```
let
  val x = 1
  val y = 2
in
  x + y
end
```

一些 ML 程序员在每个定义后加上分号。这是可选的。

使用 `let` 表达式的一个原因是拆分长表达式，并为各部分赋予有意义的名称。例如，这个函数将天数转换为毫秒：

```
fun days2ms days =
  let
    val hours = days * 24.0
    val minutes = hours * 60.0
    val seconds = minutes * 60.0
  in
    seconds * 1000.0
  end;





let 部分中的每个定义都可以在后续定义中使用，也可以在 in 部分的最终表达式中使用。

使用 let 定义变量时，可以同时使用模式匹配来提取复合值的各个部分。请考虑这个 halve 函数。它接受一个列表参数，并返回一对列表，每个列表包含原始列表的一半元素。

```
fun halve nil = (nil, nil)
  | halve [a] = ([a], nil)
  | halve (a :: b :: cs) =
      let
        val (x, y) = halve cs
      in
        (a :: x, b :: y)
      end;
```

注意 val 如何通过模式匹配同时定义 x 和 y。对 halve 的递归调用返回一对列表，val 定义将 x 绑定到对的第一个元素，y 绑定到第二个元素。该函数中的 let 表达式也可以这样写：

```
let
  val halved = halve cs
  val x = #1 halved
  val y = #2 halved
in
  (a :: x, b :: y)
end;
```

第一个版本使用模式匹配，更加紧凑且易于阅读。（一般来说，如果你发现自己正在使用 # 符号从元组中提取元素，请三思。通常可以使用模式匹配获得更好的解决方案。）

halve 函数将列表分成一对半列表。以下是 halve 运行的一些示例：

```
- halve [1];
val it = ([1],[]) : int list * int list
- halve [1, 2];
val it = ([1], [2]) : int list * int list
- halve [1, 2, 3, 4, 5, 6];
val it = ([1,3,5], [2,4,6]) : int list * int list
```

为了更好地理解 halve 的工作原理，让我们将其分解为三种情况：

halve nil = (nil, nil) 空列表的一半当然就是两个空半列表。

halve [a] = ([a], nil) 单元素列表的一半将该元素放入第一个半列表，第二个半列表不放入任何元素。

halve (a :: b :: cs) =
  let
    val (x, y) = halve cs
  in
    (a :: x, b :: y)
  end;

两个或更多元素列表的一半是递归计算的。它首先获取前两个元素之后列表其余部分的 halve。然后将第一个元素添加到第一个半列表，将第二个元素添加到第二个半列表。

halve 函数是简单归并排序实现的一部分。为了更多地练习 ML，让我们继续看看归并排序的其余部分。这里有一个合并两个已排序整数列表的函数：

```
fun merge (nil, ys) = ys
| merge (xs, nil) = xs
| merge (x :: xs, y :: ys) =
    if (x < y) then x :: merge(xs, y :: ys)
    else y :: merge(x :: xs, ys);
```

（此 merge 函数的类型为 int list * int list -> int list。ML 推断此类型是因为整数是 < 运算符的默认类型。）merge 函数接受一对已排序列表并将它们合并为一个已排序列表。

```
- merge ([2], [1, 3]);
val it = ([1,2,3]) : int list
- merge ([1, 3, 4, 7, 8], [2, 3, 5, 6, 10]);
val it = [1,2,3,3,4,5,6,7,8,10] : int list
```

为了更好地理解 merge 的工作原理，让我们将其分解为三种情况。

merge (nil, ys) = ys 合并两个列表时，如果第一个为空，则结果就是第二个。

merge (xs, nil) = xs 合并两个列表时，如果第二个为空，则结果就是第一个。

merge (x :: xs, y :: ys) =
  if (x < y) then x :: merge(xs, y :: ys)
  else y :: merge(x :: xs, ys);

两个非空列表的合并是递归计算的。最小的元素被附加到其余元素递归计算的合并结果的前面。

有了 halve 和 merge 函数，我们就可以轻松创建归并排序。这里，我们再次利用了 ML 中的 let 表达式：

```
fun mergeSort nil = nil
| mergeSort [a] = [a]
| mergeSort theList =
  let
    val (x, y) = halve theList
  in
    merge(mergeSort x, mergeSort y)
  end;
```

此 mergeSort 函数对整数列表进行排序：

```
- mergeSort [4, 3, 2, 1];
val it = [1,2,3,4] : int list
- mergeSort [4, 2, 3, 1, 5, 3, 6];
val it = [1,2,3,3,4,5,6] : int list
```

为了更好地理解 mergeSort 的工作原理，让我们将其分解为三种情况。

| 定义 | 说明 |
|---|---|
| mergeSort nil = nil | 空列表已经排序。mergeSort 直接返回它。 |
| mergeSort [a] = [a] | 单元素列表也已经排序。mergeSort 直接返回它。 |
| mergeSort theList = let val (x, y) = halve theList in merge(mergeSort x, mergeSort y) end; | 对多于一个元素的列表进行排序时，将其分成两半，递归排序这两半，并合并两个已排序的半列表。 |

### 7.9 嵌套函数定义

之前的 half 和 merge 函数本身并不十分有用；它们实际上只是 mergeSort 的帮助函数。它们可以像这样在 mergeSort 定义内部局部定义：

```
(* Sort a list of integers. *)
fun mergeSort nil = nil
  | mergeSort [e] = [e]
  | mergeSort theList =
    let
      (* From the given list make a pair of lists
       * (x, y), where half the elements of the
       * original are in x and half are in y. *)
      fun half nil = (nil, nil)
        | half [a] = ([a], nil)
        | half (a :: b :: cs) =
          let
            val (x, y) = half cs
          in
            (a :: x, b :: y)
          end;
      (* Merge two sorted lists of integers into
       * a single sorted list. *)
      fun merge (nil, ys) = ys
        | merge (xs, nil) = xs
        | merge (x :: xs, y :: ys) =
          if x < y then x :: merge(xs, y :: ys)
          else y :: merge(x :: xs, ys);
      val (x, y) = half theList
    in
      merge(mergeSort x, mergeSort y)
    end;
```

如本例所示，fun 定义可以在 let 内部进行，就像 val 定义一样。其效果是定义一个仅从定义点到 let 结束可见的函数。这种组织的优点是使 half 和 merge 对程序其余部分不可见，从而让读者清楚地知道它们只会在此处使用。这种函数嵌套还有另一个潜在优势，上面的示例中未使用：内部函数可以引用包含函数中的变量。我们将在第 12 章中了解更多相关内容。

前一个示例还展示了 ML 中注释的用法。ML 程序中的注释以 (* 开始，以 *) 结束。在 ML 中，如同所有其他编程语言一样，程序员使用注释来使程序更易读。

### 7.10 总结

本章介绍了 ML 模式和用于函数定义的模式匹配风格。它介绍了用于局部函数定义的 ML let 表达式。一个冗长的归并排序示例演示了如何在 ML 中同时使用模式和 let 表达式。本章还展示了如何在 ML 中编写局部函数定义以及如何编写注释。

## 练习

- 练习 1 为 ML 模式语言给出一个 BNF 文法。使用非终结符 <pattern> 作为起始符号。使用非终结符 <name> 和 <constant>，而不为它们定义产生式，用于语言的相应部分。

在以下所有练习中，尽可能练习使用模式匹配函数定义。在某些 SML/NJ 安装中，解决这些练习时会遇到一条新的警告消息："Warning: calling polyEqual." 此警告表明您的代码正在比较两个值是否相等，而此时编译器不知道这些值的运行时类型。在 ML 中这是完全合法的，实际上下面的一些练习需要这样做。编译器给出警告消息仅因为这是一种效率稍低的操作。一般来说，可以安全地忽略此警告消息。

但是，不要忽略任何其他错误或警告消息。特别是，您应该编写完整的函数定义，不产生任何 "match nonexhaustive" 警告。

- 练习 2 定义类型为 ''a * ''a list -> bool 的函数 member，使得 member (e, L) 当且仅当 e 是列表 L 的元素时为真。

- 练习 3 定义类型为 int * int list -> int list 的函数 less，使得 less(e,L) 是 L 中所有小于 e 的整数的列表。

- 练习 4 定义类型为 ''a list -> bool 的函数 repeats，使得 repeats(l) 当且仅当列表 l 有两个相邻的相等元素时为真。

- 练习 5 使用一个多项式的（实数）系数列表来表示多项式，从常数项系数开始，只到必要的最高次项。例如，3x^2 - 5x + 1 将表示为列表 [1.0, -5.0, 3.0]，x^2 - 2x 表示为 [0.0, -2.0, 0.0, 1.0]。编写类型为 real list * real -> real 的函数 eval，它以这种方式表示的多项式和一个 x 值为输入，返回该多项式在给定 x 处的值。例如，eval([1.0, 5.0, 3.0], 2.0) 应求值为 23.0，因为当 x = 2 时，3x^2 + 5x + 1 = 23。

- 练习 6 编写类型为 int list -> int list 的快速排序函数。以下是快速排序算法的回顾。首先选取一个元素并将其称为基准。（列表的头部是基准的一个简单选择。）将列表的其余部分分成两个子列表，一个包含所有小于基准的元素，另一个包含所有不小于基准的元素。递归排序子列表。将两个子列表（以及基准）组合成最终的排序列表。

- 练习 7 在 ML 中，函数可以像其他值一样作为参数传递。例如，考虑这些函数定义：

```
fun square a = a * a;
fun double a = a + a;
fun compute (n, f) = f n;
```

函数 square 和 double 接受一个 int 参数并返回一个 int 结果。函数 compute 接受一个值 n 和一个函数 f，并返回用 n 作为参数调用该函数 f 的结果。因此 compute(3,square) 求值为 9，而 compute(3,double) 求值为 6。第 9 章将更详细地探讨 ML 的这一方面。对于本练习，您只需要刚刚演示的简单函数传递技术。

编写快速排序函数的另一个版本，但这次类型为 'a list * ('a * 'a -> bool) -> 'a list。第二个参数应该是一个函数，执行原始函数中 < 比较的角色。（提示：这只需对之前的快速排序定义进行微小更改。）





你为什么想要定义这样的函数？因为它比原始函数有用得多。例如，假设你像这样定义了 icmp 和 rcmp：

```
fun icmp (a, b) = a < b;
fun rcmp (a : real, b) = a < b;
```

你现在可以使用 quicksort (L, icmp) 对整数列表 L 进行排序，也可以使用 quicksort (M, rcmp) 对实数列表 M 进行排序。如果你定义了

```
fun icmp (a, b) = a > b;
```

那么你可以使用 quicksort (L, icmp) 将整数列表 L 逆序排列。

在以下练习中，将集合实现为列表，其中集合的每个元素在列表中恰好出现一次，且元素没有特定顺序。不要假设可以对列表进行排序。可以假设输入列表没有重复元素，并且要保证输出列表没有重复元素。

- 练习 8 编写一个函数来测试一个元素是否是集合的成员。

- 练习 9 编写一个函数来构造两个集合的并集。

- 练习 10 编写一个函数来构造两个集合的交集。

- 练习 11 编写一个函数来构造任意集合的幂集。集合的幂集是其所有子集的集合。考虑集合 A = {1,2,3}。它有各种子集：{1}、{1,2}，等等。当然，空集 ∅ 是每个集合的子集。A 的幂集是 A 的所有子集的集合：

```
{x | x ⊆ A} = {∅,{1},{2},{3},{1,2},{1,3},{2,3},{1,2,3}}
```

你的幂集函数应接受一个列表（表示集合）并返回一个列表的列表（表示原始集合的所有子集的集合）。powerset [1,2] 应返回 [ [1,2] , [1] , [2] , [] ]（顺序任意）。你的幂集函数不需要对无类型空列表工作；在求值 powerset nil 时可能会给出错误消息。但它应该对有类型空列表工作，因此 powerset (nil : int list) 应给出正确答案（[[]]）。

## 第 8 章
多态

### 8.1 简介

C 语言中的这个函数比较两个字符以查看它们是否相等：

```
int f(char a, char b) {
    return a==b;
}
```

ML 中的这个函数做类似的事情：

```
fun f(a, b) = (a = b);
```

两者的主要区别在于 C 函数仅适用于字符，而 ML 函数的类型为 ''a * ''a -> bool。这意味着 ML 函数可以应用于任何相同（可等性测试）类型的值对。具有这种额外灵活性的函数称为多态函数（这个词源自希腊语，意为“多种形式”）。

你现在可能期望看到“多态”一词的正式定义。如果是这样，你会感到惊讶。这个词已被用来描述各种编程语言特性，要找到一个与之完全匹配的简单定义很困难。本章将首先研究一些多态示例。然后，本章末尾将回到尝试用定义来概括这些示例的问题上。

### 8.2 重载

重载是一种简单的多态。

重载的函数名或运算符是指至少有两个定义，且所有定义的类型都不同的函数名或运算符。

许多语言都有重载运算符。在 ML 中，+ 运算符是重载的。它在整数操作数上有一个定义（类型为 int * int -> int），在实数操作数上有一个不同（虽然相关）的定义（类型为 real * real -> real）。在 Pascal 及相关语言中，+ 运算符有更多含义：整数上的整数加法、实数上的实数加法、字符串上的连接和集合上的并集。

```
a := 1 + 2;
b := 1.0 + 2.0;
c := "hello " + "there";
d := ['a'] + ['f'];
```

语言系统使用操作数的类型来确定在给定情况下应用 + 运算符的哪个定义。（这与 ML 的通常工作方式相反。在类型推断中，它使用运算符来确定操作数的类型。）

有些语言还允许程序员为现有运算符添加定义。以下是 C++ 的一个示例：

```
class complex {
    double rp, ip; // real part, imaginary part
public:
    complex(double r, double i) {rp=r; ip=i;}
    friend complex operator+(complex, complex);
    friend complex operator*(complex, complex);
};
```

这是一个名为 complex 的类的 C++ 定义，用于实现复数。该定义为 + 运算符和 * 运算符指定了新含义。（这些运算符的实际定义将在程序源代码的其他地方找到。）看到这个类定义后，C++ 语言系统现在可以处理使用 + 和 * 运算符组合复数对象的表达式，就好像 complex 是预定义类型一样。

```
void f(complex a, complex b, complex c) {
    complex d = a + b * c;
    ...
}
```

C++ 允许几乎所有运算符都具有由程序员定义的附加含义。它甚至允许重载数组下标（将 a[i] 中的括号视为运算符）和函数调用（将 f(a,b,c) 中的括号视为运算符）。但它不允许更改运算符的语法，特别是优先级，也不允许定义新运算符。

在某些语言（包括 C++ 和 Ada）中，函数名也可以重载。例如，在 C++ 中我们可以为函数名 square 定义两个含义：

```
int square(int x) {
    return x * x;
}
```

```
double square(double x) {
    return x * x;
}
```

C++ 语言系统使用参数的类型来确定调用哪个 square 函数；square(3) 调用第一个，square(3.0) 调用第二个。

假设你有一个使用重载函数名的程序，并希望将其转换为不使用重载的程序。例如，假设前面的程序有上述 C++ 定义以及这个函数：

```
void f() {
    int a = square(3);
    double b = square(3.0);
}
```

消除重载的一种简单方法是更改 square 每个定义的名称，使其唯一。也许你可以为整数版本使用 square_i，为双精度实数版本使用 square_d。然后遍历程序，找到每个对 square 的引用，并根据类型将其替换为 square_i 或 square_d。结果将是一个功能相同但没有重载函数名的程序：

```
int square_i(int x) {
    return x * x;
}

double square_d(double x) {
    return x * x;
}

void f() {
    int a = square_i(3);
    double b = square_d(3.0);
}
```

这种转换几乎正是大多数语言系统实现重载的方式——无论是运算符还是函数。它们创建具有唯一名称的单独定义，并根据涉及的类型修复每个引用以使用正确的名称。在编译型语言系统中，这发生在编译时，在程序运行之前。¹

重载函数或运算符的不同定义通常，但不总是相关。实数加法和整数加法显然相似，为两者使用相同的运算符似乎是合理的。（事实上它们如此相似，以至于起初这几乎不算重载——直到你记得这两个操作通常由硬件以非常不同的方式实现。）但是，使用 + 运算符表示字符串连接呢？该操作与加法的相似性很松散。再往那个方向想，想象将符号 + 重载为完全不相关的定义，甚至相关但相反的定义。想象一种语言，其中 + 在整数上表示加法，在实数上表示减法。从语言系统的角度来看，这与其他重载示例没有区别，但从程序员的角度来看，这将是不自然且令人困惑的。

简而言之，重载可以是显而易见且合理的，也可以是不自然且令人困惑的。不同的语言对在两者之间划线有不同的想法。当语言允许程序员为运算符定义附加含义时，它会让程序员参与关于在哪里划线的决策。

1. 名称修饰发生在编译器或其他程序创建一个新的唯一名称，该名称在原始名称的基础上编码了参数类型等额外信息时。C++ 语言系统是修饰名称最著名的用户。许多程序员第一次了解修饰名称是在尝试将 C++ 函数与用其他语言编写的代码链接时。你会惊讶地发现，你的 C++ 函数 abazam 必须从 Fortran 代码使用修饰名称（如 shazam__FII）来引用。（实际的修饰名称取决于实现。）




### 8.3 参数强制转换

隐式类型转换称为*强制转换*。ML不执行强制转换，但许多语言会。例如，在Java中你可以写

```
double x;
x = 2;
```

尽管x被声明为double类型，但它可以被赋予一个整数值。强制转换在赋值发生前会隐式地将整数2转换为double值2.0。其结果完全等同于你写了一个显式类型转换：

```
double x;
x = (double) 2;
```

到目前为止，这里没有多态。（特别是，变量x不是多态的。）但是，如果语言支持函数调用时的参数强制转换，或者运算符应用时的操作数强制转换，那么结果就是一个多态函数或运算符。考虑一个声明为接受double类型参数的Java方法，如下所示：

```
void f(double x) {
    ...
}
```

它可以被任何Java在该上下文中愿意强制转换为double类型的参数调用（即byte、short、char、int、long和float）：

```
f((byte) 1);
f((short) 2);
f('a');
f(3);
f(4L);
f(5.6F);
```

乍一看，强制转换的想法似乎很简单，但定义编程语言的文档往往要用大量篇幅来精确定义强制转换发生的时机。为了让你了解这个话题的复杂性，以下是Java语言规范中的一段简短示例：

一些运算符对单个操作数应用*一元数值提升*，该操作数必须产生一个数值类型的值：

- 如果操作数的编译时类型是Byte、Short、Character或Integer，则它会被进行拆箱转换。然后结果通过扩大转换被提升为int类型的值。
- 否则，如果操作数的编译时类型是Long、Float或Double，则它会被进行拆箱转换。
- 否则，如果操作数的编译时类型是byte、short或char，一元数值提升会通过扩大转换将其提升为int类型的值。
- 否则，一元数值操作数保持不变，不进行转换。

无论如何，随后都会应用值集转换。

一元数值提升在以下情况下对表达式执行：

- 数组创建表达式中的每个维度表达式。
- 数组访问表达式中的索引表达式。
- 一元加运算符+的操作数。
- 一元减运算符-的操作数。
- 按位取补运算符~的操作数。
- 移位运算符>>、>>>或<<的每个操作数分别进行提升；因此，long类型的移位距离（右操作数）不会将被移位的值（左操作数）提升为long。

规范继续阐述——而这仅涉及一种有限的强制转换类型。2 Java的强制转换完整描述在规范中占据整整一章——大约10,000个单词。Java实际上拥有一个相对简单的强制转换集合。许多语言会做更多，尤其是一些较老的语言。Algol 68和PL/I以其庞大的强制转换集合而闻名。强制转换可以简化程序员的任务，使其无需显式编写明显的类型转换。它们也可能通过意外地执行不那么明显的类型转换，使程序员的任务变得更加困难。

设计一套良好的编程语言强制转换集合时，棘手的一点在于强制转换与重载之间可能存在的交互作用。2

2. 你可能已经注意到，Java的定义并不使用“强制转换”这个词。相反，它使用数值提升和扩大转换。这很典型。每种语言定义似乎都为强制转换使用其自己的特殊术语。在Java文档中，数值提升是指对运算符的数值操作数进行强制转换；例如，在表达式1+2.0中将1强制转换为1.0。PL/I文档中也使用“提升”这个词，意指从标量到聚合的强制转换；例如，将整数1强制转换为一个包含全1的数组。这类术语没有通用定义，所以读者需自行斟酌（caveat lector）。

（这就是为什么较新的语言在强制转换方面不如Algol 68和PL/I那样慷慨的原因之一。）再考虑一下之前的C++函数square：

```
int square(int x) {
    return x * x;
}
```

```
double square(double x) {
    return x * x;
}
```

假设，像C++一样，这种语言愿意将字符强制转换为int类型或double类型。对于函数调用square('a')，应该使用square的哪个定义？两个都可以工作，但实际会调用哪一个呢？

一种解决方案是语言系统对square('a')给出编译时错误，理由是它是歧义的。另一种解决方案是使用square的整数版本，理由是字符在某种程度上比double更接近int类型。（C++就是这样做的。）当你考虑具有多个参数的函数时，问题会变得更加糟糕。假设你有以下两个函数定义：

```
void f(int x, char y) {}
void f(char x, int y) {}
```

对于函数调用f('a', 'b')应该如何处理？通过将第一个参数强制转换为整数，语言系统可以使用f的第一个定义；通过将第二个参数强制转换为整数，它可以使用第二个定义。在这种情况下，似乎没有一个直观明显的最佳匹配选择。（根据C++使用的规则，这种情况是歧义的，并会导致编译时错误。）

如第3章所示（在运算符优先级的情况下），有时需要复杂的定义才能使事情以直观的方式工作。重载和强制转换也是如此。C++用于在存在强制转换的情况下解析重载的规则相当晦涩；Java的规则也只稍微简单一些。

### 8.4 参数多态

本章以ML中的一个多态函数示例开头：

```
fun f(a, b) = (a = b);
```

ML将此函数的类型显示为'a * 'a -> bool。注意类型变量'a的使用。其思想是，将任何可相等性测试的ML类型替换为该类型变量'a后得到的任何类型，都将是f的合法类型。通过将int替换为'a，你可以看到f可以具有类型int * int -> bool；通过将char替换为'a，你可以看到f可以具有类型char * char -> bool。这种多态称为参数多态。

如果一个函数具有一个或多个类型变量的类型，则它表现出参数多态。

带有类型变量的类型，如'a * 'a -> bool，称为多态类型（polytype）。参数多态存在于相当多的语言中，包括C++、ML、Ada和Java。以下是C++中的一个示例：

```
template<class X> X max(X a, X b) {
    return a>b ? a : b;
}
void g(int a, int b, char c, char d) {
    int m1 = max(a,b);
    char m2 = max(c,d);
}
```

使用C++模板，该示例定义了一个名为max的多态函数。这里X是一个类型变量。函数max接受两个类型为X的参数，并返回一个类型为X的值。函数g展示了max与不同类型的两种用法。第一种将max用作类型为int * int -> int的函数。第二种将其用作类型为char * char -> char的函数。当然，max不能对任何类型X的值工作；它必须是某种定义了>比较的类型。但是，C++允许运算符重载，因此可以根据需要添加>的定义。

语言系统实现参数多态有两种不同的方式。一种是在程序运行前，为多态函数创建单独的副本，每个类型变量的不同实例化对应一个副本。C++语言系统就是这样做的。在上面的C++定义中，C++编译器会注意到max模板分别与X = int和X = char一起使用，因此它会创建这两个（重载的）定义：

3. C++模板不仅可以创建多态函数。模板可以将函数名、变量名和常量以及类型作为参数。此外，模板可以创建整个C++类定义。在Ada中，泛型构造具有类似的能力。在ML中，多态函数出现时不需要特殊的声明语法，但C++模板或Ada泛型的其他应用将使用ML的函子构造。遗憾的是，ML函子超出了本书的范围。




int max(int a, int b) {
    return a>b ? a : b;
}

char max(char a, char b) {
    return a>b ? a : b;
}

从这一点开始，它将像已描述的重载一样工作。程序运行前会移除所有多态。这种实现的优点是，系统可以针对涉及的特定类型优化每个定义。这种实现的缺点是，系统必须制作（可能是许多）相似的代码副本。

实现参数化多态的另一种方法是让语言系统只创建一个多态函数的副本，由所有调用者使用。这种实现避免了必须创建许多不同的多态代码副本的问题，但它不能像之前的实现那样高效，因为它无法为类型变量的每个实例化优化代码。它必须生成足够通用的代码，以适用于所有类型。

上述关于存在两种不同方式实现参数化多态的说法是一种过度简化。上面概述的两种替代方案是两个极端；两者之间存在许多变体。改进参数化多态实现的开发是编程语言研究的一个活跃领域。

### 8.5 子类型多态

如第6章所示，子类型只是一个子集。如果一个函数可以处理给定集合中的任何参数，那么它当然也可以处理该集合子集中的任何参数。因此，语言允许一个期望某类型t参数的函数使用t的任何子类型作为参数被调用，这是很自然的。以下是Pascal的示例：

```
type
    Day = (Mon, Tue, Wed, Thu, Fri, Sat, Sun);
    Weekday = Mon..Fri;

function nextDay(D: Day): Day;
    begin
        if D=Sun then nextDay:=Mon else nextDay:=D+1
    end;

procedure p(var D: Day; W: Weekday);
begin
  D := nextDay(D);
  D := nextDay(W)
end;
```

这段Pascal代码定义了一个名为Day的类型及其一个名为Weekday的子类型。如您所见，nextDay函数可以使用任一类型的参数调用。这是子类型多态的一个简单示例。

如果一个函数或运算符的一个或多个参数类型具有子类型，则它表现出子类型多态。

子类型多态在任何具有子类型的语言中都会自动出现。Pascal只有这一种基本的子类型。像Java这样的面向对象语言中出现了更丰富的子类型集合。本书尚未泛泛地介绍面向对象语言，也未专门介绍Java，但这里有一个Java示例来说明子类型多态的概念。想象一个涉及驾驶汽车的视频游戏。汽车知道如何做诸如响应刹车压力之类的事情，因此程序可能会定义一个名为Car的Java类，带有一个名为brake的函数。（Java类实现的函数实际上称为方法，但该术语可以等到第13章“Java初探”再说。）

```
public class Car {
  public void brake() { ... }
}
```

有些汽车比其他汽车具有更多功能。手动变速箱汽车应该知道如何做诸如响应离合器压力之类的事情，因此程序可能会定义一个名为ManualCar的Java类，带有一个额外的名为clutch的函数。

```
public class ManualCar extends Car {
  public void clutch() { ... }
}
```

声明ManualCar extends Car表示ManualCar是Car的子类型。它拥有Car的所有能力，加上一些特殊的能力。（请记住第6章的这个思考：子类型是值的子集，但它可以支持操作的超集。）

现在有一个类型（Car）和一个子类型（ManualCar），因此程序中任何接受Car类型参数的函数都会自动具有多态性——它也会接受ManualCar类型的参数。

```
void g(Car z) {
    z.brake();
}

void f(Car x, ManualCar y) {
    g(x);
    g(y);
}
```

函数g刹车其参数所指的汽车。该参数可以是Car或ManualCar——两者都知道如何刹车——或者可能是尚未见过定义的Car的其他子类型。这是子类型多态的一个示例。

子类型多态的更多细节将在第13章开始的Java讨论中介绍。

### 8.6 结论

一些语言，如Prolog、Lisp和Smalltalk，使用动态类型检查。对它们来说，多态无关紧要。这些语言提供了一种完全的自由——函数可以使用任何类型的参数调用，参数对函数的适用性不会在编译时检查。一些程序员珍视这种自由，但另一些人发现它允许太多错误在运行时之前未被发现。多态是一种在不放弃静态类型检查的好处的同时，获得动态类型检查的一些自由的方式。多态函数在编译时进行静态类型检查，不会在运行时冒类型错误的风险，但它们足够灵活，可以处理多种类型。

本章讨论了人们有时称为多态的四种编程语言现象：重载、参数强制转换、参数化多态和子类型多态。这些现象绝不是归类于多态标题下的唯一现象！以下是仅举的几个其他示例：

- 在面向对象语言中，当一个变量是可以是不同类的对象时，例如前面示例中函数g的参数z，它有时被称为多态变量。

- 在前面的示例中，ManualCar和Car都使用brake函数的相同定义。Java允许子类重写此类定义，因此ManualCar可能有一个专门的brake实现。然后示例中的调用z.brake()实际上会根据对象z的实际类调用两个不同函数中的一个。有些人使用多态一词来描述这种现象。

- 在C++中，可以使用模板来定义一种适用于整个类定义的参数化多态。Java也是如此，在Java中，参数化多态通常不是与单个函数一起使用，而是与整个类定义一起使用。在Ada中，可以对整个包定义做同样的事情。结果有时被称为多态类或多态包。

- 提供这些功能丰富集合的语言有时被称为多态语言。

当然，除此之外，多态一词在地质学、生物学以及许多其他科学中还被用来表示完全不同的含义。

尽管存在所有这些混乱，这里尝试给出几个简单的定义。多态的四个主要示例都是使函数能够处理不同类型参数的方法。至少这四个用法可以用这个定义来涵盖：

如果一个函数或运算符至少有两个可能的类型，则它是多态的。

这四个示例也可以分为两大类：临时多态和普遍多态。如果某事物可以有多个可能的类型，则它是多态的。有多少个不同的类型？

- 如果一个函数或运算符至少有两个但只有有限个可能的类型，则它表现出临时多态。

- 如果一个函数或运算符有无限多个可能的类型，则它表现出普遍多态。

当然，在任何特定的终止程序运行中，每个函数只被调用有限次，因此它只需要有限个不同的类型。普遍多态的关键在于，函数可能的类型数量没有限制。

重载是临时多态的一个示例。在重载中，函数的每个不同重载都需要不同的定义，因此程序中只能有有限个重载。函数定义（或者更准确地说，该函数名的函数定义集合）枚举了所有可能的类型。

参数强制转换也几乎肯定符合临时多态的条件。只要只有有限个不同的类型可以强制转换为给定的参数类型，函数的不同可能类型的数量也是有限的。





（可以想象一种带有某种通用强制转换的语言，允许无限多种不同的类型被强制转换为给定的参数类型。根据定义，这种情况将被归类为通用多态。）

参数多态是一种通用多态。在参数多态中，类型变量在某个无限类型宇宙中被实例化。

子类型多态几乎肯定是一种通用多态。只要某个类型有无限多种可能的子类型，任何接受该类型参数的函数本身就会拥有无限多种可能的类型。这当然适用于面向对象语言，例如带有传统子类的 Java。

下面是由此得到的分类方案：

- 1) 临时多态
  - a) 重载
  - b) 参数强制转换
- 2) 通用多态
  - a) 参数多态
  - b) 子类型多态

这看起来权威且井井有条，不是吗？但你现在知道，这些仅仅是多态的众多示例中的四个，而且它们甚至不能整齐地归入两个类别。正如第 6 章所示，类型系统常常无法进行简单的分类。

## 练习

练习 1 考虑一种未知语言，其中左结合的 + 运算符被重载为以下类型：int * real -> real、int * int -> int、real * int -> real 和 real * real -> real。假设变量 i 的类型为 int，变量 r 的类型为 real。对于下列每个表达式中的每个 + 运算符，说明使用了哪种类型的 +：

- a. i + r
- b. i++r.i
- c. i + (r + i)
- d. i+i++r*(r+i)

练习 2 大多数允许重载函数定义的语言都有这样的限制：它们不允许同一函数的两个定义仅在返回值的类型上有所不同。Ada 没有这个限制。这意味着 Ada 有时必须使用函数调用的上下文来确定使用哪个重载定义。例如，Ada 有时必须使用 c 的类型来确定在语句 c := f (a, b) 中使用 f 的哪个定义。它有时必须使用 g 的类型来确定在表达式 g ( f (a, b) ) 中使用 f 的哪个定义。即使使用了这些信息，带有重载函数调用的表达式也可能是歧义的——可能存在多种解决重载的方式。考虑类 Ada 语言中的语句 e := f ( f (a, b), f (c, d) )。给出一组重载函数 f 的类型示例，使得即使已知 a、b、c、d 和 e 的类型，该语句也是歧义的。

**练习 3** 考虑一种具有整数和实数类型的未知语言，其中 1 + 2、1.0 + 2、1 + 2.0 和 1.0 + 2.0 都是合法表达式。

- a. 解释这可能是强制转换的结果，且不使用重载。
- b. 解释这可能是重载的结果，且不使用强制转换。
- c. 解释这可能是重载和强制转换结合的结果。
- d. 解释这可能是子类型多态的结果，且不使用重载或强制转换。

**练习 4** 考虑一种具有整数和字符串类型的未知语言，其中 1 + 2 + 3 求值为 7，"1" + "2" + "3" 求值为 "123"，"1" + 2 + 3 求值为 "123"，而 1 + 2 + "3" 产生类型错误。描述一个可以解释这种情况的优先级、结合性、重载和强制转换系统。在你的系统中，求值表达式 "1" + 2 + 3 的结果是什么？

**练习 5** 为下列每个函数编写 ML 函数定义。尝试预测 ML 会为每个函数推断出什么多态类型。然后使用 ML 语言系统检查你的预测。ML 在每种情况下确定的多态类型是什么？

- a. f(x) = 1
- b. f(x,y) = 1
- c. f(x) = x
- d. f(x,y) = x
- e. f(g) = g(1)
- f. f(x,y) = g(x)
- g. f(g,x,y) = g(x,y)
- h. f(g,h,x) = g(h(x))
- i. f(g,x) = g(g(x))

### 练习 6

下面是对 ML 类型系统的一系列提议更改。（所有这些都涉及 ML 没有的子类型。）对于每一项，给出当前会产生类型错误但采用提议更改后不会产生类型错误的 ML 表达式示例，并解释该提议更改的主要优点和缺点。

- a. 将 `char` 设为 `string` 的子类型。
- b. 将 `int` 设为 `real` 的子类型。
- c. 将 (n+1)-元组设为 n-元组的子类型。例如，将 `int * int` 设为所有 n ≥ 2 的 n-元组的类型，其前两个元素的类型为 `int`。这样，`int * int` 就包含了 `int * int * int`。

## 延伸阅读

如果你喜欢尝试将多态这种不太自然的实用概念放入整齐的数学框架中，那么这篇论文就是为你写的：

Cardelli, Luca, 和 Peter Wegner. “关于理解类型、数据抽象和多态。” *计算机调查* 17, no. 4 (December 1985): 472–522.

本文介绍了本章中使用的多态类别。Java 语言定义中的引文摘自

Gosling, James, Bill Joy, Guy Steele, 和 Gilad Bracha. *Java™ 语言规范，第三版*. Boston, MA: Addison-Wesley, 2005.

![](img/59c71329d91531d37012d04b9ebf1704_154_0.png)

## 第 9 章

## 再次审视 ML

### 9.1 简介

本章继续介绍 ML。它将从一些更高级的模式匹配特性开始。在第 7 章中，你学习了模式匹配风格的函数定义：

```
fun f 0 = "zero"
| _ = "non-zero";
```

同样的模式匹配语法可以在 ML 程序的几个其他地方使用，例如 case 表达式：

```
case n of
0 => "zero" |
_ => "non-zero"
```

介绍完这些之后，本章将转向高阶函数。高阶函数是指将其他函数作为参数或将其作为返回值生成的函数。此类函数在函数式语言中的使用频率远高于传统的命令式语言。读完本章，你就会明白原因。

### 9.2 更多模式匹配

规则是一段看起来像这样的 ML 语法：

```
<rule> ::= <pattern> => <expression>
```

匹配由一个或多个用 | 标记分隔的规则组成，如下所示：

```
<match> ::= <rule> | <rule> | ' | ' <match>
```

一如既往，ML 不关心你如何跨行拆分匹配，但如果匹配中的每条规则都单独占一行，人们会更容易阅读。规则的模式一如既往地可以定义由模式匹配绑定的变量。这些定义的作用域从定义点延伸到规则末尾。规则是 ML 中的一种块。匹配中的每条规则右侧必须具有相同类型的表达式。匹配本身不是 ML 表达式，但它构成了几种不同类型 ML 表达式的一部分。你在模式匹配函数定义中已经见过类似的东西。

使用匹配的一种重要 ML 表达式是 case 表达式。其语法很简单：

```
<case-exp> ::= case <expression> of <match>
```

例如：

```
- case 1 + 1 of
= 3 => "three" |
= 2 => "two" |
= _ => "hmm";
val it = "two" : string
```

case <expression> of <match> 的值是 <match> 中第一条其模式与 <expression> 的值匹配的规则中的表达式的值。在上面的示例中，case 表达式的值为 2，它匹配模式 2，因此整个 case 表达式的值是字符串 "two"。

该示例没有使用 ML case 表达式的全部模式匹配能力。许多语言都有某种 case 构造，用于将表达式的值与编译时常数匹配，并在没有匹配时提供默认条目。但很少有语言拥有允许通用模式匹配的 case 表达式。例如，下面的表达式如果列表有三个或更多元素，则生成 x（一个 int 列表）的第三个元素；如果列表只有两个元素，则生成第二个元素；如果列表只有一个元素，则生成第一个元素；如果列表为空，则生成常数 0：



```
case x of
  | `b` :: `c` :: `t` => c
  | `b` :: `t` => b
  | a :: `>` => a
  | nil => 0
```

case 表达式可以轻松完成条件表达式所能做的一切。任何形如 if exp1 then exp2 else exp3 的表达式都可以重写为如下的两条规则的 case 表达式：

```
case exp1 of
  true => exp2
  false => exp3
```

从 ML 系统的角度来看，编写条件表达式或等价的 case 表达式没有区别。当然，从人类读者的角度来看，条件表达式更易于阅读和理解，因此只有在需要 case 表达式的额外灵活性时才应使用它。

### 9.3 函数值和匿名函数

当 ML 语言系统启动时，许多变量已经被定义和绑定。这包括所有预定义的函数（如 ord）和运算符（如 ~）：

```
- ord;
val it = fn : char -> int
- ~;
val it = fn : int -> int
```

函数名（如 ord）和运算符名（如 ~）在 ML 中与其他任何变量一样，都是变量。它们恰好最初被绑定到函数上。这就是上面示例中 ML 所报告的内容；ord 是一个值为类型 char -> int 的函数的变量，而 ~ 是一个值为类型 int -> int 的函数的变量。

定义 val x = 7 将 x 绑定到整数 7。同样，下一个示例将 x 绑定到由 ~ 运算符表示的函数。

```
- val x = ~
val x = fn : int -> int
- x 3;
val it = ~3 : int
```

如你所见，x 现在表示与 - 相同的函数。它被应用于操作数 3 以对其取负。

起初，这个概念可能难以理解，尤其是当你习惯于传统的命令式语言时。在大多数命令式语言中，函数定义为函数赋予一个唯一的、永久的名称。在 ML 中，函数并不绑定到特定的函数名称。我们可能会非正式地谈论某个 ML 程序中的“函数 f”，但更准确的说法是“当前绑定到名称 f 的函数”。函数本身没有名称，尽管一个或多个名称可能绑定到特定的函数。

那么，如何在没有名称的情况下创建函数呢？fun 语法会创建一个新函数并自动将名称绑定到该函数。但还有另一种定义函数的方法，不需要为其命名。要定义这样的匿名函数，只需给出关键字 fn 后跟一个匹配项。下面是一个使用原始 fun 语法定义的名为 f 的函数，它将 2 加到其整数参数上：

```
- fun f x = x + 2;
val f = fn : int -> int
- f 1;
val it = 3 : int
```

下面是使用 fn 表达式定义的匿名函数进行的相同计算：

```
- fn x => x + 2;
val it = fn : int -> int
- (fn x => x + 2) 1;
val it = 3 : int
```

匿名函数 fn x => x + 2 与名为 f 的函数完全相同，并可以以完全相同的方式应用于参数。事实上，fun 所做的现在可以用 val 和 fn 来定义，因为 fun f x = x + 2 与 val f = fn x => x + 2 的效果相同。

当你只需要在一个地方使用一个小函数，并且不想通过给该函数命名来使程序变得臃肿时，匿名函数非常有用。例如，假设一个名为 quicksort 的排序函数接受两个输入——要排序的列表和一个决定一个元素是否应排在另一个元素之前的比较函数。（如果你完成了第 7 章的练习 7，你就实现了这样的函数。）比较函数很简单。像这样用一个命名函数来使程序变得臃肿似乎很丑陋：

```
fun intBefore (a,b) = a < b;
val intBefore = fn : int * int -> bool
- quicksort ([1,4,3,2,5], intBefore);
val it = [1,2,3,4,5] : int list
```

更简单的方法是在需要的地方直接创建一个匿名比较函数，如下面两个示例所示：

```
- quicksort ([1,4,3,2,5], fn (a,b) => a < b);
val it = [1,2,3,4,5] : int list
- quicksort ([1,4,3,2,5], fn (a,b) => a > b);
val it = [5,4,3,2,1] : int list
```

还有更简短的方法来编写前两个示例。那些示例中的匿名比较函数所做的正是 < 和 > 运算符所做的。为什么不直接将 < 和 > 运算符用作比较函数呢？不幸的是，我们不能直接写 quicksort (x, <)，因为 ML 期望 < 作为二元运算符使用。但有一种方法可以提取运算符所表示的函数：op 关键字。表达式 op < 的值是运算符 < 使用的函数。使用这个技巧，我们可以简单地写：

```
- quicksort ([1,4,3,2,5], op <);
val it = [1,2,3,4,5] : int list
- quicksort ([1,4,3,2,5], op >);
val it = [5,4,3,2,1] : int list
```

大多数函数式语言都有类似于 ML 的 fn 表达式的表达式，其值是一个匿名函数？

### 9.4 高阶函数和柯里化

每个函数都有一个阶，定义如下：

不将任何函数作为参数且不返回函数值的函数具有阶 1。

将函数作为参数或返回函数值的函数具有阶 n+1，其中 n 是其最高阶参数或返回值的阶。

阶为 n 的函数称为 n 阶函数，任何阶大于 1 的函数称为高阶函数。高阶函数在 ML 等函数式语言中的使用频率远高于命令式语言。

如你所知，ML 中的函数恰好接受一个参数。你已经看到一种将多个参数塞进函数的方法，即将元组作为参数传递。还有另一种使用高阶函数的方法。你可以编写一个接受第一个参数并返回另一个函数的函数。新函数接受第二个参数并返回最终结果。这个技巧称为柯里化。下一个示例展示了一个带元组参数的函数 f 和一个执行相同操作的柯里化函数 g：

```
- fun f (a,b) = a + b;
val f = fn : int * int -> int
- fun g a = fn b => a + b;
val g = fn : int -> int -> int
- f (2,3);
val it = 5 : int
- g 2 3;
val it = 5 : int
```

函数 g 接受第一个参数并返回一个匿名函数，该匿名函数接受第二个参数并返回和。请注意，f 和 g 的调用方式不同。f 期望一个元组，但 g 只期望第一个整数参数。因为 ML 中的函数应用是左结合的，表达式 g 2 3 表示 (g 2) 3；即，先将 g 应用于参数 2，然后将得到的函数（g 返回的匿名函数）应用于参数 3。

调用 g 时不必创建元组，但这并不是柯里化的主要优势。真正的优势是我们可以调用柯里化函数，只传递其中一些参数，并将其余参数留到以后。例如，我们可以只用第一个参数调用 g：

```
- val add2 = g 2;
val add2 = fn : int -> int
- add2 3;
val it = 5 : int
- add2 10;
val it = 12 : int
```

1. 使用 fun 的定义与使用 val 和 fn 的定义之间实际上存在微妙但重要的区别。由 fn 生成的 f 的定义的作用域包括正在定义的函数体，而由 val f = fn 生成的 f 的定义的作用域不包括。因此，只有 fun 版本可以是递归的。

2. 值为匿名函数的表达式的想法可以追溯到 Lisp 的早期版本，Lisp 使用名称 'lambda' 来表示类似于 ML 中 fn 的东西。在理论形式中，这个想法可以追溯到称为 'lambda calculus' 的数学分支，它使用希腊字母 lambda (λ) 来引入函数，以此符号来操作匿名函数。这个名称已经变得通用，因此任何类似于 ML 的 fn 表达式的表达式都称为 'lambda 表达式'。

3. “柯里化”得名并非源于辛辣食物，而是源于数学家 Haskell Brooks Curry（1900–1982），他对函数式编程的数学理论做出了重要贡献。还有一种主要的函数式编程语言以他的名字命名：Haskell。





这里使用 g 创建了一个名为 add2 的函数，它知道如何将 2 加到任何参数上。实际上，add2 是 g 的一个专门版本，第一个参数固定为 2，但第二个参数仍然是开放的。

作为一个更实际的例子，想象将快速排序函数定义为柯里化函数，它先接受比较函数，再接受要排序的列表。因此它将具有以下类型：

```
('a * 'a -> bool) -> 'a list -> 'a list
```

我们可以以通常的方式使用这个柯里化的快速排序，一次性提供所有参数：

```
- quicksort (op <) [1,4,3,2,5];
val it = [1,2,3,4,5] : int list
```

或者我们可以通过只提供第一个参数来使用它创建专门的排序函数，如下所示：

```
- val sortBackward = quicksort (op >);
val sortBackward = fn : int list -> int list
- sortBackward [1,4,3,2,5];
val it = [5,4,3,2,1] : int list
```

如你所见，柯里化的快速排序比以元组形式接受参数的快速排序更有用。

当然，柯里化可以推广到任意数量的参数。下面是一个将三个数字相加的示例，先使用元组，然后使用柯里化形式：

```
- fun f (a,b,c) = a + b + c;
val f = fn : int * int * int -> int
- fun g a = fn b => fn c => a + b + c;
val g = fn : int -> int -> int -> int
- f (1,2,3);
val it = 6 : int
- g 1 2 3;
val it = 6 : int
```

一旦你确定理解了这些柯里化示例的工作原理，就可以告诉你一个小秘密：编写柯里化函数有一种更简单的方法。例如，这两个定义做的事情完全一样：

```
fun g a = fn b => fn c => a + b + c;
fun g a b c = a + b + c;
```

第二种写法更短，但含义相同。ML 将其视为第一种写法的缩写。本节一开始向你展示了如何编写

### 9.5 预定义高阶函数

本节将使用三个重要的预定义高阶函数：map、foldr 和 foldl。（从名称你可能猜到，foldr 和 foldl 非常相似，只有一个微妙但重要的区别。）一旦你熟悉使用这些函数，你会发现它们非常有用。本章末尾的练习将让你了解这些函数的多功能性。

### map 函数

map 函数用于将某个函数应用于列表的每个元素，收集结果列表。例如：

```
- map (fn x => ~x) [1,2,3,4];
val it = [~1,~2,~3,~4] : int list
```

这个示例将否定函数 ~ 应用于列表 [1,2,3,4] 的每个元素。结果是原始列表，其中每个元素都被取反。以下是其他一些示例：

```
- map (fn x => x + 1) [1,2,3,4];
- val it = [2,3,4,5] : int list
- map (fn x => x mod 2 = 0) [1,2,3,4];
- val it = [false,true,false,true] : bool list
- map (op +) [(1,2),(3,4),(5,6)];
- val it = [3,7,11] : int list
```

最后一个示例将 + 运算符的函数应用于一对列表。结果是由每对形成的和的列表。

从 map 的调用方式可以看出它是一个柯里化函数。它接受两个参数，但它们不是作为元组分组在一起的。它的类型是：

```
('a -> 'b) -> 'a list -> 'b list
```

如果你只用第一个参数调用它，你会得到一个使用固定函数转换列表的函数。例如：

```
- val f = map (op +);
val f = fn : int * int list -> int list
- f [(1,2),(3,4)];
val it = [3,7] : int list
```

使用 map 时最重要的是记住，结果将始终是一个与输入列表长度相同的列表。当你有一个需要解决的问题，涉及将一个列表转换为另一个长度相同的列表，并且输出列表的每个元素仅取决于输入列表的相应元素时，你可能可以使用 map 来解决问题。如果不满足这些要求，你可以改用 foldr 或 foldl。

### foldr 函数

foldr 函数用于将列表的所有元素合并为一个值。这个示例将列表的所有元素相加：

```
- foldr (op +) 0 [1,2,3,4];
```

foldr 函数接受三个参数：一个函数 f、一个起始值 c 和一个值列表 [x1, ..., xn]。它从最右侧的元素 xn 开始，计算 f(xn, c)。然后它折叠下一个元素 xn-1，计算 f(xn-1, f(xn, c))。它以这种方式继续，直到所有元素都被合并。结果是

```
f x1 (f x2 ... f xn (f xn c))...)
```

例如，foldr (op +) 0 [1,2,3,4] 通过计算 1+(2+(3+(4+0))) 将列表相加。以下是 foldr 的实际应用：

```
- foldr (op +) 0 [1,2,3,4];
- val it = 10 : int
- foldr (op * ) 1 [1,2,3,4];
- val it = 24 : int
- foldr (op ^) "" ["abc","def","ghi"];
- val it = "abcdefghi" : string
- foldr (op ::) [5] [1,2,3,4];
val it = [1,2,3,4,5] : int list
```

你注意到表达式 (op * ) 中 * 后面的空格了吗？如果不加额外空格就写这个表达式，会让 ML 困惑，因为 * ) 用于关闭 ML 注释。

从 foldr 的调用方式可以看出它是一个柯里化函数。它接受三个参数，但不是作为元组分组在一起的。这是它的类型：

```
('a * 'b -> 'b) -> 'b -> 'a list -> 'b
```

使用 foldr 的一种常见方法是给它前两个参数，但不给第三个。结果是一个接受列表并用固定函数和初始值对其进行折叠的函数：

```
- val addup = foldr (op +) 0;
val addup = fn : int list -> int
- addup [1,2,3,4,5];
val it = 15 : int
```

上面的示例展示了 foldr 与运算符一起使用：op +、op :: 等等。在本章末尾的练习中，你很少会发现有一个运算符正好执行你需要的功能。通常，你必须为 foldr 编写一个小的匿名函数，因此调用看起来更像这样：

```
foldr (fn (a,b) => function body) c x
```

在这里，c 是折叠的起始值——通常是一个常数——而 x 是输入列表。使用 foldr 的一些重要提示：

- 在匿名函数的第一次调用中，a 将是列表 x 中的最右侧元素，b 将是起始值 c。
- 在匿名函数的每次后续调用中，a 将是列表 x 中的下一个元素，b 将是迄今累积的结果——即匿名函数返回的前一个值。
- 这些值都具有相同的类型：b、c、匿名函数返回的值以及 foldr 返回的值。
- 列表 x 中元素的类型与 a 的类型相同。
- 起始值 c 是当列表 x 为空时 foldr 将返回的值。

这些提示可以帮助你弄清楚如何使用 foldr 来解决编程问题。例如，假设你想编写一个函数 thin，它接受一个 int 列表并返回相同的列表，但消除所有负数。你可以排除使用 map，因为结果列表不一定与输入列表长度相同。因此，你从上面描述的模式开始：

```
fun thin L = foldr (fn (a,b) => function body) c L;
```

结果应该是一个 int 列表，因此 b、c 和匿名函数返回的值也必须是 int 列表类型。此外，如果输入列表 L 是空列表，输出也应该是空列表；因此起始值 c 应该是 []。剩下要做的就是编写匿名函数的主体。它接受一个 int a 和一个 int 列表 b，并返回 a::b（如果 a 要累积到结果中）或仅 b（如果 a 要被省略）。这只是

```
fun thin L =
foldr (fn (a,b) => if a < 0 then b else a::b) [] L;
```

### foldl 函数

与 foldr 类似，foldl 函数用于将列表的所有元素合并为一个值。事实上，foldr 和 foldl 有时会产生相同的结果：

```
- foldl (op +) 0 [1,2,3,4];
val it = 10 : int
- foldl (op *) 1 [1,2,3,4];
val it = 24 : int
```

关于如何使用 foldr 的所有提示也适用于 foldl，只有一个微妙的区别：foldl 从列表中最左侧的元素开始，并从左到右进行。

foldl 函数接受与 foldr 相同的三个参数：一个函数 f、一个起始值 e 和一个值列表 [x1, ..., xn]。它从最左侧的元素 x1 开始，计算 f(x,e)。然后它折叠下一个元素 x2，计算 f(x2,f(x,e))。它以这种方式继续，直到所有元素都被合并。结果是

```
f(xn,f(xn-1,...f(x2,f(x,e))...))
```

例如，foldl (op +) 0 [1,2,3,4] 通过计算 4+(3+(2+(1+0))) 将列表相加。将此与 foldr 计算的函数进行比较。foldr 函数从列表的最右侧元素开始；foldl 函数从列表的最左侧元素开始。对于结合律和交换律都成立的运算，如加法和乘法，这种差异是不可见的。对于其他运算，如连接，差异很大。比较这些 foldr 和 foldl 结果：

```
- foldr (op ^) "" ["abc","def","ghi"];
val it = "abcdefghi" : string
- foldl (op ^) "" ["abc","def","ghi"];
val it = "ghidefabc" : string
- foldr (op -) 0 [1,2,3,4];
val it = -2 : int
- foldl (op -) 0 [1,2,3,4];
val it = 2 : int
```

### 9.6 结论

本章介绍了 ML 的以下部分：

- match 的一般语法。
- case 表达式（使用 match）。
- 函数值和匿名函数的概念。





- 用于创建匿名函数的 fn 表达式（使用匹配）。
- 高阶函数的概念。
- 柯里化的概念。
- 编写柯里化函数的长形式和短形式。
- 预定义的、柯里化的、高阶函数 map、foldr 和 foldl。

## 练习

前 25 个练习都应该使用 map、foldr 或 foldl 编写单行解答。当然，你也可以使用其他预定义函数，但不要编写任何额外的命名函数，也不要使用显式递归。如果你需要辅助函数，请使用匿名函数。例如，如果问题说“编写一个函数 add2，它接受一个 int 列表并返回在每个元素上加 2 后的相同列表”，你的答案应该是

```
fun add2 x = map (fn a => a + 2) x;
```

你之前见过其中一些问题。现在的诀窍是以这种新的、简洁的形式来解决它们。

**练习 1** 编写一个类型为 int list -> real list 的函数 il2rl，它接受一个整数列表并返回将相同数字转换为 real 类型的列表。例如，如果你求值 il2rl [1,2,3]，你应该得到 [1.0,2.0,3.0]。

**练习 2** 编写一个类型为 char list -> int list 的函数 ordlist，它接受一个字符列表并返回这些字符的整数代码列表。例如，如果你求值 ordlist [#"A",#"b",#"C"]，你应该得到 [65,98,67]。

**练习 3** 编写一个类型为 int list -> int list 的函数 squarelist，它接受一个整数列表并返回这些整数的平方列表。例如，如果你求值 squarelist [1,2,3,4]，你应该得到 [1,4,9,16]。

**练习 4** 编写一个类型为 (int * int) list -> int list 的函数 multpairs，它接受一个整数对列表并返回每对的乘积列表。例如，如果输入是 [(1,2) , (3,4)]，你的函数应该返回 [2,12]。

**练习 5** 编写一个类型为 `int list -> int -> int list` 的函数 `inclist`，它接受一个整数列表和一个整数增量，并返回相同的整数列表，但将整数增量加到每个元素上。例如，如果你求值 `inclist [1,2,3,4] 10`，你应该得到 `[11,12,13,14]`。注意该函数是柯里化的。

**练习 6** 编写一个类型为 `int list -> int` 的函数 `sqsum`，它接受一个整数列表并返回这些整数的平方和。例如，如果你求值 `sqsum [1,2,3,4]`，你应该得到 30。

**练习 7** 编写一个类型为 `bool list -> bool` 的函数 `bor`，它接受一个布尔值列表并返回它们的逻辑或。如果列表为空，你的函数应该返回 `false`。

**练习 8** 编写一个类型为 `bool list -> bool` 的函数 `band`，它接受一个布尔值列表并返回它们的逻辑与。如果列表为空，你的函数应该返回 `true`。

**练习 9** 编写一个类型为 `bool list -> bool` 的函数 `bxor`，它接受一个布尔值列表并返回它们的逻辑异或。（如果列表中 `true` 值的数量为奇数，则应返回 `true`；如果为偶数，则应返回 `false`。）如果列表为空，你的函数应该返回 `false`。

**练习 10** 编写一个类型为 `'a list -> 'a list` 的函数 `duplist`，其输出列表与输入列表相同，但将输入列表中的每个元素连续重复两次。例如，如果输入列表是 `[1,3,2]`，输出列表应该是 `[1,1,3,3,2,2]`。如果输入列表是 `[]`，输出列表应该是 `[]`。

**练习 11** 编写一个类型为 `'a list -> int` 的函数 `mylength`，它返回列表的长度。（当然，你不能使用预定义的 `length` 函数来做这件事。）

**练习 12** 编写一个类型为 `int list -> real list` 的函数 `ll2absl`，它接受一个整数列表并返回包含这些整数绝对值（转换为实数）的列表。

**练习 13** 编写一个类型为 `bool list -> int` 的函数 `truecount`，它接受一个布尔值列表并返回列表中 true 的数量。

**练习 14** 编写一个类型为 `(int * int) list -> int list` 的函数 maxpairs，它接受一个整数对列表并返回每对中最大元素的列表。例如，如果你求值 `maxpairs [(1,3), (4,2), (~3,~4)]`，你应该得到 `[3, 4, ~3]`。

**练习 15** 编写一个函数 myImplode，其工作方式与预定义的 `implode` 完全相同。换句话说，它应该是一个类型为 `char list -> string` 的函数，它接受一个字符列表并返回包含相同字符（按相同顺序）的字符串。

**练习 16** 编写一个类型为 `'a list list -> 'a list` 的函数 lconcat，它接受一个列表的列表作为输入，并返回按顺序将输入列表连接在一起形成的列表。例如，如果输入是 `[[1,2], [3,4,5,6], [7]]`，你的函数应该返回 `[1,2,3,4,5,6,7]`。（有一个名为 `concat` 的预定义函数具有此功能，当然你不应该使用它。）

**练习 17** 编写一个类型为 `int list -> int` 的函数 max，它返回整数列表中最大的元素。如果列表为空，你的函数无需表现良好。

**练习 18** 编写一个类型为 `int list -> int` 的函数 min，它返回整数列表中最小的元素。如果列表为空，你的函数无需表现良好。

**练习 19** 编写一个类型为 `''a * ''a list -> bool` 的函数 member，使得当且仅当 `e` 是列表 `L` 的元素时，`member (e, L)` 为 true。

**练习 20** 编写一个类型为 `'a list -> 'a list -> 'a list` 的函数 append，它接受两个列表并返回将第二个列表追加到第一个列表末尾的结果。例如，`append [1,2,3] [4,5,6]` 应该求值为 `[1,2,3,4,5,6]`。不要使用预定义的追加实用程序，如 `@` 运算符或 `concat` 函数。注意该函数是柯里化的。

**练习 21** 定义一个类型为 `int * int list -> int list` 的函数 less，使得 `less (e, L)` 是 `L` 中所有小于 `e` 的整数的列表（顺序任意）。

**练习 22** 编写一个类型为 `int list -> int list` 的函数 evens，它接受一个整数列表并返回原始列表中所有偶数元素的列表（保持原始顺序）。例如，如果你求值 evens [1,2,3,4]，你应该得到 [2,4]。

**练习 23** 编写一个类型为 `('a * 'b) list -> 'a list * 'b list` 的函数 `convert`，它将一对列表转换为列表对，保持元素顺序。例如，`convert [(1,2),(3,4),(5,6)]` 应该求值为 `([1,3,5],[2,4,6])`。

**练习 24** 定义一个与 `map` 具有相同类型和行为的函数 `mymap`，但不使用 `map`。（注意这仍然应该是一行代码：使用 `foldl` 或 `foldr`。）

**练习 25** 使用多项式的（实数）系数列表来表示多项式，从常数项系数开始，只到必要的最高次项。例如，`3x^2 + 5x + 1` 将被表示为列表 `[1.0,5.0,3.0]`，而 `x^2 - 2x` 表示为 `[0.0,-2.0,0.0,1.0]`。编写一个类型为 `real list -> real -> real` 的函数 `eval`，它以这种方式接受一个多项式和 `x` 的值，并返回该多项式在给定 `x` 处的值。例如，`eval [1.0,5.0,3.0] 2.0` 应该求值为 `23.0`，因为当 `x = 2` 时，`3x^2 + 5x + 1 = 23`。（这与第 7 章的练习 5 相同，只是现在它是一个柯里化函数，并且必须写成一行代码。）

剩下的这些练习不是一行代码。它们应该在不使用 `map`、`foldl` 或 `foldr` 的情况下编写。

**练习 26** 定义一个与 `map` 具有相同类型和行为的函数 `mymap2`。（这与练习 24 类似，但那个练习要求使用 `foldl` 或 `foldr`，而这个练习禁止使用它们。）

**练习 27** 定义一个与 `foldr` 具有相同类型和行为的函数 `myfoldr`。

**练习 28** 定义一个与 `foldl` 具有相同类型和行为的函数 `myfoldl`。

## 第 10 章 作用域

![](img/59c71329d91531d37012d04b9ebf1704_169_0.png)

### 10.1 简介

想象一个每个人都必须拥有唯一姓名的世界。在某些方面，这将是一个更简单的世界。你可以说，“我昨天碰到了鲍勃”，没有人需要问，“哪个鲍勃？”但在其他方面，这将是一个复杂得多的世界。给新生儿取名的任务将是艰巨的。所有好听的短名字很快就会被用完。即使你发明了一个看起来奇怪的长名字，其他人也可能同时为他们的孩子发明同样的名字。

当然，我们无需坚持唯一姓名也能相处融洽。虽然有很多名叫鲍勃的人，但这一事实并不会使所有带有“鲍勃”的交流都变得含糊不清。在许多情况下，上下文清楚地表明指的是哪个人；在其他情况下，说话者可以添加更多信息（例如鲍勃的姓氏）。虽然这有点麻烦，但比试图确保每个人都有唯一姓名要容易得多。

出于大致相同的原因，现代编程语言不坚持变量名唯一。请考虑 ML 程序的这段片段：



```
fun square n = n * n;
fun double n = n + n;
```

这段代码包含两个不同的变量，碰巧都命名为 n。对现代程序员来说，这显而易见且自然。要求程序中名称 n 只能使用一次是不切实际的，尤其是程序通常由许多独立开发的部分组成。事实上，除了像 Fortran 和 Basic 这样的旧语言的一些早期方言之外，很难想到有任何语言强迫程序员为所有变量想出唯一的名称。

当一种语言允许不同变量使用相同名称时，它必须有某种方式来确保名称的每次使用都无歧义。这意味着必须有某种方式来控制定义的作用域。即使没有名称冲突，程序员也常常希望控制定义的作用域，使一些定义在程序中广泛可见，而另一些则受到限制。本章探讨作用域问题及一些常见解决方案。

本章在作用域方面面临的困难，与第 6 章在类型方面遇到的困难类似。作用域问题有许多不同的解决方案——通常每种编程语言中会同时存在几种解决方案——将它们全部列举出来会是枯燥的工作。本章并非作用域百科全书，只是对作用域问题的一些常见解决方案进行快速概览。

### 10.2 定义与作用域

在探讨控制定义作用域的问题之前，让我们先退一步，定义这些术语。决定哪个定义应适用于名称的某个特定实例的问题，只是另一种绑定问题，如第 4 章所介绍的。当存在同名的不同变量时，该名称就有不同的可能绑定。名称的每次出现都必须绑定到其中一个变量上。语言必须指定在每种情况下如何决定使用哪个绑定。这个绑定问题不仅适用于变量，还（取决于语言）适用于可能绑定到名称的其他事物——函数、类型、常量、类等等。

编程语言提供了许多不同的方式来为名称设置可能的绑定。此类定义的术语因语言而异；有时使用“定义”一词，有时使用“声明”，有时两个术语都用来表示略有不同的含义。本书将始终使用“定义”。

定义是为名称建立可能绑定的任何事物。

在 ML 中，你已经见过函数定义：

```
fun square n = n * n;
```

这为名称 square 建立了一个可能的绑定。相同的名称可以在程序的其他地方用于不同的事物。它还为名称 n（square 函数的形式参数）建立了一个可能的绑定。因此，这个示例包含两个不同的定义。该函数可以合法地写成如下形式：

```
fun square square = square * square;
```

这为名称 square 建立了两个可能的绑定；它可以绑定到函数，也可以绑定到函数的参数。ML 对此没有问题。根据 ML 的规则，函数体内出现的 square 应绑定到参数，而函数体外出现的 square 应绑定到函数。（你将在下面了解更多关于 ML 规则的内容。）

下一个示例展示了 Pascal 中一些常量、类型和变量名称的定义：

```
const
  Low = 1;
  High = 10;
type
  ints = array [Low..High] of Integer;
var
  X: Ints;
```

同样，这些定义为名称建立了可能的绑定。Low 和 High 可以绑定到整数常量，Ints 可以绑定到数组类型，X 可以绑定到变量。但是，这些相同的名称也可以在程序的其他地方被重新用于完全不同的目的。

并非所有定义都是显式的。包括 Fortran、PL/I 和 Basic 的方言在内的一些语言具有隐式变量定义。当 Fortran 程序使用未显式定义的名称时，Fortran 将其视为一个变量——如果名称以 'I' 到 'N' 之间的字母开头，则为整数变量，否则为实数变量。你可以说，未定义名称的首次使用被视为该变量的隐式定义。或者，你也可以同样地说，所有名称都有作为变量的预建立可能绑定。

问题依然存在，哪个定义适用于名称的每次出现？

当给定定义控制名称出现的绑定时，该名称的出现就*处于该定义的作用域内*。

修订前面的示例：

```
- fun square square = square * square;
val square = fn : int -> int
- square 3;
val it = 9 : int
```

square 有两个定义。函数体中出现的两个 square 处于第二个定义的作用域内（square = 函数的参数）。函数定义之后出现的 square 处于第一个定义的作用域内（square = 函数）。ML 如何做出此决定将在稍后说明。

因此，需要一种控制定义作用域的方法。接下来的几节将探讨几种不同的方法。

### 10.3 使用块进行作用域控制

大多数现代编程语言使用*块*来至少解决作用域问题的一部分。

块是任何包含定义且还包含这些定义适用的程序区域的语言结构：

ML 中的 *let* 构造是块的一个示例。

```
let
  val x = 1;
  val y = 2;
in
  x + y
end
```

如你所见，*let* 构造包含定义（我们示例中的 x 和 y），并且完全包含这些定义适用的程序区域——从每个定义的位置到最终的 *end*。

ML let 表达式是块的一个很好示例，因为它没有其他用途。它所做的只是包含定义，加上一个这些定义适用的表达式。许多其他类型的语言结构有其他用途，也充当块。在 ML 中，fun 定义的明显目的是定义函数。但 fun 定义也充当块：

```
fun cube x =
  x * x * x;
```

这包含 x 的定义。它还完全包含该 x 可见的程序区域——即函数体表达式。对于模式匹配函数，我们实际上会得到多个块：

```
fun f (a : b :: _) = a + b
    f [a] = a
    f [] = 0;
```

第一个模式引入了 a 和 b 的定义，这些定义仅在第一个表达式（a + b）中适用。第二个模式引入了另一个 a 的定义，该定义仅在第二个表达式中适用。一般来说，每个模式可以引入定义，这些定义仅在相应的表达式中适用。

在 C 语言中，你可以使用大括号将语句收集到单个复合语句中。例如，你可以将复合语句用作循环体：

```
while (i < 0) {
    p += i * i * i;
    q += i * i * i;
    i -= step;
}
```

C 中的任何复合语句也可以充当块。它可以以变量定义开头，这些定义通常从定义位置适用到右大括号。例如，上面的循环可以重写为

```
while (i < 0) {
    int c = i * i * i;
    p += c;
    q += c;
    i -= step;
}
```

不同语言中许多不同的结构充当块。人们过去使用“块结构化”一词来指代使用某种块来划分作用域的语言。今天，由于几乎所有现代语言都是块结构化的，很少有人费心做出这种区分。

块将定义与程序文本的特定区域关联起来。这使得很容易弄清楚哪个名称的定义控制该名称特定出现的绑定。只有一个问题：如果一个块包含另一个块，并且外部块和内部块都有相同名称的定义，会发生什么？例如，这个 ML 表达式的值应该是多少？

```
let
  val n = 1
in
  let
    val n = 2
  in
    n
  end
end
```

在 ML 中，该表达式的值为 2。在内部块中，n 的内部定义会覆盖外部定义。

如前所述，大多数现代语言都有某种形式的块。事实上，大多数现代语言都有可以嵌套的块，并且大多数允许在外部块中定义名称，然后在内部块中重新定义。因此，大多数现代语言与前面的 ML 示例有完全相同的问题，并使用相同的规则或其某个小变体来解决。这可能被称为经典块作用域规则：

> 定义的作用域是包含该定义的块，从定义位置到块结束，减去内部块中同名重新定义的作用域。

与往常一样，有许多小变体。例如，Scheme（Lisp 的一种现代方言）有三个略有不同的块构造，类似于 ML 的 let，称为 let、let* 和 letrec，它们仅在定义作用域的精确起点上有所不同。C++ 具有类似 C 的块结构，但允许变量定义和语句交错。在 C 中，所有定义都必须位于块的开头。Java 具有类似 C++ 的块结构，但出于人们阅读时容易混淆的理由，禁止在内部块中重新定义。Ada 有一种有趣的方式，允许内部块访问外部块的定义，即使名称已被重新定义。





### 10.4 带标签命名空间的作用域

大多数现代语言除了块之外，还提供某种带标签的命名空间：

> 带标签的命名空间是任何包含定义以及这些定义适用的程序区域的语言构造，并且还有一个可以用于从构造外部访问这些定义的名称。

ML 有一种称为结构的带标签命名空间。下面是一个示例：

```
structure Fred = struct
   val a = 1;
   fun f x = x + a;
end;
```

结构内部是一系列定义。在上面的示例中，变量 a 的定义在函数 f 的函数体中可见。结构内定义的作用域从定义点延伸到结构结束，就像在块中一样。结构甚至可以嵌套，就像块一样。在结构之外，名称 a 和 f 未定义，同样就像在块中一样。但与块中的定义不同，ML 结构中的定义可以通过使用结构的名称从结构外部访问。我们可以从结构外部访问变量 a，方式为 Fred.a，访问函数 f 的方式为 Fred.f。

ML 结构是带标签命名空间的一个很好示例，因为它不服务于其他目的。C++ 也有一个简单的带标签命名空间，使用（恰如其分）关键字 namespace。Modula-3 有 module；Ada 称其为 package。Java 也使用 package 作为一种带标签命名空间，但与 Ada 的非常不同。充当带标签命名空间的构造也可能服务于其他目的。在面向对象语言中，类的定义通常充当带标签命名空间。在 C++ 和 Java 中都是如此。例如，这个 Java 类定义了名为 min 和 max 的整数变量：

```
public class Month {
   public static int min = 1;
   public static int max = 12;
}
```

这些变量在类中的任何其他定义内可见，而从类外部则可以引用为 Month.min 和 Month.max。当然，类在 Java 中还服务于完全不同的另一个目的，这将在第 13 章中展示。

为什么这么多语言都有带标签命名空间？有什么优势？

一个优势是带标签命名空间减少了“命名空间污染”。如果你引入一个具有广泛（也许是全局）作用域的定义，你就会面临本章引言中提到的唯一命名问题。程序员自然希望选择容易记住、有意义的名称，如 min 和 max，但大型程序可能有许多不同的变量都可以合理地使用这些名称。可能有一个 max month、一个 max weight 和一个 max bid。它们不能在同一个命名空间中都称为 max，但可以在不同的命名空间中称为 Month.max、Weight.max 和 Bid.max。当然，使用命名约定也能完成同样的事情。名为 maxMonth、maxWeight 和 maxBid 的变量可以在同一个命名空间中。但是，使用带标签命名空间还有其他优势。

像块一样，命名空间包含一个程序区域，其中它们的定义直接适用。如果命名空间中的定义在逻辑上相关（如果程序设计良好，它们确实相关），这很有用。在 Month 的上下文中，使用短名称 max 和 min 是有意义的。仅使用命名约定无法做到这一点。

但还有更多。一旦将相关定义收集到命名空间中，你有时会发现它们并非都对该命名空间外部有用。例如，假设你正在实现一种支持 create、insert、search 和 delete 操作的字典。你从一个名为 dictionary 的命名空间开始，如下面的大纲所示（这是原型，不打算用于任何特定语言）：

```
namespace dictionary contains
  a function definition for create
  a function definition for insert
  a function definition for search
  a function definition for delete
end namespace
```

你决定使用哈希表实现它，因此添加了 hashTable 类型、hash 函数、initialSize 常量和 reallocate 函数（如果表格增长过大则重新分配表格）。现在你有

```
namespace dictionary contains
  a constant definition for initialSize
  a type definition for hashTable
  a function definition for hash
  a function definition for reallocate
  a function definition for create
  a function definition for insert
  a function definition for search
  a function definition for delete
end namespace
```

然后你意识到，尽管 initialSize、hashTable、hash 和 reallocate 是解决方案的重要组成部分，但你不希望程序的其他部分使用它们。你希望程序的其余部分只使用原始接口，而不依赖于这种特定实现。这也是一个很好的冲动；将 dictionary 变为抽象数据类型（implementation concealed 的数据类型）有助于使该部分程序更具可重用性和可维护性。但这里的重点不在于抽象数据类型，而在于信息隐藏。许多程序员从痛苦的经验中学到，最好保持作用域较小。出于某种原因，你可能会发现命名空间中的某些定义不需要对外部可见。在此示例中，程序的其他部分不应访问 dictionary.initialSize 等实现细节。

为了迎合程序员隐藏信息的愿望，大多数命名空间构造都有某种方法来允许命名空间的一部分保持私有。似乎有两种一般方法。一种是让命名空间定义每个定义的可见性，如下所示：

```
namespace dictionary contains
  private:
    a constant definition for initialSize
    a type definition for hashTable
    a function definition for hash
    a function definition for reallocate
  public:
    a function definition for create
    a function definition for insert
    a function definition for search
    a function definition for delete
end namespace
```

这是 C++ 类采用的方法。另一种方法是为命名空间的预期接口提供单独的定义。正如示例所示，这更啰嗦，但也更灵活。（请注意，接口中的定义给出了名称及其类型，但不提供更多定义内容——例如，不提供函数的函数体。你将在下面关于单独编译的讨论中看到更多内容。）

```
interface dictionary contains
  a function type definition for create
  a function type definition for insert
  a function type definition for search
  a function type definition for delete
end interface
```

```
namespace myDictionary implements dictionary contains
  a constant definition for initialSize
  a type definition for hashTable
  a function definition for hash
  a function definition for reallocate
  a function definition for create
  a function definition for insert
  a function definition for search
  a function definition for delete
end namespace
```

这是 ML 结构采用的方法。（在 ML 中，接口定义称为签名。）这也是 Modula-3 采用的方法。其他一些语言，包括 Ada 和 Java，将两种方法结合起来。²

### 10.5 带原始命名空间的作用域

以下是 ML 中不应做的事情：

```
- val int = 3;
val int = 3 ; int
```

正如本示例所示，拥有一个名为 int 的变量是完全合法的。ML 不会因此混淆，也不会以某种方式丢失其将 int 作为原始类型的定义。我们甚至可以写

```
- fun f int = int * int;
val f = fn : int -> int
- f 3;
val it = 9 : int
```

通常，ML 中的短语 int * int 将是一个类型（int 值对的类型）。但 ML 的语法将类型和表达式牢牢分开。ML 的语法在特殊位置（例如类型注解中的冒号之后）指定类型，因此 ML 语言系统始终知道它是在查找类型还是其他东西。我们甚至可以将前面的示例重写为：

```
fun f(int : int) = (int : int) * (int : int);
```

2. 带标签命名空间通常是现代编程语言中最难理解和正确使用的部分之一。许多语言有几种不同类型的带标签命名空间，它们相互交互。例如，Java 类是一种带标签命名空间。它们可以实现接口（另一种带标签命名空间）；它们包含在 Java 包中（另一种带标签命名空间）；它们可以嵌套；它们可以是子类。所有这些都导致比“公共”和“私有”多得多的可见性级别，并让各级经验的程序员感到困惑。





ML 语言系统知道 `(int : int)` 中的第一个 `int` 是变量，第二个是类型。正因为这种隔离，ML 可以自由地将类型名称的绑定与其他绑定分开保存。它有两个独立的命名空间——两个独立的名称和定义集合。每当它遇到类似 `fun f (x : y)` 的东西时，它会在普通命名空间中查找 `x` 的定义，但在类型命名空间中查找 `y` 的定义。

这些命名空间对作用域有显著影响。请回顾，当一个定义管辖该名称出现的绑定时，该名称的出现就处于该定义的作用域之中。因此，在类似 `fun f (int:int)` 的东西中，第一个 `int` 处于一个定义的作用域内，而第二个 `int` 处于另一个定义的作用域内。正如你所见，与命名空间关联的作用域是碎片化的，不像与块关联的作用域（除了内部块中的重新定义外，是连续的）。

这些被称为原始命名空间，因为，像原始类型一样，它们不是使用语言显式创建的。它们是语言定义的一部分。正如这个简单示例已经表明的，块作用域和命名空间作用域可以协同工作——事实上，它们通常如此。在示例中，块作用域将名为 `int` 的参数的作用域限制在函数 `f` 的函数体内。然后，命名空间作用域进一步将名为 `int` 的参数的作用域限制在函数体中不期望类型的那些点。

如果你不是刚在这里读到，你可能会在 ML 中编程多年而没有意识到这些原始命名空间的存在。没有哪个合理的人会想要创建一个名为 `int` 的变量！但是，有些语言比 ML 拥有更广泛的原始命名空间集合，有些程序员发现它们很有用。

例如，Java 为包、类型、方法、字段和语句标签拥有独立的原始命名空间。一些体面的 Java 编程风格允许在不同的原始命名空间中有限地使用相同的名称。例如，一个用于访问私有字段值的公共 Java 方法可能与字段本身具有相同的名称。由于对字段的引用（如 `fred`）与方法调用（如 `fred()`）在视觉上明显不同，因此几乎没有混淆的危险。另一方面，在太多不同的原始命名空间中使用相同的名称，很容易编写出对人类读者来说令人困惑，但对 Java 语言系统来说却很清晰的代码。这个示例来自由 Ken Arnold 和 James Gosling 编写的 *Java 程序设计语言*，展示了情况可能有多糟糕。名称 `Reuse` 是唯一出现的名称，但它在不同的命名空间中作为类名、方法名、形式参数名和语句标签出现。

```
class Reuse {
    Reuse Reuse(Reuse Reuse) {
        Reuse:
        for (i;) {
            if (Reuse.Reuse(Reuse) == Reuse)
                break Reuse;
        }
        return Reuse;
    }
}
```

### 10.6 动态作用域

目前为止看到的所有作用域工具都是静态的；它们回答在编译时给定的名称实例是否处于给定定义的作用域之中的问题。另一种方法，虽然在现代语言中很少使用，却形成了有趣的对比。它被称为动态作用域，因为它具有独特的属性，即直到运行时才回答作用域问题。相比之下，在运行时之前决定的作用域规则称为静态作用域或词法作用域。

在动态作用域中，每个函数都关联一个定义环境。如果在函数中出现的名称在该函数的环境中找不到，则会搜索该函数调用者的环境。如果在那里也找不到定义，则会搜索调用者的调用者，依此类推，沿着调用者链一直回溯，直到找到定义。这种查找方式使得描述特定定义的作用域变得棘手。一个定义不仅可以到达定义它的函数内部，还可以到达由该定义函数调用（甚至间接调用）的其他函数。这可能被称为经典动态作用域规则：

> 定义的作用域是包含该定义的函数，从定义点到函数末尾，以及从该作用域内部调用（甚至间接调用）的任何函数——减去在这些被调用函数中同名重新定义的作用域。

如果你将其与经典块作用域规则进行比较，你会看到一些相似之处。两个定义都说，“减去同名重新定义的作用域。”（当作用域以这种方式被重新定义限制时，这个间隙称为作用域洞。）

3. 传统上，静态作用域和词法作用域这两个术语专门用于指代使用经典块作用域规则的某种变体的块作用域。本书更广泛地使用这些术语，因为命名空间作用域也可以合理地描述为静态和词法的。

区别在于，块作用域仅指程序文本的区域，因此可以在编译时应用。动态作用域指运行时的事件（“函数在被调用时”），因此无法在运行时之前决定。

下面是一个展示差异的 ML 示例。

```
fun g x =
  let
    val inc = 1;
    fun f y = y + inc;
    fun h z =
      let
        val inc = 2;
      in
        f z
      end
    in
      h x
    end;
```

在继续阅读之前，试着回答这个问题：使用这个函数定义，g 5 的值是多少（请记住 ML 使用经典块作用域）？g 5 的求值会导致 h 5 的求值，进而求值 f 5，并返回 5+inc 的值。所以唯一的问题是：在求值表达式 5+inc 时，函数 f 中 inc 的值是多少？显然只有两种可能：inc 定义为 1，另一个 inc 定义为 2。因此，g 5 显然必须求值为 6 或 7。但是是哪一个呢？

正确答案是，当求值 5+inc 时，inc 的值为 1。这就是块作用域。在 f 的块中没有 inc 的定义，但在包含 f 的块中——函数 g 的 let 块中——有 inc 的定义。函数 f 中名称 inc 的出现被绑定（在编译时）到变量 inc = 1。g 5 的值为 6。

如果 ML 使用动态作用域，另一个答案将是正确的。由于函数 f 中没有 inc 的定义，名称 inc 将在运行时绑定到由 f 的调用者定义的变量 inc = 2。g 5 的值将为 7。

动态作用域仅在少数几种语言中使用——例如，某些 Lisp 方言和 APL。现代 Lisp 方言很少使用它，尽管它在 Common Lisp 中作为一个选项可用。动态作用域有几个缺点。首先，它很难高效实现，因为语言系统必须在运行时查找绑定。另一个问题是，动态作用域往往会导致庞大且复杂的作用域，因为定义的作用域会扩展到被调用的函数中。这违反了已经提到的原则，即作用域应尽可能小。使用动态作用域时，调用函数中变量名的选择可能会影响被调用函数的行为。这可能很有用，但也可能成为调试的麻烦根源。

### 10.7 关于分离编译的一些说明

许多编程语言的设计旨在支持语言系统步骤的经典序列中所见的那种分离编译。程序由许多小片段编写而成，每个片段可能存储在不同的文件中。每个片段分别编译，然后链接器合并结果。为了完成工作，链接器至少需要来自原始源文件的一些名称；例如，它需要将一个文件中对函数 f 的调用与另一个文件中函数 f 的定义连接起来。

C 语言通过拥有两种不同类型的定义来帮助实现这一点。一种是完整定义。另一种（在 C 文档中称为声明）是仅给出名称及其类型的定义——如果是函数，则不给出函数体；如果是变量，则不给出初始化值。例如，如果几个 C 源文件都想使用同一个初始化为 3 的整数变量 x，它们可能都包含声明 extern int x，但只有一个会给出完整定义（在任何函数体之外）为 int x = 3。就作用域而言，这两种定义是等价的；它们都定义了 x 作为整数变量的一个可能绑定。区别在于链接器运行时。链接器将声明视为对在某个其他文件中定义的名称的引用，然后期望看到恰好一个文件包含该名称的完整定义。请注意，C 定义 extern int x 并不说明 x 的定义在哪里可以找到。其效果只是要求链接器在某个地方找到 x 的定义。

较老的 Fortran 解决方案是 COMMON 块。假设两个独立的 Fortran 编译想要共享变量 A、B 和 C。它们都可以以正常方式定义变量，然后都包含语句 COMMON A, B, C。COMMON 语句告诉链接器将变量放在同一内存位置。（它实际上与变量名称无关，只与列表中的位置有关。如果一个 Fortran 编译包含 COMMON A, B, C 而另一个包含 COMMON X, Y, Z，其效果将是将 A 与 X、B 与 Y、C 与 Z 标识为同一变量。）现代 Fortran 方言有额外的机制：一种在单独编译中定义数据的方法（MODULE）和一种将这些定义导入单独编译的方法（使用 USE 语句）。与 C 方法不同，USE 语句说明定义应在哪个模块中找到，





### 10.8 结论

本章介绍了控制定义作用域的几种常见机制：使用块进行作用域控制、使用带标签的命名空间进行作用域控制、使用原始命名空间进行作用域控制，以及动态作用域。它仅涉及作用域技术的一些要点。这些技术有许多变体，大多数语言一次会使用几种不同的作用域机制。

你可能已经注意到，本章从未真正给出作用域的定义。这有其原因。它定义了变量出现处于定义的*作用域内*是什么意思，并由此你可以推断如何定义定义的作用域。但要直接给出定义的作用域的定义是一个有趣的练习——确切地说，是练习1。

从本章中带走的最重要的一点是能够在句子中正确使用单词*作用域*。要小心：名称没有作用域，定义才有。太多人会说诸如“x的作用域是什么？”之类的话。这是不规范的用法，通常反映出对作用域理解不足。名称x只是一个名称，该名称的出现可能以许多不同的方式在程序中绑定。提问的正确方式是，“x的*这个定义*的作用域是什么？”

## Exercises

### Exercise 1
Give a definition of the *scope of a definition*. Try to make it as concise as possible, but be careful not to define scope in a way that rules out dynamic scoping or any of the other scoping mechanisms in this chapter.

### 练习1
给出*定义的作用域*的定义。尽量使其尽可能简洁，但要小心，不要以一种排除动态作用域或本章中其他任何作用域机制的方式来定义作用域。

### Exercise 2
Investigate and report on the block constructs named `let`, `let*`, and `letrec` in the language Scheme. Explain the scoping differences fully.

### 练习2
调查并报告Scheme语言中名为`let`、`let*`和`letrec`的块结构。充分解释作用域差异。

### Exercise 3
Here again is the example used to show the difference between scoping with blocks and dynamic scoping:

```
fun g x =
  let
    val inc = 1;
    fun f y = y + inc;
    fun h z =
      let
        val inc = 2;
        in
          f z
      end;
      in
        h x
      end;
```

Copy it and then annotate it as follows:

- a. Draw a circle around every block, and number the blocks.
- b. Identify each definition of a name.
- c. For each definition, describe its scope in terms of your block numbers.
- d. For each occurrence of a name (other than a definition of that name), show which definition is used to bind it. Check that this agrees with your scopes.

### 练习3
下面是用于展示块作用域与动态作用域之间差异的示例：

```
fun g x =
  let
    val inc = 1;
    fun f y = y + inc;
    fun h z =
      let
        val inc = 2;
        in
          f z
      end;
      in
        h x
      end;
```

复制它，然后按以下方式进行注释：

- a. 在每个块周围画一个圆圈，并给块编号。
- b. 识别每个名称的定义。
- c. 对于每个定义，用你的块编号描述其作用域。
- d. 对于每个名称的出现（该名称的定义除外），显示用于绑定它的定义。检查这是否与你的作用域一致。

### Exercise 4
(for those who already know Java) Here again is the example used to show primitive namespaces in Java:

```
class Reuse {
  Reuse Reuse(Reuse Reuse) {
    Reuse:
      for (;;) {
        if (Reuse.Reuse(Reuse) == Reuse)
          break Reuse;
      }
    return Reuse;
  }
}
```

Copy it and then annotate it as follows:

- a. For each occurrence of the name Reuse that is a definition, describe what binding for Reuse is established.
- b. For each occurrence of Reuse that is not a definition, show which definition is used to bind it.

### 练习4
（适用于已经了解Java的人）下面是用于展示Java中原始命名空间的示例：

```
class Reuse {
  Reuse Reuse(Reuse Reuse) {
    Reuse:
      for (;;) {
        if (Reuse.Reuse(Reuse) == Reuse)
          break Reuse;
      }
    return Reuse;
  }
}
```

复制它，然后按以下方式进行注释：

- a. 对于名称Reuse的每个定义出现，描述为Reuse建立了什么绑定。
- b. 对于Reuse的每个非定义出现，显示用于绑定它的定义。

### Exercise 5
Suppose there are the following operations on a stack of dictionaries:

- pushEmptyDictionary(): push a new empty dictionary on top of the stack
- popDictionary(): pop the top dictionary off the stack and discard it
- addDefinition(name, thing): add a definition, a possible binding of the given name to the given thing, to the dictionary that is on top of the stack
- lookup(name): look up the binding for the given name by searching the stack of dictionaries, starting from the top one, until the name is found

A compiler can use these operations to implement block scoping. The idea is that as it reads the program, the compiler uses pushEmptyDictionary whenever it encounters a new block and popDictionary whenever it reaches the end of a block. It uses addDefinition whenever it encounters a definition and lookup whenever it needs to look up the binding to use for a name.

Suppose a compiler reads the example from Exercise 3 as a sequence of tokens and starts with a single empty dictionary on top of the stack. Annotate the code to show where in this sequence of tokens the compiler uses each operation on the stack of dictionaries. Each time the stack of dictionaries changes in any way (that is, after any operation except lookup), show the new state of it. For each lookup, make sure the binding it finds is correct.

### 练习5
假设存在以下针对字典栈的操作：

- pushEmptyDictionary(): 将一个新的空字典压入栈顶
- popDictionary(): 将栈顶字典弹出并丢弃
- addDefinition(name, thing): 将一个定义（即将给定名称绑定到给定事物的可能绑定）添加到栈顶的字典中
- lookup(name): 通过从栈顶开始搜索字典栈，直到找到名称为止，查找给定名称的绑定

编译器可以使用这些操作来实现块作用域。其思路是：在读取程序时，每当遇到新块，编译器就使用pushEmptyDictionary；每当到达块末尾，就使用popDictionary。每当遇到定义，就使用addDefinition；每当需要查找名称的绑定时，就使用lookup。

假设编译器将练习3中的示例作为一系列标记来读取，并且栈顶开始时只有一个空字典。注释代码，以显示编译器在标记序列中的哪个位置使用字典栈上的每个操作。每当字典栈以任何方式发生变化时（即，除了lookup之外的任何操作之后），显示其新状态。对于每个lookup，确保其找到的绑定是正确的。

### Exercise 6
The operations from Exercise 5 can also be used at runtime to implement dynamic scoping. When should each operation be used to make this work?

### 练习6
练习5中的操作也可以在运行时用于实现动态作用域。每个操作应在何时使用才能使其工作？

## Further Reading

The Reuse example, demonstrating labeled namespaces in Java, is from Arnold, Ken, and James Gosling. The Java™ Programming Language: Boston, MA: Addison-Wesley, 1996.

Aside from that example, however, readers should refer to the latest edition of this Java reference:

- Arnold, Ken, James Gosling, and David Holmes. The Java™ Programming Language, Fourth Edition. Upper Saddle River, NJ: Addison-Wesley, 2006.

![](img/59c71329d91531d37012d04b9ebf1704_186_0.png)

## 进一步阅读

展示Java中带标签命名空间的Reuse示例来自Arnold, Ken和James Gosling。《Java™编程语言》：波士顿，马萨诸塞州：Addison-Wesley，1996年。

不过，除了该示例之外，读者应参考此Java参考书的最新版本：

- Arnold, Ken, James Gosling, and David Holmes. The Java™ Programming Language, Fourth Edition. Upper Saddle River, NJ: Addison-Wesley, 2006.

![](img/59c71329d91531d37012d04b9ebf1704_186_0.png)

## Chapter 11 A Fourth Look at ML

### 11.1 Introduction

You may recall from Chapter 6 that the type bool is not primitive in ML. Although it is a predefined type, it is actually constructed with an ML definition—this ML definition:

```
datatype bool = true | false;
```

Similarly, the list type constructor is not primitive—it is predefined, but its ML definition is simply this:

```
datatype 'element list = nil |
:: of 'element * 'element list;
```

You can write your own datatype definitions in ML, defining types as simple as bool (which is really just an enumeration) or as complicated as polymorphic tree structures. Defining new ML types is the subject of this chapter. This is also the last chapter on ML, so its conclusion gives an overview of the parts of ML that weren't covered.

## 第 11 章 再次审视 ML

### 11.1 简介

你可能还记得，在第6章中，ML中的类型bool不是原始类型。虽然它是预定义类型，但实际上是通过ML定义构建的——这个ML定义：

```
datatype bool = true | false;
```

同样，列表类型构造器也不是原始的——它是预定义的，但其ML定义仅仅是这个：

```
datatype 'element list = nil |
:: of 'element * 'element list;
```

你可以在ML中编写自己的datatype定义，定义像bool（实际上只是枚举）这样简单的类型，或像多态树结构这样复杂的类型。定义新的ML类型是本章的主题。这也是关于ML的最后一章，因此其结论概述了未涵盖的ML部分。

### 11.2 Enumerations

One of the simplest uses of the datatype definition in ML is to create an enumerated type. Here is an example:

```
- datatype day = Mon | Tue | Wed | Thu | Fri | Sat | Sun;
  datatype day = Fri | Mon | Sat | Sun | Thu | Tue | Wed
- fun isWeekDay x = not (x = Sat orelse x = Sun);
  val isWeekDay = fn : day -> bool
- isWeekDay Mon;
  val it = true : bool
- isWeekDay Sat;
  val it = false : bool
```

This example defined an enumerated type called day and its members, Mon through Sun. The type was then used in a function isWeekDay. Notice that ML's usual type inference applies to new types as well; ML decided that the domain type for isWeekDay must be day, since the function compares its input for equality with the day values Sat and Sun.

The name day in this example is called a type constructor and the member names are called data constructors. (This terminology will make more sense in later examples, when you see how type constructors and data constructors can both have parameters.) A common ML style convention is to capitalize the names of data constructors, as was done in the example.

Here is another example of an enumeration:

```
- datatype flip = Heads | Tails;
  datatype flip = Heads | Tails
- fun isHeads x = (x = Heads);
  val isHeads = fn : flip -> bool
- isHeads Tails;
  val it = false : bool
- isHeads Mon;
  Error: operator and operand don't agree [tycon mismatch]
    operator domain: flip
    operand: day
```

As you can see, ML is strict about these new types—it is not allowing us to pass a value of type day to a function that expects a value of type flip. In some languages, the underlying representation the language system uses for enumerations is visible to the programmer. In C, for example, an enum definition creates named constants with integer values, so any value of an enumeration can be used just like an integer. ML does not expose the underlying representation. It may be using,

### 11.2 枚举

ML中datatype定义的最简单用途之一是创建枚举类型。下面是一个示例：

```
- datatype day = Mon | Tue | Wed | Thu | Fri | Sat | Sun;
  datatype day = Fri | Mon | Sat | Sun | Thu | Tue | Wed
- fun isWeekDay x = not (x = Sat orelse x = Sun);
  val isWeekDay = fn : day -> bool
- isWeekDay Mon;
  val it = true : bool
- isWeekDay Sat;
  val it = false : bool
```

此示例定义了名为day的枚举类型及其成员Mon到Sun。然后在函数isWeekDay中使用了该类型。请注意，ML通常的类型推断也适用于新类型；ML决定isWeekDay的域类型必须是day，因为该函数将其输入与day值Sat和Sun进行相等性比较。

此示例中的名称day称为类型构造器，成员名称称为数据构造器。（在后续示例中，当你看到类型构造器和数据构造器都可以带有参数时，此术语会更有意义。）ML中常见的风格约定是将数据构造器的名称大写，如示例所示。

下面是另一个枚举示例：

```
- datatype flip = Heads | Tails;
  datatype flip = Heads | Tails
- fun isHeads x = (x = Heads);
  val isHeads = fn : flip -> bool
- isHeads Tails;
  val it = false : bool
- isHeads Mon;
  Error: operator and operand don't agree [tycon mismatch]
    operator domain: flip
    operand: day
```

如你所见，ML对这些新类型非常严格——它不允许我们将day类型的值传递给期望flip类型值的函数。在某些语言中，语言系统用于枚举的底层表示对程序员可见。例如，在C语言中，enum定义创建带有整数值的命名常量，因此枚举的任何值都可以像整数一样使用。ML不公开底层表示。它可能正在使用，



用小整数表示不同的日期值，并且可能使用相同的小整数表示不同的翻转值，但无法区分。ML 不允许任何可以让程序检测表示形式的操作。唯一允许的操作是相等性比较（无论是显式的，还是通过使用模式隐式进行）。

你可以在模式中使用数据构造函数。例如，我们可以，而且很可能应该，使用模式匹配风格重写 `isWeekday` 函数：

```
fun isWeekDay Sat = false
    isWeekDay Sun = false
    isWeekDay _ = true;
```

在这种情况下，数据构造函数的工作方式就像模式中的常量一样。

### 11.3 带参数的数据构造函数

你可以通过添加关键字 `of` 后跟参数类型，为数据构造函数添加参数。例如，下面是一个名为 exint 的类型的数据类型定义，它有三个数据构造函数，其中一个带有参数：

```
datatype exint = Value of int | PlusInf | MinusInf;
```

exint 类型包含三种不同的东西：Value、PlusInf 和 MinusInf。通过将 Value 数据构造函数声明为 Value of int，我们表示每个 Value 都将包含一个 int，该 int 作为参数传递给数据构造函数：Value 3、Value 65，等等。对于每个不同的 int，都有一个不同的可能 Value。Value 就像一个包含 int 的包装器，而 PlusInf 或 MinusInf 就像一个空包装器。此图示显示了 exint 类型的一些可能值。

![](img/59c71329d91531d37012d04b9ebf1704_188_0.png)

你可以将 exint 类型用作一种扩展的整数，它包含所有 int 值的表示，以及正负无穷的特殊表示。

如果你查看 ML 如何报告数据构造函数的类型，你会发现虽然 `PlusInf` 和 `MinusInf` 看起来像类型 `exint` 的常量，但 `Value` 是一个接受 int 并返回 exint 的函数。

```
- PlusInf;
val it = PlusInf : exint
- MinusInf;
val it = MinusInf : exint
- Value;
val it = fn : int -> exint
- Value 3;
val it = Value 3 : exint
```

虽然每个 Value 包含一个 int，但它不能被当作 int 处理。例如，如果我们尝试将一个 Value 与另一个 Value 相加，会得到错误：

```
- val x = Value 5;
val x = Value 5 : exint
- x + x;
Error: overloaded variable not defined at type
symbol: +
type: exint
```

那么我们如何从 Value 中取出包装的 int 呢？很简单——通过模式匹配。我们可以将 (Value x) 视为一个模式，它不仅匹配 Value，还将变量 x 绑定到其中的整数上。请记住，模式匹配在 ML 的许多不同地方都有使用：在 val 定义中、在 case 表达式中，以及最常见的是在模式匹配函数定义中。这里我们在 val 定义中使用模式来从之前的变量 x 提取整数：

```
- val (Value y) = x;
val y = 5 : int
```

该定义使用了非穷举模式；它之所以有效，仅仅是因为变量 x 绑定到了一个 Value，而不是 PlusInf 或 MinusInf。在其他上下文中，我们可能需要使用穷举模式来覆盖 exint 的所有三种可能性。例如，这个 val 定义在 case 表达式中使用穷举模式，将每个 exint 转换为字符串：

```
- val s = case x of
=     PlusInf => "infinity" |
=     MinusInf => "-infinity" |
=     Value y => Int.toString y;
val s = "5" : string
```

Int.toString 是一个预定义函数，接受一个 int 参数并返回相应的字符串。

这个模式匹配函数定义定义了一个名为 square 的函数，它返回一个表示 extint 输入平方的 extint。

```
- fun square PlusInf = PlusInf
  | square MinusInf = PlusInf
  | square (Value x) = Value (x * x);
val square = fn : extint -> extint
- square MinusInf;
val it = PlusInf : extint
- square (Value 3);
val it = Value 9 : extint
```

在使用自己的数据类型定义时，模式匹配函数定义尤其重要，因为模式匹配是提取传递给数据构造函数的值的唯一方法。

顺便说一句，ML 中模式匹配的另一个用途是异常处理。本书不会涵盖 ML 的异常处理（尽管稍后会介绍 Java 的异常处理），但这里有一个例子，仅供开胃。这个示例扩展了前面的函数，以便在乘法发生整数溢出时返回 PlusInf。

```
- fun square PlusInf = PlusInf
  | square MinusInf = PlusInf
  | square (Value x) = Value (x * x)
  handle Overflow => PlusInf;
val square = fn : extint -> extint
- square (Value 10000);
val it = Value 100000000 : extint
- square (Value 10000000);
val it = PlusInf : extint
```

### 11.4 带参数的类型构造函数

数据类型定义的类型构造函数也可以有参数。类型构造函数的参数是类型参数，结果是一个多态类型构造函数。例如，下面是 ML 中预定义的 option 类型构造函数：

```
datatype 'a option = NONE | SOME of 'a;
```

该类型构造函数名为 option。它接受一个类型 'a 作为参数。数据构造函数是 NONE 和 SOME。SOME 构造函数接受类型 'a 的参数。

起初，将参数 `'a` 放在类型构造函数名称之前似乎很奇怪，但这正是它的用法。就像 `list` 类型构造函数创建 `int list` 和 `real list` 这样的类型一样，`option` 类型构造函数将创建 `int option` 和 `real option` 这样的类型。

```
val SOME 4;
- val it = SOME 4 : int option
val SOME 1.2;
- val it = SOME 1.2 : real option
val SOME "pig";
- val it = SOME "pig" : string option
```

`option` 类型构造函数对于结果不总是定义的函数很有用。例如，当除数为零时，整数除法的结果未定义，因此我们可以编写：

```
fun optdiv a b =
= if b = 0 then NONE else SOME (a div b);
val optdiv = fn : int -> int -> int option
optdiv 7 2;
- val it = SOME 3 : int option
optdiv 7 0;
- val it = NONE : int option
```

许多预定义的 ML 函数使用 `option`。你也可以在自己的函数中使用它。

下面是一个多态数据类型定义的更长示例。它定义了一个名为 bunch 的类型构造函数，使得类型 `'x bunch` 的值要么是类型 `'x` 的单个元素，要么是类型 `'x` 元素的列表。

```
datatype 'x bunch =
One of 'x |
Group of 'x list;
```

像往常一样，ML 会推断出任何 bunch 值的实际类型。

```
One 1.0;
- val it = One 1.0 : real bunch
Group [true,false];
- val it = Group [true,false] : bool bunch
```

虽然 ML 可以推断出 bunch 值的类型，但它不必在所有情况下都解析 bunch 的类型。像下面的 `size` 这样的多态函数可以处理任何 bunch 类型的值。

```
- fun size (One _) = 1
  |   size (Group x) = length x;
val size = fn : 'a bunch -> int
- size (One 1.0);
val it = 1 : int
- size (Group [true,false]);
val it = 2 : int
```

下面是一个使用 bunch 并强制 ML 解析类型的示例：

```
- fun sum (One x) = x
  |   sum (Group xlist) = foldr op + 0 xlist;
val sum = fn : int bunch -> int
- sum (One 5);
val it = 5 : int
- sum (Group [1,2,3]);
val it = 6 : int
```

因为 + 运算符（通过 foldr）应用于列表元素，ML 知道传递给 sum 的参数类型必须是 int bunch。

### 11.5 递归定义的类型构造函数

在数据类型定义的数据构造函数中，你可以使用正在定义的类型构造函数。这种递归定义是 ML 程序表达能力的来源。例如，下面是一个名为 intlist 的类型构造函数的定义，它几乎就像 ML 类型 int list 一样。

```
datatype intlist =
  INTNIL |
  INTCONS of int * intlist;
```

注意递归。INTCONS 数据构造函数要求的对的第二个元素是正在定义的类型——intlist。这种新类型的工作方式就像普通的 int 列表一样，只是用 INTNIL 代替 nil，并用 INTCONS 构造函数代替 :: 运算符。此图示显示了 intlist 类型的一些可能值。





![](img/59c71329d91531d37012d04b9ebf1704_193_0.png)

这个 ML 会话构建了上面所示的值：

```
- INTNIL;
val it = INTNIL : intlist
- INTCONS (1, INTNIL);
val it = INTCONS (1,INTNIL) : intlist
- INTCONS (1, INTCONS (2, INTNIL));
val it = INTCONS (1,INTCONS (2,INTNIL)) : intlist
```

当然，ML 不会以标准列表表示法显示这些值；你必须自己编写一个函数来做到这一点。下面的函数 intListLength 计算 intlist 的长度。将其与随后的函数 listLength 进行比较，后者使用相同的方法计算普通 int 列表的长度。看看这两种类型有多相似？

```
fun intListLength INTNIL = 0
| intListLength (INTCONS (_,tail)) =
    1 + (intListLength tail);

fun listLength nil = 0
| listLength (_::tail) =
    1 + (listLength tail);
```

当然，预定义列表类型构造函数和 intlist 之间有一个主要区别：预定义列表是参数化的，而 intlist 仅适用于整数列表。这很容易补救。下面的 datatype mylist 与 intlist 类似，但是参数化的。比较两个定义，你会发现唯一的变化是将 int 类型替换为类型变量，作为类型构造函数的参数添加。

```
datatype 'element mylist =
    NIL
  | CONS of 'element * 'element mylist;
```

现在这是一个参数化列表类型构造函数，就像预定义列表一样。我们可以创建一个真正的 mylist 或一个 int mylist，ML 的类型推断以通常的方式处理它。

```
- CONS (1.0, NIL);
val it = CONS (1.0,NIL) : real mylist
- CONS (1, CONS (2, NIL));
val it = CONS (1,CONS (2,NIL)) : int mylist
```

几乎不需要对计算长度的函数进行任何更改，就可以让它处理这种新的多态列表。我们只需要使用新的数据构造函数 CONS 和 NIL。

```
fun myListLength NIL = 0
  | myListLength (CONS (_,tail)) =
    1 + myListLength(tail);
```

几乎你可以用预定义列表类型做的任何事情，现在都可以用 mylist 类型来做。下面是一个函数，用于求和 int mylist 的元素。这不是多态的，因为使用 + 运算符迫使 ML 确定元素类型。

```
fun addup NIL = 0
  | addup (CONS(head,tail)) =
    head + addup tail;
```

使用预定义列表类型时，我们不会费心编写像 addup 这样的函数。如第 9 章所示，使用 foldr 来求和 int 列表 x 更容易，只需编写 foldr op + 0 x。下面是针对 mylist 类型的 foldr 实现：

```
fun myfoldr f c NIL = c
  | myfoldr f c (CONS (a,b)) =
    f(a, myfoldr f c b);
```

现在我们可以通过编写 myfoldr op + 0 x 来求和 int mylist x。

简而言之，类型构造函数 mylist 的工作方式与预定义类型构造函数 list 完全相同。取任何在列表类型上工作的函数，将 nil 替换为 NIL，将 :: 替换为 CONS，你就得到了一个在 mylist 类型上工作的函数。当然，你并不真的想用自己的列表类型替换预定义列表类型。这些示例的目的是演示使用 datatype 来创建多态类型构造函数，并强调预定义列表类型没有任何原始魔法。它们可以使用普通的 ML 构造来定义。

实际上，`mylist` 类型构造函数和预定义 `list` 类型构造函数之间仍然有一个微小的区别：预定义的 `:` 函数是一个运算符，而 `CONS` 不是。这很容易修复。新 ML 运算符的定义方式不会详细展示，但这里有一个例子来引起你的兴趣：

```
- infixr 5 CONS;
infixr 5 CONS
- 1 CONS 2 CONS NIL;
val it = 1 CONS 2 CONS NIL : int mylist
```

现在你可以编写 `1 CONS 2 CONS NIL`，就像你可以使用预定义列表类型编写 `1::2::nil` 一样。（`infixr` 语句声明相关函数现在应被视为右结合的二元运算符。示例中的 `5` 是优先级别——在 ML 中，这与 `::` 运算符的优先级别相同。）

`mylist` 类型构造函数展示了如何使用递归定义的 datatype 来实现多态列表。同样的技巧可以用于多态二叉树。以下是 datatype 定义：

```
datatype 'a data tree =
    Empty
  | Node of 'a data tree * 'a * 'a data tree;
```

在这个定义中，树可以是空的，也可以由一个左子节点、一个数据元素和一个右子节点组成。类型变量 `'data` 是存储在节点中的元素的类型。此图示显示了 `int tree` 类型的一些可能值：

![](img/59c71329d91531d37012d04b9ebf1704_195_0.png)

![](img/59c71329d91531d37012d04b9ebf1704_195_1.png)

这个 ML 会话构建了上面所示的值：

```
- val treeEmpty = Empty;
val treeEmpty = Empty : 'a tree
- val tree2 = Node (Empty, 2, Empty);
val tree2 = Node (Empty, 2, Empty) : int tree
- val tree123 = Node (Node (Empty, 1, Empty),
2,
Node (Empty, 3, Empty)) ;
```

以下是一些对这些树进行操作的函数示例。这个函数接受一个 int tree 参数，并返回一个类似的树，但每个整数加 1。

```
fun incall Empty = Empty
| incall (Node (x,y,z)) =
Node(incall x, y+1, incall z);
```

例如，将其应用于之前的值 tree123 会产生以下结果：

```
- incall tree123;
val it = Node (Node (Empty, 2, Empty),
3,
Node (Empty, 4, Empty)) : int tree
```

下一个函数将 int tree 中的所有数字相加：

```
fun sumall Empty = 0
| sumall (Node (x,y,z)) =
sumall x + y + sumall z;
```

将其应用于值 tree123 会产生以下结果：

```
- sumall tree123;
val it = 6 : int
```

之前的函数 incall 和 sumall 不是多态的，因为它们仅适用于 int tree 值。这个多态函数接受任何类型的树并生成其值的列表：

```
fun listall Empty = nil
| listall (Node (x,y,z)) =
listall x @ y :: listall z;
```

例如，将其应用于值 tree123 会产生以下结果：

```
- listall tree123;
val it = [1,2,3] : int list
```

再举一个多态示例：这是对任何类型的树进行给定值的穷尽搜索：

```
fun isintree x Empty = false
  | isintree x (Node(left,y,right)) =
    x = y
    orelse isintree x left
    orelse isintree x right;
```

使用它来搜索值 tree123 会产生以下结果：

```
- isintree 4 tree123;
val it = false : bool
- isintree 3 tree123;
val it = true : bool
```

请注意，isintree 函数不对树中元素出现的顺序做任何假设；它会搜索整个树，直到找到元素为止。对于有序树（例如二叉搜索树），你可以做得更好——如果你做了练习 12，就能并且会做到。

### 11.6 结论——告别 ML

本章讨论了 ML 中的 datatype 定义。它探讨了一些示例，展示了简单的枚举、带参数的数据构造函数、带参数的类型构造函数，以及用于列表和树的递归定义类型。这是 ML 入门的结束。

此时，以下哪项最能描述你？

- A. 我就是无法对 ML 感到自在。我希望以后再也不必用函数式语言写任何代码了。
- B. 我非常喜欢 ML，并想做更多。

你选了 A 吗？别担心；你并不孤单。学习一点像 ML 这样的语言是一项有趣且开阔思维的练习，但并非每个人都对 ML 编程感到自在。下一种语言是 Java。也许那会更适合你。

你选了 B 吗？那么你可能对 ML 中被跳过的某些部分感兴趣。以下是其中一些列表：

- 记录——ML 支持记录，它们的处理方式有点像元组，只是元素是有名而非有编号。
- 数组——ML 支持数组，其元素可以被修改。这不属于纯函数式 ML 的一部分，但对于某些应用来说，数组太有用了，不能省略。





- 引用——同样，这是 ML 的命令式部分。引用可用于获得可赋值变量的效果。

- 异常处理——ML 在其异常处理机制中使用模式匹配。

- 封装——对于较大的程序，你需要一种方法来构建独立的模块，其各个部分可以相互隐藏。这是 ML（以及任何现代语言）的重要组成部分，尽管这些小示例和练习不需要它。ML 支持 _结构_，它是数据类型、函数等的集合；_签名_，它提供了一种描述结构接口的方法，与其实现分离；以及 _函子_，它类似于作用于整个结构的函数。

- API——一如既往，语言库远大于语言本身。_标准基础_ 定义了在标准 ML 环境中预定义的函数（更不用说类型构造函数、结构、签名、函子等）。其中一些存在于 _顶层_ 环境中，并通过其简单名称引用，如 `concat` 和 `explode`。然而，大多数位于结构中，并通过其全名引用，如 `Int.maxInt`、`Real.Math.sqrt` 和 `List.nth`。许多其他流行的库不是标准基础的一部分。例如，名为 `cXene` 的库用于开发在 X Window System 中工作的 ML 应用程序。

- 编译管理器——一种用于管理构成大型 ML 应用程序的众多文件的系统。这服务于与 Unix `make` 设施相同的某些目的。

本书已使用标准 ML，但还有几种其他 ML 方言。例如，OCaml 是一种添加基于类的面向对象特性的方言，而 OCaml 又构成了 F# 的基础，F# 是微软研究院为 .NET 平台开发的一种多范式语言。

ML 支持面向函数的编程风格。它偏爱一种使用许多小型（通常无副作用）函数来组合算法问题解决方案的问题求解方法。其他函数式语言也支持同样的一般风格。如果您发现这种风格适合您，可能需要查看其他函数式语言，如 Lisp 和 Haskell。本章末尾的“进一步阅读”部分为每种语言提供了参考文献。

## 练习

- **练习 1** 为类型 `suit` 编写一个 `datatype` 定义，其值为一副扑克牌的四种花色。

- **练习 2** 使用练习 1 中的定义，编写一个类型为 suit -> string 的函数 suitname，返回一个给出花色名称的字符串。

- **练习 3** 为类型 number 编写一个 datatype 定义，其值要么是整数，要么是实数。

- **练习 4** 使用练习 3 中的定义，编写一个类型为 number -> number 的函数 plus，用于添加两个数字，仅在必要时将 int 强制转换为 real。

- **练习 5** 编写一个类型为 intnest -> int 的函数 addup，用于将 intnest 中的所有整数相加。对 intnest 使用以下定义。（输入时要小心。INT 与 int 不同！）

```
datatype intnest =
  INT of int |
  LIST of intnest list;
```

- **练习 6** 编写一个类型为 int mylist -> int 的函数 prod，它接受一个 int mylist x 并返回 x 中所有元素的乘积。如果列表为 NIL，则函数应返回 1。以下是本章前面出现过的 mylist 定义：

```
datatype 'element mylist =
  NIL |
  CONS of 'element * 'element mylist;
```

- **练习 7** 编写一个类型为 'a mylist -> 'a mylist 的函数 reverse，它接受一个 mylist a 并返回包含 a 中所有元素的 mylist，顺序相反。（使用练习 6 中的 mylist 定义。）

- **练习 8** 编写一个类型为 'a mylist -> 'a mylist -> 'a mylist 的函数 append，它接受两个 mylist 值 a 和 b，并返回包含 a 的所有元素后跟 b 的所有元素的 mylist。（使用练习 6 中的 mylist 定义。）

- **练习 9** 编写一个类型为 'a list tree -> 'a list 的函数 appendall，它接受一个列表树并返回将所有列表连接在一起的结果。按以下顺序组合节点的列表：首先是左子树的内容，然后是该节点的列表，最后是右子树的内容。以下是本章前面出现过的 tree 定义：

```
datatype 'data tree =
  Empty |
  Node of 'data tree * 'data * 'data tree;
```

- **练习 10** 完全二叉树是指每个 Node 要么有两个 Empty 子节点，要么有两个 Node 子节点，但不能一者为 Empty 另一者为 Node。编写一个类型为 'a tree -> bool 的函数 isComplete，用于测试树是否为完全二叉树。（使用练习 9 中的 tree 定义。）

- **练习 11** 二叉搜索树是具有特殊属性的二叉树。它可以是 Empty。它可以是一个包含左子树、数据项 x 和右子树的 Node。在这种情况下，树中的所有数据项都不同，左子树中的所有项都小于 x，右子树中的所有项都大于 x，且左子树和右子树也是二叉搜索树。编写一个类型为 'a list -> ('a * 'a -> bool) -> 'a tree 的函数 makeBST，将列表中的项组织成二叉搜索树。该树不需要平衡。可以假设列表中没有重复的项。

- **练习 12** 编写一个类型为 'a tree -> (('a * 'a -> bool) -> 'a -> bool) -> 'a -> bool 的函数 searchBST，用于在二叉搜索树中搜索给定的数据元素。（有关二叉搜索树的定义，请参阅练习 11。）不应搜索树中的每个节点，而只应搜索根据定义可能包含所查找元素的节点。

## 进一步阅读

这本关于 ML 的优秀入门书已经提到过：

- Ullman, Jeffrey D. 《ML 程序设计基础》。Upper Saddle River, NJ: Prentice Hall, 1998.

这本 ML 书籍更进阶一些：

- Paulson, Larry C. 《面向程序员的 ML》。New York: Cambridge University Press, 1996.

如果您喜欢 ML，可能也会对其他函数式语言感兴趣。两种重要的语言是 Lisp 和 Haskell。Lisp 是最古老的函数式语言，至今仍广泛用于人工智能研究。本书不侧重于 AI，但提供了各种 Lisp 代码示例：

- Graham, Paul. 《ANSI Common Lisp》。Upper Saddle River, NJ: Prentice Hall, 1995.

Haskell 是一种现代函数式语言，与 ML 有几个重要的不同之处。一个主要区别是 Haskell 是一种惰性语言；它只评估程序中得出答案所必需的部分。

- Thompson, Simon. 《Haskell：函数式编程的技艺》。Boston, MA: Addison-Wesley, 1999.

![](img/59c71329d91531d37012d04b9ebf1704_202_0.png)

## 第 12 章 变量的内存位置

### 12.1 引言

在命令式语言中，变量与内存位置之间存在明显的联系。当将值赋给变量时，必须将其存储在某个位置。那个位置就是与变量关联的内存位置。某些编程语言使“变量的内存位置”这一想法显式化。例如，在 C 和 C++ 中，表达式 &x 会产生变量 x 的内存位置。但是，即使没有这样的构造，命令式语言中变量与内存位置之间的联系也是显而易见的。

在没有赋值的语言——即纯函数式语言，如迄今所见的 ML 子集——中，变量与内存位置关联的事实更加隐藏。没有赋值，你不必了解语言系统必须采取哪些步骤来记录变量的值，当然也没有类似 &x 的表达式可以访问变量的内存位置。变量必须以某种方式存储在内存位置这一事实被视为实现细节。

### 12.2 激活特定变量

大多数语言都有声明变量的方法，该变量仅在函数的特定执行期间绑定到内存位置。第 7 章中此 ML 示例中的变量具有这种短生命周期。

```
fun days2ms days =
    let
        val hours = days * 24.0
        val minutes = hours * 60.0
        val seconds = minutes * 60.0
    in
        seconds * 1000.0
    end;
```

当调用 days2ms 函数时，需要内存位置来保存 days、hours、minutes 和 seconds 的值。对同一函数的后续调用将为这些变量赋予不同的值，这些值与先前调用的值无关。请注意，变量在后续调用中可能绑定到相同的内存位置，也可能不绑定——对于 ML 程序，无法判断。

这里重要的是要仔细考虑函数生命周期是什么样的。当调用函数时，它执行计算，可能调用其他函数，最后返回给调用者。函数的这一次执行（从调用到相应的返回）的生命周期称为函数的激活。像前面示例中的变量称为激活特定变量。1 在大多数现代语言中，局部变量默认是激活特定的。

变量可能特定于函数内特定块的激活。在上面的示例中，变量 days 是函数的形式参数，但 hours、minutes 和 seconds 是 let 表达式块内的局部变量。在那个示例中，这几乎没有区别，但如果相关块在函数调用时并不总是执行，则这种区别可能很重要，如下面的阶乘函数表达式所示：

1. 有些作者使用术语 dynamic 来指代激活特定变量；其他人使用术语 automatic。





fun fact n =
  if (n = 0) then 1
  else let val b = fact (n - 1) in n * b end;

这里，定义 b 的块并不总是被执行。语言系统可能仅在进入其块时才将 b 绑定到内存位置。变量 b 仍然是特定于激活的，但它是特定于 let 块的一次激活，而不是整个 fact 函数。

## 其他类型的变量

变量有其他几种生存期。大多数命令式语言都有声明变量的方法，该变量在程序整个运行期间都绑定到一个内存位置。在 C 语言中，任何在函数外部声明的变量都具有这种长生存期：

```
int count = 0;
int nextcount() {
  count = count + 1;
  return count;
}
```

每次调用 nextcount 函数时，它都会递增 count 的先前值并返回新值。虽然 count 可能有许多不同的值，但它始终只有一个存储这些值的内存位置。静态分配是处理这些长生存期变量的显而易见方法，因此它们被称为静态变量。

请注意，变量是否具有局部作用域的问题，与它是否具有特定于激活的生存期是独立的。例如，C 语言允许定义具有多种不同作用域的静态变量。在前面的示例中，变量 count 的声明方式使其在整个程序中可见。同一文件中定义的其他函数和不同文件中的其他函数都可以引用同一个变量。该变量也可以以这种方式定义：

```
int nextcount() {
  static int count = 0;
  count = count + 1;
  return count;
}
```

这将变量的作用域限制在单个函数 nextcount 中。但是，尽管 count 现在具有局部作用域，它仍然具有静态生存期。

除了特定于激活的变量和静态变量之外，还有其他可能性。对于 Java 等面向对象语言，拥有与对象生存期相关联的变量（即对象的字段）是常见的。其他语言支持 *持久* 变量，即具有超长生存期并跨越程序多次执行的变量。但在现代语言中，大多数变量都是特定于激活的。它们是最常见的情况，也是绑定到内存位置时最有趣的情况。本章的其余部分将重点介绍它们。

### 12.3 激活记录

函数在程序执行期间可能有多个不同的激活，因为它可能被多次调用。即使在普通的单线程程序中，也常常有多个激活同时处于活动状态。当一个函数调用另一个函数时就会发生这种情况。在这种情况下，被调用函数的激活在调用者的激活结束之前就开始了，因此两个激活同时处于活动状态。当然，它们并不是 *执行* 同时进行的，因为调用激活会挂起，直到被调用的激活返回。但是，当被调用的激活返回时，调用激活会恢复，并且它期望其特定于激活的变量在调用过程中已被保留。

必须将其他特定于激活的数据存储在内存中。这通常包括函数的 *返回地址*，即被调用函数返回时执行应恢复的调用函数代码中的位置。（每个激活可能有不同的返回地址，因为函数可能从程序中的许多不同位置被调用。）语言实现通常将所有特定于激活的变量和其他特定于激活的数据收集到一个称为 *激活记录* 的内存块中。

当进入函数体中的块时，必须为该块的变量查找内存位置。大多数语言系统都会优化这种情况，并且每次进入块时都不会创建新的激活记录。每个块中的变量空间通常可以在整个函数的激活记录中预先分配。后面的示例将以这种方式说明；将为每个函数的每个激活显示一个激活记录，包括函数中块局部变量的所有空间。这假设每个变量所需的内存量在进入函数之前是已知的。（如果在进入块之前不知道所需的内存量——例如，如果语言允许块中的局部变量是一个数组，其大小在进入块之前刚刚计算出来——则必须以其他方式处理块。一种方法是在进入块时扩展函数的激活记录，然后在退出块时将其缩小。）

### 12.4 激活记录的静态分配

处理激活记录的一种简单方法是：为每个函数静态分配一个。这意味着在程序开始运行之前为每个函数分配一个。这具有效率优势，因为运行时不需要进行分配。较旧的 Fortran 和 Cobol 方言使用这种系统。考虑这个旧式 Fortran 函数，它计算实数数组的平均值：

```
FUNCTION AVG (ARR, N)
DIMENSION ARR (N)
SUM = 0.0
DO 100 I = 1, N
   SUM = SUM + ARR (I)
100 CONTINUE
AVG = SUM / FLOAT (N)
RETURN
END
```

每次调用此函数时，它都需要为其三个局部变量（整数 I、实数 SUM 和函数的返回值 AVG）分配内存空间。它还需要为参数 ARR 和 N 分配内存空间。在 Fortran 中，参数不是数字本身，而是数字的地址。（第 18 章将进一步讨论这一点。）该函数还需要空间来记录其返回地址。

所有这些特定于激活的数据都需要一个激活记录。我们需要知道的第一件事是每个项目占用多少空间。假设 Fortran 实现为每个实数（SUM 和 AVG）使用两个字，为每个整数（I）使用一个字，并为每个地址（ARR、N 和返回地址）使用一个字。因此，我们需要一个 2 x 2 + 1 + 3 = 8 个字的块。我们可以这样布局它：

| 组件 |
|-----------|
| N 地址 |
| ARR 地址 |
| 返回地址 |
| I |
| SUM |
| AVG |

激活记录中各组件的顺序取决于实现。现在我们可以静态分配这八个字的块。

回顾本章开头提出的问题：变量的内存位置是如何确定的？这种系统——激活记录的静态分配，以及任何显式静态变量的静态分配——是最简单、最高效的答案。不幸的是，本章不能在这里结束，因为这种系统存在一个严重的限制。由于给定函数的每个激活都为其特定于激活的数据使用相同的内存块，因此如果同一函数有多个激活同时处于活动状态，该系统将失效。

程序如何才能同时运行同一函数的多个激活呢？一种方法是函数递归调用自身。当函数调用自身时，调用激活和被调用激活同时处于活动状态。如果同一函数的两个（或更多）激活共享一个单一的静态激活记录，它们将相互覆盖彼此的变量。早期的 Fortran 和 Cobol 方言通过使递归非法来解决这个问题。50 年前，这似乎是一个合理的权衡。激活记录的静态分配使程序稍快一些，而递归似乎不那么重要。但是今天，几乎所有语言都支持递归，包括现代的 Fortran 和 Cobol 方言。递归需要一种更复杂的方法来分配激活记录。

### 12.5 激活记录的动态栈

支持递归的语言需要能够为每个激活分配一个新的激活记录。这意味着激活记录必须动态分配。当调用函数时，语言系统通过为其分配一个新的激活记录来准备执行它。在许多语言中，例如 C，当函数返回时可以释放该激活记录。激活记录在运行时形成一个栈。调用时将激活记录压入栈，返回时将其弹出。这种系统非常流行，以至于激活记录有时简单地称为堆栈帧。

每个函数都必须知道如何找到其当前激活记录的地址。由于激活记录现在是动态分配的，它们的地址在编译时无法知道。相反，通常会在运行时专门用一个机器寄存器来实现此目的。当函数运行时，现在有两个地址很重要：调用函数中要返回的机器代码地址，以及该函数正在使用的激活记录的地址。

下面是一个递归 C 函数的示例。这个名为 fact 的函数接受一个非负整数并返回该整数的阶乘。

```
int fact(int n)
{
  int result;
  if (n<2) result = 1;
  else result = n * fact(n-1);
  return result;
}
```

让我们跟踪求值表达式 fact(3) 时该函数的操作。此图示显示了第一个激活记录，就在递归调用以求值 fact(2) 之前。变量 result 尚未被赋值。“返回地址”字段告诉在 fact(3) 调用返回时，在调用者的代码中从哪里恢复。“前一个激活记录”字段保存调用者的激活记录的地址（未显示）。





![](img/59c71329d91531d37012d04b9ebf1704_209_0.png)

下一幅图展示了fact第二次激活期间内存的内容。第一个激活记录仍然存在，尽管第一个激活被挂起，直到第二个返回。该图展示了在对fact(1)进行递归调用之前的内存状态。

![](img/59c71329d91531d37012d04b9ebf1704_209_1.png)

下一幅图展示了fact第三次激活期间的情况。由于现在n<2，函数将1赋值给变量result而不进行递归调用，并即将将其返回给调用者。

![](img/59c71329d91531d37012d04b9ebf1704_210_0.png)

当第三次激活返回到第二次激活时，第二次激活得到fact(1)的值为1，并设置result = 2 x 1 = 2。下图展示了第二次激活返回前的情况。第三次激活的激活记录已从栈中弹出。

![](img/59c71329d91531d37012d04b9ebf1704_210_1.png)

最后，第二次激活返回到第一次。第一次激活得到fact(2)的值为2，并设置result = 3 x 2 = 6。下图展示了第一次激活返回前的情况。第二次激活的激活记录已从栈中弹出。

![](img/59c71329d91531d37012d04b9ebf1704_211_0.png)

从栈中弹出的激活记录会怎样？这取决于语言和实现。在许多语言中，包括C，弹出的激活记录可以被释放，其内存空间可以被重用。（如第14章所示，可以非常高效地实现栈结构化的分配和释放。）

为了加深这一概念的理解，让我们再看一个例子。为了多练习一下ML，这个例子将使用ML。回顾第7章中的halve函数。它接受一个列表参数，并返回一对列表，每个列表包含原始列表的一半元素。

```
fun halve nil = (nil, nil)
  | halve [a] = ([a], nil)
  | halve (a::b::cs) =
    let
      val (x, y) = halve cs
    in
      (a::x, b::y)
    end
```

让我们跟踪该函数在列表[1, 2, 3, 4]上的操作。在初始激活中，选择了halve的第三个分支。变量a、b和cs通过模式匹配定义。这张图展示了第一个激活记录，就在函数对halve [3, 4]进行递归调用之前。变量x和y尚未有值，函数将返回的值也尚未确定。

![](img/59c71329d91531d37012d04b9ebf1704_212_0.png)

下一幅图展示了halve第二次激活执行期间内存的内容。同样，选择了halve的第三个分支，变量a、b和cs已通过模式匹配定义。这展示了第二个激活记录，就在对halve []进行递归调用之前。

![](img/59c71329d91531d37012d04b9ebf1704_212_1.png)

下一幅图展示了halve第三次激活执行期间内存的内容。这次，选择了halve的第一个分支，因为参数是空列表。它不进行递归调用，而是立即向其调用者返回一对空列表。这幅图展示了第三次激活返回前的情况。

![](img/59c71329d91531d37012d04b9ebf1704_213_0.png)

当第三次激活返回到第二次时，第二次激活通过模式匹配(x, y)与值([], [])得到x和y的定义。然后它构建其返回值。这张图展示了第二次激活返回前的情况。第三次激活的激活记录已从栈中弹出。

![](img/59c71329d91531d37012d04b9ebf1704_214_0.png)

当第二次激活返回到第一次时，第一次激活通过模式匹配(x, y)与值([3], [4])得到x和y的定义。然后它构建其返回值。这张图展示了第一次激活返回到其调用者前的情况。示例到此结束。ML对表达式halve [1, 2, 3, 4]返回的值是([1, 3], [2, 4])。

![](img/59c71329d91531d37012d04b9ebf1704_214_1.png)

### 12.6 处理嵌套函数定义

之前的激活记录分配系统对于C语言来说非常合适，但对于允许带有非本地引用的嵌套函数定义的语言（如Pascal、Ada和ML）来说，还不够。在C中，任何非本地引用都必须指向静态变量，你已经知道如何处理这些变量。但许多其他语言有一种中间类型的引用：指向非本地但也非静态变量的引用——指向位于其他函数激活记录中的变量的引用。

下面是一个例子——ML中快速排序算法的实现。在研究其工作原理之前，请快速浏览名为pivot的变量。它有一个定义和两个引用。其中一个引用是需要解决的问题的根源。

```
fun quicksort nil = nil
| quicksort (pivot :: rest) =
    let
    fun split(nil) = (nil,nil)
    | split(x :: xs) =
    let
    val (below, above) = split(xs)
    in
    if x < pivot then (x :: below, above)
    else (below, x :: above)
    end;
    val (below, above) = split(rest)
    in
    quicksort below @ [pivot] @ quicksort above
    end;
```

在这个例子中，函数quicksort包含一个名为split的嵌套函数。split函数将列表分为两部分——小于名为pivot的特殊元素的部分，以及大于或等于pivot的部分。（这个简单的实现总是选择列表的第一个元素作为pivot。）第7章中的归并排序中出现过这种嵌套函数的例子。split函数之所以嵌套，原因相同：将其定义的可见性限制在唯一可能的调用者范围内。

![](img/59c71329d91531d37012d04b9ebf1704_216_0.png)

在split内部有一个对变量pivot的下划线引用。这是一个非本地引用，正是这种引用会给激活记录带来麻烦。变量pivot不是split的局部变量；它是quicksort的局部变量。pivot可以作为参数从quicksort传递给split，但当split递归调用自身时，也必须传递pivot。这些额外的参数会产生误导，因为在每次递归split调用中pivot的值都相同。

那么，当split执行时，它如何找到变量pivot呢？它不能在自己的激活记录中查找。它也不能假设pivot在其调用者的激活记录中。由于split是递归的，它可能是自己的调用者。它需要通过从调用者到调用者的调用者依次回溯，直到找到quicksort的激活记录，但这在运行时做起来工作量太大。这张图展示了问题：

该图展示了当一个split激活调用split，然后split进行任意深度的递归调用时发生的情况。当前激活是一个split激活，它需要找到pivot。不幸的是，pivot既不在当前激活记录中，也不在任何附近的记录中。（该图没有显示函数名split的值。关于函数值的更多内容将在下面介绍。）

激活记录已经包含前一个激活记录的地址——即本次激活的直接调用者。但为了解决pivot问题，我们需要找到一个不同的地址——即函数定义所嵌套的函数的最新激活记录的地址。这个地址称为嵌套链接。2 下一个示例将嵌套链接添加到

2. 有些作者使用“访问链接”来指代嵌套链接；另一些人使用“静态链接”。第一个术语似乎过于笼统（每个链接都访问某些东西），第二个术语则具有误导性（链接本身绝非静态，尽管它指向我们的函数在其中被静态嵌套的函数的最新激活记录）。





上一幅插图。split 的所有递归激活的嵌套链接都相同，因为它们都有相同的最近调用者。quicksort 激活的嵌套链接为 null，因为 quicksort 未嵌套在另一个函数定义中。

![](img/59c71329d91531d37012d04b9ebf1704_217_0.png)

当只有一个简单的嵌套层级时，不难看出应如何维护嵌套链接：

- 当调用像 quicksort 这样的顶层函数时，将被调用激活的嵌套链接设置为 null。（它不会被使用。）
- 当从顶层函数调用嵌套函数时，例如 quicksort 对 split 的调用，将嵌套链接设置为调用者激活记录的地址。
- 当从嵌套函数调用嵌套函数时，例如 split 的递归调用，将被调用激活的嵌套链接设置为与调用者的嵌套链接相同。

然后，每当嵌套函数需要进行非本地引用时，它可以使用其嵌套链接来找到正确的激活记录。

允许嵌套函数定义的语言通常允许任意深度的嵌套。但此类程序仍可使用嵌套链接来处理。例如，假设程序文本中的函数和变量定义像下图这样嵌套：

```
function f1
variable v1
function f2
variable v2
function f3
variable v3
```

普通的本地引用——f1 引用 v1、f2 引用 v2、f3 引用 v3——在当前激活记录中处理。相隔一个嵌套层级的引用——f2 引用 v1 和 f3 引用 v2——通过使用嵌套链接来处理。相隔两个嵌套层级的引用——f3 引用 v1——通过两次使用嵌套链接来处理。当当前激活记录为 f3 时，其嵌套链接是 f2 激活记录的地址，而从那里的嵌套链接是 f1 激活记录的地址，后者包含变量 v1。一般来说，相隔 n 个嵌套层级的引用可以通过沿着 n 个嵌套链接回溯来处理。

当函数嵌套超过一层时，需要一套更完整的规则来说明在调用时应如何设置嵌套链接。假设一个嵌套 n 层深的函数调用一个嵌套 m 层深的函数。新激活记录的嵌套链接应如何初始化？推导出所有可能性是一个有趣的练习（练习 3，位于本章末尾）。

考虑编译时已知的关于程序的信息。编译器知道每个激活记录将如何布局，因此知道每个变量在其激活记录中的偏移量。编译器还知道每个函数定义的嵌套深度，因此知道每个引用距离变量有多少个嵌套层级。因此，我们在静态时知道需要回溯多少个嵌套链接，并且在静态时知道变量将位于激活记录中的哪个位置。但我们直到运行时才知道实际地址，即那些嵌套链接的值。

虽然一种语言可能官方上允许任意深度的嵌套，但不难发现语言实现会对嵌套深度施加自己的限制。几乎从未见过函数定义嵌套超过三层的程序。如果编译器仅仅放弃处理嵌套超过（例如）10 层的程序，客户可能永远不会观察到这个缺陷。3

3. 然而，有许多关于语言系统灾难的轶事，这些灾难源于假设程序是由明智的人编写的。当然，并非所有程序员都明智，也并非所有人都是人。必须始终考虑程序是由自动工具（如语言翻译器）编写的可能性，该工具对良好风格没有特别偏好。十层嵌套深度对任何明智的人来说可能足够，但这并不意味着语言系统可以安全地止步于此。

所示解决方案，即在激活记录中使用嵌套链接，并非解决此问题的唯一方案。该解决方案的另一种变体是将所有嵌套链接保存在一个名为 *显示* 的单一静态数组中。第三种非常不同的方法，称为 *lambda 提升*，通过将每个函数所需的所有非本地引用变量作为额外的隐藏参数传递来解决问题。

通过实现嵌套链接，我们可以处理允许从嵌套函数定义进行非本地引用的语言。但本章不能就此结束。我们还需要另一种技巧来处理允许将函数作为参数传递的语言。

### 12.7 作为参数的函数

许多语言允许将函数作为参数传递给其他函数。第 9 章展示了这一点在 ML 中的有用性。当函数 `f` 作为参数传递给函数 `g` 时，必须传递 `f` 的实现，以便 `g` 可以调用它。问题的这一部分很简单：传递 `f` 的源代码、编译后的 `f` 代码，或者调用函数时实现所需的任何内容。但事实证明，仅仅传递 `f` 的实现是不够的——至少对于 ML 和类似的语言来说不是。下面是一个说明该问题的简单 ML 示例：

```
fun addXToAll (x,theList) =
   let
      fun addX y =
         y + x;
      in
         map addX theList
   end;
```

该函数接受一个数字 `x` 和一个列表 `theList` 作为参数，并返回一个新列表，该列表类似于 `theList`，但每个元素都加上了 `x`。例如，求值 `addXToAll (1, [1,2,3])` 得到列表 `[2,3,4]`。该函数通过创建一个函数 `addX` 来工作，该函数知道如何将给定的 `x` 加到一个数字上。然后它使用 `map` 将该函数应用到列表的每个元素上。

你可以看到 `addX` 函数有一个非本地引用。它使用变量 `x`，该变量位于 `addXToAll` 的激活记录中。因此，`addX` 在运行时确实需要一个正确的嵌套链接。但它如何获得该链接呢？`addXToAll` 调用 `map` 并将 `addX` 作为参数传递。最终将调用 `addX` 的是 `map`。由于 `map` 是顶层函数，而 `addX` 是嵌套函数，因此初始化嵌套链接的先前规则是：

- 当从顶层函数调用嵌套函数时，将嵌套链接设置为调用者激活记录的地址。

但在这里这样做是不对的。调用者激活记录的地址只有在嵌套函数实际上嵌套在调用者内部时才是正确的嵌套链接。当你有函数参数时，这个简单的规则不再适用。一个函数可以调用它作为参数接收到的任何函数。那个被调用者可能嵌套在调用者以外的某个函数中，就像 addX 一样。

要在 ML 中或任何允许带有非本地引用的嵌套函数的其他语言中将函数作为参数传递，语言系统必须同时传递实现和调用时要使用的嵌套链接。事实上，这样的语言系统将始终将实现和相应的嵌套链接保持在一起。在像 ML 这样的语言中，函数值出现在许多地方，不仅作为参数，还作为表达式的值、局部变量的值以及从函数返回的值。在所有这些情况下，函数值都包括实现和与之一起使用的嵌套链接。我们将此类函数值说明为包含两部分的椭圆：实现（以 ML fn 表达式的形式）以及调用该函数时要使用的嵌套链接。例如，考虑我们的函数 addX。回顾第 9 章，函数定义 fun addX y = y + x 只是定义了一个变量 addX，其值为函数——与我们将定义写为 val addX = fn y => y + x 相同。因此，addX 绑定到一个函数值，该函数值具有实现 fn y => y + x，并且还有一个嵌套链接，每当该实现需要查找 x 的值时都会使用该嵌套链接。我们将以这种方式说明该函数值：

![](img/59c71329d91531d37012d04b9ebf1704_220_0.png)

使用该函数值表示法，下一幅插图显示了在调用 map 函数之前 addXToAll 示例在内存中的内容：



![](img/59c71329d91531d37012d04b9ebf1704_221_0.png)

作为对比，看看在低级语言中如何实现这一点很有启发性。例如，在 C 语言中，一个将比较函数作为参数的快速排序函数的声明如下：

```
void quicksort(void *list[], int (*lt)(void *, void *));
```

这声明了一个名为 quicksort 的函数，其第一个参数 list 是待排序项目的地址数组，第二个参数 lt 是合适比较函数的地址。C 语言不允许你将函数作为参数传递，但允许你传递函数的地址。在 C 语言中，这一重要区别对程序员来说非常明显。如果 lt 是一个函数，你会以通常的方式写 lt(i1, i2) 来用参数 i1 和 i2 调用它。但由于 lt 是函数的地址，你必须写 (*lt)(i1, i2)。（表达式 (*lt) 执行一个称为解引用的操作。它实际上是说，“取它所指向的东西。”）不需要嵌套链接，因为 C 语言中函数不能嵌套。

### 12.8 长生命周期函数

还需要考虑的最后一个复杂情况是：有些语言允许函数值在创建它们的函数返回后仍然持续存在。到目前为止，在任何示例中都没有发生这种情况：quicksort 创建一个 split 函数并在内部使用它，但没有办法在 quicksort 外部使用该 split——没有办法在 quicksort 返回后使用它。addXToAll 函数创建一个 addX 函数并将其传递给另一个函数，但同样，没有办法在 addXToAll 返回后使用该 addX 函数。

相比之下，下面的示例展示了 ML 中的函数值如何在创建它们的函数返回后持续存在。

```
fun FunToAddX x =
    let
        fun addX y =
            y + x;
    in
        addX
    end;
```

这个示例创建一个名为 addX 的函数，就像 addXToAll 所做的那样，但随后将该函数返回给调用者。例如，FunToAddX 3 的值将是一个将 3 加到任何参数上的函数。这意味着这个 test 函数应该始终返回值 8：

```
fun test () =
    let
        val f = FunToAddX 3;
    in
        f 5
    end;
```

运行 test 时，它会调用 FunToAddX 并将值 3 传递给它。这幅图展示了 FunToAddX 返回前内存的内容。test 中的局部变量 f 尚未有值。

![](img/59c71329d91531d37012d04b9ebf1704_222_0.png)

现在 FunToAddX 返回其 addX 值，该值成为 test 中 f 的值。这留下了这幅图：

![](img/59c71329d91531d37012d04b9ebf1704_223_0.png)

现在你可以看到问题所在了。当 test 调用 f 时，f 使用其嵌套链接来查找 x 的值。但该 x 位于已返回的 FunToAddX 激活的激活记录中。为了处理这种情况，像 ML 这样的语言的实现不能在激活返回后立即释放和重用激活记录。激活记录可能在函数返回后很长时间仍被需要。在这个示例中，它可以在 test 返回给其调用者后立即重用。但一般来说，激活记录可能无限期地被需要。只有当程序不再有任何指向激活记录的活动链接时，才能重用其内存空间。这需要一种称为垃圾回收的内存管理技术，将在第 14 章中介绍。

### 12.9 结论

本章探讨了将变量绑定到内存位置的问题。你了解了这如何取决于变量的生命周期。对于静态变量，静态分配是一个简单的答案。但处理保存特定于激活的变量的激活记录并不总是那么容易。语言越复杂，这个绑定问题就越困难。

- 对于不允许同一时间有多个函数激活存活的语言，可以静态分配激活记录。这适用于不支持递归的较旧的 Fortran 和 Cobol 实现。
- 对于允许同一时间有多个函数激活存活的语言，可以动态分配激活记录。函数调用和返回的自然行为会产生一个激活记录栈。调用函数时会压入新的激活记录，返回时会弹出。这适用于 C 语言。
- 允许从嵌套函数定义中进行非本地引用的语言需要额外支持。处理此问题的一种方法是在激活记录中添加一个额外字段——嵌套链接。这对于 Pascal、Ada 和 ML 是必需的。
- 对于允许引用已返回激活的激活记录的语言，你需要意识到激活记录在从栈中弹出时不一定能被释放和重用。这在像 ML 这样的语言中会发生，当函数值在创建它的函数返回后仍然持续存在时。

## 练习

**练习 1** 继续第 201 页 `test` 函数的示例，绘制显示函数 `f` 已被调用并即将返回给其调用者（`test`）时的情况的激活记录和链接。

**练习 2** 考虑使用嵌套链接实现的块结构语言。假设一个嵌套 $n$ 层深的函数对一个嵌套 $m$ 层深的函数的局部变量进行了合法引用。请准确描述在运行时如何找到该变量。*提示：* 你不必担心 $m > n$ 的情况；请务必解释原因。

**练习 3** 考虑使用嵌套链接实现的块结构语言。假设一个嵌套 $n$ 层深的函数合法调用一个嵌套 $m$ 层深的函数。新激活记录的嵌套链接应如何初始化？请准确描述如何为所有情况（$m < n$、$m = n$ 和 $m > n$）找到正确的嵌套链接。*提示：* 你不必担心 $m > n + 1$ 的情况，但请务必解释原因。

**练习 4** 编写你能写出的最短的 ML 函数，如果使用静态分配的激活记录实现，它将无法正确工作。解释它为什么会失败。

**练习 5** 编写你能写出的最短的 ML 函数，如果使用简单的栈分配激活记录（不带嵌套链接）实现，它将无法正确工作。解释它为什么会失败。

**练习 6** 编写你能写出的最短的 ML 函数，如果使用动态分配的激活记录栈加上嵌套链接实现，它将无法正确工作。解释它为什么会失败。

**练习 7** 对于以下每个 ML 函数，函数的激活记录能否在函数返回后立即释放？请解释原因。

- a. `fun f x = x + 1;`
- b. `fun f x = fn y => x + y;`
- c. `fun f x = fn y => y + 1;`
- d. `fun f x = map ~ x;`

**练习 8** 以下每个 ML 函数都包含一个传递函数参数 f 的函数调用。在每种情况下，函数 f 在被调用时是否会使用其嵌套链接？请解释。（假设嵌套链接不用于解析对预定义运算符（如 +）和函数（如 map）的引用。）

- a. `fun addone theList =`
   `let fun f x = x + 1;`
   `    in map f theList`
   `end;`
- b. `fun addall n theList =`
   `let fun f x = x + n;`
   `    in map f theList`
   `end;`
- c. `fun do123 f =`
   `   map f [1,2,3];`

![](img/59c71329d91531d37012d04b9ebf1704_226_0.png)

## 第 13 章 Java 初探

### 13.1 简介

本章是 Java 编程语言的入门。到本章结束时，你应该能够在 Java 中编写简单的表达式、语句、方法和类定义。本章还对面向对象编程风格进行了初步介绍。在本章和全书中，Java 被用来说明面向对象编程语言以及一般命令式编程语言的一些概念。Java 目前是一种非常流行的语言，尤其是用于 Web 应用程序的开发。考虑到这种流行度，有必要简要提醒一下：本书的兴趣纯粹是语言学方面的。它不会涵盖庞大且快速增长的 Java API（该 API 支持（其中包括）创建活动 Web 页）。它甚至很少创建完整的 Java 程序。尽管如此，如果你发现 Java 很吸引你，这应该为你自己进一步学习和实验该语言提供一个良好的起点。本章是为从未见过命令式或面向对象语言的读者设计的。





也许你不是其中之一。也许你已经用Java编程过；用C++编程过，C++是一种类似的面向对象语言；或者用C编程过，C虽然不是面向对象的，但它的表达式、语句和声明与Java的非常相似。也许你用过其他一些命令式语言，比如Fortran、Ada、Pascal或Cobol。在这种情况下，你可能仍然会在Java中比在ML或Prolog中认出更多内容。在这本书的三种核心语言中，Java是最可能让你已经熟悉的一种。即使你对它很熟悉，我们也鼓励你无论如何都读一读这一章。试着用初学者的眼光来看待命令式编程和面向对象编程。这是加深你洞察力的好方法。

### 13.2 关于对象的思考

Java是一种面向对象的语言。第16章将更有条理地探讨一种语言是面向对象的意味着什么。目前，这里有一个示例来说明面向对象语言设计用来支持的编程风格。

假设我们希望计算机对屏幕上的彩色点做些什么。我们可以先提出两个问题：构成屏幕上一个彩色点需要什么数据？一个彩色点应该能做什么？就本示例而言，我们可以这样回答第一个问题：屏幕上的一个彩色点有一个位置（即x和y坐标）和一个颜色。我们可以这样回答第二个问题：屏幕上的一个彩色点应该能够移动自身，并且能够报告其位置。现在想象一下，我们有一堆这样的点。每个点都有自己的x和y坐标和颜色，并且每个点都知道如何移动自身以及如何报告其位置。

![](img/59c71329d91531d37012d04b9ebf1704_228_0.png)

这个示例中有许多事物有Java术语：

- 对象—图片中的每个彩色点都是一个对象。每个对象都有自己的数据——自己的位置和颜色——不与其他点共享。
- 字段—每个对象包含三个字段：一个x坐标、一个y坐标和一个颜色。
- 方法—对象知道如何做的事情称为对象的方法。这些点都知道如何移动自身以及如何报告其位置。
- 类的实例—这些点可能不同，但它们有很多共同之处。毕竟，它们都是点。它们都包含三个字段（不是相同的数据，而是相同种类的数据），并且具有相同的方法。在Java中，它们都是同一个类的实例。

这个示例说明了一种面向对象的思考编程问题的方式。你可能已经注意到，对点可能采取的动作的描述几乎是拟人化的：“屏幕上的一个彩色点应该能够移动自身。”这就是面向对象的观点。在面向对象编程中，程序是使用对象设计的——对象是小小的数据包，知道如何对自身做事情。我们不说，“计算机知道如何移动该点。”相反，我们说，“该点知道如何移动自身。”这就是全部区别所在。面向对象语言，如Java，旨在使这种思考方式更容易。

以下是Point类的一个快速预览，一个精简的Java定义：

```java
public class Point {
    private int x, y;
    private Color myColor;

    public int currentX() {
        return x;
    }

    public int currentY() {
        return y;
    }

    public void move(int newX, int newY) {
        x = newX;
        y = newY;
    }
}
```

### 13.3 简单表达式和语句

我们稍后将回到Java类定义。我们将从最简单的结构开始：表达式和语句。

### 常量和类型

你将使用的Java原始类型有int、char、double、boolean、void和null。（其他原始类型——byte、short、long和float——只是数字的专门大小，对讨论没有任何增加。）如第6章所示，Java规范明确说明了原始类型是什么。与许多其他语言不同，它不将这些类型的含义任何部分留给实现。

int类型是32位二进制补码数的集合——即从-2^31到2^31 - 1的整数集合。int类型的常量以通常方式书写（使用-，而不是~，进行取反）。

char类型的常量写成带有单引号的字符，如'a'。对于不寻常的char值，Java支持与ML和C相同的转义序列；例如，'\t'表示制表符，'\n'表示换行符，或'\''表示单引号字符。在Java中，如同所有C系列语言一样，char是整型。你可以将整数值赋给char变量，或在表达式中将char常量用作整数，例如'a'+1。当然，你未必会这样做。大多数Java程序忽略char的整型特性，将其视为一种独立类型，如同在ML中一样。char类型是16位无符号二进制数的集合——即从0到2^16-1的整数集合。为了将这些整型char值解释为书写字符，Java使用Unicode字符集。这很不寻常。大多数语言将字符集留空或指定ASCII字符集。Unicode比ASCII大得多的字符集。它试图提供世界上所有语言书写文本中使用的所有字符。

double类型用于表示实数。它是IEEE标准754定义的双精度、64位浮点数的集合。对于double常量，Java使用标准十进制表示法或在指数前使用e或E的科学计数法。如同在ML中，当你使用科学计数法时，即使该值没有小数部分，你也不会得到一个整数。1e2求值为双精度数100.0，而不是int 100。

boolean类型仅包含常量true和false。如同ML，Java区分大小写，因此你不能写True或TRUE来表示true。void类型是空集——没有类型为void的值。它用作不实际返回值的方法的返回类型。null类型仅包含一个值——特殊常量null。你不能声明变量具有null类型，因此Java程序员通常不知道这种类型。但是，特殊常量null必须有某种类型，并且它不适合其他任何地方。null常量是一种特殊值，可以赋给任何引用类型的任何变量。（在这方面，Java与C和C++不同，C和C++将整数0赋给指针来起到类似的作用。）

在Java中，任何不是原始类型的值都是对对象的引用。此类值的类型是构造的，称为引用类型。有三种引用类型：

- 任何类名，如Point类，都是引用类型。显然，此类型包括所有指向Point对象的引用。不太明显的是，它包括所有指向Point类子类对象的引用，第15章将进一步讨论子类。

- 任何接口名都是引用类型。第15章将有更多关于接口的内容。

- 任何数组类型都是引用类型。例如，int值数组的类型为int []；指向Point对象的二维数组的类型为Point [ ] [ ]。第14章将进一步讨论数组。

与ML不同，Java没有用于字符串的原始类型。相反，它有一个名为String的重要预定义类。String类的对象包含一串char值。用双引号括起来的一串字符是一个字符串常量，与ML类似。但在Java中，更准确的说法是，用双引号括起来的一串字符是String类的一个实例，包含给定的字符串。例如，"Hello there"实际上是一个像这样的对象：

![](img/59c71329d91531d37012d04b9ebf1704_231_0.png)

### 整数算术运算符

Java有通常的二元算术运算符+、-、*和/。在整数上，/运算符执行整数除法（类似于ML的div运算符），丢弃任何余数。%运算符获取整数余数，类似于ML的mod运算符。-运算符也可以作为一元运算符用于取反。（+运算符也可以作为一元运算符，但这种用法不太有用。）

| Java 表达式 | 值 |
|---|---|
| 1+2*3 | 7 |
| 15/7 | 2 |
| 15%7 | 1 |
| -(5*5) | -25 |

### 实数算术运算符

二元算术运算符+、-、*和/被重载用于double类型操作数的实数算术。-运算符被重载用于double操作数的一元取反。

| Java 表达式 | 值 |
|---|---|
| 13.0+2.0 | 15.0 |
| 15.0/7.0 | 2.142857142857143 |





### 字符串的连接

Java对其他类一视同仁，但`String`类与语言有着特殊的关系。你已经见过的一个例子是`String`常量的语法。没有其他对象可以如此轻松地创建。创建对象通常需要使用关键字`new`的特殊表达式，你将在下面看到。对`String`类的特殊待遇的另一个方面是，二元运算符`+`对类`String`具有特殊的重载和强制转换行为。

`+`运算符连接两个`String`值。更一般地说，当*任一*操作数是`String`时，`+`运算符表示连接。如果一个操作数是`String`而另一个不是，则在连接前将非字符串操作数强制转换为`String`。Java语言系统知道如何将任何原始类型的值强制转换为`String`：`int`值`123`变为`"123"`，`null`变为`"null"`，等等。语言系统也可以将任何引用类型的值强制转换为`String`。它只是要求相关对象通过调用该对象的`toString`方法来生成其自身的`String`版本。（每个对象都从`Object`类继承一个`toString`方法，尽管许多对象实现了它们自己的`toString`方法。第15章进一步讨论了继承。）简而言之，每当任一操作数是`String`时，`+`运算符就会生成一个连接的`String`值。

| Java Expression | Value |
|---|---|
| `"123"+"456"` | `"123456"` |
| `"The answer is " + 4` | `"The answer is 4"` |
| `"" + (1.0/3.0)` | `"0.3333333333333333"` |
| `1+"2"` | `"12"` |
| `"1"+2+3` | `"123"` |
| `1+2+"3"` | `"33"` |

在最后一个例子中，`+`运算符的左结合性导致子表达式`1+2`首先被求值。由于两个操作数都不是`String`，结果是`int`值`3`，而不是`String`值`"12"`。将字符串`"3"`连接到其上会产生最终结果`"33"`。

### 比较运算符

Java具有常规的排序比较运算符：`<`、`<=`、`>=`和`>`。它们可以用于任何数值类型的值。相等比较`==`和`!=`可以用于任何类型的值。（与ML不同，`double`类型未被排除。）

| Java Expression | Value |
|---|---|
| 1<=2 | true |
| 1==2 | false |
| true!=false | true |

对于`==`和`!=`比较，当且仅当两个引用指向同一个对象时，它们才被视为相等。即使两个不同的对象包含完全相同的数据，它们在`==`的意义上仍然不相等，因为它们不是同一个对象。例如，如果`a`和`b`是两个不同`String`对象的引用，那么`a==b`自动为false——即使两个对象都包含字符串`"Hello there"`。要比较字符串对象的内容是否相等，你将使用`equals`方法，该方法将在下面描述。

### 布尔运算符

二元运算符`&&`和`||`的行为类似于ML的`andalso`和`orelse`。它们是短路运算符，仅对布尔类型的操作数起作用。一元运算符`!`对布尔操作数取补，类似于ML的`not`运算符。条件表达式具有简洁的语法；Java表达式`a ? b : c`等同于ML的`if a then b else c`。

| Java Expression | Value |
|---|---|
| 1<=2 && 2<=3 | true |
| 1<2 || 1>2 | true |
| 1<2 ? 3 : 4 | 3 |

### 带有副作用的运算符

当运算符改变环境中的某些内容时，例如变量的值或数组的内容，该更改称为副作用。没有副作用的运算符称为纯运算符。当然，我们所有的ML运算符都是纯的，因为我们只研究了ML的函数式部分。但Java不是函数式语言；它是一种命令式（以及面向对象的）语言。Java的一些最重要的运算符具有副作用。最重要的是赋值运算符。

| Java Expression | Side Effect |
|---|---|
| a=b | 更改a的值，使其等于b |

等号在不同语言中有许多不同的含义。在数学符号中，`a=b`是一个断言；在英语中可能读作“a等于b”。在ML中，它用作相等性测试；在英语中可能读作“a是否等于b为真，还是为假？”在Java中，它用作命令；在英语中可能读作“将a更改为等于b”。（在Prolog中还会有另一种含义！）

有些东西可以被赋值，有些则不能。这可能显而易见；显然，`a=1`有意义，而`1=a`没有。但请深入思考片刻。赋值表达式的右侧可以出现什么样的东西，左侧可以出现什么样的东西？

几乎所有Java表达式都有值，可以出现在赋值表达式的右侧。唯一的例外是返回`void`的方法的调用。像`a`这样的变量有值；像`1`这样的常量有值；像`a+1`这样的表达式有值。任何有值的东西都可以出现在赋值表达式的右侧。

左侧受到更多限制。要出现在左侧，表达式必须有一个内存位置——可以存储值的内存位置。像`a`这样的变量有内存位置；像`1`这样的常量没有；像`a+1`这样的表达式没有。任何有内存位置的东西都可以出现在赋值表达式的左侧。在Java中，这包括局部变量、参数、数组组件和字段。

请注意，这些可赋值的东西实际上可以出现在赋值运算符的任一侧，因为它们既有值又有内存位置。当你在赋值运算符的左侧写`a`时，你指的是`a`的内存位置。当你在右侧写`a`时，你指的是`a`的值。在Java中，如同大多数命令式语言一样，上下文清楚地表明这两个属性中的哪一个被指代。这两个属性有时被称为lvalue和rvalue——lvalues是可赋值的内存位置，如赋值语句的左侧，而rvalues是值，如右侧。

与Java一样，大多数语言依赖上下文来区分lvalue和rvalue，但也有少数例外。一个是Bliss，其中赋值语句看起来像`x := -y`。单独的变量`y`始终表示`y`在内存中的位置。必须使用`.`运算符来显式解引用该位置，获取当前存储在那里的值。ML是另一种这样的语言。我们只看到了ML的函数式部分，但ML也支持一些命令式结构。在ML中，类型`int ref`是包含整数的可变内存位置的类型，而`!`运算符用于解引用。如果`x`和`y`都是`int ref`类型，你可以写`x := !y`。

不管怎样，回到Java。赋值运算符必须以lvalue作为其第一个操作数，并且具有更改该位置存储的值的副作用。在变量中存储一个值后，它将保留该值，直到你存储其他内容。如果多次对变量赋值，这是程序通常使用变量的方式，变量始终保留你最近赋的值。

Java支持以缩写方式编写带有副作用的表达式：复合赋值运算符以及自增和自减运算符。首先，这里是复合赋值运算符：

| Long Java Expression | Short Java Expression |
|---|---|
| a=a+b | a+=b |
| a=a-b | a-=b |
| a=a*b | a*=b |

Java为许多纯二元运算符提供了复合赋值运算符，包括`+=`、`-=`、`*=`、`/=`和`%=`。处理给变量加一（自增）或减一（自减）的常见情况，还有更短的方法。下面显示的就是自增和自减运算符：

| Long Java Expression | Short Java Expression |
|---|---|
| a=a+1 | ++a |
| a=a-1 | --a |

带有副作用的表达式不仅仅是一个命令；它有一个值，就像使用纯运算符的表达式一样。该值可以作为更大表达式的一部分使用。考虑表达式`a += (b=c)`。从数学上讲，这完全没有意义，但在Java中它是合法的，甚至很有用。子表达式`(b=c)`具有更改`b`值的副作用，使其等于`c`。子表达式`(b=c)`也有一个值——即分配给`b`的值——该值用作加法的第二个操作数。

对于简单赋值和复合赋值，表达式的值是被赋的值，如以下示例所示：

| Java Expression | Value | Side Effect |
|---|---|---|
| a += (x=b) + c | a、b和c的和 | 更改x的值，使其等于b |
| (a=d) + (b=d) + (c=d) | d的三倍 | 更改a、b和c的值，使它们都等于d |
| a=b=c | c的值 | 更改a和b的值，使它们等于c |





在上面的第三个示例中，你可以看到赋值运算符是右结合的；a=b=c 等价于 a=(b=c)。（如果它是左结合的，a=b=c 将是非法的，因为 a=b 没有 lvalue。）

虽然带有副作用的表达式确实和纯表达式一样有值，但优秀的程序员通常会抵制利用这一点的冲动。在上面的三个示例中，只有最后一个，a=b=c，是你可能真的想作为 Java 程序一部分来编写的东西。其他示例完全合法且行为定义明确，但人们难以阅读。

对于递增和递减运算符，表达式的值取决于运算符是在变量之前还是之后：

| Java 表达式 | 值 | 副作用 |
|---|---|---|
| a++ | a 的旧值 | 给 a 加 1 |
| ++a | a 的新值 | 给 a 加 1 |
| a-- | a 的旧值 | 从 a 减 1 |
| --a | a 的新值 | 从 a 减 1 |

当递增或递减运算符放在变量之前时，如 ++a 或 --a，它被称为前递增或前递减。它先改变变量，然后取结果的值。当递增或递减运算符放在变量之后时，如 a++ 或 a--，它被称为后递增或后递减。它先取变量的值，然后进行更改。

当你说一门外语时，很难听起来像母语者。即使你从一个合理的想法开始，语法正确地表达它，并且发音完美，你可能也没有选择母语者会选择的表达该想法的方式。母语者习惯性地使用惯用表达，遵循词典定义和语法规则中未涵盖的惯例。编程语言也是如此。在 Java 中，通常有几种不同的方式来表达同一件事。例如，你已经看到了几种不同的给变量加 1 的方式。如果你只关心副作用，这些方式中任何一种都可以使用：

| Java 表达式 | 副作用 |
|---|---|
| a=a+1 | 改变 a 的值，使其增加 1 |
| a+=1 | 改变 a 的值，使其增加 1 |
| a++ | 改变 a 的值，使其增加 1 |
| ++a | 改变 a 的值，使其增加 1 |

这些都正确，但如果你使用第一个表达式，就会暴露自己不是地道的 Java 程序员。熟练的 Java 程序员更喜欢简短的形式。如果你想能够阅读他人的 Java 代码，就需要理解它们。

### 方法调用

Java 方法调用与其他语言中的函数调用非常相似。它接受零个或多个参数的列表，并可以返回一个单一值。以下是使用 `String` 类实例方法的一些示例，假设 `s` 和 `r` 是 `String` 对象的引用。

| Java 表达式 | 值 |
|---|---|
| `s.length()` | `String` `s` 的长度 |
| `s.equals(r)` | 如果 `s` 和 `r` 相等，则为 `true`，否则为 `false` |
| `r.equals(s)` | 如果 `s` 和 `r` 相等，则为 `true`，否则为 `false` |
| `r.toUpperCase()` | 一个 `String` 对象，是 `String` `r` 的大写版本 |
| `r.charAt(3)` | `String` `r` 中位置 3 处的 `char` 值（即第四个字符，因为第一个字符在位置 0） |
| `r.toUpperCase().charAt(3)` | `String` `r` 的大写版本中位置 3 处的 `char` 值 |

这些都是实例方法调用的示例。实例方法需要一个对象来操作。如你所见，实例方法操作的对象的引用不是作为显式参数传递的。在实例方法调用中，对象的引用在前，后跟一个句点，后跟方法名，最后后跟用括号括起来的零个或多个参数的列表：

```
<method-call> ::= <reference-expression>.<method-name>(<parameter-list>)
```

当然，方法需要知道它正在作用于哪个对象，因此引用以某种方式被传递给方法。Java 在幕后处理了这一点。在非面向对象语言中，你可能有一个独立的 `length` 函数，并使用函数调用 `length(s)` 来获取字符串 `s` 的长度。在 Java 中，`String` 类有一个 `length` 方法，如果 `s` 是 `String` 的引用，你可以使用方法调用 `s.length()` 来获取其长度。

有些 Java 方法不需要特定的对象来操作。这些被称为类方法。例如，String 类有一系列名为 valueOf 的方法，用于从其他类型构造字符串：

| Java 表达式 | 值 |
|---|---|
| String.valueOf(1==2) | "false" |
| String.valueOf(5*5) | "25" |
| String.valueOf(1.0/3.0) | "0.3333333333333333" |

类方法调用看起来像实例方法调用，只是用类名代替该类对象的引用：

```
<method-call> ::= <class-name>.<method-name>(<parameter-list>)
```

实际上，如果你碰巧有该类的一个对象，可以使用对类方法的引用。例如，如果 s 是 String 的引用，你可以写 s.valueOf(1==2)。但这通常不是一种好的表达方式，因为 s 并未真正参与计算。类方法不作用于类的现有对象。事实上，类方法本身并不具备面向对象特性；类仅充当一个带标签的命名空间，如第 10 章所示。通过编写 String.valueOf，你指定你所指的是哪个 valueOf 方法——而不是 Date.valueOf，也不是 Time.valueOf，也不是 BigInteger.valueOf，也不是任何其他名为 valueOf 的预定义方法。

前一个示例表明 Java 允许方法重载；String.valueOf 具有多种类型。一个类中可以有许多同名方法，前提是它们接受不同类型的参数。

你已经了解了如何调用实例方法和如何调用类方法。如果调用者和被调用的方法在同一个类中，还有一种缩写这些方法调用的方式：

```
<method-call> ::= <method-name>(<parameter-list>)
```

例如，如果 String 类的另一个实例方法想要获取字符串的第四个字符，它可以将方法调用表示为 charAt(3)，而不是 x.charAt(3)。使用缩写形式时，理解为被调用的方法将在与调用者相同的实例上操作。（由此可知，调用者必须是实例方法，而不是类方法，因为类方法没有可操作的实例。）同样，如果 String 类的任何方法想要调用 String.valueOf(1==2)，它可以将其缩写为 valueOf(1==2)。同样，类仅充当一个带标签的命名空间。

### 对象创建表达式

```
<creation-expression> ::= new <class-name> (<parameter-list>)
```

关键字 `new` 用于创建一个新对象——一个类的新实例。当创建新对象时，会调用一种称为 `constructor` 的特殊实例方法来初始化它。与实例方法一样，构造函数期望一个零个或多个参数的列表。类定义通常包括一个或多个这些构造函数的定义。以下是使用 `String` 类构造函数的一些对象创建表达式：

| Java 表达式 | 值 |
|---|---|
| `new String()` | 一个长度为零的新 String |
| `new String(s)` | 一个包含 String `s` 副本的新 String |
| `new String(chars)` | 一个包含 `chars` 数组中的 char 值的新 String |

在某些语言中，分配的内存会保持分配状态，直到程序显式释放它。在 C++ 中，每次使用 `new`，最终都必须有相应的 `delete` 来释放分配的内存。但是 Java（如同 ML）使用垃圾回收来回收分配的内存。程序不需要采取显式步骤来向语言系统宣布它已完成对象的使用。当语言系统发现程序不再持有对该对象的任何引用时，它会自动清理该对象。第 14 章将进一步讨论垃圾回收。

### 结合性、优先级、强制转换等

如前所述，所有 Java 运算符都是左结合的，除了赋值运算符。Java 运算符分为 15 个优先级别，但这里的细节并不重要。有些优先级顺序很明显（`*` 的优先级高于 `+`），而有些则不太明显（`<` 的优先级高于 `=`）。一般来说，除非顺序很明显，否则最好使用括号而不是依赖优先级。这会使你的代码更易读。

与 ML 不同，Java 执行强制转换。Java 语言规范的许多页都用于精确定义强制转换的工作方式。Java 将 `null` 强制转换为任何引用类型；如果 `x` 是引用变量，你始终可以使用表达式 `x=null`。Java 将任何值强制转换为 `String` 类型以进行连接，如前面所述。在某些情况下，它将一种引用类型强制转换为另一种——第 15 章将详细介绍这种强制转换。





Java 也会在数值表达式中进行强制转换。它在应用任何运算符之前会将 char 值强制转换为 int。在包含 int 和 double 值混合的二元表达式中，Java 在应用二元运算符之前会将 int 强制转换为 double。

| Java 表达式 | 值 |
| --- | --- |
| 'a' + 'b' | 195 |
| 1/3 | 0 |
| 1/3.0 | 0.3333333333333333 |
| 1/2+0.0 | 0.0 |
| 1 / (2+0.0) | 0.5 |

大多数原始类型（包括 int、char、double 和 boolean）与其对应的预定义引用类型（分别为 Integer、Character、Double 和 Boolean）之间也存在强制转换。我们将在第 15 章中详细了解这些装箱和拆箱强制转换。

第 8 章表明，强制转换与重载之间可能存在棘手的交互。Java 同时支持两者，这也是给 Java 强制转换下精确定义如此困难的原因之一。但对于你将要处理的简单示例，你不应该遇到那种问题。

### 表达式语句

```
<expression-statement> ::= <expression> ;
```

Java 中的语句是一条发出命令的短语。与表达式不同，它没有值；它仅为了其副作用而执行。语句是任何命令式语言的核心。在 Java 中，每个方法都由一系列语句组成（实际上是一个复合语句，你稍后将了解更多内容）。

最简单的 Java 语句是表达式语句。在表达式后写一个分号，就构成了一条语句。表达式的值会被丢弃，因此只有其副作用很重要。与 C 和 C++ 不同，Java 要求 <expression> 必须是可能实际产生副作用的内容。它必须是使用具有副作用的运算符之一的表达式、一个方法调用，或一个对象创建表达式。例如，Java 不允许将 x=y; 作为语句，而 C 允许。

| Java 语句 | 英语中的等效命令 |
| :--- | :--- |
| `speed = 0;` | 将 0 存储在 speed 中。 |
| `a++;` | 将 a 的值增加 1。 |
| `inTheRed = cost > balance;` | 如果 cost 大于 balance，则将 inTheRed 设置为 true。否则将其设置为 false。 |

### 复合语句

```
<compound-statement> ::= { <statement-list> }
<statement-list> ::= <statement> <statement-list> | <empty>
```

复合语句由一个左花括号、随后的任意数量的语句，以及一个右花括号组成。在最常见的情况下，复合语句内部的语句是表达式语句。如你在上一节中所见，表达式语句都以分号结尾。因此你会得到类似这样的内容：

```
{
    expression;
    expression;
    ...
    expression;
}
```

但这只是一种可能性。复合语句内部的每条语句可以是任何 Java 语句，并且并非所有 Java 语句都以分号结尾。

复合语句是一条按给定顺序执行其组件语句的命令。复合语句背后的思想是：Java 语法中有许多地方只允许一条语句。你常常会发现想要将多条语句塞进一条语句的位置。没问题：那条语句可以是一个复合语句，它始终允许你塞进所需的任意数量语句。这就像被许愿一个愿望，然后用那个愿望去许更多愿望一样。

| Java 语句 | 英语中的等效命令 |
|---|---|
| `{<br>  a = 0;<br>  b = 1;<br>}` | 将 0 存储在 a 中，然后将 1 存储在 b 中。 |
| `{<br>  a++;<br>  b++;<br>  c++;<br>}` | 递增 a，然后递增 b，接着递增 c。 |
| `{ }` | 什么都不做。 |

在 Java 中，复合语句还用作作用域块。复合语句内新局部变量的定义通过声明语句进行。

### 声明语句

```
<declaration-statement> ::= <declaration> ;
<declaration> ::= <type> <variable-name>
| <type> <variable-name> = <expression>
```

声明语句引入一个局部变量。新变量可以在声明过程中赋予初始值。Java 对新定义使用经典的块作用域规则；其作用域从定义点延伸到其声明所在的块（通常是复合语句）的末尾。

| Java 语句 | 英语中的等效命令 |
|---|---|
| `boolean done = false;` | 定义一个名为 done、类型为 boolean 的新变量，并将其初始化为 false。 |
| `Point p;` | 定义一个名为 p、类型为 Point 的新变量。（不要初始化它。） |
| `{<br>  int temp = a;<br>  a = b;<br>  b = temp;<br>}` | 交换整数变量 a 和 b 的值。 |

相同的 <declaration> 语法也用于类定义中，用于声明类的字段。

### if 语句

```
<if-statement> ::= if (<expression>) <statement>
| if (<expression>) <statement> else <statement>
```

<expression> 可以是任何布尔值表达式。<else> 部分是可选的。括号不是可选的。请注意，上面显示的语法片段存在悬空 else 歧义。这通常按第 3 章中讨论的方式解决。

if 语句是一条命令，用于求值表达式，如果该值为 true，则执行第一条语句。第二种形式还提供一个备选语句，在值为 false 时执行。

| Java 语句 | 英语中的等效命令 |
| :--- | :--- |
| `if (i > 0) i--;` | 递减 i，但仅当其大于零时。 |
| `if (a < b) b -= a; else a -= b;` | 从 a 或 b 中较大的一个减去较小的一个。 |
| `if (reset) { a = b = 0; reset = false; }` | 如果 reset 为 true，则将 a 和 b 清零，然后将 reset 设置为 false。 |

### while 语句

```
<while-statement> ::= while (<expression>) <statement>
```

<expression> 可以是任何布尔值表达式。while 语句对 <expression> 求值。如果该值为 false，则不再发生其他事情；<statement> 不会被执行。如果该值为 true，则执行 <statement>。然后整个过程重复。<expression> 的值会被重新测试，while 循环持续到 <expression> 最终变为 false。

| Java 语句 | 英语中的等效命令 |
| :--- | :--- |
| `while (a < 100) a += 5;` | 只要 a 小于 100，就继续向 a 添加 5。 |

| 代码 | 描述 |
| :--- | :--- |
| `while (a != b)<br>if (a < b) b -= a;<br>else a -= b;` | 从 a 或 b 中较大的一个减去较小的一个。继续这样做，直到 a 和 b 相等。（这是欧几里得算法，用于求两个正整数的最大公约数 GCD。a 和 b 的结果值即为原始值的 GCD。） |
| `while (time > 0) {<br>simulate();<br>time--;<br>}` | 只要 time 大于零，就调用当前类的 simulate 方法，然后递减 time。 |
| `while (true) work();` | 一遍又一遍地调用当前类的 work 方法，永不停止。 |

Java 有三种不同的循环，使用关键字 while、for 和 do。本书不会使用 for 和 do 循环。while 循环最简单，足以完成本书中的练习。

### return 语句

```
<return-statement> ::= return <expression>;
| return;
```

可以返回值的方法最终必须执行语句 return <expression>;。该语句会导致方法体的执行停止。方法会立即将 <expression> 的值返回给其调用者。<expression> 必须具有正确的类型——即方法声明中所说的方法返回的类型。

不返回值的方法——即返回类型为 void 的方法，如你下面将看到的——根本不必执行显式的 return 语句。当构成方法体的复合语句执行完毕时，此类方法会自动返回给其调用者。尽管如此，语句 return;（不带 <expression>）可以用于立即返回给调用者，即使尚未到达方法体的末尾。

### 13.4 类定义

现在你已经了解了一些 Java 表达式和语句，终于可以（终于！）着手编写完整的类定义了。让我们从一个示例开始，你



您可能已经熟悉——一个整数链表，其实现方式与 ML 的 int 列表类型非常相似。

```
/**
 * A ConsCell is an element in a linked list of
 * ints.
 */
public class ConsCell {
    private int head; // the first item in the list
    private ConsCell tail; // rest of the list or null
}

/**
 * Construct a new ConsCell given its head and tail.
 * @param h the int contents of this cell
 * @param t the next ConsCell in the list or null
 */
public ConsCell(int h, ConsCell t) {
    head = h;
    tail = t;
}

/**
 * Accessor for the head of this ConsCell.
 * @return the int contents of this cell
 */
public int getHead() {
    return head;
}

/**
 * Accessor for the tail of this ConsCell.
 * @return the next ConsCell in the list or null
 */
public ConsCell getTail() {
    return tail;
}

/**
 * Mutator for the tail of this ConsCell.
 * @param t the new tail for this cell
 */
public void setTail(ConsCell t) {
    tail = t;
}
```

此示例包含注释。在 Java 中，一行中 `//` 之后的所有内容以及 `/*` 和下一个 `*/` 之间的所有内容都被视为注释。语言系统大多会忽略注释。

类中的所有内容都使用访问说明符 `public` 或 `private` 来定义，类本身也是如此。`public` 定义是指可以从程序中任何位置使用的定义。`private` 定义只能从类内部使用。目前，请遵循一个简单的策略：将所有字段声明为 `private`，其余部分声明为 `public`。在实际的 Java 程序中，您会做出更微妙的选择，但这个简单的策略是一个相当不错的起点。对象应该表现得像是知道如何对自身执行操作的小型数据包。程序的其他部分不应该能够修改对象的字段，因此它们全部为 `private`。程序的其他部分应该能够请求对象执行操作，因此其方法为 `public`。（Java 还有另外两个中间级别的可访问性：`protected` 和默认包访问权限。这些与 Java 中更高级的内容——包和继承——交互作用，因此本章不会使用它们。）

ConsCell 类的定义包含两个字段，`head` 和 `tail`。请注意，在类中声明字段的语法与您之前看到的声明语句的语法相同，只是添加了访问说明符（此声明使用了 `private`）。

在 ConsCell 定义的字段之后，是该类的构造函数定义。构造函数期望一个 `int` 和一个 `ConsCell` 作为参数。它使用它们来初始化新对象的 `head` 和 `tail` 字段。如您所见，构造函数是通过给出访问说明符（此处为 `public`），后跟类名的重复（`ConsCell`），后跟参数列表，后跟构造函数体的复合语句来定义的。如前所示，对象创建表达式传递的参数必须与构造函数期望的参数匹配。对于 `ConsCell`，对象创建表达式必须指定单元格的 `head` 和 `tail`；例如，`new ConsCell(1, null)`。

请注意，构造函数可以通过使用简单名称来访问正在构建的对象的字段，就像它们是局部变量一样。在构造函数之后的实例方法 `getHead`、`getTail` 和 `setTail` 中也是如此。实例方法是通过给出访问说明符（此处为 `public`），后跟方法返回的类型，后跟方法名，后跟参数列表，后跟方法体的复合语句来定义的。`getHead` 和 `getTail` 方法是访问器。它们除了返回字段的值之外什么也不做。类中还包含一个 `setTail` 方法。它提供了一种请求 `ConsCell` 更改其 `tail` 字段的方式——在 ML 中使用列表元素时这是不可能做到的。我们在这里不会进一步使用 `setTail`，但您可能会发现它对于章末的一些练习很有用。

- 对于格式化块注释，有一个简单的标准。名为 javadoc 的语言系统工具可以用于遵循此标准的程序。javadoc 工具从 Java 程序中提取块注释，并从中生成 Web 文档。本书不会进一步讨论这种标准注释风格，但在块注释中确实遵循它。即使不使用 javadoc，这种风格也有其优点。

构造函数定义看起来像方法定义，区别在于构造函数定义没有返回类型，其名称是类名。向构造函数定义添加返回类型是从编译器获得令人困惑的错误消息的肯定方式，因此请小心！

ConsCell 类几乎可以直接用于以 ML 的方式实现列表（至少是整数列表）。请考虑以下 ML 定义序列：

```
val a = nil;
val b = 2 :: a;
val c = 1 :: b;
val x = (length a) + (length b) + (length c);
```

在 Java 中编写类似内容需要相当于 ML 的 `::` 运算符和 `length` 函数的操作。请记住，我们不能像在 ML 中那样编写独立函数；我们编写的任何函数都必须是某个类的方法。

我们将探讨两种不同的解决方案。第一种是将 `length` 和 `cons` 实现为 `ConsCell` 类的类方法。我们可以将这些方法添加到 `ConsCell` 的类定义中：

```
/**
 * Get the length of a list of ConsCells.
 * @param a the first ConsCell in the list or null
 * @return the int length
 */
public static int length(ConsCell a) {
    int len = 0;
    while (a != null) {
        len++;
        a = a.getTail();
    }
    return len;
}

/**
 * Return the result of consing an int onto a
 * list of ConsCells.
 * @param a the int to cons onto the list
 * @param b the first ConsCell in the list or null
 * @return the first ConsCell in the new list
 */
public static ConsCell cons(int a, ConsCell b) {
    return new ConsCell(a,b);
}
```

请注意关键字 `static`。这将类方法定义与实例方法定义区分开来。作为类方法，这些类似于普通的 ML 函数；它们只操作其显式参数，没有字段（没有 `head` 或 `tail`）可供使用。使用这些方法，我们可以非常接近地模仿 ML 的操作序列：

```
ConsCell a = null;
ConsCell b = ConsCell.cons(2,a);
ConsCell c = ConsCell.cons(1,b);
int x = ConsCell.length(a) + ConsCell.length(b)
    + ConsCell.length(c);
```

不幸的是，这种解决方案不是面向对象风格的良好示例。（在 Java 中编写大量类方法可能是非面向对象思维的症状。）`length` 和 `cons` 方法对作为参数传递的列表执行操作。为了实现更面向对象的风格，我们应该将这些操作实现为列表知道如何对自身执行的操作。类方法调用 `ConsCell.length(b)` 实际上是说，“计算 `b` 的长度。”我们希望一个实例方法调用 `b.length()`，实际上是说，“请 `b` 提供其长度。”

以这种方式实现只有一个问题：我们使用 `null` 来表示空列表。在此示例中，我们将无法使用类似 `a.length()` 的表达式来计算 `a` 的长度，因为 `a` 是 `null`——那里没有我们可以调用其方法的对象。这行不通。您可能想要实现的所有列表操作——`length`、`append`、`reverse` 等等——都应该既适用于空列表，也适用于非空列表。

解决方案是创建一个单独的 `IntList` 类，它使用 `ConsCell` 类。以下是一个包含 `cons` 方法和 `length` 方法的示例：

```
/**
 * An IntList is a list of ints.
 */
public class IntList {
    private ConsCell start; // first in the list or null

    /**
     * Construct a new IntList given its first ConsCell.
     * @param a the first ConsCell in the list or null
     */
    public IntList(ConsCell s) {
        start = s;
    }

    /**
     * Cons the given element h onto us and return the
     * resulting IntList.
     * @param h the head int for the new list
     * @return the IntList with head h and us for a tail
     */
    public IntList cons (int h) {
        return new IntList(new ConsCell(h,start));
    }

    /**
     * Get our length.
     * @return our int length
     */
    public int length() {
        int len = 0;
        ConsCell cell = start;
        while (cell != null) { // while not at end of list
            len++;
            cell = cell.getTail();
        }
        return len;
    }
}
```

使用此类定义，我们可以以更面向对象的风格匹配 ML 的操作序列：

```
IntList a = new IntList(null);
IntList b = a.cons(2);
IntList c = b.cons(1);
int x = a.length() + b.length() + c.length();
```

您现在已经看到了在 Java 中实现 ML 风格整数列表问题的两种解决方案。第一种大量使用了类方法，最终得到的实现与您在普通命令式语言中看到的非常相似。第二种解决方案更多地使用了实例方法。以对象为思维方式——即知道如何对自身执行操作的小型数据包——会导致这种实现。两种实现都是命令式的；两种情况都使用了赋值和 `while` 循环，而不是递归。但第二种实现比第一种更面向对象。

这是一个风格问题。如您所见，Java 不强迫您以面向对象的风格编写代码。它当然鼓励这种风格。例如，Java 不允许独立函数，而是强迫您将函数编写为类的方法。但您可以通过实现一个带有许多类方法的单个大类来绕过这一点。结果将非常类似于 C 程序，根本不具备面向对象性。Java



也鼓励一种命令式风格。它有许多带副作用的表达式和几种循环结构。但你可以通过避免副作用并始终使用递归代替循环来规避这一点。结果将类似于一个ML程序，根本不具备命令式特征。例如，IntList类的length方法本可以用函数式风格这样编写：

```
public int length() {
    if (start == null) return 0;
    else return start.length();
}
```

它使用了ConsCell类的length方法，该方法本也可以用函数式风格编写：

```
public int length() {
    if (tail == null) return 1;
    else return 1 + tail.length();
}
```

由此得到的实现仍然是面向对象的，但现在是函数式而非命令式的。在ML中，这是计算列表长度的好方法，但在Java中却很不自然。这并不是说递归在命令式语言中总是不自然。有时递归解决方案效果更好，即使在Java中也是如此，你将在后面的章节中看到示例。但在Java中用递归函数取代简单的计数循环，这简直是背道而驰。

### 13.5 关于引用和指针

IntList类有一个名为start的字段，它是对ConsCell对象的引用。但引用究竟是什么？如果你以前使用过带有指针的语言，比如C或C++，那么你就知道引用的简单解释：引用就是指针。引用是用于对象的内存块的地址。以下是IntList类的构造函数：

```
public IntList(ConsCell s) {
    start = s;
}
```

传递给参数s的不是对象本身——而是对象的地址。存储在局部变量start中的也不是对象的副本——而是对象的地址。不会创建对象的副本。

另一方面，你有时会听到有人说Java类似于C++，但没有指针。从某个角度来看，这是正确的。C和C++具有指针操作，这些操作揭示了指针作为内存地址的底层表示。例如，在C和C++中，如果p是指向数组元素的指针，那么p+1就是指向数组下一个元素的指针。这种操作暴露了C和C++指针的机器级、内存地址特性。相比之下，用Java引用能做的事情很少。你可以使用它来访问对象的方法和变量，可以将其与另一个引用进行相等性比较，可以将其作为参数传递或存储在变量中，但你当然不能对它进行任何算术运算。Java引用可能被实现为指针，但从Java程序的角度来看，它仅充当对象的唯一标识符。Java程序无法判断引用是否实际上是指向对象的指针。例如，它可能是指向对象的指针的指针，或者可能是对象数组的索引。

这有时会让已经了解C++并试图学习Java的人感到困惑。在C++中，局部变量可以是对象，也可以是指向对象的指针。在Java中，局部变量不能是对象；它只能是对象的引用。Java对象永远不会分配在活动记录中。2 以下是并排比较：

| C++ | 等效Java |
| :--- | :--- |
| `IntList* p;` | `IntList p;` |
| `p = new IntList(0);` | `p = new IntList(null);` |
| `p->length();` | `p.length();` |
| `p = q;` | `p = q;` |
| `IntList p(0);` | `无等效项。` |
| `p.length();` | |
| `p = q;` | |

第一行显示两种语言都将局部变量p用作指向对象的指针。第二行显示C++将局部变量p用作实际对象，这在Java中是不可能的。请注意，C++有两个选择运算符：当p是实际对象时，p->x选择方法x。Java只有一个选择运算符：当p是对象的引用时，p.x选择方法x。

### 13.6 开始使用Java语言系统

ML语言系统的交互式方法使得在前面的章节中轻松尝试小段ML代码。使用大多数Java语言系统并不那么容易。你必须编写一个小程序来测试你的代码并打印一些结果。本节介绍如何编写和运行一个产生一些输出的Java程序。

你需要一个Java语言系统来尝试Java代码并解决练习。如果你是作为有组织课程的一部分阅读本书，你的老师可能会给你在本地系统上运行Java的说明。如果没有，或者如果你想要自己的副本，有几个很好的Java语言系统可免费获得。本书的网站有用于下载适用于Windows、Mac和Unix系统的合适软件的最新链接。

一个易于使用的标准系统是由Sun Microsystems, Inc.提供的Java开发工具包（JDK）。下面的示例展示了如何使用JDK来编译和运行一个简单的Java程序。

JDK包含各种工具：调试器、反汇编器、小程序查看器等等。但对于练习，你只需要两个工具：Java编译器javac和Java启动器java。你马上就会看到如何使用这两个工具，但首先让我们编写一个小程序来试用它们。

为了获取输出，我们将使用一个名为System.out的预定义Java对象。它有两个实例方法，print和println，可用于简单输出。第一个，System.out.print(x)，只是打印其参数x。System.out.println(x)做同样的事情，但之后立即开始新的一行。例如，以下是IntList类的print方法定义，以便IntList知道如何打印自身：

```
/**
 * Print yourself to System.out.
 */
public void print() {
    System.out.print("[");
    ConsCell a = start;
    while (a != null) {
        System.out.print(a.getHead());
        a = a.getTail();
        if (a != null) System.out.print(", ");
    }
    System.out.println("]");
}
```

将该方法添加到IntList类后，我们测试代码所需的只是一个main方法。main方法是一个名为main的静态公共方法，它接受一个String值数组作为参数。（该参数中的String值来自运行程序的命令行。暂时忽略它们。）Java语言系统在运行程序时调用main方法来启动程序。以下是一个名为Driver的类，它包含用于测试IntList类的main方法：

```
public class Driver {
   public static void main(String[] args) {
      IntList a = new IntList(null);
      IntList b = a.cons(2);
      IntList c = b.cons(1);
      int x = a.length() + b.length() + c.length();
      a.print();
      b.print();
      c.print();
      System.out.println(x);
   }
}
```

任何类都可以有main方法。我们本可以将其添加到IntList或ConsCell中。但为了保持事物分离，我们将其放在一个单独的类中。

现在我们只需要编译三个类（ConsCell、IntList和Driver），然后运行Driver类的main方法。如果你使用JDK工具，第一步是将三个类定义保存在同一目录中的三个文件里：ConsCell.java、IntList.java和Driver.java。注意大小写。文件名必须与类名完全匹配。

现在键入命令javac Driver.java。这将在Driver.java上运行Java编译器，并间接地在它需要的其他类上运行（ConsCell.java和IntList.java）。如果一切输入正确，这不应该有任何错误或输出。如果你现在检查目录，你会发现三个新文件，ConsCell.class、IntList.class和Driver.class。这些是编译后的Java文件，包含用于Java虚拟机的Java字节码（如前面在第4章中讨论过的）。

现在你可以通过键入命令java Driver来运行程序。这通过运行Driver类的main方法来启动Java程序。main方法打印其输出：

```
[]
[2]
[1, 2]
3
```

就这么多。





顺便说一句，Java程序运行有两种常规方式：作为应用程序或作为小应用程序。本示例是一个应用程序。Java语言系统通过执行类的main方法来运行它。Java应用程序就像任何其他语言中的普通程序一样。它可以读写文件、打开和关闭窗口，并执行操作系统和硬件允许的任何其他操作。相比之下，小应用程序是在Web浏览器下运行的Java程序。小应用程序的功能受到严格限制，以确保安全，例如，确保访问包含Java小应用程序的网页不会给您的计算机带来病毒。小应用程序没有main方法，而是具有响应特定事件的方法。例如，小应用程序有一个paint方法，当小应用程序需要重新绘制其网页部分时，系统会调用该方法。Java API包含一个预定义的Applet类，为小应用程序提供适当的接口。一如既往，本书不会详细介绍庞大的Java API，因此Java示例将展示应用程序而非小应用程序。

### 13.7 结论

本章介绍了Java。它介绍了语言的以下部分：

- Java类型int、char、double、boolean、null和String，以及如何编写每种类型的常量。
- 纯Java运算符+、-、*、/、%、<、>、<=、>=、==、!=、&&、||、|、&和!。
- 条件(x ? y : z)表达式。
- 具有副作用的运算符(+=、-=、*=、/=、%=、++和--)。
- 调用实例方法，以及String实例方法length、equals、charAt和toUpperCase。
- 调用类方法，以及名为valueOf的String类方法。
- 使用new关键字的对象创建表达式。
- 简单语句：表达式语句、复合语句、声明语句以及if、while和return语句。
- 类定义，使用public和private访问说明符。

这些Java知识足以完成接下来的练习。

## 练习

除非练习另有说明，否则您应该以命令式、面向对象的风格实现这些练习的解决方案。使用Driver类测试您的解决方案，如本章所示。

### 练习1

按照13.6节的说明测试本章中的类——ConsCell（不包含那些额外的静态方法）、IntList和Driver。使用您的Java语言系统编译和运行它们。

### 练习2

向`IntList`类添加一个`contains`实例方法，使得如果int值`n`出现在`IntList` `x`中，则`x.contains(n)`返回true，否则返回`false`。

### 练习3

向`IntList`类添加一个`equals`实例方法，使得如果`IntList` `x`和`IntList` `y`具有完全相同的整数且顺序相同，则`x.equals(y)`返回true，否则返回`false`。`x.equals(y)`始终等价于`y.equals(x)`应该为真。此外，如果`x==y`则`x.equals(y)`也应该为真，尽管逆命题不一定为真。

### 练习4

向`IntList`类添加一个`append`实例方法，使得`x.append(y)`返回一个等于`IntList` `x`后跟`IntList` `y`的`IntList`。`x`或`y`不应有副作用。(_提示:_ 您需要复制`x`。)

### 练习5

向`IntList`类添加一个`reverse`实例方法，使得`x.reverse()`返回`IntList` `x`的逆序`IntList`。`x`不应有副作用。

### 练习6

向`IntList`类添加一个`reverseMe`实例方法，使得`x.reverseMe()`不返回值，但具有反转`x`内容的副作用。（如果您先制作`x`的逆序副本，这会更容易。就地进行反转而不创建任何新的`ConsCell`对象则更难，也更有趣。）

### 练习7

向`IntList`类添加一个`sort`实例方法，使得`x.sort()`返回`IntList` `x`的一个版本，按非递减顺序排序。您可以使用任何喜欢的排序算法。`x`不应有副作用。

### 练习8

向`IntList`类添加一个`sortMe`实例方法，使得`x.sortMe()`不返回值，但具有将`IntList` `x`的内容排序为非递减顺序的副作用。使用归并排序算法，且不创建任何新的`ConsCell`对象。

### 练习9

以递归、函数式风格（但仍然是面向对象的）实现append（来自练习4），如本章中对length所做的那样。

### 练习10

创建一个名为Int的类，包含以下组件：

- a. 一个用于存储int值的字段。
- b. 一个构造函数，使new Int( x )创建一个存储int值x的Int对象。
- c. 一个实例方法toString，使x.toString()以字符串形式返回Int对象x的值。
- d. 一个实例方法plus，使x.plus( y )返回一个新的Int对象，其值为Int x的值加上Int y的值。不应有副作用。
- e. 实例方法minus、times和div，类似于上述plus方法。（div方法应执行整数除法，类似于int值上的/运算符。）
- f. 一个实例方法isPrime，使x.isPrime()在Int x的值为质数时返回true。

在某些面向对象语言中，如Smalltalk，绝对万物皆对象——整数、布尔值、字符、字符串，一切皆是。在这样的语言中，算术运算确实有点像这个练习那样工作，尽管语言可能为运算符提供更自然的语法。

### 练习11

Java中的原始类型long与int具有相同的运算符，但使用两倍的位数——64位二进制补码表示。修改练习10中的Int类，使其完全使用long值而不是int值。比较Int类的两种实现，并列出您所做的所有更改。

### 练习12

创建一个名为IntVar的类，包含以下组件：

- a. 一个用于存储Int引用的字段（使用练习10中的Int类）。
- b. 一个构造函数，使new IntVar()创建一个未初始化状态的Int对象。
- c. 一个实例方法write，使x.write( y )将Int y存储在IntVar x中。
- d. 一个实例方法read，使x.read()返回存储在IntVar x中的Int引用。如果IntVar x处于未初始化状态，则x.read()的行为未定义。
- e. 一个实例方法isInitialized()，使x.isInitialized()在IntVar x处于已初始化状态时返回true——即，如果x.write曾经被调用过——否则返回false。

考虑Int和IntVar两个类。哪一个对应于左值，哪一个对应于右值？请解释。

### 练习13

在本练习中，您将创建一个表示整数集合的IntSet类。实现此功能有多种不同的方法，但对于本练习，您应该使用二叉搜索树（见第11章练习11）作为存储集合的内部数据结构。树不需要平衡。除了实际的IntSet类之外，您还需要创建一个或多个额外类来表示二叉搜索树的节点。IntSet类应具有以下组件：

- a. 一个构造函数，使new IntSet()创建一个表示空集的IntSet对象。
- b. 一个find实例方法，使x.find(n)在n是IntSet x的元素时返回true，否则返回false。（find方法不应搜索树中的每个节点，而只应搜索根据二叉搜索树的定义可能包含n的那些节点。）
- c. 一个add实例方法，使x.add(n)不返回值，但将整数n添加到集合x中。如果n已经存在于x中，则x不应更改。
- d. 一个toString()实例方法，使x.toString()返回表示集合排序内容的字符串。例如，如果x表示集合{1,7,2,5}，则x.toString()应返回"{1,2,5,7}"。

## 进一步阅读

有许多优秀的书籍和在线资源可以帮助您入门Java。这是一个极好的资源：

Zakhour, Sharon, Scott Hommel, Jacob Royal, Isaac Rabinovitch, Tom Risser, and Mark Hoeber. 《Java™教程：基础简明教程》，第4版。Prentice Hall PTR，2006年。

它涵盖了基础知识，并且（与本面向语言的介绍不同）非常关注Java API。本书是免费在线教程集合http://java.sun.com/docs/books/tutorial/的一个子集。





![](img/59c71329d91531d37012d04b9ebf1704_258_0.png)

## 第 14 章 内存管理

### 14.1 简介

当程序运行时，许多不同种类的数据必须存储在计算机内存中。程序本身必须存储在内存的某个位置。必须为程序使用的常量数据（如数值常量、字符串常量等）留出空间。程序变量的值必须存储在内存中。通常，像文件缓冲区这样的辅助数据结构必须在内存中分配。当然，还必须分配内存空间以满足程序的显式请求；例如，C 语言中的 malloc 或 Java 中的 new。

你可能已经注意到，上一段中的每个句子都是被动语态——空间“必须被找到”，值“必须被存储”，内存空间“必须被分配”。是谁完成了所有这些查找、存储和分配工作？在程序开始运行之前，加载器会为所有静态分配的数据块在内存中找到空间，如第 4 章所示。但这里有一个有趣的隐藏参与者：运行时内存管理。大多数现代语言都需要一个复杂且大部分隐藏的运行时支持代码库，来执行动态内存分配的琐事。

### 14.2 使用 Java 数组的内存模型

内存管理技术对于每种不同的语言、操作系统和内存架构组合略有不同。本章将假设操作系统为每个运行中的程序授予一个或多个固定大小的内存区域，用于其动态分配。当今的通用计算机拥有比这更灵活、更复杂的操作系统和内存架构。本章末尾将回到其中的一些复杂问题。目前，这个简单模型足以说明内存管理的一些关键思想。

为了使这一点更具体（并获得更多 Java 练习），让我们来看看 Java 中一些内存管理技术的实现。这需要第 13 章未涉及的一部分 Java 内容——数组。以下是 Java 中数组声明和初始化的示例：

```
int[] a = null;
```

这声明 a 为指向 int 值数组的引用，并将其初始化为 null。数组本质上是一个对象，因此第 13 章中关于引用和引用类型变量的所有内容也适用于数组。类型 int[] 表示 int 值的数组。一般来说，要在 Java 中指定数组类型，请给出元素类型，后跟一对方括号。例如，char[] 是 char 值数组的类型，String[] 是字符串数组的类型。（String[][] 是字符串数组的数组的类型——实际上是二维字符串数组——但本书不会使用多于一维的数组。）上述声明将 a 初始化为 null，因此虽然 a 可以保存指向 int 值数组的引用，但它最初并不保存对任何内容的引用。

要使 a 成为指向数组的引用，请分配一个数组并将引用赋给 a，如下所示：

```
a = new int[100];
```

这会创建一个包含 100 个 int 值的新数组，并将对该新数组的引用存储在 a 中。创建数组时使用关键字 new，类似于创建对象；但不是构造函数参数，而是在方括号中给出数组的大小：a 可以像下面这样在一行中声明并为其分配数组：

```
int[] a = new int[100];
```

这个循环将值 5 存储在数组的 100 个元素中的每一个中。

```
int i = 0;
while (i < a.length) {
    a[i] = 5;
    i++;
}
```

数组元素使用索引表示法 array[index] 来引用，其中 array 是值为数组引用的表达式，index 是 int 类型的表达式。Java 中的数组索引始终从零开始，因此表达式 a[0] 引用数组 a 的第一个元素。由于 a 有 100 个元素，这些元素的索引范围从 0 到 99。表达式 array[index] 可以在 Java 允许使用变量的任何地方使用。你可以为其赋值、在表达式中使用其值，或将其作为参数传递。（如果数组元素恰好是一个对象，你甚至可以调用它的方法。）你可以使用表达式 a.length 获取数组中的元素数量。请注意，上面的示例使用了 (i<a.length) 而不是 (i<a.length)。这是因为当 i 等于 100 时循环不应该运行；最后一个合法索引是 99。

数组是命令式语言的一个特别优势。许多重要的计算问题最好使用内容随程序运行而变化的数组来解决。例如，模拟物理系统（从星系到行星气候再到分子结构）形成的程序，通常使用大型数组来建模系统。使用缺乏数组的编程语言（如纯函数式语言）难以高效地解决此类问题。（ML 有数组——这是该语言中被跳过的非函数式部分之一。）

回到内存管理，假设操作系统为每个运行中的程序授予一个或多个固定大小的内存区域，用于其动态分配。这些内存区域将被视为 int[] 数组。以下页面中实现的内存管理技术将采用以下形式的 Java 类：

```
public class MemoryManager {
private int[] memory;
/**
 * MemoryManager constructor.
 * @param initialMemory the int[] of memory to manage
 */
public MemoryManager(int[] initialMemory) {
memory = initialMemory;
}
... 
}
```

初始内存数组是构造函数的参数。想象一下，这是操作系统授予运行程序的用于动态分配的固定大小内存区域之一。内存管理器提供可由运行程序调用的方法，以在内存数组中分配和释放地址块。

不用说，你可能不会以这种方式实际为真实语言系统实现内存管理。将内存管理器呈现为 Java 对象的目的是说明一些算法，并让你有更多阅读和编写 Java 的练习。

### 14.3 栈

第 12 章探讨了为变量查找内存位置的问题。特别是，它探讨了激活记录的组织——包含特定于函数激活的变量和其他数据的内存块。你了解到，实现激活记录的最简单方法是静态分配它们。这种实现不需要任何运行时内存管理，因为加载器在程序开始运行之前就为所有静态分配的数据块找到了空间。

你还在第十二章中了解到，只有当函数不能同时有两个活动记录时，静态分配激活记录才足够。特别是，只有当函数不是递归时才有效。由于大多数现代语言（包括旧语言的现代方言）都允许递归，我们需要考虑如何在运行时分配激活记录。对于许多语言，激活记录在运行时形成一个栈。调用时入栈，返回时出栈。如何实现这种激活记录栈的分配和释放？这是最简单的内存管理问题之一。内存管理器可以利用栈顺序——即第一个分配的激活记录将是最后一个被释放的记录这一事实。

下面的栈管理器实现将激活记录放在内存数组中，从最高地址开始向下增长。1 此图显示了一个初始的、空的八字内存数组。栈管理器记录栈顶的地址。最初 top 为 8，因为栈从最高地址向下增长且最初为空。

![](img/59c71329d91531d37012d04b9ebf1704_262_0.png)

在本章中，内存数组的空闲区域将以灰色显示。这些是当前未分配给运行程序的地址。

假设运行程序现在需要一个三字的激活记录。它向栈管理器请求分配。在此模型中，栈管理器是对管理内存数组的对象的引用。运行程序调用方法 m.push(3)，告诉栈管理器需要多少字。该方法返回地址 5——即现在分配给运行程序的三字块中的第一个地址。内存数组现在如下所示：



![](img/59c71329d91531d37012d04b9ebf1704_263_0.png)

虽然第一个激活记录占据地址 5、6 和 7，但为其分配的块实际上从地址 4 开始。栈管理器使用额外的字来存储 top 的先前值，在记录被弹出时会用到它。²

2. 这并非严格必要。当调用函数时，它会分配一个激活记录。当函数返回时，它会释放该记录。由于该函数知道自己分配了多少空间，它可以通过将该数值加到当前激活记录的地址上来计算前一个激活记录的地址。但在实践中这似乎很少见。语言系统的其他部分，如调试-

![](img/59c71329d91531d37012d04b9ebf1704_263_1.png)

假设运行中的程序现在需要一个包含两个字的激活记录。它调用栈管理器方法 m.push(2)，告知需要多少个字。该方法返回地址 2——即现在分配给运行程序的两个字块中的第一个地址。内存数组现在如下所示：

虽然第二个激活记录占据地址 2 和 3，但为其分配的块实际上从地址 1 开始。与之前一样，栈管理器使用额外的字来存储 top 的先前值。内存数组现在还剩一个空闲字。这不足以容纳更多的激活记录（即使是一个字的记录实际上也需要两个字，因为需要额外的字来存储 top）。因此，任何后续对 push 的调用都将导致栈溢出。

当使用第二个激活记录的函数执行完毕时，它将调用另一个栈管理器方法 m.pop() 来释放该记录。m.pop() 所需做的只是从内存数组中存储的先前值重新加载 top——top = memory[top]。栈管理将恢复到前一幅图所示的状态。第二次调用 m.pop() 将弹出第一个激活记录，使数组回到初始的空栈状态。

现在你已经看到该栈管理算法的实际运行示例，以下是其 Java 实现。（此实现使用了一种之前未见过的 Java 语句——throw 语句。push 方法使用它来发出栈溢出信号。throw 语句将在第 17 章中详细探讨。）

```java
public class StackManager {
    private int[] memory; // the memory we manage
    private int top; // index of top (lowest) stack block

    /**
     * StackManager constructor.
     * @param initialMemory the int[] of memory to manage
     */
    public StackManager(int[] initialMemory) {
        memory = initialMemory;
        top = memory.length;
    }

    /**
     * Allocate a block and return its address.
     * @param requestSize int size of block, > 0
     * @return block address
     * @throws StackOverflowError if out of stack space
     */
    public int push(int requestSize) {
        int oldtop = top;
        top -= (requestSize + 1); // extra word for oldtop
        if (top < 0) throw new StackOverflowError();
        memory[top] = oldtop;
        return top + 1;
    }

    /**
     * Pop the top stack frame. This works only if the
     * stack is not empty.
     */
    public void pop() {
        top = memory[top];
    }
}
```

尽管存在此技术的许多微小变体，但 StackManager 使用的通用“递增指针”技术非常常见。分配和释放只不过是对 top 地址的简单调整。它们效率极高；这是件好事，因为运行程序在每次函数调用和返回时都需要它们。但请记住，这种效率取决于分配和释放仅限于栈顺序这一事实。没有这一限制，内存管理将是一个更困难的问题。

### 14.4 堆

许多语言具有需要无序运行时内存分配和释放的语法结构。有些是显式的：

- C 程序通过调用库例程 malloc 和 free 显式分配和释放内存。
- C++ 程序使用 new 和 delete 运算符创建新对象并处置不再需要的对象。
- PL/I 程序使用 allocate 和 free 语句动态分配和释放内存。

其他语言结构隐式地要求类似的分配和释放。例如，一种语言可能支持带缓冲的文件 I/O，文件缓冲区在打开文件时需要分配，在关闭文件时需要释放。一种语言可能支持动态可调整大小的数组，因此当数组被重新定义大小时，需要为其分配新空间并释放其先前的空间。此外，如第 12 章所示，在某些语言（如 ML）中，激活记录并不总是按栈顺序分配和释放。

前一节讨论了按栈顺序进行的内存管理。现在考虑无序运行时内存分配和释放。程序可以按任何顺序分配和释放块。

堆是内存块池，提供用于无序运行时内存分配和释放的接口。³

3. 单词 heap 在计算中还有另一个不相关的含义：一种节点以某种偏序出现的二叉树。这种数据结构用于经典的堆排序算法，以及作为实现优先队列的一种方式。根据唐纳德·克努斯（Donald Knuth）的说法，单词 heap 在其内存管理意义上开始出现在印刷品中大约是在 1975 年（参见《计算机程序设计艺术》（The Art of Computer Programming），第 1 卷，第 3 版，波士顿，马萨诸塞州：Addison-Wesley，2000 年，第 435 页）。数据结构意义上的用法至少早 10 年。本书将始终在其内存管理意义上使用单词 heap。

我们将实现一个堆管理器，通过两个函数 allocate 和 deallocate 提供分配和释放服务。allocate 函数接受一个整数参数——要分配的内存字数——并返回一个新分配的、至少包含那么多字的块的地址。deallocate 函数接受一个已分配块的地址——即之前 allocate 调用返回且尚未释放的地址之一——并释放从该地址开始的块，使其可被重复使用。这类似于 C 语言的 malloc 和 free 函数，是堆管理器向运行程序提供的接口的典型示例。（当然，程序员可能会看到一个更抽象的模型。例如，在 Pascal 中，new 过程为特定类型的值分配空间，而不透露可能使用多少内存。但语言系统必须使用类似 allocate 和 deallocate 的低级调用来实现此类抽象。）

暂时假设堆管理器与语言系统没有其他交互。后续章节将探讨具有检查，甚至可能修改运行程序所使用地址的堆管理器。

### 首次适配机制

首先考虑以下简单机制：

- 堆管理器维护一个空闲块链表，最初包含一个大的空闲块。
- 要分配一个块，堆管理器在空闲链表中搜索第一个足够大的空闲块。如果块末尾有额外空间，则将块拆分，并将上端未使用的部分返回到空闲链表。请求的下端部分分配给调用者。
- 要释放一个块，堆管理器将其返回到空闲链表的前面。

这是堆管理中最简单的机制之一：首次适配，空闲链表采用后进先出顺序。考虑一个具有 10 个字内存数组的堆管理器 heapManager m，并查看以下调用序列：

```
p1=m.allocate(4);
p2=m.allocate(2);
m.deallocate(p1);
p3=m.allocate(1);
```

下图显示了一个初始的、空的 10 字内存数组。堆管理器维护一个名为 freeStart 的变量，它是指向空闲块链表头部的链接。最初，整个内存数组是一个大的空闲块：

![](img/59c71329d91531d37012d04b9ebf1704_267_0.png)

堆中的每个块，无论是已分配还是空闲，其第一个字都存储其长度。对于空闲块，第二个字也被使用。它是空闲链表中下一个空闲块的地址。值 -1 用于表示空链接，即列表中最后一个块的链接。

运行程序现在进行其第一次分配，p1=m.allocate(4)。堆管理器发现空闲链表中的第一个（也是唯一的）块足够大。事实上，它太大了。堆管理器分配五个字（请求的四个字加上一个长度字），并将剩余部分返回到空闲链表。返回给运行程序的地址是 1，即请求的四个字中的第一个。





![](img/59c71329d91531d37012d04b9ebf1704_268_0.png)

接下来，运行中的程序进行第二次分配，p2=m.allocate(2)。堆管理器发现空闲列表中的第一个（也是唯一的）块足够大。和之前一样，它太大了。堆管理器分配三个字（请求的两个加上一个长度字），并将剩余部分返回到空闲列表。返回给运行中的程序的地址是 6，即请求的两个字中的第一个。

![](img/59c71329d91531d37012d04b9ebf1704_268_1.png)

接下来，运行中的程序释放其第一个已分配的块，m.deallocate(p1)。堆管理器将其返回到空闲列表的前面。

![](img/59c71329d91531d37012d04b9ebf1704_269_0.png)

空闲列表现在包含两个块，一个是五个字，一个是两个字。当运行中的程序进行最终内存分配，p3=m.allocate(1) 时，内存管理器找到空闲列表头部的五个字的块。它从中分配两个字（请求的一个加上一个长度字），并将剩余的三个字返回到空闲列表。

![](img/59c71329d91531d37012d04b9ebf1704_269_1.png)

对于最后一次分配，堆管理器有两种选择。两个空闲块中的任意一个都可以工作，而另一个的优势在于大小正好合适。但是，首次适配机制选择空闲列表中第一个足够大的块。

现在你已经看到了一个简单的堆管理机制的运行示例，以下是它的 Java 实现。这个实现使用了一种你之前未曾见过的 Java 声明方式。变量 NULL 被声明为 static、private 和 final。将其声明为 static 意味着整个类只有一个，而不是类中每个对象都有一个字段。将其声明为 final 意味着它在初始化后不能被重新赋值——NULL 将始终是 -1。这是在 Java 中声明命名常量的常见方式。值 -1 应该用作空闲列表中最后一个块的链接，而此声明允许使用名称 NULL 来实现该目的。

```java
public class HeapManager {
    static private final int NULL = -1; // our null link
    public int[] memory; // the memory we manage
    private int freeStart; // start of the free list

    /**
     * HeapManager constructor.
     * @param initialMemory the int[] of memory to manage
     */
    public HeapManager(int[] initialMemory) {
        memory = initialMemory;
        memory[0] = memory.length; // one big free block
        memory[1] = NULL; // free list ends with it
        freeStart = 0; // free list starts with it
    }

    /**
     * Allocate a block and return its address.
     * @param requestSize int size of block, > 0
     * @return block address
     * @throws OutOfMemoryError if no block big enough
     */
    public int allocate(int requestSize) {
        int size = requestSize + 1; // size including header
        // Do first-fit search: linear search of the free
        // list for the first block of sufficient size.
        int p = freeStart; // head of free list
        int lag = NULL;
        while (p != NULL && memory[p] < size) {
            lag = p; // lag is previous p
            p = memory[p + 1]; // link to next block
        }
        if (p == NULL) // no block large enough
            throw new OutOfMemoryError();
        int nextFree = memory[p + 1]; // block after p
        // Now p is the index of a block of sufficient size,
        // lag is the index of p's predecessor in the
        // free list, or NULL, and nextFree is the index of
        // p's successor in the free list, or NULL.

        // If the block has more space than we need, carve
        // out what we need from the front and return the
        // unused end part to the free list.

        int unused = memory[p] - size; // extra space in block
        if (unused > 1) { // if more than a header's worth
            nextFree = p + size; // index of the unused piece
            memory[nextFree] = unused; // fill in size
            memory[nextFree + 1] = memory[p + 1]; // fill in link
            memory[p] = size; // reduce p's size accordingly
        }

        // Link out the block we are allocating and done.

        if (lag == NULL) freeStart = nextFree;
        else memory[lag + 1] = nextFree;
        return p + 1; // index of useable word (after header)
    }

    /**
     * Deallocate an allocated block. This works only if
     * the block address is one that was returned by
     * allocate and has not yet been deallocated.
     * @param address int address of the block
     */
    public void deallocate(int address) {
        int addr = address - 1;
        memory[addr + 1] = freeStart;
        freeStart = addr;
    }
}
```

如你所见，堆比栈复杂得多。而且这种机制还不够复杂。它有一个缺陷，即使对于要求不高的应用程序，也会使其变得不切实际。

### 合并空闲块

之前的机制将大块拆分为小块，但从不逆转此过程。考虑在具有 10 个字的内存数组的 HeapManager m 上执行以下操作序列：

```
p1=m.allocate(4);
p2=m.allocate(4);
m.deallocate(p1);
m.deallocate(p2);
p3=m.allocate(7);
```

该机制分配了两个块 p1 和 p2，然后将它们返回到空闲列表。释放后，所有内存都是空闲的——运行中的程序不持有任何已分配的块。但是，空闲列表由两个较小的块组成，因此最终分配 m.allocate(7) 失败，尽管有大量空闲内存。

为了缓解此问题，我们将修改 deallocate 方法，使其合并相邻的空闲块。新的 deallocate 方法不仅仅是将空闲块放在空闲列表的头部。相反，它按地址递增顺序维护空闲列表。它为新释放的块在列表中找到正确的插入点，将其插入列表，并在它们相邻时与前一个空闲块和后一个空闲块合并。以下是此新 deallocate 方法的实现：

```java
/**
 * Deallocate an allocated block. This works only if
 * the block address is one that was returned by
 * allocate and has not yet been deallocated.
 * @param address int address of the block
 */
public void deallocate(int address) {
    int addr = address - 1; // real start of the block

    // Find the insertion point in the sorted free list
    // for this block.

    int p = freeStart;
    int lag = NULL;
    while (p != NULL && p < addr) {
        lag = p;
        p = memory[p + 1];
    }

    // Now p is the index of the block to come after
    // ours in the free list, or NULL, and lag is the
    // index of the block to come before ours in the
    // free list, or NULL.

    // If the one to come after ours is adjacent to it,
    // merge it into ours and restore the property
    // described above.

    if (addr + memory[addr] == p) {
        memory[addr] += memory[p]; // add its size to ours
        p = memory[p + 1]; //
    }

    if (lag == NULL) { // ours will be first free
        freeStart = addr;
        memory[addr + 1] = p;
    } else if (lag + memory[lag] == addr) { // block before is
        memory[lag] += memory[addr]; // adjacent to ours
        memory[lag + 1] = p; // merge ours into it
    } else { // neither, just a simple insertion
        memory[lag + 1] = addr;
        memory[addr + 1] = p;
    }
}
```

使用这种更复杂的释放方法，堆管理器现在会合并相邻的空闲块。当然，它无法合并*不相邻*的空闲块——这是一个将在本章后面讨论的碎片化问题。

### 快速列表和延迟合并

堆管理器看到的 allocate 和 deallocate 调用序列当然取决于运行中的程序。不同的程序对内存有不同的需求。然而，有一个观察结果适用于许多程序、语言和语言系统：小块的分配和释放频率远高于大块。提高堆管理器性能的常见方法是让它为常用（小）块大小维护单独的空闲列表。在这些*快速列表*上，所有块的大小都相同。例如，以下是如何为之前的 HeapManager 添加块大小 2 到 9 的快速列表。首先，添加一个私有数组 `quickGet` 来保存各个快速列表的地址。该数组按块大小 2 到 9 索引。元素 0 和 1 未使用，因为不存在这些大小的块。用 NULL 地址初始化数组，表明所有快速列表最初都是空的：

```java
public class QuickHeapManager {
    static private final int NULL = -1; // our null link
    static private final int QLISTSIZE = 10; // quickGet size
    public int[] memory; // the memory we manage
    private int freeStart; // head of general free list
    private int[] quickGet; // heads of quick lists
}

/**
 * QuickHeapManager constructor.
 * @param initialMemory the int[] of memory to manage
 */
```



```
public QuickHeapManager(int[] initialMemory) {
    memory = initialMemory;
    memory[0] = memory.length; // one big free block
    memory[1] = NULL; // free list ends with it
    freeStart = 0; // free list starts with it
    quickGet = new int[QLSIZE]; // quick list heads
    int i = 0; // all quick lists are initially empty
    while (i < QLSIZE) quickGet[i++] = NULL;
}
```

需要修改 deallocate，使其在块大小适合该列表时，能够直接将块释放到相应的快速列表中。

```
public void deallocate(int address) {
    int addr = address - 1; // real start of the block.
    int size = memory[addr]; // size of the block

    // If possible, add to quick list.

    if (size < QLSIZE) {
        memory[addr + 1] = quickGet[size];
        quickGet[size] = addr;
        return;
    }

    // Not quick, continue normal deallocation...
    ...
}
```

需要将对快速列表的检查添加为 allocate 的新第一步。

```
public int allocate(int requestSize) {
    int size = requestSize + 1; // size including header

    // If possible, take from quick list.

    if (size < QLSIZE) { // if quick list exists
        int p = quickGet[size];
        if (p != NULL) { // if there is one, use it
            quickGet[size] = memory[p + 1];
            return p + 1;
        }
    }

    // No quick list, continue normal allocation...
    ...
}
```

如你所见，allocate 现在会先检查快速列表。如果存在请求大小的列表，并且该列表上有空闲块，则返回它。如果这确实是一种常见情况——如果小块确实被频繁分配和释放——那么性能将得到显著提升，因为新代码大大加快了这种常见情况，而仅略微减慢了不常见的代码。

请注意，释放快速列表块时不会进行合并。（由于它们不在主空闲列表中，因此当相邻块被释放时，它们也不会被合并。）这又带回了旧问题。堆可能无法满足分配请求，原因不是空闲内存不足，而是空闲内存被切割成了小块，这些小块闲置在快速列表上未被使用。缓解此问题的一种方法是：在分配失败时，让 allocate 采取额外步骤：从快速列表中移除块，将其释放到常规空闲列表并像往常一样进行合并，然后再次尝试分配。此处不再展示其余代码，但这是一个有趣的练习——第2题，位于章末。

### 碎片化

如前所述，堆管理器无法合并非相邻的空闲块。考虑在具有10字内存数组的 MemoryManager m 上执行以下操作序列：

```
p1=m.allocate(4);
p2=m.allocate(1);
m.deallocate(p1);
p3=m.allocate(5);
```

对 m.allocate(5) 的最后一次调用失败，因为在前三次操作之后，堆的状态如下：

![](img/59c71329d91531d37012d04b9ebf1704_275_0.png)

尽管有大量空闲内存，但它是碎片化的。两个空闲块不相邻，因此无法合并为单个空闲块。插图显示块 p1 已被释放到常规空闲列表，而非快速列表。但这在这里没有区别。无论哪种情况，最终分配请求都会失败，尽管堆有足够的空闲空间。

理想情况下，只要当前未分配的空间至少有给定大小，运行中的程序就应该能够分配该大小的块。如果堆是碎片化的，则情况并非如此。碎片化是堆管理器以及许多其他类型存储管理器的经典问题。磁盘上的内存空间分配，或仓库中的地面空间分配，都会遇到同样的问题。4

### 其他堆机制

迄今讨论的机制是为语言系统实现的令人惊叹的各种堆管理机制中最简单的一部分。但即使是这些简单的机制，也说明了堆管理中的三个主要问题：放置、分割和合并。

堆管理器必须为每个分配的块决定放置位置。当看到分配块的请求时，分配器通常有许多内存位置可供选择。从先进先出空闲列表进行首次适配分配的简单机制只是做出该选择的许多方式之一。请再次考虑在具有10字内存数组的 MemoryManager m 上执行的操作序列，该序列在前一个示例中导致了碎片化：

```
p1=m.allocate(4);
p2=m.allocate(1);
m.deallocate(p1);
p3=m.allocate(5);
```

该机制将 p1 放在地址 0，将 p2 放在地址 5。如果 p1 被放在地址 2 而 p2 被放在地址 0，就不会发生碎片化。当然，堆管理器没有提前知道分配和释放序列的奢侈。堆管理器必须在不知道即将到来的其他操作的情况下，为每个分配的块选择一个位置。一些放置机制使用空闲块列表，就像首次适配

HeapManager 所做的那样。其他机制使用更复杂的数据结构，例如平衡二叉树。

堆管理器通常实现某种块分割。如果它决定在大小大于请求大小的空闲内存区域内分配一个块，则有更多选择要做。一种可能性是分配确切的请求量，将其余部分留作空闲块。（这就是 HeapManager 所做的。）这看起来合理，但堆管理器通常可以通过少做一点分割来获得更好的性能。如果请求量与空闲块的大小几乎相同，那么直接使用整个块可能更合理。更一般地说，堆管理器在这两个极端之间有一系列可能性。它可以选择在分配的块中包含部分但不是全部额外空闲空间。

堆管理器还通常实现某种块合并。当相邻块空闲时，堆管理器可能决定将它们合并为单个空闲块。另一方面，堆管理器通常可以通过少做一点合并来获得更好的性能。你在快速列表块的延迟合并中看到了这一点。当释放一个小块时，它可能是一种很快会再次需要的热门大小。在这种情况下，将其合并到相邻空闲块中将是浪费时间。

除了关于放置、分割和合并的基本决策之外，堆管理机制还有许多其他可能的改进。在所有这些可能的机制中，有些比其他机制效果更好，但没有明显的赢家。没有任何机制可以完美。每个程序的每次运行都会生成其自己的分配和释放序列。对于任何堆机制，总会有一些序列会导致性能差和严重碎片化。6 诀窍是找到在实践中效果良好的机制——即在实际程序生成的分配和释放序列上表现良好的机制。这是语言系统研究的一个活跃领域。

4. 有些作者使用碎片化一词来指代上述确切情况：由分配的块分隔开的空闲区域，因此剩余内存无法作为单个块分配。其他作者（尤其是 Paul Wilson——参见章末的进一步阅读部分）使用它更广泛地描述任何状态，即堆管理器无法分配内存尽管内存是空闲的。这种更广泛的含义包括堆管理器不合并相邻空闲块的情况，以及堆管理器通过分配比请求更大的块而浪费了一些空闲内存的情况。

5. 实际堆管理器通常将所有分配大小向上舍入到某个倍数，例如16字节的最近倍数。这避免了创建奇数大小的块，并使快速列表获得更多成功。以这种方式做的另一个原因是，如果内存引用按某个基础内存块大小的倍数对齐，内存硬件通常会更高效地处理内存引用。

6. 程序员有时会决定避免为特定应用程序使用语言系统的堆管理器（至少对于显式分配和释放），因为他们发现它性能不佳，或者预料到它会这样做。这可能意味着忍受静态分配的局限性，也可能意味着实施临时动态分配方案。在某些情况下，这可能是一个合理且实际的决定。在其他情况下，这受程序员对低级解决方案的自然偏好影响（作者也持有此偏好），主要是为了好玩而进行。





### 14.5 当前堆链接

对上一节的堆管理器而言，运行中的程序只不过是分配和释放请求的来源。本节将展示一些可供对运行中程序如何使用分配给它的堆地址有更多了解的堆管理器使用的技巧。特别是，它将探讨利用运行中程序当前堆链接的堆管理器：

当前堆链接是一个内存位置，其中存储了一个值，运行中的程序会将其用作堆地址。

关于当前堆链接的信息对堆管理器来说可能非常有价值，可实现堆压缩和垃圾回收等技巧。你将在稍后了解更多关于此类技巧的内容。首先，考虑追踪当前堆链接的基本问题。

### 追踪当前堆链接

为了说明堆管理器为追踪当前堆链接需要做什么，请考虑以下代码开头的 Java main 方法：

```
IntList a = new IntList(null);
int b = 2;
int c = 1;
a = a.cons(b);
a = a.cons(c);
```

回顾第 13 章，IntList 对象表示一个整数列表。它包含对链表头部的引用，链表由 ConsCell 对象组成，列表中的每个整数对应一个。Java 语言系统可以将激活记录放在栈中，但必须将对象放在堆中。因此，在执行完这五条语句后，内存看起来像这样：

![](img/59c71329d91531d37012d04b9ebf1704_278_0.png)

（如你所见，插图未显示已分配块的绝对地址。本节不会展示 Java 实现，因此将比上一节更抽象地说明事物。）

假设在这五条语句之后，堆管理器决定需要追踪当前堆链接。它的第一步是查看程序可能使用的所有变量。这些是 a、b 和 c——main 的激活记录中的所有变量。这使其得到 {a,b,c} 作为潜在的当前堆链接集合。（当然，[a,b,c] 实际上是指 main 激活记录中这些变量的内存位置集合。）

堆管理器的下一步可能是基于 b 和 c 的类型为 int 而将其排除。Java 的类型系统足够严格，可以保证没有静态类型为 int 的变量会被用作堆地址，即使其值恰好是一个合法的堆地址。这留下了集合 {a}，称为根集。

堆管理器不能仅在根集上停止。还有其他内存位置，其内容运行中的程序可能会用作堆地址。例如，运行中的程序可能会调用方法 a.length()，这将遍历 ConsCell 对象的链表以计算其长度。该计算不仅会使用 a，还会使用从 a 可达的每个 ConsCell 链接。一般来说，堆管理器需要找到的不仅是根集，还有从根集可达的每个内存位置。它的下一步是将 a 所引用对象的每个字段添加到根集中。这产生了集合 {a, a.start}。然后它将 a.start 所引用对象的每个字段添加到根集中，得到集合 {a, a.start, a.start.head, a.start.tail}。与之前一样，它可能基于 a.start.head 的类型为 int 而将其排除。然后它考虑 a.start.tail 所引用对象的每个字段。这些字段都不需要添加到集合中。a.start.tail.head 的类型为 int，a.start.tail.tail 的值为 null，因此两者都不能用作堆地址。堆管理器的最终内存位置集合是 {a, a.start, a.start.tail}。

这个结果正确吗？这是程序前五条语句后的当前堆链接的精确集合吗？可能是，但无法判断。请记住，当前堆链接是程序实际会用作堆地址的那些链接。我们甚至没有展示 main 方法的其余代码，谁知道它是否会使用 a.start 或 a.start.tail 呢？一般来说，堆管理器无法知道运行中的程序将来会采取什么行动。示例找到了所有可达的堆链接。运行中的程序只能使用它能到达的内存位置；因此，这个集合肯定包含所有当前堆链接。这是所能期望的最好结果。

示例说明了堆管理器追踪当前堆链接所遵循的一般过程：

- 1. 从根集开始，即运行中程序的所有变量的内存位置集合，包括所有静态分配的变量以及所有尚未返回的激活的激活记录中的变量。排除所有值显然不能用作堆地址的变量。
- 2. 对于集合中的每个内存位置，查看它指向的已分配块，并添加该块中的所有内存位置，但排除那些值显然不能用作堆地址的位置，与之前一样。重复此过程，直到不再发现新的内存位置。

此过程的细节因每个语言系统而异。有些细节与语言本身有关。

考虑语言如何影响关于哪些值“显然”不能用作堆地址的决定，这尤其有趣。在某些语言中，如 Java，如果变量具有错误的静态类型，可以将其省略。是否实际这样做是另一回事。实现可能无法在运行时恢复静态类型，或者实现者可能判断排除此类变量所带来的改进不值得承担所有运行时类型检查的成本。在其他语言中，如 C，变量的静态类型可能不以同样的方式有用。C 程序可以将整数变量用作内存地址（通过执行某些类型转换），因此变量 i 可能是当前堆链接，尽管其类型为 int。

通常，如果变量的值不是已分配堆块的地址，可以将其省略。（取决于语言，可能需要也可能不需要考虑其值为已分配堆块中间地址的变量。）变量的值可能具有动态类型信息——某些计算机架构甚至在硬件级别将值标记为类型信息——这可能有助于从集合中排除某些变量。

如你所见，追踪当前堆链接不是一项精确操作。它容易出现几种错误。这些错误可以分为三类：

- 排除错误：实际上是当前堆链接的内存位置被意外从集合中排除。
- 未使用的包含错误：内存位置被包含在集合中，但程序从未实际使用存储在那里的值。
- 已使用的包含错误：内存位置被包含在集合中，但程序将存储在那里的值用作非堆地址的东西；例如，作为整数。

对于堆管理器使用当前堆链接的用途（你将在下面看到），避免排除错误至关重要。某种程度上，每个可能是当前堆链接的内存位置都必须包含在内。这使得未使用的包含错误不可避免，正如你在之前的 Java 示例中看到的那样。当我们发现某个东西*可能*被用作堆链接时，我们必须包含它，即使程序可能根本不会实际使用它？

这就留下了已使用的包含错误，即可能被用作堆链接但实际上最终被用作其他东西的内存位置。此类错误可能是可避免的，但这取决于语言和语言系统。考虑这样的 C 联合体：

```
union {
    char *p;
    char tag[4];
} x;
```

这个 x 包含字符的地址或四个字符的数组。x 的静态类型显然对确定它是否可能是当前堆链接没有帮助。存储在 x 中的值也可能没有帮助。它可能既有作为已分配块地址的合法解释，又有作为字符串的合法解释。x 必须作为可能的当前堆链接包含在内，以避免排除错误。但这可能是一个已使用的包含错误，因为程序可能实际上将 x 用作字符数组。

### 堆压缩

没有当前堆链接，堆管理器在块被分配后就无法移动它们。这就是堆分配器的放置问题如此重要的部分之一。一旦确定了已分配块的放置位置，它就固定下来，直到运行中的程序释放它。然而，使用当前堆链接，堆管理器可以在不干扰运行中程序的情况下移动已分配的块。它只需将块复制到新位置，然后更新所有指向旧块的当前堆链接，使其指向新位置。

一些堆管理器使用此功能执行堆压缩。它们将所有已分配的块一起移动到堆的一端，将所有空闲空间留在另一端的单个空闲块中。这消除了堆中的所有碎片。堆压缩成本高昂，因此通常仅作为最后手段的操作执行。





诉诸。例如，堆管理器可能会在某些分配即将失败时尝试压缩，然后再次尝试该分配。

仅当当前堆链接集不存在排除错误且不存在已用包含错误时，移动已分配块才是安全的。任何排除错误都可能导致运行中的程序在已分配块被移动后，仍使用指向该块旧位置的链接；堆管理器未找到该链接，因此未对其进行更新。任何已用包含错误都可能导致运行中程序使用的某个值受损。堆管理器将该值更新为某个内存分配。

某些语言需要垃圾回收。所有 Java 语言系统都必须实现垃圾回收，因为 Java 具有一个显式构造（new）用于在堆上分配对象，但没有用于释放它们的构造。同样，所有 ML 语言系统都必须实现垃圾回收，因为 ML 程序可以执行隐式堆分配，而相应的释放无法在代码中静态放置。其他语言（如 Ada）强烈鼓励使用垃圾回收，但可以在没有它的情况下实现。某些语言（如 C 和 C++）使垃圾回收变得困难，并且很少将其实现。然而，即使对于这些语言，也可以使用它。有一些库可以与 C 和 C++ 程序链接，用垃圾回收堆管理器替换标准堆管理器。

垃圾回收是一个相当古老的想法，但近年来其受欢迎程度有所提高。它是语言系统研究的一个活跃领域。与基本堆管理一样，不同垃圾回收技术中没有明确的赢家。很难将它们彼此比较，或与使用显式释放的堆管理器进行比较。它们的性能取决于语言、语言系统、操作系统、架构以及



运行中的程序。粗略地说，为垃圾回收语言系统编写并在其上运行的应用程序，通常与为使用显式释放的语言系统编写并在其上运行的类似应用程序运行速度差不多，或者也许稍慢一些。喜欢垃圾回收的程序员认为，它节省的程序员时间（通过避免指针错误并使释放变得不必要）值得它花费的处理器时间。

### 14.6 结论

本章展示了运行时内存管理的一些技术。高效可靠的内存管理是任何语言系统中重要的隐形参与者。

本章假设内存管理使用固定大小的内存块，并将这些内存块视为简单的数组。实际情况远比这微妙得多。真正的内存管理器通常可以向操作系统申请许多用于堆和栈的独立内存块，并可以根据需要要求增加这些段的大小。虚拟内存架构使得这些段可以远远超过机器主内存的大小，因此真正的内存管理器很少需要担心内存耗尽。相反，它们需要担心的是，当系统开始将堆和栈的部分交换到磁盘并再交换回来时，运行速度会越来越慢。内存管理系统可以并且应该与其运行的内存架构的许多技巧配合：多级缓存效应、分页效应、虚拟地址转换效应，以及所有其他效应。

即使不了解这些细节，你也可以看出内存管理是一个极其微妙的问题。起初它看起来如此简单——只需 `allocate` 和 `deallocate`；这有什么难的呢？但它是困扰语言系统程序员多年的问题。它是编程语言的一个方面，难以进行抽象分析，更多时候是通过实验和（说实话）凭经验工程来表征的。

## 练习

### 练习 1

本章中的 `HeapManager` 实现了首次适配机制。它使用空闲列表中第一个大小至少等于请求大小的块。另一种相当简单的机制称为 *最佳适配*。如你所料，其思想是在空闲列表中搜索一个足够大且尽可能接近请求大小的块。如果空闲列表上有精确匹配，最佳适配机制可以提前停止搜索。否则，它必须搜索到空闲列表的末尾。这有好处，即不会不必要地拆分大块。例如，如果列表中某处有精确匹配，最佳适配机制会找到一个，因此它根本不需要拆分块。

实现一个带有最佳适配机制的 HeapManager 版本。先从 HeapManager 类的重命名副本开始，然后修改 allocate 方法以实现最佳适配搜索。（HeapManager 的代码可在本书的网站上找到。它包含合并版本的 deallocate，即你应该使用的那个。）

测试并验证可用后，找到一个简单的操作序列，使你的最佳适配管理器成功而首次适配管理器失败。提示：有一个序列以如下方式开始：

```
mm = new HeapManager(new int[7]);
int a = mm.allocate(2);
int b = mm.allocate(1);
int c = mm.allocate(1);
mm.deallocate(a);
mm.deallocate(c);
```

通过仅再添加两次 mm.allocate 调用来扩展此序列，你可以得到一个对最佳适配成功而对首次适配失败的情况。

虽然最佳适配通常比首次适配是更好的放置策略，但也有它更差的例子。找到一个简单的操作序列，使首次适配管理器成功而你的最佳适配管理器失败。提示：有一个序列以如下方式开始：

```
mm = new HeapManager(new int[11]);
a = mm.allocate(4);
b = mm.allocate(1);
c = mm.allocate(3);
mm.deallocate(a);
mm.deallocate(c);
```

通过仅再添加三次 mm.allocate 调用来扩展此序列，你可以得到一个对首次适配成功而对最佳适配失败的情况。

### 练习 2

完成 QuickHeapManager，即本章介绍的使用快速列表实现堆分配的类。先从 HeapManager 类的重命名副本开始，然后按建议修改声明以及 allocate 和 deallocate 方法。（HeapManager 的代码可在本书的网站上找到。它包含合并版本的 deallocate，即你应该使用的那个。）确保你的 allocate 实现快速列表块的延迟合并。如果找不到足够大的空闲块，它应该从快速列表中移除所有内容，释放到常规空闲列表并像往常一样合并，然后再次尝试分配。只有当第二次尝试失败时，分配才应失败。你的类应该能通过以下测试序列：

```
QuickHeapManager m = new QuickHeapManager(new int[20]);
int p1 = m.allocate(4);
int p2 = m.allocate(4);
int p3 = m.allocate(4);
int p4 = m.allocate(4);
m.deallocate(p1);
m.deallocate(p2);
m.deallocate(p3);
m.deallocate(p4);
int p5 = m.allocate(5);
```

此测试分配然后释放所有内存到快速列表。在进行最终分配时，所有内存都在快速列表上（大小不合适），但由于（延迟）合并，它仍然应该成功。

### 练习 3

旧式语言系统通常将一个堆和一个栈一起管理在同一个大内存块中。嵌入式系统有时仍以这种方式实现。堆位于块的低端，栈位于高端。内存管理器防止它们相互冲突，但不使用固定分区。程序可以根据需要使用大量栈空间和少量堆，或大量堆空间和少量栈。

实现一个 MemoryManager 类，结合本章中 StackManager 和 HeapManager 类的特性。（StackManager 和 HeapManager 的代码可在本书的网站上找到。）像它们一样，它应该有一个构造函数，以要管理的内存数组作为参数：

```
public MemoryManager(int[] initialMemory) ...
```

像 StackManager 一样，它应该有用于压入和弹出栈块的方法：

```
public int push(int requestSize) ...
public void pop() ...
```

像 HeapManager 一样，它应该有用于分配和释放堆块的方法：

```
public int allocate(int requestSize) ...
public void deallocate(int address) ...
```

你的实现应该从空栈和空堆开始。堆应仅在满足分配请求时必要时才向上增长。确保干净利落地处理两种内存耗尽的情况。不要让栈撞上堆，也不要让堆撞上栈。（当 push 方法发现即将撞上堆时，它可以检查堆中的最后一个块是否空闲，如果是，则将其从堆中移除并使用该空间作为栈。但你不必实现这个改进。你的堆需要能够向栈方向增长，但永远不需要收缩。）

## 进一步阅读

这是关于基本堆分配技术的关键性综述，不包括压缩和垃圾回收。作为对众多不同技术的综述，以及作为内存管理领域研究方法的批判，它很有趣。

- Wilson, Paul R., Mark S. Johnstone, Michael Neely, and David Boles. “动态存储分配：一项调查与关键性综述。” 1995 年内存管理国际研讨会论文集. 纽约：斯普林格-维尔格出版社，1995.

Paul Wilson 也是一篇关于垃圾回收的优秀综述论文的作者：

- Wilson, Paul R. “单处理器垃圾回收技术。” 1992 年内存管理国际研讨会论文集. 纽约市，纽约：斯普林格-维尔格出版社，1992.

![](img/59c71329d91531d37012d04b9ebf1704_290_0.png)

## 第 15 章
再看 Java

### 15.1 简介

你已经看到，在 Java 中，你可以使用一个名称（例如类名）作为变量的类型，声明如下：

```
Person x;
```

这是否声明 x 是 Person 类对象的引用？嗯，不完全是。x 可以引用某个其他类的对象，只要该类以某种方式与 Person 相关。Java 具有多态性——一种子集多态性，在第 8 章中有所涉及。本章介绍了实现这种多态性的 Java 部分：接口和子类。

### 15.2 实现接口

Java 中的接口是一组方法原型，即省略方法体的方法声明。下面是一个名为 Drawable 的接口示例：



```java
public interface Drawable {
 void show(int xPos, int yPos);
 void hide();
 }
```

如你所见，Drawable 接口包含两个方法原型：show 和 hide。原型包括返回类型、方法名和参数列表，但没有方法体。由于没有方法体，参数名无关紧要。但和往常一样，如果可能，你应该选择有意义的名称。如果你愿意，可以为方法包含访问说明符 public，但无论你是否这样声明，Java 都会将它们视为 public。

有一种方法可以声明类实现给定接口。要实现 Drawable 接口，类必须首先通过使用 implements 子句声明它确实如此，然后必须实际提供与接口中的原型匹配的名为 show 和 hide 的公共方法。下面是一个示例：

```java
public class Icon implements Drawable {
 public void show(int x, int y) {
 ...method body ...
 }
 public void hide() {
 ...method body ...
 }
 ... more methods and fields ...
 }
```

当类使用 implements 子句时，如上面的 implements Drawable，它承诺提供该接口中所有方法的公共实现。参数名不必与接口声明中使用的名称匹配，但方法名和类型必须匹配。一个类可以实现多个接口。接口名称用逗号分隔，如下所示：

```java
public class Square implements Drawable, Scalable {
 ...
 }
```

在这种情况下，类必须为它实现的所有接口所要求的所有方法提供定义。

接口可以由许多不同的类实现，在大型应用程序中通常也是如此。Drawable 接口可能由任何用于屏幕上绘制的事物的类支持，也许像下面这些：

```java
public class Window implements Drawable ...
public class MousePointer implements Drawable ...
public class Oval implements Drawable ...
```

使用接口的好处是，你可以在变量声明中使用接口名称作为类型。例如：

```java
Drawable d;
d = new Icon("il.gif");
d.show(0, 0);
d = new Oval(20,30);
d.show(0, 0);
```

在这里，变量 d 以多态方式使用。它首先保存对 Icon 类对象的引用，然后保存对 Oval 类对象的引用。Java 允许这样做，因为两个类都实现了 Drawable 接口。下面是另一个示例：

```java
static void flashoff(Drawable d, int k) {
int i = 0;
while (i < k) {
d.show(0,0);
d.hide();
i++;
}
}
```

在这里，Java 在编译时无法知道 d 引用的是哪个类的对象。它只知道它是某个实现 Drawable 接口的类。这是 Java 中多态的一个重要来源。flashoff 是一个多态方法，因为它可以接受多种不同类型的参数。形式参数 d 可以是任何实现 Drawable 接口的类的对象的引用：Icon、Window、MousePointer 等等。Java 可以将其作为参数接收并调用其 show 方法，而无需确切知道它是哪个类的对象。这里的一个重要点是，对象必须属于一个实际使用 implements 子句承诺实现 Drawable 接口的类。仅仅拥有适当的 show 和 hide 方法是不够的。

让我们看一个更完整的示例。Worklist 将被定义为一组 String 对象，可以向其中添加、从中删除，并测试是否为空。下面是一个合适的接口定义：

```java
/**
 * An interface for collections of Strings.
 */
public interface Worklist {
    /**
     * Add one String to the worklist.
     * @param item the String to add
     */
    void add(String item);

    /**
     * Test whether there are more elements in the
     * worklist; that is, test whether more elements
     * have been added than have been removed.
     * @return true if there are more elements
     */
    boolean hasMore();

    /**
     * Remove one String from the worklist and return
     * it. There must be at least one element in the
     * worklist.
     * @return the String item removed
     */
    String remove();
}
```

在接口中，注释尤其重要，因为没有代码可以帮助读者弄清楚每个方法的作用。你应该将注释视为合同的一部分；与方法原型一起，注释指定了实现该接口的每个类应该做什么。请注意，Worklist 接口上的注释没有说明添加和删除元素的顺序。因此，在实现 Worklist 时，你可以将其作为堆栈、队列、优先队列或其他数据结构。当然，注释也没有说明实现细节，因此在实现 Worklist 时，你可以使用数组、链表或其他技术。

在本示例中，我们将使用链表将 Worklist 接口实现为堆栈。需要一个类来表示列表中的节点：

```java
/**
 * A Node is an object that holds a String and
 * a link to the next Node. It can be used to
 * build linked lists of Strings.
 */
public class Node {
private String data; // Each node has a String...
private Node link; // ...and a link to the next Node

/**
* Node constructor.
* @param theData the String to store in this Node
* @param theLink a link to the next Node
*/
public Node(String theData, Node theLink) {
data = theData;
link = theLink;
}

/**
* Accessor for the String data stored in this Node.
* @return our String item
*/
public String getData() {
return data;
}

/**
* Accessor for the link to the next Node.
* @return the next Node
*/
public Node getLink() {
return link;
}
}
```

使用此类的对象作为链表中的节点，这个 Stack 类实现了 Worklist 接口：

```java
/**
* A Stack is an object that holds a collection of Strings.
*/
public class Stack implements Worklist {
private Node top = null; // The top Node in the stack
/**
* Push a String on top of this stack.
* @param data the String to add
*/
public void add(String data) {
top = new Node(data, top);
}
/**
 * Test whether this stack has more elements.
 * @return true if this stack is not empty
 */
public boolean hasMore() {
return (top != null);
}
/**
 * Pop the top String from this stack and return it.
 * This should be called only if the stack is not empty.
 * @return the popped String
 */
public String remove() {
Node n = top;
top = n.getLink();
return n.getData();
}
}
```

- 这不应与 java.util.Stack 混淆，后者是 Java API 中的一个预定义类。两者都是堆栈顺序的数据集合，但 java.util.Stack 要复杂得多。

现在，Stack 类的对象可以在需要 Worklist 类型对象的任何地方使用。例如：

```java
Worklist w;
w = new Stack();
w.add("The plow.");
w.add("forgives ");
w.add("The cut worm ");
System.out.print(w.remove());
System.out.print(w.remove());
System.out.println(w.remove());
```

Worklist 接口不对添加的项目的删除顺序做出任何保证。但是，由于此 Worklist 是作为堆栈实现的，这段代码将打印 "The cut worm forgives the plow."。Worklist 接口的其他实现也是可能的，如果你做练习 1，你会看到。

### 15.3 扩展类

Java 中还有另一个更复杂的多态来源。假设你想要实现 Stack 的一个花哨版本，它允许你在不弹出栈顶元素的情况下查看栈顶元素。由于这是对 Stack 对象已提供功能的干净补充，如果不得不重写整个类，那将很遗憾。幸运的是，你不必这样做。下面是 PeekableStack 的一个实现：

```java
/**
 * A PeekableStack is an object that does everything a
 * Stack can do and can also peek at the top element
 * of the stack without popping it off.
 */
public class PeekableStack extends Stack {

/**
 * Examine the top element on the stack, without
 * popping it off.  This should be called only if the
 * stack is not empty.
 * @return the top String from the stack
 */
public String peek() {
    String s = remove();
    add(s);
    return s;
}
}
```

类定义中的 extends Stack 短语在新类 PeekableStack 和旧类 Stack 之间建立了一种特殊关系。新类 PeekableStack 将继承 Stack 的所有字段和方法，因此不必重新定义它们。如你所见，我们只定义了添加的方法，即 peek 方法。PeekableStack 类继承了 add、hasMore 和 remove 方法的定义，还继承了 top 字段。接口中并未发生这种情况。接口不包含方法体。当类声明实现接口时，它所获得的只是为所有必需方法提供定义的义务。然而，当类声明扩展另一个类时，它会继承该类的所有字段和方法定义。请看这个示例：

```java
PeekableStack s = new PeekableStack();
s.add("drive");
s.add("cart");
s.remove();
System.out.println(s.peek());
```

如你所见，尽管我们没有编写 add、hasMore 和 remove 的显式定义，但这些方法存在于 PeekableStack 类的对象中。它是通过继承获得的。

继承是几乎所有基于类的面向对象语言的重要组成部分。Java、C++、Smalltalk、Eiffel 等都有类似的构造。The



术语往往有所不同，不过。有些人将 `Stack` 称为 `superclass`，将 `PeekableStack` 称为它的 `subclass`。对于 Java 程序，大多数人将 `Stack` 称为基类，将 `PeekableStack` 称为 `derived` class。本章使用这些术语。

除了继承，你还可以获得多态性，这与接口类似。类型为 `Stack` 的引用实际上可以指向类 `PeekableStack` 的对象。为什么不呢，因为按构造，`PeekableStack` 能做 `Stack` 能做的任何事？我们可以写如下代码：

```
Stack s1 = new PeekableStack();
PeekableStack s2 = new PeekableStack();
s1.add("drive");
s2.add("cart");
System.out.println(s2.peek());
```

s1 和 s2 都引用类 `PeekableStack` 的对象，尽管 s1 的类型是 `Stack`。顺便说一句，因为 s1 的类型不包含 peek 方法，Java 不允许方法调用 s1.peek()，尽管 s1 在运行时所引用的对象实际上确实提供了该方法。决定 Java 允许哪些操作的是变量的声明类型，而不是运行时的实际类。

peek 方法的实现效率低下。它通过弹出栈顶元素，然后立即将其压回栈来工作。这样做是有原因的。在原始 `Stack` 定义中，栈上顶部 `Node` 的引用存储在名为 `top` 的私有字段中。由于该字段是 `private`，没有其他类可以访问它——甚至连 `PeekableStack` 也不能。因此，无法直接查看该顶部元素。如果这种低效率在应用程序中是一个严重问题，我们可以通过将其可见性声明从 `private` 更改为 `protected` 来公开 `top` 字段。`protected` 定义在类内部以及扩展该类的任何类中可见（以及同一包中的其他类中可见——但我们不会研究 Java 包）。我们可以将类 `Stack` 中 `top` 的定义更改为：

```
protected Node top = null;
```

然后我们可以将类 `PeekableStack` 中 `peek` 的定义更改为：

```
public String peek() {
   return top.getData();
}
```

这说明了面向对象语言程序设计师面临的一种重要且常见的挑战。继承是一种非常有用的机制，但你需要提前为它做计划。你必须预见到像 Stack 这样的类可能需要以何种方式扩展，并为它们进行设计（在适当的地方使用 protected 访问等）。继承是重用现有代码的好方法，但如果你在能够按想要的方式扩展基类之前需要对其进行大量更改，那么好处就丧失了。

通过扩展另一个类而形成的类本身也可以被扩展。例如，PeekableStack 可以再扩展一个方法，这次是用于查看栈顶下方一个元素的方法。

```
public class DoublePeekableStack extends PeekableStack {
/**
 * Examine the next-to-top element on the stack,
 * without changing the stack. This should be called
 * only if the stack contains at least two elements.
 * @return the next-to-top String from the stack
 */
public String doublepeek() {
    String s = remove();
    String r = remove();
    add(r);
    add(s);
    return r;
}
}
```

我们现在有一个继承链；DoublePeekableStack 继承自 PeekableStack，而 PeekableStack 又继承自 Stack。事实上，除了一个类之外，每个类都继承自某个其他类，因为如果你不包含 extends 子句，Java 会隐式提供一个——extends Object。类 Object 是 Java 中预定义的终极基类。所有其他类通过一步或多步的链条继承自 Object。从类 Object，所有类继承许多有用的方法。例如，所有类都继承一个 toString() 方法，该方法以 String 形式返回对象的表示。（回顾一下，Java 在连接之前将任何 x 强制转换为 String 类型，例如在表达式 "It is " + x 中。如果 x 是引用，Java 使用该对象的 toString 方法来完成这种强制转换。所有对象都有这样的方法，因为所有类都从 Object 继承一个。）

有时你想要继承基类的一些方法，但更改其他方法。在 Java 中，这可以通过覆盖继承的定义来实现。没有特殊的机制。类中方法的定义将覆盖任何具有相同名称和类型的继承定义。（请记住，Java 允许方法重载，因此你可以有多个名称相同但类型不同的方法。只有当名称和类型都相同时，新方法才会覆盖继承的方法。）

每次使用 extends 子句时，你都在继承链中添加一个链接。这里“链”一词不一定准确，因为继承更普遍地形成一棵树。例如，假设你正在编写一个带有图形用户界面的程序，并且有名为 Icon 和 Label 的类：

```
public class Icon {
  private int x,y;
  private int width,height;
  private Gif image;
  public void move(int newX, int newY) {
    x = newX;
    y = newY;
  }
  public Gif getImage() {
    return image;
  }
}
```

```
public class Label {
  private int x,y;
  private int width,height;
  private String text;
  public void move(int newX, int newY) {
    x = newX;
    y = newY;
  }
  public String getText() {
    return text;
  }
}
```

如你所见，Icon 和 Label 有很多共同点。它们具有相同的实例变量 x、y、width 和 height，并且具有相同的 move 方法。然而，两者都不是另一个的扩展。Icon 有一个图像，而 Label 有一个文本字符串。因此，你不能简单地写 public class Icon extends Label 或 public class Label extends Icon。你需要一个共同的基类，Label 和 Icon 都可以从中继承它们的共享实现。

```
public class Graphic {
  protected int x,y;
  protected int width,height;
  public void move(int newX, int newY) {
    x = newX;
    y = newY;
  }
}
```

```
public class Icon extends Graphic {
private Gif image;
public Gif getImage() {
return image;
}
}
```

```
public class Label extends Graphic {
private String text;
public String getText() {
return text;
}
}
```

生成的继承结构是一棵树：

![](img/59c71329d91531d37012d04b9ebf1704_300_0.png)

无论你最擅长哪种语言，这种继承用法应该已经让你感到熟悉。这是因为所有现代语言都为程序员提供了一种避免反复编写同一段代码的方法。例如，当你发现自己反复编写相同的代码块时，你应该想：“我应该将该代码收集到一个我可以调用的方法中。”以这种方式重用代码而不是复制它几乎总是一件好事。它节省你的时间，减少错误，缩小程序大小，并且（最重要的是）使代码更易于维护。树结构继承在更高层次上产生相同的效果。当你发现自己反复编写相同的方法时，你应该想：“我应该将该方法收集到一个我可以扩展的类中。”当然，如果你能在设计阶段早期就意识到对共享基类的需求，在实际创建大量需要重新组织的冗余代码之前，那将好得多。

面向对象设计的一部分挑战是构建一个类层次结构，帮助你解决面临的任何问题。选择与程序将操作的事物的直观现实世界类别相对应的层次结构是自然的，而且通常非常有用。例如，操作自动取款机的程序可能有一个卡片的基类，它有信用卡、借记卡、ATM 卡等派生类。将你的设计与这样的直观类别连接起来通常是个好主意，但也可能过度。初学者常犯的一个错误是忽略派生类将如何扩展其基类功能的问题。例如，假设你正在编写一个处理几何图形的程序。你可能会直接采用如下类层次结构：



![](img/59c71329d91531d37012d04b9ebf1704_301_0.png)

这说得通，对吧？每个正方形都是四边形，每个四边形都是多边形，每个多边形都是图形，所以这是一个很好的直观分类。然而，在不知道你希望每个对象支持哪些操作之前，无法判断这种分类作为类层次结构的设计是否合理。也许你希望任何 Figure x 都能对自身进行倾斜——把自己拉伸变形。但 Square 从 Figure 继承 skew 方法是不合理的，因为倾斜后的正方形已不再是正方形。这个例子表明，良好的直观分类并不总能转化为彼此干净继承功能的对象类。在 Java 中，派生类支持其基类的所有功能并添加更多功能。请记住第 6 章中的这段思考：“子类型是值的子集，但它可以支持操作的超集。”派生类（作为一种类型）是基类的子集，但它提供了基类功能的超集。²

### 15.4 扩展与实现

类经常同时使用 extends 和 implements。要了解其工作原理，让我们更详细地查看它们的操作。

对于每个 Java 类，Java 语言系统都会跟踪多个属性。这些包括：

- A. 它实现的接口。
- B. 它有义务定义的方法。
- C. 为其定义的方法。
- D. 为其定义的字段。

类中的方法定义仅影响 C；它向类定义的方法集合添加一个方法。同样，类中的字段定义仅影响 D。类中的 implements 子句影响 A 和 B；它将 `implements` 子句中列出的接口添加到类实现的接口集合中，并将这些接口的所有方法添加到类有义务定义的方法集合中。这仍然相当简单。`implements` 子句不影响 C 和 D 部分。

`extends` 子句更复杂。它影响所有四个属性。它将基类的所有方法添加到 C，将基类的所有字段添加到 D——这通常是 _继承_ 的含义，即基类的实现被派生类继承。它还将基类实现的所有接口添加到 A，并将基类有义务定义的所有方法添加到 B。这也是一种继承形式；派生类继承基类的接口和方法义务。

考虑前面的类 `PeekableStack`。它扩展类 `Stack`，而类 `Stack` 实现 `Worklist` 接口。因此，`PeekableStack` 也将 `Worklist` 作为其实现的接口之一，尽管它没有明确说明。它从 `Stack` 继承 `Worklist` 接口。由于这个继承的接口，任何类型为 `Worklist` 的变量都允许引用类 `PeekableStack` 的对象。

因此，类沿着继承树中其整个祖先链继承所有四个属性。通常，它最终会满足所有义务；也就是说，最终集合 C 是最终集合 B 的超集。通常，如果类最终有任何未满足的义务，则是错误的。类可以声明为 `abstract`，在这种情况下，它不需要满足所有义务。像上面的 `Graphic` 示例那样，其唯一功能是作为其他类将扩展的基类的类，通常会以这种方式声明。类还可以声明 `abstract` 方法，这是一种在不使用接口的情况下为类添加方法义务的方式。但篇幅不允许进一步探讨抽象方法和类。

### 15.5 多重继承及如何在没有它的情况下生存

Java 类只扩展单个基类。这并非所有面向对象语言都适用。C++ 允许类扩展多个基类。起初这似乎很简单。一个类就会从所有基类继承所有字段和方法，对吧？但一如既往，存在复杂情况。

想象你正在创建一个 `MultiFunction` 类，作为控制多功能打印机软件的一部分——该打印机可充当打印机、复印机、扫描仪和传真机。由于它应该具有所替代的不同机器的功能，你可能希望为它使用多重继承，如下所示：

![](img/59c71329d91531d37012d04b9ebf1704_303_0.png)

这可以实现有用的代码共享，而单继承无法做到这一点。它也可能使代码更难以理解和维护，因为不同的基类可能并非设计为组合使用。例如，Scanner 和 Fax 可能都有一个名为 transmit 的方法。当你使用 MultiFunction 对象的 transmit 方法时，它是将扫描的文档传输到计算机，还是发送传真？另一种复杂性来自菱形继承的可能性：

![](img/59c71329d91531d37012d04b9ebf1704_303_1.png)

在这里，类 D 通过继承图中的两条不同路径将 A 作为祖先。如果 A 有一个名为 x 的字段，那么 B 继承一个 x，C 也继承一个 x。D 然后是继承两个名为 x 的字段，还是只继承一个？

支持多重继承的语言需要定义如何处理此类情况。这并不十分困难——问题是，多重继承带来的额外能力是否值得额外的语言复杂性。这个问题已经被充分辩论，但并未说服双方的许多支持者。无论如何，Java 属于只允许单继承的阵营。

多重继承有吸引力的一个原因是，它允许一个类拥有几个彼此不相关的类型。在示例中，MultiFunction 类的对象可以在任何期望 Printer、Copier、Scanner 或 Fax 的地方使用。在 Java 中，你可以通过使用多个接口来达到同样的效果。请记住，一个类可以实现它想要的任意数量的接口。多重继承有吸引力的另一个原因是，它允许一个类从多个基类继承。在像 Java 这样的单继承语言中，这不能如此容易地实现。假设你想要多重继承的效果，如下所示：

```
public class MultiFunction extends Printer, Copier, Scanner, Fax {
... }
```

由于 Java 不允许多重继承，你可以让每个 MultiFunction 对象包含对另外四个对象的引用：一个 Printer、一个 Copier、一个 Scanner 和一个 Fax。由于没有继承，你必须为 MultiFunction 编写方法，将方法调用转发给知道如何处理它们的成员对象。例如：

```
public class MultiFunction {
    private Printer myPrinter;
    private Copier myCopier;
    private Scanner myScanner;
    private Fax myFax;

    public void copy() {
        myCopier.copy();
    }
    public void transmitScanned() {
        myScanner.transmit();
    }
    public void sendFax() {
        myFax.transmit();
    }
    ...
}
```

这种技术称为转发。转发方法并不实际实现功能，它们只是将调用和参数转发给另一个对象。

### 15.6 泛型初探

这是提及 Java 高级功能的好地方：泛型。泛型类、接口、方法和构造函数帮助 Java 程序员解决在栈等数据结构的实际实现中经常出现的一种问题。

本章前面 Stack 示例中使用的 Node 类与第 13 章中的 ConsCell 类有很多共同之处。事实上，它们是用于链表元素的几乎相同的类。它们都存储一个项目和指向下一个元素的链接。只有一个关键区别：项目的类型。ConsCell 存储一个 int 类型的项目，而 Node 存储一个 String。你是否觉得面向对象编程语言应该提供一种方便的方法，让一个类同时服务于这两种用途？许多人这么认为。回想一下，我们看到 ML 如何使用类型变量来解决这个问题。在 ML 中，你可以写：



```
datatype 'a node =
    NULL |
    CELL of 'a * 'a node;
```

这将创建一个名为 node 的类型构造函数，可用于创建 int 节点或 string 节点。C++ 和 Ada 也可以做类似的事情。但 Java 的最初版本没有这样的设施——没有类型变量。

当然，一种语言中可能的事情，在另一种语言中并非不可能——只是不方便。在 Java 编程的头十年里，程序员们使用一种技巧来绕过 Java 缺乏类型变量的问题。为了说明这个技巧，让我们看看在 2004 年之前，你可能会如何实现一个适用于任何类型元素的栈。首先，你会为一种更灵活的节点编写一个类。你不会定义带有 String 变量的 Node，而是会定义带有 Object 类型变量的 ObjectNode。（由于 Object 是 Java 中所有类的最终基类，类型为 Object 的引用变量在运行时可以引用任何类的对象。）

```
public class ObjectNode {
    private Object data;
    private ObjectNode link;
    public ObjectNode(Object theData,
        ObjectNode theLink) {
        data = theData;
        link = theLink;
    }
    public Object getData() {
        return data;
    }
    public ObjectNode getLink() {
        return link;
    }
}
```

同样，你会使用 Object 类型而不是 String 类型来定义 ObjectStack（和 ObjectWorklist）。

以这种方式定义的栈可以工作，但使用起来不方便。首先，它不会对栈中的值提供任何编译时类型检查。它会允许将不同引用类型的任意混合值推入同一个栈。这通常不是程序员想要的；他们希望能够说，例如，“这个栈只能保存字符串”，如果程序试图推入不是字符串的东西，则会收到编译时警告。

但缺乏编译时类型检查并非唯一的问题。由于我们的 ObjectStack 不跟踪类型，每次弹出值时都要做一件小事：你必须重建原始类型。下面的代码未能做到这一点，因此会出现编译时错误。你看出错误是什么了吗？

```
ObjectStack sl = new ObjectStack();
sl.add("hello");
String s = sl.remove();
```

错误在于 remove 方法的返回类型是 Object，但它被赋给了类型为 String 的引用。由于并非所有 Object 值都是 String 值，Java 不允许这种赋值。当然，你知道这个特定的 Object 实际上是一个 String，因为它是你刚刚推入栈的值 "hello"。在 Java 中，你可以使用类型转换将 remove 返回的值的类型转换为 String。它看起来像这样：

```
ObjectStack sl = new ObjectStack();
sl.add("hello");
String s = (String) sl.remove();
```

每次调用 remove 时都要写这个，很麻烦。这也是一种低效——Java 实际上会在运行时检查，确保被转换为 String 类型的对象实际上是一个 String。

让 ObjectStack 不方便的另一点是，原始类型必须先存储在对象中，然后才能放入栈。Java 中的 Object 类型（即 ObjectStack 希望用于栈中值的类型）包含所有引用，但不包括 int 和 boolean 等原始类型。因此，要将整数值放入栈，你必须做类似这样的事情：

```
ObjectStack s2 = new ObjectStack();
s2.add(new Integer(1));
int i = ((Integer) s2.remove()).intValue();
```

表达式 new Integer(1) 创建一个保存整数值 1 的 Integer 类对象。Integer 类在 Java 中是预定义的，专门用于此类场景。它所做的只是保存一个 int 值。（这样的类有时被称为包装类。）然后示例将该对象推入栈。要从栈中取出顶部的整数，如示例所示，你必须解包 int 值。首先使用 remove 方法，然后将其返回的引用转换为 Integer 类型，最后通过调用该 Integer 对象的 intValue 方法来询问它持有的 int 值。这同样既是输入的麻烦，也是运行时的低效。

出于所有这些原因，旧式的 ObjectStack 定义是不令人满意的。Java 程序员使用了近十年的这种变通方法，同时争论是否以及如何向 Java 编程语言添加类似类型变量的东西。最后，在 2004 年，该语言被扩展以支持这一新功能。你仍然会看到大量使用类似我们 ObjectStack 示例风格的变通方法的旧代码。但较新的代码使用 Java 泛型——使用类型变量的参数化多态类、接口、方法和构造函数。你可以通过围绕类型参数使用的独特尖括号来识别这种较新的代码。下面是一个使用新技术编写的泛型 Stack 示例。首先，我们定义一个泛型 Worklist 接口：

```
interface Worklist<T> {
    void add(T item);
    boolean hasMore();
    T remove();
}
```

第一行尖括号内的 T 是形式类型参数，即名为 T 的类型变量的定义。接口定义中另外两次出现的 T 是对该类型变量的使用。每次在程序文本中使用此接口时，程序员都会提供一个实际类型参数（Java 文档将其称为类型实参），同样使用尖括号。例如，考虑一个像这样声明的变量 w：

```
Worklist<String> w;
```

在泛型 Worklist 接口的这种用法中，String 是实际类型参数。有了该声明，Java 编译器将理解 w.add 接受 String 参数，w.remove 返回 String 值。接下来，我们定义一个泛型 Node 类，使用类型变量 T 表示存储在 Node 中的元素类型：

```
public class Node<T> {
    private T data;
    private Node<T> link;
    public Node(T theData, Node<T> theLink) {
        data = theData;
        link = theLink;
    }
    public T getData() {
        return data;
    }
    public Node<T> getLink() {
        return link;
    }
}
```

请注意，这是一个不同的名为 T 的类型变量——类型变量定义的作用域是定义它的类、接口、方法或构造函数，因此 Worklist.T 和 Node.T 是两个不同的类型变量，只是碰巧都名为 T。为了完成实现，我们像这样定义一个泛型 Stack 类：

```
public class Stack<T> implements Worklist<T> {
    private Node<T> top = null;
    public void add(T data) {
        top = new Node<T>(data, top);
    }
    public boolean hasMore() {
        return (top != null);
    }
    public T remove() {
        Node<T> n = top;
        top = n.getLink();
        return n.getData();
    }
}
```

在这里，Stack 的形式类型参数 T 用作 add 方法的参数类型，也用作 remove 方法的返回类型。它还作为实际类型参数传递给 Worklist 接口和 Node 类。

你会像这样使用这个泛型 Stack 类：

```
Stack<String> s1 = new Stack<String>();
Stack<Integer> s2 = new Stack<Integer>();
s1.add("hello");
String s = s1.remove();
s2.add(1);
int i = s2.remove();
```

请注意，调用 remove 方法时不需要类型转换；编译器会跟踪类型，因此它知道 s1.remove() 返回 String，s2.remove() 返回 Integer。（如果我们搞混了，尝试推入错误类型的值，例如 s1.add(1)，则会在编译时收到类型错误。）

同样请注意，我们不需要使用显式包装类来处理 int 值的栈。尽管 s2 的类型是 Stack<Integer>，但 Java 会接受 add 方法的 int 参数，自动创建 Integer 包装类的对象来保存它。这是一种强制转换，即从 int 到 Integer 的隐式类型转换。事实上，在许多上下文中，Java 会将任何原始类型强制转换为相应的包装类型——int 到 Integer，char 到



字符、布尔值到 Boolean，等等。这些所谓的装箱强制转换都在 2004 年添加到了 Java 中，与泛型同时添加。同样，在上面示例的最后一行，请注意，即使 s2.remove() 返回类型为 Integer 的引用值，我们也将其赋给 int 变量 i。这是允许的，因为现代 Java 也支持拆箱强制转换，会自动将 Integer 引用转换为对象中包含的 int 值。

在不太可能的情况下，如果你确实想要一个包含不同类型数据的单个栈，你始终可以指定类型为 Stack<Object> 的栈。这将与我们之前的 ObjectStack 示例一样工作。但对于许多应用程序，在 Java 中使用泛型类、接口、方法和构造函数提供了新的强大和便利水平。关于 Java 泛型还有很多要学习的内容，但我们将不再在本书中进一步探讨它们。

### 15.7 总结

本章探讨了 Java 中两种相关的技术：如何使用接口以及如何扩展类。使用接口更简单，因为它只涉及多态性。扩展类更复杂，因为它同时涉及多态性和继承。有些还包括多重继承，这是一种 Java 不支持的编程技术；本章探讨了 Java 程序员如何在没有它的情况下将就着使用的示例。最后，本章介绍了 Java 泛型，它于 2004 年添加到该语言中。

接下来的练习比本书中大多数其他练习都要长。它们并不更难，但确实涉及更大的代码片段。原因很简单：接口和派生类主要用于组织大型程序。在短练习中无法练习使用这些技术！即使接下来的较长练习仍然太短，无法展示接口和派生类在 Java 中的全部好处。但至少它们应该能帮助你掌握这个想法。

## 练习

这些练习所需的所有 Java 代码既可在本章印刷版中找到，也可在本书网站 http://www.weberlabs.com/mpl.html 上找到。

练习 1 完成本练习，你需要第 271–272 页的 Worklist 接口定义以及第 273-274 页的 Node 和 Stack 类定义。（这些是原始的非泛型版本。）编写两个额外的类，如下所示：

- a. 编写一个实现 Worklist 接口的 Queue 类，使用先进先出顺序。使用链表实现你的 Queue。

- b. 编写一个实现 Worklist 接口的 PriorityQueue 类。无论使用 add 方法以什么顺序添加字符串，remove 方法都应始终返回工作列表中字母顺序排在第一位的字符串。（要按字母顺序比较两个字符串，请使用 String 类的 compareTo 方法。如果 s 在 r 之前，s.compareTo(r) 小于零；如果 s 和 r 相等，则等于零；如果 s 在 r 之后，则大于零。）你无需实现高效率的数据结构；使用链表的实现即可。

如果需要，你可以修改 Node 类，但不要以破坏原始 Stack 类的方式更改它。

你需要编写一些代码来测试你的类。你可以像第 13 章一样实现 Driver 类型的类来测试你的代码。另一种方法是直接将 main 方法添加到要测试的每个类中。例如，如果你将以下方法添加到 Stack 类，你就可以将 Stack 作为应用程序运行，并检查字符串是否按栈顺序输出：

```
public static void main(String[] args) {
    Worklist w = new Stack();
    w.add("able");
    w.add("charlie");
    w.add("baker");
    while (w.hasMore()) {
        System.out.println(w.remove());
    }
}
```

创建类似的方法来测试 Queue 和 PriorityQueue 是一个很好的起点。（但不要止步于此——要比这更彻底地测试你的代码！）

你可能还对使用带有图形用户界面的交互式测试器来测试你的代码感兴趣。类 WorklistDemo 可在本书网站上找到，可以作为应用程序或小应用程序运行。当你将 WorklistDemo.java 放置与其他它需要的类定义（Worklist.java、Node.java、Stack.java、Queue.java 和 PriorityQueue.java）在同一目录中时，你可以编译并运行它，交互式地测试你的 Worklist 实现。虽然本书未涵盖 Java API，但你可能对查看 WorklistDemo 的源代码感兴趣。它展示了如何使用 API 创建带有图形用户界面的简单小应用程序。

练习 2 本练习涉及字符串字典。字典对象有一组键字符串，并将每个键与一个值字符串关联。你可以将键视为字典中的单词，将关联的值视为该单词的定义。字典对象有三个基本方法：find、size 和 associate。find 方法接受一个键（类型为 String 的参数），并返回相应的值，如果在字典中未找到该键，则返回 null。size 方法返回字典中不同键的整数数量。字典最初为空，但 associate 方法添加一个新条目（或替换现有条目）。它接受两个 String 参数，键和值，并将该对添加到字典中。它返回与该键之前关联的值，如果该键之前不在字典中，则返回 null。

下面的代码说明了实现此功能的三种不同方式。前两种使用简单的键/值对链表。类 ANode 的对象是这样列表的一个元素：

```
public class ANode {
    private String key;
    private String value;
    private ANode link;
    public ANode(String K, String v, ANode li) {
        key = K;
        value = v;
        link = li;
    }
    public String getKey() {
        return key;
    }
    public ANode getLink() {
        return link;
    }
    public String getValue() {
        return value;
    }
    public void setValue(String v) {
        value = v;
    }
}
```

接下来的 AList 类使用 ANode 对象的链表来实现字符串字典。请注意，ANode 对象的唯一修改器是 setValue。给定键关联的值可以更改，但除此之外，字典只能通过增长来更改。现有条目不会被删除或重新排序，键也不会更改。

```
public class AList {
    private ANode head = null;
    public String associate(String key, String value) {
        ANode n = nodeLookup(key);
        String oldValue;
        if (n != null) {
            oldValue = n.getValue();
            n.setValue(value);
        }
        else {
            n = new ANode(key, value, head);
            head = n;
            oldValue = null;
        }
        return oldValue;
    }
    public String find(String key) {
        ANode node = nodeLookup(key);
        return (node == null) ? null : node.getValue();
    }
    private ANode nodeLookup(String key) {
        ANode n = head;
        while (n!=null && !n.getKey().equals(key)) {
            n = n.getLink();
        }
        return n;
    }
    public int size() {
        ANode n = head;
        int length = 0;
        while (n!=null) {
            n = n.getLink();
            length++;
        }
        return length;
    }
}
```

以下是实现字符串字典的另一种方式。这与第一种类似，但它在整数字段中跟踪其长度。这样，当调用 size 方法时，它可以在常数时间内响应，而不必遍历链表来计算大小。

```
public class SizedAList {
    private ANode head = null;
    private int size = 0;
    public String associate(String key, String value) {
        ANode n = nodeLookup(key);
        String oldValue;
        if (n != null) {
            oldValue = n.getValue();
            n.setValue(value);
        }
        else {
            n = new ANode(key, value, head);
            head = n;
            oldValue = null;
            size++;
        }
        return oldValue;
    }
    public String find(String key) {
        ANode n = nodeLookup(key);
        return (n == null) ? null : n.getValue();
    }
    private ANode nodeLookup(String key) {
        ANode n = head;
        while (n != null && !n.getKey().equals(key)) {
            n = n.getLink();
        }
        return n;
    }
    public int size() {
        return size;
    }
}
```

实现字符串字典的一种好方法已经作为 Java API 的一部分可用。预定义类 java.util.Hashtable 是一种通用的、基于哈希表的字典。它是泛型的，有两个类型参数：第一个是键的类型，第二个是值的类型。对于此应用程序，所有键和所有值都是字符串，因此我们使用 java.util.Hashtable<String, String>。这三个方法可以作为对 Hashtable 对象的简单“转发”调用来实现，如下所示：



```java
public class AHash {
    private java.util.Hashtable<String,String> table =
        new java.util.Hashtable<String,String>();
    public String associate(String key, String value) {
        return (String) table.put(key,value);
    }
    public String find(String key) {
        return table.get(key);
    }
    public int size() {
        return table.size();
    }
}
```

为此练习，重写上面的所有三个类，并添加任何需要的类或接口以实现以下目标：

- 三个基本的字符串字典方法应作为名为 `DictionaryOfStrings` 的接口的一部分，并且应由所有三个类实现。这样一来，你就可以将 `AList`、`SizedAList` 或 `AHash` 对象传递给期望 `DictionaryOfStrings` 类型参数的方法，而该方法可以使用 `find`、`size` 和 `associate`，而无需知道对象的确切类。
- 应在适当的地方使用继承，以最大限度地减少三个实现之间的重复代码量。特别是，请注意 `AList` 和 `SizedAList` 的当前实现有大量共同代码。
- 应适当地为类添加注释：也就是说，为每个接口、每个类、每个字段和每个方法添加注释，以及代码中任何你认为需要解释的内容。

不要对方法体做任何实质性更改。检查你的代码是否可以编译。除此之外，无需测试你的代码，因为给定的方法体已经可以工作。

### 练习 3

编写 ObjectAList，它是上一个练习中 AList 类的泛型版本，适用于任何类的对象作为键和值。（你还需要一个新版本的 ANode：ObjectANode，它允许节点中存储的值是任何类的对象。）

比较键的相等性时，继续使用 equals 方法；也就是说，测试 x.equals(y) 而不是改用 x==y。你可能会问，如果 x 现在是某个没有 equals 方法的类怎么办？别担心，不存在这样的类。所有类从根类 Object 继承的方法之一就是 equals 方法。如果 x 是任何对象的引用，而 y 是任何引用类型变量，你始终可以求值 x.equals(y)——实际上，就是询问 x 是否等于 y。继承的实现是最简单的。x.equals(y) 或多或少与 x==y 相同。但类可以自由地用更复杂的测试来重写此继承方法。（例如，如果 x 和 y 是 String 对象，当它们包含相同的字符序列时，x.equals(y) 将为 true，即使它们不是同一个对象。）

现在编写一个类 IntAList，它实现一个带有 int 键和值的字典，并使用 ObjectAList 来存储它们。你的 IntAList 类应具有以下三个方法：

```java
public void associate(int key, int value);
public int find(int key);
public int size();
```

find 方法应返回与给定键关联的值；如果在列表中找不到该键，find 应返回 0。请注意，IntAList 中的 associate 方法不需要返回值。

### 练习 4

重复练习 3，但这次，不要使用 ObjectAList，而是创建一个真正的泛型 `AList` 类。首先从 ANode 类的泛型版本开始，如下所示：

```java
/**
 * A node in a linked association list. The keys and
 * values are of parameterized types, KeyType and
 * ValueType.
 *
public class ANode<KeyType,ValueType> {
    private KeyType key; // key
    private ValueType value; // value associated with key
    private ANode<KeyType,ValueType> link; // next node

    (constructor and method definitions here)
}
```

在类体中，使用 KeyType 作为键的类型——例如，作为 getKey 方法返回的类型——并使用 ValueType 作为值的类型——例如，作为 getValue 方法返回的类型。（你的类中不应有对 Object 类型的显式使用。）你还需要使用完整的类型 ANode<KeyType, ValueType>，而不仅仅是 ANode，作为列表中节点的类型——例如，作为 getLink 方法返回的类型。

然后，以同样的方式，创建 `AList` 类的泛型版本，再次使用两个类型参数 `AList<KeyType, ValueType>`。确保没有关于使用“原始类型”的编译器警告——你应该在任何地方使用 `ANode` 或 `AList` 时始终提供类型参数。注意 `associate` 方法中的构造函数调用；你也必须在那里使用参数化类型，写成

```java
n = new ANode<KeyType, ValueType>(key, value, head);
```

而不是仅仅

```java
n = new ANode(key, value, head);
```

最后，编写一个类 `IntAList`，它实现一个带有 int 键和值的字典，并使用 `AList<Integer, Integer>` 来存储它们。你的 `IntAList` 类应具有以下三个方法：

```java
public void associate(int key, int value);
public int find(int key);
public int size();
```

`find` 方法应返回与给定键关联的值；如果在列表中找不到该键，`find` 应返回 0。请注意，`IntAList` 中的 `associate` 方法不需要返回值。

### 练习 5

再次考虑练习 2 中的 `AList` 类。假设你想编写 Java 代码来实现以下伪代码：

```
for each key in the AList x {
    look up the value for that key in x.
    print out the key and value
}
```

当然，如果你可以访问 `AList` 类的私有变量，这很容易做到。但更有趣的设计问题是：容器类（如 `AList`）如何为其用户提供一种遍历其内容的方式（如伪代码中所需），而不泄露其实现细节？

解决此问题的一种流行面向对象方案是使用 `iterator`，这是一个唯一功能是遍历某个容器内容的对象。使用迭代器，你可以这样实现伪代码：

```
StringIterator i = x.getIterator();
while (i.hasNext()) {
    String key = i.next();
    String value = x.find(key);
    System.out.println(key + " - " + value);
}
```

如你所见，`AList` 对象 `x` 将有一个名为 `getIterator` 的方法，它将返回类型为 `StringIterator` 的对象。（通常，`StringIterator` 实际上将是由迭代器对象实现的接口，以便每种不同类型的字符串字典可以拥有不同类型的迭代器，但所有迭代器都将实现一个共同接口。）`StringIterator` 具有一个名为 `hasNext` 的方法，用于报告是否还有更多项目，以及一个名为 `next` 的方法，用于返回 `AList` 中的下一个键。

为练习 2 中的原始 `AList` 类实现此想法，如下所示：

- a. 编写一个 `StringIterator` 接口，包含上述描述的 `next` 和 `hasNext` 方法。
- b. 编写一个 `AListIterator` 类，实现 `StringIterator` 接口以遍历 `AList` 的内容。
- c. 向 `AList` 类添加一个 `getIterator` 方法。（你不需要对 `AList` 做任何其他更改。）

顺便说一句，Java API 中有一个名为 `Iterator` 的通用接口。`Hashtable` 类可以提供一个 `Iterator` 来遍历其内容，API 中的许多其他预定义容器类也可以。`Iterator` 接口包含类似的 `hasNext` 和 `next` 方法。（我们又来了——如果 Java 支持泛型，这是另一个可能想要使用泛型的地方。）`Iterator` 接口还有一个可选的 `remove` 方法，因此你可以在遍历容器时删除项目。它比我们这里的示例稍微复杂一些，因为它使用了 Java 中的异常。你将在第 17 章了解关于异常的所有内容。

![](img/59c71329d91531d37012d04b9ebf1704_318_0.png)

## 第 16 章

面向对象

### 16.1 简介

在第 13 章中，曾经这样说过关于面向对象编程和面向对象语言的话：

> 在面向对象编程中，程序是使用对象来设计的——对象是小型数据包，知道如何对自己做事情。我们不会说，“计算机知道如何移动点。” 相反，我们说，“点知道如何移动自己。” 这有天壤之别。像 Java 这样的面向对象语言，旨在使这种思维方式更容易。

那是一种随意的描述，但不是定义。面向对象编程究竟是什么？面向对象语言究竟是什么？

如果你读过前面的章节，你就知道这些问题不会得到解答！首先，关于这些究竟是什么存在很大的分歧。




terms mean: 此外，对这些术语的定义并不十分有用。面向对象并非非黑即白的问题。有些编程风格，有些语言比其他语言更面向对象。你必须自行判断，自己决定一种编程风格或语言有多么面向对象——以及你是否喜欢这种方式。在此情况下，一种随意的直观理解比严格的定义更实用，也更不枯燥。

然而，没有定义，关于面向对象的一些重要概括仍然可以得出。本章提供了两个：

- 1. 面向对象编程与在面向对象语言中编程并非同一件事。
- 2. 面向对象语言并不都像Java。

第16.2节通过两个例子说明了第一点。它展示了如何在几乎任何语言中发展面向对象编程风格，以及如何在面向对象语言中编写完全非面向对象的程序。第16.3节通过对面向对象语言特性的导览说明了第二点。外面有许多面向对象语言，说明了语言支持面向对象编程风格的许多不同想法。

![](img/59c71329d91531d37012d04b9ebf1704_319_0.png)

### 16.2 面向对象编程

你可以在几乎任何语言中以面向对象风格编程——如果需要，甚至可以使用汇编语言。另一方面，你可以以非面向对象的方式使用几乎任何面向对象语言。为了说明这一点，请考虑本节中的两个较长示例：ML中的面向对象栈实现和Java中的非面向对象栈实现。

### 面向对象的ML

为了在非面向对象语言中说明面向对象编程，让我们重新审视上一章中的栈示例。这次，我们将在ML中实现它。

回想一下，我们在Java实现中使用了一个Node类来表示链表中的元素对象。它再次如下（这次注释被隐去）：

```
public class Node {
  private String data;
  private Node link;
  public Node(String theData, Node theLink) {
    data = theData;
    link = theLink;
  }
  public String getData() {
    return data;
  }
  public Node getLink() {
    return link;
  }
}
```

在ML中，我们将对象实现为函数。还有什么呢？对象将是接受消息并返回响应的函数。我们将为消息定义一个message类型，为响应定义一个response类型，而对象的类型将是 message -> response。

以下是ML中节点对象的一个简单实现。节点对象的消息对应于Java方法getData和getLink。

```
datatype message =
  GetData
| GetLink;

datatype response =
  Data of string
| Object of message -> response;

fun node data link GetData = Data data
  | node data link GetLink = Object link;
```

请注意，node函数是柯里化的。提供前两个参数将得到一个函数，该函数接受一条消息（GetData或GetLink）并返回相应的响应。换句话说，如果我们提供前两个参数，结果就是一个对象。例如，令f为任意对象，令g为node "fred" y的值。显然，g是一个函数。它是通过仅给node提供前两个参数构建的，因此它仍在等待一条消息，该消息将是GetData或GetLink。根据该消息，它将返回两者之一。g GetData将求值为Data "fred"，而g GetLink将求值为对象x。简而言之，g是一个对象：你给它一条消息，它产生一个响应。

因此，node函数不仅对应于Java类定义Node，还取代了Java构造函数的位置。为了进行实验，我们还需要一个定义——一个对应于Java值null的对象。为了使用node，我们需要link参数的一个值。该值必须具有对象类型message -> response。这个定义暂时可用（片刻之后，我们将提出更通用的东西）：

```
fun null _ = Data "null";
```

要了解此node函数的工作原理，请使用它创建一些节点对象，并查看它们如何响应GetData消息：

```
- val n1 = node "Hello" null;
- val n1 = fn : message -> response
- val n2 = node "world" n1;
- val n2 = fn : message -> response
- n1 GetData;
- val it = Data "Hello" : response
- n2 GetData;
- val it = Data "world" : response
```

接下来的完整栈实现使用了相同的面向对象风格。消息和响应类型已扩大，以容纳栈的add、hasMore和remove方法。在Java实现中，add和remove方法对对象有副作用：它们使对象改变其状态。在ML中也可以做到，但不能使用纯函数部分。相反，这些方法的ML版本返回一个新对象。原始对象继续以其原始状态存在，而新对象反映Add或Remove消息的结果。请注意，null类已更统一地实现。null对象通过返回Pred true来处理IsNull消息。

```
datatype message =
  IsNull
  Add of string
  HasMore
  Remove
  GetData
  GetLink;
```

```
datatype response =
  Pred of bool
  Data of string
  Removed of (message -> response) * string
  Object of message -> response;
```

```
fun root _ = Pred false;
```

```
fun null IsNull = Pred true
| null message = root message;
```

```
fun node data link GetData = Data data
| node data link GetLink = Object link
node __ message = root message;
```

```
fun stack top HasMore =
| let val Pred(p) = top IsNull in Pred(not p) end
| stack top (Add data) = Object(stack (node data top))
| stack top Remove =
let
val Object(next) = top GetLink
val Data(data) = top GetData
in
Removed(stack next, data)
end
| stack __ message = root message;
```

所有对象，无论是节点对象、栈对象还是其他对象，都具有类型message -> response。这对ML的类型系统利用不足。特别是，如果向对象传递不适当的消息，编译时不会发出警告。Java类型系统会在编译时警告你，如果你尝试调用对象未实现的方法。但是在这个ML实现中，我们必须定义对象对不适当消息的响应行为。例如，节点对象应该如何处理HasMore消息？上面的示例包含一个名为root的根类。null、node和stack对象将意外消息传递给root。实际上，它们在这些消息上继承了root的行为——即返回Pred false。

这展示了ML对象的工作，基于第15章的一个示例：

```
- val a = stack null;
- val a = fn : message -> response
- val Object(b) = a (Add "the plow.");
- val b = fn : message -> response
- val Object(c) = b (Add "forgives ");
- val c = fn : message -> response
- val Object(d) = c (Add "The cut worm ");
- val d = fn : message -> response
- val Removed(e,s1) = d Remove;
- val e = fn : message -> response
- val s1 = "The cut worm "; string
- val Removed(f,s2) = e Remove;
- val f = fn : message -> response
- val s2 = "forgives "; string
- val Removed(_,s3) = f Remove;
val s3 = "the plow." : string
- val s2 = "a3";
val it = "The cut worm forgives the plow." : string
```

第15章接着实现了一个名为PeekableStack的派生Java类。该类继承自Stack，并添加了一个peek方法，用于在不弹出元素的情况下查看栈顶。如果将Peek添加到消息类型中，则可以在ML中以这种方式实现相同的功能：

```
fun peekableStack top Peek = top GetData
| peekableStack top message = stack top message;
```

peekableStack“继承”了stack的行为，除了新的Peek消息之外。

上面的示例使用消息与对象通信，将未处理的消息传回“超类”以获得继承效果，并且不大量使用类型。所有消息都有相同的类型，所有对象都有相同的类型，所有响应都有相同的类型。因此，向对象发送不正确的消息或返回不正确的响应不会在编译时被捕获。这种方法有点像Smalltalk语言的经典实现（该语言根本不进行静态类型检查）。这并不是在ML中进行面向对象编程的唯一方式，甚至也不是最佳方式。它仅说明在ML中开发面向对象编程风格是可能的。也许不自然，但可能。

### 非面向对象的Java

Java强迫程序员创建类（或至少一个类）并为其编写方法（或至少一个方法）。但这并不能保证生成的程序是面向对象的——绝对不是。为了说明这一点，以下是Java中字符串栈的非面向对象实现。它仍然使用名为Node和Stack的类，如下所示：

```
public class Node {
public String data; // Each node has a String...
public Node link; // ...and a link to the next Node
}
```

```
public class Stack {
public Node top; // The top node in the stack
}
```




这些类不再有任何方法或构造函数。所有字段都是公共的。实际上，它们就像许多旧语言中的记录一样。在此实现中，所有代码都组织为名为 Main 的类的静态方法：

```java
public class Main {
  private static void add(Stack s, String data) {
    Node n = new Node();
    n.data = data;
    n.link = s.top;
    s.top = n;
  }

  private static boolean hasMore(Stack s) {
    return (s.top != null);
  }

  private static String remove(Stack s) {
    Node n = s.top;
    s.top = n.link;
    return n.data;
  }

  public static void main(String[] args) {
    Stack s = new Stack();
    add(s, "able");
    add(s, "charlie");
    add(s, "baker");
    while (hasMore(s)) {
      System.out.println(remove(s));
    }
  }
}
```

如你所见，Java 允许你直接读写类的字段。例如，表达式 s.top = n.link 将 n 所引用对象的 link 字段中的值复制到 s 所引用对象的 top 字段中。Main 的静态方法使用此技术来操作存储在 Node 和 Stack 对象中的数据。由于栈的数据与操作它的代码完全分离，这不应被称为面向对象的解决方案。

第 15 章开发了一个名为 Worklist 的接口，可由不同的类实现来管理字符串集合——例如栈、队列或优先级队列。接口（在真正面向对象的 Java 程序中）是多态性非常有用的来源。客户端可以调用对象的 add 方法，而无需知道对象的确切类。非面向对象的程序有时会尝试手动实现这种行为。

以下是 Worklist 的非面向对象类定义。Worklist 可以保存栈、队列或优先级队列的数据。它包含一个“类型”代码，用于指示 Worklist 的类型。

```java
public class Worklist {
    public static final int STACK = 0;
    public static final int QUEUE = 1;
    public static final int PRIORITYQUEUE = 2;
    public int type; // one of the above Worklist types
    public Node front; // front Node in the list
    public Node rear; // unused when type==STACK
    public int length; // unused when type==STACK
}
```

上面的示例将变量 STACK、QUEUE 和 PRIORITYQUEUE 声明为 public、static 和 final。static final 变量在 Java 中只是一个命名常量。这三个常量共同构成一种人工枚举，即程序将支持的三种可能的 Worklist 结构列表。每个 Worklist 对象都包含一个 type 字段，将被赋予三个常量值之一。其他字段的含义取决于 Worklist 的类型。如果 Worklist 是栈，则其中两个字段未使用。

要实现这一点，所有操作 Worklist 的方法都必须根据 type 字段的值进行分支。Main 类需要一个如下的 add 方法：

```java
private static void add(Worklist w, String data) {
    if (w.type == Worklist.STACK) {
        Node n = new Node();
        n.data = data;
        n.link = w.front;
        w.front = n;
    } else if (w.type == Worklist.QUEUE) {
        // the implementation of add for queues
    } else if (w.type == Worklist.PRIORITYQUEUE) {
        // the implementation of add for priority queues
    }
}
```

每个操作 Worklist 的方法都必须包含类似的分支：

```java
private static String remove(Worklist w) {
    String item = null;
    if (w.type == Worklist.STACK) {
        Node n = w.front;
        w.front = n.link;
        item = n.data;
    } else if (w.type == Worklist.QUEUE) {
        // the implementation of remove for queues
    } else if (w.type == Worklist.PRIORITYQUEUE) {
        // the implementation of remove for priority queues
    }
    return item;
}
```

这是非面向对象、命令式程序中的常见设计模式。要在各种不同类型的记录上实现同一组操作，枚举为每种不同类型的记录定义一个代码，每条记录都以标识其类型的代码开头，每个相关方法都基于此标识代码进行分支。

这种非面向对象的技术有缺点。在每个相关方法中反复编写相同的分支结构既乏味又容易出错。取决于语言，当不同类型的记录需要不同字段时，可能无法避免在记录中浪费空间。最糟糕的是，常见的维护任务需要修改程序中许多分散的部分。例如，向此类系统添加一种新的记录类型会很困难，因为需要检查整个程序，并在使用标识代码的每个位置添加更多代码。2

面向对象编程避免了这些缺点。当调用接口的方法时，语言系统会自动将调用分派到对象实际类的正确实现。（实际上，语言系统会自动为你完成基于标识代码的分支步骤。）同一接口的不同实现除了接口要求的方法之外，无需有任何共同点；特别是，它们无需包含未使用的字段。最后，通过将适用于给定类型对象的所有代码组合在一起，面向对象的程序组织使许多常见的维护任务更加容易。例如，要添加实现接口的新类，根本不需要修改现有代码。4

3. 如果程序有纪律地使用标识代码，如整齐模式的分支示例所示，这并不太困难。不幸的是，很诱人以技巧性的方式使用这些小整数标识代码，例如作为分支偏移量或数组索引。当代码被扩展或更改时，这些用法可能更难查找和更新。作者在汇编语言、PL/I 和 C 的旧系统中遇到过这样的代码。遇到了，也创建过。我有罪。

4. 面向对象的程序组织也可能使某些维护任务更加困难。特别是，向接口添加新操作会更加困难，因为实现该接口的所有单独类都必须修改。Andrew Appel 在其著作 Modern Compiler Implementation in Java 中对此给出了一个很好的示例。他遇到了 Java 中的一个特定设计问题，他认为，避免面向对象风格能产生更好的解决方案。

### 摘要

面向对象编程与在面向对象语言中编程并不相同。面向对象风格可以用于任何语言，而面向对象语言也可以以非面向对象的方式使用。偶尔有充分的理由这样做或那样做。但大多数情况下，面向对象语言和面向对象编程风格确实应该并且也应当结合在一起。你可以在 ML 中进行面向对象编程，但这并不十分自然，也通常不是个好主意。你可以编写大量使用枚举的 Java 程序，但这也并不十分自然，而且通常通过使用更面向对象的风格可以获得更好的 Java 设计。（Java 的原始版本不包括用于枚举的单独类型构造函数。2004 年，通过 enum 关键字将其添加到了 Java 中。但是，尽管枚举有许多有效的用途，但过度使用通常预示着非面向对象的设计。）

### 16.3 面向对象语言特性大观园

上一节探讨了面向对象程序设计的一些问题。这是一个重要话题，但进一步讨论将超出本书的范围。这是一个庞大的主题，值得单独成书。本书关注的是编程语言。面向对象语言具有旨在支持面向对象编程风格的特性。本节将介绍其中的一些特性。

这只是对一些亮点的导览。有许多面向对象编程语言。有些与 Java 非常不同。

### 类

大多数面向对象语言（包括 Java）都有某种类构造。类可以服务于多种目的：

- 类将一组对象的字段和方法组合在一起。这是对对象早期非正式描述的核心——一组数据（字段）知道如何对自身执行操作（方法）。
- 类是可实例化的。也就是说，运行中的程序可以根据需要创建该类的任意数量的对象。类包含程序可用于分配和初始化该类新对象的构造函数。类就像对象的模具。构造函数使用该模具生成新对象。
- 类是继承的单位。派生类作为一个整体继承其基类的字段和方法。





- 在静态类型检查的语言中，类可以作为一种类型。对象（或对象的引用）可以将类或超类作为其静态类型。
- 在某些语言中（包括 Java），类可以包含静态字段和方法。静态字段只有一个实例，而不是每个对象一个。静态方法在没有类对象可操作的情况下被调用，因此它们只能访问静态字段。
- 类可以作为带标签的命名空间（如第 10 章所示）。在某些语言中，类可以控制其内容在类外部可见的程度。

### 原型

想象一种没有类的面向对象语言。它将如何工作？有了类，类的构造函数可以创建一个新对象，如下所示：

```
x = new Stack();
```

没有类，可以通过当场列出所有方法和字段从头创建一个对象：

```
x = {
  private Node top = null;
  public boolean hasMore() {
    return (top != null);
  }
  public String remove() {
    Node n = top;
    top = n.getLink();
    return n.getData();
  }
  ...
}
```

或者，如果对象 y 与需要创建的对象相似（某种栈），y 可以作为新对象的原型。y 可以被复制，然后修改其中的一些字段：

```
x = y.clone();
x.top = null;
```

以这种方式工作的面向对象语言称为基于原型的语言。Self 就是这种语言的一个示例。原型只是被复制以创建其他相似对象的对象。基于原型的语言具有从头创建对象（通过定义方法和字段）以及对现有对象进行修改副本的构造。在制作修改副本时，程序不仅可以更改字段的内容，还可以添加或删除字段或方法。

这只是摆脱类的一种方法；也就是说，在没有类和构造函数机制的情况下创建新对象。但是，如果你回顾一下基于类的语言中类所做的事情列表，你会看到无类语言还必须缺少几样其他东西。没有类，很难为对象设计有用的静态类型。大多数基于原型的语言根本不进行静态类型检查，因此不需要对象的静态类型。没有类，就没有构建静态继承层次结构的框架。许多基于原型的语言使用一种称为委托的相关动态机制，将在下文讨论。

基于类和基于原型的语言之间还存在哲学上的差异。例如，考虑“猫是什么？”这个问题。基于类的语言用属性列表（即字段和方法）来回答：“猫是一种有四条腿、尾巴、毛发和胡须，能够奔跑、跳跃、进食、抓老鼠的动物……”相比之下，基于原型的语言用一个例子来回答：“猫就像这里的 Tabby 一样。” “像 Tabby” 的含义是灵活的。某物与原型 Tabby 共有的东西越多，它就越像猫。即使它不能抓老鼠，根据这个定义，它仍然可以是一只猫，因为它仍然可以与 Tabby 有很多共同点。喜欢原型方法的人认为，类方法过于精确，无法准确建模许多概念的自然模糊性。

### 继承

继承的一般概念足够简单。两个类，一个基类和一个派生类，具有这样的关系：派生类从基类获得东西。但是，派生类从其基类（或多个基类）获得的确切内容在不同语言中差异很大。以下是语言不同的一些点：

- 派生类可以有多个基类吗？也就是说，该语言是否支持多重继承？只允许单继承的语言包括 Smalltalk 和 Java。支持多重继承的语言包括 C++、CLOS 和 Eiffel。多重继承的一些复杂性在第 15 章中讨论过。

- 派生类必须继承基类的所有方法和字段，还是可以挑选？Java 中的派生类继承所有方法和字段。在 Sather 中，派生类可以*重命名*继承的方法（可用于绕过多重继承的一些复杂性），或者可以简单地取消定义它们。

- 继承层次结构是否有一个共同的根——所有其他类都继承的类？Java 有一个（类 `Object`）。C++ 没有。

- 当派生类具有与继承的方法或字段定义同名且同类型的定义时会发生什么？在 Java 中，派生类中的方法定义有时可以覆盖匹配的继承方法定义。但并非总是如此；基类中的方法定义可以声明为 final，表示不允许覆盖。而且，覆盖不允许限制方法的可见性，例如，用私有定义覆盖公共定义。派生类中的字段定义隐藏基类中的匹配定义，但基类定义仍然存在，可以使用命名空间构造访问。这些细节在不同语言中差异很大。

- 派生类是否从基类继承规范？在 Java 中，派生类从基类继承一组方法义务。这些是必须提供匹配方法定义的方法原型。这是一种初步的规范。某些语言（如 Eiffel）将继承规范的概念推进得更远。例如，Eiffel 类继承为其基类指定的不变量。不变量是关于类且始终为真的断言；例如，整数字段始终为正的断言。派生类不允许破坏其继承的不变量。

- 派生类是否从基类继承类型成员资格？在 Java 中，派生类继承基类的所有类型的成员资格——所有其接口、所有其继承的类型以及基类类型本身。

基于原型的语言不能以通常意义上拥有继承，因为它们没有类。基于原型的语言的相应机制称为委托。当对象收到无法处理的方法调用时，它可以将其委托给另一个对象。如果对象委托给其最初克隆的对象，委托最终可以像继承一样工作。但是，委托可以更复杂。某些语言允许对象选择任意对象进行委托，并在程序运行时更改其委托。

### 封装

封装是几乎所有现代编程语言的重要组成部分，不仅仅是面向对象语言。没有封装，程序的每个部分都对其他每个部分可见。这听起来很友好，但使得大型程序极难开发和维护。数十年的实践经验教会程序员，从小部分构建大型程序的重要性，这些小部分的正确性可以独立判断。编程语言通过提供强制或至少鼓励小部分隔离的构造来提供帮助。封装的部分向程序的其余部分呈现受控接口。在该定义接口之外，其内部工作不可见且独立。在面向对象语言中，这些封装的部分就是对象。

Java 中封装的一个重要工具是对象字段和方法的受控可见性。如果字段声明为 private，只有类的方法可以访问它。程序的其余部分不需要检查以确保没有其他人写入该字段，因为语言系统强制执行声明的可见性。同样，如果方法声明为 private，程序的其他部分不能调用该方法。它是该类对象不可见、独立、封装工作的一部分。

Java 接口类型为封装提供了另一种帮助。当你使用声明类型为接口名称的引用变量时，只允许使用属于该接口的方法。如果你尝试使用该对象可能提供的其他方法和字段，编译时错误会提醒你。这不如控制字段可见性严格——你始终可以使用类型转换来访问对象的其他可见部分。但它确实鼓励，如果不强制执行，封装。

其他面向对象语言在提供的封装量上各不相同。有些，如 Smalltalk、Loops 和 Self，提供很少；实际上，所有字段和所有方法都是公共的。相比之下，Eiffel 对可见性提供了非常精确的控制；方法和字段（在 Eiffel 术语中称为“特性”）可以对指定的客户端类集可见。其他语言，如 Dylan，仅允许通过访问器和修改器函数访问字段，这些函数由程序员酌情包含。（这是本书 Java 示例遵循的风格，但 Java 也允许直接访问字段，而 Dylan 不允许。）

### 多态

多态在许多现代语言中都有作用，但面向对象语言对它有特殊的需求。当不同类的对象具有同名同类型的方法时，在编译时不知道对象确切类的上下文中能够调用该方法通常很有意义。例如，栈对象和队列对象都可能有 add 方法，该方法可能必须在编译时不知道正在添加的容器是栈还是队列的上下文中使用。要在静态类型检查语言中实现这一点，需要某种多态。

如第 15 章中针对 Java 所示，引用变量的声明类型和该变量在运行时所引用对象的确切类不一定相同。在 Java 中，声明类型可以是由基类扩展的



对象的精确类，也可能是对象精确类所实现的接口。这提供了一种子类型多态。精确类是声明类型的子类型。大多数静态类型检查的、基于类的面向对象语言以类似方式提供多态。

这种多态有一个隐藏的代价。在编译时，当语言系统看到方法调用时，它知道对象的声明类型，但不一定知道对象的精确类。由于编译时不知道精确类，语言系统无法决定调用目标方法的哪个实现。它必须将决定推迟到运行时，此时对象的实际类已知。这种机制称为动态分派。C++将动态分派作为一种选项；在Java和大多数其他面向对象语言中，动态分派始终被使用。请记住Java中非面向对象的工作列表实现，其中每个方法都必须根据工作列表类型进行分支。动态分派必须执行完全相同的分支类型。由于这种隐藏的分支，多态方法调用会稍微减慢。（动态分派还要求语言系统在运行时表示对象的精确类。这可能会使对象在内存中占用稍多空间——尽管大多数面向对象语言有其他功能，这些功能已经要求每个对象携带关于其精确类的信息。）

为了支持这种多态，语言必须提供某种方式让类拥有超类型。Java有两种方法：实现接口和扩展基类。当类实现接口时，它只获得超类型。它必须实现符合指定接口类型所需的方法。当类扩展基类时，它既获得超类型又继承实现。它将基类作为超类型，并继承基类的所有方法和字段定义。

借助这两种重叠的机制，Java在获得超类型和继承实现之间做出了部分区分。其他面向对象语言在分离继承的这两个方面的程度上各不相同。C++提供的分离程度低于Java。它只有一种通用继承机制，派生类从其基类同时获得超类型和实现。（如果基类未指定任何实现，派生类只获得类型。使用私有继承，派生类可以隐藏继承的类型，实际上只获得实现。）相比之下，Sather比Java提供了更多的继承两个方面的分离——实际上是完全分离。Sather类可以包含其他类，在这种情况下它只获得实现而不获得类型。类还可以声明它是抽象类（Sather中接口的等价物）的子类，在这种情况下它只获得超类型而不获得实现。

一些面向对象语言不是静态类型检查的。Smalltalk和Self是两个例子。Smalltalk实现方法调用的方式与前一节中的面向对象ML示例类似。要调用对象的方法，你向对象发送一条包含方法名称及任何参数的消息。对象可能能够也可能不能响应该特定消息，但编译时不会进行任何检查。（在运行时，如果语言系统发现对象的类无法处理该消息，它会尝试超类，依此类推，直到根类。）这是完全的自由。任何对象的任何方法都可以在任何上下文中调用。多态是获得这种自由的一部分，而无需放弃静态类型检查的好处。它与根本不进行静态类型检查的Smalltalk等语言无关。

### 16.4 结论

许多程序员只接触过Java语言这一种面向对象。这种陋见有时会导致一对误解：认为面向对象编程等同于使用面向对象语言，以及认为使用面向对象语言等同于使用Java。本章试图消除这两种误解。

消除这种误解，正是编程语言研究的真谛，也是本书的主旨。掌握多门语言——尤其是几门截然不同的语言——能提供视角，帮助区分通用原则与语言特有的怪癖。

这种国际化视角对面向对象编程和语言尤其重要，因为它们很时髦且发展迅速。本章避免给出面向对象的定义，不仅因为没有广泛接受的定义（也为了避免让读者感到无聊），还因为面向对象是一个不断变化的目标。没有一种面向对象编程风格。新的风格正在演变。也没有一组特定的特征使语言成为面向对象。关于这一点的看法正在演变，而且毫无疑问，尚未发明的新面向对象语言特征还会出现。

## 练习

练习1 在ML中实现一个面向对象队列，使用与第300页开始的栈示例相同的消息传递风格。你的队列应该处理栈处理的相同消息（Add、HasMore和Remove）。

练习2 下面的Java类FormattedInteger存储一个整数值。它有getInt和setInt方法来获取和设置存储的值。它还有getString和setString方法，允许客户端使用字符串表示来获取和设置存储的值。该类处理三种不同的字符串表示：普通有符号十进制整数，例如"-2"；以"0x"开头的十六进制整数，例如"0xfffffffe"；以及以"0"开头的八进制整数，例如"037777777776"。（这三个示例都是同一个数字的字符串表示。）该类使用枚举来编码它将理解的三种格式之一。setString方法是唯一稍微复杂的方法。它检查字符串以确保其具有适当的格式，如果有任何问题则返回错误消息。以下是该类的代码，也可在本书的网站上找到（http://www.webber-labs.com/mpl.html）：

```java
public class FormattedInteger {
    public static final int HEX = 0;
    public static final int PLAIN = 1;
    public static final int OCTAL = 2;
    private int value;
    private int format;
    public FormattedInteger(int f) {
        format = f;
    }
    public int getInt() {
        return value;
    }
    public String getString() {
        String result = null;
        if (format == HEX)
            result = "0x" + Integer.toHexString(value);
        else if (format == PLAIN)
            result = Integer.toString(value);
        else if (format == OCTAL)
            result = "0" + Integer.toOctalString(value);
        return result;
    }
    public void setInt(int v) {
        value = v;
    }
    public String setString(String s) {
        if (format == HEX) {
            if (!(s.startsWith("0x")))
                return "Hex strings must start with \"0x\".\n";
            int i = 2;
            while (i < s.length()) {
                char c = s.charAt(i);
                if (!((c >= '0' && c <= '9') ||
                    ((c >= 'a' && c <= 'f') ||
                    (c >= 'A' && c <= 'F'))))
                    return "Hex digits are 0..9 and A..F" +
                        " (or a..f).";
                i++;
            }
            value = (int) Long.parseLong(s.substring(2), 16);
        } else if (format == PLAIN) {
            boolean negative = false;
            if (s.charAt(0) == '-') {
                negative = true;
                s = s.substring(1);
            } else if (s.charAt(0) < '0' || s.charAt(0) > '9')
                return "First char must be a decimal digit" +
                    " or a minus sign.";
            int i = 0;
            while (i < s.length()) {
                char c = s.charAt(i);
                if (!(c >= '0' && c <= '9'))
                    return "Decimal digits must be 0..9";
                i++;
            }
            value = Integer.parseInt(s);
            if (negative) value = -value;
        } else {
            if (s.charAt(0) != '0')
                return "Octal requires a leading zero.";
            int i = 0;
            while (i < s.length()) {
                char c = s.charAt(i);
                if (!(c >= '0' && c <= '7'))
                    return "Octal digits must be 0..7";
                i++;
            }
            value = (int) Long.parseLong(s, 8);
            return "";
        }
    }
}
```





虽然 FormattedInteger 能够工作，但它很丑陋。它不是以完全面向对象的风格编写的。它没有注释。你的任务是用更优美的实现来替换它，为 FormattedInteger 的三种不同行为使用三个独立的类。你的实现必须采用完全面向对象的风格（消除枚举）；根据需要将冗余代码和变量“提取”到超类中；提供多态性，使用一个新的 FormattedInteger 作为三个类的共同超类或接口；总体上要优美、整洁且注释完善；并且仍然能工作。

不需要进行广泛的测试，但你可能有兴趣看到代码在图形用户界面下运行。类 FormattedIntegerDemo 可在此书的网站上找到，可以作为应用程序或小应用程序运行。在当前形式中，它使用原始 FormattedInteger 类运行。你应该能够通过仅更改这三个声明中的初始化器，使它与你的类一起运行：

```
private FormattedInteger decimal =
    new FormattedInteger(FormattedInteger.PLAIN);
private FormattedInteger hex =
    new FormattedInteger(FormattedInteger.HEX);
private FormattedInteger octal =
    new FormattedInteger(FormattedInteger.OCTAL);
```

要使其工作，你仍然必须使用名称 FormattedInteger，作为超类或接口，以便它仍可作为三个对象的公共类型。

### Exercise 3

假设两个引用变量 x 和 y 的声明类型分别为 R 和 S，如下所示：

```
R x;
S y;
```

当类型保证这是安全的（即，当 S 是 R 的子类型时），Java 将允许赋值 x = y，将 y 的值强制转换为类型 R。当类型保证这不可能工作时（即，当没有类型 S 的对象也可以具有类型 R 时），Java 将禁止赋值 x = y。当这两种条件都不成立时，赋值在运行时可能也可能不可能，Java 只允许使用显式类型转换 x = (R) y 来允许它。（这种类型转换称为向下转型。）使用这种显式类型转换时，Java 语言系统会执行运行时检查，以确保 y 在运行时的精确类型属于类型 R。

假设有以下 Java 声明：

```
class C1 implements I1 {
}
class C2 extends C1 implements I2 {
}
class C3 implements I1 {
}
```

其中 I1 和 I2 是两个不相关的接口，互不继承，并假设每种类型都有一个变量：

```
C1 c1;
C2 c2;
C3 c3;
I1 i1;
I2 i2;
```

对于这五个变量之间每一种可能的赋值，说明 Java 是否允许、禁止，或仅允许使用向下转型，并解释原因。（提示：将 c1 赋值给 i2 允许使用向下转型，尽管类 C1 显然不实现接口 I2。仔细思考原因。）

### Exercise 4

假设派生类 C2 定义了一个类型为 A2 -> B2 的方法 m，该方法重写了从基类 C1 继承的类型为 A1 -> B1 的方法 m。不同语言关于类型 A1 和 A2、B1 和 B2 之间必须如何相关，有着非常不同的规则。调查并报告继承的这一方面，引用你使用的来源。回答以下问题：

- a. 解释 Java 中的工作原理。
- b. 什么是协变规则？给出使用协变规则的语言示例。解释该规则的优势。
- c. 什么是逆变规则？给出使用逆变规则的语言示例。解释该规则的优势。

## Further Reading

如果你有兴趣了解更多关于面向对象语言概念的知识，以下书籍是一个很好的起点。它描述并提供了多种语言的参考，包括一些你否则只能在研究会议论文集中找到的语言。

Craig, Jain. 面向对象编程语言：解释。伦敦：Springer-Verlag，2007。

如果你喜欢面向对象编程，可能有兴趣学习 Java 以外的面向对象语言。选择多得是。除了所有最近的设计之外，面向对象特性已被添加到许多旧语言（如 Fortran 和 Cobol）的方言中。

## Chapter 17
A Third Look at Java

### 17.1 Introduction

这个 Java 程序演示整数除法：

```
public class Test {
public static void main(String[] args) {
int i = Integer.parseInt(args[0]);
int j = Integer.parseInt(args[1]);
System.out.println(i / j);
}
}
```

保存为名为 Test.java 的文件后，可以这样编译和运行：

```
> javac Test.java
> java Test 6 3
2
>
```

如你所见，程序从命令行读取两个整数并打印它们的整数商。至少，如果没有出错，它就是这样做的。但有很多事情可能会出错。例如，程序可能在命令行输入不足的情况下运行：

![](img/59c71329d91531d37012d04b9ebf1704_339_0.png)

```
> java Test
Exception in thread "main"
java.lang.ArrayIndexOutOfBoundsException: 0
at Test.main(Test.java:3)
```

或者，它可能以零作为除数运行：

```
> java Test 6 0
Exception in thread "main"
java.lang.ArithmeticException: / by zero
at Test.main(Test.java:5)
```

这些是 Java 中异常的示例。异常是停止计算普通流程的错误条件。

在早期语言中，异常是致命的。遇到异常的程序会崩溃。也许，如上述 Java 示例所示，它会打印一条错误消息，标识异常的类型和导致它的程序部分。也许程序在崩溃前会写入核心转储——异常发生时内存的副本——以便事后检查可以找出哪里出了问题。但在早期语言中，这些都是语言外的；语言系统或操作系统实现了这些行为，但语言本身对此未提及。

大多数现代语言（包括 Java）都有处理异常的结构。Java 程序可以捕获自己的异常，甚至可以从中恢复。本章将探讨 Java 中的异常处理。

当语言支持异常处理时，它会催生一种不同的编程风格。程序员发现异常有更多用途——这些在过去绝不会被视为致命条件。异常曾被认为是停止计算普通流程的错误条件，而现在被视为计算普通流程中的特殊情况。一些更长的示例将演示异常处理所支持的编程风格。

这也是关于 Java 的最后一章，因此它将以对跳过的 Java 部分的概述作为结论。

### 17.2 Throwable Classes

Java 程序预定义了许多不同种类的异常。以下是一些常见异常，以及会导致它们的 Java 代码示例：

| Java 异常 | 导致它的代码 |
|---|---|
| NullPointerException | String s = null; s.length(); |
| ArithmeticException | int a = 3; int b = 0; int q = a / b; |
| ArrayIndexOutOfBoundsException | int[] a = new int[10]; a[10]; |
| ClassCastException | Object x = new Integer(1); String s = (String) x; |
| StringIndexOutOfBoundsException | String s = "Hello"; s.charAt(5); |

你也可以创建自己的异常类型。但在深入探讨之前，异常到底是什么？

如你所料，由于 Java 是面向对象语言，异常是一个对象。异常的名称，如 NullPointerException，是类的名称。异常本身是这些类的对象。当发生导致异常的事情时，就像前一张表中的代码示例一样，Java 会自动创建适当类的对象并抛出该对象。如果程序没有采取任何措施来捕获异常，程序将终止，语言系统会给出类似本章介绍中的错误消息。

类层次结构中有一个专门用于可作为异常抛出的对象的部分。要成为可抛出对象，对象必须属于继承自预定义类 Throwable 的类。Throwable 还有一些特殊子类。以下是该部分类层次结构的根：

![](img/59c71329d91531d37012d04b9ebf1704_341_0.png)




Throwable 是此层次结构的根。它直接派生自 Object。Java 不会抛出一个对象，除非它是 Throwable 派生的类。Error 类是严重且通常无法恢复的系统生成异常的超类。派生自 Error 的类包括 ClassFormatError（程序的一个 .class 文件已损坏）、StackOverflowError（语言系统已用完用于激活记录的空间）和 OutOfMemoryError。

Exception 类是更普通异常的超类，即程序可能希望捕获并从中恢复的异常。RuntimeException 类派生自 Exception，是“正常”系统生成异常的超类，包括前一表中的所有异常。你也可以将自己的异常添加到此层次结构中。通常，你创建的异常类将派生自 Exception。关于创建和抛出自己的异常，将在下文详述。首先让我们看看捕获异常的基本机制。

### 17.3 捕获异常

try 语句用于在 Java 中处理异常。在其最简单的形式中，它包含两个复合语句：第一个用于执行，第二个仅在从第一个抛出异常时执行。语法如下：

```
<try-statement> ::= <try-part> <catch-part>
<try-part> ::= try <compound-statement>
<catch-part> ::= catch (<type> <variable-name>) <compound-statement>
```

（这有点简化。本章后面将展示完整语法。）<type> 必须是 Throwable 或其后代的类名。Java 执行 <try-part> 中的 <compound-statement>。如果没有异常发生，它会忽略 <catch-part> 中的所有内容。但是，如果在执行 <try-part> 期间抛出了异常对象，并且该对象具有给定的 <type>，Java 将执行 <catch-part> 中的 <compound-statement>。（你将在稍后看到 <variable-name> 部分的用途。）

例如，下面是本章介绍中程序的一个修改版本。它使用异常处理程序在除以零时打印特殊消息。

```
public class Test {
   public static void main(String[] args) {
      try {
         int i = Integer.parseInt(args[0]);
         int j = Integer.parseInt(args[1]);
         System.out.println(i / j);
      }
      catch (ArithmeticException a) {
         System.out.println("You're dividing by zero!");
      }
   }
}
```

运行此程序时，它会自行处理任何 ArithmeticException。其他异常仍会获得语言系统的默认行为：

```
> java Test 6 3
2
> java Test 6 0
You're dividing by zero!
> java Test
Exception in thread "main"
java.lang.ArrayIndexOutOfBoundsException: 0
at Test.main(Test.java:4)
```

通过在 catch 部分指定异常类型，你可以选择捕获更广泛或更窄的异常类别。例如，指定 RuntimeException，此示例程序将同时捕获 ArrayIndexOutOfBoundsException 和 ArithmeticException，因为它们都是 RuntimeException 的子类。指定 Throwable，程序将捕获所有可能的异常。（这很少是个好主意，因为像 OutOfMemoryError 这样的严重错误可能会导致语言系统无法正确继续执行程序，尽管尝试了异常处理。）

try 语句可以是 Java 语句序列中的另一条语句。如果没有异常发生，或者异常发生并由 catch 部分处理，Java 将继续执行 try 语句之后的下一条语句。考虑以下片段：

```
System.out.print("1, ");
try {
   String s = null;
   s.length();
}
catch (NullPointerException e) {
   System.out.print("2, ");
}
System.out.println("3");
```

运行时，它会打印行 "1, 2, 3."。

try 语句保护的不仅是 try 块的文本主体，而是其整个执行期间，包括它可能调用的任何方法的执行。假设方法 f 在 try 块中调用方法 g：

```
void f() {
    try {
        g();
    }
    catch (ArithmeticException a) {
        ...
    }
}
```

如果 g 抛出它不处理的 ArithmeticException，则会执行 f 的 catch 块。事实上，抛出点与捕获点之间可以隔开任意数量的方法调用。假设 g 调用另一个方法 h，h 调用 i，依此类推，因此在运行时存在如下所示的激活记录栈：

![](img/59c71329d91531d37012d04b9ebf1704_344_0.png)

假设 z 抛出一个 ArithmeticException。如果抛出发生在 z 中的合适 try 块内——即有一个针对 ArithmeticException 或其某个超类的 catch 块——则该异常由该 catch 块处理，z 的执行继续。如果抛出不发生在合适的 try 块内，则异常不会在 z 中被捕获。z 停止，其激活记录被弹出栈。这还不是故事的结束。z 的调用者 y 然后有机会捕获异常。如果 y 对 z 的调用是在合适的 try 块内进行的，则异常由相应的 catch 块处理，y 的执行继续。如果异常在 y 中未被捕获，y 停止，其激活记录被弹出。然后 y 的调用者有机会捕获异常，依此类推，一直到 f。f 肯定是在合适的 try 块内对 g 进行了调用。因此，如果其他方法都没有捕获从 z 抛出的 ArithmeticException，f 将捕获它。

这种远距离抛出是异常处理的一大优势。没有它，你如何让从 g 到 z 的所有方法调用在 z 观察到错误条件后放弃？你将不得不让 g 到 z 的每个方法都显式检查错误条件是否要求它们立即返回。例如，你可能会让方法 z 设置一个全局标志来指示错误条件，并让所有其他方法在每次方法调用后检查该标志。异常处理可以简化需要这种行为的程序，如果你做了练习 2，你会看到这一点。

请注意，catch 块指定它捕获的异常类。不是该类（或其派生类）的异常不会在那里被捕获。如果你想捕获多种异常，可以指定所有感兴趣异常共有的超类，例如 RuntimeException。但要以不同方式处理不同异常，通常会包含多个 catch 块。你只需在同一个 <try-part> 之后列出多个 <catch-part>。语法如下：

```
<try-statement> ::= <try-part> <catch-parts>
<try-part> ::= try <compound-statement>
<catch-parts> ::= <catch-part> <catch-parts> | <catch-part>
<catch-part> ::= catch (<type> <variable-name>) <compound-statement>
```

（这仍有点简化，但完整语法即将到来。）例如，可以将针对 ArrayIndexOutOfBoundsException 的单独处理添加到前面的示例中，如下所示：

```
public static void main(String[] args) {
    try {
        int i = Integer.parseInt(args[0]);
        int j = Integer.parseInt(args[1]);
        System.out.println(i / j);
    }
    catch (ArithmeticException a) {
        System.out.println("You're dividing by zero!");
    }
    catch (ArrayIndexOutOfBoundsException a) {
        System.out.println("Requires two parameters.");
    }
}
```

如果抛出的异常类与两个或多个不同 catch 块的类型匹配，会怎样？考虑以下代码：

```
public static void main(String[] args) {
    try {
        int i = Integer.parseInt(args[0]);
        int j = Integer.parseInt(args[1]);
        System.out.println(i / j);
    } catch (ArithmeticException a) {
        System.out.println("You're dividing by zero!");
    }
    catch (ArrayIndexOutOfBoundsException a) {
        System.out.println("Requires two parameters.");
    }
    catch (RuntimeException a) {
        System.out.println("Runtime exception.");
    }
}
```

如果使用命令 java Test 6 0 运行此代码，它会抛出一个 ArithmeticException。由于 ArithmeticException 派生自 RuntimeException，第一个和第三个 catch 块都有匹配的类型。哪个会执行——或者它们都会执行吗？

```
> java Test 6 0
You're dividing by zero!
```

只有第一个执行。Java 最多执行一个 catch 块——即第一个匹配异常的块。上面的示例显示了一种常见模式，即对特定 RuntimeException 子类进行特殊处理，然后是一个覆盖其余情况的通用 catch 块。

顺便说一句，Java 编译器不允许不可到达的 catch 块。例如，如果将示例中的 catch 块重新排序，将 RuntimeException 的 catch 块放在第一个，则其他两个 catch 块将不可到达。由于任何 ArithmeticException 或 ArrayIndexOutOfBoundsException 都是 RuntimeException，第一个 catch 块将始终匹配异常，其他两个永远没有机会。Java 编译器会对此类代码给出错误消息。（这是 Java 编译器的一般属性。它们不允许不可到达的代码。这不取决于语言实现，而是语言规范的一部分。）




### 17.4 抛出异常

Exceptions are automatically created and thrown by the Java language system when it encounters an error condition while executing a Java program. It is also possible, and sometimes very useful, for a program to create and explicitly throw its own exceptions.

Here is the syntax for the throw statement:

```
<throw-statement> ::= throw <expression> ;
```

The value of the <expression> must be a reference to an object whose class is Throwable or derived from Throwable. In most applications, the program creates an exception object right before throwing it, so the <expression> is usually an object creation expression. For example, a program can throw a NullPointerException with this statement:

```
throw new NullPointerException();
```

This is not a very useful example, though, since the NullPointerException already has a specific meaning in Java. An exception of that class is automatically created and thrown whenever the program tries to use a reference variable whose value is null as if it were a reference to an object (by trying to call one of its methods, for instance). Occasionally there is a good reason to imitate one of these predefined exceptions using an explicit throw, but in most applications it makes more sense to use a custom exception class.

OutOfGas is an example of a custom exception class:

```
public class OutOfGas extends Exception {
}
```

As you can see, it extends the predefined class Exception. (It is also possible for a custom exception class to be derived from Error or RuntimeException or to extend Throwable directly. The next section will explain why a derivation from Exception is usually the right choice.) The custom exception class does not need to define any additional fields or methods, since it inherits everything it needs for objects to be thrown and caught just like a predefined exception.

```
System.out.print("1, ");
try {
    throw new OutOfGas();
} catch (OutOfGas e) {
    System.out.print("2, ");
}
System.out.println("3");
```

The catch part has what looks like a parameter, (OutOfGas e). The type OutOfGas defines the exceptions the catch block can catch. But what about that variable e? It actually does work a bit like a parameter. Within the catch block it is a reference to the exception object that was caught.

The exception object can be used to communicate information from the point of the throw to the catcher. For example, all throwable objects contain information about the contents of the stack of activation records at the point of the throw: a stack trace. A stack trace can be used to print an error message showing which method threw the exception, which method called it, and so on back through the stack. Classes derived from Throwable inherit a method printStackTrace() that can be used to print out this information.

Another thing all throwable objects have is a string field for storing a detailed error message. This field can be accessed using the getMessage() method (again, inherited from Throwable). There is no way to set this message except from the constructor, so a constructor for the OutOfGas class must be defined:

```
public class OutOfGas extends Exception {
    public OutOfGas(String details) {
        super(details);
    }
}
```

This uses a bit of Java not seen before: the keyword super. This particular use of super is a call of the constructor for the superclass (Exception) that takes a String parameter. This initializes all the inherited parts of the OutOfGas object, just like for new Exception(details). In particular, it uses the string details as the value that will be returned by the getMessage() method.

A number of things about Java constructors have been ignored so far. All constructors (except in the root class Object) begin with a call to another constructor, either another constructor of the same class or one of the constructors of the base class. If a constructor does not start with such a call, Java supplies a call to the zero-parameter constructor for the base class, super(), automatically. This insures that all inherited fields are initialized by the constructors for the superclasses that defined those fields. Another thing about constructors that has been ignored is that all classes have at least one constructor. If one is not defined, Java includes a zero-parameter constructor automatically. So the original, skimpy definition of OutOfGas is actually equivalent to this one:

```
public class OutOfGas extends Exception {
    public OutOfGas() {
        super();
    }
}
```

That is, it contained an implicit zero-parameter constructor, which implicitly called the zero-parameter constructor of the superclass.¹

Getting back to exceptions, with the necessary constructor, a program can place a detailed error message in the exception object when it is created. This error message is carried along inside the exception from the thrower to the catcher:

```
try {
    throw new OutOfGas("You have run out of gas.");
}
catch (OutOfGas e) {
    System.out.println(e.getMessage());
}
```

Placing a detailed error-message string in an exception is easy, since almost everything is inherited from Throwable. It is only slightly harder to include other information as well. All that is needed is an additional field in the exception class, an additional parameter for the constructor, and an additional accessor method. Here, an integer field is added to the OutOfGas exception:

```
public class OutOfGas extends Exception {
    private int miles;
    public OutOfGas(String details, int m) {
        super(details);
        miles = m;
    }
    public int getMiles() {
        return miles;
    }
}
```

This exception class can now carry both a detailed message string and an integer from the thrower to the catcher.

```
try {
    throw new OutOfGas("You have run out of gas.", 19);
}
catch (OutOfGas e) {
    System.out.println(e.getMessage());
    System.out.println("Odometer: " + e.getMiles());
}
```

The previous example illustrates the mechanics of creating, throwing, and catching custom exceptions. It does not, however, illustrate the usefulness of custom exceptions. There is no point to a try statement that does nothing but throw an exception and then catch it. The benefits are more clear when the throw is not in the same method as the catch.

### 17.5 Checked Exceptions

Here is a method that throws the OutOfGas exception and does not catch it:

```
void z() {
    throw new OutOfGas("You have run out of gas.", 19);
}
```

As it stands, this method will not be accepted by a Java compiler. The error message from the compiler will be something like this: "The exception OutOfGas is not handled."

Why is the Java language system complaining now about something it did not complain about before? Several example methods have thrown exceptions they do not catch. The main method from the example in the introduction to this chapter can throw a variety of exceptions—ArithmeticException and ArrayIndexOutOfBoundsException, among others—and although these are not caught, the language system still allows this program to compile and run. Why is it now insisting that z must handle the exception it throws?

It turns out that Java distinguishes between two kinds of exceptions: checked exceptions and unchecked exceptions. Unchecked exceptions classes are RuntimeException and its subclasses, and Error and its subclasses. All other exceptions classes are checked; typically, checked exceptions are subclasses of Exception that are not derived through RuntimeException. This illustration shows where the checked exceptions occur in the hierarchy of exception classes:

![](img/59c71329d91531d37012d04b9ebf1704_351_0.png)

A method that can get a checked exception is not permitted to ignore it. It must either catch the checked exception or declare that it does not catch it. You have already seen how to catch an exception: put the code that can throw it inside a try statement with a catch part for that exception type. Alternatively, a method may declare that it does not catch the exception. This is done using a throws clause.

```
void z() throws OutOfGas {
    throw new OutOfGas("You have run out of gas.", 19);
}
```

A throws clause lists one or more exception types, separated by commas. The method z always throws an OutOfGas exception. In general, however, the throws clause should not be taken to mean that the method actually does throw the given exceptions. A method is permitted, not required, to throw the checked exceptions declared in its throws clause.

Every checked exception that a method might throw must be listed in the throws clause, even if the exception is thrown indirectly, by calling another method that throws and does not catch it. Consider this method f:

```
void f() {
    try {
        g();
    }
    catch (OutOfGas e) {
        System.out.println(e.getMessage());
        System.out.println("Odometer: " + e.getMiles());
    }
}
```

This f calls a method g. Suppose that g calls h, and h calls i, and so on, so that at runtime there is a stack of activation records like this:



![](img/59c71329d91531d37012d04b9ebf1704_352_0.png)

那个最终的方法 z 是已经定义的那个。它抛出一个 OutOfGas 异常。它在其 throws 子句中这么说。如果 y 不捕获该异常，它也必须声明抛出 OutOfGas。同样的情况适用于 y 的调用者，以及它的调用者，依此类推。如果 z 抛出的异常在 f 中的 try 语句之前未被捕获，那么从 z 到 g 的每个方法都必须声明抛出 OutOfGas。

Java 编译器会进行测试，以确保方法中可能抛出的所有受检异常要么在那里被捕获，要么在该方法的 throws 子句中声明。如果方法未通过此测试，编译器会输出一条错误消息：“The exception OutOfGas is not handled”或类似内容。这些错误消息非常有用。它们会提醒程序员可能发生但可能已被遗忘的异常。程序员必须决定处理异常的正确方式是捕获它，还是将其添加到 throws 子句中。（编译器无法判断应推荐哪种解决方案，这就是为什么此错误消息通常比较模糊。）一旦所有 throws 子句都正确，它们就有助于使程序更易读。它们就像文档，解释调用给定方法可能导致哪些异常。只不过，与普通注释不同，它们的正确性由编译器保证。

既然受检异常提供了这种额外编译时检查的好处，为什么还会有未受检异常呢？原因是，虽然异常检查有好处，但它也给程序员增加了额外负担。有时这种负担明显大于好处。作为一个明确应该是未受检的异常示例，请考虑 OutOfMemoryError。很少有程序尝试捕获它，但几乎所有方法都可能（原则上）抛出它，因为几乎所有方法都会执行需要内存分配的操作。如果 OutOfMemoryError 是受检异常，那它只会是个麻烦。编译器会强制程序员将其放在几乎每个方法的 throws 子句中。这不会让程序比以前更易理解，也不会更可能正确。一般来说，如果一个异常在大多数方法中抛出，但在少数方法中捕获，那么整个异常检查机制就没有帮助。在 Java 中，所有自动生成的异常都是未受检的。这些通常是许多不同方法都可能生成、但很少会被捕获的异常类型，例如 OutOfMemoryError。自定义异常也可以是未受检的。这种情况发生在异常类派生自 Error 或直接派生自 Throwable，而不是派生自 Exception 时。简而言之，受检异常在 Java 中是可选的。你永远不会被强制使用受检异常或为方法编写 throws 子句。（好吧，几乎永远不会。API 的部分内容，包括支持文件 I/O 的标准类，会抛出受检异常。）但异常检查是有好处的，你应该考虑为自定义异常使用它。使用得当，它可以使程序更易读、更可能正确。要使用受检异常，你只需编写自定义异常类，使其扩展 Exception。

### 17.6 错误处理

使用异常只是程序中处理错误条件的一种方式。本节将呈现一个较长的示例，并考虑几种不同的处理类特定错误的方法。让我们从下面这个简单整数栈类开始。这基本上与第 15 章中的字符串栈相同。

```
/**
 * An IntStack is an object that holds a stack of ints.
 */
public class IntStack {
 private Node top = null; // The top Node in the stack

 /**
  * Test whether this stack has more elements.
  * @return true if this stack is not empty
  */
 public boolean hasMore() {
 return (top != null);
 }

 /**
  * Pop the top int from this stack and return it. This
  * should be called only if the stack is not empty.
  * @return the popped int
  */
 public int pop() {
     Node n = top;
     top = n.getLink();
     return n.getData();
 }

 /**
  * Push an int on top of this stack.
  * @param data the String to add
  */
 public void push(int data) {
     top = new Node(data, top);
 }
}
```

一如既往，使用 IntStack 时可能出错的事情有很多。调用 hasMore 时，系统可能没有足够空间存放激活记录。在 push 方法中尝试分配新 Node 时，可能没有足够的内存空间存放对象。在尝试动态加载 Node 类时，可能根本找不到其定义。此类错误可能出现在每个程序中，并由语言系统以统一的方式处理；它会自动抛出派生自 Error 的异常，例如 StackOverflowError、OutOfMemoryError 或 NoClassDefFoundError。如前所述，很少有程序尝试捕获并从这类错误中恢复。

IntStack 特有的问题也可能出错：客户端可能在栈为空时尝试弹出栈。处理此类类特定错误条件有多种方法。下面概述了其中几种，最后介绍使用异常的方法。

### 仅前置条件

IntStack 展示了一种非常合理的方法。它根本不处理错误，而是记录每个方法的前置条件——即调用方法时必须为真的条件，以避免错误。pop 方法的文档说明：“这应该仅在栈不为空时调用。”一个想要弹出但不确定栈是否为空的程序，必须在弹出前进行检查。

```
if (s.hasMore()) x = s.pop();
else ...
```

实际上，仅前置条件的技术将确保错误条件不发生的责任留给了调用者。²

如果调用者出错并在栈为空时调用 pop，IntStack 类会表现出不理想的行为。请考虑这段代码：

```
IntStack s = new IntStack();
s.push(1);
s.pop();
s.pop();
```

当栈为空时进行的最终 pop 调用会导致 NullPointerException。（查看 pop 的代码。你看到它为什么抛出这个异常了吗？）如果程序不捕获 NullPointerException，结果对用户来说是一条有指导意义的错误消息——它只谈论空指针，而不谈论空栈。如果程序捕获了 NullPointerException，它依赖于 IntStack 行为中未记录的部分。使用数组而不是链表实现的 IntStack，在弹出空栈时几乎肯定会生成不同的异常。

### 全定义

错误处理的另一种方法是为每种条件定义“正常”行为。IntStack 没有说明在弹出空栈时的行为是什么。如果将 pop 方法更改为在这种情况下安全地返回某个固定值，会怎样呢？可以通过声明弹出空栈的结果是整数零，来将问题定义掉：

```
/**
 * Pop the top int from this stack and return it.
 * If the stack is empty we return 0 and leave the
 * stack empty.
 * @return the popped int or 0 if the stack is empty
 */
public int pop() {
    Node n = top;
    if (n == null) return 0;
    top = n.getLink();
    return n.getData();
}
```

这种方法有时在各种语言和 API 的逐字符文件 I/O 中使用。如果已经在文件末尾，尝试从文件读取一个字符的结果应该是什么？在 C 的标准 API 中，fgetc 函数在遇到文件末尾或发生其他文件错误时，返回特殊字符 EOF。这是一种实用的方法，因为大多数逐字符读取器会立即根据返回的字符值进行分支。使用特殊的 EOF 字符，它们可以同时处理文件结束条件。

这种全定义方法的另一个常见示例是 IEEE 浮点运算标准。尝试将 0.0 除以 0.0 的结果应该是什么？IEEE 标准将一个特殊值定义为结果——非数字，通常缩写为 NaN。许多微处理器实现了此标准。Java 语言规范要求这样做。在 Java 中，整数除以零会导致 ArithmeticException。但 0.0 / 0.0 不会导致异常，而是产生一个特殊的浮点值，打印出来为 NaN。

全定义在某些情况下可能是一种有用的技术，但对于 IntStack 来说，这可能不是一种好的方法。如果客户端弹出的次数多于压入的次数，很可能存在一个应立即捕获的严重问题。所提议的全定义将掩盖问题，使程序更难调试。

### 致命错误

与全定义方法处于另一极端的是，任何检测到错误条件的方法都可以打印错误消息并终止程序：

```
/**
 * Pop the top int from this stack and return it.
 * This should be called only if the stack is
 * not empty. If called when the stack is empty,
 * we print an error message and exit the program.
 * @return the popped int
 */
public int pop() {
    Node n = top;
    if (n == null) {
        System.out.println("Popping an empty stack!");
        System.exit(-1);
    }
    top = n.getLink();
    return n.getData();
}
```

如你所见，这包括注释的前置条件。但与仅前置条件的方法不同，如果前置条件不满足，它会采取果断行动。这确实会在检测到错误时立即引起注意。但这种方法是



通常并不好，尤其是在面向对象语言中。面向对象风格期望对象具有局部效果。调用方法应该让对象对自身做些什么。终止整个程序是你能得到的最非本地的效果之一。（事实上，如果程序作为小应用程序运行，Java语言系统可能根本不允许它以这种方式关闭。System.exit调用不保证关闭Java虚拟机。它会尝试这样做，但如果这种退出方式被拒绝，它会抛出SecurityException。）

致命错误方法是一种不灵活的错误处理方式。每个客户端可能希望以自己的方式处理错误，有些通过简单终止，有些通过清理后再终止，有些通过忽略错误并继续，还有些通过修复错误并继续。如果一个类采用致命错误方法，它只允许其中一种选项。

### 错误标记

处理错误的常见方法是让识别出错误的方法以某种方式标记它。该方法可能返回一个特殊值来指示错误，就像C标准API中的内存分配所做的那样。此示例分配一块内存，然后测试分配是否失败：

```
char *p = (char *) malloc(n);
if (p == NULL) ...
```

当然，这种技术只有在返回类型中存在某些可以保留用于信号错误的值时才可行，比如NULL指针。对于pop来说无法做到这一点，因为任何整数都可能是正确pop调用的结果。或者，该方法可能设置一个全局标志，就像C标准API中的全局值errno一样。此示例将x的y次方，然后检查此过程中是否出现错误：

```
errno = 0;
z = pow(x,y);
if (errno) ...
```

另一种变体是让方法以一种可以通过另一个方法调用来检查的方式记录错误。标准C API中的文件错误通常是这样工作的。此示例将字符串s逐个字符写入文件f，然后检查是否出现错误：

```
while (c=*s++) putc(c,f);
if (ferror(f)) ...
```

这些示例表面上不同，但有一个重要的共同点：调用者必须在调用后（或一系列调用后）执行显式检查，以查看是否发生了错误。可以通过向IntStack类添加一个私有错误字段，为整数栈实现类似的东西。新版本的pop在尝试弹出空栈时设置标志。它还需要一个方法来测试标志，以及（为了支持错误恢复）一个方法来重置它。

```
/**
 * Pop the top int from this stack and return it. This
 * should be called only if the stack is not empty. If
 * called when the stack is empty, we set the error flag
 * and return an undefined value.
 * @return the popped int if stack not empty
 */
public int pop() {
    Node n = top;
    if (n == null) {
        error = true;
        return 0;
    }
    top = n.getLink();
    return n.getData();
}
```

```
/**
 * Return the error flag for this stack. The error
 * flag is set true if an empty stack is ever popped.
 * It can be reset to false by calling resetError().
 * @return the error flag
 */
public boolean getError() {
    return error;
}
```

```
/**
 * Reset the error flag. We set it to false.
 */
public void resetError() {
    error = false;
}
```

这种错误处理方式的主要缺点是调用者必须显式检查错误。为了看看这是什么样子，让我们看看客户端的一个示例。

栈机是一种从栈中获取操作数并将结果返回到栈的计算引擎。使用栈机s，计算c = a+b如下所示：

```
s.push(a);
s.push(b);
s.add();
c = s.pop();
```

（顺便说一句，Java虚拟机是一个栈机，如第4章所述。）这里有一个名为StackMachine的类，它扩展了IntStack。这个栈机知道如何进行加法、减法、乘法和除法。

```
/**
* A stack machine for simple integer arithmetic.
*/
public class StackMachine extends IntStack {
/**
* Pop the two top integers from the stack, add
* them, and push their integer sum. There
* should be at least two integers on the stack
* when we are called. If not, we leave the stack
* empty and set the error flag.
*/
public void add() {
    int i = pop();
    int j = pop();
    if (getError()) return;
    push(i + j);
}

/**
* Pop the two top integers from the stack, divide
* them, and push their integer quotient. There
* should be at least two integers on the stack
* when we are called. If not, we leave the stack
* empty and set the error flag.
*/
public void divide() {
    int i = pop();
    int j = pop();
    if (getError()) return;
    push(i / j);
}

/**
* Pop the two top integers from the stack, multiply
* them, and push their integer product. There
* should be at least two integers on the stack
* when we are called. If not, we leave the stack
* empty and set the error flag.
*/
```

```
public void multiply() {
    int i = pop();
    int j = pop();
    if (getError()) return;
    push(i * j);
}
```

```
/**
 * Pop the two top integers from the stack, subtract
 * the second from the first, and push their integer
 * difference. There should be at least two
 * integers on the stack when we are called. If not,
 * we leave the stack empty and set the error flag.
 */
public void subtract() {
    int i = pop();
    int j = pop();
    if (getError()) return;
    push(i - j);
}
```

这个栈机中的方法利用了IntStack实现的错误标记。它们在从栈中弹出两个操作数后检查空栈错误。（请注意，第一次弹出后不需要检查，因为继续进行第二次弹出没有害处，第二次弹出会保持错误标志设置。）如果有错误，这些方法会跳过执行计算并将结果压入栈的最后一步。这很重要，有两个原因。它避免了使用虚假操作数继续计算而导致的虚假错误。例如，它避免了在栈为空时完成除法操作而导致的除以零错误。它还避免将虚假整数结果压入栈中。

当然，检查错误标志有运行时开销。通常，真正昂贵的部分是错误标志可能需要反复检查。add方法的调用者也可能正处于如果出错应中止的计算中，因此它也可能需要检查标志。它的调用者也可能需要检查标志，以此类推。这会使程序变得杂乱，如果你做练习2，你就会看到。

### 抛出异常

最后但同样重要的是，一个类可以通过抛出自定义异常来处理错误。这里是pop方法的一个实现，它抛出自己的受检异常，称为EmptyStack：

```java
/**
 * Pop the top int from this stack and return it.
 * @return the popped int
 * @throws EmptyStack if stack is empty
 */
public int pop() throws EmptyStack {
    Node n = top;
    if (n == null) throw new EmptyStack();
    top = n.getLink();
    return n.getData();
}
```

这使我们能够简化StackMachine中的客户端代码，因为不需要显式错误检查。

```java
public class StackMachine extends IntStack {
    /**
     * Pop the two top integers from the stack, add
     * them, and push their integer sum.
     * @throws EmptyStack if stack runs out
     */
    public void add() throws EmptyStack {
        int i = pop();
        int j = pop();
        push(i + j);
    }
}
```

```java
/**
 * Pop the two top integers from the stack, divide
 * them, and push their integer quotient.
 * @throws EmptyStack if stack runs out
 */
public void divide() throws EmptyStack {
    int i = pop();
    int j = pop();
    push(i / j);
}
```

```java
/**
 * Pop the two top integers from the stack, multiply
 * them, and push their integer product.
 * @throws EmptyStack if stack runs out
 */
public void multiply() throws EmptyStack {
    int i = pop();
    int j = pop();
    push(i * j);
}
```





/**
 * Pop the two top integers from the stack, subtract
 * the second from the first, and push their integer
 * difference.
 * @throws EmptyStack if stack runs out
 */
public void subtract() throws EmptyStack {
    int i = pop();
    int j = pop();
    push(i - j);
}

抛出异常的方法解决了其他错误处理方法的一些问题。与仅使用前置条件的方法不同，如果程序不处理错误，它会提供一条合理的错误消息。EmptyStack 类甚至可以像这样定义带有详细错误消息：

```
public class EmptyStack extends Exception {
    public EmptyStack() {
        super("Trying to pop an empty stack.");
    }
}
```

这样，如果错误未被捕获，至少用户看到的内容比 NullPointerException 更有意义。

与仅使用前置条件的方法不同，抛出异常的方法不会暴露不需要的实现细节。基于数组的 IntStack 实现仍然可以抛出相同的异常。与全定义方法不同，抛出异常会立即捕获错误。与错误标志方法不同，它不要求调用者显式检查错误。与致命错误方法不同，它仍然为调用者保留了灵活性。调用者可以决定是否处理异常。对于 add、subtract、multiply 和 divide 等客户端方法，如果发生错误，它们希望立即终止计算，异常处理效果非常好。异常的默认行为——终止方法并将异常传回给调用者——正是这些方法所想要的。但如果客户端方法想要采取不同的操作，可以通过捕获异常来实现。

这并不是说异常是每种错误处理问题的最佳解决方案。一如既往，由程序员为每种情况选择最佳技术。但异常是你工具箱中重要的一种技术。许多现代高级语言都提供异常。PL/I 是第一个广泛使用的包含异常处理的语言。其他带有异常处理的语言包括 C++、Ada 和 ML。

### 17.7 Finally

`try` 语句语法的最后一部分是可选的 `finally` 块。如承诺，以下是 `try` 语句的完整语法：

```
<try-statement> ::= <try-part> <catch-parts>
                      | <try-part> <catch-parts> <finally-part>
                      | <try-part> <finally-part>
<try-part>      ::= try <compound-statement>
<catch-parts>   ::= <catch-part> <catch-parts> | <catch-part>
<catch-part>    ::= catch (<type> <variable-name>) <compound-statement>
<finally-part>  ::= finally <compound-statement>
```

如果 `<try-part>` 在未收到异常的情况下完成，则执行 `<finally-part>`。如果 `<try-part>` 抛出被某个 `<catch-part>` 捕获的异常，则执行 `<finally-part>`（在 `<catch-part>` 之后）。如果 `<try-part>` 抛出未被任何 `<catch-part>` 捕获的异常，则执行 `<finally-part>`（在语句以未捕获异常终止之前）。简而言之，无论发生什么其他情况，当 `<try-statement>` 完成时，`<finally-part>` 总是会被执行。

`finally` 块用于清理操作：即 `try` 语句结束时绝对必须执行的代码。假设你想打开一个文件，对其进行操作，然后关闭它。你可能会编写一系列方法调用，如下所示：

```
file.open();
workWith(file);
file.close();
```

（这些不是真正的 Java API 调用。）假设 `workWith` 方法内部出了问题，因此它抛出一个异常（且不捕获它）。那么最后一条语句 `file.close()` 将永远不会被执行。这可能是一个严重问题。为了绝对保证文件被关闭，你会使用带有 `finally` 子句的 `try` 块，如下所示：

```
file.open();
try {
  workWith(file);
} finally {
  file.close();
}
```

通常，`finally` 块与 `catch` 块结合使用，如下所示：

```
System.out.print("*1");
try {
    System.out.print("*2");
    if (true) throw new Exception();
    System.out.print("*3");
}
catch (Exception e) {
    System.out.print("*4");
}
finally {
    System.out.print("*5");
}
System.out.println("*6");
```

上面的代码片段打印行 "12456"。本应打印 3 的语句因异常而未执行。（`if (true)` 是必要的，以便 Java 编译此片段而不抱怨不可达代码。）如果将语句 `throw new Exception()` 改为 `throw new Throwable()` 会发生什么？（在继续阅读前，看看你能否自己想出来。）如果抛出的异常是 `Throwable` 类，它仍然不会因异常而打印 3。它不会打印 4，因为异常未被捕获。它会打印 5，因为 finally 块总是执行。它不会打印 6。由于异常未被捕获，try 语句之后的语句不会被执行。整个片段的效果是打印 "125"，然后以异常终止。

### 17.8 结论——告别 Java

本章展示了 Java 中的 `try` 和 `throw` 语句。它探讨了一些示例，展示了如何使用受检异常和未受检异常进行错误处理。这是 Java 入门的结束。

Java 当前是一门流行的语言。有大量书籍、课程和在线教程可帮助你深入了解它。以下是跳过的 Java 部分列表：

- 基础——跳过了 Java 的一些原始类型——byte、short、long 和 float。还跳过了某些 Java 语句类型。只展示了 while 循环，但 Java 拥有完整的 C 类循环结构集合：do 循环和 for 循环，带有 break 和 continue 语句。Java 没有 goto 语句，但有可以作为 break 或 continue 目标的标签。对于条件执行，只讨论了 if 语句，但 Java 还有一个 C 类的 switch 语句用于多路分支。还有一个 `assert` 语句用于在运行时检查程序断言。

- 改进——Java 允许在任何作用域内定义“内部类”：在其他类内部、在代码块中，甚至在表达式中。这对于创建仅在单个作用域中使用的类非常有用。我们只是简要地了解了 Java 泛型；关于它们还有很多要学习。内部类和泛型并非 Java 原始设计的一部分，而是后来主要响应广泛需求而添加的。

- 包——在 Java 中，协作类通常被分组到称为包的标记命名空间中。字段和方法的默认可见性称为 _包访问权_。如果未指定 `public`、`private` 或 `protected`，则字段或方法对同一包中的所有其他类可见。整个 Java 应用程序可以编写在单个包中（如本示例所示），但大多数重要的 Java 程序使用多个包。Java API 包含许多独立的包。

- 线程——Java 支持 _并发程序_，即包含同时运行的多个线程的程序。API 包含创建和管理多个线程的方法。语言本身包含线程可用于同步其操作的结构。

- API——Java 是一门相当小的语言，拥有非常庞大的 API。API 包含容器类（堆栈、队列、哈希表等）以及用于实现图形用户界面、2D 和 3D 图形、高级数学、网络和文件 I/O、加密和安全、远程方法调用以及与数据库和其他工具交互的类。

## 练习

练习 1 编写一个实现以下接口的类：

```
/**
 * An interface for iterators over the chars in a
 * string. It is expected that implementers will
 * have a constructor that takes a string
 * parameter--the string over which to iterate.
 */
public interface CharIter {
/**
 * Test whether there are more characters to go.
 * @return true if more chars (next can be called)
 */
boolean hasNext();
```





```
/**
 * Get the next char in the string. This should be
 * called only if there is a next char--see hasNext.
 * @return the next char
 */
char next();
}
```

编写一个方法来演示该类，使用它将测试字符串中的字符逐行打印出来。

接下来，编写一个类来实现用于遍历字符串中字符的这个备用接口：

```
/**
 * An interface for iterators over the chars in a
 * string. It is expected that implementers will have a
 * constructor that takes a string parameter--the string
 * over which to iterate.
 */
public interface ChariterX {
    /**
     * Get the next char in the string.
     * @return the next char
     * @throws IteratorExhausted if there is no next char
     */
    public char next() throws IteratorExhausted;
}
```

可以看出，此接口的工作方式不同。无法测试是否已到达字符串末尾，因此调用者预计会继续调用 next，直到出现 IteratorExhausted 异常。（您需要将 IteratorExhausted 类编写为受检异常。）编写一个方法来演示该类，使用它一次打印一个字符来输出测试字符串中的字符。您的测试方法应捕获并处理 IteratorExhausted 异常。

决定您最喜欢哪种迭代技术，并写一段文字为其辩护。

### 练习 2

以下两个 Java 类实现了一个简单的计算器，能够理解数值表达式语言。该语言允许数值常量；运算符 +、-、* 和 /；以及括号。计算器遵循正确的优先级和结合性。第一个类 CalcLexer 将包含表达式的字符串分成一系列标记。类 CalcParser 根据语法解析该标记序列。CalcParser 使用一种称为递归下降的解析风格，为语法中的每个非终结符号使用不同的方法。如果您查看方法 parseExpression、parseMulexp 和 parseRootexp，您将识别出类似于第 3 章中那些的 EBNF 语法产生式。CalcParser 不构建解析树，而是在解析过程中计算结果表达式的值。

以下是这两个类的代码。（此代码可在本书的网站上找到，http://www.webber-labs.com/mpl.html。）

```
/**
 * A CalcLexer provides a simple scanner for a CalcParser.
 * We hold the string being parsed, and the CalcParser
 * uses us to read the string as a sequence of tokens.
 */
public class CalcLexer {
    /**
     * The string being parsed, held in a StringTokenizer.
     */
    private java.util.StringTokenizer tokens;

    /**
     * The error message. This will be null if there
     * has been no error.
     */
    private String errorMessage = null;

    /**
     * The current token.
     */
    private int tokenChar;

    /**
     * If the current token is NUMBER_TOKEN, this is
     * the number in question.
     */
    private double tokenNum;

    /**
     * Non-character values for tokenChar. By choosing
     * negative values we are certain not to collide
     * with any char values stored in the int tokenChar.
     */
    public static final int NUMBER_TOKEN = -1;
    public static final int EOLN_TOKEN = -2;

/**
 * Constructor for a CalcLexer. Our parameter is the
 * string to be tokenized.
 * @param s the String to be tokenized
 */
public CalcLexer(String s) {
    // We use a StringTokenizer to tokenize the string.
    // Our delimiters are the operators, parens, and
    // white space. By making the third parameter true
    // we instruct the StringTokenizer to return those
    // delimiters as tokens.
    tokens = new java.util.StringTokenizer(
        s, "\t\n\r+-/*()", true);

    // Start by advancing to the first token. Note that
    // this may get an error, which would set our
    // errorMessage instead of setting tokenChar.
    advance();
}
```

```
/**
 * Advance to the next token. We don't return anything; the
 * caller must use nextToken() to see what that token is.
 */
public void advance() {
    // White space is returned as a token by our
    // StringTokenizer, but we will loop until something
    // other than white space has been found.
    while (true) {
        // If we're at the end, make it an EOLN_TOKEN.
        if (!tokens.hasMoreTokens()) {
            tokenChar = EOLN_TOKEN;
            return;
        }

        // Get a token--if it looks like a number,
        // make it a NUMBER_TOKEN.
        String s = tokens.nextToken();
char c1 = s.charAt(0);
if (s.length() > 1 || Character.isDigit(c1)) {
try {
tokenNum = Double.valueOf(s).doubleValue();
tokenChar = NUMBER_TOKEN;
}
catch (NumberFormatException x) {
errorMessage = "Illegal format for a number.";
}
return;
}
```

```
// Any other single character that is not
// white space is a token.

else if (!Character.isWhitespace(c1)) {
tokenChar = c1;
return;
}
}
```

```
/**
* Return our error message. This will be null if no
* error has occurred.
*
* @return error String or null if no error
*/
public String getErrorMessage() {
return errorMessage;
}
```

```
/**
* Return the value of a numeric token. This should only
* be called when nextToken() reports a NUMBER_TOKEN.
*
* @return the double value of the number
*/
public double getNum() {
return tokenNum;
}
```

```
/**
* Return the next token. Repeated calls will
* return the same token again; the caller should
* use advance() to advance to another token.
* @return the next token as an int
*/
public int nextToken() {
    return tokenChar;
}
```

/**
 * A CalcParser is a calculator that evaluates a String
 * containing a numeric expression. We handle numbers,
 * the operators +,-,*, and / with the usual precedence
 * and associativity, and parentheses.
 */
public class CalcParser {
    /**
     * We use a CalcLexer object to tokenize the input string.
     */
    private CalcLexer lexer;

    /**
     * Our error message or null if there has been no error.
     */
    private String errorMessage = null;

    /**
     * The result of evaluating the expression (if no error).
     */
    private double value;

    /**
     * Constructor for CalcParser. This actually does all the
     * work. We parse and evaluate the string from here. Our
     * caller should then use the getErrorMessage() method to
     * see if there has been an error and, if not, the
     * getValue() method to get the value we calculated.
     *
     * @param s the string to be parsed
     */
    public CalcParser(String s) {
        // First make a CalcLexer to hold the string. This
        // will get an error immediately if the first token
        // is bad, so check for that.

        lexer = new CalcLexer(s);
        errorMessage = lexer.getErrorMessage();
        if (errorMessage != null) return;

        // Now parse the expression and get the result.
        value = parseExpression();
        if (errorMessage != null) return;
        // After the expression we should be at the end of
        // the input.
        match(CalcLexer.EOLN_TOKEN);
        if (errorMessage != null) return;
    }

    /**
     * Get the error message or null if none.
     *
     * @return the error message or null
     */
    public String getErrorMessage() {
        return errorMessage;
    }

    /**
     * Get the value of the expression as a string. This should
     * only be called if getErrorMessage() returned null.
     *
     * @return the value of the expression as a String
     */
    public String getValue() {
        return Double.toString(value);
    }

    /**
     * Match a given token and advance to the next. This
     * utility is used by our parsing routines. If the given
     * token does not match lexer.nextToken(), we generate an
     * appropriate error message. Advancing to the next token
     * may also cause an error.
     *
     * @param token the token that must match
     */
    private void match(int token) {
        // First check that the current token matches the
        // one we were passed; if not, make an error.
        if (lexer.nextToken() != token) {
            if (token == CalcLexer.EOLN_TOKEN)
                errorMessage =
                    "Unexpected text after the expression.";
        else if (token == CalcLexer.NUMBER_TOKEN)



errorMessage = "Expected a number.";
else errorMessage =
"Expected a " + (char) token + ".";
return;
}
// Now advance to the next token.
lexer.advance();
errorMessage = lexer.getErrorMessage();
}

/**
* Parse an expression. If any error occurs we
* return immediately.
*
* @return the double value of the expression
* or garbage in case of errors.
*/
private double parseExpression() {
// <expression> :=
// <mulexp> { ('+' <mulexp>) | ('-' <mulexp>) }
double result = parseMulexp();
if (errorMessage != null) return result;
while (true) {
if (lexer.nextToken() == '+') {
match('+');
if (errorMessage != null) return result;
result += parseMulexp();
if (errorMessage != null) return result;
}
else if (lexer.nextToken() == '-') {
match('-');
if (errorMessage != null) return result;
result -= parseMulexp();
if (errorMessage != null) return result;
}
else return result;
}
}

/**
* Parse a mulexp, a subexpression at the precedence level
* of * and /. If any error occurs we return immediately.
*
* @return the double value of the mulexp or
* garbage in case of errors.
*/
private double parseMulexp() {
// <mulexp> :=
// <rootexp> { ('*' <rootexp>) | ('/' <rootexp>) }

double result = parseRootexp();
if (errorMessage != null) return result;

while (true) {
if (lexer.nextToken() == '*') {
match('*');
if (errorMessage != null) return result;
result *= parseRootexp();
if (errorMessage != null) return result;
}
else if (lexer.nextToken() == '/') {
match('/');
if (errorMessage != null) return result;
result /= parseRootexp();
if (errorMessage != null) return result;
}
else return result;
}
}

/**
 * Parse a rootexp, which is a constant or
 * parenthesized subexpression. If any error occurs
 * we return immediately.
 *
 * @return the double value of the rootexp or garbage
 * in case of errors
 */
private double parseRootexp() {
double result = 0.0;

// <rootexp> := '(' <expression> ')'

if (lexer.nextToken() == '(') {
match('(');
if (errorMessage != null) return result;
result = parseExpression();
if (errorMessage != null) return result;
match(')');
if (errorMessage != null) return result;
}

// <rootexp> ::= number

else if (lexer.nextToken() == CalcLexer.NUMBER_TOKEN) {
result = lexer.getNum();
if (errorMessage != null) return result;
match(CalcLexer.NUMBER_TOKEN);
if (errorMessage != null) return result;
}

else {
errorMessage =
"Expected a number or a parenthesis.";
}

return result;
}

虽然这个计算器可以工作，但使用异常处理会让它受益匪浅。如你在阅读代码时所见，它使用了错误标志技术。在许多地方，会先调用一个方法，然后事后检查是否发生了错误。

修改 CalcParser 和 CalcLexer，使它们通过抛出受检异常来在内部处理错误。要开始，创建一个名为 CalcError 的新类，它继承自 Exception。每当首次检测到错误时，修改代码使其抛出 new CalcError(message)，其中 message 是你想要使用的错误消息。不要更改 CalcParser 向其客户端展示的接口；CalcParser 的客户端不应接收 CalcError 异常，而应继续使用 CalcParser 的 getErrorMessage 方法来检查错误。但在内部，你应该能够消除 CalcParser 中对 errorMessage 实例变量的几乎所有其他引用，并且应该能够完全消除 CalcLexer 中的 errorMessage 实例变量。提示：程序因此应该变得明显更短、更简单。如果不是——如果它似乎变得更长、更复杂——那么你做错了什么。

你可以通过向 CalcParser 添加一个简单的 main 方法来测试你的 CalcParser 和 CalcLexer，例如：

```
public static void main(String[] args) {
    CalcParser p = new CalcParser(args[0]);
    if (p.getErrorMessage() == null)
        System.out.println(p.getValue());
    else System.out.println(p.getErrorMessage());
}
```

这将对命令行输入进行测试。例如，你可以输入命令 java CalcParser 1+2 并得到输出 3.0。（Unix 系统通常会预处理命令行输入，并对 (, )，和 * 等符号给予特殊处理。在这些系统上，你应该将传递给 CalcParser 的参数用引号括起来，如 java CalcParser "(1+2*3)"。）

你可能也有兴趣看到代码在图形用户界面中运行。类 CalcDemo（可在此书的网站上找到）可以作为应用程序或小程序运行。它允许你输入表达式并显示其值（或错误消息）。使用你的新版 CalcParser 和 CalcLexer，这应该继续工作，无需任何更改。

### 练习 3

修改上一练习中的 CalcParser 类。不要对表达式求值，而是让它生成一个包含在堆栈机上对表达式求值的命令的字符串。你应该能够使用与之前相同的 main 方法来测试它。例如，如果你输入命令 java CalcParser 1+2*3，输出应为一系列堆栈命令，如下所示：

```
push 1.0
push 2.0
push 3.0
multiply
add
```

另一方面，对于命令 java CalcParser (1+2)*3，它应打印如下序列：

```
push 1.0
push 2.0
add
push 3.0
multiply
```

你可以从原始的 CalcParser 和 CalcLexer 开始，也可以从你在上一练习中修改的版本开始，二选一即可。

### 练习 4

Java 中 try 语句的行为可能相当复杂，因为 try 块、catch 块和 finally 块都可能以不同的方式结束执行。对于以下每种情况，会发生什么？try 语句的哪些部分会被执行，执行顺序是什么，之后会立即发生什么？用 Java 编写简单的测试程序，以展示关于 finally 行为的以下问题的答案。对于每个部分，包括你的程序、其输出和你的结论。

- a. try 块正常完成，finally 块正常完成。
- b. try 块正常完成，finally 块通过抛出异常停止。
- c. try 块正常完成，finally 块通过执行显式 return 语句停止。
- d. try 块通过抛出未被捕获的异常停止，finally 块正常完成。
- e. try 块通过抛出未被捕获的异常停止，finally 块通过抛出不同的异常停止。
- f. try 块通过抛出未被捕获的异常停止，finally 块通过执行显式 return 语句停止。
- g. try 块通过抛出被捕获的异常停止，相关的 catch 块正常完成，finally 块正常完成。
- h. try 块通过抛出被捕获的异常停止，相关的 catch 块正常完成，finally 块通过抛出异常停止。
- i. try 块通过抛出被捕获的异常停止，相关的 catch 块正常完成，finally 块通过执行显式 return 语句停止。
- j. try 块通过抛出被捕获的异常停止，相关的 catch 块通过抛出不同的异常停止，finally 块正常完成。
- k. try 块通过抛出被捕获的异常停止，相关的 catch 块通过抛出不同的异常停止，finally 块通过抛出另一个不同的异常停止。
- l. try 块通过抛出被捕获的异常停止，相关的 catch 块通过抛出不同的异常停止，finally 块通过执行显式 return 语句停止。
- m. try 块通过抛出被捕获的异常停止，相关的 catch 块通过执行显式 return 语句停止，finally 块正常完成。
- n. try 块通过抛出被捕获的异常停止，相关的 catch 块通过执行显式 return 语句停止，finally 块通过抛出不同的异常停止。
- o. try 块通过抛出被捕获的异常停止，相关的 catch 块通过执行显式 return 语句停止，并



finally 块通过执行显式 `return` 语句停止，返回一个不同的值。

- p. try 块通过执行显式 `return` 语句停止，finally 块正常完成。

- q. try 块通过执行显式 `return` 语句停止，finally 块通过抛出异常停止。

- r. try 块通过执行显式 `return` 语句停止，finally 块通过执行显式 `return` 语句停止，返回一个不同的值。

## 进一步阅读

Java 中的 throws 子句是编程语言的一个灰色地带，介于源代码和文档之间。它实际上什么也不做，也不会告诉语言系统任何它本来就能推断出来的东西。它就像文档，只不过语言系统会对其进行验证，并将其要求强制执行到方法的调用者上。

本章提到了方法前置条件的概念。前置条件可以用同样的眼光来看待。想象一种带有前置条件子句的语言，类似于 throws 子句。语言系统在多大程度上可以验证给定的前置条件足以确保方法正确工作？语言系统在多大程度上可以强制要求所有调用者都保证前置条件？这类问题属于程序注解活跃研究领域的一部分。有一种名为 JML 的、针对 Java 的发人深省的程序注解语言，你可以在 JML 主页上阅读相关内容：

> “Java 建模语言（JML）。”在线地址 http://www.eecs.ucdavis.edu/~leavens/JML。

该网站提供了许多 JML 资源的链接。

## 第 18 章 参数

### 18.1 简介

自第 5 章（第一个 ML 章节）以来，你一直在阅读示例并做涉及调用函数或方法并向其传递参数的练习。现在是时候更仔细地审视这一熟悉的操作了。参数究竟是如何从调用者传递给被调用者的？本章将探讨七种不同的方法，并比较它们的代价和风险。

首先，一些基本术语。以下是一种类 Java 语言中的方法定义和调用，关键部分已标注：

```
int plus(int a, int b) {
    return a+b;
}
int x = plus(1, 2);
```

重要的是要区分实际参数（即调用点传递的参数）和形式参数（即被调用方法中与实际参数对应的变量）。¹

本章将使用 method 一词而非 function，并且大多数示例将使用类 Java 语法。真正的 Java 无法说明不同语言中使用的多种参数传递机制。事实上，它只实现了一种。因此请注意，本章中大多数示例都是虚构的。

### 18.2 对应关系

在探讨参数传递机制之前，必须先处理一个初步问题：语言如何决定哪些形式参数与哪些实际参数对应？在最简单的情况下，如 ML、Java 和 Prolog 中，实际参数与形式参数之间的对应关系由它们在参数列表中的位置决定。大多数编程语言使用这种位置参数，但有些语言提供了额外的参数传递功能。例如，Ada 允许像这样使用关键字参数：

```
DIVIDE (DIVIDEND => X, DIVISOR => Y) ;
```

对名为 DIVIDE 的 Ada 过程的此次调用传递了两个实际参数 X 和 Y。它将实际参数 X 匹配到名为 DIVIDEND 的形式参数，将实际参数 Y 匹配到名为 DIVISOR 的形式参数，而不考虑这些形式参数在 DIVIDE 定义中出现的顺序。调用过程时，程序员不必记住它期望参数的顺序；相反，程序员可以使用形式参数的名称来明确对应关系。（当然，Ada 编译器会在编译时解析对应关系，因此使用关键字参数没有额外的运行时开销。）其他支持关键字参数的语言包括 Common Lisp、Dylan、Python 以及较新的 Fortran 方言。这些语言也支持位置参数，并允许两种风格混合；列表中的前几个参数可以是位置参数，其余的可以是关键字参数。

某些语言提供的另一种参数传递功能是声明带有默认值的可选参数的方法。函数的形式参数列表可以包含默认值，以便在未提供相应实际参数时使用。这提供了一种非常简洁的方式来编写某些类型的重载函数定义。例如，考虑如下 C++ 定义：

```
int f(int a=1, int b=2, int c=3) {
    function body
}
```

有了这个定义，调用者可以提供零个、一个、两个或三个实际参数。提供的实际参数按顺序与形式参数匹配。任何未与实际参数匹配的形式参数都将改用其默认值进行初始化。实际上，C++ 将上述定义视为以下四个重载定义的集合：

```
int f(); {f(1,2,3);}
int f(int a) {f(a,2,3);}
int f(int a, int b) {f(a,b,3);}
int f(int a, int b, int c) {
    function body
}
```

少数语言（包括 C、C++ 以及大多数脚本语言，如 JavaScript、Python 和 Perl）允许任意长度的实际参数列表。例如，在 C 中，省略号可以作为形式参数列表的最后一项出现。C 的 printf 库函数（它接受一个格式字符串，后跟任意数量的其他参数）将声明如下：

```
int printf(char *format, ...) {
    function body
}
```

函数体必须使用 C 库例程来访问其他实际参数。当然，这是 C 静态类型检查的一个薄弱环节，因为其他参数的类型无法进行静态检查。

### 18.3 按值传递

本章将探讨的第一种参数传递机制也是最常见的一种——按值传递参数。

对于按值传递参数，形式参数就像被调用方法激活记录中的局部变量，但有一个重要区别：它在被调用方法开始执行之前，使用相应实际参数的值进行初始化。

按值机制是最简单的。它是真正的 Java 中唯一使用的机制。实际参数仅用于初始化相应的形式参数。之后，被调用方法可以对形式参数做任何它想做的事情，而实际参数不受影响。例如：

```
int plus(int a, int b) {
    a += b;
    return a;
}
void f() {
    int x = 3;
    int y = 4;
    int z = plus(x, y);
}
```

在这段 Java 代码中，当方法 f 调用方法 plus 时，f 的变量 x 和 y 的值用于初始化 plus 的变量 a 和 b。当 plus 方法开始执行时，激活记录如下所示：

![](img/59c71329d91531d37012d04b9ebf1704_381_0.png)

plus 的赋值 a += b 仅更改其自身的形式参数 a，而不更改 f 中作为调用时相应实际参数的变量 x。

当按值传递参数时，对形式参数的更改不会影响相应的实际参数。但这并不意味着被调用方法无法对调用者可见地进行任何更改。考虑上一章中的 ConsCell 类，添加以下方法：

```
/**
 * Mutator for the head field of this ConsCell.
 * @param h the new int for our head
 */
public void setHead(int h) {
    head = h;
}
```

方法 setHead 是一个修改器（mutator），即更改字段值的方法。

现在考虑方法 f：

```
void f() {
    ConsCell x = new ConsCell(0,null);
    alter(3,x);
}

void alter(int newHead, ConsCell c) {
    c.setHead(newHead);
    c = null;
}
```

如你所见，方法 f 创建一个 ConsCell 对象并将其引用传递给方法 alter。当 alter 开始执行时，激活记录如下所示：

![](img/59c71329d91531d37012d04b9ebf1704_382_0.png)

如插图所示，形式参数 c 是实际参数 x 的副本。这并不意味着存在 ConsCell 对象的副本——仅表示引用 c 是引用 x 的副本，因此两者都引用同一个对象。现在，当 alter 的第一条语句执行时，它会调用该对象的 setHead 方法。该对象的 head 变为 3。该更改对调用者可见。当 alter 返回时，f 的变量 x 引用的对象将具有新的 head 值。另一方面，当 alter 的第二条语句执行时，它将 c 改为



null。这对对象或实际参数 x 都没有影响。当 alter 准备返回时，情况如下：

![](img/59c71329d91531d37012d04b9ebf1704_383_0.png)

一般来说，当 Java 方法接收引用类型的参数时，它对对象所做的任何更改（例如 c.setHead(3)）对方法的调用者可见，而它对引用所做的任何更改（例如 c = null）纯属局部。另一种只有按值传递参数的语言是 C。C 程序员经常使用同样的技巧来实现非局部效果。如果 C 函数需要能够更改调用者可见的变量，则会传递指向该变量的指针。

当参数按值传递时，实际参数可以是任何产生适合初始化相应形式参数的 rvalue 的表达式。它不必是简单变量。它可以是常量（如 c.setHead(3)）、算术表达式（如 c.setHead(1+2)），或另一个方法调用返回的值（如 c.setHead(x.getHead())）。这似乎显而易见，但在此指出是因为这不适用于接下来的几种参数传递方法。

### 18.4 按结果传递

按结果传递的参数在某种意义上是按值传递参数的精确相反。

对于按结果传递参数，形式参数就像被调用方法的激活记录中的局部变量一样——它是未初始化的。在被调用方法执行完毕后，形式参数的最终值会被赋给相应的实际参数。

请注意，实际参数不会被求值，只会被赋值。没有信息从调用者传递给被调用方法。按结果传递参数仅在相反方向工作，即从被调用方法向调用者传递信息。下面是一个示例，使用类似 Java 的语言，但带有一个虚构的 by-result 关键字。（未另行声明的参数默认按值传递，如同普通 Java。）

```java
void plus(int a, int b, by-result int c) {
    c = a + b;
}
void f() {
    int x = 3;
    int y = 4;
    int z;
    plus(x, y, z);
}
```

在此示例中，方法 f 调用方法 plus。第三个参数按结果传递。这意味着实际参数 z 在调用前不需要初始化，因为其值永远不会被读取。当 plus 开始时，其形式参数 c 是未初始化的：

![](img/59c71329d91531d37012d04b9ebf1704_384_0.png)

当 plus 准备返回时，其形式参数 c 已被赋值。这对相应的实际参数 z 没有立即影响：

![](img/59c71329d91531d37012d04b9ebf1704_385_0.png)

只有当 plus 实际返回时，c 的最终值才会自动复制到 z：

![](img/59c71329d91531d37012d04b9ebf1704_385_1.png)

要使用按结果传递参数，实际参数必须是可以被赋值的东西，例如变量，而不是常量。事实上，实际参数必须是一个具有 lvalue 的表达式——即可以出现在赋值语句左侧的东西，如第 13 章所讨论。

按结果传递参数有时也被称为 copy-out，原因显而易见。支持纯按结果传递参数的语言相对较少。Algol W 是其中之一。Ada 语言系统有时也使用按结果传递机制。

### 18.5 按值-结果传递

你已经看到按值参数用于从调用者向被调用方法传递信息，也已经看到按结果参数用于在相反方向传递信息。那双向通信呢？

如果你想通过参数将一个值传入方法，并通过同一个参数传出一个不同的值，该怎么办？一种方法是按 _value-result_ 传递参数，这是按值和按结果的简单组合。如果你查看按值和按结果的描述，你会发现前者描述的是被调用方法开始执行前发生的事情，而后者描述的是执行完毕后发生的事情。如果将两者结合，就得到值-结果传递：

对于按值-结果传递参数，形式参数就像被调用方法激活记录中的局部变量。它在被调用方法开始执行前，使用相应实际参数的值进行初始化。然后，在被调用方法执行完毕后，形式参数的最终值会被赋给实际参数。

这种方法在调用方法时表现得像按值，在方法返回时表现得像按结果。因为（像按结果一样）它向实际参数赋值，因此需要实际参数是一个 lvalue。例如：

```java
void plus(int a, by-value-result int b) {
  b += a;
}
void f() {
  int x = 3;
  plus(4, x);
}
```

当 plus 被调用，但在开始执行前，激活记录如下所示：

![](img/59c71329d91531d37012d04b9ebf1704_386_0.png)

如插图所示，形式参数 b 已使用实际参数 x 的值进行初始化。当 plus 执行完毕但尚未返回时，其 b 的值已改变。但调用者的 x 值尚未改变：

![](img/59c71329d91531d37012d04b9ebf1704_387_0.png)

只有当方法实际返回时，形式参数的最终值才会复制回实际参数，如下所示：

![](img/59c71329d91531d37012d04b9ebf1704_387_1.png)

值-结果传递参数有时也被称为 copy-in/copy-out，原因显而易见。Ada 语言系统有时使用值-结果机制。

### 18.6 按引用传递

迄今所见的三种参数传递方法都需要将值复制到被调用方法的激活记录中，并从中复制出来。对于允许占用大量内存的值作为参数传递的语言来说，这可能是个问题。为了传递参数而复制整个数组、字符串、记录、对象或其他大值可能会严重低效，既因为它减慢了方法调用，也因为它使激活记录变臃肿。在 Java 中这不是问题，因为没有原始类型或引用类型的值占用超过 64 位的内存。对象（包括数组）可以很大，但它们不是作为参数传递的——只传递引用。但除 Java 以外的语言有时需要另一种参数传递方法来更高效地处理大参数。

一种解决方案是按引用传递参数：

对于按引用传递参数，在被调用方法执行前会计算实际参数的 lvalue。在被调用方法内部，该 lvalue 被用作相应形式参数的 lvalue。实际上，形式参数是实际参数的别名——同一内存位置的另一个名称。

下面是一个示例。它与值-结果传递参数所用的示例相同，只是使用了（虚构的）关键字 by-reference 来指示参数传递技术。

```java
void plus(int a, by-reference int b) {
    b += a;
}
void f() {
    int x = 3;
    plus(4, x);
}
```

与值-结果示例一样，方法 f 看到的 x 的最终值是 7。但机制截然不同。当 plus 被调用，但在开始执行前，激活记录如下所示：

![](img/59c71329d91531d37012d04b9ebf1704_388_0.png)

b 的值没有单独的内存位置。b 的 lvalue（即存储 b 值的地址）与 x 的 lvalue 相同，如插图中的箭头所示。其效果是 b 是一个别名——即 x 的另一个名称。因此，当 plus 方法执行表达式 b += a 时，效果是将 4 加到 x 上。与值-结果不同，即使在被调用方法返回之前，调用者的实际参数也会受到影响。

![](img/59c71329d91531d37012d04b9ebf1704_389_0.png)

方法返回时无需采取额外操作，因为对 x 的更改已经完成。请注意，参数值从未发生过复制。在这个示例中，这对效率几乎没有或没有影响，因为复制 x 的值可能不比将 b 设置为 x 的别名更昂贵。但如果 x 是某个大值，例如数组，按引用传递将比之前的参数传递方法更便宜。

按值传递参数的讨论中提到了 C 程序员经常使用的一种技巧：传递指向变量的指针，而不是变量本身。按引用传递参数实际上就是同一种技巧，只是语言系统隐藏了大部分细节。虽然 C 只有按值传递参数，但 C 程序可以表现出与之前示例相同的行为，如下所示：

```c
void plus(int *a, int *b) {
    *b += *a;
}

void f() {
    int x = 3;
    plus(4, &x);
}
```

声明 int *b 表示 b 是指向整数的指针。表达式 *b 指向 b 所指向的整数。表达式 &x 给出指向整数 x 的指针。按引用传递参数的实现可能正好像这个 C 示例一样工作。按引用传递可以简单地通过按值传递实际参数的地址来实现。

按引用传递参数是商业高级语言中最古老的参数传递技术，因为它是早期 Fortran 方言中唯一实现的技术。在开发 Fortran 时，用高级语言而非汇编语言编写程序的整个想法都是新奇而陌生的。人们怀疑高级程序能否接近



汇编语言程序。因此，效率是 Fortran 的首要设计目标之一，按引用传递参数是一种相当高效的机制。Fortran 的早期实现与此相关有一个著名的缺陷。当常量作为参数传递时，该常量在内存中唯一的一份副本是按引用传递的。因此，如果被调用的方法更改了相应的形式参数，它就会更改程序中该常量的所有用途。函数调用 F(2) 可能会产生副作用，即更改程序中常量 2 的所有用途！现代 Fortran 仍然允许常量（以及其他通常没有左值的表达式）按引用传递，但它以安全的方式实现这一点，即在调用前将值存储在为此目的分配的临时局部变量中。如果被调用的方法更改了相应的形式参数，只有临时局部变量会被更改。这对程序的其余部分没有影响。虽然按引用参数可能更高效，但使用它们也可能很危险。问题的核心是别名。

两个具有相同左值的不同表达式互为别名。

别名会使程序难以理解。当你看到像 x=y+z 这样的表达式时，你可能会自然地认为它可以更改 x 但不能更改 y 或 z。如果 x 和 y 是别名，这种自然假设就是错误的；对 x 的任何更改也会更改 y。别名以多种不同的方式产生。具有显式指针（或引用，如 Java）的语言以明显的方式产生别名：

```
ConsCell x = new ConsCell(0, null);
ConsCell y = x;
```

现在 x 和 y 是指向同一对象的引用，因此 x.head 和 y.head 具有相同的左值。方法调用 x.setHead(3) 也会更改 y 的头。具有数组的语言也会产生一些明显的别名类型，如下表达式所示：

```
A[i] == A[j] + A[k]
```

如果整数变量 i 和 j 相等，则 A[i] 和 A[j] 具有相同的左值。该表达式会同时更改 A[j] 和 A[i] 的值。

按引用传递参数时可能发生的别名可能更具欺骗性。考虑以下示例：

```
void sigsum(by-reference int n, by-reference int ans) {
  ans = 0;
  int i = 1;
  while (i <= n) ans += i++;
}
```

这个 sigsum 方法按引用获取两个整数参数 n 和 ans。当正确调用时，它将 1 到 n 的数字之和存储在 ans 中。例如，这个函数使用它来计算 1 到 10 的数字之和：

```
int f() {
    int x, y;
    x = 10;
    sigsum(x, y);
    return y;
}
```

本示例中发生的简单别名不是问题。sigsum 的变量 n 是 f 的变量 x 的别名，sigsum 的变量 ans 是 f 的变量 y 的别名。由于这些别名的作用域不重叠，因此没有危险。但是，请考虑以这种方式调用 sigsum 时会发生什么：

```
int g() {
    int x;
    x = 10;
    sigsum(x, x);
    return x;
}
```

你可能期望函数 g 返回与 f 相同的值，但事实并非如此。因为函数 g 将 x 传递给两个参数，sigsum 的变量 n 和 ans 实际上互为别名。（这正是这种别名如此具有欺骗性的原因。这些变量看起来足够无害。你可能不会想到，取决于函数的调用方式，它们实际上可能具有相同的左值。）调用 sigsum 并在其开始执行之前，激活记录如下所示：

![](img/59c71329d91531d37012d04b9ebf1704_391_0.png)

sigsum 做的第一件事是将 ans 初始化为零。由于 ans 和 n 是别名，这也将 n 设置为零。这使得 sigsum 的 while 循环的循环守卫 (i<=n) 立即为假，因此 sigsum 返回到其调用者。激活记录如下所示：

![](img/59c71329d91531d37012d04b9ebf1704_392_0.png)

函数 g 返回值 0，而不是 1 到 10 的数字之和。

### 18.7 通过宏展开

现在来点完全不同的东西——宏展开。以下是 C 语言中宏定义的示例：

```
#define MIN(X,Y) ( (X) < (Y) ? (X) : (Y) )
```

以下是宏的相应用法：

```
a = MIN(b,c) ;
```

虽然宏看起来像方法，有时似乎像方法一样工作，但它们不是方法。在程序运行之前——甚至在编译之前——一个预处理步骤会用宏主体的完整副本替换每个宏的使用，并用实际参数替换形式参数。在示例中，使用宏的语句将变成如下语句：

```
a = ( (b) < (c) ? (b) : (c) )
```

C 编译器只会看到该语句的转换版本。它永远不会看到宏定义本身或任何宏的使用。对于 C 以及其他具有这种预处理步骤的语言，也许应该将另一个绑定时间添加到第 4 章的列表中：宏展开时间，紧随编译时间之后。

宏展开是一种比按引用传递参数更古老的技术，因为它在高级语言出现之前很久就在汇编语言系统中实现了。它有一些奇怪的属性。每个实际参数在每次使用时都会重新求值。MIN( f(), g() ) 变为 ( (f()) < (g()) ? (f()) : (g()) )，这会调用 f 或 g 两次。（如果碰巧某个形式参数未被使用，则相应的实际参数永远不会被求值。）如果实际参数是具有副作用的表达式，后果可能尤其奇怪；例如，MIN( a++, b++) 会递增 a 或 b 两次。

宏展开最奇怪的属性之一由以下宏演示，该宏交换两个整数。

```
#define intswap(X,Y) { int temp=X; X=Y; Y=temp; }
```

intswap 宏定义了一个包含名为 temp 的局部变量的块，并使用该变量进行常规的三步交换。大多数时候，此宏按预期工作。但是，请考虑以下应用：

```
int main() {
    int temp=1, b=2;
    intswap(temp,b);
    printf("%d, %d\n", temp, b);
}
```

该程序打印字符串 "1, 2"，表明它没有交换这两个变量。（在继续阅读前，看看你能否找出原因！）

宏展开说明了原因。在编译器看到程序之前，预处理步骤以这种方式展开宏：

```
int main() {
    int temp=1, b=2;
    { int temp= temp ; temp = b ; b=temp; } ;
    printf("%d, %d\n", temp, b);
}
```

实际参数 temp 在具有名为 temp 的新局部定义的环境中求值。程序员通常会发现这种行为令人惊讶。他们习惯于认为被调用方法中的局部变量名称对调用者无关紧要。但宏不是方法，宏主体中的局部变量名称对调用者可能至关重要。

这种现象有一个名称——捕获。在任何程序片段中，在片段内未静态绑定的变量出现是自由的。例如，在此片段中，temp 的出现是绑定的，而 a 和 b 的出现是自由的：

`{int temp= a ; a = b ; b =temp;}`

在 `intswap` 宏的问题用法 `intswap (temp, b)` 中，两个实际参数是带有自由变量 `temp` 和 `b` 的程序片段。当这些程序片段被替换到宏主体中时，自由变量 `temp` 会被宏主体中 `temp` 的局部定义“捕获”。当宏主体被替换到调用者主体中时，也可能发生捕获。如果宏包含全局变量的出现，而调用者具有同名的局部定义，则宏的出现将被调用者的定义捕获。

你所见过的其他参数传递方法可以混合，并且在某些语言中确实混合。例如，在 Pascal 中，一个过程可以按引用获取一些参数，按值获取其他参数。但宏展开真的是一件非黑即白的事情。仅用实际参数的文本替换形式参数几乎毫无用处，因为实际参数随后无法引用调用者上下文中的变量。要通过宏展开传递参数，还必须将宏主体的文本替换回调用者的代码中。当以这种文本替换方式实现时，宏没有自己的激活记录，并且通常不能是递归的。

宏展开已通过发生在编译和执行之前的文本替换来解释。这是思考它的最简单方式。但是，文本替换的技巧只是一种实现技术——一种对 C 等编译语言系统有用的技术，但不是可以想象的唯一技术。宏展开的重要之处不在于其实现，而在于其效果。宏主体必须在调用者的上下文中求值，以便宏主体中的自由变量可以被调用者的定义捕获。每个实际参数必须在每次使用相应的形式参数时求值，在该形式参数出现的上下文中，以便实际参数中的自由变量可以被宏主体的定义捕获。任何实现此效果的方法都可以说是通过宏展开传递参数，即使它不在编译前进行文本替换。

对于通过宏展开传递参数，宏主体在调用者的上下文中求值。每个实际参数必须在每次使用相应的形式参数时求值，在该形式参数出现的上下文中（该上下文本身就在调用者的上下文中）。





### 18.8 按名

捕获现象是宏展开的一个缺点。消除它的一种方法是按_名_传递参数。在这种技术中，每个实际参数在调用者的上下文中，在每次使用对应的形式参数时都会被求值。宏展开将每个实际参数放在形式参数使用的上下文中，然后将整个宏体放在调用者的上下文中。这样，实际参数可以访问调用者的局部定义。但这以一种间接的方式发生，存在捕获的风险。按名传递参数跳过了中间人；实际参数直接在调用者的上下文中求值。

对于按名传递参数，每个实际参数在调用者的上下文中，在每次使用对应的形式参数时都会被求值。

与宏展开一样，如果按名传递的形式参数在被调用方法中未被使用，则对应的实际参数永远不会被求值。

按名传递参数在抽象层面上简单易描述，但实现起来相当困难。可以通过宏风格的替换来实现，如果方法体中使用的名称被更改以避免捕获。但这对于实际实现来说效率不够高。在实际实现中，实际参数被视为一个小的匿名函数。每当被调用方法需要形式参数的值（无论是其左值还是右值）时，它都会使用那个小匿名函数来获取它。这是一个示例：

```
void f(by-name int a, by-name int b) {
  b=5;
  b=a;
}
int g() {
  int i = 3;
  f(i+1,i);
  return i;
}
```

这是g调用f时，在f开始执行之前，激活记录的样子：

![](img/59c71329d91531d37012d04b9ebf1704_396_0.png)

这张图展示了形式参数a和b如何绑定到两个匿名函数。a的函数知道如何计算i+1的值，b的函数知道如何计算i。这些小匿名函数需要调用者的上下文来从调用者那里获取变量i。如第12章在传递函数作为参数时所示，从调用者传递给被调用者的东西有两部分：实际参数的代码和与其配合使用的嵌套链接²。

2. 用于实现按名参数传递的小匿名函数和嵌套链接有一个惯用名称。它被称为thunk。

与ML一样，函数是带有嵌套链接传递的，这些链接允许它们访问调用者上下文中的变量。然而，按名参数传递与ML的匿名函数之间的这种相似性并不精确。ML函数fn () => i返回i的_值_；在我们纯函数的ML子集中，没有办法给变量赋值，因此永远看不到_左值_。相比之下，在命令式语言中，实际按名参数的匿名函数必须能够提供右值或左值，具体取决于形式参数出现的上下文。

按名参数传递引入于Algol 60（该语言也引入了按值参数传递）。它可以用来做一些令人印象深刻的技巧，但总体来说并不是一项成功的发明。它难以实现且可能效率低下。此外，大多数程序员更喜欢一种更容易理解的参数传递技术，即使它不够灵活。按名参数传递是Algol 60引入的少数几种在后续语言中未被广泛复制的东西之一。然而，接下来展示的变体，按需参数传递，在许多函数式语言中被使用。

### 18.9 按需

按名（或通过宏展开）传递的实际参数，必须在被调用方法中每次使用对应的形式参数时重新求值。这可能有用，但更多时候只是浪费。对实际参数的重新求值通常会产生与第一次求值相同的值（除了上面那种不寻常的示例，其中实际参数的求值受到某些中间副作用的影响）。按_需_传递参数消除了这种不必要的重新计算。

对于按_需_传递参数，每个实际参数在调用者的上下文中，在第一次使用对应的形式参数时被求值。然后缓存实际参数的值，以便后续使用对应的形式参数不会导致重新求值。

之前的示例——即演示按名传递参数的那个——如果参数是按_需_传递的，会产生相同的结果。每个实际参数只会被求值一次。但参数i + 1会在值5被赋给i之后求值，因此结果相同。另一方面，这里有一个示例展示按名参数和按_需_参数之间的区别：

```
void f(by-need int a, by-need int b) {
b=a;
}
void g() {
int i = 3;
f(i+1, i);
return i;
}
```

当调用f时，其第一个赋值表达式b=a与在调用者上下文中求值i=i+1效果相同；它将g的变量i更改为4。但第二个赋值不会重新求值实际参数。它只是再次将i设置为4。按名参数会在第二个赋值时重新求值，因此i最终会变成5。如你所见，区别取决于副作用。没有副作用，检测按名参数传递和按_需_参数传递之间差异的唯一方法是通过成本差异。如果形式参数在被调用方法中频繁使用，并且对应的实际参数是求值代价高昂的表达式，那么按名参数可能比按_需_参数慢得多。

最后三种参数传递方法——宏展开、按名传递和按_需_传递——都具有这样的属性：如果被调用方法不使用某个形式参数，则对应的实际参数永远不会被求值。考虑这个函数，它实现了Java的&&运算符：

```
boolean andand(by-need boolean a, by-need boolean b) {
if (!a) return false;
else return b;
}
```

这个示例会短路，就像Java的&&和ML的andalso一样。如果第一个参数是false，Java会决定结果是false，而永远不会求值第二个参数。这可能产生重大影响，而不仅仅是效率方面。例如：

```
boolean g() {
while (true) {
return true;
}
}

void f() {
andand(false, g());
}
```

当f调用andand时，它按_需_传递表达式false和g()。由于第一个参数是false，andand永远不会求值第二个参数；也就是说，它永远不会调用g。当程序运行时，这很容易观察到，因为函数g有一个无限循环。如果f调用了它，程序就会挂起。目前的情况是，f正常完成。

按_需_参数传递用于所谓的惰性函数式语言，例如Haskell。这类语言只评估程序中得出答案所必需的部分。符合这一哲学，它们只有在对应的形式参数确实被使用时才会求值实际参数。如上例所示，惰性语言可以产生一个答案，而急切语言则会挂起或抛出异常。

### 18.10 规范问题

你现在已经看到了七种不同的参数传递方法。这些技术是语言规范的一部分吗？程序员是否知道并依赖于语言系统所使用的参数传递技术的特性，或者它们只是隐藏的系统实现细节？答案取决于语言。

在没有副作用的语言中，确切的参数传递技术通常对程序员不可见。对于函数式语言，大问题是实际参数是否总是被求值（急切求值）或者是否仅在对应的形式参数实际上被使用时才被求值（惰性求值）。ML使用急切求值。它保证求值所有实际参数，无论它们是否在被调用方法中使用。因此，ML语言系统不按名、按_需_或通过宏展开传递参数。但没有副作用时，很难区分其他可能性，而且本书涵盖的ML子集中没有副作用。

在命令式语言中，可以编写一个程序，其行为随我们七种参数传递技术中的每一种而不同。从这个意义上说，该技术对程序员来说是完全可见的。尽管如此，一些命令式语言规范以抽象方式定义参数传递，以便语言系统可以自由使用几种技术之一。例如，Ada有三种参数传递“模式”：in、out和in out。in参数用于将值传递给被调用方法。语言将in模式的形式参数视为被调用方法中的常量，不允许对它们进行赋值。out参数用于从被调用方法传出值。语言要求在被调用方法中对out模式的形式参数进行赋值，且不允许读取它们的值。in out参数用于双向 com-



通信。它可能在被调用方法中既被读取又被赋值。这些都没有指定形式参数是实际参数的副本还是对实际参数的引用。对于标量值，Ada标准规定进行复制。但对于像数组和记录这样的聚合体，它允许实现采用任一方式。例如，一个实现可能通过引用或通过值-结果传递 in out 参数。一个能够分辨差异的程序（比如本章中的一些示例）根本不被视为有效的Ada程序。

这体现了参数传递的抽象定义。在这种方法中，本章中的参数传递技术都被视为实现细节——它们属于语言系统，而不属于语言本身的定义。语言定义以抽象方式指定参数传递，不说明参数应如何实现，而只说明参数应如何使用。任何试图利用语言未保证的、特定于实现的参数传递属性的程序，都活该自食其果。

### 18.11 结论

本章描述的参数传递技术是最常用的技术之一，但它们肯定不是唯一尝试过的技术。特别是，Prolog以完全不同的方式处理参数，你将从下一章开始看到。此外，不同技术还有许多微小的变体，如果你做一些后面的练习，就会看到。参数传递确实有很多意想不到的复杂性。乍一看一切似乎都很简单！但墨菲定理的一个推论特别适合计算：每个小问题内部都有一个大问题在等待浮出水面。

### 练习

### 练习 1

关于按结果传递参数的一个未提及的重要问题是：语言系统何时计算实际参数的左值？（实际参数的左值是形式参数最终值被写入的内存位置。）你可能会假设，这会像按引用参数一样，在被调用方法执行之前计算。但由于直到被调用方法返回时才需要它，其计算可以推迟到需要时再进行，就像按名称参数一样。Ada采用早期方式，而Algol W则在最后一刻执行。

下面是一个说明差异的示例：

```
void f(int[] A) {
    int i = 0;
    g(i,A[i]);
}
```

```
void g(by-reference int i, by-result int j) {
    j = 2;
    i = 1;
    j = 3;
}
```

对于按结果传递参数的这两种不同解释，分别说明当f调用g时会发生什么。特别是，说明对i或a所做的任何更改会发生什么。

### 练习 2

按结果传递和值-结果传递参数的一个重要细节是，形式参数的最终值写回实际参数的顺序。方法f(a, b)可能先写回a再写回b，或者先写回b再写回a。或者语言规范可能不指定顺序，将其留给语言系统。顺序可能会产生显著差异。

编写两个类Java的方法f和g来说明这一区别。你的方法f应只调用g，并按值-结果传递参数。你的g方法不应进行任何调用。你的方法应根据g的值-结果参数写回顺序的不同产生不同结果（即f的变量中不同的最终值）。说明两种不同的写回顺序对你的示例会产生什么结果。

### 练习 3

使用ML语言系统做一个实验，证明ML不按名称传递参数。展示你的实验结果，并解释按名称传递参数会产生什么结果。

### 练习 4

使用ML语言系统做一个实验，证明ML在将列表作为参数传递时不会重新复制列表。（提示：在没有副作用的情况下，区分两者的唯一方法是通过计时。）展示你的实验结果，并解释如果ML重新复制列表参数，你预期会得到什么结果。

### 练习 5

编写两个ML函数f和g，证明ML不使用宏展开来实现函数调用。你的f应只调用g，而你的g不应进行任何调用。解释宏展开对你的函数会产生什么结果，并展示ML实际给出的结果。

### 练习 6

这段代码片段使用Java中的数组。第一行声明并分配一个包含两个整数的数组。接下来两行对其进行初始化。（Java数组从0开始索引。）

```
int[] A = new int[2];
A[0] = 0;
A[1] = 2;
f (A[0], A[A[0]]) ;
```

函数f定义为

```
void f (int x, int y) {
    x = 1;
    y = 3;
}
```

对于下列每种参数传递方法，说明调用f后数组A中的最终值会是什么。（可能有多个正确答案。）

- a. 按值。
- b. 按引用。
- c. 按值-结果。
- d. 按宏展开。
- e. 按名称。

### 练习 7

与按名称传递参数相关的一个技巧称为Jensen装置。研究Jensen装置，给出一个使用类Java语法（并添加按名称）的示例，并写一段话解释其思想和工作原理。

## 第 19 章 Prolog 初探

### 19.1 简介

本章开始介绍Prolog。到本章结束时，你应该能够编写简单的Prolog代码，并使用Prolog操作列表。

Prolog是一种逻辑编程语言。当然，所有编程都使用逻辑，但在Prolog中，逻辑的使用比其他语言更加显式。你可以说，Prolog程序就是逻辑——一组用于证明事物的事实和规则。你并不“运行”Prolog程序；你提出问题，语言系统使用程序的事实和规则集合来尝试回答它们。有趣的是，这比听起来要灵活得多。你在Prolog中能做的任何事情，在ML、Java或任何其他通用编程语言中都能做到。但Prolog在涉及搜索以逻辑方式指定的问题的解决方案的领域中尤其有用。例如，它是人工智能编程中最流行的两种语言之一（另一种是Lisp）。ML是许多函数式语言之一。Java是许多面向对象语言之一。逻辑编程语言较少见。Prolog实际上是唯一广泛使用的一种——尽管它也有方言，就像几乎所有语言一样。有一些实验性逻辑语言，例如λ-Prolog和Gödel，还有一些结合函数式和逻辑编程的语言，例如Escher和Curry。但总的来说，当人们谈论逻辑编程时，通常指的是Prolog。

这是一章实践性很强的章节。有许多简短的Prolog示例。你在学习过程中输入这些示例可能会有所帮助。你应该尽可能多地完成练习。

### 19.2 构建块—Prolog术语

在你开始使用Prolog语言系统之前，有几件重要的事情你应该知道。Prolog程序与大多数其他语言的程序看起来非常不同。Java和ML，至少在外观上，彼此之间比与Prolog有更多共同之处。好消息是，Prolog在语法上是一种非常简单的语言。Prolog程序中的一切——无论是程序本身还是它操作的数据——都是由Prolog术语构建的。术语有三种：常量、变量和复合术语。

最简单的术语是常量——整数、实数或原子。整数和实数很直接。十六进制、八进制、二进制和字符代码有一些特殊语法，但基本整数和实数具有熟悉的形式：

```
123
-123
1.23
-1.23e-2
```

任何以小写字母开头（后跟零个或多个额外字母、数字或下划线）的名称都是原子。虽然原子看起来像其他语言的变量，但在Prolog中它们被视为常量。原子n永远只等于原子n本身。用ML或Java的术语来说，原子很像字符串常量。大多数非字母数字字符（如*、+、-、/等）的序列也是原子。还有几个特殊原子，包括[]（空列表）、{}和;。以下全部都是原子：



Prolog 术语的第二种是变量。变量是任何以大写字母或下划线开头，后跟零个或多个额外字母、数字或下划线的名称。例如，这些都是变量：

```
X
Child
Fred_123
_123
```

以下划线开头的变量（包括变量 _）在 Prolog 中会受到特殊处理。你编写的大多数变量将以大写字母开头。

Prolog 术语的最后一种是复合术语。复合术语由一个原子后跟一个带括号的、逗号分隔的术语列表组成。以下是一些复合术语的示例：

```
x(y,z)
parent(adam,beth)
parent(adam,Child)
x(Y,X(Y,Z))
+(1,2)
.(1,[])
```

警告：复合术语可能看起来像其他语言中的函数调用，但它们几乎从不像函数调用那样工作。如果你只是将它们视为结构化数据，会有所帮助。

你现在几乎已经见过所有类型的 Prolog 术语了。术语要么是常量，要么是变量，要么是复合术语。所有 Prolog 程序和数据都是由这样的术语构建的。稍后你将看到一些编写术语的其他方式；例如，术语 +(1,2) 可以（并且通常）写作 1+2。但这种形式只是缩写，而不是新的术语类型。以下是术语的简化部分语法：

```
<term> ::= <constant> | <variable> | <compound-term>
<constant> ::= <integer> | <real number> | <atom>
<compound-term> ::= <atom> ( <term-list> )
<term-list> ::= <term> | <term> , <term-list>
```

### 19.3 使用 Prolog 语言系统入门

使用 Prolog 术语进行模式匹配称为*统一*。Prolog 大量使用模式匹配——甚至比 ML 更甚。如果存在某种绑定其变量的方式使两个术语相同，则称这两个术语*统一*。考虑这两个术语：

```
parent(adam, Child)
parent(adam, seth)
```

它们通过将变量 Child 绑定到原子 seth 来统一。找到统一两个术语的方法可能很棘手。第 20 章将进一步讨论这一点。目前我们将避免涉及棘手统一的示例和练习，而坚持使用统一明显的情况。

Prolog 语言系统维护一个事实和推理规则的集合，这是一种随系统运行而变化的内部数据库。Prolog 程序只是此数据库的一组数据。此类数据库中最简单的东西是*事实*，即后跟一个句点的术语。这个 Prolog 程序由六个事实组成，每行一个：

```
parent(kim, holly).
parent(margaret, kim).
parent(margaret, kent).
parent(esther, margaret).
parent(herbert, margaret).
parent(herbert, jean).
```

启动带有 n 个参数的复合术语的原子称为*n 元谓词*。上面的程序给出了一些关于 2 元 parent 谓词的事实。它们自然会被解释为关于家庭的事实：Kim 是 Holly 的父母，Margaret 是 Kim 的父母，依此类推。

你需要一个 Prolog 语言系统来尝试本章中的示例并解决练习。示例是使用 SWI-Prolog 制作的，这是一个很好的免费 Prolog 语言系统。如果你是作为有组织课程的一部分阅读本书，你的老师可能会给你提供在本地系统上运行 Prolog 的说明。如果没有，或者如果你想要自己的副本，你可以轻松地在自己的 Unix 或 Windows 系统上下载和安装 SWI-Prolog。本书的网站有下载 SWI-Prolog 的最新链接。

当然，你也可以使用另一种 Prolog 实现。但请注意：Prolog 比许多语言的标准化程度要低。Prolog 有一个 ISO 标准，SWI-Prolog 在大多数方面都符合该标准。如果你使用实现 ISO 标准的不同 Prolog 系统，或者实现所谓的爱丁堡语法（ISO 标准由此推导而来）的系统，它应该能运行本书中的示例。但即使是基于 ISO 标准的 Prolog 实现，也往往对符合标准比较随意。一些 Prolog 方言差异很大。

SWI-Prolog 以交互模式运行，就像 ML 语言系统一样。它提示你输入查询。你输入一个查询。它尝试证明你的查询，打印出结果，然后整个循环重复。SWI-Prolog 首次运行时会打印以下内容：

```
Welcome to SWI-Prolog ...
For help, use ?- help(Topic) . or ?- apropos(Word) .
?-
```

?- 是它的提示符。它现在正在等待输入。假设上一节中的 parent 事实集存储在名为 relations 的文件中。然后可以使用预定义的谓词 consult 来读取它。（输入以粗体显示，以便与语言系统的输出区分开。Enter 键未显示——假设每行输入的末尾都有它。）

```
?- consult(relations).
% relations compiled 0.00 sec, 852 bytes
true.
?-
```

consult 谓词的副作用是将文件的内容添加到系统的内部事实数据库中。它现在可以响应关于 parent 谓词的查询。

```
?- parent(margaret,kent) .
true.
?- parent(fred,pebbles) .
false.
?-
```

查询询问语言系统是否能够证明某事。第一个查询问：“你能证明 parent(margaret,kent) 吗？”系统回答 true。它能够轻松证明这一点，因为查询术语与程序中的一个事实术语平凡地统一。第二个查询问：“你能证明 parent(fred, pebbles) 吗？”系统回答 false。该术语不是数据库中的事实，也不是由数据库中的任何内容隐含的。与 Prolog 语言系统的所有交互都通过此类查询进行。甚至程序的初始加载也被表述为一个查询。语言系统尝试“证明”consult(facts)并成功了，副作用是将文件的内容添加到系统的内部数据库中。

查询末尾的句点非常重要，在刚开始尝试 Prolog 时也非常容易忘记。如果你忘记了，会发生以下情况：

```
?- parent (margaret, kent)
|
```

SWI-Prolog 假设你尚未完成查询。（查询可以占多行。）它使用字符 | 提示进一步输入。最终，当输入以 SWI-Prolog 等待的句点结束时，它将响应整个内容：

```
?- parent (margaret, kent)
| .
true .
?-
```

任何术语都可以作为查询出现，包括带有变量的术语。例如，查询 parent(P, jean) 询问是否存在 Jean 的父母——如果存在，则会找到一个。

```
?- parent (P, jean) .
P = herbert .
?- parent (P, esther) .
false .
```

Prolog 系统显示了证明 parent(P, jean) 所需的 P 的绑定；在此例中，是使查询术语与程序中的事实术语统一的绑定。

在大多数其他语言中，查找 parent 事实的函数会不那么灵活。例如，在 Java 中，你可能有一个 parentOf 方法来查找给定子节点的父节点（将子节点作为参数），还有一个 childOf 方法来查找给定父节点的子节点（将父节点作为参数）。在 Prolog 中，谓词不需要如此严格地对待。之前的示例使用了在第一个位置带有变量的 parent 查询来查找给定子节点的父节点。仅仅将变量放在第二个位置，查询就会查找给定父节点的子节点

```
?- parent(esther,Child).
Child = margaret.
```

将变量放在两个位置会检查是否存在任何父子对：

```
?- parent(Parent,Child).
Parent = kim,
Child = holly.
```

在显示该绑定后，在打印最终句点之前，它会等待更多输入。它已经显示了你查询的一个解决方案，现在你有选择：你希望它在那里停止，还是希望它继续查找其他解决方案？如果你希望它在那里停止，你会在那个时候按 Enter 键，就像我们上面的示例中所做的那样。这会使它打印最终句点，然后提示下一个查询。如果你选择让它继续查找其他解决方案，你可以在提示时输入分号。每次你这样做，它都会尝试找到另一个解决方案——在此例中，我们数据库中的每个事实都有一个解决方案：

```
?- parent(Parent,Child).
Parent = kim,
Child = holly ;
Parent = margaret,
Child = kim ;
Parent = margaret,
Child = kent ;
Parent = esther,
Child = margaret ;
Parent = herbert,
Child = margaret ;
Parent = herbert,
Child = jean.
```

这里是另一个示例：一个查询，用于找出是否有人是自己的父母。在此数据库中没有人是，因此此查询失败：

```
?- parent(Person,Person).
false.
```





查询可以是由逗号分隔的术语列表。系统将此类查询视为列表中术语的逻辑合取。例如：

```
?- parent(margaret,X), parent(X,holly).
X = kim.
```

该查询询问是否存在某个 X，使得 parent(margaret,X) 和 parent(X,holly) 都可以被证明，并且系统会找到一个。

下一个查询询问 Kim 是否有祖父母。这同样要求所有解：

```
?- parent(Parent,kim), parent(Grandparent,Parent).
Parent = margaret,
Grandparent = esther ;
Parent = margaret,
Grandparent = herbert ;
false.
```

注意最后的 false。系统被要求为该查询找出第三种证明方式。它报告说找不到更多了，尽管它最初有两个成功：Kim 在这个数据库中只有那两个祖父母。最后这个示例询问 Esther 是否有曾孙：

```
?- parent(esther,Child),
    parent(Child,Grandchild),
    parent(Grandchild,GreatGrandchild).
Child = margaret,
Grandchild = kim,
GreatGrandchild = holly.
```

### 19.4 规则

上一个示例做了一个冗长的查询来询问 Esther 的曾孙。如果能直接查询 greatgrandparent(esther,GreatGrandChild) 会更好。做到这一点的一种方法是向程序中添加一堆曾祖父母事实。那将既费力又容易出错。曾祖父母事实应从父母事实中逻辑推导出来。需要的是一条说明如何证明曾祖父母关系的规则。在 Prolog 中它是这样的：

```
greatgrandparent(GGP,GGC) :-
parent(GGP,GP), parent(P,GGC).
```

Prolog 规则的语法很简单：一个称为*规则头*（`greatgrandparent(GGP,GGC)`）的术语，后跟标记 `:-`，后跟一个逗号分隔的术语列表，称为规则的*条件*，句尾有一个句号。

一条规则说明如何证明某事——要证明头，就要证明条件。请注意，在上面的规则中，条件包含头中未出现的变量（`GP` 和 `P`）。翻译成英语，该规则可以这样表达：

要证明 greatgrandparent (GGP, GGC)，找到一些 GP 和 P，使得你可以证明 parent (GGP, GP)，然后是 parent (GP, P)，然后是 parent (P, GGC)。

此规则可以添加到关系程序中：

```
parent(kim,holly).
parent(margaret,kim).
parent(margaret,kent).
parent(esther,margaret).
parent(herbert,margaret).
parent(herbert,jean).
greatgrandparent(GGP,GGC) :-
parent(GGP,GP), parent(GP,P), parent(P,GGC).
```

此程序现在包含两种*子句*：事实和规则。它允许直接进行 greatgrandparent 查询：

```
?- greatgrandparent(esther,GreatGrandchild).
GreatGrandchild = holly.
```

让我们看看 Prolog 系统响应该初始查询可能遵循的步骤序列。让我们从一个目标（一个要证明的术语）开始，即查询术语：

```
greatgrandparent(esther,GreatGrandchild)
```

要证明这个目标，尝试将其与数据库中的某个事实或某个规则的头进行统一。该目标与 greatgrandparent 规则的头统一。“要证明头，就要证明条件。”规则的条件现在被采纳为新的目标列表：

```
parent(esther,GP), parent(GP,P), parent(P,GreatGrandchild).
```

使规则头与原始查询统一的相同变量绑定已应用于规则的条件，以形成新的目标列表。现在有三件事要证明。要证明第一个剩余目标 parent (esther, GP)，再次尝试在数据库中找到匹配的事实或规则。该目标与事实 parent (esther, margaret) 统一。这证明了列表中的第一个目标，留下这个新的目标列表：

```
parent (margaret, P), parent (P, GreatGrandchild).
```

同样，之前统一步骤中使用的变量绑定已应用于列表中的剩余目标。要证明下一个剩余目标 parent (margaret, P)，再次尝试在数据库中找到匹配的事实或规则。该目标与事实 parent (margaret, kim) 统一。这证明了该目标，只剩下一个目标：

```
parent (kim, GreatGrandchild).
```

这个剩余目标可以通过与数据库中的事实 parent (kim, holly) 统一来证明。这完成了证明。Prolog 系统将报告成功，绑定为 GreatGrandchild = holly。请注意，系统只报告查询中实际出现的变量的绑定。为了求解查询，它还需要找到 GGP、GP、P 和 GGC 的绑定，但它会将它们保密。

greatgrandparent 不必直接定义，也可以通过单独的 grandparent 谓词间接定义：

```
grandparent (GP, GC) :-
    parent (GP, P), parent (P, GC).
```

```
greatgrandparent (GGP, GGC) :-
    grandparent (GGP, P), parent (P, GGC).
```

请注意，两条规则都包含一个名为 P 的变量。这引出了作用域的问题，在 Prolog 中这很简单：

变量定义的作用域是包含它的子句。

子句中以大写字母开头的名称的第一次出现，作为该名称变量的定义。该子句中同一名称的所有其他出现都在该定义的作用域内，并绑定到同一个变量。例如，名称 P 在 grandparent 规则中出现两次。这两次出现绑定到同一个变量。每当该变量绑定到某个术语时，两次出现都会受到影响。名称 P 在 greatgrandparent 规则中也出现两次。这些出现绑定到一个完全不同的名为 P 的变量，与 grandparent 规则中同名的变量无关。

greatgrandparent 规则将 grandparent 术语作为其条件之一。规则可以是递归的，其条件与自身的头统一。就像在 ML 中一样，这就是 Prolog 中所有真正有趣的工作的完成方式。这里有一个例子——一个基于 parent 事实定义的 ancestor 谓词：

```
ancestor(X, Y) :- parent(X, Y).
ancestor(X, Y) :-
    parent(Z, Y),
    ancestor(X, Z).
```

该谓词使用两条规则定义。第一条说，如果 X 是 Y 的父母，那么 X 是 Y 的祖先。第二条说，如果 X 是 Y 的某个父母的祖先，那么 X 是 Y 的祖先。可以为同一谓词给出尽可能多的不同规则。在这个例子中，第一条规则是递归定义的基础情况，第二条规则是归纳情况。Prolog 语言系统按给定顺序尝试规则来搜索证明，因此基础情况规则和事实几乎总是应放在第一位。下面是新 ancestor 谓词的一些示例查询：

```
?- ancestor(jean, jean).
false.

?- ancestor(kim, holly).
true.

?- ancestor(A, holly).
A = kim ;
A = margaret ;
A = esther ;
A = herbert ;
false.
```

你现在已经看到了 Prolog 的完整核心语法。Prolog 程序是一系列子句，每个子句要么是事实，要么是规则。

```
<clause> ::= <fact> | <rule>
<fact> ::= <term> .
<rule> ::= <term> :- <termlist> .
<termlist> ::= <term> | <term> , <termlist>
```

完整的 Prolog 比这多了一点语法，但不多。它在语法上是一种非常简单的语言。

### 19.5 Prolog 的两面

你已经看到 Prolog 规则说明如何证明某事；要证明头，就要证明条件。第 20 章将进一步讨论 Prolog 的执行模型。当你理解 Prolog 的执行模型，并知道程序中有哪些规则和事实（以及顺序）时，你就可以准确预测任何查询会发生什么。

这是一种思考 Prolog 的方式——一种过程式的思考方式。但 Prolog 的魅力之一在于，故事还有另一面，纯粹逻辑的一面。与其把规则看作证明某事的指令，不如只关注其逻辑内容。例如，再考虑一下 greatgrandparent 规则：

```
greatgrandparent(GGP, GGC) :-
    parent(GGP, GP), parent(GP, P), parent(P, GGC).
```

从过程角度看，这被描述为证明 greatgrandparent 查询的配方：

- 要证明 greatgrandparent(GGP, GGC)，找到一些 GP 和 P，使得你可以证明 parent(GGP, GP)，然后是 parent(GP, P)，然后是 parent(P, GGC)。

关注其逻辑内容，它可以被描述为一种通过蕴含关系将 parent 事实与 greatgrandparent 事实联系起来的断言：

- 对于 GGP、GP、P 和 GGC 的所有绑定，如果 parent(GGP, GP) 和 parent(GP, P) 和 parent(P, GGC) 为真，那么 greatgrandparent(GGP, GGC) 为真。

在一阶逻辑的数学语言中，这可以写成

```
∀GGP,GP,GGC . parent(GGP,GP) ^ parent(GP,P) ^ parent(P,GGC)
=> greatgrandparent(GGP,GGC)
```





从这个角度看，Prolog 程序只是一阶数学逻辑中的一个公式。它并不说明如何具体做任何事情；它只是做出一些逻辑断言。语言系统在响应某些查询时可能或不可能对这些信息做什么，这是实现细节。这是一种关于 Prolog 的声明式思维方式。

Prolog 被称为声明式语言。程序的每个部分（每个 Prolog 事实或规则）都像是一个声明，对应于一个简单的数学抽象（一阶逻辑中的公式）。公式根本不谈论计算机——没有要遵循的步骤，没有处理器状态，没有内存内容，没有机械执行的杂乱细节。函数式编程语言也被称为声明式，同样是因为程序的每个部分（每个函数定义）都像是一个声明，对应于一个简单的数学抽象（一个函数）。许多人将 *声明式* 用作 *命令式* 的反义词。声明式语言既包括逻辑编程语言，也包括函数式语言。

有些人强烈认为，语言越声明式，就越好。命令式语言注定会有微妙的副作用和相互依赖，或者说论点是这样的。语言越声明式，其语义就越简单，开发和维护正确的程序就越容易。增加声明式语言吸引力的还有 *自动编程* 这个吸引人的想法，即在给出要解决的问题描述后，让计算机自动编写自己的程序。对编程问题的详细描述似乎更适合声明式语言而非命令式语言，因为程序员想要声明问题是什么，而不是下达如何解决问题的命令。在某些方面，Prolog 编程就是这样。Prolog 程序可以是问题域的逻辑规范，而查询可以是对该域中问题的解决方案的请求。这一例子在本章末尾，第 22 章中还有更多。

- 2. 编程语言语义的一种变体，*指称语义*，确实设法将命令式程序的每个部分视为对应于数学抽象的声明。但命令式语言的数学抽象相当复杂，因为它们必须表示机器状态。

- 3. 自动编程是人工智能领域一个成熟的研究领域。*自动编程*一词曾用于描述早期的 Fortran 系统。它们自动生成程序员过去用手编写的汇编语言程序（因此有人说）使程序员过时。在早期，整个高级语言的事情似乎有点像人工智能。然而，新鲜感过去了；程序员最终并没有过时，自动编程获得了现在这个更加雄心勃勃的含义。这是一个长期让人工智能研究者感到恼火的效果的例子：一旦问题被解决，人们就不再将其视为人工智能问题。

但是，Prolog 编程并非魔法，Prolog 也不是纯粹的声明式。它有声明式的一面，因此每个事实和规则都可以被视为正式的逻辑断言。它也有过程式的一面，因此每个规则都可以被视为一条指令，说明如何在 Prolog 证明事物的整体算法框架内证明给定类型的目标。在使用 Prolog 时，了解这两个方面很重要。

### 19.6 关于术语解释的一句话

初学 Prolog 的程序员有时会错误地假设语言系统理解原子。请考虑以下 Prolog 程序：

```
pays(miller, apprentice).
pays(cook, miller).
pays(cook, farmer).
pays(diner, cook).
pays(housekeeper, cook).
pays(housekeeper, butler).
```

看起来眼熟吗？应该眼熟。它正是第一个 `relations` 程序，只不过这八个原子被重命名了。

对人类读者来说，这些程序看起来非常不同，但对 Prolog 来说，区别微不足道。原子的名称向人类读者暗示了明显的解释。虽然这种解释对于理解程序不可或缺，但重要的是要记住，它们不是 Prolog 的一部分。例如，你了解许多关于父母关系的常识，比如两个人不能互为父母这一事实。但 Prolog 语言系统不知道这些事情，除非它们被明确作为事实和规则包含在数据库中，否则它们不会应用于名为 `parent` 的谓词。Prolog 中原子的名称并不比 ML 和 Java 中变量的名称更重要。选择有意义的名称并不是因为它们对语言重要，而只是因为它们使程序更易读。

### 19.7 算符

Prolog 有许多预定义的算符。算符是一种特殊的谓词，Prolog 语言系统会接受算符表示法。例如，名为 `=` 的预定义谓词接受两个参数，当且仅当这两个参数可以统一时才可证明。

```prolog
?- = (parent(adam,seth),parent(adam,X)).
X = seth.
```

`=` 谓词是一个算符，因此它可以（并且通常）这样写：

```prolog
?- parent(adam,seth)-parent(adam,X).
X = seth.
```

将其写为算符是一种方便的简写。然而，无论以何种方式书写，你得到的都是同一个东西——一个带有谓词 = 的复合项。

Prolog 有许多预定义的算符，包括算术算符 +、-、* 和 /，以及通常的优先级和结合性。例如，1+2*3 可以用作术语 + (1, * (2,3) ) 的简写，如下所示：

```prolog
?- X = +(1,*(2,3)).
X = 1+2*3.
```

```prolog
?- X = 1+2*3.
X = 1+2*3.
```

尽管 Prolog 系统使用算符表示法打印出该术语并允许以这种方式输入，但该术语实际上是 + (1, * (2,3) )。请注意，该术语未被求值。它与术语 + (X,Y) 统一，但不与术语 7 统一：

```prolog
?- +(X,Y) = 1+2*3.
X = 1.
Y = 2*3.
```

```prolog
?- 7 = 1+2*3.
false.
```

有一种方法可以让 Prolog 求值术语（至少是那些使用可求值谓词如 + 和 * 的术语），但这要等到第 22 章。顺便说一句，Prolog 在从带有算符的表达式构建术语时，会遵守括号、算符优先级和结合性。例如，要得到术语 * (+ (1,2) ,3)，你必须写 (1+2)*3，如下所示：

```prolog
?- *(X,Y) = (1+2)*3.
X = 1+2,
Y = 3.
```

顺便提一下，你已经见过另外两个 Prolog 算符。一个是用于定义规则的 :- 算符。例如，规则 p(X) :- q(X) 只是术语 :- (p(X), q(X)) 的简写表示法。另一个是逗号算符，用于分隔规则的条件或联合查询中的术语。当分别描述规则的语法和事实的语法时，那并非全部内容。所有类别（包括规则和事实）都有相同的语法。它们由一个术语后跟一个句点组成。对于规则，该术语是一个以 :- 为其谓词的复合项。

### 19.8 列表

Prolog 中的列表与 ML 中的列表有点类似。原子 [] 表示空列表。Prolog 中的 . 谓词对应于 ML 中的 : 算符。此图表并列显示了一些 ML 列表表达式和相应的 Prolog 术语：

| ML 表达式 | Prolog 术语 |
|---|---|
| [] | [] |
| 1::[] | .(1, []) |
| 1::2::3::[] | .(1, .(2, .(3, []))) |
| 无等价项 | .(1, .(parent(X,Y), [])) |

正如最后一个示例所示，任何术语都可以是任何 Prolog 列表的元素。Prolog 列表可以包含不同类型元素的混合，不像 ML 列表那样。

尽管有相似之处，ML 中的 : 算符和 Prolog 中的 . 谓词之间存在一个重要区别。在 ML 中，包含 :: 的表达式会被求值。表达式 1::[1] 求值为包含整数 1 的列表。ML 不透露列表的表示方式。表示方式可能与生成列表的 : 算符毫无关系。相比之下，使用 . 谓词的 Prolog 术语不是求值为列表的东西——它本身就是列表。Prolog 暴露了其列表表示。它将列表表示为使用 . 谓词的术语。

### 列表的特殊表示法

Prolog 还允许为列表使用一种简单的 ML 风格列表表示法：

| 列表表示法 | 表示的术语 |
|---|---|
| [] | [] |
| [1] | .(1, []) |
| [1,2,3] | .(1, .(2, .(3, []))) |
| [1,parent(X,Y)] | .(1, .(parent(X,Y), [])) |



方括号列表表示法只是使用 `.` 谓词书写列表项的一种简写方式。无论使用哪种表示法表示的列表，都可以作为 Prolog 中的项使用。SWI-Prolog 通常使用方括号表示法打印列表，这使得它们更易于阅读：

```
?- X = .(2, .(3, .(4, []))).
X = [1, 2, 3].
?- .(X,Y) = [1,2,3].
X = 1,
Y = [2, 3].
```

Prolog 的列表表示法具有一个 ML 没有的额外功能。在元素列表之后、右方括号之前，可以出现符号 `|`，后跟列表尾部的最终项。例如：

| 列表表示法 | 表示的项 |
| :--- | :--- |
| [1|X] | .(1,X) |
| [1,2|X] | .(1, .(2,X)) |
| [1,2 | [3,4]] | [1, 2, 3, 4] |

使用 `|` 的表示法可用于制作充当模式的项。例如，项 `[1,2|X]` 与任何以元素 1 和 2 开头的列表统一，并将变量 X 绑定到列表的其余部分：

```
?- [1,2|X] = [1,2,3,4,5].
X = [3, 4, 5].
```

### append 和其他灵活谓词

Prolog 系统包含若干用于列表的预定义谓词。考虑 append 谓词。append(X, Y, Z) 可证当且仅当 Z 是将列表 Y 追加到列表 X 末尾的结果。

```
?- append([1,2], [3,4], Z).
Z = [1, 2, 3, 4].
```

此示例使用 append 谓词来计算追加两个列表的结果，这很类似于 ML 中 @ 运算符的用法。但 append 谓词更灵活。例如，[3,4] 可以追加到什么列表上以得到列表 [1,2,3,4]？可以使用 append 谓词来找到答案。

```
?- append(X, [3, 4], [1, 2, 3, 4]).
X = [1, 2].
```

哪两个列表可以追加以得到列表 [1, 2, 3]？可以使用 append 谓词找出所有答案。

```
?- append(X, Y, [1, 2, 3]).
X = [],
Y = [1, 2, 3] ;
X = [1],
Y = [2, 3] ;
X = [1, 2],
Y = [3] ;
X = [1, 2, 3],
Y = [] ;
false.
```

以下是一个与预定义 append 工作方式相同的 append 谓词实现：

```
append([], B, B).
append([Head|TailA], B, [Head|TailC]) :-
    append(TailA, B, TailC).
```

第一个子句（事实 append([], B, B)）简单地说明，将任何列表 B 追加到空列表的结果仍然是列表 B 本身。递归规则更复杂。请注意，它仅适用于第一个参数和第三个参数都是具有相同首元素 `head` 的列表的情况。在这种情况下，规则说明，你可以通过证明另一个 append 关系来证明 append 关系，使用第一个列表的尾部、相同的第二个列表以及第三个列表的尾部。由于该规则的条件是第一个列表更短的 append 关系，反复应用该规则最终会导致第一个参数为空列表的 append 目标。然后基础情况适用。

将此与用 ML 编写的 append 函数进行比较很有趣。当 Prolog 谓词可证时，此函数返回 true，否则返回 false：

```
fun append(nil,b,c) = (b=c)
| append(heada::taila,b,headc::tailc) =
    heada=headc andalso append(taila,b,tailc)
| append(_,_,_) = false;
```

这两种实现有几个相似之处。ML 和 Prolog 都使用模式匹配将值绑定到变量。在 ML append 函数中，模式 head::taila 匹配任何包含至少一个元素的列表，将变量 head 绑定到第一个元素，并将变量 taila 绑定到列表的其余部分。在 Prolog append 谓词中，项 .(Head, TailA)（在示例中写作 [Head|TailA]）做了几乎相同的事情。它与任何包含至少一个元素的列表统一，将 Head 绑定到第一个元素，将 TailA 绑定到列表的其余部分。

这两种实现之间的一个区别是，ML 版本显式测试 b=c（在第一个分支中）以及 heada=headc（在第二个分支中）。Prolog 版本通过在项中多次使用同一变量，更紧凑地执行相同的测试。ML 不允许同一变量在模式中出现多次。可以重写 Prolog 版本以避免使用此技巧。

```
append([], B, C) :- B = C.
append([HeadA|TailA], B, [HeadC|TailC]) :-
   HeadA = HeadC,
   append(TailA, B, TailC).
```

这看起来更像 ML 版本，但这并不是 Prolog 的自然风格。

另一个区别是，ML 版本必须显式返回 true 或 false。这就是 ML 定义中需要第三个分支的原因——这样，如果参数不匹配前两个分支中的任何一种模式，函数就会返回 false。在 Prolog 中，你只需说明如何使证明成功；不必展示所有可能失败的方式。如果你尝试证明既不匹配 append 事实也不匹配 append 规则头的内容，Prolog 系统将无法证明它，并简单地说 false。

这两种实现之间存在更深层的区别。Prolog 版本要灵活得多。例如，在给定另外两个参数的情况下，它可以用于找出任意一个参数。ML 版本仅适用于完全实例化的参数。它可以判断 append([1], [2], [1,2]) 是否为 true，但不能用于找出使 append([1], [2], x) 为 true 的 x。当然，可以编写一个函数来计算这种特定目标的结果：

```
fun append (nil, b) = b
   | append (head::taila, b) = head :: append(taila, b);
```

但新函数仍然仅适用于一种目标。

Prolog 还有其他一些用于列表的预定义谓词。以下是几个重要的谓词：

| 谓词 | 描述 |
| :--- | :--- |
| member(X, Y) | 如果列表 Y 包含元素 X，则可证。 |
| select(X, Y, Z) | 如果列表 Y 包含元素 X，且 Z 与 Y 相同但移除了一个 X 实例，则可证。 |
| nth0(X, Y, Z) | 如果 X 是整数，Y 是列表，且 Z 是 Y 的第 X 个元素（从 0 开始计数），则可证。 |
| length(X, Y) | 如果 X 是长度为 Y 的列表，则可证。 |

这些谓词都像 append 一样对其参数很灵活。使用它们的查询可以在任何位置包含变量，并且始终产生逻辑正确的结果。一旦你掌握了诀窍，这些列表谓词的灵活性会非常有用。例如，select 不仅可以用于从列表中删除一个元素，还可以用于插入一个元素：

```
?- select(2, [1,2,3], Z).
Z = [1, 3] ;
false.
```

```
?- select(2,Y,[1,3]).
Y = [2, 1, 3] ;
Y = [1, 2, 3] ;
Y = [1, 3, 2] ;
false.
```

### reverse 和其他不灵活谓词

有一个用于反转列表的预定义谓词，称为 reverse。

```
?- reverse([1,2,3,4],Y).
Y = [4, 3, 2, 1].
```

以下是一个有点像预定义 reverse 工作方式的列表反转谓词实现：

```
reverse([], []).
reverse([Head|Tail], X) :-
    reverse(Tail, Y),
    append(Y, [Head], X).
```

这与以下 ML 函数非常相似：

```
fun reverse nil = nil
| reverse (head::tail) = reverse tail @ [head];
```

事实证明，在 ML 和 Prolog 中，这都是反转列表的一种相当低效的方法。你将在第 21 章中了解原因，并查看更高效的版本。

预定义的 reverse 谓词不能像 append 那样灵活使用。它仅旨在像上面的示例中那样使用，其中第一个参数实际上是输入（要反转的列表），第二个参数实际上是输出（将与第一个参数的反转统一的变量）。这是 Prolog 两面性的另一个示例。在纯粹声明式、逻辑意义上，reverse([1, 2, 3, 4], X) 和 reverse(X, [1, 2, 3, 4]) 应该是等价的。然而，从过程角度看，第一个符合预定义 reverse 谓词的规范，而第二个不符合。第一个可以工作；第二个可能无法工作。

这是一个提及你在使用 Prolog 时可能会遇到的事情的好机会：非终止查询。这些是 Prolog 中的无限循环等价物。很容易意外地创建它们，因此了解当这种情况发生时该如何处理你的 Prolog 语言系统很重要。例如，如上实现的 reverse 谓词仅在第一个参数作为输入、第二个参数作为输出时才能工作。在 SWI-Prolog 中，如果你尝试以相反的方式使用它，它会找到一个解，然后提示询问你是否想继续查找更多解。当然，没有更多解了；列表 [1, 2, 3, 4] 的唯一反转是列表 [4, 3, 2, 1]。但如果你在那个时候输入分号，系统将开始查找另一个解。

```
?- reverse(X, [1, 2, 3, 4]).
X = [4, 3, 2, 1] ?
```

现在系统陷入了无限循环：它永远找不到另一个解，但也永远不会停止查找。为了停止它，你必须输入 Control-C，然后输入 a for abort：

```
^CAction (h for help) ? abort
% Execution Aborted
?
```

Control-C 在输出中显示为 ^C；它停止语言系统对另一个解的搜索。然后系统打印消息 Action (h for help) ?。输入 a for abort 会使系统完成单词 abort，忘记所有关于搜索的内容，并提示输入新查询。（SWI-Prolog



除了 a 之外，还接受一些简单的调试命令。本书不会使用这些命令，但你可以在该处输入 h 查看帮助，了解更多信息。)

第 20 章将更详细地探讨 Prolog 的证明技术，并说明该查询出错导致无限循环的原因。目前，这些细节并不重要。重要的是，这种情况可能发生。有些谓词对其参数的使用方式不够灵活。

另一个不够灵活的谓词示例是预定义的 sort。

```
?- sort( [2,3,1,4], X ).
X = [1, 2, 3, 4].
```

当第一个参数是任意顺序的事物列表，第二个参数是相同元素的排序列表时，sort 谓词成功。从逻辑上讲，你应该能够使用查询 sort( X, [1,2,3,4] ) 来对列表进行“反排序”——即查看列表的所有排列。但 sort 谓词并不那么灵活。第一个参数不允许是变量。

```
?- sort( X, [1,2,3,4] ).
ERROR: Arguments are not sufficiently instantiated
```

其他条件相同的情况下，谓词最好像 append 那样完全灵活，而不是像 reverse 和 sort 那样受限。完全灵活的谓词更有用，也更容易理解。它们更具声明式特征，需要考虑的过程式特性也更少。但出于效率或简单性的考虑，有时也会选择受限的实现。可以编写一个足够灵活以支持“反排序”的 sort 谓词，但它的排序效率不会像预定义的受限 sort 那样高。

### 匿名变量

Prolog 项和 ML 模式都使用符号 _ 作为一种通配符。在 Prolog 中，项 _ 是匿名变量。每个 _ 的出现都独立于其他出现进行绑定。例如，要将变量绑定到列表的第一个元素，同时忽略列表的其余部分，你会使用 ML 模式 head::_ 或 Prolog 项 [Head|_]。以下事实定义了 Prolog 谓词 tailof，其属性是：当 X 是非空列表且 Y 是该列表的尾部时，tailof( X, Y ) 成功：

```
tailof( [_|A], A) .
```

也可以使用普通变量而不是 _ 来编写，如下所示：

```
tailof ( [Head|A] , A) .
```

但引入一个从未使用过的变量是不良风格。SWI-Prolog 会给出警告消息，抱怨 Head 是“单例变量”，意思是该变量在子句中只出现一次。一般来说，当你需要匹配一个项但不需要使用生成的绑定时，应该使用 _ 。

顺便说一句，这些“单例变量”警告是 Prolog 语言系统给出的唯一提示，表明你拼错了变量名。例如，append 的这个定义就有这样的错误：

```
append( [ ] , B , B) .
append( [Head|TailA] , B , [Head|TailC] ) :-
    append( TailA , B , TailC) .
```

你看到错误了吗？有两个变量，一个名为 TailC，另一个名为 Tailc，它们本应是相同的。该谓词运行不正确，因为它会找到不将这两个变量绑定到相同值的解决方案。关于这一点的唯一警告是“单例变量”警告。如果你习惯于忽略这些警告——尤其是在，比如说，凌晨两点时——这种错误会非常令人沮丧。因此，养成消除这些警告的习惯很重要，要么如果你不关心绑定就使用 _ ，要么如果你关心就修正拼写。

### 19.9 否定与失败

别担心，本节并不像标题听起来那么令人沮丧。到目前为止，只讨论了 Prolog 如何证明事物的问题。那反驳事物呢——证明某个断言是错误的？

数学家使用符号 ¬ 进行逻辑否定。对于任何断言 P，当且仅当 P 为假时，断言 ¬P 才为真。Prolog 有一个名为 not 的相关谓词。

```
?- member( 1, [1,2,3]) .
true .
```

```
?- not (member( 4, [1,2,3])) .
true .
```

对于简单的应用，not 通常很像逻辑否定。在上面的示例中，原子 4 不是列表 [1,2,3] 的成员，因此

查询 not (member (4, [1, 2, 3])) 会成功。但要注意 not 谓词的过程式一面。

Prolog 尝试证明目标 not (member (4, [1, 2, 3])) 的方式是尝试证明目标 member (4, [1, 2, 3])。如果它找不到该目标的证明，则 not 目标成功。这是 Prolog 两面性的另一个示例。not (X) 的逻辑声明式含义很简单——X 为假。但 not (X) 的过程式含义更复杂。如果 Prolog 系统能够完成对 X 证明的穷举搜索而未找到证明，则目标 not (X) 将成功。如果 Prolog 系统找到了 X 的证明，则目标 not (X) 将失败。如果 Prolog 系统在寻找 X 的证明时陷入无限循环，它也会在目标 not (X) 上陷入无限循环。5

这种非声明式行为可能会产生古怪的结果。考虑这个 sibling 谓词：

```
sibling(X,Y) :- parent(P,X), parent(P,Y).
```

乍一看这看起来是对的。如果两个人有共同的父母，他们就是兄弟姐妹。但它有一个缺点：它会允许系统在 X 和 Y 是同一个人时证明 sibling (X,Y)。纠正这一点的一种方法是使用 not 添加一个条件，如下所示：

```
sibling(X,Y) :- not (X=Y), parent(P,X), parent(P,Y).
```

添加这个第一个条件后，规则不再允许一个人成为他或她自己的兄弟姐妹。因此（使用之前的关系事实），它正确地处理了一些查询：

```
?- sibling(kim,kent).
true .
?- sibling(kim,kim).
false .
```

然而，在其他查询中，它表现不佳：

```
?- sibling(X,Y).
false .
```

它已经在 sibling (kim, kent) 上成功了，怎么可能在 sibling (X, Y) 上失败呢？

要回答这个问题，你必须记住 not 谓词的过程式行为。从目标 sibling (X, Y) 开始，Prolog 系统将其与 sibling 规则的头部统一。这会生成这个新的目标列表：

```
not (X=Y), parent (P,X), parent (P,Y).
```

然后它从列表中的第一个目标 not (X=Y) 开始。要证明这一点，它会查看目标 X=Y 是否会失败。当然，它不会失败，因为 X 和 Y 是未绑定的变量。完全有可能找到使 X=Y 成立的 X 和 Y 的绑定。由于 X=Y 成功，not (X=Y) 失败。由于该目标失败，整个查询失败。

这里的问题是，在尝试 not 目标时，变量 X 和 Y 是未绑定的。只需重新排序规则的条件即可解决。将 sibling 规则重写如下：

```
sibling (X,Y) :- parent (P,X), parent (P,Y), not (X=Y).
```

从声明式角度看，以不同顺序列出条件不会改变任何东西。从过程式角度看，这却有很大的区别。

```
?- sibling (X,Y).
X = kim,
Y = kent ;
X = kent,
Y = kim ;
X = margaret,
Y = jean ;
X = jean,
Y = margaret ;
false.
```

使用新规则时，Prolog 在到达 not 目标时已经有了 X 和 Y 的绑定。例如，对于上面的第一个解，Prolog 在到达 not 目标时已经将 X 绑定为 kim，将 Y 绑定为 kent，因此它只需证明 not (kim=kent)。

### 19.10 Prolog 擅长什么

到目前为止，本章中的示例都相当平淡，你可能在想 Prolog 到底擅长什么。本节给出了一种问题示例，这种问题用 Prolog 比用 ML 或 Java 更容易解决。

这个问题基于一个古老的谜题。一个人正带着一只狼、一只山羊和一棵卷心菜旅行。他来到河的西岸，想要过河。有一艘小划艇可用，但它太小了，男人最多只能带一件随身物品上船。如果他把山羊和卷心菜单独留在一起，山羊会吃掉卷心菜。如果他把狼和山羊单独留在一起，狼会吃掉山羊。这个人如何才能到达东岸而不丢失任何物品？

要解决这个问题，请使用列表表示配置，列表按固定顺序——人、狼、山羊、卷心菜——说明每样东西在河的哪一侧。（忽略划艇，它始终与人在河的同一侧。）河的两侧将用原子 e 和 w 表示。因此，初始配置是 [w,w,w,w]；一切都在河的西岸。如果男人先带狼过河，则生成的配置是 [e,e,w,w]。当然，在这种情况下，山羊会吃掉卷心菜，所以这不是一个明智的举动。期望的最终配置是 [e,e,e,e]。任何中间配置都不能让狼和山羊，或山羊和卷心菜，单独待在河的任一侧。

每次移动时，男人过河最多带一件随身物品。因此有四种基本移动，将用四个原子——wolf、goat、cabbage 或 nothing——表示，指明男人过河时带了什么。每次移动将一个配置转换为另一个配置。这可以在 Prolog 中写成谓词 move(Config, Move, NextConfig)，其中 Config 是配置，Move 是四种基本移动之一，NextConfig 是将该移动应用于第一个配置后生成的配置。例如，目标 move([w,w,w,w],wolf,[e,e,e,w]) 会成功。这可以用一个事实编码：

```
move([w,w,w,w],wolf,[e,e,e,w]).
```

但要编码所有可能的移动，需要太多这样的事实。从同一个基本事实中获得更多能力的一种方法是注意，对于这个移动，山羊和卷心菜的位置没有改变。因此，如果这样写，它可以覆盖更多情况：

```
move([w,w,Goat,Cabbage],wolf,[e,e,Goat,Cabbage]).
```

从东向西移动狼也有一个类似的事实。两个方向都可以用一条规则来覆盖，如下所示：



```
move( [X,X,Goat,Cabbage] ,wolf, [Y,Y,Goat,Cabbage] ) :-
change (X,Y) .
```

That assumes a change predicate with two solutions: change(e, w) and change(w, e). In this way the whole collection of legal moves can be defined:

```
change (e,w) .
change (w,e) .
```

```
move( [X,X,Goat,Cabbage] ,wolf, [Y,Y,Goat,Cabbage] ) :-
change (X,Y) .
move( [X,Wolf,X,Cabbage] ,goat, [Y,Wolf,Y,Cabbage] ) :-
change (X,Y) .
move( [X,Wolf,Goat,X] ,cabbage, [Y,Wolf,Goat,Y] ) :-
change (X,Y) .
move( [X,Wolf,Goat,C] ,nothing, [Y,Wolf,Goat,C] ) :-
change (X,Y) .
```

Next, configurations need to be tested for safety (nothing gets eaten). Here the predicate oneEq(X,Y,z) tests whether at least one of y or z is equal to x. If at least one of the goat or the wolf is on the same side as the man, and if at least one of the goat or the cabbage is on the same side as the man, then the configuration is safe:

```
oneEq(X,X,_) .
oneEq(X,_,X) .
```

```
safe( [Man,Wolf,Goat,Cabbage] ) :-
oneEq(Man,Goat,Wolf) ,
oneEq(Man,Goat,Cabbage) .
```

With move and safe, the puzzle can be solved. A solution is a starting configuration and a list of moves that takes you to the goal configuration. A solution from [e,e,e,e] would be the empty list. No moves are required from there. Otherwise, a solution is a list of moves with the property that the first move takes you to a safe configuration, and the rest of the list is a solution from there.

```
solution( [e,e,e,e] ,[] ) .
solution( Config, [Move|Rest] ) :-
move( Config, Move,NextConfig) ,
safe(NextConfig) ,
solution(NextConfig,Rest) .
```

Care is required with using this predicate to solve the puzzle, because it does not specify the length of the solution. (Unfortunately there is no built-in limit to the length of a possible solution—the man could just row back and forth with the goat forever) But if Prolog is asked for a solution of a specific length, say seven moves, it will oblige:

```
?- length(X,7), solution([w,w,w,w],X).
X = [goat, nothing, wolf, goat, cabbage, nothing, goat].
```

This is the solution Prolog found: first cross with the goat, then cross back empty, then cross with the wolf, then cross back with the goat (leaving the wolf on the east side), then cross with the cabbage (leaving the goat on the west side again), then cross back empty, and finally cross with the goat.

Planning a sequence of moves like this is a classic AI problem. Prolog found the answer easily. An important thing to notice here is that the Prolog program says nothing about how to search for the solution. The problem just had to be specified logically: Prolog's method of searching for proofs finds the solution from there. This is the kind of problem Prolog is especially good for. Chapter 22 has more examples. But before you can reliably apply Prolog to solve such problems, you have to understand Prolog's method of searching for proofs. You will see more about that in Chapter 20.

### 19.11 Conclusion

This chapter introduced some Prolog fundamentals:

- Terms: integers, real numbers, atoms, and compound terms.
- Facts, rules, and queries.
- Operators, as a special notation for compound terms.
- Lists: the [] atom, the . predicate, and special notation for list terms like [1,2,3] and [1,2,3|X].
- Some useful predefined predicates for lists: append, member, select, nth0, length, reverse, and sort.
- The anonymous variable _.
- The not predicate.

In addition, this chapter introduced the two important aspects of Prolog—declarative and procedural—and introduced the use of the SWI-Prolog language system. That is enough for you to be able to complete the exercises that follow.

In fact, you now know most of the syntax of Prolog. Subsequent chapters will show more Prolog programming techniques and more about how the Prolog language system proves things.

## Exercises

Define your answers to Exercises 1 through 6 in terms of the base relations parent(X, Y), female(X), and male(X). To test your code, define some parent facts like those in this chapter, along with appropriate female and male facts. But your solutions should be general enough to work with any set of such facts.

### Exercise 1
Define a mother predicate so that mother(X, Y) says that X is the mother of Y.

### Exercise 2
Define a father predicate so that father(X, Y) says that X is the father of Y.

### Exercise 3
Define a sister predicate so that sister(X, Y) says that X is a sister of Y. Be careful, a person cannot be her own sister.

### Exercise 4
Define a grandson predicate so that grandson(X, Y) says that X is a grandson of Y.

### Exercise 5
Define the firstCousin predicate so that firstCousin(X, Y) says that X is a first cousin of Y. Be careful, a person cannot be his or her own cousin, nor can a brother or sister also be a cousin.

### Exercise 6
Define the descendant predicate so that descendant(X, Y) says that X is a descendant of Y.

### Exercise 7
Define a third predicate so that third(X, Y) says that Y is the third element of the list X. (The predicate should fail if X has fewer than three elements.) Hint: This can be expressed as a fact.

### Exercise 8
Define a firstPair predicate so that firstPair(X) succeeds if and only if X is a list of at least two elements, with the first element the same as the second element. Hint: This can be expressed as a fact.

### Exercise 9
Define a del3 predicate so that del3(X, Y) says that the list Y is the same as the list X but with the third element deleted. (The predicate should fail if X has fewer than three elements.) Hint: This can be expressed as a fact.

### Exercise 10
Define a duplist predicate so that duplist(X, Y) says that X is a list and Y is the same list, but with each element of X repeated twice in a row. For example, if X is [1, 3, 2], Y should be [1, 1, 3, 3, 2, 2]. If X is [], Y should be []. Check that your predicate works in both directions—that is, check that it works on queries like duplist(X, [1, 1, 3, 3, 2, 2]) as well as on queries like duplist([1, 3, 2], Y).

### Exercise 11
Define a predicate isDuped so that isDuped(Y) succeeds if and only if Y is a list of the form of the lists Y in Exercise 10. That is, the predicate should succeed if and only if the first and second elements are equal, and the third and fourth elements are equal, and so on to the end of the list. It should fail for all odd-length lists.

### Exercise 12
Define the oddSize predicate so that oddSize(X) says that X is a list whose length is an odd number. Hint: You do not need to compute the actual length, or do any integer arithmetic.

### Exercise 13
Define the evenSize predicate so that evenSize(X) says that X is a list whose length is an even number. Hint: You do not need to compute the actual length, or do any integer arithmetic.

### Exercise 14
Define the prefix predicate so that prefix(X, Y) says that X is a list that is a prefix of Y. That is, each element of X is equal to (unifies with) the corresponding element of Y, but Y may contain additional elements after that. Check that your predicate works when X is uninstantiated: given a query like prefix(X, [1, 2, 3]), it should find all the prefixes of the list [1, 2, 3].

In Exercises 15 through 20, you should implement sets as lists, where each element of a set appears exactly once in its list, but in no particular order. Do not assume you can sort the lists. Do assume that input lists have no duplicate elements, and do guarantee that output lists have no duplicate elements.

### Exercise 15
Define the isMember predicate so that isMember(X, Y) says that element X is a member of set Y. Do not use the predefined list predicates.

### Exercise 16
Define the isUnion predicate so that isUnion(X, Y, Z) says that the union of X and Y is Z. Do not use the predefined list predicates. Your predicate may choose a fixed order for Z. If you query isUnion([1, 2], [3], Z) it should find a binding for Z, but it need not succeed on both isUnion([1],[2],[1,2]) and isUnion([1],[2],[2,1]). Your predicate need not work well when X or Y are unbound variables.

### Exercise 17
Define the isIntersection predicate so that isIntersection(X, Y, Z) says that the intersection of X and Y is Z. Do not use the predefined list predicates. Your predicate may choose a fixed order for Z. Your predicate need not work well when X or Y are unbound variables.

### Exercise 18
Define the isEqual predicate so that isEqual(X, Y) says that the sets X and Y are equal. Two sets are equal if they have exactly the same elements, regardless of the order in which those elements are represented in the set. Your predicate need not work well when X or Y are unbound variables.

### Exercise 19
Define the powerset predicate so that powerset(X, Y) says that the powerset of X is Y. The powerset of a set is the set of all subsets of that set. For example, consider the set A = [1,2,3]. It has various subsets: [1], [1,2], and so on. And of course the empty set [] is a subset of every set. The powerset of A is the set of all subsets of A:

```
[x | x ⊆ A] = [∅,[1],[2],[3],[1,2],[1,3],[2,3],[1,2,3]]
```

For your powerset predicate, if X is a list (representing the set), Y will be a list of lists (representing the set of all subsets of the original set). So powerset([1,2],Y) should produce the binding Y = [[1,2],[1],[2],[]] (in any order). Your predicate may choose a fixed order for Y. Your predicate need not work well when X is an unbound variable.

### Exercise 20
Define the isDifference predicate so that isDifference(X, Y, Z) says that the set Z contains the elements of X that do not also appear in Y. But unlike Exercises 16, 17, and 19, make a relation that works no matter what order Z is in. Your predicate need not work well when X or Y are unbound variables.

### Exercise 21
Try the man-wolf-goat-cabbage solution starting on page 412. (The code for this is also available on this book’s Web site, http://www.weber-labs.com/mpl.html.) Use this query:

```
length(X,7), solution([w,w,w,w],X).
```





在每个解之后使用分号来使其全部打印出来；也就是说，不断按分号，直到它最终说 `false`。如你所见，它会多次找到同一个解。它打印多少个解，其中有多少个是不同的？修改代码，使其只找到不同的解。（提示：问题出在 `oneEq` 谓词中。按原样编写，像 `oneEq(left,left,left)` 这样的目标可以以两种不同的方式证明。）

## 进一步阅读

以下书籍是学习 Prolog 的良好资源。本书前半部分介绍了该语言，并比本书涵盖了更多内容。后半部分侧重于 Prolog 在人工智能方面的应用——专家系统、规划、学习、游戏等。

Bratko, Ivan. *人工智能Prolog编程*. 第3版，波士顿，马萨诸塞州：Addison-Wesley，2000年。

## 第 20 章 再探 Prolog

### 20.1 引言

上一章，初探Prolog，表明它既有声明性方面，也有过程性方面。即使你不太理解过程性一面，也有可能编写Prolog代码，但这样做是冒险的。你很容易得到非终止或极其低效的解决方案，而在不理解Prolog实际工作原理的情况下修复它们，可能是一个令人沮丧的试错过程。本章侧重于Prolog的过程性方面。

本书交替安排了实践章节和抽象章节。本章偏离了该计划，但仅偏离了一点。它以三种不同但互补的视角开头，介绍Prolog的执行模型：Prolog语言系统如何使用程序来解决查询。本章的这一部分，虽然非常特定于Prolog，但需要一些抽象思考。作为节奏的变化，本章末尾将探讨Prolog编程的轻松一面。它将展示一些非常非声明性的、Prolog独有的肮脏技巧，并在一个更长的示例中应用它们。

![](img/59c71329d91531d37012d04b9ebf1704_435_0.png)

### 20.2 统一

Prolog执行模型的核心是一种称为统一的模式匹配技术。首先，替换是变量的绑定集合。当Prolog系统成功处理查询时，它会报告用于查找证明的查询项中变量的替换：

```
?- append([1,2], [3,4], Z).
Z = [1, 2, 3, 4].
```

在此示例中，Prolog报告说它可以使用将术语[1,2,3,4]替换为变量Z的替换来证明查询。Prolog在尝试证明查询时频繁使用替换；查询证明后它报告的那些仅是微小的样本。

替换将写为将变量映射到术语的函数，如下所示：

σ = {X->a, Y->f(a,b)}

使用希腊字母表示替换，以强调它们不是Prolog术语。替换由Prolog语言系统内部使用，但不会被Prolog程序直接操作。上面的示例是一个替换，它将变量X映射到术语a，并将变量Y映射到术语f(a,b)。

将替换应用于术语的结果是该术语的一个实例。例如，术语append([1,2], [3,4], [1,2,3,4])是使用替换{Z->[1,2,3,4]}的术语append([1,2], [3,4], Z)的一个实例。当Prolog证明查询时，它会报告使查询项的可证明实例所需的替换。

如果存在某个替换σ（它们的统一者）使两个Prolog术语t1和t2相同，即σ(t1) = σ(t2)，则称这两个术语可以统一。1 例如：

- a和b不能统一
- f(X,b)和f(a,Y)可以统一：一个统一者是{X->a, Y->b}
- f(X,b)和g(X,b)不能统一
- a(X,X,b)和a(b,X,X)可以统一：一个统一者是{X->b}
- a(X,X,b)和a(c,X,X)不能统一
- a(X,f)和a(X,f)可以统一：一个统一者是{}

1. 许多作者使用替换的后缀表示法，写作tσ而不是σ(t)。这意味着同一件事：将替换应用于术语的结果。

可以统一的两个术语可能有多个统一者。例如，术语parent(X, Y)和parent(fred, Y)可以统一。一个统一者是σ1 = [X->fred]，另一个是σ2 = [X->fred, Y->mary]。统一者σ1只做足够的替换来使术语统一，将它们都转换为术语parent(fred, Y)，这是两个原始术语的一个公共实例。统一者σ2做了不必要的更多替换，将它们都转换为公共实例parent(fred, mary)。

哪一个更受青睐？Prolog语言系统希望仅在证明查询时才绑定变量，因此它选择像σ1这样的统一者，只做足够的替换来使术语统一。这样的统一者称为MGU——最一般统一者。为了更正式地定义MGU，我们可以说，如果术语x2是术语x1的实例，但x1不是x2的实例，则术语x1比术语x2更一般。例如，parent(fred, Y)比parent(fred, mary)更一般。那么，两个术语t1和t2的统一者σ1是MGU，当且仅当不存在其他统一者σ2，使得σ2(t1)比σ1(t1)更一般。

给定的一对术语可能有多个MGU吗？嗯，是的，尽管差异很小。延续前面的示例，术语parent(X, Y)和parent(fred, Y)也有统一者σ3 = [X->fred, Y->Z]。这个统一者将两个术语都转换为公共实例parent(fred, Z)。这并不比统一者σ1 = [X->fred]的结果parent(fred, Y)更不一般。事实上，两个结果除了变量名称外是相同的。对于MGU来说，情况总是如此：一对术语的所有MGU除了重命名变量的方式外都是相同的。³

统一是Prolog程序的关键实用工具。

- 其他语言有参数传递机制，而Prolog有统一。在目标reverse([1,2,3|X])中，统一是将列表[1,2,3]传递给reverse谓词，并将结果列表[3,2,1]绑定到变量X的方式。
- 其他语言有赋值，而Prolog有统一。目标X=0使用统一将X绑定到0。
- 其他语言有数据构造器，而Prolog有统一。目标X=[1,[2,3]]使用统一将X绑定到新构造的列表[1,2,3]。
- 其他语言有数据选择器，而Prolog有统一。目标[1,2,3] =.. [X,Y]使用统一将X绑定到1，将Y绑定到列表[2,3]。

2. 人们有时会提到两个术语的MGU，仿佛它是唯一的，但理解实际上存在一整个MGU家族，它们仅在变量名称方面有所不同。

#### 发生检查

当你试图统一两个术语，其中一个是变量时，通常很容易找到MGU。例如：

- X和b可以统一：一个MGU是[X->b]
- X和f(a, g(b, c))可以统一：一个MGU是[X->f(a, g(b, c))]
- X和f(X, a, Y)可以统一：一个MGU是[X->f(a, Y)]

你可能会得出结论，对于变量X和任何术语t，X和t的MGU是[X->t]。这有一个重要的例外：如果t是包含相同变量X的复合术语，那么它根本不能与X统一。例如，考虑术语X和f(X)。很明显，无论你用什么术语替换X，术语X和f(X)都不会相同。特别是，替换[X->f(X)]毫无帮助。应用于X时它给出f(X)，应用于f(X)时它给出f(f(X))。因此，在得出可以使用[X->t]统一变量X和术语t的结论之前，必须检查这种特殊情况。这称为发生检查——检查特定变量X是否出现在术语t中。

发生检查是查找任何两个术语MGU的任何算法的一部分。这样的算法确实需要相当频繁地执行发生检查。由于统一速度是Prolog系统整体速度的关键因素，并且发生检查在实际Prolog程序中很少失败，因此大多数Prolog系统在没有发生检查的情况下实现统一。这是Prolog程序员为速度而容忍的弱点。

Prolog系统统一中这种弱点的可见症状是，它在应该因发生检查而失败的统一上会表现错误；例如，它可能会陷入无限循环，或者声称术语可以统一并为它们生成一个（有缺陷的）统一者。除非你特意去寻找，否则你可能永远不会看到这种行为。但仅举个例子，考虑预定义的append谓词：

```
append([], B, B).
append([Head|TailA], B, [Head|TailC]) :-
    append(TailA, B, TailC).
```

以下是append的一个奇怪查询：它要求一个列表X，其头是原子a，其尾再次是列表X。不存在这样的列表，但查询仍然成功：

```
?- append([], X, [a|X]).
X = [a|*].
```





append 中的第一个子句是证明中涉及的唯一一个。Prolog 系统尝试将查询项与事实项 `append([], B, B)` 进行统一。在此过程中，它尝试将 `X` 与 `[a | X]` 进行统一。如果它正在执行发生检查，那么在那一点就会失败。但事实并非如此，它也没有执行。从某种意义上说，这个答案甚至说得通。SWI Prolog 打印为 [a **] 的内容是一个循环项，即由 a 组成的循环链表。这可以被视为一个无限的 a 列表，并且可以被认为满足查询，因为无限的 a 列表是一个头部是原子 a、尾部是……无限的 a 列表的列表！Prolog 的 ISO 标准规定，两个本应因发生检查而失败的项的统一结果是未定义的。这意味着 Prolog 语言系统可以跳过发生检查，而 Prolog 程序员不得依赖其结果。

### 20.3 过程视图

将每个规则视为证明特定类型目标的过程，有助于你理解 Prolog 的工作原理。考虑这个简单的规则：

```
p :- q, r.
```

这个规则可以被视为证明目标的过程：要证明一个目标，先将其与 p 统一，然后证明 q，再证明 r。如果这三个步骤都成功，则目标被证明。如果这三个步骤中任何一个失败，则无法使用此过程证明目标。

事实也可以被视为过程。考虑这个事实：

```
s.
```

从过程视角来看，它可以被视为证明目标的过程：要证明一个目标，将其与 s 统一。如果此步骤成功，则目标被证明。否则，无法使用此过程证明目标。

这个程序给出了证明目标项 p 的完整方法：

```
p :- q, r.
q :- s.
r :- s.
s.
```

当使用此程序尝试目标 p 时，Prolog 系统采取的步骤序列从过程角度很容易想象。这有点像在 Java 系统中调用此程序中的方法 p 时采取的步骤序列：

```
boolean p() { return q() && r(); }
boolean q() { return s(); }
boolean r() { return s(); }
boolean s() { return true; }
```

同样，考虑当使用此程序尝试目标 p 时，Prolog 系统采取的步骤序列：

```
p :- p.
```

这是一个无限循环，有点像在 Java 系统中调用此程序中的方法 p 时采取的步骤序列：

```
boolean p() { return p(); }
```

不幸的是，Prolog 的过程视图很少能如此简单地与传统的过程执行相平行。有两个主要的复杂因素：回溯和替换。

### 回溯

首先来看回溯。考虑这个程序（子句已编号以便日后参考）：

```
1. p :- q, r.
2. q :- s.
3. q.
4. r.
5. s :- 0=1.
```

这个程序给出了证明目标 q 的两个不同过程。Prolog 会使用哪一个？答案是 Prolog 使用回溯来按给定顺序探索过程调用的所有可能目标，直到找到调用者所需的成功次数或穷尽所有可能性。在上面的示例中，对于目标项 p，Prolog 按照子句 1 的过程，首先尝试证明 q。为此，它按照子句 2 的过程，尝试证明 s。为此，它按照子句 5 的过程，尝试证明 0=1。这失败了，因此它寻找任何其他证明 s 的过程。没有这样的过程，因此它回溯到较早的点，并寻找任何其他证明 q 的过程。现在它在子句 3 中找到了证明 q 的过程，从那里开始，其余的证明过程顺利进行。

### 替换

Prolog 执行模型中的另一个主要复杂因素是替换。之前的示例没有变量，但没有现实的 Prolog 程序如此简单。过程在执行过程中会为变量计算替换。初始替换是目标项和子句头部的 MGU。规则中每个条件的证明都会提供额外的替换。在尝试证明规则中的条件之前，直到该点为止的所有替换都会应用于它。

例如，考虑这个带有替换注释的规则：

```
σ₁      σ₂      σ₃
p ( f ( Y ) ) :- q ( Y ) , r ( X ( Y ) ).
```

这个 p 的过程计算了所示的三个替换。第一个，σ₁，是 p 的初始替换：即正在证明的目标与规则头项 p ( f ( Y ) ) 的 MGU。此替换应用于第一个条件，因此系统尝试作为第一个条件证明的不是 q ( Y )，而是 σ₁ ( q ( Y ) )。证明这个第一个条件会产生下一个替换 σ₂。现在两个替换都应用于第二个条件，因此系统尝试作为第二个条件证明的不是 r ( Y )，而是 σ₂ ( σ₁ ( r ( X ) ) )。证明那个第二个条件会产生下一个替换 σ₃。最后，所有三个替换被组合，形成一个新的替换 σ，使得对于任何项 x，σ(x) = σ₃(σ₂(σ₁(x)))。这是 p 的过程将返回给其调用者的替换——即用于使原始目标项的可证明实例的替换。

替换和回溯协同工作。回溯尝试证明目标的不同方式。每种方式都会产生自己的一系列替换。考虑这个程序（已编号以便日后参考），其中包含刚才检查过的相同的 p 规则：

```
1. p ( f ( Y ) ) :- q ( Y ) , r ( X ( Y ) ).
2. q ( g ( Z ) ) .
3. q ( h ( Z ) ) .
4. r ( h ( a ) ) .
```

让我们从目标项 p ( X ) 开始。Prolog 使用子句 1 的过程来证明它。Prolog 从替换 σ₁ = [X ← f ( Y ) ] 开始，这是目标项和子句 1 头部的 MGU。现在它推进到规则的第一个条件。它尝试使用子句 2 的过程来证明 σ₁(q ( Y ))，这实际上就是 q ( Y )。这个目标与事实的 MGU 是 σ₂ = [Y ← g ( Z ) ]。此替换被返回到 p 的过程。下一步是尝试证明 σ₂(σ₁(r ( Y )))，即项 r ( g ( Z ) )。r 的唯一子句是一个与该目标不统一的事实，因此失败。回溯时，Prolog 寻找任何其他证明 q ( Y ) 的方式，并找到一种使用子句 3 的过程。这个目标与事实的 MGU 是 σ₂ = [Y ← h ( Z ) ]——这是一个不同的 σ₂，因为系统已回溯到第一个 σ₂ 被找到之前的点。此替换被返回到 p 的过程。下一步是尝试证明 σ₂(σ₁(r ( Y )))，现在是项 r ( h ( Z ) )。Prolog 在子句 4 中找到该事实；该目标与该事实的 MGU 是 σ₃ = [Z ← a]。此替换被返回到 p 的过程。将所有三个替换应用于原始目标项的结果给出了实际被证明的目标实例：\(\sigma_3(\sigma_2(\sigma_1(X))) = p(f(h(a)))\)。

如前例所示，你不仅要考虑控制流，还要考虑替换流。将 Prolog 子句视为过程，替换就像这些过程的隐藏参数。它们将信息从目标项传递到过程，从规则中的每个条件传递到下一个条件，最后再传递出来。一旦你掌握了过程视图，它就相当直观且易于使用。但它并没有真正正确地解释回溯。它只是让 Prolog 系统以某种方式按给定顺序探索过程调用的所有可能目标。现在让我们转向一种不同的思考 Prolog 工作方式的方法，一种更具体地涉及回溯的方法。

### 20.4 实现视图

为了对 Prolog 的执行模型有一个互补的视角，让我们转向一个简单的 Prolog 解释器实现。

### 归结步骤

这个解释器使用的基本步骤是一个称为 _归结_ 的操作。归结将程序中的一个子句应用于待证明的目标项列表，以取得一步进展。这里它被实现为一个函数，该函数接受程序中的一个子句和一组待证明的目标项，并返回一个新的目标项列表：

```
function resolution(clause, goals):
    let sub = the MGU of head(clause) and head(goals)
    return sub(tail(clause) concatenated with tail(goals))
```

这个伪代码实现将子句 \(c\) 视为项列表。对于规则，列表包含头项，后跟条件。对于事实，列表仅包含一个事实项。伪代码以通常的列表处理意义使用 _头部_ 和 _尾部_ 术语：_头部_ 是列表的第一个元素，_尾部_ 是第一个元素之后的所有其余元素。

如你所见，_归结_ 从目标列表中删除一个项（第一个），并用零个或多个项替换它（规则的条件）。而且，非常重要的是，它将统一规则头和目标项的 MGU 应用到新的目标列表中的所有项。当然，这只有在子句的头部和



目标列表的头部实际上是可以统一的——调用归结的方在调用前应当验证这一点。

假设有一个目标列表 p(X), s(X) 和一条规则 p(f(Y)) :- q(Y), r(Y)。应使用归结得到一个新的目标列表。此调用，

```
resolution([p(f(Y)), q(Y), r(Y)], [p(X), a(X)])
```

将子句的头部 p(f(Y)) 与列表中的第一个目标 p(X) 进行统一。统一子是替换 {X <- f(Y)}。然后它通过将规则的条件与目标列表的尾部拼接来形成一个新的目标列表，并将替换应用到列表中的每个项上。得到的项列表是 [q(Y), r(Y), s(f(Y))]。

### Prolog 解释器

归结步骤由 Prolog 解释器使用，该解释器实现为一个名为 solve 的函数。这个 solve 函数接受一个名为 goals 的参数，它是一组待证明的目标项列表。每次 solve 通过将目标项列表归约为空列表来找到证明方法时，它就会调用名为 succeed 的函数来报告成功。当它尽可能多地这样做后，它就会结束（不向其调用者返回任何值）。

```
function solve(goals)
if goals is empty then succeed()
else for each clause c in the program, in order
    if head(c) does not unify with head(goals) then do nothing
    else solve(resolution(c, goals))
```

从这个实现可以看出，每次以非空目标列表调用 solve 时，它都会按顺序查看程序中的每个子句，并对其做两件事之一。如果子句的头部与第一个目标项不统一，则该子句什么都不发生。否则，通过归结形成一个新的目标列表，solve 递归调用自身来求解新的目标列表。

让我们检查此过程在前一个程序上的行为：

- 1. p(f(Y)) :- q(Y), r(Y).
- 2. q(g(Z)).
- 3. q(h(Z)).
- 4. r(h(a)).

3. Prolog 语言系统并非唯一使用归结的程序。已实现许多基于归结的定理证明系统。Prolog 应用归结的方式总是选择目标项列表中的第一个项进行操作，并将该列表视为栈。这只是归结的许多可能顺序之一。不同的归结顺序会导致效率和能力不同的推理技术。

要求解初始查询 p(X)，请对 solve 进行初始调用：

```
solve([p(X)])
```

该调用依次查看四个子句中的每一个。第一个子句的头部与 p(X) 统一，因此调用归结来应用归结步骤并生成一个新的目标列表。新列表 [q(Y), r(Y)] 非空，因此 solve 在该新列表上递归调用自身。让我们推迟查看该递归调用中发生的事情——无论它在那里做什么，solve 然后继续检查程序中的其他三个子句。它们与 p(X) 不统一，因此对于这些子句什么都不发生。到目前为止，solve([p(X)]) 的行为可以总结如下：

```
solve([p(X)])
1. solve([q(Y), r(Y)])
   ...
2. nothing
3. nothing
4. nothing
```

这显示了 solve 循环的四次迭代，每个子句一次。第一次产生一个递归调用，其他三次什么都不做。

该递归调用 solve([q(Y), r(Y)]) 会发生什么？同样，它尝试程序中的每个子句，试图与第一个目标项 q(Y) 统一。这一次，第二和第三个子句都可以使用，因此有两个递归调用。同样，让我们推迟查看这两个递归调用的行为，并总结到目前为止关于整个执行的已知情况：

```
solve([p(X)])
1. solve([q(Y), r(Y)])
   1. nothing
   2. solve([r(g(Z))])
      ...
   3. solve([r(h(Z))])
      ...
   4. nothing
2. nothing
3. nothing
4. nothing
```

这些新递归调用中的第一个尝试了所有四个子句却徒劳无功；没有子句的头部与 r(g(Z)) 统一。最终的递归调用也尝试了所有四个子句，寻找与 r(h(Z)) 匹配的项。前三个子句不统一，但第四个子句统一。此外，使用此规则的归结步骤的结果是一个空目标列表，因此 solve 调用 succeed 函数来报告成功证明。以下是 solve([p(X)]) 的完整跟踪：

```
solve([p(X)])
1. solve([q(Y), r(Y)])
   1. nothing
   2. solve([r(g(Z))])
      1. nothing
      2. nothing
      3. nothing
      4. nothing
   3. solve([r(h(Z))])
      1. nothing
      2. nothing
      3. nothing
      4. solve([]) --> success!
   4. nothing
2. nothing
3. nothing
4. nothing
```

### 收集替换

solve 过程与 Prolog 语言系统实际做法的一个重要区别在于：它通过调用 succeed 报告每个找到的成功，但没有方法报告它用来找到该成功的替换，而真正的 Prolog 语言系统必须这样做。它甚至不收集所有替换；它只是立即将它们应用到目标列表上。修复此问题并使过程行为更像真正的 Prolog 语言系统的一种方法是，将原始查询作为参数传递给 solve 和归结。每次归结将替换应用到目标列表时，它也将相同的替换应用到原始查询上。这样就收集了所有替换的效果，并将实际被证明的查询实例传递给成功：

```
function resolution(clause, goals, query):
   let sub = the MGU of head(clause) and head(goals)
   return sub(tail(clause) concatenated with tail(goals), sub(query))
```

```
function solve(goals, query)
   if goals is empty then succeed(query)
   else for each clause c in the program, in order
      if head(c) does not unify with head(goals) then do nothing
      else solve(resolution(c,goals, query))
```

这现在生成与之前相同的跟踪，但带替换的查询项作为新参数传递，并最终传递给 succeed：

```
solve([p(X)], p(X))
1. solve([q(Y), r(Y)], p(f(Y)))
   1. nothing
   2. solve([r(g(Z))], p(f(g(Z))))
      1. nothing
      2. nothing
      3. nothing
      4. nothing
   3. solve([r(h(Z))], p(f(h(Z))))
      1. nothing
      2. nothing
      3. nothing
      4. solve([], p(f(h(a))))
   4. nothing
2. nothing
3. nothing
4. nothing
```

想象 succeed 函数打印被证明查询中使用的替换，然后给用户机会按 Enter（退出）或输入分号（获取更多解）。如果用户输入分号，solve 只是返回，solve 函数继续寻找解。如果用户按 Enter，solve 中止搜索，例如通过抛出异常。有了这个，你就得到了一个行为非常像任何 Prolog 语言系统的东西。

这种对 Prolog 执行模型的视图足够精确，可以实现（尽管它仍缺少一个重要步骤，将在下一节中展示）。事实上，早期的 Prolog 实现通常像 solve 这样工作。这种可实现性取决于你的视角，是这种 Prolog 视图的优点或缺点。拥有一个无歧义的 Prolog 视图很好。然而，现代 Prolog 编译器不以这种方式工作；它们通过非常不同的技术产生相同的行为。接下来，你将看到一个更通用的视图，适用于所有正确的 Prolog 实现。

### 20.5 抽象视图——证明树

你在上一节中看到的 solve 跟踪是找到 Prolog 执行的一种较少特定于实现的视图的关键。无论 Prolog 系统如何实现，它都必须以某种方式按相同顺序探索相同的可能证明。如果你能清晰地定义该顺序，那么你就掌握了 Prolog 的精髓。

### 证明树定义

给定程序和查询项列表的证明树定义如下：

- 证明树包含两种节点，称为 nothing 节点和 solve 节点。
- 每个 nothing 节点是叶节点（即，它在树中没有子节点）。
- 每个 solve 节点包含一个项列表。如果该列表为空，则 solve 节点是叶节点。否则，solve 节点按顺序为程序中的每个子具有一个子节点。如果给定子句与该 solve 节点处列表的头部不统一，则相应的子节点是 nothing 节点。否则，相应的子节点是 solve 节点，包含通过应用归结步骤从当前项列表和子句形成的项列表。
- 树的根是包含查询项列表的 solve 节点。

这与前一个 solve 函数的行为非常吻合。树中的每个 solve 节点记录 solve 函数调用中的 goals 参数。节点的子节点记录该 solve 函数调用对程序中每个子句所做的操作。将上一节中的跟踪排列为树，就得到了刚才定义的证明树。例如，让我们再次查看查询 [p(X)] 和这个程序：

```
1. p(f(Y)) :- q(Y), r(Y).
2. q(g(Z)).
3. q(h(Z)).
4. r(h(a)).
```

以下是该查询的证明树：

![](img/59c71329d91531d37012d04b9ebf1704_447_0.png)





请注意，每个非叶节点都有四个子节点——分别对应程序中的每个子句，按顺序排列。证明树与上一节中 solve 函数的跟踪完全匹配。一旦理解这种联系，你可能更愿意使用隐藏 nothing 节点的证明树。有些人这样绘制它们：

![](img/59c71329d91531d37012d04b9ebf1704_448_0.png)

这种压缩形式为每个与第一个目标项统一的子句头显示一个子节点，而不是为程序中的每个子句显示一个子节点。

证明树可用于对 Prolog 的执行模型给出更抽象的描述：

> 给定一个程序和一个查询，Prolog 语言系统必须按照证明树的深度优先、从左到右遍历顺序来操作。

它不必使用上一节的方法来探索证明树。它不必实际构建证明树。但它必须按照证明树顺序找到成功。不仅如此：它必须按照证明树顺序使用子句，即使在不导致成功的树分支中也是如此。如下文所示，Prolog 子句可能具有副作用，例如在屏幕上打印或修改数据库。这些副作用必须按照证明树顺序发生。

### 无限证明树

根据上述定义，证明树很容易是无限的。例如，考虑这个程序：

```
p :- p.
p.
```

以下是查询 p 的部分无限证明树：

![](img/59c71329d91531d37012d04b9ebf1704_449_0.png)

每个 solve 节点有两个子节点，分别对应程序中的两个子句。第一个子句保持目标列表不变；第二个子句解决它。很明显存在 p 的成功证明——事实上，有无数个这样的证明。但同样很明显，在对证明树进行深度优先、从左到右的访问时，Prolog 语言系统永远找不到其中任何一个。相反，它将沿着那条无限的最左路径继续前进。

更改程序中子句的顺序会更改证明树中子节点的顺序。这不会改变它是否是无限证明树，但可能会极大地改变 Prolog 的行为。例如，假设前一个程序重新排序如下：

```
p.
p :- p.
```

现在，证明树虽然仍然包含所有相同的元素并且仍然是无限的，但形状不同：

![](img/59c71329d91531d37012d04b9ebf1704_449_1.png)

在这个证明树中，Prolog 语言系统将立即找到 p 的证明。虽然证明树仍然是无限的，但深度优先、从左到右的遍历会在不尝试访问那条无限路径的情况下找到一个证明。（下一章在研究成本模型时，将展示重新排序程序的子句或规则中的条件的一些方法，这些方法可用于使程序更高效。）

### 变量重命名

Prolog 执行模型的所有三种先前视图都缺少一个小但关键的要素：变量重命名。这些模型在所选示例上有效，但在其他示例上会失败。以下是一个显示问题的示例，使用第 19 章中的这个 reverse 谓词：

```
reverse( [ ] , [ ] ).
reverse( [Head|Tail] , X ) :-
    reverse( Tail , Y ) ,
    append( Y , [Head] , X ) .
```

这是为 reverse( [1,2] , X ) 指定的证明树。在这个树中，每个以 reverse 作为第一个目标项的 solve 节点都有两个子节点，分别对应上述两个子句。由于没有显示 append 的谓词，每个以 append 作为第一个目标项的 solve 节点都将只绘制一个子节点。该子节点要么是 nothing 节点（如果 append 无法求解），要么是 solve 节点（append 已求解，列表中其余目标相应替换）。

![](img/59c71329d91531d37012d04b9ebf1704_450_0.png)

显然，模型有问题。这个证明树说 reverse( [1,2] , X ) 没有解，但应该存在 [X->[2, 1]] 这样的解。哪里出错了？

第一个 solve 目标列表只有原始查询项。那里没有问题。第二个 solve 目标列表看起来也没问题。应该可以使用替换 [Y->[2], X->[2, 1]] 来求解这些目标。但到第三个目标列表时，肯定出了问题。没有针对变量 X 的单一替换可以满足该列表中的所有目标。

那个错误的目标列表是由解析步骤形成的，使用了之前的（正确）目标列表和 reverse 的（正确）规则。之前的目标列表是 [reverse ( [2], Y ), append( Y, [1], X )]

使用的规则是

```
reverse( [Head|Tail], X ) :-
    reverse( Tail, Y ),
    append( Y, [Head], X ).
```

请注意，目标列表和规则都包含名为 X 和 Y 的变量。问题就在这里：解析步骤将这两者合并，却没有意识到规则中的 X 和 Y 与目标中的 X 和 Y 不是同一个。它使用替换 [Head->2, Tail->[], Y->X] 将规则的头与第一个目标项统一，然后将相同的替换应用到新目标项的其余部分。这是一个错误：目标列表中的 Y 与规则中的 Y 不是同一个，不应该被映射到 X。

简而言之，模型没有注意 Prolog 的作用域规则：变量定义的作用域是包含它的子句。子句中的变量应与任何碰巧具有相同名称的其他变量独立。问题是，如果子句中的变量碰巧与目标项列表中的变量具有相同名称，则这些变量会被视为相同。请记住第 18 章中所示的影响宏展开的捕获现象。这里的问题是另一种捕获问题。

可以通过变量重命名来消除这个问题。每次使用子句时，都会为其提供一组全新的变量名称，不同于所有已使用的名称。例如，第一次使用 reverse 的子句时，变量可能会被重命名如下：

```
reverse( [Head1|Tail1], X1 ) :-
    reverse( Tail1, Y1 ),
    append( Y1, [Head1], X1 ).
```

第二次使用时，它可能会被重命名如下：

```
reverse( [Head2|Tail2], X2 ) :-
    reverse( Tail2, Y2 ),
    append( Y2, [Head2], X2 ).
```

为每次使用子句生成一组新名称，可以避免意外使用目标项列表中已出现的任何变量名称。遵循此策略，以下是一个新的正确证明树：

```
solve [reverse([1,2],X)]
nothing solve [reverse([2],Y1),
append (Y1,[1],X1)]
nothing solve [reverse([1],Y2),
append (Y2,[2],X2),
append([2],[1],X1)]
solve [append ([],[2],X2),
append (X2,[1],X1)] nothing
solve [append ([2],[1],X1)]
solve []
```

为了正确，Prolog 执行的所有三种视图都需要修改以包含相同的步骤。在使用程序中的子句之前，始终为其生成一组全新的变量。

### 20.6 Prolog 的轻松一面

本章花了大量时间试图掌握 Prolog 的执行模型。这是一个重要的练习，但也很费力。你可能开始觉得 Prolog 实在太麻烦了——全是统一和证明树，不够有趣。本节将介绍一些有趣的 Prolog 编程技巧。事实上，都是肮脏的技巧：这里介绍的所有技术都涉及副作用。

### 带引号的原子作为字符串

Prolog 中任何用单引号括起来的字符串都是一个项。事实上，这是一种你已经见过的项，因为它被视为一个大原子。原子 'abc' 与原子 abc 相同；它们只是书写同一事物的两种不同方式。但通过使用单引号，你可以编写包含空格的原子，例如 'hello world'。你还可以编写以大写字母开头的原子，例如 'Hello world'。尽管它以大写字母开头，但由于它是带引号的字符串，因此被视为原子而不是变量。使用这些带引号的原子是在 Prolog 中操作简单字符串的最简单方法。

带引号的原子可以包含 ML 和 Java 中使用的相同类型的反斜杠序列：\n 表示换行，\t 表示制表符，\' 表示单引号，\\ 表示反斜杠。





### 写入和读取

谓词 write(X) 是一个带有副作用的预定义谓词。从逻辑上讲，write(X) 对任何 X 都为真。但每当它被调用时，它会打印其参数 X：

```
?- write('Hello world').
Hello world
true.
```

预定义谓词 nl（无参数）开始新行。它与 write('\n') 的效果相同。

有一个对应的谓词 read(X) 用于读取键入的输入：

```
?- read(X).
|: hello.
X = hello.
```

在这个示例中，Prolog 系统用 | 提示输入，然后读取一个项。该项与读取参数 X 进行了统一。read 谓词要求用户输入一个 Prolog 项，末尾带有一个句点。Prolog 还有用于执行一般逐字符输入和输出的谓词，但 read 和 write 更易于使用。

write 的一个用途是调试。例如，这里有一个显然无法证明的谓词：

```
p :-
    append(X, Y, [1, 2]),
    X=Y.
```

append(X, Y, [1, 2]) 有三个解，但没有一个满足 X=Y，因此查询 p 注定会失败。要查看失败时究竟发生了什么，请在 p 的条件中插入一些 write，如下所示：

```
p :-
    append(X, Y, [1, 2]),
    write(X), write(' '), write(Y), write('\n'),
    X=Y.
```

现在让我们看看查询 p 的响应会发生什么：

```
?- p.
[] [1, 2]
[1] [2]
[1, 2] []
false.
```

Prolog 对 append(X, Y, [1, 2]) 得到的第一个解是 X = [], Y = [1, 2]。write 目标会打印出这些内容。但这并不是全部打印内容，因为最终条件 X=Y 失败。Prolog 系统会回溯，尝试 append 目标的另一个解以及更多解。每个解都会被 write 的调用打印出来。

### 断言和撤销

谓词 assert(X) 将项 X 作为事实添加到数据库中。例如：

```
?- green(light).
ERROR: toplevel: Undefined procedure: green/1
?- assert(green(light)).
true.
?- green(light).
true.
```

对应的谓词 retract(X) 从数据库中移除项 X：

```
?- green(light).
true.
?- retract(green(light)).
true.
?- green(light).
false.
```

撤销一个项并不一定会使其作为后续查询失败。上面的示例中确实如此，但这仅是因为当时数据库中证明 green(light) 的唯一方式被撤销了。如果还有另一种方式可以证明它——例如，如果 green(_) 也是数据库中的一个事实——那么查询 green(light) 仍然会成功。撤销一个项并不一定会使其无法证明；它只是从数据库中移除一个子句。如果你撤销一个未完全实例化的项，例如使用查询 retract(green(_))，数据库中第一个与被撤销项统一的内容将被移除，其余内容将保留。要撤销数据库中所有与给定项统一的内容，可以使用 retractall 谓词。例如，目标 retractall(green(_)) 会从数据库中移除所有一元的 green 事实。当你使用 consult 加载了一个谓词后，SWI-Prolog 不会允许 assert 或 retract 更改其定义。例如，如果你使用 consult 导入一个 parent 事实数据库，然后尝试使用 assert 添加事实 parent(fred, pebbles)，你会收到一条错误消息。并非所有 Prolog 系统都像 SWI-Prolog 那样对此如此讲究，即使在 SWI-Prolog 中，也有可能绕过此限制。但这些示例不需要这样做。它们将坚持使用 assert 和 retract 的简单应用，仅用于事实，仅用于程序中未以其他方式定义的谓词，并且仅在子句顺序无关紧要的情况下使用。

将 assert 和 retract 用作查询可能会令人困惑，因为它们会对当前程序进行即时修改。当程序在其自身规则的条件中使用 assert 和 retract 时，情况会更加令人困惑。这样的程序是自修改的，其行为可能非常难以推理。它不安全，完全不是声明式的，大多数实现也不会使其特别高效；但这种自修改行为的简单情况在 Prolog 中可能非常诱人，如下面的较长示例所示。

### 剪切

有一个名为剪切的特殊预定义谓词。剪切不带参数，简单地写作 !。从逻辑上讲，剪切非常简单：像谓词 true 一样，它总是成功。但在过程上，剪切非常微妙。它用于消除回溯。

这里我们只考虑剪切的一种简单用法——即作为规则中的最后一个条件。（剪切也可能出现在规则的其他位置，但本书不会考虑这种更一般的情况。）假设 Prolog 系统尝试使用以下规则来解决目标 p：

```
p :- q1, q2, ..., qj, !.
```

如果 Prolog 成功解决了前面的条件 q1 到 qj，它会遇到最后的剪切。剪切会成功，但它也指示 Prolog 不能回头：不能回溯来查找 q1 到 qj 的其他解，也不能尝试其他与该子句头最初匹配的目标 p 的子句。实际上，使用此规则为给定目标找到的第一个解将是该目标找到的最后一个解。程序中出现的任何后续 p 子句仅在当前子句失败时才会被尝试。

这是一个简单的示例。首先，一个没有剪切的程序：

```
p :- member(X, [a,b,c]), write(X).
p :- write(d).
```

使用此程序和目标 p，Prolog 显示其正常的回溯行为。使用第一个子句有三个解，使用第二个子句还有一个解：

```
?- p.
a
true ;
b
true ;
c
true ;
d
true.
```

在第一个规则末尾添加剪切会改变此行为。我们的程序变成这样：

```
p :- member(X,[a,b,c]), write(X), !.
p :- write(d).
```

现在它只找到一个解：

```
?- p.
a
true.
```

注意，它不会回溯来查找使用第一个子句的其他解，也根本不会尝试第二个子句。

在实践中，剪切的用法可能非常微妙且容易出错。有些剪切（“绿色剪切”）放置在仅提高效率的位置——在无论如何都不会找到其他解的情况下，它们节省了回溯的时间和内存空间。其他剪切（“红色剪切”，如上面的例子）会更深刻地影响程序的行为，改变找到的解。这绝对是 Prolog 中非声明式的一部分。剪切是 Prolog 程序员有用且必要的工具，但必须谨慎使用。

### 冒险游戏

开发一个基于文本的小型冒险游戏将展示 Prolog 的轻松一面。要玩游戏，你输入命令在虚构世界中移动。程序从描述这个世界中所有地方开始：

```
/*
This is a little adventure game. There are three entities: you, a treasure, and an ogre. There are six places: a valley, a path, a cliff, a fork, a maze, and a mountaintop. Your goal is to get the treasure without being killed first.
*/
```

```
/*
First, text descriptions of all the places in
the game.
*/
description(valley,
    'You are in a pleasant valley, with a trail ahead.').
description(path,
    'You are on a path, with ravines on both sides.').
description(cliff,
    'You are teetering on the edge of a cliff.').
description(fork,
    'You are at a fork in the path.').
description(maze(_),
    'You are in a maze of twisty trails, all alike.').
description(mountaintop,
    'You are on the mountaintop.').
```

此示例包含注释。在 Prolog 中，% 之后一行上的所有内容以及 /* 和以下 */ 之间的所有内容都被视为注释。该示例定义了一个谓词 description(X,Y)，其中 X 是位置，Y 是描述该位置的字符串。位置包括 valley、path、cliff、fork 和 mountaintop，以及一些形式为 maze(X) 的位置。（本示例将使用 maze(0)、maze(1)、maze(2) 和 maze(3)，但所有迷宫位置都有相同的描述——这就是它成为迷宫的原因。）在报告玩家当前位置时将使用这些描述：

```
/*
report prints the description of your current
location.
*/
report :-
    at(you,X),
    description(X,Y),
    write(Y), nl.
```

这个 report 谓词使用条件 at(you,X) 来查找玩家当前位置 X。at 谓词尚未编写，但 Prolog 编程的一个好处是，在编写完整个程序之前，很容易测试程序片段。这里，使用 assert 和 retract 来建立一些 at 事实并测试 report 的结果行为：

```
?- assert(at(you,cliff)).
true.

?- report.
You are teetering on the edge of a cliff.
true.





?- retract(at(you,cliff)).
true.
```

```prolog
?- assert(at(you,valley)).
true.
```

```prolog
?- report.
You are in a pleasant valley, with a trail ahead.
true.
```

这个世界的地图需要指定各个地点之间的关系。例如，如果玩家在山谷中并向前移动，那么玩家会到哪里？一组connect事实用于建立这个地图：

```prolog
/*
These connect predicates establish the map.
The meaning of connect(X,Dir,Y) is that if you
are at X and you move in direction Dir, you
get to Y. Recognized directions are
forward, right, and left.
*/
connect(valley,forward,path).
connect(path,right,cliff).
connect(path,left,cliff).
connect(path,forward,fork).
connect(fork,left,maze(0)).
connect(fork,right,mountaintop).
connect(maze(0),left,maze(1)).
connect(maze(0),right,maze(3)).
connect(maze(1),left,maze(0)).
connect(maze(1),right,maze(2)).
connect(maze(2),left,fork).
connect(maze(2),right,maze(0)).
connect(maze(3),left,maze(0)).
connect(maze(3),right,maze(3)).
```

connect事实说明了玩家移动时会发生什么；例如，第一个事实表明从山谷向前走会到达小径。从分叉点向左走会到达maze(0)。从那里，玩家必须向左、向右、再向左才能回到分叉点。其他移动序列只是在迷宫中漫游。

connect事实确定了允许的移动。为了执行这些移动，定义了一个move谓词：

```prolog
/*
move(Dir) moves you in direction Dir, then
prints the description of your new location.
*/
move(Dir) :-
    at(you,Loc),
    connect(Loc,Dir,Next),
    retract(at(you,Loc)),
    assert(at(you,Next)),
    report,
    !.

/* But if the argument was not a legal direction,
print an error message and don't move.
*/
move(_) :-
    write('That is not a legal move.\n'),
    report.

/* Shorthand for moves.
*/
forward :- move(forward).
left :- move(left).
right :- move(right).
```

move的第一个子句处理合法移动。如果玩家从给定位置（Loc）开始，并且connect谓词表明从该位置沿请求方向移动会到达新位置Next，那么这就是一个合法移动。通过撤销旧事实at(you, Loc)并断言新事实at(you, Next)来移动玩家，然后报告新位置可见的内容。该子句末尾有一个最终的剪切，因此只有在第一个子句失败时（即Dir不是合法移动时）才会使用move的第二个子句。move的第二个子句打印错误消息且不移动玩家。还定义了forward、left和right谓词，只是为了让玩家少敲几个字。以下是迄今为止代码的演示：

```prolog
?- assert(at(you,valley)).
true.
```

```prolog
?- forward.
You are on a path, with ravines on both sides.
true.
```

```prolog
?- forward.
You are at a fork in the path.
true.
```

```prolog
?- forward.
That is not a legal move.
You are at a fork in the path.
true.
```

接下来，游戏中包含一个食人妖，如果玩家与其相遇，它会以一种奇特而血腥的方式杀死玩家：

```prolog
/*
If you and the ogre are at the same place, it
kills you.
*/
ogre :-
    at(ogre,Loc),
    at(you,Loc),
    write('An ogre sucks your brain out through\n'),
    write('your eye sockets, and you die.\n'),
    retract(at(you,Loc)),
    assert(at(you,done)),
    !
/*
But if you and the ogre are not in the same place,
nothing happens.
*/
ogre.
```

ogre目标总是成功：如果玩家和食人妖在同一位置，它通过杀死玩家来成功；否则什么也不做。请再次注意使用最终剪切来获得这种“否则”行为：只有当ogre目标使用第一个子句失败时，才会使用第二个子句。每次玩家（或食人妖）移动后都需要调用此谓词。类似的方法可用于实现宝藏（玩家找到它即获胜）和悬崖（玩家去那里就会掉下去死亡）的特殊行为：

```prolog
/*
If you and the treasure are at the same place, you
win.
*/
treasure :-
    at(treasure,Loc),
    at(you,Loc),
    write('There is a treasure here.\n'),
    write('Congratulations, you win!\n'),
    retract(at(you,Loc)),
    assert(at(you,done)),
    !
/*
But if you and the treasure are not in the same
place, nothing happens.
*/
treasure.
/* If you are at the cliff, you fall off and die.
cliff :-
    at(you,cliff),
    write('You fall off and die.\n'),
    retract(at(you,cliff)),
    assert(at(you,done)).
*/
/* But if you are not at the cliff nothing happens.
cliff.
*/
```

胜负通过建立一个特殊的at事实来处理：at(you,done)。游戏的主循环允许用户移动，直到达到at(you,done)：

```prolog
/*
Main loop. Stop if player won or lost.
*/
main :-
    at(you,done),
    write('Thanks for playing.\n'),
    !.
/*
Main loop. Not done, so get a move from the user
and make it. Then run all our special behaviors.
Then repeat.
*/
main :-
    write('\nNext move - '),
    read(Move),
    call(Move),
    ogre,
    treasure,
    cliff,
    main.
```

这使用了一个之前未见过的预定义谓词：call(X)将术语X（无论它是什么）视为一个目标。这允许程序获取用户输入的移动并运行它。现在游戏几乎准备就绪。只需要一个谓词来带着一些初始事实启动游戏：

```prolog
/*
This is the starting point for the game. We
assert the initial conditions, print an initial
report, then start the main loop.
*/
go :-
    retractall(at(_,_)), % clean up from previous runs
    assert(at(you,valley)),
    assert(at(ogre,maze(3))),
    assert(at(treasure,mountaintop)),
    write('This is an adventure game. \n'),
    write('Legal moves are left, right, or forward.\n'),
    write('End each move with a period.\n\n'),
    report,
    main.
```

请注意初始的retractall——如果程序要运行多次，这是一个重要步骤，因为游戏不应该以数据库中仍有旧的at事实开始。以下是完整游戏的示例运行：

```prolog
?- go.
This is an adventure game.
Legal moves are left, right, or forward.
End each move with a period.

You are in a pleasant valley, with a trail ahead.

Next move - forward.
You are on a path, with ravines on both sides.

Next move - forward.
You are at a fork in the path.

Next move - right.
You are on the mountaintop.
There is a treasure here.
Congratulations, you win!
Thanks for playing.
true.
```

这是一个简单的游戏，但很容易扩展，如果你做练习6，你就会看到。

对于这种程序，Prolog的过程视图是完美的。程序对统一的使用是微不足道的。此外，它从不真正回溯；在必要时已使用剪切，以确保每个谓词最多只能成功一次。

该游戏程序利用了在第19章中强调的Prolog的一个特点：一切皆为术语。Prolog程序是一组术语。Prolog程序操作的数据也表示为术语。程序可以选择在代码和数据之间保持严格的划分，但语言并不强制执行这一点。这个游戏程序利用了这种灵活性。例如，它将原子`ogre`作为事实`at(ogre, maze(3))`中的数据，但作为谓词`ogre`中的代码。它读取玩家输入的命令，在`read(Move)`中将其视为数据，然后立即将同一术语在`call(Move)`中视为代码。它使用`assert`更改数据库，从而修改其自身代码。

### 20.7 结论

本章介绍了Prolog执行模型的三种不同视图。这只是另一种说法，即本章介绍了Prolog语义的三种不同定义。语义是编程语言定义中描述程序如何工作（即其行为和意义）的部分。本章试图阐明的就是这一点。

为任何编程语言定义语义都是困难的。本章所展示的内容是对一些典型困难的良好介绍。如果你试图做出清晰直观的描述（如Prolog的过程视图），你往往会得到一些并非真正严格、详细定义语言工作方式的东西。制定严格、详细定义的一种方法是描述如何为该语言实现一个解释器（如实现视图）。这里的缺点是，你最终得到的是对特定实现的描述，而不是对正在实现的语言的定义。为了解决这个问题，你可以尝试制定一个足够抽象的定义，以准确说明该语言的实现正确意味着什么，而不谈论实现机制。这里的问题（如证明树视图）是，你最终会得到一些如此抽象的东西，以至于难以思考。你将在第23章中看到更多关于定义编程语言语义的一般问题；这是一个至今尚无完全令人满意的解决方案的问题。

本章还展示了Prolog的轻松一面：一些该语言独有的肮脏编程技巧。Prolog使编写自修改代码以及打破代码与数据之间的界限变得独特容易。Prolog不要求程序员使用此类技巧。对于严肃的Prolog编程，最好避免使用它们，并尽可能编写声明式的程序。但谢天谢地，编程并不总是必须严肃的。





## 练习

### 练习 1

在以下每个消解步骤中，使用的最一般统一（MGU）是什么，产生的新目标项列表是什么？

- a. resolution ([p,q,r], [p,x,y])
- b. resolution ([p|a], [p|X])
- c. resolution ([p X,b ; q X] , [p a,Y ; r(Y)])
- d. resolution ([append ([], B,B) , [append (X,Y,[1,2])]])
- e. resolution ([append ([Head|TailA] , B , [Head|TailC]) ,
  append (TailA,B,TailC) ,
  [append (X,Y,[1,2])]])

### 练习 2

考虑以下 append 谓词：

```
append([], B, B).
append([Head|TailA] , B , [Head|TailC]) :-
append(TailA, B, TailC).
```

使用本章的实现视图，展示 solve ( [append (X, Y, [1, 2])] ) 的跟踪。不要在第一次成功后停止——展示完整的跟踪，找出所有可能的解。使用第 422 页的 solve 版本，该版本不收集替换后的查询项。在每次使用 append 子句之前，注意重命名变量。

### 练习 3

重复练习 2，使用第 424 页的 solve 版本，该版本收集替换后的查询项。同样，在每次使用 append 子句之前，注意重命名变量。

### 练习 4

具有有限证明树的 Prolog 程序会永远运行吗？解释原因。如果答案是肯定的，给出这样的程序示例。一个不会永远运行的 Prolog 程序可以有无限证明树吗？解释原因。如果答案是肯定的，给出这样的程序示例。

### 练习 5

考虑以下 reverse 谓词：

```
reverse([], []).
reverse([Head|Tail], X) :-
reverse(Tail,Y),
append(Y, [Head], X).
```

为以下查询绘制证明树：reverse (X, [1, 2])。如第 430–431 页的示例所示，每个以 reverse 作为第一个目标项的求解器节点应有两个子节点，分别对应两个 reverse 子句。每个以 append 作为第一个目标项的求解节点应有一个子节点；如果 append 无法求解，则为无节点，或者为一个求解节点，其中 append 已求解且列表中其余目标已相应替换。（提示：如果你不确定 Prolog 如何处理特定的 append 目标项，可以随时尝试一下。）在使用程序中的每个子句之前，注意重命名变量。reverse(X, [1, 2]) 的树是一棵无限树。因此，当你看到它有一个无限分支时，在绘制到那里为止，并解释无限分支在哪里以及如何增长。

参考你的证明树，解释第 19 章中的这个示例：

```
?- reverse(X, [1, 2, 3, 4]) .
X = [4, 3, 2, 1] ;
"CAction (h for help) ? abort
% Execution Aborted
?-
```

也就是说，解释为什么 reverse 在尝试为该查询找到第二个解时会永远运行。

### 练习 6

为本章的冒险游戏添加以下功能：

- 路径分叉处和山顶之间有一道门。门是一个独立的位置；也就是说，玩家必须从 at(you, fork) 移动到 at(you, gate)，然后再移动到 at(you, mountaintop)。
- 要通过门向前移动，玩家必须先用钥匙解锁它。
- 钥匙在迷宫的某个地方。玩家必须找到它并明确拾起它。
- 如果玩家在仍然持有钥匙的情况下试图通过门，他或她会被闪电击中。（要获得宝藏，玩家必须先打开门，然后放下钥匙，然后再通过。）

从本章的代码开始（也可在本书网站 http://www.weberlabs.com/mpl.html 上找到）。你的实现部分应该是一个通用的方式，让玩家拾取物品、携带物品和放下物品。设计你的解决方案，以便轻松添加玩家可以拾取和放下的其他对象。

## 第 21 章

## 代价模型

![](img/59c71329d91531d37012d04b9ebf1704_466_0.png)

### 21.1 简介

假设 X 是一个包含一百个整数的 Prolog 列表。哪个更快：在列表前端添加新元素，还是在列表后端添加？也就是说，哪个目标会被更快地计算：`X = [1 | X]` 还是 `append(X, [1], Y)`？

有经验的 Prolog 程序员知道，在列表前端添加新元素比在列表后端添加快得多。这种信息在语言定义中很少明确说明，但它是每个称职程序员专业知识的重要组成部分。每个有经验的程序员都有一个语言的*代价模型*——对各种操作相对代价的心理模型。代价模型是本章的主题。

本章仅关注相对代价，而不关注绝对代价。没有程序员拥有如此精确的心理模型，能够预测执行给定代码片段需要多少纳秒。一方面，这种模型极其复杂。要准确建模绝对代价，你必须考虑语言系统、操作系统、处理器、内存系统的行为——实际上，整个计算机系统。

### 21.2 列表的代价模型

如第 19 章所示，Prolog 有两种不同的列表表示法：使用方括号的更方便的表示法和使用 . 谓词的更详细的表示法。例如，以下是编写同一 Prolog 项的两种不同方式：

```
[1, 2, 3, 4]
.(1, .(2, .(3, .(4, []))))
```

更详细的表示法暗示了底层表示，如下图所示。图示展示了一个 Prolog 查询，它将变量 A、B 和 C 分别绑定到列表 [1]、[1] 和 [1, 2]。Prolog 会话旁边是列表在内存中的表示图。

![](img/59c71329d91531d37012d04b9ebf1704_467_0.png)

如图所示，列表是使用指针对的链表示的。一对中的第一个指针指向列表的一个元素，第二个指针指向列表的其余部分。以这种方式用于实现列表的指针对通常称为 cons 单元。使用此实现，使用 . 谓词的复合项是一个 cons 单元。

这种表示的一个重要后果是，列表可以彼此共享结构，如下一幅图所示。

```
?-
D = [2, 3],
E = [1 | D],
R = [F|G].
D = [2, 3],
E = [1, 2, 3],
F = 1,
G = [2, 3].
```

![](img/59c71329d91531d37012d04b9ebf1704_468_0.png)

变量 `D` 绑定到列表 `[2, 3]`，该列表在内存中由一系列 cons 单元表示，这也是列表 `E` 的尾部。列表 `D` 和 `G` 完全共享——不仅相等，而且由同一系列 cons 单元表示。

我们怎么知道 Prolog 以这种方式表示列表？我们怎么知道它在满足目标 `E = [1 | D]` 时不会对列表 `D` 进行完整副本，使得 `E` 和 `D` 根本不共享任何结构？这是一个非常重要的反对意见。答案（对于 Prolog）是，我们之所以知道，仅仅是因为操作的代价。语言规范中没有任何内容说它使用 cons 单元表示。Prolog 程序只能测试两个列表是否相等；它没有直接的方法来区分被复制的列表和共享表示的列表。尽管如此，我们可以观察到，像 `E = [1 | D]` 这样的目标在恒定时间内得到满足，使用恒定量的内存。它不依赖于列表的长度——因此我们知道，当将新元素 cons 到旧列表前端时，表示没有被重新复制。同样，提取列表的头和尾，如我们使用目标 `E = [F|G]` 所做的，可观察地是一个恒定时间操作。

另一方面，`length` 谓词所需的时间取决于列表的长度。事实上，当 `length` 被用作函数时（即，当第一个参数被实例化为列表而第二个参数未被实例化时），它所需的时间与列表长度成正比。从表示中可以看出，列表的长度没有被记录在任何地方。找到列表长度的唯一方法是沿着 cons 单元的链进行跟踪，计算到达末尾的 `[]` 所需的步骤数。实际上，Prolog 系统必须以与 ML 几乎相同的方式实现 `length` 谓词：

```
fun length nil = 0
| length (head :: tail) = 1 + length tail;
```

（你将在第 22 章中看到 Prolog 中的此实现。）Prolog 语言系统可以做各种事情来提高此计算的速度，



但即使有所改进，它仍然需要与列表长度成正比的时间。

当使用 cons 单元表示法时，追加两个列表是另一项可能代价高昂的操作。要将列表 I 追加到列表 H 的末尾，语言系统必须复制列表 H，然后让副本的最终尾指针指向列表 I，如下所示：

```
?- H = [1,2],
   I = [3, 4],
   J = append(H,I,J).
H = [1, 2],
I = [3, 4],
J = [1, 2, 3, 4].
```

![](img/59c71329d91531d37012d04b9ebf1704_469_0.png)

实际上，Prolog 语言系统实现 append 谓词的方式与你几乎完全相同：

```
append( [ ], X, X).
append( [Head|Tail], X, [Head|Suffix]) :-
    append(Tail,X,Suffix).
```

当 append 被当作函数使用时（即，前两个参数被实例化为列表，第三个参数未被实例化），它会构建第一个列表的副本，然后将其连接到第二个列表的末尾。执行此操作所需的时间与第一个列表的长度成正比。同样，Prolog 语言系统可以采用各种方法来提高计算速度，但即使有所改进，它仍然需要与第一个列表长度成正比的时间。

统一列表是另一项可能代价高昂的操作。虽然两个相等的列表可能共享结构，但也不一定。下一个示例显示了三个彼此相等的列表，尽管只有前两个共享结构：

```
?- K = [1,2],
   M = K,
   N = [1,2].
K = [1, 2],
M = [1, 2],
N = [1, 2].
```

![](img/59c71329d91531d37012d04b9ebf1704_470_0.png)

如果程序现在尝试统一列表 M 和 K（例如，再次尝试目标 M=K），Prolog 语言系统可能会注意到它们绑定到同一个事物，并立即得出 M=K 已满足的结论。但 K=N 也是真的，即使 K 和 N 不共享结构。因此，统一器仅检查共享结构是不够的。在没有共享结构的情况下，它必须逐个元素地统一两个列表。实际上，Prolog 语言系统实现列表统一的方式与你几乎完全相同：

```
xequal1([], []).
xequal1([Head|Tail1], [Head|Tail2]) :-
    xequal1(Tail1, Tail2).
```

同样，Prolog 语言系统可能能够提高此操作的速度；例如，如果它发现共享结构，可以采取捷径。但在最坏情况下，它仍然必须将第一个列表的每个元素与第二个列表的相应元素统一，直到一个或两个列表耗尽。

这甚至比 length 和 append 必须进行的计算更糟糕。length 和 append 谓词必须访问列表中的 cons 单元，但不必访问列表元素本身。计算列表 [1, 2, 3] 的长度所需的时间，与计算任何其他三元素列表（如 [1, 2, 3]、[4, 5, 6]、[7, 8, 9]）的长度所需的时间完全相同。但等式比较并非如此。xequal1 谓词的第二条规则必须统一两个列表的 Head 元素——如果这些元素是列表，则意味着统一它们的所有元素，以此类推。必须访问两个列表的整个结构，而不仅仅是顶层。这意味着统一所需的最坏情况时间与两个列表中较短列表的总大小（而不仅仅是长度）成正比。1

总结一下，以下是列表的基本成本模型：

- 将元素 cons 到列表前面始终需要常数时间。
- 提取列表的头始终需要常数时间。
- 提取列表的尾始终需要常数时间。
- 当 length 被当作函数使用时（即，第一个参数被实例化为列表，第二个参数未被实例化），它始终需要与列表长度成正比的时间。
- 当 append 被当作函数使用时（即，前两个参数被实例化为列表，第三个参数未被实例化），它始终需要与其第一个参数的长度成正比的时间。
- 在最坏情况下，统一列表需要与较短列表的大小（而不仅仅是长度）成正比的时间。

可以合理地认为，这个列表成本模型适用于所有 Prolog 实现，以及所有使用 cons 单元实现的 ML、Lisp 和其他语言的实现。

这个成本模型如何影响实现决策？例如，这里是一个定义列表反转的简单谓词：

```
reverse([], []).
reverse([Head|Tail], Rev) :-
    reverse(Tail, TailRev),
    append(TailRev, [Head], Rev).
```

虽然这个函数易于理解，但它反复将元素追加到列表末尾这一事实使其效率极低。cons 单元成本模型引导程序员采用向列表前面添加元素而不是向后面添加元素的实现。经过一些思考，你可以找到一种通过向列表前面添加元素来工作的 reverse 实现，例如：

```
reverse(X, Y) :- rev(X, [], Y).
rev([], Sofar, Sofar).
rev([Head|Tail], Sofar, Rev) :-
    rev(Tail, [Head|Sofar], Rev).
```

第二个 reverse 实现稍微难以理解一些，但比第一个高效得多。它使用了一个带有累积参数 Sofar 的辅助谓词，用于收集部分反转的列表。（累积参数将在下一节关于尾调用的讨论中进一步介绍。）更快的 reverse 的最大优势是它能够从前面而不是从后面构建结果列表。作为函数使用时，更快的 reverse 始终需要与列表长度成正比的时间，而较慢的 reverse 需要与列表长度的平方成正比的时间。对于大多数应用程序，更快的 reverse 值得花费额外的精力去编写和理解它。

如果你对这一改进的好处有疑问，请在相当长的列表上尝试两种实现。例如，尝试使用两种 reverse 定义来实现这个目标：

```
length(X, 10000), reverse(X, Y).
```

你会信服的！

使用 cons 单元表示法表示列表的语言在向程序员暴露该表示法的程度上有所不同。Lisp 有几种不同的相等性测试，包括 equal 和 eq。equal 的工作方式类似于 ML 的 =，但 eq 仅测试共享结构。（因此，eq 测试是常数时间操作。）Lisp 还具有直接修改 cons 单元两个部分的函数：setcar 和 setcdr。一般来说，Lisp 使列表的 cons 单元实现对程序员完全可见。

Prolog 和 ML 使该表示法的可见性稍低一些。Prolog 或 ML 程序无法实现类似于 Lisp eq 测试的功能，共享结构与重新复制结构之间的差异在这些语言中几乎不可见。一般来说，它们将列表（和元组）的实现视为内部事务，与程序员无关。当然，成本模型除外。尽管 Prolog 和 ML 试图隐藏实现细节，但它们甚至无法成功，因为有经验的程序员知道并使用 cons 单元成本模型。

### 21.3
### 函数调用的成本模型

第 12 章之前展示了激活记录的栈实现。成本模型的下一个示例涉及函数调用的实现，因此让我们先快速回顾一下激活记录栈。ML 将用于初始示例。然后，同样的成本模型将应用于其他语言，包括 Prolog。

以下是更快的 reverse 算法的 ML 实现。将其与之前的 Prolog reverse 谓词进行比较。

```
fun reverse x =
    let
      fun rev(nil,sofar) = sofar
        | rev(head::tail,sofar) = rev(tail,head::sofar);
    in
      rev(x,nil)
    end;
```

假设正在求值表达式 rev([1, 2 | nil])。由于第一个参数不是 nil，因此使用第二个备选方案。所以 rev 的第一个激活记录如下所示：

![](img/59c71329d91531d37012d04b9ebf1704_473_0.png)

函数现在进行递归调用 rev(tail, [head : sofar])。同样，第一个参数不是 nil，因此使用第二个备选方案。当 rev 的第二次激活开始时，栈如下所示：

![](img/59c71329d91531d37012d04b9ebf1704_473_1.png)





函数再次对 `rev(tail, head : sofar)` 进行递归调用。这次，第一个参数是 `nil`，因此使用第一个分支。新的激活立即准备返回结果 `nil`。这张图展示了 `rev` 第三次激活返回前的栈：

当前激活记录

栈 1:
- sofar: [2,1]
- 返回地址
- 前一个激活记录
- 结果: [2,1]

栈 2:
- head: 2
- tail: nil
- sofar: [1]
- 返回地址
- 前一个激活记录
- 结果: ?

栈 3:
- head: 1
- tail: [2]
- sofar: nil
- 返回地址
- 前一个激活记录
- 结果: ?

现在，`reverse` 的顶层激活返回结果 `[2, 1]`，其激活记录被弹出栈。第二个激活准备将相同的值 `[2, 1]` 返回给其调用者：

当前激活记录

栈 1 (已淡出):
- sofar: [2, 1]
- 返回地址
- 前一个激活记录
- 结果: [2, 1]

栈 2:
- head: 2
- tail: nil
- sofar: [1]
- 返回地址
- 前一个激活记录
- 结果: [2, 1]

栈 3:
- head: 1
- tail: [2]
- sofar: nil
- 返回地址
- 前一个激活记录
- 结果: ?

接下来，`reverse` 的第二个激活返回相同的结果 `[2, 1]`，其激活记录被弹出栈。第一个激活准备将相同的值 `[2, 1]` 返回给其调用者：

![](img/59c71329d91531d37012d04b9ebf1704_475_0.png)

因此，表达式 `rev( [1,2] , nil )` 的值为 `[2,1]`，正如预期：这是反转后的列表。

请注意，在每次激活的（递归）调用之后，它不再进行进一步的计算。它所做的只是将值返回给其自身的调用者。这种函数调用有一个特殊的名称：

如果调用函数不再进行进一步的计算，而只是将结果值（如果有）返回给其自身的调用者，则该函数调用是一个 *尾调用*：

查看 `rev` 第二个分支的函数体，即简单的 `rev( tail , (head :: sofar) )`，可以看出递归函数调用是一个尾调用。`rev` 函数是一个 *尾递归* 函数：

如果递归函数的所有递归调用都是尾调用，则该递归函数是 *尾递归* 的：

大多数语言系统都有一个针对尾调用的重要优化。就所有实际目的而言，当函数进行尾调用时，其激活即告结束。当被调用函数返回时，它所要做的只是将相同的值返回给其自身的调用者，因此不再需要其局部变量。尾调用的优化是让被调用函数复用调用函数的激活记录。这样，就不需要为被调用函数分配新的激活记录，被调用函数返回时无需清理，并且被调用函数可以直接返回到调用函数的调用者。

让我们再次看这个例子，这次应用尾调用优化。表达式 `rev( [1,2] , nil )` 被求值。由于第一个参数不是 nil，因此使用第二个分支。所以 rev 的第一个（也是唯一的！）激活记录如下：

![](img/59c71329d91531d37012d04b9ebf1704_476_0.png)

函数现在进行递归调用 rev(tail, (head : sofar))。由于这是一个尾调用，这个智能语言系统不会将新的激活记录压入栈。相反，它使用新激活的值覆盖参数：

![](img/59c71329d91531d37012d04b9ebf1704_476_1.png)

返回地址保持不变——第一个激活原本要做的只是将值返回给其调用者，这样第二个激活就会直接返回到第一个激活的调用者。同样，前一个激活记录的地址也保持不变。

函数现在再次对 rev(tail, (head : sofar)) 进行递归调用。这是另一个尾调用，因此智能语言系统为第三次激活复用相同的激活记录。这次，第一个参数是 nil，因此使用第一个分支。请注意，第一个分支所需的激活记录更小——这不是问题，只需留出一部分未使用即可：

![](img/59c71329d91531d37012d04b9ebf1704_477_0.png)

与之前一样，返回地址和指向前一个激活记录的链接保持不变。因此，当第三次激活返回值 [2, 1] 时，它会直接返回到第一个激活的调用者。

了解语言系统优化尾调用，使程序员拥有一个尾调用成本模型。在这个模型下，尾调用比非尾调用快得多，并且占用的内存空间更少。事实上，所需内存空间的减少最终可能比速度提升更重要。不使用尾调用的递归解决方案可能会耗尽内存，而优化后的尾递归解决方案则不会。尾调用成本模型引导程序员采用使用尾调用的解决方案，即使这意味着代码会变得有些冗长且更难理解。

如前所述，尾递归的 rev 函数比简单的 reverse 高效得多。但在该示例中，优化尾调用带来的收益与使用 :: 运算符而非 @ 运算符带来的收益相比微不足道。作为另一个示例，请再次考虑 ML 中的这个 length 函数：

```
fun length nil = 0
  | length (head :: tail) = 1 + length tail;
```

这个函数具有欺骗性，因为递归调用看起来像尾调用。但不要被迷惑：尽管递归调用 length tail 是函数体的最后一部分，但它不是函数在返回前做的最后一件事。它获取递归调用返回的值，加一，然后返回该值。因此，该函数中的递归调用不是尾调用。经过一些努力，它可以重写为使用尾调用，如下所示：

```
fun length thelist =
  let
    fun len (nil,sofar) = sofar
  | len (head::tail,sofar) = len (tail,sofar+1),
  in
    len (thelist,0)
  end;
```

这与快速 reverse 函数类似。两者都使用一个带有额外参数的辅助函数。这个额外参数称为累加参数，因为在每次递归调用中，它都会累积更多的解决方案。对于 reverse 函数，累加参数是迄今所见列表部分的反转，通过将另一个元素 cons 到其上来取得进展。对于 length 函数，累加参数是迄今所见列表部分的长度，通过加一来取得进展。

将函数转换为使用尾调用的形式通常涉及添加这样的参数。这是一个熟能生巧的练习。总是可以重构程序以使其使用尾调用，但并不总是值得这样做。这可能会使程序更难以理解和维护。尾调用成本模型阐明了优势，但与往常一样，由程序员自行决定这些优势是否超过劣势。

语言系统可能能够对任何尾调用（而不仅仅是递归调用）执行优化。尾调用优化对函数式语言尤其重要，因为这些语言鼓励一种大量使用函数调用和递归的编程风格。但尾调用优化不仅限于函数式语言。许多现代命令式语言系统都执行某种形式的尾调用优化，包括大多数 C 和 C++ 系统。2

许多 Prolog 系统实现了一种尾调用优化。例如，第 450 页中更快的 Prolog reverse 实现可以编译为进行尾调用的形式，无论是在 reverse 调用 rev 还是在 rev 调用自身时。尽管在上一个示例中很容易看出 ML 和 Prolog 尾调用优化之间的相似之处，但 Prolog 尾调用可能更难识别。一般想法是相同的：如果调用是谓词做的最后一件事，则该调用是尾调用。





因此，在 Prolog 中，规则中只有最后一个条件可以是尾调用。但由于 Prolog 的回溯机制，规则中的最后一个条件不一定总是尾调用。在这个示例中，条件 \tau(X) 不是（不一定是）尾调用：

```
p :- q(X), \tau(X).
```

为什么 \tau(X) 在这里可能不是尾调用？因为它可能不是此规则对谓词 p 执行的最后一件事。如果 \tau(X) 对某个绑定失败，Prolog 可能需要回溯到条件 q(X) 以找到 X 的另一个绑定。一般来说，当执行到达某个谓词规则的最后一个条件，并且该规则内部没有回溯可能性时，Prolog 编译器可以应用一种尾调用优化。

### 21.4 Prolog 搜索的代价模型

第 20 章展示了 Prolog 程序的执行方式。总结一下，Prolog 系统

- 从左到右处理目标项；
- 按顺序尝试数据库中的规则，试图将每个规则的头与当前目标项统一；以及
- 失败时回溯——可能有多个规则的头与给定目标项统一，系统会尝试尽可能多的规则。

从声明式角度看，Prolog 程序是一个解决方案的逻辑规范。它描述了应该计算什么，但不描述如何计算。然而在实践中，指定解决方案有许多不同的逻辑等价方式，它们在效率上完全不等价。有些由 Prolog 系统求解得更快，有些更慢，有些则永远无法求解。Prolog 程序员需要一个代价模型来指导其走向高效的解决方案。了解 Prolog 系统如何搜索解决方案就提供了该模型。

该代价模型在第 20 章中已被彻底研究，因此此处不再赘述。无论如何，将其简化为简单的效率指南都是困难的。在大多数情况下，规则中条件的最佳顺序，或程序中子句的顺序，取决于底层事实数据库和预期的查询形式（参见练习 9）。

以下是可从 Prolog 搜索策略中得出的一条粗略效率指南：尽早限制。尽快停止搜索无用的替代方案。例如，考虑此规则：

```
grandfather(X, Y) :-
    parent(X, Z),
    parent(Z, Y),
    male(X).
```

Prolog 系统从左到右处理项，因此可以将此规则视为三个步骤，每个项对应一个步骤。

1. 找到 X 和 Z 的绑定，使得 parent(X, Z)；然后
2. 使用这些绑定，找到 Y 的绑定，使得 parent(Z, Y)；最后
3. 使用这些绑定，检查 male(X)。

显然，如果步骤 1 中的 X 不是男性，步骤 2 的工作将被浪费。这是一个无用的替代方案，对其的探索应尽快停止。假设步骤 1 实例化了 X 和 Z（这似乎很可能），步骤 3 只是一个限制——它只是对之前步骤生成的某些绑定失败。Prolog 代价模型指导程序员走向尽早限制的解决方案。在这种情况下，更高效的顺序是交换步骤 2 和 3，如下所示：

```
grandfather(X, Y) :-
    parent(X, Z),
    male(X),
    parent(Z, Y).
```

同样，数据库中规则的顺序会影响 Prolog 程序的效率。

在第 20 章中，我们了解了在 Prolog 中使用剪切（!）的一种方法。剪切是通过消除不必要的回溯来提高程序效率的重要实用工具；当然，这种剪切的应用需要一定程度的对 Prolog 代价模型的理解。

### 21.5 数组的代价模型

许多语言支持多维数组。例如，这是 C 中二维数组的声明：

```
int a[1000][1000];
```

对于每一对满足 0 ≤ i < 1000 和 0 ≤ j < 1000 的索引 i 和 j，都有一个数组元素 a[i][j]，总共一百万个元素。（为简单起见，本节将假设数组索引是从零开始的连续整数，如 C、Java 和 ML 中所示。）

两个 C 函数做同样的事情；它们求和该类型数组中的所有元素。

```
int addup1(int a[1000][1000]) {
    int total = 0;
    int i = 0;
    while (i < 1000) {
        int j = 0;
        while (j < 1000) {
            total += a[i][j];
            j++;
        }
        i++;
    }
    return total;
}

int addup2(int a[1000][1000]) {
    int total = 0;
    int j = 0;
    while (j < 1000) {
        int i = 0;
        while (i < 1000) {
            total += a[i][j];
            i++;
        }
        j++;
    }
    return total;
}
```

这两个函数做同样的事情。唯一的区别是访问数组元素的顺序。addup1 函数在外层循环中让 i 从零递增，在内层循环中让 j 从零递增。因此，它先将所有元素 a[0][0] 到 a[0][999] 相加，然后继续处理所有元素 a[1][0] 到 a[1][999]，以此类推。addup2 函数在外层循环中变化 j，在内层循环中变化 i。因此，它先将所有元素 a[0][0] 到 a[999][0] 相加，然后继续处理所有元素 a[0][1] 到 a[999][1]，以此类推。尽管这些代码看起来几乎相同，执行相同数量的步骤，并计算出相同的结果，但它们的速度存在显著差异（在大多数 C 语言系统中）。要理解原因，必须了解数组在内存中的表示方式。

第 14 章将计算机内存视为具有连续整数地址的内存字序列。这对内存硬件的工作方式是一个合理的近似。内存硬件的类数组组织使得在高级语言中处理一维数组变得容易。唯一的复杂之处在于，数组元素的大小可能与硬件用于可寻址内存单元的自然大小不同。例如，考虑一个由 n 个元素组成的一维数组 A，其中每个元素需要 size 个字。最简单、也是最常见的方法，就是简单地将所有 n 个元素依次分配在一个由 n×size 个字组成的单一块中。用于数组引用 A[i] 的地址计算为 base+i×size，其中 base 是为数组 A 分配的块的起始地址。

关于内存硬件还有一个重要的额外观察：它通常针对顺序访问进行了优化。也就是说，当软件访问地址 i 处的内存字时，硬件会以各种方式预期地址 i+1 处的字也很快会被访问。由于连续的数组元素被放置在连续的地址上，并且内存硬件针对顺序访问进行了优化，因此数组有一个简单的代价模型：顺序访问数组元素比非顺序访问更快。这个代价模型指导程序员走向按顺序访问数组元素的解决方案。对于一维数组，这样的解决方案是自然的。事实上，它们很难避免。当访问数组的所有元素时，你必须特意去非顺序地访问数组元素。但对于高维数组，情况并非如此简单。

让我们考虑二维数组的情况。通常将二维数组可视化为一个网格，元素 A[i][j] 存储在第 i 行、第 j 列。例如，一个元素为 A[i][j]、满足 0 ≤ i < 3 和 0 ≤ j < 4 的二维数组可以可视化为一个 3×4 的网格，如下所示：

| | 列 0 | 列 1 | 列 2 | 列 3 |
|---|---|---|---|---|
| 行 0 | 0,0 | 0,1 | 0,2 | 0,3 |
| 行 1 | 1,0 | 1,1 | 1,2 | 1,3 |
| 行 2 | 2,0 | 2,1 | 2,2 | 2,3 |

尽管这种安排相当标准，但绝非普遍。例如，在计算机图形学中，图像通常被视为像素的二维数组 A[x][y]，其中第一个索引是 x 坐标（列），第二个索引是 y 坐标（行）。这种混淆很不幸，因为



行和列这两个词为二维数组提供了如此直观的视觉直觉。这里按上文所示的标准排列来使用这两个词。一个 m×n 数组 A 是元素 A[i][j] 的集合，其中 0 ≤ i < m 且 0 ≤ j < n。A 的一行是某个固定 i 的所有元素 A[i][j] 的集合，而一列是某个固定 j 的所有元素 A[i][j] 的集合。

这里的问题是表示一个 m×n 元素数组，其中每个元素需要 size 个字。一种方法是按顺序存储整个第一行，然后是整个第二行，依此类推。这称为行主序。考虑上文插图中的 3×4 数组。在行主序中，元素在内存中的放置如下：

![](img/59c71329d91531d37012d04b9ebf1704_483_0.png)

一般来说，如果数组 A 是一个 m×n 元素数组，每个元素需要 size 个字，则该表示使用一个 m×n×size 字的单一内存块。数组引用 A[i][j] 使用的地址是 base+(i×n×size)+(j×size)，其中 base 是数组内存块的起始地址。

另一种数组组织方式是列主序，它将整个第一列放入内存，然后是整个第二列，依此类推。延续前面的示例，使用列主序时，数组中的元素在内存中的放置如下：

![](img/59c71329d91531d37012d04b9ebf1704_483_1.png)

一般来说，如果数组 A 是一个 m×n 元素数组，每个元素需要 size 个字，则该表示同之前一样使用一个 m×n×size 字的单一内存块。然而，数组引用 A[i][j] 使用的地址计算方式不同。它是 base+(i×size)+(j×m×size)，其中 base 是数组内存块的起始地址。

现在让我们回到本节开头提出的问题：addup1 和 addup2 哪个更快？addup1 函数先累加整个第一行，然后是整个第二行，依此类推。addup2 函数则按列进行。在 C 语言中，数组按行主序分配。因此 addup1 更快，因为它按照元素在内存中分配的相同顺序访问元素。内存硬件针对顺序访问进行了优化，而 addup1 利用了这一点。二维数组的成本模型与之前相同：顺序访问数组元素比非顺序访问更快。这个成本模型指导程序员采用按照数组在内存中分配的相同顺序访问元素的方案。为此，程序员必须知道语言系统是按行主序还是列主序分配数组。

各种语言向程序员暴露的数组表示细节程度各不相同。C 语言通过指针运算暴露表示方式。指针变量 p 可以保存数组元素 a[i][j] 的地址，在这种情况下，p+1 是元素 a[i][j+1] 的地址（如果 j 是行中的最后一个索引，则是 a[i+1][0]）。C 语言指定行主序。这不取决于实现。Fortran 暴露表示方式的方式不那么显著，但仍然可以编写依赖于数组表示才能正确运行的 Fortran 代码。Fortran 语言指定列主序。（这是少数几种这样做的语言之一。）相比之下，Ada 彻底隐藏了数组表示。程序员只能看到数组 A 表现得像一组独立变量，每对 i 和 j 值对应一个 A[i][j]。程序不能依赖这些值在内存中的存储方式来保证正确性。这种语言的实现可能会使用完全不同的数组表示。但是，即使使用隐藏实现细节并将数组呈现为抽象数据类型的语言，程序员仍然知道并使用适当的成本模型，尽可能偏好顺序访问。Ada 语言系统通常使用行主序，尽管不强制要求这样做。

你只看到了分配二维数组的两种方法。还有其他方法。一种常见策略是将二维数组视为指向一维数组的指针数组，每个一维数组单独分配。这仍然可以按行或按列来完成。此插图展示了按行的做法：

![](img/59c71329d91531d37012d04b9ebf1704_484_0.png)

一般来说，如果数组 A 是一个 m×n 元素数组，每个元素需要 size 个字，则该表示使用一个包含 m 个指针的单一内存块，外加 m 个各为 n×size 字的独立内存块。数组引用 A[i][j] 的地址计算方式是：首先使用常规的一维数组索引找到 B = A[i]，即第 i 行的基址，然后再次使用常规的一维数组索引找到 B[j]。这是 Java 处理多维数组的方式。以这种方式分配数组会带来一些低效，但获得了更大的灵活性。例如，行可以有不同的大小，未使用的行可以保持未分配状态。这种组织方式的成本模型仍然指导程序员采用按行顺序操作的方案。

所有数组分配方法都可以推广到更高维度的数组。访问 n 维数组所有元素有两种自然方式。你可以最快地变化最右侧的下标，如下所示：

```
for each i0
   for each i1
      ...
      for each i_{n-2}
         for each i_{n-1}
            access A[i0][i1]...[i_{n-2}][i_{n-1}]
```

或者你可以最快地变化最左侧的下标，如下所示：

```
for each i_{n-1}
   for each i_{n-2}
      ...
      for each i1
         for each i0
            access A[i0][i1]...[i_{n-2}][i_{n-1}]
```

当数组元素存储在单一内存块中，且按上述第一种顺序时，即为行主序。（行主序也称为里程表顺序，这个名称对更高维度的数组更有意义。）当数组元素存储在单一内存块中，且按上述第二种顺序时，即为列主序。n 维数组也可以实现为指向 n-1 维数组的指针的一维数组。无论如何，同样的基本成本模型仍然适用：经验丰富的程序员尝试按照数组元素在内存中存储的顺序访问它们。

### 21.6 虚假成本模型

下面是一个 C 程序，它调用函数 max 100,000,000 次：

```c
int max(int i, int j) {
    return i>j?i:j;
}

int main() {
    int i,j;
    double sum = 0.0;
    for (i=0; i<10000; i++) {
        for (j=0; j<10000; j++) {
            sum += max(i,j);
        }
    }
    printf("%d\n", sum);
}
```

如果进行函数调用的那一行 sum += max(i,j) 被替换为直接计算 sum += (i>j?i:j)，程序会快多少？

所提议的更改用被调用函数的函数体替换函数调用（一种称为内联的优化）。有时这是个好主意，因为函数调用涉及开销。语言系统必须跳转到被调用函数并为其设置活动记录。当函数返回时，它必须清理活动记录并返回到调用者。对于任何相当长的函数，这种开销远小于执行函数体的成本，因此不值得担心。但是，调用像 max 这样非常简单的函数可能在开销上花费的时间多于实际执行函数体的时间。由于这个程序几乎只是反复调用 max，采用所提议的更改后，它可能会快上大约一倍。

这是许多程序心中关于函数调用的一个小成本模型。它指导他们针对短函数使用内联代码而不是函数调用。（在 C 语言中，它也指导程序员使用宏而不是函数调用。）这只是经验丰富的程序员使用的成本模型知识的又一部分。

不幸的是，这个特定的成本模型往往是错误的，因为任何像样的 C 编译器都可以自动执行内联。编译器可能有各种优化选项；在 Unix 系统上，当前版本的 GNU C 编译器在设置 -O2 优化标志时会对小函数进行内联。但是，大多数现代 C 编译器都能自动进行此优化。与



启用此编译器优化后，无论 max 函数是手动内联还是由编译器内联，该程序的运行速度完全相同。

这是许多语言（不仅仅是 C）中都会出现的问题。一般来说，将程序填满手动内联的函数体副本是一种错误。这会使程序更难阅读和维护，而在自动优化之后也不会让它运行得更快。简单函数调用的开销确实显著。但由于优化编译器生成的代码中可能根本不会执行此类调用，因此很少有必要担心这种开销。换句话说，通常不宜让这种成本模型指导你的实现选择。

这展示了某些成本模型如何随时间变化。在 C 编程的最初大约 10 年里，足够智能、能够很好地完成自动内联的编译器并不普遍可用。在那个年代，C 程序员手动内联简单函数（在性能关键代码中）是有意义的。今天这通常是一种错误，不是因为语言发生了变化，而是因为改进的语言系统已被广泛使用。

成本模型随时间变化的另一个例子是 C（和 C++）关键字 register。它可以出现在针对特定激活变量的声明中，例如：

```
register int i;
```

register 关键字向 C 编译器提示，相关变量将被大量使用。寄存器是计算机内存中特殊的超快速部件。不同架构的寄存器数量不同，但数量始终非常有限，因此只将最常用的变量保存在寄存器中是合理的。register 关键字是一个建议，即被声明的变量应该是其中之一。

程序员使用 register 关键字时的成本模型通常相当模糊。他们知道寄存器中的变量读写速度快得多，且只能有少量变量存放在寄存器中。在该模型的指导下，程序员试图找出从存储在寄存器中获益最大的少数变量，并用 register 声明标记它们。这曾经是提高 C 程序性能的宝贵方法。但在现代语言系统中，这只是徒劳。任何像样的 C 编译器都能在没有此类提示的情况下，同样出色地使用机器寄存器。

前一节讨论的数组成本模型可能正朝着同一方向发展。这目前有点超出普通 C 编译器的能力范围，但高级编译器可以自动重新组织代码和数组布局，以充分利用底层内存架构。

### 21.7 结论

成本模型处于编程语言定义与语言系统实现之间的灰色地带。本章中的所有成本模型都通过利用语言实现的内部知识，帮助程序员编写更高效的程序。这些实现细节——cons 单元、尾调用优化、Prolog 中的搜索策略、数组布局等——是称职程序员专业知识的重要组成部分，无论它们是否是编程语言定义的官方部分。即使对于更声明式的语言，程序员也使用成本模型来帮助选择性能良好的实现。

有些成本模型特定于语言系统。那些取决于语言系统是否执行（或不执行）特定优化的模型就是很好的例子。这些成本模型不够稳健。这并不是说你永远不应该使用此类成本模型——只是你应该了解它们的局限性。花费大量精力提高一段代码的性能，并在过程中使其变得丑陋，却发现更好的编译器本可以让这项工作变得多余，这很令人遗憾。

其他成本模型不特定于语言系统，尽管它们仍然特定于语言。例如，cons 单元成本模型可以用于所有 Lisp 系统。没有 cons 单元，Lisp 就不是 Lisp。它也可以安全地用于 ML 和 Prolog。Scheme 语言要求语言系统实现尾调用优化，因此尾调用成本模型对 Scheme 是可靠的。对所有函数式语言依赖它也是相当安全的，因为这是任何像样的函数式语言编译器都不应省略的过于重要的优化。所有这些成本模型都相当稳健。

将此推向逻辑结论，最强的可能成本模型将完全独立于语言。此类成本模型可以用于所有语言系统和所有语言。尚未提及此类成本模型。它们存在吗？是的，但这种超级稳健的成本模型不属于编程语言研究；它们属于算法研究。算法的设计与分析是计算机科学超越语言和系统的地方。基于语言的成本模型是程序员专业知识的重要组成部分，但请记住，最初选择合适的算法比什么都重要。

## 练习

练习 1 弄清以下神秘谓词的作用，然后尽可能高效地重新实现它。（注意，如果 riddle 的参数未完全实例化，它可能会进入无限循环。不要担心此类情况：在给定的 riddle 谓词会进入无限循环的地方，你更高效的谓词可以做不同的事情。）

```
riddle(X,_) :-
    length(X,Xl),
    Xl = 0.
riddle(_,Y) :-
    length(Y,Yl),
    Yl = 0.
```

练习 2 弄清以下神秘谓词的作用，然后在不使用 append 的情况下尽可能高效地重新实现它。

```
mystery(Item,List) :-
    append(_,[Item|_],List).
```

练习 3 弄清以下神秘谓词的作用，然后在不使用 append 的情况下尽可能高效地重新实现它。（注意，如果 puzzle 的参数未完全实例化，它可能会进入无限循环。不要担心此类情况：在给定的 puzzle 谓词会进入无限循环的地方，你更高效的谓词可以做不同的事情。）

```
puzzle(_,[],[]).
puzzle(E,[_|Tail],Result) :-
    puzzle(E,Tail,TailResult),
    append(TailResult,[E],Result).
```

练习 4 考虑以下谓词：

```
rev_filter([],_,[]).
rev_filter([E|Tail],E,Result) :-
    rev_filter(Tail,E,Result).
rev_filter([Head|Tail],E,Result) :-
    not(Head = E),
    rev_filter(Tail,E,TailResult),
    append(TailResult,[Head],Result).
```

此谓词 rev_filter(List1,E,List2) 查找 List1 的逆序，但移除所有等于 E 的元素，并将该结果与 List2 统一。

例如，目标 rev_filter([1, 5, 2, 5, 3, 5], 5, X) 恰好有一个解，其中 X 是列表 [3, 2, 1]。

重新实现 rev_filter 以使其更高效——特别是，你的新 rev_filter 实现不应使用 append。你可以假设前两个参数已完全实例化。

练习 5 将第 7 章中的 halve 函数重写为尾递归形式。

练习 6 以下 ML 函数 prefixCopy x n 返回一个等于 x 的列表，其中列表的前 n 个 cons 单元是副本，而其余的则共享。（当 n >= length(x) 时，它返回 x 的完整副本。）

```
fun prefixCopy x 0 = x
  | prefixCopy nil _ = nil
  | prefixCopy (head::tail) n =
    head::(prefixCopy tail (n-1));
```

将其重写为尾递归形式。你认为哪种实现更高效，为什么？

练习 7 第 12 章第 12.8 节描述的问题可能会限制尾调用优化的使用。请解释如何限制，并给出一个示例。

练习 8 对于以下每种情况，给出计算数组引用所使用地址的公式。假设数组 A 分配为地址 base 处的单个块，并让 size 为单个数组元素的大小。

- a. 元素 A[i]，其中 0 <= i < n。
- b. 元素 A[i]，其中 1 <= i <= n。
- c. 元素 A[i][j]，其中 1 <= i <= m 且 1 <= j <= n，且数组按行主序存储。
- d. 元素 A[i][j][k]，其中 0 <= i < m、0 <= j < n 且 0 <= k < p，且数组按列主序分配。

练习 9 在许多情况下，Prolog 规则中条件的最高效顺序不能仅通过查看规则来确定。它取决于程序的其他部分。考虑这两个祖父谓词：

```
grandfather1(X, Y) :-
    parent(X, Z),
    male(Z),
    parent(Z, Y).
```



```
grandfather2(X,Y) :-
    male(X),
    parent(X,Z),
    parent(Z,Y).
```

- a. 假设数据库中有许多 parent 事实但只有少数 male 事实。你会偏好哪个 grandfather 谓词，为什么？

- b. 假设数据库中有许多 male 事实但只有少数 parent 事实。你会偏好哪个 grandfather 谓词，为什么？

- c. 考虑以下事实：male(joe)、male(bob)、parent(joe,bob) 和 parent(bob, alice)。给出这些事实的一种顺序，使得查询 grandfather1(X, Y) 在不回溯的情况下找到解，而 grandfather2(X, Y) 必须回溯。给出另一种顺序，使得查询 grandfather1(X, Y) 必须回溯，而 grandfather2(X, Y) 在不回溯的情况下找到解。在每种情况下，解释 Prolog 系统寻找解所采取的步骤，并指出回溯发生的位置。

## 第 22 章
## 再探 Prolog

![](img/59c71329d91531d37012d04b9ebf1704_492_0.png)

### 22.1 简介

你迄今为止在 Prolog 中未曾进行任何数值计算。这本应如此，因为 Prolog 核心在于对项的操作，而非数字。不过，Prolog 程序在需要时也能执行数值计算。本章将展示如何实现。

接着，它将转向 Prolog 最擅长的问题类型：问题空间搜索。Prolog 程序可以是问题域的逻辑规范，而查询则可以是对该域中某个问题的解的请求。利用 Prolog 的证明树搜索，你可以为复杂问题编写简单的解决方案。

这也是 Prolog 的最后一章，因此结语将概述被跳过的 Prolog 部分。

### 22.2 数值计算

Prolog 中的项不会被求值——至少不需要特别努力才行。例如，下面这些项都是书写项 .(1, .(2, .(3, []))) 的不同方式：

```
.(1, [2,3])
[1 | [2,3]]
[1, 2, 3]
```

该项在 Prolog 中是未求值的。它无需任何处理，就是整数 1 到 3 列表的表示。同样，下面这些项都是书写项 +(1, *(2, 3)) 的不同方式：

```
1+*(2,3)
+(1,2*3)
(1+(2*3))
1+2*3
```

同样，该项在 Prolog 中是未求值的。它与常量项 7 不同。可以使用预定义谓词来求值此类项，以便在必要时执行数值计算。

### 数值求值

预定义谓词 is 可用于求值项。

```
?- X is 1+2*3.
X = 7.
```

如该示例所示，is 谓词是一个运算符。项 is(X, 1+2*3) 通常使用运算符表示法，写作 X is 1+2*3。当 Prolog 系统尝试求解 is 目标时，它会求值第二个参数，并将结果与第一个参数统一：

在大多数用途中，is 的第一个参数是一个变量，它会绑定到第二个参数求值的结果。第二个参数必须完全实例化（其中不能有任何未绑定的变量）。考虑以下三个查询：

```
?- Y=X+2, X=1.
Y = 1+2,
X = 1.

?- Y is X+2, X=1.
ERROR: is/2: Arguments are not sufficiently instantiated
?- X=1, Y is X+2.
X = 1,
Y = 3.
```

第一个查询可以顺利求解。但它不会求值表达式 1+2，因为它使用的是 = 而不是 is。在第二个查询中，= 被改为 is，但现在出现了另一个问题：在尝试目标 Y is X+2 时，X 的值尚未知晓。项中的所有变量必须在求值前绑定。在第三个查询中，两个目标的顺序被互换。现在它先将 X 绑定到 1，然后再尝试目标 Y is X+2。这按预期工作，将 Y 绑定到 3。

在被求值的表达式中使用的谓词必须是可求值谓词。可求值谓词包括二元数值运算符 +、-、* 和 / 以及一元数值运算符 -，并遵循通常的优先级和结合性。一组算术函数也可作为可求值谓词使用，例如 abs(X)（X 的绝对值）和 sqrt(X)（X 的平方根）。在本书的作业中，你将不会使用超出基本算术运算符的内容。

请记住，Prolog 常量项既包括整数也包括实数。许多运算符和其他可求值谓词都针对这两种类型定义：

```
?- X is 1/2.
X = 0.5.
```

```
?- X is 1.0/2.0.
X = 0.5.
```

```
?- X is 2/1.
X = 2.
```

```
?- X is 2.0/1.0.
X = 2.0.
```

请注意，Prolog 实际上在这里有两种不同的数值类型：求值 2/1 的结果是整数 2，而求值 2.0/1.0 的结果是实数 2.0。常量 2 和 2.0 不会统一（因此目标 2=2.0 会失败），这表明它们在 Prolog 看来并不相同。Prolog 不是静态类型检查的，而是动态类型检查的：Prolog 语言系统在运行时知道每个值的类型。刚才提到的运算符，以及许多其他可求值谓词，都针对实数和整数操作数的各种组合进行了重载。重载在运行时根据操作数的动态类型来解析。1

1. 这是不同 Prolog 实现有时工作方式非常不同的另一个领域。例如，早期版本的 SWI-Prolog 在小数部分为零时会自动将实数结果转换为整数，尽管这不是 ISO 标准的一部分。这产生了一些奇怪的结果。例如，目标 2.0 is 1.0 会失败。当前版本的行为遵循 ISO 标准，但你在其他实现中可能会得到不同的结果。

### 数值比较

有六个特殊运算符用于比较数值：<、>、=<、>=、=:=（等于）和 =\=（不等于）。当 Prolog 系统尝试求解这些目标之一时，它会求值两个参数并以数值方式比较结果。因此，两个参数都必须完全实例化。

```
?- 1+2 < 1*2.
false.
```

```
?- 1<2.
true.
```

```
?- 1+2=:=1+3.
false.
```

```
?- X is 1-3, Y is 0-2, X =:= Y.
X = -2,
Y = -2.
```

Prolog 中的等式比较可能有点令人困惑，因为存在几个不同但相关的比较运算符。你已见到的三个是：

- is：目标 X is Y 求值 Y 并将结果与 X 统一。当你想要求值表达式并将（先前未绑定的）变量绑定到其值时，这是应使用的正确运算符。第二个操作数必须完全实例化；当 Y 未绑定时，目标 X is 1+Y 会生成运行时错误。目标 3 is 1+2 会成功，但目标 1+2 is 3 会失败。

- =：目标 X=Y 统一 X 和 Y。统一根本不求值数值表达式，而只关注项结构。目标 1+X=1+2 在替换 {X->2} 下成功。目标 3=1+2 会失败，1+2=3 也会失败，因为 1+2 和 3 是不统一的不同项。

- =:=：目标 X =:= Y 求值 X 和 Y，并且仅当它们数值相等时才成功。目标 3 =:= 1+2 和 1+2 =:= 1+3 都会成功。此外，目标 1 =:= 1.0 会成功，因为尽管 1 和 1.0 在 Prolog 中是不同的常量项，但它们数值相等。两个操作数都必须完全实例化。

如果这还不够，还有至少两种变体——== 运算符和一个名为 unify_with_occurs_check 的谓词。但你不需要它们。还要小心 =< 这种奇怪的形式：很容易误写成 <=，而 <= 在 Prolog 中未定义。

### 示例

通过数值求值和数值比较，你可以在 Prolog 中编写一些数值谓词。例如，下面是预定义 length 谓词的一个实现：

```
mylength([], 0).
mylength([_|Tail], Len) :-
    mylength(Tail, TailLen),
    Len is TailLen + 1.
```

（这在第一个参数未完全实例化的情况下，实际上并不完全像预定义的 length 谓词那样工作。但它很接近。）以下是它的运行情况：

```
?- mylength([1, 2, 3, 4, 5], X).
X = 5.
```

```
?- mylength([a,b,c], X).
X = 3.
```

```
?- mylength(X, 3).
X = [_G266, _G269, _G272].
```

如果在 mylength 谓词中将 is 替换为 = 会发生什么？它不会求值列表的长度，而是会构建一个表示列表长度的表达式。

```
?- mylength([1, 2, 3, 4, 5], X).
X = 0+1+1+1+1+1.
```

这显然不是 length 谓词应该做的！

下一个示例计算一组数字的总和。这与 mylength 谓词类似：

```
sum([], 0).
sum([Head|Tail], X) :-
    sum(Tail, TailSum),
    X is Head + TailSum.
```

以下是 sum 谓词的运行情况：

```
?- sum([1, 2, 3], X).
X = 6.
```

```
?- sum([1, 2, .5, 3], X).
X = 6.5.
```



请注意，被求和的列表可以包含整数和实数的混合值。但是，它必须被完全实例化。目标 sum([1,2,X],6) 会导致运行时错误。

下一个示例使用欧几里得算法计算两个整数的最大公约数。

```
gcd(X,Y,Z) :-
    X =:= Y,
    Z is X.
gcd(X,Y,Denom) :-
    X < Y,
    NewY is Y - X,
    gcd(X,NewY,Denom).
gcd(X,Y,Denom) :-
    X > Y,
    NewX is X - Y,
    gcd(NewX,Y,Denom).
```

这三个子句分别处理三种情况：X =:= Y、X < Y 和 X > Y。第一个子句说明任何数都是其自身的最大公约数。你可能会想把第一个子句写成更简单的事实 gcd(X,X)，但那样会通过统一而非数值比较来比较第一个和第二个参数，导致一些奇怪的行为。例如，gcd(fred,fred,fred) 会成功，但 gcd(1+2,2+1,X) 会失败。以下是 gcd 谓词的工作示例：

```
?- gcd(5,5,X).
X = 5.
?- gcd(12,21,X).
X = 3.
?- gcd(91,105,X).
X = 7.
?- gcd(91,X,7).
ERROR: Arguments are not sufficiently instantiated
```

如最后一个测试所示，该谓词要求前两个参数必须被完全实例化。它不能用于求解某个 X，使得 91 和 x 的最大公约数为 7。

那个 gcd 谓词会进行一些不必要的回溯。它的三条规则形成一个三向分支：当 X =:= Y 时采用第一条，当 X < Y 时采用第二条，当 X > Y 时采用第三条。当然，对于任何特定的 X 和 Y，这三种可能性中只有一种会适用；但 Prolog 没有利用这一点，因此它会跟踪大量回溯信息，并可能执行大量不必要的比较。考虑上面的第一个示例：gcd(5, 5, X)。这个目标立即使用第一条规则成功，并打印解 X = 5，但它不会就此停止；它会等待输入，为你提供查找更多解的选项。当然不存在更多解，但如果你在那个时点输入分号，它将继续尝试第二条规则，然后是第三条，这两条都不会产生更多解，因为 5 < 5 和 5 > 5 都会失败。

可以通过明智地使用剪切来消除这种无用的回溯。如果第一条规则成功，你知道另外两条会失败，因此可以将剪切作为第一条规则的最终条件。如果第二条规则成功，你知道最后一条规则会失败，因此可以将剪切作为第二条规则的最终条件。此时谓词如下：

```
gcd (X, Y, Z) :-
    X =:= Y,
    Z is X,
    !.
gcd (X, Y, Denom) :-
    X < Y,
    NewY is Y - X,
    gcd (X, NewY, Denom),
    !.
gcd (X, Y, Denom) :-
    X > Y,
    NewX is X - Y,
    gcd (NewX, Y, Denom).
```

一些 Prolog 程序员随后会从第三条规则中删除条件 X > Y；按照所示的剪切方式，该条件已变得多余，因为第三条规则只有在前两条都失败时才会被使用。其他 Prolog 程序员倾向于保留多余的条件 X > Y，其原则是剪切应仅用于效率，而不应依赖它们来保证正确性。

最后一个数值示例：以下是计算阶乘函数的谓词。

```
fact (X, 1) :-
    X =:= 1,
    !.
fact (X, Fact) :-
    X > 1,
    NewX is X - 1,
    Fact (NewX, NF),
    Fact is X * NF.
```

该谓词要求第一个参数必须被完全实例化。第一个子句说明 1 的阶乘是 1。（最后的剪切在逻辑上不是必需的，但为了效率而存在：如果我们知道 X =:= 1，就没有必要尝试第二个子句来查看 X > 1。）第二个子句说明如何计算任何大于 1 的数的阶乘。以下是 fact 谓词的工作示例：

```
?- fact(5, X).
X = 120.

?- fact(20, X).
X = 2432902008176640000.

?- fact(-2, X).
false.
```

负数或零的阶乘未定义，因此目标 fact(-2, X) 失败。

### 22.3 问题空间搜索

虽然 Prolog 可以处理数值计算，但它在处理此类问题时并不特别出色。如第 19 章所示，Prolog 特别适合涉及在逻辑定义的可能解空间中搜索的问题。本节将探讨更多此类问题。

### 背包问题

想象你正在为露营旅行打包。你去食品储藏室，发现里面有以下物品：

| 项目 | 重量（千克） | 卡路里 |
|---|---|---|
| 面包 | 4 | 9,200 |
| 意面 | 2 | 4,600 |
| 花生酱 | 1 | 6,700 |
| 婴儿食品 | 3 | 6,900 |

你的食物背包可容纳 4 千克。物品不可分割；每件物品都有包装，你必须全带或全不带。为了最大化携带的卡路里数量，你应该带哪些物品？

这是背包问题的一个实例，背包问题是一个著名且难以解决的分配问题。贪心方法在背包问题上不起作用。例如，如果你尝试先拿卡路里最高的物品来填充背包，你只会得到面包：这不是最佳解，只有 9,200 卡路里。如果你尝试先拿重量最轻的物品来填充背包，那也会失败：你会得到花生酱和意面，共 11,300 卡路里，也不是最佳解。（最佳解，也许不是最开胃的，是花生酱和婴儿食品，共 13,600 卡路里。）目前没有已知算法能比搜索所有可能的物品组合快得多。

这对我们来说是个好消息，因为搜索正是 Prolog 的强项。要解决这个问题，将每个食物项表示为术语 food(N, W, C)，其中 N 是食物名称，W 是其重量，C 是卡路里数量。然后可以用 food 术语的列表来表示食品储藏室的内容：

```
[food(bread, 4, 9200),
food(pasta, 2, 4600),
food(peanutButter, 1, 6700),
food(babyFood, 3, 6900)]
```

同样的表示方式，即 food 术语的列表，也可用于背包的内容。我们需要一些谓词来计算给定背包中的总重量和总卡路里数：

```
/*
 weight(I,N) takes a list L of food terms, each
 of the form food(Name,Weight,Calories). We
 unify N with the sum of all the Weights.
*/
 weight([],0).
 weight([food(_,W,_) | Rest], X) :-
     weight(Rest,RestW),
     X is W + RestW.
```

```
/*
 calories(I,N) takes a list L of food terms, each
 of the form food(Name,Weight,Calories). We
 unify N with the sum of all the Calories.
*/
 calories([],0).
 calories([food(_,_,C) | Rest], X) :-
     calories(Rest,RestC),
     X is C + RestC.
```

背包将包含食品储藏室内容的一个子集。在列表表示中，背包将是食品储藏室列表的一个子序列——即省略了零个或多个元素的列表副本。以下是定义列表子序列属性的谓词：

```
/*
subseq(X,Y) succeeds when list X is the same as
list Y, but with zero or more elements omitted.
This can be used with any pattern of instantiations.
*/
subseq([],[]).
subseq([Item | RestX], [Item | RestY]) :-
    subseq(RestX,RestY).
subseq(X, [_ | RestY]) :-
    subseq(X, RestY) .
```

第一个子句是基础情况：空列表是其自身的子序列。第二和第三个子句是递归情况。原始列表的每个元素要么（第二个子句）被包含在子序列中，要么（第三个子句）不被包含。以下是 subseq 的工作示例：

```
?- subseq([1,3], [1,2,3,4]).
true.

?- subseq(X, [1,2,3]).
X = [1, 2, 3] ;
X = [1, 2] ;
X = [1, 3] ;
X = [1] ;
X = [2, 3] ;
X = [2] ;
X = [3] ;
X = [] ;
false.
```

如你所见，subseq 不仅可以测试一个列表是否是另一个列表的子序列，还可以生成列表的子序列，这正是它在解决背包问题时的用法。将生成所有可能的背包（食品储藏室列表的子序列），然后进行检查。

该谓词测试是否存在达到指定卡路里数量的解：



/*
knapsackDecision(Pantry, Capacity, Goal, Knapsack)
takes a list Pantry of food terms, a positive number
Capacity, and a positive number Goal. We unify
Knapsack with a subsequence of Pantry representing
a knapsack with total calories >= Goal, subject to
the constraint that the total weight is <= Capacity.
*/
knapsackDecision(Pantry, Capacity, Goal, Knapsack) :-
    subseq(Knapsack, Pantry),
    weight(Knapsack, Weight),
    Weight =< Capacity,
    calories(Knapsack, Calories),
    Calories >= Goal.

该谓词不一定能找到最优解——稍后会详细说明——但它确实能说明是否存在满足或超过目标的解，并且能找到这样的解。这个测试询问是否存在至少 10,000 卡路里的解：

```
?- knapsackDecision(
    [food(bread,4,9200),
     food(pasta,2,4600),
     food(peanutButter,1,6700),
     food(babyFood,3,6900)],
    4,
    10000,
    X).
X = [food(pasta, 2, 4600), food(peanutButter, 1, 6700)] .
```

它找到了具有该属性的解。要真正找到卡路里数量最大的背包稍微困难一些。让我们使用另一个预定义的 Prolog 谓词：findall。

findall 谓词接受三个参数：findall(X, Goal, L)。Goal 是一个目标项，findall 找到证明该目标的所有方式。该谓词将 L 统一为一个项列表，每种证明 Goal 的方式对应一个项。列表 L 中的项是参数 X 的实例；对于使 Goal 的可证明实例成立的每个替换，将相同的替换应用于 X，并将生成的 X 实例添加到列表 L 中。例如，如果 X 是一个常量，findall 只是收集一个 X 列表，其长度等于 Goal 的解的数量：

```
?- findall(1,subseq(_,[1,2]),L).
L = [1, 1, 1, 1].
```

这表明 `subseq(_, [1, 2])` 有四个解，但没有说明它们是什么。要收集目标的所有可证明实例，请让 `findall` 的第一个和第二个参数相同：

```
?- findall(subseq(X, [1, 2]), subseq(X, [1, 2]), L).
L = [subseq([1, 2], [1, 2]), subseq([1], [1, 2]),
     subseq([2], [1, 2]), subseq([], [1, 2])].
```

要收集所有可以证明 `subseq(X, [1, 2])` 的 X——即收集 `[1, 2]` 的所有子序列——请让 `findall` 的第一个参数只是目标项中的那个变量：

```
?- findall(X, subseq(X, [1, 2]), L).
L = [[1, 2], [1], [2], []].
```

这可能是使用 `findall` 最常见的方式：第一个参数是一个变量，第二个参数是包含该变量的目标，最后一个参数收集在成功证明目标时遇到的该变量的所有实例化列表。

现在回到背包问题。策略是使用 `findall` 收集所有合法的背包安排（即容量在背包限制内的安排）到列表中，然后选择卡路里数量最多的一个。首先，必须定义一个谓词来描述什么是合法的背包：食品储藏室的一个子序列，且总重量在背包容量内。

```
/* legalKnapsack(Pantry, Capacity, Knapsack) takes a list
Pantry of food terms and a positive number Capacity.
We unify Knapsack with a subsequence of Pantry whose
total weight is =< Capacity.
*/
legalKnapsack(Pantry, Capacity, Knapsack) :-
    subseq(Knapsack, Pantry),
    weight(Knapsack, W),
    W =< Capacity.
```

接下来需要一种方法来找到背包列表中总卡路里数最大的条目。这里有一个谓词 `maxCalories`，它使用辅助谓词 `maxC` 通过尾调用来查找该元素：

```
/* maxCalories(List,Result) takes a List of lists of food terms. We unify Result with an element from the list that maximizes the total calories. We use a helper predicate maxC that takes four parameters: the remaining list of lists of food terms, the best list of food terms seen so far, its total calories, and the result.
*/

maxC([], Sofar, _, Sofar).
maxC([First | Rest], _, MC, Result) :-
    calories(First, FirstC),
    MC =< FirstC,
    maxC(Rest, First, FirstC, Result).
maxC([First | Rest], Sofar, MC, Result) :-
    calories(First, FirstC),
    MC > FirstC,
    maxC(Rest, Sofar, MC, Result).

maxCalories([First | Rest], Result) :-
    calories(First, FirstC),
    maxC(Rest, First, FirstC, Result).
```

现在解决背包优化问题的方法是找到所有合法的背包，然后选择总卡路里数最大的一个。

/* knapsackOptimization(Pantry,Capacity,Knapsack) takes a list Pantry of food items and a positive integer Capacity. We unify Knapsack with a subsequence of Pantry representing a knapsack with maximum total calories, subject to the constraint that the total weight is <= Capacity. */

```
knapsackOptimization(Pantry,Capacity,Knapsack) :- findall(K,legalKnapsack(Pantry,Capacity,K),L), maxCalories(L,Knapsack).
```

下面是 knapsackOptimization 的演示：

```
?- knapsackOptimization( [food(bread,4,9200), food(pasta,2,4600), food(peanutButter,1,6700), food(babyFood,3,6900)], 4, Knapsack). Knapsack = [food(peanutButter, 1, 6700), food(babyFood, 3, 6900)] .
```

### 八皇后问题

八皇后问题与国际象棋游戏有关。但不用担心，你不需要是国际象棋玩家也能理解它。你只需了解关于该游戏的一些简单事实即可。

国际象棋在棋盘上进行，棋盘是一个 8×8 的网格。不同的棋子可以以不同的方式在这个棋盘的格子之间移动，但这个问题只使用一种棋子，即皇后。皇后可以在垂直、水平或对角线方向移动任意数量的格子。当两个皇后位于同一行、同一列或同一条对角线上时，它们就互相 _将军_，因为它们可以移动到对方的格子上。

这就是你需要的所有背景信息。八皇后问题是这样的：如何在空棋盘上放置八个皇后，使得没有任何皇后将另一个皇后将军？

要用 Prolog 解决这个问题，你首先需要一种方法来使用术语表示棋盘上皇后的配置。如果棋盘的行和列从 1 编号到 8，那么棋盘上的每个皇后都可以用其两个坐标来表示。可以使用一个新的复合术语来做到这一点，例如 `queen(2, 5)` 表示第 2 列、第 5 行的一个皇后。如果使用更紧凑的表示法，会更易读（也更不容易出错）。棋盘上只有皇后——没有 `king(2, 5)` 或 `pawn(2, 5)`——所以真正需要的只是坐标本身。第 2 列、第 5 行的皇后可以仅用术语 `2/5` 表示。当然，这些术语永远不会被数值求值；`/` 不被用作可求值的谓词，而只是作为构建术语的一个方便构造函数。每个皇后都将由这种 `x/y` 形式的术语表示，棋盘上皇后的配置将由它们的列表表示。例如，列表 [2/5, 3/7, 7/6, 1/1] 表示以下配置：

![](img/59c71329d91531d37012d04b9ebf1704_505_0.png)

在这个配置中，2/5 和 6/1 互相将军。

使用这种表示法，很容易判断皇后 X/Y 是否将另一个皇后 X1/Y1 将军。显然，如果它们在同一列（X=:=X1）或同一行（Y=:=Y1），答案就是肯定的。如果它们在同一条对角线上，例如上面示例中的 2/5 和 6/1，那么它们的水平距离必须等于垂直距离。这可以在 Prolog 中表示为 abs(Y1-Y) =:= abs(X1-X)。将使用以下谓词 nocheck(X/Y,List)。当且仅当给定的皇后 X/Y 没有将 List 中的任何皇后将军时，它才会成功。

```
/*
nocheck(X/Y,L) takes a queen X/Y and a list
of queens. We succeeded if and only if the X/Y
queen holds none of the others in check.
*/
nocheck(_, []).
nocheck(X/Y, [X1/Y1 | Rest]) :-
    X =\= X1,
    Y =\= Y1,
    abs(Y1-Y) =:= abs(X1-X),
    nocheck(X/Y, Rest).
```

现在，棋盘上皇后的合法放置是指所有皇后都在范围内（坐标在 1 到 8 之间）且没有皇后将军任何其他皇后。

```
/*
legal(L) succeeds if L is a legal placement of
queens: all coordinates in range and no queen
in check.
*/
legal([]).
legal([X/Y | Rest]) :-
    legal(Rest),
    member(X, [1,2,3,4,5,6,7,8]),
    member(Y, [1,2,3,4,5,6,7,8]),
    nocheck(X/Y, Rest).
```

该谓词可以与任何实例化模式一起使用——这意味着已经写好了足够的代码来解决八皇后问题。形式为 legal(X) 的目标项可以找到皇后的所有合法放置：

```
?- legal(X) .
X = [1/1] ;
X = [1/2] ;
X = [1/3] ;
```




当然，这需要太长时间。由于要求更多解，它首先枚举一个皇后的所有 64 种合法放置，然后开始处理两个皇后的合法放置，依此类推。这样的查询会让它立即专注于八皇后问题的解：

```
?- X = [_,_,_,_,_,_,_,_], legal(X).
X = [8/4, 7/2, 6/7, 5/3, 4/6, 3/8, 2/5, 1/1] .
```

Prolog 系统已找到如下所示的八皇后配置：

![](img/59c71329d91531d37012d04b9ebf1704_507_0.png)

虽然程序找到了一个解，但让我们看看一些改进方法。它相当慢——在作者的机器上，找到一个解大约需要五秒钟。另外，如果你要求更多解，后续答案将是第一个解的平凡排列：

```
?- X = [_,_,_,_,_,_,_,_], legal(X).
X = [8/4, 7/2, 6/7, 5/3, 4/6, 3/8, 2/5, 1/1] ;
X = [1/2, 8/4, 6/7, 3/1, 5/3, 4/6, 3/8, 2/5, 1/1] ;
X = [8/4, 6/7, 7/2, 5/3, 4/6, 3/8, 2/5, 1/1] ;
X = [6/7, 8/4, 7/2, 5/3, 4/6, 3/8, 2/5, 1/1] ;
```

前四个实际上都是同一个解。它们只是以不同顺序列出前几个皇后。

为了提高速度并消除冗余答案，可以做出一项改进：提出更具体的查询。有八个皇后和八列，因此每列必须有一个皇后。因此，每个解都可以按固定顺序写出，如下所示：

```
X = [1/_ ,2/_ ,3/_ ,4/_ ,5/_ ,6/_ ,7/_ ,8/_ ]
```

以这种形式的查询项开始将更高效，因为它会显著减少探索的不同配置数量。同样，它将迫使系统找出真正不同的答案。因此，让我们使用这个谓词来开始搜索：

```
/*
eightqueens(X) succeeds if X is a legal
placement of eight queens, listed in order
of their X coordinates.
*/
/*
eightqueens(X) :-
X = [1/_ ,2/_ ,3/_ ,4/_ ,5/_ ,6/_ ,7/_ ,8/_ ],
legal(X).
```

由于查询已强制所有 X 坐标在范围内且互不相同，可以稍微优化另外两个谓词，方法是注释掉不必要的条件：

```
nocheck(_, []).
nocheck(X/Y, [X1/Y1 | Rest]) :-
% X \= X1, assume the Xs are distinct
Y \= Y1,
abs(Y1-Y) \= abs(X1-X),
nocheck(X/Y, Rest).

legal([]).
legal([X/Y | Rest]) :-
legal(Rest).
% member(X, [1,2,3,4,5,6,7,8]), assume X in range
member(Y, [1,2,3,4,5,6,7,8]),
nocheck(X/Y, Rest).
```

这个新程序找到解的速度快得多（在作者的机器上没有可感知的延迟），并且也能快速找到其他不同的解：

```
?- eightqueens(X).
X = [1/4, 2/2, 3/7, 4/3, 5/6, 6/8, 7/5, 8/1] ;
X = [1/5, 2/2, 3/4, 4/7, 5/5, 6/8, 7/6, 8/1] ;
```

为了更好地理解这个解，让我们做一些实验。例如，你可能会想，legal 谓词对合法 Y 坐标进行的那个看似低效的测试 member(Y, [1, 2, 3, 4, 5, 6, 7, 8])，是否可以通过数值测试来更高效，如下所示：

```
legal([]).
legal([X/Y | Rest]) :-
    legal(Rest),
    % member(X, [1,2,3,4,5,6,7,8]), assume X in range
    =<Y, Y=<9, % was member(Y,[1,2,3,4,5,6,7,8]),
    nocheck(X/Y, Rest).
```

这当然会更高效，但灵活性会降低。使用数值比较会增加一个要求：Y 在调用时必须已经实例化为数字。事实上，调用 legal 时 Y 并未实例化。修改后的版本只会这样做：

```
?- eightqueens(X).
ERROR: Arguments are not sufficiently instantiated
```

原始版本使用条件 member(Y, [1,2,3,4,5,6,7,8]) 不仅是为了测试 Y 是否为合法坐标，还要将 Y 实例化为合法坐标。程序正是通过这种方式为证明树搜索生成 Y 坐标的。

这是一个相关的实验：如果将 legal 的条件重新排序如下，会发生什么？

```
legal([]).
legal([X/Y | Rest]) :-
    % member(X, [1,2,3,4,5,6,7,8]), assume X in range
    member(Y, [1,2,3,4,5,6,7,8]),
    nocheck(X/Y, Rest),
    legal(Rest). % formerly the first condition
```

这看起来是一个合理的尝试。legal(Rest) 是一次开销较大的调用，将其推迟到两个开销较小的条件通过之后似乎很合理。然而，修改后的版本会出现以下情况：

```
?- eightqueens(X).
ERROR: Arguments are not sufficiently instantiated
```

又是同样的错误——原因也大致相同。条件 legal(Rest) 不仅用于测试 Rest 是否为少一个皇后的合法布局，还要将 Rest 实例化为少一个皇后的合法布局。nocheck 谓词只有在 Rest 完全实例化后才能工作，因此条件 legal(Rest) 不能移到子句末尾。

### 22.4 结论——告别 Prolog

本章展示了 Prolog 中用于数值计算的一些预定义谓词。它探讨了使用背包问题和八皇后问题的问题空间搜索技术。Prolog 入门到此结束。

以下是跳过的 Prolog 部分列表：

- Prolog 包含一些控制谓词，使常见的编程模式更容易表达。例如，`->` 提供了一种更简洁的 if-then 和 if-then-else 模式写法，`+` 提供了一种更简洁的否定失败写法，`;` 提供了一种更简洁的目标析取写法。

- 异常处理—Prolog 有预定义谓词 `catch` 和 `throw`，用于实现异常处理，包括系统生成的异常和程序显式抛出的异常。与剪切一样，这些属于 Prolog 的过程式部分。

- API—ISO Prolog 的预定义谓词集合相当小。大多数 Prolog 实现都提供大量超集。此外，还有许多公共 Prolog 库：基本数据结构、网络和文件 I/O、图形用户界面、与其他语言的接口、面向对象扩展等等。

跳过的部分列表不像 ML 或 Java 那么长，因为 Prolog 是一种语法简单的小型语言。如你可能已经观察到的，这并不意味着它是一种弱语言——或者容易掌握的语言。跳过的 Prolog 中最重要的东西实际上根本不是语言的一部分。它是经验丰富的 Prolog 程序员使用的编程技巧集合。这种语法简单的语言可以表达一些相当微妙的编程问题的优雅解决方案，正如本章中的示例所要暗示的那样。

## 练习

- 练习 1 定义一个谓词 `max(X, Y, Z)`，它接受数字 `X` 和 `Y`，并将 `Z` 与两者的最大值统一。

- 练习 2 定义一个谓词 `maxlist(L, M)`，它接受一个数字列表 `L`，并将 `M` 与列表中的最大数字统一。如果列表 `L` 为空，该谓词应失败。

**练习 3** 定义一个谓词 `ordered(L)`，当且仅当数字列表 `L` 为非递减顺序时成功——每个元素小于或等于下一个元素。

**练习 4** 定义一个谓词 `mergesort(In, Out)`，它对数字列表 `In` 进行排序并将结果与 `Out` 统一。你的谓词应使用归并排序算法。SWI-Prolog 有名为 `sort` 的预定义谓词，以及另一个名为 `msort` 的谓词，它们实现了归并排序的变体。不要使用它们，而是为你的谓词选择另一个名称。（*提示：* ML 归并排序在第 7 章中介绍过。）

**练习 5** 定义一个谓词 `nqueens(N, X)`，它接受一个整数 `N` 并找到 N 皇后问题的一个解 `X`。N 皇后问题类似于八皇后问题，但要求在 `N`×`N` 棋盘上放置 `N` 个皇后。（*提示：* 从本章的八皇后代码开始，该代码也可在本书网站上找到。其中大部分仍可用于这个更一般的问题。）

**练习 6** 定义谓词 `subsetsum(L, Sum, SubL)`，它接受一个数字列表 `L` 和一个数字 `Sum`，并将 `SubL` 与 `L` 的一个子序列统一，使得 `SubL` 中数字之和为 `Sum`。例如：

```
?- subsetsum([1,2,5,3,2],5,SubSet).
SubSet = [1,2,2] ;
SubSet = [2,3] ;
SubSet = [5] ;
SubSet = [3,2] ;
false.
```

你的谓词应假设 `L` 和 `Sum` 已实例化，并且对于 `L` 中每个和为 `Sum` 的子序列应成功一次。

**练习 7** 第 483 页上的 `maxCalories` 谓词效率相当低。特别是，其辅助谓词 `maxC` 使用 `calories` 来计算食物术语列表的卡路里总和——有时会对同一列表计算两次。重写 `maxCalories` 和 `maxC` 以使其更高效——特别是，确保消除 `calories` 的冗余计算。



练习 8 定义一个谓词 multiknap(Pantry, Capacity, Knapsack)，它的工作方式类似于本章中的 knapsackOptimization 谓词，但解决的是多重选择背包问题。在这个问题的版本中，你可以拿任意数量的每种冰箱里的物品。所以如果 Pantry 是

```
[food(bread, 4, 9200),
food(pasta, 2, 4600),
food(peanutButter, 1, 6700),
food(babyFood, 3, 6900)]
```

你的背包可以包含零个或多个 food(bread, 4, 9200) 的副本，零个或多个 food(pasta, 2, 4600) 的副本，以此类推。

练习 9 另一个著名的难题是集合覆盖问题。给定两个列表，Set 和 Subsets。Subsets 是一个列表的列表，其中每个列表都是 Set 的子序列。问题是找到一个最小大小的 Cover：一个最短长度的 Subsets 子序列，使得 Set 的每个元素都是 Cover 中某个列表的元素。假设 Set 是 [1, 2, 3, 4, 5]，Subsets 是 [[1, 2], [2, 4], [3, 5], [1, 3], [3, 4, 5]]。那么一个最小大小的 Cover（在此例中，唯一的最小大小 Cover）是 [[1, 2], [3, 4, 5]]。

- a. 编写一个谓词 coverDecision(Set, Subsets, Goal, Cover)，它接受一个列表 Set、一个包含 Set 子序列的列表 Subsets，以及一个正数 Goal。它将 Cover 与覆盖 Set 且长度 <= Goal 的 Subsets 子序列统一。如果不存在这样的 Cover，则失败。你的解决方案应能生成满足目标的所有覆盖。

- b. 编写一个谓词 coverOptimization(Set, Subsets, Cover)，它接受一个列表 Set 和一个包含 Set 子序列的列表 Subsets。它将 Cover 与覆盖 Set 且长度最小的 Subsets 子序列统一。如果不存在覆盖子序列，则失败。你的解决方案应能生成所有最小长度的覆盖。

## 进一步阅读

这本出色的 Prolog 入门书已经被推荐过：

- Bratko, Ivan. Prolog Programming for Artificial Intelligence. 第3版，波士顿，马萨诸塞州：Addison-Wesley，2000。

这是 Prolog 的经典参考书，现已出第五版：

- Clocksin, W. F., and C. S. Mellish. Programming in Prolog: Using the ISO Standard. 第5版，纽约：Springer-Verlag，2003。

这本书是一本有趣的高级 Prolog 技术合集，其中包含关于如何编写优雅高效的 Prolog 代码的想法。在第一章之后，你可以按任意顺序阅读它：

O'Keefe, Richard A. The Craft of Prolog (Logic Programming). 剑桥，马萨诸塞州：MIT Press，1990。

## 第23章 形式语义学

### 23.1 引言

第2章和第3章开始讲述一个故事：关于如何严格定义编程语言的故事。语法被用来定义语言的语法、其词法和短语级结构。故事一直讲到了分析树和抽象语法树——语法与语义相遇的地方。现在你准备好继续这个故事，看看如何严格定义编程语言的语义。

有许多不同的技术可以正式定义编程语言的语义。大多数技术高度抽象且数学化，因此超出了本书的范围。但有一些技术无需太多数学知识即可理解。特别是，所谓的自然语义是一种读者应该非常容易理解的技术，因为其记号与 Prolog 密切相关。

本章将为几种小型函数式语言发展自然语义，同时附带这些语言的 Prolog 解释器。最后一节将概述其他一些形式语义技术。

![](img/59c71329d91531d37012d04b9ebf1704_514_0.png)

### 23.2 语言一

让我们通过定义一种整数表达式的小型语言的语法来回顾第2章和第3章的结果。让我们称这种语言为语言一。如第3章所示，语言的语法包括其词法结构和短语结构。就词法结构而言，这种语言只允许标记 +、*、( 和 )，以及由一个或多个十进制数字组成的整数常量。该语言的短语结构由以下语法定义，以这些标记为基础：

```
<exp> ::= <exp> + <mulexp> | <mulexp>
<mulexp> ::= <mulexp> * <rootexp> | <rootexp>
<rootexp> ::= ( <exp> ) | <constant>
```

请注意，语言一是 ML 表达式、Java 表达式和 Prolog 项的子集。

该语法是无歧义的：它为语言中的每个表达式定义了一棵唯一的分析树。以下是表达式 1+2*3 的分析树：

![](img/59c71329d91531d37012d04b9ebf1704_515_0.png)

第3章表明，一旦语法用于构建分析树，大多数语言系统只保留简化的树结构，即抽象语法树或 AST。AST 记录操作和操作数，但不再记录语法中的非终结符号。对于表达式 1+2*3，AST 将是

![](img/59c71329d91531d37012d04b9ebf1704_516_0.png)

AST 如何表示？在 ML 中，可以使用数据类型来定义这种分析树语言：

```
datatype AST =
  Const of int |
  Plus of AST * AST |
  Times of AST * AST;
```

在 Java 中，可以定义 Const、Plus 和 Times 的类，它们都扩展一个共同的 AST 基类（或实现一个共同的 AST 接口）。在 Prolog 中，可以使用 plus、const 和 times 的复合项。例如，上面所示的 AST 可以用这个 Prolog 项表示：

```
plus(const(1),times(const(2),const(3)))
```

本章将使用 Prolog 实现解释器，因此将使用 AST 的 Prolog 表示。

合法 AST 的语言有时被称为语言的 *抽象语法*，它可以由语法定义。以下是语言一抽象语法的语法，以 Prolog 项给出：

```
<exp> ::= plus(<exp>,<exp>)
| times(<exp>,<exp>)
| const(<constant>)
```

无论如何，构建 AST 是语法的终点——语法与语义相遇的地方。现在你准备好思考如何继续这个故事。如何给出这种树结构含义的定义——当对语言一的 AST 进行求值时会发生什么？

### 解释器

定义它的一种方法是为该语言的 AST 提供一个解释器。然后可以将解释器视为权威。它可以对世界说：“语言一程序的行为方式由*这个解释器*所说的方式决定。” 这个目的需要一个简单的解释器。例如，它不应该为了效率而做任何花哨的事情。解释器越简单，就越有可能正确，也越容易理解。

例如，以下是用 Prolog 编写的语言一的简单解释器：

```
vall(plus(X,Y),Value) :-
  vall(X,XValue),
  vall(Y,YValue),
  Value is XValue + YValue.

vall(times(X,Y),Value) :-
  vall(X,XValue),
  vall(Y,YValue),
  Value is XValue * YValue.

vall(const(X),X).
```

上面定义的 vall 谓词说明了如何求值语言一的表达式，从而定义了其语义。

```
?- vall(const(1),X).
X = 1.

?- vall(plus(const(1),const(2)),X).
X = 3.

?- vall(plus(const(1),times(const(2),const(3))),X).
X = 7.
```

这看起来可能是语言一语义的一个坚实定义，但你越仔细观察，就越发现漏洞。例如，在语言一中，一串数字如何被解释为整数值？vall 谓词只说 const(X) 的值是 X。因此，关于一串十进制数字如何被解释为整数值的问题，语义只说语言一的处理方式与 Prolog 相同。不幸的是，不同的 Prolog 实现对此处理方式不同：一些 Prolog 版本（包括早期版本的 SWI-Prolog）使用 32 位有符号实现来实现整数，因此任何超出 -2^n 到 2^n-1 范围的值都被视为浮点常量。这样的 Prolog 版本会给出类似这样的结果：

```
?- vall(const(2147483647),X).
X = 2147483647.

?- vall(const(2147483648),X).
X = 2.14748e+009.
```

当前版本的 SWI-Prolog 行为不同。在大多数平台上，它提供无界整数，因此给出：


```prolog
?- val1(const(2147483647),X).
X = 2147483647.
```

```prolog
?- val1(const(2147483648),X).
X = 2147483648.
```

对于语言一，哪一个是正确的——如果这种行为在未来的 SWI-Prolog 版本中再次发生变化，会发生什么？

同样，`val1` 谓词表示 AST 中的 `plus` 运算符与 Prolog 中的 `+` 谓词具有相同的功能，由 `is` 运算符求值。不幸的是，Prolog 中 `+` 谓词的求值根本没有标准化，因此 `val1` 在不同的 Prolog 实现中会给出不同的结果。在某些 Prolog 版本中，当整数运算溢出时，结果会变成浮点数：

```prolog
?- val1(plus(const(2147483646),const(1)),X).
X = 2147483647.
```

```prolog
?- val1(plus(const(2147483647),const(1)),X).
X = 2.14748e+009.
```

但是，当前版本的 SWI-Prolog 在支持无界整数的平台上运行时，给出：

```prolog
?- val1(plus(const(2147483646),const(1)),X).
X = 2147483647.
```

```prolog
?- val1(plus(const(2147483647),const(1)),X).
X = 2147483648.
```

同样，你得到的结果取决于你使用的 Prolog 实现。

由于存在这样的问题，`val1` 谓词作为语言一语义的定义并不令人满意。它过于依赖具体实现。如果向世界宣称，“语言一程序的行为与该解释器在特定计算机系统上运行的这种 Prolog 实现下所说的行为一致”，虽然明确但并不十分有用。需要了解语言一工作原理的人无法通过阅读 `val1` 谓词来判断。他们必须在同一计算机系统上运行相同的 Prolog 实现并进行实验。像所有大型程序一样，这种 Prolog 实现存在缺陷。如果其中任何缺陷影响了 `val1` 谓词的工作方式，那么这些缺陷就已成为语言一定义的官方部分。

上述问题可以通过编写一个真正可移植的 Prolog val1 定义来避免。它必须包含对谓词的定义，用于求值整数常量以及执行加法和乘法，而不使用 Prolog 中相应的不可移植部分。这会复杂得多，但这是可能的。但这里潜藏着一个更深层的问题。通过提供一个 Prolog 程序来求值语言一程序，从而定义其语义——即使是一个完全可移植的 Prolog 程序——也引发了这样一个问题：Prolog 的语义是什么？在语言一的定义中使用 Prolog 假设 Prolog 的语义是已知的，并且读者理解它。这可能不是一个明智的举措。Prolog 的语义即使是非正式地定义也具有挑战性。一般来说，所有定义形式语义的尝试都存在这个元定义问题：怀疑的读者总是可以问，“你用来定义编程语言语义的符号的语义是什么？”虽然这个问题始终存在，但使用 Prolog（或任何其他真实编程语言）作为定义语义的符号，使这个问题变得比必要时更加困难。需要更简单的东西。

### 自然语义

存在一种形式化符号，可以捕获 val1 谓词中使用的相同基本证明规则，而无需依赖 Prolog。语言一的语义应定义 AST 与其求值结果之间的关系。让我们使用符号 → 来表示这种关系，写作 E → v 表示求值 AST E 会产生最终值 v。例如，语义应得出 times(const(2), const(3)) → 6。

可以通过给出一组规则来定义这个 → 关系。这些规则有点像 Prolog 规则，但使用不同的符号编写。例如，这里是 AST 中 times 节点的规则：

```
E₁→v₁   E₂→v₂
-------------------
times(E₁,E₂)→v₁×v₂
```

横线上方是条件；横线下方是结论。这条规则可以这样理解：如果求值 E₁ 产生最终值 v₁，且求值 E₂ 产生最终值 v₂，那么求值 times(E₁,E₂) 产生最终值 v₁ × v₂。下面是定义语言一 → 关系的所有规则，与 val1 谓词的相应子句并列列出：

| 自然语义 | Prolog (val1) |
|---|---|
| E₁→v₁   E₂→v₂<br>-------------------<br>plus(E₁,E₂)→v₁+v₂ | val1(plus(X, Y), Value) :-<br>    val1(X, XValue),<br>    val1(Y, YValue),<br>    Value is XValue + YValue. |

| 自然语义 | Prolog (val1) |
|---|---|
| E₁→v₁  E₂→v₂<br>----------------<br>times(E₁,E₂)→v₁ × v₂ | val1(times(X, Y), Value) :-<br>val1(X, XValue),<br>val1(Y, YValue),<br>Value is XValue * YValue. |
| const(n)→eval(n) | val1(const(X), X). |

这三条规则构成了语言一的自然语义。请注意，自然语义仍然需要运算的底层定义。那些函数 +、× 和 eval 仍然需要详细指定，尽管这里未给出这些规范。还请注意，自然语义仍然存在元定义问题。非正式地看，像上面这样的一组规则如何定义 → 关系并不难理解，但正式定义这种连接需要比这里所涉及的更多数学。然而，请相信作者的话：这比为 Prolog 提供形式语义要简单得多。

自然语义可能为一个 AST 节点定义多条规则——如果你尝试练习 2，需要知道这一点。对于具有 ML 风格 if-then-else 表达式的语言，自然语义可能有如下规则：

```
E₁→true  E₂→v₂
-------------------
if(E₁,E₂,E₃)→v₂

E₁→false E₃→v₃
-------------------
if(E₁,E₂,E₃)→v₃
```

当然，在这种情况下，最多只有一条规则可以应用于给定的 AST 节点。一般来说，可能需要证明所定义的语言是确定性的——即不存在任何程序，使得 → 关系定义多个可能的最终值。用 Prolog 术语来说，这就像证明对于每个 AST P，最多只有一个 X 使得 val1(P, X)。

### 23.3 语言二——添加变量

现在将通过添加变量以及用于定义变量的 ML 风格 let 表达式来扩展语言一。将添加一些新标记：变量名以及 let、val、=、in 和 end 标记。以下是语言二的语法：

```
<exp> ::= <exp> + <mulexp> | <mulexp>
<mulexp> ::= <mulexp> * <rootexp> | <rootexp>
<rootexp> ::= let val <variable> = <exp> in <exp> end
             | (<exp>) | <variable> | <constant>
```

例如，语言二中的这个程序使用了新的结构：

```
let val y = 3 in y*y end
```

对于语言二的程序，需要定义两种新的 AST 节点类型：var(X)，用于对变量 X 的引用；let(X, Exp1, Exp2)，用于 let 表达式，在变量 X 绑定到 Exp1 的值的环境中求值 Exp2。因此，上述表达式的 AST 将是

```
let(y, const(3), times(var(y), var(y)))
```

### 解释器

对于语言一，编写了谓词 val1(AST, Value)，它接受一个 AST 并计算其 Value。对于语言二，需要更强大的东西。语言二表达式的 AST 节点的值可能取决于求值表达式时的变量定义上下文。要解释语言二，将编写谓词 val2(AST, Context, Value)，用于在给定上下文中计算给定 AST 的 Value。

在实现 val2 之前，必须有一种表示上下文的方法。Prolog 术语 bind(X, V) 将表示将变量 X 绑定到值 V。例如，上述示例中所需的将变量 y 绑定到值 3 将表示为 bind(y, 3)。请注意，这些 bind 术语不是 AST 节点；它们是解释器在求值 AST 时创建的。零个或多个 bind 术语的列表将表示一个完整的上下文。空列表是空上下文——即未绑定任何变量的上下文。

这个谓词将在上下文中查找变量的绑定：

```
lookup(Variable, [bind(Variable, Value)|_], Value).
lookup(VarX, [_|Rest], Value) :-
    lookup(VarX, Rest, Value).
```

请注意第一条规则末尾的剪切：当上下文包含多个



针对同一变量的绑定，查找只能找到第一个。因此，当解释器处理 let 表达式时，应通过将新绑定项添加到列表头部来构建新上下文。这样一来，新定义将隐藏同名的任何先前定义，这正是期望的行为。

现在让我们为 Language Two 定义一个解释器。

```
val2(plus(X, Y), Context, Value) :-
    val2(X, Context, XValue),
    val2(Y, Context, YValue),
    Value is XValue + YValue.

val2(times(X, Y), Context, Value) :-
    val2(X, Context, XValue),
    val2(Y, Context, YValue),
    Value is XValue * YValue.

val2(const(X), _, X).

val2(var(X), Context, Value) :-
    lookup(X, Context, Value).

val2(let(X, Exp1, Exp2), Context, Value2) :-
    val2(Exp1, Context, Value1),
    val2(Exp2, [bind(X, Value1) | Context], Value2).
```

这个 val2 谓词说明了如何求值 Language Two 表达式。这里，它对 let val y = 3 in y*y end 的 AST 进行求值：

```
?- val2(let(y, const(3), times(var(y), var(y))), [], X).
X = 9.
```

下面是一个带有嵌套 let 表达式的 Language Two 程序：

```
let val y = 3 in
    let val x = y * y in
        x * x
    end
end
```

val2 对该程序的 AST 进行求值：

```
?- val2(let(y, const(3),
        let(x, times(var(y), var(y)),
            times(var(x), var(x))),
        []).
X = 81.
```

下一个示例表明，该程序实现了经典的块作用域规则，即内部定义隐藏同名的外部定义。该表达式为 let val y = 1 in let val y = 2 in y end end。

```
?- val2(let(y, const(1), let(y, const(2), var(y))), [], X).
X = 2.
```

最后这个示例表明，该程序仍然可以对 Language One 子集中的表达式进行求值。这里的表达式是 1+2*3。

```
?- val2(plus(const(1), times(const(2), const(3))), [], X).
X = 7.
```

### 自然语义

val2 实现中的思想也直接出现在 Language Two 的自然语义中。与 Language One 一样，将定义一个捕获 AST 如何求值的关系。将使用与之前相同的符号 ->，但 Language Two 的 -> 关系与 Language One 不同。新 -> 关系左侧出现的事物不仅仅是 AST，它们是包含 AST 及其求值上下文的对。将写作 <E,C>->v，以表示在上下文 C 中对 AST E 求值会产生最终值 v。以下是定义该关系的规则：

```
<E1,C>->v1, <E2,C>->v2
(plus(E1,E2),C)->v1+v2

<E1,C>->v1, <E2,C>->v2
(times(E1,E2),C)->v1*v2

(const(n),C)->eval(n)

(var(v),C)->lookup(C,v)

<E,C>->v1, <E2,bind(x,v1);C>->v2
(let(x,E1,E2),C)->v2
```

这五条规则与 val2 的五个 Prolog 子句紧密对应。为了完整，该语义需要为低级函数（+、* 和 eval）、新函数 bind 和 lookup 以及 cons 操作（::）提供定义。

### 关于错误

Language One 非常简单，任何语法正确的程序都可以在不出错的情况下运行。Language Two 则不然。特别是，程序可能包含对未在任何定义作用域内的变量的引用。在这种情况下，`val2` 解释器有明确的行为：它会失败，表明该表达式没有定义任何值。

```
?- val2(let(a, const(1), var(b)), [], X).
false .
```

同样，`->` 关系不会将此类错误程序与任何最终值关联。

通常，语言系统会在解析后、运行程序前执行各种错误检查。这些检查包括确保所有变量都已定义，以及（在静态类型检查语言中）确保存在一种一致的方式为程序中的所有内容分配类型。语言定义的这一部分有时被称为 *静态语义*：既不是正式语法的一部分，也尚未属于运行时行为的定义部分。我们一直在指定的运行时语义称为 *动态语义*。

在形式语义中处理错误的一种方法是分别指定静态语义和动态语义。我们可以指定 Language Two 程序合法的含义（每个对变量的引用都在该变量的某个定义作用域内），然后允许规范的动态部分假设运行中的程序是合法的。这可以处理 Language Two 中可能出现的所有错误。

然而，在全功能语言中，还有其他无法如此轻松处理的错误类型。异常处理的运行时行为必须在语义的动态部分中指定。这可以通过自然语义来完成。一种方法是让 `->` 关系具有一组最终结果，包括正常终止和异常终止。例如，如果 AST 中的 `divide` 节点因除以零而引发异常，`->` 可以定义为处理这两种结果。

```
{divide(const(6), const(3)), C}-><normal, 2>
```

```
{divide(const(6), const(0)), C}-><abrupt, zerodivide>
```

本书将不再进一步探讨错误语义问题；仅为正确程序提供动态语义就已经相当具有挑战性了。

### 23.4 Language Three—添加函数

现在让我们通过添加 ML 风格的函数值和函数调用来扩展 Language Two。（不要惊慌，它没有最初看起来那么困难！）将添加新标记 fn 和 =>，并将修改语法以允许 fn 表达式和函数应用。以下是 Language Three 的语法：

```
<exp> ::= fn <variable> => <exp> | <addexp>
<addexp> ::= <addexp> + <mulexp> | <mulexp>
<mulexp> ::= <mulexp> * <funexp> | <funexp>
<funexp> ::= <funexp> <rootexp> | <rootexp>
<rootexp> ::= let val <variable> = <exp> in <exp> end
           | ( <exp> ) | <variable> | <constant>
```

与 ML 一样，函数应用的优先级高于加法或乘法。Language Three 中的这个程序使用了新的结构：

```
(fn x => x * x) 3
```

（括号是必需的。）Language Three 程序需要定义两种新的 AST 节点。形式为 apply(Function,Actual) 的节点将表示将 Function 应用于 Actual 参数。形式为 fn(Formal,Body) 的节点将表示带有给定 Formal 参数和 Body 的 fn 表达式。因此，上述示例的 AST 为

```
apply(fn(x, times(var(x), var(x))), const(3))
```

### 解释器

要构建解释 Language Three 的谓词 val3，首先重用 val2 的所有子句。所有先前的结构，包括 let，仍然以相同的方式工作：

```
val3(plus(X, Y), Context, Value) :-
    val3(X, Context, XValue),
    val3(Y, Context, YValue),
    Value is XValue + YValue.

val3(times(X, Y), Context, Value) :-
    val3(X, Context, XValue),
    val3(Y, Context, YValue),
    Value is XValue * YValue.
```

```
val3(const(X), _, X).
val3(var(X), Context, Value) :-
    lookup(X, Context, Value).
val3(let(X, Exp1, Exp2), Context, Value2) :-
    val3(Exp1, Context, Value1),
    val3(Exp2, [bind(X, Value1) | Context], Value2).
```

需要添加额外的 val3 子句来处理这两个新的 AST 节点。fn 节点求值为函数值，该值仅包含形式参数和（未求值的）函数体：

```
val3(fn(Formal, Body), _, fval(Formal, Body)).
```

在此子句中，请注意 fn 项是 AST 的一部分，而 fval 项不是——它是解释器在求值 AST 时创建的那些项之一，就像你已经看到的 bind 项一样。上述规则创建一个 fval 项，它包含与 AST 中的 fn 项完全相同的信息：形式参数（程序中的变量名）和函数体（AST 的一个未求值子树，仅在用实际参数调用函数时才会求值）。你可能会问，为什么要费心使用 fval 项——为什么不直接让 fn 项求值为它自身呢？使用两种不同类型的项是有原因的，尽管目前它们包含相同的信息，你很快就会明白。

对 apply 节点求值的方法是：先求值函数（记住，它求值为 fval 项），再求值实际参数，然后在形式参数绑定到实际参数值的环境中求值函数体。

```
val3(apply(Function, Actual), Context, Value) :-
    val3(Function, Context, fval(Formal, Body)),
    val3(Actual, Context, ParamValue),
    val3(Body, [bind(Formal, ParamValue) | Context], Value).
```

仅此而已。新的谓词 val3 现在解释了函数调用和函数定义。这里它对表达式 (fn x => x * x) 3 进行求值：

```
?- val3(apply(fn(x, times(var(x), var(x))),
              const(3)),
        [], X).
X = 9.





第10章探讨了静态作用域和动态作用域技术之间的区别。请考虑以下 Language Three 代码。这个表达式的值应该是多少？

```
let val x = 1 in
let val f = fn n => n + x in
let val x = 2 in
f 0
end
end
end
```

答案取决于 Language Three 使用的是静态作用域还是动态作用域。在静态作用域下，函数 f 函数体中 x 的绑定将由定义 val x = 1 控制，因此该表达式的值为 1。在动态作用域下，函数 f 函数体中 x 的绑定将由定义 val x = 2 控制，因此该表达式的值为 2。根据语义，Language Three 的行为如下：

```
?- val3 (let (x, const (1),
             let (f, fn (n, plus (var (n), var (x))) ,
             let (x, const (2),
             apply (var (f) , const (0)) )) ) ,
    [ ] , X) .
X = 2.
```

看来我们拥有动态作用域语义！这可能不是个好主意。第10章展示了动态作用域的一些缺点，并且几乎所有语言（包括 ML）都改为实现静态作用域。

让我们再看看 val3 解释器，看看是什么产生了这种行为。仔细想想，从 val3 的这一个子句就可以明显看出，静态作用域将是不可能的：

```
val3 (fn (Formal, Body) , _, fval (Formal, Body) ).
```

在这个子句中，传给 val3 的第二个参数（上下文）被忽略了。因此，函数值不会跟踪其构造时的上下文。这意味着当它运行时，将无法在该上下文中查找变量。相反，在运行函数时，val3 使用调用者的上下文，如下面强调所示：

```
val3 (apply (Function, Actual) , Context, Value) :-
val3 (Function, Context, fval (Formal, Body)) ,
val3 (Actual, Context, ParamValue) ,
val3 (Body, [bind (Formal, ParamValue) | Context] , Value) .
```

在该子句的最后一个条件中，函数体在一个新上下文中求值，该上下文将形式参数的绑定添加到调用者自己的 Context 中。这就是动态作用域。

要改为静态作用域，必须重新定义这两个有问题的子句。函数值必须包含运行它所需的上下文。还记得第12章中的嵌套链接（nesting-link）思想吗？函数的实现及其嵌套链接被保存在一起以形成函数值。这就是 `val3` 在求值 `fn` 节点时需要做的：

```
val3 (fn (Formal, Body), Context, fval (Formal, Body, Context)).
```

`fval` 项被解释器用来将实现和静态上下文保持在一起。（这就是为什么 `fn` 节点不会求值为它自身。）现在，只需修改 apply 节点的子句，以便在求值函数体时使用记录的上下文。

```
val3 (apply (Function, Actual), Context, Value) :-
val3 (Function, Context, fval (Formal, Body, Nesting)) ,
val3 (Actual, Context, ParamValue) ,
val3 (Body, [bind (Formal, ParamValue) | Nesting] , Value) .
```

这些更改产生了静态作用域语义。之前给出动态作用域结果的同一示例，现在给出静态作用域结果，这与 ML 产生的答案相同：

```
?- val3 (let (x, const (1)) ,
let (f, fn (n, plus (var (n), var (x))) ,
let (x, const (2) ,
apply (var (f) , const (0)))) ,
[ ] , X).
X = 1.
```

即使是 ML 风格的高阶函数也可以在 Language Three 中编写。例如，这个示例使用了静态作用域：

```
let
val f = fn x =>
let val g = fn y => y + x in
g
end
in
f 1 2
end
```

函数 f 接受一个参数 x，并返回另一个函数，该函数知道如何将 x 添加到其参数中。换句话说，f 是一个柯里化函数，用于添加两个数字。回顾第12章，f 的激活记录在 f 返回时不能被释放。在这个解释器中，由 bind 项表示的上下文取代了激活记录。函数 g 在 f（创建了该上下文）返回后，仍然使用其嵌套上下文。

```
?- val3 (let (f, fn (x, let (g, fn (y, plus (var (y), var (x))) ,
             var (g))) ,
     apply (apply (var (f) , const (1)) , const (2))) ,
     [ ] .
X = 3 .
```

### 自然语义

val3 实现中的思想也直接出现在 Language Three 的自然语义中。将使用与之前相同的符号 ->，但为 Language Three 赋予新的定义。与 Language Two 一样，<E,C>->v 表示在上下文 C 中对 AST E 求值会产生最终值 v。以下是定义该关系的规则。首先，针对动态作用域语义：

- <E1,C>->v1, <E2,C>->v2
- <plus(E1,E2),C>->v1+v2
- <E1,C>->v1, <E2,C>->v2
- <times(E1,E2),C>->v1xv2
- <const(n),C>->eval(n)
- <var(v),C>->lookup(C,v)
- <E1,C>->v1, <E2,bind(x,v1):C>->v2
- <let(x,E1,E2),C>->v2
- <fn(x,E),C>-><x,E>
- <E1,C>-><x,E2>   <E2,C>->v1   <E3,bind(x,v1):C>->v2
- <apply(E1,E2),C>->v2

在这个自然语义中，函数值表示为包含形式参数和函数体的对。要获得静态作用域语义，最后两条规则更改如下：

```
<fn(x,E),C>-><x,E,C>
<E1,C>-><x,E2,C'>   <E2,C>->v1   <E3,bind(x,v1):C'>->v2
<apply(E1,E2),C>->v2
```

现在，函数值表示为包含形式参数、函数体和静态求值上下文的三元组。

### 关于错误

与 Language Two 不同，Language Three 容易出现类型错误。特别是，它有函数值和整数值，很容易编写一个在 Language Three 中将函数用作整数或将整数用作函数的程序；例如 1 1。如你在 Language Two 中所见，解释器在处理此类程序时会失败，表明该语言中未为它们定义任何结果。

```
?- val3 (apply(const(1), const(1))), [ ], X).
false.
```

同样，-> 关系不会将此类错误程序与任何最终值关联。

Language Three 的完整语义必须以以下两种方式之一来处理这个问题。首先，Language Three 可能会进行动态类型检查。在这种情况下，动态语义必须扩展，以解释发生类型错误时在运行时会发生什么。其次，Language Three 可能会进行静态类型检查。在这种情况下，可以假设在语义的动态部分中不会发生类型错误，但必须为类型检查和类型推断提供形式静态语义。无论哪种情况，都超出了本章应有的形式语义范围。

在 Language Three 中，使用动态作用域语义，可以实现递归函数。以下是一个这样的程序：

```
let val f = fn x => f x in f 1 end
```

在静态作用域语义下，这是不合法的，因为 f 的定义作用域不包括函数体。但在动态作用域下，未定义的 f 会在调用者的上下文中找到。当然，这个程序不会终止。语义对此有何说法？

val3 解释器只是进行解释。由于程序永远不会终止，val3 也永远不会终止。它不会为表达式找到值，也不会像类型错误那样只是返回 false。另一方面，自然语义不是解释器。它只是对关系（即 -> 关系）的数学定义。-> 关系不会将非终止程序与任何最终值关联。因此，它不区分错误程序的情况和非终止程序的情况。这在自然语义中很典型。

### 关于求值顺序

现在是时候提到迄今为止被忽略的一个语义问题了：求值顺序。在求值表达式 (f 1) + (g 1) 时，先调用 f 还是 g？val3 解释器在 AST 中对 plus 节点求值时，先求值左操作数，再求值右操作数，然后将结果相加。但是，自然语义并未指定求值顺序。plus 节点的规则指出，如果第一个操作数求值为 v1，第二个操作数求值为 v2，则整个节点求值为 v1 + v2，但完全未提及求值顺序。事实上，根据自然语义，这个问题毫无意义。没有副作用，并且（假设有适当的静态类型检查语义）没有运行时错误，因此求值顺序是不可观察的。

对于具有副作用或运行时错误的语言来说，这行不通，因为这些特性使求值顺序变得可观察。例如，如果 f 将 1 赋值给全局变量 x，而 g 将 2 赋值给 x，那么在求值表达式 (f 1) + (g 1) 后 x 的值取决于求值顺序。对于此类语言，形式语义必须指定合法的求值顺序——或者，如果实际顺序取决于实现，则指定所有合法的求值顺序。

以下是一个简单的 Java 示例，其结果取决于求值顺序：

```
x=1;
x= (x=2);
```

可以将第二条语句视为分三个步骤执行，但它们以什么顺序发生？该语句的 AST 无法回答这个问题。这取决于语言语义的定义。有三种可能性：

```
x=2;
oldx=x;
x=oldx+2;
```

```
oldx=x;
x=2;
x=oldx+2;
```



oldx = x;
x = oldx + 2;
x = 2;

这三种不同的顺序会产生三个不同的最终 x 值（分别为 4、3 和 2）。Java 语义的定义规定了上述第二种顺序；唯一允许的结果是最终值 3。相同的语法在 C 中也是合法的，但语义不同。它取决于实现，所有结果都是允许的。

对于具有副作用或运行时错误的语言，正式语义需要处理许多求值顺序问题。幸运的是，Language Three 没有出现此类问题。

### 23.5 其他形式语言语义

自然语义只是定义编程语言形式语义的许多方式之一。主要有三种方法：操作语义、公理语义和指称语义。自然语义是其中第一种方法的示例。

### 操作语义

操作语义逐步指定程序执行时会发生什么。这听起来像解释器，不是吗？但操作语义以抽象的方式定义程序执行中的“步骤”。操作语义为该语言的解释器提供了数学模型。操作语义有几种不同的变体，它们在对解释进行建模的抽象程度上有所不同。

自然语义是最抽象的。它定义了程序与其最终结果之间的关系——例如最终值（针对函数式程序）或最终机器状态（针对命令式程序）。实际上，自然语义将解释定义为一个大步，其合理性由冗长的证明支持。自然语义有时被称为大步操作语义。它非常有用，因为最终结果有时是对计算唯一感兴趣的内容。例如，优化编译器可以更改计算的中间步骤，但必须保留最终结果。另一方面，自然语义对于研究计算过程中发生的情况并不十分有用。它对无限计算不置一词，只指出它们不会产生最终值。

为了推理计算的中间步骤，可以使用一种抽象程度较低的操作语义。结构操作语义（SOS），也称为小步操作语义，将计算指定为一系列更小的步骤。仍然存在规则，与自然语义非常相似，但这些规则定义的关系是计算一个状态与下一个状态之间的关系。结构操作语义为无限计算指定一个无限状态序列。

如果步骤足够小，且每个步骤的条件足够简单，结构操作语义就开始越来越像解释器的实现。它通过应用规则将每个状态转换为下一个状态，直到达到最终状态，从而解释程序。然而，这些状态仍然相当抽象。该解释器是为简化解释而设计的抽象机器服务的，而不是为使执行高效而设计的机器服务的。

操作语义对于指导真实解释器和编译器的开发并证明其正确性特别有用。

### 公理语义

断言的使用是一种常见的编程技术。在代码的关键点上，程序员会放置关于他或她预期为真的陈述。例如，这里是第 15 章 Stack 类中的 remove 方法：

```
public String remove() {
    Node n = top;
    top = n.getLink();
    return n.getData();
}
```

该方法只有在调用时栈中有元素时才能工作，因此可能会添加这样的断言：

```
public String remove() {
    assert(top != null);
    Node n = top;
    top = n.getLink();
    return n.getData();
}
```

如果被测试的断言结果为假，assert 方法可能会打印错误消息或抛出异常。然而，即使 assert 不做任何事情，断言作为文档仍然有价值。此类断言甚至可用于记录方法的其他一些重要属性：

```
public String remove() {
    // P: length X of list starting from top is > 0
    Node n = top;
    top = n.getLink();
    return n.getData();
    // Q: length of list starting from top = X - 1
}
```

如何证明方法中的断言是正确的？这只是提出那个关键问题的另一种方式：如何证明方法相对于其规范是正确的？如何证明排序真的排序，搜索真的查找，自动驾驶真的驾驶？为了推理断言，你需要了解每个语句如何影响它们。例如，当你知道断言 P 在语句 S 之前成立时，你在语句 S 之后能做出的最强断言是什么？这实际上是关于 S 语义的问题。公理语义以一种有助于推理断言的方式定义语言的语义。

公理语义可能为每个语句 S 定义一个断言转换器。一种方法是给出函数 sp(P,S)，它计算最强后条件，即在断言 P 在语句 S 之前为真的情况下，你在语句 S 之后能做出的最强断言。另一种通常更有用的表述是反向提问：给定希望在语句 S 之后成立的某个断言 Q，为了保证它，在语句 S 之前必须成立的最弱断言是什么？公理语义可能定义函数 wp(S,Q)，它计算最弱前条件，即程序员在执行语句 S 之前必须建立的最小断言，以便断言 Q 在 S 之后为真。

公理语义可能使用 Hoare 三元组来表达语句 S 的属性，形式如下：

{P} S {Q}

这表示，如果断言 P（前条件）在执行语句 S 之前为真，那么断言 Q（后条件）在之后也为真。（某些形式处理部分正确性。其含义是，如果 P 在之前为真，并且 S 完成，那么 Q 在之后为真。）公理语义可能为 Hoare 三元组提供推理规则，例如针对 if 语句的规则：

```
{E ^ P} S_1 {Q} {¬E ^ P} S_2 {Q}
----------------------------------
{P} if E then S_1 else S_2 {Q}
```

公理语义必须使用特定的断言词汇。这很少旨在成为能够捕捉程序执行每个细节的词汇，公理语义也很少旨在成为语言的完整规范。这正是使其对于推理断言和正确性有用的部分。理想情况下，操作语义是语言的完整规范。你可以用它来推理断言，但它并不是这项工作的合适工具。它太详细、太底层；基于操作语义的程序正确性证明太长太详细，无法令人信服。对于推理程序断言和正确性，公理语义更为合适。

公理语义不仅在程序编写后对推理程序正确性有用，还可以指导正确程序的开发。有一种关于编程的学派认为，程序和正确性证明应同时开发，证明思想有助于指导编程。这要求程序员对该语言的公理语义有工作知识。

### 指称语义

在数学上最优雅的语义类型是指称语义。指称语义有两个关键属性。

首先，根据指称语义，程序中的每个短语都表示某个数学域中的元素。这里的“域”一词具有正式含义，此处不再详细阐述；本质上它只是一个集合，但满足某些数学属性。被表示的域可能是整数域、整数数组域或函数域。最后一种最常见，大多数有趣的域都是函数域。指称语义将程序的每个部分映射到某个此类域的元素。

指称语义的第二个关键属性是，它通过组合组件短语的含义，以组合方式定义程序较大短语的含义。可以说操作语义具有两个关键属性中的第一个，因为 → 关系通常是一个函数。但操作语义以操作方式定义这个函数，作为可能不终止的计算步骤序列的最终结果。指称语义仅通过组合更简单的指称来构建其指称，根本不诉诸解释。

例如，指称语义可能会说整数常量表示整数域中的某个元素，如下所示：

```
D[[const(c)]] = eval(c)
```

然后它可能会说求和是其组件之和，如下所示：


```
D[[plus(E1,E2)]] = D[[E1]] + D[[E2]]
```

注意组合性——它用各部分的含义来定义求和的含义。对于没有副作用的加法来说，这还不算难，但对于其他编程语言构造则更难。例如，对于带有赋值的语言，可以说赋值语句的指称是一个函数，它接受当前环境并产生一个新环境：

```
D[[assign(v,E)]](σ) = σ[v -> D[[E]]]
```

指称 D[[assign(v,E)]] 是一个函数，它接受当前环境 σ 并产生一个新环境，在该新环境中，变量 v 的绑定已被表达式 E 的指称所替换。

困难之处在于，当你尝试为那些可能因循环或递归而不终止的构造给出指称时。例如，在命令式语言中，可能需要定义 while 循环的指称 D[[while(E)S]]。while 循环的指称，如同赋值语句的指称一样，可能是一个从环境到环境的函数。在这种情况下，它将是将循环开始时的初始环境映射到循环终止时的最终环境（或某个其他值以指示不终止）的函数。以组合性的方式定义这一点，即用表达式 E 和语句 S 的指称来定义，而不诉诸描述要执行步骤的操作性描述，这是一个有趣的练习。不幸的是，这需要比本书所涉及的更多数学：格、偏序和不动点的数学。感兴趣的读者应参阅本章末尾的进一步阅读部分。

### 23.6 结论

本章展示了三种不同的形式语义：操作语义、公理语义和指称语义。每种都对某些事物有用。操作语义尤其适用于语言实现。公理语义尤其适用于证明用该语言编写的程序中的断言，并指导正确程序的构建。指称语义尤其适用于证明一般程序属性，例如两个程序或程序片段的等价性。

除了这些特定应用之外，所有不同形式的语义都有价值，原因你无疑已经观察到：它们非常难以阅读。

为什么这很有价值？大多数编程语言语义定义根本不使用形式方法，而是非正式地描述语言。非正式描述的问题在于它们总是看起来合乎情理。它们太容易阅读了。我们点头微笑，自欺欺人地认为语言定义得很好，即使定义中充满了错误、矛盾和歧义。也许是因为主题的困难，或者也许只是人性使我们相信所读的一切。出于任何原因，非正式语言定义几乎不可能进行批判性阅读。

诺贝尔物理学家理查德·费曼说："科学是一种尽量不自欺的方法。"形式语义就在这个意义上是科学的。使用形式语义是一项练习，它迫使我们以（有时令人痛苦的）清晰和精确来思考编程语言的定义。它帮助我们不要对自己创造的语言自欺欺人。

## 练习

### 练习 1

在语言三中，对于任何变量 x 和任何表达式 E1 和 E2 以及在任何上下文中，表达式 let val x = E1 in E2 end 与表达式 ((fn x => E1) E1) 等价。

- a. 使用语言三的自然语义的动态绑定版本，证明上述断言为真。提示：证明自然语义中 (apply(fn(E1,E2),C))->v 的条件与 <let(E1,E2,E3),C>->v 的条件等价。
- b. 使用自然语义的静态绑定版本证明这一点。

之前的结果表明，可以通过函数定义和应用来实现 let。这样一来，语言三中的 let AST 节点本可以被省略，Prolog 解释器和自然语义也可以相应地简化。

### 练习 2

在本练习中，你将定义语言四，它是语言三的扩展。以下是语言四中的示例程序，展示了所有新构造：

```
let
  val fact = fn x => if x<2 then x else x * fact (x-1)
in
  fact 5
end
```

如你所见，语言四通过三个新构造扩展了语言三：用于比较的 < 运算符、用于减法的 - 运算符以及条件（if-then-else）表达式。上面的示例程序定义了一个递归阶乘函数，并用它来计算 5 的阶乘。

- a. 通过添加所需的三个额外构造来扩展语言三的语法，定义语言四的语法。展示你的新 BNF。确保它是无歧义的。
- b. 定义与扩展语法匹配所需的三种新 AST 节点。扩展语言三的 Prolog 实现以处理它们。（你需要从动态作用域实现开始，因为静态作用域实现无法处理递归定义。出于这个原因，上面的示例程序在 ML 中是不合法的。）验证你的实现正确计算了示例程序——5 的阶乘是 120。
- c. 为语言四提供自然语义。

### 练习 3

在语言三的静态作用域语义下，递归函数是不合法的，因为变量定义的作用域不包括函数体。ML 的工作方式相同。由 fun f ... 生成的 f 的定义的作用域包括正在定义的函数体，但由 val f = fn ... 生成的 f 的定义的作用域不包括。因此，在 ML 中，只有 fun 定义可以是递归的。

- a. 扩展练习 2 中语言四的语法，以允许使用 fun 进行简单定义，例如，以下程序是合法的：
  `let fun f x = x + 1 in f 1 end`
- b. 定义与扩展语法匹配所需的新 AST 节点。扩展语言四的 Prolog 实现以处理它们。对两种函数定义（fun f ... 和 val f = fn ...）都使用静态作用域实现。允许使用 fun 定义的函数是递归的。提示：静态作用域的 val3 使用了 fval 术语来表示用 fn 创建的函数值。使用不同的术语来表示用 fun 定义创建的函数值——一个记录函数名称的术语——以及一个不同的 apply 子句来处理它。尝试在用 fun 定义的递归阶乘函数上测试你的实现。
- c. 为你的扩展语言提供自然语义。

### 练习 4

语言三的静态作用域和动态作用域语义都规定按值传递参数。它们在调用函数之前对每个参数求值。

- a. 实现一个使用静态作用域和按名传递参数的语言三 Prolog 解释器。（虽然在没有副作用的情况下很难测试这一点，但你至少应该能够通过实验验证，如果对应的形式参数从未被使用，你的解释器不会对实际参数求值。）
- b. 为该语言提供自然语义。

### 练习 5

在本练习中，为名为 After 的语言定义语义。以下是 After 的 BNF 语法：

```
<exp> ::= <exp> > <difexp> | <difexp>
<difexp> ::= <difexp> - <mulexp> | <mulexp>
<mulexp> ::= <mulexp> * <rootexp> | <rootexp>
<rootexp> ::= after <stmt> get <exp> end
| (<exp>) | <variable> | <constant>
<stmt> ::= <compound-stmt> | <while-stmt> | <assignment-stmt>
<compound-stmt> ::= { <stmt-sequence> }
<stmt-sequence> ::= <stmt-sequence> <stmt> | <stmt>
<while-stmt> ::= while ( <exp> ) <stmt>
<assignment-stmt> ::= <variable> := <exp> ;
```

该语法的起始符号是 <exp>，因此程序是一个待求值的表达式。非正式地说，After 的工作方式如下：

- 程序操作的所有值都是整数。
- a > b 的值为 1（如果 a 大于 b），否则为 0。
- a - b 的值为差值，a 减去 b。
- a * b 的值为乘积，a 乘以 b。
- after s get e end 的值为表达式 e 的值，在当前环境中执行语句 s 后得到的最终环境中求值。s 对当前环境所做的更改在 after 表达式外部不可见。
- 在复合语句中，对环境的更改是累积的。复合语句中的每个语句都会看到前一个语句留下的任何环境更改。




- 语句 `while (e) s` 对守卫表达式 `e` 求值。若守卫为 0，则不再发生其他情况；若守卫不为 0，则执行主体语句 `s`，整个动作重复。
- 赋值语句 `v := e` 改变当前环境中变量 `v` 的值（若这是在此环境中对 `v` 的首次赋值，则为 `v` 引入一个值）。

例如，以下 After 表达式计算 5 的阶乘：

```
after {
 n = 5;
 sofar = 1;
 while (n > 0) {
 sofar = sofar * n;
 n = n - 1;
 }
 } get sofar end
```

- a. 为该语法定义所需的 AST 节点类型。提示：对于复合语句，尝试使用节点 seq (X, Y) 表示两条语句的序列，先 X 后 Y。更长的复合结构可用此 seq 表示，例如 seq (X, seq (Y, Z))。为 After 实现一个 Prolog 解释器。展示上述程序作为 AST 的表示，并展示你的 Prolog 解释器对该 AST 的输出。
- b. 给出 After 的自然语义。

## 进一步阅读

即使在入门级别，学习形式语义也离不开相当数量的数学。这是一本优秀的书籍，其中的数学不多不少，恰到好处，并介绍了其使用的所有非同寻常的数学：

Nielsen, Hanne Riis, and Flemming Nielson. 《带应用的语义：一本引言》. London: Springer, 2007.

特别关注公理语义的读者可能希望查阅这本经典著作：

Gries, David. 《程序设计科学》. New York: Springer-Verlag, 1981.

本书介绍了一种使用公理语义来指导可证明正确程序开发的技术。编程的公理方法很难——也许对大多数程序员来说太难了，因为它并没有赢得许多追随者。但就像形式语义本身一样，技术的困难也是其优点的一部分。它能帮助你不至于对自己编写程序的正确性自欺欺人。

![](img/59c71329d91531d37012d04b9ebf1704_542_0.png)

## 第 24 章

## 编程语言的历史

### 24.1 简介

编程语言史占据着荣誉地位，是本书的最后一章。它排在最后而不是首先，因为如果不先了解编程语言的概念，就无法阅读这一章。

在一个简短的章节中，不可能完整讲述编程语言的全部历史。相反，只按时间顺序呈现了其中许多有趣故事的精选。如果这些故事引起了你的兴趣，本章末尾的“进一步阅读”部分建议了可以深入了解的途径。

### 24.2 编程的先史

编程语言的故事始于可编程计算机发明之前很久。本节包含编程语言先史中的三个故事。

### 巴比伦程序员的故事

在幼发拉底河畔、现代巴格达附近，矗立着古城巴比伦。它是由汉谟拉比大约在公元前 1790 年建立的巴比伦帝国的都城。巴比伦帝国使用楔形文字。楔形文字简单来说就是“楔形的”，该文字由楔形符号组成。考古学家已找回许多带有这种文字的泥板。尽管泥板上记录的语言已不再使用，但它们已被翻译，并讲述了一个有趣的故事。

巴比伦帝国是艺术、商业、农业、宗教和科学的繁荣中心。我们当然在这里关注的是科学：巴比伦人拥有发达的数学。他们使用六十进制数字制，其痕迹至今仍可见于我们的时间单位（一小时 60 分钟）和角度单位（一个圆 360 度）。他们使用一种浮点记数法，不明确表示指数；例如，写作的数 1,10 可能表示 1 × 60¹ + 10 × 60⁰ = 70，或 1 × 60⁰ + 10 × 60⁻¹ = 11/6，或者，一般来说，对于任意 i，表示 1 × 60⁽¹⁻ⁱ⁾ + 10 × 60⁻ⁱ。推测，巴比伦数学家在工作时会心中记住正确的指数——这通常不难，因为他们只需将结果估算到 60 的幂次以内。在没有明确指数的情况下进行浮点计算的想法出现在几个更现代的例子中：计算尺就是这样工作的（十进制），许多最早的数字计算机也是这样工作的。

已找回的许多楔形文字泥板记录了计算指令——实际上是算法。以下是其中一份的部分翻译：

- 一个水池。
- 长等于高。
- 已挖出一定体积的泥土。
- 横截面积加上这个体积等于 1,10。
- 长是 30。宽是多少？
- 应该将长 30 乘以 ...

这些指令接着描述了如何计算宽度。变量作为值的符号占位符的想法似乎并未出现。尽管如此，该描述是一个算法，而不仅仅是特定计算的跟踪。数字 1,10 和 30 作为所描述的一般计算过程的示例给出。这些指令甚至使用标准语法；例如，它们总是以陈述“这就是该过程”来结束。

没有人知道巴比伦人（或者可能是更早的苏美人，同样使用楔形文字）何时开始以这种方式记录算法，也没有人知道他们进展到了何种程度。已找回的楔形文字泥板似乎只是一小部分，是他们成就图书馆中的几页。从巴比伦程序员的故事中有一点是明确的：编程是书面语言最早的用途之一。¹

### 穆罕默德·阿尔·花拉子密的故事

在同一座古城巴比伦附近，矗立着现代城市巴格达。该城市建立于公元 762 年左右，成为伊斯兰世界的伟大城市之一，是著名的学术、艺术和诗歌中心。在城市建立后不久，即公元 780 年至 850 年之间，一位名叫穆罕默德·阿尔·花拉子密的宫廷数学家生活并著作。

他的两本书影响极为深远。一本名为《Kitā al-jabr wa'l-muqābala》（约简与对抗的计算）。“algebra”一词源自其书名。该著作被翻译成拉丁文并传入欧洲，而当时的欧洲在科学上落后于世界其他地区。它在欧洲作为数学教材使用了 800 年。

他另一部主要作品的原始阿拉伯文本现已失传。它也被翻译成拉丁文，并强烈影响了中世纪欧洲数学的进程。其拉丁文标题为《Algoritmi de numero Indorum》。“Algorithm”一词是 Al-Khorezmi 名字的拉丁化形式，也是我们单词 algorithm 的来源。该书给出了针对我们今天使用的位值数制的算法：一种包含零符号的十进制位值数制。（许多人称这种数制的符号为阿拉伯数字，但 Al-Khorezmi 称它们为印度数字。它们似乎起源于印度。）

Al-Khorezmi 的书籍将一种根本性的技术引入欧洲：一种数据结构（新的数制）及其相关算法。欧洲的数学陷入罗马数字的泥潭，这是一种完全不适合计算的技术。今天，当我们想到技术进步时，我们想到的是机器；但 Al-Khorezmi 的书籍所教授的算法的影响，与任何机器一样重大。

### 奥古斯塔·埃达，洛夫莱斯伯爵夫人的故事

乔治·戈登，拜伦勋爵，是一位在 19 世纪初生活并创作的英国诗人。他是一位相貌英俊、社会地位显赫的人，一位才华横溢的诗人和讽刺作家，一位藐视社会惯例的人，一位游历世界的旅行者，一位忧郁的哲学家，以及一位

1. 编程语言如今已繁衍到如此程度，以至于让人联想到巴比伦人的另一项成就，这项成就可能始于汉谟拉比时代：圣经中称为巴别塔的神庙塔的建造。





暴戾的情人——至少，这是他公众浪漫化的形象。他的妻子更直接地认识到他是一个施虐的酒鬼。两人在女儿奥古斯塔·艾达出生后不久就分居了。尽管埃达之后再也没有见过她的父亲，但他的恶名使她终生处于公众视野中。

当时在英格兰（以及其他地方），女性被剥夺了接受高等教育的权利。特别是，数学和科学被认为不适合女性学习，女性也不被允许获得大学学位。但艾达的母亲对数学有些兴趣（拜伦称她为他的“平行线公主”），并坚持为女儿提供扎实的科学教育——部分原因是作为一种解毒剂，以对抗人们担心艾达从父亲那里继承的情感过度。艾达19岁结婚，育有三个孩子。她的丈夫后来成为第一代洛夫莱斯伯爵，支持她非传统的兴趣。艾达，现在是洛夫莱斯夫人，设法继续在私人导师指导下学习数学。

英国数学家查尔斯·巴贝奇当时正在致力于他毕生的项目——计算机器的设计与构建。他的差分机是一种自动执行计算的机械装置；我们现在会称其为打印计算器。其开发曾一度由政府资助，但未能完成建造。他的分析机则更进一步：一种完全机械的，但在概念上现代的计算机。它有一个处理单元和一个存储器（他称之为磨坊Mill和仓库Store）。它是可编程的，使用穿孔卡片。它支持迭代和条件分支。它具有一些我们现在称为流水线的特征。有许多输入和输出设备的设计。这是一个出色的设计，尽管从未建成。

巴贝奇是洛夫莱斯家族的朋友，洛夫莱斯夫人研究了巴贝奇机器的设计。1842年，意大利工程师路易吉·梅纳布雷亚撰写了一篇描述巴贝奇分析机的论文，该论文发表在一份瑞士期刊上。洛夫莱斯夫人将论文翻译成英文，并用她自己的解释性注释将其篇幅扩充了四倍。她于1843年在一份科学期刊上发表了论文《分析机概要》。注释的作者仅署名为A.A.L.，因为女性作者身份当时不被认为合适。

这些注释包含了一段计算著名数学序列（即伯努利数）的程序的详细描述。因此，洛夫莱斯夫人有时被称为第一位程序员——这几乎可以肯定是一种夸张，因为论文中的程序是由巴贝奇提出的，尽管她对其进行了文档记录和调试。然而，无论程序的作者是谁，这篇论文都有很好的理由被认为是第一次使用编程语言。早期的书面算法（可追溯到巴比伦人）是用自然语言辅以数学来呈现的。它们旨在由人执行。在《分析机概要》中，程序首次使用编程语言编写——即用于控制分析机的穿孔卡片机器语言。伯努利数程序由25张用于控制磨坊（Mill）的卡片（操作卡片Operation-cards）组成；大约75张额外的卡片（变量卡片Variable-cards），每项操作三张，本可用于指定存储器（Store）中的操作数来源和写入目标。

巴贝奇的分析机，就像100年后的早期电子计算机一样，专注于数值计算。巴贝奇对其非数值应用兴趣不大。洛夫莱斯夫人明白，自动计算可以被视为符号操作，并不局限于纯数值。她推测，这样的机器有一天可能会作曲和生成图形。她写道，

> 然而，一旦应用卡片的想法出现，算术的界限就被超越了；分析机与单纯的“计算机”并无共同之处。它占据着完全独特的地位；它所引发的思考在其本性上极为有趣。通过使机制能够以无限多样和广度的序列组合通用符号，在物质的运算与最抽象的数学科学分支的抽象心理过程之间建立起了一条统一的联系。

现代编程语言Ada以她的名字命名。

### 24.3 早期编程语言

现在来看一些更近代的重要早期编程语言：即在第一台可编程数字计算机之后发明的语言。

### Plankalkül的故事

康拉德·楚塞是一位德国工程师和发明家。1936年，年仅26岁，他在柏林父母的客厅里制造了一台计算机。这台机器后来被命名为Z1，是一种机械计算机，采用了金属条和销钉的巧妙排列，与巴贝奇设计的齿轮机构截然不同。楚塞当时不知道巴贝奇的工作——这或许也是好事，因为对分析机的模仿不如楚塞的原创设计成功。Z1可以手动摇柄驱动，也可以由电动机驱动。Z1在许多方面都具有开创性。它是一台可编程计算机，从穿孔纸带读取程序，这些纸带是由楚塞用旧电影废弃胶片制作的。它像现代计算机一样使用二进制。它使用带有显式指数的浮点数。楚塞的第二款设计Z2，用电话继电器作为算术单元，但仍然使用机械内存。1941年完成的Z3完全采用继电器技术构建。20世纪40年代初，楚塞在柏林开发Z4，他将其设想为一款商业产品。

然而战争介入了。柏林每天遭受猛烈轰炸，楚塞带着他的Z4原型机和怀孕的妻子逃离了城市。他们最终来到希恩施泰因，一个小巴伐利亚村庄，Z4被藏在一个谷仓里。楚塞既是艺术家也是发明家，为了赚钱，他制作当地风景的木版画并卖给美国士兵。

他还于1946年完成了一种他一直在开发的编程语言设计，即Plankalkül，即计划演算。它是一种高级编程语言，其含义在于：它描述算法不是针对特定计算机的指令，而是基于与机器无关的操作。Plankalkül包含了当今高级语言中的许多特性。特别是，

- 它有带表达式的赋值语句。表达式语言包括子表达式和括号。数组引用可以有下标，下标可以是变量。楚塞使用的语法对于习惯现代语言的眼睛来说难以阅读。每条语句最多排列在四行上。一个变量是一个字母后跟一个数字，数字出现在字母正下方的行上。其下方是下标（如果有），再下方是一个可选的注释行，用于标注类型。
- 它有构造类型。唯一的原始类型值是单个比特——Ja-Nein-Werte。从这些值可以构建复合类型，例如整数、浮点数、复数、包括嵌套记录在内的记录、包括高维数组在内的数组，以及可变长度列表。
- 它有控制结构：条件执行、循环和子程序。
- 它有断言。类似于公理语义的断言是在语言内部进行的；而不仅仅是注释。一阶逻辑也用于操作；例如，有一种简单的方法可以引用满足给定谓词的数组的第一个元素。

楚塞使用他的Plankalkül开发了一大批示例程序，从对数组排序到下棋，应有尽有。

Plankalkül从未有过实现，而且任何实现都不可能。语言系统在软件或硬件方面仍然超前于当时的技术水平10多年。Z4的内存由64个字组成，每个字32位，它直接从穿孔纸带执行程序，没有浪费任何一个字来存储单纯的指令。事实上，楚塞为Plankalkül编写的大多数示例程序也超出了他自己硬件的能力。很明显，楚塞理解他发明的一些潜力。他明白未来的硬件将强大得多，未来的软件将足够复杂，以至于需要高级语言。

战后，楚塞回到计算机的商业设计与构建领域。他许多早期的设计和原型在战争中被毁，他的成就多年未得到认可。他的许多想法出现在现代语言中——如此之多，以至于可能让人觉得Plankalkül非常有影响力。事实上，它直到1972年才发表，鲜有人知晓。楚塞的语言想法被他人重新发明。但是，尽管它对编程语言演进的进程几乎没有直接影响，Plankalkül仍然是第一门高级语言。

### Fortran的故事

计算机编程需要各种巧妙的技巧——这也是它如此有趣的一部分。然而，在大型数字计算机的早期，它也是劳动密集型的，现代程序员只能隐约体会到这一点。为第一台大型数字计算机哈佛Mark I编码是使用机器语言完成的——使用八进制，用0到7的数字表示三位一组的比特。在美国海军中，中尉格蕾丝·默里·霍珀博士（后来成为海军少将）是1944年在第一台大型数字计算机哈佛Mark I上工作的第一批程序员之一。这是她在第一届编程语言历史会议上的主旨演讲的一部分：

在编程语言的早期，我们听到最频繁的一句话是，编程计算机的唯一方式是使用八进制。当然，几年后，少数人承认



也许你可以使用汇编语言。……我手头有一份 Mark I 的手册副本。我想，如果你们中的大多数人面对使用 Mark I 手册来编程计算机，都会感到非常惊愕。它只给你代码。之后你就得靠自己写程序了。在那个年代，我们不是程序员。这个词还没有从英国传过来。我们是“编码员。”

Mark I 和其他早期机器缺乏如今使即使是机器级编码也更容易的架构特性。它们表示实数时没有显式指数（巴比伦风格，但以 2 为基数）。它们对数组索引支持很少。它们使用绝对地址，因此即使编码员收集了自己手写的常用子程序库，这些子程序的代码也必须手动修改，以反映它们在内存中加载的地址。

编码员开始开发工具来帮助加快这一过程。汇编器在 20 世纪 50 年代初开发出来。这些汇编器用 ADD 和 MUL 等助记符替代八进制代码，并用符号地址替代手工计算的绝对地址。更雄心勃勃的工具也出现了。有些，比如 Grace Hopper 的 A-0 和 A-2，类似于通过宏展开调用的子程序库。（她后来的系统 B-0，即 FLOW-MATIC，是第一种商业数据处理语言，也是对 Cobol 的主要影响之一——但那是另一个故事。）其他早期编码工具，比如 John Mauchly 在 1949 年的 Short Code 和 John Backus 在 1954 年的 Speedcoding，更像是中间代码解释器。使用这些系统，编码员可以用一种更强大的虚拟机语言编写——一种具有适当浮点数、索引和相对寻址的语言。然后对中间代码进行解释。虽然生成的程序运行速度比直接在物理机器语言中编写的等效程序慢五到十倍，但程序员时间的节省往往弥补了这一点。

节省程序员时间——人们开始意识到这一点的重要性。计算机变得越来越快、越来越强大，而人类却没有，因此编码所花费的时间占项目总成本的比例越来越大。1953 年底，John Backus 给他在 IBM 的上司写了一份备忘录，提议创建一种语言，使 IBM 的大型机计算机 704 的编程更加容易。管理层接受了这个想法，到 1954 年底，Backus 在 IBM 组建了一个研究小组，并产出了一份有趣的文档：“Preliminary Report: Specifications for the IBM Mathematical FORmula TRANslating System, FORTRAN。”世界上第一种流行的高级编程语言即将诞生。

Fortran 项目务实地专注于编译器构建。正如 Backus 和他的团队所看到的，问题是将 Fortran 程序编译为 704 的高效机器代码。Backus 写道，

就我们所知，我们只是边做边编造语言。我们不认为语言设计是一个难题，而只是通往真正难题的简单前奏：设计一个能够生成高效程序的编译器。

从一些基本设计决策开始——赋值语句、数组下标表示法和用于迭代的 DO 循环——Fortran 团队通过添加看似对编程必要的事物并省略会干扰高效程序编译的事物来开发该语言。Fortran 的一些早期设计决策，例如缺乏递归、使用按引用传递参数、将数组维度限制为三个，以及将 DO 循环测试放在循环末尾，都应从这个角度来看待。它们是由实现考量驱动的。如果说 Plankalkül 被设计但从未实现，那么说 Fortran 被实现但从未设计，也只不过是小小的夸张。

Fortran 团队必须克服大量的怀疑。大多数人不相信编译器生成的代码能与手写代码竞争。该团队于 1955 年开始开发编译器，并于 1957 年将第一个版本发布给 IBM 客户。他们实现了目标：Fortran 编译器以其生成的巧妙代码令程序员惊叹。尽管起初存在怀疑，但它很快被采用，并在 1958 年底被 IBM 客户大量使用。

Fortran 成功消除了自 Mark I 早期时代起就一直困扰程序员的许多低级琐事。我怀疑这种改进是 Fortran 设计者在 1954 年报告中写道 Fortran 将“几乎消除编码和调试”时所想到的。当然，正如现代程序员理解这些术语一样，它们既没有被消除，甚至也没有减少。程序员继续在其智慧的极限上工作。但 Fortran 将这些极限提高了，使程序员能够将编码和调试工作集中在更高级别的挑战上。

该语言的一个缺陷是不支持单独编译。随着客户开始编写越来越大的 Fortran 程序，他们遇到了这个问题。修改超过几百行的程序需要太长时间，因为所有代码都必须同时重新编译。单独编译的子程序原本是计划的一部分，但未在第一个版本中实现。它们被包含在 Fortran II 中，该版本于 1958 年发布。随后出现了许多后续版本的 Fortran，以及针对 IBM 704 以外许多机器的实现。（早期的 Fortran 方言非常特定于 IBM 704，包含 SENSE LIGHT、PAUSE、STOP、PUNCH 和 READ DRUM 等语句。）现代 Fortran 方言仍然广泛使用，尤其是用于高性能数值计算。

今天，计算机科学专业的本科生通常会修读编译器构建课程。编译器的初始阶段，即扫描器和解析器，可以由以语言语法的正式定义作为输入的工具自动生成。使用此类工具并应用其他编译器编写技术，学生可以在一个学期内完成一个简单的编译器。但当 John Backus 和他的团队开发第一个 Fortran 编译器时，他们正在探索编译器开发技术的未知领域。他们开创了扫描、解析、寄存器分配、代码生成和优化等许多技术。

John Backus 后来对编程语言做出了许多其他重大贡献。例如，他参与了前两种 Algol 语言的设计，并开发了 BNF（Backus-Naur Form）语法，本书已使用该语法来定义编程语言语法。他最不寻常的成就是，与许多发明家不同，他没有爱上自己的发明。尽管他非常享受 Fortran 项目并为结果感到自豪，但他逐渐认为命令式语言过于低级、过于局限、过于难以推理。他开发了一种纯函数语言 FP，并主张新的、更声明式的计算机编程方法的重要性。1978 年他写道，

> 我的观点是：虽然像 FORTRAN 及其后继语言这样的语言，像它们那样从冯·诺依曼计算机概念中发展出来，或许是自然而必然的，但这类语言主导我们的思考二十年是不幸的。之所以不幸，是因为长期的熟悉会使我们难以理解和采用新的编程风格，而这些风格有一天将提供远大的智力和计算能力。

### Lisp 的故事

就在 John Backus 和他的团队致力于完成第一个 Fortran 实现的同一时期，达特茅斯学院的 John McCarthy 教授正在组织一场会议：达特茅斯人工智能夏季研究项目。1956 年夏季举行的达特茅斯会议标志着一个新领域的诞生。这是第一次组织的人工智能研讨会；事实上，这是首次使用“人工智能”这一术语。这也是该领域许多未来领袖的第一次会面，包括 John McCarthy、Marvin Minsky、Alan Newell 和 Herbert Simon。

在达特茅斯会议上，Alan Newell、J. C. Shaw 和 Herbert Simon 进行了最令人印象深刻的演示。他们实现了一个名为 Logic Theorist 的系统，可以自动证明命题逻辑定理。Logic Theorist 是用一种名为 IPL 的语言编写的，该语言支持处理链表。使用链表是新颖的，引起了 McCarthy 的注意。4 McCarthy 为他的 AI 项目想要一种语言。他正在处理句子和公式，并意识到列表处理能力会很有用。他还意识到 IPL 不是答案。IPL 是一种非常低级的语言，与 JOHNNIAC 计算机的架构紧密相关。McCarthy 阅读了关于 Fortran 项目的内容，并希望使用高级语言工作。

事实上，McCarthy 接触的第一种语言是 Fortran 的扩展。IBM 的一个小组受达特茅斯会议的启发，着手研究一个人工智能问题。他们的问题涉及平面几何证明。为了支持它，他们用列表处理功能扩展了 Fortran。McCarthy 是该项目的顾问，所得语言称为 FLPL，即 Fortran List Processing Language。但 FLPL 并未令 McCarthy 满意。通过编写一些 AI 应用程序，包括下棋系统和符号微积分系统，McCarthy 发现了一些他想要的缺失功能。

首先，他想要一个条件表达式。Fortran 有一个三向条件分支语句，它根据数值表达式是负数、零还是正数，跳转到三个带标签的目标之一：

```
IF (A-B) 5,6,7
```

但 McCarthy 发现他需要的是一个条件表达式，类似于现在 ML 和 Java 中使用的：一种短路表达式 `if a then b else c`，其值是 b 或 c 的值。正如你在第 5 章中看到的，条件表达式的一个重要应用是控制递归——这是 McCarthy 发现自己确实想要在语言中拥有的另一个功能。（一个用于符号微分的程序，如果可以用递归编写，会整洁得多，因为



表达式的导数可以用其子表达式的导数来定义。）这就是麦卡锡需要条件表达式具有短路特性的部分原因；他希望能够实际编写 `if done then base-case else recursive-case`，而不会最终对两种情况都求值。

麦卡锡还希望拥有高阶函数。特别是，他发现像 ML 的 map 函数这样的函数——将另一个函数应用于列表的每个元素并将结果收集到新列表中——会非常有用。这导致了对匿名函数的需求（例如由 ML 中的 `fn` 表达式创建的函数）。麦卡锡愿望清单上的最后一件事是垃圾回收。虽然 IPL 具有列表处理原语，但列表元素必须由程序显式释放。麦卡锡不希望他的系统中充斥着大量针对列表元素的显式释放操作。

麦卡锡的愿望清单对 IBM 来说太庞大了。他们不想对 Fortran 系统进行将所有这些内容添加到 FLPL 所必需的根本性更改。1958 年底，他启动了 MIT 人工智能项目，并开始开发一种新语言：Lisp。

Lisp 最引人注目的特点是其不寻常的语法。Lisp 程序不仅操作列表，它们 _就是_ 列表。ML 表达式 `a+b*c` 在 Lisp 中这样写：

```
(+ a (* b c))
```

正如你所见，这是 `a+b*c` 的抽象语法树的一种表示。Lisp 程序是以列表形式直接表示 AST 的。奇怪的是，这种语法并非有意为之。麦卡锡的团队通过一种实验过程开发了该语言，该过程涉及将示例程序手动翻译成汇编语言。在纸上，他们实验的程序是用类似 Fortran 的表示法编写的。起初他们计划从这种语言编译。但 1960 年，麦卡锡发表了一篇论文，主张递归函数作为计算工具的简单性和强大功能。论文中包含了一个名为 `eval` 的函数示例，这是一个用 Lisp 编写的 Lisp 解释器。为了保持该解释器的简单性，他想避免所有解析机制，因此他编写了一个解释器，将要解释的程序的 AST 作为输入——就像在第 23 章中一样。麦卡锡的一名研究生观察到，将论文中麦卡锡的 `eval` 手动翻译成汇编语言将产生一个可工作的 Lisp 解释器，前提是 Lisp 程序以列表形式作为 AST 输入，而不是使用类似 Fortran 的语法。现代 Lisp 语法诞生了。

该团队从未放弃从类似 Fortran 的语法编译 Lisp 的想法，但他们也从未付诸实践。后来，人们经常为 Lisp 设计一些类似 Fortran 或 Algol 的语法，并编写解析器将其转换为列表表示，但没有一种流行起来。大多数 Lisp 程序员更喜欢使用列表表示法。让程序和数据使用相同的语法有其优势，正如你在 Prolog 中看到的那样。编写一个转换另一个 Lisp 程序的 Lisp 程序很容易，使用 `eval` 执行转换后的代码也很容易。Lisp 系统中的现代宏设施也使添加程序员想要使用的任何语法变得容易。Lisp 程序员经常将编程问题视为一种语言设计问题。他们通过向语言添加语法和函数定义来工作，直到拥有一种语言，在这种语言中，他们原始编程问题的解决方案变得微不足道。这可能使 Lisp 程序难以阅读，因为它们通常看起来像是用自定义语言编写的；但这当然使它们编写起来很有趣。

Lisp 在许多不同的系统上实现。它迅速成为，并且仍然是 AI 项目中最流行的语言。Lisp 语言系统通常易于修改，往往在很大程度上使用 Lisp 本身编写。不同的 AI 团队发展出自己的 Lisp 方言和工具也是很自然的。到 1960 年代末，已有许多不同的方言。在整个 1970 年代，还出现了另一种 Lisp 现象：商业 Lisp 机器的开发。这些机器由 Lisp Machine, Inc.、Symbolics、德州仪器等公司生产，为 Lisp 提供了改进的支持，具有大地址空间，并为 Lisp 的动态类型检查和垃圾回收提供硬件支持。每台商业机器都有自己的方言。在 1980 年代末，使用中的方言数量开始适度减少。一个原因是 Lisp 机器公司的倒闭，一旦改进的通用工作站和改进的 Lisp 编译器能够提供具有竞争力的 Lisp 性能。另一个原因是商业和政府对 AI 研究资金的减少。此外，Lisp 标准也在发展。有一种名为 Common Lisp 的 Lisp 方言标准，它是一种拥有非常大 API 的大型语言。还有一种针对 Scheme 的标准，Scheme 是一种小得多且更简单的 Lisp 方言。

Lisp 是目前仍在广泛使用的第二古老的通用编程语言。它的一些想法，如条件表达式和对递归的支持，被 Algol 采纳，从而进入了许多其他命令式语言。其他想法，如面向函数的 Lisp 编程风格，影响了像 ML 这样的现代函数式语言。

### Algol 的故事

Algol 本意是要成为 *那门* 语言：用于表达科学算法的唯一通用、国际、与机器无关的语言。

Algol 的开发始于欧洲。此前已有多种高级编程语言设计，在美国并不广为人知：1946 年德国的 Zuse 的 Plankalkül，1951 年瑞士的 Heinz Rutishauser 的设计，1954 年瑞士的 Corrado Böhm 的设计，以及其他几种。虽然这些语言未被实现，但数量足够，且彼此之间有足够的相似之处，从而引发了自然而然的反应：觉得最好聚在一起设计一种通用的算法语言。1955 年，为此目的组织了一个欧洲工作组。在美国，与 Fortran 同时期，出现了大量特定于制造商的编程语言实现。同样，自然而然的反应是试图统一这些语言并停止其泛滥。1957 年，为此目的组织了一个美国工作组。1958 年，两个工作组会面并合作设计。

这就是 Algol 的开端。最终，出现了三个主要设计：Algol 58（最初称为 IAL，国际算法语言）、Algol 60 和 Algol 68。每个版本都由一个国际委员会开发——后期版本由规模越来越大的国际委员会开发。要从 Algol 委员会达成其设计的漫长且常常充满争议的政治过程中编织出一个有趣的叙述是困难的，所以让我们跳过设计过程，仅考察结果。

结果令人印象深刻。1958 年后发明的几乎所有语言都使用了 Algol 语言率先提出的思想。例如，Algol 58 引入了复合语句的概念，由关键字 `begin` 和 `end` 括起来。Algol 60 引入了具有块作用域的局部变量的概念。它还引入了大小在运行时才知道的数组的概念，使其成为最早无法完全静态内存分配的语言之一。Algol 68 引入了大小可以在运行时更改且没有静态边界的数组的概念。Algol 语言使用自由格式的词法结构，不同于大多数其他早期语言的面向卡片的固定格式词法结构。它们支持递归。它们具有静态类型，随着 Algol 的发展，静态类型变得更加严格。

早期 Fortran 方言中的控制流是使用数值语句标签指定的；例如，程序可以使用语句 `GO TO 27` 执行跳转到编号为 27 的语句的无条件分支。同样，`IF` 和 `DO`



语句会有条件或无条件地跳转到由标签指定的目标。其他早期语言，如 Cobol 和 Basic，也使用面向标签的控制。Algol 语言拥有 GO TO 结构，但使用得少得多，因为这些语言包含现代风格的短语级控制结构，如 Java 中的 if 和 while 结构，以及其他许多结构：switch、for、until 等等。事实上，从 20 世纪 60 年代初开始，一些人开始观察到，使用短语级控制表达的算法通常比使用 go to 结构表达的相同算法更容易编写、阅读和维护。关于标签导向控制的适当位置的争论开始升温，这场争论在 1968 年艾兹赫尔·迪杰斯特拉发表其著名信件“Go to statement considered harmful”时爆发。在信中，迪杰斯特拉表示他的观点：go to 语句应从所有高级语言中完全消除。关于此问题有很多争论，许多程序员最初发现没有 go to 并以短语级控制的方式思考很困难。这场争论早已平息。以下是历史对此问题的评判：go to 已悄然从许多现代语言中消失，包括 Java，并在其他语言（如 C++）中悄然存续；但所有现代语言在短语级控制结构中都包含足够的灵活性，以至于即使被允许，也很少使用。程序员不再抱怨必须以短语级控制而非标签导向控制的方式思考所带来的不便；这似乎很自然。编程实践和编程语言设计的这场革命是人们过去所说的结构化编程的一部分。这个短语现在很少被听到，因为革命已经相当彻底，非结构化编程不再被实践。结构化编程革命是由 Algol 设计触发的，或者至少是被 Algol 设计显著推动的。

Algol 设计反映了避免特例的强烈且日益增长的愿望。选择自由格式词法结构是这一愿望的一种表达。它消除了关于列号的一堆特例。这一愿望的另一种表达是，这些语言避免任意限制，例如早期 Fortran 对名称字符数（六个）或数组维数（三个）的限制。更深层次地，Algol 60 和 Algol 68 试图避免其他语言（过去和现在）常常充斥的特殊禁止组合。例如，假设一种语言操作的事物类型包括整数、数组和过程，而操作类型包括作为参数传递、存储在变量中、存储在数组中以及从过程返回。可能的组合可以描绘成一个网格：

- 作为参数传递
- 存储在变量中
- 存储在数组中
- 从过程返回

网格中每个组合、每个位置，如果 *不* 被语言允许，就构成程序员必须记住的一个特例。为了避免特例，语言设计应允许每种组合。这是一种称为 *正交性* 的设计原则，即语言中原始概念的每个有意义组合都应合法。正交性只是避免特例的另一种方式。Algol 语言比任何同时代语言都更彻底地避免了特例。到 Algol 68 时，上述网格中的每个位置都是合法的，而这仅仅是其正交性的一个小样本。

Algol 语言还开创了语言定义和实现的许多技术，以及今天用于描述语言的大量术语。BNF 语法首次用于 Algol 60 的定义。操作语义是 Algol 60 定义的一部分。*块*、*标识符*、*声明*、*强制转换*和*激活记录*等术语首次在对 Algol 语言的描述中以现代意义上使用。

尽管具有所有这些优秀特性，Algol 在已实现的编程语言系统中从未占据主导地位。IBM 开始实现 Algol 58，但最终决定专注于 Fortran。实现了几种 Algol 58 的扩展语言。（Jovial 就是其中之一，多年来一直是美国空军的官方科学编程语言。）Algol 60 的实现在美国偶尔使用，在欧洲使用更广泛。但即使在欧洲，Algol 60 也没有成为科学编程的主导语言，也没有将 Fortran 赶出其利基市场。Algol 68 只有少数几个完整的实现，从未被广泛使用。Algol 语言最重要的直接用途不是人与机器的通信，而是人与人之间的通信：Algol 60 是学术算法发表的标准语言长达 20 年。

如果 Algol 语言比同时代语言先进得多，为什么它们没有被更广泛使用？有很多可能的原因。一方面，Algol 语言缺乏程序员想要的一些机器特定功能，例如 I/O 支持。另一个原因是，Algol 语言包含一些笨拙的发明，例如按名传递参数。另一个可能的原因是，Algol 设计走得太远，超前太多。这些想法对程序员来说是新奇而陌生的，对语言系统的实现者来说也是一个相当大的挑战。还有一个原因是，与 Fortran 不同，Algol 语言背后没有一家大公司的支持。

无论原因如何，Algol 从未成功成为科学计算的*那门*语言。事实证明，这个目标是无法实现的。也许有一天语言演变会放缓并趋于收敛，但目前没有迹象表明会这样。创造通用语言的梦想似乎在定期抓住人们，尤其是组织。例如，PL/I 和 Ada 的发展有一些相似之处。然而，目前看来，不可能创造一种单一语言，供大多数人用于其大多数应用。即使在科学计算等单一应用领域内，通用语言的时代也尚未到来。它可能永远不会到来。

Algol 设计的真正成功在于其对后来编程语言以及整个编程语言设计和实现领域的影响。几乎所有现代语言和语言系统都使用了在 Algol 中开创的想法。许多语言，包括 Pascal、Modula 语言和 Ada，都是 Algol 的直接后代。

### Smalltalk 的故事

Algol 60 的重要后代包括 Simula 语言，即 Simula I 和 Simula 67。这些语言由 Kristen Nygaard 和 Ole-Johan Dahl 在挪威计算中心开发，始于 1961 年。Simula 语言是所有现代面向对象编程语言的祖先。

Simula I 是一种用于描述模拟的语言：飞机在机场起飞和降落，顾客在银行到达并接受服务，或任何其他可以建模为一组被动组件（*customers*）通过一组主动组件（*stations*）的一系列离散事件移动的动态过程。Simula I 是作为 Algol 60 编译器和运行时系统的修改版实现的。特别是，它需要修改 Algol 60 的内存管理例程以支持堆存储。

Simula I 展示了面向对象的雏形。每种顾客都有一个类似于类定义的定义。每个顾客都有自己的变量，类似于实例变量，并且在运行时可以实例化任意数量的顾客。每个站都有一个*队列部分*和一个*服务部分*，服务部分有点像方法的集合。但是每个站都是静态声明的，而不是在运行时实例化。顾客没有方法。没有继承或多态。





后来，Nygaard 和 Dahl 开始觉得 Simula 的一个修改版本可以作为一种通用语言，而不仅仅用于编程模拟。他们的新方言 Simula 67 消除了 Simula I 中的一些模拟特定术语。相反，他们引入了 class 和 object 这两个术语以及一种有组织的继承方案。（模拟仍然是该语言的主要应用，但大部分模拟特定的内容都被移到了类库中。）从现代面向对象语言的角度来看，Simula 67 缺少的一件事是方法的概念。在 Simula 67 中，一个类看起来很像一个单一的 ALGOL 60 过程，而一个类的实例是该过程的激活。使用 detach 语句，这些过程可以将控制权返回给调用者而不释放激活记录，使调用者持有对该对象的引用。后来，使用 resume 语句，控制权可以返回到该激活。

Simula I 和 Simula 67 从未拥有庞大的用户社区，但这两种方言的实现都传到了许多站点。其中一个站点是犹他大学。

犹他大学是一个强大的计算机图形学研究项目的所在地。那里开发了一个名为 Sketchpad 的交互式绘图系统。虽然 Sketchpad 不是用面向对象语言编写的，但它阐释了一些关于图形的面向对象思想。例如，存在可以有实例的主图纸。该系所的所有新研究生都必须了解 Sketchpad 项目。1966 年，一个名叫 Alan Kay 的年轻人来到该系，在了解 Sketchpad 项目后，他得到了第一个编程任务：弄清楚系所收到的一些神秘新软件。他写道，

> 文档无法理解。据说，这是 Case-Western Reserve 1107 ALGOL——但它被篡改过，制造了一种名为 Simula 的语言；文档读起来像是挪威语音译成英文，而事实确实如此。文中出现了 activity 和 process 等词，它们的用法似乎与正常的英语用法不一致。
>
> 最后，另一位研究生和我把程序清单在走廊里展开 80 英尺，爬过它，互相大喊发现。最奇怪的部分是存储分配器，它不遵循 ALGOL 通常的栈纪律。几天后，这提供了线索。Simula 分配的结构非常类似于 Sketchpad 的实例。存在表现得像主图纸的描述，它们可以创建实例，每个实例都是一个独立实体。Sketchpad 称之为主图纸和实例的东西，Simula 称之为 activities 和 processes。此外，Simula 是一种用于控制类似 Sketchpad 对象的过程语言....
>
> 这是个重大打击，从那以后我再也没有一样过。

Kay 对儿童计算感兴趣。他将计算机视为一种通过实践学习的媒介，并对 Seymour Papert 使用 Logo 系统的工作感到着迷——这是一种语言和图形环境，孩子们可以在其中学习和进行编程。1968 年，Kay 开始设计他称之为 Dynabook 的计算机系统，一种面向儿童的图形笔记本电脑。现在这样一件事更容易想象，但在 1968 年，几乎所有计算机都是巨大的、昂贵的工程工具，仅供成年人使用。Kay 于 1969 年完成的博士工作涉及一种面向非计算机专业人士的图形计算机中的面向对象语言。这个 FLEX 系统是一款开创性的个人计算机——如果一台仍重过一个人的计算机可以被称为 *personal* 的话！

Kay 将他的 Dynabook 设想带到了施乐公司，在那里他成为 1970 年施乐帕洛阿尔托研究中心的创始人之一。20 世纪 70 年代的施乐 PARC 是一个非常高产的研究中心，许多现代个人计算机的理念在那里被发明或显著推进，包括位图显示器、现代图形用户界面、鼠标、以太网、激光打印机和客户端-服务器架构。在施乐 PARC，Kay 领导一个开发 Smalltalk 语言的小组。他们在 1971 年开发的一个早期版本与 Logo 非常相似；Kay 计划将其发展成一种面向他的 Dynabook 的可视、图标化语言。然而，实际情况是，该语言朝着非常不同的方向发展。

Smalltalk 是一种面向对象的语言。事实上，正是 Kay 创造了 *object oriented* 这个术语。Smalltalk 比其近期且更流行的后代语言要面向对象得多。在 Smalltalk 中，*everything* 是一个对象：变量、常量、激活记录、类，一切皆是。没有静态类型。所有计算都是由对象发送和接收消息来执行的。表达式 `1 + 2 * 3` 的求值方式是将常量 `1` 视为一个对象，并向其发送带参数 `2` 的消息 `+`；结果是一个对象，再向其发送带参数 `3` 的消息 `*`。Smalltalk 有一个非常小巧优雅，但绝非显而易见的核心设计。Kay 的 1972 年设计（他称之为第一个真正的 Smalltalk）由 Dan Ingalls 在短短几天内实现。

Smalltalk 和 Lisp 是非常不同的语言，但它们共享一种设计哲学。在这两种情况下，语言设计师都试图从一小组基本元素出发，找到他们能找到的最优雅的语言。就 Lisp 而言，基本元素包括列表、递归和 `eval`。有了这些，Lisp 的其余部分就自然而然地推导出来了。在 ACM 第一届编程语言历史会议上的演示中，McCarthy 说，

> 因为 Lisp 构成了一个相当整洁的整体，人们可能会认为它是那样计划好的，但实际上并非如此。它有点像是生长出来的，然后，可以说，在编程语言空间中卡入了某种局部最大值，或者也许是局部最小值。

Smalltalk 的设计似乎也卡入了一个局部最大值。就 Smalltalk 而言，基本元素包括对象和消息传递。Smalltalk 是一种语言，可以说是语言中的语言，它源于对这些基本元素的坚定承诺。像 Lisp 一样，Smalltalk 语言系统通常相当容易修改；像 Lisp 一样，它是一种适合快速原型设计和探索性编程的好语言；像 Lisp 一样，它支持一种编程风格，这种风格通常感觉就像是在设计一种自定义语言，以使解决你原来的问题更容易。

Smalltalk 的开发在整个 20 世纪 70 年代都在施乐 PARC 继续进行，但在此期间它一直是一个内部系统。该语言的一个平台无关版本 Smalltalk-80 在 1983 年正式发布后广泛传播。它的思想启发了一代更新的面向对象语言和面向对象设计技术。尽管不如其更近期（且面向对象程度较低）的后代语言那么流行，Smalltalk 仍然被广泛使用。

### 24.4 本书的语言

本章关于编程语言历史的内容以本书的三种主要语言作为结尾：Prolog、ML 和 Java。

### Prolog 的故事

如你所料，Prolog 源自自动定理证明的工作。1965 年，Alan Robinson 发表了一篇论文，介绍了基于归纳的定理证明思想。正如你所记得的，归纳是 Prolog 的基础；它是第 20 章给出的变体的同一基本推理步骤。但 Prolog 并非在 Robinson 论文发表后立即出现，也并非轻易地从 Robinson 的结果中推导出来。基于归纳的自动推理可能算法有一个整个家族，其能力和效率差异很大。Robinson 的论文之后，世界各地开展了大量关于基于归纳的定理证明的工作。几位研究人员看到了自动推理与通用计算之间的联系，并观察到定理证明器的行为可能与编程语言解释器的行为相平行。但大部分研究都集中在让定理证明器证明令人印象深刻的困难问题上——而不是让它们执行 Fortran 和 Lisp 已经能够完成的简单计算任务。

1971 年，由艾克斯-马赛伊大学的 Alain Colmerauer 领导的一个小组正在从事一个人工智能项目：一个用于回答关于自然语言文本问题的系统。他们正在构建的系统需要自动推理；例如，如果文本说 Jerry 是一只老鼠，老鼠吃奶酪，那么系统需要能够回答问题：Jerry 吃奶酪吗？对于系统的自动推理部分，该小组使用了一种基于归纳的技术。他们邀请了爱丁堡大学的 Robert Kowalski 来访，他解释了他基于归纳的定理证明器。Kowalski 将他的技术称为 SL-resolution。Philippe Roussel 在 1972 年为第一个 Prolog 系统实现了 SL-resolution 的一个简化版本。

Prolog 这个名字是 Roussel 的妻子建议的，源自 programmation en logique。Colmerauer 和 Roussel 发现该系统可以用于他们的整个应用程序，而不仅仅是推理部分。它是一种通用编程语言。Prolog 的第一个设计在子句末尾使用了多种不同的标点符号——..., ., ?, 和 ;——每种对回溯都有不同的影响。这些在 1973 版本的语言中被删除了，并用现代 cut 操作取而代之。occurs check 也被删除了，1973 版本看起来非常像现代 Prolog。

早期的 Prolog 实现是解释系统，速度极慢且内存占用高。1977 年，爱丁堡的 David Warren 开发了第一个 Prolog 编译器。1983 年，他为 Prolog 开发了一种重要的编译技术：Warren Abstract Machine，这是 Prolog 编译的中间代码目标，至今仍以多种形式被许多 Prolog 编译器（包括 SWI-Prolog）使用。编译实现的可用性，以及各种用 Prolog 实现的专家系统的商业成功，帮助 Prolog 在 20 世纪 80 年代找到了更广泛的受众。它仍然是人工智能的重要语言



开发。ISO 标准于 1995 年为 Prolog 发布，并于 2000 年通过添加模块进行了扩展。

与 Lisp 和 Smalltalk 类似，Prolog 是一种从一小组基本元素自然推导出的语言——在 Prolog 的情况下，是基于解析的推理。Colmerauer 和 Roussel 写道，

> Prolog 如此简单，以至于人们总觉得迟早会有人发现它。

当然，在 Prolog 诞生之前，定理证明与编程之间的联系就已被几位研究者想到。可以说，这联系在空气中，似乎本身就暗示着给有准备的头脑。但 Prolog 的成功归功于一个关于如何使该联系变得实用的重要洞见。任何尝试过基于解析的定理证明的人都知道，想出一个正确但无用的变体是多么容易：一个定理证明器四处游荡，证明了指数级多个正确的事情，但没有一个切中要害。困难的在于找到一种定理证明算法，它既足够通用，可以作为编程语言的基础，又能高效地实现，以便在实践中有用。在自那时起尝试这种平衡的所有逻辑语言中，Prolog 仍然是最成功的。

### ML 的故事

与 Prolog 类似，ML 最初也是涉及自动定理证明项目的一部分。它用于开发 LCF 系统，这是一种用于机器辅助构建形式逻辑证明的工具。1974 年的初始设计和实现是由爱丁堡大学的 Robin Milner 领导的一个小组完成的。原始版本具有 ML 的强类型、参数多态和类型推导等标志性特征。该语言在几年内与 LCF 系统的研究紧密相关，但大约在 1980 年，Luca Cardelli 为 VAX 计算机实现了一个版本。这是第一个编译的 ML 语言系统。关于这个实现，《Standard ML 的定义》中说，

> 通过提供一个相当高效的实现，这项工作使得该语言可以教授给学生；这反过来又促使人们认为它可能成为一种有用的通用语言。

1983 年，Milner 撰写了 ML 标准的第一个草稿。许多贡献者发布、实现并讨论了多个版本的 ML 标准，该语言增加了几个新特性。模式匹配被添加，源自函数式语言 Hope。此外，还有命名记录、模块、改进的异常处理机制以及使用流进行 I/O 等新特性（这些超出了本书的范围）。

Milner 为 ML 制定的设计目标的主要部分是为该语言构建完整的形式语义，而不是作为实现的事后补充，而是与设计并行开发。由此产生的 ML 形式语义是一种自然语义，类似于上一章介绍的语义，但要深刻和复杂得多。这种对坚实语义基础的坚持是 LCF 项目最初要求的自然产物；要相信 LCF 产生的形式逻辑证明，就必须首先相信实现 LCF 的语言是正确的。

标准 ML 的当前定义于 1997 年发布。该语言还有几个其他重要方言，包括 Lazy ML、Caml 和 Objective Caml。Lazy ML 对函数参数使用惰性求值，类似于 Haskell 语言。Caml 是在添加模块之前从标准 ML 分叉出的方言。Objective Caml（有时写作并发音为 "OCaml"）添加了模块和结构以支持面向对象编程，使其成为一种多范式语言。OCaml 的一个流行近期方言是 F# 语言，它在 Microsoft .NET 框架中获得商业支持。

### Java 的故事

Java 是一种相对较新的语言，拥有如圣经般悠久的谱系：Algol 60 衍生出 CPL，CPL 衍生出 BCPL，BCPL 衍生出 B，B 衍生出 C，C 衍生出 C++，C++ 衍生出 Java。

您已经了解过 Algol 60。它原本旨在成为一种通用语言，但仅限于科学编程领域。人们认识到，该语言不适合其他应用领域，例如进程控制（使用 Apt）和商业数据处理（使用 Cobol）。语言 CPL 受到 Algol 的影响，但要大得多，因为它包含了商业数据处理的功能。CPL 是剑桥大学和伦敦大学的联合项目。其主要设计者之一是 Christopher Strachey，他（与 Dana Scott 一起）还发展了指称语义学的思想。关于 CPL，Strachey 评论道，

从大约 1962 年到 1966 年，[1] 在剑桥和伦敦与几位合作者一起，致力于设计一种后来被称为 CPL 的通用编程语言（这个缩写在其存在期间代表了如此多的不同名称，以至于它最终有了自己的生命）。在这项设计工作过程中，相当多的概念变得清晰，包括许多与存储有关的概念，例如 L- 模式和 R- 模式求值之间的区别.... CPL 从未得到令人满意的实现，且宣传不足；关于它的最完整文档仅私下流传（尽管范围相当广）。7

Strachey 的一名学生 Martin Richards 设计了一个名为 BCPL（Basic CPL）的 CPL 简化版。这里说“简化”或许有点轻描淡写；该语言只有一种数据类型，即机器字，不同的运算符以不同方式处理它，既没有静态类型检查也没有动态类型检查。BCPL 引入了将数组视为内存地址的概念，因此对数组 A 的第 i 个元素的引用（写作 A!i）等同于引用地址 A+i 处的内存字的内容。（C 和 C++ 仍然以类似的方式处理数组。Java 是该谱系中唯一消除这种解释的语言。）Richards 在 1967 年访问 MIT 期间实现了 BCPL。该语言在 1970 年代用于多个系统编程项目，包括施乐帕罗奥尔托研究中心（Xerox PARC）的一些工作。它还被移植到贝尔电话实验室系统研究小组正在使用的计算机上。在那里，由 Ken Thompson 领导的一个小组开始用汇编语言编写第一个 Unix 操作系统。

Thompson 想要使用高级语言进行 Unix 系统编程，并喜欢 BCPL 的外观。Unix 项目最初资源非常有限，Thompson 需要语言系统能在非常小的计算机上运行。他进一步简化了 BCPL。这种新语言最早使用于 1969 年左右，被称为 B。B 包含复合赋值运算符（例如 Java 中的 a += b），这些运算符源自 Algol 68。B 是 Java 谱系中最简单的语言。

从 1971 年开始，贝尔实验室的 Dennis Ritchie 开始扩展 B 语言。一旦 Unix 小组拥有更多资源（特别是一台可供使用的 PDP-11 计算机），B 语言的一些弱点开始显现。其单一数据类型不足以处理 PDP-11 支持的字符和浮点数，Ritchie 添加了类型系统。这种新语言最初称为 NB（New B），但后来被重命名为 C。到 1973 年，它已具备现代 C 的大部分特征——类型系统、宏预处理器、标准 I/O 库——并且 Unix 内核被重新用 C 编写。在整个 1980 年代，Unix 和 C 语言一起传播，当然它们至今仍然非常流行。

通往 Java 链条中的下一环是由 Bjarne Stroustrup 设计的 C++ 语言。Stroustrup 在 1979 年剑桥读研究生时有两次关键经历。他的工作需要编写分布式软件的模拟程序。起初他使用——关键经历第一——Simula。但尽管他钦佩这种语言，他正在使用的语言系统不足以支持他需要的规模的模拟，因此他不得不用——关键经历第二——BCPL 重写整个程序。他认为这种语言对于这项工作来说很糟糕，但至少 BCPL 语言系统足够小且足够快，可以处理他的项目。Stroustrup 将这些经历带到了贝尔实验室工作。1979 年，他开发了一个 C 预处理器，向 C 添加了 Simula 风格的类。预处理器接受的语言简单称为“带类的 C”。它向 C 添加了类、继承和访问控制。它没有动态分发。1984 年，Stroustrup 为这种不断发展的语言使用了 C++ 这个名称。他的 1984 版本添加了可选的动态分发（所谓的虚函数）、可重载的运算符和可重载的函数名。后续版本添加了多重继承、参数多态（使用模板）和异常处理（使用 try/catch 构造）。C++ 的用户社区以前所未有的速度增长。该语言在几乎没有贝尔实验室营销努力且没有政府机构或其他组织赞助的情况下，自发地获得了巨大的流行度。C++ 至今仍是最广泛使用的语言之一。

这终于把我们带到了 Java。1990 年，Sun Microsystems 给公司内部一个小团队提供了随心所欲的机会。Sun 的主要业务优势在于作为高端工作站制造商。它不参与低端桌面市场竞争。但 Sun 团队对更低端的市场有一个愿景。他们描绘了一个未来，其中计算机作为消费技术中无处不在但大多不可见的组件——在汽车、家电、电视、自动化家庭中——彼此联网。他们想要为这个计算机未来的愿景构建一些东西。

该项目的原始成员之一是 James Gosling。该项目开始专注于消费电子产品的嵌入式计算机，Gosling 觉得 C++ 不适合这项工作。他一直在开发一种更小、更强类型且更平台独立的语言。他的第一个版本于 1991 年完成，名为 Oak，以他办公室窗外的树命名。联网消费电子产品的想法当时并未流行，该语言搁置了几年。然而，在 1994 年，Oak 终于找到了它一直在等待的应用：网页编程。Internet 是不同平台的网络，很像消费设备的网络



Sun团队一直在为此做计划，而Web浏览器日益增长的普及率正将其带入许多家庭。1995年，Oak语言被重命名为Java，团队将其重新定位到Web。随着其虚拟机被集成到Web浏览器中，Java可以用于向网页添加与平台无关的活动内容。Java于1995年向公众发布，并迅速攀升至当前的受欢迎程度。该语言可能最终会实现设计者的原始愿景——它正在被实现在消费电子产品中，例如手机和智能信用卡——但目前，它的大部分受欢迎程度归功于其对Web编程的适用性。

这是通过从Algol 60开始的一系列语言线性讲述的Java故事。然而，Java的设计也受到其他语言的影响。Java具有垃圾回收功能，该功能是在Lisp中引入的，并且在Java的语言谱系中任何其他语言中都不存在。Java的并发模型来自一种名为Mesa的语言。Java包也是该谱系中的新事物，并受到Modula语言的启发。尽管Java以独特的方式取得了成功，但Java中没有任何东西是真正新的。正如《Java语言规范》所说，

> Java与C和C++相关，但组织方式相当不同，省略了C和C++的许多方面，并包含了一些来自其他语言的想法。Java旨在成为一种生产语言，而不是研究语言，因此，正如C. A. R. Hoare在他关于语言设计的经典论文中所建议的那样，Java的设计避免了包含新的和未经测试的功能。

### 24.5 结论

当然，还有更多故事可以讲述。但这不是一部百科全书；本章的目标是讲述足够的历史来引起读者的兴趣，但又不会过多到让读者失去兴趣！下面的进一步阅读部分为感兴趣的读者提供了一些文献指引。

图灵奖由ACM每年颁发，是计算机科学界最负盛名的奖项。自1966年首次颁发以来，许多获奖者（至少部分）是编程语言先驱。这些人包括Alan Perlis、John McCarthy、Edsger Dijkstra、Donald Knuth、Dana Scott、John Backus、Robert Floyd、Kenneth Iverson、C. A. R. Hoare、Dennis Ritchie、Niklaus Wirth、John Cocke、Robin Milner、Kristen Nygaard、Ole-Johan Dahl、Alan Kay、Peter Naur、Frances Allen和Barbara Liskov。其中许多名字已经在本章中出现过。

编程语言历史中一个引人注目的方面是，这些非常聪明的人不得不为如今看似简单的事情付出艰苦努力。以带块作用域的局部变量的概念为例，大多数初学者都不难理解这个概念：举一两个例子，或许再加上简短的解释，他们就能掌握。或者以使用短语级控制结构而非`go to`语句的概念为例，大多数初学者立即承认这几乎总是个好主意。但这些想法仅源于伟大思想家的集中努力，在某些情况下还经过了长期的辩论。在变得对每个人都显而易见之前，它们曾是未知且未被猜测的。

在任何科学分支中，人们总是倾向于推测历史已经结束。也许所有将被发现和发明的事物都已被发现和发明；也许不再需要编写新的历史书籍。例如，物理学的历史充满了这样的推测。人们常常宣称物理学已经完结，结果却有新的观察再次将其打破。编程语言的历史接下来会怎样？有可能所有伟大的发现都已经做出——研究和开发现在将汇聚于一种或几种相对稳定的语言。然而，我们很可能会有幸看到编程语言中的新想法，如今这些想法尚未为人所知和猜测，但将来会变得对每个人都显而易见。无论发生什么，编程语言的未来发展都将令人着迷。享受吧！

## 进一步阅读

巴比伦算法的引文来自Donald Knuth的翻译。这些引文以及其他引文收录在他关于巴比伦程序员的优秀论文中：

- Knuth, Donald E. “Ancient Babylonian algorithms.” Communications of the ACM 15, no. 7 (July 1972): 671–677.
- —“Errata.” Communications of the ACM 19, no. 2 (February 1976): 108.

关于查尔斯·巴贝奇和差分机的历史，请参见

- Swade, Doron. The Difference Engine: Charles Babbage and the Quest to Build the First Computer. New York: Viking Press, 2001.

奥古斯塔·艾达（Ada Lovelace女士）的历史被不同的历史学家以非常不同的方式对待。她的一生既奇怪又短暂而悲剧。她的数学知识程度以及她对巴贝奇项目的技术贡献一直存在激烈争论。这本书是对她生平和时代的近期论述：

- Woolley, Benjamin. The Bride of Science: Romance, Reason, and Byron's Daughter. New York: McGraw-Hill, 2000.

Konrad Zuse的自传很有趣，也非常易读：

- Zuse, Konrad. The Computer—My Life. New York: Springer-Verlag, 1993.

Konrad Zuse的儿子Horst Zuse维护着一个主页，上面有许多关于Konrad Zuse的额外信息链接。

三届ACM SIGPLAN编程语言历史会议的论文集是Fortran、Lisp、Algol、Simula、Smalltalk、Prolog、C、C++以及许多其他主要编程语言历史的高度详细资源：

- Wexelblat, Richard, ed. History of Programming Languages. Burlington, MA: Academic Press, 1981.
- Bergin, Thomas, and Richard Gibson, eds. History of Programming Languages. New York: ACM Press Books, 1996.
- Halpern, Brent, and Jean Sammet, eds. History of Programming Languages. ACM Press, 2007.

Hopper、Backus、McCarthy、Kay以及Colmerauer和Roussel的引文取自这些来源。

这篇文章对结构化编程革命进行了迷人的探讨：

- Knuth, Donald E. “Structured programming with go to statements.” Computing Surveys 6, no. 4 (December 1974).

它对go to争论进行了有趣的回顾。它也是Knuth于1974年对编程语言未来思考的快照，同样很有趣。

Christopher Strachey的引文取自以下来源：

- Stoy, Joseph E. Denotational Semantics: The Scott-Strachey Approach to Programming Language Theory, Cambridge, MA: The MIT Press, 1977.

这本书是关于表示语义的技术论述，但它包含Dana Scott撰写前言中关于Strachey的有趣传记素描。

关于Java历史的若干文章可在http://java.sun.com网站上在线查阅。

ML的历史在参考著作的附录F中有概述：

- Milner, Robin, Mads Tofte, Robert Harper, and David MacQueen. The Definition of Standard ML (Revised). Cambridge, MA: MIT Press, 1997.

这本书是Standard ML的完整技术定义，包括完整的自然语义。

最后，这本书包含了Backus、McCarthy、Kay、Dijkstra以及其他计算机科学先驱的有趣非技术性传记素描：

- Shasha, Dennis, and Cathy Lazere. Out of Their Minds. New York: Springer-Verlag, 1995.

## 让我们下去，搅乱他们的言语

一切始于孤立。毕竟，
如果我能了解你的心灵并感受你的痛苦，
并经历你大脑的运作——
这是通过归纳发生的。当你跌倒时
你说出那个词。我听到并回忆起
跌倒是什么感觉。其含义似乎相当明确。
你歌唱，我翱翔；我口渴，你祈求雨水。
但那祈祷从神庙的墙壁回响
并，从口到口地咕哝着，发展出精细的
区别，许多含义，高低不一，
有些真实，有些虚假，各不相同，每一个都合适。
我说：我希望你能让你的上帝指派
他的语言其语义。你回答：
而我，你，你的，祂的，它的。





## 索引

### 符号

- && (Java 运算符), 212
- * (Java 运算符), 210
- * (ML 运算符), 68
- * (ML 类型构造函数), 74
- * (Prolog 运算符), 396
- *= (Java 运算符), 214
- @ (ML 运算符), 76
- { } (Prolog 原子), 397
- () (ML 单元值), 201
- ^ (ML 运算符), 68
- :: (ML 运算符), 76
- := (Java 运算符), 213
- = (ML 运算符), 69
- = (Prolog 运算符), 395
- \= (Prolog 运算符), 473
- == (Prolog 运算符), 473
- == (Java 运算符), 211
- <= (Prolog 运算符), 473
- ! (Java 运算符), 212
- != (Java 运算符), 211
- > (Java 运算符), 211
- > (ML 运算符), 69
- > (Prolog 运算符), 473
- >= (Java 运算符), 211
- >= (ML 运算符), 69
- >>= (Prolog 运算符), 473
- < (Java 运算符), 211
- < (ML 运算符), 69
- < (Prolog 运算符), 473
- <= (Java 运算符), 211
- <= (ML 运算符), 69
- <> (ML 运算符), 69
- - (Java 运算符), 210
- - (ML 运算符), 68
- - (Prolog 运算符), 396
- -= (Java 运算符), 214
- -> (ML 类型构造函数), 78
- --> (Java 运算符), 214
- ## (ML 运算符), 75
- # (Java 运算符), 210
- %= (Java 运算符), 214
- . (Prolog 谓词), 397
- | (Prolog 列表表示法), 398
- || (Java 运算符), 212
- + (Java 运算符), 210
- + (ML 运算符), 68
- + (Prolog 运算符), 396
- += (Java 运算符), 214
- ++ (Java 运算符), 214
- ? (Java 运算符), 212
- ?: (Java 运算符), 212
- / (Java 运算符), 210
- / (ML 运算符), 68
- / (Prolog 运算符), 396
- /* (Java 运算符), 214
- ~ (ML 运算符), 67
- _ (ML 模式), 104
- _ (Prolog 匿名变量), 403

## A

- abs (Prolog 谓词), 473
- abstract (Java 关键字), 281
- 抽象语法, 495
- 抽象语法树 (AST), 39, 494
- 抽象类型, 101, 156
- 访问链接。另见 嵌套链接
- 函数激活, 182
- 激活记录, 184
  - 在动态栈中分配, 187
  - 带有嵌套函数定义, 194
  - 激活后持续存在, 200
  - 静态分配, 185
- 实际参数, 357
- Ada 语言
  - 数组布局, 463
  - 悬空 else, 37
  - 判别联合, 94
  - 异常处理, 341
  - 历史, 525
  - 参数传递, 358, 364, 366, 378, 379
  - 子类型, 95
- Algol 语言
  - 悬空 else, 37
  - 历史, 534
  - 参数传递, 364, 376, 379
- 算法, 523
- 参数传递机制
  - for 语句, 362
  - 按值传递指针, 368
  - 优先级, 32
  - 寄存器声明, 466
  - 枚举的表示, 90
  - 元组的表示, 92
  - 联合的表示, 93
  - 静态变量, 183
  - 无界参数列表, 359
- 别名, 369-71
- 歧义文法, 35-37
- 分析机, 524
- andalso (ML 关键字), 69
- 注解, 356
- APL 语言, 5, 160
- append (Prolog 谓词), 398, 448
- 小应用程序 (在 Java 中), 233
- 应用程序 (在 Java 中), 233
- 应用程序编程接口 (API), 8
- 参数, 358
- ArithmeticException (Java 可抛出类), 319
- 谓词的元数, 385
- ArrayIndexOutOfBoundsException (Java 可抛出类), 319
- 汇编器, 45
- 汇编语言文件, 44
- assert (Prolog 谓词), 433
- AST。另见 抽象语法树
- 自动编程, 394

## C++ 语言

- 动态分派, 311
- 异常处理, 341
- 获取超类型 vs. 继承实现, 311
- 历史, 545
- 对象和对象指针, 230
- 可选参数, 359
- 重载, 119
- 参数化多态 (模板), 125
- 无界参数列表, 359

## C

- call (Prolog 谓词), 440
- 捕获
  - 在宏展开期间, 372
  - 在 Prolog 执行期间, 430
- Cardelli, Luca, 132, 542
- 笛卡尔积, 90
- case (ML 关键字), 134
- catch (Java 关键字), 321, 324, 342
- cell (ML 函数), 72
- char (Java 类型), 208
- char (ML 类型), 67
- charAt (Java 方法在类 String 中), 216
- chr (ML 函数), 72
- 类, 306
  - 作为标记命名空间, 154, 217, 307
  - 泛型, 283
  - 实例, 207
  - 可实例化, 306
  - 不变式, 309
  - 名称作为类型, 209, 276, 307
  - 基于类的面向对象语言, 306
  - 另见 继承; 多态, 在面向对象语言中
- class (Java 关键字), 223-29
- Java 中的类文件, 232
- Java 中的类加载器, 53
- Java 中的类方法, 217, 227
- ClassCastException (Java 可抛出类), 319
- 经典块作用域规则, 153
- 经典动态作用域规则, 159
- Cobol 语言, 19, 186, 528
- 强制类型转换, 122-24
- Colmerauer, Alain, 541
- 列优先顺序, 462
- 编译时间, 56
- 编译器, 44
- 并发, 59
- 条件表达式
  - 历史, 531
  - 在 Java 中, 212
  - 在 ML 中, 70
- Prolog 规则的条件, 390
- cons
  - 历史, 77
  - 在 ML 中, 77
  - 在 Prolog 中, 397
- cons 单元, 446
- 构造函数, 218
- 上下文无关文法, 23
- 逆变, 316
- 控制, 面向标签 vs. 短语级, 534
- 核心转储, 57
- 协程, 538
- 成本模型, 445
  - 数组, 459-64
  - cons 单元, 446-51
  - 函数调用, 451-58
  - Prolog 搜索, 458-59
  - 伪成本, 465-66
- 协变, 316
- CPL 语言, 543
- 楔形文字, 522
- Curry, Haskell Brooks, 138
- 柯里化, 138
- C 语言
  - 分离编译方法, 161
  - 数组布局, 459
  - 复合语句作为块, 152
  - 悬空 else, 35
  - 作为参数的函数, 200
  - 历史, 544
  - 作为命令式语言, 2-3
  - 内联, 465
  - 宏, 371
  - 求值顺序, 511

## B

- B 语言, 544
- Babbage, Charles, 524
- 巴比伦, 522
- Backus, John, 15, 528, 530, 549
- 巴格达, 523
- 基类, 275
- Basic 语言, 19
- BCPL 语言, 544
- 二元运算符, 29
- 绑定
  - 名称的绑定, 149-51
  - 绑定时间, 55-57
  - 变量到内存位置的绑定, 181
- 块。另见 作用域, 块用于控制 块结构语言, 152, 534
- BNF 文法
  - 杂乱, 37
  - 用于 Java 中的定义语句, 15
  - 不同受众, 38
  - 用于英语, 11
  - 历史, 530, 536
  - 如何编写, 15
  - 由其定义的语言, 11
  - 修改, 以控制结合性, 34
  - 修改, 以控制优先级, 31
  - 变体, 19
  - 另见 歧义文法, 上下文无关文法, EBNF 文法, 语法图
- bool (ML 类型), 67, 165
- boolean (Java 类型), 208
- 装箱强制转换, 219, 288
- Brouwer, L. E. J., 6

## D

- Dahl, Ole-Johan, 8, 537
- 悬空 else, 35-37
- 悬空指针, 261
- 数据构造函数。另见 ML 语言, 数据构造函数
- datatype (ML 关键字), 166
- 调试器, 57, 58
- 声明, 149
- 声明式语言, 394
- 递减。另见 Java 语言, 递增和递减运算符
- 定义, 149
- 延迟链接, 53-54
- 委托, 308, 309
- 派生类, 275
- 菱形继承, 282
- 差分机, 524
- Dijkstra, Edsger, 535
- 判别联合, 94
- 显示, 198
- div (ML 运算符), 68
- 函数的定义域, 96
- double (Java 类型), 208
- Dyck 语言, 41
- Dylan 语言, 310, 358
- Dynabook, 539
- 动态编译, 55
- 动态分派, 305, 311
- 动态链接库 (DLL), 53

## E

- 急切求值, 378
- 早期绑定, 57
- EBNF 文法, 19–21, 26
  - 与结合性, 39
  - 与分析树, 38
- Eiffel 语言, 309, 310, 334
- 八皇后问题, 484
- Einstein, Albert, 6
- <empty>, 15
- 封装, 309
- 枚举, 89–90, 306
- ML 中的相等类型, 69
- equals (Java 方法), 216
- Error (Java 可抛出类), 320, 326, 329, 332
- 错误处理
  - 使用异常, 339–41
  - 使用致命错误, 335–36
  - 使用标志, 336–39
  - 使用前置条件, 333–34
  - 使用全定义, 334–35
- Prolog 中的可求值谓词, 473
- 语言的演化, 6–7
- Exception (Java 可抛出类), 320, 326, 329, 332
- 异常处理, 58, 319, 341
  另见 错误处理, 使用异常; Java 语言, 异常; ML 语言, 异常处理
- 排他错误, 259
- 可执行文件, 46
- explode (ML 函数), 77
- extends (Java 关键字), 274–80

## F

- F# 语言, 177
- fail_if (Prolog 谓词), 405
- Feynman, Richard, 516
- 类的字段, 207
- final (Java 关键字), 248, 309
- 一等函数, 97
- 固定格式词法结构, 19, 534
- floor (ML 函数), 72
- FLPL 语言, 531
- fn (ML 关键字), 136
- foldl (ML 函数), 143
- foldr (ML 函数), 141
- 形式语言, 23
- 形式参数, 357
- Forth 语言, 5
- Fortran 语言
  - 数组布局, 463
  - 历史, 7, 186, 368–69, 394, 527, 531
  - 关键字参数, 358
  - 词法结构, 19
  - 分离编译, 161
- 转发, 283
- FP 语言, 530
- 变量的自由出现, 372




自由格式词法结构, 19, 534
frog-mouse battle, 6
Frosch-Mäuse-Krieg, 6
fun (ML 关键字), 78
函数类型, 96-97
函数式语言：参见 语言族, 函数式

## G

### 垃圾回收
- 活动记录的, 202
- 复制式, 262
- 分代式, 264
- 历史, 532
- 增量式, 264
- 语言要求, 264
- 标记-清扫, 262
- 必要性, 261
- SML/NJ 中的通知, 74
- 引用计数, 263

### 泛型, 283, 284

### getMessage (Throwable 类中的 Java 方法), 327

### go to 语句, 534

### Gosling, James, 545

### 语法：参见 BNF 语法

## H

### Haskell 语言, 138, 180, 378

### hd (ML 函数), 77

### 列表的头, 77

### Prolog 规则的头, 390

### 堆。参见 内存管理, 针对堆

### 高阶函数, 138

### 历史, 532

### Hope 语言, 542

### Hopper, Grace Murray, 527

- 基本运算符, 210
- 布尔运算符, 212
- 字节码, 52
- 调用超类构造函数, 327
- 类加载器, 53
- 强制转换为 String, 211
- 注释, 225
- 比较运算符, 211
- 复合语句, 220
- 字符串连接, 211
- 并发, 344, 546
- 条件运算符, 212
- 带 if 的条件语句, 222
- 常量, 208

## I

### IBM 704 计算机, 528

### if (Java 关键字), 222

### if (ML 关键字), 70

### 命令式语言。参见 语言族, 命令式

### implode (ML 函数), 77

### 增量。参见 Java 语言, 增量和减量运算符

### 中缀运算符, 29

### 信息隐藏, 156

### 继承, 275, 308

### 内联, 465

### 实例方法, 216

### 类的实例, 207

### Prolog 项的实例, 415

### 可实例化类, 306

### int (Java 类型), 208

### int (ML 类型), 67

### 集成开发环境 (IDE), 49

### interface (Java 关键字), 270

### 中间代码, 51

### 解释器, 50

### 内在类型, 97

### IPL 语言, 531

### is (Prolog 运算符), 472

## J

### Java 语言
- 抽象类, 281
- API, 344
- 应用程序和小应用程序, 233
- 数组, 238-39
- 赋值运算符, 212-16
- 结合性、优先级和强制转换, 218-19
- 基本类定义, 223-29
- 捕获，使用多个 catch 块, 324
- 捕获，使用 try, 321
- 捕获，使用 try 和 finally, 342
- 已检查 vs. 未检查, 329
- 已检查，何时使用, 331
- 声明，带有 throws 子句, 330
- 为其定义自定义类, 326
- 由 catch 参数引用, 327
- 抛出, 326
- 从被调用方法抛出, 323, 330
- 与不可达的 catch 块, 325
- 表达式语句, 219
- 在其中的类字段, 207, 225
- 在其中的泛型, 283
- 在其中获取超类型 vs. 继承实现, 311
- 历史, 543
- 在其中隐式调用超类构造函数, 327
- 在其中隐式定义构造函数, 328
- 增量和减量运算符, 214
- 内部类, 344
- 在其中的类的实例, 207
- 接口
  - 在其中的注释, 272
  - 定义, 269
  - 带派生类, 280-81
  - 作为多态的来源, 270
- 使用, 270
- 带 while 的迭代语句, 222
- 在其中缺乏多重继承, 281
- 类中的 main 方法, 232
- 方法, 207, 225
- 方法调用, 216
- 方法重载, 217
- 命名常量 (带 static, private 和 final), 248
- 在其中的非面向对象编程风格, 302–5
- 对象, 207
- 使用 new 创建对象, 218
- 在其中的求值顺序, 511
- 在其中的重写, 277, 309
- 包, 344
- 在其中的参数强制转换, 122
- 在其中的参数传递机制, 360
- 在其中的原始命名空间, 158
- 引用类型, 209
- 在其中引用与指针的比较, 229
- return 语句, 223
- 在其中的子类型多态, 127
- 在其中的尾调用优化, 457
- 在其中的类型转换, 285
- 在其中的类型推断, 98
- 在其中的类型参数, 286
- 在其中的终极基类, 277
- 为其使用 JDK, 231
- 虚拟机, 51
- javadoc, 225

### JavaScript 语言, 5, 359

### Jensen 设备, 381

### Jovial 语言, 536

### 语言定义时间, 56

### 语言实现时间, 56

### 晚期绑定, 57

### 惰性求值, 378

### 惰性语言, 378

### LCF 系统, 542

### 左结合运算符, 33, 38

### length (String 类中的 Java 方法), 216

### length (ML 函数), 80

### length (Prolog 谓词), 401, 447

### let (ML 关键字), 110

### 词法分析器, 18

### 词法作用域, 159
- 另请参见 作用域, 用于控制的块

### 词法结构, 17

### 函数激活的生存期, 182

### 链接时间, 56

### 链接器, 45

### Lisp 语言
- 在其中的 cons 函数, 77
- 在其中列表的成本模型, 450
- 在其中的动态作用域, 160
- 在其中的动态类型, 57
- 在其中的 eval 函数, 532
- 在其中的示例程序, 3
- 历史, 8, 530, 540
- 在其中的关键字参数, 358
- 在其中列表的表示, 451
- 在其中的子类型, 95

### list (ML 类型构造函数), 75, 165

### 加载时间, 56

### 加载器, 46

### 加载/存储架构, 62

### 加载时动态链接, 53

### 逻辑语言。参见 语言族, 逻辑

即时 (JIT) 编译, 55

### Logo 语言, 539

### 循环不变式外提, 48

### Loops 语言, 310

### Lovelace, Augusta Ada, countess of, 523

### lvalue, 213, 364

## K

### Kay, Alan, 538

### Khorezmi, Mohammed Al-, 523

### 背包问题, 478

### Kowalski, Robert, 541

## L

### 标记命名空间。参见 作用域, 用于控制的标记命名空间

### Lambda 表达式, 137

### Lambda 提升, 198

### 语言族
- 函数式, 3
- 命令式, 2–3, 239
- 逻辑式, 3–4, 383
- 多范式, 5, 97, 543
- 面向对象, 4, 6, 539
  - 在其中的类。参见 类封装在其中, 310
  - 在其中的继承, 308
  - 在其中的多态, 310
  - 基于原型, 307

### 语言系统, 43
- 在其中的经典序列, 47
- 在其中的调试器, 57
- 在其中的延迟链接, 53–54
- 与语言不同, 59
- 在其中的动态编译, 55
- 在其中隐藏中间步骤, 49
- 为其提供的集成开发环境, 49
- 在其中的解释, 50
- 由其执行的优化, 48
- 在其中的性能分析, 54
- 为其提供的运行时支持, 58
- 在其中的虚拟机, 51

## M

### 宏展开时间, 371

### main (Java 类中的方法), 232

### 修饰名, 121

### map (ML 函数), 140

### Mark J. Harvard, 527

### Mauchly, John, 528

### McCarthy, John, 530, 531

### member (Prolog 谓词), 401

### 内存泄漏, 262

### 内存管理
- 针对堆, 244
- 最佳匹配, 265
- 在其中的合并, 250, 256
- 在其中的压缩, 260
- 与当前堆链接, 257–61
- 在其中的延迟合并, 252
- 与碎片化, 254, 255
- 与垃圾回收, 261
- 首次匹配的示例, 245–48
- 首次匹配的实现, 248–52
- 在其中的开销空间, 246
- 在其中的放置, 255
- 在其中的快速列表, 252
- 在其中的分割, 256
- 在语言系统中, 59
- 使用 Java 类建模, 239
- 必要性, 237
- 操作系统和架构
  - 与其相关, 265
- 针对栈, 240
  - 向下增长, 241, 267
  - 示例, 241–43
  - 实现, 243–44
  - 在其中的开销空间, 242

### Menabrea, Luigi, 524

### Mesa 语言, 546

### 语法的元符号, 19

### 类的方法, 207

### MGU (最一般统一词元), 416

### Milner, Robin, 542

### ML 语言
- 使用 fn 的匿名函数, 136
- 使用 op 的匿名函数, 137
- API, 177
- 数组, 176
- 基本运算符, 68
- case 表达式, 134
- 注释, 115
- 编译管理器, 177
- 条件表达式, 70
- 常量, 67
- 柯里化函数
  - 长形式, 138–39
  - 短形式, 139
- 数据构造函数
  - 带参数, 167
  - 不带参数, 166
  - 在模式中, 167, 168
- 在其中的默认类型, 82
- 在其中定义函数, 78, 106
- 在其中定义类型, 166
- 在其中的封装, 177
- 相等类型, 69
- 在其中的异常处理, 169, 341
- 在其中使用块进行作用域控制, 151
- 在其中使用标记命名空间进行作用域控制
  - 在其中, 154
- 元组, 74
- 类型标注, 81
- 类型构造函数
  - 带参数, 169
  - 不带参数, 166
- 参数化列表, 172
- 参数化树, 174
- 递归定义, 171
- 类型转换函数, 72
- 类型变量, 76, 81
- 用户定义运算符, 174
- 在其中对列表使用递归, 108
- 为其使用 SML/NJ, 66, 83
- 在其中的变量定义, 73

### mod (ML 运算符), 68

### Modula 语言, 546

### 最一般统一词元 (MGU), 416

### 多重继承, 281, 308

## N

### 类型的名称等价, 100

### 命名空间。参见 作用域, 用于控制的标记命名空间; 作用域, 用于控制的原始命名空间

### Naur, Peter, 15

### 嵌套块, 153

### 嵌套链接, 195–98

### new (Java 关键字), 218

### Newell, Alan, 531

### nl (Prolog 谓词), 432

### 非结合运算符, 34

### 非终结符, 14

### not (ML 运算符), 69

### not (Prolog 谓词), 404

### NSS 内存, 531




- foldl 函数, 143
- foldr 函数, 141
- 函数应用, 72
- 函数值, 135
- 垃圾回收, 74
- 历史, 542
- 列表, 75-78
- 成本模型, 450
- 局部变量定义, 110
- 长寿命函数, 201
- map 函数, 140
- 匹配, 134
- 归并排序, 111
- 嵌套函数定义, 114, 194
- 面向对象编程
  - 风格, 298-302
- 参数传递机制
  - 用于, 378
- 模式匹配风格, 107
- 模式
  - _, as, 104
  - 常量 as, 105
  - 列表 as, 105
  - 不允许重复变量, 109
  - 元组 as, 104
  - 使用 cons, 106
  - 变量 as, 104
- 优先级, 70
- 记录, 176
- 引用, 177
- 枚举的表示, 90
- 列表的表示, 451
- 元组的表示, 91
- 联合的表示, 94
- 规则, 134

- nth0 (Prolog 谓词), 401
- null (Java 常量和类型), 208
- null (ML 函数), 76
- NullPointerException (Java 可抛出类), 319
- 尼高德, 克里斯滕, 8, 537

## O

- Oak 语言, 545
- 对象, 207
- Object (Java 类), 277
- 目标文件, 45
- 面向对象
  - 设计, 279-80
  - 语言。参见 语言族,
  - 面向对象
  - ML 中的编程, 298-302
  - 编程风格, 206-7, 298
  - 编程风格反例, 302-5
- OCaml 语言, 5, 301, 302, 543
- 发生检查, 417
- 里表顺序, 464
- op (ML 关键字), 137
- 操作数, 29
- 操作系统接口, 59
- 运算符, 29
  - 结合性, 32-35
  - 优先级, 29-32
  - 短路求值, 70, 212, 377
- 优化, 48
  - 与调试, 58
- option (ML 类型构造子), 170
- ord (ML 函数), 72
- 函数的阶, 137
- 求值顺序, 510
- orelse (ML 关键字), 69
- 正交性, 536

- OutOfMemoryError (Java 可抛出类), 322
- 重载, 119-21

## P

- 帕佩特, 西摩, 539
- 参数
  - 实际, 357
  - 任意长度列表的, 359
  - 捕获, 372
  - 复制入/复制出, 366
  - 复制出, 364
  - 形式, 357
  - 关键字, 358
  - 宏展开, 371-73
  - 按名, 374-76
  - 按需, 376-78
  - 可选, 359
  - 位置, 358
  - 引用, 366-71
  - 按结果, 362-64
  - 指定机制, 378
  - 按值, 359-62
  - 值-结果, 364-66
- 参数多态, 124-26
- 语法树
  - 由语法允许, 11
  - 对应语义, 28
  - 未显式构造, 346, 494
- 语法分析, 13, 18, 38, 40, 345
- Pascal 语言
  - 数组索引, 92
  - 悬挂 else, 35
  - 重载, 119
  - 参数传递方法, 373
  - 优先级, 32
- 433
- 回溯, 419, 458
- 谓词调用, 440
- 子句, 390, 392
  - 事实, 385
  - 递归规则, 392
  - 规则, 389
  - 变量定义的作用域, 391
- 注释, 436
- 控制谓词, 489
- 搜索的成本模型, 458-59
- 切 (!), 434, 459, 477
- 方言, 385
- 异常处理, 489
- 历史, 540-42
- 执行的实现视图, 421-25
- 不灵活谓词, 401
- 术语的解释, 395
- 解释器, 422
- 列表, 397
- 预定义谓词, 398
- 表示, 446
- 非终止查询, 402
- 数值比较, 473
- 数值计算, 471
- 数值类型, 473
- 发生检查, 417
- 执行的过程视图, 418-21
- 过程性与声明性方面, 393-95
- 执行的证明树视图, 425-29
- 查询, 386
  - 与归纳, 421
- 单例变量, 404

- 枚举的表示, 90
- 子类型多态, 126
- Perl 语言, 359
- 短语结构, 17
- PL/I 语言, 35, 341
- Plankalkül 语言, 526–27
- 多态
  - 临时多态, 129
  - 设计模式模仿, 303
  - 与强制转换和重载之间的交互, 123
  - 在面向对象语言中, 310
  - 通过重载, 119–21
  - 通过参数强制转换, 122–24
  - 参数多态, 124–26
  - 子类型多态, 126–28
  - 普遍多态, 129
- 多态类型, 125
- 后缀运算符, 29
- 优先级, 32
- 谓词, 385
- 前缀运算符, 29
- print (System.out 中的 Java 方法), 231
- println (System.out 中的 Java 方法), 231
- printStackTrace (Throwable 类中的 Java 方法), 327
- private (Java 访问修饰符), 225, 248
- 产生式, 14
- 剖析, 54
- Prolog 语言
  - API, 489
  - assert 和 retract 谓词
    - 优势, 406–9, 478
    - 与替换, 415, 419
    - 尾调用优化, 457
  - 术语, 383
    - 匿名变量 (_), 403
    - 原子, 383
    - 复合, 384
    - 实例, 415
    - 整数和实数常量, 383
    - 带引号的原子, 431
    - 运算符, 395
    - 变量, 384
    - 与统一, 385, 415
    - 使用 not, 404
    - 使用 SWI-Prolog, 385
    - 使用 write 和 read, 432
    - 变量重命名, 429
  - 证明树, 426
- protected (Java 访问修饰符), 225, 276
- public (Java 访问修饰符), 225
- 纯运算符, 212
- Python 语言, 5, 19, 37, 97, 358, 359

## R

- 理查兹, 马丁, 544
- 右结合运算符, 34, 38
- 里奇, 丹尼斯, 544
- 罗宾森, 艾伦, 540
- 根集, 259
- round (ML 函数), 72
- 鲁塞尔, 菲利普, 541
- 行主序, 462
- Ruby 语言, 5
- 运行时, 57
- 运行时动态链接, 53
- 运行时支持, 58
- RuntimeException (Java 可抛出类), 320, 326, 329
- 右值, 213

## S

- Sather 语言, 308, 311
- 扫描器, 18
- Scheme 语言, 153, 467, 533
- 作用域
  - 用于控制的块, 151–53
  - 块的经典规则, 153
  - 动态的经典规则, 159
  - 定义的作用域, 151
  - 动态作用域, 159–61, 506
  - 空洞, 159
  - 用于控制的带标签命名空间, 154–57, 307
  - 词法作用域, 159
  - 用于控制的原始命名空间, 157–59
  - 静态作用域, 159, 507
  - 与带标签命名空间中的可见性, 154
  - 空间, 154
- 斯科特, 达纳, 543
- select (Prolog 谓词), 401
- Self 语言, 307, 310, 312
- 在动态栈中
- 标准, 6
- 开始符号, 14
- 启动处理, 58
- static (Java 关键字), 227, 248
- 静态链接。参见 嵌套链接
- 静态作用域, 159
- 另参见 作用域，用于控制的块
- str (ML 函数), 72
- 斯特雷奇, 克里斯托弗, 543
- String (Java 类), 209
- string (ML 类型), 67
- StringIndexOutOfBoundsException (Java 可抛出类), 319
- 强类型语言, 99
- 斯特劳斯特鲁普, 比雅尼, 545
- 类型的结构等价, 100
- 结构类型, 91
- 结构化编程, 535
- 子类, 275
- Prolog 中的替换, 415
- 子类型多态, 126–28
- 子类型, 95–96
- super (Java 关键字), 327
- 超类, 275
- 语法, 10, 495
  - 另参见 BNF 语法
- 语法图, 21–23
- System.out (Java 预定义字段), 231

## T

- 尾调用, 454
- 列表的尾, 77
- 尾递归函数, 454
- 终结符。参见 标记
- 三元运算符, 29
- 语义
  - 公理化语义, 512-14, 527
  - 大步操作语义, 511
  - 由解释器定义, 495, 500, 504
  - 指称语义, 514-15, 543, 548
  - 动态语义, 503
  - 错误语义, 503
  - 元定义问题, 498, 499
  - 自然语义, 498, 502, 508, 511, 543
  - 与非终止, 509
  - 与运行时错误, 509
  - 操作语义, 511, 536
  - Prolog 的语义, 442
  - 小步操作语义, 512
  - 静态语义, 503
  - 结构操作语义, 512
- 分离编译, 50, 161
- 共享库, 53
- 肖, J. C., 531
- 短路求值, 70, 71, 212, 377, 531
- 副作用, 212
- 西蒙, 赫伯特, 531
- Simula 语言, 8, 537
- Prolog 中的单例变量, 404
- 草图板, 538
- Smalltalk 语言, 32, 302, 310, 539
- sort (Prolog 谓词), 403
- 源文件, 44
- sqrt (Prolog 谓词), 473
- 栈架构, 63, 337, 354
- 栈帧。参见 活动记录，在动态栈中分配
- 栈跟踪, 327
- 栈。参见 内存管理，用于栈；活动记录，分配
- 汤普森, 肯, 544
- throw (Java 关键字), 326
- Throwable (Java 可抛出类), 320, 326, 332
- thunk, 375
- t1 (ML 函数), 77
- 标记, 14
- 标记化, 52
- toUpperCase (String 类中的 Java 方法), 216
- 回溯, 57
- trunc (ML 函数), 72
- try (Java 关键字), 321, 324, 342
- 元组类型, 90-92
- 图灵奖, 546
- 类型构造子。参见 ML 语言，类型构造子
- 类型
  - 聚合类型, 91
  - 注解, 97
  - 类作为类型, 307
  - 构造类型, 88
  - 动态检查, 98
  - 枚举类型, 89-90, 306
  - 等价, 100
  - 函数类型, 96-97
  - 内在类型, 97
  - 原始类型, 88
  - 记录类型, 91
  - 标量类型, 91
  - 作为集合, 87
  - 静态检查, 98
  - 在强类型语言中, 99
  - 结构类型, 91
  - 子类型, 95-96
  - 元组, 90-92
  - 联合类型, 93-95





### U

- 一元运算符, 29
- 拆箱强制转换, 219, 288
- 统一, 448
  - 另见 Prolog 语言和统一
- Prolog 项的统一器, 415
- 联合类型, 93-95
- 单元 (ML 类型), 201
- 未使用的包含错误, 259
- use (ML 函数), 83
- 已使用的包含错误, 259

- 绑定到内存位置, 181
- 动态, 182
- 特定于块激活, 182
- 静态, 183
- 虚拟机, 51
- 空类型 (Java 类型), 208

### V

- val (ML 关键字), 73
- valueOf (Java 类 String 中的方法), 217
- 变量
  - 特定于激活, 182
  - 自动, 182
  - 名称绑定到变量, 149-51

### W

- 沃伦抽象机, 541
- 沃伦, 大卫, 541
- while (Java 关键字), 222
- 空白, 17, 52
- 包装类, 285
- write (Prolog 谓词), 432

### X

- 施乐帕罗奥尔托研究中心 (PARC), 539

### Z

- 祖泽, 康拉德, 525

