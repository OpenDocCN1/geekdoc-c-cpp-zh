# 递归编程入门指南





## 献给未来的几代人

![](img/b600ed831cda07dfedb629b85747f559_6_0.png)

## Taylor & Francis

Taylor & Francis Group

http://taylorandfrancis.com

![](img/b600ed831cda07dfedb629b85747f559_14_0.png)

## Taylor & Francis

Taylor & Francis Group
http://taylorandfrancis.com

# 前言

递归是计算机科学中最基本的概念之一，也是一种关键的编程技术，与迭代类似，它允许反复进行计算。它通过使用调用自身的方法来实现这一点，其核心思想在于通过依赖同一问题较小实例的解来设计问题的解。最重要的是，递归是一种强大的问题求解方法，使程序员能够开发出简洁、直观且优雅的算法。

尽管递归对算法设计至关重要，但大多数编程书籍并未详细介绍该主题。它们通常只用一个章节或一节简要介绍，这往往不足以掌握该主题所需的概念。例外包括 J. S. Rohl 编写的《通过 Pascal 学习递归》（剑桥大学出版社，1984 年）；E. S. Roberts 编写的《用 Java 进行递归思考》（Wiley，2006 年）；以及 I. Pevac 编写的《在 Java 中练习递归》（CreateSpace 独立出版平台，2016 年），这些书籍专门专注于递归。当前书籍对该主题进行了全面的探讨，但与之前的教材在多个方面有所不同。

众多计算机科学编程教授和计算机科学教育领域的研究人员都同意，递归对初学者来说很难。考虑到这一点，本书融入了多种元素，以提升其教学效果。首先，它包含大量简单的问题，以便在深入更复杂的内容之前，为核心概念提供坚实的基础。此外，本书的一大优势是采用逐步方法，并配合专门设计的图表，来指导和说明开发递归算法的过程。本书还包含关于组合问题和互递归的专门章节。这些主题可以拓宽学生对递归的理解，迫使他们以不同的方式或更复杂的方式应用所学概念。最后，入门编程课程通常侧重于命令式编程范式，学生主要学习迭代，理解和控制程序的工作方式。相比之下，递归需要采用完全不同的思维方式，重点应放在程序计算什么上。在这方面，一些研究鼓励教师在介绍递归时避免或推迟讲解递归程序的工作原理（即控制流、递归树、程序栈或迭代与尾递归之间的关系），因为为迭代学习的概念和能力实际上可能阻碍与递归和声明式编程相关的技能的获取。因此，与迭代和程序执行相关的主题在书的末尾进行讲解，届时读者应当已经从纯粹的声明式视角掌握了递归算法的设计。

本书还包含一章更丰富的内容，关于递归程序计算成本的理论分析。一方面，它对数学递推关系进行了广泛的探讨，这些递推关系是分析递归算法运行时间的基本工具。另一方面，它包含一节数学预备知识，回顾了不仅用于求解递推关系，而且用于理解本书中计算问题的陈述和解决方案的概念和性质。在这方面，文本还提供了一边学习一些基本数学的可能性。鼓励读者接受这些材料，因为它在计算机科学的许多领域都是必不可少的。

代码示例使用 Python 3 编写，这可以说是当今顶尖大学最流行的入门编程语言。特别是，它们在 Spyder（科学 Python 开发环境）上进行了测试。读者应当意识到，本书的目的不是教授 Python，而是传授与递归思考解决问题相关的技能。因此，代码的简洁性和可读性等方面被优先于效率。在这方面，代码不包含高级 Python 特性。因此，具有 C++ 或 Java 等其他编程语言背景的学生应该能够毫不费力地理解代码。当然，本书中的方法可以以多种方式实现，鼓励读者编写更高效的版本，包含更复杂的 Python 结构，或设计替代算法。最后，本书提供了通常伴随其他著名递归算法的迭代算法的递归变体。例如，它包含快速排序算法中使用的 Hoare 分区方法的递归版本，或归并排序算法中归并方法的递归版本。

本书在每章末尾提出了大量练习，其完整的详细解答收录在教师手册中，可在本书的官方网站上获取（参见 www.crcpress.com）。其中许多与正文中分析的问题相关，因此非常适合作为考试和作业的候选题目。

文本中的代码也将在本书的网站上供下载。此外，我将维护一个与本书相关的补充网站：https://sites.google.com/view/recursiveprogrammingintro/。读者非常欢迎向我发送评论、改进建议、替代（更清晰或更高效）的代码、其他编程语言的版本，或发现的勘误表。请发送电子邮件至：recursion.book@gmail.com。

## 目标读者

本书的主要目标是通过分析各种计算问题，教导学生如何递归地思考和编程。本书主要面向计算机科学或相关技术学科（例如，生物信息学、工程、数学、物理等）的本科生，这些学科涵盖编程和算法。本书也可能对业余程序员、大规模开放在线课程的学生，或希望复习材料或以不同或更清晰的方式学习的更有经验的专业人士有所帮助。

学生应具备一些基本的编程经验，以便理解本书中的代码。读者应熟悉第一门编程课程中介绍的概念，例如表达式、变量、条件和循环结构、方法、参数，以及数组或列表等基本数据结构。本书不解释这些概念。此外，本书中的代码符合过程式编程范式，不使用面向对象编程特性。关于 Python，具备基本背景可能有帮助，但并非严格必要。最后，学生应具备高中数学水平。

计算机科学教授也可以从本书中受益，不仅作为一本包含大量且多样问题的手册，还可以通过采用书中描述的方法和图表来构建递归解决方案。此外，教授可以利用其结构来组织课程。本书可以作为入门（CS1/2）编程课程以及更高级的算法设计与分析课程的必修教材（例如，它涵盖了诸如


分治法，或回溯法）。此外，由于本书为递归提供了坚实的基础，它可以作为与数据结构相关课程的补充教材，或作为函数式编程的入门读物。但是，读者应当注意，本书不涵盖数据结构或函数式编程概念。

## 本书内容与组织

第一章假设读者没有任何递归背景，并介绍基本概念、记号以及首批代码示例。

第二章介绍开发递归算法的方法论，以及旨在帮助递归思考的图表，这些图表说明了原始问题及其分解为同一问题的更小实例。这是最重要的章节之一，因为方法论和递归图表将在本书余下部分中使用。无论读者之前是否有递归背景，都鼓励阅读本章。

第三章回顾基本的数学基础和记号。此外，它描述了解递推关系的方法，这是理论分析递归算法计算成本的主要数学工具。在入门课程中讲解递归时，可以跳过本章。然而，本书将其放在前面，旨在为描述和比较不同算法的效率提供背景，这在更高级的算法设计与分析课程中是必不可少的。

第四章介绍“线性递归”。这种递归会产生最简单的递归算法，其中计算问题的解是通过考虑问题单个较小实例的解来获得的。尽管所提问题也可以通过迭代轻松求解，但它们是介绍基本递归概念的理想候选者，也是使用方法论和递归图表的示例。

第五章介绍一种特殊的线性递归，称为“尾递归”，其中方法执行的最后一个动作是递归调用，即调用自身。尾递归因其与迭代的关系而特殊。尽管如此，这种联系将推迟到第11章再讨论。相反，本章专注于从纯声明式方法出发的解决方案，完全依赖递归概念。

递归相对于迭代的优势主要源于“多重递归”的使用，其中方法多次调用自身，算法基于将同一问题多个较小实例的解相结合。第6章通过基于杰出的“分治”算法设计范式的方法介绍多重递归。虽然一些示例可用于入门编程课程，但本章尤其适合更高级的算法课程。或者，第7章包含与谜题和分形图像相关的挑战性问题，这些问题也可以通过多重递归求解，但不被认为遵循分治方法。

递归在组合数学中被广泛使用，组合数学是与计数相关的数学分支，在高级算法分析中有应用。第8章提出使用递归求解组合计数问题，这些问题通常不在编程教材中涵盖。这个独特的章节将迫使读者将所习得的递归思维技能应用到不同的问题家族中。最后，尽管一些示例具有挑战性，但许多解决方案在早期章节中已经出现。因此，一些示例可用于入门编程课程。

第9章介绍“互递归”，其中多个方法间接地调用自身。解决方案更为复杂，因为需要同时思考多个问题。尽管如此，这种递归涉及应用早期章节中涵盖的相同基本概念。

第10章从低级角度介绍递归程序的工作原理。它包括跟踪和调试、程序栈或递归树等方面。此外，它还简要介绍了备忘录法和动态规划，这是另一种重要的算法设计范式。

尾递归算法不仅可以转换为迭代版本；有些也是通过迭代思考设计的。第11章详细探讨了迭代与尾递归之间的联系。此外，它简要介绍了“嵌套递归”，并包含一种设计简单尾递归函数的策略，这些函数通常通过迭代思考来定义，但通过纯声明式方法实现。最后这两个主题是关于递归的趣闻，应在入门课程中跳过。

最后一章介绍回溯法，这是另一种主要的算法设计技术，用于在大型离散状态空间中搜索计算问题的解。该策略通常用于求解约束满足和离散优化问题。例如，本章将涵盖经典问题，如N皇后问题、在迷宫中寻找路径、解数独或0-1背包问题。

## 可能的课程路线图

可以只涵盖部分章节。入门编程课程的路线图可以是第1、2、4、5和10章。教师应决定是否包含第6至9章的示例，以及是否讲解第11章的第一节。

如果学生之前已经掌握开发线性递归方法的技能，那么更高级的算法分析与设计课程可以涵盖第2、3、5、6、7、9、11和12章。因此，可以将第1、4和10章作为复习材料的阅读建议。在这两个建议的路线图中，第8章是可选的。最后，重要的是在之前的章节之后讲解第10和11章。

## 致谢

本书内容已用于在胡安卡洛斯国王大学（马德里，西班牙）讲授计算机编程课程。我感谢学生们的反馈和建议。我也要感谢Ángel Velázquez以及LITE（教育信息技术实验室）研究组的成员，感谢他们对本书内容提供的有益见解。我也要感谢马德里理工大学计算机科学教授Luis Fernández，感谢他关于递归教学的建议和经验。特别感谢加州大学圣地亚哥分校计算机听觉实验室的Gert Lanckriet及其成员。

Manuel Rubio-Sánchez
2017年7月

![](img/b600ed831cda07dfedb629b85747f559_32_0.png)

Taylor & Francis

Taylor & Francis Group

http://taylorandfrancis.com

![](img/b600ed831cda07dfedb629b85747f559_40_0.png)

## Taylor & Francis

Taylor & Francis Group

http://taylorandfrancis.com

# 递归编程的基本概念

> 迭代是人的本能，递归是神圣的。
> — 劳伦斯·彼得·德意志

递归是一个广泛的概念，应用于数学、生物信息学或语言学等多个学科，甚至存在于艺术或自然之中。在计算机编程的语境下，递归应被理解为一种强大的问题解决策略，它使我们能够为解决计算问题设计简单、简洁且优雅的算法。本章介绍了关键术语和符号，并阐述了与递归编程和思维相关的基本概念，这些概念将在本书中进一步展开。

## 1.1 识别递归

当更简单或更小的自相似实例构成其组成部分时，一个实体或概念被认为是递归的。自然界提供了许多可以观察到这一特性的示例（参见图1.1）。例如，树枝可以理解为主干加上从其发出的一组较小的树枝，这些树枝又包含其他更小的树枝，依此类推，直到达到花苞、叶子或花朵。血管或河流表现出类似的分支模式，其中较大的结构似乎在更小的尺度上包含自身的实例。另一个相关的递归示例是罗马花椰菜，其中它是


![](img/b600ed831cda07dfedb629b85747f559_42_0.png)

![](img/b600ed831cda07dfedb629b85747f559_42_1.png)

![](img/b600ed831cda07dfedb629b85747f559_42_2.png)

![](img/b600ed831cda07dfedb629b85747f559_42_3.png)

![](img/b600ed831cda07dfedb629b85747f559_42_4.png)

![](img/b600ed831cda07dfedb629b85747f559_42_5.png)

图 1.1 递归实体示例。

显而易见，单个小花序与整个植物相似。其他示例包括山脉、云朵或动物皮肤图案。

递归也出现在艺术中。一个著名的例子是德罗斯特效应，它由一幅图像中包含自身图像组成。理论上该过程可以无限重复，但在实践中，当要绘制的最小图像足够小时（例如，如果它在数字图像中占据一个像素），该过程自然会停止。计算机生成的分形是另一种递归图像。例如，西尔宾斯基三角形由三个更小的相同三角形组成，这些三角形随后被分解为更小的三角形。假设该过程无限重复，每个小三角形都将表现出与原始三角形相同的结构。最后，用于说明递归概念的经典例子是一套套娃。在这个工艺品中，每个娃娃的大小不同，可以放入更大的娃娃中。请注意，递归对象不是一个单一的空心娃娃，而是一个完整的嵌套集合。因此，在递归思维时，一套娃娃可以描述为一个（最大的）娃娃，它包含一套更小的娃娃。

尽管前面示例中的递归实体明显是可触摸的，但递归也出现在各种抽象概念中。在这方面，递归可以理解为使用定义本身来定义概念的过程。许多数学公式和定义都可以以这种方式表达。清晰的显式示例包括那些第 n 项通过涉及前面项的某个公式或过程来定义的序列。请考虑以下递归定义：

```
s_n = s_{n-1} + s_{n-2}. (1.1)
```

该公式指出，序列中的一项（$s_n$）仅仅是前两项（$s_{n-1}$ 和 $s_{n-2}$）的和。我们可以立即观察到该公式是递归的，因为我们定义的实体 $s$ 出现在等式的两边。因此，序列的元素明确地以自身来定义。此外，请注意，(1.1) 中的递归公式并不描述特定的序列，而是描述一个整个序列族，其中一项是前两项之和。为了表征特定序列，我们需要提供更多信息。在这种情况下，只需指示序列中的任意两项即可。通常，使用前两项来定义此类序列。例如，如果 $s_1 = s_2 = 1$，则序列为：

1, 1, 2, 3, 5, 8, 13, 21, 34, 55, ...

这是著名的斐波那契序列。最后，序列也可以从第 s0 项开始定义。

序列 s 可以理解为一个函数，它接收正整数 n 作为参数，并返回序列中的第 n 项。在这方面，斐波那契函数（在此仅表示为 F）可以定义为：

F(n) = \begin{cases} 1 & \text{if } n = 1, \\ 1 & \text{if } n = 2, \\ F(n-1) + F(n-2) & \text{if } n > 2. \end{cases} (1.2)

在整本书中，我们将使用此记法来描述函数，其中定义包括两种类型的表达式或情况。基本情况对应于函数输出可以平凡获得的场景，而不需要函数在额外参数上的值。对于斐波那契数，基本情况由定义为 F(1) = 1 和 F(2) = 1。递归情况包括更复杂的递归表达式，通常涉及将定义的函数应用于较小的输入参数。斐波那契函数有一个递归情况：当 n > 2 时，F(n) = F(n - 1) + F(n - 2)。基本情况是为了在递归情况下为函数的项提供具体值所必需的。最后，递归定义可能包含多个基本情况和递归情况。

另一个可以递归表达的函数是某个非负整数 n 的阶乘：

n! = 1 x 2 x ... x (n - 1) x n.

在这种情况下，函数是否可以递归表达并不立即明显，因为定义的右侧没有显式的阶乘。但是，由于 (n - 1)! = 1 x 2 x ... x (n - 1)，我们可以将公式重写为递归表达式 n! = (n - 1)! x n。最后，按照惯例 0! = 1，这从在递归公式中代入 n = 1 的值得出。因此，阶乘函数可以递归定义为：

n! = \begin{cases} 1 & \text{if } n = 0, \\ (n - 1)! \times n & \text{if } n > 0. \end{cases} (1.3)

同样，考虑计算前 n 个正整数之和的问题。相关函数 S(n) 可以明显地定义为：

S(n) = 1 + 2 + ... + (n - 1) + n. (1.4)

同样，我们在定义的右侧没有观察到涉及 \(S\) 的项。但是，我们可以将 \(n - 1\) 个最小的项分组，以形成 \(S(n - 1) = 1 + 2 + \cdots + (n - 1)$，从而得到以下递归定义：

```
S(n) = \begin{cases} 1 & \text{if } n = 1, \\ S(n - 1) + n & \text{if } n > 1. \end{cases} \quad (1.5)
```

请注意，$S(n-1)$ 是 $S(n)$ 的一个自相似子问题，但更简单，因为计算其结果所需的操作更少。因此，我们说子问题的规模更小。此外，我们说我们将原始问题（$S(n)$）分解为一个更小的问题，以形成递归定义。最后，$S(n - 1)$ 是原始问题的一个较小实例。

另一个数学实体，即非负整数，其递归表达方式可能并不立即明显。这些数字可以通过考虑较小的数字以多种方式分解和递归定义。例如，非负整数 $n$ 可以表示为其前驱加一个单位：

```
n = \begin{cases} 0 & \text{if } n = 0, \\ \text{predecessor}(n) + 1 & \text{if } n > 0. \end{cases}
```

请注意，$n$ 在递归情况的等号两边都出现。此外，如果我们考虑前驱（predecessor）函数必然返回一个非负整数，那么它不能应用于 0。因此，定义通过 $n = 0$ 的平凡基本情况来完成。

另一种思考（非负）整数的方式是将它们视为有序的数字集合。例如，数字 5342 可以是以下较小数字对的连接：

```
(5, 342), \quad (53, 42), \quad (534, 2).
```

在实践中，分解这些整数的最简单方法是单独考虑最低有效位，连同数字的其余部分。因此，整数可以定义如下：

```
n = \begin{cases} n & \text{if } n < 10, \\ (n // 10) \times 10 + (n \% 10) & \text{if } n \ge 10, \end{cases}
```

其中 $//$ 和 $\%$ 分别表示整数除法的商和余数，这对应于 Python 表示法。例如，

![](img/b600ed831cda07dfedb629b85747f559_46_0.png)

图 1.2 列表和树的递归分解。

如果 n = 5342，则商为 (n/10) = 534，余数为 (n%10) = 2，这代表 n 的最低有效位。显然，可以通过将商乘以 10 并加上余数来恢复数字 n。最后，基本情况考虑只有一位数的数字，这些数字自然无法再分解。

递归表达式在数学中非常丰富。例如，它们常被用来描述函数的性质。以下递归表达式表明，函数之和的导数是它们的导数之和：

```
[f(x) + g(x)]' = [f(x)]' + [g(x)]'.
```

在这种情况下，递归实体是导数函数，表示为 '[ ]'，而不是函数 f(x) 和 g(x)。请注意，该公式明确指示发生的分解，其中某个初始函数（即导数函数的输入参数）被分解为函数 f(x) 和 g(x) 之和。

数据结构也可以理解为递归实体。图 1.2 显示了列表和树如何递归分解。一方面，列表可以由一个单元素加上另一个列表组成（这是列表作为抽象数据类型的常规定义），也可以细分为多个列表（在这个更广泛的上下文中，列表是任何按有序序列线性排列的数据元素集合，如列表、数组、元组等）。另一方面，树由一个父节点和一组（或列表）子树组成，其根节点是原始父节点的子节点。数据结构的递归定义通过考虑空（基本）情况来完成。例如，只包含一个元素的列表将由该元素加上一个空列表组成。最后，请注意，在这些图表中，较深色的方框表示一个



![](img/b600ed831cda07dfedb629b85747f559_47_0.png)

图 1.3 表示某人后代的家谱，其后代包括其子女以及其子女的后代。

full recursive entity, while the lighter ones indicate smaller self-similar instances.

递归甚至可以用于定义词典中的单词。这看起来可能是不可能的，因为我们在学校被告知，词典中对单词的描述不应包含该单词本身。然而，许多概念可以通过这种方式正确定义。考虑特定祖先的"descendant"（后代）一词。请注意，它可以完美地定义为：某人要么是祖先的子女，要么是祖先任何子女的*后代*。在此情况下，我们可以识别出一种递归结构，其中后代集合可以组织成（家庭）树，如图 1.3 所示。较深的方框包含出现在树根的共同祖先的所有后代，而较浅的方框涵盖了祖先子女的后代。

## 1.2 问题分解

一般来说，在进行递归编程和思考时，我们的主要任务是为实体、概念、函数、问题等提供我们自己的递归定义。虽然第一步通常涉及建立基础情况，但主要挑战在于描述递归情况。在这方面，理解以下概念很重要：(a) 问题分解，以及 (b) 归纳，我们将在本章中简要介绍。

本书将专注于开发用于求解**计算问题**的递归算法。这些问题可以理解为计算机可能回答的问题，并通过描述一组已知输入值或参数与一组输出值、结果或解之间关系的语句来定义。例如，

![](img/b600ed831cda07dfedb629b85747f559_48_0.png)

图 1.4 递归问题求解。

"给定某个正整数 n，计算前 n 个正整数的和" 是一个计算问题的语句，具有一个输入参数 (n) 和一个定义为 1 + 2 + ... + (n − 1) + n 的输出值。问题的实例是一组特定的有效输入值，使我们能够计算出问题的解。相比之下，算法是一种逻辑过程，它描述了在给定初始输入的情况下，为获得输出所需的逐步计算集合。因此，算法决定了如何求解问题。值得一提的是，计算问题可以由不同的算法求解。本书的目标是解释如何设计和实现递归算法和程序，其中一个关键步骤涉及分解计算问题。

分解是计算机科学中的一个重要概念，不仅在递归编程中，而且在一般问题求解中都发挥着重要作用。其思想是将复杂问题分解为更小、更简单的问题，这些问题更容易表达、计算、编码或求解。随后，可以对子问题的解进行处理，以求得原始复杂问题的解。

在递归问题求解和编程的背景下，分解涉及将计算问题分解为多个子问题，其中一些子问题与原问题自相似，如图 1.4 所示。请注意，求解问题的解可能需要求解其他与原问题不自相似的不同问题。我们将在全书中解决其中几个问题，但在本入门章中，我们将考察原始问题仅分解为自相似问题的示例。

原始问题：S(n)

![](img/b600ed831cda07dfedb629b85747f559_49_0.png)

S(n) = S(n-1) + n

![](img/b600ed831cda07dfedb629b85747f559_49_1.png)

S(n) = 3S(n/2) + S(n/2 - 1)
当 n 为偶数时

![](img/b600ed831cda07dfedb629b85747f559_49_2.png)

S(n) = 3S((n-1)/2) + S((n+1)/2)
当 n 为奇数时

![](img/b600ed831cda07dfedb629b85747f559_49_3.png)

图 1.5 前 n 个正整数之和的分解。

作为第一个示例，我们将重新审视计算前 n 个正整数之和的问题，记为 S(n)，可以如 (1.4) 所示正式表达。将问题分解为更小的子问题并形成 S(n) 的递归定义有多种方法。首先，它仅取决于输入参数 n，该参数还指定了问题的规模。在此示例中，基础情况与最小的正整数 n = 1 相关联，显然 S(1) = 1 是问题的最小实例。此外，在考虑子问题时，我们需要更接近问题的基础情况。因此，我们必须思考如何减小输入参数 n。

第一种可能性是将 n 减小一个单位。在这种情况下，目标是以某种方式利用子问题 S(n - 1) 来定义 S(n)。相应的递归解（在 1.1 节中代数推导）如 (1.5) 所示。我们也可以通过分析问题的图形描述来得到递归情况。例如，目标可以是计算“三角形”结构中的块总数，该结构第一层包含 n 个块，第二层包含 n - 1 个块，依此类推（因此第 n 层只有一个块），如图 1.5(a) 所示（n = 8 时）。为了递归地分解问题，我们需要找到自相似问题。在此情况下，在原始结构内部找到较小的相似三角形并不困难。例如，图 1.5(b) 显示了一个高度为 n - 1 的三角形结构，它包含原始结构的所有块，除了第一层的 n 个块。由于这个较小的三角形恰好包含 S(n - 1) 个块，因此可得 S(n) = S(n - 1) + n。

另一种选择是考虑涉及 n - 1 项之和的问题，即考虑求和 2 + · · · + (n - 1) + n。但是，需要注意的是，这不是与 S(n) 自相似的问题。显然，它不是前 n 个正整数之和。相反，它是一个更一般问题的特例，即将从某个初始值 m 到另一个较大值 n 的所有整数相加：m + (m + 1) + · · · + (n - 1) + n，其中 m ≤ n。两个问题之间的差异也可以从图形上理解。就图 1.5 的插图而言，这个一般问题将定义直角梯形结构，而不是三角形。最后，可以通过使用这个更一般的问题来计算前 n 个正整数之和，因为我们可以简单地设置 m = 1。然而，其递归定义稍微复杂一些，因为它需要两个输入参数（m 和 n），而不是一个。

其他可能性涉及以更大的量减小 n。例如，可以将输入值 n 除以 2，以获得图 1.5(c) 和 (d) 所示的分解。当 n 为偶数时，我们可以在对应于 S(n) 的较大结构内放入三个高度为 n/2 的三角形结构。由于剩余的块也形成一个高度为 n/2 - 1 的三角形，递归公式可以表示为 S(n) = 3S(n/2) + S(n/2 - 1)。或者，当 n 为奇数时，可以放入三个高度为 (n - 1)/2 的三角形结构，以及一个大小为 (n + 1)/2 的结构。因此，在这种情况下，递归公式为

$S(n) = 3S((n-1)/2) + S((n+1)/2)$。最终的递归函数是：

```
S(n) = \begin{cases} 1 & \text{if } n = 1, \\ 3 & \text{if } n = 2, \\ 3S(\frac{n}{2}) + S(\frac{n}{2} - 1) & \text{if } n > 2 \text{ and } n \text{ is even,} \\ 3S(\frac{n-1}{2}) + S(\frac{n+1}{2}) & \text{if } n > 2 \text{ and } n \text{ is odd.} \end{cases}
```

需要注意的是，该定义需要针对 \(n = 2\) 的额外基础情况。如果没有它，由于 \(n\) 为偶数时的递归情况，我们将得到 \(S(2) = 3S(1) + S(0)\)。但是，\(S(0)\) 未定义，因为根据问题的陈述，\(S\) 的输入必须是正整数。因此，新的基础情况是必要的，以避免对 \(n = 2\) 使用递归公式。

当将问题规模划分时，得到的子问题比原问题小得多，因此可以求解得快得多。粗略地说，如果需要求解的子问题数量较少，并且可以有效地组合它们的解，那么这种策略可以导致求解原问题的算法速度大幅提升。然而，在这个特定示例中，(1.6) 的代码不一定比实现 (1.5) 的代码更高效。直观上，这是因为 (1.6) 需要求解两个子问题（具有不同的参数），而 (1.5) 中的分解仅涉及一个子问题。第 3 章介绍了如何分析这些递归算法的运行时间开销。

将前 \(n\) 个正整数相加的前一种想法将问题分解为两个规模更小的子问题，其中新的输入参数接近指定的基础情况。一般来说，我们可以将问题分解为任意数量的更简单的子问题，只要新参数接近基础情况中指定的值即可。例如，考虑斐波那契函数的以下替代递归定义（它等价于 (1.2)）：

```
F(n) = \begin{cases} 1 & \text{if } n = 1, \\ 1 & \text{if } n = 2, \\ 1 + \sum_{i=1}^{n-2} F(i) & \text{if } n > 2, \end{cases}
```

其中 \(\sum_{i=1}^{n-2} F(i)\) 是求和 \(F(1) + F(2) + \dots + F(n-2)\)（参见 3.1.4 节）。在此示例中，对于确定问题规模的某个值 \(n\)，


原问题：s(a) = a[0] + a[1] + ... + a[n - 1]

![](img/b600ed831cda07dfedb629b85747f559_52_0.png)

s(a) = s(a[0 : n - 1]) + a[n - 1]

![](img/b600ed831cda07dfedb629b85747f559_52_1.png)

s(a) = a[0] + s(a[1 : n])

![](img/b600ed831cda07dfedb629b85747f559_52_2.png)

s(a) = s(a[0 : n/2]) + s(a[n/2 : n])

![](img/b600ed831cda07dfedb629b85747f559_52_3.png)

图 1.6 表示为 **a** 的列表中元素之和的分解（n = 9 个数字）。

递归情况依赖于将原问题分解为大小从 1 到 n - 2 的每个更小的问题。

作为问题分解的最后一个示例，我们将使用允许通过数值索引访问单个元素的列表（在许多编程语言中，这种数据结构称为“数组”，而在 Python 中它只是“列表”）。问题在于将表示为 **a** 的包含 $n$ 个数字的列表的元素相加。形式上，问题可以表示为：

$$s(\mathbf{a}) = \sum_{i=0}^{n-1} \mathbf{a}[i] = \mathbf{a}[0] + \mathbf{a}[1] + \dots + \mathbf{a}[n-1].$$ (1.8)

其中，$\mathbf{a}[i]$ 是列表中的第 $(i + 1)$ 个元素，因为第一个元素的索引不是 1，而是 0。图 1.6(a) 显示了表示 9 个元素特定实例的图表。

关于符号，在本书中，我们假设列表 **a** 的一个 **子列表** 是 **a** 的 *连续* 元素的集合，除非另有明确说明。相比之下，在初始序列 **s** 的一个 **子序列** 中，其元素与 **s** 中的顺序相同，但不要求在 **s** 中是连续的。换句话说，子序列可以通过从原始序列 **s** 中删除一些元素，且不修改剩余元素的顺序来获得。

问题可以通过将其大小减少一个单位来分解。一方面，列表可以分解为包含前 $n - 1$ 个元素的子列表（**a**[0 : $n - 1$]，其中 **a**[$i$ : $j$] 表示从 **a**[$i$] 到 **a**[$j - 1$] 的子列表，遵循 Python 的表示法）以及对应列表中最后一个数字的单个值（**a**[$n - 1$]），如图 1.6(b) 所示。在这种情况下，问题可以通过以下方式递归定义：

$$s(\mathbf{a}) = \begin{cases} 0 & \text{if } n = 0, \\ s(\mathbf{a}[0 : n - 1]) + \mathbf{a}[n - 1] & \text{if } n > 0. \end{cases}$$ (1.9)

在递归情况下，子问题自然地应用于大小为 $n - 1$ 的子列表。基本情况考虑列表为空的平凡情况，这不需要任何加法。另一个可能的基本情况是当 $n = 1$ 时 $s(\mathbf{a}) = \mathbf{a}[0]$。然而，在此分解中这将是多余的，因此不是必需的。请注意，如果 $n = 1$，函数将添加 $\mathbf{a}[0]$ 和对空列表应用函数的结果（即 0）。因此，为了简洁起见，可以省略它。

另一方面，我们也可以将原始列表解释为其第一个元素 $\mathbf{a}[0]$，连同较小的列表 $\mathbf{a}[1 : n]$，如图 1.6(c) 所示。在这种情况下，问题可以通过以下方式递归表达：

$$s(\mathbf{a}) = \begin{cases} 0 & \text{if } n = 0, \\ \mathbf{a}[0] + s(\mathbf{a}[1 : n]) & \text{if } n > 0. \end{cases}$$ (1.10)

虽然两种分解非常相似，但每种分解的代码可能因所使用的编程语言而有很大不同。

第 1.3 节将展示根据这些分解对问题求解算法进行编码的几种方法。

分解问题的另一种方法是分别考虑列表的每一半，如图 1.6(d) 所示。这会产生两个子问题，其大小大约是原始问题的一半。该分解产生以下递归定义：

```
s(\mathbf{a}) = \begin{cases} 0 & \text{if } n = 0, \\ \mathbf{a}[0] & \text{if } n = 1, \\ s(\mathbf{a}[0 : n/2]) + s(\mathbf{a}[n/2 : n]) & \text{if } n > 1. \end{cases} (1.11)
```

与之前的定义不同，此分解在 n = 1 时需要一个基本情况。如果没有它，函数对于非空列表将永远不会返回具体值。请注意，该定义不会添加或返回列表中的任何元素。对于非空列表，递归情况将被反复应用，但过程永远不会停止。这种情况被称为无限递归。例如，如果列表包含单个元素，递归情况将添加与空列表关联的值（0）到相同初始问题的结果。换句话说，我们将尝试计算 s(a) = 0 + s(a) = 0 + s(a) = 0 + s(a) ...，这将无限重复。此场景中明显的问题是，当 n = 1 时，原始问题 s(a) 没有被分解为更小、更简单的问题。

## 1.3 递归代码

为了在设计算法时使用递归，学习如何将问题分解为更小的自相似问题，并依靠归纳法定义递归方法（参见第 1.4 节）至关重要。一旦指定了这些，将定义转换为代码就非常简单，尤其是在使用整数、实数、字符或布尔值等基本数据类型时。考虑 (1.5) 中的函数，它将前 n 个正整数（即自然数）相加。在 Python 中，相关函数可以如清单 1.1 所示进行编码。(1.5) 与 Python 函数之间的类比显而易见。与本书中涵盖的许多示例一样，简单的 if 语句是编码函数所需的唯一控制流结构。此外，函数名称出现在其函数体中，实现递归调用。因此，我们说该函数调用或调用自身，因此是递归的（存在不直接在其函数体中调用自身的递归函数，如第 9 章所述）。

### C、Java：

```
1 int sum_first_naturals(int n)
2 {
3    if (n==1)
4       return 1;
5    else
6       return sum_first_naturals(n-1) + n;
7 }
```

### Pascal：

```
1 function sum_first_naturals(n: integer): integer;
2 begin
3    if n=1 then
4       sum_first_naturals := 1
5    else
6       sum_first_naturals := sum_first_naturals(n-1) + n;
7 end;
```

### MATLAB®：

```
1 function result = sum_first_naturals(n)
2    if n==1
3       result = 1;
4    else
5       result = sum_first_naturals(n-1) + n;
6    end
```

### Scala：

```
1 def sum_first_naturals(n: Int): Int = {
2    if (n==1)
3       return 1
4    else
5       return sum_first_naturals(n-1) + n
6 }
```

### Haskell：

```
1 sum_first_naturals 1 = 1
2 sum_first_naturals n = sum_first_naturals (n - 1) + n
```

图 1.7 用多种编程语言计算前 n 个自然数之和的函数。

### 清单 1.1 用于添加前 n 个自然数的 Python 代码。

```python
def sum_first_naturals(n):
    if n == 1:
        return 1 # Base case
    else:
        return sum_first_naturals(n - 1) + n # Recursive case
```

在其他编程语言中编码该函数也很简单。图 1.7 显示了多种编程语言中的等效代码。再次，代码与函数定义之间的相似性显而易见。尽管本书中的代码将使用 Python，但将其翻译成其他编程语言应该相当简单。

关于 (1.5) 中的函数及其相关代码的一个重要细节是，它们不检查 n > 0。这种对输入参数的条件，在问题陈述或函数定义中指定，称为前置条件。程序员可以假设前置条件始终成立，因此不必开发代码来检测或处理它们。

### 清单 1.2 用于添加前 n 个自然数的替代 Python 代码。

```python
def sum_first_naturals_2(n):
    if n == 1:
        return 1
    elif n == 2:
        return 3
    elif n % 2:
        return (3 * sum_first_naturals_2((n - 1) / 2)
                + sum_first_naturals_2(n + 1) / 2))
    else:
        return (3 * sum_first_naturals_2(n / 2)
                + sum_first_naturals_2(n / 2 - 1))
```

清单 1.2 显示了与 (1.6) 关联的递归代码。该函数使用级联 if 语句来区分两个基本情况（第 2–5 行）和两个递归情况（第 6–11 行），每个情况都对定义的 Python 函数进行两次递归调用。

同样，依靠 (1.2) 中的标准定义，编写计算第 n 个斐波那契数的函数也很简单。列-


### 列表 1.3 计算第 $n$ 个斐波那契数的 Python 代码。

```
1 def fibonacci(n):
2     if n == 1 or n == 2:
3         return 1
4     else:
5         return fibonacci(n - 1) + fibonacci(n - 2)
```

列表 1.3 显示了相应的代码，其中 if 语句的布尔表达式中同时考虑了两种基本情况。

### 列表 1.4 计算第 $n$ 个斐波那契数的替代 Python 代码。

```
1 def fibonacci_alt(n):
2     if n == 1 or n == 2:
3         return 1
4     else:
5         aux = 1
6         for i in range(1, n - 1):
7             aux += fibonacci_alt(i)
8         return aux
```

实现 (1.7) 中定义的斐波那契函数需要更多工作。虽然基本情况相同，但递归情况中的求和需要使用循环或另一个函数来计算并加上值 $F(1), F(2), \dots, F(n-2)$。列表 1.4 展示了一个使用 `for` 循环的可能解决方案。求和的结果可以存储在辅助累加器变量 `aux` 中，该变量可以初始化为 1（第 5 行），同时考虑递归情况中的额外单位项。`for` 循环仅将项 $F(i)$（其中 $i = 1, \dots, n-2$）添加到辅助变量中（第 6–7 行）。最后，函数返回存储在 `aux` 中的计算出的斐波那契数。

当数据类型更复杂时，由于底层细节，不同编程语言的代码可能会有更多变化。例如，在处理类似列表的数据结构时，通常需要访问其长度，因为递归算法会使用该值来定义子列表。图 1.8 说明了列表（或类似数据结构）的三种组合，以及在递归程序中使用子列表所需的参数。在 (a) 中，数据结构（表示为 `a`）允许我们在不使用任何额外变量或参数的情况下恢复其长度。例如，它可能是列表的一个属性，或者可以通过某个方法恢复。在 Python 中，可以通过函数 len 获取列表的长度。然而，在 C 或 Pascal 等其他编程语言中，无法访问标准数组的长度。如果无法直接从数据结构中恢复列表的长度，则需要一个额外参数，表示为 size（包含列表的长度），以便存储和访问它，如 (b) 所示。这种方法可用于处理固定大小或部分填充的数组。在这些情况下，更高效的替代方案是使用起始和结束索引来确定子列表的范围，如 (c) 所示。请注意，在此场景中，数据结构的固定大小可能是一个足够大的常数（满足应用程序的要求），但列表和子列表的实际长度可能要小得多。(c) 中的图形显示了一个列表，其中只有前 10 个元素是相关的（因此其余元素应被忽略）。此外，通过较低和较高索引变量定义了一个包含六个元素的子列表，这些变量划定了其边界。请注意，这些索引处的元素包含在子列表中。

![](img/b600ed831cda07dfedb629b85747f559_58_0.png)

图 1.8 类似列表的数据结构，以及定义子列表所需的参数。

### 列表 1.5 递归函数，用于添加列表 a 中的元素，其中递归函数的唯一输入是列表。

```
# Decomposition: s(a) => s(a[0:n-1]), a[n-1]
def sum_list_length_1(a):
    if len(a) == 0:
        return 0
    else:
        return (sum_list_length_1(a[0:len(a) - 1])
            + a[len(a) - 1])

# Decomposition: s(a) => a[0], s(a[1:n])

def sum_list_length_2(a):
    if len(a) == 0:
        return 0
    else:
        return a[0] + sum_list_length_2(a[1:len(a)])

# Decomposition: s(a) => s(a[0:n/2]), s(a[n/2:n])

def sum_list_length_3(a):
    if len(a) == 0:
        return 0
    elif len(a) == 1:
        return a[0]
    else:
        middle = len(a) // 2
        return (sum_list_length_3(a[0:middle])
            + sum_list_length_3(a[middle:len(a)]))

# Some list:

a = [5, -1, 3, 2, 4, -3]

# Function calls:

print(sum_list_length_1(a))
print(sum_list_length_2(a))
print(sum_list_length_3(a))
```

Python 的结构和语法使我们能够专注于高层次的算法，避免了解参数传递等底层机制。尽管如此，其灵活性允许各种编码可能性。列表 1.5 显示了添加列表中元素问题的三种解决方案，对应于图 1.6 中的三种分解策略，其中唯一的输入参数是列表，即图 1.8(a) 中的场景。函数 sum_list_length_1、sum_list_length_2 和 sum_list_length_3 分别实现了 (1.9)、(1.10) 和 (1.11) 中的递归定义。示例的最后几行声明了一个列表 v 并使用三个函数打印其元素之和。请注意，列表中的元素数量 n 是通过 len 恢复的。最后，请回顾 a[lower:upper] 是从索引 lower 到 upper−1 的 a 的子列表，而 a[lower:] 等效于 a[lower:len(a)]。如果无法直接从列表中获取列表的大小，可以通过额外参数将其传递给函数，如图 1.8(b) 所示。相应的代码类似于列表 1.5，并作为本章末尾的练习提出。

或者，列表 1.6 显示了在使用大列表和两个参数（lower 和 upper）来确定其中的子列表时的相应函数，如图 1.8(c) 所示。观察这些函数与列表 1.5 中函数之间的类比。在此情况下，当 lower 大于 upper 时会出现空列表。此外，当两个索引相等时，子列表包含单个元素（请回顾，两个参数都指示属于子列表的元素的位置）。

## 1.4 归纳法

归纳法是在设计递归代码时起着根本作用的另一个概念。该术语根据其使用的领域和主题具有不同的含义。在递归编程的上下文中，它与数学归纳证明相关。关键思想是，程序员必须假设他们正在尝试实现的递归代码已经对更简单、更小的问题起作用，即使他们还没有写下一行代码！这一概念也被称为递归“信仰飞跃”。本节回顾这些关键概念。

### 1.4.1 数学归纳证明

在数学中，归纳证明是证明某个陈述为真的重要工具。最简单的证明涉及依赖于某个正整数（或非负整数）n 的公式。在这些情况下，证明验证公式确实对 n 的每个可能值都正确。该方法涉及两个步骤：

- a) 基本情况（基础）。验证公式对 n 的最小值（例如 n0）有效。

### 列表 1.6 添加列表 a 中子列表元素的替代递归函数。子列表的边界由两个输入参数指定，这些参数标记列表中的较低和较高索引。

```
# Decomposition: s(a) => s(a[0:n-1]), a[n-1]
def sum_list_limits_1(a, lower, upper):
    if lower > upper:
        return 0
    else:
        return a[upper] + sum_list_limits_1(a, lower, upper - 1)

# Decomposition: s(a) => a[0], s(a[1:n])
def sum_list_limits_2(a, lower, upper):
    if lower > upper:
        return 0
    else:
        return a[lower] + sum_list_limits_2(a, lower + 1, upper)

# Decomposition: s(a) => s(a[0:n//2]), s(a[n//2:n])
def sum_list_limits_3(a, lower, upper):
    if lower > upper:
        return 0
    elif lower == upper:
        return a[lower] # or a[upper]
    else:
        middle = (upper + lower) // 2
        return (sum_list_limits_3(a, lower, middle)
            + sum_list_limits_3(a, middle + 1, upper))

# Some list:
a = [5, -1, 3, 2, 4, -3]

# Function calls:
print(sum_list_limits_1(a, 0, len(a) - 1))
print(sum_list_limits_2(a, 0, len(a) - 1))
print(sum_list_limits_3(a, 0, len(a) - 1))
```

- b) 归纳步骤。首先，假设公式对某个一般值 n 成立。这一假设称为归纳假设。随后，依赖于该假设，证明如果公式对某个值 n 成立，那么它对 n + 1 也成立。





如果可以证明这两个步骤，那么，通过归纳法，可以得出该陈述对所有 \( n \ge n_0 \) 都成立。该陈述对 \( n_0 \) 成立，然后对 \( n_0 + 1 \)、\( n_0 + 2 \) 等等成立，通过反复应用归纳步骤。

再次，考虑前 \( n \) 个正整数的和（参见 (1.4)）。我们将尝试证明以下涉及二次多项式的恒等式（即归纳假设）是否成立：

\( S(n) = \sum_{i=1}^n i = \frac{n(n+1)}{2} \). (1.12)

基础情况显然成立，因为 \( S(1) = 1(2)/2 = 1 \)。对于归纳步骤，我们需要验证

\( S(n+1) = \sum_{i=1}^{n+1} i = \frac{(n+1)(n+2)}{2} \) (1.13)

是否成立，通过假设 (1.12) 为真。首先，\( S(n+1) \) 可以表示为：

\( S(n+1) = \sum_{i=1}^n i + (n+1) \)。

此外，假设 (1.12) 成立，我们可以用多项式代替求和：

\( S(n+1) \stackrel{\text{归纳假设}}{=} \frac{n(n+1)}{2} + n + 1 = \frac{n^2 + n + 2n + 2}{2} = \frac{(n+1)(n+2)}{2} \),

这表明 (1.13) 成立，从而完成了证明。

### 1.4.2 递归的信仰飞跃

递归函数通常会调用自身，以求解更小的子问题。初学者程序员在编写代码时，怀疑递归函数是否真的能正常工作，并质疑在函数体内调用正在编写的函数是否合理，这是可以理解的，因为该函数甚至还未完成！然而，函数不仅可以调用自身（在支持递归的编程语言中），而且至关重要的是，要假设它们能正确处理更小规模的子问题。这一假设在归纳证明中扮演着与归纳假设类似的角色，被称为递归的“信仰飞跃”。它是递归的基石之一，只要你的同学返回正确答案，就会正确。但这也适用于你的同学，以及他请求解决子问题的学生。这种推理可以反复应用到每个学生身上，直到最后某个学生请另一个学生计算从 1 到 1 的整数之和。由于最后一个学生返回 1，这显然是正确的，因此所有学生的回答都必须是正确。

这一切都意味着，程序员可以——并且应该——通过假设涉及更小规模自相似子问题的递归函数调用能正确工作，来构建有效的递归情况。非正式地说，我们必须认为可以“免费”获得它们的解。因此，如图 1.4 所示分解问题时，虽然我们需要解决分解产生的不同问题，但不需要解决自相似子问题，因为可以假设这些解已经可用。当然，我们需要以某种方式处理（修改、扩展、组合等）它们，以构建递归扩展。最后，递归算法通过纳入不仅正确，而且允许算法终止的基础情况来完成。

### 1.4.3 命令式编程与声明式编程

编程范式是开发软件的一般策略。命令式编程范式关注程序的工作方式，其中代码显式描述控制流和修改变量值的指令（即程序状态）。迭代代码遵循此范式。相比之下，递归代码依赖于声明式编程范式，该范式关注程序应执行什么，而不显式描述控制流，并可被视为命令式编程的对立面。函数式编程遵循此范式，它防止副作用，并且计算通过求值数学函数来执行。

因此，在设计递归代码时，强烈鼓励程序员思考函数完成了什么，而不是它们如何执行任务。请注意，这与函数抽象和软件库的使用相关，程序员无需担心实现细节，可以将方法视为工作正常的黑盒，从而专注于功能。在这方面，程序员可以——并且应该——从高层角度考虑调用递归函数，即调用返回正确结果的黑盒（如图 1.9(a) 所示），而不是思考直到到达基础情况的所有递归步骤（如图 1.9(b) 所示）。更多时候，关注涉及函数调用序列的较低级别细节会令人困惑。

## 1.5 递归与迭代

计算机的计算能力主要归功于其重复执行任务的能力，无论是通过迭代还是递归。前者使用 while 或 for 循环等结构来实现重复，而递归函数则连续调用自身，在每次调用中重复执行任务，直到到达基础情况。迭代和递归在可以解决相同类型问题的意义上是等价的。每个迭代程序都可以转换为一个 re-



recursive one, and vice versa. Choosing which one to use may depend on several factors, such as the computational problem to solve, efficiency, the language, or the programming paradigm. For instance, iteration is preferred in imperative languages, while recursion is used extensively in functional programming, which follows the declarative paradigm.

The examples shown so far in the book can be coded easily through loops. Thus, the benefit of using recursion may not be clear yet. In practice, the main advantage of using recursive algorithms over iterative ones is that for many computational problems they are much simpler to design and comprehend. A recursive algorithm could resemble more closely the logical approach we would take to solve a problem. Thus, it would be more intuitive, elegant, concise, and easier to understand.

In addition, recursive algorithms use the program stack implicitly to store information, where the operations carried out on it (e.g., push and pop) are transparent to the programmer. Therefore, they constitute clear alternatives to iterative algorithms where it is the programmer’s responsibility to explicitly manage a stack (or similar) data structure. For instance, when the structure of the problem or the data resembles a tree, recursive algorithms may be easier to code and comprehend than iterative versions, since the latter may need to implement breadth- or depth-first searches, which use queues and stacks, respectively.

In contrast, recursive algorithms are generally not as efficient as iterative variants, and use more memory. These drawbacks are related to the use of the program stack. In general, every call to a function, whether it is recursive or not, allocates memory on the program stack and stores information on it, which entails a higher computational overhead. Thus, a recursive program cannot only be slower than an iterative version, a large number of calls could cause a stack overflow runtime error. Furthermore, some recursive definitions may be considerably slow. For instance, the Fibonacci codes in Listings 1.3 and 1.4 run in exponential time, while Fibonacci numbers can be computed in (much faster) logarithmic time. Lastly, recursive algorithms are harder to debug (i.e., analyze a program step by step in order to detect errors and fix them), especially if the functions invoke themselves several times, as in Listings 1.3 and 1.4.

Finally, while in some functional programming languages loops are not allowed, many other languages support both iteration and recursion. Thus, it is possible to combine both programming styles in order to build algorithms that are not only powerful, but also clear to understand (e.g., backtracking). Listing 1.4 shows a simple example of a recursive function that contains a loop.

## 1.6 递归的类型

Recursive algorithms can be categorized according to several criteria. This last section briefly describes the types of recursive functions and procedures that we will use and analyze throughout the book. Each type will be illustrated through recursive functions that, when invoked with certain specific arguments, can be used for computing Fibonacci numbers ($F(n)$). Lastly, recursive algorithms may belong to several categories.

### 1.6.1 线性递归

Linear recursion occurs when methods call themselves only once. There are two types of linear-recursive methods, but we will use the term “linear recursion” when referring to methods that process the result of the recursive call somehow before producing or returning its own output. For example, the factorial function in (1.3) belongs to this category since it only carries out a single recursive call, and the output of the subproblem is multiplied by $n$ in order to generate the function’s result. The functions in (1.5), (1.9), and (1.10) are also clear examples of linear recursion. The following function provides another example:

```
f(n) = \begin{cases} 1 & \text{if } n = 1 \text{ or } n = 2, \\ \lfloor \Phi \cdot f(n-1) + \frac{1}{2} \rfloor & \text{if } n > 2, \end{cases} \quad (1.14)
```

where $\Phi = (1 + \sqrt{5})/2 \approx 1.618$ is a constant also known as the “golden ratio,” and where $\lfloor \cdot \rfloor$ denotes the floor function. In this case, $F(n) = f(n)$ is the $n$-th Fibonacci number. Chapter 4 covers this type of linear-recursive algorithms in depth.

### 1.6.2 尾递归

A second type of linear recursion is called “tail recursion.” Methods that fall into this category also call themselves once, but the recursive call is the last operation carried out in the recursive case. Therefore, they do not manipulate the result of the recursive call. For example, consider the following tail-recursive function:

```
f(n, a, b) = \begin{cases} b & \text{if } n = 1, \\ f(n-1, a + b, a) & \text{if } n > 1. \end{cases} \quad (1.15)
```

Observe that in the recursive case the method simply returns the result of a recursive call, which does not appear within a mathematical or logical expression. Therefore, the recursive case is simply specifying relationships between sets of arguments for which the function returns the same value. As the algorithm carries out recursive calls it modifies the arguments until it is possible to compute the solution easily in a base case. In this example Fibonacci numbers can be recovered through F(n) = f(n, 1, 1). This type of recursive algorithm will be covered in Chapter 5.

### 1.6.3 多重递归

Multiple recursion occurs when a method calls itself several times in some recursive case (see Chapter 7). If the method invokes itself twice it is also called “binary recursion.” Examples seen so far include the functions in (1.2), (1.6), (1.7), and (1.11). The following function uses multiple recursion in order to provide an alternative definition of Fibonacci numbers (F(n) = f(n)):

```
f(n) = \begin{cases} 1 & \text{if } n = 1 \text{ or } n = 2, \\ [f(\frac{n}{2} + 1)]^2 - [f(\frac{n}{2} - 1)]^2 & \text{if } n > 2 \text{ and } n \text{ even,} \\ [f(\frac{n+1}{2})]^2 + [f(\frac{n-1}{2})]^2 & \text{if } n > 2 \text{ and } n \text{ odd.} \end{cases} \quad (1.16)
```

This type of recursion appears in algorithms based on the “divide and conquer” design strategy, covered in Chapter 6.

### 1.6.4 互递归

A set of methods are said to be mutually recursive when they can call each other in a cyclical order. For example, a function f may call a second function g, which in turn can call a third function h, which can end up calling the initial function f. This type of recursion is also called “indirect” since a method might not invoke itself directly within its body, but through a cyclical chain of calls. For example, consider the two following functions:

```
A(n) = \begin{cases} 0 & \text{if } n = 1, \\ A(n - 1) + B(n - 1) & \text{if } n > 1, \end{cases} \quad (1.17)

B(n) = \begin{cases} 1 & \text{if } n = 1, \\ A(n - 1) & \text{if } n > 1. \end{cases} \quad (1.18)
```

It is clear that \( A \) is recursive since it calls itself, but the recursion in \( B \) is achieved indirectly by calling \( A \), which in turn calls \( B \). Thus, recursion arises since invoking \( B \) can produce other calls to \( B \) (on simpler instances of the problem). These functions can also be used to generate Fibonacci numbers. In particular, \( F(n) = B(n) + A(n) \). Mutual recursion will be covered in Chapter 9.

### 1.6.5 嵌套递归

Nested recursion occurs when an argument of a recursive function is defined through another recursive call. Consider the following function:

```
\( f(n, s) = \begin{cases} 1 + s & \text{if } n = 1 \text{ or } n = 2, \\ f(n - 1, s + f(n - 2, 0)) & \text{if } n > 2. \end{cases} \) (1.19)
```

The second parameter of the recursive call is an expression that involves yet another recursive function call. In this case, Fibonacci numbers can be recovered through \( F(n) = f(n, 0) \). This type of recursion is rare, but appears in some problems and contexts related to tail recursion. Finally, an overview of nested recursion is covered in Chapter 11.

## 1.7 练习

### Exercise 1.1 — What does the following function calculate?

```
\( f(n) = \begin{cases} 1 & \text{if } n = 0, \\ f(n - 1) \times n & \text{if } n > 0. \end{cases} \)
```

### Exercise 1.2 — Consider a sequence defined by the following recursive definition: \( s_n = s_{n-1} + 3 \). Calculate its first four terms, by considering that: (a) \( s_0 = 0 \), and (b) \( s_0 = 4 \). Provide a nonrecursive definition of \( s_n \) in both cases.

### Exercise 1.3 — Consider a sequence defined by the following recursive definition: \( s_n = s_{n-1} + s_{n-2} \). If we are given the initial values of \( s_1 \) and \( s_2 \) we have enough information to build the entire sequence. Show that it is also possible to construct the sequence when given two arbitrary values \( s_i \) and \( s_j \), where \( i < j \). Finally, find the elements of the sequence between \( s_1 = 1 \) and \( s_5 = 17 \).

### Exercise 1.4 — The set “descendants of a person” can be defined recursively as the children of that person, together with the descendants


那些孩子。请使用集合符号对该概念进行数学描述。特别是，定义一个函数 D(p)，其中 D 表示后代，参数 p 指代特定的人。此外，你可以使用函数 C(p)，它返回包含人 p 的子女的集合。

**练习 1.5** — 设 F(n) = F(n - 1) + F(n - 2) 表示一个递归函数，其中 n 是正整数，且 F(1) 和 F(2) 取任意初始值。证明它可以写成 F(n) = F(2) + \(\sum_{i=1}^{n-2} F(i)\)，其中 \(n \ge 2\)。

**练习 1.6** — 实现阶乘函数，如 (1.3) 中定义。

**练习 1.7** — 当被视为抽象数据类型时，列表可以是空的，也可以由一个单一元素组成，该元素表示为列表的“头”，加上另一个列表（可能为空），称为列表的“尾”。设 a 表示 Python 中的列表。有几种方法可以检查它是否为空。例如，条件 a==[] 在列表为空时返回 True，否则返回 False。此外，列表的头部就是 a[0]，而尾部可以指定为 a[1:]。编写函数 sum_list_length_2（在清单 1.5 中）的替代版本，通过使用前面的元素来避免使用 len。

**练习 1.8** — 实现三个函数，使用图 1.6 中的三种分解来计算数字列表元素的和。这些函数将接收两个输入参数：一个列表及其大小（即长度），根据图 1.8(b) 中的场景。此外，请给出调用这些函数并打印其结果的示例。

**练习 1.9** — 利用数学归纳法证明与等比级数相关的以下恒等式，其中 n 是正整数，\(x \neq 1\) 是某个实数：
\[\sum_{i=0}^{n-1} x^i = \frac{x^n - 1}{x - 1}.\]

**练习 1.10** — 编写第 1.6 节中定义的五个计算斐波那契数 F(n) 的递归函数。由于有些函数除了 n 之外还需要多个参数，或者不直接计算斐波那契数，因此请实现额外的“包装器”函数，这些函数仅接收参数 n，并调用已编码的函数以生成斐波那契数。测试它们对 n = 1, ..., 10 是否产生正确的输出。

# 递归思维方法论

> 科学远不止是一套知识体系。它是一种思维方式。
> — 卡尔·萨根

采用声明式思维，可以通过遵循系统的方法，为解决各种计算问题设计递归算法。本章描述了一个从声明式视角推导递归解的通用模板，将递归思维过程拆解为一系列步骤。此外，本章还介绍了几种程序员在设计递归情况时可利用的有用图表。这些图表有益，因为它们迫使我们思考问题分解和归纳，这是递归（声明式）思维的两个最重要的基础概念。

最后，对于某些任务（例如调试）或某些复杂问题，考虑递归过程执行的操作序列的底层细节可能很有用。尽管如此，我们仍将把这些底层方面的内容推迟到第 10 章再介绍。相反，本章专注于高层声明式思维。

## 2.1 设计递归算法的模板

第 1 章介绍的递归函数，以及本书其余部分中出现的许多算法，都可以通过遵循图 2.1 中描述的方法来设计。由于其第四步，该模板强调声明式思维，因为使用归纳意味着关注算法执行什么，而不是它如何解决问题。以下各节将解释每个步骤，并提及常见的陷阱和误解。

1. 确定问题的规模。
2. 定义基本情况。
3. 将计算问题分解为较小规模的自相似子问题，以及可能的其他不同问题。
4. 依赖归纳和图表定义递归情况。
5. 测试代码。

图 2.1 设计递归算法的通用模板。

## 2.2 问题的规模

自然地，处理任何计算问题时的第一步是理解它。给定问题描述后，应明确识别输入、输出及其之间的关系，以便继续。无论我们打算设计哪种类型的算法，确定问题的规模（也称为输入规模）都至关重要。它可以被视为一个涉及与输入参数相关的数量的数学表达式，这些数量决定了算法解决问题所需操作数量方面的问题复杂性。在使用递归时，这一点尤其重要，因为基本情况和递归情况明显取决于它。

在许多问题中，规模只取决于一个因素，而这个因素也恰好是输入参数之一。例如，计算第 n 个斐波那契数、n 的阶乘或前 n 个正整数之和（参见第 1 章）的规模，正是输入参数 n。对于这些问题，显然求解较小的实例（例如 n - 1 或 n/2）需要的操作更少。在其他情况下，问题的规模可能不会由输入明确指定，但编程语言将允许我们通过其语法和结构来检索特定的规模。例如，在处理列表时，其长度通常决定问题的规模，可以通过函数 len 获取。

在其他问题中，规模可以表示为输入参数的函数。例如，考虑计算某个正整数 n 的各位数字之和的问题。虽然输入参数是 n，但问题的规模不是 n，而是 n 的位数，它决定了要执行的操作数量。正式地，这个数量可以表示为 [log10(n)] + 1。

问题的规模也可能取决于多个输入参数。考虑在列表中添加子列表元素的问题（参见清单 1.6），由“下界”和“上界”索引确定。求解该问题需要添加 n - m + 1 个元素，其中 n 和 m 分别是上界和下界索引。因此，它需要计算 n - m 次加法。两个表达式之间微小的（单位）差异无关紧要。值得注意的是，不需要知道求解问题将执行多少操作。相反，只需了解何时达到基本情况，以及如何减小问题的规模以将其分解为更小的子问题即可。对于最后这个问题，规模是通过减小 m 和 n 之间的差异来降低的。

此外，问题的规模不一定需要指定算法必须执行的操作数量。考虑添加方形 n x n 维矩阵元素的问题。由于它包含 n^2 个元素，求和需要 n^2 - 1 次加法，这是 n 的函数。然而，在这种情况下，问题的规模仅仅是 n，而不是 n^2。请注意，较小的子问题是通过减小 n 而不是 n^2 产生的。如果矩阵是 n x m 维的，则问题规模将取决于参数 n 和 m。特别是，问题的规模将是 nm，我们可以通过减小 n、m 或两者来获得较小规模的子问题。

规模通常是问题的属性，而不是求解该问题的特定算法的属性。因此，它不是特定算法实际执行的计算次数，因为问题可以由不同的算法求解，其运行时间可能差异很大。考虑搜索问题，即确定某个数字是否出现在包含 n 个数字的已排序列表中。在最坏情况下（当列表不包含该数字且结果为 False 时），它可以


以天真方式在 n 步内求解，或通过“二分查找”算法在 [log2(n)] + 1 次操作中更高效地求解。无论使用何种算法，描述运行时间的函数仅取决于 n。因此，问题的规模是 n。

然而，对于某些问题，规模可以有多种定义方式。此外，规模的选择会影响递归设计过程中的其余决策，并最终导致求解该问题的不同算法。例如，考虑仅使用单位递增或递减来计算两个非负整数 a 和 b 之和的问题（参见第 4.1.2 节）。问题的规模可以是 a + b、a、b 或 min(a, b)，最终算法将取决于我们选择使用哪种问题规模而有所不同。

## 2.3 基础用例

基础用例是指可以不使用递归来求解的问题实例；或者更准确地说，是无需执行递归调用的实例。最常见的基础用例类型与问题的最小实例相关，对于这些实例，结果可以平凡地确定，有时甚至不需要执行任何计算。例如，第一个和第二个斐波那契数的值仅为 1，这直接由定义得出。第一个正整数的“和”显然是 1。同样，仅包含一位数字的非负数 n（即 n < 10）的各位数字之“和”显然就是该数字本身（n）。请注意，这些函数在基础用例中仅返回一个值，而不执行任何加法或其他数学运算。

某些方法可能需要多个基础用例。例如，(1.2) 为 n = 1 定义了一个基础用例，并为 n = 2 定义了另一个。由于关联值（1）相同，Listing 1.3 中的 Python 函数可以使用单个逻辑表达式 ((n==1) or (n==2)) 来同时考虑这两种情况。其他方法需要使用级联 if 结构来分隔每个基础用例。例如，(1.6) 中的函数为 n = 1 和 n = 2 分别定义了基础用例，因为它对这两个输入返回不同的值。从逻辑上讲，Listing 1.2 中的关联代码分隔了这两种情况。

递归编程的一个优势是生成的代码通常简洁，这有助于理解。就此而言，请考虑 (1.3) 中定义的阶乘函数。有人可能会争辩说，如果基础用例对应于问题的平凡实例，那么函数的定义也可以包含 1! = 1 的情况。然而，1! 可以

### Listing 2.1 通过阶乘函数说明关于基础用例的误解。

```
def factorial(n):
    if n == 0:
        return 1
    else:
        return factorial(n - 1) * n

def factorial_redundant(n):
    if n == 0 or n == 1:
        return 1
    else:
        return factorial_redundant(n - 1) * n

def factorial_missing_base_case(n):
    if n == 1:
        return 1
    else:
        return factorial_missing_base_case(n - 1) * n

def factorial_no_base_case(n):
    return factorial_no_base_case(n - 1) * n
```

通过递归情况正确地获得，因为 1! = 0! x 1 = 1 x 1 = 1。因此，尽管 1! 是一个有效的基础用例（它显然是正确的），但包含它将是多余的，因此也是不必要的。此外，这些可有可无的情况可能会产生误导，因为试图理解递归代码的程序员可能会认为函数需要它们才能正确。因此，为了清晰和简洁，通常建议包含能够得出正确递归定义的最少数量的基础用例。最后，多余的基础用例通常不会对递归程序的效率产生相关影响。一般来说，尽管它们可以减少给定输入的递归函数调用次数，但节省的计算时间通常可以忽略不计。例如，如果将 1! 作为基础用例包含在阶乘函数中，递归过程只会少执行一次递归调用，这对计算时间几乎没有影响（此外，代码将需要两个条件，如果在到达递归情况之前都对两者进行求值，甚至可能效率更低）。

Listing 2.1 使用阶乘函数来说明这一点以及关于基础用例的其他基本陷阱。首先，`factorial` 方法对数学函数提供了完美的实现。`factorial_redundant` 方法是正确的，因为它对任何非负整数输入参数都能产生有效输出。但是，它包含一个不必要的额外基础用例。

此外，我们还应追求通用性，这是一种重要的理想软件特性。更通用的函数是指能够在更广泛的输入范围上正确运行的函数，因此更具适用性和实用性。(1.3) 中的阶乘函数将非负整数作为其输入参数，定义得当，因为它不仅可以正确应用于每个正整数，还可以应用于 0。将基础用例 0! = 1 替换为 1! = 1 会导致一个通用性较低的函数，因为它在 n = 0 时未定义。方法 `factorial_missing_base_case` 实现了此函数。如果以 n = 0 作为输入参数调用它，它将无法产生有效结果，因为它会陷入无限递归。特别是，`factorial_missing_base_case(0)` 将调用 `factorial_missing_base_case(-1)`，后者将调用 `factorial_missing_base_case(-2)`，以此类推。在实践中，该过程在执行大量函数调用后会停止并生成运行时错误消息（例如，“栈溢出”或“超过最大递归深度”）（参见第 10 章）。最后，`factorial_no_base_case` 始终会产生无限递归，因为它不包含任何基础用例，因此永远无法停止。

对于许多问题，存在即使规模不小也无法在不使用递归的情况下提供结果的实例。例如，考虑确定某个元素是否出现在列表中的问题。问题的规模是列表中的元素数量。第一个基础用例发生在列表为空时（这是问题的最小实例，规模为零），此时结果显然是 False。此外，算法可以检查元素是否出现在列表的某个位置（例如，第一个、中间或最后一个位置），如果出现，则立即返回真值，即使列表非常大（第 5 章涵盖此类搜索问题）。在这两种情况下，都无需执行递归调用。

## 2.4 问题分解

递归设计方法论的下一步是识别比原始问题更小的自相似问题（以及可能的其他不同问题），如图 1.4 所示。这些较小的子问题将在模板的第四步中用于建立递归情况。该过程涉及减小问题的规模，以考虑更接近基础用例的较小实例。因此，在进行此步骤之前，正确建立问题的规模及其基础用例至关重要。

许多递归解法通过将问题规模减少一个单位或将其除以二来减小问题规模，如图 1.5 和 1.6 所示。通过图表表示问题是有用的且强烈推荐的，因为它可以帮助我们直观地识别自相似子问题（即递归），并有助于设计递归情况。图 2.2 显示了其他图表，用于说明当问题规模减少一个单位时，第一个正整数之和的分解。首先，由于递归方法是一个可以写成公式的数学函数，我们可以简单地展开表达式以识别原始问题和相应的子问题，如 (a) 所示。在 (b) 中，图表也包含一个公式，但使用括住公式的方框而不是花括号。在这种情况下，较深色的外部方框表示一个完整问题，而其中包含的较浅色方框象征一个子问题。在 (c) 中，图表使用类似的方案，其中问题由按三角形模式排列的小圆圈相加组成。此插图与图 1.5(b) 类似。最后，在 (d) 中，要相加的数字被描绘在矩形内，这些矩形被连接起来以表示问题和子问题。

这些看似简单的图表是合适的，因为它们允许我们在原始问题中识别子问题。然而，至关重要的是要注意，子问题并未被分解为更小的子问题。例如，直到 n - 2 的正整数之和在任何图表中都没有明确出现为子问题。换句话说，这些图表避免以嵌套方式或树结构说明子问题。这是递归思维时的主要陷阱和误解来源之一。图 2.3(a) 和 (c) 说明了第一个正整数之和（S(n)）的适当分解。相反，虽然 (b) 中的嵌套图表或 (d) 中表示递归调用序列的树正确地表示了问题，但它们



![](img/b600ed831cda07dfedb629b85747f559_78_0.png)

![](img/b600ed831cda07dfedb629b85747f559_78_1.png)

![](img/b600ed831cda07dfedb629b85747f559_78_2.png)

![](img/b600ed831cda07dfedb629b85747f559_78_3.png)

图 2.2 说明当问题规模减少一个单位时，首 n 个正整数之和的分解的其他图表。

![](img/b600ed831cda07dfedb629b85747f559_79_0.png)

图 2.3 以递归方式思考时，我们通常不需要将问题分解为每个更小规模的实例。

incorporate additional subproblems ($S(1), S(2), \dots, S(n-2)$) that do not appear in the recursive definition in (1.5). Therefore, these subproblems should be omitted from the diagrams, and therefore also from the recursive thinking process, in order to avoid confusion. The nested and tree-structured diagrams will nevertheless be useful for other tasks (see Chapter 10).

Avoiding nested diagrams does not mean that we should only consider one subproblem. Many recursive definitions require decomposing

![](img/b600ed831cda07dfedb629b85747f559_80_0.png)

(a)

![](img/b600ed831cda07dfedb629b85747f559_80_1.png)

(b)

## 图 2.4 斐波那契函数的分解。

the original problem into numerous subproblems. For instance, Figure 2.4 shows two diagrams for decomposing a Fibonacci number. In particular, (a) is associated with the definition in (1.2), while (b) is related to (1.7). Although the diagram in (b) shows every subproblem from F(1) until F(n - 2), it is a valid representation since the boxes that represent subproblems are not nested.

For most problems in this book the size will depend on only one parameter or factor. However, in some cases it is determined by several. For instance, problems on matrices usually depend on their height (number of rows) and width (number of columns). Problems of smaller size can therefore arise from decreasing one or both of these parameters. In particular, many recursive algorithms partition matrices in blocks that correspond to submatrices. These "block matrices" can be interpreted as the original matrix with vertical and horizontal subdivisions, as illustrated in the following example with a 4 x 7 matrix:

```
\mathbf{A} = \begin{bmatrix} \mathbf{A}_{1,1} & \mathbf{A}_{1,2} \\ \mathbf{A}_{2,1} & \mathbf{A}_{2,2} \end{bmatrix} = \begin{bmatrix} 3 & 1 & 2 & 0 & 3 & 4 & 9 \\ 7 & 2 & 3 & 3 & 1 & 7 & 5 \\ 0 & 5 & 3 & 2 & 1 & 4 & 8 \\ 6 & 3 & 1 & 5 & 4 & 9 & 0 \end{bmatrix},
\mathbf{A}_{1,1} = \begin{bmatrix} 3 & 1 & 2 \\ 7 & 2 & 3 \end{bmatrix}, \mathbf{A}_{1,2} = \begin{bmatrix} 0 & 3 & 4 & 9 \\ 3 & 1 & 7 & 5 \end{bmatrix},
\mathbf{A}_{2,1} = \begin{bmatrix} 0 & 5 & 3 \\ 6 & 3 & 1 \end{bmatrix}, \mathbf{A}_{2,2} = \begin{bmatrix} 2 & 1 & 4 & 8 \\ 5 & 4 & 9 & 0 \end{bmatrix}.
```

In this case, the number of rows and columns of each submatrix results from performing the integer division of the original height and width of the matrix by two.

Regarding efficiency, dividing the size of the problem by two, instead of decreasing it by a single unit, may lead to faster algorithms. Therefore, this strategy should be considered in general, and especially if a theoretical analysis shows that it is possible to improve the computational cost of an algorithm based on reducing the size of the problem by a unit. However, dividing the size of a problem by two may not lead to a reasonable recursive algorithm. For instance, it is difficult to obtain a simple recursive formula for the factorial function n! by considering the subproblem (n/2).

## 2.5 递归情况、归纳法与图表

The next step in the template for designing recursive algorithms consists of defining the recursive cases, which involves figuring out how to build the full solution to an original problem by using the solutions to the self-similar subproblems provided by the decomposition stage. As mentioned in Section 1.4, we can assume that these simpler solutions are readily available by relying on induction. Thus, the real challenge when thinking recursively consists of determining how to modify, extend, or combine the solutions to subproblems in order to obtain the complete solution to an original problem, which corresponds to the last step in the scheme presented in Figure 1.4.

### 2.5.1 通过图表以递归方式思考

It is often useful to represent the thought process or “mental model” of deriving recursive cases by means of diagrams. The general illustration in Figure 2.5 shows a recursive thinking procedure when a problem is decomposed into a single self-similar subproblem. The process starts by considering a general instance of the problem, of a certain size, determined by the input parameters, which are depicted in the top-left box. Applying the recursive method to those parameters would produce the results represented in the top-right box. Note that this top row is simply another way to specify the statement of the problem. In order to define recursive cases we first choose a particular decomposition that leads to a smaller instance of the problem. The new, simpler, parameters for the self-similar subproblem are shown in the bottom-left box. A recursive call to the method with those parameters would therefore produce the results in the bottom-right box, which are obtained by applying the statement of the problem to the simpler inputs. Finally, since we can assume that these results are available by relying on induction, we derive recursive cases by determining how we can modify or extend them in order to obtain or arrive at the solution to the original problem (top-right box).

![](img/b600ed831cda07dfedb629b85747f559_82_0.png)

图 2.5 思考递归情况的一般图表（当问题被分解为单个自相似子问题时）。

For the sum of the first $n$ positive integers ($S(n)$) the diagram would be:

![](img/b600ed831cda07dfedb629b85747f559_82_1.png)

Firstly, we can choose to decompose the problem by reducing its size by a unit. For this particular decomposition our goal is to figure out how we can obtain $S(n)$ by modifying or extending the solution to the subproblem $S(n - 1)$. In this case, it is easy to see that adding $n$ to $S(n - 1)$ yields $S(n)$. Therefore, the recursive case is defined as $S(n) = S(n - 1) + n$.

It is important to understand that we are only required to define the decomposition, and establish how to obtain the results to the original problem given the results of the subproblem. Therefore, we only have to think about the processes associated with the thicker arrows. Alternatively, the thinner arrows simply symbolize the effect of solving particular instances of the problem (on different inputs), which is completely defined by the statement of the problem. Observe that we do not have to make any algorithmic design decisions regarding the relationships between inputs and results, since they are specified in the statement of the problem.

The advantage of the diagram in Figure 2.5 is its generality, since it can be applied to numerous problems for deriving recursive solutions. Therefore, the explanations to many of the examples covered throughout the book will rely on it. Naturally, other graphical representations, such as the diagrams in Figures 1.5, 1.6, and 2.2 can also be used instead. These alternative visualizations are especially useful since they not only show subproblems, but also their relationship with the original problem, which provides clues about how we can combine, increment, or modify the solutions to the subproblems in order to solve the original one. In other words, they visually suggest how we can define the recursive cases. For instance, it is apparent from the diagrams in Figure 2.2 that the solution to the problem consists of adding n to the result of the subproblem of size n - 1.

Indeed, more elaborate diagrams, especially tailored for the particular problem, may help us to find different decompositions that could eventually lead to more efficient algorithms. For instance, representing the sum of the first n positive integers through triangular pyramids of tiled blocks, as shown in Figure 1.5, allows us to derive recursive cases easily when the size of the subproblems is roughly half of the original one. Firstly, recall that the problem can be interpreted as counting the number of blocks in a triangular structure. Furthermore, since the representation allows us to superimpose several subproblems (i.e., smaller triangular structures) simultaneously on top of the original, the visualizations indicate how it is possible to “fill” a larger pyramid with smaller ones. Therefore, the diagrams illustrate how to derive recursive cases by adding the results (in this case, the number of blocks) of smaller subproblems. For example, in Figure 1.5(c) the output of three subproblems of size n/2 can be added to the result of the subproblem of size n/2 - 1 in order to obtain the total value of the original problem.





尽管如此，图 2.5 中的通用图表也可用于在分解将问题规模减半时为 S(n) 提供递归解。在这种情况下，我们有：

![](img/b600ed831cda07dfedb629b85747f559_84_0.png)

问题是弄清楚如何（以及是否）通过修改或扩展 S(n/2) 来获得 S(n)。第一个显而易见的想法导致 S(n) = S(n/2) + (n/2 + 1) + · · · + n。然而，虽然这是正确的，但其实现需要使用循环，或者使用不同的递归函数，以计算最后 n/2 项的和。请注意，无法通过对正在构建的函数（S）进行递归调用来获得 (n/2 + 1) + · · · + n，因为该和不是问题的一个实例。尽管如此，它可以分解，例如，如下所示：

| (n/2 + 1) + (n/2 + 2) + ... + n |
| --- |
| n/2 + n/2 + ... + n/2 = (n/2)^2 |
| + 1 + 2 + ... + n/2 = S(n/2) |

这不仅简化了表达式，还包含了 S(n/2)，我们可以利用它来获得一个更简单的递归情况：

```
S(n) = S(n/2) + (n/2 + 1) + ... + n
= S(n/2) + S(n/2) + (n/2)^2
= 2S(n/2) + (n/2)^2. (2.1)
```

通用图表可以按以下方式完成：

![](img/b600ed831cda07dfedb629b85747f559_85_0.png)

图 2.6 显示了将前 n 个正整数之和 S(n) 分解为两个原问题一半规模的子问题的图。

![](img/b600ed831cda07dfedb629b85747f559_85_1.png)

这表明 S(n) 可以通过将 S(n/2) 的结果乘以 2 并加上 (n/2)^2 来获得。尽管问题的分解是唯一的（S(n/2)），但本例表明我们可以多次使用子问题的结果来得到原问题的解。在这种情况下，我们可以理解递归情况使用了两次 S(n/2)。

这个递归情况也可以通过将 S(n) 描绘为块的三角金字塔的图表来获得。特别是，图 2.6 通过这些表示说明了导致 S(n) = 2S(n/2) + (n/2)^2 的相同推理。这个特定图表的性质，即问题的解由块相加组成，有助于获得递归情况。

### 2.5.2 具体实例

在涉及前 n 个正整数之和的前一个示例中，将递归方法的结果表示为输入参数 n 的一般函数是简单直接的。换句话说，很容易获得通用图表右侧的表达式。然而，在其他问题中，描述递归方法的结果（例如，通过某个公式）可能更复杂，因此也更难弄清楚如何根据子问题的结果得到解。在这些情况下，一个有用的初步方法是通过具体实例分析问题。

考虑将某个非负整数 n 的各位数字相加的问题，并假设我们选择将位数减少一位的分解，即从原始整数中去掉最低有效位。这些信息提供了通用图表左侧的元素。然而，方法在右侧的输出作为 n 的函数可能比较复杂。例如，描述它的一种可能方式是通过以下求和：

```
\[ \sum_{i=0}^{\lfloor \log_{10} n \rfloor} [ (n/10^i)\%10 ]. \quad (2.2) \]
```

虽然我们可以使用公式来推导递归情况，但我们将通过分析问题的具体实例来继续。例如（为了简单起见，我们可以在结果列和标记箭头时省略使用方法的名称）：

![](img/b600ed831cda07dfedb629b85747f559_86_0.png)

或

![](img/b600ed831cda07dfedb629b85747f559_86_1.png)

在这些图中很容易看出，我们可以通过将原始数字的最后一位（下划线）数字与子问题的输出相加来获得方法的结果。

列表 2.2 计算非负整数各位数字之和的代码。

```python
def add_digits(n):
    if n < 10:
        return n
    else:
        return add_digits(n // 10) + (n % 10)
```

### 2.5.3 替代记法

另一种方法是使用一些替代的通用记法，以便于构建图表。设 $d_{m-1} \cdots d_1 d_0$ 表示定义某个非负整数 $n$ 的十进制数字序列（换句话说，$n = d_{m-1} \cdot 10^{m-1} + \cdots + d_1 \cdot 10 + d_0$，其中所有 $i$ 都有 $0 \le d_i \le 9$，且如果 $m > 1$ 则 $d_{m-1} \neq 0$）。在这种情况下，通用图表将如下所示：

![](img/b600ed831cda07dfedb629b85747f559_87_0.png)

该函数可以按列表 2.2 所示进行编码，其中 (n//10) 表示 $d_0$。请注意，此问题的基本情况发生在 $n$ 只包含一位数字时（即，$n < 10$），此时结果显然是 $n$。

最后，在实践中，更复杂的问题可能需要分析多个示例和场景（例如，区分输入参数是奇数还是偶数），从而导致不同的递归情况。

### 2.5.4 过程

迄今所见的方法对应于返回值的函数，其结果可以通过公式定义。因此，它们可以在其他方法的表达式中使用，给定一组输入参数时会返回特定值。然而，存在某些编程语言（例如 Pascal）中称为“过程”的方法，它们不返回值。相反，它们可能会更改作为输入传递给方法的数据结构，或者简单地在控制台上打印信息。在这些情况下，也可以使用通用图表。

考虑在控制台上以逆序和垂直方式打印某个非负整数 n 的各位数字的问题。换句话说，最低有效位将出现在第一行，第二低有效位将出现在第二行，依此类推。例如，如果 n = 2743，程序将在控制台上打印以下行：

![](img/b600ed831cda07dfedb629b85747f559_88_0.png)

首先，此问题的规模是 n 的位数。基本情况发生在 n 只包含一位数字时（n < 10），此时算法将简单地打印 n。与前一个示例一样，最简单的分解考虑 n//10，其中从原始数字中删除了最低有效位。图 2.7 显示了问题的一个可能分解图。

此外，通用图表也可用于此类过程：

![](img/b600ed831cda07dfedb629b85747f559_88_1.png)

在此示例中，结果不再是数值，而是一系列指令，对应于控制台上打印的行。对于此问题，可以通过打印输入数字的最低有效位，并在剩余数字上调用递归方法来得到解。然而，执行这些操作的顺序至关重要。特别是，最低有效位

![](img/b600ed831cda07dfedb629b85747f559_89_0.png)

图 2.7 显示了在控制台上以逆序和垂直方式打印非负整数各位数字的问题的分解图。特定情况（$n = 2743$）和一般 $m$ 位数情况（$n = d_{m-1} \cdots d_1 d_0$）分别在 (a) 和 (b) 中显示。

### 列表 2.3 垂直且逆序打印非负整数各位数字的代码。

```python
def print_digits_reversed_vertically(n):
    if n < 10:
        print(n)
    else:
        print(n % 10)
        print_digits_reversed_vertically(n // 10)
```

必须在其余数字 *之前* 打印。相关代码如列表 2.3 所示。

### 2.5.5 多个子问题

某些算法需要将问题分解为多个自相似的子问题，其中推导递归情况的思维过程与图 2.5 中所示的类似。图表只需根据所选问题分解包含各种子问题及其相应解，如图 2.8 所示。除了扩展和修改子问题的个别解外，递归情况通常还需要将它们组合起来。

给定一个非空的 $n$ 个整数列表（$n \ge 1$），考虑找出其中最大值的问题。在本例中，我们将通过将列表分为两半来分解问题，以便处理列表的前半部分和后半部分，如图 1.6(d) 所示。以下图表通过一个具体示例说明了思维过程：



![](img/b600ed831cda07dfedb629b85747f559_90_0.png)

图 2.8 思考递归情况的通用图示，当问题被分解为若干（N）个自相似子问题时。

![](img/b600ed831cda07dfedb629b85747f559_90_1.png)

图 2.9 另一种图示，展示了分治分解和递归思考过程，用于在列表中查找最大值的问题。粗箭头和细箭头分别指向问题和子问题的解。

| 输入 | 结果 |
| :--- | :--- |
| [5, -1, 3, 2, 4, 7, 2] | 7 |
| [5, -1, 3] | 5 |
| [2, 4, 7, 2] | 7 |

图 2.9 展示了一种替代图示，指示了问题的分解和递归思考过程。两种情况都说明，对其中一半的每次递归调用都会返回该特定半部分中的最大值。因此，递归情况可以简单地返回任一半部分中的最大值。递归函数（f）定义如下：

\( f(a) = \begin{cases} a[0] & \text{如果 } n = 1, \\ \max(f(a[0:n//2]), f(a[n//2:n])) & \text{如果 } n > 1. \end{cases} \quad (2.3) \)

### 清单 2.4 通过分治方法计算列表中最大值的代码

```
def max_list_length_DaC(a):
    if len(a) == 1:
        return a[0]
    else:
        middle = len(a) // 2
        m1 = max_list_length_DaC(a[0:middle])
        m2 = max_list_length_DaC(a[middle:len(a)])
        return max(m1, m2)

def max_list_limits_DaC(a, lower, upper):
    if lower == upper:
        return a[lower] # or a[upper]
    else:
        middle = (upper + lower) // 2
        m1 = max_list_limits_DaC(a, lower, middle)
        m2 = max_list_limits_DaC(a, middle + 1, upper)
        return max(m1, m2)

# Some list:
v = [5, -1, 3, 2, 4, 7, 2]
# Function calls:
print(max_list_length_DaC(v))
print(max_list_limits_DaC(v, 0, len(v) - 1))
```

清单 2.4 展示了两种编写该函数的方式。使用上下限的版本通常更快。当然，这个问题也允许基于单个子问题的递归解决方案，其大小每次减少一个单位。这种方法与分治策略一样高效。然而，在实践中，对于大型列表，它可能会产生运行时错误（参见第 10 章）。

### 清单 2.5 判断非负整数 n 是否为偶数的错误 Python 代码

```
def is_even_incorrect(n):
    if n == 0:
        return True
    else:
        return is_even_incorrect(n - 2)
```

### 清单 2.6 判断非负整数 n 是否为偶数的正确 Python 代码

```
def is_even_correct(n):
    if n == 0:
        return True
    elif n == 1:
        return False
    else:
        return is_even_correct(n - 2)
```

## 2.6 测试

测试是任何软件开发过程中的基本阶段。在本书的语境下，其主要目的是发现代码中的错误。因此，测试包括在问题的不同实例（即输入）上运行开发的软件，以检测故障。强烈鼓励初学者程序员测试他们的代码，因为检测和纠正错误（例如，使用调试器）的能力是一项基本编程技能。此外，它还能传授宝贵的经验，以避免陷阱并更高效、更可靠地编写代码。

除了检查基本情况和递归情况的基本正确性外，在测试递归代码时，程序员应特别关注可能导致无限递归的场景。这些通常是由于缺少基本情况或错误的递归情况引起的。例如，考虑清单 2.5 中的函数，其目标是确定某个非负整数 n 是否为偶数。基本情况和递归情况都是正确的。当然，如果数字 n 是偶数，那么 n - 2 也是偶数，函数必须对两个整数返回相同的布尔值。尽管如此，is_even_incorrect 仅适用于偶数。令 f(n) 表示 is_even_incorrect(n)。对 f(7) 的调用会产生以下递归调用：

### 清单 2.7 计算前 n 个正整数之和的错误 Python 代码，对于 n 的大多数值会产生无限递归

```
def sum_first_naturals_3(n):
    if n == 1:
        return 1
    else:
        return 2 * sum_first_naturals_3(n / 2) + (n / 2)**2
```

$f(7) \to f(5) \to f(3) \to f(1) \to f(-1) \to f(-3) \to \cdots$

这是一个无限递归，因为该过程不会在基本情况下停止。函数不包含返回 False 的基本情况这一事实，为其修正提供了警告（并非所有布尔函数都需要两个基本情况才能返回 True 或 False）。确实，可以通过添加该基本情况来修复该方法。清单 2.6 显示了一个对任何有效参数（$n \ge 0$）都有效的函数。

另一个例子是清单 2.7 中的函数，它使用 (2.1) 中描述的递归情况来计算前 n 个正整数之和（$S(n)$）。它是不完整的，并且对于不是 2 的幂的 n 值会产生无限递归。首先，由于 Python 将 n 视为实数，因此 n/2 通常也是实数。因此，如果在任何递归函数调用中参数 n 是奇数整数，那么 n/2 将具有小数部分，后续递归调用的参数也将具有小数部分。因此，该算法不会在基本情况 n = 1（即没有小数部分的整数）处停止，而是会继续使用越来越小的参数进行函数调用。例如，令 f(n) 表示 `sum_first_naturals_3(n)`。对 f(6) 的调用会产生以下递归调用：

$f(6) \to f(3) \to f(1.5) \to f(0.75) \to f(0.375) \to f(0.1875) \to \cdots$

永远不会在基本情况下停止。该算法工作的唯一情况是第一个参数 n 是 2 的幂，因为每次除以二都会产生一个偶数，最终到达 n = 2，随后是 n = 1，此时函数可以最终返回一个具体值，而不是产生另一个函数调用。

由于参数为实数，方法 `sum_first_naturals_3` 无法正常工作。因此，我们可以尝试将实数除法替换为整数除法，如清单 2.8 所示。这强制参数为整数，从而防止无限递归。尽管如此，该函数对于不是 2 的幂的参数仍然无法正常工作。sum_first_naturals_4 的问题是它不完整。特别是，虽然递归情况是正确的，但它仅适用于 n 为偶数的情况。图 2.10 展示了如何推导当 n 为奇数时的递归情况（$S(n) = 2S((n-1)/2) + ((n+1)/2)^2$）。因此，完整的函数如下：

原始问题：$S(n)$

![](img/b600ed831cda07dfedb629b85747f559_94_0.png)

$S(n) = 2S(\frac{n-1}{2}) + (\frac{n+1}{2})^2$

![](img/b600ed831cda07dfedb629b85747f559_94_1.png)

图 2.10 展示了当 n 为奇数时，前 n 个正整数之和 $S(n)$ 的分解图示，该分解使用两个大小约为原始问题一半的子问题。

### 清单 2.8 计算前 n 个正整数之和的不完整 Python 代码

```
def sum_first_naturals_4(n):
    if n == 1:
        return 1
    else:
        return 2 * sum_first_naturals_4(n // 2) + (n // 2)**2
```

\(\begin{aligned} S(n) = \begin{cases} 1 & \text{如果 } n = 1, \\ 2S(\frac{n}{2}) + (\frac{n}{2})^2 & \text{如果 } n > 1 \text{ 且 } n \text{ 为偶数,} \\ 2S(\frac{n-1}{2}) + (\frac{n+1}{2})^2 & \text{如果 } n > 1 \text{ 且 } n \text{ 为奇数,} \end{cases} \end{aligned}\)

相应的代码显示在清单 2.9 中。有了新的递归情况，函数 sum_first_naturals_5 的每个参数也将是整数（给定初始整数输入）。最后，将实数除法（/）替换为整数除法（//）也会导致正确的算法。

### 清单 2.9 基于使用两个大小约为原始问题一半的子问题来计算前 n 个正整数之和的 Python 代码

```
def sum_first_naturals_5(n):
    if n == 1:
        return 1
    elif n % 2 == 0:
        return 2 * sum_first_naturals_5(n / 2) + (n / 2)**2
    else:
        return (2 * sum_first_naturals_5((n - 1) / 2)
            + ((n + 1) / 2)**2)
```

## 2.7 练习

- **练习 2.1** — 设 $n$ 为某个正整数。考虑确定 $n$ 的二进制表示中设置为 1 的位数的问题（即，$n$ 以 2 为基数表示）。例如，对于 $n = 25_{10} = 11001_2$（下标表示数字表示的基数），结果是三个设置为 1 的位。指出问题的大小并提供该大小的数学表达式。

- **练习 2.2** — 考虑 (1.5) 中计算前 n 个正整数之和的函数。定义一个更通用的函数，使其也适用于所有非负整数。换句话说，修改该函数，考虑到它也可以接收 $n = 0$ 作为输入参数。最后，编写该函数。

- **练习 2.3** — 使用与图 2.6 和 2.10 类似的图示，推导前 n 个正整数之和（$S(n)$）的递归定义，其中递归情况将添加四个大小约为原始问题一半的子问题的结果。最后，定义并编写完整的递归函数。

- **练习 2.4** — 考虑在控制台上垂直打印某个非负整数 $n$ 的数字的问题，按“正常”顺序，其中最高位数字必须出现在第一行，第二高位数字出现在第二行，依此类推。例如，如果 $n = 2743$，程序必须在控制台上打印以下行：


![](img/b600ed831cda07dfedb629b85747f559_96_0.png)

说明问题的规模及其基本情况。为一般非负输入整数 \( n = d_{m-1} \cdots d_1 d_0 \) 绘制图示，其中 \( m \) 是 \( n \) 的位数，以说明问题的分解，以及如何根据子问题的结果恢复问题的解。最后，推导递归情况并编码该方法。

- **练习 2.5** — 定义在使用分治法求解列表 **a** 中 \( n \) 个元素的最大值问题时的通用图示。使用适当的通用符号，而非具体示例。

- **练习 2.6** — 定义一个递归函数，用于计算列表 **a** 中 \( n \) 个元素的最大值，其中分解仅将问题规模减小一个单位。

# 递归算法的运行时间分析

> 你跑得越快，你就越矮。
> — 阿尔伯特·爱因斯坦

算法分析是研究如何理论估算算法求解计算问题所需资源的领域。本章重点分析递归算法的运行时间（也称为“计算时间复杂度”），这些递归算法求解的问题规模取决于单一因素（本书涵盖的大多数问题均属此类）。这将为我们提供背景，使我们能够从效率角度表征和比较不同算法。特别是，本章描述了求解递推关系的两种方法，递推关系是描述递归算法计算成本的递归数学函数。这些工具用于将递推关系转换为更易于理解和比较的等价非递归函数。此外，本章概述了算法分析中使用的基本数学基础和符号。最后，递归算法的内存（存储）或空间复杂度分析将在第 10 章中介绍。

## 3.1 数学预备知识

本节简要介绍计算分析中出现的基本数学定义和性质

### 3.1.1 幂和对数

下表回顾了幂和对数的基本性质：

- \( b^1 = a \)
- \( b^x b^y = b^{x+y} \)
- \( b^{-x} = 1/b^x \)
- \( \log_b b = 1 \)
- \( \log_b(xy) = \log_b(x) + \log_b(y) \)
- \( \log_b(x^y) = y \log_b x \)
- \( \log_b a = 1/\log_a b \)
- \( \log_b(b^x) = x \)
- \( b^0 = 1 \)
- \( (b^x)^y = b^{xy} = (b^y)^x \)
- \( (ab)^x = a^x b^x \)
- \( \log_b 1 = 0 \)
- \( \log_b(x/y) = \log_b(x) - \log_b(y) \)
- \( \log_b x = \log_a x / \log_a b \)
- \( x^{\log_b y} = y^{\log_b x} \)
- \( b^{\log_b a} = a \)

其中 \( a, b, x, \) 和 \( y \) 是任意实数，例外情况如下：(1) 对数的底数必须为正且不等于 1，(2) 对数仅对正数有定义，(3) 分数的分母不能为 0。例如，\( \log_b x = \log_a x / \log_a b \) 仅在 \( a > 0 \) 且 \( a \neq 1 \)、\( b > 0 \) 且 \( b \neq 1 \)，以及 \( x > 0 \) 时有效。

正数的对数和幂是单调递增函数。因此，若 \( x \le y \)，则 \( \log_b x \le \log_b y \)，且 \( b^x \le b^y \)（适用于 \( x, y,\) 和 \( b \) 的有效取值）。

### 3.1.2 二项式系数

二项式系数（记为 \( \binom{n}{m} \)）是二项式幂 \( (1+x)^n \) 的多项式展开中出现的一个整数。它可以定义为：

\( \binom{n}{m} = \begin{cases} 1 & \text{if } m=0 \text{ or } n=m, \\ \frac{n!}{m!(n-m)!} & \text{otherwise,} \end{cases} \quad (3.1) \)

其中 \( n \) 和 \( m \) 是满足 \( n \ge m \ge 0 \) 的整数。此外，二项式系数可以通过递归定义：

\[
\binom{n}{m} = \begin{cases} 1 & \text{if } m = 0 \text{ or } n = m \\ \binom{n-1}{m-1} + \binom{n-1}{m} & \text{otherwise.} \end{cases} \quad (3.2)
\]

二项式系数在组合数学中起着重要作用。特别是，\( \binom{n}{m} \) 决定了从 \( n \) 个不同元素的集合中选择 \( m \) 个元素的方法数，其中选择顺序无关紧要。

### 3.1.3 极限和洛必达法则

不同算法的计算成本可以通过涉及函数商的极限进行比较。首先，

\[
\frac{k}{\infty} = 0, \quad \text{and} \quad \frac{\infty}{k} = \infty,
\]

其中 \( k \) 是常数，且 \( \infty \) 应理解为极限的结果。此外，由于衡量计算成本的函数通常是递增的（常数除外），当其输入趋近于无穷大时，其极限也将是无穷大。例如：

\[
\lim_{n \to \infty} \log_b n = \infty, \quad \text{or} \quad \lim_{n \to \infty} n^a = \infty,
\]

其中 \( b \) 为对数的有效底数，且 \( a > 0 \)。因此，以下不定式经常出现：

\[
\lim_{n \to \infty} \frac{f(n)}{g(n)} = \frac{\infty}{\infty}.
\]

通常通过简化分数 \( f(n)/g(n) \) 来求解，直到得到非不定式的结果。简化分数的一个常用方法是使用洛必达法则：

\[
\lim_{n \to \infty} \frac{f(n)}{g(n)} = \lim_{n \to \infty} \frac{f'(n)}{g'(n)}, \quad (3.3)
\]

其中 \( f'(n) \) 和 \( g'(n) \) 分别是 \( f(n) \) 和 \( g(n) \) 的导数。从形式上讲，洛必达法则仅在 (3.3) 右侧的极限存在时有效，这通常是情况。

### 3.1.4 求和与乘积

熟悉求和非常重要，因为求和不仅出现在我们可能需要编码的函数定义和公式中，而且在分析迭代和递归算法的效率时也会出现。求和（或累加）只是对一组数学实体（整数、实数、向量、矩阵、函数等）进行加法。当求和涉及对某个函数 \( f(i) \) 进行求和，该函数在从初始整数索引 \( m \) 到最终索引 \( n \) 的连续整数值上求值，可以使用“西格玛符号”紧凑地表示：

\[
\sum_{i=m}^n f(i) = f(m) + f(m+1) + \dots + f(n-1) + f(n). \quad (3.4)
\]

因此，求和的结果只是将函数 \( f(i) \) 中每个 \( i \) 替换为从 \( m \) 到 \( n \) 的整数所得项的加法。例如：

\[
\sum_{i=0}^4 ki^2 = k \cdot 0^2 + k \cdot 1^2 + k \cdot 2^2 + k \cdot 3^2 + k \cdot 4^2,
\]

其中 \( f(i) = ki^2 \)。

重要的是要理解，求和的结果不依赖于索引变量。例如，(3.4) 中的求和在逻辑上依赖于函数 \( f \) 以及特定的极限 \( m \) 和 \( n \)，但不依赖于 \( i \) 的任何特定值。例如，请注意 \( i \) 不出现在 (3.4) 的右侧。因此，整数索引只是一个“哑”变量，它允许我们用单个表达式指示所有需要相加的项。在这方面，我们可以为索引变量选择任何名称，例如 \( j \) 或 \( k \)：

\[
\sum_{i=m}^n f(i) = \sum_{j=m}^n f(j) = \sum_{k=m}^n f(k).
\]

此外，我们可以通过变量替换以不同方式表示相同的求和：

\[
\sum_{i=m}^n f(i) = \sum_{i=m-1}^{n-1} f(i+1) = \sum_{i=m}^n f(n-i+m).
\]

在第二个求和中，极限（以及 \( f \) 的参数）出现了偏移。第三个求和只是按“逆序”添加项（当 \( i = m \) 时添加 \( f(n) \)，而当 \( i = n \) 时添加的项是 \( f(m) \)）。最后，如果下限 \( m \) 大于上限 \( n \)，则按惯例求和结果为 0。

#### 3.1.4.1 求和的基本性质

以下基本性质有助于简化和处理求和，并且可以从要相加的元素的加法和乘法性质轻松推导。首先，

\[
\sum_{i=1}^n 1 = \underbrace{1 + 1 + \dots + 1}_{n \text{ times}} = n.
\]

请注意 \( f(i) \) 是一个常数（1），不依赖于索引变量 \( i \)。同样，

\[
\sum_{i=1}^n k = \underbrace{k + k + \dots + k}_{n \text{ times}} = kn.
\]

前一个示例还说明，当 \( f \) 中的乘法项不依赖于索引变量时，它可以被“提取”到求和之外：

\[
\sum_{i=1}^n k = \sum_{i=1}^n (k \cdot 1) = k \sum_{i=1}^n 1 = kn. \quad (3.5)
\]

在此情况下，常数项 \( k \)（我们可以认为它被乘于求和）不依赖于 \( i \)，可以从求和中提取出来，在那里它出现时乘于求和（关于符号，(3.5) 表明如果 \( f \) 不包含加法项，或者某个项乘于求和，则在求和内部不需要使用括号）。一般来说，该性质可以表示为：

\[
\sum_{i=m}^n k f(i) = k \sum_{i=m}^n f(i),
\]

这源于乘法对加法的分配律，其中表达式通过从所有相加项中提取公因式 \( k \) 进行了简化。自然地，该因子可以是多个不依赖于索引的项的乘积，并可能包含上下限，如下例所示：

\[
\sum_{i=m}^n amn^2 i^3 = amn^2 \sum_{i=m}^n i^3,
\]

其中 \( a \) 是某个常数。

最后，当函数 \( f \) 包含多个加法项时，求和可以拆分为更简单的单独求和。正式地，

\[
\sum_{i=m}^n (f_1(i) + f_2(i)) = \sum_{i=m}^n f_1(i) + \sum_{i=m}^n f_2(i).
\]




#### 3.1.4.2 等差级数

等差级数是序列 \(s_i\) 的各项之和，其中 \(i = 0, 1, 2, ...\)，且每一项等于前一项加上一个特定的常数 \(d\)（该常数可能为负）。换句话说，\(s_i = s_{i-1} + d\)，其中 \(i > 0\)，这是一个递归定义。这些项也可以非递归地描述如下：

\(s_i = s_{i-1} + d = s_{i-2} + 2d = \dots = s_0 + id.\) (3.6)

从技术上讲，等差级数是一个无穷和：

\(\sum_{i=0}^{\infty} s_i,\)

但在分析算法运行时间时，感兴趣的量只对有限序列的项求和：

\(\sum_{i=m}^{n} s_i,\)

这也称为部分和。

在分析递归和迭代算法效率时，前 \(n\) 个正整数的和（\(S(n)\)）经常被使用，它可以理解为等差级数（其中 \(s_0 = 1\)，\(d = 1\)）的部分和（\(n\) 个元素）：

\(S(n) = \sum_{i=0}^{n-1} s_i = \sum_{i=0}^{n-1} (s_0 + id) = \sum_{i=0}^{n-1} (1 + i) = \sum_{i=0}^{n-1} 1 + \sum_{i=0}^{n-1} i = n + \sum_{i=0}^{n-1} i = \sum_{i=1}^{n} i.\)

如第 1.4.1 节所示，其结果可以表示为二次多项式（参见 (1.12)）。推导公式的一种简单方法是将两个 \(S(n)\) 求和相加，一个用递增顺序表示项，另一个用递减顺序表示项：

\(S(n) = 1 + 2 + \dots + (n-1) + n\)
\(+ \quad S(n) = n + (n-1) + \dots + 2 + 1\)
\(2S(n) = (n+1) + (n+1) + \dots + (n+1) + (n+1)\)

![](img/b600ed831cda07dfedb629b85747f559_103_0.png)

2S(n) = n(n+1) 
 \Rightarrow S(n) = \frac{n(n+1)}{2}

图 3.1 确定前 n 个正整数之和（S(n)）的二次公式的图形记忆法。

根据该结果可知 2S(n) = n(n + 1)，因为等式右边有 n 项（每项等于 n + 1）。最后，两边除以 2 得到：

$S(n) = \sum_{i=1}^n i = \frac{n(n+1)}{2}$.

这一思想也可以通过图 3.1 中的图形记忆法来理解，其中 S(n) 是由 1×1 方块组成的三角锥的面积。将两个这样的三角结构拼接在一起，可以形成面积为 n×(n+1) 的矩形。因此，每个三角结构的面积（S(n)）为 n(n + 1)/2。

对于等差数列（s_i = s_{i-1} + d，其中 s_0 为某个初始值）的 n 项一般部分和，可以得到类似的公式：

$\sum_{i=0}^{n-1} s_i = \frac{n}{2}(s_0 + s_{n-1})$,

这等于序列首尾两项的平均值乘以序列中的项数。

#### 3.1.4.3 等比级数

等比级数是序列 s_i 的各项之和，其中 i = 0, 1, 2, ...，且每一项等于前一项乘以一个特定的常数 r。换句话说，s_i = r \cdot s_{i-1}，其中 i > 0。这些项也可以非递归地描述如下：

$s_i = r \cdot s_{i-1} = r^2 \cdot s_{i-2} = \dots = r^i \cdot s_0.$ (3.7)

等比级数的部分和可以通过以下公式得到：

\(\sum_{i=m}^n s_i = \sum_{i=m}^n r^i \cdot s_0 = s_0 \sum_{i=m}^n r^i = s_0 \frac{r^m - r^{n+1}}{1 - r}, \quad (3.8)\)

其中 \(r \neq 1\)。在实践中，最后一个等式可以通过以下方法轻松推导。首先，令 \(S\) 表示和的值。随后，通过将 \(S\) 乘以 \(r\) 创建另一个和。最后，两个和相减（其中大多数项相互抵消），并求解 \(S\)。该过程（忽略 \(s_0\)）可以如下说明：

```
- S = r^m + r^{m+1} + r^{m+2} + ... + r^{n-1} + r^n
  rS = r^{m+1} + r^{m+2} + ... + r^{n-1} + r^n + r^{n+1}
  -----------------------------------------------------------
  S - rS = r^m - r^{n+1}
```

因此，求解 \(S\) 得到：

\(S = \sum_{i=m}^n r^i = \frac{r^m - r^{n+1}}{1 - r} = \frac{r^{n+1} - r^m}{r - 1}. \quad (3.9)\)

最后，如果 \(|r| < 1\)，等比级数收敛到一个常数值：

\(\sum_{i=0}^\infty ar^i = a \frac{1}{1-r}.\)

#### 3.1.4.4 求导

另一个有用的和是：

\(S = \sum_{i=1}^n i r^i = 1r^1 + 2r^2 + 3r^3 + \dots + nr^n, \quad (3.10)\)

它可以被视为等差级数和等比级数的混合体。可以按以下方式推导该和的公式。首先，考虑等比级数的一般部分和及其对应的简化公式：

\(T = 1 + r + r^2 + \dots + r^n = \frac{r^{n+1} - 1}{r - 1}.\)

然后对 \(r\) 求导：

\(\frac{dT}{dr} = 1 + 2r + 3r^2 + \dots + nr^{n-1} = \frac{nr^{n+1} - (n+1)r^n + 1}{(r-1)^2}, \quad (3.11)\)

并乘以 r 以获得 (3.10) 的公式：

\( S = \sum_{i=1}^n ir^i = r + 2r^2 + ... + nr^n = \frac{nr^{n+1} - (n+1)r^n + 1}{(r-1)^2}. \) (3.12)

我们可以使用这些公式来简化类似的和。例如，令

\( S = \sum_{i=1}^{N+1} i2^{i-1} = 1 \cdot 1 + 2 \cdot 2 + 3 \cdot 4 + 4 \cdot 8 + ... + (N+1) \cdot 2^N. \)

它是 (3.11) 在 r = 2 和 n = N + 1 时的特例。代入，我们得到：

\( S = \frac{(N+1)2^{N+2} - (N+2)2^{N+1} + 1}{1} = 2^{N+1}(2N + 2 - N - 2) + 1 \)
\( = N2^{N+1} + 1. \)

#### 3.1.4.5 乘积

与求和使用的记号类似，对某个函数 f(i) 的多个项求乘积，其值在从初始索引 m 到最终索引 n 的连续整数值上计算，可以写成如下形式：

\( \prod_{i=m}^n f(i) = f(m) \cdot f(m+1) \cdot ... \cdot f(n-1) \cdot f(n), \) (3.13)

按照惯例，如果 m > n，则乘积为 1。例如，阶乘函数可以表示为：

\( n! = \prod_{i=1}^n i = 1 \cdot 2 \cdot ... \cdot (n-1) \cdot n, \)

出于数学方便，0! = 1。

与求和类似，在乘积中，不依赖于索引变量的乘数项也可以提取到乘积之外。但是，如果乘积涉及 n 项，则它们必须被提升到 n 次幂：

\( \prod_{i=1}^n kf(i) = k^n \prod_{i=1}^n f(i). \)

此外，一般来说，和的乘积不等于乘积的和：

\( \prod_{i=m}^n (f_1(i) + f_2(i)) \neq \prod_{i=m}^n f_1(i) + \prod_{i=m}^n f_2(i). \)

最后，乘积的对数是对数之和：

```
\log \left( \prod_{i=m}^n f(i) \right) = \sum_{i=m}^n \log f(i).
```

### 3.1.5 向下取整和向上取整

实数 x 的向下取整，表示为 \(\lfloor x \rfloor\)，是小于或等于 x 的最大整数。同样，x 的向上取整，表示为 \(\lceil x \rceil\)，是大于或等于 x 的最小整数。正式地，它们可以描述为：

```
\(\lfloor x \rfloor = \max \{ m \in \mathbb{Z} \mid m \le x \},\)

\(\lceil x \rceil = \min \{ m \in \mathbb{Z} \mid m \ge x \},\)
```

其中 \(\mathbb{Z}\) 表示所有整数的集合，\(|\) 可读作“使得”。以下列表包括向下取整和向上取整的几个基本性质：

- \(\lfloor x \rfloor \le x\)
- \(\lceil x \rceil \ge x\)
- \(\lfloor x + n \rfloor = \lfloor x \rfloor + n\)
- \(\lceil x + n \rceil = \lceil x \rceil + n\)
- \(\lfloor x \rfloor + \lfloor y \rfloor \le \lfloor x + y \rfloor\)
- \(\lceil x \rceil + \lceil y \rceil \ge \lceil x + y \rceil\)
- \(n = \lfloor n/2 \rfloor + \lceil n/2 \rceil\)
- \(n - 2\lfloor n/2 \rfloor = 0 \Leftrightarrow n \text{ is even}\)
- \(n // 2 = \lfloor n/2 \rfloor\)
- \(n >> m = \lfloor n/2^m \rfloor\)
- \(\lfloor \log_{10} p \rfloor + 1 = \text{the number of decimal digits of } p\)
- \(\lfloor \log_2 p \rfloor + 1 = \text{the number of binary digits (bits) of } p\)

其中 \(x\) 是实数，\(n\) 是整数，\(m\) 是非负整数，\(p\) 是正整数。此外，// 和 >> 分别表示 Python（以及其他编程语言）中计算整数除法商和执行右位移的运算符。最后，\(\Leftrightarrow\) 表示“当且仅当”。

### 3.1.6 三角学

考虑图 3.2 中的直角三角形。以下列表回顾了基本的三角定义和性质：



![](img/b600ed831cda07dfedb629b85747f559_107_0.png)

图 3.2 用于展示三角函数定义的直角三角形.

- \(\sin(\alpha) = a/c\)
- \(\tan(\alpha) = \sin(\alpha)/\cos(\alpha) = a/b\)
- \(\sin(0) = 0\)
- \(\sin(30^\circ) = \sin(\pi/6) = 1/2\)
- \(\sin(45^\circ) = \sin(\pi/4) = \sqrt{2}/2\)
- \(\sin(60^\circ) = \sin(\pi/3) = \sqrt{3}/2\)
- \(\sin(90^\circ) = \sin(\pi/2) = 1\)
- \(\sin(\alpha) = -\sin(-\alpha)\)
- \(\cos(\alpha) = b/c\)
- \(\cot(\alpha) = \cos(\alpha)/\sin(\alpha) = b/a\)
- \(\cos(0) = 1\)
- \(\cos(30^\circ) = \cos(\pi/6) = \sqrt{3}/2\)
- \(\cos(45^\circ) = \cos(\pi/4) = \sqrt{2}/2\)
- \(\cos(60^\circ) = \cos(\pi/3) = 1/2\)
- \(\cos(90^\circ) = \cos(\pi/2) = 0\)
- \(\cos(\alpha) = \cos(-\alpha)\)

其中 sin、cos、tan 和 cot 分别表示正弦、余弦、正切和余切。在大多数编程语言中，三角函数的参数以弧度为单位（1 弧度等于 180/\(\pi\) 度）。

### 3.1.7 向量和矩阵

矩阵是按行和列排列形成矩形结构的数字集合（在编程中，它们可以是字符、布尔值等其他数据类型）。正式地说，一个 \(n \times m\) 维的矩阵 \(\mathbf{A}\) 包含 \(n\) 行和 \(m\) 列的数字，其中 \(n \ge 1\) 且 \(m \ge 1\)。通常，矩阵写在括号或圆括号内：

| a_{1,1} | a_{1,2} | \cdots | a_{1,m} |
| :--- | :--- | :--- | :--- |
| a_{2,1} | a_{2,2} | \cdots | a_{2,m} |
| \vdots | \vdots | \ddots | \vdots |
| a_{n,1} | a_{n,2} | \cdots | a_{n,m} |

其中 \(a_{i,j}\) 表示矩阵 **A** 在第 \(i\) 行第 \(j\) 列的特定元素或条目。

如果其中一个维度等于一，则该数学实体称为 **向量**，而如果两个维度都等于一，则该对象称为 **标量**（即，一个数字）。在本书中，我们将使用标准记法，其中矩阵由大写粗体字母（**A**）表示，向量由小写粗体字母（**a**）表示，标量由小写斜体字母或符号（\(a\)）表示。

一个 \(n \times m\) 维矩阵 **A** 的转置是一个 \(m \times n\) 维矩阵 \(\mathbf{A}^T\)，其行是 **A** 的列（因此其列是 **A** 的行）。例如，如果：

\(\mathbf{A} = \begin{bmatrix} 3 & 4 & 2 \\ 1 & 8 & 5 \end{bmatrix}, \text{ then } \mathbf{A}^T = \begin{bmatrix} 3 & 1 \\ 4 & 8 \\ 2 & 5 \end{bmatrix}.\)

可以对矩阵（和向量）进行加法和乘法运算。和 \(\mathbf{A} + \mathbf{B}\) 是一个其元素为 \(a_{i,j} + b_{i,j}\) 的矩阵。换句话说，矩阵（和向量）是逐元素相加的。因此，\(\mathbf{A}\) 和 \(\mathbf{B}\) 必须具有相同的维度。例如：

\(\begin{bmatrix} 4 \\ -1 \\ 2 \end{bmatrix} + \begin{bmatrix} 2 \\ 3 \\ -7 \end{bmatrix} = \begin{bmatrix} 6 \\ 2 \\ -5 \end{bmatrix},\)

这是一个基本的向量和。

相反，乘法更复杂。设 \(\mathbf{a}\) 和 \(\mathbf{b}\) 为两个 \(n\) 维（列）向量。它们的点积，表示为 \(\mathbf{a}^T\mathbf{b}\)（其他记法包括 \(\vec{\mathbf{a}} \cdot \vec{\mathbf{b}}\) 或 \((\mathbf{a}, \mathbf{b})\)），定义为它们逐元素乘积之和：

\(\mathbf{a}^T\mathbf{b} = \sum_{i=1}^n a_i b_i.\) (3.14)

\(n\) 分量的向量（即定义在 \(\mathbb{R}^n\) 中）也具有几何解释。可以证明：

\(\vec{\mathbf{a}}^T\vec{\mathbf{b}} = |\mathbf{a}| \cdot |\mathbf{b}| \cdot \cos(\alpha),\) (3.15)

其中 \(\alpha\) 是向量 \(\mathbf{a}\) 和 \(\mathbf{b}\) 之间的夹角，\(|\cdot|\) 表示欧几里得范数：

\(|a| = \sqrt{a_1^2 + \cdots + a_n^2}.\) (3.16)

![](img/b600ed831cda07dfedb629b85747f559_109_0.png)

图 3.3 向量加法和减法的几何解释。

或者，设 A 和 B 分别为 \(n \times m\) 和 \(m \times p\) 维矩阵。乘积 C = A·B 是一个 \(n \times p\) 维矩阵，其元素定义为：

```
$c_{i,j} = a_{i,1} \cdot b_{1,j} + a_{i,2} \cdot b_{2,j} + \cdots + a_{i,m} \cdot b_{m,j} = \sum_{k=1}^{m} a_{i,k} \cdot b_{k,j}.$
```

在这种情况下，A 的列数（即 m）必须与 B 的行数相同。元素 $c_{i,j}$ 对应于 A 的第 i 行与 B 的第 j 列之间的点积（它们显然都是向量）。例如：

```
$$\mathbf{A}^T \mathbf{A} = \begin{bmatrix} 3 & 1 \\ 4 & 8 \\ 2 & 5 \end{bmatrix} \cdot \begin{bmatrix} 3 & 4 & 2 \\ 1 & 8 & 5 \end{bmatrix} = \begin{bmatrix} 10 & 20 & 11 \\ 20 & 80 & 48 \\ 11 & 48 & 29 \end{bmatrix},$$
```

这是一个对称矩阵，因为它与其转置相同。

向量也可以被视为点。从几何上看，将两个向量 u 和 v 相加可以理解为创建一个新向量，其终点是 u 和 v 的“连接”结果，如图 3.3(a) 所示。因此，从 u 的终点开始并以 v 的终点结束的向量是向量 v - u，如 (b) 所示。

最后，一个二维向量可以通过乘以下列“旋转”矩阵来逆时针旋转 \(\alpha\) 度（或弧度）：

```
$$\mathbf{R} = \begin{bmatrix} \cos(\alpha) & -\sin(\alpha) \\ \sin(\alpha) & \cos(\alpha) \end{bmatrix}, \quad (3.17)$$
```

如图 3.4 所示，其中 u 是列向量（在大多数数学文本中，向量表示为列向量）。

![](img/b600ed831cda07dfedb629b85747f559_110_0.png)

### 列表 3.1 通过 Python 的 time 模块测量执行时间。

```
import time
t = time.time()
# execute some code here
elapsed_time = time.time() - t
print(elapsed_time)
```

## 3.2 计算时间复杂度

算法的计算时间复杂度是衡量解决一个问题所需时间或操作次数的理论指标（列表 3.1 展示了通过 Python 的 time 模块在实践中测量执行时间的简单方法）。它通过分析输入大小的函数（设为 T）来确定，该函数量化了特定实例的操作次数。在计算机科学中，算法的效率通常通过考察当问题规模非常大时 T 的表现来研究。此外，关键因素是 T 随输入大小趋于无穷大而增长的速率。以下小节将解释这些思想以及通常用于表征计算时间复杂度的数学记法。最后，虽然问题的规模可能取决于多个因素，但在本入门书中，我们将分析解决那些规模仅由一个因素决定的问题的算法的计算时间复杂度。因此，所涵盖算法的运行成本将由一个参数的函数 T(n) 决定，其中 n 通常表示问题的规模。

![](img/b600ed831cda07dfedb629b85747f559_111_0.png)

图 3.5 最高阶项决定函数的增长阶。对于 \( T(n) = 0.5n^2 + 20000n + 50000 \)，阶为二次，因为当 \( n\) 取较大值时，项 \( 0.5n^2 \) 明显占主导地位（即使将低阶项相加也是如此）。

### 3.2.1 函数的增长阶

量化算法运行时间的函数 \( T(n) \) 可能包含多个加法项，这些项对给定输入的值贡献不同。例如，设 \( T(n) = 0.5n^2 + 20000n + 50000 \)。对于适中的 \( n\) 值，所有项对于 \( T(n)\) 的量级都相关。然而，随着 \( n\) 的增加，主导项（\( 0.5n^2\)）对函数增长的影响显著大于其他两项（即使合并也是如此）。因此，函数的 **增长阶** 由其最高阶项表征。图 3.5 显示了 \( 0.5n^2\) 与 \( 20000n + 50000\) 共同构成的图。对于大输入，显然二次项占主导地位，因此表征了 \( T(n)\) 的增长率。多项式的系数被选择是为了说明它们在确定函数增长率方面不起重要作用。

图 3.6 绘制了计算复杂度中经常出现的几种增长阶。在考虑较大的 \( n\) 值时，它们可以按以下顺序排列：

\( 1 < \log n < n < n \log n < n^2 < n^3 < 2^n < n! \),



![](img/b600ed831cda07dfedb629b85747f559_112_0.png)

图 3.6 计算复杂度中通常使用的增长阶。

非正式地，若 $f(n) < g(n)$ 当：

$$\lim_{n \to +\infty} \frac{f(n)}{g(n)} = 0.$$

前述增长阶（从左到右）分别称为“常数”、“对数”、“线性”、“n-log-n”、“平方”、“立方”、“指数”和“阶乘”。

由于图 3.6 中 Y 轴的刻度为对数尺度，增长阶之间的差异可能看起来比实际小得多（相邻刻度之间的差异意味着算法慢/快 16 倍）。表 3.1 给出了这些函数的具体数值，其中指数或阶乘函数的快速增长率显而易见。无法由多项式时间算法求解的问题通常被认为是难解的，因为即使是中等规模的问题，这些方法也需要太长时间才能终止。相比之下，可在多项式时间内求解的问题被视为可处理的。然而，可处理问题与难解问题之间的界限可能很微妙。如果算法的运行时间由次数较大的多项式阶描述，在实践中可能需要太长时间才能获得解，或使其中间结果变得有用。

| n | log₂ n | n | n log₂ n | n² | n³ | 2ⁿ | n! |
|---|---|---|---|---|---|---|---|
| 1 | 0 | 1 | 0 | 1 | 1 | 2 | 1 |
| 2 | 1 | 2 | 2 | 4 | 8 | 4 | 2 |
| 4 | 2 | 4 | 8 | 16 | 64 | 16 | 24 |
| 8 | 3 | 8 | 24 | 64 | 512 | 256 | 40320 |
| 16 | 4 | 16 | 64 | 256 | 4096 | 65536 | 2.09 · 10¹³ |
| 32 | 5 | 32 | 160 | 1024 | 32768 | 4294967296 | 2.63 · 10³⁵ |

### 3.2.2 渐近记号

目前为止提到的增长阶的一个重要细节是缺乏常数乘数项。类似于低阶项，这些项被省略是因为在确定大输入的计算效率时，它们不如实际的增长阶相关。此外，没有必要费力精确指定算法的效率，因为其运行时间取决于众多因素，包括计算机硬件、编程语言、编译器或解释器等。因此，在实践中，假设执行一条基本指令只需常数时间即可，其具体值无关紧要。

算法和问题的理论分析依赖于一种称为“渐近记号”的记法，它允许我们在处理任意大输入时丢弃低阶项和乘数常数。特别是，渐近记号提供了集合的定义，我们可以使用这些集合来指定“渐近界”。

Big-O 记号定义如下集合：

$$\mathcal{O}(g(n)) = \{ f(n) : \exists c > 0 \text{ and } n_0 > 0 / 0 \le f(n) \le c \cdot g(n), \forall n \ge n_0 \}.$$

若函数 \(f(n)\) 属于该集合，则 \(g(n)\) 将是 \(f(n)\) 的一个 **渐近上界**。这意味着 \(g(n)\) 将大于 \(f(n)\)，但定义仅要求此性质在从某点 \(n_0 > 0\) 到无穷大的区间上成立，此外我们还可以将 \(g(n)\) 乘以一个足够大的正常数 \(c\)。图 3.7(a) 以图形方式说明了这一思想。若 \(g(n)\) 是 \(f(n)\) 的渐近上界，则必须存在一个正常数 \(c\) 使得 \(cg(n) \ge f(n)$，但

$f(n) \in \mathcal{O}(g(n))$

![](img/b600ed831cda07dfedb629b85747f559_114_0.png)

$f(n) \in \Omega(g(n))$

![](img/b600ed831cda07dfedb629b85747f559_114_1.png)

$f(n) \in \Theta(g(n))$

![](img/b600ed831cda07dfedb629b85747f559_114_2.png)

图 3.7 计算复杂度渐近记号定义的图形说明。

从某个正值 \( n_0 \) 到无穷大（\( n < n_0 \) 时的情况无关紧要）。要证明某函数属于 \( \mathcal{O}(g(n)) \)，只需展示存在一对常数 \( c \) 和 \( n_0 \) 满足定义即可，因为它们不是唯一的。例如，若定义对某个特定的 \( c \) 和 \( n_0 \) 成立，则对更大的 \( c \) 和 \( n_0 \) 值也成立。就此而言，无需提供满足定义 \( \mathcal{O} \) 的最小 \( c \) 和 \( n_0 \) 值（这也适用于下文提到的记法）。

算法通常按其在 **最坏情况** 下的效率进行比较，最坏情况对应于所有规模相同的问题实例中，算法将需要更多资源（时间、存储等）的那个实例。由于 Big-O 记号指定渐近上界，它可以用于保证某个特定算法在大输入下，即使在最坏情形下也最多需要一定量的资源。例如，对 \( n \) 个元素的列表或数组进行排序的快速排序算法（参见第 6.2.2 节）的运行时间通常属于 \( \mathcal{O}(n^2) \)，因为在最坏情况下需要进行约 \( n^2 \) 次比较。然而，快速排序在最佳和平均情况下可以运行得更快（\( n \log n \) 时间）。

相比之下，Big-Omega 记号定义 **渐近下界**

$$\Omega(g(n)) = \{ f(n) : \exists c > 0 \text{ and } n_0 > 0 / 0 \le c \cdot g(n) \le f(n), \forall n \ge n_0 \}.$$

图 3.7(b) 以图形方式说明了这一思想。Big-Omega 记号用于指定求解问题所需资源的下界，无论应用哪种算法。例如，可以理论上证明，任何能够对 \( n \) 个实数列表进行排序的算法在最坏情况下都需要 \( \Omega(n \log n) \) 次比较。

最后，Big-Theta 记号定义 **渐近紧确界**：

$$\Theta(g(n)) = \{ f(n) : \exists c_1 > 0, c_2 > 0, \text{ and } n_0 > 0 / 0 \le c_1 g(n) \le f(n) \le c_2 g(n), \forall n \ge n_0 \}.$$

若 \( f(n) \in \Theta(g(n)) \)，则 \( f(n) \) 和 \( g(n) \) 将具有相同的增长阶。因此，通过选择两个适当的常数 \( c_1 \) 和 \( c_2 \)，\( g(n) \) 将同时是 \( f(n) \) 的渐近上界和下界，如图 3.7(c) 所示。换句话说，\( f(n) \in \mathcal{O}(g(n)) \) 且 \( f(n) \in \Omega(g(n)) \)。例如，对 \( n \) 个元素的列表或数组进行排序的归并排序算法始终需要（在最佳和最坏情况下）约 \( n \log n \) 次比较。因此，我们说其运行时间属于 \( \Theta(n \log n) \)。

在指定渐近界时，函数 \(g(n)\) 中的常数和低阶项会被舍去。例如，虽然 \(3n^2 + 10n \in O(5n^2 + 20n)\) 成立，但只需指示 \(3n^2 + 10n \in O(n^2)\) 即可，因为这些记法表示增长阶。就此而言，读者可能已注意到在描述函数阶时对数的底数缺失。其原因是，不同底数的两个对数之差是一个常数乘数项。设 \(\rho\) 表示某个渐近界，\(a\) 和 \(b\) 为两个对数底数。以下恒等式表明，所有对数无论其底数如何都具有相同的阶：

$$\rho(\log_a g(n)) = \rho\left(\frac{\log_b g(n)}{\log_b a}\right) = \rho\left(\frac{1}{\log_b a}\log_b g(n)\right) = \rho(\log_b g(n)) .$$

因此，在指示其增长阶时，不指定对数的底数。

最后，我们还可以使用极限来确定函数的阶，基于以下将它们与渐近界定义相关联的等价语句：

$$f(n) \in \mathcal{O}(g(n)) \Leftrightarrow \lim_{n \to \infty} \frac{f(n)}{g(n)} < \infty \text{（常数或零），}$$
$$f(n) \in \Omega(g(n)) \Leftrightarrow \lim_{n \to \infty} \frac{f(n)}{g(n)} > 0 \text{（常数 } > 0 \text{，或无穷大），}$$
$$f(n) \in \Theta(g(n)) \Leftrightarrow \lim_{n \to \infty} \frac{f(n)}{g(n)} = \text{常数} > 0.$$

## 3.3 递推关系

递归算法的运行时间或执行的操作数量通过递推关系（或简称“递推”）来指定，这是一个递归数学函数，记为 \(T\)，用于描述其计算成本。考虑清单 1.1 中用于求前 \(n\) 个正整数之和的代码。首先，其需要执行的操作数量显然取决于输入参数 \(n\)。因此，\(T\) 将是 \(n\) 的函数。

在基例中（当 \(n = 1\) 时），该方法执行图 3.8 所示的基本操作。在执行指令之前，程序需要存储低级信息（例如，关于参数，或



def sum_first_naturals(n):
    if n == 1:
        return 1
    else:
        return sum_first_naturals(n - 1) + n

图 3.8 基本情况下 Listing 1.1 中函数执行的操作序列。

the return address). 假设这需要 \(a_0\) 个计算时间单位，其中 \(a_0\) 是一个简单常数。下一个基本操作是求解条件，耗时 \(a_1\) 个时间单位。由于结果为 True，下一个操作是跳转到方法的第三行，需要 \(a_2\) 个时间单位。最后，方法在最后一步可以返回值 1，需要 \(a_3\) 个时间单位。总计，当 \(n = 1\) 时，该方法需要 \(a = a_0 + a_1 + a_2 + a_3\) 个时间单位。因此，我们可以定义 \(T(1) = a\)。\(a\) 的精确值与该方法的渐近计算复杂度无关。重要的是，\(a\) 是一个不依赖于 \(n\) 的常数量。

或者，图 3.9 显示了递归情况（当 \(n > 1\)）下执行的操作。令 \(b = \sum_{i=0}^5 b_i\) 为执行基本操作（存储低级信息、求解条件、跳转到递归情况、从 \(n\) 减去一个单位、将 \(n\) 加到递归调用的输出上、并返回结果）所需的总计算时间，这也是一个与渐近计算复杂度无关精确值的常数。除了 \(b\) 之外，我们还需要考虑递归调用所需的时间。由于它解决了一个大小为 \(n - 1\) 的完整问题，我们可以将其定义为 \(T(n - 1)\)。总体而言，递归关系 \(T(n)\) 可指定如下：

b0
b1
b2
b3
T(n-1)
b1
b5

图 3.9 递归情况下 Listing 1.1 中函数执行的操作序列。

is also a constant whose exact value is irrelevant regarding asymptotic computational complexity. In addition to \( b \), we need to consider the time required by the recursive call. Since it solves a full problem of size \( n - 1 \), we can define it as \( T(n - 1) \). Altogether, the recurrence relation \( T(n) \) can be specified as follows:

\[ T(n) = \begin{cases} a & \text{当 } n = 1, \\ T(n-1) + b & \text{当 } n > 1, \end{cases} \quad (3.18) \]

例如，\( T(3) = T(2) + b = T(1) + b + b = a + 2b \)。

虽然 \( T \) 正确描述了算法的计算成本，但由于它是递归的，要弄清楚其增长阶并不容易。因此，分析的下一步是将函数转换为等价的非递归形式。这个过程被称为“求解”递归关系。在本例中，不难看出 \( T(n) \) 是 \( n \) 的线性函数：

\[ T(n) = b(n - 1) + a = bn - b + a \in \Theta(n). \]

下一节将介绍求解常见递归关系的方法。

此外，在这本入门教材中，我们将简化递归关系以便于分析。请参考清单 2.9 中的代码。其关联的运行时成本函数可定义为：

\[ T(n) = \begin{cases} a & \text{当 } n = 1, \\ T(\frac{n}{2}) + b & \text{当 } n > 1 \text{ 且 } n \text{ 为偶数,} \\ T(\lfloor \frac{n}{2} \rfloor) + c & \text{当 } n > 1 \text{ 且 } n \text{ 为奇数.} \end{cases} \quad (3.19) \]

这个递归关系难以分析，原因有二。一方面，它包含不止一个递归情况。另一方面，虽然可以使用向下取整函数，但这涉及技术细节并需要更复杂的数学（例如，不等式）。此外，将奇偶情况分开并处理更精细的递归所带来的额外复杂性，对于函数的增长阶来说是不必要的。由于该算法基于在奇数情况下求解（大约）一半大小的子问题，我们可以改用以下递归关系：

\[ T(n) = \begin{cases} a & \text{当 } n = 1, \\ T(\frac{n}{2}) + b & \text{当 } n > 1. \end{cases} \quad (3.20) \]

使用此函数相当于利用 (3.19) 并假设问题的大小 ($n$) 将是 2 的幂，可以任意大。

因此，在本书中，我们将只涵盖具有一个递归情况的递归关系，这些关系不会涉及向下取整或向上取整函数。这将使我们能够确定递归关系的精确非递归定义，其增长阶可以由紧 $\Theta$ 渐近界来表征。

### 3.3.1 展开法

展开法，也称为“迭代”或“回代”方法，主要用于求解递归情况中只包含一次对递归函数引用的递归关系（在某些情况下，它也可应用于递归函数在递归定义中出现多次的递归关系）。其思想是逐步简化递归关系，直到在第 $i$ 个阶段注意到一个一般模式。随后，通过假设在第 $i$ 步到达基本情况，函数可以取具体值。以下示例说明了该过程。最后，第 10.2.1 节说明了一种相关的可视方法，称为“树方法”。

#### 3.3.1.1 常见递归关系

考虑在 (3.18) 中定义的函数。其递归情况：

\[ T(n) = T(n-1) + b \quad (3.21) \]

可以反复应用（对较小的参数），以“展开”右侧的 $T$ 项。例如，$T(n-1) = T(n-2) + b$，我们所做的只是在 (3.21) 中将 $n$ 替换为 $(n-1)$。因此，我们得到：

\[ T(n) = \underbrace{T(n-2) + b}_{T(n-1)} + b = T(n-2) + 2b, \]

其中方括号内的表达式是 $T(n-1)$ 的展开。该思想可以再次应用，展开 $T(n-2)$，即 $T(n-3)+b$。因此，在第三步我们得到：

\[ T(n) = \underbrace{[T(n-3) + b] + 2b}_{T(n-2)} = T(n-3) + 3b. \]

- 写下递归关系的递归情况。
- 多次展开右侧的递归项（T），直到检测到第 $i$ 步的一般模式。
- 确定使我们能够到达基本情况的 $i$ 值。
- 在一般模式中替换 $i$。

图 3.10 展开法总结。

经过多次这样的展开，我们应该能够检测到对应于第 $i$ 步的一般模式。对于此函数，它是：

\[ T(n) = T(n-i) + ib. \quad (3.22) \]

最后，对于某个 $i$ 值，该过程将到达基本情况。对于函数 (3.18)，它定义于 \(T(1)\)。因此，当 \(n-i = 1\) 时，或者等价地，当 \(i = n-1\) 时，项 \(T(n-i)\) 将对应于基本情况。将此结果代入 (3.22) 使我们能够从公式中消除变量 \(i\)，并提供 \(T(n)\) 的完整非递归定义：

\[ T(n) = T(1) + (n-1)b = a + (n-1)b = bn - b + a \in \Theta(n). \]

因此，清单 1.1 相对于 \(n\) 以线性时间运行。

图 3.10 展示了展开法的总结，我们将现在将其应用于其他常见递归关系。考虑在 (3.20) 中定义的函数。展开过程如下：

```
T(n) = T(n/2) + b (step 1)
= [T(n/4) + b] + b = T(n/4) + 2b (step 2)
= [T(n/8) + b] + 2b = T(n/8) + 3b (step 3)
= [T(n/16) + b] + 3b = T(n/16) + 4b (step 4)
:
```

其中，第 \(i\) 步的递归关系一般模式为：

\[ T(n) = T(n/2^i) + ib. \quad (3.23) \]





基本情况 \( T(1) \) 在 \( n/2^i = 1 \) 时达到。因此，它发生在 \( n = 2^i \) 时，或等价地，当 \( i = \log_2 n \) 时。将 (3.23) 代入，我们得到：

```
\( T(n) = T(1) + b \log_2 n = a + b \log_2 n \in \Theta(\log n). \)
```

由于增长阶是对数的，清单 2.9 比清单 1.1 更快，后者的阶是线性的。这很直观，因为前者通过将问题大小除以二来分解原始问题，而后者基于将问题大小减一。因此，清单 2.9 需要更少的递归函数调用才能达到基本情况。

关于源于将问题大小除以整数常数 \( k \ge 2 \) 的递推关系的一个微妙细节是，它们不应只包含针对 \( n = 0 \) 的单一基本情况。从数学角度来看，它永远不会被达到，我们也无法在方法的第三步中找到 \( i \) 的值。陷阱在于 \( T(n) \) 的参数必须是整数。因此，\( T(n/k) \) 中的分数实际上对应于整数除法。请注意，在达到 \( T(1) \) 之后，下一次展开将对应于 \( T(0) \) 而不是 \( T(1/k) \)。因此，对于这些递推关系，我们应包含一个额外的基本情况，通常是 \( n = 1 \)，以便正确应用该方法。

在前面的示例中，检测展开过程第 \( i \) 阶段的一般递归模式相当直接。对于接下来的递推关系，这一步稍微复杂一些，因为它将涉及计算第 3.1.4 节中呈现的那类求和。

考虑以下递推关系：

```
\( T(n) = \begin{cases} a & \text{if } n = 0, \\ T(n-1) + bn + c & \text{if } n > 0. \end{cases} \quad (3.24) \)
```

展开过程是：

```
T(n) = T(n-1) + bn + c
   = [T(n-2) + b(n-1) + c] + bn + c
   = T(n-2) + 2bn - b + 2c
   = [T(n-3) + b(n-2) + c] + 2bn - b + 2c
   = T(n-3) + 3bn - b(1 + 2) + 3c
   = [T(n - 4) + b(n - 3) + c] + 3bn - b(1 + 2) + 3c
   = T(n - 4) + 4bn - b(1 + 2 + 3) + 4c
\vdots
= T(n - i) + ibn - b(1 + 2 + 3 + \cdots + (i - 1)) + ic,
```

其中，方括号表示涉及 \( T \) 的项的特定展开。此外，最后一步包含一般递归模式，可以写成：

\( T(n) = T(n - i) + ibn - b \sum_{j=1}^{i-1} j + ic = T(n - i) + ibn - b \frac{(i-1)i}{2} + ic. \) (3.25)

在第 \( i \) 阶段模式中使用求和时，有两个常见的误解：(1) 将 \( i \) 用作求和的索引变量，以及 (2) 将 \( n \) 选为其上限。需要注意的是，\( i - 1 \) 是求和的上限，这意味着求和的索引不能是 \( i \)。

最后，当 \( i = n \) 时达到基本情况 \( T(0) \)。因此，将 (3.25) 代入可得：

\( T(n) = bn^2 - \frac{b}{2}n(n-1) + cn + a = \frac{b}{2}n^2 + \left(c + \frac{b}{2}\right)n + a \in \Theta(n^2), \)

这是一个二次多项式。

下一个递推关系出现在分治算法中，例如归并排序（参见第 6 章）：

\( T(n) = \begin{cases} a & \text{if } n = 1, \\ 2T(n/2) + bn + c & \text{if } n > 1. \end{cases} \) (3.26)

展开过程是：

```
T(n) \quad = 2T(n/2) + bn + c
= 2[2T(n/4) + bn/2 + c] + bn + c
= 4T(n/4) + 2bn + 2c + c
= 4[2T(n/8) + bn/4 + c] + 2bn + 2c + c
= 8T(n/8) + 3bn + 4c + 2c + c
= 8[2T(n/16) + bn/8 + c] + 3bn + 4c + 2c + c
= 16T(n/16) + 4bn + 8c + 4c + 2c + c
\vdots
= 2^i T(n/2^i) + ibn + c(1 + 2 + 4 + \dots + 2^{i-1})
```

同样，方括号表示涉及 T 的项的展开。在这种情况下，它们尤其有用，因为每个展开项都需要乘以二。建议学生一般都使用它们，因为省略它们是错误的常见来源。

在这种情况下，递归模式包含一个等比数列的部分和。

\(T(n) = 2^i T(n/2^i) + ibn + c \sum_{j=0}^{i-1} 2^j = 2^i T(n/2^i) + ibn + c(2^i - 1). \quad (3.27)\)

最后，当 \(n/2^i = 1\) 时我们达到基本情况 \(T(1)\)，这意味着 \(i = \log_2 n\)。因此，将 (3.27) 代入可得：

\(T(n) = nT(1) + bn \log_2 n + c(n - 1) = bn \log_2 n + n(a + c) - c \in \Theta(n \log n),\)

其最高阶项是 \(bn \log_2 n\)。

#### 3.3.1.2 主定理

主定理是一种可用作快速配方的结果，用于确定基于分治设计策略的算法的计算时间复杂度。特别是，它可以应用于以下形式的递推关系：

\(T(n) = \begin{cases} c & \text{if } n = 1, \\ aT(n/b) + f(n) & \text{if } n > 1, \end{cases}\)

其中 \(a \ge 1\)，\(b > 1\)，\(c \ge 0\)，且 \(f\) 是一个渐近正函数。因此，这些算法求解 \(a\) 个子问题，其大小等于原始问题大小除以 \(b\)。此外，对子解的进一步处理或组合需要 \(f(n)\) 次操作。根据项 \(aT(n/b)\) 和 \(f(n)\) 对算法运行时间成本的相对贡献，主定理在其最一般的定义中指出，可以在以下三种情况下确定 \(T\) 的渐近紧确界：

- 1. 如果对于某个常数 \( \epsilon > 0 \)，\( f(n) = \mathcal{O}(n^{\log_b a - \epsilon}) \)，则：

  \( T(n) \in \Theta(n^{\log_b a}). \)

- 2. 如果 \( f(n) = \Theta(n^{\log_b a} (\log n)^k) \)，其中 \( k \ge 0 \)，则：

  \( T(n) \in \Theta(n^{\log_b a} (\log n)^{k+1}). \)

- 3. 如果 \( f(n) = \Omega(n^{\log_b a + \epsilon}) \) 且 \( \epsilon > 0 \)，并且 \( f(n) \) 满足正则性条件（对于某个常数 \( d < 1 \) 和所有足够大的 \( n \)，\( af(n/b) \le df(n) \)），则：

  \( T(n) \in \Theta(f(n)). \)

例如，对于

\( T(n) = \begin{cases} 1 & \text{if } n = 1, \\ T(n/2) + 2^n & \text{if } n > 1, \end{cases} \)

可以找到一个 \( \epsilon > 0 \)，使得 \( f(n) = 2^n \) 的阶大于 \( n^{\log_2 1 + \epsilon} = n^\epsilon \) 的阶。确实，在这个示例中，任何 \( \epsilon > 0 \) 的值都是有效的，因为 \( 2^n \) 的指数阶始终大于多项式的阶。因此，这个递推关系属于主定理的第三种情况，这意味着 \( T(n) \in \Theta(2^n) \)。

当 \( f(n) \) 是次数为 \( k \) 的多项式时，我们可以应用主定理的以下更简单版本：

\( T(n) \in \begin{cases} \Theta(n^k) & \text{if } \frac{a}{b^k} < 1 \\ \Theta(n^k \log n) & \text{if } \frac{a}{b^k} = 1 \\ \Theta(n^{\log_b a}) & \text{if } \frac{a}{b^k} > 1 \end{cases} \) (3.28)

该结果可以通过展开方法推导。考虑以下递推关系：

\( T(n) = \begin{cases} c & \text{if } n = 1, \\ aT(n/b) + dn^k & \text{if } n > 1, \end{cases} \) (3.29)

其中 \( a \ge 1 \)，\( b > 1 \)，\( c \ge 0 \)，且 \( d \ge 0 \)。展开过程是：

```
T(n) = aT(n/b) + dn^k
= a [aT(n/b^2) + d(n/b)^k] + dn^k
= a^2 T(n/b^2) + dn^k (1 + a/b^k)
= a^2 [aT(n/b^3) + d(n/b^2)^k] + dn^k (1 + a/b^k)
= a^3 T(n/b^3) + dn^k (1 + a/b^k + a^2/b^{2k})
\vdots
= a^i T(\frac{n}{b^i}) + dn^k \sum_{j=0}^{i-1} (\frac{a}{b^k})^j.
```

基本情况是 \( T(1) = c \)，在 \( i = \log_b n \) 时达到。代入可得：

\( T(n) = c a^{\log_b n} + dn^k \sum_{j=0}^{\log_b n - 1} (\frac{a}{b^k})^j = cn^{\log_b a} + dn^k \sum_{j=0}^{\log_b n - 1} (\frac{a}{b^k})^j, \)

根据 \( a \)、\( b \) 和 \( k \) 的值，存在三种情况：

- 1. 如果 \( a < b^k \)，则 \( \sum_{j=0}^{\log_b n - 1} (a/b^k)^j \) 将是一个常数项（它不能是无穷大）。请注意，无穷求和 \( \sum_{i=0}^{\infty} r^i = 1/(1-r) \) 在 \( r < 1 \) 时是一个常数（即，它不发散）。因此，在这种情况下：

  \( T(n) = c n^{\log_b a} + dKn^k, \)

  对于某个常数 \( K \)。此外，由于 \( a < b^k \) 意味着 \( \log_b a < k \)，最高阶项是 \( n^k \)。因此，

  \( T(n) \in \Theta(n^k). \)

- 2. 如果 \( a = b^k \)，则 \( T(n) = cn^k + dn^k \sum_{j=0}^{\log_b n - 1} 1 = cn^k + dn^k \log_b n \)，这意味着

  \( T(n) \in \Theta(n^k \log n). \)





3. 如果 $a > b^k$，则求解等比级数：

```
T(n) = cn^{\log_b a} + dn^k \frac{(\frac{n}{b^k})^{\log_b a} - 1}{(\frac{n}{b^k}) - 1}
= cn^{\log_b a} + dn^k \frac{n^{\log_b a} - 1}{n - 1}
= (c + \frac{d}{K}) n^{\log_b a} - \frac{d}{K} n^k,
```

其中 $K = a/b^k - 1$ 是常数。最后，由于 $a > b^k$ 意味着 $\log_b a > k$，我们有：

```
T(n) \in \Theta(n^{\log_b a}).
```

#### 3.3.1.3 更多示例

能够捕获清单 1.2 和 2.4 运行时间的递推关系可为：

```
T(n) = \begin{cases} 1 & \text{if } n = 1, \\ 2T(n/2) + 1 & \text{if } n > 1, \end{cases} \quad (3.30)
```

此处我们假设乘法常数等于 1，且子问题的大小正好是原问题大小的一半。递推关系中的 $T(n/2)$ 出现两次，因为算法在递归情况下需要调用自身两次，每次调用的参数不同。此外，它加上常数 1，因为子问题的结果需要被相加并由方法返回。最后，为简单起见，我们无需为 $n = 2$ 指定基例。这些假设不会影响运行时间的增长阶。

该递推关系可通过展开法求解，如下所示：

```
T(n) = 2T(n/2) + 1
= 2[2T(n/4) + 1] + 1 = 4T(n/4) + 2 + 1
= 4[2T(n/8) + 1] + 2 + 1 = 8T(n/8) + 4 + 2 + 1
= 8[2T(n/16) + 1] + 4 + 2 + 1 = 16T(n/16) + 8 + 4 + 2 + 1
\vdots
= 2^i T(n/2^i) + \sum_{j=0}^{i-1} 2^j = 2^i T(n/2^i) + 2^i - 1.
```

当 \( n = 2^i \) 时出现基例 \( T(1) = 1 \)。代入可得：

\( T(n) = n + n - 1 = 2n - 1 \in \Theta(n), \)

其中 \( T(n) \) 是 $n$ 的线性函数。自然，此结果与主定理（参见 (3.28)）一致，因为该递推关系是 (3.29) 的特例，其中 $a = 2$、$b = 2$ 且 $k = 0$。因此，$T(n) \in \Theta(2^{2 \log n}) = \Theta(n)$。

考虑清单 1.5 中的函数。前两种方法通过将问题大小减少一个单位来分解问题。因此，相关的递推关系可能为：

\( T(n) = \begin{cases} 1 & \text{if } n = 1, \\ T(n-1) + 1 & \text{if } n > 1, \end{cases} \)

这是 (3.21) 的特例，其中 $T(n) \in \Theta(n)$。相反，第三种方法将原问题分解为两个大小各为一半的子问题，其中子解无需进一步处理。因此，相应的递推关系可与 (3.30) 中的相同。

最后，我们将研究清单 2.2 和 2.3 的计算时间复杂度。相关的递推关系（忽略乘法常数）为：

\( T(n) = \begin{cases} 1 & \text{if } n < 10, \\ T(n/10) + 1 & \text{if } n \ge 10. \end{cases} \) (3.31)

它与之前的递推关系不同，因为基例定义在一个区间上。尽管如此，通过假设输入将是 10 的幂，我们可以使用递推关系的替代定义：

\( T(n) = \begin{cases} 1 & \text{if } n = 1, \\ T(n/10) + 1 & \text{if } n > 1. \end{cases} \) (3.32)

当 $n = 10^p$（且 $p \ge 0$）时，两个函数等价。

第二个递推关系是 (3.29) 的特例，其中 $a = 1$、$b = 10$ 且 $k = 0$。因此，主定理表明其复杂度为对数级，因为 $T(n) \in \Theta(n^k \log n) = \Theta(\log n)$。

我们可以通过展开法得到此结果，如下所示：

```
T(n) = T(n/10) + 1
   = [T(n/100) + 1] + 1 = T(n/10^2) + 2
   = [T(n/1000) + 1] + 2 = T(n/10^3) + 3
   = [T(n/10000) + 1] + 3 = T(n/10^4) + 4
   :
   = T(n/10^i) + i.
```

当 $n/10^i = 1$ 时得到基例，换句话说，当 $i = \log_{10} n$ 时。代入可得：

```
T(n) = T(1) + log10 n = 1 + log10 n ∈ Θ(log n).
```

### 3.3.2 求解差分方程的通用方法

展开法对于在递归定义中递归函数仅出现一次的递推关系求解很有效。本节描述了一种强大的方法，本书将其称为“求解差分方程的通用方法”，该方法允许我们求解可能“多次调用”自身的递推关系。特别是，该方法可用于求解以下形式的递推关系：

```
T(n) = \underbrace{-a_1 T(n-1) - \dots - a_k T(n-k)}_{T \text{ difference terms}} + \underbrace{P_1^d(n)b_1^n + \dots + P_{d'}^{d'}(n)b_{d'}^n}_{\text{polynomial} \times \text{exponential terms}}, \quad (3.33)
```

其中 $a_i$ 和 $b_i$ 是常数，$P_{d_i}(n)$ 是 $n$ 的次数为 $d_i$ 的多项式。涉及 $T$ 的项可能在定义的右侧出现多次。此外，它们的参数必然是 $n$ 减去某个整数常数。因此，这些递推关系也被称为“差分方程”。在本书中，我们将这些涉及 $T$ 的项称为“T 差分”项，以强调参数不能采用 $n/b$ 的形式，其中 $b$ 是常数（如果出现这些项，则需要转换递推关系）。此外，定义的右侧可能包含多个由多项式乘以输入 $n$ 的幂（即指数项）组成的项。

与其直接提供通用程序，不如在以下子节中逐步解释该方法，从简单的递推关系开始，并随着复杂度增加引入新元素。

#### 3.3.2.1 齐次递推关系与不同根

齐次递推关系仅包含 $T$ 差分项：

$T(n) = -a_1 T(n-1) - \dots - a_k T(n-k)$。

求解它们的第一步是将每一项移到定义的左侧：

$T(n) + a_1 T(n-1) + \dots + a_k T(n-k) = 0$。

随后，通过对 $z = 0, \dots, k$ 应用变换 $x^{k-z} = T(n-z)$ 来定义其相关的**特征多项式**：

$x^k + a_1 x^{k-1} + \dots + a_{k-1} x + a_k$。

我们所做的只是将 $T(n)$ 替换为 $x^k$，将 $T(n-1)$ 替换为 $x^{k-1}$，依此类推。与参数最小的 $T$ 差分项相关的系数 $(a_k)$ 将是多项式的常数项。下一步是求解特征多项式的 $k$ 个根。如果 $r_i$ 是其第 $i$ 个根，则它可以表示为因式分解形式：

$(x - r_1)(x - r_2) \dots (x - r_k)$。

如果所有根都不同，则 $T$ 的非递归表达式为：

$T(n) = C_1 r_1^n + \dots + C_k r_k^n$。 (3.34)

最后，常数的值将取决于 $T$ 的基例，并通过求解含有 $k$ 个未知变量（常数 $C_i$）的 $k$ 个线性方程组来确定。我们需要找到 $T$ 的 $k$ 个初始值（小 $n$ 值的基例）来构建这 $k$ 个方程。

以下示例说明了将该方法应用于在 (1.2) 中定义并在清单 1.3 中编码的基本斐波那契函数。它可以重写为：

$T(n) = \begin{cases} 0 & \text{if } n=0, \\ 1 & \text{if } n=1, \\ T(n-1) + T(n-2) & \text{if } n>1, \end{cases}$ (3.35)

此处我们包含了一个额外的 $n=0$ 基例，这将很快有所帮助。第一步是将每个 $T$ 差分项写在递归恒等式的左侧：

$T(n) - T(n-1) - T(n-2) = 0$。

由于右侧为 0，这是一个齐次递推关系。然后我们构建特征多项式：

$$x^2 - x - 1.$$

这个二次函数的根为：

$$r_1 = \frac{1 + \sqrt{5}}{2}, \quad \text{and} \quad r_2 = \frac{1 - \sqrt{5}}{2},$$

它们不同。因此，我们可以将递推关系非递归地表示为：

$$T(n) = C_1 r_1^n + C_2 r_2^n = C_1 \left( \frac{1 + \sqrt{5}}{2} \right)^n + C_2 \left( \frac{1 - \sqrt{5}}{2} \right)^n . \quad (3.36)$$

最后一步是通过求解线性方程组来确定常数 $C_i$ 的值。每个方程通过为对应于基例的 $n$ 选择一个小值并将其代入 (3.36) 来形成。最简单的方程在 $n = 0$ 时得到，这就是我们在 (3.35) 中考虑 $n = 0$ 基例的原因。对于第二个方程，我们可以使用 $n = 1$。这提供了以下线性方程组：

$$
\begin{cases} 
C_1 + C_2 = 0 = T(0) \\ 
\left( \frac{1+\sqrt{5}}{2} \right) C_1 + \left( \frac{1-\sqrt{5}}{2} \right) C_2 = 1 = T(1) 
\end{cases}
$$

解为：

$$C_1 = \frac{1}{\sqrt{5}}, \quad \text{and} \quad C_2 = -\frac{1}{\sqrt{5}}.$$

因此，斐波那契函数可以表示为：

$$T(n) = F(n) = \frac{1}{\sqrt{5}} \left( \frac{1 + \sqrt{5}}{2} \right)^n - \frac{1}{\sqrt{5}} \left( \frac{1 - \sqrt{5}}{2} \right)^n \in \Theta \left( \frac{1 + \sqrt{5}}{2} \right)^n , \quad (3.37)$$

这是一个指数函数。观察可知，$r_1^n$ 明显主导了函数的增长。一方面，$r_1 > r_2$。另一方面，$|r_2| < 1$，这意味着当 $n$ 趋于无穷大时，$r_2^n$ 将趋近于 0。最后，尽管外观复杂，结果显然是一个整数。

对于下一个示例，请考虑在 (1.17) 和 (1.18) 中定义的互递归函数。它们必须被重新定义为仅在



为了应用该方法，它们自身的项。另一方面，\( B(n) = A(n-1) \) 意味着 \( B(n-1) = A(n-2) \)。此外，\( A(2) = 1 \)。因此，我们可以重新定义 \( A(n) \) 为：

\( A(n) = \begin{cases} 0 & \text{if } n=1, \\ 1 & \text{if } n=2, \\ A(n-1) + A(n-2) & \text{if } n \ge 3. \end{cases} \quad (3.38) \)

另一方面，由于 \( A(n-1) = B(n) \)，且 \( A(n) = B(n+1) \)，我们可以代入 (1.17) 以得到 \( B(n+1) = B(n) + B(n-1) \)。此外，由于 \( B(2) = 0 \)，我们可以定义 \( B(n) \) 为：

\( B(n) = \begin{cases} 1 & \text{if } n=1, \\ 0 & \text{if } n=2, \\ B(n-1) + B(n-2) & \text{if } n \ge 3. \end{cases} \quad (3.39) \)

这两个函数都具有 (3.36) 的形式。因此，它们之间的唯一区别是常数的值。特别是：

\( A(n) = \left( \frac{1}{2} - \frac{1}{2\sqrt{5}} \right) \left( \frac{1+\sqrt{5}}{2} \right)^n + \left( \frac{1}{2} + \frac{1}{2\sqrt{5}} \right) \left( \frac{1-\sqrt{5}}{2} \right)^n, \quad (3.40) \)

和

\( B(n) = \left( \frac{1}{2} + \frac{3}{2\sqrt{5}} \right) \left( \frac{1+\sqrt{5}}{2} \right)^n + \left( -\frac{1}{2} - \frac{3}{2\sqrt{5}} \right) \left( \frac{1-\sqrt{5}}{2} \right)^n, \quad (3.41) \)

其中可以假设 \( A(0) = 1 \)，且 \( B(0) = -1 \)。最后，不难看出 \( A(n) + B(n) \) 是斐波那契数 \( F(n) \)，因为将 (3.40) 和 (3.41) 相加可得 (3.37)。

#### 3.3.2.2 重数大于一的根

上一节表明，如果根 \( r_i \) 的重数为 1，对应于特征多项式分解中的项 \( (x-r_i)^1 \)，则 \( T(n) \) 的非递归版本将包含项 \( C_i r_i^n \)。相比之下，当根 \( r \) 的重数 \( m \) 大于 1 时，由 \( (x-r)^m \) 得出，则 \( T(n) \) 将包含 \( m \) 个形式为：常数 \(\times\) 多项式 \(\times r^n\) 的项。特别是，这些多项式将是 \( n \) 的不同幂次，范围从 1 到 \( n^{m-1} \)。例如，特征多项式分解中的一项 $(x-2)^4$ 将导致 $T(n)$ 非递归版本中的以下四项：

```
$C_1 2^n + C_2 n 2^n + C_3 n^2 2^n + C_4 n^3 2^n,$
```

其中 $C_i$ 为某些常数。因此，$T(n)$ 一般可表示为：

```
$T(n) = C_1 P_1(n) r_1^n + \dots + C_k P_k(n) r_k^n,$ (3.42)
```

其中 $P_i(n)$ 是形式为 $n^c$ 的多项式，对某些 $c$。

例如，考虑以下递推关系：

```
$T(n) = 5T(n-1) - 9T(n-2) + 7T(n-3) - 2T(n-4),$
```

其中 $T(0) = 0, T(1) = 2, T(2) = 11,$ 和 $T(3) = 28$。它可以表示为 $T(n) - 5T(n-1) + 9T(n-2) - 7T(n-3) + 2T(n-4) = 0$，从而得到以下特征多项式：

```
$x^4 - 5x^3 + 9x^2 - 7x + 2.$
```

它可以分解为（例如，使用鲁菲尼法则）：

```
$(x-1)^3(x-2),$
```

这意味着递推关系将具有以下形式：

```
$T(n) = C_1 \cdot 1 \cdot 1^n + C_2 \cdot n \cdot 1^n + C_3 \cdot n^2 \cdot 1^n + C_4 \cdot 1 \cdot 2^n$
$= C_1 + C_2 n + C_3 n^2 + C_4 2^n,$
```

其中有三个与根 $r=1$ 相关的项。最后，可以通过求解以下线性方程组来恢复常数：

```
$C_1 + C_4 = 0 = T(0)$
$C_1 + C_2 + C_3 + 2C_4 = 2 = T(1)$
$C_1 + 2C_2 + 4C_3 + 4C_4 = 11 = T(2)$
$C_1 + 3C_2 + 9C_3 + 8C_4 = 28 = T(3)$
```

解为 $C_1 = -1, C_2 = -2, C_3 = 3,$ 和 $C_4 = 1$（清单 3.2 展示了如何使用 NumPy 包求解表示为 $\mathbf{Ax} = \mathbf{b}$ 的线性方程组）。最后，

```
$T(n) = -1 - 2n + 3n^2 + 2^n \in \Theta(2^n),$
```

其增长阶为指数级。

```
Listing 3.2 Solving a system of linear equations, Ax = b, in Python.
import numpy as np
A = np.array([[1, 0, 0, 1], [1, 1, 1, 2],
              [1, 2, 4, 4], [1, 3, 9, 8]])
b = np.array([0, 2, 11, 28])
x = np.linalg.solve(A, b)
```

#### 3.3.2.3 非齐次递推关系

非齐次递推关系在其右侧包含非递归项。当这些项由多项式乘以指数组成时，我们将能够求解这些递推关系，如 (3.33) 所示。过程完全相同，但对于每一项 \(P_i^{d_i}(n)b_i^n\)，我们需要在特征多项式中包含 \((x - b_i)^{d_i+1}\)，其中 \(d_i\) 是多项式 \(P_i(n)\) 的次数。

考虑以下递推关系：

\(T(n) = 2T(n-1) - T(n-2) + 3^n + n3^n + 3 + n + n^2\).

与之前的示例一样，第一步是将 \(T\) 的差分项移到递推关系的左侧：

\(T(n) - 2T(n-1) + T(n-2) = 3^n + n3^n + 3 + n + n^2\).

下一步，将右侧的项表示为多项式乘以指数的乘积是有用的。自然地，如果一项仅包含指数，则可以将其乘以 1（即多项式）。同样，我们可以将多项式乘以 \(1^n\)。因此，递推关系可以写成：

\(T(n) - 2T(n-1) + T(n-2) = 1 \cdot 3^n + n \cdot 3^n + 3 \cdot 1^n + n \cdot 1^n + n^2 \cdot 1^n\).

此外，尽管某个特定的指数可能出现多次，但我们必须考虑它乘以一个单一的多项式。因此，递推关系应被视为：

\(T(n) - 2T(n-1) + T(n-2) = (1+n) \cdot 3^n + (3 + n + n^2) \cdot 1^n\).

下一步是确定特征多项式。从左侧我们有 \((x^2 - 2x + 1) = (x - 1)^2\)。从项 \((1+n) \cdot 3^n\) 我们需要包含 \((x - 3)^2\)，其中 3 是指数的底数，2 是多项式（1）的次数加一。同样，$(3 + n + n^2) \cdot 1^n$ 提供新项 $(x - 1)^3$。因此，特征多项式是：

$(x - 1)^2(x - 3)^2(x - 1)^3 = (x - 1)^5(x - 3)^2,$

且 $T(n)$ 具有以下形式：

$T(n) = C_1 + C_2n + C_3n^2 + C_4n^3 + C_5n^4 + C_63^n + C_7n3^n.$

下一个示例用以下非齐次递推关系说明该方法：

$T(n) = \begin{cases} 1 & \text{if } n = 0, \\ 2T(n-1) + n + 2^n & \text{if } n > 0. \end{cases}$

在这种情况下，我们可以将递归情况写为 $T(n) - 2T(n - 1) = n \cdot 1^n + 1 \cdot 2^n$。相应的分解特征多项式是：

$\underbrace{(x - 2)}_{\text{from } T(n) - 2T(n-1)} \cdot \underbrace{(x - 1)^2}_{\text{from } n \cdot 1^n} \cdot \underbrace{(x - 2)}_{\text{from } 1 \cdot 2^n} = (x - 1)^2(x - 2)^2,$

这意味着递推关系具有以下形式：

$T(n) = C_1 + C_2n + C_32^n + C_4n2^n.$

由于有四个未知常数，我们需要 $T$ 在四个不同输入处的值。从基例 $T(0) = 1$ 开始，我们可以使用 $T(n) = 2T(n - 1) + n + 2^n$ 计算 $T(1)$、$T(2)$ 和 $T(3)$。特别是，$T(1) = 5$，$T(2) = 16$，且 $T(3) = 43$。有了这些信息，我们可以构建以下线性方程组：

| 方程 |
| --- |
| $C_1 + C_3 = 1 = T(0)$ |
| $C_1 + C_2 + 2C_3 + 2C_4 = 5 = T(1)$ |
| $C_1 + 2C_2 + 4C_3 + 8C_4 = 16 = T(2)$ |
| $C_1 + 3C_2 + 8C_3 + 24C_4 = 43 = T(3)$ |

解为 $C_1 = -2$，$C_2 = -1$，$C_3 = 3$，且 $C_4 = 1$。因此，$T(n)$ 的非递归表达式为：

$T(n) = -2 - n + 3 \cdot 2^n + n2^n \in \Theta(n2^n).$

#### 3.3.2.4 分数输入

差分方程的通用方法仅适用于涉及 \( T \) 的项的输入形式为 \( n - b \) 的差分的情况，其中 \( b \) 是某个整数常数。尽管如此，仍然可以求解某些包含 \( T \) 的输入形式为 \( n/b \) 分数的递推关系，其中 \( b \) 是某个常数。关键在于通过变量变换 \( n = b^k \) 将分数转换为差分，因此假设 \( n \) 是 \( b \) 的幂。

考虑 (3.30) 中的递推关系，其递归情况为：

\( T(n) = 2T(n/2) + 1, \)

并且我们可以假设输入是 2 的幂。由于右侧 \( T \) 项中的参数是 \( n/2 \)，我们需要应用变量变换 \( n = 2^k \) 以得到：

\( T(2^k) = 2T(2^k/2) + 1 = 2T(2^{k-1}) + 1. \)

在此新定义中，\( T(2^k) \) 是 \( k \) 的函数。因此，我们可以用项 \( t(k) \) 替换它：

\( t(k) = 2t(k-1) + 1, \)

我们可以通过差分方程的通用方法求解它。特别是，该表达式可以写为 \( t(k) - 2t(k-1) = 1 \cdot 1^n \)。因此，特征多项式是 \( (x-2)(x-1) \)，函数将具有以下形式：

\( t(k) = C_1 + C_2 2^k. \) (3.43)

通过撤销变量变换，我们得到以原始变量表示的递推关系的通用解：

\( T(n) = C_1 + C_2 n. \) (3.44)

最后一步是确定常数 \( C_1 \) 和 \( C_2 \)。这可以通过 (3.43) 或 (3.44) 完成。对于 \( T \)，我们可以使用基例 \( T(1) = 1 \) 和 \( T(2) = 3 \)。\( t \) 的类似基例为：\( t(0) = T(2^0) = T(1) = 1 \)，以及 \( t(1) = T(2^1) = T(2) = 3 \)。无论哪种情况，线性方程组为：

\(\left.\begin{array}{l} C_1 + C_2 = 1 = T(1) = t(0) \\ C_1 + 2C_2 = 3 = T(2) = t(1) \end{array}\right\}.\)





解为 \(C_1 = -1\) 和 \(C_2 = 2\)，且 \(T(n)\) 的非递归表达式为：

\(T(n) = 2n - 1 \in \Theta(n).\)

在下一个递推关系中，我们可以假设输入是4的幂。特别是，令：

\(T(n) = \begin{cases} 1 & \text{若 } n = 1, \\ 2T(n/4) + \log_2 n & \text{若 } n > 1. \end{cases}\)

在此情况下，应用变量变换 \(n = 4^k\) 得到：

\(T(4^k) = 2T(4^k/4) + \log_2 4^k = 2T(4^{k-1}) + k \log_2 4 = 2T(4^{k-1}) + 2k.\)

下一步是执行替换 \(t(k) = T(4^k)\)：

\(t(k) = 2t(k - 1) + 2k.\)

我们将此操作称为“函数变换”，以强调表达式中仅替换了 \(T\) 项（由 \(t\) 项替换）。因此，该变换不影响项 \(2k\)。该递推关系可改写为 \(t(k) - 2t(k - 1) = 2k \cdot 1^k\)，其中关联特征多项式为 \((x - 2)(x - 1)^2\)。因此，该递推关系的形式为：

\(t(k) = C_1 2^k + C_2 + C_3 k.\)

为了撤销变量变换，我们可以使用 \(k = \log_4 n\)，但我们需要 \(2^k\) 的表达式。特别是，注意到 \(n = 4^k = (2^2)^k = (2^k)^2\)。因此，\(2^k = \sqrt{n}\)，这导致：

\(T(n) = C_1 \sqrt{n} + C_2 + C_3 \log_4 n.\)

最后，从基例 \(T(1) = 1\) 我们可以计算 \(T(4) = 2T(1) + \log_2 4 = 4\)，以及 \(T(16) = 2T(4) + \log_2 16 = 12\)。这使我们可以通过求解以下线性方程组来计算常数 \(C_i\)：

\(\begin{cases} C_1 + C_2 = 1 = T(1) \\ 2C_1 + C_2 + C_3 = 4 = T(4) \\ 4C_1 + C_2 + 2C_3 = 12 = T(16) \end{cases}.\)

解为 \(C_1 = 5\)，\(C_2 = -4\)，\(C_3 = -2\)，且 \(T(n)\) 的非递归表达式为：

\(T(n) = 5\sqrt{n} - 4 - 2\log_4 n \in \Theta(n^{1/2}).\)

#### 3.3.2.5 多次变量或函数变换

当递归表达式中 \(T\) 的自变量为平方根时，我们可以使用变量变换 \(n = 2^{2^k}\)。考虑以下递推关系：

$T(n) = 2T(\sqrt{n}) + \log_2 n$ (3.45)

其中 $T(2) = 1$ 且 $n = 2^{2^k}$（注意 $2^{2^k} \neq 4^k$）。对 $n$ 的这一最后限制保证了递归过程将在 $n = 2$ 的基例处终止。应用变量变换，我们有：

$T(2^{2^k}) = 2T(2^{(2^k/2)}) + \log_2 2^{2^k} = 2T(2^{(2^{k-1})}) + 2^k.$

通过使用函数变换 $t(k) = T(2^{2^k})$，递推关系为 $t(k) = t(k-1) + 2^k$，其特征多项式为 $(x-2)(x-2)$。因此，新的递推关系将具有以下形式：

$t(k) = C_1 2^k + C_2 k 2^k.$

为了撤销变量变换，我们可以使用 $k = \log_2(\log_2 n)$，且 $2^k = \log_2 n$。因此，作为 $n$ 函数的递推关系为：

$T(n) = C_1 \log_2 n + C_2 (\log_2(\log_2 n)) \log_2 n$. (3.46)

最后，我们可以使用基例 $T(2) = 1$ 和 $T(4) = 4$ 来求出常数。特别是，我们需要求解以下线性方程组：

$$
\begin{cases}
C_1 = 1 = T(2) \\
2C_1 + 2C_2 = 4 = T(4)
\end{cases}
$$

解为 $C_1 = C_2 = 1$。因此，$T(n)$ 的最终非递归公式为：

$T(n) = \log_2 n + (\log_2(\log_2 n)) \log_2 n \in \Theta((\log(\log n)) \log n)$. (3.47)

之前的递推关系 (3.45) 也可以通过应用两次连续的变量变换（及函数变换）来求解。首先，变换 $n = 2^k$ 导致：

$T(2^k) = 2T(\sqrt{2^k}) + \log_2 2^k = T(2^{k/2}) + k.$

将 \( T(2^k) \) 替换为 \( t(k) \)，我们得到以下递推关系：

\( t(k) = 2t(k/2) + k, \)

它仍然无法通过该方法求解，因为它不是差分方程。然而，我们可以应用一个新的变量变换将其转化为差分方程。通过变换 \( k = 2^m \) 我们得到：

\( t(2^m) = 2t(2^{m-1}) + 2^m, \)

它可以通过执行函数变换 \( u(m) = t(2^m) \) 写成差分方程：

\( u(m) = 2u(m-1) + 2^m. \)

其特征多项式为 \( (x-2)^2 \)，这意味着递推关系具有以下形式：

\( u(m) = C_1 2^m + C_2 m 2^m. \)

撤销变量变换得到：

\( t(k) = C_1 k + C_2 (\log_2(k)) k, \)

最后：

\( T(n) = C_1 \log_2 n + C_2 (\log_2(\log_2 n)) \log_2 n, \)

这与 (3.46) 相同。因此，解在 (3.47) 中给出。

使用多次变量或函数变换的策略可以用于求解更复杂的递推关系，例如以下非线性递推关系：

\( T(n) = \begin{cases} 1/3 & \text{若 } n=1, \\ n [T(n/2)]^2 & \text{若 } n > 1, \end{cases} \)

其中 \( n \) 是2的幂。首先，我们可以应用变量变换 \( n = 2^k \)，这导致：

\( T(2^k) = 2^k [T(2^k/2)]^2 = 2^k [T(2^{k-1})]^2. \)

此外，通过函数变换 \( t(k) = T(2^k) \) 我们得到：

\( t(k) = 2^k [t(k-1)]^2, \)

我们仍然无法求解。然而，我们可以对定义两边取对数：

$$\log_2 t(k) = \log_2 \left( 2^k [t(k-1)]^2 \right) = k + 2 \log_2 t(k-1),$$

并应用更复杂的函数变换 \(u(k) = \log_2 t(k)\)，这导致：

$$u(k) = k + 2u(k - 1),$$

我们可以通过该方法求解。特别是，其特征多项式为 \((x - 2)(x - 1)^2\)，这意味着 \(u(k)\) 具有以下形式：

$$u(k) = C_1 2^k + C_2 + C_3 k.$$

撤销变换，我们首先有：

$$t(k) = 2^{C_1 2^k + C_2 + C_3 k},$$

最后：

$$T(n) = 2^{C_1 n + C_2 + C_3 \log_2 n},$$

最后一步是确定常数。使用初始递推关系 \(T(1) = 1/3\)，我们得到 \(T(2) = 2[T(1)]^2 = 2/9\)，以及 \(T(4) = 4[T(2)]^2 = 4(2/9)^2 = 16/81\)。我们可以使用这些值构建以下（非线性）方程组：

$$\begin{cases} 2^{2C_1 + C_2} = 1/3 = T(1) \\ 2^{2C_1 + C_2 + C_3} = 2/9 = T(2) \\ 2^{4C_1 + C_2 + 2C_3} = 16/81 = T(4) \end{cases},$$

该方程组可以通过对等式两边取对数转换为线性方程组：

$$\begin{cases} C_1 + C_2 = -\log_2 3 \\ 2C_1 + C_2 + C_3 = 1 - \log_2 9 = 1 - 2\log_2 3 \\ 4C_1 + C_2 + 2C_3 = 4 - \log_2 81 = 4 - 4\log_2 3 \end{cases}.$$

解为：\(C_1 = 2 - \log_2 3 = \log_2 (4/3)\)，\(C_2 = -2\)，\(C_3 = -1\)。因此，\(T(n)\) 可表示为：

$$\begin{aligned} T(n) &= 2^{(\log_2(4/3))n - 2 - \log_2 n} = \left[ 2^{\log_2(4/3)} \right]^n \cdot 2^{-2} \cdot 2^{\log_2(1/n)} \\ &= \left[ \frac{4}{3} \right]^n \frac{1}{4n} \in \Theta \left( \left[ \frac{4}{3} \right]^n \cdot \frac{1}{n} \right). \end{aligned}$$

## 3.4 练习

- 练习 3.1 — 证明以下恒等式：

  $$
  \left(\frac{a}{b^k}\right)^{\log_b n} = \frac{n^{\log_b a}}{n^k}
  $$

- 练习 3.2 — 通过使用极限，证明 log n! ∈ Θ(n log n)。提示：当 n 趋于无穷大时，n! 可以用“斯特林近似”替换：

  $$
  n! \sim \sqrt{2\pi n} \left(\frac{n}{e}\right)^n.
  $$

- 练习 3.3 — 证明 n log n ∈ O(n^(1+a))，其中 a > 0。使用极限和洛必达法则。

- 练习 3.4 — 设 m 和 n 为某些整数。确定：

  $$
  \sum_{i=m}^n 1.
  $$

- 练习 3.5 — 用西格玛符号写出前 n 个奇整数的和，并将其化简（结果应为一个著名的多项式）。

- 练习 3.6 — 使用以下恒等式：

  $$
  \sum_{i=1}^n \frac{i(i+1)}{2} = \sum_{i=1}^n i(n-i+1)
  $$

  来给出前 n 个平方整数之和（1^2 + 2^2 + ... + n^2）的表达式。

- 练习 3.7 — 证明等差数列（s_i = s_{i-1} + d，其中 s_0 为某初始项）的前 n 项一般部分和满足：

  $$
  \sum_{i=0}^{n-1} s_i = \frac{n}{2}(s_0 + s_{n-1}).
  $$

- 练习 3.8 — 一个算法处理从 1 到 2^n - 1 的数字的二进制表示中的某些位，其中 n 是每个数字的位数。特别是，该算法处理每个数字的最低有效位（从右到左），直到找到一个设置为 1 的位。给定 n，使用求和确定算法处理的位总数。例如，当 n = 4 时，算法处理图 3.11 中的 26 个阴影位。





| 0 | 0 | 0 | 1 |
|---|---|---|---|
| 0 | 0 | 1 | 0 |
| 0 | 0 | 1 | 1 |
| 0 | 1 | 0 | 0 |
| 0 | 1 | 0 | 1 |
| 0 | 1 | 1 | 0 |
| 0 | 1 | 1 | 1 |
| 1 | 0 | 0 | 0 |
| 1 | 0 | 0 | 1 |
| 1 | 0 | 1 | 0 |
| 1 | 0 | 1 | 1 |
| 1 | 1 | 0 | 0 |
| 1 | 1 | 0 | 1 |
| 1 | 1 | 1 | 0 |
| 1 | 1 | 1 | 1 |

图 3.11 一个算法处理从 1 到 2^n - 1 的数字的阴影位（n = 4）。

**练习 3.9** — 指定描述实现函数 (1.14)、(1.15)、(1.16) 和 (1.19) 的算法运行时间的递推关系。

**练习 3.10** — 求解以下递推关系，但不计算乘法常数 ($C_i$)。因此，在此练习中不需要基例。

- a) $T(n) = 4T(n-1) - 5T(n-2) + 2T(n-3) + n - 3 + 5n^2 \cdot 2^n$
- b) $T(n) = T(n-1) + 3n - 3 + n^3 \cdot 3^n$
- c) $T(n) = 5T(n-1) - 8T(n-2) + 4T(n-3) + 3 + n^2 + n2^n$

**练习 3.11** — 为清单 2.6 的运行时间定义一个递推关系，然后通过展开法和差分方程的通用方法求解。最后，确定其增长阶。

**练习 3.12** — 通过展开法求解以下递推关系：

```
T(n) = \begin{cases} 1 & \text{if } n = 0, \\ 1 + \sum_{j=0}^{n-1} T(j) & \text{if } n > 0. \end{cases}
```

**练习 3.13** — 通过展开法求解以下递推关系：

\( T(n) = \begin{cases} 1 & \text{if } n = 1, \\ 2T(n/4) + \log_2 n & \text{if } n > 1. \end{cases} \)

**练习 3.14** — 通过差分方程的通用方法求解 (3.18) 中的递推关系。

**练习 3.15** — 为清单 2.9 的运行时间定义一个递推关系，通过主定理、展开法和差分方程的通用方法求解。最后，确定其增长阶。

**练习 3.16** — 通过主定理、展开法和差分方程的通用方法求解以下递推关系。最后，确定其增长阶。

\( T(n) = \begin{cases} 1 & \text{if } n = 1, \\ 3T(n/2) + n & \text{if } n > 1, \end{cases} \)

where \( n \) is a power of 2.

**练习 3.17** — 通过差分方程的通用方法求解 (3.32) 中的递推关系。

**练习 3.18** — 求解以下递推关系：

- a) \( T(n) = 2T(n - 1) + 3n - 2 \), with \( T(0) = 0 \).
- b) \( T(n) = T(n/2) + n \), with \( T(1) = 1 \), and \( n \) is a power of 2.
- c) \( T(n) = T(n/\alpha) + n \), with \( T(1) = 0 \), and where \( \alpha \ge 2 \) is an integer.
- d) \( T(n) = T(n/3) + n^2 \), with \( T(1) = 1 \), and \( n \) is a power of 3.
- e) \( T(n) = 3T(n/3) + n^2 \), with \( T(1) = 0 \), and \( n \) is a power of 3.
- f) \( T(n) = 2T(n/4) + n \), with \( T(1) = 1 \), and \( n \) is a power of 4.
- g) \( T(n) = T(n/2) + \log_2 n \), with \( T(1) = 1 \), and \( n \) is a power of 2.
- h) \( T(n) = 4T(n/2) + n \), with \( T(1) = 1 \), and \( n \) is a power of 2.
- i) \( T(n) = 2T(n/2) + n \log_2 n \), with \( T(1) = 1 \), and \( n \) is a power of 2.
- j) \( T(n) = \frac{3}{2}T(n/2) - \frac{1}{2}T(n/4) - \frac{1}{n} \), with \( T(1) = 1 \), \( T(2) = 3/2 \), and \( n \) is a power of 2.

# 线性递归 I：基本算法

> 在事情容易时去做困难的事，在事情渺小时去成就伟大的事。千里之行，始于足下。
> — 老子

递归方法可以根据它们在递归情形中调用自身的次数进行分类。本章考察的方法不仅只调用自身一次，而且在生成或返回自身结果之前处理递归调用的输出。这种常见的递归类型称为**线性递归**，其中单个递归调用不是方法执行的最后一个操作。本章将展示众多问题及其相应的线性递归解法，我们将依据第 1 章和第 2 章介绍的概念和方法来设计这些解法。最后，如果单个递归调用是方法的最后一个动作，则称我们使用**尾递归**。这种特殊的递归类型将在第 5 章中介绍。

线性递归是最简单的递归类型，可以被视为实现重复执行一定数量操作的迭代循环的替代方式。就此而言，虽然以迭代方式解决本章讨论的问题相当直接，但线性递归提供了递归思维和编程的最清晰示例。因此，本章将展示如何应用递归概念（即问题分解和归纳），读者应在处理更复杂的问题和递归类型之前理解这些概念。

## 4.1 算术运算

本节将介绍几种基本算术计算的递归解法。我们将出于说明目的来考察它们，因为大部分对应于可以通过基本命令或表达式实现的简单操作。

### 4.1.1 幂函数

一个用于说明递归的经典问题是幂函数。目标是计算 b 的 n 次幂：

$b^n = \prod_{i=1}^{n} b = \underbrace{b \times b \times ... \times b}_{n \text{ times}}$

其中底数 b 是实数，指数 n 是非负整数（在 Python 中，幂可以通过 ** 运算符获得。）以下小节将考察可以在线性时间和对数时间中计算幂的算法。

#### 4.1.1.1 线性时间的幂

根据图 2.1 所介绍的方法论，第一步是确定问题的大小，这与输入参数相关。对于此问题，只有指数与确定算法解决它所需的操作数量相关。显然，随着 n 的增长，算法的运行时间会增加，因为结果需要更多的乘法。因此，指数 n 是问题的大小。基例对应于问题的平凡实例，具有最小大小。由于 n 是非负整数，最小的实例是 b^0，它等于 1。

在分解步骤中，我们需要考虑由减小问题大小而产生的更小、更简单的自相似子问题。在本节中，我们将简单地将其减一，这将导致以下图表：

![](img/b600ed831cda07dfedb629b85747f559_146_0.png)

### 清单 4.1 非负指数的线性时间幂函数。

```
def power__linear(b, n):
    if n == 0:
        return 1
    else:
        return b * power__linear(b, n - 1)
```

其中 \(f(b, n) = b^n\) 自然是两个参数 \(b\) 和 \(n\) 的函数。很明显，如果假设我们知道 \(f(b, n-1) = b^{n-1}\) 的解，那么在递归情形中我们只需要将其乘以 \(b\) 即可得到 \(b^n\)。连同基例，函数可以如清单 4.1 所示实现。

这是线性递归的一个示例，因为在递归情形中只有一个函数调用，且递归调用不是算法在递归情形中执行的最后一个操作。尽管函数调用是表达式中的最后一个元素（在第 5 行），但方法首先对其求值，然后对其进行处理，将结果乘以 \(b\)。因此，该函数不是尾递归。同样重要的是，当 \(n = 1\) 时函数不需要基例，因为那将是多余的。最后，该算法的计算复杂度相对于 \(n\) 是线性的。特别是，运行时间可以通过以下定义：

\(T(n) = \begin{cases} 1 & \text{if } n = 0, \\ T(n-1) + 1 & \text{if } n > 0, \end{cases}\) (4.1)

其中 \(T(n) = n + 1 \in \Theta(n)\)。

如果问题描述还允许负整数指数，那么问题的大小将是 \(n\) 的绝对值。在此变体中，基例也发生在 \(n = 0\) 时，如果 \(n > 0\)，递归情形是相同的。当 \(n\) 为负时，分解需要减小问题的大小，确保相应的子问题更接近基例。因此，对于此递归情形，我们需要递增 \(n\)。说明思考过程的图表如下：



### 清单 4.2 线性时间的幂函数。

```python
def power_general_linear(b, n):
    if n == 0:
        return 1
    elif n > 0:
        return b * power_general_linear(b, n - 1)
    else:
        return power_general_linear(b, n + 1) / b
```

![](img/b600ed831cda07dfedb629b85747f559_148_0.png)

因此，子问题的结果必须除以 b，才能得到所需的幂 b^n。因此递归情况为 f(b, n) = f(b, n + 1)/b，如清单 4.2 所示。

#### 4.1.1.2 对数时间的幂

可以通过在分解阶段考虑一半大小的子问题，设计出更高效的计算幂的算法，其运行时间为对数时间。假设 n 是非负整数，我们需要两个图表来解释 n 的奇偶性。如果 n 是偶数，递归设计思路可以可视化如下：

![](img/b600ed831cda07dfedb629b85747f559_148_1.png)

因此，子问题的结果必须平方才能得到 b^n。相反，如果 n 是奇数，我们可以考虑使用大小为 (n − 1)/2（即整数）的子问题。图表如下：

### 清单 4.3 非负指数的对数时间幂函数。

```python
def power_logarithmic(b, n):
    if n == 0:
        return 1
    elif n % 2 == 0:
        return power_logarithmic(b, n // 2)**2
    else:
        return b * (power_logarithmic(b, (n - 1) // 2)**2)
```

### 清单 4.4 运行时间为线性的幂函数的低效实现。

```python
def power_alt(b, n):
    if n == 0:
        return 1
    elif n % 2 == 0:
        return power_alt(b, n // 2) * power_alt(b, n // 2)
    else:
        return (power_alt(b, (n - 1) // 2)
                * power_alt(b, (n - 1) // 2) * b)
```

![](img/b600ed831cda07dfedb629b85747f559_149_0.png)

在这种情况下，子问题的输出也需要平方，但还需要对底数 \( b \) 进行最终乘法。有了这些递归情况和平凡的基本情况，递归函数为：

\( b^n = \begin{cases} 1 & \text{如果 } n = 0, \\ (b^{n/2})^2 & \text{如果 } n > 0 \text{ 且 } n \text{ 为偶数,} \\ ((b^{(n-1)/2})^2 \cdot b) & \text{如果 } n > 0 \text{ 且 } n \text{ 为奇数.} \end{cases} \)

清单 4.3 中展示了该函数的正确实现，它同样使用线性递归。使用整数除法（//）而不是实数除法 / 是可选的，但包含在内是为了强调第二个输入参数是整数。此外，当 n 为奇数时，(n-1)/2 等价于 n/2。代码使用前一种表达式，因为它更贴近该函数的数学定义。

其运行时间可以定义为：

```
T(n) = \begin{cases} 1 & \text{if } n = 0, \\ T(n/2) + 1 & \text{if } n > 0, \end{cases}
```

其中 T(n) = 2 + log n 对于 n > 0。因此，T(n) \in \Theta(log n)。卓越的性能源于在分解阶段将问题大小除以二。但是，函数在每个递归情况中必须进行单个递归调用。例如，清单 4.4 中的代码并不以对数时间运行，尽管分解将问题大小除以二。问题是它通过使用两个相同的递归调用计算了同一子问题的结果两次，这显然是不必要的。该函数的运行时间成本为：

```
T(n) = \begin{cases} 1 & \text{if } n = 0, \\ 2T(n/2) + 1 & \text{if } n > 0, \end{cases}
```

其中 T(n) = n + 1 \in \Theta(n)。请注意，它类似于清单 4.1 中函数的运行时间，其运行时间通过 (4.1) 描述。因此，通过将输入大小减半本可以获得的额外性能，因在递归情况中进行两个相同的递归调用而丧失。

### 4.1.2 慢加法

该问题包括将两个非负整数 a 和 b 相加，其中不能使用加法、减法、乘法或除法等一般算术命令。相反，我们只能对数字进行单个单位的加减（常数次数）。这个简单问题将有助于说明问题大小的选择如何影响问题分解方式，从而导致不同的递归算法。

与图 2.1 中的模板一致，第一步是确定问题的大小。由于我们只能对 a 和 b 加 1 或减 1，合理地认为我们将执行这些简单操作 a + b 次，直到满足基本情况条件（我们将很快看到，它只需 a 或 b 次操作即可解决）。如果我们选择 a + b 作为问题的大小，那么当

### 清单 4.5 两个非负整数的慢加法。

```python
def slow_addition(a, b):
    if a == 0:
        return b
    elif b == 0:
        return a
    else:
        return slow_addition(a - 1, b) + 1
```

发生 \(a = b = 0\) 时，这对应于最小大小的实例。此外，我们必须考虑其他可能的基本情况，在这些情况下我们可以轻松提供结果，而无需进行递归调用。对于这个问题，当 \(a = 0\) 时结果显然是 \(b\)，当 \(b = 0\) 时输出应该是 \(a\)。此外，有了这两个基本情况，就不需要包含 \(a = 0\) 且 \(b = 0\) 的情况了。最后，基本情况保证在递归情况中 \(a\) 和 \(b\) 都为正数。

我们可以在分解步骤中通过将问题大小减少一个单位来进行。由于我们选择的问题大小是 \(a + b\)，我们可以从 \(a\) 或 \(b\) 中减去一个单位。与递减 \(a\) 相关的递归图表如下：

![](img/b600ed831cda07dfedb629b85747f559_151_0.png)

如果我们要实现的函数是 \(f\)，那么显然 \(f(a, b) = f(a-1, b) + 1\) 定义了递归情况，可以数学表达为：

\(f(a, b) = \begin{cases} b & \text{如果 } a = 0, \\ a & \text{如果 } b = 0, \\ f(a - 1, b) + 1 & \text{如果 } a > 0, b > 0. \end{cases}\) (4.2)

清单 4.5 展示了该函数在 Python 中的实现。如果我们选择 \(a\) 作为问题的大小，那么两个基本情况也会出现在函数的定义中，并且在分解问题时也会递减 \(a\) 的值。因此，

### 清单 4.6 两个非负整数的更快慢加法。

```python
def quicker_slow_addition(a, b):
    if a == 0:
        return b
    elif b == 0:
        return a
    elif a < b:
        return quicker_slow_addition(a - 1, b) + 1
    else:
        return quicker_slow_addition(a, b - 1) + 1
```

得到的函数将是相同的。或者，选择 b 作为问题的大小意味着将递归情况替换为 f(a, b) = f(a, b - 1) + 1，因为我们将递减 b 而不是 a。

清单 4.5 中的函数如果 a 很大可能会很慢。或者，我们可以通过考虑问题的大小是最小的输入参数，即 min(a, b)，来构建更高效的算法。在这种情况下，两个基本情况 f(0, b) = b 和 f(a, 0) = a 对应于问题的最小实例（f(0, 0) 将是多余的）。对于递归情况，我们必须找到一种分解，保证减少问题的大小。第一种方法是递减最小的输入参数，其中子问题的大小将是 min(a, b) - 1。例如，如果 a < b，递归规则将是 f(a, b) = f(a - 1, b) + 1，而如果 a >= b，我们将应用 f(a, b) = f(a, b - 1) + 1。因此，数学函数将是：

\( f(a, b) = \begin{cases} b & \text{如果 } a = 0, \\ a & \text{如果 } b = 0 \text{（且 } a \neq 0\text{），} \\ f(a - 1, b) + 1 & \text{如果 } a < b \text{（且 } a \neq 0, b \neq 0\text{），} \\ f(a, b - 1) + 1 & \text{如果 } b < a \text{（且 } a \neq 0, b \neq 0\text{），} \end{cases} \)

可以如清单 4.6 所示对其进行编码。

第二个想法是同时递减两个参数，这也保证了减少问题的大小。特别是，请注意 min(a - 1, b - 1) = min(a, b) - 1。对于这种分解，递归图表将是：



```
Listing 4.7 Alternative quicker slow addition of two nonnegative integers.
1 def quicker_slow_addition_alt(a, b):
2     if a == 0:
3         return b
4     elif b == 0:
5         return a
6     else:
7         return quicker_slow_addition_alt(a - 1, b - 1) + 1 + 1
```

![](img/b600ed831cda07dfedb629b85747f559_153_0.png)

因此，递归规则为：f(a, b) = f(a - 1, b - 1) + 1 + 1，其中 a > 0 且 b > 0。根据问题描述，如果假设我们可以执行常数次递增（在此例中，f(a - 1, b - 1) 被递增两次），则此规则有效，这与输入无关。清单 4.7 显示了相关代码。

### 4.1.3 双重求和

下一个示例涉及计算特定的双重求和：

f(m, n) = \sum_{i=1}^m \sum_{j=1}^n (i + j). (4.3)

利用求和的性质，它可以简化为一个简单的表达式：

f(m, n) = \sum_{i=1}^m \sum_{j=1}^n (i + j) = \sum_{i=1}^m \left(in + \frac{n(n+1)}{2}\right) = \frac{mn(m+1)}{2} + \frac{mn(n+1)}{2}
= \frac{mn(m+n+2)}{2}.

然而，我们将开发一个递归解法，它使用两个递归函数（每个求和对应一个）。

首先，外层求和是参数 m 和 n 的函数，其规模为 m。当 m 小于下限索引时（即，当 \(m \le 0\) 时），函数在其基本情况下返回 0。假设子问题的规模为 \(m - 1\)，递归情况的一般图示如下：

![](img/b600ed831cda07dfedb629b85747f559_154_0.png)

显然，为了从 \(f(m-1, n)\) 的结果得到 \(f(m, n)\)，我们只需加上内层求和 \(\sum_{j=1}^n (m+j)\)，这是一个依赖于 \(n\) 和 \(m\) 的函数 \(g\)。因此，我们可以如下定义 \(f\)：

```
\(f(m, n) = \begin{cases} 0 & \text{if } m \le 0, \\ f(m-1, n) + g(n, m) & \text{if } m > 0. \end{cases}\)
```

我们也可以递归地定义 \(g(n, m)\)。首先，我们需要确定其规模，即 \(n\)，因为它添加了 \(n\) 个项。与其他求和一样，它在基本情况下返回 \(0\)，即当 \(n \le 0\) 时。其递归情况的一般图示，再次将问题规模减小一个单位，如下：

![](img/b600ed831cda07dfedb629b85747f559_154_1.png)

在此例中，我们需要将 \((m+n)\) 加到子问题的结果上，以得到 \(g(n, m)\)。因此，该函数为：

```
\(g(n, m) = \begin{cases} 0 & \text{if } n \le 0, \\ g(n-1, m) + (m+n) & \text{if } n > 0. \end{cases}\)
```

最后，清单 4.8 展示了两个求和的实现。

```
Listing 4.8 Recursive functions that compute the double sum in (4.3).
1 def inner_sum(n, m):
2     if n <= 0:
3         return 0
4     else:
5         return inner_sum(n - 1, m) + (m + n)
6
7 def outer_sum(m, n):
8     if m <= 0:
9         return 0
10    else:
11        return outer_sum(m - 1, n) + inner_sum(n, m)
12
```

## 4.2 进制转换

数字可以以不同的方式表示，这取决于特定的 **基数** 或进制。通常，我们使用十进制数系统，其中一串数字（例如 142）表示数字 \(1 \cdot 10^2 + 4 \cdot 10^1 + 2 \cdot 10^0\)。一般来说，对于特定的基数 \(b\)，数字 \(x\) 的值可以表示为 \(m\) 个数字 \(d_{m-1} \cdots d_0\) 的唯一序列，其中：

\(x = \sum_{i=0}^{m-1} d_i b^i, \tag{4.4}\)

且 \(0 \le d_i < b\)，以及 \(d_{m-1} \neq 0\)（即，我们省略书写前导零）。因此，不同的基数会导致表示同一数字的不同数字序列。关于表示法，基数可以通过下标指定，当其为 10 时我们通常省略。例如，\(142_{10} = 142\)，但 \(142_5 = 1 \cdot 5^2 + 4 \cdot 5^1 + 2 \cdot 5^0 = 25 + 20 + 2 = 47\)。在本节中，我们将研究将以某一进制表示的数字转换为另一进制的算法。

### 4.2.1 非负整数的二进制表示

在此示例中，目标是开发一个递归函数，给定特定的非负整数 \(n\)（十进制），返回一个包含 \(n\) 二进制表示的新整数，即与 \(n\) 的值相关的基数-2 数字（即位）序列。输出也将是一个十进制数字，但其数字只能是零或一。因此，我们可以解释这些数字实际上对应于位。

由于我们需要创建“位”序列，问题的规模是 \(n\) 二进制表示中的位数。从数学上讲，这个数量是 \(\lfloor \log_2 n \rfloor + 1\)（当 \(n > 0\) 时）。然而，我们不需要公式来设计递归算法。我们所需要的只是对问题规模的清晰定义，这将使我们能够定义基本情况并分解问题。特别是，问题的最小实例对应于包含单个位的数字，即 0 和 1。因此，基本情况发生在 \(n < 2\) 时，输出简单地是 \(n\)。

对于递归情况，我们需要决定如何减小问题的规模。最简单的方法是将位数减少一个单位，这通过将 \(n\) 除以二进行整除来实现（这将位向右移动一位，丢弃最低有效位）。我们可以从具体实例开始分析。例如：

![](img/b600ed831cda07dfedb629b85747f559_156_0.png)

以及

![](img/b600ed831cda07dfedb629b85747f559_156_1.png)

请注意，\(f(18)\) 的输出是一万零十，因为它以十进制表示。图示说明，我们可以通过将子问题的输出乘以 10，然后如果 \(n\) 为奇数则加 1 来获得所需结果。因此，递归情况似乎是 \(f(n) = 10f(\lfloor n/2 \rfloor) + n\%2\)。

我们可以通过递归思维过程的以下一般图示更严谨地进行：

### 清单 4.9 非负整数的二进制表示。

```
def decimal_to_binary(n):
    if n < 2:
        return n
    else:
        return 10 * decimal_to_binary(n // 2) + (n % 2)
```

![](img/b600ed831cda07dfedb629b85747f559_157_0.png)

其中 \( b_i \) 表示一位。特别是，\( f(n/2) \) 是表示 \( n \) 的“位”序列（除了最低有效位 \( b_0 \））的十进制数，其值为 \( n\%2 \)（或 \( n \& 1 \)，其中 \& 表示按位与运算符）。为了附加被丢弃的位，我们需要将 \( f(n/2) \) 乘以 10（这将数字向左移动一位并附加一个零），并将其加到结果上。因此，递归情况确实是 \( f(n) = 10f(n/2) + n\%2 \)，这是我们通过分析具体实例得出的。完整的函数是：

\( f(n) = \begin{cases} n & \text{if } n < 2, \\ 10f(n/2) + n\%2 & \text{if } n \ge 2. \end{cases} \)

清单 4.9 显示了相应的代码。最后，\( 142 = 142_{10} = 10001110_2 = 128 + 8 + 4 + 2 \) 的二进制表示为：

### 4.2.2 十进制到基数 \( b \) 的转换

4.2.1 节中的问题是更一般问题的特例，即将十进制数转换为另一个基数 \( b \)（其中 \( b \ge 2 \)）的数。可以通过使用图示以类似的方式解决。图 4.1 显示了解决该问题的一般算法的步骤。特别是，它说明了如何获得 142 的基数-5 表示，即 \( 1032 \)（也就是 \( 142_{10} = 1032_5 \)）。完整问题在 (a) 中显示，其思路是对 \( n \) 连续进行除以 \( b \) 的整除，直到达到 0。在每个步骤中，除以 \( b \) 的

![](img/b600ed831cda07dfedb629b85747f559_158_0.png)

![](img/b600ed831cda07dfedb629b85747f559_158_1.png)

图 4.1 将 142 转换为其在基数 5 中的表示 (1032)。

### 清单 4.10 将非负整数 n 转换为其在基数 b 中的表示。

```
def decimal_to_base(n, b):
    if n < b:
        return n
    else:
        return 10 * decimal_to_base(n // b, b) + (n % b)
```

除以 \( b \) 的余数也被计算，并将构成基数 \( b \) 新表示中的一个数字，其位置由与 10 的幂相关的变量控制。图 (b) 中的图示突出了原始问题中的一个子问题，其中 \( 28 = 103_5 \)。

为了开发递归解法，我们需要确定问题的规模。对于此问题，规模是将 n 除至 0 所需的次数，这基本上是输入在基数 b 中的位数。基本情况发生在 n 可以用基数 b 中的单个数字表示时。换句话说，当 n < b 时，结果简单地是 n。

递归情况需要在原始问题中识别一个子问题，如图 4.1(b) 所示。请注意，子问题是自相似的。





与原文相同，但起始于 28，即 142/5。因此，分解包括执行整数除法 n/b，这将问题的大小减少一个单位。随后，我们必须确定如何修改子问题（103）的解，以获得原始问题（1032）。解决方案包括将子问题的结果乘以 10，并加上 n%b（在示例中为 2）。因此，函数可以按清单 4.10 所示进行编码。

## 4.3 字符串

本节分析两个涉及字符串的问题，字符串本质上是字符序列，并构成许多编程语言中的基本数据类型。

### 4.3.1 字符串反转

考虑反转字符串的问题。具体来说，我们将开发一个函数 f，它接收一个输入字符串并返回其反转。例如，f('abcd') = 'dcba'。

问题的大小是输入字符串的长度。当输入字符串为空时出现基本情况，此时函数显然返回一个空字符串。在递归情况下，我们需要从输入字符串中丢弃一个字符以减小问题的大小。字符串的第一个和最后一个字符是明确的候选项。省略第一个字符会导致以下图表，其中输入字符串 s 写为字符序列 s0s1 ... sn-2sn-1：

![](img/b600ed831cda07dfedb629b85747f559_159_0.png)

因此，函数只需将第一个字符与与 s1 ... sn-2sn-1 关联的子问题结果连接起来（+ 符号表示字符串连接）。连同基本情况，Python 中的递归函数如清单 4.11 所示。

Listing 4.11 Conversion of a nonnegative integer n into its representation in base b.

```python
def reverse_string(s):
    if s == '':
        return ''
    else:
        return reverse_string(s[1:]) + s[0]
```

### 4.3.2 字符串是否为回文？

下一个问题是确定一个字符串是否为回文，回文是正读反读都一样的字符序列（例如，“radar”）。其大小是字符串的长度，因为它决定了获得真结果所需的操作数量。此问题有两个基本情况：(a) 当字符串为空时，以及 (b) 当它只包含一个字符时。在这两种情况下，输出均为 True。与清单 2.6 中的函数类似，第二个基本情况是必要的，因为我们将通过将问题大小减少两个单位来分解问题。具体来说，我们将考虑丢弃原始字符串（长度 n >= 2）的第一个和最后一个字符的子问题。此外，对于长度为 n 的某个字符串 s = s0 s1 ... sn-2 sn-1，函数的输出为：

![](img/b600ed831cda07dfedb629b85747f559_160_0.png)

其中 $\land$ 表示逻辑 AND（合取），$s_i$ 表示 s 中位置 i 处的字符（字符串的第一个字符位于位置 0）。观察需要比较的字符的索引之和为 n - 1。此外，我们只需比较 $\lfloor n/2 \rfloor$ 对字符。该表达式可以更紧凑地写为：

![](img/b600ed831cda07dfedb629b85747f559_160_1.png)

类似于“sigma”记法。相应的递归图表为：

Listing 4.12 Function that determines if a string is a palindrome.

```python
def is_palindrome(s):
    n = len(s)
    if n <= 1:
        return True
    else:
        return (s[0] == s[n - 1]) and is_palindrome(s[1:n - 1])
```

![](img/b600ed831cda07dfedb629b85747f559_161_0.png)

因此，布尔函数可以定义为：

$$f(s) = \begin{cases} \text{true} & \text{if } n < 2, \\ (s_0 = s_{n-1}) \wedge f(s_{1..n-2}) & \text{if } n \ge 2, \end{cases}$$

其中 $\mathbf{s}_{1..n-2}$ 仅表示子串 $s_1 \dots s_{n-2}$。最后，清单 4.12 显示了相应的代码，其时间复杂度为 $\Theta(n)$。

## 4.4 附加问题

本节包含几个可以通过递归优雅求解的经典问题。

### 4.4.1 选择排序

选择排序算法是对列表元素进行排序的最简单策略之一。给定一个包含 $n$ 个数字的输入列表 $\mathbf{a}$，假设该方法必须将其按升序排序。算法首先将列表中最小的元素放在输出列表的第一个位置。在第二步中，该方法在 $\mathbf{a}_{1..n-1}$ 中搜索最小元素，并将其放在输出列表的第二个位置。此过程执行 $n - 1$ 次，直到数组最终排序完成。显然，在第 $k$ 步结束时，最小的 $k$ 个数字已正确排序，而在 $n - 1$ 之后，整个列表已完全排序。

我们将展示该算法的一个线性递归版本。首先，问题的大小是列表的长度 (n)。当列表包含一个元素时出现基本情况，此时输出为输入列表，因为它显然已排序。此外，如果输入为空，该算法也可以返回一个空列表。因此，如果 n <= 1，该方法可以返回 a。

对于递归情况，我们可以通过将问题大小减少一个单位来分解问题，其主要思想是从列表中丢弃最小元素。这可以通过两种方式完成。首先，该元素可以与列表中的第一个元素交换。这自然不会改变结果（排序后的列表），但允许我们在交换元素后丢弃列表的第一个元素。因此，如果输入列表为 [7, 5, 3, 8, 4]，可以通过交换 3 和 7 将其修改为 [3, 5, 7, 8, 4]。在这种情况下，大小为 n - 1 的子问题的输入将是 [5, 7, 8, 4]，使用此特定示例的递归图表可能如下：

![](img/b600ed831cda07dfedb629b85747f559_162_0.png)

为了求解原始问题，递归规则必须将丢弃的最小元素（[3]）与子问题的输出列表连接起来（注意结果是排序后的列表）。清单 4.13 展示了该方法的一个实现，它使用函数 min 来确定列表中的最小值，使用方法 index 来返回列表中元素的位置，并使用 + 运算符来连接列表。关于此算法的一个重要细节是，它需要对输入列表制作一个新副本（在第 5 行），以便在调用方法时不更改它。特别是，如果没有此副本，该方法将交换列表的第一个元素和最小元素。

减小问题大小的另一种可能性是直接通过调用 remove 方法丢弃列表中的最小元素。在这种情况下，递归图表将是：

Listing 4.13 Recursive selection sort algorithm.

```python
def select_sort_rec(a):
    if len(a) <= 1:
        return a
    else:
        b = list(a)
        min_index = b.index(min(b))
        aux = b[min_index]
        b[min_index] = b[0]
        b[0] = aux
        return [aux] + select_sort_rec(b[1:])
```

Listing 4.14 Recursive variant of the selection sort algorithm.

```python
def select_sort_rec_alt(a):
    if len(a) <= 1:
        return a
    else:
        b = list(a)
        m = min(b)
        b.remove(m)
        return [m] + select_sort_rec_alt(b)
```

![](img/b600ed831cda07dfedb629b85747f559_163_0.png)

与前一个图表的唯一区别是子问题输入中元素的顺序。这不影响递归规则，我们也必须将丢弃的最小元素（[3]）与子问题的输出列表连接起来。清单 4.14 展示了该函数的一个可能实现，它依赖于 remove 方法。同样，第五行对输入列表制作副本，以便在调用方法时保持其不变。

最后，这些算法的运行成本由 (3.24) 表征，因为查找（并删除）列表中最小元素需要大约 $n$ 次操作。因此，这些算法的运行时间为 $\Theta(n^2)$。

### 4.4.2 多项式求值的 Horner 法则

在此问题中，目标是求解次数为 $n$ 的多项式：

```
$P(x) = c_n x^n + c_{n-1} x^{n-1} + \dots + c_1 x + c_0, \quad (4.5)$
```

在某个实数值 $x$ 处。求和包含由系数 $c_i$ 相乘的 $x$ 的幂。一种独立计算每个幂的朴素算法将需要大约 $n^2$ 次乘法。相反，Horner 方法只需执行 $n$ 次乘法。其巧妙的想法基于将多项式表示为：

```
$P(x) = c_0 + x(c_1 + x(c_2 + \dots + x(c_{n-1} + c_n x))\dots).$
```

问题的大小显然是次数 $n$。因此，当 $n = 0$ 时出现基本情况，此时结果显然是 $c_0$。在实践中，$\mathbf{c}$ 将是一个包含 $n+1$ 个元素的列表（或类似的数据结构，如数组），用于表示多项式。因此，当 $\mathbf{c}$ 的长度为一时达到基本情况。

为了应用递归，我们需要检测一个更小规模的自相似子问题。将问题大小减少一个单位的分解如下：

```
$P(x) = c_0 + x(\underbrace{c_1 + x(c_2 + \dots + x(c_{n-1} + c_n x))\dots}_{\text{subproblem}}).$
full problem
```

通过丢弃系数 $c_0$ 和第一次乘以 $x$，得到的子问题与原始问题具有完全相同的结构。如果 $p(\mathbf{c}, x)$ 是在 $x$ 处求解多项式 $\mathbf{c}$ 的函数，则递归公式将为：

```
$p(\mathbf{c}, x) = c_0 + x \cdot p(\mathbf{c}_{1..n}, x),$
```

其中列表 $\mathbf{c}_{1..n}$ 只是 $\mathbf{c}$ 去掉其第一个元素。完整的函数为：

```
$p(\mathbf{c}, x) = \begin{cases} c_0 & \text{if } n = 1, \\ c_0 + x \cdot p(\mathbf{c}_{1..n}, x) & \text{if } n > 1, \end{cases}$
```





清单 4.15 用于求值多项式的霍纳方法。

```python
def horner(c, x):
    if len(c) == 1:
        return c[0]
    else:
        return c[0] + x * horner(c[1:], x)
```

相应的代码如清单 4.15 所示。

需要注意的是，舍弃 $c_n$ 而非 $c_0$ 不会得到霍纳方法。在这种情况下，递归公式将为：

$p(c, x) = p(c_{0..n-1}, x) + c_n x^n,$

这将按 (4.5) 所示求值多项式。如果幂 $x^n$ 在线性时间或对数时间内计算，该方法将分别需要 $\Theta(n^2)$ 或 $\Theta(n \log n)$ 次操作。然而，霍纳方法更高效，因为它在线性时间 ($\Theta(n)$) 内运行。

### 4.4.3 帕斯卡三角形的一行

帕斯卡三角形是图 4.2 所示的二项式系数的三角形排列，其中 (a) 中的三角形显示特定的二项式系数，(b) 中的三角形显示与之关联的实际整数值。以下问题包括确定一个包含第 $n$ 行二项式系数的列表：

$\binom{n}{0} \binom{n}{1} \cdots \binom{n}{n-1} \binom{n}{n},$

其中第一个和最后一个元素始终为 1。该问题可以从递归的角度来看，通过考虑 3.2 节中的定义。从图形上看，这意味着一个二项式系数是帕斯卡三角形前一行中其正上方两个数之和。例如，$\binom{4}{3} = \binom{3}{2} + \binom{3}{3}$。因此，如果我们知道前一行的值，就可以定义帕斯卡三角形的一行。图 4.3 显示了问题（第 $n$ 行）与子问题（第 $n-1$ 行）之间的关系。

问题的规模为 $n$。因此，基本情况对应于 $n=0$，其输出仅为包含 1 的列表（[1]）。对于 $n=1$，我们无法应用 3.2 节中的递归规则。因此，起初看起来我们可能需要一个针对 $n=1$ 的额外基本情况，其输出为

![](img/b600ed831cda07dfedb629b85747f559_166_0.png)

图 4.2 帕斯卡三角形。

![](img/b600ed831cda07dfedb629b85747f559_166_1.png)

图 4.3 帕斯卡三角形一行的分解与恢复。

清单 4.16 生成帕斯卡三角形第 n 行的函数。

```python
def pascal(n):
    if n == 0:
        return [1]
    else:
        row = [1]
        previous_row = pascal(n - 1)
        for i in range(len(previous_row) - 1):
            row.append(previous_row[i] + previous_row[i + 1])
        row.append(1)
        return row
```

（[1, 1]）。然而，由于 n > 0 的所有行都以 1 开头和结尾，这些元素默认可以包含在递归情况中。因此，在这种情况下，针对 n = 1 的特殊基本情况将是不必要的。特别是，在递归情况下，我们假设知道子问题的解，这使我们能够计算解的每个元素，除了两端的元素（这些元素可以在过程中某个时刻追加）。清单 4.16 显示了该问题的一个可能解。递归情况首先在将包含结果的列表（`row`）中插入一个 1。第 6 行计算规模为 n - 1 的子问题的结果，在第 7 行和第 8 行中，循环将子问题的连续整数相加（如图 4.3 所示），并将和追加到结果中。最后，在末尾插入一个 1，从而完成解。练习 4.14 提议用递归函数替换循环。

### 4.4.4 电阻梯子

在下一个问题中，目标是简化图 4.4 中类似梯子的电路，该电路包含多个电阻层，其电阻为 r。特别是，可以用一个由单个电阻组成的等效电路来替换整个电路。因此，目标是确定电阻 R（作为电阻 r 的函数）的值，以产生等效电路。图 4.5 显示了如何转换一个包含两个电阻（电阻分别为 r1 和 r2）的电路，当它们串联时如 (a) 所示，或并联时如 (b) 所示。

![](img/b600ed831cda07dfedb629b85747f559_167_0.png)

图 4.4 电阻梯子问题。

![](img/b600ed831cda07dfedb629b85747f559_167_1.png)

图 4.5 含电阻电路的等效性。

当它们串联时，结果电阻为 $r_1 + r_2$。相反，当它们并联时，新的电阻为 $r = (r_1 \cdot r_2)/(r_1 + r_2)$。或者，它可以表示为：

$$\frac{1}{r} = \frac{1}{r_1} + \frac{1}{r_2}.$$ (4.6)

这些规则可以依次应用于电阻对，直到获得一个包含单个电阻的电路。然而，这个过程很繁琐。相反，递归提供了一个简洁而优雅的解决方案。

该问题有两个输入参数：电阻（$r$）和梯子的横档数（$n$）。问题的规模显然是 $n$（$r$ 在最终值中起作用，但不负责算法的运行时间）。令 $R(r, n)$ 表示递归函数。基本情况发生在 $n = 1$ 时，此时初始梯子仅包含一个电阻。因此，在这种情况下 $R(r, 1) = r$。对于递归情况，我们需要在原问题中找到一个结构完全相同的子问题。图 4.6(a) 显示了通过将问题规模减一来分解问题的过程。与子问题关联的电路可以替换为一个电阻为 $R(r, n-1)$ 的单个电阻，

![](img/b600ed831cda07dfedb629b85747f559_168_0.png)
![](img/b600ed831cda07dfedb629b85747f559_168_1.png)

图 4.6 电阻梯子问题的分解，以及通过归纳法推导递归情况。

```python
def circuit(n, r):
    if n == 1:
        return r
    else:
        return 1 / (1 / r + 1 / (circuit(n - 1, r) + r))
```

如 (b) 所示，我们可以假设通过归纳法知道其值。最后，简化仅包含三个电阻的结果电路相当直接。首先，左侧和顶部电阻串联。因此，它们可以合并为一个电阻为 \(R(r, n-1) + r\) 的电阻。最后，这个新电阻与右侧电阻并联。通过应用 (4.6)，\(R(r, n)\) 可以通过以下方式定义：

\(\frac{1}{R(r, n)} = \frac{1}{r} + \frac{1}{R(r, n-1) + r}.\)

因此，递归函数为：

\(R(r, n) = \begin{cases} r & \text{if } n = 1, \\ 1/(\frac{1}{r} + \frac{1}{R(r, n-1) + r}) & \text{if } n > 1. \end{cases}\)

清单 4.17 显示了相关代码。最后，作为一个有趣的注释，可以证明 \(R(r, n) = rF(2n - 1)/F(2n)$，其中 \(F\) 是斐波那契函数。

## 4.5 练习

**练习 4.1** — 清单 2.6 包含一个线性递归布尔函数，用于确定非负整数 \(n\) 是否为偶数，其中分解将问题规模（$n$）减少两个单位。定义并编写一种基于将问题规模减少一个单位的替代方法。

**练习 4.2** — 实现一个递归函数，以对数时间计算幂 \(b^n\)，其中底数 \(b\) 为实数，指数 \(n\) 为整数，可以是负数。

**练习 4.3** — 实现一个递归函数，计算方阵的 \(n\) 次幂，结果是另一个相同维度的方阵。使用 NumPy 包及其方法：

![](img/b600ed831cda07dfedb629b85747f559_170_0.png)

图 4.7 两个非负整数 $n$ 和 $m$ 的乘积可以表示为构成 $n \times m$ 矩形的单位正方形的数量。

- identity：返回单位矩阵。
- shape：指示矩阵的维度。
- dot：乘以矩阵。

最后，计算矩阵：

```
\begin{bmatrix} 1 & 1 \\ 1 & 0 \end{bmatrix}^n
```

对于 $n = 1, \dots, 10$，并打印它们第一行第二列的元素。这些数字是什么？

**练习 4.4** — 实现递归函数，计算两个非负整数 $m$ 和 $n$ 的“慢”乘积。算法允许对数字进行加减运算，但不得使用乘法（*）运算符。使用将一个或两个输入减少一个单位的分解。此外，通过图示说明递归设计思路（例如，使用图 2.5 中的通用图示，或通过将 $n$ 和 $m$ 的乘积表示为高度为 $n$、宽度为 $m$ 的矩形面积的图示，其中结果是构建 $n \times m$ 矩形所需的单位面积正方形块的数量，如图 4.7 所示）。

**练习 4.5** — 通过使用将两个输入参数都除以二的分解，实现一个更高效的“慢”乘积递归函数。使用类似于图 4.7 中描述的矩形图示。

**练习 4.6** — 在 Python 和其他编程语言中，方法也可以作为其他方法的参数。定义并编写一个通用递归函数，计算求和：

```
$g(m, n, f) = \sum_{i=m}^n f(i) = f(m) + f(m+1) + \dots + f(n-1) + f(n),$
```



其中 \( m \) 和 \( n \) 是整数，\( f \) 是一个函数。使用它来计算并打印：

\(\sum_{i=1}^n i^3\)

对于 \( n = 0, \dots, 4 \)。

**练习 4.7** — 定义并编写一个函数，计算非负整数 \( n \) 的位数。

**练习 4.8** — 定义并编写一个函数，给定一个十进制数 \( n \)，其数字仅为 0 或 1，返回其二进制表示恰好是 \( n \) 中 0 和 1 的序列所对应的数字。例如，如果 \( n = 10110_{10} \)，该函数返回 22，因为 \( 10110_2 = 22 \)。

**练习 4.9** — 使用图 2.5 中关于递归情况的通用图表，推导第 4.2.2 节中“十进制转 base \( b \)”问题的递归情况。

**练习 4.10** — 回顾 3.8 中处理 \( n \) 位（二进制）数字（从右到左）的问题。推导并编写一个递归算法，给定一个特定的 \( n \) 位数字 \( x \)，确定其最低有效位（设为 1）的位置。特别是，考虑最低有效位位于位置 1。例如，对于 \( x = 01110\underline{1}00 \)，最右侧设为 1 的位位于位置 3。

**练习 4.11** — 编写一个递归方法，使用练习 4.10 中开发的函数来计算求解练习 3.8。打印用 \( n = 1, \dots, 5 \) 位表示的数字的解。

**练习 4.12** — 编写一个递归函数，返回给定字符串中元音字母的数量。

**练习 4.13** — 二项式系数 \(\binom{n}{m}\) 是两个整数参数 \( n \) 和 \( m \) 的函数。通过考虑三种分解（一种递减 \( n \)，另一种递减 \( m \)，第三种同时递减两者），定义三个用于计算二项式系数的线性递归函数。使用 (3.1) 中的定义来开发递归情况。

**练习 4.14** — 使用递归函数替换清单 4.16 中的循环。它应接收杨辉三角形的一行，并返回一个包含其连续项之和的列表。例如，如果输入是 [1, 3, 3, 1]，结果应为 [4, 6, 4]。

![](img/b600ed831cda07dfedb629b85747f559_172_0.png)

图 4.8 插入排序算法的步骤。

**练习 4.15** — 考虑一个非负整数 n，其数字从左到右始终按升序排列，例如 24667。换句话说，如果 d<sub>m-1</sub> ... d<sub>1</sub> d<sub>0</sub> 表示 n 的 (m) 位数字序列，则对于 i < j 有 d<sub>i</sub> <= d<sub>j</sub>。给定额外的 0 <= x <= 9，编写一个函数，返回将 x 插入 n 后得到的整数，使其数字也从左到右按升序排列。例如，如果 n = 24667 且 x = 5，该函数应返回 245667。避免冗余的基础情况。

**练习 4.16** — 此练习与练习 4.15 类似。给定一个按升序排序的数字列表 (a) 和一个数字 x，实现一个函数，将 x 插入 a 中的某个位置，使得结果列表仍然保持有序。

**练习 4.17** — “插入排序”方法通过反复应用图 4.8 所示的过程来对列表进行排序。在第 i 步，索引 0 到 i - 1 的元素将被排序，而列表的其余部分未必（一定）已排序。为了继续，该方法将索引 i 处的元素插入到已排序子列表中的某个位置，使得结果列表（从索引 0 到 i）保持有序。如果从索引（步骤）1（或 0）执行此操作直到 n - 1，则在最后一步后列表将被排序。实现该方法的递归变体，使用练习 4.16 的解决方案对列表进行排序。

# 线性递归 II：尾递归

> > 你的最后一个动作决定了你有多美。
> > — Stephen Richards

尾递归（TAIL recursion），也称为“最终”递归，是一种线性递归，因为递归情况仅调用一次方法。然而，在尾递归中，递归调用是方法执行的最后一个动作。例如，(1.15) 中的函数是尾递归的，因为它在递归情况下不操作函数调用的结果。这意味着它将直接返回在基础情况下获得的值。此外，函数可能需要更多参数来存储中间结果，这些结果将在基础情况下用于提供最终输出。迄今为止看到的尾递归方法包括清单 2.3、2.5 和 2.6。

在前一章中，所有方法都基于将问题大小减少一或两个单位，除了第 4.1.1.2 节中的方法。相比之下，本章将介绍更多将问题大小除以二的算法。在这些情况下，递归调用将解决一个大小为原始问题一半的单一问题，因为方法只调用自身一次。一些作者将此策略称为“分治法”。然而，我们仅在算法需要解决多个独立子问题且其大小是原始问题一部分时才使用此术语。这些算法将在第 6 章中介绍。

最后，尾递归也因其与迭代的关系而特殊。第 11 章将分析这种联系。

## 5.1 布尔函数

本介绍性章节考察基础情况的选择如何导致某些布尔函数的线性或尾递归算法。

### 5.1.1 非负整数是否包含特定数字？

给定一个非负整数 n 和一个数字 0 <= d <= 9（也是整数），本问题的目标是确定 d 是否出现在 n 中。因此，递归方法将是一个带有参数 n 和 d 的布尔函数。此外，我们假设 n 不包含任何前导零。例如，358 不能写成 0358)。但是，我们将认为数字零包含数字 0。

#### 5.1.1.1 线性递归算法

第一步是确定问题的大小，即 n 的位数 (m)。当 n 只包含一位数字时（即 n < 10 时）出现基础情况，此时结果仅仅是 n 是否等于 d。暂时假设这是唯一的基础情况。

对于递归情况，用 n 表示一个数字的值比较麻烦。因此，我们可以使用第 2.5.3 节讨论的替代表示法。特别是，让 d_{m-1} ... d_1 d_0 表示 n 在 base 10 中的 m 位数字序列。当以一个单位递减问题大小时（即使用 n/10，它丢弃 n 的最低有效位），我们可以形成以下图表：

| 输入 | 结果 |
| :--- | :--- |
| (n = d_{m-1} ... d_1 d_0, d) | (d_{m-1} = d) v ... v (d_1 = d) v (d_0 = d) |
| | |
| (n/10 = d_{m-1} ... d_1, d) | (d_{m-1} = d) v ... v (d_1 = d) |

其中 v 表示逻辑 OR（析取）。该图表清楚地说明，如果 d 是 n 的一个数字，那么它要么出现在 n/10 中（这是递归调用的结果），要么应等于 d_0。

也可以使用其他表示法。我们可以简单地选择词语或表达式，即使它们在逻辑或数学上并不严格正确。例如，

### 清单 5.1 确定非负整数是否包含数字的线性递归布尔函数。

```python
def contains_digit(n, d):
    if n < 10:
        return n == d
    else:
        return (n % 10 == d) or contains_digit(n // 10, d)
```

![](img/b600ed831cda07dfedb629b85747f559_175_0.png)

这引入了明显的记号滥用。因为成员符号 $\epsilon$ 应该与集合一起使用。因此，$d \in n$ 实际上表示 $d$ 是否属于构成 $n$ 的数字集合。尽管如此，该图表达到了目的，准确地指示了函数的递归情况。

清单 5.1 显示了实现该函数的代码，其中 $n\%10$ 是 $n$ 的最低有效位。请注意，该方法是线性递归的，因为函数调用自身一次，并且需要处理子问题的输出（即，计算涉及 `or` 运算符的表达式的结果）。此外，如果条件 ($n\%10==d$) 为 `True`，则使用“短路”求值的编译器或解释器会自动返回真值，从而避免调用 `contains_digit(n//10, d)`。特别是，短路求值允许我们通过考虑属性 `True` $\lor$ $b$ = `True` 和 `False` $\land$ $b$ = `False` 来避免不必要的计算，其中 $b$ 是某个布尔表达式。由于这些属性无论 $b$ 的值如何都成立，因此无需求值 $b$。

#### 5.1.1.2 尾递归算法

大多数编程语言支持短路求值。然而，我们可以通过考虑一个额外的基础情况来强制实现它，这将导致尾递归算法。特别是，对于这个问题，算法一旦在 $n$ 中找到等于 $d$ 的数字就可以返回 `True`。因此，如果 $n$ 的最后一位数字等于 $d$（即 $n\%10 = d$），我们可以返回 `True`。





## 列表 5.2 判断非负整数是否包含某个数字的尾递归布尔函数

```
def contains_digit_tail(n, d):
    if n < 10:
        return n == d
    elif n % 10 == d:
        return True
    else:
        return contains_digit_tail(n // 10, d)
```

通过考虑这种基本情况，我们可以确保在递归情况下 n%10 = d0 ≠ d。因此，递归图现在为：

![](img/b600ed831cda07dfedb629b85747f559_176_0.png)

这意味着子问题的结果正是原问题的输出，函数可以直接返回递归调用的结果，而无需对其进行处理。结合基本情况，这导致了一个尾递归算法，可以如列表 5.2 所示进行编码。

最后，重要的是要理解，尽管所选分解将输入除以一个常数（10），但问题的规模仅减少一个单位。该算法相对于输入 n 的时间复杂度是对数的，但相对于 n 的位数（m）是线性的。

最后，此问题还有依赖于列表、数组等数据结构的类似对应问题，因为这些也表示元素序列。例如，它非常类似于判断字符串是否包含某个字符，或某个元素是否存在于列表中。尽管代码可能不同，但底层推理基本相同。

### 5.1.2 字符串相等？

以下问题在于判断两个字符串是否相等（当然，在 Python 中我们可以直接使用 == 运算符）。因此，解决该问题的布尔函数将有两个字符串输入参数。如果它们的长度不同，算法可以在基本情况下立即返回 False。因此，挑战在于当它们长度相同时解决问题，这将构成其规模。

#### 5.1.2.1 线性递归算法

因此，最小实例对应于两个空字符串，其结果显然为 True。在本节中，我们将假设没有其他基本情况，这导致一个线性递归函数。特别是，分解可以将问题规模减少一个单位。这意味着从每个输入字符串中丢弃一个字符（位于相同位置）。省略第一个字符会导致以下递归图，其中 s 和 t 是两个长度为 n 的输入字符串：

![](img/b600ed831cda07dfedb629b85747f559_177_0.png)

显然，该方法必须检查第一个字符是否相同，并且通过递归调用剩余子串也是相同的。因此，布尔函数为：

```
f(s, t) = \begin{cases} \text{false} & \text{if } \text{length}(\mathbf{s}) \neq \text{length}(\mathbf{t}), \\ \text{true} & \text{if } n = 0, \\ (s_0 = t_0) \wedge f(\mathbf{s}_{1..n-1}, \mathbf{t}_{1..n-1}) & \text{if } n > 0, \end{cases}
```

列表 5.3 显示了相应的代码，描述了一个线性递归函数。

#### 5.1.2.2 尾递归算法

与第 5.1.1 节中的示例类似，我们可以通过考虑一个额外的基本情况来强制短路求值。特别是，算法一旦检测到两个不同的字符就可以返回 False

## 列表 5.3 判断两个字符串是否相同的线性递归函数

```
def equal_strings(s, t):
    if len(s) != len(t):
        return False
    elif s == '':
        return True
    else:
        return s[0] == t[0] and equal_strings(s[1:], t[1:])
```

## 列表 5.4 判断两个字符串是否相同的尾递归函数

```
def equal_strings_tail(s, t):
    if len(s) != len(t):
        return False
    elif s == '':
        return True
    elif s[0] != t[0]:
        return False
    else:
        return equal_strings_tail(s[1:], t[1:])
```

在字符串中相同的位置。因此，我们可以加入一个检查 \(s_0 \neq t_0\) 的基本情况。在这种情况下，算法将自动返回 False。有了这个基本情况，我们可以确保在递归情况下 \(s_0 = t_0\)。因此，新的递归图将是：

![](img/b600ed831cda07dfedb629b85747f559_178_0.png)

同样，子问题的结果正是原问题的输出，这导致了一个尾递归算法。最后，结合基本情况，函数可以如列表 5.4 所示进行编码。

## 列表 5.5 在列表中查找元素的尾递归线性搜索

```
def linear_search_tail(a, x):
    n = len(a)
    if a == []:
        return -1
    elif a[n - 1] == x:
        return n - 1
    else:
        return linear_search_tail(a[:n - 1], x)
```

## 5.2 列表搜索算法

本节将介绍解决在列表 a = [a0, a1, ..., an-1] 中查找元素 x 的位置 i 的经典问题的算法。换句话说，给定 a 和 x，目标是找到一个索引 i，使得 ai = x。如果元素 x 在列表中出现多次，解决该问题的方法可以返回任何指示 x 在列表中出现位置的有效索引。

对于长度为 n 的列表，解决该问题的方法将在元素存在于列表时返回一个从 0 到 n - 1 的整数索引。相比之下，如果列表不包含 x，算法必须返回该区间之外的某个值。一些 Python 实现直接返回布尔值 false。然而，在许多其他语言（C、Java、Pascal 等）中，此选项无效，因为在这些语言中，方法只能返回单一数据类型的值。由于索引必然是整数，在这些语言中，指示元素不在列表中的值也必须是整数。因此，我们将使用整数值 -1 来指示元素不在列表中，这与其他编程语言兼容。

### 5.2.1 线性搜索

首先，假设列表 a 不一定已排序。任何算法在最坏情况下都需要 n 次比较，这种情况发生在元素不属于列表时。请注意，任何方法都必须分析列表中的每一个元素，才能得出元素缺失的结论。在这种情况下，算法将在列表中对元素执行“线性搜索”，其运行时间为 O(n)。

问题的规模显然是 n。如果列表为空，方法可以平凡地返回 -1。另一个基本情况可以返回找到元素的位置

## 列表 5.6 在列表中查找元素的线性递归线性搜索

```
def linear_search_linear(a, x, n):
    if a == []:
        return n - 1
    elif a[0] == x:
        return 0
    else:
        return 1 + linear_search_linear(a[1:], x, n)

def linear_search_linear_wrapper(a, x):
    return linear_search_linear(a, x, len(a))
```

如果找到元素，则返回其位置。这个基本情况将取决于分解的选择。如果我们通过丢弃列表的最后一个元素来减小问题规模，那么基本情况将需要检查 x 是否位于最后一个位置。如果确实 \(a_{n-1} = x\)，则方法可以简单地返回 n - 1。否则，它将需要进行递归调用以解决规模为 n - 1 的子问题，最终结果将与子问题的结果完全相同，这导致了一个尾递归解决方案。列表 5.5 显示了所描述的线性搜索函数的一个可能的 Python 实现。

最后，值得注意的是，使用前面的分解时，子列表中元素的位置与原始列表中的位置相同。或者，如果分解省略了列表的第一个元素，那么子列表中的所有索引都将相对于原始列表中的索引减少一个单位。例如，如果列表为 [2, 8, 5]，则 8 在 [2, 8] 中也位于位置 1，但在 [8, 5] 中出现在位置 0。这导致需要额外参数的更复杂的方法。例如，列表 5.6 显示了一个在每个递归调用的结果上加一个单位的解决方案。如果 x = a0，该方法平凡地返回 0，但空列表的基本情况更复杂。请注意，如果到达该基本情况，算法将在 n 次之前的递归调用中添加了 n 个单位。因此，它需要返回 -n - 1，其中 n 是初始列表的长度（不是输入参数的特定长度，因为在该情况下它是 0），以便返回 -1，指示 x 不在列表中。由于无法从空列表中获取 n，因此必须在每个函数调用中将其作为额外参数传递，以便在基本情况下恢复。代码



Listing 5.7 列表中元素的替代尾递归线性搜索。

```
def linear_search_tail_alt(a, x, index):
    if a == []:
        return -1
    elif a[0] == x:
        return index
    else:
        return linear_search_tail_alt(a[1:], x, index + 1)

def linear_search_alt_tail_wrapper(a, x):
    return linear_search_tail_alt(a, x, 0)
```

![](img/b600ed831cda07dfedb629b85747f559_181_0.png)

![](img/b600ed831cda07dfedb629b85747f559_181_1.png)

图 5.1 与二分查找算法相关的分解。

因此需要一个包装方法，其中递归函数的第三个参数初始化为 n。

最后一种分解意味着算法将从索引 0 开始搜索元素，并逐步推进直到达到索引 n - 1。另一种解决方案是在每次方法调用自身时显式指定将与 x 比较的元素的索引。这引入了一个新参数，可以将其视为累加器变量，每次函数调用时递增，并导致清单 5.7 中的尾递归函数，如果列表为空则正确返回 -1。必须从包装方法调用该函数，并将累加器索引参数设置为 0。最后，请注意结果存储在该参数中。

Listing 5.8 列表中元素的二分查找。

```
def binary_search(a, x, lower, upper):
    if lower > upper: # empty list
        return -1
    else:
        middle = (lower + upper) // 2

        if x == a[middle]:
            return middle
        elif x < a[middle]:
            return binary_search(a, x, lower, middle - 1)
        else:
            return binary_search(a, x, middle + 1, upper)

def binary_search_wrapper(a, x):
    return binary_search(a, x, 0, len(a) - 1)
```

### 5.2.2 已排序列表中的二分查找

当输入列表已排序时，可以使用更快的算法搜索元素。假设列表 a 按升序排序，其中 \(a_i \le a_{i+1}\)，对于 \(i = 0, \dots, n-2\)。该问题可以通过“二分查找”算法在 \(\mathcal{O}(\log n)\) 运行时间内解决。这些方法背后的主要思想（有几种变体）是逐渐将问题大小除以二。图 5.1 说明了问题的分解。首先，算法计算中间索引 \(m\)。如果 \(x = a_m\)，它们可以在基本情况下终止，只需返回 \(m\)。否则，由于列表已排序，可以在 m 右侧或左侧的子列表中继续搜索 x。特别是，如果 \(x < a_m\)，则 x 不能出现在子列表 \([a_m, \dots, a_{n-1}]\) 中，方法可以继续在 \([a_0, \dots, a_{m-1}]\) 中搜索 x，如 (a) 所示。类似地，如果 \(x > a_m\)，则 x 只能出现在 \([a_{m+1}, \dots, a_{n-1}]\) 中，如 (b) 所示。这种方法本质上将问题大小（n）除以二。因此，运行时间将由 (3.20) 表征，这意味着在最坏情况下，方法将以 n 为对数时间运行。最后，当列表为空时，函数将返回 -1（在基本情况下）。

与清单 5.6 和 5.7 中的线性搜索函数类似，二分查找方法需要包含额外的输入参数，以指示列表的原始索引。例如，考虑在列表 [1,3,3,5,6,8,9] 中搜索 8。如果我们在递归调用中简单地将子列表 [6, 8, 9] 传递给函数，那么 8 现在位于索引 1，而它在原始列表中位于位置 5。因此，我们需要指示子列表的第一个索引实际上应该是 5。换句话说，我们需要指定一个额外参数，其中包含子列表在原始列表中开始的位置。清单 5.8 显示了该方法的一个实现，它不仅包含此参数（lower），还使用了另一个参数（upper），即子列表在原始列表中结束的索引。因此，lower 和 upper 只是指定 a 中子列表的边界。upper 参数在 Python 中并非严格必要，因为我们可以使用列表的长度来确定子列表的上限索引（练习 5.4 提出实现一个只使用 lower 参数的方法）。然而，清单 5.8 中的代码更简单，因为它需要更少的算术运算，不使用子列表调用自身（递归调用使用整个列表 a），并展示了该方法如何在其他编程语言中实现，在这些语言中列表长度不可直接获得。特别是，如果 lower 大于 upper，则列表为空且方法返回 -1。否则，函数检查与条件 \(x = a_m\) 关联的基本情况。如果 x 不在索引 m 处，则方法根据条件 \(x < a_m\) 在适当的子列表上执行两个递归调用中的一个。最后，包装方法用于将 lower 和 upper 索引分别初始化为 0 和 n - 1。

## 5.3 二分查找树

二分查找树是一种用于存储数据项的数据结构，每个数据项都与某个键相关联（我们将考虑该键必须是唯一的），类似于 Python 字典中的条目。它是一种重要的数据结构，允许我们高效地执行某些操作，例如搜索、插入或删除元素。二叉树中每个节点的数据是一对 (key, item)，节点根据键的值排列，键可以通过 < 运算符或某个等效函数进行比较，该函数允许我们确定一个键是否小于另一个键（即，全预序二元关系）。特别是，给定树中的任何节点，其左子树中的每个键必须小于其键，而其右子树中的所有键必须大于其键。这也被称为“二分查找树属性”，这意味着二分查找树的每个子树也是二分查找树。

例如，此数据结构可用于存储生日日历的信息。图 5.2 显示了一个包含七个人的二叉树，允许我们根据姓名检索他们的生日，姓名是我们可以假设是唯一的字符串（自然，我们可以包括姓氏或标签以唯一标识每个人。键可以是字符串，因为它们可以比较，例如，根据字典序（在 Python 中我们可以简单地使用 < 运算符）。因此，二分查找树中的名称按它们在普通字典中出现的顺序排序。例如，考虑与“Emma”关联的根节点。请注意，其左子树中包含的所有名称在字典中都会出现在“Emma”之前，而右子树中的所有名称都会在“Emma”之后找到。此外，此属性对二分查找树中的每个节点都成立。

为了实现二分查找树，我们首先需要决定如何编码二叉树。有几种可能性（最常见的方法之一是使用面向对象特性来声明与树节点关联的类），但在这本书中，我们将简单地使用列表。特别是，树中的每个节点将由四个元素的列表组成：键、项、左子树和右子树，其中子树也是二分查找树。因此，图 5.2 中的二分查找树将对应于以下列表：

```
['Emma', '2002/08/23',
['Anna', '1999/12/03', [], []],
['Paul', '2000/01/13',
['Lara', '1987/08/23',
['John', '2006/05/08', [], []],
['Luke', '1976/07/31', [], []]],
['Sara', '1995/03/14', [], []]]]
```

如图 5.3 所示。请注意，左子树和右子树是列表，在叶节点处为空。

### 5.3.1 搜索项

下一个问题的目标是在二分查找树中搜索具有已知键 k 的某个项，并检索其关联项。我们可以假设问题的大小是树的高度。当表示二叉树的列表为空时，会出现一个平凡的基本情况。在这种情况下，算法可以简单地返回 None。还有另一种情况，算法可以在不执行递归调用的情况下提供结果。如果根节点的键是 k，该方法将



![](img/b600ed831cda07dfedb629b85747f559_185_0.png)

图 5.2 存储生日日历信息的二叉搜索树。

![](img/b600ed831cda07dfedb629b85747f559_185_1.png)

图 5.3 图 5.2 和 (5.1) 中的二叉搜索树，其中每个节点是一个包含四个元素的列表：姓名（字符串）、生日（字符串）、左子树（列表）和右子树（列表）。

找到了该项，因此可以返回它。因此，在递归情况下，我们可以确定根节点不包含所搜索的项。

下一步，我们的目标是找到一个适当的问题分解，以减小其规模。我们已经看到，树是由子树递归组成的。因此，我们可以考虑在二叉搜索树的两个子树中搜索该项。这保证了问题规模减小一个单位，因为它丢弃了根节点。不过，可以轻易看出，在这个问题中，我们还可以避免搜索整个子树。如果键 k 小于根节点的键（k_root），那么我们可以确定我们要查找的项不会出现在右子树中，这是由于二叉树搜索属性。

![](img/b600ed831cda07dfedb629b85747f559_186_0.png)

图 5.4 与多个与二叉搜索树相关的算法相关的分解。

清单 5.9 在二叉搜索树中搜索具有特定键的项的算法。

```
def bst_search(T, key):
    if T == []:
        return None
    elif T[0] == key:
        return T[1] # return the root item
    elif key < T[0]:
        return bst_search(T[2], key) # search in left subtree
    else:
        return bst_search(T[3], key) # search in right subtree
```

类似地，如果 $k > k_{root}$，该项不会出现在左子树中。图 5.4 说明了这一想法，其中 $x_{root}$ 是存储在根节点中的项。显然，对于这个特定问题，有两个递归情况。如果 $k < k_{root}$，该方法必须通过递归调用继续在左子树中搜索，而如果 $k > k_{root}$，它将在右子树中搜索该项。清单 5.9 显示了搜索算法的一个实现，其中二叉树的每个节点都编码为四个组件的列表，如第 5.3 节所述。

最后，二叉树的高度决定了算法在最坏情况下的成本。如果树是平衡的（即，出现在同一层级的节点的左子树和右子树上的节点数量大约相同），它以 \(\Theta(log n)\) 运行，其中 \(n\) 是树中的节点数，因为它会在每次递归调用中丢弃大约一半的节点。然而，树可能具有线性结构，在这种情况下，算法将以 \(\mathcal{O}(n)\) 运行。

### 清单 5.10 在二叉搜索树中插入具有特定键的项的过程。

```
def insert_binary_tree(x, T):
    if T == []:
        T.extend([[x[0], x[1], [], []]])
    else:
        if x[0] < T[0]:
            if T[2] == []:
                T[2] = [x[0], x[1], [], []]
            else:
                insert_binary_tree(x, T[2])
        else:
            if T[3] == []:
                T[3] = [x[0], x[1], [], []]
            else:
                insert_binary_tree(x, T[3])
```

### 5.3.2 插入一项

本问题的目标是将具有给定键 \(k\) 的项插入二叉搜索树，使得生成的树也满足二叉搜索树属性。该方法将是一个接收两个参数的过程：(1) 包含键和项的元组 \(x\)，以及 (2) 二叉搜索树 \(T\)。特别是，它将通过向树中添加一个新叶子来扩展列表（\(T\)）。

同样，我们可以认为问题的规模是树的高度。最简单的基本情况发生在树为空时。在这种情况下，算法必须扩展树以合并一个单一节点，该节点显然不会有任何子节点。图 5.4 中的图表也说明了我们将用于解决此问题的分解。显然，如果树不为空，那么如果 \(k\) 小于根节点的键，该过程将在左子树中插入一个节点。否则，它将在右子树中插入它。首先，假设 \(k < k_{root}\)。有两种可能的情况会导致基本情况和递归情况。如果根节点没有左子树，那么该过程可以简单地将关联的空列表替换为包含键和项的节点（以及两个空子树）。然而，如果根节点确实有一个非空子树，那么该方法必须在该子树中插入新节点，这自然会导致递归调用。关于右子树的推理是类似的。最后，清单 5.10 显示了该过程的一个可能实现。

![](img/b600ed831cda07dfedb629b85747f559_188_0.png)

图 5.5 快速排序和快速选择算法中使用的列表分区。

## 5.4 分区方案

计算机科学中一个著名的问题包括以以下方式分区列表：

- 1. 从列表中选择一个“枢轴”元素。典型的选择包括列表的第一个或中间元素，或者简单地随机选择某个元素。
- 2. 构建一个与输入列表具有相同元素的新列表，或者简单地置换输入列表，其中第一个元素小于或等于枢轴，而最后一个元素大于枢轴。

图 5.5 通过一个具体示例说明了这一想法。该问题很重要，因为分区在其他重要算法中是关键的，例如快速选择（参见第 5.5 节）或快速排序（参见第 6.2.2 节）。有几个著名且高效的算法，也称为“分区方案”，用于解决该问题。最流行的是由托尼·霍尔开发的 Hoare 分区方法，我们将很快分析它。不过，首先我们将研究一种更简单的方法，以引入更直观的递归算法。

### 5.4.1 基本分区方案

一个简单的想法是扫描整个输入列表以构建：(1) 包含小于或等于枢轴的元素的新列表，以及 (2) 由大于枢轴的元素组成的另一个列表。之后，它们可以与枢轴元素一起连接，枢轴元素显然将位于它们之间。

由于问题非常相似，我们将只解释第一个。特别是，该问题的输入是一个长度为 n 的列表 a，以及一个充当枢轴角色的某个值 x。其规模显然是列表的长度。基本情况发生在输入列表为空时，算法可以简单地返回一个空列表。对于递归情况，我们可以通过丢弃列表的第一个元素来分解问题，这将使其规模减小一个单位。在这种情况下，我们可以形成以下递归图表，具体取决于列表的第一个元素是否小于或等于枢轴。如果是，一个具体的图表可能是：

![](img/b600ed831cda07dfedb629b85747f559_189_0.png)

显然，算法必须将列表的第一个元素与子问题的输出连接起来。相比之下，如果第一个元素大于 x，图表是：

![](img/b600ed831cda07dfedb629b85747f559_189_1.png)

在这种情况下，算法只需返回子问题的解（列表）。清单 5.11 显示了解决

### 清单 5.11 分区列表的辅助方法。

```
def get_smaller_than_or_equal_to(a, x):
    if a == []:
        return []
    elif a[0] <= x:
        return [a[0]] + get_smaller_than_or_equal_to(a[1:], x)
    else:
        return get_smaller_than_or_equal_to(a[1:], x)

def get_greater_than(a, x):
    if a == []:
        return []
    elif a[0] > x:
        return [a[0]] + get_greater_than(a[1:], x)
    else:
        return get_greater_than(a[1:], x)
```

两个问题（请注意，在执行连接的递归情况下，函数调用不是方法的最后一个操作）。这些方法的运行成本可以由以下特征描述：

$T(n) = \begin{cases} 1 & \text{if } n = 0, \\ T(n-1) + 1 & \text{if } n > 0, \end{cases}$

这意味着它们的运行时间与 n 呈线性关系。最后，这些函数可以用实现“过滤器”的 Python 表达式来替代。特别是，get_smaller_than_or_equal_to(a,x) 和 get_greater_than(a,x) 分别返回与表达式 [y for y in a if y <= x] 和 [y for y in a if y > x] 相同的列表。

### 5.4.2 Hoare 分区方法

清单 5.12 包含 Hoare 分区算法的迭代版本。特别是，它分区输入列表（a）中的一个子列表，该子列表通过下限和上限索引指定。首先，该方法选择一个枢轴（在此情况下，子列表中间的元素）并将其与子列表的第一个元素交换（第 3-6 行）。之后，它将左索引参数设置为子列表的第二个位置，并将右索引设置为子列表的最后一个位置（第 8 和 9 行）。随后，该方法进入算法的主循环。在其中，它



![](img/b600ed831cda07dfedb629b85747f559_191_0.png)

图 5.6 Hoare 分区方法示例。

### 清单 5.12 霍尔的迭代分区算法。

```python
def partition_Hoare(a, lower, upper):
    if upper >= 0:
        middle = (lower + upper) // 2
        pivot = a[middle]
        a[middle] = a[lower]
        a[lower] = pivot

        left = lower + 1
        right = upper

        finished = False
        while not finished:
            while left <= right and a[left] <= pivot:
                left = left + 1

            while a[right] > pivot:
                right = right - 1

            if left < right:
                aux = a[left]
                a[left] = a[right]
                a[right] = aux

            finished = left > right

        a[lower] = a[right]
        a[right] = pivot

        return right
```

迭代地增大左索引，直到其引用的元素大于基准值（第 13 行和第 14 行）。类似地，它减小右索引，直到其引用的元素小于或等于基准值（第 16 行和第 17 行）。然后算法交换左索引和右索引所引用的元素（如果左索引小于右索引），如第 19-22 行所示。此过程重复执行，直到索引交叉（即，直到左索引大于右索引，这在第 24 行检查）。循环结束时，右索引位置之前的元素将小于或等于基准值，而从左索引到子列表末尾的元素将大于基准值。最后，该过程通过交换右索引所引用的元素与基准值（第 26 行和第 27 行）来完成分区，并返回基准值的最终位置。图 5.6 展示了分区方法的一个具体示例。

我们将看到一个尾递归算法，它可以替换 Hoare 分区方案中的主循环。给定输入列表 a、初始左索引和右索引以及基准值，该方法应像 Hoare 方法中的循环一样对列表进行分区，并返回右索引的最终位置。问题的大小是左索引和右索引之差，因为它决定了在索引交叉前需要对索引执行的增量/减量操作的数量。基准情况恰好发生在索引交叉时（即左索引大于右索引时），此时该方法可以直接返回右索引。

对于递归情况，我们必须通过增大左索引和/或减小右索引来缩小问题的规模。图 5.7 展示了两种不同的场景，其中 p 表示基准值。

### 清单 5.13 霍尔分区方案的替代递归版本。

```python
def partition_Hoare_rec(a, left, right, pivot):
    if left > right:
        return right
    else:
        if a[left] > pivot and a[right] <= pivot:
            aux = a[left]
            a[left] = a[right]
            a[right] = aux
            return partition_Hoare_rec(a, left + 1,
                                       right - 1, pivot)
        else:
            if a[left] <= pivot:
                left = left + 1
            if a[right] > pivot:
                right = right - 1
            return partition_Hoare_rec(a, left, right, pivot)

def partition_Hoare_wrapper(a, lower, upper):
    if upper > 0:
        middle = (lower + upper) // 2
        pivot = a[middle]
        a[middle] = a[lower]
        a[lower] = pivot
        right = partition_Hoare_rec(a, lower + 1, upper, pivot)
        a[lower] = a[right]
        a[right] = pivot
        return right
```

如果 \(a_{left} > p\) 且 \(a_{right} \le p\)，该方法首先需要交换索引所引用的元素，随后可以通过推进两个索引来执行函数调用，如 (a) 所示。这会导致第一种递归情况，将问题规模减小两个单位。如果前一条件为 False，则该方法不会交换元素，并且至少会推进一个索引（从而减小问题规模），如 (b) 所示。如果 \(a_{left} \le p\)，它将增大左索引；如果 \(a_{right} > p\)，它必须减小右索引。随后，该方法可以使用更新后的索引调用自身。清单 5.13 展示了相应的代码，以及一个完成分区算法的包装方法。请注意，它与清单 5.12 相同，其中与循环相关的代码已被对递归函数的调用所替换。最后，该方法的运行时间为 O(n)，因为在最坏情况下，递归方法的运行时间可以由递推关系 T(n) = T(n - 1) + 1 来表征。

## 5.5 快速选择算法

快速选择算法同样由 Tony Hoare 开发，是一种基于 Hoare 分区方案的选择方法（参见第 5.4.2 节）。具体来说，它在未排序的列表中查找第 k 小的数（也称为第 k 阶统计量）。假设问题实例由数值输入列表 a、定义其中子列表的 lower 和 upper 索引，以及正整数 k 所定义。因此，该算法将在指定子列表中查找第 k 小的数。问题的大小是子列表的长度。问题的最小实例对应于只包含单个元素的列表。因此，当 lower 和 upper 索引相同时出现基准情况，此时该方法可以直接返回列表的元素。

对于较大的列表，该方法首先应用 Hoare 分区方案，将列表安排为三部分。第一个子列表包含列表中小于或等于所选“基准”元素的 a 的元素。随后是另一个仅包含基准的列表。最后，第三个列表包含 a 中大于基准的元素。

### 清单 5.14 尾递归快速选择算法。

```python
def quickselect(a, lower, upper, k):
    if lower == upper:
        return a[lower]
    else:
        pivot_index = partition_Hoare_wrapper(a, lower, upper)
        if pivot_index == k - 1:
            return a[pivot_index]
        elif pivot_index < k - 1:
            return quickselect(a, pivot_index + 1, upper, k)
        else:
            return quickselect(a, lower, pivot_index - 1, k)
```

令 \(i_p\) 表示基准的索引。由于实现 Hoare 分区方案的函数返回 \(i_p\)，我们可以检查它是否等于 \(k-1\)（因为索引从位置 0 开始，第 \(j\) 个元素出现在位置 \(j-1\)）。如果是，则基准将是 \(\mathbf{a}\) 中第 \(k\) 小的元素，该方法可在此基准情况处终止。此场景在图 5.8(a) 中有所说明。

在递归情况下，算法通过考虑基准左侧或右侧的子列表来缩小问题规模。如果 \(i_p > k - 1\)，则所查找元素的位置将小于 \(i_p\)。因此，算法可以专注于基准左侧的子列表，如图 5.8(b) 所示。相反，如果 \(i_p < k - 1\)，则算法将通过求解与基准右侧列表相关的子问题来继续，如 (c) 中所示。最后，清单 5.14 包含尾递归函数的一个实现。

算法的运行开销取决于分解后基准的位置。如果基准始终位于列表的中间位置，则运行时间可以由以下公式表征：

\(T(n) = \begin{cases} 1 & \text{if } n \le 1, \\ T(n/2) + cn & \text{if } n > 1, \end{cases}\)

因为算法需要求解规模约为原始问题一半的子问题，而执行分区的方法运行时间为线性时间。这是最佳情况场景，其中 \(T(n) \in \Theta(n)\)。但是，如果基准始终位于列表的一端，则



运行时成本由以下公式确定：

```
T(n) = \begin{cases} 
1 & \text{if } n \le 1, \\ 
T(n-1) + cn & \text{if } n > 1, \\ 
\end{cases}
```

这是一个二次函数（即，\(T(n) \in \Theta(n^2)\)）。这种情况对应于算法的最坏情况场景。

## 5.6 根查找的二分法算法

考虑一个定义在某个区间 \([a, b]\) 上的连续实值函数 \(f(x)\)。二分算法（也称为区间平分法、二分查找或二分法）是一种在 \((a, b)\) 区间内寻找 \(f(x)\) 根的近似值 \(\hat{z}\) 的策略。回顾一下，\(f(x)\) 的根（或零点）是使得 \(f(r) = 0\) 的值 \(r\)。

该问题的输入是区间的两端 \(a\) 和 \(b\)（其中 \(a \le b\)）、函数 \(f\)，以及一个决定近似精度的小值 \(\epsilon > 0\)。特别是，函数的输出 \(\hat{z}\) 将满足 \(|\hat{z} - r| \le \epsilon\)。因此，\(\epsilon\) 越小，近似效果越好。此外，输入的另一个前提是 \(f(a)\) 和 \(f(b)\) 必须异号。这保证了区间 \((a, b)\) 内存在一个根。最后，近似值 \(\hat{z}\) 定义为 \(a\) 和 \(b\) 之间的中点。换句话说，\(\hat{z} = (a + b)/2\)。

该方法通过在根必然存在的区间内逐步二分来工作。图 5.9 说明了该过程的几个步骤。在初始设置中，根位于近似值的左侧（\(r < \hat{z}\)）。因此，在下一步中，\(b\) 被更新为 \(\hat{z}\)，从而将区间减半。同样，在第 1 步，\(\hat{z} < r\)，并且 \(a\) 在下一步被赋值为 \(\hat{z}\) 的值。该过程重复应用，直到区间足够小，从而保证 \(\hat{z}\) 满足所需精度。

问题的规模取决于区间 \([a, b]\) 的长度，当 \(b - a \le 2\epsilon\) 时出现基本情况，此时方法返回 \(\hat{z} = (a + b)/2\)。请注意，该条件保证 \(|\hat{z} - r| \le \epsilon$，如图 5.10 所示。特别是，如果 \(\hat{z}\) 是区间 \([a, b]\) 的中点，那么 \(\hat{z}\) 和 \(r\) 之间的距离不能大于 \(\epsilon\)。此外，如果 \(f(\hat{z}) = 0\)（或 \(f(\hat{z})\) 足够小），该方法也可以平凡地返回 \(\hat{z}\)。

问题的分解涉及将其规模减半。这是通过用其中点 \(\hat{z}\) 替换区间 \([a, b]\) 的一端来实现的。由于新两端的符号必须不同，当 \(f(a)\) 和 \(f(\hat{z})\) 异号时，\(\hat{z}\) 应替换 \(b\)。否则，\(\hat{z}\) 将替换 \(a\)。这导致了清单 5.15 中的尾递归方法，它包含两个递归情况。代码使用函数 \(f(x) = x^2 - 2\)，它允许我们找到 \(\sqrt{2}\) 的近似值，因为它是 \(f(x)\) 的一个根。请注意，初始区间 \([0, 4]\) 包含 \(\sqrt{2}\)。最后，近似的误差将小于或等于 \(10^{-10}$（结果将精确到小数点右侧九位小数）。

![](img/b600ed831cda07dfedb629b85747f559_198_0.png)

### 图 5.9 二分算法的步骤。

## 5.7 伐木工问题

在这个问题中，一名伐木工需要从由 \(n\) 棵树组成的森林中收集 \(w\) 单位的木材。他有一台特殊的机器，可以在某个高度 \(h\) 处砍伐树木，从而收集高于 \(h\) 的树木部分的木材。假设 \(w\) 是一个整数（不超过森林中所有木材的总量），并且 \(n\) 棵树的高度（也是整数）通过列表 \(\mathbf{t}\) 指定。该问题的目标是找到最大的 \(h\) 值，使他能够收集至少 \(w\) 单位的木材。图 5.11 显示了 \(n = 20$ 时该问题的一个实例。

![](img/b600ed831cda07dfedb629b85747f559_199_0.png)

### 图 5.10 二分算法的基本情况 ($b - a \le 2\epsilon$)。

### 清单 5.15 二分算法。

```
def f(x):
    return x * x - 2

def bisection(a, b, f, epsilon):
    z = (a + b) / 2
    if f(z) == 0 or b - a <= 2 * epsilon:
        return z
    elif (f(a) > 0 and f(z) < 0) or (f(a) < 0 and f(z) > 0):
        return bisection(a, z, f, epsilon)
    else:
        return bisection(z, b, f, epsilon)

# Print an approximation of the square root of 2
print(bisection(0, 4, f, 10**(-10)))
```

棵树，其中最高的树高度为 \(H = 12$。如果目标是收集 10 单位的木材，那么伐木工应将切割机的高度设置为 \(h = 8$，此时收集的木材总量正好为 10 单位。如果目标是收集 7、8 或 9 单位的木材，最优高度 \(h\) 也将是 8。尽管伐木工将获得比最初要求更多的木材，但 \(h\) 不能更高，因为在高度 9 处切割只能提供 6 单位的木材。

从算法角度看，这个问题很有趣，因为它可以用多种方法求解。例如，可以先按高度递减顺序对树木进行排序，然后从最高到最低依次处理，直到得到最优高度。这个

目标：找到收集 (10) 单位木材的高度 (h)

![](img/b600ed831cda07dfedb629b85747f559_200_0.png)

### 图 5.11 伐木工问题的一个实例。

### 清单 5.16 计算在高度 h 处砍伐树木时收集的木材量的函数。

```
def compute_wood(t, h):
    if t == []:
        return 0
    else:
        if t[0] > h:
            return t[0] - h + compute_wood(t[1:], h)
        else:
            return compute_wood(t[1:], h)
```

方法将在 O(n log n) 时间内运行，如果应用归并排序或快速排序等通用排序算法（参见第 6 章）。由于高度是整数，可以应用计数排序等线性时间排序算法（参见练习 5.3），这将导致一个在 O(n + H) 时间内运行的解决方案。因此，如果 H 较小，这种方法可能更高效。

我们将现在介绍一个运行时间为 O(n log H) 的“二分查找”解决方案，它不依赖于对树木高度进行排序。首先，请注意，一种基本方法是从 h = H - 1 开始，然后逐单位减小 h，直到获得所需的木材量。

为简单起见，假设该方法计算每个新高度获得的木材量，与其他高度收集的量无关。这意味着计算从 n 棵树中收集的木材量需要大约 n 次操作。因此，总体而言，求解该问题的算法在最坏情况下需要 O(nH) 次操作（在每个可能的 H 个高度中，算法都需要执行 n 次计算）。特别是，在某个高度 h 处收集的木材量可以通过清单 5.16 中的线性递归函数获得（练习 11.2 提出实现该函数的尾递归版本）。如果树高列表为空，该方法在基本情况下返回零。递归处理列表中的第一个树高。如果它大于 h，则树会被砍伐，函数必须返回树高 t[0] 与 h 之间的差值，加上其余树木收集的木材量（通过递归调用）。如果树的高度小于或等于 h，则树不会被砍伐，该方法可以简单地返回其余树木收集的木材总量。

与逐单位减小 h 不同，以下算法使用类似于在列表中二分查找元素或二分法的策略。其思路是在区间 [0, H) 的中间开始搜索高度 h，并逐步将其减半，直到可以做出决定。因此，该方法可以接收树高和指定的木材量作为参数，以及指示解 h 所在位置的下限和上限。

问题的规模是上限和下限之间的差值（最初为 H）。如果它们具有相同的值，则出现第一个基本情况。在这种情况下，输出高度 h 将恰好是该值。否则，算法将计算一个“中间”高度，作为下限和上限的（整数）平均值。如果在该中间高度处砍伐树木所收集的木材总量等于目标 w，则该方法可以在另一个基本情况下返回该中间高度。

图 5.12 显示了算法使用的问题分解。原始问题在顶部图像中显示，给定了下限和上限索引。在计算中间高度 (\(h_m$) 处将收集的木材量后，存在两种可能的场景。首先，如果它大于 w，我们可以明确排除所有低于 \(h_m$ 的高度。因此，我们可以通过将下限替换为 \(h_m$ 来继续搜索最优高度（通过递归调用）。重要的是要注意，\(h_m$ 仍然可能是解，因为 \(h_m + 1$ 处收集的木材量可能



![](img/b600ed831cda07dfedb629b85747f559_202_0.png)

原始问题

![](img/b600ed831cda07dfedb629b85747f559_202_1.png)

子问题：中间处的木材 > w

![](img/b600ed831cda07dfedb629b85747f559_202_2.png)

子问题：中间处的木材 < w

图 5.12 砍木工问题的分解。

### 清单 5.17 砍木工问题的二分查找算法。

```
def collect_wood(t, wood, lower, upper):
    middle_h = (lower + upper) // 2
    wood_at_middle = compute_wood(t, middle_h)
    if wood_at_middle == wood or lower == upper:
        return middle_h
    elif lower == upper - 1:
        if compute_wood(t, upper) >= wood:
            return upper
        else:
            return lower
    elif wood_at_middle > wood:
        return collect_wood(t, wood, middle_h, upper)
    else:
        return collect_wood(t, wood, lower, middle_h - 1)
```

小于所需的木材量 w。第二种情况发生在 h_m 处收集的木材少于 w 时。在这种情况下，我们可以丢弃所有大于或等于 h_m 的高度，因为砍木工无法获得足够的木材。因此，相关的递归情况可以通过将上限替换为 h_m - 1 来调用该方法。

最后，在之前的分解中，当上限仅比下限大一个单位时，中间高度等于下限。在这种情况下，第一个递归情况不会减小问题的规模（限制不会变化）。因此，算法需要一个额外的基础情况才能正常工作。当出现这种情况时，该方法必须返回下限或上限中的一个。特别是，如果与上限相关的木材量大于或等于 w，那么上限就是正确结果。否则，将是下限。

清单 5.17 显示了与上述基础情况和递归情况相关的代码。最后，图 5.13 显示了解决图 5.11 中实例所需的步骤。步骤 1 显示了一个初始情况，其中下限为零，上限为 H = max{t_i, for i = 1, ..., n}。步骤 2 和 3 分别与应用第一个和第二个递归情况相关。最后，步骤 4 应用了额外的基础情况，因为上限（8）仅比下限（7）大一个单位。解为 h = 8，因为在该高度下，砍木工获得了所需的木材量（10 个单位）。

![](img/b600ed831cda07dfedb629b85747f559_204_0.png)

图 5.13 二分查找算法解决砍木工问题实例的步骤，其中 w = 10。

## 5.8 欧几里得算法

历史上开发的第一批算法之一被称为欧几里得算法，以古希腊数学家欧几里得命名，他首次在《几何原本》（约公元前 300 年）中描述了该算法。其目的是求两个非负整数 m 和 n（两者不能同时为零）的最大公约数（gcd），即能同时整除 m 和 n 的最大正整数 k（也就是说，m/k 和 n/k 都是整数）。例如，20 和 24 的最大公约数是 4。它也可以理解为 m 和 n 的公共质因数的乘积。对于 m = 20 = 2 · 2 · 5 和 n = 24 = 2 · 2 · 2 · 3，公共因数的乘积为 2 · 2 = 4。

该方法有几个版本。原始版本对应于以下函数：

```
gcd1(m, n) = {
    n               if m = 0,
    gcd1(n, m)      if m > n,
    gcd1(m, n - m)  otherwise,
}
(5.2)
```

### 清单 5.18 计算两个非负整数最大公约数的欧几里得算法。

```
def gcd1(m, n):
    if m == 0:
        return n
    elif m > n:
        return gcd1(n, m)
    else:
        return gcd1(m, n - m)
```

可以按清单 5.18 所示进行编码。首先，它是尾递归的，因为在递归情况下返回函数调用的值。此外，请注意，该方法在基础情况下返回参数的值，这在许多尾递归函数中很常见。特别是，n > 0 和 0 的最大公约数显然是 n，因为 n 可以同时整除 n 和 0。第一个递归情况只是交换参数的顺序。这保证了在到达第二个递归情况时，第一个参数将大于或等于第二个参数。在这个最后的递归情况下，将问题规模（取决于 m 和 n）减小一个单位或将其除以二都不奏效。相反，递归情况通过减去 m 来减小第二个参数（请注意，由于 n >= m，因此 n - m >= 0）。它实现了以下数学性质：

gcd(m,n) = gcd(m, n-m),

这并不立即显而易见。可以按以下方式证明其成立。假设 n >= m，并设 m = az，n = bz，其中 z = gcd(m, n) 表示 n 和 m 中公共质因数的乘积，且 a <= b。这意味着 a 和 b 没有公共质因数。此外，设 b = a + c。在这种情况下，我们可以将 n 和 m 表示为：

n = bz = (a + c)z = (a_1 * ... * a_k + c_1 * ... * c_y)z,
m = (a_1 * ... * a_k)z,

其中 a_1, ... a_k 和 c_1, ... c_y 分别是 a 和 c 的质因数。证明的关键在于 a 和 c 不能共享质因数（即 a_i != c_j），因为如果它们共享，则可以从括号中提取出来（在 (5.4) 中），这意味着 a 和 b 共享那些公共质因数，这与假设矛盾。如果 a 和 c 不共享质因数，则 $z = gcd(az, cz)$，我们可以得出：

$gcd(az, bz) = z = gcd(az, cz) \Rightarrow gcd(m, n) = gcd(m, n - m)$.

此外，还可以证明该算法保证能到达基础情况，因为参数值会不断减小，直到其中一个为 0。对于 $m = 20$ 和 $n = 24$，该方法进行了以下递归调用：

```
gcd1(20, 24)
= gcd1(20, 4)
= gcd1(4, 20)
= gcd1(4, 16)
= gcd1(4, 12)
= gcd1(4, 8)
= gcd1(4, 4)
= gcd1(4, 0)
= gcd1(0, 4) = 4.
```

由于尾递归函数不操作递归调用的结果，它们都返回相同的值，该值在基础情况下获得（$gcd_1(0, 4) = 4$）。因此，尾递归函数本质上定义了参数集之间的关系。例如，在 (5.6) 中，对 (20, 24)、(20, 4) 等都与值 4 相关。最后，目前仍在使用的一个更高效版本是：

$gcd_2(m, n) = \begin{cases} n & \text{if } m = 0, \\ gcd_2(n \% m, m) & \text{if } m \neq 0. \end{cases}$

递归情况下性质的证明与 (5.3) 的证明类似。假设 $n \ge m$，并设 $m = az$，$n = bz$，其中 $z$ 是 $n$ 和 $m$ 中公共质因数的乘积，且 $a \le b$。这意味着 $a$ 和 $b$ 没有公共质因数。此外，设 $b = qa + r$，其中 $q$ 和 $r$ 分别是 $b/a$ 的商和余数。这个证明的关键在于 $a$ 和 $r$ 不能共享公共质因数，因为否则它们也将是 $b$ 的质因数，而这是不可能的，因为 $a$ 和 $b$ 没有公共质因数。这意味着 $z = gcd(rz, az)$。因此，我们可以得出：

$gcd(az, bz) = z = gcd(rz, az) \Rightarrow gcd(m, n) = gcd(n \% m, m)$.

![](img/b600ed831cda07dfedb629b85747f559_207_0.png)

图 5.14 计数排序算法的步骤。

## 5.9 练习

练习 5.1 — 定义并编码布尔线性和尾递归函数，以确定非负整数 n 是否包含奇数位。

练习 5.2 — 以格式化样式显示多项式比通过列表更令人愉悦。编写一个方法，接收长度为 n 的列表，表示次数为 n - 1 的多项式，并以格式化样式打印它。例如，给定输入列表 p = [3, -5, 0, 1]，对应于 x^3 - 5x + 1（即，p_i 是与项 x^i 相关的系数），该方法应打印类似于：+ 1x^3 - 5x^1 + 3 的一行。假设 p_{n-1} != 0，除非多项式是常数 0。最后，指定其渐近计算成本。

练习 5.3 — “计数排序”算法是一种对范围 [0, k) 中的 n 个整数列表 a 进行排序的方法，其中 k 通常较小。该方法在 O(n + k) 时间内运行，这意味着如果 k ∈ O(n)，则它在 O(n) 时间内运行。给定 a，该方法创建一个新列表 b，其中包含 a 中每个整数的出现次数，如图 5.14 步骤 1 所示。例如，b_2 = 4，因为整数 2 在 a 中出现了四次。实现一个尾递归过程，接收列表 a 和 b（初始化为零），并用 a 中整数的出现次数填充列表 b。此外，实现一个线性递归函数，接收整数出现次数列表 b，并返回一个新列表（c），它是 a 的排序版本，如图 5.14 步骤 2 所示。





最后，实现一个函数，按顺序调用前两个方法，以实现计数排序算法的一个版本，并指定其渐近计算开销。

### **练习 5.4** — 实现清单 5.8 的一个替代版本，该版本不使用 upper 参数。最后，指定其渐近计算开销。

### **练习 5.5** — 在 Python 中实现一个布尔“二分查找”函数，它仅指示元素 x 是否出现在列表 a 中。该函数将只有两个输入参数：x 和 a，并基于将问题分解为另一个规模减半的问题。最后，指定其渐近计算开销。

### **练习 5.6** — 编写一个函数，在二叉搜索树 T 中查找具有最小键的项目，T 被定义为四个组件的列表，如第 5.3 节所述。

### **练习 5.7** — 设 a 为一个不同整数的有序列表（升序排列）。本问题的目标是高效查找等于其在列表中的位置（即索引）的元素。换句话说，我们要找到满足 ai = i 的元素。例如，如果 a = [-3, -1, 2, 5, 6, 7, 9]，则该方法的输出将为 2，因为 a2 = 2。请注意，列表的第一个元素位于位置 0。为简化起见，假设 a 最多只有一个元素满足 ai = i。如果列表中不包含任何满足该属性的元素，则该函数将返回值 -1。最后，指定其渐近计算开销。

### **练习 5.8** — 设 a 为一个包含 n 个整数的列表，排列方式使得偶数出现在奇数之前（任何偶数的索引都小于任何奇数的索引），例如，a = [2, -4, 10, 8, 0, 12, 9, 3, -15, 3, 1]。以下问题的目标是开发一个高效的递归算法，用于确定与偶数关联的最大索引。换句话说，索引 i 使得 ai 为偶数，但对于任何 j > i，aj 都为奇数。对于示例，该方法将返回 i = 5，因为 a5 = 12 是偶数，但 a6 = 9 是奇数（a7、a8 等等也是如此）。如果 a 不包含偶数，则结果为 -1，而如果它完全由偶数组成，则输出为 n - 1。最后，指定其渐近计算开销。

![](img/b600ed831cda07dfedb629b85747f559_209_0.png)

图 5.15 牛顿法的主要思想。

### **练习 5.9** — 牛顿法是一种用于寻找可微实值函数 $f(x)$ 的根的越来越好的近似值的方法。它基于以下递归规则：

\(x_n = x_{n-1} - \frac{f(x_{n-1})}{f'(x_{n-1})}\)

该规则在图 5.15 中以几何方式解释。假设我们有一个函数 $f(x)$ 根 $r$ 的初始近似值 $x_{n-1}$。该过程在 $x_{n-1}$ 处找到 $f(x)$ 的切线，并计算 $r$ 的一个新近似值（$x_n$），即直线与 X 轴交叉处的 $x$ 值（注意 $x_n$ 更接近 $r$）。因此，从某个初始值 $x_0$ 开始，应用递归规则 $n$ 步后，$\hat{x} = x_n$ 将是 $f(x)$ 根的近似值。

例如，该过程可用于在仅几步内获得数字平方根的非常准确的近似值。假设我们想计算 $\sqrt{a}$，它是某个未知值 $x$。在这种情况下，我们有以下恒等式：$x = \sqrt{a}$，其中 $x^2 = a$，这意味着 $x^2 - a = 0$。因此，函数 $x^2 - a$ 的根将是 $a$ 的平方根。在这种情况下，与牛顿法相关的递归公式是：

\(x_n = x_{n-1} - \frac{x_{n-1}^2 + a}{2x_{n-1}}.\) (5.8)

实现线性和尾递归函数，接收值 $a$、$\sqrt{a}$ 的初始正估计值 $x_0$ 以及一定数量的步骤 $n$，并通过应用 (5.8) $n$ 次返回 $\sqrt{a}$ 的最终估计值 $\hat{z} = x_n$。最后，指定其渐近计算开销。

# 多重递归 I：分治法

> Διαίρει και βασίλευε（分治法）。
> ——马其顿的腓力二世

递归相对于迭代的优势（参见第 10.3.5 节）主要归功于使用多重递归的可能性。基于这种递归类型的方法在至少一个递归案例中多次调用自身。因此，这些算法解决不止一个更简单的自相似问题，并且必须合并、扩展和/或修改其结果，以获得原问题的解。

本书用三章篇幅讲解多重递归，并且全书还包含其他示例。在本章中，我们将介绍一类基于多重递归的重要算法，这些算法通过将问题规模除以某个常数来分解问题。这些算法被认为遵循“分治法”方法，这是最重要的算法设计范式之一。它可以被视为一种通用的问题求解策略，即将问题分解为若干个规模为原问题一部分的自相似子问题。因此，该方法与递归密切相关（迭代算法也可以遵循分治策略），因为它依赖于递归问题分解（参见图 1.4）。清单 1.2 中的函数和清单 1.5 中的第三个方法构成了这种算法设计方法的示例。

在某些参考资料中，“分治法”术语也应用于基于单个子问题分解的算法

清单 6.1 判断列表是否按升序排序的函数。

```
def is_list_sorted(a):
    n = len(a)
    if n < 1:
        return True
    else:
        return (is_list_sorted(a[0:n // 2])
                and a[n // 2 - 1] <= a[n // 2])
            and is_list_sorted(a[n // 2:n]))
```

规模为原问题一半（该方法只会调用自身一次）。然而，许多作者认为该术语仅应在解决方案依赖于将问题分解为两个或多个子问题时才使用。本书采用后一种惯例。因此，只调用自身一次、将问题规模减半的方法已在前面章节中介绍（主要在第 5 章）。以下各节描述了经典的递归分治算法。

## 6.1 列表是否按升序排序？

在本问题中，输入是一个包含 n 个项目的列表 a，这些项目可以通过 ≤ 运算符（或允许我们通过实现全序二元关系来比较元素的某个函数）进行排序，输出是一个可以表示为以下形式的布尔值：

\(f(a) = \wedge_{i=0}^{n-2} (a_i \le a_{i+1}).\) (6.1)

因此，当列表中的元素以（非严格）递增或非递减顺序出现时，结果为 True。

该问题的规模是列表中的元素数量。如果列表包含一个元素，则结果显然为 True。此外，我们可以认为空列表也是有序的。

该问题可以通过一种线性递归方法来解决，该方法在分解阶段将问题规模减少一个单位。然而，我们将介绍一种解决方案，它通过将输入列表分为两半来分解问题，并导致 (6.1) 的以下划分：

\( f(\mathbf{a}) = (a_0 \le a_1) \wedge \dots \wedge (a_{\lfloor n/2 \rfloor - 2} \le a_{\lfloor n/2 \rfloor - 1}) \)

\( \wedge (a_{\lfloor n/2 \rfloor - 1} \le a_{\lfloor n/2 \rfloor}) \wedge (a_{\lfloor n/2 \rfloor} \le a_{\lfloor n/2 \rfloor + 1}) \wedge \dots \wedge (a_{n-2} \le a_{n-1}). \)

显然，如果列表按升序排序，那么两半也必须按升序排序。因此，该方法可以对两个相应的子列表各调用自身一次，并对其结果执行逻辑 AND 操作。最后，子问题结果的组合需要一个额外的步骤。特别是，第一个子列表的最后一个元素 \( (a_{\lfloor n/2 \rfloor - 1}) \) 必须小于或等于第二个子列表的第一个元素 \( (a_{\lfloor n/2 \rfloor}) \)。此条件在递归案例中还需要另一个 AND 操作。清单 6.1 显示了该方法的一个可能实现，其运行时间为 \( O(n) \)，因为其成本由以下公式表征：

\( T(n) = \begin{cases} 1 & \text{if } n \le 1, \\ 2T(n/2) + 1 & \text{if } n > 1. \end{cases} \)

## 6.2 排序

对一般列表（或数组、序列等）进行排序是计算机科学中研究最多的问题之一。它可以通过许多算法来解决，这些算法可用于介绍与计算复杂度和运行时分析、算法设计范式或数据结构相关的基本概念。本章介绍的排序算法将假设问题的输入是一个包含 n 个实数的列表 \(\mathbf{a}\)。输出是元素的重新排列（或排列），它提供另一个列表 \(\mathbf{a}'\)，其中 \(a'_i \le a'_{i+1}\)，对于 \(i = 0, \dots, n - 2\)（\(\le\) 可以被视为一个布尔函数，允许我们确定一个元素是否在另一个元素之前，实现全序二元关系）。选择实数作为列表元素的类型意味着算法需要通过 \(\le\) 进行比较。可以证明，任何解决此问题的算法都需要 \(\Omega(n \log n)\) 次比较（即，至少使用 \(\le\) 进行 \(n \log n\) 量级的决策）。最后，存在对列表进行排序且不需要比较元素的算法，它们需要 \(\Omega(n)\) 次操作。但是，列表的元素必须满足某些条件才能应用这些算法。例如，“计数



![](img/b600ed831cda07dfedb629b85747f559_214_0.png)

图 6.1 归并排序算法。

"sort" 算法对属于小区间 [0, k] 的整数进行排序（参见练习 5.3）。

### 6.2.1 归并排序算法

归并排序算法是展示分治法潜力的最广泛使用的示例之一。尽管许多排序算法在最坏情况下的运行时间为 O(n^2)（参见第 4.4.1 节和练习 4.17），但归并排序算法的运行时间为 Θ(n log n)。换句话说，从计算复杂性角度来看，其效率是最优的。

问题的规模是列表的长度（n）。当 n ≤ 1 时出现最小实例，此时算法可以直接返回输入列表。在递归情况下，算法通过以下方式分解问题：

### 清单 6.2 归并排序方法。

```
def merge_sort(a):
    n = len(a)
    if n <= 1:
        return a
    else:
        a1 = merge_sort(a[0:n // 2])
        a2 = merge_sort(a[n // 2:n])
        return merge(a1, a2)
```

将输入列表分为两半，从而产生两个不同的子问题，其规模大约是原问题的一半。下图展示了与该算法相关的递归思维的具体示例：

| 输入 | 结果 |
|---|---|
| [7, 3, 4, 8, 4, 6, 4, 6] | [3, 4, 4, 4, 6, 6, 7, 8] |
| [7, 3, 4, 8] | [3, 4, 7, 8] |
| [4, 6, 4, 6] | [4, 4, 6, 6] |

与之前的示例相比，递归情况更复杂，因为最终的有序列表无法通过简单操作（例如，加法、计算两个数的最大值、连接两个列表等）获得。在这种情况下，有必要解决一个新问题，以便合并子问题的解。特别是，递归情况需要将两个有序列表（子问题的输出）“合并”，以生成最终的有序列表。假设我们有一个名为 `merge` 的函数来解决这个问题（见下文），清单 6.2 中的简洁代码实现了归并排序方法。请注意代码的可读性和算法的简洁性，它们完美符合分治策略。

该算法的运行开销为：

```
T(n) = \begin{cases} 1 & \text{if } n <= 1, \\ 2T(n/2) + f(n) & \text{if } n > 1, \end{cases}
```

我们还假设列表的划分可以在常数次操作内完成。换句话说，我们认为可以在 Θ(1) 时间内获得 a[0:n/2] 和 a[n/2:n]。此外，f(n) 衡量合并方法将两个长度约为 n/2 的有序列表合并所需的操作次数。在这种情况下，根据主定理（参见 (3.28)），如果 f(n) 是线性函数，归并排序算法将以（最优）的 Θ(n log n) 阶运行。我们很快就会看到，确实可以在线性时间内解决合并问题。一般来说，面对类似问题时，算法设计师会将精力集中在开发最高效的合并方法上，这可能会降低分治算法的增长阶。

合并问题的输入是两个有序列表 a 和 b，长度分别为 n_a 和 n_b。输出是另一个长度为 n = n_a + n_b 的有序列表。我们可以将问题的规模解释为算法返回平凡答案所需的操作次数。在这种情况下，问题的规模是 m = min(n_a, n_b)，因为如果其中一个列表为空，问题的解显然是另一个列表。这构成了基本情况。对于递归情况，我们可以使用前一个示例中使用的子列表的以下图表：

| 输入 | 结果 |
| :--- | :--- |
| ([3, 4, 7, 8], [4, 4, 6, 6]) | [3, 4, 4, 4, 6, 6, 7, 8] |
| ([4, 7, 8], [4, 4, 6, 6]) | [4, 4, 4, 6, 6, 7, 8] |
| | 连接 [3] |

分解通过丢弃任一列表中的最小元素，将问题规模减小一个单位。自然，它必须出现在列表的初始位置，因为列表按升序排列。在示例中，最小元素（3）位于第一个输入列表中。显然，递归情况只需将此元素与子问题的结果连接起来。清单 6.3 显示了相应的代码。其运行开销由以下函数表征：

```
T(m) = \begin{cases} 1 & \text{if } m = 0, \\ T(m-1) + 1 & \text{if } m > 0, \end{cases}
```

假设列表的尾部（即 x[1:]）可以在常数时间内获得。由于其非递归表达式为 T(m) = m + 1，merge 函数

### 清单 6.3 合并两个有序列表的方法。

```
# lists a and b are sorted in ascending order
def merge(a, b):
    if a == []:
        return b
    elif b == []:
        return a
    else:
        if a[0] < b[0]:
            return [a[0]] + merge(a[1:], b)
        else:
            return [b[0]] + merge(a, b[1:])
```

关于 m 和 n 以线性时间运行，这意味着归并排序算法以 Θ(n log n) 运行。

### 6.2.2 快速排序算法

快速排序算法是 Tony Hoare 开发的另一种方法。它基于分治法，并因其显著的效率而得名。与归并排序算法不同，其最坏情况下的运行时间为 O(n^2)。然而，在最佳和平均情况下，它以 Θ(n log n) 时间运行，在实践中可能比归并排序算法快几倍。

要理解两种方法的区别，请注意归并排序中的分解很容易。特别是，输入列表可以通过简单使用适当的索引范围 [0:n/2 和 n/2:n] 分为两半。然而，合并子问题的结果需要解决另一个问题（合并），这并不立即简单。相比之下，在快速排序算法中，分解很难，但合并阶段不仅平凡，而且在某些实现中甚至可能不需要。

具体来说，快速排序的分解不是简单地将列表分为两半，而是使用类似于第 5.4 节中介绍的分区方案来转换输入。图 6.2 说明了这种分解类型，其中原始列表中的子列表由一个基准值分隔（基准值右侧的子列表包含小于或等于基准值的元素，左侧的子列表由大于基准值的数字组成）。基于前面分解的具体递归图表可能是：

![](img/b600ed831cda07dfedb629b85747f559_218_0.png)

图 6.2 快速排序算法的分解。

![](img/b600ed831cda07dfedb629b85747f559_218_1.png)

图表清楚地表明，对原始列表进行排序只需通过递归调用求解两个子问题，并连接排序后的子列表，同时在它们之间保持基准值。因此，递归求解子问题后，各自解的组合非常直接。最后，关于这种分解的一个重要细节是，基准值从包含小于或等于它的元素的列表中被移除。这是为了保证子问题的规模确实小于原问题的规模所必需的。

清单 6.4 实现了基于第 5.4.1 节中描述的基本分区方案的方法的一个较慢变体。首先，它检查输入是否对应基本情况（与归并排序方法中的相同）。在递归情况下，常见的策略是将基准值视为列表的第一个元素。使用此选择时，最坏情况发生在输入列表已经排序时。此外，如果输入

### 清单 6.4 快速排序算法的变体。

```
def quicksort_variant(a):
    n = len(a)
    if n <= 1:
        return a
    else:
        pivot = a[n // 2]
        v1 = get_smaller_than_or_equal_to(a, pivot)
        v1.remove(pivot)
        v2 = get_greater_than(a, pivot)
        return (quicksort_variant(v1) + [pivot]
                + quicksort_variant(v2))
```

几乎已排序。由于这些情况在实践中可能频繁发生，该函数改用输入列表的中间元素作为基准值。随后，该方法获取与分解相关的两个子列表（从包含基准值的子列表中移除基准值），最后连接子问题的结果，在它们之间保留基准值。

清单 6.2 中的归并排序方法和清单 6.4 中的快速排序函数不会修改输入列表，而是在新列表中返回结果，这需要两倍的存储空间。这类算法称为“非原地”。相反，可以实现覆盖输入列表的变体，无需为长度为 n 的完整列表分配存储空间。这些算法称为“原地”。清单 6.5 显示了快速排序算法的一个原地变体，它使用 lower 和 upper 限制来指示原始列表中子列表的边界。代码包括清单 5.13 中描述的 Hoare 分区方法的递归版本（当然，也可以使用更高效的迭代版本），该方法执行问题的分解。





该算法的运行成本分析与快速选择算法类似。主要区别在于，快速排序不是求解一个子问题，而是调用自身两次。当基准值始终位于列表中间位置时，会出现最佳情况。在这种情况下，运行时间可以表示为：

```
T(n) = \begin{cases} 1 & \text{if } n \le 1, \\ 2T(n/2) + cn & \text{if } n > 1, \end{cases}
```

其中 \( T(n) \in \Theta(n \log n) \)。相反，当基准值始终位于列表的一端时，会出现最坏情况。在这种情况下，运行成本由以下公式确定：

```
T(n) = \begin{cases} 1 & \text{if } n \le 1, \\ T(n-1) + cn & \text{if } n > 1, \end{cases}
```

这是一个二次函数（\( T(n) \in \Theta(n^2) \)）。

## 6.3 列表中的多数元素

如果列表中超过一半的条目相同，则称该列表具有“多数元素”。在这个经典问题中，目标是确定长度为 n 的列表 a 是否具有多数元素，如果有，则找出该元素。此外，问题假设元素只能使用相等（==）运算符在 \(\Theta(1)\)（常数）时间内进行比较。换句话说，我们不允许通过 <、>、\(\le\) 或 \(\ge\) 等关系来比较它们（示例将使用整数，但不使用这些运算符）。

有几种分治法变体可以解决这个问题。我们将考虑一种方法，它返回一个元组（也可以是列表），包含三个值，用于指示：

- a) 列表是否包含多数元素（布尔值）。
- b) 如果存在，则为多数元素。否则该值无关紧要（函数可以简单地返回 None）。
- c) 多数元素出现的次数（如果不存在则为 0）。

问题的规模为 n。第一个基本情况可以对应于空列表，此时结果将是元组 (False, x, 0)。值 x 无关紧要。此外，如果列表包含一个元素，则函数将返回 (True, a[0], 1)。

递归情况可以依赖于将列表分解为两半，并求解相应的子问题。我们可以通过具体示例形成初始递归图，以了解如何合并子问题的解。例如：

| 输入 | 结果 |
| :--- | :--- |
| a = [4, 4, 5, 1, 4, 2, 4, 3] | (False, -, 0) |
| b = [4, 4, 5, 1] | (False, -, 0) |
| c = [4, 2, 4, 3] | (False, -, 0) |

在这种情况下，两个子问题的结果均为 False，这意味着输入列表不能包含多数元素（尽管示例中元素 4 出现了恰好 n/2 次，但这不足以产生真结果）。一般来说，可以如下说明。首先，初始列表被分为长度为 ⌊n/2⌋ 的子列表 b 和另一个长度为 ⌊n/2⌋ 的子列表 c，无论 n 是偶数还是奇数，因为 n = ⌊n/2⌋ + ⌊n/2⌋。如果两个子问题的结果均为 False，则一个元素在 b 中最多出现 ⌊⌊n/2⌋/2⌋ 次，在 c 中最多出现 ⌊⌊n/2⌋/2⌋ 次。将这些数量相加得到：

```
\left\lfloor \frac{\lfloor n/2 \rfloor}{2} \right\rfloor + \left\lfloor \frac{\lfloor n/2 \rfloor}{2} \right\rfloor \le \frac{\lfloor n/2 \rfloor + \lfloor n/2 \rfloor}{2} = \frac{\lfloor n/2 \rfloor}{2} \le \frac{n}{2}.
```

因此，我们可以得出结论：一个元素在初始列表中出现次数不能超过 n/2 次。

另一个具体图示可能是：

| 输入 | 结果 |
| :--- | :--- |
| a = [4, 4, 5, 4, 1, 2, 4, 3] | (False, -, 0) |
| b = [4, 4, 5, 4] | (True, 4, 3) |
| c = [1, 2, 4, 3] | (False, -, 0) |

### 清单 6.6 统计元素在列表中出现次数的代码

```
def occurrences_in_list(a, x):
    if a == []:
        return 0
    else:
        return int(a[0] == x) + occurrences_in_list(a[1:], x)
```

在这种情况下，元素 4 在第一个子列表中出现三次，因此是多数元素，因为 3 > n/2 = 2。因此，算法必须统计 4 在第二个列表中出现的次数（记为 #(c, 4)），以确定它是否也是初始列表 a 的多数元素。这可以通过一个简单的线性递归函数（参见清单 6.6）来计算，该函数接收输入列表 a 和元素 x。如果 a 为空，结果显然是 0。否则，输出可以由对 a 的尾部（a1..n-1）和 x 应用该方法组成，并且仅当 a[0] = x 时才加上一个单位。

清单 6.7 展示了解决多数元素问题的函数的一个可能实现。第 3-6 行对应基本情况。第 8 行和第 9 行将输入列表分解为两半。第 11 行在第一个子列表上调用该方法，如果存在多数元素（第 12 行），则第 13 行计算该元素在第二个子列表中出现的次数。如果该元素的总出现次数（在两个子列表中）大于 n/2（第 14 行），则该方法在第 15 行返回一个元组，其值为：True、多数元素以及它在输入列表中出现的次数。第 17-21 行类似，但交换了子列表的角色。最后，如果函数尚未返回，则列表不包含多数元素（第 23 行）。

在递归情况下，该方法需要对输入列表的一半调用自身两次，还需要计算两个长度约为 n/2 的子列表上某个元素的出现次数。由于最后这个辅助函数在线性时间内运行，该方法的时间复杂度可以表示为：

\(T(n) = \begin{cases} 1 & \text{if } n \le 1, \\ 2T(n/2) + cn & \text{if } n > 1. \end{cases}\)

### 清单 6.7 解决多数元素问题的代码

```
def majority_element_in_list(a):
    n = len(a)
    if n == 0:
        return (False, None, 0)
    elif n == 1:
        return (True, a[0], 1)
    else:
        b = a[0:n // 2]
        c = a[n // 2:n]
        t = majority_element_in_list(b)
        if t[0]:
            occurrences = occurrences_in_list(c, t[1])
            if t[2] + occurrences > n / 2:
                return (True, t[1], t[2] + occurrences)
        t = majority_element_in_list(c)
        if t[0]:
            occurrences = occurrences_in_list(b, t[1])
            if t[2] + occurrences > n / 2:
                return (True, t[1], t[2] + occurrences)
        return (False, None, 0)
```

因此，该算法的增长阶为 $\Theta(n \log n)$（参见 (3.28)）。最后，该问题可以通过 Boyer–Moore 多数投票算法在线性时间内解决。

## 6.4 快速整数乘法

学校中教授的用于相乘两个非负 n 位整数的经典算法需要 $n^2$ 次位对位乘法。在本节中，我们将分析 Karatsuba 算法，这是一种更快的方法。该方法可以应用于任何进制表示的数字，但我们将专注于二进制数的乘法。特别是，设 $x$ 和 $y$ 是两个非负整数，分别由 $b_x$ 和 $b_y$ 位表示。应用分治方法，每个二进制数可以按如下方式分成两部分：

$x = a \cdot 2^{2m} + b,$
$y = c \cdot 2^{2m} + d,$
(6.2)

其中 \( m = \min(\lfloor b_x/2 \rfloor, \lfloor b_y/2 \rfloor) \)。例如，对于 \( x = 594 \) 和 \( y = 69 \)，分解如下：

\( x = 1001010010_2 = \overbrace{1001010}^{a=74} \overbrace{010}^{b=2} = 74 \cdot 2^3 + 2, \\
\( y = 1000101_2 = \overbrace{1000}^{c=8} \overbrace{101}^{d=5} = 8 \cdot 2^3 + 5, \)

其中 \( b_x = 10, b_y = 7, m = 3, a = 74, b = 2, c = 8, \text{和 } d = 5 \)。因此，较小的数字（在此例中为 \( y \））被分成两部分，具有（大约）相同数量的位，而与低有效部分（\( b \) 和 \( d \)）相关的数字用相同数量的位表示。

在许多编程语言中，可以通过依赖位移运算来计算 \( a, b, c, \text{和 } d \) 的值。在 Python 中，可以通过 << 和 >> 运算符来执行。一方面，\( (x << m) \) 等价于 \( x 2^m \)，它将 \( x \) 的位向左移动 \( m \) 次，追加 \( m \) 个最低有效零。另一方面，\( (x >> m) \) 执行 \( \lfloor x/2^m \rfloor \)，将 \( x \) 的位向右移动 \( m \) 次，丢弃这 \( m \) 位。因此，这些位运算对于乘以（或执行整数除以）2 的幂非常有用，可以按如下方式用于根据 (6.2) 分解 \( x \) 和 \( y \)：

```
a = x >> m,
b = x - (a << m),
c = y >> m,
d = y - (c << m),
```

由于运算符优先级规则，括号是必要的。

根据分解，\( x \) 和 \( y \) 的乘积可以写成：

\( xy = (a \cdot 2^m + b)(c \cdot 2^m + d) = ac 2^{2m} + (ad + bc) 2^m + bd. \quad (6.3) \)

这种初始（朴素）方法可以将原始问题（乘法）分解为四个较小的子问题：\( ac, ad, bc, \text{和 } bd \)，可以通过四次递归调用来计算（我们可以忽略乘以 2 的幂的开销，因为这些可以作为位移非常高效地实现）。然而，它并不比



## 清单 6.8 乘以两个非负整数的卡拉图巴快速算法

```
def number_of_bits(n):
    if n < 2:
        return 1
    else:
        return 1 + number_of_bits(n >> 1)

def multiply_karatsuba(x, y):
    if x == 0 or y == 0:
        return 0
    elif x == 1:
        return y
    elif y == 1:
        return x
    else:
        n_bits_x = number_of_bits(x)
        n_bits_y = number_of_bits(y)
        m = min(n_bits_x // 2, n_bits_y // 2)
        a = x >> m
        b = x - (a << m)
        c = y >> m
        d = y - (c << m)
        ac = multiply_karatsuba(a, c)
        bd = multiply_karatsuba(b, d)
        t = multiply_karatsuba(a + b, c + d) - ac - bd
        return (ac << (2 * m)) + (t << m) + bd
```

“学校”方法，因为它对两个 n 位数也需要 n^2 次位对位乘法。卡拉图巴提出的算法能够通过重排项并包含更多加法/减法运算，将此数量减少到大约 n^1.585，这些运算在渐近计算复杂度方面可忽略不计。特别是，乘积 xy 可以重新表述为：

xy = ac2^{2m} + [(a+b)(c+d) - ac - bd]2^m + bd, (6.4)

这只需要三个更简单的乘积：ac、bd 和 (a+b)(c+d)，从而产生一个只进行三次递归调用的更快算法。

清单 6.8 实现了卡拉图巴方法，其中包含一个辅助函数，用于计算非负整数 n 的二进制表示的位数（对于 \(n \ge 1\)，该位数等于 \(\lfloor \log_2 n \rfloor + 1\)）。问题的规模可以是 \(\min(b_x, b_y)\)。因此，基础情况可以检查输入是否等于零或一，这会导致平凡结果。递归情况实现 (6.4)，使用三次递归调用。

关于其效率，假设两个输入具有相同的位数 n，且 n 是 2 的幂（即 n = 2^k）。我们可以做此假设，因为始终可以向输入整数前面追加 0 位，直到满足该假设。在这种情况下，算法的运行时间由以下公式表征：

```
T(n) = \begin{cases} 1 & \text{if } n \le 1, \\ 3T(n/2) + cn + d & \text{if } n > 1. \end{cases}
```

项 cn + d 归因于加法、减法、移位操作以及对 number_of_bits 的调用，这些操作相对于 n 以线性时间执行。应用主定理，T(n) \in \Theta(n^{\log_2 3}) = \Theta(n^{1.585...})。因此，该方法比与 (6.3) 相关的方法更高效，后者的计算成本由以下公式描述：

```
T(n) = \begin{cases} 1 & \text{if } n \le 1, \\ 4T(n/2) + cn + f & \text{if } n > 1. \end{cases}
```

其中 T(n) \in \Theta(n^2)。

与“学校”方法相比，卡拉图巴算法计算的乘法更少（对应递归调用），但执行的加法和减法更多。在实践中，对于较大的 n 值，该算法会更快。然而，如果 n 较小，额外的操作可能会使其运行速度比传统方法更慢。无论如何，该方法值得注意，因为它能够减少乘法操作的数量，而乘法操作比加法或减法昂贵得多。

## 6.5 矩阵乘法

两个矩阵可以通过将其分区为块矩阵来相乘，如第 2.4 节所述。我们将现在考察一种简单的分治递归方法，该方法需要 n^3 次基本（数值）乘法来计算两个 n×n 矩阵的乘积（通过 NumPy 包定义）。此外，我们还将介绍 Strassen 算法，该算法能够使用大约 n^2.8 次基本标量乘法获得结果。

### 6.5.1 分治矩阵乘法

设 **A** 和 **B** 分别为 \(p \times q\) 和 \(q \times r\) 维矩阵。问题的规模取决于三个维度 \(p\)、\(q\) 和 \(r\)。当 \(p = q = r = 1\) 时出现一个平凡的基础情况，此时结果是一个简单的标量数。此外，某些实现可能需要考虑某个维度为 0 的情况。在这些情况下，输出应为空矩阵，如后文所述。

分解问题的一种相当直接的方法是将每个矩阵分区为四个块矩阵（形成一个 \(2 \times 2\) 的块矩阵数组）。在这种情况下，它们的乘积可以定义如下：

\(\mathbf{AB} = \begin{bmatrix} \mathbf{A}_{1,1} & \mathbf{A}_{1,2} \\ \mathbf{A}_{2,1} & \mathbf{A}_{2,2} \end{bmatrix} \begin{bmatrix} \mathbf{B}_{1,1} & \mathbf{B}_{1,2} \\ \mathbf{B}_{2,1} & \mathbf{B}_{2,2} \end{bmatrix} = \begin{bmatrix} \mathbf{A}_{1,1}\mathbf{B}_{1,1} + \mathbf{A}_{1,2}\mathbf{B}_{2,1} & \mathbf{A}_{1,1}\mathbf{B}_{1,2} + \mathbf{A}_{1,2}\mathbf{B}_{2,2} \\ \mathbf{A}_{2,1}\mathbf{B}_{1,1} + \mathbf{A}_{2,2}\mathbf{B}_{2,1} & \mathbf{A}_{2,1}\mathbf{B}_{1,2} + \mathbf{A}_{2,2}\mathbf{B}_{2,2} \end{bmatrix} \quad (6.5)\)

请注意，该公式类似于乘以两个 \(2 \times 2\) 矩阵。例如，结果的左上角块 \((\mathbf{A}_{1,1}\mathbf{B}_{1,1} + \mathbf{A}_{1,2}\mathbf{B}_{2,1})\) 可以看作 **A** 的第一个（块）行与 **B** 的第一个（块）列之间的乘积。

该分解涉及计算八个更简单的矩阵乘积。因此，该方法在递归情况下会调用自身八次。每个乘积的结果需要适当相加和堆叠，以形成输出矩阵。清单 6.9 展示了一种可能的实现。递归情况首先定义每个较小的块矩阵，相加更简单的乘积，并通过 `vstack` 和 `hstack` 方法构建输出矩阵。当 \(p = q = r = 1\) 时，其中一个基础情况计算一个简单的乘积。此外，代码还考虑了接收空输入矩阵的可能性，因为当递归情况下某个维度等于一时，分区矩阵会出现空矩阵（显然，一个向量不能按 (6.5) 所述分区为四个向量）。因此，如果任何维度为 0，一个特殊的基础情况将返回维度为 \(p \times r\) 的空矩阵，这可以在 Python 中适当处理。

前一种方法在基础情况下创建 \(1 \times 1\) 矩阵，并逐步将它们堆叠在一起以形成最终的 \(p \times r\) 矩阵。此外，请注意，传递给方法的输入矩阵的维度不是固定的。

另一种更高效的替代方案是在每次调用中传递完整的矩阵 **A** 和 **B**，并指定需要乘以的块，

## 清单 6.9 分治矩阵乘法。

```
import numpy as np

def matrix_mult(A, B):
    p = A.shape[0]
    q = A.shape[1]
    r = B.shape[1]

    if p == 0 or q == 0 or r == 0:
        return np.zeros((p, r))
    elif p == 1 and q == 1 and r == 1:
        return np.matrix([[A[0, 0] * B[0, 0]]])
    else:
        A11 = A[0:p // 2, 0:q // 2]
        A21 = A[p // 2:p, 0:q // 2]
        A12 = A[0:p // 2, q // 2:q]
        A22 = A[p // 2:p, q // 2:q]

        B11 = B[0:q // 2, 0:r // 2]
        B21 = B[q // 2:q, 0:r // 2]
        B12 = B[0:q // 2, r // 2:r]
        B22 = B[q // 2:q, r // 2:r]

        C11 = matrix_mult(A11, B11) + matrix_mult(A12, B21)
        C12 = matrix_mult(A11, B12) + matrix_mult(A12, B22)
        C21 = matrix_mult(A21, B11) + matrix_mult(A22, B21)
        C22 = matrix_mult(A21, B12) + matrix_mult(A22, B22)

        return np.vstack((np.hstack((C11, C12)),
                            np.hstack((C21, C22))))

A = np.matrix([[2, 3, 1, -3], [4, -2, 1, 2]])
B = np.matrix([[2, 3, 1], [4, -1, -5], [0, -6, 3], [1, -1, 1]])
print(matrix_mult(A, B))
```

通过作为参数传递的适当限制相乘，类似于清单 1.6。此外，结果可以存储在 p×r 矩阵参数 C（按引用传递）中。清单 6.10 展示了这种替代方案的一种可能实现。方法 matrix_mult_limits 在每次调用中始终传递完整的矩阵 A 和 B，将结果存储在 p×r 矩阵（其第三个参数）中。此外，它通过其余参数指定将实际乘以的子矩阵 param-


### 清单 6.10 另一种分治矩阵乘法。

```python
import numpy as np

def add_matrices_limits(A, B, C, lp, up, lr, ur):
    for i in range(lp, up + 1):
        for k in range(lr, ur + 1):
            C[i, k] = A[i, k] + B[i, k]

def matrix_mult_limits(A, B, C, lp, up, lq, uq, lr, ur):
    mp = (lp + up) // 2
    mq = (lq + uq) // 2
    mr = (lr + ur) // 2

    if lp == up and lq == uq and lr == ur:
        C[mp, mr] = A[mp, mq] * B[mq, mr]
    elif lp <= up and lq <= uq and lr <= ur:
        M1 = np.zeros((A.shape[0], B.shape[1]))
        M2 = np.zeros((A.shape[0], B.shape[1]))

        matrix_mult_limits(A, B, M1, lp, mp, lq, mq, lr, mr)
        matrix_mult_limits(A, B, M2, lp, mp, mq + 1, uq, lr, mr)
        add_matrices_limits(M1, M2, C, lp, mp, lr, mr)

        matrix_mult_limits(A, B, M1, lp, mp, lq, mq, mr + 1, ur)
        matrix_mult_limits(A, B, M2, lp, mp, mq + 1, uq, mr + 1, ur)
        add_matrices_limits(M1, M2, C, lp, mp, mr + 1, ur)

        matrix_mult_limits(A, B, M1, lp, mp, lq, mq, mr + 1, ur)
        matrix_mult_limits(A, B, M2, lp, mp, mq + 1, uq, mr + 1, ur)
        add_matrices_limits(M1, M2, C, lp, mp, mr + 1, ur)

    matrix_mult_limits(A, B, M1, mp + 1, up, lq, mq, lr, mr)
    matrix_mult_limits(A, B, M2, mp + 1, up, mq + 1, uq, lr, mr)
    matrix_mult_limits(A, B, M2, mp + 1, up, mq + 1, uq, lr, mr)
    add_matrices_limits(M1, M2, C, mp + 1, up, mr + 1, ur)

    matrix_mult_limits(
        A, B, M1, mp + 1, up, lq, mq, mr + 1, ur)
    matrix_mult_limits(
        A, B, M2, mp + 1, up, mq + 1, uq, mr + 1, ur)
    add_matrices_limits(M1, M2, C, mp + 1, up, mr + 1, ur)

def matrix_mult_limits_wrapper(A, B):
    C = np.zeros((A.shape[0], B.shape[1]))
    matrix_mult_limits(A, B, C, 0, A.shape[0] - 1,
        0, A.shape[1] - 1, 0, B.shape[1] - 1)

    return C
```

参数，用于指示与维度 \(p, q\) 和 \(r\) 相关的下限和上限。`matrix_mult_limits` 的基本情况发生在两个子矩阵都对应标量数（例如 \(a_{i,j}\) 和 \(b_{j,k}\)）时。在这种情况下，该方法仅将它们的乘积存储在 \(C\) 的第 \(i\) 行和第 \(k\) 列中。最后，该方法不是一个函数，因为它不返回矩阵。相反，它是一个修改参数 \(C\) 的过程，其中存储了结果。最后，迭代方法 `add_matrices_limits` 将作为前两个矩阵输入参数传递的子矩阵的元素相加，并将结果存储在其第三个参数中（子矩阵通过参数限制指定）。

### 6.5.2 斯特拉森矩阵乘法算法

之前算法中最昂贵的算术运算是基本情况中的标量乘法。特别是，两者都需要 \(pqr\) 次此类乘法，这与使用三个循环的简单迭代版本类似。尽管如此，假设输入矩阵为 \(n \times n\)，分析时间复杂度仍然很有趣。在这种情况下，运行时间可以通过以下函数指定：

```
\(T(n) = \left\{ \begin{array}{ll} 1 & \text{if } n \le 1, \\ 8T(n/2) + 4\Theta(n^2) & \text{if } n > 1, \end{array} \right. \quad (6.6)\)
```

因为这些方法会递归调用自身八次，并且需要执行四次矩阵加法，其成本相对于 \(n\) 是二次的。因此，根据主定理（参见 (3.28)），\(T(n) \in \Theta(n^{\log 8}) = \Theta(n^3)\)。我们将现在描述斯特拉森算法，这是一种众所周知的方法，可以将时间复杂度降低到 \(\Theta(n^{\log_2 7}) = \Theta(n^{2.807...})\)。

该方法还像标准算法一样，将每个输入矩阵分解为四个块矩阵。因此，\(\mathbf{AB} = \mathbf{C}\) 可以表示为：

```
\(\left[ \begin{array}{cc} \mathbf{A}_{1,1} & \mathbf{A}_{1,2} \\ \mathbf{A}_{2,1} & \mathbf{A}_{2,2} \end{array} \right] \left[ \begin{array}{cc} \mathbf{B}_{1,1} & \mathbf{B}_{1,2} \\ \mathbf{B}_{2,1} & \mathbf{B}_{2,2} \end{array} \right] = \left[ \begin{array}{cc} \mathbf{C}_{1,1} & \mathbf{C}_{1,2} \\ \mathbf{C}_{2,1} & \mathbf{C}_{2,2} \end{array} \right]\)
```

该方法的关键是定义以下涉及一个矩阵乘法运算的新矩阵：

- M1 = (A1,1 + A2,2)(B1,1 + B2,2),
- M2 = (A2,1 + A2,2)B1,1,
- M3 = A1,1(B1,2 - B2,2),
- M4 = A2,2(B2,1 - B1,1),
- M5 = (A1,1 + A1,2)B2,2,
- M6 = (A2,1 - A1,1)(B1,1 + B1,2),
- M7 = (A1,2 - A2,2)(B2,1 + B2,2).

最后，可以按以下方式组合这些矩阵以形成输出的块矩阵：

- C1,1 = M1 + M4 - M5 + M7,
- C1,2 = M3 + M5,
- C2,1 = M2 + M4,
- C2,2 = M1 - M2 + M3 + M6.

因此，该算法在每次递归调用中计算七个乘积和 18 次加法（或减法）。因此，其运行成本通过以下描述：

```
T(n) = \begin{cases} 1 & \text{if } n \le 1, \\ T(n/2) + 18\Theta(n^2) & \text{if } n > 1, \end{cases}
```

这意味着 \(T(n) = \Theta(n^{\log_2 7}) = \Theta(n^{2.807...})\)。该算法对于较大的 \(n\) 值可以比运行时间为 \(O(n^3)\) 的标准方法更快。尽管如此，对于小型或中型矩阵，由于在实践中起作用的较大乘法常数，它可能更慢。

最后，从理论角度来看，该算法的输入需要是 n x n 的方阵，其中 n 是 2 的幂。尽管如此，在实践中，高效的实现会将矩阵分割为众多方形子矩阵，并反复应用该算法。一种更简单但更慢的替代方案是用零填充（即扩展）输入矩阵，使其成为 2^k x 2^k 矩阵（参见练习 6.6）。

## 6.6 三格骨牌铺砖问题

三格骨牌是由三个等大小的正方形通过边连接而成的多边形。不考虑旋转和反射，有

![](img/b600ed831cda07dfedb629b85747f559_232_0.png)

图 6.3 忽略旋转和反射的三格骨牌类型。

![](img/b600ed831cda07dfedb629b85747f559_232_1.png)

图 6.4 三格骨牌铺砖问题。

只有两种三格骨牌：“T”形和“L”形，如图 6.3 所示。以下内容是用 L 形三格骨牌覆盖一个包含无法覆盖的“空洞”的 \(n \times n\) 方形棋盘，其中 \(n \ge 2\) 是 2 的幂。图 6.4 通过示例图形化地说明了该问题。

问题的规模显然是 \(n\)。问题的最小实例对应于 \(2 \times 2\) 棋盘，其解是平凡的。图 6.5 说明了递归情况中使用的分治分解。(a) 中的初始棋盘被分为四个大小为 \(n/2\) 的较小方形棋盘，如 (b) 所示。然而，只有其中一个较小的棋盘会包含初始空洞。因此，其他三个棋盘不

![](img/b600ed831cda07dfedb629b85747f559_232_2.png)

图 6.5 三格骨牌铺砖问题的分解。

### 清单 6.11 用于绘制三格骨牌的辅助函数。

```python
def draw_L1(x, y):
    plt.plot([x, x + 2], [y + 2, y + 2], 'k-')
    plt.plot([x, x + 1], [y + 1, y + 1], 'k-')
    plt.plot([x + 1, x + 2], [y, y], 'k-')
    plt.plot([x, x], [y + 1, y + 2], 'k-')
    plt.plot([x + 1, x + 1], [y, y + 1], 'k-')
    plt.plot([x + 2, x + 2], [y, y + 2], 'k-')

def draw_L2(x, y):
    plt.plot([x, x + 2], [y + 2, y + 2], 'k-')
    plt.plot([x, x + 1], [y, y], 'k-')
    plt.plot([x + 1, x + 2], [y + 1, y + 1], 'k-')
    plt.plot([x, x], [y + 2, y + 1], 'k-')
    plt.plot([x + 1, x + 1], [y, y + 1], 'k-')
    plt.plot([x + 2, x + 2], [y + 1, y + 2], 'k-')

def draw_L3(x, y):
    plt.plot([x, x + 2], [y, y], 'k-')
    plt.plot([x, x + 1], [y + 1, y + 1], 'k-')
    plt.plot([x + 1, x + 2], [y + 2, y + 2], 'k-')
    plt.plot([x, x], [y, y + 1], 'k-')
    plt.plot([x + 1, x + 1], [y + 1, y + 2], 'k-')
    plt.plot([x + 2, x + 2], [y, y + 2], 'k-')

def draw_L4(x, y):
    plt.plot([x, x + 2], [y, y], 'k-')
    plt.plot([x, x + 1], [y + 2, y + 2], 'k-')
    plt.plot([x + 1, x + 2], [y + 1, y + 1], 'k-')
    plt.plot([x, x], [y + 1, y + 2], 'k-')
    plt.plot([x + 1, x + 1], [y, y + 1], 'k-')
    plt.plot([x + 2, x + 2], [y + 1, y + 2], 'k-')
```

构成自相似子问题。这可以通过在棋盘中心放置一个三格骨牌来解决，其三个正方形将在较小的棋盘中构成空洞，从而创建有效的子问题，如 (c) 所示。

我们将使用 Matplotlib 包来生成显示问题解决方案的图像。特别是，可以通过绘制六条线段来绘制三格骨牌。由于考虑旋转时有四种可能的 L 形三格骨牌（参见图 6.6），我们可以使用四个辅助


### 代码清单 6.12 绘制 L 塔瓦片的递归方法

```
def trominoes(x, y, n, p, q):
    if n == 2:
        if y == q:  # hole in bottom tiles
            if x == p:  # hole in bottom-left tile
                draw_L1(x, y)
            else:  # hole in bottom-right tile
                draw_L2(x, y)
        else:  # hole in top tiles
            if x == p:  # hole in top-left tile
                draw_L3(x, y)
            else:  # hole in top-right tile
                draw_L4(x, y)
    else:
        mid_x = x + n // 2
        mid_y = y + n // 2
        if q < mid_y:  # hole in bottom squares
            if p < mid_x:  # hole in bottom-left square
                draw_L1(mid_x - 1, mid_y - 1)
                trominoes(x, y, n // 2, p, q)
                trominoes(x, mid_y, n // 2, mid_x - 1, mid_y)
                trominoes(mid_x, y, n // 2, mid_x, mid_y - 1)
                trominoes(mid_x, mid_y, n // 2, mid_x, mid_y)
            else:  # hole in bottom-right square
                draw_L2(mid_x - 1, mid_y - 1)
                trominoes(x, y, n // 2, mid_x - 1, mid_y - 1)
                trominoes(x, mid_y, n // 2, mid_x - 1, mid_y)
                trominoes(mid_x, y, n // 2, p, q)
                trominoes(mid_x, mid_y, n // 2, mid_x, mid_y)
        else:  # hole in top squares
            if p < mid_x:  # hole in top-left square
                draw_L3(mid_x - 1, mid_y - 1)
                trominoes(x, y, n // 2, mid_x - 1, mid_y - 1)
                trominoes(x, mid_y, n // 2, p, q)
                trominoes(mid_x, y, n // 2, mid_x, mid_y - 1)
                trominoes(mid_x, mid_y, n // 2, mid_x, mid_y)
            else:  # hole top-right square
                draw_L4(mid_x - 1, mid_y - 1)
                trominoes(x, y, n // 2, mid_x - 1, mid_y - 1)
                trominoes(x, mid_y, n // 2, mid_x - 1, mid_y)
                trominoes(mid_x, y, n // 2, mid_x, mid_y - 1)
                trominoes(mid_x, mid_y, n // 2, p, q)
```

![](img/b600ed831cda07dfedb629b85747f559_235_0.png)

### 图 6.6 考虑旋转的 L 塔瓦片

### 代码清单 6.13 调用 trominoes 方法的代码

```
import random
import matplotlib.pyplot as plt
from matplotlib.patches import Rectangle

# Include tromino methods here

fig = plt.figure()
fig.patch.set_facecolor('white')
ax = plt.gca()
n = 16 # power of 2
p = random.choice([i for i in range(n)])
q = random.choice([i for i in range(n)])
ax.add_patch(Rectangle((p, q), 1, 1, facecolor=(0.5, 0.5, 0.5)))
trominoes(0, 0, n, p, q)
plt.axis('equal ')
plt.axis('off')
plt.show()
```

代码清单 6.11 中的辅助函数，用于绘制每个塔瓦片。这些函数接收与包围塔瓦片的正方形对应的左下角坐标 (x, y)。命令 `plot([x1,x2],[y1,y2],'k-')` 绘制端点为 (x1, y1) 和 (x2, y2) 的黑色线段。

代码清单 6.12 展示了该递归方法的一种可能实现。该过程需要知道应该解决哪个问题/子问题。此信息由前三个参数提供。前两个参数指示棋盘的左下角坐标 (x, y)，第三个参数是棋盘的大小 (n)。最后两个参数指示空洞的位置（特别是，(p, q) 指定 1 x 1 正方形的左下角）。在基础情况和递归情况中，该方法都使用条件来确定空洞的相对位置，并绘制相应的塔瓦片。最后，在递归情况下，该方法以不同的参数（指示新的子问题，以及其中三个子问题上的新空洞）四次调用自身。

最后，代码清单 6.13 展示了一段可用于调用 trominoes 方法的代码片段。第 7 行创建一个图形，第 8 行将其背景颜色设置为白色，ax 在第 9 行捕获图形的坐标轴。在定义初始棋盘的大小（第 10 行）后，在其中随机选择空洞，然后在第 13 行绘制它。使用 Matplotlib 包时，可以通过调用 Rectangle 方法来形成一个矩形。它接收左下角顶点的坐标，以及宽度和高度，以及其他可能的参数。第 14 行调用主方法，最后几行用于避免缩放因子、消除最终图像中的坐标轴，并绘制它。

## 6.7 天际线问题

天际线问题包括寻找一组矩形建筑物在天空背景下的轮廓。图 6.7 解释了这一想法。问题的输入是一个包含 n >= 1 个矩形的列表，这些矩形代表建筑物，如 (a) 所示。矩形的底边始终位于 0 级。因此，每个建筑物只需使用三个参数即可指定。特别是，我们将使用形式为 (x1, x2, h) 的元组，其中 x1 标记建筑物左侧的位置，x2 指示右侧，h 包含其高度。因此，x1 < x2，且 h > 0。示例中的建筑物为：[(1,7,7), (18,20,7), (2,9,5), (17,19,2), (12,24,3), (3,8,8), (11,13,5), (15,21,6)]。注意，不需要以任何方式对它们进行排序（例如，根据 x1 的值）。

天际线由一条曲线组成，该曲线在 X 轴上任何一点的高度是该点处建筑物的最大高度，如 (b) 中的粗黑线段所示。由于建筑物是矩形，天际线可以通过平面上的一组坐标 (x, h) 来指定，这些坐标标记高度变为 h 时的位置 x，如 (c) 所示。因此，问题的输出将是这些坐标的列表，这些坐标也可以编码为元组，并将按升序排列。示例的输出为：[(1,7), (3,8), (8,5), (9,0), (11,5), (13,3), (15,6), (18,7), (20,6), (21,3), (24,0)]。

问题的规模是建筑物的数量 n。对于基础情况，最小的实例是只有一个建筑物时。如果它通过元组 (x1, x2, h) 指定，则输出是列表 [(x1, h), (x2, 0)]，如图 6.8 所示。

该问题可以通过将问题规模减小一个单位来分解。然而，这会导致一个在最坏情况下运行时间为 O(n^2) 的算法。相反，我们将考察一种分治方法

![](img/b600ed831cda07dfedb629b85747f559_237_0.png)

(a)

![](img/b600ed831cda07dfedb629b85747f559_237_1.png)

(b)

![](img/b600ed831cda07dfedb629b85747f559_237_2.png)

(c)

图 6.7 天际线问题。

![](img/b600ed831cda07dfedb629b85747f559_238_0.png)

图 6.8 只有一个建筑物的天际线问题基础情况。

### 代码清单 6.14 计算天际线的主递归方法

```
def compute_skyline(buildings):
    n = len(buildings)
    if n == 1:
        return [((buildings[0][0], buildings[0][2]),
                 (buildings[0][1], 0))]
    else:
        skyline1 = compute_skyline(buildings[0:n // 2])
        skyline2 = compute_skyline(buildings[n // 2:n])
        return merge_skylines(skyline1, skyline2, 0, 0)
```

该方法能够在 $\Theta(n \log n)$ 时间内解决问题。如图 6.9 所示，该想法与归并排序算法中使用的方法类似。分解步骤包括将输入列表分成两个较小的列表，每个列表包含大约 $n/2$ 个建筑物。然后，该方法对这些子列表进行两次递归调用，返回两个独立的天际线。假设天际线已正确构建（通过应用归纳法），最后也是具有挑战性的步骤是合并天际线以生成最终的天际线。代码清单 6.14 展示了相关的分治方法，其结构基本上与代码清单 6.2 相同。

天际线合并问题本身就是一个新的计算问题。虽然教材中的大多数解决方案是迭代的，但我们现在将考察一种线性递归方法。输入是两个表示天际线的已排序元组列表。此外，由于元组表示天际线高度的变化，该方法需要访问此类变化之前的高度。此外，由于所提议的算法将处理列表中的第一个元组（直到其中一个列表为空），但在分析过程中会逐渐丢弃它们，因此这些先前的高度不会包含在输入列表中。因此，该方法需要两个额外参数，例如 $p_1$ 和 $p_2$，用于存储天际线的先前高度。自然，这两个参数都将



![](img/b600ed831cda07dfedb629b85747f559_239_0.png)

### 原始问题

![](img/b600ed831cda07dfedb629b85747f559_239_1.png)

### 子问题 1

![](img/b600ed831cda07dfedb629b85747f559_239_2.png)

### 子问题 2

![](img/b600ed831cda07dfedb629b85747f559_239_3.png)

### 天际线 1

![](img/b600ed831cda07dfedb629b85747f559_239_4.png)

### 天际线 2

![](img/b600ed831cda07dfedb629b85747f559_239_5.png)

### 组合问题

![](img/b600ed831cda07dfedb629b85747f559_239_6.png)

### 解法

图 6.9 天际线问题的递归情况。

![](img/b600ed831cda07dfedb629b85747f559_240_0.png)

图 6.10 在相同位置 x 处合并天际线时可能出现的情况。

在主天际线函数中调用该方法时应初始化为零（参见清单 6.14 的第 9 行）。

问题的大小取决于输入天际线列表的长度，设为 n1 和 n2。我们可以认为，当其中一个列表为空时出现基本情况，此时方法必须平凡地返回另一个列表。清单 6.15 对该方法进行了编码，其中基本情况在 2-5 行中描述。

确定合适分解的关键观察是，合并函数的输出会生成一个新的天际线，其元组按 x 值升序排列。因此，算法将分析每个列表的第一个元组，并处理 x 值较小的那个（如果 x 值相同，则两者都处理）。因此，在递归情况下，我们需要天际线的第一个元组 (x1, h1) 和 (x2, h2)，以及它们的先前高度 p1 和 p2。

首先，让我们考虑 x1 = x2 = x 的情况。由于元组标记了天际线的变化，我们可能需要将高度较大的那个包含在解中。例如，在图 6.10(a) 中，点 (x, h2) 将被包含在最终天际线中。此外，递归调用将使用两个输入列表的尾部，丢弃 (x, h1) 和 (x, h2)，因为 x 处的可能变化已被正确处理。这在 19-21 行中实现。最后，还有一种情况是新元组不会被包含在解中。当最大新高度等于天际线的最大先前高度（即 max(h1, h2) = max(p1, p2)）时会发生这种情况，因为 x 处不会发生高度变化。图 6.10(b) 说明了这种情况，其中点 (x, h2) 不会被包含在最终天际线中（参见 16 和 17 行）。

现在我们将分析天际线第一个元组的 x 值不相等时的可能情况。不失一般性，假设 x1 < x2。在这种情况下，算法必须决定是包含元组 (x1, h1)，还是 (x1, p2)，或者都不包含，如图 6.11 所示。如果 h1 > p2，则第一个天际线在位置 x1 处高于第二个天际线，因此必须将元组 (x1, h1) 作为合并天际线的一部分包含在内（参见 25-27 行）。如果 h1 <= p2，则算法必须检查 p1 > p2。如果结果为 True，则该方法包含元组 (x1, p2)（参见 29-31 行）。请注意，当 h1 < p2 时，这会产生一个输入天际线列表中不存在的新元组。最后，在其他情况下，p2 >= h1 且 p2 >= p1，这意味着合并的天际线在 x1 处不会改变。最后，在处理来自第一个天际线的第一个元组 (x1, h1) 后，该方法在调用自身的相应递归情况中会丢弃它。此外，指定天际线先前高度的参数将是 h1 和 p2（参见 27、31 和 34 行）。36-46 行的其余代码与 23-34 行的代码类似，用于处理 x2 < x1 的情况。

### 清单 6.15 合并天际线的递归方法。

```python
def merge_skylines(sky1, sky2, p1, p2):
    if sky1 == []:
        return sky2
    elif sky2 == []:
        return sky1
    else:
        x1 = sky1[0][0]
        x2 = sky2[0][0]
        h1 = sky1[0][1]
        h2 = sky2[0][1]

        if x1 == x2:
            h = max(p1, p2)
            new_h = max(h1, h2)
            if h == new_h:
                return merge_skylines(sky1[1:], sky2[1:],
                                      h1, h2)
            else:
                return ([[x1, new_h]]
                        + merge_skylines(sky1[1:], sky2[1:],
                                         h1, h2))
        elif x1 < x2:
            if h1 > p2:
                return ([[x1, h1]]
                        + merge_skylines(sky1[1:], sky2,
                                         h1, p2))
            elif p1 > p2:
                return ([[x1, p2]]
                        + merge_skylines(sky1[1:], sky2,
                                         h1, p2))
            else:
                return merge_skylines(sky1[1:], sky2,
                                      h1, p2)
        else:
            if h2 > p1:
                return ([[x2, h2]]
                        + merge_skylines(sky1, sky2[1:],
                                         p1, h2))
            elif p2 > p1:
                return ([[x2, p1]]
                        + merge_skylines(sky1, sky2[1:],
                                         p1, h2))
            else:
                return merge_skylines(sky1, sky2[1:], p1, h2)
```

![](img/b600ed831cda07dfedb629b85747f559_242_0.png)

h1 > p2 — 包含元组 (x1, h1)

![](img/b600ed831cda07dfedb629b85747f559_242_1.png)

h1 <= p2 且 p1 > p2 — 包含元组 (x1, p2)

![](img/b600ed831cda07dfedb629b85747f559_242_2.png)

否则 — 不包含元组

图 6.11 合并天际线且 x1 < x2 时的可能情况。

## 6.8 练习

### 练习 6.1 — 实现一个分治算法，用于确定列表 a 是否包含元素 x。

### 练习 6.2 — 设 a 为包含 n 个非负整数的列表。编写一个基于分治技术的函数，返回 a 中所有元素共有的数字集合，并说明其渐近计算开销。例如，对于 a = {2348, 1349, 7523, 3215}，解为 {3}。该函数应调用另一个函数，该函数提供非负整数中的数字集合。同时编写该函数。

### 练习 6.3 — 最大子列表问题包括在数字列表中找到连续元素的子列表，使其元素之和最大。例如，给定列表 [-1, -4, 5, 2, -3, 4, 2, -5]，最优子列表为 [5, 2, -3, 4, 2]，其元素之和为 10。给定非空输入数字列表 a，实现一个分治函数，返回其最大子列表元素之和。

### 练习 6.4 — 设计一种基于与 Karatsuba 算法（参见第 6.4 节）类似的分治分解的快速递归多项式乘法算法。如练习 5.2 所述，通过列表对多项式进行编码。该方法将需要调用加减多项式的函数。同时编写这些函数。

### 练习 6.5 — 实现一个递归函数，接收一个 n×m 矩阵（A）并返回其 m×n 转置（A'）。使用 NumPy 包，并使用以下分治分解，将输入矩阵 A 通过将每个维度除以二来分解为四个块矩阵：

![](img/b600ed831cda07dfedb629b85747f559_243_0.png)

在这种情况下，A 的转置可定义为：

```
A^T = \begin{bmatrix} A_{1,1}^T & A_{1,2}^T \\ A_{2,1}^T & A_{2,2}^T \end{bmatrix}
```

### 练习 6.6 — 实现 Strassen 矩阵乘法算法。代码应包含一个包装函数，允许将一个 p×q 矩阵乘以一个 q×r 矩阵，通过用零填充输入矩阵来实现。

### 练习 6.7 — 通过以下方式分解输入矩阵来实现矩阵乘法算法：

```
\mathbf{A} \cdot \mathbf{B} = \begin{bmatrix} \mathbf{A}_1 & \mathbf{A}_2 \end{bmatrix} \cdot \begin{bmatrix} \mathbf{B}_1 \\ \mathbf{B}_2 \end{bmatrix} = \begin{bmatrix} \mathbf{A}_1\mathbf{B}_1 + \mathbf{A}_2\mathbf{B}_2 \end{bmatrix}
```

### 练习 6.8 — 通过以下方式分解输入矩阵来实现矩阵乘法算法：

```
\mathbf{A} \cdot \mathbf{B} = \begin{bmatrix} \mathbf{A}_1 \\ \mathbf{A}_2 \end{bmatrix} \cdot \begin{bmatrix} \mathbf{B}_1 & \mathbf{B}_2 \end{bmatrix} = \begin{bmatrix} \mathbf{A}_1\mathbf{B}_1 & \mathbf{A}_1\mathbf{B}_2 \\ \mathbf{A}_2\mathbf{B}_1 & \mathbf{A}_2\mathbf{B}_2 \end{bmatrix}
```





# 多重递归 II：谜题、分形及其他...

> 微积分、电池、电话、蒸汽机、收音机——所有这些开创性创新都是由多位互不相识、并行工作的发明家独立提出的。
> 
> —— 史蒂文·约翰逊

上一章介绍了使用多重递归并通过将问题大小除以某个常数来分解问题的分治算法。与此不同，本章介绍了针对挑战性问题的解决方案，这些问题也分解为若干子问题，但将其大小减少一或两个单位。这些算法的先前示例包括定义斐波那契数的函数（1.2）或可用于计算二项式系数的函数（3.2）（练习 7.1 包括实现该函数）。本章包含经典的汉诺塔问题，这是说明多重递归最常用的示例之一。此外，它还分析了与分形图像相关的问题，我们将使用流行的 Matplotlib 包来生成图形。

## 7.1 沼泽遍历

在这个问题（也称为“沼泽遍历问题”）中，我们得到一个 n×m 矩阵 A，它表示一个矩形沼泽

![](img/b600ed831cda07dfedb629b85747f559_246_0.png)

图 7.1 沼泽遍历问题。

由方形补丁组成，以及一个初始行 r。矩阵的元素（a_ij）只能取两个值，指示沼泽中的补丁是干地还是水。目标是确定是否可以找到一条穿过沼泽的路径，从左到右，从其左侧的特定给定补丁（a_r0）开始，根据以下规则（参见图 7.1(a)）：

- 沼泽中的路径只能遍历干地补丁。
- 前进时，只能向右移动，并移动到与旧补丁相邻的新补丁。换句话说，当站在补丁 a_ij 时，路径中的下一个补丁只能是 a_{i-1,j+1}、a_{i,j+1} 或 a_{i+1,j+1} 之一。注意，不可能垂直移动。
- 路径不能穿过沼泽的底部和顶部边界。
- 路径可以在沼泽右侧的任何干地补丁结束。

图 7.1(b) 显示了一条穿过沼泽的路径，其中干地和水的补丁分别用浅色和深色方块表示。

我们可以假设问题的大小是沼泽的宽度（m）。在第一个基本情况中，如果 r 不是有效行（根据沼泽的边界，r < 0 或 r >= n），或者初始补丁 a_r0 是水，则该方法可以平凡地返回 False（请注意，如果我们对输入施加前提条件以强制第一个补丁为干地，则此最后条件将不必要）。否则，如果沼泽的宽度仅为 1，则该函数可以返回 True（它将在之前的基本情况中已经检查过该补丁对应干地）。

### 原始问题

![](img/b600ed831cda07dfedb629b85747f559_247_0.png)

### 子问题

![](img/b600ed831cda07dfedb629b85747f559_247_1.png)

![](img/b600ed831cda07dfedb629b85747f559_247_2.png)

![](img/b600ed831cda07dfedb629b85747f559_247_3.png)

图 7.2 沼泽遍历问题的分解。

### 清单 7.1 确定是否存在穿过沼泽路径的函数。

```
def exists_path_swamp(A, r):
    if r < 0 or r >= A.shape[0] or A[r, 0] == 'W':
        return False
    elif A.shape[1] == 1:
        return True
    else:
        return (exists_path_swamp(A[:, 1:], r - 1)
                or exists_path_swamp(A[:, 1:], r)
                or exists_path_swamp(A[:, 1:], r + 1))
```

对于递归情况，我们可以通过使用图 7.2 中所示的三个大小为 m - 1 的子问题来分解问题。特别是，我们可以假设我们知道是否存在从补丁 a_{r-1,1}、a_{r,1} 或 a_{r+1,1} 开始的穿过沼泽的有效路径。换句话说，我们可以假设我们知道丢弃沼泽第一列并从行 r - 1、r 和 r + 1 中的补丁开始而产生的三个较小子问题的解。因此，递归情况可以基于三个相应的递归调用。

### 清单 7.2 确定是否存在穿过沼泽路径的替代函数。

```
def exists_path_swamp_alt(A, r):
    if A.shape[1] == 1:
        return A[r, 0] != 'W'
    else:
        if r == 0 or A[r - 1, 1] == 'W':
            diag_up = False
        else:
            diag_up = exists_path_swamp_alt(A[:, :1], r - 1)

        if not diag_up:
            if r == A.shape[0] - 1 or A[r + 1, 1] == 'W':
                diag_down = False
            else:
                diag_down = exists_path_swamp_alt(
                    A[:, 1:], r + 1)

        if not diag_down:
            if A[r, 1] == 'W':
                horizontal = False
            else:
                horizontal = exists_path_swamp_alt(
                    A[:, 1:], r)

        return diag_up or diag_down or horizontal
```

清单 7.1 展示了该函数的许多可能实现之一。矩阵 A（来自 NumPy 包）包含字符，其中 'W' 对应水补丁。第 2–5 行定义了基本情况。在第 7、8 和 9 行，该方法分别确定是否可以通过前进到 a_{r-1,1}（对角线向上）、a_{r,1}（水平向右）或 a_{r+1,1}（对角线向下）来找到一条路径。

分析前提条件如何影响算法很有趣。清单 7.2 是通过使用强制 a_{r,0} ≠ 'W' 的输入前提条件构建的。因此，它不需要检查 a_{r,0} 是否等于 'W'（参见清单 7.1 中的第 2 行）。此外，对该方法的任何调用都必须确保 a_{r,0} ≠ 'W'，这引入了额外的条件语句。

最后，通过在第 10 行和第 17 行加入 if 语句来增强代码的效率，这些语句在找到穿过沼泽的路径时避免不必要的递归调用。例如，如果存在向对角线向上移动的路径，则无需检查是否存在水平移动或对角线向下移动的路径。

最后，在清单 7.1 和 7.2 中，通过使用 `A[:, 1:]` 调用方法来显式减小矩阵的大小。另一种可能性是始终传递整个 `n×m` 矩阵，并使用一个指示方法应开始搜索路径的列 `c` 的输入参数来控制问题的大小。在这种情况下，路径将从路径 `a_{r,c}` 开始。因此，生成的代码将更通用，允许我们确定是否存在一条有效路径，不仅可以从沼泽的左侧边缘退出，而且可以从任何补丁 `a_{r,c}` 开始。练习 7.2 提出实现此变体。

## 7.2 汉诺塔

汉诺塔谜题是说明递归最流行的问题之一。虽然它可以使用相对简单的迭代算法求解，但它也允许简洁优雅的递归解决方案，强调问题分解和归纳在递归中的作用，并展示其在问题求解方面的潜力。

![](img/b600ed831cda07dfedb629b85747f559_249_0.png)

图 7.3 汉诺塔谜题。

![](img/b600ed831cda07dfedb629b85747f559_250_0.png)

图 7.4 n = 2 个盘子的汉诺塔谜题解法。

该游戏由三根垂直杆和 n 个可以滑到任何杆上的盘子组成，如图 7.3 所示，n = 7 个盘子。盘子有不同的半径，我们可以假设盘子 i 的半径恰好为 i。在初始配置中，n 个盘子按（索引或半径）递减顺序堆叠在一根杆上，如（a）所示。目标是借助第三根（辅助）杆，将整个堆叠盘子塔从初始（源）杆移动到最终（目标）杆，遵守以下规则：

- 每次只能移动一个盘子。
- 每次移动取出一根杆上堆叠的最上面的盘子，并将其放在另一根杆的堆叠顶部。
- 不能将较大的盘子放在同一杆上的较小盘子顶部。

图 7.3(b) 显示了执行几次移动后中间步骤中的盘子配置。最后，当所有盘子都出现在目标杆上时，问题即解决，如（c）所示。

问题的大小由盘子的数量决定。基本情况发生在 n = 1 时，此时解决方案自然是平凡的，



涉及将磁盘从源柱移动到目标柱的单个基本移动。对于两个磁盘，解法也很简单（参见图 7.4）。第一步将较小的磁盘放在辅助柱上，从而允许我们将较大的磁盘移动到目标柱上。最后一步只是将较小的磁盘放在目标柱上。

可以证明，解决 n 个磁盘问题所需的最少移动次数为 2^n - 1。对于 n = 4，问题可以通过图 7.5 所示的 15 步移动来解决。虽然随着 n 的增长移动次数呈指数增长，但如果我们应用递归，问题的难度本质上与 n = 2 的情况相同。n = 4 解法中最有趣的磁盘配置是第 7 步和第 8 步之后的配置。观察第七步之后，辅助柱上有 n - 1 个磁盘。这种情况是将最大磁盘移动到目标柱所必需的。因此，前七步包括解决 n - 1 = 3 个磁盘的谜题，目标是在目标柱的帮助下将它们从源柱移动到辅助柱。换句话说，目标柱和辅助柱的角色互换了。第八步只是一个涉及移动最大磁盘的基本操作。将其放置在目标柱上后，辅助柱上有一个需要移动到目标柱的 n - 1 个磁盘的堆栈。因此，剩下的七步包括解决另一个 n - 1 个磁盘的问题，在这种情况下，辅助柱和源柱的角色互换了。这种基于问题分解和归纳的推理在图 7.6 中得到说明。特别是，分解考虑了两个大小为 n - 1 的子问题，解法包括三个操作。第一步和第三步解决其中一个子问题，而第二步操作只是将最大磁盘移动到目标柱上。因此，递归解法可以依赖归纳法，假设我们可以在单个步骤中移动整个 n - 1 个磁盘的堆栈（这对应于递归调用）。在这种情况下，请注意，解法在概念上与 n = 2 的解法非常相似。特别是，观察图 7.4 和图 7.6 之间的相似性。两个解法都包含三个步骤，其中磁盘 1 在图 7.6 中被替换为完整的 n - 1 个磁盘堆栈（磁盘 2 扮演与磁盘 n 相同的角色）。

清单 7.3 显示了该过程的一个实现，每次移动在输出控制台中打印一行。代码中的最后一行只是调用该方法，为 n = 4 生成图 7.7 所示的输出。与柱子相关的参数是正确指定特定子问题（和原始问题）所必需的。该

![](img/b600ed831cda07dfedb629b85747f559_252_0.png)

图 7.5 n = 4 个磁盘的汉诺塔谜题解法。

![](img/b600ed831cda07dfedb629b85747f559_253_0.png)

图 7.6 汉诺塔问题的分解。

代码还显示了一个替代过程，它考虑 n = 0 的基本情况，在这种情况下，它只需不执行任何操作。

## 7.3 树遍历

树遍历是按照特定顺序仅访问一次树中每个节点的过程（树被理解为无向图）。在本节中，我们将以某种深度优先顺序检查遍历树的三种方式。这意味着我们将在分析节点的兄弟节点及其对应子树之前，先检查该节点的整个子树。此外，我们将只考虑从左到右的遍历，即从左到右处理兄弟节点。递归遍历因其简单性而具有吸引力，不像迭代版本那样需要栈或队列数据结构。

### 清单 7.3 汉诺塔过程。

```python
def towers_of_Hanoi(n, o, d, a):
    if n == 1:
        print('Move disk', n, 'from rod', o, 'to rod', d)
    else:
        towers_of_Hanoi(n - 1, o, a, d)
        print('Move disk', n, 'from rod', o, 'to rod', d)
        towers_of_Hanoi(n - 1, a, d, o)

def towers_of_Hanoi_alt(n, o, d, a):
    if n > 0:
        towers_of_Hanoi_alt(n - 1, o, a, d)
        print('Move disk', n, 'from rod', o, 'to rod', d)
        towers_of_Hanoi_alt(n - 1, a, d, o)

towers_of_Hanoi(4, 'O', 'D', 'A')
```

![](img/b600ed831cda07dfedb629b85747f559_254_0.png)

图 7.7 清单 7.3 的输出，表示 n = 4 个磁盘的汉诺塔谜题的解法。

![](img/b600ed831cda07dfedb629b85747f559_255_0.png)

图 7.8 中序遍历问题分解的具体示例。

### 7.3.1 中序遍历

考虑按照键的顺序打印二叉搜索树（参见第 5.3 节）中项目的问题。我们可以开发一个递归算法来解决该问题，如下所示。自然地，如果树为空，算法不执行任何操作。这将是基本情况。对于递归情况，请考虑图 7.8 中的图表，它丢弃根节点并将树分解为根的左子树和右子树。首先，我们可以确定根的左子树中的所有键都小于根节点的键。此外，由于二叉搜索树的性质，左子树也是二叉搜索树。因此，我们可以通过归纳法假设，对左子树的递归调用将按正确顺序打印其键。同样，对右子树的递归调用

### 清单 7.4 二叉树的中序遍历。

```python
def inorder_traversal(T):
    if T != []:
        inorder_traversal(T[2]) # process left subtree
        print(T[0], ':', T[1], sep='') # print key and item
        inorder_traversal(T[3]) # process right subtree
```

### 清单 7.5 二叉树的前序遍历和后序遍历。

```python
def preorder_traversal(T):
    if T != []:
        print(T[0], ':', T[1], sep='') # print key and item
        preorder_traversal(T[2]) # process left subtree
        preorder_traversal(T[3]) # process right subtree

def postorder_traversal(T):
    if T != []:
        postorder_traversal(T[2]) # process left subtree
        postorder_traversal(T[3]) # process right subtree
        print(T[0], ':', T[1], sep='') # print key and item
```

on the right subtree will print a sorted sequence of the keys in the right subtree. Clearly, the method simply has to solve both subproblems, and print the key associated with the root node in between the outputs of the subproblems.

该过程可以如清单 7.4 所示进行编码，我们假设输入的二叉搜索树是一个四元素列表，如第 5.3 节所述。例如，在 (5.1) 指定的生日日历树上运行代码将按人名（键）的字母顺序打印树的元素。因此，我们说该方法对二叉搜索树执行中序遍历。

### 7.3.2 前序遍历和后序遍历

与在递归调用之间打印键（和项目）不同，前序遍历和后序遍历分别在递归调用之前和之后打印（或处理）键。清单 7.5 显示了实现这些遍历的方法。请注意，前序遍历一旦程序执行带有非空树的方法调用，就会打印整个树或其任何子树根节点的键。因此，前序遍历指示递归调用执行的顺序（每个二叉树节点一次）。特别是，方法 preorder_traversal 在 (5.1) 中的列表上执行时会产生以下输出：

| 姓名 | 日期 |
| :--- | :--- |
| Emma | 2002/08/23 |
| Anna | 1999/12/03 |
| Paul | 2000/01/13 |
| Lara | 1987/08/23 |
| John | 2006/05/08 |
| Luke | 1976/07/31 |
| Sara | 1995/03/14 |

或者，与后序遍历相关的键序列反映了相关递归调用完成的顺序。特别是，生日日历二叉搜索树的后序遍历产生以下键序列：‘Anna’、‘John’、‘Luke’、‘Lara’、‘Sara’、‘Paul’、‘Emma’。请注意，初始根节点的键（‘Emma’）出现在最后，因为带有整个树的方法调用是最后终止的。

## 7.4 最长回文子串

在此问题中，给定长度为 n 的初始输入字符串 s = s0 s1 ... sn-2 sn-1，其中 si 是代表性字符，目标是找出其中包含的最长回文子串。如果存在多个相同最大长度的回文子串，算法可以返回其中任何一个。重要的是要理解，子串是 s 的一系列连续元素。因此，不应将其与子序列的概念混淆（子序列的元素不一定必须连续出现）。最后，这是一个优化问题，目标是获得涉及字符串的某个函数的最大值。这个特定问题可以使用“动态规划”算法设计技术（参见第 10.4 节）来解决，该技术可应用于某些类型的优化问题。

问题的大小是字符串的长度 n。最小的实例对应长度为 0（空）或 1（单个字符）的字符串，算法可以在基本情况下平凡地返回输入字符串。可以通过丢弃字符串两端的字符来简化问题。因此，分解可以依赖于图 7.9(b) 和 (c) 中所示的两个子问题，其中原始问题显示在 (a)。显然，如果最长回文子串



![](img/b600ed831cda07dfedb629b85747f559_258_0.png)

图 7.7 寻找最长回文子串问题的分解。

清单 7.6 查找最长回文子串（或子列表）的代码。

```
def longest_palindrome_substring(s):
    n = len(s)
    if is_palindrome(s):
        return s
    else:
        s_aux_1 = longest_palindrome_substring(s[1:n])
        s_aux_2 = longest_palindrome_substring(s[0:n - 1])
        if len(s_aux_1) > len(s_aux_2):
            return s_aux_1
        else:
            return s_aux_2
```

如果输入字符串最左侧的字符（$s_0$）不包含在内，则结果将是对剩余子串（$s_{1..n-1}$）应用该方法的输出，无论 $s_{n-1}$ 是否属于解。同样，如果最长回文子串不包含 $s_{n-1}$，则算法应返回 $s_{0..n-2}$ 的最长回文子串。最后，整个输入字符串本身可能是一个回文。可以通过清单 4.12 中的函数进行检查，该函数对基本情况也返回真值。

清单 7.6 展示了递归方法的一个实现。由于该问题与查找最长回文子列表类似，因此如果输入是列表，代码也同样适用。如果整个输入 s 是回文（参见第 4.3.2 节），则结果直接为 s，这自然涵盖了空输入和仅包含单个元素的输入。否则，算法会在两个规模为 n - 1 的子问题中查找最长回文，并返回最长解。其运行开销可表示为：

```
T(n) = \begin{cases} 1 & \text{if } 0 \le n \le 1, \\ 2T(n-1) + n/2 + 1 & \text{if } n > 1, \end{cases}
```

其中，$n/2$ 项与对 `is_palindrome` 的调用相关。非递归表达式为 $T(n) = (7/4)2^n - n/2 - 2$。因此，$T(n) \in \Theta(2^n)$ 具有指数增长。

该递归算法显然效率低下，因为该问题可以通过暴力法在 $\mathcal{O}(n^3)$ 时间内求解。请注意，大约有 $n^2$ 个子串（可由两个循环控制的两个限制索引指定），判断一个字符串是否为回文大约需要 $n$ 次操作。清单 7.6 的低效源于求解大量相同的 **重叠子问题**。例如，两个递归调用都求解了图 7.9(d) 中长度为 $n-2$ 的子问题，这会导致重复执行相同的、因此是冗余的操作。此外，更小的相同子问题会被求解指数级次数。尽管如此，这些递归解在实践中仍然有用，因为开发它们可能是设计更高效算法的第一步。第 10.4 节讨论了如何通过一种称为记忆化的方法，或通过应用动态规划（一种重要的算法设计技术）来避免递归解中的重叠子问题。基于动态规划的该问题求解方案可以在 $\mathcal{O}(n^2)$ 时间内运行。最后，已经开发出几种能够在线性时间内求解该问题的算法。

最后，清单 7.6 依赖函数 `is_palindrome` 来判断字符串是否为回文。以下示例用另一个递归调用替换了该函数。显然，长度为 $n$ 的字符串 $s$ 是回文，当且仅当其最长回文子串的长度为 $n$。因此，我们可以通过判断 $s_{1..n-2}$ 的最长回文子串长度是否为 $n-2$（且 $s_0 = s_{n-1}$）来检查 $s$ 是否为回文。清单 7.7 展示了这种替代方法，它仅调用自身，并使用图 7.9(d) 中子问题的解。其运行时间可表征为：

```
T(n) = \begin{cases} 1 & \text{if } 0 \le n \le 1, \\ 2T(n-1) + \Theta(1) & \text{if } n > 1, \end{cases}
```

其增长量级为 $\Theta((1+\sqrt{2})^n) = \Theta((2.41\dots)^n)$。因此，该方法比清单 7.6 中的方法更低效，因为它计算了更多相同重叠子问题的解。

```
def longest_palindrome_substring_alt(s):
    n = len(s)
    if n < 1:
        return s
    else:
        s_aux_1 = longest_palindrome_substring_alt(s[1:n - 1])
        if len(s_aux_1) == n - 2 and s[0] == s[n - 1]:
            return s
        else:
            s_aux_2 = longest_palindrome_substring_alt(s[1:n])
            s_aux_3 = longest_palindrome_substring_alt(
                s[0:n - 1])
            if len(s_aux_2) > len(s_aux_3):
                return s_aux_2
            else:
                return s_aux_3
```

## 7.5 分形

分形可以理解为一种在不同尺度下结构重复的几何对象。在本节中，我们将学习如何生成科赫雪花和西尔宾斯基地毯，这是最早开发的两个分形图像。

### 7.5.1 科赫雪花

科赫雪花是由多条与“科赫曲线”相关的线段组成的分形图像。这些曲线是通过以下方式迭代修改图像中的线段形成的。考虑一条初始线段，如图 7.10 所示，长度为 L。其思路是将其转换为迭代 1 中显示的曲线，该曲线有四条长度为 L/3 的较小线段。该过程只是将初始线段分成三段相等的线段，但用两条边长为 L/3 的等边三角形的边替换中间那一段。因此，新曲线的长度为 4L/3。科赫曲线分形是通过对图像中的每条线段重复该过程形成的。例如，在图 7.10 中，迭代 2 的曲线是通过将变换应用于迭代 1 图像的四条线段形成的。新曲线包含 16 条长度为 L/9 的线段。因此，其总长度为 (4/3)^2 L。请注意：

![](img/b600ed831cda07dfedb629b85747f559_261_0.png)

图 7.10 科赫曲线分形。

经过 n 次迭代后，曲线的长度为 (4/3)^n，当 n 趋于无穷大时，长度趋于无穷大。

科赫雪花是通过对等边三角形的三条线段应用相同过程构建的（即生成三条科赫曲线）。图 7.11 显示了生成科赫雪花过程的前几次迭代。

从计算角度来看，生成科赫曲线的问题需要三个输入参数：初始线段的两个端点 p 和 q（平面上的二维点），以及有限的迭代次数 n。问题的规模显然是 n，因为它决定了生成分形图像所需的步骤数。最简单的情况是 n = 0，此时算法仅从 p 到 q 绘制一条线段。

图 7.12 显示了我们将用于递归情况的问题分解。请注意，经过 n 次迭代的科赫曲线由四条经过 n - 1 次迭代的更简单的科赫曲线组成。主要的数学挑战是定义每条更简单科赫曲线的端点。图 7.13 解释了一种使用向量获取它们的方法。首先，点 p 和 q 可以理解为平面上的向量，如 (a) 所示。此外，令 v = q - p。原始线段上从 p 到 q 处三分之一和三分之二处的端点分别为 p + v/3 和 p + 2v/3，如 (b) 和 (c) 所示。最后一个端点

![](img/b600ed831cda07dfedb629b85747f559_262_0.png)

![](img/b600ed831cda07dfedb629b85747f559_262_1.png)

![](img/b600ed831cda07dfedb629b85747f559_262_2.png)

![](img/b600ed831cda07dfedb629b85747f559_262_3.png)

![](img/b600ed831cda07dfedb629b85747f559_262_4.png)

![](img/b600ed831cda07dfedb629b85747f559_262_5.png)

图 7.11 科赫雪花分形。

![](img/b600ed831cda07dfedb629b85747f559_263_0.png)

![](img/b600ed831cda07dfedb629b85747f559_263_1.png)

图 7.12 科赫曲线分解。

(x)，它不位于 p 和 q 之间的线段上，可以通过添加 p + v/3 + $R_{60^\circ}v/3$ 得到，其中：

```
\(\mathbf{R}_{60^\circ} = \begin{bmatrix} \cos(\pi/3) & -\sin(\pi/3) \\ \sin(\pi/3) & \cos(\pi/3) \end{bmatrix} = \begin{bmatrix} 1/2 & -\sqrt{3}/2 \\ \sqrt{3}/2 & 1/2 \end{bmatrix}\)
```

它是一个旋转矩阵，将向量逆时针旋转 60 度，如 (d) 所示。

清单 7.8 依赖 Numpy 和 Matplotlib 包来生成科赫曲线。基本情况只是从 p 到 q 绘制一条线段。递归情况使用近似端点四次调用该方法，将迭代次数减少一。科赫雪花可以通过为构成等边三角形的三条初始线段生成科赫曲线来获得。最后，请注意，代码定义了列向量，这与大多数将向量对应为列向量的文本一致。





![](img/b600ed831cda07dfedb629b85747f559_264_0.png)

图 7.13 应用与科赫曲线相关的迭代时，较短线段的新端点。

### 7.5.2 西尔宾斯基地毯

西尔宾斯基地毯是另一种经典分形，其自顶向下形成方式如下。给定一个边长为某个长度 s 的空白正方形，将其划分为 9 个高和宽均为 s/3 的小正方形，并绘制（即用某种颜色填充）中间的正方形，如图 7.14 的第 1 次迭代所示。随后，可以对中间正方形周围的八个较小空白正方形重复该过程。这将得到图 7.14 第 2 次迭代中的图像。该过程可以进一步重复至第 n 次迭代。最后，图 7.14 绘制了一个用于参考的包围图像的正方形框，但它不属于分形本身。

该问题的输入可以是一个初始二维点 p，用于标记初始空白正方形（无边框）的中心，其边长 s，以及所需的迭代次数 n。显然，问题的规模由 n 决定，基本情况发生在 n = 0 时，此时不需要任何操作。

图 7.15 展示了一般递归情况下问题的分解，其中正方形被划分为九个边长为 s/3 的子正方形。清单 7.9 展示了该方法的一种可能实现。当 n > 0 时，它首先绘制一个以 p 为中心的正方形，其左下角位于点 p - [s/6, s/6]，而其宽度和

### 清单 7.8 生成科赫曲线和科赫雪花的代码。

```python
import math

import numpy as np
import matplotlib.pyplot as plt

def koch_curve(p, q, n):
    if n == 0: # The base case is just a line segment
        plt.plot([p[0, 0], q[0, 0]], [p[1, 0], q[1, 0]], 'k-')
    else:
        v = q - p
        koch_curve(p, p + v / 3, n - 1)
        R_60 = np.matrix([[math.cos(math.pi / 3),
                         -math.sin(math.pi / 3)],
                         [math.sin(math.pi / 3),
                          math.cos(math.pi / 3)]])
        x = p + v / 3 + R_60 * v / 3
        koch_curve(p + v / 3, x, n - 1)
        koch_curve(x, p + 2 * v / 3, n - 1)
        koch_curve(p + 2 * v / 3, q, n - 1)

def koch_snowflake(n):
    p = np.array([[0], [0]])
    q = np.array([[1], [0]])
    r = np.array([[0.5], [math.sqrt(3) / 2]])
    koch_curve(q, p, n)
    koch_curve(r, q, n)
    koch_curve(q, r, n)

fig = plt.figure()
fig.patch.set_facecolor('white')
koch_snowflake(3)
plt.axis('equal')
plt.axis('off')
plt.show()
```

高度为 s/3（这些值由 Matplotlib 的 Rectangle 方法使用）。随后，它递归地在剩余的八个较小正方形上绘制八个西尔宾斯基地毯，其

![](img/b600ed831cda07dfedb629b85747f559_266_0.png)

![](img/b600ed831cda07dfedb629b85747f559_266_1.png)

![](img/b600ed831cda07dfedb629b85747f559_266_2.png)

![](img/b600ed831cda07dfedb629b85747f559_266_3.png)

图 7.14 经过 0、1、2 和 3 次迭代后的西尔宾斯基地毯。

迭代次数为 $n - 1$，大小为 $s/3$，位于剩余的八个较小正方形上。这些正方形中心的坐标仅为 p 在每个维度上加上 $s/3$、$0$ 或 $-s/3$。最后，第 39–41 行的代码仅绘制初始空白正方形的边缘。

## 7.6 练习

- 练习 7.1 — 实现计算二项式系数的 (3.2) 中的函数。

- 练习 7.2 — 本练习的目标是为第 7.1 节中描述的沼泽遍历问题的一个变体开发解决方案。在

![](img/b600ed831cda07dfedb629b85747f559_267_0.png)

图 7.15 西尔宾斯基地毯分解。

清单 7.1 和 7.2 中，输入矩阵在每次新函数调用时都会缩减，直到仅为一个列向量。在某些编程语言中，在每次递归调用时传递整个输入矩阵更简单（在某些情况下是必要的）。在这些情况下，问题的规模可以通过额外参数来确定。实现所提及算法的一个变体，以确定是否存在一条穿过沼泽（向右推进）的路径，该路径始于路径 \(a_{r,c}\)。因此，该方法需要额外参数 \(c\)，并且可以在每次递归调用时传递整个输入矩阵。

- **练习 7.3** — 实现一个递归方法，模拟打印标有英寸的英国尺子的刻度。给定某个非负整数 \(n\)，程序应在控制台上打印如图 7.16 所示的刻度，从 0 到 \(n\) 英寸。此外，它将根据参数 \(k\) 指定的某个精度打印英寸的细分。特别是，每英寸将被分为 \(2^k\) 部分（即，

### 清单 7.9 生成西尔宾斯基地毯的代码。

```python
import numpy as np
import matplotlib.pyplot as plt
from matplotlib.patches import Rectangle

def sierpinski_carpet(ax, p, n, size):
    if n > 0:
        ax.add_patch(Rectangle((p[0, 0] - size / 6,
            p[1, 0] - size / 6),
            size / 3, size / 3,
           facecolor=(0.5, 0.5, 0.5),
           linewidth=0))

    q = np.array([[-size / 3], [-size / 3]])
    sierpinski_carpet(ax, p + q, n - 1, size / 3)
    q = np.array([[-size / 3], [0]])
    sierpinski_carpet(ax, p + q, n - 1, size / 3)
    q = np.array([[-size / 3], [size / 3]])
    sierpinski_carpet(ax, p + q, n - 1, size / 3)

    q = np.array([[0], [-size / 3]])
    sierpinski_carpet(ax, p + q, n - 1, size / 3)
    q = np.array([[0], [size / 3]])
    sierpinski_carpet(ax, p + q, n - 1, size / 3)

    q = np.array([[size / 3], [-size / 3]])
    sierpinski_carpet(ax, p + q, n - 1, size / 3)
    q = np.array([[size / 3], [0]])
    sierpinski_carpet(ax, p + q, n - 1, size / 3)
    q = np.array([[size / 3], [size / 3]])
    sierpinski_carpet(ax, p + q, n - 1, size / 3)


fig = plt.figure()
fig.patch.set_facecolor('white')
ax = plt.gca()
p = np.array([[0], [0]])
sierpinski_carpet(ax, p, 4, 1)
ax.add_patch(Rectangle((-1 / 2, -1 / 2), 1, 1,
    fill=False, edgecolor=(0, 0, 0),
    linewidth=0.5))
plt.axis('equal')
plt.axis('off')
plt.show()
```

![](img/b600ed831cda07dfedb629b85747f559_269_0.png)

![](img/b600ed831cda07dfedb629b85747f559_269_1.png)

图 7.16 英国尺子刻度模拟。

它将打印 1/2^k 英寸的细分。在图 7.16(a) 中 k = 2，而在 (b) 中 k = 3。最后，表示 1/2^j 英寸细分（j 取最小可能值）的刻度将由 k + 1 - j 个连字符表示。例如，在 (b) 中，表示 1/4（以及 3/4、5/4、7/4 等）英寸的刻度出现时带有 3 + 1 - 2 = 2 个连字符。

- 练习 7.4 — 本练习的目标是解决我们将称之为“侧向”汉诺塔问题的汉诺塔变体。假设三根杆从左到右排列。规则与原问题相同，但不允许直接在左杆和右杆之间移动单个盘子，如图 7.17 所示。设计一个使用多重递归的过程，将 n 个盘子的堆栈从左杆移动到右杆，或反之亦然（练习 9.7 涵盖了在中间杆与左杆或右杆之间移动盘子的方法）。此外，确定移动 n 个盘子的堆栈所涉及的单个盘子移动次数。

![](img/b600ed831cda07dfedb629b85747f559_270_0.png)

图 7.17 “侧向”汉诺塔变体的规则。

- **练习 7.5** — 实现一个计算二叉搜索树节点数量的函数。假设它按第 5.3 节所述编码为四个组件的列表。

- **练习 7.6** — 实现一个 Python 函数，给定包含 n 个元素的输入列表 **a**，确定其中由相邻相同元素组成的最长子列表。例如，对于 **a** = [1, 3, 5, 5, 4, 4, 4, 5, 5, 6]，结果为 [4, 4, 4]。以类似于清单 7.6 的方式分解问题，并使用一个辅助递归函数来确定列表的所有元素是否相同。此外，实现一个不需要调用辅助方法的递归函数，类似于清单 7.7。

- **练习 7.7** — 设计并编写一个递归方法，计算给定包含 n 个元素的列表 **a** 中的最长回文子序列。这与第 7.4 节描述的问题不同，因为列表的子序列不一定包含其相邻元素。例如，[1, 3, 4, 4, 6, 3, 1, 5, 1, 3] 的最长回文子序列是 [1, 3, 4, 4, 3, 1]，而最长回文（相邻）子列表是 [3, 1, 5, 1, 3]。

- **练习 7.8** — 实现一个绘制西尔宾斯基三角形的递归方法（参见图 1.1）。从自顶向下的角度来看，西尔宾斯基三角形可以通过从形式为 $\Delta$ 的等边三角形开始生成，该三角形被分为四个大小为原始三角形一半的较小等边三角形。其中一个将具有 $\nabla$ 形式，但三个将是 $\Delta$ 三角形。该过程对这三个三角形迭代重复（参见图 7.18）。该方法应接收用于参考的二维点坐标（例如，三角形的左下顶点）、三角形底边的长度以及要执行的迭代次数 n。最后，使用 Numpy 和 Matplotlib 包。





### 初始三角形

![](img/b600ed831cda07dfedb629b85747f559_271_0.png)

### 迭代 1

![](img/b600ed831cda07dfedb629b85747f559_271_1.png)

### 迭代 2

![](img/b600ed831cda07dfedb629b85747f559_271_2.png)

### 迭代 3

![](img/b600ed831cda07dfedb629b85747f559_271_3.png)

### 迭代 4

![](img/b600ed831cda07dfedb629b85747f559_271_4.png)

### 迭代 5

![](img/b600ed831cda07dfedb629b85747f559_271_5.png)

图 7.18 经过 0、1、2 和 3 次迭代后的西尔宾斯基三角形。

![](img/b600ed831cda07dfedb629b85747f559_272_0.png)

![](img/b600ed831cda07dfedb629b85747f559_272_1.png)

![](img/b600ed831cda07dfedb629b85747f559_272_2.png)

![](img/b600ed831cda07dfedb629b85747f559_272_3.png)

![](img/b600ed831cda07dfedb629b85747f559_272_4.png)

![](img/b600ed831cda07dfedb629b85747f559_272_5.png)

图 7.19 阶数为 1–6 的希尔伯特曲线。

练习 7.9 — 希尔伯特曲线是一种连续的充满空间的分形曲线。图 7.19 展示了前四条希尔伯特曲线。随着阶数增加，曲线长度呈指数增长，并逐渐填充边界正方形。问题的递归分解涉及将分形分解为四个较小阶数的曲线，并需要适当定向。此外，由于总曲线是连续的，四个较小的曲线需要连接，而正是这些连接最终将形成整条曲线。在这个具有挑战性的练习中，目标是实现一个递归方法来绘制阶数为 n 的希尔伯特曲线。

![](img/b600ed831cda07dfedb629b85747f559_274_0.png)

### Taylor & Francis

Taylor & Francis Group

http://taylorandfrancis.com

# 计数问题

> 音乐是人类心智在不知不觉中计数时所体验到的愉悦。
> — 戈特弗里德·莱布尼茨

递归在组合数学中被广泛使用，组合数学是研究计数的数学子领域，并在高级算法分析中发挥重要作用。本章专注于计算计数问题的递归解决方案，其目标是将一定数量的元素、实体、选择、概念等相加。一种常见策略是将待计数的项目分组为若干个不相交的子集，并将每个子集中的元素数量相加。在递归方面，原始问题将被分解为若干个子问题，结果将是这些较小问题输出的总和。

我们在前面的章节中已经见过几个此类问题。例如，计算前 n 个正整数的和可以解释为计算图 1.5(a) 中所示三角形结构的方块数量。另一个示例是与练习 3.8（和 4.11）相关的位计数问题。在本章中，我们将探讨两种替代的递归策略来计数位，这两种策略将依赖于两种不同的分解。

我们将看到，用于说明递归的最广泛使用的几个函数与基本的组合数学概念相关联。例如，阶乘、幂和二项式系数分别与排列、带重复的排列和组合相关。此外，斐波那契数也出现在许多组合数学问题中。在本章中，我们将通过分解相关的计数问题来推导这些函数，而不是拆解它们的

| [1,2,3,4] | [2,1,3,4] | [3,1,2,4] | [4,1,2,3] |
|---|---|---|---|
| [1,2,4,3] | [2,1,4,3] | [3,1,4,2] | [4,1,3,2] |
| [1,3,2,4] | [2,3,1,4] | [3,2,1,4] | [4,2,1,3] |
| [1,3,4,2] | [2,3,4,1] | [3,2,4,1] | [4,2,3,1] |
| [1,4,2,3] | [2,4,1,3] | [3,4,1,2] | [4,3,1,2] |
| [1,4,3,2] | [2,4,3,1] | [3,4,2,1] | [4,3,2,1] |

图 8.1 前四个正整数的可能排列（列表）。

数学公式和定义。虽然这些问题本质上是数学问题，但我们将通过应用与前面章节中相同的概念、技能和方法来解决它们。

最后，由于问题的解决方案要么简单易于编程，要么在书中前面已经出现过，本章将不包含代码（一些练习建议实现函数）。在这方面，其主要目的是通过分析不同类别的计算问题来激发递归思维。

## 8.1 排列

一组元素的排列可以理解为这些元素的特定序列（它也可以表示重新排列给定序列中元素顺序的动作）。在本节中，我们将分析“无重复”的排列，其中所有元素都互不相同。具体来说，考虑一个计数问题，其目标是确定使用 n 个不同项目可以生成多少种不同的排列。为简单起见，假设 n 个元素是整数 1, 2, ..., n，而排列是这些元素的列表。对于 n = 4，有 24 种不同的排列，如图 8.1 所示的列表所示（第 12.2.2 节将描述生成所有这些排列的算法）。

![](img/b600ed831cda07dfedb629b85747f559_277_0.png)

图 8.2 计算 $n$ 个不同元素可能排列数的问题分解，记为 $f(n)$。

为了定义一个给定 $n$ 的数学递归函数以提供结果，我们可以像往常一样使用图 2.1 中的模板。对于计数问题，问题的大小与待相加项目的总数相关。在这个问题中，大小仅为 $n$，因为排列数量作为 $n$ 的函数增长。当 $n=1$ 时出现一个平凡的基例，此时只有一种可能的排列可以用单个元素形成。此外，我们可以考虑 $n=0$ 的情况。虽然看起来结果可能是 0 种排列，但出于方便，数学家认为构建排列有一种方式。例如，如果排列对应于列表，那么我们可以认为当 $n=0$ 时，可以构建空列表。

对于递归情况，我们可以通过考虑 $n$ 个大小为 $n-1$ 的子问题来拆分结果，如图 8.2 所示，其中每个子问题计算可能排列的不同子集。令 $f(n)$ 表示计算 $n$ 个不同元素可能排列数量的函数。如果我们将一个元素固定在排列的第一个位置，那么我们需要计算将剩余 $n-1$ 个元素排列在其余位置的方法数量。按定义，这个数量是 $f(n-1)$，我们可以假设通过归纳法已知。最后，由于 $n$ 个元素中的任何一个都可以出现在排列的第一个位置，因此 $f(n)$ 简单地定义为 $f(n-1)$ 相加 $n$ 次，这显然可以表示为 $n \cdot f(n-1)$。

![](img/b600ed831cda07dfedb629b85747f559_278_0.png)

图 8.3 前四个正整数可能排列的分解。

因此，连同基例，函数定义为：

```
f(n) = \begin{cases} 1 & \text{if } n = 0, \\ n \cdot f(n - 1) & \text{if } n > 0, \end{cases}
```

这是阶乘函数（n = 1 的基例是多余的）。图 8.3 显示了 n = 4 时分解背后的推理，其中待计数的排列被分为 4 个子集（对应于大小为 n - 1 的子问题），每个子集包含共享相同第一个元素的排列。

最后，不难看出阶乘函数提供了所需的结果，因为在排列中有 n 种方式选择第一个元素，n - 1 种方式选择第二个（在固定第一个之后），n - 2 种方式选择第三个，依此类推。这自然导致 n! = n x (n - 1) x (n - 2) x ... x 1 种不同的排列。然而，这种推理与迭代思维更加密切相关。相反，上面提出的递归解决方案依赖于归纳法和问题分解。

## 8.2 带重复的排列

考虑一组 n 个元素。在组合数学中，n 个元素中取 k 个元素的带重复排列是集合中 k <= n 个元素的序列，其中序列中元素的顺序很重要。使用列表表示排列，



![](img/b600ed831cda07dfedb629b85747f559_279_0.png)

图 8.4 带重复的 n 个元素的 k 元变换示例。

[a1, a5, a8] 和 [a8, a5, a1] 是集合 {a1, a2, ..., a10} 中元素的两个不同的 3 元变换。此外，如果元素可以在序列中出现多次，则这些变换称为“带重复”（例如，[a1, a5, a1] 是一个有效的变换）。在本节中，我们将研究这些变换。图 8.4 说明了一个具体示例，其中方形代表集合的元素，圆圈描绘序列中项目的位置，箭头指示序列沿特定位置所选的元素（练习 8.1 使用替代表示）。通过“乘法原理”不难看出，n 个元素的 k 元带重复变换的数量为 n^k，因为在序列的 k 个位置中的每一个位置都有 n 种选择元素的方法。尽管如此，我们将通过递归来推导这一点。

该问题通过参数 k 和 n 定义。虽然通过减小 k 和/或 n 可以简化问题，但在这种情况下，如果我们将问题的大小视为 k，则分解会更容易。当 k = 1 时出现一个平凡的基础情况，即从集合中选择元素有 n 种不同的方法。此外，类似于求排列的问题，我们也可以考虑 k = 0 的情况。在这种情况下，我们可以解释为可以构建一个单一的“空”变换。

对于递归情况，我们可以使用图 8.5 中的图表来开发递归规则。原始问题（记为 f(n, k)）如 (a) 所示，其中粗箭头涵盖了集合与序列之间的所有可能分配。(b) 中的图表显示了由将 k 减一而产生的子问题，该子问题计算了
![](img/b600ed831cda07dfedb629b85747f559_280_0.png)
![](img/b600ed831cda07dfedb629b85747f559_280_1.png)
图 8.5 计算 n 个元素的 k 元带重复变换数量的问题分解。
为 k - 1 个位置选择 n 个元素的所有方法。最后，由于选择最后一个 k-第元素有 n 种方法，变换的总数是 f(n, k-1) 累加 n 次。因此，递归函数定义为：

```
f(n, k) = \begin{cases} 1 & \text{if } k = 0, \\ f(n, k - 1) \cdot n & \text{if } k > 0, \end{cases}
```

这是幂函数 n^k（参见清单 4.1）。

## 8.3 组合

n 个不同项目的 k 元不带重复组合简单地是一个包含其中 k 个元素的子集。这些组合与变换相似，但元素出现的顺序无关紧要。因此，组合对应于集合而不是序列。例如，{a1, a2, a3} 是 {a1, a2, ..., a10} 中元素的一个组合，其中 {a1, a2, a3} 和 {a3, a1, a2} 是相同的。在本
![](img/b600ed831cda07dfedb629b85747f559_281_0.png)
图 8.6 计算 n 个元素的 k 元组合数量的问题分解。
节中，我们将研究 n 个不同项目的不同 k 元不带重复组合的数量。

在这个问题中，大小取决于 k 和 n 两者（其中 k <= n）。正如我们稍后将看到的，为了开发递归解，我们必须同时减小这两个参数。尽管如此，下一步是确定基础情况。当 k = n 时有一个平凡的情况，只有一个有效的组合，即 n 个元素的整个集合。当 k = 1 时出现另一个简单的情况，结果显然是 n。此外，当 k = 0 时，我们可以认为有一个有效的组合，即空集。与前几节一样，如果我们将 k = 0 的基础情况纳入，则无需使用 k = 1 的条件。

![](img/b600ed831cda07dfedb629b85747f559_282_0.png)

图 8.7 通过跨一步或两步爬楼梯的一种可能方式。

对于递归情况，我们将把组合的总数分解为两个集合。考虑一个包含 $n$ 个项目的初始集合：$\{a_1, a_2, \dots, a_n\}$，以及一个特定元素，例如 $a_1$。请注意，有两种类型的组合：(a) 包含 $a_1$ 的组合，和 (b) 不包含 $a_1$ 的组合。因此，原始问题（由 $f(n, k)$ 表示）可以通过区分这两种类型的组合来分解，如图 8.6 所示。如果组合包含 $a_1$，则剩余的 $k-1$ 个元素构成一个 $(k-1)$ 元组合，其项目属于子集 $\{a_2, \dots, a_n\}$，大小为 $n-1$。因此，这组组合的大小为 $f(n-1, k-1)$。相反，如果 $a_1$ 不存在于组合中，则这些组合将包含 $k$ 个元素，同样取自子集 $\{a_2, \dots, a_n\}$。因此，这种类型的组合数量为 $f(n-1, k)$。最后，由于结果是两种类型组合的总和，递归公式为 $f(n, k) = f(n-1, k-1) + f(n-1, k)$。最后，结合基础情况，函数定义如下：

```
f(n, k) = \begin{cases} 1 & \text{if } k=0 \text{ or } k=n, \\ f(n-1, k-1) + f(n-1, k) & \text{otherwise,} \end{cases}
```

这是二项式系数的定义（参见 (3.2)）。

## 8.4 楼梯攀爬

下一个问题的目标是计算爬 $n$ 级台阶的楼梯的可能方法数量，如果我们通过跨单步或两步来前进。图 8.7 显示了爬七级台阶楼梯的一种可能方式。

问题的大小显然是 $n$。我们可以考虑几个基础情况。如果 $n=1$，则只有一种爬楼梯的方法。如果 $n=2$，则可以跨两个单步，或者跨一个两步。此外，如果我们通过列表对爬楼梯的方式进行编码，我们
![](img/b600ed831cda07dfedb629b85747f559_283_0.png)
图 8.8 计算通过跨一步或两步爬楼梯的方法数量的问题分解。
也可以解释为当 n = 0 时有一种前进方式，结果将是一个空列表。

对于递归情况，我们可以如图 8.8 所示分解问题。原始问题如 (a) 所示，其中深色箭头表示爬 n 级台阶楼梯的总方法数，记为 f(n)。爬楼梯的方式可以分为两组。其中一组将包含第一步必然是单步的步骤序列。到达第一级台阶后，将有 f(n − 1) 种方法到达楼梯顶部（通过跨一步或两步），如 (b) 所示。因此，较粗的箭头代表一个大小为 n − 1 的子问题。在第二组序列中，第一步是两步跨越。在这种情况下，将有 f(n − 2) 种方法爬楼梯，如 (c) 所示，其中较粗的箭头表示一个大小为 n − 2 的子问题。最后，由于两组序列都代表爬楼梯的总方法数，解为 f(n − 1) + f(n − 2)。结合基础情况，函数可以定义如下：

```
f(n) = \begin{cases} 1 & \text{if } n = 1, \\ 2 & \text{if } n = 2, \\ f(n-1) + f(n-2) & \text{if } n \ge 3, \end{cases}
```
![](img/b600ed831cda07dfedb629b85747f559_284_0.png)

图 8.9 曼哈顿路径问题。

这与斐波那契函数 \( F(n) \) 非常相似（参见 (1.2)）。具体来说，\( f(n) = F(n + 1) \)。

## 8.5 曼哈顿路径

在许多城市中，街道和大道相互垂直。假设它们在图 8.9 所示的坐标系中排列成规则网格。在这个问题中，目标是确定从大道 0 和街道 0 出发，步行到大道 \( m \ge 0 \) 和街道 \( n \ge 0 \) 的交叉口的方法数量（其中 \( m \) 和 \( n \) 是整数）。为此，假设你每次只能向更高编号的街道或大道前进一步，即向上或向图中的右侧。

我们可以认为问题的大小是 \( \min(m, n) \)。在这种情况下，当任一参数为 0 时出现最小的问题，因为到达点 \( (m, n) \) 只有一条有效路径，它将形成一条直线段。此外，如果两个参数都为零，我们也可以解释为存在一条“空”路径。

问题可以如图 8.10 所示分解为两个独立的子问题。令 \( f(m, n) \) 表示从 \( (0, 0) \) 到 \( (m, n) \) 的路径总数。请注意，我们可以根据第一步的走法将路径分为两个不相交的集合。如果我们先向右走，则到达 \( (1, 0) \)。从该点开始，将有 \( f(m - 1, n) \) 种方法到达 \( (m, n) \)。或者，如果第一步是向上，则将有 \( f(m, n - 1) \) 条从 \( (0, 1) \) 到 \( (m, n) \) 的路径。将这些数量相加即可得到递归规则。函数可以编码如下：

```
f(m, n) = \begin{cases} 1 & \text{if } m = 0 \text{ or } n = 0, \\ f(m - 1, n) + f(m, n - 1) & \text{otherwise.} \end{cases}
```





![](img/b600ed831cda07dfedb629b85747f559_285_0.png)

图 8.10 曼哈顿路径问题的分解。

最后，到达 $(m, n)$ 的路径由 $m + n$ 步组成，其中 $m$ 步向右，$n$ 步向上。换句话说，路径可以看作长度为 $m + n$ 的二进制序列。因此，可以通过描述序列中向右移动出现的位置来指定路径（即从 $n + m$ 个元素中选取 $m$ 个元素的组合），或者等价地，描述向上移动出现的位置（即从 $n + m$ 个元素中选取 $n$ 个元素的组合）。因此，该函数是一个二项式系数：

```
f(m, n) = \binom{m+n}{n} = \binom{m+n}{m} = \frac{(m+n)!}{m! \cdot n!}.
```

最后，该公式也可以解释为 $m + n$ 个元素的带重复排列数，其中 $m$ 个（向右移动）相同，$n$ 个（向上移动）也相同。

## 8.6 凸多边形三角剖分

多边形的三角剖分可以看作是一组不重叠、覆盖多边形整个面积，并由多边形顶点组成的三角形集合。图 8.11 展示了包含七个顶点的凸多边形的两种三角剖分（凸多边形是指连接内部任意两点的线段也位于多边形内部的多边形）。下一个问题是定义一个函数，以确定包含 n 个顶点的凸多边形可以三角剖分的不同方式。

问题的规模为 n。当 n = 3 时出现一个平凡的基本情况，结果显然为 1。此外，与本章讨论的前面问题类似，如果 n = 2，我们也可以将结果解释为 1（这将在下面证明）。

递归情况比前面的例子更复杂，因为解需要考虑若干个更小规模的子问题。为了理解分解，我们将使用一个具体的例子。例如，考虑图 8.12 中八边形的底边。自然，它必须属于三角剖分中的某个三角形，并且有 6 个（n − 2）个不同的三角形包含该边，再加上边不是端点的 6 个多边形顶点之一。因此，三角剖分可以根据与底边相关的特定三角形分为 6 个不相交的集合。换句话说，一个阴影三角形定义了一组特定的三角剖分，三角剖分的总数将是这六个集合中三角剖分数量之和。

一旦固定了某个特定的阴影三角形，三角形每一侧都有两个相邻的凸多边形（其中一个可能为空）需要进行三角剖分。注意，两个多边形将共享阴影三角形的一条边。根据乘法原理，

![](img/b600ed831cda07dfedb629b85747f559_286_0.png)

图 8.11 同一个包含七个顶点的凸多边形的两种可能三角剖分。

![](img/b600ed831cda07dfedb629b85747f559_286_1.png)

图 8.12 与八边形 $(n = 8)$ 的一条边相关的六个 $(n - 2)$ 个可能三角形。

相邻多边形之一的三角剖分方式数量，乘以用另一个多边形可以构建的三角剖分数量，将是与阴影三角形相关的三角剖分数量。这在图 8.13 中得到说明。令 f(n) 表示解决该问题的函数。在 (a) 中，阴影三角形在左侧留下一个规模为 4 的子问题，在右侧留下另一个规模为 5 的子问题。包含阴影三角形的三角剖分数量将是 f(4) · f(5)。在 (b) 中，一个子问题的规模为 7，而另一个子问题的规模为 2。因此，与该阴影三角形相关的三角剖分数量为 f(7) · f(2)。注意，尽管一个多边形（与 f(2) 相关）是空的，但包含阴影三角形的可能三角剖分数量由 f(7) 提供。这证明了将 f(2) = 1 作为基本情况的合理性。

最后，我们必须加总与六个阴影三角形相关的所有三角剖分。在示例中，我们有：

$f(8) = f(2)f(7) + f(3)f(6) + f(4)f(5) + f(5)f(4) + f(6)f(3) + f(7)f(2)$，

![](img/b600ed831cda07dfedb629b85747f559_287_0.png)

图 8.13 针对固定三角形的凸多边形三角剖分问题的分解。

![](img/b600ed831cda07dfedb629b85747f559_287_1.png)

$f(8) = f(2)f(7) + f(3)f(6) + f(4)f(5) + f(5)f(4) + f(6)f(3) + f(7)f(2)$

图 8.14 与八边形相关的三角剖分总数。

如图 8.14 所示。一般来说，递归函数可以定义为：

```
f(n) = \begin{cases} 1 & \text{if } n=2, \\ \sum_{i=2}^{n-1} f(i) \cdot f(n+1-i) & \text{if } n>2. \end{cases}
```

注意，不需要为 n = 3 添加额外的基本情况。

最后，f(n) 与卡塔兰数相关，卡塔兰数在组合数学中经常出现，可以定义为：

```
C(n) = \begin{cases} 1 & \text{if } n=0, \\ \sum_{i=0}^{n-1} C(i) \cdot C(n-1-i) & \text{if } n>0. \end{cases} (8.1)
```

特别是，f(n) = C(n - 2)。

## 8.7 圆金字塔

以下问题是确定在金字塔结构中沿行排列多个圆的可能方式数量。从底部的一行相邻圆开始，可以通过遵守以下规则在上方行放置圆：

- a) 一行上的所有圆必须相邻放置。换句话说，一行中的圆之间不能有间隙。
- b) 不在底部行上的每个圆都必须放置在紧邻下方行的两个圆之上，形成一个等边三角形金字塔。

![](img/b600ed831cda07dfedb629b85747f559_288_0.png)

图 8.15 有效和无效的圆金字塔。

图 8.15 展示了圆的有效和无效配置示例。具体问题是定义一个函数，计算从底部行有 n 个圆开始可以形成的有效圆金字塔的数量。

问题的规模为 n。当 n = 1 时出现一个平凡情况，输出显然为 1。对于递归情况，我们将通过将可能的金字塔配置分为若干个不相交的组来分解问题，具体取决于在紧邻底部上方的一行放置了多少个圆。图 8.16 说明了 n = 4 时的想法。关键观察是，底部行中具有相同圆数的较小金字塔（子问题）可以放置在原始问题底部圆的上方多个位置，如图 8.17 所示。特别是，给定初始输入参数 n，有 n - i 种方式放置一个大小为 i 的相同金字塔。在图中，i = 3 且 n = 7，这意味着有 n - i = 4 种方式将大小为 3 的相同金字塔放置在初始 n - i 个圆之上。

最后，由于较小子问题的规模范围从 1 到 n-1，函数必须加总所有这些可能的圆配置。此外，一个有效情况是不在 n 个初始圆上方放置任何圆。因此，函数还必须为这种特定情况加上一个单位。下面的定义

![](img/b600ed831cda07dfedb629b85747f559_289_0.png)

图 8.16 底部行有 n = 4 个圆的金字塔，根据紧邻上方一行出现的圆数进行分组。

指定了解决该问题的函数：

![](img/b600ed831cda07dfedb629b85747f559_290_0.png)

![](img/b600ed831cda07dfedb629b85747f559_290_1.png)

图 8.17 针对固定规模子问题的圆金字塔问题分解。

![](img/b600ed831cda07dfedb629b85747f559_290_2.png)

图 8.18 集合 {a,b,c,d} 中四个项目的两个元素带重复排列。

```
f(n) = \begin{cases} 1 & \text{if n=1,} \\ 1 + \sum_{i=1}^{n-1} (n-i) \cdot f(i) & \text{if n>1.} \end{cases} (8.2)
```

最后，结果是一个斐波那契数。特别是，可以证明 f(n) = F(2n - 1)，其中 F 是斐波那契函数。

## 8.8 练习

### 练习 8.1 — 令 f(n,k) 表示 n 个项目中 k 元素带重复排列的数量。有 n 种选择可能性



![](img/b600ed831cda07dfedb629b85747f559_291_0.png)

图 8.19 用 1 x 2 或 2 x 1 多米诺骨牌铺砌 2 x 10 矩形。

排列的第一个元素，再有 n 种方式选择第二个元素，依此类推。我们可以通过一棵高度为 k 的满树来展示所有这些可能性，该树的内部节点始终有 n 个子节点，叶子节点代表排列。图 8.18 展示了对 {a,b,c,d} 中 4 个项目的所有 2 元素带重复排列的示例。节点处描绘的列表表示随着排列逐步构建的部分序列，而标记的边表示将要附加到部分序列的特定选定项目。因此，从根节点到叶子节点的一条路径指定了一个特定的排列。

基于这些满树绘制图表，以便推导递归规则 f(n,k) = f(n,k-1) · n。这些树应表示原始问题和子问题。不过，为简化起见，省略边和节点旁的标签。

- **练习 8.2** — 假设给定 n 个相同的矩形“多米诺”骨牌，尺寸为 1 x 2（旋转 90° 后为 2 x 1），定义一个函数来确定创建 2 x n 矩形的方式数量。图 8.19 说明了 n = 10 的一个具体示例，其中骨牌显然不允许重叠。

- **练习 8.3** — 在篮球比赛中，一支球队可以通过三种不同的方式得分。“罚球”得一分，“两分球”值两分，而投中“三分线”以外的球得三分。定义一个函数来确定球队达到 n 分的方式数量。例如，得到三分有四种方式：1 + 1 + 1、1 + 2、2 + 1 和 3。因此，假设得分的顺序很重要。

- **练习 8.4** — 使用递归方法（而非依赖求和）求解练习 3.8（和 4.11）中的问题。如图 3.11 所示绘制原始问题，并在其中找出子问题。

- **练习 8.5** — 实现 (8.1) 中的函数 C(n)。

- **练习 8.6** — 在二叉树中，节点可以有零个、一个或两个子节点。指定一个递归函数 f(n)，用于确定包含 n 个节点的不同二叉树的数量。考虑区分左子节点和右子节点。例如，图 8.20 显示了 n = 3 个节点时可以形成的五种可能的二叉树。

![](img/b600ed831cda07dfedb629b85747f559_292_0.png)

![](img/b600ed831cda07dfedb629b85747f559_292_1.png)

- **练习 8.7** — 考虑第 8.7 节中的圆圈金字塔问题。本练习提出使用不同的分解来解决问题。特别是，它将根据高度对不同的圆圈金字塔进行分类，如图 8.21 所示，其中 g(h, n) 表示当底行有 n 个圆时可以形成的高度为 h 的圆圈金字塔的数量。因此，本练习的目标是递归定义 g(h, n)。最后，通过编码并计算底行包含 n 个圆的圆圈金字塔总数来验证函数的正确性：

```
\sum_{i=1}^n g(h, n) = f(n) = F(2n - 1), \quad (8.3)
```

其中 f 是 (8.2) 中的函数，F 是斐波那契函数。

# 互递归

> 独自一人我们能做的很少，但团结一致我们能做很多。
> — 海伦·凯勒

按定义，在方法体内直接调用自身的方法是递归的。但是，递归方法不一定非要调用自身。它可以调用另一个方法，而该方法反过来又调用它。因此，调用该方法可能会引发对它的多次调用。这种类型的递归称为互递归或间接递归。

通常，当多个方法以循环顺序相互调用时，它们就是互递归的。例如，考虑一组方法 {f1, f2, ..., fn}。如果 f1 调用 f2，f2 调用 f3，依此类推，最后 fn 再调用 f1，则这些方法被称为互递归。此外，它们不一定非要按严格的循环顺序相互调用。它们可以调用多个方法，包括自身，如图 9.1 所示，其中箭头表示方法调用（例如，f8 调用 f1 和 f4）。在示例中，只有 f3 直接调用自身，但所有方法都是互递归的。

应用互递归时，第一步是将问题分解为不同的问题（而不仅仅是子问题）。随后，通过依赖这些问题的子问题的解来设计这些问题的递归解。使用互递归时的关键观察是，在求解某个问题 P 时，我们将使用子问题的递归解，而这些子问题不一定是 P 的实例。当然，将原始问题分解为几个不同的问题需要更多工作。但是，一旦这些问题被定义，递归设计过程就类似于使用单个方法。换句话说，我们将像往常一样应用问题分解和归纳。此外，问题的更高复杂性和分解的性质将凸显这些概念的重要性。最后，本章包含几个具有挑战性的问题，其中一些是书中其他地方涵盖的问题的变体。如果读者理解解决方案，并且能够独立开发算法，他们将掌握递归思维技能的坚实基础。

![](img/b600ed831cda07dfedb629b85747f559_294_0.png)

图 9.1 互递归方法的调用。

## 9.1 数的奇偶性

用于说明互递归的最简单、最流行的问题之一是确定非负整数 n 的奇偶性。我们在清单 2.6 中已经看到一个通过将问题减少两个单位来确定 n 是否为偶数的解决方案。此外，练习 4.1 提出通过单个线性递归函数来解决该问题。在此情况下，我们将构建两个相互依赖的函数：一个用于检查 n 是否为偶数，另一个用于确定 n 是否为奇数。因此，除了解决原始问题（n 是否为偶数）之外，我们还将开发确定 n 是否为奇数的问题的解决方案。

设 f(n) 表示 n 是否为偶数，g(n) 表示 n 是否为奇数。假设 n 是问题的规模，对于 f(n)，当 n = 0 时达到基本情况，结果显然为真。或者，g(0) 为假。对于递归情况，我们可以将问题规模减少一个单位。由于我们将构建 f(n) 和 g(n)，我们

## 清单 9.1 用于确定非负整数 n 奇偶性的互递归函数。

```
def is_even(n):
    if n == 0:
        return True
    else:
        return is_odd(n - 1)

def is_odd(n):
    if n == 0:
        return False
    else:
        return is_even(n - 1)
```

可以通过归纳假设将它们应用于 n - 1。至关重要的是，我们可以使用 g(n - 1) 来构建 f(n)，并使用 f(n - 1) 来实现 g(n)。特别是，我们可以依赖平凡性质 f(n) = g(n - 1) 和 g(n) = f(n - 1)，以便像清单 9.1 中那样编码这两个互递归方法。

## 9.2 多人游戏

编写子程序时，良好的通用编程实践是尽可能使其简短简单，这通常能增强代码的可读性。在这方面，互递归在实现不同操作或行为时很有用。例如，在多人游戏中，单独的方法可以实现不同的角色。以下示例模拟了玩简单游戏时的两种不同策略。从棋盘上的 n 颗鹅卵石开始，两名玩家轮流将其从棋盘上移除。每次可以取一颗或两颗鹅卵石，移除最后一颗鹅卵石的玩家获胜。假设第一名玩家（Bob）决定每次取一颗鹅卵石，而第二名玩家（Alice）如果棋盘上剩余的鹅卵石数量为奇数则取一颗，如果为偶数则取两颗。

该游戏可以使用单个方法轻松编码。但是，清单 9.2 显示了一个基于两个互递归方法的解决方案，其中每个过程实现不同的策略。特别是，基本情况检查玩家是否会赢得游戏，而在递归情况下



## 清单 9.2 实现爱丽丝和鲍勃在游戏中策略的互相递归过程。

```
def play_Alice(n):
    if n <= 2:
        print('Alice wins')
    elif n == 1:
        # Alice removes one pebble
        play_Bob(n - 1) # Turn switches to Bob
    else:
        # Alice removes two pebbles
        play_Bob(n - 2) # Turn switches to Bob

def play_Bob(n):
    if n == 1:
        print('Bob wins')
    else:
        # Bob removes one pebble
        play_Alice(n - 1) # Turn switches to Alice
```

轮流切换到另一名玩家。传递给实现另一名玩家策略的函数的参数，会根据从棋盘上移除的鹅卵石数量而减少。需要注意的是，每种行为都在单独的过程中编码，这使得代码更易于理解和修改。最后，爱丽丝更复杂的策略明显优于鲍勃的。特别是，只有在游戏开始时只有一颗鹅卵石时，鲍勃才会获胜。

## 9.3 兔子种群增长

以下问题与关于人工兔子种群的思想实验相关，该种群按照以下规则增长：

- a) 最初，一对新出生的兔子（一雄一雌）被放置在一个田野中。
- b) 兔子需要一个月时间成熟。
- c) 成熟的兔子对在每月初交配，并在次月初生下另一对新出生的兔子。

![](img/b600ed831cda07dfedb629b85747f559_297_0.png)

图 9.2 兔子种群增长规则示意图。

- d) 母兔总是生下一对兔子（一雄一雌），它们只会与自身交配。
- e) 兔子永远不会死亡。

（计数）问题的目标是计算第 n 个月兔子种群的规模，记为 R(n)。接下来的小节将描述两种依赖互相递归的解法。

### 9.3.1 成年兔对和幼兔对

与其直接计算整个种群的规模，不如分别统计每个月中成年兔对和幼兔对的数量。这将导致两个不同规模为 n 的子问题。具体来说，设 A(n) 和 B(n) 分别表示第 n 个月的成年兔对和幼兔对的数量。关于基本情况，A(1) = 0 且 B(1) = 1，因为最初只有一对幼兔。在第二个月，兔子将成熟，但尚未产生任何后代。因此，B(2) = 0 且 A(2) = 1。

对于递归情况，决定种群增长的规则如图 9.2 所示，其中较小和较大的兔子分别描绘幼兔对和成年兔对。一方面，给定月份中的每一对幼兔在下个月会成熟为一对成年兔。另一方面，每对成年兔也会出现在下个月（因为兔子永不死亡），并且兔子也会交配，产生一对新的后代。

假设通过归纳法我们知道第 n-1 个月的成年兔对和幼兔对的种群规模（即 A(n-1) 和 B(n-1)），推导 A(n) 和 B(n) 的递归规则相当简单。首先，第 n 个月的幼兔对数量等于上个月的成年兔对数量，因为成年兔总是交配

## 清单 9.3 统计 n 个月后幼兔和成年兔种群规模的互相递归函数。

```
def adults(n):
    if n == 1:
        return 0
    else:
        return adults(n - 1) + babies(n - 1)

def babies(n):
    if n == 1:
        return 1
    else:
        return adults(n - 1)
```

并且需要一个月来生成一对新的幼兔。因此，B(n) = A(n - 1)。关于 A(n)，第 n-1 个月的所有成年兔对在第 n 个月仍然存活，因为兔子不死亡。此外，第 n-1 个月的所有幼兔对都将成熟并变成成年兔。因此，递归规则是 A(n) = A(n-1) + B(n-1)。这两个函数可以定义如下：

A(n) = \begin{cases} 0 & \text{if } n = 1, \\ A(n - 1) + B(n - 1) & \text{if } n > 1, \end{cases} (9.1)

B(n) = \begin{cases} 1 & \text{if } n = 1, \\ A(n - 1) & \text{if } n > 1, \end{cases} (9.2)

其中，对于 n = 2 的基本情况无需显式使用。这些正是在第 1.6.4 节中引入的函数。显然，A 是递归的，因为它调用自身。方法 B 间接调用自身，即先调用 A，而 A 又可以调用 B。清单 9.3 显示了这些函数的相应代码。

可以将前面的函数完全用自身来表示，如 (3.38) 和 (3.39) 所示。最后，兔子对的总数仅为 A(n) + B(n)，这恰好是第 n 个斐波那契数（参见练习 9.2）。

### 9.3.2 兔子家谱树

处理此问题的一种完全不同的方法是分析兔子家族（即谱系）树。图 9.3 显示了思想实验七个月后的这棵树，

![](img/b600ed831cda07dfedb629b85747f559_299_0.png)

图 9.3 七个月后的兔子家谱树。

其中，兔子旁边的标签表示它们的年龄（以月为单位）。最顶部的兔子对是第一个月被放置在田野中的初始对。观察可知，它有五对后代，第一对出生于第三月初（因此其年龄为 5 个月），最后一对出生于第七月初（因此，在第七个月末，兔子的年龄为一个月）。接下来的小节将探讨基于多重递归和互相递归的解法。

#### 9.3.2.1 使用多重递归的解法

处理此问题时首先想到的分解方法是如图 9.4 所示将其拆分。在这个特定示例中，规模为 7 的问题被拆分为五个较小的问题，规模从 1 到 5。观察可知，初始兔子对从第三个月开始生下一对新的后代，而每对后代都会有自己的后代。某一对子代兔子及其后代构成了与原问题较小的自相似子问题。因此，在递归情况下，表示解的函数 f(n) 是一个单位，对应于存活了 n 个月的一对兔子，加上其后代对的总数。形式上，该分解导致以下定义：

![](img/b600ed831cda07dfedb629b85747f559_300_0.png)

图 9.4 将兔子种群增长问题分解为自相似子问题的具体示例。

f(n) = \begin{cases} 1 & \text{if } n=1 \text{ or } n=2, \\ 1 + \sum_{i=1}^{n-2} f(i) & \text{if } n>2, \end{cases} (9.3)

该定义使用多重递归，并类似于 (1.7)。此外，图 2.4 中的图表显示了一般 n 的问题分解（回顾 f(n) = F(n)，其中 F 是斐波那契函数）。

#### 9.3.2.2 使用互相递归的解法

(9.3) 中的递归表达式可以使用基本循环实现，如清单 1.4 所示。我们即将看到的解法用递归函数替换了求和（如果编程语言不支持循环，这将是必要的）。

首先，只有在识别出多个问题时，才能应用互相递归。在此情况下，除了提供一个求解原问题的函数 f(n) 之外，我们还将考虑求解一个相似但不同的问题。具体来说，设 g(n) 表示兔子对的数量，

![](img/b600ed831cda07dfedb629b85747f559_301_0.png)

![](img/b600ed831cda07dfedb629b85747f559_301_1.png)

图 9.5 导致求解兔子种群增长问题的两种互相递归方法的问题的具体分解。

## 清单 9.4 统计 n 个月后兔子种群规模的替代互相递归函数。

```
def population_rabbits(n):
    if n <= 2:
        return 1
    else:
        return 1 + children_descendants(n - 2)

def children_descendants(n):
    if n == 0:
        return 0
    else:
        return (population_rabbits(n)
        + children_descendants(n - 1))
```

对应于一组 n 对兄弟姐妹及其所有后代，其中最年长的 n 个月大，第二年长的 n-1 个月大，依此类推。借助这个辅助函数，定义 f(n) 很简单。具体来说，对于给定输入 n，它将计算一个单位，对应于初始兔子对，加上在 n-2 处求值的函数 g，因为初始对永远比其最年长的子代大两个月。因此，f(n) 可以表示如下：

f(n) = \begin{cases} 1 & \text{if } n=1 \text{ or } n=2, \\ 1 + g(n-2) & \text{if } n > 2. \end{cases} (9.4)

这对应于图 9.5(a) 中 n=7 时的分解。

对于函数 g，问题的规模为 n。当 n=1 时出现一个平凡的基本情况，结果仅为 1。但是，也可以使用基本情况 g(0) = 0。对于递归情况，我们可以依赖图 9.5(b) 中 n=5 时的分解，该分解基于将问题规模减少一个单位。观察可知，兔子对的总数等于实验进行 n 个月后某个初始对的原问题（即 f(n)），加上兄弟姐妹家族及其后代，其中最年长的 n-1 个月大，即 g(n-1)。因此，g(n) 可以描述为：

g(n) = \begin{cases} 0 & \text{if } n = 0, \\ f(n) + g(n-1) & \text{if } n > 0. \end{cases} (9.5)





![](img/b600ed831cda07dfedb629b85747f559_303_0.png)

图 9.6 水处理厂谜题。

结果是一对互相递归调用的函数。此外，请注意，\(g(n)\) 只是实现了 \(\sum_{i=1}^n f(i)\)。因此，(9.4) 和 (9.5) 等价于 (9.3)。最后，对函数进行编码非常简单，如清单 9.4 所示。

## 9.4 水处理厂谜题

在“水处理厂谜题”中，有 \(n\) 个城市，每个城市都有一个水处理厂，沿河一侧分布，如图 9.6 所示。我们假设城市从左到右排列。每个城市产生的污水必须在某个厂（不一定是本城的）中处理，然后通过管道排入河流，相邻城市之间还有额外的管道相连。如果某个厂正在工作，它将处理本城的污水，加上来自相邻城市管道的任何水，并将其排入河流。然而，某个厂可能不工作。在这种情况下，本城的水，加上来自相邻城市的任何水，必须送到另一个城市。鉴于水在管道内只能单向流动，问题在于确定对于 \(n\) 个城市，有多少种不同的方式可以将处理后的水排入河流。最后，我们可以假设至少有一个厂会工作。

我们将看到两个解决这个计数问题的递归方案。第一个方案对城市间的水流进行建模，并使用多重递归。第二个方案考虑每个城市的排水方式，并基于三个互相递归的函数。

### 9.4.1 城市间的水流

水可以以三种方式流经连接相邻城市的每根 \(n-1\) 根管道，我们将用字符表示：'N' 表示无流动，'R' 表示水向右流动，'L' 表示水向左流动。

![](img/b600ed831cda07dfedb629b85747f559_304_0.png)

图 9.7 对城市间水流建模时的水处理厂谜题分解。

因此，我们可以将将水排入河流的一种方式建模为仅包含这些字符的长度为 \(n-1\) 的字符串。影响水流的唯一限制是，一个城市不能同时将其水送给两个相邻城市。因此，问题的目标是找出所有不包含子串 "LR" 的字符串。

问题的规模显然是 \(n\)。设 \(f(n)\) 表示解。如果只有一个城市，则其厂必须排放其水。因此，\(f(1) = 1\)。如果有两个城市，则有三种可能性，对应于包含三个字符中任意一个的长度为 1 的字符串。因此，\(f(2) = 3\)。请注意，如果两个厂都工作，它们将排放各自城市的水。然而，如果两个厂中有任何一个不工作，它将把水送到其相邻城市的厂。

图 9.7 说明了一种问题分解，该分解导致基于多重递归的算法。起初，我们可以形成的长度为 \(n-1\) 的字符串总数是长度为 \(n-2\) 的有效字符串数量的三倍，因为我们可以将三个字符中的任何一个追加到它们的末尾。这提供了一个项 \(3f(n-1)\)。然而，将 'R' 追加到以 'L' 结尾的字符串是不允许的（厂 \(n-1\) 会向两个方向发送水，这是不允许的）。因此，有必要减去所有以 'LR' 结尾的长度为 \(n-1\) 的可能字符串。这个数量是 \(f(n-2)\)。因此，递归规则是 \(f(n) = 3f(n-1) - f(n-2)\)。连同基础情况，函数可以定义为：

### 清单 9.5 基于多重递归的水处理厂谜题解法函数。

```
def water_multiple(n):
    if n == 1:
        return 1
    elif n == 2:
        return 3
    else:
        return 3 * water_multiple(n - 1) - water_multiple(n - 2)
```

\(f(n) = \begin{cases} 1 & \text{if } n = 1, \\ 3 & \text{if } n = 2, \\ 3f(n-1) - f(n-2) & \text{if } n > 2, \end{cases}\) (9.6)

并且可以像清单 9.5 所示那样轻松实现。最后，\(f(n) = F(2n)\)，其中 \(F\) 是斐波那契函数（参见练习 9.4）。

### 9.4.2 每个城市的排水

解决问题的另一种方法是建模每个厂发送水的方向。同样有三种可能性，我们也将用字符表示。具体来说：'v' 表示水排入河流，'>' 表示水发送到右边的城市，'<' 表示水将向左排放。在这种情况下，我们需要计数的元素是长度为 \(n\) 的字符串，它们不以 '<' 开头，也不以 '>' 结尾，并且不允许子串 '<>'。

我们将使用三个相关但替代的问题来构建基于互相递归的算法。考虑由三个字符组成的有效字符串，它们从左到右以一个非空子串开头，并以长度为 \(n\) 的子串结尾。根据长度为 \(n\) 的子串前面的字符，存在三种场景（该字符左侧的子串无关紧要）。这三个问题将包括确定在这三种情况下有效子串的数量。图 9.8 中的图表表示这些问题。它们的解由函数 $f_\vee(n)$、$f_>(n)$ 和 $f_<(n)$ 提供，其中下标表示长度为 \(n\) 的子串前面的字符。

![](img/b600ed831cda07dfedb629b85747f559_306_0.png)

图 9.8 水处理厂谜题互相递归解法的三个问题。

问题的规模自然是 \(n\)，其基础情况发生在 \(n=1\) 时。特别是，$f_\vee(1) = f_<(1) = 2$，因为最右侧字符有两个选项（'$\vee$' 和 '$<$'）。相反，$f_>(1) = 1$。因为最右侧城市的厂将接收来自相邻城市的水，它必须将其水排入河流。

问题的分解在图 9.9 中说明。对于 $f_\vee(n)$ 和 $f_<(n)$，长度为 \(n\) 的子串的第一个字符没有限制。因此，长度为 \(n\) 的有效字符串总数等于关于第一个字符的三种可能性下长度为 \(n-1\) 的有效字符串数量。形式上，对于两个函数，递归规则的右侧是 $f_\vee(n - 1) + f_>(n - 1) + f_<(n - 1)$。此外，由于它们的基础情况也相同，函数是相同的。特别是，我们有：

\[
f_\vee(n) = f_<(n) = \begin{cases} 2 & \text{if } n = 1, \\ f_\vee(n - 1) + f_>(n - 1) + f_<(n - 1) & \text{if } n > 1. \end{cases} \quad (9.7)
\]

相反，对于 $f_>(n)$，长度为 \(n\) 的字符串的第一个字符不能是 '<'。因此，递归规则的右侧是 $f_\vee(n - 1) + f_>(n - 1)$。连同其基础情况，函数是：

\[
f_>(n) = \begin{cases} 1 & \text{if } n = 1, \\ f_\vee(n - 1) + f_>(n - 1) & \text{if } n > 1. \end{cases} \quad (9.8)
\]

![](img/b600ed831cda07dfedb629b85747f559_307_0.png)
![](img/b600ed831cda07dfedb629b85747f559_307_1.png)
![](img/b600ed831cda07dfedb629b85747f559_307_2.png)

图 9.9 水处理厂谜题互相递归解法的三个问题分解。

![](img/b600ed831cda07dfedb629b85747f559_308_0.png)

图 9.10 循环汉诺塔谜题。

最后，原问题的解 $f(n)$ 可以用不同的方式表示：

$$f(n) = f_v(n - 1) + f_>(n - 1) = f_>(n).$$

第一个等式表示字符串的第一个字符可以是 'v' 或 '>'，在这种情况下，我们需要加上以这些字符开头的长度为 \(n-1\) 的有效字符串数量。第二个等式源自与 $f_>(n)$ 相关的递归规则。最后，可以证明 $f_v(n) = f_<(n) = F_{2n-1}$，且 $f_>(n) = F_{2n}$，其中 \(F\) 是斐波那契函数（参见练习 9.5）。

## 9.5 循环汉诺塔

以下问题被称为“循环”汉诺塔，它是经典汉诺塔谜题的一个变体（参见第 7.2 节）。虽然它引入了增加复杂性的约束，但思考问题及其解决方案的方式（即，移动单个磁盘或多个磁盘的堆栈）是类似的。因此，它构成了原问题的绝佳伴侣，可以加强读者对其解决方案的理解。此外，它还支持递归在问题求解中的重要性，因为（据作者所知）解决该问题的唯一已知迭代算法是通过模拟程序堆栈将递归解直接翻译而来（参见第 10.3 节）。

循环汉诺塔的规则与原问题相同，但单个磁盘受限于以循环模式移动。例如，如果 $A$、$B$ 和 $C$ 表示三根杆，那么 a



顺时针移动 n 个盘子

逆时针移动 n 个盘子

图 9.11 循环汉诺塔谜题中包含的两个不同问题的示意图。

盘子只允许从 A 移动到 B，从 B 移动到 C，或从 C 移动到 A。该问题可以通过将杆子排列成三角形配置，并且只允许在某个圆形方向上移动来可视化。特别是，我们假设盘子必须按顺时针方向移动，如图 9.10 所示。

该问题包括描述如何将一整叠 n 个盘子从一个原点杆（例如 A）移动到另一个目标杆，使用剩余的辅助杆。请注意，前面的陈述没有提到目标杆是 B 还是 C。事实上，解决该问题的关键洞察在于认识到，尽管单个盘子必须按特定的圆形方向移动（我们假设是顺时针），但我们可以构建不同的过程，以顺时针或逆时针方向移动一整叠 n 个盘子。换句话说，循环汉诺塔谜题包含两个不同的问题：顺时针移动 n 个盘子，或逆时针移动 n 个盘子，但每个单个盘子必须只按一个圆形方向移动。这两个问题都在图 9.11 中说明，其中 O、D 和 A 分别表示原点杆、目标杆和辅助杆。请注意，目标杆和辅助杆的位置会根据具体问题而变化。

图 9.12 用于实现解决循环汉诺塔谜题的递归方法的三个操作。

两个问题的大小自然是 n。对于基本情况，一种选择是认为它发生在 n = 1 时。这个平凡解决方案如果目标是顺时针移动一叠一个盘子，则涉及一次移动；如果盘子必须逆时针移动，则涉及两次移动。另一种可能性是如果 n = 0 则不执行任何操作，类似于清单 7.3 中的函数 `towers_of_Hanoi_alt`。

对于递归情况，我们可以通过将问题大小减少一个单位来分解问题。这意味着有三个操作可用于构建递归方法（参见图 9.12）。首先，我们可以根据问题规则顺时针移动单个盘子。此外，我们可以通过归纳法假设，我们可以将 n - 1 个盘子的堆栈顺时针或逆时针移动。

图 9.13 说明了从原点杆到目标杆顺时针移动一叠 n 个盘子的问题所涉及的步骤。首先，我们必须将 n - 1 个盘子移动到辅助杆，因为否则将无法移动最大的盘子。完成此任务的操作包括将 n - 1 个盘子的堆栈逆时针移动，从原点到辅助杆，并借助目标杆（步骤 1）。下一步（2）涉及将最大盘子插入目标杆的基本操作。最后，辅助杆上的 n - 1 个盘子需要移动到目标杆。同样，这是通过逆时针移动它们来完成的（步骤 3）。

清单 9.6 中的过程 clockwise 实现了该方法。思考该问题的方式与我们解决原始汉诺塔谜题的方式非常相似。因此，该算法几乎与清单 7.3 中的代码相同，区别在于递归调用涉及第二个方法。请注意，在编程完整算法时，我们假设 counterclockwise 可以正确工作，即使我们还没有写一行它的代码。

图 9.14 逆时针移动 n 个盘子的操作。

清单 9.6 循环汉诺塔谜题的互递归过程。

```python
def clockwise(n, o, d, a):
    if n > 0:
        counterclockwise(n - 1, o, a, d)
        print('Move disk', n, 'from rod', o, 'to rod', d)
        counterclockwise(n - 1, a, d, o)

def counterclockwise(n, o, d, a):
    if n > 0:
        counterclockwise(n - 1, o, d, a)
        print('Move disk', n, 'from rod', o, 'to rod', a)
        clockwise(n - 1, d, o, a)
        print('Move disk', n, 'from rod', a, 'to rod', d)
        clockwise(n - 1, o, d, a)
```

最后，图 9.14 显示了解决逆时针移动一叠 n 个盘子问题的操作，这些操作在清单 9.6 的过程 counterclockwise 中编码。这种情况需要更多工作，因为我们需要能够将最大盘子顺时针移动两次，以模拟一次逆时针移动。第一步包括通过递归调用逆时针移动 n - 1。这使我们能够执行将最大盘子插入辅助杆的基本移动（步骤 2）。在第三步，需要将 n - 1 个盘子的堆栈顺时针移回原点杆（通过调用先前实现的 clockwise 方法），以允许第四步中的第二个基本移动。最后，将最大盘子放置在目标杆后，最后的操作包括将 n - 1 个盘子的堆栈逆时针移动到目标杆。

## 9.6 语法和递归下降解析器

在计算机科学中，形式语法是一组指定形式语言语法的产生规则。换句话说，它描述了如何组合和构建形式语言字母表元素的序列，字母表是一组可以是单词、符号、数字、标点符号等的标记。在本节中，我们将看到一个涉及这些概念的更复杂的示例，通常在与编译器和语言处理器相关的高级课程中讲解。特别是，我们将实现一个计算器，它接收表示数学表达式的字符串，并输出其值。计算器将能够对数字进行加、减、乘、除运算。为简单起见，这些将对应于整数输入（尽管结果可以是有理数）。此外，它将能够处理括号以及位于左括号前的一元负号。

计算器的构建需要两个步骤。第一步将表示数学表达式的初始字符串 s 分解为一系列标记。在第二步中，这个标记列表由递归下降解析器根据形式语法进行分析，以求值初始表达式。在实践中，有强大的工具和库来完成这些任务，但我们将展示低级算法来解决它们，以提供更多互递归示例。自然，对所提及概念和主题的全面覆盖远远超出了本书的范围。

### 9.6.1 输入字符串的标记化

此阶段的目标是将表示数学表达式的输入字符串拆分为一系列连续的标记，这些标记可以是：

- 正整数或负整数：可选的 ‘-’ 符号，后跟一串数字。
- 运算符：‘+’、‘-’、‘*’ 和 ‘/’。
- 括号符号：‘(’ 和 ‘)’。

例如，如果输入字符串是 “-(6 / 3) - (-(4)) + (18-2)”，此第一个算法应生成以下列表：[‘-’, ‘(’, ‘-6’, ‘/’, ‘3’, ‘)’, ‘-’, ‘(’, ‘-’, ‘(’, ‘4’, ‘)’, ‘)’, ‘+’, ‘(’, ‘18’, ‘-’, ‘2’, ‘)’]。

首先，算法忽略空格和制表符（空白字符）。此外，请注意，负号可以扮演不同的角色。除了指定负数外，它还可以是一元运算符或二元运算符。例如，算法将 -6 解释为一个数字，因此不会为（一元）负号和 6 生成两个单独的标记。该示例还显示，一元负号可以出现在输入列表的开头，或在两个左括号符号之间。我们不久将看到的互递归函数是由于需要在输入中处理一元负号而产生的。





## 列表 9.7. 用于对数学表达式进行标记化的互递归函数。

```
def tokenize_unary(s):
    if not s or s == ' ' or s == '\t':
        return []
    elif len(s) == 1:
        return [s]
    elif s[0] == '\t':
        return tokenize_unary(s[1:])
    elif s[0].isdigit() or s[0] == '-':
        if not s[0].isdigit() and (s[1] == '-' or s[1] == '\t'):
            return [s[0]] + tokenize(s[2:])
        else:
            t = tokenize(s[1:])
            if t == []:
                return [s[0]]
            else:
                if is_number(t[0]):
                    t[0] = s[0] + t[0]
                else:
                    return [s[0]] + t
    else:
        if s[0] == '(':
            t = tokenize_unary(s[1:])
        else:
            t = tokenize(s[1:])
        return [s[0]] + t

def tokenize(s):
    if not s or s == ' ' or s == '\t':
        return []
    elif len(s) == 1:
        return [s]
    elif s[0] == '-' or s[0] == '\t':
        return tokenize(s[1:])
    elif s[0].isdigit():
        if s[1] == '-' or s[1] == '\t':
            return [s[0]] + tokenize(s[2:])
        else:
            t = tokenize(s[1:])
            if t == []:
                return [s[0]]
            else:
                if is_number(t[0]):
                    t[0] = s[0] + t[0]
                else:
                    return [s[0]] + t
    else:
        if s[0] == '(':
            t = tokenize_unary(s[1:])
        else:
            t = tokenize(s[1:])
        return [s[0]] + t
```

## 列表 9.8 检查字符串是否表示数字的函数。

```
def is_number(s):
    try:
        float(s)
        return True
    except ValueError:
        return False
```

数学表达式。最后，请注意，标记可以是由多个数字（以及可能的负号）组成的数字。

为了解决这个问题，我们将使用列表 9.7 中包含的两个类似函数，它们接收长度为 n 的输入字符串 s，并返回相应的标记列表。它们之间的区别在于，一个（表示为 tokenize_unary）会考虑将一元负号作为其第一个非空白字符接收，而另一个（称为 tokenize）则假设不会出现这样的负号。两种方法还通过列表 9.8 中描述的函数 is_number 检查字符串的内容是否对应于一个数字。

问题的规模是输入字符串的长度（n）。存在几个基本情况。如果字符串为空，或者它包含单个空白字符，则方法必须返回一个空列表。此外，如果字符串是单个字符（我们知道它不是空白字符，因为这在前面的条件中已经检查过），那么它应该返回一个包含该字符的列表。这两个条件都保证在递归情况下输入字符串将至少包含两个字符。因此，我们将能够安全地访问字符串的第二个元素，避免“字符串索引超出范围”错误。

本问题的递归情况比之前的示例更复杂，因为需要考虑几种情况。首先，如果输入字符串的第一个元素是空白字符，则应将其忽略。因此，两种方法都可以简单地返回使用输入字符串其余部分（s1..n-1）调用自身的结果。

#### 9.6.1.1 函数 tokenize()

为了分析剩余的递归情况，我们将首先关注 tokenize，它稍微简单一些。下一个递归情况发生在输入字符串的第一个字符（s0）是数字（第 36 行）时，它自然属于某个数字。然后，算法必须根据下一个字符（s1）或与剩余字符串（s1..n-1）关联的标记执行不同的操作。

首先，如果 s1 是空白字符，那么 s0 将构成一个标记。因此，该方法可以返回一个包含 s0 的列表，并与与 s2..n-1 相关的标记列表连接。例如，这可以通过以下图示看到：

![](img/b600ed831cda07dfedb629b85747f559_317_0.png)

否则，该方法通过递归调用计算与 s1..n-1 关联的标记，并将它们存储在列表 t 中（第 40 行）。如果该列表为空，那么该方法可以简单地返回与 s0 对应的标记（第 42 行）。相反，接下来的操作将取决于 s1..n-1 的第一个标记是否为数字。请考虑以下图示：

![](img/b600ed831cda07dfedb629b85747f559_317_1.png)

由于 t 的第一个标记（'+'）不是数字，算法必须将包含 s0 的列表与 t 连接（第 48 行）。

或者，如果 t 的第一个标记是数字，则该方法必须将字符 s0 追加到这个第一个标记（第 45 行和第 46 行）。以下图示说明了这个想法：

![](img/b600ed831cda07dfedb629b85747f559_317_2.png)

请注意，这是算法一次构建一个数值标记的方式。

最后，当字符串的第一个元素不是数字时，还有两个递归情况。由于函数已经检查过它不是空白字符（在第 34 行），该字符必须是运算符或括号，并将构成一个标记。因此，该方法将把这样的标记与解决 s1..n-1 问题的结果连接起来。但是，如果字符 s0 是左括号，那么子字符串的第一个标记可能是一元负号。在这种情况下，该方法必须调用函数 tokenize_unary（第 51 行）。在任何其他情况下，一元负号都不能作为第一个标记出现，该方法可以简单地调用自身（第 53 行）。

#### 9.6.1.2 函数 tokenize_unary()

函数 tokenize_unary 与 tokenize 非常相似。存在两个主要区别。一方面，如果在字符串的第一个位置遇到空白字符，该方法在第 7 行会调用自身。当然，算法仍然可能将一元负号作为字符串的第一个标记找到。

另一方面，如果第一个字符是负号，那么它必须是一元运算符。如果它位于数字之前，那么负号将成为数字的一部分，类似于它是一个数字。请考虑以下图示：

![](img/b600ed831cda07dfedb629b85747f559_318_0.png)

请注意，'-' 被追加到 '5' 以生成标记 '-5'。因此，第 8 行还检查 s0 是否为负号，第 12-20 行与第 40-48 行相同。

最后，由于以下细微差别，第 9 行也与第 37 行不同。如果数字后面有一个空白字符，那么这个数字将构成一个标记（第 9 行和第 10 行）。但是，一元负号后面可能有空白字符，但这并不意味着它将是一个标记。例如，给定字符串 "- 6"，算法只应返回标记 '-6'（而不是为每个非空白字符返回两个标记）。因此，第 9 行中的第一个条件确保该字符确实是一个数字，然后再继续执行第 10 行，在该行生成一个标记。最后，在处理像 "- 6" 这样的字符串时，第 12 行中的递归调用返回标记 '6'，忽略空白字符。因此，代码继续并在第 17 行将负号正确地追加到 6 上，就像它是一个数字一样。

## 9.6.2 递归下降解析器

生成标记列表后，我们准备处理它以评估初始数学表达式。当然，这些标记不能以任何随机顺序出现（例如，标记列表不能有两个连续的运算符或数字、不平衡的括号等）。它们必须符合正式语法的产生规则，这些规则描述了如何以有效的方式组合标记。粗略地说，产生规则用于将标记分层分组或拆分为属于某些类别的片段。对于我们的计算器，这些类将是“表达式”、“项”、“因子”以及我们将很快描述的其他一些类。为了理解这个想法，请考虑以下数学表达式：

```
-(2 + 3) + 2 * 8/4 - 3 * (4 + 2)/6 + 7 - (-(2 + 8) * 3).
```

图 9.15 显示，其中有五个由加号或减号（二元运算符）分隔的项。这些项可以进一步分解为由 '*' 或 '/' 分隔的“乘法”因子。示例仅展示了项 3 * (4 + 2)/6 如何被拆分为三个因子。需要注意的是，中间因子中的加号并不分隔初始表达式中的项，因为它出现在括号内。此外，表达式的第一个减号是一元运算符，自然不分隔项。一元负号也可以出现在两个左括号之间，如最后一项所示。

该图还显示，乘法因子可以是括号内的表达式（即“带括号的表达式”）。这意味着表达式、项和因子的定义是互递归的。请注意，表达式是加法项的序列，项是乘法因子的系列，因子可以是数字，也可以包含括号内的另一个表达式。当然，表达式、项或因子可以是单个数字。





```
Expression

-(2 + 3) + 2 * 8/4 - 3 * (4 + 2) / 6 + 7 - (-(2 + 8) * 3)

Term       Term       Term       Term       Term

3 * (4 + 2) / 6

Factor     Factor     Factor

( 4 + 2 )

Expression

4 + 2

Term       Term

4          2

Factor     Factor

4          2

Number     Number
```

可以递归地定义表达式。它的“大小”可以是其中包含的项数。基准情况发生在它仅由单个项组成时。但是，如果有多个项，则可以将递归实体的大小减少一个单位，并将其定义为一个更小的表达式加上或减去一个项。这些递归定义正是形式语法的产生式规则。如果符号 E 表示表达式，T 表示项，则表达式的产生式规则可以用以下符号描述：

```
E --> T | E+T | E-T,
```

其中，加号和减号是输入列表中的标记（二元运算符），竖线（|）可读作“或”，并为记号上的便利而使用，以便在单行中定义多个产生式规则。换句话说，（9.9）定义了三个产生式规则：E -> T、E -> E+T 和 E -> E-T。

尽管如此，鉴于我们要构建的计算器，（9.9）中表达式的定义是不完整的。特别是，还有一种与以一元减号开头、后跟带括号的表达式，并可能随后跟有多个乘法因子的项相关的基准情况。令 I 表示这些乘法因子的“反转”项（因为与一元运算符相关的符号变化），其中第一个因子是带括号的表达式。E 的产生式规则为：

```
E --> T | E+T | E-T | -I
```

同样，我们可以为语言中的其他元素构建递归（或非递归）定义。令 F 表示乘法因子，P 表示带括号的表达式，Number 表示整数标记。我们将使用的语法的完整描述如下：

```
E --> T | E+T | E-T | -I
T --> F | T*F | T/F
I --> P | P*T | P/T
F --> P | Number
P --> (E),
```

其中，‘+’、‘*’、‘/’、‘(’ 和 ‘)’ 是可能的输入标记。其他形式语法也是可能的，但开发它们远远超出了本书的范围。

![](img/b600ed831cda07dfedb629b85747f559_322_0.png)

图 9.16 实现计算器程序相关的递归下降解析器的互相递归函数的方法调用。

递归下降解析器是一种程序，它通过将语法的产生式规则实现为方法来分析标记列表，这些方法通常是互相递归的。具体来说，这些系统为产生式规则左侧出现的每个符号定义一个方法，并假设输入标记列表的类型由该符号指定。对于我们的计算器，我们将基于五个互相递归的函数构建一个递归下降解析器，分别对应符号 E、T、I、F 和 P（图 9.16 显示了方法如何相互调用）。例如，与 E 相关的函数将处理表达式，假设输入标记列表确实是一个表达式。以下小节将展示这些函数的可能实现。

### 9.6.2.1 函数 expression()

清单 9.9 包含一个处理表达式（E）的函数。首先，递归下降解析器的所有函数都会先检查标记列表是否为空，如果为空则引发语法错误异常。否则，该方法必须决定应用哪个产生式规则，假设输入标记列表表示一个表达式。选项如图 9.17 所示。一方面，表达式可以是单个常规项或反转项，如（a）和（b）所示。另一方面，如果它包含多个加法项，则表达式将被分解为一个更小的表达式，加上或减去一个项，如（c）所示。

### 清单 9.9 解析加法项数学表达式的函数

```
def expression(tokens):
    if tokens == []:
        raise SyntaxError('Syntax error')
    else:
        par_counter = 0
        i = len(tokens) - 1
        while i > 0 and ((tokens[i] == '+' and tokens[i] != '-')
            or par_counter > 0):
            if tokens[i] == ')':
                par_counter = par_counter + 1
            if tokens[i] == '(':
                par_counter = par_counter - 1
            i = i - 1
        if i == 0:
            if tokens[0] == '-':
                return - inverted_term(tokens[1:])
            else:
                return term(tokens)
        else:
            e = expression(tokens[0:i])
            t = term(tokens[i + 1:])
            if tokens[i] == '+':
                return e + t
            else:
                return e - t
```

为了识别这些情况，该函数使用一个 while 循环（第 7-14 行）从列表末尾开始（即从右向左）搜索出现在任何括号之外的第一个加号或减号二元运算符。该方法通过累加器变量 par_counter 跟踪左括号和右括号符号的数量。退出循环后，变量 i（如图 9.17(c) 所示）将包含找到的 ‘+’ 或 ‘-’ 标记的索引，或者如果未检测到任何标记则为 0，这意味着表达式中只有一个项。在这种情况下有两种可能性。如果输入列表的第一个标记是 ‘-’ 符号，则它必须是一个反转项（I）。然后函数可以返回使用输入标记列表评估方法 inverted_term(tokens[1:]) 的结果，但丢弃第一个 ‘-’ 标记（第 18 行）。否则，它将是一个常规项（T），函数可以在第 20 行调用 term(tokens)。或者，如果 `i` 大于 0，则 `tokens[i]` 将是一个加法二元运算符（`+` 或 `-`）。在这种情况下，函数会评估符号之前的整个表达式，将结果存储在 `e` 中，并评估符号右侧的项，将结果保存在 `t` 中。然后该方法将返回适当的加法结果，具体取决于它是应该相加还是相减 `e` 和 `t`，这些结果显然是通过互相递归的函数调用计算得出的。

### 9.6.2.2 函数 term()

清单 9.10 编码了解析乘法因子项的方法。它与清单 9.9 中的代码非常相似，其中乘法符号 ‘*’ 和 ‘/’ 扮演了 ‘+’ 和 ‘-’ 符号的角色。while 循环识别分隔因子且不在括号内的乘法符号的索引。如果 `i` = 0，则该项不包含分隔符号。因此，它必须是一个单一因子，函数可以使用整个输入列表调用 `factor` 方法（第 17 行）。否则，算法将乘以或除以位于分隔符号（位于索引 i 处）之前的乘法因子项（t）以及其右侧的单个因子（f）。

### 清单 9.10 解析乘法因子项的函数

```
def term(tokens):
    if tokens == []:
        raise SyntaxError('Syntax error')
    else:
        par_counter = 0
        i = len(tokens) - 1
        while i > 0 and ((tokens[i] != '*' and tokens[i] != '/')
            or (par_counter > 0)):
            if tokens[i] == ')':
                par_counter = par_counter + 1
            if tokens[i] == '(':
                par_counter = par_counter - 1
            i = i - 1
        if i == 0:
            return factor(tokens)
        else:
            t = term(tokens[0:i])
            f = factor(tokens[i + 1:])
            if tokens[i] == '*':
                return t * f
            else:
                return t / f
```

### 9.6.2.3 函数 inverted_term()

清单 9.11 显示了解析反转项的代码。由于它们必须以左括号开头，如果第一个标记不是 '('，该函数也可以引发语法错误异常。否则，该函数使用一个循环来确定紧跟在与第一个左括号匹配的右括号标记之后的运算符的索引（i）。如果 i 等于输入列表的长度，则整个项是括号之间的表达式。因此，该函数可以返回使用整个输入列表调用方法 parenthesized_expression 的结果（第 17 行）。否则，该函数评估第一个括号内的表达式（第 19 行）以及索引 i 之后出现的乘法因子项（第 20 行）。该函数



清单 9.11 解析乘法因子项的函数，其中第一个是带括号的表达式。

```
def inverted_term(tokens):
    if tokens == [] or tokens[0] != '(':
        raise SyntaxError('Syntax error')
    else:
        par_counter = 1
        n = len(tokens)
        i = 1
        while i < n and par_counter > 0:
            if tokens[i] == '(':
                par_counter = par_counter + 1
            if tokens[i] == ')':
                par_counter = par_counter - 1
            i = i + 1
        if i == n:
            return parenthesized_expression(tokens)
        else:
            p = parenthesized_expression(tokens[0:i])
            t = term(tokens[i + 1:])
            if tokens[i] == '*':
                return p * t
            else:
                return p / t
```

最后，根据位置 i 处的标记，对先前的值进行乘法或除法运算。

### 9.6.2.4 函数 factor()

清单 9.12 包含解析因子的代码。如果输入列表只包含一个标记，则它必须是数值，函数可以返回相应的值（第 6 行）。如果标记不是数值，则初始表达式存在语法错误。最后，如果输入列表的长度大于 1，则因子必须是带括号的表达式，该方法可以使用整个输入列表调用相应的函数（第 10 行）。

```
Listing 9.12 Function that parses a mathematical factor.
1 def factor(tokens):
2     if tokens == []:
3         raise SyntaxError('Syntax error')
4     elif len(tokens) == 1:
5         if is_number(tokens[0]):
6             return float(tokens[0])
7         else:
8             raise SyntaxError('Syntax error')
9     else:
10        return parenthesized_expression(tokens)
```

```
Listing 9.13 Function that parses a parenthesized expression.
1 def parenthesized_expression(tokens):
2     if tokens == [] or tokens[0] != '(' or tokens[-1] != ')':
3         raise SyntaxError('Syntax error')
4     else:
5         return expression(tokens[1:-1])
```

### 9.6.2.5 函数 parenthesized_expression()

清单 9.13 解析用括号括起来的表达式。除了检查输入列表非空之外，该方法还确保第一个和最后一个标记分别是左括号和右括号符号。如果该方法不引发语法错误异常，它可以继续计算括号内的表达式（第 5 行），并返回结果。因此，该方法调用 expression 函数，完成了使清单 9.14 中所有函数相互递归的循环。

最后，可以使用清单 9.14 中的代码执行计算器。

```
Listing 9.14 Basic code for executing the calculator program.
1 s = input('> ')
2 print(expression(tokenize_unary(s)))
```

## 9.7 练习

**练习 9.1** — 玛丽和约翰将玩一个涉及棋盘上 n 颗鹅卵石的游戏。每位玩家每次可以移除一颗、三颗或四颗鹅卵石。拿走最后一颗鹅卵石的人获胜。如果还剩一颗、三颗或四颗鹅卵石且轮到某位玩家行动，则两名玩家都会获胜。如果还剩两颗鹅卵石，他们将会输掉，因为他们只能拿走一颗鹅卵石。当鹅卵石超过四颗时，玛丽决定只要有可能就拿走四颗，而约翰的策略是每次只移除一颗鹅卵石。实现一对相互递归函数来模拟该游戏，如果约翰获胜则返回 1，如果玛丽获胜则返回 0。如果 1 ≤ n ≤ 100，哪位玩家总体上采用了更好的策略？考虑任何玩家都可以先开始游戏。

**练习 9.2** — 考虑在 (3.38) 和 (3.39) 中定义的函数 A(n) 和 B(n)。证明 A(n) + B(n) 对应于第 n 个斐波那契数，而无需求解递推关系。换句话说，不要使用 (3.40) 或 (3.41)。

**练习 9.3** — 确定在 (3.38) 和 (3.39) 中定义的 A(n) 和 B(n) 的运行时间的渐近增长阶。换句话说，得到 (3.40) 和 (3.41)。

**练习 9.4** — 证明如 (9.6) 所述的 f(n) 等于 F(2n)，其中 F 是斐波那契函数。通过以下方式证明该恒等式：(a) 数学归纳法，以及 (b) 求解 (9.6) 中的递推关系，得到与 (3.37) 类似的公式。

**练习 9.5** — 用自身表示 (9.7) 和 (9.8) 中的函数（不使用相互递归）。

**练习 9.6** — 设 A(n) 和 B(n) 分别表示清单 9.6 中顺时针和逆时针过程执行的单个磁盘操作的数量。为 A(n) 和 B(n) 提供递推公式，并将每个表示为自身的形式，避免相互递归。最后，求解递推关系并指出其增长阶。

**练习 9.7** — 回顾练习 7.4 中介绍的“侧向”汉诺塔问题。设计相互递归过程，将 n 个盘子的一叠从以下位置移动：

- a) 左杆或右杆移动到中杆，
- b) 中杆移动到左杆或右杆。

描述确定过程在移动 n 个盘子的一叠时所执行的单个盘子移动次数的函数。

![](img/b600ed831cda07dfedb629b85747f559_329_0.png)

图 9.18 Spin-out® 智力挑战的规则。

**练习 9.8** — 以下问题被称为 Spin-out® 智力挑战。我们将使用图 9.18 中的插图来解释该问题。最初，有 n 个棋子（示例中为七个）沿着一根杆子连续排列，位于右侧有狭窄开口的容器内。棋子可以有两种方向：垂直向上，如 (a) 所示；或水平向左，如 (b) 所示。问题的目标是将棋子从初始的“锁定”配置 (a) 旋转到“解锁”模式 (b)，从而可以取出杆子及其棋子。请注意，垂直方向的棋子会碰到容器壁，阻止杆子的取出。每次只能旋转一个棋子，从垂直变为水平，或反之。此外，棋子只能在“旋转点”处翻转，即插图中的阴影圆圈。在 (c) 中，第四个棋子可以旋转以使其水平。此外，请注意，容器壁阻止杆子继续向右移动，因为旋转圆圈右侧的棋子处于垂直位置。而且，虽然我们总是可以翻转第一个棋子，但只有当其右侧的棋子处于垂直位置时（如 (c) 所示），才能旋转另一个棋子。因此，在 (d) 中，我们不能翻转第四个棋子。

实现两个相互递归过程，以指示必须翻转的棋子序列，从布局 (a) 开始，为 n 个棋子达到配置 (b)，从而“解锁”杆子。提示：使用一个“解锁”杆子前 n 个棋子的过程，以及另一个“锁定”它们的过程，其目标相反：从 (b) 达到 (a)。最后，指定一个确定解锁 n 个棋子的杆子所需翻转次数的函数。

# 程序执行

> 如果你只用一种方式理解某事，你就并未真正理解它。
> — 马文·明斯基

先前的章节通过分析各种计算问题和主要递归类型，展示了如何以递归方式思考和设计程序。这些算法遵循声明式编程范式，侧重于程序从高层角度计算 *什么*。相反，本章从低层角度考察递归程序，通过展示指令执行的顺序（即控制流）来说明它们 *如何* 工作。

本章描述了关于递归程序工作原理的思维过程的几种表征，其中一些被称为递归的“心智模型”。它介绍了递归树，这是递归程序执行的调用序列的流行图形表示。它们的好处包括：有助于调试、帮助求值函数、让我们可视化递归程序的计算（时间和空间）复杂度，并能表征迄今所涵盖的递归类型。此外，本章还介绍了它们与程序栈的关系，程序栈是程序用于实现一般子程序（即方法）调用的数据结构。

本章最后简要介绍了备忘录法，这是一种通过存储可能代价高昂的调用结果来减少递归方法时间复杂度的策略。备忘录法与动态规划密切相关，动态规划是一种重要的算法设计技术。





## 清单 10.1 计算两个向量之间夹角余弦的方法。

```
import math

def dot_product(u, v):
    s = 0
    for i in range(0, len(u)):
        s = s + u[i] * v[i]
    return s

def norm_Euclidean(v):
    return math.sqrt(dot_product(v, v))

def cosine(u, v):
    return dot_product(u, v) / norm_Euclidean(u) /
    norm_Euclidean(v)

# Example
a = [2, 1, 1]
b = [1, 0, 1]
print(cosine(a, b))
```

## 10.1 子程序之间的控制流

无论程序执行的方法是否为递归方法，了解它们被调用的顺序都很重要。考虑清单 10.1 中的代码，它根据定义 (3.14)、(3.15) 和 (3.16) 计算两个一般 n 维向量之间夹角的余弦。图 10.1 显示了执行代码时相关的子程序调用（深色箭头）和返回（浅色箭头）序列。函数右上角的方框表示它们的具体参数，最终产生值 \(\sqrt{3}/2\)。圆圈内的数字表示操作执行的顺序。显而易见但关键的观察是：子程序在其调用的所有方法完全处理完之前不能终止。

运行递归代码时，过程类似。图 10.2 显示了清单 1.1 中函数 sum_first_naturals 的递归调用序列，初始输入 n = 4。当到达递归情况时，方法会调用自身（将输入参数减小一个单位），并跳转到函数的第一条指令。理解这一点至关重要：当到达基例（n = 1）时，进程并不会终止。方法会自然地多次调用自身直到到达基例，但程序必须继续运行，直到每个调用都返回。未能承认这一最后的操作序列（也称为“被动流程”）是关于递归的主要误解之一。最后，可以通过逐行运行代码并使用调试器进入方法来检查算法所采取的整个步骤序列。这些工具在大多数集成开发环境中都可用。

![](img/b600ed831cda07dfedb629b85747f559_333_0.png)

图 10.1 清单 10.1 中代码的方法调用和返回序列。

```
print( sum_first_naturals(4) )
```

```
def sum_first_naturals(n):
    if n==1:
        return 1
    else:
        return sum_first_naturals(n-1) + n
n=4
```

```
def sum_first_naturals(n):
    if n==1:
        return 1
    else:
        return sum_first_naturals(n-1) + n
n=3
```

```
def sum_first_naturals(n):
    if n==1:
        return 1
    else:
        return sum_first_naturals(n-1) + n
n=2
```

```
def sum_first_naturals(n):
    if n==1:
        return 1
    else:
        return sum_first_naturals(n-1) + n
n=1
```

### 清单 10.2. 相似的递归方法。它们有什么作用？

```
def mystery_method_1(s):
    if s:
        print(s[0], end='')
        mystery_method_1(s[1:])

def mystery_method_2(s):
    if s:
        mystery_method_2(s[1:])
        print(s[0], end='')

s = 'Word'
mystery_method_1(s)
print()
mystery_method_2(s)
```

清单 10.2 中的代码包含两个过程，其输入参数为字符串，并简单地在输出控制台上打印字符（它们不返回值）。它们非常相似，因为它们之间唯一的区别在于递归情况中两条指令的顺序，该情况在输入字符串不为空时执行。第一个先打印一个字符，然后进行递归调用，而第二个在打印字符之前先调用自身。这些方法的神秘名称是故意选择的，以避免揭示它们的功能。鼓励读者在继续阅读之前自行弄清楚这一点。

![](img/b600ed831cda07dfedb629b85747f559_336_0.png)

图 10.3 过程 mystery_method_1('Word') 的调用和返回序列。

我们将通过检查过程执行的操作序列来分析这些过程，类似于图 10.1 和 10.2 中的示例。图 10.3 说明了 mystery_method_1 的过程，输入字符串 s = 'Word'，其中箭头旁边的方框表示递归过程被调用时以及终止后输出控制台的状态。第一次调用方法时，控制台为空。随后，由于 s 不是空字符串，它打印其第一个字符（'W'），并使用由剩余字符（'ord'）组成的字符串调用该方法。这两个步骤重复，直到方法的参数为空字符串。当到达此基例时，程序将已逐字将初始输入字符串 'Word' 打印到控制台上。之后，方法终止并将控制权返回给上一个调用，后者也终止。这会重复，直到每个调用都完成。因此，该过程只是在控制台上打印一个字符串。最后，请注意该方法是尾递归的，因为递归调用是递归情况中的最后一个操作。因此，算法在完成基例时即已完成其任务。请注意，随着递归调用的终止，控制台不会被修改。

或者，方法 mystery_method_2 将输入字符串打印到控制台上，但顺序是相反的。图 10.4 显示了该方法的调用序列。在这种情况下，该方法是线性递归的，这意味着它在完成一次完整的递归调用后执行一个操作（打印输入字符串的第一个字符）。当算法到达基例时，它不会打印任何内容，因为没有任何打印命令被执行。基例本身也不执行任何操作。但是，当方法终止时，控制权会跳转到递归调用后的第一条指令，即打印语句。这最终将初始输入字符串的字符逐字以相反顺序打印出来。

## 10.2 递归树

可视化递归调用序列的一种更简单方法是绘制递归树。其节点对应于带有特定参数的方法调用。如果某个特定方法调用其他子程序，则其关联节点将出现为与子程序调用相关节点的父节点。因此，叶子与基例相关联，而内部节点与递归情况相关联。此外，子节点按其被调用的顺序从左到右出现。

```
mystery_method_2('Word')
```

```
def mystery_method_2(s):
    if s:
        mystery_method_2(s[1:])
        print(s[0], end="")
```

```
def mystery_method_2(s):
    if s:
        mystery_method_2(s[1:])
        print(s[0], end="")
```

```
def mystery_method_2(s):
    if s:
        mystery_method_2(s[1:])
        print(s[0], end="")
```

```
def mystery_method_2(s):
    if s:
        mystery_method_2(s[1:])
        print(s[0], end="")
```

```
def mystery_method_2(s):
    if s:
        mystery_method_2(s[1:])
        print(s[0], end="")
```

图 10.4 过程 mystery_method_2('Word') 的调用和返回序列。

![](img/b600ed831cda07dfedb629b85747f559_339_0.png)

图 10.5 sum_first_naturals(4) 的递归树。

![](img/b600ed831cda07dfedb629b85747f559_339_1.png)

图 10.6 sum_first_naturals(4) 的激活树。

从技术上讲，对递归树进行前序遍历表示子程序被调用的顺序，而后序遍历指定程序完成处理完整递归调用的顺序（参见第 7.3 节）。

通常，描述调用的参数会显示在相应节点旁边。图 10.5(a) 显示了与调用 sum_first_naturals(4) 相关的递归树，其中每个节点内的数字表示与调用相关的 n 的值。虽然树是无向的，但重要的是要记住，计算 sum_first_naturals(4) 既包括沿树向下（递归调用）走向基例，然后再向上（方法返回）走向根。因此，递归树的另一种表示可以使用箭头来表示调用和返回，如 (b) 所示。最后，图形还显示 sum_first_naturals(4) 将其值返回给调用它的方法（或返回到解释器的控制台）。





![](img/b600ed831cda07dfedb629b85747f559_340_0.png)

图 10.7 gcd1(20, 24) 的激活树。

递归树可以扩展，以便在函数调用完成后显示其值。特别是，**激活树**在节点内部显示这些值，旁边是方法的参数，如图 10.6 所示，针对对 `sum_first_naturals(4)` 的调用。激活树可用于评估和调试方法，因为它们有助于跟踪返回的值。

线性递归和尾递归方法生成的递归树都呈现线性结构，因为它们在递归情况下仅调用自身一次。然而，虽然线性递归函数在每次调用时返回不同的值，但尾递归函数调用始终返回相同的值。考虑清单 5.18 中描述欧几里得算法的函数 `gcd1`。`gcd1(20, 24)` 的激活树如图 10.7 所示（参见 (5.6)），其中很明显，该方法返回在基本情况下获得的值。然而，该过程并不在基本情况下结束。相反，每个调用都必须终止并返回相同的值 (4)。同样，尾递归过程在到达基本情况时完成其任务，如涉及方法 `mystery_method_1` 的示例所示（参见图 10.3）。

此外，考虑清单 1.3 中的 **斐波那契** 函数。用于计算第 6 个斐波那契数的递归树，如图 10.8 所示。

![](img/b600ed831cda07dfedb629b85747f559_341_0.png)

![](img/b600ed831cda07dfedb629b85747f559_341_1.png)

图 10.8 fibonacci(6) 的递归 (a) 和激活 (b) 树。

图 10.8(a)。它更复杂，因为该函数基于多重递归。特别是，它是一棵二叉树，因为递归情况涉及两个递归调用。最后，图 10.8(b) 说明了相应的激活树。该方法的结果是这些树中的叶子数量，因为定义指出该方法在基本情况下返回 1，在递归情况下返回两个调用的总和。因此，该算法只是计算它到达基本情况的次数。

最后，如果该方法是一个不返回值的过程，则可以通过在指示调用序列的箭头旁边描绘有关其操作的其他信息来扩展递归树。例如，图 10.3 和 10.4 类似于递归树（每个节点还包含源代码），但还会在调用前后打印控制台的状态（参见练习 10.2）。

![](img/b600ed831cda07dfedb629b85747f559_342_0.png)

图 10.9 清单 9.1 中互递归函数的激活树。

在处理其他类型的递归时，也可以生成递归树。首先，互递归方法也可以生成具有线性结构的递归树。清单 9.1 中用于确定非负整数奇偶性的方法提供了一个简单示例。图 10.9 显示了 is_even(5) 的激活树，其结果为 false。请注意，这些方法是尾递归的。因此，在基本情况下找到的布尔值会随着函数返回而简单地向上传播。

当然，如果算法还包含多重递归，递归树可能会更复杂。图 10.10 显示了一个示例，其中递归树与 (1.17) 和 (1.18) 中的互递归函数相关联，且根节点对应于 A(6)。

为嵌套递归函数构建递归树要复杂得多，因为有必要评估所有递归调用以指定函数的参数。因此，对于嵌套递归函数，激活树比更简单的递归树更合适。图 10.11(a) 说明了与对 f(6, 0) 的调用相关联的 (1.19) 中函数的激活树。与嵌套递归函数相关的特定规则在 (b) 中显示。左子树对应于对 f(4, 0) 的调用，该调用返回某个值 x。右子树与对 f(5, 0 + x) 的调用相关联，在获得 x 的具体值之前无法展开，这需要评估 f(4, 0)

A(n) = n
B(n) = n

![](img/b600ed831cda07dfedb629b85747f559_343_0.png)

图 10.10 (1.17) 和 (1.18) 中互递归函数的递归树。

（生成整个左子树）。在此例中，f(4, 0) = x = 3，因此右子树的根节点与对 f(5, 3) 的调用相关。

### 10.2.1 运行时间分析

递归树的节点数（即递归调用数）也能提供关于递归算法计算时间复杂度的洞察。如果树是线性的，那么显然树的高度会为方法的运行时间贡献一个线性因子（节点的成本必须乘以树的高度）。当树不是线性时，也可以确定节点数。例如，以下函数定义了 fibonacci 方法执行的递归调用次数：

```
Q(n) = \begin{cases} 1 & \text{if } n = 1, \\ 1 & \text{if } n = 2, \\ 1 + Q(n - 1) + Q(n - 2) & \text{if } n \ge 3. \end{cases}
```

它与斐波那契函数相似。然而，除了计算递归树的叶子数量外，它在递归情况下还加上一个单位，以便同时计算与递归情况相关的内部节点数量。在此例中，可以证明 Q(n) = 2F(n) - 1，其中 F(n) 是第 n 个斐波那契数。由于 (3.37)，调用次数大约在 1.618^n 的数量级上。在这方面，请注意，高度为 n 的满二叉树的节点数在 2^n 的数量级上。

![](img/b600ed831cda07dfedb629b85747f559_344_0.png)

![](img/b600ed831cda07dfedb629b85747f559_344_1.png)

图 10.11 (1.19) 中嵌套递归函数的激活树。

斐波那契递归树包含较少的节点，因为它是一棵修剪过的二叉树。因此，相关指数（1.618 ...）的底数小于 2 是合理的。

此外，递归树可用于通过一种称为“树方法”的方法来分析分治算法的运行时间，该方法与展开法和主定理相关。其思想是形成一棵备选递归树，其节点包含在对递归方法的调用中执行的操作的成本，但忽略与未来调用相关的成本。图 10.12 显示了递归关系式 T(n) = 2T(n/2) + n^2 的这棵树。对相关方法的第一次调用需要 n^2 次操作，加上与未来调用相关的成本 2T(n/2)。因此，第一个节点仅包含项 n^2。树下一层中的节点包含与 T(n/2) 相关的操作数，即 (n/2)^2 = n^2/4。由于有两个节点，该层的总成本为 \(n^2/2\)。同样的推理应用于后续层，其中一层上的项之和会导致图右侧的表达式。它们的和最终将描述算法的成本。如果假设 \(n\) 是 2 的幂，并且基本情况在 \(n=1\) 时达到，那么树的高度将是 \(\log_2 n\)。在此示例中，假设 \(T(1) = 1\)（最后一层将包含 \(n\) 个等于 1 的项），则递归关系式的最终非递归表达式为：

\(T(n) = n^2 \sum_{i=0}^{\log_2 n} \frac{1}{2^i} = n^2 \left(2 - \frac{1}{n}\right) = 2n^2 - n.\)

![](img/b600ed831cda07dfedb629b85747f559_345_0.png)

图 10.12 与递归关系式 \(T(n) = 2T(n/2) + n^2\) 相关的递归树。

## 10.3 程序栈

当算法需要管理栈时，递归尤其有益，栈是一种线性数据结构，模拟一堆对象，其中元素可以添加到栈或从栈中删除，但只能按特定顺序进行。特别是，当添加元素时，它被放置在栈顶，而唯一可以移除的元素是栈顶的元素，如图 10.13(a) 所示。因此，该数据结构也表示为 LIFO（后进先出）。向栈中插入和提取元素的操作（在此情况下栈向下增长）分别称为 push 和 pop。或者，队列是一种类似的数据结构，使用 FIFO（先进先出）策略，模拟等待行，如图 10.13(b) 所示。当元素添加到队列时，它被放置在最后一个位置 in the


队列，而只能从队列中提取第一个元素。这些操作分别表示为 **enqueue** 和 **dequeue**。

从低层次角度来看，子程序调用和返回是通过使用内存中的一个特殊栈来实现的，这个栈被称为 **程序栈**、调用栈、控制栈，或者简称为“栈”。虽然在使用高级编程语言时它是自动管理的，但理解其用法对于理解递归的工作原理非常重要。

### 10.3.1 栈帧

首先，每个子程序调用都会创建一个 **栈帧**，它是一块放置在程序栈顶部的数据块。具体来说，它包含方法的参数和局部变量（或指向它们的指针引用），连同返回地址和其他低层次信息。返回地址指示方法在执行完毕后应将控制权返回的指令。最后，当方法终止时，其栈帧会从程序栈中移除，释放的内存可用于其他方法调用。因此，在任一时刻，程序栈仅包含与“活动”子程序相关的信息，这些子程序是指已被调用但尚未返回的子程序（栈帧也称为活动帧或激活记录）。

![](img/b600ed831cda07dfedb629b85747f559_347_0.png)

图 10.14 运行清单 10.1 中代码时栈帧的演变，其中 cos、|·| 和 ⟨·,·⟩ 分别表示余弦方法、欧氏范数和点积方法。

图 10.14 显示了运行清单 10.1 中代码时程序栈的状态，本质上代表了图 10.1 中方法调用和返回的序列。在对列表 a 和 b 进行初始化（第 16 行和第 17 行）后，对 cosine 的调用生成第一个栈帧（由阴影矩形表示），并将其压入程序栈，该栈帧存储对两个输入列表的引用（步骤 1）。控制权随后跳转到被调用的方法，其中的第一个操作是在第 13 行计算其输入参数的点积（dot_product(u, v)）。因此，程序调用这个新方法，将另一个栈帧压入栈中（步骤 2），为存储对两个输入列表的引用以及局部变量 s 和 i 分配内存。当方法返回时，整个栈帧从栈中删除（步骤 3）。下一步是在第 13 行计算 norm_Euclidean(u)。对该函数的调用将另一个栈帧压入程序栈（步骤 4）。该方法通过调用 dot_product(v, v) 来计算其输入列表（在此例中为 a）的欧氏范数，这会生成一个新的栈帧（步骤 5）。图 10.15 显示了在计算此点积时存储在程序栈中的参数和局部变量，连同示例代码中两个输入列表关联的程序数据。接下来的两个阶段删除栈帧，因为程序从 dot_product 和 norm_Euclidean 函数返回。之后，算法计算第二个输入列表（b）的欧氏范数。

![](img/b600ed831cda07dfedb629b85747f559_348_0.png)

图 10.15 图 10.14 中步骤 5 的程序栈和数据。

因此，步骤 8–11 与阶段 4–7 类似。最后，函数 cosine 通过返回其结果来结束，这使程序栈清空。

程序栈是实现嵌套子程序调用序列（尤其是递归）的合适数据结构。考虑图 10.2 中对函数 sum_first_naturals 的递归调用。虽然图形可能会给人留下存在多个代码副本的印象，但内存中只有一个副本。用于区分每个调用并跟踪调用序列的机制，正是程序栈。具体来说，与额外调用关联的每个新栈帧都保存了特定调用的输入参数 n 的值。因此，在运行代码时，n 的具体值将是位于程序栈顶部的栈帧中存储的值。图 10.16 显示了运行 sum_first_naturals(4) 时程序栈的状态，其中每个栈帧显然都与该方法相关联。栈帧的演变提供了调用和返回的序列，类似于递归树（参见图 10.5）。最后，较深色的矩形表示与在调用 sum_first_naturals(4) 之前可能已被调用的方法相关的一组栈帧。

![](img/b600ed831cda07dfedb629b85747f559_349_0.png)

图 10.16 sum_first_naturals(4) 的栈帧演变。

### 10.3.2 栈追踪

另一个对调试有用的重要概念是 **栈追踪**，它是对程序在执行过程中特定时刻的程序栈的描述。大多数编程语言都提供显示栈追踪的功能。例如，可以通过 Python 的 traceback 模块进行栈追踪。此外，当程序生成运行时错误时，通常会打印栈追踪。考虑将清单 10.1 第 6 行中的加法运算符替换为减法：`s = s - u[i]*v[i]`，这显然是不正确的（其他函数也会出错，因为它们依赖于 `dot_product`）。例如，尝试计算（非零）向量 a 的欧氏范数会导致运行时错误，因为程序会尝试计算负数的平方根。运行代码时，标准 Python 解释器会打印类似以下的消息：

```
Traceback (most recent call last):
  File "traceback_example.py", line 18, in <module>
    print(cosine(a,b))
  File "traceback_example.py", line 13, in cosine
    return dot_product(u,v)/norm_Euclidean(u)/norm_Euclidean(v)
  File "traceback_example.py", line 10, in norm_Euclidean
    return math.sqrt(dot_product(v,v))
ValueError: math domain error
```

它表示在第 10 行的 norm_Euclidean 方法中发生了数学域（运行时）错误，该方法是在第 13 行的 cosine 函数中被调用的。消息还指示了调用方法 cosine 的行（第 18 行）（在某些编程语言中，程序栈可以保存与“main”方法相关的栈帧）。最后，请注意，消息的结构与图 10.14 中步骤 5 的活动帧一致。

### 10.3.3 计算空间复杂度

递归算法的内存存储需求取决于运行时任一时刻放置在程序栈上的栈帧的最大数量，设为 h。这个数量也可以理解为递归树的高度。自然地，对于线性或尾递归方法，h 也是递归树的节点数，因为其结构是线性的。假设对递归方法的每次调用都需要相同数量 M 的内存（这并不总是成立），那么算法所需的总存储空间将是 Mh，因为在某个时刻，程序栈上会有 h 个与该方法相关的栈帧。例如，与函数 sum_first_naturals 相关的每个栈帧只需要常量内存 c（即 $\Theta(1)$ 存储空间），因为它只需要存储输入参数和常量数量的低层次信息。此外，由于递归树的高度为 n，所需的总内存量为 cn，我们可以得出结论：该算法需要 $\Theta(n)$ 存储空间。

对于其他递归树不具有线性结构的算法，重要的是要理解递归算法所需的内存是递归树的高度，而不是它包含的节点数。考虑图 10.8(a) 中 fibonacci 函数的递归树。它包含相对于输入参数 n 的指数级节点数，但其高度仅为 n - 1，正是这个数量决定了方法的存储需求。这


![](img/b600ed831cda07dfedb629b85747f559_351_0.png)

图 10.17 fibonacci(5) 的栈帧演变。

可以通过分析运行 fibonacci(5) 时程序栈的不同状态来观察，如图 10.17 所示。由于方法返回时栈帧会从栈中删除，其在任意时刻包含的最大数量仅为 4（在第 4 步和第 6 步）。最后，由于每次调用只需存储常量数据，该算法的计算空间复杂度随 n 呈线性增长。

由于递归是通过程序栈实现的，它始终至少需要 h 个单位的内存（即 Ω(h)）。在这方面，递归算法通常比迭代版本使用更多内存。例如，计算前 n 个正整数之和或斐波那契数的基本迭代算法仅使用常量内存，而递归版本必然需要约 n 个单位的存储空间。此外，程序栈上的入栈和出栈操作会导致额外的计算开销。因此，在计算时间复杂度相同的算法中，迭代算法通常比递归算法（稍微）更高效（参见第 11.1 节）。

### 10.3.4 最大递归深度和栈溢出错误

执行程序时，其可使用的内存量存在限制，这取决于编程语言、机器架构或多线程等多种因素。特别是，我们可以在程序栈中存储的数据量或栈帧数量存在限制。例如，某些 Python 实现默认允许在栈中存储 1000 个帧（即嵌套递归调用）。具体数量（设为 M）可以通过调用 sys.getrecursionlimit() 获得。因此，递归树的最大高度为 M。尝试执行更多递归调用的程序将崩溃，并生成类似于“RecursionError: maximum recursion depth exceeded”的消息。

这种运行时错误也称为“栈溢出”。在其他语言中，而不是限制最大递归次数，可用于程序栈和“堆”（存储动态分配数据的内存区域）的总内存是有限的。随着堆和程序栈的增大，程序可能会耗尽可用内存，从而导致运行时错误。因此，如果堆很大，即使递归调用次数较少也可能发生栈溢出。在这方面，程序员应尽量限制每个栈帧的大小，避免按值传递参数或存储大量数据的局部变量（例如，程序员应考虑使用动态分配内存，以便使用指针引用，如图 10.15 所示）。

栈溢出错误最常见的原因是无限递归，由递归代码在基本情况处未能正确终止引起，例如清单 2.1 中的方法 factorial_no_base_case。然而，即使对于编写正确的算法，栈帧数量的限制对递归的适用性也有重要影响，尤其是当递归树具有线性结构时。例如，大多数使用列表的线性递归方法，如果其大小超过最大递归深度（M），将无法工作。请注意，当分解将问题规模 n 减少一个单位时，通常会生成 n 个递归调用，直到达到基本情况（假设发生在 n = 1 或 n = 0 时）。在这些情况下，如果 n > M，程序将因栈溢出运行时错误而崩溃。这是

![](img/b600ed831cda07dfedb629b85747f559_353_0.png)

图 10.18 文件系统树示例。

使用线性或尾递归算法的主要问题之一。在这些情况下，如果问题规模较大，应考虑改用迭代方法。

### 10.3.5 递归作为栈数据结构的替代方案

当程序员有责任显式管理栈（或类似）数据结构时，递归是迭代的一个明确替代方案。考虑在文件系统中查找文件的问题。具体来说，给定文件 f 的名称和初始文件夹 F，该问题包括打印 F 或其任何嵌套文件夹中名称与 f 相同的每个文件的路径。例如，考虑图 10.18 中的文件和文件夹。假设文件 file_paths.py 包含解决该问题的方法，当使用 'file01.txt' 和初始文件夹 '.'（即 file_paths.py 所在的目录）调用它时，应生成类似于以下内容的输出：

```
\file01.txt
\folder01\folder03\file01.txt
```

由于文件系统具有树结构，迭代算法需要使用栈或队列来对文件 f 进行深度优先或广度优先搜索。清单 10.3 展示了使用栈的一种可能实现，从而实现深度优先搜索。首先，它导入 os 模块以使用 os.scandir 方法，该方法允许我们获取特定文件夹内容的描述。具体来说，它返回一个 DirEntry 对象的迭代器（这些对象按任意顺序生成）

### 清单 10.3 在文件系统中查找文件的迭代算法。

```
import os

def print_path_file_iterative(file_name, folder):
    stack = []
    for entry in os.scandir(folder):
        if entry.is_file() and file_name == entry.name:
            print(entry.path)
        elif entry.is_dir():
            stack.append(entry)

    while len(stack) > 0:
        entry = stack.pop()
        for entry in os.scandir(entry.path):
            if entry.is_file() and file_name == entry.name:
                print(entry.path)
            elif entry.is_dir():
                stack.append(entry)


print_path_file_iterative('file01.txt', '.')
```

在给定文件夹中。我们可以在循环中使用它来恢复指定路径中的文件和文件夹名称（通过 name 属性），以及其他信息，例如条目是否为文件，通过使用 is_file 方法。最后，我们将使用 path 属性来打印文件系统中所查找文件的位置。

定义的方法首先声明一个空列表，该列表将表示栈数据结构，并包含文件夹条目。随后，它使用循环来分析 folder 参数指示的目录中的所有文件和文件夹。对于 os.scandir 提供的每个条目，算法检查它是否对应于文件，并且仅当其名称与参数 file_name 相同时才打印其路径。否则，该过程通过调用 is_dir 方法确定条目是否为文件夹。如果结果为 true，它将条目压入栈中（通过 append 方法）。之后，算法对栈中包含的文件夹条目执行相同的操作。只要栈不为空，就会重复此过程。

图 10.19 显示了运行清单 10.3 中代码时栈的几种状态，针对图 10.18 中的文件和文件夹。最初栈

![](img/b600ed831cda07dfedb629b85747f559_355_0.png)

为空（步骤 0）。之后，算法的第一个循环将初始文件夹下直接包含的两个目录压入栈中（步骤 1 和 2），并打印路径 .\file01.txt。随后，方法执行第二个循环（第 11–17 行）。首先，它弹出目录 folder02（步骤 3）并分析它。由于它是空的，方法不会打印新路径或向栈中插入新子文件夹。在 while 循环的第二次迭代中，过程弹出 folder01（步骤 4）。在这种情况下，文件夹包含一个文件，但不是 file01.txt。此外，它遇到一个子文件夹，并将其压入栈顶（步骤 5）。在循环的下一次迭代中，方法弹出 folder03（步骤 6），找到名为 file01.txt 的文件，并打印其完整路径。此外，它不会向栈中引入更多条目，因为 folder03 不包含子目录。因此，栈最终为空，方法终止。最后，读者可以在更大的文件系统上测试该算法，以验证该方法确实执行深度优先搜索。在这个简短示例中，算法首先在 folder02 中搜索文件。如果它有任何子文件夹，方法将在搜索 folder01 中的文件之前继续分析它们。

或者，清单 10.4 展示了一个更简单的递归解决方案，它捕捉了思考问题解决方案的自然方式。具体来说，其思路是确定文件是否位于给定文件夹中（不考虑嵌套子文件夹），然后检查它是否出现在其子文件夹中（考虑嵌套子目录）。请注意



### 清单 10.4 在文件系统中查找文件的递归算法

```
import os

def print_path_file_recursive(file_name, folder):
    for entry in os.scandir(folder):
        if entry.is_file() and file_name == entry.name:
            print(entry.path)
        elif entry.is_dir():
            print_path_file_recursive(file_name, entry.path)

print_path_file_recursive('file01.txt', '.')
```

在这些子目录中搜索是原问题的一个较小实例。该方法还使用循环来分析给定文件夹中的每个条目（因此，它使用多重递归）。但是，当它遇到一个文件夹时，它会生成一个递归调用，以便在该文件夹或其任何嵌套子文件夹中搜索文件。

图 10.20 显示了在执行清单 10.4 时程序栈的状态，针对图 10.18 中的文件和文件夹。栈帧中的标签对应于文件夹参数（每次方法调用的文件名相同），其中对方法的第一次调用使用初始目录。一旦算法遇到文件夹 F，它就会生成一个新的方法调用，该调用将打印与 F 及其所有嵌套子文件夹中提供的 file_name 参数关联的每个路径。因此，该算法在文件系统中实现了对文件的深度优先搜索，但没有显式地使用和管理栈。相反，程序栈上的所有操作对程序员都是透明的。

该示例表明，对于某些问题，递归解法可以更简洁、更简单（因为它不使用栈），也更易于理解，因为它可能反映了思考问题解决方案的一种自然方式。此外，在此示例中，迭代算法并不比递归算法更高效。鼓励读者在自己的计算机上评估两种方法的运行时间。最后，由于递归算法具有更好的可读性和简洁性，因此更易于维护和调试。对于某些问题，这些方面可以超过时间和空间效率问题。

最后，任何递归程序都可以转换为迭代程序（反之亦然）。一个一般思路是使用栈数据结构

![](img/b600ed831cda07dfedb629b85747f559_357_0.png)

图 10.20 运行清单 10.4 中的代码时栈帧的演变，针对图 10.18 中的文件和文件夹。

以模拟程序栈中执行的操作。例如，它将包含传递给递归函数的参数。有将递归代码转换为迭代版本的标准方法。但是，此主题超出了本书的范围。

## 10.4 记忆化搜索和动态规划

本节介绍一种名为 **记忆化搜索** 的技术，该技术可用于显著提高某些递归算法的速度。该方法与 **动态规划** 相关，后者是一种重要且高级的算法设计技术。

### 10.4.1 记忆化搜索

使用递归时，某些算法会多次执行相同的递归调用（参见第 7.4 节）。换句话说，它们必须多次求解相同的 **重叠子问题**。记忆化搜索是一种避免重新计算这些子问题解的方法，这使我们能够显著加快算法速度。其思想是将递归调用的结果存储在查找表中。具体来说，在执行递归调用之前，该方法会检查是否已经计算并存储了结果。如果是，则算法可以直接返回存储的结果，丢弃相关的递归调用。否则，如果结果尚未计算，则算法照常通过调用递归方法继续执行。

说明该方法的最简单示例之一涉及与 fibonacci 函数相关的算法，其中 $F(n) = F(n - 1) + F(n - 2)$。请考虑图 10.21 中针对 $F(6)$ 的相关递归树。在 (a) 中，有两个与 fibonacci(4) 相关的相同子树（即，根节点对应于 $n = 4$），它们对应于两个重叠子问题。自然，它们执行相同的计算并返回相同的输出。因此，算法可以在 fibonacci(4) 第一次终止时将结果存储在查找表中，之后使用它以避免再次调用该方法并重复相同的冗余计算。此策略允许我们省略与递归树右子树相关的所有调用，如 (b) 所示。此外，我们可以通过注意到更多重叠子问题来继续修剪递归树。在剩余的树中，又有两个与 $n = 3$ 相关的相同子树（请注意，整个递归树中有三个这样的子树）。因此，我们可以在 fibonacci(3) 第一次计算时存储其结果，并在算法将来需要时使用该值。一般应用此想法会导致一个算法，其递归树如 (d) 所示，仅包含 $n$ 个节点。因此，最终算法将在线性时间内运行，代价是使用更多内存来存储与 $F(n)$ 相关的 $n$ 个中间结果，其中 $n = 1, ..., n$。因此，速度的提升是显著的，因为原始函数在指数时间内运行。

清单 10.5 展示了为 Fibonacci 函数实现该方法的一种方式。除了参数 $n$ 之外，该方法接收一个初始列表 a，该列表用零初始化。其长度为 $n + 1$，因为 Python 中的索引从 0 开始。该方法首先检查基本情况。由于它只需要返回常数 1，因此直接返回它比在表中查找其值更高效。因此，此版本的算法不在查找列表中存储基本情况的值。对于递归情况，如果 $a_n > 0$，则 $F(n)$ 的值之前已存储在 $a_n$ 中（即，$a_n = F(n)$）。如果结果为真，该方法可以直接返回 $a_n$，而无需执行递归调用。否则，如果结果为假，算法将如同在函数 fibonacci 中一样继续执行，但在返回之前将结果存储在 $a_n$ 中。最后，该方法能够在线性时间内计算 Fibonacci 数，但需要一个大小为 $n$ 的额外列表。然而，这不影响计算空间复杂度，因为

![](img/b600ed831cda07dfedb629b85747f559_359_0.png)

(a)

![](img/b600ed831cda07dfedb629b85747f559_359_1.png)

(b)

![](img/b600ed831cda07dfedb629b85747f559_359_2.png)

(c)

![](img/b600ed831cda07dfedb629b85747f559_359_3.png)

(d)

图 10.21 通过 $F(n) = F(n - 1) + F(n - 2)$ 计算 Fibonacci 数时的重叠子问题。

### 清单 10.5 使用记忆化搜索在线性时间内计算 Fibonacci 数的递归算法

```
def fib_memoization(n, a):
    if n == 1 or n == 2:
        return 1
    elif a[n] > 0:
        return a[n]
    else:
        a[n] = fib_memoization(
            n - 1, a) + fib_memoization(n - 2, a)
        return a[n]

n = 100
print(fib_memoization(n, [0] * (n + 1)))
```

函数 `fibonacci` 还需要在程序栈上占用约 $n$ 个单位的存储空间，如第 10.3.3 节所述。

第 7.4 节描述了两种用于求解最长回文子串问题的递归算法，其运行时间相对于输入字符串的长度呈指数增长。我们现在将看到一种基于记忆化搜索的解法，其运行时间为二次时间。具体来说，清单 10.6 包含清单 7.7 的记忆化版本。除了长度为 $n$ 的初始字符串 `s` 之外，该方法还包含三个额外参数。首先，它使用下限（$i$）和上限（$j$）索引来指定函数将在其中搜索最长回文子串的子串。此外，它将使用一个 $n \times n$ 维的字符串矩阵 $\mathbf{L}$，该矩阵将包含该方法找到的最长回文子串（自然，可以实现一个更高效的版本，不使用整个矩阵，而仅在任何给定时间存储该方法找到的最长回文子串）。具体来说，元素 $l_{i,j}$ 将是在子串 $s_{i,j}$ 中找到的最长回文子串，其中 $i \le j$。最初，该方法使用字符串 `s`、矩阵 $\mathbf{L}$（其中每个条目都初始化为空字符串）以及 $0$ 和 $n-1$ 作为下限和上限索引来调用。

该方法首先检查问题是否已经求解。在这种情况下，元素 $l_{i,j}$ 将包含一个非空字符串，该方法可以直接返回它（第 2 行和第 3 行）。下一个条件检查 $i > j$，如果条件为 `True`，则返回空字符串。在第 6–8 行中，算法检查由索引确定的子串


### 列表 10.6. 带备忘录的列表 7.7 版本。

```
def lps_memoization(s, L, i, j):
    if len(L[i][j]) > 0:
        return L[i][j]
    elif i > j:
        return ''
    elif i == j:
        L[i][j] = s[i]
        return s[i]
    else:
        if len(L[i + 1][j - 1]) > 0:
            s_aux_1 = L[i + 1][j - 1]
        else:
            s_aux_1 = lps_memoization(s, L, i + 1, j - 1)
        L[i + 1][j] = s_aux_1
        L[i][j - 1] = s_aux_1
        if len(s_aux_1) == j - i - 1 and s[i] == s[j]:
            L[i][j] = s[i:j + 1]
            return s[i:j + 1]
        else:
            if len(L[i + 1][j]) > 0:
                s_aux_2 = L[i + 1][j]
            else:
                s_aux_2 = lps_memoization(s, L, i + 1, j)
            L[i + 1][j] = s_aux_2
            L[i][j - 1] = s_aux_2
            if len(L[i][j - 1]) > 0:
                s_aux_3 = L[i][j - 1]
            else:
                s_aux_3 = lps_memoization(s, L, i, j - 1)
            L[i][j - 1] = s_aux_3
            if len(s_aux_2) > len(s_aux_3):
                return s_aux_2
            else:
                return s_aux_3

s = 'bcaac'
L = [['' for i in range(len(s))] for j in range(len(s))]
print(lps_memoization(s, L, 0, len(s) - 1))
```

由单个字符组成。在这种情况下，它只需存储并返回该字符。代码的其余部分处理递归情况。在第 10–14 行中，该方法搜索 s[i+1..j-1] 中的最长回文子串，

![](img/b600ed831cda07dfedb629b85747f559_362_0.png)

图 10.22 F(n) = F(n-1) + F(n-2) 的依赖图。

但仅当解尚未计算并存储在 L 中时才调用递归方法。随后，如果子串 s_{i+1,j-1} 是回文（len(s_aux_1)=j-i-1），则该方法检查是否 s_i = s_j（第 16 行）。如果结果为 True，则 s_{i,j} 将是最长回文，该方法继续存储并返回（第 17 和 18 行）。如果 s_{i,j} 不是回文，则该方法执行与列表 7.7 中第 10 和 11 行类似的两个递归调用，并存储其结果，但仅当相应的子问题之前未被求解时（第 20-30 行）。最后，该方法返回与两个子问题相关的输出字符串中最长的一个。该算法具有二次计算复杂度，因为它本质上构建了二维矩阵 L，并且不会多次求解同一个子问题。因此，它比列表 7.7 中的方法高效得多，后者以指数时间运行。

### 10.4.2 依赖图与动态规划

动态规划是一种算法设计范式，用于解决可以递归分解且分解会导致重叠子问题的优化问题。该技术可以通过将递归与备忘录结合来以自顶向下的方式应用。然而，更常见的方法是采用自底向上的策略。其思想是实现一个迭代算法，以自底向上的方式填充查找表（类似于备忘录递归算法中使用的表），从最简单的实例开始，并逐步存储将使我们能够解决原始问题的值。

尽管自底向上的方法是迭代的，但递归解法提供了关于如何填充查找表的洞察。特别是，分析人员可以构建一个依赖图（也称为“子问题图”），以指示在应用

![](img/b600ed831cda07dfedb629b85747f559_363_0.png)

图 10.23 列表 10.6 的依赖图，用于求解最长回文子串问题。

递归算法。具体来说，它是一个有向图，其中每个节点代表一个特定的子问题，其边表示依赖关系。我们将认为，如果子问题 A 需要子问题 B 的解，那么将从 A 到 B 有一条边。图 10.22 显示了基于递推关系 F(n) = F(n − 1) + F(n − 2) 的递归算法的依赖图，针对 F(6)，基准情况为 F(2) 和 F(1)。请注意，从节点 n 到节点 n − 1 和 n − 2 有一条边。然后可以分析依赖图，以实现求解该问题的迭代算法。对于斐波那契数，很明显算法可以通过求解并存储 F(1)、F(2) 等等，直到达到 F(n)，在 n 步内计算出结果。此外，依赖图说明不需要使用长度为 n 的列表来存储中间结果，因为在每个步骤 i 中，只需要的信息是 F(i − 1) 和 F(i − 2)，可以存储在两个变量中。

关于最长回文子串问题，图 10.23 显示了与列表 10.6 相关的依赖图，针对包含五个字符的初始输入字符串。节点仅指示下限和

### 列表 10.7 基于动态规划的代码，用于计算字符串 s 中的最长回文子串。

```
def lps_dynamic_programming(s):
    n = len(s)
    L = [['' for i in range(n)] for j in range(n)]

    for i in range(n):
        L[i][i] = s[i]

    k = 1
    while k < n:
        i = 0
        j = k
        while j < n:
            if (len(L[i + 1][j - 1]) == j - i - 1
                    and s[i] == s[j]):
                L[i][j] = s[i:i + j + 1]
            elif len(L[i][j - 1]) >= len(L[i + 1][j]):
                L[i][j] = L[i][j - 1]
            else:
                L[i][j] = L[i + 1][j]

            i = i + 1
            j = j + 1

        k = k + 1

    return L[0][n - 1]
```

上限索引 $i$ 和 $j$（如果 $i > j$，结果为空字符串，节点标记为 `''`）。请注意，节点 $(i, j)$ 仅依赖于与对 $(i + 1, j)$、$(i, j - 1)$ 和 $(i + 1, j - 1)$ 相关的解，这源于问题的递归分解。每个节点 $(i, j)$ 与不同的子问题相关，初始问题的解在与（较深色）节点 $(0, n - 1)$ 相关的调用终止时获得。

考虑到结果存储在某个矩阵 $\mathbf{L}$ 中，示例说明与节点 $(i, j)$ 相关的 $l_{i,j}$ 可以在计算并存储 $l_{i+1,j}$、$l_{i,j-1}$ 和 $l_{i+1,j-1}$ 后获得。因此，依赖图指示了我们可以求解子问题并存储其解的顺序或方向（朝向右上角）。特别是，可以开发一个算法，首先求解与主对角线上的节点 $(i, i)$（其中 $i = 0, \dots, n - 1$）相关的子问题，

| | 0 | 1 | 2 | 3 | 4 |
|---|---|---|---|---|---|
| 0 | 'b' | 'b' | 'b' | 'aa' | 'caac' |
| 1 | . | 'c' | 'c' | 'aa' | 'caac' |
| 2 | . | . | 'a' | 'aa' | 'aa' |
| 3 | . | . | . | 'a' | 'a' |
| 4 | . | . | . | . | 'c' |

图 10.24 使用 s = 'bcaac' 运行列表 10.7 后的矩阵 L 状态。

大对角线。然后，它将继续处理下一条对角线（节点 (i, i+1)，其中 i = 0, ..., n-2），依此类推，直到到达节点 (0, n-1)。列表 10.7 包含一种可能的迭代实现。请注意，它以自底向上的方式计算子问题的解，从较小的实例开始，直到能够返回完整初始问题的解。特别是，它首先用空字符串初始化矩阵 L（第 3 行），并且还为 i = 0, ..., n-1 将 s_i 存储在 l_{i,i} 中（第 5 和 6 行）。接下来的两个循环逐步按对角线填充矩阵 L，直到到达依赖图中的右上角节点。第 13-15 行检查子串 s_{i..j} 是否为回文，如果是则存储它。否则，接下来的四行在 l_{i,j} 中存储 l_{i+1,j} 或 l_{i,j-1} 中的最长子串。图 10.24 显示了方法返回时矩阵 L 的状态，包含所有子问题的解，针对初始输入字符串 s = 'bcaac'。该算法的运行时间为 \Theta(n^2)，因为它也构建矩阵 L，且每个条目在 \Theta(1) 时间内获得（可以开发不使用字符串矩阵的更高效算法）。

## 10.5 练习

- 练习 10.1 — 通过对不同（非负整数）输入参数求值来猜测每个以下函数 f 计算的内容。此外，通过为其设计递归算法，并使用 f 对应描述中的分解来验证猜测的函数（例如 g）是否正确。因此，g 的递归定义应与 f 相同。





![](img/b600ed831cda07dfedb629b85747f559_366_0.png)

图 10.25 存储生日日历信息的替代二叉搜索树。

```
a)

\( f(n) = \begin{cases} True & \text{if } n = 0, \\ -f(n - 1) & \text{if } n > 0. \end{cases} \)
```

```
b)

\( f(n) = \begin{cases} 3 & \text{if } n = 0, \\ n \cdot f(n - 1) & \text{if } n > 0. \end{cases} \)
```

```
c)

\( f(n) = \begin{cases} 0 & \text{if } n = 0, \\ f(n - 1) + 2n - 1 & \text{if } n > 0. \end{cases} \)
```

```
d)

\( f(m, n) = \begin{cases} 0 & \text{if } n = 0 \text{ or } m = 0, \\ f(m - 1, n - 1) + m + n - 1 & \text{otherwise.} \end{cases} \)
```

### 练习 10.2 — 绘制如图 10.5(b) 所示的递归树，针对清单 10.2 中的神秘方法，当以字符串 ‘word’ 调用时。特别是，在每个绘制的箭头旁边指示输出控制台的状态。

### 练习 10.3 — 考虑一个形式为 (key, item) 的元组列表 **a**。设计使用清单 5.10 中的过程 **insert_binary_tree** 的方法，以将 **a** 中的元组存储在二叉搜索树中，该树

将是四个组件的列表，如第 5.3 节所述。实现不同的方法，为输入列表 a = [('John', '2006/05/08'), ('Luke', '1997/07/31'), ('Lara', '1998/07/23'), ('Sara', '1995/03/14'), ('Paul', '2000/01/13'), ('Anna', '1999/12/03'), ('Emma', '2002/08/23')] 生成图 5.2 和图 10.25 中的二叉搜索树。

### 清单 10.8 声称用于添加和计算非负整数数字的方法。它们正确吗？

```
def add_digits(n):
    if n == 0:
        return 0
    else:
        return add_digits(n // 10) + (n % 10)

def count_digits(n):
    if n == 0:
        return 0
    else:
        return count_digits(n // 10) + 1
```

### 练习 10.4 — 考虑清单 7.3 中的代码。为 towers_of_Hanoi(3, 'O', 'D', 'A') 绘制递归树。在节点内指定所有参数，并指示磁盘移动。

### 练习 10.5 — 为计算 2^7 绘制激活树，如下所述：(a) 清单 4.1，(b) 清单 4.3，(c) 清单 4.4。

### 练习 10.6 — 考虑第 9.6.2 节中定义计算器递归下降解析器的函数。在求值表达式 (5 - 3) * 2 + ((-7)) 时绘制激活树。指示方法的名称（例如 E、T、I、F 和 P），并将标记列表表示为数学表达式。

### 练习 10.7 — 清单 10.8 包含一个用于添加非负整数 n 的数字的函数，以及另一个用于计算其位数的函数。然而，其中一个不正确。解释错误以及导致它的错误设计决策。

### 清单 10.9 计算列表中两个相邻元素相同次数的错误代码。

```
def count_consecutive_pairs(a):
    if len(a)==2:
        return int(a[0]==a[1])
    else:
        return int(a[0]==a[1]) + count_consecutive_pairs(a[1:])
```

### 清单 10.10 计算数字 n 的最小质因数的代码，该因数大于或等于 m。

```
# Preconditions: n>=m, n>=2, m>=2
def smallest_prime_factor(n, m):
    if n % m == 0:
        return m
    else:
        return smallest_prime_factor(n, m + 1)
```

### 练习 10.8 — 清单 10.9 中的函数计算长度为 n ≥ 0 的列表中两个相邻元素相同的次数。然而，该方法包含一个错误。找出它并修复函数。

### 练习 10.9 — 清单 10.10 中的代码计算数字 n 的最小质因数，该因数大于或等于 m。前提条件为：n ≥ m，n ≥ 2，且 m ≥ 2。如果在 m = 2 时返回 n，则 n 是质数。当尝试计算前 200 个质数时，我们会遇到什么问题？

### 练习 10.10 — 清单 10.11 中的代码声称计算对数的下取整：[log_b x]，其中 x ≥ 1 是实数，且 b ≥ 2

### 清单 10.11 计算对数下取整的错误代码。

```
def floor_log(x, b):
    if x == 1:
        return 0
    else:
        return 1 + floor_log(x / b, b)
```

是整数。其思想是计算可以将 x 除以 b 的次数。然而，代码不正确。找出错误并修改代码以修复它们。

### 练习 10.11 — 考虑一个包含 $n$ 个数字的列表 **a**。我们说它包含一个“最大”元素，如果列表中的某个条目大于其余所有元素之和。特别是，$a_i$ 将是最大元素，如果：

$a_i > \sum_{j=1, j \neq i}^n a_j = \sum_{j=1}^n a_j - a_i$

这等价于：

$2a_i > \sum_{j=1}^n a_j,$

其中右侧项是列表元素的和。清单 10.12 显示了一个可能的解决方案，但不正确。找出错误并修复函数。

### 练习 10.12 — 考虑一个非空列表 **a**，包含 $n$ 个数字，这些数字在某个索引 $i$ ($0 \le i \le n-1$) 之前按递增顺序排列，然后直到列表末尾按递减顺序继续。元素 $a_i$，称为“峰值元素”，可以认为是唯一的，因此将是列表中最大的元素。清单 10.13 中的代码试图找到此索引，但包含错误。找出错误并修复函数。

### 清单 10.13 查找“峰值元素”位置的错误代码。

```
def peak_element(a, lower, upper):
    if lower == upper:
        return lower
    else:
        half = (lower + upper) // 2
        if a[half] > a[half + 1]:
            return peak_element(a, 0, half)
        else:
            return peak_element(a, half, upper)
```

![](img/b600ed831cda07dfedb629b85747f559_370_0.png)

### 图 10.26 科赫曲线变体中将线段转换为五个较小线段的过程。

![](img/b600ed831cda07dfedb629b85747f559_370_1.png)

### 图 10.27 n = 4 的“科赫方块”变体。

生成一个类似于科赫雪花的科赫分形（见第 7.5.1 节），基于此变换，并从形成正方形的四条线段开始。该方法应为 n = 4 以及顶点为 (0, 0)、(1, 0)、(1, 1) 和 (0, 1) 的正方形生成图 10.27 中的图像。然而，它没有生成该图像。找出错误并修复代码。

### 清单 10.14 基于图 10.26 中的变换生成科赫分形的代码。

```
import numpy as np
import matplotlib.pyplot as plt

def koch_curve(p, q, n):
    if n == 0:  # The base case is just a line segment
        plt.plot([p[0, 0], q[0, 0]], [p[0, 1], q[0, 1]], 'k-')
    else:
        v = q - p
        koch_curve(p, p + v / 3, n - 1)
        R90 = np.matrix([[0, -1], [1, 0]])
        R90 = np.matrix([[0, -1], [1, 0]])
        x = p + v / 3 + R90 * v / 3
        y = p + 2 * v / 3
        koch_curve(p + v / 3, x, n - 1)
        koch_curve(x, y, n - 1)
        koch_curve(y, p + 2 * v / 3, n - 1)
        koch_curve(p + 2 * v / 3, q, n - 1)

def koch_square(n):
    p = np.array([[0.], [0.]])
    q = np.array([[1.], [0.]])
    r = np.array([[1.], [1.]])
    s = np.array([[0.], [1.]])

    koch_curve(q, p, n)
    koch_curve(p, r, n)
    koch_curve(r, s, n)
    koch_curve(s, p, n)

fig = plt.figure()
fig.patch.set_facecolor('white')
koch_square(4)
plt.axis('equal')
plt.axis('off')
plt.show()
```

### 练习 10.14 — 使用记忆化实现 (3.2) 中函数的高效版本，该函数计算二项式系数。此外，绘制与该函数相关的依赖图（例如，对于 n ≤ 4 的节点）。





### 列表 10.15 计算列表中最长回文子序列长度的代码。

```
def length_longest_palindrome_subseq(a):
    n = len(a)
    if n <= 1:
        return n
    else:
        if a[0] == a[n - 1]:
            return 2 + length_longest_palindrome_subseq(
                a[1:n - 1])
        else:
            l1 = length_longest_palindrome_subseq(a[1:n])
            l2 = length_longest_palindrome_subseq(a[0:n - 1])
            return max(l1, l2)
```

练习 10.15 — 考虑列表 10.15 中的代码，它计算列表 a 中最长回文子序列的长度。回顾，虽然子字符串是原始字符串中一系列连续字符，但子序列不一定包含列表的连续元素。通过使用记忆化来实现该算法的高效版本，类似于列表 10.6。

# 重访尾递归与嵌套递归

> 人应当始终寻找可能的替代方案，并对此有所防范。—— 福尔摩斯 —— 阿瑟·柯南·道尔

尾递归因其与迭代的关系而特殊。首先，将尾递归算法转换为类似的迭代版本相当简单，这些版本不仅效率更高，而且不会导致栈溢出错误。因此，对某些程序员来说，尾递归实际上被视为一种不良实践。此外，遇到使用命令式方法设计的尾递归算法并不罕见，这种方法更接近迭代思维，而非问题分解和归纳。在这些情况下，迭代版本显然更优。本章将探讨尾递归与迭代之间的这种联系。此外，它将简要介绍嵌套递归（参见 (1.19)），以及推导简单尾递归算法的策略，这些算法通常类似于迭代方法，但采用声明式方法。

## 11.1 尾递归与迭代

迭代程序可以转换为递归程序，反之亦然。此外，迭代与尾递归之间的关系尤为明显。本节分析这种联系，并解释为什么通常更倾向于使用迭代而非尾递归。

![](img/b600ed831cda07dfedb629b85747f559_374_0.png)

图 11.1 运行相对于 gcd1(20,24) 调用的基本情况时的程序栈状态。

一般来说，递归算法可以通过使用充当程序栈角色的栈数据结构转换为等效的迭代版本。然而，对于尾递归方法，这种转换要简单得多，因为它不需要显式栈。关键观察是，尾递归算法实际上不需要在程序栈上存储信息，因为它们在从方法调用返回时从不使用它。

再次考虑列表 1.1 中的线性递归函数 sum_first_naturals。它需要将参数值保存在程序栈上（参见图 10.16），这些值稍后与递归调用的结果一起使用和处理，以构建最终输出。例如，sum_first_naturals(4) 从栈中恢复参数 4，并将其与 sum_first_naturals(3) 的结果相加。相比之下，列表 5.18 中的函数 gcd1 在处理基本情况后获得其最终结果，因为它是尾递归的。特别是，图 11.1 说明了在 gcd1(20,24) 调用后执行基本情况时的程序栈。该图类似于图 10.7 中的激活树，或 (5.6)，其中方法的结果 (4) 在基本情况下实现，并由每个递归调用直接返回。这意味着程序栈上存储的所有数据从未被使用，因此是不必要的。确实，在基本情况下获得结果后，程序基本上将其传播到第一个递归调用，并在递归调用返回时逐个删除每个栈帧。

此示例说明，可以设计一个等效的迭代算法来计算最大公约数，但无需使用栈。特别是，它将需要一个单循环，该循环必须实现函数 gcd1 在自调用时参数 n 和 m 的变化方式。换句话说，循环将模拟图 11.1 中参数从一个栈帧更新到下一个栈帧的方式。因此，循环的每次迭代基本上将执行尾递归调用所进行的相同参数更新（请注意，尾递归方法的递归情况仅定义参数如何从一个调用变化到下一个调用）。最后，循环终止条件将等同于基本情况下使用的条件。

### 列表 11.1 欧几里得方法的迭代版本 (gcd1)。

```
def gcd1_iterative(m,n):
    while m>0:
        if m>n:
            aux = n
            n = m
            m = aux
        else:
            n = n-m
    return n
```

列表 11.1 显示了这种替代的迭代变体。gcd1 中的基本情况在 m = 0 时达到。因此，递归情况发生在 m > 0 时。我们可以使用一个在 m > 0 时运行的循环，它将模拟 gcd1 执行的所有递归调用，直到达到基本情况。有两个递归情况。如果 m > n，递归调用只是交换参数。迭代代码在第 4-6 行通过使用辅助变量来完成此任务。如果 m <= n，则第二个递归情况将 n 替换为 n - m，从而产生第 8 行中的简单代码。最后，当 m = 0 时，该方法只是返回 n 中的值，符合 gcd1 的基本情况。

尾递归算法的类似迭代版本提供两个主要好处。一方面，它们效率更高，因为不需要管理（程序）栈，并且可以在计算出结果后立即返回结果。

```
def bisection_iterative(a, b, f, epsilon):
    z = (a + b) / 2
    while f(z) != 0 and b - a > 2 * epsilon:
        if (f(a) > 0 and f(z) < 0) or (f(a) < 0 and f(z) > 0):
            b = z
        else:
            a = z
        z = (a + b) / 2
    return z
```

请注意，迭代算法只会返回一次其值，不同于尾递归函数，后者会多次返回相同的值。另一方面，它们不会导致栈溢出错误，即使对于大输入也是如此。虽然递归调用的数量是有限的，但循环的迭代次数（基本上执行与递归调用相同的计算）不受限制。在许多应用中，与尾递归方法相关的效率损失并不重要。然而，对递归调用数量的限制是递归算法可扩展性的一个重要因素，代表着一个更严重的问题。

尽管如此，当递归算法将问题大小除以二（或另一个常数）时，递归调用数量的限制通常不构成缺点。对于这些算法，递归树的高度相对于问题大小是对数的。因此，要完成一项任务，不太可能需要大量（例如，1000）嵌套递归调用。如果算法的效率也不关键，那么尾递归算法可以是一个完全有效的选择。例如，考虑与二分法相关的列表 5.15 中的尾递归函数 bisection。当应用于计算平方根时，它执行的递归调用数量相对较小。例如，对 bisection(0,4,f,10**(-10)) 的调用只需要 36 次递归调用，即可以小数点右侧最多九位小数的精度近似 \sqrt{2}。此外，由于递归调用数量少，与列表 11.2 中所示的类似迭代算法相比，运行时间的差异可以忽略不计。该



该方法也使用 while 循环来模拟递归调用，其条件是用于检测递归函数中基准情况的否定表达式。`if` 语句区分了与两个递归情况相关的两种场景。在两种情况下，只需要更新一个参数。最后，变量 `z` 在每次迭代中初始化和更新，并存储最终结果。鉴于两种算法在实践中等效，使用哪一种的决定可以基于哪种更易读。在此示例中，两种算法都易于理解，考虑到它们旨在解决的问题。然而，尾递归方法通常更强调问题分解。

最后，为了提高效率，许多现代编译器能够检测尾递归方法并自动将其转换为迭代版本。尽管如此，Python 不支持此功能，该功能通常被称为“尾递归消除”。Python 语言的创建者 Guido van Rossum 的一个论点是，这会使调试更加困难。此外，他建议使用迭代而非尾递归。本书作者的观点是，如果效率和程序栈大小限制是相关问题，那么显然应该使用迭代方法而非尾递归方法。然而，如果这些方面不构成问题，那么程序员应考虑更能反映解决问题所涉及思考过程的实现。换句话说，决定应取决于哪个版本更易读且更易维护。

## 11.2 通过迭代思考实现尾递归

尾递归算法显然可以通过递归思考来推导，如第 5 章所示。然而，也可以通过迭代思考来开发它们。本节通过阶乘函数和进制转换问题来探讨这一想法。

### 11.2.1 阶乘

请考虑清单 11.3 中阶乘函数的迭代版本。该方法通过重复 while 循环内的操作来逐步计算最终值。在此算法中，初始参数 `n` 控制循环的迭代次数，而 `p` 可以被视为累加器变量，用于存储中间乘积，最终将保存最终阶乘。表 11.1 显示了在计算 4! 时，方法在每次循环迭代之前的变量和参数值（即程序状态）（换句话说，表中的每个条目显示程序在评估第 3 行条件时 n 和 p 的值）。

### 清单 11.3 迭代阶乘函数。

```
def factorial_iterative(n):
    p = 1
    while n > 0:
        p = p * n
        n = n - 1
    return p
```

### 清单 11.4 尾递归阶乘函数和包装方法。

```
def factorial_tail(n, p):
    if n == 0:
        return p
    else:
        return factorial_tail(n - 1, p * n)

def factorial_tail_recursive_wrapper(n):
    return factorial_tail(n, 1)
```

可以构建一个等效的尾递归阶乘函数，执行与迭代算法相同的操作。特别是，该方法（假设为 f）将需要参数 n 和 p，并且需要执行函数调用，其中参数取

### 表 11.1 计算 4! 时迭代阶乘函数相关的程序状态。

| n | p |
|---|---|
| 4 | 1 |
| 3 | 4 |
| 2 | 12 |
| 1 | 24 |
| 0 | 24 |

![](img/b600ed831cda07dfedb629b85747f559_379_0.png)

图 11.2 计算阶乘函数的迭代代码和尾递归代码之间的相似之处。

表 11.1 中行的值。换句话说，尾递归方法需要生成以下递归调用：

```
f(4, 1)
= f(3, 4)
= f(2, 12)
= f(1, 24)
= f(0, 24) = 24.
```

这在尾递归调用和迭代算法的一次迭代之间建立了对应关系。具体来说，递归规则显然是 f(n,p) = f(n - 1, p * n)，它本质上执行迭代版本循环内的（变量更新）操作。请注意，n 控制函数调用的次数，而 p 将包含中间结果和最终结果。最后一次调用对应于基准情况（当 n = 0 时），此时方法必须返回其第二个参数。最后，通过调用 f(n, 1) 来实现 n 的阶乘，其中参数 n 和 p 获取在运行循环之前迭代版本中相应变量的值。清单 11.4 显示了一种可能的实现，其中包装函数负责调用递归方法，并将其第二个参数设置为 1。迭代函数和尾递归函数本质上是等效的。图 11.2 指出了两种方法之间的相似之处（递归情况出现在基准情况之前，以便在递归方法中使用条件 n > 0）。

### 清单 11.5 将非负整数 n 转换为其在进制 b 中的表示的迭代方法。

```
def decimal_to_base_iterative(n, b):
    s = 0
    p = 1
    while n > 0:
        s = s + (n % b) * p
        p = p * 10
        n = n // b
    return s
```

### 表 11.2 清单 11.5 中迭代进制转换函数在获取 142 的 5 进制表示（即 1032）时的程序状态。

| n | b | p | s |
|---|---|---|---|
| 142 | 5 | 1 | 0 |
| 28 | 5 | 10 | 2 |
| 5 | 5 | 100 | 32 |
| 1 | 5 | 1000 | 32 |
| 0 | 5 | 10000 | 1032 |

### 11.2.2 十进制转 b 进制

这种迭代思考方式可以应用于为许多问题构建尾递归算法。考虑第 4.2.2 节中讨论的更复杂的进制转换问题。我们可以设想一个迭代算法，它采用表 11.2 中所示的步骤来计算 142 的 5 进制表示（即 1032）。除了参数之外，该方法还需要一个变量 s 来保存中间结果，并最终存储最终值。此外，额外变量 p 包含更新 s 所需的 10 的幂。在每个步骤中，n 通过对进制进行整除（n//b）来修改，p 乘以 10，而 s 是一个累加器变量，通过添加 (n%b) * p 来更新。清单 11.5 实现了此迭代算法，其中最初 p = 1 且 s = 0。最后，当 n 达到 0 时，结果存储在 s 中，方法可以返回它。

### 清单 11.6 尾递归进制转换函数和包装方法。

```
1 def decimal_to_base_tail(n, b, p, s):
2     if n == 0:
3         return s
4     else:
5         return decimal_to_base_tail(n // b, b, 10 * p,
6             s + (n % b) * p)
7
8 def decimal_to_base_tail_wrapper(n, b):
9     return decimal_to_base_tail(n, b, 1, 0)
```

### 清单 11.7 Python 中实现的 Ackermann 函数。

```
1 def ack(m, n):
2     if m == 0:
3         return n + 1
4     elif n == 0:
5         return ack(m - 1, 1)
6     else:
7         return ack(m - 1, ack(m, n - 1))
```

类似的尾递归函数将不得不通过使用函数调用来模拟 while 循环的迭代。迭代版本的变量（和参数）将成为递归算法中的参数，递归函数调用需要捕捉它们在迭代循环内的更新方式（第 5–7 行）。最后，当 n = 0 时达到基准情况，此时方法可以返回 s，因为它将保存最终结果。清单 11.6 包含尾递归函数，连同一个包装方法，用于将 p 初始化为 1 并将 s 初始化为 0。请注意递归调用中的参数如何反映循环内迭代算法的变量更新。

尽管清单 11.4 和 11.6 中的尾递归函数显然是递归的，但这种构建方式符合命令式编程范式，该范式关注决定程序状态的变量和参数。请注意，该方法不依赖于问题分解或归纳来开发这些方法。相反，递归算法只是模仿迭代版本。因此，生成的算法可能会让其他程序员感到困惑，他们可能试图从问题分解的角度来理解代码。此外，由于 disad-



第 11.1 节中提到的优势，这种设计策略显然应该避免（对于清单 11.4 和 11.6，栈溢出错误将很少发生，因为阶乘的输入通常很小，且基数转换算法的递归树高度相对于 n 是对数的）。总之，如果我们通过迭代思维来解决问题，那么开发迭代算法更为合适。

## 11.3 嵌套递归

嵌套递归是一种罕见的递归类型，当递归调用的参数涉及另一个递归调用时就会出现。类似于尾递归过程，在许多嵌套递归函数中（特别是，本书中介绍的所有函数），递归调用是算法执行的最后一个操作。然而，嵌套递归方法在某些递归情况下必然必须多次调用自身。因此，它们不能是尾递归的。本节描述了两种基于嵌套递归的著名方法，并提出了一个可以通过它解决的问题。第 11.4 节将提供更多示例。

### 11.3.1 阿克曼函数

嵌套递归最流行的示例之一是阿克曼函数，定义如下：

```
A(m, n) = \begin{cases} n + 1 & \text{if } m = 0, \\ A(m - 1, 1) & \text{if } m > 0 \text{ and } n = 0, \\ A(m - 1, A(m, n - 1)) & \text{if } m > 0 \text{ and } n > 0, \end{cases} (11.1)
```

其中，最后一个递归情况中的第二个参数是一个递归调用。该函数增长极快，即使对于小输入也是如此，并用于与编译器优化递归能力相关的基准测试。最后，清单 11.7 显示了与该函数相关的代码，其实现非常直接。

### 11.3.2 McCarthy 91 函数

另一种著名的嵌套递归方法是“神秘的”McCarthy 91 函数，定义如下：

```
f(n) = \begin{cases} n - 10 & \text{if } n > 100, \\ f(f(n + 11)) & \text{if } n \le 100, \end{cases}
```

![](img/b600ed831cda07dfedb629b85747f559_383_0.png)

图 11.3 McCarthy 91 函数。

其中 $n$ 是正整数。它之所以神秘，是因为当 $n \le 100$ 时，不容易直观地描绘其行为。图 11.3 绘制了前 110 个正整数的函数图像。特别是，该函数可以重写为：

```
$$f(n) = \begin{cases} n - 10 & \text{if } n > 100, \\ 91 & \text{if } n \le 100. \end{cases}$$
```

### 11.3.3 数字根

非负整数 $n$ 的数字根（此处记为 $d(n)$）是反复将 $n$ 的各位数字相加，直到剩余值为一位数的结果。例如，$d(79868) = d(7 + 9 + 8 + 6 + 8) = d(38) = d(3 + 8) = d(11) = d(1 + 1) = d(2) = 2$。问题的规模与 $n$ 的位数相关，且该问题的基准情况显然发生在 $n$ 只包含一位数时。

对于递归情况，我们将介绍两种替代方案。首先，问题的陈述暗示可以通过用 $n$ 的各位数字之和替换 $n$ 来简化它。这导致了数字根的以下定义：

```
$$d(n) = \begin{cases} n & \text{if } n < 10, \\ d(s(n)) & \text{if } n \ge 10, \end{cases}$$
```

其中 $s(n)$ 表示非负整数的各位数字之和，其代码在清单 2.2 中描述。请注意，此函数是尾递归的。

另一种想法是通过丢弃 $n$ 的一个数字来减小问题规模。请考虑以下具体的递归图：

### 清单 11.8 查找非负整数数字根的嵌套递归方法。

```
1 def digital_root(n):
2     if n < 10:
3         return n
4     else:
5         return digital_root(digital_root(n // 10) + n % 10)
```

![](img/b600ed831cda07dfedb629b85747f559_384_0.png)

递归情况要求将 n 的最后一位数字加到子问题的结果上，并再次应用整个方法。因此，该函数可以完全用其自身定义为：

\(d(n) = \begin{cases} n & \text{if } n < 10, \\ d(d(n/10) + n\%10) & \text{if } n \ge 10, \end{cases}\)

这代表了嵌套递归的一个示例。该函数可以像清单 11.8 中那样轻松地编码。最后，d 具有许多涉及嵌套递归的属性。例如，d(n + m) = d(d(n) + d(m))，或 d(n · m) = d(d(n) · d(m))。

## 11.4 通过函数泛化实现尾递归和嵌套递归

我们已经看到，尾递归函数可以通过迭代思维推导出来，或者依赖于已实现的迭代版本。在本节中，我们将看到，对于涉及公式的一些简单计算问题，可以使用纯声明式方法设计相同的尾递归函数。该策略与软件开发的形式化方法相关，这些方法超出了本书的范围。

这一想法源于注意到某些尾递归函数是它们设计求解的函数的泛化。例如，清单 11.4 中的方法 factorial_tail(n,p) 是阶乘函数的泛化。显然，当 p = 1 时，该方法计算 n 的阶乘，但对于 p 的其他值，它将计算其他内容。在这种情况下，不难看出该函数计算的是 p · n!。本节描述的算法设计策略包括使用递归概念和基本代数运算来开发这些通用的尾递归函数。最后，这种方法也可能导致低效但正确的嵌套递归算法。

### 11.4.1 阶乘

阶乘函数的自然递归定义 n! = f(n) = n · f(n − 1) 导致一种线性递归方法。如果我们希望构建一个尾递归函数，则必须使用额外参数，这些参数将包含在基准情况下恢复最终阶乘所需的信息。例如，我们可以提出构建一个新函数 g(n, p)，它包含新参数 p。函数 g(n, p) 将有其自身的表达式，该表达式必须允许我们计算 n 的阶乘，并且还将包含参数 p。阶乘函数的一些泛化示例如下：

- g(n, p) = p · n!, (11.2)
- g(n, p) = p + n!, (11.3)
- g(n, p) = (n!)^p. (11.4)

当然，通过在 (11.2) 和 (11.4) 中设置 p = 1，以及在 (11.3) 中设置 p = 0，可以恢复 f(n)。

#### 11.4.1.1 合适的泛化

第一步是选择要使用的特定泛化。在阶乘函数的多种可能性中，我们将首先分析 g(n, p) = p · n!，因为它会导致一个简单的尾递归算法。这一选择证明是至关重要的，因为其他表达式通常会产生低效且复杂的嵌套递归函数。

我们可以像前几章一样，为 g(n, p) 构建递归算法。问题的规模是 n。因此，当 n = 0 时获得基准情况，此时函数简单地返回 p（即，g(0, p) = p）。对于递归情况，我们可以尝试将 n 减小一个单位，这将导致以下递归图：

![](img/b600ed831cda07dfedb629b85747f559_386_0.png)

然而，这种分解导致的是线性递归算法而不是尾递归算法，因为子问题的结果需要乘以 n。在这种情况下，之前的图表没有用，因为它没有考虑到目标是开发尾递归方法，其中子问题的结果需要与原始问题的输出相同。首先，需要修改分解，因为 g(n, p) ≠ g(n - 1, p)。如果我们希望将问题规模减小一个单位，则必须为第二个参数使用另一个表达式。例如，g(n, p) = g(n - 1, q)，其中 q 只是一个虚拟变量，表示涉及输入参数 n 和 p 的表达式。目标是确定 q，我们可以通过构建一个替代但相似的图表来找到它：

| 递归规则 | 表达式 |
| :--- | :--- |
| g(n, p) | = p · n! |
| | => q = p · n |
| g(n - 1, q) | = q · (n - 1)! |

首先要注意，图表中的所有项都相等：g(n, p) = p · n! 是通用函数的定义，而 g(n, p) = g(n - 1, q) 将是尾递归规则。将定义应用于 g(n - 1, q) 自然会得出 g(n - 1, q) = q · (n - 1)!。最后，右列中的公式也必须相等，并可用于求解 q。在此情况下，我们有：

```
p · n! = q · (n - 1)!
```

这意味着 q = p · n。最后，函数定义如下：

```
g(n, p) = { p if n = 0,
            g(n - 1, p · n) if n > 0,
          }
```

这对应于清单 11.4 中的方法 `factorial_tail(n, p)`（f(n) = g(n, 1) 将是包装函数）。在此情况下，参数 pa-



parameter p arises from employing a more general function, and not by thinking of an accumulator variable as in the iterative algorithm.

#### 11.4.1.2 不合适的泛化

Generally, if the definition of a function involves a product, then the generalization should also include a product times the new parameter. Similarly, if the function involves a sum, then the generalization should add the extra parameter. This facilitates solving for the extra parameter (q, in the previous example) in the subproblem.

通常，如果函数定义涉及乘积，那么泛化也应包含乘以新参数的乘积。同样，如果函数涉及求和，那么泛化应添加额外参数。这有助于在子问题中求解额外参数（q，如前例所示）。

However, not all generalizations will lead to tail-recursive algorithms. For example, consider g(n, p) = p + n!, which uses an addition instead of a product. Firstly, the base case would be g(0, p) = p + 0! = p + 1. For the recursive case we can form the following diagram:

然而，并非所有泛化都会导致尾递归算法。例如，考虑 g(n, p) = p + n!，它使用加法而非乘法。首先，基准情况为 g(0, p) = p + 0! = p + 1。对于递归情况，我们可以形成以下图表：

| 递归规则 | 表达式 |
|---|---|
| g(n, p) | = p + n! |
| | = | => q = ? |
| g(n - 1, q) | = q + (n - 1)! |

In this case solving for q is trickier. Starting with q + (n - 1)! = p + n! we have:

在这种情况下，求解 q 更棘手。从 q + (n - 1)! = p + n! 开始，我们有：

```
q = p + n! - (n - 1)!
= p + (n - 1) · (n - 1)!
= p + (n - 1) · g(n - 1, 0),
```

where the last equality follows from the definition of the generalization. The function can therefore be defined as:

其中最后一个等式源于泛化的定义。因此，函数可以定义为：

```
g(n, p) = { p + 1 if n = 0,
      g(n - 1, p + (n - 1) · g(n - 1, 0)) if n > 0 } (11.5)
```

which is an example of nested recursion. Although the algorithm is correct, it is not only more complex, but much more inefficient. Its recursion tree is a full binary tree, which implies that it runs in Θ(2^n) time.

这是嵌套递归的一个示例。尽管算法正确，它不仅更复杂，而且效率低得多。其递归树是一棵满二叉树，这意味着其运行时间为 Θ(2^n)。

Moreover, g(n, p) = (n!)^p is even more problematic. Considering ((n - 1)!)^p = (n!)^p, it is possible to solve for q by first taking logarithms (the base is not relevant) on both sides. This yields log(((n - 1)!)^p) = log((n!)^p), and consequently: q log((n - 1)!) = p log(n!). Thus, we have:

此外，g(n, p) = (n!)^p 更成问题。考虑到 ((n - 1)!)^p = (n!)^p，可以通过对两边先取对数（底数无关紧要）来求解 q。这得到 log(((n - 1)!)^p) = log((n!)^p)，进而得到：q log((n - 1)!) = p log(n!)。因此，我们有：

```
q = p \left\lfloor \frac{\log(n!)}{\log((n-1)!)} \right\rfloor
= p \left\lfloor \frac{\log(n) + \log((n-1)!)} {\log((n-1)!)} \right\rfloor
= p \left\lfloor \frac{\log(n)}{\log((n-1)!)} + 1 \right\rfloor
= p \left\lfloor \frac{\log(n)}{\log(g(n-1, 1))} + 1 \right\rfloor.
```

This expression is only valid for n > 2 (observe that it is not possible to obtain q for (1!)^q = (2!)^p). Thus, we need several base cases in order to generate a correct function. In particular, it can be defined as follows:

该表达式仅对 n > 2 有效（注意，对于 (1!)^q = (2!)^p 无法得到 q）。因此，我们需要几个基准情况才能生成正确的函数。特别是，它可以定义如下：

```
g(n, p) = \begin{cases}
1 & \text{if } n \le 1, \\
2^p & \text{if } n = 2, \\
g\left(n - 1, p \left\lfloor \frac{\log(n)}{\log(g(n-1, 1))} + 1 \right\rfloor\right) & \text{if } n > 2,
\end{cases}
```

which is also based on nested recursion. Similarly to (11.5), it runs in exponential time with respect to n. In addition, it operates on real numbers instead of integers due to the logarithmic computations. Thus, its output should be rounded to the nearest integer.

这也基于嵌套递归。类似于 (11.5)，它相对于 n 以指数时间运行。此外，由于对数计算，它操作的是实数而非整数。因此，其输出应四舍五入到最接近的整数。

### 11.4.2 十进制转 b 进制

We have already seen two ways of constructing algorithms for the base conversion problem. Listings 4.10 and 11.6 contain linear and tail-recursive solutions, respectively. We will now develop the same tail-recursive algorithm by using the generalization approach. The solution is more difficult since it will require two additional parameters. In addition, the expression for the base conversion function is more complex. For instance, it can be written as follows:

我们已经看到构建基数转换问题算法的两种方法。清单 4.10 和 11.6 分别包含线性和尾递归解法。我们现在将使用泛化方法开发相同的尾递归算法。该解法更困难，因为它需要两个额外参数。此外，基数转换函数的表达式更复杂。例如，它可以写成如下形式：

```
f(n, b) = \sum_{i=0}^{m-1} (d_i \cdot 10^i),
```

where n is a decimal number that we wish to represent in base b. Furthermore, m is the number of base-b digits in the new description of n, while d_i, for i = 0, ..., m - 1, represent those digits. Fortunately, it is not necessary to provide a more concrete specification for these digits.

其中 n 是我们希望表示为 b 进制的十进制数。此外，m 是 n 的新描述中 b 进制数字的个数，而 d_i（i = 0, ..., m - 1）表示这些数字。幸运的是，无需为这些数字提供更具体的规范。

Since the formula contains a sum, we can begin by adding a new parameter s. This generates the following more general function:

由于公式包含求和，我们可以先添加一个新参数 s。这生成了以下更通用的函数：

$g(n, b, s) = s + \sum_{i=0}^{m-1} (d_i \cdot 10^i)$.

The decomposition should consider performing the integer division of n by b, which decreases the size of the problem by a unit. This leads to the following diagram:

分解应考虑对 n 执行除以 b 的整除运算，这会使问题规模减小一。这导致以下图表：

| 递归规则 | 表达式 |
|---|---|
| $g(n, b, s)$ | $= s + \sum_{i=0}^{m-1} (d_i \cdot 10^i)$ |
| $\parallel$ | $\parallel$ |
| $g(n//b, b, q)$ | $= q + \sum_{i=1}^{m-1} (d_i \cdot 10^{i-1}) \Rightarrow q = ?$ |

We therefore have:

因此，我们有：

$s + \sum_{i=0}^{m-1} (d_i \cdot 10^i) = q + \sum_{i=1}^{m-1} (d_i \cdot 10^{i-1})$.

If we try to solve for q we will immediately see that the solution is complex. In particular:

如果我们尝试求解 q，会立即发现解法复杂。特别是：

$q = s + d_0 + \sum_{i=1}^{m-1} d_i (10^i - 10^{i-1})$. (11.6)

However, we can notice that the formula would be considerably simpler if the sum related to the subproblem were multiplied by 10, since the sum in (11.6) would vanish. Therefore, we can include an additional parameter in order to create an even more general function, which will multiply the sum:

然而，我们可以注意到，如果与子问题相关的求和被乘以 10，公式将简单得多，因为 (11.6) 中的求和将消失。因此，我们可以包含一个额外参数来创建更通用的函数，该函数将乘以求和：

$h(n, b, p, s) = s + p \cdot \sum_{i=0}^{m-1} (d_i \cdot 10^i)$. (11.7)

With this new function we can form the following diagram:

有了这个新函数，我们可以形成以下图表：

| 递归规则 | 表达式 |
|---|---|
| $h(n, b, p, s)$ | $= s + p \cdot \sum_{i=0}^{m-1} (d_i \cdot 10^i) \Rightarrow q = ?, r = ?$ |
| $\parallel$ | $\parallel$ |
| $h(n//b, b, r, q)$ | $= q + r \cdot \sum_{i=1}^{m-1} (d_i \cdot 10^{i-1})$ |

In this case we have:

在这种情况下，我们有：

\( s + p \cdot \sum_{i=0}^{m-1} (d_i \cdot 10^i) = q + r \cdot \sum_{i=1}^{m-1} (d_i \cdot 10^{i-1}), \)

which involves the dummy variables \( r \) and \( q \). If we set \( r = 10p \), then the expression reduces to:

这涉及哑变量 \( r \) 和 \( q \)。如果设置 \( r = 10p \)，则表达式简化为：

\( s + p \cdot \sum_{i=0}^{m-1} (d_i \cdot 10^i) = q + p \cdot \sum_{i=1}^{m-1} (d_i \cdot 10^i), \)

where we can now solve for \( q \) easily. In particular, \( q = s + p \cdot d_0 = s + p \cdot (n\%) \).

此时我们可以轻松求解 \( q \)。特别是，\( q = s + p \cdot d_0 = s + p \cdot (n\%) \).

Finally, assuming that the base case occurs when \( n < b \), where \( f(n, b) = n \), the base case for \( h(n, b, p, s) \) should be \( s + pn \) (this follows from (11.7), where \( m = 1 \) and \( d_0 = n \)). Thus the function can be defined as follows:

最后，假设基准情况发生在 \( n < b \) 时，此时 \( f(n, b) = n \)，则 \( h(n, b, p, s) \) 的基准情况应为 \( s + pn \)（这源自 (11.7)，其中 \( m = 1 \) 且 \( d_0 = n \)）。因此，函数可以定义如下：

\( h(n, b, p, s) = \begin{cases} s + pn & \text{if } n < b, \\ h(\lfloor n/b \rfloor, b, 10p, s + p \cdot (n\%)) & \text{if } n \ge b, \end{cases} \)

where \( f(n, b) = h(n, b, 1, 0) \). Finally, another option is to consider that the base case is reached when \( n = 0 \). This would lead to the function implemented in Listing 11.6.

其中 \( f(n, b) = h(n, b, 1, 0) \)。最后，另一种选择是考虑当 \( n = 0 \) 时达到基准情况。这将导致清单 11.6 中实现的函数。

## 11.5 练习

- **练习 11.1** — 通过迭代思维实现一个尾递归算法，计算前 \( n \) 个正整数的和，其中 \( n \ge 0 \)。特别是，考虑迭代算法如何使用存储中间和（以及最终结果）的累加器变量来解决问题。最后，使用基于函数泛化的方法推导出一个尾递归算法。

- **练习 11.2** — 实现清单 5.16 中函数的尾递归版本，并编写类似的迭代函数。

- **练习 11.3** — 考虑将列表 **a** 中 \( n \) 个数字的元素相加的问题。应用泛化方法设计一个尾递归函数。最后，将其转换为迭代算法。

- **练习 11.4** — 应用泛化方法设计一个计算 \( b^n \) 的尾递归函数，其中 \( b \) 是实数，\( n \) 是非负整数。最后，将其转换为迭代算法。

- **练习 11.5** — 应用泛化方法设计一个计算第 \( n \) 个斐波那契数（\( n > 0 \)）的尾递归函数。特别是，使用一般函数 \( f(n, a, b) = G(n) \)，它表示一个遵循递归规则 \( G(n) = G(n - 1) + G(n - 2) \) 的序列，其中 \( G(1) = a \)，\( G(2) = b \)。最后，将代码转换为迭代版本。

- **练习 11.6** — 应用泛化方法设计一个计算第 \( n \) 个斐波那契数 \( F(n) \)（\( n > 0 \)）的函数，使用以下一般函数：\( f(n, s) = s + F(n) \)。此外，使用一种将问题规模减小一的分解方法。

- **练习 11.7** — 考虑 (11.1) 中的阿克曼函数。绘制对 \( A(2, 1) \) 调用的激活树。





![](img/b600ed831cda07dfedb629b85747f559_392_0.png)

## Taylor & Francis

Taylor & Francis Group

http://taylorandfrancis.com

# 多重递归 III：回溯法

> 谁若要寻找珍珠，必须潜入水底。
> — 约翰·德莱登

回溯法是最重要的算法设计范式之一。它可以被视为一种“智能”的蛮力策略，用于对约束满足和离散优化问题的解进行穷举搜索。该方法可用于求解众多谜题和问题，包括八皇后问题、在迷宫中寻找路径、数独谜题、0-1背包优化问题以及更多问题。

回溯方法通常结合递归和迭代，包含多个参数，并且通常不是通过严格考虑问题分解和归纳来设计的。因此，对于初次学习该材料的学生来说，它们看起来很复杂。幸运的是，回溯算法通常共享相似的结构，可以利用这一结构来简化其设计。这种结构体现在所谓的“回溯模板”中，这些模板会根据编码风格和编程语言而有所不同。在本书中，这些方法将共享一种特定的结构，即接收相对较多的参数，并且很少依赖其他方法。然而，读者应当意识到还有其他可能性。无论如何，学生可以通过研究示例，并将非常相似的算法应用于不同的问题，相对容易地掌握回溯法。

![](img/b600ed831cda07dfedb629b85747f559_394_0.png)

图 12.1 四皇后问题的一个解。

## 12.1 简介

本节介绍与回溯法相关的基本概念，并通过考察简单的四皇后问题，概述其工作原理。其目标是在 4 x 4 棋盘上放置四个国际象棋皇后，使它们互不威胁。由于皇后可以水平、垂直和对角线移动，棋盘上不能有两个（或更多）皇后出现在同一行、同一列或同一对角线上。图 12.1 说明了该谜题两个可能解中的一个。自然地，该问题可以推广到在 n x n 棋盘上放置 n 个皇后（参见第 12.3 节）。

### 12.1.1 部分解与完整解

回溯法是在有限可能性集合中寻找计算问题解的一般策略。这些解是离散项目的集合。因此，从技术上讲，我们说回溯法是在“离散状态空间”中搜索解的策略。它也是一种蛮力方法，因为搜索是穷举的。换句话说，如果存在解，回溯算法保证能找到它。

这些方法通过构建和更新部分解来搜索解，部分解最终可能成为问题的有效完整解。部分解通过在连续的递归调用中逐步、一步步地纳入候选元素来构建。因此，候选元素出现在解中存在一种隐式顺序。在这方面，部分解可以理解为完整解的“前缀”。当解是一个列表时，部分解只是包含前几个元素的子列表，如图 12.2(a) 中较浅阴影区域所示。相反，如果它是一个二维矩阵，我们需要考虑其元素的某种线性排列。两种最自然的选择是按行主序或列主序对矩阵的条目进行排序，如图 12.2(b) 和 (c) 所示。在这些情况下，部分解是根据其中一种线性排列的矩阵前几个元素的集合。

有效使用回溯法的关键在于能够高效地分析部分解是否满足问题的约束。如果满足，那么它可能被扩展为一个有效的完整解。然而，如果无法通过包含新项目来创建有效的部分解，算法就会“回溯”到另一个先前的有效部分解，并继续探索尚未考虑的其他可能性。因此，回溯算法对解进行穷举搜索，但可以通过避免增加那些不导致有效完整解的部分解，来高效地解决某些问题。

通过回溯法解决问题时的第一项任务是为解选择特定的形式或数据结构。通常，它们被实现为列表或矩阵。对于 n 皇后问题，首先想到的主意是使用一个布尔 n x n 矩阵来编码解，其中 n 个 True 值标记皇后所在的棋盘方格。部分解将具有相同的结构，但将包含少于 n 个皇后（一旦放置第 n 个皇后，解要么有效，要么就是问题的完整解）。然而，虽然可以使用矩阵，但这种数据结构的选择并不能导致高效的算法。由于回溯方法执行穷举搜索，算法将按行主序或列主序遍历整个矩阵，决定是否在棋盘的每个方格上放置一个皇后。这将很耗时，因为，例如，如果在某个特定列上放置了一个皇后，那么算法不需要尝试在同一列上放置其他皇后。相反，该方法可以简单地移动到下一列。

更合适的选择是使用一个长度为 n 的简单列表。在这种情况下，列表的索引可以表示棋盘的列，特定值可以表示放置皇后的行。换句话说，如果 x 是表示解的列表，并且在第 i 列和第 j 行有一个皇后，那么我们有 xi = j。例如，如果列从左到右编号，行从上到下编号，均从 0 开始，那么图 12.1 中的解对应于列表 [1, 3, 0, 2]。通过使用列表，在某个特定列（i）的某一行放置一个（有效）皇后后，算法可以继续尝试在下一列（i + 1）上放置皇后。此外，它可以跟踪有皇后的行，并避免在其中放置更多皇后。

![](img/b600ed831cda07dfedb629b85747f559_395_0.png)
![](img/b600ed831cda07dfedb629b85747f559_395_1.png)
![](img/b600ed831cda07dfedb629b85747f559_395_2.png)

图 12.2 编码为列表或矩阵的完整解中的部分解。

![](img/b600ed831cda07dfedb629b85747f559_396_0.png)

图 12.3 寻找四皇后问题一个解的回溯算法的递归树。

### 12.1.2 递归结构

我们可以通过分析回溯算法的递归树来考察其工作原理。图 12.3 说明了寻找四皇后问题一个解的回溯方法的递归树。根节点表示对方法的第一次调用，其中部分解（绘制为 4 x 4 棋盘，但编码为列表）为空。随后，递归调用的顺序符合树的先序遍历。第一个递归调用与根节点的左子节点相关联，在第一列的第一行放置一个皇后（描绘为阴影方格）。相应边上的标签“0”表示放置皇后的行。由于这不违反问题的约束，它可以继续在第二列放置皇后。特别是，它首先避免在第一行放置皇后，因为该行上已经有一个皇后。随后，算法分析是否可以在第二行放置皇后。显然不行，因为两个皇后将位于同一对角线上。相关的部分解将无效，算法不会继续扩展它。换句话说，它不会对该（无效）部分解进行任何进一步的递归调用。这在图中通过虚线边表示。

随后，该方法通过在第三行放置皇后来继续，这导致一个有效的部分解。因此，算法可以继续尝试在第三列放置皇后。第一个空闲行是第二行，但这会导致一个无效的部分解。同样，在第四行放置皇后违反了问题的约束。由于没有更多选项，算法“回溯”到第一列第一行只有一个皇后的节点。之后，该方法探索在第二列第四行放置皇后时可能获得的所有可能部分解。由于这个选项也没有有效解，算法最终将回溯到初始节点。请注意，在此阶段，该方法将对第一列第一行出现皇后的解进行了穷举搜索。随后，算法继续探索从第一列第二行开始放置皇后的可能性。同样的过程重复进行，直到该方法最终能够放置四个互不威胁的皇后。在这种情况下，如果目标是只找到一个解，它可以停止搜索，或者可以继续搜索所有解。

递归树还说明了算法的几个特征。首先，节点对应于递归方法调用，其中部分解（将是一个输入参数）是有效的。通过虚线边连接的小深色节点只是显示如果相应的部分解有效，树本应如何扩展。另外，请注意，在每个递归调用中，一个项目被添加到部分解中。换句话说，包含 k 个项目的部分解将


与深度为 \(k\) 的节点相关联。因此，当到达深度为 \(n\) 的叶节点时，会找到完整解。此外，从根节点到某个节点的路径指定了部分解，或者如果该节点是叶节点，则指定完整解。例如，算法找到的解是列表 [1, 3, 0, 2]，它是从根节点到找到解的叶节点的路径上边所关联的标签序列。此外，由于列表中的值代表不同的行，四皇后问题的解实际上是行的一个排列，这些行是前 \(n\) 个非负整数。一棵探索所有可能排列的树将有 \(n!\) 个叶节点，即使对于较小的 \(n\) 值，这也可能非常大。然而，该图还说明，通过不扩展无效的部分解，递归树可以被大幅剪枝，这是获得高效算法的关键。

类似的细节将出现在本章的其他问题和示例中。特别是，第 12.3 节将深入探讨 \(n\)-皇后问题，展示一个解决该问题的特定编码算法。最后，图 8.18 所示的树可能对应于一个算法的递归树，该算法搜索四个项目中两个元素的带重复排列。节点旁边的列表将是部分解或完整解，而边旁边的标签将指示在部分解中引入的元素。在实践中，回溯算法会剪枝递归树，以通过丢弃无效解来提高效率。

## 12.2 生成组合实体

我们刚刚看到，\(n\)-皇后问题的解是一个排列（前 \(n\) 个非负整数的排列）。在众多问题中也是如此。此外，许多其他问题的目标是找到 \(n\) 个元素的子集。因此，理解如何生成 \(n\) 个不同元素的所有排列和所有子集非常重要。本节介绍了用于生成这些组合实体的特定 Python 算法。它们特别有益，因为它们可以作为构建许多问题回溯算法的起点。

最后，这些算法不会生成列表或其他数据结构来存储所有子集或排列。由于可能性数量庞大（\(n\) 个不同元素有 \(n!\) 个可能的排列和 \(2^n\) 个不同的子集），这不切实际。相反，这些方法将使用一个简单的列表（部分解），它只表示其中一个子集/排列，但在算法执行过程中会被修改以包含所有子集/排列。因此，这些方法能够处理每个子集/排列（我们将简单地打印或计数它们），但不会将它们全部返回在一个单一的数据结构中。

### 12.2.1 子集

本节介绍了两种生成 n（不同）元素所有子集的策略，这些元素将通过输入列表提供。在两种方法中，递归树都是二叉树，解（子集）将在其叶节点表示。一种方法使用长度为 n（固定）的部分解，而在另一种方法中，随着过程执行递归调用，其长度会变化。

#### 12.2.1.1 固定长度的部分解

图 12.4 显示了一个算法的二叉递归树，该算法生成用三个不同元素可以创建的八个子集。每个子集都通过一个由 n 个 0 或 1 组成的二进制列表来描述（当然，也可以使用布尔值）。例如，给定元素列表 [a, b, c]，列表 [1,0,1] 表示子集 {a, c}。这个二进制列表是部分解，当方法到达叶节点时它就是完整解。因此，二进制数字构成它的候选元素。当方法执行递归调用时，它只是将

### 列表 12.1 用于打印列表中元素所有子集的代码。

```
def generate_subsets(i, sol, elements):
    # Base case
    if i == len(elements):
        # Print complete solution
        print_subset_binary(sol, elements)
    else:
        # Generate candidate elements
        for k in range(0, 2):
            # Include candidate in partial solution
            sol[i] = k
            # Expand partial solution at position i+1
            generate_subsets(i + 1, sol, elements)
            # Remove candidate from partial solution
            sol[i] = None # optional

def generate_subsets_wrapper(elements):
    sol = [None] * (len(elements))
    generate_subsets(0, sol, elements)

def print_subset_binary(sol, elements):
    no_elements = True
    print('{', end='')
    for i in range(0, len(sol)):
        if sol[i] == 1:
            if no_elements:
                print(elements[i], sep='', end='')
                no_elements = False
            else:
                print(', ', elements[i], sep='', end='')
    print('}')
```

将一个新候选项添加到部分解中（树边上的具体二进制值），它作为参数传递给方法，并显示在递归树的节点旁边。最初该列表长度为 n，但其条目没有意义。当算法到达基准情况时，它将在递归树的一个叶节点上生成 2^n 个可能子集中的一个。在这些情况下，列表包含 n 个有意义的元素，并将表示完整解。

列表 12.1 显示了一个符合图 12.4 中递归树的算法，它通过方法 print_subset_binary 打印每个子集。除了表示将分组为子集的 n 个项目集合的初始列表 elements 之外，该过程还接收一个表示部分解的输入列表 sol，该列表在包装器方法 generate_subsets_wrapper 中具有初始化为 None 的 n 个组件。此外，请注意，该方法在通过递归树下降时，在每个级别都会将一个新候选项包含在部分解中。因此，它使用第三个参数 i，该参数指示部分解中将出现新 0 或 1 的索引。此外，i 还对应于负责在部分解中引入新元素的递归调用所关联的节点的深度。由于递归回溯方法 generate_subsets 从索引 0 开始引入 0 或 1，因此 i 在 generate_subsets_wrapper 中初始化为 0。

方法 generate_subsets 在第 3 行检查 sol 中的部分解是否真的是一个完整解，这发生在 i 等于 n 时。这将对应于基准情况，其中该方法简单地打印解（第 5 行）。在递归情况下，该过程必须执行两次递归调用，以在部分解中包含更多候选项。它通过一个简单的循环来实现这一点，其中变量 k 取值 0 或 1（第 8 行），并且部分解（sol）的第 i 个组件接收 k 的值（第 11 行）。本书中包含的回溯算法也将使用循环来考虑每个可能（潜在地）包含在部分解中的候选项。然后该过程使用修改后的部分解调用自身（第 14 行），并递增 i 以包含更多候选项（如果部分解不完整）。

第 17 行的代码是可选的，因为该方法在没有它的情况下也能正确工作。尽管如此，该过程仍将其包含在内，以供说明之用，因为在其他回溯算法中可能需要类似的指令。请注意，当递归树中的某个特定节点执行完毕时，控制权将传递给其父节点，其中部分解在第 i 个位置的值没有意义。因此，我们可以通过第 17 行的代码明确表达这一点。然而，该代码在没有它的情况下也能工作，因为这个特定的方法仅在到达基准情况（此时部分解是完整的）时才打印一个子集，并且因为第 11 行的赋值在 k = 1 时只是简单地覆盖一个 0。鼓励读者使用 a 逐步执行该程序。





![](img/b600ed831cda07dfedb629b85747f559_402_0.png)

图 12.5 生成三个元素所有子集的算法的另一种二叉递归树。

使用调试器，无论是否包含第 17 行，以便检查部分解的演变。

最后，对 `generate_subsets_wrapper(['a', 'b', 'c'])` 的调用会产生以下输出：

```
{
{c}
{b}
{b, c}
{a}
{a, c}
{a, b}
{a, b, c}
}
```

#### 12.2.1.2 可变长度的部分解

在之前的算法中，部分解的长度始终相同（n）。因此，该过程可以用于大小不变的列表或数组。在这种情况下，参数 i 用于指定要添加到部分解中的元素的索引。相反，另一种可能性是使用可变大小的部分解，此时不再需要 i。图 12.5 显示了另一棵递归树，其结构与图 12.4 中的相同，但节点旁边的标签指定了每次方法调用中的部分解，其中每个元素都有意义。

### 清单 12.2 打印列表中所有元素子集的替代代码

```
def generate_subsets_alt(sol, a):
    # Base case
    if len(sol) == len(a):
        # Print complete solution
        print_subset_binary(sol, a)
    else:
        # Generate candidate elements
        for k in range(0, 2):
            # Include candidate in partial solution
            sol = sol + [k]
            # Expand partial solution at position i+1
            generate_subsets_alt(sol, a)
            # Remove candidate from partial solution
            del sol[-1]

def generate_subsets_alt_wrapper(elements):
    sol = []
    generate_subsets_alt(sol, elements)
```

清单 12.2 展示了一种符合此方法的方法，与清单 12.1 中的代码非常相似。首先，如果解包含 n 个元素，它会打印该解（基本情况）。在递归情况下，它使用相同的循环，在部分解末尾追加 0 或 1，随后调用自身。在此例中，第 17 行的代码是必要的，方法在递归调用自身之前必须“撤销”对部分解的更改。与清单 12.1 中的算法在合并 1 时覆盖部分解中的 0 不同，在此例中，方法需要从列表中删除 0，以便正确合并 1。因此，调用递归方法意味着向部分解添加一个元素（第 14 行），算法在从递归调用返回后将其删除（第 17 行）。清单 12.1 第 17 行的代码起着类似的作用，但在该方法中并非必需。关于效率，动态向数据结构追加和删除元素可能很耗时。因此，为部分解分配固定内存并不改变其大小地更新它通常更高效。就此而言，清单 12.1 中的代码运行速度比 generate_subsets_alt 方法更快。最后，对于这种替代算法，包装器方法必须将部分解初始化为空列表。

![](img/b600ed831cda07dfedb629b85747f559_404_0.png)

图 12.6 生成三个元素所有排列的算法的递归树。

### 12.2.2 排列

本节考察两种相似的算法，用于打印给定列表中 n 个不同元素的所有可能排列。表示排列的一种方式是通过 0 到 n - 1 的索引列表，这些索引引用输入列表中元素的位置。例如，给定列表 [a, b, c]，部分解 [1, 2, 0] 将表示排列 [b, c, a]。然而，以下算法将简单地使用由输入列表的项目（以及 None 值）组成的部分解。图 12.6 显示了针对列表 [a, b, c] 的它们递归树的结构。请注意，部分解的长度为 n，但只有前几个项目有意义。在首次调用方法时，部分解是“空”的，其中所有元素均设置为 None。这些过程还接收一个参数 i，初始设置为 0，用于指定已包含在部分解中的候选元素数量。因此，它指示方法在部分解中引入新候选元素的位置，这也等同于递归树中与方法调用相关的节点的深度。

这些方法首先将输入列表的 $n$ 个候选元素之一引入部分解的第一个位置。由于有 $n$ 种可能性，根节点有 $n$ 个子节点。在树的下一层，方法调用自身 $n - 1$ 次，因为出现在第一个位置的元素不能在排列中再次出现。同样，在下一层，部分解包含两个元素，方法调用自身 $n - 2$ 次。通常重复此过程，直到到达基本情况，即递归树的叶子节点，此时部分解是完整的排列。

下一小节将描述这两种方法，它们之间的主要区别在于如何测试部分解的有效性。

#### 12.2.2.1 不使用额外数据结构的部分解有效性

清单 12.3 显示了一个符合图 12.6 递归树的第一种方法。由于 `i` 指示部分解 `sol` 中的元素数量，第一个 `if` 语句检查方法是否已到达基本情况。如果结果为 `True`，该过程只需打印存储在 `sol` 中的排列。如果算法未到达基本情况，它使用循环来尝试将初始输入列表 `elements` 中的每个候选项目包含在部分解中。循环计数器 `k`（作为 `elements` 的索引）因此接收 0 到 $n - 1$ 的值。随后，算法测试第 `k` 个候选项是否已包含在部分解中（第 10 行）。需要注意的是，尽管该语句可以写成一行，但在最坏情况下需要检查 `i` 个值。如果第 `k` 个候选项不在部分解中，方法将其包含进去（第 13 行），并在第 16 行执行递归调用，递增 `i` 的值。最后，方法在执行递归调用后不需要“撤销”第 19 行的赋值，因为它只是覆盖 `sol[i]` 的值。换句话说，递归调用后不需要将 `sol[i]` 重置为 `None`。尽管如此，代码仍包含该指令，以便其递归树与图 12.6 所示的完全一致。

方法 `generate_permutations_wrapper` 是一个包装器过程，用于用 $n$ 个 `None` 值初始化部分解，并以 `i` 设置为 0 调用 `generate_permutations`。最后，代码包含一个基本过程，用于打印列表，其元素之间用空格字符分隔。

### 清单 12.3 打印列表中所有元素排列的代码

```
def generate_permutations(i, sol, elements):
    # Base case
    if i == len(elements):
        print_permutation(sol) # complete solution
    else:
        # Generate candidate elements
        for k in range(0, len(elements)):
            # Check candidate validity
            if not elements[k] in sol[0:i]:
                # Include candidate in partial solution
                sol[i] = elements[k]
                # Expand partial solution at position i+1
                generate_permutations(i + 1, sol, elements)
                # Remove candidate from partial solution
                sol[i] = None # not necessary

def generate_permutations_wrapper(elements):
    sol = [None] * (len(elements))
    generate_permutations(0, sol, elements)

def print_permutation(sol):
    for i in range(0, len(sol)):
        print(sol[i], '', end='')
    print()
```

最后，与本章包含的其他算法类似，该方法使用循环来考虑将每个可能的候选项包含在部分解中。如果不考虑内部节点中的约束，生成的算法将导致一棵完全的 n 叉递归树（每个内部节点将有 n 个子节点），该树将包含 n^n 个叶子节点。当然，我们可以测试这些 n^n 个叶子节点处的部分解是否有效。然而，在内部节点中检查候选项的有效性，并在算法检测到部分解永远无效时立即丢弃不必要的递归调用，效率要高得多。因此，在第 6 行，条件验证候选项是



![](img/b600ed831cda07dfedb629b85747f559_407_0.png)

图 12.7 当部分解不再有效时立即剪枝递归树。

这符合问题的约束条件。该条件通过剪枝递归树显著加快了算法速度，如图 12.7 所示。较浅灰色的节点和边表示完全三叉树中在使用第 6 行的条件剪枝树时不执行的方法调用。最终，得到的递归树（通过深色节点和边描绘）与图 12.6 中的相同，包含 n! 个叶子。尽管即使对于 n 的相对较小值来说这是一个巨大的数量，但它远小于 n^n。

#### 12.2.2.2 带有附加数据结构的部分解有效性

与其通过分析部分解的前 i 值（它们必须不同于 elements[k]）来检查其有效性，不如清单 12.4 中的代码使用大小为 n 的附加布尔参数列表 available。其思路是存储输入列表 elements 中的某个特定项目是否尚未包含在部分解中。因此，该列表在包装方法中初始化为 n 个 True 值。在这种情况下，第 10 行的条件简单得多，并且可以在 Θ(1) 时间内求值。随后，如果第 k 个元素确实可用，该过程首先将其包含在部分解中（第 13 行），将其标记为不可用（第 16 行），并通过递增参数 i 调用自身（第 19 行和第 20 行）。此外，在这种情况下，有必要撤销第 23 行对 available 的更改。请注意，当方法从递归调用返回时，它可以执行更多循环迭代，在部分解的位置 i 插入其他元素，但列表 available 必须恢复到其初始值。特别是，available[k] 必须设置为 True，因为算法必须在某个时刻将 elements[k] 包含在部分解的更后面位置。最后，尽管该方法需要一个额外的输入参数，但它比清单 12.3 中的算法更高效。

清单 12.4 打印列表中所有元素排列的替代代码。

```python
def generate_permutations_alt(i, available, sol, elements):
    # Base case
    if i == len(elements):
        print_permutation(sol) # complete solution
    else:
        # Generate candidate elements
        for k in range(0, len(elements)):

            # Check candidate validity
            if available[k]:

                # Include candidate in partial solution
                sol[i] = elements[k]

                # k-th candidate no longer available
                available[k] = False

                # Expand partial solution at position i+1
                generate_permutations_alt(i + 1, available,
                                          sol, elements)

                # k-th candidate available again
                available[k] = True

def generate_permutations_alt_wrapper(elements):
    available = [True] * (len(elements))
    sol = [None] * (len(elements))
    generate_permutations_alt(0, available, sol, elements)
```

## 12.3 N 皇后问题

N 皇后谜题之前在第 12.1 节中已介绍。请回顾，这是一个约束满足问题，其解对应于放置皇后的行的排列。因此，我们可以使用清单 12.4 中生成排列的代码作为构建求解该问题的回溯方法的起点。尽管最终算法将引入一些修改，但其结构将与生成排列的方法非常相似。

考虑方法 generate_permutations_alt 及其输入参数。它对列表 elements 中的项目进行排列，该列表可以包含任意数字、字符或其他类型的数据。在此情况下，我们需要排列的元素是棋盘的行。由于它们只是从 0 到 n - 1 的整数，我们将能够编写省略列表 elements 的代码。但是，我们将使用列表 sol，它表示包含行的部分解，使用参数 i，它指示将放置新皇后的列，以及布尔列表 available，它指定哪些行（候选项）可用于合并到部分解中。我们将把此列表的名称更改为 free_rows，因为即使某个特定行中可能没有皇后，如果存在与对角线相关的冲突，该行也可能不可用于合并到部分解中。

除了这些参数之外，我们还可以使用两个额外的布尔列表来指示棋盘对角线上是否有皇后。对角线有两种类型：(a) 主对角线，它们与从棋盘左上角到右下角的主对角线平行；以及 (b) 次对角线，它们与主对角线垂直。每种类型恰好有 2n - 1 条，如图 12.8 所示（n = 4 时）。因此，我们可以使用布尔列表 free_pdiags 和 free_sdiags，两者长度均为 2n - 1，如果主对角线和次对角线上分别没有皇后，则它们将包含 True 值。该图还展示了如何枚举对角线，其中方格中的一对数字表示其在棋盘上的行和列。一方面，请注意，沿特定次对角线的方格的列和行之和是常数。这些和范围从 0 到 2n - 2，可用作 free_sdiags 的索引。另一方面，我们可以用列减去行来枚举主对角线。但是，这会提供从 -(n - 1) 到 n - 1 的值。由于我们需要使用非负索引，我们可以简单地加上 n - 1 以获得主对角线的有效索引，该索引范围从 0 到 2n - 2。这些操作使我们能够根据方格的行和列快速确定其所在的对角线。

### 12.3.1 寻找每个解

清单 12.5 显示了一个递归回溯算法，用于找到 N 皇后谜题的所有解（当 n = 8 时，有 92 个解，尽管只有 12 个是真正不同的，因为它们不能通过旋转和反射从其他解获得）。在基础情况中，该方法处理一个有效排列，如果它是完整解（第 6 行和第 7 行）。例如，它可以打印它（参见清单 12.6 中的方法 print_chessboard），或者在棋盘图像上绘制皇后。第 12 行的循环用于遍历可以追加到部分解的所有可能候选项。因此，变量 k 表示棋盘的行。随后，第 16 行和第 17 行的 if 语句检查第 k 行是否是第 i 列的有效候选项。特别是，它确保行和相应的对角线都是空闲的（即，它们不包含皇后）。如果结果为 True，算法可以通过将第 k 行合并到部分解中来继续（第 20 行）。由于这意味着在棋盘上放置皇后，因此有必要更新布尔数据结构，以指示一行和两条对角线将不再空闲（第 24 行至第 26 行）。然后，该方法可以使用修改后的列表调用自身（第 30 行和第 31 行），以继续在下一列（i + 1）上放置皇后。最后，在递归调用后，该方法需要准备好测试是否可以在下一行放置皇后，这将在循环的下一次迭代中发生。因此，有必要

清单 12.5 寻找 N 皇后谜题所有解的代码。

```python
1 def nqueens_all_sol(i, free_rows, free_pdiags,
2              free_sdiags, sol):
3     n = len(sol)
4
5     # Test if the partial solution is a complete solution
6     if i == n:
7         print_chessboard(sol) # process the solution
8     else:
9
10    # Generate all possible candidates that could
11    # be introduced in the partial solution
12    for k in range(0, n):
13
14    # Check if the partial solution with the
15    # k-th candidate would be valid
16    if (free_rows[k] and free_pdiags[i - k + n - 1]
17        and free_sdiags[i + k]):
18
19    # Introduce candidate k in the partial solution
20    sol[i] = k
21
22    # Update data structures, indicating that
23    # candidate k is in the partial solution
24    free_rows[k] = False
25    free_pdiags[i - k + n - 1] = False
26    free_sdiags[i + k] = False
27
28    # Perform a recursive call in order to include
29    # more candidates in the partial solution
30    nqueens_all_sol(i + 1, free_rows, free_pdiags,
31                    free_sdiags, sol)
32
33    # Eliminate candidate k from the partial
34    # solution, and restore the data structures,
35    # indicating that candidate k is no longer
36    # in the partial solution
37    free_rows[k] = True
38    free_pdiags[i - k + n - 1] = True
39    free_sdiags[i + k] = True
40
41 def nqueens_wrapper(n):
42    free_rows = [True] * n
43    free_pdiags = [True] * (2 * n - 1)
44    free_sdiags = [True] * (2 * n - 1)
45    sol = [None] * n
46    nqueens_all_sol(0, free_rows, free_pdiags, free_sdiags, sol)
47

```




为恢复布尔列表的值，仿佛第 k 行未被包含在部分解中。最后，算法修改列表，指定第 k 行以及与第 i 列和第 k 行的方格相关的对角线将不含皇后（第 37–39 行）。

### 12.3.2 寻找一个解

在许多情况下，我们只关心找到问题的一个解。此外，有些问题只有一个解（例如，数独谜题）。因此，我们可以编写回溯方法，一旦找到解就停止搜索。在 Python 中，可以在找到解后插入 return 语句。例如，我们可以将其包含在清单 12.5 的 nqueens_all_sol 方法的 print_chessboard(sol) 指令之后。然而，在许多编程语言中这是不可能的。

实现查找并处理一个解的程序有多种方式。清单 12.6 展示了一种方法，其中递归方法是一个布尔函数，如果能找到解则返回 True。它与查找所有解的代码非常相似。一方面，方法 nqueens_one_sol_wrapper 使用 if 语句调用递归回溯函数，并且仅在函数能找到解时才打印解。请注意，列表 sol 是可变的（可以理解为按引用传递的参数），如果存在解，方法调用后它最终将存储解。当然，另一种选择是在返回之前在递归函数的基础情况中打印解。另一方面，函数 nqueens_one_sol 首先定义一个布尔变量 sol_found，初始化为 False，用于指示方法是否已找到解。for 循环被 while 循环取代，以便在找到解后立即停止迭代。循环体与过程 nqueens_all_sol 中的相同，但递归调用的结果被赋给变量 sol_found。最后，函数在执行 while 循环后可以返回 sol_found 中的值。

## 12.4 子集和问题

给定一个包含 n 个正整数的集合 S 和一个特定整数 x，本问题的目标是确定 S 中某些元素子集的和是否等于 x。形式上，如果 s_i 表示 S 中的第 i 个整数，其思路是检查是否存在子集 T ⊆ S 使得

### 清单 12.6. 查找 n-皇后问题一个解的代码。

```python
def nqueens_one_sol(i, free_rows, free_pdiags,
    free_sdiags, sol):
    n = len(sol)
    sol_found = False
    if i == n:
        return True
    else:
        k = 0
        while not sol_found and k < n:
            if (free_rows[k] and free_pdiags[i - k + n - 1]
                and free_sdiags[i + k]):
                sol[i] = k
                free_rows[k] = False
                free_pdiags[i - k + n - 1] = False
                free_sdiags[i + k] = False
                sol_found = nqueens_one_sol(i + 1, free_rows,
                    free_pdiags,
                    free_sdiags, sol)
                free_rows[k] = True
                free_pdiags[i - k + n - 1] = True
                free_sdiags[i + k] = True
                k = k + 1
        return sol_found

def nqueens_one_sol_wrapper(n):
    free_rows = [True] * n
    free_pdiags = [True] * (2 * n - 1)
    free_sdiags = [True] * (2 * n - 1)
    sol = [None] * n
    if nqueens_one_sol(0, free_rows, free_pdiags,
        free_sdiags, sol):
        print_chessboard(sol)

def print_chessboard(sol):
    for i in range(0, len(sol)):
        print(sol[i], ' ', end="")
    print()
```

使得：

\(\sum_{s_i \in T} s_i = x.\) (12.1)

具体来说，我们将设计一个回溯算法，打印 S 中满足 (12.1) 的每个子集 T。例如，如果 \(S = \{1, 2, 3, 5, 6, 7, 9\}\) 且 \(x = 13\)，该方法应在控制台打印以下五个子集：\(\{6, 7\}\)、\(\{2, 5, 6\}\)、\(\{1, 5, 7\}\)、\(\{1, 3, 9\}\) 和 \(\{1, 2, 3, 7\}\)。

该问题的一个朴素暴力解法包括生成 S 的每个可能子集 T，并测试 (12.1) 是否为真。这种穷举搜索可以通过类似于清单 12.1 中 `generate_subsets` 的过程来实现。集合 S 可以由输入列表 `elements` 表示，该方法将包含一个存储 x 值的额外参数。此外，该过程在打印子集之前必须在基础情况中验证 (12.1)。换句话说，它必须在递归树的每个叶子节点上检查 (12.1)。

然而，可以通过使用回溯方法来加快搜索速度。清单 12.7 展示了一种特定实现，其中部分解（`sol`）表示子集 T。为了避免在每次递归调用中计算部分解中元素的和，它使用了一个额外的累加器参数 `psum`，该参数包含和，并且显然在包装器方法中初始化为零。导致该算法的关键观察是，一旦与部分解相关的元素之和等于 x（即，满足 (12.1) 时），或者当它大于 x 时，我们就可以剪枝递归树；在后一种情况下，通过扩展部分解将不可能满足 (12.1)，因为 S 的元素都是正数。

首先，该方法包含一个基础情况（在第 3 和 4 行），以便在部分解满足 (12.1) 时打印与之关联的子集。这使我们可以在递归树的深度为 `i` 的内部节点处剪枝。在基础情况下，T 只能包含 S 的前 i 个元素。换句话说，只有部分解的前 i 个组件是有意义的。如果最后 n 个条目可以取任意值，则有必要将 i 的值传递给打印方法，并指定部分解的“真实”大小。相反，算法调用清单 12.1 中的方法 `print_subset_binary`，因为这些最后的值将始终为零，指示元素不在部分解（T）中。这是通过用 n 个零初始化部分解（在 `print_subset_sum_wrapper` 中）来实现的，表示空集；并通过适当更新部分解，使其最后 n-`i` 个项目

### 清单 12.7. 求解子集和问题的回溯代码。

```python
def print_subset_sum(i, sol, psum, elements, x):
    # Base case
    if psum == x:
        print_subset_binary(sol, elements)
    elif i < len(elements):
        # Generate candidates
        for k in range(0, 2):
            # Check if recursion tree can be pruned
            if psum + k * elements[i] <= x:
                # Expand partial solution
                sol[i] = k
                # Update sum related to partial solution
                psum = psum + k * elements[i]
                # Try to expand partial solution
                print_subset_sum(i + 1, sol, psum, elements, x)
                # not necessary:
                #psum = psum - k*elements[i]
            # Make sure a 0 indicates the absence of an element
            sol[i] = 0

def print_subset_sum_wrapper(elements, x):
    sol = [0] * (len(elements))
    print_subset_sum(0, sol, 0, elements, x)
```

在到达基础情况时始终为零（这是通过第 25 行的赋值实现的）。

如果部分解不满足 (12.1)，当部分解有 n 个元素时，该方法可以简单地终止，而无需执行任何操作。因此，通过第 5 行的条件，算法仅在 i < n 时继续扩展部分解。在这种情况下，它使用一个循环来处理两种可能性：忽略（k=0）或包含（k=1）S 的第 i 个元素在部分解中。由于 k 是一个数字，我们可以在表达式 psum + k*elements[i] 中使用它来指示与部分解关联的新和。请注意，当 k=0 时它不变，而当 k=1 时方法添加 S 的第 i 个元素。




![](img/b600ed831cda07dfedb629b85747f559_416_0.png)

图 12.9 求解子集和问题的过程递归树，其中 S = {2, 6, 3, 5}，x = 8。

因此，第 10 行的条件确保在包含该元素之前新的和小于或等于 x，然后继续进行额外的递归调用。如果条件为真，该方法会用相应的候选项扩展部分解（第 13 行），更新 psum（第 16 行），并执行递归调用（第 19 行）。此后，无需恢复 psum 的值（在第 22 行），因为在循环的第一次迭代中 k=0，这意味着 psum 的值未被修改。最后，算法在终止时将位置 i 处的部分解值设为零，这是为了在基本情况中正确打印部分解所必需的（其最后 n-i 个项必须始终为零）。

最后，图 12.9 显示了方法 print_subset_sum 的递归树，其中 S = {2, 6, 3, 5}，x = 8。部分解在每一层构建方式与第 12.2.1 节中的方法相同。当沿左分支下降时，算法不将 S 的第 i 个元素包含在 T 中，但当沿右分支前进时会将其纳入。在此情况下，节点旁的数字表示调用该方法时部分解中所包含项目的和（即 psum）。观察到，一旦树找到满足 (12.1) 的解，或检测到 T 中元素的和大于 x，就会立即对树进行剪枝。最后，调用 print_subset_sum_wrapper([2, 6, 3, 5], 8) 会产生正确的结果：

```
{3, 5}
{2, 6}
```

最后，请注意，如果没有第 25 行的赋值，当到达与子集 {2, 6, 3} 相关的基本情况时，部分解的第三位将保持为 1，该方法将打印 {2, 6, 3}。

## 12.5 迷宫中的路径

本节描述了一种用于查找穿过迷宫路径的回溯算法，例如图 12.10(a) 所示的迷宫。迷宫被定义为一个矩形单元格数组，每个单元格可以是空的，也可以是墙壁。我们将使用字符列表的列表来对其进行编码，表示为 M，其中第一个列表包含迷宫顶行的单元格（从左到右），第二个列表表示第一个列表下方的行，依此类推。为了定义迷宫，用户可以将每行写为一行字符，字符之间用空格分隔，如 (b) 所示。具体来说，'E' 表示空单元格，路径可以穿过，'W' 表示墙壁。由于手动输入大型迷宫耗时，因此将字符数组存储在文件中很方便，该文件在运行程序时可以自动加载（这对于调试也有好处）。该方法还将接收指示路径进入和退出迷宫的单元格的参数。在图中，这些单元格分别是左上角和右下角。因此，示例中的初始单元格是 M[0][0]。

回溯算法对从初始单元格出发并到达最终单元格的路径进行穷举搜索。在中间步骤到达某个特定单元格后，算法需要在向上、向下、向右或向左移动到相邻单元格时分析每条可能的路径。由于最终单元格位于迷宫的右下角，算法可以开始搜索先向下、然后向右、接着向上、最后向左的路径。对于这种特定的搜索顺序，该方法采用图 12.10(c) 所示的步骤。观察到，当到达空单元格时，该方法首先尝试向下扩展路径。如果无法前进，它将继续尝试向右移动，然后向上，最后向左。如果四个方向都无法前进，它必须回溯到前一个单元格，并继续搜索其他替代路径。在示例中，初始单元格位于位置 (0, 0)，对应第 0 行和第 0 列。该方法将该单元格标记为当前路径的一部分，并将 M[0][0] 更新为 'P'。第一步移动到位置 (1, 0)，并同样用 'P' 标记相应的单元格。该方法

![](img/b600ed831cda07dfedb629b85747f559_418_0.png)

![](img/b600ed831cda07dfedb629b85747f559_418_1.png)

- 空单元格
- 墙壁
- 搜索进度
- 已探索单元格
- 最终路径中的单元格

![](img/b600ed831cda07dfedb629b85747f559_418_2.png)

![](img/b600ed831cda07dfedb629b85747f559_418_3.png)

图 12.10 寻找穿过迷宫路径的问题，以及按特定顺序搜索时的回溯解法。

![](img/b600ed831cda07dfedb629b85747f559_419_0.png)

![](img/b600ed831cda07dfedb629b85747f559_419_1.png)

图 12.11 根据搜索顺序不同的穿过迷宫的不同路径。

然后尝试向下前进，但撞上位于 (2, 0) 的墙壁。由于包含该单元格的路径无效，算法继续尝试向右前进，这可以做到，因为 (1, 1) 处的单元格是空的。最终路径到达 (6, 0) 处的单元格，该方法也将首先尝试向下前进。路径最终前进到 (9, 0) 处的单元格，在那里遇到了死胡同。在这种情况下，不仅下方和右侧有墙壁，而且向上前进也不允许，因为上方的单元格已经是路径的一部分。此外，向左前进意味着超出迷宫的边界。由于算法无法向任何方向前进，它回溯到 (8, 0) 处的单元格，在那里它尚未尝试向右、向上或向左前进。然而，这些可能性也不允许。返回到 (7, 0) 处的单元格时也会发生这种情况。回溯到 (6, 0) 处的单元格后，它在穷举探索了所有可能的向下路径后，探索新的向右路径。此过程重复，直到算法找到出口单元格。解法如 (d) 所示，其中已探索的单元格带有阴影背景。

回溯算法在找到第一个解时可以停止搜索，也可以继续计算每个解。我们将看到一种算法，一旦找到穿过迷宫的路径就会停止。在这方面，它检查可能路径的顺序

![](img/b600ed831cda07dfedb629b85747f559_420_0.png)

图 12.12 寻找穿过迷宫路径问题的分解。

可能导致不同的解，如图 12.11 所示。观察到，在每种情况下，已探索的单元格都不同。

本问题的解显然不是单元格的排列。例如，可以看出路径（即解）的长度不是固定的。此外，尽管路径由单元格的子集组成，但在解中这些单元格是有序的。因此，不宜将解建模为子集。相反，我们将使用字符矩阵来编码解，其中特定路径上的单元格将用字符 'P' 标记。因此，部分解是包含从初始单元格到某个其他空单元格路径的输入迷宫。到达该最后单元格后，方法需要考虑在迷宫中包含四个候选单元格。因此，问题可以如图 12.12 所示递归分解，其中 r 和 c 分别表示特定的行和列。递归树的每个节点将有四个可能的子节点，对应于可以前进的四个方向。然而，算法在通过递归调用扩展路径之前，必须检查新单元格是否为空。

清单 12.8 展示了解决该问题的回溯算法的一个可能实现。首先，包装器方法的参数是初始迷宫，以及四个整数，分别指示进入（enter_row 和 enter_col）和退出（exit_row 和 exit_col）单元格的坐标。它还声明了列表 incr，用于指定搜索方向。列表中的每个元组 (x, y) 指示如何递增单元格的列 c 和行 r，以便移动到相邻单元格。换句话说，新单元格将是 (c + x, r + y)。搜索顺序的



## 列表 12.8 寻找迷宫路径的回溯代码。

```
def find_path_maze(M, row, col, incr, exit_row, exit_col):
    # Base case: check if path found
    if row == exit_row and col == exit_col:
        return True # Solution found
    else:
        sol_found = False
        # Generate candidates
        k = 0
        while not sol_found and k < 4:
            # New candidate cell
            new_col = col + incr[k][0]
            new_row = row + incr[k][1]
            # Test candidate validity
            if (new_row >= 0 and new_row < len(M)
                and new_col >= 0 and new_col < len(M[0])
                and M[new_row][new_col] == 'E'):
                # Add to path (partial solution)
                M[new_row][new_col] = 'P'
                # Try to expand path starting at new cell
                sol_found = find_path_maze(
                    M, new_row, new_col, incr,
                    exit_row, exit_col)
                # Mark as empty if new cell not in solution
                if not sol_found:
                    M[new_row][new_col] = 'E'
            k = k + 1
        return sol_found

def find_path_maze_wrapper(M, enter_row, enter_col,
                           exit_row, exit_col):
    # search directions
    incr = [(0, 1), (1, 0), (0, -1), (-1, 0)]
    M[enter_row][enter_col] = 'P'
    return find_path_maze(M, enter_row, enter_col, incr,
                          exit_row, exit_col)
```

因此，该算法的搜索顺序为：向下、向右、向上、向左。请注意，给行加一单位意味着向下移动（因为第一行位于迷宫顶部），而给列加一单位意味着向右移动。最后，包装器方法表示初始单元格将成为解路径的一部分，并返回调用递归回溯方法的（布尔）结果。find_path_maze 的参数 M 既是初始迷宫，也是部分解。递归函数的前两个参数指示部分路径 M 中最后一个单元格的坐标，算法将尝试通过移动到其相邻单元格之一来扩展它。最后，该方法接收 incr 以及退出单元格的坐标。

递归函数 find_path_maze 在找到穿过迷宫的路径时返回 True，其中解将精确地存储在 M 中。它声明变量 sol_found，初始化为 False，如果算法找到完整解，则在基础情况中将其设置为 True。否则，它使用 while 循环生成四个候选单元格，但一旦找到解就会终止。变量 new_col 和 new_row 构成新候选（第 12 行和第 13 行）。随后，算法检查其是否有效。特别是，它必须在迷宫范围内（第 16 行和第 17 行），并且必须为空（第 18 行）。如果单元格不违反问题约束，则该方法将其加入路径（第 21 行），并在第 24–26 行调用递归方法，输出存储在 sol_found 中。如果未找到解，则该单元格不属于路径。因此，它将其值重新设置为 ‘E’，表示为空（第 30 行）。这是必要的，因为最终迷宫中的路径是通过标记为 ‘P’ 的单元格确定的。如果没有此条件，所有探索过的单元格都将包含 ‘P’ 字符。最后，该方法在退出循环后可以简单地返回 sol_found 的值（第 34 行）。

最后，列表 12.9 显示了可用于执行程序并绘制迷宫的附加代码。read_maze_from_file 方法读取定义迷宫的文本文件并返回相应的列表的列表。基本的迭代过程 draw_maze 使用 Matplotlib 包来描绘迷宫。最后，代码的最后几行从文件读取迷宫，并且仅在存在穿过它的路径时才绘制它，其中初始单元格和最终单元格分别为左上角和右下角。

## 列表 12.9 与寻找迷宫路径的回溯方法相关的辅助代码。

```
import matplotlib.pyplot as plt
from matplotlib.patches import Rectangle

def read_maze_from_file(filename):
    file = open(filename, 'r')
    M = []
    for line in file.readlines():
        M.append([x[0] for x in line.split(' ')])
    file.close()
    return M

gray = (0.75, 0.75, 0.75)
black = (0, 0, 0)
red = (0.75, 0, 0)
green = (0, 0.75, 0)

def draw_maze(M, enter_row, enter_col, exit_row, exit_col):
    nrows = len(M)
    ncols = len(M[0])
    fig = plt.figure()
    fig.patch.set_facecolor('white')
    ax = plt.gca()

    if enter_row is not None and enter_col is not None:
        ax.add_patch(Rectangle((enter_col, nrows - enter_row),
                               1, -1, linewidth=0, facecolor=green,
                               fill=True))
    if exit_row is not None and exit_col is not None:
        ax.add_patch(Rectangle((exit_col, nrows - exit_row),
                               1, -1, linewidth=0, facecolor=red,
                               fill=True))

    for row in range(0, nrows):
        for col in range(0, ncols):
            if M[row][col] == 'M':
                ax.add_patch(Rectangle((col, nrows - row), 1, -1,
                                       linewidth=0, facecolor=gray))
            elif M[row][col] == '.':
                circ = plt.Circle((col + 0.5, nrows - row - 0.5),
                                  radius=0.15, color=black, fill=True)
                ax.add_patch(circ)
    ax.add_patch(Rectangle((0, 0), ncols, nrows, edgecolor=black,
                           fill=False))
    plt.axis('equal')
    plt.axis('off')
    plt.show()

M = read_maze_from_file('maze_01.txt') # some file
# Enter at top-left, exit at bottom-right
if find_path_maze_wrapper(M, 0, 0, len(M) - 1, len(M[0]) - 1):
    draw_maze(M, 0, 0, len(M) - 1, len(M[0]) - 1)
```

![](img/b600ed831cda07dfedb629b85747f559_424_0.png)

图 12.13 数独谜题的一个实例及其解。

## 12.6 数独谜题

数独谜题是一个约束满足问题，目标是用 1 到 9 的数字填充一个 9 x 9 网格（可以是任何九个不同的符号，因为它们的数值无关紧要）。某个特定数字在每一行、每一列以及覆盖 9 x 9 网格的九个 3 x 3 不重叠子网格（也称为方块）中只能出现一次。图 12.13 显示了该问题的一个实例，由一个带有固定初始数字的部分填充网格组成。当谜题有唯一解时，该问题设置良好（初始网格必须至少包含 17 个数字）。

我们将使用数字的列表的列表来实现网格，其中零表示空单元格。部分解将是部分填充的网格，算法必须以某种方式枚举单元格，以便用新数字扩展部分解。下面描述的算法考虑按行优先顺序扩展它们，即从左到右在第一行开始插入有效数字（即候选），然后是第二行，依此类推。因此，如果算法能够在右下角单元格放置一个有效数字，则它就找到了一个解。

在递归情况中，该方法生成九个可能的候选以包含在空单元格中。因此，递归树的一个节点可能有多达九个潜在子节点，如图 12.14(a) 所示。然而，该问题需要处理以前问题中未出现过的场景。在扩展部分解时，网格中的一些数字将是初始固定数字。当算法处理包含这些数字之一的单元格时，它必须跳过该单元格（不能为该单元格扩展部分解），并执行处理下一个单元格的递归调用。这需要加入一个在 (b) 中说明的第二个递归情况。

![](img/b600ed831cda07dfedb629b85747f559_425_0.png)

图 12.14 数独求解器的递归情况。

列表 12.10 和 12.11 显示了解决该问题的回溯过程，以及几个辅助方法。递归方法 `solve_sudoku_all_solutions` 假设数独可能设置不良，并且可能有多个解（甚至 0 个）。因此，它打印给定数独网格的所有有效解。例如，如果将图 12.13 中数独的第一行替换为空行，则有 10 种不同的方法用数字填充数独网格。

递归过程的输入是单元格的坐标 (`row` 和 `col`)，它将尝试在其中包含数字以扩展由数字列表 `S` 表示的部分解。由于该过程按行优先顺序扩展部分解，从单元格 `(0, 0)` 开始，当 `row` 等于 9 时，它将获得一个有效解。在该基础情况中，它可以简单地打印数独网格（第 4 行）。否则，该方法检查当前单元格是否不为空（即，是否包含初始固定数字之一）。如果结果为 `True`，它跳过该单元格，并通过调用递归方法（第 14 行）继续，使用行优先顺序中下一个单元格的坐标（在第 11 行计算）。

在第二个递归情况中，它使用循环生成九个可能的候选以包含在空单元格中。随后，在第 20 行，它分析是否可行将候选 `k` 合并到部分解 `S` 中，位于单元格 `(row, col)`。如果可行，该方法将候选包含在部分解中（第 23 行），并继续使用下一个单元格执行递归调用（第 29 行）。当循环结束时，该方法需要撤销对单元格所做的更改，使其保持为空（第 32 行）。这对于未来的解探索是必要的。请注意，该单元格必须



## 清单 12.10 求解数独谜题的代码

```python
def solve_sudoku_all_sols(row, col, S):
    # Check if sudoku is complete
    if row == 9:
        print_sudoku(S) # print the completed sudoku
        print()
    else:
        # Check if digit S[row][col] is an initial fixed symbol
        if S[row][col] != 0:
            # Advance to a new cell in row-major order
            (new_row, new_col) = advance(row, col)
            # Try to expand the partial solution
            solve_sudoku_all_sols(new_row, new_col, S)
        else:
            # Generate candidate digits
            for k in range(1, 10):
                # Check if digit k is a valid candidate
                if is_valid_candidate(row, col, k, S):
                    # Include digit in cell (row,col)
                    S[row][col] = k
                    # Advance to a new cell in row-major order
                    (new_row, new_col) = advance(row, col)
                    # Try to expand the partial solution
                    solve_sudoku_all_sols(new_row, new_col, S)
            # Empty cell (i,j)
            S[row][col] = 0

# Compute the next cell in row-major order
def advance(row, col):
    if col == 8:
        return (row + 1, 0)
    else:
        return (row, col + 1)
```

回溯到较早的单元格后，算法下次处理它时它将被释放。

## 清单 12.11 求解数独谜题的辅助代码

```python
import math

# Check if the digit at cell (row,col) is valid
def is_valid_candidate(row, col, digit, S):
    # Check conflict in column
    for k in range(0, 9):
        if k != col and digit == S[row][k]:
            return False

    # Check conflict in row
    for k in range(0, 9):
        if k != row and digit == S[k][col]:
            return False

    # Check conflict in box
    box_row = math.floor(row / 3)
    box_col = math.floor(col / 3)
    for k in range(0, 3):
        for m in range(0, 3):
            if (row != 3 * box_row + k
                and col != 3 * box_col + m):
                if digit == S[3 * box_row + k][3 * box_col + m]:
                    return False

    return True

# Read a sudoku grid from a text file
def read_sudoku(filename):
    file = open(filename, 'r')
    S = [[None] * 9 * 9
    i = 0
    for line in file.readlines():
        S[i] = [int(x) for x in line.split(' ')]
        i = i + 1
    file.close()
    return S

# Print a sudoku grid on the console
def print_sudoku(S):
    for s in S:
        print(*s)

S = read_sudoku('sudoku01_input.txt')  # Some file
solve_sudoku_all_sols(0, 0, S)
```

该代码还包括：
- (a) 一个返回按行主序下一单元格坐标的元组的函数；
- (b) 一个判断放置在某行某列的数字是否违反问题约束的函数，其中变量 `box_row` 和 `box_col` 是 3 x 3 方框的左上角单元格；
- (c) 一个从文本文件读取数独网格的函数，其中每行包含数独行的九个初始数字，由空格字符分隔；
- (d) 打印网格的方法；以及
- (e) 读取和求解数独的代码。

## 12.7 0-1 背包问题

回溯算法也用于求解优化问题。在 0-1 背包问题中，有 n 个对象，具有值 vi 和重量 wi，其中 i = 0, ..., n - 1。该问题的目标是将这些对象的一个子集放入总重量容量为 C 的背包中，使其值的总和最大化。形式上，优化问题可以写成：

```
maximize x \sum_{i=0}^{n-1} x_i v_i
subject to \sum_{i=0}^{n-1} x_i w_i \le C,
x_i \in \{0, 1\}, \quad i = 0, ..., n - 1.
```

向量或列表 x = [x1, ..., xn] 是变量，其分量可以是 0 或 1。特别是，当 xi = 1 时，第 i 个对象被放入背包。因此，x 在子集生成或子集和问题中起着与二进制列表相同的作用。求和 \sum_{i=0}^{n-1} x_i v_i 称为目标函数，它只是将背包中对象的值相加。约束 \sum_{i=0}^{n-1} x_i w_i \le C 表示它们的重量之和不能超过容量 C。

以下小节描述了两种对最优解进行穷举搜索的方法。第一个是标准回溯算法，当部分解违反问题约束时（即，当重量之和超过背包容量时）它会剪枝递归树。第二种方法使用一种称为分支定界的算法设计范式，它与回溯密切相关。该方法通过在算法检测到无法改进之前步骤中找到的最佳解（通过扩展特定部分解）时立即剪枝递归树来增强搜索。

### 12.7.1 标准回溯算法

由于解是 n 个对象的一个子集，我们可以开发一个算法，其递归树与子集生成或子集和问题相关的算法具有相同的二叉结构。图 12.15 说明了重量 w = [3, 6, 9, 5]、值 v = [7, 2, 10, 4] 和背包容量 C = 15 的递归树，这些将作为递归方法的输入参数。节点表示以特定部分解为参数的方法调用，其中节点内部描绘的数字指定背包中的剩余容量以及其中包含的对象的值之和，如 (a) 所示。对于部分解中给定的索引 i，算法可以放弃将关联对象放入背包（左子节点），或者可以将其包含进去（右子节点）。如果放弃该对象，子节点中的两个数字都不会改变。但是，如果将一个元素放入背包，其剩余容量会减少对象的重量 wi，而背包中对象的总值会增加 vi。

该算法求解优化问题。因此，它需要跟踪之前步骤中找到的最佳解，如果遇到更好的解，则必须更新它。完整的递归树如 (b) 所示，其中阴影节点表示更新此最佳解的方法调用。假设初始最优值为负数，该方法在到达第一个叶子节点时会首先更新最优解。在这种情况下，部分解编码的是空集，其中值的和显然为零。继续树遍历，该方法在将最后一个对象放入背包后更新最佳解（w3 = 5，v3 = 4）。因此，叶子节点处的剩余容量为 10，部分解的总值为 4。该过程继续，并三次更新最佳解（相应的最佳值为 10、14 和 17）。最后一次更新自然确定了问题的最优解。在这种情况下，它由第一个和第三个对象组成的子集构成，其中最优值之和为 17。最后，还要注意该方法如何剪枝二叉递归树。特别是，有效部分解（及节点）关联的剩余容量不能为负数。

清单 12.12 展示了回溯算法的一个可能实现。首先，与其他方法类似，其输入参数包括部分解 sol 和与可能放入背包的对象相关的索引 i。该方法还接收重量列表 w、值列表 v 和容量 C。使用这些参数，可以在 i+1 步内计算背包中对象的剩余容量和累积值之和。但是，它更

![](img/b600ed831cda07dfedb629b85747f559_430_0.png)

```
w = [3, 6, 9, 5]
v = [7, 2, 10, 4]
C = 15
```

![](img/b600ed831cda07dfedb629b85747f559_430_1.png)

图 12.15 0-1 背包问题回溯算法的递归树。

## 清单 12.12 求解 0-1 背包问题的回溯代码

```python
def knapsack_0_1(i, w_left, current_v, sol,
    opt_sol, opt_v, w, v, C):
    # Check base case:
    if i == len(sol):
        # Check if better solution has been found
        if current_v > opt_v:
            # Update optimal value and solution
            opt_v = current_v
            for k in range(0, len(sol)):
                opt_sol[k] = sol[k]
    else:
        # Generate candidates
        for k in range(0, 2):
            # Check if recursion tree can be pruned
            if k * w[i] <= w_left:
                # Expand partial solution
                sol[i] = k
                # Update remaining capacity and partial value
                new_w_left = w_left - k * w[i]
                new_current_v = current_v + k * v[i]
                # Try to expand partial solution
                opt_v = knapsack_0_1(i + 1, new_w_left,
                    new_current_v, sol,
                    opt_sol, opt_v, w, v, C)
    # return value of optimal solution found so far
    return opt_v


def knapsack_0_1_wrapper(w, v, C):
    sol = [0] * (len(w))
    opt_sol = [0] * (len(w))
    total_v = knapsack_0_1(0, C, 0, sol, opt_sol, -1, w, v, C)
    print_knapsack_solution(opt_sol, w, v, C, total_v)
```





包含这两个额外参数以存储这些数量是高效的。特别是，w_left 存储剩余容量，而 current_v 保存对象值的总和。其优势在于它们可以在单个步骤中更新。

此外，该方法在执行过程中需要存储找到的最佳解。参数 opt_sol 存储此信息，当到达递归树的叶节点时，它将是部分解的副本。最后，opt_v 包含与 opt_sol 关联的最优值总和。此参数在某种意义上也是冗余的，因为给定 opt_sol 可以计算其值。但是，将此信息作为参数传递更高效。

通常，递归函数首先分析基本情况。如果该方法已完成一个部分解（第 4 行），它会检查部分解的当前值是否大于之前任何步骤中找到的最佳值（第 6 行）。如果结果为 True，它会更新 opt_v，并用 sol 中的值覆盖 opt_sol 的值。该方法稍后将在第 31 行返回 opt_v。执行该方法后，列表 opt_sol 的值将可用，因为它是一个可变对象。

在递归情况下，该方法生成要包含在二进制部分解列表中的候选项（零或一个），在第 13 行。然后它使用条件 k*w[i] <= w_left 来检查是否可以剪枝递归树。一方面，如果 k = 0，则对象不会被放入背包，且条件始终为 True，因为 w_left 是非负数。但是，如果 k = 1，算法只有在对象能放入时才能将其放入背包。换句话说，w_i 必须小于或等于背包的剩余容量。该方法将继续通过更新部分解、背包剩余容量以及背包中对象值的总和来进行。函数使用这些新参数执行递归调用，将结果存储在 opt_v 中，最终在第 31 行返回。

关于包装函数，i 初始为 0，w_left 存储总容量 C，而 current_v 为 0，因为背包是空的。最优值 opt_v 可以是 0 或某个负数。在图 12.15 中，我们假设它是负数。这仅意味着该方法即使在最优解为空集时（即最左侧叶节点）也会更新最优解。

最后，清单 12.13 显示了一段简单的迭代代码，可用于打印问题的解。其最优值可以从部分解和值列表中计算得出。但是，该方法将此类值作为参数包含在内，因为函数 knapsack_0_1

### 清单 12.13 与 0-1 背包问题相关的辅助代码。

```
def print_knapsack_solution(sol, w, v, C, opt_value):
    n = len(sol)
    k = 0
    while k < n and sol[k] == 0:
        k = k + 1
    total_weight = 0
    if k < n:
        print('(', w[k], ',', v[k], ')', sep='', end='')
        total_weight = total_weight + w[k]
    for i in range(k + 1, n):
        if sol[i] == 1:
            total_weight = total_weight + w[i]
            print(' + ', sep='', end='')
            print('(', w[i], ',', v[i], ')', sep='', end='')
    print(' => ', '(', total_weight,
          ',', opt_value, ')', sep='')
w = [3, 6, 9, 5] # List of object weights
v = [7, 2, 10, 4] # List of object values
C = 15 # Weight capacity of the knapsack
knapsack_0_1_wrapper(w, v, C)
```

并返回它，因此在 knapsack_0_1_wrapper 中可直接使用。最后几行仅定义问题的一个实例并计算其解。

## 12.7.2 分支定界算法

分支定界可以被视为回溯法的一种变体，用于对离散和组合优化问题的解进行更高效的穷尽搜索。其思想是使用边界来剪枝递归树，不仅在部分解不满足问题约束时进行剪枝，而且在确定扩展部分解不会产生比之前步骤中找到的最佳解更好的解时也进行剪枝。

我们将针对 0-1 背包问题考察的分支定界算法的关键在于使用一个额外参数来存储通过扩展部分解可能获得的最大值总和。如果在某个方法调用中，该值小于算法在之前步骤中找到的最佳值，则不会继续扩展部分解，因为它无法获得更好的解。这使我们能够在更多节点处剪枝递归树，从而实现显著更高效的搜索。

图 12.16 说明了与图 12.15 中相同的权重、值和背包容量的递归树。在此情况下，节点内的数字表示部分值，以及通过扩展相关部分解可能获得的最大可能值的边界，如 (a) 所示。最初，部分值为 0，边界是所有对象值的总和（即，23 = 7 + 2 + 10 + 4），如 (b) 所示，因为起初我们必须考虑每个对象都能放入背包的情况。

深度为 i 的每个内部节点可以有两个子节点。通过左分支下降意味着不将对象 i 放入背包。因此，部分值不变，但边界减少 vi，因为该对象不会将其值贡献给完整解的总和。相反，通过右分支下降时将对象放入背包。这意味着将 vi 加到部分值上，但边界保持不变。

与图 12.15 中的示例类似，该方法在阴影叶节点中更新迄今找到的最佳解。此外，用点状轮廓绘制的节点表示未执行的方法调用，因为对象重量之和超过了背包容量。此外，图中显示了一种带有较浅虚线轮廓的新类型节点。算法也会丢弃与这些节点关联的方法调用，因为边界值小于之前遇到的最佳值总和。例如，到达第四个叶节点后的最佳值为 14。之后，考虑到达部分值为 2 且边界为 16 的节点。舍弃第三个对象意味着将边界减少 10。这意味着通过扩展部分解可能获得的最大值总和为 16 – 10 = 6。由于 6 < 14（在节点下方描绘），算法避免调用该方法，从而剪枝递归树。请注意，它与图 12.15 中的递归树具有相同的结构，但包含的节点更少，因为它在更多情况下剪枝了树。在实践中，这一改进对效率可能产生显著影响。

清单 12.14 显示了解决该问题的分支定界代码，与清单 12.12 中的代码非常相似。它们之间的主要区别在于新的（第四个）参数 max_v，它存储边界。

x = 部分值
y = 最大可能值的边界

-v_i（不包含对象 i）

+v_i（包含对象 i）

x
y - v_i

x + v_i
y

(a)

w = [3, 6, 9, 5]
v = [7, 2, 10, 4]
C = 15

![](img/b600ed831cda07dfedb629b85747f559_435_0.png)

最优解：[1, 0, 1, 0]

(b)

图 12.16 0-1 背包问题分支定界算法的递归树。

### 清单 12.14 求解 0-1 背包问题的分支定界代码。

```
def knapsack_0_1_bnb(i, w_left, current_v, max_v, sol,
            opt_sol, opt_v, w, v, C):
    # Check base case
    if i == len(sol):
        # Check if better solution has been found
        if current_v > opt_v:
            # Update optimal value and solution
            opt_v = current_v
            for k in range(0, len(sol)):
                opt_sol[k] = sol[k]
    else:
        # Generate candidates
        for k in range(0, 2):
            # Check if recursion tree can be pruned
            # according to (capacity) constraint
            if k * w[i] <= w_left:
                # Update maximum possible value
                new_max_v = max_v - (1 - k) * v[i]
                # Check if recursion tree can be pruned
                # according to optimal value
                if new_max_v > opt_v:
                    # Expand partial solution
                    sol[i] = k
                    # Update remaining capacity
                    new_w_left = w_left - k * w[i]
                    new_current_v = current_v + k * v[i]
                    # Try to expand partial solution
                    opt_v = knapsack_0_1_bnb(i + 1, new_w_left,
                        new_current_v,
                        new_max_v, sol,
                        opt_sol, opt_v,
                        w, v, C)
    # return value of optimal solution found so far
    return opt_v





## 列表 12.15 与 0-1 背包问题相关的分支定界算法的辅助代码。

```
def knapsack_0_1_branch_and_bound_wrapper(w, v, C):
    sol = [0] * (len(w))
    opt_sol = [0] * (len(w))
    total_v = knapsack_0_1_bnb(0, C, 0, sum(v), sol,
                               opt_sol, -1, w, v, C)
    print_knapsack_solution(opt_sol, w, v, C, total_v)

w = [3, 6, 9, 5] # List of object weights
v = [7, 2, 10, 4] # List of object values
C = 15 # Weight capacity of the knapsack
knapsack_0_1_branch_and_bound_wrapper(w, v, C)
```

请注意，它在包装器方法中被初始化为所有对象值的总和。在递归情况下，在确保带有新候选项的部分解是有效的（在第 17 行）之后，该方法在第 20 行计算边界 new_max_v 的新值。请注意，当 k = 0 时，新边界会减少 v_i，而当 k = 1 时，它保持不变。随后，该方法使用另一个 if 语句来检查是否可以根据新边界和先前调用中计算出的解的最优值来剪枝（第 24 行）。其余代码与回溯算法类似。最后，列表 12.15 包含一个关联的包装器方法，定义问题的一个实例（通过 w、v 和 C），并求解它。

## 12.8 练习

### 练习 12.1

构建生成元素子集的算法有多种方法。第 12.2.1 节中描述的方法基于二叉递归树。本练习的目标是实现替代过程，这些过程也会打印列表中 n 个项目的所有子集。然而，它们必须在图 12.17 所示的递归树的每个节点生成一个子集。请注意，正好有 2^n 个节点，标签 0、1 和 2 表示初始输入列表 [a, b, c] 中元素的索引。此外，部分解将包含这些索引，而不是使用二进制列表来指示子集中项目的存在。例如，列表 [0, 2]

![](img/b600ed831cda07dfedb629b85747f559_438_0.png)

图 12.17 生成三个项目所有子集的算法的替代递归树。

![](img/b600ed831cda07dfedb629b85747f559_438_1.png)

图 12.18 四个车拼图的一个解。

### 练习 12.2

实现一个回溯算法，打印 n 车拼图的所有解。它与 n 后拼图类似，但使用车而不是后。由于车只能垂直和水平移动，两个（或更多）车不能出现在同一行或同一列。然而，多个车可以出现在同一条对角线上。图 12.18 显示了该拼图的一个解。

### 练习 12.3

实现一个回溯函数，计算数独谜题的有效解的数量，该数独谜题可能没有良好定义（即，它可能有 0 个、1 个或多个解）。

![](img/b600ed831cda07dfedb629b85747f559_439_0.png)

图 12.19 一个 3 x 3 幻方。

![](img/b600ed831cda07dfedb629b85747f559_439_1.png)

图 12.20 国际象棋马的移动。

### 练习 12.4

幻方是一个由前 \(n^2\) 个正整数组成的 \(n \times n\) 网格，其中每行、每列和每条对角线上的元素之和相等。这个特定的和称为“魔术常数”，对于一般的 \(n\)，它是 \(n(n^2 + 1)/2\)。图 12.19 显示了一个 \(3 \times 3\) 幻方的示例，其中魔术常数为 15。设计一个回溯算法，打印每个可能的 \(3 \times 3\) 幻方。注意：不需要实现一个为一般 \(n\) 查找幻方的方法。在计算较大 \(n\) 值的幻方时，我们可能会遇到什么问题？

### 练习 12.5

马可以按照 _L_ 形模式从一个方格跳到另一个方格，如图 12.20(a) 所示，其中 (b) 显示了一组四步的移动序列。“骑士巡游”问题是确定骑士在 \(n \times n\) 棋盘上的一系列移动序列，起始位置为

![](img/b600ed831cda07dfedb629b85747f559_440_0.png)

图 12.21 旅行商问题的一个实例及其解。

一个特定的方格，使得它只访问每个方格一次。实现一个提供一个骑士巡游的回溯算法，并对 n = 5 和 n = 6 进行测试。除了 n 之外，该方法将接收棋盘上初始方格的坐标。最后，不需要搜索一个“封闭”的巡游，该巡游结束于距初始方格一步之遥的方格。

### 练习 12.6

“旅行商问题”是一个经典的离散优化问题。给定 n 个城市，目标是找到一条最短路径，访问每个城市恰好一次并返回起始城市。图 12.21 显示了 10 个城市的最短路径。实现一个解决该问题的回溯算法。假设城市的位置在一个文本文件中指定，其中每一行包含城市在二维地图上的 x 和 y 坐标。该文件可以使用 NumPy 包中的 loadtxt 方法读取。起始城市将是文件第一行中指定的城市。此外，考虑城市之间的欧几里得距离（旅行商沿直线从一个城市到另一个城市）。例如，可以使用 SciPy 包中的 dist 方法来计算这些距离。特别是，递归回溯方法应该接收城市之间的距离矩阵（使用此距离矩阵时不需要它们的位置）。最后，对 n <= 10 进行代码测试。

### 练习 12.7

以下问题称为“拔河”。给定一个非空的 n 个数字的集合，其中 n 是偶数，目标是将其分成两个 n/2 元素的子集，以最小化每个子集中数字之和的绝对差。例如

![](img/b600ed831cda07dfedb629b85747f559_441_0.png)

图 12.22 拔河问题的两种解表示方式。

，给定集合 {3, 5, 9, 14, 20, 24}，最优的分区方式导致两个子集：{5, 9, 24} 和 {3, 14, 20}。它们元素的和分别为 38 和 37，这些和之间的绝对差为 1。

实现一个基于生成子集的回溯算法来解决这个问题。假设输入集合被编码为列表，解将是一个长度为 n、包含 n/2 个 0 和 n/2 个 1 的二进制列表。0（或 1）的位置将指示特定子集中元素的位置。在示例中，一个解可以是列表 [0, 1, 1, 0, 0, 1]（列表 [1, 0, 0, 1, 1, 0] 将是等价的），表示子集 {5, 9, 24}。

此外，实现一个更高效的策略，其中解是一个长度为 n/2 的列表 s，其元素按递增顺序排列，并对应于特定子集中元素的位置。例如，子集 {5, 9, 24} 将由列表 [1, 2, 5] 表示。图 12.22 显示了表示解的这两种方式。

### 练习 12.8

在第 12.4 节中描述的问题中，目标是打印一组 n 个正整数 S 的每个子集 T，其中 T 的元素之和等于某个整数值 x。设计一个替代的递归函数，它计算（有效的）基数最小（即，元素数量）的子集 T。具体来说，它将在列表中存储最优子集，并返回最优基数。例如，对于 S = {1, 2, 3, 5, 6, 7, 9} 和 x = 13，该方法将存储子集 {6, 7}，并返回值 2。此外，请注意，在这个优化问题中，最优子集可能不是唯一的，但最优基数是唯一的。例如，对于 S = {2, 6, 3, 5} 和 x = 8，{2, 6} 和 {3, 5} 都是最优子集。将部分（和最优）解编码为二进制数字列表，类似于列表 12.7 中的方法。此外，考虑解的有效性和找到的最佳基数来剪枝。最后，编码一个包装器方法


用于计算最优子集，如果存在则将其打印（可能无法找到 S 的子集 T，使其元素之和等于 x）。

# 进一步阅读

## 递归专著

本书对递归进行了广泛的覆盖，包含设计递归算法的基本主题。然而，读者可以在其他参考文献中找到更多方面、示例和实现细节。特别是，以下书籍：

- Jeffrey Soden Rohl. 通过 Pascal 进行递归. 剑桥计算机科学教材. 剑桥大学出版社, 第1版, 1984年8月

该书包含大量通过指针实现的数据结构（链表、树或图）上递归算法的 Pascal 示例。相比之下，本书避免使用指针，因为 Python 中并未显式使用它们。推荐的参考书包含用于生成组合、组成和分区等其他组合实体的回溯算法。最后，它包含一章关于递归消除的内容，提供了关于如何将递归程序转换为等效迭代版本的底层解释。

另一本完全专注于递归的书是：

- Eric S. Roberts. 递归思维. Wiley, 第1版, 1986年1月,

其中包含 Pascal 示例，还有一个更新的版本：

- Eric S. Roberts. 使用 Java 进行递归思维. Wiley, 第1版, 2006年2月,

其中代码使用 Java。本书包含一章关于递归数据类型的内容，以及另一章关于从低层次角度实现递归的内容。

Java 程序员也可以从以下书籍中受益：

- Irena Pevac. 在 Java 中实践递归. CreateSpace 独立出版平台, 第1版, 2016年4月,

其中包含与链表、链式树和图形问题相关的示例。

## 算法设计与分析

本书包含可通过应用分治法或回溯法等算法设计技术解决的问题。有许多优秀的教材分析了更高级的问题，描述了贪心算法或动态规划等其他设计技术，或依赖高级数据结构来构建高效算法。以下书籍列表仅为算法设计（及分析）技术广泛文献中的一个小子集：

- Thomas H. Cormen, Charles E. Leiserson, Ronald L. Rivest, and Clifford Stein. *算法导论*. The MIT Press, 第3版, 2009.
- Robert Sedgewick and Kevin Wayne. *算法*. Addison-Wesley Professional, 第4版, 2011.
- Anany V. Levitin. *算法设计与分析导论*. Addison-Wesley Longman Publishing Co., Inc., 波士顿, 马萨诸塞州, 美国, 第3版, 2012.
- Michael T. Goodrich, Roberto Tamassia, and Michael H. Goldwasser. *Python 中的数据结构与算法*. Wiley Publishing, 第1版, 2013.

更有进取心的读者可以探索面向编程竞赛训练的教材（例如，ACM 国际大学生程序设计竞赛或国际信息学奥林匹克竞赛）。知名参考书包括：

- Steven S. Skiena and Miguel Revilla. *编程挑战：编程竞赛训练手册*. Springer-Verlag New York, Inc., 塞考克斯, 新泽西州, 美国, 2003.
- Steven S. Skiena. *算法设计手册*. Springer Publishing Company, Incorporated, 第2版, 2008.

其他教材专注于算法分析，例如：

- Jeffrey J. McConnell. *算法分析：主动学习方法*. Jones and Bartlett Publishers, Inc., 美国, 第1版, 2001.

其中，

- Robert Sedgewick and Philippe Flajolet. *算法分析导论*. Addison-Wesley Professional, 第2版, 2013.

该书要先进得多，作者在 coursera.org 提供的大规模开放在线课程中使用了它。同样，此及其他在线学习平台提供优秀的算法课程。

## 函数式编程

递归在函数式编程中无处不在。因此，程序员应掌握本书内容，才能胜任这种编程范式。流行的参考书包括：

- Harold Abelson and Gerald J. Sussman. 计算机程序的构造和解释. MIT Press, 剑桥, 马萨诸塞州, 美国, 第2版, 1996.
- Richard Bird. 使用 Haskell 进行函数式编程导论. Prentice Hall Europe, 1998年4月.
- Martin Odersky, Lex Spoon, and Bill Venners. Scala 编程：全面逐步指南. Artima Incorporation, 美国, 第1版, 2008.

Odersky 等人的书也用于在 coursera.org 提供的一门强烈推荐的课程中。

## Python

假设本书读者具备一定的编程经验。以下流行教材对有兴趣了解更多 Python 特性、查找实现细节，或开发书中示例的替代和/或更高效递归变体的读者可能有所帮助：

- Mark Pilgrim. 深入 Python 3. Apress, 伯克利, 加利福尼亚州, 美国, 2009.
- Mark Summerfield. Python 3 编程：Python 语言完全介绍. Addison-Wesley Professional, 第2版, 2009.
- Mark Lutz. Python 学习. O'Reilly, 第5版, 2013.

## 递归教学与学习研究

本书融合了若干源自递归教学与学习研究的思想。特别是，它侧重于问题分解和归纳的声明式抽象层面，而非关注计算模型（例如，跟踪心智模型）或迭代/命令式思维。例如，以下文献中提出了这一建议：

- D. Ginat and E. Shifroni. 在过程式环境中教授递归——我们应多大程度上强调计算模型？SIGCSE Bull., 31(1):127–131, 1999.
- R. Sooriamurthi. 理解递归中的问题及建议解决方案. SIGCSE Bull., 33(3):25–28, 2001.

第2章中使用的图表和方法论（模板与 Sooriamurthi 论文中的类似）的引入，正是为了专注于声明式思维。此外，本书的结构也体现了这一目标。跟踪、递归树、程序堆栈，以及迭代与尾递归之间的关系等元素，直到第10章和第11章才会引入。

本书还包含我通过函数泛化来处理教授互递归以及尾（和嵌套）递归的文章中的示例：

- M. Rubio-Sánchez, J. Urquiza-Fuentes, and C. Pareja-Flores. 互递归温和介绍. SIGCSE Bull., 40(3):235–239, 2008.
- Manuel Rubio-Sánchez. 通过泛化进行尾递归编程. 在《第十五届计算机科学教育创新与技术会议论文集》, ITiCSE '10, 第98–102页. ACM, 2010.

最后，关于递归教学与学习研究有丰富的文献。以下最近的综述包含与该主题相关的数百条参考文献：

- Christian Rinderknecht. 递归编程教学与学习调查. Informatics in Education, 13(1):87–119, 2014.
- Renée McCauley, Scott Grissom, Sue Fitzgerald, and Laurie Murphy. 递归编程教学与学习：研究文献综述. Computer Science Education, 25(1):37–66, 2015.

# 索引

- 累加器变量, 337, 347, 374
- 阿克曼函数, 342, 351
- 激活记录, 306
- 激活树, 300, 327, 334, 351
- 活动帧, 306
- 活动子程序, 306
- 加法, 见 求和
- 算法, 8
- 二分法, 157, 336
- 广度优先搜索, 313
- 暴力法, 353
- 深度优先搜索, 213, 313, 316
- 欧几里得算法, 164, 300
- Hoare 分区, 148, 150, 179
- Horner 法则, 124
- 原地, 179
- 卡拉图巴算法, 183, 203
- 牛顿法, 169
- 非原地, 179
- 搜索
- 二分查找, 142, 160, 168
- 线性查找, 139
- 快速选择, 148, 155
- 排序, 172, 173
- 计数排序, 167, 174
- 插入排序, 132
- 归并排序, 174
- 快速排序, 148, 177
- 选择排序, 121
- Strassen 算法, 190, 204
- 字母表, 273
- 等差数列, 62
- 渐近记号, 73, 76
- 大 O 表示法, 73
- 大 Omega 表示法, 75
- 大 Theta 表示法, 75
- 回溯法, 353
- 模板, 353
- 回代法, 见 展开法
- 基, 115
- 基例, 4, 34, 295
- 误解, 24, 35, 295
- 缺失, 36, 52
- 冗余, 35, 132
- 基变换, 117, 340, 348
- 篮球, 251
- 二项式系数, 58, 131, 226, 242, 245, 331
- 位, 115, 131, 183, 251
- 分支定界法, 388, 393
- 计算器, 273
- 调用栈, 306
- 候选者, 354, 361, 380, 384
- 卡塔兰数, 248, 251
- 上取整, 66, 80
- 特征多项式, 90
- 组合, 240
- 组合数学, 235
- 编译器, 273
- 完整解, 354





- 计算复杂度, 70

- 计算问题, 7

- 约束满足问题, 353

- 控制
  - 流, 292
  - 栈, 306

- 计数问题, 235

- 数据结构, 6
  - FIFO, 305
  - LIFO, 305
  - 列表, 6, 17
  - 队列, 305, 313
  - 栈, 305, 313, 316
  - 树, 6

- 调试, 26, 52, 295, 327-330, 337, 362

- 声明式编程, 25, 26

- 依赖图, 322, 331

- 出队, 306

- 后代, 7, 29

- 差分方程, 89

- 数字根, 343

- 数字, 5, 47, 118, 131, 132, 134, 167, 203

- 离散状态空间, 354

- 分治法, 28, 51, 84, 133, 171

- 多米诺骨牌, 251

- 点积, 68

- 德罗斯特效应, 3

- 动态规划, 217, 322

- 效率, 参见计算复杂度

- 入队, 306

- 执行时间, 70

- 穷举搜索, 353, 355

- 展开法, 80
  - 误解, 83

- 表达式, 274, 279, 282
  - 带括号的, 279, 287

- 因子, 279, 286

- 阶乘, 4, 35, 238, 337

- 斐波那契
  - 函数, 4, 11, 17, 27-29, 244, 260, 265, 268, 288, 300, 318, 351
  - 数, 4, 250, 258, 288, 323
  - 序列, 4

- 文件系统, 313

- 向下取整, 66, 80

- 形式
  - 文法, 273, 279
  - 语言, 273

- 分形, 220, 224, 230, 233
  - 柯赫, 330

- 函数泛化, 344

- 函数式编程, 25

- 差分方程的一般方法, 89

- 一般性, 36

- 等比级数, 63

- 语法, 参见形式文法

- 最大公约数, 164

- Guido van Rossum, 337

- 堆, 312

- 希尔伯特曲线, 233

- 命令式编程, 25, 341

- 归纳, 20, 41
  - 假设, 21
  - 证明, 20

- 中序, 216

- 迭代, 25, 333, 337
  - 方法, 参见展开法

- 背包, 388

- 骑士巡游, 399

- 柯赫
  - 曲线, 220
  - 雪花, 220

- 极限, 59

- 列表, 132, 167, 168, 203, 350
  - 头, 30
  - 尾, 30

- 对数, 58, 76

- 魔方阵, 399

- 多数元素, 180

- 曼哈顿路径, 244

- 主定理, 84, 176, 304

- Matplotlib, 193, 223, 382

- 矩阵, 67, 129
  - 分块, 40
  - 乘积, 69, 186, 190, 204
  - 旋转, 69, 223
  - 对称, 69
  - 转置, 203

- 套娃, 3

- 迷宫, 377

- McCarthy 91 函数, 342

- 记忆化, 219, 317, 331, 332

- 心智模型, 41, 291

- 方法论, 参见递归设计模板

- 莫里斯遍历, 205

- 多人游戏, 255, 288

- 乘法, 参见乘法原理, 239

- N皇后问题, 354, 368

- N车问题, 398

- NumPy, 129, 208, 223

- 最优解, 388, 392

- 优化问题, 217, 353, 388, 393, 400, 401

- 增长阶, 71, 76

- 重叠子问题, 219, 317

- 回文, 120, 217, 230, 320, 322

- 奇偶性, 52, 129, 254

- 部分解, 354

- 部分填充数组, 18

- 分区方案, 148, 155

- 帕斯卡三角形, 125, 131

- 被动流, 295

- 排列, 236, 364, 369
  - 带重复的排列, 245

- 陷阱, 36, 37, 52

- 多边形, 245

- 多项式, 167, 203

- 弹出, 305

- 后序, 216, 299

- 幂, 58, 106, 129, 240, 350

- 前置条件, 16

- 前序, 216, 299, 357

- 问题, 37
  - 分解, 5, 7, 37, 171
  - 实例, 5, 8
  - 规模, 5, 32, 110, 171

- 过程, 47

- 乘积, 65, 130, 183, 203

- 产生式, 273, 279

- 程序栈, 26, 306, 308-310

- 编程范式, 25

- 压入, 305

- 金字塔, 43, 63, 248, 252

- 兔子数量, 256, 258

- 埕, 参见基数

- 递推关系, 57, 76
  - 齐次, 90
  - 非齐次, 94

- 递归, 参见递归
  - 深度, 36, 312
  - 无限递归, 14, 36, 52, 53, 312
  - 递归树, 297, 326, 356, 359, 364
    - 高度, 303, 310
    - 剪枝, 358, 374, 393

- 递归
  - 调用, 14
  - 情况, 4, 37, 41
  - 递归下降解析器, 274, 282
  - 设计图, 37, 41
  - 模板, 31
  - 信仰飞跃, 22
  - 类型, 27
    - 二元, 28
    - 最终, 133
    - 间接, 28, 253
    - 线性, 27, 105, 133, 300
    - 多重, 28, 171, 205
    - 互递, 28, 253
    - 嵌套, 29, 342
    - 尾, 27, 300, 333, 337

- 电阻, 127

- 返回地址, 306

- 罗马花椰菜, 1

- 求根, 157, 169

- 尺子, 227

- 可扩展性, 336

- 短路求值, 135, 137

- 西尔宾斯基
  - 地毯, 224
  - 三角形, 3, 230

- 天际线, 196

- Spin-out® 脑筋急转弯, 289

- 栈
  - 帧, 306, 308, 310, 335
  - 溢出, 26, 312, 336
  - 跟踪, 309

- 爬楼梯, 242

- 字符串, 119, 120, 136, 276

- 子列表, 13, 230

- 子问题, 5, 8, 37
  - 图, 322

- 子序列, 13, 217, 230, 332

- 子集, 359, 372, 388, 397

- 子串, 217, 320

- 数独, 384, 398

- 求和, 4, 11, 12, 14, 19, 42, 60, 113, 130, 350
  - 部分和, 62

- 沼泽遍历, 205, 226

- 项, 279, 281, 284, 285

- 测试, 52

- 标记, 273, 274, 279

- 汉诺塔, 209
  - 循环, 268, 288
  - 变体, 229, 268, 288

- 回溯模块, 309

- 转置, 68, 203

- 旅行商问题, 400

- 树, 313
  - 二叉树, 251, 304, 359, 389
  - 二叉搜索树, 143, 215, 326
  - 方法, 304
  - 遍历, 213

- 三角剖分, 245

- 三角学, 66

- 直角三块板铺砌, 192

- 拔河, 400

- 重复排列, 239, 250

- 向量, 68, 221

- 元音, 131

- 水处理厂, 263

- 砍木头人问题, 158, 350

- 最坏情况, 75
