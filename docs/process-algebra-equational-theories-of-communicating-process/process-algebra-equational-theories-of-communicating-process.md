# 进程代数：通信进程的等式理论








本页故意留空




J. C. M. BAETEN 是荷兰埃因霍温理工大学计算机科学系形式方法教授。

T. BASTEN 是荷兰埃因霍温理工大学电气工程学院计算模型教授，以及埃因霍温嵌入式系统研究所的研究员。

M. A. RENIERS 是荷兰埃因霍温理工大学计算机科学系助理教授。










由剑桥大学出版社纽约分社在美国出版
www.cambridge.org








## 前言

托尼·霍尔  
英国剑桥，2009年2月

代数是数学所有分支中最简单的一种。在学习数值计算和算术之后，代数是第一门向学生介绍数学抽象的普遍性和威力，并让他们通过符号推理体验数学证明滋味的学校科目。只需要最简单的推理原则：以等量代等量。（即使计算机现在也相当擅长这一点。）尽管如此，寻找代数证明仍然为人类数学家提供了一个引人入胜的谜题，并产生出简洁惊人、优雅宜人的结果。

对代数进行更系统的研究，提供了一棵统一许多其他数学分支研究的家谱。它识别出一整个分支子家族共有的基本数学公理。从这些公理证明出的基本定理，在所有共享这些公理的数学分支中都成立。在树的每个分叉点，分支之间的差异通过它们在一对互相矛盾的公理之间的选择而被简洁地突出。因此，代数在沿分支推进时是累积的，在分叉点是模块化的。

许多计算机程序员感到惊讶的是，计算机程序——尽管其结构和行为复杂程度天文数字——却像学校里的简单数字一样，适合代数公理的约束。事实上，代数从小到大都能很好地扩展。它适用于并行演进系统的大规模行为；也支撑着对代码单个指令的微小细节进行操作。在最高层次，代数推理为将完整系统的结构与可用硬件配置相匹配的程序变换提供了基本依据；在最低层次，它为优化程序代码以充分发挥处理器指令集的潜力提供了理由。

本书利用代数的力量来探索并发程序的属性，特别是那些控制分布式系统行为、通过识别信道与邻居通信的程序。它从树的基础最简单的理论开始，并以模块化的方式逐渐扩展它们，通过额外的公理来处理顺序编程和并发，以及通信和赋值。在后面的章节中，它利用代数的模块化来描述优先级、概率和移动性。

本书的技术方法植根于计算机科学。它强调基于代数中使用的算子语法的项模型，并通过将项作为程序执行来证明公理的合理性。其最高成就是利用代数的统一力量，涵盖了多种为不同目的在20年前发展起来的历史理论。早些时候，这些理论被认为是无法调和的竞争对手；但由于本书作者及其他人的研究，这些竞争对手现在被视为亲密的家族成员，每个都完美适应其设计所针对的特定问题范围。

罗宾·米尔纳  
英国剑桥，2009年2月

如今，许多仍被称为“计算”的事物涉及复合系统的行为，其成员不断与环境交互。更好的词是“信息学”，因为我们关注的不仅仅是计算，而是相互交互或相互告知的自主代理。这种交互性打破了仍主导许多编程语言的顺序计算的界限。它是否拥有像顺序计算理论那样坚实完备的理论？还没有，但我们正在接近。

什么是信息过程？答案必须涉及顺序计算中不存在的现象。例如，一个具有许多交互组件的信息系统能否实现确定性行为？如果能，那是一种特例；非确定性是常态，而非例外。基于时间不确定性的概率分布是否取代了确定性？同样，这些组件究竟如何交互；它们是像电子邮件一样互相发送消息，以便在方便时接收？还是每次交互都是一种同步握手？

在过去几十年中，许多交互行为模型被提出。本书是25年来代数方法经验的结晶，其中构成信息系统的构造器由其代数特性来表征。这些特性是时间上的，就像顺序进程是时间上的一样；它们也是空间上的，描述代理如何互连。而两者的结合是复杂的。

作者们提炼出了这种结构的原始元素。在这样做时，他们应用了严格的数学标准。例如，一组进程构造器的动态特性在多大程度上可以由一组代数公理可靠地或完全地反映？又，作者的演算 ACP（通信进程代数）在多大程度上可以与其他主要演算协调，尤其是 Hoare 的 CSP（通信顺序进程）和 Milner 的 CCS（通信进程演算）？对这些问题的考虑使本书具有坚实且值得赏识的结构。特别是，它揭示了所谓自动机理论（在过去约50年中一直如此称呼）的一个缺陷：该理论从未认真尝试建模两个自动机可能如何交互。

因此，本书可能看起来主要是关于进程理论研究前沿的述论。它远不止于此，我希望课程设计者会注意到：表述清晰谨慎，并辅以练习，以至于其中许多部分可以作为大学课程（包括本科和研究生）的基础。如果在这样的课程中让学生接触仍在发展的理论，那么他们就能分享这种进步的兴奋。

扬·伯格斯特拉  
荷兰阿姆斯特丹，2009年2月

关于进程代数的这本书，比近20年前由约斯·巴埃滕和彼得·韦兰撰写的前作有所改进，内容更全面，并提供了更多的数学细节。此外，ACP 的语法已扩展了一个表示终止的常量 I。这一修改不仅使语法更具表达性，还便于在单一框架内对 CCS、CSP 以及 ACP 的关键方面进行统一重构。

在将空进程（\(\epsilon\)）重命名为 1，将非活动进程（\(\delta\)）重命名为 0 之后，公理系统 ACP 被重新设计为 BCP。这一变化既在实践上合理，又在概念上令人信服。通过使用不同的缩写而不是 ACP，后者仍可用于引用其原始含义，这既有用又一致。

奇怪的是，这些记号变化可能同时被视为微不足道且重要。就定理和证明而言，或就案例而言


研究、协议形式化和验证工具的设计，记号的具体细节实际上并无实质区别。但通过提供一种相当明确且毫不妥协的类型脚本，对可称为记号框架的“非功能特性”产生了重大影响。我毫不怀疑这些非功能特性是积极的，并值得像 Baeten 及其合著者所做的那样被充分利用。不可避免地，记号的演变产生了视角的变化。例如，虽然空进程仅是 ACP 的一个附加功能，但它却是 BCP 的概念基石。

群论为同一底层结构提供了不同的记号惯例（加法和乘法），同样，本书的格式可以被视为进程代数理论的一种全面且一致的记号惯例。但当同一理论在另一个上下文中使用时，也可以用另一种首选记号来捕捉。

此处提出的进程代数是将进程视为一阶理论族的等式逻辑。每个理论都配备了其 Tarski 语义，使用带有全运算和非空类型的多类型代数。虽然这听起来可能已经相当技术化，甚至对专注的计算机科学家来说可能令人望而却步，但这些是数理逻辑迄今发展出的最稳定、最明确的语义原则。在为进程代数发展公理时，作者们并未出于任何临时理由偏离这条道路。因此，逻辑元理论（由一阶等式逻辑及其模型论构成）与关于进程理论这一主题的众多设计决策之间存在着非常清晰的分界。贯穿这项工作的一个突出方法论原则是，关于各种进程形式化的设计决策的重要分支，可以以一种可比于数学中环论发展的方式变得系统化。除了使用一阶逻辑之外，大多数公理的等式形式允许系统地利用项重写的技术结果。这本身并非进程理论的问题，但在整本书中证明是有帮助的。

有人可能会问，为什么进程代数应被视为计算机科学的一个主题，而不仅仅是应用数学。虽然进程理论的某些部分现在正朝着系统生物学的方向发展，但本书涵盖的进程代数迟早可能会出现在物理学中。量子进程代数在此未被涵盖，但各种形式已经存在，这种发展很可能在未来多年继续下去。

就像其前身多年来一直如此，本书无疑将作为进程理论研究的参考著作非常有用。

## 本书讲什么？

本书为进程代数设定了标准。它汇集了当前使用的大多数进程代数的相关结果，并在统一的框架和记号中呈现它们。它涉及基本理论的重要扩展，如计时、数据参数、概率和移动性。它系统地呈现了一套日益富有表现力的代数层次结构，每次都证明主要属性。

对于计算机科学的研究人员和研究生，本书将作为参考书，提供迄今所知的完整概述，并在适当的地方引用进一步的文献。

熟悉 CCS（通信计算演算）的人会将最小进程理论 MPT 视为基本 CCS，其中添加了一个表示成功终止的常数，使顺序组合成为基本运算符，然后会发现一个更一般的并行组合运算符。熟悉 ACP（通信进程代数）的人会看到终止被明确化，导致用动作前缀替换动作常数，但会认出许多其他东西。CCS 和 ACP 的递归方法都得到了解释和整合。熟悉 CSP（通信顺序进程）的人将不得不应对更多变化，但会看到内部选择和外部选择以及并行组合的熟悉运算符在当前环境中得到解释。

本书是另一本书（Baeten & Weijland, 1990）的全面修订。此外，由于统一主题变得更加重要，它也可以被视为（Milner, 1989）和（Hoare, 1985）的继任者。

进程代数已成为并行和分布式软件系统规范与验证中广泛接受和使用的技术。可以在提供的语法中指定系统，并可以使用公理来验证组合系统具有所需的外部行为。例如，文本中完全指定和验证了几个协议：交替位通信协议和 Fischer 的互斥协议。本书解释了如何为任何给定的并行或分布式系统开展此类任务。不过，随着系统变大，使用例如 mCRL2 工具集等工具支持在这项工作中将变得必要。

尽管本书篇幅广泛，但进程代数的某些方面未被涵盖。首先，与逻辑的关系（在讨论需求满足时很重要）未被涉及（除在第 10 章中简要提及）。此内容被省略是因为它不直接涉及代数处理，并且会使书籍过于庞大。对该主题感兴趣的读者可参阅（Bradfield & Stirling, 2001）。某些扩展（概率、优先级和移动性）仅被简要触及；文中给出了提供更深入处理的文献参考。

## 如何使用本书？

本书可用于教授计算机科学或相关领域高年级本科生或研究生的课程。它包含难度各异的大量练习。此类课程应至少涵盖第 1 至第 8 章，它们共同构成了一种可用于应用的完整理论。从剩余章节中，可以做出不同的选择，因为各章可以独立阅读。该文本也适合自学。

第 1 章介绍了更精确地界定进程代数领域的内容。它还对该领域的发展进行了历史概述。在第 2 章中，探讨了本书其余部分使用的一些概念。材料涉及等式理论、代数和项重写系统。第 3 章涵盖了迁移系统的语义域。解释了双模相似性的概念，并介绍了结构化操作语义的概念，这是将语言中的项分配给迁移系统的一种标准方法。介绍了关于结构化操作语义的一些相关定理，并在本书其余部分为等式理论提供语义时使用。

第 4 章从进程代数开始。介绍了最小进程理论，说明了为等式理论建立一组定律和模型所涉及的基本步骤。然后，考虑了两个基本扩展：首先，带有成功终止常数 1 的扩展；其次，带有投影运算符的扩展。解释了两种扩展之间的差异。作为后续章节的前传，考虑了带有迭代运算符的扩展。通过此运算符，可以定义一些无限进程。

第 5 章专门介绍递归，这是指定非终止进程的主要手段。展示了如何定义此类进程以及如何对它们进行推理。无界栈被视为第一个示例。

第 6 章添加了顺序组合。此外，它还探讨了重命名运算符以及可以阻塞或跳过进程部分的运算符。第 7 章添加了并行组合和通信。缓冲区和包被视为示例。作为更大的示例，介绍了交替位协议的规范。

第 8 章考虑抽象，它使人们能够隐藏系统的一些行为以便关注其余部分。它是验证的核心要素。作为示例，介绍了交替位协议的验证。解释并处理了发散性和公平性的概念。

第 9 章简要介绍了带有显式计时的扩展。Fischer 协议作为示例介绍。第 10 章考虑数据与进程之间的相互作用，同时更仔细地审视状态的概念以及从中可以观察到什么。第 11 章简要介绍了基本理论的一些扩展和变体，即优先级、概率、移动性和不同形式的并行组合。本书以第 12 章结束，该章考虑了除了双模相似语义之外的其他语义及其相互关系。

本书通过网站 www.processalgebra.org 提供支持。该网站包含补充材料，例如选定练习的解答、展示本书内容的幻灯片、额外练习和考试题目、支持代数推理的工具、最新的进程代数参考书目等。邀请讲师、学生和研究人员访问该网站，以充分利用本书。

## 致谢

像这样的书只有在众多个人的贡献和支持下才能完成。作者谨感谢 Luca Aceto、Suzana Andova、Jan Bergstra、Maarten Boodt、Victor Bos、Beverley Clarke、Clare Dennison、Henk Goeman、Jan Friso Groote、Evelien van der Heiden、Leszek Holenderski、Abigail Jones、Hugo Jonker、Gerben de Keijzer、Uzma Khadim、Fabian Kratz、Kim Larsen、Bas Luttik、Jasen Markovski、Soujke Mauw、Kees Middelburg、Mohammad Mousavi、Dennis van Ospelund、Ralph Otten、Alban Ponse、Isabelle Reymen、Maria van Rooijen、Eugen Schindler、Natalia



Sidorova, David Tranah, Pieter Verduin, Jeroen Voeten, Marc Voorhoeve, Peter Weijland, and Tim Willems.

# 1 进程代数

## 1.1 定义

This book is about _process algebra_. The term ‘process algebra’ refers to a loosely defined field of study, but it also has a more precise, technical meaning. The latter is considered first, as a basis to delineate the field of process algebra.

Consider the word ‘process’. It refers to _behavior_ of a _system_. A system is anything showing behavior, in particular the execution of a software system, the actions of a machine, or even the actions of a human being. Behavior is the total of events or actions that a system can perform, the order in which they can be executed and maybe other aspects of this execution such as timing or probabilities. Always, the focus is on certain aspects of behavior, disregarding other aspects, so an abstraction or idealization of the ‘real’ behavior is considered. Rather, it can be said that there is an _observation_ of behavior, and an action is the chosen unit of observation. Usually, the actions are thought to be discrete: occurrence is at some moment in time, and different actions can be distinguished in time. This is why a process is sometimes also called a _discrete event system_.

The term ‘algebra’ refers to the fact that the approach taken to reason about behavior is algebraic and axiomatic. That is, operations on processes are defined, and their equational laws are investigated. In other words, methods and techniques of universal algebra are used (see e.g., (Mac Lane & Birkhoff, 1967)). To allow for a comparison, consider the definition of a _group_ in universal algebra.

**Definition 1.1.1. (Group)** A _group_ is a structure \((G, *, ^{-1}, u)\), with _G_ the universe of elements, binary operator _*_ on _G_, unary operator \(^{-1}\), and constant \(u \in G\). For any \(a, b, c \in G\), the following laws, or axioms, hold:

- \(a * (b * c) = (a * b) * c\);
- $u * a = a = a * u$;
- $a * a^{-1} = a^{-1} * a = u$.

So, a group is any mathematical structure consisting of a single universe of elements, with operators on this universe of elements that satisfy the group axioms. Stated differently, a group is any model of the equational theory of groups. Likewise, it is possible to define operations on the universe of processes. A process algebra is then any mathematical structure satisfying the axioms given for the defined operators, and a process is then an element of the universe of this process algebra. The axioms allow calculations with processes, often referred to as equational reasoning.

Process algebra thus has its roots in universal algebra. The field of study nowadays referred to as process algebra, however, often goes beyond the strict bounds of universal algebra. Sometimes the restriction to a single universe of elements is relaxed and different types of elements, different sorts, are used, and sometimes binding operators are considered. Also this book goes sometimes beyond the bounds of universal algebra.

The simplest model of system behavior is to see behavior as an input/output function. A value or input is given at the beginning of a process, and at some moment there is a (another) value as outcome or output. This behavioral model was used to advantage as the simplest model of the behavior of a computer program in computer science, from the start of the subject in the middle of the twentieth century. It was instrumental in the development of (finite-state) automata theory. In automata theory, a process is modeled as an automaton. An automaton has a number of states and a number of transitions, going from state to state. A transition denotes the execution of an (elementary) action, the basic unit of behavior. Besides, an automaton has an initial state (sometimes more than one) and a number of final states. A behavior is a run, i.e., an execution path of actions that lead from the initial state to a final state. Given this basic behavioral abstraction, an important aspect is when to consider two automata equal, expressed by a notion of equivalence, the semantic equivalence. On an automaton, the basic notion of semantic equivalence is language equivalence: an automaton is characterized by the set of runs, and two automata are equal when they have the same set of runs. An algebra that allows equational reasoning about automata is the algebra of regular expressions (see e.g., (Linz, 2001)).

Later on, the automata model was found to be lacking in certain situations. Basically, what is missing is the notion of interaction: during the execution from initial state to final state, a system may interact with another system. This is needed in order to describe parallel or distributed systems, or so-called reactive systems. When dealing with models of and reasoning about interacting systems, the phrase *concurrency theory* is used. Concurrency theory is the theory of interacting, parallel and/or distributed systems. Process algebra is usually considered to be an approach to concurrency theory, so a process algebra will usually (but not necessarily) have *parallel composition* as a basic operator. In this context, automata are mostly called *transition systems*. The notion of equivalence studied is usually not logical equivalence. Prominent among the equivalences studied is the notion of *bisimilarity*, which considers two transition systems equal if and only if they can mimic each other's behavior in any state they may reach.

Thus, a usable definition of the *field of process algebra* is the field that studies the behavior of parallel or distributed systems by algebraic means. It offers means to describe or *specify* such systems, and thus it has means to talk about parallel composition. Besides this, it can usually also talk about alternative composition (choice between alternatives) and sequential composition (sequencing). Moreover, it is possible to reason about such systems using algebra, i.e., equational reasoning. By means of this equational reasoning, *verification* becomes possible, i.e., it can be established that a system satisfies a certain property. Often, the study of transition systems, ways to define them, and equivalences on them are also considered part of process algebra, even when no equational theory is present.

## 1.2 计算

Systems with distributed or parallel, interacting components abound in modern life: mobile phones, personal computers interacting across networks (like the web), and machines with embedded software interacting with the environment or users are but a few examples. In our mind, or with the use of natural language, it is very difficult to describe these systems exactly, and to keep track of all possible executions. A formalism to describe such systems precisely, allowing reasoning about such systems, is very useful. Process algebra is such a formalism.

It is already very useful to have a formalism to describe, to specify interacting systems, e.g., to have a compact term specifying a communication protocol. It is even more useful to be able to reason about interacting systems, to verify properties of such systems. Such verification is possible on transition systems: there are automated methods, called *model checking* (see e.g., (Clarke et al., 2000)), that traverse all states of a transition system and check that a certain property is true in each state. The drawback is that transition systems grow very large very quickly, often even becoming infinite. For instance, a system having 10 interacting components, each of which has 10 states, has a total number of 10,000,000,000 states. It is said that model-checking techniques suffer from the state-explosion problem. At the other end, reasoning can take place in logic, using a form of deduction. Also here, progress is made, and many theorem-proving tools exist (see e.g., (Bundy, 1999)). The drawback here is that finding a proof needs user assistance, as the general problem is undecidable, and this necessitates a lot of knowledge about the system.

Equational reasoning on the basis of algebraic theory takes the middle ground, in an attempt to combine the strengths of both model checking and theorem proving. Usually, the next step in the procedure is clear. In that sense, it is more rewriting than equational reasoning. Consequently, automation, which is the main strength of model checking, can be done straightforwardly. On the other hand, representations are compact and allow the presence of parameters, so that an infinite set of instances can be verified at the same time, which are strong points of theorem proving.

As an example, Chapter 8 presents a complete verification of a simple communication protocol: it is verified that the external behavior of the protocol coincides with the behavior of a one-place buffer. This is the desired result, because it proves that every message sent arrives at the receiving end.

## 1.3 历史

Process algebra started in the 1970s. At that point, the only part of concurrency theory that existed was the theory of Petri nets, conceived by Petri starting from his thesis in 1962 (Petri, 1962). In 1970, three main styles of formal reasoning about computer programs could be distinguished, focusing on giving semantics (meaning) to programming languages:

- (i) Operational semantics: A computer program is modeled as an execution of an abstract machine. A state of such a machine is a valuation of variables; a transition between states is an elementary program instruction. The pioneer of this field is McCarthy (McCarthy, 1963).

- (ii) Denotational semantics: In a denotational semantics, which is typically more abstract than an operational semantics, computer programs are usually modeled by a function transforming input into output. The most well-known pioneers are Scott and Strachey (Scott & Strachey, 1971).

- (iii) Axiomatic semantics: An axiomatic semantics emphasizes proof methods proving programs correct. Central notions are program assertions, proof triples consisting of precondition, program statement,


## 1.3 历史

后置条件和不变量。先驱是 Floyd (Floyd, 1967) 和 Hoare (Hoare, 1969)。

随后，提出了如何为包含并行组合算子的程序赋予语义的问题。人们发现，使用当时存在的指称语义、操作语义或公理语义方法来做这件事很困难，尽管曾做过几次尝试。（后来，清楚如何将不同类型的语义扩展到并行编程，参见例如 (Owicki & Gries, 1976) 或 (Plotkin, 1976)。）进程代数作为对这一问题的回答而发展起来。

在基于进程代数发展并行程序理论之前，需要进行两次范式转变。首先，需要放弃将行为视为输入/输出函数的观念。输入与输出之间的关系更为复杂，可能涉及非确定性。这是因为进程在输入和输出之间的交互可能会影响结果，从而破坏函数式行为。程序仍可以建模为自动机，但语言等价的概念不再适用。其次，需要克服全局变量的概念。使用全局变量时，建模自动机的状态被给定为程序变量的赋值，也就是说，状态由变量的值决定。并行进程的独立执行使得在任何给定时刻确定全局变量的值变得困难或不可能。事实证明，更简单的做法是让每个进程拥有自己的局部变量，并通过消息传递显式表示信息交换。

### Bekić

最早研究并行程序语义的人之一是 Hans Bekić。他生于 1936 年，1982 年因山难去世。七十年代初，他在奥地利维也纳的 IBM 实验室工作。该实验室在六十年代和七十年代因其在编程语言定义和语义方面的工作而闻名，Bekić 参与其中，致力于 ALGOL 和 PL/I 的指称语义研究。在这项 PL/I 工作的基础上，出现了如何为并行组合提供指称语义的问题。Bekić 在 (Bekić, 1971) 中解决了这一问题。这份内部报告，以及 Bekić 的所有工作，均通过 Cliff Jones 编辑的书籍 (Bekić, 1984) 得以公开。以下评论基于此书。

在 (Bekić, 1971) 中，Bekić 讨论了他所谓的“进程的准并行执行”的语义。从引言中：

我们制定发展进程代数的计划可以被视为一种高层方法：我们有兴趣了解如何从更简单的（仍可能是任意复杂的）进程中组合出复杂进程。

Bekić 使用全局变量，因此状态是变量的赋值，而程序确定一个动作，该动作在给定状态下（非确定性地）要么返回 null（仅当它是终止状态时），要么返回一个基本步骤，给出一个新状态和剩余动作。此外，Bekić 拥有用于选择组合、顺序组合和（准）并行组合的算子。他为准并行组合给出了一个定律，称为两个进程的基本步骤的“未指定合并”。该定律无疑是后来被称为进程代数展开定律的前身。它还明确表明 Bekić 已完成第一次范式转变：合并中的下一步不是确定的，因此将程序视为函数的观念已被抛弃。

总结来说，Bekić 为进程代数的出现贡献了若干基本要素，但他尚未提供一个连贯的全面理论。

### CCS

毫无疑问，进程代数历史上的核心人物是 Robin Milner。A.J.R.G. Milner 生于 1934 年，在 1973 至 1980 年间发展了他的进程理论 CCS（通信系统演算），最终于 1980 年出版了著作 (Milner, 1980)。

Milner 最早关于并行组合语义的出版物是 (Milner, 1973; Milner, 1975)，这些著作在指称语义框架内制定，使用所谓的换能器。他考虑了由非终止程序、副作用和非确定性引起的问题。他使用用于顺序组合、选择组合和并行组合的算子。他将 (Bekić, 1971) 引用为相关工作。

接下来，在 CCS 发展方面，是文章 (Milner, 1979) 和 (Milne & Milner, 1979)。在这项工作中，Milner 引入了带有端口的流图，其中命名端口与其共名端口同步。算子包括并行组合、限制（以防止某些指定动作）和重标记（用于重命名端口）。为这些算子陈述了一些定律。

奠定当今所知大部分 CCS 基础的两篇论文是 (Milner, 1978a) 和 (Milner, 1978b)，它们在概念上基于此工作，但于 1978 年发表。添加了前缀和选择组合算子，并为其提供了定律。同步树被用作模型。前缀 \(\tau\) 作为通信痕迹出现，即名称与其共名同步后剩下的内容。这种剩余通常不可观察，后来，τ 发展成了现在通常称为静默步骤的东西。消息传递范式，即第二次范式转变，是从 (Hoare, 1978) 借用的。交错被引入作为通信系统单个观察者的观察，并陈述了展开定律。顺序组合不是基本算子，而是派生算子，使用通信、抽象和限制。

论文 (Hennessy & Milner, 1980)（与 Matthew Hennessy 合作）制定了基本 CCS，包含两个重要的语义等价关系，即观察等价和强等价，它们是归纳定义的。还引入了所谓的 Hennessy-Milner 逻辑，它为进程等价提供了逻辑特征。随后，出版了书籍 (Milner, 1980)，它如今已成为进程代数的标准参考。历史上第一次，这本书展示了一个完整的进程代数，包含一组方程和一个语义模型。事实上，Milner 在他的著作中到处谈论 _进程演算_，强调计算方面。他将等式定律呈现为关于他所选语义域（转换系统）的真理，而不是将定律视为首要的，并调查它们所具有的模型范围。书籍 (Milner, 1980) 后来在 (Milner, 1989) 中更新。

### CSP

对进程代数发展作出非常重要贡献的是 Tony Hoare。C.A.R. Hoare 生于 1934 年，于 1976 年以技术报告形式发表了他有影响力的论文 (Hoare, 1978)。重要的一步是他完全摒弃了全局变量，并采用消息传递通信范式，从而实现了第二次范式转变。语言 CSP（_通信顺序进程_，在 (Hoare, 1978) 中描述）具有同步通信，并且是一种守护命令语言（基于 (Dijkstra, 1975)）。未提供模型或语义。这篇论文启发 Milner 以同样的方式处理 CCS 中的消息传递。

CSP 的模型在 (Hoare, 1980) 中详细阐述。这是一个基于痕迹理论的模型，即进程可以执行的动作序列。后来，人们发现该模型有所欠缺，例如因为未保留死锁行为。出于此原因，在 (Brookes _等人_, 1984) 中提出了一种基于所谓失败对的新模型，针对的语言当时称为 TCSP（_理论 CSP_）。后来，TCSP 又被称为 CSP。在该语言中，由于与 Milner 采用的等价相比语义区分度较低，并且存在两个选择组合算子，因此可以完全不需要像 τ 这样的静默步骤。书籍 (Hoare, 1985) 对 CSP 提供了良好的概述。




在 CCS 与 CSP 之间，关于选择性组合的本质存在一些争论。有人认为 CCS 的 + 难以理解（体现在关于“米尔纳的天气”的哲学讨论中），而 CSP 提出区分内部非确定性和外部非确定性，使用两个独立的算子；另见 (Hennessy, 1988a).

## 其他进程理论

1980 年左右，并发理论尤其是进程理论是一个充满活力的领域，在全球范围内活动频繁。有关 Petri 网、部分有序迹和时序逻辑等方面的研究。其他进程理论包括迹理论和不变量演算。特别是，有 De Bakker 和 Zucker 的度量方法（De Bakker & Zucker, 1982a; De Bakker & Zucker, 1982b）。它具有进程之间距离的概念：在 n 步之前行为不相异的进程，其距离最多为 2^-n。这使得进程域成为一个可完备的度量空间。递归方程允许指定无界的进程行为。在 De Bakker 和 Zucker 的度量方法中，通过应用 Banach 定点定理，存在一类重要递归方程（即所谓的保护递归方程）的解。这一结果后来影响了进程代数的发展，特别是 ACF 的发展。

## ACP

Jan Bergstra 和 Jan Willem Klop 于 1982 年开始研究 De Bakker 提出的一个问题，即关于非保护递归方程的解可以说些什么。因此，他们撰写了论文 (Bergstra & Klop, 1982)。本文首次使用了“进程代数”一词，其含义与本章第一部分给出的两种含义完全一致。本文定义了一种具有选择性组合、顺序组合和并行组合但不带通信的进程代数。基于投影序列建立了一个模型，即进程由有限项的近似序列给出，并且在这个模型中，确立了所有递归方程（无论是有限的还是非保护的）都有解。该论文经过改编后，后来以 (Bergstra & Klop, 1992) 的形式发表。在 (Bergstra & Klop, 1984a) 中，这种称为 PA（即 Process Algebra）的进程代数扩展了通信，从而产生了理论 ACP，即通信进程代数。关于 ACP 的教材有 (Baeten & Weijland, 1990; Fokkink, 2000)。

### 1.3 历史

将迄今为止最著名的三种进程代数 CCS、CSP 和 ACP 进行比较，可以得出结论：这三种代数都有大量的工作和应用得以实现。从这个意义上说，理论在应用范围方面似乎没有根本差异。从历史上看，CCS 是第一个拥有完整理论的。与其他两种相比，CSP 具有最不具区别性的等式理论。ACP 比其他两种更强调代数方面：存在一套等式理论，配有多种语义模型。此外，ACP 具有最通用的通信方案：在 CCS 中，通信与抽象相结合，CSP 也有一种受限的通信方案。

## 后续发展

CCS、CSP 和 ACP 的发展之后，出现了其他进程代数的发展，例如 SCCS (Milner, 1983)、CIRCAL (Milne, 1983)、MEIJE (Austry & Boudol, 1984) 以及 Hennessy 的进程代数 (Hennessy, 1988a)。此外，许多进程代数还扩展了额外功能，例如计时或概率。本书也讨论了其中一些扩展。

多年来，已经开发出许多进程代数，每种都在不同的可能性中做出了自己的一组选择。读者可能会想知道这是否是一件值得遗憾的事情。在 (Baeten et al., 1991) 中，有人认为这实际上是一件好事，只要不同研究小组之间有良好的信息交流，因为每种不同的进程代数都有其自身的一组优缺点。本书中发展的理论框架是通用的，其含义是其他进程代数中发现的大多数功能都可以在其中定义。在整本书中，都指示了如何实现这一点。

## 关于本书

本书遵循 ACP 方法，强调代数。与 (Bergstra & Klop, 1984a; Baeten & Weijland, 1990) 中阐述的理论的主要区别在于，成功终止几乎从一开始就被整合到理论中。如 (Baeten, 2003) 所阐述，这导致了理论中的一些其他变化。基本理论以类似于 CCS 和 CSP 的前缀算子开始，并在后续章节中添加顺序组合算子，这是 ACP 的基本算子。

本书是对 (Baeten & Weijland, 1990) 的一次完整而彻底的修订。尽管发生了许多变化，但方法和方法论保持不变。文本的某些部分也几乎保持不变。本书在许多地方进行了更新，以反映最新进展，使其成为撰写时进程代数领域最完整、最深入的最新技术水平描述。

## 参考文献备注

本节的历史概述首次出现在 (Baeten, 2005)。

# 预备知识

## 2.1 引言

本章介绍了本书余下部分所需的等式理论、代数和项重写系统相关的基本概念和符号。在整本书中，使用标准数学符号，特别是集合论中的符号。符号 $\mathbf{N} = \{0, 1, 2, \dots\}$ 表示自然数。

## 2.2 等式理论

本书的核心概念是等式理论的概念。等式理论是一个签名（定义一种“语言”）加上在这个签名上的一组方程（基本定律）。本书中的每个进程代数都作为等式理论的模型来呈现，如前一章所述。

### 定义 2.2.1（签名）

签名 $\Sigma$ 是一组带有其 arity 的常量符号和函数符号。

签名中的对象称为常量符号和函数符号。这样做的原因是区分这些纯粹形式的对象与它们旨在代表的“真实”常量和函数。在 2.3 节中，讨论等式理论的解释时，这一点将进一步阐述。请注意，常量符号也可以被视为 arity 为零的函数符号。

### 示例 2.2.2（签名）

例如，考虑由常量符号 0、一元函数符号 s 和二元函数符号 a 和 m 组成的签名 $\Sigma_1$。

### 定义 2.2.3（项）

在签名 \(\Sigma\) 和变量集 \(V\) 上的所有项的集合，记作 \(T(\Sigma, V)\)，是满足以下条件的最小集合：

- (i) \(V\) 中的每个变量都是 \(T(\Sigma, V)\) 中的项；
- (ii) \(\Sigma\) 中的每个常量都是 \(T(\Sigma, V)\) 中的项；
- (iii) 如果 \(f\) 是一个 n-ary 函数符号（\(n \ge 1\)）且 \(t_1, \dots, t_n\) 是 \(T(\Sigma, V)\) 中的项，则 \(f(t_1, \dots, t_n)\) 是 \(T(\Sigma, V)\) 中的项。

在本书中，始终假设有足够多的变量。因此，通常将变量集从记号 \(T(\Sigma, V)\) 中省略，得到记号 \(T(\Sigma)\)，表示签名 \(\Sigma\) 上的所有项。作为简写，签名 \(\Sigma\) 上的项也称为 \(\Sigma\)-项。不包含变量的项称为 _闭_ 或 _基_ 项。签名 \(\Sigma\) 上所有闭项的集合记为 \(\mathcal{C}(\Sigma)\)。为了强调 \(T(\Sigma)\) 中的任意项可能包含变量，它们通常被称为 _开_ 项。项的语法同一性记为 \(\equiv\)。

### 定义 2.2.4（等式理论）

等式理论是一个元组 \((\Sigma, E)\)，其中 \(\Sigma\) 是一个签名，\(E\) 是形式为 \(s = t\) 的方程集，其中 \(s\) 和 \(t\) 是该签名上的项（\(s, t \in T(\Sigma)\)）。等式理论的方程通常称为 _公理_。

### 示例 2.2.5（等式理论）

表 2.1 给出了等式理论 \(T_1 = (\Sigma_1, E_1)\)，其中 \(\Sigma_1\) 是示例 2.2.2 的签名。表 2.1 的第一项列出了签名 \(\Sigma_1\) 中的常量符号和函数符号。表的第二项引入了一些变量并列出了 \(E_1\) 中的方程。在此例中，等式理论的方程包含变量 \(x\) 和 \(y\)。假设变量始终可以与签名的符号区分开来。这些方程已被命名，以便日后引用。细心的读者可能会注意到，这些方程符合周知的 _Peano 算术_ 公理，参见例如 (Van Heijenoort, 1967)；然而，严格来说，签名中的符号和方程仍然没有意义。

等式理论的目的是描述该等式理论签名上的哪些项应被视为相等。如示例等式理论所示，等式理论的方程通常包含变量。在尝试从理论中推导相等性时，允许用任意项替换这些变量。

### 定义 2.2.6（替换）

设 \(\Sigma\) 为一个签名，\(V\) 为一个变量集。一个 _替换_ \(\sigma\) 是从 \(V\) 到 \(T(\Sigma, V)\) 的映射。对于 \(T(\Sigma, V)\) 中的任何项 \(t\)，



| | 常量 $\mathbf{0}$；一元：s；二元：a, m； |
|---|---|
| $x, y$； | |
| $\mathbf{a}(x, \mathbf{0}) = x$ | PA1 |
| $\mathbf{a}(x, s(y)) = s(\mathbf{a}(x, y))$ | PA2 |
| $\mathbf{m}(x, \mathbf{0}) = \mathbf{0}$ | PA3 |
| $\mathbf{m}(x, s(y)) = \mathbf{a}(\mathbf{m}(x, y), x)$ | PA4 |

表 2.1. 等式理论 $T_1 = (\Sigma_1, E_1)$。

$t[\sigma]$ 表示根据 $\sigma$ 对 $t$ 中所有变量进行同时替换后得到的项。即，

- (i) 对于 $V$ 中的每个变量 $x$，$x[\sigma] = \sigma(x)$，
- (ii) 对于 $\Sigma$ 中的每个常量 $c$，$c[\sigma] = c$，且
- (iii) 对于任何 $n$ 元函数符号 $f$ ($n \geq 1$) 和 $T(\Sigma, V)$ 中的项 $t_1, \dots, t_n$，$f(t_1, \dots, t_n)[\sigma]$ 是项 $f(t_1[\sigma], \dots, t_n[\sigma])$。

### 示例 2.2.7（替换）

考虑示例 2.2.2 中签名 $\Sigma_1$ 上的项 $t \equiv \mathbf{a}(\mathbf{m}(x, y), x)$。令 $\sigma_1$ 为将 $x$ 映射到 $s(s(\mathbf{0}))$、将 $y$ 映射到 $\mathbf{0}$ 的替换。则 $t[\sigma_1]$ 是项 $\mathbf{a}(\mathbf{m}(s(s(\mathbf{0})), \mathbf{0}), s(s(\mathbf{0})))$。令 $\sigma_2$ 为将 $x$ 映射到 $s(\sigma(y))$、将 $y$ 映射到 $x$ 的替换；$t[\sigma_2]$ 是项 $\mathbf{a}(\mathbf{m}(s(\sigma(y)), x), s(\sigma(y)))$。

存在一套标准的证明规则集，用于从等式理论中推导等式。这些规则共同定义了可推导性的概念，并被称为等式逻辑规则。

### 定义 2.2.8（可推导性）

设 $T = (\Sigma, E)$ 为等式理论；设 $V$ 为变量集合，且 $s$ 和 $t$ 为 $T(\Sigma, V)$ 中的项。等式 $s = t$ 可从理论 $T$ 推导，记作 $T \vdash s = t$，当且仅当它由以下规则推导得出：

- **（公理规则）** 对于任何等式 $s = t \in E$，
  $T \vdash s = t$；
- **（替换）** 对于任何项 $s, t \in T(\Sigma, V)$ 和任何替换 $\sigma : V \to T(\Sigma, V)$，
  $T \vdash s = t$ 蕴含 $T \vdash s[\sigma] = t[\sigma]$；
- **（自反性）** 对于任何项 $t \in T(\Sigma, V)$，
  $T \vdash t = t$；
- **（对称性）** 对于任何项 $s, t \in T(\Sigma, V)$，
  $T \vdash s = t$ 蕴含 $T \vdash t = s$；
- **（传递性）** 对于任何项 $s, t, u \in T(\Sigma, V)$，
  $T \vdash s = t$ 且 $T \vdash t = u$ 蕴含 $T \vdash s = u$；
- **（上下文规则）** 对于任何 $n$ 元函数符号 $f \in \Sigma$ ($n \ge 1$)、
  $s, t_1, \dots, t_n \in T(\Sigma, V)$ 以及任意自然数 $i$（满足 $1 \le i \le n$），
  $T \vdash t_i = s$ 蕴含
  $T \vdash f(t_1, \dots, t_n) = f(t_1, \dots, t_{i-1}, s, t_{i+1}, \dots, t_n)$。

### 示例 2.2.9（可推导性）

考虑示例 2.2.5 中的等式理论 $T_1 = (\Sigma_1, E_1)$。以下推导表明 $T_1 \vdash \mathbf{a}(s(0), s(0)) = s(s(0))$。令 $\sigma$ 为将 $x$ 映射到 $s(0)$、将 $y$ 映射到 $0$ 的替换。

- 1. $T_1 \vdash \mathbf{a}(x, s(y)) = s(\mathbf{a}(x, y))$（公理 PA2）
- 2. $T_1 \vdash \mathbf{a}(s(0), s(0)) = s(\mathbf{a}(s(0), 0))$（第 1 行：替换 $\sigma$）
- 3. $T_1 \vdash \mathbf{a}(0, x) = x$（公理 PA1）
- 4. $T_1 \vdash \mathbf{a}(s(0), 0) = s(0)$（第 3 行：替换 $\sigma$）
- 5. $T_1 \vdash s(\mathbf{a}(s(0), 0)) = s(s(0))$（第 4 行：上下文规则）
- 6. $T_1 \vdash \mathbf{a}(s(0), s(0)) = s(s(0))$（第 2 行和第 5 行：传递性）

上述推导以线性的逐行方式呈现。然而，如果以树的形式呈现，推导通常更易读。图 2.1 将上述树可视化为所谓的证明树。在此情况下，证明树明确表明最终结果依赖于对基本公理的两次独立初始应用。

![](img/619ff34883e27f18a1edbc94b2635249_31_0.png)

图 2.1. 证明树。

当然，与具体表示无关，以如此详细的层次给出推导并不总是非常实用。在其余部分，推导将以更紧凑的形式给出。例如，上述推导可以简化为：
$T_1 \vdash \mathbf{a}(s(0), s(0)) = s(\mathbf{a}(s(0), 0)) = s(s(0))$。

请注意定义 2.2.3 中引入的语法同一性与可推导性之间的区别。基于可推导性的自反性，语法同一性蕴含可推导性。例如，$s(0) \equiv s(0)$ 且 $T_1 \vdash s(0) = s(0)$。逆命题不成立：$T_1 \vdash \mathbf{a}(0, 0) = 0$ 但 $\mathbf{a}(0, 0) \not\equiv 0$。

归纳证明技术在等式理论的语境中起着重要作用。它们常用于证明理论签名上（封闭）项的性质。表 2.1 中的示例等式理论 \( T_1 = (\Sigma_1, E_1) \) 可用于演示归纳证明技术。所谓基本项的概念在下面给出的示例中起着重要作用。之所以这些项被称为 *基本* 项，原因在后面会变得清晰。

### 定义 2.2.10（基本 \(\Sigma_1\)-项）

考虑示例 2.2.2 中的签名 \(\Sigma_1\)。*基本* \(\Sigma_1\)-项的集合是最小集合 \(\mathcal{B}(\Sigma_1)\)，使得 (i) \( 0 \in \mathcal{B}(\Sigma_1) \) 且 (ii) \( p \in \mathcal{B}(\Sigma_1) \) 蕴含 \( s(p) \in \mathcal{B}(\Sigma_1) \)。

请注意，此定义意味着基本 \(\Sigma_1\)-项的集合恰好包含所有封闭 \(\Sigma_1\)-项，并可写为某个 \( n \in \mathbb{N} \) 的 \( s^n(0) \)，其中

```
\( s^0(0) = 0 \text{ and } s^{n+1}(0) = s(s^n(0)) \quad (\text{for } n \in \mathbb{N}). \)
```

在等式理论语境中常用的第一种归纳证明技术是标准自然归纳。

### 示例 2.2.11（自然归纳）

考虑表 2.1 中等式理论 \( T_1 = (\Sigma_1, E_1) \) 语境下 *基本* \(\Sigma_1\)-项的以下性质。它使用了在 (2.2.1) 中引入的基本项记法。

```
For any \( p, q \in \mathcal{B}(\Sigma_1) \) with \( p = s^m(0) \) and \( q = s^n(0) \), \( T_1 \vdash \mathbf{a}(p, q) = s^{m+n}(0) \).
```

(2.2.2) 的证明通过对基本项 \( q \) 中 *函数符号个数* 进行自然归纳。换句话说，证明对 \( n \) 使用归纳。

- **（基例）** 假设 \( n = 0 \)，这意味着 \( q \equiv 0 \)。由 (2.2.1) 和公理 PA1 可知，对于所有 \( m \in \mathbf{N} \)，很容易得到 \( T_1 \vdash \mathbf{a}(p, q) = \mathbf{a}(s^m(0), s^0(0)) = \mathbf{a}(s^m(0), 0) = s^m(0) = s^{m+0}(0) \)

- **（归纳步骤）** 假设 (2.2.2) 对所有不超过 \( k \) 的 \( n \)（其中 \( k \in \mathbf{N} \)）成立。由 (2.2.1) 和公理 PA2 可知，对于所有 \( m \in \mathbf{N} \)，\( T_1 \vdash \mathbf{a}(p, q) = \mathbf{a}(s^m(0), s^{k+1}(0)) = s(\mathbf{a}(s^m(0), s^k(0))) = s(s^{m+k}(0)) = s^{m+k+1}(0) \)。

由归纳法可知，(2.2.2) 对所有（\( m \) 和）\( n \in \mathbf{N} \) 成立。

可以为签名 \(\Sigma_1\) 中的 **m** 函数符号制定与性质 (2.2.2) 非常相似的性质：

```
For any \( p, q \in \mathcal{B}(\Sigma_1) \) with \( p = s^m(0) \) and \( q = s^n(0) \), \( T_1 \vdash \mathbf{m}(p, q) = s^{mn}(0) \).
```

性质 (2.2.3) 的证明也通过对项 q 的函数符号个数进行归纳；此题留作练习 2.2.4。

另一种重要的归纳证明技术是结构归纳。结构归纳是自然归纳的一种变体，特别适用于证明某个签名上封闭项的性质。

### 定义 2.2.12（结构归纳）

设 \(\Sigma\) 为签名。设 \(P(t)\) 为 \(\Sigma\) 上项的某个性质。如果，

- （基例）对于 \(\Sigma\) 中的任何常量符号 c，P(c)

且

- （归纳步骤）对于 \(\Sigma\) 中的任何 $n$ 元（$n \ge 1$）函数符号 $f$ 和 $C(\Sigma)$ 中的封闭项 $p_1, \dots, p_n$，假设对于所有自然数 $i$（满足 $1 \le i \le n$），$P(p_i)$ 成立，则蕴含 $P(f(p_1, \dots, p_n))$，

则对于任何封闭 \(\Sigma\)-项 \(p\)，\(P(p)\) 成立。

以下示例说明了等式理论语境下的结构归纳。

### 示例 2.2.13（结构归纳与消元）

再次考虑示例 2.2.5 中的等式理论 \(T_1 = (\Sigma_1, E_1)\)。一个有趣的性质是以下所谓的消元性质：任何封闭 \(\Sigma_1\)-项都可以写成定义 2.2.10 中引入的基本 \(\Sigma_1\)-项。由于任何基本项都是作用于 0 常量符号的函数符号的组合，这意味着可以从任何封闭项中消除 a 和 m 函数符号。此时，应当清楚为何定义 2.2.10 中引入的项被称为基本项。

对于 \(C(\Sigma_1)\) 中的任何 \(p\)，存在 \(\mathcal{B}(\Sigma_1)\) 中的某个 \(p_1\)，使得 \(T_1 \vdash p = p_1\)。（2.2.4）

证明对封闭项 \(p\) 的结构使用结构归纳。

- （基例）假设 \(p \equiv 0\)。由于 \(0\) 是基本 \(\Sigma_1\)-项，基例平凡地满足。

- （归纳步骤）
  - (i) 假设 \(p \equiv s(q)，其中 \(q \in C(\Sigma_1)\) 为某个封闭项。由归纳假设，可以假设存在某个基本项 \(q_1 \in \mathcal{B}(\Sigma_1)\)，使得 \(T_1 \vdash q = q_1\)。因此，\(T_1 \vdash p = s(q) = s(q_1)\)。

显然，由于 \(q_1\) 是基本 \(\Sigma_1\)-项，\(s(q_1)\) 也是基本项。





(ii) 假设 \( p \equiv a(q, r) \)，其中 \( q, r \in \mathcal{C}(\Sigma_1) \)。令 \( q_1, r_1 \in \mathcal{B}(\Sigma_1) \) 为基本项，使得 \( T_1 \vdash q = q_1 \) 且 \( T_1 \vdash r = r_1 \)；此外，基于 (2.2.1)，假设 \( m, n \in \mathbf{N} \) 为自然数，使得 \( q_1 = s^m(0) \) 且 \( r_1 = s^n(0) \)。利用示例 2.2.11 中的 (2.2.2)，可得 \( T_1 \vdash p = a(q, r) = a(s^m(0), s^n(0)) = s^{m+n}(0) \)，这是一个基本 \( \Sigma_1 \)-项。

(iii) 假设 \( p \equiv m(q, r) \)，其中 \( q, r \in \mathcal{C}(\Sigma_1) \)。令 \( q_1, r_1 \in \mathcal{B}(\Sigma_1) \) 为基本项，使得 \( T_1 \vdash q = q_1 \) 且 \( T_1 \vdash r = r_1 \)；假设 \( m, n \in \mathbf{N} \) 为自然数，使得 \( q_1 = s^m(0) \) 且 \( r_1 = s^n(0) \)。利用 (2.2.3)，可得 \( T_1 \vdash p = m(q, r) = m(s^m(0), s^n(0)) = s^{mn}(0) \)。

基于定义 2.2.12，现在可以得出结论：属性 (2.2.4) 对所有闭合 \( \Sigma_1 \)-项成立。

将等式理论扩展为包含额外常量和/或函数符号和/或公理，通常是必要的或有用的。

## 定义 2.2.14（等式理论的扩展）
考虑两个等式理论 \( T_1 = (\Sigma_1, E_1) \) 和 \( T_2 = (\Sigma_2, E_2) \)。理论 \( T_2 \) 是理论 \( T_1 \) 的*扩展*，当且仅当 \( \Sigma_2 \) 包含 \( \Sigma_1 \) 且 \( E_2 \) 包含 \( E_1 \)。

## 示例 2.2.15（等式理论的扩展）
表 2.2 描述了示例 2.2.5 中等式理论 \( T_1 \) 的扩展，增加了一个额外的二元函数符号 e。表 2.2 的第一个条目仅说明理论 \( T_2 \) 扩展了理论 \( T_1 \)。表 2.2 的其他两个条目列出了扩展理论签名中的*新*常量和函数符号，本例中只有一个符号，以及新的公理。

| | |
|---|---|
| T2 | |
| T1: | |
| 二元: e; | |
| x, y: | |
| e(x, 0) = s(0) | PA5 |
| e(x, s(y)) = m(e(x, y), x) | PA6 |

表 2.2. 等式理论 \( T_2 = (\Sigma_2, E_2) \)。

通常希望，像示例 2.2.15 中的那样对等式理论进行扩展，满足不影响从原始理论中可推导出哪些等式的性质。请注意，定义 2.2.14（扩展）中对公理的要求已经保证，原始理论中可推导的任何等式在扩展理论中也可推导。然而，添加新公理可能会导致原始语法项之间出现原始公理无法推导的新等式。不在原始语法项之间引入任何新等式的扩展被称为保守扩展。

## 定义 2.2.16（保守扩展）
设 T1 = (Σ1, E1) 和 T2 = (Σ2, E2) 为等式理论。理论 T2 是理论 T1 的保守扩展，当且仅当

- (i) T2 是 T1 的扩展，且
- (ii) 对于所有 Σ1-项 s 和 t，T2 ⊢ s = t 蕴含 T1 ⊢ s = t。

## 命题 2.2.17（保守扩展）
表 2.2 中的等式理论 T2 是表 2.1 中理论 T1 的保守扩展。

命题 2.2.17 的证明推迟到第 3.2 节，其中它自然地源自第 3 章介绍的结果。另一种证明技术是使用项重写，如第 2.4 节所介绍。

定义 2.2.16 要求保留任意开放项之间的等式。这并不总是可行的。有时，只能建立较弱的性质：只能保留闭合（或基）项之间的等式。以下定义对扩展和保守扩展的概念进行了调整。

## 定义 2.2.18（基扩展）
考虑两个等式理论 T1 = (Σ1, E1) 和 T2 = (Σ2, E2)。理论 T2 是理论 T1 的基扩展，当且仅当 Σ2 包含 Σ1 且对于所有闭合 Σ1-项 p 和 q，T1 ⊢ p = q 蕴含 T2 ⊢ p = q。

## 定义 2.2.19（保守基扩展）
设 T1 = (Σ1, E1) 和 T2 = (Σ2, E2) 为等式理论。理论 T2 是理论 T1 的保守基扩展，当且仅当

- (i) T2 是 T1 的基扩展，且
- (ii) 对于所有闭合 Σ1-项 p 和 q，T2 ⊢ p = q 蕴含 T1 ⊢ p = q。

等式理论 T2 的一个有趣性质是，任何闭合 Σ2-项都可以写成一个基本 Σ1-项，如定义 2.2.10 所定义。

## 命题 2.2.20（消去）
考虑表 2.2 中的等式理论 $T_2$。对于任何 $p \in C(\Sigma_2)$，存在一个基本 $\Sigma_1$-项 $p_1 \in B(\Sigma_1)$，使得 $T_2 \vdash p = p_1$。

证明见练习 2.2.5。

像示例 2.2.13 中的 (2.2.4) 和命题 2.2.20 这样的消去性质，通常能大大简化结构归纳证明。要证明示例等式理论 $T_1$ 和 $T_2$ 签名上闭合项的性质，现在只需证明这些性质对基本 $\Sigma_1$-项成立即可。

## 示例 2.2.21（结构归纳与消去）

考虑示例 2.2.15 中的等式理论 $T_2 = (\Sigma_2, E_2)$。闭合 $\Sigma_2$-项的一个有趣性质是关于 $\mathbf{a}$ 符号的以下_交换性_性质。

对于任何闭合项 $p, q \in C(\Sigma_2)$，$T_2 \vdash \mathbf{a}(p, q) = \mathbf{a}(q, p)$。(2.2.5)

考虑用基本 $\Sigma_1$-项表述的 (2.2.5)：

对于任何基本项 $p_1, q_1 \in B(\Sigma_1)$，$T_2 \vdash \mathbf{a}(p_1, q_1) = \mathbf{a}(q_1, p_1)$。(2.2.6)

令 $p$ 和 $q$ 为 $C(\Sigma_2)$ 中的一些闭合项。命题 2.2.20（消去）得出，存在基本项 $p_1, q_1 \in B(\Sigma_1)$，使得 $T_2 \vdash p = p_1$ 且 $T_2 \vdash q = q_1$。

假设可以证明 (2.2.6)，则可得 $T_2 \vdash \mathbf{a}(p, q) = \mathbf{a}(p_1, q_1) = \mathbf{a}(q_1, p_1) = \mathbf{a}(q, p)$，从而证明了 (2.2.5)。

还剩下证明 (2.2.6)。利用性质 (2.2.2) 可以直接证明 (2.2.6)。然而，本示例的目的是展示一种仅通过对基本项结构进行归纳的证明，而不使用通过自然归纳证明的性质 (2.2.2)。请注意，基本项是（通常）严格小于所考虑等式理论签名的签名上的（闭合）项。对于基本 $\Sigma_1$-项，缩减后的签名由常量符号 $\mathbf{0}$ 和函数符号 $\mathbf{s}$ 组成，而 $\Sigma_2$ 的签名包含额外符号 $\mathbf{a}$、$\mathbf{m}$ 和 $\mathbf{e}$。很明显，签名包含的符号越少，归纳证明中需要考虑的情况就越少。

需要以下辅助性质。

对于任何闭合项 $p \in C(\Sigma_2)$，$T_2 \vdash \mathbf{a}(\mathbf{0}, p) = p$ (2.2.7)

对于任何闭合项 \( p, q \in C(\Sigma_2) \)，\( T_2 \vdash \mathbf{a}(p, \mathbf{s}(q)) = \mathbf{s}(\mathbf{a}(p, q)) \)。(2.2.8)

这两个性质都可以使用命题 2.2.20 和对基本项的结构归纳来证明（或使用 (2.2.2)）。由于证明过程直接，因此推迟到练习中。基本项交换性性质的证明如下。令 \( p_1, q_1 \in B(\Sigma_1) \)。证明通过对基本项 \( q_1 \) 的结构进行归纳。

**(基例)** 假设 \( q_1 \equiv 0 \)。利用 (2.2.7)，可得 \( T_2 \vdash a(p_1, 0) = p_1 = a(0, p_1) \)。

**(归纳步)** 假设 \( q_1 \equiv s(q_2) \)，其中 \( q_2 \in B(\Sigma_1) \)。假设所需的交换性性质对项 \( q_2 \) 成立，即假设 \( a(p_1, q_2) = a(q_2, p_1) \)。利用 (2.2.8)，可得 \( T_2 \vdash a(p_1, q_1) = a(p_1, s(q_2)) = s(a(p_1, q_2)) = s(a(q_2, p_1)) = a(q_2, s(p_1)) = a(s(q_2), p_1) = a(q_1, p_1) \)。

通过归纳，可以得出结论：(2.2.6) 对所有基本 \( \Sigma_1 \)-项成立。

在其余部分，为了提高可读性，结构归纳证明中基例和归纳步之间的区别并不总是明确区分。

## 练习

- 2.2.1 考虑示例 2.2.5 中的等式理论 \( T_1 = (\Sigma_1, E_1) \)。为事实 \( T_1 \vdash m(s(0), s(0)) = s(0) \) 给出一棵证明树。

- 2.2.2 再次考虑示例 2.2.5 中的等式理论 \( T_1 \)。\( T_1 \vdash a(s(0), s(0)) = s(0) \) 是否成立？你能通过等式逻辑（参见定义 2.2.8（可推导性））证明你的答案吗？请说明你的理由。

- 2.2.3 考虑以下等式理论：

| | |
|---|---|
| 一元函数: F; | |
| x; | |
| F(F(x)) = x | E1 |
| F(F(F(F(F(x))))) = x | E2 |

证明对于所有（开放）项 \( t \)，Fun \( \vdash F(t) = t \)。

- 2.2.4 证明示例 2.2.11 中的性质 (2.2.3)。(提示：使用自然归纳和示例 2.2.11 中的性质 (2.2.2)。)

- 2.2.5 证明命题 2.2.20。(提示：参见示例 2.2.11 和 2.2.13，以及练习 2.2.4。)





- 2.2.6 使用命题 2.2.20 和对基本项的结构归纳法，证明 (2.2.7) 和 (2.2.8)。(提示：参见示例 2.2.21。)

- 2.2.7 考虑表 2.2 中的等式理论 $T_2$。证明，对于任何开项 s, t \in T(\Sigma_2) 和闭项 p \in C(\Sigma_2)，T2 \vdash \mathbf{a}(s, \langle t, p \rangle) = \mathbf{a}(\langle s, t \rangle, p)。(结合律) (提示：使用命题 2.2.20 和对基本项的结构归纳法。)

- 2.2.8 考虑表 2.2 中的等式理论 $T_2$。证明，对于 C(\Sigma_2) 中的任何闭项 p 和 q，T2 \vdash \mathbf{m}(p, q) = \mathbf{m}(q, p)。(交换律) (提示：参见示例 2.2.21。)

- 2.2.9 再次考虑表 2.2 中的等式理论 $T_2$。证明，对于 C(\Sigma_2) 中的任何 p, q 和 r，T2 \vdash \mathbf{m}(\mathbf{a}(p, q), r) = \mathbf{a}(\mathbf{m}(p, r), \mathbf{m}(q, r))。(右分配律) (提示：使用命题 2.2.20、示例 2.2.21 中的属性 (2.2.5) 和练习 2.2.7。)

## 2.3 代数

迄今为止，等式理论是无意义的。在本节中，将考虑等式理论的意义或语义。等式理论的意义由一个代数给出。

### 定义 2.3.1（代数）
代数 A 由 A 中的元素集合、A 中的常量以及 A 上的函数组成。代数 A 的元素集合 A 称为 A 的宇宙、域或载体集。

### 示例 2.3.2（代数 B）
结构 B = (B, \wedge, \neg, true) 是布尔值 B = {true, false} 的代数，其中 true 是一个常量，\neg 是布尔值上的一元否定函数，\wedge 是布尔值上的二元合取函数。通常，这些函数由真值表定义。

### 示例 2.3.3（代数 N）
结构 N = (N, +, \times, succ, 0) 是自然数 N = {0, 1, 2, ...} 的代数，具有一元后继函数 succ、众所周知的二元函数 + 和 \times 以及常量 0。

注意，本示例中引入的自然数记法与本书中自然数记法一致，只是 \times 函数通常不显式写出。

### 定义 2.3.4（$\Sigma$-代数）
设 $\Sigma$ 为定义 2.2.1 中定义的签名。当存在一个从签名 $\Sigma$ 的符号到代数的常量和函数且尊重参数个数的映射时，代数 $\mathbf{A}$ 称为 $\Sigma$-代数。这样的映射称为*解释*。

### 示例 2.3.5（$\Sigma$-代数）
回顾示例 2.2.2，$\Sigma_1$ 是包含常量 $\mathbf{0}$、一元函数 $\mathsf{s}$ 和二元函数 $\mathbf{a}$ 及 $\mathbf{m}$ 的签名。示例 2.3.3 的代数 $\mathbf{N}$ 是一个 $\Sigma_1$-代数，其解释 $\iota_1$ 定义如下

- $\mathbf{0} \longmapsto 0,$
- $\mathsf{s} \longmapsto \text{succ},$
- $\mathbf{a} \longmapsto +,$ and
- $\mathbf{m} \longmapsto \times.$

还要注意，由以下定义的 $\iota_2$ 也是

- $\mathbf{0} \longmapsto 0,$
- $\mathsf{s} \longmapsto \text{succ},$
- $\mathbf{a} \longmapsto \times,$ and
- $\mathbf{m} \longmapsto +.$

一个满足尊重参数个数要求的解释。

此时，一方面强调常量和函数*符号*与真实常量和函数之间的区别，另一方面也变得清晰。签名仅包含无意义的符号；代数包含真实的常量和函数。签名中的符号通过将其映射到代数中的常量和函数来赋予意义。上述示例表明，通常存在多种可能的映射。

回顾，等式理论由一个签名加上一组方程组成（参见定义 2.2.4）。其思想是通过在代数中解释理论签名上的项来赋予等式理论意义，如上所述。问题在于，任意保留参数个数的解释是否合适。答案是，希望不出所料地，是否定的。额外的要求是，理论中的方程在某种意义上在代数中为真。以下定义精确地捕捉了真理的概念。

### 定义 2.3.6（有效性）
设 $\Sigma$ 为一个签名，$V$ 为一个变量集，$\mathbf{A}$ 为具有域 $\mathbf{A}$ 的 $\Sigma$-代数。设 $\iota$ 为 $\Sigma$ 到 $\mathbf{A}$ 的一个解释。

估价 $\alpha : V \to \mathbf{A}$ 是一个将 $V$ 中的变量映射到代数 $\mathbf{A}$ 域中元素的函数。对于 $T(\Sigma, V)$ 中的任何开项 $t$，$\iota_\alpha(t)$ 是 $\mathbf{A}$ 的一个元素，通过根据 $\iota$ 将 $t$ 中的所有常量和函数符号替换为 $\mathbf{A}$ 中相应的常量和函数，并根据 $\alpha$ 将 $t$ 中的所有变量替换为 $\mathbf{A}$ 中的元素来获得。即，

- (i) 对于 $V$ 中的每个变量 $x$，$\iota_\alpha(x) = \alpha(x)$，
- (ii) 对于 $\Sigma$ 中的每个常量 $c$，$\iota_\alpha(c) = \iota(c)$，且
- (iii) 对于任何 $n$ 元函数符号 $f$ ($n \ge 1$) 和 $T(\Sigma, V)$ 中的项 $t_1, \dots, t_n$，$\iota_\alpha(f(t_1, \dots, t_n))$ 是 $\iota(f)(\iota_\alpha(t_1), \dots, \iota_\alpha(t_n))$。

设 $s$ 和 $t$ 为 $T(\Sigma, V)$ 中的项。方程 $s = t$ 在解释 $\iota$ 下在代数 $\mathbf{A}$ 中有效，记作 $\mathbf{A}, \iota \models s = t$，当且仅当，对于所有估价 $\alpha: V \to A$，$\iota_\alpha(s) = \iota_\alpha(t)$，其中 $=_{\mathbf{A}}$ 是域 $\mathbf{A}$ 上的恒等关系。

通常从上下文中可以清楚某个给定签名到某个给定代数的意图解释是什么；在这种情况下，上述有效性记法中的解释通常被省略。

### 示例 2.3.7（有效性）
考虑示例 2.2.5 中的等式理论 $T_1$、自然数代数 $\mathbf{A} = (\mathbf{N}, +, \times, \text{succ}, 0)$ 以及示例 2.3.5 中给出的解释 $\iota_1$ 和 $\iota_2$。

方程 $a(x, y) = a(y, x)$ 在两种解释下在代数 $\mathbf{A}$ 中均有效：$\mathbf{N}, \iota_1 \models a(x, y) = a(y, x)$ 和 $\mathbf{N}, \iota_2 \models a(x, y) = a(y, x)$，因为对于所有自然数 $m, n \in \mathbf{N}$，$m + n =_{\mathbf{N}} n + m$ 和 $m \times n =_{\mathbf{N}} n \times m$ 均为真。

另一方面，方程 $a(x, 0) = x$（理论的公理 PA1）在解释 $\iota_1$ 下有效，因为对于 $\mathbf{N}$ 中的所有自然数 $n$，$n + 0 =_{\mathbf{N}} n$，但在解释 $\iota_2$ 下无效，因为 $2 \times 0 =_{\mathbf{N}} 0 \neq 2$。

如果在某个解释下理论的所有公理在代数中均有效，则称该代数在该解释下是等式理论的一个模型。

### 定义 2.3.8（模型）
设 $T = (\Sigma, E)$ 为一个等式理论，$\mathbf{A}$ 为一个 $\Sigma$-代数，$\iota$ 为 $\Sigma$ 到 $\mathbf{A}$ 的一个解释。如果且仅当对于 $E$ 中的所有方程 $s = t$，$\mathbf{A}, \iota \models s = t$，则代数 $\mathbf{A}$ 是相对于解释 $\iota$ 的 $T$ 的模型，记作 $\mathbf{A}, \iota \models T$ 或 $\mathbf{A}, \iota \models E$（取决于哪个最方便）。如果 $\mathbf{A}$ 是 $T$ 的模型，也可以说 $T$ 是 $\mathbf{A}$ 的一个健全公理化。

### 命题 2.3.9（健全性）
设 $T = (\Sigma, E)$ 为在某个解释 $\iota$ 下具有模型 $\mathbf{A}$ 的等式理论。对于所有 $\Sigma$-项 $s$ 和 $t$，$T \vdash s = t$ 蕴含 $\mathbf{A}, \iota \models s = t$。

**证明** 该性质可以通过对推导步骤数进行自然归纳来对任意长度的推导进行证明。细节直接从定义 2.2.8（可推导性）和 2.3.6（有效性）得出，因此省略。

### 示例 2.3.10（模型）
再次考虑示例 2.2.5 中的等式理论 $T_1$、自然数代数 $\mathbf{N} = (\mathbf{N}, +, \times, \mathit{succ}, 0)$ 以及示例 2.3.5 中给出的解释 $\iota_1$ 和 $\iota_2$。不难验证 $\mathbf{N}$ 在解释 $\iota_1$ 下是 $T_1$ 的模型。然而，它在解释 $\iota_2$ 下不是 $T_1$ 的模型。示例 2.3.7 表明公理 PA1 在 $\iota_2$ 下无效。

等式理论通常有许多模型。

### 示例 2.3.11（模型）
考虑示例 2.3.2 中布尔代数的以下变体：$\mathbf{B}_1 = (\mathbf{B}, \wedge, \oplus, \neg, \mathit{false})$，其中 $\mathbf{B}$、$\mathit{false}$、$\neg$ 和 $\wedge$ 与示例 2.3.2 中相同，$\oplus$ 是布尔值上的二元*异或*。两个布尔值的异或当且仅当两个值中恰好一个等于 *true* 时评估为 *true*；即，对于 $b_1, b_2 \in \mathbf{B}$，$b_1 \oplus b_2 = \neg(b_1 \wedge b_2) \wedge \neg(\neg b_1 \wedge \neg b_2)$。代数 $\mathbf{B}_1$ 在以下解释下是示例 2.2.5 中等式理论 $T_1$ 的模型：

- $\mathbf{0} \longmapsto \mathit{false},$
- $\mathsf{s} \longmapsto \dots,$
- $\mathbf{a} \longmapsto \dots,$ and
- $\mathbf{m} \longmapsto \dots.$

为了证明 $\mathbf{B}_1$ 是 $T_1$ 的模型，有必要表明公理 PA1 到 PA4 在上述解释下在 $\mathbf{B}_1$ 中有效。可能的技术是真值表或布尔代数。证明留作练习 2.3.1。

也可以通过扩展现有模型来获得理论的模型。向理论模型的域中添加元素会得到理论的另一个模型。例如，这发生在等式理论扩展的上下文中，如定义 2.2.14（扩展）中所介绍。以下推论直接从定义 2.2.14 和 2.3.8（模型）得出。

### 推论 2.3.12（扩展）
设 $T_1$ 和 $T_2$ 为两个等式理论，使得 $T_2$ 是 $T_1$ 的扩展。$T_2$ 的任何模型 $\mathbf{A}$ 也是 $T_1$ 的模型，即，$\mathbf{A} \models T_2$ 蕴含 $\mathbf{A} \models T_1$。

在等式理论 $T = (\Sigma, E)$ 的所有模型中，有一个特殊的模型，称为*初始代数*，它精确地验证所有可从 $E$ 推导出的闭项方程。等式理论的初始代数是所谓的*商代数*的一个示例。要定义商代数的概念，需要一些辅助定义。





### 定义 2.3.13（等价关系）
元素宇宙上的等价关系是一种自反、对称且传递的二元关系。

### 示例 2.3.14（等价关系）
设 $T = (\Sigma, E)$ 为某个等式理论。按定义 2.2.8 定义的可导性是签名 $\Sigma$ 上项的等价关系。

### 定义 2.3.15（等价类）
设 $U$ 为某个元素宇宙，$\sim$ 为 $U$ 上的等价关系。元素的等价类是与该元素等价的所有元素的集合：即，对于任意元素 $u \in U$，$u$ 的等价类（记作 $[u]_\sim$）是集合 $\{v \in U \mid u \sim v\}$。元素 $u$ 被称为该等价类的代表元。

### 定义 2.3.16（同余关系）
设 $\mathbf{A}$ 为元素宇宙为 $A$ 的代数。$A$ 上的二元关系 $\sim$ 是 $A$ 上的同余关系，当且仅当它满足以下要求：

- (i) $\sim$ 是 $\mathbf{A}$ 上的等价关系，且
- (ii) 对于 $\mathbf{A}$ 的每个 $n$ 元（$n \ge 1$）函数 $f$ 以及任意元素 $a_1, \dots, a_n$、$b_1, \dots, b_n \in A$，$a_1 \sim b_1, \dots, a_n \sim b_n$ 蕴含 $f(a_1, \dots, a_n) \sim f(b_1, \dots, b_n)$。

### 示例 2.3.17（同余关系）
设 $T = (\Sigma, E)$ 为某个等式理论。所有 $\Sigma$-项的集合 $T(\Sigma)$ 构成一个代数，其中 $\Sigma$ 的常量符号和函数符号作为其常量和函数（句法同一关系 $\equiv$ 作为恒等关系）。根据定义 2.2.8 中的上下文规则，可导性是该项代数上的同余关系。

非正式地说，定义 2.3.16 指出，给定某个代数上的同余关系后，该代数元素宇宙中元素的等价类可以通过代数的函数构造，而与等价类的代表元无关。这一观察构成了以下定义的基础。

### 定义 2.3.18（商代数）
设 $\mathbf{A}$ 为一个代数，$\sim$ 为 $A$ 上的同余关系。商代数 $A$ 模 $\sim$，记作 $A_{/\sim}$，其宇宙由 $\sim$ 下 $A$ 的等价类组成，并具有以下常量和函数：

- (i) 对于 $A$ 的每个常量 $c$，$[c]_\sim$ 是 $A_{/\sim}$ 的一个常量；
- (ii) 对于 $A$ 的每个 $n$ 元函数 $f$，$f_\sim$ 是 $A_{/\sim}$ 的一个 $n$ 元函数，其中，对于所有 $a_1, \dots, a_n \in A$，$f_\sim([a_1]_\sim, \dots, [a_n]_\sim) = [f(a_1, \dots, a_n)]_\sim$。

商代数的一个重要示例是给定等式理论的初始代数。

### 定义 2.3.19（初始代数）
设 \( T = (\Sigma, E) \) 为一个等式理论。考虑代数 \( C(\Sigma) \)，其定义域为闭 $\Sigma$-项的集合 $C(\Sigma)$，函数和常量为 $\Sigma$ 的常量符号和函数符号。可导性是代数 $C(\Sigma)$ 上的同余关系。$T$ 的初始代数，记作 \( I(\Sigma, E) \)，是 $C(\Sigma)$ 模可导性的商代数。

### 示例 2.3.20（商/初始代数）
等式理论初始代数的定义域中的元素是可导相等的闭项集合。例如，考虑示例 2.2.5 中的等式理论 \( T_1 = (\Sigma_1, E_1) \)。\( I(\Sigma_1, E_1) \) 定义域中元素的示例如下：

- \( [0]_\sim = \{0, a(0, 0), m(0, 0), m(s(0), 0) \dots \} \),
- \( [s(0)]_\sim = \{s(0), a(s(0), 0), m(s(0), s(0)) \dots \} \),
- \( [s(s(0))]_\sim = \{s(s(0)), a(s(s(0), 0), m(s(s(0), s(s(0))) \dots \} \),
- 等等。

图 2.2 可视化了 \( I(\Sigma_1, E_1) \) 的定义域。

![](img/619ff34883e27f18a1edbc94b2635249_43_0.png)

### 图 2.2.
示例 2.3.20 中初始代数的定义域。

等式理论初始代数中的常量是包含该等式理论签名常量符号的等价类。例如，初始代数 \( I(\Sigma_1, E_1) 具有一个常量，即 \( [0]_\sim \)。

初始代数中的函数是通过将等式理论签名中的函数符号提升到可导相等闭项的等价类而获得的。初始代数 \( I(\Sigma_1, E_1) 具有三个函数，一元函数 \( s_\sim \) 和二元函数 \( a_\sim \) 及 \( m_\sim \)，定义如下：对于任意闭 $\Sigma_1$-项 \( p \) 和 \( q \)，\( s_\sim([p]_\sim) = [s(p)]_\sim \)、\( a_\sim([p]_\sim, [q]_\sim) = [a(p, q)]_\sim \) 以及 \( m_\sim([p]_\sim, [q]_\sim) = [m(p, q)]_\sim \)。

### 命题 2.3.21（可靠性）
设 \( T = (\Sigma, E) \) 为一个等式理论。初始代数 \(\mathbf{I}(\Sigma, E)\) 是 \( T \) 的一个模型，其解释将 $\Sigma$ 的任意常量符号 \( c \) 映射到等价类 \( [c]_\sim \)，并将 $\Sigma$ 的任意函数符号 \( f \) 映射到定义 2.3.18（商代数）中定义的相应函数 \( f_\sim \)。

### 证明
该性质直接从定义 2.2.8（可导性）、2.3.8（模型）和 2.3.19（初始代数）得出。详情通过一个具体示例说明。

考虑等式理论 \( T_1 = (\Sigma_1, E_1) \)。根据定义 2.3.8（模型），必须证明在上述解释 \(\iota\) 下，\( E_1 \) 中的所有公理在初始代数 \(\mathbf{I}(\Sigma_1, E_1)\) 中都成立。考虑公理 PA1：\(\mathbf{a}(\mathbf{x}, \mathbf{0}) = x\)。要证明 PA1 成立（参见定义 2.3.6（有效性）），考虑将 \( x \) 映射到等价类 \( [p]_\sim \) 的估价 \(\alpha\)（其中 \( p \) 为某个任意闭 $\Sigma_1$-项）。必须证明 \(\iota_\alpha(\mathbf{a}(\mathbf{x}, \mathbf{0})) = \iota_\alpha(x)\)。

迄今给出的各种定义蕴含 \(\iota_\alpha(\mathbf{a}(\mathbf{x}, \mathbf{0})) = \mathbf{a}([p]_\sim, [\mathbf{0}]_\sim) = [\mathbf{a}(p, \mathbf{0})]_\sim\)，且 \(\iota_\alpha(x) = [p]_\sim\)。根据定义 2.2.8（可导性）中的公理规则和代换规则，可得 \( T_1 \vdash \mathbf{a}(p, \mathbf{0}) = p \)。因此，定义 2.3.19（初始代数）得出 \( [\mathbf{a}(p, \mathbf{0})]_\sim = [p]_\sim \)，从而证明了所需性质。

如前所述，等式理论的初始代数是该理论的一个特别有趣的模型，因为它精确验证了从理论公理可导的所有闭项等式。该性质称为地基完备性。由于等式理论具有进入其初始代数的标准解释（参见命题 2.3.21），出于便利，该解释通常不予明确提及，并在有效性和可靠性的记号中被省略。

### 命题 2.3.22（地基完备性）
设 \( T = (\Sigma, E) \) 为一个等式理论。对于所有闭 $\Sigma$-项 \( p \) 和 \( q \)，\(\mathbf{I}(\Sigma, E) \models p = q\) 蕴含 \( T \vdash p = q \)。

### 证明
该性质来自定义 2.3.6（有效性）和 2.3.19（初始代数）。假设对于闭 $\Sigma$-项 \( p \) 和 \( q \)，\(\mathbf{I}(\Sigma, E) \models p = q\)。则可得 \( [p]_\sim = [q]_\sim \)，这蕴含 \( T \vdash p = q \)。

某理论模型的地基完备性是一个有趣的性质，因为它意味着该模型不会验证任何不可从理论中导出的闭项等式。等式理论的初始代数按定义对该理论是地基完备的。然而，地基完备性不一定局限于等式理论的初始代数；该理论的其他模型也可能满足该性质。

## 定义 2.3.23（地基完备性）

设 \( T = (\Sigma, E) \) 为在某个解释 \( \iota \) 下具有模型 A 的等式理论。如果且仅当对于所有闭 $\Sigma$-项 \( p \) 和 \( q \)，

\( A, \iota \models p = q \implies T \vdash p = q \)。

则称理论 \( T \) 是模型 A 的地基完备公理化。

或者，也可以说模型 A 对理论 \( T \) 是地基完备的。

地基完备性的定义仅限于闭项等式。当然，该性质也可能对任意开项等式成立，在这种情况下，它简称为完备性。

## 定义 2.3.24（完备性）

设 \( T = (\Sigma, E) \) 为在某个解释 \( \iota \) 下具有模型 A 的等式理论。如果且仅当对于所有开 $\Sigma$-项 \( s \) 和 \( t \)，

\( A, \iota \models s = t \implies T \vdash s = t \)。

也可以说模型 A 对理论 \( T \) 是完备的。

不幸的是，一般完备性通常比地基完备性难以实现得多。因此，本书专注于地基完备性。

## 示例 2.3.25（完备性）

考虑示例 2.2.5 中的等式理论 \( T_1 = (\Sigma_1, E_1) \) 及其初始代数 \( I(\Sigma_1, E_1) \)。已经证明初始代数是地基完备的。然而，它对开项不完备。例如，考虑变量 \( x \) 和 \( y \) 的等式 \( a(x, y) = a(y, x) \)。该等式在初始代数中成立，\( I(\Sigma_1, E_1) \models a(x, y) = a(y, x) \)，但不可导；即，\( T_1 \nvdash a(x, y) = a(y, x) \)。前者的证明留作练习 2.3.4。后者可以通过给出一个不验证 \( a(x, y) = a(y, x) \) 的模型来证明；如果存在这样的模型，则根据命题 2.3.9（可靠性），该等式不可导。练习 2.3.5 要求给出一个不验证 \( a(x, y) = a(y, x) \) 的 \( T_1 \) 模型。

地基完备性和完备性的概念指所考虑理论的特定模型。关于完备性概念的最后一点值得注意的是，也可以为等式理论定义一个与模型无关的完备性概念。一个理论被称为 \(\omega\)-完备的，当且仅当它是其



初始代数。虽然此定义指的是一个模型，即初始代数，但它可以被视为与模型无关，因为等理论的初始代数是以标准方式从理论构造的。\(\omega\)-完备性的一个等价表述如下：等理论是 \(\omega\)-完备的，当且仅当当通过替换从中可推导出的所有闭项方程都可推导时，任意开放项的方程也可推导。

\(\omega\)-完备性的属性意味着所有相关方程都完全由可推导性捕获。我们的示例理论 \(T_1\) 不是 \(\omega\)-完备的。这直接从示例 2.3.25 得出，该示例表明它相对于其初始代数不是完备的。尽管 \(\omega\)-完备性属性所暗示的优雅性，但在本书其余部分中不予考虑，因此该定义未正式给出。获得 \(\omega\)-完备性通常并不直接。

到目前为止，示例 2.2.5 的示例理论 \(T_1 = (\Sigma_1, E_1)\) 已给出了三个模型，即示例 2.3.10 的自然数代数、示例 2.3.11 的布尔代数和示例 2.3.20 的初始代数。这就引发了这些模型是否真的不同的问题。

### 定义 2.3.26（代数同构）

设 \(\mathbb{A}_1\) 和 \(\mathbb{A}_2\) 是分别具有定义域 \(\mathbf{A}_1\) 和 \(\mathbf{A}_2\) 的两个代数。代数 \(\mathbb{A}_1\) 和 \(\mathbb{A}_2\) 是 *同构* 的，当且仅当存在一个双射函数 \(\phi : \mathbf{A}_1 \rightarrow \mathbf{A}_2\) 和另一个双射函数 \(\psi\)，该函数将 \(\mathbb{A}_1\) 的常数和函数映射到 \(\mathbb{A}_2\) 的常数和函数上，使得

- (i) 对于 \(\mathbb{A}_1\) 的任何常数 \(c\)，\(\phi(c) = \psi(c)\)，且
- (ii) 对于 \(\mathbb{A}_1\) 的任何 \(n\) 元（\(n \ge 1\)）函数 \(f\) 和任何元素 \(a_1, \dots, a_n \in \mathbf{A}_1\)，\(\phi(f(a_1, \dots, a_n)) = \psi(f)(\phi(a_1), \dots, \phi(a_n))\)。

### 示例 2.3.27（同构）

再次考虑示例 2.2.5 的理论 \(T_1 = (\Sigma_1, E_1)\) 及其模型，即示例 2.3.10 的代数 \(\mathbb{N}\)、示例 2.3.11 的代数 \(\mathbb{B}_1\) 和示例 2.3.20 的初始代数 \(\mathbb{I}(\Sigma_1, E_1)\)。代数 \(\mathbb{N}\) 和 \(\mathbb{I}(\Sigma_1, E_1)\) 是同构的（参见练习 2.3.6）。显然，代数 \(\mathbb{B}_1\) 与另外两个代数不同构，因为其定义域仅有两个元素，而另外两个代数的定义域都有无限多个元素。

通常，同构的代数，特别是等理论的模型，不予区分。因此，示例 2.3.10 的自然数代数 \(\mathbb{N}\) 可以被称为示例 2.2.5 的等理论 \(T_1 = (\Sigma_1, E_1)\) 的初始代数。

## 练习

- 2.3.1 考虑示例 2.3.11（模型）。证明代数 \(\mathbb{B}_1\) 是理论 \(T_1\) 的一个模型。

- 2.3.2 验证示例 2.3.11 的代数 \(\mathbb{B}_1\) 满足 \(\mathbb{B}_1 \vDash s(m(x, y)) = a(a(s(x), s(y)), m(s(x), s(y)))\)。该公式在示例 2.3.10 的代数 \(\mathbb{N}\) 中是否也成立？

- 2.3.3 考虑自然数代数 \((\mathbb{N}, +, \times, \exp, \mathrm{succ}, 0)\)，它通过指数函数 \(\exp\) 扩展了示例 2.3.3 的代数。证明该代数是示例 2.2.15 的理论 \(T_2\) 的一个模型。

- 2.3.4 考虑示例 2.2.5 的等理论 \(T_1 = (\Sigma_1, E_1)\) 及其示例 2.3.20 的初始代数 \(\mathbb{I}(\Sigma_1, E_1)\)。证明对于变量 \(x\) 和 \(y\)，\(\mathbb{I}(\Sigma_1, E_1) \vDash a(x, y) = a(y, x)\)。（提示：使用属性 (2.2.5) 和命题 2.2.17（保守扩展）。）

- 2.3.5 再次考虑示例 2.2.5 的等理论 \(T_1 = (\Sigma_1, E_1)\)。给出一个不验证变量 \(x\) 和 \(y\) 的方程 \(a(x, y) = a(y, x)\) 的模型。（提示：考虑一个定义域包含两个元素的代数，并将 \(a\) 函数符号映射到一个投影函数上，该函数对每对元素给出该对的第一个元素。）

- 2.3.6 考虑示例 2.3.10 的代数 \(\mathbb{N}\) 和示例 2.3.20 的代数 \(\mathbb{I}(\Sigma_1, E_1)\)（即示例 2.2.5 的理论 \(T_1 = (\Sigma_1, E_1)\) 的初始代数）。证明这两个代数是同构的。

- 2.3.7 证明任意数个同余关系的交集仍然是一个同余关系。

- 2.3.8 设 \(T = (\Sigma, E)\) 为一个等理论。考虑定义 2.3.19（初始代数）中引入的闭项代数 \(C(\Sigma)\)。设 \(\sim\) 为 \(C(\Sigma)\) 上所有满足 \(C(\Sigma)/R \vDash E\) 的同余关系 \(R\) 的交集。证明 \(\sim\) 与可推导性重合（这意味着 \(C(\Sigma)/\sim\) 与初始代数 \(\mathbb{I}(\Sigma, E)\) 同构）。

## 2.4 项重写系统

尽管等理论中的等式是一种对称关系，但方程通常具有隐含的方向。在小学阶段已经存在此情况，其中 2 + 2 应被替换为 4，而非反过来。等理论中的方向通过项重写系统的概念形式化。项重写系统在证明中也很有用，作为一种证明技术。

### 定义 2.4.1（项重写系统）

项重写系统是一个元组 \((\Sigma, R)\)，其中 \(\Sigma\) 是一个签名，\(R\) 是一组重写规则。设 \(V\) 为某个变量集。重写规则是签名 \(\Sigma\) 上的一对项 \((t_1, t_2)\)（\(t_1, t_2 \in \mathcal{T}(\Sigma, V)\)），使得 \(t_1\) 不仅仅是 \(V\) 中的一个变量，并且 \(t_2\) 中出现的每个变量也出现在 \(t_1\) 中。通常，重写规则 \((t_1, t_2)\) 写作 \(t_1 \rightarrow t_2\)。

### 示例 2.4.2（项重写系统）

再次考虑示例 2.2.5 和表 2.1 中的等理论 \(T_1\)。考虑以下推导（表明 \(2+2=4\)）：

a(s(s(0)), s(s(0))) = 
s(a(s(s(0)), s(0))) = 
s(s(a(s(s(0)), 0))) = 
s(s(s(s(0)))).

如前所述，表 2.1 中等理论的方程在此推导中应用时似乎具有一定方向：从左到右应用时，它们简化项；即将其归约。将 \(\rightarrow\) 代替 \(=\) 写入，即可得到表 2.3 的项重写系统。

| TRS1 |
| :--- |
| 常量: 0; 一元: s; 二元: a, m; |
| x, y; |
| a(x, 0) → x |
| a(x, s(y)) → s(a(x, y)) |
| m(x, 0) → 0 |
| m(x, s(y)) → a(m(x, y), x) |

表 2.3. 项重写系统 \(TRS_1 = (\Sigma_1, R_1)\)。

### 定义 2.4.3（一步归约关系）

设 \((\Sigma, R)\) 为一个项重写系统，\(V\) 为某个变量集。\(\mathcal{T}(\Sigma, V)\) 上的项的一步归约关系 \(\rightarrow\) 是满足以下条件的最小关系：

- (i) \(R \vdash\rightarrow\)，
- (ii) 对于任何项 \(s, t \in \mathcal{T}(\Sigma, V)\) 和替换 \(\sigma : V \rightarrow \mathcal{T}(\Sigma, V)\)，\(s \rightarrow t\) 蕴含 \(s[\sigma] \rightarrow t[\sigma]\)，且
- (iii) 对于任何 \(n\) 元函数符号 \(f \in \Sigma\)、项 \(t_1, \dots, t_n \in \mathcal{T}(\Sigma, V)\) 以及自然数 \(i\)（满足 \(1 \le i \le n\)），\(t_i \rightarrow s\) 蕴含 \(f(t_1, \dots, t_{i-1}, t_i, t_{i+1}, \dots, t_n) \rightarrow f(t_1, \dots, t_{i-1}, s, t_{i+1}, \dots, t_n)\)。

### 定义 2.4.4（归约关系）

设 \((\Sigma, R)\) 为一个项重写系统。\(\Sigma\)-项上的归约关系 \(\rightarrow^*\) 是一步归约关系的自反传递闭包；即，\(\rightarrow^*\) 是满足以下条件的最小关系：

- (i) \(\rightarrow \subseteq \rightarrow^*\)，
- (ii) \(\rightarrow^*\) 是自反的，且
- (iii) \(\rightarrow^*\) 是传递的。

请注意，定义 2.4.4 的归约关系与定义 2.2.8 中定义的可推导性非常相似。唯一的区别是可推导性是对称的，而归约不是。这意味着，可以通过给等理论中本质上无方向的方程赋予方向，将等理论解释为项重写系统。

### 定义 2.4.5（范式）

设 \(\Sigma\) 为一个签名，\(t\) 为一个 \(\Sigma\)-项。项 \(t\) 相对于项重写系统 \((\Sigma, R)\) 是一个范式，当且仅当不存在 \(\Sigma\)-项 \(s\) 使得 \(t \rightarrow s\)。或者，这样的项被称为处于 *范式* 中。

项 \(t\) 具有一个范式，当且仅当存在一个范式 \(s\) 使得 \(t \rightarrow^* s\)。

项重写系统的目标通常是将某个项重写为尽可能简单的结果。因此，这样的项重写系统的一个理想属性是每个项都有一个（最好是唯一的）范式。刚刚介绍的项重写系统 *TRS*<sub>1</sub> 具有此属性。

### 定义 2.4.6（强归一化）

项重写系统 \((\Sigma, R)\) 是 *强归一化* 的，当且仅当没有 \(\Sigma\)-项 \(t\) 允许无限归约序列 \(t \rightarrow t_1 \rightarrow t_2 \rightarrow \cdots\)（其中 \(t_1, t_2, \dots \in \mathcal{T}(\Sigma)\)）。

### 定义 2.4.7（汇合性）

项重写系统 \((\Sigma, R)\) 是 *汇合* 的，当且仅当，对于所有 \(\Sigma\)-项 \(t_1, t_2\) 和 \(t_3\)，如果 \(t_1 \rightarrow t_2\) 且 \(t_1 \rightarrow t_3\)，则存在一个 \(\Sigma\)-项 \(t_4\) 使得 \(t_2 \rightarrow t_4\) 且 \(t_3 \rightarrow t_4\)。

以下定理是项重写系统理论中的标准结果，参见例如 (Klop, 1987)。

### 定理 2.4.8（唯一范式）

设 \(T = (\Sigma, R)\) 为一个项重写系统。如果 \(T\) 是强归一化且汇合的，那么每个项都有一个唯一的范式。

给定的项重写系统可以通过将其重写规则集中的每个 \(\rightarrow\) 符号替换为 \(=\) 符号来转换为等理论。如果



如果项重写系统是强归一化且汇合的，以下是建立两个项之间可推导性的判定过程。首先，将两个项归约为其范式。由于项重写系统是强归一化的，这可以实现。然后，如果得到的范式相同，则项可推导相等；如果不同，则项肯定不可推导相等。这由项重写系统具有范式唯一性的性质所保证。

不幸的是，无法将每个等式理论与一个强归一化且汇合的项重写系统相关联。其原因是等式并非总是可判定的。这一不可判定性结果广为人知，称为哥德尔不完备定理。有关更多详情，请参见例如 (Van Heijenoort, 1967)。

在某些情况下，等式理论中的一些等式可以轻松转换为重写规则，但其他等式没有明确方向（例如表达算子交换律或结合律的公理）。然后，对这些无方向等式取模进行重写可能很有用，即不仅对单个项进行重写，而是对项的等价类进行重写。详细内容超出了本书的范围。有兴趣的读者请参阅 (Jouannaud & Muñoz, 1984)。

# Exercises

- 2.4.1 证明表 2.3 中的项重写系统满足 m(s(s(0)), s(s(0))) -> s(s(s(s(s(0))))).

- 2.4.2 证明表 2.3 中的项重写系统的闭范式是形式为 s^n(0) 的项（其中 n ∈ N）。

- 2.4.3 考虑表 2.4 中的项重写系统 Cnf。归约规则以中缀表示法给出，省略了许多括号。将项 ¬(x ^ ¬y) -> z 归约为范式。注意，该项重写系统的范式在命题逻辑中称为合取范式。

- 2.4.4 证明只有一条规则 f(f(x)) -> f(g(f(x))) 的项重写系统是强归一化的。

- 2.4.5 只有一条规则 f(g(x, y)) -> g(g(f(f(x)), y), y) 的项重写系统是否强归一化？

| Cnf | 一元: ¬; 二元: ∨, ∧; |
| --- | --- |
| x, y, z; | |
| ¬¬x | → x |
| ¬(x ∨ y) | → ¬x ∧ ¬y |
| ¬(x ∧ y) | → ¬x ∨ ¬y |
| x ∨ (y ∧ z) | → (x ∨ y) ∧ (x ∨ z) |
| (x ∧ y) ∨ z | → (x ∨ z) ∧ (y ∨ z) |

表 2.4. 合取范式。

## 2.5 书目备注

本章介绍了等式理论及其模型。这是通用代数中的标准内容，参见例如 (Burris & Sankappanavar, 1981)。本文的表述源自 (Klop, 1987)，并先后在 (Baeten, 1986) 和 (Baeten & Weijland, 1990) 中进行了改编。

在本书中，会明确说明某些概念仅适用于基项；因此，一个公理化被称为基完备，当且仅当模型中闭项之间成立的所有等式都可以从公理推导出来，而保守基扩展仅保留闭项之间的所有等式。基扩展的概念在一个重要方面偏离了等式扩展的标准定义（定义 2.2.14）。遵循 (Mousavi & Reniers, 2005)，不要求基理论的所有公理都包含在扩展理论中。这种放宽并未改变扩展概念及相关保守性概念的本质，但在例如考虑带时间扩展（第 9 章）时很方便。有关进一步的动机和详情，请参见 (Mousavi & Reniers, 2005; Baeten et al., 2005)。

关于项重写系统的部分主要基于 (Klop, 1987)。

# 3 迁移系统

## 3.1 迁移系统空间

本章介绍了贯穿本书所使用的语义域。目标是建模响应式系统；此类系统最重要的特征是系统与其环境之间的交互。为了描述此类系统，选择了众所周知的迁移系统、过程图或自动机域。事实上，这是来自形式语言理论的非确定性（有限）自动机域。自动机以系统的状态以及从一个状态导向另一个状态的迁移来建模系统；迁移被标记为导致状态变化的动作。据说自动机描述了系统的操作行为。一个重要的观察是，由于研究对象是交互系统，不仅自动机生成的语言很重要，而且自动机运行或执行过程中遍历的状态也很重要。术语“迁移系统”是响应式系统建模中最常用的术语。因此，本书也使用该术语。

语义域作为本书其余部分的基础。后续章节中为推理响应式系统而开发的各种等式理论的含义，是按照前一章解释的方式，用语义域来定义的。从技术上讲，将所有感兴趣的迁移系统嵌入一个大的状态和迁移集合中，从中可以提取单个迁移系统，这很有用。这样一个大的状态和迁移集合称为迁移系统空间。

**定义 3.1.1（迁移系统空间）** 标签集合 L 上的迁移系统空间是一组状态 S，配备一个三元关系 → 和一个子集 ↓：

- (i) → ⊆ S × S × L 是迁移的集合；
- (ii) ↓ ⊆ S 是终止或最终状态的集合。

记号 \(s \xrightarrow{a} t\) 用于 \((s, a, t) \in \rightarrow\)。称 \(s\) 以 \(a\)-步到达 \(t\)。记号 \(s \downarrow\) 用于 \(s \downarrow\)，并且常说 \(s\) 有一个（成功的）终止选项；\(s \not\downarrow\) 被表示为 \(s \not\downarrow\)。对于所有状态 \(t \in S\)，都有 \((s, a, t) \notin \rightarrow\) 这一事实，缩写为 \(s \xrightarrow{a} \not\rightarrow\)。还可以说 \(s\) 没有 \(a\)-步。

![](img/619ff34883e27f18a1edbc94b2635249_53_0.png)

图 3.1. 迁移系统空间示例。

**示例 3.1.2（迁移系统空间）** 考虑图 3.1。它可视化了一个带有十一个状态的迁移系统空间，这些状态由圆圈表示。终止状态用一个小的外出箭头标记。迁移由连接两个状态的带标签箭头可视化。

在其余部分中，假设 \((S, L, \rightarrow, \downarrow)\) 是一个迁移系统空间。每个状态 \(s \in S\) 可以与一个迁移系统相识别，该系统由从 \(s\) 可达的所有状态和迁移组成。可达性的概念通过将迁移关系推广到标签序列（称为字）来定义。由某个集合 \(A\) 的符号组成的所有字的集合表示为 \(A^*\)。

**定义 3.1.3（可达性）** 可达性关系 \(\rightarrow^* \subseteq S \times L^* \times S\) 通过以下子句归纳定义：

- (i) 对每个 \( s \in S \)，\( s \xrightarrow{\epsilon} s \)，其中 \( \epsilon \in L^* \) 表示空字；
- (ii) 对所有 \( s, t, u \in S, \sigma \in L^* \) 和 \( a \in L \)，如果 \( s \xrightarrow{\sigma} t \) 且 \( t \xrightarrow{a} u \)，则 \( s \xrightarrow{\sigma a} u \)，其中 \( \sigma a \) 是通过在 \( \sigma \) 末尾追加 \( a \) 得到的字。

如果存在一个字 \( \sigma \in L^* \) 使得 \( s \xrightarrow{\sigma} t \)，则称状态 \( t \in S \) 从状态 \( s \in S \) *可达*。

**示例 3.1.4（可达性）**

从状态 1 和 2，除了状态 5 之外的所有状态都可达；从状态 3，状态 3、6、7、9 和 10 可达，等等。

**定义 3.1.5（迁移系统）**

对于每个状态 \( s \in S \)，由 \( s \) 诱导的 *迁移系统* 由从 \( s \) 可达的所有状态组成，并具有由迁移系统空间诱导的迁移和最终状态。状态 \( s \) 称为与 \( s \) 关联的迁移系统的 *初始状态* 或 *根*。注意，术语“迁移系统 \( s \)”常用于指代由 \( s \) 诱导的迁移系统。

![](img/619ff34883e27f18a1edbc94b2635249_54_0.png)

图 3.2. 简单迁移系统示例。

**示例 3.1.6（迁移系统）**

再次考虑图 3.1。以状态 3 为根的迁移系统由状态 3、6、7、9 和 10 组成。以状态 4 为根得到一个由状态 4、8、10 和 11 组成的迁移系统。图 3.2 可视化了这两个迁移系统；根状态用小的入箭头标记。状态被略微重新排列，以强调两个迁移系统之间的相似性。




根据上述定义，迁移系统的概念与自动机的经典概念一致。自动机上的语言等价的经典概念指出，当且仅当两个自动机从初始状态到终态具有相同的运行时，它们才等价。

### 定义 3.1.7（运行，语言等价）
一个词 \(\sigma \in L^*\) 是迁移系统 \(s \in S\) 的*完整执行*或*运行*，当且仅当存在某个 \(t \in S\) 使得 \(s \xrightarrow{\sigma} t\) 且 \(\downarrow t\)。两个迁移系统是语言等价的，当且仅当它们具有相同的运行集。

### 示例 3.1.8（语言等价）
再次考虑图 3.2 中描绘的两个迁移系统。两个迁移系统都只有一个运行，即 \(\alpha c\)。因此，这两个系统是语言等价的。请注意，\(ab\) 不是这两个迁移系统中的任何一个的运行，因为状态 9 和 11 是非终止的。

语言等价被证明对于我们的目的来说是不够的。由于考虑了自动机的交互作用，有必要考虑自动机的所有状态，而不仅仅是完整的运行。这可以用弗兰克·斯托克顿的故事《夫人还是老虎？》来说明（参见（Smullyan, 1982））。

![](img/619ff34883e27f18a1edbc94b2635249_55_0.png)

### 图 3.3. 夫人还是老虎？

### 示例 3.1.9（夫人还是老虎？）
一名囚犯面对两扇关闭的门。其中一扇门后面是一只危险的老虎，另一扇门后面是一位美丽的女士。如果囚犯打开藏着老虎的那扇门，他会被吃掉。另一方面，如果他打开藏着美丽女士的那扇门，女士和他将结婚，他将获得自由。不幸的是，囚犯不知道哪扇门后面藏着什么。

这种情况可以使用以下动作描述为一个迁移系统：

- (i) open 表示打开一扇门的动作；
- (ii) eat 表示（老虎）吃掉年轻人的动作；
- (iii) marry 表示美丽的女士和囚犯结婚的动作。

上述情况可以由图 3.3 中描绘的左侧迁移系统建模。这个迁移系统模拟了这样一个事实：在打开一扇门后，囚犯面对的是老虎或美丽的女士之一。他没有选择自己最喜欢的可能性，这符合上述描述。细心的读者可能会注意到与图 3.2 的左侧迁移系统的相似之处。请注意这个微妙的事实：迁移 marry 以终止状态结束，而迁移 eat 则不然。这可以解释为：marry 迁移导致进程成功终止，而 eat 迁移导致进程不成功终止。一个无法执行任何动作的非终止状态，例如 eat 迁移导致的状态，通常被称为死锁状态（另见定义 3.1.14）。

有人可能会问，是否可以用图 3.3 右侧略简单的迁移系统来描述相同的进程，该系统与图 3.2 中的右侧迁移系统非常相似。然而，图 3.3 中右侧迁移系统所建模的情况与该图中另一个迁移系统所描述的情况不同，这是有充分理由的。在右侧迁移系统中，老虎和女士之间的选择仅在打开一扇门后才做出。它要么描述只有一扇门通向老虎和女士的情况，要么描述有两扇门都通向老虎和女士的情况；无论哪种情况，囚犯在打开一扇门后仍然有选择。显然，这些情况与上述描述的情况有很大不同。

上述示例说明，有充分理由区分图 3.2 中的两个迁移系统。示例 3.1.8 表明这两个迁移系统是语言等价的，从而证实了先前的论断，即语言等价不适合我们的目的。它并非在所有情况下都能区分明显建模不同情况的迁移系统。有两个方面未得到充分考虑。首先，两个语言等价的迁移系统可能具有完全不同的以非终止状态结束的‘运行’集。如上述示例所述，终止状态和非终止状态可以分别用于建模进程的成功和不成功终止。在这种情况下，希望能够区分那些以终止状态结束的运行集相同，但在导致非终止状态的执行上有所不同的迁移系统。其次，语言等价不区分那些具有相同运行但做出选择的时刻不同的迁移系统。为了说明这一点，请再次考虑图 3.2 右侧的迁移系统。它有一个状态，其中 b 和 c 都可能作为下一个动作（状态 8），而左侧系统只有恰好两者中一个可能的状态（状态 6 和 7）。因此，如果出于某种原因动作 c 不可能，被阻塞，那么左侧迁移系统在执行一个 a 动作后可能会卡住，而右侧系统则不会。在左侧迁移系统中，是否执行 b 或 c 的选择是在初始状态下执行 a 动作时（隐含地）做出的，而在右侧迁移系统中，同样的选择仅在执行初始 a 动作后才做出。据说这些迁移系统具有不同的分支结构。

在图 3.2 最左侧迁移系统的状态 3 中，在最初相同的替代方案之间的选择被称为非确定性选择。此类选择是并发理论中许多研究的主题。非确定性的详细处理超出了本书的范围。

通常希望能够区分具有相同运行但具有不同终止行为或不同分支结构的迁移系统。为此，定义了一种比语言等价更精细的等价概念，即它能够区分接受相同语言但具有不同终止行为或分支结构的迁移系统。这个概念称为双相似性或双模拟等价。

### 定义 3.1.10（双相似性）
迁移系统空间状态集 S 上的二元关系 R 是双模拟关系，当且仅当以下所谓的转移条件成立：

- (i) 对于所有状态 s, t, s' ∈ S：每当 (s, t) ∈ R 且对于某个 a ∈ L 有 s ->a s' 时，则存在一个状态 t' 使得 t ->a t' 且 (s', t') ∈ R；
- (ii) 反之，对于所有状态 s, t, t' ∈ S，每当 (s, t) ∈ R 且对于某个 a ∈ L 有 t ->a t' 时，则存在一个状态 s' 使得 s ->a s' 且 (s', t') ∈ R；
- (iii) 每当 (s, t) ∈ R 且 s↓ 时，则 t↓；
- (iv) 每当 (s, t) ∈ R 且 t↓ 时，则 s↓。

转移条件在图 3.4 和 3.5 中得到说明。这些图显示从 s 和 t 开始的迁移系统由不相交的状态集组成，但这只是为了清晰起见；状态是可能共享的。

两个迁移系统 s, t ∈ S 是双模拟等价或双相似的，记作 s \Leftrightarrow t，当且仅当存在 S 上的双模拟关系 R 使得 (s, t) ∈ R。

![](img/619ff34883e27f18a1edbc94b2635249_58_0.png)

![](img/619ff34883e27f18a1edbc94b2635249_58_1.png)

可以将双相似性的概念视为一个双人游戏。假设两名玩家各自拥有以迁移系统形式捕获的行为。游戏进行如下。首先，一名玩家从其迁移系统的初始状态进行一次迁移或移动。另一名玩家的角色是精确匹配这一移动，同样从初始状态开始。接下来，再次由一名玩家进行移动。这不必是进行第一次移动的同一名玩家。另一名玩家必须尝试匹配这一移动，以此类推。如果两名玩家可以这样进行游戏，使得在游戏的每一点上，一名玩家的任何移动都可以由另一名玩家的移动来匹配，那么这些迁移系统是双相似的。否则，它们不是。



### 示例 3.1.11（双模相似）
在图 3.6 中，给出了迁移系统上双模拟关系的一个示例。（请注意，从技术上讲，两个迁移系统被嵌入在一个迁移系统空间中。）相关状态由虚线连接。由于两个迁移系统的初始状态相关，因此它们是双模相似的。

![](img/619ff34883e27f18a1edbc94b2635249_59_0.png)

图 3.6. 双模拟示例。

### 示例 3.1.12（双模相似）
图 3.7 回顾了两个现已广为人知的迁移系统。它们不是双模相似的，这不足为奇。可能相关的状态由虚线连接。两个系统行为不同的状态由带有问号标记的点线指示。所指示的两对状态均不满足定义 3.1.10（双模相似）的转移条件。

迄今，双模相似仅是迁移系统上的一个关系。然而，已经提到过，它旨在作为相等性的概念服务。为此，有必要使双模相似成为一个等价关系。可以证明，双模相似确实是一个等价关系。

### 定理 3.1.13（等价性）
双模相似是一个等价关系。

证明 设 S 为迁移系统空间的状态集合。证明一个关系是等价关系，意味着必须证明它具有自反性、对称性和传递性。首先，不难看出关系 R = {(s, s) | s ∈ S} 是一个双模拟关系。这意味着对于任何（由迁移系统诱导的）状态 s ∈ S，都有 s≈s。其次，假设对于状态 s, t ∈ S，有 s↔t。如果 R 是一个双模拟关系，使得 (s, t) ∈ R，那么关系

![](img/619ff34883e27f18a1edbc94b2635249_60_0.png)

图 3.7. 两个不是双模相似的迁移系统。

$R' = \{(v, u) \mid (u, v) \in R\}$ 也是一个双模拟关系。此外，由于 $(s, t) \in R$，显然 $(t, s) \in R'$。因此，$t \leftrightarrow s$，证明了 $\leftrightarrow$ 的对称性。最后，为了证明 $\leftrightarrow$ 的传递性，必须证明两个双模拟关系的关系复合仍然是一个双模拟关系。设 $s, t$ 和 $u$ 为 $S$ 中的状态，并设 $R_1$ 和 $R_2$ 为双模拟关系，其中 $(s, t) \in R_1$ 且 $(t, u) \in R_2$。关系复合 $R_1 \circ R_2$ 是一个双模拟关系，且 $(s, u) \in R_1 \circ R_2$，这意味着 $\leftrightarrow$ 具有传递性。详细证明留给读者作为练习（练习 3.1.6）。

从语言等价性概念到引入双模相似的讨论，为一个更一般性的问题提供了说明。在基于迁移系统设计语义框架时，必须在迁移系统上选择一个有意义的等价关系。哪种等价关系最合适取决于上下文，并且通常很难回答。事实上，这个问题被认为非常重要，以至于催生了一个名为比较并发语义的研究领域。在第 12 章中，选择适当等价关系的问题进行了更详细的探讨。在本书的其他章节中，双模相似作为主要的语义等价关系。

为结束本节，定义了几个相关的迁移系统子类。

### 定义 3.1.14（死锁）
如定义 3.1.5（迁移系统）中所定义，迁移系统的一个状态 $s$ 是 *死锁状态*，当且仅当它没有任何出边迁移且不允许成功终止，即，当且仅当对于所有 \( a \in L \)，\( s \xrightarrow{a} \)，且 \( s \not\xrightarrow{} \)。迁移系统 *具有死锁*，当且仅当它具有一个死锁状态；它是 *无死锁的*，当且仅当它不具有死锁状态。

在阐述双模相似概念时已经提到的一个重要性质是，双模相似保持死锁。练习 3.1.5 要求证明这一事实。

### 定义 3.1.15（正则迁移系统）
迁移系统是 *正则的*，当且仅当其状态集和迁移集都是 *有限的*。

熟悉自动机理论的读者会注意到，正则迁移系统只是一个有限自动机。有限自动机定义了正则语言类这一事实，解释了“正则迁移系统”这一名称。

### 定义 3.1.16（有限分支迁移系统）
迁移系统是 *有限分支的*，当且仅当其每个状态只有 *有限多个出边迁移*；如果其任何状态具有无限多个出边迁移，则该迁移系统被称为无限分支的。

请注意，正则迁移系统按定义即为有限分支的。

迄今，尚未明确迁移系统空间中的状态是什么。然而，在其余部分中，迁移系统空间中的状态由前一章介绍的特定等理论中的项组成。

## 练习

- 3.1.1 考虑图 3.1 的迁移系统空间。绘制根为 5 的迁移系统。

- 3.1.2 以下各对迁移系统是否双模相似？如果是，给出两个系统之间的双模拟关系；否则，解释它们为什么不是双模相似的。

- (a)

![](img/619ff34883e27f18a1edbc94b2635249_61_0.png)

![](img/619ff34883e27f18a1edbc94b2635249_62_0.png)

![](img/619ff34883e27f18a1edbc94b2635249_62_1.png)

![](img/619ff34883e27f18a1edbc94b2635249_62_2.png)

![](img/619ff34883e27f18a1edbc94b2635249_63_0.png)

- 3.1.3 给出以下六个迁移系统中任意两个之间的双模拟关系。

![](img/619ff34883e27f18a1edbc94b2635249_63_1.png)

- 3.1.4 回顾定义 3.1.14（死锁）、3.1.15（正则迁移系统）和 3.1.16（有限分支迁移系统）。练习 3.1.2 和 3.1.3 中的哪些迁移系统是无死锁的？哪些是正则的？哪些是有限分支的？

- 3.1.5 回顾定义 3.1.14（死锁）。设 \(s\) 和 \(t\) 是某个迁移系统空间中的两个双模相似的迁移系统。证明 \(s\) 具有死锁当且仅当 \(t\) 具有死锁。

- 3.1.6 证明两个双模拟关系的关系复合仍然是一个双模拟关系。

- 3.1.7 使用博弈论概念形式化双模相似的博弈论特征（参见例如 (Osborne & Rubinstein, 1994)）。

- 3.1.8 证明迁移系统空间上所有可能双模拟关系的并集仍然是一个双模拟关系。这称为最大双模拟关系。

- 3.1.9 设给定一个集合 \(C\)，即颜色集。迁移系统空间 \((S, L, \rightarrow, |\rightarrow)\) 的着色是从 \(S\) 到 \(C\) 的映射，因此每个节点都有一种颜色。从 \(s \in S\) 开始的有色迹是一个序列 \((c_0, a_1, c_1, \dots, a_k, c_k)\)，使得存在 \(S\) 中的状态 \(s_1, \dots, s_k\) 与 \(s \xrightarrow{a_1} s_1 \xrightarrow{a_2} \dots \xrightarrow{a_k} s_k\)，\(s\) 具有颜色 \(c_0\) 且 \(s_i\) 具有颜色 \(c_i\)（\(1 \le i \le k\)）。如果两个节点具有相同颜色仅当从它们开始的有色迹相同，并且它们要么都终止要么都不终止，则该着色是一致的。证明两个节点双模相似，当且仅当存在一个一致着色，其中两个节点具有相同颜色。

- 3.1.10 回顾定义 2.3.26（代数同构）。在迁移系统空间上，同构概念可以定义如下：两个迁移系统 \(s, t\) 是同构的，当且仅当存在从从 \(s\) 可达的状态集到从 \(t\) 可达的状态集之间的双射函数 \(f\)，使得 \(u \xrightarrow{a} v\) 当且仅当 \(f(u) \xrightarrow{a} f(v)\) 且 \(u |\rightarrow\) 当且仅当 \(f(u) |\rightarrow\)。证明同构是迁移系统空间上的一个等价关系，且比双模相似更细，即，证明同构的迁移系统是双模相似的，并给出两个双模相似但不同构的迁移系统的示例。

## 3.2 结构化操作语义

在上一节中，引入了迁移系统空间的概念。在本节中，通过将状态集合转换为一组


(closed) 项在某些等式理论上。因此，展示了如何使用过渡系统空间为等式理论提供操作语义。

### 示例 3.2.1（操作语义）
要说明所涉内容，可考虑示例 2.2.5 中的等式理论 T1 = (Σ1, E1)。如示例 2.2.11 所示，该理论上的每个闭项都可推导等于形式为 s^n(0) 的闭项，其中 m 为某个自然数。这些 s^m(0) 项可按如下方式转换为过渡系统：项 0 是终止状态，且对于每个自然数 n，从状态 s^(m+1)(0) 到状态 s^m(0) 存在一个过渡。为简化起见，此处仅考虑一个标记，记作 1。这样一来，状态 s^m(0) 的特征在于存在恰好 m 个过渡到终止状态的序列。图 3.8 显示了由闭项 s^m(0) 诱导的过渡系统。

![](img/619ff34883e27f18a1edbc94b2635249_65_0.png)

图 3.8. 对应于闭 Σ1-项 s^2(0) 的过渡系统。

总体思路是为理论 T1 的所有闭 Σ1-项定义过渡系统，使得两个闭项（即状态）在且仅在它们在等式理论中可推导相等时才双模相似。所需的过渡系统空间可按如下方式构造：由某个函数符号引导的某个闭项的任何过渡都源自该函数符号参数的过渡。终止谓词亦然：某个项是否为终止状态由主函数符号参数的终止性推导得出。换句话说，过渡和终止性基于项的结构来确定。由于过渡系统框架具有操作风格，因此得到的等式理论语义常被称为结构化操作语义。以这种方式构造的过渡系统空间中定义所有可能过渡和终止状态的规则称为推导规则。主函数符号参数上的条件称为推导规则的前提。没有前提的推导规则常被称为公理。

对于示例理论 T1，首先，有两个公理，对应上述已描述的两种情况：0 是终止状态，且每个以继任函数符号开头的项都可以执行一步。形式上，对于任何 Σ₁-项 x，

```
0 ↓   s(x) ↓ x
```

请注意，第二个公理对任意（开放）Σ₁-项成立；然而，从这些规则推导出的过渡系统空间仅由闭项构建。

其次，为加法函数符号赋予操作语义。如前所述，每个闭 Σ₁-项都可推导等于形式为 sᵐ(0) 的闭项，其中 m 为某个自然数。要获得这样的语义，即两个可推导相等的项对应于双模相似的过渡系统，可以通过确保每个与形式为 sⁿ(0) 的闭项可推导相等的闭项都只有一条恰好包含 m 个过渡到终止状态的路径来实现。因此，函数符号 a 的推导规则可表述如下。对于任何 Σ₁-项 x, x', y, y'，

```
y ↓ y'
-------
a(x, y) ↓ a(x, y')

x ↓ x', y ↓
-------------
a(x, y) ↓ a(x', y)

x ↓, y ↓
---------
a(x, y) ↓
```

第一条规则表示，只要项 y 到项 y' 存在过渡，则对于任意项 x，a(x, y) 到 a(x, y') 存在过渡。第二条规则指出，只要项 x 可以步进到 x' 且项 y 无法再执行任何步骤，则项 a(x, y) 可以步进到 x'。这两条规则的思路是：首先让主符号为 a 的项的第二个参数执行其所有步骤；如果第二个参数无法再执行任何步骤，则第一个参数继续执行其步骤。当然，也可以先让第一个参数执行其步骤，再让第二个参数执行。原则上，甚至可以允许两个参数的步骤以任意方式交错。但是，上述规则遵循表 2.1 中给出的公理 PA1 和 PA2。这一选择简化了余下部分给出的某些属性的证明。上述第三条也是最后一条规则表示，如果 x 和 y 都是终止状态，则 a(x, y) 是终止状态。

通过反复应用迄今给出的推导规则，可以确定 a(s(0), s(0)) 具有预期的两个过渡到终止状态的序列。例如，从上述最左侧的公理可以立即看出 0↓。从第二个公理可得出 s(0) ↓ 0。基于这两个事实，使用加法函数符号的第一条推导规则，可得 a(s(0), 0) ↓ 0。继续这样做会得到图 3.9 给出的过渡系统。

![](img/619ff34883e27f18a1edbc94b2635249_67_0.png)

图 3.9. 对应于 a(s(0), s(0)) 的过渡系统。

在示例 2.2.9 中，已经表明 T1 ⊢ a(s(0), s(0)) = s(s(0))。

从图 3.8 和 3.9 给出的两个过渡系统可以立即得出 a(s(0), s(0)) ⇔ s(s(0))。

如前所述，闭项被解释为过渡系统空间中的状态或闭过渡系统的初始状态。上述两个结果符合这样的目标：两个闭 Σ1-项当且仅当在等式理论 T1 中可推导相等时才双模相似。

为完善示例，请考虑定义涉及函数符号 m 的过渡的以下推导规则。对于任何 Σ1-项 x, x', y 和 y'，

```
x ↓ x', y ↓ y'      x ↓      y ↓
----------------   ------   ------
m(x, y) ↦ a(m(x', y'), x')   m(x, y) ↓   m(x, y) ↓
```

敦促读者尝试理解这些规则。同样在此例中，规则保证每个闭项都具有一个过渡系统，该系统由一条通往终止状态的单一过渡路径组成，路径长度即为项的“自然数解释”。

一个签名与其上项的推导规则集合的对称为推导系统。本示例中发展的推导系统构成了过渡系统空间的基础。过渡系统空间的状态集合是闭 \(\Sigma_1\)-项的集合 \(C(\Sigma_1)\)（参见定义 2.2.3（项））；动作标签集合是单元素集 \(\{1\}\)。过渡关系是在 \(C(\Sigma_1) \times \{1\} \times C(\Sigma_1)\) 中满足上述推导规则的最小关系。要求它是最小关系的目的是保证不存在无法从推导规则推导出的过渡。同样，终止状态集合是满足推导规则的最小状态集合。

不幸的是，本示例中给出的过渡系统空间在第 2.3 节意义上不是代数，且在未进行一些额外工作的情况下，无法将其转换为理论 \(T_1\) 的模型（参见定义 2.3.8（模型））。在余下部分，将展示如何将本示例的过渡系统空间转换为 \(T_1\) 的模型；随后，还可以正式证明这一主张：两个闭 \(\Sigma_1\)-项双模相似当且仅当它们可推导相等。

以下定义精确地引入了推导系统及其诱导的过渡系统空间的概念。

### 定义 3.2.2（推导系统）

项推导系统，或简称推导系统，是一对 \((\Sigma, R)\)，其中 \(\Sigma\) 是按定义 2.2.1（签名）定义的签名，而 \(R\) 是一组规则。规则的形式为
\[
\frac{\Phi}{\psi}
\]

其中 \(\psi\) 是所谓的公式（称为规则的结论），而 \(\Phi\) 是一组公式（称为规则的前提）。公式要么是过渡 \(s \xrightarrow{t} t'\)，要么是终止 \(t \downarrow\)，其中 \(s, t\) 为 \(\Sigma\)-项，\(a\) 取自某个给定的标签集合 \(L\)。在过渡 \(s \xrightarrow{t} t'\) 中，项 \(s\) 称为过渡的源；项 \(t\) 称为目标。在终止中，该项被称为终止的源。如果前提集合 \(\Phi\) 为空，则该规则称为公理。

### 定义 3.2.3（由推导系统诱导的过渡系统空间）

假设 \((\Sigma, R)\) 是项推导系统；此外，假设 \(L\) 是规则集合 \(R\) 中出现的标签集合。由 \((\Sigma, R)\) 诱导的过渡系统空间是四元组 \((C(\Sigma), L, \rightarrow, \downarrow)\)，其中 \(\rightarrow \subseteq C(\Sigma) \times L \times\)



$C(\Sigma)$ 和 $\subseteq C(\Sigma)$ 包含 $(\Sigma, R)$ 的一个公式，当且仅当该公式是 $R$ 中某条规则结论的闭替换实例，且该规则的所有前提的闭实例也都在 $\rightarrow$ 或 $\downarrow$ 中。换句话说，闭公式 $\phi$（即仅包含闭项的公式）恰好在 $\rightarrow$ 或 $\downarrow$ 中是一个元素，当且仅当存在一条规则 $\frac{\psi}{\phi}$ 和一个替换 $\sigma$，使得 $\phi \equiv \psi[\sigma]$ 且对于每个 $\chi \in \phi$，公式 $\chi[\sigma]$ 都是 $\rightarrow$ 或 $\downarrow$ 的元素。（回顾定义 2.2.6 中的替换记法；也回顾 $\equiv$ 表示项上的语法同一性。在当前定义中，替换和语法同一性都被重载于公式，但这不应造成混淆。）

目前为止给出的示例和定义表明，演绎系统是将签名上的闭项集合转换为过渡系统空间的一种方式，从而将单个闭项转换为过渡系统。下一步是展示如何将这样的过渡系统空间转换为该签名上等式理论的一个 *模型*，如第 2.3 节所述。关键思想是在过渡系统空间上找到一个等价关系，使其与等式理论中的可推导性相匹配，并利用这个等价关系构建一个商代数，如定义 2.3.18 所定义；这个商代数即为等式理论的一个模型。对于示例理论 $T_1$，双模相似性是与可推导性相匹配的等价概念，这不足为奇。

考虑定义 2.3.18（商代数）。它揭示了两个重要方面。首先，商代数的起点是一个代数（参见定义 2.3.1（代数））；其次，等价关系必须是该代数上的一个合同关系（参见定义 2.3.16（合同关系））。

关于第一个方面，如前所述，过渡系统空间不是一个代数。然而，如果过渡系统空间是由项演绎空间构建的，如示例 3.2.1 所示，那么将该空间转换为过渡系统代数是直接的。请注意，任何签名上的闭项集合，连同签名的常量和函数符号，构成一个代数，通常称为项代数。根据定义 3.1.5（过渡系统），项演绎系统签名上的闭项可以被解释为演绎系统诱导的过渡系统空间中的过渡系统，这意味着这些闭项的代数可以被视为过渡系统代数。

## 示例 3.2.4（过渡系统代数）

再次考虑示例 2.2.5 中的示例等式理论 $T_1 = (\Sigma_1, E_1)$。基于示例 3.2.1 中引入的过渡系统空间，带有常量 \(\mathbf{0}\) 和函数 \(\mathbf{s}\)、\(\mathbf{a}\)、\(\mathbf{m}\) 的闭 $\Sigma_1$-项集合 $C(\Sigma_1)$ 构成一个过渡系统代数，称为 \(\mathbf{A}_1\)。

关于上述第二个方面，证明由项演绎系统构建的过渡系统代数上的双模相似性是一个合同关系，通常也不太困难。定理 3.1.13 蕴含双模相似性是过渡系统上的一个等价关系。因此，如果能够证明双模相似性也满足定义 2.3.16（合同关系）中的第二个条件，那么就可以从过渡系统代数和双模相似性构建一个商代数。一般来说，证明某个过渡系统代数上的双模相似性是一个合同关系可能相当繁琐。然而，如果用于构建此代数的项演绎系统的规则遵循某种简单格式，则所需的合同关系结果将自动成立。以下定义引入了这种格式。

## **定义 3.2.5（路径格式）**

设 \((\Sigma, R)\) 为一个演绎系统。考虑对 \(R\) 中演绎规则的以下限制：

- (i) 前提中任何过渡的目标只是一个单变量；
- (ii) 结论的源要么是一个单变量，要么形式为 \(f(x_1, \dots, x_n)\)，其中 \(n\) 为某个自然数，\(f \in \Sigma\) 为一个 \(n\) 元函数符号，\(x_i\) 为变量；
- (iii) 前提中过渡目标的变量和结论源中的变量均互不相同，即，前提中两个过渡的目标不是同一个变量，结论源中的变量都不同，且前提的任何目标都不出现在结论的源中。

如果一条规则满足这些条件，则称其为 *路径格式*。如果演绎系统的所有规则都在路径格式中，则称该演绎系统在路径格式中。

## **示例 3.2.6（路径格式）**

很容易看出，示例 3.2.1 中引入的等式理论 \(T_1\) 的演绎系统在路径格式中。

本节末尾的练习包含一些示例，说明上述定义中的限制是必要的，以确保所需的合同关系结果成立。本书中给出的几乎所有演绎系统都证明在路径格式中。

以下定理不给出证明。感兴趣的读者可以在 (Baeten & Verhoef, 1993) 中找到证明。

## **定理 3.2.7（合同关系定理）**

考虑一个在路径格式中的演绎系统。双模相似性是诱导的过渡系统代数上的一个合同关系。

## 示例 3.2.8（合同关系，商代数）

再次考虑等式理论 T1 = (Σ1, E1)。根据上述合同关系定理以及示例 3.2.1 中 T1 的演绎系统在路径格式中（示例 3.2.6）这一事实，双模相似性是示例 3.2.4 中引入的过渡系统代数 A 上的一个合同关系。因此，此时可以构建一个商代数。根据定义 2.3.18（商代数），令 M1 为商代数 A1 / ≈，其定义域为 [C(Σ1)]≈，常量为 [0]≈，函数为 s≈、a≈、和 m≈。结果表明，这个商代数是理论 T1 的一个模型，如定义 2.3.8 所定义；甚至可以证明这个模型是地基完备的，如定义 2.3.23 所定义。

请记住，我们的目标是证明两个闭 Σ1-项双模相似当且仅当它们在 T1 中可推导相等。细心的读者可能会发现，这一结果源于理论 T1 对上述示例中模型 M1 的健全性和地基完备性。因此，以下两个定理正式证明了这些健全性和地基完备性结果。证明本身在初次阅读时（实际上在任何阅读时）都可以跳过。它们被包含进来是为了完整性，并向感兴趣的读者展示健全性和地基完备性证明所涉及的内容。

## 定理 3.2.9（T1 的健全性）

示例 3.2.8 中的代数 M1 是理论 T1 的一个模型，使用定义 2.3.18（商代数）中解释的常量 0 和函数 s、a、m 的标准解释。

证明 定义 2.3.8（模型）蕴含，对于理论 T1 的每个公理 s = t，必须证明 M1 ⊨ s = t。仅给出了公理 PA2 的证明；其他公理的证明留作练习 3.2.7。

回顾第 2.3 节中引入的关于商代数的记法。设 p 和 q 为任意闭 Σ1-项。定义 2.3.6（有效性）指出必须证明以下等式：a≈([p]≈, s≈([q]≈)) = s≈(a≈([p]≈, [q]≈))。根据定义 2.3.18（商代数），因此必须证明 [a(p, s(q))]≈ = [s(a(p, q))]≈，从而证明 a(p, s(q)) ≈ s(a(p, q))。

要证明所需的双模相似性，只需给出一个包含所有对 (a(p, s(q)), s(a(p, q))) 的双模关系，其中 p 和 q 为任意闭项。令 R = {(a(p, s(q)), s(a(p, q))) | p, q ∈ C(T1)} ∪ {(p, p) | p ∈



$C(T_1)$. 需要证明 $R$ 中的所有对都满足定义 3.1.10（双模相等）的转移条件。这些条件对于所有形式为 $(p, p)$ 的对（其中 $p$ 为闭 $\Sigma_1$-项）都平凡成立。这意味着只需考虑 $R$ 中形式为 $(a(p, s(q)), s(a(p, q)))$ 的元素，其中 $p, q \in C(T_1)$。假设 $(a(p, s(q)), s(a(p, q)))$ 是这样的一个元素。

- (i) 假设 $a(p, s(q)) \xrightarrow{l} r$，其中 $r \in C(T_1)$。检查示例 3.2.1 中给出的推导规则以及 $s(q) \xrightarrow{l} q$ 这一事实可知，必然有 $r \equiv a(p, q)$。又因为 $s(a(p, q)) \xrightarrow{l} a(p, q)$，且 $(a(p, q), a(p, q)) \in R$，故第一个转移条件得到满足。

- (ii) 假设 $s(a(p, q)) \xrightarrow{l} r$，其中 $r \in C(T_1)$。根据示例 3.2.1 的推导规则，很容易得出 $r \equiv a(p, q)$。又因为 $a(p, s(q)) \xrightarrow{l} a(p, q)$ 且 $(a(p, q), a(p, q)) \in R$，故该转移条件也得到满足。

- (iii) 假设 $a(p, s(q)) \downarrow$。由于 $s(q)$ 不能终止，这会导致矛盾。因此，$a(p, s(q))$ 不能终止，这意味着第三个转移条件平凡成立。

- (iv) 由于 $s(a(p, q))$ 也不能终止，最终的转移条件也得到满足，证明完成。$\square$

根据命题 2.3.9（可靠性）和定义 2.3.15（等价类）及 2.3.18（商代数），上述定理有两个直接推论。第二个推论表明，在理论 $T_1$ 中可推导相等的两个闭 $\Sigma_1$-项是双模相等的。

## 推论 3.2.10（可靠性）
设 $s$ 和 $t$ 为 $\Sigma_1$-项。若 $T_1 \vdash s = t$，则 $M_1 \models s = t$。

## 推论 3.2.11（可靠性）
设 $p$ 和 $q$ 为闭 $\Sigma_1$-项。若 $T_1 \vdash p = q$，则 $p \simeq q$。

如前所述，可以证明模型 $M_1$ 对理论 $T_1$ 是地面完备的，从而可知双模相等的两个闭 $\Sigma_1$-项在 $T_1$ 中可推导相等。该完备性结果的证明需要两个辅助性质。第一个性质指出，对应于终止状态的闭 $\Sigma_1$-项可推导地等于 $0$。第二个性质指出，能够向另一个闭项 $q$ 做出一步的闭 $\Sigma_1$-项 $p$ 可推导地等于 $s(q)$。这两个结果在地面完备性结果中至关重要，因为它们允许将问题归约为定义 2.2.10 中定义的基本 $\Sigma_1$-项。

## 引理 3.2.12
对于任意闭 $\Sigma_1$-项 $p$，$p \downarrow$ 蕴含 $T_1 \vdash p = \mathbf{0}$。

**证明** 证明通过对 $p$ 进行结构归纳。假设 $p \downarrow$。

- (i) 假设 $p \equiv \mathbf{0}$。显然，$T_1 \vdash p = \mathbf{0}$，满足该性质。

- (ii) 假设 $p \equiv s(q)$，其中 $q \in C(T_1)$。在此假设下不满足 $p \downarrow$，因此该性质在此情形下平凡成立。

- (iii) 假设 $p \equiv \mathbf{a}(q, r)$，其中 $q, r \in C(T_1)$。由 $p \downarrow$ 和示例 3.2.1 中的推导规则可知，$q \downarrow$ 且 $r \downarrow$。归纳假设给出 $T_1 \vdash q = \mathbf{0}$ 和 $T_1 \vdash r = \mathbf{0}$。因此，$T_1 \vdash p = \mathbf{a}(q, r) = \mathbf{a}(\mathbf{0}, \mathbf{0}) \stackrel{\text{PA1}}{=} \mathbf{0}$，在此情形下证明完成。

- (iv) 假设 $p \equiv \mathbf{m}(q, r)$，其中 $q, r \in C(T_1)$。由 $p \downarrow$ 和示例 3.2.1 的推导规则可知，(a) $q \downarrow$ 或 (b) $r \downarrow$。

  - (a) 归纳假设给出 $T_1 \vdash q = \mathbf{0}$。因此，利用练习 2.2.8 和命题 2.2.17 的保守性结果，$T_1 \vdash p = \mathbf{m}(q, r) = \mathbf{m}(r, q) = \mathbf{m}(\mathbf{0}, r) \stackrel{\text{PA3}}{=} \mathbf{0}$，此情形证明完成。

  - (b) 归纳假设给出 $T_1 \vdash r = \mathbf{0}$。因此，$T_1 \vdash p = \mathbf{m}(q, r) = \mathbf{m}(q, \mathbf{0}) \stackrel{\text{PA3}}{=} \mathbf{0}$，此最终情形也证明完成。

## 引理 3.2.13
对于任意闭 $\Sigma_1$-项 $p$ 和 $p'$，$p \xrightarrow{1} p'$ 蕴含 $T_1 \vdash p = s(p')$。

**证明** 证明通过对 $p$ 进行结构归纳。假设 $p \xrightarrow{1} p'$。

- (i) 假设 $p \equiv \mathbf{0}$。在此情形下 $p \xrightarrow{1}$，因此该性质满足。

- (ii) 假设 $p \equiv s(q)$，其中 $q \in C(T_1)$。由于 $s(q) \xrightarrow{1} q$，可知 $p' \equiv q$。因此 $T_1 \vdash p = s(q) = s(p')$，在此情形下证明了该性质。

- (iii) 假设 $p \equiv \mathbf{a}(q, r)$，其中 $q, r \in C(T_1)$。由 $p \xrightarrow{1} p'$ 和示例 3.2.1 中的推导规则可知，(a) $p' \equiv \mathbf{a}(q, r')$ 且 $r \xrightarrow{1} r'$，或 (b) $p' \equiv q$ 且 $q \xrightarrow{1} q'$ 与 $r \downarrow$。

  - (a) 归纳假设给出 $T_1 \vdash r = s(r')$。因此，$T_1 \vdash p = \mathbf{a}(q, r) = \mathbf{a}(q, s(r')) \stackrel{\text{PA5}}{=} s(\mathbf{a}(q, r')) = s(p')$，此情形证明完成。

  - (b) 归纳假设给出 $T_1 \vdash q = s(q')$。此外，引理 3.2.12 蕴含 $T_1 \vdash r = \mathbf{0}$。因此，$T_1 \vdash p = \mathbf{a}(q, r) \stackrel{\text{PA1}}{=} \mathbf{a}(q, \mathbf{0}) \equiv q = s(q') = s(p')$，此情形也证明完成。

- (iv) 假设 $p \equiv m(q, r)$，其中 $q, r \in C(T_1)$。由 $p \xrightarrow{1} p'$ 和示例 3.2.1 的推导规则可知，$p' \equiv a(m(q, r'), q')$ 且 $q \xrightarrow{1} q'$ 与 $r \xrightarrow{1} r'$。归纳假设给出 $T_1 \vdash q = s(q')$ 和 $T_1 \vdash r = s(r')$。因此，$T_1 \vdash p = m(q, r) = m(q, s(r')) \stackrel{\text{PA}}{=} a(m(q, r'), q) = a(m(q, r'), s(q')) \stackrel{\text{PA}}{=} s(a(m(q, r'), q')) = s(p')$，证明完成。

## 定理 3.2.14（\( T_1 \) 的地面完备性）
理论 \( T_1 \) 是模型 $M_1$ 的地面完备公理化，即，对于任意闭 $\Sigma_1$-项 $p$ 和 $q$，$M_1 \models p = q$ 蕴含 $T_1 \vdash p = q$。

**证明** 假设 $M_1 \models p = q$。必须证明 $T_1 \vdash p = q$。在示例 2.2.13 中，已经证明每个闭 $\Sigma_1$-项都可以表示为基本 $\Sigma_1$-项，如定义 2.2.10 所定义。因此，假设 $p_1$ 和 $q_1$ 是基本 $\Sigma_1$-项，且 $T_1 \vdash p = p_1$ 与 $T_1 \vdash q = q_1$。根据推论 3.2.11，可知 $p \leftrightarrow p_1$ 且 $q \leftrightarrow q_1$。由于 $M_1 \models p = q$，也有 $p \leftrightarrow q$。双模相等是等价关系这一事实蕴含 $p_1 \leftrightarrow q_1$。假设可以证明 $T_1 \vdash p_1 = q_1$，则可得 $T_1 \vdash p = p_1 = q_1 = q$，即所需结果。

在假设 $p_1 \leftrightarrow q_1$ 的前提下，证明 $T_1 \vdash p_1 = q_1$ 是对 $p_1$ 结构进行结构归纳的证明。由于 $p_1$ 是基本项，只需考虑两种情形。

- (i) 假设 $p_1 \equiv 0$。可得 $T_1 \vdash p_1 = 0$ 且 $p_1 \downarrow$。由于 $p_1 \leftrightarrow q_1$，定义 3.1.10（双模相等）的第三个转移条件蕴含 $q_1 \downarrow$。引理 3.2.12 蕴含 $T_1 \vdash q_1 = 0$。因此，$T_1 \vdash p_1 = 0 = q_1$，在此情形下证明了所需性质。

- (ii) 假设 $p_1 \equiv s(r)$，其中 $r$ 为某个基本 $\Sigma_1$-项。则 $p_1 \xrightarrow{1} r$。引理 3.2.13 蕴含 $T_1 \vdash p_1 = s(r)$。由于 $p_1 \leftrightarrow q_1$，定义 3.1.10（双模相等）的第一个转移条件蕴含 $q_1 \xrightarrow{1} s$，其中 $s \in C(T_1)$ 且 $r \leftrightarrow s$。实际上，根据基本项的结构，$s$ 必须是一个基本 $\Sigma_1$-项。归纳假设给出 $T_1 \vdash r = s$。由 $q_1 \xrightarrow{1} s$ 和引理 3.2.13 可知，$T_1 \vdash q_1 = s(r)$。结合迄今所得结果，可得 $T_1 \vdash p_1 = s(r) = s(q_1)$，在此情形下也证明了所需性质。

地面完备性结果有一个直接推论，证明了双模相等的两个闭 $\Sigma_1$-项在 $T_1$ 中可推导相等的主张。





### 推论 3.2.15 (地面完备性)

设 $p$ 和 $q$ 为闭 $\Sigma_1$-项。若 $p =_{T} q$，则 $T_1 \vdash p = q$。

再次考虑示例 2.2.5 中的等式理论 $T_1$。在示例 2.2.15 中，该理论已通过额外的二元函数符号 $\mathbf{e}$ 扩展，得到理论 $T_2$。已经证明，该扩展不影响从原始理论 $T_1$ 可推导的闭项之间的等式（命题 2.2.17（保守扩展））。在当前部分的背景下，该部分以迁移系统的形式给出了 $T_1$ 的操作语义，研究 $T_1$ 的可靠性和地面完备性结果在多大程度上可用于为扩展理论 $T_2$ 获得类似结果，这很有趣，希望能减少为 $T_2$ 获得地面完备模型所需的工作量。

在定义 2.2.16 和 2.2.19 中，引入了等式保守性的概念。类似的概念可以为演绎系统定义，结果表明，这种操作保守性概念对于获得扩展其他理论的理论的可靠性和地面完备性结果很有用。请注意，演绎系统可以通过扩展签名和/或相关的演绎规则来扩展，也可以通过扩展迁移中使用的标签集合来扩展。此外，从定义 3.2.3（由演绎系统诱导的迁移系统空间）可以看出，只有演绎系统签名上的闭项之间的迁移才是感兴趣的。因此，没有必要像在等式上下文中那样区分扩展和保守性的两个概念。非正式地说，一个演绎系统保守地扩展另一个演绎系统，当且仅当它不添加任何相对于原始系统的闭项的迁移或终止，与原始系统中已存在的相比。

### 定义 3.2.16 (操作保守扩展)

设 $D_1 = (\Sigma_1, R_1)$ 在标签集合 $L_1$ 上，$D_2 = (\Sigma_2, R_2)$ 在标签集合 $L_2$ 上，为定义 3.2.2 中定义的演绎系统。演绎系统 $D_2$ 是系统 $D_1$ 的 *操作保守扩展*，当且仅当

- (i) $\Sigma_2$ 包含 $\Sigma_1$，$R_2$ 包含 $R_1$ 且 $L_2$ 包含 $L_1$，并且
- (ii) 迁移 $p \rightarrow q$ 或终止 $p \downarrow$，其中 $p$ 为闭 $\Sigma_1$-项，$a \in L_2$ 且 $q$ 为闭 $\Sigma_2$-项，在 $D_1$ 诱导的迁移系统空间中存在，当且仅当它在 $D_2$ 诱导的迁移系统空间中存在（参见定义 3.2.3）。这意味着，如果 $p$ 是 $\Sigma_1$-项且 $p \xrightarrow{a} q$，则必然 $a \in L_1$ 且 $q$ 是 $\Sigma_1$-项。

为了区分等式理论和演绎系统的保守扩展概念，等式理论的保守扩展有时被称为等式保守扩展。

操作保守扩展的概念可用于扩展某些基础理论的等式理论的地面完备性证明。该定义的条件可以以两种方式减弱，仍能实现这些结果，但当前定义足以应对本书中考虑的大多数应用。首先，不需要保留所有迁移，只需使得得到的迁移系统是双模相似的（因为结果用于建立关于双模模型的事实），其次，在某些受限情况下，可以允许为某些旧项添加新迁移。

在某些假设下，可以以直接的方式证明操作保守性，如下面给出的定理所示。该定理使用了以下的源依赖性概念。非正式地说，源依赖性的含义可以解释如下。演绎系统中规则的结论定义了其源项的迁移。当规则中的所有变量都源自结论的源时，该规则被称为源依赖。

### 定义 3.2.17 (源依赖性)

设 \((\Sigma, R)\) 为一个演绎系统。当规则 \(R\) 中的变量是 *源依赖* 时，按归纳方式定义：

- (i) 结论的源中的所有变量都是源依赖的；
- (ii) 如果 \(s \xrightarrow{a} t$ 是规则的前提，且 \(s$ 中的所有变量都是源依赖的，则 \(t$ 中的所有变量都是源依赖的。

如果规则中的所有变量都是源依赖的，则该规则被称为源依赖。

### 示例 3.2.18 (源依赖性)

考虑示例 3.2.1 中给出的演绎系统。基于上述定义的第 (i) 项，任何以终止作为结论的规则都是源依赖的。s 的规则是源依赖的，因为结论的目标仅包含在源中引入的变量 x。a 函数符号的第一条规则是源依赖的，因为变量 x 和 y 在结论的源中引入，意味着它们是源依赖的，而变量 y' 是前提的目标，该前提的源中仅包含源依赖变量 y，意味着 y' 也是源依赖的。类似的推理表明，演绎系统中的其他两条规则也是源依赖的。

作为非源依赖规则的示例，考虑规则 \( x \downarrow / \emptyset \)。前提中出现的变量 \( x \) 不是源依赖的，因为它不出现在（结论的）源中。

以下定理不给出证明。感兴趣的读者可以在 (Verhoef, 1994) 中找到证明。

### 定理 3.2.19 (操作保守性)

设 \( D_1 = (\Sigma_1, R_1) \) 和 \( D_2 = (\Sigma_2, R_2) \) 为演绎系统，使得 \( \Sigma_2 \) 包含 \( \Sigma_1$ 且 \( R_2 \) 包含 \( R_1$。演绎系统 \( D_2 \) 是系统 \( D_1$ 的操作保守扩展，如果

- (i) \( R_1$ 中的所有规则都是源依赖的，并且
- (ii) 对于每个添加的规则 \( r \in R_2 \setminus R_1$，要么结论的源不是 \( \Sigma_1$-项，要么该规则有一个形式为 \( s \xrightarrow{a} t$ 的前提，其中 \( s$ 是 \( \Sigma_1$-项，使得 \( s$ 的所有变量都出现在结论的源中，并且要么标签 \( a$ 是新的，要么 \( t$ 不是 \( \Sigma_1$-项。

该定义中的第二个子句确保每个新规则都是“新鲜”的，即不能应用于旧项。这意味着不能向旧项添加新迁移。尽管如此，在第 9 章 第 9.6 节中这样做时，当前理论将不再适用。

### 示例 3.2.20 (操作保守性)

考虑示例 2.2.15 中的理论 \( T_2$。可以通过扩展示例 3.2.1 中给出的 \( T_1$ 的演绎系统，为 e 函数符号添加演绎规则，从而为该理论提供操作语义。对于任何 \( \Sigma_2$-项 \( x, x', y, y'$ 和 \( z$，

\(\frac{x \xrightarrow{l} x', y \xrightarrow{} y', e(x, y') \xrightarrow{} z}{e(x, y) \xrightarrow{l} a(m(e(x, y'), x'), z)}\)

and

\(\frac{e(x, y) \xrightarrow{l} y'}{e(x, y) \xrightarrow{t} 0}\)

特别是，第一条规则可能难以理解。可以通过与自然数代数 \((\mathbf{N}, +, \times, exp, succ, 0)$ 的比较来澄清，该代数是示例 2.3.3 中代数与幂函数 \( exp$ 的扩展。（注意，证明该代数是理论 \( T_2$ 的模型很简单；参见练习 2.3.3。）假设对于任何 \( n, m \in \mathbf{N}$，\( exp(n, m)$ 写作 \( n^m$；进一步假设乘法不显式写出。用自然数代数的术语来说，上面的第一条规则可以表述如下：如果 \( n = 1 + n', m = 1 + m'$，且 \( n^{m'} = 1 + l$，则 \( n^m = 1 + (n^m n' + l')$，其中 \( l, n, n', m, m' \in \mathbf{N}$。下面的简单计算



表明这是正确的：\(n^m = n^{1+m'} = mn^{m'} = (1+n')n^{m'} = n^{m'} + n'n^{m'} = 1 + 1 + n'n^{m'} = 1 + (n''n' + n')\)。请注意，第二条和第三条规则可以以类似的方式解释：如果 \(n = 0\) 且 \(m = 1 + m'\)（即，\(m \neq 0\)），则 \(n^m = 0\)，如果 \(m = 0\)，则 \(n^m = 1 + 0 = 1\)（\(n, m, m' \in \mathbf{N}\)）。此时，可能值得再次查看示例 3.2.1 中的推导规则。)

本示例中给出的规则扩展了示例 3.2.1 中给出的推导系统。由于示例 3.2.1 的所有推导规则都是源依赖的（参见示例 3.2.18），并且所有额外规则中结论的源涉及新函数符号 e，因此根据定理 3.2.19（操作保守性），可以直接得出：扩展的推导系统是示例 3.2.1 推导系统的操作保守扩展。

推导系统扩展与等式理论扩展之间存在密切联系。定理 3.2.21（保守性）形式化了这种关系，下面给出的定理 3.2.26（基完备性）在此结果的基础上建立。本书余下部分多次使用了这两个定理。

下面的定理确定了在什么条件下，可以使用结构化操作语义来判断一个等式理论是否是另一个等式理论的保守基扩展。

### **定理 3.2.21（保守性）** 设 \(D_1 = (\Sigma_1, R_1)\) 和 \(D_2 = (\Sigma_2, R_2)\) 为推导系统。设 \(T_1 = (\Sigma_1, E_1)\) 和 \(T_2 = (\Sigma_2, E_2)\) 为相同签名上的等式理论，且 \(E_1\) 是 \(E_2\) 的子集。如果满足以下条件，则 \(T_2\) 是 \(T_1\) 的等式保守基扩展：

- (i) \(D_2\) 是 \(D_1\) 的操作保守扩展，
- (ii) \(T_1\) 是由 \(D_1\) 诱导的双模拟模型的基完备公理化，且
- (iii) \(T_2\) 是由 \(D_2\) 诱导的双模拟模型的健全公理化。

### **示例 3.2.22（保守性）** 看看本定理如何应用到两个示例理论 \(T_1\) 和 \(T_2\) 上是很有趣的。目标是证明 \(T_2\) 是 \(T_1\) 的保守基扩展，如定义 2.2.19 所定义。在示例 3.2.1 和 3.2.20 中，已经给出了 \(T_1\) 和 \(T_2\) 的两个推导系统。示例 3.2.20 还表明，\(T_2\) 的推导系统是 \(T_1\) 推导系统的操作保守扩展。定理 3.2.9 和 3.2.14 表明，\(T_1\) 是由 \(T_1\) 的项推导系统诱导的迁移系统代数的健全且基完备的公理化。因此，要证明 \(T_2\) 是 \(T_1\) 的等式保守扩展，只需满足上述定理中的第三个条件。

### **示例 3.2.23（模型）** 再次考虑示例 2.2.15 中的理论 \(T_2\) 及其在示例 3.2.1 和 3.2.20 中的推导系统。不难验证，该系统符合定义 3.2.5 中定义的路径格式。因此，定理 3.2.7（同相定理）表明，双模拟相等是诱导的迁移系统代数上的同相关系。这反过来意味着，模双模拟相等的商代数是定义良好的。设 \(\mathbf{M}_2\) 为该商代数。结果表明，该代数是 \(T_2\) 的一个模型。

### **定理 3.2.24（\(T_2\) 的健全性）** 前一示例中的代数 \(\mathbf{M}_2\) 是理论 \(T_2\) 的一个模型，使用定义 2.3.18（商代数）中解释的常量 \(\mathbf{0}\) 和函数 \(\mathbf{s}\)、\(\mathbf{a}\)、\(\mathbf{m}\) 及 \(\mathbf{e}\) 的标准解释。

**证明** 根据定义 2.3.8（模型），必须证明，对于 \(T_2\) 的每个公理 \(s = t\)，都有 \(\mathbf{M}_2 \models s = t\)。已经存在于 \(T_1\) 中的公理的证明可直接从定理 3.2.9（\(T_1\) 的健全性）和练习 3.2.7 的证明中得出。\(T_2\) 中新增的公理 PA5 和 PA6 的证明基于以下两个双模拟关系：

```
{ (\(\mathbf{e}(p, \mathbf{0}), \mathbf{s}(\mathbf{0})\)) | \( p \in C(T_2) \) } \(\cup\) { (\(\mathbf{0}, \mathbf{0}\)) }
```

and

```
{ (\(\mathbf{e}(p, \mathbf{s}(q)), \mathbf{m}(\mathbf{e}(p, q), p)\)) | \( p, q \in C(T_2) \) } \(\cup\) { (\( p, p \)) | \( p \in C(T_2) \) }.
```

证明这两个关系确实是定义 3.1.10 中定义的双模拟关系，留作练习 3.2.8。

将定理 3.2.24 与示例 3.2.22 中的观察相结合，表明定理 3.2.21（保守性）的所有三个条件都已满足。因此，以下命题（即命题 2.2.17 的重述）立即成立。

### **命题 3.2.25（保守性）** 表 2.2 中的理论 \(T_2\) 是表 2.1 中的理论 \(T_1\) 的等式保守基扩展。

当扩展属于特定类型，即当新引入的语法可以从闭合项中消除时，扩展理论的基完备性可以逐步建立。这在下面的定理中表述。

### **定理 3.2.26（基完备性）** 假设 \(D_1 = (\Sigma_1, R_1)\) 和 \(D_2 = (\Sigma_2, R_2)\) 是推导系统。设 \(T_1 = (\Sigma_1, E_1)\) 和 \(T_2 = (\Sigma_2, E_2)\) 为相同签名上的等式理论，且 \(E_1\) 是 \(E_2\) 的子集。如果除了定理 3.2.21（保守性）的条件外，还满足以下条件，则 \(T_2\) 是由 \(D_2\) 诱导的模型的基完备公理化：

- (iv) 理论 \(T_2\) 相对于 \(T_1\) 具有消去性质，即，对于每个闭合 \(\Sigma_2\)-项 \(p\)，存在一个闭合 \(\Sigma_1\)-项 \(q\)，使得 \(T_2 \vdash p = q\)。

让我们再次回到表 2.1 中的理论 \(T_1\) 和表 2.2 中的理论 \(T_2\) 的运行示例。已经论证，这两个理论及其推导系统满足定理 3.2.21（保守性）的条件。命题 2.2.20（消去）表明，理论 \(T_2\) 相对于 \(T_1\) 具有消去性质。因此，以下完备性结果立即从上述定理得出。

### **定理 3.2.27（\(T_2\) 的基完备性）** 理论 \(T_2\) 是模型 \(M_2\) 的基完备公理化，即，对于任何闭合 \(\Sigma_2\)-项 \(p\) 和 \(q\)，\(M_2 \models p = q\) 蕴含 \(T_2 \vdash p = q\)。

不言而喻，基于定理 3.2.26（基完备性）的完备性结果（例如，为定理 3.2.27（\(T_2\) 的基完备性）给出的结果）优于从零开始的完备性结果。因此，本节给出的结果激励了等式理论的模块化设置，从某个最小理论开始，随后定义有趣的扩展。

## 练习

- **3.2.1** 向示例 3.2.1 给出的推导系统添加规则

\[ \frac{p \downarrow^1 \mathbf{0}}{s(p) \downarrow^{ok} \mathbf{0}} \]

证明 \( s(\mathbf{a}(\mathbf{0}, \mathbf{0})) \leftrightarrow s(\mathbf{0}) \) 但 \( s(\mathbf{a}(\mathbf{a}(\mathbf{0}, \mathbf{0}))) \not\leftrightarrow s(\mathbf{0}) \)。因此，双模拟相等不是同相关系。请注意，添加的规则违反了路径格式定义中的第一个子句。

- **3.2.2** 向示例 3.2.1 给出的推导系统添加公理

\[ \mathbf{m}(x, x) \downarrow^{ok} \mathbf{0} \]

证明 \(\mathbf{a}(\mathbf{0}, \mathbf{0}) \neq \mathbf{0}\) 但 \(\mathbf{m}(\mathbf{a}(\mathbf{0}, \mathbf{0}), \mathbf{0}) \neq \mathbf{m}(\mathbf{0}, \mathbf{0})\)。因此，双模拟相等不是同相关系。请注意，添加的规则违反了路径格式定义中的第二个子句。

- **3.2.3** 向示例 3.2.1 给出的推导系统添加公理

\[ \mathbf{a}(x, \mathbf{a}(y, z)) \neq \mathbf{a}(\mathbf{a}(x, y), z). \]

证明 \(\mathbf{a}(\mathbf{0}, \mathbf{0}) \neq \mathbf{0}\) 但 \(\mathbf{a}(\mathbf{a}(\mathbf{0}, \mathbf{0}), \mathbf{0}) \neq \mathbf{a}(\mathbf{0}, \mathbf{0})\)。因此，双模拟相等不是同相关系。请注意，添加的规则违反了路径格式定义中的第二个子句。

- **3.2.4** 向示例 3.2.1 给出的推导系统添加规则

```
p \mapsto 1, x, q \mapsto x
---------------------------
a(p, q) \to 0
```

证明 \(\mathbf{a}(\mathbf{s}(\mathbf{0}, \mathbf{0})) \neq \mathbf{s}(\mathbf{s}(\mathbf{0}))\) 但 \(\mathbf{a}(\mathbf{s}(\mathbf{s}(\mathbf{0})), \mathbf{a}(\mathbf{s}(\mathbf{0}, \mathbf{0}))) \neq \mathbf{a}(\mathbf{s}(\mathbf{s}(\mathbf{0})), \mathbf{s}(\mathbf{0}))\)。因此，双模拟相等不是同相关系。请注意，添加的规则违反了路径格式定义中的第三个子句。

- **3.2.5** 向示例 3.2.1 给出的推导系统添加规则

```
x \mapsto y
-----------
m(x, y) \to 0
```

证明 \(\mathbf{m}(\mathbf{s}(\mathbf{0}, \mathbf{0})) \neq \mathbf{s}(\mathbf{0})\) 但 \(\mathbf{m}(\mathbf{s}(\mathbf{s}(\mathbf{0}), \mathbf{0}), \mathbf{0}) \neq \mathbf{m}(\mathbf{s}(\mathbf{0}), \mathbf{0})\)。因此，双模拟相等不是同相关系。请注意，添加的规则违反了路径格式定义中的第三个子句。

- **3.2.6** 向项推导系统作为唯一规则 \(x \/ 0\) 添加一个新常量 \(1\)。证明该扩展不是操作保守的。

- **3.2.7** 通过证明公理 PA1、PA3 和 PA4 的有效性，完成定理 3.2.9（\(T_1\) 的健全性）的证明。

- **3.2.8** 通过证明为公理 PA5 和 PA6 给出的两个关系是定义 3.1.10 中定义的双模拟关系，完成定理 3.2.24（\(T_2\) 的健全性）的证明。

## 3.3 书目备注

在文献中，迁移系统一词有两种不同的含义：一种是这里给出的含义，另一种是迁移系统空间的含义。迁移系统的概念与语言理论中的自动机密切相关（参见例如 (Linz, 2001)）、CCS 中的同步树（参见例如 (Milner, 1980)）或进程图的概念（参见例如 (Bergstra & Klop, 1985)）。这里给出的双模拟概念源自 (Park, 1981),





### 3.3 书目备注

and is closely related to the notion of strong equivalence from CCS (Hennessy & Milner, 1980). For more information on a game characterization of bisimulation, see (Oguztuzun, 1989). For further information on comparative concurrency semantics, see (Van Glabbeek, 1990).

与 CCS 中的强等价概念密切相关（Hennessy & Milner, 1980）。关于模拟的博弈刻画的更多信息，请参见（Oguztuzun, 1989）。关于比较并发语义的更多信息，请参见（Van Glabbeek, 1990）。

The notion of choice as given in transition systems will, as becomes more clear further on, be subject to influence from outside, from the environment. Non-deterministic choice is a means to show a choice that cannot be influenced. Some theories, like CSP (Hoare, 1985), have two different constructs for the two types of choice.

迁移系统中给出的选择概念，正如后面将更清楚地表明的那样，将受到来自外部、来自环境的影响。非确定性选择是一种展示不可被影响的选择的方式。某些理论，如 CSP（Hoare, 1985），为两种类型的选择提供了两种不同的构造。

This chapter gives an introduction to the theory of structural operational semantics (often abbreviated to SOS). This theory finds its origins in the article (Plotkin, 1981), later reprinted in the special issue (Aceto & Fokkink, 2004), where a lot more information on SOS theory can be found. A good overview of SOS theory is (Aceto et al., 2001). The path format was introduced in (Baeten & Verhoef, 1993). The material on conservative extensions originates in (Verhoef, 1994). For some recent developments in this area, see (Mousavi et al., 2007).

本章介绍结构化操作语义理论（通常缩写为 SOS）。该理论源自文章（Plotkin, 1981），后来重印于特刊（Aceto & Fokkink, 2004），其中可找到大量关于 SOS 理论的更多信息。SOS 理论的良好概述见（Aceto et al., 2001）。路径格式引入于（Baeten & Verhoef, 1993）。关于保守扩展的材料源自（Verhoef, 1994）。关于该领域的一些最新进展，请参见（Mousavi et al., 2007）。

## 4 基本进程理论

### 4.1 引言

Chapter 3 has introduced the notion of transition systems both as an abstract operational model of reactive systems and as a means to give operational semantics to equational theories. The latter has been illustrated by giving an operational interpretation of the equational theory of natural numbers. The aim of this book, however, is to develop equational theories for reasoning about reactive systems. This chapter provides the first simple examples of such theories. Not surprisingly, the semantics of these theories is defined in terms of the operational framework of the previous chapter. For clarity, equational theories tailored towards reasoning about reactive systems are referred to as _process theories_. The objects being described by a process theory are referred to as _processes_. The next two sections introduce a _minimal_ process theory with its semantics. This minimal theory is mainly illustrative from a conceptual point of view. Sections 4.4 and 4.5 provide some elementary extensions of the minimal theory, to illustrate the issues involved in extending process theories. Incremental development of process theories is crucial in tailoring a process theory to the specifics of a given design or analysis problem. The resulting framework is flexible and it allows designers to include precisely those aspects in a process theory that are relevant and useful for the problem at hand. Incremental design also simplifies many of the proofs needed for the development of a rich process theory. The remainder of this book builds upon the simple theory introduced in Sections 4.2 through 4.4. Sections 4.5 and 4.6 present extensions of this basic process theory that provide a basis for the next chapter on recursion. Recursion is essential in any practically useful theory. The final section of this chapter puts everything into the perspective of the relevant literature, and provides pointers for further reading.

第 3 章已将迁移系统概念介绍为反应系统的抽象操作模型，以及为等式理论赋予操作语义的手段。后者已通过给出自然数等式理论的操作解释加以说明。然而，本书的目标是为推理反应系统而发展等式理论。本章提供了此类理论的首批简单示例。毫不奇怪，这些理论的语义是用前一章的操作框架来定义的。为清晰起见，面向推理反应系统而定制的等式理论称为 _进程理论_。进程理论所描述的对象称为 _进程_。接下来的两节介绍一个带有其语义的 _最小_ 进程理论。该最小理论主要从概念角度具有说明性。第 4.4 节和第 4.5 节对最小理论提供了一些基本扩展，以说明扩展进程理论所涉及的问题。进程理论的增量式开发对于将进程理论定制到特定设计或分析问题的具体情况至关重要。由此产生的框架是灵活的，它允许设计师在进程理论中包含恰好那些与手头问题相关且有用的方面。增量式设计还简化了开发丰富进程理论所需的许多证明。本书其余部分建立在第 4.2 节至第 4.4 节中介绍的简单理论之上。第 4.5 节和第 4.6 节介绍了此基本进程理论的扩展，为下一章关于递归的内容奠定基础。递归在任何实用有用的理论中都是必不可少的。本章最后一节将一切置于相关文献的视角中，并提供进一步阅读的指引。

### 4.2 进程理论 MPT

This chapter starts from a very simple process theory MPT(A), where MPT is an abbreviation for Minimal Process Theory and where A is a set of actions (sometimes also referred to as atomic actions). The set of actions is a parameter of the theory. The idea is that terms over the signature of theory MPT(A) specify processes. The signature has one constant, a binary function, and a set of unary functions. Note that it is common practice to refer to functions in the signature of a process theory as operators.

本章从一个非常简单的进程理论 MPT(A) 开始，其中 MPT 是 Minimal Process Theory 的缩写，A 是一组动作（有时也称为原子动作）。动作集是理论的一个参数。其思想是，理论 MPT(A) 签名上的术语指定进程。签名具有一个常量、一个二元函数和一组一元函数。需要注意的是，通常将进程理论签名中的函数称为算子。

- (i) The constant in the signature of MPT(A) is the constant 0, denoting inaction. Process 0 cannot execute any action; in other words, 0 can only deadlock.

- (i) MPT(A) 签名中的常量是常量 0，表示无动作。进程 0 不能执行任何动作；换句话说，0 只能死锁。

- (ii) The signature also has a binary operator +, denoting alternative composition or choice. If x and y are terms over the signature of MPT(A), the process corresponding to term x + y behaves either as x or as y, but not as both. A choice is resolved upon execution of the first action. The inaction constant 0 is the identity element (also called unit element or neutral element) of alternative composition.

- (ii) 签名还具有一个二元算子 +，表示替代组成或选择。如果 x 和 y 是 MPT(A) 签名上的术语，则术语 x + y 对应的进程要么表现为 x，要么表现为 y，但不能同时表现为两者。选择在执行第一个动作时解决。无动作常量 0 是替代组成的单位元（也称为单位元或中性元）。

- (iii) Finally, the signature of theory MPT(A) has, for each action a ∈ A, a unary operator a., denoting action prefix. If x is a term, the process corresponding to a.x executes action a and then proceeds as x. Substituting the inaction constant 0 for x yields the basic process a.0 that can execute an a and then deadlocks.

- (iii) 最后，理论 MPT(A) 的签名为每个动作 a ∈ A 具有一个一元算子 a.，表示动作前缀。如果 x 是一个术语，则 a.x 对应的进程执行动作 a，然后像 x 一样继续。将无动作常量 0 代入 x 得到基本进程 a.0，它可以执行一个 a 然后死锁。

From these descriptions, it is already clear that the theory MPT(A) allows for the specification of simple sequential processes with branching behavior. The latter is obtained via the choice operator. It remains to give the axioms of the equational theory MPT(A). The process theory is axiomatized by four axioms, namely A1, A2, A3, and A6, given in Table 4.1. The naming is not consecutive for historical reasons (see (Baeten & Weijland, 1990)). The table adheres to the format introduced in Section 2.2. Notation (a.)a∈A in the signature of theory MPT(A) means that MPT(A) has a function a. for every a ∈ A.

从这些描述中，已经清楚理论 MPT(A) 允许指定具有分支行为的简单顺序进程。后者是通过选择算子获得的。剩下的就是给出等式理论 MPT(A) 的公理。进程理论由四个公理公理化，即 A1、A2、A3 和 A6，如表 4.1 所示。命名不连续是出于历史原因（参见（Baeten & Weijland, 1990））。表格遵循第 2.2 节引入的格式。理论 MPT(A) 签名中的记号 (a.)a∈A 表示 MPT(A) 对每个 a ∈ A 都有一个函数 a.。

Axioms A1, A2, and A3 express properties of alternative composition. The fact that a choice between x and y is the same as a choice between y and x is reflected by Axiom A1. Axiom A2 expresses that a choice between x and y and z is the same as a choice between choosing between x and y, and z. In both cases, a choice is made between three alternatives. If one has to choose between two identical alternatives, this is the same as not choosing at all; this is expressed by Axiom A3. The three properties of alternative composition reflected by Axioms A1, A2, and A3, are often referred to as commutativity, associativity, and idempotency, respectively. Axiom A6 expresses

公理 A1、A2 和 A3 表达替代组成的性质。x 与 y 之间的选择与 y 与 x 之间的选择相同，这一点由公理 A1 体现。公理 A2 表示 x、y 和 z 之间的选择与在 x 与 y 之间选择以及 z 之间的选择相同。在两种情况下，都在三个替代方案之间做出选择。如果必须在两个相同的替代方案之间做出选择，这等同于根本不做选择；这一点由公理 A3 表达。公理 A1、A2 和 A3 所体现的替代组成的三个性质，通常分别被称为交换律、结合律和幂等律。公理 A6 表达

| Expression | Label |
| :--- | :--- |
| MPT(A) | |
| constant: 0; unary: (a.)a ∈ A; binary: + | |
| x, y, z; | |
| x + y = y + x | A1 |
| (x + y) + z = x + (y + z) | A2 |
| x + x = x | A3 |
| x + 0 = x | A6 |

表 4.1. 进程理论 MPT(A)。

that in the context of a choice deadlock is avoided as long as possible. It is not allowed to choice for inaction if there is still an alternative. Stated mathematically, the inaction constant is an identity element for alternative composition. To improve readability, terms over the signature of some process theory T are simply referred to as T-terms. Furthermore, binding priorities are introduced: Action-prefix operators always bind stronger than other operators; the binary + always binds weaker than other operators. Hence, the term a.x + y, with x and y arbitrary MPT(A)-terms and a an action in A, is in fact the term (a.x) + y; similarly, a.a.x + a.y represents (a.a.x) + (a.y). Using the axioms of the theory MPT(A) and the rules of equational logic presented in Chapter 2, equalities between process terms can be derived.

即在选择的上下文中，死锁被尽可能避免。如果还有替代方案，则不允许选择无动作。从数学上讲，无动作常量是替代组成的单位元。为提高可读性，某些进程理论 T 签名上的术语简称为 T-术语。此外，引入了绑定优先级：动作前缀算子始终比其他算子绑定更强；二元 + 始终比其他算子绑定更弱。因此，术语 a.x + y（其中 x 和 y 为任意 MPT(A)-术语，a 为 A 中的动作）实际上是术语 (a.x) + y；同样，a.a.x + a.y 表示 (a.a.x) + (a.y)。使用理论 MPT(A) 的公理和第 2 章介绍的等式逻辑规则，可以推导出进程术语之间的等式。

### Example 4.2.1 (Proofs in a process theory)

### 示例 4.2.1（进程理论中的证明）

The following derivation is a compact proof of the equality a.x + (b.y + a.x) = a.x + b.y, where a and b are actions in A and x and y are arbitrary MPT(A)-terms:

以下推导给出了等式 a.x + (b.y + a.x) = a.x + b.y 的紧凑证明，其中 a 和 b 是 A 中的动作，x 和 y 是任意 MPT(A)-术语：

```
MPT(A) |- a.x + (b.y + a.x) = a.x + (a.x + b.y)
= (a.x + a.x) + b.y = a.x + b.y.
```

The above example shows how a process theory can be used to reason about the equivalence of processes. This is one of the main objectives of a process theory. Another major objective of a process theory is that it serves as a means to specify processes.

上述示例展示了如何使用进程理论来推理进程的等价性。这是进程理论的主要目标之一。进程理论的另一个主要目标是，它作为指定进程的手段。

### Example 4.2.2 (The lady or the tiger?)

### 示例 4.2.2（美女还是老虎？）

Recall Example 3.1.9 from the previous chapter, describing a situation where a prisoner is confronted with two closed doors, one hiding a dangerous tiger and the other hiding a beautiful lady. The described situation can be modeled by a process term using the three actions introduced in Example 3.1.9, namely the term

回顾前一章中的示例 3.1.9，描述了一个囚犯面对两扇关闭的门的情况，一扇门后藏着一只危险的老虎，另一扇门后藏着一位美丽的女士。所描述的情况可以使用示例 3.1.9 中引入的三个动作的进程术语来建模，即术语

```
open.eat.0 + open.marry.0. (4.2.1)
```

This term describes that after opening a door the prisoner is confronted with

该术语描述了打开一扇门后，囚犯面临着



要么是老虎，要么是小姐。他没有选择权；事实上，选择一旦他打开一扇门就已经做出，而这正是所期望的情况。在前一章中，这种选择被称为非确定性选择。

在示例 3.19 中，所描述的情况已在图 3.3 的最左侧转换系统中捕获。术语 (4.2.1) 对应于这个转换系统，终止行为除外。在示例 3.19 中，对成功终止和不成功终止进行了区分，分别通过终止状态和死锁状态来表达。进程理论 MPT(A) 没有区分这两种终止行为的可能性。终止由不作为常量 0 指定。在下一节中，给出了 MPT(A) 的模型，可以清楚地看出 0 对应于不成功终止。在第 4.4 节中，理论 MPT(A) 被扩展了一个新常量，允许指定成功终止。

在示例 3.19 中，讨论了第二个转换系统，即图 3.3 的最右侧转换系统。除了终止行为，这个转换系统也可以指定为一个 MPT(A)-术语：

open.(cat + 0 + marry.0) (4.2.2)

出于与示例 3.19 中给出的相同原因，术语 (4.2.1) 和 (4.2.2) 描述了不同的情况。因此，希望这两个术语不可推导相等。

将上述示例中的最后一个观察结果推广意味着，形式为 a.(x + y) 和 a.x + a.y 的术语（其中 a 是一个动作，x 和 y 是任意但不同的术语）不应可推导相等（除非 x 和 y 可推导相等）。事实证明，一般等式 a.(x + y) = a.x + a.y 确实不能从理论 MPT(A) 推导（参见练习 4.3.7）。换句话说，动作前缀不分配于替代组合。

在术语 a.x + a.y 中，对 x 或 y 最终执行之间的选择是在执行 a 时做出的，而在 a.(x + y) 中，这个选择是在执行 a 之后做出的。在第 3.1 节的术语中，这两个术语指定了具有不同分支结构的进程。因此，（至少某些）具有不同分支结构的进程在理论 MPT(A) 中不能被证明相等。在下一节中，基于前一章引入的语义域，给出了 MPT(A) 的一个模型。事实证明，MPT(A) 中的可推导性与语义域中的双模相似性一致。

在第 3.1 节中，已经提到，并不总是需要区分仅在分支结构上有所不同的进程。在语义域中，这转化为在转换系统上选择另一种等价关系。在进程理论 MPT(A) 的框架内，可以将动作前缀对选择的分配律作为公理添加到理论中。一般来说，必须以这样的方式设计进程理论，使得理论中的可推导性与所需的语义等价一致。在第 1 章中，双模相似性被选为基本语义等价。因此，动作前缀对选择的分配律未作为公理包含在理论 MPT(A) 中。请注意，这符合本节旨在发展最小进程理论的目标。通过从最小理论 MPT(A) 中省略动作前缀对选择的分配律，保留了在必要或可取时添加它的自由。当然，这样做对语义域有影响，因为需要一种不同的转换系统等价关系来构建扩展理论的模型。第 12 章探讨了许多有趣的公理，当它们被包含在进程理论中时，会导致不同的语义等价。

## 练习

- 4.2.1 证明 MPT(A) 的三个公理 A1、A2 和 A3 等价于以下 *两个* 公理：
  
  (x + y) + z = (y + z) + x A2'
  x + x = x A3
  
  （其中 x、y、z 为 MPT(A)-术语）。
  
  （提示：首先证明交换律（A1）可从 A2' 和 A3 推导。）

- 4.2.2 证明 MPT(A) 的三个公理 A1、A2 和 A3 等价于以下两个公理：
  
  (x + y) + z = y + (z + x) A2''
  x + x = x A3
  
  （其中 x、y、z 为 MPT(A)-术语）。
  
  （提示：与前一题类似，首先证明交换律。多次使用此结果以证明结合律。）

- 4.2.3 对于任意（开放）MPT(A)-术语 x 和 y，定义 x ≤ y 当且仅当 MPT(A) ⊢ x + y = y；如果 x ≤ y，则称 x 为 y 的 *和项*。其思想是，和项 x 描述了术语 x 的替代项的一个（不一定是严格的）子集，因此可以将其添加到 y 中而不会本质上改变进程。
  
  - (a) 证明对于术语 x 和 y，x ≤ y 当且仅当存在一个术语 z 使得 MPT(A) ⊢ x + z = y。
  - (b) 证明 ≤ 是一个偏序关系，即：
    - 1. \(\le\) 具有自反性（对于所有术语 \(x\)，\(x \le x\)），
    - 2. \(\le\) 具有反对称性（对于所有 \(x, y\)，\(x \le y\) 且 \(y \le x\) 蕴含 MPT(A) ⊢ \(x = y\)），
    - 3. \(\le\) 具有传递性（对于所有 \(x, y, z\)，\(x \le y\) 且 \(y \le z\) 蕴含 \(x \le z\)）。
  - (c) 给出两个闭合 MPT(A)-术语 \(p\) 和 \(q\) 的示例，使得不满足 \(p \le q\) 且不满足 \(q \le p\)。
  - (d) 证明对于任意术语 \(x, y, z\)，\(x \le y\) 蕴含 \(x + z \le y + z\)。
  - (e) 给出两个闭合 MPT(A)-术语 \(p\) 和 \(q\) 的示例，使得 \(p \le q\) 但不满足 \(a.p \le a.q\)（其中 \(a \in A\)）。

## 4.3 术语模型

在上一节中，介绍了进程理论 MPT(A)，其中 \(A\) 是动作集。本节按照第 2.3 节解释的概念，介绍了该等式理论的一个模型。该模型使用第 3 章的语义框架构建。

构建此模型的起点是所谓的 *术语代数*。理论 MPT(A) 的术语代数以所有闭合 MPT(A)-术语的集合为其宇宙。术语代数的常量和函数是 MPT(A) 的常量和函数。代数域上的恒等关系是术语的语法等价性（记为 \(\equiv\)；参见定义 2.2.3 (Terms)）。术语代数本身不是 MPT(A) 的模型。原因是术语的语法等价性与由 MPT(A) 的公理定义的可推导性不一致。可以通过将术语代数的域（即闭合 MPT(A)-术语）转换为定义 3.1.1 中定义的转换系统空间，将其转化为一个模型。因此，定义 3.1.10 中定义的双模相似性成为闭合 MPT(A)-术语上的一个等价关系。如前所述，事实证明双模相似性是一个合适的等价关系，与 MPT(A) 中的可推导性相匹配。证明双模相似性是术语代数上的一个同余关系。模双模相似性的术语代数被证明是 MPT(A) 的一个模型，称为术语模型。最后，证明进程理论 MPT(A) 是术语模型的一个基完全公理化。

其余部分经常使用记号 \(C(T)\) 表示进程理论 \(T\) 的签名上的闭合术语集。（注意，这略微推广了定义 2.2.3 (Terms) 中引入的闭合术语记号。）

**定义 4.3.1（术语代数）** 代数 \(\text{P}(\text{MPT}(A)) = (\mathcal{C}(\text{MPT}(A)), +, (a.\_)_{a \in A}, 0)\) 称为理论 MPT(A) 的 *术语代数*。回顾定义 2.2.3 (Terms)，语法等价性 \(\equiv\) 是该代数域 \(\mathcal{C}(\text{MPT}(A))\) 上的恒等关系。

术语代数不是进程理论 \(\text{MPT}(A)\) 的模型，假设恒等函数作为 \(\text{MPT}(A)\) 的签名到 \(\text{P}(\text{MPT}(A))\) 的解释。术语代数没有捕获由 \(\text{MPT}(A)\) 的公理定义的等式。这可以很容易地看出，如下所示。考虑等式 \(a \cdot 0 + a \cdot 0 = a \cdot 0\)，其中 \(a \in A\)。显然，由于公理 A3，\(\text{MPT}(A) \vdash a \cdot 0 + a \cdot 0 = a \cdot 0\)，然而，\(a \cdot 0 + a \cdot 0 \not\equiv a \cdot 0\)。根据定义 2.3.6 (Validity)，这意味着公理 A3 在术语代数 \(\text{P}(\text{MPT}(A))\) 中不成立。作为直接结果，术语代数不是 \(\text{MPT}(A)\) 的模型（参见定义 2.3.8 (Model)）。

构建理论 \(\text{MPT}(A)\) 模型的第二步是将进程术语集合 \(\mathcal{C}(\text{MPT}(A))\) 转换为定义 3.1.1 中定义的转换系统空间。状态集和标签集分别是闭合术语集 \(\mathcal{C}(\text{MPT}(A))\) 和动作集 \(A\)。这一选择的直接结果是，闭合 \(\text{MPT}(A)\)-术语被转换为转换系统。终止谓词 \(\downarrow\) 和（三元）转换关系 \(\rightarrow \cdot \rightarrow\) 通过术语推导系统定义。回顾推导系统在第 3.2 节中讨论。转换关系是从每个原子动作 \(a \in A\) 的二元转换关系 \(\rightarrow \cdot \rightarrow_a\) 家族构建而成。如果 \(p\) 和 \(p'\) 是 \(\mathcal{C}(\text{MPT}(A))\) 中的闭合术语，直观上，\(p \xrightarrow{a} p'\) 当且仅当 \(p\) 可以执行动作 \(a\) 并由此转换为 \(p'\)。定义终止谓词和转换关系的推导系统在表 4.2 中给出。推导系统的表格呈现方式与第 2 章概述的等式理论呈现方式类似。与等式理论 \(T\) 对应的术语推导系统称为 \(\text{TDS}(T)\)。表 4.2 的第一项给出了术语推导系统的签名。第二项包含推导规则。正在构建的转换系统空间的终止谓词和三元转换关系定义为满足这些推导规则的最小集合和关系，如定义 3.2.3（由推导系统诱导的转换系统空间）中所述。

第一条推导规则（实际上具有空前提集，因此如第 3.2 节所述也被称为公理）指出，任何进程术语 \(a \cdot p\)，其中 \(a\) 是动作，\(p\) 是另一个进程术语，可以执行原子动作 \(a\) 并由此转换为进程术语 \(p\)。其他两条推导规则说明，进程术语 \(p + q\) 可以执行来自 \(p\) 的动作或来自 \(q\) 的动作。因此，替代项消失，不再可以执行。由于理论 \(\text{MPT}(A)\) 的术语推导系统没有任何终止规则，终止谓词



TDS(MPT(A))

| | | |
|---|---|---|
| TDS(MPT(A)) | | |
| 常量: 0; 一元: (a...); 二元: . + . : | | |
| x, x', y, y': | | |
| a.x → x | x \xrightarrow{a} x' | y \xrightarrow{a} y' |
| | x + y \xrightarrow{a} x' | x + y \xrightarrow{a} y' |

表 4.2. MPT(A) 的项推演系统（其中 a ∈ A）。

becomes the empty set. This means that successful termination is not possible, which corresponds to the intuitive explanations given earlier.

**示例 4.3.2（封闭 MPT(A)-项的迁移系统）** 例如，图 4.1 显示了由进程项 a.b.0 和 a.b.0 + a.(b.0 + b.0) 诱导的迁移系统。请注意，这两个项可推导相等，而这两个迁移系统显然不相同。然而，可以直接证明这两个迁移系统是双模相似的（参见第 3.1 节）。请注意，由封闭 MPT(A)-项诱导的任何迁移系统都是正则迁移系统（参见定义 3.1.15），不包含任何循环（即，从任何状态出发，该状态不能通过非空步骤序列到达）。封闭 MPT(A)-项对应正则迁移系统的事实是第 5.8 节中证明的定理 5.8.2 的直接结果。这些迁移系统不能包含循环的事实源自本章后面证明的定理 4.5.4。

![](img/619ff34883e27f18a1edbc94b2635249_91_0.png)

图 4.1. 迁移系统 a.b.0 和 a.b.0 + a.(b.0 + b.0)。

此时，定义 4.3.1 的项代数 P(MPT(A)) 已被转化为迁移系统空间。在其余部分，像 P(MPT(A)) 这样的项代数也被称为迁移系统代数。这隐含地假设项代数伴随着一个定义迁移系统空间的项推演系统。从上下文中总是清楚所指的是哪个项推演系统。

项代数 P(MPT(A)) 已被转化为迁移系统空间这一事实的一个结果是，双模相似性作为封闭项上的等价关系被继承。已经多次提示，MPT(A) 中的可推导性捕捉了与双模相似性相同的等价概念。此时，可以更加精确。可以证明，两个封闭项可推导相等当且仅当诱导的迁移系统是双模相似的。让我们更详细地考察双模相似性和可推导性之间的关系。

回顾定义 2.2.8（可推导性）中的上下文规则。该规则在等式推导中起着关键作用。它意味着项可以在任意上下文中被可推导相等的项替换。如果双模相似性和可推导性被认为是“相同”的等价概念，那么等式逻辑中的上下文规则在某种意义上也必须对双模相似性有效。事实证明，定义 2.3.16 中定义的同余关系概念就是上下文规则所期望的等价物。

### 定理 4.3.3（同余）。

双模相似性是迁移系统代数 P(MPT(A)) 上的同余。

证明 使用定理 3.2.7（同余定理），证明是平凡的，因为很容易看出表 4.2 的推演系统是路径格式，如定义 3.2.5 所定义。

不幸的是，推演系统不总是路径格式，这意味着有时可能需要直接从同余关系的定义（即定义 2.3.16）来证明同余结果。为了说明这样的证明，这里也给出了该证明。定义 2.3.16 对一个关系（在此例中为双模相似性）提出了两个要求。第一个要求是双模相似性是一个等价关系。从定理 3.1.13 已知双模相似性是一个等价关系。因此，为了证明双模相似性是 P(MPT(A)) 上的同余，只需证明对于 P(MPT(A)) 的每个 n 元（n >= 1）函数 f 以及所有 p_1, ..., p_n, q_1, ..., q_n ∈ C(MPT(A))，p_1 ⇔ q_1, ..., p_n ⇔ q_n 蕴含 f(p_1, ..., p_n) ⇔ f(q_1, ..., q_n)。

考虑二元函数 +。假设 p_1 ⇔ q_1 和 p_2 ⇔ q_2，其中 p_1, p_2, q_1, q_2 ∈ C(MPT(A))。按定义，这意味着存在双模关系 R_1 和 R_2，使得 (p_1, q_1) ∈ R_1 且 (p_2, q_2) ∈ R_2。定义关系 \( R \) 如下：\( R = R_1 \cup R_2 \cup \{(p_1 + p_2, q_1 + q_2)\} \)。可以证明关系 \( R \) 是一个双模关系。需要证明 \( R \) 对关系中的每一对进程项都满足定义 3.1.10（双模相似性）的转移条件。\( R \) 中属于 \( R_1 \) 或 \( R_2 \) 元素的进程项对显然满足转移条件，因为 \( R_1 \) 和 \( R_2 \) 是满足这些条件的双模关系。因此，只需证明进程项对 \( (p_1 + p_2, q_1 + q_2) \) 满足转移条件。仅证明了条件 (i)；条件 (ii) 来自定义 3.1.10（双模相似性）中的对称性。由于 \( \mathcal{C}(\text{MPT}(A)) \) 中的项不能成功终止，转移条件 (iii) 和 (iv) 平凡地满足。

- (i) 假设对于某些 \( a \in A \) 和 \( p' \in \mathcal{C}(\text{MPT}(A)) \)，有 \( p_1 + p_2 \xrightarrow{a} p' \)。必须证明存在 \( q' \in \mathcal{C}(\text{MPT}(A)) \) 使得 \( q_1 + q_2 \xrightarrow{a} q' \) 且 \( (p', q') \in R \)。检查表 4.2 中的推导规则可知，\( p_1 + p_2 \xrightarrow{a} p' \) 必然源于 \( p_1 \xrightarrow{a} p' \) 或 \( p_2 \xrightarrow{a} p' \) 的事实。在第一种情况下，\( R_1 \) 是关联项 \( p_1 \) 和 \( q_1 \) 的双模关系这一事实得出存在项 \( q' \in \mathcal{C}(\text{MPT}(A)) \) 使得 \( q_1 \xrightarrow{a} q' \) 且 \( (p', q') \in R_1 \)；在第二种情况下，出于类似原因，存在某个 \( q' \) 使得 \( q_2 \xrightarrow{a} q' \) 且 \( (p', q') \in R_2 \)。因此，在两种情况下，都存在 \( q' \in \mathcal{C}(\text{MPT}(A)) \) 使得 \( q_1 + q_2 \xrightarrow{a} q' \) 且 \( (p', q') \in R \)。

双模相似性关于动作前缀算子是同余的证明留作练习（练习 4.3.3）。

上述定理意味着封闭项上的双模相似性遵循等式逻辑的规则。它为前一节中进程理论 \(\text{MPT}(A)\) 的项模型定义提供了基础。项模型实际上是一个商代数，即关于双模相似性的项代数商（参见定义 2.3.18（商代数））。

**定义 4.3.4（项模型）** 进程理论 \(\text{MPT}(A)\) 的项模型是商代数 \(\mathsf{P}(\text{MPT}(A)) /_{\equiv_\approx}\)，其中 \(\mathsf{P}(\text{MPT}(A))\) 是定义 4.3.1 中定义的项代数。

代数 \(\mathsf{P}(\text{MPT}(A)) /_{\equiv_\approx}\) 的宇宙中的元素称为进程。在项模型中，进程是关于双模相似性的封闭项的等价类。可以证明，双模相似性与可从进程理论 \(\text{MPT}(A)\) 的等式中得到的等式之间存在强烈的对应关系：（1）任何两个可推导相等的 \(\text{MPT}(A)\)-项在项模型中解释时落入同一等价类，以及（2）任何两个双模相似的封闭 \(\text{MPT}(A)\)-项也可推导相等。在第 2 章中，第一个概念已被引入为健全性（参见定义 2.3.8

## 4.4 项模型

（模型。），而第二个性质被称为地面完备性（定义 2.3.23）。为了证明 MPT(A) 对项模型的健全性和地面完备性，需要将 MPT(A) 的常量和函数解释为项模型中的相应内容。模型的构造允许非常直接的解释。常量 0 映射到等价类 [0]_\leftrightarrow，而每个算子都按照定义 2.3.18（商代数）映射到 P(MPT(A))/_\leftrightarrow 中的相应函数。在其余部分，始终假设使用此标准解释；因此，在各种记法中尽可能省略它。

### 定理 4.3.5（健全性）。

进程理论 MPT(A) 是代数 P(MPT(A))/_\leftrightarrow 的健全公理化，即 P(MPT(A))/_\leftrightarrow |= MPT(A)。

证明 根据定义 2.3.8（模型），必须证明对于 MPT(A) 的每个公理 s = t，都有 P(MPT(A))/_\leftrightarrow |= s = t。下面给出了公理 A6 的证明；其他公理的证明留作练习（练习 4.3.4）。

回顾第 2.3 节中引入的关于商代数的记法。设 p 是 C(MPT(A)) 中的一个封闭项。根据定义 2.3.6（有效性），必须证明 [p]_\leftrightarrow + [0]_\leftrightarrow = [p]_\leftrightarrow。定义 2.3.18（商代数）意味着必须证明 [p + 0]_\leftrightarrow = [p]_\leftrightarrow，因此 p + 0 \leftrightarrow p。

只需给出一个包含所有封闭 MPT(A)-项 p 的对 (p + 0, p) 的进程项上的双模关系即可。设 R = {(p + 0, p) | p \in C(MPT(A))} \cup {(p, p) | p \in C(MPT(A))}。必须证明 R 的所有元素都满足定义 3.1.10（双模相似性）的转移条件。转移条件对于所有封闭项的对 (p, p) 平凡地成立。因此，只需考虑形式为 (p + 0, p) 且 p \in C(MPT(A)) 的 R 元素。设 (p + 0, p) 为这样的一个元素。转移条件 (iii) 和 (iv) 平凡地满足，因为封闭 MPT(A)-项不能成功终止。

- (i) 假设对于某些 a \in A 和 p' \in C(MPT(A))，有 p + 0 \xrightarrow{a} p'。通过检查表 4.2 中的推导规则，很容易得出必然有 p \xrightarrow{a} p'。事实 (p', p') \in R 证明了这种情况。

- (ii) 假设对于某些 a \in A 和 p' \in C(MPT(A))，有 p \xrightarrow{a} p'。应用表 4.2 的左下角推导规则得出 p + 0 \xrightarrow{a} p'。由于 (p', p') \in R，此转移条件也得到满足。

上述定理有两个直接推论。





### 推论 4.3.6 (健全性)
令 s 和 t 为 MPT(A)-项。若 MPT(A) \vdash s = t，则 P(MPT(A)) / \leftrightarrow \vdash s = t。

### 推论 4.3.7 (健全性)
令 p 和 q 为两个闭合 MPT(A)-项。若 MPT(A) \vdash p = q，则 p \Leftrightarrow q。

最后这个推论指出，通过使用进程理论对闭合项进行推理，只有双模相等的项才能被证明等价。在假设模型捕捉了关于进程的适当直觉（例如，关于动作执行的操作直觉）的前提下，该属性保证用于推导等式的等式理论不会导致错误。该属性的逆命题，即地面完备性，假设进程理论足够强，能够推导出闭合项之间的所有双模相等。也就是说，假设两个闭合 MPT(A)-项 p 和 q 是双模相等的，可以证明 p 和 q 也是可推导相等的，即 MPT(A) \vdash p = q。下面给出的地面完备性证明的思路是，通过中间结果 MPT(A) \vdash p = p + q 和 MPT(A) \vdash p + q = q 来证明 MPT(A) \vdash p = q。显然，这些中间结果蕴含 MPT(A) \vdash p = p + q = q。要理解这一思路背后的直觉，请回顾练习 4.2.3 中引入的和项概念。地面完备性证明的关键思想是，如果 p 和 q 是双模相等的，那么 p 的每个和项必须是 q 的和项，反之亦然。这意味着 p 作为一个整体可以被视为 q 的一个和项，q 作为一个整体可以被视为 p 的一个和项，这对应于上述提到的中间结果。

地面完备性证明需要以下两个引理。

### 引理 4.3.8 (迈向完备性)
令 p 为闭合 MPT(A)-项。若存在闭合项 p' 和 a \in A 使得 p \rightarrow p'，则 MPT(A) \vdash p = a.p' + p。

证明 该属性通过对 p 的结构进行归纳来证明。

- (i) p == 0。此情况不可能发生，因为 0 \not\rightarrow。
- (ii) 对于某些 b \in A 和闭合项 p'，p == b.p'。假设 p \rightarrow p' 蕴含 b == a 且 p' == p'。因此，MPT(A) \vdash p = p + p = b.p' + p = a.p' + p。
- (iii) 对于某些闭合项 p_1 和 p_2，p == p_1 + p_2。由 p \rightarrow p' 可知，p_1 \rightarrow p' 或 p_2 \rightarrow p'。由归纳假设，(1) p_1 \rightarrow p' 蕴含 MPT(A) \vdash p_1 = a.p' + p_1，(2) p_2 \rightarrow p' 蕴含 MPT(A) \vdash p_2 = a.p' + p_1。若 p_1 \rightarrow p'，则 MPT(A) \vdash p = p_1 + p_2 = (a.p' + p_1) + p_2 = a.p' + (p_1 + p_2) = a.p' + p。若 p_2 \rightarrow p'，则 MPT(A) \vdash p = p_1 + p_2 = p_1 + (a.p' + p_2) = a.p' + (p_1 + p_2) = a.p' + p。

## 4.5 项模型

### 引理 4.3.9
令 p、q 和 r 为闭合 MPT(A)-项。若 (p + q) + r \leftrightarrow r，则 p + r \leftrightarrow r 且 q + r \leftrightarrow r。

证明 参见练习 4.3.5。

### 定理 4.3.10 (地面完备性)
理论 MPT(A) 是项模型 P(MPT(A))/\leftrightarrow 的地面完备公理化，即，对于任何闭合 MPT(A)-项 p 和 q，P(MPT(A))/\leftrightarrow \models p = q 蕴含 MPT(A) \vdash p = q。

证明 假设 P(MPT(A))/\leftrightarrow \models p = q，即 p \leftrightarrow q。必须证明 MPT(A) \vdash p = q。只需证明，对于所有闭合 MPT(A)-项 p 和 q，

p + q \leftrightarrow q 蕴含 MPT(A) \vdash p + q = q

以及，对于所有闭合 MPT(A)-项 p 和 q，

p \leftrightarrow p + q 蕴含 MPT(A) \vdash p = p + q。

这些性质足以证明定理，理由如下。假设性质 (4.3.1) 和 (4.3.2) 成立。若 p \leftrightarrow q，则由双模相等的自反性（即 p \leftrightarrow p 且 q \leftrightarrow q）以及双模相等是 P(MPT(A)) 上的合同这一事实，可得 p + p \leftrightarrow p + q 和 p + q \leftrightarrow q + q。MPT(A) 对 P(MPT(A))/\leftrightarrow 的健全性，更具体地说是公理 A3 的有效性，蕴含 p + p \leftrightarrow p 和 q + q \leftrightarrow q。利用双模相等的对称性和传递性，可得 p \leftrightarrow p + q 和 p + q \leftrightarrow q。因此，性质 (4.3.2) 和 (4.3.1) 分别得出 MPT(A) \vdash p = p + q 和 MPT(A) \vdash p + q = q。这些最后的结果可以组合起来证明 MPT(A) \vdash p = p + q = q。

性质 (4.3.1)，即对于所有闭合 MPT(A)-项 p 和 q，p + q \leftrightarrow q 蕴含 MPT(A) \vdash p + q = q，通过对闭合项 p 和 q 中符号总数（计算常量和动作前缀算符）进行归纳来证明。性质 (4.3.2) 的证明类似，因此省略。

归纳证明如下。假设对于某些闭合 MPT(A)-项 p 和 q，p + q \leftrightarrow q。归纳的基例对应于 p 和 q 中符号总数等于二的情况，即 p 和 q 都等于 0。利用公理 A3，显然可得 MPT(A) \vdash 0 + 0 = 0，从而证明了基例。归纳步骤的证明基于项 p 的结构进行情况分析。

- (i) 假设 p == 0。由表 4.1 中的公理可直接得出 MPT(A) \vdash p + p + q = 0 + q = q + 0 = q。
- (ii) 假设对于某些 a \in A 和闭合项 p'，p == a.p'。则 p \xrightarrow{a} p'，因此 p + q \xrightarrow{a} p'。由于 p + q == q，也存在某个闭合项 q' 使得 q \xrightarrow{a} q' 且 p' == q'。根据引理 4.3.8（迈向完备性），MPT(A) \vdash q = a.q' + q。由 p' == q'，如同本定理证明的第一部分，可得 p' + q == q' 且 q' + p' == p'，进而由归纳假设，MPT(A) \vdash p' + q' = q' 且 MPT(A) \vdash p' + p' = p'。结合这两个结果，得 MPT(A) \vdash p' + q' = p' + p' = p' + q' = q'。最后，MPT(A) \vdash p + q = a.p' + q = a.q' + q = q。
- (iii) 假设对于某些闭合项 p_1 和 p_2，p == p_1 + p_2。由于 (p_1 + p_2) + q == q，根据引理 4.3.9，p_1 + q == q 且 p_2 + q == q。因此，由归纳假设，MPT(A) \vdash p_1 + q = q 且 MPT(A) \vdash p_2 + q = q。结合这些结果，得 MPT(A) \vdash p + q = (p_1 + p_2) + q = p_1 + (p_2 + q) = p_1 + q = q，从而完成证明。

### 推论 4.3.11 (地面完备性)
令 p 和 q 为任意闭合 MPT(A)-项。若 p \leftrightarrow q，则 MPT(A) \vdash p = q。

此时一个有趣的观察是，本节构造的项模型与等式理论 MPT(A) 的初始代数（定义见定义 2.3.26 和定义 2.3.19）是同构的。练习 4.3.6 要求证明这一事实。

## 练习

- 4.3.1 考虑项 $a.(b.(c.0 + d.0))$、$a.(b.c.0 + b.d.0)$ 和 $a.b.c.0 + a.b.d.0$。按照图 4.1 的示例，给出这些项的迁移系统。
- 4.3.2 考虑项 $a.c.0 + b.d.0$ 和 $a.c.0 + b.c.0$。给出这些项的迁移系统。
- 4.3.3 证明双模相等是定义 4.3.1 中定义的项代数 $\mathbb{P}(\text{MPT}(A))$ 上动作前缀算符 $a. (a \in A)$ 的合同，即完成定理 4.3.3（合同性）的第二个证明。
- 4.3.4 通过证明公理 A1 至 A3 的有效性，完成定理 4.3.5（健全性）的证明。
- 4.3.5 证明引理 4.3.9。
- 4.3.6 给出进程理论 MPT(A) 的初始代数（参见定义 2.3.19）。证明该代数与定义 4.3.4 中给出的项模型同构。
- 4.3.7 考虑表 4.1 中的进程理论 MPT(A)。证明 *不* MPT(A) \vdash a.x + a.y = a.(x + y)（其中 a \in A 且 x、y 为项）。（提示：构造一个不验证该等式的理论 MPT(A) 的模型）。
- 4.3.8 证明项 a.(0 + 0) + a.0 和 a.0 + a.0 的迁移系统不是同构的（如练习 3.1.10 所定义），而 a.(0 + 0) 和 a.0 是同构的。这意味着同构性不是代数 P(MPT(A)) 上的合同关系。可以通过允许迁移系统中的状态被迁移系统空间中的同构状态替换，将同构性转化为合同关系。证明以这种方式将同构性转化为合同关系，正好得到双模相等，即，两个迁移系统是双模相等的，当且仅当它们通过将一些可达状态替换为同构状态而变得同构。

## 4.4 空进程

进程理论 MPT(A) 是一个*最小*理论；在其中无法表达太多内容。无法处理的一个方面是成功终止。第 3 章的语义框架区分了终止状态和死锁状态；在 MPT(A) 中无法做出这种区分。此问题已在示例 3.1.9 和 4.2.2（公主还是老虎？）中讨论，说明从规范角度来看，这种区分是有意义的。成功终止与不成功终止之间的区别在引入第 6 章的顺序组成时也被证明是必不可少的。

为了便于描述进程，通常的做法是采用现有的进程理论，并添加一个常量或一个算符以及公理。扩展有两种类型。第一种扩展仅允许比以前更方便地描述某些进程。第二种扩展可能允许描述在原始理论中无法描述的进程。第 4.5 节讨论了第一种类型的扩展；本节讨论了第二种类型的扩展，即允许区分成功终止和不成功终止的扩展。

为了表达成功终止，引入了新常量 1，称为空进程或终止常量。将空进程 1 扩展到进程理论 MPT(A) 中，得到进程



理论 BSP(A)，即基本顺序进程理论。本节给出了等式理论及其项模型。

表 4.3 定义了进程理论 BSP(A)。MPT(A) 的签名与 BSP(A) 的签名之间的唯一区别是常量 1。BSP(A) 的公理正是 MPT(A) 的公理，如表 4.1 所示。表 4.3 的布局遵循第 2 章中规定的规则。第一个条目正式声明 BSP(A) 是 MPT(A) 的扩展。第二个条目引入了新常量，而表格的主要部分给出了附加公理，本例中无此类公理。

| | |
|---|---|
| BSP(A) | |
| MPT(A); | |
| 常量: 1; | |
| - | |

表 4.3. 进程理论 BSP(A).

将空进程加入进程理论 MPT(A) 从而得到进程理论 BSP(A) 的扩展扩大了可用于指定进程的项集合。指定进程的项是进程理论中的闭项。显然，闭 BSP(A)-项的集合严格大于闭 MPT(A)-项的集合。一个需要回答的问题是，这种扩展是否确实扩大了进程理论中可指定的进程集合。如果是，则进程理论的表达能力有所提高。如果不是，则可以指定相同的进程集合，但以更多语法上不同的方式。后者因此可以被视为一种出于便利的扩展。

在本例中，不难看出表达能力有所提高。包含 1 出现的项永远不会等于不包含 1 的项；检查（MPT(A) 的）公理可以轻易看出这一点。因此，任何在 BSP(A) 签名上但不在 MPT(A) 签名上的项，都不能推导出等于在 MPT(A) 签名上的项。应当注意，可推导相等的闭项必须在给定的等式理论模型中指代同一个进程。不可推导相等的闭项可用于指定不同的进程。事实上，总是可以构造一个模型，其中不可推导相等的闭项指定不同的进程（例如，定义 2.3.19 中定义的初始代数）。因此，由于任何闭 MPT(A)-项都是闭 BSP(A)-项，并且存在不可推导等于闭 MPT(A)-项的闭 BSP(A)-项，BSP(A) 的表达能力严格大于 MPT(A) 的表达能力。这一事实由以下事实得到证实：BSP(A) 的项模型包含的进程严格多于上一节中给出的 MPT(A) 的项模型。

回顾第 2.2 节中示例 2.2.13 和命题 2.2.20 所引入的消去概念。上述讨论的直接结果是，进程理论 BSP(A) 不具有针对 MPT(A) 的消去属性；也就是说，不可能从 BSP(A)-项中消去空进程常量以得到 MPT(A)-项。尽管如此，可以证明理论 BSP(A) 是理论 MPT(A) 的保守基扩展，如定义 2.2.19 所定义。这保证了理论 BSP(A) 始终可以用于推导闭 MPT(A)-项之间的相等性。

### 定理 4.4.1 (保守基扩展) 进程理论 BSP(A) 是进程理论 MPT(A) 的保守基扩展。

证明 回顾定义 2.2.19，它规定了两个证明义务。按定义，BSP(A) 的签名包含 MPT(A) 签名的元素，BSP(A) 的公理是 MPT(A) 的公理。这证明了 BSP(A) 是 MPT(A) 的扩展，如定义 2.2.14 所定义，意味着它也是定义 2.2.18 中所定义的基扩展。这满足了定义 2.2.19 的第一个证明义务。因此，仍需证明对于所有闭 MPT(A)-项 p 和 q，BSP(A) |- p = q 蕴含 MPT(A) |- p = q。假设给出了 BSP(A) |- p = q 的证明。由于 p 和 q 都不包含任何 1 的出现，并且 BSP(A) 的公理使得任何包含 1 出现的项只能等于也包含 1 出现的项，因此 BSP(A) |- p = q 的证明中不出现任何包含 1 出现的项。换句话说，BSP(A) |- p = q 的证明中出现的所有项都是 MPT(A)-项。这意味着 BSP(A) |- p = q 的证明也是 MPT(A) |- p = q 的证明，从而完成证明。

图 4.2 可视化了理论 BSP(A) 是 MPT(A) 的保守基扩展这一事实。此时，该图非常简单，可能被视为多余。然而，在后续内容中，该图将被逐步扩展，以展示本书中引入的各种进程理论之间的关系。

仍需为 BSP(A) 提供一个模型。与进程理论 MPT(A) 的情况一样，可以定义一个项模型。从项代数出发，使用项推导系统定义常量和算符的含义。这个项推导系统是第 3.3 节中给出的 MPT(A) 项推导系统的扩展。项模型是项代数关于双模相似的商代数。第一步是定义闭 BSP(A)-项的项代数。

![](img/619ff34883e27f18a1edbc94b2635249_101_0.png)

图 4.2. BSP(A) 是 MPT(A) 的保守基扩展。

### 定义 4.4.2 (项代数) BSP(A) 的项代数是代数 P(BSP(A)) = (C(BSP(A)), +, (a._)_{a \in A}, 0, 1)。

构建模型的下一步是将闭项集合转换为过渡系统空间（参见定义 3.1.1）。状态集和标签集分别是闭项集合 C(BSP(A)) 和动作集 A。三元过渡关系 \(\rightarrow \subseteq C(BSP(A)) \times A \times C(BSP(A))\) 和终止谓词 \(\downarrow \subseteq C(BSP(A))\) 都通过表 4.4 中的项推导系统定义，该系统扩展了表 4.2 中的项推导系统。换句话说，过渡关系和终止谓词是满足表 4.2 和 4.4 中推导规则的最小关系和谓词。请注意，表 4.2 中变量的取值范围已（隐含地）从闭 MPT(A)-项扩展到闭 BSP(A)-项集合。

| | | |
|---|---|---|
| TDS(BSP(A)) | | |
| TDS(MPT(A)); | | |
| 常量: 1; | | |
| x, y: | | |
| 1 ↓ | x ↓ | y ↓ |
| | (x + y) ↓ | (x + y) ↓ |

表 4.4. BSP(A) 的项推导系统。

与 MPT(A) 的项推导系统相比，BSP(A) 的项推导系统有三条额外的推导规则。第一条规则是一个公理：它表示 1 可以终止。另外两条规则指出，一旦其中一个组件具有此选项，选择组合项就具有终止选项。

### 示例 4.4.3 (BSP(A)-项的过渡系统)

对于任何给定的闭项，可以以与之前相同的方式从表 4.4 的推导系统中得到一个过渡系统。与进程项 \(a.1 + b.0\) 和 \(a.(b.0 + 1)\) 关联的过渡系统如图 4.3 所示。请回顾，终止状态（例如由进程项 1 和 \(b.0 + 1\) 表示的状态）由一个小的外出箭头标记。

![](img/619ff34883e27f18a1edbc94b2635249_102_0.png)

图 4.3. 与 \(a.1 + b.0\) 和 \(a.(b.0 + 1)\) 关联的过渡系统。

### 示例 4.4.4 (过渡系统)

在绘制过渡系统时，抽象于与状态对应的精确项通常是自然或方便的。通常，从上下文中知道指的是哪些项。请注意，当节点中省略项时，具有相同图结构的过渡系统不再可区分。例如，如果省略进程项，与进程 \(a.1\)、\(a.1 + 0\) 和 \(a.1 + a.1\) 关联的过渡系统无法区分，如图 4.4 所示。请注意，具有相同图结构但节点中不同项的过渡系统总是双模相似。

与第 4.3 节一样，双模相似是项代数上的一个同余。这一结果构成了 BSP(A) 项模型的基础，该模型是关于双模相似的项代数。请注意，双模相似的定义（定义 3.1.10）考虑了终止关系。不难看出，具有终止选项的过渡系统不能与没有此类选项的过渡系统双模相似。因此，具有和



![](img/619ff34883e27f18a1edbc94b2635249_103_0.png)

图 4.4. 具有相同图结构的迁移系统.

没有终止选项的系统在模双模相似的项代数中属于不同的等价类，即，它们形成不同的进程。由于前一节理论 MPT(A) 中可以指定的所有进程也都可以在 BSP(A) 中指定，且 MPT(A) 不能用于指定带有终止选项的进程，图 4.3 的例子证实了之前的观察，即 BSP(A) 比 MPT(A) 更具表达力。

## 提议 4.4.5 (同余) 双模相似是项代数 P(BSP(A)) 上的同余.

证明 该属性直接来自表 4.2 和 4.4 中推导规则的格式以及定理 3.2.7 (同余定理).

如前所述，BSP(A) 的结果项模型是定义 4.4.2 的项代数模双模相似（参见定义 2.3.18 (商代数）.

## 定义 4.4.6 (BSP(A) 的项模型) BSP(A) 的项模型是商代数 P(BSP(A))/≈.

## 定理 4.4.7 (可靠性) 进程理论 BSP(A) 是代数 P(BSP(A))/≈ 的可靠公理化，即，P(BSP(A))/≈ ⊆ BSP(A).

证明 本定理的证明遵循与理论 MPT(A) 相对于代数 P(MPT(A))/≈ 的可靠性证明（定理 4.3.5）相同的思路。必须证明，对于 BSP(A) 的每个公理 s = t，都有 P(BSP(A))/≈ ⊢ s = t。由于 MPT(A) 的公理和 BSP(A) 的公理相同，似乎没有什么新内容需要证明。然而，事实并非如此，因为定义终止谓词的推导规则已被添加到 MPT(A) 的项推导系统中，因此定义 3.1.10 (双模相似) 中的转移条件 (iii) 和 (iv) 在定理 4.3.5 的证明中曾是平凡成立的，现在不再平凡成立。其余部分给出了定理 4.4.7 对公理 A6 的证明，其他公理的证明留作练习 4.4.4.

回顾，只需给出一个双模模拟，使其关联公理 A6 的所有闭实例化的左边和右边两侧。令 R = {(p + 0, p) | p ∈ C(BSP(A))} ∪ {(p, p) | p ∈ C(BSP(A))}。必须证明 R 的所有元素都满足定义 3.1.10 (双模相似) 的转移条件。由于转移条件对于所有闭项 p 的 (p, p) 对显然成立，因此只需考虑形式为 (p + 0, p) 的 R 元素。令 (p + 0, p) 为这样的一个元素。对于转移条件 (i) 和 (ii)，可以直接复制定理 4.3.5 中的证明，因为没有添加涉及迁移关系的推导规则.

- (iii) 假设 (p + 0) ↓。通过检查表 4.4 中的推导规则，很容易得出必然有 p ↓，因为无法推导出 0 ↓。这立即证明了该情况.

- (iv) 假设 p ↓。应用表 4.4 中的中间推导规则得到 (p + 0) ↓，这也证明了该情况.

## 推论 4.4.8 (可靠性). 设 s 和 t 为两个 BSP(A)-项. 如果 BSP(A) ⊢ s = t，则 P(BSP(A))/≈ ⊨ s = t.

## 推论 4.4.9 (可靠性). 设 p 和 q 为两个闭 BSP(A)-项. 如果 BSP(A) ⊢ p = q，则 p ↔ q.

可靠性结果表明，等式理论 BSP(A) 是项模型 P(BSP(A))/≈ 的可靠公理化。仍需看待该公理化是否也是基完全的。事实证明情况正是如此。为了证明这一结果，采用了与导出 MPT(A) 基完全性结果相似的方法。以下引理为基完全性定理提供了步骤.

## 引理 4.4.10 (走向完备性) 设 p 为一个闭 BSP(A)-项. 如果对于某个闭项 p' 和 a ∈ A，有 p →ᵃ p'，则 BSP(A) ⊢ p = a.p' + p. 如果 p ↓，则 BSP(A) ⊢ p = 1 + p.

证明 第一个属性的证明与引理 4.3.8 (走向完备性) 的证明相似。归纳中有一个额外的情况，即 \( p \equiv 1 \) 的情况。由于对于任何 \( a \in A \) 都有 \( 1 \xrightarrow{a} \)，因此在这种情况下该属性平凡成立。其他情况的证明可以直接复制，因为没有向项推导系统中添加涉及二元迁移关系 \( \xrightarrow{a} \) 的推导规则.

第二个属性通过对 \( p \) 的结构进行归纳来证明.

- (i) \( p \equiv 0 \)。由于 \( 0\downarrow \)，该属性成立.

- (ii) \( p \equiv 1 \)。使用公理 A3，显然 \( p + p = p = 1 = 1 + 1 = 1 + p = 1 + p \)，这完成了该情况.

- (iii) 对于某些 \( a \in A \) 和闭项 \( p' \)，\( p \equiv a.p' \)。由于 \( a.p'\downarrow \)，该情况成立.

- (iv) 对于某些闭项 \( p_1 \) 和 \( p_2 \)，\( p = p_1 + p_2 \)。从 \( (p_1 + p_2)\downarrow \) 可知，\( p_1\downarrow \) 或 \( p_2\downarrow \)。根据归纳假设，(1) \( p_1\downarrow \) 蕴含 \(\text{BSP}(A) \vdash p_1 = 1 + p_1 \)，(2) \( p_2\downarrow \) 蕴含 \(\text{BSP}(A) \vdash p_2 = 1 + p_2 \)。如果 \( p_1\downarrow \)，则 \(\text{BSP}(A) \vdash p = p_1 + p_2 = (1 + p_1) + p_2 = 1 + (p_1 + p_2) = 1 + p \)。如果 \( p_2\downarrow \)，则 \(\text{BSP}(A) \vdash p = p_1 + p_2 = p_1 + (1 + p_2) = (p_1 + 1) + p_2 = (1 + p_1) + p_2 = 1 + (p_1 + p_2) = 1 + p \).

## 引理 4.4.11 设 \( p \)、\( q \) 和 \( r \) 为闭 \(\text{BSP}(A)\)-项. 如果 \( (p + q) + r \leftrightarrow r \)，则 \( p + r \leftrightarrow r \) 且 \( q + r \leftrightarrow r \).

*证明* 参见练习 4.4.5.

## 定理 4.4.12 (基完全性) 理论 \(\text{BSP}(A)\) 是项模型 \(\text{P}(\text{BSP}(A))/(\leftrightarrow)\) 的基完全公理化，即，对于任何闭 \(\text{BSP}(A)\)-项 \( p \) 和 \( q \)，\(\text{P}(\text{BSP}(A))/(\leftrightarrow) \models p = q \) 蕴含 \(\text{BSP}(A) \vdash p = q \).

证明 假设 \(\text{P}(\text{BSP}(A))/(\leftrightarrow) \models p = q \)，即 \( p \leftrightarrow q \)。必须证明 \(\text{BSP}(A) \vdash p = q \)。由于双模相似是 \(\text{P}(\text{BSP}(A))\) 上的同余（提议 4.4.5），且 \(\text{BSP}(A)\) 对 \(\text{P}(\text{BSP}(A))/(\leftrightarrow)\) 是可靠的（定理 4.4.7），如同定理 4.3.10 的证明一样，只需证明，对于所有闭 \(\text{BSP}(A)\)-项 \( p \) 和 \( q \)，\( p + q \leftrightarrow q \) 蕴含 \(\text{BSP}(A) \vdash p + q = q \) 且 \( p \leftrightarrow p + q \) 蕴含 \(\text{BSP}(A) \vdash p = p + q \)。这里只证明第一个属性，通过对闭项 \( p \) 和 \( q \) 中符号总数进行归纳。假设对于某些闭 \(\text{BSP}(A)\)-项 \( p \) 和 \( q \)，有 \( p + q \leftrightarrow q \)。证明 \(\text{BSP}(A) \vdash p = p + q \) 的归纳中的四种情况有三种可以直接从定理 4.3.10 的证明中复制。因此，只详细说明剩余情况，即 \( p \equiv 1 \) 时。如果 \( p \equiv 1 \)，则 \( p\downarrow \)，从而 \( (p + q)\downarrow \)。由于 \( p + q \leftrightarrow q \)，也有 \( q\downarrow \)。根据引理 4.4.10 (走向完备性)，\(\text{BSP}(A) \vdash q = 1 + q \)。因此，由于 \( p \equiv 1 \)，\(\text{BSP}(A) \vdash p + q = 1 + q = q \).

## 推论 4.4.13 (基完全性) 设 $p$ 和 $q$ 为任意闭 BSP(A)-项. 如果 $p\leftrightarrow q$，则 $\text{BSP}(A) \vdash p = q$.

本节所介绍的、具有替代组成、前缀以及成功和不成功终止常量的理论 BSP(A) 是本书其余部分的基本理论。后续介绍的几乎所有理论都是 BSP(A) 的扩展。本章最初从一个更简单的理论，即理论 MPT(A) 出发，旨在提出尽可能简单的进程理论，同时也便于与文献进行比较，文献中通常只存在一个终止常量.

本节构建的 BSP(A) 的项模型是一个商代数，即定义 4.4.2 的项代数模双模相似。在第 3 章中，语言等价也被引入为迁移系统上的一种等价关系，参见定义 3.1.7。值得注意的是，模语言等价的项代数也是理论 BSP(A) 的一个模型。然而，BSP(A) 不是该模型的基完全公理化，因为动作前缀不分配于选择（参见第 4.2 节的讨论），还因为语言等价将所有以非终止状态结束的动作序列都视为相同（参见示例 3.1.8 (语言等价)）。BSP(A) 的公理并未捕捉这些等价关系。请注意，在理论 MPT(A) 的上下文中，语言等价并不十分有意义，因为它只有不动作常量而没有空进程。这意味着，模语言等价的闭项模型是所谓的单点模型，只有一个进程。第 12 章将更详细地讨论不同的语义等价关系.

为结束本节，让我们简要重新考虑进程中的死锁概念。在第 3 章中，定义 3.1.14 (死锁) 定义了何时一个迁移系统具有死锁，以及何时它无死锁。由于理论 BSP(A) 允许区分成功和不成功的终止，因此可以定义何时一个进程项无死锁以及何时它具有死锁.

## 定义 4.4.14 (BSP(A)-项中的死锁) 设 $p$ 为一个闭 BSP(A)-项. 项 $p$ 无死锁当且仅当存在一个不含不动作常量 $0$ 出现的闭 BSP(A)-项 $q$，使得 $\text{BSP}(A) \vdash p = q$. 项 $p$ 具有死锁当且仅当它不是无死锁的.

可以证明，上述定义中引入的闭 BSP(A)-项的与模型无关的死锁概念，与可从定义 4.4.6 的理论 BSP(A) 的项模型中推导出的此类项的死锁概念是一致的。（回顾，项模型是基于一个



过渡系统的代数，即定义 4.4.2 的项代数，其中每个闭 BSP(A)-项诱导一个过渡系统。)

命题 4.4.15（死锁）设 $p$ 为某个闭 $\text{BSP}(A)$-项。由表 4.4 的推导系统得到的 $p$ 的过渡系统是无死锁的，当且仅当根据定义 4.4.14，$p$ 是无死锁的。

证明 证明通过对 $p$ 的结构进行归纳。

- (i) $p \equiv 0$。由表 4.4 的推导系统和定义 3.1.14（死锁）可立即得出，$p$ 的过渡系统由单个死锁状态组成，因此不是无死锁的。还需证明根据定义 4.4.14，$p$ 不是无死锁的，即 $0$ 不能推导出等于不含 $0$ 出现的闭项。假设存在不含 $0$ 出现的闭项 $q$，使得 $\text{BSP}(A) \vdash 0 = q$，以求矛盾。由推论 4.4.9 可知 $0 \equiv q$。定义 3.1.10（双模相等）以及 $0$ 的过渡系统是单个死锁状态这一事实进而蕴含 $q$ 的过渡系统也必须是单个死锁状态。然而，产生这种过渡系统的唯一闭 $\text{BSP}(A)$-项是 $0$、$0 + 0$、$0 + 0 + 0$ 等等，即任何不作用常数的求和。这显然意味着 $q$ 始终含有 $0$ 出现，从而产生矛盾，进而证明项 $p$ 根据定义 4.4.14 不是无死锁的。

- (ii) $p \equiv 1$。由表 4.4 的推导系统可立即得出，$p$ 的过渡系统是无死锁的。由于 $p \equiv 1$，也有 $\text{BSP}(A) \vdash p = 1$，这意味着根据定义 4.4.14，$p$ 也是无死锁的。

- (iii) 对于某些 $a \in A$ 和闭项 $p'$，$p \equiv a.p'$。$p$ 的过渡系统是无死锁的，当且仅当 $p'$ 的过渡系统是无死锁的。由归纳假设可知，存在不含 $0$ 的闭项 $q$，使得 $\text{BSP}(A) \vdash p' = q$。因此，$a.q$ 不含 $0$ 出现且 $\text{BSP}(A) \vdash p = a.q$，这表明根据定义 4.4.14，$p$ 是无死锁的，从而也完成了此例。

- (iv) 对于某些闭项 $p_1$ 和 $p_2$，$p \equiv p_1 + p_2$。$p$ 的过渡系统是无死锁的，当且仅当 (a) $p_1$ 和 $p_2$ 的过渡系统均无死锁，或 (b) 两者之一无死锁而另一个是由单个死锁状态组成的过渡系统。假设情况 (a)。由归纳假设可知，存在两个不含 $0$ 的闭项 $q_1$ 和 $q_2$，使得 $\text{BSP}(A) \vdash p_1 = q_1$ 且 $\text{BSP}(A) \vdash p_2 = q_2$。因此，$q_1 + q_2$ 不含 $0$ 且 $\text{BSP}(A) \vdash p = p_1 + p_2 = q_1 + q_2$，这表明根据定义 4.4.14，$p$ 是无死锁的。假设情况 (b)，且不失一般性地假设 $p_1$ 的过渡系统是无死锁的。由归纳假设可知，存在不含 $0$ 的闭项 $q_1$，使得 $\text{BSP}(A) \vdash p_1 = q_1$。沿用本归纳证明第一项的推理，还可得出 $p_2$ 是某个不作用常数的任意求和。因此，根据公理 A6，可得 $\text{BSP}(A) \vdash p = p_1 + p_2 = q_1$，这也表明在最后一种情况下，根据定义 4.4.14，$p$ 是无死锁的。

以下推论直接由上述结果得出，且由于在定义 3.1.14（死锁）和定义 4.4.14（$\text{BSP}(A)$-项中的死锁）中，死锁的存在与无死锁性被定义为对立概念。

推论 4.4.16（死锁）设 $p$ 为某个闭 $\text{BSP}(A)$-项。由表 4.4 的推导系统得到的 $p$ 的过渡系统存在死锁，当且仅当根据定义 4.4.14，$p$ 存在死锁。

## 练习

- 4.4.1 为以下闭 $\text{BSP}(A)$-项绘制过渡系统：
  - (a) $a.(1 + 0)$
  - (b) $a.1 + a.0$
  - (c) $1 + a.1$
  - (d) $1 + a.0$

证明这些过渡系统任意一对之间不存在双模关系。

- 4.4.2 证明定义 4.4.2 的 $\text{BSP}(A)$ 项代数在语言等价（定义 3.1.7）意义下是理论 $\text{BSP}(A)$ 的一个模型。

- 4.4.3 回顾定义 3.1.14（死锁）和定义 4.4.14（$\text{BSP}(A)$-项中的死锁）。设 $p$ 和 $q$ 为闭 $\text{BSP}(A)$-项，设 $a$ 为 $A$ 中的一个动作。
  - (a) 练习 4.4.1 中的哪些项存在死锁？
  - (b) 证明，若 $p$ 存在死锁且 $\text{BSP}(A) \vdash p = q$，则 $q$ 存在死锁。
  - (c) 证明，若 $p$ 存在死锁，则 $a.p$ 存在死锁。
  - (d) 举例说明，即使 $p$ 或 $q$ 两项之一存在死锁，$p + q$ 也可能是无死锁的。
  - (e) 证明，若 $p$ 存在死锁，则 $a.p + q$ 存在死锁。
  - (f) 给出一个归纳定义，以模型无关的方式定义何时闭 $\text{BSP}(A)$-项存在死锁，且与先前关于死锁的两个定义（定义 3.1.14 和 4.4.14）保持一致。
  - (g) 给出一个归纳定义，以模型无关的方式定义无死锁性。
  - (h) 证明，闭项根据项 (f) 的归纳定义存在死锁，当且仅当它根据项 (g) 的归纳定义不是无死锁的。

- 4.4.4 通过证明公理 A1 至 A3 的有效性，完成定理 4.4.7（可靠性）的证明。

- 4.4.5 证明引理 4.4.11。

## 4.5 投影

本节考虑进程理论 $\text{BSP}(A)$ 的一个扩展。与上一节的情况相反，此扩展并非允许描述更多进程，而是允许以比以前更多的方式描述已存在的进程。因此，这是一个为方便而进行的扩展。

理论 $\text{BSP}(A)$ 可以扩展为一组所谓的投影算子 $\pi_n$，对每个 $n \in \mathbf{N}$。引入此类算子有多种原因。首先，它们本身很有趣。其次，它们是解释在扩展进程理论时添加额外语法和公理所涉及哪些概念的一个很好候选。（回顾上一节讨论的从 $\text{MPT}(A)$ 到 $\text{BSP}(A)$ 的简单扩展并未引入任何新公理。）第三，投影算子在推理迭代和递归进程时证明很有用；本章后面将介绍一种简单的迭代形式，而递归是下一章的主题。第 6 章将简要讨论一种更一般的迭代形式。

设 $x$ 为某个进程理论中的某个项。直观地说，对某个 $n \in \mathbf{N}$，项 $\pi_n(x)$ 对应于 $x$ 直到深度 $n$ 的行为，其中深度按已执行动作的数量来衡量。表 4.5 给出了进程理论 $(\text{BSP} + \text{PR})(A)$，即理论 $\text{BSP}(A)$ 与投影算子的扩展。

表 4.5 表明 $(\text{BSP} + \text{PR})(A)$ 是 $\text{BSP}(A)$ 的扩展，并给出了附加语法和公理。注意，这五个公理实际上是公理模式。

表 4.5. 进程理论 $(\text{BSP} + \text{PR})(A)$（其中 $a \in A$）。

| | (BSP + PR)(A) |
|---|---|
| 基础理论 | $\text{BSP}(A)$ |
| 附加语法 | 一元：$(\pi_n)_{n \in \mathbf{N}}$ |
| 公理 PR1 | $\pi_n(1) = 1$ |
| 公理 PR2 | $\pi_n(0) = 0$ |
| 公理 PR3 | $\pi_0(a.x) = 0$ |
| 公理 PR4 | $\pi_{n+1}(a.x) = a.\pi_n(x)$ |
| 公理 PR5 | $\pi_n(x + y) = \pi_n(x) + \pi_n(y)$ |

例如，考虑 PR1、PR2 和 PR5。对于每个投影算子 $\pi_n$（其中 $n \in \mathbf{N}$），PR1、PR2 和 PR5 各有一个实例。对于 PR3，对于每个动作前缀算子 $a.\_$（其中 $a \in A$）各有一个实例，而 PR4 对于每个投影算子与动作前缀算子的组合各有一个实例。尽管 PR1 至 PR5 实际上是公理模式，但它们通常简称为公理。

一个有趣的观察是，这五个公理遵循 $\text{BSP}(A)$-项的结构。在为规范便利而扩展进程理论时，这种情况经常发生；它保证了扩展（在此例中为投影）对被扩展理论中的所有可能进程项都有定义。

公理 PR1 表明，终止常数直到任意深度 $n$ 的行为等于终止，换句话说，等于空进程；这显然对应于空进程不能执行任何动作的事实。同样，公理 PR2 表明，不作用常数直到任意深度的行为等于不作用。第三个公理，公理 PR3，陈述进程直到深度 0（即对应于不执行任何动作的行为）的行为，对于没有直接成功终止选项的进程，简单等于不作用。第四个公理是最有趣的一个；公理 PR4 表明，具有唯一初始动作的进程直到某个正深度 $m$ 的行为，等于该进程的初始动作后跟余项直到深度 $m-1$ 的行为。最后一个公理简单地说，投影算子对选择具有分配性。

### 示例 4.5.1（投影）

设 $a$、$b$ 和 $c$ 为 $A$ 中的动作。不难验证 $(\text{BSP} + \text{PR})(A) \vdash$

$$
\pi_0(a.b.1) = \pi_0(a.b.0) = 0,
$$
$$
\pi_1(a.b.1) = \pi_1(a.b.0) = a.0,
$$
$$
\pi_n(a.b.1) = a.b.1, \quad \text{if } n \geq 2,
$$





\(\pi_n(a.b.0) = a.b.0, \quad \text{if } n \ge 2,\)
\(\pi_n(a.0 + b.1) = a.0 + b.1, \quad \text{if } n \ge 1,\)
\(\pi_0(a.0 + b.c.1) = 0,\)
\(\pi_1(a.0 + b.c.1) = a.0 + b.0,\)
\(\pi_n(a.0 + b.c.1) = a.0 + b.c.1, \quad \text{if } n \ge 2,\)
\(\pi_1(a.(a.0 + b.c.1)) = a.0, \quad \text{and}\)
\(\pi_2(a.(a.0 + b.c.1)) = a.(a.0 + b.0).\)

作为旁注，请注意，也可以将第4.2节的理论MPT(A)与投影算子扩展，从而得到(MPT + PR)(A)。此扩展遵循BSP(A)与投影扩展的思路：唯一的区别是省略了公理PR1。作为练习，(MPT + PR)(A)在后续内容中不需要，其详细阐述留作练习4.5.7。

将投影算子添加到进程理论BSP(A)以形成进程理论(BSP + PR)(A)，扩大了可用于指定进程的封闭术语集合。这一扩展是否也扩大了进程理论中可指定的进程集合，这一问题仍需解决；换句话说，必须调查进程理论的表达能力是否有所提升。如果不是这种情况，则可以指定相同的进程集合，但以更多语法上不同的方式。因此，这可以被视为一种出于便利的扩展。下面的消去定理表明，每个封闭的(BSP + PR)(A)术语都可推导地等于一个封闭的BSP(A)术语。该定理的后果是，添加投影算子并未扩大进程理论的表达能力，这与本节引言中提出的主张一致。示例4.5.1表明，通常可以很直接地从(BSP + PR)(A)术语中去除投影算子。请回顾示例2.2.13和命题2.2.20中的消去概念。请注意，封闭的BSP(A)术语充当基本术语的角色，且命题2.2.20已通过归纳法证明（练习2.2.5）。证明消去结果的另一种方法是通过重写理论。下面给出的证明基于重写理论，因为它对等式理论(BSP + PR)(A)的运作提供了最深入的洞察。然而，也可以通过归纳法证明定理4.5.2（练习4.5.4）。

### 定理 4.5.2（消去）
对于每个封闭的(BSP + PR)(A)术语 \(p\)，存在一个封闭的BSP(A)术语 \(q\)，使得 \((\text{BSP + PR})(A) \vdash p = q\)。

### 证明
请回顾定义2.4.1（术语重写系统）。证明的第一步是将等式理论(BSP+PR)(A)转换为重写系统。

重写系统的签名等于(BSP + PR)(A)的签名。重写规则对应于表4.5中的公理PR1–PR5，从左到右读取；对于任何 \(n \in \mathbf{N}\)、\(a \in A\) 以及(BSP + PR)(A)术语 x, y:

- \(\pi_n(1) \longrightarrow 1\)
- \(\pi_n(0) \longrightarrow 0\)
- \(\pi_0(a.x) \longrightarrow 0\)
- \(\pi_{n+1}(a.x) \longrightarrow a.\pi_n(x)\)
- \(\pi_n(x + y) \longrightarrow \pi_n(x) + \pi_n(y)\)

选择重写规则的思路是，对于术语重写系统中的每个重写规则 \(s \to t\)，都有 (BSP + PR)(A) \(\vdash s = t\)。这意味着每个重写步骤都将一个进程术语转换为可推导相等的进程术语。

证明的第二步是表明上述术语重写系统是强归一化的，即不存在允许无限约简的进程术语（参见定义2.4.6）。证明这一部分的细节留作练习（练习4.5.3），因为它们对于理解消去定理的证明并非必需。重写规则的选择及其产生的强归一化属性的一个后果是，每个(BSP + PR)(A)术语都有一个可推导相等的范式。

证明的最后一部分是表明上述术语重写系统的任何封闭范式都不包含投影算子，即待消去的算子。请注意，只需为封闭术语的范式证明该属性即可，因为消去定理仅针对封闭术语表述。（对读者来说，解释为什么封闭术语限制也是必要的，这是一个有趣的练习，这意味着消去定理不能扩展到任意开放术语。）

设封闭的(BSP + PR)(A)术语 u 为上述重写系统的一个范式。假设 u 包含投影算子，即它不是（封闭的）BSP(A)术语。因此，u 必须至少包含一个形式为 \(\pi_n(v)\) 的子项，其中 n 为某个自然数，v 为封闭的(BSP + PR)(A)术语。显然，这个子项总可以选择为最小的，使得 v 是不包含任何投影算子的封闭BSP(A)术语。从BSP(A)术语的结构可以立即得出，上述术语重写系统中恰好有一条重写规则可以应用于 \(\pi_n(v)\)。因此，u 不是一个范式。这个矛盾意味着 u 必须是一个封闭的BSP(A)术语。综上所述，已经表明每个封闭的(BSP + PR)(A)术语 p 都有一个可推导相等的范式 q，且 q 是封闭的BSP(A)术语，从而完成了证明。

既然已经确立对基本进程理论的添加并未提高表达能力，现在是时候考虑保守性了。除了向进程理论的签名添加算子之外，还添加了公理（涉及这些算子）。因此，进程理论中的证明集合有所增长。尽管如此，可以证明理论(BSP + PR)(A)是BSP(A)的保守基扩展。也就是说，尽管添加了额外的公理，也无法获得BSP(A)术语之间的新等式。图4.5扩展了图4.2以包含这一保守性结果，它还包含了理论(MPT + PR)(A)的保守性结果，但这些结果未明确表述（参见练习4.5.7）。请注意，消去定理和保守性结果的结合意味着BSP(A)和(BSP + PR)(A)的术语模型实际上具有相同数量的进程。

![](img/619ff34883e27f18a1edbc94b2635249_113_0.png)

图 4.5. (MPT + PR)(A) 和 (BSP + PR)(A) 的保守性结果。

![](img/619ff34883e27f18a1edbc94b2635249_113_1.png)

图 4.6. BSP(A) 与投影扩展的保守性。

| 左侧 | 右侧 |
|------|------|
| x + x | x |
| x + 0 | x |
| π₁(0) | 1 |
| πₐ(0) | 0 |
| π₀(a.x) | 0 |
| πₐ₊₁(a.x) | a.πₐ(x) |
| πₐ(x + y) | πₐ(x) + πₐ(y) |

### 定理 4.5.3（保守基扩展）
理论 (BSP + PR)(A) 是进程理论 BSP(A) 的保守基扩展。

### 证明
有几种方法可以证明上述定理。概述了两种可能性。第一种可能性提供了最深入的洞察，而第二种可能性在技术上通常更方便。请考虑定义2.2.19（保守基扩展）。由于理论(BSP + PR)(A)的签名和公理包含了BSP(A)的签名和公理，基扩展要求已得到满足。因此，仍需证明，对于封闭的BSP(A)术语 p 和 q，(BSP + PR)(A) \(\vdash p = q\) 蕴含 BSP(A) \(\vdash p = q\)。假设 (BSP + PR)(A) \(\vdash p = q\)；必须证明 BSP(A) \(\vdash p = q\)。换句话说，必须将(BSP + PR)(A)中的推导转换为BSP(A)中的推导。

证明的思路在图4.6中可视化。图的左半部分显示了一个术语重写系统的规则，这些规则对应于理论(BSP + PR)(A)的公理，从左到右读取，但不包括公理A1（选择的交换律）和A2（结合律）。图右半部分的实箭头可视化了一个证明 p 等于 q 的推导。向下的箭头对应于从左到右应用公理的推导部分，符合图左半部分的重写规则，而向上的箭头对应于从右到左应用公理。为简化起见，仅在选择的交换律和结合律方面不同的术语被视为相等。显然，(BSP + PR)(A)中的任何推导都采用图中所示的形式。

回到图中给出的术语重写系统，可以证明它既是强归一化的（参见定义2.4.6），又是汇合的（参见定义2.4.7），对于后者，假设仅在选择的结合律和交换律方面不同的术语可以被视为等价。汇合属性的证明使用了模合取关系的术语重写理论。有兴趣了解详情的读者请参阅 (Dershowitz & Jouannaud, 1990)。术语重写系统的汇合性有一些重要后果。例如，考虑图4.6中的点 t。根据上面给出的实箭头含义的解释，可以将 t 重写为 p，也可以重写为 u。因此，汇合属性意味着必须可以将 p 和 u 都重写为一个单一的术语 r，如图中虚线箭头所示。强归一化属性意味着 r 可以选择为一个范式。接下来，考虑术语 v。显然，它可以通过 u 重写为 r；它也可以重写为 w。因此，由于汇合属性，必须可以将 r 和 w 重写为一个共同的术语。由于 r 是一个范式，这个共同的术语必须是 r，这解释了从 w 到 r 的虚线箭头。使用类似的推理，可以证明，最终，q 也可以重写为 r。

仍需说明如何利用此结果将从 p 到 q 的 (BSP + PR)(A) 推导转换为 BSP(A) 推导。一个重要的观察是，没有任何重写规则引入投影算子，且 p 和 q 都是 BSP(A) 术语，因此不包含投影算子。直接的后果是，从 p 到 r 和从 q 到 r 的虚线箭头对应于 BSP(A) 推导。显然，这两个推导可以合并-



合并为一个推导，证明 BSP(A) \(\vdash p = q\) 并完成证明。

在技术上更为便捷的第二种证明保守性定理的方法构建在第3章的框架之上。一个有趣的观察是，该证明使用了相对于BSP(A)（见第4.3节）和（BSP + PR）（A）（见下文）的项模型的可靠性和基完备性结果，而上述证明独立于任何给定模型。

所期望的保守性结果是应用定理3.22.1（保守性）的直接结果。它使用了以下事实：BSP(A)是项模型P(BSP(A))\(_{\leftrightarrow}\)的基完备公理化（定理4.4.12）；（BSP + PR）（A）是项模型P((BSP + PR)（A））\(_{\leftrightarrow}\)的可靠公理化（见下文定理4.5.8）；以及TD\(^S\)((BSP + PR)（A）)（见下文表4.6）是TD\(^S\)(BSP(A)的操作保守扩展，如定义3.2.16所定义。这一最后事实直接来自表4.2、4.4和4.6中推理规则的格式，以及定理3.2.19（操作保守扩展）。

以下定理展示了投影算子的一个有趣应用。它证明所有闭（BSP + PR）（A）-项都有有限深度，换句话说，由闭（BSP + PR）（A）-项指定的进程不能具有无界执行。这意味着，闭（BSP + PR）（A）-项的迁移系统不能有环路。请注意，进程理论（BSP + PR）（A）和BSP(A)允许指定相同的进程集合（由于消元定理），而MPT(A)允许指定这些进程的一个子集。因此，在MPT(A)和BSP(A)中也只能指定具有有限深度执行的进程。

## **定理 4.5.4（有界性）** 对于每个闭（BSP + PR）（A）-项p，存在一个自然数n，使得对于所有k \(\ge\) n，（BSP + PR）（A）\(\vdash \pi_k(p) = p\)。

Proof 使用定理4.5.2（消元），只需为闭BSP(A)-项证明所期望的性质；另见第2章，示例2.2.21。因此，只需证明，对于每个闭BSP(A)-项p1，存在一个自然数n，使得对于所有k \(\ge\) n，（BSP + PR）（A）\(\vdash \pi_k(p1) = p1\)。该性质通过对闭BSP(A)-项p1的结构进行归纳来证明。

- (i) 假设p1 = 1。选择n = 0，并观察到对于所有k \(\ge\) 0，（BSP + PR）（A）\(\vdash \pi_k(1) = 1\)。

- (ii) 假设p1 = 0。选择n = 0，并观察到对于所有k \(\ge\) 0，（BSP + PR）（A）\(\vdash \pi_k(0) = 0\)。

- (iii) 假设\(p_1 \equiv a.q\)，其中\(a \in A\)和闭BSP(A)-项\(q\)。通过归纳，存在一个\(m \in \mathbf{N}\)，使得对于所有\(l \ge m\)，\((\text{BSP} + \text{PR})(A) \vdash \pi_l(q) = q\)。选择\(n = m + 1\)。必须证明对于所有\(k \ge n\)，\((\text{BSP} + \text{PR})(A) \vdash \pi_k(p_1) = p_1\)。观察到\(n \ge 1\)。因此，对于所有\(k \ge m+1\)，进而对于所有\(k \ge n\)，\((\text{BSP} + \text{PR})(A) \vdash \pi_k(p_1) = \pi_k(a.q) = a.\pi_{k-1}(q) = a.q = p_1\)。

- (iv) 假设\(p_1 \equiv q_1 + q_2\)，其中\(q_1\)和\(q_2\)是闭BSP(A)-项。通过归纳，存在\(m_1\)和\(m_2\)，使得对于所有\(l \ge m_1\)和\(l \ge m_2\)，\((\text{BSP} + \text{PR})(A) \vdash \pi_l(q_1) = q_1\)和\((\text{BSP} + \text{PR})(A) \vdash \pi_l(q_2) = q_2\)。选择\(n\)为\(m_1\)和\(m_2\)的最大值：\(n = \max(m_1, m_2)\)。那么，对于所有\(k \ge \max(m_1, m_2) = n\)，\((\text{BSP} + \text{PR})(A) \vdash \pi_k(p_1) = \pi_k(q_1 + q_2) = \pi_k(q_1) + \pi_k(q_2) = q_1 + q_2 = p_1\)。

还剩下构建理论\((\text{BSP} + \text{PR})(A)\)的模型。本节其余部分给出的模型是一个项模型，类似于第4.4节给出的BSP(A)的项模型。第一步是定义闭\((\text{BSP} + \text{PR})(A)\)-项的项代数。

## **定义 4.5.5（项代数）** \((\text{BSP} + \text{PR})(A)\)的项代数是代数\(\text{P}((\text{BSP} + \text{PR})(A)) = (\mathcal{C}((\text{BSP} + \text{PR})(A)), +, (\pi_n)_{n \in \mathbf{N}}, (a.)_{a \in A}, 0, 1)\)。

构建模型的下一步是将闭项集合\(\mathcal{C}((\text{BSP} + \text{PR})(A))\)转换为迁移系统空间。状态集和标签集分别是闭项集合\(\mathcal{C}((\text{BSP} + \text{PR})(A))\)和动作集\(A\)。终止谓词和三元迁移关系通过表4.6中的项推理系统定义，该系统扩展了表4.2和4.4中的项推理系统。换句话说，终止谓词和迁移关系是满足表4.2、4.4和4.6中推理规则的最小集合和关系。

| | |
|---|---|
| \(x \downarrow\) | \(x \xrightarrow{a} x'\) |
| \(\pi_n(x) \downarrow\) | \(\pi_{n+1}(x) \xrightarrow{a} \pi_n(x')\) |

Table 4.6. (BSP + PR)(A)的项推理系统（其中\(a \in A\)）。

与BSP(A)的项推理系统相比，（BSP + PR）（A）的项推理系统有两条额外的推理规则。第一条规则意味着，任何闭项\(\pi_h(p)\)都有终止选项，当且仅当闭项\(p\)有终止选项。这表达了投影不影响终止的事实。第二条规则假设某个闭项\(p\)可以执行动作\(a\)，从而转换为某个其他闭项\(p'\)。然后它指出，由闭项\(\pi_m(p)\)（其中\(m \in \mathbf{N}\)）执行动作是允许的，当且仅当投影算子的下标\(m\)不为零。由于执行动作会使进程的实际深度增加1，执行的结果是项\(\pi_{m-1}(p')\)，即深度为\(m\)减一的闭项\(p'\)。得到的项模型是定义4.5.5中的项代数模双模拟相似性。

## **命题 4.5.6（一致性）** 双模拟相似性是项代数\(\mathbb{P}((\text{BSP} + \text{PR})(A))\)上的一致性。

*Proof* 该性质直接来自表4.2、4.4和4.6中给出的推理规则的格式（参见定理3.2.7（一致性定理））。

## **定义 4.5.7（(BSP + PR)(A)的项模型）** (BSP + PR)(A)的项模型是商代数\(\mathbb{P}((\text{BSP} + \text{PR})(A))/_{\leftrightarrow}\)。

## **定理 4.5.8（可靠性）** 理论(BSP + PR)(A)是代数\(\mathbb{P}((\text{BSP} + \text{PR})(A))/_{\leftrightarrow}\)的可靠公理化，即，\(\mathbb{P}((\text{BSP} + \text{PR})(A))/_{\leftrightarrow} \models (\text{BSP} + \text{PR})(A)\)。

*Proof* 根据定义2.3.8（模型），必须证明，对于(BSP + PR)(A)的每个公理\(s = t\)，\(\mathbb{P}((\text{BSP} + \text{PR})(A))/_{\leftrightarrow} \models s = t\)。BSP(A)公理的证明直接从定理4.4.7（BSP(A)的可靠性）和练习4.4.4的证明中延续过来。(BSP + PR)(A)中新公理的证明沿着相同的思路进行，并作为练习4.5.5留给读者。

在确立可靠性后，需要解决的问题是该公理化是否也是基完备的。结果表明确实如此。非正式地说，(BSP + PR)(A)的基完备性源于以下事实：向基本理论BSP(A)添加投影算子不会增加可表达的进程集合，且BSP(A)是基完备的。有两种直接的方法来正式证明该结果。首先，可以应用定理3.2.26（基完备性），这是一个适用于符合第3章操作框架的模型的元结果。然而，基完备性结果也可以以相当直接的方式从本章发展的基本结果中得出，即消元定理（定理4.5.2）、保守性定理（定理4.5.3）和BSP(A)的基完备性（定理4.4.12）。为了说明目的，下面给出了两种证明。

## **定理 4.5.9（基完备性）** 进程理论(BSP + PR)(A)是项模型\(\mathbb{P}((\text{BSP} + \text{PR})(A))/_{\leftrightarrow}\)的基完备公理化，即，对于任何闭(BSP + PR)(A)-项p和 q，\(\mathbb{P}((\text{BSP} + \text{PR})(A))/_{\leftrightarrow} \models p = q\)蕴含(BSP + PR)(A) \(\vdash p = q\)。

Proof 证明所期望结果的第一种方法是应用定理3.2.26（基完备性）。在定理4.5.3（保守基扩展）的证明中，已经确立两个理论(BSP + PR)(A)和BSP(A)及其相关的推理系统和模型满足定理3.2.21（保守性）的条件。因此，定理4.5.2（消元）立即给出了所期望的结果。

第二种证明直接基于理论(BSP + PR)(A)和BSP(A)的基本结果，而不诉诸第3章的元结果。设p和 q为闭(BSP + PR)(A)-项。假设\(\mathbb{P}((\text{BSP} + \text{PR})(A))/_{\leftrightarrow} \models p = q\)。那么，根据定义，p \(\leftrightarrow\) q。根据定理4.5.2（消元），存在闭BSP(A)-项p1和 q1，使得(BSP + PR)(A) \(\vdash p = p1\)和(BSP + PR)(A) \(\vdash q = q1\)。这意味着p1 \(\leftrightarrow\) q1和 q \(\leftrightarrow\) q1。由于双模拟相似性是一个等价关系（定理3.1.13），p \(\leftrightarrow\) q、p \(\leftrightarrow\) p1和 q \(\leftrightarrow\) q1的事实意味着p1 \(\leftrightarrow\) q1。从p1和 q1是闭BSP(A)-项，且BSP(A)是项模型\(\mathbb{P}(\text{BSP}(A))/_{\leftrightarrow}\)的基完备公理化这一事实出发，可得BSP(A) \(\vdash p1 = q1\)（推论4.4.13）。由于(BSP + PR)(A)是BSP(A)的保守基扩展（定理4.5.3），且p1和 q1是闭BSP(A)-项，可得(BSP + PR)(A) \(\vdash p1 = q1\)。结合结果可得(BSP + PR)(A) \(\vdash p = q1 = q\)，从而完成证明。

## 练习

- 4.5.1 设p为闭项a.(b.1 + c.d.0) + a.b.1。计算所有\(n \ge 0\)的\(\pi_n(p)\)（作为闭BSP(A)-项）。

- 4.5.2 证明，对于所有闭(BSP + PR)(A)-项p，(BSP + PR)(A) \(\vdash \pi_0(p) = 1\)当且仅当(BSP + PR)(A) \(\vdash p = p + 1\)，否则(BSP + PR)(A) \(\vdash \pi_0(p) = 0\)。





- 4.5.3 证明定理 4.5.2（消去）证明中给出的项重写系统是强归一化的。（提示：对投影算子的操作数项中出现的符号总数进行归纳。）

- 4.5.4 给出定理 4.5.2（消去）的归纳证明。（提示：困难。）

- 4.5.5 通过证明表 4.5 中公理 PR1 至 PR5 的有效性，完成定理 4.5.8（健全性）的证明。

- 4.5.6 通过结构归纳证明，对于所有闭 BSP(A)-项 $p$ 和所有自然数 $n, m \ge 0$，以下结论成立：$(\text{BSP} + \text{PR})(A) \models \pi_{nm}(p) = \pi_{\min(n,m)}(p)$。

- 4.5.7 从理论 MPT(A) 出发，发展理论 (MPT + PR)(A)。也就是说，定义等式理论 (MPT + PR)(A)，证明一个消去结果和一个保守性结果，并给出一个证明健全性和基完全性的项模型。此外，证明理论 (BSP + PR)(A) 是 (MPT + PR)(A) 的保守基扩展。

## 4.6 前缀迭代

回顾定理 4.5.4（有界深度）。该定理的一个后果是，迄今考虑的所有进程理论都不允许我们指定具有无界深度的行为。后续章节中将考虑的大多数示例进程都具有无界深度。因此，研究去除这一有界性限制的基本进程理论扩展是很有意思的。本节将前缀迭代添加到进程理论 BSP(A) 中。这将构成后续章节将讨论的更一般构造的有限实例化。对于每个动作 $a \in A$，向 BSP(A) 的签名中添加一个名为前缀迭代算子的一元新算子 $a^*$。进程 $a^*x$ 在开始执行 $x$ 之前可以执行任意次。请注意，此构造确实允许无界深度行为；例如，$a^*0$ 将执行 $a$ 无界次数。

将前缀迭代算子添加到 BSP(A) 中的扩展称为 BSP*(A)。BSP*(A) 的公理是 BSP(A) 的公理加上表 4.7 中给出的公理 PI1 和 PI2。这些公理及其名称取自 (Fokkink, 1994)。第一个公理说明进程 $a^*x$ 在执行 $a$ 并重复自身与执行 $x$ 之间有选择。第二个公理表达了前缀迭代的幂等性，即在继续执行 $x$ 之前允许两次迭代与仅允许一次迭代是相同的。

将理论 BSP(A) 的项模型扩展到 BSP*(A) 的模型是直接的。

| | |
|---|---|
| BSP*(A) | |
| BSP(A): | |
| unary: $(a^*)_{a \in A}:$ | |
| x: | |
| $a.(a^*x) + x = a^*x$ | PI1 |
| $a^*(a^*x) = a^*x$ | PI2 |

BSP*(A) 的闭项在理论 BSP*(A) 的签名下构成项代数 P(BSP*(A))。该项代数可以通过表 4.8 给出的演绎系统转化为 BSP*(A) 的模型。与理论 BSP(A) 的演绎系统相比（参见表 4.2 和 4.4），它包含三条新的演绎规则，全部用于前缀迭代算子。第一条前缀迭代规则意味着闭项 $a^*p$ 可以执行动作 $a$ 任意次数。另外两条规则说明闭项 $a^*p$ 可以模仿闭项 $p$ 的行为（动作执行和终止）。

| | |
|---|---|
| TDS(BSP*(A)) | |
| TDS(BSP(A)): | |
| unary: $(a^*)_{a \in A}:$ | |
| x, x': | |
| $a^*x \to a^*x$ | |
| $\frac{x \xrightarrow{b} x'}{a^*x \to x'}$ | |
| $\frac{x \downarrow}{a^*x \downarrow}$ | |

**示例 4.6.1（转换系统）** 与项 $a^*1$、$a^*0$ 和 $a^*(b.1)$ 相关联的转换系统如图 4.7 所示。请注意，由闭 BSP*(A)-项诱导的转换系统仍然是正则的，但现在，从一个节点到其自身的环路可以出现。下一章将更详细地讨论（闭项中的）等式理论与正则转换系统之间的关系。该章给出的结果之一是一个精确捕获所有正则转换系统的等式理论。

**命题 4.6.2（同一性）** 双模相等是项代数 P(BSP*(A)) 上的同一关系。

证明 使用定理 3.2.7（同一性定理），该属性立即从表 4.2、4.4 和 4.8 中给出的演绎规则的格式得出。

**定理 4.6.3（健全性）** 进程理论 BSP*(A) 是代数 P(BSP*(A))/≡_τ 的健全公理化。

*证明 练习 4.6.2。*

与将投影算子添加到进程理论 BSP(A) 的扩展相比，添加前缀迭代实际上允许定义更多进程。不可能证明类似于定理 4.5.2（消去）的消去结果。但是，可以证明一个保守性结果，这意味着在扩展理论 BSP*(A) 中不可能证明在 BSP(A) 中无法证明的闭 BSP(A)-项之间的任何等式。

**定理 4.6.4（保守基扩展）** 理论 BSP*(A) 是进程理论 BSP(A) 的保守基扩展。

证明 该结果立即从定理 3.2.21（保守性）以及以下事实得出：BSP(A) 是项模型 P(BSP(A))/≡_τ 的基完全公理化（定理 4.4.12），BSP*(A) 是 P(BSP*(A))/≡_τ 的健全公理化，且 TDS(BSP*(A)) 是 TDS(BSP(A)) 的运算保守扩展（表 4.4）。最后这一事实是表 4.2、4.4 和 4.8 中演绎规则的格式以及定理 3.2.21（运算保守性扩展）的直接结果。

图 4.8 可视化了定理 4.6.4 证明的保守性结果。为了完整起见，它还显示了关于

![](img/619ff34883e27f18a1edbc94b2635249_121_0.png)

![](img/619ff34883e27f18a1edbc94b2635249_122_0.png)

图 4.8. MPT*(A) 和 BSP*(A) 的保守性结果。

理论 MPT*(A)，即第 4.2 节中添加了前缀迭代的最小进程理论。该理论及其保守性结果的细节在其余部分中不起作用，因此被省略。

仍有必要支持本节引言中提出的主张，即将前缀迭代添加到 BSP(A) 允许我们描述无界进程。考虑将投影算子添加到理论 BSP*(A) 的扩展，即理论 (BSP* + PR)(A)。该扩展的细节是直接的，留给读者；参见练习 4.6.3。该扩展允许我们为进程项引入有界性概念，遵循定理 4.5.4（有界深度）的思想。

### 定义 4.6.5（有界深度）

设 $p$ 为闭 (BSP* + PR)(A)-项。项 $p$ 具有有界深度，当且仅当存在一个自然数 $n$，使得对于所有 $k \ge n$，

(BSP* + PR)(A) $\models \pi_k(p) = p$。

请注意，此定义为迄今引入的所有进程理论引入了有界性概念，因为理论 (BSP* + PR)(A) 包含所有其他理论。

### 记号 4.6.6（n-重动作前缀）

对于 $A$ 中的任何原子动作 $a$、任何自然数 $n$ 和任何项 $x$，项 $a^n x$ 表示将动作前缀算子 $a$ 应用于 $x$ 的 $n$ 次。归纳定义如下：

$a^0 x = x$，且对于所有 $n \in \mathbb{N}$，$a^{(n+1)} x = a.a^n x$。

### 示例 4.6.7（无界性）

设 $a$ 为 $A$ 中的一个动作。考虑进程项 $a^*0$。可以轻松地建立，对于所有自然数 $n \in \mathbb{N}$，

(BSP* + PR)(A) $\models \pi_n(a^*0) = a^n 0$。（4.6.1）

证明留作练习（参见练习 4.6.5）。

由于 $a^*0$ 的所有有限投影都不同，根据定义 4.6.5，它不能具有有界深度。要理解这一点，假设存在一个自然数 $n$，使得对于所有 $k \ge n$，$(\text{BSP}^* + \text{PR})(A) \vdash \tau_k(a^*0) = a^*0$。然后从属性 (4.6.1) 得出，对于所有 $k \ge n$，$(\text{BSP}^* + \text{PR})(A) \vdash a^k0 = a^*0$，这反过来意味着对于所有 $k, l \ge n$ 且 $k \neq l$，$(\text{BSP}^* + \text{PR})(A) \vdash a^k0 = a^l0$。这与 $a^k0$ 和 $a^l0$ 在项模型 $\mathbb{P}(\text{BSP}^*(A))/\leftrightarrow$ 中对应于不同进程的事实相矛盾。因此，$a^*0$ 具有无界深度。

请注意，根据定理 4.5.4（有界深度），所有闭 (BSP + PR)(A)-项都根据定义 4.6.5 是有界的。因此，此示例说明将前缀迭代添加到 BSP(A) 是一个真正的扩展，允许描述无界深度进程，正如本节引言中已非正式地声称的那样。

本节以一个基完全性结果结束。

### 定理 4.6.8（基完全性）

进程理论 BSP*(A) 是项模型 $\mathbb{P}(\text{BSP}^*(A))/\leftrightarrow$ 的基完全公理化。

**证明** 证明是对 (Fokkink, 1994) 中给出的证明的直接改编，该证明针对的是类似于 BSP* 但没有空进程的理论。$\square$

最后需要注意的是，前缀迭代可以被视为一种简单的递归形式，因为进程 $a^*p$ 可以被视为递归方程 $X = a.X + p$ 的解。下一章完全专门讨论递归。

## 练习

- 4.6.1 绘制以下闭 BSP*(A)-项的转换系统：
  - (a) $a^*b^1$，
  - (b) $a^*(b^0c + c.1)$，以及
  - (c) $a^*b^*.c^0$
  
  （其中 $a, b, c \in A$）。

- 4.6.2 证明定理 4.6.3（健全性）。

- 4.6.3 发展理论 (BSP* + PR)(A)。也就是说，通过用表 4.5 中的投影算子和公理扩展 BSP*(A) 来定义 (BSP* + PR)(A)，证明消去和保守性结果，并给出一个证明健全性和基完全性的项模型。





### 4.6.4
通过归纳定义一系列闭BSP(A)-项 $(p_n)_{n \in \mathbf{N}}$，使得对所有 $n \in \mathbf{N}$，都有 $(\mathbf{BSP}^+ + \mathbf{PR})(A) \vdash \pi_n(a^{\omega+1}) = p_n$。

### 4.6.5
回顾记号 4.6.6（n-重动作前缀）。

- (a) 证明，对于所有自然数 $n \in \mathbf{N}$，都有 $(\mathbf{BSP} + \mathbf{PR})(A) \vdash \pi_n(a^{\omega+1}0) = a^{\omega 0}$。
- (b) 证明，对于所有自然数 $n \in \mathbf{N}$，都有 $(\mathbf{BSP}^* + \mathbf{PR})(A) \vdash \pi_n(a^{\omega}0) = a^{\omega 0}$。

### 4.6.6
考虑所谓的 *恰当迭代算子* $a^{\omega \_\_}$，其中 $a$ 是 $A$ 中的一个动作。由 $a^{\omega x}$ 描述的过程（对于某个项 $x$）是执行 $a$ 若干次（但至少一次），然后继续作为由 $x$ 描述的过程的过程。为过渡关系 $\_ \rightarrow \_$ 和终止谓词 $\_ \downarrow$ 给出演绎规则，以规定恰当迭代的预期操作语义。还要给出不使用前缀迭代的恰当迭代公理。最后，用动作前缀和前缀迭代来表示恰当迭代，并用恰当迭代表示前缀迭代。（提示：困难。）

## 4.7 书目备注

最小过程理论与基本 CCS 相同，参见例如 (Hennessy & Milner, 1980)。无作用常量表示为 $\mathbf{0}$ 或 $nil$。MPT 的当前表述是来自 (Baeten, 2003) 的理论 MPA，最小过程代数。它是 (Bergstra & Klop, 1984a) 的理论 BPA$_A$，带无作用的基本过程代数的一个子理论。在这两个理论中，无作用常量都表示为 $\delta$。该系统在 (Aceto et al., 1994) 中被称为 FIN TREE。练习 4.2.3 的和项关系可以在 (Bergstra & Klop, 1985) 中找到。

第 4.3 节的材料基于 (Van Glabbeek, 1987)。第 4.4 节再次遵循 (Baeten, 2003)。ACP 风格过程代数中空进程 1 的加入起源于 (Koymans & Vrancken, 1985)，并在 (Vrancken, 1997)、(Baeten & Van Glabbeek, 1987) 中得到延续。在这些论文中，空进程都表示为 $\epsilon$。在 CSP 中，空进程写作 SKIP，参见 (Hoare, 1985)。

Bergstra 和 Klop 的理论 BPA（基本过程代数）（Bergstra & Klop, 1982）（后来作为 (Bergstra & Klop, 1992) 出版），(Bergstra & Klop, 1984a; Bergstra & Klop, 1985) 与 BSP 的关系如下：BPA 为每个原子动作 $a$ 具有常量 $a$，在 BSP 中将表示为 $a.1$；此外，BPA 具有一般顺序组成，在本书第 6 章的框架中引入。

BSP 的操作语义有一个动作关系和一个终止谓词；不需要像 (Baeten & Weijland, 1990) 或 (Baeten & Verhoef, 1995) 中那样的混合关系 \(\rightarrow \sqrt{}\)。

关于死锁存在与不存在的材料基于 (Baeten & Bergstra, 1988)。投影算子出现在许多过程代数中，参见例如 (De Bakker & Zucker, 1982b; Bergstra & Klop, 1982)。（基）扩展的保守性例如在 (Baeten & Verhoef, 1995) 中讨论。

第 4.6 节讨论了一个迭代算子。这种算子及其星号记号的起源可以追溯到 (Kleene, 1956)。文章 (Copi et al., 1958) 引入了 Kleene 算子的一元变体，后来，(Bergstra et al., 1994) 回到了二元变体（在没有空进程 1 的情况下）。有了常量 0 和 1，关于双模拟意义下的迭代不存在有限基完全公理化 (Seewald, 1997)，这导致了对受限迭代算子的考虑，例如本章中引入的前缀迭代，参见 (Fokkink, 1994) 和 (Aceto et al., 1998)。本书语境下的一般（一元）迭代算子在第 6.5 节中讨论。过程代数语境下迭代概念的概述在 (Bergstra et al., 2001) 中给出。

## 5.1 引言

第 4.6 节引入了用于描述无界进程的算子。然而，到目前为止所介绍的语法能够描述的无界进程集合仍然非常有限。例如，不可能描述图 5.1 中给出的作为过渡系统的进程：它执行动作 $a$ 后跟动作 $b$ 任意多次，然后继续执行 $c$。为了扩展到目前为止开发的代数框架的表达能力，使其能够描述更现实的进程，本章探讨了递归的概念。

![](img/619ff34883e27f18a1edbc94b2635249_126_0.png)

图 5.1. 迄今无法用进程项描述的过渡系统。

### 示例 5.1.1（咖啡机）

考虑一个简单的咖啡机，其操作如下：客户投入一枚25美分硬币后，会出杯咖啡。这样的咖啡机（称为 $SCM$）的描述可以如下给出：

```
$SCM = quarter.coffee.1,$
```

其中原子动作 $quarter$ 表示投入一枚25美分硬币，原子动作 $coffee$ 表示递出咖啡。对该描述的一个反对意见是，在出完一杯咖啡后，就再也不会递出咖啡了。因此，更好的描述应为以下方程：

```
SCM = quarter.coffee.SCM.
```

在这个方程中，要描述的对象，即简单咖啡机，由一个变量表示，即 SCM，该变量不仅出现在方程的左边，又出现在方程的右边。这样的方程称为递归方程，像 SCM 这样的变量称为递归变量。

一组递归方程（满足下文将详述的一些简单要求）称为递归规范。在本章余下部分，将介绍带有递归规范的过程理论 BSP(A) 的扩展。在任何实际的代数框架中都需要递归。事实证明，借助递归规范，原则上可以描述任何进程。

## 5.2 递归规范

### 定义 5.2.1（递归规范）

设 $\Sigma$ 为一个签名，$V_R$ 为一组递归变量。在 $\Sigma$ 和 $V_R$ 上的递归方程是形式为 $X = t$ 的方程，其中 $X$ 是来自 $V_R$ 的递归变量，$t$ 是在签名 $\Sigma$ 上的项，其中不出现除 $V_R$ 中的变量以外的其他变量。在 $\Sigma$ 和 $V_R$ 上的递归规范 $E$ 是一组递归方程，对于 $V_R$ 中的每个递归变量 $X$，恰好包含一个在 $\Sigma$ 和 $V_R$ 上的方程 $X = t$。为表示规范 $E$ 中所有递归变量的集合，使用记号 $V_R(E)$。

熟悉不动点方程的读者可能会认识到，递归规范只不过是不动点方程的集合。然而，在过程代数的语境中，更倾向于使用术语“递归规范”。

从上述定义可以看出，递归变量可以像普通变量一样用于项中（参见定义 2.2.3）。然而，递归变量与普通变量不同。直观地说，递归变量旨在指定某个特定感兴趣的进程，而普通变量旨在表示任意进程。为了强调递归变量的特殊作用，它们通常用大写字母书写。在余下部分，将更详细地探讨递归变量的作用。当签名和/或递归变量集合从上下文中清晰时，通常将其隐含。

### 示例 5.2.2（递归规范）

设 $A$ 为包含 $a, b, c,$ 和 $d$ 的动作集合。以下是递归规范的示例：

- (i) $E_1 = [X = a.(b.1 + c.d.0)]$。唯一的递归变量是 $X$。请注意，$X$ 不出现在递归方程的右边。尽管如此，尽管没有递归存在，根据定义 5.2.1，该方程仍然是一个递归方程。
- (ii) $E_2 = [X = a.(b.X + c.0)]$。同样，$X$ 是唯一的递归变量。它确实出现在递归方程的右边。
- (iii) $E_3 = [X = a.Y, Y = b.X + a.Y]$。这个递归规范有两个递归变量，即 $X$ 和 $Y$。
- (iv) $E_4 = \{X_0 = a.X_1, X_{i+1} = a.X_{i+2} + b.X_i \mid i \in \mathbf{N}\}$。这个递归规范有无限多个递归变量，即 $X_0, X_1, \dots$

### 示例 5.2.3（递归规范）

直观地说，图 5.1 的过渡系统可以由递归规范 $E = [X = a.Y + c.0, Y = b.X]$ 的递归变量 $X$ 来指定。或者，该进程可以由递归规范 $E' = [Z = a.b.Z + c.0]$ 中的递归变量 $Z$ 来指定。当然，仍需形式化这些递归规范表示图 5.1 的过渡系统的主张。换句话说，需要一种以过渡系统为术语的递归规范的操作语义。这种语义在第 5.4 节中给出。

在带有递归的过程理论中推导项之间的等式时，将递归规范的方程作为普通公理似乎是自然的。实际上，在某些假设下，它们就是公理。递归规范可以被视为某个给定过程理论的扩展。此时，递归变量应被解释为该过程理论签名中的 *常量*。这符合这样的直觉：递归变量在理论的一个模型中指定一个特定进程。回顾一下，从某个代数构建等理论模型需要将理论签名中的常量精确地映射到代数定域中的一个元素（定义 2.3.6（有效性）和 2.3.8（模型））。设 $E$ 为某个递归规范。表 5.1 给出了扩展了 $E$ 的过程理论 BSP($A$)。

### 示例 5.2.4（推导）

考虑递归规范 $E = [X = a.Y, Y = b.X]$。理论 (BSP + $E$)(A) 可用于推导方程 $X = a.(b.X)$。

```
(BSP + $E$)(A) $\vdash X = a.Y = a.(b.X)$.
```



| (BSP + E)(A) |
|---|
| BSP(A): |
| 常量: (X)X \in_{V_{y_k}(E)}: |
| (X = t) X = t \in E   R |

表 5.1. 进程理论 (BSP + E)(A).

这一结果反过来可用于例如以下推导。为便于阅读，省略了冗余括号。

(BSP + E)(A) = X a.b.X = a.a.b.a.b.X.

## 记号 5.2.5（递归变量）

有时，有必要强调递归变量应被解释为常量，或者有必要明确给出递归变量出现的递归规范。记号 \(\mu X.E\) 表示由递归规范 E 定义的将递归变量 X 解释为常量。

## 记号 5.2.6（带递归的进程理论）

表 5.1 展示了带单个递归规范的进程理论的扩展。为带所有潜在感兴趣的递归规范的进程理论拥有一个记号很方便。在这种情况下，使用下标 rec。例如，带任意感兴趣递归规范的进程理论 BSP(A) 记为 BSP_rec(A)。所有感兴趣的递归规范的集合记为 Rec。

## 练习

### 5.2.1

一个人正在玩俄罗斯轮盘赌。扣动枪机后，要么是一声枪响，要么是一声咔哒声。这个游戏会重复进行，直到由于枪响的发生而导致人死亡。请用递归规范描述玩这个游戏的过程。在描述中使用以下原子动作：

- t 表示扣动扳机；
- b 表示听到枪响；
- c 表示听到咔哒声；
- d 表示死亡行为。

在此描述中，可以假设该人在开始游戏时是活着的。

### 5.2.2

比示例 5.1.1（咖啡机）中描述的更复杂的售货机，咖啡售价 25 美分，热巧克力售价 20 美分。该机器接受以下硬币：5 美分、10 美分和 20 美分。为该售货机给出一个递归规范。为此，必须回答几个问题。例如：是否允许投入过多金额？硬币可以按任意顺序投入吗？硬币可以同时投入吗？机器是否可能终止？请注意选择发生的时刻。

### 5.2.3

考虑一台售卖清凉饮料的售货机（咖啡不被视为此类饮料）。该机器仅接受 5 美分、10 美分和 20 美分硬币。顾客需为一份清凉饮料支付 25 美分。当投入错误硬币时，机器会将其拒收。有时机器不会接受好的硬币。请使用以下原子动作描述该售货机：

- 5 表示投入 5 美分硬币；
- 10 表示投入 10 美分硬币；
- 20 表示投入 20 美分硬币；
- re 表示拒收错误硬币；
- a 表示接受硬币；
- na 表示不接受好的硬币；
- r 表示退还清凉饮料。

## 5.3 递归规范的解

与之前一样，带递归规范的进程理论的操作语义基于从迁移系统构建的模型。也就是说，它是关于双相似性的迁移系统代数。在这样的模型中，递归规范的语义是该模型定义域中的一组进程，规范中的每个递归变量对应一个进程，这些进程在模型中被解释时验证规范中的方程。这样的一组进程称为递归规范的解。在转到下一节构建带递归的 BSP(A) 的项模型之前，对解的概念进行了更详细的探讨。

定义 5.3.1（解）设 T 为带签名 Σ 的进程理论，设 E 为在 Σ 上的递归规范，递归变量为 VR，设 M 为关于解释 ι 的 T 的模型。由 Σ 和 VR 中的变量作为附加常量组成的签名称为扩展签名。设 \(\kappa\) 为将此扩展签名解释为代数 \(\mathbf{M}\) 的解释，对于 \(\Sigma\) 的元素与 \(\iota\) 相同。解释 \(\kappa\) 是模型 \(\mathbf{M}\) 中递归规范 \(E\) 的 *解*，当且仅当递归规范中的方程在解释 \(\kappa\) 下在模型中有效：对于任意方程 \(X = t \in E\)，\(\mathbf{M}, \kappa \models X = t\)。

大多数时候，\(E\) 中的一个递归变量代表感兴趣的进程。在这种情况下，\(\mathbf{M}\) 定义域中的一个进程 \(p\) 被称为 \(X\) 的解，当且仅当存在 \(E\) 的一个解 \(\kappa\)，使得 \(\kappa(X) = p\)。

顺便提一下，回顾递归规范可以看作一组不动点方程。因此，递归规范的解实际上是不动点。

### 示例 5.3.2（解）

再次考虑示例 5.2.3（递归规范）中的递归规范 \(E' = \{Z = a.b.Z + c.0\}\)。已经提到，图 5.1 的迁移系统是 \(Z\) 的一个解。基于定义 5.3.1，只有在某些基本等理论及其模型的上下文中才能讨论解。进程理论 BSP(A) 是我们的基本等理论。目前，让我们假设存在 BSP(A) 的某个操作模型，其定义域为任意迁移系统的等价类（假设双相似性为等价关系）。在此假设下，可以通过证明方程 \(Z = a.b.Z + c.0\) 左边的迁移系统等于（即双相似于）该方程右边的迁移系统，来证明图 5.1 的（对应的等价类的）迁移系统是 \(Z\) 的解的说法。\(Z\) 的迁移系统是图 5.1 的迁移系统；\(a.b.Z + c.0\) 的迁移系统可以通过 BSP(A)-项的语义（参见第 4.4 节）并在适当点替换 \(Z\) 的迁移系统，融合两个死锁状态来直观地构建。结果如图 5.2 所示。不难看出，图 5.1 和图 5.2 的两个迁移系统确实是双相似的。双模的构建留作练习 5.3.1。

此时，有必要更详细地考虑递归变量的特殊作用。已经提到，在等理论的上下文中，它们应被视为常量。尽管如此，它们被称为递归变量，并且直观地，在某些方面它们也表现得像变量。考虑上面的解的定义，有助于揭示递归变量的这两个方面。回顾，有效性（定义 2.3.6）要求在所考虑的模型中，对等理论的常量和算子有固定解释，并对项中的所有普通变量有*任意*解释。

![](img/619ff34883e27f18a1edbc94b2635249_132_0.png)

图 5.2. 使用图 5.1 中 Z 的迁移系统的 a.b.Z + c.0 的迁移系统。

定义 5.3.1（解）表明，递归变量可以以任何满足定义该递归变量的递归规范的方式进行解释。从这个意义上说，递归变量实际上是受约束的变量，它们在递归规范的上下文中表现得像变量，但在添加到等理论的签名时则变成常量。

引入递归所引发的一个问题是如何处理递归变量之间的相等性，可能来自不同的递归规范。也就是说，两个递归变量何时指定相同的进程？

### 示例 5.3.3（递归变量的等价性）

考虑递归规范 E1 = {X1 = a.X1} 和 E2 = {X2 = a.a.X2}。可以证明，X1 的任何解也是 X2 的解。假设 BSP(A) 是基本等理论，且带定义域 M 的 M 是关于解释 t 的 BSP(A) 的模型。假设从 M 中取出的进程 p 是递归变量 X1 的解，即，存在与解释 t 一致的 BSP(A) 签名加上递归变量 X1 的解释 κ1，使得 κ1(X1) = p。根据定义 5.3.1（解）和 2.3.6（有效性），可得 p = M κ1(X1) = M κ1(a.κ1(X1)) = M κ1(a.p) = M κ1(a).p，即 p = M t(a).p。设 κ2 为与 t 一致的 BSP(A) 签名的解释，以及递归变量 X2 的解释，且 κ2(X2) = p。可以证明 κ2 指定了 X2 的一个解。利用前面的结果和假设，可得 κ2(X2) = M p = M t(a).p = M t(a).t(a).p = M κ2(a).κ2(κ2(X2))，即 M κ2 = X2 = a.a.X2。这表明 κ2，因此 p，确实是 X2 的一个解。由于 p 被选为 X1 的任意解，这证明了 X1 的任何解也是 X2 的解。

使用等式推理，可以通过推导定义 X2 的方程来实现“递归变量 X1 的任何解也是 X2 的解”这一事实，在



在等ational理论 (BSP + E1)(A) 中，递归规范 E2 将 X2 的所有出现替换为定义 E1 中 X1 方程中的 X1：

(BSP + E1)(A) |- X1 = a.X1 = a.a.X1.

请注意，此推导并不假设递归规范 E2 是等ational理论的一部分。因此，在推导中不允许将 E2 的方程作为公理使用。尽管 E2 不是等ational理论的一部分，但上述推导证明了 E2 的递归变量 X2 的一个属性，即 X1 的任何解也是 X2 的解。

本示例中迄今推导的结果尚不意味着 X1 和 X2 具有相同的解。仍然可能存在 X2 的解而不是 X1 的解的情况。事实上，尝试证明 (BSP + E2)(A) ⊢ X2 = a.X2（这将意味着 X2 的任何解也是 X1 的解）将不会成功。

顺便提一下，上述示例表明等ational理论 BSP(A) 允许推导所谓的条件方程。推理证明了 BSP(A) ⊢ X = a.X ⇒ X = a.a.X，适用于任何动作 a 和（递归）变量 X。请注意，从有效性角度来看，变量 X 可以在此条件方程中解释为普通变量。该方程必须对 X 的任何解释都有效，这强调了递归变量的特殊作用。本书不详细研究带有条件方程和公理的等ational理论。有兴趣的读者可参阅，例如，(Hussmann, 1985)。

上述示例推理的一个重要结果是以下有用定理，该定理指出，两个递归规范 E1 和 E2 指定相同的解，当且仅当 E1 和 E2 的递归变量之间存在一一映射，使得 E1 可以通过将其变量替换为映射中对应的变量重写为 E2，且 E2 可以通过将其变量替换为映射中对应的变量重写为 E1。该定理使用了定义 2.2.6（替换）中的变量替换概念，并将其扩展到递归变量（严格来说，在等ational理论的上下文中，递归变量是常量）。

### 定理 5.3.4（递归规范的等价性）
设 E1 和 E2 是理论 BSP(A) 签名上的两个递归规范。当且仅当存在双射替换 σ : VR(E1) → VR(E2) 及其逆 σ⁻¹，使得对于所有 X2 = t2 ∈ E2，(BSP + E1)(A) ⊢ σ⁻¹(X2) = t2[σ⁻¹]，且对于所有 X1 = t1 ∈ E1，(BSP + E2)(A) ⊢ σ(X1) = t1[σ]，则这两个规范在 BSP(A) 的任何模型中定义相同的解。

### 示例 5.3.3（递归变量的等价性）
说明了递归规范及其解的一些微妙之处。主要思想是，递归规范定义了一个无法表示为闭式项的进程。（回顾一下，递归规范的主要目的是扩展基本进程理论的表达性。）也就是说，原则上，通常期望递归规范只有一个解。然而，递归规范及其解的定义允许递归规范在所考虑的基本进程理论的某些模型中根本没有解，或者它有两个或多个不同的解。以下示例对此进行了说明。

### 示例 5.3.5（无解）
考虑以下递归规范：$E = \{X = a.X\}$。在第 4.4 节给出的进程理论 BSP(A) 的项模型中，即过渡系统的代数 $P(BSP(A))_{/\equiv}$，此递归规范没有解。可以如下看出。

假设 $P(BSP(A))_{/\equiv}$ 的定义域中的某个进程 $p$ 是 $X$ 的一个解。将项模型构造为商代数（参见定义 2.3.18）意味着存在一个闭式 BSP(A)-项 $t$，使得 $p$ 是 $t$ 在双模相似下的等价类：$p = [t]_{\leftrightarrow}$。换句话说，$t$ 是等价类 $p$ 的一个代表元。根据定义 5.3.1（解），必存在一个解释 $\kappa$，使得 $\kappa(X) = p$。项模型 $P(BSP(A))_{/\equiv}$ 的构造以及将递归变量 $X$ 解释为常量意味着 $X$ 必须是等价类 $p$ 的一个代表元，因此 $X$ 和 $t$ 是同一等价类的代表元。

再次考虑项 $t$。由于任何闭式 BSP(A)-项也是闭式 (BSP + PR)(A)-项，根据定理 4.5.4（有界深度），存在一个自然数 $n$，使得对所有 $k \ge n$ 都有 $(BSP + PR)(A) \vdash \tau_k(t) = t$。因此，定理 4.5.8 的健全性结果意味着对所有 $k \ge n$ 都有 $\pi_k(t) \leftrightarrow t$。

接下来，回顾记号 4.6.6 中的 n-重动作前缀。不难证明，对于任何自然数 $m$，都有 $(BSP + PR + E)(A) \vdash \pi_m(X) = a^n0$。由于项 $t$ 和常量 $X$ 在项模型 $P(BSP(A))_{/\equiv}$ 中是双模相似下同一等价类的代表元，因此对于任何自然数 $m$，都有 $\pi_m(t) \leftrightarrow a^n0$。

结合最后两段推导的事实意味着，对于所有自然数 $k, l \ge n$，必须有 $a^k0 \leftrightarrow \pi_k(t) \leftrightarrow t \leftrightarrow \pi_l(t) \leftrightarrow a^l0$。然而，很容易证明，当 $k \neq l$ 时，进程项 $a^k0$ 和 $a^l0$ 不是双模相似的。因此，得出了一个矛盾，这意味着在代数 $P(BSP(A))_{/\equiv}$ 中不能存在作为 $E$ 解的进程 $p$。因此，此示例表明代数 $P(BSP(A))_{/\equiv}$ 不能转化为 (BSP + E)(A) 的模型。

上述示例末尾的观察将解与模型联系起来，并可以概括如下。

### 定理 5.3.6（解与模型）
BSP(A) 的模型 M 对递归规范 E 有解，当且仅当 M 也是扩展理论 (BSP + E)(A) 的模型。

证明 鉴于表 5.1 中理论 (BSP + E)(A) 的定义，该结果直接从定义 5.3.1（解）和 2.3.8（模型）得出。

### 示例 5.3.7（多解）
考虑递归规范 {X = X}。对于任何进程理论及其任何模型 M，该模型定义域 M 中的每个元素 p 都是 X 的一个解。如果 M 至少有两个元素，则该递归规范至少有两个不同的解。因此，它不唯一定义一个进程。

上述示例中的第一个示例表明，存在某些基本进程理论的某些模型中根本没有解的递归规范。从某种意义上说，这是一个可取的结果，因为引入递归的目的是提高表达性。第二个示例表明，在任何具有两个或更多元素的模型中，某些递归规范有多个解。在为带有递归的进程理论构建模型时，必须考虑到这些复杂性。还应研究在什么条件下递归规范精确地定义一个唯一进程。第 5.5 节将更详细地讨论这些问题。首先，下一节介绍了带有递归规范的 BSP(A) 的项模型。

### 练习
- 5.3.1 给出图 5.1 和 5.2 中两个过渡系统之间的双模拟关系。
- 5.3.2 考虑示例 5.3.2（解）。沿着此示例的思路，为示例 5.1.1（咖啡机）的递归规范中定义的递归变量 SCM 提供一个解，包括正确性论证。
- 5.3.3 在项模型 $P(BSP(A))_{/\equiv}$ 中找到递归方程 X = a + a.0 的两个不同解。
- 5.3.4 项模型 $P(BSP(A))_{/\equiv}$ 是否有递归方程 X = a.X + X 的解？
- 5.3.5 证明 {X, Y, Y = a.X} 中 X 的任何解也是 {Z = a.W, W = a.Z} 中 Z 的一个解。

## 5.4 项模型

本节介绍了带有递归的 BSP(A) 的项模型。回顾记号 5.2.5（递归变量）和 5.2.6（带有递归的进程理论）。由于递归变量在带有递归的进程理论 BSP(A)（即 BSP_rec(A)）中被解释为常量，请注意 C(BSP_rec(A)) 表示扩展了所有潜在感兴趣递归变量的 BSP(A) 签名上的所有闭式项。

定义 5.4.1（项代数）BSP_rec(A) 的项代数是代数 P(BSP_rec(A)) = (C(BSP_rec(A)), +, +_a, a∈A, (μX.E)_{E∈Rec, X∈Vg(E)}, 0, 1)。

记号 5.4.2（项的解）设 E 是递归变量集合 V_R 上的递归规范。为方便起见，将 V_R 中某个变量 X 的记号 μX.E 推广为 C((BSP + E)(A)) 中任意项 t 的 μt.E。此记号的归纳定义如下：

- (i) μ1.E = 1;
- (ii) μ0.E = 0;
- (iii) 对于任何递归变量 X ∈ V_R，μ(μX.E).E = μX.E;
- (iv) 对于任何 a ∈ A 和 t ∈ C((BSP + E)(A))，μ(a.t).E = a.(μt.E);
- (v) 对于任何 s, t ∈ C((BSP + E)(A))，μ(s + t).E = μs.E + μt.E.

正在构建的模型所基于的过渡系统空间中的终止谓词和三元过渡关系通过表 5.2 中的项推导系统定义，该系统扩展了表 4.2 和 4.4 中的项推导系统。基本上，新的推导规则表明，递归规范中递归变量的解表现为其定义递归方程的右侧。

命题 5.4.3（一致性）双模相似是项代数 P(BSP_rec(A)) 上的一致性。

证明。该属性直接来自表 4.2、4.4 和 5.2 中给出的推导规则的格式，以及定理 3.2.7（一致性定理）。





TDS(BSP_rec(A))
TDS(BSP(A)):
常量: (\(\mu X.E\))\(_{E \in Rec, X \in V_P(E)}\):
y:
\(\frac{\mu t.E \downarrow}{\mu X.E \downarrow} \qquad \frac{\mu t.E \xrightarrow{a} y}{\mu X.E \xrightarrow{a} y}\)

表 5.2. 递归的推演规则（其中 \(a \in A\) 且 \(X = t \in E\)）。

**定义 5.4.4（BSP_rec(A) 的项模型）** BSP_rec(A) 的项模型是商代数 P(BSP_rec(A)) / \(\leftrightarrow_*\)。

**定理 5.4.5（BSP_rec(A) 的可靠性）** 理论 BSP_rec(A) 是 P(BSP_rec(A)) / \(\leftrightarrow_*\) 的可靠公理化，即，P(BSP_rec(A)) / \(\leftrightarrow_* \models\) BSP_rec(A)。

**证明** 根据定义 2.3.8（模型），必须证明，对于 BSP_rec(A) 的每个公理 s = t，P(BSP_rec(A)) / \(\leftrightarrow_* \models\) s = t。BSP(A) 公理的证明直接从定理 4.4.7（BSP(A) 的可靠性）和练习 4.4.4 的证明中得出。BSP_rec(A) 中新增公理（即所有感兴趣的递归规范中的所有递归方程）的证明，直接从表 5.2 的推演规则得出。如果 X = t 是递归规范 E 中的某个递归方程，则 R = {(\(\mu X.E\), \(\mu t.E\))} \(\cup\) {(p, p) | p \(\in\) C(BSP_rec(A))} 是显示所需结果的双模拟关系。

**示例 5.4.6（项模型中的解）** 在 BSP_rec(A) 的项模型中，BSP(A) 签名上的递归方程的解是在双模拟意义下的闭合 BSP_rec(A)-项的等价类。再次考虑示例 5.2.3 中的递归规范 E = (X = a.Y + c, Y = b.X)。X 在 BSP_rec(A) 项模型中的解是 [\(\mu X.E\)]_{\(\leftrightarrow_*\)}。同一示例中递归规范 E' = {Z = a.b.Z + c.0} 的 Z 的解是 [\(\mu Z.E'\)]_{\(\leftrightarrow_*\)}。很容易证明 \(\mu X.E \leftrightarrow_* \mu Z.E'\)。图 5.3 显示了 \(\mu X.E\) 和 \(\mu Z.E'\) 的转换系统。因此，[\(\mu X.E\)]_{\(\leftrightarrow_*\)} = [\(\mu Z.E'\)]_{\(\leftrightarrow_*\)}，这意味着 X 和 Z 在 BSP_rec(A) 的项模型中指定相同的进程。这些结果证实了示例 5.2.3 中的说法。出于简洁起见，常说闭合 BSP_rec(A)-项是 BSP(A) 签名上某个递归规范的解，这意味着在双模拟意义下的相应等价类是一个解。

![](img/619ff34883e27f18a1edbc94b2635249_138_0.png)

图 5.3. 示例 5.4.6 中 \(\mu X.E\) 和 \(\mu Z.E'\) 的转换系统。

有趣的是，可以观察到项模型 \(\mathsf{P}(\mathsf{BSP}_{\mathrm{rec}}(A))/_{\leftrightarrow}\) 为理论 \(\mathsf{BSP}_{\mathrm{rec}}(A)\) 中的每个递归规范定义了特定解，即使是那些有多个解的规范也是如此。回顾，根据定义 2.3.18（商代数），理论 \(\mathsf{BSP}_{\mathrm{rec}}(A)\) 在项模型 \(\mathsf{P}(\mathsf{BSP}_{\mathrm{rec}}(A))/_{\leftrightarrow}\) 中的常量和函数的标准解释将所有常量（包括与递归变量对应的常量）映射到其在双模拟意义下的等价类，并将每个算子映射到项模型中的相应函数。例如，对于递归规范 \(\langle X = X\rangle\)，其所有在 \(\mathsf{P}(\mathsf{BSP}_{\mathrm{rec}}(A))/_{\leftrightarrow}\) 中的进程均为解，项模型中的标准解释将 \(X\) 映射到（\(\mathbf{0}\) 的）等价类，因为表 5.2 的项推演系统不允许推导 \(X\) 的任何步骤或成功终止。这一观察与以下事实一致：任何进程理论的模型，因此也是 \(\mathsf{BSP}_{\mathrm{rec}}(A)\) 的任何模型，总是伴随着一个解释，该解释将每个闭合项（因此也是 \(\mathsf{BSP}_{\mathrm{rec}}(A)\) 签名中的每个递归变量）映射到模型中精确的一个进程。这些观察再次强调了递归变量的双重角色：在考虑所考虑的基本理论的某个给定模型中的解时，它们作为受约束的变量；在考虑扩展了递归的基本理论的模型时，它们作为常量。

无法为本节介绍的 \(\mathsf{BSP}_{\mathrm{rec}}(A)\) 和项模型给出一般性的地面完备性结果，因为一般来说，不能保证递归方程捕获了项模型中有效的递归变量之间的所有相等性。以下示例说明了这一事实。

**示例 5.4.7（\(\mathsf{BSP}_{\mathrm{rec}}(A)\) 的地面完备性）** 再次考虑示例 5.3.3（递归变量的等价性）。假设递归规范集 \(\mathit{Rec}\) 等于 \(\{E_1, E_2\}\)。示例 5.3.3 中已提到，无法证明两个递归变量 X1 和 X2 始终具有相同的解。因此，特别是，无法证明 BSP_rec(A) |- X1 = X2。然而，在本节构建的项模型中，相等性 X1 = X2 是有效的，即，P(BSP_rec(A)) \models X1 = X2。证明这一点的双模拟关系是关系 {(X1, X2), (X1, a.X2)}。这个简单的例子证明，理论 BSP_rec(A) 一般来说对于项模型不是地面完备的。请注意，对于递归规范集 Rec 的特定实例，仍然可能获得地面完备性结果。

鉴于迄今获得的结果，可以证明将递归扩展到 BSP(A) 是保守的。换句话说，使用扩展理论，无法推导出闭合 BSP(A)-项之间的任何新相等性。请注意，无法证明消去结果；也就是说，一般来说无法从闭合 BSP_rec(A)-项中消去递归变量以得到 BSP(A)-项。鉴于递归的引入是为了扩展进程理论 BSP(A) 的表达能力，这一最后观察不应感到非常惊讶。还可以证明 BSP_rec(A) 是理论 MPT_rec(A)（即第 4.2 节的最小理论 MPT(A) 扩展递归）的保守地面扩展。

**定理 5.4.8（保守地面扩展）** 理论 BSP_rec(A) 是理论 BSP(A) 和 MPT_rec(A) 的保守地面扩展。

**证明** 理论 BSP(A) 所需的保守性结果直接从定理 3.2.21（保守性）、BSP(A) 是项模型 P(BSP(A)) \models 的地面完备公理化（定理 4.4.12）、BSP_rec(A) 是 P(BSP_rec(A)) \models 的可靠公理化，以及 TDS(BSP_rec(A)) 是 TDS(BSP(A)) 的操作保守扩展（表 4.4）中立即得出。这一最后事实是表 4.2、4.4 和 5.2 中推演规则格式以及定理 3.2.19（操作保守扩展）的直接结果。

对于理论 MPT_rec(A)，无法给出类似的证明，因为理论 MPT_rec(A) 不是底层项模型的地面完备公理化（参见示例 5.4.7 和练习 5.4.3）。相反，证明遵循定理 4.4.1 的思路。BSP_rec(A) 的签名和公理包含了 MPT_rec(A) 的签名和公理，这意味着 BSP_rec(A) 是 MPT_rec(A) 的（地面）扩展。此外，由于 BSP_rec(A) 的任何公理都不能引入完全新的常量或完全消除一个常量，因此在 BSP_rec(A) 中显示两个闭合 MPT_rec(A)-项相等的任何推导，实际上都是在 MPT$_{rec}(A) 中的推导，从而得出所需的保守性结果。$\square$

![](img/619ff34883e27f18a1edbc94b2635249_140_0.png)

图 5.4. MPT$_{rec}(A)$ 和 BSP$_{rec}(A) 的保守性结果。

图 5.4 显示了理论 BSP$_{rec}(A) 的保守性结果。它还显示 MPT$_{rec}(A) 是 MPT(A) 的保守地面扩展。证明留作练习。

## 练习

### 5.4.1 对于以下每个项，使用本节介绍的推演规则给出与其关联的转换系统。

- (a) \(\mu.X.(X = a.Y.Y = b.X),\)
- (b) \(\mu X.(X = 1 + a.Y, Y = b.X),\)
- (c) \(\mu(a.X).(X = a.b.X + b.Y + 0, Y = X + a.(Y + X)),\)
- (d) \(\mu(b.X + 1).(X = a.X + Y, Y = a.Y).\)

### 5.4.2 假设理论 BSP$_{rec}(A) 在其项模型 P(BSP$_{rec}(A)$)/$\approx$ 中的常量和函数的标准解释，即，所有常量都映射到其在双模拟意义下的等价类，并且每个算子都根据定义 2.3.18（商代数）映射到项模型中的相应函数。验证 P(BSP$_{rec}(A)$)/$\approx \vDash$

- (a) \(\mu X.(X = X) = 0,\)
- (b) \(\mu X.(X = a.0) = a.0,\)
- (c) \(\mu X.(X = a.X + Y, Y = a.Y) = \mu Z.(Z = a.Z),\)
- (d) \(\mu X.(X = X + a.0) = a.0,\) 和
- (e) \(\mu X.(X = X + a.X) = \mu Y.(Y = a.Y).\)

### 5.4.3 通过将递归扩展到理论 MPT(A) 来发展理论 MPT$_{rec}(A)。定义等价理论 MPT$_{rec}(A)，提供一个项模型，证明可靠性，并证明一个保守性结果。论证不存在一般性的消去和地面完备性结果。





### 5.5 递归原则

为给定的基本进程理论添加递归是一种常见情况，而该理论本身不包含递归。在为带有递归的理论开发操作语义时，了解在多大程度上可以基于该基本理论的现有模型进行构建是很有趣的。感兴趣的模型是那些递归规范恰好有一个解的模型。然而，示例 5.3.7（多解）表明，一般来说，不可能找到所有递归规范都恰好有一个解的有趣模型。此外，示例 5.3.5（无解）给出了理论 BSP(A) 签名上的一个递归规范，该规范在术语模型 P(BSP(A))/≈ 中没有解。

这些示例说明，研究进程理论的哪些模型允许轻松扩展带有递归的理论是很有趣的。示例 5.3.7（多解）表明，如果没有至少一些限制，就无法实现每个递归规范都恰好有一个解的目标。第 5.4 节已经展示了如何为带有递归的理论构建术语模型，使得每个递归规范都有一个解。然而，这个术语模型没有解决某些递归规范有多个解的问题。为了在通用环境下研究这些问题，本节介绍了一些所谓的递归原则。递归原则指定模型和/或递归规范的特征。一个非常基础的递归原则是递归定义原则（Recursive Definition Principle，RDP），它指出，给定带有某个模型的基本理论，该理论语法上的任何递归规范在给定模型中至少有一个解。

**定义 5.5.1 (RDP)** 假设某个等式理论及其某个模型。**递归定义原则（Recursive Definition Principle，RDP）**是以下假设：该理论签名上的每个递归规范在给定模型中都有一个解。

普通方程的有效性概念（参见定义 2.3.6）也适用于递归原则。给定某个等式理论的模型 M 和某个递归原则 R，M ⊨ R 表示 R 在模型 M 中有效。由于递归原则必须在被视为当前进程理论潜在模型的代数中有效，因此引入一个原则限制了进程理论允许的模型。

在进程理论 BSP(A) 和 BSP_rec(A) 及其术语模型的上下文中，更详细地考虑递归原则 RDP 是很有趣的。

示例 5.3.5（无解）的直接结果是，RDP 在理论 BSP(A) 的术语模型中无效，即代数 P(BSP(A)) / ≈ 中无效。

**定理 5.5.2 (P(BSP(A)) / ≈ 中 RDP 的无效性)** 原则 RDP 在 BSP(A) 的术语模型中无效，即 P(BSP(A)) / ≈ ≠ RDP。

然而，在理论 BSP_rec(A) 的术语模型中（该模型也是 BSP(A) 的一个模型），RDP 是有效的。

**定理 5.5.3 (P(BSP_rec(A)) / ≈ 中 RDP 的有效性)** 递归原则 RDP 在 BSP_rec(A) 的术语模型中有效，即 P(BSP_rec(A)) / ≈ ≠ RDP。

证明：RDP 的有效性直接从模型 P(BSP_rec(A)) / ≈ 的构造中得出。对于任何递归规范 E 及其递归变量 X，等价类 [μX.E] / ≈ 是 X 的一个解。因此，每个递归规范都有一个解。

定理 5.5.3 并不令人意外。理论 BSP_rec(A) 及其模型 P(BSP_rec(A)) / ≈ 的构造方式就是使得每个递归规范至少有一个解。事实上，鉴于理论 BSP_rec(A) 的构造，这一观察直接得出以下结果。

**定理 5.5.4 (BSP_rec(A) 和 RDP)** 任意代数 M 是 BSP_rec(A) 的模型，当且仅当它验证理论 BSP(A) 和递归原则 RDP，即 M ⊨ BSP_rec(A) 当且仅当 M ⊨ BSP(A) 且 M ⊨ RDP。

如前所述，理论 BSP_rec(A) 的构造并不强制要求递归规范只有一个解；递归规范在某些给定模型中可能有多个解。解决此问题的一个方法是简单地禁止所有此类模型。然而，作为示例 5.3.7（多解）的直接结果，这只留下所有进程都相等的模型，即所谓的一点模型。这显然是不可取的。其他解决方案是限制允许或被认为相关的递归规范，或者在递归规范有多个解时选择一个唯一的默认解。后者在 CCS 中就是这样做的，其中使用最小固定点的概念来选择解（Milner, 1980; Milner, 1989）。此外，支撑带有递归的理论的术语模型的递归推导规则（如表 5.2 所示）会生成一个特定的解，如前一节所述，并由练习 5.4.2 进一步说明。然而，将此生成的解作为默认解不允许将递归变量解释为受约束变量，并且还取决于模型。因此，考虑限制允许的递归规范集合。这可以独立于任何特定模型来完成。为此，引入了递归规范的守护性概念。基本思想是，守护的递归规范恰好有一个解。

**定义 5.5.5 (守护性，第 1 部分)**

设 s 为一个 BSP_rec(A)-项。项 s 中（普通或递归）变量 x 的一次出现被称为守护，当且仅当它出现在动作前缀算子的操作数中，即 s 具有一个形式为 a.t 的子项，其中 a ∈ A 且 t 为 BSP_rec(A)-项，并且该 x 出现在 t 中。项 s 称为完全守护，当且仅当 s 中所有变量的所有出现都是守护的。递归规范 E 称为完全守护，当且仅当 E 中所有递归方程的所有右边都是完全守护的。

**示例 5.5.6 (守护性)**

- (i) 设 t1 ≡ a.X + Y + c.(b.0 + X)。在此项中，递归变量 X 的两次出现都是守护的：第一次出现是因为它是动作前缀算子 a. 的操作数，第二次出现是因为它出现在动作前缀算子 c. 的操作数中。Y 的出现是非守护的。因此，t1 不是完全守护的。

- (ii) 设 t2 ≡ a.X + Y + a.(b.0 + Y)。在此项中，X 的出现是守护的，而 Y 既有守护出现也有非守护出现。因此，t2 不是完全守护的。

- (iii) 设 t3 ≡ a.(X + Y)。X 和 Y 的出现都是守护的，因此 t3 是完全守护的。

- (iv) 递归规范 E1 = [X1 = a.X1, Y1 = a.X1] 是完全守护的。

- (v) 递归规范 E2 = {X2 = a.X2, Y2 = X2} 不是完全守护的，因为 X2 在方程 Y2 = X2 中出现为非守护。

仔细观察最后两个示例可知，定义 5.5.5 中提出的守护性概念过于严格。递归规范 E1 是完全守护的。回顾，守护规范应该在基本理论 BSP(A) 的某个适当模型中具有一个唯一解。假设情况如此，E1 中的递归变量 X1 和 Y1 各自在该模型中确定一个唯一进程。然而，递归规范 E2 不是完全守护的，这表明递归变量 X2 和 Y2 各自并不确定一个唯一进程。可以通过证明这两个递归规范在定理 5.3.4（递归规范等价）的意义上是等价的，来表明后者不成立，这意味着在 BSP(A) 的某个模型中，X1 和 Y1 的所有解也是 X2 和 Y2 的解，反之亦然。换句话说，这两个递归规范指定了完全相同的进程。

**示例 5.5.7 (守护性异常)** 再次考虑示例 5.5.6 中的递归规范。为了使在 BSP(A) 的某个给定模型中 X1 和 Y1 的所有解也是 X2 和 Y2 的解，只需证明 E2 中的递归方程（将 X2 和 Y2 的出现分别替换为 X1 和 Y1）可从进程理论 (BSP + E1)(A) 推导出来（定理 5.3.4）。这可以轻松实现，如下所示：

```
(BSP + E1)(A) |- X1 = a.X1
```

和

```
(BSP + E1)(A) |- Y1 = a.X1 = X1.
```

同样，X2 和 Y2 的所有解都是 X1 和 Y1 的解这一事实可以如下看出：

```
(BSP + E2)(A) |- X2 = a.X2
```

和

```
(BSP + E2)(A) |- Y2 = X2 = a.X2.
```

但这意味着 X1 和 Y1 确定唯一进程当且仅当 X2 和 Y2 确定唯一进程，这表明定义 5.5.5（守护性，第 1 部分）中引入的守护性概念不适合预期目的。

上述示例中观察到的异常原因在于，守护性的定义是纯语法的。它没有考虑到语法上不同的进程项在语义上可以是等价的。在以下定义中，定义了一种守护性概念，它还将上述示例中的 E2 包括为守护递归规范；该定义基于定义 5.5.5（守护性，第 1 部分）中定义的 *完全守护* 概念。

**定义 5.5.8 (守护性，第 2 部分)** 设 s 为一个 BSP_rec(A)-项。项 s 是守护的，当且仅当存在一个完全守护且可推导等于 s 的 BSP_rec(A)-项 t，即 BSP_rec(A) |- s = t。递归规范 E 是守护的，当且仅当它可以重写为一个完全守护的递归规范 F，即存在一个完全守护的递归规范 F，使得 Vr(E) = Vr(F) 且对于所有 X = t ∈ F，(BSP + E)(A) |- X = t。





### 示例 5.5.9（受保护的递归规范）
再次考虑递归规范 $E_2 = \{X_2 = a.X_2, Y_2 = X_2\}$。虽然该递归规范不是完全受保护的，但下列推导

$(BSP + E_2)(A) \vdash X_2 = a.X_2$

和

$(BSP + E_2)(A) \vdash Y_2 = X_2 = a.X_2$

表明它可以重写为完全受保护的递归规范 $F = \{X_2 = a.X_2, Y_2 = a.X_2\}$，表明它是受保护的。

请注意，尽管上述定义中的受保护性概念是在理论 BSP(A) 的上下文中定义的，但它们可以以直截了当的方式推广到任意进程理论。

仍然存在一个问题：定义 5.5.8 中定义的受保护性概念是否令人满意。为探讨此问题，引入了一种新的递归原则，该原则不允许存在受保护递归规范有多个解的模型。该原则称为递归规范原则。

### 定义 5.5.10（RSP）
假设某个等式理论及其模型。递归规范原则（RSP）是以下假设：理论签名上的受保护递归规范在模型中最多有一个解。

在进程理论 BSP(A) 及其模型 P(BSP(A))/\equiv 和 P(BSP_rec(A))/\equiv 的上下文中，以下定理成立。

### 定理 5.5.11（RSP 的有效性）
原则 RSP 在 BSP(A) 的项模型和 BSP_rec(A) 的项模型中均有效，即 P(BSP(A))/\equiv \models RSP 和 P(BSP_rec(A))/\equiv \models RSP。

证明。该定理是定理 5.5.29（递归原则之间的关系）和 5.5.23（AIP^\tau 的有效性）的推论，将在本节后面证明。请注意，这些定理仅针对带投影算子的理论证明。然而，由于 BSP(A) 和 BSP_rec(A) 扩展投影算子后是地基保守的，BSP(A) 和 BSP_rec(A) 项模型中的任何元素也是 (BSP + PR)(A) 和 (BSP + PR_rec)(A) 项模型中的元素。因此，如果没有投影算子的签名上的递归规范在带投影算子的理论的项模型中最多有一个解，那么它在没有投影算子的理论的项模型中也最多有一个解。

## 5.5 递归原则

通过引入递归原则 RSP 和 RDP，已经表明，在项模型 $\mathbb{P}(\text{BSP}_{\text{rec}}(A))/\leftrightarrow$ 中，理论 BSP(A) 签名上的每个受保护递归规范最多有一个解，BSP(A) 签名上的每个递归规范至少有一个解。合起来，这表明每个受保护递归规范恰好有一个解。因此，定义 5.5.8 中引入的受保护性概念确实是有意义的。

那么，如何利用递归原则来推理递归规范的等价性呢？一般来说，递归原则可能会影响可推导性的概念，如定义 2.2.8 所定义。因此，可以使用递归原则推导出某些进程理论项之间无法从理论基本公理推导出的等式，特别是涉及递归变量的等式。递归原则 RDP 不影响可推导性。然而，RSP 确实有影响。可推导性的详细重新定义在此处以及在引入其他递归原则的其余部分中均被省略。递归原则在涉及递归变量的等式推导中的应用通过示例来说明，例如下面的示例 5.5.12。

为澄清在推导中假设某个递归原则成立，其缩写会被添加到所使用的进程理论名称中。例如，记号 (BSP_rec + RSP)(A) 表示在假设 RSP 成立的同时，使用理论 BSP_rec(A) 进行推导。

### 示例 5.5.12（递归原则 RSP）
考虑示例 5.5.3（递归变量的等价性）中的递归规范 E1 = [X1 = a.X1] 和 E2 = [X2 = a.a.X2]。从直觉上讲，预期 X1 和 X2 定义相同的进程。如何在等式理论中捕捉这种（正确的）直觉？请注意，有必要考虑理论 (BSP + E1 + E2)(A) 或其扩展。只有当 E1 和 E2 是等式理论的一部分时，该理论才有手段来推理递归规范，特别是关于 X1 和 X2 的等价性。如示例 5.3.3 中已提及，仅使用 (BSP + E1 + E2)(A) 的基本公理来证明 X1 和 X2 的等价性的尝试不会成功。然而，假设递归原则 RSP，所需的等价性可以被证明。

首先，通过从进程理论 (BSP + E1)(A) 中推导出将 X2 的所有出现替换为 X1 出现后的 X2 方程，表明 X1 的任何解也是 X2 的解，如示例 5.3.3 中先前所示：

(BSP + E1)(A) |- X1 = a.X1 = a.a.X1.

其次，假设原则 RSP 有效。这意味着只考虑满足该原则的理论 (BSP + E1 + E2)(A) 的模型，例如项模型 $P((\text{BSP} + E1 + E2)(A))/\equiv \leftrightarrow$ 或 $P(\text{BSP}_{\text{rec}}(A))/\equiv \leftrightarrow$。RSP、E1 和 E2 均受保护的事实，以及每个 (BSP + E1 + E2)(A) 模型按定义包含 E1 和 E2 的解（参见定理 5.3.6（解与模型））的事实，表明在任何考虑的模型中，X1 和 X2 各恰好有一个解。由于 X1 的任何解也是 X2 的解，X1 和 X2 的解必须相同。这表明 X1 和 X2 在进程理论 (BSP + E1 + E2 + RSP)(A) 中可推导等价：

```
(BSP + E1 + E2 + RSP)(A) ⊢ X1 = X2.
```

请注意，导致此结论的推理完全与模型无关。它说明了如何使用递归原则 RSP 来推导涉及递归变量的等式。

### 示例 5.5.13（递归原则 RSP）
考虑以下两个递归规范

```
E = { X0 = a.X1, Xn+1 = a.Xn+2 + b.Xn | n ∈ N }
```

和

```
F = { Yi,0 = a.Yi,1, Yi,j+1 = a.Yi,j+2 + b.Yi,j+1 | i, j ∈ N }.
```

这些递归规范均受保护。因此，它们各自在项模型 $P(\text{BSP}_{\text{rec}}(A))/\equiv \leftrightarrow$ 中恰好有一个解。使用原则 RSP，可以证明对于任何自然数 i 和 n，(BSP + E + F + RSP)(A) ⊢ Xn = Yi,n。这表明，变量具有双索引的递归规范 F 可以简化为变量仅具有一个索引的递归规范 E。

达成所需结果的一种方法是，在将 Yi,j 的出现替换为 Xj 的出现后，表明 F 的方程可从 E 的方程推导出来。因此，必须表明 (BSP + E)(A) ⊢ X0 = a.X1 以及对于任何 j ∈ N，(BSP + E)(A) ⊢ Xj+1 = a.Xj+2 + b.Xj。显然，情况如此。此结果表明，Xj 的任何解对于任何 i ∈ N 也都是 Yi,j 的解。此外，E 和 F 在理论 (BSP + E + F + RSP)(A) 的任何模型中各恰好有一个解，从而得到所需结果：对于任何 i, n ∈ N，(BSP + E + F + RSP)(A) ⊢ Xn = Yi,n。

另一种表明 E 的方程可从 F 的方程推导出来的推理也能达到所需结果。在此方法中，E 中变量 Xn 的出现可以替换为 Y0,n（或任何其他 Yi,n）的出现。因此，必须表明 (BSP + F)(A) ⊢ Y0,0 = a.Y0,1 以及对于任何 \(n \in \mathbf{N}$，\((\text{BSP} + F)(A) \vdash Y_{0,n+1} = a.Y_{0,n+2} + b.Y_{0,n}$。这比上述证明要复杂得多，因为它需要额外证明对于任何 \(i, j \in \mathbf{N}$，\((\text{BSP} + F)(A) \vdash Y_{i,j} = Y_{i+1,j}$。

上述示例表明，原则 RSP 和受保护性概念既有意义又有用。BSP(A) 签名上的递归规范的受保护性意味着它在项模型 \(\mathbb{P}(\text{BSP}_{\text{rec}}(A))/\leftrightarrow_s$ 中具有唯一解，而 RSP 允许对受保护递归规范进行等式推理。事实证明，受保护性也是在考虑理论 \(\text{BSP}_{\text{rec}}(A)\) 及其项模型 \(\mathbb{P}(\text{BSP}_{\text{rec}}(A))/\leftrightarrow_s$ 时，表征具有唯一解的递归规范所需的确切概念。当 A 不为空时，BSP(A) 签名上具有有限或无限但可数个方程的每个未受保护递归规范在 \(\mathbb{P}(\text{BSP}_{\text{rec}}(A))/\leftrightarrow_s$ 中具有多个解。有限未受保护递归规范的证明如下。

### 命题 5.5.14（受保护性）
当 A 不为空时，理论 BSP(A) 签名上的每个有限未受保护递归规范在模型 \(\mathbb{P}(\text{BSP}_{\text{rec}}(A))/\leftrightarrow_s$ 中具有多个解。

**证明** 假设 E 是 BSP(A) 签名上具有有限个方程的未受保护递归规范。由于 E 未受保护，则要么存在 \(V_R(E)$ 中的变量 X 在 X 的方程中未受保护出现，要么存在数 \(n \ge 1\) 和 \(V_R(E)$ 中的变量序列 \(X_0, \dots, X_n$，使得 \(X_{i+1}$ 在 \(X_i$ 的方程中未受保护出现（\(i < n$）且 \(X_0$ 在 \(X_n$ 的方程中未受保护出现（即，存在一个“未受保护性循环”）。考虑第二种情况。第一种情况可以类似处理。设 p 为任意闭合 BSP(A)-项。考虑从 E 得到的递归规范 \(E_p$，即通过向 \(X_0, \dots, X_n$ 的每个方程添加一个额外的和项 p 得到，因此，如果 \(X_i = t_i$ 是 E 中的方程，则 \(X_i = t_i + p$ 成为 \(E_p$ 中的方程。设 \(X_i = t_i + p$ 和 \(X_{i+1} = t_{i+1} + p$（\(i < n$）为 \(E_p$ 中的方程。回顾 \(X_{i+1}$ 在 \(t_i$ 中未受保护出现，这意味着 \(t_i$ 可推导等于某项 s 的形式 \(s + X_{i+1}$。这意味着 \((\text{BSP} + E_p)(A) \vdash X_i = t_i + p = s + X_{i+1} + p = s + X_{i+1} + X_{i+1} + p = t_i + X_{i+1} + p$，即，\(X_i$ 有一个 \(X_{i+1}$ 和项。由此可得 \((\text{BSP} + E_p)(A) \vdash X_i = t_i + p = t_i + X_{i+1} + p = t_i + t_i + p = s + X_{i+1} + p = s + X_{i+1} + X_{i+1} + p = t_i + X_{i+1} + p = t_i + (t_{i+1} + p) + p = t_i + t_{i+1} + p = t_i + X_{i+1} + s + X_{i+1} + t_{i+1} + p = s + X_{i+1} + X_{i+1} + t_i$，即，\((\text{BSP} + E_p)(A) \vdash X_i = t_i$。因此，可得 \((\text{BSP} + E_p)(A) \vdash E$，且 \(E_p$ 的任何解也是 E 的解。当 A 不为空时，存在



可以为 \( p \) 选择无限多个不同的实例化（例如，对某些 \( a \in A \)，选择 \( 1, a, a.a, a.a.1, \dots \)）。

接下来，考虑表 5.2 的推演系统。它暗示，由任何递归常量定义的转换系统的每个状态都是 \( E \) 中方程右侧的一个子集。由于 \( E \) 只有有限多个方程，因此存在有限多个这样的子项。推演规则暗示，因此，有限递归规范中任何递归变量的转换系统的状态数是有限的。请注意，表 5.2 的推演系统还表明，进程 \( \mu X_i.E_p \) (\( i \le n \)) 等允许 \( p \) 的行为。这些行为中只有有限多个已经可以出现在每个 \( \mu X_i.E \) 中，因为相应的转换系统只有有限多个状态。由于 \( p \) 有无限多个选择，且 \( \mu X_i.E_p \) 的任何解也是 \( \mu X_i.E \) 的解，因此每个 \( \mu X_i.E \) 以及因此 \( E \) 都获得了无限多个不同的解。

上述属性假设动作集非空。如果动作集可以为空，则不难给出 BSP(\( A \)) 签名上只有一个解的无保护递归规范；参见练习 5.5.3。

似乎不存在独立于基本进程理论和精确模型的一般条件，能保证保护递归规范始终恰好是只有一个解的递归规范。在第 10 章中，引入了所谓的不可达进程。该进程可用于构造只有这一个单一解的无保护递归规范，即使存在动作也是如此（参见练习 10.3.2）。也存在保护递归规范有多个解的模型。在理论 BSP_rec(\( A \)) 的初始代数 I(BSP_rec(\( A \))) 中，参见定义 2.3.19（初始代数），一般来说许多保护递归规范有多个解。例如，考虑两个保护递归规范 \( E_1 = \{X = a.X\} \) 和 \( E_2 = \{Y = a.Y\} \)，其中 \( a \in A \)。因为理论 BSP_rec(\( A \)) – 不假设 RSP – 没有推导 \( X \) 和 \( Y \) 之间相等性的手段，初始代数 I(BSP_rec(\( A \))) 包含两个等价类 \( [\mu X.E_1]_= \) 和 \( [\mu Y.E_2]_= \)，它们都是 \( X \) 和 \( Y \) 的解。此外，(Usenko, 2002) 中的示例 4.5.2 引入了一个代数，可用于构造本书后面将介绍的包含顺序组合的理论的模型，在该模型中，每个方程右侧至少包含一个递归变量的保护递归规范都有无限多个解。然而，这些模型不再捕捉进程理论及其算子的直观语义。它们利用了构造等式理论模型的巨大自由度，但在进程规范和建模中没有意义。总之，所讨论的示例表明，保护性在所有可能情况下都不能捕捉递归规范解的唯一性。然而，所有示例都是特例或反直觉的情况。在实践中，保护性是一种适当且常用的方式，以与模型无关的方式捕捉递归规范解的唯一性。

一个有趣的观察是，原则 RDP 比为了捕捉所有只有一个解的递归规范而严格必要的要强：只需假设保护递归规范有解即可。这个较弱的原则称为受限递归定义原则。

### 定义 5.5.15 (RDP$^-$)
假设某个等式理论及其某个模型。*受限递归定义原则*（RDP$^-$）是以下假设：理论签名上的每个保护递归规范在该理论的模型中都有解。

### 定理 5.5.16 (RDP$^-$ 的（无）效性)
假设 BSP(A) 作为基本进程理论，原则 RDP$^-$ 在 P(BSP(A))$_{/\leftrightarrow}$ 中有效当且仅当它在 P(BSP(A))$_{/\leftrightarrow}$ 中无效，即，P(BSP(A))$_{/\leftrightarrow} \models$ RDP$^- \leftrightarrow$ P(BSP(A))$_{/\leftrightarrow} \not\models$ RDP$^-$。

证明 RDP$^-$ 在项模型 P(BSP(A))$_{/\leftrightarrow}$ 中的有效性是以下事实的直接结果：RDP 在 P(BSP$_{rec}$(A))$_{/\leftrightarrow}$ 中有效（定理 5.5.3），且 RDP 蕴含 RDP$^-$。RDP$^-$ 在模型 P(BSP(A))$_{/\leftrightarrow}$ 中的无效性源自证明该项模型中原则 RDP 无效性的同一示例（示例 5.3.5（无解））。

定理 5.5.2（RDP 的无效性）、5.5.3（RDP 的有效性）和 5.5.16（RDP$^-$ 的（无）效性）表明，RDP 和 RDP$^-$ 在项模型 P(BSP(A))$_{/\leftrightarrow}$ 中均无效，在项模型 P(BSP$_{rec}$(A))$_{/\leftrightarrow}$ 中均有效。也可以构造满足 RDP$^-$ 但不满足 RDP 的 BSP(A) 模型，例如项模型 P(BSP(A))$_{/\leftrightarrow}$ 扩展了所有常数 \(\mu X.E\) 的双相似性等价类，其中 X 为任意递归变量，E 为保护递归规范。

递归原则 RSP 和 RDP$^-$ 在项模型 P(BSP$_{rec}$(A))$_{/\leftrightarrow}$ 中的有效性再次确认，BSP(A) 签名上的每个保护递归规范在 P(BSP$_{rec}$(A))$_{/\leftrightarrow}$ 中都有且仅有一个解。回顾一下，定理 5.5.11 的证明（声称原则 RSP 在 BSP(A) 和 BSP$_{rec}$(A) 的项模型中有效）实际上被推迟了。给定的证明使用了另一个递归原则的有效性，即受限近似归纳原则（AIP'）。该递归原则基于以下思想：递归规范的解（一个潜在无限进程）可以通过其有限投影序列来近似，使用第 4.5 节引入的投影算子。每个这样的有限投影都可以被视为解本身的近似。在计算机科学和数学中，尤其是在进程代数中，用一系列近似来描述无限对象是非常常见的。AIP' 的精髓在于，如果两个进程（例如，但不一定是，某些递归规范的两个解）的所有有限投影都相等，则可以认为它们相等。然而，正如名称所暗示的那样，AIP' 在一定程度上限制了这一基本思想。它实际上是更一般递归原则的受限版本，该原则精确地捕捉了这一思想，即近似归纳原则（AIP）。请注意，原则 AIP 和 AIP' 明确引用了进程的投影。因此，要求所考虑的基本理论包含投影算子。因此，在以下内容中，所考虑的基本理论是 (BSP + PR)(A) 和 (BSP + PR)_rec(A)，而不是 BSP(A) 和 BSP_rec(A)。

### 定义 5.5.17 (AIP)
近似归纳原则（AIP）是以下假设：对于任意 (BSP + PR)_rec(A)-项 s 和 t，如果对于所有自然数 n \in \mathbf{N}，(BSP + PR)_rec(A) \vdash \tau_n(s) = \tau_n(t)，则 ((BSP + PR)_rec(A) + AIP)(A) \vdash s = t。

AIP 的一个等价表述是，在推导 \tau_n(s) = \tau_n(t) 时也允许使用原则 AIP，即，(BSP + PR)_rec(A) \vdash \tau_n(s) = \tau_n(t) 可以替换为 ((BSP + PR)_rec(A) + AIP)(A) \vdash \tau_n(s) = \tau_n(t)。此外，请注意，上述定义是用理论 (BSP + PR)_rec(A) 来表述的。然而，该原则可以定义为包含投影算子的任意进程理论，也可以是没有递归的理论。在其余部分，它也用于其他理论，无需进一步说明。

### 示例 5.5.18 (AIP)
再次考虑递归规范 {X_1 = a.X_1} 和 {X_2 = a.a.X_2}。使用 AIP，可以证明 X_1 和 X_2 表示同一个进程，即可以证明 (BSP + PR)_rec(A) \vdash X_1 = X_2。

回顾符号 4.6.6（n-重动作前缀）。使用自然归纳法，不难证明，对于任何自然数 n \in \mathbf{N}，

```
(BSP + PR)_rec(A) \vdash \tau_n(X_1) = a^n 0
```

和

```
(BSP + PR)_rec(A) \vdash \tau_n(X_2) = a^n 0.
```





## 5.5 递归原则

因此，对于任何自然数 \( n \in \mathbf{N} \),

\[
(\text{BSP} + \text{PR})_{\text{rec}}(A) \vdash \pi_n(X_1) = a'^n0 = \pi_n(X_2).
\]

使用 AIP 得到

\[
((\text{BSP} + \text{PR})_{\text{rec}} + \text{AIP})(A) \vdash X_1 = X_2.
\]

不幸的是，原则 AIP 在理论 \( (\text{BSP} + \text{PR})_{\text{rec}}(A) \) 的项模型中不成立。它在 \( (\text{BSP} + \text{PR})(A) \) 的项模型中成立，但该模型并不十分有趣，因为并非所有递归规范在该模型中都有解。以下定理的证明使用了一种新记号，\( \sum \)，它将选择算子 + 推广到任意数量进程之间的选择。

### 记号 5.5.19（广义选择）

设 \( I \subset \mathbf{N} \) 为自然数的某个有限索引集，\( j \in \mathbf{N} \setminus I \) 为不在 \( I \) 中的新索引，且 \( t_i \) 对于所有 \( i \in I \cup \{j\} \) 为包含选择算子 + 的某个进程理论中的任意项。

\[
\sum_{i \in \emptyset} t_i \equiv 0 \quad \text{and} \quad \sum_{i \in I \cup \{j\}} t_i \equiv t_j + \sum_{i \in I} t_i.
\]

此时，上述记号仅是一种缩写。在第 10 章中，一个真正的选择量词，即与 0 作为其单位元的二元算子 + 对应的量词，将作为算子添加到进程理论中。

### 定理 5.5.20（AIP 的（非）有效性）

原则 AIP 在 \( \text{P}((\text{BSP} + \text{PR})(A))_{\bowtie} \) 中有效，在 \( \text{P}((\text{BSP} + \text{PR})(A))_{\bowtie / \bowtie} \) 中无效。即，\( \text{P}((\text{BSP} + \text{PR})(A))_{\bowtie} \models \text{AIP} \) 且 \( \text{P}((\text{BSP} + \text{PR})(A))_{\bowtie / \bowtie} \not\models \text{AIP} \)。

**证明** 首先，证明递归原则 AIP 在项模型 \( \text{P}((\text{BSP} + \text{PR})(A))_{\bowtie} \) 中成立。设 \( p \) 和 \( q \) 为闭式 \( (\text{BSP} + \text{PR})(A) \)-项，使得对所有自然数 \( n \in \mathbf{N} \)，\( \pi_n(p) \bowtie \pi_n(q) \)。需要证明 \( p \bowtie q \)。根据定理 4.5.4（有界深度），存在自然数 \( n_1 \) 和 \( n_2 \)，使得对于所有 \( k_1 \ge n_1 \) 和 \( k_2 \ge n_2 \)，\( (\text{BSP} + \text{PR})(A) \vdash \pi_{k_1}(p) = p \) 和 \( (\text{BSP} + \text{PR})(A) \vdash \pi_{k_2}(q) = q \)。因此，对于所有 \( k \ge \max(n_1, n_2) \)，\( \pi_k(q) \bowtie q \)。回顾假设 \( \pi_n(p) \bowtie \pi_n(q) \) 对所有 \( n \in \mathbf{N} \) 成立。取任意 \( n' \ge \max(n_1, n_2) \)，可得 \( p \bowtie \pi_{n'}(p) \bowtie \pi_{n'}(q) \bowtie q \)。因此，原则 AIP 在模型 \( \text{P}((\text{BSP} + \text{PR})(A))_{\bowtie} \) 中有效。

其次，证明原则 AIP 在项模型 \( \text{P}((\text{BSP} + \text{PR})_{\text{rec}}(A))_{\bowtie / \bowtie} \) 中无效。考虑递归规范 \( \{X_n = a'^n0 + X_{n+1} \mid n \in \mathbf{N}\} \) 和 \( \{Y = a.Y\} \)。如示例 5.5.18（AIP）中所示，可以证明 \( (\text{BSP} + \text{PR})_{\text{rec}}(A) \vdash \)

\[
\pi_n(Y) = a'^n0 \text{ for all } n \in \mathbf{N}.
\]

此外，显然 \( (\text{BSP} + \text{PR})(A) \vdash a'^n0 = \pi_n(a'^n0) \) 对所有 \( n \in \mathbf{N} \)。

通过归纳，可以证明，对于任何自然数 \( n \in \mathbf{N} \),

\[
(\text{BSP} + \text{PR})_{\text{rec}}(A) \vdash X_0 = \sum_{i=0}^n a'^i0 + X_{n+1}.
\]

这导致

\[
(\text{BSP} + \text{PR})_{\text{rec}}(A) \vdash X_0 = X_0 + a'^n0
\]

如下，第二步使用公理 A3：

\[
\begin{aligned}
(\text{BSP} + \text{PR})_{\text{rec}}(A) \vdash X_0 &= \sum_{i=0}^n a'^i0 + X_{n+1} \\
&= \sum_{i=0}^n a'^i0 + a'^n0 + X_{n+1} \\
&= X_0 + a'^n0.
\end{aligned}
\]

因此，对于任何自然数 \( n \in \mathbf{N} \),

\[
\begin{aligned}
(\text{BSP} + \text{PR})_{\text{rec}}(A) \vdash \pi_n(X_0 + Y) &= \pi_n(X_0) + \pi_n(Y) \\
&= \pi_n(X_0) + a'^n0 \\
&= \pi_n(X_0) + \pi_n(a'^n0) \\
&= \pi_n(X_0 + a'^n0) \\
&= \pi_n(X_0).
\end{aligned}
\]

然后应用 AIP 得到

\[
((\text{BSP} + \text{PR})_{\text{rec}} + \text{AIP})(A) \vdash X_0 + Y = X_0.
\]

假设现在 AIP 在模型 \(\mathsf{P}((\text{BSP} + \text{PR})_{\text{rec}}(A))/\leftrightarrow\) 中有效。这产生 \(X_0 + Y \leftrightarrow X_0\)。然而，项 \(X_0 + Y\) 表现出如下的无限 \(a\) 执行路径：

\[
X_0 + Y \xrightarrow{a} Y \xrightarrow{a} Y \dots \xrightarrow{a} Y \xrightarrow{a} \dots
\]

另一方面，进程项 \(X_0\) 只允许有限的 \(a\) 执行路径。每条这样的路径形式如下

\[
X_0 \xrightarrow{a} a'^n0 \xrightarrow{a} a'^{n-1}0 \dots \xrightarrow{a} 0,
\]

对于某些 \(n \ge 1\)。然而，这意味着 \(X_0 + Y\) 和 \(X_0\) 不能是双模相等的，即，

\[
X_0 + Y \not\leftrightarrow X_0.
\]

当按照第 3 章解释的那样进行双模博弈时，很明显，扮演 \(X_0\) 的玩家在某个时刻将无法再匹配进程 \(X_0 + Y\) 的无限 \(a\) 序列的移动，无论在初始状态中选择 \(X_0\) 的哪条执行路径。这意味着矛盾，因此，作为结论，原则 AIP 在 \(\mathsf{P}((\text{BSP} + \text{PR})_{\text{rec}}(A))/\leftrightarrow\) 中无效。\(\square\)

近似归纳原则的问题在于，它只能区分在行为的有限初始部分上不同的进程。上述证明中的两个进程项 \(X_0 + Y\) 和 \(X_0\) 在其行为的任何有限初始部分上都不相同。因此，AIP 过于强：它在带有递归的基本进程理论的标准项模型中无效。原则 AIP⁻ 通过要求考虑中的一个进程项应是守卫的，来限制 AIP 的适用性，解决了观察到的问题。这个受限版本被证明在标准项模型中有效。它还可以按预期用于在标准项模型中证明 RSP 的有效性。

### 定义 5.5.21（AIP⁻）

受限近似归纳原则（AIP⁻）是以下假设：对于任意 \( (\text{BSP} + \text{PR})_{\text{rec}}(A)\)-项 \( s\) 和 \( t\)，使得 \( t\) 是守卫的，如果 \( (\text{BSP} + \text{PR})_{\text{rec}}(A) \vdash \tau_n(s) = \tau_n(t)\) 对所有自然数 \( n \in \mathbf{N}\)，则 \( ((\text{BSP} + \text{PR})_{\text{rec}} + \text{AIP}^-)(A) \vdash s = t\)。

与 AIP 同样，在这种情况下，假设 \( (\text{BSP} + \text{PR})_{\text{rec}}(A) \vdash \tau_n(s) = \tau_n(t)\) 可以替换为 \( ((\text{BSP} + \text{PR})_{\text{rec}} + \text{AIP}^-)(A) \vdash \tau_n(s) = \tau_n(t)\)。同样，AIP⁻ 可以在其他进程理论的上下文中直接定义。

### 示例 5.5.22（AIP⁻）

再次考虑递归规范 \( \{X_1 = a.X_1\}\) 和 \( \{X_2 = a.a.X_2\}\)。如示例 5.5.18（AIP）中解释，\( (\text{BSP} + \text{PR})_{\text{rec}}(A) \vdash \tau_n(X_1) = a^n0\) 和 \( (\text{BSP} + \text{PR})_{\text{rec}}(A) \vdash \tau_n(X_2) = a^n0\)，因此 \( (\text{BSP} + \text{PR})_{\text{rec}}(A) \vdash \tau_n(X_1) = \tau_n(X_2)\)，对于所有自然数 \( n \in \mathbf{N}\)。由于 \( X_1\) 和 \( X_2\) 是守卫的，应用 AIP⁻ 得到 \( ((\text{BSP} + \text{PR})_{\text{rec}} + \text{AIP}^-)(A) \vdash X_1 = X_2\)。

### 定理 5.5.23（AIP⁻ 的有效性）

原则 AIP⁻ 在项模型 \( \text{P}((\text{BSP} + \text{PR})(A))_{\leftrightarrow}\) 和项模型 \( \text{P}((\text{BSP} + \text{PR})_{\text{rec}}(A))_{\leftrightarrow}\) 中都有效。即，\( \text{P}((\text{BSP} + \text{PR})(A))_{\leftrightarrow} \models \text{AIP}^-\) 且 \( \text{P}((\text{BSP} + \text{PR})_{\text{rec}}(A))_{\leftrightarrow} \models \text{AIP}^-\)。

**证明** \( \text{P}((\text{BSP} + \text{PR})(A))_{\leftrightarrow} \models \text{AIP}^-\) 的事实立即来自以下观察：AIP 蕴含 AIP⁻，以及 \( \text{P}((\text{BSP} + \text{PR})(A))_{\leftrightarrow} \models \text{AIP}\)（定理 5.5.20）。定理的第二部分证明如下。设 \( p, q \in \text{C}((\text{BSP} + \text{PR})_{\text{rec}}(A))\)，使得 \( p\) 是守卫的，且 \( \tau_n(p) \leftrightarrow \tau_n(q)\) 对所有自然数 \( n \in \mathbf{N}\)。需要证明 \( p \leftrightarrow q\)。根据守卫性的定义，存在完全守卫项 \( p' \in \text{C}((\text{BSP} + \text{PR})_{\text{rec}}(A))\)，使得 \( p \leftrightarrow p'\)。只需证明 \( p' \leftrightarrow q\)。在闭式上定义关系 \( R\)：

\[
R = \{ (u, v) \in (\mathcal{C}(\text{BSP} + \text{PR})_{\text{rec}}(A))^2 \mid \pi_n(u) \equiv \pi_n(v) \text{ for all } n \in \mathbf{N} \text{ and } u \text{ is completely guarded} \}.
\]

显然，\( (p', q') \in R\)。剩下的就是证明 \( R\) 是双模关系。

考虑任意对 \( (u, v) \in R\)。出于技术原因，证明的各部分按不同于通常的顺序呈现。

- 假设 \( v \xrightarrow{a} v'\) 对某些 \( a \in A\) 和闭式项 \( v' \in \mathcal{C}((\text{BSP} + \text{PR})_{\text{rec}}(A))\)。需要证明存在 \( u' \in \mathcal{C}((\text{BSP} + \text{PR})_{\text{rec}}(A))\)，使得 \( u \xrightarrow{a} u'\) 且 \( (u', v') \in R\)。

定义，对于任何自然数 \( m \in \mathbf{N}\)，

\[
S_m = \{ u' \in \mathcal{C}((\text{BSP} + \text{PR})_{\text{rec}}(A)) \mid u \xrightarrow{a} u' \text{ and } \pi_m(u') \equiv \pi_m(v') \}.
\]

集合 \( S_m\) 表示所有从 \( u\) 通过执行一次 \( a\) 可达且与 \( v'\) 至深度 \( m\) 双模相等的进程。

然后，可以作出以下观察：

- (i) 对于任何自然数 \( i \in \mathbf{N}\)，\( S_i \supseteq S_{i+1}\)。这来自以下观察：对于任何闭式 \( (\text{BSP} + \text{PR})_{\text{rec}}(A)\)-项 \( p\) 和 \( q\) 以及自然数 \( k \in \mathbf{N}\)，\( \pi_{k+1}(p) \equiv \pi_{k+1}(q)\) 蕴含 \( \pi_k(p) \equiv \pi_k(q)$（参见练习 5.5.8）。

- (ii) 对于任何自然数 \( i \in \mathbf{N}\)，\( S_i \neq \emptyset$。要看这一点，设 \( i \in \mathbf{N}$ 为某个自然数。从 \( v \xrightarrow{a} v'$ 和第 4.5 节表 4.6 中投影算子的推导规则，可得对于任何 \( i \in \mathbf{N}$，\( \pi_{i+1}(v) \xrightarrow{a} \pi_i(v')$。由此，以及 \( \pi_{i+1}(u) \equiv \pi_{i+1}(v)$（假设 \( (u, v) \in R$），可得存在闭式 \( (\text{BSP} + \text{PR})_{\text{rec}}(A)$-项 \( u'$，使得 \( \pi_{i+1}(u) \xrightarrow{a} u'$ 且 \( u \xrightarrow{a} \pi_i(v')$。检查投影算子的推导规则可知，必然存在某个闭式 \( (\text{BSP} + \text{PR})_{\text{rec}}(A)$-项 \( u'$，使得 \( u' \equiv \pi_i(u')$ 且 \( u \xrightarrow{a} u'$。因此，对某些 \( u'$，\( \pi_i(u') \equiv \pi_i(v')$。然后，根据 \( S_i$ 的定义，\( u' \in S_i$。因此 \( S_i \neq \emptyset$。

- (iii) 对于任何自然数 \( i \in \mathbf{N}$，\( S_i$ 是有限的。这立即来自以下事实：\( u$ 是完全守卫的，且推导规则的性质是，在一次转换中，从完全守卫项只能到达有限数量的项（参见练习 5.5.9）。

从这些观察中，可以得出结论 \( \bigcap_{i \in \mathbf{N}} S_i \neq \emptyset$。取某个 \( u' \in \bigcap_{i \in \mathbf{N}} S_i$。观察到，根据集合 \( S_i$ 的定义，必然 \( u \xrightarrow{a} u'$。由于 \( u' \in S_i$ 对所有自然数 \( i \in \mathbf{N}$，可得 \( \pi_i(u') \equiv \pi_i(v')$ 对所有自然数 \( i \in \mathbf{N}$。它得出



## 5.5 递归原则

from the definition of R that (u', v') ∈ R, which completes this case of the proof.

- Suppose that u ↓ u' for some action a ∈ A and closed term u' ∈ C((BSP + PR)rec(A)). It has to be proven that there exists a v' ∈ C((BSP + PR)rec(A)) such that v ↓ v' and (u', v') ∈ R. Define, similar to the previous case, for any natural number m ∈ N, T_m = {v* ∈ C((BSP + PR)rec(A)) | v ↓ v* and π_m(u') ⇔_{T_m} π_m(v*)}.

Observe that the sequence (T_i)_{i∈N} is decreasing and that all T_i are non-empty. For each i ∈ N, pick a term v_i ∈ T_i. Then, v ↓ v_i by definition. By the previous item, there are u_i such that u ↓ u_i and (u_i, v_i) ∈ R for all i ∈ N. As before, since u can be closely guarded, it follows that only a finite number of terms can be reached from u. Therefore, the sequence (u_i)_{i∈N} must contain at least one element infinitely often. Let u* be a term that occurs infinitely often in (u_i)_{i∈N} and k a natural number such that u* = u_k. It is claimed that (u*, v_k) ∈ R, thus finishing the proof. To see that this claim indeed holds, one needs to prove that π_n(u') ⇔_{T_n} π_n(v_k) for all n ∈ N. Let n be an arbitrary natural number. Let I be a natural number such that I ≥ n and u* ≡ u_I. Then π_n(u') ⇔_{T_n} π_n(v_I) follows from the facts that v_I ∈ T_I and T_I ⊆ T_n. Furthermore (u*, v_i) ∈ R and (u*, v_k) ∈ R are obtained from (u_i, v_i) ∈ R and u* ≡ u_i and (u_k, v_k) ∈ R and u* ≡ u_k. Therefore, π_n(u') ⇔_{T_n} π_n(v_I) ⇔_{T_n} π_n(v_k). Thus, π_n(u') ⇔_{T_n} π_n(v_k) for all n ∈ N and thus (u', v_k) ∈ R.

- Suppose that u↓. From the term deduction rules for projection operators, see Table 4.6, it follows that π_n(u)↓ for all n ∈ N. Since π_n(u) ⇔_{T_n} π_n(v), it follows that π_n(v)↓ for all n ∈ N. Suppose that v↓. Then, by the term deduction rules in Table 4.6, π_n(v)↓ for all n ∈ N. This results in a contradiction and therefore v↓.

- Suppose that v↓. Using a reasoning similar to the previous case, it can be shown that u↓, completing the proof.

At this point, five recursion principles have been discussed: RDP, RSP, RDP-, AIP, and AIP-. It is interesting to consider the relations between these principles. Obviously, by their definitions, RDP implies RDP- and AIP implies AIP-. The most interesting relation is the one already hinted at earlier, namely that validity of AIP- implies validity of RSP. The latter is only true under the assumption that the equational theory under consideration has the so-called head-normal-form (HNF) property. This is usually the case. The relations between the recursion principles are visualized in Figure 5.5, where an arrow connecting two principles indicates a logical implication. To formally prove these relations, the HNF property needs to be introduced, and some intermediate results are needed.

![](img/619ff34883e27f18a1edbc94b2635249_157_0.png)

Fig. 5.5. Relation between the recursion principles.

### Definition 5.5.24 (Head normal form)

Consider an equational theory $T(A)$ that extends BSP(A), as defined in Definition 2.2.14. The set of *head normal forms* of theory $T(A)$ is inductively defined as follows. The constants 0 and 1 are head normal forms; for any action $a \in A$ and $T(A)$-term $t$, $a.t$ is a head normal form; for any head normal forms $s$ and $t$, $s + t$ is a head normal form. Theory $T(A)$ is said to satisfy the *head-normal-form (HNF) property* if and only if every guarded $T(A)$-term can be rewritten into a head normal form, i.e., for every guarded $T(A)$-term $s$, there is a head normal form $t$ such that $T(A) \vdash s = t$.

Head normal forms can always be rewritten into a very specific form.

### Proposition 5.5.25 (Head normal forms)

Consider a theory $T(A)$ that extends BSP(A). For any head normal form $t$ of $T(A)$, there is a natural number $n \in \mathbb{N}$ such that, for any $i < n$, there are $a_i \in A$ and $T(A)$-terms $t_i$ such that
$$T(A) \vdash t = \sum_{i < n} a_i.t_i(+1),$$
where the $\sum$ notation is the generalized choice notation introduced in Notation 5.5.19 and the notation ‘(+s)’ for some term $s$ denotes an optional $s$-summand which may or may not be present.

**Proof** Straightforward via induction on the structure of head normal form $t$.

### Proposition 5.5.26 (HNF property)

Process theory (BSP + PR)rec(A) satisfies the HNF property.

Proof It needs to be proven that every guarded (BSP+PR)rec(A)-term s can be rewritten into a head normal form. By Definition 5.5.8 (Guardedness, part 2), it can be assumed without loss of generality that s is completely guarded. The proof goes via induction on the structure of s.

- s ≡ 1 or s ≡ 0. Term s is a head normal form by definition.

- s ≡ a.s' for some a ∈ A and (BSP + PR)rec(A)-term s'. Again, term s is a head normal form by definition.

- s ≡ s' + s'' for some completely guarded process terms s' and s''. By induction, there exist head normal forms t' and t'' such that

(BSP + PR)rec(A) ⊢ s' = t'.

and

(BSP + PR)rec(A) ⊢ s'' = t''.

Hence, t' + t'' is a head normal form such that (BSP+PR)rec(A) ⊢ s = s' + s'' = t' + t'', which proves this case.

- s ≡ π_n(s') for some natural number n ∈ N and some completely guarded process term s'. By induction, there is a head normal form t such that

(BSP + PR)rec(A) ⊢ s' = t.

By Proposition 5.5.25 (Head normal forms), there exists a natural number m ∈ N such that for any i < m, there are a_i ∈ A and terms t_i such that

(BSP + PR)rec(A) ⊢ s' = Σ_{i<m} a_i.t_i(+1).

If m = 0, then either (BSP + PR)rec(A) ⊢ s = π_n(s') = 0 or (BSP + PR)rec(A) ⊢ s = π_n(s') = 1. In both cases, s is therefore derivably equal to a head normal form. Assume that m > 0.

(BSP + PR)rec(A) ⊢ s = π_n(s') = Σ_{i<m} π_n(a_i.t_i(+1)) = Σ_{i<m} π_n(a_i.t_i) + (π_n(1)).

If n = 0, then (BSP + PR)rec(A) ⊢ s = Σ_{i<m} π_n(a_i.t_i) + (π_n(1)) = 0(+1).

If n > 0, (BSP + PR)rec(A) ⊢ s = Σ_{i<m} π_n(a_i.t_i) + (π_n(1)) = Σ_{i<m} a_i.π_{n-1}(t_i) + 1).

The last term in the last two derivations is in both cases a head normal form, which completes the proof for this case.

- s = x for some (normal or recursion) variable x. Then s is not completely guarded, which means this case cannot occur.

The next proposition states that any projection of any solution of a recursion variable specified by a guarded recursive specification can be rewritten into an equivalent closed (BSP + PR)(A)-term, i.e., a term without any variables. The intuition behind this result is that any guarded recursive specification can be rewritten such that the recursion variables in the right-hand sides of the equation in the specifications occur in the scope of any desirable number of nested action-prefix operators, in particular a number larger than the depth of the projection. Recall Definition 2.2.6 (Substitution). Let, for any term t over some arbitrary signature and variable x, t[x/t] denote the substitution that maps x to t and all other variables onto themselves.

### Proposition 5.5.27 (Projections of guarded recursive specifications)

Let E be a guarded recursive specification and X a recursion variable in V_R(E). For any natural number n, there is a closed (BSP + PR)(A)-term p, such that for any (BSP + PR)rec(A)-term t satisfying the recursive specification of X, i.e., (BSP + PR)rec(A) ⊢ E[t/X], (BSP + PR)rec(A) ⊢ π_n(t) = p.

**Proof**

Assume without loss of generality that recursive specification E is completely guarded.

Let X = t_X be the recursive equation defining X in E. Since E is guarded, based on Propositions 5.5.26 (HNF property) and 5.5.25 (Head normal forms), it follows that

```
(BSP + PR)rec(A) ⊢ t = t_X[t/X] = Σ_{i<m} a_i.t_i[t/X](+1),
```

for some natural number m in N and actions and terms t_i for any i < m. It follows immediately that

```
(BSP + PR)rec(A) ⊢ π_n(t) = π_n(t) = Σ_{i<m} a_i.π_i[t/X](+1),
```

for any natural number n in N.

Therefore, in the remainder, a slightly more general property is proven, namely that, for any natural number n, and any head normal form Σ_{i<l} b_i.s_i(+1) with l in N, and for any i < l, actions b_i and (BSP + PR)rec(A)-terms s_i, such that the s_i contain only recursion variables in V_R(E), there is a closed (BSP + PR)(A)-term q, such that

```
(BSP + PR)rec(A) ⊢ π_n(Σ_{i<l} b_i.s_i[t/X](+1)) = q.
```





## 5.5 递归原则

这个广义属性可以通过对 n 进行归纳来证明。首先，假设 n = 0。那么，

(BSP + PR)rec(A) ⊢
\(\pi_0(\sum_{i<l} b_i.s_i[t/X](+1)) = \sum_{i<l} \pi_0(b_i.s_i[t/X])(+ \pi_0(1)) = 0(+1)\),

这满足基础情况。其次，假设 n > 0。那么，

(BSP + PR)rec(A) ⊢
\(\pi_n(\sum_{i<l} b_i.s_i[t/X](+1)) = \sum_{i<l} b_i.\pi_{n-1}(s_i[t/X])(+1)\).

回顾，s<sub>i</sub> 仅包含来自 V<sub>R</sub>(E) 的递归变量，不包含其他变量，且 E 完全受保护。由此可知，所有 s<sub>i</sub> 都是受保护的，因为 s<sub>i</sub> 中任何未受保护的变量出现都可以替换为该变量定义方程的右侧。因此，根据命题 5.5.26（HNF 属性），每个 s<sub>i</sub> 都可以重写为头范式 \(\sum_{j<k} b'_j.s'(j)\)，其中 \(k \in \mathbf{N}\)，且对于任意 \(j < k\)，动作 \(b'_j\) 和 (BSP + PR)rec(A)-项 \(s'_j\) 不包含 V<sub>R</sub>(E) 以外的其他变量。归纳得出，对于每个 s<sub>i</sub>，存在一个闭式 (BSP + PR)(A)-项 q<sub>i</sub>，使得

(BSP + PR)rec(A) ⊢
\(\pi_{n-1}(s_i[t/X]) = \pi_{n-1}(\sum_{j<k} b'_j.s'_j[t/X](+1)) = q_i\).

将此代入先前的结果可得，

(BSP + PR)rec(A) ⊢ \(\pi_n(\sum_{i<l} b_i.s_i[t/X](+1)) = \sum_{i<l} b_i.q_i(+1)\),

这也完成了此情形的证明。

现在可以直接推导出以下定理。它意味着任何两个受保护递归规范的所有解的有限投影之间都存在可推导的相等性。

### 定理 5.5.28（投影定理）
设 E 为受保护递归规范，X 为 V<sub>R</sub>(E) 中的递归变量。对于任何满足 X 递归规范的 (BSP + PR)rec(A)-项 s 和 t 以及任何自然数 n，(BSP + PR)rec(A) ⊢ \(\pi_n(s) = \pi_n(t)\)。

*证明* 根据上述命题 5.5.27，可立即得出：对于任何自然数 n，存在闭式 (BSP + PR)(A)-项 p，使得 (BSP + PR)rec(A) ⊢ \(\pi_n(s) = p = \pi_n(t)\)。

请注意，投影定理未使用理论 (BSP + PR)rec(A) 的任何基本方面，只使用了其满足 HNF 属性这一事实。它可以推广到任何扩展 (BSP + PR)rec(A) 并满足该属性的进程理论。

### 定理 5.5.29（递归原则之间的关系）
设 T(A) 为扩展 (BSP + PR)(A) 的某个不含递归的等式理论。设 Trec(A) 为相应的含递归理论。

- (i) RDP 蕴含 RDP-；
- (ii) AIP 蕴含 AIP-；
- (iii) 如果 Trec(A) 满足 HNF 属性，则 AIP- 蕴含 RSP。

*证明* 前两个蕴含关系直接从原则的定义中得出。

第三个更为复杂。设 M 为带有定义域 M 的进程理论 Trec(A) 的某个模型。假设 M |= AIP-。需要证明 M |= RSP。设 E 为任意受保护递归规范，X 为 V_R(E) 中的递归变量。假设 s 和 r 是满足 X 递归规范的两个 Trec(A)-项。注意，由于 E 是受保护的，这意味着 s 和 t 都是受保护的。根据定理 5.5.28（投影定理）推广到 Trec(A)（这是允许的，因为 Trec(A) 满足 HNF 属性），对于所有自然数 n ∈ N，Trec(A) |= π_n(s) = π_n(t)。然后应用 AIP- 得出 Trec(A) |= s = t。现在假设 t 和 κ 是 E 的两个解。由于 s 和 t 可以是任意变量等，不失一般性，假设对于某个变量赋值 α，有 t(X) = t_a(s) 和 κ(X) = κ_a(t)。那么，Trec(A) |= s = t 意味着 M |= s = t，进而意味着 t_a(s) = M κ_a(t)。由于 E、X、s 和 t 均为任意选择，一个受保护递归规范至多有一个解，这意味着 M |= RSP。

请注意，本节前面给出的定理 5.5.11（RSP 的有效性）可以从上述结果和定理 5.5.23（AIP- 的有效性）直接推导出来，如定理 5.5.11 的证明中所述。

在本节末尾，考虑递归原则是否会影响基本理论 (BSP + PR)(A) 中闭式项之间可推导的相等性，这很有趣。结果表明并非如此。

### 定理 5.5.30（保守基扩展）
理论 (BSP+PR)rec(A) 扩展本节考虑的五种递归原则的任意组合，是理论 (BSP + PR)(A) 的保守基扩展。

*证明* 沿定理 5.4.8（保守基扩展 BSPrec(A)）的证明思路，可以证明 (BSP + PR)rec(A) 是 (BSP + PR)(A) 的保守基扩展。由于 RDP 不影响可推导性，因此对 (BSP + PR)rec(A) 的任何 RDP 扩展，所需的保守性结果立即得出。根据定理 4.5.4（有界深度），任何满足 AIP 条件的两个闭式 (BSP + PR)(A)-项在理论 (BSP + PR)(A) 中已经可推导相等。因此，对 (BSP + PR)(A) 的任何 AIP 原则扩展也是 (BSP + PR)(A) 的保守基扩展。定理 5.5.29（递归原则之间的关系）完成了证明。

请注意，将 (BSP + PR)rec(A) 与 AIP、AIRP 或 RSP 中的任何原则扩展，都不是 (BSP + PR)rec(A) 的保守基扩展。事实上，这些递归原则的目的正是为了推导在基本理论 (BSP + PR)rec(A) 中无法推导的含递归变量项之间的相等性。将 (BSP + PR)rec(A) 与 RDP 或 RDP- 扩展与 (BSP + PR)rec(A) 相同，因此这些扩展平凡地是保守的。

## 练习

- 5.5.1 判断以下各项中递归变量 X 的出现是受保护、未受保护还是两者皆有：aX, Y + bX, b(X + Y), aY + X。

- 5.5.2 判断以下递归规范是受保护还是未受保护：{X = Y, Y = a.X}, {X = a.X + Z, Y = b.Z + X, Z = c.X + Y}。

- 5.5.3 考虑带有模型 P(BSPrec(A))/≡τ√ 的 BSPrec(A)，并假设 A = ∅。给出一个只有一个解的未受保护递归规范。

- 5.5.4 考虑递归规范 {X = a.X + b.c.X}。计算 τ0(X)、τ1(X) 和 τ2(X)。

- 5.5.5 考虑递归规范 E = {X = a.X}。证明对于任何自然数 n ∈ N，(BSP + PR + E)(A) ⊢ τn(X) = a'^n 0。

- 5.5.6 考虑递归规范 {X = a.X + b.X}。确定每个自然数 n ∈ N 的 τn(X)。

- 5.5.7 考虑递归规范 E1 = {X = a.X + b.X} 和 E2 = {Y = a.Y + b.Z, Z = a.Z + b.Y}。证明 (BSP + E1 + E2 + RSP)(A) ⊢ X = Y。

- 5.5.8 证明对于任何闭式 (BSP + PR)rec(A)-项 p 和 q 以及自然数 n ∈ N，τn+1(p) ⇔ τn+1(q) 蕴含 τn(p) ⇔ τn(q)。

考虑 (BSP + PR)rec(A) 标准项模型背后的项推导系统。给定一个受保护的 (BSP + PR)rec(A)-项 t，证明在一次转换中只能从 t 到达有限个项。（提示：使用命题 5.5.26（HNF 属性）。）

## 5.6 描述栈

本节通过使用进程理论 BSP_rec(A) 对数据栈进行规范的示例，说明递归的使用。栈示例在本书多处用于说明某些概念。

考虑一个任意的有限数据元素集合 D = {d1, d2, ..., dn}，其中 n ∈ N 为某个自然数。使用递归，可以以简单的方式描述一个容量无限的数据栈。这样的栈由集合 D 中的数据元素序列组成。D 中的元素只能在序列的一端添加到栈中或从栈中移除。通常，栈的这一端称为栈顶。模拟栈的序列的第一个元素被视为栈顶。将元素 d 添加到栈的操作建模为原子动作 push(d)。从栈中移除元素 d 表示为 pop(d)。在栈进程的递归规范中，使用以下记法：

- 来自 D 的空元素序列表示为 ε。
- 来自 D 的所有有限元素序列的集合表示为 D*。
- 将数据元素和序列连接成新序列的操作通过紧邻表示。例如，对于来自 D 的元素 d 和 D* 中的序列 σ，d 和 σ 的连接表示为 dσ。
- 仅包含一个数据 d 的栈，正式表示为 dε，写作 d。

栈可以在 BSP_rec(A) 中描述，拥有一个无限的递归方程组。

```
Stack1 = S_e,
S_e = 1 + sum_{d in D} push(d).S_d, and, for all d in D, sigma in D*,
S_{d\sigma} = pop(d).S_{sigma} + sum_{e in D} push(e).S_{ed\sigma}.
```

请注意，如果栈为空，栈进程可以终止。如果在环境的上下文中考虑栈，这尤其有用且有意义。如果使用栈的环境在清空栈后终止，那么栈也可以随之终止。在第 7 章中开发的带有并行组成的理论中，这可以表述得更精确；参见练习 7.6.7。





在理论 BSP_rec(A) 中，无法用有限个递归方程来指定一个栈（参见练习 5.8.1）。在第 6 章中，介绍了一种允许对栈进行有限递归规范的理论。

请注意，上述递归规范并非完全受保护。不过，它是受保护的，因为它可推导地等于以下规范：

```
Stack1 = 1 + \sum_{d \in D} push(d).S_d,
S_e = 1 + \sum_{d \in D} \sum(d).S_d, \text{ and, for all } d \in D, \sigma \in D^*,
S_{d\sigma} = pop(d).S_\sigma + \sum_{e \in D} push(e).S_{ed\sigma}.
```

该规范是完全受保护的。请注意，此递归规范中每个右边都由一组项的和组成，其中每个项要么是空进程常量，要么是应用于递归变量的前缀算子。这种形式很方便，因为受保护性立即得出。这种特定形式的递归规范称为线性递归规范，在等式验证中经常出现。

图 5.6 显示了栈的部分转换系统，适用于 D = {0, 1} 的情况。为简化起见，push(d) 和 pop(d) 分别写作 \bar{d} 和 d。

![](img/619ff34883e27f18a1edbc94b2635249_164_0.png)

图 5.6. D = {0, 1} 的栈（部分）可视化。

## 练习

- 5.6.1. 计算本节描述的栈进程的 \pi_0(Stack1)、\pi_1(Stack1) 和 \pi_2(Stack1)。

- 5.6.2 给出一个描述容量为 C 的栈（即最多包含 C 个元素的栈）的递归规范。你可以假设 C 是一个给定常数。绘制容量为 C = 2 且数据元素来自 D = {0, 1} 的栈的转换系统。

- 5.6.3 考虑递归规范（C0 = 1 + plus.C1, Cn+1 = minus.Cn + plus.Cn+2 | n ∈ N），它指定了一个计数器（可以在计数为零时终止）。使用 RSP，证明在假设 plus ≡ push(0) 且 minus ≡ pop(0) 时，计数器（变量 C0）与 D = {0} 的栈（Stack1）相等。

- 5.6.4 证明前一题中的计数器与 D = {0} 的栈在假设 plus ≡ push(0) 且 minus ≡ pop(0) 时相等，但现在使用 AIP-。

## 5.7 表达性与可定义性

此时，有必要更详细地考虑进程理论的表达性。在第 4 章中，进程理论的表达性被引入为可以由该进程理论签名上的闭项描述的进程类。例如，已经证明将 1 常量添加到第 4.2 节的最小理论中会增加表达性，但一般来说添加投影算子不会增加表达性。

本章将递归扩展到上一章的基本进程理论中，其动机来自表达性的观点。然而，随着递归的加入，特别是考虑到递归变量的特殊作用，有必要仔细考虑表达性的概念。鉴于在 BSP_rec(A) 等进程理论中，递归变量仅仅是签名中的常量，人们可以考虑将此类理论的表达性定义为该理论任何模型中，由该进程理论签名上的任何闭项解释的所有进程的类。然而，示例 5.3.7（多解）表明，这个定义说不通，因为任何模型中的任何进程都可以是常量 μX.(X = X) 的解释。作为替代方案，可以考虑在具有特定解释的特定模型中，通过带递归的理论中的闭项可以指定的进程类。在这种情况下，标准项模型和第 3 章的操作框架特别值得关注。

第 3 章的转换系统框架和进程理论的标准项模型本质上将转换系统在双模相似下的等价类作为进程。因此，将所有转换系统等价类的宇宙作为研究进程理论表达性的语义上下文是很有趣的。鉴于进程理论项模型的标准解释，问题则是这些等价类中哪些具有一个转换系统，该转换系统对应于某个给定理论签名上的闭项作为代表。

只做一个假设，即给定一个转换系统，其状态集可以被确定，并且给定一个状态，其转换集和终止选项的存在可以被确定。这个假设并不总是成立。例如，考虑以下转换系统 p 的定义（使用不作为和空进程常量 0 和 1）：

```
p = \begin{cases} 0, & \text{if the decimal expansion of the number } \pi \text{ contains a sequence of nine consecutive 9s;} \\ 1, & \text{otherwise.} \end{cases}
```

p 的定义意味着它恰好有一个状态，但无法确定该状态是否有终止选项。（不可能定义一个算法，能够对任意数字序列得出确定的结论，即 \pi 的小数展开是否包含该序列；目前已知的 \pi 小数展开部分不包含九个连续的 9。）转换系统 p 是不可计算转换系统的一个示例。在其余部分中，只考虑可计算转换系统。可计算转换系统的正式定义被省略。有兴趣了解可计算性正式定义的读者，请参阅任何自动机理论教科书，例如 (Linz, 2001)。非正式地，可计算转换系统的定义是：转换系统的行为可以由算法确定。这对应于上述假设，即可以确定转换系统的状态集，并且对于每个状态，可以确定其转换集和终止选项的存在。请注意，可计算性的概念不仅限于转换系统，还扩展到其他概念，例如递归规范和进程，其中递归规范是可计算的当且仅当其方程集可以由算法确定，而进程是可计算的当且仅当它是可计算转换系统在双模相似下的等价类。

其余部分中使用的最后一个重要概念是可数集。一个集合是可数的当且仅当它与自然数的某个子集具有相同数量的元素，即它可以用自然数进行索引。此处给出的定义也将有限集视为可数集。可数集也被认为具有可数个元素。

### 定义 5.7.1（（可数的）可计算进程）

可计算进程是可计算转换系统在双模相似下的等价类。（可计算的）进程是可数的当且仅当它有一个可数转换系统作为代表（其中转换系统是可数的当且仅当它具有可数个状态和可数个转换）。

请注意，存在不可数的可计算进程，反之亦然。上述不可计算转换系统的示例导致一个不可计算的进程，但由于它只有一个状态且没有转换，因此它是可数的。还要注意，定义允许可数进程可能有一个具有不可数个状态或转换的代表。然而，任何这样的转换系统都与某个可数转换系统双模相似，这意味着相应的进程本质上具有可数个状态和转换。

### 定义 5.7.2（表达性）

可计算进程可以在进程理论 T 中指定，当且仅当它具有一个转换系统作为代表，该转换系统对应于由标准项模型定义的闭 T-项。

以下两个结果表明，在包含所有（可计算的）递归规范的上下文中，基本进程理论已经足以指定所有可数可计算进程。

### 定理 5.7.3（可数可计算转换系统）

设递归规范集包含所有可计算递归规范。转换系统 p 是项代数 P(BSP_rec(A)) 的元素，当且仅当 p 是可计算且可数的。

证明 首先，考虑从左到右的蕴含。P(BSP_rec(A)) 的一般元素 p 对应于任意闭 BSP_rec(A)-项。这样的项按定义是有限的，可能包含有限个递归常量。由于定义任何递归常量 \mu X.E 的方程的右边也是有限项，通过遵循表 5.2 的项推导系统的推导规则，p 所定义的转换系统的每个转换和每个状态都可以被确定和计数。因此，转换系统 p 是可计算且可数的。其次，考虑从右到左的蕴含。设 p 是一个可数可计算转换系统。由于 p 是可数的，它具有可数个状态和可数个转换。将 p 的状态枚举为 s_i，索引 i = 0, 1, .... 将每个状态 s_i 的转换枚举为索引 k，k = 0, 1, .... 假设离开状态 s_i 的转换 k 具有标签 a_{ik}，并且



它进入状态 \(s_{f(i,k)}\)。在变量 \(X_{ik}\) 上定义递归规范 \(E\) 如下，其中变量 \(X_{i0}\) 对应状态 \(s_i\)。对于每个变量 \(X_{ik}\)，\(E\) 包含方程

\(X_{ik} = a_{ik} \cdot X_{i(k,0)} + X_{i(k+1)}\).

若状态集合或某状态的迁移集合有限，则对所有剩余变量令 \(X_{ik} = 0\)。若状态 \(s_i\) 具有终止选项（由于 \(p\) 可计算，这可以被判定），则需在 \(X_{i0}\) 的方程中加入加数 1。

不难看出，表 5.2 的推演系统对递归规范 \(E\) 产生迁移系统 \(p\)，这意味着 \(p\) 是项代数 \(\mathbb{P}(\text{BSP}_{\text{rec}}(\text{A}))\) 的一个元素。

### 推论 5.7.4（BSP\(_{\text{rec}}\)(A) 的表达能力）

理论 BSP\(_{\text{rec}}\)(A) 以所有可计算递归规范作为递归规范集，能够精确地指定所有可数可计算进程，即项模型 \(\mathbb{P}(\text{BSP}_{\text{rec}}(\text{A})) \leftrightarrows\) 精确包含所有可数可计算进程。

请注意，此推论意味着，当递归规范集为所有可计算递归规范的集合时，代数 \(\mathbb{P}(\text{BSP}_{\text{rec}}(\text{A})) \leftrightarrows\) 可被视为所有可数可计算进程的代数。基于这一观察，在余下部分中，始终假设感兴趣的递归规范集为所有可计算递归规范的集合，或者（当明确说明时）其子集。

一个重要的观察是，定义 5.7.2 引入的表达能力概念是依赖模型的。它假设第 3 章的操作框架。此外，它假设项模型中进程项的标准解释。这意味着，所有递归变量均被解释为一个特定进程，这与将递归变量解释为受约束变量的观点并不完全一致。回顾在第 5.5 节中，保护性被引入作为一种与模型无关的方式，用以表征递归规范解的唯一性，这与将递归变量解释为受约束变量的观点一致。保护性递归规范应当定义一个进程。另请注意，在无递归的进程理论中，任何闭项都可以通过将该闭项作为仅含一个方程的递归规范中的方程右部，转化为在扩展了递归的理论中的等价（保护性）递归规范（例如，参见示例 5.2.2（递归规范）中的递归规范 \(E_1\)）。这些考量暗示了另一种表达能力概念，称为可定义性，它不依赖于任何特定模型，并与将递归变量解释为受约束变量的观点一致。后一种表达能力概念源自 ACP 风格的进程代数，而定义 5.7.2 中定义的表达能力概念则源自 CCS 风格的进程理论。

### 定义 5.7.5（可定义性）

设 T 为无递归的进程理论。理论 T 的某个模型中的进程（关于 T）可定义，当且仅当它是理论 T 签名上某个保护性递归规范（关于某个指定递归变量）的唯一解。一个进程有限可定义，当且仅当它是 T 签名上有限保护性递归规范的唯一解，即含有有限个方程的保护性递归规范。

在余下部分，为求简洁，作为某进程解的所考虑递归规范的递归变量有时会被省略不写。

引入有限可定义性是因为判断一个进程是否能通过有限保护性递归规范定义特别感兴趣。例如，在前一节中曾声称栈过程在 BSP(A) 上不是有限可定义的。下一节将更详细地回到有限可定义性的概念。

定义 5.7.5（可定义性）引发了这样一个问题：当回到可数可计算进程代数 P(BSP(A))/<-> 时，这些进程是否都可在 BSP(A) 上定义？结果并非如此。请注意，定理 5.7.3（可数可计算迁移系统）的证明使用了非保护性递归。可以证明，这种非保护性递归的使用是必不可少的。

回顾定义 3.1.16（有限分支迁移系统）。

### 定义 5.7.6（有限分支进程）

有限分支进程是在双模相似下，可计算迁移系统的等价类，且该等价类至少含有一个有限分支迁移系统作为代表元。

请注意，此定义允许无限分支迁移系统作为定义有限分支进程的等价类的元素。由于任何此类无限分支迁移系统都与某个有限分支迁移系统双模相似，因此对应的进程在每个状态下本质上只有有限个出迁移。另请注意，有限分支进程必然是可数的。这源于迁移系统被定义为迁移系统空间的可达子空间（参见定义 3.1.5）。由于每个状态只有有限个出迁移，只能到达可数个状态。

## 定理 5.7.7（在 BSP(A) 上可定义的进程）

一个可计算进程在 BSP(A) 上可定义，当且仅当它是有限分支的。

证明 首先，考虑从左到右的蕴含。假设进程 \(p\) 是 \(\text{BSP}(A)\) 签名上保护性递归规范 \(E\) 的唯一解。根据练习 5.5.9，\(E\) 中任何递归变量 \(X\) 对应的 \(\mu X.E\) 所对应的状态只有有限个出迁移。因此，任何 \(\mu X.E\) 对应的迁移系统是有限分支的，这意味着进程 \(p\) 是有限分支的。

其次，考虑从右到左的蕴含。若一个进程是有限分支的，则它有一个作为表示的有限分支迁移系统 \(s\)，该系统有可数个状态，每个状态有有限个出迁移。为迁移系统 \(s\) 定义相应的保护性递归规范是直接的。将 \(s\) 的状态枚举为 \(s_i\)，索引 \(i = 0, 1, \dots, n-1\)。将每个状态 \(s_i\) 的迁移枚举为索引 \(k, k = 0, 1, \dots, n_i - 1\)，其中 \(n_i\) 是状态 \(s_i\) 的出迁移数量。假设离开状态 \(s_i\) 的迁移 \(k\) 具有标签 \(\alpha_{ik}\)，且进入状态 \(s_{j(i,k)}\)。在变量 \(X_i\) 上定义线性递归规范 \(E\) 如下，其中变量 \(X_i\) 对应状态 \(s_i\)。对于每个变量 \(X_i\)，\(E\) 包含方程

\(X_i = \sum_{k=0}^{n_i-1} \alpha_{ik} . X_{j(i,k)}.\)

其中 \(\sum_{k=0}^{n_i-1}\) 记号是记号 5.5.19 的广义选择记号。若 \(s_i\) 具有终止选项，则向方程中加入加数 1。

不难看出，表 5.2 的推演系统对递归规范 \(E\) 产生迁移系统 \(s\)。由于 \(E\) 是保护性的且定义在理论 \(\text{BSP}(A)\) 的签名上，并且项模型 \(\mathsf{P}(\mathsf{BSP}(A))_{\leftrightarrows}\) 满足 \(\text{RSP}\)，因此由 \(s\) 表示的进程是 \(E\) 的唯一解，因而可在 \(\text{BSP}(A)\) 上定义。

最后请注意，在可数可计算进程代数 \(\mathbb{P}(\mathsf{BSP}_{\text{rec}}(A))_{\leftrightarrows}\) 的语境下，需留意“一个进程可以被表达”或“指定”与“一个进程可以被定义”之间的微妙差别。前者意味着存在一个闭 \(\mathsf{BSP}_{\text{rec}}(A)\)-项，其标准解释为该进程。后者意味着存在一个在 \(\mathsf{BSP}(A)\) 上的保护性递归规范，该进程为其唯一解，而此解当然是该递归规范的标准解释。





## 练习

### **5.7.1** 考虑以下递归规范。回顾记号 4.6.6 中的 $n$ 次动作前缀表示法。

- (a) $E = (X_n = X_{n+1} + a.Y \mid n \in \mathbb{N}) \cup (Y = 1)$;

- (b) $F = (X_n = X_{n+1} + a.Y \mid n \in \mathbb{N}) \cup (Y = a.Y)$.

这些递归规范在 BSP$_{rec}(A)$ 的标准项模型中指定了进程 $\mu X_0.E$ 和 $\mu X_0.F$（这意味着这两个进程都可以在理论 BSP$_{rec}(A)$ 中表达）。这些进程中哪些在理论 BSP($A$) 上也是有限可定义的？要么给出一个有限守护递归规范来证明进程是可定义的，要么给出一个*（非正式的）*论证来说明为什么不存在这样的规范。

## 5.8 正则进程

上一节介绍了有限可定义性的概念。如果且仅当一个进程是某个给定理论签名上有限守护递归规范的唯一解，则该进程在该理论上是有限可定义的。在第 3 章中，已经介绍了正则迁移系统的概念，参见定义 3.1.15，它精确地捕捉了所有有限迁移系统。根据定理 5.7.7（BSP($A$) 上可定义的进程），请注意正则迁移系统构成有限分支迁移系统的一个子集，且有限可定义性是可定义性的一种限制。这些观察表明，有必要更仔细地研究正则迁移系统与有限可定义性之间的关系。结果表明，正则迁移系统可以由所有守护递归规范精确地捕捉。

### 定义 5.8.1（正则进程）

正则进程是在双模相似下可计算迁移系统的等价类，该等价类至少包含一个正则迁移系统作为代表。

该定义允许非正则迁移系统作为正则进程的代表，这与早期可数进程和有限分支进程的定义一致。由于任何这样的非正则迁移系统都与某个正则迁移系统双模相似，因此相应的进程具有有限多个状态和迁移，这就是正则性的本质。

### 定理 5.8.2（正则进程）

一个可计算进程是正则的，当且仅当它在 BSP($A$) 上是有限可定义的。

证明 考虑从左到右的蕴含。一个正则进程有一个正则迁移系统 $s$ 作为代表。将 $s$ 的状态枚举为 $s_i$，索引 $i = 0, 1, ..., n - 1$，其中 $n$ 是 $s$ 的状态数。将每个状态 $s_i$ 的迁移枚举为索引 $k = 0, 1, ..., n_i - 1$，其中 $n_i$ 是状态 $s_i$ 的出边迁移数。假设离开状态 $s_i$ 的迁移 $k$ 具有标签 $a_{ik}$ 并且进入状态 $s_{j(i,k)}$。令递归规范 $E$ 在变量 $X_i$ 上，其中变量 $X_i$ 对应状态 $s_i$，对于每个变量 $X_i$ 包含方程

```
X_i = \sum_{k=0}^{n_i-1} a_{ik} X_{j(i,k)}.
```

如果 $s_i$ 有终止选项，则额外加上 1 项。表 5.2 的演绎系统为递归规范 $E$ 生成迁移系统 $s$。由于 $E$ 是守护的、有限的，并且在 BSP($A$) 的签名上定义，并且由于 $\mathbb{P}(\text{BSP}(A))/\leftrightarrow_\tau$ 满足 RSP，因此 $s$ 表示的进程是 $E$ 的唯一解，因此在 BSP($A$) 上是有限可定义的。

考虑从右到左的蕴含。假设进程 $p$ 是 BSP($A$) 签名上有限守护递归规范 $E$ 的唯一解。根据定理 5.7.7（BSP($A$) 上可定义的进程），$p$ 是有限分支的。表 5.2 的演绎系统表明，$E$ 定义的迁移系统的每个状态都是 $E$ 中方程右侧的一个子项。由于 $E$ 只有有限多个方程，因此只有有限多个这样的子项，因而迁移系统具有有限多个状态。因此，迁移系统是正则的，这意味着进程 $p$ 是正则的。

再次考虑第 5.6 节的栈进程。由于给定的递归规范是守护的，栈在 BSP($A$) 上是可定义的。然而，它不是有限可定义的，正如在第 5.6 节中已经声明并在练习 5.8.1 中所示的那样。这意味着栈不是一个正则进程。

鉴于正则进程的重要性，令进程理论 $\text{BSP}_{\text{gfrec}}(A)$、项代数 $\mathbb{P}(\text{BSP}_{\text{gfrec}}(A))$ 和进程代数 $\mathbb{P}(\text{BSP}_{\text{gfrec}}(A))/\leftrightarrow_\tau$ 成为通过将基本理论 BSP($A$) 扩展为仅针对守护有限递归规范添加常数而得到的理论、项代数和项模型。理论 $\text{BSP}_{\text{gfrec}}(A)$ 及其模型 $\mathbb{P}(\text{BSP}_{\text{gfrec}}(A))/\leftrightarrow_\tau$ 可以被视为正则进程的等式理论和代数。请注意，定理 5.8.2 的证明表明，正则进程代数 $\mathbb{P}(\text{BSP}_{\text{gfrec}}(A))/\leftrightarrow_\tau$ 中的所有进程实际上仅包含正则迁移系统作为代表，从而导出以下推论。

### 推论 5.8.3（正则迁移系统）

迁移系统 $p$ 是项代数 $\mathbb{P}(\text{BSP}_{\text{gfrec}}(A))$ 的元素，当且仅当 $p$ 是正则的。

此推论证实了示例 4.3.2（闭 MPT(A)-项的迁移系统）中的观察，即所有对应于闭 MPT(A)-项的迁移系统都是正则的，因为所有闭 MPT(A)-项都是闭 $\text{BSP}_{\text{gfrec}}(A)$-项。请注意，可数可计算进程代数 $\mathbb{P}(\text{BSP}_{\text{rec}}(A))/\leftrightarrow_\tau$ 显然包含所有正则进程，但在 $\mathbb{P}(\text{BSP}_{\text{rec}}(A))/\leftrightarrow_\tau$ 中，不同于 $\mathbb{P}(\text{BSP}_{\text{gfrec}}(A))/\leftrightarrow_\tau$，正则进程可能包含非正则迁移系统作为代表。

由于正则性与（有限）可定义性关系如此密切，因此有必要研究第 5.5 节的递归原则在正则进程代数 $\mathbb{P}(\text{BSP}_{\text{gfrec}}(A))/\leftrightarrow_\tau$ 中的有效性。由于原则 AIP 和 AIP$^-$ 仅在带有投影算子的上下文中才有意义，请考虑理论 (BSP + PR)$_{\text{gfrec}}(A)$，即带有投影和守护有限递归的基本进程理论，及其项模型 $\mathbb{P}((\text{BSP + PR})_{\text{gfrec}}(A))/\leftrightarrow_\tau$。定理 5.8.2（正则进程）的证明可推广到此设置，表明 $\mathbb{P}((\text{BSP + PR})_{\text{gfrec}}(A))/\leftrightarrow_\tau$ 与正则进程代数 $\mathbb{P}(\text{BSP}_{\text{gfrec}}(A))/\leftrightarrow_\tau$ 同构。显然，$\mathbb{P}((\text{BSP + PR})_{\text{gfrec}}(A))/\leftrightarrow_\tau$ 是 BSP($A$) 的一个模型。然而，它不满足 RDP 和 RDP$^-$，因为第 5.6 节中给出的栈的守护递归规范在 $\mathbb{P}((\text{BSP + PR})_{\text{gfrec}}(A))/\leftrightarrow_\tau$ 中没有解（参见练习 5.8.1）。事实上，正则进程代数不满足原则 RDP$^-$ 和 RDP 的观察，对应于正则进程分别构成可定义进程和可数可计算进程的严格子类的观察。正则进程代数确实满足 AIP、AIP$^-$ 和 RSP。由于 $\mathbb{P}((\text{BSP + PR})_{\text{gfrec}}(A))/\leftrightarrow_\tau$ 中的任何正则进程都可以通过（有限）守护递归规范来指定，因此定理 5.5.23（表明递归原则 AIP$^-$ 在项模型 $\mathbb{P}((\text{BSP + PR})_{\text{gfrec}}(A))/\leftrightarrow_\tau$ 中有效）表明，更一般的原则 AIP（针对所有 $(\text{BSP + PR})_{\text{gfrec}}(A)$-项制定）在代数 $\mathbb{P}((\text{BSP + PR})_{\text{gfrec}}(A))/\leftrightarrow_\tau$ 中有效。定理 5.5.29（递归原则之间的关系）然后表明代数 $\mathbb{P}((\text{BSP + PR})_{\text{gfrec}}(A))/\leftrightarrow_\tau$ 也满足 AIP$^-$ 和 RSP。

### 定理 5.8.4（正则进程与递归原则）

正则进程代数 $\mathbb{P}((\text{BSP + PR})_{\text{gfrec}}(A))/\leftrightarrow_\tau$ 不满足递归原则 RDP 和 RDP$^-$，但确实满足 AIP、AIP$^-$ 和 RSP。

对于熟悉自动机理论的读者（参见例如 (Linz, 2001)），本节的结果可以重新表述如下。有限非确定自动机



在双模拟等价下对应于右线性文法。这证实了谈论正则进程是有意义的。请注意，左线性文法在当前环境下无法表述。当这种概念可以被表述时（在第6章，第6.6节），结果表明它也可以用于指定非正则进程。另外，在第6.5节，可以表述正则表达式的概念。但结果表明，并非所有正则进程在双模拟等价下都等价于一个正则表达式。结论是，当语言等价被双模拟相似性取代时，自动机理论的一些结果在当前代数环境下仍然有效，但大多数结果则不然。

还可以考虑在语言等价下闭合BSPgrc(A)-项的等价类作为等式理论BSPgrc(A)的模型。如预期，这得出了带有语言等价的有限自动机的通常代数。在第6.5节，更详细地考虑了本节定义的正则进程与有限自动机之间的关系。

### 练习

- 5.8.1 证明第5.6节的栈进程在BSP(A)上不可有限定义，这表明栈进程不是正则的。

## 5.9 递归与 BSP*(A)

在本章引言中，已经指出前缀迭代只允许描述有限类的无界进程。为了解决这个表达性问题，引入了递归。在带有递归规范的环境中，前缀迭代算子是冗余的，因为过程理论BSP*(A)中的每个由闭合项描述的进程都可以轻松地通过过程理论BSPrec(A)中的递归来描述。这是通过将所有a^p.p的出现（其中a ∈ A为某个动作，p为闭合BSP*(A)-项）替换为带有递归方程X = a.X + p的递归变量X来实现的，从而得到一个递归规范。

### 示例 5.9.1（前缀迭代与递归）

闭合BSP*(A)-项 a.b*(c.0 + 1) 定义了与闭合BSPrec(A)-项 a.(X + 1) 相同的进程，其中X由递归规范 {X = b.X + c.0} 定义。闭合BSP*(A)-项 a*(b.1 + c*0) 可以由递归变量X表示，其中 X = a.X + b.1 + c*0。进而，c*0 可以由 Y 替换，其中 Y = c.Y + 0。结果，a*(b.1 + c*0) 定义了与 X 相同的进程，其中 {X = a.X + b.1 + Y, Y = c.Y}。

尽管过程理论BSP*(A)的表达性低于过程理论BSPrec(A)的表达性，但后者并非前者的（保守）扩展。其原因是BSP*(A)的签名并未包含在BSPrec(A)的签名中。有趣的是观察到，实际上BSP*(A)并不比前一节的正则进程理论BSPgfrec(A)更具表达性。使用表4.7中的公理PII，某个闭合BSP*(A)-项中每个a^p的出现首先可以重写为a.(a^p + p)，之后动作前缀出现可以像上面示例中概述的那样替换为递归变量。由于任何闭合BSP*(A)-项只能包含有限数量的前缀迭代算子，这种转换得到一个有限守护递归规范。因此，理论BSP*(A)只允许正则进程的规范，这证实了示例4.6.1（BSP*(A)-项的迁移系统）中的观察。实际上很容易看出BSP*(A)严格不如BSPgfrec(A)具有表达性；图5.1中的进程是正则的，但无法在BSP*(A)中描述。

出于任何原因，如果需要同时拥有前缀迭代和递归作为描述无界进程的手段，那么向过程理论BSP*(A)添加递归与过程理论BSP(A)的情况遵循相同思路，从而得到理论BSPrec*(A)。如果递归规范集足够丰富，能够指定无法通过前缀迭代描述的进程，那么项模型P(BSP*(A))/≡就不是理论BSPrec*(A)的模型。扩展项模型P(BSPrec*(A))/≡确实得出了BSPrec*(A)的模型。此外，理论BSPrec*(A)是理论BSP*(A)的保守基扩展。守护性概念不变：项a^X中递归变量X的出现不能被视为守护，因为X可能立即开始执行的可能性。在扩展项模型P(BSP*(A))/≡中，原则RSP、RDP和RDP⁻有效。如果还包含投影，则原则AIP⁻有效。

### 示例 5.9.2（前缀迭代与递归）

再次考虑闭合BSP*(A)-项 a.(b*(c.0) + 1) 和递归规范 E1 = {X = b.X + c.0}。可以证明：

```
(BSP* + E1 + RSP(A) + a.(b*(c.0) + 1) = a.(X + 1),
```

这证实了示例5.9.1中的主张，即等式中的两个项定义了相同的进程。要证明这个等式，只需证明 (BSP* + E1 + RSP(A) |- X = b*(c.0)。根据表4.7中的公理PII，BSP*(A) |- b*(c.0) = b.(b*(c.0) + c.0。这意味着 b*(c.0) 是 X 的一个解。假设RSP意味着（由）b*(c.0) 指定的进程是唯一解，从而表明 (BSP* + E1 + RSP(A) |- X = b*(c.0)。

现在考虑闭合BSP*(A)-项 \(a^*(b.1 + c^*0)\) 和递归规范 \(E_2 = \{X = a.X + b.1 + Y, Y = c.Y\}\)。不难证明 \((BSP^* + E_2 + RSP)(A) \vdash a^*(b.1 + c^*0) = X\)，这也证实了示例5.9.1中的第二个主张。

### 练习

- 5.9.1 证明 \(\mathsf{P}(\mathsf{BSP}^*_\mathrm{rec}(A))/\approx_\Sigma \vDash \mu X.(X = a.X) = a^*0\)。

- 5.9.2 证明 \((BSP^* + E_2 + RSP)(A) \vdash a^*(b.1 + c^*0) = X\)，其中 \(E_2\) 如示例5.9.2中所指定。

- 5.9.3 在项模型 \(\mathsf{P}(\mathsf{BSP}^*(A))/\approx_\Sigma\) 中找到递归方程 \(X = a^*X\) 的两个不同解。

- 5.9.4 考虑练习4.6.6中的正迭代算子。给出一个论证，说明项 \(a^\omega X\) 中的递归变量 \(X\) 可以被视为守护。证明递归方程 \(X = a^\omega X\) 在带有正迭代和递归的理论BSP(A)的项模型中有唯一解。

## 5.10 投影极限模型

等式推理的一个重要动机是它与模型无关。也就是说，等式理论中的任何推导都得出在该理论的任何模型中都有效的等式。出于类似原因，引入了递归原则。它们允许我们在递归上下文中对某些有意义的模型类进行推理，而不局限于特定模型。

迄今为止，项模型一直是被考虑的最重要的模型，但初始代数（参见定义2.3.19）也已被提及。将过程理论(BSP + PR)(A)视为基本理论，一个有趣的观察是，项模型 \(\mathsf{P}(\mathsf{BSP} + \mathsf{PR})(A)/\approx\)、\(\mathsf{P}(\mathsf{BSP} + \mathsf{PR})_{gfrec}(A))/\approx_\Sigma\) 和 \(\mathsf{P}((\mathsf{BSP} + \mathsf{PR})_\mathrm{rec}(A))/\approx_\Sigma\) 中没有一个，以及初始代数 \(\mathsf{I}((\mathsf{BSP} + \mathsf{PR})(A))\)、\(\mathsf{I}((\mathsf{BSP} + \mathsf{PR})_{gfrec}(A))\) 和 \(\mathsf{I}((\mathsf{BSP} + \mathsf{PR})_\mathrm{rec}(A))\) 中没有一个同时验证RDP和 AIP，即两个最强的递归原则（参见定理5.5.29）。

表5.3概述了各种模型中递归原则的有效性。三个项模型的结果已在第5.5节和第5.8节中证明。请注意，理论中包含投影算子不会影响对原则RDP和 RDP⁻ 得出的结果。初始代数 \(\mathsf{I}((\mathsf{BSP} + \mathsf{PR})(A))\) 和 \(\mathsf{I}((\mathsf{BSP} + \mathsf{PR})_{gfrec}(A))\) 不满足 RDP⁻ 和 RDP 的事实源自用于证明这些原则在相应项模型中无效的相同示例。\(\mathsf{I}((\mathsf{BSP} + \mathsf{PR})_\mathrm{rec}(A))\) 满足 RDP 和 RDP⁻ 的事实源自简单的观察，即 (BSP + PR)rec(A) 为每个递归规范中的每个递归变量包含一个常数。初始代数 \(\mathsf{I}((\mathsf{BSP} + \mathsf{PR})(A))\) 满足 AIP（因此也满足 AIP⁻ 和 RSP），因为该模型仅包含有限深度的进程，而 \(\mathsf{I}((\mathsf{BSP} + \mathsf{PR})_{gfrec}(A))\) 和 \(\mathsf{I}((\mathsf{BSP} + \mathsf{PR})_\mathrm{rec}(A))\) 不满足 RSP、AIP⁻ 或 AIP，仅仅是因为没有递归原则，等式理论 (BSP + PR)gfrec(A) 和 (BSP + PR)rec(A) 没有任何普遍适用的手段来推导由不同递归规范指定的递归变量之间的等式。如第132页已解释，这意味着构建具有多个解的守护递归规范很容易。请注意，AIP 和 AIP⁻ 在模型 \(\mathsf{I}((\mathsf{BSP} + \mathsf{PR})(A))\) 和 \(\mathsf{P}((\mathsf{BSP} + \mathsf{PR})(A))/\approx_\mathrm{fs}\) 中对任意 (BSP + PR)(A)-项有效，即基本理论（不含递归）的项。表5.3中针对 (BSP + PR)gfrec(A) 和 (BSP + PR)rec(A) 的项模型和初始代数的结果，分别指针对任意闭合 (BSP + PR)gfrec(A)-项和 (BSP + PR)rec(A)-项（即包含递归变量的项）制定的 AIP 和 AIP⁻。一个有趣的观察是，初始代数 \(\mathsf{I}((\mathsf{BSP} + \mathsf{PR})_{gfrec}(A))\) 不满足五个递归原则中的任何一个。

| | RDP⁻ | RDP | RSP | AIP⁻ | AIP |
|---|---|---|---|---|---|
| I((BSP + PR)(A)) | 否 | 否 | 是 | 是 | 是 |
| P((BSP + PR)(A))/≈fs | 否 | 否 | 是 | 是 | 是 |
| I((BSP + PR)gfrec(A)) | 否 | 否 | 否 | 否 | 否 |
| P((BSP + PR)gfrec(A))/≈fs | 否 | 否 | 是 | 是 | 是 |
| I((BSP + PR)rec(A)) | 是 | 是 | 否 | 否 | 否 |
| P((BSP + PR)rec(A))/≈fs | 是 | 是 | 是 | 是 | 否 |
| I(((BSP + PR)rec + AIP)(A)) | 是 | 是 | 是 | 是 | 是 |
| I∞((BSP + PR)(A)) | 是 | 是 | 是 | 是 | 是 |

表5.3. (BSP + PR)(A)模型中递归原则的有效性。

那么，是否可以创建一个满足第5.5节中引入的所有五个递归原则的模型？实际上，这样做相对简单。该



初始代数 $\mathbb{I}((\text{BSP} + \text{PR})_{\text{rec}} + \text{AIP})(A)$ 按定义满足 RDP 和 AIP，因此根据定理 5.5.29（递归原则之间的关系）也满足其他原则。然而，这个模型可能是一个单点模型，它只包含一个进程，并且其中一切都相等。如前所述，这些模型并不十分有趣。

本节介绍另一个满足所有五个递归原则的模型，即所谓的投影极限模型 $\mathbb{I}^\infty((\text{BSP} + \text{PR})(A))$。这个模型并非平凡，因为它包含许多进程，并为进程规范提供了有意义且直观的解释。由于在初始代数 $\mathbb{I}((\text{BSP} + \text{PR})_{\text{rec}} + \text{AIP})(A)$ 中，有效的等式恰好是那些可推导相等的等式，因此在这个初始代数中有效的任何等式，在任何满足 AIP 的其他 $(\text{BSP} + \text{PR})_{\text{rec}}(A)$ 模型中也必须有效。特别是，如果 $\mathbb{I}((\text{BSP} + \text{PR})_{\text{rec}} + \text{AIP})(A)$ 是一个单点模型，那么任何满足 AIP 的其他 $(\text{BSP} + \text{PR})_{\text{rec}}(A)$ 模型都必须是一个单点模型。因此，投影极限模型的存在也意味着初始代数 $\mathbb{I}((\text{BSP} + \text{PR})_{\text{rec}} + \text{AIP})(A)$ 不是一个平凡模型。请注意，对于 $\mathbb{I}((\text{BSP} + \text{PR})_{\text{rec}} + \text{AIP})(A)$ 和 $\mathbb{I}^\infty(\text{BSP} + \text{PR})(A)$ 而言，AIP 和 AIP$^-$ 对任意 $(\text{BSP} + \text{PR})_{\text{rec}}(A)$-项都有效，即，对于包含任意递归规范的递归变量的项。

除了投影极限模型从递归角度来看很有趣之外，它也是迄今所见的术语模型和初始代数以完全不同方式构建的进程理论模型的一个示例。投影极限模型背后的基本思想是，行为是随时间演变的东西。由于迄今所考虑的进程理论和代数中没有显式的时间概念，因此使用已执行动作计数的抽象概念来表示演变。为此，投影算子非常有用。在投影极限模型中，一个进程是有限投影的无限序列。当且仅当两个进程的投影序列相同时，才认为它们相等。

### 定义 5.10.1（投影极限模型）

回顾定义 2.3.19（初始代数）。考虑进程理论 $(\text{BSP} + \text{PR})(A)$ 的初始代数 $\mathbb{I}((\text{BSP} + \text{PR})(A))$。令 I 表示在可推导性下闭 $(\text{BSP} + \text{PR})(A)$-项的等价类的宇宙，并令 $+_r, (\tau_{nt})_{n \in \mathbf{N}}, (a.+)_{a \in A}, 0_r,$ 和 $1_r$ 表示代数的算符和常数。I 元素的无限序列 $(p_0, p_1, p_2, \dots)$ 称为 *投影序列*，当且仅当它满足以下条件：对于所有自然数 $n \in \mathbf{N}$，$\tau_{nt}(p_{n+1}) = p_n$。定义 $\mathbb{I}^\infty(\text{BSP} + \text{PR})(A)$ 为以其宇宙 $\mathbb{I}^\infty$ 为 I 元素投影序列集合的代数。按定义，$(p_0, p_1, p_2, \dots) =_{\mathbb{I}^\infty} (q_0, q_1, q_2, \dots)$ 当且仅当对于所有 $n \in \mathbf{N}$，$p_n =_{\mathbf{I}} q_n$。

算符 $+^\infty, \pi_n^\infty$（对于每个 \(n \in \mathbf{N}\)）和 \(a._\infty^\infty$（对于每个 \(a \in A$）定义如下：

$(p_0, p_1, \dots) +^\infty (q_0, q_1, \dots) = (p_0 + q_0, p_1 + q_1, \dots),$
\(\pi_n^\infty(p_0, p_1, \dots) = (\pi_{n+1}(p_0), \pi_{n+1}(p_1), \dots), \text{ and}\)
\(a._\infty^\infty(p_0, p_1, \dots) = (0_a, a + p_0, a + p_1, \dots).\)

证明这些定义方程是合理的，即右边是投影序列，留作练习 5.10.1。

最后，常数 \(0^\infty$ 和 \(1^\infty$ 分别定义为投影序列 \((0_-, 0_-, 0_-, \dots)$ 和 \((1_-, 1_-, 1_-, \dots)$。

代数 $\mathbb{I}^\infty(\text{BSP+PR}(A)) = (\mathbb{I}^\infty, +^\infty, (\pi_n^\infty)_{n \in \mathbf{N}}, (a._\infty^\infty)_{a \in A}, 0^\infty, 1^\infty)$ 称为理论 $(\text{BSP + PR})(A)$ 的 *投影极限模型*。

上述定义为基本理论 $(\text{BSP + PR})(A)$ 定义了投影极限模型，但也可以以类似的方式为任何其他带有投影算子的理论定义。事实证明，$(\text{BSP + PR})(A)$ 的投影极限模型实际上是满足所有五个递归原则的 $(\text{BSP + PR})_{\text{rec}}(A)$ 的一个模型。

作为第一步，证明 $\mathbb{I}^\infty((\text{BSP + PR})(A))$ 是 $(\text{BSP + PR})(A)$ 的一个模型。使用了将 $(\text{BSP + PR})(A)$ 的签名解释为代数 $\mathbb{I}^\infty((\text{BSP + PR})(A))$ 的函数和常数的预期解释，即将 $(\text{BSP + PR})(A)$ 签名中的每个算符或常数符号 $f$ 映射到 $\mathbb{I}^\infty((\text{BSP + PR})(A))$ 的函数或常数 $f^\infty$ 的解释。令 $\iota$ 表示此解释。

以下命题表明，闭 $(\text{BSP + PR})(A)$-项的投影序列可以通过推导其所有投影来计算。每个这样的投影都是投影序列中一个等价类的代表。

### 命题 5.10.2（投影序列）

令 \(p\) 为闭 $(\text{BSP+PR})(A)$-项。投影序列 $\iota(p)$ 等于 $([\pi_0(p)]_-, [\pi_1(p)]_-, [\pi_2(p)]_-, \dots)$。

证明 证明通过对闭 $(\text{BSP + PR})(A)$-项 \(p\) 的结构进行归纳是直接的。

- \(p \equiv 1$。根据表 4.5 中的公理 PR1，对于所有 $n \in \mathbf{N}$，都有 $(\text{BSP + PR})(A) \vdash \pi_n(1) = 1$。因此，可以直接得出所需结果：$\iota(1) = 1^\infty = (1_-, 1_-, 1_-, \dots) \equiv_{\mathbb{I}^\infty}([\pi_0(1)]_-, [\pi_1(1)]_-, [\pi_2(1)]_-, \dots)$。

- \(p \equiv 0$。根据公理 PR2，对于所有 $n \in \mathbf{N}$，都有 $(\text{BSP + PR})(A) \vdash \pi_n(0) = 0$，因此在这种情况下证明也是直接的。

- \(p \equiv a.q$，其中 $a \in A$ 和闭 (BSP + PR)(A)-项 $q$。可得 (BSP + PR)(A) \(\vdash \pi_0(p) = 0\) 且对于所有 \(n \in \mathbf{N}$，\(\pi_{n+1}(p) = a.\pi_n(q)$。还可得 \(\iota(p) = a^{\infty}(\iota(q))$。由归纳假设，\(\iota(q) = ([\pi_0(q)]_-, [\pi_1(q)]_-, [\pi_2(q)]_-, \dots)$。因此，\(a^{\infty}(\iota(q)) = \iota([0\dots], [a.\pi_0(q)]_-, [a.\pi_1(q)]_-, \dots)$，这证明了该情况。

- \(p \equiv q + r$，其中 \(q\) 和 \(r$ 为闭 (BSP + PR)(A)-项。对于所有 \(n \in \mathbf{N}$，(BSP + PR)(A) \(\vdash \pi_n(p) = \pi_n(q) + \pi_n(r)$。由归纳假设，\(\iota(q) = ([\pi_0(q)]_-, [\pi_1(q)]_-, \dots)$ 和 \(\iota(r) = ([\pi_0(r)]_-, [\pi_1(r)]_-, \dots)$。可得 \(\iota(p) = \iota(q) +^\infty \iota(r) = ([\pi_0(q)]_- + [\pi_0(r)]_-, [\pi_1(q)]_- + [\pi_1(r)]_-, [\pi_2(q)]_- + [\pi_2(r)]_-, \dots) = \iota([\pi_0(q + r)]_-, [\pi_1(q + r)]_-, \dots)$，这也完成了最后一种情况。

- \(p \equiv \pi_n(q)$，其中 \(n \in \mathbf{N}$ 为自然数，\(q$ 为闭 (BSP + PR)(A)-项。根据练习 4.5.6，对于所有自然数 \(k < n$，(BSP + PR)(A) \(\vdash \pi_k(p) = \pi_k(q)$，且对于所有自然数 \(l \geq n$，(BSP + PR)(A) \(\vdash \pi_l(p) = \pi_n(q)$。由归纳假设，\(\iota(q) = ([\pi_0(q)]_-, [\pi_1(q)]_-, \dots)$。因此，再次使用练习 4.5.6 的结果，可得 \(\iota(p) = ([\pi_0(q)]_-, [\pi_1(q)]_-, \dots, [\pi_{n-1}(q)]_-, [\pi_n(q)]_-, [\pi_n(q)]_-, \dots)$，这也完成了最后一种情况。

### 示例 5.10.3（投影序列）

与 (BSP + PR)(A)-项 \(p \equiv a.(b.0 + c.a.1)$ 关联的投影序列可以通过两种方式获得，即直接通过投影极限模型的定义及其伴随解释 \(\iota$，或通过命题 5.10.2。

- (i) 算符和常数的解释：

```
\(\iota(a.(b.0 + c.a.1))\)
\(= a^{\infty}.(b^{\infty} \triangleleft 0^{\infty} + c^{\infty}.a^{\infty} \triangleleft \infty)\)
\(\equiv_P a^{\infty}.(b^{\infty} \triangleleft 0\dots, \_\dots, \_\dots, \dots)^{\triangleleft \infty}\)
\(\equiv_P a^{\infty}.(b^{\infty} \triangleleft 0\dots, b\dots, b\dots, \dots)^{\triangleleft \infty}\)
\(\equiv_P a^{\infty}.(0\dots, 0\dots, 0\dots, c\dots, \_\dots, \_\dots, \dots)^{\triangleleft \infty}\)
\(\equiv_P a^{\infty}.(0\dots, b\dots, 0\dots, c\dots, \_\dots, \_\dots, \dots)^{\triangleleft \infty}\)
\(\equiv_P a^{\infty}.(0\dots, b\dots, 0\dots, c\dots, \_\dots, \_\dots, \dots)^{\triangleleft \infty}\)
\(\equiv_P a^{\infty}.(0\dots, b\dots, 0\dots, c\dots, \_\dots, \_\dots, \dots)^{\triangleleft \infty}\)
\(\equiv_P a^{\infty}.(0\dots, [b.0 + c.a.1]|\dots, \dots)^{\triangleleft \infty}\)
\(\equiv_P ([0\dots], [b.0 + c.a.1]|\dots, \dots)^{\triangleleft \infty}\)
\(\equiv_P ([0\dots], [a.(b.0 + c.a.1)]|\dots, \dots)^{\triangleleft \infty}\)
\(\equiv_P ([0\dots], [a.(b.0 + c.a.1)]|\dots, \dots)^{\triangleleft \infty}\)
```





(ii) 通过投影：不难看出

(BSP + PR)(A) \vdash \pi_0(p) = 0,
\pi_1(p) = a.0,
\pi_2(p) = a.\pi_1(b.0 + c.a.1) = a.(\pi_1(b.0) + \pi_1(c.a.1)) = a.(b.0 + c.0),
\pi_n(p) = a.(b.0 + c.a.1) = p \quad (\text{for } n \ge 3).

因此，投影序列 t(p) 等于

([0|..], [a.0|..], [a.(b.0 + c.0)|..], [a.(b.0 + c.a.1)|..], [a.(b.0 + c.a.1)|..], ...),

这与前一种情况推导出的结果相同。

该示例表明，对应于有界深度闭项（即，任何闭 (BSP + PR)(A)-项，参见定理 4.5.4（有界深度））的投影序列在某种意义上“收敛”，即序列中某一点之后的投影不再发生变化。

## 定理 5.10.4 ((BSP + PR)(A) 对 I^{\infty}((BSP + PR)(A)) 的可靠性)

理论 (BSP + PR)(A) 是投影极限模型 I^{\infty}((BSP + PR)(A)) 的可靠公理化，即，I^{\infty}((BSP + PR)(A)) \models (BSP + PR)(A)。

### 证明

必须证明 I^{\infty}((BSP + PR)(A)) 验证 (BSP + PR)(A) 的所有公理。

考虑公理 A1，x + y = y + x。设对于所有 n \in \mathbf{N}，p_n、q_n 为闭 (BSP + PR)(A)-项，使得 s_1 = ([p_0|..], [p_1|..], [p_2|..], ...) 和 s_2 = ([q_0|..], [q_1|..], [q_2|..], ...) 为投影序列。需要证明 s_1 +^{\infty} s_2 = s_2 +^{\infty} s_1。根据投影序列和初始代数的定义，可得

s_1 + s_2
= ([p_0|..], [p_1|..], [p_2|..], ...) +^{\infty} ([q_0|..], [q_1|..], [q_2|..], ...)
\equiv^{\text{cp}} ([p_0|..] + [q_0|..], [p_1|..] + [q_1|..], [p_2|..] + [q_2|..], ...)
=^{\text{rp}} ([p_0 + q_0|..], [p_1 + q_1|..], [p_2 + q_2|..], ...).

同样，s_2 +^{\infty} s_1 \equiv^{\text{rp}} ([q_0 + p_0|..], [q_1 + p_1|..], [q_2 + p_2|..], ...)。显然，对于任何闭 (BSP + PR)(A)-项 p 和 q，(BSP + PR)(A) \vdash p + q = q + p。这意味着对于所有 n \in \mathbf{N}，(BSP + PR)(A) \vdash p_n + q_n = q_n + p_n，因此 [p_n + q_n|..] = [q_n + p_n|..]。故 s_1 +^{\infty} s_2 \equiv^{\text{rp}} s_2 +^{\infty} s_1，完成了公理 A1 的证明。

其他公理留作练习。

下一步是证明 (BSP + PR)(A) 的投影极限模型满足递归原则 RDP。为此，需要证明该模型中每个递归规范都有解。命题 5.5.27（受保护递归规范的投影）表明，受保护递归规范的递归变量的投影对应于闭 (BSP + PR)(A) 项。因此，此类规范的递归变量可以解释为这些投影的投影序列。

## 示例 5.10.5（递归常量的解释）

考虑由受保护递归规范 E = {X = a.X} 定义的递归常量 X。则，(BSP + PR + E)(A) \vdash \pi_0(X) = 0, \pi_1(X) = a.0, \pi_2(X) = a.\pi_1(X) = a.(a.0)。一般来说，(BSP + PR + E)(A) \vdash \pi_n(X) = a^n0，其中 a^n 是符号 4.6.6 中的 n-重动作前缀。

设 s = ([0|..], [a.0|..], [a.a.0|..], ..., [a^n.0|..], ..., [a^{n+1}.0|..], ...) 为与 X 关联的投影序列。要证明 s 确实是 X 的解，需要证明 s = \pi^{\infty} = s^{\infty}。这直接来自 a^{\infty} 的定义，参见定义 5.10.1（投影极限模型）。

未受保护递归规范解的构造更为复杂。详细内容超出了本书的范围。有兴趣的读者请参阅 (Bergstra & Klop, 1982)。给定任意递归规范的解后，可得出以下定理。

## 定理 5.10.6 (RDP 的有效性)

假设理论 (BSP + PR)(A) 作为基本过程理论，递归原则 RDP 在 I^{\infty}((BSP + PR)(A)) 中有效，即，I^{\infty}((BSP + PR)(A)) \models RDP。

### 证明

参见 (Bergstra & Klop, 1982)，其中该结果针对略有不同的理论进行了证明。

定理 5.5.4 (BSP_{\text{inf}}(A) 和 RDP) 推广到过程理论 (BSP + PR)_{\text{rec}}(A)，直接得出以下推论。

## 推论 5.10.7 ((BSP + PR)(A) 对 I^{\infty}((BSP + PR)(A)) 的可靠性)

理论 (BSP + PR)_{\text{rec}}(A) 是投影极限模型 I^{\infty}((BSP + PR)(A)) 的可靠公理化，即，I^{\infty}((BSP + PR)(A)) \models (BSP + PR)_{\text{rec}}(A)。

最后一步是证明 AIP 的有效性。

## 定理 5.10.8 (AIP 的有效性)

递归原则 AIP（如定义 5.5.17 为所有 (BSP + PR)_{\text{rec}}(A)-项所表述）在 (BSP + PR)(A) 的投影极限模型中有效，即，I^{\infty}((BSP + PR)(A)) \models AIP。

### 证明

设 s_1 和 s_2 为投影序列，使得对于所有 n \in \mathbf{N}，\pi_n^{\infty}(s_1) =_P \pi_n^{\infty}(s_2)。需要证明 s_1 =_P s_2。

设对于所有 n \in \mathbf{N}，p_n、q_n 为闭 (BSP + PR)(A)-项的等价类，使得 s_1 = (p_0, p_1, p_2, \dots) 和 s_2 = (q_0, q_1, q_2, \dots)。根据 \pi_n^{\infty} 算子的定义，\pi_n^{\infty}(s_1) = \pi_n^{\infty}((p_0, p_1, p_2, \dots)) 且 \pi_n^{\infty}(s_2) = \pi_n^{\infty}((q_0, q_1, q_2, \dots))。根据投影序列的定义，\pi_{n+1}(p_{n+1}) \equiv p_n 且 \pi_{n+1}(q_{n+1}) \equiv q_n。假设 \pi_n^{\infty}(s_1) = \pi_n^{\infty}(s_2) 意味着对于所有 n \in \mathbf{N}，p_n \equiv \pi_{n+1}(p_{n+1}) \equiv \pi_{n+1}(q_{n+1}) \equiv q_n，即 p_n \equiv q_n，这表示 s_1 =^{\text{pr}} s_2。

由于 (BSP + PR)(A) 满足 HNF 性质（命题 5.5.26），定理 5.5.29（递归原则之间的关系）得出以下推论。

## 推论 5.10.9 (递归原则与投影极限模型)

投影极限模型 \mathbb{I}^{\infty}((\text{BSP} + \text{PR})(A)) 满足递归原则 RDP、RDP^-、AIP、AIP^- 和 RSP。

在本节结束时，再次考虑投影极限模型的本质很有趣。本书中关于进程的许多事实（例如第 5.8 节中正则进程的概念）都是用迁移系统来表述的，因此不直接适用于其他模型，例如这里考虑的投影极限模型。然而，任何模型都可以转换为迁移系统空间。以下定义说明了针对投影极限模型的这种转换。迁移系统空间可以转换为理论 (BSP + PR)(A) 的一个模型，该模型与投影极限模型同构，因此满足所有五个递归原则。但请注意，投影极限模型中的恒等性在该迁移系统空间上诱导的等价概念不是双模相似，而仅仅是恒等性，因为投影序列与迁移系统之间存在一一对应关系。

## 定义 5.10.10 (投影极限模型的迁移系统空间)

投影极限模型 \mathbb{I}^{\infty}((\text{BSP} + \text{PR})(A)) 及其投影序列集合 \mathbf{I}^{\infty} 诱导迁移系统空间 (\mathbf{I}^{\infty}, A, \to, \downarrow)，对于任意投影序列 s, t \in \mathbf{I}^{\infty}，s \to t 当且仅当 s = \text{pr} \cdot a^{\infty} +^{\infty} s，且 s \downarrow 当且仅当 s = \text{pr} \cdot 1^{\infty} +^{\infty} s。

该定义可用于在投影极限模型的上下文中定义正则进程的概念。回顾定义 3.1.15（正则迁移系统）和 5.8.1（正则进程）。第一个定义在当前环境下仍然有效。第二个定义在标准操作框架的上下文中，以双模等价为基础，将正则进程定义为在双模相似下包含至少一个正则迁移系统作为代表的迁移系统等价类。将此定义调整为以恒等性为等价关系的当前上下文，得出正则投影序列的以下直接定义。

## 定义 5.10.11 (正则投影序列)

投影序列是正则的，当且仅当其对应的迁移系统是正则的。

练习 5.10.6 探讨了给出投影序列正则性直接定义的可能性，而不使用转换到迁移系统空间。

## 练习

- 5.10.1 证明，对于来自投影极限模型 I^{\infty}((BSP + PR)(A)) 的任意投影序列 s，序列 a.^{\infty}s（对于任何 a \in A）和 \pi_n^{\infty}(s)（对于任何自然数 n \in \mathbf{N}）仍然是投影序列。此外，证明对于任意两个投影序列 s_1 和 s_2，序列 s_1 +^{\infty} s_2 是一个投影序列。

- 5.10.2 完成定理 5.10.4（可靠性）的证明。

- 5.10.3 考虑递归规范 \{X_n = a^0 + X_{n+1} \mid n \in \mathbf{N}\}，该规范用于定理 5.5.20（AIP 的（无）效性）的证明中。证明在投影极限模型 I^{\infty}((BSP + PR)(A)) 中变量 X_0 的解是进程 ([0]_{\infty}, [a.0]_{\infty}, [a.a.0]_{\infty}, ...)。

- 5.10.4 对于某些 n \in \mathbf{N}，代数 I^{\infty}((BSP + PR)(A)) 的定义域为 I_n = \{\pi_n(-p) \mid p \in I}，其中 I 是初始代数 I((BSP + PR)(A)) 的定义域，算子 +_n、(a._n)_{a \in A} 定义为 p +_n q = p + q 和 a._n p = \pi_{n-1}(a.-p)，常数 0_n = 0 和 1_n = 1。
  - (a) 证明 I^{\infty}((BSP + PR)(A)) \cong BSP(A)。
  - (b) 在 I_n 上定义投影算子，以代数 I^{\infty}((BSP + PR)(A)) 为结果，使得 I^{\infty}((BSP + PR)(A)) \cong (BSP + PR)(A)。
  - (c) 在 I^{\infty}((BSP + PR)(A)) 中，哪个进程是 X = a.X 的解？
  - (d) 证明递归原则 AIP、RDP^- 和 RSP 在 I^{\infty}((BSP + PR)(A)) 中有效。
  - (e) 在什么意义上，I^{\infty}((BSP + PR)(A)) 是所有 n \in \mathbf{N} 的代数 I^{\infty}((BSP + PR)(A)) 的极限？

- 5.10.5 所谓的极限规则是指：所有方程（包含变量），当从某个给定过程理论中用闭项替换变量后可推导时，都可从该理论中推导。




一般而言的理论。以正式方式制定此极限规则，并证明，通过使用 AIP 和命题 5.5.26（HNF 属性），该规则对理论 ((BSP + PR)rec + AIP)(A) 成立。（注意，这意味着理论 ((BSP + PR)rec + AIP)(A) 是 \(\omega\)-完备的，如第 2.3 节所定义；观察到本节引入的投影极限模型是该理论的一个模型，但由于 AIP 的假设，标准项模型不是。）

5.10.6 定义 5.10.11（正规投影序列）展示了如何通过转换到迁移系统空间来定义投影序列的正规性。直接用投影序列来定义正规性，并论证你的定义与定义 5.10.11 中定义的正规性概念相同。（提示：每个状态的出边数，即分支度，会稳定。）

### 5.11 参考文献说明

递归是每个并发理论的基本要素。在 CCS (Milner, 1980)、CSP (Hoare, 1985)、ACP (Baeten & Weijland, 1990)、拓扑进程理论 (De Bakker & Zucker, 1982a) 以及其他地方都有代数处理。本处理大部分借鉴自 (Bergstra & Klop, 1984b)。

记号 \(\mu X.E\) 受最小不动点记号以及 CCS 和 CSP 中使用的类似记号的启发。CCS 记号 \(\mu X.t\)，其中 \(t\) 是（可能）包含递归变量 \(X\) 的项，在当前记号中推广为 \(\mu X.(X = t)\)。记号 \(\mu X.E\) 对应于 ACP 风格进程代数中的记号 \((X | E)\)，该记号源自 (Bergstra & Klop, 1988)。

有关进程代数中递归的更深入探讨见 (Kranakis, 1987; Usenko, 2002)。表 5.2 中的推导规则来自 (Van Glabbeek, 1987)，并基于 (Milner, 1980)。第 5.4 节的结果基于 (Van Glabbeek, 1987; Baeten & Verhoef, 1995)。关于第 5.8 节，参见 (Bergstra & Klop, 1984b) 和 (Mauw & Mulder, 1994)。递归变量的双重角色（既作为常量又作为受约束变量）也在 (Baeten & Bravetti, 2006) 中讨论；另见 (Baeten & Bravetti, 2005)。

守护性概念见 (Milner, 1980; Milne, 1982)，但源自更早的思想。在当前设置中，守护性归结为拥有右线性文法，例如见 (Linz, 2001)。

原则 RSP 制定于 (Bergstra & Klop, 1986c)。原则 RDP、RDP\(^-\)、AIP 和 AIP\(^-\)，以及定理 5.5.23 的证明，来自 (Baeten et al., 1987b)。AIP\(^-\) 的一种稍不严格的形式，使用有界非确定性概念，可见 (Van Glabbeek, 1987)，命题 5.5.26（HNF 属性）来自 (Baeten & Van Glabbeek, 1987)。投影定理来自 (Baeten et al., 1987a)。关于投影极限模型的材料，参见 (Bergstra & Klop, 1982; De Bakker & Zucker, 1982a)。关于极限规则，参见 (Baeten & Bergstra, 1988)。

# 顺序进程

## 6.1 顺序组成

在第 4 章讨论的进程理论 BSP(A) 中，组合两个进程的唯一方式是通过替代组成。为了规范更复杂的系统，额外的组合机制很有用。本章讨论了添加顺序组成算子的扩展。给定两个进程项 x 和 y，项 x · y 表示 x 和 y 的顺序组成。该操作的直觉是，当进程 x 成功终止时，进程 y 开始。如果进程 x 以死锁结束，则顺序组成 x · y 也死锁。因此，有意义地引入顺序组成算子的前提是能够区分成功和不成功的终止。如第 4 章已解释，在理论 MPT(A) 中这是不可能的，因为所有进程都以死锁结束。因此，与之前一样，以第 4 章的理论 BSP(A) 作为起点。该理论通过顺序组成进行扩展，以获得顺序进程理论 TSP(A)。结果表明，空进程是顺序组成的单位元：x · 1 = 1 · x = x。

## 6.2 进程理论 TSP

本节介绍进程理论 TSP，即顺序进程理论。该理论与之前一样，以动作集 A 作为其参数。进程理论 TSP(A) 的签名是进程理论 BSP(A) 的签名，并扩展了顺序组成算子。

为了获得 TSP(A) 的公理，将表 6.1 中的公理添加到表 4.3 中进程理论 BSP(A) 的公理。公理 A5 说明顺序组成满足结合律。如前所述，现在在公理 A8 和 A9 中正式表述，空进程是顺序组成的单位元。公理 A7 说明在达到死锁后不可能有任何后续行为。注意，该理论不包含公理 x · 0 = 0；因此，无动作常量 0 不是顺序组成的 '真' 零元。公理 A4 描述了顺序组成对右侧替代组成的分配。另一种分配性质不希望，因为它不尊重选择时刻（回忆示例 4.2.2（公主还是老虎？））。最后，公理 A10 决定了顺序组成与动作前缀之间的关系。一元动作前缀算子的优先级高于二元顺序组成。

| 公理 | 编号 | 公理 | 编号 |
|------|------|------|------|
| (x + y) · z = x · z + y · z | A4 | 0 · x = 0 | A7 |
| (x · y) · z = x · (y · z) | A5 | x · 1 = x | A8 |
| a · x · y = a · (x · y) | A10 | 1 · x = x | A9 |

表 6.1. 进程理论 TSP(A)（其中 a ∈ A）。

公理 A5（顺序组成的结合律）在某种意义上是冗余的，因为对于闭 TSP(A)-项，它可以从其他公理证明（参见练习 6.2.8）。这意味着该公理对于获得 TSP(A) 标准项模型的基础完备公理化不是必需的。这可能是不将该公理包含在理论中的一个理由。然而，一旦涉及递归，就需要它来允许所有感兴趣的推导。

将顺序组成算子添加到进程语法中，是从用户的角度出发的。从表达能力的角度来看，就通过闭进程项描述进程而言（参见定义 5.7.2（表达能力）），添加该算子并非必需。下面的消除定理说明了这一点。它指出，对于任何使用顺序组成描述的闭项，也存在一种不使用顺序组成的等价描述。

**定理 6.2.1（消除）** 对于任何闭 TSP(A)-项 p，存在一个闭 BSP(A)-项 q，使得 TSP(A) ⊢ p = q。

_证明_ 该属性通过提供一个与 TSP(A) 具有相同签名的项重写系统来证明，使得

- (i) 每个重写步骤将一个进程项转换为可推导相等的进程项，
- (ii) 项重写系统是强归一化的，并且
- (iii) 项重写系统的没有闭式范式包含顺序组成算子。

考虑具有以下重写规则的项重写系统，这些规则直接从 TSP(A) 的公理（表 6.1）通过将 \( = \) 替换为 \( \to \) 得到；对于任何 \( a \in A \) 和 TSP(A)-项 \( x, y, z \)：

- \( (x + y) \cdot z \to x \cdot z + y \cdot z \),
- \( (x \cdot y) \cdot z \to x \cdot (y \cdot z) \),
- \( 0 \cdot x \to 0 \),
- \( x \cdot 1 \to x \),
- \( 1 \cdot x \to x \),
- \( a \cdot x \cdot y \to a \cdot (x \cdot y) \).

从 TSP(A) 的公理构建规则的一个结果是，每个重写步骤将一个项转换为可推导相等的项。

证明的第二步，即项重写系统的强归一化，留给读者作为练习（练习 6.2.4）。

证明的最后部分是要表明项重写系统的没有闭式范式包含顺序组成算子。因此，设 \( u \) 为上述项重写系统的一个范式。假设 \( u \) 包含至少一个顺序组成算子。那么，\( u \) 必须包含形式为 \( v \cdot w \) 的子项，其中 \( v \) 和 \( w\) 为某些闭 TSP(A)-项。可以始终选择这样的子项，使得 \( v \) 是一个闭 BSP(A)-项。从闭 BSP(A)-项的结构可以立即得出，上述重写规则之一可以应用于 \( v \cdot w \)。因此，\( u\) 不是一个范式。这个矛盾意味着 \( u \) 必须是一个闭 BSP(A)-项。\(\square\)

### 练习

6.2.1 为以下每个 TSP(A)-项给出一个可推导等价的闭 BSP(A)-项：

- (a) \( a \cdot 1 \cdot b \cdot 1 \);
- (b) \( (a \cdot 1 + b \cdot 1) \cdot (a \cdot 1 + b \cdot 1) \);
- (c) \( (a \cdot 1 + b \cdot 1) \cdot (a \cdot 1 + b \cdot 1) \cdot (a \cdot 1 + b \cdot 1) \).

6.2.2 从定理 6.2.1（消除）可以立即得出，对于任何两个闭 BSP(A)-项 \( p \) 和 \( q \)，存在一个闭 BSP(A)-项 \( r \)，使得 TSP(A) \(\vdash p \cdot q = r \)。证明此结果，不得使用消除定理。




- 6.2.3 将 $n$-重顺序组成 $\cdot^n$ 定义为 TSP(A) 中的一个算子，通过对 $n$ 进行归纳，方式与记号 4.6.6（$n$-重动作前缀）类似。证明对于任意 $a \in A$，$(a.1)^n = a^n1$，其中 $a^n \cdot -$ 是 $n$-重动作前缀。

- 6.2.4 证明消去定理（定理 6.2.1）证明中使用的项重写系统是强归一化的。（提示：尝试对项中符号的加权个数进行归纳，其中顺序组成算子左操作数中的符号比其他符号具有更高的权重。）

- 6.2.5 通过对闭 TSP(A)-项 $p$ 的结构进行归纳，证明定理 6.2.1（消去）。

- 6.2.6 证明在 TSP(A) 中，公理 $x + x = x$（A3）与等式 $1 + 1 = 1$ 等价。更准确地说，证明 TSP(A) $\vdash 1 + 1 = 1$ 以及 A1、A2、$1 + 1 = 1$、A4 - A10 $\vdash x + x = x$。

- 6.2.7 证明在 TSP(A) 中，公理 $x + 0 = x$（A6）与等式 $1 + 0 = 1$ 等价。更准确地说，证明 TSP(A) $\vdash 1 + 0 = 1$ 以及 A1 - A5、$1 + 0 = 1$、A7 - A10 $\vdash x + 0 = x$。

- 6.2.8 证明，对于闭 TSP(A)-项 $p, q$ 和 $r$，顺序组成的结合律，即 $(p \cdot q) \cdot r = p \cdot (q \cdot r)$，可从 TSP(A) 的其他公理推导。

## 6.3 项模型

进程理论 TSP(A) 的项模型以与早期项模型相似的方式获得。从项代数 $\mathbb{P}(\text{TSP(A)})$ 出发，首先定义 TSP(A) 的项推导系统，然后得到商代数 $\mathbb{P}(\text{TSP(A)}) / \leftrightarrow$。可以证明，进程理论 TSP(A) 确实是项模型 $\mathbb{P}(\text{TSP(A)}) / \leftrightarrow$ 的一个健全且完备的公理化。

### 定义 6.3.1（项代数）理论 TSP(A) 的 _项代数_ 是代数 $\mathbb{P}(\text{TSP(A)}) = (C(\text{TSP(A)}), +, \cdot, (a.)_{a \in A}, 0, 1)$。

项代数不是进程理论 TSP(A) 的模型。闭项集合 $C(\text{TSP(A)})$ 通过项推导系统被转化为一个迁移系统空间。TSP(A) 的项推导系统（如表 6.2 所示）是通过扩展表 4.4 中 BSP(A) 的项推导系统，添加顺序组成算子的推导规则而得到的。

这些规则中的第一条描述：在迁移系统空间中，两个进程 $p$ 和 $q$ 的顺序组成在 $p$ 和 $q$ 都具有终止选项时，具有终止选项；

| | | |
|---|---|---|
| TDS(TSP(A)) | | |
| TDS(BSP(A)): | | |
| 二元: :- | | |
| x, x', y, y': | | |
| x↓, y↓ (x.y)↓ | x --a--> x' x.y --a--> x'.y | x↓, y --a--> y' x.y --a--> y' |

表 6.2. TSP(A) 的项推导系统（其中 a ∈ A）。

$p$ 和 $q$ 都具有此选项；第二条推导规则说明 $p$ 中的动作可以执行；第三条推导规则说明，如果 $p$ 具有终止选项，则 $q$ 中的动作可以执行。

### 命题 6.3.2（一致性）双模相似性是 P(TSP(A)) 上的一致性。

**证明** 该属性直接由表 4.2、4.4 和 6.2 中推导规则的格式，通过应用定理 3.2.7（一致性定理）得出。

### 定义 6.3.3（TSP(A) 的项模型）理论 TSP(A) 的项模型是商代数 P(TSP(A)) / ≡_∞，参见定义 2.3.18（商代数），其中 P(TSP(A)) 是定义 6.3.1 中定义的项代数。

### 定理 6.3.4（健全性）进程理论 TSP(A) 是代数 P(TSP(A)) / ≡_∞ 的一个健全公理化，即 P(TSP(A)) / ≡_∞ ⊨ TSP(A)。

**证明** 该陈述的证明遵循与 BSP(A) 相对于 P(BSP(A)) / ≡_∞ 的健全性证明（定理 4.4.7）相同的思路。必须证明，对于 TSP(A) 的每个公理 s = t，P(TSP(A)) / ≡_∞ ⊨ s = t。BSP(A) 的公理构成 TSP(A) 公理的一个子集，并且未为 BSP(A) 签名中的算子添加推导规则。因此，BSP(A) 公理的有效性证明仍然有效。因此，只需证明附加公理 A4、A5 和 A7–A10 的有效性。此作为练习留给读者（练习 6.3.3）。

上述定理有两个直接的推论。

### 推论 6.3.5（健全性）设 s 和 t 为两个 TSP(A)-项。如果 TSP(A) ⊢ s = t，则 P(TSP(A)) / ≡_∞ ⊨ s = t。

### 推论 6.3.6（健全性）设 $p$ 和 $q$ 为两个闭 TSP(A)-项。如果 TSP(A) $\vdash p = q$，则 $p \Rightarrow q$。

### 定理 6.3.7（保守基扩展）进程理论 TSP(A) 是进程理论 BSP(A) 的一个保守基扩展。

**证明** 参见练习 6.3.2。

理论 TSP(A) 是 BSP(A) 的一个保守基扩展。这在图 6.1 中得到可视化。显然，根据定理 4.4.1，TSP(A) 也是 MPT(A) 的一个保守基扩展。

![](img/619ff34883e27f18a1edbc94b2635249_193_0.png)

*图 6.1.* TSP(A) 是 BSP(A) 的一个保守基扩展。

### 推论 6.3.8（保守基扩展）理论 TSP(A) 是理论 MPT(A) 的一个保守基扩展。

### 定理 6.3.9（基完备性）进程理论 TSP(A) 是项模型 P(TSP(A)) / ≡ 的一个基完备公理化，即，对于所有闭 TSP(A)-项 $p$ 和 $q$，P(TSP(A)) / ≡ $\models p = q$ 蕴含 TSP(A) $\vdash p = q$。

**证明** 使用定理 3.2.19（操作保守性），显然 TDS(TSP(A)) 是 TDS(BSP(A)) 的一个操作保守扩展。此外，BSP(A) 是 TDS(BSP(A)) 诱导模型的一个基完备公理化（定理 4.4.12），TSP(A) 是 TDS(TSP(A)) 诱导模型的一个健全公理化（定理 6.3.4），并且 TSP(A) 相对于 BSP(A) 具有消去性质（定理 6.2.1），根据定理 3.2.26（基完备性），所需结果立即得出。

### 推论 6.3.10（基完备性）设 $p$ 和 $q$ 为任意闭 TSP(A)-项。如果 $p \Rightarrow q$，则 TSP(A) $\vdash p = q$。

## 练习

- 6.3.1 绘制以下 TSP(A)-项的迁移系统：
  - (a) $(a.1 + 1) \cdot 0$；
  - (b) $(a.1 + 1) \cdot 1$；
  - (c) $(a.1 + 1) \cdot (a.1 + 1)$。

- 6.3.2 证明定理 6.3.7（保守基扩展），

- 6.3.3 完成理论 TSP(A) 对于项模型 P(TSP(A)) / ≡ 的健全性证明（定理 6.3.4），即，证明 P(TSP(A)) / ≡ $\models$ A4, A5, A7-A10。

## 6.4 TSP(A) 中的投影

在第 4 章中，进程理论 BSP(A) 通过投影算子进行了扩展，以得到 (BSP + PR)(A)。本节讨论了沿此思路对进程理论 TSP(A) 的扩展。TSP(A) 与投影算子族 $(\pi_k)_{k \in \mathbb{N}}$ 的这种扩展称为 (TSP + PR)(A)。进程理论 (TSP + PR)(A) 通过用表 4.5 中的公理 PR1 至 PR5 扩展进程理论 TSP(A)，或通过用表 6.1 的公理扩展 (BSP + PR)(A) 而得到。在两种情况下，得到相同的进程理论。由于定理 6.2.1（消去），投影算子与顺序组合结合时不需要额外的公理。给定两个闭 TSP(A)-项 $p$ 和 $q$，投影 $\pi_k(p \cdot q)$ 可以通过首先将 $p \cdot q$ 归约为闭 BSP(A)-项，然后应用进程理论 (BSP + PR)(A) 中的投影公理来计算。这一观察意味着若干消去结果。

### 定理 6.4.1（消去）对于任何闭 (TSP + PR)(A)-项 $p$，存在一个闭 TSP(A)-项 $q$，使得 TSP(A) $\vdash p = q$。

**证明** 练习 6.4.1 $\square$

此外，(TSP + PR)(A) 相对于理论 BSP(A) 和 (BSP + PR)(A) 具有消去性质，即，闭 (TSP + PR)(A)-项分别可以归约为 BSP(A)-项和 (BSP + PR)(A)-项。

理论 (TSP + PR)(A) 的标准项模型所基于的项推导系统由 TSP(A) 的项推导系统中的推导规则和 (BSP + PR)(A) 的项推导系统中的推导规则组成。此外，双模相似性是闭 (TSP + PR)(A)-项的项代数上的一致性。进程理论 (TSP + PR)(A) 是相应项模型的一个健全且基完备的公理化



P(TSP + PR)(A) ≈ a. 最后，(TSP + PR)(A) 是 TSP(A) 和 (BSP + PR)(A) 的保守基扩展，因此也是理论 BSP(A)、MPT(A) 和 (MPT + PR)(A) 的保守基扩展，如下所示。

![](img/619ff34883e27f18a1edbc94b2635249_195_0.png)

## 练习

- 6.4.1 证明定理 6.4.1（消去）。为此提供一个项重写系统，使得 (a) 每个重写步骤将一个过程项转换为可推导相等的过程项，(b) 该项重写系统是强归一化的，且 (c) 该项重写系统的没有闭式范式包含投影算子。（提示：查看定理 4.5.2 和 6.2.1 的证明。）

- 6.4.2 通过结构归纳法证明，对于所有闭式 TSP(A)-项 p 和 q 以及 n ≥ 0，(TSP + PR)(A) ⊢ τn(p · q) = πn(τn(p) · πn(q))。

## 6.5 迭代

### 6.5.1 前缀迭代

之前讨论过的基本过程理论的另一个扩展是引入一族前缀迭代算子 (a*·)a∈A。与前一节讨论的扩展类似，可以用这些算子扩展过程理论 TSP(A)。得到的理论简写为 TSP*(A)。TSP*(A) 的公理是过程理论 TSP(A) 的公理，此外还包括表 4.7 中的前缀迭代公理 P11 和 P12 以及表 6.3 给出的公理 P13。一元前缀迭代算子的结合力强于二元顺序组成算子。

| 理论 | 基础理论 | 附加公理 |
|------|----------|----------|
| TSP*(A) | TSP(A), BSP*(A) | x, y: a*(x . y) = a* . x . y (PI3) |

表 6.3. 过程理论 TSP*(A)（其中 a ∈ A）。

过程理论 TSP*(A) 不具有针对 TSP(A) 的消去性质，但具有针对 BSP*(A) 的消去性质。

支撑 TSP*(A) 项模型的项推导系统由 TSP(A) 和 BSP*(A) 的项推导系统规则组成。双模相等是闭式 TSP*(A)-项项代数上的同余。理论 TSP*(A) 是项模型 P(TSP*(A)) /_= 的健全且基完全公理化。TSP*(A) 是 TSP(A) 和 BSP*(A) 双方的保守基扩展。

![](img/619ff34883e27f18a1edbc94b2635249_196_0.png)

### 6.5.2 一般迭代

顺序组成算子可以被视为动作前缀算子的推广，允许用任意过程作为前缀。同样，前缀迭代算子可以推广为一般迭代算子。因此，引入了理论 (TSP + IT)(A)，即带迭代的顺序过程理论。(TSP + IT)(A) 的签名是过程理论 TSP(A) 的签名，扩展了一元迭代算子 *。(TSP + IT)(A) 的公理是通过将表 6.4 的公理添加到表 6.1 的过程理论 TSP(A) 的公理中得到的。与之前一样，一元迭代算子的结合力强于二元顺序组成算子。

公理 IT1 可以与前缀迭代的公理 PI1 相比较：它指出 x* 可以至少执行一次其主体（随后是再次的迭代过程），或立即终止。公理 IT2 指出，迭代内部的 1 加数没有区别，因为这不是可执行的内容，并且根据 IT1，任何迭代项已经可以终止。最后，公理 IT3 是一个由 Troeger（Troeger, 1993）提出的困难公理，此处不再进一步讨论。

| 组成部分 | 内容 |
|----------|------|
| 理论 | (TSP + IT)(A) |
| 基础理论 | TSP(A) |
| 一元运算符 | -, * |
| 公理 IT1 | x* = x . x* + 1 |
| 公理 IT2 | (x + 1)* = x* |
| 公理 IT3 | (x + y)* = x* . (y . (x + y)*) + 1 |

表 6.4. 过程理论 (TSP + IT)(A)。

(TSP + IT)(A) 的公理没有明确说明基本无动作和空过程的迭代。然而，可以从 IT1 容易推导出 (TSP + IT)(A) ⊢ 0* = 1。使用 IT2，然后可以推断出 (TSP + IT)(A) ⊢ 1* = 1。这两个结果都符合直觉预期。

迭代算子在所有情况下都不能从闭式项中消去，因此不存在消去定理。考虑项模型时，这一点会更加清楚。

为 (TSP + IT)(A) 构建一个项推导系统，通过扩展表 6.2 的 TSP(A) 项推导系统，添加迭代算子的推导规则。表 6.5 给出了项推导系统。附加的推导规则不应令人惊讶。

| 前提 | 结论 |
|------|------|
| — | x* ↓ |
| x ↓ a, x' ↓ | x* ↓ a, x' . x* ↓ |

表 6.5. (TSP + IT)(A) 的项推导系统（其中 a ∈ A）。

基于项推导系统，可以构建项模型 P((TSP + IT)(A))_/≡_，因为与之前一样，双模相等是由推导规则格式决定的项代数上的同余。理论 (TSP + IT)(A) 是项模型的健全公理化，该理论是 TSP(A) 的保守基扩展，但它不是项模型的基完全公理化（参见 Sewell, 1997）。

理论 (TSP + IT)(A) 比理论 TSP*(A) 更具表达力。在 TSP*(A) 的项模型中，循环只能从某个状态到其自身。换句话说，循环只能由一个动作组成。另一方面，在 (TSP + IT)(A) 的项模型中，过程可以有由多个动作和状态组成的循环。例如，考虑过程 (a.b.1)*，它有一个由两个状态组成的循环（参见练习 6.5.2）。

一个有趣的观察是，等式理论 (TSP + IT)(A) 可以被视为正则表达式理论。当用动作常数 a.1 取代动作前缀算子 a... 时，(TSP + IT)(A) 具有与自动机理论中已知的正则表达式代数相同的常数和算子（参见例如 (Ginzburg, 2001)）。自动机理论中已知的闭式 (TSP + IT)(A)-项关于语言等价的模型实际上是有限自动机代数。然而，在本书中，理论 (TSP + IT)(A) 基于双模相等而不是语言等价。在自动机理论中，每个有限自动机（在本书语境下的正则过程，参见第 5.8 节）都可以表示为正则表达式（闭式 (TSP + IT)(A)-项）。在当前语境下，不可能将所有正则过程表示为闭式 (TSP + IT)(A)-项。图 6.2 显示了一个转换系统，可以证明不存在闭式 (TSP + IT)(A)-项，其在项代数 P((TSP + IT)(A)) 中的转换系统与此转换系统双模相等。此事实的证明超出了本文的范围；感兴趣的读者可参考例如 (Bergstra et al., 2001)。此示例还表明，理论 (TSP + IT)(A) 不如第 5.8 节的理论 BSPgfrc(A) 具有表达力。换句话说，迭代不如一般有限守护递归具有表达力，这并不令人意外。有趣的是观察到，当语言等价是基本语义等价时，理论 (TSP + IT)(A) 和 BSPgfrc(A) 同样具有表达力。根据第 5.8 节和语言理论的结果，两个等式理论都精确地捕获了所有有限自动机（在本书术语中为正则转换系统）。

## 练习

- 6.5.1 证明 (TSP + IT)(A) ⊢ 0* = 1 = 1*。

- 6.5.2 绘制以下 (TSP + IT)(A)-项的转换系统：(a.b.1)*，(a.b.0)*，(a.b.1)* . 0，(a.1 + b.1)*。

![](img/619ff34883e27f18a1edbc94b2635249_199_0.png)

图 6.2. 一个与任何闭式 (TSP + IT)(A)-项的转换系统都不双模相等的转换系统。

## 6.6 递归

在第 6.2 节中，已经表明从每个闭式 TSP(A)-项可以消去所有顺序组成算子的出现（从而得到一个闭式 BSP(A)-项）。然而，这并不意味着添加顺序组成没有后果。在递归环境下，顺序组成的消去性质不再成立。本节讨论了 TSP(A) 与递归的扩展。

### 6.6.1 理论

理论 TSP_rec(A)，即带递归的顺序过程理论，通过扩展理论 TSP(A) 的签名，添加与所有感兴趣的递归规范中的所有递归变量对应的常数，并将这些规范的所有递归方程作为公理添加到理论中，沿第 5.2 节的思路得到。TSP_rec(A) 的模型 P(TSP_rec(A))_/\(\leftrightarrow\) 基于项推导系统 TDS(TSP_rec(A))，该系统通过组合表 6.2（TSP(A) 的项推导系统）和 5.2（BSP_rec(A) 的项推导系统）的项推导系统得到。可以直接证明 TSP_rec(A) 是 P(TSP_rec(A))_/\(\leftrightarrow\) 的健全公理化。

不存在基完全性结果，因为一般来说，递归方程不能捕获项模型中有效的所有递归变量之间的相等。一般来说，也不可能消去递归变量，以及因此从闭式 TSP_rec(A)-项中消去顺序组成出现。然而，TSP(A) 与递归的扩展是保守的，即理论 TSP_rec(A) 是过程理论 TSP(A) 的保守基扩展。直觉上，TSP_rec(A) 也应该是 BSP_rec(A) 的保守基扩展。然而，通过项重写或结构操作语义理论的标准证明技术都无法应用于证明此结果。图 6.3 显示了理论 TSP_rec(A) 的保守性结果和猜想。扩展图 5.4 和 6.1。

需要递归原理以允许有意义的等式推理





![](img/619ff34883e27f18a1edbc94b2635249_200_0.png)

图 6.3. TSP_rec(A) 的守恒性结果。

在递归上下文中。回顾，原则 AIP 和 AIP- 仅在带有投影算子的上下文中才有意义。请注意，被守护性的定义（定义 5.5.8）适用于 (TSP + PR)rec(A)-项。

### 定理 6.6.1（递归原则）
递归原则 RDP、RDP-、RSP 和 AIP- 在项模型 P((TSP + PR)rec(A)) /<-> 中有效。原则 AIP 在此模型中无效。RDP、RDP- 和 RSP 在模型 P((TSP_rec(A)) /<-> 中也有效。

原则 RDP（进而 RDP-）在上述两个模型中的有效性直接从过程理论及其项模型的构造中得出。定理 5.5.23（P((BSP + PR)rec(A)) /<-> 中 AIP- 的有效性）的证明可推广到理论 (TSP + PR)rec(A) 的上下文中，表明原则 AIP- 在 P((TSP + PR)rec(A)) /<-> 中有效。P((TSP + PR)rec(A)) /<-> 中 AIP 的无效性源自用于说明模型 P((BSP + PR)rec(A)) /<-> 中 AIP 无效性的同一示例（参见定理 5.5.20）。假设 RSP 在模型 P((TSP + PR)rec(A)) /<-> 中有效，则其在 P((TSP_rec(A)) /<-> 中的有效性源于以下事实：(TSP + PR)rec(A) 是 TSP_rec(A) 的基守恒扩展，遵循定理 5.5.11（BSP_rec(A) 中 RSP 的有效性）证明中的推理。最后，P((TSP_rec(A)) /<-> 中 RSP 的有效性源自定理 5.5.29（递归原则之间的关系）及以下命题。

### 命题 6.6.2（HNF 属性）
过程理论 (TSP + PR)rec(A) 满足 HNF 属性，如定义 5.5.24（头范式）所定义。

### 证明
证明通过对完全被守护的 (TSP + PR)rec(A)-项 s 的结构进行归纳，类似于命题 5.5.26（(BSP + PR)rec(A) 的 HNF 属性）的证明。当前证明中的六个情况有五个是命题 5.5.26证明中对应情况的直接改编。第六个情况是 s == s' . s'' 的情况，其中 s' 和 s'' 是两个完全被守护的 (TSP + PR)_rec(A)-项。然后通过归纳可知，s' 和 s'' 均可改写为头范式，分别记为 t' 和 t''。命题 5.5.25（头范式）蕴含：存在一个自然数 n \in N，使得对于任意 i < n，存在 a_i \in A 和 (TSP + PR)_rec(A)-项 t_i，使得

(TSP + PR)_rec(A) \vdash t' = \sum_{i<n} a_i . t_i + (t')。然后，应用 (TSP + PR)_rec(A) 的公理，(TSP + PR)_rec(A) \vdash s = t' . t'' = (\sum_{i<n} a_i . t_i + (t')) . t'' = \sum_{i<n} a_i . (t_i . t'' + (t'')).

该推导中的最后一项是头范式，从而完成证明。

## 6.6.2 再探栈

在第 5.6 节中，栈已使用带递归的 BSP(A) 进行规范。为此，即使数据集 D 是有限的，也需要无限多个递归方程。使用本章介绍的附加语法，可以给出栈的替代规范，并证明其与原规范相等。只要从中取出栈中元素的集合 D 是有限的，这些规范就是有限的，这表明了顺序组合的有用性。

回顾定义 5.5.19（广义选择），\sum- 符号的使用仅允许用于有限索引集。使用 TSP_rec(A) 的语法，给定有限数据集 D，栈的递归规范 E 可给出如下：

Stack2 = 1 + \sum_{d \in D} push(d).Stack2 . pop(d).Stack2.

请注意，此规范是被守护的。在该方程中，当将元素 d 压入栈时，会返回到 Stack2，Stack2 可以继续向栈中压入更多元素或立即终止。最终，d 可以从栈中弹出，此时栈为空，之后可以终止或重新开始。请注意，使用第 6.5.2 节的迭代算子，此规范也可给出如下：

Stack2 = (\sum_{d \in D} push(d).Stack2 . pop(d).1)^* .

第 5.6 节和上文给出的两种栈描述在可推导意义上等价。

### 命题 6.6.3（栈）
(TSP_rec + RSP)(A) ⊢ Stack1 = Stack2.

为证明此命题，引入以下记法：对于任意 \( d \in D \) 和任意序列 \( \sigma \in D^* \),

\( X_\epsilon \equiv Stack2, \)
\( X_{d\sigma} \equiv Stack2 \cdot pop(d).X_\sigma. \)

受 Stack1 和 Stack2 的迁移系统启发，已证明 \( X_\epsilon \) 是 \( Stack1 \) 的一个解，且 \( X_\sigma \) 是所有 \( \sigma \) 的 \( S_\sigma \) 的一个解。为此，必须证明以下方程：

- \( (TSP + E)(A) \vdash X_\epsilon = X_\epsilon, \)
- \( (TSP + E)(A) \vdash X_\epsilon = 1 + \sum_{d \in D} push(d).X_d, \)
- \( (TSP + E)(A) \vdash X_{d\sigma} = pop(d).X_\sigma + \sum_{e \in D} push(e).X_{ed\sigma}. \)

第一个方程是平凡的。第二和第三个方程的推导如下。

\( (TSP + E)(A) \vdash \)
\( X_\epsilon = Stack2 \)
\( = 1 + \sum_{d \in D} push(d).Stack2 \cdot pop(d).Stack2 \)
\( = 1 + \sum_{d \in D} push(d).(Stack2 \cdot pop(d).X_\epsilon) \)
\( = 1 + \sum_{d \in D} push(d).X_d \)

并且

\( (TSP + E)(A) \vdash \)
\( X_{d\sigma} = Stack2 \cdot pop(d).X_\sigma \)
\( = \left(1 + \sum_{e \in D} push(e).Stack2 \cdot pop(e).Stack2\right) \cdot pop(d).X_\sigma \)
\( = 1 \cdot pop(d).X_\sigma + \left(\sum_{e \in D} push(e).Stack2 \cdot pop(e).Stack2\right) \cdot pop(d).X_\sigma + \)
\( \quad \left(\sum_{e \in D} push(e).Stack2 \cdot pop(e).Stack2\right) \cdot pop(d).X_\sigma \)
\( = pop(d).X_\sigma + \sum_{e \in D} push(e).Stack2 \cdot pop(e).Stack2 \cdot pop(d).X_\sigma \)
\( = pop(d).X_\sigma + \sum_{e \in D} push(e).Stack2 \cdot \left(pop(e).Stack2 \cdot pop(d).X_\sigma\right) \)
\( = pop(d).X_\sigma + \sum_{e \in D} push(e).Stack2 \cdot pop(e).\left(Stack2 \cdot pop(d).X_\sigma\right) \)
\( = pop(d).X_\sigma + \sum_{e \in D} push(e).Stack2 . pop(e).X_{d\sigma} \)
\( = pop(d).X_\sigma + \sum_{e \in D} push(e).(Stack2 . pop(e).X_{d\sigma}) \)
\( = pop(d).X_\sigma + \sum_{e \in D} push(e).X_{ed\sigma}. \)

至此，已表明任何 Stack2 的解也是 Stack1 的解。由于涉及的两个递归规范均为被守护的，使用 RSP，它们在模型 P((TSP_rec(A)) /<-> 中各有且仅有一个解。因此，(TSP_rec + RSP)(A) |- Stack1 = Stack2，从而证明了上述命题。

请注意，上述推导使用了包含递归变量的项上顺序组合的结合律。这无法避免，表明在带有递归的上下文中，结合律公理 A5 是有意义的，而它可以从基本理论 TSP(A) 中省略而不会产生太多后果，如第 6.2 节所述。

## 6.6.3 某些表达性方面

在第 5.8 节中，介绍了理论 BSP_grrec(A)，并表明在 BSP(A) 上下文中，被守护的有限递归与正则过程一致。栈过程在 BSP(A) 上不可有限定义（参见定义 5.7.5（可定义性））。它不能指定为闭合的 BSP_grrec(A)-项，也不是正则的。因此，本节中 Stack2 的被守护有限递归规范表明，带有被守护有限递归的 TSP 比 BSP_grrec(A) 更具表达性。事实上，Stack2 的规范表明，TSP(A) 上的有限被守护递归规范允许指定非正则过程，换句话说，非正则过程在 TSP(A) 上是可有限定义的。仔细研究这些表达性方面很有趣，特别是与被守护性（可定义性定义所要求的）的关系。

请注意，允许任意递归的一般理论 BSP_rec(A) 和 TSP_rec(A) 具有同等的表达性，如定义 5.7.2（表达性）所定义。过程理论 BSP_rec(A) 已足够强大，可以指定所有可计数可计算过程，参见第 5.7 节。与顺序组合的扩展不会影响理论的表达性，原因在于根本限制：可计算递归规范只能指定可计数过程。此外，请回顾定理 5.7.7（BSP(A) 上可定义的过程），它指出一个过程在 BSP(A) 上可定义当且仅当它是有限分支的。这一结果也适用于带有顺序组合的上下文，即，一个过程在 TSP(A) 上可定义当且仅当它是有限分支的。然而，在允许非被守护递归


specifications, 已经一个有限规范就足以指定一个无限分支进程。

Consider the recursive specification

```
{X = X . (a . 1) + a . 1}.
```

使用表5.2中递归常量的推导规则，对于任何自然数n，可以推导出以下转换：

```
X -> (a . 1)^n.
```

其中.^n是练习6.2.3中的n次序列组合。这可以通过对自然数n进行归纳证明，如下：

- (i) n = 0. 由于a . 1 -> 1，也有X . (a . 1) + a . 1 -> 1和X -> 1 == (a . 1)^0，
- (ii) n > 0. 通过归纳，X -> (a . 1)^{n-1}。然后，X . (a . 1) -> (a . 1)^{n-1} . (a . 1)，即X . (a . 1) -> (a . 1)^n。这意味着X . (a . 1) + a . 1 -> (a . 1)^n，因此也有X -> (a . 1)^n。

对于不同的自然数m和n，进程项(a . 1)^m和(a . 1)^n不是双模相似的，因此必须得出与X相关的转换系统对于与X相关的状态具有无限多个不同的后继状态。因此，由递归变量X指定的进程是无限分支的，表明有限无保护递归可以描述无限分支进程。（注意，递归规范并未通过术语模型中的默认解释定义X所指定的进程；由于递归规范是无保护的，它还有许多其他解（参见练习6.6.8）。）

另一个有趣的观察基于以下取自(Bosscher, 1997)的规范：

```
{X = a . (Y . Z + a . Y), Y = a . (Y . Z) + a . 1, Z = a . 1 + 1}.
```

这个关于TSP(A)签名的有限保护递归规范，如上所述，定义了一个有限分支进程，但有趣的是，进程中任何单个状态可能具有的出边转换数量没有上界；该进程表现出所谓的无界分支。可以通过绘制递归变量X的转换系统来验证这一点，参见练习6.6.6。因此，这个例子表明无界分支进程可以在TSP(A)上有限定义。如(Bosscher, 1997)所示，在理论BSP(A)上不可能有限定义具有无界分支的进程。

最后，在自动机理论的背景下考虑本小节的表达性结果很有趣。请注意，上面讨论的递归规范E = {X = X . (a . 1) + a . 1}在自动机理论背景下对应于左线性文法。在那个背景下，左线性文法、右线性文法、有限自动机和正则语言都是等价概念。然而，在当前背景下，由规范$E$指定的进程是无限分支的，因此是非正则的。

## 练习

- 6.6.1 使用AIP-证明，$X = a.X.b.1$的任何解也是$X = a.X$的解。

- 6.6.2 证明$((TSP + rec)_{rec} + AIP^-)(A) = \mu.X.\{X = a.X\} . \mu.Y.\{Y = b.Y\} = \mu.X.(X = a.X)$。

- 6.6.3 给出TSP_rec(A)的语法和一个有限数据集D，栈的递归规范可以用三个方程给出如下：
Stack3 = 1 + T . Stack3,
T = sum_{d in D} push(d).(U . pop(d).1),
U = 1 + T . U.

在这组方程中，Stack3被指定为T的迭代，T表示一个终止栈。在T的规范中，U . pop(d)可以被视为栈元素d，其中U可能会或不会在元素上放置新元素，而pop(d)从栈中移除该元素。证明这个递归规范是保护的。

- 6.6.4 考虑栈的另一个递归规范，由|D| + 2个方程组成，针对数据集D：
Stack4 = 1 + T . Stack4,
T = sum_{d in D} push(d).Td, 并且，对于所有d in D，
Td = pop(d).1 + T . Td.

证明这个递归规范是保护的。证明(TSP_rec + RSP)(A) + Stack2 = Stack4。

- 6.6.5 可以通过考虑一个只能包含来自单元素数据集的元素的栈来获得计数器的规范。此外，当表示将此元素放入栈和从栈中取出的原子动作分别用plus和minus表示时，可以从前一个练习中Stack4的规范推导出以下规范：
Counter = 1 + T . Counter,
T = plus.T',
T' = minus.1 + T . T'.

给出进程Counter的转换系统。证明这个计数器规范与练习5.6.3和5.6.4中的计数器规范可推导等价。

- 6.6.6 考虑递归规范{X = a.(Y . a . 1), Y = a.(Y . Z) + a . 1, Z = a . 1 + 1}。绘制X的转换系统（并注意它是一个具有无界分支的转换系统）。

- 6.6.7 找出两个非双模相似的转换系统，它们都是（无保护）递归方程X = X . a . 1 + b . 1的解。

- 6.6.8 再次考虑上一小节的递归规范{X = X . a . 1 + a . 1}。为这个递归规范给出一个不同于已给出的解。给出一个合理的论证，说明这个递归规范的任何解都必须是无限分支的。

- 6.6.9 证明或反驳TSP_rec(A)是BSP_rec(A)的保守基扩展。（请将本练习的任何解告知作者。）

## 6.7 重命名、封装和跳过算子

在练习5.6.3、5.6.4和6.6.5中，还考虑了一个计数器，它也可以作为平凡单元数据类型上的栈来指定。然而，对于栈，使用的动作名称（push, pop）与计数器（plus, minus）不同。在练习中，名称只是被更改，没有进一步考虑。通常，在理论中拥有这样的重命名是可取的，以便能够以更正式和精确的方式处理这个问题。这并不难做到。本节简要介绍了基本理论BSP(A)与重命名及两个相关算子家族（即封装和跳过算子）的扩展。TSP(A)与重命名的扩展留作练习6.7.7。

假设f是一个重命名函数，即f是原子动作上的一个函数，f : A -> A。那么，重命名算子\rho_f可以定义在进程项上。表6.6显示了带有重命名算子的BSP(A)扩展。

获得消除定理和保守性定理是简单的。操作规则也不困难；参见表6.7。同样，证明得到的术语模型承认健全性和基完全性定理是一个有用的练习。

本节其余部分介绍另外两个非常有用的算子：一个可以阻止某个动作的算子，以及一个可以跳过某个动作的算子。前者可以被视为重命名为0，后者可以被视为重命名为1。假设H是一组原子动作，即H \subseteq A。算子\partial_H阻止来自H的动作的执行，并保留其他动作

| 公理 | 方程 |
|---|---|
| RN1 | ρf(1) = 1 |
| RN2 | ρf(0) = 0 |
| RN3 | ρf(a.x) = f(a).ρf(x) |
| RN4 | ρf(x + y) = ρf(x) + ρf(y) |

表6.6. 带有重命名的BSP(A)（其中a ∈ A且f : A → A）。

| 前提 | 结论 |
|---|---|
| x↓, x α x' | ρf(x)↓, ρf(x) f(a)→ ρf(x') |

表6.7. 带有重命名的BSP(A)的项推导系统（其中a ∈ A且f : A → A）。

| 公理 | 方程 |
|---|---|
| D1 | ∂H(1) = 1 |
| D2 | ∂H(0) = 0 |
| D3 | ∂H(a.x) = 0 如果 a ∈ H |
| D4 | ∂H(a.x) = a.∂H(x) 否则 |
| D5 | ∂H(x + y) = ∂H(x) + ∂H(y) |

表6.8. BSP(A)加封装（其中a ∈ A, H ⊆ A）。

### 示例6.7.1（封装）

例如，考虑一方面，执行进程a.(b + 1 + c)的机器的行为，由于某种原因，该机器无法执行原子动作c。然后，在执行a之后，它将继续执行b，因为它没有其他可用选择。





另一方面，考虑执行 a.b.1 + a.c.1 的类似机器。再次假设 c 无法执行，这台第二台机器将执行一个 a-步骤，接下来它要么执行 b，要么将处于只能继续执行被阻塞的 c 的位置，这意味着它将陷入死锁。

使用封装算子，可以通过在上述两个规范中阻塞 c 来建模此示例；因此，H = {c}。作为结果，

(BSP + DH)(A) |=
∂_H(a.(b.1 + c.1)) = a.∂_H(b.1 + c.1) = a.(∂_H(b.1) + ∂_H(c.1))
= a.(b.∂_H(1) + 0) = a.b.1，

和，另一方面，

(BSP + DH)(A) |=
∂_H(a.b.1 + a.c.1) = ∂_H(a.b.1) + ∂_H(a.c.1)
= a.∂_H(b.1) + a.∂_H(c.1) = a.b.1 + a.0.

请注意，进程 a.b.1 + a.0 有死锁，而 a.b.1 没有（参见定义 4.4.14）。

接下来，假设 I 是原子动作的集合，I ⊆ A。算子 ε_I 跳过来自 I 的动作的执行，并保持其他动作不变。因此它被称为跳过算子。公理如表 6.9 所示。

表 6.9. 带有跳过算子的 BSP(A)（其中 a ∈ A，I ⊆ A）。

| | |
|---|---|
| (BSP + EI(A)) | |
| BSP(A): | |
| 一元: (ε_I)_{I⊆A}: | |
| x, y: | |
| ε_I(1) = 1 | E1 |
| ε_I(0) = 0 | E2 |
| ε_I(a.x) = ε_I(x) 如果 a ∈ I | E3 |
| ε_I(a.x) = a.ε_I(x) 否则 | E4 |
| ε_I(x + y) = ε_I(x) + ε_I(y) | E5 |

封装和跳过算子的扩展也可以建立标准结果。无需进一步评论，表 6.10 给出了封装的操作规则。跳过算子的规则见表 6.11。表格底部的两条规则可能需要一些解释。和往常一样，项 ε_I(p) 的步骤和终止选项由 p 的步骤和终止选项推导得出。底部左侧规则指出，如果 p 可以执行一个被跳过的 a-步骤，并且 p'（在 p 中执行 a 的结果）在 p' 中跳过 I 中的所有动作后可以终止，则 ε_I(p) 可以终止。最后这一规定是必要的，因为跳过动作可能会创建额外的终止选项。底部右侧规则指出，如果 p 可以执行某个被跳过的 a-步骤，后跟一个未被跳过的 b-步骤，则 ε_I(p) 可以执行一个 b-步骤。因此，规则在跳过 a 动作后展望 p 进程的行为，以确定 ε_I(p) 的行为。

表 6.10. 封装的项推导系统（其中 \(a \in A, H \subseteq A\)）。

```
TDS(BSP + DH(A))
---------------------------------
TDS(BSP(A)):
---------------------------------
unary: (\(\partial_H(p)\))_{\(H \subseteq A\)}:
---------------------------------
x, x':

x \(\downarrow\)
-------
\(\partial_H(x) \downarrow\)

x \(\xrightarrow{a} x'\)   \(a \notin H\)
---------------------------------
\(\partial_H(x) \xrightarrow{a} \partial_H(x')\)
```

表 6.11. 跳过算子的项推导系统（其中 \(a, b \in A\) 和 \(I \subseteq A\)）。

```
TDS(BSP + EI(A))
---------------------------------
TDS(BSP(A)):
---------------------------------
unary: (\(\epsilon_I\))_{\(I \subseteq A\)}:
---------------------------------
x, x', y:

x \(\downarrow\)
-------
\(\epsilon_I(x) \downarrow\)

x \(\xrightarrow{a} x'\)   \(a \in I\)   \(\epsilon_I(x') \downarrow\)
---------------------------------
\(\epsilon_I(x) \downarrow\)

x \(\xrightarrow{a} x'\)   \(a \notin I\)
---------------------------------
\(\epsilon_I(x) \xrightarrow{a} \epsilon_I(x')\)

x \(\xrightarrow{a} x'\)   \(a \in I\)   \(\epsilon_I(x') \xrightarrow{b} y\)
---------------------------------
\(\epsilon_I(x) \xrightarrow{b} y\)
```

最后，TSP(A) 与封装和跳过算子的扩展，即 (TSP + DH)(A) 和 (TSP + EI)(A)，分别通过简单地将 TSP(A) 的签名和公理集与 (BSP + DH)(A) 和 (BSP + EI)(A) 的相应部分组合而获得。所有标准结果都可以如预期般获得。

## 练习

- 6.7.1 将定义 4.4.14（BSP(A)-项中的死锁）推广，闭合 (BSP + DH)(A)-项无死锁当且仅当它可推导地等于一个没有 0 出现的闭合 BSP(A)-项。

化简 \(\partial_{[a]}(a.0 + b.1)\)。请注意，进程 $a.0 + b.1$ 有死锁，但 \(\partial_{[a]}(a.0 + b.1)\) 没有。因此，封装可能导致死锁可能性的丢失。反之，很容易找到一个闭合 BSP(A)-项 $p$，使得 $p$ 没有死锁，而 \(\partial_{[a]}(p)\) 有死锁。给出这样的一个例子。

- 6.7.2 给出一个闭合 BSP(A)-项 $p$ 的例子，使得 $p$ 有死锁，而对于某个适当的 $I$，$\epsilon_I(p)$ 不再有死锁（假设将定义 4.4.14（BSP(A)-项中的死锁）推广到闭合 (BSP + EI(A))-项）。

- 6.7.3 考虑练习 5.2.2 中售货机的行为，假设由于某种机械缺陷，无法投入任何 10 美分硬币。这台机器有死锁吗？

- 6.7.4 设 id 为 A 上的恒等函数，$\circ$ 表示函数复合。证明对于所有闭合 BSP(A)-项 $p$ 和重命名函数 $f, g : A \to A$，
  - (a) $(\text{BSP} + \text{RN})(A) \vdash \rho_{id}(p) = p$.
  - (b) $(\text{BSP} + \text{RN})(A) \vdash \rho_f(\rho_g(p)) = \rho_{f \circ g}(p)$.

- 6.7.5 考虑带有递归的理论 (BSP + EI(A)。
  - (a) 给定方程 $X = \epsilon_{[a]}(a.X)$，证明在项模型 $\text{P}/(\text{BSP} + \text{EI}_{\text{rec}}(A)) \leftrightarrows \models X = 0$ 中。
  - (b) 在 $(\text{BSP} + \text{EI}(A)$ 带有递归的项模型中找到方程 $X = \epsilon_{\{a\}}(a.X)$ 的两个不同解。
  - (c) 在 $(\text{BSP} + \text{EI}(A)$ 带有递归的项模型中找到方程 $X = a.\epsilon_{\{a\}}(X)$ 的两个不同解。
  - (d) 在存在跳过算子的情况下，你能否制定一种守护性概念？

- 6.7.6 考虑理论 TSP(A) 与封装和跳过算子的扩展，(TSP + DH)(A) 和 (TSP + EI)(A)。通过结构归纳法证明，对于所有闭合 TSP(A)-项 $p, q$ 和 $H, I \subseteq A$，
  - (a) $(\text{TSP} + \text{DH})(A) \vdash \partial_H(p \cdot q) = \partial_H(p) \cdot \partial_H(q)$.
  - (b) $(\text{TSP} + \text{EI})(A) \vdash \epsilon_I(p \cdot q) = \epsilon_I(p) \cdot \epsilon_I(q)$.

- 6.7.7 发展理论 (TSP + RN(A)，即带有重命名的 TSP，也就是通过将顺序组成算子和表 6.1 的公理扩展 (BSP + RN(A) 而得到的等式理论。证明消去性和保守性结果，并给出一个证明健全性和基础完备性的项模型。

## 6.8 参考文献说明

取等式理论 TSP(A)，将进程 a.1 替换为常数 a，随后删除动作前缀和常数 0 和 1，得到 (Bergstra & Klop, 1984a) 的理论 BPA(A)。本处理来自 (Baeten, 2003)，其又基于 (Koymans & Vrancken, 1985; Vrancken, 1997)。理论 TSP(A) 的项推导系统源自 (Baeten & Van Glabbeek, 1987)。

第 6.5 节基于 (Bergstra et al., 2001)。更多工作可见 (Baeten et al., 2007)。

一个练习中的栈规范在此是新的。练习 6.6.3 中三个方程的栈规范源自 (Koymans & Vrancken, 1985)。练习 6.6.4 中给出的（较早的）|D| + 2 个方程的规范（其中 D 是数据集）来自 (Bergstra & Klop, 1986a）。由于空栈的终止选项，一个方程的规范是可能的。(Koymans & Vrancken, 1985) 和 (Bergstra & Klop, 1986a) 的规范没有这样的初始终止选项，而本章中给出的规范已调整为包含此终止选项。

第 6.7 节基于 (Baeten & Bergstra, 1988)。重命名算子出现在大多数并发理论中，参见例如 (Milner, 1980; Hoare, 1985)。封装及符号 $\partial_H$ 源自 (Bergstra & Klop, 1984a)。关于跳过，参见 (Baeten & Weijland, 1990)。




# 并行与通信进程

## 7.1 交错

迄今为止，重点一直放在顺序进程上：动作可以被执行，或者可以探索替代方案，起始于单一控制点。在本章中，迈出了对待并行或分布式系统的一步：允许活动并行存在。仅仅允许不同组件的独立活动是不够的。对并行活动的真正处理还需要描述并行活动之间的交互。

假设有两个顺序进程 x 和 y，它们可以独立地执行动作并选择替代方案。合并算子 || 表示并行组成。因此，x 和 y 的并行组成表示为 x || y。为了说明并行组成代数处理背后的直觉，考虑一个观察过程 x || y 的外部观察者 O。可以对动作的执行进行观察。假设这些观察是瞬时的。那么，可以看出 x 的动作和 y 的动作的观察将在时间上被合并或交错。

考虑示例 a || b || 0。这个过程涉及执行两个动作，每个组件各一个。观察者 O 可能先看到 a 的执行，然后看到 b 的执行。之后，不可能再有进一步的活动。另一方面，观察者 O 可能先看到 b 的执行，然后看到 a 的执行，接着是无动作。最后，观察者可能同时观察到两个动作。

同时观察两个动作保留用于两个进程之间的交互，即，进程通过同步实现交互；两个进程之间交互的发生是匹配动作同时执行的结果。通过谨慎选择原子动作，可以通过同步实现通信，即，消息可以从一个进程传递到另一个进程。

回到简单示例，假设通过 \(a\) 和 \(b\) 的同时执行来实现交互，并用 \(c\) 表示。总结上述讨论，\(a.0 \| b.0\) 的执行有三种可能性：先 \(a\) 后 \(b\)，先 \(b\) 后 \(a\)，或者 \(c\)（表示 \(a\) 和 \(b\) 一起）。用方程表示，可以如下说明。合并算子 \(\|\) 的优先级高于选择，低于动作前缀。

\(a.0 \| b.0 = a.b.0 + b.a.0 + c.0.\)

文献中将所描述的并行组成方法称为 *任意交错* 或 *洗牌*。请注意，动作执行的 *观察* 是交错的，不一定是动作本身。因此，动作本身可以有持续时间（在实践中也会有持续时间）。当第二个动作开始时，第一个动作不一定已经完成。如果需要，可以通过允许观察动作的开始和结束，来明确动作可以在时间上重叠：

\(begin_a.end_a.0 \| begin_b.end_b.0,\)

该过程的一个可能执行序列是 \(begin_a.begin_b.end_a.end_b.0\)。

本章将交错合并算子加入前几章的 BSP 和 TSP 理论，介绍了通信并行进程的等式理论及其底层模型。

### 7.2 运行视角

在转向等式理论之前，首先从运行角度研究并行处理和通信，以提供对所涉及的一些方面的洞察。

考虑不带交互或通信的并行处理，基本思想是并行组成中的一个组件可以独立于其他组件自行执行动作。这可以通过以下推导规则以直截了当的方式描述（如在项推导系统的上下文中定义），其中 \(x, x', y,\) 和 \(y'\) 是任意进程项，\(a\) 是一个动作：

\(\frac{x \xrightarrow{a} x'}{x \| y \xrightarrow{a} x' \| y}\) 和 \(\frac{y \xrightarrow{a} y'}{x \| y \xrightarrow{a} x \| y'}.\)

交互更为复杂。如前所述，交互是某种意义上匹配的动作的同时执行。在前一节中已经给出了通过同步进行通信的示例，其中动作 \(a\) 和 \(b\) 的同步执行导致了动作 \(c\)。更具体地，可以考虑一个可以执行 \(send\) 动作的进程，它与另一个可以执行 \(receive\) 动作的进程并行执行。如果假设这些动作匹配，那么这两个动作的同时执行可以定义为导致一个 \(communicate\) 动作，从而实现并行进程之间的通信。

由匹配动作的同时执行产生的通信是 \(synchronous\) 的，与异步通信相对，异步通信中消息可能在某个时间点发送，在另一个较晚的时间点接收。同步通信是本书中通信的基本形式。异步通信可以通过显式指定缓冲区或通信通道来实现。

在基本同步通信中，每个通信都有两个部分。可以通过 \(communication\) 函数 \(\gamma\) 指定可能通信的动作，它接受一对通信动作并返回通信的结果，结果也是一个动作。假设原子动作 \(communicate(5)\) 表示数据值 5 的通信。直观地，当通信可靠时，这个通信动作应该是 \(send(5)\) 动作和 \(receive(5)\) 动作的同步执行的结果；也就是说，接收到的数据值应该与发送的值匹配。这可以定义如下：

\(\gamma(send(5), receive(5)) = communicate(5).\)

如果两个动作不通信，例如，继续上述示例，当发送和接收的值不匹配时，它们的通信未定义。例如，

\(\gamma(send(5), receive(6))\) 未定义。

并非每个函数都是有意义的通信函数。例如，通常期望 \(\gamma(send(5), receive(5))\) 和 \(\gamma(receive(5), send(5))\) 给出相同的结果。这些想法导致了通信函数的以下定义。

### 定义 7.2.1（通信函数）

一如既往，集合 \(A\) 是原子动作的集合。\(A\) 上的 \(communication\) 函数是一个偏二元函数 \(\gamma : A \times A \rightarrow A\)，满足以下条件：

- (i) 对于所有 \(a, b \in A\)：\(\gamma(a, b) = \gamma(b, a)\)，即，通信满足交换律；
- (ii) 对于所有 \(a, b, c \in A\)：\(\gamma(\gamma(a, b), c) = \gamma(a, \gamma(b, c))\)，即，通信满足结合律。

请注意，如上述偏函数的方程意味着方程的一边有定义当且仅当另一边有定义。如果对于某些 \(a, b \in A\)，\(\gamma(a, b)\) 未定义，则说 \(a\) 和 \(b\) 不通信。一个动作 \(c \in A\)，如果对于某些 \(a, b\) 满足 \(c = \gamma(a, b)\)，则称为通信动作。通信 \(\gamma(a, b)\) 称为二元通信。

通信函数原则上指定两个动作之间的通信，即二元通信。这样的通信的结果本身可以被允许与其他动作通信，这意味着可以指定超过两个动作之间的通信。通信函数定义中的结合性属性意味着这样的通信的结果总是相同的，与动作对之间的二元通信的解决顺序无关。事实上，从交换律和结合性要求可以得出，可以简化像 \(\gamma(a, \gamma(\gamma(b, c), d))\) 这样的表达式，直接写成 \(\gamma(a, b, c, d)\)。

在引入通信函数概念后，并行组成中两个组件之间的交互可以通过以下推导规则描述，其中 \(x, x', y,\) 和 \(y'\) 是任意进程项，\(\gamma\) 是通信函数，\(a, b,\) 和 \(c\) 是动作：

\(\frac{x \xrightarrow{a} x' \quad y \xrightarrow{b} y' \quad \gamma(a, b) = c}{x \parallel y \xrightarrow{c} x' \parallel y'}\)

有时，希望表达通信受到限制。例如，可能只有二元通信，即仅涉及两个动作的通信是可能的。动作 \(\gamma(a, b, c)\) 涉及三个动作，因此被称为 *三元通信*。它是所谓高阶通信的一个示例。在许多应用中，高阶通信不可能，只发生二元通信。这被称为 *握手*，可以如下表示。

### 定义 7.2.2（握手通信）

设 \(\gamma : A \times A \to A\) 是一个通信函数。如果对于所有 \(a, b, c \in A\)，\(\gamma(a, b, c)\) 未定义，则 \(\gamma\) 被称为 *握手通信函数*。

在某些应用中，组件之间根本没有通信。在这种情况下，没有两个原子动作 \(a, b \in A\) 通信，即，对于所有 \(a, b \in A\)，\(\gamma(a, b)\) 未定义。这通过为 \(\gamma\) 写入 \(\emptyset\) 来表示，从而将 \(\gamma\) 的特征描述为集合 \(\{(a, b, c) \in A^3 \mid \gamma(a, b) = c\}\)。

这两个示例说明通信函数的概念相当灵活。当



将允许的通信功能限制在定义7.2.1之外，如上述两个示例所示。请注意，然而，通信的推导规则在\(\gamma = \emptyset\)时不允许推导任何通信动作，因此在这种情况下是多余的，这是预期的结果。

最后，有必要考虑终止。假设某个并行组成\(x \parallel y\)，其中\(x\)和\(y\)为进程项。当\(x\)和\(y\)都能够终止时，可以观察到组成的成功终止。如果一个组件仍需执行动作，或无法成功终止，那么组合进程无法终止，例如，无法将控制权传递给\(x \mid y\)之后的进程（按顺序组成）。这可以用以下推导规则捕获，其中\(x\)和\(y\)为任意进程项：

```
x↓   y↓
-------
x || y↓
```

下一节将介绍一个简单示例，说明本章迄今所引入的概念。第7.4节随后将发展通信进程的基本等价理论。

## Exercises

- 7.2.1 基于本节给出的直觉，尝试推理以下哪些等式是正确。假设不存在通信，即\(\gamma = \emptyset\)。
  - (a) \(a.1 \parallel b.1 = a.b.1 + b.a.1\)。
  - (b) \(a.b.1 \parallel c.1 = a.b.c.1 + a.c.b.1 + c.a.b.1\)。
  - (c) \(a.b.1 \parallel c.1 = a.(b.c.1 + c.b.1) + c.a.b.1\)。
  - (d) \((a.1 + b.1) \parallel c.1 = a.c.1 + b.c.1 + c.(a.1 + b.1)\)。
  - (e) \(a.1 \parallel 0 = a.0\)。
  - (f) \(a.1 \parallel 0 = a.1\)。

- 7.2.2 正式描述仅允许二元和三元通信，而不允许更高阶通信的情况。

- 7.2.3 是否可以描述仅允许三元通信，而不允许二元通信的情况？

## 7.3 标准通信

许多通信示例涉及端口处的数据传输。拥有所谓标准通信的标准化表示法证明是有用的。

假设有若干位置，它们通过端口或信道互连。图7.1给出了一个示例。示例中的系统具有位置A、B和C以及端口ia、ab、ac和co。位置对应于进程（由闭项或受保护的递归规范表示）。标准通信仅允许二元通信，即假设握手。连接两个位置的端口称为内部端口，仅连接一个位置的端口称为外部端口。外部端口可用于进程系统与其环境之间的通信。在图7.1的示例中，端口ab和ac是内部端口，而ia和co是外部端口。像图7.1中那样的系统的通信方面可以通过以下定义来捕获。

## 定义7.3.1（标准通信）

令D为数据元素集合；令P为端口名称集合。假设，对于P中的每个端口p和D中的每个数据元素d，动作集合A中存在以下原子动作：

- p!d（在端口p发送数据元素d）；
- p?d（在p接收d）；
- p#d（在p通信d）。

标准通信函数$\gamma_S : A \times A \rightarrow A$由以下方程给出：

$\gamma_S(p!d, p?d) = \gamma_S(p?d, p!d) = p\#d$，对任何$p \in P$和$d \in D$成立；$\gamma_S$在其他情况下未定义。

![](img/619ff34883e27f18a1edbc94b2635249_217_0.png)

图7.1. 通信进程网络。

再次考虑图7.1的示例。使用定义7.3.1中预定义的动作，进程A可以由项$ia?d.(ab!d.1 \parallel ac!d.1)$指定，其中d为某个数据元素。进程B和C可以分别定义为$ab?d.1$和$ac?d.co!d.1$。

图7.1的系统整体可以描述为所涉及进程的并行组成：

```
ia?d.(ab!d.1 || ac!d.1) || ab?d.1 || ac?d.co!d.1.
```

按照前几节讨论的合并算子及其操作描述的直觉，这个并行组成允许组成进程的动作进行任意交错，包括同步进程的通信动作。然而，通信并未被强制执行。可能希望强制执行内部端口ab和ac上的通信。这可以通过使用第6.7节的封装算子来实现，通过阻塞这些内部端口上的孤立发送和接收动作，参见练习7.3.1：

```
\partial_{\{p,d\},p'\|d\|p\in\{ab,ac\},d\in D} (ia?d.(ab!d.1 \parallel ac!d.1) \parallel ab?d.1 \parallel ac?d.co!d.1).
```

## Exercises

- 7.3.1 假设系统的完整执行序列是系统可以执行并导致成功终止的一系列动作。在不假设强制执行任何形式通信的情况下，提供本节讨论的示例系统的三个完整执行序列。在假设强制执行内部端口ab和ac上的通信时，提供一个完整执行序列。

- 7.3.2 使用定义7.3.1（标准通信）中的动作，为具有输入端口i和输出端口o的栈提供一个递归规范。

## 7.4 进程理论BCP

提出一组完全捕捉前几节中通信并行进程直觉的公理并非易事。事实上，Moller在(Moller, 1989)中证明不存在有限直接公理化。这意味着在第4.4节的基本理论BSP(A)的签名中，仅扩展合并算子的标准项模型（基于从第7.2节推导规则获得的双相似性）不存在有限地完全公理化。尽管如此，为了给出有限公理化，需要以辅助算子的形式采用一种技巧。

首先，考虑第7.2节给出的四条推导规则。第一条规则指出x || y可以通过执行来自x的一步来开始，第二条规则指出x || y可以通过执行来自y的一步来开始。最后两条规则涉及联合活动。要么x和y执行交互，要么它们在终止时结合。

因此，可以看出并行组成被分解为三种替代方案，即第一步来自x的部分、第一步来自y的部分以及x和y一起执行的部分。引入了两个新算子来表达这些选项：x || y表示x和y的并行组成，限制第一步来自x；x | y表示x和y以联合动作开始的并行组成。使用这种所谓的左合并算子||和通信合并算子|，并行组成的替代方案可以如下表示。假设||和|与||具有相同的绑定优先级，即它们比选择结合得更紧，比动作前缀结合得更松。

x || y = x ||| y + y ||| x + x | y.

这里隐含地假设算子||和|是交换的，因此组件呈现的顺序无关紧要。使用上述等式，公理化||算子的问题被替换为公理化||和|算子的问题。令人惊讶的是，后者问题相对简单。

首先，考虑左合并算子。遵循左参数结构的情况分析提供了所需的公理。设x、y、z为进程，a ∈ A为一个动作。

首先，前缀算子的情况并不困难：

a.x || y = a.(x || y).

换句话说，在进程a.x和y的并行组成中，如果第一步来自a.x，那么这一步必须是a。剩下的是x和y的并行组成（无限制）。

其次，选择组成也很简单。

(x + y) || z = x || z + y || z.

关键是要注意，两边的选择时刻相同：选择由第一个动作的执行做出。这与||算子的情况形成对比，其中(x + y) || z不等于x || z + y || z，因为第一步可能来自z，这意味着(x + y) || z左参数中的选择尚未决定，而x || z + y || z中的选择已决定。

最后，剩下的是左合并相对于终止常数0和1的行为。并行组成的终止行为被编码到通信合并算子中，因为终止和通信都需要某种形式的同步，这意味着它们自然地结合在一起。因此，左合并无需关心终止行为。以下公理遵循这样的直觉：一个（成功或



未成功终止的)进程无法执行步骤，这意味着这些常量作为左合并的左操作数会导致无动作。

0 || x = 0 and 1 || x = 0.

接下来，考虑通信合并算子。遵循通信合并两个参数结构的情况分析得出了公理。设 x, y, z 为进程，a, b, c ∈ A 为动作。

由于通信合并涉及双方的活动，它对选择具有分配律：

(x + y) | z = x | z + y | z and x | (y + z) = x | y + x | z.

显然，通信合并一侧的无动作常量 0 不允许任何联合活动：

0 | x = 0 and x | 0 = 0.

剩下的情况是双方都是动作前缀项或空进程 1。成功终止，即通信合并双方都是 1，很简单：

1 | 1 = 1.

如果双方都是动作前缀，结果基于通信函数 γ。如果 γ 对涉及的动作有定义，则通信进程可以实际执行定义的通信动作，然后作为通信合并两个操作数剩余行为的不受约束的并行组合继续；如果 γ 未定义，则通信进程根本无法执行任何动作。

- a.x | b.y = c.(x || y) if γ(a, b) = c
- a.x | b.y = 0 if γ(a, b) is not defined.

最后，将动作前缀与空进程结合的通信合并表达式会导致无动作，因为联合动作和同步成功终止都不可能：

a.x | 1 = 0 and 1 | a.x = 0.

请注意，下面呈现的公理系统包含一个规定通信合并交换律的公理。这可以节省通信合并算子所需的公理数量。从上面讨论的三种具有对称公理的情况来看，每种情况只需要一个公理。假设通信合并的交换律不会影响下面理论中可对封闭项推导出的等式。然而，它确实允许推导出开放项之间的等式，这些等式在没有该公理（以及包含上述三种对称情况的全部六个公理）的理论中无法推导。

进程理论 BCP（即基本通信进程理论）的正式定义见表 7.1。它扩展了表 6.8 中的理论 (BSP + DH)(A)。因此，该理论包含封装算子，因为该算子在描述进程间通信时是必不可少的，如第 7.3 节的示例所示。与之前一样，该理论以动作集 A 为参数。除此之外，它还以通信函数 γ : A × A → A 作为第二个参数，该函数满足定义 7.2.1（通信函数）的条件。进程理论 BCP(A, γ) 的签名扩展了进程理论 (BSP + DH)(A) 的签名，增加了合并算子 ||、左合并算子 | 和通信合并算子 |。这三个新算子的优先级高于选择但低于动作前缀。BCP(A, γ) 的公理是表 7.1 中的公理加到表 6.8 中理论 (BSP + DH)(A) 的公理之上。请注意，公理 LM3 和 CM4–6 实际上是公理模式：对于其中出现的每个原子动作 a, b, c ∈ A 的组合，都有这样的一个公理。

__BCP(A, γ)__
(BSP + DH)(A):
binary: || ... | ... | ... :
x, y, z:

| 公理 | 名称 |
|-------|------|
| x || y = y || x | SC1 |
| 0 || x = 0 | LM1 |
| 1 || x = x | LM2 |
| x || 1 = x | SC2 |
| a.x || y = a.(x || y) | LM3 |
| 1 | x = 1 | SC3 |
| (x + y) || z = x || z + y || z | LM4 |
| 0 | x = 0 | CM1 |
| (x || y) || z = x || (y || z) | SC4 |
| (x + y) | z = x | z + y | z | CM2 |
| (x || y) | z = x | (y || z) | SC5 |
| 1 | 1 = 1 | CM3 |
| (x || y) || z = x || (y || z) | SC6 |
| a.x | 1 = 0 | CM4 |
| (x || y) || z = x || (y || z) | SC7 |
| a.x | b.y = c.(x || y) if γ(a, b) = c | CM5 |
| a.x | b.y = 0 if γ(a, b) is not defined | CM6 |

表 7.1. 进程理论 BCP(A, γ)（其中 a, b, c ∈ A）。

BCP(A, γ) 的公理 M、LM1–4 和 CM1–6 已在上面讨论过。它们用于将涉及并行组合算子的每个封闭项重写为封闭的 BSP(A)-项（参见下面的消除定理）。除了这些公理之外，理论 BCP(A, γ) 还包含七个表示并行组合属性的附加公理，即所谓的标准并发公理。这些属性通常很方便。

合并算子的交换律和结合律，以及 1 是单位元这一事实，是最重要的属性。合并的交换律源自 SC1 和选择算子的交换律（参见练习 7.4.3）。结合律作为公理 SC4 假定。1 是单位元这一事实由 SC2 说明。SC3 表明，与空进程的通信要么导致无动作，要么导致成功终止，且不可能执行任何动作，参见命题 7.4.2（与空进程的通信，如下）。该公理说明通信合并用于捕获并行组合的终止选项。标准并发的其他公理是涉及左合并和通信合并算子的 SC4 变体。

## 示例 7.4.1（通信）

考虑一个有两名运动员 Alice 和 Bob 的接力赛。首先，Alice 跑一段距离，然后她将接力棒传给 Bob。Bob 首先接过接力棒，然后再跑一段。执行的进程可以通过封闭的 BCP(A, γ)-项给出，如下：

```
A = run.a.give.1 and B = take.run.b.1
```

唯一定义的通信是 γ(give, take) = pass（当然还有其交换变体）。应用 BCP(A, γ) 的公理得出以下结果：

```
BCP(A, γ)|-
A || B = run.a.(give.take.run.b.1 + pass.run.b.1
+ take.(give.run.b.1 + run.b.give.1)
take. (run.b.run.a.give.1
+ run.a.(give.run.b.1 + run.b.give.1)
).
```

显然，该项中出现许多不需要的动作序列，其中通信动作的'半部分'自行出现。可以通过封装算子强制执行通信，如第 7.3 节已经说明。

定义 H = {give, take}，可以证明
BCP(A, γ) \Downarrow_H (A || B) = run.a.pass.run.b.1。

因此，通过阻塞通信动作的独立组件，只有成功的通信保留下来。封装算子的这种用法实际上解释了它的名称：该算子防止其作用域内的动作与作用域外的动作进行通信。

BCP(A, γ) 的公理 SC3 可能需要一些澄清。回顾练习 4.2.3 中引入的和项概念。对于任何进程项 x，可以推导出：BCP(A, γ) |- x = x || 1 = x || 1 + 1 || x + x || 1 = x || 1 +

1 | x。换句话说，任何进程 x 都分解为两部分，即 x || 1（即 x 中除可能出现的 1 和项外的所有部分，参见公理 LM1–4，特别是 LM2）和 1 | x（捕获可能出现的 1 和项）。因此，1 | x 要么等于 1（如果 x 有一个 1 和项），要么等于 0（否则）。这就是公理 SC3 所表达的内容：1 | x 是 1 的一个和项，因此它要么是 1，要么是 0。正式地，可以推导出以下内容。

## 命题 7.4.2（与空进程的通信）对于任何项 x，如果 BCP(A, γ) ⊢ x = x + 1，则 BCP(A, γ) ⊢ 1 | x = 1；如果 BCP(A, γ) ⊢ x = x || 1，则 BCP(A, γ) ⊢ 1 | x = 0。

证明 这两个属性可以通过简单的等式推理来证明，参见练习 7.4.5。

因此，当进程包含一个 1 和项时，可以从 BCP(A, γ) 的公理中推导出 BCP(A, γ) ⊢ 1 | x = 1。然而，如果 x 没有 1 和项，则 1 | x 等于 0 这一一般结果，对于一般的开放 BCP(A, γ)-项无法从 BCP(A, γ) 的公理中推导出来。只能推导出上述条件属性（命题 7.4.2 中的第二个属性）及其对守护项的一个实例（参见第 7.6 节中涵盖递归的命题 7.6.3）。

下一个定理表明，新引入的算子可以从封闭的 BCP(A, γ)-项中消除。这意味着引入并行组合并不会增加表达能力；可以像在理论 BSP(A) 中一样指定同一组进程，但方式更多样，通常更直观、更紧凑。事实上，将 BCP(A, γ)-项重写为等价的 BSP(A)-项时，项中的符号数量可能会呈指数增长，参见练习 7.4.11。

## 定理 7.4.3（消除）对于任何封闭的 BCP(A, γ)-项 p，都存在一个封闭的 BSP(A)-项 q，使得 BCP(A, γ) ⊢ p = q。

证明 表 7.1 中的公理 M、LM1–4 和 CM1–6 可以从左到右排序为一个项重写系统。有必要添加与 CM1、CM2 和 CM4 对应的重写规则，其中通信合并的参数被交换。由于公理 SC1，这是无害的。此外，还需要添加与封装公理（参见表 6.8）对应的重写规则。然后，此证明遵循与早期消除定理证明相同的模式。详情留作练习 7.4.6。

BCP(A, γ) 的标准并发公理 SC1 到 SC7 如下


并行过程理论的基本公理，它们无法从其他公理推导出来。但是，除了 SC1 之外，它们可以对所有封闭项推导。（如果将 CM1、CM2 和 CM4 的对应项添加到理论中，如定理 7.4.3 的证明所示，那么也可以对封闭项推导 SC1。）

## 定理 7.4.4（标准并发）

对于封闭的 BCP(A, $\gamma$)-项，标准并发公理 SC2–7 可从 BCP(A, $\gamma$) 的其他公理推导出来。

证明 对于公理 SC2 的性质，通过结构归纳法证明。

根据定理 7.4.3（消去），假设 p 是封闭的 BSP(A)-项。

- (i) 假设 p == 0。因此，BCP(A, $\gamma$) $\vdash p || 1 = 0 || 1 = 1 || 0 + 0 || 1 = 0 + 0 = 0 = p$。

- (ii) 假设 p == 1。BCP(A, $\gamma$) $\vdash p || 1 = 1 || 1 + 1 || 1 + 1 || 1 = 0 + 0 + 1 = 1 = p$。

- (iii) 假设 p == a.q，其中动作 a $\in$ A 且 q 为封闭的 BSP(A)-项。则 BCP(A, $\gamma$) $\vdash p || 1 = a.q || 1 + 1 || a.q + a.q || 1 = a.(q || 1) + 0 + 0 = a.q = p$。

- (iv) 假设 p == p1 + p2，其中 p1 和 p2 为封闭的 BSP(A)-项。则 BCP(A, $\gamma$) $\vdash p || 1 = p1 || 1 + p2 || 1 = p1 || 1 + p2 || 1 + 0 + p1 || 1 + p2 || 1 = p1 || 1 + p2 || 1 + 1 || p1 || 1 + 1 || p2 || 1 + p2 || 1 = p1 || 1 + p2 || 1 = p1 + p2 = p$。

公理 SC3 的证明同样直接。再次假设 p 是封闭的 BSP(A)-项。

- (i) 假设 p == 0。因此，BCP(A, $\gamma$) $\vdash 1 || p + 1 || 1 = 1 || 0 + 1 || 1 + 0 = 1 = 1$。

- (ii) 假设 p == 1。BCP(A, $\gamma$) $\vdash 1 || p + 1 || 1 = 1 || 1 + 1 || 1 = 1 + 1 = 1$。

- (iii) 假设 p == a.q，其中动作 a $\in$ A 且 q 为封闭的 BSP(A)-项。BCP(A, $\gamma$) $\vdash 1 || p + 1 || 1 = a.q || 1 + a.q || 1 + 1 || 1 = 0 + 1 = 1$。

- (iv) 假设 p == p1 + p2，其中 p1 和 p2 为封闭的 BSP(A)-项。则 BCP(A, $\gamma$) $\vdash 1 || p + 1 || 1 = (p1 + p2) + 1 || p1 + 1 || p2 + 1 = 1 || p1 + 1 || 1 + p2 + 1 = 1 + 1 = 1$。

对于其他四个公理，该定理通过对封闭 BCP(A, $\gamma$)-项 p、q 和 r 中符号总数的自然归纳法同时证明。假设符号总数为 k。根据定理 7.4.3（消去），再次假设 p、q 和 r 是 BSP(A)-项。证明的基例，即符号数为三且因此所有三个项均为 1 或 0 的情况，留给读者。在归纳步骤中，可以假设所有四个等式对包含总共少于 k 个符号的所有封闭项三元组成立，其中 k 为某个自然数。由于 p 是封闭的 BSP(A)-项，根据命题 5.5.25（HNF 属性），可以假设 p 可以写成如下形式：

\(p \equiv \sum_{i<n} a_i.p_i (+1)\),

对于某个自然数 n >= 0、原子动作 a_i 和比 p 符号更少的封闭项 p_i，以及一个可能存在也可能不存在的 1 加数项。对于公理 SC6，考虑以下推导，在第五步使用归纳法（关于公理 SC4）：

BCP(A, $\gamma$) $\vdash (p || q) || r = (((\sum_{i<n} a_i.p_i (+1)) || q) || r
= ((\sum_{i<n} a_i.p_i || q (+1) || q) || r
= (\sum_{i<n} a_i.(p_i || q) || r
= \sum_{i<n} a_i.((p_i || q) || r)
= \sum_{i<n} a_i.(p_i || (q || r))
= \sum_{i<n} a_i.p_i || (q || r)
= (\sum_{i<n} a_i.p_i || (q || r))(+1 || (q || r))
= (\sum_{i<n} a_i.p_i (+1)) || (q || r)
= p || (q || r).

对于公理 SC7，除了 p 之外，q 也以求和符号表示：

\(q \equiv \sum_{j<m} b_j.q_j (+1)。

对于自然数 m >= 0、动作 b_j $\in$ A 和更简单的封闭项 q_j。以下推导在第六步使用归纳假设。请注意，通信合并只有在其两个参数都有终止选项时才具有终止选项（一个 1 加数项）。因此，在推导的倒数第二步中，可以添加可选的 1 加数项，因为通信合并运算符的结果右参数由于左合并运算符的出现而没有终止选项。

BCP(A, $\gamma$) $\vdash (p || q) || r =
= ((\sum_{i<n} a_i.p_i (+1)) | (\sum_{j<m} b_j.q_j (+1))) || r

```
= \left( \sum_{i<n} \sum_{j<m} a_i.p_i \mid b_j.q_j \right) || r (+1 || r)
= \left( \sum_{i,j \text{ with } \gamma(a_i,b_j) \text{ defined}} \gamma(a_i,b_j).(p_i || q_j) \right) || r
= \sum_{i,j \text{ with } \gamma(a_i,b_j) \text{ defined}} \gamma(a_i,b_j).(p_i || q_j) || r
= \sum_{i,j \text{ with } \gamma(a_i,b_j) \text{ defined}} \gamma(a_i,b_j).((p_i || q_j) || r)
= \sum_{i,j \text{ with } \gamma(a_i,b_j) \text{ defined}} \gamma(a_i,b_j).(p_i || (q_j || r))
= \left( \sum_{i<n} a_i.p_i \right) || \left( \sum_{j<m} b_j.q_j || r \right)
= \left( \sum_{i<n} a_i.p_i (+1) \right) || \left( \sum_{j<m} (b_j.q_j (+1)) || r \right)
= \sum_{i} a_i.p_i (+1) || r
```

对于公理 SC5，所有三个项都以求和符号表示，因此除了之前的假设之外，

```
r \equiv \sum_{k<l} c_k.r_k (+1)
```

对于自然数 l >= 0、c_k in A 和更简单的封闭项 r_k。请注意，形式为 (p | q) | r 和 p | (q | r) 的项只有在 p、q 和 r 三者都包含 1 加数项时才包含 1 加数项。以下推导在第四步使用归纳假设和通信函数的结合律。

```
BCP(A, \gamma) \vdash (p | q) | r
= \left( \sum_{i<n} a_i.p_i (+1) | \sum_{j<m} b_j.q_j (+1) \right) | r
= \left( \sum_{i,j \text{ with } \gamma(a_i,b_j) \text{ defined}} \gamma(a_i,b_j).(p_i || q_j) (+1) \right) | r
= \sum_{i,j,k \text{ with } \gamma(a_i,b_j,c_k) \text{ defined}} \gamma(\gamma(a_i,b_j),c_k).((p_i || q_j) || r_k) (+1)
= \sum_{i,j,k \text{ with } \gamma(a_i,b_j,c_k) \text{ defined}} \gamma(a_i, \gamma(b_j,c_k)).(p_i || (q_j || r_k)) (+1)
= \left( \sum_{i} a_i.p_i (+1) \right) | \left( \sum_{j,k \text{ with } \gamma(b_j,c_k) \text{ defined}} \gamma(b_j,c_k).(q_j || r_k) (+1) \right)
= p | q | r
```

因此，SC5-7 对于所有封闭项三元组（符号总数为 k）均已证明。这一事实现在用于以下推导，证明 SC4 对于所有封闭项三元组（符号总数为 k）成立：

```
BCP(A, \gamma) \vdash (p || q) || r
= (p || q) || r + r || (p || q) + (p || q) || r
= (p || q || q || p || q) || r + r || (p || q) + r || (p || q)
= (p || q) || r + q || (p || p) || r + r || (p || q) + r || (p || q)
+ r || (p || q) + r || (q || p) + r || (p || q)
= p || (q || r) + q || ((p || r) + p || (q || r)) + r || (q || p)
+ (r || p) || q + r || (q || p) + p || (q || r)
= p || (q || r) + q || ((r || p) + p || (q || r)) + r || (q || p)
+ (r || p) || q + r || (q || p) + p || (q || r)
= p || (q || r) + (q || r) || p + p || (q || r) + (q || r) || p
+ r || (p || q) || q + r || (p || p) || p + r || (q || r)
= p || (q || r) + (q || r) || p + p || (q || r) + (q || r) || p
+ r || (p || q) || q + r || (q || p) || p + p || (q || r)
= p || (q || r) + (q || r) || p + p || (q || r)
= p || (q || r).
```

归纳法随后证明了该定理对所有封闭 BCP(A, $\gamma$)-项的 SC4-7 成立。□

由于公理 SC4，在 x || y || z 等表达式中无需编写括号。因此，引入了广义并行组成的记号，类似于记号 5.5.19（广义选择）。考虑公理 SC2，空进程项集合的并行组成结果为空过程。

## 记号 7.4.5（广义合并）

令 I \subset N 为自然数的某个有限索引集，j \in N \setminus I 为不在 I 中的新索引，且对于所有 i \in I \cup {j}，t_i 为包含合并运算符 || 的某个进程理论中的任意项。

```
||_{i \in \emptyset} t_i \equiv 1 and ||_{i \in I \cup \{j\}} t_i \equiv t_j ||_{i \in I} t_i.
```

同样，基于公理 SC5，可以引入通信合并的广义记号，重要的是要注意通信合并没有单位元（这意味着该记号不能定义在空索引集上）。

## 记号 7.4.6（广义通信合并）

令 I \subset N 为自然数的某个有限非空索引集，j \in N \setminus I 为不在 I 中的新索引，且对于所有 i \in I \cup {j}，t_i 为包含通信合并运算符 | 的某个进程理论中的任意项。

```
|_{i \in \{j\}} t_i \equiv t_j and |_{i \in I \cup \{j\}} t_i \equiv t_j |_{i \in I} t_i.
```

使用这些记号，可以制定以下展开定理。




该定理是分解若干进程并行组成的主要工具，并在余下部分中经常被使用。

### 定理 7.4.7（扩展定理）
令 \( I \subset \mathbf{N} \) 为自然数的某个有限非空索引集合，且对所有 \( i \in I \)，\( t_i \) 为任意 BCP\((A, \gamma)\)-项。

```
\(\text{BCP}(A, \gamma) \vdash \|_{i \in I} t_i = \sum_{\emptyset \neq J \subset I} (\|_{i \in J} t_i) \| (\|_{i \in I \setminus J} t_i) + |_{i \in I} t_i.\)
```

证明 证明通过对索引集 \( I \) 的基数进行归纳。在基数为 1 的基本情形中，假设索引集为单元素集 \(\{0\}\)，该定理归结为平凡的等式：\(\text{BCP}(A, \gamma) \vdash t_0 = t_0 \| 1 = t_0 = 0 + t_0\)。对于归纳步骤，假设该定理对所有基数为 \( k \)（其中 \( k \ge 1 \)）的索引集已被证明，并假设基数为 \( k+1 \) 的索引集 \( I \) 等于 \( K \cup \{k\} \)，其中 \( K = \{0, 1, \dots, k-1\} \)。下列推导在第三步中归纳地应用了扩展。第四步之后表达式中的前四个加数分别对应于索引集合（1）是 \( K \) 的非空真子集，（2）等于 \( K \)，（3）等于单元素集 \(\{k\}\)，以及（4）包含索引 \( k \) 和 \( K \) 的某个非空真子集的情况。合起来，这四种情况覆盖了 \( I (= K \cup \{k\}) \) 的所有非空真子集。这些观察澄清了推导的最后两步。

```
\(\text{BCP}(A, \gamma) \vdash\)
\(\|_{i \in I} t_i = (\|_{i \in K} t_i) \| t_k\)
\(= (\|_{i \in K} t_i) \| t_k + t_k \| (\|_{i \in K} t_i) + (\|_{i \in K} t_i) | t_k\)
\(= \left( \sum_{\emptyset \neq J \subset K} (\|_{i \in J} t_i) \| (\|_{i \in K \setminus J} t_i) + |_{i \in K} t_i \right) \| t_k\)
\(+ t_k \| (\|_{i \in K} t_i)\)
\(+ \left( \sum_{\emptyset \neq J \subset K} (\|_{i \in J} t_i) \| (\|_{i \in K \setminus J} t_i) + |_{i \in K} t_i \right) | t_k\)
\(= \sum_{\emptyset \neq J \subset K} (\|_{i \in J} t_i) \| ((\|_{i \in K \setminus J} t_i) \| t_k)\)
\(+ (\|_{i \in K} t_i) \| t_k\)
\(+ t_k \| (\|_{i \in K} t_i)\)
\(+ \sum_{\emptyset \neq J \subset K} ((\|_{i \in J} t_i) \| t_k) \| (\|_{i \in K \setminus J} t_i)\)
\(+ (|_{i \in K} t_i) | t_k\)
= \sum_{\emptyset \neq J \subsetneq I} (\parallel_{j \in J} t_j) \parallel (\parallel_{i \in I \setminus J} t_i)
+ \sum_{j \in J} (\parallel_{i \in I \setminus J} t_i) \parallel (\parallel_{i \in I \setminus J} t_i)
+ \sum_{J \subsetneq K \subsetneq I} (\parallel_{j \in J} t_j) \parallel (\parallel_{i \in I \setminus K} t_i)
+ \sum_{i \in I} (\parallel_{j \in J} t_j) \parallel (\parallel_{i \in I \setminus J} t_i)
+ | t_i.
= \sum_{i \in I} (\parallel_{j \in J} t_j) \parallel (\parallel_{i \in I} t_i) + | t_i.
```

期望的结果现在通过归纳得出。

扩展定理是将并行组成重写为顺序行为的重要手段。因此，理解其含义很重要。在定理的证明中，已经指出对于大小为一的索引集，它是一个平凡的陈述。对于基数为二的索引集，扩展定理恰好归约为理论 BCP(A, \(\gamma\)) 的公理 M。对于大小为三的索引集，它可以写成如下形式：

```
BCP(A, \(\gamma\)) \(\vdash\)
x \(\parallel\) y \(\parallel\) z = x \(\parallel\) (y \(\parallel\) z) + y \(\parallel\) (x \(\parallel\) z) + z \(\parallel\) (y \(\parallel\) z)
+ (x | y) \(\parallel\) z + (x | z) \(\parallel\) y + (y | z) \(\parallel\) x
+ x | y | z.
```

换句话说，在三个进程的并行组成中，第一步是来自三个进程之一的步骤（右侧项的前三个加数），或者是三个进程中两个进程之间的通信步骤（接下来的三个加数），或者是所有进程之间的同步（最后一个加数）。

本节余下部分简要考虑了并行进程的两种特殊情况：通信缺失的情况，以及仅允许握手通信（参见定义 7.2.2（握手通信））的情况。这些特殊情况在等式理论中导致了额外的公理，以捕捉对通信的适当限制，并导出了扩展定理的专门版本。

首先，考虑进程之间没有交互的情况。这可以通过假设通信函数在任何地方都未定义来捕捉，即 \(\gamma = \emptyset\)。进程之间没有交互的并行组成通常称为自由合并。在这种情况下，理论 BCP(A, \(\gamma\)) 的公理 SC3 可以增强为自由合并公理，如表 7.2 所示。该公理指出，两个进程的同步要么导致无作为（0），要么导致成功终止（1）。因此，通信动作确实不再可能。在由此产生的等式理论中，通信合并的作用归结为捕捉并行进程的终止选项。

| (BCP + 自由合并公理)(A, θ) |
|---------------------------|
| BCP(A, θ);                |
| -                         |
| x, y:                     |
| x \| y + 1 = 1 自由合并公理 |

表 7.2. 带有自由合并的基本通信进程。

对于封闭项，自由合并公理可从等式理论 BCP(A, θ) 的公理中推导。

### 命题 7.4.8（自由合并公理）
对于封闭的 BCP(A, θ)-项 p 和 q，BCP(A, θ) ⊢ p | q + 1 = 1。

证明 练习 7.4.7。

在存在自由合并公理的情况下，定理 7.4.7 的扩展定理可以简化。所有同时包含通信合并和左合并的项都可以省略，因为它们导致无作为。扩展中对应于并行组成中所有项的通信合并的加数仅表示一个可能的终止选项，即，该加数要么是 1，要么是 0。

### 定理 7.4.9（自由合并的扩展定理）
令 I ⊂ N 为自然数的某个有限非空索引集合，且对所有 i ∈ I，ti 为任意 (BCP + FMA)(A, θ)-项。

```
(BCP + FMA)(A, θ) ⊢ ||_{i∈I} ti = Σ_{i∈I} ti || (Σ_{j∈I\{i}} tj) + ||_{i∈I} ti.
```

证明 期望的结果直接从一般扩展定理（定理 7.4.7）得出，通过观察公理 FMA 意味着对于任意项 x、y 和 z，(BCP + FMA)(A, θ) ⊢ x | (y | z) = 0（练习 7.4.8）。

所考虑的第二种特殊情况是仅存在二进制通信的情况，此前称为握手，即通信函数 γ 满足对于任何原子动作 a、b、c，γ(a, b, c) 未定义（参见定义 7.2.2（握手通信））。这种情况也可以用一个额外的公理来表述，称为握手公理，如表 7.3 所示。该公理指出，任何涉及三个（或更多）进程的通信要么导致无作为，要么导致成功终止。

| (BCP + 握手公理)(A, γ) |
|-----------------------|
| BCP(A, γ):            |
| -                     |
| x, y, z:              |
| x \| y \| z + 1 = 1 握手公理 |

表 7.3. 带有握手通信的基本通信进程（其中 \(\gamma\) 为握手通信函数）。

在假设握手通信函数的情况下，握手公理对所有封闭项均可推导。此外，得到了以下扩展定理。

### 定理 7.4.10.（扩展定理，握手通信）
令 \(I \subset \mathbf{N}\) 为自然数的某个有限非空索引集合，且对所有 \(i \in I\)，\(t_i\) 为任意 (BCP + HA)(\(A, \gamma\))-项。

```
(BCP + HA)(A, \(\gamma\)) \(\parallel_{i \in I} t_i = \sum_{i \in I} t_i \parallel (\|_{j \in I \backslash \{i\}} t_j) + \sum_{i,j \in I, i \neq j} (t_i \parallel t_j) \parallel (\|_{k \in I \backslash \{i,j\}} t_k) + |_{i \in I} t_i.\)
```

证明 该结果源自定理 7.4.7 的扩展定理，以及观察到公理 HA 意味着对于项 x、y、z 和 w，(BCP + HA)(\(A, \gamma\)) \(\vdash (x | y | z) \parallel w = 0\)。

## 练习

### 7.4.1

使用 BCP(\(A, \gamma\)) 的公理，将以下项写成不含并行和封装算子的形式（即，消除 \(\parallel\)、\(\|\) 和 \(\partial_H\)）。唯一定义的通信是 \(\gamma(a, b) = c\) 且 \(H = \{a, b\}\)。

- (a) \(a.a.1 \| b.b.1\);
- (b) \(\partial_{\{b\}}(a.a.1 \| b.b.1)\);
- (c) \((a.1 + b.1) \| (a.1 + b.1)\);
- (d) \(\partial_{\{b\}}((a.1 + b.1) \| (a.1 + b.1))\);
- (e) \(a.a.a.1 \| a.a.a.1\).

### 7.4.2

令 \(\gamma(a, b) = c\) 为唯一定义的通信，并令 \(H = \{a, b\}\)。证明 \(\partial_H(c.(a.1 + b.1) \| b.1)\) 是无死锁的，其中



a closed BCP(A, \(\gamma\))-term is deadlock free if and only if it is derivably equal to a closed BSP(A)-term without 0 occurrence. Show that \(\partial_{\eta}((c.a.1 + c.b.1) || b.1)\) does have a deadlock. This again illustrates the difference between terms like c.a.1 + c.b.1 and c.(a.1 + b.1).

- 7.4.3 Prove that BCP(A, \(\gamma\)) \(\vdash x || y = y || x\).

- 7.4.4 Prove that, for each atomic action \(a \in A\) and natural numbers \(m, n \in \mathbf{N}\), BCP(A, \(\gamma\)) \(\vdash a^{m+1} || a^{n+1} = a^{m+n+1}\), where \(a^k\) for any \(k \in \mathbf{N}\) is the k-fold action prefix of Notation 4.6.6.

- 7.4.5 Prove Proposition 7.4.2 (Communication with the empty process).

- 7.4.6 Complete the proof of Theorem 7.4.3 (Elimination).

- 7.4.7 Prove Proposition 7.4.8 (Free-Merge Axiom).

- 7.4.8 Prove that the following identities follow from (BCP + FMA)(A, \(\emptyset\)), for arbitrary terms x, y, and z:
  - (a) \((x || y) || z = 0\);
  - (b) if x = x + 1 and y = y + 1, then x || y = 1;
  - (c) if x = x || 1 or y = y || 1, then x || y = 0;
  - (d) 1 || x = 1 | x + 1 | x || y.

- 7.4.9 In (BCP + FMA)(A, \(\emptyset\)), prove the following identities for all closed terms p and q, and action a.
  - (a) \(a.p || q = 0\);
  - (b) \(1 || p = 1 || p || p\);
  - (c) \(p + p || q = p\);
  - (d) \(p || p || q = p || q\);
  - (e) \(p + p || (1 || q) + p || 0 = p + p || 0\).

- 7.4.10 Write out the proofs of Theorems 7.4.9 (Expansion theorem for free merge) and 7.4.10 (Expansion theorem for handshaking communication) in full detail.

- 7.4.11 Consider Theorem 7.4.3 (Elimination). Argue that the elimination of parallelism operators from a closed BCP(A, \(\gamma\))-term may result in a BSP(A)-term with a length that is exponential in the number of symbols of the original term. Write a computer program that implements the rewriting system used in the proof of Theorem 7.4.3. Use this program to eliminate the parallelism operators from term \(a^3 || b^3 || c^3 || c^1\), where \(d^n\) for action d and natural number n is the n-fold action prefix of Notation 4.6.6. For simplicity, assume there is no communication (take \(\gamma = \emptyset\)).

- 7.4.12 Give an axiomatization of the theory BCP(A, \(\emptyset\)) without communication-merge operator, where the termination behavior is coded into the left-merge operator.

## 7.5 The term model

In the previous section, the process theory BCP(A, \(\gamma\)), with A a set of actions and \(\gamma\) a communication function on A, has been introduced. This section considers a model of this equational theory, using a set of operational rules as in the earlier chapters. The basis is the term algebra P(BCP(A, \(\gamma\))) = (C(BCP(A, \(\gamma\))), +, ||, |, |_|, (a...)_{a∈A}, (\(\delta_H\))_{H⊆A}, 0, 1).

The term deduction system for BCP(A, \(\gamma\)) is obtained by extending the term deduction system for (BSP + DH)(A) with deduction rules for the parallelism operators merge, left merge, communication merge, and is given in Table 7.4. The rules for the parallelism operators were already informally introduced in Section 7.2. The rules for left merge and communication merge each show a different part of the behavior of the merge operator.

TDS(BCP(A, \(\gamma\))):
TDS((BSP + DH)(A)):
binary: || -- |_| -- | -:

| 前提 | 结论 |
|------|------|
| x → x′, y → y′ | x ∥ y → x′ ∥ y′ |
| x → x′, y → y′ | x |_| y → x′ |_| y |
| a → x′, b → y′, γ(a,b) = c | x | y → x′ | y′ |
| y → y′, x → x′ | x | y → x′ | y′ |
| x → x′, y → y′ | x |_| y → x′ |_| y′ |
| x → x′, y → y′ | x | y → x′ | y′ |

Table 7.4. Term deduction system for BCP(A, \(\gamma\)) (with a, b, c ∈ A).

Given the equational theory and the term deduction system, the development goes along the same lines as earlier. Conservativity, and completeness results goes along the same lines as earlier. Figure 7.2 visualizes the conservativity results, introducing the Minimal Theory of Communicating Processes, MTCP (see Exercise 7.5.9).

### Proposition 7.5.1 (Congruence) Bisimilarity is a congruence on term algebra P(BCP(A, \(\gamma\))).

Proof The result follows immediately from the format of the deduction rules in Tables 4.2, 4.4, 6.10, and 7.4, and Theorem 3.2.7 (Congruence theorem).

### Definition 7.5.2 (Term model of BCP(A, \(\gamma\))) The term model of BCP(A, \(\gamma\)) is the quotient algebra P(BCP(A, \(\gamma\)))/≡_Δ.

### Theorem 7.5.3 (Soundness) Theory BCP(A, \(\gamma\)) is a sound axiomatization of the algebra P(BCP(A, \(\gamma\)))/≡_Δ, i.e., P(BCP(A, \(\gamma\)))/≡_Δ ⊨ BCP(A, \(\gamma\)).

Proof Exercise 7.5.6.

### Theorem 7.5.4 (Conservative ground-extension) Process theory BCP(A, \(\gamma\)) is a conservative ground-extension of process theory BSP(A).

Proof Exercise 7.5.7.

### Theorem 7.5.5 (Ground-completeness) The process theory BCP(A, \(\gamma\)) is a ground-complete axiomatization of the term model P(BCP(A, \(\gamma\)))/≡_Δ, i.e., for any two closed BCP(A, \(\gamma\))-terms p and q, P(BCP(A, \(\gamma\)))/≡_Δ ⊨ p = q implies BCP(A, \(\gamma\)) \(\vdash\) p = q.

Proof Exercise 7.5.8.

![](img/619ff34883e27f18a1edbc94b2635249_234_0.png)

Fig. 7.2. Conservativity results for BCP(A, \(\gamma\)).

### Exercises

- 7.5.1 Draw the transition system of the following BCP(A, \(\gamma\))-terms, using the operational rules of Tables 4.2, 4.4, 6.10 and 7.4. Assume that a(a, b) = c is the only defined communication and that H = {a, b}.
  - (a) a.a.1 || b.b.1;
  - (b) ∂_H(a.a.1 || b.b.1);
  - (c) a.1 + b.1 || (a.1 + b.1);
  - (d) δ_R((a.1 + b.1) || (a.1 + b.1));
  - (e) a.a.1 || a.a.1.

- 7.5.2 Use the definition of bisimilarity and the operational rules of the term deduction system of BCP(A, \(\gamma\)) to show that a.1 || p ≈ a.p, for any action a ∈ A and closed BCP(A, \(\gamma\))-term p.

- 7.5.3 Let x, y, and z be arbitrary process terms. Give an example to show that equation (x + y) || z = x || z + y || z is not valid in P(BCP(A, \(\gamma\))) / ≈. Note that the communication function is assumed to be empty, i.e., communication is not allowed.

- 7.5.4 Let x and y be process terms. Give an example to show that δ_H(x || y) = δ_H(x) || δ_H(y) is not valid in P(BCP(A, \(\gamma\))) / ≈. Is this equation valid if γ = ∅?

- 7.5.5 Define the n-fold parallel-composition operator ||^n in the process theory BCP(A, \(\emptyset\)), with n ∈ N, inductively as follows:
  - x^{||0} = 1 and, for all n ∈ N,
  - x^{||(n+1)} = x^{||n} || x.
  Prove that for any action a ∈ A, BCP(A, \(\emptyset\)) \(\vdash\) (a.1)^{||n} = a^n1, for all n ∈ N, with a^n the n-fold action prefix of Notation 4.6.6. Show that BCP(A, \(\emptyset\)) / ≈ (a.b.1)^{||n} = a^n b^n 1.

- 7.5.6 Prove Theorem 7.5.3 (Soundness of BCP(A, \(\gamma\))).

- 7.5.7 Prove Theorem 7.5.4 (Conservative ground-extension).

- 7.5.8 Prove Theorem 7.5.5 (Ground-completeness of BCP(A, \(\gamma\))).

- 7.5.9 Develop the process theory MTCP(A, \(\gamma\)). That is, define the equational theory, prove an elimination and a conservativity result, and give a term model proving both soundness and ground-completeness. Also, prove that theory BCP(A, \(\gamma\)) is a conservative ground-extension of MTCP(A, \(\gamma\)).

## 7.6 Recursion, buffers, and bags

The fact that all occurrences of the parallel-composition operators can be eliminated from each closed BCP(A, \(\gamma\))-term does not imply that the addition of parallel composition is without consequences in a context with recursion. In fact, using parallel composition (even without communication), it is possible to give a finite guarded recursive specification over the signature of the theory BCP(A, \(\gamma\)) of a process that is not finitely definable over any of the earlier theories.

To extend BCP(A, \(\gamma\)) with recursion, the theory is extended with constants \(\mu X. E\) for any recursion variable X in a recursive specification E, and with axioms corresponding to the equations in all the recursive specifications of interest. The resulting theory is theory BCP_rec(A, \(\gamma\)). The term deduction system TDS(BCP_rec(A, \(\gamma\))) is obtained by merging the term deduction systems TDS(BSP_rec(A)) of Table 5.2 and TDS(BCP(A, \(\gamma\))) of Table 7.4. The resulting term model is P(BCP_rec(A, \(\gamma\)))/≈. There are no elimination and groundedness results, but the extension with recursion is conservative.

Recursion principles are needed to allow meaningful equational reasoning in a context with recursion. The development goes along the lines of Section 6.6, which discusses the extension of TSP(A) with recursion. The extension of BCP(A, \(\gamma\)) and BCP_rec(A, \(\gamma\)) with projection, needed for AIP and AIP-, is straightforward. Definition 5.5.8 (Guardedness) carries over to the current context. The reasoning leading to Theorem 7.6.2 (Recursion principles) uses the following generalization of Proposition 5.5.26 (HNF property), which shows that every guarded (BCP + PR)_rec(A, \(\gamma\))-term can be rewritten into a head normal form (see Definition 5.5.24).

### Proposition 7.6.1 (HNF property) Process theory (BCP + PR)_rec(A, \(\gamma\)) satisfies the HNF property.

**Proof** It needs to be shown that every guarded (BCP + PR)_rec(A, \(\gamma\))-term can be rewritten into a head normal form. It may be assumed that this term, say s, is completely guarded. The proof is by induction on the structure of s. Compared to Proposition 5.5.26, there are four extra cases to consider:

- s ≡ ∂_H(s'), for some completely guarded (BCP + PR)_rec(A, \(\gamma\))-term s' and subset of actions H ⊆ A;
- s ≡ s' || s'', for completely guarded (BCP + PR)_rec(A, \(\gamma\))-terms s' and s'';
- s ≡ s'[s''], for completely guarded (BCP + PR)_rec(A, \(\gamma\))-terms s' and s'';
- s ≡ s' || s'', for completely guarded (BCP + PR)_rec(A, \(\gamma\))-terms s' and s''.

These cases are not difficult. See Exercise 7.6.1.

### Theorem 7.6.2 (Recursion principles) The principles RDP, RDP-, RSP, and AIP- are valid in the model P((BCP + PR)_rec(A, \(\gamma\)))/≈. Principle AIP is not valid in this model. RDP, RDP-, and RSP are also valid in model P(BCP_rec(A, \(\gamma\)))/≈.




早前推导的若干结果在递归语境下值得关注。首先，回顾命题 7.4.2（与空进程的通信）。它说明在什么条件下，与空进程的通信会导致成功或不成功的终止。如果一个进程有 1 求和项，则可以推导出该进程与空进程的通信结果为空进程，即成功终止。一般来说，不能推导出进程中没有 1 求和项会导致无动作。然而，命题 7.4.2 的第二部分（关于没有 1 求和项）对受保护项成立。

### 命题 7.6.3（与空进程的通信）假设 s 是受保护的 BCPrec(A, γ)-项。如果项 s 不包含 1 求和项，则 BCPrec(A, γ) ⊢ 1 || s = 0。

证明：基于命题 7.6.1（HNF 性质），设 t 为一个头范式，使得 BCPrec(A, γ) + s = t。根据命题 5.5.25（头范式）以及 s 没有 1 求和项这一事实，存在一个自然数 n，并且对于任何 i < n，存在 ai ∈ A 和 BCP(A, γ)-项 ti，使得 BCPrec(A, γ) ⊢ t = Σi<n ai.ti。现在可以证明 s 满足命题 7.4.2 中第二个性质的条件。然而，也可以直接得出 BCPrec(A, γ) ⊢ 1 || s = 1 || t = 1 || Σi<n ai.ti = Σi<n 1 || ai.ti = Σi<n 0 = 0。

其次，回顾命题 7.4.8（自由合并公理），该命题指出自由合并公理可以从理论 BCP(A, ∅) 的公理中推导出来，适用于所有封闭的 BCP(A, ∅)-项。在当前递归语境下，该命题可以推广到所有受保护的 BCPrec(A, ∅)-项。此外，当 γ 是握手通信函数时，握手公理（参见表 7.3）也适用于所有受保护的 BCPrec(A, γ)-项。

作为在 BCPrec(A, γ) 中进行递归规范计算的示例，让我们考虑有限容量的缓冲区。回顾定义 7.3.1（标准通信）。假设数据元素集合 D 是位集合 {0, 1}。在带有递归的最小理论 MPT(A) 中，一个具有输入端口 i 和输出端口 o 的一位缓冲区可以如下指定：

```
Buf!1 = 1 + i?0.o!0.Buf!1 + i?1.o!1.Buf!1.
```

请注意，在此规范中，空缓冲区有一个终止选项。包含此选项的原因是，使用缓冲区的环境可以决定终止。如果没有此初始终止选项，将阻止此类终止；参见练习 7.6.7。

一般来说，在有限数据集 D 上的一位缓冲区如下给出：

$$Buf\ 1 = 1 + \sum_{d \in D} i?d.o!d.Buf\ 1.$$

要描述容量为二的缓冲区，需要一个包含两个方程的规范（其中一个方程以数据元素参数化，这意味着递归规范中的实际方程数等于 $D$ 的基数加一）：

$$Buf\ 2 = 1 + \sum_{d \in D} i?d.B_d \text{ and, for all } d \in D,$$
$$B_d = o!d.Buf\ 2 + \sum_{e \in D} i?e.o!d.B_e.$$

![](img/619ff34883e27f18a1edbc94b2635249_238_0.png)

图 7.3. 两个一位缓冲区的序列。

现在考虑一个由两个容量为一的缓冲区组成的通信网络，$Buf\ 1_{||l}$ 具有输入端口 $i$ 和输出端口 $l$（$link$ 的缩写），以及 $Buf\ 1_{l||o}$ 具有输入端口 $l$ 和输出端口 $o$；参见图 7.3。这两个组件如上指定：

$$Buf\ 1_{||l} = 1 + \sum_{d \in D} i?d.l!d.Buf\ 1_{||l} \text{ and}$$
$$Buf\ 1_{l||o} = 1 + \sum_{d \in D} l?d.o!d.Buf\ 1_{l||o}.$$

考虑两个进程 $Buf\ 1_{||l}$ 和 $Buf\ 1_{l||o}$ 的并行组成是很有趣的。假设通信由定义 7.3.1 的标准通信函数 $\gamma_S$ 指定。为了在并行组成中强制通信，需要封装内部通信动作的一半。因此，令 $H = \{l?d, l!d \mid d \in D\}$ 并考虑进程 $\partial_H (Buf\ 1_{||l} \ ||\ Buf\ 1_{l||o})$。该进程可以解释为一个两位缓冲区，具有内部通信端口 $l$。来自 $D$ 的值通过该端口传递，使用理论的同步通信机制。可以为该进程推导出一个受保护的递归规范。令 $X = \partial_H (Buf\ 1_{||l} \ ||\ Buf\ 1_{l||o})$，并且对于每个 $d \in D$，令 $X_d = \partial_H (Buf\ 1_{||l} \ ||\ o!d.Buf\ 1_{l||o})$。

$$\text{BCP}_{\text{rec}}(A, \gamma_S) \vdash$$
$$X = \partial_H (Buf\ 1_{||l} \ ||\ Buf\ 1_{l||o}) + \partial_H (Buf\ 1_{l||o} \ ||\ Buf\ 1_{||l})$$
$$= \partial_H \left( \sum_{d \in D} i?d.(l!d.Buf\ 1_{||l} \ ||\ Buf\ 1_{l||o}) \right) + 0 + 1$$

= 1 + \sum_{d \in D} i?d.\partial_H(l!d.Buf_{1||l} \parallel Buf_{1l||o}) + Buf_{1l||o} \parallel l!d.Buf_{1||l} + l!d.Buf_{1||l} \parallel Buf_{1l||o}) = 1 + \sum_{d \in D} i?d.(0 + 0 + l!d.\partial_H(Buf_{1||l} \parallel o!d.Buf_{1l||o})) = 1 + \sum_{d \in D} i?d.\partial_d.X_d

and

BCP_{rec}(A, \gamma_S) \vdash X_d = \partial_H (Buf_{1||l} \parallel o!d.Buf_{1l||o}) + \partial_H (o!d.Buf_{1l||o} \parallel Buf_{1||l}) = \sum_{e \in D} i?e.\partial_H (l!e.Buf_{1||l} \parallel o!d.Buf_{1l||o}) + o!d.\partial_H (Buf_{1||l} \parallel Buf_{1l||o}) + 0 = \sum_{e \in D} i?e.o!d.(0 + 0 + l!e.\partial_H (Buf_{1||l} \parallel Buf_{1l||o})) + o!e.Buf_{1l||o})) + o!d.X = \sum_{e \in D} i?e.o!d.\partial_e.X_e + o!d.X

因此，两个连接的一位缓冲区系统由以下递归规范给出：

X = 1 + \sum_{d \in D} i?d.\partial_d.X_d \text{ and, for all } d \in D, X_d = o!d.X + \sum_{e \in D} i?e.o!d.\partial_e.X_e.

回顾第 6.7 节中的跳过算子概念。可以看出，在此规范中跳过内部通信动作会得到端口 i 和 o 之间的两位缓冲区，即，当 I = {l?d, l!d | d \in D} 时，

((BCP + Id)_{rec} | RSP)(A, \gamma_S) \vdash \varepsilon_I (\partial_H(Buf_{1||l} \parallel Buf_{1l||o})) = Buf2.

下一章将介绍抽象概念，可用于获得类似的结果（在概念上更优雅的方式）；参见练习 8.8.1。

此示例再次展示了描述通信网络的系统的一般形式：若干个组件进程，在封装算子的作用域内，该算子阻塞内部端口上的孤立发送和接收动作。这仅允许在这些内部端口上进行通信动作，并阻止通过这些端口与环境进行交互。

以下考虑了在 BCP_{rec}(A, \emptyset) 中一个进程的递归规范示例，即具有自由合并且无法进行通信的理论。尽管如此，仍使用先前建立的输入和输出（发送和接收动作）的标准表示法。无界容量的包进程

## 7.6 递归、缓冲区和包

容量能够在端口 i 上输入有限数据集 D 的任意元素，并在端口 o 上以任意顺序输出先前输入的元素。因此，输入顺序不重要，但必须跟踪存在的特定元素的数量。为简单起见，首先仅考虑位，因此 D = {0, 1}。这意味着有输入动作 i?0 和 i?1，以及输出动作 o!0 和 o!1。

在最小理论 MPT(A) 的签名上，一个（无限）递归规范具有变量 $B_{n,m}$，表示包含 n 个零和 m 个一的包的状态。对于所有 $n, m \ge 0$，存在以下方程，它们共同构成（线性）递归规范 E。

- $B_{0,0} = 1 + i?0.B_{1,0} + i?1.B_{0,1},$
- $B_{0,m+1} = o!1.B_{0,m} + i?0.B_{1,m+1} + i?1.B_{0,m+2},$
- $B_{n+1,0} = o!0.B_{n,0} + i?0.B_{n+2,0} + i?1.B_{n+1,1},$
- $B_{n+1,m+1} = o!0.B_{n,m+1} + o!1.B_{n+1,m} + i?1.B_{n+1,m+1} + i?0.B_{n+2,m+1} + i?1.B_{n+1,m+2}.$

![](img/619ff34883e27f18a1edbc94b2635249_240_0.png)

图 7.4. 位包的转换系统。

图 7.4 可视化了上述位包规范的转换系统，使用输入和输出动作的明显缩写。

以下给出了在带有递归的 BCP(A, $\emptyset$) 中包的有限递归规范 F。包。

- $Bag = 1 + i?0.(Bag \| o!0.1) + i?1.(Bag \| o!1.1).$

可以立即看出这是一个受保护的递归规范。

### 命题 7.6.4（包）

$(BCP + FMA + E + F + RSP)(A, \emptyset) \vdash Bag = B_{0,0}.$




证明 定义进程 \(D_{n,m}\)，对于 \(n, m \ge 0\)，如下：

\(D_{n,m} = \text{Bag } \| (o!0)^n \| (o!1)^m 1,\)

其中，如前所述，动作 \(a\) 的 \(a^n\) 是符号 4.6.6 中的 \(n\)-重动作前缀。下面第一个推导的初始步骤表明 \((\text{BCP} + \text{FMA} + F)(A, \theta) \vdash D_{0,0} = \text{Bag}\)。因此，要证明该定理，只需表明进程 \(D_{n,m}\) 构成 \(E\) 的一个解。逐个考虑这些方程。首先，

```
(BCP + FMA + F)(A, \(\theta\)) \(\vdash\)
\(D_{0,0} = \text{Bag } \| (o!0)^1 \| (o!1)^0\)
\(= \text{Bag } \| 1 \| 1\)
\(= \text{Bag}\)
\(= 1 + i?0.(\text{Bag } \| o!0.1) + i?1.(\text{Bag } \| o!1.1)\)
\(= 1 + i?0.(\text{Bag } \| (o!0)^1 \| 1) + i?1.(\text{Bag } \| 1 \| (o!1)^1)\)
\(= 1 + i?0.D_{1,0} + i?1.D_{0,1}.\)
```

第二个推导使用公理 M。由于通信不可能且其中一项不包含 1 加数，因此跳过通信-合并项。该推导还使用标准并发定律，以及这样一个事实：对于每个原子动作 \(a \in A\) 和自然数 \(k \in \mathbf{N}\)，等式 \(a^1 \| 1 . a = a^{k+1}\) 是可推导的（参见练习 7.4.4）。

```
(BCP + FMA + F)(A, \(\theta\)) \(\vdash\)
\(D_{0,m+1} = \text{Bag } \| (o!1)^{m+1}\)
\(= \text{Bag } \| (o!1)^{m+1}\)
\(= \text{Bag } \| (o!1)^{m+1} + (o!1)^{m+1} \| \text{Bag}\)
\(= (1 + i?0.D_{1,0} + i?1.D_{0,1}) \| (o!1)^{m+1}\)
\(+ (o!1)^{m+1} \| \text{Bag}\)
\(= i?0.(D_{1,0} \| (o!1)^{m+1}) + i?1.(D_{0,1} \| (o!1)^{m+1})\)
\(+ o!1.((o!1)^m \| \text{Bag})\)
\(= i?0.D_{1,m+1} + i?1.D_{0,m+1} + o!1.D_{0,m}.\)
```

第三个推导，针对 \(D_{n+1,0}\)，留给读者作为练习，因为它与前一个相似。

最后，最后一个推导从应用自由合并的展开定理（定理 7.4.9）开始。同样，由于不可能终止，通信-合并项被跳过。

```
(BCP + FMA + F)(A, \(\theta\)) \(\vdash D_{n+1,m+1}\)
\(= \text{Bag } \| (o!0)^{n+1} \| (o!1)^{m+1}\)
\(= \text{Bag } \| (o!0)^{n+1} \| (o!1)^{m+1}\)
\(+ (o!0)^{n+1} \| (\text{Bag } \| (o!1)^{m+1})\)
\(+ (o!1)^{m+1} \| (\text{Bag } \| (o!0)^{n+1})\)
= (1 + i?0.D_{1,0} + i?1.D_{0,1}) || ((o!0)^{n+1} || (o!1)^{m+1})
+ (o!0)^{n+1} || (Bag || (o!1)^{m+1})
+ (o!1)^{m+1} || (Bag || (o!0)^{n+1})
= i?0.(D_{1,0} || (o!0)^{n+1} || (o!1)^{m+1})
+ i?1.(D_{0,1} || (o!0)^{n+1} || (o!1)^{m+1})
+ o!0.((o!0)^n || Bag || (o!1)^{m+1})
+ o!1.((o!1)^m || Bag || (o!0)^{n+1})
= i?0.D_{n+2,m+1} + i?1.D_{n+1,m+2} + o!0.D_{n,m+1} + o!1.D_{n+1,m}.
```

上述推导表明进程 \(D_{n,m}\) 构成规范 \(E\) 的一个解。因此，根据 RSP，可得 \((BCP + FMA + E + F + RSP)(A, \theta) \models D_{n,m} = B_{n,m}\)，特别是 \((BCP + FMA + E + F + RSP)(A, \theta) \models Bag = B_{0,0}\)。

上述命题表明，在理论 \(BCP_{rec}(A, \theta)\) 中，存在一个仅使用一个受保护递归方程的两元素数据集上袋的规范。这样的有限受保护递归规范在理论 \(TSP_{rec}(A)\) 中不存在。要证明这一事实，有兴趣的读者可参阅 (Bergstra & Klop, 1984b)。回顾定义 5.7.5（可定义性）。这些观察的一个有趣后果是，即使在没有通信的情况下，并行组成也确实增加了表达能力。可以有限地定义一个进程，当没有并行组成时无法有限地定义它，即使存在顺序组成也是如此。更精确地说，当 \(A\) 至少包含四个动作时，存在一些在 \(BCP(A, \theta)\) 上可有限定义但不在 \(TSP(A)\) 上可有限定义的进程；对 \(A\) 的要求是必要的，因为 (Bergstra & Klop, 1984b) 中提到的证明本质上使用了这样一个事实：两个数据元素的袋的规范使用了四个动作。

理论 \(BCP(A, \gamma)\) 和 \(TSP(A)\) 的签名上有限受保护递归规范的表达能力可能不可比拟。要证明这一点，还需要给出一个在 \(TSP(A)\) 签名上定义一个无法在 \(BCP(A, \gamma)\) 上有限定义的进程的有限受保护递归规范；参见练习 7.6.10。注意，具有一般递归的理论 \(BCP_{rec}(A, \gamma)\) 和 \(TSP_{rec}(A)\) 具有同等的表达能力（如定义 5.7.2（表达能力）中所定义）。已经在基本理论 \(BPA_{rec}(A)\) 中，可以指定所有可数可计算进程；这在添加顺序组成或并行组成的扩展中不会改变。没有递归时，\(BCP(A, \gamma)\) 和 \(TSP(A)\) 也具有同等的表达能力。两个理论都扩展了基本理论 \(BSP(A)\)，所有封闭的 \(BCP(A, \gamma)\)- 和 \(TSP(A)\)-项都可以重写为等价的 \(BSP(A)\)-项，这使得这三个理论具有同等的表达能力。

## 7.6 递归、缓冲区和袋

如果数据集 \(D\) 是有限集，不一定只包含两个元素，则可以使用广义选择记法来获得 \(D\) 上袋规范的更紧凑方程：

$$Bag = 1 + \sum_{d \in D} i?d.(Bag \| o!d.1).$$

袋的方程可以特例化为数据类型恰好包含一个元素（记为 \(d\)）的情况。在这种情况下，袋只是一个计数器，可以按如下方式指定，假设 \(!?d \equiv plus\) 和 \(o!d \equiv minus\)：

$$Counter2 = 1 + plus.(Counter2 \| minus.1).$$

回顾练习 6.6.5 也引入了一个使用顺序组成的计数器规范。为了推理这两个计数器规范之间的关系，需要一个同时包含顺序组成和并行组成的理论。该理论 TCP（通信进程理论）将在下一节中讨论。

## 练习

- 7.6.1 证明命题 7.6.1（HNF 属性）。
- 7.6.2 设 \(n \ge 1\)。给出一个 \(n\)-位缓冲区 \(Bufn\) 的规范。
- 7.6.3 描述一个带有两种饼干的饼干罐（无界容量），使用理论 BCP(A, \(\gamma）上的带递归的受保护递归规范。
- 7.6.4 考虑 BCP(A, \(\gamma\)) 与投影的扩展。对于上面定义的进程 \(Bag\)（针对任意有限数据集 D），计算 \(\pi_1(Bag)\)、\(\pi_2(Bag)\) 和 \(\pi_3(Bag)\)。
- 7.6.5 绘制数据集 \(D = \{0, 1, 2\}\) 上袋的迁移系统草图。
- 7.6.6 验证 \(((BCP + El)_{rec} + RSP)(A, ys \vdash \epsilon(Buf1a \parallel Buf1b)) = Buf2\)，其中使用表 6.9 中的公理等。
- 7.6.7 考虑两个用户通过本节指定的单位缓冲区 Buf1 进行通信。一个用户通过端口 i 发送两个数据项 0，另一个通过端口 o 接收这两个数据项。两个用户在分别发送和接收完数据后都成功终止。指定该系统，并证明它可以成功终止。证明如果省略 \(Buf1\) 定义方程中的终止选项，则它不能成功终止。论证即使带有缓冲区的初始终止选项，当缓冲区非空时系统也不能终止。

7.6.8 再次考虑图 7.3 的通信网络，但现在使用进程 \(S\) 和 \(R\) 代替 \(Buf1_{init}\) 和 \(Buf1_{init}\)，由以下方程给出：

$S = 1 + \sum_{d \in D} i?d.!d !d !ack.S,$
$R = 1 + \sum_{d \in D} !?d.o.d !d !ack.R.$

在这些方程中，\(ack \notin D\) 是一个表示确认的特殊元素。令 \(H = \{!d, ?d \mid d \in D \cup \{ack\}\}\)。为进程 \(\partial_H(S \| R)\) 找出一个递归方程。

7.6.9 设 \(p\) 是一个封闭的 BCP(A, \(\emptyset\))-项。\(p\) 的复制，在过程代数文献中常表示为 \(!p\)，是进程项 \(p \| p \| p \| \dots\)。该过程不能按定义 5.7.5（可定义性）的意义通过方程 \(X = p \| X\) 定义，其中 \(X\) 是某个递归变量，因为该方程未受保护，并且在理论 BCP$_{rec}(A, \emptyset)$ 的项模型中有无穷多个解。然而，方程 \(X = p \| X + p \| 1\) 可以用于预期目的（在没有通信的理论中）。论证该方程是受保护的，并且产生 \(p\) 的复制。

7.6.10 回顾定义 5.7.5（可定义性）。给出一个在理论 TSP(A) 签名上的有限受保护递归规范，该规范定义了一个在理论 BCP(A, \(\gamma\)）上无法有限定义的进程；或者，证明 TSP(A) 允许有限定义的进程严格少于 BCP(A, \(\gamma\)）。请将你的答案告知作者。

## 7.7 进程理论 TCP 及其进一步扩展

在同一理论中同时拥有顺序组成和并行组成通常很有用。进程理论 TCP（通信进程理论）是进程理论 BCP 和 TSP 的并集；参见表 7.5。TCP(A, \(\gamma\)) 的公理是 BCP(A, \(\gamma\)) 和 TSP(A) 的公理，参见表 7.1 和 6.1，并附加一个标准并发公理。

相对于理论 BSP(A)，获得消元和保守性结果是直接的。图 7.5 可视化了带有并行组成的基本理论的保守性结果。与以前一样，额外的标准并发公理对于封闭项是可推导的。





| |
|---|
| TCP(A, γ) |
| TSP(A), BCP(A, γ); |
| - |
| x; |
| x [] 0 = x · 0 SC8 |

表 7.5. 理论 TCP(A, γ)。

![](img/619ff34883e27f18a1edbc94b2635249_245_0.png)

图 7.5. TCP(A, γ) 的保守性结果。

## 定理 7.7.1（标准并发）
对于封闭的 TCP(A, γ)-项，公理 SC8 可由 TCP(A, γ) 的其他公理推导。

证明 通过结构归纳。参见练习 7.7.2。

理论 TCP(A, γ) 的项模型所基于的项推导系统，就是 TSP(A) 和 BCP(A, γ) 的两个项推导系统的并集。证明所得项模型满足可靠性和地面完备性定理，是一个有用的练习。

将其他特性扩展到 TCP(A, γ) 并不困难。例如，为所有 n ∈ N 扩展投影算子 π_n 是简单直接的，这将得到理论 TCP + PR(A, γ)；或者通过重命名（参见第 6.7 节），得到 (TCP + RN)(A, γ)。

## 示例 7.7.2（CSP 并行组成与通信）
作为理论 (TCP + RN)(A, γ) 中定义的示例，考虑 CSP 的并行组成算子，参见 [Hoare, 1985]。对于给定的动作名称集合 S，S 中的动作必须尽可能多地同步，名称相同的不同动作可以同步，从而产生同一动作的一次出现。难点在于确保这些动作在应当同步时不会自行发生。为实现此目标，假设动作集合 $A$ 被分为两部分：名称集合 $N$ 和通信集合 $N_c$，使得对每个 $n \in N$ 都有且仅有一个 $n_c \in N_c$。现在取通信函数 $\gamma$，使得 $\gamma(n, n) = n_c$ 且在其他情况下未定义，以及重命名函数 $f$，使得 $f(n_c) = n$。那么，CSP 风格的并行组成 $\parallel_S^{\text{CSP}}$，其中 $S \subseteq N$，可由公理定义为

$x \parallel_S^{\text{CSP}} y = \rho_f(\delta_S(x_N \parallel_S y)).$

其中 $S_c = \{n_c \mid n \in S\}$。例如，若 $S = \{a\}$ 且 $a, b, c \in N$，则可推导出

$b.a.b.a \parallel_S^{\text{CSP}} a.c.1 = b.a.(b.c.0 + c.b.0).$

引入递归的扩展遵循标准步骤。为说明在 TCP(A, γ) 中的推理，考虑前一节和练习 6.6.5 中给出的计数器规范。由于没有通信且计数器规范使用递归，并且等式推理使用投影算子，精确的上下文是理论 (TCP + PR)rec(A, ∅)。在前一节中，给出了计数器的以下递归方程：

Counter2 = 1 + plus.(Counter2 || minus.1).

在练习 6.6.5 中，给出了不同的规范，即，

- Counter = 1 + T . Counter,
- T = plus . T',
- T' = minus . 1 + T . T'.

可以证明这两个规范是相等的。回顾练习 5.6.3 也给出了计数器的（无限）递归规范。证明上述两个规范相等的一种方法是，表明两个进程都满足这个无限规范并应用 RSP，这基本上是迄今应用最频繁的技术。为说明一种不同的证明技术，所需的相等性也可以通过 AIP- 来证明。

## 命题 7.7.3（计数器）
((TCP + PR)rec + AIP)(A, b) |- Counter = Counter2.

证明 证明表明

((TCP + PR)rec + AIP)(A, b) |-

$(T^k)^k . Counter = Counter2 \parallel minus^k 1,$

对于每个自然数 $k$ 在 $\mathbb{N}$ 中，其中对于任何项 x，$x^k$ 是练习 6.2.3 中的 k-折顺序组成。注意，如果 k 等于零，该方程归约为

((TCP + PR)rec + AIP)(A, b) |- Counter = Counter2,

根据 AIP-，只需表明所需方程中的进程的所有有限投影都可推导相等。这可以通过归纳来证明。观察 Counter 的递归规范可以重写如下：

```
(TCP + PR)_rec(A, θ) ⊢
Counter = 1 + plus . T' . Counter,
T' = minus.1 + plus . (T')^2.
```

归纳基础考虑深度为 0 的投影。首先，假设 k = 0。那么，

```
(TCP + PR)_rec(A, θ) ⊢
π0(Counter) = π0(1 + plus . T' . Counter) = 1
```

和

```
(TCP + PR)_rec(A, θ) ⊢
π0(Counter2) = π0(1 + plus . (Counter2 || minus.1)) = 1.
```

类似地，如果 k > 0，那么

```
(TCP + PR)_rec(A, θ) ⊢
π0((T')^k . Counter) = 0 = π0(Counter2 || minus^k 1).
```

对于归纳步骤，假设所需结果对某个 n ∈ N 成立。那么，如果 k 等于 0，可以对 n + 1 作出以下推导：

```
(TCP + PR)_rec(A, θ) ⊢
πn+1(Counter) = πn+1(1 + plus . T' . Counter)
= 1 + plus . πn(T' . Counter)
= 1 + plus . πn(Counter2 || minus.1)
= πn+1(1 + plus . (Counter2 || minus.1))
= πn+1(Counter2).
```

证明的最后部分使用了练习 7.4.4 中证明的相等性。如果 k = l + 1 > 0 对于某个自然数 l ∈ N，

```
(TCP + PR)_rec(A, θ) ⊢ πn+1((T')^{l+1} . Counter)
= πn+1(minus . (T')^l . Counter + plus . (T')^{l+2} . Counter)
= minus . πn((T')^l . Counter) + plus . πn((T')^{l+2} . Counter
= minus . πn(Counter2 || minus^l 1)
+ plus . πn(Counter2 || minus^{l+2} 1)
= πn+1(minus . (Counter2 || minus^l 1)
+ plus . πn(Counter2 || minus^{l+2} 1))
= πn+1(minus^{l+1} 1 || Counter2
+ plus . ((Counter2 || minus.1) || minus^{l+1} 1))
```

```
\pi_{n+1}(minus^{l+1}) || Counter2
+ plus . (Counter2 || minus.1) || minus^{l+1}1)
= \pi_{n+1}(minus^{l+1} || Counter2 + Counter2 || minus^{l+1}1)
= \pi_{n+1}(Counter2 || minus^{l+1}1).
```

此时，考虑一些表达性方面是很有趣的。(Bergstra & Klop, 1984b) 的结果表明，存在某些 γ 的进程，可以在理论 TCP(A, γ) 的签名上由有限受保护递归规范定义，但不能在 TCP(A, ∅) 的签名上由有限有界递归规范定义。同样，无界 FIFO（先进先出）队列是一个进程示例，当允许一般通信时，它可以在 TCP(A, γ) 上有限定义，但不能在 TCP(A, ∅) 上有限定义。队列示例将在下面更详细地讨论；特别是，练习 7.7.10 给出了理论 TCP(A, γ) 签名上的有限受保护递归规范。这些观察表明，对于一般通信函数，理论 TCP(A, γ) 签名上的有限受保护递归规范比 TCP(A, ∅) 签名上的规范具有更强的表达能力。这说明了与不带通信的并行组成相比，通信的附加价值。如前所述，当允许一般递归时，带通信和不带通信的两个变体 TCP_rec(A, γ) 和 TCP_rec(A, ∅) 在定义 5.7.2（表达性）的意义上具有同等表达能力；它们都允许指定所有可数可计算进程。同样，不带递归的理论 TCP(A, γ) 和 TCP(A, ∅)，在该定义的意义上也具有同等表达能力，因为，与 γ 的定义无关，封闭的 TCP(A, γ)-项集合包含所有封闭的 BSP(A)-项，并且，同样与 γ 的定义无关，所有封闭的 TCP(A, γ)-项始终可以重写为封闭的 BSP(A)-项。因此，通用理论 TCP(A, γ) 和带自由合并的变体都与 BSP(A) 具有同等表达能力（因此也与 TSP(A) 和 BCP(A, γ) 等理论具有同等表达能力）。

如前所述，在当前上下文中，一个有趣的示例是 FIFO 队列。考虑这样一个无界容量的队列，带有输入端口 \(i\) 和输出端口 \(o\)。在最小理论 MPT(A) 的签名上给出无限受保护递归规范并不困难。假设 \(D\) 是一个有限数据集，且 \(D\) 上的序列表示法与之前相同（参见第 5.6 节）。以下递归规范为 \(D\) 上的每个序列设有一个变量。

```
Queue1 = Q_\epsilon.
Q_\epsilon = 1 + \sum_{d \in D} i?d.Q_d, \text{and, for all } d \in D, \sigma \in D^*,
Q_{\sigma d} = o!d.Q_\sigma + \sum_{e \in D} i?e.Q_{\sigma ed}.
```





最后一个方程给出了非空队列的行为。将当前规范与第5.6节中栈的规范进行比较，显示出明显的相似性。在第6.6.2节中，已经表明理论TSP(A)允许栈的有限守护递归规范。因此，可能会令人惊讶的是，当通信受限于握手通信时，不存在理论TCP(A, \(\gamma\))签名上队列的有限守护递归规范，而握手通信是TSP(A)签名的扩展。这一事实的证明超出了本文的范围。感兴趣的读者请参阅(Baeten & Bergstra, 1988)。练习7.7.10表明，当允许任意通信时，队列在TCP(A, \(\gamma\))上是有限可定义的，这表明上述对握手的限制是必不可少的。

另一个有趣的方面是，在考虑有限守护递归时，理论TCP(A, \(\gamma\))的一些扩展比基本理论TCP(A, \(\gamma\))本身更具表达性。事实证明，在这个基本理论BCP\(_{rec}\)(A, \(\gamma\))中，带有握手通信并扩展了重命名算子，队列存在有限守护递归规范，如下所示。也就是说，队列在理论(BCP + HA + RN)(A, \(\gamma\))上是有限可定义的。该规范假设定义7.3.1中的标准通信函数\(\gamma_S\)。

考虑两个重命名函数f, g : A -> A。对于D中的所有数据元素d，f(o!d) = l!d，且f保持所有其他原子动作不变；对于D中的每个d，g(l?d) = o!d，且g保持所有其他原子动作不变。考虑带有变量Queue2和Z的以下递归规范，其中H = {l!d, l?d | d in D}：

Queue2 = 1 + \(\sum_{d \in D} l?d.\rho_k(\delta_M(\rho_f(Queue2) \| o!d.Z),\)
Z = 1 + \(\sum_{d \in D} l!d.Z.\)

下面的命题证明了((BCP + HA + RN)\(_{rec}\) + RSP)(A, \(\gamma\)) \(\vdash\) Queue1 = Queue2。为了更直观地理解Queue2的规范，请考虑以下内容。无界队列可以想象成一个单元素缓冲区连接到一个无界（子）队列。虽然乍一看可能很奇怪，但它确实有效。队列是无界的这一点至关重要。放入队列的第一个元素（通过l?d动作）被放入单元素缓冲区；所有后续元素都被放入子队列。子队列的输出端口是某个内部端口l（这解释了规范中Queue2递归出现通过函数f的重命名）。该端口由守护Z监视，只有在单元素缓冲区被清空时（通过o!d动作）才会被激活。通过封装内部端口l上的孤立通信动作，并将该内部端口上的成功通信重命名为旧动作，该守护确保子队列的元素以正确的顺序作为旧动作通过端口o转发到外部世界。当然，子队列本身又由一个单元素缓冲区和一个子队列构成……，参见图7.6。

![](img/619ff34883e27f18a1edbc94b2635249_250_0.png)

图7.6. Queue2规范背后的直觉。

### 命题7.7.4（队列）

((BCP + HA + RN)\(_{rec}\) + RSP)(A, \(\gamma\)) \(\vdash\) Queue1 = Queue2。

证明 根据RSP，只需证明进程Queue2是Queue1递归规范的一个解。为此，有必要为Queue1规范中的每个变量Q_sigma（其中sigma在D*中）找到一个用Queue2表示的表达式。这些表达式归纳定义如下。

表达式R_sigma^n，对于N中的每个n和D*中的每个sigma，通过对n进行归纳定义。首先，表达式R_sigma^0通过对sigma进行归纳定义：

R_sigma^0 = Queue2, and, for all sigma in D*, d in D,
R_sigma d^0 = \rho_k(\delta_P(\rho_f(R_sigma^0) \| o!d.Z)).

接下来，给定N中所有n和D*中所有sigma的表达式R_sigma^n，表达式R_sigma^(n+1)定义如下：

R_sigma^(n+1) = \rho_H(\delta_H(\rho_f(R_sigma^n) \| Z)).

使用Queue2规范中的方程，对于N中的每个n和D中的每个d，sigma在D*中，可以推导出以下内容：

(BCP + HA + RN)\(_{rec}\)(A, \(\gamma\)) \(\vdash\)
R_epsilon^n = 1 + \sum_{d \in D} l?d.R_d^n,
R_sigma d^n = o!d.R_sigma d^(n+1) + \sum_{e \in D} l?e.R_sigma de^n.

遵循示例5.5.13（递归原则RSP）的推理，可以推断出对于所有n \in \mathbf{N}、\sigma \in D^*，((BCP + HA + RN)\(_{rec}\) + RSP)(A, \(\gamma\)) \(\vdash\) R_sigma^n = Q_sigma，因此特别是((BCP + HA + RN)\(_{rec}\) + RSP)(A, \(\gamma\)) \(\vdash\) Queue2 = R_\epsilon^0 = Q_\epsilon = Queue1。\square

### 练习

- **7.7.1** 发展理论TCP(A, \(\gamma\))。也就是说，证明消去和守恒结果，并给出一个项模型来证明健全性和基础完备性。

- **7.7.2** 证明定理7.7.1（标准并发）。

- **7.7.3** 证明以下恒等式可以从TCP(A, \(\gamma\))推导出来：
  (a) \(x \| 0 = x : 0\);
  (b) \(x \| y = 0 : x . 0 \| y = (x \| y) . 0\);
  (c) \(x \| y \| 0 = x . 0 \| y = (x \| y) . 0\) 。

- **7.7.4** 证明，对于所有闭合TCP(A, \(\theta\))-项p和动作\(a \in A\)，TCP(A, \(\theta\)) \(\vdash p.a.1 \| a.1 = (p \| a.1) \cdot a.1\)。
(注意，这个等式表达了关于自由合并（即不带通信）及其与顺序组合交互的属性。对于任意开放项，它不能从TCP(A, \(\theta\))的其他公理推导出来，即使在存在表7.2的自由合并公理FMA的情况下也是如此。这与之前为标准并发公理获得的结果类似。这一结果的一个后果是，(TCP + FMA)(A, \(\theta\))不是\(\omega\)-完备的（参见第2.3节）。)

- **7.7.5** 考虑示例7.7.2（CSP并行组成和通信）。证明给定的等式\(b.a.b.a.1 \|_{S}^{C} a.c.1 = b.a.(b.c.0 + c.b.0)\)可以从带有CSP并行组成定义公理的扩展理论(TCP + RN)(A, \(\gamma\))推导出来。

- **7.7.6** 考虑(Hoare, 1985)中所谓的CSP定律。在带有示例7.7.2（CSP并行组成和通信）中CSP并行组成定义公理的扩展理论(TCP + RN)(A, \(\gamma\))中，哪些关于并行组成的定律可以推导出来？

- **7.7.7** 考虑一台自动售货机K，咖啡售价35美分。需要投入三枚硬币，面值分别为10、10和5美分（顺序任意），然后出售咖啡。使用不带通信的合并算子，通过递归方程描述K。

- **7.7.8** 绘制D = {0, 1}情况下队列的转换系统草图。

- **7.7.9** 从Queue2规范的方程推导命题7.7.4（队列）证明中给出的表达式\(R_d^Q\)的递归规范。

- **7.7.10** 当允许非二元通信时，队列在理论BCP(A, \(\gamma\))上是有限可定义的。假设存在动作k(d), m(d) \(\in\) A（对于d \(\in\) D），使得\(\gamma(o(d), k(d)) = m(d)\)和\(\gamma(m(d), k(d)) = o(d)\)；令H = {o(d), m(d), k(d) | d \(\in\) D}和K = {m(d), k(d) | d \(\in\) D}。证明队列可以由以下递归规范定义：

```
Queue3 = 1 + \sum_{d \in D} i?d.\delta_K(Z \parallel \delta_H(Queue3 \parallel m(d).Z)),
Z = 1 + \sum_{d \in D} k(d).Z.
```

## 7.8 指定交替位协议

本节介绍了一个更复杂的代数规范示例，即通信协议的规范。该协议在文献中通常被称为交替位协议。它涉及通过不可靠信道传输数据，使得尽管信道不可靠，也不会丢失任何信息。示例中使用的通信网络如图7.7所示。

![](img/619ff34883e27f18a1edbc94b2635249_252_0.png)

图7.7. 交替位协议：通信网络。

以下描述了该网络的组件。在图7.7中，S是发送者，通过不可靠信道K将数据元素d \(\in\) D（其中D是有限数据域）发送到接收者R。在接收到某个数据元素后，R将通过同样不可靠的信道L向S发送一个确认。（在实践中，K和L通常在物理上是同一介质。）现在的问题是定义进程S和R，使得不会丢失任何信息；也就是说，整个进程的行为，除了内部端口sk、kr、rl和ls上的通信外，满足以下方程

```
Buf1_io = 1 + \sum_{d \in D} i?d.o!d.Buf1_io.
```

也就是说，该进程在外部表现为一个带有输入i和输出o的单元素缓冲区（参见第7.6节）。

一个解可以如下表述。发送者S在端口i读取一个数据d，并将一系列该数据的副本d0, d0, d0, ...（附加了位0）传递到K，直到在端口ls接收到确认0。然后，


下一个数据项被读取，并与位 1 一起发送；随后的确认是接收到一个 1。接下来的数据元素反过来以 0 作为附加位。因此，0 和 1 形成交替位。带有附加位的数据项称为 *帧*。

进程 $K$ 表示数据传输通道，传递形式为 $d0$ 和 $d1$ 的帧。然而，$K$ 可能会损坏数据，传递 $\perp$（错误消息；因此，假设 $d$ 的错误传输可以被识别，例如，使用校验和）。

接收器 $R$ 从 $K$ 获取帧 $d0, d1$，将 $d$ 发送到端口 $o$（如果之前尚未完成），并将确认 0 或 1 发送到 $L$。

进程 $L$ 是确认传输通道，将从 $R$ 接收到的位 0 或 1 传递给 $S$。$L$ 也是不可靠的，可能会发送 $\perp$ 而不是 0 或 1。

进程 $S$、$K$、$R$ 和 $L$ 可以通过递归规范来指定。设 $D$ 为有限数据集，并定义帧集合为 $F = \{d0, d1 \mid d \in D\}$。以下规范使用定义 7.3.1（标准通信）中的标准通信函数 $ys$，以 $F \cup \{0, 1, \perp\}$ 作为数据元素集合。

设 $t$ 为某个原子动作。通道 $K$ 和 $L$ 由以下方程给出，

```
K = 1 + \sum_{x \in F} sk?x.(t.kr!x.K + t.kr!\perp.K),
L = 1 + \sum_{n \in \{0,1\}} rl?n.(t.ls!n.L + t.ls!\perp.L).
```

动作 $t$ 用于使选择非确定性：帧是否会损坏的决定是通道内部的，不能受环境影响。尽管如此，如果删除内部动作 $t$ 的出现，待指定的协议仍能正确工作。练习 7.8.2 更详细地讨论了这一点。

发送方 $S$ 和接收方 $R$ 由以下递归规范给出，适用于所有 $n \in \{0, 1\}$ 和 $d \in D$。直观地说，$Sn$ 指定传输带有附加位 $n$ 的数据项的（可能重复的）尝试；$Rn$ 对应于最后正确接收的帧包含位 $n$ 的情况，这意味着预期的帧包含位 $1 - n$。发送方 $S$ 迭代执行行为 $S0$ 和 $S1$，接收方 $R$ 重复执行 $R1$ 后跟 $R0$。

```
S = 1 + S0 \cdot S1 \cdot S,
Sn = 1 + \sum_{d \in D} i?d.Sn_d,
Sn_d = sk!dn.Tn_d,
Tn_d = ls?(1 - n).Sn_d + ls?\perp.Sn_d + ls?n.1,
```

以及

$R = 1 + R1 \cdot R0 \cdot R.$
$Rn = 1 + kr?n \cdot rl!n.Rn + \sum_{d \in D} kr?dn.rl!n.Rn$
$+ \sum_{d \in D} kr?d(1 - n).o!d.rl?(1 - n).1.$

交替位协议的四个进程的组成，强制执行通信，表示为

$\partial_H(S || K || L || R),$

其中 $H = \{p?x, p!x \mid x \in F \cup \{0, 1, \perp\}, p \in \{sk, kr, rl, ls\}\}$。

下一步是为该进程推导递归规范。考虑以下递归规范，使用变量 $X, X1_d, X2_d, Y, Y1_d,$ 和 $Y2_d$（对于每个 $d \in D$）。

```
$X = 1 + \sum_{d \in D} i?d.X1_d,$
$X1_d = sk!d.(t.kr?d.rl!1.(t.ls?\perp.X1_d + t.ls?1.X1_d) + t.kr?d.o!d.X2_d),$
$X2_d = rl!0.(t.ls?\perp. + kr?d0.(t.kr?\perp.X2_d + t.kr?d0.X2_d) + t.ls?0.Y),$
$Y = 1 + \sum_{d \in D} i?d.Y1_d,$
$Y1_d = sk!d1.(t.kr?\perp.rl!0.(t.ls?\perp.Y1_d + t.kr?0.Y1_d) + t.kr?1.o!d.Y2_d),$
$Y2_d = rl!1.(t.ls?\perp. + kr?d1.(t.kr?\perp.Y2_d + t.kr?d1.Y2_d) + t.ls?1.X).$
```

可以证明，进程 $\partial_H(S || K || L || R)$ 是该递归规范的一个解，即，它满足 $X$ 的方程。以下列表显示了应替换上述规范中变量的进程。

```
$X = \partial_H(S || K || L || R),$
$X1_d = \partial_H(S0_d \cdot S1 \cdot S || K || L || R),$
$X2_d = \partial_H(T0_d \cdot S1 \cdot S || K || L || rl!0.R0 \cdot R),$
$Y = \partial_H(S1 \cdot S || K || L || R0 \cdot R),$
$Y1_d = \partial_H(S1_d \cdot S || K || L || R0 \cdot R),$
$Y2_d = \partial_H(T1_d \cdot S || K || rl!1.R).$
```

握手通信的扩展定理（定理 7.4.10）可用于证明这些进程构成一个解。以下给出了部分计算。事实上，这些计算展示了上述规范以及应替换变量的进程表达式是如何 *推导* 的。无需事先“发明”它们。

X 的转换系统如图 7.8 所示。这里，X 和 Y 节点中不同数据元素的求和未显示，只显示了一个，

![](img/619ff34883e27f18a1edbc94b2635249_255_0.png)

图 7.8. 交替位协议。

显示了任意元素（d 或 e）。为了帮助读者，状态内给出了变量名。

对于上述列表中的第一个方程，请注意

```
(TCP + HA)rec(A . Ys) ↓
∂_H(S || K || L || R) = 1 + Σ_{d∈D} i?d.∂_H(S0_d . S1 . S || K || L || R)
= 1 + Σ_{d∈D} i?d.X1_d .
```

需要指出的是，严格来说，握手公理并不是达到所需结果所必需的。然而，它在推导中很方便，因为它允许使用握手通信的扩展定理，定理 7.4.10。

对于第二个方程，假设 $d \in D$。在以下内容中，使用了两个缩写，适用于 $x \in F$ 和 $n \in \{0, 1\}$；

$K'_x = t.kr!x.K + t.kr!\perp.K$,
$L'_n = t.ls!n.L + t.ls!\perp.L$.

考虑

(TCP + HA)_rec(A, Ys) -=
\(\partial_H(S0_d \cdot S1 \cdot S \| K \| L \| R)\)
= sk?d0.(t.\partial_H(T0_d \cdot S1 \cdot S \| K'_{d0} \| L \| R))
= sk?d0.(t.\partial_H(T0_d \cdot S1 \cdot S \| kr!d0.K \| L \| R))
+ t.\partial_H(T0_d \cdot S1 \cdot S \| kr!\perp.K \| L \| R))
= sk?d0.(t.kr!d0.\partial_H(T0_d \cdot S1 \cdot S \| K \| L \| rl!0.R0 \cdot R))
+ t.kr!\perp.\partial_H(T0_d \cdot S1 \cdot S \| K \| L \| rl!1.R1 \cdot R0 \cdot R))
= sk?d0.(t.kr!d0.\partial_H(T0_d \cdot S1 \cdot S \| K \| L \| rl!0.R0 \cdot R))
+ t.kr!\perp.rl!.\partial_H(T0_d \cdot S1 \cdot S \| K \| L \| R))
= sk?d0.(t.kr!d0.r!d.\partial_H(T0_d \cdot S1 \cdot S \| K \| L \| R))
+ t.kr!\perp.r!l.\partial_H(T0_d \cdot S1 \cdot S \| K \| ls!1.R0 \cdot R))
+ t.kr!\perp.r!l.(\partial_H(T0_d \cdot S1 \cdot S \| K \| ls!1.L \| R))
= sk?d0.(t.kr!d0.r!d.\partial_H(T0_d \cdot S1 \cdot S \| K \| ls!1.L \| R))
+ t.kr!\perp.r!l.\partial_H(T0_d \cdot S1 \cdot S \| K \| rl!0.R0 \cdot R))
+ t.kr!\perp.r!l.(t.ls?1.\partial_H(S0_d \cdot S1 \cdot S \| K \| L \| R))
+ t.ls?\perp.\partial_H(S0_d \cdot S1 \cdot S \| K \| L \| R))).

适当的替换得出第二个方程。继续推导第三个方程，再次假设 \(d \in D\)。

(TCP + HA)_rec(A, Ys) -=
\(\partial_H(T0_d \cdot S1 \cdot S \| K \| L \| rl!0.R0 \cdot R)\)
= r?T0.\partial_H(T0_d \cdot S1 \cdot S \| K'_{d0} \| R0 \cdot R)
= r?T0.(t.\partial_H(T0_d \cdot S1 \cdot S \| K \| ls!0.L \| R0 \cdot R))
+ t.\partial_H(T0_d \cdot S1 \cdot S \| K \| ls!\perp.L \| R0 \cdot R))
= r?T0.(t.ls?0.\partial_H(S1 \cdot S \| K \| L \| R0 \cdot R))
+ t.ls?\perp.\partial_H(S0_d \cdot S1 \cdot S \| K \| L \| R0 \cdot R))
= r?T0.(t.ls?0.\partial_H(S1 \cdot S \| K \| L \| R0 \cdot R))
+ t.ls?\perp.sk?d0.\partial_H(T0_d \cdot S1 \cdot S \| K'_{d0} \| L \| R0 \cdot R))
+ t.ls?\perp.sk?d0.
(t.kr!d0.\partial_H(T0_d \cdot S1 \cdot S \| K \| L \| rl!0.R0 \cdot R))
+ t.kr!\perp.\partial_H(T0_d \cdot S1 \cdot S \| K \| L \| rl!0.R0 \cdot R)))
= r?T0.(t.ls?0.\partial_H(S1 \cdot S \| K \| L \| R0 \cdot R))
+ t.ls?\perp.sk?d0.
(t.kr!d0.\partial_H(T0_d \cdot S1 \cdot S \| K \| L \| rl!0.R0 \cdot R))
+ t.kr!\perp.\partial_H(T0_d \cdot S1 \cdot S \| K \| L \| rl!0.R0 \cdot R))).

这样一来，已得到前三个方程。其余三个方程以同样的方式处理。

![](img/619ff34883e27f18a1edbc94b2635249_257_0.png)

图 7.9. 交替位协议中的状态聚类。

接下来，如本节开头所述，仍需证明进程 \(\partial_H(S \| K \| L \| R)\)，在对内部动作进行抽象后，满足单元缓冲区 \(Buf^1_{Ia}\) 的规范。内部动作集合为 \(I = \{p?x \mid x \in F \cup \{0, 1, \perp\}, p \in \{sk, kr, rl, ls\}\} \cup \{\tau\}\)，即，所有通过内部端口的通信以及内部动作 \(\tau\)；仅发生在外部端口的动作 \(i?d\) 和 \(o!d\)（对于任意 \(d \in D\)）旨在与环境通信，属于外部动作。因此，需要一个抽象算子 \(\tau_I\)，使参数集合 \(I\) 中的内部步骤不可见，以便

```
\(\tau_I(\partial_H(S \| K \| L \| R)) = Buf^1_{Ia}\)
```

可从扩展了抽象的理论中推导。这种参数化的抽象算子类在下一章中定义。目前，通过一张图给出了合理性论证，该图显示在抽象后，\(\partial_H(S || K || L || R)\) 表现出预期的行为。在图 7.9 中，图形的阴影区域表示簇，包含从环境角度看等价的内部状态集合。




## 练习

### 7.8.1

在本练习中，考虑一个简单的通信协议。数据（来自某个有限数据集 D）要从发送方 S 通过某个不可靠信道 K 传输到接收方 R（参见图 7.10）。

![](img/619ff34883e27f18a1edbc94b2635249_258_0.png)

图 7.10. 一个简单的通信网络。

信道可能正确转发数据，也可能完全破坏数据。发送方会一直发送数据元素，直到收到确认 ack 为止。考虑 S、K 和 R 的以下规范：

S = 1 + \sum_{d \in D} i?d.S_d, \quad \text{with for all } d \in D,\
S_d = s!d.S_d + s?ack.S,\
R = 1 + \sum_{d \in D} r?d.o!d.R + r!ack.R,\
K = 1 + \sum_{d \in D} s?d.(t.K + t.r!d.L),\\
L = r?ack.(t.L + t.s!ack.K).

在此规范中，t 是某个内部动作。假设标准通信，并令 H = {s!x, s?x, r!x, r?x | x \in D \cup {ack}}。

- (a) 为进程 \partial_H(S || K || R) 推导递归规范，并绘制转换系统。

- (b) 该通信协议的行为是否正确？

### 7.8.2

考虑在交替位协议中，不带内部 t 步骤的替代信道规范：

Ka = 1 + \sum_{x \in \mathcal{P}} sk?x.(kr!x.Ka + kr!\perp.Ka),\\
La = 1 + \sum_{n \in \{0,1\}} rl?n.(ls!n.La + ls!\perp.La).

证明接收方可以通过拒绝接受错误来强制信道 Ka 正确行为，即考虑

Ra = \partial_{\{r?\perp\}}(R)

以及同样

Sa = \partial_{\{r?\perp\}}(S)

并证明在进程 \(\delta_H(Sa \parallel Ka \parallel La \parallel Ra)\) 中（其中 \(H = \{p?x, p!x \mid x \in F \cup \{0, 1, \perp\}, p \in \{sk, kr, rl, ls\}\}\) 如上所述），错误 \(kr?\perp\) 和 \(ls?\perp\) 永远不会发生，且协议行为正确。另一方面，证明带有 \(t\) 动作时，使用替代发送方和接收方规范 \(Sa\) 和 \(Ra\) 发生错误会导致死锁，即进程 \(\partial_H(Sa \parallel K \parallel L \parallel Ra)\) 存在死锁（参见定义 4.4.14，适应当前设置）。

### 7.9 参考文献注释

理论 TCP(A, \(\gamma\)) 的表述首次出现在 (Baeten et al., 2005)。TCP(A, \(\gamma\)) 的早期版本出现在 (Baeten, 2003; Baeten & Reniers, 2004; Baeten & Bravetti, 2005)；关于名称不同的类似理论的旧版本，参见 (Koymans & Vrancken, 1985; Vrancken, 1997; Baeten & Van Glabbeek, 1987)。将进程 \(a \cdot I\) 替换为常量 \(a\) 并删除动作前缀和常量 1，得到 (Bergstra & Klop, 1982) 的理论 PA(A)（在假设自由合并，即无通信，\(\gamma = \emptyset\) 的情况下）和 (Bergstra & Klop, 1984a) 的理论 ACP(A, \(\gamma\))（用于一般通信函数）。理论 MTCP(A, \(\gamma\)) 对应于 (Christensen, 1993) 引入的基本并行进程理论，当通信函数 \(\gamma\) 为空时。

通信和交互发生在所有并发理论中。在 (Hennessy, 1981) 中，存在一个具有单位元的通信函数。CCS 中的通信假设存在所谓的静默动作 \(\tau\)（参见下一章），并且所有动作 \(a\) 都有所谓的共轭动作 \(\bar{a}\)。CCS 通信是一种特殊的握手，对所有 \(a\) 都有 \(\gamma(a, \bar{a}) = \tau\)（参见 (Milner, 1980)）。由于静默动作与抽象相关；CCS 通信在某种程度上结合了这两个概念。在当前框架中，通信和抽象是分离的，如下一章更详细讨论的那样。CSP 强制执行同名动作的通信（参见 (Hoare, 1985)），这是一种接近纯同步的通信形式。示例 7.7.2 源自 (Baeten & Bravetti, 2006)。在 (Winskel, 1982) 中，讨论了各种通信格式。

辅助算子 \(\parallel\) 源自 (Bergstra & Klop, 1982)（尽管类似的东西可以在 (Bekić, 1984) 中找到）；辅助算子 \(|\) 引入于 (Bergstra & Klop, 1984a)。在 (Hennessy, 1988b) 中，使用单个辅助算子对并行组合进行公理化。

标准通信函数源自 (Bergstra & Klop, 1986c)，此处采用受 CSP 启发的记法。示例 7.4.1（通信）源自 (Baeten & Weijland, 1990)。标准并发公理、握手公理和扩展定理的最早版本可在 (Bergstra & Tucker, 1984) 中找到。袋的单方程规范，以及证明袋在 TSP(A) 签名上没有有限保护递归规范，可在 (Bergstra & Klop, 1984b) 中找到。第 7.7 节中的队列规范源自 (Baeten & Bergstra, 1988)。它得益于 (Bergstra & Tiuryn, 1987) 的早期工作。关于队列的进一步工作，参见 (Van Glabbeek & Vaandrager, 1989; Denvir et al., 1985; Broy, 1987; Hoare, 1985; Pratt, 1982)。(Bartlett et al., 1969) 的交替位协议在 (Bergstra & Klop, 1986c) 中以 ACP 风格的进程代数进行了验证。有关更多信息，参见 (Koymans & Mulder, 1990; Van Glabbeek & Vaandrager, 1989; Larsen & Milner, 1987; Milner, 1989; Halpern & Zuck, 1987)。

# 抽象

## 8.1 引言

在前一章的第 7.6 节和第 7.8 节中，产生了抽象某些动作的需求。假设需要抽象的动作由集合 \(\ell \subseteq A\) 定义。在某些情况下，使用跳过算子 \(\epsilon_I\)（参见第 6.7 节）可以得到所需结果。通过跳过，对由 \(a.b.c.1\) 描述的进程中动作 \(b\) 的抽象表示为 \(\epsilon_{[b]}(a.b.c.1)\)。使用先前给出的公理（参见表 6.9），此示例中这种抽象形式的结果为

\(\epsilon_{[b]}(a.b.c.1) = a.c.1.\)

使用跳过算子 \(\epsilon_I\) 进行抽象并不总能取得良好效果。这可以如下说明。考虑由进程项 \(a.1 + b.0\) 描述的进程。通过对该进程项应用 \(\epsilon_{[b]}\) 对动作 \(b\) 进行抽象，结果为

\(\epsilon_{[b]}(a.1 + b.0) = a.1 + 0 = a.1.\)

这种抽象形式的问题是，在抽象之前，很明显所描述的进程存在死锁，而抽象之后潜在的死锁消失了。为了在本书的进程理论中实际使用，需要定义一种抽象形式，在抽象不重要的活动时不会丢失太多信息。这意味着抽象机制应允许隐藏某些动作，但不应隐藏执行这些动作的后果。这种后果的一个例子是潜在的死锁。

这促使在本章中引入静默步骤 \(\tau\)。静默步骤不能被观察进程行为的观察者显式观察到。在某些情况下可以移除静默步骤，但在其他情况下不能。在将要引入的进程理论中，静默步骤作为动作前缀算子 \(\tau\dots\) 出现。抽象，通过抽象算子 \(\tau_I\)（对于 \(I \subseteq A\)），意味着将每个动作前缀操作 \(a\dots\)（其中 \(a \in I\)）重命名为静默步骤前缀操作。

\(\tau_b(a.b.c.1) = a.\tau.c.1\)

和

\(\tau_b(a.1 + b.0) = a.1 + \tau.0.\)

第一个示例中静默步骤的出现可以被移除，因为它无论如何都不能被外部观察者观察到，但在第二个示例中不能移除，因为它可以通过其执行导致的死锁被隐式观察到：

\(\tau_b(a.b.c.1) = a.\tau.c.1 = a.c.1\)

和

\(\tau_b(a.1 + b.0) = a.1 + \tau.0 \neq a.1 + 0 = a.1.\)

本章在进程代数框架中正式介绍抽象和抽象算子，并探讨何时静默步骤的出现是冗余的，因此可以被移除。

### 8.2 带静默步骤的转换系统

引入静默步骤意味着有必要重新考虑本书中使用的语义框架。本节考虑可能发生静默步骤的转换系统。所得框架是第 3 章操作框架的扩展。在其余部分，假设 \((S, L, \rightarrow, \downarrow)\) 是一个转换系统空间，如定义 3.1.1 所定义。假设 \(\tau\) 是一个标签，即 \(\tau \in L\)。基于本章引言中的观察，可以形成以下直觉：如果在进程 \(\alpha\) 的执行过程中，可以进行一次转换而不丢弃该转换前存在的任何选项，那么这个 \(\tau\) 转换是冗余的，可以被移除。图 8.1 说明了这种情况。请注意，假设静默转换对外部不可见，左侧描绘的进程无法与右侧的进程区分开来。执行 \(a\) 动作后，左侧进程有从 \(x\) 进行步骤的可能性，或者在静默步骤后，从 \(x\) 或 \(y\) 进行步骤。假设外部观察者不能直接“看到”静默步骤，这等同于进程简单地在 \(x\) 和 \(y\) 之间进行选择，如右侧所示。

根据上述讨论和示例，应当清楚静默动作与其他动作不同。这种不同的行为可能



![](img/619ff34883e27f18a1edbc94b2635249_264_0.png)

图 8.1. 舍弃无声步骤.

通过在用于构建某个给定过程理论的项模型的项推导系统中添加额外规则来实现。然而，一个更通用且更优雅的解决方案是改变迁移系统上的等价概念。本章中的语义等价不再是之前考虑的双模相似性，而是（根化的）分支双模相似性。为了区分各种语义等价，从此刻起，此前考虑的双模相似性有时被称为强双模相似性。

要定义分支双模相似性，需要两个辅助概念。以下定义引入了通过无声步骤可达的概念。

### 定义 8.2.1（通过 $\tau$-步骤可达）

迁移系统空间状态集 $S$ 上的二元关系 $\rightarrow$，表示通过无声步骤可达，是满足对所有状态 $s, t, u \in S$ 的最小关系：

- (i) $s \rightarrow s$;
- (ii) 只要 $s \xrightarrow{\tau} t$，则 $s \rightarrow t$;
- (iii) 只要 $s \rightarrow t$ 且 $t \rightarrow u$，则 $s \rightarrow u$。

换句话说，关系 $\rightarrow$ 是关系 $\rightarrow^\tau$ 的自反传递闭包。

![](img/619ff34883e27f18a1edbc94b2635249_265_0.png)

图 8.2. 分支双模模拟中转移条件 (i) 的可视化。

![](img/619ff34883e27f18a1edbc94b2635249_265_1.png)

图 8.3. 分支双模模拟中转移条件 (iii) 的可视化。

引入以下记号缩写以允许更简短的表述。

### 记号 8.2.2

对于迁移系统空间的任何状态 $s, t \in S$ 和动作 $a \in L$，记号 $s \xrightarrow{a} t$ 是 $s \xrightarrow{a} t$ 的缩写，或者 $a = \tau$ 且 $s = t$。也就是说，$s \xrightarrow{\tau} t$ 表示执行了一次或零次 $\tau$-步骤；$s \xrightarrow{a} t$ 且 $a \neq \tau$ 表示执行了一次单一的 $a$-步骤。

### 定义 8.2.3（分支双模相似性）

迁移系统空间状态集 $S$ 上的二元关系 $R$ 是 *分支双模模拟* 关系，当且仅当以下所谓的转移条件成立：

- (i) 对于所有状态 $s, t, s' \in S$，只要 $(s, t) \in R$ 且对于某些 $a \in L$ 有 $s \xrightarrow{a} s'$，则存在 $S$ 中的状态 $t'$ 和 $t''$，使得 $t \xrightarrow{\tau} t' \xrightarrow{a} t''$ 且 $(s, t') \in R$ 和 $(s', t'') \in R$ 都成立；
- (ii) 反之，对于所有状态 $s, t, t' \in S$，只要 $(s, t) \in R$ 且对于某些 $a \in L$ 有 $t \xrightarrow{a} t'$，则存在 $S$ 中的状态 $s'$ 和 $s''$，使得 $s \xrightarrow{\tau} s'$ 且 $s' \xrightarrow{a} s''$ 且 $(s', t) \in R$ 和 $(s'', t') \in R$ 都成立；
- (iii) 只要 $(s, t) \in R$ 且 $s \downarrow$，则存在状态 $t' \in S$，使得 $t \longrightarrow^* t'$、$t' \downarrow$ 且 $(s, t') \in R$；
- (iv) 只要 $(s, t) \in R$ 且 $t \downarrow$，则存在状态 $s' \in S$，使得 $s \longrightarrow^* s'$、$s' \downarrow$ 且 $(s', t) \in R$。

第一个和第三个条件在图 8.2 和 8.3 中可视化。分支双模模拟关系由连接状态的虚线表示。

两个迁移系统 $s, t \in S$ 是分支双模模拟等价或分支双模相似，记作 $s \leftrightarrow_b t$，当且仅当存在 $S$ 上的分支双模模拟关系 $R$ 使得 $(s, t) \in R$。

### 示例 8.2.4（分支双模相似性）

在图 8.4 中，描绘了两对分支双模相似的迁移系统。

![](img/619ff34883e27f18a1edbc94b2635249_266_0.png)

图 8.4. 分支双模相似迁移系统的示例。

### 定理 8.2.5（等价性）

分支双模相似性是一种等价关系。

证明 设 $S$ 为迁移系统空间的状态集。首先，关系 $R = \{(s, s) \mid s \in S\}$ 显然是一个分支双模模拟关系。这证明了对于任何状态 $s \in S$ 诱导的任何迁移系统都有 $s \leftrightarrow_b s$，表明分支双模相似性的自反性。其次，假设对于状态 $s, t \in S$ 有 $s \leftrightarrow_b t$。如果 $R$ 是见证 $s \leftrightarrow_b t$ 的分支双模模拟关系，那么关系 $R' = \{(v, u) \mid (u, v) \in R\}$ 也是一个分支双模模拟关系。这意味着 $t \leftrightarrow_b s$，表明分支双模相似性的对称性。第三，假设对于状态 $s, t, u \in S$ 有 $s \leftrightarrow_b t$ 和 $t \leftrightarrow_b u$。设 $R_1$ 和 $R_2$ 分别是见证 $s \leftrightarrow_b t$ 和 $t \leftrightarrow_b u$ 的分支双模模拟关系。那么关系复合 $R_1 \circ R_2$ 是见证 $s \leftrightarrow_b u$ 的分支双模模拟关系，表明传递性并完成证明。有兴趣的读者可参阅 (Baeten, 1998) 以获取更详细的证明。

为了为语义等价定义过程理论，重要的是该等价关系对于该等式理论签名中的算子是同余关系。（换句话说，该等价关系应该是项代数上的同余关系。）这也适用于分支双模相似性。因此，为了定义扩展过程理论 BSP($A$) 并包含无声动作的过程理论，要求要公理化的等价关系对于动作前缀算子和选择组成是同余关系。

结果表明，分支双模相似性在这方面有所欠缺，因为它对于选择组成不是同余关系，假设选择组成算子的推导规则保持不变（参见表 4.2）。考虑过程项 $a.1$ 和 $\tau.a.1$。对于这些过程项，可以关联图 8.5 中的迁移系统。分支

![](img/619ff34883e27f18a1edbc94b2635249_267_0.png)

双模模拟关系在图中也已绘制。因此，这两个过程项所表示的状态是分支双模相似的。（注意图 8.5 的迁移系统与图 8.4 中两个最左侧的迁移系统之间的对应关系。）现在考虑图 8.6 中与过程项 $a.1 + b.1$ 和 $\tau.a.1 + b.1$ 关联的迁移系统。如果分支双模相似性对于选择组成是同余关系，那么这两个过程项所表示的状态也将是分支双模相似的。事实并非如此。根据定义，迁移系统的两个初始状态应当相关联（1）。由于右侧初始状态有一个到状态 $a.1$ 的 $\tau$ 转换，必然（根据定义 8.2.3（分支双模相似性）的转移条件 (ii)）该状态必须与左侧迁移系统的初始状态相关联（2）。但这不可能，因为一方只允许 $a$ 转换，而另一方也允许 $b$ 转换。

![](img/619ff34883e27f18a1edbc94b2635249_268_0.png)

图 8.6. 迁移系统 $a.1 + b.1$ 和 $\tau.a.1 + b.1$。

因此，分支双模相似性对于选择组成不是同余关系，有必要定义一个额外条件，以便可以制定一个是同余关系的概念。额外条件应确保过程项 $a.1$ 和 $\tau.a.1$ 被视为不同。

可以给出一个直观的解释，说明为什么像 $a.1$ 和 $\tau.a.1$ 这样的过程项对应该被视为不同。假设观察一台执行原子动作的机器，并且原子步骤的开始是可观察的。根据这种解释，无声步骤可以被解释为其开始也无法观察的某个动作。根据这一直觉，过程项 $a.1$ 和 $\tau.a.1$ 不等价，尽管它们是分支双模相似的。一个过程项将立即开始执行 $a$，而另一个过程项将在显示其第一个可观察动作之前等待一段时间。

接下来制定的额外条件意味着，在通过分支双模模拟关联初始状态对时，应将其区别对待：一个过程的初始步骤不能由另一个带有前置无声步骤的步骤来匹配，因此该关系在初始时类似于强双模模拟。





### 定义 8.2.6（根分支双模相等）

$S$ 中的两个迁移系统 $s$ 和 $t$ 是 *根分支双模等价* 或 *根分支双模相似*，记作 $s \rightleftharpoons_{rb} t$，当且仅当存在 $S$ 上的分支双模关系 $R$ 且 $(s, t) \in R$，使得

- (i) 对于所有状态 $s' \in S$，只要存在某个 $a \in L$ 使得 $s \xrightarrow{a} s'$，则存在状态 $t'$ 使得 $t \xrightarrow{\tau} t'$ 且 $(s', t') \in R$；
- (ii) 反之，对于所有状态 $t' \in S$，只要存在某个 $a \in L$ 使得 $t \xrightarrow{a} t'$，则存在状态 $s'$ 使得 $s \xrightarrow{\tau} s'$ 且 $(s', t') \in R$；
- (iii) 只要 $s \downarrow$，则 $t \downarrow$；
- (iv) 只要 $t \downarrow$，则 $s \downarrow$。

通常，满足上述所谓根条件（针对状态 $s$ 和 $t$）的分支双模关系称为 $s$ 和 $t$ 的根分支双模关系。

### 示例 8.2.7（根分支双模相等）

图 8.5 中的两个迁移系统不是根分支双模相似的；特别是，图 8.5 中给出的分支双模不是根分支双模。
图 8.7 描绘了两对根分支双模相似的迁移系统。根分支双模关系通常用虚线表示。在图 8.8 中，为两个稍复杂的迁移系统绘制了一个根分支双模关系。

![图 8.7](img/619ff34883e27f18a1edbc94b2635249_269_0.png)

图 8.7. 根分支双模相似迁移系统的示例。

此前，已通过反例证明分支双模相似性对于替代组合不是同余。对于根分支双模相似性，这不是反例，因为图 8.5 中的迁移系统不是根分支双模相似的。

![图 8.8](img/619ff34883e27f18a1edbc94b2635249_270_0.png)

图 8.8. 根分支双模相似迁移系统的另一个示例。

根分支双模相似性证明是一个等价关系。

### 定理 8.2.8（等价性）

根分支双模相似性是一个等价关系。

*证明* 证明分支双模相似性是等价关系的关系也证明了根分支双模相似性是等价关系。

### 定理 8.2.9（双模相似性概念之间的关系）

迄今在第 3 章和本章中介绍的三个语义等价之间存在以下关系：

\(\leftrightarrows \subseteq \leftrightarrows_{rb} \subseteq \leftrightarrows_b\)。

*证明* 假设 \(p \leftrightarrows q$，即 \(p\) 和 \(q\) 是强双模相似的。按定义，这意味着存在强双模关系 \(R\) 使得 \((p, q) \in R$。利用 \(s \xrightarrow{a} t$ 蕴含 \(s \xrightarrow{(a)} t$ 以及 \(t \to t$ 在每个强双模中始终成立的事实，这也是一个分支双模关系。同样显然的是，每个强双模关系 \(R$ 对其每个元素都满足根条件。因此，见证 \(p$ 和 \(q$ 双模相似性的强双模关系 \(R$ 也是 \(p$ 和 \(q$ 的根分支双模关系。这证明了 \(\leftrightarrows \subseteq \leftrightarrows_{rb}$。

假设 \(p \leftrightarrows_{rb} q$，即 \(p$ 和 \(q$ 是根分支双模相似的。那么，按定义，存在根分支双模关系 \(R$ 使得 \((p, q) \in R$。由于 \(R$ 也是一个分支双模，\(p$ 和 \(q$ 是分支双模相似的：\(p \leftrightarrows_b q$。这证明了 \(\leftrightarrows_{rb} \subseteq \leftrightarrows_b$。

该定理通常不能加强。对于没有无声步骤的迁移系统空间，三个语义等价相等，因此定理中没有包含关系通常是严格的。然而，迄今涉及无声步骤的例子很明显地表明，三个语义等价通常都不同，即对于大多数带有无声动作的非平凡迁移系统空间，它们关联不同的迁移系统，因此定理中没有包含关系通常是相等的。

### 练习

#### 8.2.1

以下迁移系统是否分支双模相似？如果是，给出两个系统之间的分支双模关系；否则，解释它们为什么不是分支双模相似。

![练习 8.2.1](img/619ff34883e27f18a1edbc94b2635249_271_0.png)

#### 8.2.2

以下迁移系统对是否根分支双模相似？如果是，给出两个系统之间的根分支双模关系；否则，解释它们为什么不是根分支双模相似。

![练习 8.2.2](img/619ff34883e27f18a1edbc94b2635249_271_1.png)

![练习 8.2.2](img/619ff34883e27f18a1edbc94b2635249_272_0.png)

#### 8.2.3

从练习 3.1.9 出发，尝试为分支双模相似性开发一个着色概念。即，开发抽象有色迹和着色方案的概念，以精确捕捉分支双模相似性和根分支双模相似性。

#### 8.2.4

迁移系统空间状态集合 $S$ 上的二元关系 $R$ 称为弱双模关系，当且仅当以下条件成立：

- (a) 对于所有状态 s, t, s' ∈ S，只要 (s, t) ∈ R 且存在某个 a ∈ Lτ 使得 s \xrightarrow{a} s'，则存在状态 t1, t2, t' ∈ S 使得 t \to t1、t1 \xrightarrow{a} t2 和 t2 \to t'，且 (s', t') ∈ R；
- (b) 反之，对于所有状态 s, t, t' ∈ S，只要 (s, t) ∈ R 且存在某个 a ∈ Lτ 使得 t \xrightarrow{a} t'，则存在状态 s1, s2, s' ∈ S 使得 s \to s1、s1 \xrightarrow{a} s2 和 s2 \to s'，且 (s', t') ∈ R；
- (c) 只要 (s, t) ∈ R 且 s ↓，则存在状态 t' ∈ S 使得 t \to t' 且 t' ↓；
- (d) 只要 (s, t) ∈ R 且 t ↓，则存在状态 s' ∈ S 使得 s \to s' 且 s' ↓。

证明弱双模相似性是状态集合 $S$ 上的等价关系。证明，只要两个状态是分支双模相似的，它们也是弱双模相似的。给出两个弱双模相似但不是分支双模相似的迁移系统示例。

#### 8.2.5

$S$ 中的两个迁移系统 s 和 t 是根弱双模等价或弱双模相似，当且仅当存在 $S$ 上的弱双模关系 R 且 (s, t) ∈ R，使得

- (a) 对于所有状态 \( s' \in S \)，只要存在某个 \( a \in L, a \neq \tau \) 使得 \( s \xrightarrow{a} s' \)，则存在状态 \( t' \) 使得 \( t \xrightarrow{\tau} t' \) 且 \( (s', t') \in R \)；
- (b) 反之，对于所有状态 \( t' \in S \)，只要存在某个 \( a \in L, a \neq \tau \) 使得 \( t \xrightarrow{a} t' \)，则存在状态 \( s' \) 使得 \( s \xrightarrow{a} s' \) 且 \( (s', t') \in R \)；
- (c) 只要 \( s \downarrow \)，则 \( t \downarrow \)；
- (d) 只要 \( t \downarrow \)，则 \( s \downarrow \)。

证明根弱双模相似性是 \( S \) 上的等价关系。证明，只要两个状态是根分支双模相似的，它们也是根弱双模相似的。给出两个根弱双模相似但不是分支双模相似的迁移系统示例。

## 8.3 带有无声步骤的 BSP

本节介绍进程理论 \(\text{BSP}_\tau(A)\)。该理论是之前提到的 \(\tau\)-前缀算子 \(\tau \dots\) 对 \(\text{BSP}(A)\) 的扩展。进程理论 \(\text{BSP}_\tau(A)\) 的公理是进程理论 \(\text{BSP}(A)\) 的公理（见表 4.3）以及表 8.1 给出的公理。除非另有明确说明，否则公理中出现的所有原子动作 \( a \) 从现在起都假定来自集合 \( A_\tau = A \cup \{\tau\} \)。

| | |
| :- | :- |
| \(a.(\tau.(x+y)+x) = a.(x+y)\) | B |

表 8.1. 进程理论 \(\text{BSP}_\tau(A)\)（其中 \( a \in A_\tau \)）。

\(\text{BSP}_\tau(A)\) 中唯一的新公理是公理 B，即所谓的 _分支公理_。它精确地捕捉了哪些无声步骤的出现没有后果，因此可以省略。这通过图 8.9 中分支公理的示意图表示得到说明。内部步骤 \(\tau\) 的执行仅添加替代方案。换句话说，原本可以选择执行内部步骤的替代方案，在执行该内部步骤后仍然是替代方案。

### 示例 8.3.1（推导）

以下推导

\(\text{BSP}_\tau(A) \vdash c.(\tau.(b.1 + a.1) + \tau.(a.1 + b.1)) = c.(a.1 + b.1)\)

使用公理 B 可以给出如下：



![](img/619ff34883e27f18a1edbc94b2635249_274_0.png)

图 8.9. 分支公理的示意图。

```
BSP_τ(A) = c.(τ.(b.1 + a.1) + τ.(a.1 + b.1))
= c.(τ.(a.1 + b.1) + τ.(a.1 + b.1))
= c.(τ.(a.1 + b.1)) = c.(τ.(0 + a.1 + b.1) + 0)
= c.(0 + a.1 + b.1) = c.(a.1 + b.1).
```

出于显而易见的原因，不可能获得消元定理，即不可能将任意闭合的 BSP_τ(A)-项归约为 BSP(A)-项。尽管如此，可以证明 BSP_τ(A) 是 BSP(A) 的保守基扩展。

### 定理 8.3.2（保守基扩展）
进程理论 BSP_τ(A) 是进程理论 BSP(A) 的保守基扩展。

证明 练习 8.3.4。

## 练习

- 8.3.1 证明 BSP_τ(A) = a.(τ.b.1 + b.1) = a.τ.(τ.b.1 + τ.b.1)。
- 8.3.2 证明对所有 $a \in A_\tau$ 都有 BSP_τ(A) = a.τ.x = a.x。
- 8.3.3 证明对所有 $a \in A_\tau$ 都有 BSP_τ(A) = a.(τ.x + x) = a.x。
- 8.3.4 证明定理 8.3.2（保守基扩展）。（提示：基于项重写系统构建证明，如定理 4.5.3（投影的保守基扩展）的证明所示。该项重写系统需要公理 B 的三种变体。通过第 3.2 节发展的结果进行证明是不可能的，因为该元理论假设强双模相等作为语义等价关系，因此不适用于以（根化的）分支双模相等作为等价概念的当前场景。）

## 8.4 项模型

进程理论 BSP_τ(A) 的项模型可以按照前几章的相同思路来发展。首先，定义项代数 $P(\text{BSP}_\tau(A))$。

### 定义 8.4.1（项代数）
BSP_τ(A) 的项代数是代数 $P(\text{BSP}_\tau(A)) = (C(\text{BSP}_\tau(A)), +, (a\ldots)_{a \in A}, \tau, 0, 1)$。

BSP_τ(A) 的项推演系统由与 BSP(A)（表 4.2 和 4.4）相同的推演规则组成，唯一的区别在于现在 $a \in A_\tau$。

如第 8.2 节所述，根化的分支双模相等是一种等价关系。不难证明，它也是 BSP_τ(A) 项代数上的一个同余关系。回顾，分支双模相等对于选择合成不是同余关系。请注意，不可能通过定理 3.2.7（同余定理）来证明所需结果，因为该定理仅适用于强双模相等，而不适用于根化的分支双模相等。

### 定理 8.4.2（同余）
根化的分支双模相等是项代数 $P(\text{BSP}_\tau(A))$ 上的同余关系。

证明 要证明根化的分支双模相等是 $P(\text{BSP}_\tau(A))$ 上的同余关系，有必要证明：对于 $P(\text{BSP}_\tau(A))$ 的每个 n 元（$n \geq 1$）函数 $f$ 以及 $C(\text{BSP}_\tau(A))$ 中的所有 $p_1, \ldots, p_n, q_1, \ldots, q_n$，$p_1 \leftrightarrow_{rb} q_1, \ldots, p_n \leftrightarrow_{rb} q_n$ 蕴含 $f(p_1, \ldots, p_n) \leftrightarrow_{rb} f(q_1, \ldots, q_n)$。

- (i) 选择合成。假设 $p_1 \leftrightarrow_{rb} q_1$ 且 $p_2 \leftrightarrow_{rb} q_2$。按定义，这意味着存在分支双模拟关系 $R_1$ 和 $R_2$，使得 $R_1$ 中的对 $(p_1, q_1)$ 和 $R_2$ 中的对 $(p_2, q_2)$ 满足定义 8.2.6（根化的分支双模相等）的根条件。需要证明 $p_1 + p_2 \leftrightarrow_{rb} q_1 + q_2$。定义 $R = R_1 \cup R_2 \cup \{(p_1 + p_2, q_1 + q_2)\}$。在 $R$ 中且同时也在 $R_1$ 或 $R_2$ 中的对平凡地满足定义 8.2.3（分支双模相等）的转移条件。因此，只需检查 $(p_1 + p_2, q_1 + q_2) \in R$ 是否满足定义 8.2.3 的转移条件和定义 8.2.6（根化的分支双模相等）的根条件。由于根条件蕴含转移条件，实际上这意味着只需检查根条件。

首先，考虑定义 8.2.6 的根条件 (i)。假设对于某些 $a \in A_\tau$ 和 $r_1 \in C(\text{BSP}(A))$，有 $p_1 + p_2 \xrightarrow{a} r_1$。然后，根据表 4.2 的推演规则，$p_1 \xrightarrow{a} r_1$ 或 $p_2 \xrightarrow{a} r_1$。两种情况相似；因此仅详细阐述第一种情况。从假设 $p_1 \leftrightarrow_{rb} q_1$ 且该根化的分支双模相等关系由关系 $R_1$ 见证，可以推出：存在 $s_1 \in C(\text{BSP}(A))$ 使得 $q_1 \xrightarrow{a} s_1$ 且 $(r_1, s_1) \in R_1$。使用表 4.2 的推演规则，还可得 $q_1 + q_2 \xrightarrow{a} s_1$。此外，由于 $R_1 \subseteq R$，有 $(r_1, s_1) \in R$。这完成了条件 (i) 的证明。根条件 (ii) 的证明略去，因为它与条件 (i) 的证明相似。

考虑根条件 (iii)。假设 $(p_1 + p_2) \downarrow$。则 $p_1 \downarrow$ 或 $p_2 \downarrow$。从假设 $p_1 \leftrightarrow_{rb} q_1$ 和 $p_2 \leftrightarrow_{rb} q_2$，可以推出 $q_1 \downarrow$ 或 $q_2 \downarrow$。因此，在任一情况下都有 $(q_1 + q_2) \downarrow$。

根条件 (iv) 的证明再次略去，因为它与前面的证明相似。

- (ii) 动作前缀。假设 $p \leftrightarrow_{rb} q$ 由根化的分支双模拟关系 $R$ 见证。定义 $R' = R \cup \{(a.p, a.q)\}$。需要证明 $R'$ 是一个分支双模拟，且对 $(a.p, a.q)$ 满足根条件。由于假设 $R$ 是一个分支双模拟，$R'$ 中且也在 $R$ 中的所有对都满足转移条件。因此，只需检查对 $(a.p, a.q)$ 是否满足转移条件。此外，对于 $(a.p, a.q)$ 必须满足根条件，因此只需建立根条件即可。$a.p$ 和 $a.q$ 都不能终止：$(a.p) \downarrow$ 和 $(a.q) \downarrow$。这些进程项各自只能执行一个转换：$a.p \xrightarrow{a} p$ 和 $a.q \xrightarrow{a} q$。必须证明结果状态（进程项，即 $p$ 和 $q$）由 $R'$ 相关联。由于 $R$ 是见证 $p \leftrightarrow_{rb} q$ 的（根化的）分支双模拟关系，按定义 $(p, q) \in R$。由于 $R \subseteq R'$，则也有 $(p, q) \in R'$。

- (iii) $\tau$-前缀。假设 $p \leftrightarrow_{rb} q$ 由根化的分支双模拟关系 $R$ 见证。定义 $R' = R \cup \{(\tau.p, \tau.q)\}$。需要证明 $R'$ 是一个分支双模拟关系，且 $(\tau.p, \tau.q)$ 满足根条件。同样，证明 $(\tau.p, \tau.q)$ 满足根条件即可。此部分平凡，因此略去。

BSP_τ(A) 的项模型通过以标准方式考虑项代数的根化的分支双模相等商来获得。可以证明，BSP_τ(A) 确实是闭合进程项上根化的分支双模相等的一个健全公理化。结果表明，它也是基完备的。

### 定义 8.4.3（BSP_τ(A) 的项模型）
进程理论 BSP_τ(A) 的项模型是商代数 $P(\text{BSP}_\tau(A))/\leftrightarrow_{rb}^*$，即以定义 8.4.1 的项代数 $P(\text{BSP}_\tau(A))$ 为基础。

### 定理 8.4.4（健全性）
理论 BSP_τ(A) 是代数 $P(\text{BSP}_\tau(A))/\leftrightarrow_{rb}$ 的一个健全公理化，即 $P(\text{BSP}_\tau(A))/\leftrightarrow_{rb} \equiv \text{BSP}_\tau(A)$。

证明。必须证明，对于 $\text{BSP}_\tau(A)$ 的每个公理 $s = t$，都有 $P(\text{BSP}_\tau(A))/\leftrightarrow_{rb} \models s = t$。因此，对于每个公理 $s = t$，必须证明对于 $s = t$ 的任何闭合实例 $p = q$，都有 $p \leftrightarrow_{rb} q$。对于同时也是 $\text{BSP}(A)$ 公理的 $\text{BSP}_\tau(A)$ 的每个公理 $s = t$，已经证明对于 $s = t$ 的任何闭合实例 $p = q$，都有 $p \leftrightarrow q$；参见定理 4.3.5（MPT(A) 的健全性）和 4.4.7（BSP(A) 的健全性）的证明。请注意，这些证明可推广到当前设置中，其中闭合项可能包含 $\tau$-前缀算子。由于 $\subseteq \equiv \leftrightarrow_{rb}$（参见定理 8.2.9（双模相等符号之间的关系）），可以立即推出：对于同时也是 $\text{BSP}(A)$ 公理的 $\text{BSP}_\tau(A)$ 的任何公理 $s = t$ 的任何闭合实例 $p = q$，都有 $p \leftrightarrow_{rb} q$。因此，对于所有这些公理，都有 $P(\text{BSP}_\tau(A))/\leftrightarrow_{rb} \models s = t$。对于公理 B 的健全性，必须证明：对于任何动作 $a \in A_\tau$ 和闭合项 $p, q \in C(\text{BSP}_\tau(A))$，都有 $a.(\tau.(p+q)+p) \leftrightarrow_{rb} a.(p+q)$。令 $R = \{(a.(\tau.(p+q)+p), a.(p+q)), (\tau.(p+q)+p, p+q)\} \cup \{(p, p) \mid a \in A_\tau, p, q \in C(\text{BSP}_\tau(A))\}$。必须证明 $R$ 的所有元素都满足定义 8.2.3（分支双模相等）中分支双模拟关系的转移条件，并且对 $(a.(\tau.(p+q)+p), a.(p+q))$ 还需满足定义 8.2.6（根化的分支双模相等）的根条件。对于所有对 $(p, p)$，转移条件平凡地满足。接下来，考虑 $R$ 中形式为 $(\tau.(p+q)+p, p+q)$ 的对。

- (i) 假设对于某些 $a \in A_\tau$ 和 $p' \in C(\text{BSP}_\tau(A))$，有 $\tau.(p+q) + p \xrightarrow{a} p'$。通过检查推演规则，很容易推出必然有 (1) $p \xrightarrow{a} p'$ 或 (2) $a \equiv \tau$ 且 $p' \equiv p + q$。在



第一种情况，则还有 \( p + q \rightarrow p + q \) 和 \( p + q \xrightarrow{(a)} p' \)，以及 \( (\tau.(p+q) + p, p+q) \in R \) 和 \( (p', p') \in R \)。直观地，

在第二种情况中，显然，\( p + q \rightarrow p + q \)，\( p + q \xrightarrow{\tau} p + q \)，\( (\tau.(p+q) + p, p+q) \in R \) 和 \( (p+q, p+q) \in R \)。直观地，

- (ii) 假设对于某些 \( a \in A_\tau \) 和 \( q' \in \mathcal{C}(\text{BSP}_\tau(A)) \)，有 \( p + q \xrightarrow{a} q' \)。根据推导规则，可得 \( \tau.(p+q) + p \xrightarrow{\tau} p + q \)。因此，\( \tau.(p+q) + p \Rightarrow p + q \)。此外，\( p + q \xrightarrow{(a)} q' \) 由 \( p + q \xrightarrow{a} q' \) 得出。这意味着由于 \( (p+q, p+q) \in R \) 和 \( (q', q') \in R \)，此情况已得到证明。

- (iii) 假设 \( (\tau.(p+q) + p)\downarrow \)。那么，必然有 \( p\downarrow \)。此外，\( p + q \rightarrow p + q \) 且 \( (p+q)\downarrow \)。注意 \( (\tau.(p+q) + p, p+q) \in R \)，这证明了此情况。

- (iv) 假设 \( (p+q)\downarrow \)。根据推导规则，\( \tau.(p+q) + p \rightarrow p + q \)。结合 \( (p+q)\downarrow \) 和 \( (p+q, p+q) \in R \)，此情况也得到了证明。

最后，考虑形式为 \( (a.(\tau.(p+q) + p), a.(p+q)) \) 的对。由于 \( (a.(\tau.(p+q) + p))\Downarrow \) 和 \( (a.(p+q))\Downarrow \) 都成立，显然关于终止的根条件已满足。关于转换的根条件也已满足，因为唯一可能的转换是 \( a.(\tau.(p+q) + p) \xrightarrow{a} \tau.(p+q) + p \) 和 \( a.(p+q) \xrightarrow{a} p + q \)，且 \( (\tau.(p+q) + p, p+q) \in R \)。直观地，

## Theorem 8.4.5 (**基础完备性**) 理论 \(\text{BSP}_\tau(A)\) 是术语模型 \(\mathbb{P}(\text{BSP}_\tau(A))/\leftrightarrow_{\tau,\text{b}}\) 的基础完备公理化，即，对于任何闭合 BSP_\tau(A)-项 $p$ 和 $q$，P(BSP_\tau(A))/\leftrightarrow_{\tau,b} \models p = q 意味着 BSP_\tau(A) \vdash p = q。

此基础完备性结果的证明需要基于着色的根分支双相似性概念的另一种表征，与练习 3.1.9 中给出的强双相似性表征一致。

### Definition 8.4.6 (着色) 转换系统空间的着色是从空间的状态到一组颜色的映射。如果两个状态具有相同的颜色当且仅当它们可以通过根分支双模拟相关联，则该着色是规范的。如果存在一个规范着色，使得转换系统的每个状态都有不同的颜色，并且转换系统对其任何状态 \(s\) 都没有 \(\tau\)-环 \(s \xrightarrow{\tau} s\)，则该转换系统处于 *转换系统范式* 中。

以下属性对于证明定理 8.4.5 很有用。两个转换系统是同构的，当且仅当它们的状态之间存在一对一映射，该映射保持转换和终止选项。令 \(\cong\) 表示转换系统的同构。回顾，转换系统以其初始状态命名。

### Lemma 8.4.7 对于处于转换系统范式中的转换系统 \(g\) 和 \(h\)，\(g \leftrightarrow_{\tau,b} h\) 当且仅当 \(g \cong h\)。

*证明* 从右到左的蕴含是平凡的，因为见证同构的双切也是一种根分支双模拟关系。在另一个方向上，证明 \(g\) 和 \(h\) 根分支双相似的根分支双模拟关系是一个双切。它是满射的，因为两个转换系统之间的任何分支双模拟都将两个转换系统中的每个状态与另一个转换系统中的某个状态相关联。它是单射的，因为每个状态最多与一个其他状态相关联。如果 \(g\) (\(h\)) 中的两个不同状态与 \(h\) (\(g\)) 中的同一个状态相关联，那么这两个状态是根分支双相似的。但随后这些状态在规范着色中具有相同的颜色，这与假设 \(g\) (\(h\)) 处于转换系统范式中相矛盾。\(\square\)

回顾正规转换系统（定义 3.1.15）、正规进程（定义 5.8.1）和有限深度进程（第 4.5 节）的概念。与第 4.5、4.6 和 5.8 节的推理一致，可以证明闭合 BSP_\tau(A)-项可以用于精确指定所有有限深度正规进程。因此，在本节其余部分，仅考虑没有任何循环的正规转换系统就足够了。在此假设下，可以在转换系统上定义一个具有以下属性的重写系统：

- (i) 相对于重写系统的范式是转换系统范式；
- (ii) 每个重写步骤保持根分支双相似性；
- (iii) 每个重写步骤对应于等式理论 BSP_\tau(A) 中的一个证明。

### Definition 8.4.8 (双重状态，显式惰性转换) 转换系统中的两个状态 s 和 t 称为双重状态，当且仅当 s \neq t，s \downarrow 当且仅当 t \downarrow，并且对于所有状态 u 和标签 a，s \xrightarrow{a} u 当且仅当 t \xrightarrow{a} u。一个转换 s \xrightarrow{a} t 称为显式惰性，当且仅当 s 不是转换系统的根，如果 s \downarrow，则 t \downarrow，并且对于所有状态 u 和标签 a，使得 a \neq \tau 或 u \neq s，如果 s \xrightarrow{a} u，则 t \xrightarrow{a} u。

### Definition 8.4.9 (重写系统) 重写系统由以下一步归约组成。令 g 和 h 为转换系统。

- (i) 在 g 中收缩一对双重状态 s 和 t：转换系统 h 由从 g 中将所有指向 s 的转换替换为指向 t 的转换，并从转换系统中移除 s 及其所有出边转换而得到。由于 g 和 h 都嵌入于底层转换系统空间中，这意味着 g 和 h 各自拥有自己的状态集，但 g 中排除 s 的状态与 h 的状态之间存在一个双切，该双切在将 g 中的状态 s 和 t 视为相同时，保持转换和终止选项。
- (ii) 在 g 中收缩一个显式惰性转换 s \xrightarrow{\tau} t：转换系统 h 由从 g 中将所有指向 s 的转换替换为指向 t 的转换，并从转换系统中移除 s 及其所有出边转换而得到。与前一种情况一样，这意味着 g 中排除 s 的状态与 h 的状态之间存在一个双切，该双切在将 s 和 t 视为相同时，保持转换和终止选项。

与定义 2.4.3（一步归约）和 2.4.4（归约关系）一致，重写步骤用 \mapsto 表示，重写序列由归约关系 \mapsto^* 捕获。

### Definition 8.4.10 (转换系统的项) 定义了一个函数 \langle . \rangle，它将一个转换系统与一个闭合 BSP_\tau(A)-项关联如下。令 r 为（转换系统的）根状态。

\langle r \rangle = \left\{ \begin{aligned} \sum_{r \xrightarrow{s}} a.\langle s \rangle & \quad \text{if } r \not\downarrow, \\ \sum_{r \xrightarrow{s}} a.\langle s \rangle + 1 & \quad \text{if } r \downarrow. \end{aligned} \right.

注意，此定义仅对无环正规转换系统有定义。从定义中可以立即得出，同构转换系统关联的闭合项是相同的，因此在 BSP\(_\tau\)(A) 中可导相等。

### Corollary 8.4.11 对于转换系统 \(g\) 和 \(h\)，如果 \(g \cong h\)，则 BSP\(_\tau\)(A) \(\vdash (g) = (h)\)。

定义 8.4.9 中的转换系统重写系统具有以下属性：

- (i) 重写系统的范式是转换系统范式。可以证明，任何具有分支双相似状态的无环正规转换系统至少有一对状态，这对状态要么构成一对双重状态，要么构成一个有意义的惰性 \(\tau\)-转换。任何最接近（成功或不成功）终止的两个双相似状态都是一对双重状态或（一个有意义的惰性转换）。因此，这样的转换系统不是重写系统的范式。此外，任何无环转换系统在重写过程中保持无环。因此，重写系统的任何范式都没有分支双相似状态和 \(\tau\)-环，这意味着它处于转换系统范式中。
- (ii) 每个重写步骤保持根分支双相似性。也就是说，对于任何转换系统 \(g\) 和 \(h\)，

如果 \(g \mapsto h\)，则 \(g \leftrightarrow_{rb} h\)。 (8.4.1)

从 \(g \mapsto h\) 可得，存在状态 \(s\) 和 \(t\)，使得 \(s\) 和 \(t\) 是双重状态，或者存在一个有意义的惰性转换 \(s \xrightarrow{\tau} t\)，且 \(h\) 是通过将 \(s\) 的所有入边转换替换为 \(t\) 的入边转换，随后从 \(g\) 中移除 \(s\) 及其所有相关转换而得到的结果。令 \(R\) 为定义 8.4.9（重写系统）中提到的 \(g\) 减去 \(s\) 的状态与 \(h\) 的状态之间的双切。那么，关系 \(\{(s, R(t))\} \cup R\) 显然是 \(g\) 和 \(h\) 之间的一个根分支双模拟关系。因此，\(g \leftrightarrow_{rb} h\)。





- (iii) 每个迁移系统相对于重写系统都有一个唯一的范式（同构意义下）。

假设迁移系统 g 相对于重写系统有两个范式，记为 h 和 h'。那么，根据上文第 (i) 项，这意味着 h 和 h' 是迁移系统范式。根据属性 (8.4.1)，可得 g <->_rb h 且 g <->_rb h'。因此，也有 h <->_rb h'。于是，根据引理 8.4.7，h >= h'。

现在，可以证明以下属性。

### 引理 8.4.12 每个重写步骤都对应理论中的一个证明。对于任意迁移系统 g 和 h，若 g -> h，则 BSP_T(A) |- (g) = (h)。

证明 将 g 重写为 h 是由于双态收缩或明显惰性迁移的收缩所致。假设涉及的状态为 s 和 t。迁移系统 h 是通过将 g 中 s 的所有入边迁移移至 t 并删除 s 得到的。令 R 为定义 8.4.9（重写系统）中提到的 g 去掉 s 的状态与 h 的状态之间的双射。可以证明，对于 A_T 中的任意 a，BSP_T(A) |- a(s) = a.(t) = a.(R(t))。当 s 和 t 是一对双态时，这显然成立，因为 s 和 t 的出边迁移具有相同的标签和目标状态，且 R(t) 在状态同构意义下具有相同的出边迁移，而且 s、t 和 R(t) 具有相同的终止选项。当 s -> t 是明显惰性迁移时，s 的所有出边迁移也是 t 的出边迁移。此时，BSP_T(A) |- a(s) = a.(t, (t) + p) 且 BSP_T(A) |- (t) = p + q，其中 p 是应用 (t) 到 s 而不包含该明显惰性迁移的结果，q 表示 t 的出边迁移。于是，BSP_T(A) |- a(s) = a.(t, (t) + p) = a.(t, (p+q) + p) = a.(p+q) = a.(t)。由于 R(t) 与 t 同构，在此种情况下，根据推论 8.4.11，对于 A_T 中的任意 a，也有 BSP_T(A) |- a(s) = a.(t) = a.(R(t))。

对于不在根状态 g 和状态 s 之间的状态 v，显然 (v) == (R(v))，即这些项在语法上相等（因此也可推导相等）。对于除 s 外的任何其他状态 v，通过对状态 s 的距进行归纳，可以证明 BSP_T(A) |- (v) = (R(v))。

- v 与 s 之间的距为一。假设，[w↓] 表示若 w 是终止状态则为 1，否则为 0。那么，

BSP_T(A) |-
(v) = \sum_{v \xrightarrow{a} t} a.(s) + \sum_{v' \xrightarrow{}, v' \neq s} a.(v') + [v \downarrow]
= \sum_{v \xrightarrow{a} t} a.(t) + \sum_{v' \xrightarrow{}, v' \neq s} a.(v') + [v \downarrow]
= \sum_{R(v) \xrightarrow{} R(t)} a.(R(t)) + ...
= \sum_{R(v) \xrightarrow{} R(t)} a.(R(v')) + [R(v) \downarrow]
= { R(v) | R(v') , v' \neq t }

- v 与 s 之间的距大于一。通过归纳，对于所有满足存在某个 a 使得 v -> w 的状态 w，BSP_T(A) |- (w) = (R(w))。那么，
BSP_T(A) |- (v) = \sum_{v \xrightarrow{a} w} a.(w) + [v \downarrow]
= \sum_{v \xrightarrow{a} w} a.(R(w)) + [v \downarrow]
= \sum_{R(v) \xrightarrow{} R(w)} a.(R(w)) + [R(v) \downarrow]
= R(v) \xrightarrow{} R(w)
= { R(v) }

这一最后结果还意味着 BSP_T(A) |- (g) = <R(g)> = (h)，从而完成证明。

迄今为止，本书中封闭项既用于指代等式理论中的语法对象，也用于指代在运行语义中从它们得到的迁移系统。在本节余下部分，有必要区分封闭项的这两种含义。因此，令 [[p]] 表示通过本节前面定义的 BSP_T(A) 项推导系统从封闭 BSP_T(A)-项 p 得到的迁移系统。

### 引理 8.4.13 对于封闭 BSP_T(A)-项 p，BSP_T(A) |- ([[p]]) = p。

证明 通过对项 p 的结构进行归纳；参见练习 8.4.4。

最后，可以建立所需的基完备性结果。

### 证明（定理 8.4.5（基完备性））。

令 p 和 q 为封闭 BSP_T(A)-项。假设 P(BSP_T(A)) /_tb |= p = q。那么，根据定义，[[p]] ~=_rb [[q]]。令 g 和 h 分别为迁移系统 [[p]] 和 [[q]] 相对于定义 8.4.9（重写系统）的重写系统的唯一范式：

[[P]] -> g 且 [[Q]] -> h。
那么，作为属性 (8.4.1) 的直接结果，[[P]] <->tb g 且 [[Q]] <->tb h。
由于 [[P]] <->tb [[Q]]，<->tb 的性质蕴含 g <->tb h。
由于 g 和 h 相对于重写系统处于范式，并且它们也是根分支双相似，根据引理 8.4.7，可得 g 和 h 同构：g ≅ h。因此，根据推论 8.4.11，BSPτ(A) |- (g) = (h)。

使用引理 8.4.12，从 [[P]] -> g 和 [[Q]] -> h 可得 BSPτ(A) |- ([[P]]) = (g) 且 BSPτ(A) |- ([[Q]]) = (h)。那么，
BSPτ(A) |- P = ([[P]]) = (g) = (h) = ([[Q]]) = Q，
其中第一个和最后一个等式源于引理 8.4.13。

## 练习

- 8.4.1 绘制以下各对进程项关联的迁移系统，并为每对迁移系统构建一个根分支双模拟。
  - (a) a.(τ.b.1 + b.1) 和 a.b.1；
  - (b) a.(τ.(b.1 + c.1) + b.1) 和 a.(b.1 + c.1);
  - (c) a.(τ.(b.1 + τ.b.1)) 和 a.b.1。

- 8.4.2 考虑练习 8.2.5 中引入的根弱双相似性。证明根弱双相似性是项代数 BSPτ(A) 上的一个合同。

- 8.4.3 在上一练习的基础上，证明以下结论，对所有封闭 BSPτ(A)-项 p, q：
  - (a) τ.p + p 与 τ.p 根弱双相似；
  - (b) a.(τ.p + q) 与 a.p + a.(τ.p + q) 根弱双相似。
  - 这些项对也是根分支双相似吗？请说明你的理由。

- 8.4.4 证明引理 8.4.13。

## 8.5 BSPτ(A) 的一些扩展

本节介绍了 BSPτ(A) 的扩展，增加了用于抽象、封装和投影的有用算子。此外，还考虑了进程代数 CSP 的选择算子。处理方式简洁，扩展遵循与之前相同的思路。然而，为了证明这些扩展理论的各种结果，不能使用第 3.2 节的结果，因为那些结果假设强双相似性作为底层语义等价。因此，在下一小节中，列出了所有相关命题和定理，并以练习的形式要求证明。建议感兴趣的读者查阅第 4 章中不使用第 3.2 节框架的证明。本节结果的预期证明遵循相同思路。在第 5.5.2 节、8.5.3 节和 8.5.4 节中，主要结果进行了总结，但出于简洁原因未明确列出。

### 8.5.1 抽象

回顾第 7.6 节中两位缓冲区的计算。推导表明，两位缓冲区可以看作两个一位缓冲区的组合，如图 7.3 所示。推导的最后一步使用了跳过算子来跳过内部动作的执行。然而，如前面本章引言中已解释，将内部动作重命名为不可观察的静默动作更为优雅。与跳过内部动作不同，这种重命名保留了选择时刻。本小节介绍这种重命名为静默动作的方法，称为 *抽象* 或 *隐藏*。

进程理论 BSP_r + ABS(A) 是进程理论 BSP_r(A) 的扩展，增加了一族抽象或隐藏算子 \tau_I，针对每个 I \subseteq A。集合 I 包含需要抽象的原子动作。表 8.2 中的公理密切反映了操作直觉：所有需要隐藏原子动作（a \in I）的前缀算子 a.- 的出现都被 \tau-前缀算子替换。

(BSP_r + ABS)(A)
BSP_r(A):
一元：(\tau_I)_{I \subseteq A}:
x, y:

| 方程 | 条件 | 标签 |
| :--- | :--- | :--- |
| \tau_I(1) = 1 | | T11 |
| \tau_I(0) = 0 | | T12 |
| \tau_I(a.x) = a.\tau_I(x) | 若 a \notin I | T13 |
| \tau_I(a.x) = \tau_I(x) | 若 a \in I | T14 |
| \tau_I(x + y) = \tau_I(x) + \tau_I(y) | | T15 |

表 8.2. 抽象公理（a \in A_r, I \subseteq A）。

从表 8.2 中的公理紧密遵循 BSP_r(A) 项的结构这一观察出发，可以轻易得出：所有抽象算子的出现都可以被消除。




**定理 8.5.1（消去）** 对于每个 (BSP$_r$ + ABS)(A)-项 $p$，存在一个闭式 BSP$_r$(A)-项 $q$，使得 (BSP$_r$ + ABS)(A) $\vdash p = q$。

**证明** 练习 8.5.5。$\square$

该理论还允许预期的保守性结果。

**定理 8.5.2（保守基扩展）** 理论 (BSP$_r$ + ABS)(A) 是进程理论 BSP$_r$(A) 的保守基扩展。

**证明** 练习 8.5.6。$\square$

项模型基于理论 (BSP$_r$ + ABS)(A) 的项代数，$\mathbb{P}((\text{BSP}_r + \text{ABS})(A)) = \mathbb{C}((\text{BSP}_r + \text{ABS})(A))$，$+$，$(\cdot)_a \rightarrow_a \in_a$，$\tau_I$，$(\cdot)_{/I} \subseteq A$，$0$，$1$)。(BSP$_r$ + ABS)(A) 的项推演系统是通过在 BSP$_r$(A) 的项推演系统基础上添加抽象算子的推演规则（如表 8.3 所定义）获得的。第一条推演规则意味着，对进程应用抽象不会改变其终止行为。第二条推演规则简单说明，未被抽象的所有行为仍然存在。第三条推演规则说明，集合 $I$ 中出现的所有动作名称都通过用静默步骤替换它们而变得不可观察。

| 规则 |
| :--- |
| $\underline{TD((\text{BSP}_r + \text{ABS})(A))}$ |
| $TD3((\text{BSP}_r(A))$; |
| $\text{unary: } (\tau_I)_{I \subseteq A}:$ |
| $x, x':$ |
| $\frac{x \downarrow}{\tau_I(x) \downarrow} \quad \frac{x \xrightarrow{a} x' \quad a \notin I}{\tau_I(x) \xrightarrow{a} \tau_I(x')} \quad \frac{x \xrightarrow{a} x' \quad a \in I}{\tau_I(x) \xrightarrow{\tau} \tau_I(x')}$ |

表 8.3. (BSP$_r$ + ABS)(A) 的项推演系统（其中 $a \in A_\tau$，$I \subseteq A$）。

**命题 8.5.3（一致性）** 根分支双模相似性是 $\mathbb{P}((\text{BSP}_r + \text{ABS})(A))$ 上的一致性。

**证明** 练习 8.5.7。$\square$

**定义 8.5.4（$(\text{BSP}_r + \text{ABS})(A)$ 的项模型）** 理论 $(\text{BSP}_r + \text{ABS})(A)$ 的项模型是商代数 $\mathbb{P}((\text{BSP}_r + \text{ABS})(A)) / \leftrightarrow_{b,b}^{\tau}$。

**定理 8.5.5（可靠性）** 理论 (BSP$_r$ + ABS)(A) 是 P((BSP$_r$ + ABS)(A))/\approx_{tb} 的可靠公理化，即，P((BSP$_r$ + ABS)(A))/\approx_{tb} \equiv (BSP$_r$ + ABS)(A)。

*证明 练习 8.5.8.*

**定理 8.5.6（基完备性）** 理论 (BSP$_r$ + ABS)(A) 是项模型 P((BSP$_r$ + ABS)(A))/\approx_{tb} 的基完备公理化，即，对于任何闭式 (BSP$_r$ + ABS)(A)-项 p 和 q，P((BSP$_r$ + ABS)(A))/\approx_{tb} $\vdash p = q$ 蕴含 (BSP$_r$ + ABS)(A) $\vdash p = q$。

*证明 练习 8.5.9.*

### 8.5.2 封装

在第 6 章中，引入了封装算子以阻止某些动作的执行。在第 7 章中，该算子已被用于强制某些动作进行通信。本节讨论了将此类封装算子扩展到进程理论 BSP$_r$(A)。进程理论 BSP(A) 和 BSP$_r$(A) 之间唯一相关的区别是 $\tau$-前缀算子。此前，假设 $H \subseteq A$。现在，应当决定是否也允许阻塞内部动作，即是否应允许 $H$ 包含 $\tau$。

**示例 8.5.7（封装与静默步骤）** 假设允许阻塞内部动作。考虑进程项 $\partial_{\tau\{r\}}(a \cdot \tau \cdot 1)$。如果允许阻塞静默动作，则可通过使用表 6.8 中的封装公理建立以下等式：

$\partial_{\tau\{r\}}(a \cdot \tau \cdot 1) = a \cdot 0.$

然而，也可以推导出

$\partial_{\tau\{r\}}(a \cdot \tau \cdot 1) = \partial_{\tau\{r\}}(a \cdot a) = a \cdot 1.$

通过首先应用表 8.1 的分支公理（或其衍生形式）。因此，允许封装内部步骤会导致恒等式

$a \cdot 0 = a \cdot 1.$

因此，允许封装内部动作会导致一种将成功和不成功终止视为等价的进程理论，因此它不是 BSP$_r$(A) 的保守（基）扩展。

## 8.5 BSP_T(A) 的一些扩展

如示例所示，不希望允许封装内部步骤。因此，要阻塞的动作名称集合仍必须是 H 的子集：\( H \subseteq A \)。理论 (BSP_T + DH)(A) 正好是表 6.8 中的 (BSP + DH)(A)（但假设 \( a \in A_\tau \)）与表 8.1 中的理论 BSP_T(A) 的并集。

封装算子可以从闭式 (BSP_T + DH)(A)-项中消去，以得到可推导相等的闭式 BSP_T(A)-项。进程理论 (BSP_T + DH)(A) 此外是 BSP_T(A) 的保守基扩展。(BSP_T + DH)(A) 的项推演系统是 (BSP + DH)(A)（表 6.10）和 BSP_T(A) 的项推演系统的并集，其中 \( a \in A_\tau \)。理论 (BSP_T + DH)(A) 是所得项模型 \(\mathbb{P}((BSP_T + DH)(A))/\leftrightarrow_{tb,b}\) 的可靠且基完备公理化。

### 8.5.3 投影

进程理论 (BSP_T + PR)(A) 是 BSP_T(A) 与投影算子族 \(\pi_n\)（每个自然数 \( n \) 一个）的扩展。为了使 \((BSP_T + PR)(A)\) 成为 \(BSP_T(A)\) 的保守基扩展，不可能简单地采用表 4.5 中 \((BSP + PR)(A)\) 的公理并设 \( a \in A_\tau \)。这可以如下说明。考虑以下推导，在 \(BSP_T(A)\)-项上应用 \((BSP + PR)(A)\) 的公理：

```
\pi_1(a.\tau.1) = a.\tau_0(\tau.1) = a.0
```

与

```
\pi_1(a.\tau.1) = \pi_1(a.1) = a.\tau_0(1) = a.1.
```

因此，如同示例 8.5.7（封装与静默步骤）中一样，可以推导出 \( a.0 = a.1 \)。由于这是闭式 \(BSP_T(A)\)-项之间的恒等式，但在 \(BSP_T(A)\) 中不可推导，因此 \(BSP_T + PR)(A)\) 不能拥有公理 \(\pi_0(\tau.x) = 0\)。出于类似原因，公理 \(\pi_{n+1}(\tau.x) = \tau.\pi_n(x)\) 也是不可接受的。

$(BSP_T + PR)(A)$ 的公理是带有 $a \in A_\tau$ 的 $BSP_T(A)$ 的公理、带有 $a \in A$ 的 $(BSP + PR)(A)$ 的公理，以及表 8.4 中提出的附加公理。

理论 \((BSP_T + PR)(A)\) 允许一个消去结果，指出投影算子可以从闭式 \((BSP_T + PR)(A)\)-项中消去。理论 \((BSP_T + PR)(A)\) 也是 \(BSP_T(A)\) 的保守基扩展。

$(BSP_T + PR)(A)$ 的项推演系统由带有 $a \in A_\tau$ 的 $BSP_T(A)$ 项推演系统的推演规则、带有 $a \in A$ 的 $(BSP + PR)(A)$ 的推演规则（表 4.6），以及附加的

| 公理 | 名称 |
|-------|------|
| $\pi_n(\tau.x) = \tau.\pi_n(x)$ | PR6 |

表 8.4. 带投影的 BSP_T(A)（$n \in \mathbb{N}$）。

表 8.5 中给出的推演规则。理论 (BSP_T + PR)(A) 是项模型 $\mathbb{P}((\text{BSP}_T + \text{PR})(A)) / =_{\tau}$ 的可靠且基完备公理化。

| 规则 |
|------|
| $\frac{x \xrightarrow{\tau} x'}{\pi_n(x) \xrightarrow{\tau} \pi_n(x')}$ |

表 8.5. (BSP_T + PR)(A) 的项推演系统（其中 $n \in \mathbb{N}$）。

请注意，在存在投影算子的情况下，可以考虑 (BSP_T + PR)(A) 的射影极限模型，类似于第 5.10 节中介绍的理论 (BSP + PR)(A) 的模型。结果表明，射影序列及其导出模型的概念可以调整到当前带有静默步骤的设置中。然而，在带有抽象算子的设置中，这样的模型是不可能的，因为抽象算子无法定义在射影序列上。练习 8.5.12 进一步探讨了这一点。

### 8.5.4 CSP 中的非确定性

在 (Hoare, 1985) 的 CSP 框架中，双模相似性不是首选的等价概念，而是失败等价，将在第 12.2 节中考虑。结果，定律 a.x + a.y = a.(tau.x + tau.y) 在 CSP 中成立，这意味着所有非确定性都可以归约为静默非确定性（静默步骤之间的非确定性选择）。

CSP 有两个选择算子：方形表示非确定性或内部选择，以及方形表示外部选择。内部选择算子表示一种不能受环境（其他


## 8.5 BSP_\tau(A)的一些扩展

并行进程) 并在当前设置中可由定义公理简单定义

```
x \sqcap y = \tau.x + \tau.y.
```

在当前上下文中，以根分支双模等价作为语义等价时，\square 的定义更为微妙。它表示一种可以受环境影响的选择。如果算子的参数具有初始静默非确定性，则这些静默步骤可以在不做出选择的情况下执行，并且一旦出现可见动作，选择就会做出。这一直觉导致了表 8.6 中间两行的操作规则，这些规则定义了理论 (BSP_\tau \square\sqcap)(A) 的项演绎系统，即扩展了 CSP 选择算子的 BSP_\tau(A)，如下介绍。

TDS(BSP_\tau(\square\sqcap)(A))
TDS(BSP_\tau(A))

x, y, y', x':

| | | |
|---|---|---|
| | x \square y \rightarrow\tau x | x \square y \rightarrow\tau y |
| x \downarrow | x \rightarrowa x' | y \rightarrowa y' |
| x \square y \downarrow | x \square y \rightarrowa x' | x \square y \rightarrowa y' |
| y \downarrow | x \square y \rightarrowa x' \square y | x \square y \rightarrowa x' \square y |
| x \downarrow | x \rightarrowa x' | x \square y \rightarrowa x' |
| x \square y \downarrow | x \square y \rightarrowa x' | x \square y \rightarrowa x' \square y |

表 8.6. (BSP_\tau \square\sqcap)(A) 的项演绎系统（其中 a \in A）。

外部选择算子的公理化并不直接：类似于并行组成算子的情况，需要一个辅助算子。令 \sqsubseteq 表示所谓的左外部选择算子。它满足适用于外部选择左操作数的外部选择操作规则，但不满足适用于右操作数的规则，如表 8.6 的底行所示。

表 8.7 显示了理论 (BSP_\tau \square\sqcap)(A)。它除了包含非确定性选择的定义公理外，还包含使用左外部选择算子的 CSP 外部选择算子的公理化。

表 8.6 的项演绎系统可用于基于根分支双模等价为理论 (BSP_\tau \square\sqcap)(A) 提供标准项模型。基于表 8.7 的公理化，外部选择算子的交换律和结合律

BSP_\tau(A):
x, y, z:

| \sqcap | \square |
|---|---|
| x \sqcap y = \tau.x + \tau.y | x \square y = y \square x |
| 0 \sqcap x = 0 | x \square 0 = x |
| 1 \sqcap x = 1 | (x \square y) \square z = x \square (y \square z) |
| | a.x \square y = a.x |
| | \tau.x \square y = \tau.(x \square y) |
| | (x + y) \square z = x \square z + y \square z |

表 8.7. 扩展了 CSP 选择算子的 BSP_\tau(A)（其中 a \in A）。

外部选择算子可以轻易推导。此外，0 是外部选择的单位元。然而，外部选择不是幂等的。内部选择算子是交换的，但不是结合的或幂等的。它没有单位元。

基于双模等价的当前设置中 CSP 选择算子的公理化使用静默动作。一个有趣的观察是，在失败语义中有效的额外 \tau-恒等式，连同两个选择算子的存在，允许从每个表达式中消除所有 \tau 出现，参见 (Bergstra _等人_, 1987)，这意味着 CSP 可以完全不需要静默步骤。

### 练习

- 8.5.1 对于以下每个进程项，给出一个可推导相等的闭合 BSP_\tau(A)-项，尽可能消除静默步骤：
  - (a) \tau_I(a.(b.(b.d + c.d.0) + b.d.0));
  - (b) \tau_I(a.(d.(d.b + c.0) + b.1));
  - (c) \tau_{b|c}(a.b.0 + a.c.b.1);
  - (d) \tau_I(b.a.0 + a.c.b.1);
  - (e) \tau_I(a.(d.b.c.1 + b.c.0)).

- 8.5.2 证明对于任何闭合 (BSP_\tau + ABS)(A)-项 p 和任何 I, J \subseteq A，(BSP_\tau + ABS)(A) \vdash \tau_I(\tau_J(p)) = \tau_{I \cup J}(p)。

- 8.5.3 证明对于任何闭合 (BSP_\tau + DH)(A)-项 p 和任何 G, H \subseteq A，(BSP_\tau + DH)(A) \vdash \partial_H(\partial_H(p)) = \partial_{G \cup H}(p)。

- 8.5.4 给出一个例子，表明对于 n \in \mathbf{N}、I \subseteq A 和项 x，(BSP_\tau + ABS + PR)(A) \nvdash \pi_n(\tau_I(x)) = \tau_I(\pi_n(x))。

- 8.5.5 证明定理 8.5.1（抽象算子消除）。
- 8.5.6 证明定理 8.5.2（(BSP_\tau + ABS)(A) 的保守性）。
- 8.5.7 证明命题 8.5.3（同余性）。
- 8.5.8 证明定理 8.5.5（(BSP_\tau + ABS)(A) 的可靠性）。
- 8.5.9 证明定理 8.5.6（(BSP_\tau + ABS)(A) 的基完全性）。
- 8.5.10 发展理论 (BSP_\tau + DH)(A)。即，证明消除和保守性结果，并给出一个证明可靠性和基完全性的项模型。
- 8.5.11 发展理论 (BSP_\tau + PR)(A)，证明消除和保守性结果，以及标准项模型的可靠性和基完全性结果。
- 8.5.12 为理论 (BSP_\tau + PR)(A) 发展一个射影极限模型，遵循第 5.10 节的发展。同时也要调查递归原则的有效性。论证在射影序列上定义抽象算子是不可能的。
- 8.5.13 发展理论 (BSP_\tau \sqcap \sqcup)(A)，证明消除和保守性结果，以及基于根分支双模等价的标准项模型的可靠性和基完全性结果。
- 8.5.14 表明当 \tau 被视为正常动作时，理论 (BSP_\tau \sqcap \sqcup)(A) 是基于强双模等价的标准项模型的可靠公理化。（注意，任何在基于强双模等价的项模型中有效的恒等式，在基于（根）分支双模等价的项模型中也有效。）

- 8.5.15 从 (BSP_\tau \sqcap \sqcup)(A) 推导以下方程：
  - (a) x \sqcap y = y \sqcap x;
  - (b) x \sqcap y = y \sqcap x;
  - (c) x \sqcap (y \sqcap z) = (x \sqcap y) \sqcap z;
  - (d) x \sqcap 0 = x.

提供反例以表明以下方程不可推导：
  - (a) x \sqcap x = x;
  - (b) x \sqcap (y \sqcap z) = (x \sqcap y) \sqcap z;
  - (c) x \sqcap x = x;
  - (d) x \sqcap (y \sqcap z) = (x \sqcap y) \sqcap (x \sqcap z);
  - (e) x \sqcap (y \sqcup z) = (x \sqcap y) \sqcup (x \sqcap z).

## 8.6 带静默步骤的 TCP

本章发展的基本理论 BSP_\tau(A) 可以扩展为本书迄今介绍的各种特性。本节介绍进程理论 TCP_\tau(A, \gamma)，它扩展了 BSP_\tau(A)，加入顺序组成、并行组成、封装和抽象，提供了一种称为带静默步骤的通信进程理论的丰富进程理论，其中包含许多用于指定和推理进程的有用成分。理论 TCP_\tau(A, \gamma) 的公理是第 7 章进程理论 TCP(A, \gamma) 的公理（其中 a \in A_\tau 和 H \subseteq A）、上一节理论 (BSP_\tau + ABS)(A) 的公理，以及两个额外的标准并发公理 SC9 和 SC10。为便于阅读，表 8.8 完整概述了进程理论 TCP_\tau(A, \gamma) 的签名和公理。涉及静默步骤 \tau 的通信始终被假定为未定义。这在公理上由公理 SC10 捕获。（练习 8.6.8 说明了为何需要此假设。）公理 SC9 是辅助左合并算子的分支公理 B 的对应项。从公理 SC9 可以证明等式 x \parallel ((y + z) + y) = x \parallel (y + z)（参见练习 8.6.4）。TCP_\tau(A, \gamma) 相对于理论 BSP_\tau(A) 的扩展允许方便地指定通信进程，但并未增加理论的表达能力。

**定理 8.6.1（消除）** 对于任何闭合 TCP_\tau(A, \gamma)-项 p，存在一个闭合 BSP_\tau(A)-项 q，使得 TCP_\tau(A, \gamma) \vdash p = q。

**证明** 练习 8.6.9。

**定理 8.6.2（保守基扩展）** 理论 TCP_\tau(A, \gamma) 是理论 BSP_\tau(A) 的保守基扩展。

**证明** 练习 8.6.10。

**定理 8.6.3（标准并发）** 对于闭合 TCP_\tau(A, \gamma)-项，标准并发公理 SC2-SC10 可从 TCP_\tau(A, \gamma) 的其他公理推导。

**证明** 对于公理 SC2-SC8，定理 7.4.4 和 7.7.1（BCP(A, \gamma) 和 TCP(A, \gamma) 中的标准并发）的证明可推广到当前设置。两个新公理的证明通过结构归纳进行。首先证明 SC10 的结果，然后可将其用于 SC9 的证明。参见练习 8.6.3。




TCP$_r$(A, $\gamma$)

常量：0, 1;
一元：$(a.)_{a \in A_\tau}$, $(\partial_H)_{H \subseteq A}$, $(\tau_I)_{I \subseteq A}$;
二元：$+$, $\cdot$, $||$, $||_|$, $|$;
$x, y, z$;

表 8.8. 进程理论 TCP$_r$(A, $\gamma$) (with $a, b, c \in A_\tau$, $H, I \subseteq A$).

| 左公理 | 标签 | 右公理 | 标签 |
|---|---|---|---|
| $x + y = y + x$ | A1 | $x + 0 = x$ | A6 |
| $(x + y) + z = x + (y + z)$ | A2 | $0 \cdot x = 0$ | A7 |
| $x + x = x$ | A3 | $x \cdot 1 = x$ | A8 |
| $(x + y) \cdot z = x \cdot z + y \cdot z$ | A4 | $1 \cdot x = x$ | A9 |
| $(x \cdot y) \cdot z = x \cdot (y \cdot z)$ | A5 | $a \cdot x \cdot y = a \cdot (x \cdot y)$ | A10 |
| $a.(\tau.(x + y) + x) = a.(x + y)$ | B | | |
| $\partial_H(1) = 1$ | D1 | $\tau_I(1) = 1$ | TI1 |
| $\partial_H(0) = 0$ | D2 | $\tau_I(0) = 0$ | TI2 |
| $\partial_H(a.x) = 0$ 如果 $a \in H$ | D3 | $\tau_I(a.x) = a \cdot \tau_I(x)$ 如果 $a \notin I$ | TI3 |
| $\partial_H(a.x) = a \cdot \partial_H(x)$ 如果 $a \notin H$ | D4 | $\tau_I(a.x) = \tau_I(x)$ 如果 $a \in I$ | TI4 |
| $\partial_H(x + y) = \partial_H(x) + \partial_H(y)$ | D5 | $\tau_I(x + y) = \tau_I(x) + \tau_I(y)$ | TI5 |
| $x || y = y || x$ | M | | |
| $x || x = 0$ | M | | |
| $||_| x = 0$ | LM1 | $x | y = y | x$ | SC1 |
| $1 | x = 1$ | LM2 | $1 | x + 1 = 1$ | SC3 |
| $(x | y) | z = x | (y | z)$ | LM3 | $(x | y) | z = x | (y | z)$ | SC4 |
| $x | (y | z) = x | (y | z)$ | LM4 | $(x | y) || z = x | (y || z)$ | SC6 |
| $(x | y) || z = x | (y || z)$ | LM4 | $x | 0 = 0$ | SC7 |
| | | $a . x | b . y = c(x | y)$ | SC8 |
| | | $x | \tau = 0$ | SC9 |
| $a . x || y = a(x || y) + a.x$ | CM1 | $a . x | b . y = 0$ 如果 $\gamma(a, b)$ 未定义 | CM6 |
| $1 || x = x$ | CM2 | | |
| $(x + y) || z = x || z + y || z$ | CM3 | | |
| $a . x || y = a(x || y)$ | CM4 | $x || 1 = 0$ | CM5 |
| | | $a . x | b . y = c(x || y)$ 如果 $\gamma(a, b) = c$ | CM6 |

如在第 7.4 节中，可以证明一个扩展定理，该定理允许对并行组合进行推理。

### 定理 8.6.4（扩展定理）
设集合 $I \subset N$ 为自然数的有限非空集合，且对于所有 $i \in I$，$\tau_i$ 为任意 TCP$_r$(A, $\gamma$)-项。

TCP$_r$(A, $\gamma$) $\vdash ||_{i \in I} \tau_i = \sum_{i \neq j \in I} (||_{j \in J} \tau_j) (||_{i \in I \setminus J} \tau_i) + ||_{i \in I} \tau_i$.

证明 证明与前一章中扩展定理的证明相似。参见练习 8.6.11。

也与前一章理论 BCP(A, $\gamma$) 的发展一致，可以将自由合并公理和握手公理添加到理论中，分别得到理论 (TCP$_r$ + FMA)(A, $\emptyset$) 和 (TCP$_r$ + HA)(A, $\gamma$)。这两个理论各自都有扩展定理的变体。

### 定理 8.6.5（自由合并的扩展定理）
设集合 $I \subset N$ 为某些自然数的有限非空索引集合，且对于所有 $i \in I$，$t_i$ 为任意 (TCP$_r$ + FMA)(A, $\emptyset$)-项。

(TCP$_r$ + FMA)(A, $\emptyset$) $\vdash ||_{i \in I} t_i = \sum_{i \in I} t_i || (\sum_{j \in I \setminus \{i\}} || t_j) + |_{i \in I} t_i$.

证明 练习 8.6.12。

### 定理 8.6.6（握手通信的扩展定理）
设 $I \subset N$ 为某些自然数的有限非空索引集合，且对于所有 $i \in I$，$t_i$ 为任意 (TCP$_r$ + HA)(A, $\gamma$)-项。

(TCP$_r$ + HA)(A, $\gamma$) $\vdash ||_{i \in I} t_i = \sum_{i \in I} t_i || (\sum_{j \in I, j \neq i} (t_j | t_i)) || ... + |_{i \in I} t_i$.

证明 练习 8.6.13。

TCP$_r$(A, $\gamma$) 的标准项模型的发展遵循常规模式。为完整起见，相关定义和结果已总结如下。

项代数是代数 P(TCP$_r$(A, $\gamma$)) = (C(TCP$_r$(A, $\gamma$)), $+$, $\cdot$, $||$, $||$, $|$, $(a.)_{a \in A}$, $\tau$, $(\partial_H)_{H \subseteq A}$, $(\tau_I)_{I \subseteq A}$, 0, 1)。TCP$_r$(A, $\gamma$) 的项推导系统是 TCP(A, $\gamma$) 和 (BSP$_r$ + ABS)(A) 的项推导系统的并集。

### 命题 8.6.7（一致性）
根分支双模相等是代数 P(TCP$_r$(A, $\gamma$)) 上的一致性。

证明 练习 8.6.14。

### 定义 8.6.8（项模型）
TCP$_r$(A, $\gamma$) 的项模型是商代数 P(TCP$_r$(A, $\gamma$)) / $\equiv_{tb}$。

### 定理 8.6.9（健全性）
理论 TCP$_r$(A, $\gamma$) 是代数 P(TCP$_r$(A, $\gamma$)) / $\equiv_{tb}$ 的健全公理化，即 P(TCP$_r$(A, $\gamma$)) / $\equiv_{tb} \models$ TCP$_r$(A, $\gamma$)。

### 练习 8.6.15.

### 定理 8.6.10（基础完备性）
理论 TCP$_r$(A, $\gamma$) 是模型 P(TCP$_r$(A, $\gamma$)) / $\equiv_{tb}$ 的基础完备公理化，即，对于任何闭合 TCP$_r$(A, $\gamma$)-项 $p$ 和 $q$，P(TCP$_r$(A, $\gamma$)) / $\equiv_{tb} \models p = q$ 蕴含 TCP$_r$(A, $\gamma$) $\vdash p = q$。

证明 练习 8.6.16.

## 练习

- 8.6.1 设 $A = \{a, b, c\}$ 且 $\gamma(a, b) = c$ 为唯一定义的通信。从进程项 $\tau.a.b.1 || (\tau.a.1 + \tau.b.1)$ 中消除所有通信算子 $||$、$|$ 和 $|$ 的出现，并尽可能多地消除 $\tau$-前缀算子的出现。

- 8.6.2 证明以下等式，其中 $a \in A_\tau$ 且 $x, y$ 为 TCP$_r$(A, $\gamma$)-项：(a) TCP$_r$(A, $\gamma$) $\vdash (\tau.a.1 || x) = a.x$; (b) TCP$_r$(A, $\gamma$) $\vdash a.(\tau.x || y) = a.(x || y)$。

- 8.6.3 为公理 SC9 和 SC10 证明定理 8.6.3（标准并发）。

- 8.6.4 证明以下等式，其中 $x, y, z$ 为 TCP$_r$(A, $\gamma$)-项：(a) TCP$_r$(A, $\gamma$) $\vdash x || \tau.y = \tau.(x || y) + x || y$; (b) TCP$_r$(A, $\gamma$) $\vdash x || (\tau.y + z) = x || y$; (c) TCP$_r$(A, $\gamma$) $\vdash \tau || (\tau.(y + z) + y) = x || (y + z)$。

- 8.6.5 假设 $I \subseteq A$ 且 $I$ 中没有元素可以通信，即对于任何 $a \in A$ 和 $i \in I$，$\gamma(i, a)$ 和 $\gamma(a, i)$ 均未定义。证明对于所有闭合 TCP$_r$(A, $\gamma$)-项 $p$ 和 $q$：TCP$_r$(A, $\gamma$) $\vdash \tau_I(p || q) = \tau_I(\tau_I(p) || \tau_I(q))$。此外，假设 $I$ 中的元素都不是通信的结果，即对于任何 $a, b \in A$，$\gamma(a, b) \notin I$。证明对于所有闭合 TCP$_r$(A, $\gamma$)-项 $p$ 和 $q$：TCP$_r$(A, $\gamma$) $\vdash \tau_I(p || q) = \tau_I(p) || \tau_I(q)$。

- 8.6.6 证明，对于任意 TCP$_r$(A, $\gamma$)-项 $x$ 和 $y$，闭合 TCP$_r$(A, $\gamma$)-项 $p$，以及动作 $a \in A_\tau$，有 TCP$_r$(A, $\gamma$) $\vdash a.p \cdot (\tau.(x + y) + x) = a.p \cdot (x + y)$。作为推广，证明，对于任意 TCP$_r$(A, $\gamma$)-项 $x$ 和 $y$，对于任何形式为 $p = \sum_{i \in n} a_i.p_i$ 的闭合 TCP$_\tau$(A, $\gamma$)-项 $p$（其中 $a_i \in A_\tau$ 且 $p_i$ 为某些 $n \in \mathbf{N}$ 的闭合 TCP$_\tau$(A, $\gamma$)-项），有 TCP$_r$(A, $\gamma$) $\vdash p \cdot (\tau.(x + y) + x) = p \cdot (x + y)$。

- 8.6.7 设 $x, y, z$ 为 TCP$_\tau$(A, $\gamma$)-项。证明公理 B 可以从 $x \parallel (\tau.(x+z)+y) = x \parallel (y+z)$ 和 TCP$_\tau$(A, $\gamma$) 的其他公理推导出来。

- 8.6.8 考虑与 $\tau$ 的通信始终未定义的假设。证明如果没有此假设，公理 SC10 在标准项模型中不成立。考虑没有公理 SC10 且不假设与 $\tau$ 的通信不可能的理论 TCP$_\tau$(A, $\gamma$)。该理论的标准发展在哪里出错？

- 8.6.9 证明定理 8.6.1（消去）。

- 8.6.10 证明定理 8.6.2（保守基础扩展）。

- 8.6.11 证明定理 8.6.4（扩展定理）。

- 8.6.12 证明定理 8.6.5（自由合并的扩展定理）。

- 8.6.13 证明定理 8.6.6（握手通信的扩展定理）。

- 8.6.14 证明命题 8.6.7（一致性）。

- 8.6.15 证明定理 8.6.9（健全性）。

- 8.6.16 证明定理 8.6.10（基础完备性）。

- 8.6.17 将动作集 $A$ 特化为名称集 $N$、共名称集 $\bar{N}$ 和通信集 $C$，使得对于每个 $n \in N$，存在恰好一个 $\bar{n} \in \bar{N}$ 和恰好一个 $n.c \in C$。通信函数 $\gamma$ 满足 $\gamma(n, \bar{n}) = n.c$，否则未定义。现在通过以下定义公理定义 CCS 并行组合算子 $\parallel^{CCS}$，其中 $x$ 和 $y$ 为任意项：$x \parallel^{CCS} y = \tau_C(x \parallel y)$。

从扩展了该定义公理的理论 TCP$_\tau$(A, $\gamma$) 推导 CCS 扩展律（参见 (Milner, 1980; Milner, 1989)），其中 $A$ 和 $\gamma$ 如本练习中所定义。

## 8.7 迭代与发散

在第 4.6 节中，已考虑动作 $a$ 和项 $x$ 的前缀迭代 $a^*x$。静默步骤 $\tau$ 的引入意味着额外的动作前缀算子 $\tau.-$，因此自然也要看看 $\tau^*-.$，有时称为发散，捕捉它允许无限序列的 $\tau$ 动作发生的事实。理论 BSP$_\tau^*$(A) 是第 4.6 节的理论 BSP$^*$(A) 与 BSP$_\tau$(A) 的并集，并扩展了 $\tau$-前缀迭代；参见表 8.9。




BSP*_r(A)的项推演系统只是BSP*(A)的项推演系统，但加上了a ∈ A_r。

| BSP*_r(A) |
| BSP*(A), BSP_r(A) |
| 一元: τ* : - |
| - |

表 8.9. 进程理论 BSP*_r(A).

![](img/619ff34883e27f18a1edbc94b2635249_298_0.png)

图 8.10. τ*1.

然而，关于τ前缀迭代还可以说更多。考虑图 8.10 中描绘的进程 τ*1。该进程与进程 1 分支双相似（但不是根分支双相似）。这表明 τ 循环可以被移除。由于标准项模型基于根分支双相似性，在项模型中，只有根处的 τ 循环可以被完全移除；根处的 τ 循环可以被归约为单个 τ 步。这一事实可以作为公平迭代公理来捕捉；参见表 8.10。可以证明，参见练习 8.7.1，公平迭代公理蕴含 (BSP*_r + FI)(A) ⊢ a.p · τ*x = a.p · x，对所有 (BSP*_r + FI)(A)-项 x 和闭合 (BSP*_r + FI)(A)-项 p 成立。公平迭代公理表明 τ 前缀迭代行为公平，即不会发生无限的 τ 步序列，换句话说，不会发生发散。然而，需要强调的是，公平迭代公理恰好在以根分支双相似性作为底层等价关系的 BSP*_r(A) 的标准项模型中成立，这意味着该模型也是 (BSP*_r + FI)(A) 的模型。存在其他 BSP*_r(A) 模型，其中公平迭代不成立，这意味着这些模型不是 (BSP*_r + FI)(A) 的模型。

| (BSP*_τ + FI)(A) |
| BSP*_τ(A) |
| - |
| x: τ.x·τ.x = τ.x   FI |

表 8.10. 公平迭代。

### 定义 8.7.1 (带显式发散的分支双相似性)

迁移系统空间状态集合 $S$ 上的二元关系 $R$ 是 *带显式发散的分支双模拟关系*，当且仅当 $R$ 是 $S$ 上的分支双模拟关系，并且此外满足以下条件：

- (i) 对于所有状态 $s, t \in S$，每当 $(s, t) \in R$ 且 $s \xrightarrow{\tau}_0 \xrightarrow{\tau}_1 s_1 \cdots$ 是一条无限 $\tau$-路径，使得对所有 $i \in \mathbf{N}$ 都有 $(s_i, t) \in R$，那么存在状态 $t_0, t_1, \dots$ 使得 $t \xrightarrow{\tau}_0 \xrightarrow{\tau}_1 \cdots$ 且对所有 $i, j \in \mathbf{N}$ 都有 $(s_i, t_i) \in R$：

- (ii) 反之，对于所有状态 $s, t \in S$，每当 $(s, t) \in R$ 且 $t \xrightarrow{\tau}_0 \xrightarrow{\tau}_1 t_1 \cdots$ 是一条无限 $\tau$-路径，使得对所有 $i \in \mathbf{N}$ 都有 $(s, t_i) \in R$，那么存在状态 $s_0, s_1, \dots$ 使得 $s \xrightarrow{\tau}_0 \xrightarrow{\tau}_1 s_1 \cdots$ 且对所有 $i, j \in \mathbf{N}$ 都有 $(s_{ij}, t_i) \in R$。

这个定义可能看起来非常严格，但实际上并非如此。如前所述，可以为这一概念定义根化条件，从而使带显式发散的根分支双相似性成为项代数上的合格关系。结果，得到了一个 $\text{BSP}^*_\tau(A)$ 模型，其中公平迭代公理不成立；发散不能被抽象掉。

也可以采取另一种方式，将发散视为混沌。这是一种极端观点，它认为一旦可能出现发散行为，就无法对进程说出更多内容，也无法进行任何观察。这意味着任何带发散的进程都与只能执行内部动作的完全任意进程（称为 *混沌进程*）被识别。这种情况由表 8.11 给出的公理来表征。

### 命题 8.7.2 (混沌)

以下等式可从理论 $(\text{BSP}^*_\tau + \text{CH})(A)$ 推导出来，对任何 $(\text{BSP}^*_\tau + \text{CH})(A)$-项 $x$ 和 $y$ 成立。

- (i) $\tau^* x = x = \tau^* 0$;
- (ii) $\tau^* x + y = \tau^* 0$.

| (BSP*_r + CH)(A) |
| BSP*_r(A) |
| - |
| x: τ*x = τ*0   CH |

表 8.11. 灾难性发散。

证明 推导过程如下，其中第二个推导在第二步使用了第一个等式。(BSP*_r + CH)(A) ⊢

- (i) τ*x = x + τ.τ*x = x + x + τ.τ*x = x + τ*x = x + x + τ*0;
- (ii) τ*x + y = τ*0 + y = τ*0 = τ*0.

该命题（特别是第二个等式）将进程 τ*x 表征为混沌，这使得对后续或替代进程行为的任何确定都变得不可能。BSP*_r(A) 的标准项模型不验证混沌公理 CH，但可以找到理论 BSP*_r(A) 的一个满足该公理的模型，因此它是 (BSP*_r + CH)(A) 的模型（参见练习 8.7.6）。

## 练习

- 8.7.1 证明公平迭代公理可用于证明 (BSP*_r + FI)(A) ⊢ a·p . τ*x = a·p . x，对所有 (BSP*_r + FI)(A)-项 x 和闭合 (BSP*_r + FI)(A)-项 p 成立。作为推广，证明 (BSP*_r + FI)(A) ⊢ τ*p . x = p . x，对所有 (BSP*_r + FI)(A)-项 x 和形式为 ∑_{i<n} a_i . p_i 的闭合项 p（其中 a_i ∈ A_τ，且 p_i 为闭合项，某个 n ∈ N）成立。

- 8.7.2 在迁移系统中，发散状态是指可以进行无限 τ 步序列的状态。找出两个迁移系统，它们通过仅将发散状态与发散状态相关联的分支模拟而分支双相似，但这些迁移系统不带显式发散的分支双相似。

- 8.7.3 验证带显式发散的根分支双相似性是 BSP*_r(A) 项代数上的合格关系。验证由此得到的商代数是 BSP*_r(A) 的模型，但该代数不验证公平迭代公理 FI（因此不是 (BSP*_r + FI)(A) 的模型）。

- 8.7.4 公平迭代公理的一个较弱版本是方程 \(\tau^*.\tau.x = \tau.x\)，它仅移除所谓的 *不稳定* 发散（即，发散只能通过以静默步开始的进程来逃离）。证明公平迭代公理蕴含该方程。另一方面，尝试构造一个 BSP*_r 模型，使其满足该方程但不满足公平迭代公理。

### 8.7.5 证明 (BSP*_r + CH)(A) ⊢

- (a) τ*.(x + y) = τ*x + τ*y;
- (b) τ*τ.x + y = τ*.x.

### 8.7.6 构造 (BSP*_r + CH)(A) 的一个模型。

## 8.8 递归与公平抽象

前一节说明递归行为和静默行为构成了一个有趣的组合。本节探讨将一般递归扩展到一般理论 TCP_r(A,γ) 中。

在任何涉及递归的上下文中，一个关键概念是守护性概念。在第 5 章中，项中递归变量的出现被定义为守护的，如果它出现在形式为 a.s 的子项中，其中 a ∈ A 是某个动作，s 是某个项。现在添加了前缀算子 τ._.，应当讨论该算子是否也可以作为递归变量的守护。

为此，考虑递归方程 X = τ.X。考虑第 8.6 节中 TCP_r(A,γ) 的项模型，对于任何闭合 TCP_r(A,γ)-项 p，所有过程 [X]_{p,↔_{ab}} 都是 X 的解，因为 τ.X p ↔_{ab} τ.X p。因此，静默步不能被视为递归变量出现的守护。

同样，如第 8.5.1 节所引入的抽象算子，在考虑递归时（特别是守护性）可能会引起问题。

### 示例 8.8.1 (直接从守护抽象)

考虑递归规范 E = {X = i.τ_i(X)}，其中 i ∈ I。根据先前给出的守护性定义，这个递归规范是守护的。尽管如此，这个方程有许多不同的解：对于所有不在 I 中的不同动作 a 和 b，过程 [τ.a.1]_{↔_{ab}} 和 [τ.b.1]_{↔_{ab}} 都是 X 的解。这个问题的原因是抽象算子的出现，它之所以有问题是因为它抽象了一个作为递归变量守护的原子动作。

### 示例 8.8.2 (间接从守护抽象)

考虑递归规范 E = {X = i.τ_i(X)}，其中 i ∈ I。虽然最初，动作 i



作为右侧出现的$X$的守护条件，所有后续的$i$出现都被抽象掉，因为对$X$的递归调用位于抽象算子的作用域内。此外，这个递归规范有许多解。例如，对于不在$I$中的不同的$a$和$b$，过程$[i.a.1]_{\bowtie \tau_b}$和$[i.b.1]_{\bowtie \tau_b}$是$X$的解。

这些困难使得有必要限制守护性的概念。只有当递归规范可以通过应用理论的方程和公理转化为一种形式，其中右侧的所有变量都由不同于$\tau$的原子动作守护，且不出现抽象算子时，才会被称为被守护。以下定义替换了定义5.5.5（守护性，第1部分）的相应部分。定义5.5.5和5.5.8（守护性，第1部分和第2部分）的其他部分不变地适用于当前上下文。

### 定义 8.8.3 (TCP_rec(A, γ)中的守护性)

在TCP_rec(A, γ)-项$s$中，变量$x$的一次出现是*被守护的*当且仅当$s$中不出现抽象算子，且$x$出现于形式为$a.t$的子项中，其中$a \in A$为某个动作（即不等于$\tau$），$t$为TCP_rec(A, γ)-项。

使用这个受限的守护性定义，可以建立熟悉的结果。扩展了递归常量的理论的项模型定义与之前相同。证明留给读者。它们遵循本书前面给出的类似证明以及(Baeten et al., 1987b)中的证明思路。

### 定理 8.8.4 (RDP的有效性)

递归原则RDP在标准项模型中无效，但在扩展了递归常量的理论的项模型中有效：P(TCP_t(A, γ)) / ≃_τb ⊭ RDP 且 P(TCP_rec(A, γ)) / ≃_τb ⊨ RDP。

### 定理 8.8.5 (RDP-的有效性)

原则RDP-在标准项模型中无效，但在带有递归常量的项模型中有效：P(TCP_t(A, γ)) / ≃_τb ⊭ RDP- 且 P(TCP_rec(A, γ)) / ≃_τb ⊨ RDP-。

### 定理 8.8.6 (RSP的有效性)

递归原则RSP在有和没有递归常量的项模型中都有效：P(TCP_t(A, γ)) / ≃_τb ⊨ RSP 且 P(TCP_rec(A, γ)) / ≃_τb ⊨ RSP。

理论TCP_rec(A, γ)与投影算子的扩展，用于制定递归原则AIP和AIP-，可以按照第8.5.3节所述的方式获得。

### 定理 8.8.7 (AIP的有效性)

递归原则AIP在标准项模型中有效，但在带有递归常量的项模型中无效：P((TCP_r + PR)(A, γ)) /_{\leftrightarrow_{tb}} \models AIP 且 P((TCP_r + PR)_{rec}(A, γ)) /_{\leftrightarrow_{tb}} \not\models AIP。

### 定理 8.8.8 (AIP^-的有效性)

原则AIP^-在有和没有递归常量的项模型中都有效：P((TCP_r + PR)(A, γ)) /_{\leftrightarrow_{tb}} \models AIP^- 且 P((TCP_r + PR)_{rec}(A, γ)) /_{\leftrightarrow_{tb}} \models AIP^-。

回顾一下，AIP^-要求所考虑的两个项中至少有一个是被守护的。在建立AIP^-的有效性过程中，需要以下定理。它刻画了被守护递归规范的一个解，换句话说，一个可定义过程（参见定义5.7.5）。因此，它替换了定理5.7.7（带有无声步骤的理论中可定义于BSP(A)的过程），并提供了AIP^-表述中由被守护项指定的过程的性质。一个迁移系统被称为无发散的，当且仅当从系统的任何状态都不能进行一系列连续的$\tau$-步骤。在根分支双模相似下的迁移系统等价类，即当前上下文中的一个过程，是无发散的，当且仅当至少有一个元素是。

### 定理 8.8.9 (可定义于TCP_r(A, γ)的过程)

过程代数P((TCP_rec(A, γ)) /_{\leftrightarrow_{tb}}中的一个过程可定义于TCP_r(A, γ)，当且仅当它包含一个作为元素的迁移系统，该系统既是有限分支的又是无发散的。

该结果的证明可见(Baeten et al., 1987b)。应强调，该定理指出需要一个同时具有这两个性质的迁移系统。并非一个过程可定义当且仅当它是有限分支且无发散的。后者将允许等价类中的一些迁移系统是有限分支的，另一些是无发散的，但没有单一的迁移系统既是有限分支又是无发散的。例如，考虑使用符号4.6.6中的k重动作前缀的未被守护递归规范，其对每个自然数n都有方程X_n = \tau.X_{n+1} + \sum_{0 \le j \le n} a^j .a。通过操作规则得到的X_0的迁移系统是有限分支但不是无发散的，而在去除初始步骤后的所有$\tau$-步骤后，得到一个根分支双模相似的迁移系统，它是无发散但不是有限分支的。因此，包含这两个迁移系统等元素的过程既是有限分支又是无发散的，但它不可定义于TCP_r(A, γ)。

让我们更仔细地观察在（根）分支双模相似下无法移除的带有发散的迁移系统。例如，考虑未被守护的递归规范E = {X_n = τ.X_{n+1} + a^n | n ∈ N}。与递归变量X_0对应的迁移系统具有发散，且在分支双模相似下无法移除任何τ-步骤，所有状态都不同。尽管如此，包含X_0的迁移系统的过程在BSP_rec(A)（因此也在TCP_rec(A, γ)）中是可表达的，如定义5.7.2（表达性）所定义。这由递归规范E所证明。然而，该过程不可定义于BSP(A)或TCP(A, γ)，因为这将与上面的定理8.8.9矛盾。这意味着它不是相应签名上被守护递归规范的解（再次参见(Baeten et al., 1987b)）。然而，可以做的是如下。考虑被守护的递归规范F = {Y_i = i.X_{i+1} + a^i | i ∈ N}，其中i ∈ A是某个原子动作。这个递归规范是被守护的，因此变量Y_0有一个唯一解，形式为一个可定义过程。现在过程μX_0.E可以表示为τ_I(μY_0.F)，即，由未被守护规范E指定的过程可以作为对可定义过程应用抽象而得到。事实证明，对可定义过程应用抽象是一个强大的概念。对有限可定义过程应用抽象已经允许定义所有可计数可计算过程。注意，当假设τ是允许的迁移标签时，定义5.7.1中定义的（可计数）可计算过程的定义适用于当前环境。当前上下文中的一个过程是在根分支双模相似下的迁移系统等价类，但这导致相同的（可计数）可计算过程集合。基于定理5.7.3（可计数可计算迁移系统），这意味着所有可计数可计算过程都可以通过BSP_rec(A)-项来指定。以下定理陈述了理论TCP_τ(A, γ)的普遍性，即每个可计数可计算过程都可以通过该理论签名上的带有有限守护递归的有限表达式来定义。该定理的证明被省略。有兴趣的读者请参阅(Baeten et al., 1987b)。

### 定理 8.8.10 (TCP_τ(A, γ)的普遍性)

设p为一个可计数可计算过程，BSP_rec(A)-项t为指定p的项。那么，存在一个（有限的）动作集合I ⊆ A和一个在TCP_τ(A, γ)上的带有递归变量X的有限被守护递归规范E，使得(TCP_{τ.rec} + RSP)(A, γ) ⊢ τ_I(μX.E) = t。

从前一节回顾一下，发散与公平性概念紧密耦合。前一节给出的公平迭代公理



表达了这样一个假设：\(\tau\)-前缀迭代行为公平且不会发生发散。因此，在通用递归的当前上下文中考虑公平性是很有趣的。请考虑以下示例。

## 示例 8.8.11（抛硬币）

假设一位统计学家进行一项实验：他抛硬币直到出现正面。假设抛出正面的概率在 0 和 1 之间（即不等于 0 或 1），则该过程可由以下递归方程描述。

```
S = toss(\(\tau\).tail.S + \(\tau\).head.1).
```

在此规范中，使用非确定性选择来表示该选择不受其他进程的影响（例如，通过阻塞某个替代方案，或仅提供与某个替代方案的同步）。结果在何时确定尚不清楚：大概是在硬币抛向空中之后，但在结果被观察之前。选择的时刻本身无法观察，这就是使用无声步骤的原因。在第 11.2 节中，讨论了一种带有概率的理论，它允许更好地描述概率起作用的示例。

现在假设实验在一个封闭的房间内进行。站在外面，观察者无法观察到任何发生的事情。但是，如果出现正面，统计学家会喊道：“正面！”，这意味着外部观察者可以“观察”到 head 动作，而来自 \(I = \{toss, tail\}\) 的动作对观察者来说仍然是隐藏的。因此，观察者观察到进程 \(\tau_I(S)\)。因为硬币是公平的，在若干次反面（零次或多次）之后，正面会出现。因此，根据这一直觉，人们会期望以下等式：

```
\(\tau_I(S) = \tau.head.1\),
```

这表示在某些内部活动后，会观察到 head。图 8.11 显示，与 \(S\) 关联的转换系统（其中来自 \(I\) 的所有动作都被替换为无声步骤）与与 \(\tau.head.1\) 关联的转换系统确实是根分支双相似的。

现在的问题是，期望的等式是否也可以从迄今考虑的等式理论的公理中推导出来。前一节的公平迭代公理仅考虑由单个 \(\tau\) 动作组成的 \(\tau\)-循环，而不考虑由多个 \(\tau\)-步骤组成的循环。该公理无法应用于证明上述等式。事实上，迄今考虑的任何公理都不允许推导该等式。尽管如此，能够以等式方式推导这个恒等式仍然是可取的。

公平迭代公理可以在带有递归的环境中以以下条件公理的形式重新表述（另见第 5.3 节）。该公理为

![](img/619ff34883e27f18a1edbc94b2635249_306_0.png)

图 8.11. 统计学家。

作为推导规则给出，其中 x 和 y 为进程项，\( i \in A \) 为一个动作，\( I \subseteq A \) 为某个动作集。

\( \frac{x = i.x + y, i \in I}{\tau.i(x) = \tau.i(y)} \) (KFAR\(_b^1\)).

请注意，在方程 \( x = i.x + y \) 中，递归变量 \( x \) 的出现是被保护的，因此进程 \( x \) 是唯一定义的，并且写 \( \tau.i(x) \) 是有意义的。

一般来说，当存在长度为 \( n \) 的内部步骤 \( i_k \) 循环时，可以为每个 \( n \) 制定一个条件公理，如下所示。

- \( x_1 = i_1.x_2 + y_1 \)
- \( x_2 = i_2.x_3 + y_2 \)
- \( \vdots \)
- \( x_{n-1} = i_{n-1}.x_n + y_{n-1} \)
- \( x_n = i_n.x_1 + y_n \)
- (KFAR\(_b^n\)).
- \( \frac{i_1.i_2 \cdots i_n \in I \cup \{\tau\}, \text{with at least one } i_k \neq \tau}{\tau.i(x_1) = \tau.i(\tau(y_1) + \tau.i(y_2) + \cdots + \tau.i(y_n))} \)

在 \( x_k \) 的方程中，\( i_k \) 动作构成一个循环；\( y_k \) 指定离开循环的行为。图 8.12 说明了 KFAR\(_b^n\)。请注意，某些 \( i_k \) 可能等于 \( \tau \)，但并非全部，因为这会使 \( x_k \) 的规范未被保护。

![](img/619ff34883e27f18a1edbc94b2635249_307_0.png)

图 8.12. KFAR^b 的示意图。

给定的推导规则统称为 *库门公平抽象规则*，缩写为 KFAR\(^b\)。此名称中的 'b' 表示此表述在（根）分支双相似性的上下文中成立。库门公平抽象规则的原始表述仅在另一种称为弱双模拟的语义等价性上下文中起作用（另见 (Baeten et al., 1987b)）。KFAR^b 表示，在抽象一组内部动作时，最终（即，在执行若干内部步骤后）将选择一个外部步骤（除非不存在这样的步骤）。

## 定理 8.8.12（KFAR^b 的有效性）原则 KFAR^b 在带有和不带有递归常数的项模型中均有效：P(TCP_r(A, \gamma))/\equiv_{tb} \equiv KFAR^b 和 P(TCP_{r,rec}(A, \gamma))/\equiv_{tb} \equiv KFAR^b。

此结果的证明简单明了，留给读者。该定理指出，KFAR^b 推导规则的集合在标准项模型中是有效的。然而，有趣的是观察到各个规则是独立的。对于任何 n，都存在一个 TCP_{r,rec}(A, \gamma) 的模型，它验证 KFAR^b_{n+1} 但不验证 KFAR^b_n。这一事实的证明超出了本文的范围，但可以在 (Baeten & Weijland, 1990) 中找到。

## 示例 8.8.13（抛硬币）考虑统计学家抛硬币直到出现正面的以下描述，它与示例 8.8.11 中使用的描述等价：

```
S = toss.S' + 0,
S' = \tau.S'' + \tau.head.1,
S'' = tail.S + 0.
```

回顾 \( I = \{toss, tail\} \)。然后，使用 KFAR\(^b\)，可以得到以下推导。请注意，通信不起作用，因此 \(\gamma\) 可以任意选择。

```
(TCP_rec + KFAR\(^b\))(A, \gamma) \vdash
\tau.t_I(S') = \tau.(t_I(t.head.1) + \tau_I(0) + \tau_I(0))
= \tau.t.head.1
= \tau.head.1.
```

然后很容易得出

```
(TCP_rec + KFAR\(^b\))(A, \gamma) \vdash
\tau_I(S) = \tau_I(toss.S') = \tau.\tau_I(S') = \tau.\tau.head.1 = \tau.head.1,
```

这证明了所需的结果。

## 示例 8.8.14（掷骰子）。

示例 8.8.11 中的统计学家现在决定掷骰子直到出现六点。这由以下描述：

```
S_2 = throw.(\tau.one.S_2 + \tau.two.S_2 + \tau.three.S_2 + \tau.four.S_2 + \tau.five.S_2 + \tau.six.1).
```

同样，实验在一个房间内进行，外部观察者只能听到“六点”的喊声。抽象动作 \( I = \{throw, one, two, three, four, five\} \)，人们会期望恒等式 \(\tau_I(S) = \tau.six.1\) 可从等式理论中推导出来。然而，证明原则 KFAR\(^b\) 不能直接用于证明这一预期结果。（试一试。）

KFAR\(^b\) 在上述示例中无法应用的原因是，递归方程的结构并不导致一个简单的循环，如图 8.13 所示。使用一种基于动作重命名的技巧（另见第 6.7 节），仍然可以应用 KFAR\(^b\)，请参见练习 8.8.5。这种技巧在某些情况下可以用于扩展证明原则的适用性，但对于更复杂的转换系统结构也会失效（即便如此，使用更一般的重命名理论，KFAR\(^b\) 也是足够的（Baeten & Weijland, 1990; Vaandrager, 1986））。因此，拥有一个适用于任意所谓内部步骤簇的 KFAR\(^b\) 版本是有用的：簇公平抽象规则 CFAR\(^b\)。

![](img/619ff34883e27f18a1edbc94b2635249_309_0.png)

图 8.13. 掷骰子的统计学家。

## 定义 8.8.15（簇）

令 \( E \) 为一个递归规范，并令 \( I \subseteq A \)。\( E \) 中的变量子集 \( C \) 称为 \(\mu X.E\) 中 \( I \) 的一个 *簇*，如果 \( E \) 的变量 \( X \) 在 \( C \) 中，并且以下条件成立：对于所有 \( Z \in C \)，存在

![](img/619ff34883e27f18a1edbc94b2635249_309_0.png)

存在动作 \(i_1, \dots, i_m \in I \cup \{\tau\}\)，递归变量 \(X_1, \dots, X_m \in C\)，以及递归变量 \(Y_1, \dots, Y_n \notin C\)，其中 \(m \ge 1\) 且 \(n \ge 0\)，使得 \(E\) 中 \(Z\) 的方程形式为

\(Z = \sum_{k=1}^m i_k.X_k + \sum_{j=1}^n Y_j.\)

该方程中的变量 \(Y_j\) 称为 \(Z\) 的 *出口*，并记作 \(U(Z)\)。此外，簇 \(C\) 的出口集为 \(U(C) = \bigcup_{Z \in C} U(Z)\)。如果每个出口 \(Y \in U(C)\) 都可以从簇中的每个变量通过执行若干来自 \(I \cup \{\tau\}\) 的步骤到达具有出口 \(Y\) 的簇变量，则该簇称为 *保守的*。

## 示例 8.8.16（簇）重新考虑示例 8.8.14 中的进程 \(S_2\)。该进程可以由以下受保护的递归规范 \(E\) 定义：

```
S_2 = throw.X_0 + 0
X_0 = \tau.X_1 + \tau.X_2 + \tau.X_3 + \tau.X_4 + \tau.X_5 + X_6
X_1 = one.S_2 + 0
X_2 = two.S_2 + 0
X_3 = three.S_2 + 0
X_4 = four.S_2 + 0
```





$X_5 = five.S_2 + 0$
$X_6 = \tau.six.1$

那么，$C = \{S_2, X_0, X_1, X_2, X_4, X_5\}$ 是 $I = \{throw, one, two, three, four, five\}$ 的一个保守簇，其退出为 $X_6$，适用于任何过程 $\mu X.E$ 且 $X \in C$。注意，方程中的零项对应于空求和。它们被包含进来是为了说明方程如何符合定义 8.8.15。

**定义 8.8.17 (CFAR$^b$)** 设 $E$ 是一个包含递归变量 $X$ 的受保护递归规范，且 $I \subseteq A$。设 $C$ 是 $\mu X.E$ 中 $I$ 的一个有限保守簇，并设 $U$ 是簇 $C$ 的退出集合。那么，以下恒等式可推导。

```
$\tau.\tau_I(X) = \tau.(\sum_{Y \in U} \tau_I(Y)) \quad (\text{CFAR}^b)$.
```

注意，CFAR$^b$ 与 KFAR$^b$ 一样，是一个条件公理。它对理论 TCP$_{rec}(A, \gamma)$ 的标准项模型有效（Baeten & Weijland, 1990; Vaandrager, 1986）。

**示例 8.8.18 (CFAR$^b$ 的应用)** 回到示例 8.8.16。给定的簇 $C$ 是有限的。考虑由 $X_0$ 指定的过程。根据 CFAR$^b$，可得

```
(TCP$_{rec}$ + CFAR$^b$)(A, \gamma) \vdash \tau.\tau_I(X_0) = \tau.\tau_I(X_6) = \tau.six.1.
```

此结果容易导出以下结果

```
(TCP$_{rec}$ + CFAR$^b$)(A, \gamma) \vdash \tau_I(S_2) = \tau.six.1.
```

这是期望的结果，如示例 8.8.14 所述。

## 练习

- 8.8.1 回顾第 7.6 节中关于双缓冲区的规范和计算。带有输入通道 $i$ 和输出通道 $o$ 的双缓冲区由以下方程给出：

```
$Buf2 = 1 + \sum_{d \in D} i?d.B_d, \text{ and, for all } d \in D,$
$B_d = o!d.Buf2 + \sum_{e \in D} i?e.o!d.B_e.$
```

假设 $Buf1_{pq}$ 是一个带有输入端口 $p$ 和输出端口 $q$ 的单位置缓冲区，即，

```
$Buf1_{pq} = 1 + \sum_{d \in D} p?d.q!d.Buf1_{pq}.$
```

并假设标准通信函数 \(\gamma_S\)（参见定义 7.3.1），证明
\((\text{TCP}_{\text{rec}} + \text{RSP})(A, \gamma_S) \vdash \text{Buf}_2 = \tau(\delta(\text{Buf} \| I \| \text{Buf} \| I_0)),\)

其中 \(H = \{!d, !d' \mid d \in D\}\) 且 \(I = \{!d \mid d \in D\}\)。

- 8.8.2 证明递归规范 $\{X = i.\tau_{ij}(X).Y, Y = j.\tau_{ij}(X)\}$ 在基于根分支双相似性的理论 $\text{TCP}_{\text{rec}}(A, \gamma)$ 的标准项模型中有多于一个解。

- 8.8.3 尝试为递归规范定义受保护性的概念，这类规范与定义 8.8.3（$\text{TCP}_{\text{rec}}(A, \gamma)$ 中的受保护性）所允许的不同，可能包含抽象算子。像往常一样，该定义应保证每个受保护的递归规范在当前上下文中基于根分支双相似性的标准项模型中有唯一解。仅考虑有限规范。

- 8.8.4 证明 KFAR\(^\text{B}\) 推导规则的结论可以等价地表述如下：
\(\tau_I(x_1) = \tau_I(y_1) + \cdots + \tau_I(y_n).\)

- 8.8.5 设 \(I \subseteq A\) 为某个动作集合，并设 \(t \in A\) 为某个动作。按如下方式定义重命名函数（参见第 6.7 节）\(f\)：若 \(a \in I\)，则 \(f(a) = t\)；否则 \(f(a) = a\)。重命名算子 \(\rho_f\) 记作 \(\tau_I\)，称为预抽象算子。证明对于所有闭合的 \(\text{TCP}_{\text{rec}}(A, \gamma)\)-项 \(p\)，若 \(t\) 不出现在 \(p\) 中，则 \(\text{TCP}_{\text{rec}}(A, \gamma) \vdash \tau_I(p) = \tau_I(\tau_I(p))$。

假设该等式也对递归定义的过程成立，并重新考虑示例 8.8.14（掷骰子）。仅使用 \(\text{TCP}_{\text{rec}}(A, \gamma)\) 的公理和 KFAR\(^\text{B}\)，利用该等式推导 \(\tau_I(S5) = \tau.S1$。

- 8.8.6 证明 KFAR\(^\text{B}\) 可从 CFAR\(^\text{B}\) 推导出来。

- 8.8.7 假设有人从下图所示 3×3 网格的左下角开始随机行走。当到达右上角时，此人停止行走。描述此随机行走的过程 \(P$ 具有动作 begin、north、west、south、east、end。为 \(P$ 给出一个递归规范。令 \(I = \{\text{north, west, south, east}\}\) 并使用 CFAR\(^\text{B}\) 计算 \(\tau_I(P)$。此结果是否符合你的直觉？

![](img/619ff34883e27f18a1edbc94b2635249_312_0.png)

![](img/619ff34883e27f18a1edbc94b2635249_312_1.png)

- 8.8.8 制定 KFAR<sup>R</sup> 原则的一个变体，使其适用于不稳定发散的抽象（如练习 8.7.4 所述）。使用所得规则来建立示例 8.8.11（抛硬币）中所期望的恒等式。

## 8.9 交替位协议和队列的验证再探

再次考虑第 7.8 节中的交替位协议。在该节中，已经提到过程 \(\delta_T(S \| K \| L \| R)$ 在对内部动作进行抽象后，满足单位置缓冲区 \(\text{Buf}^1_{io}$ 的规范。在本章中，这些说法通过以下定理的正式推导得到支持。

### 定理 8.9.1 (交替位协议) 交替位协议是一个正确的通信协议，即，\(((\text{TCP}_{\text{rec}} + \text{HA}) + \text{RSP}^A)(A, \gamma_S) \vdash \tau_I(\delta_T(S \| K \| L \| R)) = \text{Buf}^1_{io}$。

其中 \(H = \{p?x, p!x \mid x \in F \cup \{0, 1, \perp\}, p \in \{sk, kr, rl, ls\}\}$ 且 \(I = \{p!x \mid x \in F \cup \{0, 1, \perp\}, p \in \{sk, kr, rl, ls\}\} \cup \{t\}$。

**证明.** 在第 7.8 节中，已为过程 \(\delta_T(S \| K \| L \| R)$ 推导出以下递归规范，其中使用了包括握手公理 HA 在内的若干公理。该规范使用递归变量 \(X, X1_d, X2_d, Y, Y1_d$ 和 \(Y2_d$（对于每个 \(d \in D$），其中过程 \(X$ 等于 \(\delta_T(S \| K \| L \| R)$：
\(X = 1 + \sum_{d \in D} ?d X1_d\)
\(X1_d = sk?d! . (t.kr!1.rl?1.(t.ls?1...X1_d + t.ls?1.X1_d)\)
\(X2_d = rl?0 . (t.kr?d!0.d!(t.kr?2...X2_d + t.kr?d!0.X2_d) + t.ls?0.Y)\)
\(Y = 1 + \sum_{d \in D} ?d Y1_d\)
\(Y1_d = sk?d! . (t.kr!1.rl?0.(t.ls?1...Y1_d + t.ls?0.Y1_d) + t.kr?d!1.d0.Y2_d)\)
\(Y2_d = rl?1 . (t.ls?1...sk?d!1.(t.kr?1...Y2_d + t.kr?d!1.Y2_d) + t.ls?1.X)\)

接下来，对于过程 $X1_d$，给出了一个使用额外递归变量 $Z_1, \cdots, Z_6$ 的替代递归规范。这样做的原因是上述递归规范与应用 CFAR$^b$ 所需的格式不太匹配。两个递归规范的等价性可以直接证明。

```
X1_d = sk\tau d.0.Z_1,
Z_1 = t.Z_2 + t.k\tau d!0.o!d.X2_d,
Z_2 = kr\downarrow.L_+.Z_3,
Z_3 = r!1.Z_4,
Z_4 = t.Z_5 + t.Z_6,
Z_5 = ls!1.X1_d,
Z_6 = ls!\downarrow.X1_d.
```

然后，$\{X1_d, Z_1, Z_2, Z_3, Z_4, Z_5, Z_6\}$ 是 $I$ 的一个有限保守簇，其退出为 $t.k\tau d!0.o!d.X2_d$。（注意，严格遵循定义 8.8.15（簇）时，退出应使用额外的递归变量来定义。）根据 CFAR$^b$，随后可得

```
(TCP_{rec} + CFAR^b)(A, \gamma_S) \vdash
\tau_I(X1_d) = \tau_I(t.(k\tau d!0.o!d.X2_d) = \tau.o!d.\tau_I(X2_d).
```

因此，如图 7.9 所示的第一组内部步骤已消失。对围绕 $X2_d$ 的簇采用相同的程序。替代递归规范如下：

```
X2_d = r!0.Z_1,
Z_1 = t.Z_2 + t.ls!0.Y,
Z_2 = ls!\downarrow.L_+.Z_3,
Z_3 = sk\tau d.0.Z_4,
Z_4 = t.Z_5 + t.Z_6,
Z_5 = kr\tau d!0.X2_d,
Z_6 = kr!\downarrow.X2_d.
```

同样，由于 $\{X2_d, Z_1, Z_2, Z_3, Z_4, Z_5, Z_6\}$ 是 $I$ 的一个有限保守簇，可得：

```
(TCP_{rec} + CFAR^b)(A, \gamma_S) \vdash
\tau_I(X2_d) = \tau.\tau_I(t.ls!0.Y) = \tau.\tau_I(Y).
```

结合这些结果可得

(TCP_{rec} + CFAR^b)(A, \gamma_S) \vdash
\tau_I(X) = 1 + \sum_{d \in D} i?d.\tau_I(X1_d)
= 1 + \sum_{d \in D} i?d.o!d.\tau_I(X2_d)
= 1 + \sum_{d \in D} i?d.o!d.\tau_I(Y)
= 1 + \sum_{d \in D} i?d.o!d.\tau_I(Y).

同样，可以推导出

(TCP_{rec} + CFAR^b)(A, \gamma_S) \vdash
\tau_I(Y) = 1 + \sum_{d \in D} i?d.o!d.\tau_I(X).

现在，考虑受保护的递归规范：

W_1 = 1 + \sum_{d \in D} i?d.o!d.W_2,
W_2 = 1 + \sum_{d \in D} i?d.o!d.W_1.

显然，W_1 和 W_2 的方程可以从 (TCP_{rec} + CFAR^b)(A, \gamma_S) 中对 W_1 和 W_2 的以下两种替换推导出来：

W_1 \mapsto \tau_I(X)，以及 W_1 \mapsto Buf^1_{io}，
W_2 \mapsto \tau_I(Y)，W_2 \mapsto Buf^1_{io}。

使用 RSP，可得

(TCP_{rec} + CFAR^b + RSP)(A, \gamma_S) \vdash \tau_I(X) = Buf^1_{io}.

请注意，在交替位协议的验证中使用 CFAR^b 实际上意味着通道所做的选择是公平的。这样做排除了任何通道完全损坏的可能性。

为结束本节，再次考虑命题 7.7.4（队列）中证明相等的两个进程队列规范。这里给出了无界 FIFO 队列的另一个规范，该规范以本质方式使用抽象。以下规范背后的思想是，只要内部通信被隐藏，串联在一起的两个队列的行为就与单个队列完全相同。该思想在图 8.14 中得到说明。这里，

为 p = i, l, o 定义 H_p = {p!d, p?d | d \in D} 和 I_p = {p!d | d \in D}。考虑 Q^p 的以下递归规范。该规范有六个变量 Q^m，分别对应 {i, l, o} 中每一对不同的值，且 Q^p 使用辅助端口 r，使得 {p, q, r} = {i, l, o}。





![](img/619ff34883e27f18a1edbc94b2635249_315_0.png)

图 8.14. 带抽象的队列。

\( Q^{io} = 1 + \sum_{d \in D} i?d.\tau_i(\theta_{H_i}(Q^{il} \parallel l!d.Q^{lo})), \
Q^{il} = 1 + \sum_{d \in D} i?d.\tau_i(\theta_{H_i}(Q^{io} \parallel l!d.Q^{il})), \
Q^{lo} = 1 + \sum_{d \in D} l?d.\tau_i(\theta_{H_i}(Q^{il} \parallel o!d.Q^{oo})), \
Q^{ol} = 1 + \sum_{d \in D} o?d.\tau_i(\theta_{H_i}(Q^{io} \parallel l!d.Q^{il})), \
Q^{il} = 1 + \sum_{d \in D} o?d.\tau_i(\theta_{H_i}(Q^{ol} \parallel i!d.Q^{il})), \
Q^{oi} = 1 + \sum_{d \in D} o?d.\tau_i(\theta_{H_i}(Q^{ol} \parallel i!d.Q^{oi})), \
Q^{oi} = 1 + \sum_{d \in D} o?d.\tau_i(\theta_{H_i}(Q^{oi} \parallel i!d.Q^{oi})), \)

请注意，这不是一个受保护的递归规范。尽管如此，它在项模型中有一个唯一解，与命题 7.7.4（队列）中的规范 \(Queue1\) 的解一致。此处未证明此结果。有兴趣查看证明的读者请参阅 (Van Glabbeek & Vaandrager, 1993)。(Van Glabbeek & Vaandrager, 1993) 中的证明使用了辅助算子。目前尚不清楚仅使用本章开发的框架是否存在直接证明。

## 练习

- 8.9.1 设进程 \( S \)、\( K \) 和 \( R \) 以及阻塞动作集 \( H \) 的定义与练习 7.8.1 中相同。为进程 \(\tau_I(\partial_H(\| K \| R\|))\) 推导一个递归方程，其中 \( I = \{s?x, r?x \mid x \in D \cup \{ack\}\} \cup \{t\} \)。该通信协议是否正确？

## 8.10 书目备注

无动作步骤 \(\tau\) 在 CCS 中被引入，参见 (Milner, 1980)，用于抽象不可观察的行为。在该著作中，记号 \(\tau\) 用于表示通信的残余迹。作为语义等价，最初，(根)弱双相似性的概念既用于 CCS 风格 (Milner, 1989) 也用于 ACP 风格的过程代数 (Bergstra & Klop, 1985)。本处理基于来自 (Van Glabbeek & Weijland, 1996; Van Glabbeek & Weijland, 1989) 的 (根)分支双相似性的语义等价。请注意，此处提出的定义与原始定义不同。当前定义（导致相同的等价）以前被称为半分支相似性，并使定理 8.2.5（等价）的证明更容易 (Basten, 1996)。分支双相似性与弱双相似性的比较可见 (Van Glabbeek, 1994)。分支双相似性也用于 (Baeten & Weijland, 1990)。

抽象算子 \(\tau_I\) 引入于 (Bergstra & Klop, 1985)。CSP 的外部选择的公理化在此处是新的。早期的公理化可见 (Brookes, 1983; D'Argenio, 1995; Van Glabbeek, 1997)。关于在没有空进程的情况下的定义，参见 (Baeten & Bravetti, 2006)。

关于发散的材料基于 (Bergstra et al., 1987)，另见 (Baeten & Weijland, 1990)。其他涵盖发散的参考文献为 (Aceto & Hennessy, 1992; Walker, 1990)。关于公平迭代的参考文献是 (Bergstra et al., 2001)。关于带显式发散的双相似性，参见 (Van Glabbeek, 1993)，以及 (Van Glabbeek et al., 2008) 中的进一步工作。灾难性发散的概念源于 (Brookes et al., 1984)。

关于递归的材料基于 (Baeten et al., 1987b)。Koomen 公平抽象规则最初由 C.J. Koomen 在一个基于 CCS 的公式操作包中应用（参见 (Koomen, 1985)），并最初作为条件方程在 (Bergstra & Klop, 1986a) 中表述。用于分支双相似性的 KFAR\(^\text{R}\) 和 CFAR\(^\text{R}\) 的当前表述来自 (Baeten & Weijland, 1990)。KFAR 到 CFAR 的推广来自 (Vaandrager, 1986)。其他关于公平性的参考文献为 (Francez, 1986; Pnueli, 1985)。

交替位协议的验证来自 (Bergstra & Klop, 1986c)。关于代数验证的更多信息，参见 (Groote & Reniers, 2001)。队列的规范来自 (Bergstra & Klop, 1986b)，另见 (Van Glabbeek & Vaandrager, 1993)。

## 9.1 引言

迄今介绍的过程理论描述了命令式并发编程的主要特征，而未明确提及时间。隐含地，时间存在于先前介绍的许多算子的解释中。在进程 a.x 中，动作 a 必须在进程 x 的执行之前执行。迄今介绍的过程理论允许描述动作之间的相对顺序。这种通过时间描述动作执行的方式称为定性时间。然而，许多系统以更定量的方式依赖时间。

例如，考虑以下呼叫者进程。呼叫者摘下电话听筒。如果她听到某个音调，她会拨打某个号码。拨打哪个号码无关紧要。如果她没有听到音调，她会将电话听筒挂回。拨号后，呼叫者等待一段时间，等待对方接听电话。通话一段时间后，呼叫者将电话听筒挂回。如果在给定时间内未接听电话，呼叫者会放弃，并同样将电话听筒挂回。

为了能够在与无时间系统相同的框架内用过程理论描述此类系统，许多过程理论已扩展为包含定量的时间概念。在扩展无时间过程理论时，必须就时间域的性质、时间在等式理论中以句法方式出现的方式，以及时间在语义上如何被纳入等方面做出若干基本选择。

**线性时间与分支时间** 用于建模现实应用的不同时间域包括自然数和非负实数。这些时间域的共同点是，时间域上的任何两个时刻都可以使用该时间域上的某个全序 ≤ 进行比较。给出了这种顺序（并用于比较时刻）的时间域称为线性时间域。原则上，也可以考虑只能比较部分时刻的时间域，例如，为了表达缺乏全局同步时钟，或建模相对论时空。这些是分支时间域。过程代数文献中出现的时间域，也几乎出现在任何案例研究中，都属于第一种类型。因此，本章发展了一种线性时间过程理论。

离散时间与稠密时间 自然数与非负实数之间的区别在于，在后者中，任何两个实数之间都可以找到另一个实数，而对于自然数则不可能。自然数构成所谓离散时间域的一个实例；非负实数被称为稠密时间域。本章发展了一种离散时间过程理论。选择这种时间域类型的原因是，与无时间理论的关系更容易建立。在离散时间域中，时间被划分为所谓的时间片：动作发生在某个时间片内，在某个时间片内，动作的顺序仅是定性的。在移动到下一个时间片时，会发生一个特殊的 'tick' 事件，类似于时钟滴答的概念。

绝对时间与相对时间 取决于希望使用定时过程理论描述的应用类型，时间流逝要么是相对于全局时钟来描述，要么是相对于前一个动作来描述。描述时间的第一种方式称为绝对时间，后者称为相对时间。文献中也存在结合两种范式的过程理论，这些被称为参数时间过程理论。本章发展了一种相对时间过程理论。

定时动作执行 在无时间过程理论中，已假设动作是瞬时发生的。在发展定时过程理论时，必须决定动作是否具有持续时间，或者是否仍被视为瞬时发生。本章中，定时过程理论中动作的执行被假设为瞬时的，或者也许更好地说是动作执行的观察是瞬时的。因此，仍可以遵循并行组成的交错方法，并且同时



动作的发生仅用于描述通信。在离散时间理论中，某个时间片内的动作执行可以像在无时过程代数中那样处理，但在密集时间理论中，需要更仔细地审视动作的同时执行，因为系统中不相关部分的动作可能在同一时刻发生。因此，过程代数中常见的选择是允许动作在同一时刻连续执行，而不是使用所谓的多动作来处理这种情况。

# 时间戳与两阶段描述

捕捉进程的时序方面本质上有两种方法。一种是为每个动作附加一个时刻或一个时间片。这种描述时间的方式称为时间戳。另一种是在动作之间显式地表示时间本身的流逝。这种描述时间的方式被称为时间描述的两阶段描述。为了尽可能贴近前几章中的无时转换系统和过程理论的语法，本章在描述的语法层面采用两阶段方法。另一方面，在语义上，采用时间戳处理。后者允许更好地处理时间确定性（将在下一节讨论），并允许更容易的扩展。

## 时间确定性与时间非确定性

在前几章中，动作的执行导致在替代方案之间做出可能的选择。因此，在项 a + b + 1 中，可以执行 a 从而不执行 b，或者执行 b 从而不执行 a。只要两个动作都未发生，选择就未确定。现在可能出现 a 和 b 在时间上受到约束的情况；例如，a 可能只能在下一个时间片中发生（在发生一个 'tick' 事件后），而 b 可能只能在随后的时间片中发生（在发生两个 tick 后）。然后，当第一个 tick 发生时，不做出选择，因为两个动作仍然都有可能。这称为时间确定性：时间不可能以不同的方式演变。因此，tick 事件在这方面不同于动作。大多数定时过程代数采用时间确定性原则，但也有例外。

继续上述示例，在第一个 tick 之后，可以执行动作 a，从而禁用 b。在本书中，也允许发生第二个 tick 事件，从而进入下一个时间片，在该时间片中可以实现对 b 的选择。第二个 tick 的发生禁用了 a 的发生，因为 a 应该发生的时间片已经过去。因此，时间的流逝可以禁用一个选择。这称为弱时间确定性。另一方面，当采用强时间确定性原则时，第二个 tick 不能执行，在此示例中，必然 $a$ 必须发生，动作执行优先于时间的流逝。此处采用弱时间确定性符合替代组成的直觉。此外，它使得描述超时变得容易。

## 无时进程的解释

本章定时过程理论发展中的一个关键点是前几章的无时过程理论与本章定时过程理论之间的关系。本书采用的观点是，定时过程理论应该是无时已解释过程理论的方程式保守基扩展。因此，每个无时过程项都应该在定时环境中以一致且有意义的方式进行解释，特别是要注意尊重无时进程之间的恒等性。基本上，解释无时进程有两种方法。第一种是假设所有动作执行都发生在同一个时间片中。第二种是假设所有动作执行在时间上任意分散，但仍尊重无时过程项中描述的动作顺序。最后一种解释更符合一种工程学科：先给出无时模型，在验证功能行为后，添加时序信息以进行一些及时性验证。因此，本章发展了一种定时过程理论，它是在无时动作可以在任意时刻发生的解释下，无时理论的保守基扩展。

## 9.2 定时转换系统

### 定义 9.2.1（定时转换系统空间）

为了扩展转换系统空间以考虑时序，动作执行和终止都扩展了一个额外参数，即一个自然数，表示动作或终止在多少个 tick 后发生。此外，还有一个额外的谓词 $\rightsquigarrow$，表示从给定状态可以进行多少个 tick。

在标签集合 $L$ 上的定时转换系统空间是一组状态 $S$，配备有一个四元关系 $\rightarrow$ 和两个二元关系 $\downarrow$ 和 $\rightsquigarrow$：

- (i) $\rightarrow \subseteq S \times \mathbf{N} \times L \times S$ 是转换集合；
- (ii) $\downarrow \subseteq S \times \mathbf{N}$ 是终止状态集合；
- (iii) $\rightsquigarrow \subseteq S \times \mathbf{N}$ 是可能延迟集合。

记号 $s \xrightarrow{a}{n} t$ 用于 $(s, n, a, t) \in \rightarrow$，直观地表示从状态 $s$ 开始，在 $n$ 个 tick 后，可以执行动作 $a$ 并导致状态 $t$；接下来，\( s \downarrow_n \) 用于 \( (s, n) \in \downarrow \)，表示从状态 \( s \) 开始，在 \( n \) 个 tick 后，终止是可能的；最后，\( s \rightsquigarrow_n \) 是 \( (s, n) \in \rightsquigarrow \) 的记号，表示从状态 \( s \) 可以进行 \( n \) 个 tick。假设以下蕴含成立：只要 \( s \rightarrow^a t \) 或 \( s \downarrow_n \)，则 \( s \rightsquigarrow_n \)。请注意，状态除了由转换和终止选项所蕴含的那些之外，还可以满足其他 \( \rightsquigarrow_n \) 谓词。这些可以用于指定独立于动作或终止的时序行为。

在本章余下部分，假设 \( (S, L, \rightarrow, \downarrow, \rightsquigarrow) \) 是一个定时转换系统空间。每个状态 \( s \in S \) 可以与由从 \( s \) 可达的所有状态和转换组成的定时转换系统相关联。可达性的概念通过概括转换关系来定义。

### 定义 9.2.2（可达性）

可达性关系 \( \rightarrow^* \subseteq S \times S \) 归纳定义如下：
- (i) 对每个 \( s \in S \)，\( s \rightarrow^* s \)；
- (ii) 对所有 \( s, t, u \in S \)、\( n \in \mathbf{N} \) 和 \( a \in L \)，如果 \( s \rightarrow^* t \) 且 \( t \xrightarrow{a} u \)，则 \( s \rightarrow^* u \)。

状态 \( t \in S \) 被称为可从状态 \( s \in S \) 到达，当且仅当 \( s \rightarrow^* t \)。

### 定义 9.2.3（定时转换系统）

对于每个状态 \( s \in S \)，与 \( s \) 关联的 *定时转换系统* 由从 \( s \) 可达的所有状态组成，并具有由定时转换系统空间诱导的转换和终止状态。状态 \( s \) 称为与 \( s \) 关联的定时转换系统的 *初始状态* 或 *根*。通常，使用“定时转换系统 \( s \)”来指代与 \( s \) 关联的定时转换系统。

定时转换系统的图形表示与前几章中转换系统的图形表示类似。箭头和终止带有一个自然数作为附加标签。如果 \( \rightsquigarrow \) 谓词由其他箭头或终止所蕴含，则省略；否则，用带有自然数标注的虚线箭头表示。

### 示例 9.2.4（呼叫者进程的定时转换系统）

图 9.1 中的定时转换系统表示本章介绍中描述的呼叫者进程。从状态 0 开始，对于每个 \( n \in \mathbf{N} \) 都有一个转换；状态 4 对于每个 \( m \in \mathbf{N} \) 都有一个转换。

### 示例 9.2.5（定时转换系统）

图 9.2 显示了另一个定时转换系统的示例。在初始状态中，它其中有一个



![](img/619ff34883e27f18a1edbc94b2635249_323_0.png)

Fig. 9.1. 计时迁移系统示例：调用者进程。

选项允许时间流逝两个时间单位，之后时间无法再继续推进，进程无法成功终止，并且不能再通过任何动作继续（即，它发生死锁）。

![](img/619ff34883e27f18a1edbc94b2635249_323_1.png)

Fig. 9.2 计时迁移系统的另一个示例。

## 定义 9.2.6 (计时双模相等)

集合 S 上的二元关系 R 是计时双模关系，当且仅当以下转移条件成立：
- (i) 对于所有状态 s, t \(\in\) S，当 (s, t) \(\in\) R 且 s \(\xrightarrow{a}_n^d\) s' 对于某些 a \(\in\) L 和 n \(\in\) N，则存在状态 t' 使得 t \(\xrightarrow{a}_n^d\) t' 且 (s', t') \(\in\) R；
- (ii) 反之，对于所有状态 s, t, t' \(\in\) S，当 (s, t) \(\in\) R 且 t \(\xrightarrow{a}_n^d\) t' 对于某些 a \(\in\) L 和 n \(\in\) N，则存在状态 s' 使得 s \(\xrightarrow{a}_n^d\) s' 且 (s', t') \(\in\) R；
- (iii) 当 (s, t) \(\in\) R 且 s \(\dashrightarrow_n\) 对于某些 n \(\in\) N，则 t \(\dashrightarrow_n\)；
- (iv) 反之，当 (s, t) \(\in\) R 且 t \(\dashrightarrow_n\) 对于某些 n \(\in\) N，则 s \(\dashrightarrow_n\)；
- (v) 当 (s, t) \(\in\) R 且 s \(\rightsquigarrow_n\) 对于某些 n \(\in\) N，则 t \(\rightsquigarrow_n\)；
- (vi) 反之，当 (s, t) \(\in\) R 且 t \(\rightsquigarrow_n\) 对于某些 n \(\in\) N，则 s \(\rightsquigarrow_n\)。

两个迁移系统 s, t \(\in\) S 是计时双模等价或计时双模相似，记作 s \(\sim_t\) t，当且仅当存在 S 上的计时双模关系 R 使得 (s, t) \(\in\) R。

## 定理 9.2.7 (等价) 计时双模相等是一个等价关系。

证明 证明双模相等是等价关系的过程可以完全照搬，以表明计时双模相等是一个等价关系。

## 9.3 离散时间，相对时间

本节介绍理论 BSP^drt(A)，它是 BSP(A) 的一个变体，具有离散相对时间。从形式上讲，它不是定义 2.2.14 中 BSP(A) 的扩展，因为 BSP(A) 的签名未包含在 BSP^drt(A) 的签名中。尽管此前已论证未计时原子动作的“任意时间片”解释更具趣味性，但本节首先介绍一个在当前时间片中发生动作的初等理论。理论 BSP^drt(A) 的签名包含，除了选择合成算子 + 之外，对于任何 a ∈ A 的当前时间片动作前缀算子 a_-，以及常量当前时间片停止 0 和当前时间片终止 1。进程 a.x 在当前时间片执行动作 a 并继续作为进程 x。常量 0 表示时间不能超出当前时间片，且无法发生终止。当前时间片时间停止常量是选择合成的单位元。常量 1 表示时间不能超出当前时间片，且发生终止。当前时间片终止常量是顺序合成的单位元（将在第 9.7 节中添加）。由于所有原子动作都在当前时间片发生，进程理论的签名包含时间前缀算子 σ_- 以显式描述进入下一个时间片。进程 σ.x 进入下一个时间片然后执行 x。为了能够区分动作执行和时间流逝，假设 σ ∉ A。

例如，进程项 σ.(a.1 + σ.b.1) 指定了可以在第二个时间片执行 a 动作并在该第二个时间片终止，或者执行 b 动作并在第三个时间片终止的进程。该进程项符合本章引言中用于说明时间确定性的示例。

BSP^drt(A) 的公理给定于表 9.1。它们捕捉了前面提到的算子的性质。公理 DRTF_1（离散相对时间因式分解）捕捉了这样的直觉：时间流逝本身并不决定选择，即前面提到的（弱）时间确定性。从数学上讲，DRTF 可以意译为时间前缀对选择合成的分配。

示例 9.3.1 (推导) 进程项 (σ.a.1 + σ.b.1) + σ.0 和 σ.(a.1 + b.1) 在 BSP^drt(A) 中相等，如下所示：

| | | |
|---|---|---|
| BSP^drt(A) | 一元：(a...)_{a \in A, \sigma...} | 二元：+_-, ... |
| 常量：0, 1; | | |
| x, y, z :: | | |
| x + y = y + x | | A1 |
| (x + y) + z = x + (y + z) | | A2 |
| x + x = x | | A3 |
| x + 0 = x | | A6DR |
| σ(x + y) = σ.x + σ.y | | DRTF |

表 9.1. 进程理论 BSP^drt(A)（其中 a ∈ A）。

BSP^drt(A) |= (σ.a.1 + σ.b.1) + σ.0 = σ.(a.1 + b.1) + σ.0 = σ.((a.1 + b.1) + 0) = σ.(a.1 + b.1)。

进程理论 BSP^drt(A) 不是进程理论 BSP(A) 的等式保守基扩展，因为 BSP(A) 的签名未包含在 BSP^drt(A) 的签名中。尽管如此，这些进程理论之间存在强关系。如果将 BSP(A) 的算子 0, 1 和 a._ 解释为 BSP^drt(A) 的当前时间片变体 0, 1 和 a._，则会发现 BSP(A) 的所有等式也是 BSP^drt(A) 的等式。两个进程理论之间的这种关系也称为嵌入。上述描述的嵌入的直觉是将未计时进程理论嵌入到计时进程理论中，其中所有活动都发生在第一个时间片。

此外，需要按照第 2 章中已使用的基本项概念，将 BSP^drt(A) 项置于特定形式，称为基本项。在以下定义中，类似于符号 4.6.6（n-重动作前缀），符号 σ^x 用于 n-重时间前缀。

## 定义 9.3.2 (基本 BSP^drt(A)-项) 理论 BSP^drt(A) 签名上的基本项集归纳定义如下：

- (i) 项 σ^0 "0" 和 σ^1 "1" 是基本项，对于每个 n ∈ N；
- (ii) 对于每个基本项 p，动作 a ∈ A，和 n ∈ N，σ^n a.p 是基本项；
- (iii) 如果 p, q 是基本项，则 p + q 是基本项。

以下是一种消除定理：选择前出现的时间前缀被消除。

## 命题 9.3.3 (归约为基本项) 设 p 为封闭的 BSP^drt(A)-项。则存在基本 BSP^drt(A)-项 q 使得 BSP^drt(A) |= p = q。

证明 简单，通过将公理 DRTF 作为从左到右的重写规则来使用。

## 练习

- 9.3.1 完成命题 9.3.3 (归约为基本项) 的证明。

## 9.4 项模型

本节为 BSP^drt(A) 构建一个模型，通过将每个封闭进程项关联一个计时迁移系统，然后考虑这些计时迁移系统的计时双模等价类。

**定义 9.4.1 (项代数)** 代数 P(BSP^drt(A)) = (C(BSP^drt(A)), +, (a._)_{a \in A}, 0_-, \sigma_-, 1_-) 是理论 BSP^drt(A) 的项代数。

通过表 9.2 中给出的项推导系统，将每个进程项关联一个计时迁移系统。

| | 常量：0_-; 1_- | 一元：(a._)_{a \in A}, \sigma_-; 二元：+, -.- |
|---|---|---|
| x, x', y, y': | | |
| x --0--> | 1 \downarrow 0 | a.x \xrightarrow{a} x |
| x --n--> / \sigma.x --n+1--> | x \downarrow_n / \sigma.x \downarrow_{n+1} | x \xrightarrow{a} x' / \sigma.x \xrightarrow{a} x' |
| x --n--> / x+y --n--> | x \downarrow_n / (x+y) \downarrow_n | y \downarrow_n / (x+y) \downarrow_n |
| y --n--> / x+y --n--> | x \xrightarrow{a} x' / x+y \xrightarrow{a} x' | y \xrightarrow{a} y' / x+y \xrightarrow{a} y' |

表 9.2. BSP^drt(A) 的项推导系统（其中 a \in A, n \in N）。

**示例 9.4.2 (BSP^drt(A)-项的计时迁移系统)** 图 9.2 的计时迁移系统是与进程项 \sigma.(a.\sigma.b.\sigma.1_- + \sigma.0_-) 关联的迁移系统。





表 9.2 的项推导系统的第一个公理指出，当前理论中的每个过程都满足谓词 $\rightsquigarrow_0$，即，每个过程都允许发生零个时间刻。在某些带有时序的理论中，会出现表示不一致的过程，例如，绝对时间理论中的时序不一致。此类不一致可以通过谓词 $\rightsquigarrow_0$ 的缺失在操作上表征。

如前所述，谓词 $\rightsquigarrow_n$ 通常可用于指定与动作和终止无关的时序行为。在当前上下文中，它们用于区分仅在时序行为上不同的过程。举个例子，由项 $\underline{0}$ 和 $\sigma.\underline{0}$ 指定的过程仅由谓词 $\rightsquigarrow_1$ 区分。

使用给定的项推导系统，项模型的构造与之前类似。

### 定理 9.4.3（一致性）
定时双模相等是代数 P(BSP$^{drt}$(A)) 上的一致性。

**证明** 第 3 章中提出的结果不能直接应用于证明所需的一致性结果，因为当前章节中使用的过渡系统概念不同。然而，(Baeten & Verhoef, 1995) 表明，第 3 章的元理论推广到具有多种过渡类型和状态上多个谓词的过渡系统空间。当前环境中的定时过渡系统符合 (Baeten & Verhoef, 1995) 的框架，一致性结果源自 (Baeten & Verhoef, 1995) 为一般环境定义的表 9.2 的推导规则的路径格式。$\square$

### 定义 9.4.4（BSP$^{drt}$(A) 的项模型）
进程理论 BSP$^{drt}$(A) 的项模型是商代数 P(BSP$^{drt}$(A))/$\leftrightarrow_\tau$。

### 定理 9.4.5（可靠性）
理论 BSP$^{drt}$(A) 是代数 P(BSP$^{drt}$(A))/$\leftrightarrow_\tau$ 的可靠公理化，即，P(BSP$^{drt}$(A))/$\leftrightarrow_\tau$ $\models$ BSP$^{drt}$(A)。

**证明** 参见练习 9.4.1。$\square$

接下来，将证明 BSP$^{drt}$(A) 是项模型 P(BSP$^{drt}$(A))/$\leftrightarrow_\tau$ 的基完全公理化。为此，引入了以下两个引理。请注意与用于获得 BSP(A) 的基完全性（定理 4.4.12）的引理 4.4.10（走向完备性）和 4.4.11 的对应关系。

### 引理 9.4.6（走向完备性）
对于任意闭合 BSP$^{drt}$(A)-项 p 和 p' 以及任意 $a \in A$、$n \in \mathbb{N}$：
- (i) 如果 p $\rightsquigarrow_\omega$，则 BSP$^{drt}$(A) $\vdash$ p = $a^\omega 0$ + p；
- (ii) 如果 p $\downarrow_n$，则 BSP$^{drt}$(A) $\vdash$ p = $a^\omega 1^n$ + p；
- (iii) 如果 p $\rightarrow_n$ p'，则 BSP$^{drt}$(A) $\vdash$ p = $a^\omega \underline{a}$ p' + p。

**证明** 这三个性质通过对 n 进行归纳来证明。在归纳步骤中，使用对闭合 BSP$^{drt}$(A)-项 p 的结构进行归纳。详情留给读者作为练习（练习 9.4.2）。

### 引理 9.4.7
设 p、q 和 r 为闭合 BSP$^{drt}$(A)-项。如果 (p + q) + r $\leftrightarrows$ r，则 p + r $\leftrightarrows$ r 且 q + r $\leftrightarrows$ r。

**证明** 参见练习 9.4.3。

### 定理 9.4.8（基完全性）
等式理论 BSP$^{drt}$(A) 是项模型 P(BSP$^{drt}$(A))/$\leftrightarrows$ 的基完全公理化，即，对于任何闭合 BSP$^{drt}$(A)-项 p 和 q，P(BSP$^{drt}$(A))/$\leftrightarrows$ $\models$ p = q 蕴含 BSP$^{drt}$(A) $\vdash$ p = q。

**证明** 由于命题 9.3.3（归约为基本项）和 BSP$^{drt}$(A) 公理的可靠性（定理 9.4.5），只需对基本 BSP$^{drt}$(A)-项证明本定理。设 p 和 q 为基本项。假设 P(BSP$^{drt}$(A))/$\leftrightarrows$ $\models$ p = q，即，p $\leftrightarrows$ q。必须证明 BSP$^{drt}$(A) $\vdash$ p = q。由于双模相等是 P(BSP$^{drt}$(A)) 上的一致性（定理 9.4.3）且 BSP$^{drt}$(A) 对 P(BSP$^{drt}$(A))/$\leftrightarrows$ 是可靠的（定理 9.4.5），与定理 4.3.10（MP(A) 的基完全性）证明中的推理一致，只需证明，对于所有基本 BSP$^{drt}$(A)-项 p 和 q，p + q $\leftrightarrows$ q 蕴含 BSP$^{drt}$(A) $\vdash$ p + q = q

p + q $\leftrightarrows$ q 蕴含 BSP$^{drt}$(A) $\vdash$ p + q = q (9.4.1)

且

p $\leftrightarrows$ p + q 蕴含 BSP$^{drt}$(A) $\vdash$ p = p + q. (9.4.2)

性质 (9.4.1) 通过对项 p 和 q 中符号总数进行归纳来证明。性质 (9.4.2) 的证明类似，因此省略。假设对于基本项 p 和 q，p + q $\leftrightarrows$ q。归纳的基例对应于 p 和 q 中符号总数等于 2 的情况，即 p 和 q 都等于 $\underline{0}$ 或 $\underline{1}$。在 p $\equiv$ $\underline{0}$ 的情况下，使用公理 A6DR，可平凡地得出 BSP$^{drt}$(A) $\vdash$ p + q = q。在 p $\equiv$ $\underline{1}$ 的情况下，p $\downarrow_0$ 且因此 (p + q) $\downarrow_0$。由于 p + q $\nleftrightarrow_1$ q，也有 q $\downarrow_0$。根据引理 9.4.6（走向完备性），BSP$^{drt}$(A) $\vdash$ q = $\underline{1}$ + q。因此，BSP$^{drt}$(A) $\vdash$ p + q = $\underline{1}$ + q = q。归纳步骤的证明基于项 p 的结构进行情况分析。

- (i) 假设 p $\equiv$ $\sigma^n 0$，其中 $n \in \mathbf{N}$。根据表 9.2，可得 p $\nleftrightarrow_n$，因此也有 p + q $\nleftrightarrow_n$。由于 p + q $\nleftrightarrow_1$ q，也有 q $\nleftrightarrow_n$。根据引理 9.4.6（走向完备性），BSP$^{drt}$(A) $\vdash$ q = $\sigma^n 0$ + q。于是，BSP$^{drt}$(A) $\vdash$ p + q = $\sigma^n q$ + q = q。

- (ii) 假设 p $\equiv$ $\sigma^n \underline{1}$，其中 $n \in \mathbf{N}$。根据表 9.2，可得 p $\downarrow_n$，因此也有 (p + q) $\downarrow_n$。由于 p + q $\nleftrightarrow_1$ q，也有 q $\downarrow_n$。根据引理 9.4.6（走向完备性），BSP$^{drt}$(A) $\vdash$ q = $\sigma^n \underline{1}$ + q。因此，BSP$^{drt}$(A) $\vdash$ p + q = $\sigma^n \underline{1}$ + q = q。

- (iii) 假设 p $\equiv$ $\sigma^n a.p'$，其中 $a \in A$、$n \in \mathbf{N}$ 且 p' 为基本项。则 p $\nrightarrow_n$ p'，因此 p + q $\nrightarrow_n$ a.p'。由于 p + q $\nleftrightarrow_1$ q，也有 q $\nrightarrow_n$ q'，其中 q' 为某个基本项，且 p' $\nleftrightarrow_n$ q'。根据引理 9.4.6（走向完备性），BSP$^{drt}$(A) $\vdash$ q = a.q'.q + q'。从 p' $\nleftrightarrow_1$ q' 出发，遵循定理 4.3.10（MPT(A) 的基完全性）证明第一部分的推理，可得 p' + q' $\nleftrightarrow_1$ q' 且 q' + p' $\nleftrightarrow_1$ p'，因此，通过归纳，BSP$^{drt}$(A) $\vdash$ p' + q' = q' 且 BSP$^{drt}$(A) $\vdash$ q' + p' = p'。结合这两个结果，得出 BSP$^{drt}$(A) $\vdash$ p + q = p' + p' = p' + q' = q'。最后，BSP$^{drt}$(A) $\vdash$ p + q = a.p' + q = $a^n a.q'$ + q = q。

- (iv) 假设 p $\equiv$ p$_1$ + p$_2$，其中 p$_1$ 和 p$_2$ 为基本项。由于 (p$_1$ + p$_2$) + q $\nleftrightarrow_1$ q，根据引理 9.4.7，p$_1$ + q $\nleftrightarrow_1$ q 且 p$_2$ + q $\nleftrightarrow_1$ q。因此，通过归纳，BSP$^{drt}$(A) $\vdash$ p$_1$ + q = q 且 BSP$^{drt}$(A) $\vdash$ p$_2$ + q = q。结合这些结果，得出 BSP$^{drt}$(A) $\vdash$ p + q = (p$_1$ + p$_2$) + q = p$_1$ + (p$_2$ + q) = p$_1$ + q = q，从而完成证明。

## 练习

- 9.4.1 证明定理 9.4.5（BSP$^{drt}$(A) 的可靠性）。
- 9.4.2 证明引理 9.4.6（走向完备性）。
- 9.4.3 证明引理 9.4.7。

### 9.5 时间迭代与可延迟动作

在本节中，前两节中的定时进程代数 BSP$^{drt}$(A) 扩展了常量任意时间片死锁 $\underline{0}$ 和任意时间片终止 $\underline{1}$，以及任意时间片动作前缀算子 $a._$（其中 $a \in A$)



and the auxiliary time-iteration prefix operator \(\sigma^*_-\) to obtain the process theory \(\text{BSP}^{\text{drt}*}(A)\). The constants 0 and 1 are delayable versions of \(\underline{0}\) and \(\underline{1}\) which can take effect in any time slice (present or future). Similarly, \(a.p\) denotes the execution of \(a\) in an arbitrary time slice followed by execution of \(p\), and \(\sigma^* p\) denotes that the execution of \(p\) can be started in any time slice. Note that the intuitions of \(\underline{0}\), \(\underline{1}\) and \(a.\) are in line with the 'any-time-slice' interpretation of the untimed constants and action-prefix operators.

| | | | |
|---|---|---|---|
| \(\underline{\text{BSP}^{\text{drt}*}(A)}\) | | | |
| \(\text{BSP}^{\text{drt}*}(A)\) | | | |
| 常数 \(0, 1\)；一元：\((a.\_)_{a \in A}, \sigma^*_-;\) | | | |
| \(x, y;\) | | | |
| \(0 = \sigma^* 0\) | DD | \(\sigma^* x = x + \sigma. \sigma^* x\) | ATS |
| \(1 = \sigma^* \underline{1}\) | DT | \(\sigma^* x + \sigma^* y = \sigma^* (x + y)\) | DRTIF |
| \(a.x = \sigma^* a.x\) | DA | \(\sigma^* \sigma^* x = \sigma^* x\) | DRTA |
| | | \(\sigma^* \sigma^* x = \sigma^* x\) | TITI |

Table 9.3. The process theory \(\text{BSP}^{\text{drt}*}(A)\) (with \(a \in A\)).

The axioms of theory \(\text{BSP}^{\text{drt}*}(A)\) are given in Table 9.3. Axioms DD (Delayable Deadlock), DT (Delayable Termination) and DA (Delayable Actions) define the any-time-slice constants and action-prefix operators in terms of their current-time-slice counterparts and time iteration. Axiom DA illustrates that the any-time-slice action prefix can be interpreted as a delayable action. Axiom ATS (Any Time Slice) recursively defines time iteration. Axiom DRTIF (Discrete Relative Time Iteration Factorization) expresses that time factorization, i.e., the equational equivalent of (weak) time determinism, also applies to time iteration. Axiom DRTA (Discrete Relative Time Axiom) explains that also for time iteration is measured relative to the previous action execution time. Axiom TITI (Time Iteration Time Iteration) says that two consecutive time iterations are equivalent to only one time iteration. As a consequence, any number of consecutive time iterations is considered to be equivalent to a single one.

It is not the case that the newly introduced operators can all be eliminated. Nevertheless, the newly introduced syntax has some redundancy in the sense that either the time-iteration operator or the other newly introduced operators can be eliminated from closed terms. Definition 9.3.2 (Basic \(\text{BSP}^{\text{drt}*}(A)\)-terms) is extended in order to incorporate the delayable constants and actions. Note that it uses the \(n\)-fold time prefix notation introduced just before Definition 9.3.2.

## Definition 9.5.1 (Basic \(\text{BSP}^{\text{drt}*}(A)\)-terms)
The set of basic terms over the signature of theory \(\text{BSP}^{\text{drt}*}(A)\) is defined inductively as follows:
- (i) terms \(\sigma^n 0, \sigma^n 1\) are basic terms, for each \(n \in \mathbf{N}\);
- (ii) for each basic term \(p\), action \(a \in A\), and \(n \in \mathbf{N}\), \(\sigma^n_a.p\) is a basic term;
- (iii) if \(p, q\) are basic terms, then \(p + q\) is a basic term.

Again, a closed term can be reduced to a basic term, thereby eliminating the time-iteration operator.

## Proposition 9.5.2 (Reduction to basic terms)
Let \(p\) be a closed \(\text{BSP}^{\text{drt}*}(A)\)-term. There is a basic \(\text{BSP}^{\text{drt}*}(A)\)-term \(q\) such that \(\text{BSP}^{\text{drt}*}(A) \vdash p = q\).

*Proof* See Exercise 9.5.2. \(\square\)

## Theorem 9.5.3 (Conservative ground-extension)
Theory \(\text{BSP}^{\text{drt}*}(A)\) is a conservative ground-extension of theory \(\text{BSP}^{\text{drt}}(A)\).

*Proof* The theorem follows from meta-results in the style of the results of Chapter 3, in particular Theorem 3.2.21 (Conservativity), for the generalized operational framework with transition systems with multiple types of transitions and/or state predicates as treated in (Baeten & Verhoef, 1995). The proof is based on the term model given below (although the result is model independent). \(\square\)

A model is constructed for theory \(\text{BSP}^{\text{drt}*}(A)\) by associating a timed transition system with each closed term and then considering timed-bisimilarity equivalence classes of these timed transition systems. The term algebra for theory \(\text{BSP}^{\text{drt}*}(A)\) is the algebra \(\mathbb{P}(\text{BSP}^{\text{drt}*}(A)) = (\text{C}(\text{BSP}^{\text{drt}*}(A)), +, (a\dots)_{a \in A}, (d\dots)_{d \in A}, \sigma\dots, 0, 0, 1, 1)\). The term deduction system of Table 9.4 gives a timed deduction system for each term in this algebra.

## Proposition 9.5.4 (Congruence)
Timed bisimilarity is a congruence on algebra \(\mathbb{P}(\text{BSP}^{\text{drt}*}(A))\).

*Proof* As before, it follows from the format of the deduction rules; see also the proof of Theorem 9.4.3. \(\square\)

The term model of \(\text{BSP}^{\text{drt}*}(A)\) is the quotient algebra \(\mathbb{P}(\text{BSP}^{\text{drt}*}(A)) / \equiv_{\leftrightarrow_t}\).

## Theorem 9.5.5 (Soundness)
Theory \(\text{BSP}^{\text{drt}*}(A)\) is a sound axiomatization of the algebra \(\mathbb{P}(\text{BSP}^{\text{drt}*}(A)) / \equiv_{\leftrightarrow_t}\), i.e., \(\mathbb{P}(\text{BSP}^{\text{drt}*}(A)) / \equiv_{\leftrightarrow_t} \models \text{BSP}^{\text{drt}*}(A)\).

| | |
|---|---|
| constant: 0, 1; unary: \((a.\_)_{a \in A}, \sigma^*_-;\) | |
| \(x, x';\) | |
| \(1_n \quad 1 \sim_n \quad 0 \sim_n\) | |
| \(a.x \xrightarrow{a} x \quad a.x \sim_n\) | |
| \(\sigma^- * x \sim_n \quad \frac{x !_n}{\sigma^- * x !_{n+m}} \quad \frac{x \xrightarrow{a} x'}{\sigma^- * x \xrightarrow{a} x'}\) | |

Table 9.4. Term deduction system for \(\text{BSP}^{\text{drt}*}(A)\) (\(a \in A, n, m \in \mathbf{N}\)).

*Proof* See Exercise 9.5.3.

Also ground-completeness can be shown as before. The following lemma is in line with the lemmas for earlier ground-completeness proofs.

## Lemma 9.5.6 (Towards completeness)
For any closed \(\text{BSP}^{\text{drt}*}(A)\)-terms \(p\) and \(p'\) and arbitrary \(a \in A, n \in \mathbf{N}\):
- (i) if \(p \sim_n\), then \(\text{BSP}^{\text{drt}*}(A) \vdash p = \sigma^0 + p\);
- (ii) if for all \(m \ge n\), \(p \sim_m\), then \(\text{BSP}^{\text{drt}*}(A) \vdash p = \sigma^0 + p\);
- (iii) if \(p !_n\), then \(\text{BSP}^{\text{drt}*}(A) \vdash p = \sigma^1 + p\);
- (iv) if for all \(m \ge n\), \(p !_m\), then \(\text{BSP}^{\text{drt}*}(A) \vdash p = \sigma^1 + p\);
- (v) if \(p \xrightarrow{a} p'\), then \(\text{BSP}^{\text{drt}*}(A) \vdash p = \sigma^0 \cdot p' + p\);
- (vi) if for all \(m \ge n\), \(p \xrightarrow{a} p'\), then \(\text{BSP}^{\text{drt}*}(A) \vdash p = \sigma^0 \cdot p' + p\).

*Proof* As in the proof of Lemma 9.4.6, these properties are proven via induction on \(n\), using structural induction in the inductive step. Based on Proposition 9.5.2 (Reduction to basic terms) and Theorem 9.5.5 (Soundness of \(\text{BSP}^{\text{drt}*}(A)\)), it is sufficient to prove the properties for basic terms. The proofs need the following fact: if \(p'\) is a basic \(\text{BSP}^{\text{drt}*}(A)\)-term and \(p \xrightarrow{a} p'\) for some \(a \in A, n \in \mathbf{N}\), then also \(p'\) is a basic \(\text{BSP}^{\text{drt}*}(A)\)-term. This can easily be established by induction on the depth of the derivation of the transition.

## Lemma 9.5.7
Let \(p, q,\) and \(r\) be closed \(\text{BSP}^{\text{drt}*}(A)\)-terms. If \((p+q)+r \leftrightarrows r\), then \(p + r \leftrightarrows r\) and \(q + r \leftrightarrows r\).

*Proof* See Exercise 9.5.4.

## Theorem 9.5.8 (Ground-completeness)
Theory \(\text{BSP}^{\text{drt}*}(A)\) is a ground-complete axiomatization of the term model \(\mathbb{P}(\text{BSP}^{\text{drt}*}(A)) / \approx_1\), i.e., for any closed \(\text{BSP}^{\text{drt}*}(A)\)-terms \(p\) and \(q\), \(\mathbb{P}(\text{BSP}^{\text{drt}*}(A)) / \approx_2 \models p = q\) implies \(\text{BSP}^{\text{drt}*}(A) \vdash p = q\).

### Proof
Due to Proposition 9.5.2 (Reduction to basic terms) and the soundness of the axioms of \(\text{BSP}^{\text{drt}*}(A)\) (Theorem 9.5.5), it suffices to prove this theorem for basic terms. Let \(p\) and \(q\) be basic \(\text{BSP}^{\text{drt}*}(A)\)-terms. Suppose that \(\mathbb{P}(\text{BSP}^{\text{drt}*}(A)) / \approx_2 \models p = q\), i.e., \(p \approx_1 q\). It must be shown that \(\text{BSP}^{\text{drt}*}(A) \vdash p = q\). Since bisimilarity is a congruence on \(\mathbb{P}(\text{BSP}^{\text{drt}*}(A))\) (Proposition 9.5.4), \(\text{BSP}^{\text{drt}*}(A)\) is a sound for \(\mathbb{P}(\text{BSP}^{\text{drt}*}(A)) / \approx_2\) (Theorem 9.5.5), it suffices to prove that, for all basic terms \(p\) and \(q\),

\[ p + q \approx_1 q \implies \text{BSP}^{\text{drt}*}(A) \vdash p + q = q \quad (9.5.1) \]

and

\[ p \approx_1 p + q \implies \text{BSP}^{\text{drt}*}(A) \vdash p = p + q. \quad (9.5.2) \]

Property (9.5.1) is proven by induction on the total number of symbols in basic terms \(p\) and \(q\). The proof of property (9.5.2) is similar and therefore omitted. Assume \(p + q \approx_1 q\) for some basic terms \(p\) and \(q\). The base case of the induction corresponds to the case that the total number of symbols in \(p\) and \(q\) equals two, namely when \(p\) and \(q\) are both equal to 0, 1, or 1.

- (i) Assume \(p \equiv 0\). Using Axioms A6DR and A1, it trivially follows that \(\text{BSP}^{\text{drt}*}(A) \vdash p + q = 0 + q = q + 0 = q\).
- (ii) Assume \(p \equiv 0\). By Table 9.4, \(p \sim_n q\) for all \(n \in \mathbf{N}\). By Table 9.2 also \(p + q \sim_n q\) for all \(n \in \mathbf{N}\). Therefore, as \(p + q \approx_1 q\), also \(q \sim_n q\) for all \(n \in \mathbf{N}\). Following Lemma 9.5.6 (ii), \(\text{BSP}^{\text{drt}*}(A) \vdash t = 0 + q\). Then, \(\text{BSP}^{\text{drt}*}(A) \vdash p + q = 0 + q = q\).
- (iii) Assume \(p \equiv 1\). Then, \(p + 1 \downarrow_0\) and thus \((p + q) \downarrow_0\). As \(p + q \approx_1 q\), also \(q \downarrow_0\). By Lemma 9.5.6 (iii), \(\text{BSP}^{\text{drt}*}(A) \vdash q = 1 + q\). Hence, \(\text{BSP}^{\text{drt}*}(A) \vdash p + q = 1 + q = q\).
- (iv) Assume \(p \equiv 1\). By Table 9.4, \(p \downarrow_n\) for all \(n \in \mathbf{N}\). By Table 9.2 also \((p + q) \downarrow_n\) for all \(n \in \mathbf{N}\). Therefore, as \(p + q \approx_1 q\), also \(q \downarrow_n\) for all \(n \in \mathbf{N}\). Following Lemma 9.5.6 (iv), \(\text{BSP}^{\text{drt}*}(A) \vdash t = 1 + q\). Then, \(\text{BSP}^{\text{drt}*}(A) \vdash p + q = 1 + q = q\).

The proof of the inductive step consists of a case analysis based on the structure of term \(p\). Using Lemmas 9.5.6 and 9.5.7, this proceeds as in the proof of Theorem 9.4.8 (Ground-completeness \(\text{BSP}^{\text{drt}}(A)\)).





## Exercises

- 9.5.1 证明以下命题对所有 BSP^dt+(A)-项 x 和 y，以及所有 a ∈ A 成立：
- (a) BSP^dt+(A) ⊢ a.x + 0 = a.x;
- (b) BSP^dt+(A) ⊢ σ.x + x^y = y.x + σ.(x + σ^y);
- (c) BSP^dt+(A) ⊢ a.x + a.y = a.x;
- (d) BSP^dt+(A) ⊢ σ.x + a.x^* = σ.x.

- 9.5.2 证明命题 9.5.2（归约到基本项）。
- 9.5.3 证明定理 9.5.5（可靠性）。
- 9.5.4 证明引理 9.5.6（趋向完备性）和 9.5.7。

## 9.6 BSP(A) 与 BSP^dt+(A) 之间的关系

本节详细讨论了无时序进程理论 BSP(A) 与有时序理论 BSP^dt+(A) 之间的关系。通常，在扩展一个理论时，人们会向签名中添加常量和/或算子，扩展公理集，并以一种方式扩展原始推导系统，使得对于旧签名而言没有任何变化。

比较 BSP(A) 和 BSP^dt+(A) 的签名，可以观察到后者确实是前者的扩展。该扩展包括常量 0 和 1、当前时间片动作前缀算子 a_、时间前缀算子 σ_、以及时间迭代前缀算子 σ^*。然而，理论 BSP^dt+(A) 并不是定义 2.2.14 中定义的 BSP(A) 的扩展，因为 BSP(A) 的公理 A6 未包含在 BSP^dt+(A) 中。不过，可以证明理论 BSP^dt+(A) 是一个基扩展，如定义 2.2.18 所定义，参见练习 9.6.1。此外，如下文所述，BSP^dt+(A) 实际上是 BSP(A) 的保守基扩展。

在操作框架中，与无时序设置中存在的转换和终止相比，有时序设置具有表示时间片的自然数作为额外参数，以及可能的延迟作为额外谓词。尽管如此，任何两个在有时序设置中时序双相似的闭 BSP(A)-项，在无时序设置中也是双相似的，反之亦然。

### 命题 9.6.1（时序 vs. 强双相似性）对于闭 BSP(A)-项 p 和 q，p ⋔_t q 当且仅当 p ⋔ q。

证明 假设 p ⋔_t q。假设这种时序双相似性由闭 BSP^dt+(A)-项上的关系 R 见证，即 R 是一个时序双模拟且 (p, q) ∈ R。注意，如果 p -> p'，则 p' 是 p 的子项，因此如果 p 是 BSP(A)-项，那么 p' 也是 BSP(A)-项。由此可见，有时序模型中 BSP(A)-项的转换系统与无时序模型中具有相同的状态。此外，\( p \xrightarrow{\rho} p' \) 在无时序模型中成立当且仅当 \( p \xrightarrow{n} p' \) 在有时序模型中成立（对所有 \( n \in \mathbf{N} \)），同样，\( p \downarrow \) 在无时序模型中成立当且仅当 \( p \downarrow_\mu \) 在有时序模型中成立（对所有 \( n \in \mathbf{N} \)）。因此，关系 R 也是 BSP(A) 项代数上的双模拟关系，表明 \( p \Leftrightarrow q \)。另一个蕴含关系由类似的推理得出。

利用其中这一命题，可以证明 BSP\(^{dt*}\)(A) 是 BSP(A) 的保守基扩展。

### 定理 9.6.2（保守基扩展）
理论 BSP\(^{dt*}\)(A) 是理论 BSP(A) 的保守基扩展。

**证明** 根据定义 2.2.18（基扩展）和 2.2.19（保守基扩展），需要证明对于所有闭 BSP(A)-项 \( p \) 和 \( q \)，BSP(A) \(\vdash p = q\) 当且仅当 BSP\(^{dt*}\)(A) \(\vdash p = q\)。从左到右的蕴含关系，表明 BSP\(^{dt*}\)(A) 是 BSP(A) 的基扩展，源于以下观察：BSP(A) 的所有公理（公理 A6 除外）也是 BSP\(^{dt*}\)(A) 的公理，以及练习 9.6.1 的第一部分。另一个蕴含关系，表明保守性，可以如下证明。如果对于闭 BSP(A)-项 \( p \) 和 \( q \)，BSP\(^{dt*}\)(A) \(\vdash p = q\)，则由 BSP\(^{dt*}\)(A) 的可靠性可知 \( p \Leftrightarrow q \)。命题 9.6.1（时序 vs. 强双相似性）表明此时也有 \( p \Leftrightarrow q \)。由于 BSP(A) 是基完备的，定理 4.4.12，因此 BSP(A) \(\vdash p = q\)，从而完成证明。作为替代方案，可以通过第三章风格的元结果来证明该结果。有兴趣的读者请参阅 (Baeten et al., 2005)。

进程代数 ACP (Bergstra & Klop, 1984a; Baeten & Weijland, 1990) 使用动作常量而非动作前缀。在这一点上，可以体会到 ACP 方法的一个缺点。因为，ACP 中的动作常量 \( a \) 满足定律 \( a . 1 = a \)，并具有操作规则 \( a \xrightarrow{a} 1 \)。这意味着，在有时序理论中解释，经过若干个时间步后，\( a \) 被执行，*必然*接着是执行任意数量时间步然后终止的选项。这意味着像 \( a . 1 \) 或 \( a . 0 \) 这样的进程不能在 ACP 的保守有时序扩展中表达。如果，如 ACP 进程代数中常见的那样，进程 1 不存在，当添加静默动作时，这个问题仍会重新出现，因为此时定律 \( a . \tau = a \) 成立，导致 \( a \xrightarrow{} \tau \)，并且在有时序设置中，执行 a 之后必然允许执行任意数量的时间步。关于此问题的更详细讨论，有兴趣的读者请参阅 (Baeten & Reniers, 2007)。

## Exercises

- 9.6.1 证明 BSP^{dt*}(A) ⊢ p + p = 0 对闭 BSP(A)-项 p 成立。另外，给出 BSP^{dt*}(A) ⊢ p + 0 = p 对闭 BSP^{dt*}(A)-项 p 的一个反例。

## 9.7 进程理论 TCP^{dt*}(A, γ)

在本节中，进程理论 BSP^{dt*}(A) 被扩展到进程理论 TCP^{dt*}(A, γ)。这种扩展是通过将顺序合成算子 · –、当前时间片超时算子 v、封装算子 ∂H（其中 H ⊆ A）以及并行合成算子 ||、–||– 和 –|– 添加到 BSP^{dt*}(A) 的签名中获得的。

进程理论的公理给出于表 9.5。顺序合成与之前一样，但在这里，无时序理论中由 1 扮演的恒等角色由当前时间片终止常量 ↓ 接管（参见公理 A8DR 和 A9DR）。在此设置中，可以推导出 1 · x = 0* x。顺序合成算子有两个左零元：无时序不作为（参见公理 A7TDR）和可延迟不作为都充当此角色。公理 0 · x = 0（A7）已消失，因为它可以从剩余公理推导出来。无时序理论中的公理 a.x = y = a.(x · y)（A10）现在也可推导。公理 A10DRb 和 A10DRc 表明时间流逝是相对于前一个动作来衡量的，因此对未来动作没有后果：y 的时序相对于 x 的最后一个动作，无论时间前缀或时间迭代算子如何。

当前时间片超时算子，配合公理 RT01–5（来自“相对超时”），不允许所有初始时间流逝。它提取在当前时间片中执行动作或执行终止的行为部分。注意，方程 v(0*x) = v(x) 可以从给定的公理中推导出来。封装算子与之前定义的一样：封装不允许集合 H 中出现的动作，并允许包括时间流逝在内的所有其他行为。

在继续讨论理论中的其他算子和公理之前，以下命题总结了关于顺序合成、封装和当前时间片超时算子的一些简单恒等式，这些恒等式可以从理论中推导出来。

| 表达式 | 标签 | 表达式 | 标签 |
|---|---|---|---|
| (x + y) · z = x · z + y · z | A5 | v(1) = 1 | RT01 |
| (x · y) · z = x · (y · z) | A7 | v(0) = 0 | RT02 |
| 0 · x = 0 | A7DR | v(a.x) = a.x | RT03 |
| x | 1 = x | A8DR | v(x + y) = v(x) + v(y) | RT04 |
| 1 | x = x | A9DR | v(a.x) = 0 | RT05 |
| a.x.y = y . (x . y) | A10DRa | ∂_H(1) = 1 | D1DR |
| (a.x) . y = a . (x . y) | A10DRb | ∂_H(0) = 0 | D2DR |
| σ^a* . y = σ^a(x . y) | A10DRc | ∂_H(a.x) = 0 if a ∈ H | D3DR |
| | | ∂_H(a.x) = a.∂_H(x) if a ∉ H | D4DR |
| | | ∂_H(x + y) = ∂_H(x) + ∂_H(y) | D5 |
| | | ∂_H(σ^a(x)) = σ^a(∂_H(x)) | D7DR |
| x || y = x || y + y || x + x | y | M | | |
| 0 || x = 0 | LM1DR | | |
| 1 || x = 0 | LM2DR | | |
| a.x || y . (a.x || y) | LM3DR | | |
| (x + y) || z = x || z + y || z | LM4 | | |
| a.x . (v(y) = 0) = | LM5DR | | |
| σ^a(||v(x)||) = σ^a(x || σ^a(z)) | LM6DR | | |
| σ^a*(||σ^a(x)||) = σ^a*(||x||^a + σ^a* ||x||) | LM7DR | | |
| x | y = y | x | SC1 | (x || y) | z = x | (y || z) | SC4 |
| x || 1 = x | SC2 | (x | y) | z = x | (y | z) | SC5 |
| 1 || x + 1 = 1 | SC3DR | (x || y) || z = x || (y || z) | SC6 |
| x . | 0 = x | SC8DR | (x | y) || z = x | (y || z) | SC7 |
| x | x = x | CM1DR | | |
| (x + y) | z = x | z + y | z | CM3DR | | |
| 1 | 1 = 0 | CM4DR | | |
| a.x | b.y = c.x | y if γ(a, b) = c | CM5DR | | |
| a.x | b.y = 0 if γ(a, b) not defined | CM6DR | | |
| a.x | v(y) = 0 | CM7DR | | |
| σ^a . x | σ^a(x | y) | CM8DR | | |
| σ^a* | σ^a* = σ^a*(x | σ^a* + σ^a* | x) | CM9DR | | |

表 9.5. 进程理论 TCP^{dt*}(A, γ)（其中 a, b, c ∈ A）。

### 命题 9.7.1（TCP^{dt*}(A, γ) 中的恒等式）对于任何 TCP^{dt*}(A, γ)-项 x, y，动作 a ∈ A，以及 H ⊆ A，

- (i) TCP^{dt*}(A, γ) ⊢ v(0) = 0;





## 9.7 进程理论 TCP^drt*(A, γ)

- (ii) TCP^drt*(A, γ) | v(1) = 1;
- (iii) TCP^drt*(A, γ) | v(a.x) = a.x;
- (iv) TCP^drt*(A, γ) | v(σ.x) = v(x);
- (v) TCP^drt*(A, γ) | δ_H(0) = 0;
- (vi) TCP^drt*(A, γ) | δ_H(1) = 1;
- (vii) for \(a \in H\), TCP^drt*(A, γ) | δ_H(a.x) = 0;
- (viii) for \(a \notin H\), TCP^drt*(A, γ) | δ_H(a.x) = a.δ_H(x);
- (ix) TCP^drt*(A, γ) | 0.x = 0;
- (x) TCP^drt*(A, γ) | 1.x = σ.x;
- (xi) TCP^drt*(A, γ) | a.x . y = a.(x.y);
- (xii) TCP^drt*(A, γ) | σ.x + 0 = σ.x.

证明 参见练习 9.7.1。

并行组成及其辅助并行组成算子的公理是这样规定的：只有当两个组件都允许这种延迟时，并行进程才能延迟。在每个时间片内，并行进程交错执行它们的动作或进行通信。为了尽可能贴近无时设定中公理的解释，左合并和通信合并也必须同步时间流逝（公理 LM6DR 和 CM8DR）。空进程 1 仍然是并行组成的单位元（公理 SC2）。无时理论的一些公理不再完全普遍有效，例如，0 || x = 0 (LMI) 对于所有进程 x 都不成立（例如取 x = 0），而仅对那些允许任意初始延迟的进程成立，即按照表 9.3 中公理 DD、DT 和 DA 的意义所指的可延迟进程。可延迟进程是可以写成 σ^δ(v) 形式的进程。公理 ATS 意味着时间流逝不影响可延迟进程。以下提议给出了一些可从 TCP^drt*(A, γ) 推导的关于并行组成算子的恒等式。这些恒等式中的大多数直接源自无时理论 TCP(A, γ) 的公理。其中一些实际上与该理论的公理相同，而另一些则是仅为可延迟进程重新表述的公理。

### **提议 9.7.2（TCP^drt*(A, γ) 中的恒等式）** 对于任意的 TCP^drt*(A, γ) 项 x, y 以及 A 中的动作 a, b, c，

- (i) TCP^drt*(A, γ) ↾ σ.x || y = σ.(x || y);
- (ii) TCP^drt*(A, γ) ↾ 0 || σ^δ(v) = 0;
- (iii) TCP^drt*(A, γ) ↾ 1 || σ^δ(v) = 0;
- (iv) TCP^drt*(A, γ) ↾ a.x || σ^δ(v) = a.(x || σ^δ(v));
- (v) TCP^drt*(A, γ) ↾ 0 || σ^δ(v) = 0;
- (vi) TCP^drt*(A, γ) ↾ 1 || 1 = 1;
- (vii) TCP^drt*(A, γ) ↾ 1 ||| 1 = 1;
- (viii) TCP^drt*(A, γ) ↾ a . x = 1 || x = 0;
- (ix) TCP^drt*(A, γ) ↾ a . x || b . y = c . x || y if γ(a, b) = c;
- (x) TCP^drt*(A, γ) ↾ a . x || b . y = 0 if γ(a, b) is not defined;
- (xi) TCP^drt*(A, γ) ↾ 1 || σ^ω(v) + 1 = 1.

证明 参见练习 9.7.2。

下一提议的第一个性质表明，第 7.7 节无时进程理论 TCP(A, γ) 签名上的项是可延迟的。对于无时进程，可延迟性可以用几种不同的方式表达，正如该性质所显示的。该提议中的第二个性质表明，无时进程在结束时也允许任意时间流逝。结合前两个提议，提议 9.7.3 意味着无时理论的公理在定时设定中对于无时理论的项仍然有效（练习 9.7.4）。

### **提议 9.7.3（无时进程的可延迟性）** 对于任意闭合的 TCP(A, γ) 项 p，
TCP^drt*(A, γ) ↾ p = 1 · p = σ^α p = σ^ω v(p)

且
TCP^drt*(A, γ) ↾ p ↓ p · 1.

证明 参见练习 9.7.3。

如预期，与 BSP^drt*(A) 相比，TCP^drt*(A, γ) 中新引入的算子可以被消去。

### **定理 9.7.4（消去）** 对于任何闭合的 TCP^drt*(A, γ) 项 p，存在一个闭合的 BSP^drt*(A) 项 q，使得 TCP^drt*(A, γ) ↾ p = q。

证明 只需证明，对于任何闭合的 TCP^drt*(A, γ) 项 p，存在一个基本的 BSP^drt*(A) 项 q（参见定义 9.5.1），使得 TCP^drt*(A, γ) ↾ p = q。证明不使用重写，因为 TCP^drt*(A, γ) 的公理不适合这种证明形式。相反，证明使用归纳。（另请注意，练习 4.5.4 也要求基于归纳的消去定理证明。）需要以下性质：

- (i) 对于任何基本的 BSP^drt*(A) 项 p，存在一个基本的 BSP^drt*(A) 项 q，使得 TCP^drt*(A, γ) ↾ v(p) = q;
- (ii) 对于任何基本的 BSP^drt(A) 项 p 和任何 H ⊆ A，存在一个基本项 q，使得 TCP^drt(A, γ) ⊢ ∂_H(p) = q;
- (iii) 对于任何基本项 p 和 p'，存在一个基本项 q，使得 TCP^drt(A, γ) ⊢ p · p' = q;
- (iv) 对于任何基本项 p 和 p'，存在一个基本项 q，使得 TCP^drt(A, γ) ⊢ p || p' = q;
- (v) 对于任何基本项 p 和 p'，存在一个基本项 q，使得 TCP^drt(A, γ) ⊢ p | p' = q;
- (vi) 对于任何基本项 p 和 p'，存在一个基本项 q，使得 TCP^drt(A, γ) ⊢ p ||| p' = q;

前三个性质通过对基本项 p 的结构进行归纳来证明。对于第三个性质，当 p 为 σ^1 形式时，需要考虑 p' 的形式，并结合提议 9.7.1（TCP^drt(A, γ) 中的恒等式）的第十项以及时间迭代的公理。

最后三个性质通过对 p 和 p' 的符号数进行同时归纳来证明。在这三种情况中的第一种中，如果 p' 是选择组成，则需要考虑几种子情况。

现在可以通过将性质 (i)-(vi) 应用于消去所有六个与 BSP^drt(A) 相比在 TCP^drt(A, γ) 中新引入的算子来完成证明，从包含任何新算子的最小子项开始，逐步向外展开。证明的细节留作练习 9.7.13。

项模型可以按照与之前相同的思路构建，只是需要引入一类辅助算子。目前尚不清楚是否存在不依赖此类辅助算子的 TCP^drt(A, γ) 项推演系统。虽然并非严格必要，但辅助算子首先在等式理论中引入。对于每个自然数 n，移位算子 n >> - 将进程在时间上移动 n 个时间片。将 n >> - 算子应用于进程，结果是 n 个时间单位流逝后剩余的行为。表 9.6 展示了带有移位算子的理论 TCP^drt ⋙ (A, γ)、TCP^drt*(A, γ)。

作为 TCP^drt ⋙ (A, γ) 中推导的示例，请考虑以下内容：TCP^drt ⋙ (A, γ) ⊢ (n+1) >> σ*(a.1+σ0) = (n+1) >> σ*(v.a_1)(n+1) >> σ*(σ0 = σ*v.a_1.(n+1) >> σ*σ0 = σ*q.a_1+n >> σ*0 = σ*q.a_1+σ*0 = σ*(a_1+0) = σ*q.a_1 = a_1。

此时，可以按标准方式为扩展理论 TCP^drt ⋙ (A, γ) 构建项模型。所得模型也是理论 TCP^drt*(A, γ) 的模型。项推演系统 TDS(TCP^drt ⋙ (A, γ)) 包含

| 表达式 | 标签 |
|---|---|
| \( 0 \gg x = x \) | SH1 |
| \( n \gg 0 = 0 \) | SH2 |
| \( (n + 1) \gg x = 0 \) | SH3 |
| \( (n + 1) \gg a.x = 0 \) | SH4 |
| \( n \gg (x + y) = n \gg x + n \gg y \) | SH5 |
| \( (n + 1) \gg a.x = n \gg x \) | SH6 |
| \( n \gg v^*(x) = v^*(v(x)) \) | SH7 |

表 9.6. TCP^drt*(A, γ) 移位算子的公理（a ∈ A，n ∈ ℕ）。

以及来自 TDS(BSP^drt*(A)) 的推演规则，此外还有表 9.7 中给出的推演规则。

顺序组成和封装的规则是直接的。‘当前’算子 v 仅允许在当前时间片中进行活动，因此时间戳为 0。对于并行组成，为了发生终止或通信，两个组件必须在同一时间片中都允许此情况。如果一个组件自身执行一个动作，则另一个组件必须能够到达该动作发生的时间片；在该动作之后，另一个组件必须更新到该时间片。这是通过移位算子实现的。该算子的操作规则是直接的。

代数 P(TCP^drt* >> (A, γ)) = (C(TCP^drt* >> (A, γ)), +, \(\cdot\), \(\|\|\), \(\partial_H\), \((n \gg )_{n \in \mathbb{N}}\), \((a._H)_{a \in A}\), \(\sigma\), \(v^*, (\partial_H)_{H \subseteq A}\), 0, 1, 0, 1) 是理论 TCP^drt* >> (A, γ) 的项代数。

### **提议 9.7.5（同余）** 定时双仿真是项代数 P(TCP^drt* >> (A, γ)) 上的同余。

**证明** 项推演系统采用路径格式，因此同余立即成立；有关更多说明，请参见定理 9.4.3 的证明。

### **定义 9.7.6（TCP^drt* >> (A, γ) 的项模型）** 理论 TCP^drt* >> (A, γ) 的项模型是商代数 P(TCP^drt* >> (A, γ)) / \(\equiv_\mathrm{ax}\)。

### **定理 9.7.7（可靠性）** 理论 TCP^drt* >> (A, γ) 是 P(TCP^drt* >> (A, γ)) / \(\equiv_\mathrm{ax}\) 的可靠公理化，即 P(TCP^drt* >> (A, γ)) / \(\equiv_\mathrm{ax}\) \(\vdash\) TCP^drt* >> (A, γ)。





TDS(TCPdrt**(A, γ))
TDS(BSP(drt**(A)):

x, x', y, y' ...
x ↓_n y ↓_m
x · y ↓_{n+m}
x ↓_n x'
x · y ↓_n x' · y
x ↓_n y ↓_m
x · y ↓_m x · y'
x ↓_n y ↓_m
x · y ↓_{n+m}
x · y ↓_n
x ↓_n ~n→m
x ↓_n ~n→m
x ↓_0
v(x) ↓_0
x ↓_0 a → x'
v(x) ↓_0 a → x'
x ↓_n
∂_H(x) ↓_n
a ∉ H
x ↓_n a → x'
a ∉ H
x ↓_n ~n→m
∂_H(x) ↓_n ~n→m
x ↓_n y ↓_n
x || y ↓_n
x ↓_n y ↓_n
x || y ↓_n
x ↓_n a → x' y ↓_n
x || y ↓_n a → x' || y
x ↓_n ~n→n
y ↓_n a → y'
x || y ↓_n a → x' || y
x ↓_n a → x' y ↓_n
x || y ↓_n a → x || y'
x ↓_n ~n→n
y ↓_n ~n→n
x || y ↓_n ~n→n
x ↓_n a → x' y ↓_n a → y'
(x || y) ↓_n a → (x' || y')
x ↓_n a → x' y ↓_n b → y'
(x || y) ↓_n c → (x' || y')
x ↓_n ~n→n
y ↓_n ~n→n
x || y ↓_n ~n→n
x ↓_n ~n→n
y ↓_n ~n→n
x || y ↓_n ~n→n
x ↓_{n+m} a → x'
n >> x ↓_m a → x'
x ↓_{n+m}
n >> x || m
x ↓_{n+m}
n >> x ~m→m

表 9.7. TCPdrt** >> (A, γ) 的项推导系统（其中 a, b, c ∈ A，n, m ∈ N，且 H ⊆ A）。

证明 参见练习 9.7.14。

### 定理 9.7.8（基完全性）
理论 TCPdrt** >> (A, γ) 是一个完备的公理化，项模型 P(TCPdrt** >> (A, γ)) / ≈_i，即，对于任何闭合的 TCPdrt** >> (A, γ)-项 p 和 q，P(TCPdrt** >> (A, γ)) / ≈_i ⊢ p = q 蕴含 TCPdrt** >> (A, γ) ⊢ p = q。

证明 证明沿常规思路进行，参见例如定理 6.3.9（TSP(A) 的基完全性），但使用带有多种类型转换和/或状态谓词的广义操作框架与转换系统，参考 (Baeten & Verhoef, 1995)。

为结束本节，值得观察的是，本节发展的过程理论相对于早期的定时和非定时理论是保守的基扩展。

### 定理 9.7.9（保守基扩展）
理论 TCPdrt* >> (A, γ) 是理论 BSPdrt*(A) 的保守基扩展。

证明 该定理源自关于带有多种类型转换和/或状态谓词的广义操作框架与转换系统的结果，参考 (Baeten & Verhoef, 1995)。

### 定理 9.7.10（保守基扩展）
理论 TCPdrt* >> (A, γ) 是理论 TCP(A, γ) 的保守基扩展。

证明 证明使用了命题 9.6.1（定时与强双相似性）对闭合 TCP(A, γ)-项的推广，然后沿定理 9.6.2（保守基扩展）的相同思路进行。替代证明使用 (Baeten et al., 2005) 的元理论或练习 9.7.4 的结果。

### 练习

- 9.7.1 证明命题 9.7.1（TCPdrt*(A, γ) 中的恒等式）。
- 9.7.2 证明命题 9.7.2（TCPdrt*(A, γ) 中的恒等式）。
- 9.7.3 证明命题 9.7.3（非定时进程的可延迟性）。
- 9.7.4 证明，对于所有闭合的 TCP(A, γ)-项，非定时进程理论 TCP(A, γ) 的所有公理都可从 TCPdrt*(A, γ) 的公理推导出来。
- 9.7.5 证明 TCPdrt*(A, γ) |= v(∂H(p)) = ∂H(v(p))，对所有 H ⊆ A 和所有闭合的 TCPdrt*(A, γ)-项 p 成立。
- 9.7.6 证明 TCPdrt*(A, γ) ⊢ ↓ | p = v(∂a(p))，对所有闭合的 TCPdrt*(A, γ)-项 p 成立。
- 9.7.7 证明，在从 TCPdrt*(A, γ) 得到的进程理论中，通过移除公理 1 || 1 = 1 和 a.x || 1 = 0，并添加公理 1 || x = v(∂a(x))，被移除的恒等式均可推导。
- 9.7.8 证明 TCPdrt*(A, γ) ⊢ 1 | p = ∂a(p)，对所有闭合的 TCPdrt*(A, γ)-项 p 成立。
- 9.7.9 证明以下恒等式可从 TCPdrt*(A, γ) 推导，对所有 TCPdrt*(A, γ)-项 x, y 成立。
  - (a) 1 || 1 = 1;
  - (b) 1 || σ.x = σ.1 || x;
  - (c) 1 || (x + y) = 1 || x + 1 || y.
- 9.7.10 确定以下恒等式是否可从理论 TCPdrt*(A, γ) 推导；如果是，给出推导；如果不是，给出反例。
  - (a) σ^x || σ^y = σ^a(σ^x || σ^y);
  - (b) σ^x || x* y = σ^a(σ^x || x* σ^y);
  - (c) σ^x || σ^y σ* = σ^a(σ^x || σ^y σ*).
- 9.7.11 确定以下恒等式是否可从理论 TCPdrt*(A, γ) 推导，对闭合项 p 和 q 成立；如果是，给出证明；如果不是，给出反例。
  - (a) σ^p p || v(q) = v(p) || v(q);
  - (b) σ^p p || q(q) = v(p) || v(q);
  - (c) σ^p p || σ^q q = σ^p(p || σ^q q);
  - (d) σ^{v(p)} || σ^{v(q)} = σ^v(σ(p) || v(q)).
- 9.7.12 证明恒等式 σ^x(x || y) = σ^x || σ^y 不可从 TCPdrt*(A, γ) 的公理推导。
- 9.7.13 证明定理 9.7.4（消去）。
- 9.7.14 证明定理 9.7.7（健全性）。

## 9.8 Fischer 协议

Fischer 协议（Lamport, 1987）是一种广为人知的定时进程互斥协议。本节使用扩展了递归的理论 TCPdrt*(A, γ) 来描述该协议。协议被线性化，即以线性递归规范的形式编写，并给出了与协议对应的定时转换系统。递归在本章前面的章节中尚未正式引入。递归可以像在非定时理论中一样添加，只是时间前缀算子 σ… 也应被视为递归变量的保护符。另一方面，时间迭代不能被视为保护符。

互斥在进程拥有所谓临界区的上下文中是相关的。互斥协议的目标是保证，在任何时刻，最多只有一个进程（以下称为协议实体，以与其他进程区分开来）处于临界区，并结合要求在每个时刻至少有一个协议实体能够继续执行。

使用 Fischer 协议来保证互斥的协议实体使用共享变量来交换信息。一个想要进入其临界区的协议实体会检查共享变量的值是否为 0，这表示没有实体正在尝试进入临界区。然后，它将其唯一标识符分配给共享变量。如果在一段时间后变量仍然保持该值，它决定进入临界区。否则，它将稍后再试。在实体进入临界区之前引入的延迟导致协议实体等待足够长的时间，以便其他同时分配了其唯一标识符的协议实体有足够的时间这样做。这是保证互斥属性所必需的。

在本节描述的 Fischer 协议变体中，只考虑两个协议实体，它们使用唯一标识符 1 和 2。协议实体可以对共享变量 x 执行两个操作。第一个操作是检查变量的值；第二个操作是向变量赋值。在本节的描述中，假设向共享变量赋值以及对共享变量进行特定值的测试都不耗时，即瞬时发生。

在 TCPdrt*(A, γ) 中，共享变量 x 由一组递归变量 X_v 建模，其中 v 表示 x 的值。两个实体对共享变量的操作通过通信来建模。共享变量进程始终愿意通过操作 !(x = v) 将其值发送到环境中。当然，这不会影响变量的值。另一方面，共享变量进程通过操作 ?(x := w) 接收对变量的赋值，其中 w 是某个值。当然，变量的值会相应调整。最后，变量可以在任何时候终止。该行为由以下递归方程描述：

X_v = 1 + {(x = v).X_v + ∑_{w ∈ {0,1,2}} ?(x := w).X_w}





从公理操作角度来看，变量的一个等价但更便捷的规范如下，其中删除了任意时片终止和任意时片动作前缀，并将所有初始时间流逝合并为一个求和项：

```
X_v = 1 + ![x := r].X_v + \sum_{w \in \{0, 1, 2\}} ?(x := w).X_w + \sigma.X_v.
```

本节所述 Fischer 协议版本中发挥作用的两个协议实体具有相似行为。唯一的区别是它们的身份不同，分别为 1 和 2。设置共享变量的值与针对该同一值测试共享变量之间的延迟期被取为一个时间单位，鉴于向共享变量写入值是瞬时的这一假设，这已足够。此外，一旦协议实体进入其临界区，它可以在那里停留任意长时间。协议实体的递归规范如下。递归变量 \( A \) 描述协议实体 1，递归变量 \( B \) 描述协议实体 2。

```
A = 1 + ?(x = 0).!(x := 1).\sigma.
( ?(x = 0).A
+ ?(x = 1).enterCS_1.leaveCS_1.!(x := 0).A
+ ?(x = 2).A
).
```

```
B = 1 + ?(x = 0).!(x := 2).\sigma.
( ?(x = 0).B
+ ?(x = 1).B
+ ?(x = 2).enterCS_2.leaveCS_2.!(x := 0).B
).
```

整个系统由递归变量 \( FP \) 给出，其递归规范如下：

```
FP = \delta_H(A || X_0 || B),
```

其中对于所有 \(\alpha \in \{x = i, x := i \mid i \in \{0, 1, 2\}\}\)

```
\gamma(!\alpha, ?\alpha) = \gamma(?\alpha, !\alpha) = ?\alpha
```

且 \(\gamma\) 在其他情况下未定义，并且其中

```
H = \{\alpha, \overline{\alpha} | \alpha \in \{x = i, x := i | i \in \{0, 1, 2\}\}\}.
```

利用公理，可以轻松获得 Fischer 协议的线性版本。首先，介绍协议实体本身的线性版本。递归变量 \( A_i \) 描述协议实体 1，递归变量 \( B_i \) 描述协议实体 2。可以证明 \((\text{TCP}^{\text{det}} + \text{RSP})(A, \gamma) \vdash A = A_0\) 且 \((\text{TCP}^{\text{det}} + \text{RSP})(A, \gamma) \vdash B = B_0\)。

```
+   A_0 = 1 + ?(x=0).A_1 + \sigma.A_0
+   A_1 = !(x:=1).A_2
+   A_2 = \sigma.A_3
+   A_3 = ?(x=0).A_0 + ?(x=1).A_4 + ?(x=2).A_0
+   A_4 = \underline{enterCS_1}.A_5
+   A_5 = \underline{leaveCS_1}.A_6 + \sigma.A_5
+   A_6 = !(x:=0).A_0

+   B_0 = 1 + ?(x=0).B_1 + \sigma.B_0
+   B_1 = !(x:=2).B_2
+   B_2 = \sigma.B_3
+   B_3 = ?(x=0).B_0 + ?(x=1).B_0 + ?(x=2).B_4
+   B_4 = \underline{enterCS_2}.B_5
+   B_5 = \underline{leaveCS_2}.B_6 + \sigma.B_5
+   B_6 = !(x:=0).B_0
```

线性化进程 FP（可推导等于 \(\partial_H(A_0 \parallel X_0 \parallel B_0)\)）得出以下 32 个递归方程。递归变量 \(S_{ijk}\) 对应于进程项 \(\partial_H(A_i \parallel X_j \parallel B_k)\)，这意味着 \(FP \equiv S_{000}\)。

```
+   S_{000} = \partial_H(A_0 \parallel X_0 \parallel B_0)
+   = 1 + ?(x=0).\partial_H(A_1 \parallel X_0 \parallel B_0)
+   + ?(x=0).\partial_H(A_0 \parallel X_0 \parallel B_1) + \sigma.\partial_H(A_0 \parallel X_0 \parallel B_0)
+   = 1 + ?(x=0).S_{100} + ?(x=0).S_{001} + \sigma.S_{000}
+   S_{100} = \partial_H(A_1 \parallel X_0 \parallel B_0)
+   = ?(x:=1).\partial_H(A_2 \parallel X_1 \parallel B_0) + ?(x=0).\partial_H(A_1 \parallel X_0 \parallel B_1)
+   = ?(x:=1).S_{210} + ?(x=0).S_{101}
+   S_{001} = \partial_H(A_0 \parallel X_0 \parallel B_1)
+   = ?(x=0).\partial_H(A_1 \parallel X_0 \parallel B_1) + ?(x:=2).\partial_H(A_0 \parallel X_2 \parallel B_2)
+   = ?(x=0).S_{101} + ?(x:=2).S_{022}
+   S_{210} = \partial_H(A_2 \parallel X_1 \parallel B_0)
+   = \sigma.\partial_H(A_3 \parallel X_1 \parallel B_0)
+   = \sigma.S_{310}
+   S_{101} = \partial_H(A_1 \parallel X_0 \parallel B_1)
+   = ?(x:=1).\partial_H(A_2 \parallel X_1 \parallel B_1) + ?(x:=2).\partial_H(A_1 \parallel X_2 \parallel B_2)
+   = ?(x:=1).S_{211} + ?(x:=2).S_{122}
```

$S_{022} = \partial_H(A_0 \parallel X_2 \parallel B_2)$
$= \sigma.\partial_H(A_0 \parallel X_2 \parallel B_3)$
$= \sigma.S_{023}$

$S_{310} = \partial_H(A_3 \parallel X_1 \parallel B_0)$
$= ?(x = 1).\partial_H(A_4 \parallel X_1 \parallel B_0)$
$= ?(x = 1).S_{410}$

$S_{211} = \partial_H(A_2 \parallel X_1 \parallel B_1)$
$= ?(x := 2).\partial_H(A_2 \parallel X_2 \parallel B_2)$
$= ?(x := 2).S_{222}$

$S_{122} = \partial_H(A_1 \parallel X_2 \parallel B_2)$
$= ?(x := 1).\partial_H(A_2 \parallel X_1 \parallel B_2)$
$= ?(x := 1).S_{212}$

$S_{023} = \partial_H(A_0 \parallel X_2 \parallel B_3)$
$= ?(x = 2).\partial_H(A_0 \parallel X_2 \parallel B_4)$
$= ?(x = 2).S_{024}$

$S_{410} = \partial_H(A_4 \parallel X_1 \parallel B_0)$
$= enterCS_1.\partial_H(A_5 \parallel X_1 \parallel B_0)$
$= enterCS_1.S_{510}$

$S_{222} = \partial_H(A_2 \parallel X_2 \parallel B_2)$
$= \sigma.\partial_H(A_3 \parallel X_2 \parallel B_3)$
$= \sigma.S_{323}$

$S_{212} = \partial_H(A_2 \parallel X_1 \parallel B_2)$
$= \sigma.\partial_H(A_3 \parallel X_1 \parallel B_3)$
$= \sigma.S_{313}$

$S_{024} = \partial_H(A_0 \parallel X_2 \parallel B_4)$
$= enterCS_2.\partial_H(A_0 \parallel X_2 \parallel B_5)$
$= enterCS_2.S_{025}$

$S_{510} = \partial_H(A_5 \parallel X_1 \parallel B_0)$
$= leaveCS_1.\partial_H(A_6 \parallel X_1 \parallel B_0) + \sigma.\partial_H(A_5 \parallel X_1 \parallel B_0)$
$= leaveCS_1.S_{610} + \sigma.S_{510}$

$S_{323} = \partial_H(A_3 \parallel X_2 \parallel B_3)$
$= ?(x = 2).S_{023} + ?(x = 2).S_{524}$

$S_{313} = \partial_H(A_3 \parallel X_1 \parallel B_3)$
$= ?(x = 1).S_{313} + ?(x = 1).S_{510}$

$S_{025} = \partial_H(A_0 \parallel X_2 \parallel B_5) = leaveCS_2.S_{026} + \sigma.S_{025}$
$S_{610} = \partial_H(A_6 \parallel X_1 \parallel B_0) = ?(x:=0).S_{000}$
$S_{324} = \partial_H(A_3 \parallel X_2 \parallel B_4) = ?(x=2).S_{024} + enterCS_2.S_{325}$
$S_{413} = \partial_H(A_4 \parallel X_1 \parallel B_3) = enterCS_1.S_{513} + ?(x=1).S_{410}$
$S_{026} = \partial_H(A_0 \parallel X_2 \parallel B_0) = ?(x:=0).S_{000}$
$S_{325} = \partial_H(A_3 \parallel X_2 \parallel B_5) = ?(x=2).S_{025} + leaveCS_2.S_{326}$
$S_{513} = \partial_H(A_5 \parallel X_1 \parallel B_3) = leaveCS_1.S_{613} + ?(x=1).S_{510}$
$S_{326} = \partial_H(A_3 \parallel X_2 \parallel B_6) = ?(x=2).S_{026} + ?(x:=0).S_{500}$
$S_{613} = \partial_H(A_6 \parallel X_1 \parallel B_3) = ?(x:=0).S_{003} + ?(x=1).S_{610}$
$S_{300} = \partial_H(A_3 \parallel X_0 \parallel B_0) = ?(x=0).S_{000} + ?(x:=0).S_{501}$
$S_{003} = \partial_H(A_0 \parallel X_0 \parallel B_3) = ?(x=0).S_{000} + ?(x:=0).S_{500}$
$S_{301} = \partial_H(A_3 \parallel X_0 \parallel B_1) = ?(x=0).S_{000} + ?(x:=2).S_{322}$
$S_{103} = \partial_H(A_1 \parallel X_0 \parallel B_3) = ?(x:=1).S_{513} + ?(x:=0).S_{100}$
$S_{322} = \partial_H(A_3 \parallel X_2 \parallel B_2) = ?(x=0).S_{022}$
$S_{213} = \partial_H(A_2 \parallel X_1 \parallel B_3) = ?(x=1).S_{210}$

图 9.3 给出了与进程项 FP 对应的定时转换系统。标签中的 ? 符号被省略。此外，enter 和 leave 标签被简化。每当一个转换以自然数 n 作为标签时，这意味着对于每个自然数都存在一个转换。通过仔细检查定时转换系统，可以轻易确定，确实不存在在另一个临界区已进入但尚未离开的情况下进入临界区的可能性。

![](img/619ff34883e27f18a1edbc94b2635249_350_0.png)

图 9.3. Fischer 协议的定时转换系统。

## 9.9 参考文献说明

本章起源于 (Baeten & Bergstra, 1996)。后续发展见 (Baeten, 2003; Baeten & Middelburg, 2002; Baeten & Reniers, 2004; Baeten et al., 2005)。符号遵循这些参考文献，但本书对相对时间理论使用单下划线而非双下划线。

本章所给出的操作语义基于 (Baeten



& Reniers, 2004). 并行组成的处理来自 (Baeten & Reniers, 2007).

第 9.3 节中提到的关于非时序进程理论 BSP(A) 与时序进程理论 BSP^{dt}(A) 之间关系的嵌入概念，在 (Baeten & Middelburg, 2001) 中得到正式定义。

基本上，第 9.8 节中 Fischer 协议的介绍取自 (Verseijken, 1997)。唯一的区别是，在这里协议实体可以在其临界区停留任意长的时间，而在 (Verseijken, 1997) 中，临界区是在进入它的同一时间片中离开的。

与当前时序进程理论在语法元素上最接近的是关于时序 CSP 扩展的工作，参见 (Reed & Roscoe, 1988; Schneider, 2000)。关于时序 CCS 扩展，参见例如 (Moller & Tofts, 1990; Yi, 1991; Hennessy & Regan, 1995)。比较见 (Corradini et al., 1999)。其他相关的时序进程理论包括 ATP，参见 (Nicolin & Sifakis, 1994)，以及时序 LOTOS，参见例如 (Quemada et al., 1993).

# 10 数据与状态

## 10.1 引言

在前几章中，数据类型以非正式的方式处理。由有限数据类型 \( D \) 参数化的选择性组成，写作 \( \sum_{d \in D} t \)（其中 \( t \) 是可能包含 \( d \) 的某个进程项），被引入作为有限表达式的缩写，且项 \( t \) 中出现的 \( d \) 未被视为（绑定）变量。本章将更仔细地审视数据表达式。此类表达式以更正式的方式考虑，并研究了数据与进程之间的相互作用。所有涉及的问题都可以通过仅考虑两个具体数据类型来说明，即（有限）布尔数据类型和（无限）自然数数据类型。自然数数据类型在前一章中也用于表示时间行为。考虑实数作为不可数数据类型会引起本文中避免的额外问题。在参数化选择性组成中使用不可数数据类型，就像使用不可数时间域一样，将提供一种指定不可数进程的手段，而这在本书中发展的任何理论中都是不可能的。

### 记号 10.1.1（布尔值，命题逻辑）

回顾示例 2.3.2 中的布尔代数 \( \mathbb{B} = (\mathbb{B}, \wedge, \neg, true) \)。除了常量 \( true \) 和算子 \( \wedge \) 与 \( \neg \) 之外，布尔算子 \( \lor \)（或）和 \( \supset \)（蕴含），以及常量 \( false \) 在其余部分中也被使用。不太常见的符号 \( \supset \) 用于蕴含，以避免在记法中使用过多箭头。

令 \( \mathbf{P} = \{P_1, \dots, P_n\} \)（对于某个自然数 \( n \））成为所谓命题变量的集合。稍后将给出这些变量的具体实例。从命题变量、布尔常量及上述布尔算子出发，可以沿着定义 2.2.3（项）的思路构建项。这些项被称为命题项或命题逻辑公式，该公式集记为 FB。命题公式的示例为 \( P_1 \wedge true \) 和 \( \neg(P_1 \vee P_2) \)。给定 \( P_1 \) 和 \( P_2 \) 的特定（布尔）值后，这些公式的求值结果为 true 或 false。

除了对数据类型进行更详细的考察之外，本章还更仔细地审视了状态的概念。在过程代数中，一个常见的假设是状态不可观察，且双相似性概念考虑的是未命名状态。尽管如此，在某些情况下，希望状态的某些方面是可观察的。本章描述了实现此目的的机制。状态的可观察方面通常可以通过命题逻辑公式来表达，这连接了本章研究的两个主要概念：数据类型和状态。

### 10.2 保护命令

数据与进程之间最直接的联系是使用条件语句。条件语句可以作为常量，或作为进程项上的一元或二元算子引入。在每种情况下，该算子均由命题项参数化。本节将条件语句视为一元算子，称为保护命令算子。给定命题公式 \( \phi \)，将 \( \phi \) 对应的保护命令应用于项 \( x \) 写作 \( \phi :-> x \)，其直观含义为“如果 \( \phi \) 则 \( x \)”。基本进程理论 BSP(A) 与保护命令的扩展，称为 (BSP + GC)(A)，如表 10.1 所示。公理 GC1–6 大多不言自明。

BSP(A):
一元: \( (\phi :-> \cdot) \in FB \):
x, y:

| 公理 | 方程 |
|------|------|
| GC1 | true :-> x = x |
| GC2 | false :-> x = 0 |
| GC3 | \( \phi :-> 0 = 0 \) |
| GC4 | \( \phi :-> (x + y) = (\phi :-> x) + (\phi :-> y) \) |
| GC5 | \( (\phi \vee \psi) :-> x = (\phi :-> x) + (\psi :-> x) \) |
| GC6 | \( \phi :-> (\psi :-> x) = (\phi \wedge \psi) :-> x \) |

表 10.1. 进程理论 (BSP + GC)(A)（其中 \( \phi, \psi \in FB \)）。

在其余部分中，如同之前一样，假设一元保护命令算子的结合力强于二元算子；假设它们的结合力弱于其他一元算子。

如果保护求值为 false，保护命令算子将阻止进一步的进展；如果保护求值为 true，则不执行任何操作（跳过）。形式为 if \( \phi \) then \( x \) else \( y \) 的表达式（其中 \( \phi \) 为命题公式，\( x \) 和 \( y \) 为进程项）可以用项 \( \phi :-> x + \neg \phi :-> y \）表示。保护命令与封装算子（基于动作标识阻止进展）和投影算子（基于已执行动作数量阻止进展）类似。然而，与这些类型的算子存在两个重要区别。首先，保护命令仅适用于第一个动作；一旦执行一个动作，它就会消失。实际上，表 10.1 中缺少动作前缀算子的公理意味着，在保护命令的上下文中，无法在不解析保护的情况下执行动作。其次，保护命令还可以阻止终止（\( \text{false} :-> 1 = 0 \)），而封装或投影无法阻止终止。

一个有趣的观察是，公理 GC5 与公理 GC1 和 GC2 结合，导致基本理论 BSP(A) 的公理 A3 和 A6 可推导（参见练习 10.2.1）。

与上述讨论一致，形式为 \( P :-> a.0 \) 的表达式（其中 \( P \) 为命题变量，\( a \) 为动作）在不知道 \( P \) 的真值之前无法简化。因此，只要存在（未知的）命题变量，就没有消除定理。

与此最后观察相关的是，关于保护命令的公理（如公理 GC4 和 GC5）在推导中通常从右向左使用。这样一来，条件语句的作用域会尽可能扩大，以便作用域内的项和/或信号可以进行简化。作为一个非常简单的示例，请考虑以下推导，其中涉及一个进程项、\( a \in A \) 和 \( \phi \in \mathbf{FB} \)：

```
(BSP + GC)(A) \(\vdash\)
\(a.(\phi :-> x + \neg \phi :-> x) = a.((\phi \lor \neg \phi) :-> x) =\)
\(a.(\text{true} :-> x) = a.x.\)
```

为了给出操作语义，重要的是要注意，需要了解命题变量的值才能决定可能的转换。此外，在现实进程中，命题变量的值可以在进程执行期间发生变化。例如，命题变量 \( P \) 的值为 true 当且仅当恰好执行了两个动作。为了在转换系统空间的操作框架中捕获命题变量的值，有必要将命题变量的赋值（即从 \( \mathbf{P} \) 到 \( \mathbf{B} = \{\text{true}, \text{false}\} \) 的函数 \( v \）与该空间的状态相关联。这些赋值的集合



被表示为 BV。注意，每个估值都可以轻易扩展为从 FB 中的命题公式到 B 的函数。在带有估值 v 的状态下执行动作 a 后，会得到一个带有可能不同估值 v' 的状态。所得估值 v' 被称为在带有估值 v 的状态下执行动作 a 的效果。动作执行的效果可以由以下函数捕获：

```
effect : A x BV -> BV.
```

效果函数是带有守护命令的进程理论的操作语义的一个参数。与前一章一样，需要重新定义过渡系统空间的概念。在当前上下文中，需要集成如上所述的命题变量估值。在一组状态上的过渡系统空间配备了以下谓词和关系：

- 谓词 $\langle -, v \rangle \downarrow$，对每个 $v \in BV$;
- 关系 $\langle -, v \rangle \xrightarrow{a} \langle effect(a, v) \rangle$，对每个 $v \in BV, a \in A$。

上述记法强调，终止谓词和动作关系是为状态和估值的组合定义的。另一种使用中的记法将估值附加到谓词和过渡箭头上，例如导致 $s \xrightarrow{a,v,v'} s'$ 而不是 $\langle s, v \rangle \xrightarrow{a} \langle s', v' \rangle$（其中 s 和 s' 为状态，v' = effect(a, v)）。最后这种记法表明，任何估值-动作-效果三元组都可以被视为（结构化）动作本身。

表 10.2 给出了理论 (BSP + GC)(A) 标准项模型所基于的项推演系统。关于这个项推演系统，可以做出几个有趣的观察。首先，如前所述，效果函数 effect 是项推演系统的一个参数，这意味着与项关联的过渡系统依赖于该函数。其次，像往常一样，只考虑不包含进程变量的 (BSP + GC)(A)-项。然而，进程项的守护中可能包含命题变量，因为守护命令算子的推演规则会对守护进行求值。因此，(BSP + GC)(A)-项不需要对命题变量封闭，只需要对进程变量封闭。这意味着，对于给定的效果函数，与对进程变量封闭的 (BSP + GC)(A)-项关联的过渡系统捕获了进程执行过程中任何时点命题变量所有可能估值的行为。

**示例 10.2.1** ((BSP + GC)(A)-项的过渡系统) 设 P 为一个命题变量，为简化起见，假设它是唯一的命题变量。这意味着有两个估值，$v_t$ 满足 $v_t(P) = true$

## 10.2. 守护命令

**TDS(BSP + GC(A), effect)**

签名：常量 0, 1；一元：$(a.\_) a \in A$。$(\phi : - \rightarrow) \phi \in \text{FB}$；二元：$- + -$。

变量：$x, x', y, y'$。

| 规则 | 规则 |
|------|------|
| $(x, v) \xrightarrow{a}_v (x, \text{effect}(a, v))$ | $(1, v) \downarrow$ |
| $(x, v) \xrightarrow{a}_v (x', v')$ | $(y, v) \xrightarrow{a}_v (y', v')$ |
| $(x + y, v) \xrightarrow{a}_v (x', v')$ | $(x + y, v) \xrightarrow{a}_v (y', v')$ |
| $(x, v) \downarrow$ | $(y, v) \downarrow$ |
| $(x + y, v) \downarrow$ | $(x + y, v) \downarrow$ |
| $(x, v) \xrightarrow{a}_v (x', v')$, $v(\phi) = \text{true}$ | |
| $(x, v) \downarrow$, $v(\phi) = \text{true}$ | |
| $(\phi : - \rightarrow x, v) \xrightarrow{a}_v (x', v')$ | $(\phi : - \rightarrow x, v) \downarrow$ |

表 10.2. (BSP + GC)(A) 的项推演系统（其中 \(\phi \in \mathbf{FB}, a \in A, v, v' \in BV\)）。

![](img/619ff34883e27f18a1edbc94b2635249_356_0.png)

图 10.1. 与 \(t.a.1\) 对应的过渡系统。

和 $v_f$ 满足 $v_f(P) = false$。因此，$BV = \{v_t, v_f\}$。设 $t$ 为 $A$ 中的一个动作，使得对于两个估值 $v \in BV$，$effect(t, v) = v_t$。假设动作 $a$ 不改变估值，即，对于两个 $v \in BV$，$effect(a, v) = v$。

考虑项 $t.a.1$。图 10.1 显示了与此项对应的过渡系统。该图可视化了过渡和终止依赖于命题变量的估值。

图 10.1 表明，项的过渡系统捕获了命题变量所有可能估值的行为。通过假设一个初始估值，可以为该情况获得一个具体的过渡系统。例如，当假设 $v_t$ 作为初始估值时，项 $t.a.1$ 产生一个具有三个状态且只有两个过渡的过渡系统。当 $v_f$ 是初始估值时，过渡系统也有三个状态和两个过渡。该过渡系统的第一个过渡将估值从 $v_f$ 更改为 $v_t$。

人可能会想知道在过渡系统中捕获过渡 $(a.1, v_f) \xrightarrow{a} (1, v_f)$ 是否相关。很明显，无论初始状态中命题变量 $P$ 的估值如何，此过渡都永远不会发生。尽管如此，捕获此行为也很重要，这一点在后面考虑进程等价时会变得清楚。如前所述，当前框架中的过渡系统捕获了进程执行过程中可能出现的所有状态中命题变量 *所有可能* 估值的行为。

值得说明的另一个方面是 *效果函数* 对状态过渡的影响。例如，假设动作 $t$ 也不对命题变量 $P$ 的估值产生影响。这将导致过渡 $(t.a.1, v_f) \xrightarrow{a} (a.1, v_t)$ 变为 $(t.a.1, v_f) \xrightarrow{a} (a.1, v_f)$。

最后，考虑项 $t.(P \rightarrow a.1)$，假设效果函数的原始定义。尽管该项包含一个命题变量，但表 10.2 的项推演系统为其关联了一个过渡系统。如图 10.2 所示的过渡系统，与图 10.1 的过渡系统非常相似。它为顶部两个状态关联了不同的项，并且底部两个状态之间最右侧的过渡不存在，即，$(P \rightarrow a.1, v_f) \xrightarrow{a}$。有趣的是观察到，无论命题变量的初始估值如何，图 10.1 和 10.2 中两个过渡系统的可观察过渡都是相同的。

命题变量及其估值的引入导致了过渡系统空间概念的调整。同样有必要重新考虑双模相似的概念。以下示例说明，重要的是要求只有当两个进程在所有状态中对这些状态中命题变量的所有可能估值表现相同时，它们才能是双模相似的。

### 示例 10.2.2. (守护命令和进程等价)

再次考虑示例 10.2.1 中的项 $t.a.1$ 和 $t.(P \rightarrow a.1)$，以及图 10.1 和 10.2 中给出的它们的过渡系统。如前所述，在考虑命题变量 $P$ 的任何给定特定初始估值时，这些过渡系统表现相同。尽管如此，$t.a.1 = t.(P \rightarrow a.1)$

![](img/619ff34883e27f18a1edbc94b2635249_358_0.png)

图 10.2. 与 $t.(P \rightarrow a.1)$ 对应的过渡系统。

无法从理论 (BSP + GC)(A) 推导，其简单原因是该理论没有任何公理来一般性地推理带有命题变量的进程。因此，右侧项中的守护命令无法被求解，也无法被消除。

这种表面上的不匹配是故意的。提到的项对及其定义的进程不应被识别。其原因在考虑并行组合的扩展时变得清楚。再次考虑项 $t.(P \rightarrow a.1)$。执行 t 后，命题变量 P 为假，但通过并行组件的活动，在尝试动作 a 时 P 可能又变回了假，从而有效地阻止了 a 的执行。在项 $t.a.1$ 指定的进程中，a 动作不能被阻止。例如，假设提到的进程与进程 f.1 并行运行，其中 f 是 A 中的一个动作，使得对于所有估值 $v \in BV$，$effect(f, v) = v_f$（其中 $v_f$ 是示例 10.2.1 中定义的将 P 设置为假的估值）。所得进程 $t.a.1 \parallel f.1$ 和 $t.(P \rightarrow a.1) \parallel f.1$ 不等价（参见练习 10.2.3）。

通过在操作语义生成的过渡系统上定义适当的双模相似概念，可以确保像本示例中讨论的那样的项对不是双模相似的。要点是，应在进程的所有状态中考虑命题变量的所有可能估值。

### 定义 10.2.3 (双模相似)

假设在标签集 A 上有一个具有状态集 S 的过渡系统空间。状态集 S 上的二元关系 R 是双模关系，当且仅当以下转移条件成立：


- (i) 对于所有状态 \(s, t, s' \in S\)，每当 \((s, t) \in R\) 且存在某些 \(a \in A\) 和 \(v \in BV\) 使得 \((s, v) \xrightarrow{a} (s', v')\)（这意味着 \(v' = effect(a, v)\)），则存在一个状态 \(t'\) 使得 \((t, v) \xrightarrow{a} (t', v')\) 且 \((s', t') \in R\)；
- (ii) 反之，对于所有状态 \(s, t, t' \in S\)，每当 \((s, t) \in R\) 且存在某些 \(a \in A\) 和 \(v \in BV\) 使得 \((t, v) \xrightarrow{a} (t', v')\)，则存在一个状态 \(s'\) 使得 \((s, v) \xrightarrow{a} (s', v')\) 且 \((s', t') \in R\)；
- (iii) 每当 \((s, t) \in R\) 且存在某些 \(v \in BV\) 使得 \((s, v) \downarrow\)，则 \((t, v) \downarrow\)；
- (iv) 每当 \((s, t) \in R\) 且存在某些 \(v \in BV\) 使得 \((t, v) \downarrow\)，则 \((s, v) \downarrow\)。

两个过渡系统 \(s, t \in S\) 是双模等价的，记作 \(s \rightleftharpoons t\)，当且仅当存在 \(S\) 上的双模关系 \(R\) 使得 \((s, t) \in R\)。

此时，可以沿常规思路为理论 (BSP + GC)(A) 定义一个项模型。项代数由相对于过程变量封闭但不一定相对于命题变量封闭的 (BSP + GC)(A)-项集合组成。后者与以下事实一致：项定义的进程行为可能取决于命题变量的值，而命题变量的值由初始赋值和动作执行对该赋值的影响决定。如上定义的双模等价性是由表 10.2 中的项演绎系统诱导的过渡系统代数上的同余关系。理论 (BSP + GC)(A) 是该过渡系统代数商代数所得项模型的健全且基完全公理化。注意，该模型以效应函数为参数。健全性和基完全性结果对任何效应函数以及所有相对于过程变量封闭的项都成立。因此，该理论允许证明进程的等价性，当它们对所有可能的效应函数、命题变量的所有可能初始赋值以及任何中间状态中这些变量的所有可能值表现相同时。不可能针对特定的效应函数和初始赋值来推理进程的等价性。第 10.5 节引入了一组算子，使得可以针对特定的效应函数和初始赋值推理进程。

理论 (BSP + GC)(A) 是基本理论 BSP(A) 的保守基扩展。证明这一点的一种方法是沿第 9.6 节、定理 9.6.2 中给出的保守性证明思路进行。该证明利用以下事实：在当前设置中，两个封闭的 BSP(A)-项是双模等价的，当且仅当它们如第 3 章标准框架中所定义的那样是强双模等价的。这一最后结果源于以下观察：在本节引入的底层过渡系统空间中，封闭 BSP(A)-项的成功终止与命题变量的特定赋值无关，并且过渡系统空间中给定状态出发的所有具有相同动作标签的过渡都会到达同一状态。

## 10.2. 受保护命令

理论 (BSP + GC)(A) 扩展到更大的理论（包括递归扩展）并不存在问题。表 10.3 给出了理论 (TCP + GC)(A, γ)，它在早期理论的基础上（相对于封闭项保守地）添加了关于受保护命令与顺序组合、封装或并行组合算子之间相互作用的公理。结合公理 SC1，公理 GC9 从右向左读取，指出只有当任何通信进程的守护条件满足时，通信才能发生。

应考虑通信的描述。如果 γ(a, b) = c，则 effect(c, v) 应以某种方式表示给定赋值 v 下执行 a 和 b 的联合效应。如果 a 和 b 的效应相互矛盾，则它们不应能够通信，因此 c 无法执行。与早先的观察一致，即理论 (BSP + GC)(A) 只能用于推理在进程所有状态下命题变量所有赋值方面等价的进程的等价性，因此有必要要求：只有当动作 a 和 b 的效应对所有赋值都一致时，它们之间的通信才能发生。正式地，对于任何一对动作 a 和 b，γ(a, b) 仅在 effect(b, effect(a, v)) = effect(a, effect(b, v)) = effect(γ(a, b), v) 对 BV 中所有赋值 v 成立时才定义。表 10.4 显示了与通信相关的 (TCP + GC)(A, γ) 的操作语义演绎规则。有关更多详细信息，请参见练习 10.2.5。

| | |
|---|---|
| (TCP + GC)(A, γ) | |
| (BSP + GC)(A), TCP(A, γ): | |
| x, y: | |
| φ :- (x . y) = (φ :- x) . y | GC7 |
| φ :- (x || y) = (φ :- x) || y | GC8 |
| φ :- (x | y) = (φ :- x) \| y | GC9 |
| φ :- δ_H(x) = δ_H(φ :- x) | GC10 |

表 10.3. 进程理论 (TCP + GC)(A, γ)（其中 φ ∈ FB，H ⊆ A）。

### 示例 10.2.4（受保护命令）

考虑弹簧行为的描述。有动作 pull、release 和 break，以及命题变量 extended 和 malfunction。动作 pull 将变量 extended 从 false 变为 true，动作 release 将该值从 true 变回 false。

| | |
|---|---|
| TDS(TCP + GC)(A, γ), effect) | |
| TDS(BSP + GC)(A), effect): | |
| unary: (B^H ⊆ A: binary: ... \| ... \| ... \| ... \| ... : | |
| x, x', y, y': | |
| (x, v) →^a (x', v')   (y, v) →^b (y', v'')   γ(a, b) = c | (x || y, v) →^c (x' || y'', effect(c, v)) |
| (x, v) →^a (x', v')   (y, v) →^b (y', v'')   γ(a, b) = c | (x | y, v) →^c (x' || y'', effect(c, v)) |
| ... | |

表 10.4. (TCP + GC)(A, γ) 项演绎系统中的一些操作规则（其中 a, b, c ∈ A，v, v', v'' ∈ BV）。

动作 break 仅在弹簧处于 extended 状态时才能发生，并会导致故障，将 malfunction 的值从 false 改为 true。只有当弹簧尚未发生故障时，才能再次拉动它。如果弹簧未处于 extended 状态或未损坏，弹簧进程可以成功终止。以下递归规范使用递归变量 X 定义了进程 Spring。本示例中没有通信。

X = 1 + pull.release.(¬malfunction → X)
Spring = X || (1 + extended → break.1).

假设初始赋值将命题变量 extended 和 malfunction 设置为 false，进程 Spring 具有预期的操作行为（参见练习 10.2.4）。

## 练习

- 10.2.1 从 (BSP + GC)(A) 的其他公理推导公理 A3 和 A6。
- 10.2.2 为项 t : (P → a → 1 + P → b → 0) 绘制过渡系统。假设 P、t 和 a 如示例 10.2.1（(BSP + GC)(A)-项的过渡系统）中定义，并且假设 b 对命题变量 P 的值没有影响。使用定义 10.2.3（双模等价性）建立，该过渡系统与项 t.a.1 的过渡系统不双模等价，如图 10.1 所示。
- 10.2.3 考虑示例 10.2.2（受保护命令和进程等价性）中讨论的项 t.a.1 || f.1 和 t.(P → a.1) || f.1，并假设没有通信。为这两个项绘制过渡系统，并建立它们不双模等价。
- 10.2.4 为示例 10.2.4（受保护命令）中的弹簧绘制过渡系统，针对将变量 extended 和 malfunction 均设置为 false 的具体初始赋值。给出每个状态中为 true 的变量。
- 10.2.5 完成表 10.4 中为理论 (TCP + GC)(A, γ) 给出的项演绎系统。证明健全性和基完全性结果。证明与 (BSP + GC)(A) 相比，(TCP + GC)(A, γ) 中所有新算子都可以消除，并表明 (TCP + GC)(A, γ) 是 (BSP + GC)(A) 的保守基扩展。

## 10.3 不可进入的进程

在本章余下部分进行的探索过程中，可能会遇到状态的不一致性。因此，本节引入了一个新常量 ⊥，表示不可进入的状态，即无法通过执行动作进入的状态。直观地，这个进程表示 false 成立的状态。由于 false 永远不会成立，这是进程永远无法进入的状态。有时，这个进程被（相当矛盾地）称为不存在的进程。这里使用不可进入的进程这一名称。理论 BSP⊥(A) 通过添加额外常量 ⊥ 扩展理论 BSP(A)，并添加两个公理。表 10.5 给出了理论 BSP⊥(A)，即带有不可进入进程的 BSP(A)。公理 IP1 说明，在不可进入状态中，额外可用选项无关紧要，因为状态将保持不可进入；公理 IP2 表示，不可进入状态无法通过执行动作进入，因为在这种情况下动作会被阻塞。BSP⊥(A) 是 BSP(A) 的保守基扩展；不可进入的进程无法消除。

| | |
|---|---|
| BSP⊥(A) | |
| BSP(A); | |
| constant: ⊥; | |
| x; | |
| x + ⊥ = ⊥ | IP1 |
| a.⊥ = 0 | IP2 |

表 10.5. 进程理论 BSP⊥(A)（其中 a ∈ A）。

基本进程理论 BSP⊥(A) 的项模型省略。相反，



为结合不可达进程和受命令的等式理论给出了操作语义。

理论 (BSP_\perp + GC)(A)，即带有不可达进程和受命令的基本顺序进程理论，简单地结合了表 10.1 中理论 (BSP + GC)(A) 和上文给出的 BSP_\perp(A) 的签名和公理。为给 (BSP_\perp + GC)(A) 提供操作语义，不仅需要像前一节那样考虑命题变量的赋值，还需要考虑状态的一致性。为此，前一节中引入的过渡系统空间配备了以下附加谓词集：

- 对于每个 v \in BV，一个谓词 (., v) \searrow，表示给定赋值下操作数状态的一致性。

在支撑带有不可达进程 \perp 的进程理论操作语义的过渡系统空间中，需要谓词 (., v) \searrow 来将 \perp 与其他进程区分开来。在当前上下文中，状态的一致性不依赖于命题变量的赋值。所有这些谓词对所有不归约为 \perp 的进程都成立。本章后面部分，一致性确实依赖于赋值。

表 10.6 给出了理论 (BSP_\perp + GC)(A) 标准项模型所依据的项演绎系统。与表 10.2 中为 (BSP+GC)(A) 给出的项演绎系统相比，表 10.6 包含定义一致性谓词的额外规则；此外，终止谓词和过渡关系的演绎规则在前提中包含额外的一致性要求，符合不可达进程背后的直觉。例如，定义动作前缀算子过渡关系的规则要求执行动作后得到的进程应当是一致的，这与公理 IP2 一致。

由于引入了一致性谓词，有必要重新考虑双模相似性的概念。

### 定义 10.3.1（双模相似性）
假设在标签集 A 上有一个状态集为 S 的过渡系统空间。状态集 S 上的二元关系 R 是双模拟关系，当且仅当它满足定义 10.2.3 的转移条件以及以下附加条件：

- (v) 当 (s, t) \in R 且对于某个 v \in BV 有 (s, v) \searrow 时，则 (t, v) \searrow；
- (vi) 当 (s, t) \in R 且对于某个 v \in BV 有 (t, v) \searrow 时，则 (s, v) \searrow。

与之前一样，两个过渡系统 s, t \in S 是双模相似的，再次表示为 s \leftrightarrows t，当且仅当存在 S 上的双模拟关系 R 使得 (s, t) \in R。

| 规则 |
|------|
| 常量(0, 1, \perp); 一元: (a:)_{a \in A}; (\Phi : \rightarrow)_{\Phi \in FB}; 二元: -+-; |
| x, x', y, y': |
| (0, v) \downarrow |
| (1, v) \downarrow |
| (1, v) \downarrow |
| (x, v') \searrow, v' = effect(a, v) |
| (a.x, v) \xrightarrow{a} (x, v') |
| (x, v) \xrightarrow{a} (x', v'), (y, v) \searrow, (y, v) \xrightarrow{a} (y', v'), (x, v) \searrow |
| (x + y, v) \xrightarrow{a} (x', v') |
| (x + y, v) \xrightarrow{a} (y', v') |
| (x, v) \downarrow, (y, v) \downarrow, (x', v') \downarrow, (x, v) \downarrow, (x, v) \xrightarrow{a} (y', v'), (y, v) \searrow |
| (x + y, v) \downarrow |
| (x + y, v) \downarrow |
| (x + y, v) \downarrow |
| (x, v) \searrow, v(\Phi) = true |
| (x, v) \downarrow, v(\Phi) = true |
| (\Phi \rightarrow x, v) \downarrow |
| (\Phi \rightarrow x, v) \downarrow |
| (x, v) \xrightarrow{a} (x', v'), v(\Phi) = true, v(\Phi) = false |
| (\Phi \rightarrow x, v) \xrightarrow{a} (x', v') |
| (\Phi \rightarrow x, v) \searrow |

表 10.6. (BSP_\perp + GC(A)) 的项演绎系统（其中 \Phi \in FB, a \in A, v, v' \in BV）。

此时，可以沿常规思路构建 (BSP_\perp + GC)(A) 的项模型，(BSP_\perp + GC)(A) 是其地面完备公理化。与前一节一样，effect 函数是该模型的一个参数。理论 (BSP_\perp + GC)(A) 不允许任何消去结果，但它是理论 BSP_\perp(A) 和 (BSP + GC)(A) 的保守地面扩展。理论 (BSP_\perp + GC)(A) 可以像往常一样扩展到更大的理论。表 10.7 给出了理论 (TCP_\perp + GC)(A, \gamma)。与前一节一样，通信函数和 effect 函数应以一致的方式定义。更多细节留给读者。

## 练习

- 10.3.1 为理论 BSP_\perp(A) 给出一个操作语义，基于不带赋值谓词但带有（单一）一致性谓词的过渡系统空间。

- 10.3.2 回顾命题 5.514（受命令性）。考虑带有递归的理论 BSP_\perp(A)。证明无受命令的递归规范 {X = \perp + X} 对于任何动作集 A 只有一个解。

| 公理 | 名称 |
|------|------|
| \(\perp . x = \perp\) | IP3 |
| \(\| . x = \perp\) | IP4 |
| \(x \| \perp = \perp\) | IP5 |
| \(\perp | x = \perp\) | IP6 |
| \(\partial_H(\perp) = \perp\) | IP7 |

表 10.7. 理论 (TCP_\perp + GC)(A, \gamma)（其中 \(H \subseteq A\)）。

- 10.3.3 不可达进程 \perp 在一定程度上类似于第 8.7 节中讨论的混沌进程 \tau 0，该进程导致了表 8.11 中的理论 (BSP_\tau + CH)(A)，并在练习 8.7.6 中发展了一个非标准模型。通过研究这两个进程满足的典型定律，比较不可达进程和混沌进程。

## 10.4 命题信号

在前几节条件式和不可达进程概念的基础上，本节描述了一种机制，允许在等式理论中观察进程当前状态的某些方面。核心假设是，进程状态的可见部分是一个命题，即符号说明 10.1.1 所定义的命题逻辑表达式。表示进程状态可见方面的这种命题称为信号。条件式用于观察信号。

根信号发射算子 * 的引入在表 10.8 中完成。形式为 \(\phi * x\) 的项表示进程 x，该进程在其初始状态显示信号 \(\phi\)。

公理 RSE1 表明任何进程都发射一个真信号。发射信号的进程表示该信号在进程的初始状态成立。假永不成立，因此发射假的状态不可能出现，是不可达的。这解释了 RSE2，并表明了不可达进程的有用性。（从技术上讲，将不可达进程纳入理论并非严格必要，因为其角色可以由 false\(^0\) 等项承担。）公理 RSE3 表明不可达进程不发射任何信号。注意，公理 RSE3 可从 (BSP_\perp + RSE)(A) 的其他公理推导（参见练习 10.4.1）。

表 10.8 中的公理 RSE4 表明，替代组成中一个加数的信号会传递到整个进程。它可以以更对称的形式给出如下：

(\phi^a(x) + (\psi^a y) = (\phi \land \psi)^a(x + y).

这个恒等式依赖于替代组成中两个进程的根被识别这一事实。因此，信号必须被组合。练习 10.4.2 表明，公理 RSE4 的这个推广版本可从理论中推导。可以直接证明，一般恒等式蕴含表 10.8 中给出的公理 RSE4。还要注意，表 10.5 中给出的公理 IP1 可从 RSE4 推导。

| 公理 | 名称 |
|------|------|
| true^a x = x | RSE1 |
| false^a x = \perp | RSE2 |
| \phi^a \perp = \perp | RSE3 |
| (\phi \land \psi)^a y = \phi^a(\psi^a(x + y)) | RSE4 |
| \phi^a(\psi^a x) = (\phi \land \psi)^a x | RSE5 |
| \phi^a(\neg \psi^a x) = (\phi \lor \neg \psi)^a x | RSE6 |
| \phi^a(:-> x) = \phi^a x | RSE7 |

表 10.8. 进程理论 (BSP_\perp + RSE)(A)（其中 \phi, \psi \in FB）。

公理 RSE5 表明，信号的呈现没有顺序之分。信号的组合是同时取两者。例如，考虑以下推导：

(BSP_\perp + RSE)(A) \vdash
a.((\phi^a x) + (\neg \phi^a x)) = a.((\phi \land \neg \phi)^a x) =
a.(false^a x) = a.\perp = 0.

公理 RSE6 表明如何将信号从条件式中取出：只有当条件 \phi 为真时，信号 \psi 才会被发射。最后一个公理 RSE7 是信号检查规则。它表示，如果状态发射一个验证条件式的信号，则可以移除条件式。换句话说，如果发射信号 \phi，则 \phi 在当前状态成立，并且带有守卫 \phi 的条件式可以移除。注意，RSE7 可以推广如下：

(BSP_\perp + RSE)(A) \vdash
\phi^a((\phi \land \psi) :-> x) = \phi^a(\phi :-> (\psi :-> x)) = \phi^a(\psi :-> x) .

从理论中得出的一个有趣的恒等式如下：



## 命题 10.4.1（信号）(BSP\(_\perp\) + RSE)(A) \(\vdash \phi \wedge x = (\phi \wedge \mathbf{0}) + x\).

证明 练习 10.4.2.

命题 10.4.1 中的方程对于编写进程规范非常有用，因为它在很大程度上允许使用不被信号发射弄乱的代数表达式。它为基本项的概念提供了基础，如前面在第 2 章和第 9 章中介绍的那样。在基本项中，只有不作用常量会发射信号。作为条件，只允许不同于假的命题公式。这保证了项中出现的所有动作和终止都可以在某个时刻实际执行。信号假允许作为 0 常量发射的信号。这样，就可以将 \(\perp\) 表示为 false \(\wedge \mathbf{0}\)。

## 定义 10.4.2 (基本 (BSP\(_\perp\) + RSE)(A)-项) 基本 (BSP\(_\perp\) + RSE)(A)-项的集合归纳定义如下：

- (i) 如果 \(\phi \in \mathbf{FB}\)，则 \(\phi \wedge \mathbf{0}\) 是一个基本项；
- (ii) 如果 \(\phi\) 不等价于假，则 \(\phi : \rightarrow 1\) 是一个基本项；
- (iii) 如果 \(\phi\) 不等价于假，且 \(a \in A\) 且 \(t\) 是一个基本 (BSP\(_\perp\) + RSE)(A)-项，则 \(\phi : \rightarrow a . t\) 是一个基本项；
- (iv) 如果 \(s, t\) 是基本项，则 \(s + t\) 是一个基本项。

每个基本项可以写成如下形式

\(\chi \wedge \mathbf{0} + \sum_{i=1}^n \phi_i \rightarrow a_i . t_i + (\psi : \rightarrow 1)\)。

其中 \(n \ge 0\)，\(\chi \in \mathbf{FB}\) 是任意命题公式，条件 \(\phi_i\) 和 \(\psi\) 都是不同于假的公式，所有 \(a_i \in A\) 且所有 \(t_i\) 都是基本项，终止项可以出现也可以不出现（如括号所示）。

如前所述，可以证明一个消元结果。证明使用了命题 10.4.1（信号）和下面给出的引理。请注意，不可能完全消除信号。理论 (BSP\(_\perp\) + RSE)(A) 通常没有任何手段来移除不解析为真或假的信号。

## 命题 10.4.3 (归约到基本项) 对于任何闭 (BSP\(_\perp\) + RSE)(A)-项 \(p\)，存在一个基本 (BSP\(_\perp\) + RSE)(A)-项 \(q\)，使得 (BSP\(_\perp\) + RSE)(A) \(\vdash p = q\)。

证明 练习 10.4.3.

## 引理 10.4.4 (BSP\(_\perp\) + RSE)(A) \(\vdash \phi : \rightarrow \downarrow = \neg \phi * \mathbf{0}\)。

### 证明

```
(BSP\(_\perp\) + RSE)(A) \(\vdash\)
\(\phi : \rightarrow \downarrow = \phi : \rightarrow (\text{false} * \mathbf{0}) = (\phi \downarrow \text{false}) * (\phi : \rightarrow 0) = \neg \phi * \mathbf{0}\)。
```

(BSP\(_\perp\) + RSE)(A) 是 (BSP\(_\perp\) + GC)(A) 的保守基扩展。下一步是研究操作语义。表 10.9 给出了 (BSP\(_\perp\) + RSE)(A) 的项推导系统，它建立在表 10.6 中给出的 (BSP\(_\perp\) + GC)(A) 的项推导系统之上。它以效果函数为参数，除了转换和终止谓词外，还包含一致性谓词，如前一节所述。规则很简单：为了在某个状态下执行动作、终止或保持一致，该状态下发射的信号必须求值为真。构建一个使 (BSP\(_\perp\) + RSE)(A) 成为基完全公理化的项模型，遵循通常的思路。

```
TDS(BSP\(_\perp\) + RSE)(A): effect
TDS(BSP\(_\perp\) + GC)(A): effect
unary: (\phi *\a)_d \in FB:
x, x':

(x, v) ->^a (x', v')   v(\phi) = true
------------------------------------
(\phi *\x, v) ->^a (x', v')

(x, v) \downarrow   v(\phi) = true
--------------------------------
(\phi *\x, v) \downarrow

(x, v) \downarrow
----------------
(\phi *\x, v) \downarrow
```

表 10.9. (BSP\(_\perp\) + RSE)(A) 的项推导系统（其中 \(\phi \in FB\)，\(a \in A\)，\(v, v' \in BV\)）。

扩展遵循通常的模式。下一个示例展示了一个堆栈规范，使用带有递归的 (BSP\(_\perp\) + RSE)(A) 扩展。

## 示例 10.4.5 (堆栈)

第 5.6 节中的堆栈规范可以用信号 empty 和 notop(d)（对所有 \(d \in D\)）进行修改，这些信号显示堆栈的栈顶。

```
Stack1 = Se,
Se = empty *\mathbf{1} + \sum_{d \in D} push(d).S_d, and, for all d \in D, \sigma \in D^*,
S_do = notop(d) *\pop(d).S_o + \sum_{e \in D} push(e).S_{edo}.
```

(BSP\(_\perp\) + RSE)(A) 与顺序组合的扩展也不存在困难。公理在表 10.10 中给出，操作规则在表 10.11 中给出。操作规则反映了，如果 x 可以立即终止，那么为了建立 x · y 的一致性，也必须考虑 y。本书到目前为止在项推导系统中使用的操作推导规则格式在 (TSP\(_\perp\) + RSE)(A) 的项推导系统中保留：最后一条规则显示所谓的负前提；使用了谓词的否定。尽管如此，通过第 3 章的理论扩展，可以建立这些规则为每个闭项确定一个唯一的转换系统。为使等式理论 (TSP\(_\perp\) + RSE)(A) 基完全而创建模型的细节在此不作处理。有兴趣的读者请参阅 (Baeten & Bergstra, 1997)，其中在略有不同的操作上下文中开发了这样的模型。对于允许建立标准项模型（使理论基完全）的第 3 章风格的元理论开发，请参见 (Verhoef, 1994)。

```
— (TSP\(_\perp\) + RSE)(A)
(BSP\(_\perp\) + RSE)(A), TSP(A):
-
x, y :
_. x ↓ IP3
φ ↝ (x · y) = (φ ↝ x) · y GC7
φ * (x · y) = (φ * x) · y RSE8
```

表 10.10. 进程理论 (TSP\(_\perp\) + RSE)(A)（其中 \(\phi \in FB\)）。

```
— TDS((TSP\(_\perp\) + RSE)(A), effect)
TDS((BSP\(_\perp\) + RSE)(A), effect):
binary: ·
x, x', y, y' :
(x, v) ↝^a (x', v') (x' · y, v') ↝ (x, v) ↝ (y, v) ↝^a (y', v')
(x, y, v) ↝ (x' · y, v') (x, y, v) ↝ (y', v')
(x, v) ↝ (x', v') (x · y, v) ↝ (y, v) ↝ (x, v) ↝ (x', v')
(x · y, v) ↝ (x, y, v) ↝ (x · y, v) ↝
```

表 10.11. (TSP\(_\perp\) + RSE)(A) 的项推导系统（其中 \(a \in A\)，\(v, v' \in BV\)）。

与之前一样，可以从闭 (TSP\(_\perp\) + RSE)(A)-项中消除顺序组合算子的出现，得到（基本）(BSP\(_\perp\) + RSE)(A)-项。基扩展是保守的。

随着并行组合的加入，可以讨论信号观察机制。一个进程可以通过使用测试另一进程发射信号的条件，与并行运行的进程同步。除了已知的通信机制外，这提供了一种新的同步机制。表 10.12 中给出了附加公理，并如下解释。与本章前面一样，通信函数 \(\gamma\) 需要以与操作语义中的参数 *效果* 函数一致的方式定义。

| | |
|---|---|
| __(BCP\(_\perp\) + RSE)(A, \(\gamma\))__ | |
| (BSP\(_\perp\) + RSE)(A), BCP(A, \(\gamma\)): | |
| unary: \(\tau_S\); | |
| \(x, y\): | |
| --- | --- |
| \((\phi : \rightarrow x) \parallel y = \phi : \rightarrow (x \parallel y)\) | GC8 |
| \((\phi : \rightarrow x) \mid y = rs(y) + \phi : \rightarrow (x \mid y)\) | GC9S |
| \(\partial_H(\phi : \rightarrow x) = \phi : \rightarrow \partial_H(x)\) | GC10 |
| \((\phi \wedge \bullet) \mid y = \phi \wedge \bullet(x \mid y)\) | RSE9 |
| \((\phi \wedge \bullet) x = y = \phi \wedge \bullet(x \mid y)\) | RSE10 |
| \(\partial_H(\phi \wedge \bullet x) = \phi \wedge \bullet \partial_H(x)\) | RSE11 |
| \(rs(\perp) = \perp\) | RS1 |
| \(rs(1) = 0\) | RS2 |
| \(rs(0) = 0\) | RS3 |
| \(rs(\tau_S) = 0\) | RS4 |
| \(rs(x + y) = rs(x) + rs(y)\) | RS5 |
| \(rs(\phi : \rightarrow x) = \phi : \rightarrow rs(x)\) | RS6 |
| \(rs(\phi \wedge \bullet x) = \phi \wedge \bullet rs(x)\) | RS7 |

表 10.12. 进程理论 (BCP\(_\perp\) + RSE)(A)（其中 \(a \in A\)，\(H \subseteq A\)，\(\phi \in \text{FB}\)）。

除了强制通信所需的三个常用并行组合算子和封装算子外，理论 (BCP\(_\perp\) + RSE)(A) 还有一个额外的辅助算子，即根信号算子 \(rs\)，它基本上将一个项归约为其发射的信号。它允许将任何闭项归约为形式 \(\phi \wedge \bullet\) 的项，其中 \(\phi\) 是某个命题公式。

(BCP\(_\perp\) + RSE)(A) 中的附加 RSE 公理不言自明。请注意，公理 RSE10 指出，一对通信进程中的一个进程发射的信号也由通信进程对作为整体发射。





三个守护命令公理中的两个也出现在无信号上下文中的表 10.3 中（尽管与表 10.3 相比，这里这些公理的左右两侧被交换了）。公理 GC9S 在带有信号的上下文中替换了表 10.3 中的公理 GC9。公理 GC9 表示，只有当任何通信进程的守护条件满足时，通信才能发生。公理 GC9S 还指出，任何通信进程发出的信号始终保持可见，即使其中一个通信进程的条件为假（这实际上阻止了通信）。

### 示例 10.4.6（信号观察）

信号观察的一个简单示例如下。执行动作 $a$ 的进程将命题变量 $P$ 的值从真改为假，并发出此事实，可以如下指定：

```
P *^a . (¬P *^a)
```

并行进程可以观察这些信号，并依赖它们来推进。考虑以下进程，与上述进程并行执行：

```
P :-> b . (¬P :-> 1).
```

如果在并行组合中先执行 $a$，则将发生死锁。如果先执行 $b$，则可以达到终止。假设 $a$ 和 $b$ 无法通信。

```
(BCP_L + RSE(A)|
P *^a . (¬P *^a) || P :-> b . (¬P :-> 1)
= P *^a . (¬P *^a) || P :-> b . (¬P :-> 1)
+ P :-> b . (¬P :-> 1) || P *^a . (¬P *^a)
+ P *^a . (¬P *^a) | P :-> b . (¬P :-> 1)
= P *^a . ((¬P *^a) || P :-> b . (¬P :-> 1))
+ P :-> (b . (¬P :-> 1) || P *^a . (¬P *^a))
+ P *^a
= P *^a . (¬P *^a || P :-> b . (¬P :-> 1))
+ P *^a . P :-> b . (¬P :-> 1) || P *^a . (¬P *^a))
= P *^a . (¬P *^a || P :-> b . (¬P :-> 1) || ¬P *^a) + P *^a
+ P *^a . b . (¬P :-> (1 || P *^a . (¬P *^a))
+ P *^a . (¬P *^a || P *^a :-> 1) + P *^a
= P *^a . (¬P *^a :-> b . (¬P :-> 1 || ¬P *^a || 1))
+ P *^a . b . (¬P :-> 0
+ P *^a . (¬P *^a || ¬P :-> 0 + ¬P :-> 0 + ¬P *^a . ¬P :-> 1))
= P *^a . (¬P *^a 0) + b . (P *^a . (¬P *^a)).
```

请注意，此示例说明信号观察提供了一种异步通信和同步机制，与通过通信合并和通信函数提供的同步机制不同。

理论 (BCP\(_\perp\) + RSE)(A, \(\gamma\)) 承认消去结果。封闭项可以重写为（基本的）(BSP\(_\perp\) + RSE)(A)-项。此外，基扩展是保守的。

使用消去结果，可以确定任意封闭 (BCP\(_\perp\) + RSE)(A, \(\gamma\))-项的根信号。如定义 10.4.2（基本 (BSP\(_\perp\) + RSE)(A)-项）中所定义，基本项的根信号是该定义中给出格式的信号 \(\chi\)。对这样的基本项应用根信号算子会得到项 \(\chi * \mathbf{0}\)。练习 10.4.8 说明了可为根信号算子推导出的几个恒等式。顺便提一下，有趣的是观察到，对于顺序组合（当该算子添加到理论中时）没有这样的简单恒等式，参见练习 10.4.10。顺序组合发出的根信号是组合第一个操作数发出的信号，除非该项可以终止，在这种情况下，组合的根信号是两个操作数发出的信号的合取。

进程理论 (BCP\(_\perp\) + RSE)(A, \(\gamma\)) 的项模型的一些额外操作规则在表 10.13 中给出，即合并和根信号算子的规则。请注意，根信号算子只需要一条规则，该规则定义了一致性谓词。没有任何其他规则说明“根信号进程”不能执行任何动作也不能成功终止。

### 示例 10.4.7（信号观察：交通信号灯）

比示例 10.4.6 中给出的示例更现实的信号观察示例是交通信号灯，或者更准确地说，是汽车驾驶员与交通信号灯之间的交互。假设一组命题变量（red、yellow、green）。以下规范定义了（荷兰）交通信号灯，如一名经过的汽车驾驶员所观察到的。后者解释了规范中的终止选项，表示停止观察交通信号灯的选项。

```
\(TL_r = (red \wedge yellow \wedge green) * (1 + change.TL_g),\)
\(TL_y = (\neg red \wedge yellow \wedge green) * (1 + change.TL_r),\)
\(TL_g = (\neg red \wedge \neg yellow \wedge green) * (1 + change.TL_y).\)
```

以下指定了一位小心的汽车驾驶员，（最初）不仅在红灯处停车，还在黄灯处停车。

```
TDS(BCP\(_\perp\) + RSE)(A, γ)
TDS(BSP\(_\perp\) + RSE)(A, effect)

unary. rs: (a ∈ A: binary.

x, x', y, y':
(x, v) -> (x', v')   (y, v) -> (y', v')
---------------------------------------
(x | y, v) -> (x' || y', v')

(x, v) -> (x', v')   (y, v) -> (y', v')   γ(a, b) = c
---------------------------------------------------
(x || y, v) -> (x' || y', effect(c, v))

(x, v) ->   (y, v) ->
---------------------------
(x | y, v) ->

(x, v) ->   (y, v) ->
---------------------------
(x || y, v) ->

...

(x, v) ->
----------------
(rs(x), v) ->
...

Table 10.13. Term deduction system for (BCP\(_\perp\) + RSE)(A, γ) (with a, b, c ∈ A, v, v' ∈ BV).
```

```
CD = approach(green :-> drive.1
   + ->green :-> stop.(green :-> start.(-red :-> drive.1))).
```

表达式 TL_r || CD 现在描述了最初红灯交通信号灯与接近的驾驶员之间预期的交互。没有通信。转换系统如图 10.3 所示。状态根据交通信号灯的颜色排列成行。颜色当然是红、黄、绿，从上到下读取。不显示信号。动作 change 按预期更改命题值的值。其他动作不影响这些值。

### 示例 10.4.8（通信和信号观察）

为了一个稍微更复杂的示例，该示例说明了（同步）通信与（异步）信号观察之间的权衡，请重新考虑第 7.6 节中的通信缓冲区，如图 7.3 所示。原始规范描述了两个单位缓冲区，分别通过端口 i 和 l 以及 l 和 o 进行通信。并行组合给出了一个双位缓冲区

![](img/619ff34883e27f18a1edbc94b2635249_374_0.png)

图 10.3. 交通信号灯与汽车驾驶员之间的交互。

具有端口 $i$ 和 $o$，当在内部端口 $l$ 上强制执行通信时。以下规范添加了信号，以显示两个单位缓冲区在各自输出端口的内容。

```
$BS_{il} = show? \theta \bowtie^1 (1 + \sum_{d \in D} ?!d.(show(d)!^1 l.d.BS_{il})).
BS_{lo} = show? \theta \bowtie^1 (1 + \sum_{d \in D} ?l.d.(show(d) \bowtie^1 o!d.BS_{lo})).$
```

现在可以重复第 7.6 节双位缓冲区的推导，唯一的区别是缓冲区的内容通过端口 $l$ 和 $o$ 可见。

如上述规范中使用的信号，允许将动作和通信中的参数 $d$ 移动到信号观察。将动作集定义为 $\{p?, p!, p* | p \in \{i, l, o\}\}$。假设只有一个通信，即 $\gamma(?!, l!) = f*$。考虑以下规范

```
$BS2_{il} = show? \theta \bowtie^1 (1 + \sum_{d \in D} show d :-> i? : (show(d) \bowtie^1 l!.BS2_{d})),
BS2_{lo} = show_p \theta \bowtie^1 (1 + \sum_{d \in D} show d :-> l? : (show(d) \bowtie^1 o!.BS2_{lo})).$
```

此外假设所有基本信号都是互斥的，即，以下信号是上述进程中的不变式：

```
$\wedge_{p \in \{i,l,o\}} ((show_p \bowtie 0 \wedge_{\neg d \in D} \neg show_p d)
\wedge \wedge_{d \in D} (show_p d \supset (\neg show_p \theta \wedge_{e \in D \setminus \{d\}} \neg show_p e))).$
```

请注意，这可以通过将信号作为合取项添加到规范中显示的所有信号来实现。出于可读性考虑，不变式从规范中省略。





进程 \(\partial_H(BS_2 ||| BS_{2o})\)，其中 \(H = \{?l, !l\}\)，再次指定了一个两位缓冲区。注意，这个两位缓冲区只有在满足 \(show \cdot i\) 的条件下才能执行输入动作。这个条件明确表明环境预期会向缓冲区提供数据。

为了消除最后剩余的通信，直觉上每个端口需要两个额外信号，因为原始通信是同步的，而信号观测是异步的。以下规范中的 \(rdy\)（就绪）信号表示缓冲区准备好通过其输入端口接收一个值；\(flg\)（标志）信号表示缓冲区准备好通过指定端口提供输出。规范使用动作 \(in\) 和 \(out\) 来获取输入和提供输出。这些动作会适当地修改就绪和标志信号。规范中包含重置动作，以在输出被环境确认后将信号重置为其原始设置。没有任何动作可以进行通信。请注意，规范不允许同时进行输入和输出。例如，规范 \(BS3_i\) 要求在执行 \(out_o\) 之前 \(\neg flg_i\) 成立。

```
BS3_i = (rdy_i \wedge show \wedge \neg flg_i) * (
  1 + \sum_{d \in D} (flg_i \wedge show \wedge i : d \rightarrow in_i.
    (\neg rdy_i \wedge show \wedge \neg flg_i) * (rdy_i \wedge \neg flg_i) :> out_i .
    (\neg rdy_i \wedge show \wedge i \wedge flg_i) * (\neg rdy_i \wedge -> reset_i; BS3_i)) .
BS3_o = (rdy_o \wedge show \wedge \neg flg_o) * (
  1 + \sum_{d \in D} (flg_o \wedge show \wedge d : -> in_o.
    (\neg rdy_o \wedge show \wedge d \wedge flg_o) * (rdy_o \wedge \neg flg_o) :> out_o .
    (\neg rdy_o \wedge show \wedge d \wedge flg_o) * (\neg rdy_o \wedge -> reset_o; BS3_o)) .
```

与之前一样，假设上述不变量，可以再次证明并行组合表现为一个两位缓冲区。

作为最后的观察，请注意，上述规范中的标志和就绪信号在技术上是冗余的。可以使用现有的 \(show\) 信号来对同步行为进行编码；参见练习 10.4.14。

从迄今看到的各种示例可以观察到，信号之间的同步是通过信号名称来强制执行的。在更一般的设置中，可以考虑一个信号通信函数，它关联预期匹配的信号。例如，在缓冲区示例中，那么将有可能连接具有任意端口的缓冲区，并说明端口 \(p\) 连接到端口 \(q\)，适用于任意 \(p\) 和 \(q\)。此外，请注意，在上述缓冲区示例中，外部端口上的通信是可见的。为了抽象这些内部动作，当前理论需要扩展第8章中考虑的抽象。这两个扩展都不存在问题，并且在此不予讨论。

同样，有必要有一种方法来抽象内部端口上的信号，以向外部观察者隐藏那些通常无意义的信号。本节通过描述一种信号隐藏机制来结束。记号 \(P \Delta x\) 表示命题变量 \(P\) 在进程表达式 \(x\) 中被隐藏。

表 10.14 给出了信号隐藏的公理，导出理论 (BSP\(_\perp\) + SHD)(A)。基本思想是，被隐藏的命题变量被替换为 true 和 false，即它可能取的两个值。公理 SHD2-5 遵循基本项的结构（参见定义 10.4.2），公理 SHD2-4 中包含额外的信号发射，其原因将在下文解释。公理 SHD1 说明了信号隐藏对不可达进程的影响。由于 \(\perp\) 可推导等于 \(false * 0\)，公理 SHD1 可使用公理 SHD2 从该理论的其他公理中推导出来。

理论 (BSP\(_\perp\) + SHD)(A) 中的关键公理是公理 SHD5。它指出，在保留两个替代方案的根信号状态的同时，信号隐藏对选择进行分配。这与进程的替代方案发射的信号会传递到整个进程这一事实一致。公理 SHD5 是将理论 (BCP\(_\perp\) + RSE)(A, y) 的根信号算子（带有相同公理）包含在当前理论中的必要原因。公理 SHD5 中根信号项的存在也是有必要在公理 SHD2-4 的左侧显式添加信号的原因。如果没有这些信号，就不可能从涉及选择的（封闭）项中消除信号隐藏算子。

作为最后的评论，请注意，在执行动作后，必须再次包含将命题变量替换为 true 或 false 的两个选项，因为信号不是持久的。

以下是一个计算的简单示例。

```
(BSP\(_\perp\) + SHD)(A) | P \(\Delta\) (a.P * 1) + a.(\(\neg\) * P * 1))
= a.(true * true -> 1) + a.(true * true -> 1) = a.1.
```

表 10.15 中的项推导系统反映了，当命题变量被隐藏时，其在状态中的值无关紧要。

## 练习

- 10.4.1 证明公理 IP1、\(x + \perp = \perp\) 和 RSE3、\(\phi * \perp = \perp\) 可从理论 (BSP\(_\perp\) + RSE)(A) 的其他公理中推导。

- 10.4.2 证明以下恒等式可从理论 (BSP\(_\perp\) + RSE)(A) 中推导：

(BSP\(_\perp\) + SHD)(A):
(BSP\(_\perp\) + RSE)(A):
一元: rs, (P.A)\(_{P \in FB}\):
x, y:

| 公式 | 标签 |
| :--- | :--- |
| P \(\Delta\) 1 = \(\perp\) | SHD1 |
| P \(\Delta\) (\(\phi \to A\)) = (\(\phi\) [true/P] \(\lor\) \(\phi\) [false/P]) * 0 | SHD2 |
| P \(\Delta\) (\(\phi * y\)) ... | SHD3 |
| ((\(\phi \land \psi\)) [true/P] ... | SHD4 |
| P \(\Delta\) (x + y) = P \(\Delta\) (rs(x) + x) . P \(\Delta\) (rs(x) + y) | SHD5 |
| rs(1) = \(\perp\) | RS1 |
| rs(0) = 0 | RS2 |
| rs(0) = 0 | RS3 |
| rs(x.a) = 0 | RS4 |
| rs(x + y) = rs(x) + rs(y) | RS5 |
| rs(\(\phi \to x\)) = \(\phi \to\) rs(x) | RS6 |
| rs(\(\phi * x\)) = \(\phi *\) rs(x) | RS7 |

表 10.14. 带信号隐藏的进程理论 BSP(A)（其中 \(\phi, \psi \in \mathbf{FB}\) 且 \(P \in \mathbf{P}\) 为命题变量）。

- (a) \(\phi * x = (\phi * 0) + x\);
- (b) (\(\phi * x\)) + (\(\psi * x\)) = (\(\phi \land \psi\)) * (x + y).

- 10.4.3 证明命题 10.4.3（归约为基本项）。

- 10.4.4 证明理论 (BSP\(_\perp\) + RSE)(A) 是理论 (BSP\(_\perp\) + GC)(A) 的保守基扩展。

- 10.4.5 修改示例 10.4.5（栈）中的栈规范，使得只有在执行 top 动作时才显示栈顶元素。在空栈上执行 top 和 pop(d) 动作将导致发出错误信号。给出栈的不同变体，其中错误导致死锁，或导致下溢状态，从中可以通过执行 push 动作来恢复。

- 10.4.6 证明方程 \(\perp \| x = \perp\) 可从理论 (BCP\(_\perp\) + RSE)(A, y) 中推导。

- 10.4.7 证明方程 \(\phi * x \| y = \phi * (x \| y)\) 不可从理论 (BCP\(_\perp\) + RSE)(A, y) 中推导。

- 10.4.8 证明，对于任何封闭的 (BCP\(_\perp\) + RSE)(A, y)-项 p 和 q 以及任何 \(H \subseteq A\)，根信号算子的以下恒等式可从理论 (BCP\(_\perp\) + RSE)(A, y) 中推导：

$-\mathit{TDS}(\langle \text{BSP}_\perp + \text{SHD} \rangle(\text{A}), \mathit{effect})$
$-\mathit{TDS}(\langle \text{BSP}_\perp + \text{RSE} \rangle(\text{A}), \mathit{effect});$
\(\text{一元}: \mathit{rs}: \langle \text{P.A} \rangle_p \in \text{pP};\)
\(\text{x}, \text{x}':\)
\[
\frac{(\text{x}, \text{v}[\text{true}/\text{P}]) \xrightarrow{\text{a}} (\text{x}', \text{v}')}{(\text{P} \Delta \text{x}, \text{v}) \xrightarrow{\text{a}} (\text{P} \Delta \text{x}', \text{effect}(\text{a}, \text{v}))} \quad \frac{(\text{x}, \text{v}[\text{false}/\text{P}]) \xrightarrow{\text{a}} (\text{x}', \text{v}')}{(\text{P} \Delta \text{x}, \text{v}) \xrightarrow{\text{a}} (\text{P} \Delta \text{x}', \text{effect}(\text{a}, \text{v}))}\\
\frac{(\text{x}, \text{v}[\text{true}/\text{P}]) \searrow}{(\text{P} \Delta \text{x}, \text{v}) \searrow} \quad \frac{(\text{x}, \text{v}[\text{false}/\text{P}]) \searrow}{(\text{P} \Delta \text{x}, \text{v}) \searrow}\\
\frac{(\text{x}, \text{v}) \searrow}{(\text{rs}(\text{x}), \text{v}) \searrow}
\]

表 10.15. \(\langle \text{BSP}_\perp + \text{SHD} \rangle(\text{A})\) 的项推导系统（其中 \(\text{a} \in \text{A}\)，\(\text{v}, \text{v}' \in \text{BV}\)，且 \(\text{P} \in \text{pP}\)）。

- (a) \(\text{rs}(\text{p} \mid \text{q}) = \text{rs}(\text{p}) + \text{rs}(\text{q})\);
- (b) \(\text{rs}(\text{p} \parallel \text{q}) = \text{rs}(\text{p})\);
- (c) \(\text{rs}(\text{p} \parallel \text{q}) = \text{rs}(\text{p}) + \text{rs}(\text{q})\);
- (d) \(\text{rs}(\partial_{\text{H}}(\text{p})) = \text{rs}(\text{p})\);

- 10.4.9 证明，对于任何封闭的 (BCP\(_\perp\) + RSE)(A, \(\gamma\))-项 \(p\)，(BCP\(_\perp\) + RSE)(A, \(\gamma\)) \(\vdash\) rs(\(p\)) = \(\phi \neq 0\)，其中 \(\phi \in \text{FB}\)。

- 10.4.10 证明 rs(x . y) = rs(x) + rs(y) 和 rs(x | y) = rs(x . y) = rs(x) 都不可从理论 (TCP\(_\perp\) + RSE)(A, \(\gamma\))（即带有顺序组合的 (BCP\(_\perp\) + RSE)(A, \(\gamma\)) 扩展）中推导，即使对于封闭项也是如此。

- 10.4.11 为本节中引入的各种等式理论的项模型构建提供详细信息。研究消去性、健全性、基完备性和保守性。

- 10.4.12 为示例 10.4.7（信号观测：交通灯）中的进程 TL\(_\perp\) || CD 在 (BCP\(_\perp\) + RSE)(A, \(\gamma\)) 中导出递归规范。还要明确指定动作对命题变量赋值影响的效果函数。

- 10.4.13 在 (BCP\(_\perp\) + RSE)(A, \(\gamma\)) 中为示例 10.4.8（通信和信号观测）中的三个缓冲区进程 \(\partial_H(\text{BS}_y \| \text{BS}_a)\)（其中 \(H = \{?d, !d \mid d \in D\}\)）、\(\partial_H(\text{BS}_{2y} \| \text{BS}_{2a})\)（其中 \(H = \{!l, ?l\}\)）以及 \(\text{BS}_{3y} \| \text{BS}_{3a}\) 导出递归规范。明确指定动作对命题变量赋值影响的效果函数，并为每个缓冲区绘制转换系统。





进程。最后，应用信号隐藏，以隐藏结果规范中的所有信号。

10.4.14 为缓冲进程 BS3/y 和 BS3/o 提供一个替代规范。示例 10.4.8（通信与信号观察）不使用通信或任何标志或就绪信号。也就是说，将所有所需的同步编码在 show 信号中。证明当替代规范并行组合时，产生与 BS3/y || BS3/o 相同的结果。

## 10.5 状态算子

迄今为止，在本章中，进程所处的状态并不完全可见，在等式理论中也不可直接访问。状态仅通过命题公式的有效性（即发射的信号）来显现。在操作语义中，状态通过赋值来建模，该赋值给出所有数据变量的值。在本节中，进程状态在等式理论中被更显式地建模，即通过附加到一元算子上的参数，从而得到所谓的状态算子类。

首先，假设给定一个状态空间 S。该集合未指定，但可能由变量的赋值组成。假设存在一个特殊状态 \(\bot \in S\)，表示不可访问状态。此外，有三个函数：

- (i) 信号函数 \(sig : S \rightarrow FB\)，表示在该状态下发射的信号。始终要求 \(sig(\bot) = false\)。如果在特定设置中不需要使用信号，则可以对所有 \(s \in S \setminus \{\bot\}\) 规定 \(sig(s) = true\)。
- (ii) 函数 \(effect : A \times S \rightarrow S\)，表示如果在状态 \(s \in S\) 中执行 \(a \in A\)，则产生的状态。如果 \(effect(a, s) = \bot\)，则 \(a\) 被阻塞，无法在状态 \(s\) 中执行：对于所有 \(a \in A\)，\(effect(a, \bot) = \bot\)。
- (iii) 函数 \(action : A \times S \rightarrow A\)，是重命名函数的推广。它表示如果在状态 \(s \in S\) 中执行 \(a \in A\)，则可以观察到的动作。通常，此函数可以取为平凡的，即可以对所有 \(a \in A, s \in S\) 定义 \(action(a, s) = a\)。

在某些应用中，在规范中使用多个状态算子很有用。出于这个原因，状态算子采用第二个参数。进程 \(\lambda_x^M(x)\) 表示机器 \(m\) 正在执行程序 \(x\) 并当前处于状态 \(s\)，其中机器 \(m\) 是由状态集和上述函数组成的四元组。即，\(m = (S, sig, effect, action)\)。令 \(M\) 为所有机器的集合（针对给定的动作集 A）。状态算子的等式理论在表 10.16 中给出。

| 编号 | 公式 |
|------|------|
| SO1 | \(\lambda_x^m (\bot) = \bot\) |
| SO2 | \(\lambda_x^m (\bot) = \bot\) |
| SO3 | \(\lambda_x^m (0) = sig(s) * a \cdot 0\) |
| SO4 | \(\lambda_x^m (1) = sig(s) * a \cdot 1\) |
| SO5 | \(\lambda_x^m (a.x) = sig(s) * action(a, s) \cdot \lambda_{effect(a,s)}^m (x)\) |
| SO6 | \(\lambda_x^m (x + y) = \lambda_x^m (x) + \lambda_y^m (y)\) |
| SO7 | \(\lambda_x^m (\phi \rightarrow x) = sig(s) * \phi \rightarrow \lambda_x^m (x)\) |
| SO8 | \(\lambda_x^m (\phi * x) = \phi * \lambda_x^m (x)\) |

表 10.16. 进程理论 (BSP + SO)(A)（其中 \(a \in A\)，\(\phi \in FB\) 且 \(s \in S \setminus \{\bot\}\)）。

操作规则在表 10.17 中给出。请注意，effect 函数不再是操作语义的参数，因为它是等式理论的一部分。构建使等式理论健全且基完备的项模型的开发过程与之前相同。扩展也遵循常规思路。当上下文清晰时，省略机器上标。

| 前提 | 结论 |
|------|------|
| \((sig(s) * a x, v) \rightarrow (x', v')\)<br>\(b = action(a, s)\), \(s' = effect(a, s)\), \(v'(sig(s')) = true\) | \((\lambda_x^m (x), v) \rightarrow (\lambda_{x'}^m (x'), v')\) |
| \((sig(s) * a x, v) \rightarrow \downarrow\) | \((\lambda_x^m (x), v) \rightarrow \downarrow\) |

表 10.17. (BSP + SO)(A) 的项推导系统（其中 \(a, b \in A\)，\(s' \in S\)，\(v, v' \in BV\)）。

### 示例 10.5.1（栈）

作为示例，给出了第 5.6 节中栈的另一个规范。状态空间由栈的可能内容组成，即 D* 中的序列，其中 D 为数据元素集合。信号函数 sig 至少应显示栈是否为空，也可以显示栈顶元素（如示例 10.4.5（栈）所示）；动作函数是平凡的，不重命名任何动作，而 effect 函数由以下给出：

```
effect(push(d), \sigma) = \sigma d, for all \sigma \in D*, d \in D;
effect(pop, \epsilon) = \perp;
effect(pop, \sigma d) = \sigma, for all \sigma \in D*, d \in D.
```

栈的规范现在由以下给出：

```
Stack = \lambda \epsilon(X),
X = empty :-> 1 + pop.X + \sum_{d \in D} push(d).X.
```

本节以一个更复杂的示例结束，如果不使用状态算子，很难描述该示例。

### 示例 10.5.2（缓冲区）

在本示例中，维护两个来自有限集 D 的数据的缓冲区 A 和 B。两个缓冲区的容量均为 k > 1。要定义的进程允许以并发模式向两个缓冲区读取数据。对于缓冲区 A 和 B，有两个命题变量：empty_A 表示 A 为空（B 同理），open_A 表示 A 中仍有空间（B 同理）。当两个缓冲区都已加载时，进程 C 比较缓冲区的内容。如果缓冲区相等，比较将输出值 true，否则输出 false。此后，缓冲区再次被清空，进程重新启动。系统以自顶向下的方式描述，首先说明总体架构，然后完善细节。

```
SYS = \lambda \epsilon.(A || B || C).
```

状态由缓冲区 A 和 B 的一对状态内容组成。最初，两者均为空。状态 \(\langle \alpha, \beta \rangle\) 产生的信号由以下信号函数给出。令 \(|\sigma|\) 表示序列 \(\sigma\) 的长度。

```
sig(\langle \alpha, \beta \rangle) = empty_A \wedge open_A \wedge empty_B \wedge open_B, if |\alpha| = 0;
sig(\langle \alpha, \beta \rangle) = empty_A \wedge open_A \wedge \neg empty_B \wedge open_B, if |\alpha| = 0 and 0 < |\beta| < k;
sig(\langle \alpha, \beta \rangle) = \neg empty_A \wedge open_A \wedge empty_B \wedge open_B, if 0 < |\alpha| < k and |\beta| = 0;
sig(\langle \alpha, \beta \rangle) = \neg empty_A \wedge open_A \wedge \neg empty_B \wedge open_B, if 0 < |\alpha| < k and 0 < |\beta| < k;
sig(\langle \alpha, \beta \rangle) = empty_A \wedge open_A \wedge \neg empty_B \wedge \neg open_B, if |\alpha| = 0 and |\beta| = k;
sig(\langle \alpha, \beta \rangle) = \neg empty_A \wedge \neg open_A \wedge empty_B \wedge open_B, if |\alpha| = k and |\beta| = 0;
sig(\langle \alpha, \beta \rangle) = \neg empty_A \wedge open_A \wedge \neg empty_B \wedge \neg open_B, if 0 < |\alpha| < k and |\beta| = k;
sig(\langle \alpha, \beta \rangle) = \neg empty_A \wedge \neg open_A \wedge empty_B \wedge open_B, if |\alpha| = k and 0 < |\beta| < k;
sig(\langle \alpha, \beta \rangle) = \neg empty_A \wedge \neg open_A \wedge \neg empty_B \wedge \neg open_B, if |\alpha| = k and |\beta| = k.
```

进程 A、B 和 C 定义如下。进程 A 和 B 使用端口 a 和 b 上的接收动作，C 使用比较动作，如预期。

```
A = empty_A :→ 1 + open_A :→ ∑_{d∈D} a?d.A,
B = empty_B :→ 1 + open_B :→ ∑_{d∈D} b?d.B,
C = 1 + ¬open_A ∧ ¬open_B :→ compare.C.
```

动作函数是平凡的，除以下情况外，其中 !true 和 !false 是用于通信比较动作结果的动作。

```
action(compare, (α, β)) = !true, if α = β;
action(compare, (α, β)) = !false, if otherwise.
```

最后，最后一步是解释 effect 函数：

```
effect(a?d, (α, β)) = (αd, β);
effect(b?d, (α, β)) = (α, βd);
effect(compare, (α, β)) = (ϵ, ϵ).
```

由于需要稍后同时使用的并行数据读取，在本示例中很难避免使用状态算子。计算系统的一个（线性）递归规范且不使用状态算子被留作练习。

### 练习

- 10.5.1 为示例 10.5.1（栈）中给出的栈，推导理论 (BSP_+ + RSE)(A) 签名上的递归规范。换句话说，从给定规范中消除状态算子。
- 10.5.2 为示例 10.5.2（缓冲区）中的进程 SYS 推导一个不使用状态算子的递归规范。





考虑一对控制灯的串行开关。每个开关只有一个动作 switch，两个开关的并行组合应仅在灯亮时显示信号。为该系统给出规范。

回顾练习 8.8.7。在此练习中，考虑两个在三乘三网格上进行随机游走的进程。每个进程具有动作 begin、north、south、west、east、end。两个进程分别从左下角和右上角开始。进程不能占据同一个方格。为这两个进程制定规范。两步后可能的状态是什么？

考虑一种简单的顺序编程语言。状态算子能否用于为该编程语言提供语义？

为了说明状态算子的定义能力，请考虑以下对扩展了状态算子的 BSP(A) 上的队列的有限递归规范的受保护形式。仅使用空信号。状态空间为 S = D ∪ {0, ⊥}，其中 D 是数据项集合。动作函数和效果函数在以下情况下除外，均为平凡情况，其中 d, e ∈ D：

```
effect(out, 0) = ⊥;
action(out, d) = old, effect(out, d) = 1;
action(old, e) = o!e, effect(o!e, d) = d.
```

现在按如下定义进程 Queue4：

```
Queue4 = λ0(X),
X = empty :→ 1 + Σ d∈D i?d.λd(X) + out.X.
```

显式定义 sig 函数。证明 Queue4 在信号隐藏后（参见表 10.14）等于第 7.7 节中的进程 Queue1。

## 10.6 选择量化

前几节在过程代数环境中介绍了布尔数据类型，最终导出了信号以及在等式环境中对进程状态进行推理的能力。本节添加了第二个数据类型。为简单起见，选择了一个单一的、众所周知的数据类型，即自然数数据类型。然而，应强调，也可以使用其他数据类型，包括用户定义的数据类型。

### 记号 10.6.1（自然数）

回顾示例 2.3.3（代数 N）中自然数代数 N = (N, +, ×, succ, 0)，它在自然数上定义了以下签名：二元运算符 + 和 ×，一元运算符 succ，以及常数 0；其余部分中变量通常表示为 n、m、n'、n'' 等。这给出了表示为 FN 的自然数项集合。字符 v、μ ... 用于遍历 FN。自然数变量的赋值是将每个变量映射到自然数的函数。这些赋值的集合表示为 NV。显然，这样的赋值可以扩展为从 FN 到 N 的函数。

在引言中，从一组命题变量开始引入了一组布尔公式，即命题逻辑公式集。在本节中，给出了该集合与原子命题的特定实例化，作为布尔公式集特定实例的基础。

### 记号 10.6.2（布尔值）

回顾记号 10.1.1（布尔值）。命题变量集 P 的一个实例是通过运算符 =、<、<=、> 和 >= 从 FN 构造的。对于 FN 中的每个 v、μ，以下为 P 中的原子命题：v = μ、v < μ、v <= μ、v > μ 和 v >= μ。给定这些表达式中出现的自然数变量的赋值，可以确定它们的真值。因此，这种形式的表达式是 FB 中的布尔公式，例如可以出现在前一节描述的条件中。

布尔公式集 FB 与记号 10.1.1（布尔值）中的相同，由命题变量、布尔常量和布尔运算符构建。然而，在本节中，还允许对自然数变量进行量化。对于 FB 中的任何布尔公式 φ，

- 存在 n φ 是 FB 中的布尔公式，表示存在 N 中的自然数 n 使得 φ 成立；
- 对所有 n φ 是 FB 中的布尔公式，表示对于 N 中的所有 n，φ 成立。

请注意，添加量化将 FB 转换为谓词演算。

上述两个记号中引入的布尔和自然数数据类型在本节中既用于所考虑的等式理论，也用于标准项模型。假设给定 NV 中的某个自然数赋值，所有遇到的布尔公式都可以判定为真或假。数据类型的等式理论被留为隐式。另一种方法（例如在语言 muCRL (Groote & Ponse, 1995) 中采用）是将数据类型的等式理论显式化，并要求进程及其使用的数据类型都在等式框架中显式定义。

在本节发展的等式理论中，来自 FN 的自然数表达式用于参数化动作和递归变量。对于任何 v ∈ FN，

- a(v) 是 A 中的动作，对于任何动作名 a；以及
- 递归变量 X(v) 定义了一个参数化为 v 的进程，对于任何 X。

为简单起见，本节以第 10.2 节的理论 (BSP + GC)(A) 作为起点。然而，本节发展的概念也可以与本章中介绍的任何其他理论相结合。

参数化动作的基本思想是，原子动作中出现的表达式应在项模型中由进程当前状态中自然数变量的赋值进行求值。这意味着表 10.2 中动作前缀的推理规则被表 10.18 给出的规则所取代。请注意，进程状态中的赋值现在是自然数赋值，而不是先前使用的布尔赋值。效果函数以自然数赋值作为其第二个参数，并返回一个自然数赋值。动作中的参数 v 可以被视为一个函数，给定 v 中出现的变量的值，返回 v 的值。项模型中执行的动作始终具有具体值作为参数。

表 10.18. 带参数化动作的动作前缀算子的项推理规则（其中 a(v) ∈ A，v ∈ NV，p ∈ N）。

```
v(v) = p
--------------------------------------
(a(v).x, v) →^(a(p)) (x, effect(a(p), v))
```

递归的参数化具有不同的意图。递归规范可能包含形式为 X(n) = t 的方程，其中 n 是遍历自然数的变量，t 是可能包含 n 的某个进程项。这样的方程被解释为无限多个进程 X(0)、X(1)、... 的规范，每个自然数对应一个。如果 p ∈ N，则进程 X(p) 的定义方程通过将右侧 t 中的 n 处处替换为 p 得到。因此，参数化递归变量可以被视为从自然数到递归变量的函数。通过将任意自然数表达式 v ∈ FN 代入 n，可以为任何递归变量 X(v) 得到定义方程。这允许对 FN 中一般表达式 v 的递归变量 X(v) 进行等式推理。参数化递归变量需要两个额外的递归推理规则，用于支撑标准项模型，此外还有表 5.2 给出的规则。表 10.19 给出了这些额外规则，这些规则指出，用表达式参数化的递归变量继承与当前赋值对应的具体进程实例的动作和终止选项。

表 10.19. 参数化递归变量的额外项推理规则（其中 v ∈ FN，p, q ∈ N，a(q) ∈ A ∪ v，v' ∈ NV，X(n) = t ∈ E）。

```
(μX(p).E, v) ↓      v(v) = p
--------------------------------
(μX(v).E, v) ↓

(μX(p).E, v) →^(a(y)) (y, v')   v(v) = p
-------------------------------------------
(μX(v).E, v) →^(a(y)) (y, v')
```

以下示例说明了参数化动作和递归的用法。

### 示例 10.6.3（参数化动作和递归变量）

假设对于任何 v ∈ FN，a(v) ∈ A，并让 X 和 Y 为参数化递归变量的名称；假设 n 是遍历自然数的变量。

- (i) 定义一个由参数化方程 X(n) = a(n + n).X(succ(n)) 组成的受保护递归规范。通过将 0 代入 n 得到进程 X(0)。因此，X(0) = a(0).X(1)。继续这样做，一个可能的推导是 X(0) = a(0).a(2).X(3)。

- (ii) 通过 Y(n) = n < 2 :→ (a(n).Y(n + 1)) 定义一个受保护递归规范。可以推导出 Y(0) = a(0).a(1).0。

在开发等式理论以利用和推理参数化动作和参数化递归进程时，现在的关键步骤是允许对自然数进行选择。这是对替代组合的一种推广，超越了过程理论的纯代数方法，因为这涉及变量约束。引入了一组一元算子 ∑_n，针对每个自然数变量 n。这些算子称为选择量化符。

为了为选择量化符提供公理化，重要的是要知道变量在项中何时是自由的或受约束的。

### 定义 10.6.4（自由变量）

进程项中自然数变量的自由出现通过结构归纳定义。变量 n


- 在任何自然数表达式 \( v \in \mathbf{FN} \) 中是自由的，当且仅当它出现在 \( v \) 中；
- 在布尔公式 \( true \) 和 \( false \) 中不是自由的；
- 对于任何自然数公式 \( \nu, \mu \in \mathbf{FN} \) 和任何 \( \sim \in \{=, <, \le, >, \ge \}\)，在命题 \( v \sim \mu \) 中是自由的，当且仅当它在 \( v \) 或 \( \mu \) 中是自由的；
- 对于任何布尔公式 \( \phi \in \mathbf{FB} \)，在 \( \neg \phi \) 中是自由的，当且仅当它在 \( \phi \) 中是自由的；
- 对于任何布尔公式 \( \phi, \psi \in \mathbf{FB} \) 和任何 \( \otimes \in \{\lor, \land, \to \}\)，在 \( \phi \otimes \psi \) 中是自由的，当且仅当它在 \( \phi \) 或 \( \psi \) 中是自由的；
- 对于任何布尔公式 \( \phi \in \mathbf{FB} \)，在 \( \exists m \phi \) 或 \( \forall m \phi \) 中是自由的，当且仅当它在 \( \phi \) 中是自由的且 \( n \neq m \)；
- 在常数进程项 \( 1, 0 \) 中不是自由的；
- 在动作前缀 \( \alpha(v).x \) 中是自由的，当且仅当它在进程项 \( x \) 或自然数公式 \( v \) 中是自由的；
- 在选择 \( x + y \) 中是自由的，当且仅当它在 \( x \) 中是自由的或在 \( y \) 中是自由的；
- 在守护命令 \( \phi :\to x \) 中是自由的，当且仅当它在进程项 \( x \) 或布尔公式 \( \phi \) 中是自由的；
- 在选择量化 \( \sum_m x \) 中是自由的，当且仅当它在 \( x \) 中是自由的且 \( n \neq m \)。

与一类约束算子的加入一起，定义 2.2.8（可导性）的概念需要进行调整。与之前一致，对于任何自然数变量 \( v \in \mathbf{FN} \)，\( v/n \) 是将 \( n \) 替换为 \( v \) 且不影响其他所有变量的替换。

### 定义 10.6.5（可导性）

令 \( T \) 为扩展表 10.20 中理论 (BSP + CQ)(A) 的等理论；令 \( s \) 和 \( t \) 为 T-项。等式 \( s = t \) 可从理论 \( T \) 导出，如前所示记作 \( T \vdash s = t \)，当且仅当它由以下规则推导得出：

- **（公理规则）** 如前所述，定义 2.2.8（可导性）；
- **（替换）** 对于任何 T-项 \( s, t \) 和任何进程变量及自由自然数变量的替换 \( \sigma \)，\( T \vdash s = t \) 蕴含 \( T \vdash s[\sigma] = t[\sigma] \)；
- **（等价）** 即自反性、对称性和传递性，如前所述；
- **（上下文规则）** 如前所述；注意上下文规则也涵盖新引入的选择量化符；
- **（重言式）** 如果对于所有自然数变量赋值，\( \phi \) 为真当且仅当 \( \psi \) 为真，则 \( T \vdash \phi :\to x = \psi :\to x \)；
- **（α 转换）** 对于任何不自由出现 \( m \) 的 T-项 \( t \)，\( T \vdash \sum_n t = \sum_m [m/n]t \)。

| 内容 | 条件 | 标签 |
|---|---|---|
| (BSP + CQ)(A) | | |
| (BSP + GC)(A): | | |
| 一元: \((\Sigma_n)_{n \in \mathbb{N}}\): | | |
| \(x, y:\) | | |
| \(\Sigma_n x = x\) | 当 \(n\) 在 \(x\) 中不自由时 | CQ1 |
| \(\Sigma_n x = x + \Sigma_n x\) | | CQ2 |
| \(\Sigma_n (x + y) = \Sigma_n x + \Sigma_n y\) | | CQ3 |
| \(\Sigma_n \phi :\rightarrow x = \phi :\rightarrow \Sigma_n x\) | 当 \(n\) 在 \(\phi\) 中不自由时 | CQ4 |
| \(\Sigma_n \phi :\rightarrow x = \exists n \phi :\rightarrow x\) | 当 \(n\) 在 \(x\) 中不自由时 | CQ5 |
| \(\Sigma_n (n = v) :\rightarrow x = \Sigma_n (n = v) :\rightarrow x[v/n]\) | | CQ6 |

表 10.20. 进程理论 (BSP + CQ)(A)（其中 \(v \in \mathbf{FN}\)，\(\phi \in \mathbf{FB}\)）。

选择量化的公理在表 10.20 中给出。该表展示了带选择量化的基本顺序进程理论，该理论通过守护命令扩展了 BSP(A)。选择量化的结合力弱于其他一元运算符，强于二元运算符。第一个公理 CQ1 考虑的是变量在项 x 中不自由出现的情况。在这种情况下，所有加项都相等，且根据幂等律，和等于一个项。第二个公理 CQ2 处理的是分离出一个加项的情况。在公理 CQ1 的前提下，有趣的情况是 n 在 x 中自由出现。那么，考虑到上述可导性定义中的（调整后的）替换规则，任何自然数表达式（也可能包含约束变量或自由变量）都可以替换为 CQ2 右侧 x 加项中的 n。公理 CQ3 表明选择量化对替代组合具有分配性。公理 CQ4 给出了对守护命令的分配，条件是约束变量在守护命令中不自由出现。与守护命令相互作用的另一条定律 CQ5，要求扩展我们的布尔代数 FB 的表达式集合，以允许对自然数变量进行量化，如记号 10.6.2（布尔值）中所做。公理 CQ5 表明，对条件进行的选择量化在约束变量不出现在守护项中时，归约为条件中的布尔存在量化。最后，CQ6 允许用变量等于的任何表达式来替换该变量。

### 示例 10.6.6（带选择量化符的推导）

一个示例展示了可以使用表 10.20 的理论进行的计算类型。

```
(BSP + CQ(A) \vdash
\sum_n n < 2 :\rightarrow a(n), 0
= \sum_n (n = 0 \lor n = 1) :\rightarrow a(n), 0
= \sum_n (n = 0 :\rightarrow a(n), 0 + n = 1 :\rightarrow a(n), 0
= \sum_n n = 0 :\rightarrow a(n), 0 + \sum_n n = 1 :\rightarrow a(n), 0
= \exists n (n = 0) :\rightarrow a(n), 0 + \exists n (n = 1) :\rightarrow a(n), 0
= true :\rightarrow a(0), 0 + true :\rightarrow a(1), 0
= a(0), 0 + a(1), 0.
```

为选择量化给出操作规则以及理论 (BSP + CQ(A) 的项模型实际上相当直接。理论 (BSP + CQ(A) 的项演绎系统在表 10.21 中给出。假设 TDS(BSP + GC(A), effect)_par 是理论 (BSP + GC(A) 的带参数动作的项演绎系统，即从表 10.2 的 TDS(BSP + GC(A), effect) 中通过将动作前缀的演绎规则替换为表 10.18 中的规则而得到的项演绎系统。

| TDS(BSP + CQ(A), effect) | TDS(BSP + GC(A), effect)_par |
|---|---|
| 一元: \((\sum_n \mapsto n) \in N^*\) | |
| \(x, x'\) | |
| \((x[p/n], v) \xrightarrow{a(q)} (x', v')\) | \((x[p/n], v) \downarrow\) |
| \((\sum_n x, v) \xrightarrow{a(q)} (x', v')\) | \((\sum_n x, v) \downarrow\) |

表 10.21. (BSP + CQ(A) 的项演绎系统，其中 \(p, q \in N\)，\(a(g) \in A\)，\(v, v' \in NV\))。

表 10.21 的项演绎系统可以以通常的方式转化为项模型。证明健全性并不太困难。然而，基础完备性更为复杂，因为需要考虑用于推理数据类型的理论的可判定性和/或完备性。详细内容超出了本书的范围。有兴趣的读者请参阅 (Luttik, 2002)。选择量化符无法消除，但 (BSP + CQ(A) 是 (BSP + GC(A) 的保守基础扩展（假设本节中的布尔公式集合）。

### 示例 10.6.7（程序语义）

本节的进程理论，加上顺序组合等通常扩展，可以用于捕获命令式程序的语义。以下示例对此进行了说明。考虑下面这个简单的程序，用于计算用户提供的值的阶乘。

```
program factorial;
var n : Nat;
    fac : Nat;
begin
    read(n);
    fac := 1;
    while n <> 1 do fac := fac * n ; n := n-1 od;
    print(fac);
end.
```

该程序由命令式编程语言提供的一些典型构造组成。

语句 read(n) 将用户提供的值赋给变量 n。为了在程序的进程代数语义中捕获这一点，需要选择量化和带参数的读取动作来描述接收输入值的所有可能性。效应函数编码了接收到的值被赋给程序变量 n。对程序变量值的影响再次在效应函数中描述。对于 while 循环，使用递归变量结合一个条件来决定递归是否应停止。这得出了以下递归规范：

```
Factorial = \sum_n read(n).init.1 .Loop .print(fac).1
Loop      = n > 1 :-: multiply(n).decrease.Loop
          + n = 1 :-: 1.
```

效应函数定义了动作对变量 n 和 fac 的赋值的影响，如下所示。对于任何 \(d \in \mathbf{N}\) 和赋值 \(v \in \mathbb{N}^V\)，

```
effect(read(d), v)(n) = d,
effect(read(d), v)(fac) = v(fac),
effect(init, v)(n) = v(n),
effect(init, v)(fac) = 1,
effect(print(d), v)(n) = v(n),
effect(print(d), v)(fac) = v(fac),
effect(multiply(d), v)(n) = v(n),
effect(multiply(d), v)(fac) = v(fac) \times d,
effect(decrease, v)(n) = v(n) - 1,
effect(decrease, v)(fac) = v(fac).
```




## Exercises

- 10.6.1 将本节介绍的进程理论扩展为包含顺序组成和并行组成。提供项模型。

- 10.6.2 考虑第 7.8 节中交替位协议的计算。将该节中使用的数据集 D 替换为自然数集 N，并使用本节引入的公理重新进行计算。

- 10.6.3 考虑由 F(0) = 0、F(1) = 1 定义，且对所有 n ∈ N 满足 F(n + 2) = F(n + 1) + F(n) 的斐波那契数列。给出一个简单的命令式程序来计算第 n 个斐波那契数 F(n)（n ∈ N），并按照示例 10.6.7（程序语义）为其提供语义。

## 10.7 书目备注

本章大部分内容基于 (Baeten & Bergstra, 1997)。受保护命令源自 (Dijkstra, 1976)。它们首次在进程代数上下文中被处理是在 (Ponsé, 1992)。本章中选择量化的处理基于 (Luttik, 2002)。状态算子首次引入于 (Baeten & Bergstra, 1988)。

将进程和动作参数化为数据是规范语言的一个基本特性。许多进程规范使用 PSF 语言编写，参见 (Mauw & Veltink, 1993)。带有配套工具包的 μCRL 语言 (Groote & Ponsé, 1995) 已广泛用于基于进程代数的系统规范与验证。最近，该语言和工具包已被 mCRL2 取代，参见 (Groote et al., 2006)。本章还为 (Bergstra & Middelburg, 2005) 的混合进程代数以及 (Khadim, 2008) 的后续工作奠定了基础。

# 11 特性

迄今为止的各章已介绍进程代数推理的基础，包括递归、并行组成和抽象等基本概念，以及带有时间、数据和状态的该基本框架的若干扩展。这一倒数第二章介绍了两个更多扩展，用于推理优先级和概率，并在第 11.3 节和 11.4 节中简要阐述了移动性和并行组成的变体。

## 11.1 优先级

为了指定某些应用程序，在选择上下文中允许某些动作优先于其他动作，从而限制进程描述中的非确定性是有用的。优先级机制在以下情况中已被证明很有用：

- (i) 在描述中断和干扰时，系统的正常执行会被具有优先级的事件抢占；
- (ii) 在为编程语言的某些特性（如中断或错误处理机制）赋予语义时；
- (iii) 涉及时间时，某些事件不应过早发生，而其他事件可能需要尽快发生（最大进展）；
- (iv) 在描述调度算法时。

本节在前几章介绍的等式和运算框架中引入了一种优先级机制。假设某些动作优先于其他动作。这通过假设动作集 A 上存在某个（非自反的）偏序关系 < 来表达。为简单起见，假设此偏序关系是固定的。这意味着优先级是静态的。或者，也可以指定：给定某个偏序关系，执行某个动作会导致另一个偏序关系（动态优先级）。此处不考虑这种可能性，但可以使用前一章中的效应函数等概念来发展。

因此，假设动作集 A 上存在一个偏序关系 <。这意味着满足以下属性：

- (i) 对于所有 a, b ∈ A，a < b、b < a、a = b 中最多只有一种情况成立；
- (ii) 关系 < 具有传递性，即，对于所有 a, b, c ∈ A，a < b 且 b < c 蕴含 a < c。

当 a < b 时，b 优先于 a。优先级关系 < 是将要定义的进程理论 BSPθ(A, <)（即带优先级的 BSP(A)）的一个参数。

其思想是定义一个强制执行优先级的算子 θ，即，如果 a < b 且 a < c，并且 b 和 c 不通过优先级关系相关，则对于任何进程 x 和 y，预期以下恒等式成立：θ(a.x + b.y) = b.y，θ(a.x) = a.x，θ(a.x + c.y) = c.y，但 θ(b.x + c.y) = b.x + c.y(b)。当优先级算子应用于通信进程系统时，可以假设它描述全局优先级；当它应用于通信网络的独立组件时，它描述局部优先级。

为优先级算子 θ 提出公理化并不简单。与并行组成算子的情况一样，需要一个辅助算子。该辅助算子是通过将优先级算子转换为二元算子得到的。要理解二元优先级算子背后的直觉，请观察项 θ(x) 中 x 的两个角色。项 x 既指定高优先级行为，也指定被高优先级行为抢占的低优先级行为。二元优先级算子 -θ- 保留这两个角色。直观地讲，在 xθy 中，项 y 指定哪些行为具有高优先级，过滤掉 x 中被 y 的某个加数优先的所有加数，将 x 的那些低优先级加数转换为 0。二元优先级算子的公理化很简单。表 11.1 展示了理论 BSPθ(A, <-)。

理论 BSPθ(A, <-) 的项推导系统在表 11.2 中给出。表 11.2 中的运算规则捕捉了优先级的直观行为，不难理解：当没有优先级动作可以执行时，动作 a 可以执行。请注意，此项推导系统包含负前提。

表 11.1 给出的等式理论对于由表 11.2 的项推导系统诱导的项模型是健全且基完备的。能够处理负前提并允许建立基完备性结果的第 3 章风格的元理论在 (Verhoef, 1994) 中得到发展。在略有不同的设置中，基完备性证明可见 (Baeten et al., 1986)。

BSP(\(\theta\), A, <-)
BSP(A)
一元：\(\theta\)；二元：.<- 。
x, y, z：

| 规则 | 公理 | 规则 | 公理 |
| :--- | :--- | :--- | :--- |
| PR10 | \(\theta(x) = x \theta(x)\) | PR14 | \(a.x \theta(1) = a.\theta(x)\) |
| PR11 | \(0 \theta x = 0\) | PR15 | \(a.x \theta b.y = 0\) 当 \(a < b\) |
| PR12 | \(1 \theta x = 1\) | PR16 | \(a.x \theta b.y = a.\theta(x)\) 当 \(a \neq b\) |
| PR13 | \(a.x \theta 0 = a.\theta(x)\) | PR17 | \((x + y) \theta z = x \theta z + y \theta z\) |
| | | PR18 | \(x \theta (y + z) = (x \theta y) \theta z\) |

表 11.1. 进程理论 BSP(\(\theta\), A, <-)（其中 \(a, b \in A\)）。

TDS(BSP(\(\theta\), A, <-))
TDS(BSP(A)):
一元：\(\theta\)；二元：.<- 。
x, x', y：

| 前提 | 结论 |
| :--- | :--- |
| \(x /|\) | \(x \xrightarrow{a} x'\) 对于所有 \(b \in A\) 且 \(a < b\)，\(x /|\) |
| \(\theta(x) /|\) | \(\theta(x) \xrightarrow{a} \theta(x')\) |
| \(x /|\) | \(x \xrightarrow{a} x'\) 对于所有 \(b \in A\) 且 \(a < b\)，\(y /|\) |
| \(x \theta y /|\) | \(x \theta y \xrightarrow{a} \theta(x')\) |

表 11.2. BSP(\(\theta\), A, <-) 的项推导系统（其中 \(a \in A\)）。

闭合 BSP(A, <-) 项中的两个优先级算子出现可以被消除，从而得到闭合 BSP(A) 项。BSP(\(\theta\), A, <-) 是 BSP(A) 的保守基扩展。

以下两个命题列出了一些关于一元优先级算子 \(\theta\) 的预期恒等式，这些恒等式可从 \(\theta\) 的定义公理和理论 BSP(\(\theta\), A, <-) 的二元优先级算子公理中推导出来，适用于任意项或闭合项。

- **命题 11.1.1（恒等式）** 以下等式可从 BSP(\(\theta\), A, <-) 中推导出来。
- 
- (i) \(\theta(0) = 0\);
- (ii) \(\theta(1) = 1\);
- (iii) \(\theta(a.\theta(x)) = a.\theta(x)\);
- (iv) \(\theta(x + y) = \theta(x) \theta y + \theta(y) \theta x\);




- (v) θ(x + y)∂x = θ(x + y).
Proof: 参见习题。

## 提议 11.1.2（封闭项恒等式）
以下两个恒等式可从 BSPθ(A, <) 推导，对所有封闭项 p, q 成立：

- (i) θ(θ(p)) = θ(p);
- (ii) p + θp = p.

证明：参见习题。

基本理论加上通信和递归的标准扩展，在标准项模型的发展中会引起一个问题。

## 示例 11.1.3（优先级异常）
假设表 11.2 中 BSPθ(A, <-) 的项演绎系统，扩展了并行组成、封装和递归的常规规则。假设动作 a, b, c ∈ A，优先级顺序为 b < c，通信函数 γ(a, b) = c。考虑以下（未保护）递归方程：

X = a.1 || δc2(θ(b.1 + X)).

则可以推导出 X ↪ 1 || 1 当且仅当 X ↪。这是一个矛盾。

上述示例说明的矛盾源于通信、优先级和未保护递归的组合。它表明，理论 TCPθrec(A, <-, γ)（带优先级和递归的 TCP）的标准项演绎系统，并未为理论中的所有封闭项定义转换系统。该问题可以通过将递归方程集限制为保护递归方程来避免，换句话说，即仅考虑在理论 TCPθ(A, <-, γ)（带优先级的 TCP）上可定义的进程，如定义 5.7.5（可定义性）所定义。TCPθgre(A, <-, γ) 表示带优先级和保护递归的理论 TCP。基于通信和递归的常规演绎规则，该理论的标准项模型是定义良好的（在以下意义上：基于定义 3.2.3（由演绎系统诱导的转换系统空间），在转换系统空间中存在转换系统的证明是有限的；在 (Verhoef, 1994) 的元理论框架下，可以证明演绎规则存在分层。以下两个示例在理论 TCPθgre(A, <-, γ) 中表述。

## 示例 11.1.4（中断）
打印机 $P$ 需要打印一组数据 $d_0, d_1, \dots$，其中 $d_i \in D$（对于某个给定的有限数据集 $D$），但可能被键盘 $K$ 中断。$P$ 和 $K$ 之间有一个（无名）通信端口。使用标准通信函数。假设以下原子动作：

- (i) $\text{key}(\text{break}), !\text{break}, \text{key}(\text{start}), !\text{start}$（$K$ 的动作）；
- (ii) $?\text{break}, ?\text{start}$，以及 $d \in D$ 的 $\text{print}(d)$（$P$ 的动作）。

考虑以下保护递归规范。

```
K = 1 + key(break).!break.K + key(start).!start.K
P = W0
Wi = 1 + ?start.Pi + ?break.Wi (i ∈ N)
Pi = print(di).Pi+1 + ?break.Pi + ?break.Wi (i ∈ N).
```

在此规范中，$P_i$ 是在 $d_0, \dots, d_{i-1}$ 被打印后打印机的状态，且它准备打印 $d_i$；$W_i$ 是在 $d_0, \dots, d_{i-1}$ 被打印后打印机的状态，且它正在等待启动信号。封装集为

```
H = {?break, !break, ?start, !start}.
```

现在必须强制执行：来自键盘的命令立即被打印机接受，且不再发生进一步的打印动作。使用优先级来强制执行此约束。动作集上的优先级偏序如下给出：

```
print(d) < ?break, print(d) < ?start,
```

对每个 $d \in D$。

对于组合系统 $\theta(H(K \| P))$，可以推导出以下递归规范：

```
Xi = 1 + key(break).?break.Xi + key(start).?start.Yi
Yi = print(di).Yi+1 + key(break).?break.Xi + key(start).?start.Yi,
```

对每个 $i \in \mathbf{N}$。表达式 $\theta(\theta_H(K \| W_i))$ 是 $X_i$ 的解，表达式 $\theta(\theta_H(K \| P_i))$ 是 $Y_i$ 的解。

## 示例 11.1.5（错误处理）
文件 $F$ 包含一组数据 $d_0, d_1, \dots$，其中 $d_i \in D$ 对于某个给定的有限数据集 $D$，需要由打印机 $P$ 打印，除非发生文件崩溃。如果发生文件崩溃，应打印错误消息。进程 $F$ 和 $P$ 之间存在通信进程。使用标准通信。考虑以下动作：

- (i) $\text{get}(d), !d$（对于 $d \in D$），以及 $\text{crash}$（$F$ 的动作）；
- (ii) ?d . print(d)（对于 $d \in D$），observe(crash)，以及 print(crash)（$P$ 的动作）。

考虑以下保护递归规范。

```
F = F_0
F_i = 1 + get(d_i) . d_i . F_{i+1} + crash . 1   (i \in \mathbf{N})
P = 1 + \sum_{d \in D} ?d . print(d) . P + observe(crash) . print(crash) . 1.
```

在此规范中，$F_i$ 是在 $d_0, \dots, d_{i-1}$ 已发送后文件的状态。

封装集为

```
$H = \{?d, !d \mid d \in D\}$.
```

为了强制执行：仅当文件实际崩溃时才发生文件崩溃的观察，使用优先级。优先级偏序如下给出：

```
$observe(crash) < get(d), observe(crash) < ?d,$
```

对每个 $d \in D$。

对于组合系统 $\theta_{\{H\}}(F \| P)$，可以推导出以下递归规范，

```
X_i = 1 + get(d_i) . d_i . Y_i + crash . observe(crash) . print(crash) . 1
Y_i = print(d_i) . X_{i+1} + get(d_{i+1}) . print(d_i) . d_{i+1} . Y_{i+1}
    + crash . print(d_i) . observe(crash) . print(crash) . 1,
```

对每个 $i \in \mathbf{N}$。表达式 $\theta_{\{H\}}(F_i \| P))$ 是 $X_i$ 的解，表达式 $\theta_{\{H\}}(F_{i+1} \| print(d) . P))$ 是 $Y_i$ 的解。

通过假设额外优先级，该规范可以进一步简化：

define

```
$print(e) < get(d), print(e) < ?d,$
```

对每个 $d, e \in D$。这在某种程度上表达：“内部”动作 $get(d)$ 和 $?d$ 的执行速度远快于外部动作 $print(e)$，因此具有优先级。规范变为：

```
X = 1 + get(d_0) . d_0 . Y_0 + crash . observe(crash) . print(crash) . 1
Y_i = get(d_{i+1}) . print(d_i) . ?d_{i+1} . Y_{i+1}
    + crash . print(d_i) . observe(crash) . print(crash) . 1,
```

对每个 $i \in \mathbf{N}$。

将当前理论扩展为包含静默动作和抽象并非简单。考虑以下示例。假设存在原子动作 $a, b, c$，优先级关系为 $\tau \prec c$ 和 $c \prec b$。根据分支定律，表 8.1 中的公理 B，有 $a . \tau . (b . 1 + c . 1) = a . (b . 1 + c . 1)$。但此时 $a.c.1 = \theta(a.(\tau.(b.1 + c.1)) + c.1) = \theta(a.(b.1 + c.1)) = a.b.1,$

这是一个不需要的等式。必须要么要求 $\tau$ 始终具有最大优先级，要么使用比分支双相似更精细的等价概念，即所谓的 *正交* 双相似（Bergstra et al., 2003）。

## 习题

- 11.1.1 证明提议 11.1.1（恒等式）。
- 11.1.2 证明提议 11.1.2（封闭项恒等式）。
- 11.1.3 考虑提议 11.1.1(iv) 的以下推广：\(\theta(x + y + z) = \theta(x) + \theta(y + z) + \theta(y) \theta(z + x) + \theta(z) \theta(x + y).\) 证明该恒等式可从 BSP(A, <-) 推导。
- 11.1.4 验证示例 11.1.3（优先级异常）中提到的优先级操作语义问题。
- 11.1.5 给出示例 11.1.4（中断）中递归规范的推导，并绘制打印机进程 X0 的转换系统。由于 X0 的规范是理论 BSP(A) 签名上的规范，可以应用抽象。考虑 tr(X0)，其中 I = {key(break), ?break, key(start), ?start}。使用 KFAR* 推导 tr(X0) 的规范，并解释你的答案。
- 11.1.6 给出示例 11.1.5（错误处理）中第一个递归规范的推导，并绘制 X0 的转换系统。考虑进程 tr(X0)，其中 I = {?d, get(d) | d \(\in\) D}\{crash, observe(crash)}。推导 tr(X0) 的规范，并解释你的答案。对示例 11.1.5 中的最终递归规范也做同样的处理，考虑 tr(X)。

## 11.2 概率

在第 7.8 节中，不可靠通信信道被指定如下。回顾 $F$ 是信道可能携带的帧集。

\(K = 1 + \sum_{x \in F} \text{sk}(x? \tau x! kr.x. K + \tau kr.! \perp . K).\)

该规范将使用特殊内部动作 $\tau$ 和非确定性选择来建模不确定性，即帧是否会被正确转发（将损坏帧表示为 $\perp$）。在第 9.9 节的验证中，需要公平性概念才能得出结论：最终，消息将被正确转发。

在实践中，故障发生通常有一个界限，例如，已知信道最多有 10% 的时间会失败。基于这样的界限，


在不可靠信道或协议的性能分析中，这成为可能。在这种情况下，用概率选择替代非确定性选择是有利的。本节简要介绍了在过程代数理论中添加概率选择时涉及的一些问题。

假设存在一类二元运算符 \(\boxplus_p\)，称为概率选择运算符，其中参数 \(p\) 是 0 和 1 之间的数，即 \(p \in (0, 1)\)。进程 \(x \boxplus_p y\) 要么是 \(x\)，要么是 \(y\)：以概率 \(p\) 为 \(x\)，以概率 \(1-p\) 为 \(y\)。请注意，与 \(x + y\) 中的选择不同，概率选择是一种不能受环境影响的选择。进程 \(x \boxplus_p y\) 可以通过实验来确定：如果执行大量次数，例如 1000 次，则在大约 900 次中会发现 \(x\)，在大约 100 次中会发现 \(y\)。使用概率选择运算符，故障率为 10% 的不可靠信道的规范可以如下给出：

\(K = 1 + \sum_{x \in F} \sum_{k} sk?x.(kr.x.K \boxplus_p kr!1.K).\)

请注意，概率选择可以用于替代信道中帧转发中的非确定性选择，但不能替代在端口 \(sk\) 接收消息中的选择，这导致了对帧集合 \(F\) 的选择量化。因此，概率选择可以用于替代某些替代组合的用法，但不能替代所有用法。特别是，在数据接收中使用的替代组合，以及在并行组合的展开（表示交错）中使用的替代组合，都不能被替代。因此，在本节中，带有选择运算符的现有进程理论（第 4.4 节的 BSP(A)）被扩展为包含概率选择。

事实证明，在存在概率选择的情况下，BSP(A) 的公理不能完全保留。这是因为，在 \(x + y\) 中，当 \(x\) 具有概率选择的形式时，实际上正在同时进行两个独立的实验，左侧的结果可能与右侧的结果不同。这一点将在下文进一步阐述。

表 11.3 介绍了理论 BSPprb(A)，即带有概率选择的 BSP(A)。BSP(A) 的公理 A3 被两个新公理取代，即公理 AA3 和 AE3。由于公理 A6 蕴含 \(0 + 0 = 0\)，因此可以证明所有闭合 BSP(A)-项的替代组合的幂等性（参见练习）。

由于 BSP(A) 的并非所有公理在 BSPprb(A) 中都被保留，因此从技术上讲，后者不是前者的扩展（如定义 2.2.14 所定义）。然而，它是一个保守的基扩展（参见定义 2.2.19）。

考虑新公理 PRB1-4。PRB1 是概率选择的一种交换律：当 \(x\) 和 \(y\) 的位置互换时，取概率的补数。PRB3，即概率选择的幂等性，是显而易见的，因为实验的结果在每种情况下都是 x，而 PRB4 用于将替代组合分配到概率选择上。最后，考虑结合律 PRB2，这需要一些解释。在 \(x +_p (y +_r z)\) 中，\(x\) 的概率是 \(p\)，\(y\) 的概率是 \((1 - p)r\)，\(z\) 的概率是 \((1 - p)(1 - r)\)。取最后一个概率的补数得到 \(p + r - pr\)，这解释了 PRB2 右侧的第二个数字。对于这个最后的概率 \(p + r - pr\)，\(x\) 应该得到等于 \(p\) 的分数，\(y\) 得到其余部分，这是通过 PRB2 右侧第一个概率的选择得到的，因为 \(p = (p / (p + r - pr))(p + r - pr)\)。

### 表 11.3. 进程理论 BSPprb(A).

| BSPprb(A) | 常量: 0, 1; | 一元: (a...)_{a \in A}; | 二元: - + - . (+_p)_{p \in (0, 1)}: |
|---|---|---|---|
| x, y, z; | | | |
| x + y = y + x | | | A1 |
| (x + y) + z = x + (y + z) | | | A2 |
| a.x + a.x = a.x | | | AA3 |
| 1 + 1 = 1 | | | AE3 |
| x + 0 = x | | | A6 |
| x +_p y = y +_{1-p} x | | | PRB1 |
| x +_p (y +_r z) = (x +_{p/(p+r-pr)} y) +_{p+r-pr} z | | | PRB2 |
| x +_p x = x | | | PRB3 |
| (x +_p y) + z = (x + z) +_p (y + z) | | | PRB4 |

### 示例 11.2.1 (概率选择)

使用 BSPprb(A) 的公理 PRB4，可以进行如下推导：

```
BSPprb(A)|
= (1 + 1/2 0) + (1 + 1/2 0)
= (1 + (1 + 1/2 0)) + 1/2 0 + (1 + 1/2 0)
= ((1 + 1) + 1/2 (1 + 0)) + 1/2 (1 + 1/2 0)
= (1 + 1/2 1) + 1/2 (1 + 1/2 0)
= 1 + 1/2 (1 + 1/2 0)
= 1 + 1/2 3 0
= 1 + 1/3 4 0
```

这个例子表明，替代组合的幂等性对于以概率选择为主运算符的进程不成立。

为了为理论 BSPprb(A) 的闭合项提供迁移系统，需要考虑两种迁移：除了通常的动作迁移外，还需要概率迁移。在项演绎系统的操作规则中，只确定概率迁移的存在；概率的实际值将单独确定。这是因为，在项 \(a.1 \uplus_{1/2} b.1\) 中，到 \(a.1\) 的概率迁移的概率为 1/2，但在项 \(a.1 \uplus_{1/4} c.1\) 中，概率为 1，这在操作规则中难以实现。

闭合 BSPprb(A)-项的集合可以分为两部分：概率项和动态项。概率项是具有概率选择作为主运算符的项，或者是至少有一个子项具有概率选择作为主运算符的替代组合。这些项将仅具有指向动态项的外出概率迁移。所有非概率的闭合项称为动态项：它们可以写成 \(\sum_{i<n} a_i.q_i(+1)\) 的形式，其中 \(n\) 为某个自然数，\(a_i\) 为原子动作，\(q_i\) 为子项，可能还会出现终止常量。动态项没有任何外出概率迁移，只有动作迁移和终止谓词。动态项是满足替代组合幂等性（\(x + x = x\)）的项。

因此，在表 11.4 的操作规则中，定义了一个额外的二元关系 \(\rightsquigarrow\) 表示概率迁移，使得，

- 如果 \(x \rightsquigarrow x'\)，则 \(x\) 是概率项且 \(x'\) 是动态项；
- 如果 \(x\) 是动态项，则 \(x \not\rightsquigarrow\)，即它没有概率迁移。

定义了一个概率分布函数 \(\mu\)，以便为概率迁移分配概率。

### 定义 11.2.2 (概率分布函数)

概率分布函数 \(\mu\) 给出了任意两个闭合 BSPprb(A)-项之间迁移的概率。对于每对闭合 BSPprb(A)-项，其值在闭区间 [0, 1] 中，并由以下子句结构定义。设 \(p \in (0, 1)\)，且 \(q, r, q', r'\) 和 \(s\) 为闭合 BSPprb(A)-项。

- \(\mu(a.q, a.q) = 1\)，
- \(\mu(0, 0) = 1\)，
- \(\mu(1, 1) = 1\)，
- \(\mu(q +_r q', q' +_{r'} r') = \mu(q, q') \cdot \mu(r, r')\)，
- \(\mu(q \uplus_r s, s) = p \cdot \mu(q, s) + (1 - p) \cdot \mu(r, s)\)，以及
- 在所有其他情况下，\(\mu(q, r) = 0\)。

### TDS(BSPprb(A))

常量: 0, 1; 一元: (a...)_{a \in A}; 二元: - + - (\bigoplus_p)_{p \in (0, 1)};
x, x', y, y':

a, x \xrightarrow{a} x \quad 1 \downarrow

\frac{x \rightsquigarrow x' \quad y \rightsquigarrow y'}{x + y \rightsquigarrow x' + y'}

\frac{x \xrightarrow{a} x' \quad y \xrightarrow{a} y'}{x + y \xrightarrow{a} x' + y'}

\frac{x \rightsquigarrow x'}{(x + y) \rightsquigarrow x'} \quad \frac{y \rightsquigarrow y'}{(x + y) \rightsquigarrow y'}

\frac{x \rightsquigarrow x'}{x \bigoplus_p y \rightsquigarrow x'} \quad \frac{y \rightsquigarrow y'}{x \bigoplus_p y \rightsquigarrow y'}

### 表 11.4. BSPprb(A) 的项演绎系统 (其中 a \in A).

该函数可以推广，以通过以下子句给出传递到闭合 BSPprb(A)-项集合 _M_ 的总概率：

\(\mu(q, M) = \sum_{q' \in M} \mu(q, q').\)

可以从操作规则中推导出，对于任意一对闭合 BSPprb(A)-项 _p_、_q_，_p_ \(\rightsquigarrow\) _q_ 当且仅当 \(\mu(p, q) > 0\)。

接下来，(强)双相似性的概念调整如下。

### 定义 11.2.3 (概率双相似性)

设 _B_ 为闭合 BSPprb(A)-项上的等价关系。用 [_p_]_<sub>B</sub>_ 表示项 _p_ 的等价类。那么 _B_ 是一个（概率）双模当且仅当对于所有闭合 BSPprb(A)-项 _p_、_p_\('\)、_q_、_q_\('\)，

- 如果 _B_(_p_, _q_) 且 _p_ \(\rightsquigarrow\) _p_\('\)，则以下情况之一成立：
  - 存在闭合 BSPprb(A)-项 _q_\('\)，使得 _q_ \(\rightsquigarrow\) _q_\('\) 且 _B_(_p_\('\), _q_\('\)) 且 \(\mu(p, [p']_B) = \mu(q, [q']_B)\)，或者
  - _B_(_p_\('\), _q_\('\)) 且 \(\mu(p, [p']_B) = 1\)；
- 如果 _B_(_p_, _q_) 且对于某个动作 _a_，_p_ \(\xrightarrow{a}\) _p_\('\)，则存在闭合 BSPprb(A)-项 _q_\('\)，使得 _q_ \(\xrightarrow{a}\) _q_\('\) 且 _B_(_p_\('\), _q_\('\))；
- 如果 _B_(_p_, _q_) 且 _p_ \(\downarrow\)，则 _q_ \(\downarrow\)。

如果存在一个将闭合 BSPprb(A)-项 _p_、_q_ 联系起来的概率双模，则 _p_、_q_ 是概率双相似的，记作 _p_ \(\rightleftharpoons\) _q_。





前一条定义中的第一个子句需要预设任何概率双模拟都是等价关系。由此产生的对称性意味着，早期双相似性定义中的对称子句在此处并不必要。要了解为何需要以这种方式制定概率双模拟的定义，请考虑表4.6的规则为术语 1 |-> 1/2 0 和 (1 |-> 1/3 (1 + 1)) |-> 1/2 0 生成的转换系统（练习11.2.4）。

现在可以确立，概率双相似性是BSPprb(A)项代数上的同余关系，且BSPprb(A)的公理对于项模型是健全且基完备的。

## 练习

- 11.2.1 证明，对于所有闭BSP(A)项 p，BSPprb(A) ⊢ p + p = p。
- 11.2.2 证明BSPprb(A)是BSP(A)的保守基扩展。
- 11.2.3 论证公平硬币投掷可以由进程 flip.(heads.1 |-> 1/2, tails.1) 建模。绘制由表4.6的操作规则生成的转换系统，并标注涉及的概率值。
- 11.2.4 为术语 1 |-> 1/2 0 和 (1 |-> 1/3 (1 + 1)) |-> 1/2 0 绘制由表4.6的操作规则生成的转换系统，并标注涉及的概率值。论证为什么概率双模拟需要是等价关系。
- 11.2.5 证明对于所有闭BSPprb(A)项 p 和 q，p ~~ q 当且仅当 mu(p, q) > 0。
- 11.2.6 考虑递归方程 X = 1 |-> 1/2 X。现在无法推导出 X = 1，但论证 X 等于 1 的概率为 1。
- 11.2.7 考虑将序列组合加入当前理论的扩展。给出一个例子，表明分配律 A4 ((x + y) . z = x . z + y . z) 一般不成立。论证律 (a . x + y) . z = a . x . z + y . z 是有效的，并表明，利用该律，可以推导出分配律对所有不含 1 求和项的闭 BSPprb(A) 项 p、q 都成立。
- 11.2.8 考虑将并行组合加入当前理论的扩展。合并公理 M 中的变量重复会导致困难。该恒等式仅对动态进程可维持；在交错执行之前必须先解决概率。为并行组合开发操作规则和公理化体系。

## 11.3 移动性

移动进程是在空间中移动，并且在移动过程中可以改变其通信链路的进程。此外，通信端口的名称也可以被通信。接下来介绍一些进程移动性的简单示例。

### 示例 11.3.1（移动缓冲区）

回顾第 7.6 节中具输入端口 i 和输出端口 o 的一位缓冲区的定义：

```
Buf1_{io} = 1 + \sum_{d \in D} i?d.o!d.Buf1_{io}.
```

如果存在一组通信端口 P（与 P ∩ D = ∅），并且若干个这样的一位缓冲区按顺序连接，那么整个系统的终止只能在所有缓冲区都为空时发生。

相反，考虑一种情况：一个空缓冲区且其左邻为满，可以将自身从序列中移除，将其输出端口传递给左邻，然后终止。这可以用以下方程描述，

```
Buf1mob_{io} = i!o.1 + \sum_{d \in D} i?d.Buf1mob_{io}^d \text{ and, for all } d \in D,
Buf1mob_{io}^d = o!d.Buf1mob_{io} + \sum_{p \in P} o?p.Buf1mob_{ip}^d.
```

移动缓冲区 Buf1mob_{io} 当为空时，可以通过其输入端口 i 将其输出端口 o 发送到左侧并终止，或者可以通过其输入端口 i 从左侧接收输入并变为满。当其为满且包含数据 d 时，它可以通过端口 o 以正常方式将其内容发送到右侧，或者通过其原始输出端口 o 从右侧接收一个新输出端口 p；然后它将其输出端口更改为 p，同时保持满并维持原始数据 d。

练习 11.3.1 要求进行一些计算。

### 示例 11.3.2（通信网络中的汽车）

考虑一辆在通信网络中移动的汽车，该网络由若干基站 Station_n（n ∈ N）组成。每个基站有一个可连接汽车的端口 no 和一个连接控制进程的端口 ni。汽车从基站接收消息 m ∈ M，并发送带有其位置 ℓ ∈ L 的消息。基站将此信息转发给控制进程，控制进程获取位置信息，并基于此决定是否应进行切换。假设 \overline{\ell} 表示给定位置 ℓ 最近的基站。

图 11.1 可视化了两个基站（n = 1, 2）的情况。最初，汽车连接到基站 Station_1，其位置 ℓ 以该基站为最近站点，\overline{\ell} = 1。汽车进程表示为 Car_{\ell, 1}。

下标表示位置和汽车连接的基站 ID。描述汽车移动及其伴随网络管理的进程，始于控制进程在端口 o 上输入一条消息，该消息将控制进程与环境同步。控制进程表示为 Control_1，下标表示汽车当前连接的基站。通过 o 接收到的消息通过基站 1 转发给汽车，汽车发送回复及其当前位置 l'。如果位置与当前连接匹配，则保持该连接；否则，控制将通过沿基站 1 发送新基站编号来切换。整个系统由项给出

```
\partial_H(Car_{\ell,1} \parallel Station_1 \parallel Station_2 \parallel Control_1),
```

其中 \(\bar{\ell} = 1\) 且端口 1o、2o、1i、2i 上的所有发送和接收均通过 H 封装。并行组合中的进程指定如下，其中未指定当汽车接收消息时如何生成响应并确定新位置。令 \(m' \in M, n' \in N\)。对于所有 \(n \in N\)，

```
Control_n = \sum_{m \in M} o?nm!m. \sum_{m' \in M, l \in L} n!i(m, \ell).o!(m, \bar{\ell}).
((\bar{\ell} = n) :=: Control_n
+ (\bar{\ell} \neq n) :=: n!i\bar{\ell}.Control_{\bar{\ell}}
),
Car_{\ell, n} = \sum_{m \in M} no?m.no!(m', \ell'). Car_{\ell', n} + \sum_{n' \in N} no?n'. Car_{\ell', n'},
Station_n = \sum_{m \in M} n!m?no.m. \sum_{m' \in M, \ell \in L} no?(\bar{m}', \ell'). n!in(m', \ell'). Station_n
+ \sum_{n' \in N} n!in?no?n'. Station_n.
```

这些方程使用第 10.2 节的守护命令。当某些求和运算符不被视为缩写时，必须使用第 10.6 节的理论，涉及绑定变量的选择量化算子。(Milner, 1999; Sangiorgi & Walker, 2001) 的 τ-演算深入处理移动性，具有更多变量绑定算子。有兴趣的读者请参阅这些出版物。下面的练习 11.3.2 要求进行显示切换的计算。

## 练习

- 11.3.1 考虑示例 11.3.1（移动缓冲区）中的缓冲区。计算系统 \(\partial_H(Buf1mob_H \| Buf1mob_L)\) 的行为，其中 \(H\) 使得端口 \(l\) 上的所有发送和接收均被封装。
- 11.3.2 考虑示例 11.3.2（通信网络中的汽车）中的汽车。在系统 \(\partial_H(Car_{\ell,1} \| Station_1 \| Station_2 \| Control_1)\) 中，端口 1o、2o、1i、2i 上的所有发送和接收均通过 H 封装。假设 \(\overline{\ell} = 1\) 和 \(\overline{\ell} = 2\)。计算若干步骤，直到切换完成。

## 11.4 并行组合再探

本节更深入地探讨并行组合及其一些变体。迄今所考虑的并行组合具有异步协作（进程可以独立执行动作）和同步通信（进程间交互通过同步实现）。此外，通信是对称的：发送者和接收者之间没有基本区别。（仅在建模值传递时，例如第 7.6 节、图 7.3 中的通信缓冲区，才涉及非对称性。）本节简要考虑其他机制。首先，考虑异步通信。当进程可以输出消息而无需等待与接收进程同步时，就会发生这种形式的通信。这可以通过在中间放置一个通道进程来建模（如第 7.8 节交替位协议的描述），也可以直接使用第 10.5 节的状态算子来完成。在后一种情况下，消息的集合或序列



已发送但尚未接收的消息，保存在状态算子的状态中。请注意，可以通过将未完成消息视为序列（类似队列的通道）或视为集合（类似包的通道）来做出区别。对于每个通信通道 c，可以使用一组单独的状态算子 \(\lambda^c\)。

另一种选择是考虑同步协作。在这种情况下，并行组件以同步锁步方式推进，例如在集成电路中。可以说，在这种情况下，并行组合归约为通信合并，且所有左合并项归约为 0。但是，此时通信（或实际上同步）应针对所有原子动作对进行定义，并保持其标识。因此，这些是一种多动作，即原子动作的包。

接下来，考虑通信的非对称变体。标准通信函数 \(\gamma_S\) 是对称的，如果要强制执行通信，则发送和接收动作都会被封装。发送动作可以被替换为 put 动作，当发送进程在端口上输出消息时，无论接收方是否能够接收。不过，put 动作与接收动作同步以产生通信动作，但只有接收动作被封装，且 put 动作的优先级低于通信动作。因此，使用第 11.1.1 节的优先级算子。

相反的情况，即将接收动作替换为 get 动作，有些类似。除了参数化为数据元素的端口上的 get 动作外，还需要一个带有错误参数的 get 动作，以防没有提供发送动作。Get 动作与发送动作同步以产生通信动作，且所有常规 get 动作和所有发送动作都被封装。错误 get 动作的优先级低于通信动作。

## 练习

- 11.4.1 通过给出涉及的原子动作，并指定状态算子的动作函数和效果函数，研究通过状态算子实现异步通信的情况。

- 11.4.2 定义一个基于理论 BSP(A) 之上的同步协作的并行组合算子。考虑多动作的向量表示法可能会有所帮助。阐述一个公理化系统和操作规则。

- 11.4.3 研究非对称通信的情况。是否可以将 put 机制推广为广播机制，涉及多个接收方？

## 11.5 书目注释

第 11.1 节基于 (Baeten et al., 1986)，但公理化来源于 (Aceto et al., 1994)。有关优先级的更多内容，请参见 (Cleaveland et al., 2001)。有关正交双相似性，请参见 (Bergstra et al., 2003)。第 11.2 节基于 (Andova, 2002)。此处介绍的操作语义是新的，并且不会产生一个严格交替的模型，其中概率转换和动作转换始终交替进行。关于概率进程的双模拟概念的第一个定义可以在 (Larsen & Skou, 1991) 中找到，该文表明需要概率双模拟关系是等价关系的要求。有关概率的更多内容，请参见 (Jonsson et al., 2001) 和 (Markovski, 2008)。

关于移动性的部分使用了取自 (Milner, 1999) 的两个示例。本节简要描述了一种移动性机制。关于移动性的更多内容可以在 π-演算中找到，例如参见 (Milner, 1999; Sangiorgi & Walker, 2001)。

关于异步通信的背景材料可以在 (Baeten & Weijland, 1990) 中找到，而该文又基于 (Bergstra et al., 1985)。有关同步协作，请参见 (Weijland, 1989)，部分基于 (Bergstra & Klop, 1984a)。有关具有同步协作的 CCS 版本，请参见 (Milner, 1983)。最后，关于非对称通信，最佳参考文献是 (Baeten & Weijland, 1990)。

# 12 语义

迄今，强双相似性及其多种变体已被选为进程的语义等价。本章再次审视语义域。在第 3 章中，介绍了转换系统空间的域，并介绍了语言等价和强双相似性等价关系。双相似性被选为首选的等价概念，因为它允许区分具有不同选择时刻、不同分支结构的进程。本章讨论其他等价，以及相对于这些其他等价是基完全的公理系统。讨论大部分限于进程理论 BSP(A)。静默动作 \(\tau\) 的加入导致许多有趣的观察，并大幅增加复杂性。为了专注于几个关键问题，此处不考虑此扩展。

## 12.1 双相似性和迹语义

第 4.4 节中的定理 4.4.7（BSP(A) 的健全性）和 4.4.12（BSP(A) 的基完全性）在此重复，以开始讨论。

**定理 12.1.1（健全性和基完全性）** 理论 BSP(A) 是标准项模型 P(BSP(A))/\leftrightarrow 的健全且基完全的公理化，即，对于任何闭合 BSP(A)-项 p 和 q，BSP(A) |- p = q 当且仅当 P(BSP(A))/\leftrightarrow |= p = q。

本章还打算陈述并证明其他语义等价概念的类似结果。首先，考虑定义 3.1.7（运行，语言等价）中引入的语言等价概念。当且仅当两个转换系统具有相同的完整执行集（在所引用的定义中称为运行）时，该等价识别这两个转换系统。因此，任何不成功终止的执行都被忽略；特别是，进程 \(a.0\) 和 \(b.0\) 被识别为相同，因为两者都具有空的运行集。本章仅考虑能够区分能够执行 \(b\)-步骤的进程的进程等价。语言等价不满足此限制。但是，可以调整该概念，以便也考虑不成功终止的运行。

### 定义 12.1.2（迹和迹等价）

设 \(S\) 是标签集 \(L\) 上的转换系统空间的状态集 \(S\) 中的一个状态。序列 \(\sigma \in L^*\) 是 \(s\) 的迹，当且仅当存在状态 \(t \in S\) 使得 \(s \xrightarrow{\sigma}^* t\)（如定义 3.1.3（可达性）中定义）。序列 \(\sigma \downarrow\)（其中 \(\sigma \in L^*\)）是 \(s\) 的 *接受迹*，当且仅当存在状态 \(t \in S\) 使得 \(s \xrightarrow{\sigma}^* t\) 且 \(t \downarrow\)。状态的迹集是其迹和接受迹的集合。转换系统的迹集是其初始状态的迹集。当且仅当两个转换系统具有相同的迹集时，它们 *迹等价*。

请注意，转换系统的迹集 \(Z\) 具有以下属性。

\(\sigma \rho \in Z \Rightarrow \sigma \in Z.\)

据说集合 \(Z\) 是 *前缀闭合* 的。此外，请注意，转换系统的迹集是非空的（因为它至少总是将空序列作为一个元素）。

可以证明，参见练习 12.1.7，\(\mathsf{BSP}(A)\) 是模组迹等价的转换系统代数 \(\mathsf{P}(\mathsf{BSP}(A))（定义 4.4.2（项代数））所得项模型的健全公理化。有趣的是，还可以考虑非空前缀闭合迹集的集合，而不依赖于任何特定的转换系统空间。如果 \(\mathbb{T}(A)\) 是给定某个作为标签的动作集 \(A\) 的非空前缀闭合迹集的集合，那么 \(Z \in \mathbb{T}(A)\) 由动作序列组成，可能以 \(\downarrow\) 结尾，使得 \(Z\) 中每个序列的每个前缀也在 \(Z\) 中。与之前一致，\(\epsilon\) 表示空迹。由于每个迹集都是非空且前缀闭合的，\(\epsilon \in Z\) 始终成立。可以通过定义从 \(\mathsf{BSP}(A)\) 的签名到 \(\mathbb{T}(A)\) 的解释 \(tr\)，将 \(\mathbb{T}(A)\) 转换为 \(\mathsf{BSP}(A)\) 的一个模型。

### 定义 12.1.3（闭合 BSP(A)-项的迹集）

函数 \(tr\) 提供了从 \(\mathsf{BSP}(A)\) 的签名上的闭合项到非空前缀闭合迹集集合 \(\mathbb{T}(A)\) 的解释。

- (i) \(\mathit{tr}(0) = \{\epsilon\}\);
- (ii) \(\mathit{tr}(1) = \{\epsilon, \downarrow\}\);



- (iii) \(tr(a.p) = \{\epsilon\} \cup \{a\sigma \mid \sigma \in tr(p)\}\)，对所有动作 \(a \in A\) 和闭BSP(A)-项 \(p\)；
- (iv) \(tr(p + q) = tr(p) \cup tr(q)\)，对所有闭BSP(A)-项 \(p, q\)。

有了这种解释，非空前缀闭迹集 T(A) 构成 BSP(A) 的一个模型，即，对于任何闭BSP(A)-项 p 和 q，BSP(A) \(\vdash p = q\) 蕴含 \(tr(p) = tr(q)\)。

然而，理论 BSP(A) 不是该模型的地完全公理化。请考虑表 12.1 中的额外公理。该公理称为迹公理。理论 BSP\(_{tr}\)(A) 也被称为迹的基本等式理论，或简称迹理论。

| | |
|---|---|
| BSP\(_{tr}\)(A) | |
| BSP(A); | |
| - | |
| x, y; | |
| \(a.(x + y) = a.x + a.y\) | TR |

表 12.1. 进程理论 BSP\(_{tr}\)(A)（其中 \(\sigma \in A\)）。

## **定理 12.1.4（迹理论的可靠性与地完全性）** 等式理论 BSP\(_{tr}\)(A) 是模型 \(\mathbb{T}(A)\) 的可靠且地完全的公理化，即，对于任何闭BSP(A)-项 p 和 q，BSP\(_{tr}\)(A) \(\vdash p = q\) 当且仅当 \(tr(p) = tr(q)\)。

证明 首先，考虑可靠性。表 4.1 中公理 A1–3 的有效性直接从上述定义 12.1.3 中将替代组合解释为集合并集得出。公理 A6 成立，因为每个非空前缀闭迹集都包含空迹。最后，考虑公理 TR。那么，对于所有动作 \(a \in A\) 和闭BSP(A)-项 p 和 q，\(tr(a.(p + q)) = \{\epsilon\} \cup \{a\sigma \mid \sigma \in tr(p + q)\} = \{\epsilon\} \cup \{a\sigma \mid \sigma \in tr(p) \cup tr(q)\} = \{\epsilon\} \cup \{a\sigma \mid \sigma \in tr(p)\} \cup \{a\sigma \mid \sigma \in tr(q)\} = tr(a.p) \cup tr(a.q) = tr(a.p + a.q)\)。这证明了可靠性。其次，地完全性证明的大纲如下。考虑两个具有相同迹集的闭BSP(A)-项 p 和 q。使用公理 TR 和 A2，可以删除 p 和 q 中的所有括号。接下来，根据 A3，可以删除所有重复出现的加数。这样，就得到了正范式 \(p'\) 和 \(q'\)，其迹集可以立即读出。因此，p 和 \(q'\) 除了加数的顺序外是相同的。这意味着可以使用公理 A1 证明它们相等。

因此，得到了 BSP(A) 的一个非常简单的模型。然而，该模型不适合描述死锁行为，因为带有死锁的项总是与没有死锁可能性的项被识别：在 BSP\(_\mu\)(A) 中，可以进行如下推导：

a.1 = a.(1 + 0) = a.1 + a.0.

换句话说，迹语义不保留死锁行为，因此在进程的死锁行为相关的应用中不能使用迹语义。出于这个原因，提出了其他语义，它们识别的进程比双模拟语义多，但比迹语义少，从而可以建模死锁行为。在下一节中，将考虑其中一些语义。

目前，请注意，死锁信息也可以显式地添加到迹中，例如，通过标记哪些迹是死锁迹。在转换系统空间中，这一概念可以定义如下：如果 s 是标签集合 L 上的转换系统空间的状态集合 S 中的一个状态，那么 \(\sigma \in L^*\) 是 s 的死锁迹当且仅当存在一个状态 \(t \in S\)，使得 \(s \xrightarrow{\sigma} t\) 且 t 是死锁状态（即，没有外出转换且没有成功终止选项的状态，如定义 3.1.14（死锁）中所定义）。s 的已完成迹集是其迹、接受迹和死锁迹的集合。已完成迹集允许比迹语义更精细的等价概念，即所谓的已完成迹语义：两个转换系统等价当且仅当它们具有相同的迹、相同的接受迹和相同的死锁迹。第 12.3 节将更详细地考虑已完成迹等价。

## 练习

- 12.1.1 考虑带递归的迹理论扩展。给出以下递归定义进程的迹集：
- (a) X = a.X 的解；
- (b) X = a.X + 1 的解。

- 12.1.2 由闭BSP(A)-项 p 定义的进程是确定的，当且仅当对于由标准项模型的操作规则生成的 p 的转换系统的所有状态 q，对于任何动作 a 和状态 s 和 t，\(q \xrightarrow{a} s\) 和 \(q \xrightarrow{a} t\) 蕴含 s = t。证明对于确定进程，如定义 3.1.14 所定义的死锁行为可以从迹集中推导出来。

- 12.1.3 证明已完成迹等价保留转换系统的死锁行为，如定义 3.1.14（死锁）中所定义。

- 12.1.4 证明已完成迹等价是闭BSP(A)-项上的一个合格关系。研究一个可靠且地完全的公理化。

- 12.1.5 将定义 12.1.3 中闭BSP(A)-项的解释 tr 扩展到迹集上的顺序组合。考虑额外公理 x · (y + z) = x · y + x · z。证明表 6.1 中理论 TSP(A) 与该额外公理和迹公理 TR 的扩展导致迹集模型 T(A) 的可靠且地完全的公理化。

- 12.1.6 将定义 12.1.3 中闭BSP(A)-项的解释扩展到迹集上的并行组合。基于表 7.1 中的进程理论 BCP(A, γ) 发展 T(A) 的可靠且地完全的公理化。请注意，对于迹集，等式 (x + y)||z = x||z + y||z 成立。你能开发一个不使用辅助左合并和通信合并算子的替代可靠且地完全的公理化吗？

- 12.1.7 证明迹理论 BSPρ(A) 是模迹等价下项代数 P(BSP(A)) 的可靠且地完全的公理化，即，对于任何闭BSP(A)-项 p 和 q，BSPρ(A) ⊢ p = q 当且仅当它们的迹集相等。

- 12.1.8 考虑迹语义中的静默动作 τ。是否应该能够区分 τ.1 和 1？

## 12.2 失败与就绪语义

结果表明，标准迹语义不保留死锁行为。已完成迹等价通过向迹添加死锁信息来保留死锁行为。本节定义了另一种语义，即失败语义，它也向进程的迹集添加关于死锁行为的额外信息，因此也保留死锁行为。在定义失败语义的过程中，还考虑了一个变体，称为就绪语义。就绪语义和失败语义都用于并发理论。同样，出发点是一个转换系统空间，但也考虑了一种更直接的表示。

### **定义 12.2.1（就绪对，失败对）** 让 s 是标签集合 L 上的转换系统空间的状态集合 S 中的一个状态。让 σ ∈ L* 是从 s 到状态 t ∈ S 的一个迹。让 menu(t) ⊆ L ∪ \{\downarrow\} 是 t 的菜单，即其外出转换的集合，如果 t 有终止选项则包括 ↓。对 (σ, menu(t)) 称为 s 的就绪对，对于每个 X ⊆ (L ∪ \{\downarrow\}) \ menu(t)，对 \([\sigma, X]\) 称为 s 的失败对。因此，对于就绪对第二个参数的补集的每个子集，都有一个失败对。

s 的就绪集是 s 的所有就绪对的集合；s 的失败集是 s 的所有失败对的集合。两个转换系统 s 和 t 是就绪等价的，当且仅当它们具有相同的就绪集，是失败等价的，当且仅当它们具有相同的失败集。

### **示例 12.2.2（就绪与失败等价）** 考虑由 BSP(A) 的项推导系统生成的转换系统空间。1 的就绪集是 \(\{(\epsilon, \{\downarrow\})\}\)，其失败集是 \(\{(\epsilon, X) | X \subseteq A\} \subseteq A\)。0 的就绪集是 \(\{(\epsilon, \emptyset)\}\)，其失败集是 \(\{(\epsilon, X) | X \subseteq A \cup \{\downarrow\}\}\)。两个项 a.1 和 a.1 + a.0 由就绪对 \((a, \emptyset)\) 和失败对 \([a, X]\)（其中 \(\downarrow \in X\)）区分开来。因此，可以看出在就绪和失败语义中，死锁行为被记录下来。

### **命题 12.2.3（合格性）** 就绪等价和失败等价是 BSP(A) 的转换系统代数（定义 4.4.2（项代数））上的合格关系。

证明 参见练习 12.2.3。

### **定理 12.2.4（语义关系）** 让 s 和 t 是某个给定转换系统空间中的两个转换系统，该空间至少包含标准项模型中由闭BSP(A)-项诱导的所有转换系统，且 A 至少包含两个动作。

- (i) 如果 \(s \leq t\)，那么 s 和 t 是就绪等价的，但反之不成立；
- (ii) 如果 s 和 t 是就绪等价的，那么它们是失败等价的，但反之不成立；
- (iii) 如果 s 和 t 是失败等价的，那么它们是（已完成-）迹等价的，但反之不成立。

证明 参见练习 12.2.4。以下是反例，表明逆命题不成立：

- (i) a.b.1 + a.(b.0 + 1) 和 a.b.0 + a.(b.1 + 1)；
- (ii) a.b.0 + a.1 和 a.b.0 + a.1 + a.(b.0 + 1)；
- (iii) a.b.0 + a.a.0 和 a.(b.0 + a.0)。

根据定理 12.2.4 的第一部分，由 BSP(A) 的转换系统代数模就绪等价生成的项模型成为一个模型



of BSP(A)的。但是，还可以证明更多。考虑表12.2中的理论，它通过添加一个称为就绪公理（Ready Axiom）的额外公理来扩展BSP(A)。

| 属性 | 值 |
|------|-----|
| 理论 | BSP_rc(A) |
| 基础 | BSP(A) |
| 变量 | x, y, t, u, v |
| 公理 | a.(b.x + u) + a.(b.y + v) = a.(b.x + b.y + u) + a.(b.x + b.y + v) RE |

表12.2. 进程理论 BSP_rc(A)（其中 a, b ∈ A）。

## 定理 12.2.5（就绪理论的健全性与基础完备性）

理论 BSP_rc(A) 是关于就绪等价下的项代数 P(BSP(A)) 的健全且基础完备的公理化，即，对于任何闭合的 BSP(A)-项 p 和 q，BSP_rc(A) ⊢ p = q 当且仅当它们的就绪集相等。

证明 参见练习 12.2.5。

此外，由 BSP(A) 的项推导系统在失败等价下生成的项模型也是 BSP(A) 的一个模型。但同样，还可以证明更多。考虑表12.3中的额外公理，称为失败公理（Failures Axiom）。将此公理添加到就绪理论 BSP_rc(A) 中，得到失败等价的健全且基础完备的公理化。

| 属性 | 值 |
|------|-----|
| 理论 | BSP_fa(A) |
| 基础 | BSP(A) |
| 变量 | x, y, z |
| 公理 | a.x + a.(y + z) = a.x + a.(x + y) + a.(y + z) FA |

表12.3. 进程理论 BSP_fa(A)（其中 a ∈ A）。

## 定理 12.2.6（失败理论的健全性与基础完备性）

理论 BSP_fa(A) 是关于失败等价下的项代数 P(BSP(A)) 的健全且基础完备的公理化，即，对于任何闭合的 BSP(A)-项 p 和 q，BSP_fa(A) ⊢ p = q 当且仅当它们的失败集相等。

迄今为止，就绪等价和失败等价已在转换系统空间上进行了考虑。然而，也可以直接考虑这些概念，而不依赖于转换系统。为了结束本节，介绍了就绪等价所需的定义。

## 定义 12.2.7（就绪语义）

就绪集 R 是一组对 \((\sigma, X)\)，其中 \(\sigma \in A^*\) 且 \(X \subseteq A \cup \{\downarrow\}\)，满足以下条件。

- (i) 集合 R 恰有一个就绪对 \((\epsilon, X)\)，其第一个分量为空序列。集合 X 是 R 的菜单，以下记作 \(menu(R)\)。
- (ii) 对于每个 \(a \in A\)，存在集合 X 使得 \((\sigma a, X) \in R\) 当且仅当存在集合 Y 使得 \((\sigma, Y \cup \{a\}) \in R\)。

通过提供以下解释，就绪集的集合可以转化为 BSP_r(A) 的一个模型，参见练习 12.2.7：

- (i) 0 的就绪集是 \(\{(\epsilon, \emptyset)\}\)；
- (ii) 1 的就绪集是 \(\{(\epsilon, \{\downarrow\})\}\)；
- (iii) 如果 R 是就绪集，那么对于任何 \(a \in A\)，\(a.R\) 是就绪集 \(\{(\epsilon, \{a\})\} \cup \{(a\sigma, X) \mid (\sigma, X) \in R\}\)；
- (iv) 如果 R、S 是就绪集，那么 \(R + S\) 是就绪集 \(\{(\epsilon, menu(R) \cup menu(S))\} \cup (R \setminus \{(\epsilon, menu(R))\} \cup (S \setminus \{(\epsilon, menu(S))\})\)。

失败语义在本章考虑的不同等价概念中占有特殊地位。它是在仍然保持死锁行为的同时识别最多进程的语义，并允许定义并行组合算子（如进程代数 CSP（Bergstra 等人，1987）中所用）。然而，如下一节所示，优先算子（参见第 11.1 节）无法在失败语义中定义。

## 练习

### 12.2.1 确定以下项的转换系统的失败集和就绪集：

- (a) \(a.1 + a.0\);
- (b) \(a.b.1 + a.1\);
- (c) \(a.(b.0 + c.0)\);
- (d) \(a.(b.1 + c.1)\);
- (e) \(a.b.0 + a.b.0\);
- (f) \(a.b.0 + a.b.0 + a.(b.0 + c.0)\)。

### 12.2.2 证明表12.2的就绪公理蕴含恒等式 a.b.x + a.b.y = a.(b.x + b.y) 可推导，适用于任意项 x 和 y 以及动作 a 和 b。因此，失败语义和就绪语义允许减少非确定性。

### 12.2.3 证明命题 12.2.3（一致性）。

### 12.2.4 完成定理 12.2.4（语义关系）的证明。证明如果 A 只包含一个动作，则属性 (i) 和 (ii) 仍然有效，但 (iii) 则不再有效。

### 12.2.5 证明定理 12.2.5（就绪理论的健全性与基础完备性）。

### 12.2.6 证明定理 12.2.6（失败理论的健全性与基础完备性）。

### 12.2.7 证明定义 12.2.7（就绪语义）中定义的就绪集的集合是理论 BSP_rc(A) 的一个模型。

### 12.2.8 给出理论 BSP_f(A) 的一个失败模型的显式表示，类似于定义 12.2.7（就绪语义）中的表示。

### 12.2.9 证明失败语义保持转换系统的死锁行为，如定义 3.1.14（死锁）中所定义。

### 12.2.10 回顾定义 12.2.1（就绪对，失败对）。对于标签 L 的转换系统空间中的任意状态 s、轨迹 σ ∈ L* 和集合 X ⊆ (L ∪ { }), 定义 σ after a MUST X 当且仅当每当 s ->* t 时，menu(t) ∩ X ≠ ∅。证明状态 s 与状态 t 失败等价当且仅当对于所有 σ、X 都有 s after σ MUST X ⇔ t after σ MUST X。

### 12.2.11 如果对 (σ, X) 是状态 s 的失败对且集合 X 是单例，则称为状态 s 在转换系统空间中的单例失败对。两个状态是单例失败等价的当且仅当它们具有相同的单例失败对集合。找出两个单例失败等价但不失败等价的进程。找出两个单例失败等价但不轨迹完备等价的进程，以及两个已完成轨迹等价但不单例失败等价的进程。还要证明，在单例失败语义中无法以有意义的方式定义进程的顺序组合。

## 12.3 线性时间-分支时间格

轨迹语义抽象了关于进程分支结构的所有信息，所有选择时刻都被隐藏。另一方面，双模拟语义保留了关于分支结构的所有信息。因此，轨迹语式被称为线性时间语义，而双模拟语义被称为分支时间语义。这些语义处于所谓的线性时间-分支时间谱的两端。本节概述了可以在转换系统空间基础上定义的其他语义。在考虑语义区分的进程数量时，本节讨论的所有语义都介于轨迹语义（它识别最多数量的转换系统，从而区分最少数量的进程）和双模拟语义（它区分最多数量的进程）之间。所有讨论的语义在某种程度上都抽象了分支结构。为了结束本节，介绍了所谓的*语义格*，以概述不同语义之间的关系。

首先需要注意的是，前一节介绍的就绪语义和失败语义不允许定义第 11.1 节的优先算子。

### 命题 12.3.1（失败语义和就绪语义中的优先级）

优先算子 $\theta$ 无法以有意义的方式添加到失败语义或就绪语义中。

证明 假设 $A$ 包含原子动作 $a, b, c, d, e, f$，其优先级为 $f < b < d$。考虑进程表达式 $p = a.(b.c.0 + d.0) + a.(b.e.0 + f.0)$ 和 $q = a.(b.e.0 + d.0) + a.(b.c.0 + f.0)$。那么，$p$ 和 $q$ 诱导的转换系统是就绪等价的，因此根据定理 12.2.4（语义关系），它们也是失败等价的。然而，第 11.1 节的理论 $\text{BSP}\theta(A, \prec)$ 允许推导出直观预期的结果 $\theta(p) = a.d.0 + a.b.e.0$ 和 $\theta(q) = a.d.0 + a.b.c.0$。由于 $\text{BSP}\theta(A, \prec)$ 的公理关于双模拟等价是健全的，根据定理 12.2.4（语义关系），预期 $\theta(p)$ 和 $\theta(q)$ 是就绪和失败等价的。然而，$\theta(p)$ 和 $\theta(q)$ 甚至没有相同的轨迹集，根据定理 12.2.4 这表明 $\theta(p)$ 和 $\theta(q)$ 不能是就绪或失败等价。

接下来要定义的就绪-轨迹等价和失败-轨迹等价的语义概念，确实允许定义优先算子，如练习 12.3.1 所示。

### 定义 12.3.2（就绪-轨迹等价和失败-轨迹等价）

设 $s$ 是标签集合 $L$ 的转换系统空间中状态集合 $S$ 的一个状态。$s$ 的一个*就绪轨迹*是 $s$ 的一个轨迹 $\sigma \in L^*$，连同对于每个状态 $t$ 这样的



$\sigma$ 经过时，菜单 $menu(t) \subseteq L \cup \{\downarrow\}$，如定义 12.2.1（就绪对，失败对）中所定义。失败轨迹是 s 的一个轨迹 $\sigma \in L^*$，连同 $\sigma$ 经过的每个状态 $t$ 的一个集合 $X \subseteq L \cup \{\downarrow\}$，该集合与菜单不相交，即 $X \cap menu(t) = \emptyset$。因此，在轨迹中遍历的每个状态都分别给出了菜单或一个失败。

s 的就绪轨迹集是 s 的所有就绪轨迹的集合；s 的失败轨迹集是 s 的所有失败轨迹的集合。两个迁移系统 s 和 t 是就绪轨迹等价的，当且仅当它们具有相同的就绪轨迹集，是失败轨迹等价的，当且仅当它们具有相同的失败轨迹集。

接下来，考虑基于模拟概念的概念：模拟是单向双模拟，进程是模拟等价的，当且仅当存在两个模拟，在两个进程之间来回进行。

### 定义 12.3.3（模拟）

考虑一个具有状态集合 S 的迁移系统空间。S 上的二元关系 R 是模拟关系，当且仅当，对于任何两个状态 $s, t \in S$，若 $(s, t) \in R$，则以下转移条件成立：

- (i) 当 $s \xrightarrow{a} s'$ 对于某个标签 a 和状态 $s'$ 时，存在一个状态 $t'$，使得 $t \xrightarrow{a} t'$ 且 $(s', t') \in R$；
- (ii) 当 $s \downarrow$ 时，则 $t \downarrow$。

两个迁移系统 $s, t \in S$ 是模拟等价的，当且仅当存在一个模拟关系 R 使得 $(s, t) \in R$，并且还存在一个模拟关系 $R'$ 使得 $(t, s) \in R'$。

与双模拟相等的重要区别在于，两个方向可以使用不同的模拟关系。举个例子，进程 $a.(b.1 + 1)$ 和 $a.(b.1 + 1) + a.1$ 是模拟等价的，但不是双模拟相等的。

最后，考虑模拟等价的两个额外扩展。

### 定义 12.3.4（完成模拟，就绪模拟）

考虑一个在标签 L 上具有状态集合 S 的迁移系统空间。S 上的二元关系 R 是完成模拟关系，当且仅当它是模拟关系，并且，此外，对于任何两个状态 $s, t \in S$，若 $(s, t) \in R$，则 s 是死锁状态当且仅当 t 是死锁状态。S 上的二元关系 R 是就绪模拟关系，当且仅当它是模拟关系，并且，此外，对于任何两个状态 $s, t \in S$，若 $(s, t) \in R$，则 $menu(s) = menu(t)$。

两个迁移系统 $s, t \in S$ 是完成模拟等价的，当且仅当存在一个完成模拟关系 R 使得 $(s, t) \in R$，并且还存在一个完成模拟关系 $R'$ 使得 $(t, s) \in R'$。迁移系统 \(s, t \in S\) 是就绪模拟等价的，当且仅当存在一个就绪模拟关系 \(R\) 使得 \((s, t) \in R\)，并且还存在一个就绪模拟关系 \(R'\) 使得 \((t, s) \in R'\)。

总共定义了十个语义概念。所有概念都在由 BSP(A) 的项代数诱导的迁移系统空间上定义了不同的语义等价关系。它们的关系如图 12.1 所示。

![](img/619ff34883e27f18a1edbc94b2635249_421_0.png)

图 12.1. 语义格。

每当图 12.1 中存在从一个语义概念到另一个语义概念的箭头序列时，这意味着在前一概念下等价的任何迁移系统对在后一概念下也等价（但反之不成立）。当不存在这样的箭头路径时，这些概念是独立的；存在一对迁移系统，在一个概念下相关但在另一个概念下不相关；反之亦然。

迄今尚未公理化的新语义概念的基完全公理化所需的公理在表 12.4 中给出。最后两个公理是条件公理，条件表达两个进程的菜单相同。为此，使用理论 (BSP + PR)(A) 签名上的第一投影 \(\pi_1\)；即，\(\pi_1(x) = \pi_1(y)\) 用于表达 x 的菜单（x 的初始步骤集合）等于 y 的菜单。

| | |
|---|---|
| \(x, y, z, u, v:\) | |
| \(a.(x + y) = a.(x + y) + a.y\) | S |
| \(a.(b.x + u) + a.(c.y + v) = a.(b.x + c.y + u + v)\) | CT1 |
| \(a.(b.x + u) + a.1 = a.(b.x + u + 1)\) | CT2 |
| \(a.(x + b.y + z) = a.(x + b.y + z) + a.(b.y + z)\) | CS1 |
| \(a.(x + 1) = a.(x + 1) + a.1\) | CS2 |
| \(a.x + a.y = a.x + a.(x + y) + a.y\) | FT |
| \(\pi_1(x) = \pi_1(y) \Rightarrow a.x + a.y = a.(x + y)\) | RT |
| \(\pi_1(x) = \pi_1(y) \Rightarrow a.(x + y) = a.(x + y) + a.y\) | RS |

表 12.4. 语义格中等价关系公理化所需的公理（假设 (BSP + PR)(A) 的签名，其中 \(a, b, c \in A\)）。

## 定理 12.3.5（健全性，基完全性）

- (i) 理论 (BSP + S)(A) 是 BSP(A) 项代数模拟等价下的健全且基完全的公理化，即，对于任何闭合的 BSP(A)-项 p 和 q，(BSP + S)(A) \(\vdash p = q\) 当且仅当 p 和 q 是模拟等价的。

- (ii) 理论 (BSP + CT1,2)(A) 是 BSP(A) 项代数完成轨迹等价下的健全且基完全的公理化，即，对于任何闭合的 BSP(A)-项 p 和 q，(BSP + CT1,2)(A) \(\vdash p = q\) 当且仅当 p 和 q 具有相同的完成轨迹集。

- (iii) 理论 (BSP + CS1,2)(A) 是 BSP(A) 项代数完成模拟等价下的健全且基完全的公理化，即，对于任何闭合的 BSP(A)-项 p 和 q，(BSP + CS1,2)(A) \(\vdash p = q\) 当且仅当 p 和 q 是完成模拟等价的。

- (iv) 理论 (BSP + PR + RT + FT)(A) 是 (BSP + PR)(A) 项代数失败轨迹等价下的健全且基完全的公理化，即，对于任何闭合的 (BSP + PR)(A)-项 p 和 q，(BSP + PR + RT + FT)(A) \(\vdash p = q\) 当且仅当 p 和 q 具有相同的失败轨迹集。

- (v) 理论 (BSP + PR + RT)(A) 是 (BSP + PR)(A) 项代数就绪轨迹等价下的健全且基完全的公理化，即，对于任何闭合的 (BSP + PR)(A)-项 p 和 q，(BSP + PR + RT)(A) \(\vdash p = q\) 当且仅当 p 和 q 具有相同的就绪轨迹集。

- (vi) 理论 (BSP + PR + RS)(A) 是 (BSP + PR)(A) 项代数就绪模拟等价下的健全且基完全的公理化，即，对于任何闭合的 (BSP + PR)(A)-项 p 和 q，(BSP + PR + RS)(A) \(\vdash p = q\) 当且仅当 p 和 q 是就绪模拟等价的。

## 练习

- 12.3.1 证明优先算子可以在失败轨迹语义中以有意义的方式定义。

- 12.3.2 证明，如果两个迁移系统是失败轨迹等价的，那么它们也是失败等价的，但反之不成立。对于反例，使用命题 12.3.1（失败和就绪语义中的优先级）证明中的进程。

- 12.3.3 证明，如果两个迁移系统是就绪轨迹等价的，那么它们也是失败轨迹等价的，但反之不成立。对于反例，使用定理 12.2.4（语义关系）证明第二部分中的同一对进程。

- 12.3.4 证明就绪语义和失败轨迹语义是独立的：存在一对进程，它是就绪等价但不是失败轨迹等价的，反之亦然。使用前两个练习中的示例。

- 12.3.5 证明，如果两个迁移系统是模拟等价的，那么它们也是轨迹等价的，但反之不成立。另一方面，证明模拟等价和完成轨迹等价是独立的，并且模拟等价和就绪轨迹等价是独立的。

- 12.3.6 证明，如果两个迁移系统是就绪模拟等价的，那么它们也是就绪轨迹等价的，但反之不成立。

- 12.3.7 证明完成模拟等价与就绪轨迹等价独立，并且与失败等价独立。

- 12.3.8 证明定理 12.3.5（健全性，基完全性）。

- 12.3.9 考虑一个具有状态集合 S 的迁移系统空间。一对 (σ, X) 称为状态 s ∈ S 的可能未来，当且仅当存在一个状态 t ∈ S 使得 s \to t 且轨迹集合为 X。两个迁移系统是可能未来等价的，当且仅当它们的初始状态具有相同的集合


的可能未来。证明如果两个迁移系统是可能-未来等价的，那么它们是就绪等价的。另一方面，证明可能-未来等价和就绪-模拟等价是独立的，并且可能-未来等价和失败-轨迹等价是独立的。

- 12.3.10 迁移系统空间状态集合 S 上的关系是 2-嵌套-模拟关系，当且仅当它是只关联模拟等价状态的模拟关系。两个迁移系统 s, t ∈ S 是 2-嵌套-模拟等价的，当且仅当存在一个将 s 关联到 t 的 2-嵌套模拟和一个将 t 关联到 s 的 2-嵌套模拟。证明如果两个状态是 2-嵌套-模拟等价的，那么它们是就绪-模拟等价的，同时也是可能-未来等价的，但反之不成立。证明如果两个状态是双模拟的，那么它们也是 2-嵌套-模拟等价的，但反之不成立。

- 12.3.11 迁移系统空间中的状态 s 是状态 t 的一个可能世界，当且仅当 s 是确定的（如练习 12.1.2 中定义）且存在一个将 s 关联到 t 的就绪模拟。两个迁移系统是可能-世界等价的，当且仅当它们的初始状态具有相同的可能世界集合。证明如果两个迁移系统是就绪-模拟等价的，那么它们是可能-世界等价的，但反之不成立。证明如果两个状态是可能-世界等价的，那么它们是就绪-轨迹等价的，但反之不成立。证明可能-世界等价的地面-完备公理化是通过向 BSP(A) 添加公理 a.(x.b.y+b.z) = a.(b.x+z)+a.(b.y+z)（针对动作 a 和 b 以及进程项 x、y 和 z）来实现的。

- 12.3.12 调查本章中介绍的哪些语义允许重命名算子的一致定义。

- 12.3.13 调查本章中介绍的哪些语义允许优先级算子的一致定义。

## 12.4 部分序语义

迄今为止，本章的讨论集中在线性时间－分支时间谱上。还可以考虑其他维度。其中一个维度是对无声步骤 τ 的处理。另一个是对无穷的处理。这里都不考虑这两者。本节仅对另一个二分法进行了简要讨论：全序进程理论与部分序进程理论之间的区别。迄今为止，本书中仅考虑了全序理论。这意味着进程的每次执行都是一系列在时间上全序的动作的执行。在每个时刻，最多执行一个动作。这是一个简化假设，它大大简化了计算，并且也适用于已考虑的应用。部分序语义允许动作执行在时间上仅是部分有序的。

该问题可以通过考虑进程 a.1 || b.1（假设无通信）来说明。在迄今为止考虑的进程代数中，该项等于 a.b.1 + b.a.1。这取决于全序假设。拒绝这一假设，可以认为在 a.1 || b.1 中，动作 a 和 b 可以并发发生，可以有重叠执行，而在 a.b.1 + b.a.1 中，第二个动作只有在第一个动作完成后才能开始。

获得部分序理论的一种方法是将通信函数 \(\gamma\) 扩展为包含多动作（即并发执行动作的包）。假设存在一组核心原子动作 CA \(\subseteq\) A。从该集合，可以生成集合 A，即由 CA 元素的所有包（或多重集）组成的集合。这将动作前缀操作 a.x 转化为执行元素包 a 然后继续作为 x 的操作。在集合 CA 上考虑两个二元关系。首先，存在冲突关系。如果两个核心动作处于冲突状态，则它们不能同时执行，这通过在包 a 包含与包 b 中的核心动作冲突的核心动作时保持 \(\gamma(a, b)\) 未定义来强制执行。其次，存在通信关系。当 a 的一个元素与 b 的一个元素通信时，在 \(\gamma(a, b)\) 中它们都被取出，并由它们的通信替换。除此之外，\(\gamma\) 的行为类似于多重集并。

当将此方法应用于第 7.4 节中介绍的理论 BCP(A, \(\gamma\)) 时，得到的理论是一个部分序理论，它公理化了一种称为步骤双模拟的语义。在每个步骤中，执行一组核心动作的多重集。

扩展通信函数方法的优点是扩展定理（定理 7.4.7）仍然成立。允许扩展定理（即允许将并行组合归约为一组替代项）的进程理论称为交错理论。因此，为部分序语义开发等式理论的这种第一种方法得到的理论仍然是一种交错理论。构建部分序理论的其他方法没有这一优点。

开发部分序理论的另一种方法是考虑具有持续时间的动作。每个动作被拆分为两个核心动作：其开始和其结束。将 a 的开始表示为 a+，结束表示为 a-，本书中所有理论所基于的 MPT(A) 项演绎系统中的演绎规则 a.x -> a* -> x 被以下两条规则替换：

```
a.x -> a* -> a-.x and a-.x -> a* -> x.
```

定义两个标准项（即不包含任何开始 $a^+$ 或结束 $a^-$ 出现的项，例如 BSP(A)-项）是拆分-双模拟等价的，当且仅当它们在此修改后的操作规则生成的项模型中是双模拟的。与第一种方法不同，例如并行组合的标准公理在拆分-双模拟语义中不再有效。练习 12.4.1 要求为拆分-双模拟语义开发一个健全且地面-完备的公理化。作为一条说明，请注意，也可以将某些动作视为具有持续时间，而其他动作则不是。

如果将这种第二种方法应用于具有通信的理论，则需要扩展通信函数。如果两个动作通信，那么它们的开始和结束也应该通信。例如，考虑由 \(\gamma(?\cdot, !\cdot) = \gamma(?, !) = ?!\) 给出的标准通信。那么，还应定义 \(\gamma(?^+, !^+) = \gamma(?^+, !^+) = ?^+\) 和 \(\gamma(?^-, !^-) = \gamma(!^-, ?^-) = ?^-\)。

拆分语义的一个缺点是，并不总是清楚哪个结束与某个开始相匹配。该问题可以用以下示例来说明，该示例使用了前述的标准通信。考虑项

```
1.1 || 1.1.1 || ?2.1 || 2.1.
```

可以启动以下执行，首先在第一个和第三个组件之间启动通信，然后在第二个和第四个组件之间启动通信：

```
1.1 || 1.1.1 || ?2.1 || 2.1  =>*  !-1 || 1.1.1 || ?-2.1 || ?2.1
     =>*  !-1 || 1.1 || -1.1 || ?-2.1 || ?-2.1.
```

现在，另一个 * 应该只在两个 * 发生后才出现，但情况并非如此：通信可以像下面这样“交叉交叉”：

```
!-1 || 1.1.1 || ?-2.1 || ?2.1  =>*  !-1 || 1.1.1 || ?2.1 || ?-2.1
     =>*  !-1 || 1.1 || -1.1 || ?-2.1 || ?-2.1.
```

出于这个原因，应提供一种机制，将结束与正确的开始相匹配。可以使用所谓的历史计数器，即一个计数器，告诉相应的开始在当前动作之前多少个动作发生。在并行组合中每个组件的每个步骤中，其他组件中的历史指针应增加一。如果这样做，得到的等价关系称为 ST 双模拟等价。历史计数器的概念还允许为 ST 双模拟语义开发等式理论。




## Exercises

- 12.4.1 发展一个等价理论，作为基于拆分双模拟等价的标准项模型的健全且地面完备的公理化。

- 12.4.2 用历史指针算子扩展基本理论 BSP(A)。使用该算子发展一个等价理论，为基于 ST 双模拟等价的标准项模型提供健全且地面完备的公理化。

## 12.5 Bibliographical remarks

第 12.1 节和第 12.2 节改编自 (Baeten & Weijland, 1990)。第 12.3 节的材料来自 (Van Glabbeek, 2001)。关于第 12.4 节，步语义的背景材料可见 (Baeten & Basten, 2001)。关于拆分和 ST 双模拟，参考文献为 (Van Glabbeek & Vaandrager, 1987; Hennessy, 1988b; Gorrieri & Lavec, 1995)。拆分语义缺点的示例取自 (Baeten & Bergstra, 1998)。

## Bibliography

Aceto, L., Bloom, B., & Vaandrager, F.W. (1994). 将 SOS 规则转化为方程. 信息与计算, 111(1), 1-52.

Aceto, L., & Fokkink, W.J. (2004). 客座编辑前言：结构化操作语义专题. 逻辑与代数编程杂志, 60-61, 1-2.

Aceto, L., Fokkink, W.J. & Ingólfsdóttir, A. (1998). 前缀迭代等价公理化导览. 第 20-34 页，收录于：Nivat, M. (ed.), 软件科学与计算结构基础. FoSSaCS 1998 论文集, 计算机科学讲义, 第 1387 卷. Springer, 柏林, 德国.

Aceto, L., Fokkink, W.J., & Verhoef, C. (2001). 结构化操作语义. 第 197-292 页，收录于：Bergstra, J.A., Ponse, A., & Smolka, S.A. (eds). 过程代数手册. Elsevier Science, 阿姆斯特丹, 荷兰.

Aceto, L., & Hennessy, M. (1992). 终止、死锁和发散. ACM 期刊, 39(1), 147-187.

Andova, S. (2002). 概率过程代数. 博士论文, 埃因霍温理工大学, 数学与计算机科学系, 埃因霍温.

Austry, D., & Boudol, G. (1984). 过程代数与同步. 理论计算机科学, 30(1), 91-131. 法语.

Baeten, J.C.M. (1986). 过程代数. 程序设计. Kluwer, 德芬特, 荷兰. 荷兰语.

Baeten, J.C.M. (2003). 将无时过程代数嵌入有时过程代数：显式终止的情况. 计算机科学中的数学结构, 13(4), 589-599.

Baeten, J.C.M. (2005). 过程代数简史. 理论计算机科学, 335(2/3), 131-146.

Baeten, J.C.M., and Basten, T. (2001). 部分序过程代数（及其与 Petri 网的关系）. 第 769-872 页，收录于：Bergstra, J.A., Ponse, A., & Smolka, S.A. (eds), 过程代数手册. Elsevier Science, 阿姆斯特丹, 荷兰.

Baeten, J.C.M., & Bergstra, J.A. (1988). 具体过程代数中的全局重命名算子. 信息与计算, 78(3), 205-245.

Baeten, J.C.M., & Bergstra, J.A. (1996). 离散时间过程代数. 计算形式方面, 8(2), 188-208.

Baeten, J.C.M., & Bergstra, J.A. (1997). 带命题信号的过程代数. 理论计算机科学, 177(2), 381-406.

Baeten, J.C.M., & Bergstra, J.A. (1998). 拆分和 ST 双模拟语义中的死锁行为. 理论计算机科学电子笔记, 16(2): 101–114. 并发表达性论文集, 第 5 届国际研讨会, EXPRESS’98.

Baeten, J.C.M., Bergstra, J.A., Hoare, C.A.R., Milner, R., Parrow, J., & de Simone, R. (1991). 过程代数的多样性. ESPRIT 基础研究行动 3006 交付成果, CONCOR. 爱丁堡大学, 爱丁堡, 英国.

Baeten, J.C.M., Bergstra, J.A., & Klop, J.W. (1986). 过程代数中中断机制的语法与定义方程. 信息学基础, IX(2): 127–168.

Baeten, J.C.M., Bergstra, J.A., & Klop, J.W. (1987a). 过程代数中的条件公理与 α/β-演算. 第 77–103 页，收录于：Wirsing, M. (ed), 编程概念形式描述 – III. IFIP 会议论文集. 柏林: Springer, 阿姆斯特丹: 北荷兰.

Baeten, J.C.M., Bergstra, J.A., & Klop, J.W. (1987b). 关于 Koomen 公平抽象规则的一致性. 理论计算机科学, 51(1/2), 129–176.

Baeten, J.C.M., & Bravetti, M. (2005). 过程代数中有限状态进程的地面完备公理化. 第 248–262 页，收录于：Abadi, M., & de Alfaro, L. (eds), CONCUR 2005 – 并发理论. 第 16 届国际会议论文集. 计算机科学讲义, 第 3653 卷. Springer, 柏林.

Baeten, J.C.M., & Bravetti, M. (2006). 通用过程代数. 理论计算机科学电子笔记, 162, 65–71. 代数过程演算文集论文集, 研讨会, APC 25.

Baeten, J.C.M., Corradini, F., & Gratmayer, C.A. (2007). 双模拟下正则表达式的刻画. ACM 期刊, 54(2), 6.1–6.28.

Baeten, J.C.M., & Glabbeek, R.J. van, (1987). 过程代数中的合并与终止. 第 153–172 页，收录于：Nori, K.V. (ed), 软件技术与理论计算机科学基础, 第 7 届会议, FST&TCS 1987, 论文集. 计算机科学讲义, 第 287 卷. Springer, 柏林.

Baeten, J.C.M., & Middelburg, C.A. (2001). 带时序的过程代数：实时与离散时间. 第 627–684 页，收录于：Bergstra, J.A., Ponse, A., & Smolka, S.A. (eds), 过程代数手册. Elsevier Science, 阿姆斯特丹, 荷兰.

Baeten, J.C.M., & Middelburg, C.A. (2002). 带时序的过程代数. 柏林: Springer. 理论计算机科学专著. EATCS 丛书. Springer, 柏林, 德国.

Baeten, J.C.M., Mousavi, M.R., & Reniers, M.A. (2005). 为无时加时：在保守的同时成功终止. 第 251–279 页，收录于：Middeldorp, A., Oostrom, V. van, Raamsdonk, F. van, & de Vrijer, R. de (eds), 进程、项与循环：通往无穷之路上的步骤. 献给 Jan Willem Klop 60 岁生日的论文集. 计算机科学讲义, 第 3838 卷. Springer, 柏林, 德国.

Baeten, J.C.M., Reniers, M.A. (2004). 有时过程代数（侧重于显式时序、绝对时序和相对时序）. 第 59–97 页，收录于：Bernardo, M., & Corradini, F. (eds), 实时系统设计形式方法. 计算机科学讲义, 第 3185 卷. Springer, 柏林, 德国.

Baeten, J.C.M., & Reniers, M.A. (2007). 过程代数中常量的复制. 逻辑与代数编程杂志, 70(2), 151–171.

Baeten, J.C.M., & Verhoef, C. (1993). 带谓词的结构化操作语义的一致性定理. 第 477–492 页，收录于：Best, E. (ed), 并发理论：第 4 届国际会议, CONCUR '93, 论文集. 计算机科学讲义, 第 715 卷. Springer, 柏林.

Baeten, J.C.M., & Verhoef, C. (1995). 具体过程代数. 第 149–269 页，收录于：Abramsky, S., Gabbay, D.M., & Maibaum, T.S.E. (eds), 计算机科学逻辑手册, 第 4 卷. 牛津大学出版社, 牛津, 英国.

Baeten, J.C.M., & Weijland, W.P. (1990). 过程代数. 理论计算机科学丛书, 第 18 卷. 剑桥大学出版社, 剑桥, 英国.

Baker, J.W. de, & Zucker, J.I. (1982a). 并发的表示语义. 第 153–158 页，收录于：计算理论, 第 14 届年度 ACM 研讨会, 论文集. ACM, 纽约, 纽约, 美国.

Bakker, J.W. de, & Zucker, J.I. (1982b). 进程与并发的表示语义. 信息与控制, 54(1/2), 70–120.

Bartlett, K.A., Scantlebury, R.A., & Wilkinson, P.T. (1969). 关于半双工线路上可靠全双工传输的备忘. ACM 通讯, 12(5), 260–261.

Basten, T. (1996). 分支双模拟相等确实是一种等价关系! 信息处理快报, 58(3), 141–147.

Basten, T. (1998). 以网为术语：基于 Petri 网和过程代数的系统设计. 博士论文, 埃因霍温理工大学, 数学与计算机科学系, 埃因霍温, 荷兰.

Békic, H. (1971). 迈向进程的数学理论. 技术报告 TR 25.125. IBM Laboratory Vienna, 维也纳, 奥地利.

Békic, H. (1984). 编程语言及其定义, H. Békic (1936-1982). C.B. Jones 编选论文集. 计算机科学讲义, 第 177 卷. Springer, 柏林, 德国.

Bergstra, J.A., Klop, J.W., & Ponse, A. (1988). 带迭代和递归的过程代数. 计算机杂志, 37(4), 243–258.

Bergstra, J.A., Fokkink, W.J., & Ponse, A. (2001). 带递归操作的过程代数. 第 333–389 页，收录于：Bergstra, J.A., Ponse, A., & Smolka, S.A. (eds), 过程代数手册. Elsevier Science, 阿姆斯特丹, 荷兰.

Bergstra, J.A., & Klop, J.W. (1982). 过程代数中的不动点语义. 技术报告 IW 208. 数学中心, 阿姆斯特丹, 荷兰.

Bergstra, J.A., & Klop, J.W. (1984a). 面向同步通信的过程代数. 信息与控制, 60(1/3), 109–137.

Bergstra, J.A., & Klop, J.W. (1984b). 递归定义进程的代数与正则进程的代数. 第 82–95 页，收录于：Paredaens, J. (ed), 自动机、语言与程序设计, 第 11 届研讨会, ICALP 1984, 论文集. 计算机科学讲义, 第 172 卷. Springer, 柏林, 德国.

Bergstra, J.A., & Klop, J.W. (1985). 带抽象的通信进程代数. 理论计算机科学, 37(1), 77–121.

Bergstra, J.A., & Klop, J.W. (1986a). 带抽象的通信进程代数. 第 89–138 页，收录于：Bakker, J.W. de, Hazewinkel, M., & Lenstra, J.K. (eds), 数学与计算机科学, 论文集. CWI 专著, 第 1 卷. Elsevier Science, 阿姆斯特丹, 荷兰.

Bergstra, J.A., & Klop, J.W. (1986b). 过程代数：双模拟语义中的规格说明与验证. 第 61–94 页，收录于：Hazewinkel, M., Lenstra, J.K., &



- Meertens, L.G.L.T. (编), 计算机科学与数学 II, CWI 研讨会论文集. CWI 专著系列, 第 4 卷. Elsevier Science, 荷兰阿姆斯特丹.

- Bergstra, J.A. & Klop, J.W. (1986c). 基于过程规范的交替位协议验证. 第 9-23 页，收录于：Bibel, W., & Jantke, K.P. (编), 1985 年软件系统规范与综合数学方法, 国际春季学校论文集. 计算机科学讲义, 第 215 卷. Springer, 德国柏林.

- Bergstra, J.A., & Klop, J.W. (1988). 带静默移动的正则过程完整推理系统. 第 21-81 页，收录于：Drake, F.R., & Truss, J.K. (编), 逻辑讨论会论文集. Elsevier Science, 荷兰阿姆斯特丹.

- Bergstra, J.A., & Klop, J.W. (1992). 过程代数中的并发定理. 第 164-195 页，收录于：Baeten, J.C.W. de, & Roever, W.-P. de (编), 十年的并发论文集. 计算机科学讲义, 第 353 卷. Springer, 德国柏林.

- Bergstra, J.A., Klop, J.W., & Olderog, E.-R. (1987). 无混乱的失效：面向公平抽象的新进程语义. 第 77-103 页，收录于：Wirsing, M. (编), 编程概念形式描述 - III, IFIP 会议论文集. Elsevier Science, 荷兰阿姆斯特丹.

- Bergstra, J.A., Klop, J.W., & Tucker, J.V. (1985). 带异步通信机制的过程代数. 第 76-95 页，收录于：Brooks, S.D., Roscoe, A.W., & Winskel, G. (编), 并发研讨会. 计算机科学讲义, 第 197 卷. Springer, 德国柏林.

- Bergstra, J.A. & Middelburg, C.A. (2005). 混合系统的过程代数. 理论计算机科学, 335(2/3), 215-280.

- Bergstra, J.A., Ponse, A., & Zwaag, M.B. van der (2003). 分支时间与正交双模拟等价. 理论计算机科学, 309(1-3), 313-355.

- Bergstra, J.A., & Tuijn, J. (1987). 队列的过程代数语义. 信息学基础, X, 213-224.

- Bergstra, J.A. & Tucker, J.V. (1984). 自顶向下设计与通信进程代数. 计算机程序科学, 5(2), 171-199.

- Bosscher, D.J.B. (1997). 双模拟意义下的文法. 博士论文，阿姆斯特丹大学，荷兰阿姆斯特丹.

- Bradfield, J.C., & Stirling, C. (2001). 模态逻辑与 Mu-演算：导论. 第 293-330 页，收录于：Bergstra, J.A., Ponse, A., & Smolka, S.A. (编), 过程代数手册. Elsevier Science, 荷兰阿姆斯特丹.

- Brookes, S.D. (1983). 关于 CCS 与 CSP 的关系. 第 83-96 页，收录于：Diaz, J. (编), 自动机、语言与程序设计, 第 10 届讨论会, ICALP 1983, 论文集. 计算机科学讲义, 第 154 卷. Springer, 柏林.

- Brookes, S.D., Hoare, C.A.R., & Roscoe, A.W. (1984). 通信顺序进程理论. ACM 期刊, 31(3), 560-599.

- Broy, M. (1987). 队列视角. 计算机程序科学, 11(1), 65-86.

- Bundy, A. (1999). 自动推理综述. 第 153-174 页，收录于：Wooldridge, M.J., & Veloso, M. (编), 今日人工智能：近期趋势与发展. 计算机科学讲义, 第 1600 卷. Springer, 德国柏林.

- Burmeister, P. (1981). 通用代数教程. 数学研究生教材. Springer, 德国柏林.

- Christensen, S. (1993). 过程代数中的可判定性与分解. 博士论文，爱丁堡大学计算机科学系，英国爱丁堡.

## 参考文献

- Clarke, E.M., Grumberg, O., & Peled, D.A. (2000). 模型检验. 麻省理工学院出版社, 美国马萨诸塞州剑桥.

- Cleaveland, R., Lüttgen, G., & Natarajan, V. (2001). 过程代数中的优先级. 第 711–765 页，收录于：Bergstra, J.A., Ponse, A., & Smolka, S.A. (编), 过程代数手册. Elsevier Science, 荷兰阿姆斯特丹.

- Copi, I.M., Elgot, C.C., & Wright, J.B. (1958). 逻辑网络中的事件实现. ACM 期刊, 5(2), 181–196.

- Corradini, F., D'Ottenzio, D., & Invernizzi, P. (1999). 关于四种定时过程代数之间的关系. 信息学基础, 38(4), 377–395.

- D'Argenio, P.R. (1995). τ-天使选择（修订版）. 技术报告，拉普拉塔国立大学 LIFAI 信息学系 精确科学学院, 阿根廷布宜诺斯艾利斯拉普拉塔.

- Devitt, B.T., Harwood, W.T., Jackson, M.J., & Ray, M.J. (编). (1985). 并发系统分析：论文集. 计算机科学讲义, 第 207 卷. Springer-Verlag, 柏林.

- Dershowitz, N., & Jouannaud, J.-P. (1990). 重写系统. 第 243–320 页，收录于：Leeuwen, J. van (编), 理论计算机科学手册, B 卷: 形式模型与语义. Elsevier Science, 荷兰阿姆斯特丹.

- Dijkstra, E.W. (1975). 带保护命令、非确定性与程序形式推导. ACM 通讯, 18(8), 453–457.

- Dijkstra, E.W. (1976). 编程纪律. 普伦蒂斯霍尔, 美国新泽西州恩格尔伍德克利夫斯.

- Floyd, R.W. (1967). 为程序赋予含义. 第 19–32 页，收录于：Schwartz, J.T. (编), 应用数学研讨会. 第 XIX 届论文集. 计算机科学的数学方面. 美国数学学会, 美国罗得岛州普罗维登斯.

- Fokkink, W.J. (1994). 前缀迭代的完整等式公理化. 信息处理快报, 52(6), 333–337.

- Fokkink, W.J. (2000). 过程代数导论. 理论计算机科学教材. EATCS 系列. Springer, 德国柏林.

- Francez, N. (1992). 程序验证. Springer, 德国柏林.

- Glabbeek, R.J. van (1987). 过程代数中的有界非确定性与近似诱导原理. 第 247–336 页，收录于：Brandenburg, F.J., Vidal-Naquet, G., & Wirsing, M. (编), 计算机科学理论方面, 第 4 届年度研讨会, STACS 1987, 论文集. 计算机科学讲义, 第 247 卷. Springer, 德国柏林.

- Glabbeek, R.J. van (1990). 带动作细化的并发语义比较. 博士论文，自由大学，荷兰阿姆斯特丹.

- Glabbeek, R.J. van (1993). 线性时间–分支时间谱 II：带静默移动的顺序进程语义（扩展摘要）. 第 66–81 页，收录于：Best, E. (编), 并发理论, 第 4 届国际会议, CONCUR 1993, 论文集. 计算机科学讲义, 第 715 卷. Springer, 德国柏林.

- Glabbeek, R.J. van (1994). 什么是分支时间语义以及为何使用它？ EATCS 公报, 53, 190–198.

- Glabbeek, R.J. van (1996). CCS 与 CSP 方法论笔记. 理论计算机科学, 177(2), 329–350.

- Glabbeek, R.J. van (2001). 线性时间–分支时间谱 I：具体顺序进程的语义. 第 3–100 页，收录于：Bergstra, J.A., Ponse, A., & Smolka, S.A. (编), 过程代数手册. Elsevier Science, 荷兰阿姆斯特丹.

- Glabbeek, R.J. van, Luttik, S.P., & Trčka, N. (2008). 带显式发散的分支双模拟等价. 技术报告 CS-R-08-25. Eindhoven 技术大学数学与计算机科学系，荷兰埃因霍温.

- Glabbeek, R.J. van & Vaandrager, F.W. (1987). 并发代数理论的 Petri 网模型. 第 224–242 页，收录于：Bakker, J.W. de, Nijman, A.J. & Treleaven, P.C. (编), 欧洲并行架构与语言, PARLE 1987. 论文集, 第 II 卷. 计算机科学讲义, 第 259 卷. Springer, 德国柏林.

- Glabbeek, R.J. van & Vaandrager, F.W. (1989). 过程代数中的模块化规范——带好奇队列. 第 465–506 页，收录于：Wirsing, M. & Bergstra, J.A. (编), 代数方法论、理论与应用. 计算机科学讲义, 第 394 卷. Springer, 德国柏林.

- Glabbeek, R.J. van & Weijland, W.P. (1993). 过程代数的模态细化规范. 理论计算机科学, 113(2), 293–348.

- Glabbeek, R.J. van & Weijland, W.P. (1989). 双模拟语义中的分支时间与抽象（扩展摘要）. 第 613–618 页，收录于：Ritter, G.X. (编), 信息处理 89, 第 11 届 IFIP 世界计算机大会, 论文集. Elsevier Science Publishers B.V., 北荷兰, 荷兰阿姆斯特丹. 全文见 [Glabbeek & Weijland, 1996].

- Glabbeek, R.J. van & Weijland, W.P. (1996). 双模拟语义中的分支时间与抽象. ACM 期刊, 43(3), 555–600.

- Goddijn, R. & Lauer, C. (1995). ST 双模拟语义规范. 信息与计算, 118(2), 272–288.

- Groote, J.F., Mathijssen, A., Weerdenburg, M. van, & Usenko, Y.S. (2006). 从 μCRL 到 mCRL2：动机与纲要. 理论计算机科学电子笔记, 162, 191–196. 代数过程演算论文研讨会论文集, APC 25.

- Groote, J.F. & Ponse, A. (1995). μCRL 的语法与语义. 第 26–62 页，收录于：Ponse, A., Verhoef, C., & Vlijmen, S.F.M. (编), 并发进程代数. 荷兰阿姆斯特丹, 1994. 论文集. 计算研讨会系列. Springer, 德国柏林.

- Groote, J.F., & Reniers, M.A. (2001). 代数进程验证. 第 1151–1208 页，收录于：Bergstra, J.A., Ponse, A., & Smolka, S.A. (编), 过程代数手册. Elsevier Science, 荷兰阿姆斯特丹.

- Halpern, J.Y. & Zuck, L.D. (1987). 少量知识也能大有用处：基于知识的协议族正确性证明简单推导. 基于知识的系统, 第 269–286 页，收录于：第 15 届年度 ACM POPL 1987 研讨会记录. ACM 出版社, 美国纽约.

- Heijenoort, J. van (1967). 从弗雷格到哥德尔：数理逻辑文献集, 1879–1931. 哈佛大学出版社, 美国马萨诸塞州剑桥.

- Hennessy, M. (1981). 同步进程的项模型. 信息与控制, 51(1), 58–75.

- Hennessy, M. (1988a). 进程代数理论. 麻省理工学院出版社, 美国马萨诸塞州剑桥.

- Hennessy, M. (1988b). 有限并发进程公理化. SIAM 计算期刊, 17(5), 997–1017.

- Hennessy, M. & Milner, R. (1980). 关于观察非确定性与并发. 第 299–309 页，收录于：Bakker, J.W. de, & Leeuwen, J. van (编), 自动机、语言与程序设计, 第 7 届讨论会, ICALP 1980. 论文集. 计算机科学讲义, 第 85 卷. Springer, 德国柏林.





## Bibliography

Hennessy, M., & Regan, T. (1995). 面向时序系统的进程代数。*信息与计算*，**117**(2), 221–239.

Hoare, C.A.R. (1969). 计算机程序设计的公理基础。*计算机通讯*，**12**(10), 576–580.

Hoare, C.A.R. (1978). 通信序列进程。*计算机通讯*，**21**(8), 666–677.

Hoare, C.A.R. (1980). 通信序列进程模型。第 229–254 页，载于：McKeag, R.M., & Macnaghten, A.M. (编)，*程序构造*。剑桥大学出版社，剑桥，英国。

Hoare, C.A.R. (1985). *通信序列进程*。普レン蒂斯·霍尔，新泽西州恩格尔伍德克利夫斯，美国。

Hussman, H. (1985). 条件-等式理论中的一元化。第 543–553 页，载于：Caviness, B.F. (编)，*计算机代数欧洲会议，第 10 届国际会议，EUROCAL 1985，论文集 第 2 卷*。符号计算研究所，计算机科学讲义，第 204 号。施普林格，柏林，德国。

Jonsson, B., Yi, Wang, & Larsen, K.G. (2001). 进程代数的概率扩展。第 685–710 页，载于：Bergstra, J.A., Ponse, A., & Smolka, S.A. (编)，*进程代数手册*。艾尔斯维尔科学，阿姆斯特丹，荷兰。

Jouannaud, J.-P., & Muñoz, M. (1984). 方程集模意义下规则集的终止性。第 175–193 页，载于：Shostak, R.E. (编)，*自动推理，第 7 届国际会议，论文集*。计算机科学讲义，第 170 号。施普林格，海德堡，德国。

Khadim, U. (2008). *混合系统进程代数：比较与开发*。博士论文，埃因霍温理工大学，数学与计算机科学系，埃因霍温，荷兰。

Kleene, S.C. (1956). 神经网与有限自动机中的事件表示。第 3–41 页，载于：Shannon, C.E., & McCarthy, J. (编)，*自动机研究*。普林斯顿大学出版社，普林斯顿，新泽西州，美国。

Klop, J.W. (1987). 术语重写系统：教程。*EATCS 公报*，**32**, 143–182.

Koomen, C.J. (1985). 通信协议的代数规范与验证。*计算机编程科学*，**5**(1), 1–36.

Koymans, C.P.J., & Mulder, J.C. (1990). 基于进程代数的协议验证模块化方法。第 261–306 页，载于：Baeten, J.C.M. (编)，*进程代数应用*。剑桥大学出版社，剑桥，英国。

Koymans, C.P.J., & Vrancken, J.L.M. (1985). 进程代数的空进程扩展。逻辑组预印本系列 1。乌特勒支大学，哲学系，乌特勒支，荷兰。

Kranakis, E. (1987). 投影模型中的带参数不动点方程。*信息与计算*，**75**(3), 264–288.

Lamport, L. (1987). 一种快速互斥算法。*ACM 计算机系统事务*，**5**(1), 1–11.

Larsen, K.G., & Milner, R. (1987). 使用相对双模仿验证协议。第 126–135 页，载于：Ottmann, T. (编)，*自动机、语言与程序设计，第 14 届国际研讨会，ICALP 1987，论文集*。计算机科学讲义，第 267 号。施普林格，柏林，德国。

Larsen, K.G., & Skou, A. (1991). 通过概率测试的双模仿。*信息与计算*，**94**(1), 1–28.

Linz, P. (2001). *形式语言与自动机导论*。琼斯与巴特利特，萨德伯里，马萨诸塞州，美国。

Luttik, S.P. (2002). 进程代数中的选择量化。博士论文，阿姆斯特丹大学，计算机科学系，阿姆斯特丹，荷兰。

MacLane, S., & Birkhoff, G. (1967). 代数。麦克米伦，伦敦，英国。

Markijk, J. (2008). 用于性能评估的进程代数中的实时与随机时间。博士论文，埃因霍温理工大学，数学与计算机科学系，埃因霍温，荷兰。

Mauw, S., & Mulder, J.C. (1994). BPA 系统的正则性可判定。第 34–47 页，载于：Jonsson, B., & Parrow, J. (编)。并发理论，第 5 届国际会议，CONCUR 1994，论文集。计算机科学讲义，第 836 号。施普林格，柏林，德国。

Mauw, S., & Veltink, G.J. (编). (1993). 通信协议的代数规范。理论计算机科学剑桥丛书，第 36 号。剑桥：剑桥大学出版社，剑桥，英国。

McCarthy, J. (1963). 计算数学理论基础。第 33–70 页，载于：Braffort, P., & Hirschberg, D. (编)，计算机程序设计与形式系统。北荷兰出版社，阿姆斯特丹，荷兰。

Milne, G.J. (1982). 并发系统中的抽象与非确定性。第 358–364 页，载于：分布式计算系统，第 3 届国际会议。ICDCS 1982，论文集。IEEE 计算机学会出版社，洛斯阿拉米托斯，加利福尼亚州，美国。

Milne, G.J. (1983). CIRCAL：电路描述演算。集成，VLSI 期刊，1(2–3), 121–160.

Milne, G.J., & Milner, R. (1979). 并发进程及其语法。计算机通讯杂志，26(2), 302–321.

Milner, R. (1973). 并行程序语义方法。第 285–301 页，载于：理论信息学会议。论文集。信息处理研究所，比萨，意大利。

Milner, R. (1975). 进程：计算代理的数学模型。第 157–174 页，载于：Rose, H.E., & Shepherdson, J.C. (编)。逻辑 colloquium。第 157–174 页。北荷兰出版社，阿姆斯特丹，荷兰。

Milner, R. (1978). 编程中的类型多态性理论。计算机与系统科学杂志，17, 348–375.

Milner, R. (1978). 通信行为综合。第 71–83 页，载于：Winkowski, J. (编)，计算机科学数学基础，第 7 届研讨会，MFCS 1978，论文集。计算机科学讲义，第 64 号。施普林格，柏林，德国。

Milner, R. (1979). 流图与流代数。计算机通讯杂志，26(4), 794–818.

Milner, R. (1980). 通信系统演算。计算机科学讲义，第 92 号。施普林格，柏林，德国。

Milner, R. (1983). 同步与异步演算。理论计算机科学，25(3), 267–310.

Milner, R. (1989). 通信与并发。普レン蒂斯·霍尔，新泽西州恩格尔伍德克利夫斯，美国。

Milner, R. (1999). 通信与移动系统：π-演算。剑桥大学出版社，剑桥，英国。

Moller, F. (1989). 并发公理。博士论文，爱丁堡大学，计算机科学系，爱丁堡，英国。

Moller, F., & Tofts, C. (1990). 通信系统时态演算。第 401–415 页，载于：Baeten, J.C.M., & Klop, J.W. (编)，并发理论：统一与扩展。CONCUR 1990，论文集。计算机科学讲义，第 458 号。施普林格，柏林，德国。

Mousavi, M.R., & Reniers, M.A. (2005). 协议，结构化操作语义中的数据抽象。第 1124–1225 页，载于：自动机、语言与程序设计：第 32 届国际研讨会，ICALP 2005，论文集。计算机科学讲义，第 3580 号。施普林格，柏林，德国。

Mousavi, M.R., Reniers, M.A., & Groote, J.F. (2007). SOS 格式与元理论：20 年后。理论计算机科学，373(3), 238–272.

Nicollin, X., & Sifakis, J. (1994). 时序进程代数 ATP：理论与应用。信息与计算，114(1), 131–178.

Oguztuzun, H.M. (1989). 进程观测等价的博弈刻画。第 195–196 页，载于：代数方法与软件技术，AMAST 1989，论文集。艾奥瓦城，艾奥瓦州，美国。

Osborne, M., & Rubinstein, A. (1994). 博弈论教程。麻省理工学院出版社，剑桥，马萨诸塞州，美国。

Owicki, S., & Gries, D. (1976). 验证并行程序属性：一种公理方法。计算机通讯，19(5), 279–285.

Park, D.M.R. (1981). 并发与无穷序列上的自动机。第 167–183 页，载于：Deussen, P. (编)，理论计算机科学，第 5 届 GI 会议，论文集。计算机科学讲义，第 104 号。施普林格，柏林，德国。

Parrow, J. (1985). 进程代数中的公平性属性——应用于通信协议。博士论文，乌普萨拉大学，计算机系统系，乌普萨拉，瑞典。

Petri, C.A. (1962). 与自动机通信。博士论文，博恩仪器数学研究所，博恩，德国。德语。

Plotkin, G.D. (1976). 势域构造。SIAM 计算期刊，5(3), 452–487.

Plotkin, G.D. (1981). 操作语义的结构化方法。技术报告 DAIMI FN-19，奥胡斯大学，奥胡斯，丹麦。

Poizat, B. (1999). 带数据的进程代数。博士论文，阿姆斯特丹大学，计算机科学系，阿姆斯特丹，荷兰。

Pratt, V.R. (1982). 论进程组合。第 213–223 页，载于：程序设计语言原理，第 9 届 ACM SIGPLAN-SIGACT 研讨会，POPL 1982，论文集。ACM，纽约，纽约州，美国。

Quemada, J., de Frutos, D., & Azcorra, A. (1993). TIC：一种时序演算。计算形式方面，5(3), 224–252.

Reed, G.M., & Roscoe, A.W. (1988). 通信序列进程的时序模型。理论计算机科学，58(1–3), 249–261.

Sangiorgi, D., & Walker, D.J. (2001). π-演算：移动进程理论。剑桥大学出版社，剑桥，英国。

Schneider, S.A. (2000). 并发与实时系统（CSP 方法）。约翰·威利父子公司，奇切斯特，英国。

Scott, D.S., & Strachey, C. (1971). 迈向计算机语言的数学语义。第 19–46 页，载于：Fox, J. (编)，计算机与自动机，研讨会。布鲁克林理工学院出版社，纽约，纽约州，美国。

Sewell, P. (1997). 高阶有限状态进程逻辑的不可命名性。纯粹与应用逻辑年刊，90(1–3), 163–191.

Smullyan, R. (1982). 女士还是老虎？及其他逻辑谜题，包含一部展示哥德尔伟大发现的数学小说。阿尔弗雷德·A·诺普夫公司，纽约，纽约州，美国。





Troeger, D.R. (1993). 并行语言中无显式内部选择的步双模拟是Pomsot等价。计算机科学中的数学结构，3(1), 25–62.

Usenko, Y.S. (2002). muCRL中的线性化。博士论文，埃因霍温理工大学。数学与计算机科学系，埃因霍温，荷兰。

Vaandrager, F.W. (1986). 基于过程代数的两个通信协议的验证。技术报告 CS-R8608。CWI，阿姆斯特丹，荷兰。

Vereijken, J.J. (1997). 离散时间过程代数。博士论文，埃因霍温理工大学。数学与计算机科学系，埃因霍温，荷兰。

Verhoef, C. (1994). 过程代数中的保守扩展定理。收录于：Olderog, E.-R. (编), 编程概念、方法与演算，IFIP TC2 WG2.1/WG2.2/WG2.3 工作会议，PROCOMET 1994，论文集。IFIP 事务，卷 A-56。北荷兰出版社，阿姆斯特丹，荷兰。

Vrancken, J.L.M. (1997). 带空进程的通信进程代数。理论计算机科学，177(2), 287–328.

Walker, D.J. (1994). 双模拟与发散。信息与计算，85(2), 202–241.

Weijland, W.P. (1991). 同步进程代数。基础信息学，XIII, 139–162.

Winskel, G. (1982). CCS及相关语言的事件结构语义。收录于：Nielsen, M., & Schmidt, E.M. (编), 自动机、语言与编程。第9届研讨会，ICALP 1982，论文集。计算机科学讲义，第140卷。Springer，柏林，德国。

Yi, Wang (1991). CCS + 时间 = 实时系统的交错模型。收录于：Leech Albert, J., Monien, B., & Rodríguez Artalejo, M. (编), 自动机、语言与编程。第18届国际研讨会，ICALP 1991，论文集。计算机科学讲义，第510卷。Springer，柏林，德国。

## Index of Symbols and Notations

本索引分为若干大多不言自明的类别。本书涵盖的进程理论缩写词归类于缩写词。类别“进程理论”包含与本书理论相关的其他条目；一般过程代数记号和缩写词索引于过程代数。*斜体*页码指向定义性条目。

### General notations

- \(\circ\), 函数，关系复合
- \((a \downarrow)_{a \in A}\) 68
- \(a, b, c\), 动作
- \(A^*\), 字，A 上的序列 36
- \(c\), 常量
- \(\epsilon\), 空字，序列 37
- \(f\), 函数
- \(i, j, k\), 索引，自然数
- \(ia, ab, ac, co\), 端口 200
- \(k, l, m, n, n', n_i\), 自然数
- \(p, p', p_i, q, q', q_i, r, r', r_i\), 封闭项
- \(R, R', R_i\), 关系
- \(t/x\), 替换 142
- \(\sigma\), 替换，序列
- \(s, t, t_i, u\), (开放)项
- \(x, y, z\), 变量，开放项
- BCP\((A, \emptyset)\)
- 无交互的 BCP 213, 216, 218, 223, 225–227
- \(((\text{BCP} + \text{EI})_{\text{rec}} + \text{RSP})(A, \gamma_S)\) 222, 226
- \((\text{BCP} + \text{FMA})(A, \emptyset)\) 带自由合并公理的 BCP 213, 215
- \((\text{BCP} + \text{HA})(A, \gamma)\) 带握手公理的 BCP 214
- \((\text{BCP} + \text{HA} + \text{RN})(A, \gamma)\) 232
- \(((\text{BCP} + \text{HA} + \text{RN})_{\text{rec}} + \text{RSP})(A, \gamma_S)\) 233
- \((\text{BCP} + \text{PR})_{\text{rec}}(A, \gamma)\) 219
- \((\text{BCP}_{\perp} + \text{RSE})(A, \gamma)\) 353, 354–356, 360, 361
- \(\text{BCP}_{\text{rec}}(A, \gamma)\)
- \(\text{BCP}(A, \gamma)\) 带递归 219, 220, 221, 225, 232
- \(\text{BCP}_{\text{rec}}(A, \emptyset)\) 220, 222, 225, 227
- \(\text{BSP}(A, \emptyset)\)

### Acronyms

- BCP\((A, \gamma)\)
  - 基本通信进程 201, 204, 205–207, 211–218, 224–228, 235, 353, 397, 408
- 基本顺序进程 82, 83–94, 96, 98, 100, 102, 104–107, 114–118, 120, 122–133, 140, 152–157, 167, 171, 172, 176–179, 182, 183, 186, 187, 201, 206, 215, 217, 225, 228, 231, 250, 257, 286, 308, 317, 318, 334, 337, 342, 345, 377, 382, 386, 393–399, 404, 407
- (BSP + CS1,2)(A) 405
- (BSP + CT1,2)(A) 405
- (BSP + CQ)(A) 带选择量化的 BSP(A) 370, 371, 372
- (BSP + DH)(A) 带封装的 BSP(A) 190, 192, 204, 271
- (BSP + E)(A) 带递归规范 E 的 BSP(A) 112, 118, 119
- (BSP + ED)(A) 带跳过算子的 BSP(A) 191, 192, 193
- (BSP + EDrec)(A) (BSP + ED)(A) 带递归 193
- (BSP + GC)(A) 带受保护命令的 BSP(A) 336, 337–347, 371, 372
- (BSP + PR)(A) 带投影的 BSP(A) 93, 94–102, 107, 135, 137, 142, 144, 159–167, 177, 178, 272, 405, 406
- (BSP + PR + RS)(A) 406
- (BSP + PR + RT)(A) 405
- (BSP + PR + RT + ET)(A) 405
- (BSP + PR)_rec(A) 156, 159, 160
- (BSP + PR)_rec(A) 134–137, 141–146, 159–162, 165, 166
- ((BSP + PR)_rec + AIP)(A) 134, 135, 161, 168
- ((BSP + PR)_rec + AIP)^-(A) 137
- (BSP + RN)(A) 带重命名的 BSP(A) 190, 193
- (BSP + S)(A) 405
- (BSP + SO)(A) 带状态算子的 BSP(A) 363
- BSP⊥(A) 带不可达进程的 BSP(A) 345, 347, 348
- (BSP⊥ + GC)(A) 346, 347, 349, 351, 360
- (BSP⊥ + RSE)(A) 348, 349, 350–353, 355, 359, 360, 363, 365
- (BSP⊥ + SHD)(A) 359, 360
- BSP*(A) 带前缀迭代的 BSP(A) 102, 103, 104–106, 157–159, 179, 281
- (BSP* + PR)(A) 带投影的 BSP*(A) 105, 106, 107
- BSPdt(A) 带离散相对时间的 BSP(A) 307, 308, 309–314, 334
- BSPdt*(A) 313, 314–320, 322, 326
- BSPfa(A) 399, 401
- BSPgfrec(A) 带有限守护递归的 BSP(A) 155, 156–158, 181, 186
- BSPre(A) 带就绪公理的 BSP(A) 399, 400, 401
- BSPrec(A) 带递归的 BSP(A) 112, 119–133, 145–148, 150–154, 156–158, 182, 183, 186, 189
- (BSPrec + RSP)(A) 129
- BSP_rec(A) 176, 178, 179, 183, 217
- BSP_rec(A) 带前缀迭代 220, 223, 228, 231, 408
- (BSP, \pi \square)(A) 158, 159
- BSP_+(A) 带CSP选择算子 273, 274, 275
- BSP_+(A) 257, 258, 260–262, 267–, 274, 276, 281, 287
- (BSP_+ + ABS)(A) 带抽象的 BSP_+(A) 268, 269, 270, 274, 276
- (BSP_+ + ABS + PR)(A) 274
- (BSP_+ + DH)(A) 带封装的 BSP_+(A) 271, 274, 275
- (BSP_+ + PR)(A) 带投影的 BSP_+(A) 271, 272, 275
- BSP_+^2(A) 带前缀迭代的 BSP(A) 280, 281–284
- (BSP_+^2 + CH)(A) 282, 283, 284, 348
- (BSP_+^2 + FI)(A) 282, 283
- BSP_rec(A)
- BSP_+(A) 带递归 287
- BSP_pr(A) 迹理论 395, 396, 397
- (BSP)_>(A, <) 带优先级的 BSP(A) 376, 377, 378, 381, 402
- BSPprb(A) 带概率选择的 BSP(A) 382, 383, 384–386
- MPT(A) 最小进程理论 xi, 68, 69, 70–84, 86, 89, 90, 98, 105, 107, 123, 156, 171
- (MPT + PR)(A) 带投影的 MPT(A) 94, 96, 102, 178
- MPT*(A) 带前缀迭代的 MPT(A) 105, 179
- MPT_rec(A) 带递归的 MPT(A) 122, 123, 183
- MTCP(A, γ) 通信进程最小理论 216, 217, 218, 228, 242
- TCP(A, γ) 通信进程理论 227, 228, 229, 231, 232, 234, 242, 276, 321, 322, 326, 343
- TCP(A, ∅) 无交互的 TCP 231, 234
- (TCP + FMA)(A, ∅) 带自由合并公理的 TCP 234
- (TCP + GC)(A, γ) 带受保护通信的 TCP(A, γ) 343, 344, 345, 348
- (TCP + HA)_rec(A, γ)s
- (TCP + PR)(A, γ) 带投影的 TCP(A, γ) 228
- (TCP + PR)_rec(A, ∅) 229
- ((TCP + PR)_rec + AIP)(A, ∅)
- (TCP + RN)(A, γ) 带重命名的 TCP(A, γ) 228, 234
- (TCP⊥ + GC)(A, γ) 347, 348
- (TCP⊥ + RSE)(A, γ) 361
- TCP^dt(A, γ) 319, 320, 321–327
- TCP^dt >>= (A, γ) 323, 324, 325, 326
- TCP_rec(A, θ)
- TCP_rec(A, γ) 无交互 231
- TCP_rec(A, γ) 带递归的 TCP(A, γ) 231
- (TCP^dtr + RSP)(A, γ) 330
- TCP_r(A, γ) 带静默步骤的 TCP(A, γ) 276, 277, 278–280, 284–287, 290, 294
- (TCP_r + FMA)(A, θ) 278
- (TCP_r + HA)(A, γ) 278
- ((TCP_r + HA)_rec + CFAR^b + RSP)(A, γ_s) 295
- (TCP_r + PR)(A, γ) 带投影的 TCP_r(A, γ) 286
- (TCP_r + PR)_rec(A, γ) 286
- TCP_rec(A, γ) 带递归的 TCP(A, γ) 285–287, 290, 293, 294
- (TCP_r,rec + CFAR^b)(A, γ) 293
- (TCP_r,rec + KFAR^b)(A, γ) 291
- (TCP_r,rec + RSP)(A, γ) 287
- (TCP_r,rec + RSP)(A, γ_s) 294
- TCPθ(A, <, γ) 378
- TCP(A, γ) 带优先级 378
- TCP^gr_rec(A, <, γ) 378
- TCPθ_rec(A, <, γ) 378
- TSP(A) 顺序进程理论 177, 172, 173–183, 186–189, 192–194, 225, 227, 228, 231, 232, 243, 352, 397
- (TSP + DH)(A) 带封装的 TSP(A) 192, 193
- (TSP + EI)(A) 带跳过算子的 TSP(A) 192, 193
- (TSP + IT)(A) 带迭代的 TSP(A) 179, 180, 181
- (TSP + PR)(A) 带投影的 TSP(A) 177, 178
- (TSP + PR)_rec(A) 183
- ((TSP + PR)_rec + AIP^-)(A) 188
- (TSP + RN)(A) 带重命名的 TSP(A) 193
- (TSP_1 + RSE)(A) 352, 353
- TSP*(A) 带前缀迭代的 TSP(A) 179
- TSP_rec(A) 带递归的 TSP(A) 182, 183–189, 225
- (TSP_rec + RSP)(A) 185, 186, 188

### Algebras

| 符号 | 描述 | 页码 |
|--------|-------------|-------|
| 0 | 零 | 21 |
| 0- | I((BSP + PR)(A)) 常量 | 161 |
| 0∞ | I∞((BSP+PR)(A)) 常量 | 162 |
| [0]- | I(Σ_1, E_1) 常量 | 26 |
| [0]_=≡ | M_1 常量 | 54 |
| |- | I((BSP + PR)(A)) 常量 | 161 |
| 1∞ | I∞((BSP+PR)(A)) 常量 | 162 |
| ¬ | 布尔否定 | 21, 34, 335 |
| + | 加法 | 21 |
| +- | I((BSP + PR)(A)) 函数 | 161 |
| +∞ | I∞((BSP+PR)(A)) 函数 | 162, 167 |
| ^ | 布尔合取 | 21, 34, 335 |





## 符号与记号索引

- ∨, 布尔析取 34, 335
- ⊕, 布尔异或 24
- ⊃, 布尔包含 335
- ×, 乘法 21
- ∼, 等价 25
- ≡, 有效性 23
- =A, A上的恒等 23
- =N, N上的恒等 23
- α, 赋值 22
- a→, I((BSP + PR)(A)) 函数 161
- a∞, I∞((BSP + PR)(A)) 函数 162, 167
- a→, I(Σ₁, E₁) 函数 26
- a±, M1 函数 54
- A, A的宇宙 21
- A, 代数 21
- A/∼, 商代数 25
- A1, A2, 代数 29
- B, 布尔值 21, 335
- B, 布尔代数 21, 335
- B1, 布尔代数 24, 29, 30
- [c]∼, 商代数常量 25
- C(Σ)/∼, 30
- exp., 指数函数 30, 60
- f∼, 商代数函数 25
- 假, 布尔值 21, 335
- ι, ι1, κ, 解释 22
- ια 22
- I, I((BSP + PR)(A)) 宇宙 161
- I∞, 投影序列 161
- m=, I(Σ₁, E₁) 函数 26
- m→, M1 函数 54
- M, 模型 113
- M1 = A/I1+ 54, 55, 57
- M2, T2的模型 62, 63
- N, 自然数 11, 21, 366
- N, 自然数代数 21, 22–24, 29, 30, 366
- πₙI-, I((BSP + PR)(A)) 函数 161
- πₙI, I∞((BSP + PR)(A)) 函数 162, 167
- (p0, p1, p2, ...), 投影序列 161
- Σ-代数 22
- s=, I(Σ₁, E₁) 函数 26
- s→, M1 函数 54
- succ, 后继函数 21
- T(A), 迹集 394
- tr, 迹解释 394, 397
- 真, 布尔值 21, 335
- U, 宇宙 25
- [u]∼, ∼的等价类 u 25

### 初始代数

- I((BSP + PR)(A)) 159–161
- I((BSP + PR)grrec(A)) 159, 160
- I((BSP + PR)rec(A)) 159, 160
- I(((BSP + PR)rec + AIP)(A)) 160, 161
- I(BSPrec(A)) 132
- I(Σ, E), 初始代数 26, 27, 30
- I(Σ₁, E₁) 26, 28–30

### 过程代数

- I∞((BSP + PR)(A)) 160, 161, 164–167
- I_P((BSP + A)) 167
- I_P((BSP + PR)(A)) 167
- P(BCP(A, θ))I= 218
- P(BCP(A, y))ₑ 217, 218
- P((BCP + PR)rec(A, y))ₑ 219
- P(BCP_rec(A, y))ₑ 219
- P(BSP(A))ₑ 86, 87, 88, 117, 118, 125, 125, 128, 133, 393
- P((BSP + EI + E2)(A))ₑ 130
- P((BSP + EI)(A))ₑ 193
- P((BSP + PR)(A))ₑ 100, 101, 135, 137, 159, 160
- P((BSP + PR)grfc(A))ₑ 156, 159, 160
- P((BSP + PR)rec(A))ₑ 135, 137, 159, 160
- P(BSPⁿ(A))ₑ 104, 106, 158
- P(BSPᵈⁱⁿᵗ(A))ₑ 310, 311
- P(BSPᵈⁱⁿᵗ⁺(A))ₑ 314, 316
- P(BSPᵍʳᶠᶜ(A))ₑ 155, 156
- P(BSP_rec(0))ₑ 145
- P(BSP_rec(A))ₑ 120, 121, 123, 125, 128–131, 133, 151–153, 156
- P(BSP_rec(A))ₑᵇ 158, 159
- P(BSP_r(A))ₑᵇₐᵦ 260, 261
- P((BSP + ABS)(A))ₑᵇₐᵦ 269, 270
- P((BSP + DH)(A))ₑₐᵦ 271
- P((BSP + PR)(A))ₑₐᵦ 272
- P(MPF(A))ₑ 76, 77–79
- P(TCPᵈⁱⁿᵗ >> (A, y))ₑₐᵦ 324, 325
- P(TCP_r(A, y))ₑₐᵦ 278, 279, 285, 290
- P((TCP_r + PR)(A, y))ₑₐᵦ 286
- P((TCP_r + PR)rec(A, y))ₑₐᵦ 286
- P(TCP_r rec(A, y))ₑₐᵦ 285, 290
- P(TSP(A))ₑ 175, 176
- P((TSP + IT)(A))ₑ 180
- P((TSP + PR)(A))ₑ 177
- P((TSP + PR)rec(A))ₑ 183
- P(TSPⁿ(A))ₑ 179
- P(TSP_rec(A))ₑ 182, 183

## 项代数

- A₁ 53, 54
- C(Σ), Σ上的封闭项 26, 30
- P(BCP(A, y)) 216
- P(BSP(A)) 84, 86, 394, 397, 399
- P((BSP + PR)(A)) 99, 100
- P(BSPⁿ(A)) 103
- P(BSPᵈⁱⁿᵗ(A)) 309
- P(BSPᵈⁱⁿᵗ⁺(A)) 314
- P(BSPᵍʳᶠᶜ(A)) 155
- P(BSP_rec(A)) 119, 150
- P(BSP_r(A)) 258, 267
- P((BSP_r + ABS)(A)) 269
- P(MPT(A)) 72, 75
- P((TCPᵈⁱⁿᵗ >> (A, y))) 324
- P(TCP(A, y)) 278
- P(TSP(A)) 174, 175
- P((TSP + IT)(A)) 181
- T(Σ), Σ上的项 12, 25

## 公理

- A1, 交换律 + 68, 69, 71, 277, 308, 383
- A2, 结合律 + 68, 69, 71, 277, 308, 383
- A2', 71
- A2'', 71
- A3, 幂等律 + 68, 69, 71, 174, 277, 308, 337, 344, 382
- A4, 右分配律 - 关于 + 172, 277, 320, 386
- A5, ·的结合律 172, 186, 277, 320
- A6, +的单位元 69, 174, 277, 337, 344, 383
- A6DR, A6 离散相对时间 308
- A7, ·的'零'元素 172, 277, 319
- A7DR, A7 离散相对时间 320
- A8,9, ·的单位元 172, 277
- A8DR, A8 离散相对时间 320
- A9DR, A9 离散相对时间 320
- A10, 动作, 前缀, 顺序组成 172, 277, 319
- A10DRa-, A10 离散相对时间 320
- AA3, 幂等律 +, 概率 383
- AIP, 近似归纳原理 134, 135, 137, 140, 144, 145, 156, 159–161, 165–168, 183, 219, 286
- AIP-, 受限AIP 137, 140, 144, 145, 148, 156, 158, 160, 166, 168, 183, 188, 219, 229, 286
- ATS, 任意时间片 313
- B, 分支公理 256, 277, 280, 380
- CFARb 集群公平抽象规则 291, 293, 294–297, 299
- CH, 混沌公理 283
- CM1–6, 交换合并 | 204, 207, 277
- CM1.3–9DR, |, 离散相对时间 320
- CM2, |关于+的分配律 320
- CQ1–6, 选择量化 Σₙ 371
- CS1.2, 计算-模拟公理 405
- CT1.2, 计算-迹公理 405
- D1–4,6,7DR, 封装, 离散相对时间 320
- D1–5, 封装 ∂H 190, 277
- DS, ∂H关于+的分配律 320
- DA, 可延迟动作 313
- DD, 可延迟死锁 313
- DRTA, 离散相对时间公理 313
- DRTF, 离散相对时间事实 308
- DRTIF, DR时间迭代事实 313
- DT, 可延迟终止 313
- EI–5, 跳过 ε₁ 191
- EA3, 幂等律 1, 概率 383
- FA, 失败公理 399
- FI, FI公理 282, 283
- FMA, 自由合并公理 213, 224, 234
- FT, 失败-迹公理 405
- GC1–6, 守护命令 φ :→ 336
- GC7–10, 守护命令 φ :→ 343
- GC7, 守护命令, 顺序组成 352
- GC8, 守护命令, 左合并 353
- GC9S, 带信号的GC9 353
- GC10, 守护命令, 封装 353
- HA, 握手公理 214
- IP1, 2, 不可达进程 ⊥ 345
- IP3–7, 不可达进程 ⊥ 348
- IP3, 不可达进程, 顺序组成 352
- IT1–3, 迭代 * 180
- KFARb Koomen's 公平抽象规则 289, 290–295, 299, 381
- KFARb 289
- KFARb 289, 290, 294
- LM1–3,5–7DR, 左合并, 离散相对时间 320
- LM1–4, 左合并 || 204, 277
- LM4, ||关于+的右分配律 320
- M, 合并公理 204, 212, 277, 320, 386
- PA1–4, Peano公理 13, 49
- PA5, 6, Peano公理 17
- PI1, 2, 前缀迭代 a*– 103, 178
- PI3, 前缀迭代 a*– 179
- PR1–5, 投影 xₙ 93, 177
- PR6, 投影, 抽象 272
- PRB1–4, 概率 ⊩ₚ 383
- PRI1–8, 优先级 θ 377
- R, 递归 112
- RDP, 递归定义原理 124, 125, 129, 133, 140, 144, 145, 156, 158–161, 164–166, 168, 183, 219, 285
- RDP-, 受限RDP 133, 140, 144, 145, 156, 158–160, 166–168, 183, 219, 285
- RE, 就绪公理 399
- RN1–4, 重命名 ρ_f 190
- RS, 就绪-模拟公理 405
- RS1–7, 根信号 rs 353, 360
- RSE1–7, 根信号发射 φᵃ 349
- RSE8, 根信号发射, 顺序组成 352, 353
- RSE9–11, 根信号发射 φᵃ₋ 353
- RSP, 递归规范原理 128, 129–133, 140, 144, 145, 148, 156, 158–160, 166–168, 183, 185, 186, 188, 219, 222, 224, 226, 233, 285, 287, 294, 295, 330
- RT, 就绪-迹公理 405
- RTO1–5, 相对超时 v 320
- S, 模拟公理 405
- SC1, 交换 | 204, 206, 277, 320
- SC2, ||的单位元 204, 206, 276, 277, 320
- SC3, 标准并发 204, 205, 206, 212, 276, 277
- SC3DR, SC3 离散相对时间 320
- SC4, ||的结合律 204, 206, 276, 277, 320
- SC5, |的结合律 204, 206, 276, 277, 320
- SC6, 7, 标准并发 204, 206, 276, 277, 320
- SC8, 标准并发 228, 276, 277
- SC8DR, SC8 离散相对时间 320
- SC9, 10, 标准并发, 抽象 276, 277, 279, 280
- SH1–7, 移位算子 n >> 324
- SHD1–5, 信号隐藏 P Δ₋ 360
- SO1–8, 状态算子 λ_Bᵛᵐ 363
- TI1–5, 抽象 τᵢ 268, 277
- TITI, 时间迭代 时间迭代 313
- TR, 迹公理 395, 397

## 等式理论

- |–, 可推导性 13, 14
- ≡, 项上的语法恒等 12, 14
- 0, 常量符号 11, 13, 17, 31, 49
- a, 二元符号 11, 13, 31, 49
- B(Σ₁), 基本Σ₁项 15
- C(Σ), 封闭Σ项 12
- C(T), 封闭T项 72
- e, 二元符号 17, 60
- E, 方程集 12
- Fun, 等式理论 20
- m, 二元符号 11, 13, 17, 31, 50
- P(t), 项上的性质 16
- ρ, 替换 12
- s, 一元符号 11, 13, 17, 31, 49
- s*(0), 基本Σ₁项 15
- (Σ, E), 等式理论 12
- Σ, 签名 11, 12, 22, 31
- Σ-项, Σ上的项 12
- Σ₁, 签名 11, 12, 15, 22
- τ[σ], 替换 13
- T = (Σ, E), 等式理论 13, 26–28
- T-项, 理论T的项 69
- T(Σ), Σ上的项 12, 25
- T(Σ, V), V和Σ上的项 12




## 符号与记法索引

### 过程代数
- \(T_1 = (\Sigma_1, E_1)\)，等式理论 12, 13, 17, 18, 20, 24, 26, 30, 31, 48, 52-58, 61, 62
- \(T_2 = (\Sigma_2, E_2)\)，等式理论 17, 18, 19, 21, 30, 58, 60-63
- \(V\)，变量集 12
- \(\bar{a}\)，共轭动作 242
- ACP xi, 9, 19, 107, 152, 168, 242, 298, 318
- ATP 334
- BPA 107, 194
- BPA\(_\delta\) 107
- CCS xi, 6, 7-9, 64, 65, 107, 125, 152, 168, 242, 280, 298, 299, 334, 391
- CIRCAL 9
- CSP xi, 7, 9, 65, 107, 168, 228, 229, 234, 242, 272-274, 299, 334, 400
- \(\delta\)，无动作 107
- \(\epsilon\)，空进程 107
- LOTOS 334
- \(\mu\)CRL 367, 374
- mCRL2 xii, 374
- MEIJE 9
- MPA 107
- nil，无动作 107
- PA 8, 242
- SCCS 9
- SKIP，空进程 107
- \(\tau\)，无声动作 6, 242, 245
- TCSP 7

### 过程理论

#### 一般记法
- (+s)，可选 s-和项 140
- \(\perp\)，错误消息 236
- \(\perp\)，S 中不可达状态 362
- \(\emptyset\)，空通信函数 198, 199, 213
- < \(\subseteq A^2\)，优先序 376
- \(\le\)，和项关系 71
- \(t_i \parallel_i t_i\)，广义通信合并 210
- \(t_i \parallel_i t_i\)，广义合并 210
- \(\forall n \phi\)，全称量化 367
- \(a, b, c\)，A 中的动作
- \(A\)，动作集 68, 408
- \(A_* = A \cup \{\tau\}\) 256
- \(action : A \times S \to S\)，动作函数 362
- \(a(v)\)，参数化动作 368
- Bag 223, 226
- Buf1 220, 221
- Buf1\(_{io}\) 235
- Buf\(_{Iomob}\) 387
- Buf2 221, 222, 226, 293
- \(\gamma : A \times A \to A\)，通信函数 197, 198, 203, 204, 205, 214, 216, 228, 229, 277, 320, 324, 325, 343, 344, 348, 353, 356, 408, 409
- \(\gamma_S : A \times A \to A\)，标准通信函数 200, 221
- \(C\)，簇 291
- \(CA\)，核心动作 408
- Counter 188, 229
- Counter2 226, 229
- \(d\)，数据元素 (\(d \in D\)) 146
- \(d0, d1\)，帧 236
- \(D = \{d_1, d_2, \cdots, d_n\}\)，数据元素 146
- \(\exists n \phi\)，存在量化 367
- \(E\)，递归规范 110
- effect : \(A \times S \to S\)，效应函数 362
- φ . ψ . FB 中的命题公式
- f : \(A \to A\)，重命名函数 189
- F = {d0, d1 | d ∈ D}，帧 236
- FB，命题公式 336, 367
- FN，自然数公式 367
- H ⊆ A，封装动作 189, 271
- ik，内部动作 289
- I ⊆ A，隐藏/跳过动作 191, 268
- K, L，通道 235
- μt.E 119
- μX.E 112, 168
- μX.t 168
- m，M 中的机器
- M，机器集 362
- ν, μ，FN 中的自然数公式 367
- \(P, P_1, P_2, \ldots\)，P 中的命题变量
- P，命题变量 335, 367
- p?d，在 p 接收 d 200
- p!d，在 p 发送 d 200
- p?d，在 p 通信 d 200
- Queue1 231, 233, 298, 366
- Queue2 232, 233, 234
- Queue3 235
- Queue4 366
- R，接收者 235
- Rec，递归规范 112
- s，S 中的状态
- \(\sum_{i \in I} t_i\)，广义选择 135
- S，发送者 235
- S，状态空间 362
- sig : \(S \to FB\)，状态信号 362
- Spring 344
- Stack 364
- Stack1 146, 148, 185, 351
- Stack2 184, 185, 188
- Stack3 188
- Stack4 188
- t，内部动作 236, 240, 241
- U(C)，簇出口 292
- Vr，递归变量 110
- Vk(E)，E 中的递归变量 110
- \(X, X_i, Y, Z\)，递归变量 110
- (X | E) 168
- X = t，递归方程 110
- X(v)，参数化递归变量 368

#### 常量
- bottom，不可达进程 345, 347, 348, 349, 352, 353, 360, 363
- 0，任意时间片死锁 313, 315, 319, 320
- 0，无动作，死锁 68, 69, 74, 93, 107, 172, 190, 191, 204, 228, 268, 274, 277, 283, 336, 339, 345, 347, 353, 360, 363, 377, 383, 385
- 0，当前时间片时间停止 308, 309, 313, 320, 324
- 1，任意时间片终止 313, 315, 320, 327
- 1，空进程 81, 82, 84, 93, 107, 172, 180, 190, 191, 204, 213, 214, 268, 274, 277, 339, 347, 353, 360, 363, 377, 383, 385, 405
- \(\perp\)，当前时间片终止 308, 309, 313, 320, 324, 327
- \(X\)，递归常量 112, 120

#### 一元算子
- *-*，迭代 180, 184
- __, n-次顺序组成 174
- ⌊__⌋，n-次并行组成 218
- !_!，复制 227
- a...，动作前缀 (\(a \in A\)) 68, 69, 74, 93, 172, 190, 191, 204, 256, 268, 274, 277, 339, 345, 347, 353, 360, 363, 377, 383, 385, 395, 399, 405
- a...，任意时间片动作前缀 (\(a \in A\)) 313, 315
- a=...，当前时间片动作前缀 (\(a \in A\)) 308, 309, 313, 324
- a^n，前缀迭代 (\(a \in A\)) 103, 179
- a^{\boxplus}...，正迭代 (\(a \in A\)) 107, 159
- a^n...，n-次动作前缀 (\(a \in A\)) 105, 107
- \(\partial_H\)，封装 (\(H \subseteq A\)) 190, 192, 193, 194, 201, 204, 205, 214, 218, 270, 274, 277, 320, 325, 326, 327, 343, 348, 353, 356
- \(\epsilon_1\)，跳过算子 (\(I \subseteq A\)) 191, 192, 193, 245
- \(\theta\)，优先算子 377, 381
- \(\phi: ...\)，守护命令 (\(\phi \in \mathbf{FB}\)) 336, 339, 341, 343, 344, 347, 349, 352, 353, 360, 363, 371
- \(\phi^{a...}\)，根信号发射 (\(\phi \in \mathbf{FB}\)) 349, 351, 352, 353, 360, 363
- \(\mathcal{V}_x^m\)，状态算子 (\(m \in M\)，\(s \in S\)) 363, 364
- \(v\)，当前时间片超时 320, 324, 325, 326, 327
- \(n >> ...\)，移位算子 (\(n \in \mathbf{N}\)) 324, 325
- \(\pi_x\)，投影 (\(n \in \mathbf{N}\)) 93, 99, 101, 134, 145, 177, 178, 226, 271, 272, 274, 405
- \(P \Delta...\)，信号隐藏 (\(P \in \mathbf{P}\)) 360, 361
- \(\rho_f\)，重命名 (\(f: A \to A\)) 190, 193
- \(rs\)，根信号算子 353, 356, 360, 361
- \(\sigma...\)，时间前缀 308, 309, 313, 320, 324, 327
- \(\sigma^a...\)，时间输入前缀 313, 315, 317, 320, 324, 327
- \(\sigma^{a...}\)，n-次时间前缀 308
- \(\sum_n...\)，选择量化 (\(n \in \mathbf{N}\)) 369, 371, 372
- \(\tau...\)，\(\tau\)-前缀 246, 256, 274, 277, 279, 282
- \(\tau_i\)，抽象 (\(I \subseteq A\)) 240, 246, 268, 269, 272, 274, 277, 279, 287-289, 294, 295, 298, 299, 381
- \(\tau^*\)，\(\tau\)-前缀迭代，发散 282-284

#### 二元算子
- +，替代组成，选择 8, 68, 69, 74, 84, 93, 103, 172, 180, 190, 191, 204, 213, 214, 256, 268, 274, 277, 308, 309, 313, 320, 324, 336, 339, 345, 347, 349, 353, 360, 363, 371, 377, 383, 385, 395, 399, 405
- ·，顺序组成 171, 172, 175, 179, 180, 228, 234, 277, 320, 325, 327, 343, 348, 352
- ||，合并 195-199, 201, 202, 204, 205, 214, 215, 216, 218, 234, 277, 279, 320, 325, 327, 341, 344, 356, 360
- ||CCS，CCS 并行组成 280
- ||LS，CSP 并行组成 229, 234
- ||L，左合并 202, 204, 214, 216, 218, 228, 234, 242, 277, 279, 320, 325, 327, 343, 348, 353, 356
- |，通信合并 202, 203, 204, 213, 214, 216, 242, 277, 279, 320, 325, 327, 343, 344, 348, 353, 356
- □，内部选择 (CSP) 272-274
- ○，外部选择 (CSP) 272-274
- ⊔，左外部选择 (CSP) 273, 274
- ⊕p，概率选择 (p ∈ (0, 1)) 383, 385
- θ，优先算子 377, 381
- ⇢，归约关系 32
- Cnf，重写规则 33
- R，重写规则 31
- (S, R)，项重写系统 31, 32
- (t1, t2)，重写规则 31
- t1 → t2，重写规则 31
- TRS1 = (S1, R1) 31, 32

### 迁移系统

#### 一般记法
- [[.]]，项的迁移系统 266
- (. )，迁移系统的项 263
- ~v，一致性 346
- (~v)↓，终止 338
- ↓，终止，最终状态 35, 49
- ↓，无终止选项 36
- ↓n，定时终止 305
- ~~ ，可能的延迟 304, 305
- ~~ ，概率迁移 384
- ~~n，时间刻度 305
- →，迁移集 35
- →*，可达性 36, 305
- ⇒，带 r-步的可达性 247
- ≅，同构 262
- ≅，双模相似 41, 253, 342, 346
- ≅，概率双模相似 385
- ≅b，分支双模相似 249, 253
- ≅tb，根分支双模相似 252, 253
- ≅t1，定时双模相似 306
- →1，迁移，1-步 49
- →a，迁移，a-步 36
- √， 108
- a/，无 a-步 36
- ω(a)， 248
- n-a，定时 a-步 304

### 重写
- →，一步归约 31



σ*s, 可通过 σ 达到 37

v.a.v', 动作-效应步骤 338

⟨., v⟩ →a ⟨., v'⟩,

动作-效应步骤 338

[0]±±, M1 常量 54

l, 标签 48

a-步骤 36

a±±, M1 函数 54

A1, 变换系统的代数 53, 54

BV, 布尔赋值集合 338

C, 颜色集合 47

Di = ⟨Σi, Ri⟩, 演绎系统 58

effect : A × BV → BV,

效应函数 338

Φ, 前提 51

L, 标签集合 35, 246

μ, 概率分布函数 384

m±±, M1 函数 54

M1 = A1/≡ 54, 55, 57

M2, T2 的模型 62, 63

NV, 自然数赋值集合 367

ψ, 公式, 结论 51

R, (一般) 关系

R, 双模拟 40

R, 分支双模拟 248

R, 演绎规则 51

σ, 轨迹 394

σ↓, 接受轨迹 394

(σ, menu()), 就绪对 397

[σ, X], 失败对 398

s±±, M1 函数 54

(Σ, R), 演绎系统 51

(S, L, →, ↓), 变换系统空间 36

(S, L, →, ↓, ⇝), 定时变换系统空间 305

S, 状态集合 35

τ, 静默步骤 246, 298

v, v' : P → B, 赋值 337

### 演绎系统

TDS(BCP(A, γ)) 216

TDS(BCP⊥ + RSE)(A, γ),

效应 356

TDS(BCP_rec(A, γ)) 219

TDS(BSP(A)) 84

TDS((BSP + CQ)(A), 效应) 372

TDS((BSP + DH)(A)) 192

TDS((BSP + EI)(A)) 192

TDS((BSP + GC)(A), 效应) 339

TDS((BSP + GC)(A), 效应)对 372

TDS((BSP + PR)(A)) 99

TDS(BSP + RN(A)) 190

TDS((BSP + SO)(A), 效应) 363

TDS(BSP⊥ + GC)(A), 效应) 347

TDS((BSP⊥ + RSE)(A), 效应) 351

TDS(BSP⊥ + SHD)(A), 效应) 361

TDS(BSP*(A)) 103

TDS(BSPdat(A)) 309

TDS(BSPpar(A)) 315

TDS(BSP_rec(A)) 120

TDS(BSPr ⊓ ⊔(A)) 273

TDS((BSPr + ABS)(A)) 269

TDS(BSPr + PR)(A)) 272

TDS(BSP0(A, ⇢)) 377

TDS(BSPprb(A)) 385

TDS(MT(A)) 74

TDS(T), T 的演绎系统 73

TDS((TCP + GC)(A, γ), 效应) 344

TDS(TCP^dim* >> (A, γ)) 325

TDS(TSP(A)) 175

TDS((TSP + IT)(A)) 180

TDS((TSP_⊥ + RSE)(A), 效应) 352

TDS(TSP_rec(A)) 182

# 作者索引

### A

- Aceto, L. 65, 107, 108, 299, 391
- Andova, S. 391
- Austry, D. 9
- Azzorra, A. 334

### B

- Baeten, J.C.M. xi, 8-10, 34, 53, 65, 68, 107, 108, 168, 169, 194, 232, 242, 243, 285-287, 290, 291, 293, 299, 310, 314, 318, 319, 326, 333, 334, 352, 374, 377, 391, 410
- Bakker, J.W. de 8, 108, 168, 169
- Bartlett, K.A. 243
- Basten, T. 250, 299, 410
- Bekič, H. 5, 6, 242
- Bergstra, J.A. 8, 9, 64, 107, 108, 165, 168, 169, 181, 194, 225, 231, 232, 242, 243, 274, 285-287, 290, 298, 299, 318, 333, 352, 374, 377, 381, 391, 400, 410
- Bethke, I. 108
- Birkhoff, G. 1
- Bloom, B. 107, 391
- Bosscher, D.J.B. 187
- Boudol, G. 9
- Bradfield, J.C. xii
- Bravetti, M. 168, 242, 299
- Brookes, S.D. 7, 299
- Broy, M. 243
- Burris, S. 34

### C

- Christensen, S. 242
- Cleaveland, R. 391
- Copi, I.M. 108
- Corradini, F. 194, 334

### D

- D'Argenio, P.R. 299
- D'Ottenzio, D. 334
- de Frutos, D. 334
- de Simone, R. 9
- Dervish, B.T. 243
- Dershowitz, N. 97
- Dijkstra, E.W. 7, 374

### E

- Elgot, C.C. 108

### F

- Floyd, R.W. 5
- Føkkink, W.J. 8, 65, 102, 106, 108, 181, 194, 299
- Francez, N. 299

### G

- Glabbeek, R.J. van 65, 107, 168, 169, 194, 242, 243, 298, 299, 410
- Gödel, K. 33
- Gorrieri, R. 410
- Grabmayer, C.A. 194
- Gries, D. 5
- Groote, J.F. 65, 299, 367, 374

### H

- Halpern, J.Y. 243
- Harwood, W.T. 243
- Heijenoort, J. van 12, 33
- Hennessy, M. 7-9, 65, 107, 242, 299, 334, 410
- Hoare, C.A.R. xi, 5, 7, 9, 65, 107, 168, 194, 228, 234, 242, 243, 272, 299
- Hussman, H. 116

### I

- Ingólfsdóttir, A. 108
- Inverardi, P. 334

### J

- Jackson, M.I. 243
- Jones, C. 5, 242
- Jonsson, B. 391
- Jouannaud, J.-P. 33, 97

### K

- Khadim, U. 374
- Klee, S.C. 108
- Klop, J.W. 8, 9, 32, 34, 64, 107, 108, 165, 168, 169, 194, 225, 231, 242, 243, 274, 285-287, 290, 298, 299, 318, 377, 391, 400
- Koomen, C.J. 299
- Koymans, C.P.J. 107, 194, 242, 243
- Kranakis, E. 168

### L

- Lamport, L. 327
- Larene, C. 410
- Larsen, K.G. 243, 391
- Linz, P. 2, 64, 149, 156, 168, 181
- Lüttgen, G. 391
- Lutting, S.P. 299, 372, 374

### M

- MacLane, S. 1
- Markovski, J. 391
- Matthijssen, A. 374
- Mauw, S. 168, 374
- McCarthy, J. 4
- Middelburg, C.A. 333, 374
- Milne, G.J. 6, 9, 168
- Milner, R. xi, 6-9, 64, 65, 107, 125, 168, 194, 242, 243, 280, 298, 389, 391
- Moller, F. 201, 334
- Mousavi, M.R. 34, 65, 242, 318, 326, 333
- Mulder, J.C. 168, 243
- Muñoz, M. 33

### N

- Natarajan, V. 391
- Nicollin, X. 334

### O

- Oguztuzun, H.M. 65
- Olderog, E.-R. 274, 299, 400
- Osborne, M. 47
- Owicki, S. 5

### P

- Park, D.M.R. 65
- Parrow, J. 9, 299
- Peano, G. 12
- Plotkin, G.D. 5, 65
- Ponso, A. 108, 181, 194, 299, 367, 374, 381, 391
- Pratt, V.R. 243

### Q

- Quemada, J. 334

### R

- Ray, M.J. 243
- Reed, G.M. 334
- Regan, T. 334
- Reniers, M.A. 34, 65, 242, 299, 318, 319, 326, 333, 334
- Roscoe, A.W. 7, 299, 334
- Rubinstein, A. 47

### S

- Sangiorgi, D. 389, 391
- Sankappanavar, H.P. 34
- Scanlbery, R.A. 243
- Schneider, S.A. 334
- Scott, D.S. 4
- Sewell, P. 108, 181
- Sifakis, J. 334
- Skou, A. 391
- Smullyan, R. 38
- Stirling, C. xii
- Stockton, F. 38
- Strachey, C. 4

### T

- Tiuryn, J. 243
- Tofts, C. 334
- Trčka, N. 299
- Troeger, D.R. 180
- Tucker, J.V. 243, 391

### U

- Usenko, Y.S. 132, 168, 374

### V

- Vaandrager, F.W. 107, 243, 291, 293, 298, 299, 391, 410
- Veltink, G.J. 374
- Vereijken, J.J. 334
- Verhoef, C. 53, 60, 65, 108, 168, 310, 314, 326, 352, 377, 378
- Vrancken, J.L.M. 107, 194, 242

### W

- Walker, D.J. 299, 389, 391
- Weerdenburg, M. van 374
- Weijland, W.P. xi, 8, 9, 34, 68, 108, 168, 194, 242, 290, 291, 293, 299, 318, 391, 410
- Wilkinson, P.T. 243
- Winskel, G. 242
- Wright, J.B. 108

### Y

- Yi, Wang 334, 391

### Z

- Zuck, L.D. 243
- Zucker, J.I. 8, 108, 168, 169
- Zwaag, M.B. van der 381, 391

# 主题索引

| A | 参数化 |
| :--- | :--- |
| 抽象 1, 240, 242, 245, 246, 268, 272, 275, 276, 285, 294, 295, 297, 299, 358, 380, 381 | 368, 369, 372, 373 |
| 应用于可定义的进程 287 应用于有限定义的进程 287 | 放置 390 |
| 公平 284 | 接收 200, 390 |
| 来自守卫 284 | 发送 200, 390 |
| 不稳定发散的 295 | - 的集合 68 |
| pre- 294 | 静默的, 参见静默动作 |
| ACP 参见符号索引 | 结构化的 338 |
| 动作 I, 35 | 无定时的 304, 307 |
| 原子的 68 | 动作常量 107, 318 |
| 开始/结束的 196, 408 | 动作执行 195, 302, 304, 342 |
| 通信的 -s 197 | 动作函数 362, 365 |
| 通信 198, 200 | 动作排序 301 |
| 共轭的 242 | 动作前缀 68, 69, 172, 196, 246, 313, 337 |
| 核心 408 | 当前时间片 307 |
| 可延迟的 312, 313 | n-折 105 |
| 离散的 1 | 代数 1, 21, 22 |
| 持续的 409 | $\Sigma$- 22 |
| 获取 390 | 初始的, 参见初始代数 |
| 交错的 -s 195 | 可计数可计算进程的 151-153, 156 |
| 内部的 236, 240, 282, 295 | 有限自动机的 157, 181 |
| 多- 303, 390, 408 | 正则表达式的 181 |
| 可观察的 251 | 正则进程的 155, 156 |
| | 变换系统的 52-54, 75 |

变换系统的 P(BSP(A))
394, 398, 399

进程, 参见进程代数

商, 参见商代数

项, 参见项代数

通用的 1, 34

通信进程代数 xi

ALGOL 5

Alice 205

α 转换 371

交替位协议 235, 241, 243, 295, 299, 374

替代组成 8, 68, 69, 250, 349, 369, 382

68, 307 的单位元

参数化的 335

近似 134

近似归纳原理 (AIP) 134, 另参见符号索引

结合律 68

顺序组成的 172, 174, 186

ATP 334

自动机理论 2, 44, 156, 181, 187

自动机 35, 38, 64

有限的 44, 157, 181, 188

有限非确定性的 157

公理 12, 49, 51, 111

条件的 288, 293, 404

公理规则 13, 370

公理模式 93, 204

公理化

完备的 28

有限基完备的 - 用于迭代 108

基完备的 28, 34

BCP(A, ||) 的 216

通信进程的 201

完成模拟等价的 405

完成轨迹等价的 397, 405

失败轨迹等价的 405

并行组成的 242

可能世界等价的 407

就绪模拟等价的 406

就绪轨迹等价的 405

模拟等价的 405

分割双模拟等价的 409

ST-双模拟等价的 410

T(A) 的 397

轨迹等价的 397

正确的 23

标准并发公理 204, 207, 227, 243, 276

### B

袋 222, 223, 225, 226, 243, 408

基础进程代数 107

带无动作 107

行为 I

分支 68

死锁 396, 398, 400, 401

高优先级 376

低优先级 376

操作的 35

被抢占的 376

顺序的 212

终止 40, 70, 202

时序 310

无界深度的 102

绑定 369, 389

饼干盒 226

双模拟性 3, 40, 41-47, 52-54, 75, 81, 157, 201, 218, 336, 341, 344, 346, 393, 398, 403, 404, 407, 409

分支 参见分支双模拟性




## 主题索引

- 正交 381, 391
- 概率的 385, 386
- 与 - 概念的关系 253
- 根化弱 256, 267, 298
- 强 247, 258, 275, 317, 342
- 定时的 306, 317
- 弱 255, 298
- 双模拟 40, 42, 44-47, 64, 91, 118, 341, 346
- 分支 248, 250, 251, 254
- 博弈特征 65
- 最大 - 关系 47
- 概率的 385, 386, 391
- 根化分支 252, 254
- 根化弱 255
- 分割 409, 410
- ST 409, 410
- 步 408
- 强 251
- 定时的 306
- 弱 255
- 双模拟等价 40
- 阻塞 189
- 发送/接收动作 201
- 阻塞终止 337
- Bob 205
- 布尔值 21, 335, 367
- 有界性 105
- 分支公理 256
- 分支双模拟等价 247, 248, 249-251, 254, 255, 283, 299, 381
- 根化 247, 251, 253-256, 258, 262, 273, 299
- 根化 - 带显式发散 282, 283
- 半- 299
- 带显式发散 282, 283, 299
- 分支度 168
- 分支结构 40, 70, 401
- 广播 390
- 缓冲区 197, 220, 356, 361, 362
- 移动的 387, 389
- n位的 226
- 一位的 220
- 一位的 220, 226, 232, 235, 295, 357, 387
- 终止 226
- 二位的 221, 222, 293, 358
- 缓冲区 358, 364, 365
- C 3
- 计算 3
- 通信计算过程 xi, 6
- 汽车 387, 389
- 载体集 21
- CCS 参见符号索引
- 基本 xi, 7, 107
- 展开律 280
- 并行组成 280
- 定时扩展 334
- 信道 200, 303, 389
- 混沌 282, 283, 348
- 混沌公理 283
- 选择 65, 68, 69, 196, 303, 307, 375
- 另见选择组成
- CSP 算子 272
- 外部 272-274, 299
- 公平 297
- 广义 135
- 内部 272
- 左外部 273
- 时刻 40, 113, 172, 202, 288, 401
- 非确定性 40, 65, 70, 236, 272, 288, 382
- 在自然数上 369
- 概率的 382-384
- 选择量化 366, 371, 373, 374, 382
- 选择量词 369
- CIRCAL 9
- 时钟 302
- 闭项 12, 52, 72, 266
- 簇 291, 292, 293
- 保守的 292, 293
- 有限保守 293
- 簇公平抽象规则 291
- 共名 6
- 咖啡机 109
- 颜色 47
- 着色 47, 255, 262
- 规范的 262
- 一致的 47
- 通信序列进程 xi, 7
- 通信 9, 196-198, 200-202, 205, 231, 242, 324, 353, 356, 361, 362, 378, 409
- 结合的 197
- 非对称的 390, 391
- 异步的 197, 355, 389-391
- 二元的 198, 199, 213
- 交换的 197
- 强制的 201, 205
- 握手 198
- 高阶的 198, 199
- 单位元 242
- 在 CCS 中 242
- 在 CSP 中 242
- 残留迹 298
- 标准的 200
- 对称的 389
- 异步的 197, 221, 358, 389
- 三元的 198, 199
- 带无动作步 276, 280
- 带守护命令 343
- 带空进程 205, 206, 220
- 通信信道 197
- 通信函数 197, 198, 203, 347, 353, 355, 408, 409
- 信号 358
- 标准的 200, 221, 242, 390
- 通信链路 387
- 通信合并 202, 203, 213, 321, 355, 390
- 交换律 203
- 广义的 210
- 单位元 210
- 通信网络 200, 227, 241, 387
- 交替比特协议 235
- 通信协议 235, 241, 295, 298
- 通信关系 408
- 通信迹 6
- 交换律 68
- 比较并发语义 43, 65
- 完成迹集 396
- 完备性 28
- ω- 28
- ω- of ((BSP+PR)rec+AIP)(A) 168
- ω- of (TCP + FMA)(A, 0) 234
- 基-, 参见基完备性
- 数据类型理论的完备性 372
- 可计算性 149
- 结论 51, 53
- 并发理论 3, 4, 40, 168, 397
- 条件的 336, 348, 349, 353, 367, 另见守护命令
- 冲突关系 408
- 汇合性 32
- 同余 25, 30, 53, 54, 75, 250
- 对于选择组成 250
- BCP(A, y) 的结果 216
- BSP(A) 的结果 86
- (BSP + GC)(A) 的结果 342
- (BSP + PR)(A) 的结果 100
- BSP*(A) 的结果 103
- BSP†(A) 的结果 310
- BSPdit†(A) 的结果 314
- BSPrec(A) 的结果 119
- BSP†(A) 的结果 258
- (BSPr + ABS)(A) 的结果 269, 275
- BSP*(A) 的结果 283
- BSPprb(A) 的结果 386
- 失败等价的结果 398
- MPT(A) 的结果 75, 81
- 就绪等价的结果 398
- TCPdit† => (A, y) 的结果 324
- TCP†(A, y) 的结果 278, 280
- TSP(A) 的结果 175
- (TSP + IT)(A) 的结果 180
- (TSP + PR)(A) 的结果 177
- TSP*(A) 的结果 179
- 同余定理 54, 62, 258
- 猜想 182
- 保守扩展 18
- 等式的 59
- 操作的 58, 59-61, 98
- 保守基扩展 18, 34, 61
- 保守性 34, 61, 63, 65, 108
- TSPrec(A) 的猜想 182, 189
- 等式的 58
- 定时进程理论的保守性 304
- BCP†(A, y) 的保守性 217, 218
- (BCP_|| + RSE)(A, y) 的保守性 355
- BCPrec(A, y) 的保守性 219
- BSP†(A) 的保守性 83
- (BSP + CQ)(A) 的保守性 372
- (BSP + GC)(A) 的保守性 342
- (BSP + PR)(A) 的保守性 96
- (BSP + PR)_rec(A) 带递归原则的保守性 144, 145
- (BSP + RN)(A) 的保守性 189
- BSP_||(A) 的保守性 345
- (BSP_|| + GC)(A) 的保守性 347
- (BSP_|| + RSE)(A) 的保守性 351, 360
- BSP*(A) 的保守性 104
- (BSP* + PR)(A) 的保守性 106
- BSPdit†(A) 的保守性 308
- BSPdit†(A) 的保守性 314, 318
- BSP_rec(A) 的保守性 122
- BSP*_rec(A) 的保守性 158
- BSP†_rec(A) 的保守性 257, 258
- (BSP_|| + RSE)(A) 的保守性 275
- (BSP_|| + ABS)(A) 的保守性 269, 275
- (BSPr + DH)(A) 的保守性 271, 275
- (BSPr + PR)(A) 的保守性 271, 275
- BSPσ(A, <) 的保守性 377
- BSPrb(A) 的保守性 382
- MPT*(A) 的保守性 105
- (MPT + PR)(A) 的保守性 96, 102
- MPT_rec(A) 的保守性 123
- MTCP(A, y) 的保守性 218
- T2 的保守性 18, 61, 62
- TCP(A, y) 的保守性 227, 234
- (TCP + GC)(A, y) 的保守性 345
- TCPdit† => (A, y) 的保守性 326
- TCP†(A, y) 的保守性 276, 280
- TSP(A) 的保守性 176
- (TSP + IT)(A) 的保守性 181
- (TSP + PR)(A) 的保守性 178
- (TSP + RN)(A) 的保守性 193
- (TSP_|| + RSE)(A) 的保守性 353
- TSP*(A) 的保守性 179
- TSP_rec(A) 的保守性 182
- 操作的 58-60, 64
- 一致性谓词 346, 347
- 常量 11, 22, 111
- 上下文规则 14, 25, 370
- 协作
- 异步的 389
- 同步的 390, 391
- 可数集 149
- 计数器 148, 188, 226
- 临界区 328, 333
- CSP 参见符号索引
- 选择算子 272, 299
- 并行组成 228, 400
- 理论 7
- 定时扩展 334
- 循环 74, 98, 181, 288, 289, 291

## D

- 数据 335, 374
- 数据类型 335, 336, 366, 372
- 布尔 367
- 等式理论 367
- 有限的 335
- 无限的 335
- 自然数 367
- 不可数的 335
- 死锁 7, 43, 47, 69, 89-92, 108, 191, 214, 242, 245, 246, 360, 396, 398, 400, 401
- 任意时间片 312
- 在 BSP(A) 中 89, 90-92
- 在 (BSP + DH)(A) 中 193
- 在 (BSP + EI)(A) 中 193
- 可判定性 33, 372
- 推导规则 49, 51, 53
- 对于动作前缀 408
- 对于参数化动作 368
- 对于参数化递归 369
- 对于递归 168
- 格式 352
- 源依赖的 59, 60
- 推导系统 51, 52-54, 58-60, 63, 64, 73, 352
- 对于 BCP(A, y) 216, 218
- 对于 (BCP_|| + RSE)(A, y) 356
- 对于 BCP_rec(A, y) 219
- 对于 BSP(A) 84
- 对于 (BSP + CQ)(A) 372
- 对于 (BSP + DH)(A) 192
- 对于 (BSP + EI)(A) 192
- 对于 (BSP + GC)(A) 338, 339, 340
- 对于 (BSP + PR)(A) 99
- 对于 (BSP + PR)_rec(A) 146
- 对于 (BSP + RN)(A) 190
- 对于 (BSP + SO)(A) 363
- 对于 (BSP_|| + GC)(A) 346, 347
- 对于 (BSP_|| + RSE)(A) 351
- 对于 (BSP_|| + SHD)(A) 361
- 对于 BSP*(A) 103
- 对于 BSP^dt(A) 309
- 对于 BSP^dtf(A) 315
- 对于 BSP_rec(A) 120
- 对于 BSP_||(A) 258, 266
- 对于 (BSP_|| + C)(A) 273
- 对于 (BSP_|| + ABS)(A) 269
- 对于 (BSP_|| + DH)(A) 271
- 对于 (BSP_|| + PR)(A) 272
- 对于 BSP*(A) 281
- 对于 BSP^theta(A, <-) 377, 378
- 对于 BSPprb(A) 385
- 对于 MPT(A) 74, 408
- 对于 T_1 49
- 对于 T_2 60
- 对于 TCP(A, y) 228
- 对于 (TCP + GC)(A, γ) 344, 345
- 对于 TCPin+(A, γ) 323
- 对于 TCPin++ (A, γ) 325
- 对于 TCPγ(A, γ) 278
- 对于 TCPrec(A, <, ·) 378
- 对于 TSP(A) 175, 194
- 对于 (TSP + IT)(A) 180
- 对于 (TSP + PR)(A) 177
- 对于 (TSP + RSE)(A) 352
- 对于 TSPγ(A) 179
- 对于 TSPrec(A) 182
- 可定义性 148, 151, 152, 156, 186, 225, 227
- 有限的 154, 156
- 有限 - 的队列 235
- 有限 - 的栈 186
- 在 BCP(A, ∅) 上的有限 - 225
- 在 BCP(A, γ) 上的有限 - 225, 227, 235
- 在 (BCP + HA + RN)(A, γ) 上的有限 - 232
- 在 TCP(A, ∅) 上的有限 - 231
- 在 TCP(A, γ) 上的有限 - 231, 232
- 在 TSP(A) 上的有限 - 186, 187, 225, 227
- 在 TCPγ(A, γ) 上 286
- 可延迟性 312, 322
- 可延迟动作 313
- 可延迟死锁 313
- 可延迟终止 313
- 深度 92, 100
- 有界的 98, 105, 106
- 有限的 98
- 无界的 106
- 可导性 13, 14, 20, 25, 30-33, 52, 75, 129
- 带约束算子 370
- 推导 14, 31, 256
- 带选择量词 371
- 带守护命令 337
- 带概率选择 383
- 带递归 111
- 带移位算子 323
- 带信号 349
- 带时间 307
- 二分法 407
- 离散事件系统 1
- 离散相对时间分解 307
- 中断 375
- 分配
- 动作前缀对选择的分配 70, 81, 89
- 顺序组成对选择的分配 172, 386
- 发散 280-282, 286, 287, 299
- 灾难性的 283, 299
- 不稳定的 284, 295
- 域 21
- 持续时间 196, 408

## E

- 效应函数 338, 339-343, 347, 351, 353, 361-365, 368, 373, 376
- 消元 16, 19, 63
- 对于 BCP(A, γ) 206, 215
- 对于 (BCP + RSE)(A, γ) 355
- 对于 BCPrec(A, γ) 219
- 对于 BSP(A) 83
- 对于 (BSP + CQ)(A) 372
- 对于 (BSP + GC)(A) 337
- 对于 (BSP + PR)(A) 94, 102
- 对于 (BSP + RN)(A) 189
- 对于 BSP⊥(A) 345
- 对于 (BSP⊥ + GC)(A) 347
- 对于 (BSP⊥ + RSE)(A) 350





- 关于 BSP''(A) 104
- 关于 (BSP* + PR)(A) 106
- 关于 BSPinit(A) 308
- 关于 BSPinit''(A) 314
- 关于 BSPrec(A) 122
- 关于 BSP_r(A) 257
- 关于 (BSP* \square O)(A) 275
- 关于 (BSP* + ABS)(A) 269, 275
- 关于 (BSP_r + DH)(A) 271, 275
- 关于 (BSP* + PR)(A) 271, 275
- 关于 BSPq(A, <<) 377
- 关于 (MPT + PR)(A) 102
- 关于 MPT_rec(A) 123
- 关于 MTCP(A, γ) 218
- 关于 T2 19
- 关于 TCP(A, γ) 227, 234
- 关于 (TCP + GC)(A, γ) 345
- 关于 TCPinit''(A, γ) 322
- 关于 TCP_r(A, γ) 276, 280
- 关于 TSP(A) 172, 182
- 关于 (TSP + IT)(A) 180
- 关于 (TSP + PR)(A) 177, 178
- 关于 (TSP + RN)(A) 193
- 关于 (TSP_|| + RSE)(A) 353
- 关于 TSP''(A) 179
- 关于 TSP_rec(A) 182
- 关于选择量词 372
- 关于投影算子 94
- 关于信号 350
- 关于静默动作 274
- 关于状态算子 365
- 嵌入 308, 334
- 封装 189-194, 201, 205, 270, 276, 319, 337, 378
- 关于静默步骤 270
- 环境 146, 200, 236, 240, 273, 382
- 方程 116
  - 条件的 368
  - 定义的 368
  - 不动点 110
  - 参数化的 369
  - 递归的，参见递归方程 13, 20, 69
- 等式逻辑 4
- 等式推理 4
- 等式理论 12, 17, 32, 33, 48, 52
  - 关于群 2
  - 关于正则表达式 181
  - 关于轨迹 395
- 等价 24, 370
  - 2层嵌套模拟 407
  - 双模拟，参见双相似
  - 完成模拟 403, 404-406
  - 完成轨迹 396-398, 401, 404-406
  - 失败轨迹 402, 404-407
  - 失败 272, 398, 401, 404, 406
  - 语言，参见语言等价 7
  - 观测的
  - 可能未来 406, 407
  - 可能世界 407
  - 就绪 398, 404, 406, 407
  - 就绪模拟 404, 406, 407
  - 就绪轨迹 402, 404, 406, 407
  - 语义的 2, 43, 71, 247, 250, 253, 281, 393, 404
  - 模拟 403, 404-407
  - 单例失败 401
  - 分割双模拟 409
  - ST双模拟 409
  - 步双模拟 408
  - 强的 7, 65
  - 轨迹 394, 398, 404, 406
  - 带守护命令的 340
- 等价类 25
  - 代表元的
- 错误处理 375, 379, 381

## 主题索引

- 执行
  - 有界深度 98
  - 完整的 38
  - 无界的 98
- 退出 292, 293
- 展开 6, 7, 382
  - CCS 280
- 展开定理 211–213, 243, 277, 280, 408
  - 关于自由合并 213, 278, 280
  - 关于握手通信 214, 237, 278, 280
- 表达性 82, 109, 118, 148, 150, 186
  - 依赖模型的 151
  - 关于 BCP(A, γ) 206, 225
  - 关于 BCPrec(A, γ) 225
  - 关于 BSP(A) 83, 86
  - 关于 (BSP + PR)(A) 94
  - 关于 BSP*(A) 158
  - 关于 BSPgfrec(A) 181, 186
  - 关于 BSPrec(A) 151, 186
  - 关于通信 231
  - 关于守护有限递归 181
  - 关于握手 232
  - 关于迭代 181
  - 关于 MPT(A) 83, 86
  - 关于并行组成 225
  - 关于 TCP(A, !) 231
  - 关于 TCP(A, γ) 231
  - 关于 TCPrec(A, !) 231
  - 关于 TCPrec(A, γ) 231
  - 关于 TCPi(A, !, γ) 276
  - 关于 TSP(A) 172, 225
  - 关于 (TSP + IT)(A) 181
  - 关于 TSP* 181
  - 关于 TSPgfrec(A) 186
  - 关于 TSPrec(A) 186, 225
- 扩展 17, 24, 34, 58, 61, 81, 82, 92, 317
  - 保守的 65
  - 保守基-，参见保守基扩展
  - 保守定时 318
  - 保守的，参见保守扩展
  - 为方便起见 94
  - 为规范的便利性 93
  - 基- 18, 34, 317
  - 关于演绎系统 58, 61
  - 关于等式理论 61
  - 定时 318

## F

- 阶乘 373
- 失败 403
- 失败对 7, 398
  - 单例- 401
- 失败率 382
- 失败集 398, 400
- 失败轨迹 403
- 失败轨迹集 403
- 失败公理 399
- 公平迭代公理 212, 213, 220, 234, 278
- 公平性 288, 299
- 斐波那契数列 374
- FINTREE 107
- Fischer协议 327, 334
- 不动点 114
  - 最小的 125, 168
- 流图 6
- 公式 51
  - 布尔 367
  - 闭合的 52
  - 命题逻辑 336, 367
- 帧 236
- 自由合并 212, 215, 222, 231, 234

- 自由合并公理 212, 213, 220, 234, 278
- 函数 11, 22
  - 重命名 189

## G

- 博弈 41
- 博弈论 47
- 哥德尔不完备定理 33
- 文法 157, 187
  - 左线性 157, 168, 188
  - 右线性 157, 188
- 基完全性 27, 28, 34, 58, 59, 63, 77, 78
  - 关于 BCP(A, γ) 217
  - 关于 BCP_rec(A, γ) 219
  - 关于 BSP(A) 87-89, 393
  - 关于 (BSP + CS1,2)(A) 405
  - 关于 (BSP + CT1,2)(A) 405
  - 关于 (BSP + CQ)(A) 372
  - 关于 (BSP + GC)(A) 342
  - 关于 (BSP + PR)(A) 100, 101
  - 关于 (BSP + PR + RS)(A) 406
  - 关于 (BSP + PR + RT)(A) 405
  - 关于 (BSP + PR + RT + FT)(A) 405
  - 关于 (BSP + RN)(A) 189
  - 关于 (BSP + S)(A) 405
  - 关于 (BSP + SO)(A) 363
  - 关于 (BSP++GC)(A) 347
  - 关于 (BSP++RSE)(A) 351
  - 关于 BSP*(A) 106
  - 关于 (BSP* + PR)(A) 106
  - 关于 BSP^dt(A) 310, 311
  - 关于 BSP^dt+(A) 315, 316
  - 关于 BSP^fb(A) 399
  - 关于 BSP^rc(A) 399
  - 关于 BSP_r(A) 261, 266
  - 关于 (BSP_r \square)(A) 275
  - 关于 (BSP_r + ABS)(A) 270, 275
  - 关于 (BSP_r + DH)(A) 271, 275
  - 关于 (BSP_r + PR)(A) 272, 275
  - 关于 BSP_r(A) 395
  - 关于 BSP0(A, <) 376
  - 关于 BSPprb(A) 386
  - 关于失败理论 399
  - 关于 MPT(A) 78-80
  - 关于 (MPT + PR)(A) 102
  - 关于 MPT_rec(A) 123
  - 关于 MTCP(A, γ) 218
  - 关于就绪理论 399
  - 关于 T1 55-58
  - 关于 T2 63
  - 关于 TCP(A, γ) 228, 234
  - 关于 (TCP + GC)(A, γ) 345
  - 关于 TCP^dt >> (A, γ) 325
  - 关于 TCP_r(A, γ) 279, 280
  - 关于初始代数 27
  - 关于轨迹理论 395
  - 关于 TSP(A) 172, 176
  - 关于 (TSP + IT)(A) 181
  - 关于 (TSP + PR)(A) 177
  - 关于 (TSP + RN)(A) 193
  - 关于 (TSP_|| + RSE)(A) 352
  - 关于 TSP*(A) 179
  - 关于 TSP_rec(A) 182
- 组 I
- 守护 284, 338
  - 在定时理论中 328
- 守护命令 336-338, 341, 343, 371, 374, 另参见条件的
- 守护递归规范 127, 128, 129, 132, 133, 142, 143, 145, 152
  - 定义一个进程 151
  - 有限的 152, 154, 155

- 守护性 126, 127, 129, 131, 133, 151, 158, 159, 168, 186, 219, 284, 285
  - 在定时理论中 328
  - 在 TCP_r.rec(A, \gamma) 中 285, 294
  - 带跳过算子的 193
- 守护性异常 127

## H

- 握手 198, 200, 213, 220, 242
  - 握手的表达性 232
- 握手公理 213, 214, 220, 238, 243, 278
- 头范式 140
- 隐藏 245, 268
  - 信号，参见信号隐藏
- 历史指针 409, 410
- HNF属性 140, 141, 144, 168, 169, 183, 219

## I

- 幂等性 68
  - 关于选择组成 382, 383
  - 关于前缀迭代 102
- 恒等 68
  - 语法的 12, 14, 52, 72
- 无动作 68, 107, 172
  - 可延迟的 313, 319
  - 不可延迟的 319
- 归纳
  - 自然的，参见自然归纳
  - 结构的，参见结构归纳
- 归纳 407
- 无穷
- 初始代数 24, 26, 27, 82, 159, 161
  - 关于 MPT(A) 80
- 交互 2, 35, 38, 198, 242
- 交错 7, 195, 196, 201, 321, 408
- 解释 22, 23, 114
  - 到就绪集 400
  - 标准的 77, 121, 123, 149, 151, 153
- 中断 375, 379, 381
- 代数同构 29
  - 关于迁移系统 47, 81, 262
- 迭代 108, 179, 181
  - 公平的 281, 299
  - 一般的 179
  - 算子 179
  - 前缀的，参见前缀迭代
  - 适当的 107, 159
  - 时间的 312, 313
  - 一元的 108

## K

- Koomen公平抽象规则 289, 299

## L

- 标签 35
- 女士 38, 69
- 灯 366
- 语言 35
  - 正则的 44, 188
- 语言等价 2, 38, 39, 40, 89, 157, 181, 393
- 语言理论 35, 64
- 格 401
- 定律 11
  - 关于 CSP 234
- 左合并 202, 321, 390
- 提升 26
- 极限规则 167, 169
- 位置 200

- 同步锁步 390
- 逻辑 xii
  - Hennessy-Milner 7
  - 命题的，参见命题逻辑
- 循环 262, 281
  - τ -
- while- 373
- LOTOS 334
  - 定时的

## M

- 机器 362
- 最大进展 375
- mCRL2 xii, 374
- MEIJE 9
- 菜单 397, 400, 403, 404
- 合并 195, 196, 201, 另参见
  - 并行组成 205
  - 结合律
  - 通信 参见通信合并 205
  - 交换律 参见自由合并 205
  - 自由 参见自由合并 205
  - 广义的 210
  - 单位元 205
  - 左 参见左合并
- 消息传递 5, 7
- 度量空间 8
- 最小进程理论 68, 107
- 移动性 387, 389, 391
- 模型 2, 23, 24, 52, 118
  - 失败 401
  - 关于 BSP(A) 83, 89, 91, 395, 396, 399
  - 关于 (BSP + E)(A) 117
  - 关于 (BSP + PR)(A) 160
  - 关于 BSPpa(A) 401
  - 关于 BSPrec(A) 400, 401
  - 关于 BSPrec(A) 125
  - 关于 BSPpa(A) 282-284
  - 关于 (BSPpa + CH)(A) 283, 284
  - 关于 (BSPpa + FI)(A) 281, 283
  - 关于 MPT(A) 72
  - 关于就绪集 400, 401
  - 关于 T1 24, 30, 54
  - 关于 T2 30, 62
  - 关于 TCPdt(A, γ) 323
  - 关于 TCPrec(A, γ) 290
  - 单点 89, 125, 161
  - 投影极限 参见投影极限模型 391
  - 严格交替 395, 397
  - T(A) 参见项模型
  - 互斥 3
  - 互斥 327

## N

- 自然归纳 15, 20, 174
- 自然数 21, 335, 366
- 中性元 68
- 非确定性 5, 40, 375, 401
  - 有界的 169
  - 外部的 8
  - 在 CSP 中 272
  - 初始静默的 273
  - 内部的 8
  - 静默的 272
- 范式 32
  - 合取的 33
  - 迁移系统的 262
  - 唯一的 32

## O

- 观测 1, 196
  - 关于动作执行 195, 302
- 观测者 195, 245, 246, 288




一步归约 31

操作规则 参见推导规则

操作语义 4, 48
- 带有守护命令的理论 338
- 带有递归的理论 124
- BSP_L(A) 347

算子 68
- 辅助 201, 242, 273, 323, 353, 376
- 二元 336
- 绑定 370, 389
- 一元 336

## P

π-演算 389, 391

并行组成 3, 195, 196, 198, 201, 202, 211, 212, 218, 242, 276, 321, 324, 334, 341, 353, 378, 382, 389, 390, 400, 409
- 广义 210
- 单位元 321
- CCS 的 280
- CSP 的 228, 234
- 终止 205
- 带概率 386
- 无交互 212

参数化 368, 374

路径格式 53, 54, 63-65, 310

皮亚诺算术 12

性能 382

Petri 网 4

PL/I 5

端口 200, 387

可能未来 406

可能世界 407

预抽象 294

谓词演算 367

前缀
- 动作，参见动作前缀
- n倍时间 308
- 静默步 246
- τ- 246
- 时间 307
- 时间迭代 313

前缀迭代 102, 108, 157, 178

前提 49, 51, 53
- 负 352, 376

打印机 379, 381

优先级 375, 378-380, 390, 391, 400, 402, 406, 407
- 绑定 69, 202
- 动态 376
- 全局 376
- 局部 376
- τ 的 381
- 静态 375

优先级异常 378, 381

优先级算子 376

优先级关系 376

囚犯 38, 69

概率选择 382-384

概率 381, 391

概率分布函数 384

进程 67, 68, 76, 78, 117, 148, 287, 402
- 有界深度 98
- 有界深度正则 262
- 混沌 282, 348
- 通信 195, 200, 353
- 可计算 150
- 可数 150
- 可数可计算 150-152, 156, 287
- 可定义 152, 156
- 在 BSP(A) 上可定义 153
- 在 BSP_τ(A) 上可定义 287
- 在 TCP_1(A, \gamma) 上可定义 286, 287
- 在 TCP_0^rec(A, <, \gamma) 上可定义 378
- 已定义 153
- 可延迟 321, 332
- 可延迟空 313
- 可延迟无时 322
- 确定 396
- 无发散 286
- 空 81, 107, 171
- ~ 的等价 134, 161
- 可表达 153, 154
- 有限分支 152, 286
- 有限可定义 152, 154, 157, 218
- 在 BCP(A, \delta) 上有限可定义 225
- 在 BCP(A, \gamma) 上有限可定义 225, 227, 235
- 在 (BCP + HA + RN)(A, \gamma) 上有限可定义 232
- 在 BSP(A) 上有限可定义 154
- 在 TCP(A, \delta) 上有限可定义 231
- 在 TCP(A, \gamma) 上有限可定义 231, 232
- 在 TSP(A) 上有限可定义 186, 187, 225, 227
- 不可达 132, 345, 346, 348
- 无限 134
- 无限分支 187, 188
- 移动 387
- 不存在 345
- 非正则 186, 188
- 正则 154, 155-157, 166, 181
- 顺序 68, 195
- 指定 153
- 定时 327
- 无界 105, 109
- 无界分支 187
- 无界深度 102, 106
- 不可数 302, 335
- 无时 304, 322
- 带临界区 328
- 进程算法 8
- 进程代数 \xi, 1-3, 4, 7, 8, 110, 336
- 混合 374
- 进程演算 7
- 进程图 35, 64
- 进程理论 67, 69, 78, 148, 250, 369
  - 带递归的 BSP \sqcup (A) 347
  - 离散时间 302
  - 交错 408
  - 线性时间 302
  - 最小 71
  - 参数时间 302
  - 偏序 407
  - 相对时间 302
  - 定时 304, 308, 317, 334
  - 拓扑 168
  - 全序 407
  - 无时 304, 308, 317, 322, 326, 334
  - 带递归 112
- 程序 372, 374
- 编程语言 366, 373, 375
- 投影 92, 98, 100, 108, 161, 219, 226, 228, 271, 337
  - 有限 134, 161
  - 第一 405
  - 在 TSP(A) 中 177
  - 受守护递归规范的 142, 143, 145
  - 带静默步 271
- 投影定理 143, 169

投影极限模型 161, 162, 164–169
- 对于 (BSP+ + PR)(A) 272, 275

投影序列 161, 162–164, 166, 272, 275
- 正则 167, 168

证明 69
- 保守性定理的证明 96
- 基础完备性定理的证明 78, 101
- 消元定理的证明 94

证明规则 13

证明树 14, 20

正迭代 107, 159

命题 367

命题逻辑 33, 335

命题信号 348

协议实体 328

PSF 374

## Q

量化 367
- 选择，参见选择量化

队列 231, 232, 235, 243, 297, 299, 366
- 有限可定义性 235
- 无界 233

商代数 25, 26, 52

## R

随机游走 294, 366

可达性 36, 37
- 带 τ 步 247

响应式系统 3, 35

就绪公理 399, 401

就绪对 397

就绪集 398, 400

就绪迹 402

就绪迹集 403

递归 106, 109, 112, 148, 157, 168, 218, 229, 284, 327, 378
- 有限无守护 187
- 有守护有限 181
- 在 TSP(A) 中 172
- 在 TSP(A) 中 182
- 无守护 152, 187, 378

递归原理 124, 129, 139, 144, 156, 159, 160, 162, 165–167, 183, 219, 275, 285, 286
- AIP, AIP-, RDP, RDP-, RSP 参见符号索引
- 之间的关系 140, 144

递归变量 110, 111–116, 119, 148, 151
- 二重作用 121, 168
- 等价 115, 129, 145
- 有守护 126, 145
- 参数化 368, 369
- 两面性 114

递归定义原理 (RDP) 124，另参见符号索引

递归方程 8, 106, 110, 111
- 有守护 8
- 无守护 8

递归规范 110, 111–113, 117, 118
- 完全守护 126
- 可计算 149, 150
- 等价 116, 127, 129, 130
- 有守护 参见受守护递归规范
- 线性 147, 327
- 语义 113
- 解 参见解
- 无守护 131, 132, 187

递归规范原理 (RSP) 128，另参见符号索引
索引 32

归约 32
- 一步 31

自反性 13

正则表达式 157, 181
- 代数 181

中继 205

重命名 189, 193, 194, 228, 232, 246, 291, 294, 407
- 为静默动作 268

重命名函数 362

复制 227

代表 25

受限逼近诱导原理 (AIP-) 134, 137，另参见符号索引

受限递归定义原理 (RDP-) 133，另参见符号索引

重写规则 31

重写 30
- 模方程 33

重写系统 另参见项重写系统
- 在迁移系统上 263

根 37, 305, 349, 355

根条件 252

根信号发射 348

根信号算子 353, 355

规则 51
- 推导，参见推导规则
- 重写，参见重写规则
- 源相关 59, 60

运行 38, 39, 393

俄罗斯轮盘 112

## S

调度 375

语义域 35, 393

语义格 402, 404, 405

语义关系 398, 401, 402

语义 21, 393
- 公理 4
- 双模拟 402
- 分支时间 402
- 完成迹 396
- 指称 4
- 失败 397, 400-402
- 线性时间 402
- 并行组成的 5, 6
- 并行程序的 5
- 操作，参见操作语义
- 偏序 407
- 进程代数 373
- 程序 372, 374
- 就绪 397, 400, 401, 402
- 单点失败 401
- 分割 409, 410
- 分割双模拟 409
- 步 410
- 迹 393, 401

顺序组成 171, 172, 174, 178, 179, 182, 184, 319, 355
- 单位元 171, 307, 319
- 在单点失败语义中 401
- 左零元 319
- n倍 174
- 带概率 386

集 149
- 可数 149
- 有限 149
- 多- 408

移位 323

混合 196

信号 348, 349, 353-358, 360, 362
- 根 355

信号函数 362, 364

信号隐藏 359, 362

信号检查规则 349

信号观察 353-356, 361, 362
- 异步 358

签名 11, 22, 52, 108
- 扩展 114

静默动作 242, 250, 380, 393
- 在迹语义中 397

静默步 7, 245, 246, 251, 256, 272, 274, 284, 288, 298

模拟 403
- 2层嵌套 407
- 完成 403
- 就绪 403, 407

SKIP 107

跳过算子 189, 191, 192

跳过 189, 191, 194, 222, 245

解 113, 114-119, 132, 134, 294
- 默认 125
- 在项模型中 120, 121, 123
- 在投影极限模型中 165, 167
- 无限分支 189
- 受守护递归规范的解 142, 143
- 项的解 119
- 唯一 125, 131, 152, 153
- 唯一性 133, 151

SOS 65

可靠性 23, 58, 76
- BCP(A, γ) 的 217
- BSP(A) 的 86, 87, 393, 394
- (BSP + CSI.2)(A) 的 405
- (BSP + CTI.2)(A) 的 405
- (BSP + CQ)(A) 的 372
- (BSP + GC)(A) 的 342
- (BSP + PR)(A) 的 100, 164
- (BSP + PR + RS)(A) 的 406
- (BSP + PR + RT)(A) 的 405
- (BSP + PR + RT + FT)(A) 的 405
- (BSP + PR)rec(A) 的 165
- (BSP + RN)(A) 的 189
- (BSP + S)(A) 的 405
- (BSP + SO)(A) 的 363
- BSP*(A) 的 104
- (BSP* + PR)(A) 的 106
- BSP††(A) 的 310
- BSP†††(A) 的 314
- BSPfg(A) 的 399
- BSPpe(A) 的 399
- BSPrec(A) 的 120
- BSPπ(A) 的 260
- (BSPπ, □π)(A) 的 275
- (BSPr + ABS)(A) 的 270, 275
- (BSPπ + DH)(A) 的 271, 275
- (BSPr + PR)(A) 的 272, 275
- BSPπ(A) 的 395
- BSPθ(A, <) 的 376
- BSPprb(A) 的 386
- 失败理论的 399
- MPT(A) 的 77, 78
- (MPT + PR)(A) 的 102
- MPTrec(A) 的 123
- MTCP(A, γ) 的 218
- 就绪理论的 399
- T1 的 54, 55
- T2 的 62
- TCP(A, γ) 的 228, 234
- (TCP + GC)(A, γ) 的 345
- TCP†† ≫ (A, γ) 的 324
- TCP; (A, γ) 的 278, 280
- 初始代数的 27
- 迹理论的 395
- TSP(A) 的 175, 176
- (TSP + IT)(A) 的 181
- (TSP + PR)(A) 的 177




## T

- (TSP + RN)(A) 的 193
- TSP_rec(A) 的 179
- TSP_rec(A) 的 182
- 源 51, 53
- 源依赖 59, 60
- 规范语言 374
- spring 343, 345
- 栈 146–148, 152, 155–157, 184, 188, 194, 201, 232, 351, 360, 364, 365
  - 有限可定义性 186
  - 转换系统 147
  - 有限容量 148
- 标准并发 207, 228, 234, 276, 279
- 状态 2, 35, 36, 149, 336, 341, 348, 362
  - 一致的 346
  - 死锁 39, 43
  - 发散的 283
  - 双重的 263
  - 最终的 35
  - 不可达的 345
  - 初始的 37, 42, 251, 305, 348
  - 非终止的 39, 40
  - 可观测的 336
  - 可达的 37, 305
  - 终止 -s 的集合 36, 51
  - 终止的 35, 36, 40
- 状态爆炸 4
- 状态算子 362, 365, 366, 374, 390
- 统计学家 288–291
- 步骤 6
  - a- 36
  - 归纳的 15, 16
  - 初始的 251
  - 内部的 256
  - 静默的，参见静默步骤
- 分层 378
- 强归一化 32, 33, 102, 174
- 结构归纳 16, 19, 21, 102, 174, 178, 193
- 结构化操作语义 47, 49, 61, 65
- 替换 12, 13, 52, 116, 142, 370
- 被加数 71, 78, 107
  - 1 206, 220
- 可选的 140
- 符号 11, 22
- 对称性 13
- 同步 195, 197, 202, 242, 353, 358, 362, 390
- 同步树 6, 64
- 系统 1
  - 推演，参见推演系统
  - 离散事件 1
  - 分布式 195
  - 并行 195
  - 响应式的，参见响应式系统
  - 项重写，参见项重写系统
  - 转换，参见转换系统
- T 51, 53
- 重言式 370
- 项 12, 68
  - 基本的 19
  - 基本 (BSP_+ + RSE)(A)- 350
  - 基本 BSP^{dt}(A)- 308
  - 基本 BSP^{dt}(A)- 313
  - 基本 \Sigma_1- 15, 16, 19, 55
  - (BSP + GC)(A)- 338
  - 闭合 BSP(A)- 317
  - 闭合 BSPPbr(A)- 384
  - 闭合的，参见闭合项
  - 闭合 \Sigma_1- 16, 48, 51, 52
  - 完全受保护的 126
  - 可延迟的 322
  - 动态的 384
  - 基的 12, 34
  - 受保护的 127, 137, 140, 146
  - 受保护的 BCP_rec(A, γ) 220
  - 自然数的 367
  - 开放的 12
  - 概率的 384
  - 进程的 69, 369
  - 命题的 336
  - T- 69
- 项代数 25, 52, 72, 250, 另见
  - 符号索引
  - 模语言等价 89, 91, 181
  - BSP(A) 405
  - (BSP + GC)(A) 342
  - (BSP + PR)(A) 405
  - BSP_P*(A) 283
  - BSPprb(A) 386
  - 闭合 (TSP + IT)(A)-项 180
  - 闭合 (TSP + PR)(A)-项 177
  - 闭合 TSP*(A)-项 179
- 项推演系统，参见推演系统
- 项模型
  - 符号索引 159, 161, 另见
  - BCP*(A, γ) 217
  - (BCP_⊥ + RSE)(A, γ) 355
  - BCP_rec(A, γ) 219
  - BSP(A) 83, 86, 96
  - (BSP + CQ)(A) 372
  - (BSP + GC)(A) 338, 342
  - (BSP + PR)(A) 96, 99, 100
  - (BSP + RN)(A) 189
  - (BSP + SO)(A) 363
  - BSP_⊥(A) 345
  - (BSP_⊥ + GC)(A) 347
  - (BSP_⊥ + RSE)(A) 351
  - BSP*(A) 103
  - (BSP* + PR)(A) 106
  - BSP^dt(A) 310
  - BSP_rec(A) 119, 120
  - BSP(A) 258, 260
  - (BSP_⊥ □_0)(A) 273, 275
  - (BSP_T + ABS)(A) 269
  - (BSP_T + DH)(A) 275
  - (BSP_T + PR)(A) 275
  - BSP^p(A, <) 376
  - BSPprb(A) 386
  - MPT(A) 72, 76, 80
  - (MPT + PR)(A) 102
  - MPT_rec(A) 123
  - MTCP(A, γ) 218
  - TCP(A, γ) 228, 234
  - TCP^dt+(A, γ) 323
  - TCP^dt>>(A, γ) 323, 324
  - TCP*(A, γ) 278, 284
  - TCP_rec(A, γ) 285
  - TCP^0_gre(A, <, γ) 378
  - TSP(A) 174, 175
  - (TSP + RN)(A) 193
  - (TSP + RSE)(A) 352
  - TSP_rec(A) 182
  - P(BSP(A)) 模失败等价 399
  - P(BSP(A)) 模就绪等价 398, 399
  - P(BSP(A)) 模轨迹等价 394
  - 标准的 148, 150, 168, 201, 290
  - 标准 - BSP_P*(A) 283
  - 标准 - TCP_rec(A, γ) 293, 294
  - 标准 - TSP(A) 172
  - 带参数化动作的 368
  - 带参数化递归的 369
- 项重写 30
  - 模方程 33
- 项重写系统 31, 32-34
  - 对于 BCP(A, γ) 206, 215
  - 对于 (BSP + PR)(A) 95, 97, 102
  - 对于 BSP(A) 258
  - 对于 TSP(A) 173, 174
  - 对于 (TSP + PR)(A) 178
- 终止 36, 48, 51, 149, 171, 202, 339
  - 任意时间片 312
  - 当前时间片 307
  - 在 MPT(A) 中 74, 81
  - 并行组成的 199
  - 成功的 36, 39, 40
  - 不成功的 39, 40
  - 跳过动作时 192
- 终止常量 81
- 定理证明 4
- 理论
  - 缩写，参见符号索引
  - 并发，参见并发
  - 等式的，参见等式理论
  - 进程的，参见进程理论
- 滴答 302, 304
- 老虎 38, 69
- 时间 161, 301, 407
  - 绝对的 302, 310
  - 分支的 301, 401
  - 稠密的 302, 303
  - 离散的 302, 303, 307
  - 离散的，相对的 307
  - 线性的 301, 401
  - 参数的 302
  - 定性的 301
  - 定量的 301
  - 相对的 302, 307, 333
  - 相对论的 302
  - 两阶段 - 描述 303
- 时间确定性 303, 307, 313
  - 强的 303
  - 弱的 303, 307, 313
- 时间域 301
  - 不可数的，稠密的 302
- 时间分解 313
- 时间流逝 303, 307, 319, 322
  - 初始的 329
  - 同步的 321
- 时间片 302
  - 当前的 307
- 时间戳 303
- 时间停止
  - 当前时间片 307
- 及时性 304
- 超时 304, 319
- 时序不一致 310
- 全序假设 408
- 轨迹 394
  - 抽象彩色的 255
  - 接受的 394
  - 彩色的 47
  - 死锁 396
- 轨迹公理 395, 397
- 轨迹集 394, 396
  - 闭合 BSP(A)-项的 394
  - 并行组成的 397
  - 顺序组成的 397
  - 前缀闭的 394
- 轨迹理论 7, 395
  - 带递归的 396
- 交通灯 355, 361
- 变换器 6
- 传递条件 40, 42, 248, 306, 341, 346, 403
- 转换 2, 35, 36, 48, 51, 149, 339
  - τ 246
  - 明显惰性的 263
  - 概率的 384
  - 冗余 τ 246
  - 静默的 246
  - 转换关系 51
- 转换系统 3, 35, 37, 38-48, 64, 85, 148, 149
  - 双模相似的 47
  - 分支双模相似的 249, 250, 254
  - 可计算的 149
  - 可数的 150
  - 可数可计算的 150
  - 无死锁的 44, 47, 90
  - 无发散的 286
  - 有限分支的 44, 47, 152, 286
  - 对于递归变量 114, 120, 123, 189
  - 由 s 诱导的 37
  - 同构的 47, 262, 264
  - 袋的 223, 226
  - 闭合 BCP(A, γ)-项的 217
  - 闭合 BSP(A)-项的 85, 91
  - (BSP + GC)(A)-项 338, 344
  - 闭合 (BSP + PR)(A)-项的 98
  - 闭合 BSP*(A)-项的 103, 106
  - 闭合 BSP_r(A)-项的 267
  - 闭合 BSPprb(A)-项的 386
  - 闭合 MSP(A)-项的 74, 80, 156
  - 闭合 TSP(A)-项的 177
  - 闭合 (TSP + IT)(A)-项的 181
  - 通信协议的 241
  - 计数器的 189
  - 队列的 234
  - 栈的 147
  - 交替位协议的 238, 240
  - 正则的 44, 47, 103, 154, 156
  - 根分支双模相似的 252, 254
  - 统计学家 289
  - 计时的 304, 305, 306
  - 计时 - Fischer 协议 333
  - 计时 - BSP^dt(A)-项 309
  - 无界分支的 189
  - 带发散的 287
  - 带静默步骤的 246
- 转换系统范式 262
- 转换系统空间 35, 36, 40, 44, 47-52, 64, 166, 247, 338, 394, 397, 398, 402, 404
  - 对于 BSP(A) 84
  - 对于 (BSP + PR)(A) 99
  - 对于 MPT(A) 73
  - 对于 TSP(A) 174
  - 由推演系统诱导的 51
  - 投影极限模型的 166
  - 计时的 304
- 传递性 14

## U

- 无界分支 187, 189
- 无界性 105
- 不可判定性 33
- 下溢 360
- 下划线 333
- 单位元 68
- TCP+(A, γ) 的普遍性 287
- 宇宙 21

## V

- 有效性 22, 23, 114
  - 递归原理的 124
- 估值 27, 337-342, 367, 368
  - 初始的 340, 342
- 变量 12
  - 约束的 335, 369
  - 受约束的 115, 121, 151
  - 自由的 369
  - 全局的 5
  - 受保护的 126, 159
  - 受保护的 - 在 TCP_rec(A, γ)-项中 285
  - 自然数的 367, 369
  - 进程的 338
  - 命题的 335, 337-342, 359
  - 递归，参见递归变量
  - 共享的 328
  - 源依赖的 59
- 验证 3

## W

- 字 36
  - 空的 37
- www.processalgebra.org xiii

