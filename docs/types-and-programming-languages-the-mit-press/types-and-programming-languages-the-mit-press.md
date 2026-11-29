# 类型与编程语言












## Preface

类型系统的研究——以及从类型论角度研究编程语言——已成为一个充满活力的领域，在软件工程、语言设计、高性能编译器实现和安全方面有重要应用。本文全面介绍了该领域的基本定义、结果和技术。

## Audience

本书面向两类主要读者：专注于编程语言和类型论的研究生和研究人员，以及来自计算机科学各个领域、希望了解编程语言理论关键概念的研究生和成熟的本科生。对于前一类读者，本书提供了该领域的全面概述，深度足以直接进入研究文献。对于后一类读者，它提供了大量的入门材料，以及丰富的示例、练习和案例研究。它可以作为编程语言入门研究生课程和高级研讨会的主要教材。

## Goals

一个主要目标是对核心主题进行**覆盖**，包括基本运行语义及相关证明技术、无类型 lambda 演算、简单类型系统、普遍多态和存在多态、类型重构、子类型化、有界量化、递归类型和类型算子，并对许多其他主题进行较简短的讨论。

第二个主要目标是**实用主义**。本书专注于类型系统在编程语言中的应用，牺牲了一些主题（如指称语义），这些主题可能会包含在更偏向数学的类型 lambda 演算教材中。底层计算基础是按值调用 lambda 演算，它与大多数当今编程语言相匹配，并易于扩展到引用和异常等命令式结构。对于每种语言特性，主要关注点是考虑该特性的实际动机、证明包含该特性的语言安全所需的技术，以及它引发的实现问题——特别是类型检查算法的设计与分析。

另一个目标是尊重该领域的多样性；本书涵盖了众多单独主题和若干组合良好的组合，但不试图将所有内容整合到单一的统一系统中。对某些主题子集已经给出了统一的表述——例如，许多“箭头类型”变体可以在纯类型系统的统一记法中优雅而紧凑地处理——但整个领域仍在快速发展，尚无法完全系统化。

本书设计旨在易于使用，无论是在课程中还是自学时。大多数练习都提供了完整的解答。核心定义被组织成自包含的图表，以便于参考。概念和系统之间的依赖关系被尽可能明确地表达出来。文本附有详尽的参考文献和索引。

最后一个组织原则是诚实。本书讨论的所有系统（除了少数仅一笔带过的系统）都已实现。每一章都配备了用于机械检查示例的类型检查器和解释器。这些实现可从本书的网站获取，可用于编程练习、扩展实验以及更大的课堂项目。

为了实现这些目标，其他一些可取的特性不得不被牺牲。最重要的是覆盖的完整性。在一本书中（当然在教科书中）概述编程语言和类型系统的整个领域可能是不可能的。这里的重点是仔细发展核心概念；提供了大量指向研究文献的指针，作为进一步学习的起点。第二个非目标是类型检查算法的实际效率：这不是一本关于工业级编译器或类型检查器实现的书。

## Structure

第一部分讨论无类型系统。抽象语法、归纳定义和证明、推理规则以及运行语义的基本概念首先在非常简单的数字和布尔语言环境中介绍，然后针对无类型 lambda 演算重复介绍。第二部分涵盖简单类型 lambda 演算以及各种基本语言特性，如乘积、和、记录、变体、引用和异常。关于类型化算术表达式的预备章节对类型安全这一关键思想进行了温和的介绍。一章可选章节使用 Tait 方法为简单类型 lambda 演算的归一化开发了证明。第三部分讨论子类型化的基本机制；它包括对元理论的详细讨论和两个扩展案例研究。第四部分涵盖递归类型，包括简单的同构递归和更棘手的等价递归表述。该部分两章中的第二章在共归纳的数学框架内发展了具有等价递归类型和子类型化的系统的元理论。第五部分讨论多态，包括 ML 风格的类型重构、System F 中更强大的泛型多态、存在量化及其与抽象数据类型的联系，以及有界量化系统中多态与子类型化的结合。第六部分处理类型算子。一章涵盖基本概念；下一章发展 System \( F_\omega \) 及其元理论；再下一章将类型算子和有界量化结合，得到 System \( F_\omega^\leq \)；最后一章是一个结束案例研究。

章节之间的主要依赖关系在图 P-1 中概述。灰色箭头表示后一章的只有部分依赖于前一章。本书讨论的每种语言特性都遵循一个共同的模式。首先是激励性示例；然后是形式定义；然后是类型安全等基本属性的证明；然后（通常在单独的一章中）对元理论进行更深入的研究，导致类型检查算法及其健全性、完备性和终止性的证明；最后（同样在单独的一章中）将这些算法具体实现为 OCaml（Objective Caml）程序。

本书贯穿始终的一个重要示例来源是面向对象编程特性的分析与设计。四个案例研究章节详细介绍了不同的方法——传统命令式对象和类的简单模型（第 18 章）、基于 Java 的核心演算（第 19 章）、使用有界量化对命令式对象的更精细描述（第 27 章），以及在 System \( F_\omega^\leq \) 的纯函数式环境中使用存在类型对对象和类的处理（第 32 章）。

为了使本书足够小，可以在一个学期的高级课程中讲授——并且足够轻，普通研究生可以搬动——有必要排除许多有趣且重要的主题。指称语义和公理语义方法被完全省略；已经有优秀的书籍涵盖这些方法，在此讨论它们会削弱本书强烈的实用主义、面向实现的视角。类型系统与逻辑之间的丰富联系在少数地方被提及，但没有详细发展；虽然重要，但这些会使我们偏离主题太远。许多编程语言的高级特性

![](img/98337557cb307c5c7d8819675d41a501_17_0.png)

## 图 P-1：章节依赖关系

和类型系统仅被一笔带过，例如，依赖类型、交叉类型和 Curry-Howard 对应；关于这些主题的简短章节提供了进一步阅读的起点。最后，除了简要涉足类似 Java 的核心语言（第 19 章）之外，本书完全专注于基于 lambda 演算的系统；然而，在此环境下开发的概念和机制可以直接转移到相关领域，如类型化并发语言、类型化汇编语言和专用对象演算。

## Required Background

本文假设读者没有编程语言理论的预备知识，但读者应具备一定的数学成熟度——特别是离散数学、算法和初等逻辑方面的严格本科课程。

读者应至少熟悉一种高阶函数式编程语言（Scheme、ML、Haskell 等），以及编程语言和编译器的基本概念（抽象语法、BNF 语法、求值、抽象机器等）。这些材料在许多优秀的本科教材中都有；我特别喜欢 Friedman、Wand 和 Haynes (2001) 的《编程语言精要》以及 Scott (1999) 的《编程语言实用范式》。在几个章节中，有 Java (Arnold and Gosling, 1996) 等面向对象语言的经验很有用。

关于类型检查器具体实现的章节以 OCaml（或 Objective Caml，一种流行的 ML 方言）呈现大量代码片段。在这些章节中，事先了解 OCaml 有帮助，但并非绝对必要；只使用了语言的一小部分，特性在首次出现时会加以解释。这些章节构成了与本书其余部分不同的线索，如果需要，可以完全跳过。

目前最好的 OCaml 教材是 Cousineau 和 Mauny (1998)。随 OCaml 发行版提供的教程材料（可在 http://caml.inria.fr 和 http://www.ocaml.org 获取）也非常易读。

熟悉 ML 的另一种主要方言 Standard ML 的读者应该能够轻松跟上 OCaml 代码片段。Standard ML 的流行教材包括 Paulson (1996) 和 Ullman (1997) 的著作。

## Course Outlines

中级或高级研究生课程应该能够在一个学期内讲授本书的大部分内容。图 P-2 给出了一个高级-



level course for doctoral students at the University of Pennsylvania (two 90-minute lectures a week, assuming minimal prior preparation in programming language theory but moving quickly).

宾夕法尼亚大学面向博士生的课程（每周两节 90 分钟的讲座，假设学生对编程语言理论几乎没有预先准备，但进度较快）。

For an undergraduate or an introductory graduate course, there are a number of possible paths through the material. A course on type systems in programming would concentrate on the chapters that introduce the various typing features and illustrate their uses and omit most of the metatheory and implementation chapters. Alternatively, a course on basic theory and implementation of type systems would progress through all the early chapters, probably skipping Chapter 12 (and perhaps 18 and 21) and sacrificing the more advanced material toward the end of the book. Shorter courses can also be constructed by selecting particular chapters of interest using the dependency diagram in Figure P-1.

对于本科生或入门级研究生课程，教材内容有多种可能的教学路径。编程语言类型系统课程将侧重于介绍各种类型特征并说明其用途的章节，同时省略大部分元理论和实现章节。或者，类型系统基本理论与实现课程将覆盖所有早期章节，可能跳过第 12 章（以及可能的第 18 章和第 21 章），并牺牲书末部分的更高级内容。也可以通过使用图 P-1 中的依赖图选择感兴趣的特定章节来构建更短的课程。

The book is also suitable as the main text for a more general graduate course in theory of programming languages. Such a course might spend half to two-thirds of a semester working through the better part of the book and devote the rest to, say, a unit on the theory of concurrency based on Milner's pi-calculus book (1999), an introduction to Hoare Logic and axiomatic semantics (e.g. Winskel, 1993), or a survey of advanced language features such as continuations or module systems.

本书也可作为更通用的研究生编程语言理论课程的主要教材。此类课程可能会花一学期的一半到三分之二的时间学习本书的大部分内容，其余时间用于，例如，基于 Milner 的 π-演算著作（1999）的并发理论单元，Hoare 逻辑和公理语义学入门（例如 Winskel, 1993），或者对高级语言特性（如延续或模块系统）的概述。

In a course where term projects play a major role, it may be desirable to postpone some of the theoretical material (e.g., normalization, and perhaps some of the chapters on metatheory) so that a broad range of examples can be covered before students choose project topics.

在学期项目起主要作用的课程中，可能希望推迟一些理论内容（例如，归一化，以及可能的一些元理论章节），以便在学生选择项目主题之前涵盖广泛的示例。

## Exercises

## 练习

Most chapters include extensive exercises—some designed for pencil and paper, some involving programming examples in the calculi under discussion, and some concerning extensions to the ML implementations of these calculi. The estimated difficulty of each exercise is indicated using the following scale:

大多数章节包含大量练习——有些专为纸笔设计，有些涉及讨论中的演算中的编程示例，有些涉及这些演算的 ML 实现扩展。每个练习的预计难度使用以下等级表示：

- * Quick check 30 seconds to 5 minutes
- ** Easy <= 1 hour
- *** Moderate <= 3 hours
- **** Challenging > 3 hours

- * 快速检查 30 秒至 5 分钟
- ** 简单 <= 1 小时
- *** 中等 <= 3 小时
- **** 具有挑战性 > 3 小时

Exercises marked * are intended as real-time checks of important concepts. Readers are strongly encouraged to pause for each one of these before moving on to the material that follows. In each chapter, a roughly homework-assignment-sized set of exercises is labeled RECOMMENDED.

标记为 * 的练习旨在实时检查重要概念。强烈建议读者在继续学习后续材料之前，为每个这样的练习暂停思考。在每个章节中，大约相当于作业量的一组练习被标记为“推荐”（RECOMMENDED）。

| LECTURE | TOPIC | READING |
|---|---|---|
| 1. | Course overview; history; administrivia | 1, (2) |
| 2. | Preliminaries: syntax, operational semantics | 3, 4 |
| 3. | Introduction to the lambda-calculus | 5.1, 5.2 |
| 4. | Formalizing the lambda-calculus | 5.3, 6, 7 |
| 5. | Types; the simply typed lambda-calculus | 8, 9, 10 |
| 6. | Simple extensions; derived forms | 11 |
| 7. | More extensions | 11 |
| 8. | Normalization | 12 |
| 9. | References; exceptions | 13, 14 |
| 10. | Subtyping | 15 |
| 11. | Metatheory of subtyping | 16, 17 |
| 12. | Imperative objects | 18 |
| 13. | Featherweight Java | 19 |
| 14. | Recursive types | 20 |
| 15. | Metatheory of recursive types | 21 |
| 16. | Metatheory of recursive types | 21 |
| 17. | Type reconstruction | 23 |
| 18. | Universal polymorphism | 23 |
| 19. | Existential polymorphism; ADTs | 24, (25) |
| 20. | Bounded quantification | 26, 27 |
| 21. | Metatheory of bounded quantification | 28 |
| 22. | Type operators | 29 |
| 23. | Metatheory of F_omega | 30 |
| 24. | Higher-order subtyping | 31 |
| 25. | Purely functional objects | 32 |
| 26. | Overflow lecture | |

| 讲座 | 主题 | 阅读 |
|---|---|---|
| 1. | 课程概述；历史；行政事务 | 1, (2) |
| 2. | 预备知识：语法、运行语义 | 3, 4 |
| 3. | λ-演算入门 | 5.1, 5.2 |
| 4. | 形式化 λ-演算 | 5.3, 6, 7 |
| 5. | 类型；简单类型 λ-演算 | 8, 9, 10 |
| 6. | 简单扩展；派生形式 | 11 |
| 7. | 更多扩展 | 11 |
| 8. | 归一化 | 12 |
| 9. | 引用；异常 | 13, 14 |
| 10. | 子类型 | 15 |
| 11. | 子类型的元理论 | 16, 17 |
| 12. | 命令式对象 | 18 |
| 13. | 羽量级 Java | 19 |
| 14. | 递归类型 | 20 |
| 15. | 递归类型的元理论 | 21 |
| 16. | 递归类型的元理论 | 21 |
| 17. | 类型重构 | 23 |
| 18. | 通用多态 | 23 |
| 19. | 存在多态；ADTs | 24, (25) |
| 20. | 有界量化 | 26, 27 |
| 21. | 有界量化的元理论 | 28 |
| 22. | 类型算子 | 29 |
| 23. | F_omega 的元理论 | 30 |
| 24. | 高阶子类型 | 31 |
| 25. | 纯函数式对象 | 32 |
| 26. | 溢出讲座 | |

## Figure P-2: Sample syllabus for an advanced graduate course

## 图 P-2：高级研究生课程示例教学大纲

Complete solutions to most of the exercises are provided in Appendix A. To save readers the frustration of searching for solutions to the few exercises for which solutions are not available, those exercises are marked +-.

大多数练习的完整解答见附录 A。为了避免读者为寻找无解答练习的解答而感到沮丧，那些没有解答的练习标记为 +-。

## Typographic Conventions

## 排版惯例

Most chapters introduce the features of some type system in a discursive style, then define the system formally as a collection of inference rules in one or more figures. For easy reference, these definitions are usually presented in full, including not only the new rules for the features under discussion at the moment, but also the rest of the rules needed to constitute a complete calculus. The new parts are set on a gray background to make the “delta” from previous systems visually obvious.

大多数章节以议论文风格介绍某种类型系统的特征，然后将系统正式定义为一个或多个图表中的推理规则集合。为了方便查阅，这些定义通常完整呈现，不仅包括当前讨论特性的新规则，还包括构成完整演算所需的其余规则。新部分设置在灰色背景上，以便从视觉上明显看出与先前系统的“增量”（delta）。

An unusual feature of the book’s production is that all the examples are mechanically typechecked during typesetting: a script goes through each chapter, extracts the examples, generates and compiles a custom typechecker containing the features under discussion, applies it to the examples, and inserts the checker’s responses in the text. The system that does the hard parts of this, called TinkerType, was developed by Michael Levin and myself (2001). Funding for this research was provided by the National Science Foundation, through grants CCR-9701826, Principled Foundations for Programming with Objects, and CCR-9912352, Modular Type Systems.

本书制作的一个不寻常之处在于，所有示例在排版过程中都会被机械地类型检查：一个脚本会逐章处理，提取示例，生成并编译包含讨论中特性的自定义类型检查器，将其应用于示例，并将检查器的响应插入文本中。完成这项艰苦工作的系统名为 TinkerType，由 Michael Levin 和我本人（2001）开发。这项研究的资金由国家科学基金会通过拨款 CCR-9701826（面向对象编程的原则性基础）和 CCR-9912352（模块化类型系统）提供。

## Electronic Resources

## 电子资源

A web site associated with this book can be found at the following URL: http://www.cis.upenn.edu/~bcpierce/tapl

与本书相关的网站可在以下网址找到：http://www.cis.upenn.edu/~bcpierce/tapl

Resources available on this site include errata for the text, suggestions for course projects, pointers to supplemental material contributed by readers, and a collection of implementations (typecheckers and simple interpreters) of the calculi covered in each chapter of the text.

该网站提供的资源包括本勘误表、课程项目建议、读者投稿的补充材料指针，以及文本中每章所涵盖演算的一组实现（类型检查器和简单解释器）。

These implementations offer an environment for experimenting with the examples in the book and testing solutions to exercises. They have also been polished for readability and modifiability and have been used successfully by students in my courses as the basis of both small implementation exercises and larger course projects. The implementations are written in OCaml. The OCaml compiler is available at no cost through http://caml.inria.fr and installs very easily on most platforms.

这些实现为在书中试验示例和测试练习解答提供了环境。它们还经过打磨，以提高可读性和可修改性，并已被我课程中的学生成功用作小型实现练习和大型课程项目的基础。这些实现使用 OCaml 编写。OCaml 编译器可通过 http://caml.inria.fr 免费获取，并在大多数平台上非常容易安装。

Readers should also be aware of the Types Forum, an email list covering all aspects of type systems and their applications. The list is moderated to ensure reasonably low volume and a high signal-to-noise ratio in announcements and discussions. Archives and subscription instructions can be found at http://www.cis.upenn.edu/~bcpierce/types.

读者还应了解 Types Forum（类型论坛），这是一个涵盖类型系统及其应用各个方面的电子邮件列表。该列表经过管理，以确保公告和讨论的音量适中且信噪比高。存档和订阅说明可在 http://www.cis.upenn.edu/~bcpierce/types 上找到。

## Acknowledgments

## 致谢

Readers who find value in this book owe their biggest debt of gratitude to four mentors—Luca Cardelli, Bob Harper, Robin Milner, and John Reynolds—who taught me most of what I know about programming languages and types.

从本书中获得价值的读者，最大的感激之情应归于四位导师——Luca Cardelli、Bob Harper、Robin Milner 和 John Reynolds——他们教会了我关于编程语言和类型的大部分知识。

The rest I have learned mostly through collaborations; besides Luca, Bob, Robin, and John, my partners in these investigations have included Martin Abadi, Gordon Plotkin, Randy Pollack, David N. Turner, Didier Rémy, Davide Sangiorgi, Adriana Compagnoni, Martin Hofmann, Giuseppe Castagna, Martin Steffen, Kim Bruce, Naoki Kobayashi, Haruo Hosoya, Atsushi Igarashi, Philip Wadler, Peter Buneman, Vladimir Gapeyev, Michael Levin, Peter Sewell, Jérôme Vouillon, and Eijiro Sumii. These collaborations are the foundation not only of my understanding, but also of my pleasure in the topic.

其余知识主要通过合作获得；除了 Luca、Bob、Robin 和 John 之外，这些调查中的合作伙伴还包括 Martin Abadi、Gordon Plotkin、Randy Pollack、David N. Turner、Didier Rémy、Davide Sangiorgi、Adriana Compagnoni、Martin Hofmann、Giuseppe Castagna、Martin Steffen、Kim Bruce、Naoki Kobayashi、Haruo Hosoya、Atsushi Igarashi、Philip Wadler、Peter Buneman、Vladimir Gapeyev、Michael Levin、Peter Sewell、Jérôme Vouillon 和 Eijiro Sumii。这些合作不仅是我理解的基础，也是我对该主题乐趣的基础。

The structure and organization of this text have been improved by discussions on pedagogy with Thorsten Altenkirch, Bob Harper, and John Reynolds, and the text itself by corrections and comments from Jim Alexander, Penny Anderson, Josh Berdine, Tony Bonner, John Tang Boyland, Dave Clarke, Diego Dainese, Olivier Danvy, Matthew Davis, Vladimir Gapeyev, Bob Harper, Eric Hilsdale, Haruo Hosoya, Atsushi Igarashi, Robert Irwin, Takayasu Ito, Assaf Kfoury, Michael Levin, Vassily Litvinov, Pablo Lopez Olivas, Dave MacQueen, Narciso Martí-Oliet, Philippe Meunier, Robin Milner, Matti Nykänen, Gordon Plotkin, John Prevost, Fermin Reig, Didier Rémy, John Reynolds, James Riely, Ohad Rodeh, Jürgen Schlegelmilch, Alan Schmitt, Andrew Schoonmakers, Olin Shivers, Perdita Stevens, Chris Stone, Eijiro Sumii, Val Tannen, Jérôme Vouillon, and Philip Wadler. (I apologize if I've inadvertently omitted anybody from this list.) Luca Cardelli, Roger Hindley, Dave MacQueen, John Reynolds, and Jonathan Seldin offered insiders' perspectives on some tangled historical points.

本文的结构和组织通过与 Thorsten Altenkirch、Bob Harper 和 John Reynolds 关于教学法的讨论得到了改进，而文本本身则通过 Jim Alexander、Penny Anderson、Josh Berdine、Tony Bonner、John Tang Boyland、Dave Clarke、Diego Dainese、Olivier Danvy、Matthew Davis、Vladimir Gapeyev、Bob Harper、Eric Hilsdale、Haruo Hosoya、Atsushi Igarashi、Robert Irwin、Takayasu Ito、Assaf Kfoury、Michael Levin、Vassily Litvinov、Pablo Lopez Olivas、Dave MacQueen、Narciso Martí-Oliet、Philippe Meunier、Robin Milner、Matti Nykänen、Gordon Plotkin、John Prevost、Fermin Reig、Didier Rémy、John Reynolds、James Riely、Ohad Rodeh、Jürgen Schlegelmilch、Alan Schmitt、Andrew Schoonmakers、Olin Shivers、Perdita Stevens、Chris Stone、Eijiro Sumii、Val Tannen、Jérôme Vouillon 和 Philip Wadler 的更正和意见得到了改进。（如果我无意中遗漏了名单上的任何人，请原谅。）Luca Cardelli、Roger Hindley、Dave MacQueen、John Reynolds 和 Jonathan Seldin 对一些复杂的历史要点提供了内部人士的视角。

The participants in my graduate seminars at Indiana University in 1997 and 1998 and at the University of Pennsylvania in 1999 and 2000 soldiered through early versions of the manuscript; their reactions and comments gave me crucial guidance in shaping the book as you see it. Bob Prior and his team from The MIT Press expertly guided the manuscript through the many phases of the publication process. The book's design is based on LATEX macros developed by Christopher Manning for The MIT Press.

1997 年和 1998 年在印第安纳大学以及 1999 年和 2000 年在宾夕法尼亚大学的研究生研讨会参与者们通读了手稿的早期版本；他们的反应和评论为塑造您现在看到的这本书提供了关键指导。来自 MIT 出版社的 Bob Prior 及其团队专业地指导手稿经历了出版过程的多个阶段。本书的设计基于 Christopher Manning 为 MIT 出版社开发的 LATEX 宏。

> Proofs of programs are too boring for the social process of mathematics to work. —Richard DeMillo, Richard Lipton, and Alan Perlis, 1979

> 程序证明太枯燥，无法让数学的社会过程发挥作用。——Richard DeMillo、Richard Lipton 和 Alan Perlis，1979

> ... So don't rely on social processes for verification. —David Dill, 1999

> ... 因此，不要依赖社会过程进行验证。——David Dill，1999

> Formal methods will never have a significant impact until they can be used by people that don't understand them. —attributed to Tom Melham

> 形式化方法永远不会产生重大影响，直到它们能被不理解它们的人使用。——归因于 Tom Melham





## 1 简介

### 1.1 计算机科学中的类型

现代软件工程认识到一系列广泛的形式化方法，用于帮助确保系统行为符合其期望行为的某些规范（无论是隐式还是显式）。在光谱的一端是霍尔逻辑、代数规范语言、模态逻辑和指称语义等强大的框架。这些方法可用于表达非常一般的正确性属性，但使用起来往往很麻烦，并要求程序员具备相当的专业水平。在光谱的另一端是能力相对有限的技术——其能力足够有限，以至于自动检查器可以内置到编译器、链接器或程序分析器中，因此即使不熟悉底层理论的程序员也可以使用。这种轻量级形式化方法的一个著名实例是模型检查器，即在芯片设计或通信协议等有限状态系统中查找错误的工具。另一种日益流行的方法是运行时监控，这是一组技术，允许系统动态地检测其组件何时未按照规范运行。但相比之下，最流行且最成熟的轻量级形式化方法是类型系统，也是本书的核心关注点。

与许多被大型社区共享的术语一样，要定义“类型系统”，使其既涵盖编程语言设计者和实现者的非正式用法，又足够具体以具有实际意义，是很困难的。一个合理的定义如下：

> 类型系统是一种可处理的句法方法，通过根据短语计算的值的种类对其进行分类，来证明某些程序行为的不存在。

以下几点值得评论。首先，该定义将类型系统识别为推理程序的工具。这种表述反映了本书面向编程语言中发现的类型系统的取向。更广泛地说，术语*类型系统*（或*类型理论*）指的是逻辑、数学和哲学中一个更广泛的研究领域。从这个意义上说，类型系统最早在20世纪初被形式化，作为避免罗素（Russell, 1902）等威胁数学基础的逻辑悖论的方法。在20世纪，类型已成为逻辑学（尤其是证明理论，参见 Gandy, 1976 和 Hindley, 1997）中的标准工具，并渗透到哲学和科学的语言中。该领域的主要里程碑包括罗素最初的*分层类型论*（Whitehead and Russell, 1910）、拉姆齐的*简单类型论*（1925）——这是丘奇简单类型lambda演算（1940）的基础——马丁-勒夫的*构造类型论*（1973, 1984），以及贝拉尔迪、特尔劳和巴伦德雷特的*纯类型系统*（Berardi, 1988; Terlouw, 1989; Barendregt, 1992）。

即使在计算机科学领域，类型系统的研究也有两个主要分支。更侧重实践的分支涉及类型系统在编程语言中的应用，也是本书的主要关注点。更抽象的分支则通过*柯里-霍华德对应*（§9.4）关注各种“纯类型lambda演算”与逻辑变体之间的联系。两个社区都使用相似的概念、符号和技术，但在取向上存在一些重要差异。例如，对类型lambda演算的研究通常关注每个类型正确的计算都保证终止的系统，而大多数编程语言为了支持递归函数定义等特性而牺牲了这一属性。

上述定义中的另一个重要元素是其对*术语分类*（即句法短语）的强调，这些术语根据其执行时将计算的值的属性进行分类。类型系统可以被视为计算程序中术语运行时行为的一种*静态*近似。（此外，分配给术语的类型通常是*组合式*计算的，即表达式的类型仅取决于其子表达式的内容。）

“静态”一词有时会被明确添加——例如，我们谈论“静态类型编程语言”——以区分我们在此考虑的*编译时*分析与 Scheme 等语言中发现的*动态*或*隐式类型*（Sussman and Steele, 1975; Kelsey, Clinger, and Rees, 1998; Dybvig, 1996），其中运行时*类型标签*用于区分堆中不同种类的结构。像“动态类型”这样的术语可以说是误称，可能应该被“动态检查”取代，但这种用法是标准的。由于具有静态性，类型系统必然也是*保守*的：它们可以绝对证明某些不良程序行为的*不存在*，但不能证明其存在，因此有时也必须拒绝实际上在运行时表现良好的程序。例如，像这样的程序：

if <complex test> then 5 else <type error>

即使<复杂测试>始终计算为 true，该程序也会被拒绝为类型错误，因为静态分析无法确定这是事实。保守性与表达性之间的张力是类型系统设计中的一个基本事实。希望允许更多程序被类型化——通过为其部分分配更准确的类型——是推动该领域研究的主要动力。

相关的一点是，大多数类型系统中体现的相对简单的分析无法禁止任意不想要的程序行为；它们只能保证类型正确的程序不存在某些类型的不当行为。例如，大多数类型系统可以静态地检查原始算术运算的参数始终是数字，方法调用中的接收器对象始终提供所请求的方法等，但不能检查除法运算的第二个参数是否非零，或数组访问是否始终在边界内。

给定语言中类型系统可以消除的不良行为通常被称为运行时类型错误。重要的是要记住，这一行为集是每种语言的选择：尽管不同语言中被认为是运行时类型错误的行为之间存在重大重叠，但原则上每个类型系统都带有其旨在防止的行为的定义。每个类型系统的安全性（或健全性）必须相对于其自身的一组运行时错误来判断。

类型分析检测到的不良行为类型不仅限于调用不存在的方法等低级故障：类型系统还用于强制执行更高级别的模块化属性并保护用户定义抽象的完整性。信息隐藏的违反，例如直接访问本应是抽象的数据值的字段，与将整数视为指针并用其使机器崩溃一样，都是运行时类型错误。

类型检查器通常内置到编译器或链接器中。这意味着它们必须能够自动完成工作，无需手动干预或与程序员交互——即，它们必须执行计算上可处理的分析。但是，仍有大量空间要求程序员提供指导，形式为程序中的显式类型注释。通常，这些注释保持得相当轻量，以使程序更容易编写和阅读。但是，原则上，程序满足某些任意规范的完整证明可以编码在类型注释中；在这种情况下，类型检查器实际上将变成证明检查器。像扩展静态检查（Detlefs, Leino, Nelson, and Saxe, 1998）这样的技术正在努力解决类型系统与全规模程序验证方法之间的这一领域，为某些广泛类别的正确性属性实现完全自动检查，这些检查仅依赖于“相当轻量”的程序注释来指导其工作。

同样，我们最感兴趣的是那些不仅在原则上可自动化，而且实际上配备了*高效*类型检查算法的方法。但是，究竟什么算作高效是有争议的。即使像 ML（Damas and Milner, 1982）这样广泛使用的类型系统，在病态情况下也可能表现出巨大的类型检查时间（Henglein and Mairson, 1991）。甚至存在类型检查或类型重建问题是不可判定的语言，但对于这些语言，有可用的算法可以在“大多数实际感兴趣的情况下”快速停止（例如 Pierce and Turner, 2000; Nathadur and Miller, 1988; Pfenning, 1994）。

### 1.2 类型系统的用途

### 检测错误

静态类型检查最明显的好处是它允许早期检测某些编程错误。早期检测到的错误可以立即修复，而不是潜伏在代码中，直到很久以后才被发现，那时程序员正忙于其他事情——或者甚至在程序部署后才被发现。此外，在类型检查期间，错误通常比在运行时更准确地定位，因为在运行时，错误的影响可能要在事情开始出错一段时间后才会显现。

在实践中，静态类型检查会暴露出惊人广泛的错误范围。在丰富类型语言中工作的程序员经常注意到，他们的程序一旦通过类型检查器往往就能“直接运行”，这种情况比他们有理由期望的要频繁得多。一个可能的解释是，不仅琐碎的心智失误（例如，在取平方根之前忘记将字符串转换为数字），而且更深层次的概念错误（例如，在复杂的情况分析中忽略边界条件，或在科学计算中混淆单位），也常常表现为类型层面的不一致。这种效果的强度取决于类型系统的表达能力和具体的编程任务：操作各种数据结构的程序（例如，编译器等符号处理应用程序）为类型检查器提供了比仅涉及少数简单类型（例如科学应用中的数值计算）的程序更多的发挥空间（即使在这里，支持*维度分析* [Kennedy, 1994] 的精细类型系统也可能非常有用）。

从类型系统中获得最大收益通常涉及一些



程序员的关注，以及愿意充分利用语言提供的设施；例如，一个将所有数据结构都编码为列表的复杂程序，得到的编译器帮助不会像为每个结构定义不同数据类型或抽象类型的程序那样多。富有表现力的类型系统提供了许多“技巧”，用于以类型的方式编码关于结构的信息。

对于某些类型的程序，类型检查器也是一种宝贵的维护工具。例如，需要修改复杂数据结构定义的程序员，无需手动搜索大型程序中所有涉及该结构的代码需要修复的位置。一旦数据类型的声明被更改，所有这些位置都会变得类型不一致，只需运行编译器并检查类型检查失败的点，即可列出这些位置。

## 抽象

类型系统支持编程过程的另一种重要方式是强制执行有纪律的编程。特别是，在大规模软件组合的背景下，类型系统构成了用于打包和连接大型系统组件的模块语言的骨干。类型出现在模块（以及类等相关结构）的接口中；事实上，接口本身可以被视为“模块的类型”，提供了模块所提供设施的摘要——这是实现者和用户之间的一种部分契约。

以具有清晰接口的模块来构建大型系统，会导致一种更抽象的设计风格，其中接口的设计和讨论与其实现相互独立。对接口进行更抽象的思考通常会带来更好的设计。

## 文档

在阅读程序时，类型也很有用。过程头和模块接口中的类型声明构成了一种文档，提供了关于行为的有用提示。此外，与嵌入在注释中的描述不同，这种形式的文档不会过时，因为它在每次运行编译器时都会被检查。类型的这一作用在模块签名中尤其重要。

## 语言安全

不幸的是，“安全语言”这一术语甚至比“类型系统”更具争议。虽然人们通常觉得一看到就知道它是什么，但他们对语言安全究竟构成什么的看法，深受其所属语言社区的影响。不过，非正式地说，安全语言可以定义为在编程时使你无法“自断手脚”的语言。

稍微精确一下这个直觉，我们可以说，安全语言是一种保护其自身抽象的语言。每种高级语言都提供对机器服务的抽象。安全是指语言保证这些抽象以及程序员使用语言的定义设施引入的更高级别抽象的完整性的能力。例如，一种语言可能提供带有访问和更新操作的数组，作为底层内存的抽象。使用这种语言的程序员期望，数组只能通过显式使用其上的更新操作来更改——例如，不能通过越过其他数据结构的末尾来写入。同样，人们期望词法作用域变量只能从其作用域内访问，调用栈确实表现得像一个栈，等等。在安全语言中，这些抽象可以被抽象地使用：在不安全语言中，则不能：为了完全理解程序可能（误）如何行为，必须牢记各种低级细节，例如数据结构在内存中的布局以及编译器分配它们的顺序。在极端情况下，不安全语言中的程序可能会破坏不仅其自身的数据结构，甚至运行时系统的数据结构；在这种情况下，结果可能是完全任意的。

语言安全与静态类型安全并不相同。语言安全可以通过静态检查实现，也可以通过运行时检查实现，后者在尝试无意义操作的那一刻捕获它们并停止程序或引发异常。例如，Scheme 是一种安全语言，尽管它没有静态类型系统。

相反，不安全语言通常提供“尽力而为”的静态类型检查器，帮助程序员消除至少最明显的错误，但根据我们的定义，这类语言也不符合类型安全的标准，因为它们通常无法提供任何保证，即类型正确的程序行为良好——这些语言的类型检查器可以暗示运行时类型错误的存在（这当然总比没有好），但不能证明其不存在。

| | 静态检查 | 动态检查 |
|---|---|---|
| 安全 | ML, Haskell, Java, 等 | Lisp, Scheme, Perl, Postscript, 等 |
| 不安全 | C, C++, 等 | |

前面表格中右下角条目为空的原因在于，一旦具备在运行时强制执行大多数操作安全性的设施，检查所有操作的额外成本就很小了。（实际上，有一些动态检查的语言，例如，针对具有最小操作系统的微型计算机的一些 Basic 方言，确实提供了读写任意内存位置的低级原语，这些原语可能被滥用以破坏运行时系统的完整性。）

仅靠静态类型通常无法实现运行时安全。例如，上面表格中列为安全的所有语言实际上都会动态执行数组边界检查！同样，静态检查的语言有时会选择提供某些操作（例如，Java 中的向下转型运算符——参见 §15.5），其类型检查规则实际上是不健全的——语言安全是通过动态检查每个此类结构的使用来获得的。

语言安全很少是绝对的。安全语言通常为程序员提供“逃生舱”，例如调用用其他（可能不安全）语言编写的代码的外部函数。事实上，这种逃生舱有时会以受控形式在语言本身中提供——OCaml 中的 Obj.magic (Leroy, 2000)、Standard ML 的 New Jersey 实现中的 Unsafe.cast 等。Modula-3 (Cardelli et al., 1989; Nelson, 1991) 和 C# (Wille, 2000) 更进一步，提供了一种“不安全子语言”，旨在实现诸如垃圾收集器等低级运行时设施。这种子语言的特殊功能只能在明确标记为不安全的模块中使用。

Cardelli (1996) 阐述了一种略有不同的语言安全观点，区分了所谓的可捕获和不可捕获的运行时错误。可捕获错误会导致计算立即停止（或引发可以在程序中干净处理的异常），而不可捕获错误可能允许计算继续（至少持续一段时间）。不可捕获错误的一个例子可能是在类似 C 的语言中访问数组末尾之外的数据。根据这种观点，安全语言是一种在运行时防止不可捕获错误的语言。

另一个观点关注可移植性；它可以用口号表达：“安全语言完全由其程序员手册定义。” 让语言的定义成为程序员为了预测语言中每个程序的行为而需要理解的事物集合。那么，类似 C 这样的语言的手册并不构成定义，因为某些程序（例如，涉及未检查数组”

- 静态消除数组边界检查是类型系统设计者长期的目标。原则上，必要的机制（基于依赖类型——参见 §30.5）已被很好地理解，但将它们打包成一种平衡表达能力、类型检查的可预测性和可处理性以及程序注释复杂性的形式，仍然是一个重大挑战。该领域的一些最新进展由 Xi 和 Pfenning (1998, 1999) 描述。





访问或指针运算) 如果不了解特定 C 编译器在内存中布局结构体的细节等，就无法预测，且同一程序在不同编译器下执行时可能表现出截然不同的行为。相比之下， 和 的手册（以不同程度的严谨性）规定了该语言中所有程序的确切行为。类型正确的程序在任何这些语言的正确实现下都会产生相同的结果。

## 效率

计算机科学中最早的类型系统始于 20 世纪 50 年代的 Fortran（Backus, 1981）等语言，其引入目的是通过区分整数值算术表达式和实数值算术表达式来提高数值计算的效率；这使得编译器能够使用不同的表示，并为基本操作生成适当的机器指令。在安全语言中，通过消除许多原本需要用于保证安全的动态检查（通过静态证明它们始终会被满足），可以进一步提高效率。如今，大多数高性能编译器在优化和代码生成阶段严重依赖类型检查器收集的信息。即使是对于本身没有类型系统的语言，编译器也会努力恢复对这些类型信息的近似。

依赖类型信息的效率改进可能来自一些令人惊讶的地方。例如，最近的研究表明，不仅代码生成决策，而且并行科学程序中的指针表示也可以使用类型分析生成的信息来改进。Titanium 语言（Yelick et al., 1998）使用类型推断技术来分析指针的作用域，并能在此基础上做出比程序员显式手动调优其程序更好的可测量决策。ML Kit 编译器使用一种强大的区域推断算法（Gifford, Jouvelot, Lucassen, and Sheldon, 1987; Jouvelot and Gifford, 1991; Talpin and Jouvelot, 1992; Tofte and Talpin, 1994, 1997; Tofte and Birkedal, 1998），以基于栈的内存管理替换大部分（在某些程序中为全部）垃圾回收的需求。

## 进一步的应用

除了在编程和语言设计中的传统用途外，类型系统现在还在计算机科学及相关学科中以更多具体的方式应用。这里仅略举几例。

类型系统日益重要的应用领域是计算机和网络安全。例如，静态类型是 Java 安全模型以及面向网络设备的 JINI“即插即用”架构（Arnold et al., 1999）的核心，也是可携带证明代码（Proof-Carrying Code）（Necula and Lee, 1996, 1998; Necula, 1997）的关键使能技术。同时，安全社区开发的许多基本思想正在编程语言的语境下被重新探索，它们通常以类型分析的形式出现（例如，Abadi and Banerjee, Heintze, and Riecke, 1999; Abadi, 1999; Leroy and Rouaix, 1998; 等等）。相反，人们越来越有兴趣将编程语言理论直接应用于安全领域的问题（例如，Abadi, 1999; Sumii and Pierce, 2001）。

类型检查和推断算法可以在许多非编译器的程序分析工具中找到。例如，AnnoDomini 是一个用于 Cobol 程序的 2000 年转换实用程序，它基于一种 ML 风格的类型推断引擎（Edirfor et al., 1999）。类型推断技术也已用于别名分析（“O’Callahan and Jackson, 1997”）和异常分析（Leroy and Pessaux, 2000）的工具中。

在自动定理证明中，类型系统（通常是基于依赖类型的非常强大的系统）被用来表示逻辑命题和证明。几种流行的证明助手，包括 Nuprl（Constable et al., 1986）、Lego（Luo and Pollack, 1992; Pollack, 1994）、Coq（Barras et al., 1997）和 Alf（Magnusson and Nordström, 1994），都直接基于类型理论。Constable (1998) 和 Pfenning (1999) 讨论了这些系统的历史。

数据库社区对类型系统的兴趣也在增加，随着“Web 元数据”以文档类型定义（XML 1998）和其他架构（例如新的 XML-Schema 标准（XS 2000））的形式爆炸式增长，用于描述 XML 中结构化数据。用于查询和操作 XML 的新语言提供了直接基于这些架构语言的强大静态类型系统（Hosoya and Pierce, 2000; Hosoya, Vouillon, and Pierce, 2001; Hosoya and Pierce, 2001; Relax, 2000; Shields, 2001）。

类型系统的一个截然不同的应用出现在计算语言学领域，类型化 λ 演算构成了范畴语法等形式主义的基础（van Benthem, 1995; van Benthem and Meulen, 1997; Ranta, 1995; 等等）。

### 1.3 类型系统与语言设计

将类型系统添加到未考虑类型检查而设计的语言中可能很棘手；理想情况下，语言设计应与类型系统设计同步进行。

原因之一是，没有类型系统的语言——即使是安全的、动态检查的语言——也倾向于提供功能或鼓励使类型检查变得困难或不可行的编程惯用法。确实，在类型语言中，类型系统本身通常被视为设计的基础和组织原则，以此为依据考虑设计的其他各个方面。

另一个因素是，类型语言的具体语法往往比无类型语言更复杂，因为必须考虑类型注解。当所有问题都可以一起解决时，设计出清晰易懂的语法就很容易做好。

类型应作为编程语言不可或缺的一部分这一主张，与程序员必须在何处物理编写类型注解以及何处可以由编译器推断的问题有所区别。设计良好的静态类型语言永远不会要求程序员显式且繁琐地维护大量类型信息。不过，关于多少显式类型信息才算过多，存在一些分歧。ML 家族语言的设计者们努力将注解降至最低，使用类型推断方法来恢复必要信息。包括 Java 在内的 C 家族语言选择了稍微冗长一些的风格。

### 1.4 简史

在计算机科学中，最早的类型系统用于对数字的整数和浮点表示做出非常简单的区分（例如，在 Fortran 中）。在 20 世纪 50 年代末和 60 年代初，这种分类被扩展到结构化数据（记录数组等）和高阶函数。在 20 世纪 70 年代，引入了更丰富的概念（参数多态、抽象数据类型、模块系统和子类型），类型系统成为一个独立的领域。与此同时，计算机科学家开始意识到编程语言中的类型系统与数理逻辑中研究的类型系统之间的联系，从而产生了持续至今的丰富互动。

图 1-1 展示了计算机科学类型系统历史上一些重要节点的简要（且极不完整！）年表。相关的逻辑发展以斜体列出，以显示该领域贡献的重要性。右侧列中的引文可在参考文献中找到。

| 年代 | 主题 | 参考文献 |
| :--- | :--- | :--- |
| 1870s | 形式逻辑的起源 | Frege (1879) |
| 1900s | 数学的形式化 | Whitehead and Russell (1910) |
| 1930s | 无类型 λ 演算 | Church (1941) |
| 1940s | 简单类型化 λ 演算 | Church (1940), Curry and Feys (1958) |
| 1950s | Fortran | Backus (1981) |
| 1950s | Algol-60 | Naur et al. (1963) |
| 1960s | Automath 项目 | de Bruijn (1980) |
| 1960s | Simula | Birtwistle et al. (1979) |
| 1960s | Curry-Howard 对应 | Howard (1980) |
| 1960s | Algol-68 | (van Wijngaarden et al., 1975) |
| 1970s | Pascal | Wirth (1971) |
| 1970s | Martin-Löf 类型理论 | Martin-Löf (1973, 1982) |
| 1970s | System F, Fω | Girard (1972) |
| 1970s | 多态 λ 演算 | Reynolds (1974) |
| 1970s | CLU | Liskov et al. (1981) |
| 1970s | 多态类型推断 | Milner (1978), Damas and Milner (1982) |
| 1970s | ML | Gordon, Milner, and Wadsworth (1979) |
| 1970s | 交叉类型 | Coppo and Dezani (1978) |
| | | Coppo, Dezani, and Sallé (1979), Pottinger (1980) |
| 1980s | NuPRL 项目 | Constable et al. (1986) |
| 1980s | 子类型 | Reynolds (1980), Cardelli (1984), Mitchell (1984a) |
| 1980s | 作为存在类型的 ADT | Mitchell and Plotkin (1988) |
| 1980s | 构造演算 | Coquand (1985), Coquand and Huet (1988) |
| 1980s | 线性逻辑 | Girard (1987), Girard et al. (1989) |
| 1980s | 有界量化 | Cardelli and Wegner (1985) |
| | | Curien and Ghelli (1992), Cardelli et al. (1994) |
| 1980s | 爱丁堡逻辑框架 | Harper, Honsell, and Plotkin (1992) |
| 1980s | Forsythe | Reynolds (1988) |
| 1980s | 纯类型系统 | Barendregt (1991) |
| 1980s | 依赖类型与模块化 | Burstall and Lampson (1984), MacQueen (1986) |
| 1980s | Quest | Cardelli (1991) |
| 1980s | 效应系统 | Gifford et al. (1987), Talpin and Jouvelot (1992) |
| 1980s | 行变量；可扩展记录 | Wand (1987), Rémy (1989) |
| | | Cardelli and Mitchell (1991) |
| 1990s | 高阶子类型 | Cardelli (1990), Cardelli and Longo (1991) |
| 1990s | 类型化中间语言 | Tarditi, Morrisett, et al. (1996) |
| 1990s | 对象演算 | Abadi and Cardelli (1996) |
| 1990s | 半透明类型与模块化 | Harper and Lillibridge (1994), Leroy (1994) |
| 1990s | 类型化汇编语言 | Morrisett et al. (1998) |





### 1.5 相关阅读

虽说本书力求自包含，但该领域太过庞大，可从太多角度切入，一本书难以做到面面俱到。本节列出了几个其他不错的入门资料。

卡德利 (1996) 和米切尔 (1990b) 的手册文章对该领域进行了快速介绍。

巴恩德雷格特 (1992) 的文章更适合数学倾向较强的读者。

米切尔的巨著《编程语言基础》(1996) 涵盖了基本的 λ-演算、多种类型系统以及语义学的诸多方面。侧重于语义而非实现问题。

雷诺兹的《编程语言理论》(1998b) 是一本研究生水平的编程语言理论综述，对多态、子类型和交叉类型进行了精彩的阐述。

施密特 (1994) 的《类型化编程语言结构》在语言设计的背景下阐述了类型系统的核心概念，包括若干章关于传统命令式语言的内容。

因德利的专著《简单类型理论基础》(1997) 是关于简单类型 λ-演算及其相关系统研究结果的精彩汇编。其覆盖范围是深入而非广泛。

阿巴迪和卡德利的《对象理论》(1996) 发展了与本书大部分相同的材料，淡化了实现方面，而是专注于将这些思想应用于面向对象编程的基础处理。

金·布鲁斯的《面向对象语言基础：类型与语义》(2002) 涵盖了类似的领域。关于面向对象类型系统的入门材料也可在帕尔斯伯格和施瓦茨巴赫 (1994) 以及卡斯塔尼亚 (1997) 中找到。

冈特 (1992)、温斯凯尔 (1993) 和米切尔 (1996) 的教科书深入涵盖了无类型和类型化语言的语义基础。亨尼西 (1990) 也详细介绍了操作语义。

在范畴论的数学框架内，关于类型语义的基础也可在许多来源中找到，包括雅各布斯 (1999)、阿斯佩蒂和隆戈 (1991) 以及克罗尔 (1994) 的著作；简要入门可参见《计算机科学家范畴论基础》(皮尔斯，1991a)。

吉拉尔、拉丰和泰勒的《证明与类型》(1989) 探讨了类型系统的逻辑方面（如柯里-霍华德对应等）。它还包括其创造者对系统 F 的描述，以及一个介绍线性逻辑的附录。

类型与逻辑之间的联系在彭宁的《计算与演绎》(2001) 中得到进一步探讨。汤普森的《类型理论与函数式编程》(1991) 和特纳的《函数式语言的构造性基础》(1991) 侧重于从逻辑视角探讨函数式编程（在 Haskell 或 Miranda 的“纯函数式编程”意义上）与构造性类型理论之间的联系。

古博-拉雷克和麦基的《证明理论与自动演绎》(1997) 中发展了若干来自证明理论的相关主题。逻辑和哲学中类型的历史在康斯特布尔 (1998)、沃德勒 (2000)、惠特 (1990) 和彭宁 (1999) 的文章、拉恩的博士论文 (1997) 以及格拉顿-吉尼斯 (2001) 和索马鲁加 (2000) 的著作中有更详细的描述。

> 事实证明，为了避免对编程语言类型健全性做出错误和令人尴尬的声明，需要进行大量仔细的分析。因此，类型系统的分类、描述和研究已成为一门正式的学科。
> —卢卡·卡德利 (1996)

## 2 数学预备知识

在开始之前，我们需要建立一些常用记号并陈述一些基本的数学事实。大多数读者只需浏览本章，并在必要时回头查阅。

### 2.1 集合、关系与函数

- 2.1.1 定义：我们对集合使用标准记号：花括号用于显式列出集合的元素 { ... }，或通过“理解”展示如何从一个集合构造另一个集合 ({x ∈ S | ...})，∅ 表示空集，S \ T 表示 S 和 T 的差集（即属于 S 但不属于 T 的元素的集合）。集合 S 的大小记作 |S|。S 的幂集，即 S 的所有子集的集合，记作 P(S)。□

- 2.1.2 定义：自然数集 {0, 1, 2, 3, 4, 5, ...} 用符号 ℕ 表示。如果一个集合的元素可以与自然数一一对应，则称该集合为可数集。□

- 2.1.3 定义：集合 S1, S2, ..., Sn 上的 n 元关系是一个集合 R ⊆ S1 × S2 × ... × Sn，由 S1 到 Sn 的元素组成的元组构成。如果 (s1, ..., sn) 是 R 的元素，则我们说元素 s1 ∈ S1 到 sn ∈ Sn 由 R 相关。□

- 2.1.4 定义：集合 S 上的一元关系称为 S 上的谓词。如果 s ∈ P，则我们说 P 对元素 s ∈ S 成立。为强调这一直觉，我们常写 P(s) 而非 s ∈ P，将 P 视为将 S 的元素映射到真值的函数。□

- 2.1.5 定义：集合 S 和 T 上的二元关系 R 称为二元关系。我们常写 s R t 而非 (s, t) ∈ R。当 S 和 T 是同一集合 U 时，我们说 R 是 U 上的二元关系。□

- 2.1.6 定义：为提高可读性，三元或更高元关系常使用“混缀”具体语法书写，其中关系中的元素由一组共同构成关系名称的符号序列分隔。例如，对于第 9 章中简单类型 λ-演算的类型关系，我们写 \(\Gamma \vdash s : T\) 表示“三元组 \((\Gamma, s, T)\) 属于类型关系”。

- 2.1.7 定义：集合 S 和 T 上关系 R 的定义域，记作 \(dom(R)\)，是满存在某个 \(t\) 使得 \((s, t) \in R\) 的元素 \(s \in S\) 的集合。R 的陪域或值域，记作 \(range(R)\)，是满存在某个 \(s\) 使得 \((s, t) \in R\) 的元素 \(t \in T\) 的集合。

- 2.1.8 定义：集合 S 和 T 上的关系 R 称为从 S 到 T 的偏函数，如果每当 \((s, t_1) \in R\) 且 \((s, t_2) \in R\) 时，都有 \(t_1 = t_2\)。此外，如果 \(dom(R) = S\)，则 R 称为从 S 到 T 的全函数（或简称函数）。

- 2.1.9 定义：从 S 到 T 的偏函数 R 在参数 \(s \in S\) 上被认为是定义的，如果 \(s \in dom(R)\)，否则未定义。我们写 \(f(x) \uparrow\) 或 \(f(x) = \perp\) 表示“f 在 x 上未定义”，写 \(f(x) \downarrow\) 表示“f 在 x 上已定义”。

在某些实现章节中，我们还需要定义在某些输入上可能失败的函数（参见，例如，图 22-2）。区分失败（一种合法且可观察的结果）与发散非常重要；一个可能失败的函数可以是偏函数（即也可能发散）或全函数（必须始终返回结果或显式失败）——事实上，我们常有兴趣证明全性。当 f 在输入 x 上返回失败结果时，我们写 \(f(x) = \text{fail}\)。

正式地说，一个从 S 到 T 且可能失败的函数实际上是一个从 S 到 \(T \cup \{\text{fail}\}\) 的函数，其中假设 \(\text{fail}\) 不属于 T。

- 2.1.10 定义：假设 R 是集合 S 上的二元关系，P 是 S 上的谓词。如果每当 \(s R s'\) 且 \(P(s)\) 时，也有 \(P(s')\)，则我们说 P 被 R 保存。

### 2.2 有序集合

- 2.2.1 定义：集合 S 上的二元关系 R 是自反的，如果 R 将 S 的每个元素与其自身相关——即，对所有 \(s \in S\)，都有 \(s R s\)（或 \((s, s) \in R\)）。R 是对称的，如果 \(s R t\) 蕴含 \(t R s\)，对 S 中的所有 s 和 t 成立。R 是传递的，如果 \(s R t\) 和 \(t R u\) 共同蕴含 \(s R u\)。R 是反对称的，如果 \(s R t\) 和 \(t R s\) 共同蕴含 \(s = t\)。





2.2.2 定义：集合 S 上自反且传递的关系 R 称为 S 上的 *预序*。（当我们提到“预序集 S”时，我们总是指 S 上某个特定的预序 R。）预序通常使用 $\le$ 或 $\subseteq$ 等符号表示。我们写 $s < t$（“s 严格小于 t”）表示 $s \le t \land s \ne t$。一个（集合 S 上的）预序如果还具有反对称性，则称为 S 上的 *偏序*。如果偏序 $\le$ 还具有如下性质：对于 S 中的每个 s 和 t，要么 $s \le t$，要么 $t \le s$，则称为 *全序*。

2.2.3 定义：假设 $\le$ 是集合 S 上的偏序，且 s 和 t 是 S 的元素。若元素 $j \in S$ 满足以下条件，则称其为 s 和 t 的 *连接*（或 *最小上界*）：
- 1. $s \le j$ 且 $t \le j$；
- 2. 对于 S 中任何满足 $s \le k$ 和 $t \le k$ 的元素 $k$，都有 $j \le k$。

类似地，若元素 $m \in S$ 满足以下条件，则称其为 s 和 t 的 *交会*（或 *最大下界*）：
- 1. $m \le s$ 且 $m \le t$；
- 2. 对于 S 中任何满足 $n \le s$ 和 $n \le t$ 的元素 $n$，都有 $n \le m$。

2.2.4 定义：集合 S 上自反、传递且对称的关系称为 S 上的 *等价关系*。

2.2.5 定义：假设 R 是集合 S 上的二元关系。R 的 *自反闭包* 是包含 R 的最小自反关系 R’。（“最小”的含义是：若 R” 是包含 R 中所有对的另一个自反关系，则有 R’ $\subseteq$ R”。）类似地，R 的 *传递闭包* 是包含 R 的最小传递关系 R’。R 的传递闭包常写作 R$^+$。R 的 *自反传递闭包* 是包含 R 的最小自反且传递的关系。它常写作 R*。

2.2.6 练习 [**, -]：** 假设给定集合 S 上的关系 R。定义关系 R' 如下：$R' = R \cup \{(s,s) \mid s \in S\}$。即，R’ 包含 R 中的所有对以及所有形式为 (s,s) 的对。证明 R’ 是 R 的自反闭包。

2.2.7 练习 [**, -]：** 以下是关系 R 传递闭包的一种更具建设性的定义。首先，我们定义以下对集序列：$R_0 = R$，$R_{i+1} = R_i \cup \{(s,u) \mid \text{存在 } t，使得 (s,t) \in R_i \text{ 且 } (t,u) \in R_i\}$

即，我们通过向 $R_i$ 添加从 $R_i$ 中已有对经“一步传递”可得的所有对来构造每个 $R_{i+1}$。最后，定义关系 $R^+$ 为所有 $R_i$ 的并集：

$R^+ = \bigcup_i R_i$

证明这个 $R^+$ 确实是 $R$ 的传递闭包——即，它满足定义 2.2.5 中给出的条件。

2.2.8 练习 [**★', →]：** 假设 $R$ 是集合 $S$ 上的二元关系，$P$ 是 $S$ 上被 $R$ 保持的谓词。证明 $P$ 也被 $R^+$ 保持。

2.2.9 定义：假设集合 $S$ 上有一个预序 $\le$。$\le$ 中的 *递减链* 是 $S$ 元素的一个序列 $s_1, s_2, s_3, \dots$，使得序列中的每个成员都严格小于其前驱：对每个 $i$，都有 $s_{i+1} < s_i$。（链可以是有限的也可以是无限的，但我们更关注无限链，如下一条定义所示。）

2.2.10 定义：假设集合 $S$ 上有一个预序 $\le$。如果 $\le$ 不包含任何无限递减链，则称其为 *良基*。例如，自然数上的通常序 $0 < 1 < 2 < 3 < \dots$ 是良基的，但整数上的相同序 $\dots < -3 < -2 < -1 < 0 < 1 < 2 < 3 < \dots$ 不是。我们有时会省略明确提及 $\le$，而直接称 $S$ 为 *良基集*。

### 2.3 序列

2.3.1 定义：*序列* 通过列出其元素并用逗号分隔来表示。我们将逗号既用作向序列任一端添加元素的“cons”操作，也用作序列上的“append”操作。例如，若 $a$ 是序列 $3, 2, 1$，$b$ 是序列 $5, 6$，则 $0, a$ 表示序列 $0, 3, 2, 1$，而 $a, 0$ 表示 $3, 2, 1, 0$，$b, a$ 表示 $5, 6, 3, 2, 1$。（只要我们不需要讨论序列的序列，将逗号同时用于“cons”和“append”操作就不会产生混淆。）从 $1$ 到 $n$ 的数字序列简写为 $1..n$（仅两个点）。我们写 $|a|$ 表示序列 $a$ 的长度。空序列写作 $\bullet$ 或空白。若一个序列包含与另一个序列完全相同的元素（可能顺序不同），则称其为另一序列的 *排列*。

### 2.4 归纳

归纳证明在编程语言理论中无处不在，如同在计算机科学的大多数领域一样。这些证明中的许多都基于以下原则之一。

#### 2.4.1 公理 [自然数上的普通归纳原理]：
假设 P 是自然数上的一个谓词。则：
- 若 P(0) 成立；
- 且对所有 i，P(i) 蕴含 P(i + 1)；
- 则 P(n) 对所有 n 成立。

### 2.4.2 公理 [自然数上的完全归纳原理]：
假设 P 是自然数上的一个谓词。则：
- 若对于每个自然数 n，
- 在已知所有 i < n 时 P(i) 成立的前提下，
- 我们可以证明 P(n)；
- 则 P(n) 对所有 n 成立。

### 2.4.3 定义：自然数对上的字典序（或称“字典顺序”）定义如下：(m, n) <= (m', n') 当且仅当 m < m'，或者 m = m' 且 n <= n'。

### 2.4.4 公理 [字典序归纳原理]：假设 P 是自然数对上的一个谓词。
- 若对于每个自然数对 (m, n)，
- 在已知所有 (m', n') < (m, n) 时 P(m', n') 成立的前提下，
- 我们可以证明 P(m, n)；
- 则 P(m, n) 对所有 m, n 成立。

字典序归纳原理是 *嵌套归纳* 证明的基础，其中归纳证明的某些情况通过“内部归纳”进行。它可以推广到数字三元组、四元组等的字典序归纳。（对对进行归纳较为常见；对三元组偶尔有用；超出三元组则很少见。）

第 3 章中的定理 3.3.4 将介绍另一种归纳证明格式，称为 *结构归纳*，它对于关于树结构（如项或类型推导）的证明特别有用。归纳推理的数学基础将在第 21 章中更详细地讨论，届时我们将看到所有这些特定的归纳原理都是单一更深层思想的实例。

### 2.5 背景阅读

如果本章总结的材料对您来说不熟悉，您可能希望先进行一些背景阅读。对此有许多资料来源，但 Winskel 的著作（1993）是理解归纳直观概念的特别好选择。Davey 和 Priestley（1990）的开头部分对有序集合进行了出色的回顾。Halmos（1987）是基本集合论的良好入门。

## 第一部分

## 未类型化系统

## 3 未类型化算术表达式

要严谨地讨论类型系统及其性质，我们需要从正式处理编程语言的一些更基本方面入手。特别是，我们需要清晰、精确且在数学上可处理的工具，用于表达和推理程序的语法与语义。

本章和下一章将为数字和布尔值的小型语言开发所需的工具。这种语言简单到几乎不值得考虑，但它作为引入几个基本概念——抽象语法、归纳定义与证明、求值以及运行时错误建模——的直接载体。第 5 至 7 章将针对一种更强大的语言——未类型化 λ-演算——阐述同样的故事，其中我们还必须处理名称绑定和替换。更进一步，第 8 章开始研究真正的类型系统，回到本章的简单语言，并用其来介绍静态类型的基本概念。第 9 章将这些概念扩展到 λ-演算。

### 3.1 引言

本章使用的语言仅包含少数几种语法形式：布尔常量 true 和 false、条件表达式、数字常量 0、算术运算符 succ（后继）和 pred（前驱），以及一个测试操作 iszero，当应用于 0 时返回 true，当应用于其他数字时返回 false。这些形式可由以下语法紧凑地总结。

本章研究的系统是布尔值和数字的未类型化演算（图 3-2，第 41 页）。相关的 OCaml 实现（在网络仓库中称为 arith）在第 4 章中有描述。下载和构建此检查器的说明可在 http://www.cis.upenn.edu/~bcpierce/tapl 找到。





| t ::= | 术语： |
|---|---|
| true | 常量 true |
| false | 常量 false |
| if t then t else t | 条件表达式 |
| 0 | 常量零 |
| succ t | 后继 |
| pred t | 前驱 |
| iszero t | 零测试 |

本语法（以及全书）所采用的惯例与标准 BNF 相近（参见 Aho, Sethi, 和 Ullman, 1986）。第一行（t ::=）声明我们正在定义术语集，并将使用字母 t 来遍历术语。随后的每一行都给出了术语的一种替代语法形式。在符号 t 出现的每个位置，我们都可以用任何术语来替换。右侧的斜体短语仅为注释。

此语法规则右侧的符号 t 称为元变量。它之所以是变量，是因为它是某个特定术语的占位符；之所以是“meta”，是因为它不是对象语言（即我们目前正在描述语法的简单编程语言）的变量，而是元语言（即给出描述的记法）的变量。（事实上，当前的对象语言甚至没有变量；我们将在第 5 章中引入变量。）前缀 meta- 源自元数学，这是逻辑学的一个子领域，其研究对象是用于数学和逻辑推理的系统（包括编程语言）的数学性质。该领域还赋予我们“元理论”这一术语，指的是关于某个特定逻辑系统（或编程语言）所能做出的所有真陈述的集合，并由此延伸，指对这类陈述的研究。因此，本书中诸如“子类型的元理论”之类的短语可以理解为“关于具有子类型的系统的性质的形式研究”。

全书中，我们使用元变量 t，以及 s、u、r 等其他字母和 t1、s' 等变体，来代表我们当前讨论的任何对象语言中的术语；随着内容的推进，还会引入其他字母，用于代表来自其他语法范畴的表达式。元变量惯例的完整总结见附录 B。

目前，term 和 expression 这两个词混用。从第 8 章开始，当我们开始讨论具有类型等额外语法范畴的演算时，我们将使用 expression 来指代各种语法短语（包括术语表达式、类型表达式、种类表达式等），而将 term 保留用于更专门的含义，即表示计算的短语（也就是可以替换为元变量 t 的短语）。

### 3.1 简介

在当前语言中，一个程序只是由上述语法给出的形式构建的术语：以下是一些程序示例，以及对它们求值的结果：

```
if false then 0 else 1;
> 1

iszero (pred (succ 0));
> true
```

全书中，符号 > 用于显示示例求值的结果。（为求简洁，当结果显而易见或不重要时，将省略结果。）在排版过程中，示例会由所讨论形式系统对应的实现（此处为 arith）自动处理；显示的响应是实现的实际输出。

在示例中，传递给 succ、pred 和 iszero 的复合参数会用括号括起来，以提高可读性。术语的语法中未提及括号，因为它仅定义抽象语法。当然，在我们目前处理的这种极其简单的语言中，括号的有无差别不大；括号通常用于消除语法中的歧义，但此语法没有任何歧义——每个标记序列最多只能以一种方式解析为术语。我们将在第 5 章（第 52 页）重新讨论括号和抽象语法。

为使示例简洁，我们使用标准阿拉伯数字表示数字，这些数字在形式上表示为对 0 进行嵌套的 succ 应用。例如，succ(succ(succ(0))) 写作 3。

求值的结果是一种特别简单形式的术语：它们总是布尔常量或数字（对 0 应用零个或多个 succ 的嵌套）。这样的术语称为值，它们在我们对术语求值顺序的形式化中将发挥特殊作用。

请注意 succ true 和 if 0 then 0 else 0 这样的术语。我们稍后将详细讨论这类术语——确实，从某种意义上说，它们正是使这种小语言对我们的目的变得有趣的原因，因为它们是我们希望类型系统排除的那种无意义程序的示例。

1. 事实上，用于处理本章示例的实现（在本书网站上称为 arith）实际上要求对 succ、pred 和 iszero 的复合参数加上括号，即使在没有括号的情况下也可以无歧义地解析。这是为了与后续演算保持一致，后续演算对函数应用使用类似的语法。

### 3.2 语法

定义我们语言语法的等价方式有多种。我们在第 24 页的语法中已经见过一种。这个语法实际上只是下面归纳定义的一种紧凑记法：

#### 3.2.1 定义 [术语，归纳式]

术语集是满足以下条件的最小集合 T：

- 1. {true, false, 0} ∈ T;
- 2. 如果 t₁ ∈ T，则 {succ t₁, pred t₁, iszero t₁} ∈ T；
- 3. 如果 t₁ ∈ T、t₂ ∈ T 和 t₃ ∈ T，则 if t₁ then t₂ else t₃ ∈ T。

由于归纳定义在编程语言研究中无处不在，值得花点时间详细审视这一定义。第一条告诉我们三个属于 T 的简单表达式。第二条和第三条给出了规则，用于判断某些复合表达式是否属于 T。最后，“最小”一词告诉我们，T 除了这三条所要求的元素外，没有其他元素。

与第 24 页的语法一样，此定义未涉及用于标记复合子项的括号的使用。从形式上讲，实际情况是我们将 T 定义为一组树，而不是一组字符串。示例中括号的使用只是澄清我们在页面上书写的术语的线性形式与真实底层树形结构之间关系的一种方式。

对术语的同一归纳定义的另一种简写形式，采用了逻辑系统“自然演绎风格”展示中常用的二维推理规则格式：

### 3.2.2 定义 [术语，通过推理规则]

术语集由以下规则定义：

| true ∈ T | false ∈ T | 0 ∈ T |
|---|---|---|
| t₁ ∈ T / succ t₁ ∈ T | t₁ ∈ T / pred t₁ ∈ T | t₁ ∈ T / iszero t₁ ∈ T |
| t₁ ∈ T t₂ ∈ T t₃ ∈ T / if t₁ then t₂ else t₃ ∈ T | | |

这里的前三条规则重述了定义 3.2.1 的第一条；接下来的四条涵盖了子句 (2) 和 (3)。每条规则的读法是：“如果我们已确立线上列出的前提中的陈述，则可以推导出线下的结论。” T 是满足这些规则的最小集合这一事实通常（如本例所示）未明确说明。

有两个术语要点值得提及。首先，没有前提的规则（如上面的前三条）通常被称为公理。在本书中，推理规则一词被泛指用于包含公理和具有一个或多个前提的“适当规则”。公理通常不写横线，因为没有内容可以放在其上方。其次，要完全严谨地说，我们称之为“推理规则”的东西实际上是规则图式，因为它们的前提和结论可能包含元变量。从形式上讲，每个图式代表一组具体规则的无限集合，这些规则可以通过将每个元变量一致地替换为适当语法范畴中的所有短语来获得——即，在上述规则中，将每个 t 替换为每个可能的术语。

最后，这里给出了同一术语集的另一种定义，采用略有不同、更具“具体性”的风格，明确给出了生成 T 元素的过程。

### 3.2.3 定义 [术语，具体化]

对于每个自然数 i，定义集合 Si 如下：

```
S0 = ∅
Si+1 = {true, false, 0}
       ∪ {succ t1, pred t1, iszero t1 | t1 ∈ Si}
       ∪ {if t1 then t2 else t3 | t1, t2, t3 ∈ Si}.
```

最后，令

```
S = ⋃i Si.
```

S0 为空；S1 仅包含常量；S2 包含常量以及仅使用一个 succ、pred、iszero 或 if 从常量构建的短语；Si 包含这些短语以及所有可以在 Si 的短语上使用 succ、pred、iszero 和 if 构建的短语；以此类推。S 收集了以这种方式构建的所有短语——即，所有从仅常量开始，通过有限个算术和条件算符构建的短语。

### 3.2.4 练习 [**]*: S1 有多少个元素？

### 3.2.5 练习 [**]*: 证明集合 Si 是累积的——即，对于每个 i，都有 Si ⊆ Si+1。

我们所见的定义从不同方向刻画了同一术语集：定义 3.2.1 和 3.2.2 只是将该集合刻画为



### 3.2.6 命题：T = S。

证明：T 被定义为满足某些条件的最小集合。因此，只需证明 (a) S 满足这些条件，以及 (b) 任何满足这些条件的集合都将 S 作为其子集（即，S 是满足这些条件的最小集合）。

对于部分 (a)，我们必须检查定义 3.2.1 中的三个条件是否都对 S 成立。首先，由于 $S_1 = \{true, false, 0\}$，显然常量在 $S$ 中。其次，如果 $t_1 \in S$，那么（由于 $S = \bigcup S_i$）必存在某个 $i$ 使得 $t_1 \in S_i$。但随后，根据 $S_{i+1}$ 的定义，我们必有 $\text{succ } t_1 \in S_{i+1}$，因此 $\text{succ } t_1 \in S$；同样，我们可以看出 $\text{pred } t_1 \in S$ 且 $\text{iszero } t_1 \in S$。第三，如果 $t_1 \in S$、$t_2 \in S$ 和 $t_3 \in S$，那么 if $t_1$ then $t_2$ else $t_3 \in S$，通过类似的论证。

对于部分 (b)，假设某个集合 $S'$ 满足定义 3.2.1 中的三个条件。我们将通过对 $i$ 的完全归纳法论证，每个 $S_i \subseteq S'$，从而显然可得出 $S \subseteq S'$。

假设对于所有 $j < i$ 都有 $S_j \subseteq S'$；我们必须证明 $S_i \subseteq S'$。由于 $S_i$ 的定义有两类情况（$i = 0$ 和 $i > 0$），需要考虑两种情况。如果 $i = 0$，则 $S_i = \emptyset$；但 $\emptyset \subseteq S'$ 显然成立。否则，对于某个 $j$，有 $i = j + 1$。设 $t$ 为 $S_{j+1}$ 的某个元素。由于 $S_{j+1}$ 被定义为三个更小集合的并集，$t$ 必须来自其中一个集合；有三种可能性需要考虑：(1) 如果 $t$ 是常量，则根据条件 1，$t \in S'$。 (2) 如果 $t$ 具有形式 $\text{succ } t_1$、$\text{pred } t_1$ 或 $\text{iszero } t_1$，其中 $t_1 \in S_j$，那么，根据归纳假设，$t_1 \in S'$，因此，根据条件 (2)，$t \in S'$。 (3) 如果 $t$ 具有形式 if $t_1$ then $t_2$ else $t_3$，其中 $t_1, t_2, t_3 \in S_i$，那么同样，根据归纳假设，$t_1, t_2$ 和 $t_3$ 都在 $S'$ 中，并且根据条件 3，$t$ 也在其中。因此，我们已经证明每个 $S_i \subseteq S'$。根据 $S$ 作为所有 $S_i$ 并集的定义，这得出 $S \subseteq S'$，论证完成。

值得注意的是，此证明是对自然数进行完全归纳，而不是更常见的“基础情况 / 归纳步骤”形式。对于每个 $i$，我们假设所需的谓词对所有严格小于 $i$ 的数成立，并证明它对 $i$ 也成立。本质上，这里的每一步都是归纳步骤；$i = 0$ 的情况特别之处在于，较小的 $i$ 值集合（我们可以在此调用归纳假设）恰好为空。同样的评论将适用于本书中我们将看到的大多数归纳证明——特别是“结构归纳”证明。

### 3.3 对项的归纳

命题 3.2.6 中项集合 $\mathcal{T}$ 的显式刻画，为推理其元素提供了一个重要原则。如果 $t \in \mathcal{T}$，则关于 $t$ 必有以下三种情况之一成立：(1) $t$ 是常量，或 (2) $t$ 具有形式 $\text{succ } t_1$、$\text{pred } t_1$ 或 $\text{iszero } t_1$，其中 $t_1$ 为某个更小的项，或 (3) $t$ 具有形式 if $t_1$ then $t_2$ else $t_3$，其中 $t_1, t_2, t_3$ 为某些更小的项。我们可以以两种方式利用这一观察：我们可以对项集合上的函数给出归纳定义，也可以对项的性质给出归纳证明。例如，下面是一个将每个项 $t$ 映射到其中使用的常量集合的简单归纳定义。

### 3.3.1 定义：项 $t$ 中出现的常量集合，记作 $\text{Consts}(t)$，定义如下：

```
Consts(true) = {true}
Consts(false) = {false}
Consts(0) = {0}
Consts(succ $t_1$) = Consts($t_1$)
Consts(pred $t_1$) = Consts($t_1$)
Consts(iszero $t_1$) = Consts($t_1$)
Consts(if $t_1$ then $t_2$ else $t_3$) = Consts($t_1$) $\cup$ Consts($t_2$) $\cup$ Consts($t_3$)
```

可通过归纳定义计算的另一项性质是项的大小。

### 3.3.2 定义：项 $t$ 的大小，记作 $\text{size}(t)$，定义如下：

```
size(true) = 1
size(false) = 1
size(0) = 1
size(succ $t_1$) = size($t_1$) + 1
size(pred $t_1$) = size($t_1$) + 1
size(iszero $t_1$) = size($t_1$) + 1
size(if $t_1$ then $t_2$ else $t_3$) = size($t_1$) + size($t_2$) + size($t_3$) + 1
```

也就是说，$t$ 的大小是其抽象语法树中的节点数。同样，项 $t$ 的深度，记作 $\text{depth}(t)$，定义如下：

```
depth(true) = 1
depth(false) = 1
depth(0) = 1
depth(succ $t_1$) = depth($t_1$) + 1
depth(pred $t_1$) = depth($t_1$) + 1
depth(iszero $t_1$) = depth($t_1$) + 1
depth(if $t_1$ then $t_2$ else $t_3$) = max(depth($t_1$), depth($t_2$), depth($t_3$)) + 1
```

等价地，根据定义 3.2.3，$\text{depth}(t)$ 是使得 $t \in S_i$ 的最小 $i$。

下面是一个关于项中常量数量与其大小之间关系的简单事实的归纳证明。（当然，该性质本身完全显而易见。有趣的是归纳证明的形式，我们将在后续内容中多次看到这种形式）。

### 3.3.3 引理：项 $t$ 中不同常量的数量不大于 $t$ 的大小（即，$|\text{Consts}(t)| \leq \text{size}(t)$）。

证明：对 $t$ 的深度进行归纳。假设所需性质对所有比 $t$ 小的项成立，我们必须证明它对 $t$ 本身也成立。有三种情况需要考虑：

情况：$t$ 是常量

直接可得：$|\text{Consts}(t)| = |\{t\}| = 1 = \text{size}(t)$。

情况：$t = \text{succ } t_1$、$\text{pred } t_1$ 或 $\text{iszero } t_1$

根据归纳假设，$|\text{Consts}(t_1)| \leq \text{size}(t_1)$。我们现在按如下方式计算：$|\text{Consts}(t)| = |\text{Consts}(t_1)| \leq \text{size}(t_1) < \text{size}(t)$。

情况：$t = \text{if } t_1 \text{ then } t_2 \text{ else } t_3$

根据归纳假设，$|\text{Consts}(t_1)| \leq \text{size}(t_1)$，$|\text{Consts}(t_2)| \leq \text{size}(t_2)$，且 $|\text{Consts}(t_3)| \leq \text{size}(t_3)$。我们现在按如下方式计算：
$|\text{Consts}(t)| = |\text{Consts}(t_1) \cup \text{Consts}(t_2) \cup \text{Consts}(t_3)|$
$\leq |\text{Consts}(t_1)| + |\text{Consts}(t_2)| + |\text{Consts}(t_3)|$
$\leq \text{size}(t_1) + \text{size}(t_2) + \text{size}(t_3)$
$< \text{size}(t)$。

此证明的形式可以通过将其重述为一般推理原则来澄清。此外，我们还包含两个在项证明中常用的类似原则。

### 3.3.4 定理 [项归纳原则]：假设 $P$ 是项上的一个谓词。

- 对深度的归纳：
  如果，对于每个项 $s$，
  在给定所有满足 $\text{depth}(r) < \text{depth}(s)$ 的 $r$ 的 $P(r)$ 的情况下，
  我们可以证明 $P(s)$，
  那么 $P(s)$ 对所有 $s$ 成立。

- 对大小的归纳：
  如果，对于每个项 $s$，
  在给定所有满足 $\text{size}(r) < \text{size}(s)$ 的 $r$ 的 $P(r)$ 的情况下，
  我们可以证明 $P(s)$，
  那么 $P(s)$ 对所有 $s$ 成立。

- 结构归纳：
  如果，对于每个项 $s$，
  在给定 $s$ 的所有直接子项 $r$ 的 $P(r)$ 的情况下，
  我们可以证明 $P(s)$，
  那么 $P(s)$ 对所有 $s$ 成立。

证明：练习 (**)。

对项的深度或大小进行归纳，类似于对自然数的完全归纳（2.4.2）。普通结构归纳对应于普通自然数归纳原则（2.4.1），其中归纳步骤要求仅从假设 $P(n)$ 建立 $P(n + 1)$。

就像不同的自然数归纳风格一样，选择哪一种项归纳原则取决于哪一种能为手头的证明带来更简单的结构——从形式上讲，它们可以相互推导。对于简单的证明，无论我们是按大小、深度还是结构进行归纳，通常都没什么区别。作为一种风格，通常的做法是尽可能使用结构归纳，因为它直接作用于项，避免了通过数字的绕道。

大多数基于项的归纳证明都有类似的结构。在归纳的每一步中，我们得到一个项 $t$，需要证明某个性质 $P$，假设 $P$ 对所有子项（或所有更小的项）成立。我们通过分别考虑 $t$ 可能具有的每种形式（true、false、条件式、0 等）来做到这一点，在每种情况下论证 $P$ 必须对任何这种形式的 $t$ 成立。由于这种结构中从一个归纳证明到另一个有所不同的只有各个案例论证的细节，因此通常的做法是省略不变的部分，并按如下方式编写证明。





证明：对 t 进行归纳。

- 情况：t = true
  ... 证明 P(true) ...

- 情况：t = false
  ... 证明 P(false) ...

- 情况：t = if t1 then t2 else t3
  ... 证明 P(if t1 then t2 else t3)，使用 P(t1)、P(t2) 和 P(t3) ...

（其他语法形式亦然。）

对于许多归纳论证（包括 3.3.3 的证明），甚至写出这么多细节都不太值得：在基础情形（对于没有子项的项 t）中，P(t) 是显而易见的，而在归纳情形中，P(t) 是通过将归纳假设应用于 t 的子项并以某种完全显而易见的方式组合结果来得到的。实际上，读者直接在脑海中重新生成证明（在检查语法的同时牢记归纳假设）比核对写出来的论证更容易。在这种情况下，仅仅写出“通过对 t 进行归纳”就构成了一种完全可接受的证明。

### 3.4 语义风格

在严格制定了我们语言的语法之后，我们接下来需要一个同样精确的定义，说明术语是如何求值的——即语言的语义。形式化语义有三种基本方法：

- 1. 操作语义通过为编程语言定义一个简单的抽象机器来指定其行为。这台机器之所以说是“抽象”的，是因为它使用语言的术语作为其机器码，而不是某些低级微处理器指令集。对于简单语言，机器的状态就是一个术语，机器的行为由一个转换函数定义，该函数对于每个状态，要么通过对术语执行一步化简来给出下一个状态，要么声明机器已停止。术语 t 的意义可以被视为机器从 t 作为初始状态启动时所达到的最终状态。²

为单一语言提供两种或多种不同的操作语义有时很有用——有些更抽象，机器状态看起来与程序员编写的术语相似，另一些则更接近实际解释器或编译器为该语言操作的结构。证明这些不同机器在执行同一程序时的行为在某种合适的意义上相符，就等同于证明该语言实现的正确性。

- 2. 指称语义采用更抽象的意义观点；术语的意义不再仅仅是机器状态序列，而是被视为某个数学对象，例如数字或函数。为语言赋予指称语义包括找到一组语义域，然后定义一个将术语映射到这些域中元素的解释函数。为建模各种语言特性而寻找合适的语义域，催生了一个被称为域理论的丰富而优雅的研究领域。

指称语义的一个主要优点是，它抽象化了求值的琐碎细节，突出了语言的基本概念。此外，所选语义域集合的属性可以用来推导关于程序行为的强大定律——例如，证明两个程序具有完全相同的行为，或程序的行为满足某个规范。最后，从所选语义域集合的属性来看，通常可以立即看出，语言中各种（可取或不可取的）事情是不可能的。

- 3. 公理语义对这些定律采取更直接的方法：公理方法不先定义程序的行为（通过给出某种操作语义或指称语义），然后再从该定义推导定律，而是将定律本身作为语言的定义。术语的意义就是关于它可以证明的内容。

公理方法的美妙之处在于，它们将注意力集中在关于程序推理的过程上。正是这种思路，为计算机科学带来了不变量等强大的思想。

在 20 世纪 60 年代和 70 年代，操作语义通常被认为不如其他两种风格——它适用于对语言特性进行快速而粗糙的定义，但不优雅且在数学上较为薄弱。但在 20 世纪 80 年代，更抽象的方法开始遇到越来越棘手的技术问题，而操作方法的简洁性和灵活性相比之下变得

3. 指称语义的噩梦最终被证明是非确定性和并发的处理；而对于公理语义，则是过程。

![](img/98337557cb307c5c7d8819675d41a501_57_0.png)

相比之下显得越来越有吸引力——尤其是在该领域一些研究人员的新进展背景下，起始于 Plotkin 的结构化操作语义（1981）、Kahn 的自然语义（1987）以及 Milner 关于 CCS 的工作（1980、1989；1999），这些工作引入了更优雅的形式主义，并展示了在指称语义背景下开发的许多强大数学技术如何转移到操作环境中。操作语义已成为一个独立的活跃研究领域，并且通常是定义编程语言和研究其属性的首选方法。本书专门使用它。

### 3.5 求值

暂且不谈数字，让我们先从布尔表达式的操作语义开始。图 3-1 总结了定义。我们现在详细考察其各个部分。

图 3-1 的左栏是一个定义两组表达式的语法。第一组只是（为方便起见）对术语语法的重复。第二组定义了一个术语子集，称为值，它们是求值的可能最终结果。在这里，值只是常量 true 和 false。元变量 v 在全书中用于表示值。

图 3-1 的右栏定义了术语上的求值关系⁴，写作

4. 有些专家更倾向于使用归约一词来表示这种关系，而将求值保留用于练习 3.5.17 中描述的“大步”变体，该变体将术语直接映射到其最终值。

t —> t' 并读作“t 在一步内求值为 t'”。其直觉是，如果 t 是给定时刻抽象机器的状态，那么机器可以进行一步计算并将其状态更改为 t'。该关系由三条推理规则定义（或者，如果你愿意，两条公理和一条规则，因为前两条没有前提）。

第一条规则 E-IFTRUE 表示，如果被求值的术语是一个条件表达式，其守卫字面上是常量 true，那么机器可以丢弃条件表达式，并将 then 部分 t2 作为机器的新状态（即下一个要求值的术语）。同样，E-IFFALSE 表示，一个守卫字面上是 false 的条件表达式在一步内求值为其 else 分支 t3。这些规则名称中的 E- 提醒我们，它们属于求值关系；其他关系的规则将有不同的前缀。

第三条求值规则 E-IF 更有趣。它表示，如果守卫 t1 求值为 t1'，那么整个条件表达式 if t1 then t2 else t3 求值为 if t1' then t2 else t3。就抽象机器而言，处于状态 if t1 then t2 else t3 的机器可以转移到状态 if t1' then t2 else t3，前提是另一个状态仅为 t1 的机器可以转移到状态 t1'。

这些规则未说明的内容与其说明的内容同样重要。常量 true 和 false 不会求值为任何东西，因为它们没有出现在任何规则的左侧。此外，没有规则允许在求值 if 本身之前求值 if 的 then 或 else 子表达式：例如，术语

```
if true then (if false then false else false) else true
```

它不会求值为 if true then false else true。我们唯一的选择是先使用 E-IF 求值外层条件表达式。规则之间这种相互作用确定了条件表达式的一种特定求值策略，对应于常见编程语言中熟悉的求值顺序：要对条件表达式求值，必须先求值其守卫；如果守卫本身是一个条件表达式，则必须先求值其守卫；以此类推。E-IFTRUE 和 E-IFFALSE 规则告诉我们，当到达此过程的末尾并发现自己面对一个守卫已完全求值的条件表达式时该怎么做。从某种意义上说，E-IFTRUE 和 E-IFFALSE 完成了求值的真正工作，而 E-IF 帮助确定工作在哪里进行。规则的不同性质有时通过将 E-IFTRUE 和 E-IFFALSE 称为计算规则、将 E-IF 称为一致性规则来强调。

为了对这些直觉更精确一些，我们可以正式定义求值关系如下。





#### 3.5.1 定义：推理规则的一个实例是通过在规则的结论和所有前提（如果有的话）中一致地将每个元变量替换为相同的术语来获得的。

For example，

```
if true then true else (if false then false else false) → true
```

is an instance of E-IFTRUE, where both occurrences of t2 have been replaced by true and t3 has been replaced by if false then false else false.

例如，

```
if true then true else (if false then false else false) → true
```

是 E-IFTRUE 的一个实例，其中 t2 的两个出现都已被替换为 true，t3 已被替换为 if false then false else false。

### 3.5.2 定义：如果对于规则的每个实例，要么结论在关系中，要么前提之一不在关系中，则该关系满足该规则。

### 3.5.3 定义：一步求值关系——是术语上满足图 3-1 中三条规则的最小二元关系。当对 (t, t') 在求值关系中时，我们说“求值语句（或判断）t → t' 是可推导的。”

The force of the word “smallest” here is that a statement t → t' is derivable iff it is justified by the rules: either it is an instance of one of the axioms E-IFTRUE and E-IFALSE, or else it is the conclusion of an instance of rule E-IF whose premise is derivable. The derivability of a given statement can be justified by exhibiting a derivation tree whose leaves are labeled with instances of E-IFTRUE or E-IFALSE and whose internal nodes are labeled with instances of E-IF. For example, if we abbreviate

```
s def = if false then true else false
t def = if s then true else true
u def = if false then true else true
```

to avoid running off the edge of the page, then the derivability of the statement

```
if t then false else false → if u then false else false
```

is witnessed by the following derivation tree:

```
      s → false   E-IFTRUE
      ------------   E-IF
      t → u
----------------------------------- E-IF
if t then false else false → if u then false else false
```

Calling this structure a tree may seem a bit strange, since it doesn't contain any branches. Indeed, the derivation trees witnessing evaluation statements will always have this slender form: since no evaluation rule has more than one premise, there is no way to construct a branching derivation tree. The terminology will make more sense when we consider derivations for other inductively defined relations, such as typing, where some of the rules do have multiple premises.

这里“最小”一词的含义在于，语句 t → t' 可推导当且仅当它由规则所证明：要么它是公理 E-IFTRUE 和 E-IFALSE 之一的一个实例，要么它是规则 E-IF 的一个实例的结论，且该实例的前提可推导。给定语句的可推导性可以通过展示一个推导树来证明，该树的叶子标记为 E-IFTRUE 或 E-IFALSE 的实例，内部节点标记为 E-IF 的实例。例如，如果我们缩写

```
s def = if false then true else false
t def = if s then true else true
u def = if false then true else true
```

以避免超出页面边缘，那么语句

```
if t then false else false → if u then false else false
```

的可推导性由以下推导树证明：

```
      s → false   E-IFTRUE
      ------------   E-IF
      t → u
----------------------------------- E-IF
if t then false else false → if u then false else false
```

将此结构称为树可能有点奇怪，因为它不包含任何分支。确实，证明求值语句的推导树将始终具有这种纤细的形式：由于没有求值规则有多个前提，无法构造分支推导树。当我们考虑其他归纳定义关系（如类型）的推导时，该术语将更有意义，因为其中一些规则确实有多个前提。

The fact that an evaluation statement t --> t' is derivable iff there is a derivation tree with t --> t' as the label at its root is often useful when reasoning about properties of the evaluation relation. In particular, it leads directly to a proof technique called induction on derivations. The proof of the following theorem illustrates this technique.

求值语句 t --> t' 可推导当且仅当存在一个以 t --> t' 作为根标记的推导树，这一事实在推理求值关系的属性时通常很有用。特别是，它直接导出一种称为推导归纳的证明技术。以下定理的证明说明了这种技术。

### 3.5.4 定理 [一步求值的确定性]：If t --> t' and t --> t'', then t' = t''.

Proof: By induction on a derivation of t --> t'. At each step of the induction we assume the desired result for all smaller derivations, and proceed by a case analysis of the evaluation rule used at the root of the derivation. (Notice that the induction here is not on the length of an evaluation sequence: we are looking just at a single step of evaluation. We could just as well say that we are performing induction on the structure of t, since the structure of an "evaluation derivation" directly follows the structure of the term being reduced. Alternatively, we could just as well perform the induction on the derivation of t --> t' instead.)

证明：对 t --> t' 的推导进行归纳。在归纳的每一步中，我们假设所有较小推导的期望结果，并对推导根处使用的求值规则进行情况分析。（请注意，这里的归纳不是针对求值序列的长度：我们只考虑单步求值。我们也可以说我们正在对 t 的结构进行归纳，因为“求值推导”的结构直接遵循被约简项的结构。或者，我们也可以对 t --> t' 的推导进行归纳。）

If the last rule used in the derivation of t --> t' is E-IF-TRUE, then we know that t has the form if t1 then t2 else t3, where t1 = true. But now it is obvious that the last rule in the derivation of t --> t'' cannot be E-IFALSE, since we cannot have both t1 = true and t1 = false. Moreover, the last rule in the second derivation cannot be E-IF either, since the premise of this rule demands that t1 --> t1' for some t1', but we have already observed that true does not evaluate to anything. So the last rule in the second derivation can only be E-IF-TRUE, and it immediately follows that t' = t''.

如果 t --> t' 推导中使用的最后一条规则是 E-IF-TRUE，那么我们知道 t 的形式为 if t1 then t2 else t3，其中 t1 = true。但现在很明显，t --> t'' 推导中的最后一条规则不能是 E-IFALSE，因为我们不能同时有 t1 = true 和 t1 = false。此外，第二个推导中的最后一条规则也不能是 E-IF，因为该规则的前提要求存在某个 t1' 使得 t1 --> t1'，但我们已经观察到 true 不求值为任何东西。因此，第二个推导中的最后一条规则只能是 E-IF-TRUE，并且立即可得 t' = t''。

Similarly, if the last rule used in the derivation of t --> t' is E-IF-FALSE, then the last rule in the derivation of t --> t'' must be the same and the result is immediate.

类似地，如果 t --> t' 推导中使用的最后一条规则是 E-IF-FALSE，那么 t --> t'' 推导中的最后一条规则必须相同，结果立即成立。

Finally, if the last rule used in the derivation of t --> t' is E-IF, then the form of this rule tells us that t has the form if t1 then t2 else t3, where t1 --> t1' for some t1'. By the same reasoning as above, the last rule in the derivation of t --> t'' can only be E-IF, which tells us that t has the form if t1 then t2 else t3 (which we already know) and that t1 --> t1'' for some t1''. But now the induction hypothesis applies (since the derivations of t1 --> t1' and t1 --> t1'' are subderivations of the original derivations of t --> t' and t --> t'), yielding t1' = t1''. This tells us that t' = if t1 then t2 else t3 = if t1' then t2 else t3 = t', as required.

最后，如果 t --> t' 推导中使用的最后一条规则是 E-IF，那么该规则的形式告诉我们 t 的形式为 if t1 then t2 else t3，其中存在某个 t1' 使得 t1 --> t1'。根据与上述相同的推理，t --> t'' 推导中的最后一条规则只能是 E-IF，它告诉我们 t 的形式为 if t1 then t2 else t3（我们已经知道）并且存在某个 t1'' 使得 t1 --> t1''。但现在归纳假设适用（因为 t1 --> t1' 和 t1 --> t1'' 的推导是原始推导 t --> t' 和 t --> t'' 的子推导），得出 t1' = t1''。这告诉我们 t' = if t1 then t2 else t3 = if t1' then t2 else t3 = t'，正如所要求的。

### 3.5.5 练习 [*]：Spell out the induction principle used in the preceding proof, in the style of Theorem 3.3.4.

### 3.5.5 练习 [*]：以定理 3.3.4 的风格，阐明前一证明中使用的归纳原理。

Our one-step evaluation relation shows how an abstract machine moves from one state to the next while evaluating a given term. But as programmers we are just as interested in the final results of evaluation--i.e., in states from which the machine cannot take a step.

我们的一步求值关系展示了抽象机在求值给定项时如何从一个状态移动到下一个状态。但作为程序员，我们同样关心求值的最终结果——即机器无法再进一步求值的状态。

### 3.5.6 定义：A term t is in normal form if no evaluation rule applies to it--i.e., if there is no t' such that t --> t'. (We sometimes say "t is a normal form" as shorthand for "t is a term in normal form".)

### 3.5.6 定义：如果没有求值规则适用于项 t，则称 t 为正规形式——即，不存在 t' 使得 t --> t'。（我们有时说“t 是一个正规形式”，作为“t 是一个正规形式的项”的简写。）

We have already observed that true and false are normal forms in the present system (since all the evaluation rules have left-hand sides whose outermost constructor is an if, there is obviously no way to instantiate any of the rules so that its left-hand side becomes true or false). We can rephrase this observation in more general terms as a fact about values:

我们已经观察到，在当前系统中，true 和 false 是正规形式（因为所有求值规则的左侧外部构造器都是 if，显然无法实例化任何规则使其左侧变为 true 或 false）。我们可以用更一般的术语将这一观察重新表述为关于值的事实：

### 3.5.7 定理：Every value is in normal form.

### 3.5.7 定理：每个值都是正规形式。

When we enrich the system with arithmetic expressions (and, in later chapters, other constructs), we will always arrange that Theorem 3.5.7 remains valid: being in normal form is part of what it is to be a value (i.e., a fully evaluated result), and any language definition in which this is not the case is simply broken.

当我们用算术表达式（以及后续章节中的其他构造）丰富系统时，我们将始终确保定理 3.5.7 保持有效：处于正规形式是成为值（即完全求值的结果）的一部分，任何不满足此条件的语言定义都是有缺陷的。

In the present system, the converse of Theorem 3.5.7 is also true: every normal form is a value. This will not be the case in general; in fact, normal forms that are not values play a critical role in our analysis of run-time errors, as we shall see when we get to arithmetic expressions later in this section.

在当前系统中，定理 3.5.7 的逆命题也成立：每个正规形式都是一个值。一般情况下并非如此；事实上，不是值的正规形式在我们对运行时错误的分析中起着关键作用，正如我们在本节后面讨论算术表达式时将看到的那样。

### 3.5.8 定理：If t is in normal form, then t is a value.

### 3.5.8 定理：如果 t 是正规形式，则 t 是一个值。

Proof: Suppose that t is not a value. It is easy to show, by structural induction on t, that t is not a normal form.

证明：假设 t 不是一个值。通过对 t 进行结构归纳，很容易证明 t 不是正规形式。

Since t is not a value, it must have the form if t1 then t2 else t3 for some t1, t2, and t3. Consider the possible forms of t1.

由于 t 不是一个值，它必须具有 if t1 then t2 else t3 的形式，其中 t1、t2 和 t3 为某些项。考虑 t1 的可能形式。

If t1 = true, then clearly t is not a normal form, since it matches the left-hand side of E-IFTRUE. Similarly if t1 = false.

如果 t1 = true，那么显然 t 不是正规形式，因为它匹配 E-IFTRUE 的左侧。如果 t1 = false 也是类似。

If t1 is neither true nor false, then it is not a value. The induction hypothesis then applies, telling us that t1 is not a normal form--that is, that there is some t1' such that t1 --> t1'. But this means we can use E-IF to derive t --> if t1' then t2 else t3, so t is not a normal form either.

如果 t1 既不是 true 也不是 false，那么它不是一个值。归纳假设随后适用，告诉我们 t1 不是正规形式——即，存在某个 t1' 使得 t1 --> t1'。但这意味着我们可以使用 E-IF 推导出 t --> if t1' then t2 else t3，因此 t 也不是正规形式。

It is sometimes convenient to be able to view many steps of evaluation as one big state transition. We do this by defining a multi-step evaluation relation that relates a term to all of the terms that can be derived from it by zero or more single steps of evaluation.

有时将多步求值视为一个大的状态转换很方便。我们通过定义多步求值关系来实现这一点，该关系将一个项与通过零步或多步单步求值可从中推导出的所有项相关联。

### 3.5.9 定义：The multi-step evaluation relation ---* is the reflexive, transitive closure of one-step evaluation. That is, it is the smallest relation such that (1) if t --> t' then t ---* t', (2) t ---* t for all t, and (3) if t ---* t' and t' ---* t'', then t ---* t''.

### 3.5.9 定义：多步求值关系 ---* 是一步求值的自反传递闭包。也就是说，它是满足以下条件的最小关系：(1) 如果 t --> t'，则 t ---* t'，(2) 对于所有 t，t ---* t，(3) 如果 t ---* t' 且 t' ---* t''，则 t ---* t''。

### 3.5.10 练习 [*]：Rephrase Definition 3.5.9 as a set of inference rules.

### 3.5.10 练习 [*]：将定义 3.5.9 重新表述为一组推理规则。

Having an explicit notation for multi-step evaluation makes it easy to state facts like the following:

拥有多步求值的显式表示法，使得陈述如下事实变得容易：

### 3.5.11 定理 [正规形式的唯一性]：If t -->* u and t -->* u', where u and u' are both normal forms, then u = u'.

### 3.5.11 定理 [正规形式的唯一性]：如果 t -->* u 和 t -->* u'，其中 u 和 u' 都是正规形式，则 u = u'。

Proof: Corollary of the determinacy of single-step evaluation (3.5.4).

证明：单步求值的确定性（3.5.4）的推论。

The last property of evaluation that we consider before turning our attention to arithmetic expressions is the fact that every term can be evaluated to a value. Clearly, this is another property that need not hold in richer languages with features like recursive function definitions. Even in situations where it does hold, its proof is generally much more subtle than the one we are about to see. In Chapter 12 we will return to this point, showing how a type system can be used as the backbone of a termination proof for certain languages.

在将注意力转向算术表达式之前，我们考虑的求值的最后一个属性是：每个项都可以求值为一个值。显然，这是另一个不一定在具有递归函数定义等特性的更丰富语言中成立的属性。即使在它成立的情况下，其证明也通常比我们即将看到的证明要微妙得多。在第 12 章中，我们将回到这一点，展示如何将类型系统作为某些语言终止证明的骨干。

Most termination proofs in computer science have the same basic form. First, we choose some well-founded set S and give a function f mapping "machine states" (here, terms) into S. Next, we show that, whenever a machine state t can take a step to another state t', we have f(t') < f(t). We now observe that an infinite sequence of evaluation steps beginning from t can be mapped, via f, into an infinite decreasing chain of elements of S. Since S is well founded, there can be no such infinite decreasing chain, and hence no infinite evaluation sequence. The function f is often called a termination measure for the evaluation relation.

计算机科学中的大多数终止证明都有相同的基本形式。首先，我们选择某个良基集 S 并给出一个将“机器状态”（这里为项）映射到 S 的函数 f。接下来，我们表明，每当机器状态 t 可以进一步求值到另一个状态 t' 时，就有 f(t') < f(t)。我们现在观察到，从 t 开始的无限求值步骤序列可以通过 f 映射到 S 元素的无限递减链。由于 S 是良基的，不存在这样的无限递减链，因此也不存在无限求值序列。函数 f 通常被称为求值关系的终止度量。

### 3.5.12 定理 [求值的终止性]：For every term t there is some normal form t' such that t -->* t'.

### 3.5.12 定理 [求值的终止性]：对于每个项 t，存在某个正规形式 t' 使得 t -->* t'。

Proof: Just observe that each evaluation step reduces the size of the term and that size is a termination measure because the usual order on the natural numbers is well founded.

证明：只需观察到每个求值步骤都减小项的大小，而大小是一个终止度量，因为自然数上的通常序是良基的。





### 3.5.13 练习 [推荐, **]

- 1. 假设我们添加一条新规则

```
if true then t2 else t3 -> t3 (E-FUNNY1)
```

到图 3-1 中的规则。上述定理（3.5.4、3.5.7、3.5.8、3.5.11 和 3.5.12）中哪些仍然有效？

- 2. 假设我们改为添加此规则：

```
t2 -> t2
-------
if t1 then t2 else t3 -> if t1 then t2 else t3 (E-FUNNY2)
```

现在上述定理中哪些仍然有效？是否有任何证明需要更改？

我们的下一项工作是将求值定义扩展到算术表达式。图 3-2 总结了定义的新部分。（3-2 右上角的符号提示我们，应将此图视为 3-1 的扩展，而非独立的语言。）

同样，术语的定义只是我们在 §3.1 中看到的语法的重复。值的定义稍微有趣一些，因为它需要引入数值的新语法类别。直觉是，求算术表达式的最终结果可以是一个数字，其中数字要么是 0，要么是一个数字的后继（但不是任意值的后继：我们会想说 succ(true) 是错误，而不是值）。

图 3-2 右侧列中的求值规则遵循与图 3-1 中相同的模式。有四条计算规则（E-PREDZERO、E-PREDSUCC、E-ISZEROZERO 和 E-ISZEROSUCC），展示了 pred 和 iszero 运算符应用于数字时的行为，以及三条一致性规则（E-SUCC、E-PRED 和 E-ISZERO），它们将求值引导至复合术语的“第一个”子项。

严格来说，我们现在应该重复定义 3.5.3（“算术表达式上的一步求值关系是满足图 3-1 和 3-2 中所有规则实例的最小关系”）。为了避免在这种样板代码上浪费空间，常见的做法是将推理规则本身视为关系的定义，将“包含所有实例的最小关系...”视为已理解。

数值（nv）的语法类别在这些规则中起着重要作用。例如，在 E-PREDSUCC 中，左侧为 pred (succ nv)（而不是 pred (succ t1) 等）这一事实意味着，此规则不能用于将 pred (succ (pred 0)) 求值为 pred 0，因为这

新语法形式

t ::= ... | 0 | succ t | pred t | iszero t
    术语：常量零、后继、前驱、零测试

v ::= ... | nv
    值：数值

nv ::= 0 | succ nv
    数值：零值、后继值

新求值规则

t₁ → t₁'
succ t₁ → succ t₁' (E-Succ)

pred 0 → 0 (E-PredZero)

pred (succ nv₁) → nv₁ (E-PredSucc)

t₁ → t₁'
pred t₁ → pred t₁' (E-Pred)

iszero 0 → true (E-IsZeroZero)

iszero (succ nv₁) → false (E-IsZeroSucc)

t₁ → t₁'
iszero t₁ → iszero t₁' (E-IsZero)

# 图 3-2：算术表达式（NB）

这将需要将元变量 nv 实例化为 pred 0，而 pred 0 不是数值。相反，术语 pred (succ (pred 0)) 求值的唯一下一步具有以下推导树：

```
pred 0 → 0       E-PREDZERO
-----------------------------
succ (pred 0) → succ 0   E-SUCC
--------------------------------
pred (succ (pred 0)) → pred (succ 0)   E-PRED
```

### 3.5.14 练习 [**]*: 证明定理 3.5.4 对算术表达式上的求值关系也有效：如果 t → t' 且 t → t''，则 t' = t''。□

形式化语言的操作语义迫使我们指定所有术语的行为，包括在本例中 pred 0 和 succ false 等术语。根据图 3-2 中的规则，0 的前驱被定义为 0。另一方面，false 的后继未被定义为求值为任何东西（即，它是规范形式）。我们称这样的术语为卡住（stuck）。

### 3.5.15 定义：如果闭合术语处于规范形式但不是值，则称其为卡住（stuck）。□

“卡住（stuckness）”为我们的简单机器提供了一个简单的*运行时错误*概念。直观地说，它描述了操作语义不知道该怎么办的情况，因为程序已进入“无意义”状态。在语言的更具体实现中，这些状态可能对应各种机器故障：段错误、执行非法指令等。在此，我们将所有这些不良行为归结为单一概念“卡住状态”。

### 3.5.16 练习 [推荐, ***]: 形式化抽象机器无意义状态的另一种方法是引入一个名为 *wrong* 的新术语，并通过规则扩展操作语义，在当前语义卡住的所有情况下显式生成 wrong。为此，我们引入两个新的语法类别

```
badnat ::= wrong
           true
           false
badbool ::= wrong
          nv
non-numeric normal forms: run-time error constant true constant false non-boolean normal forms: run-time error numeric value
```

并通过以下规则扩展求值关系：

```
if badbool then t1 else t2 → wrong (E-IF-WRONG)
succ badnat → wrong (E-SUCC-WRONG)
pred badnat → wrong (E-PRED-WRONG)
iszero badnat → wrong (E-ISZERO-WRONG)
```

证明这两种运行时错误处理方式一致，方法是（1）找到一种精确的方式来表述“两种处理方式一致”的直觉，（2）证明它。在证明编程语言相关事项时，情况常常如此，棘手的部分是制定要证明的精确陈述——证明本身应该是简单的。

### 3.5.17 练习 [推荐, ***]: 两种操作语义风格常被使用。本书中使用的一种称为*小步*风格，因为求值关系的定义展示了如何使用单个计算步骤逐步重写术语，直到最终变成一个值。在此基础上，我们定义了一个多步求值关系，使我们能够讨论术语（经过多步）求值为值。另一种风格，

称为大步语义（或有时称为自然语义），直接表述“此术语求值为该最终值”的概念，写作 t ⇓ v。我们布尔和算术表达式语言的大步求值规则如下：

v ⇓ v (B-VALUE)
t1 ⇓ true t2 ⇓ v2
if t1 then t2 else t3 ⇓ v2 (B-IFTRUE)
t1 ⇓ false t3 ⇓ v3
if t1 then t2 else t3 ⇓ v3 (B-IFALSE)
t1 ⇓ nv1
succ t1 ⇓ succ nv1 (B-SUCC)
t1 ⇓ 0
pred t1 ⇓ 0 (B-PREDZERO)
t1 ⇓ succ nv1
pred t1 ⇓ nv1 (B-PREDSUCC)
t1 ⇓ 0
iszero t1 ⇓ true (B-ISZEROZERO)
t1 ⇓ succ nv1
iszero t1 ⇓ false (B-ISZEROSUCC)

证明该语言的小步语义和大步语义一致，即 t →* v 当且仅当 t ⇓ v。

### 3.5.18 练习 [**]: 假设我们想要更改语言的求值策略，使得 if 表达式的 then 和 else 分支（按此顺序）在求值守卫之前求值。展示求值规则需要如何更改以实现此效果。

### 3.6 注释

抽象语法和具体语法、解析等概念在几十本编译器教科书中有所解释。归纳定义、推理规则系统和归纳证明由 Winskel (1993) 和 Hennessy (1990) 更详细地介绍。

此处使用的操作语义风格可追溯至 Plotkin (1981) 的一份技术报告。大步风格（练习 3.5.17）由 Kahn (1987) 开发。有关更详细的发展，请参见 Aestisiano (1991) 和 Hennessy (1990)。

结构归纳由 Burstall (1969) 引入到计算机科学中。

> Q: 为什么要费心证明编程语言的相关内容？如果定义正确，它们几乎总是乏味的。
> A: 定义几乎总是错误的。
> —匿名

## 4 算术表达式的 ML 实现

当前一章中形式定义背后的直觉通过与具体实现的连接而“落地”时，使用此类形式定义通常会更容易。我们在此描述我们布尔和算术表达式语言实现的关键组件。（那些不打算使用稍后描述的类型检查器实现的读者可以跳过本章以及所有标题中包含“ML 实现”的后续章节。）

此处呈现的代码（以及全书实现章节中的代码）是用 ML 家族（Gordon, Milner, and Wadsworth, 1979）中的一种流行语言编写的，称为 Objective Caml，或简称 OCaml（Leroy, 2000; Cousineau and Mauny, 1998）。仅使用了完整 OCaml 语言的一个小子集；将此处的示例翻译成大多数其他语言应该很容易。最重要的要求是自动存储管理（垃圾回收）以及通过对结构化数据类型进行模式匹配来定义递归函数的便捷设施。其他函数式语言，如 Standard ML（Milner, Tofte, Harper, and MacQueen, 1997）、Haskell（Hudak et al., 1992; Thompson, 1999）和 Scheme（Kelsey, Clinger, and Rees, 1998; Dybvig, 1996）（带有一些模式匹配扩展）也是不错的选择。具有垃圾回收但没有模式匹配的语言，如 Java（Arnold and Gosling, 1996）和纯 Scheme，对于我们要进行的编程类型来说有些沉重。既没有垃圾回收也没有模式匹配的语言，如 C（Kernighan and Ritchie, 1988），则更不合适。¹

本章的代码可以在 Web 仓库 http://www.cis.upenn.edu/~bcpierce/tap/ 的 arith 实现中找到，并附有下载和构建实现的说明。

1. 当然，对语言的偏好各不相同，优秀的程序员可以使用手头的任何工具来完成工作；你可以自由选择偏好的语言。但请注意：为类型检查器所需的符号处理等任务进行手动存储管理（尤其是）是一项乏味且容易出错的工作。





### 4.1 语法

我们的首要任务是定义表示术语的OCaml值类型。OCaml的数据类型定义机制使这变得容易：以下声明是第24页语法的直接转写。

```
type term =
| TmTrue of info
| TmFalse of info
| TmIf of info * term * term * term
| TmZero of info
| TmSucc of info * term
| TmPred of info * term
| TmIsZero of info * term
```

构造函数TmTrue到TmIsZero命名类型term的抽象语法树中不同种类的节点；每个of后面的类型指定将附加到该类型节点的子树数量。

每个抽象语法树节点都带有一个info类型的值作为注解，描述节点的来源位置（即源文件中的哪个字符位置）。当解析器扫描输入文件时会创建这些信息，打印函数会使用这些信息向用户指示错误发生的位置。为了理解求值、类型检查等基本算法，这些信息完全可以省略；这里包含它们只是为了让希望亲自尝试这些实现的读者能看到与书中讨论完全相同的代码形式。

```
let rec isnumericval t = match t with
| TmZero(_) -> true
| TmSucc(_,t1) -> isnumericval t1
| _ -> false
```

这是OCaml中通过模式匹配进行递归定义的典型示例：isnumericval被定义为一个函数，当应用于TmZero时返回true；当应用于带有子树t1的TmSucc时，会递归调用自身来检查t1是否为数值；当应用于任何其他术语时返回false。某些模式中的下划线是“不关心”条目，匹配该点术语中的任何内容；它们在前两个子句中用于忽略info注解，在最后一个子句中用于匹配任何术语。rec关键字告诉编译器这是一个递归函数定义——即，其函体中对isnumericval的引用指向当前正在定义的函数，而不是同名的早期绑定。

请注意，上述定义中的ML代码在排版过程中以一些小方式进行了“美化”，既为了易于阅读，也为了与lambda演算示例保持一致。例如，我们使用真正的箭头符号（–>）而不是两字符序列->。这些美化的完整列表可以在本书的网站上找到。

```
let rec isval t = match t with
  TmTrue(_)      -> true
| TmFalse(_)     -> true
| t when isnumericval t -> true
| _              -> false
```

第三个子句是一个“条件模式”；它匹配任何术语t，但前提是布尔表达式isnumericval t的结果为true。

### 4.2 求值

求值关系的实现紧密遵循图3-1和图3-2中的单步求值规则。如我们所见，这些规则定义了一个偏函数，当应用于尚未成为值的术语时，会产生该术语的下一步求值结果。当应用于一个值时，求值函数不会产生任何结果。为了将求值规则翻译成OCaml，我们需要决定如何处理这种情况。一种直接的方法是编写单步求值函数eval1，使其在没有任何求值规则适用于给定术语时抛出异常。（另一种可能性是让单步求值器返回一个term option，指示是否成功，如果成功，则给出结果术语；这也可以正常工作，但需要多一些簿记工作。）我们首先定义当没有求值规则适用时要抛出的异常：

```
exception NoRuleApplies
```

现在我们可以编写单步求值器本身了。

```
let rec eval t = match t with
  TmIf(_,TmTrue(_),t2,t3) ->
    t2
  | TmIf(_,TmFalse(_),t2,t3) ->
    t3
  | TmIf(fi,t1,t2,t3) ->
    let t1' = eval1 t1 in
    TmIf(fi, t1', t2, t3)
  | TmSucc(fi, t1) ->
    let t1' = eval1 t1 in
    TmSucc(fi, t1')
  | TmPred(_, TmZero(_)) ->
    TmZero(dummyinfo)
  | TmPred(_, TmSucc(_, nv1)) when (isnumericval nv1) ->
    nv1
  | TmPred(fi, t1) ->
    let t1' = eval1 t1 in
    TmPred(fi, t1')
  | TmIsZero(_, TmZero(_)) ->
    TmTrue(dummyinfo)
  | TmIsZero(_, TmSucc(_, nv1)) when (isnumericval nv1) ->
    TmFalse(dummyinfo)
  | TmIsZero(fi, t1) ->
    let t1' = eval1 t1 in
    TmIsZero(fi, t1')
  | _ ->
    raise NoRuleApplies
```

请注意，有几处我们是从头构造术语，而不是重组现有术语。由于这些新术语不存在于用户的原始源文件中，它们的info注解没有用处。常量dummy_info被用作此类术语的info注解。变量名fi（代表“文件信息”）在模式中被一致地用于匹配info注解。

在eval1的定义中，另一个需要注意的点是模式中使用显式when子句，以捕捉图3-1和图3-2中求值关系展示中像v和nv这样的元变量名称的效果。例如，在求值TmPred(_, TmSucc(_, nv1))的子句中，OCaml模式的语义将允许nv1匹配任何术语，这不是我们想要的；添加when (isnumericval nv1)限制了规则，使其仅在nv1匹配的术语实际上是数值时才能触发。（如果我们愿意，可以用与ML模式相同的风格重写原始推理规则，将元变量名称产生的隐式约束转化为规则上的显式侧条件

```
t_i is a numeric value
-------------------------
pred (succ t_i) --> t_i   (E-PREDSUCC)
```

但这会以牺牲简洁性和可读性为代价。）

最后，eval函数接受一个术语，并通过反复调用eval1来找到其范式。每当eval1返回一个新术语t'时，我们就对eval进行递归调用，从t'继续求值。当eval最终到达没有规则适用的点时，它会抛出异常NoRuleApplies，导致eval跳出循环并返回序列中的最终术语。²

```
let rec eval t =
  try let t' = eval1 t
  in eval t'
  with NoRuleApplies -> t
```

显然，这个简单的求值器是为了便于与求值的数学定义进行比较而调制的，而不是为了尽可能快地找到范式。一种稍微高效一些的算法可以通过从练习4.2.2中的“大步”求值规则入手来获得。

4.2.2 练习 [推荐, *** +/-]: 将arith实现中eval函数的定义改为练习3.5.17中引入的大步风格。□

### 4.3 剩下的故事

当然，解释器或编译器——即使是非常简单的一个——除了我们在这里明确讨论的部分之外，还有许多部分。在现实中，待求值的术语最初是文件中的字符序列。它们必须从文件系统读取，由词法分析器处理成标记流，再由解析器进一步处理成抽象语法树，然后才能被我们所见的函数实际求值。此外，求值后，结果需要被打印出来。

![](img/98337557cb307c5c7d8819675d41a501_72_0.png)

有兴趣的读者鼓励查看整个解释器的在线OCaml代码。

2. 我们这样编写eval是为了简单，但在递归循环中放置try处理程序在ML中实际上不是很好的风格。

4.2.1 练习 [**]: 为什么？编写eval的更好方法是什么？□

## 5 未类型化的lambda演算

本章回顾了未类型化或纯lambda演算的定义及一些基本性质，它是本书其余部分中描述的大多数类型系统的底层“计算基底”。

20世纪60年代中期，Peter Landin观察到，可以通过将复杂的编程语言表述为一个捕捉语言基本机制的微型核心演算，再加上一组方便的派生形式（其行为通过将其翻译成核心来理解），来理解该语言（Landin 1964, 1965, 1966；另见Tennent 1981）。Landin使用的核心语言是lambda演算，这是Alonzo Church在20世纪20年代发明的一个形式系统（1936, 1941），其中所有计算都归结为函数定义和应用的基本操作。遵循Landin的见解，以及John McCarthy在Lisp方面的开创性工作（1959, 1981），lambda演算已在编程语言特性的规范、语言设计与实现以及类型系统的研究中得到广泛应用。其重要性在于，它可以同时被视为一种简单的编程语言（其中可以描述计算）和一个数学对象（关于它可以证明严格的陈述）。

lambda演算只是用于类似目的的大量核心演算中的一个。Milner、Parrow和Walker的pi演算（1992, 1991）已成为定义基于消息的并发语言语义的流行核心语言，而Abadi和Cardelli的对象演算（1996）则提炼了面向对象语言的核心特性。我们将为lambda演算开发的大多数概念和技术可以相当直接地转移到这些其他演算中。沿着这条思路开发的一个案例研究在第19章中进行。

本章中的示例是纯未类型化lambda演算（λ，图5-3）或扩展了布尔值和算术运算的lambda演算（ANB，3-2）中的术语。相关的OCaml实现是完全未类型化的。





λ-演算可以通过多种方式进行扩充。首先，为数字、元组、记录等特性添加特殊的具体语法通常很方便，这些特性的行为在核心语言中已经可以模拟。更有趣的是，我们可以添加可变引用单元或非局部异常处理等更复杂的特性，这些特性在核心语言中只能通过相当繁重的转换来建模。此类扩展最终导致了 ML（Gordon, Milner, and Wadsworth, 1979; Milner, Tofte, and Harper, 1990; Weiss, Aponte, Laville, Mauny, and Suárez, 1989; Milner, Tofte, Harper, and MacQueen, 1997）、Haskell（Hudak et al., 1992）或 Scheme（Sussman and Steele, 1975; Kelsey, Clinger, and Rees, 1998）等语言。正如我们在后续章节中将看到的，对核心语言的扩展通常也涉及对类型系统的扩展。

### 5.1 基础

过程式（或函数式）抽象是几乎所有编程语言的关键特性。与其反复编写相同的计算，不如编写一个过程或函数，以一个或多个命名参数为通用方式执行计算，然后根据需要实例化此函数，每次为参数提供值。例如，程序员理所当然地会将一个冗长重复的表达式如

```
(5*4*3*2*1) + (7*6*5*4*3*2*1) - (3*2*1)
```

重写为 factorial(5) + factorial(7) - factorial(3)，其中：

```
factorial(n) = if n = 0 then 1 else n * factorial(n-1).
```

对于每个非负数 n，用参数 n 实例化函数 factorial 会得到 n 的阶乘作为结果。如果我们将 "λn ..." 写为 "对于每个 n，产生 ... 的函数" 的简写，则可以将 factorial 的定义重述为：

```
factorial = λn . if n = 0 then 1 else n * factorial(n-1)
```

那么 factorial(0) 意味着 "将函数 (λn. if n = 0 then 1 else ...) 应用于参数 0"，即 "当函数体 (λn. if n = 0 then 1 else ...) 中的参数变量 n 被替换为 0 时所得到的值"，即 "if 0=0 then 1 else ..."，也就是 1。

λ-演算（或 λ-calculus）以最纯粹的形式体现了这种函数定义和应用。在 λ-演算中，一切皆为函数：函数接受的参数本身也是函数，函数返回的结果也是另一个函数。

λ-演算的语法仅包含三种项。¹ 单个变量 x 是一项；从项 t₁ 中抽象变量 x，写作 λx. t₁，是一项；将项 t₁ 应用于另一项 t₂，写作 t₁ t₂，也是一项。构成项的这些方式在以下语法中总结。

```
t ::=
  x
  λx. t
  t t

terms:
variable
abstraction
application
```

以下小节将探讨此定义的一些细节。

### 抽象语法与具体语法

在讨论编程语言语法时，区分两个结构层级很有用。语言的具体语法（或表面语法）指程序员直接读写的字符串。抽象语法是程序作为带标签树（称为抽象语法树或 AST）的更简单的内部表示。树形表示使项的结构一目了然，因此非常适合严格的语言定义（及其证明）以及编译器和解释器内部所涉及的复杂操作。

从具体语法到抽象语法的转换分两个阶段进行。首先，词法分析器（或词法器）将程序员编写的字符串转换为一系列标记——标识符、关键字、常量、标点符号等。词法器删除注释，并处理空格和大小写约定以及数值和字符串常量格式等问题。接下来，解析器将这一标记序列转换为抽象语法树。在解析过程中，运算符优先级和结合性等各种约定减少了在表面程序中添加括号以显式指示复合表达式结构的需要。例如，* 的结合比 + 更紧密，因此解析器将无括号的

1. 术语 lambda-项 用于指代 λ-演算中的任意项。以 λ 开头的 lambda-项 通常称为 lambda-抽象。
2. 完整语言的定义有时会有更多层级。例如，遵循 Landin，定义某些语言构造的行为作为由更基本特性构建的派生形式通常很有用。仅包含这些核心特性的受限子语言随后称为内部语言（或 IL），而包含所有这些派生形式的完整语言称为外部语言（EL）。从 EL 到 IL 的转换（至少在概念上）在解析后的单独通道中执行。派生形式在 11.3 节中讨论。

expression 1+2*3 为下方左侧的抽象语法树，而非右侧：

![](img/98337557cb307c5c7d8819675d41a501_77_0.png)

本书关注的是抽象语法而非具体语法。如上述 lambda-项的语法等语法应理解为描述合法的树结构，而非标记或字符串。当然，在示例、定义、定理和证明中编写项时，我们需要用具体的线性记法来表达它们，但我们始终心中有其底层的抽象语法树。

为了避免编写过多括号，在以线性形式书写 lambda-项时，我们采用两个约定。首先，应用是左结合的——即，s t u 表示与 (s t) u 相同的树：

![](img/98337557cb307c5c7d8819675d41a501_77_1.png)

其次，抽象的函数体被视为向右尽可能延伸，因此，例如，$\lambda x. \lambda y. x y$ 表示与 $\lambda x. (\lambda y. (x y))$ 相同的树：

![](img/98337557cb307c5c7d8819675d41a501_77_2.png)

### 变量与元变量

上述语法定义中的另一个微妙之处涉及元变量的使用。我们将继续使用元变量 t（以及 s 和 u，可带下标也可不带）来表示任意项。³ 同样，x（以及 y 和 z）表示任意变量。请注意，这里 x 是一个范围于变量的元变量！更糟糕的是，短名称集有限，我们还希望将 x、y 等用作对象语言变量。不过，在这些情况下，上下文始终会明确哪个是哪个。例如，在像 "The term \(\lambda x. \lambda y. x y\) has the form \(\lambda z. s\), where z = x and s = \(\lambda y. x y\)" 这样的句子中，z 和 s 是元变量，而 x 和 y 是对象语言变量。

### 作用域

关于 λ-演算语法，我们必须解决的最后一点是变量的作用域。

当变量 x 出现在抽象 \(\lambda x. t\) 的函数体 t 中时，该 x 的出现被称为绑定。（更准确地说，它是由此抽象绑定的。等价地说，我们可以说 \(\lambda x\) 是一个作用域为 t 的绑定器。）如果 x 出现在未被封闭的对 x 的抽象绑定的位置，则该 x 的出现是自由的。例如，x y 和 \(\lambda y. x y\) 中的 x 出现是自由的，而 \(\lambda x. x\) 和 \(\lambda z. \lambda x. x\) (y z) 中的 x 出现是绑定的。在 (\(\lambda x. x\)) x 中，第一个 x 出现是绑定的，第二个是自由的。

没有自由变量的项称为闭项；闭项也称为组合子。最简单的组合子，称为恒等函数，

```
id = \lambda x.x;
```

除了返回其参数外什么也不做。

### 运行语义

在纯形式中，λ-演算没有内置常数或原始运算符——没有数字、算术运算、条件、记录、循环、排序、I/O 等。项“计算”的唯一方式是将函数应用于参数（参数本身也是函数）。计算的每一步都包括重写一个左侧组件为抽象的应用，通过用右侧组件替换抽象函数体中的绑定变量来实现。图形上，我们写作

```
(\lambda x. t12) t2 -> [x -> t2]t12,
```

其中 [x -> t2]t12 意味着 "将 t12 中所有自由出现的 x 替换为 t2 所得到的项"。例如，项 (\lambda x. x) y 求值为 y，和


术语 \((\lambda x. x (\lambda x. x)) (u r)\) 求值为 \(u r (\lambda x. x)\)。遵循 Church，形式为 \((\lambda x. t_1 t_2) t_2\) 的术语称为 *可归约表达式* ("reducible expression")，根据上述规则重写可归约表达式的操作称为 *beta-归约*。

多年来，编程语言设计者和理论家们研究了多种不同的 lambda-calculus 求值策略。每种策略都定义了术语中哪个 redex 或哪些 redex 在下一步求值时可以触发。4

- 在 *完全 beta-归约* 下，任何 redex 都可以随时归约。在每一步中，我们选择某个 redex，在正在求值的术语中的任何位置，并将其归约。例如，考虑术语
  \((\lambda x. x ((\lambda x. x) (\lambda z. (\lambda x. x) x) z))\)，
  我们可以将其写得更易读为 `id (id (\z. id z))`。该术语包含三个 redexes：
  ```
  id (id (\z. id z))
  id ((id (\z. id z)))
  id (id (\z. id z))
  ```
  在完全 beta-归约下，我们可以例如先从最内层 redex 开始，然后做中间的，再做最外层的：
  ```
  id (id (\z. id z))
  --> id (id (\z.z))
  --> id (\z.z)
  --> \z.z
  ```

- 在 *正则序策略* 下，最左边、最外层的 redex 始终首先被归约。在这种策略下，上述术语将归约如下：
  ```
  id (id (\z. id z))
  --> id (\z. id z)
  --> \z. id z
  --> \z.z
  ```

4. 有些人将 "reduction" 和 "evaluation" 同义使用。其他人仅在涉及某种 "值" 的概念时才使用 "evaluation"，否则使用 "reduction"。

在这种策略（及下面的策略）下，求值关系实际上是一个偏函数：每个术语 $\tau$ 在一步内最多求值到一个术语 $\tau'$。

- 按名调用策略更为严格，不允许在抽象内部进行归约。从相同的术语开始，我们将执行与正则序相同的前两个归约，但在最后一个之前停止，并将 $\lambda z . \text{id } z$ 视为正规形式。

```
id (id (λz. id z))
--> id (λz. id z)
--> λz. id z
```

按名调用的变体已在一些著名的编程语言中使用，特别是 Algol-60 (Naur et al., 1963) 和 Haskell (Hudak et al., 1992)。Haskell 实际上使用一种称为按需调用 (Wadsworth, 1971; Ariola et al., 1995) 的优化版本，该版本在每次使用参数时不重新求值，而是在第一次求值时用其值覆盖参数的所有出现，从而避免后续重新求值的需要。这种策略要求我们在术语的运行时表示中保持一些共享——实际上，它是抽象语法图上的归约关系，而不是语法树。

- 大多数语言使用按值调用策略，其中仅归约最外层 redex，并且仅当 redex 的右侧已归约为一个值（即已完成计算且无法再归约的术语）时才归约该 redex。在这种策略下，我们的示例术语归约如下：

```
id (id (λz. id z))
--> id (λz. id z)
--> λz. id z
```

按值调用策略是严格的，这意味着函数的参数始终被求值，无论函数体是否使用它们。相比之下，非严格（或惰性）策略，如按名调用和按需调用，仅求值实际使用的参数。

在讨论类型系统时，求值策略的选择实际上差别不大。激发各种类型特性的问题以及用于解决这些问题的技术，对所有策略来说都大致相同。在本书中，我们使用按值调用，既因为它在大多数著名语言中都有应用，也因为它最容易扩展以支持异常（第 14 章）和引用（第 13 章）等特性。

### 5.2 在 Lambda-Calculus 中编程

Lambda-Calculus 远比其微小的定义所暗示的要强大得多。在本节中，我们开发了一些在 Lambda-Calculus 中编程的标准示例。这些示例并非旨在暗示 Lambda-Calculus 应该被视为一门独立的成熟编程语言——所有广泛使用的高级语言都提供了完成相同任务的更清晰、更高效的方法——而旨在作为热身练习，以熟悉该系统。

### 多个参数

首先，请注意，Lambda-Calculus 不提供对多参数函数的内置支持。当然，添加支持并不困难，但使用产生函数作为结果的高阶函数来实现相同效果更加容易。假设 s 是一个涉及两个自由变量 x 和 y 的术语，我们想要编写一个函数 f，对于每对参数 (v,w)，它产生将 v 替换为 x、将 w 替换为 y 在 s 中的结果。我们不像在更丰富的编程语言中可能做的那样写 f = λ(x,y). s，而是写 f = λx. λy. s。也就是说，f 是一个函数，给定 x 的值 v 后，产生一个函数，该函数给定 y 的值 w 后，产生所需结果。然后我们一次将 f 应用于其参数，写作 f v w（即 (f v) w），它归约为 ((λy.[x -> v]s) w)，进而归约为 [y -> w][x -> v]s。将多参数函数转换为高阶函数的这种转换称为柯里化（currying），以纪念 Haskell Curry，他是 Church 的同时代人。

### Church 布尔值

另一种可以轻松在 Lambda-Calculus 中编码的语言特性是布尔值和条件。按如下定义术语 tru 和 fls：

```
tru = λt. λf. t;
fls = λt. λf. f;
```

（这些名称的缩写拼写旨在帮助避免与第 3 章中的原始布尔常量 true 和 false 混淆。）

术语 tru 和 fls 可以被视为表示布尔值 "true" 和 "false"，这意味着我们可以使用这些术语来执行测试布尔值真假的操作。特别是，我们可以使用应用来定义一个组合子 test，使得 test b v w 在 b 为 tru 时归约为 v，在 b 为 fls 时归约为 w。

```
test = λb. λm. λn. b m n;
```

test 组合子实际上没做多少事：test b v w 只是归约为 b v w。实际上，布尔值 b 本身就是条件：它接受两个参数并选择第一个（如果是 tru）或第二个（如果是 fls）。例如，术语 test tru v w 归约如下：

```
test tru v w
= (λb. λm. λn. b m n) tru v w by definition
→ (λm. λn. tru m n) v w reducing the underlined redex
→ (λn. tru v n) w reducing the underlined redex
→ tru v w reducing the underlined redex
= (λt. λf. t) v w by definition
→ (λf. v) w reducing the underlined redex
→ v reducing the underlined redex
```

我们还可以将逻辑合取等布尔运算符定义为函数：

```
and = λb. λc. b c fls;
```

也就是说，and 是一个函数，给定两个布尔值 b 和 c，如果 b 是 tru 则返回 c，如果 b 是 fls 则返回 fls；因此 b c 在 b 和 c 都是 tru 时产生 tru，在 b 或 c 中任一为 fls 时产生 fls。

```
and tru tru;
--> (λt. λf. t)
```

```
and tru fls;
--> (λt. λf. f)
```

#### 5.2.1 练习 [*]: 定义逻辑或和非函数。

### 对子

使用布尔值，我们可以将值对编码为术语。

```
pair = λx. λy. λb. b x y;
fst = λp. p tru;
snd = λp. p fls;
```

也就是说，`pair v w` 是一个函数，当应用于布尔值 b 时，它将 b 应用于 v 和 w。根据布尔值的定义，此应用在 b 为 tru 时产生 v，在 b 为 fls 时产生 w，因此第一个和第二个投影函数 fst 和 snd 可以通过提供适当的布尔值来简单实现。要检查 fst (pair v w) -> v，请按如下计算：

```
fst (pair v w)
= fst ((λx. λy. λb. b x y) v w)   by definition
--> fst ((λy. λb. b v y) w)          reducing the underlined redex
--> fst (λb. b v w)                reducing the underlined redex
= (λp. p tru) (λb. b v w)          by definition
--> (λb. b v w) tru                reducing the underlined redex
--> tru v w                          reducing the underlined redex
-->* v                               as before.
```

### Church 数字

用 lambda-项表示数字仅比我们刚才看到的稍微复杂一些。按如下定义 Church 数字 c0、c1、c2 等：

```
c0 = λs. λz. z;
c1 = λs. λz. s z;
c2 = λs. λz. s (s z);
c3 = λs. λz. s (s (s z));
etc.
```

也就是说，每个数字 n 由一个组合子 cn 表示，它接受两个参数 s 和 z（分别代表“后继”和“零”），并将 s 应用 n 次到 z。与布尔值和对子一样，这种编码使数字成为活跃的实体：数字 n 由一个执行 n 次操作的函数表示——一种活跃的一元数字。

（读者可能已经观察到 c0 和 fls 实际上是同一个术语。类似的“双关”在汇编语言中很常见，其中相同的位模式可以表示许多不同的值——一个 int、一个 float，

一个地址、四个字符等——具体取决于如何解释，而在 C 等低级语言中，它还将 0 和 false 识别为同一值。)

我们可以按如下方式定义 Church 数字上的后继函数：

```
scc = λn. λs. λz. s (n s z);
```

术语 scc 是一个组合子，它接受一个 Church 数字 n 并返回另一个 Church 数字——也就是说，它产生一个接受参数 s 和 z 并将 s 反复应用于 z 的函数。我们通过先将 s 和 z 作为参数传递给 n，然后显式地将 s 再应用一次到结果上，来得到 s 对 z 的正确应用次数。

### 5.2.2 练习 [**]：寻找定义 Church 数字上后继函数的另一种方法。

同样，Church 数字的加法可以由一个术语 plus 来执行，它接受两个 Church 数字 m 和 n 作为参数，并产生另一个 Church 数字——即一个函数——该函数接受参数 s 和 z，将 s 迭代 n 次应用于 z（通过将 s 和 z 作为参数传递给 n），然后将 s 再迭代 m 次应用到结果上：

```
plus = λm. λn. λs. λz. m s (n s z);
```

乘法的实现使用了另一个技巧：由于 plus 一次只接受一个参数，将其应用于仅一个参数 n 会产生一个函数，该函数将 n 加到它接收到的任何参数上。将此函数作为第一个参数传递给 m，将 c0 作为第二个参数，意味着“将将 n 加到其参数上的函数迭代 m 次应用到零上”，即“将 m 个 n 相加。”

```
times = λm. λn. m (plus n) c0;
```

### 5.2.3 练习 [**]：能否在不使用 plus 的情况下定义 Church 数字上的乘法？

### 5.2.4 练习 [推荐, **]：定义一个计算一个数的另一个数次幂的术语。

要测试一个 Church 数字是否为零，我们必须找到一对合适的参数来返回此信息——具体来说，我们必须将我们的数字应用于一对术语 zz 和 ss，使得将 ss 应用于 zz 一次或多次会产生 fls，而根本不应用它则会产生 tru。显然，我们应该将 zz 取为 tru。对于 ss，我们使用一个丢弃其参数并始终返回 fls 的函数：

![](img/98337557cb307c5c7d8819675d41a501_85_0.png)

### 图 5-1：前驱函数的“内循环”

```
iszro = \m. m (\x. fls) tru;
iszro c1;
► (\t. \f. f)
iszro (times c0 c2);
► (\t. \f. t)
```

令人惊讶的是，使用 Church 数字进行减法比加法困难得多。可以使用下面这个相当棘手的“前驱函数”来实现，它在给定 c0 作为参数时返回 c0，在给定 c_{i+1} 时返回 c_i：

```
zz = pair c0 c0;
ss = \p. pair (snd p) (plus c1 (snd p));
prd = \m. fst (m ss zz);
```

此定义的工作原理是使用 m 作为一个函数，将 m 个函数 ss 的副本应用于起始值 zz。ss 的每个副本都接受一对数字 pair c_j c_j 作为其参数，并产生 pair c_j c_{j+1} 作为其结果（参见图 5-1）。因此，将 ss 应用 m 次到 pair c0 c0，当 m = 0 时产生 pair c0 c0，当 m 为正时产生 pair c_{m-1} c_m。在这两种情况下，m 的前驱都位于第一个组件中。

### 5.2.5 练习 [**]：使用 prd 定义一个减法函数。

### 5.2.6 练习 [**]：计算 prd c_n 大约需要多少步求值（作为 n 的函数）？

### 5.2.7 练习 [**]：编写一个函数 equal，用于测试两个数字是否相等并返回一个 Church 布尔值。例如，

```
equal c3 c3;
► (\t. \f. t)
equal c3 c2;
► (\t. \f. f)
```

列表、树、数组和变体记录等其他常见数据类型也可以使用类似的技术进行编码。

### 5.2.8 练习 [推荐, **]：列表可以在 lambda 演算中由其 fold 函数表示。（OCaml 将此函数称为 fold_left；它有时也被称为 reduce。）例如，列表 [x,y,z] 变成一个接受两个参数 c 和 n 并返回 c x (c y (c z n)) 的函数。nil 的表示会是什么？编写一个函数 cons，它接受一个元素 h 和一个列表（即一个 fold 函数）t，并返回通过将 h 预置到 t 形成的列表的类似表示。编写 isnil 和 head 函数，每个都接受一个列表参数。最后，为这种列表表示编写一个 tail 函数（这要困难得多，需要一个类似于为数字定义 prd 时使用的技巧）。

## 丰富演算

我们已经看到，布尔值、数字及其运算可以在纯 lambda 演算中进行编码。确实，严格来说，我们无需超出纯系统即可完成所有需要的编程。然而，在处理示例时，包含原始布尔值和数字（以及可能的其他数据类型）通常很方便。当我们需要明确自己正在使用哪个系统时，我们将使用符号 λ 表示图 5-3 中定义的纯 lambda 演算，并使用 λ NB 表示来自图 3-1 和 3-2 的带布尔值和算术表达式的丰富系统。

在 λ NB 中，编写程序时我们实际上有两种不同的布尔值实现和两种数字实现可供选择：真正的实现和本章开发的编码。当然，两者之间相互转换很容易。要将 Church 布尔值转换为原始布尔值，我们将其应用于 true 和 false：

```
realbool = λb. b true false;
```

要进行反向转换，我们使用 if 表达式：

```
churchbool = λb. if b then tru else fls;
```

我们可以将这些转换构建到更高级别的操作中。以下是一个在 Church 数字上的相等函数，它返回一个真正的布尔值：

```
realeq = λm. λn. (equal m n) true false;
```

同样，我们可以通过将 Church 数字应用于 succ 和 0 来将其转换为相应的原始数字：

```
realnat = λm. m (λx. succ x) 0;
```

我们不能直接将 m 应用于 succ，因为 succ 本身在语法上没有意义：根据我们定义的算术表达式语法，succ 必须始终应用于某个东西。我们通过将 succ 封装在一个小函数中来绕过这个问题，该函数除了返回其参数的 succ 外什么也不做。

原始布尔值和数字在示例中派上用场的原因主要与求值顺序有关。例如，考虑术语 succ c₁。根据上面的讨论，我们可能期望这个术语求值为 Church 数字 c₂。但实际上并非如此：

```
succ c₁;
► (λs. λz. s ((λs'. λz'. s' (s' z')) s z))
```

这个术语包含一个可约式，如果我们对其进行约简，（在两步内）会带我们到达 c₂，但按值求值的规则不允许我们现在对其进行约简，因为它位于 lambda 抽象之下。

这里没有根本问题：succ c₁ 求值得到的术语显然与 c₂ 在行为上等价，也就是说，将其应用于任意一对参数 v 和 w 会产生与将 c₂ 应用于 v 和 w 相同的结果。尽管如此，剩余的计算使得检查我们的 succ 函数是否按预期行为变得有些困难。对于更复杂的算术计算，困难会更大。例如，times c₂ c₂ 求值不是 c₄，而是下面这个怪物：

```
times c₂ c₂;
► (λs.
    (λs'. λz'. s' (s' z')) s
    ((λs'.
       ((λs''.
          λz'.
          (λs''. λz''. s'' (s'' z'')) s'
          ((λs''. λz''. z'') s' z'))
        s
        z))
```

检查这个术语是否表现得像 c4 的一种方法是测试它们的相等性：

```
equal c4 (times c2 c2);
► (\t. \f. t)
```

但更直接的方法是取 times c2 c2 并将其转换为原始数字：

```
realnat (times c2 c2);
► 4
```

转换的效果是提供 times c2 c2 正在等待的两个额外参数，强制其主体中所有潜在的计算。

## 递归

回顾一下，在求值关系下无法进行一步约简的术语称为范式。有趣的是，有些术语无法求值为范式。例如，发散组合子

```
omega = (\x. x x) (\x. x x);
```

它只包含一个可约式，约简这个可约式正好又得到 omega！没有范式的术语被认为是发散的。

omega 组合子有一个有用的推广，称为不动点组合子，可用于帮助定义阶乘等递归函数。

```
fix = \f. (\x. f (λy. x x y)) (\x. f (λy. x x y));
```

6. 它通常被称为按值求值的 Y 组合子。Plotkin (1975) 称其为 Z。

7. 请注意，更简单的按名求值不动点组合子 Y = \f. (\x. f (x x)) (\x. f (x x)) 在按值求值设置中是无用的，因为对于任何 g，表达式 Y g 都会发散。

8. 也可以从第一原理推导 fix 的定义（例如，Friedman 和 Felleisen，1996，第 9 章），但此类推导也相当复杂。



形式为 h = <包含 h 的主体>--即，我们想要写一个定义，其中 = 右边的项使用了我们正在定义的函数本身，如第 52 页中阶乘的定义所示。其意图是递归定义应在出现时被“展开”；例如，阶乘的定义直观上应为

```
if n=0 then 1
else n * (if n-1=0 then 1
     else (n-1) * (if (n-2)=0 then 1
                  else (n-2) * ...)))
```

或者，用 Church 数字表示：

```
if realq n c0 then c1
else times n (if realq (prd n) c0 then c1
             else times (if realq (prd (prd n)) c0 then c1
                      (if realq (prd (prd n)) ...)))
```

可以使用 fix 组合子实现这一效果，先定义 g = \f .(<包含 f 的主体>)，然后定义 h = fix g。例如，我们可以这样定义阶乘函数：

```
g = \fct. \n. if realq n c0 then c1 else (times n (fct (prd n)));
factorial = fix g;
```

图 5.2 展示了在求值过程中阶乘 c3 项会发生什么。使该计算起作用的关键事实是 fct n ->* g fct n。也就是说，fct 是一种“自我复制器”，当应用于一个参数时，它将自身和 n 作为参数提供给 g。然而，g 的第一个参数出现在 g 的主体中，我们将得到 fct 的另一个副本，该副本在应用于一个参数时，又会将自身和该参数传递给 g，以此类推。每次使用 fct 进行递归调用时，我们都会再展开一份 g 主体的副本，并为其配备准备好再次进行展开的新 fct 副本。

### 5.2.9 练习 [*]: 为什么在 g 的定义中使用原始 if，而不是 Church 布尔值上的 Church-布尔测试函数？展示如何使用 test 而不是 if 来定义阶乘函数。

### 5.2.10 练习 [**]: 定义一个函数 churchnat，将原始自然数转换为相应的 Church 数字。

### 5.2.11 练习 [推荐, **]: 使用 fix 和练习 5.2.8 中的列表编码，编写一个对 Church 数字列表求和的函数。

```
factorial c3
= fix g c3
-- h h c3
where h = \x. g (\y. x x y)
-- g fct c3
where fct = \y. h h y
-- (\n. if realq n c0
then c1
else times n (fct (prd n)))
c3
-- if realq c3 c0
then c1
else times c3 (fct (prd c3))
* times c3 (fct (prd c3))
* times c3 (fct c2)
where c2' is behaviorally equivalent to c2
* times c3 (g fct c2)
* times c3 (times c2' (g fct c2')).
where c1' is behaviorally equivalent to c1
(by repeating the same calculation for g fct c2')
* times c3 (times c2' (times c1' (g fct c0'))).
where c0' is behaviorally equivalent to c0
(similarly)
* times c3 (times c2' (times c1' (if realq c0' c0 then c1
else ....))
* times c3 (times c2' (times c1' c1))
* c6
where c6' is behaviorally equivalent to c6.
```

### 图 5.2: 阶乘 c3 的求值

## 表示

在离开我们的示例并继续进行 lambda 演算的正式定义之前，我们应该为最后一个问题停顿一下：确切地说，Church 数字表示普通数字是什么意思？

为了回答这个问题，我们首先需要提醒自己什么是普通数字。定义它们有许多（等价）的方式；我们在此选择的方式（见图 3-2）是给出：

- 一个常量 0，
- 一个将数字映射到布尔值的操作 iszero，以及
- 两个操作，succ 和 pred，将数字映射到数字。

算术运算的行为由图 3-2 中的求值规则定义。这些规则告诉我们，例如，3 是 2 的后继，且 iszero 0 为 true。

数字的 Church 编码将每个这些元素表示为一个 lambda 项（即，一个函数）：

- 项 c0 表示数字 0。

  如我们在第 64 页所见，数字作为项也有“非规范表示”。例如，λz. λz. (λx. x) z，它与 c0 行为等价，也表示 0。

- 项 succ 和 pred 表示算术运算 succ 和 pred，其含义是，如果 t 是数字 n 的表示，则 succ t 求值为 n + 1 的表示，pred t 求值为 n − 1 的表示（如果 n 为 0，则为 0）。

- 项 iszero 表示操作 iszero，其含义是，如果 t 是 0 的表示，则 iszero t 求值为 true，9 如果 t 表示除 0 以外的任何数字，则 iszero t 求值为 false。

综合以上所有内容，假设我们有一个完整的程序，它对数字进行一些复杂计算以产生布尔结果。如果我们用表示它们的 lambda 项替换所有数字和算术运算并求值该程序，我们将得到相同的结果。因此，就其对程序整体结果的影响而言，真实数字及其 Church 数字表示之间没有可观察的差异。

9. 严格来说，正如我们定义的那样，iszero t 求值为另一个表示 true 的项，但让我们回避这一区别以简化当前讨论。可以给出一个类似的故事来解释 Church 布尔值在某种意义上表示真实布尔值。

### 5.3 形式性

在本章剩余部分，我们将更详细地考察 lambda 演算的语法和运行语义。我们需要的大部分结构与第 3 章中看到的密切类似（为了避免逐字重复该结构，此处仅涉及纯 lambda 演算，未装饰布尔值或数字）。然而，将一个项替换为变量的操作涉及一些令人惊讶的微妙之处。

### 语法

与第 3 章一样，定义项的抽象语法（在第 53 页）应被读作归纳定义的抽象语法树集合的简写。

### 5.3.1 定义 [项]: 设 $\mathcal{V}$ 为可计数的变量名集合。项的集合是满足以下条件的最小集合 $\mathcal{T}$：

1. 对于每个 $x \in \mathcal{V}$，$x \in \mathcal{T}$；
2. 如果 $t_1 \in \mathcal{T}$ 且 $x \in \mathcal{V}$，则 $\lambda x.t_1 \in \mathcal{T}$；
3. 如果 $t_1 \in \mathcal{T}$ 且 $t_2 \in \mathcal{T}$，则 $t_1 t_2 \in \mathcal{T}$。

项 t 的大小可以像我们在定义 3.3.2 中为算术表达式所做的那样定义。更有趣的是，我们可以给出 lambda 项中自由变量集合的简单归纳定义。

### 5.3.2 定义: 项 t 的自由变量集合，记作 FV(t)，定义如下：

```
FV(x) = {x}
FV(\lambda x.t_1) = FV(t_1) \setminus \{x\}
FV(t_1 t_2) = FV(t_1) \cup FV(t_2)
```

### 5.3.3 练习 [**\*]: 仔细证明对于每个项 t，都有 $|FV(t)| \le size(t)$。

### 替换

替换操作在详细检查时证明相当棘手。在本书中，我们将实际使用两个不同的定义，各针对不同目的进行了优化。第一个在本节中介绍，简洁直观，适用于示例以及数学定义和证明。第二个在第 6 章中开发，记法更繁重，依赖于项的替代“de Bruijn 表示法”，其中命名变量被数字索引替换，但对于后续章节讨论的具体 ML 实现更为方便。

通过几次错误的尝试来得出替换的定义是有启发性的。首先，让我们尝试最天真的递归定义。（形式上，我们通过对其参数 t 进行归纳来定义函数 $[x \mapsto s]$。）

```
[x \mapsto s]x = s
[x \mapsto s]y = y       if x \neq y
[x \mapsto s](\lambda y.t_1) = \lambda y. [x \mapsto s]t_1
[x \mapsto s](t_1 t_2) = ([x \mapsto s]t_1) ([x \mapsto s]t_2)
```

该定义对大多数示例都适用。例如，它给出

```
[x \mapsto (\Az. z w)](\Ay.x) = \Ay.\Az. z w,
```

这与我们关于替换应如何行为的直觉一致。然而，如果我们在选择绑定变量名称时运气不好，该定义就会失效。例如：

```
[x \mapsto y](\Ax.x) = \Ax.y
```

这与关于函数抽象的基本直觉相冲突，即*绑定变量的名称无关紧要*——无论我们将其写成 \Ax.x、\Ay.y 还是 \AFranz，恒等函数都是完全相同的。如果这些在替换下的行为不完全相同，那么它们在归约下的行为也不会相同，这似乎是错误的。

显然，我们在天真定义替换时犯的第一个错误是，我们没有区分项 t 中变量 x 的*自由*出现（在替换期间应被替换）和*绑定*出现（不应被替换）。当我们到达 t 内部绑定名称 x 的抽象时，替换操作应停止。这导致了下一次尝试：

```
[x \mapsto s]x = s
[x \mapsto s]y = y if y \neq x
[x \mapsto s](\Ay.t1) = { \Ay.t1 if y = x
      \Ay. ([x \mapsto s]t1) if y \neq x }
[x \mapsto s](t1 t2) = ([x \mapsto s]t1) ([x \mapsto s]t2)
```

这更好，但仍不完全正确。例如，考虑当我们将项 z 替换为项 \Az.x 中的变量 x 时会发生什么：

```
[x \mapsto z](\Az.x) = \Az.z
```

这一次，我们基本上犯了相反的错误：我们将常量函数 \Az.x 变成了恒等函数！同样，这仅仅是因为我们碰巧选择 z 作为常量函数中绑定变量的名称，因此显然仍有问题。

当项 s 中的自由变量在 s 天真地替换到项 t 中时变成绑定变量，这种现象称为变量捕获。为了避免这种情况，我们需要确保 t 的绑定变量名称与 s 的自由变量名称保持不同。正确执行此操作的替换操作称为避免捕获的替换。（这几乎总是所指的意思


通过非限定术语“替换”。我们可以通过在抽象情况的第二个子句中添加另一个边界条件来达到所需效果：

```
[x ↝ s]x       = s
[x ↝ s]y       = y                   if y ≠ x
[x ↝ s](λy . t₁) = { λy . t₁          if y = x
                   { λx . [x ↝ s]t₁    if y ≠ x and y ∉ FV(s)
[x ↝ s](t₁ t₂) = ([x ↝ s]t₁ [x ↝ s]t₂)
```

现在我们几乎完成了：当替换做 *任何事情* 时，这个定义都能做正确的事。现在的问题是，我们上一次的修复将替换变成了一个部分操作。例如，新定义对于 [x ↝ y z](λx . x y) 根本不给出任何结果：被替换项中的绑定变量 y 不等于 x，但它确实在 (z y) 中作为自由变量出现，因此定义中的任何子句都不适用。

类型系统和λ演算文献中解决这个最后问题的一个常见修复方法是，使用“直到绑定变量重命名”的术语（Church使用*α转换*一词来表示在术语中一致重命名绑定变量的操作。这个术语至今仍然常用——我们也可以说我们使用的是“直到α转换”的术语。）

### 5.3.4 约定：仅在绑定变量名称上不同的术语在所有上下文中都可以互换。

在实践中，这意味着任何λ绑定变量的名称都可以在方便的任何时刻更改为另一个名称（在λ的主体中一致地做出相同的更改）。例如，如果我们想计算 [x ↝ y z](λy . x y)，我们首先将 (λy . x y) 重写为，比如说，(λw . x w)。然后我们计算 [x ↝ y z](λw . x w)，得到 (λw . z w)。

这个约定使得替换操作几乎成为全定义的，因为每当我们发现自己即将将其应用于未定义的参数时，我们可以根据需要重命名，以便满足边界条件。确实，在采用这个约定后，我们可以更简洁地表述替换的定义。抽象的第一个子句可以被删除，因为我们总是可以假设（必要时重命名）绑定变量 y 既不同于 x 也不同于 s 的自由变量。这得出了定义的最终形式。

### 5.3.5 定义 [替换]:

```
[x ↝ s]x       = s
[x ↝ s]y       = y                   if y ≠ x
[x ↝ s](λy . t₁) = λy . [x ↝ s]t₁    if y ≠ x and y ∉ FV(s)
[x ↝ s](t₁ t₂) = ([x ↝ s]t₁ [x ↝ s]t₂)
```

### 图 5-3：无类型λ演算（λ）

| 语法 | 求值 | |
|---|---|---|
| t ::= | | t --> t' |
| x | | |
| λx. t | t₁ --> t₁' | |
| t t | | (E-APP1) |
| | t₁ t₂ --> t₁' t₂ | |
| v ::= | | |
| λx. t | t₂ --> t₂' | |
| | | (E-APP2) |
| | v₁ t₂ --> v₁ t₂' | |
| 术语： | | |
| 变量 | (λx. t₁₂) v₂ --> [x -> v₂]t₁₂ | (E-APPABS) |
| 抽象 | | |
| 应用 | | |
| 值： | | |
| 抽象值 | | |

### 操作语义

λ项的操作语义在图 5-3 中总结。这里的值集合比我们在算术表达式中看到的更有趣。由于（按值调用）求值在到达λ时停止，值可以是任意λ项。

求值关系出现在图的右侧列中。与算术表达式的求值一样，有两种规则：**计算规则** E-APPABS 和**一致性规则** E-APP1 和 E-APP2。

注意这些规则中元变量的选择如何帮助控制求值顺序。由于 v₂ 仅取值于值，规则 E-APPABS 的左侧可以匹配任何右侧为值的应用。同样，规则 E-APP1 适用于任何左侧 _不是_ 值的应用，因为 t₁ 可以匹配任何术语，但前提还要求 t₁ 能够走一步。另一方面，E-APP2 无法触发，直到左侧是一个值，以便它可以绑定到值元变量 v。综合起来，这些规则完全确定了应用 t₁ t₂ 的求值顺序：我们首先使用 E-APP1 将 t₁ 归约为一个值，然后使用 E-APP2 将 t₂ 归约为一个值，最后使用 E-APPABS 执行应用本身。

- 5.3.6 练习 [**]*: 调整这些规则以描述其他三种求值策略——完全β归约、正则序和惰性求值。□

请注意，在纯λ演算中，λ抽象是唯一可能的值，因此如果我们达到一个状态，其中 E-APP1 已成功将 t₁ 归约为一个值，那么这个值必须是一个λ抽象。当然，当我们向语言中添加其他构造（如原始布尔值）时，这一观察就不成立了，因为这些构造引入了抽象以外的值形式。

- 5.3.7 练习 [**]*: 练习 3.5.16 给出了布尔值和算术表达式操作语义的另一种表述，其中卡住的术语被定义为求值为特殊常量 wrong。将此语义扩展到 ΔNB。

- 5.3.8 练习 [**]*: 练习 4.2.2 引入了算术表达式的“大步”求值风格，其中基本的求值关系是“术语 t 求值为最终结果 v”。展示如何为λ项制定大步风格的求值规则。

### 5.4 注释

无类型λ演算由 Church 及其合作者在20世纪20年代和30年代开发（Church, 1941）。关于无类型λ演算所有方面的标准教材是 Barendregt (1984)；Hindley and Seldin (1986) 不那么全面，但更易于理解。Barendregt (1990) 在《理论计算机科学手册》中的文章是一份紧凑的综述。关于λ演算的材料也可以在许多函数式编程语言教材中找到（例如 Abelson and Sussman, 1985; Friedman, Wand, and Haynes, 2001; Peyton Jones and Lester, 1992）以及编程语言语义学教材中（例如 Schmidt, 1986; Gunter, 1992; Winskel, 1993; Mitchell, 1996）。Böhm and Berarducci (1985) 中可以找到将各种数据结构编码为λ项的系统方法。

尽管名字如此，Curry 否认发明了柯里化的想法。它通常被归功于 Schönfinkel (1924)，但基本思想为许多19世纪数学家所熟悉，包括 Frege 和 Cantor。

## 6 术语的无名称表示

在上一章中，我们使用“直到绑定变量重命名”的术语，引入了一个一般约定：绑定变量可以随时重命名，以便进行替换或因为新名称出于其他原因更方便。实际上，绑定变量名称的“拼写”可以是我们想要的任何形式。这个约定对于讨论基本概念和清晰地呈现证明很有效，但对于构建实现，我们需要为每个术语选择单一的表示；特别是，我们必须决定如何表示变量的出现。做到这一点有不止一种方法：

- 1. 我们可以像迄今所做的那样符号地表示变量，但用一个操作替换关于隐式重命名绑定变量的约定，该操作在替换过程中根据需要显式地将绑定变量替换为“新鲜”名称，以避免变量捕获。

- 2. 我们可以符号地表示变量，但引入一个一般条件：所有绑定变量的名称必须彼此不同，也不同于我们可能使用的任何自由变量。这个约定（有时称为 _Barendregt 约定_）比我们的更严格，因为它不允许在任意时刻“即时”重命名。然而，它在替换（或β归约）下不稳定：由于替换涉及复制被替换的术语，很容易构造出替换结果为某些λ抽象具有相同绑定变量名称的术语的例子。这意味着每个涉及替换的求值步骤之后必须跟随一个重命名步骤以恢复不变量。

- 3. 我们可以设计某种“规范”的变量和术语表示，不需要重命名。

本章研究的系统是纯无类型λ演算，$\lambda$（图 5-3）。相关的OCaml实现是 fulluntyped。




- 4. 通过引入显式替换（Abadi, Cardelli, Curien, and Lévy, 1991a）等机制，我们可以完全避免替换。

- 5. 通过使用直接基于组合子的语言，我们可以完全避免变量，例如 *组合子逻辑*（Curry and Feys, 1958; Barendregt, 1984）——一种基于组合子而非过程抽象的λ演算变体——或者巴库斯的函数式语言 FP（1978）。

每种方案都有其拥护者，在它们之间选择在某种程度上是个人偏好的问题（在严肃的编译器实现中，也存在性能考量，但这些与我们无关）。我们选择第三种方案，根据我们的经验，当我们在本书后面讨论一些更复杂的实现时，它的扩展性更好。这样做的主要原因是，当实现错误时，它倾向于灾难性地失败而非微妙地失败，从而使错误能够更早被发现和纠正。相比之下，使用命名变量的实现中的错误，已知会在引入数月甚至数年后才显现出来。我们的表述使用了一种由德布鲁因（1972）提出的著名技术。

### 6.1 项与上下文

德布鲁因的想法是，我们可以通过让变量出现 *直接指向* 其绑定器，而不是通过名称来引用它们，以更直接——尽管可读性较差——的方式表示项。这可以通过将命名变量替换为自然数来实现，其中数字 k 表示“被第 k 个封闭的 $\lambda$ 绑定的变量”。例如，普通项 $\lambda x.x$ 对应无名项 $\lambda.\lambda.0$，而 $\lambda x.\lambda y.(x\ y)(x\ x)$ 对应 $\lambda.\lambda.\ 1\ (0\ 1)$。无名项有时也被称为 *德布鲁因项*，其中的数值变量称为 *德布鲁因索引*。¹ 编译器编写者使用术语“静态距离”来表示同一概念。

### 6.1.1 练习 [★]: 对于以下每个组合子

```
c0 = \s. \z. z;
c2 = \s. \z. s (s z);
plus = \m. \n. \s. \z. m s (n s z);
fix = \f. (\f. \x. f (y. (x x) y)); (\f. \x. f (y. (x x) y));
foo = (\x. (\x. x)) (\x. x);
```

写下相应的无名项。

正式地，我们将无名项的语法定义得几乎与普通项的语法（5.3.1）完全相同。唯一的区别是，我们需要仔细跟踪每个项可能包含多少个自由变量。也就是说，我们区分没有自由变量的项集合（称为 0-项）、最多包含一个自由变量的项集合（1-项），以此类推。

### 6.1.2 定义 [项]: 设 T 为最小的集族 {T0, T1, T2, ...}，使得

- 1. 当 0 ≤ k < n 时，k ∈ Tn；
- 2. 如果 t1 ∈ Tn 且 n > 0，则 λ.t1 ∈ Tn-1；
- 3. 如果 t1 ∈ Tn 且 t2 ∈ Tn，则 (t1 t2) ∈ Tn。

（请注意，这是一个标准的归纳定义，只不过我们定义的是一组按数字索引的集族，而不是单个集合。）每个 Tn 的元素称为 n-项。

Tn 的元素是最多包含 n 个自由变量的项，这些变量的编号介于 0 和 n - 1 之间：Tn 的某个特定元素不一定拥有所有这些编号的自由变量，甚至可能根本没有自由变量。例如，当某个项是闭合项时，它将是每个 n 的 Tn 元素。

请注意，每个（闭合）普通项都只有一个德布鲁因表示，且两个普通项在对绑定变量重命名的意义下等价，当且仅当它们具有相同的德布鲁因表示。

为了处理包含自由变量的项，我们需要引入命名上下文的概念。例如，假设我们想要将 λx. y x 表示为无名项。我们知道如何处理 x，但我们看不到 y 的绑定器，因此不清楚它“在多远的地方”，也不知道应该给它分配什么编号。解决方案是，一次且永久地选择一个分配（称为命名上下文），将德布鲁因索引分配给自由变量，并在需要为自由变量选择编号时始终如一地使用此分配。例如，假设我们选择在以下命名上下文下工作：

```
Γ = x |- 4
    y |- 3
    z |- 2
    a |- 1
    b |- 0
```

那么 x (y z) 将被表示为 4 (3 2)，而 λw. y w 将被表示为 λ. 4 0，λw. λa. x 将被表示为 λ.λ.4。

由于 Γ 中变量出现的顺序决定了它们的数值索引，我们可以将其紧凑地写成一个序列。

### 6.1.3 定义: 假设 x0 到 xn 是来自 V 的变量名。命名上下文 Γ = xn, xn-1 ... x1, x0 为每个 xj 分配德布鲁因索引 j。请注意，序列中最右侧的变量被赋予索引 0；这与我们将有名项转换为无名形式时从右向左计数 λ 绑定器的方式一致。我们用 dom(Γ) 表示 Γ 中提到的变量名集合 {xn, ..., x0}。

### 6.1.4 练习 [*** --]: 按照定义 3.2.3 的风格，给出 n-项集合的另一种构造，并展示（如我们在命题 3.2.6 中所做的那样）它与上述构造等价。

### 6.1.5 练习 [推荐, ***]:

- 1. 定义一个函数 removenames(⊢t)，它接受一个命名上下文 Γ 和一个普通项 t（其中 FV(t) ⊆ dom(Γ)），并返回相应的无名项。
- 2. 定义一个函数 restorenamesΓ(⊢t)，它接受一个无名项 t 和一个命名上下文 Γ，并生成一个普通项。（为此，你需要为 t 中抽象所绑定的变量“编造”名称。你可以假设 Γ 中的名称两两不同，且变量名集合 V 是有序的，因此可以说“选择第一个不在 dom(Γ) 中的变量名”是有意义的。）

这对函数应满足：对于任何无名项 t，removenamesΓ(restorenamesΓ(⊢t)) = ⊢t；同样，对于任何普通项 t，restorenamesΓ(removenamesΓ(⊢t)) = t，仅在绑定变量重命名的意义下相等。

严格来说，谈论“某个 t ∈ T”没有意义——我们始终需要指定 t 可能包含多少个自由变量。但在实践中，我们通常会心中有一个固定的命名上下文 Γ；随后我们会略微滥用记法，写 t ∈ T 表示 t ∈ Tn，其中 n 是 Γ 的长度。

### 6.2 移位与替换

我们的下一项工作是在无名项上定义替换操作 ([k ↦ s]t)。为此，我们需要一个称为“移位”的辅助操作，它重新编号项中自由变量的索引。

当替换操作进入一个 \(\lambda\)-抽象之下时，例如 \([1 \mapsto s](\lambda.2)\)（即 \([x \mapsto s](\lambda.y.x)\)，假设 1 是外部上下文中 x 的索引），发生替换的上下文会比原来多一个变量；我们需要递增 s 中自由变量的索引，使它们在新上下文中仍然指向与之前相同的名称。但我们需要小心地做：不能仅仅将 s 中的每个变量索引加一，因为这也可能移位 s 内部的绑定变量。例如，如果 s = 2 (\(\lambda.0\))（即 s = z (\(\lambda.w.w\))，假设 2 是外部上下文中 z 的索引），我们需要移位 2 但不移位 0。下面的移位函数接受一个“截断”参数 c，用于控制哪些变量应被移位。它初始值为 0（表示所有变量都应被移位），并且每次移位函数穿过一个绑定器时就加一。因此，在计算 \(\uparrow_c^d(t)\) 时，我们知道项 t 来自 \(\uparrow^d\) 原始参数内部的 c 个绑定器之中。因此，t 中所有 k < c 的标识符在原始参数中是绑定的，不应被移位，而 t 中所有 k \(\ge\) c 的标识符是自由的，应被移位。

### 6.2.1 定义 [移位]: 项 t 在截断值 c 之上的 d 位移位，记作 \(\uparrow_c^d(t)\)，定义如下：

```
\uparrow_c^d(k) = \begin{cases} k & \text{if } k < c \\ k + d & \text{if } k \ge c \end{cases}
\uparrow_c^d(\lambda.t_1) = \lambda.\uparrow_{c+1}^d(t_1)
\uparrow_c^d(t_1 \, t_2) = \uparrow_c^d(t_1) \, \uparrow_c^d(t_2)
```

我们记 \(\uparrow^d(t)\) 为 \(\uparrow_0^d(t)\)。

### 6.2.2 练习 [*]:

- 1. \(\uparrow^2(\lambda.\lambda.1(0 \, 2))\) 是什么？
- 2. \(\uparrow^2(\lambda.0 \, 1(\lambda.0 \, 1 \, 2))\) 是什么？

### 6.2.3 练习 [**] -: 证明如果 t 是 n-项，则 \(\uparrow_c^d(t)\) 是 (n+d)-项。

现在我们准备好定义替换算子 [j -> s]t 了。当我们使用替换时，通常会关注替换上下文中的最后一个变量（即 j = 0），因为这是定义 β-约简操作所需的情况。然而，为了替换一个恰好是 \(\lambda\)-抽象的项中的变量 0，我们需要能够替换其主体中编号为 1 的变量。因此，替换的定义必须适用于任意变量。




## 6.2.4 定义 [替换]

将项 s 替换为项 t 中变量编号 j 的操作，记作 [j ~ s]t，定义如下：

```
[j ~ s]k   =   { s if k = j
      k otherwise
[j ~ s](\lambda.t_1) = \lambda. ([j + 1 ~ \uparrow^1(s)]t_1
[j ~ s](t_1 t_2) = ([j ~ s]t_1 [j ~ s]t_2)
```

### 6.2.5 练习 [*]: 将下列替换用法转换为无名形式，假设全局上下文是 \Gamma = a, b，并使用上述定义计算其结果。答案是否与 \S5.37 中对普通项替换的原始定义相符？

- 1. [b ~ a] (b (\lambda x.\lambda y.b))
- 2. [b ~ a] ((\lambda z.a) [b (\lambda x.b)])
- 3. [b ~ a] (\lambda b. b a)
- 4. [b ~ a] (\lambda a. b a)

### 6.2.6 练习 [**]: 证明如果 s 和 t 是 n-项且 j <= n，则 [j ~ s]t 是一个 n-项。

### 6.2.7 练习 [*]: 拿一张纸，在不查看上面替换和移位定义的情况下，重新生成它们。

### 6.2.8 练习 [推荐, ***]: 无名项上的替换定义应与我们对普通项替换的非正式定义一致。(1) 为了严格证明这种对应关系，需要证明什么理论？(2) 证明它。

### 6.3 求值

要定义无名项上的求值关系，我们需要更改的唯一一点（因为这是唯一提到变量名的地方）是 beta-约简规则，该规则现在必须使用我们新的无名替换操作。

唯一稍微微妙的一点是，约简可约式会“用掉”绑定变量：当我们将 ((\lambda x.t_{12}) v_2) 约简为 [x ~ v_2]t_{12} 时，绑定变量 x 在过程中消失。因此，我们需要重新编号替换结果中的变量，以考虑到 x 不再是上下文的一部分这一事实。例如：

(\lambda . 1 0 2) (\lambda . 0) \rightarrow 0 (\lambda . 0) 1 (而不是 1 (\lambda . 0) 2).

同样，我们需要在将 v2 替换到 t2 之前将 v2 中的变量上移一位，因为 t2 定义在比 v2 更大的上下文中。考虑到这些要点，beta-约简规则如下：

(\lambda . t12) v2 \rightarrow t^{-1} ((0 \uparrow^1 (v2))t12) (E-APPABS)

其他规则与我们之前拥有的相同（图 5-3）。

### 6.3.1 练习 [*]: 我们是否应该担心此规则中的负移位可能会创建包含负索引的格式不正确的项？

### 6.3.2 练习 [***]: De Bruijn 的原始文章实际上包含两种不同的无名项表示提案：这里介绍的 de Bruijn 索引，它将 lambda 绑定器“从内向外”编号，以及 de Bruijn 层级，它将绑定器“从外向内”编号。例如，项 \lambda x. (\lambda y. x y) x 使用 de Bruijn 索引表示为 \lambda. (\lambda . 1 0) 0，使用 de Bruijn 层级表示为 \lambda. (\lambda . 0 1) 0。精确定义这个变体，并证明使用索引和层级的项表示是同构的（即，每个都可以从另一个唯一恢复）。

## 7 lambda-演算的 ML 实现

在本章中，我们构建了一个无类型 lambda-演算的解释器，基于第 4 章中的算术表达式解释器以及第 6 章中关于变量绑定和替换的处理。

无类型 lambda-项的可执行求值器可以通过将前述定义直接翻译成 OCaml 来获得。与第 4 章一样，我们只展示核心算法，忽略词法分析、解析、打印等问题。

### 7.1 项和上下文

我们可以通过直接音译定义 6.1.2 来获得表示项抽象语法树的数据类型：

```
type term =
  | TmVar of int
  | TmAbs of term
  | TmApp of term * term
```

变量的表示是一个数字——它的 de Bruijn 索引。抽象的表示只携带抽象体的一个子项。应用携带被应用的两个子项。

然而，我们实现中实际使用的定义将携带更多信息。首先，与之前一样，用 info 类型的元素为每个项添加注释，记录该项最初被发现的文件位置，以便错误打印例程可以将用户（甚至用户的文本编辑器，自动）引导到发生错误的精确位置。

本章大部分内容研究的系统是纯无类型 lambda-演算（图 5-3）。相关的实现是无类型的。完整的无类型实现包括数字和布尔值等扩展。

```
type term =
  TmVar of info * int
| TmAbs of info * term
| TmApp of info * term * term
```

变量的表示是一个数字——它的 de Bruijn 索引。抽象的表示只携带抽象体的一个子项。应用携带被应用的两个子项。

然而，我们实现中实际使用的定义将携带更多信息。首先，与之前一样，用 info 类型的元素为每个项添加注释，记录该项最初被发现的文件位置，以便错误打印例程可以将用户（甚至用户的文本编辑器，自动）引导到发生错误的精确位置。

本章大部分内容研究的系统是纯无类型 lambda-演算（图 5-3）。相关的实现是无类型的。完整的无类型实现包括数字和布尔值等扩展。

```
type term =
  TmVar of info * int * int
| TmAbs of info * term
| TmApp of info * term * term
```

其次，为了调试目的，在每个变量节点上携带一个额外的数字作为一致性检查是有帮助的。约定是，这个第二个数字将始终包含变量出现的上下文的总长度。

```
type term =
  TmVar of info * int * int
| TmAbs of info * term
| TmApp of info * term * term
```

每当打印变量时，我们将验证这个数字是否对应于当前上下文的实际大小；如果不是，那么某个地方遗漏了移位操作。

最后一个改进也涉及打印。虽然项在内部使用 de Bruijn 索引表示，但这显然不是它们应该呈现给用户的方式：我们应该在解析过程中从普通表示转换为无名项，并在打印过程中转换回普通形式。这并不难，但我们不应该完全天真地去做（例如，为变量名生成完全新鲜的符号），因为这样打印的项中绑定变量的名称将与原始程序中的名称毫无关系。可以通过为每个抽象添加一个字符串作为绑定变量名称的提示来修复这一点。

```
type term =
  TmVar of info * int * int
| TmAbs of info * term
| TmApp of info * term * term
```

项的基本操作（特别是替换）对这些字符串不做任何花哨的处理：它们只是以原始形式携带，不检查名称冲突、变量捕获等。当打印例程需要为绑定变量生成新鲜名称时，它首先尝试使用提供的提示；如果发现与当前上下文中已使用的名称冲突，它尝试类似的名称，添加素数直到找到一个当前未被使用的名称。这确保了打印的项将与用户期望的相似，modulo 几个素数。

打印例程本身如下所示：

```
let rec printtm ctx t = match t with
  TmAbs(fi,x,tl) ->
    let (ctx',x') = pickfreshname ctx x in
    pr "(λ"; pr x'; pr " ."; printtm ctx' tl; pr ")"
  | TmApp(fi, t1, t2) ->
    pr "("; printtm ctx t1; pr " "; printtm ctx t2; pr ")"
  | TmVar(fi,x,n) ->
    if ctxlength ctx = n then
      pr (index2name fi ctx x)
    else
      pr "bad index"
```

它使用上下文数据类型，

```
type context = (string * binding) list
```

这只是字符串和相关绑定的列表。目前，绑定本身是完全平凡的

```
type binding = NameBind
```

不携带任何有趣的信息。稍后（在第 10 章），我们将引入绑定类型的其他类，这些类将跟踪与变量及其他类似信息相关的类型假设。

打印函数还依赖于几个较低级别的函数：pr 将字符串发送到标准输出流；ctxlength 返回上下文的长度；index2name 从索引查找变量的字符串名称。最有趣的一个是 pickfreshname，它接受一个上下文 ctx 和一个字符串提示 x，找到一个与 x 相似的名称 x'，使得 x' 未在 ctx 中列出，将 x' 添加到 ctx 以形成新上下文 ctx'，并将 ctx' 和 x' 作为一对返回。

书籍网站上无类型实现中实际的打印函数比这个复杂一些，考虑了两个额外问题。首先，它尽可能省略括号，遵循应用左结合且抽象体尽可能向右延伸的约定。其次，它为低级美化打印模块（OCaml Format 库）生成格式化指令，该模块决定换行和缩进。

### 7.2 移位和替换

移位（6.2.1）的定义可以几乎逐字翻译成 OCaml。





let termShift d t =
  let rec walk c t = match t with
    TmVar(fi,x,n) -> if x>=c then TmVar(fi,x+n,d+n)
                     else TmVar(fi,x,n+d)
  | TmAbs(fi,x,t1) -> TmAbs(fi, x, walk (c+1) t1)
  | TmApp(fi,t1,t2) -> TmApp(fi, walk c t1, walk c t2)
  in walk 0 t

这里的内部移位 \(t \uparrow_c^j(t)\) 通过对内部函数 walk c t 的调用来表示。由于 d 永不改变，无需将其传递给每次 walk 调用：我们只需在 walk 的变量情况中需要时使用外部绑定的 d。顶层移位 \(t \uparrow^j(t)\) 由 termShift d t 表示。（请注意，termShift 本身未标记为递归，因为它所做的只是调用一次 walk。）

同样，替换函数几乎直接来自定义 6.2.4：

let termSubst j s t =
  let rec walk c t = match t with
    TmVar(fi,x,n) -> if x==j+c then termShift c s else TmVar(fi,x,n)
  | TmAbs(fi,x,t1) -> TmAbs(fi, x, walk (c+1) t1)
  | TmApp(fi,t1,t2) -> TmApp(fi, walk c t1, walk c t2)
  in walk 0 t

这里将术语 t 中编号为 j 的变量替换为术语 s 的替换 \([j \mapsto s]t\) 写作 `termSubst j s t`。与替换的原始定义的唯一区别在于，这里我们在 `TmVar` 情况中一次性完成对 s 的所有移位，而不是每次通过绑定器时都将 s 上移一位。这意味着参数 j 在每次调用 walk 中都相同，因此我们可以从内部定义中省略它。

读者可能会注意到，`termShift` 和 `termSubst` 的定义非常相似，仅在遇到变量时采取的操作有所不同。本书网站上提供的无类型实现利用这一观察，将移位和替换操作都表示为名为 `tmap` 的更通用函数的特例。给定一个术语 t 和一个函数 onvar，`tmap onvar t` 的结果是一个与 t 形状相同的术语，其中每个变量都已被替换为对该变量调用 onvar 的结果。这种记法技巧在某些更大的演算中节省了大量枯燥的重复；§25.2 对此进行了更详细的说明。

在 λ-演算的运行语义中，使用替换的唯一场所是 β-约简规则。如前所述，该规则实际上执行多个操作：首先将要替换绑定变量的术语上移一位，然后进行替换，最后将整个结果下移一位，以考虑绑定变量已被用完的事实。以下定义封装了这一步骤序列：

let termSubstTop s t =
  termShift (-1) (termSubst 0 (termShift 1 s) t)

### 7.3 求值

与第 3 章一样，求值函数依赖于一个名为 isval 的辅助谓词：

let rec isval ctx t = match t with
  TmAbs(_,_,_) -> true
| _ -> false

单步求值函数是求值规则的直接转录，只不过我们将上下文 ctx 与术语一起传递。该参数在当前的 evall 函数中未使用，但后面一些更复杂的求值器需要它。

let rec evall ctx t = match t with
  TmApp(fi,TmAbs(_,x,t12),v2) when isval ctx v2 ->
  termSubstTop v2 t12
| TmApp(fi,v1,t2) when isval ctx v1 ->
  let t2' = evall ctx t2 in
  TmApp(fi, v1, t2')
| TmApp(fi,t1,t2) ->
  let t1' = evall ctx t1 in
  TmApp(fi, t1', t2)
| _ ->
  raise NoRuleApplies

多步求值函数与之前相同，只是多了 ctx 参数：

let rec eval ctx t =
  try let t' = evall ctx t
  in eval ctx t'
  with NoRuleApplies -> t

### 7.3.1 练习 [推荐, *** +/-]: 将此实现更改为使用练习 5.3.8 中引入的“大步”求值风格。

### 7.4 注释

本章介绍的替换处理方式，虽然足以满足本书的需求，但远非该主题的最终定论。特别是，我们的求值器中的 β-约简规则会“急切”地将参数值替换为函数体中的绑定变量。为了速度而非简单性而调优的函数式语言解释器（和编译器）采用不同的策略：不实际执行替换，而是在一个称为 _环境_ 的辅助数据结构中简单地记录绑定变量名与参数值之间的关联，该结构随正在求值的术语一起传递。当我们遇到变量时，在当前环境中查找其值。这种策略可以通过将环境视为一种 _显式替换_ 来建模——即，将替换机制从元语言移入对象语言，使其成为求值器操作的术语的 _语法_ 的一部分，而不是对术语的外部操作。显式替换最早由 Abadi、Cardelli、Curien 和 Lévy (1991a) 研究，此后已成为一个活跃的研究领域。

> 仅仅因为你实现了某样东西，并不意味着你理解它。
> ——Brian Cantwell Smith

## 第二部分

## 简单类型

## 8 类型算术表达式

在第 3 章中，我们使用了一种简单的布尔和算术表达式语言来介绍用于精确描述语法和求值的基本工具。我们现在回到这种简单语言，并为其添加静态类型。同样，类型系统本身几乎是平凡的，但它为介绍贯穿全书的概念提供了环境。

### 8.1 类型

回顾算术表达式的语法：

t ::= true          常量 true
      false         常量 false
      if t then t else t 条件表达式
      0             常量 0
      succ t        后继
      pred t        前驱
      iszero t      零测试

我们在第 3 章中看到，对术语求值要么得到一个值...

v ::= true          真值
      false         假值
      nv            数值

nv ::= 0            零值
       succ nv      后继值

本章研究的系统是布尔和数字的类型演算（图 8-2）。相应的 OCaml 实现是 tyarith。

或者在某个阶段卡住，例如到达 pred false 这样的术语，没有任何求值规则适用。

卡住的术语对应于无意义或错误的程序。因此，我们希望能够在不实际对术语求值的情况下，判断其求值肯定 *不会* 卡住。为此，我们需要能够区分结果为数值的术语（因为只有这些术语应该作为 pred、succ 和 iszero 的参数出现）和结果为布尔值的术语（因为只有这些术语应该作为条件表达式的守卫出现）。我们引入两种类型，Nat 和 Bool，以这种方式对术语进行分类。元变量 S、T、U 等将在全书中用于表示类型。

说“术语 \(\tau\) 具有类型 T”（或“\(\tau\) 属于 T”，或“\(\tau\) 是 T 的元素”）意味着 \(\tau\) “显然”求值为适当形式的值——这里的“显然”是指我们可以*静态地*看到这一点，而无需对 \(\tau\) 进行任何求值。例如，术语 if true then false else true 具有类型 Bool，而 pred (succ (pred (succ 0))) 具有类型 Nat。然而，我们对术语类型的分析将是*保守的*，仅利用静态信息。这意味着我们无法得出 if (iszero 0) then 0 else false 甚至 if true then 0 else false 这样的术语具有任何类型的结论，尽管它们的求值实际上并不会卡住。

### 8.2 类型关系

算术表达式的类型关系，写作\(\vdash t : T\)，由一组为术语分配类型的推理规则定义，总结在图 8-1 和图 8-2 中。与第 3 章一样，我们将布尔的规则和数字的规则分别放在两个不同的图中，因为以后我们有时希望分别引用它们。

图 8-1 中的规则 T-TRUE 和 T-FALSE 将类型 Bool 赋予布尔常量 true 和 false。规则 T-IF 根据子表达式的类型为条件表达式分配类型：守卫 \(t_1\) 必须求值为布尔值，而 \(t_2\) 和 \(t_3\) 必须都求值为*相同*类型的值。单个元变量 T 的两次使用表达了这样的约束：if 的结果是 then- 和 else- 分支的类型，且这可以是任何类型（要么是 Nat，要么是 Bool，或者当我们进入具有更有趣类型集的演算时，是任何其他类型）。

图 8-2 中数字的规则形式相似。T-ZERO 将类型 Nat 赋予常量 0。T-SUCC 只要 \(t_1\) 具有类型 Nat，就给形式为 succ \(t_1\) 的术语赋予类型 Nat。同样，T-PRED 和 T-ISZERO 说 pred

1. 符号 \(\in\) 经常用来代替 :。





## B [typed] 扩展 B (3-1)

| 新的语法形式 | 类型： | 新的类型规则 |
| :--- | :--- | :--- |
| T ::= ... Bool | 布尔类型 | true : Bool |
| | | false : Bool |
| | | t1 : Bool t2 : T t3 : T |
| | | if t1 then t2 else t3 : T |

(T-TRUE) (T-FALSE) (T-IF)

图 8-1: 布尔值的类型规则 (B)

## N [typed] 扩展 NB (3-2) 和 8-1

| 新的语法形式 | 类型： | 新的类型规则 |
| :--- | :--- | :--- |
| T ::= ... Nat | 自然数类型 | t1 : Nat |
| | | succ t1 : Nat |
| | | t1 : Nat |
| | | pred t1 : Nat |
| | | t1 : Nat |
| | | iszero t1 : Bool |

(T-SUCC) (T-PRED) (T-ISZERO)

0 : Nat (T-ZERO)

图 8-2: 数字的类型规则 (NB)

当其参数具有类型 Nat 时，succ 产生一个 Nat；而当其参数具有类型 Nat 时，iszero 产生一个 Bool。

#### 8.2.1 定义：形式上，算术表达式的类型关系是项与类型之间满足图 8-1 和 8-2 中所有规则实例的最小二元关系。如果存在某个 T 使得 t : T，则称项 t 是可类型化的（或良好类型化的）。

在推理类型关系时，我们常常会做出诸如“如果形式为 succ t1 的项具有任何类型，则它具有类型 Nat”这样的陈述。以下引理为我们提供了这种形式的基本陈述集，每条都直接对应相关类型规则的结构。

## 8.2.2 引理 [类型关系的反演]：

- 1. 如果 true : R，则 R = Bool。
- 2. 如果 false : R，则 R = Bool。
- 3. 如果 if t1 then t2 else t3 : R，则 t1 : Bool，t2 : R，且 t3 : R。
- 4. 如果 0 : R，则 R = Nat。
- 5. 如果 succ t1 : R，则 R = Nat 且 t1 : Nat。
- 6. 如果 pred t1 : R，则 R = Nat 且 t1 : Nat。
- 7. 如果 iszero t1 : R，则 R = Bool 且 t1 : Nat。

证明：直接源自类型关系的定义。

反演引理有时被称为类型关系的 *生成引理*，因为，给定一个有效的类型陈述，它展示了如何生成该陈述的证明。反演引理直接导出了一个计算项类型的递归算法，因为它告诉我们，对于每种语法形式的项，如何从其子项的类型计算其类型（如果它有类型的话）。我们将在第 9 章详细讨论这一点。

## 8.2.3 练习 [* ->]：证明每个良好类型化项的子项都是良好类型化的。

在 §3.5 中，我们介绍了求导推导的概念。同样，一个 *类型推导* 是类型规则实例构成的树。类型关系中的每个对 (t, T) 都由一个以 t : T 为结论的类型推导所证明。例如，以下是类型陈述 "if iszero 0 then 0 else pred 0 : Nat" 的推导树：

![](img/98337557cb307c5c7d8819675d41a501_117_0.png)

换句话说，*语句* 是关于程序类型的正式断言，*类型规则* 是语句之间的蕴含关系，*推导* 是基于类型规则的演绎。

## 8.2.4 定理 [类型唯一性]：每个项 t 最多只有一个类型。也就是说，如果 t 是可类型化的，则其类型是唯一的。此外，仅有一个由图 8-1 和 8-2 中的推理规则构建的该类型推导。

证明：对 t 进行直接的结构归纳，对每种情况使用反演引理的相应子句（加上归纳假设）。

在本章所处理的简单类型系统中，每个项都有一个单一类型（如果它有任何类型的话），并且总是只有一个见证此事实的推导树。稍后——例如，当我们在第 15 章讨论具有子类型的类型系统时——这两个属性都将被放宽：一个单一项可能具有多种类型，并且一般来说，可能有多种方式来推导给定项具有给定类型的陈述。

类型关系的属性通常通过对推导树进行归纳来证明，就像求导关系的属性通常通过对求导推导进行归纳来证明一样。我们将在下一节开始看到许多关于类型推导归纳的示例。

### 8.3 安全性 = 进展 + 保持

这个类型系统或任何其他类型系统最基本的属性是安全性（也称为健全性）：良好类型化的项不会“出错”。我们已经选择了如何形式化项“出错”的含义；它意味着到达一个“卡住状态”（定义 3.5.15），该状态不被指定为最终值，但求导规则没有告诉我们下一步该做什么。那么，我们想知道的是，良好类型化的项不会卡住。我们分两步展示这一点，通常称为进展定理和保持定理。

进展：良好类型化的项不是卡住的（要么它是一个值，要么它可以根据求导规则进行一步求导）。

保持：如果一个良好类型化的项进行一步求导，那么结果项也是良好类型化的。

这些属性共同告诉我们，良好类型化的项在求导过程中永远不会到达卡住状态。

为了进展定理的证明，记录关于类型 Bool 和 Nat 的规范形式的可能形状（即这些类型的良好类型化值）的几个事实是很方便的。

### 8.3.1 引理 [规范形式]：

- 1. 如果 v 是类型 Bool 的值，那么 v 要么是 true，要么是 false。
- 2. 如果 v 是类型 Nat 的值，那么 v 是根据图 3-2 中的语法的一个数值。

证明：对于部分 (1)，根据图 3-1 和 3-2 中的语法，这种语言可以有四种形式：true、false、0 和 succ nv，其中 nv 是一个数值。前两种情况立即给出了所需的结果。后两种情况不可能发生，因为我们假设 v 具有类型 Bool，而反演引理的第 4 和 5 条告诉我们 0 和 succ nv 只能具有类型 Nat，而不是 Bool。部分 (2) 类似。

### 8.3.2 定理 [进展]：假设 t 是一个良好类型化的项（即，对于某个 T，t : T）。那么要么 t 是一个值，要么存在某个 t' 使得 t -> t'。

证明：通过对 t : T 的推导进行归纳。T-TRUE、T-FALSE 和 T-ZERO 情况是直接的，因为在这些情况下 t 是一个值。对于其他情况，我们如下论证。

情况 T-IF：t = if t1 then t2 else t3，t1 : Bool，t2 : T，t3 : T。根据归纳假设，要么 t1 是一个值，要么存在某个 t1' 使得 t1 -> t1'。如果 t1 是一个值，那么规范形式引理（8.3.1）保证它必须是 true 或 false，在这种情况下，要么 E-IFTRUE 要么 E-IFFALSE 适用于 t。另一方面，如果 t1 -> t1'，那么根据 T-IF，t -> if t1' then t2 else t3。

情况 T-SUCC：t = succ t1，t1 : Nat。根据归纳假设，要么 t1 是一个值，要么存在某个 t1' 使得 t1 -> t1'。如果 t1 是一个值，那么根据规范形式引理，它必须是一个数值，在这种情况下 t 也是。另一方面，如果 t1 -> t1'，那么根据 E-SUCC，succ t1 -> succ t1'。

情况 T-PRED：t = pred t1，t1 : Nat。根据归纳假设，要么 t1 是一个值，要么存在某个 t1' 使得 t1 -> t1'。如果 t1 是一个值，那么根据规范形式引理，它必须是一个数值，即要么是 0，要么是某个 nv1 的 succ nv1，并且要么 E-PREDZERO 要么 E-PREDSUCC 适用于 t。另一方面，如果 t1 -> t1'，那么根据 E-PRED，pred t1 -> pred t1'。

情况 T-ISZERO：t = iszero t1，t1 : Nat。类似。

对于这个系统，类型在求导过程中被保留的证明也相当直接。

### 8.3.3 定理 [保持]：如果 t : T 且 t -> t'，那么 t' : T。

证明：通过对 t : T 的推导进行归纳。在归纳的每一步，我们假设所需属性对所有子推导都成立（即，如果 s : S 且 s -> s'，那么 s' : S，每当 : S 是由当前推导的一个子推导证明时），并通过对推导中最后一条规则进行情况分析来继续。（我们只展示了一部分情况；其他情况类似。）

情况 T-True：t = true，T = Bool。如果推导中的最后一条规则是 T-TRUE，那么根据该规则的形式，我们知道 t 必须是常量 true 且 T 必须是 Bool。但此时 t 是一个值，因此不可能存在任何 t' 使得 t -> t'，定理的要求被空虚地满足。

情况 T-If：t = if t1 then t2 else t3，t1 : Bool，t2 : T，t3 : T。如果推导中的最后一条规则是 T-IF，那么根据该规则的形式，我们知道 t 必须具有 if t1 then t2 else t3 的形式，对于某些 t1、t2 和 t3。我们还必须具有结论为 t1 : Bool、t2 : T 和 t3 : T 的子推导。现在，查看左侧带有 if 的求导规则（图 3-1），我们发现有三条规则可以推导 t -> t'：E-IFTRUE、E-IFFALSE 和 E-IF。我们分别考虑每种情况（省略 E-FALSE 情况，它与 E-TRUE 类似）。

子情况 E-IfTrue：t1 = true，t' = t2。如果 t -> t' 是使用 E-IFTRUE 推导的，那么根据该规则的形式，我们看到 t1 必须是 true，结果项 t' 是第二个子表达式 t2。这意味着我们完成了，因为我们知道（根据 T-IF 情况的假设）t2 : T，这正是我们需要的。

子情况 E-If：t1 -> t1'，t' = if t1' then t2 else t3。根据 T-IF 情况的假设，我们有一个原始类型推导的子推导，其结论是 t1 : Bool。我们可以将归纳假设应用于这个子推导，得到 t1' : Bool。将此与（根据 T-IF 情况的假设）t2 : T 和 t3 : T 的事实结合起来，我们可以应用规则 T-IF 得出结论 if t1' then t2 else t3 : T，即 t' : T。

情况 T-Zero：t = 0，T = Nat。不可能发生（与上面 T-TRUE 出于相同的原因）。

情况 T-Succ：t = succ t1，T = Nat，t1 : Nat。通过检查图 3-2 中的求导规则，我们发现只有一条规则 E-SUCC 可以用于推导 t -> t'。该规则的形式告诉



证明 t₁ → t₁'。由于我们还知道 t₁ : Nat，可以应用归纳假设得到 t₁' : Nat，从而得到 succ t₁' : Nat，即 t' : T，通过应用规则 T-Succ。

### 8.3.4 练习 [★★]: 重构此证明，使其基于求值推导进行归纳，而非基于类型推导。

保存定理常被称为主体归约（或主体求值）——其直觉在于，类型语句 t : T 可被视为一个句子，“t 具有类型 T”。术语 t 是该句子的主语，而主体归约性质则表明，该句子的真值在主语归约下得以保持。

与类型唯一性不同（后者在某些类型系统中成立而不在另一些中），进展性和保存性将是我们考虑的所有类型系统的基本要求。⁴

### 8.3.5 练习 [★]: 求值规则 E-PREDZERO（图 3-2）有些反直觉：我们可能会觉得，零的前驱应该是未定义的，而不是被定义为零。我们能否仅通过从单步求值的定义中移除该规则来实现这一点？

### 8.3.6 练习 [★★, 推荐]: 在了解主体归约性质后，合理地会怀疑相反的性质——主体扩展——是否也成立。是否总是如此：如果 t → t' 且 t' : T，那么 t : T？如果是，请证明。如果不是，请给出反例。

### 8.3.7 练习 [推荐, ★★]: 假设我们的求值关系以大步风格定义，如练习 3.5.17 所示。类型安全的直观属性应如何形式化？

### 8.3.8 练习 [推荐, ★★]: 假设我们的求值关系被扩展，包含将无意义的术语归约到显式错误状态的规则，如练习 3.5.16 所示。现在类型安全应如何形式化？

> 从无类型到有类型宇宙的道路已在许多不同领域被多次走过，且大多出于相同原因。——Luca Cardelli 和 Peter Wegner (1985)

4. 存在一些语言，其中这些性质不成立，但仍可被视为类型安全。例如，如果我们以小步风格形式化 Java 的运行语义（Flatt, Krishnamurthi, and Felleisen, 1998a; Igarashi, Pierce, and Wadler, 1999），此处给出的类型保存形式将失效（详情见第 19 章）。然而，这应被视为形式化的产物，而非语言本身的缺陷，因为它在语义的大步表述中，例如，会消失。

## 9 简单类型 lambda 演算

本章介绍了我们在本书余下部分将要研究的类型语言家族中最基础的成员：Church (1940) 和 Curry (1958) 的简单类型 lambda 演算。

### 9.1 函数类型

在第 8 章中，我们为算术表达式引入了一个带有两种类型的简单静态类型系统：Bool，对求值结果为布尔值的术语进行分类；Nat，对求值结果为数字的术语进行分类。不属于这两种类型的“类型错误”术语包括所有在求值过程中进入卡住状态的术语（例如，if 0 then 1 else 2），以及一些在求值过程中表现正常但我们的静态分类过于保守的术语（例如，if true then 0 else false）。

假设我们想要为一种语言构建类似的类型系统，该语言将布尔值（为简洁起见，本章将忽略数字）与纯 lambda 演算的原语相结合。也就是说，我们希望为变量、抽象和应用引入类型规则，这些规则（a）保持类型安全——即，满足类型保存和进展定理，8.3.2 和 8.3.3——并且（b）不过于保守——即，它们应为我们实际关心的大多数程序分配类型。

当然，由于纯 lambda 演算是图灵完备的，我们无法对这些原语给出精确的类型分析。例如，无法可靠地确定如下程序

```
if <long and tricky computation> then true else (\x.x)
```

是产生布尔值还是函数，而不实际运行那段长而复杂的计算并查看它是产生 true 还是 false。但一般来说，那段长而复杂的计算甚至可能发散，任何试图精确预测其结果的类型检查器也将随之发散。

本章研究的系统是带有布尔值（8-1）的简单类型 lambda 演算（图 9-1）。相关的 OCaml 实现是 fullSimple。

要将布尔值的类型系统扩展到包含函数，我们显然需要添加一种对求值结果为函数的术语进行分类的类型。作为初步近似，让我们称此类型为 ->。如果我们添加一个类型规则

```
λx. t : ->
```

为每个 λ-抽象赋予类型 ->，我们可以将 λx. x 这样的简单术语和 if true then (λx. true) else (λx. λy. y) 这样的复合术语都分类为产生函数。

但这种粗略分析显然过于保守：像 λx. true 和 λx. λy. y 这样的函数被归入同一类型 ->，忽略了这样一个事实：将第一个应用于 true 会产生布尔值，而将第二个应用于 true 则会产生另一个函数。一般来说，为了为应用的结果赋予有用的类型，我们需要知道左侧的更多信息，而不仅仅是它是一个函数：我们需要知道该函数返回什么类型。此外，为了确保函数在被调用时行为正确，我们需要跟踪它期望什么类型的参数。为了跟踪这些信息，我们用形式为 T1 -> T2 的无限类型族替换了裸类型 ->，每种类型对期望参数类型为 T1 并返回类型为 T2 结果的函数进行分类。

#### 9.1.1 定义：类型 Bool 上的简单类型集由以下文法生成：

```
T ::=
    Bool          types:
    T -> T        type of booleans
                  type of functions
```

类型构造符 -> 是右结合的——也就是说，表达式 T1 -> T2 -> T3 表示 T1 -> (T2 -> T3)。

例如，Bool -> Bool 是将布尔参数映射到布尔结果的函数的类型。(Bool -> Bool) -> (Bool -> Bool) —— 或者，等价地，(Bool -> Bool) -> Bool -> Bool —— 是将布尔到布尔的函数作为参数并将其作为结果返回的函数的类型。

### 9.2 类型关系

为了为像 λx. t 这样的抽象赋予类型，我们需要计算当抽象应用于某个参数时会发生什么。接下来出现的问题是：我们如何知道要期望什么类型的参数？有两种可能的回答：要么我们可以简单地用参数的预期类型来标注 \(\lambda\)-抽象，要么我们可以分析抽象的主体以查看参数是如何被使用的，并尝试从中推断它应该具有什么类型。目前，我们选择第一种替代方案。我们将不再只写 \(\lambda x.t\)，而是写 \(\lambda x:T_1.t_2$，其中绑定变量上的标注告诉我们假设参数将是类型 \(T_1\)。

一般来说，在术语中使用类型标注来帮助指导类型检查器的语言称为显式类型语言。要求类型检查器推断或重建此信息的语言称为隐式类型语言。（在 \(\lambda\)-演算文献中，类型赋值系统这一术语也被使用。）本书大部分内容将集中于显式类型语言；隐式类型在第 22 章中探讨。

一旦我们知道抽象的参数类型，函数结果的类型显然就是主体 \(t_2\) 的类型，其中 \(t_2\) 中出现的 x 被假设表示类型 \(T_1\) 的术语。这种直觉由以下类型规则捕获：

\(\frac{\Gamma, x:T_1 \vdash t_2 : T_2}{\Gamma \vdash \lambda x:T_1.t_2 : T_1 \to T_2}$ (T-ABS)

由于术语可能包含嵌套的 \(\lambda\)-抽象，我们通常需要讨论多个这样的假设。这将类型关系从二元关系 \(\vdash t : T$ 变为三元关系 \(\Gamma \vdash t : T$，其中 \(\Gamma\) 是关于 t 中自由变量类型的一组假设。

形式上，类型上下文（也称为类型环境）\(\Gamma$ 是变量及其类型的序列，而“逗号”运算符通过在右侧添加新绑定来扩展 \(\Gamma$。空上下文有时写作 \(\emptyset$，但通常我们只需省略它，写作 \(\vdash t : T$，表示“在空假设集下，闭合术语 t 具有类型 T”。

为了避免新绑定与 \(\Gamma$ 中可能已出现的任何绑定之间的混淆，我们要求变量名 x 被选择为与 \(\Gamma$ 绑定的变量互不相同。由于我们的约定是，由 \(\lambda$-抽象绑定的变量可以在方便时重命名，如果需要，通过重命名绑定变量总是可以满足此条件。因此，\(\Gamma$ 可以被视为从变量到其类型的有限函数。遵循这种直觉，我们写 \(dom(\Gamma)$ 表示由 \(\Gamma$ 绑定的变量集合。

类型抽象的规则具有一般形式

\(\frac{\Gamma, x:T_1 \vdash t_2 : T_2}{\Gamma \vdash \lambda x:T_1.t_2 : T_1 \to T_2}$ (T-ABS)

其中前提在结论的假设基础上添加了一个更多的假设。

变量的类型规则也直接从上述讨论中得出：一个变量具有我们当前假设它具有的任何类型。





x:T ∈ Γ
---------------- (T-VAR)
Γ ⊢ x : T

前提 x:T ∈ Γ 读作“Γ 中为 x 假设的类型是 T。”

最后，我们需要一个针对应用的类型规则。

```
Γ ⊢ t₁ : T₁₁→T₁₂   Γ ⊢ t₂ : T₁₁
-------------------------------- (T-APP)
Γ ⊢ t₁ t₂ : T₁₂
```

如果 t₁ 求值为一个将 T₁₁ 中的参数映射到 T₁₂ 中结果的函数（在假设其自由变量所代表的值具有 Γ 中为它们假设的类型的前提下），并且 t₂ 求值为 T₁₁ 中的一个结果，那么将 t₁ 应用于 t₂ 的结果将是类型 T₁₂ 的一个值。

布尔常量和条件表达式的类型规则与之前相同（图 8-1）。不过，请注意，条件规则中的元变量 T

```
Γ ⊢ t₁ : Bool   Γ ⊢ t₂ : T   Γ ⊢ t₃ : T
--------------------------------------- (T-IF)
Γ ⊢ if t₁ then t₂ else t₃ : T
```

现在可以实例化为任何函数类型，从而允许我们为分支为函数的条件表达式进行类型检查：

```
if true then (λx:Bool. x) else (λx:Bool. not x);
```

- (λx:Bool. x) : Bool → Bool

这些类型规则在图 9-1 中进行了总结（同时也包含语法和求值规则，以求完整）。图中高亮区域指示了相对于无类型 λ-演算的新内容——包括新规则和添加到旧规则中的新部分。与我们对布尔值和数字所做的一样，我们将完整演算的定义分成了两部分：图中所示的完全没有基类型的 *纯* 简单类型 λ-演算，以及针对布尔值的单独规则集（我们已经在图 8-1 中见过，当然，必须为该图中的每个类型判断添加上下文 Γ）。

我们经常使用符号 λ₋ 来指代简单类型 λ-演算（我们对具有不同基类型集合的系统使用相同的符号）。

### 9.2.1 练习 [*]: 完全没有基类型的 *纯* 简单类型 λ-演算实际上是 *退化* 的，因为它根本没有类型正确的项。为什么？☐

λ₋ 的类型规则实例可以组合成 *推导树*，就像我们对类型化算术表达式所做的那样。例如，下面是一个推导，证明项 (λx:Bool.x) true 在空上下文中具有类型 Bool。

- 1. 从现在起，展示与实现示例交互的示例将同时显示结果及其类型（当它们显而易见时，有时会被省略）。

```
Syntax
t ::= x | λx:T. t | t t
terms: variable abstraction application
v ::= λx:T. t
values: abstraction value
T ::= T → T
types: type of functions
Γ ::= ∅ | Γ, x:T
contexts: empty context term variable binding

Evaluation
t₁ → t₁'
───────── (E-APP1)
t₁ t₂ → t₁' t₂

t₂ → t₂'
───────── (E-APP2)
v₁ t₂ → v₁ t₂'

(λx:T₁₁. t₁₂) v₂ → [x → v₂]t₁₂ (E-APPABS)

Typing
x:T ∈ Γ
─────── (T-VAR)
Γ ⊢ x : T

Γ, x:T₁ ⊢ t₂ : T₂
───────────────── (T-ABS)
Γ ⊢ λx:T₁. t₂ : T₁ → T₂

Γ ⊢ t₁ : T₁₁ → T₁₂   Γ ⊢ t₂ : T₁₁
───────────────────────────────── (T-APP)
Γ ⊢ t₁ t₂ : T₁₂
```

图 9-1：纯简单类型 λ-演算（λ₋）

```
x:Bool ∈ x:Bool
----------------- T-VAR
x:Bool ⊢ x : Bool

x:Bool ⊢ x : Bool
----------------- T-ABS
⊢ λx:Bool.x : Bool→Bool

----------------- T-APP
⊢ (λx:Bool.x) true : Bool
```

### 9.2.2 练习 [*]: 通过绘制推导树，证明以下项具有指示的类型：

- 1. f:Bool→Bool ⊢ f (if false then true else false) : Bool

- 2. f:Bool→Bool ⊢ λx:Bool. f (if x then false else x) : Bool→Bool

### 9.2.3 练习 [*]: 找到一个上下文 Γ，使得项 f x y 具有类型 Bool。你能给出所有此类上下文集合的简单描述吗？

### 9.3 类型的性质

与第 8 章一样，在证明类型安全之前，我们需要开发一些基本引理。其中大部分与我们之前看到的类似——我们只需要为类型关系添加上下文，并为 λ-抽象、应用和变量的每个新证明添加子句。唯一的重大新要求是类型关系的 *替换引理*（引理 9.3.8）。

首先，一个 *反演引理* 记录了关于类型推导如何构建的一系列观察：每种语法形式的子句告诉我们，“如果这种形式的项类型正确，那么其子项必须具有这些形式的类型...”

### 9.3.1 引理 [类型关系的反演]:

- 1. 如果 Γ ⊢ x : R，则 x : R ∈ Γ。
- 2. 如果 Γ ⊢ λx:T₁ . t₂ : R，则存在某个 R₂ 使得 R = T₁ → R₂，且 Γ, x:T₁ ⊢ t₂ : R₂。
- 3. 如果 Γ ⊢ t₁ t₂ : R，则存在某个类型 T₁₁，使得 Γ ⊢ t₁ : T₁₁ → R 且 Γ ⊢ t₂ : T₁₁。
- 4. 如果 Γ ⊢ true : R，则 R = Bool。
- 5. 如果 Γ ⊢ false : R，则 R = Bool。
- 6. 如果 Γ ⊢ if t₁ then t₂ else t₃ : R，则 Γ ⊢ t₁ : Bool 且 Γ ⊢ t₂, t₃ : R。

证明。直接从类型关系的定义得出。

### 9.3.2 练习 [推荐, ***]: 是否存在上下文 Γ 和类型 T，使得 Γ ⊢ x : T？如果存在，给出 Γ 和 T 并展示 Γ ⊢ x : T 的类型推导；如果不存在，请证明。

在 §9.2 中，我们选择了演算的显式类型表示，以简化类型检查的工作。这涉及在函数抽象的绑定变量上添加类型注解，但除此之外不再添加。从什么意义上说这“足够？”一个答案由“唯一类型”定理提供，该定理告诉我们，类型正确的项与其类型推导是一一对应的：类型推导可以从项中唯一地恢复（当然，反之亦然）。事实上，这种对应如此直接，以至于从某种意义上说，项和推导之间几乎没有区别。

### 9.3.3 定理 [类型的唯一性]: 在给定的类型上下文 Γ 中，一个项 t（其所有自由变量都在 T 的定义域中）最多只有一种类型。也就是说，如果一个项可以进行类型检查，那么其类型是唯一的。此外，由生成类型关系的推理规则构建的这种类型只有一个推导。

证明：练习。证明实际上非常直接，几乎无话可说；但写出一些细节是关于类型关系证明“设置”的良好练习。

在本书后面将看到的许多类型系统中，项与推导之间这种简单的对应关系不再成立：一个单一的项将被赋予许多类型，而每种类型都将由许多类型推导来证明。在这些系统中，通常需要大量工作来证明类型推导可以从项中有效地恢复。

接下来，规范形式引理告诉我们各种类型的值的可能形状。

### 9.3.4 引理 [规范形式]:

- 1. 如果 v 是类型 Bool 的值，那么 v 要么是 true，要么是 false。
- 2. 如果 v 是类型 T₁ → T₂ 的值，那么 v = λx:T₁ . t₂。

证明：直接。（与算术表达式的规范形式引理证明类似，8.3.1。）

使用规范形式引理，我们可以证明一个与定理 8.3.2 类似的进展定理。定理的陈述需要做一个小的改变：我们只关心 _闭_ 项，即没有自由变量的项。对于开放项，进展定理实际上会失败：像 `f true` 这样的项是范式，但不是值。然而，这种失败并不代表语言的缺陷，因为完整的程序——我们实际关心求值的项——始终是闭项。

### 9.3.5 定理 [进展]: 假设 t 是一个闭的、类型正确的项（即，对于某个 T，⊢ t : T）。那么，要么 t 是一个值，要么存在某个 t' 使得 t → t'。

证明：对类型推导进行直接归纳。布尔常量和条件的情况与类型化算术表达式的进展证明（8.3.2）完全相同。变量情况不可能发生（因为 t 是闭项）。抽象情况是直接的，因为抽象是值。唯一有趣的情况是应用，其中 t = t₁ t₂，且 ⊢ t₁ : T₁₁ → T₁₂ 和 ⊢ t₂ : T₁₁。根据归纳假设，要么 t₁ 是一个值，要么它可以进行一步求值，t₂ 也是如此。如果 t₁ 可以进行一步，则规则 E-APP1 适用于 t。如果 t₁ 是一个值且 t₂ 可以进行一步，则规则 E-APP2 适用。最后，如果 t₁ 和 t₂ 都是值，则规范形式引理告诉我们 t₁ 具有形式 λx:T₁₁ . t₁₂，因此规则 E-APPABS 适用于 t。





我们的下一项工作是证明求值保持类型。我们首先要为类型关系陈述几个“结构引理”。这些引理本身并不特别有趣，但将允许我们在后续证明中对类型推导进行一些有用的操作。

第一个结构引理告诉我们，可以按需要置换上下文中的元素，而不会改变其下可推导的类型语句集合。回顾（第101页）上下文中的所有绑定必须具有不同的名称，并且每当我们向上下文添加绑定时，都默认假设绑定名称与已绑定的所有名称都不同（如有需要，使用公约5.3.4重命名新名称）。

### 9.3.6 LEMMA [PERMUTATION]

如果 \(\Gamma \vdash t : T\) 且 \(\Delta\) 是 \(\Gamma\) 的一个置换，则 \(\Delta \vdash t : T\)。而且，后者推导的深度与前者相同。

证明：对类型推导进行直接归纳。

### 9.3.7 LEMMA [WEAKENING]

如果 \(\Gamma \vdash t : T\) 且 \(x \notin dom(\Gamma)\)，则 \(\Gamma, x:S \vdash t : T\)。而且，后者推导的深度与前者相同。

证明：对类型推导进行直接归纳。

利用这些技术引理，我们可以证明类型关系的一个关键属性：当变量被适当类型的项替换时，良好类型性得以保持。类似的引理在编程语言的安全性证明中扮演着如此普遍的角色，以至于它常常被称为“替换引理”。

### 9.3.8 LEMMA [PRESERVATION OF TYPES UNDER SUBSTITUTION]

如果 \(\Gamma, x:S \vdash t : T\) 且 \(\Gamma \vdash s : S\)，则 \(\Gamma \vdash [x \mapsto s]t : T\)。

证明：对陈述 \(\Gamma, x:S \vdash t : T\) 的推导进行归纳。对于给定的推导，我们根据证明中使用的最终类型规则进行分情况讨论。最有趣的情况是变量和抽象的情况。

情况 T-Var：t = z，其中 z:T \(\in\) (\(\Gamma\), x:S)

需要考虑两种子情况，取决于 z 是 x 还是另一个变量。如果 z = x，则 [x \mapsto s]z = s。所需结果即为 \(\Gamma \vdash s : S\)，它是引理的假设之一。否则，[x \mapsto s]z = z，所需结果立即成立。

- 2. 或者，等价地，根据 t 的可能形状进行分情况讨论，因为每个语法构造器都有且只有一个类型规则。

```
Case T-ABS: t = \lambda y:T_2 . t_1
           T = T_2 \to T_1
           \Gamma, x:S, y:T_2 \vdash t_1 : T_1
```

根据公约5.3.4，我们可以假设 x \neq y 且 y \notin FV(s)。对给定的子推导使用置换，得到 \Gamma, y:T_2, x:S \vdash t_1 : T_1。对另一个给定的推导 (\Gamma \vdash s : S) 使用弱化，得到 \Gamma, y:T_2 \vdash s : S。现在，根据归纳假设，\Gamma, y:T_2 \vdash [x \mapsto s]t_1 : T_1。根据 T-ABS，\Gamma \vdash \lambda y:T_2 . [x \mapsto s]t_1 : T_2 \to T_1。但这正是所需的结果，因为根据替换的定义，[x \mapsto s]t = \lambda y:T_2 . [x \mapsto s]t_1。

```
Case T-APP: t = t_1 t_2
           \Gamma, x:S \vdash t_1 : T_2 \to T_1
           \Gamma, x:S \vdash t_2 : T_2
           T = T_1
```

根据归纳假设，\Gamma \vdash [x \mapsto s]t_1 : T_2 \to T_1 且 \Gamma \vdash [x \mapsto s]t_2 : T_2。根据 T-APP，\Gamma \vdash [x \mapsto s]t_1 [x \mapsto s]t_2 : T，即 \Gamma \vdash [x \mapsto s](t_1 t_2) : T。

```
Case T-TRUE: t = true
           T = Bool
```

那么 [x \mapsto s]t = true，所需结果 \Gamma \vdash [x \mapsto s]t : T 立即成立。

```
Case T-FALSE: t = false
           T = Bool
```

类似。

```
Case T-IF: t = if t_1 then t_2 else t_3
           \Gamma, x:S \vdash t_1 : Bool
           \Gamma, x:S \vdash t_2 : T
           \Gamma, x:S \vdash t_3 : T
```

三次应用归纳假设得到

- \Gamma \vdash [x \mapsto s]t_1 : Bool
- \Gamma \vdash [x \mapsto s]t_2 : T
- \Gamma \vdash [x \mapsto s]t_3 : T

结果由此通过 T-IF 得出。

使用替换引理，我们可以证明类型安全性的另一半——求值保持良好类型性。

### 9.3.9 THEOREM [PRESERVATION]

如果 \(\Gamma \vdash t : T\) 且 \(t \to t'\)，则 \(\Gamma \vdash t' : T\)。

证明：练习 [推荐，***]。结构与算术表达式类型保持定理（8.3.3）的证明非常相似，只是使用了替换引理。

### 9.3.10 EXERCISE [RECOMMENDED, **]:

在练习8.3.6中，我们研究了我们简单的类型算术表达式演算中的主体扩展属性。它是否对简单类型λ演算的“函数部分”成立？也就是说，假设 t 不包含任何条件表达式。\(t \to t'\) 和 \(\Gamma \vdash t' : T\) 是否蕴含 \(\Gamma \vdash t : T\)？

## 9.4 Curry-Howard 对应关系

“→”类型构造器伴随两种类型规则：

- 1. 引入规则（T-Abs），描述如何创建该类型的元素，以及
- 2. 消去规则（T-App），描述如何使用该类型的元素。

当引入形式（Λ）是消去形式（应用）的直接子项时，结果是一个可约式——一个计算机会。

引入形式和消去形式的术语在讨论类型系统时经常很有用。当我们在书中后面讨论更复杂的系统时，我们将看到每个考虑的类型构造器都有类似的关联引入和消去规则模式。

### 9.4.1 EXERCISE [*]:

图8-1中类型Bool的哪些规则是引入规则，哪些是消去规则？图8-2中类型Nat的规则呢？

引入/消去术语源于类型理论与逻辑之间的联系，称为Curry-Howard对应关系或Curry-Howard同构（Curry和Feys，1958；Howard，1980）。简言之，其思想是，在建构逻辑中，命题P的证明由P的具体证据组成。Curry和Howard注意到，这种证据具有强烈的计算感。例如，命题P → Q的证明可以被视为一种机械过程，给定P的证明，构造Q的证明——或者，如果你愿意，是对P的证明进行抽象得到的Q的证明。类似地，命题P ∧ Q的证明由P的证明和Q的证明组成。这一观察导致了以下对应关系：

- 3. 经典逻辑与建构逻辑的显著区别在于，后者省略了诸如排中律之类的证明规则，排中律认为对于每个命题Q，要么Q成立，要么¬Q成立。要在建构逻辑中证明 Q ∨ ¬Q，我们必须提供Q或¬Q的证据。

| 逻辑 | 编程语言 |
| :--- | :--- |
| 命题 | 类型 |
| 命题 P → Q | 类型 P → Q |
| 命题 P ∧ Q | 类型 P × Q（参见§11.6） |
| 命题 P 的证明 | 类型 P 的项 t |
| 命题 P 可证明 | 类型 P 被居住（由某个项） |

根据这一观点，简单类型λ演算的一个项是与其类型对应的逻辑命题的证明。计算——λ项的归约——对应于通过截头消去进行证明简化的逻辑操作。Curry-Howard对应关系也被称为*命题即类型*类比。关于这一对应关系的详细讨论可以在许多地方找到，包括Girard、Lafont和Taylor（1989）、Gallier（1993）、Sørensen和Urzyczyn（1998）、Pfenning（2001）、Goubault-Larrecq和Mackie（1997）以及Simmons（2000）。

Curry-Howard对应关系的美妙之处在于，它并不局限于特定的类型系统和一个相关的逻辑——恰恰相反，它可以扩展到大量的类型系统和逻辑。例如，System F（第23章），其参数多态涉及对类型的量化，精确对应于允许对命题进行量化的二阶建构逻辑。System F_\omega（第30章）对应于高阶逻辑。事实上，这一对应关系常被用于在两个领域之间转移新发展。因此，Girard的*线性逻辑*（1987）催生了*线性类型系统*的概念（Wadler，1990，Wadler，1991，Turner、Wadler和Mossin，1995，Hodas，1992，Mackie，1994，Chirimar、Gunter和Riecke，1996，Kobayashi、Pierce和Turner，1996，以及许多其他人），而*模态逻辑*已被用于帮助设计*部分求值*和*运行时代码生成*的框架（参见Davies和Pfenning，1996，Wickline、Lee、Pfenning和Davies，1998，以及那里引用的其他来源）。

## 9.5 擦除与类型化

在图9-1中，我们直接在简单类型项上定义了求值关系。虽然类型注解在求值中不起作用——我们不进行任何运行时检查来确保函数被应用于适当类型的参数——但在求值过程中，我们确实将这些注解随项一起携带。

大多数全功能编程语言的编译器实际上避免在运行时携带注解：它们在类型检查期间（以及在更复杂的编译器中，在代码生成期间）使用，但不会出现在



程序的编译形式。实际上，程序在求值之前会被转换回无类型形式。这种语义风格可以使用一个擦除函数来形式化，该函数将简单类型化的术语映射到相应的无类型术语。

### 9.5.1 定义：简单类型化术语 t 的擦除定义如下：

- erase(x) = x
- erase(λx:T₁ . t₂) = λx . erase(t₂)
- erase(t₁ t₂) = erase(t₁) erase(t₂)

当然，我们期望简单类型化演算语义的两种表述方式实际上是一致的：无论是直接对类型化术语求值，还是先擦除再对底层无类型术语求值，都无关紧要。这一期望由以下定理形式化，其口号为“求值与擦除可交换”，其含义是这些操作可以按任意顺序执行——先求值再擦除得到的术语与先擦除再求值得到的术语相同：

### 9.5.2 定理：

- 1. If t --> t' under the typed evaluation relation, then erase(t) --> erase(t').
- 2. If erase(t) --> m' under the typed evaluation relation, then there is a simply typed term t' such that t --> t' and erase(t') = m'.

证明：对求值推导进行简单的归纳。

由于我们在此考虑的“并发症”如此简单直接，定理 9.5.2 显而易见到近乎平凡。然而，对于更有趣的语言和更有趣的编译器，它成为一个相当重要的属性：它告诉我们，一种“高层”语义（直接用程序员编写的语言来表达）与语言实现实际使用的另一种低层求值策略是一致的。

由擦除函数引发的另一个有趣问题是：给定一个无类型 λ-术语 m，我们能否找到一个擦除为 m 的简单类型化术语 t？

### 9.5.3 定义：无类型 λ-演算中的一个术语 m 被称作在 Δ 中可类型化，如果存在某个简单类型化术语 t、类型 T 和上下文 Γ，使得 erase(t) = m 且 Γ ⊢ t : T。

我们将在第 22 章中更详细地回到这一点，届时我们将考虑与 λ... 密切相关的类型重构主题。

## 9.6 库里风格 vs. 丘奇风格

我们已经看到，简单类型化 λ-演算的语义可以有两种不同的表述方式：一种是直接定义在简单类型化演算语法上的求值关系，另一种是编译到无类型演算并加上无类型术语上的求值关系。这两种风格的一个重要共同点是，在两种风格中，讨论术语 t 的行为都是有意义的，无论 t 是否实际类型正确。这种语言定义形式通常被称为“库里风格”。我们首先定义术语，然后定义展示其行为方式的语义，最后给出一个拒绝某些我们不喜欢其行为的术语的类型系统。语义优先于类型。

组织语言定义的一种截然不同的方式是：先定义术语，然后识别类型正确的术语，最后仅为这些术语提供语义。在这些所谓的丘奇风格系统中，类型优先于语义：我们甚至从不提出“类型不正确的术语的行为是什么？”这个问题。的确，严格来说，在丘奇风格系统中我们实际求值的是类型推导，而不是术语。（有关此问题的示例，参见 §15.6。）

从历史上看，隐式类型化的 λ-演算表述通常采用库里风格，而丘奇风格表述仅常见于显式类型化系统。这导致了一些术语混淆：在描述显式类型化语法时有时会使用“丘奇风格”，而在描述隐式类型化时则使用“库里风格”。

## 9.7 注释

简单类型化 λ-演算在 Hindley 和 Seldin (1986) 中有所研究，并在 Hindley 的专著 (1997) 中有更详细的阐述。

## 10 简单类型的 ML 实现

将 $\lambda_\text{...}$ 作为 ML 程序的具体实现遵循与我们在第 7 章中实现无类型 λ-演算相同的思路。主要的新增内容是一个名为 `typeof` 的函数，用于计算给定上下文中给定术语的类型。不过，在介绍它之前，我们需要一些用于操作上下文的底层机制。

### 10.1 上下文

回顾第 7 章（第 85 页），上下文只是变量名和绑定的配对列表：

```
type context = (string * binding) list
```

在第 7 章中，我们仅在解析和打印过程中使用上下文来在术语的命名形式和无名形式之间进行转换。为此，我们只需要知道变量的名称；绑定类型被定义为一个不携带任何信息的平凡单构造函数数据类型：

```
type binding = NameBind
```

为了实现类型检查器，我们需要使用上下文来携带关于变量的类型假设。我们通过向绑定类型添加一个名为 `VarBind` 的新构造函数来支持这一点：

```
type binding =
| NameBind
| VarBind of ty
```

此处描述的实现对应于带有布尔值（8-1）的简单类型化 λ-演算（图 9-1）。本章代码可在 Web 仓库的 `simplebool` 实现中找到。

每个 VarBind 构造函数都为相应的变量携带一个类型假设。除了 VarBind 之外，我们还保留旧的 NameBind 构造函数，以方便解析和打印函数（它们不关心类型假设）。（另一种实现策略是定义两种完全不同的上下文类型——一种用于解析和打印，另一种用于类型检查。）

类型检查函数使用一个名为 addbinding 的函数来用新的变量绑定 (x,bind) 扩展上下文 ctx；由于上下文表示为列表，addbinding 本质上只是 cons：

```
let addbinding ctx x bind = (x,bind)::ctx
```

相反，我们使用函数 getTypeFromContext 从上下文 ctx 中提取与特定变量 i 关联的类型假设（文件信息 fi 用于在 i 超出范围时打印错误消息）：

```
let getTypeFromContext fi ctx i =
  match getbinding fi ctx i with
  VarBind(tyT) -> tyT
  | _ -> error fi
    ("getTypeFromContext: Wrong kind of binding for variable "
     ^ (index2name fi ctx i))
```

模式匹配提供了一些内部一致性检查；在正常情况下，getTypeFromContext 应始终在 i 绑定实际上是 VarBind 的上下文中调用。不过，在后续章节中，我们将添加其他形式的绑定（特别是类型变量的绑定），并且 getTypeFromContext 可能会被错误类型的变量调用。在这种情况下，它使用底层 error 函数打印一条消息，并向其传递一个 info，以便它可以报告错误发生的文件位置。

```
val error : info -> string -> 'a
```

error 函数的结果类型是变量类型 'a，它可以实例化为任何 ML 类型（这很合理，因为它无论如何都不会返回：它打印一条消息并停止程序）。在这里，我们需要假设 error 的结果是 ty，因为这是 match 的另一个分支返回的类型。

请注意，我们按索引查找类型假设，因为术语在内部以无名形式表示，变量表示为数值索引。getbinding 函数只是在给定上下文中查找第 i 个绑定：

```
val getbinding : info -> context -> int -> binding
```

其定义可在图书网站的 simplebool 实现中找到。

### 10.2 术语和类型

类型的语法直接从图 8-1 和 9-1 的抽象语法转录为 ML 数据类型。

```
type ty =
| TyBool
| TyArr of ty * ty
```

术语的表示与我们用于无类型 λ-演算（第 84 页）的相同，只是在 TmAbs 子句中添加了类型注解。

```
type tm =
| TmTrue of info
| TmFalse of info
| TmIf of info * tm * tm * tm
| TmVar of info * int * int
| TmAbs of info * string * ty * tm
| TmApp of info * tm * tm
```

### 10.3 类型检查

类型检查函数 typeof 可以被视为对 λ→ 类型规则（图 8-1 和 9-1）的直接翻译，或者更准确地说，是对反演引理（9.3.1）的转录。第二种观点更准确，因为正是反演引理告诉我们，对于每种语法形式，要使该形式的术语类型正确必须满足哪些条件。类型规则告诉我们，某些形式的术语在特定条件下是类型正确的，但通过查看单个类型规则，我们永远无法得出某个术语不是类型正确的结论，因为总有可能使用另一条规则来对该术语进行类型化。（目前，这可能看起来是一种无区别的差异，因为反演引理直接从类型规则得出。然而，在后续系统中，证明反演引理所需的工作比在 λ→ 中更多，这种差异变得重要。）

```
let rec typeof ctx t =
match t with
TmTrue(fi) ->
TyBool
```



```
| TmFalse(fi) ->
  TyBool
| TmIf(fi,t1,t2,t3) ->
  if (=) (typeof ctx t1) TyBool then
    let ty2 = typeof ctx t2 in
    if (=) ty2 (typeof ctx t3) then ty2
    else error fi "arms of conditional have different types"
  else error fi "guard of conditional not a boolean"
| TmVar(fi,_,_) -> getTypeFromContext ctx xi
| TmAbs(fi,x,tyT1,t2) ->
  let ctx' = addbinding ctx x (VarBind(tyT1)) in
  let ty2 = typeof ctx' t2 in
  TyArr(tyT1, ty2)
| TmApp(fi,t1,t2) ->
  let tyT1 = typeof ctx t1 in
  let tyT2 = typeof ctx t2 in
  (match tyT1 with
   TyArr(tyT11,tyT12) ->
    if (=) tyT2 tyT11 then tyT12
    else error fi "parameter type mismatch"
   | _ -> error fi "arrow type expected")
```

这里值得提及几个关于 OCaml 语言的细节。首先，OCaml 相等运算符 = 被写在括号中，因为我们是在前缀位置使用它，而不是其通常的中缀位置，以便与以后版本的 typeof 进行比较，在那些版本中比较类型的操作需要比简单相等更精细的东西。其次，相等运算符对复合值计算结构相等，而非指针相等。也就是说，表达式

```
let t = TmApp(t1,t2) in
let t' = TmApp(t1,t2) in
(==) t t'
```

保证会产生 true，尽管绑定到 t 和 t' 的两个 TmApp 实例是在不同时间分配的，并且在内存中位于不同的地址。

## 11 简单扩展

简单类型 lambda 演算具有足够的结构，使其理论特性变得有趣，但它还远不是一门编程语言。在本章中，我们开始通过引入许多熟悉的特性来缩小与更常见语言之间的差距，这些特性在类型层面具有直接的处理方法。贯穿本章的一个重要主题是 *派生形式* 的概念。

### 11.1 基础类型

每种编程语言都提供多种 *基础类型*——即数字、布尔值或字符等简单、非结构化值的集合——以及用于操作这些值的适当原始操作。我们已经详细考察了自然数和布尔值；语言设计师想要的任意多其他基础类型都可以以完全相同的方式添加。

除了 Bool 和 Nat，我们在本书其余部分的示例中偶尔会使用基础类型 String（例如 "hello"）和 Float（例如 3.14159）来增加趣味性。

出于理论目的，抽离特定基础类型及其操作的细节，而仅仅假设我们的语言配备了一组 *未解释* 或 *未知* 的基础类型 A，且对它们完全没有原始操作，这通常很有用。这只需将 A 的元素（由元变量 A 表示）包含在类型集合中即可实现，如图 11-1 所示。我们使用字母 A 表示基础类型，而不是 B，以避免与符号 B 混淆，我们使用 B 来表示给定系统中存在布尔值。A 可以被视为代表 *原子类型*——这是基础类型的另一个常用名称，因为就类型系统而言，它们没有内部结构。

![](img/98337557cb307c5c7d8819675d41a501_141_0.png)

图 11-1：未解释的基础类型

就类型系统而言。我们将使用 A、B、C 等作为基础类型的名称。请注意，就像我们之前对变量和类型变量所做的那样，我们同时将 A 用作基础类型和表示基础类型的元变量，依赖上下文来告诉我们在特定情况下指的是哪一个。

未解释的类型有什么用处吗？当然有用。尽管我们无法直接命名其元素，但仍可以绑定范围在基础类型元素上的变量。例如，函数¹

```
λx:A. x;
```

<fun> : A → A

是 A 上元素的恒等函数，无论这些元素是什么。同样，

```
λx:B. x;
```

<fun> : B → B

是 B 上的恒等函数，而

```
λf:A→A. λx:A. f(f(x));
```

<fun> : (A→A) → A → A

是一个函数，它对某个给定函数 f 在参数 x 上的行为重复两次。

### 11.2 单元类型

另一个有用的基础类型，尤其是在 ML 语言家族中，是单元类型 Unit，如图 11-2 所示。与前一节中的未解释基础类型不同，这种类型以

| 新的语法形式 | 术语： | 新的类型规则 |
| :--- | :--- | :--- |
| t ::= ... | 常量 unit | Γ ⊢ unit : Unit |
| unit | | (T-UNIT) |
| v ::= ... | 值： | 新的派生形式 |
| unit | 常量 unit t | t₁;t₂ def = (λx:Unit.t₂) t₁ |
| | | where x ∉ FV(t₂) |
| T ::= ... | 类型： | |
| Unit | 单元类型 | |

图 11-2：单元类型

最简单的方式被解释；我们显式引入一个单一元素——术语常量 unit（写作小写 u）——以及一个使 unit 成为 Unit 元素的类型规则。我们还将 unit 添加到计算的可能结果值集合中——实际上，unit 是对类型 Unit 的表达式求值的唯一可能结果。

即使在纯函数式语言中，类型 Unit 也并非完全没有趣味，但它的主要应用在于具有副作用的语言，例如对引用单元的赋值——这是一个我们将在第 13 章再次讨论的话题。在这些语言中，我们关心的通常是表达式的副作用，而不是其结果；Unit 是此类表达式的适当结果类型。

这种 Unit 的用法类似于 C 和 Java 等语言中 void 类型的角色。void 名称暗示与空类型 Bot（参见 §15.4）有关联，但 void 的实际用法更接近我们的 Unit。

### 11.3 派生形式：顺序执行和通配符

在具有副作用的语言中，按顺序求值两个或多个表达式通常很有用。顺序记法 t₁;t₂ 的效果是求值 t₁，丢弃其平凡的结果，然后继续求值 t₂。

> 2. 读者可能会喜欢下面这个小谜题：
> 练习 [***]：存在一种在仅具有基础类型 unit t 的简单类型 lambda 演算中构造项 t₁, t₂, ... 序列的方法，使得对于每个 n，项 tₙ 的大小最多为 O(n)，但到达范式至少需要 O(2ⁿ) 步求值？

实际上，有两种不同的方式来形式化顺序执行。一种是遵循我们对其他语法形式所使用的相同模式：将 t1;t2 添加为术语语法中的新选项，然后添加两个求值规则

```
t₁ -> t₁'
---------------- (E-SEQ)
t₁;t₂ -> t₁';t₂
unit;t₂ -> t₂ (E-SEQNEXT)
```

和一个类型规则

```
Γ ⊢ t₁ : Unit   Γ ⊢ t₂ : T₂
------------------------------------- (T-SEQ)
Γ ⊢ t₁;t₂ : T₂
```

来捕获 ; 的预期行为。

形式化顺序执行的另一种方法是简单地将 t1;t2 视为术语 (\x:Unit.t2) t1 的缩写，其中变量 x 被选择为新鲜的——即，不同于 t2 的所有自由变量。

从程序员的角度来看，直观上很清楚这两种顺序执行的表述方式是等价的：顺序执行的高级类型和求值规则可以从 t1;t2 作为 (\x:Unit.t2) t1 的缩写中推导出来。这种直观对应关系可以通过论证类型和求值行为都与缩写的展开“交换”来更正式地捕捉。

#### 11.3.1 定理 [顺序执行是派生形式]

写 λ^E（“E”表示外部语言）表示具有 Unit 类型、顺序执行构造以及规则 E-Seq、E-SeqNext 和 T-Seq 的简单类型 lambda 演算，并写 λ^I（“I”表示内部语言）表示仅具有 Unit 的简单类型 lambda 演算。

令 e ∈ λ^E - λ^I 为详细化函数，它通过将每个 t1;t2 出现替换为 (\x:Unit.t2) t1（每次 x 都被选择为新鲜）来从外部语言翻译到内部语言。现在，对于 λ^E 中的每个项 t，我们有

- t |--_E t' 当且仅当 e(t) |--_I e(t')
- Γ |--_E t : T 当且仅当 Γ |--_I e(t) : T

其中 λ^E 和 λ^I 的求值和类型关系分别用 E 和 I 标注，以表明是哪一个。

证明：每个“当且仅当”的每个方向都通过对 t 的结构进行直接归纳。

定理 11.3.1 证明了我们使用“派生形式”这一术语的合理性，因为它表明顺序执行构造的类型和求值行为可以



源自更基本的抽象和应用操作。将排序等特性作为派生形式而非完整的语言结构来引入的优势在于，我们可以扩展表面语法（即程序员实际用于编写程序的语言），而无需为必须证明类型安全等定理的内部语言增加任何复杂性。对语言特性描述进行因式分解的方法已经可以在 Algol 60 报告（Naur et al., 1963）中找到，并且在许多较新的语言定义中被大量使用，尤其是 Standard ML 的定义（Milner, Tofte, 和 Harper, 1990; Milner, Tofte, Harper, 和 MacQueen, 1997）。

派生形式通常被称为语法糖，遵循 Landin 的说法。将派生形式替换为其较低级别的定义称为去糖化。

后面示例中将用到的另一个派生形式是变量绑定器的“通配符”约定。经常会发生（例如，在由排序去糖化生成的项中）我们想要编写一个“虚拟”lambda抽象，其中参数变量在抽象体中实际上并未使用。在这种情况下，为绑定变量显式选择一个名称很烦人；相反，我们希望用通配符绑定器 _ 来替换它。也就是说，我们将写 λ _:S. t 来缩写 λx:S. t，其中 x 是 t 中未出现的某个变量。

- 11.3.2 练习 [*]：为通配符抽象给出类型和求值规则，并证明它们可以从上述缩写推导出来。

### 11.4 归属

后面经常会用到的另一个简单特性是能够显式地为给定项指定特定类型（即，在程序文本中记录该项具有该类型的断言）。我们写“t as T”表示“项 t，我们为其指定类型 T”。该结构的类型规则 T-Ascribe（参见图 11-3）仅验证所指定的类型 T 确实是 t 的类型。求值规则 E-Ascribe 同样简单直接：它只是丢弃归属，让 t 照常求值。

在编程中，归属在许多情况下都很有用。一种常见情况是文档。读者有时很难跟踪大型复合表达式中子表达式的类型。谨慎使用归属可以使此类程序更容易遵循。同样，在特别复杂的表达式中，作者甚至可能也不清楚所有子表达式的类型。适当添加一些归属是澄清程序员思路的好方法。事实上，归属有时是定位令人困惑的类型错误来源的宝贵辅助手段。

归属的另一个用途是控制复杂类型的打印。本书中用于检查示例的类型检查器——以及名称以前缀 full 开头的伴随 OCaml 实现——提供了一种简单机制，用于为长或复杂的类型表达式引入缩写。（其他实现中省略了缩写机制，以使它们更易于阅读和修改。）例如，

```
UU = Unit-Unit;
```

这使得 UU 在后面成为 Unit-Unit 的缩写。凡是出现 UU 的地方，都理解为 Unit-Unit。例如，我们可以写：

```
(\lambda f:UU. f unit) (\lambda x:Unit. x);
```

在类型检查期间，这些缩写会根据需要自动展开。相反，类型检查器会尽可能折叠缩写。（具体来说，每次计算子项的类型时，它们会检查该类型是否与当前定义的任何缩写完全匹配，如果是，则用缩写替换该类型。）这通常能给出合理的结果，但偶尔我们可能希望类型以不同方式打印，要么是因为简单的匹配策略导致类型检查器错过折叠缩写的机会（例如，在允许记录类型字段的系统中，它不会识别 {a:Bool, b:Nat} 与 {b:Nat, a:Bool} 可互换），要么是出于其他原因希望类型以不同方式打印。例如，

```
\lambda f:\text{Unit} \rightarrow \text{Unit}. f;
```

- > <fun> : (Unit -> Unit) -> UU

缩写 UU 在函数结果中被折叠，但在其参数中未被折叠。如果我们希望类型打印为 UU -> UU，可以更改抽象上的类型注解

```
\lambda f:\text{UU}. f;
```

- > <fun> : UU -> UU

或者为整个抽象添加归属：

```
(\lambda f:\text{Unit} \rightarrow \text{Unit}. f) \text{as UU} \rightarrow \text{UU};
```

- > <fun> : UU -> UU

当类型检查器处理归属 t as T 时，它会展开 T 中的任何缩写，同时检查 t 是否具有类型 T，但随后会原样返回 T 本身作为归属的类型。使用归属来控制类型打印的方式与本书实现的工程方式有些特定。在功能齐全的编程语言中，缩写和类型打印机制要么是不必要的（例如 Java，按构造所有类型都由短名称表示——参见第 19 章），要么是与语言紧密集成的（例如 OCaml——参见 Rémy 和 Vouillon, 1998; Vouillon, 2000）。

§15.5 将更详细讨论的归属的最后一个用途是作为抽象机制。在给定项 t 可能具有多种不同类型的系统中（例如，具有子类型的系统），归属可以用来“隐藏”其中一些类型，方法是告诉类型检查器将 t 视为仅具有较小类型集。归属与强制类型转换之间的关系也在 §11.5.5 中讨论。

![](img/98337557cb307c5c7d8819675d41a501_145_0.png)

### 图 11-3：归属

#### 11.4.1 练习 [推荐，★★]：(1) 展示如何将归属表述为派生形式。证明此处给出的“官方”类型和求值规则在某种意义上与你的定义相对应。(2) 假设，我们没有给出一对求值规则 E-ASCRIBE 和 E-ASCRIBE1，而是给出了一个“急切”规则

```
t_1 as T -> t_1 (E-ASCRIBEAGER)
```

它在一遇到归属就将其丢弃。归属仍可被视为派生形式吗？

| 新语法形式 | 项：let 绑定 |
|---|---|
| t ::= ... | |
| let x=t in t | |
| 新求值规则 | |
| t -> t' | t1 -> t1' |
| let x=v1 in t2 -> [x |-> v1] t2 (E-LetV) | let x=t1 in t2 -> let x=t1' in t2 (E-Let) |
| | 新类型规则 |
| | Gamma |- t : T |
| | Gamma |- t1 : T1, Gamma, x:T1 |- t2 : T2 |
| | Gamma |- let x=t1 in t2 : T2 (T-Let) |

### 图 11-4：Let 绑定

### 11.5 Let 绑定

编写复杂表达式时，为其某些子表达式命名通常很有用——既可以避免重复，也可以提高可读性。大多数语言都提供一种或多种方法。例如，在 ML 中，我们写 let x=t1 in t2 表示“求值表达式 t1，并将名称 x 绑定到所得值，同时对 t2 进行求值。”

我们的 let 绑定器（如图 11-4 所示）遵循 ML 的做法，采用按值求值顺序，即 let 绑定项必须完全求值后，才能开始对 let 体求值。类型规则 T-Let 告诉我们，let 的类型可以通过计算 let 绑定项的类型、用带有此类型的绑定扩展上下文，然后在此丰富的上下文中计算体的类型来计算，而体的类型即为整个 let 表达式的类型。

#### 11.5.1 练习 [推荐，***]：let 练习类型检查器（可在本书网站上找到）是 let 表达式的不完整实现：提供了基本的解析和打印函数，但 eval1 和 typeof 函数中缺少 TmLet 的子句（取而代之的是匹配一切并因断言失败而崩溃程序的虚拟子句）。完成它。

let 也可以定义为派生形式吗？可以，正如 Landin 所示；但细节比我们对排序和归属所做的要微妙一些。乍一看，很明显我们可以使用抽象和应用的组合来实现 let 绑定的效果：

```
let x=t1 in t2 def = (λx:T1. t2) t1
```





但请注意，这个缩写的右侧包含类型注解 T₁，而左侧并没有出现。也就是说，如果我们将派生形式想象为在某个编译器的解析阶段进行去语法糖处理，那么我们需要问：解析器如何知道应该在去语法糖后的内部语言项的 λ 上生成 T₁ 作为类型注解。

当然，答案是这些信息来自类型检查器！我们只需通过计算 t₁ 的类型就能发现所需的类型注解。更正式地说，这告诉我们，let 构造器是一种与我们迄今所见略有不同的派生形式：我们不应将其视为项上的去语法糖转换，而应将其视为类型推导的转换（或者，如果你愿意，视为由类型检查器用其分析结果装饰的项的转换），它将涉及 let 的推导

```
...
...
Γ ⊢ t₁ : T₁   Γ, x:T₁ ⊢ t₂ : T₂
-------------------------------- T-LET
Γ ⊢ let x=t₁ in t₂ : T₂
```

到使用抽象和应用的形式：

```
...
Γ, x:T₁ ⊢ t₂ : T₂
------------------ T-ABS
Γ ⊢ λx:T₁.t₂ : T₁→T₂   ...   Γ ⊢ t₁ : T₁
--------------------------------------------------- T-APP
Γ ⊢ (λx:T₁.t₂) t₁ : T₂
```

因此，let 比我们见过的其他派生形式“少派生一些”：我们可以通过去语法糖来推导其求值行为，但其类型行为必须内置于内部语言中。

在第 22 章中，我们将看到不将 let 视为派生形式的另一个原因：在具有 Hindley-Milner（即基于统一的）多态性的语言中，let 构造会被类型检查器特殊处理，类型检查器利用它来对多态定义进行泛化，以获得无法通过普通 λ-抽象和应用来模拟的类型。

### 11.5.2 练习 [**]. 将 let 定义为派生形式的另一种方法可能是通过“立即执行”它来进行去语法糖处理——即，将 let x=t₁ in t₂ 视为替换后主体 [x |-> t₁]t₂ 的缩写。这是个好主意吗？□

### 图 11-5: 对子

```
New syntactic forms       terms:
t ::= ...                 pair
                          {t1, t2}    first projection
                          t.1         second projection
                          t.2
v ::= ...                 values:
                          {v, v}      pair value
T ::= ...                 types:
                          T1 x T2     product type

New evaluation rules
{v1, v2}.1 -> v1          (E-PAIRBETA1)
{v1, v2}.2 -> v2          (E-PAIRBETA2)
t1 -> t1'
t1.1 -> t1'.1             (E-PROJ1)

t1 -> t1'
t1.2 -> t1'.2             (E-PROJ2)

t1 -> t1'
{t1, t2} -> {t1', t2}     (E-PAIR1)
{t1, t2} -> {t1, t2'}

t2 -> t2'
{v1, t2} -> {v1, t2'}     (E-PAIR2)

New typing rules
|- t1 : T1   |- t2 : T2
----------------------- (T-PAIR)
|- {t1, t2} : T1 x T2

|- t1 : T11 x T12
----------------- (T-PROJ1)
|- t1.1 : T11

|- t1 : T11 x T12
----------------- (T-PROJ2)
|- t1.2 : T12
```

### 11.6 对子

大多数编程语言提供多种构建复合数据结构的方式。其中最简单的是值的对子，或者更一般地说是元组。本节我们讨论对子，然后在 §11.7 和 §11.8 中讨论更一般的元组和带标记的记录。

对子的形式化几乎简单到不值得讨论——到本书这一节，阅读图 11-5 中的规则应该和阅读传达相同信息的英文描述一样容易。然而，让我们简要地看一下定义的各个部分，以强调其中的共同模式。

将对子添加到简单类型 lambda 演算中，涉及添加两种新的项形式——配对，写作 {t1, t2}，以及投影，写作 t.1 表示从 t 中取第一个投影，t.2 表示取第二个投影——再加上一个新的类型构造子 T1 × T2，称为 T1 和 T2 的乘积（有时也称为笛卡尔积）。对子使用花括号⁴书写，以强调其与 §11.8 中记录的联系。

在求值方面，我们需要几条新规则来指定对子和投影的行为。E-PAIRBETA1 和 E-PAIRBETA2 规定，当一个完全求值的对子遇到第一个和第二个投影时，结果是相应的分量。E-PROJ1 和 E-PROJ2 允许在投影下进行归约，当被投影的项尚未完全求值时。E-PAIR1 和 E-PAIR2 求对子的各个部分：先求左边的部分，然后——当左边出现一个值时——再求右边的部分。

这些规则中元变量 v 和 t 的使用产生的顺序强制对子采用从左到右的求值策略。例如，复合项

- {pred 4, if true then false else false}.1
- {3, if true then false else false}.1
- {3, false}.1
- 3

我们还需要在值的定义中添加一个新子句，规定 {v1, v2} 是一个值。对子值的各个分量本身必须是值，这一事实确保了作为参数传递给函数的对子会在函数体开始执行之前被完全求值。例如：

- (λx:Nat × Nat. x.2) (pred 4, pred 5)
- (λx:Nat × Nat. x.2) (3, pred 5)
- (λx:Nat × Nat. x.2) (3,4)
- {3,4}.2
- 4

对子和投影的类型规则很简单。引入规则 T-PAIR 表示，如果 t1 具有类型 T1 且 t2 具有类型 T2，则 {t1, t2} 具有类型 T1 × T2。相反，消除规则 T-PROJ1 和 T-PROJ2 告诉我们，如果 t1 具有乘积类型 T11 × T12（即，它将求值为一个对子），那么来自此对子的投影的类型分别是 T11 和 T12。

3. 完整的实现实际上并不提供这里描述的配对语法，因为元组更通用。

### 图 11-6: 元组

```
New syntactic forms
t ::= ... {t_i}^{i \in 1..n} ... t.i
v ::= ... {v_i}^{i \in 1..n}
T ::= ... {T_i}^{i \in 1..n}
New evaluation rules
t -> t'
{v_i}^{i \in 1..n} . j -> v_j (E-PROJTUPLE)
terms: tuple projection
values: tuple value
types: tuple type
... (E-PROJ)
... (E-TUPLE)
New typing rules:
for each i Gamma |- t_i : T_i
-------------------------------- (T-TUPLE)
Gamma |- {t_i}^{i \in 1..n} : {T_i}^{i \in 1..n}
Gamma |- t_1 : {T_i}^{i \in 1..n}
-------------------------------- (T-PROJ)
Gamma |- t_1 . j : T_j
```

### 11.7 元组

将上一节的二元乘积推广到 n 元乘积（通常称为元组）很容易。例如，{1, 2, true} 是一个包含两个数字和一个布尔值的 3 元组。其类型写作 {Nat, Nat, Bool}。

这种推广的唯一代价是，为了形式化系统，我们需要发明统一描述任意元数结构的记法；这样的记法总是有些棘手，因为严谨性与可读性之间存在着不可避免的张力。我们写 {t_i}^{i \in 1..n} 表示 n 个项 t_1 到 t_n 的元组，并写 {t_i}^{i \in 1..n} 表示其类型。注意，这里 n 允许为 0；在这种情况下，范围 1..n 为空，{t_i}^{i \in 1..n} 为 {}，即空元组。另外，注意裸值（如 5）与单元素元组（如 {5}）之间的区别：对后者我们可以合法执行的唯一操作是投影其第一个分量。

图 11-6 形式化了元组。该定义与乘积的定义（图 11-5）类似，只是每条配对规则都已推广到 n 元情况，而每对第一和第二投影规则已变成从元组进行任意投影的单一规则。唯一值得特别注释的规则是 E-TUPLE，它结合并推广了图 11-5 中的 E-PAIR1 和 E-PAIR2 规则。用自然语言来说，它表示，如果我们有一个元组，其中字段 j 左侧的所有字段都已归约为值，那么该字段可以进一步求值一步，从 t_j 到 t'_j。同样，元变量的使用强制执行从左到右的求值策略。

### 11.8 记录

### 图 11-7: 记录

```
New syntactic forms
t ::= ...
{l_i = t_i}^{i \in 1..n}
t.j
terms: record projection
v ::= ...
{l_i = v_i}^{i \in 1..n}
values: record value
T ::= ...
{l_i : T_i}^{i \in 1..n}
types: type of records
New evaluation rules
{l_j = v_j}^{i \in 1..n} . t_j -> v_j (E-ProjRcd)

t_j -> t'_j
t_1 ... t_n
{l_1 : T_1 ... l_n : T_n} (E-Proj)

t_j -> t'_j
{l_i = v_i}^{i \in 1..n-1}, l_j = t_j, l_k = t_k ... (E-Rcd)

New typing rules
|- t : T
for each i |- t_i : T_i
|- {l_i = t_i}^{i \in 1..n} : {l_i : T_i}^{i \in 1..n} (T-Rcd)

|- t_1 : {l_i : T_i}^{i \in 1..n}
|- t_1 . l_j : T_j (T-Proj)
```

从 n 元元组到带标记的记录的推广同样简单直接。我们只需为每个字段 t_i 加上一个标签 l，该标签取自某个预定义的集合 L。例如，{x=5} 和 {partno=5524, cost=30.27} 都是记录值；它们的类型分别是 {x:Nat} 和 {partno:Nat, cost:Float}。我们要求给定记录项或类型中的所有标签都互不相同。

记录的规则给出于图 11-7。唯一值得注意的规则是 E-ProjRcd，我们在其中依赖一个略显非正式的约定。该规则应理解为：如果 {l_i = v_i}^{i \in 1..n} 是一个记录，且 l_j 是其第 j 个字段的标签，那么 {l_i = v_i}^{i \in 1..n} . l_j 在一步中求值为第 j 个值 v_j。这个约定（以及我们在 E-ProjTuple 中使用的类似约定）可以通过以更显式的形式重新表述规则来消除；然而，就可读性而言，代价将相当高。

#### 11.8.1 练习 [* +-]: 以更显式的方式编写 E-ProjRcd，以便比较。





请注意，相同的“特征符号”，()，出现在元组和积的定义左上角的特征列表中。确实，我们可以将元组视为记录的一种特例，只需允许标签集合同时包含字母标识符和自然数字即可。然后，当记录的第 i 个字段的标签为 i 时，我们省略该标签。例如，我们将 {Bool,Nat,Bool} 视为 {1:Bool, 2:Nat, 3:Bool} 的缩写。（这种约定实际上允许我们混合命名字段和位置字段，将 {a:Bool,Nat,c:Bool} 写为 {a:Bool, 2:Nat,c:Bool} 的缩写），不过这在实践中可能并不十分有用。事实上，许多语言出于更务实的原因，在表示法上保持元组和记录的区别：它们由编译器以不同方式实现。

编程语言对记录字段顺序的处理各不相同。在许多语言中，记录值和记录类型中字段的顺序都不影响语义——也就是说，术语 {partno=5524, cost=30.27} 和 {cost=30.27, partno=5524} 具有相同的含义和相同的类型，可以写作 {partno:Nat, cost:Float} 或 {cost:Float, partno:Nat}。我们的介绍选择了另一种方案：{partno=5524, cost=30.27} 和 {cost=30.27, partno=5524} 是不同的记录值，其类型分别为 {partno:Nat, cost:Float} 和 {cost:Float, partno:Nat}。在第 15 章中，我们将采用更宽松的顺序观点，引入一种子类型关系，其中类型 {partno:Nat, cost:Float} 和 {cost:Float, partno:Nat} 是等价的——每个都是另一个的子类型——因此一种类型的术语可以在期望另一种类型的任何上下文中使用。（在存在子类型的情况下，有序记录和无序记录之间的选择对性能有重要影响；这些将在 §15.6 中进一步讨论。不过，一旦我们决定采用无序记录，是从一开始就将记录视为无序，还是将字段原始地视为有序，然后给出允许忽略顺序的规则，这纯粹是个人偏好的问题。我们在这里采用后一种方法，因为它使我们能够讨论两种变体。）

### 11.8.2 练习 [***]：在我们对记录的介绍中，投影操作用于一次提取记录的一个字段。许多高级编程语言提供了一种替代的模式匹配语法，可以一次提取所有字段，从而使某些程序能够以更简洁的方式表达。模式通常也可以嵌套，从而可以轻松地从复杂的嵌套数据结构中提取部分内容。

```
New syntactic forms
p ::= x
   | {l_i = p_i^{i \in 1..n}}
variable pattern
record pattern
t ::= ...
   | let p = t in t
terms:
pattern binding
Matching rules:
match(x, v) = [x \mapsto v] (M-VAR)

for each i match(p_i, v_i) = \sigma_i
match({l_i = p_i^{i \in 1..n}}, {l_i = v_i^{i \in 1..n}})
= \sigma_1 \circ ... \circ \sigma_n (M-RCD)

New evaluation rules
t --> t'
let p = v_1 in t_2 --> match(p, v_1) t_2 (E-LETV)
t_1 --> t'_1
let p = t_1 in t_2 --> let p = t'_1 in t_2 (E-LET)
```

模式匹配的计算规则推广了图 11-4 中的 let 绑定规则。它依赖于一个辅助的“匹配”函数，给定模式 p 和值 v，该函数要么失败（表示 v 与 p 不匹配），要么产生一个替换，将 p 中出现的变量映射到 v 的相应部分。例如，match({x, y}, {5, true}) 产生替换 [x \mapsto 5, y \mapsto true]，match({x, {x, true}}) 产生 [x \mapsto {5, true}]，而 match({x}, {5, true}) 失败。E-LETV 使用 match 为 p 中的变量计算适当的替换。

match 函数本身由一组单独的推理规则定义。规则 M-VAR 表示变量模式总是成功，返回将变量映射到被匹配的整个值的替换。规则 M-RCD 表示，要将记录模式 {l_i = p_i^{i \in 1..n}} 与具有相同长度和相同标签的记录值 {l_i = v_i^{i \in 1..n}} 进行匹配，我们分别将每个子模式 p_i 与相应的值 v_i 匹配以获得替换 \sigma_i，并通过组合所有这些替换来构建最终结果替换。（我们要求模式中不应出现同一变量多次，因此这种替换的组合就是它们的并集。）

展示如何为该系统添加类型。

- 1. 为新构造给出类型规则（在此过程中，如有必要，可对语法进行任何你认为需要的更改）。
- 2. 为整个演算的类型保持和进展性草拟证明。（无需展示完整证明——只需按正确顺序给出所需引理的陈述。）

### New syntactic forms

```
t ::= ...
  | inl t           tagging (left)
  | inr t           tagging (right)
  | case t of inl x => t | inr x => t   case

v ::= ...
  | inl v           tagged value (left)
  | inr v           tagged value (right)

T ::= ...
  | T+T             sum type
```

```
t0 --> t0'
-----------------------------------
case t0 of inl x1 => t1 | inr x2 => t2
--> case t0' of inl x1 => t1 | inr x2 => t2
(E-CASE)
```

```
t1 --> t1'
------------------
inl t1 --> inl t1'
(E-INL)

t1 --> t1'
------------------
inr t1 --> inr t1'
(E-INR)
```

### New evaluation rules

```
t --> t'
```

```
case (inl v0) of inl x1 => t1 | inr x2 => t2
--------------------------------------------- (E-CASEINL)
--> [x1 |-> v0]t1

case (inr v0) of inl x1 => t1 | inr x2 => t2
--------------------------------------------- (E-CASEINR)
--> [x2 |-> v0]t2
```

### New typing rules

```
Gamma |- t1 : T1
------------------- (T-INL)
Gamma |- inl t1 : T1+T2

Gamma |- t1 : T2
------------------- (T-INR)
Gamma |- inr t1 : T1+T2

Gamma, x1:T1 |- t1 : T   Gamma, x2:T2 |- t2 : T
------------------------------------------------- (T-CASE)
Gamma |- case t0 of inl x1 => t1 | inr x2 => t2 : T
```

### 图 11-9：和类型

### 11.9 和类型

许多程序需要处理 *异构* 值的集合。例如，二叉树中的节点可以是叶子节点，也可以是带有两个子节点的内部节点；同样，列表单元可以是 `nil`，也可以是带有头和尾的 `cons` 单元，3 编译器中抽象语法树的节点可以表示变量、抽象、应用等。支持这种编程的类型论机制是 *变体类型*。

在全面引入变体（在 §11.10）之前，让我们先考虑更简单的二元和类型情况。和类型描述的是恰好由两个给定类型构成的值的集合。例如，假设我们正在使用以下类型

```
PhysicalAddr = {firstname:String, addr:String};
VirtualAddr = {name:String, email:String};
```

来表示不同种类的地址簿记录。如果我们想统一处理这两种记录（例如，如果我们想创建一个包含两种记录的列表），我们可以引入和类型^6

```
Addr = PhysicalAddr + VirtualAddr;
```

其每个元素要么是 PhysicalAddr，要么是 VirtualAddr。

我们通过给组件类型 PhysicalAddr 和 VirtualAddr 的元素打标签来创建此类型的元素。例如，如果 pa 是 PhysicalAddr，那么 inl pa 是 Addr。（标签 inl 和 inr 的名称源于将它们视为函数的想法

```
inl : PhysicalAddr -> PhysicalAddr+VirtualAddr
inr : VirtualAddr -> PhysicalAddr+VirtualAddr
```

that "inject" elements of PhysicalAddr or VirtualAddr into the left and right components of the sum type Addr. Note, though, that they are not treated as functions in our presentation.)

一般来说，类型 T1+T2 的元素由打有 inl 标记的 T1 元素，加上打有 inr 标记的 T2 元素组成。

要使用和类型的元素，我们引入了 case 构造，它允许我们区分给定值是来自和的左侧分支还是右侧分支。例如，我们可以这样从 Addr 中提取姓名：

```
getName = \a:Addr.
case a of
inl x => x.firstname
| inr y => y.name;
```

当参数 a 是打有 inl 标记的 PhysicalAddr 时，case 表达式将采用第一个分支，将变量 x 绑定到 PhysicalAddr；第一个分支的主体然后从 x 中提取 firstname 字段并返回它。同样，如果 a 是打有 inr 标记的 VirtualAddr 值，则将选择第二个分支并返回 VirtualAddr 的 name 字段。因此，整个 getName 函数的类型是 Addr -> String。

上述直觉在图 11-9 中得到形式化。对于术语的语法，我们添加了左注入和右注入以及 case 构造；对于类型，

6. 完整/简单实现实际上并不支持我们在此处描述的二元和构造——仅支持下文描述的更一般的变体情况。





我们添加求和构造子。对于求值，我们为 case 构造添加两个 "β-归约" 规则——一种用于其第一个子项已归约为标记为 inl 的值 v0 的情况，另一种用于标记为 inr 的值 v0；在每种情况下，我们选择适当的函数体并用 v0 替换绑定变量。其他求值规则在 case 的第一个子项以及 inl 和 inr 标记下执行求值。

标记的类型规则很简单：要证明 inl t1 具有和类型 T1+T2，只需证明 t1 属于左分量 T1，inr 亦然。对于 case 构造，我们首先检查第一个子项是否具有和类型 T1+T2，然后检查两个分支的函数体 t1 和 t2 是否具有相同的结果类型 T，假设它们的绑定变量 x1 和 x2 的类型分别为 T1 和 T2；整个 case 的结果即为 T。遵循先前定义的惯例，图 11-9 没有明确说明变量 x1 和 x2 的作用域是各分支的函数体 t1 和 t2，但这一事实可以从类型规则 T-CASE 中上下文的扩展方式看出。

#### 11.9.1 练习 [**]
注意 case 的类型规则与图 8-1 中 if 规则的相似之处：if 可以被视为一种不向分支传递任何信息的 case 的退化形式。通过使用和类型和 Unit 定义 true、false 和 if 作为派生形式，将这一直觉形式化。

### 和类型与类型唯一性

纯 $\lambda_-$（参见 §9.3）的类型关系的大部分性质都扩展到了带有和类型的系统中，但有一个重要的性质失败了：类型唯一性定理（9.3.3）。困难源于标记构造 inl 和 inr。例如，类型规则 T-INL 表明，一旦我们证明了 t1 是 T1 的元素，就可以推导出 inl t1 是 *任意* 类型 T2 的 T1+T2 的元素。例如，我们可以推导出 inl 5 : Nat+Nat 和 inl 5 : Nat+Bool（以及无限多其他类型）。类型唯一性的失败意味着我们不能像之前对所有已见特性所做的那样，仅通过“从下往上读规则”来构建类型检查算法。此时，我们有多种选择：

- 1. 我们可以使类型检查算法复杂化，使其以某种方式“猜测”T2 的值。具体来说，我们在此处将 T2 保持不确定，并尝试稍后发现其值应当是什么。此类技术将在我们讨论类型重构（第 22 章）时详细探讨。

- 2. 我们可以细化类型语言，以便以某种方式统一表示 T2 的 *所有* 可能值。当我们讨论子类型（第 15 章）时将探讨此选项。

新的语法形式

```
t ::= ...
   | inl t as T      tagging (left)
   | inr t as T      tagging (right)

v ::= ...
   | inl v as T      tagged value (left)
   | inr v as T      tagged value (right)
```

新的求值规则

```
case (inl v0 as T0)
   of inl x1=>t1 | inr x2=>t2   (E-CASEINL)
   -> [x1 => v0]t1

terms:
case (inr v0 as T0)
   of inl x1=>t1 | inr x2=>t2   (E-CASEINR)
   -> [x2 => v0]t2

t1 --> t1'
inl t1 as T2 --> inl t1' as T2   (E-INL)

t1 --> t1'
inr t1 as T2 --> inr t1' as T2   (E-INR)
```

新的类型规则

```
Γ |- t1 : T1                  (T-INL)
Γ |- inl t1 as T1+T2 : T1+T2

Γ |- t1 : T2                  (T-INR)
Γ |- inr t1 as T1+T2 : T1+T2
```

### 图 11-10：和类型（具有唯一类型）

- 3. 我们可以要求程序员提供显式标注，以指示意图中的类型 T2。此替代方案最简单——而且它实际上不像乍看之下那样不切实际，因为在完整的语言设计中，这些显式标注通常可以“搭便车”在其他语言构造上，从而变得基本不可见（我们将在下一节回到这一点）。我们暂时采用此选项。

图 11-10 显示了相对于图 11-9 所需的扩展。我们不再只写 inl t 或 inr t，而是写 inl t as T 或 inr t as T，其中 T 指定我们希望注入元素所属的完整和类型。类型规则 T-Inl 和 T-Inr 在检查注入项确实属于和类型的适当分支后，使用声明的和类型作为注入的类型。（为了避免在规则中反复书写 T1+T2，语法规则允许任何类型 T 出现在注入的标注中。类型规则确保，如果注入项类型正确，则该标注始终是一个和类型。）类型标注的语法旨在暗示 §11.4 中的归属构造：实际上，这些标注可以被视为语法上要求的归属。

新的语法形式

```
terms: t ::= ...
<l=t as T
case t of <l1=x1>=>t1 ...<l i:T i>i∈L,n
T ::= ...
types: <l1:T1...>i∈L,n type of variants
```

新的求值规则

```
case (<l j=v j> as T) of <l i=x i>=>t i ...<l i:T i>i∈L,n
→ [x j ↦ v j]t j (E-CASEVARIANT)
t0 → t0' (E-CASE)
case t0 of <l i=x i>=>t i ...<l i:T i>i∈L,n
--- case t0' of <l i=x i>=>t i ...<l i:T i>i∈L,n
t1 → t1' (E-VARIANT)
<l i=t i> as T ---> <l i=t i'> as T
[t + t : T]
Γ ⊢ tj : Tj (T-VARIANT)
Γ ⊢ <l j=t j> as <l i:T i>i∈L,n : <l i:T i>i∈L,n
Γ ⊢ t0 : <l i:T i>i∈L,n (T-CASE)
for each i Γ, xi:Ti ⊢ ti : T
Γ ⊢ case t0 of <l i=x i>=>t i ...<l i:T i>i∈L,n : T
```

图 11-11：变体

### 11.10 变体

二进制和类型推广到带标签的变体，就像乘积类型推广到带标签的记录一样。我们不再写 T1+T2，而是写 <l1:T1, l2:T2>，其中 l1 和 l2 是字段标签。我们不再写 inl as T1+T2，而是写 <l1=t> as <l1:T1, l2:T2>。并且，我们不再用 inl 和 inr 标记 case 的分支，而是使用与相应和类型相同的标签。有了这些推广，前一节中的 getAddr 示例变为：

```
Addr = <physical:PhysicalAddr; virtual:VirtualAddr>;
a = <physical=pa> as Addr;
```

> a : Addr

```
getName = λa:Addr.
case a of
<physical=x> => x.firstlast
| <virtual=y> => y.name;
```

> getName : Addr → String

变体的正式定义见 图 11-11。请注意，与 §11.8 中的记录一样，此处变体类型中标签的顺序是有意义的。

## 选项

涉及变体的一个非常有用的惯用法是 *可选值*。例如，类型的一个元素

```
OptionalNat = <none:Unit, some:Nat>;
```

要么是带有标签 none 的平凡单元值，要么是带有标签 some 的数字——换句话说，类型 OptionalNat 与添加了额外特殊值 none 的 Nat 同构。例如，类型

```
Table = Nat->OptionalNat;
```

表示从数字到数字的有限映射：此类映射的定义域是结果为 <some=n>（某个 n）的输入集合。空表

```
emptyTable = \n:Nat. <none=unit> as OptionalNat;
```

> emptyTable : Table

是一个常数函数，对每个输入都返回 none。构造子

```
extendTable =
\t:Table. \m:Nat. \n:Nat.
\n:Nat.
if equal m n then <some=v> as OptionalNat
else t n;
```

> extendTable : Table -> Nat -> Nat -> Table

接受一个表并添加（或覆盖）一个将输入 m 映射到输出 <some=v> 的条目。（equal 函数在第 510 页练习 11.11.1 的解答中定义。）

我们可以通过在 Table 查找结果周围包装一个 case 来使用其返回值。例如，如果 t 是我们的表，我们想查找其对 5 的条目，我们可以写

```
x = case t(5) of
<none=u> => 999
| <some=v> => v;
```

如果 t 在 5 上未定义，则将 999 作为 x 的默认值。

许多语言为选项提供内置支持。例如，OCaml 预定义了类型构造子 option，典型 OCaml 程序中的许多函数都产生选项。此外，C、C++ 和 Java 等语言中的 null 值实际上是一种伪装的选项。在这些语言中，类型 T 的变量（其中 T 是“引用类型”——即分配在堆上的内容）实际上可以包含特殊值 null 或指向 T 值的指针。也就是说，此类变量的类型实际上是 Ref(Option(T))，其中 Option(T) = <none:Unit,some:T>。第 13 章详细讨论了 Ref 构造子。

## 枚举

变体类型的两种“退化情况”值得特别提及：枚举类型和单字段变体。

枚举类型（或枚举）是一种变体类型，其中每个标签关联的字段类型都是 Unit。例如，表示工作周天数的类型可以定义为：

```
Weekday = <monday:Unit, tuesday:Unit, wednesday:Unit,
thursday:Unit, friday:Unit>;
```

此类型的元素是像 <monday:unit> as Weekday 这样的项。确实，由于 Unit 类型只有 unit 作为成员，Weekday 类型恰好由五个值构成，与一周的天数一一对应。case 构造可用于定义枚举上的计算。

```
nextBusinessDay = \w:Weekday.
case w of <monday=x> => <tuesday:unit> as Weekday
| <tuesday=x> => <wednesday:unit> as Weekday
| <wednesday=x> => <thursday:unit> as Weekday
| <thursday=x> => <friday:unit> as Weekday
| <friday=x> => <monday:unit> as Weekday;
```

显然，我们在此处使用的具体语法并不十分适合编写或阅读此类程序。一些语言（从 Pascal 开始）为声明和使用枚举提供特殊语法。其他语言——例如 ML，参见第 141 页——将枚举作为变体的一种特例。

## 单字段变体

另一个有趣的特例是只有一个标签 T 的变体类型：

```
V = <1:T>;
```

乍一看，这种类型可能似乎不太有用：毕竟，V 的元素将与字段类型 T 的元素一一对应，因为 V 的每个成员都恰好具有某个 t : T 的形式 <1=t>。然而，重要的是，T 上的常规操作不能直接应用于 V 的元素，必须先对其进行解包：V 不可能被意外误认为是 T。





例如，假设我们正在编写一个程序来进行多种货币的财务计算。这样的程序可能包括在美元和欧元之间转换的函数。如果两者都表示为 Floats，那么这些函数可能如下所示：

```
dollars2euros = \d:Float. timesfloat d 1.1325;
```

- > dollars2euros : Float -> Float

```
euros2dollars = \e:Float. timesfloat e 0.883;
```

- > euros2dollars : Float -> Float

（其中 timesfloat : Float -> Float -> Float 用于乘浮点数。如果我们随后从一个美元金额开始

```
mybankbalance = 39.50;
```

我们可以将其转换为欧元，然后再转换回美元，如下所示：

```
euros2dollars (dollars2euros mybankbalance);
```

- > 39.49990125 : Float

这一切都完全合理。但我们同样容易进行完全毫无意义的操作。例如，我们可以将我的银行余额转换为欧元两次：

```
dollars2euros (dollars2euros mybankbalance);
```

- > 50.660971875 : Float

由于我们所有的金额都简单地表示为浮点数，类型系统无法帮助防止这种荒谬的操作。但是，如果我们将美元和欧元定义为不同的变体类型（其底层表示均为浮点数）

```
DollarAmount = <dollars:Float>;
```

```
EuroAmount = <euros:Float>;
```

然后我们可以定义转换函数的安全版本，这些函数只接受正确货币的金额：

```
dollars2euros =
\d:DollarAmount.
case d of <dollars:x> =>
<euros = timesfloat x 1.1325> as EuroAmount;
```

- > dollars2euros : DollarAmount -> EuroAmount

```
euros2dollars =
  \e:EuroAmount.
  case e of <euros:x> =>
    <dollars = timesfloat x 0.883> as DollarAmount;
```

- > euros2dollars : EuroAmount -> DollarAmount

现在类型检查器可以跟踪我们计算中使用的货币，并提示我们如何解释最终结果：

```
mybankbalance = <dollars=39.50> as DollarAmount;
euros2dollars (dollars2euros mybankbalance);
```

- > <dollars=39.49900125> as DollarAmount : DollarAmount

此外，如果我们编写一个毫无意义的双重转换，类型将无法匹配，我们的程序将（正确地）被拒绝：

```
dollars2euros (dollars2euros mybankbalance);
```

- > Error: parameter type mismatch

## 变体类型与数据类型

形式为 <l1;T1...ln,tn> 的变体类型 T 大致相当于 ML 中定义的数据类型：

```
type T = l1 of T1
       | l2 of T2
       | ...
       | ln of Tn
```

但有几个差异值得注意。

- 1. 一个微不足道但可能令人困惑的点是，我们在此处假设的标识符大小写约定与 OCaml 不同。在 OCaml 中，类型必须以小写字母开头，而数据类型构造函数（按我们的术语，即标签）必须以大写字母开头，因此，严格来说，上面的数据类型声明应写成如下形式：

```
type T = L1 of t1 | ... | Ln of tn
```

7. 本节为保持与本书其他实现章节的一致性，采用了 OCaml 的数据类型具体语法，但它们起源于早期的 ML 方言，并且在 Standard ML 以及 Haskell 等 ML 亲属语言中可以找到，形式基本相同。数据类型和模式匹配可以说是这些语言在日常编程中最有用的优势之一。

为了避免术语 t 与类型 T 之间的混淆，我们将在其余讨论中忽略 OCaml 的约定，改用我们自己的约定。

- 2. 最有趣的差异是，当构造函数 l_j 用于将 T_i 的元素注入到数据类型 T 时，OCaml 不需要类型注解：我们只需写 l_j(t)。OCaml 能够做到这一点（并保留唯一类型）的方式是，数据类型 T 必须在使用前声明。此外，T 中的标签不能被同一作用域中声明的任何其他数据类型使用。因此，当类型检查器看到 l_j(t) 时，它知道注解只能是 T。实际上，注解“隐藏”在标签本身中。

这个技巧消除了大量愚蠢的注解，但确实会导致用户中的一定程度的抱怨，因为这意味着标签不能在不同的数据类型之间共享——至少在同一模块中不能。在第 15 章中，我们将看到另一种省略注解的方法，可以避免这一缺点。

- 3. OCaml 使用的另一个方便技巧是，当数据类型定义中与标签关联的类型仅为 unit 时，可以完全省略。这允许通过编写枚举来定义

```
type Weekday = monday | tuesday | wednesday | thursday | friday
```

例如，而不是：

```
type Weekday = monday of unit
               | tuesday of unit
               | wednesday of unit
               | thursday of unit
               | friday of unit
```

同样，标签 monday 本身（而不是 monday 应用于平凡值 unit）被视为类型 Weekday 的一个值。

- 4. 最后，OCaml 数据类型实际上将变体类型与几个我们将在后续章节中单独考察的其他功能捆绑在一起。

- • 数据类型定义可以是递归的——即，正在定义的类型允许出现在定义体中。例如，在 Nats 列表的标准定义中，带有 cons 标记的值是一对，其第二个元素是 NatList。

```
type NatList = nil
             | cons of Nat * NatList
```

- • OCaml 数据类型可以在类型变量上参数化，如 List 数据类型的一般定义所示：

```
type 'a List = nil
| cons of 'a * 'a List
```

从类型理论角度看，List 可以被视为一种函数——称为类型算子——它将 'a 的每个选择映射到一个具体的数据类型。Nat 到 NatList，等等。类型算子是第 29 章的主题。

## 作为不相交并集的变体类型

和类型与变体类型有时被称为 *不相交并集*。类型 T1+T2 是 T1 和 T2 的“并集”，因为其元素包括来自 T1 和 T2 的所有元素。这个并集是不相交的，因为在合并之前，T1 或 T2 的元素集分别被标记为 `inl` 或 `inr`，因此始终清楚并集中的给定元素来自 T1 还是 T2。*并集类型*一词也用于指代 *未标记*（非不相交）并集类型，如 §15.7 中所述。

## 动态类型

即使在静态类型语言中，也常常需要处理其类型无法在编译时确定的数据。这种情况尤其发生在数据的生命周期跨越多台机器或多次编译器运行时——例如，当数据存储在外部文件系统或数据库中，或通过网络通信时。为了安全地处理此类情况，许多语言提供了在运行时检查值类型的设施。

实现此目的的一个有吸引的方法是添加一个名为 Dynamic 的类型，其值是值 v 和类型标签 T 的对，其中 v 具有类型 T。Dynamic 的实例通过显式标记构造构建，并通过类型安全的 typecase 构造进行检查。实际上，Dynamic 可以被视为一个无限不相交并集，其标签为类型。参见 Gordon（约 1980 年）、Mycroft（1983）、Abadi、Cardelli、Pierce 和 Plotkin（1991b）、Leroy 和 Mauny（1991）、Abadi、Cardelli、Pierce 和 Rémy（1995）以及 Henglein（1994）。

### 11.11 一般递归

大多数编程语言中常见的另一项设施是定义递归函数的能力。我们已经看到（第 5 章，第 65 页），在无类型 lambda 演算中，可以借助 fix 组合子定义此类函数。

递归函数可以在类型化环境中以类似方式定义。例如，这里有一个名为 iseven 的函数，当以偶数参数调用时返回 true，否则返回 false：

```
ff = \x:Nat->Bool.
    \x:Nat.
    if iszero x then true
    else if iszero (pred x) then false
    else ie (pred (pred x));
```

```
> ff : (Nat->Bool) -> Nat -> Bool
iseven = fix ff;
> iseven : Nat -> Bool
iseven 7;
> false : Bool
```

直觉是，传递给 fix 的高阶函数 ff 是 iseven 函数的生成器：如果将 ff 应用于一个函数 ie，该函数近似了 iseven 直到某个数字 n 的所需行为（即，一个在输入小于或等于 n 时返回正确结果的函数），那么它将返回一个更好的 iseven 近似——一个对最多 n + 2 的输入返回正确结果的函数。将 fix 应用于此生成器返回其不动点——一个对所有输入 n 都给出所需行为的函数。

然而，与无类型环境有一个重要区别：fix 本身不能在简单类型化 lambda 演算中定义。确实，我们将在第 12 章中看到，没有任何可能导致非终止计算的表达式可以仅使用简单类型进行类型化。8 因此，我们不是将 fix 作为语言中的一个术语来定义，而是简单地将其添加为一个新的原语，带有模仿无类型 fix 组合子行为的求值规则以及捕获其预期用途的类型规则。这些规则在图 11-12 中给出。（TeXrec 缩写将在下文讨论。）

带有数字和 fix 的简单类型化 lambda 演算长期以来一直是编程语言研究人员喜爱的实验对象，因为它是出现一系列微妙语义现象（如完全抽象）的最简单语言。它通常被称为 PCF。

8. 在后续章节——第 13 章和第 20 章——中，我们将看到一些简单类型的扩展，这些扩展恢复了在系统内定义 fix 的能力。





### 新增语法形式

t ::= ...
| fix t

**术语：** t 的不动点

### 新增类型规则

```
Γ ⊢ t₁ : T₁ → T₁
----------------- (T-FIX)
Γ ⊢ fix t₁ : T₁
```

### 新增求值规则

```
t ↦ t'
fix (λx:T₁ . t₂) ↦ [x ↦ (fix (λx:T₁ . t₂))] t₂ (E-FIXBETA)
t₁ ↦ t₁'
---------------- (E-FIX)
fix t₁ ↦ fix t₁'
```

### 新增派生形式

```
letrec x:T₁ = t₁ in t₂
def ≜ let x = fix (λx:T₁ . t₁) in t₂
```

### 图 11-12：一般递归

#### 11.11.1 练习 [**]: 使用 fix 定义 equal、plus、times 和 factorial。

fix 构造通常用于构建函数（作为从函数到函数的函数的不动点），但值得注意的是，规则 T-FIX 中的类型 T 不局限于函数类型。这种额外的能力有时很有用。例如，它允许我们将互递归函数的记录定义为作用于记录（的函数）的函数的不动点。下面的 iseven 实现使用了一个辅助函数 isodd；这两个函数被定义为记录的字段，其中该记录的定义被抽象为一个记录 ieio，其组件用于在 iseven 和 isodd 字段的函数体中进行递归调用。

```
ff = \lambda ieio:{iseven:Nat→Bool, isodd:Nat→Bool}.
{iseven = \lambda x:Nat.
    if iszero x then true
    else ieio.isodd (pred x),
 isodd = \lambda x:Nat.
    if iszero x then false
    else ieio.iseven (pred x)};
```

> ff : {iseven:Nat→Bool, isodd:Nat→Bool} → {iseven:Nat→Bool, isodd:Nat→Bool}

对函数 ff 取不动点得到一个包含两个函数的记录

```
r = fix ff;
```

> r : {iseven:Nat→Bool, isodd:Nat→Bool}

并投影其中的第一个得到 iseven 函数本身：

```
iseven = r.iseven;
```

> iseven : Nat → Bool

```
iseven 7;
```

> false : Bool

对任何类型 T，能够对类型 T→T 的函数取不动点这一能力有一些令人惊讶的后果。特别是，它意味着每种类型都有某个术语与之对应。要理解这一点，请注意，对于每种类型 T，我们可以按如下方式定义一个函数 diverge_T：

```
diverge_T = \_:Unit. fix (λx:T.x);
```

> diverge_T : Unit → T

每当将 diverge_T 应用于单位参数时，我们就会得到一个非终止的求值序列，其中 E-FIXBETA 被反复应用，始终产生相同的术语。也就是说，对于每种类型 T，术语 diverge_T unit 都是 T 的一个未定义元素。

我们可以考虑的最后一个改进是，为常见情况引入更方便的具体语法，即我们想要将变量绑定到递归定义的结果上。在大多数高级语言中，上面的 iseven 的第一个定义会写成类似这样的形式：

```
letrec iseven = Nat→Bool =
λx:Nat.
if iszero x then true
else if iszero (pred x) then false
else iseven (pred (pred x))
in
iseven 7;
```

> false : Bool

递归绑定构造 letrec 很容易定义为派生形式：

```
letrec x:T₁=t₁ in t₂ def = let x = fix (λx:T₁.t₁) in t₂
```

#### 11.11.2 练习 [*]: 使用 letrec 而非 fix 重写你在练习 11.11.1 中对 plus、times 和 factorial 的定义。□

关于不动点算子的更多信息可参见 Klop (1980) 和 Winskel (1993)。

### 11.12 列表

我们所见的类型特征可以分为像 Bool 和 Unit 这样的基础类型，以及像 -> 和 × 这样的从旧类型构造新类型的类型构造子。另一个有用的类型构造子是 List。对于每种类型 T，类型 List T 描述了元素取自 T 的有限长度列表。

图 11-13 总结了列表的语法、语义和类型规则。除了语法差异（例如 List T 而非 T List）以及我们展示中所有语法形式上的显式类型标注之外，这些列表与 ML 及其他函数式语言中发现的列表基本相同。空列表（元素类型为 T）写作 nil[T]。将新元素 t₁（类型为 T）添加到列表 t₂ 前面形成的列表写作 cons[T] t₁ t₂。列表 t 的头和尾分别写作 head[T] t 和 tail[T] t。布尔谓词 isnil[T] t 当且仅当 t 为空时返回 true。

#### 11.12.1 练习 [***]: 验证带布尔值和列表的简单类型 lambda 演算中进展定理和保持定理成立。

### 11.12.2 练习 [**]: 此处列表的展示包含许多其实不需要的类型标注，因为类型规则可以轻松从上下文中推导出这些标注。是否可以删除所有类型标注？

### 新增语法形式

```
t ::= ...
    nil[T]                              empty list
    cons[T] t t                         list constructor
    isnil[T] t                          test for empty list
    head[T] t                           head of a list
    tail[T] t                           tail of a list

v ::= ...
    nil[T]                              empty list
    cons[T] v v                         list constructor

T ::= ...
    List T                              type of lists
```

### 新增求值规则

```
t₁ --> t₁'
───────────────────────── (E-ISNIL)
isnil[T] t₁ --> isnil[T] t₁'

──────────────────────────────────── (E-HEADCONS)
head[S] (cons[T] v₁ v₂) --> v₁

t₁ --> t₁'
───────────────────────── (E-HEAD)
head[T] t₁ --> head[T] t₁'

──────────────────────────────────── (E-TAILCONS)
tail[S] (cons[T] v₁ v₂) --> v₂

t₁ --> t₁'
───────────────────────── (E-TAIL)
tail[T] t₁ --> tail[T] t₁'
```

```
t --> t'

t₁ --> t₁'
──────────────────────────────────── (E-CONS1)
cons[T] t₁ t₂ --> cons[T] t₁' t₂

t₂ --> t₂'
──────────────────────────────────── (E-CONS2)
cons[T] v₁ t₂ --> cons[T] v₁ t₂'

──────────────────────────────────── (E-ISNILNIL)
isnil[S] (nil[T]) --> true

──────────────────────────────────── (E-ISNILCONS)
isnil[S] (cons[T] v₁ v₂) --> false
```

### 新增类型规则

```
Γ ⊢ t : T

──────────────────────────────────── (T-NIL)
Γ ⊢ nil[T₁] : List T₁

Γ ⊢ t₁ : T₁   Γ ⊢ t₂ : List T₁
──────────────────────────────────── (T-CONS)
Γ ⊢ cons[T₁] t₁ t₂ : List T₁

──────────────────────────────────── (T-ISNIL)
Γ ⊢ t₁ : List T₁
────────────────────────────────────
Γ ⊢ isnil[T₁] t₁ : Bool

Γ ⊢ t₁ : List T₁
──────────────────────────────────── (T-HEAD)
Γ ⊢ head[T₁] t₁ : T₁

Γ ⊢ t₁ : List T₁
──────────────────────────────────── (T-TAIL)
Γ ⊢ tail[T₁] t₁ : List T₁
```

### 图 11-13：列表

## 12 归一化

在本章中，我们考虑纯简单类型 lambda 演算的另一个基本理论属性：即一个类型正确的程序的求值保证在有限步骤内停止——也就是说，每个类型正确的术语都是 **可归一化的**。

与我们迄今考虑过的类型安全属性不同，归一化属性不扩展到完整的编程语言，因为这些语言几乎总是用诸如一般递归（§11.11）或递归类型（第 20 章）等构造扩展简单类型 lambda 演算，这些构造可用于编写非终止程序。然而，当我们在 §30.3 中讨论 System \( F_\omega \) 的元理论时，归一化问题将在 *类型* 层面重新出现：在这个系统中，类型语言实际上包含了简单类型 lambda 演算的一个副本，类型检查算法的终止将取决于类型表达式上的“归一化”操作保证终止这一事实。

研究归一化证明的另一个原因是，它们是类型理论文献中最优美——也是最令人震撼——的数学之一，常常（如本章所示）涉及基本的证明技术 *逻辑关系*。

一些读者可能更喜欢在初读时跳过本章；这样做不会在后续章节中造成任何问题。（章节依赖的完整表格见第 xvi 页。）

### 12.1 简单类型的归一化

我们在此考虑的演算是基于单一基础类型 A 的简单类型 lambda 演算。为该演算证明归一化并非完全平凡，因为每个术语的约简都可能在子术语中复制可约式。

本章研究的语言是带有单一基础类型 A（11-1）的简单类型 lambda 演算（图 9-1）。





#### 12.1.1 练习 [*]: 如果我们试图通过对良类型项的大小进行直接归纳来证明归一化，在哪里会失败？\(\square\)

这里的关键问题（如同许多归纳证明一样）是找到一个足够强的假设。为此，我们首先为每种类型 T 定义一组类型 T 的闭项 \(R_T\)。我们将这些集合视为谓词，并写 \(R_T(t)\) 表示 \(t \in R_T\)。¹

### 12.1.2 定义：

- \(R_A(t)\) 当且仅当 t 终止。
- \(R_{T_1 \to T_2}(t)\) 当且仅当 t 终止，并且每当 \(R_{T_1}(s)\) 时，我们就有 \(R_{T_2}(t s)\)。\(\square\)

这个定义为我们提供了所需的加强归纳假设。我们的主要目标是表明所有*程序*—即，所有基类型的闭项—终止。但基类型的闭项可能包含函数类型的子项，因此我们也需要知道关于这些子项的一些信息。此外，仅知道这些子项终止是不够的，因为将归一化的函数应用于归一化的参数涉及替换，这可能会启用更多求值步骤。因此，我们需要对函数类型的项施加更强的条件：它们不仅自身应该终止，而且当应用于终止的参数时，应该产生终止的结果。

定义 12.1.2 的形式是逻辑关系证明技术的典型特征。（由于此处我们仅处理一元关系，更准确地说应称为*逻辑谓词*.）如果我们想要证明类型 A 的所有闭项都具有某个属性 P，我们通过对类型进行归纳来证明：所有类型 A 的项都具有属性 P，所有类型 A \(\to\) A 的项都保持属性 P，所有类型 A 具有属性 (A \(\to\) A) \(\to\) (A \(\to\) A) 的项都保持保持属性 P 的属性，等等。我们通过定义一组按类型索引的谓词来做到这一点。对于基类型 A，谓词就是 P。对于函数类型，它表示函数应该将满足输入类型谓词的值映射到满足输出类型谓词的值。

我们使用这个定义分两步进行归一性的证明。首先，我们观察到每个集合 \(R_T\) 的每个元素都是可归一化的。然后我们表明，每个类型 T 的良类型项都是 \(R_T\) 的一个元素。

第一步直接从 \(R_T\) 的定义得出。

### 12.1.3 引理：如果 \(R_T(t)\)，则 t 终止。\(\square\)

第二步分为两个引理。首先，我们指出 \(R_T\) 中的成员身份在求值下是不变的。

### 12.1.4 引理：如果 \(t : T\) 且 \(t \to t'\)，则 \(R_T(t)\) 当且仅当 \(R_T(t')\)。

证明：通过对类型 T 的结构进行归纳。首先，很明显 t 终止当且仅当 t' 终止。如果 T = A，则无需再证明。另一方面，假设 T = T1 → T2，其中 T1 和 T2 为某些类型。对于“仅当”方向（⇒），假设 R_T1(t) 且对于某个任意 s : T1 有 R_T2(s)。根据定义，我们有 R_T(t s)。但 s → t' s，由此类型 T2 的归纳假设给出 R_T2(t' s)。由于这对任意 s 成立，R_T 的定义给出 R_T(t')。“如果”方向（⇐）的论证类似。

接下来，我们想要表明每个类型 T 的项都属于 \(R_T\)。这里，归纳将在类型推导上进行（看到关于良类型项的证明却不在某处涉及类型推导上的归纳，那将是令人惊讶的！）。这里唯一的技术难点在于处理 lambda 抽象情况。由于我们是通过归纳来论证，证明项 \(\lambda x:T_1 . t_2\) 属于 \(R_{T_1 \to T_2}\) 应该涉及应用归纳假设来表明 \(t_2\) 属于 \(R_{T_2}\)。但 \(R_{T_2}\) 被定义为闭项的集合，而 \(t_2\) 可能包含自由变量 x，因此这说不通。

这个问题通过使用一个标准技巧来适当地推广归纳假设得到解决：即不证明涉及闭项的陈述，而是将其推广以覆盖开放项 \(t\) 的所有闭实例。

### 12.1.5 引理：如果 \(x_1 : T_1, \dots, x_n : T_n \vdash t : T\) 且 \(v_1 \dots v_n\) 是类型 \(T_1 \dots T_n\) 的闭值，且对每个 i 都有 \(R_{T_i}(v_i)\)，则 \(R_T([x_1 \mapsto v_1] \dots [x_n \mapsto v_n]t)\)。

证明：通过对 \(x_1 : T_1, \dots, x_n : T_n \vdash t : T\) 的推导进行归纳。（最有趣的情况是抽象的情况。）

- 情况 T-VAR：\(t = x_1\)，\(T = T_1\)。立即成立。
- 情况 T-ABS：\(t = \lambda x:S_1 . s_2\)，\(x_1 : T_1, \dots, x_n : T_n, x : S_1 \vdash s_2 : S_2\)，\(T = S_1 \to S_2\)。

显然，\([x_1 \mapsto v_1] \dots [x_n \mapsto v_n]t\) 求值为一个值，因为它已经是一个值了。剩下需要表明的是，对于某些满足 \(R_{S_1}(s)\) 的 \(s : S_1\)，有 \(R_{S_2}([x_1 \mapsto v_1] \dots [x_n \mapsto v_n]t) s)\)。所以假设 s 是这样的一个项。根据引理 12.1.3，存在某个 v 使得 \(s \to^* v\)。根据引理 12.1.4，\(R_{S_1}(v)\)。现在，根据归纳假设，\(R_{S_2}([x_1 \mapsto v_1] \dots [x_n \mapsto v_n][x \mapsto v]s_2)\)。但是

\(([\lambda x:S_1 . [x_1 \mapsto v_1] \dots [x_n \mapsto v_n]s_2] s\)

由此引理 12.1.4 给出

\(R_{S_2}((\lambda x:S_1 . [x_1 \mapsto v_1] \dots [x_n \mapsto v_n]s_2) s)\)，

即，\(R_{S_2}(([x_1 \mapsto v_1] \cdots [x_n \mapsto v_n](\lambda x:S_1 . s_2)) s)\)。由于 s 是任意选择的，\(R_{S_1 \to S_2}\) 的定义给出

\(R_{S_1 \to S_2}(([x_1 \mapsto v_1] \cdots [x_n \mapsto v_n](\lambda x:S_1 . s_2))\)。

- 情况 T-APP：\(t = t_1 t_2\)，\(x_1 : T_1, \dots, x_n : T_n \vdash t_1 : T_{11} \to T_{12}\)，\(x_1 : T_1, \dots, x_n : T_n \vdash t_2 : T_{11}\)，\(T = T_{12}\)。

归纳假设给出 \(R_{T_{11} \to T_{12}}([x_1 \mapsto v_1] \cdots [x_n \mapsto v_n]t_1)\) 和 \(R_{T_{11}}([x_1 \mapsto v_1] \cdots [x_n \mapsto v_n]t_2)\)。根据 \(R_{T_{11} \to T_{12}}\) 的定义，

\(R_{T_{12}}([x_1 \mapsto v_1] \cdots [x_n \mapsto v_n]t_1)([x_1 \mapsto v_1] \cdots [x_n \mapsto v_n]t_2)\)，

即，\(R_{T_{12}}([x_1 \mapsto v_1] \cdots [x_n \mapsto v_n](t_1 t_2))\)，

我们现在作为推论得到了归一性，只需在引理 12.1.5 中取 t 为闭项，然后回忆起对于每个 T，\(R_T\) 的所有元素都是归一化的。

### 12.1.6 定理 [归一化]: 如果 \(\vdash t : T\)，则 t 是可归一化的。

证明：根据引理 12.1.5，\(R_T(t)\)；因此根据引理 12.1.3，t 是可归一化的。

### 12.1.7 练习 [推荐, ***]: 将本章的证明技术扩展，以表明当简单类型 lambda 演算扩展布尔值（图 3-1）和积（图 11-5）时，它仍然保持归一化。

### 12.2 注释

归一性在理论文献中最常表述为具有完全（非确定性）beta-归约的演算的强归一化。标准证明方法由 Tait (1967) 发明，由 Girard (1972, 1989) 推广到 System F（参见第 23 章），后来由 Tait (1975) 简化。此处使用的表述是 Tait 方法对按值调用设置的改编，归功于 Martin Hofmann（私人通信）。关于逻辑关系证明技术的经典参考文献是 Howard (1973)、Tait (1967)、Friedman (1975)、Plotkin (1973, 1980) 和 Statman (1982, 1985a, 1985b)。它也在许多语义学教材中讨论，例如 Mitchell (1996) 和 Gunter (1992) 的著作。

Tait 的强归一化证明正好对应于求值简单类型项的一个算法，称为通过求值进行归一化或类型导向部分求值（Berger, 1993; Danvy, 1998；另见 Berger and Schwichtenberg (1991)、Filinski (1999)、Filinski (2001)、Reynolds (1998a)。

## 13 参考文献

迄今为止，我们已经考虑了各种_纯_语言特性，包括函数抽象、数字和布尔值等基本类型，以及记录和变体等结构化类型。这些特性构成了大多数编程语言的支柱——包括像 Haskell 这样的纯函数式语言、像 ML 这样的“大部分是函数式”的语言、像 C 这样的命令式语言，以及像 Java 这样的面向对象语言。

大多数实用编程语言还包括各种_非纯_特性，这些特性无法在我们迄今所使用的简单语义框架中描述。特别是，除了产生结果之外，这些语言中项的求值还可以对可变变量（引用单元、数组、可变记录字段等）进行赋值，对文件、显示器或网络连接执行输入和输出，通过异常、跳转或续体进行非本地控制转移，参与进程间同步和通信，等等。在编程语言文献中，计算的这种“副作用”更一般地被称为_计算效应_。

在本章中，我们将看到如何将一种计算效应——可变引用——添加到我们已研究的演算中。主要扩展将是显式处理一个_存储_（或_堆_）。这个扩展定义起来很简单；最有趣的部分是我们需要对类型保持定理（13.5.3）的陈述所做的改进。我们将在第 14 章中考虑另一种效应——异常和非本地控制转移。

### 13.1 引言

几乎每种编程语言¹都提供某种形式的_赋值_操作，用于更改先前分配的存储片段的内容。

本章研究的系统是带有 Unit 和引用的简单类型 lambda 演算（图 13-1）。相关的 OCaml 实现是 fullref。

1. 即使是“纯函数式”语言，如 Haskell，也通过诸如_单子_之类的扩展。





在某些语言——尤其是 ML 及其亲属语言中——名称绑定机制与赋值机制是分开的。我们可以有一个变量 x，其值为数字 5，或者一个变量 y，其值为指向当前内容为 5 的可变单元的引用（或指针），并且这种差异对程序员可见。我们可以将 x 与另一个数字相加，但不能对其赋值。我们可以直接使用 y 为其指向的单元赋予新值（通过编写 y := 84），但不能直接将其作为 plus 的参数。相反，我们必须显式地对其解引用，编写 !y 以获取其当前内容。在大多数其他语言中——特别是在 C 家族的所有成员中，包括 Java——每个变量名都指向一个可变单元，而对变量进行解引用以获取其当前内容的操作是隐式的。²

2. 严格来说，C 或 Java 中大多数类型 T 的变量实际上应被视为指向持有类型 Option(T) 值的单元的指针，这反映了变量的内容可以是适当值或特殊值 null。

3. 从语言设计的角度来看，做出这种区分也有充分的理由。将可变单元的使用作为一种显式选择而非默认设置，鼓励一种大多是函数式编程风格，其中引用被谨慎使用；这种做法往往使程序更容易编写、维护和推理，尤其是在存在并发等特性时。

出于形式研究的目的，将这些机制分开是有用的（参见练习 3）。本章的发展将密切遵循 ML 的模型。将此处学到的经验应用于类 C 语言，是一件简单的事情，即合并某些区别，并将解引用等某些操作变为隐式而非显式。

## 基础

对引用的基本操作包括分配、解引用和赋值。要分配一个引用，我们使用 ref 运算符，为新单元提供初始值。

```
r = ref 5;
```

+   - r : Ref Nat

类型检查器的响应表明，r 的值是一个引用，指向一个始终包含数字的单元。要读取此单元的当前值，我们使用解引用运算符 !。

```
!r;
```

+   - 5 : Nat

要更改单元中存储的值，我们使用赋值运算符。

```
r := 7;
```

+   - unit : Unit

（赋值的结果是平凡的 unit 值；参见 §11.2。）如果我们再次对 r 进行解引用，我们将看到更新后的值。

```
!r;
```

+   - 7 : Nat

## 副作用与排序

赋值表达式的结果是平凡值 unit 这一事实，与 §11.3 中定义的排序记法非常吻合，使我们可以编写

```
(r:=succ(!r); !r);
```

+   - 8 : Nat

而不是等价但更繁琐的

```
(\_ :Unit. !r) (r := succ(!r));
```

+   - 9 : Nat

以顺序求值两个表达式并返回第二个表达式的值。将第一个表达式的类型限制为 Unit，有助于类型检查器捕获一些愚蠢的错误，因为它只允许我们在第一个值确实保证是平凡的情况下才丢弃它。

请注意，如果第二个表达式也是赋值，那么整个序列的类型将是 Unit，因此我们可以有效地将其放在另一个赋值的左侧；要构建更长的赋值序列：

```
(r:=succ(!r); r:=succ(!r); r:=succ(!r); r:=succ(!r); !r);
```

+   - 13 : Nat

## 引用与别名

重要的是要牢记绑定到 r 的引用与该引用所指向的存储中的单元之间的区别。

![](img/98337557cb307c5c7d8819675d41a501_178_0.png)

如果我们复制 r，例如将其值绑定到另一个变量 s，

```
s = r;
```

+   ▸ s : Ref Nat

被复制的只是引用（图中的箭头），而不是单元：

![](img/98337557cb307c5c7d8819675d41a501_179_0.png)

我们可以通过向 s 赋予新值来验证这一点

```
s := 82;
```

+   ▸ unit : Unit

并通过 r 读取它：

```
!r;
```

+   ▸ 82 : Nat

引用 r 和 s 被称为同一单元的别名。

#### 13.1.1 练习 [*]: 绘制一个类似的图，显示求值表达式 a = {ref 0, ref 0} 和 b = (λx: Ref Nat. {x, x}) (ref 0) 的效果。

## 共享状态

别名的可能性会使涉及引用的程序相当难以推理。例如，表达式 (r:=1; r:=!s) 将 1 赋给 r，然后立即用 s 的当前值覆盖它，其效果与单个赋值 r:=!s 完全相同，除非我们在 r 和 s 是同一单元别名的上下文中编写它。

当然，别名也是使引用有用的很大一部分。特别是，它允许我们在程序的不同部分之间建立“隐式通信通道”——共享状态。例如，假设我们定义一个引用单元和两个操作其内容的函数：

```
c = ref 0;
```

+   ▸ c : Ref Nat

```
incc = \x:Unit. (c := succ (!c); !c);
```

+   > incc : Unit → Nat

```
decc = \x:Unit. (c := pred (!c); !c);
```

+   > decc : Unit → Nat

调用 incc

```
incc unit;
```

+   > 1 : Nat

会导致对 c 的更改，可以通过调用 decc 观察到：

```
decc unit;
```

+   > 0 : Nat

如果我们将 incc 和 decc 打包到一个记录中

```
o = {i = incc, d = decc};
```

+   > o : {i:Unit→Nat, d:Unit→Nat}

然后我们可以将整个结构作为一个单元传递，并使用其组件对 c 中的共享状态执行递增和递减操作。实际上，我们已经构建了一种简单的对象。这一想法在第 18 章中详细阐述。

## 复合类型的引用

引用单元不必只包含一个数字：上述原语允许我们创建指向任何类型值的引用，包括函数。例如，我们可以使用函数的引用来实现数字数组（效率不高），如下所示。将 NatArray 写为类型 Ref (Nat→Nat)。

```
NatArray = Ref (Nat→Nat);
```

要构建一个新数组，我们分配一个引用单元，并用一个函数填充它，该函数在给定索引时始终返回 0。

```
newarray = \_:Unit. ref (\n:Nat.0);
```

+   > newarray : Unit → NatArray

要查找数组中的元素，我们只需将函数应用于所需索引。

```
lookup = \a:NatArray. \m:Nat. (!a) m;
```

+   ▶ lookup : NatArray → Nat → Nat.

该编码中有趣的部分是更新函数。它接受一个数组、一个索引和一个要存储在该索引处的新值，并通过创建（并存储在引用中）一个新函数来完成其工作，当该函数被询问此索引处的值时，返回传递给 update 的新值，而在所有其他索引上，将查找传递给先前存储在引用中的函数。

```
update = \a:NatArray. \m:Nat. \v:Nat. let oldf = !a in a := (!m)n. if equal m n then v else oldf n);
```

+   ▶ update : NatArray → Nat → Nat → Unit

### 13.1.2 练习 [**]: 如果我们更紧凑地定义 update 如下

```
update = \a:NatArray. \m:Nat. \v:Nat. a := (!m)n. if equal m n then v else (!a) n;
```

它的行为会相同吗？

引用包含其他引用的值也非常有用，使我们能够定义可变列表和树等数据结构。（此类结构通常还涉及递归类型，我们将在第 20 章中介绍。）

## 垃圾回收

在我们继续形式化引用之前，应该提及的最后一个问题是存储释放。我们没有提供任何原语来在不再需要引用单元时释放它们。相反，像许多现代语言（包括 ML 和 Java）一样，我们依赖运行时系统执行垃圾回收，收集和重用程序无法再访问的单元。这不仅仅是语言设计的品味问题：在存在显式释放操作的情况下，要实现类型安全极其困难。原因是众所周知的悬空引用问题：我们分配一个持有数字的单元，将其引用保存在某个数据结构中，使用一段时间，然后释放它并分配一个持布尔值的新单元，可能重用相同的存储。现在我们可以有两个名称指向同一存储单元——一个类型为 Ref Nat，另一个类型为 Ref Bool。

### 13.1.3 练习 [**]: 说明这如何导致类型安全的违反。





### 13.2 类型

The typing rules for ref, :=, and ! follow straightforwardly from the behaviors we have given them.

```
(T-REF)
Γ ⊢ t₁ : T₁
───────────
Γ ⊢ ref t₁ : Ref T₁

(T-DEREF)
Γ ⊢ t₁ : Ref T₁
───────────
Γ ⊢ !t₁ : T₁

(T-ASSIGN)
Γ ⊢ t₁ : Ref T₁   Γ ⊢ t₂ : T₁
─────────────────────────
Γ ⊢ t₁ := t₂ : Unit
```

### 13.3 求值

A more subtle aspect of the treatment of references appears when we consider how to formalize their operational behavior. One way to see why that is to ask, “What should be the values of type Ref T?” The crucial observation that we need to take into account is that evaluating a ref operator should do something—namely, allocate some storage—and the result of the operation should be a reference to this storage.

What, then, is a reference?

The run-time store in most programming language implementations is essentially just a big array of bytes. The run-time system keeps track of which parts of this array are currently in use; when we need to allocate a new reference cell, we allocate a large enough segment from the free region of the store (4 bytes for integer cells, 8 bytes for cells storing Floats, etc.), mark it as being used, and return the index (typically, a 32- or 64-bit integer) of the start of the newly allocated region. These indices are references.

For present purposes, there is no need to be quite so concrete. We can think of the store as an array of values, rather than an array of bytes, abstracting away from the different sizes of the run-time representations of different values. Furthermore, we can abstract away from the fact that references (i.e., indexes into this array) are numbers. We take references to be elements of some uninterpreted set L of store locations, and take the store to be simply a partial function from locations l to values. We use the metavariable μ to range over stores. A reference, then, is a location—an abstract index into the store. We’ll use the word location instead of reference or pointer from now on to emphasize this abstract quality.

Next, we need to extend our operational semantics to take stores into account. Since the result of evaluating an expression will in general depend on the contents of the store in which it is evaluated, the evaluation rules should take not just a term but also a store as argument. Furthermore, since the evaluation of a term may cause side effects on the store that may affect the evaluation of other terms in the future, the evaluation rules need to return a new store. Thus, the shape of the single-step evaluation relation changes from t --> t' to μ |- t --> t' | μ', where μ and μ' are the starting and ending states of the store. In effect, we have enriched our notion of abstract machines, so that a machine state is not just a program counter (represented as a term), but a program counter plus the current contents of the store.

To carry through this change, we first need to augment all of our existing evaluation rules with stores:

```
(λx:T11.t12) v2 μ |- [x → v2]t12 | μ (E-APPABS)

t1 μ |- t1' | μ'
---------------- (E-APP1)
t1 t2 μ |- t1' t2 | μ'

t2 μ |- t2' | μ'
---------------- (E-APP2)
v1 t2 μ |- v1 t2' | μ'
```

Note that the first rule here returns the store μ unchanged: function application, in itself, has no side effects. The other two rules simply propagate side effects from premise to conclusion.

Next, we make a small addition to the syntax of our terms. The result of evaluating a ref expression will be a fresh location, so we need to include locations in the set of things that can be results of evaluation--i.e., in the set of values:

```
v ::= λx:T.t      abstraction value
      unit        unit value
      l           store location
```

Since all values are also terms, this means that the set of terms should include locations.

```
t ::=
    x                  variable
    λx:T.t             abstraction
    t t                application
    unit               constant unit
    ref t              reference creation
    !t                 dereference
    t1 := t2           assignment
    l                  store location
```

Of course, making this extension to the syntax of terms does not mean that we intend programmers to write terms involving explicit, concrete locations; such terms will arise only as intermediate results of evaluation. In effect, the term language in this chapter should be thought of as formalizing an intermediate language, some of whose features are not made available to programmers directly.

In terms of this expanded syntax, we can state evaluation rules for the new constructs that manipulate locations and the store. First, to evaluate a dereferencing expression !t1, we must first reduce t1 until it becomes a value:

```
t1 μ → t1' | μ'
!t1 μ → !t1' | μ'
(E-DEREF)
```

Once t1 has finished reducing, we should have an expression of the form !l, where l is some location. A term that attempts to dereference any other sort of value, such as a function or unit, is erroneous. The evaluation rules simply get stuck in this case. The type safety properties in §13.5 assure us that well-typed terms will never misbehave in this way.

```
μ(l) = v
!l μ → v | μ
(E-DEREFLOC)
```

Next, to evaluate an assignment expression t1 := t2, we must first evaluate t1 until it becomes a value (i.e., a location),

```
t1 μ → t1' | μ'
t1 := t2 μ → t1' := t2 | μ'
(E-ASSIGN1)
```

and then evaluate t2 until it becomes a value (of any sort):

```
t2 μ → t2' | μ'
v1 := t2 μ → v1 := t2' | μ'
(E-ASSIGN2)
```

Once we have finished with t1 and t2, we have an expression of the form l := v2, which we execute by updating the store to make location l contain v2:

```
l := v2 μ → unit | [l ↦ v2]μ
(E-ASSIGN)
```

(The notation [l ↦ v2]μ here means "the store that maps l to v2 and maps all other locations to the same thing as μ." Note that the term resulting from this evaluation step is just unit; the interesting result is the updated store.)

Finally, to evaluate an expression of the form ref t1, we first evaluate t1 until it becomes a value:

$$
\frac{t_1 \mu \mapsto t'_1 \mid \mu'}{\text{ref } t_1 \mu \mapsto \text{ref } t'_1 \mid \mu'}
$$ (E-REF)

Then, to evaluate the ref itself, we choose a fresh location l (i.e., a location that is not already part of the domain of μ) and yield a new store that extends μ with the new binding l ↦ v1.

$$
\frac{l \notin \text{dom}(\mu)}{\text{ref } v_1 \mu \mapsto l \mid (\mu, l \mapsto v_1)}
$$ (E-REFV)

The term resulting from this step is the name l of the newly allocated location.

Note that these evaluation rules do not perform any kind of garbage collection: we simply allow the store to keep growing without bound as evaluation proceeds. This does not affect the correctness of results of evaluation (after all, the definition of "garbage" is precisely parts of the store that are no longer reachable and so cannot play any further role in evaluation), but it means that a naive implementation of our evaluator will sometimes run out of memory where a more sophisticated evaluator would be able to continue by reusing locations whose contents have become garbage.

#### 13.3.1 EXERCISE [***]: How might our evaluation rules be refined to model garbage collection? What theorem would we then need to prove, to argue that this refinement is correct?

### 13.4 Store Typings

Having extended our syntax and evaluation rules to accommodate references, our last job is to write down typing rules for the new constructs—and, of course, to check that they are sound. Naturally, the key question is, "What is the type of a location?"

When we evaluate a term containing concrete locations, the type of the result depends on the contents of the store that we start with. For example, if we evaluate the term !l2 in the store (l1 → unit, l2 → unit), the result is unit; if we evaluate the same term in the store (l1 → unit, l2 → λx:Unit.x), the result is λx:Unit.x. With respect to the former store, the location l2 has type Unit, and with respect to the latter it has type Unit→Unit. This observation leads us immediately to a first attempt at a typing rule for locations:



\(\frac{\Gamma \vdash \mu(l) : \mathsf{T}_1}{\Gamma \vdash l : \mathsf{Ref}\ \mathsf{T}_1}\)

也就是说，要找到位置 \(l\) 的类型，我们在存储中查找 \(l\) 的当前内容，并计算内容的类型 \(\mathsf{T}_1\)。位置的类型即为 \(\mathsf{Ref}\ \mathsf{T}_1\)。

既然这样开始了，我们需要再进一步才能达到一致的状态。实际上，通过使术语的类型依赖于存储，我们将类型关系从三元关系（上下文、术语和类型之间）改为了四元关系（上下文、存储、术语和类型之间）。由于存储直观上是计算术语类型的上下文的一部分，让我们将存储置于判定符左侧来书写这个四元关系：\(\Gamma \mid \mu \vdash t : \mathsf{T}\)。我们对引用的类型规则现在形式如下

\(\frac{\Gamma \vdash \mu(l) : \mathsf{T}_1}{\Gamma \mid \mu \vdash l : \mathsf{Ref}\ \mathsf{T}_1}\)

系统中其余所有类型规则都同样地与存储一起扩展。其他规则不需要对存储做任何有趣的事情——只需从前提传递到结论即可。

然而，这个规则有两个问题。首先，类型检查效率较低，因为计算位置 \(l\) 的类型涉及计算 \(l\) 当前内容 \(\mathsf{v}\) 的类型。如果 \(l\) 在术语 \(\mathsf{t}\) 中出现多次，在构建 \(\mathsf{t}\) 的类型推导过程中，我们会多次重新计算 \(\mathsf{v}\) 的类型。更糟的是，如果 \(\mathsf{v}\) 本身包含位置，那么每次它们出现时都必须重新计算它们的类型。例如，如果存储包含

- \(l_1 \mapsto \lambda x:\mathsf{Nat}.\ 999\),
- \(l_2 \mapsto \lambda x:\mathsf{Nat}.\ (!l_1)\ x\),
- \(l_3 \mapsto \lambda x:\mathsf{Nat}.\ (!l_2)\ x\),
- \(l_4 \mapsto \lambda x:\mathsf{Nat}.\ (!l_3)\ x\),
- \(l_5 \mapsto \lambda x:\mathsf{Nat}.\ (!l_4)\ x\),

那么计算 \(l_5\) 的类型涉及计算 \(l_4, l_3, l_2,\) 和 \(l_1\) 的类型。

其次，如果存储中包含循环，所提议的位置类型规则可能根本无法推导出任何内容。例如，对于存储

- \(l_1 \mapsto \lambda x:\mathsf{Nat}.\ (!l_2)\ x\),
- \(l_2 \mapsto \lambda x:\mathsf{Nat}.\ (!l_1)\ x\),

不存在位置 \(l_2\) 的有限类型推导，因为计算 \(l_2\) 的类型需要找到 \(l_1\) 的类型，而这又涉及 \(l_1\)，等等。循环引用结构在实践中确实会出现（例如，它们可用于构建双向链表），我们希望类型系统能够处理它们。

#### 13.4.1 练习 [★]：你能找到一个求值会创建这个特定循环存储的术语吗？

这两个问题都源于这样一个事实：我们所提议的位置类型规则要求我们每次在术语中提到位置时都要重新计算其类型。但直觉上，这不应该是必要的。毕竟，当位置第一次被创建时，我们知道正在存入其中的初始值的类型。此外，尽管我们以后可能会将其他值存入该位置，但那些其他值的类型始终与初始值相同。换句话说，我们始终心中有一个单一、确定的类型对应存储中的每个位置，该类型在分配位置时固定下来。这些预期的类型可以收集为一个存储类型——一个将位置映射到类型的有限函数。我们将使用元变量 Σ 来表示这样的函数。

假设我们有一个描述某个术语 t 将在其中求值的存储 μ 的存储类型 Σ。那么我们可以使用 Σ 来计算 t 的结果类型，而无需直接查看 μ。例如，如果 Σ 是 \(l_1 \mapsto \mathsf{Unit}\)，\(l_2 \mapsto \mathsf{Unit} \to \mathsf{Unit}\)，那么我们可以立即推断 !l₂ 的类型为 \(\mathsf{Unit} \to \mathsf{Unit}\)。更一般地，位置的类型规则可以用存储类型重新表述如下：

```
Σ(l) = T₁
─────────── (T-LOC)
Γ ⊢_Σ l : Ref T₁
```

类型化再次是一个四元关系，但它是参数化于存储类型，而不是具体的存储。其余的类型规则也类似地增加了存储类型。

当然，只有在求值期间使用的具体存储实际上符合我们为类型检查目的所假设的存储类型时，这些类型规则才能准确预测求值结果。这个前提正好与我们迄今所见的所有演算中自由变量的情况相平行：替换引理（9.3.8）向我们保证，如果 ⊢ t : T，那么我们可以用 Γ 中列出的类型的值替换 t 中的自由变量，得到一个类型为 T 的闭合术语，它将（根据类型保持定理 9.3.9）如果产生任何结果的话，求值为类型为 T 的最终结果。我们将在 §13.5 中看到如何为存储和存储类型形式化类似的直觉。

最后，请注意，为了对程序员实际编写的术语进行类型检查，我们不需要做任何技巧来猜测应该使用什么存储类型。如上所述，具体的位置常量仅出现在求值的中间结果中；它们不在程序员编写的语言中。因此，我们可以简单地使用空存储类型对程序员的术语进行类型检查。随着求值的进行和新位置的创建，我们总能通过查看放置在新分配单元中的初始值的类型来看到如何扩展存储类型；这种直觉在下面的类型保持定理（13.5.3）的陈述中得到形式化。

现在我们已经处理了位置，其他新语法形式的类型规则就非常直接了。当我们创建一个类型为 T1 的值的引用时，引用本身的类型为 Ref T1。

```
Γ ⊢_Σ t_1 : T_1
-----------------
Γ ⊢_Σ ref t_1 : Ref T_1   (T-REF)
```

请注意，这里不需要扩展存储类型，因为新位置的名称直到运行时才会确定，而 Σ 只记录已分配存储单元与其类型之间的关联。

相反，如果 t1 求值为类型为 Ref T11 的位置，那么解引用 t1 保证会产生类型为 T11 的值。

```
Γ ⊢_Σ t_1 : Ref T_11
---------------------
Γ ⊢_Σ !t_1 : T_11   (T-DEREF)
```

最后，如果 t1 表示一个类型为 Ref T11 的单元，只要 t2 的类型也是 T11，我们就可以将 t2 存入该单元：

```
Γ ⊢_Σ t_1 : Ref T_11   Γ ⊢_Σ t_2 : T_11
-----------------------------------------
Γ ⊢_Σ t_1 := t_2 : Unit   (T-ASSIGN)
```

图 13-1 总结了带引用的简单类型 lambda 演算的类型规则（以及语法和求值规则，以便于参考）。

### 13.5 安全

本章的最后工作是检查标准类型安全属性是否继续对带引用的演算成立。进展定理（“类型良好的术语不会卡住”）几乎可以像以前一样陈述和证明（参见 13.5.7）；我们只需要在证明中添加一些处理新结构的简单情况。保持定理稍微有趣一些，所以让我们先看看它。

由于我们扩展了求值关系（带有初始和最终存储）和类型关系（带有存储类型），我们需要修改保持定理的陈述以包含这些参数。显然，不过，我们

Extends $\lambda_\dots$ with $Unit$ (9-1 and 11-2)

```
Syntax
t ::= x variable
     | \lambda x:T. t abstraction
     | t t application
     | unit constant unit
     | ref t reference creation
     | !t dereference
     | t := t assignment
     | l store location

v ::= \lambda x:T. t abstraction value
     | unit constant unit
     | l store location

T ::= T -> T type of functions
     | Unit unit type
     | Ref T type of reference cells

\Gamma ::= \emptyset empty context
     | \Gamma, x:T term variable binding

\mu ::= \emptyset empty store
     | \mu, l = v location binding

\Sigma ::= \emptyset empty store typing
     | \Sigma, l:T location typing
```

```
Evaluation
t | \mu \longrightarrow t' | \mu'

(E-APP1)
\frac{t_1 | \mu \longrightarrow t_1' | \mu'}{t_1 t_2 | \mu \longrightarrow t_1' t_2 | \mu'}

(E-APP2)
\frac{t_2 | \mu \longrightarrow t_2' | \mu'}{v_1 t_2 | \mu \longrightarrow v_1 t_2' | \mu'}

(E-APPABS)
(\lambda x:T_1 . t_{12}) v_2 | \mu \longrightarrow [x \mapsto v_2]t_{12} | \mu

(E-REFV)
\frac{l \notin dom(\mu)}{\text{ref } v_1 | \mu \longrightarrow l | (\mu, l \mapsto v_1)}

(E-REF)
\frac{t_1 | \mu \longrightarrow t_1' | \mu'}{\text{ref } t_1 | \mu \longrightarrow \text{ref } t_1' | \mu'}

(E-DEREFLOC)
\frac{\mu(l) = v}{l | \mu \longrightarrow v | \mu}

(E-DEREF)
\frac{t_1 | \mu \longrightarrow t_1' | \mu'}{!t_1 | \mu \longrightarrow !t_1' | \mu'}

(E-ASSIGN)
l := v_2 | \mu \longrightarrow \text{unit} | (l \mapsto v_2)\mu

(E-ASSIGN1)
\frac{t_1 | \mu \longrightarrow t_1' | \mu'}{t_1 := t_2 | \mu \longrightarrow t_1' := t_2 | \mu'}

(E-ASSIGN2)
\frac{t_2 | \mu \longrightarrow t_2' | \mu'}{v_1 := t_2 | \mu \longrightarrow v_1 := t_2' | \mu'}

continued...
```

Figure 13-1: References





## 类型

\[
\frac{x:T \in \Gamma}{\Gamma \mid \Sigma \vdash x : T} \text{(T-VAR)}
\]

\[
\frac{\Gamma, x:T_1 \mid \Sigma \vdash t_2 : T_2}{\Gamma \mid \Sigma \vdash \lambda x:T_1.t_2 : T_1 \to T_2} \text{(T-ABS)}
\]

\[
\frac{\Gamma \mid \Sigma \vdash t_1 : T_{11} \to T_{12} \quad \Gamma \mid \Sigma \vdash t_2 : T_{11}}{\Gamma \mid \Sigma \vdash t_1 t_2 : T_{12}} \text{(T-APP)}
\]

\[
\frac{}{\Gamma \mid \Sigma \vdash \text{unit} : \text{Unit}} \text{(T-UNIT)}
\]

\[
\frac{\Sigma(l) = T_1}{\Gamma \mid \Sigma \vdash l : \text{Ref } T_1} \text{(T-LOC)}
\]

\[
\frac{\Gamma \mid \Sigma \vdash t_1 : T_1}{\Gamma \mid \Sigma \vdash \text{ref } t_1 : \text{Ref } T_1} \text{(T-REF)}
\]

\[
\frac{\Gamma \mid \Sigma \vdash t_1 : \text{Ref } T_{11}}{\Gamma \mid \Sigma \vdash !t_1 : T_{11}} \text{(T-DEREF)}
\]

\[
\frac{\Gamma \mid \Sigma \vdash t_1 : \text{Ref } T_{11} \quad \Gamma \mid \Sigma \vdash t_2 : T_{11}}{\Gamma \mid \Sigma \vdash t_1 := t_2 : \text{Unit}} \text{(T-ASSIGN)}
\]

## 图 13-1: 引用（续）

不能只添加存储和存储类型，而不说明它们之间的关系。

如果 \(\Gamma \mid \Sigma \vdash t : T\) 且 \(t \mid \mu \longrightarrow t' \mid \mu'\)，则 \(\Gamma \mid \Sigma \vdash t' : T\)。（错误！）

如果我们根据关于存储中值的值的类型的一组假设进行类型检查，然后根据违反这些假设的存储进行求值，结果将是灾难性的。以下要求表达了我们需要的约束。

#### 13.5.1 定义：若存储 \(\mu\) 相对于类型上下文 \(\Gamma\) 和存储类型 \(\Sigma\) 是良好类型的，记作 \(\Gamma \mid \Sigma \vdash \mu\)，当且仅当 \(dom(\mu) = dom(\Sigma)\) 且对于每个 \(l \in dom(\mu)\) 都有 \(\Gamma \mid \Sigma \vdash \mu(l) : \Sigma(l)\)。

直观地说，如果存储中的每个值都具有存储类型所预测的类型，则存储 \(\mu\) 与存储类型 \(\Sigma\) 一致。

### 13.5.2 练习 [*]：你能找到一个上下文 \(\Gamma\)、一个存储 \(\mu\) 和两个不同的存储类型 \(\Sigma_1\) 与 \(\Sigma_2\)，使得 \(\Gamma \mid \Sigma_1 \vdash \mu\) 和 \(\Gamma \mid \Sigma_2 \vdash \mu\) 都成立吗？

我们现在可以表述更接近所需的保存属性了：

如果
\(\Gamma \mid \Sigma \vdash t : T\)
\(t \mid \mu \longrightarrow t' \mid \mu'\)
\(\Gamma \mid \Sigma \vdash \mu\)

则 \(\Gamma \mid \Sigma \vdash t' : T\)。（不太错误。）

该说法对于除了分配规则 E-REFV 之外的所有求值规则都成立。问题是，该规则产生的存储域比初始存储更大，从而使上述说法的结论失效：如果 \(\mu'\) 包含对新位置 \(l\) 的绑定，那么 \(l\) 不能在 \(\Sigma\) 的域中，且 \(t'\)（它肯定提到了 \(l\)）在 \(\Sigma\) 下不可类型化。

显然，由于求值过程中存储可以增大，我们需要允许存储类型也随之增长。这引出了类型保存属性的最终（正确）表述：

### 13.5.3 定理 [保存]：如果

\[
\Gamma \mid \Sigma \vdash t : T
\]
\[
\Gamma \mid \Sigma \vdash \mu
\]
\[
t \mid \mu \longrightarrow t' \mid \mu'
\]

则，对于某个 \(\Sigma' \cong \Sigma\)，

\[
\Gamma \mid \Sigma' \vdash t' : T
\]
\[
\Gamma \mid \Sigma' \vdash \mu'
\]

请注意，保存定理仅断言存在某个存储类型 \(\Sigma' \cong \Sigma\)（即在所有旧位置的值上与 \(\Sigma\) 一致），使得新项 \(t'\) 相对于 \(\Sigma'\) 是良好类型的；它并不告诉我们 \(\Sigma'\) 究竟是什么。当然，直观上很清楚，\(\Sigma'\) 要么就是 \(\Sigma\)，要么正好是 \((\mu, l \mapsto T_1)\)，其中 \(l\) 是新分配的位置（\(\mu'\) 域中的新元素），\(T_1\) 是在扩展存储 \((\mu, l \mapsto v_1)\) 中绑定到 \(l\) 的初始值的类型，但显式说明这一点会使定理表述复杂化而没有实际用处：上面较弱的版本已经采用了正确的形式（因为其结论蕴含其假设），可以“反复转动曲柄”并得出每一步求值序列都保持良好类型性的结论。将此与进展属性结合，我们就得到了通常的保证：“类型正确的程序永不会出错。”

要证明保存属性，我们需要几个技术性引理。第一个是对标准替换引理（9.3.8）的简单扩展。

### 13.5.4 引理 [替换]：如果 \(\Gamma, x : S \mid \Sigma \vdash t : T\) 且 \(\Gamma \mid \Sigma \vdash s : S\)，则 \(\Gamma \mid \Sigma \vdash [x \mapsto s]t : T\)。

证明：同引理 9.3.8。

下一个引理指出，将存储中某个单元的内容替换为适当类型的新值不会改变存储的整体类型。

### 13.5.5 引理：如果

\[
\Gamma \mid \Sigma \vdash \mu
\]
\[
\Sigma(l) = T
\]
\[
\Gamma \mid \Sigma \vdash v : T
\]

则 \(\Gamma \mid \Sigma \vdash [l \mapsto v]\mu\)。

证明：直接从 \(\Gamma \mid \Sigma \vdash \mu\) 的定义得出。

最后，我们需要一种针对存储的弱化引理，指出如果存储扩展了一个新位置，扩展后的存储仍然允许我们为与原存储相同的所有项赋予类型。

### 13.5.6 引理：如果 \(\Gamma \mid \Sigma \vdash t : T\) 且 \(\Sigma' \supseteq \Sigma\)，则 \(\Gamma \mid \Sigma' \vdash t : T\)。

证明：简单归纳。

现在我们可以证明主要的保存定理了。

13.5.3 的证明：对求值推导进行简单归纳，使用上述引理和类型规则的反演性质（9.3.1 的简单扩展）。

进展定理（9.3.5）的表述也必须扩展，以考虑存储和存储类型：

### 13.5.7 定理 [进展]：假设 \(t\) 是一个闭合的、良好类型的项（即，对于某些 \(T\) 和 \(\Sigma\)，\(\emptyset \mid \Sigma \vdash t : T\)）。那么要么 \(t\) 是一个值，要么，对于任何满足 \(\emptyset \mid \Sigma \vdash \mu\) 的存储 \(\mu\)，都存在某个项 \(t'\) 和存储 \(\mu'\)，使得 \(t \mid \mu \longrightarrow t' \mid \mu'\)。

证明：对类型推导进行简单归纳，遵循 9.3.5 的模式。（规范形式引理 9.3.4 需要两个额外情况，指出所有类型为 Ref T 的值都是位置，Unit.t 也是类似。）

### 13.5.8 练习 [推荐，***]：本章中的求值关系在良好类型项上是否归一化？如果是，请证明。如果不是，请在当前演算中（扩展数字和布尔值）编写一个良好类型的阶乘函数。

### 13.6 注释

本章的呈现改编自 Harper (1994, 1996) 的处理方式。Wright 和 Felleisen (1994) 以类似风格给出了相关论述。

引用（或其他计算效应）与 ML 风格多态类型推断的结合引发了一些相当微妙的问题（参见 §22.7），并在研究文献中得到了广泛关注。参见 Tofte (1990)、Hoang et al. (1993)、Jouvelot 和 Gifford (1991)、Talpin 和 Jouvelot (1992)、Leroy 和 Weis (1991)、Wright (1992)、Harper (1994, 1996) 以及其中引用的参考文献。

对可能别名进行静态预测既是编译器实现（在那里称为别名分析）也是编程语言理论中长期存在的问题。Reynolds (1978, 1989) 的一次有影响力的早期尝试创造了术语 *语法干扰控制*。这些想法最近迎来了新活跃期——参见 O'Hearn et al. (1995) 和 Smith et al. (2000)。更一般的别名推理技术在 Reynolds (1981) 和 Ishtiaq 和 O'Hearn (2001) 以及其中引用的其他参考文献中有所讨论。

关于垃圾回收的全面讨论可见 Jones 和 Lins (1996)。Morrisett et al. (1995) 给出了更语义化的处理。

> 找出这种效应的原因，
> 或者更确切地说，找出这种缺陷的原因，
> 因为这种有缺陷的效应是由原因引起的。
> ——《哈姆雷特》第二幕第二场，第 101 行

> 指向月亮的手指不是月亮。——佛教谚语




## 14 异常

在第 13 章中，我们了解了如何将纯简单类型 λ-演算的简单操作语义扩展为带可变引用的语义，并考虑了这种扩展对类型规则和类型安全性证明的影响。在本章中，我们对原始计算模型进行了另一种扩展：引发和处理异常。

现实世界中的编程充满了这样的情况：函数需要向其调用者发出信号，表明它出于某种原因无法执行任务——因为某些计算会涉及除以零或算术溢出，查找键在字典中缺失，数组索引越界，文件找不到或无法打开，发生了灾难性事件，例如系统内存耗尽或用户终止进程等。

其中一些异常情况可以通过使函数返回变体（或选项类型）来发出信号，如我们在 §11.10 中所见。但在异常情况真正属于异常的情况下，我们可能不希望强迫函数的每个调用者都处理它们可能发生的可能性。相反，我们可能更希望异常情况导致控制权直接转移到程序中某个更高级别定义的异常处理程序——或者（如果异常情况足够罕见，或者调用者无论如何都无法从中恢复）直接中止程序。我们首先考虑后一种情况（§14.1），其中异常是整个程序中止，然后添加捕获和从异常中恢复的机制（§14.2），最后完善这两种机制，以允许在异常站点和处理程序之间传递额外的程序员指定数据（§14.3）。

| | |
|---|---|
| - error | 扩展 λ→ (9-11) |
| **新语法形式** | **新类型规则** |
| t ::= ... | Γ ⊢ t : T |
| error | Γ ⊢ error : T (T-ERROR) |
| 术语：运行时错误 | |
| **新求值规则** | |
| t → t' | |
| error t2 → error (E-APPERR1) | |
| v1 error → error (E-APPERR2) | |

图 14-1：错误

### 14.1 引发异常

让我们先通过将简单类型 λ-演算丰富为信号异常的最简单机制来开始：一个术语 error，当被求值时，会完全中止其出现的术语的求值。图 14-1 详细说明了所需的扩展。

为 error 编写规则时的主要设计决策是如何在操作语义中形式化“异常终止”。我们采用的简单权宜之计是让 error 本身成为中止程序的结果。规则 E-APPERR1 和 E-APPERR2 捕获了这种行为。E-APPERR1 表示，如果我们在尝试将应用的左侧归约为值时遇到术语 error，则应立即将 error 作为应用的结果。同样，E-APPERR2 表示，如果我们在将应用的参数归约为值时遇到错误，则应放弃对应用的工作并立即产生 error。

请注意，我们没有将 error 包含在值的语法中——只包含在术语的语法中。这保证了 E-APPABS 和 E-APPERR2 规则的左侧永远不会重叠——即，没有歧义，即我们是应该通过执行应用（产生 0 作为结果）来求值术语

```
(\x:Nat.0) error
```

还是中止：只有后者是可能的。同样，在 E-APPERR2 中使用元变量 v1（而不是 t1，范围为任意术语）的事实强制求值器在中止应用之前等待应用的左侧归约为值，即使右侧是 error。因此，像

```
(fix (\x:Nat.x)) error
```

这样的术语会发散而不是中止。这些条件确保求值关系保持确定性。

类型规则 T-Error 也很有趣。由于我们可能希望在任何上下文中引发异常，术语 error 形式可以具有任何类型。

```
(\x:Bool.x) error;
```

它具有类型 Bool。在

```
(\x:Bool.x) (error true);
```

它具有类型 Bool → Bool。

error 类型的这种灵活性在实现类型检查算法时会带来一些困难，因为它打破了语言中每个可类型化的术语都有唯一类型的属性（定理 9.3.3）。这可以通过多种方式处理。在具有子类型的语言中，我们可以给 error 分配最小类型 Bot（参见 §15.4），它可以根据需要*提升*为任何其他类型。在具有参数多态的语言中（参见第 23 章），我们可以给 error 分配多态类型 ∀X.X，它可以*实例化*为任何其他类型。这两种技巧都允许将 error 的无限多种可能类型紧凑地表示为单一类型。

#### 14.1.1 练习 [*]：仅要求程序员在每个使用上下文中为 error 注明其预期类型，难道不是更简单吗？

带异常的语言的类型保持属性与以前一样：如果一个术语具有类型 T，并且我们让它求值一步，结果仍然具有类型 T。然而，进展属性需要稍作修正。在其原始形式中，它表示一个类型良好的程序必须求值为一个值（或发散）。但现在我们引入了一个非值的正规形式 error，它当然可以是类型良好的程序求值的结果。我们需要重新表述进展以允许这种情况。

#### 14.1.2 定理（进展）：假设 t 是一个闭合的、类型良好的正规形式。那么要么 t 是一个值，要么 t = error。

### 14.2 处理异常

error 的求值规则可以被视为“展开调用栈”，丢弃挂起的函数调用，直到错误传播到

| | |
|---|---|
| **新语法形式** | |
| t ::= ... | |
| try t with t | |
| 术语：捕获错误 | |
| t1 → t1' | |
| try t1 with t2 → try t1' with t2 (E-TRY) | |
| **新求值规则** | |
| t → t' | |
| try v1 with t2 → v1 (E-TRYV) | |
| try error with t2 → t2 (E-TRYERROR) | |
| **新类型规则** | |
| Γ ⊢ t : T | |
| Γ ⊢ t1 : T   Γ ⊢ t2 : T | |
| Γ ⊢ try t1 with t2 : T (T-TRY) | |
| Γ ⊢ t : T | |

图 14-2：错误处理

到顶层。在具有异常的语言的实际实现中，情况正是如此：调用栈由一组活动记录组成，每个活动函数调用对应一个；引发异常会导致活动记录从调用栈中弹出，直到栈变为空。

在大多数具有异常的语言中，也可以在调用栈中安装异常处理程序。当引发异常时，活动记录会从调用栈中弹出，直到遇到异常处理程序，然后求值继续使用该处理程序。换句话说，异常充当非本地控制转移，其目标是最近安装的异常处理程序（即调用栈上最近的一个）。

我们对异常处理程序的表述，总结在图 14-2 中，与 ML 和 Java 都相似。表达式 try t1 with t2 的意思是“返回求值 t1 的结果，除非它中止，在这种情况下求值处理程序 t2 代替。”求值规则 E-TRYV 表示，当 t1 已归约为值 v1 时，我们可以丢弃 try，因为我们知道它不会被需要。另一方面，E-TRYERROR 表示，如果求值 t1 导致 error，那么我们应该用 t2 替换 try，并从那里继续求值。E-TRY 告诉我们，直到 t1 被归约为值或 error，我们应该继续对其进行求值，并让 t2 保持不变。

try 的类型规则直接遵循其操作语义。整个 try 的结果可以是主体 t1 的结果，也可以是处理程序 t2 的结果；我们只需要要求它们具有相同的类型 T，这也是 try 的类型。

类型安全性属性及其证明与前一节基本保持不变。




-> exceptions
Extends \lambda_... (9-1)

新增语法形式

t ::= ...
raise t 抛出异常
try t with t 处理异常

项：
try v1 with t2 -> v1 (E-TRYV)
try raise v11 with t2 -> t2 v11 (E-TRYRAISE)

新增求值规则
(raise v11) t2 -> raise v11 (E-APPRAISE1)
v1 (raise v21) -> raise v21 (E-APPRAISE2)
t1 -> t1'
raise t1 -> raise t1' (E-RAISE)
raise (raise v11) -> raise v11 (E-RAISE RAISE)

t1 -> t1'
try t1 with t2 -> try t1' with t2 (E-TRY)

新增类型规则
```
|- t : T
|- t1 : T_exn
|- raise t1 : T (T-EXN)

|- t1 : T |- t2 : T_exn -> T
|- try t1 with t2 : T (T-TRY)
```

图 14-3：带值异常

### 14.3 带值异常

§14.1 和 §14.2 中引入的机制允许函数向其调用方发出“发生了不寻常事情”的信号。通常将关于发生了哪种不寻常事情的额外信息发回是很有用的，因为处理程序需要采取的操作——无论是恢复并重试，还是向用户呈现可理解的错误消息——可能取决于这些信息。

图 14-3 展示了如何丰富我们的基本异常处理构造，使每个异常都携带一个值。该值的类型写作 T_exn。目前，我们不对该类型的确切性质做出规定；下面，我们将讨论几种替代方案。

原子项 error 被项构造子 raise t 取代，其中 t 是我们想要传递给异常处理程序的额外信息。try 的语法保持不变，但 try t1 with t2 中的处理程序 t2 现在被解释为一个函数，它将额外信息作为参数。

求值规则 E-TRYRAISE 实现了这种行为，从主体 t1 中获取 raise 携带的额外信息并将其传递给处理程序 t2。E-APPRAISE1 和 E-APPRAISE2 通过应用传播异常，就像图 14-1 中的 E-APPERR1 和 E-APPERR2 一样。但是请注意，这些规则只允许传播其额外信息是值的异常；如果我们尝试求值一个带有自身还需要求值的额外信息的 raise，这些规则将阻塞，迫使我们先使用 E-RAISE 求值额外信息。E-RAISE 传播在我们*正在*求值要随其他异常一起发送的额外信息期间可能发生的异常。E-TRY 告诉我们，一旦 try 的主体归约为一个值，就可以丢弃该 try，就像我们在 §14.2 中所做的那样。E-TRY 指导求值器对 try 的主体进行求值，直到它变成一个值或一个 raise。

类型规则反映了这些行为的变化。在 T-RAISE 中，我们要求额外信息具有类型 T_exn，然后整个 raise 可以被赋予上下文可能要求的任何类型 T。在 T-TRY 中，我们检查处理程序 t2 是一个函数，给定类型为 T_exn 的额外信息，产生与 t1 相同类型的结果。

最后，让我们考虑 T_exn 的一些替代方案。

- 1. 我们可以将 T_exn 取为仅 Nat。这对应于例如 Unix 操作系统函数使用的 errno 约定：每个系统调用返回一个数字“错误代码”，0 表示成功，其他值报告各种异常情况。

- 2. 我们可以将 T_exn 取为 String，这避免了在表中查找错误编号，并允许抛出异常的位置在需要时构建更具描述性的消息。这种额外灵活性的代价是，错误处理程序现在可能需要 *解析* 这些字符串以了解发生了什么。

- 3. 如果我们将 T_exn 定义为一个变体类型，则可以保持传递更具信息性异常的能力，同时避免字符串解析：

```
T_exn = <divideByZero: Unit,
overflow: Unit,
fileNotFound: String,
fileNotReadable: String,
... >
```

这种方案允许处理程序使用简单的 case 表达式区分异常类型。此外，不同的异常可以携带不同类型的附加信息：例如 divideByZero 等异常不需要额外信息，fileNotFound 可以携带一个字符串，指示发生错误时正在打开哪个文件，等等。

这种替代方案的问题是，它相当不灵活，要求我们*预先*确定任何程序都可能抛出的完整异常集合（即变体类型 T_exn 的标签集合）。这不给程序员声明特定于应用程序的异常留下余地。

- 4. 同样的想法可以改进，通过将 T_exn 取为可扩展变体类型，为用户定义的异常留出余地。ML 采用了这一想法，提供了一个名为 exn^1 的单个可扩展变体类型。在当前环境下，ML 声明 exception T of T 可以理解为“确保 l 与变体类型 T_exn^2 中已存在的任何标签都不同，并从现在起让 T_exn 为 <l1 : T1 ... ln : Tn ; l : T>，其中 l1 : T1 到 ln : Tn 是此声明之前的可能变体。”

ML 中抛出异常的语法是 raise l(t)，其中 l 是当前作用域中定义的异常标签。这可以理解为标记运算符和我们简单的 raise 的组合：

```
raise l(t) def = raise (<l => t> as T_exn)
```

同样，ML 的 try 构造可以使用我们简单的 try 加上一个 case 来去语法糖：

```
try t with l(x) -> h def = try t with
λe:T_exn. case e of
<l => x => h
| _ => raise e
```

case 检查抛出的异常是否带有标签 l。如果是，它将异常携带的值绑定到变量 x 并求值处理程序 h。如果不是，它会落入 else 子句，该子句重新抛出异常。异常将继续传播（并可能被捕获和重新抛出），直到它要么到达想要处理它的处理程序，要么到达顶层并中止整个程序。

- 5. Java 使用类而不是可扩展变体来支持用户定义的异常。该语言提供了一个内置类 Throwable；Throwable 的实例或其任何子类都可以在 throw（与我们的 raise 相同）或 try ... catch（与我们的 try ... with 相同）语句中使用。新异常可以简单通过定义 Throwable 的新子类来声明。

实际上，这种异常处理机制与 ML 的机制之间存在密切对应关系。粗略地说，Java 中的异常对象在运行时由一个指示其类的标签表示（这直接对应于 ML 中的可扩展变体标签）加上一个实例变量记录（对应于由该标签标记的额外信息）。

Java 异常在几个方面比 ML 异常更进一步。一方面，异常标签上存在一个自然的偏序关系，由子类排序生成。对异常 l 的处理程序实际上会捕获所有携带类 l 或 l 的任何子类对象的异常。另一方面，Java 区分异常（内置类 Exception 的子类——Exception 是 Throwable 的子类，应用程序可能希望捕获并尝试从中恢复）和错误（Error 的子类——Error 也是 Throwable 的子类），后者指示通常应仅终止执行的严重情况。两者之间的关键区别在于类型检查规则，后者要求方法显式声明它们可能抛出哪些异常（但不包括错误）。

- 14.3.1 练习 [***]: 上文第 4 种替代方案中关于可扩展变体类型的解释相当非正式。展示如何使其精确。

- 14.3.2 练习 [***]: 我们上面指出，Java 异常（Exception 的子类）比 ML 中的异常（或我们在这里定义的异常）控制更严格：方法可能抛出的每个异常都必须在方法的类型中声明。将你对练习 14.3.1 的解决方案扩展，使函数的类型不仅指示其参数和结果类型，还指示它可能抛出的异常集合。证明你的系统是类型安全的。

- 14.3.3 练习 [***]: 许多其他控制构造可以使用本章中见过的类似技术来形式化。熟悉 Scheme 的“带当前延续调用”（call/cc）运算符（参见 Clinger, Friedman, and Wand, 1985; Kelsey, Clinger, and Rees, 1998; Dybvig, 1996; Friedman, Wand, and Haynes, 2001）的读者可能会乐于尝试基于类型 Cont T 的 T-延续（即期望类型为 T 的参数的延续）来制定类型规则。





## 第三部分

## 子类型

## 15 子类型

我们在过去几章中研究了在简单类型λ演算框架内各种语言特性的类型行为。本章讨论一个更根本的扩展：子类型（有时称为子类型多态）。与我们迄今研究的特性不同，那些特性或多或少可以相互正交地表述，而子类型是一个横跨各特性的扩展，以非平凡的方式与大多数其他语言特性相互作用。

子类型是面向对象语言的典型特征，常被认为是面向对象风格的基本特征。我们将在第18章详细探讨这种联系；目前，我们在一个更简化的环境中介绍子类型，仅包含函数和记录，其中大多数有趣的问题已经出现。§15.5讨论了子类型与我们在前几章中看到的其他一些特性的组合。在最后一节（15.6）中，我们考虑一种更精细的子类型语义，其中子类型的使用对应于运行时强制转换的插入。

### 15.1 子类型

没有子类型，简单类型λ演算的规则会令人恼火地僵化。类型系统坚持参数类型必须精确匹配函数的定义域类型，这会导致类型检查器拒绝许多程序员看来显然行为良好的程序。例如，回顾函数应用的类型规则：

\(\frac{\Gamma \vdash t_1 : T_{11} \to T_{12} \quad \Gamma \vdash t_2 : T_{11}}{\Gamma \vdash t_1 \ t_2 : T_{12}}\) (T-APP)

本章研究的演算是 \(\lambda_\to\)，即带有子类型（图15-1）和记录（15-3）的简单类型λ演算；相应的OCaml实现是 rcdsub。（一些示例也使用数字；检查这些需要 fullsub。）

根据此规则，行为良好的项

```
(\lambda r: {x:Nat}. r.x) {x=0, y=1}
```

不可类型化，因为参数的类型是 {x:Nat, y:Nat}，而函数接受 {x:Nat}。但是，显然，该函数只要求其参数是一个具有字段 x 的记录；它不关心参数可能或不可能具有哪些其他字段。此外，我们可以从函数的类型中看出这一点——我们不需要查看其主体来验证它不使用除 x 以外的任何字段。将类型为 {x:Nat, y:Nat} 的参数传递给期望类型 {x:Nat} 的函数总是安全的。

子类型的目标是细化类型规则，使其能够接受像上面这样的项。我们通过形式化“某些类型比其他类型更具信息性”的直觉来实现这一点：我们说 S 是 T 的子类型，写作 S <: T，意思是任何类型为 S 的项都可以安全地用于期望类型为 T 的项的上下文中。这种子类型观点通常被称为安全替换原则。

更简单的直觉是将 S <: T 读作“由 S 描述的每个值也由 T 描述”，即 S 的元素是 T 的元素的子集。我们将在 §15.6 中看到，其他更精细的子类型解释有时很有用，但这种子类型语义对大多数目的来说已经足够。

类型关系与这种子类型关系之间的桥梁是通过添加一个新的类型规则——所谓的子含规则——提供的：

```
Γ ⊢ t : S   S <: T
-------------------
      Γ ⊢ t : T
(T-SUB)
```

这条规则告诉我们，如果 S <: T，那么 S 的每个元素 t 也是 T 的元素。例如，如果我们定义子类型关系使得 {x:Nat, y:Nat} <: {x:Nat}，那么我们可以使用规则 T-SUB 推导出 ⊢ {x=0, y=1} : {x:Nat}，这正是我们需要的，以使我们的激励示例通过类型检查。

### 15.2 子类型关系

子类型关系被形式化为一组推导规则，用于推导形式为 S <: T 的语句，读作“S 是 T 的子类型”（或“T 是 S 的超类型”）。我们分别考虑每种类型形式（函数类型、记录类型等）；对于每一种，我们引入一条或多条规则，形式化在何种情况下可以安全地允许一种形式类型的元素用于期望另一种类型的情况。

在讨论特定类型构造子的规则之前，我们做两个一般规定：首先，子类型应该是自反的，

```
S <: S
(S-REFL)
```

其次，它应该是传递的：

$$\frac{S <: U \quad U <: T}{S <: T}$$ (S-TRANS)

这些规则直接源于安全替换的直觉。

现在，对于记录类型，我们已经看到，如果 T 的字段比 S 少，我们希望将类型 S = {k1:S1, ..., kn:Sn} 视为 T = {l1:T1, ..., lm:Tm} 的子类型。特别是，在记录类型的末尾“遗忘”某些字段是安全的。所谓的宽度子类型规则捕捉了这一直觉：

$$\{l_i:T_i\}^{i \in 1..m} <: \{l_i:T_i\}^{i \in 1..n}$$ (S-RCDWIDTH)

“较小”的类型——子类型——是具有更多字段的类型，这可能令人惊讶。理解这一点的最简单方法是采用比我们在 §11.8 中更宽松的记录类型观点，将记录类型 {x:Nat} 视为描述“至少具有一个类型为 Nat 的字段 x 的所有记录的集合”。值 {x=3} 和 {x=5} 是此类型的元素，{x=3, y=100} 和 {x=3, a=true, b=true} 也是。同样，记录类型 {x:Nat, y:Nat} 描述至少具有字段 x 和 y（均为类型 Nat）的记录。值 {x=3, y=100} 和 {x=3, y=100, z=true} 是此类型的成员，但 {x=3} 不是，{x=3, a=true, b=true} 也不是。因此，属于第二种类型的值集合是属于第一种类型的值集合的真子集。更长的记录构成了更苛刻——即更具信息性——的规范，因此描述了更小的值集合。

宽度子类型规则仅适用于公共字段相同的记录类型。允许各个字段的类型变化也是安全的，只要两个记录中每个对应字段的类型处于子类型关系中。深度子类型规则表达了这一直觉：对每个 i，Si <: Ti，

$$\{l_i:S_i\}^{i \in 1..n} <: \{l_i:T_i\}^{i \in 1..n}$$ (S-RCDDEPTH)

以下子类型推导同时使用 S-RCDWIDTH 和 S-RCDDEPTH 来表明嵌套记录类型 {x:{a:Nat, b:Nat}, y:{m:Nat}} 是 {x:{a:Nat}, y:{}} 的子类型：

{a:Nat, b:Nat} <: {a:Nat}       S-RCDWIDTH   {m:Nat} <: {}       S-RCDDEPTH
--------------------------------------------------------------------------------
{x:{a:Nat, b:Nat}, y:{m:Nat}} <: {x:{a:Nat}, y:{}}

如果我们想使用 S-RCDDEPTH 来细化仅一个记录字段的类型（而不是像上面示例中那样细化每个字段），可以使用 S-REFL 为其他字段获得平凡的子类型推导。

{a:Nat, b:Nat} <: {a:Nat}       S-RCDWIDTH   {m:Nat} <: {m:Nat}   S-REFL
--------------------------------------------------------------------------------
{x:{a:Nat, b:Nat}, y:{m:Nat}} <: {x:{a:Nat}, y:{m:Nat}}   S-RCDDEPTH

我们也可以使用传递规则 S-TRANS 来组合宽度和深度子类型。例如，我们可以通过提升一个字段的类型并丢弃另一个字段来获得一个超类型：

```
{a:Nat,b:Nat}
<: {a:Nat}   S-RCDWIDTH
--------------------------------------- S-RCDWIDTH
{x:{a:Nat,b:Nat}, y:{m:Nat}} <: {x:{a:Nat,b:Nat}}
--------------------------------------- S-RCDDEPTH
{x:{a:Nat,b:Nat}, y:{m:Nat}} <: {x:{a:Nat}}
------------------------------------------------- S-TRANS
{x:{a:Nat,b:Nat}, y:{m:Nat}} <: {x:{a:Nat}}
```

我们最后一条记录子类型规则源于这样一个观察：记录中字段的顺序不会影响我们安全地使用它的方式，因为我们在构建记录后能做的唯一事情——即投影其字段——对字段的顺序不敏感。

```
{kj:Sj}j∈J is a permutation of {1:T1;...;n:Tn}
{kj:Sj}j∈J <: {1:T1;...;n:Tn}   (S-RCDPERM)
```

例如，S-RCDPERM 告诉我们 {c:Top,b:Bool,a:Nat} 是 {a:Nat,b:Bool,c:Top} 的子类型，反之亦然。（这意味着子类型关系不会是反对称的。）

S-RCDWIDTH 可以与 S-RCDDEPTH 和 S-TRANS 结合使用，以丢弃记录类型中任何位置的字段，而不仅仅是末尾。

#### 15.2.1 练习 [*]: 绘制一个推导，表明 {x:Nat,y:Nat,z:Nat} 是 {y:Nat} 的子类型。

S-RCDWIDTH, S-RCDDEPTH, and S-RCDPERM each embody a different sort of flexibility in the use of records. For purposes of discussion, it is useful to present them as three separate rules. In particular, there are languages that allow some of them but not others; for example, most variants of Abadi and Cardelli's object calculus (1996) omit width subtyping. However, for purposes of implementation it is more convenient to combine them into a single macro-rule that does all three things at once. This rule is discussed in the next chapter (cf. page 211).

Since we are working in a higher-order language, where not only numbers and records but also functions can be passed as arguments to other functions, we must also give a subtyping rule for function types—i.e., we must specify under what circumstances it is safe to use a function of one type in a context where a different function type is expected.

```
T1 <: S1   S2 <: T2
--------------------- (S-ARROW)
S1->S2 <: T1->T2
```





注意，子类型关系的方向在左侧前提的参数类型上是相反的（逆变），而对于结果类型本身则是同向的（协变）。其直觉是，如果我们有一个类型为 S1 -> S2 的函数 f，那么我们知道 f 接受类型 S1 的元素；显然，f 也会接受 S1 的任何子类型 T1 的元素。f 的类型还告诉我们它返回类型 S2 的元素；我们也可以将这些结果视为属于 S2 的任何超类型 T2。也就是说，任何类型为 S1 -> S2 的函数 f 也可以被视为具有类型 T1 -> T2。

另一种观点是，只要在此上下文中可能传递给函数的参数不会让它感到意外（T1 <: S1），并且它返回的结果不会让上下文感到意外（S2 <: T2），就可以安全地允许一个类型为 S1 -> S2 的函数在期望另一个类型 T1 -> T2 的上下文中使用。

最后，拥有一个是所有类型超类型的类型很方便。我们引入一个新的类型常量 Top，加上一条使 Top 成为子类型关系中最大元素的规则。

```
S <: Top
(S-Top)
```

§15.4 进一步讨论了 Top。

从形式上讲，子类型关系是我们给出的规则下的最小封闭关系。为便于参考，图 15-1、15-2 和 15-3 重述了带记录和子类型的简单类型 lambda 演算的完整定义，突出了本章中添加的语法形式和规则。请注意，自反性和传递性规则的存在意味着子类型关系显然是一个预序；然而，由于记录置换规则，它不是偏序：存在许多不同类型的对，其中每个类型都是另一个的子类型。

为了结束对子类型关系的讨论，让我们验证本章开头的示例现在可以通过类型检查。使用以下缩写以避免超出页面边缘，

```
f def = \r:{x:Nat}.r.x    Rx def = {x:Nat}
xy def = {x=0,y=1}        Rxy def = {x:Nat,y:Nat}
```

并假设数值常量的常规类型规则，我们可以构建类型语句 |- f xy : Nat 的推导，如下：

```
|- 0 : Nat   |- 1 : Nat
--------------------- T-RCD
|- xy : Rxy   Rxy <: Rx
--------------------- T-SUB
|- f : Rx->Nat   |- xy : Rx
--------------------- T-APP
|- f xy : Nat
```

### 语法

t ::= x 变量
| \(\lambda\)x:T. t 抽象
| t t 应用

v ::= \(\lambda\)x:T. t 抽象值

T ::= Top 最大类型
| T \(\rightarrow\) T 函数类型

\(\Gamma\) ::= \(\emptyset\) 空上下文
| \(\Gamma\), x:T 术语变量绑定

### 子类型

S <: S (S-REFL)

S <: U   U <: T
---------------- (S-TRANS)
S <: T

S <: Top (S-TOP)

T1 <: S1   S2 <: T2
------------------- (S-ARROW)
S1 -> S2 <: T1 -> T2

### 求值

t1 -> t1'
---------------- (E-APP1)
t1 t2 -> t1' t2

t2 -> t2'
---------------- (E-APP2)
v1 t2 -> v1 t2'

(\(\lambda\)x:T11. t12) v2 -> [x -> v2]t12 (E-APPABS)

### 类型

x:T in \(\Gamma\)
---------------- (T-VAR)
\(\Gamma\) |- x : T

\(\Gamma\), x:T1 |- t2 : T2
------------------------- (T-ABS)
\(\Gamma\) |- \(\lambda\)x:T1. t2 : T1 -> T2

\(\Gamma\) |- t1 : T1 -> T2   \(\Gamma\) |- t2 : T1
----------------------------------------- (T-APP)
\(\Gamma\) |- t1 t2 : T12

\(\Gamma\) |- t : S   S <: T
------------------------- (T-SUB)
\(\Gamma\) |- t : T

图 15-1: 带子类型的简单类型 lambda 演算 (\(\lambda_{<:}\))

### 15.2.2 练习 [*]: 这是 \(\vdash\) f xy : Nat 的 *唯一* 推导吗？

### 15.2.3 练习 [*]: (1) {a:Top, b:Top} 有多少个不同的超类型？
(2) 你能在子类型关系中找到一个无限下降链吗——即，一个类型的无限序列 S0、S1 等，使得每个 S(i+1) 都是 Si 的子类型？(3) 无限上升链呢？

### 15.2.4 练习 [*]: 是否存在一个是所有其他类型子类型的类型？是否存在一个是所有其他箭头类型超类型的箭头类型？

### 新的语法形式

| | 术语： |
|---|---|
| t ::= ... | 记录 |
| {l_i = t_i^{i \in L}} | |
| t.l | 投影 |
| ... | |
| v ::= ... | 值： |
| {l_i = v_i^{i \in L}} | 记录值 |
| ... | |
| T ::= ... | 类型： |
| {l_i : T_i^{i \in L}} | 记录类型 |
| ... | |
| 新的求值规则 | |
| {l_i = v_i^{i \in L}} . l_j \rightarrow v_j | |
| | |
| | 新的类型规则 |
| | 对每个 i \(\Gamma \vdash t_i : T_i\) |
| | \(\Gamma \vdash \{l_i = t_i^{i \in L}\} : \{l_i : T_i^{i \in L}\}\) (T-RCD) |
| | \(\Gamma \vdash t : \{l_i : T_i^{i \in L}\}\) |
| | \(\Gamma \vdash t.l_j : T_j\) (T-PROJ) |

图 15-2: 记录（与图 11-7 相同）

### 新的子类型规则

S <: T

{l_i : T_i^{i \in L \cup K}} <: {l_i : T_i^{i \in L}} (S-RCD WIDTH)

对每个 i S_i <: T_i
{l_i : S_i^{i \in L}} <: {l_i : T_i^{i \in L}} (S-RCD DEPTH)

{k_j : S_j^{j \in L}} 是 {l_i : T_i^{i \in L}} 的一个置换
{k_j : S_j^{j \in L}} <: {l_i : T_i^{i \in L}} (S-RCD PERM)

图 15-3: 记录和子类型

### 15.2.5 练习 [**]: 假设我们用 §11.6 中描述的乘积类型构造子 T_1 \times T_2 扩展该演算。添加如下子类型规则是很自然的

S_1 <: T_1   S_2 <: T_2
--------------------- (S-PROD DEPTH)
S_1 \times S_2 <: T_1 \times T_2

该规则对应于记录的 S-RCD DEPTH。那么，为乘积添加宽度子类型规则也是个好主意吗？

T_1 \times T_2 <: T_1 (S-PROD WIDTH)

也是？

### 15.3 子类型和类型的属性

在确定了带子类型的 lambda 演算的定义后，我们现在需要做一些工作来验证它是合理的——特别是，简单类型 lambda 演算的保存和进展定理在存在子类型的情况下继续成立。

#### 15.3.1 练习 [推荐, ★★]: 在继续阅读之前，尝试预测可能出现的困难。特别是，假设我们在定义子类型关系时犯了一个错误，除了上述规则外还包含了一条虚假的子类型规则。系统的哪些属性可能会失效？另一方面，假设我们省略了一条子类型规则——那么任何属性都可能会失效吗？

我们首先记录子类型关系的一个关键属性——即简单类型 lambda 演算中类型关系反演引理的类比（引理 9.3.1）。如果我们知道某个类型 S 是箭头类型的子类型，那么子类型反演引理告诉我们 S 本身必须是箭头类型；此外，它告诉我们箭头的左侧必须是（逆变地）相关的，右侧也必须是（协变地）相关的。当已知 S 是记录类型的子类型时，也有类似的考虑：我们知道 S 具有更多字段（S-RCD WIDTH），按某种顺序（S-RCD PERM），并且公共字段的类型处于子类型关系中（S-RCD DEPTH）。

### 15.3.2 引理 [子类型关系反演]:

- 1. 如果 S <: T1 -> T2，则 S 具有形式 S1 -> S2，且 T1 <: S1 且 S2 <: T2。
- 2. 如果 S <: {l_i : T_i}_{i \in 1..n}，则 S 具有形式 {k_j : S_j}_{j \in 1..m}，且至少标签 {l_1...l_n} = {k_1...k_m} —— 并且标签 l_j = k_j —— 并且对于每个公共标签 l_j = k_j，S_j <: T_j。

证明：练习 [推荐, ★★]。

为了证明求值过程中类型被保存，我们首先从类型关系的反演引理入手（参见简单类型 lambda 演算的引理 9.3.1）。我们不以最一般的形式陈述该引理，而是仅给出下面保存定理证明中实际需要的情况。（最一般形式可以从下一章的算法子类型关系中读出，定义 16.2.2。）

### 15.3.3 引理:

- 1. 如果 \(\Gamma \vdash \lambda x:S_1.s_2 : T_1 \to T_2\)，则 \(T_1 <: S_1\) 且 \(\Gamma, x:S_1 \vdash s_2 : T_2\)。

- 2. 如果 \(\Gamma \vdash \{k_a \Rightarrow s_a\}_{a \in M} : \{l_l : \tau_l\}_{l \in N}\)，则 \(\{l_l : \tau_l\}_{l \in N} \subseteq \{k_a \Rightarrow s_a\}_{a \in M}\) 且对于每个公共标签 \(k_a = l_l\)，\(\Gamma \vdash s_a : \tau_l\)。

证明：对类型推导进行简单的归纳，对于 T-Sub 情况使用引理 15.3.2。

接下来，我们需要类型关系的替换引理。该定理的陈述与简单类型 lambda 演算（引理 9.3.8）不变，其证明几乎相同。

### 15.3.4 Lambda [替换]: 如果 \(\Gamma, x : S \vdash t : T\) 和 \(\Gamma \vdash s : S\)，则 \(\Gamma \vdash [x \mapsto s]t : T\)。

证明：通过对类型推导进行归纳。我们需要为 T-Sub 以及记录类型规则 T-RCD 和 T-PROJ 添加新情况，直接使用归纳假设。其余部分与 9.3.8 的证明完全相同。

现在，保存定理的陈述与之前相同。然而，其证明在几个地方因子类型而有些复杂。

### 15.3.5 定理 [保存]: 如果 \(\Gamma \vdash t : T\) 且 \(t \to t'\)，则 \(\Gamma \vdash t' : T\)。

证明：对类型推导进行简单的归纳。大多数情况与简单类型 lambda 演算的保存证明（9.3.9）类似。我们需要为记录类型规则和子类型化添加新情况。

情况 T-VAR: t = x

不可能发生（变量没有求值规则）。

情况 T-ABS: t = \(\lambda x:T_1.t_2\)

不可能发生（t 已经是一个值）。

情况 T-APP: t = t_1 t_2 \quad \(\Gamma \vdash t_1 : T_{11} \to T_{12}\) \quad \(\Gamma \vdash t_2 : T_{11}\) \quad T = T_{12}

从图 15-1 和 15-2 的求值规则来看，\(t \to t'\) 可以通过三条规则推导：E-APP1、E-APP2 和 E-APPABS。按情况进行分析。

子情况 E-APP1: t_1 \to t_1' \quad t' = t_1' t_2

结果由归纳假设和 T-APP 得出。

子情况 E-APP2: t_1 = v_1 \quad t_2 \to t_2' \quad t' = v_1 t_2'

类似。

子情况 E-APPABS: t_1 = \lambda x:S_{11}.t_{12} \quad t_2 = v_2 \quad t' = [x \mapsto v_2]t_{12}

根据引理 15.3.3(1)，\(T_{11} <: S_{11}\) 且 \(\Gamma, x:S_{11} \vdash t_{12} : T_{12}\)。根据 T-SUB，\(\Gamma \vdash t_2 : S_{11}\)。由此及替换引理（15.3.4），我们得到 \(\Gamma \vdash t' : T_{12}\)。





情况 T-RCD: t = {li = ti}i∈1..n, Γ ⊢ ti : Ti for each i, T = {li : Ti}i∈1..n

唯一左侧为记录的求值规则是 E-RCD。从该规则的前提可知，对于某个字段 tj，有 tj → t'j。该结果由归纳假设（应用于相应的假设 Γ ⊢ tj : Tj）和 T-RCD 得出。

情况 T-PROJ: t = t1.l, Γ ⊢ t1 : {li : Ti}i∈1..n, T = Tj

根据图 15-1 和 15-2 中的求值规则，可知 t → t' 可由两条规则推导：E-PROJ、E-PROJRCD。

子情况 E-PROJ: t1 → t1', t' = t1'.l

该结果由归纳假设和 T-PROJ 得出。

子情况 E-PROJRCD: t1 = {kj = vj}j∈1..m, l'j = kj, t' = vb。根据引理 15.3.3(2)，我们有 ({li : Ti}i∈1..n ⊆ {kj : vj}j∈1..m)，且对于每个 kj = l'j，Γ ⊢ va : Tj。特别是，Γ ⊢ vb : Tj，正如所期望的那样。

情况 T-SUB: t : S, S <: T

根据归纳假设，Γ ⊢ t' : S。根据 T-SUB，Γ ⊢ t : T。

要证明带类型的术语不会卡住，我们（如第 9 章所示）从规范形式引理开始，该引理告诉我们属于箭头类型和记录类型的值的可能形式。

### 15.3.6 引理 [规范形式]:

- 1. 如果 v 是类型 T1 -> T2 的闭合值，则 v 形式为 λx : S1 . t2。
- 2. 如果 v 是类型 { li : Ti }i∈1..n 的闭合值，则 v 形式为 { kj = vj }j∈1..m，且 { li }i∈1..n ⊆ { kj }j∈1..m。

证明：练习 [推荐, ***]。

进展定理及其证明现在与我们在简单类型 lambda 演算中看到的非常接近。处理子类型的大部分负担已被推入规范形式引理，此处只需做少量小的更改。

### 15.3.7 定理 [进展]:

定理 [进展]: 如果 t 是闭合且带类型的术语，那么要么 t 是一个值，要么存在某个 t' 使得 t → t'。

证明：通过对类型推导的直接归纳。变量情况不可能发生（因为 t 是闭合的）。lambda 抽象的情况是直接的，因为抽象是值。其余情况更有趣。

情况 T-APP: t = t1 t2, Γ ⊢ t1 : T11 -> T12, Γ ⊢ t2 : T11, T = T12

根据归纳假设，要么 t1 是一个值，要么它可以进行一步求值；t2 亦然。如果 t1 可以进行一步，则规则 E-APP1 适用于 t。如果 t1 是一个值且 t2 可以进行一步，则规则 E-APP2 适用。最后，如果 t1 和 t2 都是值，则规范形式引理 (15.3.6) 告诉我们 t1 形式为 λx:S11.t12，因此规则 E-APPABS 适用于 t。

情况 T-RCD: t = {li = ti}i in 1..n, Γ ⊢ ti : Ti for each i in 1..n, T = {li : Ti}i in 1..n

根据归纳假设，每个 ti 要么已经是一个值，要么可以进行一步求值。如果它们都是值，则 t 是一个值。另一方面，如果至少有一个可以进行一步，则规则 E-RCD 适用于 t。

情况 T-PROJ: t = t1.lj, Γ ⊢ t1 : {li : Ti}i in 1..n, T = Tj

根据归纳假设，要么 t1 是一个值，要么它可以进行一步求值。如果 t1 可以进行一步，则（根据 E-PROJ）t 也可以。如果 t1 是一个值，则根据规范形式引理 (15.3.6)，t1 形式为 {ki = vi}i in 1..m，且 {li in 1..n} ⊆ {ki in 1..m}，并且对于每个 lj = kj，vj : Tj。特别是，vj 是 t1 的标签 {ki in 1..m} 之一，由此规则 E-PROJRCD 告诉我们 t 本身可以进行一步求值。

情况 T-SUB: Γ ⊢ t : S, S <: T

该结果直接由归纳假设得出。

### 15.4 Top 类型和 Bottom 类型

最大类型 Top 并非带子类型的简单类型 lambda 演算的必要部分；可以将其移除而不损害系统的属性。然而，出于多种原因，它被包含在大多数表述中。首先，它对应于大多数面向对象语言中发现的 Object 类型。其次，Top 是在结合子类型和参数多态的更复杂系统中的一个方便的技术手段。例如，在 System F<:（第 26 章和第 28 章）中，Top 的存在使我们能够从有界量化中恢复普通的无界量化，从而精简系统。事实上，即使记录也可以在 F<: 中编码，进一步精简表述（至少就形式研究而言）；这种编码关键地依赖于 Top。最后，由于 Top 的行为简单直接，并且在示例中常常有用，因此几乎没有理由不保留它。

自然会问，我们是否也可以用一个最小元素——一个是每种类型的子类型的类型 Bot——来完成子类型关系。答案是肯定的：这种扩展在图 15-4 中形式化。

首先要注意的是，Bot 是空的——不存在类型

| 新的语法形式 | 类型： | 新的子类型规则 | |
|---|---|---|---|
| T ::= ... Bot | 最小类型 | Bot <: T | S <: T (S-BOT) |

### 图 15-4：Bottom 类型

Bot 的闭合值。如果存在一个，比如说 v，那么子类型规则加上 S-Bot 将允许我们推导出 ⊢ v : Top，由此规范形式引理 (15.3.6)（在扩展下仍然成立）告诉我们 v 必须形式为 λx:S1.t2，其中 S1 和 t2 某些。另一方面，通过子类型，我们也有 ⊢ v : {}，由此规范形式引理告诉我们 v 必须是一个记录。语法清楚地表明 v 不能既是函数又是记录，因此假设 ⊢ v : Bot 已导致矛盾。

Bot 的空性并不使其无用。恰恰相反：Bot 提供了一种非常方便的方式来表达某些操作（特别是抛出异常或调用续体）不打算返回的事实。给这样的表达式赋予 Bot 类型有两个好处：首先，它向程序员发出信号，即不期望任何结果（因为如果表达式确实返回了结果，那将是一个 Bot 类型的值）；其次，它向类型检查器发出信号，即这样的表达式可以安全地用于期望任何类型值的上下文中。例如，如果第 14 章中抛出异常的术语 error 被赋予 Bot 类型，那么像这样的术语

```
\lambda x:T.
if <check that x is reasonable> then
<compute result>
else
error
```

将是带类型的，因为无论正常结果的类型是什么，术语 error 总是可以通过子类型被赋予相同的类型，因此 if 的两个分支是兼容的，正如 T-IF 所要求的那样。

不幸的是，Bot 的存在显著复杂化了为系统构建类型检查器的问题。对于带子类型的语言，一个简单的类型检查算法需要依赖于诸如“如果应用 t1 t2 是带类型的，那么 t1 必须具有箭头类型”这样的推断。在 Bot 的存在下，我们必须将其细化为“如果 t1 t2 是带类型的，那么 t1 必须具有箭头类型或 Bot 类型”；这一点在 §16.4 中进一步展开。在有界量化的系统中，复杂性进一步放大；参见 §28.8。这些复杂性表明，添加 Bot 比添加 Top 是一个更严重的步骤。我们将在本书余下部分考虑的系统中省略它。

### 15.5 子类型和其他特性

当我们将带子类型的简单演算扩展为全功能编程语言时，每个新特性都必须仔细检查，以了解它如何与子类型交互。在本节中，我们考虑到目前为止所见的一些特性。后续章节将探讨子类型与参数多态（第 26 章和第 28 章）、递归类型（第 20 章和第 21 章）以及类型算子（第 31 章）等特性之间（显著更复杂）的交互。

### 归类和强制转换

归类运算符 t as T 在 §11.4 中作为一种经过检查的文档形式引入，允许程序员在程序文本中记录这样的断言：复杂表达式的某个子项具有特定类型。在本书的示例中，归类还用于控制类型的打印方式，迫使类型检查器使用更易读的缩写形式，而不是它为某个术语实际计算出的类型。

在诸如 Java 和 C++ 等带子类型的语言中，归类变得更加有趣。在这些语言中，它通常被称为强制转换，并写作 (T) t。实际上有两种截然不同的强制转换形式——所谓的上转型和下转型。前者是简单直接的；后者涉及动态类型测试，需要重大扩展。

上转型，即将一个术语归类为类型检查器自然会为其分配的类型的超类型，是标准归类运算符的实例。我们给出一个术语 t 和一个类型 T，我们打算以此“查看” t。类型检查器通过尝试构建一个推导来验证 T 确实是 t 的类型之一。





Γ ⊢ t : S   S <: T
------------------- T-SUB
Γ ⊢ t : T

Γ ⊢ t : T
----------- T-ASCRIBE
Γ ⊢ t as T : T

使用 t 的“自然”类型、子类型规则 T-SUB 以及 §11.4 中的标注规则：

```
Γ ⊢ t₁ : T
---------------- (T-ASCRIBE)
Γ ⊢ t₁ as T : T
```

上溯转换可以被视为一种抽象形式——一种隐藏值中某些部分存在的方式，以便它们不能在某些周围上下文中被使用。例如，如果 t 是一个记录（或者更一般地说，一个对象），那么我们可以使用上溯转换来隐藏它的某些字段（方法）。

另一方面，下溯转换允许我们为类型检查器无法静态推导的项分配类型。为了允许下溯转换，我们对 as 的类型规则做出了一些令人有些惊讶的更改：

```
Γ ⊢ t₁ : S
---------------- (T-DOWNCAST)
Γ ⊢ t₁ as T : T
```

也就是说，我们检查 t₁ 是否类型正确（即，它具有某个类型 S），然后为其分配类型 T，而不对 S 和 T 之间的关系提出任何要求。例如，使用下溯转换，我们可以编写一个函数 f，它接受任何参数，将其下溯转换为带有包含数字的 a 字段的记录，并返回这个数字：

```
f = λ(x:Top) (x as {a:Nat}).a;
```

实际上，程序员在对类型检查器说：“我知道（出于在类型规则术语中太复杂而无法解释的原因）f 总是会被应用于带有数值 a 字段的记录参数；我希望你这次信任我。”

当然，盲目信任此类断言会对我们语言的安全性产生灾难性的影响：如果程序员万一出错并将 f 应用于不包含 a 字段的记录，结果可能（取决于编译器的细节）完全是任意的！相反，我们的座右铭应该是“信任，但要验证。” 在编译时，类型检查器只是接受下溯转换中给出的类型。然而，它会插入一个检查，在运行时验证实际值确实具有所声称的类型。换句话说，标注的求值规则不应该像我们最初的标注求值规则那样简单地丢弃注解，

```
v₁ as T → v₁ (E-ASCRIBE)
```

而应该首先将值的实际（运行时）类型与声明的类型进行比较：

```
Γ ⊢ v₁ : T
--------------------------- (E-DOWNCAST)
v₁ as T → v₁
```

例如，如果我们将上面的函数 f 应用于参数 {a=5,b=true}，则该规则将（成功地）检查 Γ ⊢ {a=5,b=true} : {a:Nat}。另一方面，如果我们将 f 应用于 {b=true}，则 E-DOWNCAST 规则将不适用，求值将在此点卡住。这个运行时检查恢复了类型保存属性。

#### 15.5.1 练习：证明这一点。

当然，我们失去了进展，因为一个类型正确的程序确实可能通过尝试求值一个错误的下溯转换而卡住。提供下溯转换的语言通常以两种方式之一解决这个问题：要么使失败的下溯转换引发一个可以由程序捕获和处理的动态异常（cf. 第 14 章），要么用一种动态类型测试形式替换下溯转换运算符：

```
Γ ⊢ t₁ : S      Γ, x:T ⊢ t₂ : U      Γ ⊢ t₃ : U
---------------------------------------------------------------- (T-TYPETEST)
Γ ⊢ if t₁ in T then x <- t₂ else t₃ : U
```

```
Γ ⊢ v₁ : T
--------------------------------------------------------------- (E-TYPETEST1)
if v₁ in T then x <- t₂ else t₃ → [x -> v₁]t₂
```

```
Γ ⊢ v₁ : T
--------------------------------------------------------------- (E-TYPETEST2)
if v₁ in T then x <- t₂ else t₃ → t₃
```

在 Java 等语言中，使用下溯转换实际上非常普遍。特别是，下溯转换支持一种“穷人的多态”。例如，“集合类”如 Set 和 List 在 Java 中是单态的：Java 不是为每种类型 T 提供一种类型 List T（包含类型 T 元素的列表），而是仅提供 List，即其元素属于最大类型 Object 的列表的类型。由于 Object 是 Java 中所有其他对象类型的超类型，这意味着列表实际上可以包含任何东西：当我们想要向列表中添加元素时，我们只需使用子类型化将其类型提升到 Object。然而，当我们从列表中取出一个元素时，类型检查器所知道的只是它具有类型 Object。这个类型不足以调用对象的大多数方法，因为类型 Object 只提及一些非常通用的打印等方法，这些方法由所有 Java 对象共享。为了对其做任何有用的事情，我们必须首先将其下溯转换为某个预期类型 T。

有人主张——例如，Pizza（Odersky 和 Wadler，1997）、GJ（Bracha、Odersky、Stoutamire 和 Wadler，1998）、PolyJ（Myers、Bank 和 Liskov，1997）以及 NextGen（Cartwright 和 Steele，1998）的设计者——最好用*真实*多态扩展 Java 类型系统（cf. 第 23 章），这比下溯转换惯用法更安全、更高效，且不需要运行时测试。另一方面，此类扩展给已经庞大的语言增加了显著复杂性，与语言和类型系统的许多其他特性相互作用（例如，参见 Igarashi、Pierce 和 Wadler，1999；Igarashi、Pierce 和 Wadler，2001），这一事实支持这样一种观点：下溯转换惯用法在安全性和复杂性之间提供了一种合理的实用折中。

下溯转换在 Java 的*反射*机制中也起着关键作用。使用反射，程序员可以指示 Java 运行时系统动态加载字节码文件并创建其包含的某个类的实例。显然，类型检查器无法静态预测此时将加载的类的形状（例如，字节码文件可以按需从网络上获取），因此它所能做的最好事情就是将最大类型 `Object` 分配给新创建的实例。同样，为了做任何有用的事情，我们必须将新对象下溯转换为某个预期类型 `T`，处理如果字节码文件提供的类实际上不匹配此类型可能导致的运行时异常，然后继续使用类型 `T` 的对象。

为了结束关于下溯转换的讨论，有必要就实现问题发表一些意见。根据我们给出的规则，将下溯转换纳入一种语言似乎涉及将类型检查的所有机制添加到运行时系统中。更糟的是，由于值在运行时的表示通常与编译器内部不同（特别是，函数被编译成字节码或本机机器指令），看来我们需要编写一个*不同*的类型检查器来计算动态检查所需的类型。为了避免这种情况，真实语言将下溯转换与*类型标签*结合——单字标签（在某些方面类似于 ML 的数据类型构造函数和 §11.10 中的变体标签），它们捕获编译时类型的运行时“残余”，并且足以执行动态子类型测试。第 19 章详细介绍了这种机制的一个实例。

## 变体

变体的子类型规则（cf. §11.10）与记录的规则几乎相同；唯一的区别是，宽度规则 S-VARIANTWIDTH 允许在从子类型移动到超类型时*添加*新的变体，而不是删除它们。直觉是，如果带标签的表达式 `<l=t>` 的标签 `l` 是类型中列出的可能标签 `{l_i}` 之一，则它属于变体类型 `<l_i : T_i^{i \in 1..n}>`；向此集合添加更多标签会减少它所提供的信息。

```
New syntactic forms
t ::= ...
<l=t> (no as)
terms: tagging

New typing rules
Γ ⊢ t₁ : T₁
---------------- (T-VARIANT)
Γ ⊢ <l=t> : <l:T₁>

New subtyping rules
S <: T
<l:Tᵢ | i ∈ 1..n> <: <l:Tᵢ | i ∈ 1..n> (S-VARIANTWIDTH)
for each i Sᵢ <: Tᵢ
<l:Sᵢ | i ∈ 1..n> <: <l:Tᵢ | i ∈ 1..n> (S-VARIANTDEPTH)
<kⱼ:Sⱼ | j ∈ 1..n> is a permutation of <l:Tᵢ | i ∈ 1..n>
<kⱼ:Sⱼ | j ∈ 1..n> <: <l:Tᵢ | i ∈ 1..n> (S-VARIANTPERM)
```

图 15-5：变体和子类型化

关于其元素。单例变体类型 <l:T₁> 精确地告诉我们其元素被标记为什么标签；双变体类型 <l:T₁, 2:T₂> 告诉我们其元素具有标签 l 或标签 2，等等。相反，当我们使用变体值时，它总是在 case 语句的上下文中，该语句必须为类型列出的每个变体提供一个分支——列出更多变体只是意味着强制 case 语句包含一些不必要的额外分支。

将子类型化与变体结合的另一个后果是，我们可以从标记构造中删除注解，只写 <l=t> 而不是像我们在 §11.10 中所做的那样写 <l=t> as <l:T₁>1..n...，并更改标记的类型规则，使其为 <l=t> 分配精确类型 <l:T₁>。然后我们可以使用子类型化加上 S-VARIANTWIDTH 来获得任何更大的变体类型。

## 列表

我们已经看到了许多协变类型构造函数的例子（记录和变体，以及函数类型，在它们的右侧）和一个逆变构造函数（箭头，在左侧）。列表构造函数也是协变的：如果我们有一个列表，其元素具有类型 S₁，且 S₁ <: T₁，那么我们可以安全地将我们的列表视为具有类型 T₁ 的元素。

```
S₁ <: T₁
---------------- (S-LIST)
List S₁ <: List T₁
```



## References

并非所有类型构造子都是协变或逆变的。例如，Ref 构造子必须被视为不变，以保持类型安全。

```
S1 <: T1   T1 <: S1
--------------------
   Ref S1 <: Ref T1
(S-REF)
```

要使 Ref S1 成为 Ref T1 的子类型，我们要求 S1 和 T1 在子类型关系下等价——互为子类型。这使得我们可以在 Ref 构造子下重排记录的字段——例如，Ref {a:Bool; b:Nat} <: Ref {b:Nat; a:Bool}——但仅此而已。

这一非常限制性的子类型规则存在的原因是，类型为 Ref T1 的值可以在给定上下文中以两种不同方式使用：既用于读取（!）也用于写入（:=）。当用于读取时，上下文期望获得类型 T1 的值，因此如果引用实际产出类型 S1 的值，则需要 S1 <: T1 以避免违背上下文的预期。另一方面，如果同一引用单元用于写入，则上下文提供的新值将具有类型 T1。如果引用的实际类型是 Ref S1，则其他人稍后可能读取此值并将其作为 S1 使用；只有当 T1 <: S1 时，这才是安全的。

#### 15.5.2 Exercise(⋆ +-): (1) 编写一个短程序，如果丢弃 S-REF 的第一个前提，该程序将因运行时类型错误（即其求值将卡住）而失败。(2) 编写另一个程序，如果丢弃第二个前提，该程序将失败。□

## Arrays

显然，引用的不变子类型规则背后的动机同样适用于数组，因为数组上的操作既包括解引用也包括赋值。

```
S1 <: T1   T1 <: S1
--------------------
 Array S1 <: Array T1
(S-ARRAY)
```

有趣的是，Java 实际上允许数组的协变子类型：

```
S1 <: T1
---------
Array S1 <: Array T1
(S-ARRAYJAVA)
```

（在 Java 语法中，S1[] <: T1[]）。此特性最初是为了弥补某些基本操作（例如复制数组部分）的类型中缺乏参数多态而引入的，但现在普遍被认为是语言设计的缺陷，因为它严重影响涉及数组的程序的性能。原因是，这个不健全的子类型规则必须通过对每个数组赋值进行运行时检查来补偿，以确保被写入的值属于（数组元素实际类型的子类型）。

#### 15.5.3 EXERCISE [*** +/-]: 编写一个涉及数组的短 Java 程序，使其通过类型检查但在运行时失败（引发 ArrayStoreException）。□

## References Again

通过引入两个新的类型构造子 Source 和 Sink，可以对引用进行更精细的分析，这最初由 Reynolds 在语言 Forsythe（1988）中探讨。直观上，Source T 被视为从单元读取类型 T 值的能力（但不允许赋值），而 Sink T 是向单元写入的能力。Ref T 是这两种能力的组合，既允许读取也允许写入。

解引用和赋值的类型规则（图 13-1）已修改，使其仅要求相应的能力。

\frac{\Gamma \vdash t_1 : \text{Source } T_{11}}{\Gamma \vdash \text{!}t_1 : T_{11}} (T-DEREF)

\frac{\Gamma \vdash t_1 : \text{Sink } T_{11} \quad \Gamma \vdash t_2 : T_{11}}{\Gamma \vdash t_1 := t_2 : \text{Unit}} (T-ASSIGN)

现在，如果我们只有从单元读取值的能力，并且这些值保证具有类型 $S_1$，那么只要 $S_1$ 是 $T_1$ 的子类型，就可以安全地将此“降级”为读取类型 $T_1$ 值的能力。也就是说，Source 构造子是协变的。

\frac{S_1 <: T_1}{\text{Source } S_1 <: \text{Source } T_1} (S-SOURCE)

相反，向给定单元写入类型 $S_1$ 值的能力可以降级为写入某个更小类型 $T_1$ 值的能力；Sink 构造子是逆变的。

\frac{T_1 <: S_1}{\text{Sink } S_1 <: \text{Sink } T_1} (S-SINK)

最后，我们通过两个子类型规则来表达 Ref $T_1$ 是读取和写入能力组合的直觉，这些规则允许将 Ref 降级为 Source 或 Sink。

Ref $T_1 <: \text{Source } T_1$ (S-REFSOURCE)

Ref $T_1 <: \text{Sink } T_1$ (S-REFSINK)

## Channels

相同的直觉（以及相同的子类型规则）构成了近期并发编程语言（如 Pict (Pierce and Turner, 2000; Pierce and Sangiorgi, 1993)）中通道类型处理的基础。关键观察是，从类型的角度来看，通信通道的行为与引用单元完全相同：它既可用于读取也可用于写入，并且由于难以静态确定哪些读取对应哪些写入，确保类型安全的唯一简单方法是要求沿通道传递的所有值都必须属于同一类型。现在，如果我们只将向给定通道写入的能力传递给某人，那么他们将此能力传递给另一个承诺写入更小类型值的人是安全的——“输出通道”类型构造子是逆变的。同样，如果我们只将从通道读取的能力传递给某人，那么此能力可以安全地降级为读取任何更大类型值的能力——“输入通道”构造子是协变的。

## Base Types

在具有丰富基础类型集的功能齐全的语言中，在这些类型之间引入原始子类型关系通常很方便。例如，在许多语言中，布尔值 true 和 false 实际上由数字 1 和 0 表示。如果需要，我们可以通过引入子类型公理 Bool <: Nat 将此事实暴露给程序员。现在我们可以编写像 5*b 这样的紧凑表达式，而不是 if b then 5 else 0。

### 15.6 Coercion Semantics for Subtyping

在本章中，我们的直觉一直是子类型在语义上“无关紧要”。子类型的存在并不改变程序的求值方式；相反，子类型只是获得类型术语额外灵活性的一种方式。这种解释简单自然，但它带来了一些性能损失——特别是对于数值计算和访问记录字段——在高性能实现中可能不可接受。我们在此概述一种替代的强制转换语义，并讨论它随之引发的一些新问题。如果需要，本节可以跳过。

## Problems with the Subset Semantics

如我们在 §15.5 中所见，允许不同基础类型之间的子类型通常很方便。但是，基础类型之间一些“直觉上合理”的包含关系可能对性能产生有害影响。例如，假设我们引入公理 Int <: Float，这样整数可以在浮点计算中使用而无需编写显式强制转换——允许我们例如写 4.5 + 6 而不是 4.5 + intToFloat(6)。在子集语义下，这意味着整数值的集合必须字面上是浮点数集合的子集。但是，在大多数真实机器上，整数和浮点数的具体表示完全不同：整数通常以补码形式表示，而浮点数被分为尾数、指数和符号，加上一些特殊情况，例如 NaN（非数）。

为了将这些表示差异与子类型的子集语义调和，我们可以为数字采用通用的标记（或装箱）表示：整数表示为机器整数加上一个标记（要么在单独的头字中，要么在与实际整数相同的字的高位中），浮点数表示为机器浮点数加上一个不同的标记。类型 Float 然后指整个标记数字集合（浮点数和整数），而 Int 仅指标记的整数。

这个方案并不不合理：它对应于许多现代语言实现中实际使用的表示策略，其中标记位（或字）也用于支持垃圾回收。缺点是，数字上的每个原始操作实际上必须实现为对参数的标记检查、几条用于拆箱原始数字的指令、一条用于实际操作的指令，以及几条用于重新装箱结果的指令。巧妙的编译器优化可以消除部分开销，但即使使用目前可用的最佳技术，它也会显著降低性能，尤其是在图形和科学计算等大量数值代码中。

另一个性能问题出现在记录与子类型结合时——特别是与置换规则结合时。我们对字段投影的简单求值规则

```
{l_j = v_i : i ∈ 1..n} . l_j ↦ v_j (E-PROJRCD)
```

可以读作“在记录的标签中搜索 l_j，并产出关联的值 v_j”，但在实际实现中，我们当然不希望在运行时通过记录的字段执行线性搜索来查找所需标签。在没有子类型（或有子类型但没有置换规则）的语言中，我们可以做得好得多：如果标签 l_j 在记录类型中排在第三位，那么我们静态地知道所有具有此类型的运行时值都将 l_j 作为其第三个字段，因此在运行时我们



完全不需要查看标签（事实上，我们可以从运行时表示中完全省略它们，实际上将记录编译为元组）。要获取 l_j 字段的值，我们通过一个指向记录起始位置的寄存器生成一个间接加载，带有 3 个字的常量偏移量。排列规则的存在挫败了这种技术，因为知道某个记录值属于 l_j 作为第三个字段出现的类型，现在对 l_j 字段实际上存储在记录中的位置一无所知。同样，巧妙的优化和运行时技巧可以缓解这个问题，但一般来说，字段投影可能需要某种形式的运行时搜索。

3. 类似的观察也适用于在允许对象子类型排列的语言中访问对象的字段和方法。例如，Java 限制类之间的子类型，正是出于这个原因，以便新字段只能添加在末尾。接口之间（以及类和接口之间）的子类型确实允许排列——如果不允许，接口将几乎毫无用处——并且手册明确警告，从接口查找方法通常比从类查找要慢。

## 强制语义

我们可以通过采用一种不同的语义来解决这两个问题，即用运行时强制转换替代子类型，从而“编译掉”子类型。例如，如果在类型检查期间将 Int 提升为 Float，那么在运行时我们会将该数字的表示从机器整数物理更改为机器浮点数。同样，使用记录排列子类型规则将被编译成一段字面重新排列字段顺序的代码。原始数值运算和字段访问现在可以在没有拆箱或搜索开销的情况下进行。

直观地说，带有子类型的语言的强制语义表达为一个函数，该函数将该语言中的项转换为不带子类型的低级语言。最终，低级语言可能是某个具体处理器的机器码。然而，为了说明目的，我们可以将讨论保持在更抽象的层面。对于源语言，我们选择本章大部分时间一直在使用的语言——带有子类型和记录的简单类型 lambda 演算。对于低级目标语言，我们选择带有记录和 Unit 类型的纯简单类型 lambda 演算（我们用它来解释 Top）。

正式地说，编译由三个翻译函数组成——一个用于类型，一个用于子类型，一个用于类型化。对于类型，翻译只是将 Top 替换为 Unit。我们将此函数写作 [[—]]。

```
[[Top]] = Unit
[[T1 -> T2]] = [[T1]] -> [[T2]]
[[{l1: T1; ...}]] = {l1: [[T1]]; ...}
```

例如，[[Top <: {a: Top, b: Top}]] = Unit <: {a: Unit, b: Unit}。（其他翻译也将写作 [[--]]；上下文始终会明确我们正在讨论哪一个。）

要翻译一个项，我们需要知道在对其进行类型检查时在哪里使用了子类型消去，因为这些是将插入运行时强制转换的地方。形式化这一观察的一种便捷方法是将翻译作为类型化语句*推导*上的函数。同样，要生成将类型 S 的值转换为类型 T 的强制转换函数，我们不仅需要知道 S 是 T 的子类型，还需要知道原因。我们通过从子类型推导生成强制转换来实现这一点。

为了形式化翻译，需要一些用于命名推导的记号。写 C :: S <: T 表示 "C 是结论为 S <: T 的子类型推导树"。同样，写 D :: Γ ⊢ t : T 表示 "D 是结论为 Γ ⊢ t : T 的类型化推导"。

让我们首先看一下这个函数：给定子类型语句 S <: T 的推导 C，生成一个强制转换 [[C]]。这个强制转换只不过是一个函数（在翻译的目标语言 λ₋ 中），从类型 [[S]] 到类型 [[T]]。定义根据 C 中使用的最后一条规则进行分情况讨论。

```
[[T <: T]] (S-REFL) = \lambda x:[[T]]. x
[[S <: Top]] (S-TOP) = \lambda x:[[S]]. unit
[[C1 :: S <: U C2 :: U <: T]] (S-TRANS) = \lambda x:[[S]]. [[C2]]([[C1]] x)
[[C1 :: T1 <: S1 C2 :: S2 <: T2]] (S-ARROW) = \lambda f:[[S1 -> S2]]. \lambda x:[[T1]]. [[C2]](f([[C1]] x))
[[{l_i: T_i | i in 1..n+k} <: {l_i: T_i | i in 1..n}]] (S-RCDWIDTH) = \lambda r:{l_i:[[T_i]] | i in 1..n+k}. {l_i = r.l_i | i in 1..n}
[[for each i C_i :: S_i <: T_i]] (S-RCDDEPTH) = \lambda r:{l_i:[[S_i]] | i in 1..n}. {l_i = [[C_i]](r.l_i) | i in 1..n}
[[{k_j: S_j | j in 1..l} perm. of {l_i: T_i | i in 1..n}]] (S-RCDPERM) = \lambda r:{k_j:[[S_j]] | j in 1..l}. {l_i = r.l_i | i in 1..n}
```

#### 15.6.1 引理：如果 C :: S <: T，则 [[C]] : [[S]] -> [[T]]。

证明：对 C 进行简单的归纳。

类型化推导以类似的方式进行翻译。如果 D 是语句 Γ ⊢ t : T 的推导，那么它的翻译 [[D]] 是类型 [[T]] 的目标语言项。这个翻译函数通常被称为 Penn 翻译，以最早研究它的宾夕法尼亚大学小组命名（Breazu-Tannen, Coquand, Gunter, and Scedrov, 1991）。

```
[[x : T] ... = x
... = lambda x: [[T1]]. [[D2]]
... = [[D1]] [[D2]]
... = {l_r = [[D1]] ...}
... = [[D1]].l_j
... = [[C]] [[D]]
```

### 15.6.2 定理：如果 D :: Γ ⊢ t : T，则 [[D]] : [[Γ]] ⊢ [[t]] : [[T]]，其中 [[Γ]] 是类型翻译到上下文的逐点扩展：[[∅]] = ∅ 且 [[Γ, x : T]] = [[Γ]], x : [[T]]。

证明：对 D 进行简单的归纳，对 T-Sub 情况使用引理 15.6.1。

在定义了这些翻译之后，我们可以放弃带有子类型的高级语言的求值规则，而是通过对项进行类型检查（使用高级类型化和子类型规则）、将它们的类型化推导翻译到低级目标语言，然后使用该语言的求值关系来获得其运行时行为，从而对项进行求值。这种策略实际上被用于一些带有子类型的语言的高性能实现中，例如耶鲁编译器小组的实验性 Java 编译器（League, Shao, and Trifonov, 1999; League, Trifonov, and Shao, 2001）。

### 15.6.3 练习 [***]：修改上述翻译，以使用带有元组（而不是记录）的简单类型 lambda 演算作为目标语言。检查定理 15.6.2 是否仍然成立。

## 一致性

当我们为带有子类型的语言提供强制语义时，有一个潜在的陷阱需要小心避免。例如，假设，

```
[[Bool <: Int]] = \ab:Bool. if b then 1 else 0
[[Int <: String]] = intToString
[[Bool <: Float]] = \ab:Bool. if b then 1.0 else 0.0
[[Float <: String]] = floatToString
```

函数 intToString 和 floatToString 是构建数字字符串表示的原语。为了举例，假设 intToString(1) = "1"，而 floatToString(1.0) = "1.000"。

现在，假设我们被要求求值项

```
(λx:String.x) true;
```

使用强制语义。鉴于上面的原始类型公理，该项是可类型化的。事实上，它有两种不同的类型化方式：我们可以使用子类型消去将 Bool 提升为 Int 然后再提升为 String，以表明 true 是类型 Bool -> String 的函数的适当参数；或者我们可以将 Bool 提升为 Float 然后再提升为 String。但是，如果我们将这些推导翻译为 λ->，就会得到不同的行为。如果我们将 true 强制转换为 Int 类型，我们会得到 1，intToString 从中生成字符串 "1"。但是，如果我们改为将 true 强制转换为浮点数，然后使用 floatToString 转换为 String（遵循通过 Float 来证明 true : String 的类型化推导结构），我们会得到 "1.000"。但是 "1" 和 "1.000" 是非常不同的字符串：它们甚至长度都不同。换句话说，如何证明 (λx:String.x) true : String 的选择会影响翻译后程序的行为！但是，这个选择完全是编译器内部的——程序员只编写项，而不是推导——因此我们设计了一种语言，程序员无法控制甚至无法预测他们编写的程序的行为。

应对此类问题的适当做法是对翻译函数的定义施加一个称为一致性的额外要求。

#### 15.6.4 定义：从一种语言的类型化推导到另一种语言的项的翻译 [[—]] 被称为一致的，如果对于每一对结论相同的 Γ ⊢ t : T 的推导 D1 和 D2，翻译 [[D1]] 和 [[D2]] 是目标语言中行为等价的项。□

特别是，上面给出的翻译（没有基础类型）是一致的。

当我们考虑基础类型（带有上面的公理）时，要恢复一致性，只需更改 floatToString 原语的定义，使得 floatToString(0.0) = "0" 且 floatToString(1.0) = "1"。





Proving coherence, especially for more complex languages, can be a tricky business. See Reynolds (1980), Breazu-Tannen et al. (1991), Curien and Ghelli (1992), and Reynolds (1991).

证明一致性，尤其是对于更复杂的语言，可能是一件棘手的事情。参见 Reynolds (1980)、Breazu-Tannen 等人 (1991)、Curien 和 Ghelli (1992) 以及 Reynolds (1991)。

### 15.7 Intersection and Union Types

## 15.7 交叉类型和联合类型

A powerful refinement of the subtype relation can be obtained by adding an intersection operator to the language of types. Intersection types were invented by Coppo, Dezani, Sallé, and Pottinger (Coppo and Dezani-Ciancaglini, 1978; Coppo, Dezani-Ciancaglini, and Sallé, 1979; Pottinger, 1980). Accessible introductions can be found in Reynolds (1988, 1998b), Hindley (1992), and Pierce (1991b).

通过向类型语言添加交叉运算符，可以对子类型关系进行强有力的细化。交叉类型由 Coppo、Dezani、Sallé 和 Pottinger 发明（Coppo 和 Dezani-Ciancaglini, 1978；Coppo、Dezani-Ciancaglini 和 Sallé, 1979；Pottinger, 1980）。通俗的介绍可以在 Reynolds (1988, 1998b)、Hindley (1992) 和 Pierce (1991b) 中找到。

The inhabitants of the intersection type T1 /\ T2 are terms belonging to both S and T—that is, T1 /\ T2 is an order-theoretic meet (greatest lower bound) of T1 and T2. This intuition is captured by three new subtyping rules.

交叉类型 T1 /\ T2 的元素是同时属于 S 和 T 的项——也就是说，T1 /\ T2 是 T1 和 T2 的序理论交汇（最大下界）。这种直觉由三条新的子类型规则捕获。

```
T1 /\ T2 <: T1          (S-INTER1)
T1 /\ T2 <: T2          (S-INTER2)
S <: T1   S <: T2
-----------------       (S-INTER3)
   S <: T1 /\ T2
```

One additional rule allows a natural interaction between intersection and arrow types.

还有一条额外的规则允许交叉类型和箭头类型之间自然地交互。

```
S -> T1 /\ S -> T2 <: S -> (T1 /\ T2)   (S-INTER4)
```

The intuition behind this rule is that, if we know a term has the function types S -> T1 and S -> T2, then we can certainly pass it an S and expect to get back both a T1 and a T2.

这条规则背后的直觉是，如果我们知道一个项具有函数类型 S -> T1 和 S -> T2，那么我们当然可以将一个 S 传递给它，并期望同时得到一个 T1 和一个 T2。

The power of intersection types is illustrated by the fact that, in a call-by-name variant of the simply typed lambda-calculus with subtyping and intersections, the set of untyped lambda-terms that can be assigned types is exactly the set of normalizing terms—i.e., a term is typable iff its evaluation terminates. This immediately implies that the type reconstruction problem (see Chapter 22) for calculi with intersections is undecidable.

交叉类型的威力体现在这样一个事实：在带有子类型和交叉的简单类型 lambda 演算的按名称求值变体中，可以被赋予类型的无类型 lambda 项的集合恰好是归一化项的集合——也就是说，一个项可类型化当且仅当其求值终止。这立即意味着，带有交叉的演算的类型重建问题（参见第 22 章）是不可判定的。

More pragmatically, the interest of intersection types is that they support a form of finitary overloading. For example, we might assign the type (Nat -> Nat) /\ (Float -> Float) to an addition operator that can be used on both natural numbers and floats (using tag bits in the runtime representation of its arguments, for example, to select the correct instruction).

更实际地说，交叉类型的兴趣在于它们支持一种有限重载形式。例如，我们可以将类型 (Nat -> Nat) /\ (Float -> Float) 赋予一个加法运算符，该运算符可用于自然数和浮点数（例如，使用参数的运行时表示中的标记位来选择正确的指令）。

Unfortunately, the power of intersection types raises some difficult pragmatic issues for language designers. So far, only one full-scale language, Forsythe (Reynolds, 1988), has included intersections in their most general form. A restricted form known as refinement types may prove more manageable (Freeman and Pfenning, 1991; Pfenning, 1993b; Davies, 1997).

不幸的是，交叉类型的威力给语言设计者带来了一些棘手的实际问题。到目前为止，只有一种全功能语言 Forsythe (Reynolds, 1988) 以最一般的形式包含了交叉类型。一种称为细化类型的受限形式可能更易于管理 (Freeman 和 Pfenning, 1991；Pfenning, 1993b；Davies, 1997)。

The dual notion of union types T1 ∨ T2 also turns out to be quite useful. Unlike sum and variant types (which, confusingly, are sometimes also called “unions”), T1 ∨ T2 denotes the ordinary union of the set of values belonging to T1 and the set of values belonging to T2, with no added tag to identify the origin of a given element. Thus, Nat ∨ Nat is actually just another name for Nat.

联合类型 T1 ∨ T2 的对偶概念也证明非常有用。与和类型和变体类型（令人困惑的是，有时也被称为“联合”）不同，T1 ∨ T2 表示属于 T1 的值集合和属于 T2 的值集合的普通并集，没有添加标记来识别给定元素的来源。因此，Nat ∨ Nat 实际上只是 Nat 的另一个名称。

Non-disjoint union types have long played an important role in program analysis (Palsberg and Pavlopoulou, 1998), but have featured in few programming languages (notably Algol 68; cf. van Wijngaarden et al., 1975); recently, though, they are increasingly being applied in the context of type systems for processing of “semistructured” database formats such as XML (Buneman and Pierce, 1998; Hosoya, Vouillon, and Pierce, 2001).

非不相交联合类型长期以来在程序分析中发挥着重要作用 (Palsberg 和 Pavlopoulou, 1998)，但在少数编程语言中出现（尤其是 Algol 68；参见 van Wijngaarden 等人, 1975）；不过，最近它们越来越多地应用于处理“半结构化”数据库格式（如 XML）的类型系统中 (Buneman 和 Pierce, 1998；Hosoya、Vouillon 和 Pierce, 2001)。

The main formal difference between disjoint and non-disjoint union types is the latter lack any kind of case construct: if we know only that a value v has type T1 ∨ T2, then the only operations we can safely perform on v are ones that make sense for both T1 and T2. (For example, if T1 and T2 are records, it makes sense to project v on their common fields.) The untagged union type in C is a source of type safety violations precisely because it ignores this restriction, allowing any operation on an element of T1 ∨ T2 that makes sense for either T1 or T2.

不相交和非不相交联合类型之间的主要正式区别在于，后者缺乏任何类型的 case 构造：如果我们只知道值 v 具有类型 T1 ∨ T2，那么我们可以安全地对 v 执行的唯一操作是那些对 T1 和 T2 都有意义的操作。（例如，如果 T1 和 T2 是记录，那么将 v 投影到它们的公共字段上是有意义的。）C 中的无标记联合类型之所以成为类型安全违规的根源，正是因为它忽略了这一限制，允许对 T1 ∨ T2 的元素执行任何对 T1 或 T2 有意义的操作。

### 15.8 Notes

## 15.8 注释

The idea of subtyping in programming languages goes back to the 1960s, in Simula (Birtwistle, Dahl, Myhrhaug, and Nygaard, 1979) and its relatives. The first formal treatments are due to Reynolds (1980) and Cardelli (1984).

编程语言中子类型的概念可以追溯到 20 世纪 60 年代的 Simula (Birtwistle、Dahl、Myhrhaug 和 Nygaard, 1979) 及其相关语言。第一个正式处理由 Reynolds (1980) 和 Cardelli (1984) 提出。

The typing and—especially—subtyping rules dealing with records are somewhat heavier than most of the other rules we have seen, involving either variable numbers of premises (one for each field) or additional mechanisms like permutations on the indices of fields. There are many other ways of writing these rules, but all either suffer from similar complexity or else avoid it by introducing informal conventions (e.g., ellipsis: “τ1 : τ1 ... τn : τn”). Frustration with this state of affairs led Cardelli and Mitchell to develop their calculus of Operations on Records (1991), in which the macro operation of creating a multi-field record is broken down into a basic empty record value plus an operation for adding a single field at a time. Additional operations such as in-place field update and record concatenation (Harper and Pierce, 1991) can also be considered in this setting. The typing rules for these operations become rather subtle, especially in the presence of parametric polymorphism, so most language designers prefer to stick with ordinary records. Nevertheless, Cardelli and Mitchell's system remains an important conceptual landmark. An alternative treatment of records based on row-variable polymorphism has been developed by Wand (1987, 1988, 1989b), Rémy (1990, 1989, 1992), and others, and forms the basis for the object-oriented features of OCaml (Rémy and Vouillon, 1998; Vouillon, 2000).

处理记录的类型和——尤其是——子类型规则比我们看到的大多数其他规则要复杂一些，涉及可变数量的前提（每个字段一个）或额外的机制，例如对字段索引进行置换。编写这些规则有许多其他方法，但所有方法要么遭受类似的复杂性，要么通过引入非正式约定（例如，省略号：“τ1 : τ1 ... τn : τn”）来避免它。对这种状况的沮丧促使 Cardelli 和 Mitchell 开发了他们关于记录操作的演算 (1991)，其中创建多字段记录的宏操作被分解为一个基本空记录值加上一次添加单个字段的操作。在这个环境中，还可以考虑诸如原地字段更新和记录连接 (Harper 和 Pierce, 1991) 等附加操作。这些操作的类型规则变得相当微妙，尤其是在存在参数多态的情况下，因此大多数语言设计者更愿意坚持使用普通记录。尽管如此，Cardelli 和 Mitchell 的系统仍然是一个重要的概念里程碑。基于行变量多态的记录替代处理由 Wand (1987, 1988, 1989b)、Rémy (1990, 1989, 1992) 等人开发，并构成了 OCaml 面向对象特性的基础 (Rémy 和 Vouillon, 1998; Vouillon, 2000)。

> The fundamental problem addressed by a type theory is to insure that programs have meaning. The fundamental problem caused by a type theory is that meaningful programs may not have meanings ascribed to them. The quest for richer type systems results from this tension. —Mark Manasse

> 类型理论解决的根本问题是确保程序有意义。类型理论引起的根本问题是，有意义的程序可能没有被赋予意义。对更丰富类型系统的追求源于这种张力。——Mark Manasse

## 16 Metatheory of Subtyping

## 16 子类型的元理论

The definition in the previous chapter of the simply typed lambda-calculus with subtyping is not immediately suitable for implementation. Unlike the other calculi we have seen, the rules of this system are not syntax-directed—they cannot just be “read from bottom to top” to yield a typechecking algorithm. The main culprits are the rules of subsumption (T-Sub) in the typing relation and transitivity (S-TRANS) in the subtype relation.

上一章中带有子类型的简单类型 lambda 演算的定义不直接适合实现。与我们看到的其他演算不同，该系统的规则不是语法导向的——它们不能仅仅“从下往上读”来产生类型检查算法。主要的罪魁祸首是类型关系中的子sumption 规则（T-Sub）和子类型关系中的传递性（S-TRANS）。

The reason T-Sub is problematic is that the term in its conclusion is specified as a bare metavariable t:

T-Sub 之所以有问题是因为其结论中的项被指定为一个裸元变量 t：

![](img/98337557cb307c5c7d8819675d41a501_232_0.png)

Every other typing rule specifies a term of some specific form—T-App applies only to lambda-abstractions, T-Var only to variables, etc.—while T-Sub can be applied to *any* kind of term. This means that, if we are given a term t whose type we are trying to calculate, it will always be possible to apply either T-Sub or the other rule whose conclusion matches the shape of t.

其他每个类型规则都指定某种特定形式的项——T-App 仅适用于 lambda 抽象，T-Var 仅适用于变量，等等——而 T-Sub 可以应用于 *任何* 种类的项。这意味着，如果我们得到一个正在尝试计算其类型的项 t，那么总是可以应用 T-Sub 或其他结论与 t 的形状匹配的规则。

S-TRANS is problematic for the same reason—its conclusion overlaps with the conclusions of all the other rules.

S-TRANS 出现问题的原因相同——它的结论与所有其他规则的结论重叠。

![](img/98337557cb307c5c7d8819675d41a501_232_1.png)

Since S and T are bare metavariables, we can potentially use S-TRANS as the final rule in a derivation of any subtyping statement. Thus, a naive “bottom to top” implementation of the subtyping rules would never know whether to try using this rule or whether to try another rule whose more specific conclusion also matches the two types whose membership in the subtype relation we are trying to check.

由于 S 和 T 是裸元变量，我们可能将 S-TRANS 用作任何子类型语句推导中的最后一条规则。因此，子类型规则的天真“从下往上”实现永远不知道是应该尝试使用这条规则，还是应该尝试另一条其更具体的结论也与我们试图检查其是否属于子类型关系的两个类型匹配的规则。

The calculus studied in this chapter is the simply typed lambda-calculus with subtyping (Figure 15-1 and records (15-3). The corresponding OCaml implementation is rcdsub, §16.3 also deals with booleans and conditionals (8-1); the OCaml implementation for this section is joinsub. §16.4 extends the discussions to Bot; the corresponding implementation is bot.

本章研究的演算是带有子类型的简单类型 lambda 演算（图 15-1 和记录 (15-3)。相应的 OCaml 实现是 rcdsub，§16.3 还涉及布尔值和条件语句 (8-1)；本节的 OCaml 实现是 joinsub。§16.4 将讨论扩展到 Bot；相应的实现是 bot。

There is one other problem with S-TRANS. Both of its premises mention the metavariable U, which does not appear in the conclusion. If we read the rule naively from bottom to top, it says that we guess a type U and then attempt to show that S <: U and U <: T. Since there are an infinite number of Us that we could guess, this strategy has little hope of success.

S-TRANS 还有一个问题。它的两个前提都提到了元变量 U，而 U 不出现在结论中。如果我们天真地从下往上读这条规则，它说我们猜测一个类型 U，然后尝试证明 S <: U 和 U <: T。由于我们可以猜测无限多个 U，这种策略几乎没有成功的希望。

The S-REFL rule also overlaps the conclusions of the other subtyping rules. This is less severe than the problem with T-SUB and S-TRANS: the reflexivity rule has no premises, so if it matches a subtyping statement we are trying to prove, we can succeed immediately. Still, it is another reason why the rules are not syntax directed.

S-REFL 规则也与其他子类型规则的结论重叠。这比 T-SUB 和 S-TRANS 的问题要不那么严重：自反性规则没有前提，所以如果它与我们试图证明的子类型语句匹配，我们可以立即成功。尽管如此，这也是规则不是语法导向的另一个原因。

The solution to all of these problems is to replace the ordinary (or declarative) subtyping and typing relations by two new relations, called the algorithmic subtyping and algorithmic typing relations, whose sets of inference rules are syntax directed. We then justify this switch by showing that the original subtyping and typing relations actually coincide with the algorithmic presentations: the statement S <: T is derivable from the algorithmic subtyping rules iff it is derivable from the declarative rules, and a term is typable by the algorithmic typing rules iff it is typable under the declarative rules.

解决所有这些问题的方法是用两个新关系替换普通（或声明式）子类型和类型关系，称为算法子类型和算法类型关系，它们的推理规则集是语法导向的。然后我们通过证明原始子类型和类型关系实际上与算法表示重合来证明这种转换的合理性：语句 S <: T 可从算法子类型规则推导出来，当且仅当它可从声明式规则推导出来；一个项可由算法类型规则类型化，当且仅当它可在声明式规则下类型化。

We develop the algorithmic subtype relation in §16.1 and the algorithmic typing relation in §16.2. §16.3 addresses the special typechecking problems of multi-branch constructs like if ... then ... else, which require additional structure (the existence of least upper bounds, or joins, in the subtype relation). §16.4 considers the minimal upper bounds.

我们在 §16.1 中发展算法子类型关系，在 §16.2 中发展算法类型关系。§16.3 解决类似 if ... then ... else 的多分支构造的特殊类型检查问题，这需要额外的结构（子类型关系中最小上界或连接的存在）。§16.4 考虑极小上界。

### 16.1 Algorithmic Subtyping

### 16.1 算法子类型

A crucial element of any implementation of a language with subtyping is an algorithm for checking whether one type is a subtype of another. This subtype checker will be called by the typechecker when, for example, it encounters an application t1 t2 where t1 has type T -> U and t2 has type T. Its function is to decide whether the statement S <: T is derivable from the subtyping rules in Figures 15-1 and 15-3. It accomplishes this by checking whether (S,T) belongs to another relation, written -> S <: T ("T is algorithmically a subtype of T"), which is defined in such a way that membership can be decided simply by following the structure of the types, and which contains the same pairs of types as the ordinary subtype relation. The significant difference between the declarative and algorithmic relations is that the algorithmic relation drops the S-TRANS and S-REFL rules.

任何带有子类型的语言实现中一个关键的元素是检查一个类型是否是另一个子类型的算法。当类型检查器遇到例如应用 t1 t2（其中 t1 具有类型 T -> U，t2 具有类型 T）时，将调用这个子类型检查器。它的功能是决定语句 S <: T 是否可从图 15-1 和 15-3 中的子类型规则推导出来。它通过检查 (S,T) 是否属于另一个关系来完成这一点，该关系写作 -> S <: T（“T 是算法子类型的 T”），其定义方式使得成员资格可以仅通过遵循类型的结构来决定，并且它包含与普通子类型关系相同的类型对。声明式关系和算法关系之间的显著区别在于，算法关系删除了 S-TRANS 和 S-REFL 规则。

To begin with, we need to reorganize the declarative system a little. As we saw on page 184, we need to use transitivity to "paste together" subtyping

首先，我们需要稍微重新组织一下声明式系统。如我们在第 184 页所见，我们需要使用传递性来“粘合”子类型



## 图 16-1：带记录的子类型关系（紧凑版）

S <: S (S-REFL) | T1 <: S1   S2 <: T2 (S-ARROW)
S <: U   U <: T | S1 -> S2 <: T1 -> T2
----------------------- (S-TRANS) -----------------------
S <: T
S <: Top (S-TOP)
{l_i : T_i} ... (k_j : S_j) ...
k_j = T_j implies S_j <: T_j
{k_j : S_j} ... <: {l_i : T_i} ... (S-RCD)

涉及深度、宽度和置换子类型组合的记录推导。在我们可以舍弃 S-TRANS 之前，必须先添加一条将深度、宽度和置换子类型捆绑在一起的规则：

{l_i : T_i} ... (k_j : S_j) ...
k_j = T_j implies S_j <: T_j
----------------------- (S-RCD)
{k_j : S_j} ... <: {l_i : T_i} ...

#### 16.1.1 引理：如果 S <: T 可从包含 S-RCD-DEPTH、S-RCD-WIDTH 和 S-RCD-PERM（但不包含 S-RCD）的子类型规则推导出，那么它也可以使用 S-RCD（而不使用 S-RCD-DEPTH、S-RCD-WIDTH 或 S-RCD-PERM）推导出，反之亦然。

证明：对推导进行直接归纳。

引理 16.1.1 证明了可以舍弃规则 S-RCD-DEPTH、S-RCD-WIDTH 和 S-RCD-PERM，改用 S-RCD。图 16-1 总结了由此得到的系统。

接下来，我们表明，在图 16-1 的系统中，自反性和传递性规则是非必需的。

- 1. 对于每种类型 S，S <: S 都可以在不使用 S-REFL 的情况下推导出。
- 2. 如果 S <: T 可推导，那么它可以在不使用 S-TRANS 的情况下推导。

证明：练习 [推荐，***]。

#### 16.1.3 练习 [*]：如果我们添加类型 Bool，这些性质将如何变化？

这就引出了算法子类型关系的定义。

#### 16.1.4 定义：算法子类型关系是类型上在图 16-2 的规则下闭合的最小关系。

![](img/98337557cb307c5c7d8819675d41a501_235_0.png)

## 图 16-2：算法子类型

我们称算法规则是健全的，因为从算法规则可推导的每个陈述也都可从声明式规则推导（算法规则不会证明任何新内容）；并且是完备的，因为从声明式规则可推导的每个陈述也都可从算法规则推导（算法规则证明了之前所有可证明的内容）。

#### 16.1.5 命题 [健全性与完备性]：S <: T 当且仅当 S >>: T。

证明：每个方向均通过对推导进行归纳，使用之前两个引理中的一个。

现在，算法规则是语法导向的，可以直接读作检查算法子类型关系（因此也包括声明式子类型关系）的算法。在更常规的伪代码表示中，该算法如下所示：

```
subtype(S, T) = if T = Top, then true
                else if S = S1 -> S2 and T = T1 -> T2
                then subtype(T1, S1) ^ subtype(S2, T2)
                else if S = {k_j : S_j | j \in 1..m} and T = {l_i : T_i | i \in 1..n}
                then {l_i | i \in 1..n} \subseteq {k_j | j \in 1..m}
                     ^ for all i there is some j \in 1..m with k_j = l_i
                     and subtype(S_j, T_i)
                else false.
```

该算法在 ML 中的具体实现见第 17 章。

最后，我们需要验证算法子类型关系是全函数——即，由算法规则导出的递归函数 subtype 对每一对输入，在有限时间内都会返回 true 或 false。

#### 16.1.6 命题 [终止性]：如果 ⊢ S <: T 可推导，则 subtype(S,T) 将返回 true。否则，subtype(S,T) 将返回 false。

该定理连同算法规则的健全性和完备性，基本上断言 subtype 函数是声明式子类型关系的一个*判定过程*。

*证明：* 第一个主张易于验证（通过对 ⊢ S <: T 的推导进行直接归纳）。反之，也很容易验证，如果 subtype(S, T) 返回 *true*，则 ⊢ S <: T。因此，要建立第二个主张，只需证明 subtype(S, T) 必须始终返回*某个值*——即，它不能发散。我们可以通过观察输入对 S 和 T 的大小之和始终严格大于算法所做的任何递归调用的参数大小之和来做到这一点。由于该和始终为正，不可能存在无限的递归调用序列。

读者可能会问，我们是否可以通过简单地将子类型关系的算法定义作为官方定义，而根本不提及声明式版本，从而省去本节的所有工作。答案是“有保留的‘是’”。如果我们愿意，在定义演算时当然可以将算法定义作为官方定义。然而，这实际上并不能节省多少工作，因为，为了证明类型关系（它依赖于子类型关系）行为良好，我们需要知道子类型是自反和传递的，而这些证明与我们在这里所做的工作或多或少相同。（另一方面，语言定义确实经常采用类型关系的算法表示。我们将在第 19 章中看到一个这样的例子。）

### 16.2 算法类型

在将子类型关系控制住后，我们需要对类型关系做同样的处理。如第 209 页所见，唯一的非语法导向类型规则是 T-SUB，因此这是我们必须处理的规则。与前一节中的 S-TRANS 类似，我们不能简单地删除子类型化规则：我们必须先检查它在类型中发挥关键作用的地方，并丰富其他类型规则，以以更语法导向的方式实现相同的效果。

显然，子类型化的一个关键用途是弥合函数期望的类型与其实际参数类型之间的差距。像这样的术语

```
(Λr:{x:Nat}. r x) {x=0,y=1}
```

在没有子类型化的情况下，该术语无法进行类型检查。

也许令人惊讶的是，这是子类型化在类型中发挥关键作用的*唯一*情况。在类型证明中使用子类型化的其他所有情况下，相同的陈述都可以通过一个不同的推导来证明，在该推导中子类型化被“推迟”，通过将其向下移动到树的根部。要理解为什么这有效，尝试一下涉及子类型化的类型推导很有启发性，依次考虑每个类型规则，并思考如果一个直接子推导以 T-SUB 结束，以该规则结束的推导如何重新组织。

例如，假设我们得到一个以 T-ABS 结束的类型推导，其直接子推导以 T-SUB 结束。

```
Γ, x:S1 |- S2 : S2   S2 <: T2
--------------------------- (T-SUB)
Γ, x:S1 |- S2 : T2
--------------------------- (T-ABS)
Γ |- λx:S1.S2 : S1 -> T2
```

这样的推导可以重新排列，使子类型化在抽象规则*之后*使用，以达到相同的结论：

```
Γ, x:S1 |- S2 : S2
--------------------------- (T-ABS)
Γ |- λx:S1.S2 : S1 -> S2   S1 <: S1   S2 <: T2
                                                (S-REFL) (S-ARROW)
                                                S1 -> S2 <: S1 -> T2
Γ |- λx:S1.S2 : S1 -> S2   S1 -> S2 <: S1 -> T2
----------------------------------------------- (T-SUB)
Γ |- λx:S1.S2 : S1 -> T2
```

更有趣的情况是应用规则 T-APP。这里有两个子推导，其中任何一个都可能以 T-SUB 结束。首先考虑子类型化出现在左侧子推导末尾的情况。

```
Γ |- S1 : S11 -> S12   S11 -> S12 <: T11 -> T12
                                                (S-ARROW)
Γ |- S1 : T11 -> T12   (T-SUB)
Γ |- S2 : T11
------------------- (T-APP)
Γ |- S1 S2 : T12
```

根据前一节的结果，我们可以假设 S11 -> S12 <: T11 -> T12 推导中的最后一条规则既不是 S-REFL 也不是 S-TRANS。鉴于其结论的形式，该规则只能是 S-ARROW。

...
...
T11 <: S11   S12 <: T12
--------------------------- (S-ARROW)
S11 -> S12 <: T11 -> T12
--------------------------- (T-SUB)
Γ |- S1 : S11 -> S12   S11 -> S12 <: T11 -> T12
--------------------------------------------------- (T-APP)
Γ |- S1 : T11 -> T12
...
--------------------------- (T-APP)
Γ |- S2 : T12
---------------------------
Γ |- S1 S2 : T12
```

重写以消除 T-Sub 的实例有一个有趣的效果。

```
...
...
Γ |- S2 : T11   T11 <: S11
------------------------------- (T-SUB)
Γ |- S1 : S11 -> S12   Γ |- S2 : S11
----------------------------------------------- (T-APP)
Γ |- S1 S2 : S12   S12 <: T12
----------------------------------------------- (T-SUB)
Γ |- S1 S2 : T12
```

原始 S-ARROW 实例的右侧子推导已被下推到树的底部，在那里一个新的 T-SUB 实例提升了整个应用节点的类型。另一方面，左侧子推导已被上推到参数 S2 的推导中。

假设我们想要重新定位的 T-Sub 实例出现在 T-APP 实例的右侧子推导末尾。

```
...
...
Γ |- S2 : T2   T2 <: T11
------------------------------- (T-SUB)
Γ |- S1 : T11 -> T12   Γ |- S2 : T11
----------------------------------------------- (T-APP)
Γ |- S1 S2 : T12
```

我们对此 T-SUB 实例唯一能做的就是将其移动到左侧子推导中——部分逆转了之前的转换。

```
...
...
T2 <: T11   T12 <: T12
--------------------------- (S-REFL)
T11 -> T12 <: T2 -> T12   ...
--------------------------- (S-ARROW)
Γ |- S1 : T11 -> T12   Γ |- S2 : T2
----------------------------------------------- (T-SUB)
Γ |- S1 S2 : T12
```

由此可见，用于提升应用结果类型的子类型化可以下移越过 T-APP 规则，但用于匹配参数类型和函数域类型的子类型化无法消除。它可以从一个前提移动到另一个前提——我



可以提升参数的类型以匹配函数的定义域，或者提升函数的类型（通过降低其参数类型）使其期望我们实际打算传入的参数类型——但我们无法完全消除替换。这一观察与我们的直觉完全一致，即这种用于弥合差距的替换用法对系统的能力至关重要。

另一个需要考虑的情况是：推导中的最后一条规则是子类型化，且其直接子推导也以子类型化结束。在这种情况下，两个相邻的子类型化用法可以合并为一个——即，任何形式如下的推导

```
... ...
Γ ⊢ s : S   S <: U
------------------ (T-SUB)
Γ ⊢ s : U   U <: T
------------------ (T-SUB)
Γ ⊢ s : T
```

都可以重写为：

```
... ...
Γ ⊢ s : S   S <: U   U <: T
--------------------------- (S-TRANS)
Γ ⊢ s : S   S <: T
--------------------------- (T-SUB)
Γ ⊢ s : T
```

#### 16.2.1 练习 [* ->]. 要完成实验，展示如何对在 T-RCD 或 T-PROJ 之前使用 T-SUB 的推导进行类似的重排。□

通过反复应用这些变换，我们可以将任意类型推导重写为一种特殊形式，其中 T-SUB 仅出现在两个位置：应用的右侧子推导的末尾，以及整个推导的末尾。此外，如果我们简单地删除末尾的那个，也不会造成太大危害：我们仍然会得到一个为同一项分配类型的推导——唯一的区别是，分配给该项的类型可能更小（即更好）一点。这样就只剩下一个位置，即应用，仍可能出现子类型化的使用。为了处理这种情况，我们可以用一个稍强一些的规则替换应用规则

```
Γ ⊢ t1 : T11 -> T12   Γ ⊢ t2 : T11   T2 <: T11
-----------------------------------------------
Γ ⊢ t1 t2 : T12
```

将子类型化的单个实例作为前提纳入其中。每个形式为“应用前置子类型化”的子推导都可以用此规则的一次应用来替换，这样我们就完全不再使用 T-SUB。此外，增强的应用规则是语法导向的：结论中项的形状防止它与其他规则重叠。

```
Algorithmic typing

x : T \in \Gamma
---------------- (TA-VAR)
\Gamma \vdash x : T

\Gamma, x : T_1 \vdash t_2 : T_2
-------------------------------- (TA-ABS)
\Gamma \vdash \lambda x : T_1 . t_2 : T_1 \to T_2

\Gamma \vdash t_1 : T_1   \Gamma \vdash t_2 : T_2
-------------------------------- (TA-APP)
\Gamma \vdash t_1 t_2 : T_2

for each i \Gamma \vdash t_i : T_i
------------------------------------------------ (TA-RCD)
\Gamma \vdash {l_1 = t_1, ..., l_n = t_n} : {l_1 : T_1, ..., l_n : T_n}

\Gamma \vdash t_1 : R_1   R_1 = {l_1 : T_1, ..., l_n : T_n}
---------------------------------------------------------------- (TA-PROJ)
\Gamma \vdash t_1 . l_j : T_j
```

图 16-3：算法类型化

这种变换产生了一组语法导向的类型规则，它们为与原始类型规则相同的项分配类型。这些规则在以下定义中总结。与我们对算法子类型化规则所做的一样，我们用一个有趣的转式符来书写算法关系，\(\Gamma \vdash t : T\)，以将其与声明关系区分开来。

### 16.2.2 定义：算法类型化关系是图 16-3 中规则所闭合的最小关系。应用规则中的前提 \(T_1 = T_{11} \to T_{12}\) 只是在类型检查期间对操作顺序的一个显式提醒：首先我们为 \(t_1\) 计算一个类型 \(T_1\)；然后我们检查 \(T_1\) 是否具有 \(T_{11} \to T_{12}\) 的形式，等等。如果我们删除了这个前提，并改为将第一个前提写为 \(\Gamma \vdash t_1 : T_{11} \to T_{12}\)，则该规则将具有完全相同的效力。TA-PROJ 也是如此。此外，应用规则中的子类型化前提是用一个有趣的转式符书写的；由于我们知道算法和声明式的子类型化表示是等价的，这种选择是个人偏好问题。\(\square\)

### 16.2.3 练习 [* +]: 通过找到两个具有算法类型 S 和 T 的项 s 和 t，使得 s \(\to^*\) t 且 T <: S，但 S \(\not<\): T，来展示算法规则为项分配的类型在求值过程中可以减小。\(\square\)

我们现在需要正式检查算法类型化规则是否与原始声明式规则对应。（我们上面列举的类型推导变换过于非正式，不足以被视为证明。它们可以转化为证明，但会比必要的更长更繁琐：通常，通过对推导进行归证更简单。）与我们对子类型化所做的一样，我们主张算法类型化关系相对于原始声明式规则既是健全的也是完备的。

健全性属性保持不变：从算法规则可推导的每个类型语句也都遵循声明式规则。

### 16.2.4 定理 [健全性]: 如果 \(\Gamma \vdash t : T\)，则 \(\Gamma \vdash t : T\)。

证明：对算法类型化推导进行直接归纳。

不过，完备性看起来有点不同。普通类型关系可以用于为项分配多种类型，而算法类型化关系最多只分配一种（这很容易检查）。因此，定理 16.2.4 的简单逆命题显然不成立。相反，我们可以证明，如果项 t 在普通类型规则下具有类型 T，那么它在算法规则下有一个更好的类型 S，即 S <: T。换句话说，算法规则为每个可类型化的项分配其最小可能（最小）类型。完备性定理通常被称为最小类型化定理，因为（结合定理 16.2.4）它等同于证明声明式系统中的每个可类型化项都有一个最小类型。

### 16.2.5 定理 [完备性，或最小类型化]: 如果 \(\Gamma \vdash t : T\)，则对于某个 S <: T，\(\Gamma \vdash t : S\)。

证明：练习 [推荐, **].

### 16.2.6 练习 [**]: 如果我们删除了箭头子类型化规则 S-ARROW 但保持其余声明式子类型化和类型规则不变，系统是否仍然具有最小类型化属性？如果是，请证明。如果不是，请给出一个没有最小类型的可类型化项的示例。

### 16.3 连接与交会

在具有子类型化的语言中，对具有多个结果分支的表达式（如条件表达式或 case 表达式）进行类型检查需要一些额外的机制。例如，回顾条件表达式的声明式类型规则。

```
\(\frac{\Gamma \vdash t_1 : \text{Bool} \quad \Gamma \vdash t_2 : T \quad \Gamma \vdash t_3 : T}{\Gamma \vdash \text{if } t_1 \text{ then } t_2 \text{ else } t_3 : T}\) (T-If)
```

该规则要求两个分支的类型相同，并将此类型分配给整个条件表达式。但在存在子类型化的情况下，有许多方法可以使两个分支具有相同的类型。例如，

```
if true then {x=true,y=false} else {x=false,z=true};
```

具有类型 `{x:Bool}`，因为 then 部分具有最小类型 `{x:Bool,y:Bool}`，可以使用 T-Sub 提升为 `{x:Bool}`，同样，else 部分具有最小类型 `{x:Bool}`，也可以提升为 `{x:Bool}`。同一项还具有类型 `{x:Top}` 和 `{}`——实际上，任何 `{x:Bool,y:Bool}` 和 `{x:Bool,z:Bool}` 的共同超类型都是。因此，整个条件表达式的最小类型是 `{x:Bool,y:Bool}` 和 `{x:Bool,z:Bool}` 的最小共同超类型——即 `{x:Bool}`。一般来说，为了计算任意条件表达式的最小类型，我们需要计算其 then 和 else 分支的最小类型，然后计算这些类型的最小共同超类型。这种类型通常被称为分支类型的 *连接*，因为它对应于偏序中两个元素的通常连接。

#### 16.3.1 定义：如果类型 `J` 满足 `S <: J` 和 `T <: J`，并且对于所有类型 `U`，如果 `S <: U` 和 `T <: U`，则 `J <: U`，则称类型 `J` 为类型 `S` 和 `T` 的一对的 *连接*，记作 `S ∨ T = J`。同样，如果 `M <: S`、`M <: T`，并且对于所有类型 `L`，如果 `L <: S` 和 `L <: T`，则 `L <: M`，则称类型 `M` 为 `S` 和 `T` 的 *交会*，记作 `S ∧ T = M`。

取决于特定具有子类型化的语言中子类型关系的定义方式，每一对类型是否都有连接可能也可能没有。如果对于每个 `S` 和 `T`，都存在某个 `J` 是 `S` 和 `T` 的连接，则称给定的子类型关系具有 *连接*。同样，如果对于每个 `S` 和 `T`，都存在某个 `M` 是 `S` 和 `T` 的交会，则称子类型关系具有 *交会*。

本节考虑的子类型关系<sup>1</sup> 具有连接，但不具有交会。例如，类型 `{}` 和 `Top`——`Top` 根本没有任何共同的超类型，因此它们当然也没有最大的一个。然而，一个稍弱的属性确实成立。如果存在某个类型 `L` 使得 `L <: S` 和 `L <: T`，则称一对类型 `S` 和 `T` 为 *下界有界*。如果对于每个 `S` 和 `T`（其中 `S` 和 `T` 是下界有界的），都存在某个 `M` 是 `S` 和 `T` 的交会，则称给定的子类型关系具有 *有界交会*。

连接和交会不必是唯一的。例如，`{x:Top,y:Top}` 和 `{y:Top,x:Top}` 都是类型对 `{x:Top,y:Top,z:Top}` 和 `{x:Top,y:Top,w:Top}` 的连接。然而，同一对类型的两个不同的连接（或交会）必须互为子类型。

### 16.3.2 命题 [连接与有界交会的存在]:

- 1. 对于每一对类型 `S` 和 `T`，都存在某个类型 `J` 使得 `S ∨ T = J`.

1. 即，图 15-1 和 15-3 中定义的关系，扩展了类型 `Bool`。`Bool` 的子类型化行为很简单：没有为其添加规则到声明式子类型关系中，因此它的唯一超类型是 `Top`。





- 2. 对于每一对具有公共子类型的类型 S 和 T，存在某个类型 M，使得 S ∧ T = M。

证明：练习 [RECOMMENDED, ***]。

使用 join 运算，我们现在可以给出在存在子类型时的 if 构造的算法规则。

```
Γ ⊢ t₁ : T₁   T₁ = Bool
Γ ⊢ t₂ : T₂   Γ ⊢ t₃ : T₃   T₂ ∨ T₃ = T
--------------------------------------- (TA-If)
Γ ⊢ if t₁ then t₂ else t₃ : T
```

- 16.3.3 练习 [**]: `if true then false else {}` 的最小类型是什么？这就是我们想要的吗？

- 16.3.4 练习 [***]: 将计算 join 和 meet 的算法扩展到带引用的命令式语言是否容易，如 §15.5 所述？§15.5 中对引用的处理又如何，在那里我们用协变 Source 和逆变 Sink 来细化不变 Ref？

### 16.4 算法类型化与底类型

如果将最小类型 Bot (§15.4) 添加到子类型关系中，子类型和类型算法必须稍作扩展。我们向算法子类型关系添加一条规则（显而易见的那条）：

```
⊢ Bot <: T
(SA-BOT)
```

并向算法类型关系添加两条稍微棘手一些的规则：

```
Γ ⊢ t₁ : T₁   T₁ = Bot   Γ ⊢ t₂ : T₂
----------------------------------- (TA-APPBOT)
Γ ⊢ t₁ t₂ : Bot
```

```
Γ ⊢ t₁ : T₁   Rᵢ = Bot
------------------- (TA-PROJBOT)
Γ ⊢ t₁.i : Bot
```

子类型规则很清楚。类型规则背后的直觉是，在声明式系统中，我们可以将类型 Bot 的东西应用到绝对任何类型的参数上（通过使用子类型规则将 Bot 提升为我们喜欢的任何函数类型），并假设结果具有任何其他类型，投影也是类似。

- 16.4.1 练习 [*]: 假设语言中也有条件语句。我们是否需要为 if 添加另一个算法类型规则？

在该语言中支持 Bot 所需的扩展并不过分复杂。不过，我们将在 §28.8 中看到，当 Bot 与有界量化结合时，会出现更严重的并发症。

## 17 子类型的 ML 实现

本章扩展了第 10 章中开发的简单类型 lambda 演算的 OCaml 实现，添加了支持子类型所需的额外机制——特别是用于检查子类型关系的函数。

### 17.1 语法

类型和项的数据类型定义遵循图 15-1 和 15-3 中的抽象语法。

```ocaml
type ty =
  | TyRecord of (string * ty) list
  | TyTop
  | TyArr of ty * ty
```

```ocaml
type term =
  | TmRecord of info * (string * term) list
  | TmProj of info * term * string
  | TmVar of info * int * int
  | TmAbs of info * string * ty * term
  | TmApp of info * term * term
```

与纯简单类型 lambda 演算相比，新的构造子是类型 TyTop、类型构造子 TyRecord 以及项构造子 TmRecord 和 TmProj。我们以最简单的方式表示记录及其类型，即字段名和关联项或类型的列表。

### 17.2 子类型

第 212 页上的算法子类型关系的伪代码表示可以直接翻译为以下 OCaml 代码。

```ocaml
let rec subtype tyS tyT =
  (=) tyS tyT ||
  match (tyS, tyT) with
  | (TyRecord(fS), TyRecord(fT)) ->
    List.for_all
      (fun (l1, tyTi) ->
         try let tySi = List.assoc l1 fS in
             subtype tySi tyTi
         with Not_found -> false)
      fT
  | (_, TyTop) ->
    true
  | (TyArr(tyS1, tyS2), TyArr(tyT1, tyT2)) ->
    (subtype tyT1 tyS1) && (subtype tyS2 tyT2)
  | (_, _) ->
    false
```

我们对伪代码表示中的算法做了一处小改动，在开头添加了一个自反性检查。(=) 运算符是普通相等；这里以前缀位置编写，因为在其他一些子类型实现中，它被替换为对不同比较函数的调用。|| 运算符是短路布尔或：如果第一个分支产生 true，则永远不会评估第二个分支。严格来说，不需要此检查。然而，它在实际编译器中实际上是一个重要的优化。在大多数实际程序中，子类型使用得相当少——也就是说，大多数调用子类型检查器时，被比较的两个类型实际上是相等的。此外，如果类型的表示方式保证结构同构的类型具有物理上相同的表示——例如，在构造类型时使用哈希 consing (Goto, 1974; Appel and Gonçalves, 1993)——那么此检查仅为一条指令。

记录的子类型规则自然涉及对列表的一定程度的处理。List.for_all 将一个谓词（其第一个参数）应用于列表的每个成员，当且仅当所有这些应用都返回 true 时才返回 true。List.assoc l1 fS 在字段列表 fS 中查找标签 l1 并返回关联的字段类型 tySi；如果 l1 不在 fS 的标签中，则它引发 Not_found，我们捕获它并将其转换为 false 响应。

### 17.3 类型化

类型检查函数是早期实现中 typeof 函数的直接扩展。主要更改是应用子句，

```ocaml
let rec typeof ctx t =
  match t with
  | TmRecord(fi, fields) ->
    let fields' =
      List.map (fun (li, ti) -> (li, typeof ctx ti)) fields in
    TyRecord(fields')
  | TmProj(fi, t1, l) ->
    (match typeof ctx t1 with
      | TyRecord(fields) ->
        (try List.assoc l fields
         with Not_found -> error fi ("label " ^ l ^ " not found"))
      | _ -> error fi "Expected record type")
  | TmVar(fi, i, _) -> getTypeFromContext fi ctx i
  | TmAbs(fi, x, tyT1, t2) ->
    let ctx' = adding ctx x (VarBind(tyT1)) in
    let ty2 = typeof ctx' t2 in
    TyArr(tyT1, ty2)
  | TmApp(fi, t1, t2) ->
    let tyT1 = typeof ctx t1 in
    let tyT2 = typeof ctx t2 in
    (match tyT1 with
      | TyArr(tyT11, tyT12) ->
        if subtype tyT2 tyT11 then tyT12
        else error fi "argument type mismatch")
    | _ -> error fi "arrow type expected"
```

记录子句引入了一些我们以前未见过的 OCaml 特性。在 TmRecord 子句中，我们通过使用 List.map 将函数应用于 fields 中的每个名称/项对，来计算从名称和项列表 fields 得到的字段名和类型列表 fieldtys。

```ocaml
fun (li, ti) -> (li, typeof ctx ti)
```

依次处理每个名称/项对。在 TmProj 子句中，我们再次使用 List.assoc 来查找所选字段的类型；如果它引发 Not_found，我们会引发自己的错误消息（^ 是字符串连接）。

- 17.3.1 练习 [***]: §16.3 显示了向带子类型的语言添加布尔值和条件语句需要额外的支持函数来计算给定类型对的最小上界。命题 16.3.2 的证明（见第 522 页）给出了必要算法的数学描述。join 练习类型检查器是带子类型、记录和条件语句的简单类型 lambda 演算的一个不完整实现：提供了基本的解析和打印函数，但 typeof 函数中缺少 TmIf 子句，以及它所依赖的 join 函数。向此实现添加布尔值和条件语句（以及 join 和 meet）。

- 17.3.2 练习 [★]: 按照 §16.4 的描述，向 rcdsub 实现添加一个最小的 Bot 类型。

- 17.3.3 练习 [★★★ ~]: 如果应用规则中的子类型检查失败，我们的类型检查器打印的错误消息对用户可能帮助不大。

我们可以通过在错误消息中包含预期参数类型和实际参数类型来改进它，但即使这样也可能难以理解。例如，如果预期类型是

```
{x:{}, y:{}, z:{}, a:{}, b:{}, c:{}, d:{}, e:{}, f:{}, g:{}}
```

而实际类型是

```
{y:{}, z:{}, f:{}, a:{}, x:{}, i:{}, b:{}, e:{}, g:{}, c:{}, h:{}}
```

从第二个类型中缺少 d 字段并不立即显而易见。通过更改 subtype 函数，可以大大改进错误报告，使其不再返回 true 或 false，而是返回一个平凡值（单位值 ()）或引发异常。由于异常在类型中实际未匹配的点引发，它可以更精确地说明问题所在。请注意，此更改不会影响检查器的“端到端”行为：如果子类型检查器返回 false，类型检查器无论如何都会在那个点引发异常（通过调用 error）。

重新实现 typeof 和 subtype 函数，使所有错误消息尽可能信息丰富。

- 17.3.4 练习 [★★★ ~]: 在 §15.6 中，我们通过将类型化和子类型推导翻译为纯简单类型 lambda 演算的项，为带记录和子类型的语言定义了强制语义。通过修改上面呈现的 subtype 函数来实现这些转换，使其构造并返回一个强制函数（表示为项），并同样修改 typeof 函数，使其同时返回一个类型和一个翻译后的项。然后应评估翻译后的项（而不是原始输入项），并像往常一样打印结果。





## 18 案例研究：命令式对象

在本章中，我们将迎来第一个实质性的编程示例。我们将使用已定义的大部分特性——函数、记录、一般递归、可变引用和子类型化——来构建一组支持对象和类的编程惯用法，这些对象和类类似于 Smalltalk 和 Java 等面向对象语言中发现的那些。本章不会为对象或类引入任何新的具体语法；我们在这里追求的是，通过展示如何使用较低级的构造来近似它们的行为，来尝试理解这些相当复杂的语言特性。

在本章的大部分内容中，这种近似实际上相当准确：我们可以通过将对象和类视为被解糖为我们已经见过的特性的简单组合的派生形式，来获得对象和类大多数特性的令人满意的实现。然而，当我们在 §18.9 中讨论虚方法和 self 时，我们将遇到一些与求值顺序相关的困难，这使得解糖有点不现实。对这些特性更令人满意的解释可以通过直接公理化它们的语法、操作语义和类型规则来获得，就像我们在第 19 章中所做的那样。

### 18.1 什么是面向对象编程？

关于“……的本质是什么？”的大多数争论，更多地揭示了参与者的偏见，而不是揭示讨论主题的任何客观真理。试图精确定义“面向对象”这一术语也不例外。尽管如此，我们可以识别出在大多数面向对象语言中都存在的几个基本特性，这些特性共同支持一种具有众所周知优缺点的独特编程风格。

本章中的示例是带有子类型化（图 15-1）、记录（15-3）和引用（13-1）的简单类型 lambda 演算中的项。相关的 OCaml 实现是 fullref。

- 1. 多重表示。

也许面向对象风格最基本的特征是，当对一个对象调用操作时，对象本身决定执行什么代码。响应同一组操作（即具有相同接口）的两个对象可能使用完全不同的表示，只要每个对象都带有适用于其特定表示的操作实现即可。这些实现称为对象的方法。在对象上调用操作——称为方法调用，或者更生动地说，向其发送消息——涉及在与对象关联的方法表中在运行时查找操作的名称，这个过程称为动态分派。

相比之下，传统的抽象数据类型（ADT）由一组值加上对这些值的操作的单一实现组成。（实现的这种静态定义相对于对象既有优点也有缺点；我们将在 §24.2 中进一步探讨这些。）

- 2. 封装。

对象的内部表示通常对对象定义之外的视图是隐藏的：只有对象自己的方法可以直接检查或操作其字段。1 这意味着对对象内部表示的更改只能影响程序中一个小的、容易识别的区域；这种约束极大地提高了大型系统的可读性和可维护性。

1. 在某些面向对象语言中，例如 和 ，允许将字段标记为 public 或 private。相反，在 Smalltalk 中，对象的所有方法都是公开可访问的，而 Java 和 C++ 允许将方法标记为 private，将其调用站点限制在同一对象的其他方法中。我们在这里将忽略这些细化，但它们已在研究文献中详细讨论过（Pierce and Turner, 1993; Fisher and Mitchell, 1998; Fisher, 1996a; Fisher and Mitchell, 1996; Fisher, 1996b; Fisher and Reppy, 1999）。

抽象数据类型提供了一种类似的封装形式，确保其值的具体表示仅在某个作用域内可见（例如，一个模块或 ADT 定义），并且该作用域外的代码只能通过调用在该特权作用域内定义的操作来操作这些值。

虽然大多数面向对象语言将封装视为一个基本概念，但也有几种语言并非如此。CLOS（Bobrow, DeMichiel, Gabriel, Keene, Kiczales, and Moon, 1988; Kiczales, des Rivières, and Bobrow, 1991）、Cecil (Chambers, 1992, 1993)、Dylan (Feinberg, Keene, Matthews, and Withington, 1997; Shalit, and KEA (Mudge, Hainer, and Hasing, 1991)) 以及 Castagna, Ghelli, and Longo (1995; Castagna, 1997) 的 lambda 演算中发现的多方法，将对象与方法分开，使用特殊类型或其他装置将方法分组到主体中。这些语言中用于对象创建、方法调用、类定义等的底层分派机制与我们在本章中描述的机制根本不同，尽管它们导致的高级编程惯用法相当相似。

- 3. 子类型化。

对象的类型——其接口——只是其操作的名称和类型的集合。对象的内部表示不会出现在其类型中，因为它不影响我们可以直接用对象做的事情。

对象接口自然地融入子类型关系中。如果一个对象满足接口 I，那么它显然也满足任何列出的操作少于 I 的接口 J，因为任何期望 J 对象的上下文只能在其上调用 J 操作，因此提供一个 I 对象应该始终是安全的。（因此，对象子类型化类似于记录子类型化。事实上，对于本章中开发的对象模型，它们将是同一回事。）能够忽略对象接口的部分，使我们能够编写一段代码以统一的方式操作多种不同类型的对象，只要求某个共同的操作集。

- 4. 继承。

共享部分接口的对象也通常会共享一些行为，我们希望只实现一次这些共同行为。大多数面向对象语言通过称为类的结构来实现这种行为的重用——类是可以从中实例化对象的模板——以及一种子类化机制，该机制允许通过为新方法添加实现并在必要时有选择地覆盖旧方法的实现，从旧类派生出新类。（而不是类，一些面向对象语言使用一种称为委托的机制，它结合了对象和类的特性。）

- 5. 开放递归。

大多数具有对象和类的语言提供的另一个方便特性是，一个方法体可以通过一个称为 self（或在某些语言中称为 this）的特殊变量来调用同一对象的另一个方法。self 的特殊行为是它是晚期绑定的，允许在一个类中定义的方法调用在第一个类的某个子类中稍后定义的另一个方法。

本章的其余部分将依次开发这些特性，从非常简单的“独立”对象开始，然后考虑越来越强大的类形式。

后续章节将考察对象和类的不同解释。第 19 章以 Java 风格直接处理（而非编码）对象和类。第 27 章回到本章开发的编码，使用有界量化来提高类构造的运行时效率。第 32 章开发了一个更雄心勃勃的编码版本，该版本在纯函数式环境中工作。

### 18.2 对象

在其最简单的形式中，一个 *对象* 只是一个封装某些内部 *状态* 并通过一组 *方法* 向客户端提供对该状态访问的数据结构。内部状态通常组织为许多可变的 *实例变量*（或 *字段*），这些变量在方法之间共享，对程序的其余部分不可访问。

本章贯穿始终的运行示例将是表示简单计数器的对象。每个计数器对象持有一个数字，并提供两个方法（即响应两个消息）--`get`，它导致返回当前值；和 `inc`，它递增该值。

使用我们在前几章讨论过的特性来获得这种行为的一种简单方法是，为对象的内部状态使用一个引用单元，并为方法使用一个函数记录。当前状态为 1 的计数器对象如下所示：

```
c = let x = ref 1 in
    {get = _._Unit. !x,
     inc = _._Unit. x:=succ(!x)};
```

+   ► c : {get:Unit->Nat, inc:Unit->Unit}

方法体都写成带有平凡参数的函数（写作 `\_`，因为我们不需要在方法体中引用它们）。抽象在创建对象时阻止方法体的求值，允许稍后通过反复将它们应用于单元参数来多次求值方法体。还要注意，该对象的状态在方法之间共享，对程序的其余部分不可访问：状态的封装直接源自变量 x 的词法作用域。

要调用对象 c 的方法，我们只需提取记录的一个字段并将其应用于适当的参数。例如：

```
c.inc unit;
```

+   ► unit : Unit

```
c.get unit;
```

+   ► 2 : Nat

```
(c.inc unit; c.inc unit; c.get unit);
```

+   ► 4 : Nat

由于 `inc` 方法返回 unit，我们可以使用 ;-notation（§11.3）来表示递增序列。我们也可以将上面的最后一行等价地写成：



```
let _ = c.inc unit in let _ = c.inc unit in c.get unit;
```

由于我们可能希望创建和操作许多计数器，为它们的类型引入一个缩写是很方便的：

```
Counter = {get:Unit->Nat, inc:Unit->Unit};
```

本章我们关注的是对象是如何构建的，而不是它们如何用于组织更大的程序。不过，我们确实想看看至少一个使用对象的函数，以便验证它能在具有不同内部表示的对象上工作。下面是一个简单的例子——一个接受计数器对象并调用其 `inc` 方法三次的函数：

```
inc3 = λc:Counter. (c.inc unit; c.inc unit; c.inc unit);
```

- inc3 : Counter -> Unit

```
(inc3 c; c.get unit);
```

- 7 : Nat

### 18.3 对象生成器

我们已经看到如何逐个构建单个计数器对象。编写一个计数器生成器——一个每次被调用时创建并返回新计数器的函数——同样容易。

```
newCounter =
λ_.Unit. let x = ref 1 in
{get = λ_.Unit. !x,
 inc = λ_.Unit. x:=succ(!x)};
```

- newCounter : Unit -> Counter

### 18.4 子类型

面向对象编程风格流行的原因之一是，它们允许相同的客户端代码操作多种形状的对象。例如，假设除了上面定义的 `Counter` 对象外，我们还创建一些带有额外方法的对象，该方法允许它们随时重置到初始状态（例如 1）。

```
ResetCounter = {get:Unit->Nat, inc:Unit->Unit, reset:Unit->Unit};
```

```
newResetCounter =
  \lambda\_.Unit. let x = ref 1 in
    {get = \lambda\_.Unit. !x,
     inc = \lambda\_.Unit. x:=succ(!x),
     reset = \lambda\_.Unit. x:=1};
```

- newResetCounter : Unit -> ResetCounter

由于 `ResetCounter` 拥有 `Counter` 的所有字段（再加一个），记录子类型规则告诉我们 `ResetCounter << Counter`。这意味着像 `inc3` 这样接受计数器作为参数的客户端函数也可以安全地用于可重置计数器：

```
rc = newResetCounter unit;
```

- rc : ResetCounter

```
(inc3 rc; rc.reset unit; inc3 rc; rc.get unit);
```

- 4 : Nat

### 18.5 分组实例变量

迄今为止，我们对象的状态仅由一个引用单元组成。显然，更有趣的对象通常会有多个实例变量。在接下来的章节中，能够将所有这些实例变量作为一个单元进行操作将很有用。为了实现这一点，让我们将计数器的内部表示改为引用单元的记录，并在方法体中通过从该记录投影字段来引用实例变量。

```
c = let r = {x=ref 1} in
  {get = \lambda\_.Unit. !(r.x),
   inc = \lambda\_.Unit. r.x:=succ(!(r.x))};
```

- c : Counter

这个实例变量记录的类型称为对象的 *表示类型*。

```
CounterRep = {x: Ref Nat};
```

### 18.6 简单类

`newCounter` 和 `newResetCounter` 的定义除了后者中的 reset 方法外完全相同。当然，这两个定义本身都很简短，因此这没什么区别，但如果我们想象它们在实践中很容易跨越多页，那么很明显我们更希望有一种方法在一个地方描述共同功能。大多数面向对象语言中实现此目的的机制称为类。

现实世界面向对象语言中的类机制往往复杂且功能繁多——self、super、可见性注解、静态字段和方法、内部类、友元类、final 和 Serializable 等注解，等等。我们将在这里忽略其中的大部分，并将注意力集中在类的最基本方面：通过继承进行代码复用，以及 self 的晚期绑定。目前，让我们只考虑前者。

在其最原始的形式中，类只是一个保存方法集合的数据结构，这些方法可以被实例化以产生一个新对象，或被扩展以产生另一个类。

我们为什么不能直接复用某个计数器对象的方法来构建可重置计数器呢？简单地说，因为在任何特定的计数器对象中，方法体都包含对某个特定实例变量记录的引用。显然，如果我们希望能够用不同的实例变量记录复用相同的代码，我们需要做的是将方法相对于实例变量进行抽象。这相当于将上面的 `newCounter` 函数拆分为两部分，一部分定义相对于任意实例变量记录的方法体，

```
counterClass =
\r:CounterRep.
{get = \_.Unit. !(r.x),
 inc = \_.Unit. r.x:=succ(!(r.x))};
```

另一部分分配一个实例变量记录并将其提供给方法体以创建对象：

```
newCounter =
\_.Unit. let r = {x=ref 1} in
counterClass r;
```

- newCounter : Unit -> Counter

- 所有这些复杂性的主要原因是，在大多数这些语言中，类是唯一的大规模结构化机制。确实，只有一种广泛使用的语言——OCaml——同时提供类和复杂的模块系统。大多数语言中的类往往成为所有与大规模程序结构有关的语言特性的倾倒之地。

- newCounter : Unit -> Counter

来自 `counterClass` 的方法体可以被复用以定义新类，称为子类。例如，我们可以定义一个可重置计数器的类：

```
resetCounterClass =
λr:CounterRep.
let super = counterClass r in
{get = super.get,
 inc = super.inc,
 reset = λ_:Unit. r.x:=1};
```

- resetCounterClass : CounterRep -> ResetCounter

与 `counterClass` 类似，这个函数接受一个实例变量记录并返回一个对象。在内部，它首先使用 `counterClass` 创建一个具有相同实例变量记录 `r` 的计数器对象；这个“父对象”绑定到变量 `super`。然后，它通过从 `super` 复制 `get` 和 `inc` 字段，并为 `reset` 字段提供一个新函数作为其值来构建一个新对象。由于 `super` 是基于 `r` 构建的，所有三个方法共享相同的实例变量。

要构建一个可重置计数器对象，我们同样只需为其实例变量分配内存并调用 `resetCounterClass`，实际工作就在那里发生。

```
newResetCounter =
λ_:Unit. let r = {x=ref 1} in resetCounterClass r;
```

- newResetCounter : Unit -> ResetCounter

#### 18.6.1 练习 [推荐，★★]：编写 `resetCounterClass` 的一个子类，带有额外方法 `dec`，该方法将计数器中存储的当前值减一。使用 fullRef 检查器测试你的新类。

### 18.6.2 练习 [★★ +]：将超类的大部分字段显式复制到子类方法记录中在记法上相当笨拙——它避免了在子类中显式重新输入超类方法的代码，但仍然涉及大量输入。如果我们打算以这种风格开发更大的面向对象程序，我们很快就会希望有一种更紧凑的记法，例如 “super with {reset = λ_:Unit. r.x:=1;}”，意思是 “一个与 super 完全相同但带有包含函数 `λ_:Unit. r.x:=1` 的 `reset` 字段的记录”。为这个构造写出语法、操作语义和类型规则。

我们应该强调，这些类是值，而不是类型。此外，如果我们愿意，可以创建许多生成完全相同类型对象的类。在 C++ 和 Java 等主流面向对象语言中，类具有更复杂的地位——它们既用作编译时类型，也用作运行时数据结构。这一点将在 §19.3 中进一步讨论。

### 18.7 添加实例变量

碰巧，我们的计数器和可重置计数器对象使用完全相同的内部表示。然而，一般来说，子类可能需要扩展不仅是方法，还包括其派生的超类的实例变量。例如，假设我们想定义一个“备份计数器”类，其 `reset` 方法将状态重置为上次调用 `backup` 方法时的值，而不是重置为一个常量值：

```
BackupCounter = {get:Unit->Nat, inc:Unit->Unit,
reset:Unit->Unit, backup: Unit->Unit};
```

要实现备份计数器，我们需要一个额外的实例变量来存储状态的备份值。

```
BackupCounterRep = {x: Ref Nat, b: Ref Nat};
```

正如我们通过复制 `get` 和 `inc` 方法并添加 `reset` 从 `counterClass` 派生出 `resetCounterClass` 一样，我们通过复制 `get` 和 `inc` 并提供 `reset` 和 `backup` 从 `resetCounterClass` 派生出 `backupCounterClass`。

```
backupCounterClass =
\r:BackupCounterRep.
let super = resetCounterClass r in
{get = super.get,
inc = super.inc,
reset = \lambda:Unit. r.x:=!(r.b),
backup = \lambda:Unit. r.b:=!(r.x)};
```

- backupCounterClass : BackupCounterRep -> BackupCounter

这个定义有两点有趣之处。首先，尽管父对象 `super` 包含一个 `reset` 方法，但我们选择编写一个新实现，因为我们想要不同的行为。新类覆盖了超类的 `reset` 方法。其次，子类型在这里在为构建 `super` 的表达式进行类型时起着本质作用：`resetCounterClass` 期望一个类型为 `CounterRep` 的参数，它是参数 `r` 的实际类型 `BackupCounterRep` 的超类型。换句话说，我们实际上为父对象提供了比其方法所需的更大的实例变量记录。

#### 18.7.1 练习 [推荐，**]：定义 `backupCounterClass` 的一个子类，带有两个新方法 `reset2` 和 `backup2`，控制第二个“备份



register." 这个寄存器应该与 backupCounterClass 添加的寄存器完全分离：调用 reset 应该将计数器恢复到上一次调用 backup 时的值（与现在一样），调用 reset2 应该将计数器恢复到上一次调用 backup2 时的值。使用 fullRef 检查器来测试你的类。

### 18.8 调用超类方法

变量 super 已经被用来将超类的功能复制到新的子类中。我们也可以在方法定义的主体中使用 super，用额外的内容来扩展超类的行为。例如，假设我们想要一个 backupCounter 类的变体，其中每次对 inc 方法的调用都会自动先调用 backup。（天知道这样的类有什么用——这只是个例子。）

```
funnyBackupCounterClass =
λr:BackupCounter.Rep.
let super = backupCounterClass r in
{get = super.get,
 inc = λ_.unit, (super.backup unit; super.inc unit),
 reset = super.reset,
 backup = super.backup};
```

- funnyBackupCounterClass : BackupCounter.Rep -> BackupCounter

注意，在 inc 的新定义中对 super.inc 和 super.backup 的调用，避免了在这里重复超类中 inc 或 backup 的代码。在更大的示例中，这种情况下避免重复功能所节省的开销可能是巨大的。

### 18.9 带有 Self 的类

我们的最终扩展是允许类的方法通过 self 相互引用。为了激发这个扩展，假设我们想要实现一个计数器类，其中包含一个 set 方法，可以从外部用来将当前计数设置为特定数字。

```
SetCounter = {get:Unit->Nat, set:Nat->Unit, inc:Unit->Unit};
```

而且，假设我们想要用 set 和 get 来定义 inc 方法，而不是直接读取和赋值实例变量 x。（想象一个更大的示例，其中 set 和 get 的定义各占很多页。）由于 get、set 和 inc 都定义在同一个类中，我们所要求的本质上是使这个类的方法相互递归。

我们在 §11.11 中看到过如何使用 fix 算子来构建函数的相互递归记录。我们只需将方法记录抽象为一个参数，该参数本身是一个函数记录（我们称之为 self），然后使用 fix 算子来“打结”，安排我们正在构建的那个记录就是作为 self 传递的那个记录。

```
setCounterClass =
  λr:CounterRep.
    fix
      (λself: SetCounter.
        {get = λ_ :Unit. !(r.x),
         set = λi:Nat. r.x:=i,
         inc = λ_ :Unit. self.set (succ (self.get unit)))};
```

- setCounterClass : CounterRep → SetCounter

这个类没有父类，因此不需要 super 变量。相反，inc 方法的主体从作为 self 传递给它的方法记录中调用 get，然后调用 set。这种 fix 的用法完全是 setCounterClass 内部的。我们然后以通常的方式创建 set-计数器。

```
newSetCounter =
  λ _:Unit. let r = {x=ref 1} in
    setCounterClass r;
```

- newSetCounter : Unit → SetCounter

### 18.10 通过 Self 实现开放递归

大多数面向对象语言实际上支持一种更一般的方法之间的递归调用形式，称为开放递归，或 self 的晚期绑定。我们可以通过从类定义中删除 fix 的使用来实现这种更一般的行为，

```
setCounterClass =
  λr:CounterRep.
    λself: SetCounter.
      {get = λ_ :Unit. !(r.x),
       set = λi:Nat. r.x:=i,
       inc = λ_ :Unit. self.set (succ(self.get unit)))};
```

- setCounterClass : CounterRep → SetCounter → SetCounter

并将其放在对象创建函数中。

```
newSetCounter =
  λ _:Unit. let r = {x=ref 1} in
  fix (setCounterClass r);
```

- newSetCounter : Unit -> SetCounter

请注意，移动 fix 的使用改变了 setCounterClass 的类型：它不再仅仅抽象于实例变量记录，还抽象于一个“self-对象”；两者都在实例化时提供。

通过 self 实现开放递归之所以有趣，是因为它允许超类的方法调用子类的方法，即使在定义超类时子类还不存在。实际上，我们改变了 self 的解释，使其不再是“这个类的方法”，而是提供对“当前对象实例化所来自的类的方法[可能是这个类的子类]”的访问。

例如，假设我们想要构建我们的 set-计数器的一个子类，用来跟踪 set 方法被调用了多少次。这个类的接口包括一个用于提取访问计数的额外操作，

```
InstrCounter = {get:Unit->Nat, set:Nat->Unit,
inc:Unit->Unit, accesses:Unit->Nat};
```

并且表示包括一个用于访问计数的实例变量：

```
InstrCounterRep = {x: Ref Nat, a: Ref Nat};
```

在带计数器类的定义中，inc 和 get 方法是从我们上面定义的 setCounterClass 复制过来的。accesses 方法以通常的方式编写。在 set 方法中，我们先递增访问计数，然后使用 super 来调用超类的 set。

```
instrCounterClass =
  λr:InstrCounterRep.
  λself: InstrCounter.
  let super = setCounterClass r self in
  {get = super.get,
   set = λi:Nat. (r.a:=succ(!r.a)); super.set i,
   inc = super.inc,
   accesses = λ _:Unit. !(r.a)};
```

- instrCounterClass : InstrCounterRep ->
  InstrCounter -> InstrCounter

由于通过 self 实现开放递归，从 inc 主体对 set 的调用将导致实例变量 a 被递增，即使 set 的递增行为是在子类中定义的，而 inc 的定义出现在超类中。

### 18.11 开放递归和求值顺序

我们对 instrCounterClass 的定义有一个问题——我们无法用它来构建实例！如果我们以通常的方式编写 newInstrCounter

```
newInstrCounter =
λ _:Unit. let r = {x=ref 1, a=ref 0} in
fix (instrCounterClass r);
```

- newInstrCounter : Unit → InstrCounter

然后尝试通过将其应用于 unit 来创建一个带计数器，

```
ic = newInstrCounter unit;
```

求值器将发散。要看这是如何发生的，请考虑当我们从这个项开始时随之而来的求值步骤序列。

- 1. 我们首先将 newInstrCounter 应用于 unit，得到

```
let r = {x=ref 1, a=ref 0} in fix (instrCounterClass r)
```

- 2. 接下来，我们分配两个 ref 单元，将它们打包成一个记录——我们称之为 <ivars>——并用 <ivars> 替换其余部分中的 r。

```
fix (instrCounterClass <ivars>)
```

- 3. 我们将 <ivars> 传递给 instrCounterClass。由于 instrCounterClass 以两个 lambda 抽象开头，我们立即得到一个正在等待 self 的函数，

```
fix (λself:InstrCounter.
let super = setCounterClass <ivars> self in <methods>)
```

其中 <methods> 是带计数器方法的记录。我们称这个函数为 <f>，并写出当前状态 (fix <f>)。

- 4. 我们应用 fix 的求值规则（图 11-12，第 144 页中的 E-Fix），它通过将 (fix <f>) 代入 <f> 主体中的 self 来“展开” fix <f>，得到

```
let super = setCounterClass <ivars> (fix <f>) in <methods>
```

- 5. 我们现在将 setCounterClass 应用于 <ivars> 归约，得到：

```
let super = (λself:SetCounter. <smethods>) (fix <f>)
in <methods>
```

其中 <smethods> 是 set-计数器方法的记录。

- 6. 根据应用的求值规则，我们无法将 (λself:SetCounter. <smethods>) 应用于 (fix <f>) 归约，直到后者归约为一个值。因此，求值的下一步再次展开 fix <f>，得到：
let super = (λself:SetCounter. <smethods>)
  (let super = setCounterClass <ivars> (fix <f>)
  in <imethods>)
in <imethods>

- 7. 由于外部 lambda 抽象的参数仍然不是一个值，我们必须继续对内部求值。我们执行 setCounterClass 对 <ivars> 的应用，得到
let super = (λself:SetCounter. <smethods>)
  (let super = (λself:SetCounter. <smethods>)
  (fix <f>)
  in <imethods>)
in <imethods>

- 8. 现在我们创建了一个与外部形式相似的内部应用。和之前一样，这个内部应用无法在其参数 fix <f> 完全求值之前归约。因此，我们的下一步再次展开 fix <f>，得到一个形式与步骤 6 相同的、更深层嵌套的表达式。到这一点应该清楚，我们永远不会轮到求值外部应用。

直觉上，这里的问题是 fix 算子的参数过早地使用了它自己的参数 self。fix 的操作语义定义的期望是，当我们将 fix 应用于某个函数 \(\lambda x. t\) 时，主体 t 应该只在“受保护”的位置引用 x，例如内部 lambda 抽象的主体。例如，我们在第 143 页通过将 fix 应用于形式为 \(\lambda ie. \lambda x. \dots\) 的函数来定义 iseven，其中主体中对 ie 的递归引用受到了对 x 的抽象的保护。相比之下，instrCounterClass 的定义试图在计算 super 的值时立即使用 self。

在这一点上，我们可以采取几种方法：

- 我们可以保护 instrCounterClass 中对 self 的引用，以防止其过早求值，例如通过插入虚拟 lambda 抽象。我们将在下面开发这个解决方案。我们会看到它并不完全令人满意，但它简单易懂且易于理解



使用我们已经见过的机制。稍后，当我们在第 32 章中考虑纯函数式对象编码时，我们也会发现它很有用。

- 我们可以寻找使用低级语言特性来建模类语义的不同方式。例如，我们可以不使用 `fix` 来构建类的方法表，而是使用引用更显式地构建它。我们在 §18.12 中发展这一想法，并在第 27 章中进一步完善它。

- 我们可以放弃用 lambda-抽象、记录和 `fix` 来编码对象和类，而是将它们作为语言原语，带有自己的求值（和类型）规则。然后，我们可以简单地选择与我们对对象和类应如何行为的意图相匹配的求值规则，而不是试图绕过应用和 `fix` 的给定规则所带来的问题。这种方法将在第 19 章中发展。

使用虚拟 lambda-抽象来控制求值顺序是函数式编程社区中一个众所周知的技巧。其思想是，任意表达式 `t` 可以转换为一个函数 `λ_:Unit.t`，称为 _thunk_。`t` 的这种“thunked 形式”是一个语法值；求值 `t` 涉及的所有计算都会被推迟，直到 thunk 被应用于 `unit`。这给了我们一种以未求值形式传递 `t` 的方法，之后再请求其结果。

我们目前想要做的是推迟 `self` 的求值。我们可以通过将其类型从对象（例如 `SetCounter`）更改为对象 thunk（`Unit→SetCounter`）来实现这一点。这涉及（1）更改类中 `self` 参数的类型，（2）在构建结果对象之前添加一个虚拟抽象，以及（3）将方法体中每个 `self` 出现更改为 `self unit`。

```
setCounterClass =
λr:CounterRep.
λself:Unit→SetCounter.
λ_:Unit.
{get = λ_:Unit. !(r.x),
set = λi:Nat. r.x:=i,
inc = λ_:Unit. (self unit).set(succ((self unit).get unit))};
```

- setCounterClass : CounterRep → (Unit→SetCounter) → Unit → SetCounter

由于我们不希望 `newSetCounter` 的类型发生变化（它仍应返回一个对象；我们还需要稍微修改其定义，以便在形成 `setCounterClass` 的不动点时向其产生的 thunk 传递一个 unit 参数）。

```
newSetCounter =
  \_ :Unit. let r = {x=ref 1} in
  fix (setCounterClass r) unit;
```

- newSetCounter : Unit -> SetCounter

instrCounterClass 的定义也需要类似的更改。请注意，这些修改实际上都不需要任何思考：一旦我们更改了 self 的类型，其他所有更改都由类型规则决定。

```
instrCounterClass =
  \r:InstrCounterRep.
  \self: Unit → InstrCounter.
  \_ :Unit.
    let super = setCounterClass r self unit in
    {get = super.get,
     set = \i:Nat. (r.a:=succ(!r.a); super.set i),
     inc = super.inc,
     accesses = \_ :Unit. !(r.a)};
```

- instrCounterClass : InstrCounterRep → (Unit → InstrCounter) → Unit → InstrCounter

最后，更改 newInstrCounter，使其向由 fix 构建的 thunk 提供一个虚拟参数。

```
newInstrCounter =
  \_ :Unit. let r = {x=ref 1, a=ref 0} in
  fix (instrCounterClass r) unit;
```

- newInstrCounter : Unit -> InstrCounter

我们现在可以使用 newInstrCounter 来实际构建一个对象。

```
ic = newInstrCounter unit;
```

- ic : InstrCounter

请回顾，在添加 thunks 之前，这一步是发散的。以下测试演示了 accesses 方法如何计算对 set 和 inc 的调用，正如我们所期望的那样。

```
(ic.set 5; ic.accesses unit);
```

- 1 : Nat

```
(ic.inc unit; ic.get unit);
```

- 6 : Nat

```
ic.accesses unit;
-> 2 : Nat
```

#### 18.11.1 练习 [推荐, ***]: 使用 fullref 检查器实现上述类的以下扩展：

- 1. 重写 instrCounterClass，使其也计算对 get 的调用。
- 2. 使用 §18.4 中的方法，为你修改后的 instrCounterClass 添加一个包含 reset 方法的子类。
- 3. 添加另一个子类，如 §18.7 所示，也支持备份。

### 18.12 更高效的实现

上面的测试表明，我们的类实现与 Smalltalk、C++ 和 Java 等语言中通过 self 进行方法调用的“开放递归”行为相匹配。但是，我们应该注意，从效率角度来看，该实现并不完全令人满意。我们插入的所有 thunk 以使 fix 计算收敛，都会推迟类方法表的计算。特别是，请注意，方法体中对 self 的所有调用都变成了 (self unit)——也就是说，每次我们对 self 的某个方法进行递归调用时，self 的方法都会即时重新计算！

我们可以通过在构建对象时使用引用单元而不是固定点来“打结”类层次结构，从而避免所有这些重新计算。3 与其将类抽象为一个稍后将使用 fix 构建的名为 self 的方法记录，不如将类抽象为对方法记录的引用，并首先分配该记录。也就是说，我们通过首先为类的方法分配一个堆单元（初始化为虚拟值），然后构建真正的方法（将指向该堆单元的指针传递给它们，以便它们可以进行递归调用），最后将单元回填为包含真正的方法来实例化一个类。例如，这里是 setCounterClass 的另一个示例。

```
setCounterClass =
λr:CounterRep. \self: Ref SetCounter.
{get = \_ :Unit. ! (r.x),
 set = \i:Nat. r.x:=i,
 inc = \_ :Unit. !(self).set (succ (!(self).get))};
```

3. 这基本上与我们在练习 13.5.8 的解答中使用的相同想法。我感谢 James Riely 提出的见解，即可以通过利用 Source 类型的协变性将此方法应用于类构建。

- setCounterClass : CounterRep -> (Ref SetCounter) -> SetCounter

self 参数是指向包含当前对象方法的单元的指针。调用 setCounterClass 时，该单元将初始化为虚拟值：

```
dummySetCounter =
  {get = _:Unit. 0,
   set = _:Nat. unit,
   inc = _:Unit. unit;}
```

- dummySetCounter : SetCounter

```
newSetCounter =
  λ_:Unit.
    let r = {x=ref 1} in
    let cAux = ref dummySetCounter in
    (cAux := (setCounterClass r cAux); !cAux);
```

- newSetCounter : Unit -> SetCounter

但是，由于所有解引用操作（!self）都受到 lambda-抽象的保护，该单元在被 newSetCounter 回填之前不会实际被解引用。

为了支持构建 setCounterClass 的子类，我们需要对其类型进行进一步改进。每个类都期望其 self 参数具有与其构建的方法记录相同的类型。也就是说，如果我们定义一个计数器子类，那么该类的 self 参数将是指向计数器方法记录的指针。但是，如我们在 §15.5 中所见，Ref SetCounter 和 Ref InstrCounter 类型不兼容——将后者提升到前者是不合理的。当我们尝试在 instrCounterClass 的定义中创建 super 时，这会导致麻烦（即参数类型不匹配）。

```
instrCounterClass =
  λr:InstrCounterRep. λself: Ref InstrCounter.
    let super = setCounterClass r self in
    {get = super.get,
     set = \i:Nat. (r.a:=succ(!r.a); super.set i),
     inc = super.inc,
     accesses = \_ :Unit. !(r.a)};
```

- 错误：参数类型不匹配

摆脱这一困难的方法是将 self 类型中的 Ref 构造器替换为 Source——也就是说，向类传递仅从方法指针读取的能力，而不是写入它的能力（它也不需要）。如我们在 §15.5 中所见，Source 允许协变子类型——即，我们有 Ref InstrCounter <: Ref SetCounter——因此 instrCounterClass 中 super 的创建变得类型正确。

```
setCounterClass =
  \r:CounterRep. \self: Source SetCounter.
    {get = \_ :Unit. !(r.x),
     set = \i:Nat. r.x:=i,
     inc = \_ :Unit. !(self).set (succ (!(self).get));}
```

- setCounterClass : CounterRep -> (Source SetCounter) -> SetCounter

```
instrCounterClass =
  \r:InstrCounterRep. \self: Source InstrCounter.
    let super = setCounterClass r self in
    {get = super.get,
     set = \i:Nat. (r.a:=succ(!r.a); super.set i),
     inc = super.inc,
     accesses = \_ :Unit. !(r.a);}
```

- instrCounterClass : InstrCounterRep -> (Source InstrCounter) -> InstrCounter

要构建一个计数器对象，我们首先像以前一样定义一个虚拟的计数器方法集合，作为 self 指针的初始值。

```
dummyInstrCounter =
  {get = \_ :Unit. 0,
   set = \i:Nat. unit,
   inc = \_ :Unit. unit,
   accesses = \_ :Unit. 0;}
```

- dummyInstrCounter : InstrCounter

然后，我们通过为实例变量和方法分配堆空间，调用 instrCounterClass 构建实际方法，并回填引用单元来创建一个对象。

```
newInstrCounter =
  \_ :Unit.
    let r = {x=ref 1, a=ref 0} in
    let cAux = ref dummyInstrCounter in
    (cAux := (instrCounterClass r cAux); !cAux);
```

- newInstrCounter : Unit -> InstrCounter





构建方法表的代码（在 `instrCounterClass` 和 `counterClass` 中）现在每次对象创建时只调用一次，而不是每次方法调用时调用一次。这实现了我们最初的目标，但效率仍不尽如人意：毕竟，我们为每个被测计数器对象构建的方法表始终完全相同，因此似乎我们应该能够在类定义时只计算一次此方法表，之后再也不计算。我们将在第 27 章中看到，如何使用在第 26 章中介绍的 *有界量化* 来实现这一点。

### 18.13 回顾

本章第一节列出了面向对象编程风格的几个显著特征。让我们回顾这些特征，并简要讨论它们与本章中开发的示例之间的关系。

- 1. **多重表示。** 本章中我们看到的所有对象都是计数器——即，它们属于类型 `Counter`。但它们的表示差异很大，从 §18.2 中的单个引用单元到 §18.9 中包含多个引用的记录。每个对象都是一个函数记录，提供适合其自身内部表示的 `Counter` 方法（以及可能的其他方法）的实现。

- 2. **封装。** 对象的实例变量只能从其方法中访问，这一事实直接源于我们构建对象的方式：通过将实例变量记录传递给构造函数来构建方法。显然，实例变量只能从方法内部 *命名*。

- 3. **子类型化。** 在这种设置中，对象类型之间的子类型化仅仅是函数记录类型之间的普通子类型化。

- 4. **继承。** 我们通过将现有超类的方法实现复制到新定义的子类来模拟继承。这里有一些有趣的技术细节：严格来说，超类和新子类都是从实例变量到方法记录的 *函数*。子类等待其实例变量，然后使用给定的实例变量实例化超类，形成在相同变量上操作的超类方法记录。

- 5. **开放递归。** 现实世界面向对象语言中由 `self`（或 `this`）提供的开放递归，在这里通过不仅对实例变量，而且对 `self` 参数进行抽象来建模，该参数可用于在方法中引用同一对象的其他方法。该参数在对象创建时通过使用 fix 来“打结”进行解析。

#### 18.13.1 练习 [***]

对象的另一个有用特性是对象标识的概念——一个名为 sameObject 的操作，如果其两个参数求值为同一个对象则返回 true，如果它们求值为在不同时间（通过不同对 new 函数的调用）创建的对象则返回 false。本章的对象模型可以如何扩展以支持对象标识？

### 18.14 注释

对象编码是编程语言研究社区的示例和问题的常见来源。Reynolds (1978) 给出了早期的编码；Cardelli (1984) 的一篇文章激发了该领域的普遍兴趣。Cook (1989)、Cook 和 Palsberg (1989)、Kamin (1988) 以及 Reddy (1988) 发展了用固定点来理解 self 的理论；Kamin 和 Reddy (1994) 以及 Bruce (1991) 探讨了这些模型之间的关系。

该领域的若干重要早期论文收录在 Gunter 和 Mitchell (1994) 中。后续发展由 Bruce、Cardelli 和 Pierce (1999) 以及 Abadi 和 Cardelli (1996) 进行了综述。Bruce (2002) 提供了该领域进展的最新图景。关于对象及其类型系统的替代基础方法可以在 Palsberg 和 Schwartzbach (1994) 以及 Castagna (1997) 中找到。

第 32 章末尾有一些附加的历史注释。

## 19 案例研究：轻量级 Java

我们在第 18 章中看到，带有子类型化、记录和引用的 λ-演算可以建模面向对象编程的某些关键特征。该章的目标是通过将这些特征编码为更基本的特征来加深我们对它们的理解。在本章中，我们采用不同的方法，展示如何将前几章中的思想应用于基于 Java 的核心面向对象语言的 *直接* 处理。假设读者已具备 Java 的基础知识。

### 19.1 简介

形式化建模可以为编程语言等复杂现实世界工艺品的设计提供显著帮助。形式化模型可用于精确描述设计的某些方面，陈述并证明其属性，并将注意力引向否则可能被忽略的问题。然而，在制定模型时，完整性与紧凑性之间存在张力：模型同时处理的方面越多，它就变得越笨拙。通常，选择一个不那么完整但更紧凑的模型是明智的，以最小的投入获得最大的洞察。这种策略在最近关于 Java 形式化属性的大量论文中可见，这些论文省略了并发和反射等高级特征，而是专注于可以应用成熟理论的完整语言片段。

轻量级 Java（Featherweight Java，FJ）由 Igarashi、Pierce 和 Wadler (1999) 提出，作为建模 Java 类型系统的 *最小* 核心演算的候选者。FJ 的设计近乎执着地偏爱紧凑性而非完整性，仅有五种项形式：对象创建、方法调用、字段访问、类型转换和变量。其语法、类型规则和操作语义可以舒适地容纳在单页（信纸大小）上。事实上，其设计目标是在保留 Java 类型系统的核心特征的同时，尽可能省略更多特征——甚至包括赋值。FJ 与 Java 的纯函数式核心存在直接对应关系，即每个 FJ 程序实际上都是一个可执行的 Java 程序。

FJ 仅比 λ-演算或 Abadi 和 Cardelli 的对象演算 (1996) 大一点点，并且比其他基于类的语言（如 Java）的形式化模型要小得多，包括 Drossopoulou、Eisenbach 和 Khurshid (1999)、Syme (1997)、Nipkow 和 Oheimb (1998) 以及 Flatt、Krishnamurthi 和 Felleisen (1998a, 1998b) 的模型。由于更小，FJ 可以专注于几个关键问题。例如，我们将看到，在小步操作语义中捕捉 Java 类型转换结构的行为比我们预期的更棘手。

FJ 的主要应用是建模 Java 的扩展。由于 FJ 本身非常紧凑，它将注意力集中在扩展的基本方面。此外，由于纯 FJ 的类型安全证明非常简单，即使是重大扩展的严格安全证明也可能保持可控。原始 FJ 论文通过用类似 GJ (Bracha, Odersky, Stoutamire, and Wadler, 1998) 的泛型类和方法丰富 FJ 来说明了这一效用。后续论文 (Igarashi, Pierce, and Wadler, 2001) 形式化了原始类型，这是 GJ 中引入的一种特性，用于简化 Java 程序向 GJ 演进。Igarashi 和 Pierce (2000) 使用 FJ 作为研究 Java 内部类特性的基础。FJ 还被用于研究 Java 的类型保持编译 (League, Trifonov, and Shao, 2001) 和语义基础 (Studer, 2001)。

设计 FJ 的目标是使其类型安全证明尽可能简洁，同时仍然捕捉完整 Java 中核心特征的安全论证的本质。任何使安全证明变长但又没有实质性不同的语言特性都是省略的候选者。与同类研究一样，FJ 省略了并发和反射等高级特征。FJ 中缺失的其他特性包括赋值、接口、重载、对 super 的消息、空指针、基础类型（int、bool 等）、抽象方法声明、内部类、子类字段对超类字段的遮蔽、访问控制（public、private 等）和异常。FJ 确实建模的 Java 特性包括互递归类定义、对象创建、字段访问、方法调用、方法重写、通过 `this` 的方法递归、子类型化和类型转换。

FJ 中的一个关键简化是省略赋值。我们假设对象的字段由其构造函数初始化，之后永不更改。这将 FJ 限制为 Java 的“函数式”片段，其中许多常见的 Java 惯用法（如枚举的使用）无法表示。





尽管如此，这个片段在计算上是完备的（很容易将lambda演算编码到其中），并且足够大以包含有用的程序——例如，Felleisen和Friedman的Java教材（1998）中的许多程序都采用纯函数式风格。

### 19.2 概览

在FJ中，一个程序由一组类定义加上一个待求值的项组成，对应于完整Java中`main`方法的方法体。以下是FJ中的一些典型类定义。

```
class A extends Object { A() { super(); } }
```

```
class B extends Object { B() { super(); } }
```

```
class Pair extends Object {
Object fst, snd;
// Constructor:
Pair(Object fst, Object snd) {
super(); this.fst=fst; this.snd=snd; }
// Method definition:
Pair setfst(Object newfst) {
return new Pair(newfst, this.snd); } }
```

为了语法规整性，我们总是包含超类（即使它是Object），总是写出构造函数（即使对于平凡的类A和B），并且在字段访问或方法调用中总是命名接收者（如this.snd），即使接收者是this。构造函数总是采用相同的样式形式：每个字段有一个参数，与字段同名；调用超类构造函数以初始化超类的字段；然后将剩余字段初始化为相应的参数。在这个例子中，所有三个类的超类都是Object，它没有字段，因此super的调用没有参数。构造函数是FJ程序中super()出现的唯一位置。由于FJ不提供有副作用的操作，方法体总是由return后跟一个项组成，如setfst()的方法体中。

FJ中有五种项的形式。在示例中，new A()、new B()和new Pair(..., ...)是对象构造函数，而...setfst(...)是方法调用。在setfst的方法体中，项this.snd是字段访问，而newfst和this的出现是变量。1 在上述定义的上下文中，项

```
new Pair(new A(), new B()).setfst(new B())
```

求值为new Pair(new B(), new B())。

1. FJ的语法与Java略有不同，它将this视为变量而非关键字。

剩余的项形式是强制类型转换（参见§15.5）。项

```
((Pair)new Pair(new A(), new B())).snd
```

求值为new B()。子项(Pair)t（其中t是new Pair(...).fst）是一个强制类型转换。需要此转换，因为t是对fst的字段访问，fst被声明为包含一个Object，而下一个字段访问（对snd）仅在Pair上有效。在运行时，求值规则检查fst字段中存储的Object是否是一个Pair（在此例中检查成功）。

丢弃副作用有一个令人愉快的副作用：求值可以完全在FJ的语法内形式化，无需额外的堆建模机制（参见第13章）。有三个基本计算规则：一个用于字段访问，一个用于方法调用，一个用于强制类型转换。回顾在lambda演算中，应用的求值规则假设函数首先被简化为lambda抽象。同样，在FJ中，求值规则假设被操作的对象首先被简化为一个new项。lambda演算的口号是“一切皆函数”；这里，“一切皆对象”。

下一个示例展示了字段访问规则（E-PROJNEW）的应用：

```
new Pair(new A(), new B()).snd —> new B()
```

由于对象构造函数的样式化语法，我们知道构造函数为每个字段有一个参数，顺序与字段声明顺序相同。这里字段是fst和snd，对snd字段的访问选择第二个参数：

方法调用规则（E-INVKNEW）的应用如下：

```
new Pair(new A(), new B()).setfst(new B())
—> [ newfst <- new B(),
     this <- new Pair(new A(), new B()) ]
     new Pair(newfst, this.snd)
即，new Pair(new B(), new Pair(new A(), new B()).snd)
```

调用的接收者是对象new Pair(new A(), new B())，因此我们在Pair类中查找setfst方法，发现它有形式参数newfst和方法体new Pair(newfst, this.snd)。调用归约为方法体，其中形式参数被实际参数替换，特殊变量this被接收者对象替换。这与lambda演算的beta-约简规则（E-APPABS）类似。关键区别在于：接收者的类决定了查找方法体的位置（支持方法重写），以及将接收者替换为this（支持“通过自身的开放递归”）。² 在FJ中，如同在lambda演算中，如果形式参数在方法体中出现多次，可能导致实参值的复制，但由于没有副作用，这种与标准Java语义的差异无法被观察到。

FJ中强制类型转换规则（E-CASTNEW）如下：

```
(Pair)new Pair(new A(), new B()) -> new Pair(new A(), new B())
```

一旦转换的对象被归约为一个对象，就很容易检查构造函数的类是否是转换目标的子类。如果是（如本例所示），归约将移除转换。如果不是，如在项(A)new B()中，则没有规则适用，计算卡住，表示运行时错误。

计算可能卡住的有三种方式：尝试访问类未声明的字段，尝试调用类未声明的方法（“消息未被理解”），或尝试将对象转换为其运行时类的超类以外的东西。我们将证明，前两种情况在类型正确的程序中永远不会发生，第三种情况在不包含向下转换（以及没有“愚蠢转换”——下文将解释的一个技术细节）的类型正确程序中也永远不会发生。

我们采用标准的按值求值策略。以下是上述第二个示例项的求值步骤，每一步中下一个要归约的子项都加下划线。

- ((Pair)new Pair(new A(), new B())).snd
- -> new Pair(new A(), new B()).snd
- -> new B()

### 19.3 名义类型系统与结构类型系统

在继续对FJ进行正式定义之前，我们应暂停审视FJ（以及Java）与本书主要关注的类型lambda演算之间的一个基本风格差异。这一差异涉及类型名称的地位。

在前面的章节中，我们经常为冗长或复合的复合类型定义短名称，以提高示例的可读性，例如：

```
NatPair = {fst:Nat, snd:Nat};
```

此类定义纯粹是装饰性的：名称NatPair只是{fst:Nat, snd:Nat}的简单缩写，两者在每个上下文中都可以互换。我们对演算的正式介绍忽略了缩写。

相比之下，在Java中，如同在许多广泛使用的编程语言中，类型定义扮演着更为重要的角色。Java程序中使用的每个复合类型都有一个名称，当我们声明局部变量、字段或方法参数的类型时，总是通过给出名称来完成。像{fst:Nat, snd:Nat}这样的“裸”类型根本不能出现在这些位置。

这些类型名称在Java的子类型关系中起着关键作用。每当引入一个新名称（在类或接口定义中）时，程序员都会明确声明新类扩展哪些类和接口（或者，在新类和现有接口的情况下，“实现”）。编译器会检查这些声明，以确保新类或接口提供的功能确实扩展了每个超类或超接口的功能——此检查对应于类型lambda演算中的记录子类型。子类型关系现在定义在类型名称之间，作为声明的直接子类型关系的自反传递闭包。如果一个名称未被声明为另一个名称的子类型，那么它就不是。

像Java这样的类型系统，其中名称很重要且子类型关系被显式声明，被称为名义类型系统。像本书中大多数类型系统那样，名称非关键且子类型关系直接定义在类型结构上的，被称为结构类型系统。

名义类型系统相对于结构式表述既有优点也有缺点。可能最重要的优点是，名义系统中的类型名称不仅在类型检查期间有用，在运行时也同样有用。大多数名义语言会为每个运行时对象附加一个包含其类型名称的头字，具体表示为指向描述该类型并给出其直接超类型指针的运行时数据结构的指针。这些类型标签对于多种目的非常有用，包括运行时类型测试（例如，Java的instanceof测试和向下转换操作）、打印、将数据结构编组为二进制形式以存储在文件中或通过网络传输，以及反射设施，这些设施允许程序动态调查其所获得对象的字段和方法。运行时类型标签也可以在结构系统中支持（参见Glew, 1999；League, Shao, and Trifonov, 1999；League, Trifonov, and Shao, 2001；以及那里给出的引用），但它们构成一个额外的，


独立机制；在名义系统中，运行时标签与编译时类型相同。

名义系统一个不那么重要但令人愉悦的属性是，它们为递归类型（即定义中提及自身的类型）提供了自然且直观的解释。（我们将在第 20 章详细讨论递归类型。）此类类型在严肃编程中无处不在，因为描述列表和树等常见结构需要它们，而名义类型系统以最直接的方式支持它们：在自身声明体中引用 List 与引用任何其他类型一样容易。确实，即使 *mutually* 递归类型也很简单。我们将类型名称集视为从一开始就给定，因此，如果类型 A 的定义涉及名称 B，而 B 的定义引用 A，则不存在“哪个先定义”的问题。当然，递归类型也可以在结构类型系统中处理。确实，具有结构类型的高级语言（如 ML）通常会将递归类型与其他特性“捆绑”在一起，因此对于程序员来说，它们与在名义语言中一样自然且易于使用。但在旨在用于更基础目的（如类型安全证明）的演算中，处理递归类型所需的机制可能变得相当繁重，尤其是当允许互相递归类型时。递归类型在名义系统中基本上是免费的，这一事实是一个明显的好处。

名义系统的另一个优势是，检查一个类型是否是另一个类型的子类型几乎变得微不足道。当然，编译器仍然需要验证声明的子类型关系是否安全，这本质上复制了结构子类型关系，但这项工作只需在每个类型定义的地方完成一次，而不是在每次子类型检查时完成。这使得在名义类型系统的类型检查器中实现良好性能变得有些容易。然而，在更严肃的编译器中，名义和结构风格之间的差异是否对性能有很大影响尚不明确，因为结构系统的精心设计的类型检查器包含将大多数子类型检查减少到单次比较的表示技术——参见第 222 页。

对显式子类型声明经常引用的最后一个优势是，它们防止了“伪子类型”，即类型检查器未能拒绝在期望完全不同但结构兼容的类型的地方使用一种类型的值的程序。这一点比上述观点更具争议，因为还有其他——或许更好的——防止伪子类型的方法，例如使用单构造器数据类型（第 138 页）或抽象数据类型（第 24 章）。

考虑到所有这些优势——尤其是类型标签的一般实用性和递归类型的简单处理——名义类型系统成为主流编程语言的常态也就不足为奇了。另一方面，编程语言的研究文献几乎完全关注结构类型系统。造成这种情况的一个直接原因是，至少在没有递归类型的情况下，结构系统更整洁、更优雅。在结构环境中，类型表达式是一个封闭实体：它携带了理解其含义所需的所有信息。在名义系统中，我们始终相对于某个全局类型名称及其相关定义的集合进行工作。这往往使定义和证明变得更加冗长。

一个更有趣的原因是，研究文献倾向于关注更高级的特性——特别是，用于类型抽象的强大机制（参数多态、抽象数据类型、用户定义的类型算子、函子等）——以及体现这些特性的 ML 和 Haskell 等语言。不幸的是，此类特性并不十分舒适地适应名义系统。例如，List(T) 这样的类型似乎是不可约的复合类型——程序中某处只会有一个构造器 List 的定义，我们需要参考该定义来了解 List(T) 的行为，因此不能将 List(T) 视为原子名称。少数名义行为已扩展了此类“泛型”特性（Myers, Bank, and Liskov, 1997; Agesen, Freund, and Mitchell, 1997; Bracha, Odersky, Stoutamire, and Wadler, 1998; Cartwright and Steele, 1998; Stroustrup, 1997），但此类扩展的结果不再是纯粹的名义系统，而是两种方法的某种复杂混合体。因此，具有高级类型特性的语言设计者倾向于支持结构方法。名义和结构类型系统之间关系的完整描述仍然是正在进行的研究课题。

### 19.4 定义

我们现在转向 FJ 的正式定义。

### 语法

FJ 的语法如图 19-1 所示。元变量 A、B、C、D 和 E 取值于类名；f 和 g 取值于字段名；m 取值于方法名；x 取值于参数名；s 和 t 取值于项；u 和 v 取值于值；CL 取值于类声明；K 取值于构造器声明；M 取值于方法声明。我们假设变量集包含特殊变量 this，但 this 永远不会用作

| 语法 | 子类型 |
|--------|-----------|
| CL ::= 类声明： | C <: C |
| class C extends C { C f; K M; } | C <: D  D <: E<br>-----------<br>C <: E |
| K ::= 构造器声明： | |
| K(C f) { super(f); this.f=f; } | |
| M ::= 方法声明： | CT(C) = class C extends D { ... } |
| C m(C x) { return t; } | ----------- |
| t ::= 项： | C <: D |
| x 变量 | |
| t.f 字段访问 | |
| t.m(t) 方法调用 | |
| new C(t) 对象创建 | |
| (C) t 强制转换 | |
| v ::= 值： | |
| new C(v) 对象创建 | |

图 19-1：羽量 Java（语法和子类型）

作为方法的参数名称。相反，它被视为在每个方法声明中隐式绑定。方法调用的求值规则（图 19-3 中的规则 E-INVKNEW）将替换一个适当的对象作为 this，同时还将参数值替换为参数。

我们将 f̄ 写作 f₁, ..., fₙ 的简写（同样适用于 C̄、x̄ 等），并将 M̄ 写作 M₁, ..., Mₙ（不带逗号）。我们以类似方式缩写对序列的操作，将 "C̄ f̄" 写作 "C₁ f₁, ..., Cₙ fₙ"，其中 n 是 C̄ 和 f̄ 的长度，用于声明 "C₁ f₁; ...; Cₙ fₙ" 和 "this.f₁=f₁; ...; this.fₙ=fₙ。" 假设字段声明、参数名和方法声明的序列不包含重复名称。

声明 class C extends D { C f; K M } 引入一个名为 C、超类为 D 的类。新类具有类型为 C̄ 的字段 f̄、一个构造器 K 和一组方法 M̄。由 C 声明的实例变量将添加到由 D 及其超类声明的变量中，并且应具有与这些变量不同的名称。另一方面，C 的方法可以重写 D 中已存在的同名方法，也可以添加特定于 C 的新功能。

构造器声明 C(C g, g, F f) {super(g); this.f=f;} 展示了如何初始化 C 的实例的字段。其形式完全由 C 及其超类的实例变量声明确定：它必须采用与实例变量数量完全相同的参数，并且其主体必须包含对超类构造器的调用以从参数初始化其字段，然后是将参数 f 赋值给由 C 声明的同名新字段。（这些约束由图 19-4 中类的类型规则强制执行。）在完整的 Java 中，子类构造器必须包含对其超类构造器的调用（当超类构造器采用参数时）；这就是此处构造器主体调用 super 以初始化超类实例变量的原因。如果我们不关心使 FJ 成为 Java 的字面子集，我们可以省略对 super 的调用，并让每个构造器直接初始化所有实例变量。

方法声明 m(C g) {return t;} 引入一个名为 m、结果类型为 D、参数为类型 C 的 g 的方法。方法主体是单条语句 return t。变量 g 在 t 中绑定。特殊变量 this 也被视为在 t 中绑定。

类表 CT 也被视为在 t 中绑定。

程序是类表和项的一对 (CT, t)。为了简化后面的记法，我们始终假设一个固定的类表 CT。

每个类都有一个超类，通过 extends 声明。这引发了一个问题：Object 类的超类是什么？处理此问题有多种方法；最简单的一种（我们在此采用）是将 Object 作为一个特殊的类名，其定义不出现在类表中。在类表中查找字段的辅助函数针对 Object 配备了一个特例，返回空字段序列，表示为 •。还假设 Object 没有方法。⁴

通过查看类表，我们可以读取类之间的子类型关系。当 C 是 D 的子类型时，我们写作 C <: D——即，子类型是 CT 中 extends 子句给出的直接子类关系的自反传递闭包。它在图 19-1 中正式定义。

假设给定的类表满足一些健全性条件：
- (1) 对于每个 C ∈ dom(CT)，CT(C) = class C ...；
- (2) Object ∉ dom(CT)；
- (3) 对于 CT 中出现的每个类名 C（Object 除外），C ∈ dom(CT)；
- (4) CT 诱导的子类型关系中没有循环——即，<: 关系是反对称的。




### 辅助定义

```
Field lookup                              Method body lookup
fields(C) = C̄ T̄                           mbody(m, C) = (x̄, t)
fields(Object) = •
CT(C) = class C extends D (C̄ T̄; K M̄)      CT(C) = class C extends D (C̄ T̄; K M̄)
fields(D) = D̄ ḡ                           B m (B̄ x̄) { return t; } ∈ M̄
------------------------------------------  ------------------------------------------
fields(C) = D̄ ḡ, C̄ T̄                      mbody(m, C) = (x̄, t)

Method type lookup
mtype(m, C) = C̄--C
CT(C) = class C extends D (C̄ T̄; K M̄)
B m (B̄ x̄) { return t; } ∈ M̄
------------------------------------------
mtype(m, C) = B̄--B

CT(C) = class C extends D (C̄ T̄; K M̄)
m is not defined in M̄
------------------------------------------
mtype(m, C) = mtype(m, D)

CT(C) = class C extends D (C̄ T̄; K M̄)
m is not defined in M̄
------------------------------------------
mbody(m, C) = mbody(m, D)

Valid method overriding
override(m, D, C<--C0)
mtype(m, D) = D̄--D0 implies C̄ = D̄ and C0 = D0
------------------------------------------------
override(m, D, C<--C0)
```

图 19-2：羽量级 Java（辅助定义）

请注意，类表中定义的类型允许是递归的，也就是说，类 A 的定义可以在其方法和实例变量的类型中使用名称 A。类定义之间的互递归也是允许的。

19.4.1 练习 [*]：类比我们带子类型化的 lambda 演算中的 S-TOP 规则，人们可能会期望看到一条声明 Object 是每个类的超类型的规则。为什么我们在这里不需要它？

对于类型化和求值规则，我们需要一些辅助定义；这些定义在图 19-2 中给出。类 C 的字段，写作 fields(C)，是一个序列 C̄ T̄，它将类 C 及其所有超类中声明的每个字段的类与其名称配对。类 C 中方法 m 的类型，写作 mtype(m, C)，是一对，写作 B̄--B，由参数类型序列 B̄ 和单个结果类型 B 组成。同样，类 C 中方法 m 的方法体，写作 mbody(m, C)，是一对，写作 (x̄, t)，由参数序列 x̄ 和一项 t 组成。谓词 override(m, D, C<--C0) 判断具有参数类型 C̄ 和结果类型 C0 的方法 m 是否可以定义在 D 的子类中。在重写的情况下，如果超类中声明了同名方法，则它必须具有相同的类型。

### 求值

```
Evaluation
t -> t'
fields(C) = C f
(new C(v)).f_i -> v_i (E-PROJNEW)
mbody(m, C) = (x, t0)
(new C(v)).m(v) -> [x -> v, this -> new C(v)] t0 (E-INVKNEW)
C <: D
(D) new C(v) -> new C(v) (E-CASTNEW)
t0 -> t0'
t0.f -> t0'.f (E-FIELD)
t0 -> t0'
t0.m(t) -> t0'.m(t) (E-INVK-RECV)
t_i -> t_i'
v0.m(v, t_i, t) -> v0.m(v, t_i', t) (E-INVK-ARG)
t_i -> t_i'
new C(v, t_i, t) -> new C(v, t_i', t) (E-NEW-ARG)
t0 -> t0'
(C) t0 -> (C) t0' (E-CAST)
```

图 19-3：羽量级 Java（求值）

我们使用标准的按值调用运行语义（图 19-3）。三条计算规则——字段访问、方法调用和强制类型转换——已在 §19.2 中解释。其余规则形式化了按值调用策略。求值器正常终止可能产生的值是形式为 new C(v) 的完全求值的对象创建项。

请注意，强制类型转换操作的运行时行为是测试被转换对象的实际类型是否是强制类型转换中声明的类型的子类型。如果是，则丢弃强制类型转换操作，结果就是对象本身。这与 Java 的语义完全对应：运行时强制类型转换不会以任何方式改变对象——它要么成功，要么失败并抛出异常。在 FJ 中，失败的强制类型转换不会抛出异常，而只是卡住，因为没有适用的求值规则。

### 类型化

项、方法声明和类声明的类型化规则在图 19-4 中给出。环境 Γ 是从变量到类型的有限映射，写作 Γ:C。项的类型化语句形式为 Γ |- t : C，

### 项类型化

\(\Gamma \vdash t : C\)

\(x : C \in \Gamma\)
---------------- (T-VAR)
\(\Gamma \vdash x : C\)

\(\Gamma \vdash t_0 : C_0 \quad fields(C_0) = \overline{C} \overline{f}\)
------------------------------------------- (T-FIELD)
\(\Gamma \vdash t_0 . f_i : C_i\)

\(\Gamma \vdash t_0 : C_0\)
\(mtype(m, C_0) = \overline{D} \rightarrow C\)
\(\Gamma \vdash \overline{t} : \overline{E} \quad \overline{E} <: \overline{D}\)
--------------------------------------------- (T-INVK)
\(\Gamma \vdash t_0 . m(\overline{t}) : C\)

\(fields(C) = \overline{D} \overline{f}\)
\(\Gamma \vdash \overline{t} : \overline{C} \quad \overline{C} <: \overline{D}\)
------------------------------------ (T-NEW)
\(\Gamma \vdash new C(\overline{e}) : C\)

\(\Gamma \vdash t_0 : D \quad D <: C\)
--------------------------- (T-UCAST)
\(\Gamma \vdash (C) t_0 : C\)

\(\Gamma \vdash t_0 : D \quad C <: D \quad C \neq D\)
------------------------------------ (T-DCAST)
\(\Gamma \vdash (C) t_0 : C\)

\(\Gamma \vdash t_0 : D \quad C \nleq D \quad D \nleq C\)
stupid warning
------------------------------------ (T-SCAST)
\(\Gamma \vdash (C) t_0 : C\)

### 方法类型化

M OK in C

\(\overline{x} : \overline{C}, this : C \vdash t_0 : E_0 \quad E_0 <: C_0\)
\(CT(C) = class C extends D \{ ... \}\)
\(override(m, D, \overline{C} \rightarrow C_0)\)
--------------------------------------------------
\(C_0 m (\overline{C} \overline{x}) \{ return t_0; \} OK in C\)

### 类类型化

C OK

\(K = C(\overline{D} \overline{g}, \overline{C} \overline{f})\)
\(\{super(\overline{g}); this.\overline{f} = \overline{f};\}\)
\(fields(D) = \overline{D} \overline{g} \quad M OK in C\)
--------------------------------------------------
\(class C extends D (\overline{C} \overline{f}; \overline{K} \overline{M}) OK\)

图 19-4：羽量级 Java（类型化）

读作“在环境 \(\Gamma\) 中，项 t 具有类型 C。”类型化规则是语法导向的，每种项形式对应一条规则，但强制类型转换有三条规则（下文讨论）。构造函数和方法调用的类型化规则检查每个参数是否具有与相应形式参数声明的类型相匹配的子类型。我们以显而易见的方式缩写序列上的类型化语句，将 \(\Gamma \vdash \overline{t} : \overline{C}\) 写作 \(\Gamma \vdash t_1 : C_1, \dots, \Gamma \vdash t_n : C_n\) 的简写，将 \(\overline{C} <: \overline{D}\) 写作 \(C_1 <: D_1, \dots, C_n <: D_n\) 的简写。

FJ 中的一项小技术创新是引入了“愚蠢”的强制类型转换。类型转换有三条规则：向上转换中，主体是目标的子类；向下转换中，目标是主体的子类；而在愚蠢转换中，目标与主体无关。Java 编译器会拒绝包含愚蠢强制类型转换的项，认为其类型不正确，但如果我们要将类型安全性表述为小步语义的类型保持定理，则必须在 FJ 中允许愚蠢强制类型转换。这是因为一个合理的项可能被归约为

5. 我们遵循完整 Java，为类型化关系选择算法式的表述。有趣的是，在完整 Java 中，这种选择实际上是被迫的。参见练习 19.4.6。

包含一个愚蠢强制类型转换。例如，考虑以下内容，它使用 §19.2 中定义的类 A 和 B：

```
(A)(Object)new B() — (A)new B()
```

我们通过在愚蠢强制类型转换的类型规则中加入假设 stupid warning 来表明愚蠢强制类型转换的特殊性质；FJ 类型化仅在不包含此规则时才对应于合法的 Java 类型化。

方法声明的类型化语句形式为 M OK in C，读作“如果方法声明 M 出现在类 C 中，则它是格式正确的。”它在方法体上使用项类型化关系，其中自由变量是带有声明类型的方法参数，加上特殊变量 this，其类型为 C。

类声明的类型化语句形式为 CL OK，读作“类声明 CL 是格式正确的。”它检查构造函数是否将 super 应用于超类的字段并初始化此类中声明的字段，以及类中的每个方法声明是否正确。

项的类型可能取决于它调用的任何方法的类型，而方法的类型取决于一项（其方法体）的类型，因此我们有必要检查这里是否存在定义不清的循环。事实上不存在：循环被打破，因为每个方法的类型都显式声明了。可以在类表中的所有类都被检查之前加载类表并用其进行类型检查，只要每个类最终都被检查即可。

- 19.4.2 练习 [**]：FJ 中的许多设计决策都源于使其成为 Java 子集的愿望，也就是说，每个类型正确或不正确的 FJ 程序作为 Java 程序也是类型正确或不正确的，并且类型正确的程序行为相同。假设此要求被删除——也就是说，假设我们只想要一个类似 Java 的核心演算。你将如何修改 FJ 的设计以使其更简单或更优雅？

- 19.4.3 练习（推荐，*** +-）：将新值赋给对象字段的操作从 FJ 中省略，以简化其表述，但可以添加该操作而不会大大改变演算的基本特征。请执行此操作，以第 13 章中引用的处理方式为模型。

- 19.4.4 练习 [*** +-]: 扩展 FJ，添加 Java 的 raise 和 try 形式的类似物，以第 14 章中异常的处理方式为模型。

- 19.4.5 练习 [** +-]: FJ 与完整 Java 类似，以算法形式呈现类型化关系。没有子类型化规则；相反，其他几条规则在其前提中包含子类型化检查。该系统能否以更声明式的风格重新表述，丢弃大部分或所有这些前提，转而采用单一的子类型化规则？





#### 19.4.6 练习 [***]: Full Java 同时提供类和接口，它们指定方法的类型，但不指定其实现。接口很有用，因为它们允许更丰富的、非树状结构的子类型关系：每个类只有一个超类（从中继承实例变量和方法体），但还可以实现任意数量的接口。

Java 中存在接口实际上迫使选择一种算法式的类型关系表述，它为每个可类型化的项赋予唯一的（最小）类型。原因在于条件表达式（在 Java 中写作 t₁ ? t₂ : t₃）与接口之间的交互作用。

- 1. 展示如何以 Java 的风格为 FJ 添加接口。
- 2. 展示，在存在接口的情况下，子类型关系不一定在连接下封闭。（回顾 §16.3 中，连接的存在在条件表达式的最小类型属性中起到了关键作用。）
- 3. Java 对条件表达式的类型规则是什么？它合理吗？

#### 19.4.7 练习 [***]: FJ 包含 Java 的 this 关键字，但省略了 super。展示如何添加它。

### 19.5 属性

我们可以为 FJ 证明一个标准的类型保持定理。

#### 19.5.1 定理 [类型保持]: 如果 Γ ⊢ t : C 且 t → t'，则存在某个 C' <: C，使得 Γ ⊢ t' : C'。

证明：练习 [***]。

我们还可以展示标准进展定理的一个变体：如果一个程序类型正确，那么它卡住的唯一方式是到达一个无法执行向下转型的点。我们使用求值上下文机制来在后一种情况下识别发生的向下转型。

### 19.5.2 引理: 假设 t 是一个类型正确的项。

- 1. 如果 t = new C0(T).f，则 fields(C0) = C T̄ 且 f ∈ T̄。
- 2. 如果 t = new C0(T).m(S̄)，则 mbody(m, C0) = (X̄, t0) 且 |X̄| = |S̄|。

证明：直接。

### 19.5.3 定义: FJ 的求值上下文集定义如下：

| 形式 | 描述 |
|------|------|
| [ ] | 空洞 |
| E . f | 字段访问 |
| E . m(T) | 方法调用（接收者） |
| v . m(v, E, T) | 方法调用（参数） |
| new C(v, E, T) | 对象创建 |
| (C) E | 转型 |

每个求值上下文是某个内部某处带有空洞（写作 [ ]）的项。我们写 E[t] 表示将 E 中的空洞替换为 t 后得到的普通项。

求值上下文捕捉了“下一个要归约的子项”的概念，其含义是，如果 t → t'，则我们可以将 t 和 t' 表示为 t = E[r] 和 t' = E[r']，其中 E、r 和 r' 是唯一的，且 r → r' 由计算规则 E-PROJNEW、E-INVKNEW 或 E-CASTNEW 之一给出。

### 19.5.4 定理 [进展]: 假设 t 是一个闭合的、类型正确的范式。那么要么 (1) t 是一个值，要么 (2) 对于某个求值上下文 E，我们可以将 t 表示为 E[(C)(new D(v))]，其中 D <: C。

证明：对类型推导进行直接归纳。

进展属性可以稍微加强一点：如果 t 只包含向上转型，那么它不会卡住，而且如果原始程序只包含向上转型，那么求值永远不会产生不是向上转型的转型。但是，一般来说，我们希望使用转型来降低对象的静态类型，因此我们必须接受转型在运行时可能失败的可能性。在 Full Java 中，当然，转型失败不会停止整个程序：它会生成一个可以被周围异常处理器捕获的异常。

### 19.5.5 练习 [*** -]: 从某个 λ-演算类型检查器出发，构建轻量级 Java 的类型检查器和解释器。

### 19.5.6 练习 [**** -]: 原始 FJ 论文（Igarashi, Pierce, and Wadler, 1999）也以 GJ 的风格形式化了多态类型。扩展练习 19.5.5 中的类型检查器和解释器以包含这些功能。（在尝试此练习之前，您需要阅读第 23、25、26 和 28 章。）

### 19.6 编码与原始对象

我们已经看到两种关于简单面向对象语言语义和类型的对照方法。在第 18 章中，我们使用带有记录、引用和子类型的简单类型化 λ-演算的特性组合来编码对象、类和继承。在本章中，我们对一种简单语言给出了直接描述，其中对象和类是原始机制。

每种方法都有其用途。研究对象编码揭示了封装和重用的基本机制，并允许我们将它们与其他具有相关目标的机制进行比较。这些编码还有助于理解编译器将对象翻译成更低级语言的方式，以及理解对象与其他语言特性之间的交互作用。另一方面，将对象视为原始机制，使我们能够直接讨论其操作语义和类型行为；这种表述方式是高级语言设计和文档的更好工具。

当然，归根结底，我们希望同时拥有这两种观点——一种高级语言，包含对象、类等的原始特性，并有其自身的类型规则和操作语义，再加上从该语言到仅具有记录和函数（或者，甚至是仅具有寄存器、指针和指令序列的更低级语言）的某个更低级语言的翻译，最后是证明该翻译是高级语言的正确实现，其含义是翻译保持高级语言的求值和类型属性。这个练习的许多变体已经完成——对于 FJ 本身由 League, Trifonov, and Shao (2001) 完成，对于其他面向对象核心演算由 Hofmann and Pierce (1995b)、Bruce (1994, 2002)、Abadi, Cardelli, and Viswanathan (1996) 等人完成。

### 19.7 注释

本章改编自 Igarashi, Pierce, and Wadler (1999) 的原始 FJ 文章。表述上的主要区别在于，我们采用了按值调用的操作语义，以与本书其余部分保持一致，而原始文章使用了非确定性 β-归约关系。

已经有几个针对 Java 子集的类型安全证明。最早的是 Drossopoulou, Eisenbach, and Khurshid (1999)，他们使用一种后来由 Syme (1997) 机械检查的技术，证明了顺序 Java 的一个相当大的子集的安全性。与 FJ 类似，他们使用小步操作语义，但通过完全省略转型来避免“愚蠢转型”的微妙之处。Nipkow and Oheimb (1998) 给出了一个稍大一些的核心语言的机械检查安全证明。他们的语言确实包含转型，但使用“大步”操作语式来表述，从而绕过了愚蠢转型问题。Flatt, Krishnamurthi, and Felleisen (1998a, 1998b) 使用小步语义，并形式化了一个同时包含赋值和转型的语言，将愚蠢转型视同 FJ 处理。他们的系统比 FJ 稍大（语法、类型和操作语义规则可能占用三倍的空间），其安全证明虽然相应更长，但复杂度相似。

在这三项研究中，Flatt, Krishnamurthi, and Felleisen 的研究在一个重要意义上最接近 FJ：这里的目标，与这里一样，是选择一个尽可能小的核心演算，仅捕获与某个特定任务相关的 Java 特性。在他们的情况中，任务是分析带有 Common Lisp 风格 mixins 的 Java 扩展。另一方面，上述其他两个系统的目标是尽可能包含更大的 Java 子集，因为它们的主要兴趣是证明 Java 本身的安全性。

关于面向对象语言基础的文献包含许多关于形式化基于类的面向对象语言的论文，要么将类作为原始机制（例如，Wand, 1989a, Bruce, 1994, Bono, Patel, Shmatikov, and Mitchell, 1999b, Bono, Patel, and Shmatikov, 1999a），要么将类翻译成更低级的机制（例如，Fisher and Mitchell, 1998, Bono and Fisher, 1998, Abadi and Cardelli, 1996, Pierce and Turner, 1994）。

相关工作的另一条线索考虑了面向对象语言的模型，其中类被某种形式的方法覆盖或委托所取代（Ungar and Smith, 1987），单个对象可以从其他对象继承行为。由此产生的演算通常比基于类的语言的演算要简单一些，因为它们处理的一组概念较小。其中最完善、最著名的是 Abadi 和 Cardelli 的对象演算（1996）。另一个流行的演算由 Fisher, Honsell, and Mitchell (1994) 开发。

对对象、类和继承的一种相当不同的方法，称为多方法，已由 Castagna, Ghelli, and Longo (1995) 形式化。第 226 页的脚注提供了额外的引用。

> 每种大型语言内部都有一种小型语言在努力挣脱出来...
> —Igarashi, Pierce, and Wadler (1999)
> 每个大型程序内部都有一个小型程序在努力挣脱出来...
> —Tony Hoare, Efficient Production of Large Programs (1970)
> 我胖，但我里面很瘦。
> 你是否曾想过，每个胖子里面都有一个瘦子？
> —George Orwell, Coming Up For Air (1939)





## 第四部分

### 递归类型

## 20 递归类型

我们在 §11.12 中看到如何将一个简单的类型系统扩展为包含类型构造器 List(T)，其元素为类型 T 的列表。列表只是一大类常见结构的一个例子——这类结构还包括队列、二叉树、标记树、抽象语法树等——它们可以增长到任意大小，但具有简单、规则的结构。例如，List(Nat) 的元素要么是 nil，要么是一个数字和另一个 List(Nat) 的对（即“cons 单元”）。显然，将这些结构中的每一个都作为单独的原语言特性提供是没有意义的。相反，我们需要一种一般机制，以便根据需要从更简单的元素中定义它们。这种机制称为递归类型。

再考虑一下数字列表的类型。¹ 我们可以使用 §11.10 和 §11.7 中定义的变体类型和元组类型来表示列表要么是 nil 要么是一对的事实：

```
NatList = <nil:Unit, cons:{...,...,...}>;
```

nil 承载的数据值是平凡的，因为 nil 标签本身已经告诉我们关于空列表需要知道的一切。另一方面，cons 标签承载的值是一个由一个数字和另一个列表组成的对。这个对的第一个组件类型为 Nat，

```
NatList = <nil:Unit, cons:{Nat, ...}>;
```

而第二个组件是一个数字列表——即我们正在定义的类型 NatList 本身的一个元素：

```
NatList = <nil:Unit, cons:{Nat,NatList}>;
```

本章研究的系统是带有递归类型的简单类型演算。示例使用了前面章节中的各种特性；这些示例的关联检查器为 fullrecirec。对于 §20.2，关联检查器为 fullisorec。

1. 在本章余下部分，我们忽略如何为元素类型为任意类型 T 的列表给出单一、通用定义的问题。为了处理这个问题，我们还需要类型运算符机制，这将在第 29 章中介绍。

这个方程不仅仅是一个简单的定义——也就是说，我们并不是为一个我们已经理解其含义的短语赋予一个新名称——因为右侧提到了我们正在定义的那个名称本身。相反，我们可以将其视为一个无限树的规范：

![](img/98337557cb307c5c7d8819675d41a501_291_0.png)

指定此无限树类型的递归方程与第 52 页上指定递归阶乘函数的方程类似。这里，如同那里一样，将此方程变成一个正式定义是很方便的，方法是将“循环”移到 = 的右侧²。我们通过为类型引入一个显式递归算子 \(\mu\) 来做到这一点：

```
NatList = \mu X. <nil:Unit, cons:{Nat,X}>;
```

直观地讲，这个定义读作：“令 NatList 为满足方程 X = <nil:Unit, cons:{Nat,X}> 的无限类型。”

我们将在 §20.2 中看到，实际上有两种略有不同的形式化递归类型的方法——所谓的等递归和等度递归表示——它们在程序员被期望以类型注解的形式提供给类型检查器的帮助量上有所不同。在下一节的编程示例中，我们使用较轻量的等递归表示。

### 20.1 示例

### 列表

首先，让我们完成上面开始的数字列表示例。为了对列表进行编程，我们需要一个常量 nil、一个用于向现有列表前端添加元素的构造器 cons、一个接受列表并返回布尔值的 isnil 操作，以及用于提取非空列表头部和尾部的析构器 hd 和 tl。我们在图 11-13 中将所有这些定义为内置操作；我们在这里的任务是从更简单的部分构建它们。

nil 和 cons 的定义直接遵循 NatList 作为二元变体类型的定义。

```
nil = <nil:unit> as NatList;
```

+   > nil : NatList

```
cons = \n:Nat. \l:NatList. <cons={n,l}> as NatList;
```

+   > cons : Nat -> NatList -> NatList

（回顾 §11.10，形式为 <l=t> as T 的表达式用于引入变体类型的值：值 t 被标记为标签 l 并“注入”到变体类型 T 中。另请注意，此处的类型检查器会自动“展开”递归类型 NatList 到变体类型 <nil:Unit, cons:{Nat,NatList}>）

列表上的其余基本操作涉及测试其结构并提取适当的部分。它们都是通过 case 实现的。

```
isnil = \l:NatList. case l of
    <nil> => true
    | <cons> => false;
```

+   > isnil : NatList -> Bool

```
hd = \l:NatList. case l of <nil=u> => 0 | <cons=p> => p.1;
```

+   > hd : NatList -> Nat

```
tl = \l:NatList. case l of <nil=u> => nil | <cons=p> => p.2;
```

+   > tl : NatList -> NatList

我们任意决定将空列表的 hd 定义为 0，将空列表的 tl 定义为空列表。我们也可以在这些情况下抛出异常。

我们可以一起使用所有这些定义来编写一个递归函数，对列表的元素求和：

```
sumlist = fix (\s:NatList->Nat. \l:NatList.
    if isnil l then 0 else plus (hd l) (s (tl l)));
```

+   > sumlist : NatList -> Nat

```
mylist = cons 2 (cons 3 (cons 5 nil));
sumlist mylist;
▸ 10 : Nat
```

注意，尽管 NatList 本身是一个无限长的类型表达式，但它的所有元素都是有限列表（因为没有办法使用配对和标记原语或按值调用的 fix 来构建无限大的结构）。

### 20.1.1 练习 [*]:

带标签二叉树的一种表示定义树为要么是叶子（无标签），要么是带数值标签和两个子树的内部节点。定义类型 NatTree 和适合构造、析构和测试树的操作。编写一个函数，对树进行深度优先遍历并返回找到的标签列表。使用 full-equirec 检查器测试你的代码。□

### 饥饿函数

另一个说明递归类型稍微棘手用法的示例是“饥饿函数”类型，它可以接受任意数量的数值参数，并始终返回一个新的、渴望更多参数的函数：

```
Hungry = μA. Nat→A;
```

该类型的元素可以使用 fix 算子定义：

```
f = fix (λf: Nat→Hungry. λn:Nat. f);
▸ f : Hungry
f 0 1 2 3 4 5;
▸ <fun> : Hungry
```

### 流

上面 Hungry 类型的一个更有用的变体是流类型 Stream，即可以消费任意数量的单位值的函数，每次返回一个数字和一个新流的对。

```
Stream = μA. Unit→{Nat,A};
```

我们可以为流定义两个“析构器”；如果 s 是一个流，那么 hd s 是当我们向它传递 unit 时它返回的第一个数字。

```
hd = \s:Stream. (s unit).1;
▶ hd : Stream -> Nat
```

同样，tl 是当我们向 s 传递 unit 时获得的新流。

```
tl = \s:Stream. (s unit).2;
▶ tl : Stream -> Stream
```

要构造一个流，我们像上面一样使用 fix：

```
upfrom0 = fix (\f: Nat->Stream. \n:Nat. \_:Unit. {n,f (succ n)} ) 0;
▶ upfrom0 : Stream
```

```
hd upfrom0;
▶ 0 : Nat
```

```
hd (tl (tl (tl upfrom0)));
▶ 3 : Nat
```

### 20.1.2 练习 [推荐, **]:

定义一个产生斐波那契数列连续元素（1, 1, 2, 3, 5, 8, 13, ...）的流。

流可以进一步推广为简单形式的进程——接受一个数字并返回一个数字和一个新进程的函数。

```
Process = μA. Nat -> {Nat,A};
```

例如，这是一个在每一步返回迄今所给所有数字之和的进程。

```
p = fix (\f: Nat->Process. \Acc:Nat. \n:Nat.
     let newacc = plus acc n in
     {newacc, f newacc}) 0;
▶ p : Process
```

就像我们对流所做的那样，我们可以定义辅助函数来与进程交互：

```
curr = \s:Process. (s 0).1;
▶ curr : Process -> Nat
```

```
send = \n:Nat. \s:Process. (s n).2;
▶ send : Nat -> Process -> Process
```

如果我们向进程 p 发送数字 5、3 和 20，它对最后一次交互的响应返回的数字是 28。

```
curr (send 20 (send 3 (send 5 p)));
▶ 28 : Nat





## 对象

对上一示例稍作重排，就得到了与数据交互的另一种常见惯用法：对象。例如，下面是计数器对象的类型，它用于跟踪一个数字，并允许我们查询或递增它：

```
Counter = μC. {get:Nat, inc:Unit→C};
```

请注意，此处对对象的处理是纯函数式的（如第 19 章所示，与第 18 章不同）：向计数器对象发送 inc 消息不会导致该对象在内部改变其状态；相反，该操作返回一个具有递增内部状态的新计数器对象。此处使用递归类型使我们能够指定返回的对象与原对象具有完全相同的类型。

这些对象与上面讨论的进程之间的唯一区别在于，对象是递归定义的记录（包含一个函数），而进程是递归定义的函数（返回一个元组）。这种观点的转变之所以有用，是因为我们可以扩展记录以包含多个函数——例如，一个递减操作。

```
Counter = μC. {get:Nat, inc:Unit→C, dec:Unit→C};
```

要创建一个计数器对象，我们使用不动点组合子，如同上面所做。

```
c = let create = fix (λf: {x:Nat}→Counter. λs: {x:Nat}. {get = s.x, inc = λ_:Unit. f {x=succ(s.x)}, dec = λ_:Unit. f {x=pred(s.x)} }) in create {x=0};
```

+   ► c : Counter

要调用 c 的一个操作，我们只需投影出相应的字段：

```
c1 = c.inc unit; c2 = c1.inc unit; c2.get;
```

+   ► 2 : Nat

### 20.1.3 练习 [**]*: 扩展上面的 Counter 类型和计数器 c，以包含备份和重置操作（如我们在 §18.7 中所做）：调用备份会导致计数器将其当前值存储在单独的内部寄存器中；调用重置会导致计数器的值被重置为该寄存器中的值。□

## 来自递归类型的递归值

递归类型的一个更令人惊讶的用途——并且清楚地揭示了其表达能力——是不动点组合子的良好类型实现。对于任何类型 T，我们可以定义 T 上函数的不动点构造子，如下所示。

```
fix_T = \Lambda f:T→T. (\lambda x:(\mu A.A→T). f (x x)) (\lambda x:(\mu A.A→T). f (x x));
```

+   fix_T : (T → T) → T

请注意，如果我们擦除类型，这个术语正是我们在第 65 页看到的无类型不动点组合子。

这里的关键技巧是使用递归类型来对子表达式 x x 的两个出现进行类型化。如我们在练习 9.3.2 中观察到的，对这个术语进行类型化要求 x 具有箭头类型，其域是 x 本身的类型。显然，没有具有此属性的有限类型，但无限类型 μA.A→T 完美地完成了工作。

这个示例的一个推论是，递归类型的存在打破了强归范属性：我们可以使用 fix_T 组合子编写一个良好类型的术语，其求值（当应用于 unit 时）将发散。

```
diverge_T = \Lambda_:unit. fix_T (\lambda x:T. x);
```

+   diverge_T : Unit → T

此外，由于我们可以为每种类型获得这样的术语，因此该系统中的每种类型都有人项，这与 λ_.. 不同。

## 无类型 λ-演算，续

递归类型的最佳说明或许在于，我们可以以良好类型的方式将整个无类型 λ-演算嵌入到具有递归类型的静态类型语言中。令 D 为以下类型：

```
D = \mu X.X→X;
```

定义一个“注入函数” Iam，将从 D 到 D 的函数映射为 D 的元素，如下所示：

3. 这一事实使得具有递归类型的系统作为逻辑毫无用处：如果我们按照 Curry-Howard 对应关系（见 §9.4）将类型解释为逻辑命题，并将“类型 T 有人项”读作“命题 T 可证明”，那么每种类型都有人项的事实意味着逻辑中的每个命题都是可证明的——也就是说，逻辑是不一致的。

4. 熟悉表示语义的读者会观察到 D 的定义正是纯 λ-演算语义模型中使用的通用域的定义属性。

```
lam = \f:D->D. f as D;
```

+   > lam : D

要将 D 的一个元素应用于另一个元素，我们只需展开第一个元素的类型，得到一个函数，并将其应用于第二个元素：

```
ap = \f:D. \a:D. f a;
```

+   > ap : D

现在，假设 M 是一个仅涉及变量、抽象和应用的闭 λ-项。那么我们可以以统一的方式构造一个表示 M 的 D 元素，写作 M*，如下所示：

```
x*       = x
(\X.M)*  = \lam (\X:D. M*)
(M N)*   = ap M* N*
```

例如，下面是表示为 D 元素的无类型不动点组合子：

```
fixD = \lam (\af:D.
  ap (\lam (\ax:D. ap f (ap x x)))
  (\lam (\ax:D. ap f (ap x x))));
```

+   > fixD : D

对纯 λ-演算的这种嵌入可以扩展以包含数字等特性。我们将 D 的定义更改为一个变体类型，带有一个数字标签和一个函数标签：

```
D = \mu X. <nat:Nat, fn:X->X>;
```

也就是说，D 的一个元素要么是一个数字，要么是一个从 D 到 D 的函数，分别标记为 nat 或 fn。lam 构造子的实现基本与之前相同：

```
lam = \f:D->D. <fn=f> as D;
```

+   > lam : (D->D) -> D

然而，ap 的实现以一种有趣的方式不同：

```
ap = \f:D. \a:D.
  case f of
    <nat=n> => diverge_D unit
  | <fn=f> => f a;
```

+   ▶ ap : D → D → D

在将 f 应用于 a 之前，我们需要通过 case 从 f 中提取一个函数。这迫使我们指定当 f *不是* 函数时应用的行为。（在此示例中，我们只是发散；也可以引发异常。）请注意，此处的标签检查与动态类型语言（如 Scheme）实现中的运行时标签检查非常相似。从这个意义上说，可以认为类型化计算“包含”了无类型或动态类型计算。

类似的标签检查对于定义 D 元素上的后继函数也是必需的。

```
suc = \f:D. case f of
    <nat=n> => (<nat=suc n> as D)
    | <fn=f> => diverge_D unit;
```

+   ▶ suc : D → D

将 0 注入 D 是平凡的：

```
zro = <nat=0> as D;
```

+   ▶ zro : D

### 20.1.4 练习 [*]: 用布尔值和条件扩展此编码，并将 if false then 1 else 0 和 if false then 1 else false 编码为 D 的元素。当我们对这些术语求值时会发生什么？

### 20.1.5 练习 [Recommended, **]: 扩展数据类型 D 以包含记录

```
D = μX. <nat:Nat, fn:X→X, rcd:Nat→X>;
```

并实现记录构造和字段投影。为简单起见，使用自然数作为字段标签——即，记录表示为从自然数到 D 元素的函数。使用 fullequirec 检查器测试你的扩展。

### 20.2 形式化

在类型系统文献中，有两种基本的递归类型方法。它们之间的本质差异体现在对一个简单问题的回答上：类型 μX.T 及其一步展开之间是什么关系？例如，NatList 和 <nil:Unit,cons:{Nat,NatList}> 之间是什么关系？

```
t ::= ...
  fold [T] t
  unfold [T] t
terms: folding unfolding

t1 -> t1'
-----------------------
fold [T] t1 -> fold [T] t1'   (E-Fld)

t1 -> t1'
-----------------------
unfold [T] t1 -> unfold [T] t1'   (E-Unfld)

v ::= ...
  fold [T] v
values: folding

T ::= ...
  X
  mu X. T
types: type variable recursive type

New evaluation rules
t -> t'
-----------------------
unfold [S] (fold [T] v1) -> v1   (E-UnfldFld)

New typing rules
Gamma |- t : T
-----------------------
U = mu X.T   Gamma |- t1 : [X -> U]T1
--------------------------------------- (T-Fld)
Gamma |- fold [T] t1 : [X -> U]T1

U = mu X.T1   Gamma |- t : U
--------------------------------------- (T-Unfld)
Gamma |- unfold [U] t1 : [X -> U]T1
```

图 20-1: 等递归类型 ($\lambda\mu$)

- 1. 等递归方法将这两个类型表达式视为定义上相等——在所有上下文中可互换——因为它们代表同一棵无限树。类型检查器的责任是确保一种类型的术语可以作为另一种类型函数的参数等。

等递归处理的好处在于，允许类型表达式为无限是对我们已经理解的系统的声明式表示的唯一改变。只要不依赖于对类型表达式的归纳（这自然不再适用），现有的定义、安全性定理和证明保持不变。

当然，实现等递归类型需要一些工作，因为类型检查算法不能直接处理无限结构。如何实现这一点是第 21 章的主题。

- 2. 另一方面，等递归方法将递归类型及其展开视为不同，但同构。

正式地，递归类型 $\mu X.T$ 的展开是通过取体 T 并将所有 X 的出现替换为整个递归

5. 从 $\mu$-类型到其无限树展开的映射在 §21.8 中精确定义。

6. 严格来说，我们应该说正则——见 §21.7。





递归类型——即，使用标准的替换记法，它是 [X -> (mu X.T)]T。例如，类型 NatList，即，

```
mu X.<nil:Unit, cons:{Nat,X}>,

```

展开为

```
<nil:Unit, cons:{Nat, mu X.<nil:Unit, cons:{Nat,X}>>>.

```

在具有同构递归类型的系统中，我们为每个递归类型 mu X.T 引入一对函数

```
unfold[mu X.T] : mu X.T -> [X -> mu X.T]T
fold[mu X.T] : [X -> mu X.T]T -> mu X.T

```

它们通过在两种类型之间双向映射值来“见证同构”：

![](img/98337557cb307c5c7d8819675d41a501_300_0.png)

fold 和 unfold 映射由语言作为原语提供，如图 20.1 所示。它们构成同构这一事实由求值规则 E-UNFLDFLD 捕获，该规则在 fold 遇到相应的 unfold 时将其消除。（求值规则不要求 fold 和 unfold 上的类型注解相同，因为我们需要在运行时调用类型检查器来验证此类约束。然而，在类型正确的程序求值中，每当应用 E-UNFLDFLD 时，这两个类型注解都会相等。）

两种方法在理论研究和编程语言设计中都被广泛使用。等价递归风格可以说更直观，但对类型检查器提出了更高要求，类型检查器必须有效推断 fold 和 unfold 注解应出现的位置。此外，等价递归类型与其他高级类型特性（如有界量化和类型算子）之间的交互可能非常复杂，导致重大的理论困难（例如 Ghelli, 1993；Colazzo 和 Ghelli, 1999），甚至不可判定的类型检查问题（Solomon, 1978）。

同构递归风格在记法上稍微繁重一些，要求在使用递归类型的地方用 fold 和 unfold 指令装饰程序。然而，在实践中，这些注解通常可以通过与其他注解合并来“隐藏”。例如，在 ML 语言家族中，每个数据类型定义都隐式引入一个递归类型。使用构造函数构建该数据类型的值时，隐式包含一个 fold；模式匹配中出现的每个构造函数隐式强制执行一个 unfold。同样，在 Java 中，每个类定义隐式引入一个递归类型，在对象上调用方法涉及一个隐式 unfold。这种机制的巧妙重叠使得同构递归风格在实践中相当可接受。

例如，以下是同构递归形式的 NatList 示例。首先，为 NatList 的展开形式定义一个缩写很方便：

```
NLBody = <nil:Unit, cons:{Nat,NatList}>;
```

现在，nil 通过构建一个类型为 NLBody 的变体，然后将其折叠为 NatList 来定义；cons 类似。

```
nil = fold [NatList] <nil=unit> as NLBody;
cons = λn:Nat. \l:NatList. fold [NatList] <cons={n,l}> as NLBody;
```

相反，isnil、hd 和 tl 操作的定义需要获取一个 NatList 并将其视为变体，以便对其标签进行情况分析。这是通过展开参数 l 来实现的：

```
isnil = \l:NatList.
case unfold [NatList] l of
<nil> => true
| <cons> => false;
hd = \l:NatList.
case unfold [NatList] l of
<nil> => 0
| <cons> => p.1;
tl = \l:NatList.
case unfold [NatList] l of
<nil> => l
| <cons> => p.2;
```

- 20.2.1 练习 [推荐, **]: 用显式的 fold 和 unfold 注解重新表述 §20.1 中的其他一些示例（特别是第 273 页上的 fixT 示例）。使用 fullisorec 检查器对其进行检查。

- 20.2.2 练习 [** -->]: 为同构递归系统的进展定理和保持定理草拟证明。

### 20.3 子类型

本章需要解决的最后一个问题涉及将递归类型与我们迄今所见的简单类型 lambda 演算的另一主要改进——子类型——相结合。例如，假设类型 Even 是 Nat 的子类型，那么类型 \(\mu X.\text{Nat} \dashv (\text{Even} \times X)\) 和 \(\mu X.\text{Even} \dashv (\text{Nat} \times X)\) 之间应该是什么关系？

思考此类问题的最简单方法是将它们视为“在极限情况下”——即，使用递归类型的等价递归处理。在本示例中，同时属于这两种类型的元素可以被视为简单的反应进程（参见第 271 页）：给定一个数字，它们可以返回另一个数字加上一个准备好接收数字的新进程，以此类推。属于第一种类型的进程始终产生偶数，并且能够接受任意数字。属于第二种类型的进程产生任意数字，但始终期望被给予偶数。对于第一种类型，函数必须接受的参数和可能返回的结果的约束都更为严格，因此直觉上我们期望第一种是第二种的子类型。我们可以画一幅图来总结这些计算：

![](img/98337557cb307c5c7d8819675d41a501_302_0.png)

这个直觉论证可以精确化吗？确实可以，正如我们将在第 21 章中看到的那样。

### 20.4 注释

计算机科学中的递归类型至少可以追溯到 Morris (1968)。基本的语法和语义属性（不含子类型）收录于 Cardone 和 Coppo (1991)。无限树和正则树的属性由 Courcelle (1983) 综述。不含子类型的递归类型的基本语法和语义属性由 Huet (1976) 以及 MacQueen、Plotkin 和 Sethi (1986) 的早期论文确立。同构递归系统和等价递归系统之间的关系由 Abadi 和 Fiore (1996) 探讨。关于带子类型的递归类型的更多引用可参见 §21.12。

Morris (1968, pp. 122–124) 首先观察到，递归类型可用于为项构造一个类型正确的 Fix 算子（§20.1）。

递归类型的两种表述自该领域最早的工作以来就已存在，但“同构递归”和“等价递归”这些易于记忆的术语是 Crary、Harper 和 Puri (1999) 最近创造的。

## 21 递归类型的元理论

在第 20 章中，我们看到了递归类型的两种替代表述：等价递归类型，它们在定义上等价于其展开式；以及同构递归类型，其中这种等价由 fold 和 unfold 项显式见证。在本章中，我们将为等价递归类型的类型检查器发展理论基础。（实现同构递归类型相对简单。）我们将处理一个同时包含递归类型和子类型的系统，因为这些在实践中经常结合使用。一个具有等价递归类型但不含子类型的系统只会简单一点，因为我们仍然需要检查递归类型的等价性。

我们在第 20 章中看到，等价递归类型的子类型可以直观地理解为无限类型上的无限子类型推导。我们的任务是使用核归纳的数学框架使这些直觉精确化，并绘制无限树和推导与实际子类型算法操作的有限表示之间的精确联系。

我们在 §21.1 中首先回顾归纳和核归纳定义及其相关证明原理的基本理论。§21.2 和 §21.3 将这一一般理论实例化为子类型的情况，定义了有限类型上的熟悉归纳子类型关系及其对无限类型的核归纳扩展。§21.4 简要偏离以考虑与传递性规则相关的一些问题（正如我们所见，这是子类型系统中臭名昭著的麻烦制造者）。§21.5 推导用于检查归纳和核归纳定义集合成员资格的简单算法；§21.6 考虑更精细的算法。这些算法在 §21.7 中应用于“正则”无限类型的重要特殊情况的子类型。§21.8 引入 μ 类型作为表示无限类型的有限记法，并证明 μ 类型上更复杂（但可有限实现）的子类型关系对应于

本章研究的系统是带子类型（图 15-1）、积（11-5）和等价递归类型的简单类型演算。相应的检查器是 equirec。





无穷类型之间子类型的普通核归纳定义。§21.9 证明了 \(\mu\)-类型的子类型算法的终止性。§21.10 将该算法与 Amadio 和 Cardelli 的另一个算法进行了比较。§21.11 简要讨论了等递归类型。

### 21.1 Induction and Coinduction

假设我们已固定某个全集 \(\mathcal{U}\) 作为归纳和核归纳定义的论域。\(\mathcal{U}\) 表示“世界上所有事物”的集合，归纳或核归纳定义的作用是从 \(\mathcal{U}\) 中选出某个子集。（稍后，我们将把 \(\mathcal{U}\) 选为所有类型对的集合，这样 \(\mathcal{U}\) 的子集就是类型上的关系。就当前讨论而言，任意集合 \(\mathcal{U}\) 即可。）

#### 21.1.1 DEFINITION: A function \(F \in \mathcal{P}(\mathcal{U}) \to \mathcal{P}(\mathcal{U})\) is *monotone* if \(X \subseteq Y\) implies \(F(X) \subseteq F(Y)\). (Recall that \(\mathcal{P}(\mathcal{U})\) is the set of all subsets of \(\mathcal{U}\).) \(\square\)

### 21.1.1 定义：函数 \(F \in \mathcal{P}(\mathcal{U}) \to \mathcal{P}(\mathcal{U})\) 是 *单调* 的，如果 \(X \subseteq Y\) 蕴含 \(F(X) \subseteq F(Y)\)。（回顾，\(\mathcal{P}(\mathcal{U})\) 是 \(\mathcal{U}\) 的所有子集的集合。）\(\square\)

In the following, we assume that \(F\) is some monotone function on \(\mathcal{P}(\mathcal{U})\). We often refer to \(F\) as a *generating function*.

以下内容中，我们假设 \(F\) 是 \(\mathcal{P}(\mathcal{U})\) 上的某个单调函数。我们常将 \(F\) 称为 *生成函数*。

### 21.1.2 DEFINITION: Let \(X\) be a subset of \(\mathcal{U}\).

### 21.1.2 定义：设 \(X\) 是 \(\mathcal{U}\) 的一个子集。

- 1. \(X\) is \(F\)-*closed* if \(F(X) \subseteq X\).
- 2. \(X\) is \(F\)-*consistent* if \(X \subseteq F(X)\).
- 3. \(X\) is a *fixed point* of \(F\) if \(F(X) = X\).

- 1. \(X\) 是 \(F\)-*闭合* 的，如果 \(F(X) \subseteq X\)。
- 2. \(X\) 是 \(F\)-*自洽* 的，如果 \(X \subseteq F(X)\)。
- 3. \(X\) 是 \(F\) 的一个 *不动点*，如果 \(F(X) = X\)。

A useful intuition for these definitions is to think of the elements of \(\mathcal{U}\) as some sort of statements or assertions, and of \(F\) as representing a “justification” relation that, given some set of statements (premises), tells us what new statements (conclusions) follow from them. An \(F\)-closed set, then, is one that cannot be made any bigger by adding elements justified by \(F\)—it already contains all the conclusions that are justified by its members. An \(F\)-consistent set, on the other hand, is one that is “self-justifying:” every assertion in it is justified by other assertions that are also in it. A fixed point of \(F\) is a set that is both closed and consistent: it includes all the justifications required by its members, all the conclusions that follow from its members, and nothing else.

对这些定义的有用直觉是：将 \(\mathcal{U}\) 的元素视为某种陈述或断言，将 \(F\) 视为表示一种“证明”关系，给定一些陈述（前提），它告诉我们从中推导出哪些新陈述（结论）。因此，一个 \(F\)-闭合集是指不能通过添加由 \(F\) 证明的元素而变得更大的集合——它已经包含了其成员所证明的所有结论。另一方面，一个 \(F\)-自洽集是“自证”的：其中的每个断言都由集合中其他断言证明。\(F\) 的一个不动点是既闭合又自洽的集合：它包含其成员所要求的所有证明、其成员所推导出的所有结论，且不包含其他内容。

### 21.1.3 EXAMPLE: Consider the following generating function on the three-element universe \(\mathcal{U} = \{a, b, c\}\):

### 21.1.3 示例：考虑三元宇宙 \(\mathcal{U} = \{a, b, c\}\) 上的以下生成函数：

| \(E_1(\emptyset) = \{c\}\) | \(E_1(\{a, b\}) = \{c\}\) |
|---|---|
| \(E_1(\{a\}) = \{c\}\) | \(E_1(\{a, c\}) = \{b, c\}\) |
| \(E_1(\{b\}) = \{c\}\) | \(E_1(\{b, c\}) = \{a, b, c\}\) |
| \(E_1(\{c\}) = \{b, c\}\) | \(E_1(\{a, b, c\}) = \{a, b, c\}\) |

There is just one E1-closed set—{a, b, c}—and four E1-consistent sets—∅, {c}, {b, c}, {a, b, c}.

只有一个 E1-闭合集——{a, b, c}——和四个 E1-自洽集——∅, {c}, {b, c}, {a, b, c}。

E1 can be represented compactly by a collection of inference rules:

E1 可以由一组推理规则紧凑地表示：

```
  c   c   b   c
  -   -   -   -
  c   b   a   a
```

Each rule states that if all of the elements above the bar are in the input set, then the element below is in the output set. □

每条规则说明：如果横线上方的所有元素都在输入集中，则横线下方的元素在输出集中。□

### 21.1.4 THEOREM [KNASTER-TARSKI (TARSKI, 1955)]:

### 21.1.4 定理 [克纳斯特-塔斯基 (Tarski, 1955)]：

- 1. The intersection of all F-closed sets is the least fixed point of F.
- 2. The union of all F-consistent sets is the greatest fixed point of F. □

- 1. 所有 F-闭合集的交是 F 的最小不动点。
- 2. 所有 F-自洽集的并是 F 的最大不动点。□

Proof: We consider only part (2); the proof of part (1) is symmetric. Let C = {X | X ⊆ F(X)} be the collection of all F-consistent sets, and let P be the union of all these sets. Taking into account the fact that F is monotone and that, for any X ∈ C, we know both that X is F-consistent and that X ∈ P, we obtain X ⊆ F(X) ⊆ F(P). Consequently, P = ∪_{X∈C} X ⊆ F(P), i.e. P is F-consistent. Moreover, by its definition, P is the largest F-consistent set. Using the monotonicity of F again, we obtain F(P) ⊆ F(F(P)). This means, by the definition of C, that F(P) ∈ C. Hence, as for any member of C, we have F(P) ⊆ P, i.e. P is F-closed. Now we have established both that P is the largest F-consistent set and that P is a fixed point of F, so P is the largest fixed point. □

证明：我们只考虑第 (2) 部分；第 (1) 部分的证明是对称的。设 C = {X | X ⊆ F(X)} 为所有 F-自洽集的集合，设 P 为所有这些集合的并。考虑到 F 是单调的，并且对于任何 X ∈ C，我们知道 X 既是 F-自洽的，又属于 P，因此得到 X ⊆ F(X) ⊆ F(P)。故 P = ∪_{X∈C} X ⊆ F(P)，即 P 是 F-自洽的。此外，按其定义，P 是最大的 F-自洽集。再次利用 F 的单调性，得到 F(P) ⊆ F(F(P))。这意味着，按 C 的定义，F(P) ∈ C。因此，如同 C 中的任何成员一样，F(P) ⊆ P，即 P 是 F-闭合的。现在我们已经确立 P 既是最大的 F-自洽集，又是 F 的不动点，所以 P 是最大不动点。□

### 21.1.5 DEFINITION: The least fixed point of F is written μF. The greatest fixed point of F is written νF. □

### 21.1.5 定义：F 的最小不动点写作 μF。F 的最大不动点写作 νF。□

### 21.1.6 EXAMPLE: For the sample generating function E1 shown above, we have μE1 = νE1 = {a, b, c}. □

### 21.1.6 示例：对于上面所示的示例生成函数 E1，有 μE1 = νE1 = {a, b, c}。□

### 21.1.7 EXERCISE [*]: Suppose a generating function E2 on the universe {a, b, c} is defined by the following inference rules:

### 21.1.7 练习 [*]：假设宇宙 {a, b, c} 上的生成函数 E2 由以下推理规则定义：

```
  a   c   a   b
  -   -   -   -
  a   b   c   c
```

Write out the set of pairs in the relation E2 explicitly, as we did for E1 above. List all the E2-closed and E2-consistent sets. What are μE2 and νE2? □

请显式写出关系 E2 中的所有对，如同上面对 E1 所做的那样。列出所有 E2-闭合集和 E2-自洽集。μE2 和 νE2 是什么？□

Note that \(\mu F\) itself is \(F\)-closed (hence, it is the smallest \(F\)-closed set) and that \(\nu F\) is \(F\)-consistent (hence, it is the largest \(F\)-consistent set). This observation gives us a pair of fundamental reasoning tools:

请注意，\(\mu F\) 本身是 \(F\)-闭合的（因此，它是最小的 \(F\)-闭合集），而 \(\nu F\) 是 \(F\)-自洽的（因此，它是最大的 \(F\)-自洽集）。这一观察为我们提供了一对基本的推理工具：

### 21.1.8 COROLLARY [for 21.1.4]:

### 21.1.8 推论 [针对 21.1.4]：

- 1. Principle of induction: If X is F-closed, then \(\mu F \subseteq X\).
- 2. Principle of coinduction: If X is F-consistent, then \(X \subseteq \nu F\).

- 1. 归纳原理：如果 X 是 F-闭合的，则 \(\mu F \subseteq X\)。
- 2. 核归纳原理：如果 X 是 F-自洽的，则 \(X \subseteq \nu F\)。

The intuition behind these principles comes from thinking of the set X as a predicate, represented as its characteristic set—the subset of U for which the predicate is true; showing that property X holds of an element x is the same as showing that x is in the set X. Now, the induction principle says that any property whose characteristic set is closed under F (i.e., the property is preserved by F) is true of all the elements of the inductively defined set \(\mu F\).

这些原理背后的直觉来自将集合 X 视为一个谓词，用其特征集表示——即谓词为真的 U 的子集；证明元素 x 满足属性 X 等同于证明 x 属于集合 X。现在，归纳原理表明：任何其特征集在 F 下闭合（即该属性被 F 保持）的性质，都对归纳定义的集合 \(\mu F\) 的所有元素成立。

The coinduction principle, on the other hand, gives us a method for establishing that an element x is in the coinductively defined set \(\nu F\). To show \(x \in \nu F\), it suffices to find a set X such that \(x \in X\) and X is F-consistent. Although it is a little less familiar than induction, the principle of coinduction is central to many areas of computer science; for example, it is the main proof technique in theories of concurrency based on bisimulation, and it lies at the heart of many model checking algorithms.

另一方面，核归纳原理为我们提供了一种方法，用来确立元素 x 属于核归纳定义的集合 \(\nu F\)。要证明 \(x \in \nu F\)，只需找到一个集合 X，使得 \(x \in X\) 且 X 是 F-自洽的。尽管它不如归纳原理那么熟悉，但核归纳原理在计算机科学的许多领域中都占据核心地位；例如，它是基于双模拟的并发理论中的主要证明技术，也是许多模型检测算法的核心。

The principles of induction and coinduction are used heavily throughout the chapter. We do not write out every inductive argument in terms of generating functions and predicates; instead, in the interest of brevity, we often rely on familiar abbreviations such as structural induction. Coinductive arguments are presented more explicitly.

归纳原理和核归纳原理在本章中被大量使用。我们不会用生成函数和谓词的形式写出每一个归纳论证；相反，为了简洁起见，我们经常依赖于结构归纳等熟悉的缩写。核归纳论证则表述得更加明确。

### 21.1.9 EXERCISE [RECOMMENDED, ***]: Show that the principles of ordinary induction on natural numbers (2.4.1) and lexicographic induction on pairs of numbers (2.4.4) follow from the principle of induction in 21.1.8.

### 21.1.9 练习 [推荐, ***]：证明自然数上的普通归纳（2.4.1）和数对上的字典序归纳（2.4.4）的原理都源于 21.1.8 中的归纳原理。

### 21.2 Finite and Infinite Types

## 21.2 有限类型与无限类型

We are going to instantiate the general definitions of greatest fixed points and the coinductive proof method with the specifics of subtyping. Before we can do this, though, we need to show precisely how to view types as (finite or infinite) trees.

我们将用子类型的具体内容来实例化最大不动点和核归纳证明方法的一般定义。不过，在此之前，我们需要精确地展示如何将类型视为（有限或无限）树。

For brevity, we deal in this chapter with just three type constructors: \(\rightarrow\), \(\times\), and Top. We represent types as (possibly infinite) trees with nodes labeled by

为简洁起见，本章仅处理三个类型构造子：\(\rightarrow\)、\(\times\) 和 Top。我们将类型表示为（可能是无限的）树，其节点标记为

one of the symbols -, \(\times\), or Top. The definition is specialized to our present needs; for a general treatment of infinite labeled trees see Courcelle (1983).

符号 -、\(\times\) 或 Top 之一。该定义是针对我们当前需求特化的；关于无限标记树的一般处理，参见 Courcelle (1983)。

We write \((1, 2)^*\) for the set of sequences of 1s and 2s. Recall that the empty sequence is written \(\bullet\), and \(i^k\) stands for \(k\) copies of \(i\). If \(\pi\) and \(\sigma\) are sequences, then \(\pi, \sigma\) denotes the concatenation of \(\pi\) and \(\sigma\).

我们用 \((1, 2)^*\) 表示 1 和 2 的序列集合。回顾，空序列写作 \(\bullet\)，\(i^k\) 表示 \(k\) 个 \(i\) 的副本。如果 \(\pi\) 和 \(\sigma\) 是序列，则 \(\pi, \sigma\) 表示 \(\pi\) 和 \(\sigma\) 的连接。

#### 21.2.1 DEFINITION: A tree type\(^1\) (or, simply, a *tree*) is a partial function \(T \in \{1, 2\}^* \rightharpoonup \{-, \times, \text{Top}\}\) satisfying the following constraints:

### 21.2.1 定义：树类型\(^1\)（或简称 *树*）是一个偏函数 \(T \in \{1, 2\}^* \rightharpoonup \{-, \times, \text{Top}\}\)，满足以下约束：

- \(T(\bullet)\) is defined;
- If \(T(\sigma, x)\) is defined then \(T(\sigma)\) is defined;
- If \(T(\sigma) = -\) or \(T(\sigma) = \times\) then \(T(\sigma, 1)\) and \(T(\sigma, 2)\) are defined;
- If \(T(\sigma) = \text{Top}\) then \(T(\sigma, 1)\) and \(T(\sigma, 2)\) are undefined.

- \(T(\bullet)\) 有定义；
- 如果 \(T(\sigma, x)\) 有定义，则 \(T(\sigma)\) 有定义；
- 如果 \(T(\sigma) = -\) 或 \(T(\sigma) = \times\)，则 \(T(\sigma, 1)\) 和 \(T(\sigma, 2)\) 有定义；
- 如果 \(T(\sigma) = \text{Top}\)，则 \(T(\sigma, 1)\) 和 \(T(\sigma, 2)\) 无定义。

A tree type \(T\) is *finite* if \(\text{dom}(T)\) is finite. The set of all tree types is written \(\mathcal{T}\); the subset of all finite tree types is written \(\mathcal{T}_f\). \(\square\)

如果 \(\text{dom}(T)\) 是有限的，则树类型 \(T\) 是 *有限* 的。所有树类型的集合写作 \(\mathcal{T}\)；所有有限树类型的子集写作 \(\mathcal{T}_f\)。\(\square\)

For notational convenience, we write Top for the tree T with \(T(\bullet) = \times\). When \(T_1\) and \(T_2\) are trees, we write \(T_1 \times T_2\) for the tree with \((T_1 \times T_2)(\bullet) = \times\) and \((T_1 \times T_2)(i.\pi) = T_i(\pi)\) and \(T_1 - T_2\) for the tree with \((T_1 - T_2)(\bullet) = -\) and \((T_1 - T_2)(i.\pi) = T_i(\pi)\), for \(i = 1, 2\). For example, \((\text{Top} \times \text{Top}) - \text{Top}\) denotes the finite tree type \(T\) defined by the function with \(T(\bullet) = -\) and \(T(1) = \times\) and \(T(2) = T(1, 1) = T(1, 2) = \text{Top}\). We use ellipses informally for describing non-finite tree types. For example, \(\text{Top} - (\text{Top} - (\text{Top} - \dots))\) corresponds to the tree type \(T\) defined by \(T(2^k) = -\), for all \(k \ge 0\), and \(T(2^k.1) = \text{Top}\), for all \(k \ge 0\).

为记号方便，我们用 Top 表示满足 \(T(\bullet) = \times\) 的树 T。当 \(T_1\) 和 \(T_2\) 是树时，我们用 \(T_1 \times T_2\) 表示满足 \((T_1 \times T_2)(\bullet) = \times\) 且 \((T_1 \times T_2)(i.\pi) = T_i(\pi)\) 的树，并用 \(T_1 - T_2\) 表示满足 \((T_1 - T_2)(\bullet) = -\) 且 \((T_1 - T_2)(i.\pi) = T_i(\pi)\) 的树，其中 \(i = 1, 2\)。例如，\((\text{Top} \times \text{Top}) - \text{Top}\) 表示由函数定义的有限树类型 T，其中 \(T(\bullet) = -\)，\(T(1) = \times\)，且 \(T(2) = T(1, 1) = T(1, 2) = \text{Top}\)。我们非正式地使用省略号来描述非有限树类型。例如，\(\text{Top} - (\text{Top} - (\text{Top} - \dots))\) 对应于树类型 T，其中对所有 \(k \ge 0\) 有 \(T(2^k) = -\)，且对所有 \(k \ge 0\) 有 \(T(2^k.1) = \text{Top}\)。

Figure 21-1 illustrates these conventions.

图 21-1 说明了这些约定。

The set of finite tree types can be defined more compactly by a grammar:

有限树类型的集合可以由文法更紧凑地定义：

```
T ::= Top
    T x T
    T - T
```

Formally, \(\mathcal{T}_f\) is the least fixed point of the generating function described by the grammar. The universe of this generating function is the set of all finite and infinite trees labeled with Top, \(-\), \(\times\) (i.e., the set formed by generalizing Definition 21.2.1 by dropping its two last conditions). The whole set \(\mathcal{T}\) can be derived from the same generating function by taking the greatest fixed point instead of the least.

正式地，\(\mathcal{T}_f\) 是文法所描述的生成函数的最小不动点。该生成函数的宇宙是所有用 Top、-、\(\times\) 标记的有限和无限树的集合（即，通过丢弃定义 21.2.1 的最后两个条件来推广形成的集合）。整个集合 \(\mathcal{T}\) 可以从同一个生成函数中通过取最大不动点而非最小不动点来推导。





![](img/98337557cb307c5c7d8819675d41a501_309_0.png)

### 21.2.2 练习 [推荐, **]: 遵循上一段的思路，建议一个宇宙 $\mathcal{U}$ 和一个生成函数 $F \in P(\mathcal{U}) \to P(\mathcal{U})$，使得有限树类型的集合 $\mathcal{T}_f$ 是 $F$ 的最小不动点，而所有树类型的集合 $\mathcal{T}$ 是其最大不动点。

### 21.3 子类型

我们将有限树类型和一般树类型上的子类型关系，分别定义为某些宇宙上单调函数的最小不动点和最大不动点。对于有限树类型的子类型，宇宙是有限树类型对的集合 $\mathcal{T}_f \times \mathcal{T}_f$；我们的生成函数将把这个宇宙的子集（即 $\mathcal{T}_f$ 上的关系）映射到其他子集，它们的不动点也将是 $\mathcal{T}_f$ 上的关系。对于任意（有限或无限）树的子类型，宇宙是 $\mathcal{T} \times \mathcal{T}$。

#### 21.3.1 定义 [有限子类型]: 两个有限树类型 S 和 T 处于子类型关系（“S 是 T 的子类型”）中，当且仅当 $(S, T) \in \mu S_f$，其中单调函数 $S_f \in P(\mathcal{T}_f \times \mathcal{T}_f) \to P(\mathcal{T}_f \times \mathcal{T}_f)$ 定义为

$$
\begin{aligned}
S_f(R) &= \{(T, \text{Top}) \mid T \in \mathcal{T}_f\} \\
&\cup \{(S_1 \times S_2, T_1 \times T_2) \mid (S_1, T_1), (S_2, T_2) \in R\} \\
&\cup \{(S_1 \to S_2, T_1 \to T_2) \mid (T_1, S_1), (S_2, T_2) \in R\}.
\end{aligned}
$$

这个生成函数精确地捕捉了通过一组推理规则对子类型关系的标准定义的效果：

$$
\frac{}{T <: \text{Top}} \qquad \frac{S_1 <: T_1 \quad S_2 <: T_2}{S_1 \times S_2 <: T_1 \times T_2}
$$

```
T₁ <: S₁   S₂ <: T₂
-----------------------
S₁ -> S₂ <: T₁ -> T₂
```

第二条和第三条规则中横线上方的语句 S <: T 应读作“如果对 (S,T) 在 S_f 的参数中”，横线下方应读作“那么 (S,T) 在结果中。”

### 21.3.2 定义 [无限子类型]: 两个（有限或无限）树类型 S 和 T 处于子类型关系中，当且仅当 (S,T) ∈ νS，其中 S ∈ P(𝒯 × 𝒯) → P(𝒯 × 𝒯) 定义为：

```
S(R) = {(T, Top) | T ∈ 𝒯}
     ∪ {(S1 × S2, T1 × T2) | (S1, T1), (S2, T2) ∈ R}
     ∪ {(S1 → S2, T1 → T2) | (T1, S1), (S2, T2) ∈ R}.
```

请注意，该关系的推理规则表示与上面的归纳关系完全相同：唯一的变化是我们考虑了一个更大的类型宇宙，并取最大不动点而不是最小不动点。

### 21.3.3 练习 [*]: 通过展示一个不在 νS 中的对 (S, T)，检查 νS 不是 𝒯 × 𝒯 的整体。

### 21.3.4 练习 [*]: 是否存在一对类型 (S, T)，由 νS 相关但不由 μS 相关？那么一对类型 (S, T)，由 νS_f 相关但不由 μS_f 相关呢？

无限树类型上子类型关系的一个基本性质——即它是传递的——应当立即验证。（我们已经在 §16.1 中看到，有限类型上的子类型是传递的。）如果子类型关系 _不是_ 传递的，那么求值下类型保持的关键属性将立即失效。要理解这一点，假设存在类型 S、T 和 U，使得 S<:T 和 T<:U 但不满足 S<:U。设 s 为类型 S 的值，f 为类型 U→Top 的函数。那么项 (λx:T. f x) s 可以被类型化，每次应用都使用一次子类型化规则，但该项一步归约为类型错误的项 f s。

### 21.3.5 定义: 关系 R ∈ U × U 是传递的，如果 R 在单调函数 TR(R) = {(x,y) | ∃z ∈ U. (x,z), (z,y) ∈ R} 下封闭——即，如果 TR(R) ⊆ R。

### 21.3.6 引理: 设 F ∈ P(U×U) → P(U×U) 为一个单调函数。如果对于任何 R ∈ U × U 都有 TR(F(R)) ⊆ F(TR(R))，那么 νF 是传递的。

证明。由于 νF 是一个不动点，νF = F(νF)，这意味着 TR(νF) = TR(F(νF))。因此，根据引理的假设，TR(νF) ⊆ F(TR(νF))。换句话说，TR(νF) 是 F-一致的，所以，根据共归纳原理，TR(νF) ⊆ νF。等价地说，根据定义 21.3.5，νF 是传递的。

这个引理让人联想到在推理系统中建立传递规则冗余的传统技术，通常称为“截头消除证明”（参见 §16.1）。条件 TR(F(R)) ⊆ F(TR(R)) 对应于该技术中的关键步骤：给定某个陈述可以通过从 R 中取出一些陈述、应用来自 F 的规则，然后应用传递规则 TR 来获得，我们主张该陈述可以通过反转步骤来获得——先应用传递规则，然后再应用来自 F 的规则。我们使用该引理来建立子类型关系的传递性。

### 21.3.7 定理: νS 是传递的。□

证明：根据引理 21.3.6，只需证明对于任何 R ∈ 𝒯 × 𝒯 都有 TR(S(R)) ⊆ S(TR(R))。设 (S, T) ∈ TR(S(R))。根据 TR 的定义，存在某个 U ∈ 𝒯 使得 (S, U), (U, T) ∈ S(R)。我们的目标是证明 (S, T) ∈ S(TR(R))。考虑 U 的可能形式。

情形：U = Top
因为：(U, T) ∈ S(R)，S 的定义意味着 T 必须是 Top。但对于任何 A 和 Q，(A, Top) ∈ S(Q)；特别是，(S, T) = (S, Top) ∈ S(TR(R))。

情形：U = U1 × U2
那么 (S, T) ∈ S(TR(R)) 如同前一种情形。否则，(U, T) ∈ S(R) 意味着 T = T1 × T2，且 (U1, T1), (U2, T2) ∈ R。同样，(S, U) ∈ S(R) 意味着 S = S1 × S2，且 (S1, U1), (S2, U2) ∈ R。根据 TR 的定义，我们有 (S1, T1), (S2, T2) ∈ TR(R)，从而根据 S 的定义可得 (S1 × S2, T1 × T2) ∈ S(TR(R))。

情形：U = U1 → U2
类似。□

### 21.3.8 练习 [推荐, **]: 证明无限树类型上的子类型关系也是自反的。□

下一节通过比较有限类型子类型的标准处理方式和无限树类型子类型的当前处理方式，继续讨论传递性。初次阅读时可以跳过或略读。

### 21.4 关于传递性的旁论

我们在第 16 章中看到，归纳定义的子类型关系的标准表述通常有两种形式：一种是为可读性优化的声明式表示，另一种是或多或少直接对应于实现的*算法式*表示。在简单系统中，这两种表示形式非常相似；在更复杂的系统中，它们可能差异很大，证明它们在类型上定义相同的关系可能是一个重大挑战。（我们将在第 28 章中看到一个例子；许多其他例子也已被研究。）

声明式表示和算法式表示之间最显著的差异之一是，声明式表示包含一条显式的传递规则——如果 S<:U 且 U<:T，则 S<:T——而算法式系统则没有。这条规则在算法中是无用的，因为以目标导向的方式应用它将涉及猜测 U。

传递规则在声明式系统中发挥两个有用的作用。首先，它让读者明显地看出子类型关系确实是传递的。其次，传递性通常允许其他规则以更简单、更原始的形式表述；在算法式表示中，这些单一规则需要组合成更重的超规则，以考虑更简单规则的所有可能组合。例如，在存在传递性的情况下，记录字段内的“深度子类型”、通过添加新字段的“宽度子类型”以及字段的“置换”规则可以分别表述，使它们都更易于理解，正如我们在 §15.2 中所做的那样。如果没有传递性，则必须将这三条规则合并为一条，一次性考虑宽度、深度和置换，正如我们在 §16.1 中所做的那样。

有些令人惊讶的是，给出包含传递规则的声明式表示的可能性，结果是一种只能用于归纳定义而不能用于共归纳定义的“技巧”的后果。要理解原因，请注意，传递性的属性是一个*封闭属性*——它要求子类型关系在传递规则下封闭。由于有限类型的子类型关系本身被定义为一组规则的封闭，我们可以通过将其添加到其他规则中来简单地实现在传递性下的封闭。这是归纳定义和封闭属性的一般性质：两组规则的并集，当以归纳方式应用时，生成在两组规则下分别封闭的最小关系。这一事实可以用生成函数更抽象地表述：

#### 21.4.1 命题: 假设 F 和 G 是单调函数，并令 H(X) = F(X) ∪ G(X)。那么 μH 是同时在 F 和 G 下封闭的最小集合。□

**证明：** 首先，我们证明 μH 在 F 和 G 下都封闭。根据定义，μH = H(μH) = F(μH) ∪ G(μH)，所以 F(μH) ⊆ μH 且 G(μH) ⊆ μH。其次，我们证明 μH 是在 F 和 G 下封闭的*最小*集合。假设存在某个集合 X 使得 F(X) ⊆ X 且 G(X) ⊆ X。那么 H(X) = F(X) ∪ G(X) ⊆ X,



也就是说，X是H-闭的。由于\(\mu H\)是最小的H-闭集（根据Knaster-Tarski定理），我们有\(\mu H \subseteq X\)。

遗憾的是，实现传递闭包的这个技巧在处理核心归纳定义时不再适用。如下面的练习所示，向生成核心归纳定义关系的规则中添加传递性，总会导致一个退化关系。

### 21.4.2 练习 [*]: 假设\(F\)是宇宙\(\mathcal{U}\)上的一个生成函数。证明生成函数

\(F^{TR}(R) = F(R) \supset TR(R)\)

的最大不动点\(\nu F^{TR}\)是\(\mathcal{U} \times \mathcal{U}\)上的全关系。

因此，在核心归纳环境中，我们放弃声明式表示，仅使用算法式表示。

### 21.5 成员检查

我们现在将注意力转向本章的核心问题：给定某个宇宙\(\mathcal{U}\)上的生成函数\(F\)和一个元素\(x \in \mathcal{U}\)，如何判定\(x\)是否属于\(F\)的最大不动点。最小不动点的成员检查将更简要地讨论（见练习21.5.13）。

给定的元素\(x \in \mathcal{U}\)通常可以通过\(F\)以多种方式生成。也就是说，可能存在多个集合\(X \subseteq \mathcal{U}\)使得\(x \in F(X)\)。称任何这样的集合\(X\)为\(x\)的*生成集*。由于\(F\)的单调性，\(x\)的生成集的任何超集也是\(x\)的生成集，因此将注意力限制在最小生成集上是有意义的。更进一步，我们可以关注“可逆”生成函数的类，其中每个\(x\)最多有一个最小生成集。

#### 21.5.1 定义: 生成函数\(F\)被称为*可逆*的，如果对于所有\(x \in \mathcal{U}\)，集合的集合

\(G_X = \{X \in \mathcal{U} \mid x \in F(X)\}\)

要么为空，要么包含一个唯一的成员，该成员是其他所有成员的子集。当\(F\)可逆时，偏函数\(support_F \in \mathcal{U} \dashrightarrow \mathcal{P}(\mathcal{U})\)定义如下：

\(support_F(x) = \begin{cases} X & \text{if } X \in G_X \text{ and } \forall X' \in G_X. X \subseteq X' \\ \uparrow & \text{if } G_X = \emptyset \end{cases}\)

支持函数提升到集合如下：

\( support_F(X) = \begin{cases} \bigcup_{x \in X} support_F(x) & \text{if } \forall x \in X. support_F(x) \downarrow \\ \uparrow & \text{otherwise} \end{cases} \)

当上下文中F清晰时，我们通常会省略\( support_F \)中的下标（以及我们稍后定义的基于F的类似函数）。

### 21.5.2 练习 [*]: 验证来自定义21.3.1和21.3.2的子类型关系的生成函数\( S_y \)和\( S \)是可逆的，并给出它们的支持函数。

我们的目标是开发用于检查生成函数F的最小和最大不动点中成员资格的算法。这些算法的基本步骤将涉及“反向运行F”：要检查元素x的成员资格，我们需要询问x如何能由F生成。可逆F的优势在于，生成给定x的方式最多只有一种。对于不可逆F，元素可以以多种方式生成，导致算法必须探索的路径数出现组合爆炸。从现在起，我们将注意力限制在可逆生成函数上。

### 21.5.3 定义: 如果\( support_F(x) \downarrow \)，则元素x是F-支持的；否则，x是F-不支持的。如果\( support_F(x) = \emptyset \)，则F-支持的元素称为F-基础元素。

请注意，不支持的元素x不出现在任何X的F(X)中，而基础元素x出现在每个X的F(X)中。

可逆函数可以可视化为支持图。例如，图21-2通过显示支持宇宙中给定元素所需的元素，定义了宇宙{a,b,c,d,e,f,g,h,i}上的函数E：对于给定的x，集合\( support_E(x) \)包含每个y，使得存在从x到y的箭头。不支持的元素用带斜杠的圆表示。在此示例中，f是唯一的不支持元素，g是唯一的基础元素。（请注意，根据我们的定义，h是受支持的，尽管其支持集包含一个不支持的元素。）

### 21.5.4 练习 [*]: 给出与此函数对应的推理规则，如我们在示例21.1.3中所做的那样。检查E({b,c}) = {g,a,d}，E({a,i}) = {g,h}，以及图中标记为\( \mu E \)和\( \nu E \)的元素集合确实是E的最小和最大不动点。

思考图21-2中的图表明，元素x属于最大不动点当且仅当从x在支持图中无法到达任何不支持的元素。

![](img/98337557cb307c5c7d8819675d41a501_315_0.png)

x在支持图中。这提出了一种检查x是否在\(\nu F\)中的算法策略：枚举通过支持函数从x可达的所有元素；如果枚举中出现不支持的元素，则返回失败；否则，成功。然而，请注意，元素之间可能存在可达性循环，枚举过程必须采取一些预防措施以避免陷入无限循环。我们将在本节余下部分探讨这一想法。

### 21.5.5 定义: 假设F是一个可逆生成函数。定义布尔值函数gfp_F（或简称gfp）如下：

```
gfp(X) = if support(X) ↑, then false
       else if support(X) ⊆ X, then true
       else gfp(support(X) ∪ X).
```

直观地说，gfp从X开始，不断使用support丰富它，直到它变得一致或发现一个不支持的元素。我们通过取gfp(x) = gfp({x})将gfp扩展到单个元素。

### 21.5.6 练习 [*]: 从图21-2可以得出的另一个观察是，\(\nu F\)的元素x不是\(\mu F\)的成员，如果x参与支持图中的一个循环（或者如果存在从x到参与循环的元素的路径）。逆命题也成立吗——也就是说，如果x是\(\nu F\)的成员但不是\(\mu F\)的成员，那么x是否必然导致一个循环？

本节余下部分致力于证明gfp的正确性和终止性。（初次阅读的读者可能希望跳过此材料并跳到下一节。）我们首先观察支持函数的几个属性。

### 21.5.7 引理: \( X \in F(Y) \)当且仅当\( support_F(X) \downarrow \)且\( support_F(X) \subseteq Y \)。

证明: 只需证明\( x \in F(Y) \)当且仅当\( support(x) \downarrow \)且\( support(x) \subseteq Y \)。首先假设\( x \in F(Y) \)。那么\( Y \in G_X = \{X \in \mathcal{U} \mid x \in F(X)\} \)——即，\( G_X \neq \emptyset \)。因此，由于\( F \)是可逆的，\( support(x) = \) \( G_X \)中最小的集合存在且\( support(x) \subseteq Y \)。反之，如果\( support(x) \subseteq Y \)，则由单调性可知\( F(support(x)) \subseteq F(Y) \)。但根据支持的定义，\( x \in F(support(x)) \)，所以\( x \in F(Y) \)。

### 21.5.8 引理: 假设\( P \)是\( F \)的一个不动点。那么\( X \in P \)当且仅当\( support_F(X) \downarrow \)且\( support_F(X) \subseteq P \)。

证明: 回顾\( P = F(P) \)并应用引理21.5.7。

现在我们可以证明\( gfp \)的部分正确性。（我们暂时不关心完全正确性，因为某些生成函数会导致\( gfp \)发散。我们将在本节后面证明受限类生成函数的终止性。）

### 21.5.9 定理:

- 1. 如果\( gfp(X) = true \)，则\( X \subseteq \nu F \)。

- 2. 如果\( gfp(X) = false \)，则\( X \nsubseteq \nu F \)。

证明: 每个子句的证明都通过对算法运行的递归结构进行归纳来进行。

- 1. 从\( gfp \)的定义可以轻易看出，\( gfp(X) \)返回true有两种情况。如果\( gfp(X) = true \)是因为\( support(X) \subseteq X \)，那么根据引理21.5.7，我们有\( X \subseteq F(X) \)，即\( X \)是\( F \)-一致的；因此，根据核心归纳原理，\( X \subseteq \nu F \)。另一方面，如果\( gfp(X) = true \)是因为\( gfp(support(X) \cup X) = true \)，那么根据归纳假设，\( support(X) \cup X \subseteq \nu F \)，因此\( X \subseteq \nu F \)。

- 2. 同样，有两种方式得到\( gfp(X) = false \)。首先假设\( gfp(X) = false \)是因为\( support(X) \downarrow \)。那么根据引理21.5.8，\( X \nsubseteq \nu F \)。另一方面，假设\( gfp(X) = false \)是因为\( gfp(support(X) \cup X) = false \)。根据归纳假设，\( support(X) \cup X \nsubseteq \nu F \)。等价地，\( X \nsubseteq \nu F \)或\( support(X) \nsubseteq \nu F \)。无论哪种情况，\( X \nsubseteq \nu F \)（在第二种情况下使用引理21.5.8）。





接下来，我们为 gfp 确定一个充分的终止条件，给出一类生成函数，对于这类函数算法保证能够终止。要描述这类函数，我们需要一些额外的术语。

### 21.5.10 定义：给定一个可逆生成函数 F 和一个元素 x \in U，x 的直接前驱集 pred_F(x)（或简写 pred(x)）为

pred(x) = \begin{cases} \emptyset & \text{if } support(x) \uparrow \\ support(x) & \text{if } support(x) \downarrow \end{cases}

其对集合 X \subseteq U 的扩展为

pred(X) = \bigcup_{x \in X} pred(x).

从集合 X 经由 support 可到达的所有元素的集合 reachable_X(x)（或简写 reachable(x)）定义为

reachable(X) = \bigcup_{n \ge 0} pred^n(X).

其对单个元素 x \in U 的扩展为

reachable(x) = reachable(\{x\}).

若 y \in reachable(x)，则称元素 y \in U 可从元素 x 到达。

### 21.5.11 定义：若对每个 x \in U，reachable(x) 都是有限的，则称可逆生成函数 F 为有限状态。

对于有限状态生成函数，gfp 探索的搜索空间是有限的，且 gfp 始终会终止：

### 21.5.12 定理：若 reachable_F(X) 是有限的，则 gfp_F(X) 有定义。因此，若 F 是有限状态的，则对于任何有限 X \subseteq U，gfp_F(X) 都会终止。

证明：在由原始调用 gfp(X) 生成的调用图中，对于每个递归调用 gfp(Y)，都有 Y \subseteq reachable(X)。而且，Y 在每次调用中都会严格增大。由于 reachable(X) 是有限的，m(Y) = |reachable(X)| - |Y| 可作为 gfp 的终止度量。

### 21.5.13 练习 [***]：假设 F 是一个可逆生成函数。定义函数 lfp_F（或简写 lfp）如下：

lfp(X) =
  if support(X) ↑, then false
  else if X = ∅, then true
  else lfp(support(X)).

直观上，lfp 从一个集合 X 开始，利用 support 关系将其缩小，直到变为空集。请证明该算法是部分正确的，即：

- 1. 若 lfp_F(X) = true，则 X ⊆ μF。
- 2. 若 lfp_F(X) = false，则 X ⊈ μF。

你能找到一类生成函数，使得 lfp_F 在所有有限输入上都保证能够终止吗？□

### 21.6 更高效的算法

虽然 gfp 算法是正确的，但效率不高，因为它在每次递归调用时都要重新计算整个集合 X 的 support。例如，在图 21-2 中函数 E 上的 gfp 跟踪如下，

```
gfp({a})
= gfp({a, b, c})
= gfp({a, b, c, e, f, g})
= gfp({a, b, c, e, f, g, d})
= true.
```

请注意，support(a) 被重新计算了四次。我们可以通过维护一个已考虑其 support 集合的假设集 A 和一个尚未考虑其 support 的目标集 X 来改进算法，以消除这种冗余重新计算。

#### 21.6.1 定义：假设 F 是一个可逆生成函数。定义函数 gfp_F^a（或简写 gfp^a）如下（上标“a”代表“assumptions”）：

```
gfp^a(A, X) = if support(X) ↑, then false
             else if X = ∅, then true
             else gfp^a(A ∪ X, support(X) \ (A ∪ X)).
```

为了检查 x ∈ νF，请计算 gfp^a(∅, {x})。□

该算法（如同本节中接下来的两个算法一样）对每个元素的 support 最多计算一次。上述示例的跟踪如下：

```
gfp^a(∅, {a})
= gfp^a({a}, {b, c})
= gfp^a({a, b, c}, {e, f, g})
= gfp^a({a, b, c, e, f, g}, {d})
= gfp^a({a, b, c, e, f, g, d}, ∅)
= true.
```

当然，该算法的正确性陈述比我们在上一节中看到的要稍微复杂一些。

### 21.6.2 定理：

- 1. 若 \( support_F(A) \subseteq A \cup X \) 且 \( gfp_F^a(A, X) = true \)，则 \( A \cup X \subseteq νF \)。
- 2. 若 \( gfp_F^a(A, X) = false \)，则 \( X \not\subseteq νF \)。

证明：类似于 21.5.9。

本节余下部分将探讨 gfp 算法的另外两种变体，它们与递归类型的著名子类型算法更为接近。初次阅读的读者可能希望跳到下一节的开头。

### 21.6.3 定义：

对 \( gfp^a \) 的一个小变体是让算法每次从 \( X \) 中只取出一个元素并展开其 support。新算法称为 \( gfp_F^s \)（或简写 \( gfp^s \)，“s”代表“single”）。

```
gfp^s(A, X) = if X = \emptyset, then true
else let x be some element of X in
  if x \in A then gfp^s(A, X \ {x})
  else if support(x) \uparrow then false
  else gfp^s(A \cup \{x\}, (X \cup support(x)) \ (A \cup \{x\})).
```

该算法的正确性陈述（即递归“循环”的不变式）与定理 21.6.2 完全相同。

与上述算法不同，许多现有的递归子类型算法将单个候选元素而非集合作为参数。对我们的算法再做一小处修改，使其更类似于这些算法。修改后的算法不再是尾递归的，因为它使用调用栈来记住尚未检查的子目标。另一个变化是，该算法既将假设集 A 作为参数，又返回一个新的假设集作为结果。这样，它就可以记录在已完成的递归调用中生成的子类型假设，并在后续调用中重复使用它们。实际上，假设集被“穿线”穿过递归调用图——这也是该算法名称 \( gfp^t \) 的由来。

2. 尾递归调用（或尾调用）是指作为调用函数最后一个动作的递归调用——即，递归调用返回的结果也是调用者的结果。尾调用很有趣，因为大多数函数式语言编译器会将尾调用实现为简单的分支，复用调用者的栈空间，而不是为递归调用分配新的栈帧。这意味着，作为尾递归函数实现的循环编译后的机器码与等效的 while 循环相同。

### 21.6.4 定义：给定一个可逆生成函数 F，定义函数 gfp^t（或简写 gfp）如下：

```
gfp^t(A, x) = if x \in A, then A
                else if support(x) ↑, then fail
                else
                  let {x1, ..., xn} = support(x) in
                  let A0 = A \cup {x} in
                  let A1 = gfp^t(A0, x1) in
                  ...
                  let An = gfp^t(A_{n-1}, xn) in
                  An.
```

要检查 x \in νF，请计算 gfp^t(\emptyset, x)。如果该调用成功，则 x \in νF；如果失败，则 x \notin νF。我们对失败采用以下约定：如果表达式 B 失败，则 "let A = B in C" 也会失败。这样可以避免为 gfp^t 的每个递归调用编写显式的“异常处理”子句。

该算法的正确性陈述必须再次从我们之前的内容中进行细化，通过假设一个额外的“栈”X（其中包含尚待检查 support 的元素）来考虑这种非尾递归的表述形式。

### 21.6.5 引理：

- 1. 若 gfp^t(A, x) = A'，则 A \cup {x} \subseteq A'。
- 2. 对于所有 X，若 support_F(A) \subseteq A \cup X \cup {x} 且 gfp^t(A, x) = A'，则 support_F(A') \subseteq A' \cup X。

证明：第 (1) 部分是对算法运行递归结构的常规归纳。

第 (2) 部分也通过对算法运行递归结构的归纳来证明。若 x \in A，则 A' = A，所需结论直接从假设中得出。另一方面，假设 A' \neq A，并考虑 support(x) 包含两个元素 x1 和 x2 的特殊情况——一般情况（此处未展示）的证明类似，利用对 support(x) 大小的内层归纳。算法计算 A0、A1 和 A2，并返回 A2。我们要证明，对于任意 X0，若 support(A) \subseteq A \cup {x} \cup X0，则 support(A2) \subseteq A2 \cup X0。令 X1 = X0 \cup {x}。由于

```
support(A0) = support(A) \cup support(x)
             = support(A) \cup {x1, x2}
             \subseteq A \cup {x} \cup X0 \cup {x1, x2}
             = A0 \cup X0 \cup {x1, x2}
             = A0 \cup X1 \cup {x1},
```





我们可以通过将全称量化的 X 实例化为 X1，将归纳假设应用于第一个递归调用。这得到 support(A1) ⊆ A1 ∪ X1 = A1 ∪ {x2} ∪ X0。现在，我们可以通过将全称量化的 X 实例化为 X0，将归纳假设应用于第二个递归调用，以获得所需结果：support(A2) ⊆ A2 ∪ X0。□

### 21.6.6 定理：

- 1. 如果 gfpF↓(∅, x) = A'，则 x ∈ vF。

- 2. 如果 gfpF↓(∅, x) = fail，则 x ∉ vF。

证明：对于第 (1) 部分，请注意，根据引理 21.6.5(1)，x ∈ A'。将引理的第 (2) 部分与 X = ∅ 进行实例化，我们得到 support(A') ⊆ A'——也就是说，根据引理 21.5.7，A' 是 F-一致的，因此通过共诱导 A' ∈ vF。对于第 (2) 部分，我们论证（通过对 gfpF↓ 算法运行深度的简单归纳，使用引理 21.5.8），如果对于某个 A，有 gfpF↓(A, x) = fail，则 x ∉ vF。□

本节中所有算法都检查可达集，因此它们的充分终止条件与原始 gfp 算法相同：当 F 是有限状态时，它们在所有输入上都会终止。

### 21.7 正则树

至此，我们已经开发了用于检查成员关系的通用算法，该成员关系定义为生成函数 F 的最大不动点，假设 F 是可逆且有限状态的；分别，我们已经展示了如何将无限树之间的子类型定义为特定生成函数 S 的最大不动点。显而易见的下一步是用 S 实例化我们的一个算法。当然，这个具体算法不会在所有输入上终止，因为一般来说，从给定的一对无限类型可达的状态集可能是无限的。但是，正如我们将在本节中看到的，如果我们将自己限制为某个行为良好的无限类型形式，即所谓的正则类型，那么可达状态集将被保证保持有限，子类型检查算法将始终终止。

#### 21.7.1 定义：

如果存在某个 π 使得 S = λσ. T(π, σ)，则称树类型 S 是树类型 T 的子树——也就是说，如果从路径到符号的函数 S 可以通过将某个常数前缀 π 添加到我们传给 T 的参数路径上，从函数 T 得到；前缀 π 对应于从 T 的根到 S 的根的路径。我们用 subtrees(T) 表示 T 的所有子树的集合。□

### 21.7.2 定义：

如果 subtrees(T) 是有限的——即，T 只有有限多个不同的子树，则称树类型 T ∈ T 是正则的。正则树类型的集合记作 Tr。□

### 21.7.3 示例：

- 1. 每个有限树类型都是正则的；不同子树的数量最多为节点数量。树类型的不同子树数量可以严格小于节点数量。例如，T = Top→(Top×Top) 有五个节点，但只有三个不同的子树（T 本身、Top×Top 和 Top）。

- 2. 有些无限树类型是正则的。例如，树

  T = Top × (Top × (Top × ...))

  只有两个不同的子树（T 本身和 Top）。

- 3. 树类型

  T = B × (A × (B × (A × (B × (A × (A × (A × (B × ...

  其中连续的 B 对之间由越来越多的 A 分隔，不是正则的。因为 T 是不正则的，包含所有证明 T<:T 所需的子类型对的集合 reachable$_s$(T,T) 是无限的。

### 21.7.4 命题：

生成函数 $S$ 限制到正则树类型上的限制 $S_r$ 是有限状态的。

证明：我们需要证明，对于任何一对正则树类型 (S,T)，集合 reachable$_s$(S, T) 是有限的。请注意，reachable$_s$(S, T) $\subseteq$ subtrees(S) $\times$ subtrees(T)；后者是有限的，因为 subtrees(S) 和 subtrees(T) 都是有限的。

这意味着，我们可以通过用 S 实例化成员算法之一，来获得正则树类型上子类型关系的判定过程。当然，为了在实际实现中使其工作，正则树必须由某些有限结构表示。其中一种表示，$\mu$-记法，将在下一节中讨论。

### 21.8 $\mu$-类型

本节发展有限 $\mu$-记法，定义 $\mu$-表达式上的子类型，并建立这种子类型概念与树类型上的子类型之间的对应关系。

#### 21.8.1 定义：

令 X 范围在类型变量的固定可数集合 {X1, X2,...} 上。原始 $\mu$-类型的集合 $T_{\mu}^{raw}$ 是由以下语法定义的表达式集合：

```
T ::= X
    Top
    T × T
    T → T
    μ X. T
```

语法算子 \(\mu\) 是一个约束算符，以标准方式产生约束变量和自由变量、闭原始 \(\mu\)-类型以及原始 \(\mu\)-类型至约束变量重命名的等价性等概念。FV(T) 表示原始 \(\mu\)-类型 T 的自由变量集合。将原始 \(\mu\)-类型 S 替换为原始 \(\mu\)-类型 T 中 X 的自由出现的捕获避免替换 [X → S]T 按照通常方式定义。\(\square\)

为了与正则树实现紧密对应，原始 \(\mu\)-类型需要稍作限制：我们希望能够将给定的 \(\mu\)-类型的无限展开“读出”为一个树类型，但有些原始 \(\mu\)-类型不能合理地解释为树类型的表示。这些类型具有形式为 \(\mu X.\mu X_1 \dots \mu X_n.X\) 的子表达式，其中变量 \(X_1\) 到 \(X_n\) 互不相同且都不同于 X。例如，考虑 T = \(\mu X.X\)。T 的展开仍然是 T 本身，因此我们无法通过展开 T 读出任何树。这引出了以下限制。

### 21.8.2 定义：

如果对于 T 的任何形式为 \(\mu X.\mu X_1 \dots \mu X_n.S\) 的子表达式，其体 S 都不是 X，则称原始 \(\mu\)-类型 T 是收缩的。等价地说，如果原始 \(\mu\)-类型中体中每个 \(\mu\)-绑定变量的出现与其绑定算符之间至少由一个 → 或 \(\times\) 分隔，则称其为收缩的。

如果原始 \(\mu\)-类型是收缩的，则简单地称其为 \(\mu\)-类型。\(\mu\)-类型的集合记作 \(\mathcal{T}_\mu\)。

当 T 是 \(\mu\)-类型时，我们用 \(\mu\)-height(T) 表示 T 前面的 \(\mu\)-绑定数量。\(\square\)

将 \(\mu\)-类型作为无限正则树类型的有限记法这一常见理解，由以下函数形式化。

### 21.8.3 定义：

函数 treeof，将闭 \(\mu\)-类型映射到树类型，按如下归纳定义：

```
treeof(Top)(*) = Top
treeof(T1 → T2)(*) = |
treeof(T1 → T2)(i, pi) = treeof(Ti)(pi)
treeof(T1 × T2)(*) = ×
treeof(T1 × T2)(i, pi) = treeof(Ti)(pi)
treeof(μ X.T)(pi) = treeof([X → μ X.T]T)(pi)
```

treeof(μ X. ((X × Top) → X)) = [树图]

图 21-3：treeof 应用示例

要验证此定义的正确性（即穷尽且终止），请注意以下几点：

- 1. 右侧对 treeof 的每个递归使用都减小了对 (|T|, μ-height(T)) 的字典序大小；S → T 和 S × T 的情况减小了 |T|，而 μ X.T 的情况保持 |T| 不变但减小了 μ-height(T)。

- 2. 所有递归调用都保持参数类型的收缩性和闭合性。特别是，类型 μ X.T 是收缩且闭合的，当且仅当其展开 [X ↦ μ X.T]T 是。这证明了 treeof(μ X.T) 定义中的展开步骤。

treeof 函数通过定义 treeof(S, T) = (treeof(S), treeof(T)) 提升到类型对上。

treeof 对 \(\mu\)-类型的示例应用如图 21-3 所示。

树类型的子类型关系在 §21.3 中定义为生成函数 S 的最大不动点。在本节中，我们用 \(\mu\)-类型扩展了类型的语法，其行为由（分别对应右和左的）\(\mu\)-折叠规则直观地描述：

```
S <: [X ↦ μ X.T]T   and   [X ↦ μ X.S]S <: T
--------------------------------   ---------------------------------
S <: μ X.T                μ X.S <: T
```

正式地，我们通过给出生成函数 S_m 来定义 \(\mu\)-类型的子类型，S_m 具有与 S 的定义相同的三个子句，以及两个对应于 \(\mu\)-折叠规则的附加子句。





## 21.8.4 定义

若两个 \(\mu\)-类型 S 和 T 满足 \((S, T) \in \nu S_m\)，则称它们处于子类型关系中，其中单调函数 \(S_m \in \mathcal{P}(\mathcal{T}_m \times \mathcal{T}_m) \to \mathcal{P}(\mathcal{T}_m \times \mathcal{T}_m)\) 定义如下：

\(S_m(R) = \begin{cases} \{(S, \text{Top}) \mid S \in \mathcal{T}_m\} \\ \cup \{(S_1 \times S_2, T_1 \times T_2) \mid (S_1, T_1), (S_2, T_2) \in R\} \\ \cup \{(S_1 \to S_2, T_1 \to T_2) \mid (T_1, S_1), (S_2, T_2) \in R\} \\ \cup \{(S, \mu X.T) \mid (S \vdash X \to \mu X.T)T \in R\} \\ \cup \{(\mu X.S, T) \mid (X \to \mu X.S[S/X], T) \in R, T \neq \text{Top}, \text{and } T \neq \mu Y.T_1\}.
\end{cases}\)

注意，此定义并不精确体现上述的 \(\mu\)-折叠规则：我们在其最后一条和倒数第二条子句之间引入了不对称性，以使其可逆（否则，子句将重叠）。然而，如下一个练习所示，\(S_m\) 生成的子类型关系与更自然的生成函数 \(S_d\) 生成的关系相同，\(S_d\) 的子句与推理规则精确对应。

## 21.8.5 练习 [★★★]

写出上述提到的函数 \(S_d\)，并证明它不可逆。证明 \(\nu S_d = \nu S_m\)。

生成函数 \(S_m\) 是可逆的，因为相应的支持函数定义良好：

\(support_{S_m}(S, T) = \begin{cases} \emptyset & \text{if } T = \text{Top} \\ \{(S_1, T_1), (S_2, T_2)\} & \text{if } S = S_1 \times S_2 \text{ and } T = T_1 \times T_2 \\ \{(T_1, S_1), (S_2, T_2)\} & \text{if } S = S_1 \to S_2 \text{ and } T = T_1 \to T_2 \\ \{(S, [X \to \mu X.T_1]T)\} & \text{if } T = \mu X.T_1 \\ \{([X \to \mu X.S[S/X]]S_1, T)\} & \text{if } S = \mu X.S_1 \text{ and } T \neq \mu X.T_1, T \neq \text{Top} \\ \uparrow & \text{otherwise.}
\end{cases}\)

目前为止，\(\mu\)-类型上的子类型关系是独立于先前定义的树类型子类型关系引入的。由于我们将 \(\mu\)-类型视为以有限形式表示正则树的一种方式，因此有必要确保这两种子类型概念相互对应。下一个定理（21.8.7）建立了这种对应关系。但首先，我们需要一个技术性引理。

## 21.8.6 引理

假设 \(R \subseteq \mathcal{T}_m \times \mathcal{T}_m\) 是 \(S_m\)-一致的。对于任意 \((S, T) \in R\)，存在某个 \((S', T') \in R\)，使得 \(treeof(S', T') = treeof(S, T)\)，且 \(S'\) 和 \(T'\) 均不以 \(\mu\) 开头。

\(S_d\) 中的 "d" 是一个提醒，表明该函数基于 \(\mu\)-折叠的“声明式”推理规则，与 \(S_m\) 中使用的“算法式”版本形成对比。

证明：通过对 S 和 T 前面 \(\mu\) 的总数进行归纳。如果 S 和 T 均不以 \(\mu\) 开头，则可以取 \((S', T') = (S, T)\)。另一方面，如果 \((S, T) = (S, \mu X.T_1)\)，则根据 R 的 \(S_m\)-一致性，有 \((S, T) \in S_m(R)\)，因此 \((S', T') = (S, [X \to \mu X.T_1]T_1) \in R\)。由于 T 是收缩的，展开 T 得到的结果 \(T''\) 在开头处比 T 少一个 \(\mu\)。根据归纳假设，存在某个 \((S', T') \in R\)，使得 \(S'\) 和 \(T'\) 均不以 \(\mu\) 开头，且 \(treeof(S', T') = treeof(S, T)\)。由于根据 \(treeof\) 的定义，\(treeof(S, T) = treeof(S', T')\)，因此对 \((S', T')\) 即为所需之对。情形 \((S, T) = (\mu X.S_1, T)\) 类似。\(\square\)

## 21.8.7 定理

设 \((S, T) \in T_m \times T_m\)。则 \((S, T) \in \nu S_m\) 当且仅当 \(treeof(S, T) \in \nu S\)。\(\square\)

证明：首先考虑“仅当”方向——即 \((S, T) \in \nu S_m\) 蕴含 \(treeof(S, T) \in \nu S\)。令 \((A, B) = treeof(S, T) \in T \times T\)。根据共归纳原理，如果我们能展示一个 S-一致集 \(Q \in T \times T\) 使得 \((A, B) \in Q\)，则结果成立。我们声称 \(Q = treeof(\nu S_m)\) 就是这样的集合。为验证这一点，我们必须证明对于 \(Q\) 中的每个 \((A', B')\)，都有 \((A', B') \in S(Q)\)。

令 \((S', T') \in \nu S_m\) 为一对 \(\mu\)-类型，使得 \(treeof(S', T') = (A', B')\)。根据引理 21.8.6，我们可以假设 \(S'\) 和 \(T'\) 均不以 \(\mu\) 开头。由于 \(\nu S_m\) 是 \(S_m\)-一致的，\((S', T')\) 必须由 \(S_m\) 定义中的某一子句支持——即，它必须具有以下形状之一。

- 情形：\((S', T') = (S', \text{Top})\) 则 \(B' = \text{Top}\)，且根据 S 的定义，\((A', B') \in S(Q)\)。

- 情形：\((S', T') = (S_1 \times S_2, T_1 \times T_2)\) 且 \((S_1, T_1), (S_2, T_2) \in \nu S_m\) 根据 \(treeof\) 的定义，有 \(B' = treeof(T') = B_1 \times B_2\)，其中每个 \(B_i = treeof(T_i)\)。同样，\(A' = A_1 \times A_2\)，其中 \(A_i = treeof(S_i)\)。对这些对应用 \(treeof\) 得到 \((A_1, B_1), (A_2, B_2) \in Q\)。但随后，根据 S 的定义，有 \((A, B) = (A_1 \times A_2, B_1 \times B_2) \in S(Q)\)。

- 情形：\((S', T') = (S_1 \to S_2, T_1 \to T_2)\) 且 \((T_1, S_1), (S_2, T_2) \in \nu S_m\) 类似。

接下来，检查定理的“如果”方向——即 \(treeof(S, T) \in \nu S\) 蕴含 \((S, T) \in \nu S_m\)。根据共归纳原理，只需展示一个 \(S_m\)-一致集 \(R \in T_m \times T_m\) 使得 \((S, T) \in R\)。我们声称 \(R = \{(S', T') \in T_m \times T_m \mid treeof(S', T') \in \nu S\}\)。显然，\((S, T) \in R\)。为完成证明，我们现在必须证明 \((S', T') \in R\) 蕴含 \((S', T') \in S_m(R)\)。

注意，由于 \(\nu S\) 是 S-一致的，任何 \((A', B') \in \nu S\) 必须具有以下形式之一：\((A', \text{Top})\)、\((A_1 \times A_2, B_1 \times B_2)\) 或 \((A_1 \to A_2, B_1 \to B_2)\)。根据这一点以及 \(treeof\) 的定义，我们看到任何 \((S', T') \in R\) 必须具有以下形式之一：\((S', \text{Top})\)、\((S_1 \times S_2, T_1 \times T_2)\)、\((S_1 \to S_2, T_1 \to T_2)\)、\((\mu X.S_1, T_1)\) 或 \((\mu X.S_1, T')\)。我们逐一考虑这些情形。

- 情形：\((S', T') = (S', \text{Top})\)

  则根据 \(S_m\) 的定义，立即有 \((S', T') \in S_m(R)\)。

- 情形：\((S', T') = (S_1 \times S_2, T_1 \times T_2)\)

  令 \((A', B') = \text{treeof}(S', T')\)。则 \((A', B') = (A_1 \times A_2, B_1 \times B_2)\)，其中 \(A_i = \text{treeof}(S_i)\) 且 \(B_i = \text{treeof}(T_i)\)。由于 \((A', B') \in \nu S\)，\(\nu S\) 的 S-一致性蕴含 \((A_i, B_i) \in \nu S\)，进而根据 \(R\) 的定义得到 \((S_i, T_i) \in R\)。根据 \(S_m\) 的定义，得到 \((S', T') = (S_1 \times S_2, T_1 \times T_2) \in S_m(R)\)。

- 情形：\((S', T') = (S_1 \to S_2, T_1 \to T_2)\)

  类似。

- 情形：\((S', T') = (S, \mu X.T_1)\)

  令 \(T'' = (X \to \mu X.T_1)[T_1]\)。根据定义，\(\text{treeof}(T'') = \text{treeof}(T')\)。因此，根据 \(R\) 的定义，有 \((S', T'') \in R\)，进而根据 \(S_m\) 的定义，\((S', T') \in S_m(R)\)。

- 情形：\((S', T') = (\mu X.S_1, T')\)

  如果 \(T' = \text{Top}\) 或 \(T'\) 以 \(\mu\) 开头，则上述某一情形适用；否则，论证与前一情形类似。\(\square\)

该定理建立的对应关系是本节中 \(\mu\)-类型之间子类型关系的健全性和完备性声明，相对于无限树类型之间的普通子类型关系，限于那些可以由有限 \(\mu\)-表达式表示的树类型。

### 21.9 计算子表达式

将通用算法 \(gfp\)（21.6.4）与 \(\mu\)-类型子类型关系（21.8.4）的特定支持函数 \(\text{support}_{S_m}\) 实例化，得到图 21-4 所示的子类型算法。第 21.6 节的论证表明，如果对于任意 \(\mu\)-类型对 \((S, T)\)，\(\text{reachable}_{S_m}(S, T)\) 是有限的，则该算法的终止可以得到保证。本节致力于证明这一点（命题 21.9.11）。

乍一看，该性质似乎近乎显而易见，但严格证明它却需要惊人的工作量。困难在于，定义 \(\mu\)-类型的“闭合子表达式”集合有两种可能的方式。一种，我们称之为 *top-down subexpressions*，直接对应于由 \(\text{support}_{S_m}\) 生成的子表达式。另一种，称为 *bottom-up subexpressions*，支持一个直接的证明，即每个闭合 \(\mu\)-类型的闭合子表达式集合是有限的。终止证明通过定义这两个集合，并证明前者是后者的子集来进行。





subtype(A,S,T) = if (S,T) \in A, then
  A
else let A_0 = A \cup {(S,T)} in
  if T = Top, then
    A_0
  else if S = S_1 \times S_2 and T = T_1 \times T_2, then
    let A_1 = subtype(A_0,S_1,T_1) in
      subtype(A_1,S_2,T_2)
  else if S = S_1 - S_2 and T = T_1 - T_2, then
    let A_1 = subtype(A_0,T_1,S_1) in
      subtype(A_1,S_2,T_2)
  else if T = \mu X.T_1, then
    subtype(A_0, S, [X \leftarrow \mu X.T_1]T_1)
  else if S = \mu X.S_1, then
    subtype(A_0, [X \leftarrow \mu X.S_1]S_1, T)
  else
    fail

图 21-4: \(\mu\)-类型的具体子类型算法

后者（命题 21.9.10）。此处的发展基于 Brandt 和 Henglein (1997)。

#### 21.9.1 定义：若 \(\mu\)-类型 S 是 \(\mu\)-类型 T 的自上而下子表达式，记作 S \(\sqsubseteq\) T，当且仅当对 (S, T) 属于以下生成函数的最小不动点：

```
TD(R) = {(T,T) | T \in T_m}
  \cup {(S,T_1 \times T_2) | (S,T_1) \in R}
  \cup {(S,T_1 \times T_2) | (S,T_2) \in R}
  \cup {(S,T_1 - T_2) | (S,T_1) \in R}
  \cup {(S,T_1 - T_2) | (S,T_2) \in R}
  \cup {(S,\mu X.T) | (S,[X \leftarrow \mu X.T]T) \in R}
```

### 21.9.2 练习 [*]: 给出关系 S \(\sqsubseteq\) T 的一组推理规则的等价定义。\(\square\)

从 support_sm 的定义可以容易看出，对于任意 \(\mu\)-类型 S 和 T，support_sm(S, T) 中包含的所有对都由 S 和 T 的自上而下子表达式构成：

### 21.9.3 引理：若 (S', T') \in support_sm(S, T)，则要么 S' \(\sqsubseteq\) S 或 S' \(\sqsubseteq\) T，且要么 T' \(\sqsubseteq\) S 或 T' \(\sqsubseteq\) T。\(\square\)

证明：对 support_sm 的定义进行直接检查即可。\(\square\)

此外，自上而下子表达式关系是传递的：

### 21.9.4 引理：若 S \(\sqsubseteq\) U 且 U \(\sqsubseteq\) T，则 S \(\sqsubseteq\) T。\(\square\)

证明：引理的陈述等价于 \(\forall U, T. U \sqsubseteq T \Rightarrow (\forall S. S \sqsubseteq U \Rightarrow S \sqsubseteq T)\)。换言之，我们需要证明 \(\mu(TD) \sqsubseteq R\)，其中 \(R = \{(U,T) | \forall S. S \sqsubseteq U \Rightarrow S \sqsubseteq T\}\)。根据归纳原理，只需证明 R 是 TD-闭的——即 \(TD(R) \sqsubseteq R\)。假设 \((U,T) \in TD(R)\)。根据 TD 定义中的子句进行情况分析。

- **情况：** \((U,T) = (T,T)\)

显然，\((T,T) \in R\)。

- **情况：** \((U,T) = (U,T_1 \times T_2)\) 且 \((U,T_1) \in R\)

由于 \((U,T_1) \in R\)，对所有 S 必有 \(S \sqsubseteq U \Rightarrow S \sqsubseteq T_1\)。根据 \(\sqsubseteq\) 的定义，对所有 S 也必有 \(S \sqsubseteq U \Rightarrow S \sqsubseteq T_1 \times T_2\)。因此，根据 R 的定义，\((U,T) = (U,T_1 \times T_2) \in R\)。

- 其他情况：

类似。\(\square\)

结合前两个引理，得出引入自上而下子表达式所依据的命题：

### 21.9.5 命题：若 \((S',T') \in reachable_{sm}(S,T)\)，则 S' \(\sqsubseteq\) S 或 S' \(\sqsubseteq\) T，且 T' \(\sqsubseteq\) S 或 T' \(\sqsubseteq\) T。\(\square\)

证明。通过对 reachable_sm 定义的归纳，利用 \(\sqsubseteq\) 的传递性。\(\square\)

reachable_sm(S,T) 的有限性将根据上述命题以及任意 \(\mu\)-类型 U 仅具有有限个自上而下子表达式这一事实（在命题 21.9.11 中）得出。不幸的是，后一事实从 \(\sqsubseteq\) 的定义中并不明显。尝试使用 TD 的定义对 U 进行结构归纳来证明它行不通，因为 TD 的最后一个子句破坏了归纳：要构造 U = \(\mu X.T\) 的子表达式，它引用了一个可能更大的表达式 [X \(\mapsto\) \(\mu X.T]T。

自下而上子表达式这一替代概念通过在计算子表达式之后（而非之前）执行 \(\mu\)-类型对递归变量的替换来避免此问题。这一改变将导致有限性的简单证明。

### 21.9.6 定义：若 \(\mu\)-类型 S 是 \(\mu\)-类型 T 的自下而上子表达式，记作 S \(\le\) T，当且仅当对 (S, T) 属于以下生成函数的最小不动点：

```
BU(R) = { (T, T) | T \in T_m }
  \cup { (S, T_1 \times T_2) | (S, T_1) \in R }
  \cup { (S, T_1 \to T_2) | (S, T_2) \in R }
  \cup { (S, T_1 \to T_2) | (S, T_1) \in R }
  \cup { (S, T_1 \to T_2) | (S, T_2) \in R }
  \cup { (X \mapsto \mu X.T, \mu X.T) | (S, T) \in R }
```

子表达式的这一新定义与旧定义仅在针对以 \(\mu\) 绑定符开头的类型的子句上有所不同。要获得此类类型的自上而下子表达式，我们先展开它，然后收集展开式的子表达式。要获得自下而上子表达式，我们先收集主体的（不一定是闭合的）子表达式，然后通过应用展开替换将它们闭合。

### 21.9.7 练习 [***]: 给出关系 S \(\le\) T 的一组推理规则的等价定义。

表达式仅具有有限个自下而上子表达式这一事实易于证明。

### 21.9.8 引理：对每个 T，集合 {S | S \(\le\) T} 是有限的。

- 证明：对 T 进行直接的结构归纳，利用以下观察结果（它们源自 BU 和 \(\le\) 的定义）：
  - 若 T = Top 或 T = X，则 {S | S \(\le\) T} = {T}；
  - 若 T = T_1 \times T_2 或 T = T_1 \to T_2，则 {S | S \(\le\) T} = {T} \(\cup\) {S | S \(\le\) T_1} \(\cup\) {S | S \(\le\) T_2}；
  - 若 T = \(\mu\)X.T'，则 {S | S \(\le\) T} = {T} \(\cup\) {X \(\mapsto\) T | S \(\le\) T'}。

要证明类型的自下而上子表达式包含其自上而下子表达式，我们需要以下关于自下而上子表达式与替换之间关系的引理。

### 21.9.9 引理：若 S \(\le\) [X \(\mapsto\) Q]T，则要么 S \(\le\) Q，要么存在某个 S'（满足 S' \(\le\) T）使得 S = [X \(\mapsto\) Q]S'。

证明：对 T 进行结构归纳。

- **情况：** T = Top

只有 BU 的自反性子句允许 Top 作为对的右侧元素，因此必有 S = Top。取 S' = Top 即可得到所需结果。

- **情况：** T = Y

若 Y = X，则 S \le [X \mapsto Q]T = Q，所需结果由假设成立。若 Y != X，则 S = [X \mapsto Q]T = Y。只有 BU 的自反性子句能证明此对，因此必有 S = Y。取 S' = Y 即可得到所需结果。

- **情况：** T = T_1 \times T_2

我们有 S \le [X \mapsto Q]T = [X \mapsto Q]T_1 \times [X \mapsto Q]T_2。根据 BU 的定义，S 可以作为此乘积类型的自下而上子表达式的方式有三种。我们逐一考虑。

  - **子情况：** S = [X \mapsto Q]T

则取 S' = T。

  - **子情况：** S \le [X \mapsto Q]T_1

根据归纳假设，要么 S \le Q（在此情况下已完成），要么存在某个 S' \le T_1 使得 S = [X \mapsto Q]S'。后一种替代方案根据 BU 的定义蕴含所需结果 S' \le T_1 \times T_2。

  - **子情况：** S \le [X \mapsto Q]T_2

类似：

- **情况：** T = T_1 \to T_2

与乘积情况类似。

- **情况：** T = \mu Y. T'

我们有 S \le [X \mapsto Q]T = \mu Y.[X \mapsto Q]T'。S 可以作为此 \(\mu\)-类型的自下而上子表达式的方式有两种。

  - **子情况：** S = [X \mapsto Q]T

取 S' = T

  - **子情况：** S = [Y \mapsto \mu Y.[X \mapsto Q]T']S_1 且 S_1 \le [X \mapsto Q]T'

应用归纳假设给出两种可能的替代方案：

    - S_1 \le Q。根据我们对绑定变量名的约定，我们知道 Y \notin FV(Q)，因此必有 Y \notin FV(S_1)。但此时 S = [Y \mapsto \mu Y.[X \mapsto Q]T']S_1 = S_1，故 S \le Q。
    - 存在某个 S_2（满足 S_2 \le T'）使得 S_1 = [X \mapsto Q]S_2。在此情况下，S = [Y \mapsto \mu Y.[X \mapsto Q]T'][X \mapsto Q]S_1 = [Y \mapsto \mu Y.[X \mapsto Q]T'][X \mapsto Q]S_2 = [X \mapsto Q][Y \mapsto \mu Y.T']S_2。取 S' = [Y \mapsto \mu Y.T']S_2 即可得到所需结果。

证明的最后一部分确立了每个 \(\mu\)-类型的自上而下子表达式都可以在其自下而上子表达式中找到。

### 21.9.10 命题：若 S \(\in\) T，则 S \(\le\) T。

证明：我们想要证明 \(\mu TD = \mu BU\)。根据归纳原理，若能证明 \(\mu BU\) 是 TD-闭的——即 \(TD(\mu BU) \in \mu BU\)——则此结论成立。换言之，我们要证明 (A, B) \(\in TD(\mu BU)\) 蕴含 (A, B) \(\in \mu BU = BU(\mu BU)\)。若 TD 中每个可能从 \(\mu BU\) 生成 (A, B) 的子句都有 BU 中对应的子句也从 \(\mu BU\) 生成 (A, B)，则后者成立。对于 TD 中除最后一个子句外的所有子句，这显然成立，因为它们与 BU 中对应的子句完全相同。在最后一个子句中，(A, B) = (S, \(\mu X\).T) \(\in TD(\mu BU)\) 且 (S, [X \(\mapsto\) \(\mu X\).T]T) \(\in \mu BU\)，或等价地，S \(\le\) [X \(\mapsto\) \(\mu X\).T]T。根据引理 21.9.9，要么 S \(\le \mu X\).T，即 (S, \(\mu X\).T) \(\in \mu BU\)（即所需结果），要么存在某个 S'（满足 (S', T) \(\in \mu BU\)）使得 S = [X \(\mapsto\) \(\mu X\).T]S'。后者根据 BU 的最后一个子句蕴含 (S, \(\mu X\).T) \(\in BU(\mu BU) = \mu BU\)。

结合本节确立的事实，得出最终结果。

### 21.9.11 命题：对于任意 \(\mu\)-类型 S 和 T，集合 \(reachable_{sm}(S, T)\) 是有限的。

证明：对于 S 和 T，令 Td 为它们所有自上而下子表达式的集合，Bu 为它们所有自下而上子表达式的集合。根据命题 21.9.5，\(reachable_{sm}(S, T) \subseteq Td \times Bu\)。根据命题 21.9.10，\(Td \times Td \subseteq Bu \times Bu\)。根据引理 21.9.8，后一集合是有限的。因此，\(reachable_{sm}(S, T)\) 是有限的。

### 21.10 旁注：一个指数算法

§21.9 开头介绍的 subtype 算法（图 21-4）可以进一步简化，使其仅返回一个布尔值而非一组新的假设（参见图 21-5）。由此得到的过程 subtype\(^{ec}\) 对应于 Amadio 和 Cardelli 用于检查子类型的算法（1993）。它计算与 subtype 相同的关系，但效率低得多，因为它不在 \(\to\) 和 \(\times\) 情况下的递归调用之间记住子类型关系中的类型对。这一看似无害的更改导致算法递归调用次数激增。而 subtype 进行的递归调用次数与两个参数类型中子表达式总数的平方成正比（通过检查引理 21.9.8 和命题 21.9.11 的证明可以看出），对于 subtype\(^{ec}\) 则是指数级的。





```
subtype^ac(A, S, T) = if (S, T) ∈ A, then true
else let A0 = A ∪ (S, T) in
if T = Top, then true
else if S = S1 × S2 and T = T1 × T2, then
subtype^ac(A0, S1, T1) and
subtype^ac(A0, S2, T2)
else if S = S1 → S2 and T = T1 → T2, then
subtype^ac(A0, S1, T1) and
subtype^ac(A0, S2, T2)
else if S = μX.S1, then
subtype^ac(A0, [X ← μX.S1]S1, T)
else if T = μX.T1, then
subtype^ac(A0, S, [X ← μX.T1]T1)
else false.
```

图21-5: Amadio和Cardelli的子类型算法

subtype^ac的指数行为在以下示例中可以清晰地看到。按如下方式归纳定义类型族Sn和Tn：

- S0 = μX.Top × X
- T0 = μX.Top × (Top × X)
- Sn+1 = μX.X → Sn
- Tn+1 = μX.X → Tn

由于Sn和Tn分别仅包含一个Sn-1和Tn-1的出现，它们的大小（展开缩写后）将是n的线性。然而，检查Sn <: Tn会生成指数推导，如以下递归调用序列所示：

```
subtype^ac(∅, Sn, Tn)
= subtype^ac(A1, Sn → Sn-1, Tn → Tn)
= subtype^ac(A2, Sn → Sn-1, Tn-1 → Tn-1)
= subtype^ac(A3, Tn-1 and subtype^ac(A3, Sn-1, Tn-1)
= subtype^ac(A4, Tn → Tn-1, Sn → Sn-1) and ...
= subtype^ac(A6, Sn, Tn) and subtype^ac(A6, Tn-1, Sn-1) and ...
= etc.,
```

其中：

- A1 = {(Sn, Tn)}
- A2 = A1 ∪ {(Sn → Sn-1, Tn)}
- A3 = A2 ∪ {(Sn → Sn-1, Tn → Tn-1)}
- A4 = A2 ∪ {(Tn, Sn)}
- A5 = A4 ∪ {(Tn → Tn-1, Sn)}
- A6 = A5 ∪ {(Tn → Tn-1, Sn → Sn-1)}.

请注意，初始调用$subtype^{ac}(\varnothing, S_n, T_n)$会导致两个带下划线的相同形式的递归调用，涉及$S_{n-1}$和$T_{n-1}$。这些反过来又各自会产生涉及$S_{n-2}$和$T_{n-2}$的两个递归调用，以此类推。因此递归调用的总数与$2^n$成正比。

### 21.11 同递归类型的子类型

我们在§20.2中提到，某些递归类型的处理采用*同递归*呈现，其中递归类型的折叠和展开由项构造子折叠和展开显式见证。在这样的语言中，$\mu$类型构造子是“刚性”的，其含义是它在类型中的位置会影响属于此类型的项的使用方式。

如果向具有同递归类型的语言添加子类型，$\mu$构造子的刚性也会影响子类型关系。与我们在本章大部分内容中所做的直观“展开到极限，然后进行子类型判断”不同，我们必须直接定义涉及递归类型的子类型规则。

同递归子类型最常见的定义是*Amber规则*——之所以这样称呼，是因为它由Cardelli的Amber语言（1986）推广：

```
\frac{\Sigma, X <: Y \vdash S <: T}{\Sigma \vdash \mu X.S <: \mu Y.T} (S-AMBER)
```

直观地讲，这条规则可以读作：“要在某些假设集合$\Sigma$下证明$\mu X.S$是$\mu Y.T$的子类型，只需在额外假设$X <: Y^{14}$下证明$S <: T$即可。这里的$\Sigma$只是递归变量对的集合，记录了已经考虑过的递归类型对。这些假设由另一条子类型规则使用

```
\frac{(X <: Y) \in \Sigma}{\Sigma \vdash X <: Y} (S-ASSUMPTION)
```

如果我们当前正在假设它，这允许我们得出$X <: Y$的结论。

实际上，将这两条规则添加到第16章的常规子类型算法中（并扩展其他规则，使它们将$\Sigma$从前提传递到结论），会产生一个行为有点类似于图21-5中的$subtype^{ac}$算法的算法，其中$\Sigma$扮演$A$的角色。区别在于：(1) 我们仅在递归类型同时出现在$<$:的*两边*时才“展开”它们，并且(2) 我们不将递归类型替换到其主体中（我们只是将它们作为变量保留），这使得很容易看出该算法会终止。

4. 请注意，与大多数涉及两边绑定构造的规则（如图26-1中的S-All）不同，此规则要求在应用规则之前将绑定变量X和Y重命名为不同的变量。

名义类型系统（如Featherweight Java，第19章）中发现的子类型规则与Amber规则密切相关。

- 21.11.1 练习 [推荐，★★]：找到递归类型S和T，使得使用等递归定义时S <: T，但使用Amber规则时不成立。□

### 21.12 注释

本章基于Gapeyev、Levin和Pierce（2000）的一篇教程文章。关于栮归的背景知识可以在Barwise和Moss的《恶性圈》（1996）、Gordon关于栮归和函数式编程的教程（1995）以及Milner和Tofte关于编程语言语义中栮归的说明性文章（1991a）中找到。关于单调函数和不动点的基本信息，请参见Aczel（1977）和Davey和Priestley（1990）。

计算机科学中栮归证明方法的使用可以追溯到20世纪70年代，例如Milner（1980）和Park（1981）在并发方面的工作；另请参见Arbib和Manes关于自动机理论中对偶性的范畴讨论（1975）。但是，数学家早就熟悉以其对偶“co-”形式使用归纳，例如在通用代数和范畴论中得到了明确发展。Aczel关于非良基集的开创性著作（1988）包括一份简短的历史调查。

Amadio和Cardelli（1993）给出了递归类型的第一个子类型算法。他们的论文定义了三种关系：无限树之间的包含关系、检查μ类型之间子类型的算法，以及定义为一组声明性推理规则的最小不动点的μ类型之间的自反子类型关系；这些关系被证明是等价的，并与基于部分等价关系的模型构造相关联。未使用栮归；相反，为了推理无限树，引入了无限树的有限近似概念。这一概念在许多证明中起着关键作用。

Brandt和Henglein（1997）揭示了Amadio和Cardelli系统的底层栮归性质，给出了子类型关系的一个新的归纳公理化，该公理化相对于Amadio和Cardelli的系统是健全且完备的。该公理化的所谓ARROW/FIX规则体现了系统的栮归性。该论文描述了一种为自然由栮归定义的关系推导归纳公理化的一般方法，并给出了子类型算法终止的详细证明。本章的§21.9密切遵循后者证明。Brandt和Henglein确定其算法的复杂度为O(n²)。

Kozen、Palsberg和Schwartzbach（1993）通过观察正则递归类型对应于带标签状态的自动机，得出了一个优雅的二次子类型算法。他们定义了两个自动机的乘积，产生一个常规字词自动机，当且仅当原始自动机对应的类型不在子类型关系中时接受该字词。现在，线性时间空性测试解决了子类型问题。这一事实，加上乘积构造的二次复杂度和从类型到自动机的线性时间转换，使得总体复杂度为二次。

Hosoya、Vouillon和Pierce（2001）使用相关的自动机理论方法，将递归类型（带并集）与树自动机相关联，用于针对XML处理应用调优的子类型算法。

Jim和Palsberg（1999）处理了具有子类型和递归类型的语言的类型重构（参见第22章）。与我们在本章中所做的一样，他们采用了无限树上子类型关系的栮归观点，并将子类型检查算法作为从给定类型对构建最小模拟（即，按我们的术语，一致集合）的过程来动机。他们定义了类型上关系的一致性和P1-闭包概念，这些概念对应于我们的一致性和可达集合。





## 第五部分

## 多态

## 22 类型重构

The typechecking algorithms for the calculi we have seen so far all depend on explicit type annotations—in particular, they require that lambda-abstractions be annotated with their argument types. In this chapter, we develop a more powerful type reconstruction algorithm, capable of calculating a principal type for a term in which some or all of these annotations are left unspecified. Related algorithms lie at the heart of languages like ML and Haskell. Combining type reconstruction with other language features is often a somewhat delicate matter. In particular, both records and subtyping pose significant challenges. To keep things simple, we consider type reconstruction here only for simple types; §22.8 gives some starting points for further reading on other combinations.

迄今为止我们所见的演算的类型检查算法都依赖于显式类型注解——特别是，它们要求lambda抽象标注其参数类型。在本章中，我们开发一种更强大的类型重构算法，能够为那些部分或全部注解未指定的术语计算主类型。相关算法是ML和Haskell等语言的核心。将类型重构与其他语言特性结合通常是一件有些微妙的事情。特别是，记录和子类型都带来重大挑战。为保持简单，此处我们仅针对简单类型考虑类型重构；§22.8为其他组合的进一步阅读提供了一些起点。

### 22.1 类型变量与替换

In some of the calculi in previous chapters, we have assumed that the set of types includes an infinite collection of uninterpreted base types (§11.1). Unlike interpreted base types such as Bool and Nat, these types come with no operations for introducing or eliminating terms; intuitively, they are just placeholders for some particular types whose exact identity we do not care about. In this chapter, we will be asking questions like “if we instantiate the placeholder X in the term t with the concrete type Bool, do we obtain a type-term?” In other words, we will treat our uninterpreted base types as type variables, which can be substituted or instantiated with other types.

在前面章节中的某些演算中，我们假设类型集合包含无限多个未解释的基础类型（§11.1）。与Bool和Nat等已解释基础类型不同，这些类型不附带用于引入或消除术语的操作；直观地说，它们只是某些我们不关心其确切身份的特定类型的占位符。在本章中，我们将提出诸如“如果我们用具体类型Bool实例化术语t中的占位符X，是否得到一个类型正确的术语？”之类的问题。换句话说，我们将把未解释的基础类型视为类型变量，它们可以被其他类型替换或实例化。

For the technical development in this chapter, it is convenient to separate the operation of substituting types for type variables into two parts: describing a mapping σ from type variables to types, called a type substitution; and applying this mapping to a particular type T to obtain an instance \(\sigma T\). For example, we might define \(\sigma = [X \leftarrow \text{Bool}]\) and then apply \(\sigma\) to the type \(X \leftarrow X\) to obtain \(\sigma(X \leftarrow X) = \text{Bool} \leftarrow \text{Bool}\).

为便于本章的技术发展，将替换类型变量的类型操作分为两部分很方便：描述一个从类型变量到类型的映射σ，称为类型替换；以及将此映射应用于特定类型T以获得一个实例\(\sigma T\)。例如，我们可以定义\(\sigma = [X \leftarrow \text{Bool}]\)，然后将\(\sigma\)应用于类型\(X \leftarrow X\)以获得\(\sigma(X \leftarrow X) = \text{Bool} \leftarrow \text{Bool}\)。

The system studied in this chapter is the simply typed lambda-calculus (Figure 9-1) with booleans (8-1), numbers (8-2), and an infinite collection of base types (11-1). The corresponding OCaml implementations are recon and fullrecon.

本章研究的系统是带有布尔值（8-1）、数字（8-2）和无限基础类型集合（11-1）的简单类型lambda演算（图9-1）。相应的OCaml实现是recon和fullrecon。

#### 22.1.1 定义

Formally, a type substitution (or just substitution, when it's clear that we're talking about types) is a finite mapping from type variables to types.

形式上，类型替换（或简称替换，当上下文清楚我们讨论的是类型时）是从类型变量到类型的有限映射。

For example, we write \([X \leftarrow T, Y \leftarrow U]\) for the substitution that associates X with T and Y with U. We write \(\text{dom}(\sigma)\) for the set of type variables appearing on the left-hand sides of pairs in \(\sigma\), and \(\text{range}(\sigma)\) for the set of types appearing on the right-hand sides. Note that the same variable may occur in both the domain and the range of a substitution. Like term substitutions, the intention in such cases is that all the clauses of the substitution are applied simultaneously: for example, \([X \leftarrow \text{Bool}, Y \leftarrow X]\) maps X to Bool and Y to X, not \(\text{Bool} \leftarrow \text{Bool}\).

例如，我们写\([X \leftarrow T, Y \leftarrow U]\)表示将X与T、Y与U关联的替换。我们写\(\text{dom}(\sigma)\)表示\(\sigma\)中各对左侧出现的类型变量集合，\(\text{range}(\sigma)\)表示各对右侧出现的类型集合。注意，同一个变量可能同时出现在替换的定义域和值域中。与术语替换一样，在这些情况下，其意图是替换的所有子句同时应用：例如，\([X \leftarrow \text{Bool}, Y \leftarrow X]\)将X映射到Bool，Y映射到X，而不是\(\text{Bool} \leftarrow \text{Bool}\)。

Application of a substitution to a type is defined in the obvious way:

```
\sigma(X) = \begin{cases} T & \text{if } (X \leftarrow T) \in \sigma \\ X & \text{if } X \text{ is not in the domain of } \sigma \end{cases}
\sigma(\text{Nat}) = \text{Nat}
\sigma(\text{Bool}) = \text{Bool}
\sigma(T_1 \leftarrow T_2) = \sigma T_1 \leftarrow \sigma T_2
```

Note that we do not need to make any special provisions to avoid variable capture during type substitution, because there are no constructs in the language of type expressions that bind type variables. (We'll get to these in Chapter 23.)

请注意，在类型替换期间我们不需要做任何特殊安排来避免变量捕获，因为类型表达式语言中没有绑定类型变量的构造。（我们将在第23章讨论这些内容。）

Type substitution is extended pointwise to contexts by defining

```
\text{Type}(\sigma[X_1:T_1, \dots, X_n:T_n]) = (\sigma[X_1:T_1, \dots, X_n:\sigma T_n]).
```

Similarly, a substitution is applied to a term t by applying it to all types appearing in annotations in t.

同样，替换通过将其应用于术语t中出现在注解中的所有类型来应用于术语t。

If \(\sigma\) and \(\gamma\) are substitutions, we write \(\sigma \circ \gamma\) for the substitution formed by composing them as follows:

```
\sigma \circ \gamma = \left[ \begin{array}{ll} X \leftarrow \sigma(T) & \text{for each } (X \leftarrow T) \in \gamma \\ X \leftarrow T & \text{for each } (X \leftarrow T) \in \sigma \text{ with } X \notin \text{dom}(\gamma) \end{array} \right]
```

Note that \((\sigma \circ \gamma)S = \sigma(\gamma S)\).

请注意，\((\sigma \circ \gamma)S = \sigma(\gamma S)\)。

A crucial property of type substitutions is that they preserve the validity of typing statements: if a term involving variables is well typed, then so are all of its substitution instances.

类型替换的一个关键属性是它们保持类型声明的有效性：如果涉及变量的术语类型正确，那么它的所有替换实例也都是类型正确的。

### 22.1.2 定理 [类型替换下的类型保持]

If \(\sigma\) is any type substitution and \(\Gamma \vdash t : T\), then \(\sigma \Gamma \vdash \sigma t : \sigma T\).

如果\(\sigma\)是任意类型替换且\(\Gamma \vdash t : T\)，则\(\sigma \Gamma \vdash \sigma t : \sigma T\)。

Proof: Straightforward induction on typing derivations.

证明：对类型推导进行简单归纳。

### 22.2 类型变量的两种观点

Suppose that t is a term containing type variables and Γ is an associated context (possibly also containing type variables). There are two quite different questions that we can ask about t:

假设t是包含类型变量的术语，Γ是相关上下文（也可能包含类型变量）。关于t，我们可以提出两个截然不同的问题：

- “Are all substitution instances of t well typed?” That is, for every σ, do we have σΓ ⊢ σt : T for some T?
- “Is some substitution instance of t well typed?” That is, can we find a σ such that σΓ ⊢ σt : T for some T?

- “t的所有替换实例是否类型正确？”也就是说，对于每个σ，是否存在某个T使得σΓ ⊢ σt : T？
- “t的某个替换实例是否类型正确？”也就是说，我们能否找到一个σ，使得存在某个T满足σΓ ⊢ σt : T？

According to the first view, type variables should be held abstract during typechecking, thus ensuring that a well-typed term will behave properly no matter what concrete types are later substituted for its type variables. For example, the term

```
Λf:X→X. Λa:X. f (f a);
```

has type (X→X)→X→X, and, whenever we replace X by a concrete type T, the instance

```
Λf:T→T. Λa:T. f (f a);
```

is well typed. Holding type variables abstract in this way leads us to parametric polymorphism, where type variables are used to encode the fact that a term can be used in many concrete contexts with different concrete types. We will return to parametric polymorphism later in this chapter (in §22.7) and, in more depth, in Chapter 23.

根据第一种观点，类型变量在类型检查期间应保持抽象，从而确保类型正确的术语无论以后用什么具体类型替换其类型变量，都能表现正确。例如，术语

```
Λf:X→X. Λa:X. f (f a);
```

具有类型(X→X)→X→X，并且，每当我们用具体类型T替换X时，实例

```
Λf:T→T. Λa:T. f (f a);
```

是类型正确的。以这种方式保持类型变量抽象引导我们进入参数多态，其中类型变量用于编码这样一个事实：一个术语可以在许多具有不同具体类型的具体上下文中使用。我们将在本章后面（§22.7）以及更深入地在第23章中回到参数多态。

On the second view, the original term t may not even be well typed; what we want to know is whether it can be instantiated to a well typed term by choosing appropriate values for some of its type variables. For example, the term

```
Λf:Y. Λa:X. f (f a);
```

is not typable as it stands, but if we replace Y by Nat→Nat and X by Nat, we obtain

```
Λf:Nat→Nat. Λa:Nat. f (f a);
```

of type (Nat→Nat)→Nat→Nat. Or, if we simply replace Y by X→X, we obtain the term

```
Λf:X→X. Λa:X. f (f a);
```

which is well typed even though it contains variables. Indeed, this term is a most general instance of \(\lambda f:Y. \lambda a:X. f (f a)\), in the sense that it makes the smallest commitment about the values of type variables that yields a well-typed term.

根据第二种观点，原始术语t可能甚至不是类型正确的；我们想知道的是，是否可以通过为其某些类型变量选择适当值将其实例化为类型正确的术语。例如，术语

```
Λf:Y. Λa:X. f (f a);
```

按原样是不可类型化的，但如果我们用Nat→Nat替换Y，用Nat替换X，我们得到

```
Λf:Nat→Nat. Λa:Nat. f (f a);
```

类型为(Nat→Nat)→Nat→Nat。或者，如果我们简单地用X→X替换Y，我们得到术语

```
Λf:X→X. Λa:X. f (f a);
```

它是类型正确的，尽管它包含变量。确实，这个术语是\(\lambda f:Y. \lambda a:X. f (f a)\)的最一般实例，其意义在于它对类型变量的值做出了产生类型正确术语所需的最小承诺。

Looking for valid instantiations of type variables leads to the idea of type reconstruction (sometimes called type inference), in which the compiler helps fill in type information that has been left out by the programmer. In the limit, we may, as in ML, allow the programmer to leave out all type annotations and write in the syntax of the bare, untyped lambda-calculus. During parsing, we annotate each bare lambda-abstraction \(\lambda x.t\) with a type variable, \(\lambda x:X.t\), choosing X to be different from the type variables on all the other abstractions in the program. We then perform type reconstruction to find the most general values for all these variables that make the term typecheck. (This story becomes a little more complicated in the presence of ML's let-polymorphism; we return to this in §22.6 and §22.7.)

寻找类型变量的有效实例化引出了类型重构（有时称为类型推断）的概念，其中编译器帮助填补程序员遗漏的类型信息。在极端情况下，我们可以像在ML中那样，允许程序员省略所有类型注解，并使用无类型lambda演算的裸语法进行编写。在解析期间，我们用类型变量标注每个裸lambda抽象\(\lambda x.t\)，即\(\lambda x:X.t$，选择X与程序中所有其他抽象上的类型变量不同。然后我们执行类型重构，为所有这些变量找到使术语类型检查通过的最一般值。（在存在ML的let-多态时，这个故事会变得稍微复杂一些；我们将在§22.6和§22.7中回到此问题。）

To formalize type reconstruction, we will need a concise way of talking about the possible ways that type variables can be substituted by types, in a term and its associated context, to obtain a valid typing statement.¹

为了形式化类型重构，我们需要一种简洁的方式来谈论类型变量在术语及其相关上下文中可以被类型替换的可能方式，以获得有效的类型声明。¹

#### 22.2.1 定义

Let \(\Gamma\) be a context and t a term. A solution for \((\Gamma, t)\) is a pair \((\sigma, T)\) such that \(\sigma \vdash \sigma t : T\). \(\square\)

设Γ为上下文，t为术语。\((\Gamma, t)\)的一个解是一对\((\sigma, T)\)，使得\(\sigma \vdash \sigma t : T\)。\(\square\)

### 22.2.2 示例

Let \(\Gamma = f:X; a:Y\) and \(t = f a\). Then
(X ← Y←Nat, Nat)   ((X ← Y←Z, Z)
((X ← Y ← Z, Nat ← Nat), Z)   ((X ← Y ← Nat←Nat), Nat←Nat)
((X ← Nat←Nat, Y ← Nat), Nat←Nat)
are all solutions for \((\Gamma, t)\). \(\square\)

设\(\Gamma = f:X; a:Y\)且\(t = f a\)。那么
(X ← Y←Nat, Nat)   ((X ← Y←Z, Z)
((X ← Y ← Z, Nat ← Nat), Z)   ((X ← Y ← Nat←Nat), Nat←Nat)
((X ← Nat←Nat, Y ← Nat), Nat←Nat)
都是\((\Gamma, t)\)的解。\(\square\)

### 22.2.3 练习 [★]

Find three different solutions for the term
\(\lambda x:X. \lambda y:Y. \lambda z:Z. (x z) (y z)\).
in the empty context. \(\square\)

在空上下文中，为术语
\(\lambda x:X. \lambda y:Y. \lambda z:Z. (x z) (y z)\).
找出三个不同的解。\(\square\)

1. There are other ways of setting up these basic definitions. One is to use a general mechanism called existential unificands, due to Kfoury and Jounnoud (1990), instead of all the individual freshness conditions in the constraint generation rules in Figure 22-1. Another possible improvement, employed by Rémy (1992a, 1992b, long version 1998, Chapter 5), is to treat typing statements themselves as unificands; we begin with a triple \((\Gamma, t, T)\), where all three components may contain type variables, and look for substitutions \(\sigma\) such that \(\sigma \vdash \sigma t : \sigma(T)\), i.e., substitutions that unify the schematic typing statement \(\Gamma \vdash t : T\).

1. 设置这些基本定义还有其他方法。一种是使用一种称为存在性统一项的一般机制，由Kfoury和Jounnoud（1990）提出，代替图22-1中的约束生成规则中的所有单独新鲜条件。另一种可能的改进，由Rémy（1992a, 1992b，长版本1998，第5章）采用，是将类型声明本身视为统一项；我们从一个三元组\((\Gamma, t, T)\)开始，其中所有三个组件都可能包含类型变量，并寻找替换\(\sigma\)，使得\(\sigma \vdash \sigma t : \sigma(T)\)，即统一图式类型声明\(\Gamma \vdash t : T\)的替换。





### 22.3 基于约束的类型

我们现在介绍一个算法，给定一个术语 t 和一个上下文 \(\Gamma\)，计算一组约束——类型表达式之间的等式（可能涉及类型变量）——这些约束必须被 \((\Gamma \vdash t)\) 的任何解满足。该算法背后的直觉与普通类型检查算法基本相同；唯一的区别是，它不再是 *检查* 约束，而只是 *记录* 它们以供后续考虑。例如，当给定一个应用 \(t_1 t_2\) 且 \(\Gamma \vdash t_1 : T_1\) 和 \(\Gamma \vdash t_2 : T_2\) 时，它不再检查 \(t_1\) 是否具有形式 \(T_2 \to T_{12}\) 并将 \(T_{12}\) 作为应用的类型返回，而是选择一个新的类型变量 X，记录约束 \(T_1 = T_2 \to X\)，并将 X 作为应用的类型返回。

#### 22.3.1 定义：约束集 C 是一组方程 \(\{S_i = T_i\}_{i \in I_n}\)。

如果替换实例 \(\sigma S\) 和 \(\sigma T\) 相同，则称替换 \(\sigma\) *统一* 方程 \(S = T\)。如果 \(\sigma\) 统一 C 中的每个方程，则称 \(\sigma\) *统一*（或 *满足*）C。

### 22.3.2 定义：约束类型关系 \(\Gamma \vdash t : T \mid_X C\) 由图 22-1 中的规则定义。非正式地，\(\Gamma \vdash t : T \mid_X C\) 可读作“在约束 C 满足的条件下，术语 t 在假设 \(\Gamma\) 下具有类型 T”。在规则 T-APP 中，我们用 FV(T) 表示 T 中提到的所有类型变量的集合。

X 下标用于跟踪每个子推导中引入的类型变量，并确保在不同子推导中创建的新变量实际上是不同的。在第一次阅读规则时，忽略这些下标以及所有涉及它们的前提可能会有所帮助。在下一次阅读时，请注意，这些注释和前提确保两件事。首先，每当某个推导的最终规则选择一个类型变量时，它必须不同于子推导中选择的任何变量。其次，每当一条规则涉及两个或多个子推导时，这些子推导选择的变量集必须不相交。另外，请注意，这些条件永远不会阻止我们为给定术语构建 *某个* 推导；它们只是阻止我们构建一个在两个不同位置将同一变量用作“新”的推导。由于类型变量名称的供应是无限的，我们总能找到满足新鲜性要求的方法。

从下往上读，约束类型规则确定了一个直接的过程：给定 \(\Gamma\) 和 t，计算 T 和 C（以及 X），使得 \(\Gamma \vdash t : T \mid_X C\)。然而，与简单类型 lambda 演算的普通类型算法不同，这个算法永远不会失败，也就是说，对于每个 \(\Gamma\) 和 t，总存在一些 T 和 C 使得 \(\Gamma \vdash t : T \mid_X C\)，而且 T 和 C 由 \(\Gamma\) 和 t 唯一确定。（严格

(CT-VAR)
x:T ∈ Γ
----------------
Γ ⊢ x : T | {}

(CT-ABS)
Γ, x:T₁ ⊢ t₂ : T₂ | C
---------------------------------
Γ ⊢ λx:T₁.t₂ : T₁ → T₂ | C

(CT-APP)
Γ ⊢ t₁ : T₁ | C₁   Γ ⊢ t₂ : T₂ | C₂
X₁ ∩ X₂ = X₁ ∩ FV(T₂) = X₂ ∩ FV(T₁) = ∅
X ∉ X₁, X₂, T₁, T₂, C₁, C₂, t₁, t₂
C' = C₁ ∪ C₂ ∪ {T₁ = T₂ → X}
-----------------------------------------------------------
Γ ⊢ t₁ t₂ : X | X₁ ∪ X₂ ∪ {X} ∪ C'

(CT-ZERO)
Γ ⊢ 0 : Nat | {}

(CT-SUCC)
Γ ⊢ t₁ : T | X C
C' = C ∪ {T = Nat}
----------------
Γ ⊢ succ t₁ : Nat | X C'

(CT-PRED)
Γ ⊢ t₁ : T | X C
C' = C ∪ {T = Nat}
----------------
Γ ⊢ pred t₁ : Nat | X C'

(CT-ISZERO)
Γ ⊢ t₁ : T | X C
C' = C ∪ {T = Nat}
----------------
Γ ⊢ iszero t₁ : Bool | X C'

(CT-TRUE)
Γ ⊢ true : Bool | {}

(CT-FALSE)
Γ ⊢ false : Bool | {}

(CT-IF)
Γ ⊢ t₁ : T₁ | C₁   Γ ⊢ t₂ : T₂ | C₂   Γ ⊢ t₃ : T₃ | C₃
X₁, X₂, X₃ nonoverlapping
C' = C₁ ∪ C₂ ∪ C₃ ∪ {T₁ = Bool, T₂ = T₃}
-----------------------------------------------------------
Γ ⊢ if t₁ then t₂ else t₃ : T₂ | X₁ ∪ X₂ ∪ X₃ ∪ C'

图 22-1：约束类型规则

) 说话，该算法只有在我们将其视为“模新名称选择”时才是确定性的。我们将在练习 22.3.9 中回到这一点。

为了在后续讨论中简化记法，我们有时省略 X 并只写 Γ ⊢ t : T | C。

- 22.3.3 练习 [* -]：构建一个约束类型推导，其结论为

⊢ λx:X. λy:Y. λz:Z. (x z) (y z) : S |_X C

对于某些 S、X 和 C。

约束类型关系的思想是，给定一个术语 t 和一个上下文 Γ，我们可以先收集 t 要具有类型必须满足的约束 C，以及一个与 C 共享变量的结果类型 S，该类型用这些变量来描述 t 的可能类型，从而检查 t 是否在 Γ 下可类型化。然后，要为 t 找到解，我们只需查找满足 C（即使 C 中的所有方程变为恒等式）的替换 σ；对于每个这样的 σ，类型 σS 都是 t 的一个可能类型。如果我们发现没有替换满足 C，那么我们知道 t 无法以这种方式实例化以使其可类型化。

例如，算法为术语 t = λX:X→Y. X 生成的约束集是 {Nat→Z = X→Y}，相关的结果类型是 (X→Y)→Z。替换 σ = [X ↦ Nat, Z ↦ Bool, Y ↦ Bool] 将方程 Nat→Z = X→Y 变为恒等式，因此我们知道 σ((X→Y)→Z)，即 (Nat→Bool)→Bool，是 t 的一个可能类型。

以下定义正式地捕捉了这一思想。

### 22.3.4 定义：假设 Γ ⊢ t : S | C。对 (Γ, t, S, C) 的解是一对 (σ, T)，使得 σ 满足 C 且 σ S = T。

查找统一给定约束集 C 的替换的算法问题将在下一节中讨论。不过，首先我们应该检查我们的约束类型算法在某种意义上是否与原始的声明性类型关系对应。

给定上下文 Γ 和术语 t，我们有两种不同的方式来描述在 Γ 和 t 中实例化类型变量以产生有效类型化的可能方式：

- 1. [声明性] 按照定义 22.2.1 的意义，作为 (Γ, t) 的所有解的集合；或
- 2. [算法性] 通过约束类型关系，找到 S 和 C 使得 Γ ⊢ t : S | C，然后取 (Γ, t, S, C) 的解的集合。

我们分两步展示这两种描述的等价性。首先，我们表明 (Γ, t, S, C) 的每个解也是 (Γ, t) 的一个解（定理 22.3.5）。然后，我们表明 (Γ, t) 的每个解都可以 *扩展* 为 (Γ, t, S, C) 的一个解（定理 22.3.7），方法是为约束生成引入的类型变量赋值。

### 22.3.5 定理（约束类型的健全性）：假设 Γ ⊢ t : S | C。如果 (σ, T) 是 (Γ, t, S, C) 的一个解，那么它也是 (Γ, t) 的一个解。

对于论证的这个方向，新变量集 X 是次要的，可以省略。

证明：通过对给定的 Γ ⊢ t : S | C 的约束类型推导进行归纳，按所使用的最后一条规则进行情况分析。

```
Case CT-VAR: t = x x:S ∈ Γ C = {}
```

已知 (σ, T) 是 (Γ, t, S, C) 的一个解；由于 C 为空，这仅意味着 σ S = T。然后，根据 T-VAR，我们立即得到 σΓ ⊢ x : T，如所要求。

情况 CT-ABS：t = λx:T₁.t₂，S = T₁ → S₂，Γ, x:T₁ ⊢ t₂ : S₂ | C
已知 (σ, T) 是 (Γ, t, S, C) 的一个解，即 σ 统一 C 且 T = σS = σT₁ → σS₂。因此 (σ, σS₂) 是 (Γ, t₂, S₂, C) 的一个解。根据归纳假设，(σ, S₂) 是 ((Γ, x:T₁), t₂) 的一个解，即 σΓ, x:σT₁ ⊢ σt₂ : σS₂。根据 T-ABS，σΓ ⊢ λx:σT₁.σt₂ : σT₁ → σS₂ = σ(T₁ → S₂) = T，如所要求。

情况 CT-APP：t = t₁ t₂，S = X
Γ ⊢ t₁ : S₁ | C₁   Γ ⊢ t₂ : S₂ | C₂ C = C₁ ∪ C₂ ∪ {S₁ = S₂ → X}
根据定义，σ 统一 C₁ 和 C₂ 且 σS₁ = σ(S₂ → X)。因此 (σ, σS₁) 和 (σ, σS₂) 分别是 (Γ, t₁, S₁, C₁) 和 (Γ, t₂, S₂, C₂) 的解，归纳假设给出 σΓ ⊢ σt₁ : σS₁ 和 σΓ ⊢ σt₂ : σS₂。但是，由于 σS₁ = σS₂ → σX，我们有 σΓ ⊢ σt₁ : σS₂ → σX，并且根据 T-APP，σΓ ⊢ σ(t₁ t₂) : σX = T。

其他情况：类似。\(\square\)

约束类型相对于普通类型关系的完备性论证稍微微妙一些，因为我们必须小心处理新名称。

### 22.3.6 定义：写 \(\sigma \backslash X\) 表示对 X 中所有变量未定义、否则表现如 \(\sigma\) 的替换。\(\square\)

### 22.3.7 定理（约束类型的完备性）：假设 \(\Gamma \vdash t : S |_X C\)。如果 \((\sigma, T)\) 是 \((\Gamma, t)\) 的一个解且 \(dom(\sigma) \cap X = \emptyset\)，那么存在 \((\Gamma, t, S, C)\) 的某个解 \((\sigma', T)\)，使得 \(\sigma' \backslash X = \sigma\)。\(\square\)

证明。通过对给定的约束类型推导进行归纳。

情况 CT-VAR：t = x，x : S ∈ Γ
从 (σ, T) 是 (Γ, x) 的解这一假设出发，类型关系的反演引理（9.3.1）告诉我们 T = σS。但随后 (σ, T) 也是 (Γ, x, S, {}) 的一个解。

情况 CT-ABS：t = λx:T₁.t₂，Γ, x:T₁ ⊢ t₂ : S₂ |_X C，S = T₁ → S₂
从 (σ, T) 是 (Γ, λx:T₁.t₂) 的解这一假设出发，类型关系的反演引理得出 σΓ, x:σT₁ ⊢ σt₂ : T₂ 且 T = σT₁ → T₂，其中 T₂ 为某个类型。根据归纳假设，存在 ((Γ, x:T₁), t₂, S₂, C) 的一个解 (σ', T₂)，使得 σ' \ X 与 σ 一致。现在，X 不能包含 T₁ 中的任何类型变量。因此 σ' T₁ = σ T₁，且 σ'(S) = σ'(T₁ → S₂) = σ' T₁ → σ' S₂ = σ T₁ → T₂ = T。由此可见，(σ', T) 是 (Γ, (λx:T₁.t₂), T₁ → S₂, C) 的一个解。





```
Case CT-APP: t = t₁ t₂   Γ ⊢ t₁ : S₁ | X₁ C₁   Γ ⊢ t₂ : S₂ | X₂ C₂
X₁ ∩ X₂ = ∅
X₁ ∩ FV(S₂) = ∅
X₂ ∩ FV(S₁) = ∅
X not mentioned in X₁, X₂, S₁, S₂, C₁, C₂
S = X = X₁ ∪ X₂ ∪ {X}   C = C₁ ∪ C₂ ∪ {S₁ = S₂ → X}
```

从假设 (σ, T) 是 (Γ, t₁ t₂) 的解出发，类型关系的反演引理得出 σT ⊢ σt₁ : T₁ → T 和 σT ⊢ σt₂ : T₁。根据归纳假设，存在 (Γ, t₁, S₁, C₁) 的解 (σ₁, T₁ → T) 和 (Γ, t₂, S₂, C₂) 的解 (σ₂, T₁)，且 σ₁(X₁) = σ = σ₂(X₂)。我们必须展示一个替换 σ'，使得：(1) σ' X 与 σ 一致；(2) σ' X = X；(3) σ' 统一 C₁ 和 C₂；并且 (4) σ' 统一 (S₁ = S₂ → X)，即 σ' S₁ = σ' S₂ → σ' X。定义 σ' 如下：

```
σ' = 
⎧ Y → U if Y ∉ X and (Y − U) ∈ σ,
⎪ Y₁ → U₁ if Y₁ ∈ X₁ and (Y₁ − U₁) ∈ σ₁,
⎪ Y₂ → U₂ if Y₂ ∈ X₂ and (Y₂ − U₂) ∈ σ₂,
⎩ X → T
```

条件 (1) 和 (2) 显然满足。(3) 得到满足，因为 X₁ 和 X₂ 不重叠。要检查 (4)，首先注意关于新鲜性的边界条件保证 FV(S₁) ∩ (X₂ ∪ {X}) = ∅，因此 σ'S₁ = σ₁S₁。现在按如下计算：σ'S₁ = σ₁S₁ = T₁ → T = σ₂S₂ → T = σ'S₂ → σ'X = σ'(S₂ → X)。

- 其他情况：
- 类似。

### 22.3.8 推论：假设 Γ ⊢ t : S | C。存在 (Γ, t) 的解当且仅当存在 (Γ, t, S, C) 的解。

证明。由定理 22.3.5 和 22.3.7 得证。

### 22.3.9 练习 [推荐，***]：

在生产编译器中，规则 CT-APP 中对新鲜类型变量名的非确定性选择通常会被替换为对一个函数的调用，该函数每次被调用时生成一个新的类型变量——该变量不同于该函数曾生成的所有其他变量，也不同于正在检查的上下文或项中显式提及的所有类型变量。由于此类全局“gensym”操作通过对隐藏全局变量的副作用来工作，因此在形式上难以推理。然而，我们可以通过将一串未使用的变量名贯穿到约束生成规则中，以一种相当准确且在数学上更易处理的方式来模拟其行为。

设 F 表示一串不同的类型变量名。那么，不再写 Γ ⊢ t : T | C 表示约束生成关系，而是写 Γ ⊢F t : T | F C，其中 Γ、F 和 t 是算法的输入，T、F' 和 C 是输出。每当算法需要一个新鲜类型变量时，它取 F 的首元素，并将 F 的其余部分作为 F' 返回。

写出该算法的规则。证明它们在适当意义上与原始约束生成规则等价。□

### 22.3.10 练习 (推荐，**)：在 ML 中实现练习 22.3.9 的算法。使用数据类型

```
type ty =
  TyBool
| TyArr of ty * ty
| TyId of string
| TyNat
```

用于类型，以及

```
type constr = (ty * ty) list
```

用于约束集。你还需要一种表示无限新鲜变量名序列的方法。实现此目的的方法有很多；下面是一种使用递归数据类型的较直接方法：

```
type nextvar = NextVar of string * uvar generator
and uvar generator = unit -> nextvar
```

```
let uvar gen =
  let rec f n () = NextVar("?X_" ^ string_of_int n, f (n+1))
  in f 0
```

也就是说，uvar gen 是一个函数，当以参数 () 调用时，它返回形式为 NextVar(x, f) 的值，其中 x 是一个新鲜类型变量名，f 是另一个形式相同的函数。□

### 22.3.11 练习 [**]：展示如何扩展约束生成算法以处理一般递归函数定义（§11.11）。□

### 22.4 统一

为了计算约束集的解，我们使用 Hindley (1969) 和 Milner (1978) 提出的想法，即使用统一 (Robinson, 1971) 来检查解集是否非空，如果是，则找到一个“最佳”元素，其含义是所有解都可以直接从此元素生成。

```
unify(C) =
if C = ∅, then [ ]
else let {S = T} ∪ C' = C in
if S = T
then unify(C')
else if S = X and X ∉ FV(T)
then unify([X → T]C') ◦ [X → T]
else if T = X and X ∉ FV(S)
then unify([X → S]C') ◦ [X → S]
else if S = S₁ → S₂ and T = T₁ → T₂
then unify(C' ∪ {S₁ = T₁, S₂ = T₂})
else
fail
```

图 22-2：统一算法

#### 22.4.1 定义：如果存在某个替换 γ 使得 σ' = γ ◦ σ，则称替换 σ 不如替换 σ' 具体（或更一般），记作 σ ⊑ σ'。

### 22.4.2 定义：约束集 C 的主统一子（有时也称为最一般统一子）是一个满足 C 的替换 σ，并且对于每个满足 C 的替换 σ' 都有 σ ⊑ σ'。

### 22.4.3 练习 [*]：写出下列约束集的主统一子（当存在时）：

| 约束条件 | 约束条件 |
|-------------|-------------|
| {X = Nat, Y = X→X} | {Nat→Nat = X→Y} |
| {X→Y = Y→Z, Z = U→W} | {Nat = Nat→Y} |
| {Y = Nat→Y} | (空约束集) |

### 22.4.4 定义：类型的统一算法定义在图 22-2 中。²

第二行中的短语 'let {S = T} ∪ C' = C' 应读作“从集合 C 中选择一个约束 S = T，并令 C' 表示 C 中的其余约束。”

第五行中的边界条件 X ∉ FV(T) 和第七行中的 X ∉ FV(S) 称为发生检查。它们的作用是防止算法生成涉及循环替换（如 X ↦ X→X）的解，如果我们讨论的是有限类型表达式，则这种解没有意义。（如果我们扩展语言以包含无限类型表达式——即第 20 章和第 21 章意义上的递归类型——则可以省略发生检查。）

2. 注意，该算法中没有任何内容依赖于我们正在统一类型表达式而非其他某种表达式这一事实；同样的算法可用于求解任何种类（一阶）表达式之间的等式约束。

### 22.4.5 定理：算法 unify 总是终止，当输入为不可统一的约束集时失败，否则返回一个主统一子。更正式地说：

- 1. 对于所有 C，unify(C) 总是终止，要么失败，要么返回一个替换；
- 2. 如果 unify(C) = σ，则 σ 是 C 的一个统一子；
- 3. 如果 δ 是 C 的一个统一子，则 unify(C) = σ 且 σ ≤ δ。

证明：对于第 (1) 部分，定义约束集 C 的次数为对 (m,n)，其中 m 是 C 中不同类型变量的数量，n 是 C 中类型的总大小。很容易检查 unify 算法的每个子句要么立即终止（在第一种情况下成功，在最后一种情况下失败），要么对次数在字典序上更小的约束集进行递归调用。

第 (2) 部分是对 unify(C) 计算中递归调用次数的简单归纳。除了涉及变量的两种情况外，所有情况都是平凡的，这两种情况依赖于以下观察：如果 σ 统一 [X → T]D，那么对于任何约束集 D，σ o [X → T] 统一 [X = T] ∪ D。

第 (3) 部分同样通过对 unify(C) 计算中递归调用次数进行归纳。如果 C 为空，则 unify(C) 立即返回平凡替换 []；由于 δ = δ []，我们有 [] ≤ δ，符合要求。如果 C 非空，则 unify(C) 从 C 中选择某个对 (S, T)，并根据 S 和 T 的形式进行情况分析。

情况：S = T

由于 δ 是 C 的统一子，它也统一 C'。根据归纳假设，unify(C) = σ 且 σ ≤ δ，符合要求。

情况：S = X 且 X ∉ FV(T)

由于 δ 统一 S 和 T，我们有 δ(X) = δ(T)。因此，对于任何类型 U，都有 δ(U) = δ([X → T]U)；特别是，由于 δ 统一 C'，它也必须统一 [X → T]C'。归纳假设告诉我们 unify([X → T]C') = σ'，且对于某个 γ 有 δ = γ o σ'。由于 unify(C) = σ' o [X → T]，要证明 δ = γ o σ' o [X → T] 即可完成论证。因此考虑任何类型变量 Y。如果 Y ≠ X，则显然 (γ o (σ' o [X → T]))Y = (γ o σ')Y = δ Y。另一方面，(γ o (σ' o [X → T]))X = (γ o σ')T = δ X，如上所述。结合这些观察，我们看到对于所有变量 Y 都有 δ Y = (γ o (σ' o [X → T]))Y，即 δ = (γ o (σ' o [X → T]))。





情形：T = X 且 X \notin FV(S)

类似。

情形：S = S1 -> S2 且 T = T1 -> T2

直接。只需注意，\(\delta\) 是 \(\{S_1 \to S_2 = T_1 \to T_2\} \cup C'\) 的统一者，当且仅当它是 \(C' \cup \{S_1 = T_1, S_2 = T_2\}\) 的统一者。

如果上述情形均不适用于 S 和 T，则 unify(C) 失败。但这种情况只有两种可能：要么 S 是 Nat 而 T 是箭头类型（或反之），要么 S = X 且 X = T（或反之）。第一种情况显然与 C 可统一的假设相矛盾。要看出第二种情况也同样矛盾，请回顾，根据假设，\(\delta S = \delta T\)；如果 X 出现在 T 中，那么 \(\delta T\) 将始终严格大于 \(\delta S\)。因此，如果 unify(C) 失败，则 C 不可统一，这与我们假设 \(\delta\) 是 C 的统一者相矛盾；故此种情况不可能发生。\(\square\)

### 22.4.6 练习 [推荐，****]: 实现统一算法。\(\square\)

### 22.5 主类型

我们上面曾指出，如果存在*某种*方式来实例化项中的类型变量使其可类型化，那么就存在*最一般*或*主*的方式来做到这一点。我们现在形式化这一观察。

#### 22.5.1 定义: 对于 \((\Gamma, \tau, S, C)\) 的一个*主解*是一个解 \((\sigma, T, S)\)，使得每当 \((\sigma', T')\) 也是 \((\Gamma, T, S, C)\) 的一个解时，就有 \(\sigma \sqsubseteq \sigma'\)。当 \((\sigma, T)\) 是一个主解时，我们称 T 为 \(\tau\) 在 \(\Gamma\) 下的*主类型*。\(^3\) \(\square\)

### 22.5.2 练习 [* +-]: 为 \(\lambda X:X. \lambda Y:Y. \lambda Z:Z. (x Z) (y Z)\) 找出一个主类型。\(\square\)

### 22.5.3 定理 [主类型]: 如果 \((\Gamma, T, S, C)\) 有任何解，那么它就有一个主解。图 22-2 中的统一算法可用于确定 \((\Gamma, T, S, C)\) 是否有解，如果有，则可用于计算一个主解。\(\square\)

证明: 根据 \((\Gamma, T, S, C)\) 的解的定义以及统一的性质。\(\square\)

### 22.5.4 推论: 判定 \((\Gamma, \tau)\) 是否有解是可判定的。\(\square\)

证明: 根据推论 22.3.8 和定理 22.5.3。\(\square\)

### 22.5.5 练习 [推荐，*** +-]: 结合练习 22.3.10 和 22.4.6 中的约束生成与统一算法，构建一个计算主类型的类型检查器，以 reconbase 检查器为起点。你与类型检查器的典型交互可能如下所示:

```
λx:X. x;
```

+   ► <fun> : X -> X

```
λz:ZZ. λy:YY. z (y true);
```

+   ► <fun> : (?X0->?X1) -> (Bool->?X0) -> ?X1

```
λw:W. if true then false else w false;
```

+   ► <fun> : (Bool->Bool) -> Bool

类似 ?X0 这样的类型变量会自动生成。

### 22.5.6 练习 [**]: 将上述定义（22.3.2 等）扩展以处理记录时会出现哪些困难？如何解决？

主类型的思想可以用于构建一个比我们在此开发的更增量式的类型重建算法。与其先生成所有约束再尝试求解，不如将生成与求解交错进行，使得类型重建算法在每一步都实际返回一个主类型。类型始终是主类型这一事实确保了算法永远不需要重新分析子项：它只在每一步做出实现可类型化所需的最小承诺。这种算法的一大优势是，它能够比以往更精确地定位用户程序中的错误。

### 22.5.7 练习 [*** -]: 修改你对练习 22.5.5 的解答，使其能够增量式地执行统一并返回主类型。

### 22.6 隐式类型标注

支持类型重建的语言通常允许程序员完全省略 lambda 抽象上的类型标注。实现这一点的一种方法（如我们在 §22.2 中所述）是简单地让解析器用新生成的类型变量填充省略的标注。一个更好的替代方案是将未标注的抽象添加到项的语法中，并向约束类型化关系添加一条相应的规则。

```
X ∈ E   Γ, x:X ⊢ t₁ : T | C
----------------------------- (CT-ABSINF)
Γ ⊢ λx.t₁ : X → T | C
```

这种对未标注抽象的处理方式比将其视为语法糖更为直接。它也更具表达性，虽小却有用：如果我们制作多个未标注抽象的副本，CT-AbsInf 规则将允许我们为每个副本选择不同的变量作为参数类型。相比之下，如果我们将裸抽象视为标注了不可见类型变量，那么制作副本将产生多个共享同一变量类型的表达式。这种差异对于下一节中关于 let-多态的讨论非常重要。

### 22.7 let-多态

_多态_一词指的是一系列语言机制，允许程序的某一部分在不同的上下文中与不同的类型一起使用（§23.2 更详细地讨论了几种多态形式）。上面展示的类型重建算法可以推广，以提供一种称为 _let-多态_（也称为 _ML 风格_ 或 _Damas-Milner_ 多态）的简单多态形式。该特性最初在 ML 的原始方言中引入（Milner, 1978），并已被纳入许多成功的语言设计中，在那里它构成了强大的 _通用库_ 的基础，用于常用的数据结构（列表、数组、树、哈希表、流、用户界面小部件等）。

let-多态的动机源于以下示例。假设我们定义并使用一个简单的 _双倍_，它将其第一个参数连续两次应用于第二个参数：

```
let double = \f:Nat->Nat. \a:Nat. f(f(a)) in
double (\x:Nat. succ (succ x)) 2;
```

因为我们想将 _双倍_ 应用于类型为 Nat->Nat 的函数，所以我们选择类型标注，使其具有类型 (Nat->Nat) -> (Nat->Nat)。我们也可以另行定义 _双倍_，使其可用于对布尔函数进行“双倍”操作：

```
let double = \f:Bool->Bool. \a:Bool. f(f(a)) in
double (\x:Bool. x) false;
```

我们无法做到的是将同一个 _双倍_ 函数同时用于布尔值和数字：如果在同一个程序中都需要它们，我们必须定义两个版本，它们除了类型标注外完全相同。

```
let doubleNat = \f:Nat->Nat. \a:Nat. f(f(a)) in
let doubleBool = \f:Bool->Bool. \a:Bool. f(f(a)) in
```

```
let a = doubleNat (Λx:Nat. succ (succ x)) 1 in
let b = doubleBool (Λx:Bool. x) false in ...
```

即使在 _双倍_ 的抽象中使用类型变量进行标注

```
let double = Λf:X→X. Λa:X. f (f (a)) in ...
```

也无济于事。例如，如果我们写

```
let double = Λf:X→X. Λa:X. f (f (a)) in
let a = double (Λx:Nat. succ (succ x)) 1 in
let b = double (Λx:Bool. x) false in ...
```

那么在 a 的定义中使用 double 会生成约束 X → X = Nat → Nat，而在 b 的定义中使用 double 会生成约束 X → X = Bool → Bool。这些约束对 X 提出了无法满足的要求，使得整个程序不可类型化。

这里出了什么问题？变量 X 在示例中扮演了两个不同的角色。首先，它捕获了这样一个约束：在计算 a 时，传给 double 的第一个参数必须是一个函数，其定义域和值域类型与传给 double 的另一个参数的类型（Nat）相同。其次，它捕获了这样一个约束：在计算 b 时，传给 double 的参数必须以类似方式相关。不幸的是，由于在两种情况下都使用了相同的变量 X，我们最终还得到了一个多余的约束，即两次使用 double 的第二个参数必须具有相同的类型。

我们希望打破这种最后的联系——即，为每次使用 double 关联一个不同的变量 X。幸运的是，这很容易实现。第一步是修改 let 的普通类型化规则，不再是先为右侧 t₁ 计算类型，然后在为主体 t₂ 计算类型时将其作为绑定变量 x 的类型，

```
Γ ⊢ t₁ : T₁   Γ, x:T₁ ⊢ t₂ : T₂
---------------------------------
Γ ⊢ let x=t₁ in t₂ : T₂   (T-LET)
```

而是将 t₁ 替换为主体中的 x，然后对这个展开后的表达式进行类型检查：

```
Γ ⊢ [x → t₁]t₂ : T₂
---------------------
Γ ⊢ let x=t₁ in t₂ : T₂   (T-LETPOLY)
```

我们以类似的方式为 let 编写约束类型化规则：

```
Γ ⊢ [x → t₁]t₂ : T₂ | C
-------------------------
Γ ⊢ let x=t₁ in t₂ : T₂ | x ⊆ C   (CT-LETPOLY)
```

本质上，我们所做的是修改 let 的类型化规则，使其执行一步求值

```
let x=v₁ in t₂ → [x → v₁]t₂   (E-LETV)
```





在计算类型之前。

第二步是使用§22.6中的隐式标注lambda抽象来重写double的定义。

```
let double = \f. \x. f(f(x)) in
let a = double (\x:Nat. succ (succ x)) 1 in
let b = double (\x:Bool. x) false in ...
```

let的约束类型化规则(CT-LETPOLY)与隐式标注lambda抽象(CT-ABSINF)的结合，正好给了我们所需的东西：CT-LETPOLY对double的定义制作了两份副本，而CT-ABSINF为每个抽象分配了不同的类型变量。其余的工作由普通的约束求解过程完成。

然而，这个方案存在一些需要在实际使用前解决的缺陷。一个明显的问题是，如果我们碰巧没有在let的主体中实际使用let绑定的变量，那么该定义将永远不会被实际类型检查。例如，像这样的程序

```
let x = <cutter garbage> in 5
```

将通过类型检查。可以通过向类型化规则添加一个前提来修复这一点

> Γ ⊢ [X <- t1]t2 : T2   Γ ⊢ t1 : T1
> ----------------------------------- (T-LETPOLY)
>           Γ ⊢ let x=t1 in t2 : T2

以及CT-LETPOLY的相应前提，以确保t1是类型正确的。

相关的问题是，如果let的主体中包含许多let绑定变量的出现，那么let定义的整个右侧将为每个出现检查一次，无论它是否包含任何隐式标注的lambda抽象。由于右侧本身可以包含let绑定，这个类型化规则可能导致类型检查器执行与原始项大小成指数关系的工作量！

为了避免这种重复类型检查，支持let多态的语言的实际实现实际上使用了一种更巧妙（尽管在形式上等价）的类型化规则重新表述。大致而言，在上下文Γ中对项let x=t1 in t2进行类型检查的步骤如下：

- 1. 我们使用约束类型化规则来计算右侧t1的类型S1和一组相关的约束C1。
- 2. 我们使用统一来找到约束C1的最一般解σ，并将σ应用于S1（和Γ）以获得t1的主类型T1。
- 3. 我们将T1中剩余的任何变量泛化。如果X1...Xn是剩余变量，我们写∀X1...Xn.T1作为t1的主类型方案。

这里有一个注意事项：我们需要小心不要泛化T1中也在Γ中提到的变量，因为这些对应于t1与其环境之间的真实约束。例如，在

```
λf:X→X. λx:X. let g=f in g(x);
```

我们不应该泛化g的类型X→X中的变量X，因为这样做将允许我们对像这样的错误程序进行类型化：

```
(λf:X→X. λx:X. let g=f in g(0))
(λx:Bool. if x then true else false)
true;
```

- 4. 我们扩展上下文以记录绑定变量x的类型方案∀X1...Xn.T1，并开始对主体t2进行类型检查。一般来说，上下文现在将每个自由变量与类型方案（而不仅仅是类型）关联起来。

- 5. 每次在t2中遇到x的出现时，我们查找其类型方案∀X1...Xn.T1。我们现在生成新的类型变量Y1...Yn，并使用它们来实例化类型方案，得到[X1 ↦ Y1, ..., Xn ↦ Yn]T1，我们将其用作x的类型。

这个算法比在类型检查前用替换消除let表达式的简单方法要高效得多。事实上，几十年的经验表明，在实践中，它对输入程序的大小来说看起来“本质上是线性”的。因此，当Kfoury, Tiuryn, 和 Urzyczyn (1990) 以及独立的 Mairson (1990) 表明其最坏情况复杂度仍然是指数级时，这真是一个重大的惊喜！他们构建的例子涉及在其他let的右侧（而不是在它们的主体中，那里let嵌套很常见）中深度嵌套的let序列，以构建类型比表达式本身大得多（指数级增长）的表达式。例如，下面的OCaml程序（归功于Mairson (1990)）是类型正确的，但类型检查需要非常长的时间。

```
let f0 = fun x -> (x,x) in
let f1 = fun y -> f0(f0 y) in
let f2 = fun y -> f1(f1 y) in
let f3 = fun y -> f2(f2 y) in
let f4 = fun y -> f3(f3 y) in
let f5 = fun y -> f4(f4 y) in
f5 (fun z -> z)
```

- 4. 一旦我们引入泛化和实例化，显式标注了类型变量的lambda抽象与由约束生成算法创建变量的未标注抽象之间的区别就变得无关紧要了。无论哪种情况，let的右侧都被分配了一个涉及变量的类型，该类型在添加到上下文之前被泛化，并且每次实例化时都被替换为一个新变量。

要了解原因，请尝试一次将f₀、f₁等输入到OCaml顶层中。有关进一步讨论，请参见Kfoury, Tiuryn, 和 Urzyczyn (1994)。

值得提及的最后一点是，在设计具有let多态的全功能编程语言时，我们需要对多态性与可变存储单元等副作用特性之间的交互保持一些谨慎。一个简单的例子说明了危险：

```
let r = ref (λx. x) in
(r:=(λx:Nat. succ x); (!r)true);
```

使用上面概述的算法，我们计算let右侧的主类型为Ref(X→X)；由于X在其他地方没有出现，该类型可以泛化为∀X.Ref(X→X)，当我们将r添加到上下文时，我们将此类型方案分配给r。在对第二行中的赋值进行类型检查时，我们将此类型实例化为Ref(Nat→Nat)。在对第三行进行类型检查时，我们将其实例化为Ref(Bool→Bool)。但这是不健全的，因为当该项被求值时，它最终会将succ应用于true。

这里的问题是，类型化规则与求值规则不同步了。本节引入的类型化规则告诉我们，当我们看到一个let表达式时，应该立即将右侧替换到主体中。但是求值规则告诉我们，只有在右侧被归约为值之后才能执行此替换。类型化规则看到了两次ref构造器的使用，并在不同的假设下对它们进行分析，但在运行时只分配了一个ref。

我们可以通过两种方式纠正这种不匹配——通过调整求值或类型化。在前一种情况下，let的求值规则将变成⁵

```
let x=t₁ in t₂ → [x↦t₁]t₂ (E-LET)
```

在这种策略下，对上面危险示例求值的第一步将用其定义替换r，得到

```
(ref (λx. x)) := (λx:Nat. succ x) in
(!ref (λx. x)) true;
```

这完全是安全的！第一行创建了一个最初包含恒等函数的引用单元，并将(λx:Nat. succ x)存储到其中。第二行创建了另一个包含恒等函数的引用，提取其内容，并将其应用于true。然而，这个计算也表明，为了适应类型化规则而更改求值规则，会给我们一种相当奇怪的语义的语言，不再符合关于按值求值顺序的标准直觉。（具有非CBV求值策略的命令式语言并非未曾有过 [Augustsson, 1984]，但由于难以理解和控制运行时副作用的顺序，它们从未变得流行。）

5. 严格来说，我们应该用存储来标注这个规则，如同在第13章中所做的那样，因为我们正在讨论一种带有引用的语言：
let x=t₁ in t₂ | μ → [x↦t₁]t₂ | μ (E-Let)

更好的做法是更改类型化规则以匹配求值规则。幸运的是，这很容易：我们只需施加一种限制（通常称为*值限制*），即只有当let绑定的右侧是语法值时，才能将其多态地处理——即，其自由类型变量可以被泛化。这意味着，在危险示例中，当我们将r添加到上下文时分配给r的类型将是X→X，而不是∀X.X→X。第二行施加的约束将强制X为Nat，这将导致第三行的类型检查失败，因为Nat不能与Bool统一。

值限制解决了我们的类型安全问题，但以一定的表达能力为代价：我们不再能编写让表达式右侧既能执行一些有趣的计算又能被分配多态类型方案的程序。令人惊讶的是，这种限制在实践中几乎没有任何区别。Wright (1995) 通过分析一个用ML方言编写的大量代码库——即Standard ML的1990定义（Milner, Tofte, 和 Harper, 1990）——来解决了这一点，该方言提供了一种基于*弱类型变量*的更灵活的let类型化规则，并观察到除了极少数情况外，所有右侧都是语法值。这一观察或多或少结束了争论，所有主要的具有ML风格let多态的语言现在都采用值限制。

#### 22.7.1 练习 [★★★ -]: 实现本节概述的算法。

### 22.8 注释

lambda演算中主类型的概念至少可以追溯到20世纪50年代Curry的工作（Curry and Feys, 1958）。基于Curry思想的计算主类型算法由Hindley (1969)给出；类似的算法由Morris (1968)和Milner (1978)独立发现。在命题逻辑领域，这些思想可以追溯得更早，到20世纪20年代的Tarski，当然也包括20世纪50年代的Meredith表亲（Lennon, Meredith, Meredith, Prior, and Thomas, 1957）；他们在计算机上的第一个实现由David Meredith在1957年完成。关于主类型的更多历史评论可以在Hindley (1997)中找到。

统一 (Robinson, 1971) 是计算机科学许多领域的基础。例如，可以在Baader and Nipkow (1998)、Baader and Siekmann (1994)以及Lassez and Plotkin (1991)中找到详尽的介绍。





ML 风格的 let 多态性最早由 Milner (1978) 描述。已提出许多类型重构算法，尤其是 Damas 和 Milner (1982) 的经典 Algorithm W（Damas 和 Milner）；另请参见 Lee and Yi (1998)。Algorithm W 与本章介绍的主要区别在于，前者专门用于“纯类型重构”——为完全未类型化的 lambda 项分配主类型——而我们混合了类型检查和类型重构，允许项包含显式类型注解，这些注解可能包含变量，但不一定包含。这使得我们的技术介绍稍微复杂一些（尤其是完备性证明，定理 22.3.7，我们必须小心将程序员的类型变量与约束生成规则引入的变量分开），但它与其他章节的风格更契合。

Cardelli (1987) 的一篇经典论文阐述了若干实现问题。类型重构算法的其他阐述可见于 Appel (1998)、Aho et al. (1986) 和 Reade (1989)。对名为 mini-ML 的核心系统（Clement, Despeyroux, Despeyroux, and Kahn, 1986）的一个特别优雅的介绍，常常构成理论讨论的基础。Tiuryn (1990) 综述了一系列类型重构问题。

主类型推导不应与相似的主类型概念混淆。区别在于，当我们计算主类型时，上下文 Γ 和项 t 被视为算法的输入，而主类型 T 是输出。计算主类型推导的算法仅以 t 作为输入，并同时输出 Γ 和 T——即，它计算关于 t 中自由变量类型的最小假设。主类型推导有助于支持分别编译和“最智能重编译”，执行增量类型推断，并定位类型错误。不幸的是，许多语言（尤其是 ML）具有主类型但没有主类型推导。参见 Jim (1996)。

ML 风格的多态性，以其强大与简洁的显著结合，在语言设计空间中命中了“甜点”；将其与其他复杂的类型特性混合往往被证明相当微妙。该领域最大的成功案例是 Wand (1987) 提出的记录类型类型重构的优雅说明，并由 Wand (1988, 1988b)、Remy (1989, 1990; 1992a, 1992b) 等人进一步发展。其思想是引入一种新的变量，称为行变量，其范围不是类型，而是整个“字段标签及其关联类型的行”。使用一种简单的等式统一形式来求解涉及行变量的约束集。参见练习 22.5.6。Garrigue (1994) 等人为变体类型开发了相关方法。这些技术已扩展到类型类（Kae, 1988; Wadler and Blott, 1989）、约束类型（Odersky, Sulzmann, and Wehr, 1999）和限定类型（Jones, 1994b,a）的一般概念，这些构成了 Haskell 类型类系统的基础（Hall et al., 1996; Hudak et al., 1992; Thompson, 1999）；类似的思想也出现在 Mercury (Somogyi, Henderson, and Conway, 1996) 和 Clean (Plasmeijer, 1998) 中。

Wells (1994) 证明了第 23 章讨论的更强大的非泛性多态性的类型重构是不可判定的。事实上，该系统的几种部分类型重构形式也被证明是不可判定的。§23.6 和 §23.8 提供了关于这些结果以及将 ML 风格的类型重构与更强形式的多态性（如 2-阶多态性）相结合的方法的更多信息。

关于将子类型化与 ML 风格的类型重构相结合，已报告了一些有希望的初步结果（Aiken and Wimmers, 1993; Eifrig, Smith, and Trifonov, 1995; Jagannathan and Wright, 1995; Trifonov and Smith, 1996; Odersky, Sulzmann, and Wehr, 1999; Flanagan and Felleisen, 1997; Pottier, 1997），但实用检查器尚未得到广泛使用。

将 ML 风格的类型重构扩展以处理递归类型（第 20 章）已被证明不会带来重大困难（Huet, 1975, 1976）。与本章介绍的算法相比，唯一显著的区别出现在统一的定义中，我们省略了发生检查（通常用于确保统一算法返回的替换是无环的）。这样做后，为了确保终止，我们还需要修改统一算法使用的表示，使其保持共享，例如，对（可能是循环的）指针结构使用破坏性操作。此类表示在高性能实现中很常见。

另一方面，类型重构与递归定义项的混合引发了一个棘手问题，称为多态递归。ML 中递归函数定义的一个简单（且无问题）的类型规则规定，递归函数仅在其定义体内以单态方式使用（即，所有递归调用必须具有相同类型的参数和结果），而程序其余部分中的出现可以以多态方式使用（参数和结果类型不同）。Mycroft (1984) 和 Meertens (1983) 为递归定义提出了一种多态类型规则，允许从递归函数自身定义体中对递归调用进行不同类型的实例化。这种扩展通常称为 Milner-Mycroft 演算，Henglein (1993) 和独立的 Kfoury, Tiuryn, and Urzyczyn (1993a) 证明其重构问题是不可判定的；这两个证明都依赖于（无限制的）半统一问题的不可判定性，该问题由 Kfoury, Tiuryn, and Urzyczyn (1993b) 证明。

## 23 通用类型

在上一章中，我们研究了 ML 中发现的简单形式的 *let 多态性*。在本章中，我们考虑在称为 *System F* 的强大演算环境下的一种更一般形式的多态性。

### 23.1 动机

正如我们在 §22.7 中所述，在简单类型化 lambda 演算中可以编写无数个“倍增”函数...

```
doubleNat = Λf:Nat→Nat. λx:Nat. f (f x);
doubleBool = Λf:[Bool]→[Bool]. λx:[Bool]. f (f x);
doubleFun = Λf:(Nat→Nat)→(Nat→Nat). λx:Nat→Nat. f (f x);
```

这些函数中的每一个都适用于不同类型的参数，但它们都共享完全相同的行为（实际上，除了类型注解外，它们共享完全相同的程序文本）。如果我们想在同一个程序中对不同类型的参数应用倍增操作，则需要为每个 T 写出 doubleT 的单独定义。这种复制粘贴式编程违反了软件工程的一条基本准则：

> 抽象原则：程序中每个重要的功能片段都应在源代码中仅在一个位置实现。当相似功能由不同的代码片段执行时，通常有益于通过抽象出变化部分将它们合并为一个。

本章大部分内容研究的系统是纯 System F（图 23-1）；§23.4 中的示例使用了之前研究过的特性的各种扩展。相关的 OCaml 实现是 fullpoly。（涉及对和列表的示例需要 fullomega 检查器。）

在这里，变化的部分是类型！因此，我们需要能够从项中抽象出类型，并稍后用具体类型注解实例化这个抽象项的设施。

### 23.2 多态性的种类

允许单个代码片段与多种类型一起使用的类型系统统称为多态系统（poly = 多，morph = 形式）。现代语言中存在多种多态性形式（此分类源自 Strachey, 1967，以及 Cardelli 和 Wegner, 1985）。

本章主题的参数多态性允许单个代码片段被“一般地”类型化，使用变量代替实际类型，然后根据需要用特定类型实例化。参数定义是统一的：它们的所有实例表现都相同。

参数多态性最强大的形式是本章开发的非泛性或一等公民多态性。实践中更常见的是称为 ML 风格或 let 多态性的形式，它将多态性限制在顶层 let 绑定中，不允许将多态值作为参数的函数，并以此换取一种方便且自然的自动类型重构形式（第 22 章）。一等公民参数多态性在编程语言中也越来越流行，并构成了类似 ML 的语言的强大模块系统的技术基础（参见 Harper and Stone, 2000）。

相比之下，特设多态性允许多态值在以不同类型“查看”时表现出不同的行为。特设多态性最常见的示例是重载，它将单个函数符号与许多实现关联起来；编译器（或运行时系统，取决于重载解析是静态还是动态）根据参数类型为函数的每个应用选择适当的实现。

函数重载的推广构成了 CLOS (Bobrow et al., 1988; Kiczales et al., 1991) 和 Cecil (Chambers, 1992; Chambers and Leavens, 1994) 等语言中多方法分派的基础。该机制已在 Castagna, Ghelli, and Longo (1995; cf. Castagna, 1997) 的 &-演算中形式化。

一种更强大的特设多态性形式，称为内省多态性（Harper and Morrisett, 1995; Crary, Weirich, and Morrisett, 1998），允许在运行时对类型进行受限计算。内省多态性是各种高级 implemen-



tation techniques for polymorphic languages, including tag-free garbage collection, “unboxed” function arguments, polymorphic marshaling, and space-efficient “flattened” data structures.

Yet more powerful forms of ad-hoc polymorphism can be built from a typecase primitive, which permits arbitrary pattern-matching on type information at run time (Abadi, Cardelli, Pierce, and Rémy, 1995; Abadi, Cardelli, Pierce, and Plotkin, 1991b; Henglein, 1994; Leroy and Mauny, 1991; Thatte, 1990). Language features such as Java’s instanceof test can be viewed as restricted forms of typecase.

The subtype polymorphism of Chapter 15 gives a single term many types using the rule of subsumption, allowing us to selectively “forget” information about the term’s behavior.

These categories are not exclusive: different forms of polymorphism can be mixed in the same language. For example, Standard ML offers both parametric polymorphism and simple overloading of built-in arithmetic operations, but not subtyping, while Java includes subtyping, overloading, and simple ad-hoc polymorphism (instanceof), but not (at the time of this writing) parametric polymorphism. There are several proposals for adding parametric polymorphism to Java; the best known of these is GJ (Bracha, Odersky, Stoutamire, and Wadler, 1998).

The unqualified term “polymorphism” causes a certain amount of confusion between programming language communities. Among functional programmers (i.e., those who use or design languages like ML, Haskell, etc.), it almost always refers to parametric polymorphism. Among object-oriented programmers, on the other hand, it almost always means subtype polymorphism, while the term genericity (or generics) is used for parametric polymorphism.

### 23.3 System F

The system we will be studying in this chapter, commonly called System F, was first discovered by Jean-Yves Girard (1972), in the context of proof theory in logic. A little later, a type system with essentially the same power was developed, independently, by a computer scientist, John Reynolds (1974), who called it the polymorphic lambda-calculus. This system has been used extensively as a research vehicle for foundational work on polymorphism and as the basis for numerous programming language designs. It is also sometimes called the second-order lambda-calculus, because it corresponds via the Curry-Howard correspondence, to second-order intuitionistic logic, which allows quantification not only over individuals [terms], but also over predicates [types].

The definition of System F is a straightforward extension of $\lambda_\to$, the simply typed lambda-calculus. In $\lambda_\to$, lambda-abstraction is used to abstract terms out of terms, and application is used to supply values for the abstracted parts. Since we want here a mechanism for abstracting types out of terms and filling them in later, we introduce a new form of abstraction, written $\lambda X. t$, whose parameter is a type, and a new form of application, $t [T]$, in which the argument is a type expression. We call our new abstractions *type abstractions* and the new application construct *type application* or *instantiation*.

When, during evaluation, a type abstraction meets a type application, the pair forms a redex, just as in $\lambda_\to$. We add a reduction rule

$(\lambda X. t_{12}) [T_2] \longrightarrow [X \mapsto T_2]t_{12}$ (E-TAPPTABS)

analogous to the ordinary reduction rule for abstractions and applications.

$(\lambda x: T_{11}. t_{12}) v_2 \longrightarrow [x \mapsto v_2]t_{12}$ (E-APPABS)

For example, when the *polymorphic identity function*

$\text{id} = \lambda X. \lambda x: X. x;$

is applied to Nat by writing $\text{id} [\text{Nat}]$, the result is $[X \mapsto \text{Nat}](\lambda x: X. x)$, i.e., $\lambda x: \text{Nat}. x$, the identity function on natural numbers.

Finally, we need to specify the *type* of a polymorphic abstraction. We use types like $\text{Nat} \rightarrow \text{Nat}$ for classifying ordinary functions like $\lambda x: \text{Nat}. x$; we now need a different form of “arrow type” whose domain is a type, for classifying polymorphic functions like id. Notice that, for each argument T to which it is applied, id yields a function of type $T \rightarrow T$; that is, the type of the result of id depends on the actual type that we pass it as argument. To capture this dependency, we write the type of id as $\forall X. X \rightarrow X$. The typing rules for polymorphic abstraction and application are analogous to the rules for term-level abstraction and application.

$$ \frac{\Gamma, X \vdash t_2 : T_2}{\Gamma \vdash \lambda X. t_2 : \forall X. T_2} $$ (T-TABS)

$$ \frac{\Gamma \vdash t_1 : \forall X. T_{12}}{\Gamma \vdash t_1 [T_2] : [X \mapsto T_2]T_{12}} $$ (T-TAPP)

Note that we include the type variable X in the context used by the subderivation for t. We continue the convention (5.3.4) that the names of (term or type) variables should be chosen so as to be different from all the names already bound by $\Gamma$, and that lambda-bound type variables may be renamed at will in order to satisfy this condition. (In some presentations of System F, this freshness condition is given as an explicit side condition on the T-TABS rule, instead of being built into the rules about how contexts are constructed, as we are doing here.) For the moment, the only role of type variables in contexts

#### Syntax
t ::= x variable
   | \lambda x:T. t abstraction
   | t t application
   | \lambda X. t type abstraction
   | t [T] type application
v ::= \lambda x:T. t abstraction value
   | \lambda X. t type abstraction value
T ::= X type variable
   | T -> T type of functions
   | \forall X. T universal type
\Gamma ::= empty context
   | \Gamma, x:T term variable binding
   | \Gamma, X type variable binding

### 语法
t ::= x 变量
   | \lambda x:T. t 抽象
   | t t 应用
   | \lambda X. t 类型抽象
   | t [T] 类型应用
v ::= \lambda x:T. t 抽象值
   | \lambda X. t 类型抽象值
T ::= X 类型变量
   | T -> T 函数类型
   | \forall X. T 全称类型
\Gamma ::= 空上下文
   | \Gamma, x:T 术语变量绑定
   | \Gamma, X 类型变量绑定

### Evaluation
t_1 \to t'_1 (E-APP1)
t_1 t_2 \to t'_1 t_2
t_2 \to t'_2 (E-APP2)
v_1 t_2 \to v_1 t_2'
(\lambda x:T_{11}. t_{12}) v_2 \to [x \to v_2]t_{12} (E-APPABS)
t_1 \to t'_1 (E-TAPP)
t_1 [T_2] \to t'_1 [T_2]
(\lambda X. t_{12}) [T_2] \to [X \to T_2]t_{12} (E-TAPPTABS)

### 求值
t_1 \to t'_1 (E-APP1)
t_1 t_2 \to t'_1 t_2
t_2 \to t'_2 (E-APP2)
v_1 t_2 \to v_1 t_2'
(\lambda x:T_{11}. t_{12}) v_2 \to [x \to v_2]t_{12} (E-APPABS)
t_1 \to t'_1 (E-TAPP)
t_1 [T_2] \to t'_1 [T_2]
(\lambda X. t_{12}) [T_2] \to [X \to T_2]t_{12} (E-TAPPTABS)

### Typing
\vdash t : T
x:T \in \Gamma (T-VAR)
\Gamma \vdash x : T
\Gamma, x:T_1 \vdash t_2 : T_2 (T-ABS)
\Gamma \vdash \lambda x:T_1. t_2 : T_1 \to T_2
\Gamma \vdash t_1 : T_{11} \to T_{12} \Gamma \vdash t_2 : T_{11} (T-APP)
\Gamma \vdash t_1 t_2 : T_{12}
\Gamma, X \vdash t_2 : T_2 (T-TABS)
\Gamma \vdash \lambda X. t_2 : \forall X. T_2
\Gamma \vdash t_1 : \forall X. T_{12} (T-TAPP)
\Gamma \vdash t_1 [T_2] : [X \to T_2]T_{12}

### 类型化
\vdash t : T
x:T \in \Gamma (T-VAR)
\Gamma \vdash x : T
\Gamma, x:T_1 \vdash t_2 : T_2 (T-ABS)
\Gamma \vdash \lambda x:T_1. t_2 : T_1 \to T_2
\Gamma \vdash t_1 : T_{11} \to T_{12} \Gamma \vdash t_2 : T_{11} (T-APP)
\Gamma \vdash t_1 t_2 : T_{12}
\Gamma, X \vdash t_2 : T_2 (T-TABS)
\Gamma \vdash \lambda X. t_2 : \forall X. T_2
\Gamma \vdash t_1 : \forall X. T_{12} (T-TAPP)
\Gamma \vdash t_1 [T_2] : [X \to T_2]T_{12}

## Figure 23-1: Polymorphic lambda-calculus (System F)

## 图 23-1：多态 lambda-演算（System F）

is to keep track of scopes and make sure that the same type variable is not added twice to a context. In later chapters, we will annotate type variables with information of various kinds, such as bounds (Chapter 26) and kinds (Chapter 29).

Figure 23-1 shows the complete definition of the polymorphic lambda-calculus, with differences from $\lambda_\to$ highlighted. As usual, this summary defines just the pure calculus, omitting other type constructors such as records,

base types such as Nat and Bool, and term-language extensions such as let and fix. These extra constructs can be added straightforwardly to the pure system, and we will use them freely in the examples that follows.

### 23.4 Examples

## 23.4 示例

We now develop several examples of programming with polymorphism. To warm up, we start with a few small but increasingly tricky examples, showing some of the expressive power of System F. We then review the basic ideas of “ordinary” polymorphic programming with lists, trees, etc. The last two subsections introduce typed versions of the Church encodings of simple algebraic datatypes like booleans, numbers, and lists that we saw in Chapter 5 for the untyped lambda-calculus. Although these encodings are of small practical importance—it is easier to compile good code for these important features if they are built into high-level programming languages as primitives—they make excellent exercises for understanding both the intricacies and the power of polymorphism. In Chapter 24, we will see some additional applications of polymorphism in the domain of modular programming and abstract data types.

### Warm-ups

### 热身

We have seen already how type abstraction and application can be used to define a single polymorphic identity function

```
id = \X. \x:X. x;
```

- id : ∀X. X → X

and instantiate it to yield any concrete identity function that may be required:

```
id [Nat];
```

- <fun> : Nat → Nat

```
id [Nat] 0;
```

- 0 : Nat

A more useful example is the polymorphic doubling function:

```
double = \X. \f:X→X. \a:X. f (f a);
```

- double : ∀X. (X→X) → X → X

我们已经看到，如何使用类型抽象和应用来定义一个单一的多态恒等函数

```
id = \X. \x:X. x;
```

- id : ∀X. X → X

并将其实例化，以产生可能需要的任何具体恒等函数：

```
id [Nat];
```

- <fun> : Nat → Nat

```
id [Nat] 0;
```

- 0 : Nat

一个更有用的示例是多态加倍函数：

```
double = \X. \f:X→X. \a:X. f (f a);
```

- double : ∀X. (X→X) → X → X



对类型 X 的抽象使我们能够通过用不同的类型参数实例化 double 来获取特定类型的倍增函数：

```
doubleNat = double [Nat];
```

> doubleNat : (Nat → Nat) → Nat → Nat

```
doubleNatArrowNat = double [Nat → Nat];
```

> doubleNatArrowNat : ((Nat → Nat) → Nat → Nat) → (Nat → Nat) → Nat → Nat

一旦用类型参数实例化，double 就可以进一步应用于适当类型的实际函数和参数：

```
double [Nat] (\x:Nat. succ(succ(x))) 3;
```

> 7 : Nat

这里有一个稍微棘手的例子：多态自应用。回顾一下，在简单类型 lambda 演算中，无法为无类型项 \x. x x 赋予类型（练习 9.3.2）。而在 System F 中，如果我们给 x 一个多态类型并适当实例化，则该项变得可类型化：

```
selfApp = \x:∀X.X→X. x [∀X.X→X] x;
```

> selfApp : (∀X. X → X) → (∀X. X → X)

作为（稍微）更有用的自应用示例，我们可以将多态 double 函数应用于自身，从而得到一个多态四倍函数：

```
quadruple = \X. double [X → X] (double [X]);
```

> quadruple : ∀X. (X → X) → X → X

#### 23.4.1 练习 [* +]：使用图 23-1 中的类型规则，使自己相信上述项具有给定的类型。

## 多态列表

现实世界中大多数多态编程远不如上面的棘手示例那样复杂。作为直观多态编程的示例，假设我们的编程语言配备了类型构造器 List 和常规列表操作原语的项构造器，具有以下类型。

```
nil : ∀X. List X
cons : ∀X. X → List X → List X
isnil : ∀X. List X → Bool
head : ∀X. List X → X
tail : ∀X. List X → List X
```

当我们在 §11.12 中首次引入列表时，我们使用了“自定义”推理规则，以允许将操作应用于元素类型为任意类型的列表。在这里，我们可以为操作赋予多态类型，表达完全相同的约束——即列表不再需要“烘焙到”核心语言中，而可以简单地被视为一个提供具有特定多态类型的若干常量的库。Ref 类型及第 13 章中对引用单元的原始操作，以及许多其他常见的数据和控制结构也是如此。

我们可以使用这些原语来定义我们自己对列表的多态操作。例如，这里是一个多态 map 函数，它接受一个从 X 到 Y 的函数和一个 Xs 列表，并返回一个 Ys 列表。

```
map = λX. λY.
λf: X→Y.
(fix (λm: (List X) → (List Y).
λl: List X.
if isnil [X] l
then nil [Y]
else cons [Y] (f (head [X] l))
(m (tail [X] l)));
```

> map : ∀X. ∀Y. (X→Y) → List X → List Y

```
l = cons [Nat] 4 (cons [Nat] 3 (cons [Nat] 2 (nil [Nat])));
```

> l : List Nat

```
head [Nat] (map [Nat] [Nat] (λx:Nat. succ x) l);
```

> 5 : Nat

### 23.4.2 练习 [** *]：使自己相信 map 确实具有所示的类型。

### 23.4.3 练习 [RECOMMENDED, **]：以 map 为模型，编写一个多态列表反转函数：

```
reverse : ∀X. List X → List X.
```

此练习最好在线完成。使用 fullomega 检查器，并将 fullomega 目录中文件 test.f 的内容复制到你自己的输入文件顶部。（该文件包含 List 构造器及相关操作的定义，这些定义需要 System Fω 强大的抽象设施，将在第 29 章中讨论。你无需完全理解它们的工作原理即可进行当前练习。）

### 23.4.4 练习 [★★ →]：编写一个简单的多态排序函数

```
sort :: ∀X. (X→X→Bool) → (List X) → List X
```

其中第一个参数是类型 X 元素的比较函数。□

## Church 编码

我们在 §5.2 中看到，布尔值、数字和列表等各种原始数据值可以编码为纯无类型 lambda 演算中的函数。在本节中，我们展示如何在 System F 中也进行这些 Church 编码。读者可能希望参考 §5.2 以刷新对 Church 编码的直觉。

这些编码之所以有趣，有两个原因。首先，它们对我们对类型抽象和应用的理解是一个很好的锻炼。其次，它们表明 System F 像纯无类型 lambda 演算一样，在计算上是一种非常丰富的语言，这意味着纯系统可以表达大量的数据和控制结构。这意味着，如果我们以后以 System F 为核心设计一门全功能编程语言，我们可以将这些特性作为原语添加（为了效率，并为了能够为它们提供更方便的具体语法），而不会扰乱核心语言的基本属性。当然，这并不适用于所有有趣的高级语言特性。例如，向 System F 添加引用，就像我们在第 13 章中为 λ→ 所做的那样，代表了系统基本计算性质的真正变化。

让我们从 Church 布尔值开始。回顾一下，在无类型 lambda 演算中，我们用 lambda 项 tru 和 fls 表示布尔常量 true 和 false，定义如下：

```
tru = λt. λf. t;
fls = λt. λf. f;
```

这些项中的每一个都接受两个参数并返回其中一个。如果我们想为 tru 和 fls 赋予一个共同类型，最好假设两个参数具有相同的类型（因为调用者不知道自己正在与 tru 还是 fls 交互），但这个类型可以是任意的（因为 tru 和 fls 不需要对它们的参数做任何事情，除了返回其中一个）。这引导我们得出 tru 和 fls 的以下类型：

```
CBool = ∀X.X→X→X;
```

System F 中的项 tru 和 fls 是通过向上面的无类型版本添加适当的类型注释获得的。

```
tru = \X. \t:X. \f:X. t;
```

> tru : CBool

```
fls = \X. \t:X. \f:X. f;
```

> fls : CBool

我们可以通过构造一个新布尔值来编写常见的布尔操作，如 not，该新布尔值使用现有布尔值来决定返回哪个参数：

```
not = \b:CBool. \X. \t:X. \f:X. b [X] f t;
```

> not : CBool → CBool

### 23.4.5 练习 [Recommended, ⋆]：编写一个接受两个 CBool 类型参数并计算它们合取的项。

我们可以用数字玩类似的游戏。§5.2 中引入的 Church 数字将每个自然数 n 编码为一个函数，该函数接受两个参数 s 和 z，并将 s 应用于 z，n 次：

```
c₀ = \s. \z. z;
c₁ = \s. \z. s z;
c₂ = \s. \z. s (s z);
c₃ = \s. \z. s (s (s z));
```

显然，z 参数应与 s 的定义域具有相同的类型，并且 s 返回的结果也应再次具有相同的类型。这引导我们得出 System F 中 Church 数字的以下类型：

```
CNat = ∀X. (X→X) → X → X;
```

此类型的元素是通过向无类型 Church 数字添加适当注释获得的：

```
c₀ = \X. λs:X→X. λz:X. z;
```

> c₀ : CNat

```
c₁ = \X. λs:X→X. λz:X. s z;
```

> c₁ : CNat

```
c₂ = \X. λs:X→X. λz:X. s (s z);
```

> c₂ : CNat

Church 数字上的类型化后继函数可以定义如下。

```
csucc = \n:CNat. \X. \S:X→X. \Z:X. S (n [X] S Z);
```

> csucc : CNat → CNat

也就是说，csucc n 返回一个 CNat 元素，给定 s 和 z，它将 s 应用于 z，n 次（通过将 n 应用于 s 和 z），然后再多一次。其他算术操作可以类似地定义。例如，加法可以定义为基于后继函数，

```
cplus = \m:CNat. \n:CNat. m [CNat] csucc n;
```

> cplus : CNat → CNat → CNat

或者更直接地：

```
cplus = \m:CNat. \n:CNat. \X. \S:X→X. \Z:X. m [X] S (n [X] S Z);
```

> cplus : CNat → CNat → CNat

如果我们的语言还包括原始数字（图 8-2），那么我们可以使用以下函数将 Church 数字转换为普通数字：

```
cnat2nat = \m:CNat. m [Nat] (\n:Nat. succ(n)) 0;
```

> cnat2nat : CNat → Nat

这使我们能够验证我们对 Church 数字的操作确实计算所需的算术函数：

```
cnat2nat (cplus (csucc c₀) (csucc (csucc c₀)));
```

> 3 : Nat

### 23.4.6 练习 [RECOMMENDED, **]：编写一个函数 iszero，当应用于 Church 数字 c₀ 时返回 tru，否则返回 fls。

### 23.4.7 练习 [**--]：验证以下项

```
ctimes = \m:CNat. \n:CNat. \X. \S:X→X. n [X] (m [X] S);
```

> ctimes : CNat → CNat → CNat

```
cexp = \m:CNat. \n:CNat. \X. n [X→X] (m [X]);
```

> cexp : CNat → CNat → CNat

具有所示类型。给出一个非正式论证，说明它们实现了算术乘法和幂运算算子。

### 23.4.8 练习 [RECOMMENDED, **]：证明类型


PairNat = ∀X. (CNat→CNat→X) → X;

可用于表示数字对，通过编写函数

```
pairNat : CNat→CNat→PairNat;
fstNat : PairNat→CNat;
sndNat : PairNat→CNat;
```

用于从数字对构造此类型的元素以及访问其第一个和第二个组件。

### 23.4.9 练习 [推荐, ***]: 使用练习 23.4.8 中定义的函数，编写一个函数 pred，用于计算 Church 数字的前驱（如果输入为 0，则返回 0）。提示：关键思想在 §5.2 的示例中有所阐述。定义一个函数 f : PairNat→PairNat，它将对 (i,j) 映射为 (i + 1,i)——也就是说，它丢弃参数的第二个组件，将第一个组件复制到第二个，并对第一个组件加 1。然后，将 f 对起始对 (0,0) 应用 n 次，得到对 (n,n − 1)，从中通过投影第二个组件提取 n 的前驱。

### 23.4.10 练习 [***]: 计算 Church 数字前驱函数还有另一种方法。令 k 表示无类型 lambda 项 λx. λy. x，i 表示 λx. x。无类型 lambda 项

```
vpred = λn. λs. λz. n (λp. λq. q (p s)) (k z) i
```

（出自 Barendregt, 1992，他将其归功于 J. Velmans）计算无类型 Church 数字的前驱。证明该项可以通过根据需要添加类型抽象和应用，并为无类型项中的绑定变量标注适当类型，在 System F 中进行类型化。作为额外学分，请解释它为什么有效！

## 列表编码

作为最后一个示例，让我们将 Church 数字编码扩展到列表。这是纯 System F 表达能力的一个很好的演示，因为它表明上面关于多态列表操作的小节中的所有编程示例实际上都可以在纯语言中表达。（为了方便，我们确实使用 fix 构造来定义一般递归函数，但基本上同样的构造可以在没有它的情况下进行。参见练习 23.4.11 和 23.4.12。）

我们在练习 5.2.8 中看到，列表可以以与自然数编码非常相似的方式在无类型 lambda 演算中编码。实际上，一元表示法中的数字就像虚拟元素的列表。将此想法推广到任何类型的元素，我们得到了列表的 Church 编码，其中包含元素 x、y 和 z 的列表表示为一个函数，给定任何函数 f 和起始值 v，计算 f x (f y (f z v))。在 OCaml 术语中，列表表示为其自身的 fold_right 函数。元素类型为 X 的列表类型 List X 定义如下：

```
List X = ∀R. (X→R→R) → R → R;
```

此列表表示的 nil 值易于编写。¹

```
nil = ∀X. (∀R. ∀c:X→R→R. ∀n:R. n) as List X;
```

- nil : ∀X. List X

cons 和 isnil 操作也很简单：

```
cons = ∀X. ∀hd:X. ∀tl:List X. (∀R. ∀c:X→R→R. ∀n:R. c hd (tl [R] c n)) as List X;
```

- cons : ∀X. X → List X → List X

```
isnil = ∀X. ∀l:List X. l [Bool] (∀hd:X. ∀tl:Bool. false) true;
```

- isnil : ∀X. List X → Bool

对于 head 操作，我们需要稍微费点劲。第一个困难是如何处理空列表的 head。我们可以通过回忆，如果语言中有一个通用的固定点算子，就可以用它来构造任何类型的表达式来解决这个问题。事实上，使用类型抽象，我们可以更进一步，编写一个单一的统一函数，给定类型 X，产生一个从 Unit 到 X 的函数，该函数在应用于 unit 时会发散。

```
diverge = ∀X. ∀_:Unit. fix (∀x:X. x);
```

- diverge : ∀X. Unit → X

现在我们可以使用 diverge [X] unit 作为 head [X] nil 的“结果”。

```
head = ∀X. ∀l:List X. l [X] (∀hd:X. ∀tl:X. hd) (diverge [X] unit);
```

- head : ∀X. List X → X

不幸的是，这个定义还不完全是我们想要的：即使应用于非空列表，它也总是会发散。为了获得正确的行为，我们需要稍微重新组织一下，使得当 diverge[X] 作为参数提供给 l 时，实际上不会将其 Unit 参数传递给它。这是通过移动 unit 参数并相应地更改传递给 l 的第一个参数的类型来实现的：

1. 此处的 as 注释有助于类型检查器以可读形式打印 nil 的类型。如我们在 §11.4 中所见，本书中使用的所有类型检查器在打印类型之前都会执行一个简单的缩写折叠步骤，但折叠函数不够智能，无法自动处理像 List 这样的“参数化缩写”。

```
head =
ΛX. λl:List X.
(l [Unit→X] (λhd:X. λtl:Unit→X. λ_:Unit. hd) (diverge [X]))
unit;
```

- head : ∀X. List X → X

也就是说，l 应用于类型为 X→(Unit→X)→(Unit→X) 的函数和类型为 Unit→X 的基值，并构造一个类型为 Unit→X 的函数。在 l 表示空列表的情况下，此结果将是 diverge[X]；但在 l 表示非空列表的情况下，结果将是一个函数，该函数接受 unit 并返回 l 的头元素。最后将 l 的结果应用于 unit 以获取实际的头元素（或者，如果我们运气不好，则是 diverge），因此 head 具有我们期望的类型。

对于 tail 函数，我们使用缩写 Pair X Y（推广自练习 23.4.8 中的 PairNat 类型）来表示第一个组件类型为 X、第二个组件类型为 Y 的对的 Church 编码：

```
Pair X Y = ∀R. (X→Y→R) → R;
```

对上的操作是上面 PairNat 类型操作的简单推广：

- pair : ∀X. ∀Y. X → Y → Pair X Y
- fst : ∀X. ∀Y. Pair X Y → X
- snd : ∀X. ∀Y. Pair X Y → Y

现在 tail 函数可以这样写：

```
tail =
ΛX. λl:List X.
(fst [List X] [List X] (
l [Pair (List X) (List X)]
(λhd:X. λtl:Pair (List X) (List X).
pair [List X] [List X]
(snd [List X] [List X] tl)
(cons [X] hd (snd [List X] [List X] tl))))
(pair [List X] [List X] [nil] [nil] X))));
```

- tail : ∀X. List X → List X

### 23.4.11 练习 [**]: 严格来说，本小节中的示例并未用纯 System F 表达，因为我们使用了 fix 算子来构造一个值，当 head 应用于空列表时将其“返回”。编写 head 的一个替代版本，该版本接受一个额外参数，当列表为空时返回该参数（而不是发散）。

### 23.4.12 练习 [推荐, ***]: 在纯 System F（不使用 fix）中，编写一个类型为

```
∀X. (X→X→Bool) → List X → X → List X
```

的函数 insert，它接受一个比较函数、一个已排序列表和一个新元素，并将元素插入列表的适当位置（即，在所有比它小的元素之后）。接下来，使用 insert 在纯 System F 中构建一个列表排序函数。

### 23.5 基本属性

System F 的基本属性与简单类型 lambda 演算的属性非常相似。特别是，类型保持和进展的证明是我们在第 9 章中看到的证明的简单扩展。

#### 23.5.1 定理 [保持性]: 如果 Γ ⊢ t : T 且 t → t'，则 Γ ⊢ t' : T。

证明：练习 [推荐, ***]。

### 23.5.2 定理 [进展性]: 如果 t 是一个闭合的、类型正确的项，那么要么 t 是一个值，要么存在某个 t' 使得 t → t'。

证明：练习 [推荐, ***]。

System F 还与 λ-演算共享归一化属性——即每个类型正确的程序的求值都会终止。² 与上面的类型安全定理不同，归一化相当难以证明（事实上，考虑到我们可以在纯语言中编写排序函数之类的东西，如我们在练习 23.4.12 中所做，而不诉诸 fix，它竟然成立本身就有些令人惊讶）。这一证明基于第 12 章所介绍方法的推广，是吉拉尔博士论文（1972；另见 Girard, Lafont, and Taylor, 1989）的一项主要成就。从那以后，他的证明技术已被许多其他人分析和重新加工；参见 Gallier (1990)。

### 23.5.3 定理 [归一化]: 类型正确的 System F 项是归一化的。

2. 确实，基于全 beta-归约的更宽松操作语义的 System F 演示具有强归一化属性：从类型正确的项开始的每个归约路径都保证会终止。




### 23.6 擦除、可类型化与类型重构

As we did for \(\lambda_-\) in §9.5, we can define a type erasure function mapping System F terms to untyped lambda-terms by stripping out all their type annotations (including all type abstractions and applications):

```
erase(x) = x
erase(λX:T1 . t2) = λX . erase(t2)
erase(t1 t2) = erase(t1) erase(t2)
erase(ΛX . t2) = erase(t2)
erase(t1 [T2]) = erase(t1)
```

A term M in the untyped lambda-calculus is said to be typable in System F if there is some well-typed term t such that erase(t) = m. The type reconstruction problem then asks, given an untyped term m, whether we can find some well-typed term that erases to m.

Type reconstruction for System F was one of the longest-standing problems in the programming languages literature, remaining open from the early 1970s until it was finally settled (negatively) by Wells in the early 1990s.

#### 23.6.1 THEOREM [WELLS, 1994]: It is undecidable whether, given a closed term m of the untyped lambda-calculus, there is some well-typed term t in System F such that erase(t) = m.

Not only full type reconstruction but also various forms of partial type reconstruction are known to be undecidable for System F. For example, consider the following “partial erasure” function, which leaves intact all typing annotations except the arguments to type applications:

```
erase_p(x) = x
erase_p(λX:T1 . t2) = λX:T1 . erase_p(t2)
erase_p(t1 t2) = erase_p(t1) erase_p(t2)
erase_p(ΛX . t2) = ΛX . erase_p(t2)
erase_p(t1 [T2]) = erase_p(t1) []
```

Note that type applications are still marked (with empty square brackets) in the erased terms; we can see where they must occur, but not what type must be supplied.

### 23.6.2 THEOREM [BOEHM 1985, 1989]: It is undecidable whether, given a closed term s in which type applications are marked but the arguments are omitted, there is some well-typed System F term t such that erase_p(t) = s.

Boehm showed that this form of type reconstruction was just as hard as higher-order unification, hence undecidable. Interestingly, this negative result led directly to a useful partial type reconstruction technique (Pfenning, 1988, 1993a) based on Huet's earlier work on efficient semi-algorithms for higher-order unification (Huet, 1975). Later improvements in this line of development have included using a more refined algorithm for higher-order constraint solving (Dowek, Hardin, Kirchner, and Pfenning, 1996), eliminating the troublesome possibilities of nontermination or generation of non-unique solutions. Experience with related algorithms in languages such as LEAP (Pfenning and Lee, 1991), Elf (Pfenning, 1989), and FX (O'Toole and Gifford, 1989) has shown them to be quite well behaved in practice.

A different approach to partial type reconstruction was sparked by Perry's observation that first-class existential types (see Chapter 24) can be integrated with ML's datatype mechanism (Perry, 1990); the idea was further developed by Läufer and Odersky (Läufer, 1992; Läufer and Odersky, 1994). In essence, datatype constructors and destructors can be regarded as explicit type annotations, marking where values must be injected into and projected from disjoint union types, where recursive types must be folded and unfolded, and (when existentials are added) where packing and unpacking must occur. This idea was extended to include first-class (impredicative) universal quantifiers by Rémy (1994). A more recent proposal by Odersky and Läufer (1996), further developed by Garrigue and Rémy (1997), conservatively extends ML-style type reconstruction by allowing programmers to explicitly annotate function arguments with types, which may (unlike the annotations that can be inferred automatically) contain embedded universal quantifiers, thus partly bridging the gap between ML and more powerful impredicative systems. This family of approaches to type reconstruction has the advantage of relative simplicity and clean integration with the polymorphism of ML.

A pragmatic approach to partial type reconstruction for systems involving both subtyping and impredicative polymorphism, called local type inference (or local type reconstruction), was proposed by Pierce and Turner (1998; also see Pierce and Turner, 1997; Hosoya and Pierce, 1999). Local type inference has appeared in several recent language designs, including GJ (Bracha, Odersky, Stoutamire, and Wadler, 1998) and Funnel (Odersky and Zenger, 2001), the latter introducing a more powerful form called colored local type inference (Odersky, Zenger, and Zenger, 2001).

A simpler but less predictable greedy type inference algorithm was proposed by Cardelli (1993); similar algorithms have also been used in proof-checkers for dependent type theories, such as NuPrl (Howe, 1988) and Lego (Pollack, 1990). The idea here is that any type annotation may be omitted by the programmer: a fresh unification variable X will be generated for each one by the parser. During typechecking, the subtype-checking algorithm may be asked to check whether some type S is a subtype T, where both S and T may contain unification variables. Subtype-checking proceeds as usual until a subgoal of the form X <: T or T <: X is encountered, at which point X is instantiated to T, thus satisfying the immediate constraint in the simplest possible way. However, setting X to T may not be the best possible choice, and this may cause later subtype-checks for types involving X to fail when a different choice would have allowed them to succeed; but, again, practical experience with this algorithm in Cardelli's implementation and in an early version of the Pict language (Pierce and Turner, 2000) shows that the algorithm's greedy choice is correct in nearly all cases. However, when it goes wrong, the greedy algorithm's behavior can be quite puzzling to the programmer, yielding mysterious errors far from the point where a suboptimal instantiation is made.

### 23.6.3 Exercise (****): The normalization property implies that the untyped term omega = (\lambda x. x x) (\lambda y. y y) cannot be typed in System F, since reduction of omega never reaches a normal form. However, it is possible to give a more direct, "combinatorial" proof of this fact, using just the rules defining the typing relation.

- 1. Let us call a System F term *exposed* if it is a variable, an abstraction \lambda X:T. t, or an application t s (i.e., if it is *not* a type abstraction \lambda X. t or type application t [T]). Show that if t is well typed (in some context) and erase(t) = m, then there is some exposed term s such that erase(s) = m and s is well typed (possibly in a different context).

- 2. Write \lambda \overline{X}. t as shorthand for a nested sequence of type abstractions of the form \lambda X_1. ... \lambda X_n. t. Similarly, write t [\overline{A}] for a nested sequence of type applications ((t [A_1]) ... [A_{n-1}]) [A_n] and \forall \overline{X}. T for a nested sequence of polymorphic types \forall X_1. ... \forall X_n. T. Note that these sequences are allowed to be empty. For example, if \overline{X} is the empty sequence of type variables, then \forall \overline{X}. T is just T. Show that if erase(t) = m and \Gamma \vdash t : T, then there exists some s of the form \lambda \overline{X}. (u [\overline{A}]), for some sequence of type variables \overline{X}, some sequence of types \overline{A}, and some exposed term u, with erase(s) = m and \Gamma \vdash s : T.

- 3. Show that if t is an exposed term of type T (under \Gamma) and erase(t) = m n, then t has the form s u for some terms s and u such that erase(s) = m and erase(u) = n, with \Gamma \vdash s : U \rightarrow T and \Gamma \vdash u : U.

- 4. Suppose x : T \in \Gamma. Show that if \Gamma \vdash u : U and erase(u) = x s, then either (a) T = \forall \overline{X}. X_i, where X_i \in \overline{X}, or else (b) T = \forall \overline{X_2}. X_1 \rightarrow T_2, where [\overline{X_1} \overline{X_2} \vdash A | T_1] = [\overline{X_1} \vdash B] (\forall \overline{Z}. T_1 \rightarrow T_2) for some sequences of types \overline{A} and \overline{B} with [\overline{A}] = [\overline{X_1} \overline{X_2}] and [\overline{B}] = [\overline{X_1}].





- 5. 证明如果 erase(s) = λx.m 且 Γ ⊢ s : S，则 S 具有形式 ∀X̄.S₁→S₂，其中 X̄、S₁ 和 S₂ 为某些类型。

- 6. 定义类型 T 的最左叶子如下：

leftmost-leaf(X) = X
leftmost-leaf(S→T) = leftmost-leaf(S)
leftmost-leaf(∀X.S) = leftmost-leaf(S)

证明如果 [X̄₁, X̄₂ → T̄] (∀Ȳ.T₁) = [X̄₁ → B̄] (∀Ȳ. (∀Ȳ.T₁)→T₂)，则必有 leftmost-leaf(T₁) = Xᵢ，其中 Xᵢ ∈ X̄₁X̄₂。

- 7. 证明 omega 在 System F 中不可类型化。

### 23.7 擦除与求值顺序

图 23-1 中给出的 System F 的运行语义是一种类型传递语义：当多态函数遇到类型参数时，类型实际上会被替换到函数体中。第 25 章中的 System F ML 实现正是如此。

对于基于 System F 的编程语言的更现实的解释器或编译器，这种在运行时操作类型的方式可能会带来显著开销。而且，很容易看出类型注解在运行时不起重要作用，因为没有任何运行时决策基于类型：我们可以取一个类型正确的程序，以任意方式重写其类型注解，并获得行为完全相同的程序。出于这些原因，许多多态语言改为采用类型擦除语义，即在类型检查阶段后擦除所有类型，并对结果的无类型术语进行解释或编译为机器代码。³

3. 在某些语言中，像强制转换（§15.5）这样的特性的存在迫使采用类型传递实现。这些语言的高性能实现通常试图在运行时仅保留一种残留形式的类型信息，例如，仅将类型传递给可能实际使用它们的多态函数。

然而，在功能齐全的编程语言中，可能包含可变引用单元或异常等副作用特性，类型擦除函数需要比 §23.6 中的完全擦除函数定义得更精细一些。例如，如果我们用抛出异常的原语 error（§14.1）扩展 System F，那么术语

```
let f = (\x.error) in 0;
```

求值为 0，因为 λx.error 是一个语法值，其体中的 error 永远不会被求值，而其擦除

```
let f = error in 0;
```

在求值时会引发异常。⁴ 这表明类型抽象确实起着重要的语义作用，因为它们在按值求值策略下停止求值，因此可以推迟或阻止副作用原语的求值。

我们可以通过引入一种适用于按值求值的新擦除形式来修复这一差异，其中我们将类型抽象擦除为术语抽象

erase_v(x) = x
erase_v(λx:T1.t2) = λx. erase_v(t2)
erase_v(t1 t2) = erase_v(t1) erase_v(t2)
erase_v(λX.t2) = λ_. erase_v(t2)
erase_v(t1 [T2]) = erase_v(t1) dummyv

其中 dummyv 是某个任意的无类型值，例如 unit。⁵ 这种新擦除函数的适用性体现在它与无类型求值“交换”的观察上，即擦除和求值可以按任意顺序执行：

#### 23.7.2 定理：如果 erase_v(t) = u，则要么 (1) t 和 u 根据各自的求值关系都是正规形式，要么 (2) t → t' 且 u → u'，并且 erase_v(t') = u'。

### 23.8 System F 的片段

System F 的优雅与强大使其在多态性理论研究中占据核心地位。然而，对于语言设计而言，类型重构的丧失有时被认为是为一种很少使用其全部功能的特性付出的代价过于沉重。这导致了针对 System F 受限片段的各种提议，这些片段具有更易处理的重构问题。

其中最流行的是 ML 的 let-多态性（§22.7），有时被称为 *前缀多态性*，因为它可以被视为 System F 的一个片段，其中类型变量仅范围于无量词类型（*单态类型*），并且量化类型（*多态类型*，或 *类型方案*）不允许出现在箭头的左侧。ML 中 let 的特殊作用使得精确表述这种对应关系稍微棘手一些；详情见 Jim (1995)。

System F 的另一个广泛研究的限制是 *二阶多态性*，由 Leivant (1983) 引入，并由许多其他人进一步研究（参见 Jim, 1995, 1996）。如果将类型画成树，且从根到 ∀ 量词的任何路径都不经过 2 个或更多箭头的左侧，则该类型被称为二阶。例如，(∀X.X→X)→Nat 是二阶，Nat→Nat 和 Nat→(∀X.X→X)→Nat→Nat 也是，但 ((∀X.X→X)→Nat)→Nat 不是。在二阶系统中，所有类型都限制为二阶。该系统比前缀（ML）片段稍强，因为它可以为更多无类型 lambda 项分配类型。

Kfoury 和 Tiuryn (1990) 证明了 System F 二阶片段的类型重构复杂度与 ML 相同（即 DEXPTIME-完全）。Kfoury 和 Wells (1999) 给出了二阶系统的第一个正确类型重构算法，并表明 System F 中三阶及更高阶的类型重构是不可判定的。

二阶限制可以应用于量词以外的其他强大类型构造子。例如，*交叉类型*（参见 §15.7）可以通过排除交叉出现在 2 个或更多箭头左侧的类型来限制为二阶（Kfoury, Mairson, Turbak, and Wells, 1999）。System F 和一阶交叉类型系统的二阶片段密切相关。事实上，Jim (1995) 表明它们可以为完全相同的无类型术语分配类型。

4. 这与我们在 §22.7 中看到的引用与 ML 风格 let-多态性的不健全组合相关的问题有关。该示例中 let-体的泛化对应于此处的显式类型抽象。

23.7.1 练习（**）：将第 335 页的不健全示例翻译成带引用的 System F（图 13-1）。

5. 相比之下，我们在 §22.7 中为了在存在副作用的情况下恢复 ML 风格类型重构的健全性而强加的值限制确实会擦除类型抽象——泛化类型变量本质上是擦除类型抽象的相反操作——但它通过仅在推断的类型抽象将紧邻术语抽象或其他语法值构造子时才允许此类泛化来确保健全性，因为这些也会停止求值。

### 23.9 参数化多态性

回顾 §23.4 中我们如何定义 Church 布尔类型 CBool

```
CBool = ∀X.X→X→X;
```

以及常量 tru 和 fls：

```
tru = ΛX. λt:X. λf:X. t;
```

- tru : CBool
- fls = λX. λt:X. λf:X. f;
- fls : CBool

给定类型 CBool，我们实际上可以相当机械地编写 tru 和 fls 的定义，只需查看类型的结构。由于 CBool 以 ∀ 开头，任何 CBool 类型的值都必须是类型抽象，因此 tru 和 fls 都必须以 λX 开头。然后，由于 CBool 的主体是箭头类型 X→X→X，此类型的每个值都必须接受两个 X 类型的参数——即，tru 和 fls 的主体都必须以 λt:X.λf:X 开头。最后，由于 CBool 的结果类型是 X，任何 CBool 类型的值都必须返回一个 X 类型的元素。但由于 X 是参数，我们可能返回的此类型的唯一值是绑定变量 t 和 f——我们无法自行获取或构造此类型的其他值。换句话说，tru 和 fls 本质上是类型 CBool 的唯一术语。严格来说，CBool 包含一些其他术语，如 (λb:CBool.b) tru，但直观上很明显，它们每一个都必须表现得像 tru 或 fls。

这一观察是参数化多态性这一强大原则的简单结果，该原则形式化了多态程序的统一行为。参数化多态性由 Reynolds (1974, 1983) 引入，并由 Reynolds (1984, Reynolds and Plotkin, 1993)、Bainbridge et al. (1990)、Ma (1992)、Mitchell (1986)、Mitchell and Meyer (1985)、Hasegawa (1991)、Pitts (1987, 1989, 2000)、Abadi, Cardelli, Curien, and Plotkin (Abadi, Cardelli, and Curien, 1993; Plotkin and Abadi, 1993; Plotkin, Abadi, and Cardelli, 1994)、Wadler (1989, 2001) 等人进一步探讨，连同相关概念。有关通俗介绍，请参见 Wadler (1989)。

### 23.10 非循环定义性

System F 的多态性通常被称为非循环定义性。一般来说，如果一个定义（集合、类型等）涉及一个量词，其域包含正在定义的事物本身，则该定义被称为“非循环定义性”。例如，在 System F 中，类型 T = ∀X.X→X 中的类型变量 X 范围涵盖所有类型，包括 T 本身（因此，例如，我们可以在类型 T 上实例化类型 T 的术语，得到从 T 到 T 的函数）。另一方面，ML 中的多态性通常被称为循环定义性（或分层性），因为类型变量的范围被限制为不包含量词的单态类型。

“循环定义性”和“非循环定义性”这两个术语起源于逻辑。Quine (1987) 对其历史提供了清晰的总结：


在与亨利·庞加莱的交流中……罗素暂且将[罗素]悖论归结为他所谓的恶性循环谬误。这种“谬误”在于通过一个成员资格条件来指定一个类，该条件直接或间接地引用了一系列类，其中一个类正是正在被指定的那个类。例如，罗素悖论背后的成员资格条件是非自成员资格：x不是x的成员。悖论源于让成员资格条件中的x（在其他事物中）成为由该成员资格条件所定义的那个类本身。罗素和庞加莱将这样的成员资格条件称为非前称性的，并将其作为指定类的一种手段予以排除。集合论的悖论，包括罗素的和其他人的悖论，就这样被拆解了……

说到术语，“前称性”和“非前称性”从何而来？我们关于类和成员资格条件的那句破旧陈词滥调，用罗素的话说，就是每个谓词都确定一个类；然后他通过从那些不再被视为确定类的成员资格条件中撤销“前称性”的称号，来适应这句陈词滥调的破旧。因此，“前称性”并不特指层级方法，或渐进构建的隐喻；那只是罗素和庞加莱关于应接受哪些成员资格条件作为类前称性的（或“前称性的”）特定提议。但很快尾巴就摇起了狗。如今，前称集合论就是构造集合论，而非前称定义严格如上文段落所解释，无论人们选择将哪些成员资格条件视为确定类。

### 23.11 注释

关于System F的进一步阅读可参见雷诺兹的入门文章（1990）及其《编程语言理论》（1998b）。

## 24 存在类型

在考察了类型系统中全称量词的作用（第23章）之后，自然会想到存在量词是否在编程中也有用。确实，如果它们有用，则为数据抽象和信息隐藏提供了优雅的基础。

### 24.1 动机

存在类型从根本上并不比全称类型更复杂（事实上，我们将在§24.3中看到存在类型可以简单地用全称类型来编码）。然而，存在类型的引入和消除形式在语法上比与全称类型相关的简单类型抽象和应用要稍微繁琐一些，有些人最初会觉得它们有点令人困惑。以下直觉可能有助于度过这个阶段。

第23章中的全称类型可以从两种不同的方式来看待。一种逻辑直觉是，类型∀X.T的一个元素是一个值，对于所有S的选择，它都具有类型[X ↦ S]T。这种直觉对应于行为的类型擦除观点：例如，多态恒等函数ΛX.λx:X.x擦除为无类型恒等函数λx.x，它将任何类型S的参数映射为同一类型的结果。相比之下，一种更*操作直觉*是，∀X.T的一个元素是一个函数，它将类型S映射为具有类型[X ↦ S]T的专门化项。这种直觉对应于我们在第23章中对System F的定义，其中类型应用的归约被视为一个实际的计算步骤。

同样，有两种不同的方式来看待存在类型，写作{∃X, T}。*逻辑直觉*是，{∃X, T}的一个元素是某个类型S的[X ↦ S]T类型的值。另一方面，操作直觉是，{∃X, T}的一个元素是一个对，写作{*S, t}，由一个类型S和一个类型为[X ↦ S]T的项t组成。

本章将强调存在类型的操作观点，因为它在存在类型与编程语言中发现的模块和抽象数据类型之间提供了更贴近的类比。我们对存在类型的具体语法反映了这种类比：我们写作{∃X, T}——花括号强调存在值是一种元组形式——而不是更标准的记法∃X. T。

要理解存在类型，我们需要知道两件事：如何构建（或引入，按§9.4的术语）栖居于其中的元素，以及如何在计算中使用（或消除）这些值。

存在类型的值通过将一个类型与一个项配对来引入，写作{*S, t}。1 一个有用的具体直觉是，将类型{∃X, T}的值{*S, t}视为一种简单的包或模块，具有一个（隐藏的）类型组件和一个项组件。2 类型S通常被称为隐藏的表示类型，或者有时（为了强调与逻辑的联系，参见§9.4）该包的见证类型。例如，包p = {*Nat, {a=5, f=λx:Nat. succ(x)}}具有存在类型{∃X, {a:X, f:X->X}}。p的类型组件是Nat，值组件是一个记录，包含类型为X的字段a和类型为X->X的字段f，对于某个X（即Nat）。

同一个包p也具有类型{∃X, {a:X, f:X->Nat}}，因为其右侧组件是一个带有字段a和f的记录，类型分别为X和X->Nat，对于某个X（即Nat）。这个例子表明，一般来说，类型检查器无法自动决定给定包属于哪个存在类型：程序员必须指定想要的是哪一个。做到这一点的最简单方法就是为每个包添加一个明确给出其预期类型的注解。因此，存在类型的完整引入形式将如下所示，

```
p = {"Nat, {a=5, f=λx:Nat. succ(x)} as {∃X, {a:X, f:X->X}};
```

+   ▶ p : {∃X, {a:X, f:X->X}}

1 我们用*标记对的类型组件，以避免与普通项类型（§11.7）混淆。存在引入的另一种常见记法是pack X=S with t。

2 显然，人们可以想象将这些模块推广到许多类型和/或项组件，但让我们坚持每种各一个，以保持记法易于处理。多个类型组件的效果可以通过嵌套单类型存在类型来实现，而多个项组件的效果可以通过使用元组或记录作为右侧组件来实现：

```
⟨*S1, *S2, t1, t2⟩ def = ⟨*S1, ⟨*S2, ⟨t1, t2⟩⟩⟩
```

或者（同一个包，不同的类型）：

```
p1 = {"Nat, {a=5, f=λx:Nat. succ(x)}} as {∃X, {a:X, f:X→Nat}};
```

+   ▶ p1 : {∃X, {a:X, f:X→Nat}}

由as引入的类型注解与§11.4中引入的归属构造类似，它允许_任何_项被注解为其预期类型。我们本质上将单个归属作为包构造的具体语法的一部分。存在引入的类型规则如下：

```
Γ ⊢ t₂ : [X → U]T₂
----------------------------
Γ ⊢ {*U, t₂} as {∃X.T₂} : {∃X.T₂}   (T-PACK)
```

关于这条规则需要注意的一点是，具有不同隐藏表示类型的包可以栖居于同一个存在类型。例如：

```
p2 = {"Nat, 0} as {∃X,X};
```

+   ▶ p2 : {∃X, X}

```
p3 = {"Bool, true} as {∃X,X};
```

+   ▶ p3 : {∃X, X}

或者，更有用的是：

```
p4 = {"Nat, {a=0, f=λx:Nat. succ(x)}} as {∃X, {a:X, f:X→Nat}};
```

+   ▶ p4 : {∃X, {a:X, f:X→Nat}}

```
p5 = {"Bool, {a=true, f=λx:Bool. 0}} as {∃X, {a:X, f:X→Nat}};
```

+   ▶ p5 : {∃X, {a:X, f:X→Nat}}

#### 24.1.1 练习[⋆]：以下是同一主题的三个变体：

```
p6 = {"Nat, {a=0, f=λx:Nat. succ(x)}} as {∃X, {a:X, f:X→X}};
```

+   ▶ p6 : {∃X, {a:X, f:X→X}}

```
p7 = {"Nat, {a=0, f=λx:Nat. succ(x)}} as {∃X, {a:X, f:Nat→X}};
```

+   ▶ p7 : {∃X, {a:X, f:Nat→X}}

```
p8 = {"Nat, {a=0, f=λx:Nat. succ(x)}} as {∃X, {a:Nat, f:Nat→Nat}};
```

+   ▶ p8 : {∃X, {a:Nat, f:Nat→Nat}}

这些在哪些方面不如p4和p5有用？




新的语法形式

```
t ::= ...
   {*T, t} as T    packing
   let {X, x}=t in t   unpacking

v ::= ...
   {*T, v} as T    package value

T ::= ...
   {∃X, T}    existential type
```

```
t12 → t'12
{*T11, t12} as T1
→ {*T11, t'12} as T1
(E-PACK)

t1 → t'1
let {X,x}=t1 in t2
→ let {X,x}=t'1 in t2
(E-UNPACK)

New typing rules
Γ ⊢ t2 : [X → U]T2
Γ ⊢ {*U, t2} as {∃X, T2}
   : {∃X, T2}
(T-PACK)

Γ ⊢ t1 : {∃X, T12}
Γ, X, x:T12 ⊢ t2 : T2
Γ ⊢ let {X,x}=t1 in t2 : T2
(T-UNPACK)
```

```
New evaluation rules
let {X,x}=({*T11, v12} as T1) in t2
→ [X → T11][x → v12]t2
(E-UNPACKPACK)
```

图 24-1：存在类型

与模块的类比也为存在消除构造提供了有帮助的直觉。如果存在包对应于一个模块，那么包消除就像一个 open 或 import 指令：它允许模块的组件在程序的其他部分中使用，但保持模块类型组件的身份抽象。这可以通过一种模式匹配绑定来实现：

```
Γ ⊢ t1 : {∃X, T12}   Γ, X, x:T12 ⊢ t2 : T2
------------------------------------------- (T-UNPACK)
Γ ⊢ let {X, x}=t1 in t2 : T2
```

也就是说，如果 t1 是一个产生存在包的表达式，那么我们可以将其类型和项组件绑定到模式变量 X 和 x，并用它们来计算 t2。（存在消除的另一种常见具体语法是 open t1 as (X, x) in t2。）

例如，取上面定义的包 p4，其类型为 {∃X, {a:X, f:X→Nat}}。消除表达式

```
let {X,x}=p4 in (x.f x.a);
```

+   > 1 : Nat

它打开 p4 并使用其主体中的字段（x.f 和 x.a）来计算一个数值结果。消除形式的主体也可以涉及类型变量 X：

```
let {X,x}=p4 in (\y:X. x f y) x.a;
```

+   > 1 : Nat

包的表示类型在对主体进行类型检查时被保持抽象，这意味着对 x 允许的唯一操作是由其“抽象类型”{a:X, f:X→Nat}所保证的操作。特别是，我们不允许将 x.a 具体地用作一个数字：

```
let {X,x}=p4 in succ(x.a);
```

+   > Error: argument of succ is not a number

这一限制很有道理，因为我们上面看到，一个与 p4 具有相同存在类型的包可能使用 Nat 或 Bool（或任何其他东西）作为其表示类型。

存在消除构造的类型检查可能失败的另一种更微妙的方式是：在规则 T-UNPACK 中，类型变量 X 出现在计算 t2 的类型的上下文中，但不出现在规则结论的上下文中。这意味着结果类型 T2 不能包含自由的 X，因为结论中任何 X 的自由出现都将超出作用域。

```
let {X,x}=p in x.a;
```

+   > Error: Scoping error!

这一点在 §25.5 中有更详细的讨论。

存在类型的计算规则很简单：

```
let {X,x}={*T11, v12} as T12} in t2
|-> [X -> T11][x -> v12]t2 (E-UNPACKPACK)
```

如果 let 的第一个子表达式已经归约为一个具体的包，那么我们可以用这个包的组件替换主体 t2 中的变量 X 和 x。从与模块的类比来看，这条规则可以被视为一个链接步骤，其中指向单独编译模块的组件的符号名称（X 和 x）被模块的实际内容所替换。

由于类型变量 X 被这条规则替换掉了，生成的程序实际上可以具体地访问包的内部。这只是我们多次见过的一个现象的又一个例子：随着计算的进行，表达式可能变得“更具类型”——特别是，一个类型错误的表达式可以归约为一个类型正确的表达式。

定义将存在类型扩展到 System F 的规则在图 24-1 中总结。

### 24.2 使用存在类型的数据抽象

介绍性章节（§1.2）认为，类型系统的用途远远超出了检测像 2+true 这样的小规模编程错误的作用：它们还为大规模编程提供了关键支持。特别是，类型可以用来强制执行不仅语言内置的抽象，而且程序员定义的抽象——即，不仅保护机器免受程序的影响，还保护程序的各个部分免受彼此的影响。3

3. 为了公平起见，我们应该指出，类型不是保护程序员定义抽象的唯一方式。在无类型语言中，可以使用函数闭包、对象或特殊用途构造（如 MzScheme 的 units（Flatt and Felleisen, 1998））来实现类似效果。

本节考虑两种不同的抽象风格——经典抽象数据类型和对象——使用存在类型作为讨论的共同框架。

与我们在第 18 章中已经遇到的对象编码不同，本节中的所有示例都是纯函数式程序。这纯粹是一种说明性选择：模块化和抽象机制几乎与所定义抽象的有状态性或无状态性完全正交。（练习 24.2.2 和 24.2.4 通过开发文本中一些纯函数式示例的有状态版本来说明这一点。）这里偏好纯函数式示例的原因是：(1) 这意味着我们的示例处于一个更简单、更经济的形式框架中；(2) 使用纯函数式程序有时会使类型问题更有趣（及其解决方案也相应地更具启发性）。这样做的原因是，在命令式编程中，可变变量提供了一个“侧信道”，允许程序遥远部分之间直接通信。在纯函数式程序中，程序不同部分之间传递的所有信息都必须通过函数的参数和结果，在那里它对类型系统是“可见”的。这在对象的情况下尤其正确，这将迫使我们将某些重要特性（子类型和继承）的处理推迟到第 32 章，届时我们将拥有更强大的类型论工具。

### 抽象数据类型

常规抽象数据类型（或 ADT）由以下部分组成：(1) 类型名 A，(2) 具体表示类型 T，(3) 用于创建、查询和操作类型 T 值的一些操作的实现，以及 (4) 封装表示和操作的抽象边界。在这个边界内，类型的元素被具体地看待（具有类型 T）。在边界外，它们被抽象地看待，具有类型 A。类型 A 的值可以传递、存储在数据结构中等，但不能直接检查或更改——对 A 允许的唯一操作是 ADT 提供的操作。

例如，下面是一个纯函数式计数器抽象数据类型的声明，使用类似于 Ada（美国国防部，1980）或 Clu（Liskov 等人，1981）的伪代码表示法。

```
ADT counter =
type Counter
representation Nat
signature
new : Counter,
get : Counter->Nat,
inc : Counter->Counter;
operations
new = 1,
get = \i:Nat. i,
inc = \i:Nat. succ(i);
counter.get (counter.inc counter.new);
```

抽象类型名是 Counter；其具体表示是 Nat。操作的实现具体地处理 Counter 对象，作为 Nats：new 只是常量 1；inc 操作是后继函数；get 是恒等函数。签名部分指定了这些操作在外部如何使用，将它们具体类型中的一些 Nat 实例替换为 Counter。抽象边界从 ADT 关键字延伸到终止分号；在程序的其余部分（即最后一行），Counter 与 Nat 之间的关联被打破，因此对常量 counter.new 唯一能做的事情是将其作为参数传递给 counter.get 或 counter.inc。

我们可以将这个伪代码几乎逐字地翻译成我们的存在类型演算。我们首先创建一个包含 ADT 内部的存在包：

```
counterADT =
{*Nat,
{new = 1,
get = \i:Nat. i,
inc = \i:Nat. succ(i)}
as {Counter,
{new: Counter,
get: Counter->Nat,
inc: Counter->Counter}};
```




counterADT : {|Counter,
{new:Counter,get:Counter->Nat,inc:Counter->Counter}|}

我们然后打开该包，引入类型变量 Counter 作为包中隐藏表示类型的占位符，以及术语变量 counter 以提供对操作的访问：

```
let {Counter,counter} = counterADT in
counter.get (counter.inc counter.new);
```

+   2 : Nat

与语法糖化的伪代码相比，使用存在类型的版本稍微难读一些，但两者在结构上是相同的。

一般来说，打开存在包的 let 的主体包含程序的其余部分：

```
let {Counter,counter} = <counter package> in
<rest of program>
```

在其余部分中，类型名 Counter 可以像语言内置的基础类型一样使用。我们可以定义操作计数器的函数：

```
let {Counter,counter} = counterADT in
let add3 = \c:Counter. counter.inc (counter.inc (counter.inc c)) in
counter.get (add3 counter.new);
```

+   4 : Nat

我们甚至可以定义新的抽象数据类型，其表示涉及计数器。例如，以下程序定义了一个触发器的 ADT，使用计数器作为其（并非特别高效）的表示类型：

```
let {Counter,counter} = counterADT in
let {FlipFlop,flipflop} =
{*Counter,
{new = counter.new,
read = \c:Counter. iseven (counter.get c),
toggle = \c:Counter. counter.inc c,
reset = \c:Counter. counter.new}
as {FlipFlop,
{new: FlipFlop, read: FlipFlop->Bool,
toggle: FlipFlop->FlipFlop, reset: FlipFlop->FlipFlop}} in
flipflop.read (flipflop.toggle (flipflop.toggle flipflop.new));
```

+   false : Bool

这样，大型程序可以被分解为一长串 ADT 声明，每个声明使用其前驱提供的类型和操作来实现自己的类型和操作，并将其作为清晰、定义良好的抽象打包给其后继者。

我们在此进行的这种信息隐藏的一个关键属性是表示独立性。我们可以替换 Counter ADT 的另一种实现——例如，一种内部表示是包含 Nat 的记录而不仅仅是单个 Nat 的实现，

```
counterADT =
{*[x:Nat],
{new = {x=1},
get = \i:[x:Nat]. i.x,
inc = \i:[x:Nat]. {x=succ(i.x)}}
as {Counter,
{new: Counter, get: Counter->Nat, inc: Counter->Counter}};
```

```
▶ counterADT : {Counter,
{new:Counter,get:Counter->Nat,inc:Counter->Counter}}
```

充满信心，整个程序将保持类型安全，因为我们保证程序的其余部分不能访问 Counter 的实例，除非使用 get 和 inc。

经验表明，基于抽象数据类型的编程风格可以大大提高大型系统的健壮性和可维护性。这有几个原因。首先，这种风格限制了对程序的更改范围。正如我们刚才看到的，我们可以用另一个实现替换一个 ADT 的实现，可能同时更改其具体表示类型及其操作的实现，而不影响程序的其余部分，因为存在包的类型规则确保程序的其余部分不能依赖于 ADT 的内部表示。其次，它鼓励程序员通过使 ADT 的签名尽可能小来限制程序各部分之间的依赖。最后，也许最重要的是，通过使操作的签名显式化，它迫使程序员思考设计抽象。

#### 24.2.1 练习 [推荐, ***]: 按照上面示例的模型，定义一个数字栈的抽象数据类型，包含操作 new、push、top（返回当前栈顶元素）、pop（返回不含栈顶元素的新栈）和 isempty。使用练习 23.4.3 中引入的 List 类型作为底层表示。编写一个简单的主程序，创建一个栈，将几个数字压入栈中，并获取其栈顶元素。此练习最好在线完成。使用 fullomega 检查器，并将文件 test.f（其中包含 List 构造函数及相关操作的定义）的内容复制到你自己的输入文件顶部。

### 24.2.2 练习 [推荐, **]: 构建一个 *可变* 计数器的 ADT，使用第 13 章中定义的练习单元。将 new 从常量更改为接受 Unit 参数并返回 Counter 的函数，并将 inc 操作的结果类型更改为 Unit 而不是 Counter。（fullomega 检查器除了存在类型外还提供引用。）

## 存在对象

我们在上一小节中看到的“打包然后打开”惯用法，是使用存在包进行 ADT 风格编程的标志。一个包定义一个抽象类型及其相关操作，我们在构建每个包后立即打开它，为抽象类型绑定一个类型变量，并以抽象方式暴露 ADT 的操作。在本节中，我们展示了一种简单的 *对象风格* 数据抽象也可以被视为基于存在类型的不同编程惯用法。该对象模型在第 32 章中进一步发展。

我们将再次使用简单的计数器作为运行示例，就像我们在上面的存在 ADT 中以及在第 18 和 19 章中早先接触对象时所做的那样。我们再次选择纯函数式风格，其中向计数器发送 inc 消息不会就地更改其内部状态，而是返回一个带有递增内部状态的 *全新* 计数器对象。

计数器对象包含两个基本组件：一个数字（其内部状态）和一对方法 get 和 inc，可用于操作状态。我们还需要确保查询或更新状态的唯一方式是使用这两种方法之一。这可以通过将状态和方法封装在存在包中，抽象状态的类型来实现。例如，持有值 5 的计数器对象可以写成

```
c = {*Nat,
 {state = 5,
 methods = {get = \x:Nat. x,
 inc = \x:Nat. succ(x)}}}
 as Counter;
```

其中：

```
Counter = {*X, {state:X, methods: {get:X→Nat, inc:X→X}}};
```

要使用计数器对象的方法，我们打开存在包，并将其 methods 中的适当元素应用到其 state 字段。例如，要获取 c 的当前值，可以写成：

```
let {X,body} = c in body.methods.get(body.state);
```

+   ▶ 5 : Nat

更一般地，我们可以定义一个小函数，向任何计数器“发送 get 消息”：

```
sendget = λc:Counter.
let {X,body} = c in
body.methods.get(body.state);
```

+   ▶ sendget : Counter → Nat

调用计数器对象的 inc 方法稍微复杂一些。如果我们简单地像 get 那样做，类型检查器会报错

```
let {X,body} = c in body.methods.inc(body.state);
```

+   ▶ Error: Scoping error!

因为类型变量 X 在 let 主体的类型中是自由的。确实，我们写的内容也不符合直觉，因为 inc 方法的结果是一个裸露的内部状态，而不是一个对象。为了同时满足类型检查器和我们对调用 inc 应该做什么的非正式理解，我们必须取这个全新的内部状态，并将其重新打包为一个计数器对象，使用与原始对象相同的方法记录和相同的内部状态类型：

```
c1 = let {X,body} = c in
{*X,
{state = body.methods.inc(body.state),
methods = body.methods}}
as Counter;
```

更一般地，要向计数器“发送 inc 消息”，可以写成：

```
sendinc = λc:Counter.
let {X,body} = c in
{*X,
{state = body.methods.inc(body.state),
methods = body.methods}}
as Counter;
```

+   ▶ sendinc : Counter → Counter

对计数器的更复杂操作可以用这两个基本操作来实现：

```
add3 = Λc:Counter. sendinc (sendinc (sendinc c));
▶ add3 : Counter → Counter
```

#### 24.2.3 练习 (推荐, ***): 使用 Counter 对象作为其内部表示类型实现 FlipFlop 对象，以上面的 FlipFlop ADT 为模型。

### 24.2.4 练习 (推荐, **): 使用 fullomega 检查器实现 Counter 对象的有状态变体，遵循练习 24.2.2。

## 对象 vs. ADTs

上一节的示例并不构成面向对象编程的完整模型。我们在第 18 和 19 章中看到的许多特性，包括子类型、类、继承以及通过 self 和 super 进行的递归，这里都缺失。我们将在第 32 章中回到对这些特性的建模，届时我们会对类型系统进行一些必要的改进。但在这些简单对象与之前讨论的 ADT 之间，已经可以做出几个有趣的比较。

在最粗略的层面上，这两种编程惯用法处于光谱的两端：使用 ADT 编程时，包在构建后立即打开；另一方面，当包用于建模对象时，它们会尽可能长时间地保持关闭——直到必须打开它们以便将其中一个方法应用到内部状态的那一刻。

这一差异的一个后果是，“计数器的抽象类型”在两种风格中指代不同的事物。在 ADT 风格的程序中，add3 函数等客户端代码操作的计数器值是底层表示类型（例如，简单数字）的元素。在对象风格的程序中，每个计数器都是一个完整的包——不仅包含一个数字，还包含 get 和 inc 方法的实现。这种风格差异体现在：在 ADT 风格中，类型 Counter 是由 let 构造引入的绑定类型变量，而在对象风格中，Counter 代表整个存在类型

```
{∃X, {state:X, methods: {get:X→Nat, inc:X→X}}}.
```

因此，在运行时，从计数器 ADT 生成的所有计数器值都只是同一内部表示类型的裸露元素，并且只有一个针对该内部表示的计数器操作实现。相比之下，每个计数器对象都携带其自身的表示



type together with its own set of methods that work for this representation type.

与其自身的一组方法一起的类型，这些方法适用于这种表示类型。

These differences between objects and ADTs leads to contrasting pragmatic advantages. One obvious one is that, since each object chooses its own representation and carries its own operations, a single program can freely intermix many different implementations of the same object type. This is particularly convenient in the presence of subtyping and inheritance: we can define a single, general class of objects and then produce many different refinements, each with its own slightly (or completely) different representation. Since instances of these refined classes all share the same general type, they can be manipulated by the same generic code, stored together in lists, etc.

对象与 ADT 之间的这些差异导致了截然不同的实用优势。一个明显的优势是，由于每个对象都选择自己的表示并携带自己的操作，单个程序可以自由地混合同一对象类型的许多不同实现。在存在子类型和继承的情况下，这尤其方便：我们可以定义一个单一的、通用的对象类，然后产生许多不同的细化，每个细化都有自己略有（或完全）不同的表示。由于这些细化类的实例都共享相同的通用类型，它们可以由相同的泛型代码操作，一起存储在列表中，等等。

For example, a user-interface library may define a generic Window class, with subclasses like TextWindow, ContainerWindow, ScrollableWindow, TitledWindow, DialogBox, etc. Each of these subclasses will include its own particular instance variables (e.g., a TextWindow may use a String instance variable to represent its current contents, whereas a ContainerWindow might use a list of Window objects), and provide specialized implementations of operations like repaint and handleMouseEvent. Defining Window as an ADT, on the other hand, leads to a less flexible structure. The concrete representation type of Window will need to include a variant type (§11.10) with one case for each specific sort of window, carrying the specialized data relevant to that type of window. Operations like repaint will perform a case on the variant and execute the appropriate specialized code. If there are many special forms of windows, this monolithic declaration of the Window ADT can easily grow to be quite large and unwieldy.

例如，用户界面库可能会定义一个通用的 Window 类，并带有 TextWindow、ContainerWindow、ScrollableWindow、TitledWindow、DialogBox 等子类。这些子类中的每一个都将包含其自身特定的实例变量（例如，TextWindow 可能使用 String 实例变量来表示其当前内容，而 ContainerWindow 可能使用 Window 对象列表），并提供 repaint 和 handleMouseEvent 等操作的专门实现。另一方面，将 Window 定义为 ADT 会导致结构不够灵活。Window 的具体表示类型将需要包含一个变体类型（§11.10），为每种特定类型的窗口提供一个情况，携带与该类型窗口相关的专门数据。repaint 等操作将对变体进行情况分析并执行适当的专门代码。如果存在许多特殊形式的窗口，Window ADT 的这一单体声明很容易变得非常庞大且难以处理。

A second major pragmatic difference between objects and ADTs concerns the status of binary operations—operations that accept two or more arguments of the same abstract type. To discuss this point coherently, we need to distinguish between two kinds of binary operations:

对象与 ADT 之间第二个主要的实用差异涉及二元操作的状态——即接受两个或多个相同抽象类型参数的操作。为了连贯地讨论这一点，我们需要区分两种二元操作：

- Some binary operations can be implemented entirely in terms of the publicly available operations on two abstract values. For example, to implement an equality operation for counters, all we need to do is ask each for its current value (using get) and compare the two numbers that we get back—i.e., the equal operation can just as well live outside of the abstraction boundary that protects the concrete representation of counters. We call such operations weak binary operations.

- 某些二元操作可以完全通过两个抽象值上公开可用的操作来实现。例如，要为计数器实现一个相等操作，我们只需要分别询问它们的当前值（使用 get），然后比较返回的两个数字——也就是说，equal 操作同样可以位于保护计数器具体表示的抽象边界之外。我们称此类操作为弱二元操作。

- Other binary operations cannot be implemented without concrete, privileged access to the representations of both abstract values. For example, suppose we are implementing an abstraction representing sets of numbers. After scouring several algorithms textbooks, we choose a concrete representation of sets as labeled trees obeying some particular complex invariant. An efficient implementation of the union operation on two sets will need to view both of them concretely, as trees. However, we do not want to expose this concrete representation anywhere in the public interface to our set abstraction. So we will need to arrange for union to have privileged access to both of its arguments that is not available to ordinary client code—i.e., the union operation must live inside the abstraction boundary. We call such operations strong binary operations.

- 其他二元操作如果没有对两个抽象值表示的具体特权访问，就无法实现。例如，假设我们正在实现一个表示数字集合的抽象。在翻阅了几本算法教材后，我们选择将集合表示为服从某个特定复杂不变量的带标树。对两个集合实现高效的 union 操作需要将两者具体地视为树。然而，我们不希望在集合抽象的公共接口中任何地方暴露此具体表示。因此，我们需要安排 union 对其两个参数拥有普通客户端代码无法获得的特权访问——也就是说，union 操作必须位于抽象边界内部。我们称此类操作为强二元操作。

Weak binary operations are an easy case for both of the styles of abstraction we are considering, since it does not make much difference whether we place them inside or outside of the abstraction boundary. If we choose to place them outside, then they may simply be defined as free-standing functions (taking either objects or values of an ADT, as appropriate). Placing them inside an ADT is exactly the same (they will then have concrete access to the representations of their arguments, even though they don't really need it). Placing a weak binary operation inside of an object is only slightly more demanding, since the type of the object now becomes recursive.

弱二元操作对我们考虑的两种抽象风格来说都是一个容易处理的情况，因为将它们放在抽象边界内部还是外部并没有太大区别。如果我们选择将它们放在外部，则可以简单地将其定义为独立函数（根据情况接受对象或 ADT 值）。将它们放在 ADT 内部完全相同（它们将拥有对参数表示的具体访问，尽管它们实际上不需要）。将弱二元操作放在对象内部只稍微复杂一些，因为对象的类型现在变成了递归的。

```
EqCounter = {∃X, {state:X, methods: {get:X->Nat, inc:X->X,
eq:X->EqCounter->Bool}}} .
```

Strong binary operations, on the other hand, cannot be expressed as methods of objects in our model. We can express their types just as we did for weak binary methods above:

另一方面，在我们的模型中，强二元操作无法表示为对象的方法。我们可以像上面对弱二元方法所做的那样，表达它们的类型：

```
NatSet = {∃X, {state:X, methods: {empty:X, singleton:Nat->X,
member:X->Nat->Bool,
union:X->Nat->X}}} .
```

But there is no satisfactory way to implement an object of this type: all we know about the second argument of the union operation is that it provides the operations of NatSet, but these do not give us any way to find out what its elements are so that we can compute the union.

但是，没有令人满意的方法来实现这种类型的对象：关于 union 操作的第二个参数，我们所知道的只是它提供了 NatSet 的操作，但这些操作并没有给我们任何方法来找出其元素是什么，以便我们可以计算并集。

#### 24.2.5 EXERCISE [*]: Why can't we use the type

### 24.2.5 练习 [*]: 我们为什么不能使用这个类型

```
NatSet = {∃X, {state:X, methods: {empty:X, singleton:Nat->X,
member:X->Nat->Bool,
union:X->X->X}}}
```

In summary, the single representations of ADTs directly support binary operations, while the multiple representations of objects give up binary methods in return for useful flexibility. These advantages are complementary; neither style dominates the other.

总之，ADT 的单一表示直接支持二元操作，而对象的多种表示则放弃二元方法以换取有用的灵活性。这些优势是互补的；没有一种风格主导另一种。

One caveat should be added to this discussion. These comparisons apply to the simple, “purist” model of objects presented earlier in the chapter. The classes in mainstream object-oriented languages like C++ and Java are designed to allow some forms of strong binary methods, and are actually best described as a kind of compromise between the pure objects and pure ADTs that we have seen in this chapter. In these languages, the type of an object is exactly the name of the class from which it was instantiated, and this type is considered distinct from the names of other classes, even if they provide exactly the same operations (cf. §19.3). That is, a given object type in these languages has a single implementation given by the corresponding class declaration. Moreover, subclasses in these languages can add instance variables only to those inherited from superclasses. These constraints mean that every object belonging to type C is guaranteed to have all the instance variables defined by the (unique) declaration of class C (and possibly some more). It now makes sense for a method of such an object to take another C as an argument and concretely access its instance variables, as long as it uses only instance variables defined by C. This permits strong binary operations such as set union to be defined as methods. “Hybrid” object models of this sort have been formalized by Pierce and Turner (1993) and KatiaY et al. (1994), and elaborated in more detail by Fisher and Mitchell (Fisher and Mitchell, 1996, 1998; Fisher, 1996b,a).

本讨论还应加入一项注意事项。这些比较适用于本章前面介绍的简单的“纯粹”对象模型。C++ 和 Java 等主流面向对象语言中的类被设计为允许某些形式的强二元方法，实际上最好被描述为本章中纯对象和纯 ADT 之间的一种折中。在这些语言中，对象的类型正是其实例化所来自的类的名称，并且该类型被视为与其他类的名称不同，即使它们提供完全相同的操作（参见 §19.3）。也就是说，在这些语言中，给定的对象类型由相应的类声明给出单一实现。此外，这些语言中的子类只能添加从超类继承的实例变量。这些约束意味着，属于类型 C 的每个对象都保证拥有由类 C 的（唯一）声明定义的所有实例变量（可能还有更多）。现在，这种对象的方法接受另一个 C 作为参数并具体访问其实例变量是有意义的，只要它只使用由 C 定义的实例变量。这允许将集合并集等强二元操作定义为方法。这种“混合”对象模型已由 Pierce and Turner (1993) 和 KatiaY et al. (1994) 形式化，并由 Fisher and Mitchell (Fisher and Mitchell, 1996, 1998; Fisher, 1996b,a) 更详细地阐述。

### 24.3 Encoding Existentials

## 24.3 存在类型的编码

The encoding of pairs as a polymorphic type in §23.4 suggests a similar encoding for existential types in terms of universal types, using the intuition that an element of an existential type is a pair of a type and a value:

§23.4 中将对编码为多态类型的方法，暗示了用通用类型对存在类型进行类似编码的方法，其直觉是：存在类型的一个元素是一个类型和一个值的组合：

```
{∃X,T} def = ∀Y. (∀X. T → Y) → Y.
```

That is, an existential package is thought of as a data value that, given a result type and a continuation, calls the continuation to yield a final result. The continuation takes two arguments—a type X and a value of type T—and uses them in computing the final result.

也就是说，存在包被视为一个数据值，给定结果类型和一个延续，它调用该延续以产生最终结果。延续接受两个参数——一个类型 X 和一个类型 T 的值——并在计算最终结果时使用它们。

Given this encoding of existential types, the encoding of the packaging and unpackaging constructs is essentially forced. To encode a package {*S,t} as {∃X,T}

基于这种存在类型的编码，打包和解包结构的编码基本上是被迫确定的。要将包 {*S,t} 编码为 {∃X,T}

we must use S and t to build a value of type ∀Y. (∀X. T→Y) → Y. This type begins with a universal quantifier, the body of which is an arrow type. An element of this type should therefore begin with two abstractions:

我们必须使用 S 和 t 来构建类型 ∀Y. (∀X. T→Y) → Y 的值。该类型以通用量词开头，其主体是一个箭头类型。因此，该类型的元素应以两个抽象开头：

```
{*S,t} as {∃X,T} def= ΛY. Λf: (∀X. T→Y). ...
```

To complete the job, we need to return a result of type Y; clearly, the only way to do this is to apply f to some appropriate arguments. First, we supply the type S (this is a natural choice, being the only type we have lying around at the moment):

为了完成工作，我们需要返回类型 Y 的结果；显然，唯一的方法是将 f 应用于一些适当的参数。首先，我们提供类型 S（这是一个自然的选择，因为这是我们目前唯一拥有的类型）：

```
{*S,t} as {∃X,T} def= ΛY. Λf: (∀X. T→Y). f [S] ...
```

Now, the type application f [S] has type [X → S](T→Y), i.e., ([X → S]T)→Y. We can thus supply t (which, by rule T-Pack, has type [X → S](X) as the next argument:

现在，类型应用 f [S] 具有类型 [X → S](T→Y)，即 ([X → S]T)→Y。因此，我们可以将 t 作为下一个参数提供（根据规则 T-Pack，它具有类型 [X → S](X)）：

```
{*S,t} as {∃X,T} def= ΛY. Λf: (∀X. T→Y). f [S] t
```

The type of the whole application f [S] t is now Y, as required.

整个应用 f [S] t 的类型现在是 Y，如所要求。

To encode the unpacking construct let {X,x}=t1 in t2, we proceed similarly. First, the typing rule T-Unpack tells us that t1 should have some type {∃X,T1}, that t2 should have type T2 (under an extended context binding X and x:T1), and that T2 is the type we expect for the whole let...in... expression.5 As in the Church encodings in §23.4, the intuition here is that the introduction form ({*S,t}) is encoded as an active value that "performs its own elimination." So the encoding of the elimination form here should simply take the existential package t1 and apply it to enough arguments to yield a result of the desired type T2:

要编码解包结构 let {X,x}=t1 in t2，我们采用类似的方法。首先，类型规则 T-Unpack 告诉我们 t1 应该具有某个类型 {∃X,T1}，t2 应该具有类型 T2（在绑定 X 和 x:T1 的扩展上下文下），并且 T2 是我们期望的整个 let...in... 表达式的类型。5 与 §23.4 中的 Church 编码一样，这里的直觉是引入形式 ({*S,t}) 被编码为一个“自行执行消除”的主动值。因此，这里消除形式的编码应该简单地获取存在包 t1 并将其应用于足够的参数，以产生所需类型 T2 的结果：

```
let {X,x}=t1 in t2 def= t1 ...
```

The first argument to t1 should be the desired result type of the whole expression, i.e., T2:

传递给 t1 的第一个参数应该是整个表达式所需的结果类型，即 T2：

```
let {X,x}=t1 in t2 def= t1 [T2] ...
```

Now, the application t1 [T2] has type (∀X. T1→T2) → T2. That is, if we can now supply another argument of type (∀X. T1→T2), we will be finished. Such

现在，应用 t1 [T2] 具有类型 (∀X. T1→T2) → T2。也就是说，如果我们现在可以提供另一个类型为 (∀X. T1→T2) 的参数，我们就完成了。这样的

5. Strictly speaking, the fact that the translation requires these extra bits of type information not present in the syntax of terms means that what we are translating is actually typing derivations, not terms. We have seen a similar situation in the definition of the coercion semantics for subtyping in §15.6.

5. 严格来说，翻译需要这些语法项中不存在的额外类型信息这一事实意味着，我们翻译的实际上是类型推导，而不是术语。我们在 §15.6 中子类型的强制语义定义中见过类似的情况。





一个参数可以通过对变量 `X` 和 `x` 上的主体 `t₂` 进行 *抽象* 得到：

```
let {X,x}=t₁ in t₂ =def t₁ [T₂] (ΛX. λx:T₁. t₂).
```

这就完成了编码。

- 24.3.1 练习 [推荐, **]: 拿一张白纸，在不参考上述编码的情况下，从头重新生成它。

- 24.3.2 练习 [***]: 我们必须证明什么，才能确信这个存在类型的编码是正确的？

- 24.3.3 练习 [****]: 我们可以反向进行吗，用存在类型来编码通用类型？

### 24.4 注记

ADT 与存在类型之间的对应关系最初由 Mitchell 和 Plotkin (1988) 发展，他们也注意到了与对象的联系。Pierce 和 Turner (1994) 详细阐述了这一联系——详情及更多引文请参见第 32 章。对象与 ADT 之间的权衡已由 Reynolds (1975)、Cook (1991)、Bruce 等人 (1996) 及许多其他人讨论。特别是，Bruce 等人 (1996) 是关于二元方法的扩展讨论。

我们已经看到，存在类型为一种简单形式的抽象数据类型提供了自然的类型论基础。为了解释类似 ML 语言中发现的（相关，但强大得多的）*模块系统*，已经研究了各种更复杂的机制。该领域阅读的良好起点是 Cardelli 和 Leroy (1990)、Leroy (1994)、Harper 和 Lillibridge (1994)、Lillibridge (1997)、Harper 和 Stone (2000) 以及 Crary 等人 (2002)。

## 25 System F 的 ML 实现

我们现在将第 10 章中对 \(\lambda_-\) 的实现扩展，以包含第 23 章和第 24 章中的通用类型和存在类型。由于定义该系统的规则是语法导向的（与 \(\lambda_-\) 本身一样，但与具有子类型或等递归类型的演算不同），其 OCaml 实现相当直接。对 \(\lambda_-\) 实现最有趣的扩展是一种表示可能包含变量绑定（在量化器中）的类型的方法。对于这些，我们使用第 6 章中介绍的 _de Bruijn 索引_ 技术。

### 25.1 类型的无名表示

我们首先通过添加类型变量以及通用和存在量化器来扩展类型的语法。

```
type ty =
| TyVar of int * int
| TyArr of ty * ty
| TyAll of string * ty
| TySome of string * ty
```

这里的惯例与 §7.1 中术语的表示完全相同。类型变量由两个整数组成：第一个指定到变量绑定器的距离，第二个作为一致性检查，指定上下文的预期总大小。量化器用它们绑定的变量的字符串名称进行注释，作为打印函数的提示。

接下来，我们扩展上下文，使其除了携带术语变量的绑定外，还能携带类型变量的绑定，方法是在绑定类型中添加一个新的构造函数：

```
type binding =
| NameBind
| VarBind of ty
| TyVarBind
```

与我们之前的实现一样，NameBind 绑定器仅由解析和打印函数使用。VarBind 构造函数像以前一样携带一个类型。新的 TyVarBind 构造函数不携带任何额外的数据值，因为（与术语变量不同）该系统中的类型变量没有带有任何额外假设的注释。在具有有界量化（第 26 章）或高种类（第 29 章）的系统中，我们将为每个 TyVarBind 添加适当的注释。

### 25.2 类型移位和替换

由于类型现在包含变量，我们需要定义类型移位和替换的函数。

#### 25.2.1 练习 [*]: 使用定义 6.2.1（第 79 页）中的术语移位函数作为模型，写出一个类似函数的数学定义，该函数移位类型中的变量。

在 §7.2 中，我们将术语的移位和替换展示为两个独立的函数，但指出书籍网站上提供的实现实际上使用一个通用的“映射”函数来执行这两项任务。可以使用类似的映射函数来定义类型的移位和替换。现在，让我们来看看这些映射函数。

基本观察是，移位和替换在所有构造函数上的行为完全相同，除了变量。如果我们抽象出它们对变量的行为，那么它们就变得相同。例如，下面是通过将练习 25.2.1 的解答机械地转录为 OCaml 而得到的类型专用移位函数：

```
let typeShiftAbove d c tyT =
  let rec walk c tyT = match tyT with
    TyVar(x,n) -> if x>=c then TyVar(x+n,d) else TyVar(x,n+d)
    | TyArr(ty1,ty2) -> TyArr(walk c ty1,walk c ty2)
    | TyAll(tyX,tyT2) -> TyAll(tyX,walk (c+1) tyT2)
    | TySome(tyX,tyT2) -> TySome(tyX,walk (c+1) tyT2)
  in walk c tyT
```

该函数的参数包括自由变量应移位的量 d、不应移位的截止值 c（以避免移位类型内量化器绑定的变量），以及要移位的类型 tyT。

现在，如果我们将 typeShiftAbove 中的 TyVar 子句抽象为一个新参数 onvar，并丢弃仅在 TyVar 子句中提到的参数 d，我们就得到了一个通用映射函数

```
let tymap onvar c tyT =
    let rec walk c tyT = match tyT with
      | TyArr(tyT1,tyT2) -> TyArr(walk c tyT1,walk c tyT2)
      | TyVar(x,n) -> onvar c x n
      | TyAll(tyX,tyT2) -> TyAll(tyX,walk (c+1) tyT2)
      | TySome(tyX,tyT2) -> TySome(tyX,walk (c+1) tyT2)
    in walk c tyT
```

我们可以通过提供 TyVar 子句（作为对 c、x 和 n 抽象的函数）作为参数来恢复移位函数：

```
let typeShiftAbove d c tyT =
    tymap
      (fun c x n -> if x>=c then TyVar(x+d,n+d) else TyVar(x,n+d))
      c tyT
```

定义 typeShiftAbove 的一个专用版本也很方便，用于初始截止值为 0 的情况：

```
let typeShift d tyT = typeShiftAbove d 0 tyT
```

我们还可以实例化 tymap 来实现将类型 tyS 替换为类型 tyT 中编号为 j 的类型变量的操作：

```
let typeSubst tyS j tyT =
    tymap
      (fun c x n -> if x=j then (typeShift j tyS) else (TyVar(x,n)))
      j tyT
```

在类型检查和求值过程中使用类型替换时，我们总是替换第 0 个（最外层）变量，并且希望移位结果以使该变量消失。辅助函数 typeSubstTop 为我们完成此操作。

```
let typeSubstTop tyS tyT =
    typeShift (-1) (typeSubst (typeShift 1 tyS) 0 tyT)
```

### 25.3 术语

在术语层面，要做的工作类似。我们首先通过添加通用类型和存在类型的引入和消除形式来扩展第 10 章中的术语数据类型：

```
type term =
  | TmVar of info * int * int
  | TmAbs of info * string * ty * term
  | TmApp of info * term * term
  | TmTAbs of info * string * term
  | TmTApp of info * term * ty
  | TmPack of info * ty * term * ty
  | TmUnpack of info * string * string * term * term
```

术语的移位和替换定义与第 10 章中的类似。但是，让我们在这里使用一个通用的通用映射函数来编写它们，就像我们在上一节为类型所做的那样。映射函数如下：

```
let tmmap onvar optype c t =
  let rec walk c t = match t with
    TmVar(fi,x,n) -> onvar fi c x n
  | TmAbs(fi,x,ty1,t2) -> TmAbs(fi,x,onoptype c ty1,walk (c+1) t2)
  | TmApp(fi,t1,t2) -> TmApp(fi,walk c t1,walk c t2)
  | TmTAbs(fi,tx,t2) -> TmTAbs(fi,tx,walk (c+1) t2)
  | TmTApp(fi,t1,ty2) -> TmTApp(fi,walk c t1,onoptype c ty2)
  | TmPack(fi,ty1,t2,ty3) ->
    TmPack(fi,onoptype c ty1,walk c t2,onoptype c ty3)
  | TmUnpack(fi,tx,x,t1,t2) ->
    TmUnpack(fi,tx,x,walk c t1,walk (c+2) t2)
  in walk c t
```

请注意，tmmap 接受四个参数——比 tymap 多一个。要了解原因，请注意术语可能包含两种不同类型的变量：术语变量以及嵌入在术语类型注释中的类型变量。因此，例如在移位期间，有两种“叶子”可能需要进行实际工作：术语变量和类型。ontype 参数告诉术语映射器在处理包含类型注释的术语构造函数（如 TmAbs 情况）时该做什么。如果我们处理的是更大的语言，会有几种更多此类情况。

术语移位可以通过为 tmmap 提供适当参数来定义。

```
let termShiftAbove d c t =
  tmmap
    (fun fi c x n -> if x>=c then TmVar(fi,x+n,d)
                     else TmVar(fi,x,n+d))
    (typeShiftAbove d)
    c t
```

```
let termShift d t = termShiftAbove d 0 t
```

对于术语变量，我们检查截止值并构造一个新变量，就像我们在 typeShiftAbove 中所做的那样。对于类型，我们调用上一节中定义的类型移位函数。





将一个项替换为另一个项的函数与此类似。

```
let termSubst j s t =
  tmmap
    (fun fi j x n -> if x=j then termShift j s else TmVar(fi,x,n))
    (fun j tyT -> tyT)
    j t
```

请注意，termSubst 不会更改类型注解（类型不能包含项变量，因此项替换永远不会影响它们）。

我们还需要一个将类型替换为项的函数——例如，用于类型应用的求值规则中：

> (ΛX.t12) [T2] —> [X <- T2]t12 (E-TAPP-TABS)

这个函数也可以使用项映射器来定义：

```
let rec tytermSubst tyS j t =
  tmmap (fun fi c x n -> TmVar(fi,x,n))
        (fun j tyT -> typeSubst tyS j tyT) j t
```

这次，我们传递给 tmmap 用于处理项变量的函数是恒等函数（它只是重建原始项变量）；当我们遇到类型注解时，会对其执行类型级替换。

最后，与我们对类型所做的一样，我们定义了便捷函数，将基本替换函数封装起来以供 eval 和 typeof 使用。

```
let termSubstTop s t =
  termShift (-1) (termSubst 0 (termShift 1 s) t)
let tytermSubstTop tyS t =
  termShift (-1) (tytermSubst (typeShift 1 tyS) 0 t)
```

### 25.4 求值

对 eval 函数的扩展是对图 23-1 和 24-1 中引入的求值规则的直接转录。艰苦的工作由前一节定义的替换函数完成。

```
let rec eval ctx t = match t with
  ...
  | TmApp(fi,TmTAbs(_,x,t11),tyT2) ->
      tytermSubstTop tyT2 t11
  | TmApp(fi,t1,tyT2) ->
      let t1' = eval ctx t1 in
      TmApp(fi, t1', tyT2)
  | TmUnpack(fi, ..., TmPack(..., tyT11, vl2, ...), t2) when isval ctx vl2 ->
    tytermSubstTop tyT11 (termSubstTop (termShift 1 vl2) t2)
  | TmUnpack(fi, tY,x,t1,t2) ->
    let t1' = eval ctx t1 in
    TmUnpack(fi, tY,x,t1', t2)
  | TmPack(fi, tyT1, t2, tyT3) ->
    let t2' = eval ctx t2 in
    TmPack(fi, tyT1, t2', tyT3)
  ...
```

#### 25.4.1 练习 [*]: 为什么第一个 TmUnpack 情况中需要 termShift？

### 25.5 类型化

typeof 函数的新子句也直接源自类型抽象和应用以及打包和打开存在类型的类型规则。我们展示了 typeof 的完整定义，以便可以将新的 TmTAbs 和 TmTApp 子句与普通抽象和应用的旧子句进行比较。

```
let rec typeof ctx t =
  match t with
  | TmVar(fi, i, _) -> getTypeFromContext fi ctx i
  | TmAbs(fi, x, tyT1, t2) ->
    let ctx' = adding ctx x (VarBind(tyT1)) in
    let tyT2 = typeof ctx' t2 in
    TyArr(tyT1, typeShift (-1) tyT2)
  | TmApp(fi, t1, t2) ->
    let tyT1 = typeof ctx t1 in
    let tyT2 = typeof ctx t2 in
    (match tyT1 with
     | TyArr(tyT11, tyT12) ->
       if (=) tyT2 tyT11 then tyT12
       else error fi "parameter type mismatch"
     | _ -> error fi "arrow type expected")
  | TmTAbs(fi, tyX, t2) ->
    let ctx = addingBinding ctx tyX TyVarBind in
    let tyT2 = typeof ctx t2 in
    TyAll(tyX, tyT2)
  | TmTApp(fi, t1, tyT2) ->
    let tyT1 = typeof ctx t1 in
    (match tyT1 with
     | TyAll(_, tyT12) -> typeSubstTop tyT2 tyT12
     | _ -> error fi "universal type expected")
  | TmPack(fi, ty1, t2, tyT) ->
    (match tyT with
     | TySome(tyY, tyT2) ->
       let tyU = typeof ctx t2 in
       let tyU' = typeSubstTop ty1 tyT2 in
       if tyU = tyU' then tyT
       else error fi "doesn't match declared type"
     | _ -> error fi "existential type expected")
  | TmUnpack(fi, tyX, x, t1, t2) ->
    let tyT1 = typeof ctx t1 in
    (match tyT1 with
     | TySome(tyY, tyT11) ->
       let ctx' = addbinding ctx tyX TyVarBind in
       let ctx' = addbinding ctx' x (VarBind tyT11) in
       let tyT2 = typeof ctx' t2 in
       typeShift (-2) tyT2
     | _ -> error fi "existential type expected")
```

最有趣的新子句是 TmUnpack 的子句。它涉及以下步骤：（1）我们检查子表达式 t1 并确保它具有存在类型 {∃X.T11}。（2）我们将类型变量绑定 X 和项变量绑定 x:T11 添加到上下文 Γ 中，并检查 t2 是否具有某个类型 T2。（3）我们将 T2 中自由变量的索引向下移动两位，使其相对于原始 Γ 有意义。（4）我们将生成的类型作为整个 let ... in ... 表达式的类型返回。

显然，如果 X 在 T2 中自由出现，那么步骤 (3) 中的移位将产生一个包含负索引自由变量的无意义类型；类型检查此时必须失败。我们可以通过重新定义 typeShiftAbove 来确保这一点，使其在即将构建带有负索引的类型变量时注意到这一点，并发出错误而不是返回无意义的结果。

```
let typeShiftAbove d c tyT =
  tymap (fun c x n -> if x >= c then
                        if x < d then error "Scoping error!"
                        else TyVar(x + d, n + d)
                        else TyVar(x, n, d)) c tyT
```

每当我们为存在类型消除表达式 let {X,x}=t1 in t2 的主体 t2 计算出的类型包含绑定类型变量 X 时，此检查都会报告作用域错误。

```
let {X,x}={*Nat,0} as {∃X,X} in x;

> Error: Scoping error!
```

## 26 有界量化

编程语言中许多有趣的问题源于那些单独考虑时相对简单的特性之间的交互作用。本章介绍了有界量化，它是在多态性和子类型化结合时产生的，在很大程度上提高了系统的表达能力及其元理论复杂性。我们将要研究的演算称为 F<:（“F sub”），自 20 世纪 80 年代中期开发以来，它一直在编程语言研究中发挥着核心作用，特别是在面向对象编程基础的研究中。

### 26.1 动机

将子类型化和多态性结合的最简单方法是将它们视为完全正交的特性——即，考虑一个本质上是第 15 章和第 23 章系统并集的系统。该系统在理论上没有问题，并且出于子类型化和多态性各自的所有原因都很有用。然而，一旦在同一种语言中同时拥有这两个特性，就很诱人以更有趣的方式混合它们。为了说明，让我们考虑一个非常简单的示例——我们将在第 26.3 节中看到其他示例，并在第 27 章和第 32 章中看到一些更大、更实际的案例研究。

```
f = \x:{a:Nat}. x;
```

```
> f : {a:Nat} -> {a:Nat}
```

如果 ra 是带有 a 字段的记录，

> 本章大部分内容研究的是纯 F<:（图 26-1）。示例还使用记录（11.7）和数字（8.2）。相关的 OCaml 实现是 full1fsub 和 full1fsubs。（full1fsub 检查器足以应对大多数示例；full1fsubs 用于涉及带参数的类型缩写的示例，例如 Pair。）

```
ra = {a=0};
```

然后我们可以将 f 应用于 ra——在我们在前几章中看到的任何类型系统中都是如此——得到一个相同类型的记录。

```
f ra;
```

> {a=0} : {a:Nat}

同样，如果我们定义一个带有两个字段 a 和 b 的更大记录 rab，

```
rab = {a=0, b=true};
```

我们也可以通过使用子类型规则（T-Sub，图 15-1）将 rab 的类型提升到 {a:Nat} 以匹配 f 所期望的类型，从而将 f 应用于 rab。

```
f rab;
```

> {a=0, b=true} : {a:Nat}

然而，此应用的结果类型只有字段 a，这意味着像 (f rab).b 这样的项将被判定为类型不正确。换句话说，通过将 rab 传递给恒等函数，我们失去了访问其 b 字段的能力！

使用 System F 的多态性，我们可以以不同的方式编写 f：

```
fpoly = ΛX. λx:X. x;
```

> fpoly : ∀X. X → X

将 fpoly 应用于 rab（以及适当的类型参数）会产生所需的结果：

```
fpoly [a:Nat, b:Bool] rab;
```

> {a=0, b=true} : {a:Nat, b:Bool}

但是，通过将 x 的类型变为变量，我们放弃了一些可能想要使用的信息。例如，假设我们想要编写 f 的另一个版本，它返回原始参数及其 a 字段的数值后继的一对。

```
f2 = λx:{a:Nat}. {orig=x, asucc=succ(x.a)};
```

> f2 : {a:Nat} → {orig:{a:Nat}, asucc:Nat}

同样，使用子类型化，我们可以将 f2 应用于 ra 和 rab，在第二种情况下丢失 b 字段。

```
f2 ra;
```



+   > {orig={a=0}, asucc=1} : {orig:{a:Nat}, asucc:Nat}
+   f2 rab;

+   > {orig={a=0,b=true}, asucc=1} : {orig:{a:Nat}, asucc:Nat}

但这次多态性对我们无济于事。如果我们像以前一样将 x 的类型替换为变量 X，我们就会丢失 x 必须是带有 a 字段的记录这一约束，而这是计算结果的 asucc 字段所必需的。

```
f2poly = \X. \x:X. {orig=x, asucc=succ(x.a)};
```

+   > Error: Expected record type

我们希望在 f2 的类型中表达的关于其运行时行为的事实是：它接受任何包含数值字段的记录类型 R 作为参数，并返回一个包含类型 R 字段和类型 Nat 字段的记录作为结果。我们可以使用子类型关系来简洁地表达这一点：f2 接受类型 {a:Nat} 的任何子类型 R 作为参数，并返回一个包含类型 R 字段和类型 Nat 字段的记录。这种直觉可以通过对 f2poly 的绑定变量 X 引入子类型约束来形式化。

```
f2poly = \X<:{a:Nat}. \x:X. {orig=x, asucc=succ(x.a)};
```

+   > f2poly : \X<:{a:Nat}. X -> {orig:X, asucc:Nat}

这种所谓的有界量化是 System F<: 的特征特性。

### 26.2 定义

形式上，F<: 是通过将第 23 章的 System F 的类型和项与第 15 章的子类型关系相结合，并细化通用量词以携带子类型约束而得到的。有界存在量化器可以类似地定义，如我们将在 §26.5 中看到。

实际上，定义 F<: 的子类型关系有两种合理的方式，它们在比较有界量词的规则（S-ALL）的表述上有所不同：一种称为内核规则的更易处理但灵活性较低的版本，以及一种更具表现力但在技术上有些问题的完全子类型规则。我们将在以下小节中详细讨论这两个版本，先在前几个小节中介绍内核变体，然后在 §26.1 中介绍完全变体。当我们需要精确地指代我们所讨论的变体时，我们称带有这些规则的整个系统的版本分别为内核 F<: 和完全 F<:。未加限定的名称 F<: 指这两种系统。

图 26-1 给出了内核 F<: 的完整定义，并突出显示了与以前系统的差异。

### 语法

t ::= x 变量
     | λx:T. t 抽象
     | t t 应用
     | λX<:T. t 类型抽象
     | t [T] 类型应用

v ::= λx:T. t 抽象值
     | λX<:T. t 类型抽象值

T ::= X 类型变量
     | Top 最大类型
     | T→T 函数类型
     | ∀X<:T. T 通用类型

Γ ::= ∅ 空上下文
     | Γ, x:T 项变量绑定
     | Γ, X<:T 类型变量绑定

### 子类型

Γ ⊢ S <: S (S-REFL)

Γ ⊢ S <: U   Γ ⊢ U <: T
--------------------------- (S-TRANS)
Γ ⊢ S <: T

Γ ⊢ S <: Top (S-TOP)

X:T ∈ Γ
------- (S-TVAR)
Γ ⊢ X <: T

Γ ⊢ T₁ <: S₁   Γ ⊢ S₂ <: T₂
--------------------------- (S-ARROW)
Γ ⊢ S₁→S₂ <: T₁→T₂

Γ, X<:U₁ ⊢ S₂ <: T₂
------------------- (S-ALL)
Γ ⊢ ∀X<:U₁.S₂ <: ∀X<:U₁.T₂

### 求值

t₁ → t₁'
------- (E-APP1)
t₁ t₂ → t₁' t₂

t₂ → t₂'
------- (E-APP2)
v₁ t₂ → v₁ t₂'

t₁ → t₁'
------- (E-TAPP)
t₁ [T₂] → t₁' [T₂]

(λX<:T₁₁. t₁₂) [T₂] → [X → T₂]t₁₂ (E-TAPPTABS)
(λX:T₁₁. t₁₂) v₂ → [X → v₂]t₁₂ (E-APPABS)

### 类型化

x:T ∈ Γ
------- (T-VAR)
Γ ⊢ x : T

Γ, x:T₁ ⊢ t₂ : T₂
----------------- (T-ABS)
Γ ⊢ λx:T₁. t₂ : T₁→T₂

Γ ⊢ t₁ : T₁₁→T₁₂   Γ ⊢ t₂ : T₁₁
--------------------------------- (T-APP)
Γ ⊢ t₁ t₂ : T₁₂

Γ, X<:T₁₁ ⊢ t₂ : T₂
------------------- (T-TABS)
Γ ⊢ λX<:T₁₁. t₂ : ∀X<:T₁₁. T₂

Γ ⊢ t₁ : ∀X<:T₁₁. T₁₂   Γ ⊢ T₂ <: T₁₁
------------------------------------- (T-TAPP)
Γ ⊢ t₁ [T₂] : [X → T₂]T₁₂

Γ ⊢ t : S   Γ ⊢ S <: T
----------------------- (T-SUB)
Γ ⊢ t : T

## 有界和无界量化

从这个图中立即可以看出的一点是，F<: 的语法仅提供有界量化：纯 System F 中普通的无界量化已经消失。这样做的原因是我们不需要它：上界为 Top 的有界量词遍历 Top 的所有子类型——即遍历所有类型。因此，我们将无界量化恢复为一种缩写：

```
∀X. T ≡ ∀X<:Top. T
```

下面我们将频繁使用此缩写。

## 作用域

图 26-1 中不明显的一个重要技术细节涉及类型变量的作用域。显然，每当我们谈论形式为 Γ ⊢ t : T 的类型化语句时，我们的意思是 t 和 T 中的自由类型变量应该在 Γ 的域中。但是 Γ 内部的类型中出现的自由类型变量呢？特别是，以下哪些上下文应该被认为是作用域良好的？

- Γ₁ = X<:Top, y:X->Nat
- Γ₂ = y:X->Nat, X<:Top
- Γ₃ = X<: {a:Nat, b:X}
- Γ₄ = X<: {a:Nat, b:Y}, Y<: {c:Bool, d:X}

Γ₁ 显然是作用域良好的：它引入一个类型变量 X，然后引入一个涉及 X 的项变量 y 的类型。在类型检查过程中可能产生此上下文的项将采用 λX<:Top. λy:X->Nat. t 的形式，并且很明显 y 类型中的 X 被外部的 λ 绑定。另一方面，按照同样的推理，Γ₂ 看起来是错误的，因为在会产生它的那种项中——例如，λy:X->Nat. λX<:Top. t——不清楚 X 的预期作用域是什么。

Γ₃ 是一个更有趣的情况。我们可以认为，在像 λX<:{a:Nat,b:X}. t 这样的项中，第二个 X 是被绑定的，这是清楚的。我们需要做的就是将 X 的绑定作用域视为包括其自身的上界（以及通常情况下绑定右侧的所有内容）。包含这种改进的有界量化变体称为 F-有界量化（Canning, Cook, Hill, Olthoff, and Mitchell, 1989b）。F-有界量化经常出现在面向对象编程类型的讨论中，并已用于 GJ 语言设计（Bracha, Odersky, Stoutamire, and Wadler, 1998）。然而，其理论比普通的 F<: 要复杂一些（Ghelli, 1997; Baldan, Ghelli, and Raffaeta, 1999），并且只有在

系统中还包含递归类型时才变得真正有趣（没有非递归类型 X 能满足类似 X<: (a:Nat, b:X) 的约束）。

像 Γ₄ 这样更一般的上下文，允许通过上界在类型变量之间进行递归，并不是相互的。在这样的演算中，每个新的变量绑定通常被允许引入涉及新变量和所有现有变量的任意一组不等式。

本书将不再进一步考虑 F-有界量化，并将把 Γ₂、Γ₃ 和 Γ₄ 全部视为作用域不良。更正式地说，我们将要求，每当我们在上下文中提到一个类型 T 时，T 的自由变量应该在 T 出现位置左侧的上下文部分中被绑定。

## 子类型

F<: 中的类型变量有关联的上界（就像普通项变量有关联的类型一样），我们必须在子类型检查和类型检查过程中跟踪这些上界。我们通过更改上下文中的类型绑定来为每个类型变量包含一个上界来实现这一点。这些上界在子类型检查期间用于证明形式为“类型变量 X 是类型 T 的子类型，因为我们假设它是”的步骤。

```
X<: T in Γ
----------------- (S-TVAR)
Γ ⊢ X <: T
```

添加此规则意味着子类型现在变成了一个三元关系——即，每个子类型语句现在都将采用 Γ ⊢ S <: T 的形式，读作“在假设 Γ 下，S 是 T 的子类型”。我们通过将上下文添加到所有其他子类型规则来完成这一改进（参见图 26-1）。

除了变量的新规则之外，我们还必须添加一个用于比较量化类型的子类型规则（S-ALL）。图 26-1 给出了较简单的变体，称为内核规则，其中被比较的两个量词的上界必须相同。

```
Γ ⊢ U₁ :: κ₁   Γ, X<:U₁ ⊢ S₂ <: T₂
---------------------------------------------------------------- (S-ALL)
Γ ⊢ ∀X<:U₁.S₂ <: ∀X<:U₁.T₂
```

“内核”一词源自 Cardelli 和 Wegner 的原始论文（1985），其中这种 F<: 变体被称为 Kernel Fun。

#### 26.2.1 练习 [★ -→]: 绘制一个子类型推导树，显示在上下文 Γ = B<:Top, X<:B, Y<:X 下 B->Y <: X->B。

## 类型化

我们还必须细化普通通用类型的类型化规则。这些扩展很简单：在有界量词的引入规则中，


![](img/98337557cb307c5c7d8819675d41a501_418_0.png)

## 图 26-2："全"有界量化

quantifiers, we carry the bound from the abstraction into the context during the typechecking of the body,

```
\(\frac{\Gamma, X<:T \vdash t_2 : T_2}{\Gamma \vdash \forall<: X:T. t_2 : \forall<: X:T. T_2}\) (T-TABS)
```

and in the elimination rule we check that the supplied type argument actually satisfies the bound:

```
\(\frac{\Gamma \vdash t_1 : \forall<: X:T_{11}. T_{12} \quad \Gamma \vdash t_2 : T_{11}}{\Gamma \vdash t_1 [T_2] : [X \mapsto T_2] T_{12}}\) (T-TAPP)
```

## 全 F<:

在核心 F<: 中，只有当两个量化类型的上界相同时，才能进行比较。如果我们将量化符视为一种箭头类型（其元素是从类型到术语的函数），那么核心规则对应于箭头标准子类型规则的“协变”限制，其中箭头类型的定义域在子类型中不允许变化：

```
\(\frac{S_2 <: T_2}{U \to S_2 <: U \to T_2}\)
```

这种限制对箭头和量化符来说都相当不自然。这种类比表明，我们应该细化核心 S-ALL 规则，以允许有界量化符“左侧”中的逆变子类型，如图 26-2 所示。

直观地，S-ALL 的完整版本可以这样理解。类型 T = \(\forall<: X:T_1. T_2\) 描述了一组从类型到值的函数，每个函数将 T1 的子类型映射到 T2 的实例。如果 T1 是 S1 的子类型，那么 T 的定义域比 S = \(\forall<: X:S_1. S_2\) 小，因此 S 是一个更强的约束，描述了一组更小的多态值集合。此外，如果对于两个集合中函数的每个可接受类型参数 U（即满足更严格要求 U <: T1 的类型），S2 的 U-实例是 T2 的 U-实例的子类型，那么 S 是一个“逐点更强”的约束，同样描述了一组更小的值集合。

仅带有量化类型核心子类型规则的系统称为核心 F<:。带有完整量化符子类型规则的同一系统称为全 F<:。裸名称 F<: 歧义地指代两个系统。

- 26.2.2 练习 [* → *]: 给出几对由全 F<: 的子类型关系相关但在核心 F<: 中不是子类型的类型示例。
- 26.2.3 练习 [****]: 你能找到任何具有此属性的 _有用_ 示例吗？

### 26.3 示例

本节介绍了一些在 F<: 中编程的小示例。这些示例旨在说明系统的属性，而不是展示其实际应用；更大、更复杂的示例将在后续章节（27 和 32）中介绍。本章中的所有示例在核心 F<: 和全 F<: 中均可工作。

## 乘积编码

在 §23.4 中，我们给出了 System F 中数字对的编码。此编码可以轻松推广到任意类型的对：该类型的元素

```
Pair T1 T2 = ∀X. (T1→T2→X) → X;
```

表示 T1 和 T2 的对。构造子 pair 和析构子 fst 和 snd 定义如下。（pair 定义中的类型标注有助于类型检查器以可读形式打印其类型。）

```
pair = ∀X. ∀Y. ∀x:X. ∀y:Y. (∀R. ∀p:X→Y→R. p x y) as Pair X Y;
```

- > pair : ∀X. ∀Y. X → Y → Pair X Y

```
fst = ∀X. ∀Y. ∀p: Pair X Y. p [X] (∀x:X. ∀y:Y. x);
```

- > fst : ∀X. ∀Y. Pair X Y → X

```
snd = ∀X. ∀Y. ∀p: Pair X Y. p [Y] (∀x:X. ∀y:Y. y);
```

- > snd : ∀X. ∀Y. Pair X Y → Y

显然，同样的编码可以用于 F<:，因为 F<: 包含 System F 的所有特性。然而，更有趣的是，此编码也具有一些自然的子类型属性。事实上，对子类型的预期规则

```
\frac{\Gamma \vdash S_1 <: T_1 \quad \Gamma \vdash S_2 <: T_2}{\Gamma \vdash \text{Pair } S_1 S_2 <: \text{Pair } T_1 T_2}
```

直接从编码中得出。

#### 26.3.1 练习 [★ ⋆]: 证明这一点。

## 记录编码

有趣的是，可以观察到记录和记录类型——包括其子类型定律——实际上可以在纯 F<: 中编码。此处介绍的编码由 Cardelli (1992) 发现。

我们首先按如下方式定义灵活元组。它们之所以是“灵活”的，是因为它们在子类型期间可以在右侧扩展，而普通元组则不能。

### 26.3.2 定义：对于每个 n ≥ 0 和类型 T1 到 Tn，令

```
\{T_i\}^{i \in 1..n} \stackrel{\text{def}}{=} \text{Pair } T_1 (\text{Pair } T_2 ... (\text{Pair } T_n \text{ Top})...).
```

特别是，{} def = Top。类似地，对于项 t1 到 tn，令

```
\{t_i\}^{i \in 1..n} \stackrel{\text{def}}{=} \text{pair } t_1 (\text{pair } t_2 ... (\text{pair } t_n \text{ top})...),
```

此处我们为了简洁省略了 pair 的类型参数。（这里的 top 只是 Top 的某个任意元素——即某个任意闭合、类型正确的项。）投影 t.n（同样省略类型参数）为：

```
\text{fst } (\text{snd } (\text{snd } ... (\text{snd } t)...)) \quad n-1 \text{ times}
```

从这个缩写中，我们立即得到灵活元组的子类型和类型规则。

```
\frac{\Gamma \vdash^{i \in 1..n} S_i <: T_i}{\Gamma \vdash \{S_i\}^{i \in 1..n} <: \{T_i\}^{i \in 1..n}} \\
\\
\frac{\Gamma \vdash^{i \in 1..n} t_i : T_i}{\Gamma \vdash \{t_i\}^{i \in 1..n} : \{T_i\}^{i \in 1..n}} \\
\\
\frac{\Gamma \vdash t : \{T_i\}^{i \in 1..n}}{\Gamma \vdash t.n : T_n}
```

现在，令 L 为可计数标签集合，由双射函数 label-with-index : N -> L 给出固定全序。我们定义记录如下。

### 26.3.3 定义：令 L 为 $\mathcal{L}$ 的有限子集，并为每个 $l \in L$ 令 $S_l$ 为一个类型。令 $m$ 为 $L$ 中任何元素的最大索引，且

```
$$\dot{S}_l = \left\{ \begin{array}{ll} S_l & \text{if } label-with-index(i) = l \in L \\ \text{Top} & \text{if } label-with-index(i) \notin L \end{array} \right.$$
```

记录类型 $\{S_l : l \in L\}$ 定义为灵活元组 $\{\dot{S}_l^{l \in L \cdot m}\}$。类似地，如果每个 $l : L$ 的 $t_l$ 是一个项，则

```
$$\dot{t}_l = \left\{ \begin{array}{ll} t_l & \text{if } label-with-index(i) = l \in L \\ \text{top} & \text{if } label-with-index(i) \notin L \end{array} \right.$$
```

记录值 $\{t_l = t_l : l \in L\}$ 是 $\{\dot{t}_l^{l \in L \cdot m}\}$。投影 t.l 只是元组投影 t.l，其中 $label-with-index(l) = l$。

此编码验证了来自图 15-2 和 15-3 的记录类型和子类型的预期规则 S-RCD-WIDTH、S-RCD-DEPTH、S-RCD-PERM、T-RCD 和 T-PROJ。然而，其兴趣主要是理论上的——从实际角度来看，依赖于所有字段标签的全局顺序是一个严重缺点：这意味着，在具有单独编译的语言中，不能按模块为标签分配数字，而必须一次性分配，即在链接时分配。

## 带子类型的 Church 编码

作为 $F_{<:}$ 表达性的最后一个说明，让我们看看当我们将有界量化添加到 System F (§23.4) 中的 Church 数字编码时会发生什么。在那里，Church 数字的类型是：

```
CNat = $\forall X. (X \to X) \to X \to X$;
```

对该类型的直观拟人化解读是：“告诉我一个结果类型 T；现在给我一个在 T 上的函数和一个 T 的‘基元素’，我将返回另一个 T 元素，它是通过将你给我的函数在你给我的基元素上迭代 n 次形成的。”

我们可以通过添加两个有界量化符并细化参数 s 和 z 的类型来推广此方法。

```
SNat = $\forall Y <: \top. \forall S <: Y. \forall Z <: X. (X \to S) \to Z \to X$;
```

直观地，此类型读作：“给我一个通用结果类型 X 和两个子类型 S 和 Z。现在给我一个从整个集合 X 映射到子集 S 的函数和特殊集合 Z 的一个元素，我将返回一个 X 元素，它是通过将函数在基元素上迭代 n 次形成的。”

为了看看为什么这很有趣，请考虑这个略有不同的类型：



```
SZero = ∀X:<:Top. ∀S:<:X. ∀Z:<:X. (X→S) → Z → Z;
```

尽管 SZero 与 SNat 形式几乎相同，但它对其元素的行为表达了更强的内容，因为它保证其最终结果将是 Z 的元素，而不仅仅是 X 的元素。事实上，这种情况只有一种可能——即产出参数 z 本身。换句话说，值

```
szero = λX. ∀S:<:X. ∀Z:<:X. λs:X→S. λz:Z. z;
```

- szero : SZero

是类型 SZero 的唯一居元素（意义上，SZero 的其他每个元素的行为都与 szero 相同）。由于 SZero 是 SNat 的子类型，我们也有 szero : SNat。

另一方面，类似的类型

```
SPos = ∀X:<:Top. ∀S:<:X. ∀Z:<:X. (X→S) → Z → S;
```

有更多居元素；例如，

```
sone = λX. ∀S:<:X. ∀Z:<:X. λs:X→S. λz:Z. s z;
stwo = λX. ∀S:<:X. ∀Z:<:X. ∀s:X→S. ∀z:Z. s (s z);
sthree = λX. ∀S:<:X. ∀Z:<:X. ∀s:X→S. ∀z:Z. s (s (s z));
```

等等。事实上，SPos 被 SNat 的所有元素（除了 szero）所居。

我们可以同样地对 Church 数字上定义的操作进行类型细化。例如，类型系统可以用来检查后继函数总是返回正数：

```
ssucc = λn:SNat.
    λX. ∀S:<:X. ∀Z:<:X. ∀s:X→S. ∀z:Z.
    s (n [X] [S] [Z] s z);
```

- ssucc : SNat → SPos

同样，通过细化其参数的类型，我们可以编写函数 plusp，使得类型检查器为其赋予类型 SPos→SPos→SPos。

```
splusp = λn:SPos. ∀m:SPos.
    λX. ∀S:<:X. ∀z:X. ∀s:X→S. ∀z:Z.
    n [X] [S] [S] s (m [X] [S] [Z] s z);
```

- splusp : SPos → SPos → SPos

#### 26.3.4 练习 [**]。编写另一个 plus 的变体，与上面的相同，只是类型标注不同，其类型为 SZero→SZero→SZero。编写一个类型为 SPos→SNat→SPos 的。□

前面的示例和练习提出了一个有趣的点。显然，我们不想编写几个不同名称的 plus 版本，然后根据参数的预期类型决定应用哪一个：我们想要一个 plus 的单一版本，其类型包含所有这些可能性——例如

```
plus : SZero->SZero->SZero
     | SNat->SPos->SPos
     ^ SPos->SNat->SPos
     ^ SNat->SNat->SNat
```

其中 t : S ∧ T 表示 "t 同时具有类型 S 和类型 T"。支持这种重载的愿望导致了将交叉类型（§15.7）与有界量化相结合的系统的研究。参见 Pierce (1997b)。

#### 26.3.5 练习（推荐，★★）：遵循 SNat 及其朋友的模型，将 Church 布尔类型 CBool（§23.4）推广为类型 SBool 及其两个子类型 STrue 和 SFalse。编写一个类型为 SFalse->STrue 的函数 nott，以及一个类型为 STrue->SFalse 的类似函数 nottf。

#### 26.3.6 练习 [★ •→]：我们在本章引言中观察到，子类型和多态可以以比 Fc 中所做的更直接、更正交的方式结合。我们从 System F（或许还扩展了记录等）开始，添加一个子类型关系（如带子类型的简单类型 lambda 演算），但保持量化无界。对子类型关系的唯一扩展是普通量化体上的协变子类型规则：

```
S <: T
-------
∀X.S <: ∀X.T
```

本章中的哪些示例可以在这个更简单的系统中表述？□

### 26.4 类型安全

类型保持属性对于 Fc 的内核和完整变体都可以相当直接地建立。我们在这里详细给出内核 Fc 的证明；完整 Fc 的论证非常相似。然而，当我们在第 28 章考虑子类型和类型检查算法时，这两个变体将比本章基本论证所暗示的更加不同。我们将发现许多点，其中完整系统比分析内核系统要复杂得多，或者确实完整系统缺乏内核系统所享有的有用属性（包括可判定的类型检查！）。

我们从关于类型和子类型关系的一些初步技术事实开始。它们的证明通过对推导的常规归纳进行。

#### 26.4.1 引理 [PERMUTATION]：假设 Γ 是一个良好形成的上下文，且 Δ 是 Γ 的一个排列——即，Δ 具有与 Γ 相同的绑定，并且它们在 Δ 中的顺序保留了来自 Γ 的类型变量的作用域，其含义是，如果 Γ 中的一个绑定引入了一个在右侧另一个绑定中被提及的类型变量，那么这些绑定在 Δ 中出现的顺序相同。

1. 如果 Γ ⊢ t : T，则 Δ ⊢ t : T。
2. 如果 Γ ⊢ S <: T，则 Δ ⊢ S <: T。

### 26.4.2 引理 [WEAKENING]：

1. 如果 Γ ⊢ t : T 且 Γ, x:U 是良好形成的，则 Γ, x:U ⊢ t : T。
2. 如果 Γ ⊢ t : T 且 Γ, X<:U 是良好形成的，则 Γ, X<:U ⊢ t : T。
3. 如果 Γ ⊢ S <: T 且 Γ, x:U 是良好形成的，则 Γ, x:U ⊢ S <: T。
4. 如果 Γ ⊢ S <: T 且 Γ, X<:U 是良好形成的，则 Γ, X<:U ⊢ S <: T。

### 26.4.3 练习 [*]：弱化证明在哪里依赖于排列？

### 26.4.4 引理 [STRENGTHENING FOR TERM VARIABLES IN SUBTYPING DERIVATIONS]：如果 Γ, x:T, Δ ⊢ S <: T，则 Γ, Δ ⊢ S <: T。

证明：显而易见：类型假设在子类型推导中不起作用。

像往常一样，类型保持的证明依赖于几个关于替换与类型和子类型关系的引理。

### 26.4.5 引理 [NARROWING]：

1. 如果 Γ, X<:Q, Δ ⊢ S <: T 且 Γ ⊢ P <: Q，则 Γ, X<:P, Δ ⊢ S <: T。
2. 如果 Γ, X<:Q, Δ ⊢ t : T 且 Γ ⊢ P <: Q，则 Γ, X<:P, Δ ⊢ t : T。

这些属性通常被称为缩小，因为它们涉及限制（缩小）变量 X 的范围。

证明：练习 [*]。

接下来，我们有关于替换与类型关系的通常引理。

### 26.4.6 引理 [SUBSTITUTION PRESERVES TYPING]：如果 Γ, x:Q, Δ ⊢ t : T 且 Γ ⊢ q : Q，则 Γ, Δ ⊢ [x→q]t : T。

证明：对 Γ, X <: Q, Δ ⊢ t : T 的推导进行归纳，使用上述属性。

由于我们在归约期间可能用类型替换类型变量，我们还需要一个关于类型替换和类型的引理。这个引理的证明（具体来说，T-SUB 情况）依赖于一个关于替换和子类型的新引理。

### 26.4.7 定义：我们写 [X -> S]Γ 为通过将 Γ 中所有绑定的右侧中的 X 替换为 S 得到的上下文。

### 26.4.8 引理 [TYPE SUBSTITUTION PRESERVES SUBTYPING]：如果 Γ, X <: Q, Δ ⊢ S <: T 且 Γ ⊢ P <: Q，则 Γ, [X ↦ P]Δ ⊢ [X ↦ P]S <: [X ↦ P]T。

注意，我们只需要在 X 的绑定 *之后* 的环境部分中替换 X，因为我们的作用域约定要求 X 绑定左侧的类型不包含 X。

证明：通过对 Γ, X <: Q, Δ ⊢ S <: T 的推导进行归纳。唯一有趣的情况是最后两种：情况 S-TVAR：S = Y <: Y ∈ (Γ, X <: Q, Δ)

有两种子情况需要考虑。如果 Y ≠ X，则结果直接从 S-TVAR 得出。另一方面，如果 Y = X，则我们有 T = Q 且 [X ↦ P]S = Q，因此结果由 S-REFL 得出。

情况 S-ALL：S = ∀Z <: U_1.S_2   T = ∀Z <: U_1.T_2   Γ, X <: Q, Δ ⊢ Z <: U_1 ⊢ S_2 <: T_2

根据归纳假设，Γ, [X ↦ P]Δ ⊢ Z <: [X ↦ P]U_1 ⊢ [X ↦ P]S_2 <: [X ↦ P]T_2。根据 S-ALL，Γ, [X ↦ P]Δ ⊢ ∀Z <: [X ↦ P]U_1.[X ↦ P]S_2 <: ∀Z <: [X ↦ P]U_1.[X ↦ P]T_2，即 Γ, [X ↦ P]Δ ⊢ [X ↦ P](∀Z <: U_1.S_2) <: [X ↦ P](∀Z <: U_1.T_2)，如所要求。

一个类似的引理将类型替换和类型联系起来。

### 26.4.9 引理 [TYPE SUBSTITUTION PRESERVES TYPING]：如果 Γ, X <: Q, Δ ⊢ t : T 且 Γ ⊢ P <: Q，则 Γ, [X ↦ P]Δ ⊢ [X ↦ P]t : [X ↦ P]T。

证明：通过对 Γ, X <: Q, Δ ⊢ t : T 的推导进行归纳。我们只给出有趣的情况。

情况 T-TAPP：t = t_1 [T_2]   Γ, X <: Q, Δ ⊢ t_1 : ∀Z <: T_{11}.T_{12}   T = [Z ↦ T_{12}]T_2

根据归纳假设，Γ, [X ↦ P]Δ ⊢ [X ↦ P]t_1 : [X ↦ P](∀Z <: T_{11}.T_{12})，即 Γ, [X ↦ P]Δ ⊢ [X ↦ P]t_1 : ∀Z <: T_{11}.[X ↦ P]T_{12}。根据 T-TAPP，Γ, [X ↦ P]Δ ⊢ [X ↦ P]t_1 [[X ↦ P]T_2] : ([Z ↦ [X ↦ P]T_2]([X ↦ P]T_{12})，即 Γ, [X ↦ P]Δ ⊢ [X ↦ P]t_1 [T_2] : [X ↦ P]([Z ↦ T_2]T_{12})。





情况 T-SUB：
$\Gamma, X <: Q, \Delta \vdash t : S$
$\Gamma, X <: Q, \Delta \vdash S <: T$

根据归纳假设，$\Gamma, X <: P \vdash [X \mapsto P]t : [X \mapsto P]T$。根据替换下的子类型保持（引理 26.4.8），我们有 $\Gamma, [X \mapsto P]\Delta \vdash [X \mapsto P]S <: [X \mapsto P]T$，结果由 T-SUB 得出。

接下来，我们建立子类型的一些简单结构性质。

### 26.4.10 引理 [子类型关系的反演，从右到左]:

- 1. 如果 $\Gamma \vdash S <: X$，则 S 是一个类型变量。
- 2. 如果 $\Gamma \vdash S <: T_1 \to T_2$，则 S 要么是一个类型变量，要么 S 具有 $S_1 \to S_2$ 的形式，且 $\Gamma \vdash T_1 <: S_1$ 与 $\Gamma \vdash S_2 <: T_2$。
- 3. 如果 $\Gamma \vdash S <: \forall X <: U_1 . T_2$，则 S 要么是一个类型变量，要么 S 具有 $\forall X <: U_2 . S_2$ 的形式，且 $\Gamma, X <: U_1 \vdash S_2 <: T_2$。

证明：第(1)部分是对子类型推导的简单归纳。唯一有趣的情况是规则 S-TRANS，它通过两次应用归纳假设，先对右前提，再对左前提进行。其他部分的论证类似，在传递性情况中使用第(1)部分。

### 26.4.11 练习 [推荐]: 显示以下"从左到右反演"性质:

- 1. 如果 $\Gamma \vdash S_1 \to S_2 <: T$，则 T 要么等于 Top，要么 T = $T_1 \to T_2$ 且 $\Gamma \vdash T_1 <: S_1$ 与 $\Gamma \vdash S_2 <: T_2$。
- 2. 如果 $\Gamma \vdash \forall X <: U . S_2 <: T$，则 T 要么等于 Top，要么 T = $\forall X <: U . T_2$ 且 $\Gamma, X <: U \vdash S_2 <: T_2$。
- 3. 如果 $\Gamma \vdash X <: T$，则 T 要么等于 Top，要么 T = X，或者 $\Gamma \vdash S <: T$ 且 X:S $\in \Gamma$。
- 4. 如果 $\Gamma \vdash Top <: T$，则 T = Top。

引理 26.4.10 反过来用于建立类型关系的一个直接结构性质，该性质在类型保持证明的关键情况中需要。

### 26.4.12 引理:

- 1. 如果 $\Gamma \vdash \lambda x : S_1 . s_2 : T$ 且 $\Gamma \vdash T <: U_1 \to U_2$，则 $\Gamma \vdash U_1 <: S_1$ 且存在某个 S_2 使得 $\Gamma, x : S_1 \vdash s_2 : S_2$ 与 $\Gamma \vdash S_2 <: U_2$。
- 2. 如果 $\Gamma \vdash \lambda x : S_1 . s_2 : T$ 且 $\Gamma \vdash T <: \forall X <: U_1 . U_2$，则 U_1 = S_1 且存在某个 S_2 使得 $\Gamma, X <: S_1 \vdash s_2 : S_2$ 与 $\Gamma, X <: S_1 \vdash S_2 <: U_2$。

证明：对类型推导进行直接归纳，在归纳情况中使用引理 26.4.10（规则 T-SUB）。

有了这些事实，类型保持的证明是直接的。

### 26.4.13 定理 [类型保持]: 如果 $\Gamma \vdash t : T$ 且 $t \to t'$，则 $\Gamma \vdash t' : T$。

证明：通过对 $\Gamma \vdash t : T$ 的推导进行归纳。所有情况都是直接的，使用上面建立的事实。

情况 T-VAR、T-ABS、T-TABS：t = x，t = $\lambda X <: T_1 . t_2$，或 t = $\lambda X <: U . t$。这些情况实际上不可能发生，因为我们假设了 $t \to t'$，并且不存在变量、抽象或类型抽象的求值规则。

情况 T-APP：t = t1 t2，$\Gamma \vdash t_1 : T_{11} \to T_{12}$，T = T12，$\Gamma \vdash t_2 : T_{11}$。根据求值关系的定义，有三种子情况：

子情况：t1 → t1'，t' = t1' t2。结果由归纳假设和 T-APP 得出。

子情况：t1 是一个值，t2 → t2'，t' = t1 t2。同上。

子情况：t1 = $\lambda X <: U_{11} . U_{12}$，t' = [X ↦ t2]U12。根据引理 26.4.12，存在某个 U12 使得 $\Gamma, x : U_{11} \vdash t_2 : U_{12}$，且 $\Gamma \vdash T_{11} <: U_{11}$ 与 $\Gamma \vdash U_{12} <: T_2$。根据替换下的类型保持（引理 26.4.6），$\Gamma \vdash [x \mapsto t_2]U_{12} : U_{12}$，从而得到 $\Gamma \vdash [x \mapsto t_2]U_{12} : T_2$。

情况 T-TAPP：t = t1 [T2]，$\Gamma \vdash t : \forall X <: T_1 . T_{12}$，T = [X ↦ T2]T12，$\Gamma \vdash T_2 <: T_{11}$。

根据求值关系的定义，有两种子情况：

子情况：t1 → t1'，t' = t1' [T2]。结果由归纳假设和 T-TAPP 得出。

子情况：t1 = $\lambda X <: U_{11} . U_{12}$，t' = [X ↦ T2]U12。根据引理 26.4.12，U11 = T11 且 $\Gamma, X <: U_{11} \vdash U_{12} : U_{12}$，且 $\Gamma, X <: U_{11} \vdash T_2 <: T_2$。$\Gamma \vdash [X \mapsto T_2]U_{12} : [X \mapsto T_2]U_{12}$，从而根据引理 26.4.8 和 T-SUB 得出 $\Gamma \vdash [X \mapsto T_2]U_{12} : [X \mapsto T_2]T_{12}$。

情况 T-SUB：$\Gamma \vdash t : S \quad \Gamma \vdash S <: T$。根据归纳假设，$\Gamma \vdash t' : S$，结果由 T-SUB 得出。

$F_c$ 的进展定理是带子类型的简单类型λ演算中相应定理的直接扩展。和往常一样，我们首先记录一个规范形式性质，告诉我们箭头类型和量化类型的闭值可能的形状。

### 26.4.14 引理 [规范形式]:

- 1. 如果 v 是类型 $T_1 \to T_2$ 的闭值，则 v 具有 $\lambda x : S_1 . t_2$ 的形式。
- 2. 如果 v 是类型 $\forall X <: T_1 . T_2$ 的闭值，则 v 具有 $\Lambda X <: T_1 . t_2$ 的形式。

证明：两部分都通过对类型推导进行归纳；我们只对第二部分给出论证。通过检查类型规则，很明显，$v : \forall X <: T_1 . T_2$ 推导中的最后一条规则必须是 T-TABS 或 T-SUB。如果是 T-TABS，则所需结果直接来自规则的前提。因此，假设最后一条规则是 T-SUB。从该规则的前提中，我们有 $\vdash v : S$ 和 $S <: \forall X <: T_1 . T_2$。根据反演引理（26.4.10），我们知道 S 具有 $\forall X <: T_1 . S_2$ 的形式。结果现在来自归纳假设。

有了这个，进展的证明是直接的。

### 26.4.15 定理 [进展]: 如果 t 是一个闭的、类型正确的 $F_c$ 项，则 t 要么是一个值，要么存在某个 t' 使得 $t \to t'$。

证明：通过对类型推导进行归纳。变量情况不可能发生，因为 t 是闭的。λ抽象的两种情况是直接的，因为项抽象和类型抽象都是值。应用、类型应用和子类型化的情况更有趣；我们只展示后两者（项应用与类型应用类似）。

情况 T-TAPP：t = t1 [T2]，$\vdash t_1 : \forall X <: T_{11} . T_{12}$
$\Gamma \vdash T_2 <: T_{11}$
T = [X ↦ T2]T12

根据归纳假设，t1 要么是一个值，要么可以进行一步求值。如果 t1 可以进行一步，则规则 E-TAPP1 适用于 t。否则，如果 t1 是一个值，则规范形式引理（26.4.14）的第(2)部分告诉我们 t1 具有 $\Lambda X <: T_{11} . t_2$ 的形式，因此规则 E-TAPPTABS 适用于 t。

情况 T-SUB：$\Gamma \vdash t : S \quad \Gamma \vdash S <: T$

结果直接来自归纳假设。

### 26.4.16 练习 [*** -]: 将本节的论证扩展到完整的 $F_c$。

新的语法形式
T ::= ...
{∃X <: T1, T}
类型：
存在类型

新的类型规则
$\Gamma \vdash t : T$
$\Gamma \vdash t_2 : [X = U]T_2 \quad \Gamma \vdash U <: T_1$
-----------------------------------
$\Gamma \vdash \{*U, t_2\} \text{ as } \{\exists X <: T_1, T_2\} : \{\exists X <: T_1, T_2\}$ (T-PACK)
: $\{\exists X <: T_1, T_2\}$

新的子类型规则
$\Gamma \vdash S <: T$
$\Gamma, X <: U \vdash S_2 <: T_2$
(S-SOME)
$\Gamma \vdash \{\exists X <: U, S_2\} <: \{\exists X <: U, T_2\}$

$\Gamma \vdash t_1 : \{\exists X <: T_{11}, T_{12}\}$
$\Gamma, X <: T_{11}, t_1 : X \vdash t_2 : T_2$
-----------------------------------
$\Gamma \vdash \text{let } \{X, x\} = t_1 \text{ in } t_2 : T_2$ (T-UNPACK)

图 26-3：有界存在量化（核心变体）

### 26.5 有界存在类型

我们可以像对通用类型所做的那样，为存在类型（第24章）添加界限，从而得到有界存在类型，如图26-3所示。与有界通用类型一样，子类型规则 S-SOME 有两种形式，一种要求被比较的两个量化器的界限必须相同，另一种允许它们不同。

- 26.5.1 练习 [★]: S-SOME 的完整变体是什么？

- 26.5.2 练习 [★]: 在带记录和存在类型的纯 System F（但没有子类型）中，你能找到多少种不同的方式选择 T 使得 `{*Nat, {a=5,b=7}} as T;` 类型正确？如果我们添加子类型和有界存在类型，是否会得到更多？□

我们在 §24.2 中看到，普通存在类型可以用于实现抽象数据类型。当我们为存在量化器添加界限时，在 ADT 层面获得了相应的细化，Cardelli 和 Wegner (1985) 将其称为部分抽象类型。关键直觉是，有界存在类型向外部世界揭示其表示类型的一些结构，同时保持表示类型的确切身份隐藏。

例如，假设我们像在 §24.2 中那样实现一个计数器 ADT，但在类型注解中添加界限 Counter <: Nat。

```
counterADT =
{*Nat, {new = 1, get = λi:Nat. i, inc = λi:Nat. succ(i)}}
as {Counter <: Nat,
{new: Counter, get: Counter → Nat, inc: Counter → Counter}};
```



counterADT : {*计数器 = 自然数，
 {new:Counter, get:Counter->Nat, inc:Counter->Counter}}

我们可以像以前一样使用这个计数器 ADT，将其类型和项组件绑定到变量 Counter 和 counter，然后使用 counter 的字段对计数器执行操作。

```
let {Counter,counter} = counterADT in
counter.get (counter.inc (counter.inc counter.new));
```

```
2 : Nat
```

此外，我们现在被允许直接将 Counter 值用作数字：

```
let {Counter,counter} = counterADT in
succ (succ (counter.inc counter.new));
```

```
4 : Nat
```

另一方面，我们仍然无法将数字用作 Counters：

```
let {Counter,counter} = counterADT in
counter.inc 3;
```

```
Error: parameter type mismatch
```

实际上，在这个计数器抽象的版本中，我们选择通过揭示其表示来使外部世界更容易使用计数器，同时保留对计数器如何被创建的控制。

#### 26.5.3 练习 [***]: 假设我们想要定义两个抽象数据类型，Counter 和 ResetCounter，使得 (1) 两个 ADT 都提供操作 new、get 和 inc，(2) ResetCounter 另外提供一个 reset 操作，它接受一个计数器并返回一个设置为某个固定值（比如说 1）的新计数器，(3) 两个 ADT 的客户端被允许在 Counter 的位置使用 ResetCounter（即，我们有 ResetCounter <: Counter），并且 (4) 对客户端来说，不再透露关于计数器和重置计数器如何表示的任何更多信息。可以使用有界存在性包来实现这一点吗？

我们可以对用存在性来编码对象的方式做出类似的改进，源自 §24.2。在那里，存在性包的见证类型被用来表示对象内部状态的类型，这些内部状态是实例变量的记录。通过使用有界存在性来代替无界存在性，我们可以向外部世界揭示对象一些（但不是全部）实例变量的名称和类型。例如，这里是一个计数器对象，其内部状态部分可见，仅显示其 x 字段，同时限制其（并不十分有趣）私有字段的可见性：

```
c = {*x:Nat, private:Bool},
{state = {x=5, private=false},
 methods = {get = λs:{x:Nat}. s.x,
            inc = λs:{x:Nat}. {x = succ(s.x), private = s.private}}}
as {∃X:<:{x:Nat}, {state:X, methods: {get:X->Nat, inc:X->X}}};
c : {∃X:<:{x:Nat}, {state:X, methods: {get:X->Nat, inc:X->X}}}
```

与上面的部分抽象计数器 ADT 类似，这样的计数器对象让我们可以选择通过调用其 get 方法来访问其值，或者直接深入内部查看其状态的 x 字段。

#### 26.5.4 练习 [**]*: 展示如何将 §24.3 中用全称来编码存在性的方式扩展到用有界全称来编码有界存在性。检查子类型规则 S-SOME 是否从该编码和有界全称的子类型规则中得出。□

### 26.6 注释

CLU (Liskov et al., 1977, 1981; Schaffert, 1978; Scheifler, 1978) 似乎是最早的具有类型安全有界量化的语言。CLU 的参数边界概念本质上是将量化-有界量化（§26.2）推广到多个类型参数。

此处所呈现形式的有界量化的想法是由 Cardelli 和 Wegner (1985) 在语言 Fun 中引入的。他们的 "Kernel Fun" 演算对应于我们的 kernel F<:。基于 Cardelli 早先的非正式想法，并使用 Mitchell (1984b) 开发的技术进行形式化，Fun 将 Girard-Reynolds 多态（Girard, 1972; Reynolds, 1974）与 Cardelli 的一阶子类型演算（1984）相结合。原始的 Fun 由 Bruce 和 Longo (1990) 简化并略作推广，随后又由 Curien 和 Ghelli (1992) 简化并推广，得出了我们称之为 full F<: 的演算。关于有界量化最全面的论文是 Cardelli, Martini, Mitchell, 和 Scedrov (1994) 的调查论文。

F<:< 已被 Cardelli 和 Mitchell (1991)、Bruce (Bruce, 1991)、Cardelli (1992) 以及 Canning, Cook, Hill, Olthoff, 和 Mitchell (1989b) 扩展，以包含记录类型和更丰富的继承概念。有界量化在 Cardelli 的编程语言 Quest (1991, Cardelli and Longo, 1991)、在 HP Labs 开发的 Abel 语言 (Canning, Cook, Hill, and Olthoff, 1989a; Canning, Cook, Hill, Olthoff, and Mitchell, 1989b; Canning, Hill, and Olthoff, 1988; Cook, Hill, and Canning, 1990)，以及在诸如 GJ (Bracha, Odersky, Stoutamire, and Wadler, 1998)、Pict (Pierce and Turner, 2000) 和 Funnel (Odersky, 2000) 等更新的设计中也起着关键作用。

有界量化对代数数据类型的 Church 编码（§26.3）的影响已被 Ghelli (1990) 以及 Cardelli, Martini, Mitchell, 和 Scedrov (1994) 考虑过。

F<:< 与交叉类型（§15.7）的扩展已被 Pierce (1991b, 1997b) 研究。该系统的带高种的变体已被 Compagnoni 和 Pierce (1996) 应用于具有多重继承的面向对象语言的建模；其元理论特性已被 Compagnoni (1994) 分析。

## 27 案例研究：命令式对象，再探

第 18 章在带有记录、引用和子类型的简单类型演算中开发了一系列惯用法，模拟了命令式面向对象编程风格的核心。在该章的末尾（在 §18.12 中），我们花费了一些精力来提高我们对象的运行时效率，方法是将构建对象方法表的工作从方法调用时间移到对象创建时间。在本章中，我们使用有界量化来进一步提高模型的效率。

§18.12 中的关键思想是，在调用类时将一个指向“自身方法表”的引用传递给该类。类在定义其自身方法时使用这个引用，随后我们回填该引用以指向类返回的完成的方法表。例如，如果 SetCounter 和 SetCounterRep 是带有 get、set 和 inc 方法的一类计数器对象的公共接口和内部表示类型，

```
SetCounterRep = {get:Unit->Nat, set:Nat->Unit, inc:Unit->Unit};
```

```
CounterRep = {x: Ref Nat};
```

那么我们可以像这样实现一类设置计数器：

```
setCounterClass =
  λr:CounterRep. λself: Source SetCounter.
    {get = λ_:Unit. !(r.x),
     set = λi:Nat. r.x:=i,
     inc = λ_:Unit. {self.set
       (succ (!self.get))}};
```

```
setCounterClass : CounterRep → (Source SetCounter) → SetCounter
```

本章中的示例是带有记录（图 15-3）和引用（13-1）的 Fc<sub>c</sub> 项。相关的 OCaml 实现是 fullsubref。

我们为 self 参数使用类型 Source SetCounter 而不是 Ref SetCounter，因为当我们定义 setCounterClass 的子类时，这个新类的 self 将具有不同的类型。例如，如果 InstrCounter 和 InstrCounterRep 是一类带有计数器对象的接口和表示类型，

```
InstrCounter = {get:Unit->Nat, set:Nat->Unit,
 inc:Unit->Unit, accesses:Unit->Nat};
```

```
InstrCounterRep = {x: Ref Nat, a: Ref Nat};
```

那么我们可以像下面这样定义类本身：

```
instrCounterClass =
\r:InstrCounterRep. \self: Source InstrCounter.
let super = setCounterClass r self in
{get = super.get,
 set = \i:Nat. (r.a:=succ((!r.a)); super.set i),
 inc = super.inc,
 accesses = \_:Unit.
 (!r.a);
};
```

```
instrCounterClass : InstrCounterRep ->
 (Source InstrCounter) -> InstrCounter
```

这里 self 参数的类型是 Source InstrCounter，我们需要能够从 Source InstrCounter 强制转换为 Source SetCounter，以便在构建 super 时将此 self 作为 self 参数传递给 setCounterClass。协变的 Source 构造器允许这种强制转换，而不变的 Ref 构造器则不允许。

然而，正如我们在 §18.12 末尾所观察到的，这个类模型的效率仍然不是最优的。由于同一个方法表与从给定类实例化的每个对象相关联，我们理应只在类创建时构建一次这个表，并在每次创建对象时重复使用它。这将更准确地反映现实世界面向对象语言的实现惯例，在其中，一个对象不携带任何方法，而只是携带一个指向表示其类的数据结构的指针，方法实际上存储在那里。1

说同样事情的另一种方式是观察到，上面类的参数顺序（首先是实例变量，然后是 self）是颠倒的：

1. 事实上，现实世界的面向对象语言更进一步。与其计算和存储一个完整的方法表，不如每个类只存储它相对于其超类所添加或重写的方法。因此，按我们的意义上的方法表根本不会被构建——在方法调用时，我们只需从接收器对象的实际类开始，沿着类层次结构向上查找，直到找到我们想要的方法的定义。这种运行时查找对静态类型分析来说棘手，我们在这里不予处理。




self 参数用于构建类表，但实例变量记录 r 直到方法实际被调用时才会被使用。如果 self 是第一个参数，那么我们可以在传入 r 参数之前计算方法表；我们可以只对类的 self 参数进行一次部分应用，一次性完成此计算，并通过将其应用于多个实例变量记录来生成结果方法表的多个副本。具体来说，我们希望将 setCounterClass 重写如下：

```
setCounterClass =
  \self: Source (CounterRep->SetCounter).
  \r:CounterRep.
    {get = \_.Unit. !(r.x),
     set = \i:Nat. r.x:=i,
     inc = \_.Unit. (!self r).set
       (succ ((!self r).get unit))};
```

> setCounterClass : (Source (CounterRep->SetCounter)) -> CounterRep -> SetCounter

此版本与前一版本之间有三个显著差异。首先，新版本在 r 之前获取 self。其次，self 的类型已从 SetCounter 更改为 CounterRep->SetCounter。这一更改由第一点所迫，因为 self 的类型必须与类返回的方法表的类型相同。第三，类体中每个 !self 的使用都变为 (!self r)。这一更改由第二点所迫。

我们新计数器的实例化函数定义如下：

```
newSetCounter =
  let m = ref (\r:CounterRep. error as SetCounter) in
  let m' = setCounterClass m in
  (m := m';
   \l:Unit. let r = {x=ref 1} in m' r);
```

> newSetCounter : Unit -> SetCounter

请注意，此定义的前三行仅在定义 newSetCounter 时求值一次。求值在最后一行的平凡抽象处停止，该抽象可以反复应用以创建对象；每次，它都会为实例变量的新记录 r 分配存储空间，并用 r 实例化方法表 m' 以生成一个新对象。

不幸的是，通过以这种方式重新排列 setCounterClass，我们引入了状态类型 CounterRep 的逆变出现，当我们尝试定义 setCounterClass 的子类时，这会给我们带来麻烦。

```
instrCounterClass =
  \self: Source (InstrCounterRep->InstrCounter).
  let super = setCounterClass self in
  \r:InstrCounterRep.
  {get = (super r).get,
   set = \i:Nat. (r.a:=succ((!r.a)); (super r).set i),
   inc = (super r).inc,
   accesses = \_.Unit. !(r.a)};
```

> 错误：参数类型不匹配

不匹配出现在 super 的定义中，我们在那里用传递给子类的相同 self 来实例化超类 setCounterClass。不幸的是，当前的 self 是（对）类型 InstrCounterRep->InstrCounter 的函数的引用，它不是 CounterRep->SetCounter 的子类型，因为箭头左侧的方向反了。

我们可以通过再次重写 setCounterClass 来解决这个问题，这次使用有界量化。

```
setCounterClass =
  \R<:CounterRep.
  \self: Source(R->SetCounter).
  \r: R.
  {get = \_.Unit. !(r.x),
   set = \i:Nat. r.x:=i,
   inc = \_.Unit. (!self r).set (succ((!self r).get unit))};
```

> setCounterClass : \R<:CounterRep. (Source (R->SetCounter)) -> R -> SetCounter

此更改的作用是使 setCounterClass 对其接收的 self 参数要求稍微低一些。稍微拟人化一点，我们可以说之前的 setCounterClass 版本对其环境说：“请传递一个接受 CounterRep 作为参数的 self 参数给我，我将使用它来构建一个也期望 CounterRep 参数的方法表。”新版本则说：“请告诉我我们正在构建的对象的表示类型 R；该类型必须至少有一个字段 x，因为我需要使用它。然后给我一个（对）接受 R 作为参数并返回至少具有 SetCounter 接口方法的方法表的 self（引用），我将构建并返回另一个同类的对象。”

当我们定义子类 instrCounterClass 时，可以最清楚地看到此更改的效果。

```
instrCounterClass =
  \R<:InstrCounterRep.
  \self: Source(R->InstrCounter).
  \r: R.
  let super = setCounterClass [R] self in
  {get = (super r).get,
   set = \i:Nat. (r.a:=succ((!r.a)); (super r).set i),
   inc = (super r).inc,
   accesses = \_.Unit. (!r.a)};
```

> instrCounterClass : \forall R<:InstrCounterRep. (Source (R->InstrCounter)) -> R -> InstrCounter

此定义之所以成功而之前的定义失败，原因在于绑定到 super 的表达式中子化的不同用法，我们在那里提升 self 的类型以使其对超类可接受。之前，我们试图证明

```
Source(InstrCounterRep->InstrCounter)
<: Source(CounterRep->SetCounter),
```

这是错误的。现在我们只需要证明

```
Source(R->InstrCounter) <: Source(R->SetCounter),
```

这是正确的。

我们新类编码的对象创建函数与旧函数非常相似。例如，这里是仪器化计数器子类的创建者。

```
newInstrCounter =
  let m = ref (\r:InstrCounterRep. error as InstrCounter) in
  let m' = instrCounterClass [InstrCounterRep] m in
  (m := m';
   \l:Unit. let r = {x=ref 1, a=ref 0} in m' r);
```

> newInstrCounter : Unit -> InstrCounter

唯一的区别是，我们需要用实例变量记录的实际类型 InstrCounterRep 来实例化 instrCounterClass。与之前一样，前三行仅在绑定 newInstrCounter 时执行一次。

最后，这里有一些测试来演示我们的计数器行为符合预期。

```
ic = newInstrCounter unit;
ic.inc unit;
ic.get unit;
```

> 2 : Nat

```
ic.accesses unit;
```

> 1 : Nat

### 27.1 练习 [推荐，****]：我们新的类编码依赖于 Source 类型构造子的协变。是否可以在仅具有有界量化和不变 Ref 构造子的语言中实现相同的效率（即，给出具有相同操作行为的类的良好类型化编码）？

## 28 有界量化的元理论

在本章中，我们为 F<: 发展子类型和类型检查算法。我们研究了系统的内核和完整两种变体，它们的行为有些不同。某些属性两者都有，但对完整变体来说更难证明，而另一些属性在完整 F<: 中则彻底丢失——这是我们为该系统额外表达能力所付出的代价。

我们首先在 §28.1 和 §28.2 中介绍一种适用于两种系统的类型检查算法。然后我们考虑子类型检查，首先在 §28.3 中讨论内核系统，然后在 §28.4 中讨论完整系统。§28.5 继续讨论完整 F<: 中的子类型，重点在于子类型关系是不可判定的这一令人惊讶的事实。§28.6 表明内核系统具有连接和交汇，而完整系统则没有。§28.7 涉及有界存在类型引起的一些问题，§28.8 考虑添加最小 Bot 类型的影响。

### 28.1 暴露

在 §16.2 中为带子类型的简单类型 lambda 演算提出的类型检查算法中，关键思想是从子项的最小类型计算每个项的最小类型。我们可以对 F<: 使用相同的基本思想，但需要考虑到系统中存在类型变量所带来的一个小复杂性。考虑以下项

```
f = \X<:Nat->Nat. \y:X. y 5 ;
```

> f : \forall X<:Nat->Nat. X -> Nat

此项显然类型正确，因为在应用 y 5 中变量 y 的类型可以通过 T-SUB 提升为 Nat -> Nat。但是 y 的最小类型是

本章研究的系统是纯 F<:（图 26-1）。相应的实现是 purefsub；fullfsub 实现还包括存在类型（24-1）和第 11 章中的几个扩展。




⊢ V <: Top

## 暴露

X:<: T ∈ Γ   Γ ⊢ T ⇑ T'
--------------------------- (XA-PROMOTE)
Γ ⊢ X ⇑ T'

Γ ⊢ T ⇑ T'

T is not a type variable
--------------------------- (XA-OTHER)
Γ ⊢ T ⇑ T

图 28-1: $F_{<:}$ 的曝光算法。

X 不是箭头类型。为了找到整个应用的最小类型，我们需要找到 y 所具有的最小箭头类型——即，是类型变量 X 的超类型的最小箭头类型。这并不令人意外，我们可以通过提升 y 的最小类型，直到它不再是类型变量，从而找到这个类型。

形式上，我们写 $\Gamma \vdash S \Rightarrow T$（读作 "在 $\Gamma$ 下 S 曝光为 T"）表示 "T 是 S 的最小非变量超类型"。曝光通过对变量的重复提升来定义，如图 28-1 所示。

不难看出这些规则定义了一个全函数。而且，对类型进行曝光的结果总是具有非变量形式的最小超类型。例如，如果 $\Gamma = X<:\text{Top}; Y<:\text{Nat--Nat}, Z<:Y; W<:Z$，则：

```
Γ ⊢ Top ⇑ Top      Γ ⊢ Y ⇑ Nat--Nat      Γ ⊢ W ⇑ Nat--Nat
Γ ⊢ X ⇑ Top        Γ ⊢ Z ⇑ Nat--Nat
```

曝光的基本性质可以总结如下。

#### 28.1.1 引理 [曝光]: 假设 $\Gamma \vdash S \Rightarrow T$。则：

- 1. $\Gamma \vdash S <: T$。
- 2. 如果 $\Gamma \vdash S <: U$ 且 U 不是变量，则 $\Gamma \vdash T <: U$。

证明：部分 (1) 通过对 $\Gamma \vdash S \Rightarrow T$ 的推导进行归纳，部分 (2) 通过对 $\Gamma \vdash S <: U$ 的推导进行归纳。

### 28.2 最小类型化

计算最小类型的算法现在沿着与带子类型的简单类型 lambda 演算相同的思路构建，只有一个额外的变化：当我们对应用进行类型检查时，我们计算左侧的最小类型，然后对该类型进行曝光以获得箭头类型，如图 28-2 所示。如果左侧的曝光没有产生箭头类型，则规则 TA-App 不适用，该应用类型错误。同样，我们通过曝光类型应用的左侧来获取量化类型，从而对其进行类型检查。

| 规则 | 前提 | 结论 |
| :--- | :--- | :--- |
| (TA-VAR) | x:T $\in$ $\Gamma$ | $\Gamma \vdash x : T$ |
| (TA-ABS) | $\Gamma, x:T_1 \vdash t_2 : T_2$ | $\Gamma \vdash \lambda x:T_1.t_2 : T_1 \to T_2$ |
| (TA-APP) | $\Gamma \vdash t_1 : T_1 \quad \Gamma \vdash T_2 <: T_{11}$ | $\Gamma \vdash t_1 t_2 : T_{12}$ |
| (TA-TABS) | $\Gamma, X <: T_1 \vdash t_2 : T_2$ | $\Gamma \vdash \lambda X <: T_1 . t_2 : \forall X <: T_1 . T_{12}$ |
| (TA-TAPP) | $\Gamma \vdash t_1 : \forall X <: T_{11} . T_{12} \quad \Gamma \vdash T_2 <: T_{11}$ | $\Gamma \vdash t_1 [T_2] : [X \mapsto T_2] T_{12}$ |

图 28-2: $F_{<:}$ 的算法类型化。

该算法相对于原始类型规则的健全性和完整性易于证明。我们给出了核心 $F_{<:}$ 的证明（全 $F_{<:}$ 的论证类似；参见练习 28.2.3）。

#### 28.2.1 定理 (最小类型化):

- 1. 如果 $\Gamma \vdash t : T$，则 $\Gamma \vdash t : T$。
- 2. 如果 $\Gamma \vdash t : T$，则 $\Gamma \vdash t : M$，且 $\Gamma \vdash M <: T$。

证明：部分 (1) 是对算法推导的直接归纳，应用情况使用引理 28.1.1 的部分 (1)。部分 (2) 通过对 $\Gamma \vdash t : T$ 的推导进行归纳，并对推导中使用的最后一条规则进行情况分析。最有趣的情况是 T-App 和 T-Tapp 的情况。

情况 T-VAR: t = x，且 x:T $\in$ $\Gamma$。根据 TA-VAR，$\Gamma \vdash x : T$。根据 S-Refl，$\Gamma \vdash T <: T$。

情况 T-ABS: t = $\lambda$X<T1>.t2，$\Gamma$, X:T1 $\vdash$ t2 : T2，T = T1->T2。根据归纳假设，$\Gamma$, X:T1 $\vdash$ t2 : M2，对某些 M2 满足 $\Gamma$, X:T1 $\vdash$ M2 <: T2——即，$\Gamma \vdash$ M2 <: T2，因为子类型不依赖于上下文中的术语变量绑定（引理 26.4.4）。根据 TA-ABS，$\Gamma \vdash t$ : T1->M2。根据 S-Refl 和 S-Arrow，$\Gamma \vdash$ T1->M2 <: T1->T2。

情况 T-APP: t = t1 t2，$\Gamma \vdash$ t1 : T11 -> T12，$\Gamma \vdash$ T = T12，$\Gamma \vdash$ t2 : T11。
根据归纳假设，我们得到 $\Gamma \vdash$ t1 : M1 和 $\Gamma \vdash$ t2 : M2，其中 $\Gamma \vdash$ M1 <: T11 -> T12 且 $\Gamma \vdash$ M2 <: T11。令 N1 为 M1 的最小非变量超类型，即 $\Gamma \vdash$ M1 $\Rightarrow$ N1。根据引理 28.1.1 的部分 (2)，$\Gamma \vdash$ N1 <: T11 -> T12。由于我们知道 N1 不是变量，子类型关系的反演引理 (26.4.10) 告诉我们 N1 = N11 -> N12，其中 $\Gamma \vdash$ T11 <: N11 且 $\Gamma \vdash$ T12 <: N12。根据传递性，$\Gamma \vdash$ M2 <: N11，因此规则 TA-APP 适用，得出 $\Gamma \vdash$ t1 t2 : N12，满足要求。

情况 T-TABS: t = $\lambda$X<:T1 . t2，$\Gamma$, X<:T1 $\vdash$ t2 : T2，$\Gamma \vdash$ T = $\forall$ X<:T1 . T2。
根据归纳假设，$\Gamma$, X<:T1 $\vdash$ t2 : M2，对某些 M2 满足 $\Gamma$, X<:T1 $\vdash$ M2 <: T2。根据 TA-TABS，$\Gamma \vdash$ t : $\forall$ X<:T1 . M2。根据 S-ALL，$\Gamma \vdash$ $\forall$ X<:T1 . M2 <: $\forall$ X<:T1 . T2。

情况 T-TAPP: t = t1 [T2]，$\Gamma \vdash$ t1 : $\forall$ X<:T11 . T12，$\Gamma \vdash$ T = [X -> T2]T12，$\Gamma \vdash$ T2 <: T11。
根据归纳假设，我们有 $\Gamma \vdash$ t1 : M1，其中 $\Gamma \vdash$ M1 <: $\forall$ X<:T11 . T12。令 N1 为 M1 的最小非变量超类型，即 $\Gamma \vdash$ M1 $\Rightarrow$ N1。根据引理 28.1.1，$\Gamma \vdash$ N1 <: $\forall$ X<:T1 . T12。但我们知道 N1 不是变量，因此子类型关系的反演引理 (26.4.10) 告诉我们 N1 = $\forall$ X<:T1 . N2，其中 $\Gamma$, X<:T1 $\vdash$ N2 <: T12。规则 TA-TAPP 给出 $\Gamma \vdash$ t1 [T2] : [X -> T2]N12，而替换下的子类型保持性（引理 26.4.8）得出 $\Gamma \vdash$ [X -> T2]N12 <: [X -> T2]T12 = T。

情况 T-SUB: $\Gamma \vdash$ t : S，$\Gamma \vdash$ S <: T。
根据归纳假设，$\Gamma \vdash$ t : M，且 $\Gamma \vdash$ M <: S。根据传递性，$\Gamma \vdash$ M <: T。

### 28.2.2 推论 [类型化的可判定性]: 给定子类型关系的判定过程，核心 $F_{<:}$ 的类型化关系是可判定的。

证明。对于任何 $\Gamma$ 和 t，我们可以通过使用算法类型化规则生成 $\Gamma \vdash$ t : T 的证明来检查是否存在某个 T 使得 $\Gamma \vdash$ t : T。如果成功，那么根据 28.2.1 的部分 (1)，这个 T 也是 t 在原始类型化关系中的类型。如果不成功，那么根据 28.2.1 的部分 (2)，t 在原始类型化关系中没有类型。最后，请注意，算法类型化规则对应于一个终止算法，因为它们是语法导向的（对于给定的术语 t 最多只有一条适用），并且从下往上读时它们总是减小 t 的大小。

### 28.2.3 练习 [**]: 对于全 $F_{<:}$，上述证明需要在哪些地方进行修改？

### 28.3 核心 $F_{<:}$ 中的子类型

在 §16.1 中，我们曾指出，带子类型的简单类型 lambda 演算的声明式子类型关系不是语法导向的——即，它不能直接作为子类型算法来读取——原因有两点：(1) S-REFL 和 S-TRANS 的结论与其他两条规则重叠（因此，从下往上读取规则时，我们不知道应该尝试应用哪一条），以及 (2) S-TRANS 的前提提到了一个在结论中未出现的元变量（天真的算法必须以某种方式“猜测”它）。我们看到，这些问题可以通过简单地从系统中删除这两条有问题的规则来修复，但在这样做之前，我们必须先稍微修补一下系统，将三条独立的记录子类型规则合并为一条。

对于核心 $F_{<:}$，情况类似。同样，有问题的规则是 S-REFL 和 S-TRANS，我们通过删除这些规则并稍微修补剩余规则以考虑被删除规则的基本用法，从而得到一个算法。

在带子类型的简单类型 lambda 演算中，反身性规则没有基本用法——我们可以直接删除它而不改变可推导的子类型语句集合（引理 16.1.2，部分 1）。然而，在 $F_{<:}$ 中，形式为 \(\Gamma \vdash X <: X\) 的子类型语句只能通过反身性来证明。因此，当我们删除完整的反身性规则时，应该在其位置添加一个仅适用于变量的受限反身性公理。

```
\(\Gamma \vdash X <: X\)
```

同样，为了消除 S-TRANS，我们必须首先了解其哪些用法是基本的。这里，有趣的交互作用发生在 S-TVAR 规则上，该规则允许在推导子类型语句时使用关于类型变量的假设。例如，如果 \(\Gamma = W<:Top, X<:W, Y<:X, Z<:Y\)：那么如果从系统中删除 S-TRANS，语句 \(\Gamma \vdash Z <: W\) 将无法被证明。S-TRANS 的一个实例，其左侧子推导是公理 S-TVAR 的一个实例，如下所示：

```
Z <: Y \in \Gamma (S-TVAR)   ...   \vdots
----------------   ...   ----------------
\Gamma \vdash Z <: Y   ...   \Gamma \vdash Y <: W (S-TRANS)
------------------------------------------
           \Gamma \vdash Z <: W
```

一般来说，无法消除。幸运的是，这种形式的推导是子类型中传递性的*唯一*基本用法。通过引入一个新的子类型规则，可以使这一观察更加精确：

```
X<:U \in \Gamma   \Gamma \vdash U <: T
---------------------------
       \Gamma \vdash X <: T
```



## 算法子类型

Γ ⊢ S <: Top (SA-TOP)

Γ ⊢ X <: X (SA-REFL-TVAR)

X<:U ∈ Γ   Γ ⊢ U <: T
Γ ⊢ X <: T (SA-TRANS-TVAR)

Γ ⊢ T1 <: S1   Γ ⊢ S2 <: T2
Γ ⊢ S1 → S2 <: T1 → T2 (SA-ARROW)

Γ, X<:U1 ⊢ S2 <: T2
Γ ⊢ ∀X<:U1.S2 <: ∀X<:U1.T2 (SA-ALL)

图 28-3：kernel F<: 的算法子类型

that captures exactly this pattern of variable lookup followed by transitivity, and showing that replacing the transitivity and variable rules by this one does not change the set of derivable subtyping statements.

这些变化引导我们得到 kernel F<: 的算法子类型关系，如图 28-3 所示。我们在算法类型语句中为转乘符添加一个箭头，以便在涉及两者的讨论中将其与原始类型语句区分开来。

The fact that the new SA-REFL-TVAR and SA-TRANS-TVAR rules are sufficient replacements for the old reflexivity and transitivity rules is captured by the next two lemmas.

新的 SA-REFL-TVAR 和 SA-TRANS-TVAR 规则足以替换旧的自反性和传递性规则，这一点由接下来的两个引理所体现。

#### 28.3.1 LEMMA [REFLEXIVITY OF THE ALGORITHMIC SUBTYPE RELATION]: Γ ⊢ T <: T is provable for every Γ and T.

### 28.3.1 引理 [算法子类型关系的自反性]: 对于每个 Γ 和 T，Γ ⊢ T <: T 都是可证的。

Proof: By induction on T.

证明：对 T 进行归纳。

### 28.3.2 LEMMA [TRANSITIVITY OF THE ALGORITHMIC SUBTYPE RELATION]: If Γ ⊢ S <: Q and Γ ⊢ Q <: T, then Γ ⊢ S <: T.

### 28.3.2 引理 [算法子类型关系的传递性]: 如果 Γ ⊢ S <: Q 且 Γ ⊢ Q <: T，则 Γ ⊢ S <: T。

Proof: By induction on the sum of the sizes of the two derivations. Given two derivations, we proceed by a case analysis of the final rules in both.

证明：对两个推导的大小之和进行归纳。给定两个推导，我们对两者的最终规则进行情况分析。

If the right-hand derivation is an instance of SA-Top, then we are done, since Γ ⊢ S <: Top by SA-Top. If the left-hand derivation is an instance of SA-Top, then Q = Top and by looking at the algorithmic rules we see that the right-hand derivation must also be an instance of SA-Top.

如果右侧推导是 SA-Top 的实例，则我们完成了，因为根据 SA-Top，Γ ⊢ S <: Top。如果左侧推导是 SA-Top 的实例，则 Q = Top，通过查看算法规则可知右侧推导也必须是 SA-Top 的实例。

If either derivation is an instance of SA-REFL-TVAR, then we are again done since the other derivation is exactly the desired result.

如果任一推导是 SA-REFL-TVAR 的实例，则我们同样完成了，因为另一个推导正是所需的结果。

If the left-hand derivation ends with an instance of SA-TRANS-TVAR, then S = Y with Y<:U ∈ Γ and we have a subderivation with conclusion Γ ⊢ U <: Q, By the induction hypothesis, Γ ⊢ U <: T, and, by SA-TRANS-TVAR again, Γ ⊢ Y <: T, as required.

如果左侧推导以 SA-TRANS-TVAR 的实例结束，则 S = Y，其中 Y<:U ∈ Γ，且我们有一个结论为 Γ ⊢ U <: Q 的子推导。根据归纳假设，Γ ⊢ U <: T，再次根据 SA-TRANS-TVAR，Γ ⊢ Y <: T，符合要求。

If the left-hand derivation ends with an instance of SA-ARROW, then we have S = S1 → S2 and Q = Q1 → Q2, with subderivations Γ ⊢ Q1 <: S1 and Γ ⊢ S2 <: Q2. But since we have already considered the case where the right-hand derivation is SA-TOP, the only remaining possibility is that this derivation also ends with SA-ARROW; we therefore have T = T1 → T2 and two more subderivations Γ ⊢ T1 <: Q1 and Γ ⊢ Q2 <: T2. We now apply the induction hypothesis twice, obtaining Γ ⊢ T1 <: S1 and Γ ⊢ S2 <: T2. SA-ARROW now yields Γ ⊢ S1 → S2 <: T1 → T2, as required.

如果左侧推导以 SA-ARROW 的实例结束，则 S = S1 → S2 且 Q = Q1 → Q2，并有子推导 Γ ⊢ Q1 <: S1 和 Γ ⊢ S2 <: Q2。但由于我们已经考虑了右侧推导是 SA-TOP 的情况，唯一剩下的可能性是该推导也以 SA-ARROW 结束；因此 T = T1 → T2 且有两个额外的子推导 Γ ⊢ T1 <: Q1 和 Γ ⊢ Q2 <: T2。我们现在两次应用归纳假设，得到 Γ ⊢ T1 <: S1 和 Γ ⊢ S2 <: T2。SA-ARROW 现在得出 Γ ⊢ S1 → S2 <: T1 → T2，符合要求。

If the case where the left-hand derivation ends with an instance of SA-ALL, the argument is similar. We have S = ∀X<:U1.S2 and Q = ∀X<:U1.Q2, with a subderivation Γ, X<:U1 ⊢ S2 <: Q2. But again, since we have already considered the case where the right-hand derivation is SA-TOP, it must end with SA-ALL, so T = ∀X<:U1.T2 with a subderivation Γ, X<:U1 ⊢ Q2 <: T2. We apply the induction hypothesis to obtain Γ, X<:U1 ⊢ S2 <: T2, and SA-ALL to obtain Γ ⊢ ∀X<:U1.S2 <: ∀X<:U1.T2.

如果左侧推导以 SA-ALL 的实例结束，情况类似。我们有 S = ∀X<:U1.S2 且 Q = ∀X<:U1.Q2，并有一个子推导 Γ, X<:U1 ⊢ S2 <: Q2。但同样，由于我们已经考虑了右侧推导是 SA-TOP 的情况，它必须以 SA-ALL 结束，因此 T = ∀X<:U1.T2 且有一个子推导 Γ, X<:U1 ⊢ Q2 <: T2。我们应用归纳假设得到 Γ, X<:U1 ⊢ S2 <: T2，并应用 SA-ALL 得到 Γ ⊢ ∀X<:U1.S2 <: ∀X<:U1.T2。

### 28.3.3 THEOREM [SOUNDNESS AND COMPLETENESS OF ALGORITHMIC SUBTYPING]: Γ ⊢ S <: T iff Γ ⊢ S <: T.

### 28.3.3 定理 [算法子类型的健全性与完备性]: Γ ⊢ S <: T 当且仅当 Γ ⊢ S <: T。

Proof: Both directions proceed by induction on derivations. Soundness (⇒) is routine. Completeness (⇐) relies on Lemmas 28.3.1 and 28.3.2.

证明：两个方向均通过对推导进行归纳。健全性（⇒）是常规的。完备性（⇐）依赖于引理 28.3.1 和 28.3.2。

Finally, we need to check that the subtyping rules define an algorithm that is total—i.e., that terminates on all inputs. We do this by assigning a weight to each subtyping statement and checking that the algorithmic rules all have conclusions with strictly greater weight than their premises.

最后，我们需要检查子类型规则是否定义了一个全算法——即在所有输入上都终止。我们通过为每个子类型语句分配一个权重，并检查算法规则的所有结论都比其前提具有严格更大的权重来实现这一点。

### 28.3.4 DEFINITION: The weight of a type T in a context Γ, written weightΓ(T), is defined as follows:

### 28.3.4 定义：类型 T 在上下文 Γ 中的权重，记作 weightΓ(T)，定义如下：

- weightΓ(X) = weightΓ(U1) + 1 if Γ = Γ1, X<:U1, Γ2
- weightΓ(Top) = 1
- weightΓ(T1 → T2) = weightΓ(T1) + weightΓ(T2) + 1
- weightΓ(∀X<:T1.T2) = weightΓ,X<:T1(T2) + 1

The weight of a subtyping statement Γ ⊢ S <: T is the maximum weight of S and T in Γ.

子类型语句 Γ ⊢ S <: T 的权重是 Γ 中 S 和 T 的最大权重。

### 28.3.5 THEOREM: The subtyping algorithm terminates on all inputs.

### 28.3.5 定理：子类型算法在所有输入上都终止。

Proof: The weight of the conclusion in an instance of any of the algorithmic subtyping rules is strictly greater than the weight of any of the premises.

证明：任何算法子类型规则实例中结论的权重都严格大于任何前提的权重。

### 28.3.6 COROLLARY: Subtyping in kernel F<: is decidable.

### 28.3.6 推论：kernel F<: 中的子类型是可判定的。

| Left Column | Right Column |
| :--- | :--- |
| **Algorithmic subtyping** | |
| Γ ⊢ S <: Top (SA-TOP) | Γ ⊢ T1 <: S1   Γ ⊢ S2 <: T2 (SA-ARROW)<br>Γ ⊢ S1 → S2 <: T1 → T2 |
| Γ ⊢ X <: X (SA-REFL-TVAR) | |
| X<:U ∈ Γ   Γ ⊢ U <: T (SA-TRANS-TVAR) | Γ ⊢ T1 <: S1   Γ, X<:T1 ⊢ S2 <: T2 (SA-ALL) |
| Γ ⊢ X <: T | Γ ⊢ ∀X<:S1 . S2 <: ∀X<:T1 . T2 |

图 28-4：full F<: 的算法子类型

### 28.4 Subtyping in Full F<:

## 28.4 full F<: 中的子类型

The subtype checking algorithm for full F<:, summarized in Figure 28-4, is nearly the same as for kernel F<:: the only change is replacing SA-ALL with its more flexible variant. As with kernel F<:, the soundness and completeness of this algorithmic relation with respect to the original subtyping relation follow directly from the fact that the algorithmic relation is reflexive and transitive.

full F<: 的子类型检查算法（如图 28-4 所示）与 kernel F<: 的几乎相同：唯一的变化是将 SA-ALL 替换为其更灵活的变体。与 kernel F<: 一样，该算法关系相对于原始子类型关系的健全性和完备性直接源于算法关系是自反和传递的这一事实。

For reflexivity, the argument is exactly the same as before, but transitivity is a bit more delicate. To see why, recall the proof of transitivity for kernel F<: from the previous section (Lemma 28.3.2). The idea there was to take two subtyping derivations ending with the statements Γ ⊢ S <: Q and Γ ⊢ Q <: T, and to show how to rearrange their subderivations to construct a derivation of Γ ⊢ S <: T without using the transitivity rule, given (as an induction hypothesis) that it is possible to do the same with pairs of smaller derivations. Now, suppose we have two derivations ending with the new SA-ALL rule:

对于自反性，论证与之前完全相同，但传递性稍微微妙一些。要了解原因，请回顾前一节（引理 28.3.2）中 kernel F<: 的传递性证明。那里的想法是取两个以语句 Γ ⊢ S <: Q 和 Γ ⊢ Q <: T 结尾的子类型推导，并展示如何重新排列它们的子推导以构造 Γ ⊢ S <: T 的推导，而不使用传递性规则，前提是（作为归纳假设）可以对较小推导对做同样的事情。现在，假设我们有两个以新的 SA-ALL 规则结尾的推导：

::

Γ ⊢ Q1 <: S1   Γ, X<:Q1 ⊢ S2 <: Q2
-----------------------------------------------
Γ ⊢ ∀X<:S1 . S2 <: ∀X<:Q1 . Q2

::

Γ ⊢ T1 <: Q1   Γ, X<:T1 ⊢ Q2 <: T2
-----------------------------------------------
Γ ⊢ ∀X<:Q1 . Q2 <: ∀X<:T1 . T2

Following the pattern of the earlier proof, we would like to use the induction hypothesis to combine the left- and right-hand subderivations and finish with a single use of SA-ALL with the conclusion Γ ⊢ ∀X<:S1 . S2 <: ∀X<:T1 . T2. For the left-hand subderivations, there is no problem; the induction hypothesis gives us a transitivity-free derivation of Γ ⊢ T1 <: S1. For the right-hand subderivations, however, the induction hypothesis does not apply because the contexts in the subderivations are different—the upper bound for X is Q1 in one and T1 in the other.

按照早先证明的模式，我们希望使用归纳假设来组合左侧和右侧子推导，并以单次使用 SA-ALL 结束，结论为 Γ ⊢ ∀X<:S1 . S2 <: ∀X<:T1 . T2。对于左侧子推导，没有问题；归纳假设给出了 Γ ⊢ T1 <: S1 的无传递性推导。然而，对于右侧子推导，归纳假设不适用，因为子推导中的上下文不同——在一个中 X 的上界是 Q1，在另一个中是 T1。

Fortunately, we know a way to make the contexts the same: the narrowing property from Chapter 26 (Lemma 26.4.5) tells us that a valid subtyping statement remains valid if we replace a bound in the context by one of its subtypes. So it would seem we can just narrow the subderivation of Γ, X:Q1 ⊢ S2 <: Q2 to Γ, X:T1 ⊢ S2 <: Q2, thereby enabling the induction hypothesis.

幸运的是，我们知道一种方法可以使上下文相同：第 26 章（引理 26.4.5）的缩小属性告诉我们，如果用上下文中的一个子类型替换一个边界，有效的子类型语句仍然有效。因此，我们似乎可以将子推导 Γ, X:Q1 ⊢ S2 <: Q2 缩小为 Γ, X:T1 ⊢ S2 <: Q2，从而启用归纳假设。

However, we need to be a little careful. Lemma 26.4.5 shows that we can take any derivation and construct a derivation with a narrowed conclusion, but it does not guarantee that the new derivation will be the same size as the old one. Indeed, if we examine the lemma's proof, it is clear that narrowing generally yields a bigger derivation, since it involves splicing in a copy of an arbitrarily large derivation at each place where the S-TVAR axiom is used to look up the variable being narrowed. Moreover, this splicing operation involves creating new instances of transitivity, which is precisely the rule that we are trying to show is admissible in the present system.

然而，我们需要小心。引理 26.4.5 表明我们可以取任何推导并构造一个具有缩小结论的推导，但它不保证新推导的大小与旧推导相同。确实，如果我们检查该引理的证明，很明显缩小通常会产生更大的推导，因为它涉及在每个使用 S-TVAR 公理来查找被缩小变量的地方，拼接一个任意大推导的副本。此外，这种拼接操作涉及创建新的传递性实例，这正是我们试图在当前系统中证明是可接受的规则。

The solution to these difficulties is to prove transitivity and narrowing together, using an induction hypothesis based on the size of the intermediate type Q in the transitivity property and the original bound Q in the narrowing property.

解决这些困难的方法是一起证明传递性和缩小，使用基于传递性属性中中间类型 Q 的大小和缩小属性中原始边界 Q 的归纳假设。

We preface this argument with an easy lemma recording the fact that permuting the order or adding fresh type variable bindings to the context does not invalidate any derivable subtyping statements.

我们以一个简单的引理作为这个论证的前言，记录了变换上下文顺序或添加新的类型变量绑定不会使任何可推导的子类型语句无效这一事实。

#### 28.4.1 LEMMA [PERMUTATION AND WEAKENING]:

### 28.4.1 引理 [置换与弱化]:

- 1. Suppose that Δ is a well-formed permutation of Γ (cf. 26.4.1). If Γ ⊢ S <: T, then Δ ⊢ S <: T.
- 2. If Γ ⊢ S <: T and dom(Δ) ∩ dom(Γ) = ∅, then Γ, Δ ⊢ S <: T.

- 1. 假设 Δ 是 Γ 的一个良构置换（参见 26.4.1）。如果 Γ ⊢ S <: T，则 Δ ⊢ S <: T。
- 2. 如果 Γ ⊢ S <: T 且 dom(Δ) ∩ dom(Γ) = ∅，则 Γ, Δ ⊢ S <: T。

Proof: Routine inductions. Part (1) is used in the SA-ALL case of part (2).

证明：常规归纳。部分 (1) 在部分 (2) 的 SA-ALL 情况中使用。

### 28.4.2 LEMMA [TRANSITIVITY AND NARROWING FOR FULL F<:]:

### 28.4.2 引理 [full F<: 的传递性与缩小]:

- 1. If Γ ⊢ S <: Q and Γ ⊢ Q <: T, then Γ ⊢ S <: T.
- 2. If Γ, X<:Q, Δ ⊢ M <: N and Γ ⊢ P <: Q then Γ, X<:P, Δ ⊢ M <: N.

- 1. 如果 Γ ⊢ S <: Q 且 Γ ⊢ Q <: T，则 Γ ⊢ S <: T。
- 2. 如果 Γ, X<:Q, Δ ⊢ M <: N 且 Γ ⊢ P <: Q，则 Γ, X<:P, Δ ⊢ M <: N。

Proof: The two parts are proved simultaneously, by induction on the size of Q. At each stage of the induction, the argument for part (2) assumes that part (1) has been established already for the Q in question; part (1) uses part (2) only for strictly smaller Qs.

证明：两部分同时证明，通过对 Q 的大小进行归纳。在归纳的每个阶段，部分 (2) 的论证假设已经为所讨论的 Q 建立了部分 (1)；部分 (1) 仅对严格更小的 Q 使用部分 (2)。

- 1. We proceed by an inner induction on the size of the first given derivation, with a case analysis on the final rules in both derivations. All but one of the

- 1. 我们通过对第一个给定推导的大小进行内部归纳，对两个推导的最终规则进行情况分析。除一个以外的



情况与引理 28.3.2 的证明类似；区别在于 SA-ALL 情况。

如果右侧推导是 SA-TOP 的实例，那么我们就完成了，因为由 SA-TOP 得 Γ ⊢ S <: Top。如果左侧推导是 SA-TOP 的实例，那么 Q = Top，并且，检查算法规则后，我们看到右侧推导也必须是 SA-TOP 的实例。如果任一推导是 SA-REFL-TVAR 的实例，那么我们同样完成了，因为另一推导正是所需的结果。

如果左侧推导以 SA-TRANS-TVAR 的实例结尾，那么我们有 S = Y，其中 Y<:U ∈ Γ 以及子推导 Γ ⊢ U <: Q。根据内层归纳假设，Γ ⊢ U <: T，并且，再次由 SA-TRANS-TVAR，Γ ⊢ Y <: T，如要求。

如果左侧推导以 SA-ARROW 或 SA-ALL 的实例结尾，那么，由于我们已经考虑了右侧推导以 SA-TOP 结尾的情况，它必须以与左侧相同的规则结尾。如果该规则是 SA-ARROW，那么我们有 S = S1 → S2，Q = Q1 → Q2，以及 T = T1 → T2，伴随子推导 Γ ⊢ Q1 <: S1、Γ ⊢ S2 <: Q2、Γ ⊢ T1 <: Q1 和 Γ ⊢ Q2 <: T2。我们两次应用外层归纳假设的第 (1) 部分（注意 Q1 和 Q2 均小于 Q）以得到 Γ ⊢ T1 <: S1 和 Γ ⊢ S2 <: T2，然后使用 SA-ARROW 得到 Γ ⊢ S1 → S2 <: T1 → T2。

在两个推导均以 SA-ALL 结尾的情况下，我们有 S = ∀X<:S1 . S2，Q = ∀X<:Q1 . Q2，以及 T = ∀X<:T1 . T2，伴随

| Γ ⊢ Q1 <: S1 | Γ, X<:Q1 ⊢ S2 <: Q2 |
| Γ ⊢ T1 <: Q1 | Γ, X<:T1 ⊢ Q2 <: T2 |

作为子推导。根据外层归纳假设的第 (1) 部分（Q1 小于 Q），我们可以合并两个关于上界的子推导以得到 Γ ⊢ T1 <: S1。对于函数体，我们需要多费些周折，因为两个上下文不完全一致。我们首先使用外层归纳假设的第 (2) 部分（再次注意 Q1 小于 Q）来缩窄推导 Γ, X<:Q1 ⊢ S2 <: Q2 中 X 的上界，得到 Γ, X<:T1 ⊢ S2 <: Q2。现在外层归纳假设的第 (1) 部分适用（Q2 小于 Q），得到 Γ, X<:T1 ⊢ S2 <: T2。最后，由 SA-ALL，Γ ⊢ ∀X<:S1 . S2 <: ∀X<:T1 . T2。

- 2. 我们再次对第一个给定推导的大小进行内层归纳，并对该推导的最终规则进行情况分析。大多数情况通过直接应用内层归纳假设即可处理。有趣的情况是 SA-TRANS-TVAR 且 M = X，我们有 Γ, X <: Q, Δ ⊢ Q <: N 作为子推导。将内层归纳假设应用于该子推导得到 Γ, X <: P, Δ ⊢ Q <: N。此外，将弱化（引理 28.4.1，第 2 部分）应用于第二个给定推导得到 Γ, X <: P, Δ ⊢ P <: Q。现在，根据外层归纳假设的第 (1) 部分（使用相同的 Q），我们有 Γ, X <: P, Δ ⊢ P <: N。规则 SA-TRANS-TVAR 得到 Γ, X <: P, Δ ⊢ X <: N，如要求。

### 28.4.3 练习 [****] :-)

存在量化子类型规则的另一个合理变体，它比内核 \( F_\epsilon \) 规则稍微灵活一些，但远不如全 \( F_\epsilon \) 规则灵活：

```
Γ ⊢ S₁ <: T₁   Γ ⊢ T₁ <: S₁   Γ, X <: T₁ ⊢ S₂ <: T₂
--------------------------------------------------- (S-ALL)
           Γ ⊢ ∀X <: S₁ . S₂ <: ∀X <: T₁ . T₂
```

该规则接近内核 \( F_\epsilon \) 变体，但它不要求两个量化器的上界在语法上相同，而只要求它们等价——互为子类型。内核规则与该规则之间的区别实际上仅在我们用某些构造（例如记录）丰富语言时才会出现，这些构造的子类型规则会产生非平凡的等价类。例如，在纯内核 \( F_\epsilon \) 中，带有记录时，类型 \(\forall X <: \{a:\text{Top}, b:\text{Top}\}. X\) 将不是 \(\forall X <: \{b:\text{Top}, a:\text{Top}\}. X\) 的子类型，而使用上述规则则会是。对于带有该规则的系统，子类型化是可判定的吗？

### 28.5 全 \( F_\epsilon \) 的不可判定性

我们在上一节中确立了全 \( F_\epsilon \) 的算法子类型规则是正确且完备的——也就是说，在这些规则下闭合的最小关系包含与原始声明规则下闭合的最小关系相同的陈述。这留下了一个问题：实现这些规则的算法是否在所有输入上终止。不幸的是——在发现这一点时，许多人感到相当惊讶——它并不终止。

#### 28.5.1 练习 [*]：如果全 \( F_\epsilon \) 的算法规则不定义一个始终终止的算法，那么显然内核 \( F_\epsilon \) 算法的终止证明无法迁移到全系统的规则上。它在哪里出了问题？

下面是 Ghelli (1995) 的一个例子，它会导致子类型算法发散。我们首先定义以下缩写：

```
\(\neg S \stackrel{\text{def}}{=} \forall X <: S . X\)
```

\(\neg\) 运算器的关键属性在于它允许交换子类型语句的左侧和右侧。

### 28.5.2 事实：\(\Gamma \vdash \neg S <: \neg T\) 当且仅当 \(\Gamma \vdash T <: S\)。

证明：练习 [** \(\neg\) -]。

现在，定义类型 T 如下：

```
\( T = \forall X<: \text{Top}. \neg (\forall Y<: X. \neg Y) \)。
```

如果我们自底向上使用算法子类型规则来尝试为以下语句构建子类型推导：

```
\( X_0 <: T \vdash X_0 <: \forall X_1<: X_0. \neg X_1 \)
```

我们最终会陷入越来越大的子目标的无限回溯中：

| 推导步骤 |
|---|
| \( X_0 <: T \vdash \text{Top} <: \forall X_1<: X_0. \neg X_1 \) |
| \( X_0 <: T \vdash \forall X_1<: X_0. \neg X_1 <: \neg (\forall X_2<: X_1. \neg X_2) \) |
| \( X_0 <: T, X_1 <: X_0 \vdash \neg (\forall X_2<: X_1. \neg X_2) \) |
| \( X_0 <: T, X_1 <: X_0 \vdash X_1 \) |
| \( X_0 <: T, X_1 <: X_0 \vdash X_0 \) |
| etc. |

当添加新变量时，为保持上下文的良构性所需的重命名步骤在此被默默执行，选择新名称以澄清回溯模式。关键技巧是“重新绑定”，例如发生在第二行和第三行之间，其中左侧对 X1 的约束从第 2 行的 Top 变为第 3 行的 X0。由于第 2 行的整个左侧本身就是 X0 的上界，这种重新绑定创建了一个循环模式，其中每次循环都必须遍历上下文中越来越长的变量链。（读者应当注意不要在这个例子背后寻找语义直觉；特别是，\(\neg T\) 仅在语法意义上是否定。）更糟糕的是，不仅这个特定算法在某些输入上无法终止，而且可以证明（Pierce, 1994）不存在一个对原始全 \( F_\epsilon \) 子类型关系既正确且完备又在所有输入上终止的算法。这一事实的证明对于本书来说太长了。然而，为了了解其大致情况，让我们再看一个例子。

### 28.5.3 定义：类型 T 中的正出现和负出现定义如下。T 本身是在 T 中的正出现。如果 T₁ → T₂ 是正出现（分别，负出现），那么 T₁ 是负出现（即正出现），T₂ 是正出现（负出现）。如果 ∀X:<:T1 . T2 是正出现（分别，负出现），那么 T1 是负出现（即正出现），T2 是正出现（负出现）。子类型语句 Γ ⊢ S <: T 中的正出现和负出现定义如下：类型 S 以及 Γ 中类型变量的上界是负出现。类型 T 是正出现。

“正”和“负”这两个词源自逻辑。根据命题与类型之间著名的 Curry-Howard 对应关系（§9.4），类型 S → T 对应于逻辑命题 S ⇒ T，根据逻辑蕴含的定义，它等价于 ¬S ∨ T。这里的子位置 S 显然处于“负”位置——即位于奇数个否定之中——并且仅当整个蕴含式位于偶数个否定之中时。注意，T 中的正出现对应于 ¬T 中的负出现。

### 28.5.4. 事实：如果 X 在 S 中仅正出现且在 T 中负出现，那么 X:<:U ⊢ S <: T 当且仅当 ⊢ [X → U]S <: [X → U]T。

证明：练习 [** * -]。

现在，令 T 为以下类型

```
T = ∀X0:<:Top. ∀X1:<:Top. ∀X2:<:Top.
¬(∀Y0:<:X0. ∀Y1:<:X1. ∀Y2:<:X2. ¬X0)
```

并考虑子类型语句

```
⊢ T <: ∀X0:<:T. ∀X1:<:P. ∀X2:<:Q.
¬(∀Y0:<:Top. ∀Y1:<:Top. ∀Y2:<:Top,
¬(∀Z0:<:Y0. ∀Z1:<:Y1. ∀Z2:<:Y2. U)).
```

我们可以将此语句视为简单计算机状态的描述。变量 X1 和 X2 是这台机器的“寄存器”。它们当前的内容是类型 P 和 Q。机器的“指令流”是第三行：第一条指令编码在变量 Z1 和 Z2 的上界（Y2 和 Y1——注意它们的顺序）中，未指定的类型 U 是程序中剩余的指令。类型 T、嵌套否定以及绑定变量 X0 和 Y0 在这里与上面更简单示例中的对应物起着大致相同的作用：它们允许我们“转动曲柄”并回到与原始目标形状相同的子目标。转动一次曲柄将对应于我们机器的一个周期。

在这个示例中，指令流前端的指令编码了命令“切换寄存器 1 和 2 的内容”。要了解这一点，



我们使用上面陈述的两个事实，按如下方式计算。（两个寄存器中的值 P 和 Q 已高亮显示，以便于跟踪。）

```
|- T
<< ∀X₀<:T. ∀X₁<:[P. ∀X₂<:[Q.
    ¬(∀Y₀<:Top. ∀Y₁<:Top. ∀Y₂<:Top.
    ¬(∀Z₀<:Y₀. ∀Z₁<:Y₂. ∀Z₂<:Y₁. U))
iff |- ¬(∀Y₀<:T. ∀Y₁<:[P. ∀Y₂<:[Q. ¬T)
<< ¬(∀Y₀<:Top. ∀Y₁<:Top. ∀Y₂<:Top.
    ¬(∀Z₀<:Y₀. ∀Z₁<:Y₂. ∀Z₂<:Y₁. U))    by Fact 28.5.4
iff |- (∀Y₀<:Top. ∀Y₁<:Top. ∀Y₂<:Top.
    ¬(∀Z₀<:Y₀. ∀Z₁<:Y₂. ∀Z₂<:Y₁. U))
<< (∀Y₀<:T. ∀Y₁<:[P. ∀Y₂<:[Q. ¬T)    by Fact 28.5.2
iff |- ¬(∀Z₀<:T. ∀Z₁<:[Q. ∀Z₂<:[P. U))
<< ¬T                                by Fact 28.5.4
iff |- T
<< (∀Z₀<:T. ∀Z₁<:[Q. ∀Z₂<:[P. U))    by Fact 28.5.2
```

请注意，在推导结束时，不仅值 P 和 Q 互换了位置，而且导致这种情况发生的指令在此过程中已被用完，U 被留在指令流的最前面，以便下一步“执行”。通过选择一个以与我们刚刚执行的指令相同方式开头的 U 值。

```
U = ¬(∀Y₀<:Top. ∀Y₁<:Top. ∀Y₂<:Top.
    ¬(∀Z₀<:Y₀. ∀Z₁<:Y₂. ∀Z₂<:Y₁. U'))
```

我们可以执行另一次交换，将寄存器恢复到原始状态，然后继续执行 U'。或者，我们可以为 U 选择其他值，从而导致不同类型的行为。例如，如果

```
U = ¬(∀Y₀<:Top. ∀Y₁<:Top. ∀Y₂<:Top.
    ¬(∀Z₀<:Y₀. ∀Z₁<:Y₁. ∀Z₂<:Y₂. Y₁))
```

那么，在机器的下一个周期中，寄存器 1 的当前值（即 Q）将出现在 U 的位置——实际上，这是通过寄存器 1 对由 Q 表示的指令流进行“间接分支”。条件结构和算术（后继、前驱和零测试）可以使用此技巧的推广来编码。

将所有这些结合起来，我们通过从双计数器机器（一种普通图灵机的简单变体，由有限控制和两个计数器组成，每个计数器保存一个自然数）归约到子类型语句，得出了不可判定性的证明。

### 28.5.5 定理 [PIERCE, 1994]

对于每个双计数器机器 $M$，都存在一个子类型语句 $S(M)$，使得 $S(M)$ 在完整的 $F_{<:}$ 中可推导，当且仅当 $M$ 的执行停止。

因此，如果我们能判定任意子类型语句是否可证，那么我们也能判定任意给定的双计数器机器是否最终会停止。由于双计数器机器的停机问题是不可判定的（cf. Hopcroft 和 Ullman, 1979），完整 $F_{<:}$ 的子类型问题也是不可判定的。

我们再次强调，完整子类型关系的不可判定性并不意味着在 §28.4 中开发的子类型半算法要么不可靠，要么不完整。如果根据声明式子类型规则，语句 $\Gamma \vdash S <: T$ 可证，那么该算法一定会终止并产生 $true$。如果根据声明式子类型规则，$\Gamma \vdash S <: T$ 不可证，那么该算法要么发散，要么产生 $false$。关键在于，给定的子类型语句可能以两种不同的方式无法从算法规则中推导出来：要么生成一个无限的子目标序列（意味着不存在以该结论为结尾的有限推导），要么导致明显的不一致，例如 Top $<:$ S→T。子类型算法可以检测其中一种情况，但不能检测另一种。

完整 $F_{<:}$ 的不可判定性是否意味着该系统在实践中毫无用处？实际上，普遍认为 $F_{<:}$ 的不可判定性不，*本身*，是一个非常严重的缺陷。一方面，已经证明（Ghelli, 1995），为了导致子类型检查器发散，我们必须向其提供一个具有三个非常特殊属性的目标，每个属性都很难想象程序员会无意中创建。此外，还有许多流行语言，其类型检查或类型重构问题原则上要么极其昂贵——如我们在 §22.7 中看到的 ML 和 Haskell——要么甚至不可判定，如 C++ 和 $\lambda$Prolog（Felty, Gunter, Hannan, Miller, Nadathur, 和 Scedrov, 1988）。事实上，经验表明，下一节中提到的缺乏连接和交汇（cf. Exercise 28.6.3）是完整 $F_{<:}$ 相比其不可判定性而言，一个显著更成问题的缺陷。

### 28.5.6 练习 [****]

- (1) 定义完整 $F_{<:}$ 的一个变体，没有 Top 类型，但对变量同时具有 X<:T 和 X 绑定（即，同时具有有界和无界量化）；此变体称为 *完全有界量化*。
- (2) 证明该系统的子类型关系是可判定的。
- (3) 这种限制是否为本节提出的基本问题提供了令人满意的解决方案？特别是，它是否适用于具有数字、记录、变体等附加特性的语言？

![](img/98337557cb307c5c7d8819675d41a501_455_0.png)

图 28-5: 内核 F<: 的连接和交汇算法

### 28.6 连接和交汇

我们在 §16.3 中看到，带子类型的语言的一个理想属性是每对类型 S 和 T 都存在一个连接——即一个类型 J，它是 S 和 T 的所有公共超类型中最小的。在本节中，我们通过给出计算它们的算法，表明内核 F<: 的子类型关系确实对每对 S 和 T 都有一个连接，以及对每对至少具有一个共同子类型的 S 和 T 都有一个交汇。（另一方面，这两个属性对于完整 F<: 都不成立；参见练习 28.6.3。）

我们写 Γ ⊢ S ∨ T = J 表示“J 是上下文 Γ 中 S 和 T 的连接”，并写 Γ ⊢ S ∧ T = M 表示“M 是 Γ 中 S 和 T 的交汇”。计算这些关系的算法在图 28-5 中同时定义。请注意，每个定义中的某些情况有重叠；为了将定义读作确定性算法，我们规定总是选择第一个适用的子句。

很容易检查 ∨ 和 ∧ 是全函数，意思是 ∨ 总是返回一个类型，而 ∧ 要么返回一个类型，要么失败。我们只需注意，S 和 T 相对于 Γ 的总权重（cf. 定义 28.3.4）在递归调用中总是减小。

现在让我们验证这些定义是否确实计算了连接和交汇。论证分为两部分：命题 28.6.1 表明计算出的连接是 S 和 T 的上界，而交汇（当存在时）是下界；命题 28.6.2 然后表明计算出的连接小于 S 和 T 的每个公共上界，并且交汇大于每个公共下界（并且只要 S 和 T 有一个公共下界，它就存在）。

#### 28.6.1 命题

- 1. 如果 \(\Gamma \vdash S \lor T = J\)，那么 \(\Gamma \vdash S \ll J\) 和 \(\Gamma \vdash T \ll J$。
- 2. 如果 \(\Gamma \vdash S \land T = M$，那么 \(\Gamma \vdash M \ll S$ 和 \(\Gamma \vdash M \ll T$。

证明：通过对 \(\Gamma \vdash S \lor T = J$ 或 \(\Gamma \vdash S \land T = M$ 的推导大小进行简单归纳（即计算 J 或 M 所需的递归调用次数）。

### 28.6.2 命题

- 1. 如果 \(\Gamma \vdash S \ll V$ 和 \(\Gamma \vdash T \ll V$，那么对于某个 J，\(\Gamma \vdash S \lor T = J$ 且 \(\Gamma \vdash J \ll V$。
- 2. 如果 \(\Gamma \vdash L \ll S$ 和 \(\Gamma \vdash L \ll T$，那么对于某个 M，\(\Gamma \vdash S \land T = M$ 且 \(\Gamma \vdash L \ll M$。

证明：最简单的方法是通过对部分 1 的 \(\Gamma \vdash S \ll V$ 和 \(\Gamma \vdash T \ll V$ 的算法推导总大小以及部分 2 的 \(\Gamma \vdash L \ll S$ 和 \(\Gamma \vdash L \ll T$ 的算法推导总大小进行同时归纳来证明这两部分。（定理 28.3.3 保证给定推导的这些算法对照物总是存在。）

- 1. 如果两个推导中的任何一个是 SA-TOP 的实例，那么 V = Top，所需的结果 \(\Gamma \vdash J \ll V$ 立即成立。

如果 \(\Gamma \vdash T \ll V$ 的推导是 SA-REFL-TVAR 的实例，那么 \(\Gamma \vdash V$。但第一个给定的推导告诉我们 \(\Gamma \vdash S \ll V \ll T$，因此连接定义中的第一个子句适用，给出 \(\Gamma \vdash S \lor V = T$，满足要求。同样，如果 \(\Gamma \vdash S \ll V$ 的推导是 SA-REFL-TVAR 的实例，那么 S = V。但第二个给定的推导告诉我们 \(\Gamma \vdash T \ll V = S$，因此连接定义中的第二个子句适用，给出 \(\Gamma \vdash S \lor T = S$，同样满足要求。

如果 \(\Gamma \vdash S \ll V$ 的推导以 SA-TRANS-TVAR 的实例结束，那么我们有 S = X，其中 X:U \(\in \Gamma\) 以及一个子推导 \(\Gamma \vdash U \lor V = J$。连接定义中的第三个子句给出 \(\Gamma \vdash S \lor V = J$，归纳假设得出 \(\Gamma \vdash J \ll V$。同样，如果 \(\Gamma \vdash T \ll V$ 的推导以 SA-TRANS-TVAR 结束。





现在很容易从算法子类型规则的形式中看出，剩下的唯一可能性是给定的两个推导都以 SA-ARROW 或 SA-ALL 结尾。

如果两者都以 SA-ARROW 结尾，则有 S = S₁→S₂，T = T₁→T₂，且 V = V₁→V₂，满足 Γ ⊢ V₁ <: S₁、Γ ⊢ S₂ <: V₂、Γ ⊢ V₁ <: T₁ 和 Γ ⊢ T₂ <: V₂。根据归纳假设的第 (2) 部分，Γ ⊢ S₁ = T₁ = M₁，其中存在某个 M₁ 使得 Γ ⊢ V₁ <: M₁；根据第 (1) 部分，Γ ⊢ S₂ ∨ T₂ = J₂，其中存在某个 J₂ 使得 Γ ⊢ J₂ <: V₂。连接定义中的第五条款给出 Γ ⊢ S₁→S₂ ∨ T₁→T₂ = M₁→J₂，我们通过 S-ARROW 得到 Γ ⊢ M₁→J₂ <: V₁→V₂。

最后，如果给定的两个推导都以 SA-ALL 结尾，则有 S = ∀X<:U₁.S₂，T = ∀X<:U₁.T₂，且 V = ∀X<:U₁.V₂，满足 Γ, X<:U₁ ⊢ S₂ <: V₂ 和 Γ, X<:U₁ ⊢ T₂ <: V₂。根据归纳假设的第 (1) 部分，Γ, X<:U₁ ⊢ S₂ ∨ T₂ = J₂，且 Γ, X<:U₁ ⊢ J₂ <: V₂。连接定义中的第六条款给出 J = ∀X<:U₁.J₂，我们通过 S-ALL 得到 Γ ⊢ ∀X<:U₁.J₂ <: ∀X<:U₁.V₂。

- 2. 如果 Γ ⊢ L <: T 的推导以 SA-TOP 结尾，则 T 为 Top，因此 Γ ⊢ S <: T，并且根据 meet 定义的第一条款，Γ ⊢ S ∧ T = S。但是，从另一个给定的推导我们知道 Γ ⊢ L <: S，因此我们完成了。同样，如果 Γ ⊢ L <: S 的推导以 SA-TOP 结尾。

如果 Γ ⊢ L <: S 的推导以 SA-REFL-TVAR 结尾，则 L = S，另一个给定的推导告诉我们 Γ ⊢ L = S <: T，根据 meet 的定义得出 Γ ⊢ S ∧ T = S，我们完成了。同样，如果 Γ ⊢ L <: T 的推导以 SA-REFL-TVAR 结尾。

剩下的唯一可能性是给定的两个推导都以 SA-TRANS-TVAR、SA-ARROW 或 SA-ALL 结尾。

如果两个推导都以 SA-TRANS-TVAR 结尾，则有 L = X，其中 Γ 中包含 X<:U，以及两个子推导 Γ ⊢ U <: S 和 Γ ⊢ U <: T。根据归纳假设的第 (2) 部分，Γ ⊢ U <: M，由此通过 S-TVAR 和传递性得到 Γ ⊢ L <: M。

如果两个推导都以 SA-ARROW 结尾，则有 S = S₁→S₂，T = T₁→T₂，且 L = L₁→L₂，满足 Γ ⊢ S₁ <: L₁、Γ ⊢ L₂ <: S₂、Γ ⊢ T₁ <: L₁ 和 Γ ⊢ L₂ <: T₂。根据归纳假设的第 (1) 部分，Γ ⊢ S₁ ∨ T₁ = J₁，其中存在某个 J₁ 使得 Γ ⊢ J₁ <: L₁；根据第 (2) 部分，Γ ⊢ S₂ ∧ T₂ = M₂，其中存在某个 M₂ 使得 Γ ⊢ L₂ <: M₂。meet 的定义告诉我们 Γ ⊢ S₁→S₂ ∧ T₁→T₂ = J₁→M₂，我们通过 S-ARROW 得到 Γ ⊢ L₁→L₂ <: J₁→M₂。

两个推导都以 SA-ALL 结尾的情况类似。

### 28.6.3 练习 [RECOMMENDED, ****]: 考虑一对类型（源自 Ghelli, 1990）S = ∀X<:Y.-Y.Z.-Z 和 T = ∀X<:Y.-Y.Z.-Y.-Z' 以及上下文 Γ = Y<:Top, Z<:Top, Y'<:Y, Z<:Z。（1）在全 Fc<: 中，在 Γ 下有多少类型既是 S 又是 T 的子类型？（2）证明，在全 Fc<: 中，类型 S 和 T 在 Γ 下没有 meet。（3）找出一对在全 Fc<: 中在 Γ 下没有 join 的类型。

### 28.7 有界存在类型

要将内核 Fc<: 类型检查算法扩展到具有存在类型的语言，我们必须处理一个额外的微妙之处。回顾存在类型的声明性消除规则：

```
Γ ⊢ t₁ : {∃X<:T₁₁. T₁₂}   Γ, X<:T₁₁, x:T₁₂ ⊢ t₂ : T₂
------------------------------------------------------- (T-UNPACK)
Γ ⊢ let {X, x} = t₁ in t₂ : T₂
```

在 §24-1 中我们曾指出，类型变量 X 出现在第二个前提中计算 t₂ 类型的上下文中，但不出现在规则结论的上下文中。这意味着类型 T₂ 不得包含自由的 X，因为结论中任何自由出现的 X 都将超出作用域。这一点在 §25.5 中进行了更详细的讨论，我们观察到，当以无名称的 deBruijn 格式表示类型时，从前提到结论的上下文变化对应于 T₂ 中变量索引的负偏移；如果 T₂ 恰好包含自由的 X，则此偏移将失败。

这一观察对具有存在类型的语言的最小类型算法有何影响？特别是，对于类似 t = let {X, x} = p in x 的表达式，我们应该如何处理，其中 p 具有类型 {∃X, Nat.-X}？体 x 最自然的类型是 Nat.-X，它提到了绑定变量 X。然而，根据声明性类型关系（带子类型规则），x 还具有类型 Nat.-Top 和 Top。由于这两者都不提及 X，整个项 t 可以在声明性系统中合法地被赋予类型 Nat.-Top 和 Top。更一般地，我们总是可以自由地将解包表达式的体提升到任何不涉及绑定变量类型 X 的类型，然后应用 T-UNPACK。因此，如果我们希望最小类型算法是完备的，它在遇到解包表达式且体的最小类型 T₂ 包含绑定变量 X 的自由出现时，不应简单地失败。相反，它应该尝试将 T₂ 提升到某个不提及 X 的超类型。使此方法奏效的关键观察是：给定类型的 X-free 超类型集合总是有一个最小元素，如下面的练习所示（其解法归功于 Ghelli 和 Pierce, 1998）。

#### 28.7.1 练习 [**]: 给出一个算法，用于在内核 F<:（带有界存在类型）中计算给定类型 T 相对于上下文 Γ 的最小 X-free 超类型，记作 RxΓ(T)。

存在类型消除的算法类型规则现在可以写成如下形式：

```
Γ ⊢ t₁ : T₁   Γ ⊢ T₁ ⇑ ∃X<:T₁₁.T₁₂
Γ, X<:T₁₁, x:T₁₂ ⊢ t₂ : T₂   Rₓ(F<:, ∃X<:T₁₁.x:T₁₂.(T₂)) = T'₂
----------------------------------------------------------- (TA-UNPACK)
Γ ⊢ let X = t₁; x = t₂ in t₂ : T
```

对于带有界存在类型的全 F<:，情况更为棘手，这也是预料之中的。Ghelli 和 Pierce (1998) 给出了一个类型 T、一个上下文 Γ 和一个变量 X 的示例，使得 Γ 下 T 的 X-free 超类型集合没有最小元素。这立即表明该系统的类型关系缺乏最小类型。

### 28.7.2 练习 [**]: 证明，仅带有界存在类型（没有通用类型）的全 F<: 变体的子类型关系也是不可判定的。

### 28.8 有界量化与底类型

添加最小 Bot 类型（§15.4）在一定程度上使 F<: 的元理论特性变得复杂。原因在于，在形式为 ∀X<:Bot.T 的类型中，变量 X 在 T 内部实际上是 Bot 的同义词，因为根据假设 X 是 Bot 的子类型，而根据规则 S-Bot，Bot 是 X 的子类型。这反过来意味着，诸如 ∀X<:Bot.X→X 和 ∀X<:Bot.Bot→Bot 这样的类型对在子类型关系中是等价的，尽管它们在语法上不相同。此外，如果环境上下文包含假设 X<:Bot 和 Y<:Bot，那么类型 X→Y 和 Y→X 是等价的，尽管它们都没有明确提及 Bot。尽管存在这些困难，内核 F<: 的基本特性在存在 Bot 时仍然可以建立。详情见 Pierce (1997a)。

## 第 VI 部分

## 高阶系统

## 29 类型算子与种类

在前面的章节中，我们经常使用诸如下面的缩写：

```
CBool = ∀X. X → X → X;
```

和

```
Pair Y Z = ∀X. (Y→Z→X) → X;
```

为了使示例更易读，例如写 λx:Pair Nat Bool . x，而不是更繁琐的 λx:∀X.(Nat→Bool→X)→X. x。

CBool 是一个简单的缩写；当我们在示例中看到它时，只需将其替换为其定义的右侧即可。另一方面，Pair 是一个参数化缩写；当我们遇到 Pair S T 时，必须在其定义中用实际类型 S 和 T 替换参数 Y 和 Z。换句话说，像 Pair 这样的缩写为我们在类型表达式层面定义函数提供了一种非正式的记法。

我们还使用过涉及类型构造器/类型算子 Array 和 Ref 的类型级表达式，如 Array T 和 Ref T。尽管这些类型构造器是内置于语言中，而不是由程序员定义的，但它们也是类型层面的一种函数形式。例如，我们可以将 Ref 视为一个函数，对于每种类型 T，它产生包含 T 元素的引用单元类型。

在本章和接下来的两章中，我们的任务是更正式地处理这些类型级函数，统称为类型算子。在本章中，我们介绍了类型层面的抽象和应用的基本机制，以及何时应将两个类型表达式视为等价的精确定义，以及一种称为种类（kinding）的良形成关系，以防止我们编写无意义的类型表达式。第 30 章将进一步

本章引入的系统是带有类型算子的纯简单类型 lambda 演算，λω（图 29-1）。示例还使用数字和布尔值（8-2）以及通用类型（23-1）。相关的 OCaml 实现是 Fullomega。





进一步，将类型算子视为*第一类公民*——即，可以作为参数传递给函数的实体；该章介绍了著名的 System F\(_\omega\)，将 System F（第 23 章）中对类型的量化推广到对类型算子的高阶量化。第 31 章考虑了类型算子、高阶量化和子类型的组合。

### 29.1 直觉

要研究类型层面的函数，我们首先需要一些抽象和应用的记号。标准做法是对这些使用与术语层面的抽象和应用相同的记号，用 \(\lambda\) 表示抽象，用并置表示应用。\(^1\) 例如，我们写 \(\lambda X. \{a:X, b:X\}\) 表示这样一个函数：给定类型 \(Y\)，它产生记录类型 \(\{a:T, b:T\}\)。将此函数应用于参数 Bool 写作 \(\lambda X. \{a:X, b:X\}\) Bool。

与普通函数一样，多参数类型函数可以通过*柯里化*从单参数函数构建。例如，类型表达式 \(\Lambda Y. \Lambda Z. \forall X. (Y \to Z \to X) \to X\) 表示一个双参数函数——或者严格地说，是一个单参数函数，当应用于类型 \(S\) 时，它产生另一个单参数函数，该函数在应用于类型 \(T\) 时，产生类型 \(\forall X. (S \to T) \to X\)。

我们将继续对长类型表达式（包括类型算子）使用非正式缩写。例如，在本章余下部分，我们将假设有如下缩写

Pair = \(\lambda Y. \lambda Z. \forall X. (Y \to Z \to X) \to X\)；

当我们在示例中写 Pair S T 时，我们真正的意思是

(\(\Lambda Y. \Lambda Z. \forall X. (Y \to Z \to X) \to X\)) S T。

换句话说，我们正在用更基本的非正式约定来取代迄今为止使用的参数化缩写非正式约定，即每当看到简单缩写时就将其展开为右侧，再加上类型算子定义和实例化的正式机制。定义和展开缩写的操作也可以正式处理——即，我们可以将它们作为对象语言中的操作，而不是元语言中的约定——但我们在这里不会这样做。有兴趣的读者请参阅关于带有定义或单子类型的类型系统的文献；参见 Severi and Poll (1994)、Stone and Harper (2000)、Crary (2000) 以及其中引用的其他著作。

1. 这种记号简洁性的一个缺点是，不同种类表达式的术语可能会变得有些混淆。特别是，短语“类型抽象”现在可能指期望类型作为其参数的抽象（即像 \(\lambda X. t\) 这样的项），也可能同样指类型层面的抽象（即像 \(\Lambda X. \{a:X\}\) 这样的类型表达式）。在两者都可能的上下文中，人们倾向于用“多态函数”表示第一种含义，用“类型层抽象”或“算子抽象”表示第二种含义。

在类型层面引入抽象和应用，使我们有可能以不同的方式编写相同的类型。例如，如果 Id 是类型算子 ΛX.X 的缩写，那么表达式

```
Nat -> Bool   Nat -> Id Bool   Id Nat -> Id Bool
Id Nat -> Bool   Id Nat -> Bool()   Id (Id (Id Nat -> Bool()))
```

都是同一种箭头类型的名称。为了使这一直觉精确，我们在类型上引入一个_定义等价_关系，写作 S ≡ T。该关系定义中最重要的子句

```
(AX::K11. T12) T2 = [X -> T2]T12 (Q-APPABS)
```

告诉我们，对参数应用的类型层抽象等同于将参数替换为形式参数后的抽象体。我们在类型检查中利用定义等价，通过一条新规则

```
Γ ⊢ t : S   S ≡ T
---------------- (T-Eq)
Γ ⊢ t : T
```

精确地捕捉了这一直觉：如果两个类型等价，那么一个类型的所有成员都是另一个类型的成员。

抽象和应用机制给我们的另一种新可能性是能够编写无意义的类型表达式。例如，将一个适当类型应用于另一个类型，如类型表达式 (Bool Nat)，其意义不大于在项层面将 true 应用于 6。为了防止这种荒谬，我们引入一个_种类_系统，根据类型表达式的参数个数对其进行分类，就像箭头类型告诉我们项的参数个数一样。

种类由单个原子种类构建，写作 * 并读作 "type"，以及单个构造符 ->。它们包括，例如：

- *       适当类型的种类（如 Bool 和 Bool->Bool）
- * -> *   类型算子的种类（即从适当类型到适当类型的函数）
- * -> * -> *   从适当类型到类型算子的函数的种类（即双参数算子）
- (* -> *) -> *   从类型算子到适当类型的函数的种类

因此，种类是“类型的类型”。本质上，种类系统是简单类型lambda演算的副本，“上升一层”。

在以下内容中，我们使用 type 一词表示任何类型层面的表达式——即，既包括普通类型（如 Nat→Nat 和 ∀X.X→X），也包括类型算子（如 A.X）。当我们想要关注普通类型（即实际用于对术语进行分类的那类类型表达式）时，我们称它们为适当类型。

具有 (* -> *) -> * 等种类的类型表达式称为高阶类型算子。与术语层面的高阶函数不同，后者通常非常有用，高阶类型算子有些晦涩。我们将在第 32 章中看到使用它们的一类示例。

为了简化检查类型表达式的良种性问题，我们为每个类型层抽象的绑定变量标注一个种类。例如，Pair 算子的正式形式为：

```
Pair = \A:*. \B:*. \X:*. (A -> B -> X) -> X;
```

（注意双冒号。）但是，由于这些标注几乎全是 *，我们将继续将 \A X.T 作为 \A X:*. T 的缩写。

几幅图可能有助于澄清。我们语言的表达式现在分为三个独立的类别：术语、类型和种类。术语层包含基本数据值（整数、浮点数）、复合数据值（记录等）、值层抽象、应用、类型抽象和类型应用。

![](img/98337557cb307c5c7d8819675d41a501_465_0.png)

类型层包含两种表达式。首先，有适当类型，如 Nat、Nat→Nat、Pair Nat Bool 和 ∀X.X→X，它们由术语居住。（当然，并非所有术语都有类型；例如 (\x:Nat.x) true 没有。）

![](img/98337557cb307c5c7d8819675d41a501_465_1.png)

然后还有类型算子，如 Pair 和 \(\lambda X.X \to X\)，它们本身*不*对术语进行分类（询问“哪些术语具有类型 \(\lambda X.X \to X\)？”是没有意义的），但可以将它们应用于类型参数，以形成对术语进行分类的适当类型，如 \((\lambda X.X \to X)\text{Nat}\)。

![](img/98337557cb307c5c7d8819675d41a501_466_0.png)

请注意，适当类型——即种类为 * 的类型表达式——可能包含更高种类的类型算子作为子短语，如 \((\lambda X.X \to X)\text{Nat}\) 或 Pair Nat Bool，就像属于 Nat 等基础类型的术语表达式可能包含 lambda 抽象作为子表达式一样，如 \((\lambda x:\text{Nat}.x)\ 5\)。最后，我们有种类层。最简单的种类是 *，它将所有适当类型作为成员。

![](img/98337557cb307c5c7d8819675d41a501_466_1.png)

像 \(\lambda X.X \to X\) 和 Pair 这样的类型算子属于 * -> * 和 * -> * -> * 等箭头种类。格式不正确的类型层表达式，如 Pair Pair，不属于任何种类。

![](img/98337557cb307c5c7d8819675d41a501_467_0.png)

#### 29.1.1 练习 [*]: 类型层表达式 ∀X.X→X 和 ∀X.X→X 之间的含义有什么区别？

### 29.1.2 练习 [*]: 为什么像 Nat→Nat 这样的箭头类型没有像 * -> * 这样的箭头种类？

此时一个自然的问题是“为什么要在三个表达式层级上停止？”我们难道不能继续引入从种类到种类的函数、种类层面的应用等，再添加一个第四层级来根据功能性对种类表达式进行分类，并无限延续下去吗？纯类型系统社区已经研究过此类系统（Terlouw, 1989; Berardi, 1988; Barendregt, 1991, 1992; Jutting, McKinna, and Pollack, 1994; McKinna and Pollack, 1993; Pollack, 1994）。然而，对于编程语言来说，三个层级已被证明是足够的。

诚然，虽然类型算子以某种形式存在于几乎所有静态类型编程语言中，但语言设计师向程序员提供当前表述的全部功能的情况相对较少。有些语言（例如，Java）仅提供少数内置类型算子，如 Array，没有定义新算子的设施。其他语言将类型算子与其他语言特性捆绑在一起；例如，在 ML 中，类型算子作为 datatype 机制的一部分提供；我们可以定义参数化数据类型，如^2

2. 为了示例起见，我们忽略了 ML 关于标识符大小写的约定。在 OCaml 中，此定义实际上应写作

```
type 'a tyop = Typtag of ('a -> 'a);
```



```
type 'a Tyop = tyoptag of ('a -> 'a);
```

我们可以将其写为

```
Tyop = \X. <tyoptag:X->X>;
```

换句话说，在 ML 中我们可以定义参数化变体，但不能定义任意参数化类型。这种限制的好处在于，无论类型运算符 Tyop 出现在程序的类型层级的任何地方，相应的标记 tyoptag 都会出现在项层级——也就是说，每当类型检查器需要使用其定义等价关系将类型 Tyop Nat 替换为其归约形式 Nat—Nat 时，程序中都会通过 tyoptag 的显式出现进行标记。这大大简化了类型检查算法。³

种类上的 ⇒ 构造子是我们在此处有空间讨论的唯一一个，但已有许多其他构造子被研究过；事实上，用于检查和跟踪类型表达式各种属性的种类系统范围，可与用于分析项属性的类型系统范围相媲美。有记录种类（其元素是类型的记录——不要与记录的类型混淆）；它们提供了一种定义互递归类型系统的自然方式；行种类（描述“字段行”）可用于在具有行变量多态性的系统中组装记录类型——参见第 337 页，幂种类或幂类型（提供子类型化的另一种表述——参见 Cardelli, 1988a），单子种类（与定义相关——参见第 441 页——以及与具有共享的模块系统相关——参见第 465 页），依赖种类（§30.5 中讨论的依赖类型的“上一层”类比），以及更多。

### 29.2 定义

图 29-1 给出了带类型运算符的核心 lambda 演算的完整定义。在项层级，该演算仅包括简单类型 lambda 演算的变量、抽象和应用（正因如此，它被称为带类型运算符的简单类型 lambda 演算）。类型层级包括通常的箭头类型和类型变量，以及运算符抽象和应用。像 ∀X.T 这样的量化类型未包含在此系统中；我们将在第 30 章详细讨论它们。

3. 这种限制与 ML 对递归类型的处理类似，已在 §20.1 中讨论。将递归类型封装到数据类型定义中，既为程序员提供了等递归类型的便利，又为类型检查器提供了同构递归类型的简单性，方法是将 fold/unfold 标注隐藏在与变体类型相关的标记和情况分析操作中。

**语法**
t ::=
x 变量
\(\lambda\)X:T. t 抽象
t t 应用
v ::=
\(\lambda\)X:T. t 抽象值
T ::=
X 类型变量
\(\lambda\)X:K. T 运算符抽象
T T 运算符应用
T -> T 函数类型
\(\Gamma\) ::= 
\(\varnothing\) 空上下文
\(\Gamma\), x:T 项变量绑定
\(\Gamma\), X::K 类型变量绑定
K ::=
* 正类型的种类
K => K 运算符的种类

**种类**
\(\Gamma \vdash T\) :: K
X::K \in \(\Gamma\)
---------------- (K-TVAR)
\(\Gamma \vdash X\) :: K

\(\Gamma\), X::K1 \vdash T2 :: K2
-------------------------------- (K-ABS)
\(\Gamma \vdash \lambda\) X:K1. T2 :: K1 => K2

\(\Gamma \vdash T1\) :: K11 => K12   \(\Gamma \vdash T2\) :: K11
------------------------------------------------ (K-APP)
\(\Gamma \vdash T1 T2\) :: K12

\(\Gamma \vdash T1\) :: *   \(\Gamma \vdash T2\) :: *
------------------------------------------ (K-ARROW)
\(\Gamma \vdash T1 -> T2\) :: *

**求值**
t -> t'
t1 -> t1'
---------------- (E-APP1)
t1 t2 -> t1' t2

t2 -> t2'
---------------- (E-APP2)
v1 t2 -> v1 t2'

(\(\lambda\)X:T11. t12) v2 -> [X -> v2]t12 (E-APPABS)

**类型等价**
S = T
T = T
------- (Q-REFL)

T = S
------- (Q-SYMM)
S = T

S = U   U = T
---------------- (Q-TRANS)
S = T

S1 = T1   S2 = T2
------------------- (Q-ARROW)
S1 -> S2 = T1 -> T2

S2 = T2
------------------- (Q-ABS)
\(\lambda\)X:K1. S2 = \(\lambda\)X:K1. T2

S1 = T1   S2 = T2
------------------- (Q-APP)
S1 S2 = T1 T2

(\(\lambda\)X::K11. T12) T2 = [X -> T2]T12 (Q-APPABS)

图 29-1：类型运算符和种类（\(\lambda_\omega\)）

| 类型 | \(\Gamma \vdash \mathsf{t} : \mathsf{T}\) |
|---|---|
| \(\mathsf{x}:\mathsf{T} \in \Gamma\) | \(\Gamma \vdash \mathsf{t}_1 : \mathsf{T}_{11} \to \mathsf{T}_{12} \quad \Gamma \vdash \mathsf{t}_2 : \mathsf{T}_{11}\) |
| (T-VAR) | (T-APP) |
| \(\Gamma \vdash \mathsf{x} : \mathsf{T}\) | \(\Gamma \vdash \mathsf{t}_1 \mathsf{t}_2 : \mathsf{T}_{12}\) |
| \(\Gamma \vdash \mathsf{T}_1 :: * \quad \Gamma, \mathsf{x}:\mathsf{T}_1 \vdash \mathsf{t}_2 : \mathsf{T}_2\) | \(\Gamma \vdash \mathsf{t} : \mathsf{S} \quad \mathsf{S} \equiv \mathsf{T} \quad \Gamma \vdash \mathsf{T} :: *\) |
| (T-ABS) | (T-EQ) |
| \(\Gamma \vdash \lambda \mathsf{x}:\mathsf{T}_1.\mathsf{t}_2 : \mathsf{T}_1 \to \mathsf{T}_2\) | \(\Gamma \vdash \mathsf{t} : \mathsf{T}\) |

图 29-1：类型运算符和种类（续）

该系统的表述以三种方式扩展了简单类型 lambda 演算的框架。首先，我们添加了一组_种类_规则，用于指定如何组合类型表达式以产生新的类型表达式。我们写 \(\Gamma \vdash \mathsf{T} :: \mathsf{K}\) 表示“在上下文 \(\Gamma\) 中，类型 T 具有种类 K”。请注意这些种类规则与原始简单类型 lambda 演算的类型规则（图 9-1）之间的相似性。

其次，每当类型 T 出现在项中（如 \(\lambda \mathsf{x}:\mathsf{T}. \mathsf{t}\)），我们都必须检查 T 是否格式良好。这涉及向旧的 T-Abs 规则添加一个新前提，以检查 \(\Gamma \vdash \mathsf{T} :: *\)。请注意，T 必须恰好具有种类 *—即，它必须是正类型—因为它被用来描述项变量 x 可能取值的范围。类型规则保持如下不变量：每当我们能推导出语句 \(\Gamma \vdash \mathsf{t} : \mathsf{T}\) 时，语句 \(\Gamma \vdash \mathsf{T} :: *\) 也可推导（只要上下文中出现的所有类型都有良好的种类）。此点将在 §30-3 中更详细地讨论。

第三，我们为类型之间的_定义等价_关系添加了一组规则。我们写 \(\mathsf{S} \equiv \mathsf{T}\) 表示“类型 S 和 T 是定义等价的”。该关系与项层级的归约关系非常相似。定义等价对类型的影响由新的 T-Eq 规则捕获。种类前提（在前一节讨论该规则时被省略）维持了上述不变量，即“可类型化的项总是具有可种类的类型”。请注意该规则与具有子类型化的系统中的子sumption 规则（T-Sub）的相似性。

该系统的基本元理论性质需要一些工作来发展，因为类型等价关系为赋予项的类型的“形状”引入了显著的灵活性。我们将此理论的发展推迟到第 30 章。

## 30 高阶多态

在看到第 29 章如何向 $\lambda_\omega$ 添加类型运算符后，自然而然的下一步是将它们与本书中研究的其他类型特性混合。在本章中，我们将类型运算符与 System F 的多态性相结合，产生一个名为 $\text{F}_\omega$ 的著名系统（Girard, 1972）。第 31 章通过子类型化丰富了该系统，形成 System $\text{F}_\omega^\le$，这是我们在第 32 章中对纯函数式对象进行最终案例研究的背景。

$\text{F}_\omega$ 的定义是从 $\lambda_\omega$ 和 System F 中提取特性的直接组合。然而，证明该系统的基本性质（特别是保存性和进展性）比我们见过的大多数系统需要更艰苦的工作，因为我们必须处理类型检查现在需要在类型层级进行求值这一事实。这些证明将是本章的主要工作。

### 30.1 定义

System $\text{F}_\omega$ 由第 23 章的 System F 和第 29 章的 $\lambda_\omega$ 组合而成，在绑定类型变量的地方（即，在类型抽象和量化符中）添加种类标注（X::K）。仅包含全称量化符（不包含存在量化符）的系统的正式定义给出于图 30-1。我们完整列出规则，尽管与早期系统的差异较小，以便在 §30.3 的证明中轻松参考。

我们将 $\forall X::*. *$ 缩写为 $\forall X.T$，将 $\{\exists X::*, T\}$ 缩写为 $\{\exists X.T\}$，以便 System F 的项可以直接读作 $\text{F}_\omega$ 的项。

同样，通过将第 24 章中存在类型的原始表述中的绑定从 X 推广到 X::K，我们得到了存在类型的高阶变体。图 30-2 总结了此扩展。

本章中的示例是带有记录、布尔值和存在类型（§0-2）的 $\text{F}_\omega$ 项（图 30-1）。相关的 OCaml 实现是 fulomega。未提供 §30.5 中提到的依赖类型的实现。





语法
 t ::= x 变量
 \lambda x:T. t 抽象
 t t 应用
 \lambda X[K]. t 类型抽象
 t [T] 类型应用

 v ::= \lambda x:T. t 抽象值
 \lambda X[K]. t 类型抽象值

 T ::= X 类型变量
 T -> T 函数类型
 \forall X[K]. T 通用类型
 \lambda X:K. T 算子抽象
 T T 算子应用

 \Gamma ::= \emptyset 空上下文
 \Gamma, x:T 项变量绑定
 \Gamma, X:K 类型变量绑定

 K ::= * 适当类型的种类
 K => K 算子的种类

 规约
 t_1 -> t_1'
 t_1 t_2 -> t_1' t_2 (E-APP1)
 t_2 -> t_2'
 v_1 t_2 -> v_1 t_2' (E-APP2)
 (\lambda X:T_1. t_{12}) v_2 -> [X -> v_2]t_{12} (E-APPABS)
 t_1 -> t_1'
 t_1 [T_2] -> t_1' [T_2] (E-TAPP)
 (\lambda X[K_1]. t_{12}) [T_2] -> [X -> T_2]t_{12} (E-TAPPTABS)

 种类判定
 X :: K \in \Gamma
 \Gamma |- X :: K (K-TVAR)
 \Gamma |- X :: K
 ...
 (K-ABS)
 ...
 (K-APP)
 ...
 (K-ARROW)
 ...
 (K-ALL)
 续...

图 30-1: 高阶多态 lambda-演算 ($F_\omega$)

### 30.2 示例

我们将在第 32 章中看到一个使用范围超过类型算子的抽象的扩展编程示例。这里有一个更小的示例。回顾 §24.2 中关于用存在类型对抽象数据类型进行编码的内容。假设现在我们想要以与之前实现像计数器这样的类型的 ADT 相同的方式实现一对的 ADT。这个 ADT 应该

| 类型等价 | 类型化 |
|---|---|
| T ≡ T (Q-REFL) | [ ] ⊢ t : T |
| T ≡ S / S ≡ T (Q-SYM) | x:T ∈ Γ / Γ ⊢ x : T (T-VAR) |
| S ≡ U U ≡ T / S ≡ T (Q-TRANS) | Γ ⊢ t1 : * ... Γ ⊢ λx:T1. t1 : T1 → T2 (T-ABS) |
| S1 ≡ T1 S2 ≡ T2 / S1 → S2 ≡ T1 → T2 (Q-ARROW) | Γ ⊢ t1 : T11 → T12 Γ ⊢ t2 : T11 / Γ ⊢ t1 t2 : T12 (T-APP) |
| S2 ≡ T2 / ∀X::K1. S2 ≡ ∀X::K1. T2 (Q-ALL) | Γ, X::K1 ⊢ t2 : T2 / Γ ⊢ ΛX::K1. t2 : ∀X::K1. T2 (T-TABS) |
| ∀X::K1. S2 ≡ ∀X::K1. T2 / S2 ≡ T2 (Q-ABS) | Γ ⊢ t1 : ∀X::K11. T12 / Γ ⊢ t1 T2 : [X → T2]T12 (T-TAPP) |
| S1 ≡ T1 S2 ≡ T2 / S1 S2 ≡ T1 T2 (Q-APP) | Γ ⊢ t : S S ≡ T / Γ ⊢ t : * (T-EQ) |
| (∀X::K11. T12) T2 ≡ [X → T2]T12 (Q-APPABS) | Γ ⊢ t : T |

图 30-1: 高阶多态 lambda-演算 (F_ω)，续

提供构建对和拆解对的操作。而且，我们希望这些操作是多态的，以便我们可以用它们来构建和使用任何类型 S 和 T 的元素对。也就是说，我们提供的抽象类型不应该是一个适当类型，而应该是一个抽象类型构造子（或算子）。它应该与之前的 ADT 具有相同的抽象意义：对于每个 S 和 T，对操作应该接受一个 S 类型的元素和一个 T 类型的元素，并返回一个 Pair S T 类型的元素，而 fst 和 snd 应该接受一个 Pair S T 并分别返回一个 S 或一个 T，而这些事实应该是客户端对我们的抽象所知道的全部内容。从这些要求中，我们可以读出我们希望我们的对 ADT 向世界展示的签名：

```
PairSig = {EqPair:=*=>*=>*,
           (pair: ∀X. ∀Y. X→Y→(Pair X Y),
           fst: ∀X. ∀Y. (Pair X Y)→X,
           snd: ∀X. ∀Y. (Pair X Y→Y)};
```

**新语法形式**
T ::= ...
{∃X::K, T} 存在类型

**新规约规则**
let {X,x} = (<*t11, v12> as T1) in t2 -> [X -> T11][x -> v12]t2 (E-UNPACKPACK)
t12 -> t'12
{*t11, t12} as T1 -> {*t11, t'12} as T1 (E-PACK)
{*T11, t12} as T1 -> ...

**新种类判定规则**
Γ, X::K1 |- T2 : *
(K-SOME)
Γ |- {∃X::K1, T2} : *

**新类型等价规则**
S2 ≡ T2
{∃X::K1, S2} ≡ {∃X::K1, T2}
(Q-SOME)
S ≡ T

**新类型化规则**
Γ |- t2 : T2
Γ |- t : T
Γ |- {∃X::K1, T2} : *
(T-PACK)
Γ |- {*U,t2} as {∃X::K1, T2}
: {∃X::K1, T2}
Γ |- t1 : {∃X::K1, T12}
Γ, X::K11, x:T12 |- t2 : T2
(T-UNPACK)
Γ |- let {X,x}=t1 in t2 : T2

图 30-2: 高阶存在类型

也就是说，对的一个实现应该提供一个类型算子 Pair 以及给定类型的多态函数 pair、fst 和 snd。

以下是使用此类型构建包的一种方法：

```
pairADT =
{*∀X. ∀Y. ∀R. (X→Y→R) → R,
{pair = ∀X. ∀Y. ∀x:X. ∀y:Y. p x y,
∀R. ∀p:X→Y→R. p x y,
fst = ∀X. ∀Y. ∀p: ∀R. (X→Y→R) → R.
p [X] (∀x:X. ∀y:Y. x),
snd = ∀X. ∀Y. ∀p: ∀R. (X→Y→R) → R.
p [Y] (∀x:X. ∀y:Y. y)} as PairSig;
```

- pairADT : PairSig

隐藏的表示类型是我们之前（§23.4）用来表示对的算子 ∀X. ∀Y. ∀R. (X→Y→R) → R。主体中的组件 pair、fst 和 snd 是适当的多态函数。

在定义了 pairADT 之后，我们可以以常规方式对其进行解包。

```
let {Pair, pair} = pairADT
in pair.fst [Nat] [Bool] (pair.pair [Nat] [Bool] 5 true);
```

- S : Nat

### 30.3 属性

我们现在转向建立 F_ω 的基本性质——特别是通常的保存性和进展性定理。这些证明背后的想法与我们之前看到的相似，但我们需要谨慎进行，因为我们现在处理的是一个稍大且更复杂的系统。特别是，分析类型等价关系的结构需要一些工作。为了缩短证明，我们只处理 F_ω 的通用部分，即图 30-1 中定义的系统。将参数扩展到涵盖存在类型是简单的。

### 基本属性

我们从一些稍后需要的简单属性开始。

- **30.3.1 引理 [加强]:** 如果 Γ, x:S, Δ ⊢ T :: K，则 Γ, Δ ⊢ T :: K。

*证明：* 种类判定关系不涉及项变量绑定。

为了变换一下，让我们一起证明 F_ω 的置换和弱化，而不是像以前那样一个接一个地证明。

- **30.3.2 引理 [置换和弱化]:** 假设我们有上下文 Γ 和 Δ，使得 Δ 对于某个上下文 Σ 来说是 Γ, Σ 的一个良构置换——也就是说，Δ 是 Γ 的一个扩展的置换。

1. 如果 Γ ⊢ T :: K，则 Δ ⊢ T :: K。
2. 如果 Γ ⊢ t : T，则 Δ ⊢ t : T。

*证明：* 对推导进行简单的归纳。

- **30.3.3 引理 [项替换]:** 如果 Γ, x:S, Δ ⊢ t : T 且 Γ ⊢ s : S，则 Γ, Δ ⊢ [x → s]t : T。

*证明：* 通过对推导进行归纳。（练习 [*] 引理 30.3.1 在哪里使用？引理 30.3.2 呢？）

- **30.3.4 引理 [类型替换]:**

1. 如果 Γ, Y:J, Δ ⊢ T :: K 且 Γ ⊢ S :: J，则 Γ, [Y → S]Δ ⊢ [Y → S]T :: K。
2. 如果 T ≡ U，则 [Y → S]T ≡ [Y → S]U。

图 30-3: 类型上的并行规约

T => T (QR-REFL)

S1 => T1   S2 => T2
------------------- (QR-ARROW)
S1 => S2 => T1 => T2

S2 => T2
------------------- (QR-ALL)
∀X::K1. S2 => ∀X::K1. T2

S2 => T2 (QR-ABS)
λX::K1. S2 => λX::K1. T2

S1 => T1   S2 => T2 (QR-APP)
S1 => S2 => T1 => T2

S12 => T12   S2 => T2 (QR-APPABS)
(λX::K11. S12) S2 => [X → T2]T12

3. 如果 Γ, Y :: J, Δ ⊢ t : T 且 Γ ⊢ S :: J，则 Γ, [Y → S]Δ ⊢ [Y → S]t : [Y → S]T。

证明：对推导进行简单的归纳，对 K-TVAR 和 T-VAR 情况使用弱化（引理 30.3.2）。对于 Q-APPABS 情况，我们还需要观察到 [X → [Y → S]T2]([Y → S]T12) 与 [Y → S]([X → T2]T12) 是同一事物。

### 类型等价与规约

为了建立 F_ω 中类型化的性质，使用类型等价关系的一个有向变体（称为并行规约，见图 30-3）很方便。与类型等价的区别在于，对称性和传递性规则被删除，并且 QR-APPABS 规则允许在可约式的子短语中进行规约。删除对称性使规约关系具有更“计算”的感觉，即 (λX:K11. T12) T2 规约为 [X → T2]T12，但反之则不成立；这种直接性使规约更容易分析，例如，在下面引理 30.3.12 的证明中。删除传递性并允许在规约 lambda 可约式的同时对组件进行规约是一些技术性问题：我们做这些更改是为了获得一个具有下面引理 30.3.8 中所述的单步菱形性质的关系。并行规约关系的一个关键性质是，其传递对称闭包（写作 ⇒*）与类型等价一致。

**30.3.5 引理：** S ≡ T 当且仅当 S ⇒* T。

证明：(⇒) 方向显而易见。对于 (⇐) 方向，唯一的困难在于类型等价推导可能在任意点使用 Q-SYMM 和 Q-TRANS 的实例，而 ⇒* 关系的定义允许

对称性和传递性仅在最外层使用。可以通过观察来处理：任何 S ≡ T 的推导都可以转换为一条不含传递性的推导链 S = S₀ ≡ S₁ ≡ S₂ ≡ ⋯ ≡ Sₙ = T，这些推导通过顶层的传递性粘合在一起，其中，在每个子推导 Sᵢ ≡ Sᵢ₊₁ 中，QR-SYMM 仅作为最后一条规则使用（或根本不使用）。

此外，归约的汇合性很容易看出，如接下来的几个引理所示。（汇合性通常被称为 Church-Rosser 性质。）

#### 30.3.6 引理：若 S ≡ S'，则对于任意类型 T，[Y → S]T ≡ [Y → S']T。

证明：对 T 的结构进行归纳。

### 30.3.7 引理：若 S ≡ S' 且 T ≡ T'，则 [Y → S]T ≡ [Y → S']T'。

证明：对第二个给定的推导进行归纳。QR-REFL 情况使用引理 30.3.6。QR-ABS、QR-APP、QR-ARROW 和 QR-ALL 的情况通过直接应用归纳假设即可。在 QR-APPABS 情况中，我们有 T = (X:X:K11. T12) T2 和 T = (X → T2)[T12]，其中 T12 ⇒ T12' 且 T2 ⇒ T2'。根据归纳假设，[Y → S]T12 ≡ [Y → S'][T12] 且 [Y → S]T2 ≡ [Y → S'][T2']。应用 QR-APPABS，可得 (X:X:K11.[Y → S]T12)([Y → S]T2) ≡ (X:X:K11.[Y → S'][T12]) T2 ⇒ [Y → S'][ (X → T2)[T12] T2 ]。

### 30.3.8 引理 [归约的单步菱形性质]：若 S ≡ T 且 S ≡ U，则存在某个类型 V，使得 T ≡ V 且 U ≡ V。

证明：练习 [推荐，***]。

### 30.3.9 引理 [汇合性]：若 S ≡ * T 且 S ≡ * U，则存在某个类型 V，使得 T ≡ * V 且 U ≡ * V。

证明：如果我们将 S 到 T 和 S 到 U 的归约步骤可视化如下，

![](img/98337557cb307c5c7d8819675d41a501_478_0.png)

然后我们可以反复使用引理 30.3.8 来铺填图示的内部

![](img/98337557cb307c5c7d8819675d41a501_479_0.png)

以得到一个大菱形。该菱形的下边即为所需的归约。□

### 30.3.10 命题：若 S ≡ * T，则存在某个 U，使得 S => * U 且 T => * U。□

证明：练习 [**]。□

这引出了关于等价与归约之间关系的关键观察：若两个类型等价，则它们共享一个公约束。这为我们证明接下来的逆转性质提供了所需的结构。

### 30.3.11 推论：若 S ≡ T，则存在某个 U，使得 S => * U 且 T => * U。□

## 保存性

我们现在几乎准备好证明归约过程中类型被保存这一主要结论了。除此之外，我们还需要像往常一样一个逆转引理：给定一个结论具有特定形状的类型推导，该引理告诉我们其子推导的形状。而这个引理又依赖于关于归约的一个简单观察。

### 30.3.12 引理 [归约下形状保存]:

- 1. 若 S1 -> S2 => * T，则 T = T1 -> T2，且 S1 => * T1 与 S2 => * T2。□
- 2. 若 ∀X :: K1 . S2 => * T，则 T = ∀X :: K1 . T2，且 S2 => * T2。□

证明：直接归纳。□

### 30.3.13 引理 [逆转]:

- 1. 若 \(\Gamma \vdash \lambda x:S_1 . s_2 : T_1 \to T_2\)，则 \(T_1 \equiv S_1\) 且 \(\Gamma, x:S_1 \vdash s_2 : T_2\)。此外，\(\Gamma \vdash S_1 :: *\)。
- 2. 若 \(\Gamma \vdash \lambda x:J . s_2 : \forall x::K_1 . T_2\)，则 \(J = K_1\) 且 \(\Gamma, x::J \vdash s_2 : T_2\)。

证明：对于第 1 部分，我们通过归纳证明以下稍微更一般的陈述：若 \(\Gamma \vdash \lambda x:S_1 . s_2 : S\) 且 \(S \equiv T_1 \to T_2\)，则 \(T_1 \equiv S_1\) 且 \(\Gamma, x:S_1 \vdash s_2 : T_2\)。归纳步骤为规则 T-EQ。值得注意的情况是归纳的基础，即规则 T-ABS。在此情况下，S 的形式为 \(S_1 \to S_2\)，其中 \(\Gamma, x:S_1 \vdash s_2 : S_2\)。引理 30.3.12(1) 得出 \(T_1 \equiv S_1\) 和 \(T_2 \equiv S_2\)，由此 T-EQ 得出 \(\Gamma, x:S_1 \vdash s_2 : T_2\)。此外，T-Abs 的另一个前提给出 \(\Gamma \vdash S_1 :: *\)。第 2 部分类似。

### 30.3.14 定理 [保存性]: 若 \(\Gamma \vdash t : T\) 且 \(t \to t'\)，则 \(\Gamma \vdash t' : T\)。

证明：对类型推导进行直接归纳。该论证与带子类型的简单类型 lambda 演算中保存性证明（15.3.5）类似。

情况 T-VAR：\(t = x\) 不可能发生（变量没有求值规则）。

情况 T-ABS：\(t = \lambda x:T_1 . t_2\) 不可能发生（\(t\) 已经是一个值）。

情况 T-APP：\(t = t_1 \: t_2\)，\(\Gamma \vdash t_1 : T_{11} \to T_{12}\)，\(\Gamma \vdash t_2 : T_{11}\)，\(T = T_{12}\)。从图 30-1 可知，\(t \to t'\) 可由三条规则推导：E-APP1、E-APP2 和 E-APPABS。对于前两条，结果通过直接应用归纳假设得出。第三条更有趣：

子情况 E-APPABS：\(t_1 = \lambda x:S_{11} . t_{12}\)，\(t_2 = v_2\)，\(t' = [x \mapsto v_2]t_{12}\)。根据引理 30.3.13(1)，\(T_{11} \equiv S_{11}\) 且 \(\Gamma, x:S_{11} \vdash t_{12} : T_{12}\)。根据 T-EQ，\(\Gamma \vdash t_2 : S_{11}\)。由此及代换引理（30.3.3），可得 \(\Gamma \vdash t' : T_{12}\)。

情况 T-TABS：\(t = \lambda x::K_1 . t_2\) 不可能发生（\(t\) 已经是一个值）。

情况 T-TAPP：\(t = t_1 [T_2]\)，\(\Gamma \vdash t_1 : \forall x::K_1 . T_{12}\)，\(\Gamma \vdash T_2 :: K_1\)，\(T = [X \mapsto T_2]T_{12}\)。

与 T-APP 情况类似，使用类型代换引理（30.3.4）代替项代换引理（30.3.3）。

情况 T-EQ：Γ ⊢ t : S，S ≡ T，Γ ⊢ t :: *。

根据归纳假设，Γ ⊢ t' : S。根据 T-EQ，Γ ⊢ t' : T。

## 进展性

我们的下一个任务是进展性定理。同样，证明所需的大部分内容我们已经具备了——只剩下一个标准的规范形式引理，它告诉我们关于封闭值的形状。

### 30.3.15 引理 [规范形式]:

- 1. 若 t 是带有 ⊢ t : T₁→T₂ 的封闭值，则 t 是一个抽象。
- 2. 若 t 是带有 ⊢ t : ∀X<:K₁.T₂ 的封闭值，则 t 是一个类型抽象。

证明。两部分的论证类似；我们仅展示 (1)。由于值只有两种形式，若 t 是值且不是抽象，则它必定是类型抽象。因此，假设（为了矛盾）它是类型抽象。那么，⊢ t : T₁→T₂ 的给定类型推导必须以 T-TABS 的使用结束，随后跟着一系列非空的 T-EQ 使用。即，它必须具有以下形式（省略了种类前提）：

```
⋮
⊢ t : ∀X<:K₁₁.S₁₂   (T-TABS)   ∀X:K₁₁.S₁₂ ≡ U₁   (T-EQ)
-----------------------------------------------------------
⊢ t : U₁
...
⊢ t : Uₙ₋₁   Uₙ₋₁ ≡ Uₙ   (T-EQ)
-----------------------------------------------------------
⊢ t : Uₙ   Uₙ ≡ T₁→T₂   (T-EQ)
-----------------------------------------------------------
⊢ t : T₁→T₂
```

由于类型等价是传递的，我们可以将所有这些等价使用合并为一个，并得出 ∀X<:K₁₁.S₁₂ ≡ T₁→T₂。现在，根据命题 30.3.11，必存在某个类型 U，使得 ∀X<:K₁₁.S₁₂ ≢* U 且 T₁→T₂ ≢* U。根据引理 30.3.12，这样的 U 必须同时具有量化子和箭头作为其最外层构造子，这产生了矛盾。

### 30.3.16 定理 [进展性]: 假设 t 是一个封闭且类型良好的项（即，对于某个 T，⊢ t : T）。那么，要么 t 是一个值，要么存在某个 t' 使得 t → t'。

证明。对类型推导进行归纳。T-VAR 情况不可能发生，因为 t 是封闭的。T-ABS 和 T-TABS 情况是直接的，因为抽象是值。T-EQ 情况直接从归纳假设得出。其余情况（应用和类型应用）更有趣。我们仅给出类型应用的情况；另一情况类似。

```
Case T-TAPP: t = t1 [T2] |- t1 : ∀X:K11.T12 |- T2 :: K11
```

根据归纳假设，要么 t1 是一个值，要么它可以进行一步求值。若 t1 可以进行一步，则规则 E-TAPP 适用于 t。若 t1 是一个值，则规范形式引理（30.3.15）告诉我们 t1 是一个类型抽象，因此规则 E-TAPPTABS 适用于 t。

### 30.3.17 练习 [推荐，**，**]: 假设我们向类型等价关系添加以下奇特的规则：

```
T → T ≡ ∀X:*. T
```

系统的哪些基本属性（如果有的话）会失效？另一方面，假设我们添加此规则：

```
S → T ≡ T → S
```

现在哪些属性会失效（如果有的话）？

## 种类

在图 30-1 中对 F_omega 的定义里，我们费了一些周折来确保使用规则为项推导出的类型具有良好的种类。特别是，T-ABS 在将 lambda 抽象上的类型标注添加到上下文之前检查其是否良构，而 T-EQ 检查归属于 t 的类型 T 具有种类 *。这些检查以何种精确意义确保良构性，由以下命题给出。

### 30.3.18 定义：若满足以下条件之一，则称上下文 Γ 是良构的：(1) Γ 为空；或 (2) Γ = Γ1, x:T，其中 Γ1 良构且 Γ ⊢ T :: *；或 (3) Γ = Γ1, X:K，其中 Γ1 良构。

### 30.3.19 命题：若 Γ ⊢ t : T 且 Γ 良构，则 Γ ⊢ T :: *。

证明：常规归纳，对于 T-TAPP 情况使用引理 30.3.4(1)。

## 可判定性

由于篇幅限制，本书未包含 F_omega 可判定性的完整证明——即类型检查算法及其健全性、完备性和终止性的证明——但几乎所有所需的思想已在第 28 章中 System F_omega 的最小类型算法中变得熟悉。

我们首先观察到，种类关系是可判定的（因为其规则是语法导向的）。这并不令人惊讶，因为我们已经看到，种类本质上是简单类型 lambda 演算“上一层”的副本。这


这保证了类型规则中的良好定性检查可以有效地实现。

接下来，我们从类型关系中移除唯一的非语法导向规则 T-EQ，就像我们从 F<:c 中移除 T-Sub 一样。然后我们检查其他规则，看哪些前提必须推广，以解释现在缺失的 T-EQ 规则的基本用法。结果发现有两个关键点。

- 1. 在规则 T-App 和 T-Tapp 的第一个前提中，我们可能需要使用 T-EQ 来重写左侧子表达式 t1 的类型，以将箭头或量词移到外部。（例如，如果上下文将变量 x 与类型 (AX.X->X)Nat 关联，那么应用 x 5 只有在我们能将 x 的类型重写为 Nat->Nat 时才具有类型 Nat。）

我们通过引入 §28.1 中曝光关系的类似物来实现这一点。这里，我们不是将 t1 的最小类型提升，直到它变成箭头或量词（视情况而定），而是将其归约——例如，通过反复应用图 30.3 中的规则，直到不可能再进行非平凡归约为止。1

为了确保该过程终止，我们需要证明我们的归约规则是归一化的。当然，对于定性不良的术语，归约不会是归一化的，因为 F_ω 中类型的语法包括我们需要编码发散术语（如 omega，第 65 页）所需的所有原语。幸运的是，根据命题 30.3.19，只要我们从一个格式良好的上下文开始（并在过程中进行适当的种类检查）以确保放入上下文中的任何标注都是良好定性的，我们就只需处理良好定性的术语，并且对于这些术语，可以证明（例如，通过改编第 12 章的技术）归约总是导致唯一的规范形式。

- 2. 在 T-App 的第二个前提中，我们可能需要使用等价性来匹配为 t2 计算的类型 T2 与 t1 的箭头类型的左侧 T11。因此，该规则的算法变体将包括 T2 和 T11 之间的等价性检查。此检查可以例如通过将 T2 和 T11 都归约到各自的规范形式，然后测试它们是否相同（绑定变量的名称除外）来实现。

### 30.3.20 练习 [****]: 基于这些想法实现 F_ω 的类型检查器，以 purefsub 检查器作为起点。

### 30.4 F$_{\omega}$ 的片段

直观上，很明显 $\lambda_\rightarrow$ 和 System F 都包含在 F$_{\omega}$ 中。我们可以通过定义一系列系统 F$_1$、F$_2$、F$_3$ 等来使这一直观变得精确，其极限是 F$_{\omega}$。

### 30.4.1 定义：在 System F$_1$ 中，唯一的种类是 *，不允许对类型进行量化 ($\forall$) 或抽象 ($\lambda$)。其余系统是参照 *层级 i 的种类* 层次结构定义的，如下：

```
$\mathcal{K}_1 = \emptyset$
$\mathcal{K}_{i+1} = \{*\} \cup \{J \Rightarrow K \mid J \in \mathcal{K}_i \text{ and } K \in \mathcal{K}_{i+1}\}$
$\mathcal{K}_\omega = \bigcup_{1 \le i} \mathcal{K}_i$
```

在 System F$_2$ 中，我们仍然只有种类 *，并且在类型级别没有 lambda-抽象，但我们允许对适当类型（种类为 *）进行量化。在 F$_3$ 中，我们允许对类型算子进行量化（即，我们可以写出形式为 $\forall X:K.T$ 的类型表达式，其中 $K \in \mathcal{K}_3$），并引入对适当类型的抽象（即，我们考虑形式为 $\lambda X:*.T$ 的类型表达式，赋予它们种类 $* \Rightarrow *$）。一般来说，F$_{i+1}$ 允许对种类在 $\mathcal{K}_{i+1}$ 中的类型进行量化，并对种类在 $\mathcal{K}_i$ 中的类型进行抽象。

F$_1$ 只是我们的简单类型 lambda-演算，$\lambda_\rightarrow$。它的定义表面上比图 9-1 更复杂，因为它包含了种类和类型等价关系，但这两者都是平凡的：每个语法上格式良好的类型也是良好定性的，种类为 *，并且与类型 T 等价的唯一类型是 T 本身。F$_2$ 是我们的 System F；它在这个层次结构中的位置就是为什么它常被称为 *第二阶 lambda-演算* 的原因。F$_3$ 是第一个使种类和类型等价关系变得非退化的系统。

有趣的是，本书中的所有程序都生活在 F$_3$ 中。（严格来说，第 32 章中的类型算子 Object 和 Class 在 F$_4$ 中，因为它们的参数是种类为 $(* \Rightarrow *) \Rightarrow *$ 的类型算子，但我们完全可以将这两个视为元语言的缩写机制，而不是演算的完整表达式，就像我们在第 29 章之前对 Pair 所做的那样，因为在使用 Object 和 Class 的示例中，我们不需要对这种类型的类型进行 *量化*。）另一方面，将我们的编程语言限制在 F$_3$ 而不是使用完整的 F$_{\omega}$ 并没有实际上大大简化事情，无论是在实现难度还是元理论复杂性方面，因为类型算子抽象和类型等价的关键机制在这个层级上已经存在。

### 30.4.2 练习 [*** -> -]: 有没有任何有用的程序可以在 F$_4$ 中编写但不能在 F$_3$ 中编写？

### 30.5 进一步探讨：依赖类型

本书的大部分内容都致力于形式化各种抽象机制。在简单类型 lambda-演算中，我们形式化了取一个项并抽象出一个子项的操作，产生一个可以通过将其应用于不同项来稍后实例化的函数。在 System F 中，我们考虑了取一个项并抽象出一个类型的操作，产生一个可以通过将其应用于各种类型来实例化的项。在 \(\lambda_\omega\) 中，我们回顾了简单类型 lambda-演算的机制“上升一层”：取一个类型并抽象出一个子表达式，以获得一个类型算子，该算子可以通过将其应用于不同类型来稍后实例化。

思考所有这些抽象形式的一个便捷方式是用其他表达式索引的表达式家族来思考。普通的 lambda-抽象 \(\lambda x:T_1 . t_2\) 是由术语 \(s\) 索引的术语家族 \([x \mapsto s]t_1\)。同样，类型抽象 \(\lambda X:K_1 . t_2\) 是由类型索引的术语家族，而类型算子是由类型索引的类型家族。

- λx:T₁ . t₂    由术语索引的术语家族
- λX:K₁ . t₂    由类型索引的术语家族
- λX:K₁ . T₂    由类型索引的类型家族。

查看此列表，很明显还有一种我们尚未考虑的可能性：由术语索引的类型家族。这种抽象形式也已被广泛研究，归类为依赖类型。

依赖类型在描述程序行为方面提供了一种远超我们所见过的其他类型特性的精确度。作为一个简单的例子，假设我们有一个内置类型 FloatList，带有通常的相关操作：

```
nil : FloatList
cons : Float → FloatList → FloatList
hd : FloatList → Float
tl : FloatList → FloatList
isnil : FloatList → Bool
```

在具有依赖类型的语言中，我们可以将简单类型 FloatList 细化为类型家族 FloatList n——即具有 n 个元素的列表的类型。

为了利用这种细化，我们精炼了基本列表操作的类型。首先，我们给常量 nil 类型 FloatList 0。为了给其余操作提供更准确的类型，我们需要细化函数类型的表示法，以表达参数与其结果类型之间的依赖。例如，cons 的类型大致应该是“一个接受 Float 和长度为 n 的列表并返回长度为 n+1 的列表的函数。”如果我们通过将 n 作为初始参数来显式化 n 的绑定，此描述变为“一个接受数字 n、一个 Float 和一个长度为 n 的列表，并返回长度为 succ n 的列表的函数。”也就是说，我们需要在类型中捕获的是第一个参数的值（n）与第三个参数（FloatList n）和结果（FloatList (succ n)）的类型之间的依赖。我们通过将名称绑定到第一个参数来实现这一点，写作 In:Nat.... 而不是 Nat-.... cons 和其他列表操作的类型随后变为

```
nil : FloatList 0
cons : In:Nat. Float → FloatList n → FloatList (succ n)
hd : In:Nat. FloatList (succ n) → Float
tl : In:Nat. FloatList (succ n) → FloatList n.
```

nil、cons 和 tl 的类型告诉我们它们的结果中恰好有多少个元素，而 hd 和 tl 要求非空列表作为参数。另外，请注意，我们不再需要 isnil，因为我们可以通过测试 n 是否为 0 来判断 FloatList n 的元素是否为 nil。

形式为 Πx:T1.T2 的依赖函数类型是箭头类型 T1→T2 的一种更精确形式，其中我们绑定一个表示函数参数的变量 x，以便可以在结果类型 T2 中提及它。在退化情况下，当 T2 未提及 x 时，我们将 Πx:T1.T2 写为 T1→T2。

当然，我们也可以使用依赖函数类型定义新项。例如，函数

```
consthree = Λn:Nat. Λf:Float. Λl:FloatList n.
         cons (succ(succ n)) f
         (cons (succ n) f
         (cons n f l));
```

它将其第二个参数（f）的三个副本预置到其第三个参数（l）的前面，具有类型

```
Πn:Nat. Float → FloatList n → FloatList (succ(succ(succ n))).
```

请注意，三次 cons 调用中的第一个参数各不相同，反映了它们列表参数的不同长度。

计算机科学和逻辑学中关于依赖类型的文献非常丰富。一些良好的起点是 Smith, Nordström, 和 Petersson (1990)、Thompson (1991)、Luo (1994) 和 Hofmann (1997)。

### 30.5.1 练习 [**]: 将列表元素的类型固定为 Float 使示例保持简单，但我们可以使用普通类型算子将其推广到任意类型 T 的列表。展示如何做到这一点。





沿着同样的思路，我们可以构建更高级的列表操作函数，具有同样精细的类型。例如，我们可以编写一个排序函数，其类型，
```
sort : Nat -> Nat. FloatList n -> FloatList n,
```
告诉我们它返回的列表长度与输入相同。确实，通过进一步精细涉及的类型族，我们甚至可以编写一个排序函数，其类型告诉我们它返回的列表总是已排序的。检查这个排序函数是否实际上属于这个类型，将等同于证明它满足其规范！

此类例子勾勒出一幅诱人的图景：一个程序天生正确的世界，其中程序的类型告诉我们关于其行为的一切，而类型检查器的“ok”则让我们完全确信程序的行为符合预期。这一愿景与从证明规范可满足中“提取计算内容”的编程理念相关。关键观察是，形式为“对于每个x都存在一个y使得P”的定理的构造性证明，可以被视为将x映射到y的函数，并附带一些证据（在计算上非本质的——即仅对类型检查器有意义），证明该函数具有属性P。这些思想已被Nuprl（Constable et al., 1986）、LEGO（Luo and Pollack, 1992; Pollack, 1994）和Coq（Paulin-Mohring, 1989）等项目的研究人员所追求。

不幸的是，依赖类型的力量是一把双刃剑。模糊检查类型与执行任意理论证明之间的区别，并不会神奇地使定理证明变得简单——恰恰相反，它使得类型检查在计算上变得难以处理！使用机械证明助手的数学家并不是只需输入定理、按下按钮，然后坐等“是”或“否”的结果：他们需要花费大量精力编写证明脚本和策略，以指导工具构建和验证证明。如果我们将“正确性天生”的理念推向极限，程序员应该预期投入类似的精力，通过注释和解释来指导类型检查器。对于某些关键的编程任务，这种程度的努力可能是合理的，但对于日常编程来说，这几乎肯定成本过高。

尽管如此，已有多次尝试在实用编程语言的设计中使用依赖类型，包括Russell（Donahue and Demers, 1985; Hook, 1984）、Cayenne（Augustsson, 1998）、Dependent ML（Xi and Pfenning, 1998, 1999）、Dependently Typed Assembly Language（Xi and Harper, 2001）以及Jay和Sekanina（1997）的形状类型。这些语言的趋势是以各种方式限制依赖类型的能力，获得更易处理的系统，从而更好地自动化类型检查。例如，在Xi等人的语言中，依赖类型仅用于静态消除数组访问上的运行时边界检查；这些语言在类型检查期间生成的“定理证明”问题只是线性约束系统，对于这类系统存在良好的自动化过程。

依赖类型对编程语言产生长期影响的一个领域，是在设计包含跨模块依赖共享跟踪机制的模块系统。该领域的里程碑包括Pebble（Burstall and Lampson, 1984）、MacQueen（1986）、Mitchell and Harper（1988）、Harper et al.（1990）以及Harper and Stone（2000）。该领域的近期论文采用了单子种的技术手段，其中模块依赖在种的层级而非类型的层级进行跟踪（例如，Stone and Harper, 2000; Crary, 2000；另见Hayashi, 1991; Aspinall, 1994）。

依赖类型与子类型的结合最初由Cardelli（1988b）考虑，并由Aspinall（1994）、Pfenning（1993b）、Aspinall and Compagnoni（2001）、Chen and Longo（1996）以及Zwanenburg（1999）进一步发展和推广。

依赖类型在计算机科学中的另一个重要应用是构建证明助手和自动定理证明器。特别是，带有依赖类型的简单类型系统通常被称为逻辑框架。其中最著名的是带有依赖类型的纯简单类型演算LF（Harper, Honsell, and Plotkin, 1992）。LF及其亲缘系统，特别是构造演算（Coquand and Huet, 1988; Luo, 1994），构成了一长串定理证明环境的基础，包括AutoMath（de Bruijn, 1980）、NuPRL（Constable et al., 1986）、LEGO（Luo and Pollack, 1992; Pollack, 1994）、Coq（Barras et al., 1997）、ALF（Magnusson and Nordström, 1994）和ELF（Pfenning, 1994）。Pfenning（1996）更深入地综述了这一领域。

本节前面讨论的四种抽象形式，由以下图表精妙地总结，该图表被称为Barendregt立方体：²

![](img/98337557cb307c5c7d8819675d41a501_488_0.png)

立方体中的所有系统都包括普通项抽象。顶面代表具有多态性（按类型索引的项族）的系统，背面代表具有类型算子的系统，右面代表具有依赖类型的系统。最右下角是构造演算，包含所有四种抽象形式。前面提到的另一个角落是LF，即带有依赖类型的简单类型lambda演算。Barendregt立方体中的所有系统，以及许多其他系统，都可以表示为纯类型系统一般框架的实例（Terlouw, 1989; Berardi, 1988; Barendregt, 1991, 1992; Jutting, McKinna, and Pollack, 1994; Pollack, 1994; McKinna and Pollack, 1993; Pollack, 1994）。

## 31 高阶子类型

我们将考虑的最后一个系统，称为\( F^\omega_\le \)（"F-omega-sub"），再次是我们之前孤立研究过的特性的组合——这次是类型算子和子类型。它可以被视为系统\( F_\le \)（带有界定量化的二阶多态lambda演算）的扩展，加入了类型算子。最有趣的新特性是将子类型关系从种*扩展到更高种的类型。

已提出几种不同版本的\( F^\omega_\le \)，在表达能力和元理论复杂性方面有所不同。此处使用的版本与Pierce and Steffen（1994）的版本非常接近，是其中最简单的之一。我们不会证明该系统的任何性质；感兴趣的读者可参阅Pierce and Steffen（1994），或Compagnoni（1994）以及Abadi and Cardelli（1996），这些著作讨论了类似的系统。（将第28章的复杂度乘以§30.3的复杂度，可以大致了解这些证明需要占用多少篇幅。）

讨论\( F^\omega_\le \)的主要原因是，它构成了面向对象编程最后一个案例研究（第32章）的背景。示例并不涉及\( F^\omega_\le \)定义中任何深奥的方面——所需的只是能够编写一个遍历给定类型算子子类型的界定量化器。因此，读者在首次阅读时可能希望浏览本章，并在有疑问时稍后再回来阅读。

### 31.1 直觉

子类型与界定量化与类型算子的交互作用，在联合系统的制定中引发了若干设计问题。在进入系统定义之前，我们简要讨论这些问题。

第一个问题是，在存在子类型的情况下，像\(\forall X:<K_1. T_2\)这样的类型算子是否应推广为形式为$\lambda X:<T_1.T_2$的界定类型算子。本章我们选择简单性而非规则性，定义一个具有界定量化和非界定类型算子的系统。

下一个问题是如何扩展子类型关系以包含类型算子。有几种替代方案。我们在此选择最简单的一种，即将适当类型上的子类型关系*点向*地提升到类型算子。对于抽象，我们说当将两者应用于任何参数U时得到的类型处于子类型关系中，则$\lambda X.S$是$\lambda X.T$的子类型。例如，$\lambda X.\text{Top}->X$是$\lambda X.->\text{Top}$的子类型，因为对于每个U，$\text{Top}->U$都是$U->\text{Top}$的子类型。等价地说，如果在将X视为抽象且不对其子类型和超类型做任何假设时，S是T的子类型，那么$\lambda X.S$就是$\lambda X.T$的子类型。后一种观点直接导出以下规则：

```
$$
\frac{\Gamma, X <- S <: T}{\Gamma <- \lambda X.S <: \lambda X.T}
$$ (S-Abs)
```

反之，如果F和G是类型算子且F <: G，那么F U <: G U。

```
$$
\frac{\Gamma <- F <: G}{\Gamma <- F U <: G U}
$$ (S-App)
```

请注意，此规则仅在F和G应用于*相同*参数U时适用——知道F是G的点向子类型，并不能告诉我们它们应用于不同参数时的行为。（§31.4中提到了一些考虑这种情况的更复杂的$F_c^\omega$变体。）

类型等价关系的预期含义还导出一条额外规则。如果S = T，那么S和T具有相同的成员。但具有相同成员的类型必然互为子类型。这导出另一条子类型规则，将定义等价作为基础情况。

```
$$
\frac{\Gamma <- S :: K \quad \Gamma <- T :: K \quad S \equiv T}{\Gamma <- S <: T}
$$ (S-Eq)
```

将子类型从种*提升到种* -> *之后，我们可以对更复杂的种重复此过程。例如，如果P和Q是种* => * => *的类型算子，那么我们说P <: Q，如果对于每个U，应用P U在种* => *中是Q U的子类型。

此定义的一个有用副作用是，更高种的子类型关系都具有最大元素。如果我们令Top[*] = Top并定义（更高种的最大元素）

```
$$
\text{Top}[K_1 -> K_2] \stackrel{\text{def}}{=} \lambda X:K_1 . \text{Top}[K_2],
$$
```

那么简单的归纳表明$\Gamma <- S <: \text{Top}[K]$（每当S具有种K时）。我们将在下一节的规则中利用这一效果。

从普通界定量化器到*高阶界定量化器*的步骤是简单直接的。$F_c^\omega$从$F_c$继承了界定量化器的



形式 ∀X<:T₁ . T₂。将其推广到高阶（即，对类型算子进行量化）无需改变此语法：我们只需注意，此处的 T₁ 可以是任何类型表达式，包括类型算子。我们从 F_ω 继承的无界高阶量词可被视为具有最大上界的有界量词的缩写——即，我们将 ∀X<:T₁ . T₂ 视为 ∀X<:Top[K₁] . T₂ 的缩写。

最后，F_ω^g 从 F_c 继承了是否使用更易处理的内核变体或更强大的完整变体的规则 S-ALL 的问题。此处我们选择内核变体；完整变体在语义上也说得通，但其元理论属性（即使是那些根据与完整 F_c 的类比本应成立的属性）尚未建立。

### 31.2 定义

定义 F_c^g 的规则列于图 31-1 中。定义中的一个技术细节是，尽管系统为类型变量提供了两种不同的绑定方式（类型算子中的 X::K 和量词中的 X<:T），但我们仅在上下文中允许后一种绑定形式。当我们在规则 K-ABS 和 S-ABS 中将 X::K 绑定符从判断符的右侧移到左侧时，我们将其更改为 X<:Top[K]。

另一个要点是，F_c 中的 S-REFL 规则和 F_ω 中的 T-EQ 规则在 F^g 中被删除。旧的 S-REFL 实例是 S-EQ 和 Q-REFL 的直接结果，而 T-EQ 可从 T-SUB 和 S-EQ 推导出来。

#### 31.2.1 练习 [★]: 如果我们定义 Id = ∀X.X 且

```
Γ = B<:Top, A<:B, F <: Id
```

那么以下哪些子类型语句是可推导的？

| Γ ⊢ A | <: Id B |
| --- | --- |
| Γ ⊢ Id A | <: B |
| Γ ⊢ ∀X.X | <: ∀X. Top |
| Γ ⊢ ∀X. ∀Y<:X. Y | <: ∀X. ∀Y<:Top. Y |
| Γ ⊢ ∀X. ∀Y<:X. Y | <: ∀X. ∀Y<:X. X |
| Γ ⊢ F B | <: B |
| Γ ⊢ B | <: F B |
| Γ ⊢ F B | <: F B |
| Γ ⊢ ∀F<:C:(∀Y.Top→Y). F A | <: ∀F<:C:(∀Y.Top→Y). Top→B |
| Γ ⊢ ∀F<:C:(∀Y.Top→Y). F A | <: ∀F<:C:(∀Y.Top→Y). F B |
| Γ ⊢ Top[*⇒*⇒*] | <: Top[*⇒*⇒*] |

### 语法

t ::= 
  x                 变量
  λX:T. t           抽象
  λx:T. t
  t t               应用
  λX<:T. t          类型抽象
  t [T]             类型应用

v ::= 值:
  λX:T. t           抽象值
  λx<:T. t          类型抽象值

T ::= 类型:
  Top               最大类型
  X                 类型变量
  T→T               函数类型
  ∀X<:T. T          通用类型
  λX<:K. T          算子抽象
  T T               算子应用

Γ ::= 上下文:
  ∅                 空上下文
  Γ, x:T            项变量绑定
  Γ, X<:T           类型变量绑定

K ::= 种:
  *                 适当类型的种
  K→K               算子的种

### 求值

t₁ → t₁′
---------------- (E-APP1)
t₁ t₂ → t₁′ t₂

t₂ → t₂′
---------------- (E-APP2)
v₁ t₂ → v₁ t₂′

(λX:T₁₁. t₁₂) v₂ → [X → v₂]t₁₂ (E-APPABS)

t₁ → t₁′
---------------- (E-TAPP)
t₁ [T₂] → t₁′ [T₂]

(λX<:T₁₁. t₁₂) [T₂] → [X → T₂]t₁₂ (E-TAPPTABS)

### 种化

Γ ⊢ Top :: * (K-TOP)

X<:T ∈ Γ
---------------- (K-TVAR)
Γ ⊢ X :: T

Γ, X<:Top[K₁] ⊢ T₂ :: K₂
-------------------------------- (K-ABS)
Γ ⊢ λX<:Top[K₁]. T₂ :: K₁ → K₂

Γ ⊢ T₁ :: K₁ → K₂
Γ ⊢ T₂ :: K₁
--------------------- (K-APP)
Γ ⊢ T₁ T₂ :: K₂

Γ ⊢ T₁ :: *   Γ ⊢ T₂ :: *
--------------------------- (K-ARROW)
Γ ⊢ T₁ → T₂ :: *

Γ, X<:T₁ ⊢ T₂ :: *
--------------------- (K-ALL)
Γ ⊢ ∀X<:T₁. T₂ :: *

### 类型等价

[S ≡ T]

T ≡ T (Q-REFL)

S ≡ T
T ≡ S (Q-SYMM)

S ≡ U   U ≡ T
S ≡ T (Q-TRANS)

S₁ ≡ T₁   S₂ ≡ T₂
S₁ → S₂ ≡ T₁ → T₂ (Q-ARROW)

S₁ ≡ T₁   S₂ ≡ T₂
∀X<:S₁.S₂ ≡ ∀X<:T₁.T₂ (Q-ALL)

ΛX<:K₁.S₂ ≡ ΛX<:K₁.T₂ (Q-ABS)

S₁ ≡ T₁   S₂ ≡ T₂
S₁ S₂ ≡ T₁ T₂ (Q-APP)

(ΛX:K₁.T₁ T₂) ≡ T₂ ≡ [X → T₂]T₁₂ (Q-APPABS)

### 子类型

[Γ ⊢ S <: T]

Γ ⊢ S <: U   Γ ⊢ U <: T
Γ ⊢ S <: T (S-TRANS)

Γ ⊢ S :: *
Γ ⊢ S <: Top (S-TOP)

Γ ⊢ T₁ <: S₁   Γ ⊢ S₂ <: T₂
Γ ⊢ S₁ → S₂ <: T₁ → T₂ (S-ARROW)

X<:T ∈ Γ
Γ ⊢ X <: T (S-TVAR)

Γ ⊢ U₁ :: K₁   Γ, X<:U₁ ⊢ S₂ <: T₂
Γ ⊢ ∀X<:U₁.S₂ <: ∀X<:U₁.T₂ (S-ALL)

Γ, X<:Top[K₁] ⊢ S₂ <: T₂
Γ ⊢ ΛX<:K₁.S₂ <: ΛX<:K₁.T₂ (S-ABS)

Γ ⊢ S₁ <: T₁
Γ ⊢ S₁ U <: T₁ U (S-APP)

Γ ⊢ S :: K   Γ ⊢ T :: K   S ≡ T
Γ ⊢ S <: T (S-EQ)

### 类型化

[Γ ⊢ t : T]

x:T ∈ Γ
Γ ⊢ x : T (T-VAR)

Γ ⊢ T₁ :: *   Γ, x:T₁ ⊢ t₂ : T₂
Γ ⊢ λx:T₁.t₂ : T₁ → T₂ (T-ABS)

Γ ⊢ t₁ : T₁₁ → T₁₂   Γ ⊢ t₂ : T₁₁
Γ ⊢ t₁ t₂ : T₁₂ (T-APP)

Γ, X<:T₁ ⊢ t₂ : T₂
Γ ⊢ ΛX<:T₁.t₂ : ∀X<:T₁.T₂ (T-TABS)

Γ ⊢ t₁ : ∀X<:T₁₁.T₁₂   Γ ⊢ T₂ <: T₁₁
Γ ⊢ t₁ [T₂] : [X → T₂]T₁₂ (T-TAPP)

Γ ⊢ t : S   Γ ⊢ S <: T   Γ ⊢ t :: *
Γ ⊢ t : T (T-SUB)

### 31.3 属性

关于 F^c_{<:} 的基本性质（包括归约过程中的类型保存、进展和最小类型化）的证明，对于（本系统的一个近亲）可以在本章开头引用的论文中找到。这些证明当然必须处理由子类型、有界量化和类型算子单独提出的所有问题。此外，当我们尝试定义子类型规则的替代性语法导向表示时，会出现一个重大的新复杂性：不仅类型变量规则可以在子类型推导中以本质方式与传递性结合使用（如我们在 28.3 中所见），类型等价（规则 S-Eq）与传递性结合使用也是如此。

例如，在上下文 Γ = X<:Top, F<:ΛY.Y 中，语句 Γ ⊢ F X <: X 可按如下方式证明（忽略种化）：

```
Γ ⊢ F <: ΛY.Y   S-TVAR
----------------------- S-APP
Γ ⊢ F X <: (ΛY.Y) X   Γ ⊢ (ΛY.Y) X <: X   S-EQ
--------------------------------------------- S-TRANS
Γ ⊢ F X <: X
```

此外，请注意，我们不能仅通过将所有类型表达式归约为其正规形式来绕过这种交互作用，因为表达式 F A 不是一个可约式——只有在子类型检查期间，变量 F 被提升到其上界 ΛY.Y 时，它才会变成一个可约式。解决方案是在子类型检查开始时一次性归约类型表达式，然后在提升操作期间根据需要重新归约。

### 31.4 注释

F^c_{<:} 背后的许多想法归功于 Cardelli，特别是他的论文“结构子类型与幂类型概念”（1988a）；将子类型关系扩展到类型算子的工作由 Cardelli (1990) 和 Mitchell (1990a) 发展。Cardelli 和 Longo (1991) 使用部分等价关系给出了一个早期语义模型。Compagnoni 和 Pierce (1996) 为带有交叉类型的 F^c_{<:} 扩展给出了一个模型。Bruce 和 Mitchell (1992) 给出了一个包含递归类型的更强大模型；一个相关模型可以在 Abadi 和 Cardelli (1996) 中找到。

此处给出的 F^c_{<:} 变体的基本元理论属性由 Pierce 和 Steffen (1994) 证明，并由 Compagnoni (1994) 独立证明（使用了一种更巧妙的证明技术，简化了主要论点之一）。Compagnoni 的技术也被 Abadi 和 Cardelli (1996) 用于一个带有其对象演算（而非 lambda-演算）作为核心语言的 $F^\omega_{<:}$ 变体。

类型算子之间子类型的逐点定义可以推广，以允许不同类型算子对不同参数的应用之间的子类型（F S <: G T），前提是我们细化种系统以跟踪类型算子的极性。我们说，如果 S <: T 总是蕴含 F S <: F T，则算子 F 是协变的；如果 S <: T 总是蕴含 F T <: F S，则 F 是逆变的。如果我们引入反映这些属性的两个新子类型规则

| 前提 | 结论 |
| :--- | :--- |
| $\Gamma \vdash S <: T$ F 是协变的 | $\Gamma \vdash F S <: F T$ |
| $\Gamma \vdash S <: T$ F 是逆变的 | $\Gamma \vdash F T <: F S$ |

那么（通过传递性）如果 F <: G、S <: T 且 G 是协变的，则 F S <: G T。为了使这一切正常工作，我们还需要用极性标记类型变量，并将高阶量词限制为仅范围于具有特定极性的算子。Cardelli (1990)、Steffen (1998) 和 Duggan 和 Compagnoni (1999) 已考虑过带有极性的 $F^\omega_{<:}$ 版本。

此处使用的 $F^\omega_{<:}$ 表示的另一种可能推广是将无界类型算子 $\lambda X<:K_1.T_2$ 推广到有界类型算子 $\lambda X<:T_1.T_2$。这是一个诱人的步骤，因为它与我们通过向 System F 添加子类型来形成 $F_{<:}$ 时将量词推广到有界量词的方式相吻合。另一方面，它在很大程度上使系统复杂化，因为我们还必须将种系统推广到包含像 $\forall X<:T_1.K_2$ 这样的种；这反过来在种化规则和子类型规则之间引入了相互依赖，需要大量工作来理清。参见 Compagnoni 和 Goguen (1997a; 1997b)。

带有依赖类型的 $F^\omega_{<:}$ 扩展已由 Chen 和 Longo (1996) 以及 Zwanenburg (1999) 研究。





## 32 案例研究：纯函数式对象

我们的最终案例研究继续开发存在性对象模型。该模型在 §24.2 中简要介绍，展示了如何将存在性包视为简单对象，并将这种抽象风格的属性与使用存在性来实现更传统的抽象数据类型进行了比较。在本章中，我们使用过去几章开发的工具（类型运算符和高阶子类型，加上我们在 §32.7 中引入的一个新特性：多态更新），将这些简单的存在性对象扩展为一组习惯用法，提供全功能面向对象编程的灵活性，包括类和继承。

### 32.1 简单对象

让我们先回顾 §24.2 中纯函数式 Counter 对象的类型：

```
Counter = {∃X, {state:X, methods:{get:X→Nat, inc:X→X}}};
```

此类型的元素是带有隐藏状态类型 X、类型为 X 的状态以及方法记录 {get:X→Nat, inc:X→X} 的包。

在本章的前几个部分中，我们将使用类型 {X→Nat} 作为所有对象的表示类型。（在 §32.8 中，我们将看到如何定义带有多个实例变量的对象，以及添加新实例变量的类。）当我们谈论内部状态类型时，将始终使用缩写 CounterR。

```
CounterR = {X→Nat};
```

计数器对象是 Counter 类型的一个元素，根据存在性引入规则（图 24-1 中的 T-Pack）定义。

本章中的示例是 Fc<:（图 31-1）的术语，带有记录（11-7）、数字（8-2）和多态更新（32-1）。相关的 OCaml 实现是 fullUpdate。

```
c = {*CounterR,
  {state = {x=5},
   methods = {get = λr:CounterR. r.x,
              inc = λr:CounterR. {x=succ(r.x)}}}} as Counter;
```

► c : Counter

调用 Counter 的方法涉及解包它，从其方法中选择适当的字段，并将其应用于状态，

```
sendget = λc:Counter.
let {X,body} = c in
body.methods.get(body.state);
```

► sendget : Counter → Nat

最后（在 inc 的情况下，它必须返回一个新对象，而不仅仅是一个裸数字），将结果重新打包成一个与原对象具有相同表示类型和方法的新对象。

```
sendinc = λc:Counter.
let {X,body} = c in
{*,
 (state = body.methods.inc(body.state),
  methods = body.methods)} as Counter;
```

► sendinc : Counter → Counter

这些基本函数可用于构建操作 Counter 对象的更复杂术语。

```
addthree = λc:Counter. sendinc (sendinc (sendinc c));
```

► addthree : Counter → Counter

### 32.2 子类型

这种对象的存在性编码的一个令人愉快的特性是，我们期望在对象类型之间出现的子类型包含直接遵循存在性和记录的子类型规则。要对此进行类型检查，请回顾（来自 26-3）存在性类型的子类型规则：

```
Γ ⊢ {∃X<:U1. S2} <: {∃X<:U2. T2} (S-SOME)
```

此规则立即告诉我们，如果我们定义一个比 Counter 具有更多方法的对象类型，例如，

- 1. 此处仅使用该规则的内核变体；不需要完整版本的功能。事实上，本章完全不需要有界存在性——我们所有存在性的边界都是 Top。

```
ResetCounter =
{∃X, {state:X, methods:{get: X→Nat, inc:X→X, reset:X→X}}};
```

那么它将是 Counter 的子类型，即 ResetCounter <: Counter。这意味着，如果我们定义一个重置计数器对象，

```
rc = {*CounterR,
 state = {x=0},
 methods = {get = λr:CounterR. r.x,
 inc = λr:CounterR. {x=succ(r.x)},
 reset = λr:CounterR. {x=0}}} as ResetCounter;
```

► rc : ResetCounter

我们可以使用子类型化将此对象传递给在 Counter 上定义的函数，例如 sendget、sendinc 和 addthree：

```
rc3 = addthree rc;
```

► rc3 : Counter

不过，请注意，这样做时我们会丢失类型信息：此处 rc3 的类型只是 Counter，而不是 ResetCounter。

### 32.3 有界量化

当然，正是由于子类型化而导致的这种信息丢失，才促使在第 26 章中引入了有界量化。然而，仅有界量化本身还不够——要对手头的问题有用，它需要配备一些额外的机制。

要了解原因，请注意，使用有界量化对 sendinc 类型的明显改进是 ∀C<:Counter. C→C。如果我们有这种类型的 sendinc，那么我们可以这样写 addthree：

```
addthree = ΛC:<:Counter. λc:C.
 sendinc [C] (sendinc [C] (sendinc [C] c));
```

► addthree : ∀C<:Counter. C→C

并将其应用于 rc 以获得类型为 ResetCounter 的结果。

```
rc3 = addthree [ResetCounter] rc;
```

► rc3 : ResetCounter

不幸的是，无法编写这样的函数——或者更确切地说，无法编写一个表现得如我们所愿并赋予其这种类型的函数。当然，我们可以编写一个属于此类型的恒等函数，

```
wrongsendinc = \C<:Counter. \c:C. c ;
```

► wrongsendinc : \C<:Counter. C→C

但是，如果我们尝试通过在前面添加有界类型抽象来改进上面的 sendinc 实际实现，我们会得到无法通过类型检查的东西。

```
sendinc =
\C<:Counter. \c:C.
let {X, body} = c in
{*X,
 {state = body.methods.inc(body.state),
 methods = body.methods}}
as C;
```

► Error: existential type expected

此处的问题在于最后一行。注释 as C 告诉类型检查器“为这里创建的包使用存在性类型 C”。但 C 不是存在性类型——它是一个类型变量。这不仅仅是我们定义的类型规则的一个愚蠢限制——例如，规则“不知道”每个存在性类型的子类型都是存在性类型的后果。恰恰相反，为包赋予类型 C 实际上是错误的。

```
{*X,
 {state = body.methods.inc(body.state),
 methods = body.methods}}
```

类型 C。例如，请注意，类型

```
{∃X, {state:X, methods:{get:X→Nat, inc:X→X}, junk:Bool}}
```

是 Counter 的子类型。但是上面的包当然不具有此类型：它缺少字段 junk。因此，对于 Counter 的任何子类型 C，上面 sendinc 的主体“实际上”具有类型 C 的情况并不成立，即使类型规则能够看出来。确实，可以证明（例如，通过诉诸 F<: 的指称模型——参见 Robinson 和 Tennent, 1988），在纯 F<: 中，形式为 ∀C<:T.C→C 的类型仅包含 C 的恒等函数。

已提出几种解决 F<: 这一缺陷的方法。一种可能性是从 F<: 转向 F2ω，并使用高阶有界量化为 sendinc 等函数提供更精细的类型。另一种可能性是保持类型 ∀C:<:Counter.C→C，但向语言添加可用于构建此类型的有趣成员的特性。最后一种可能性是简单地向语言添加引用。然而，我们在第 27 章中已经走过那条路；本章的目的是在纯函数式环境中实验可以实现什么——以及如何实现。

接下来的开发结合了这两种方法——F^ω 用于解决我们在前一节中注意到的关于对象类型量化的问题，以及一种用于多态记录更新的新原语（在 §32.7 中定义），用于解决在处理实例变量（§32.8）时出现的相关问题。

### 32.4 接口类型

使用类型运算符，我们可以将 Counter 表示为两个部分的组合

```
Counter = Object CounterM;
```

其中

```
CounterM = \R. {get: R→Nat, inc:R→R};
```

是类型 *=>* 的类型运算符，表示计数器对象的特定方法接口，而

```
Object = \M:*→*. {\exists X, {state:X, methods:M X}};
```

是类型 (*=>*)=>* 的类型运算符，捕获所有对象类型的共同结构。通过这种重新表述，我们实现了可变部分（方法接口，我们希望允许子类型化）与对象的固定骨架（存在性打包）以及状态和方法对（我们不希望允许子类型化，因为它会妨碍重新打包）的分离。

我们需要对类型运算符进行有界量化来实现这种分割，因为它允许我们从对象类型中提取方法接口，即使接口提到了存在性绑定的状态类型 X，方法是将方法接口本身抽象为 X。因此，接口成为一个“参数化参数”。这里的参数化迭代特性既体现在 Object 的种类中，也体现在应用 Object CounterM 简化的步骤中：首先，CounterM 被代入 Object 的主体，产生

```
{\exists X, {state:X, methods:(\R. {get: R→Nat, inc:R→R}) X}}
```





然后将 X 代入 CounterM 的主体，得到

```
{∃X, {state:X, methods:{get:X→Nat, inc:X→X}}}.
```

如果我们以同样的方式拆分 ResetCounter，

```
ResetCounterM = λR. {get: R→Nat, inc:R→R, reset:R→R};
ResetCounter = Object ResetCounterM;
```

那么我们不仅有

```
ResetCounter <: Counter
```

如前所述，还有

```
ResetCounterM <: CounterM
```

根据上述关于类型运算符之间子类型化的规则。也就是说，我们将对象类型分解为通用样板代码加上特定接口，这为我们提供了一种有意义的接口子类型化概念，它与完整对象类型之间的子类型关系是分离的。

接口子类型化与 Bruce 等人（1997）引入的匹配概念以及 Abadi 和 Cardelli（1995；1996）进一步研究的概念密切相关——无论是概念上还是技术上。

### 32.5 向对象发送消息

我们现在可以通过对 CounterM 的子接口（而非 Counter 的子类型）进行抽象，来修复 §32.3 中 sendinc 的损坏版本。

```
sendinc =
ΛM:<:CounterM. Λc:Object M.
let {X, b} = c in
{*X,
{state = b.methods.inc(b.state),
methods = b.methods}
as Object M;
```

+   ▶ sendinc : ∀M:<:CounterM. Object M → Object M

直观地讲，sendinc 的类型可以读作：“给我一个细化计数器接口的对象接口，然后给我一个具有该接口的对象，我将返回给你另一个具有相同接口的对象。”

#### 32.5.1 练习 [★]: 为什么这个 sendinc 是类型正确的，而之前的那个不是？

要调用计数器和可重置计数器对象的方法，我们使用适当的接口签名（CounterM 或 ResetCounterM）来实例化多态方法调用函数（假设 sendget 和 sendreset 已以类似方式定义）。

```
sendget [CounterM] (sendinc [CounterM] c);
▶ 6 : Nat
sendget [ResetCounterM]
(sendreset [ResetCounterM]
(sendinc [ResetCounterM] rc));
▶ 0 : Nat
```

### 32.5.2 练习 [推荐, **]: 定义 sendget 和 sendreset。

### 32.6 简单类

现在让我们考虑类，像第18章那样，从没有 self 的简单类开始。

在 §18.6 中，我们为命令式对象编码（其中对象是方法的记录）定义了一个简单类，即从状态到对象的函数——一种制造多个具有相同方法但每个都有新分配的一组实例变量的对象的方法。在本章中，一个对象不仅仅是方法的记录：它还包括一个表示类型和一个状态。另一方面，由于这是一个纯函数模型，每个方法都将状态作为参数（并在必要时返回一个具有更新状态的对象），因此我们不需要在对象创建时将状态传递给类。事实上，在这里的一个类——鉴于我们仍然假设所有对象都使用相同的表示类型——可以被视为仅仅是一个方法的记录，

```
counterClass =
{get = λr:CounterR. r.x,
 inc = λr:CounterR. {x=succ(r.x)}}
as {get:CounterR→Nat, inc:CounterR→CounterR};
▶ counterClass : {get:CounterR→Nat, inc:CounterR→CounterR}
```

或者，使用 CounterM 运算符以更简洁的方式编写注解：

```
counterClass =
{get = λr:CounterR. r.x,
 inc = λr:CounterR. {x=succ(r.x)}}
as CounterM CounterR;
```

+   ▶ counterClass : CounterM CounterR

我们通过为状态提供初始值并将此状态与方法（即类）打包成一个对象来构建此类类的实例。

```
c = {*CounterR,
 {state = {x=0},
 methods = counterClass}}
 as Counter;
```

+   ▶ c : Counter

定义子类仅仅是构建一个新的方法记录，并从先前定义的一个复制一些字段。

```
resetCounterClass =
  let super = counterClass in
  {get = super.get,
   inc = super.inc,
   reset = λr:CounterR. {x=0}}
  as ResetCounterM CounterR;
```

+   ▶ resetCounterClass : ResetCounterM CounterR

要将这些简单类推广到处理与第18章结尾处相同类型的示例，还需要两样东西：在子类中添加新实例变量的能力，以及对 self 的处理。接下来的两个部分解决了前者；§32.9 以对 self 的处理来结束本章。

### 32.7 多态更新

要向类添加实例变量，我们需要添加一种新机制——一种用于记录字段原地多态更新的原语，以及对记录类型的相应细化。需要这些功能是因为允许类之间的实例变量变化意味着使超类在其子类的实例变量上是多态的。让我们看看这是如何发生的。

假设我们想定义 resetCounterClass 的一个子类，添加一个保存计数器当前值的 backup 方法，并将 reset 的行为更改为恢复到这个保存的值而不是恒定的初始值。为了保存这个值，我们需要将状态类型从 {x:Nat} 扩展到 {x:Nat, old:Nat}。表示上的这种差异立即造成了一个技术困难。我们在定义 backupCounterClass 时重用来自 resetCounterClass 的 inc 方法的能力取决于该方法在两个类中的行为相同。但是，如果实例变量的集合不同，那么它的行为就不完全相同：ResetCounter 的 inc 期望一个类型为 {x:Nat} 的状态并返回相同类型的新状态，而 BackupCounter 的 inc 期望并生成类型为 {x:Nat, old:Nat} 的状态。

要解决这个困难，只需观察到 inc 方法实际上不需要知道状态类型是 {x:Nat} 还是 {x:Nat, old:Nat}，只需要知道状态包含一个名为 x 的实例变量。换句话说，我们可以通过给这两个方法都赋予类型 ∀X<:{x:Nat}. X→X 来统一它们。

现在，与 §32.3 中整个对象一样，状态也出现了同样的困难：在我们当前的语言中，类型 ∀X<:{x:Nat}. X→X 仅由恒等函数构成。同样，为了解决这个困难，我们需要一种允许更精确形式的有界量化的机制；在这里，最直接的机制是添加一种用于记录字段多态更新的原语。1 如果 r 是一个具有类型 T 的字段 x 的记录，而 t 是一个类型 T 的项，那么我们写 r.x=t 来表示“一个与 r 完全相同，只是其 x 字段具有值 t 的记录”。请注意，这是一种纯函数形式的更新操作——它不改变 r，而是制作一个具有不同 x 字段的副本。

使用这个记录更新原语，一个捕获 inc 方法体预期行为的函数可以大致写成如下：

```
f = \X<:{a:Nat}. \r:X. r <- a = succ(r.a);
```

然而，我们必须小心。更新运算符的一个天真类型规则将是：

```
Γ |- r : R   Γ |- t : T
-------------------------
Γ |- r <- l = t : R
```

但此规则是不健全的。例如，假设我们有：

```
s = {x={a=5,b=6},y=true};
```

由于 s : {x:{a:Nat,b:Nat},y:Bool}，且 {x:{a:Nat,b:Nat},y:Bool} <: {x:{a:Nat},y:Bool}，上述规则将允许我们推导

```
s <- x = {a=8} : {x:{a:Nat,b:Nat},y:Bool},
```

这将是错误的，因为 s <- x = {a=8} 归约为 {x={a=8},y=true}。

这个问题是由于在字段 x 上使用深度子类型化来推导 {x:{a:Nat,b:Nat},y:Bool} <: {x:{a:Nat}} 造成的。深度子类型化应该

2. 如前所述，实际上有几种实现类似效果的方法——通过引入不同的原语（其中一些在 §32.10 中列出），或通过使用多态性，如 Pierce and Turner (1994) 所示——这是一种记法更繁重但在理论上更基础的替代方案。这里使用的方法因其简单性以及与后续示例的自然契合性而被选中。

### 新语法形式

t ::= ... | { l_i = t_i }_{i \in 1..n} | t.l | t <- l = t
术语：
字段更新

T ::= ... | { l_i : T_i }_{i \in 1..n}
类型：
记录类型

l ::= # | omitted
不变（可更新）字段
协变（固定）字段
省略

### 新子类型化规则

Γ |- { l_i : T_i }_{i \in 1..n} <: { l_j : S_j }_{j \in 1..m} (S-RCDWIDTH)
对于每个 i，如果 i != #，则 Γ |- T_i <: S_i
Γ |- { l_i : T_i }_{i \in 1..n} <: { l_j : T_j }_{j \in 1..n} (S-RCDDEPTH)
Γ |- { ... l_i : S_i ... } <: { ... l_j : S_j ... } (S-RCDVARIANCE)

### 新求值规则

{ l_j }_{j \in J} = { l_j }_{j \in 1..n} - { l } \/ v
--> { t_j }_{j \in J=v} [ l_j \mapsto v_j ] { l_k \mapsto v_k }_{k \in 1..n} (E-UPDATEV)
{ l_i }_{i \in 1..n} = v_i [ l_i \mapsto l_j ] . l_j \downarrow v_j (E-PROJRCD)
t_j \downarrow t'_j
{ l_i }_{i \in 1..n} = v_i [ l_i \mapsto l_j ] , t_j \downarrow t'_j , l_k = t_k [ k \in 1..n } --> { l_i }_{i \in 1..n} = v_i [ l_i \mapsto l_j ] , t'_j \downarrow t'_j , l_k = t_k [ k \in 1..n } (E-RCD)

### 新类型规则

对于每个 i Γ |- t_i : T_i
Γ |- { l_i : t_i }_{i \in 1..n} : { l_i : T_i }_{i \in 1..n} (T-RCD)
Γ |- t : { l_i : T_i }_{i \in 1..n}
Γ |- t . l_j : T_j (T-PROJ)
Γ |- r : R   Γ |- R <: { # l_j : T_j }
Γ |- t : T_j
Γ |- r <- l_j = t : R (T-UPDATE)

图 32-1：多态更新





上面的函数 f 现在写作这样，

```
f = \X<:#{a:Nat}. \r:X. r.a = succ(r.a);
```

- f : ∀X<:#{a:Nat}. X -> X

并这样使用：

```
r = {#a=0, b=true};
f [{#a,Nat,b:Bool}] r;
```

- {#a=1, b=true} : {#a:Nat, b:Bool}

更新操作的健全性建立在关于细化子类型关系的以下观察之上：

#### 32.7.1. 事实：如果 |- R <: {#l:T1}，则 R = {...#l:R1,...}，且 |- R1 <: T1 以及 |- T1 <: R1。□

### 32.7.2. 练习 [推荐，****]：这个演算是否满足最小类型属性？如果是，请证明。如果不是，请找到一种修复方法。□

### 32.8 添加实例变量

使用上一节的特性，我们可以编写一个关于内部状态类型具有多态性的 counterClass。

```
CounterR = {#x:Nat};
```

```
counterClass =
ΛR<:CounterR.
{get = \s:R. s.x,
inc = \s:R. s.x = succ(s.x)}
as CounterR R;
```

- counterClass : ∀R<:CounterR. CounterM R

要从新的 counterClass 构建一个对象，我们只需将 CounterR 作为表示类型提供：

```
c = {*CounterR,
state = {#x=0},
methods = counterClass [CounterR]}
as Object CounterM;
```

- c : Counter

请注意，从新类构建的对象具有与上面相同的类型 Counter = Object CounterM：对实例变量处理的更改完全是类内部的事。上面的方法调用函数也可以用于从新类实例化的对象。

我们可以用同样的风格编写 resetCounterClass。

```
resetCounterClass =
\R<:CounterR.
let super = counterClass [R] in
{ get = super.get,
inc = super.inc,
reset = \s:R. s.x = 0}
as ResetCounterM R;
```

- resetCounterClass : ∀R<:CounterR. ResetCounterM R

最后，我们可以编写 backupCounterClass，这次是对 BackupCounterR 的子类型进行抽象（这正是整个练习的要点）。

```
BackupCounterM = \R.
{get: R -> Nat, inc=R->R, reset=R->R, backup=R->R};
BackupCounterR = {#x:Nat,#old:Nat};
backupCounterClass =
\R<:BackupCounterR.
let super = resetCounterClass [R] in
{ get = super.get,
inc = super.inc,
reset = \s:R. s.x = s.old,
backup = \s:R. s.old = s.x}
as BackupCounterM R;
```

- backupCounterClass : ∀R<:BackupCounterR. BackupCounterM R

### 32.9 带有“Self”的类

在第18.9节中，我们了解了如何扩展命令式类，添加一种机制，使类的方法可以相互递归引用。这种扩展在纯函数式环境中也有意义。

我们首先通过对同一表示类型 R 适合的方法集合 self 来抽象 counterClass。

```
counterClass =
\R<:CounterR.
\self: Unit->CounterM R.
\_ :Unit.
{ get = \s:R. s.x,
inc = \s:R. s.x = succ(s.x)}
as CounterM R;
```

如同在第18.9节中，传递给类的 Unit 参数用于在创建对象方法的 fix 操作期间推迟求值。self 的类型包含一个匹配的 Unit 抽象。

要从这个类构建一个对象，我们取函数 counterClass 的不动点，并将其应用于 unit。

```
c = {*CounterR,
state = {#x=0},
methods = fix (counterClass [CounterR]) unit}
as Object CounterM;
```

- c : Counter

我们接下来定义一个提供 set 操作的子类，其接口如下：

```
SetCounterM = λR. {get: R→Nat, set:R→Nat→R, inc:R→R};
```

setCounterClass 的实现定义了一个 set 方法，并在其实现 inc 方法时使用来自 self 的 set 和 get 方法：

```
setCounterClass =
  λR<:CounterR.
  λself: Unit→SetCounterM R.
  \_:Unit.
    let super = counterClass [R] self unit in
    {get = super.get,
     set = \s:R. \m:Nat. s.x = n,
     inc = \s:R. (self unit).set s (succ((self unit).get s))}
    as SetCounterM R;
```

最后，将本章的所有机制结合起来，我们可以构建一个带计数功能的计数器的子类，其 set 操作会计算被调用的次数。

```
InstrCounterM = λR. {get: R→Nat, set:R→Nat→R, inc:R→R, accesses:R→Nat};
```

```
InstrCounterR = {#x:Nat,#count:Nat};
```

```
instrCounterClass =
  λR<:InstrCounterR.
  λself: Unit→InstrCounterM R.
  \_:Unit.
    let super = setCounterClass [R] self unit in
    {get = super.get,
    set = \s:R. \n:Nat.
        let r = super.set s n in
        r.count = succ(r.count),
        inc = super.inc,
        accesses = \s:R. s.count}
    as InstrCounterM R;
```

请注意，对 inc 的调用也计入访问次数，因为 inc 是通过 self 的 set 方法实现的。

为了总结，让我们构建一个带计数功能的计数器对象并向其发送一些消息。

```
ic = {*InstrCounterR,
    state = {#x=0,#count=0},
    methods = fix (instrCounterClass [InstrCounterR]) unit}
    as Object InstrCounterM;
```

- ic : Object InstrCounterM

```
sendaccesses [InstrCounterM] (sendinc [InstrCounterM] ic);
```

- 1 : Nat

#### 32.9.1 练习（推荐，***）：定义一个 instrCounterClass 的子类，添加 backup 和 reset 方法。

### 32.10 注释

在类型 lambda 演算中，对象的第一种“纯函数式”解释基于递归定义的记录；它由 Cardelli (1984) 引入，并由 Kamin 和 Reddy (Reddy, 1988; Kamin and Reddy, 1994)、Cook 和 Palsberg (1989) 以及 Mitchell (1990a) 研究了许多变体。在其无类型形式中，该模型被相当有效地用于无类型面向对象语言的指称语义。在其类型形式中，它被用于对单个面向对象示例进行编码，但导致了对类型面向对象语言进行统一解释的困难。在这个方向上最成功的努力是由 Cook 及其同事 (Cook, Hill, and Canning, 1990; Canning, Cook, Hill, and Olthoff, 1989a; Canning, Cook, Hill, Olthoff, and Mitchell, 1989b) 完成的。

Pierce 和 Turner (1994) 引入了一种仅依赖于带有存在类型但无递归类型的类型系统的编码。这促使 Hofmann 和 Pierce (1995b) 得出了函数演算中对象的第一种统一的、类型驱动的解释。在同一次会议上，Bruce 提交了一篇论文 (1994)，关于函数式面向对象语言的语义。这种语义最初被呈现为直接映射到 \(\text{F}_\omega^{\text{<:}}\) 的指称模型，但最近已被重新表述为一种既依赖存在类型又依赖递归类型的对象编码。与此同时，Abadi 和 Cardelli 因对在 lambda 演算中编码对象的困难感到沮丧，引入了一种原始对象演算 (1996)。然而，后来 Abadi、Cardelli 和 Viswanathan (1996) 发现了一种将该对象演算用边界存在类型和递归类型进行忠实编码的方法。这些发展由 Bruce et al. (1999) 和 Abadi 和 Cardelli (1996) 进行了综述。

本章中的对象编码已由 Compagnoni 和 Pierce (1996) 扩展为包含 *多重继承*—即具有多个超类的类。关键的技术思想是将 \(\text{F}_\omega^{\text{<:}}\) 扩展为 *交叉类型* (第15.7节)。

已有许多提案来解决我们在第23.2节中观察到的纯二阶有界量化的缺陷。除了本章中看到的两种之外——高阶有界量化和多态记录更新原语——还有几种其他风格的多态记录更新 (Cardelli and Mitchell, 1991; Cardelli, 1992; Fisher and Mitchell, 1996; Poll, 1996)，以及用于递归类型的 *结构展开* (Abadi and Cardelli, 1996)、*正子类型化* (Hofmann and Pierce, 1995a)、用于存在类型的 *多态重打包* (Pierce, 1996) 和 *类型析构器* (Hofmann and Pierce, 1998)。

另一种基于 *行变量多态* 的方法已由 Wand (1987, 1988, 1989b)、Rémy (1990, 1989, 1992)、Vouillon (2000, 2001) 等人开发，并构成了 OCaml 面向对象特性的基础 (Rémy and Vouillon, 1998)。





## 附录

### A 精选习题解答

3.2.4 SOLUTION: \(|S_{i+1}| = |S_i|^3 + |S_i| \times 3 + 3\), and \(|S_0| = 0\). So \(|S_3| = 59439\).

3.2.5 SOLUTION: A straightforward inductive proof does the trick. When \(i = 0\), there is nothing to prove. Next, supposing that \(i = j + 1\), for some \(j \ge 0\), and that \(S_j \subseteq S_i\), we must show that \(S_i \subseteq S_{i+1}\)--that is, for any term \(t \in S_i\), we must show \(t \in S_{i+1}\). So suppose we have \(t \in S_i\). By the definition of \(S_i\) as the union of three sets, we know that \(t\) must have one of three forms:

- 1. \(t \in \{\text{true}, \text{false}, 0\}\). In this case, we obviously have \(t \in S_{i+1}\), by the definition of \(S_{i+1}\).
- 2. \(t = \text{succ } t_1\), \(\text{pred } t_1\), or \(\text{iszero } t_1\), where \(t_1 \in S_j\). Since \(S_j \subseteq S_i\) by the induction hypothesis, we have \(t_1 \in S_i\), so \(t \in S_{i+1}\) by definition of \(S_{i+1}\).
- 3. \(t = \text{if } t_1 \text{ then } t_2 \text{ else } t_3\), where \(t_1, t_2, t_3 \in S_j\). Again, since \(S_j \subseteq S_i\) by the induction hypothesis, we have \(t \in S_{i+1}\), by the definition of \(S_{i+1}\).

3.3.4 SOLUTION: (We give the argument just for the depth-induction principle; the others are similar.) We are told that, for each term \(s\), if \(P(r)\) for all \(r\) with smaller depth than \(s\), then \(P(s)\); we must now prove that \(P(s)\) holds for all \(s\). Define a new predicate \(Q\) on natural numbers as follows:

```
\(Q(n) = \forall s \text{ with } \text{depth}(s) = n. P(s)\)
```

Now use natural number induction (2.4.2) to prove that \(Q(n)\) holds for all \(n\).

3.5.5 Solution: Suppose \(P\) is a predicate on derivations of evaluation statements. If, for each derivation \(D\), given \(P(C)\) for all immediate subderivations \(C\) we can show \(P(D)\), then \(P(D)\) holds for all \(D\).

### 3.5.10 SOLUTION:

```
t → t'
───────
t →* t'

t →* t

t →* t'   t' → t''
─────────────────
   t →* t''

t →* t'
```

3.5.13 SOLUTION: (1) 3.5.4 and 3.5.11 fail. 3.5.7, 3.5.8, and 3.5.12 remain valid. (2) Now just 3.5.4 fails; the rest remain valid. The interesting fact in the second part is that, even though single-step evaluation becomes nondeterministic in the presence of this rule, the final results of multi-step evaluation are still deterministic: all roads lead to Rome. Indeed, a rigorous proof of this fact is not very hard, though it is not trivial as before. The main observation is that the single-step evaluation relation has the so-called diamond property:

### A.1 LEMMA [DIAMOND PROPERTY]: if r → s and r → t, with s ≠ t, then there is some term u such that s → u and t → u.

Proof: From the evaluation rules, it is clear that this situation can arise only when r has the form if r1 then r2 else r3. We proceed by induction on the pair of derivations used to derive r → s and r → t, with a case analysis on the final rules in both derivations.

### Case i: Suppose r → s by E-IFTRUE and r → t by E-FUNNY2. Then, from the forms of these rules, we know that s = r2 and that t = if true then r2' else r3, where r2 → r2'. But then choosing u = r2' gives us what we need, since we know that s → r2' and we can see that t → r2' by E-IFTRUE.

### Case ii: Suppose the final rule in the derivations of both r → s and r → t is E-IF. By the form of E-IF, we know s must have the form if r1' then r2 else r3 and t must have the form if r1' then r2 else r3, where r1 → r1' and r1 → r1'. But then, by the induction hypothesis, there is some term r1'' with r1 → r1'' and r1' → r1''. We can complete the argument for this case by taking u = if r1'' then r2 else r3 and observing that s → u and t → u by E-IF.

The arguments for the other cases are similar.

The proof of uniqueness of results now follows by a straightforward “diagram chase.” Suppose that r →* s and r →* t.

![](img/98337557cb307c5c7d8819675d41a501_518_0.png)

Then we can use Lemma A.1 to "pull together" s1 and t1

![](img/98337557cb307c5c7d8819675d41a501_518_1.png)

then use it to pull together s2 and u2 and again to pull together u2 and t2

![](img/98337557cb307c5c7d8819675d41a501_518_2.png)

and so on until we have pulled together s and t, building a complete large diamond out of individual single-step diamonds.

It follows that, if r can be evaluated to v and to w, then they must be the same (they are both normal forms, so the only way they can evaluate to the same thing is to start out the same).

### 3.5.14 Solution: By induction on the structure of t.

### Case: t is a value

Since every value is in normal form, this case cannot occur.

### Case: t = succ t1

Looking at the evaluation rules, we find that only the rule E-SuccC could possibly be used to derive t → t′ and t → t′′ (all the other rules have left-hand sides whose outermost constructor is something other than succ). So there must be two subderivations with conclusions of the form t1 → t1′ and t1 → t1′′. By the induction hypothesis (which applies because t1 is a subterm of t), we obtain t1′ = t1′′. But then succ t1′ = succ t1′′, as required.

### Case: t = pred t1

Here there are three evaluation rules (E-Pred, E-PredZero, and E-PredSucc) that might have been used to reduce t to t′ and t′′. Notice, however, that these rules do not overlap: if t matches the left-hand side of one rule, then it definitely does not match the left-hand side of the others. For example, if t matches E-Pred, then t1 is definitely not a value, in particular not 0 or succ v.) This tells us that the same rule must have been used to derive t → t′ and t → t′′. If that rule was E-Pred, then we use the induction hypothesis as in the previous case. If it was E-PredZero or E-PredSucc, then the result is immediate.

### Case: Other cases

Similar.

### 3.5.16 SOLUTION: Let us use the metatable t to range over the new set of terms extended with wrong (including all terms with wrong as a subphrase), and g to range over the original set of "good" terms that do not involve wrong. Write t →w t′ for the new evaluation relation augmented with wrong transitions, and g →o g′ for the original form of evaluation. Now, the claim that the two treatments agree can be formulated precisely as follows: any (original) term whose evaluation gets stuck in the original semantics will evaluate to wrong in the new semantics, and vice versa. Formally:

### A.2 PROPOSITION: For all original terms g, (g →o g′, where g′ is stuck) iff (g →w wrong).

To prove this, we proceed in several steps. First, we remark that the new transitions we have added do not invalidate Theorem 3.5.14.

### A.3 LEMMA: The augmented evaluation relation is deterministic.

This means that whenever g can take a single step to g′ in the original semantics, it can also step to g′ in the augmented semantics, and furthermore that g′ is the only term g can step to in the new semantics.

Next, we show that a term that is (already) stuck in the original semantics will always evaluate to wrong in the augmented semantics.

### A.4 LEMMA: If g is stuck then g \xrightarrow{w}^* wrong.

Proof: By induction on the structure of g.

### Case: g = true, false, or 0

Can't happen (we assumed that g is stuck).

### Case: g = if g1 then g2 else g3

Since g is stuck, g1 must be in normal form (or else E-IF would apply). Clearly, g1 cannot be true or false (otherwise one of E-IFTRUE or E-IFFALSE would apply and g would not be stuck). Consider the remaining cases:

### Subcase: g1 = if g11 then g12 else g13

Since g1 is in normal form and obviously not a value, it is stuck. The induction hypothesis tells us that g1 \xrightarrow{w}^* wrong. From this, we can construct a derivation of g \xrightarrow{w}^* if wrong then g2 else g3. Adding a final instance of rule E-IF-WRONG yields g \xrightarrow{w}^* wrong, as required.

### Subcase: g1 = succ g11

If g11 is a numeric value, then g1 is a badbool and rule E-IF-WRONG immediately yields g \xrightarrow{w}^* wrong. Otherwise, by definition g1 is stuck, and the induction hypothesis tells us that g11 \xrightarrow{w}^* wrong. From this derivation, we construct a derivation of g \xrightarrow{w}^* succ wrong. Adding a final instance of rule E-SUCC-WRONG yields g \xrightarrow{w}^* wrong.

Other subcases: Similar.

### Case: g = succ g1

Since g is stuck, we know (from the definition of values) that g1 must be in normal form and not a numeric value. There are two possibilities: either g1 is true or false, or else g1 itself is not a value, hence stuck. In the first case, rule E-SUCC-WRONG immediately yields g \xrightarrow{w}^* wrong; in the second case, the induction hypothesis gives us g1 \xrightarrow{w}^* wrong and we proceed as before.

Other cases: Similar.

Lemmas A.3 and A.4 together give us the “only if” (=>) half of Proposition A.2. For the other half, we need to show that a term that is “about to go wrong” in the augmented semantics is stuck in the original semantics.





### A.5 引理: 如果 g \xrightarrow{w} t 在扩展语义中，且 t 包含错误作为子项，则 g 在原始语义中卡住。

证明：对（扩展的）求值推导进行简单归纳。

将此与引理 A.3 结合，得到命题 A.2 中“当且仅当”（⇐⇒）的一半，至此完成。

### 3.5.17 解答: 我们在命题 A.7 和 A.9 中分别证明“当且仅当”的两个方向。在每种情况下，我们首先从一个技术性引理入手，建立多步（小步）求值的一些有用属性。

### A.6 引理: 如果 t1 \dashrightarrow* t'1，则 if t1 then t2 else t3 \dashrightarrow* if t'1 then t2 else t3（其他项构造符亦然）。

证明：简单归纳。

### A.7 命题: 如果 t \Downarrow v，则 t \dashrightarrow* v。

证明：对 t \Downarrow v 的推导进行归纳，并对所用的最终规则进行情况分析。

情况 B-VALUE: t = v 立即成立。

情况 B-IFTRUE: t = if t1 then t2 else t3 t1 \Downarrow true t2 \Downarrow v

根据归纳假设，t1 \dashrightarrow* true。根据引理 A.6，if t1 then t2 else t3 \dashrightarrow* if true then t2 else t3。

根据 E-IFTRUE，if true then t2 else t3 \dashrightarrow t2。根据归纳假设，t2 \dashrightarrow* v。结果则由 \dashrightarrow* 的传递性得出。

其他情况类似。

### A.8 引理: 如果 if t1 then t2 else t3 \dashrightarrow* v，则要么 t1 \dashrightarrow* true 且 t2 \dashrightarrow* v，要么 t1 \dashrightarrow* false 且 t3 \dashrightarrow* v。此外，t1 与 t2 或 t3 的求值序列严格短于给定的求值序列。（其他项构造符亦然。）

证明：对给定求值序列的长度进行归纳。由于条件不是值，求值至少要进行一步。对该步中所用的最终规则进行情况分析（注意它必须是 IF 规则之一）。

情况 E-IF: if t1 then t2 else t3 -> if t1' then t2 else t3 ->* v
t1 -> t1'

根据归纳假设，要么 t1 ->* true 且 t2 ->* v，要么 t1 ->* false 且 t3 ->* v。将初始步骤 t1 -> t1' 加到 t1 ->* true 或 t1 ->* false 的推导中，即可得到所需结果。很容易检查得到的求值序列比原序列短。

情况 E-IF.TRUE: if true then t2 else t3 -> t2 ->* v
立即成立。

情况 E-IF.FALSE: if false then t2 else t3 -> t3 ->* v
立即成立。

### A.9 命题: 如果 t \dashrightarrow* v，则 t \Downarrow v。

证明：对给定推导中 t \dashrightarrow* v 的小步求值步数进行归纳。

如果 t \dashrightarrow* v 用 0 步，则 t = v，结果由 B-VALUE 得出。否则，对 t 的形式进行情况分析。

情况: t = if t1 then t2 else t3

根据引理 A.8，要么 (1) t1 \dashrightarrow* true 且 t2 \dashrightarrow* v，要么 (2) t1 \dashrightarrow* false 且 t3 \dashrightarrow* v。两种情况的论证类似，因此假设我们有情况 (1)。引理 A.8 还告诉我们，t1 \dashrightarrow* true 和 t2 \dashrightarrow* v 的求值序列比给定的 t 的求值序列短，因此归纳假设适用，得出 t1 \Downarrow true 和 t2 \Downarrow v。由此，我们可以使用规则 B-IFTRUE 推导出 t \Downarrow v。

其他项构造符的情况类似。

### 4.2.1 解答: 每次 eval 调用自身时，都会向调用栈添加一个 try 处理器。由于求值的每一步都有一次递归调用，栈最终会溢出。本质上，将 eval 的递归调用包装在 try 中意味着它不是尾调用，尽管看起来像。eval 的更好（但可读性较差）版本如下：

```
let rec eval t =
 let t'opt = try (eval t) with NoRuleApplies -> None in
 match t'opt with
 | Some(t') -> eval t'
 | None -> t
```

### 5.2.1 解答:

```
or = \ab. \bc. b tru c;
not = \ab. b fls tru;
```

### 5.2.2 解答:

```
scc2 = \n. \s. \z. n (s z);
```

### 5.2.3 解答:

```
times2 = \n. \m. \s. \z. m (n s) z;
```

或者，更紧凑地：

```
times3 = \n. \m. \s. m (n s);
```

### 5.2.4 解答: 同样，做法不止一种：

```
power1 = \n. \m. m (times n) c;
power2 = \n. \m. m n;
```

### 5.2.5 解答:

```
subtract1 = \n. \m. n prd m;
```

### 5.2.6 解答:

求值 prd c_n 需要 O(n) 步，因为 prd 使用 n 构造一个由 n 对数字组成的序列，然后选择序列中最后一对的第一个分量。

### 5.2.7 解答: 这是一个简单的：

```
equal = \n. \m.
and (iszero (m prd n))
(iszero (n prd m));
```

### 5.2.8 解答: 这是我想到的解法：

```
nil = \c. \n. n;
cons = \h. \t. \c. \n. h (t c n);
head = \l. l (\h.\t.h) fls;
tail = \l.
fst (l (\x. \p. pair (snd p) (cons x (snd p)))
(pair nil nil));
isnil = \l. l (\h.\t.fls) tru;
```

这是一种相当不同的方法：

```
nil = pair tru tru;
cons = \h. \t. pair fls (pair h t);
head = \z. fst (snd z);
tail = \z. snd (snd z);
isnil = fst;
```

### 5.2.9 解答: 我们使用 if 而不是 test，以防止条件的两个分支始终都被求值，这会导致 factorial 发散。为了在使用 test 时防止这种发散，我们需要通过将两个分支包装在虚拟 lambda 抽象中来保护它们。由于抽象是值，我们的按值求值策略不会查看其内部，而是将它们原样传递给 test，test 选择其中一个并将其返回。然后我们将整个 test 表达式应用于一个虚拟参数（例如 c0），以强制求值所选分支。

```
ff = \f. \n.
  test
    (iszero n) (\x. c1) (\x. (times n (f (prd n)))) c0;
factorial = fix ff;
equal c1 (factorial c3);
```

> (\x. \y. y)

### 5.2.10 解答: 这是一个完成该任务的递归函数：

```
cn = \f. \m. if iszero m then c0 else scc (f (pred m));
churchnat = fix cn;
```

快速测试证明它有效：

equal (churchnat 4) c4;

> (\x. \y. y)

### 5.2.11 解答:

```
ff = \f. \l.
  test (isnil l)
    (\x. c0) (\x. (plus (head l) (f (tail l)))) c0;
sumlist = fix ff;
```

l = cons c2 (cons c4 (cons c1 nil));
equal (sumlist l) c7;

> (\x. \y. x)

当然，列表求和函数也可以不使用 fix 来编写：

sumlist' = \l. l plus c0;
equal (sumlist' l) c7;

> (\x. \y. x)

### 5.3.3 解答: 对 t 的大小进行归纳。假设比 t 小的项都满足所需属性，我们必须证明 t 本身也满足；如果成功，我们可以得出该属性对所有 t 都成立。需要考虑三种情况：

情况: t = x
立即成立: |FV(t)| = |{x}| = 1 = size(t).

情况: t = \lambda x. t_1
根据归纳假设，|FV(t_1)| <= size(t_1)。我们现在按如下方式计算:
|FV(t)| = |FV(t_1) \setminus {x}| <= |FV(t_1)| <= size(t_1) < size(t).

情况: t = t_1 t_2
根据归纳假设，|FV(t_1)| <= size(t_1) 且 |FV(t_2)| <= size(t_2)。我们现在按如下方式计算: |FV(t)| = |FV(t_1) \cup FV(t_2)| <= |FV(t_1)| + |FV(t_2)| <= size(t_1) + size(t_2) < size(t).

### 5.3.6 解答: 对于完全（非确定性）beta-归约，规则如下：

```
t_1 \to t'_1
-------------
t_1 t_2 \to t'_1 t_2 (E-APP1)

t_2 \to t'_2
-------------
t_1 t_2 \to t_1 t'_2 (E-APP2)

(\lambda x. t_{12}) t_2 \to [x \to t_2]t_{12} (E-APPABS)
```

（注意，未使用值的语法范畴。）

对于正则序策略，编写规则的一种方法是

```
na_1 \to na'_1
-------------
na_1 t_2 \to na'_1 t_2 (E-APP1)

t_2 \to t'_2
-------------
nanf_1 t_2 \to nanf_1 t'_2 (E-APP2)

t_1 \to t'_1
-------------
\lambda x. t_1 \to \lambda x. t'_1 (E-ABS)

(\lambda x. t_{12}) t_2 \to [x \to t_2]t_{12} (E-APPABS)
```

其中，正规式、非抽象正规式和非抽象的语法范畴定义如下：

- nf ::=
  - \lambda x. nf
  - nanf

- 正规式:

- nanf ::=
  - x
  - nanf nf

- 非抽象正规式:

- 非抽象:
  - x
  - t1 t2

（与其他定义相比，这个定义有点笨拙。正则序归约通常通过这样一句话来定义：“它类似于完全 beta-归约，只不过总是优先选择最左端、最外层的可归约式。”）

惰性策略将值定义为任意抽象——与按值求值相同。求值规则如下：

```
t1 → t1′
───────── (E-APP1)
t1 t2 → t1′ t2

(λx. t12) t2 → [x → t2]t12 (E-APPABS)
```

### 5.3.8 解答:

```
λx. t ↦ λx. t

t1 ↓ λx. t12   t2 ↓ v2   [x → v2]t12 ↓ t′
─────────────────────────────────────────
        t1 t2 ↓ t′
```

### 6.1.1 解答:

```
c0 = λ. λ. 0;
c2 = λ. λ. 1 (1 0);
plus = λ. λ. λ. λ. 3 1 (2 0 1);
fix = λ. λ. 1 (λ. 1 (1 0)) (λ. 1 (λ. (1 1) 0));
foo = (λ. (λ. 0)) (λ. 0);
```

### 6.1.5 解答:

这两个函数可以定义如下：

```
removenamesS(x) = the index of the rightmost x in Γ
removenamesSx(λx. t1) = λ. removenamesSx,t1(t1)
removenamesS(t1 t2) = removenamesS,x(t1) removenamesS,x(t2)

restorenamesS(k) = the kth name in Γ
restorenamesS(λx. t1) = λx. restorenamesS,x(t1)
                     where x is the first name not in dom(Γ)
restorenamesS(t1 t2) = restorenamesS,x(t1) restorenamesS,x(t2)
```

removenames 和 restorenames 的所需属性通过对项进行简单的结构归纳来证明。

### 6.2.2 解答:

- 1. λ. λ. 1 (0 4)
- 2. λ. 0 3 (λ. 0 1 4)





## 6.2.5 解答:

```
[0 ↦ 1] (0 (λ a. λ 2)) = 1 (λ . λ 3)
i.e., a (λ x. λ y. a)
[0 ↦ 1] (λ 2) [0 (λ 1)] = (1 (λ 2)) (λ 2 (λ 3)))
i.e., (a (λ z . a)) (λ x . (a (λ z . a))))
[0 ↦ 1] (λ . 0 2) = λ 0 2
i.e., λ b . b a
[0 ↦ 1] (λ . 1 0) = λ 2 0
i.e., λ a' . a a'
```

## 6.2.8 解答：如果 Γ 是命名上下文，则写 Γ(x) 为 x 在 Γ 中的索引，从右侧开始计数。现在，我们想要的属性是

```
removenames_Γ(x ↦ s|t) = [Γ(x) ↦ removenames_Γ(s)](removenames_Γ(t)).
```

证明通过对 t 进行归纳，使用定义 5.3.5 和 6.2.4、一些简单计算，以及关于 removenames 和项上其他基本操作的一些简单引理。惯例 5.3.4 在抽象情况中起着关键作用。

## 6.3.1 解答：索引变为负数的唯一方式是，编号为 0 的变量实际上出现在我们要移位的项中任何位置。但这不可能发生，因为我们刚刚对变量 0 进行了替换（并且我们替换给变量 0 的项已经上移过了，因此它显然不包含任何编号为 0 的变量的实例）。

## 6.3.2 解答：关于使用索引和层级的表示法等价性的证明，可以在 Lescanne 和 Rouyer-Degli (1995) 中找到。De Bruijn 层级也由 de Bruijn (1972) 和 Filinski (1999, 第 5.2 节) 讨论过。

## 6.3.5 解答：不是：删除此规则会破坏进展属性。如果我们确实反对定义 0 的前驱，我们需要以另一种方式处理它——例如，如果程序尝试这样做，则引发异常（第 14 章），或者细化 pred 的类型，以明确它只能合法地应用于严格正数，也许可以使用交叉类型（§15.7）或依赖类型（§30.5）。

## 6.3.6 解答：这里有一个反例：项 (if false then true else 0) 类型不正确，但求值结果为类型正确的项 0。

## 6.3.7 解答：大步语义的类型保存属性与我们为小步语义给出的属性类似：如果一个类型正确的项求值为某个最终值，那么该值与原始项具有相同的类型。证明与我们给出的证明类似。另一方面，进展属性现在提出了一个更强的主张：它说每个类型正确的项都可以求值为某个最终值——也就是说，求值在类型正确的项上总是终止。对于算术表达式，情况确实如此，但对于更有趣的语言（例如涉及一般递归的语言——参见 §11.11），这通常不成立。对于这类语言，我们根本 *没有* 进展属性：实际上，无法区分到达错误状态和未能终止。这是语言理论家通常偏好小步风格的原因之一。

另一种选择是给出带有显式错误转换的大步语义，风格类似于练习 8.3.8。这种风格例如被 Abadi 和 Cardelli 用于其对象演算的操作语义（Abadi 和 Cardelli, 1996, 第 87 页）。

## 8.3.8 解答：在扩展语义中根本没有卡住状态——每个非值项要么以通常方式求值为另一项，要么显式地转到 wrong（当然，这必须 *被证明*）——因此进展属性是平凡的。另一方面，主体归约定理现在告诉我们更多。由于 wrong 没有类型，说一个类型正确的项只能求值为另一个类型正确的项，特别是告诉我们，类型正确的项不能走一步到 wrong。实际上，旧进展定理的证明成为新保存证明的一部分。

## 9.2.1 解答：因为类型表达式的集合是空的（类型语法中没有基础情况）。

## 9.2.3 解答：这样的上下文之一是

```
Γ = f:Bool→Bool→Bool, x:Bool, y:Bool.
```

一般来说，任何形式为

```
Γ = f:S→T→Bool, x:S, y:T
```

的上下文，其中 S 和 T 是任意类型，都能胜任。这种推理是第 22 章中开发的 *类型重构* 算法的核心。

## 9.4.1 解答：T-TRUE 和 T-FALSE 是引入规则。T-IF 是消除规则。T-ZERO 和 T-SUCC 是引入规则。T-PRED 和 T-ISZERO 是消除规则。判断 succ 和 pred 是引入形式还是消除形式需要稍加思考，因为它们既可以被视为创建数字，也可以被视为使用数字。关键观察是，当 pred 和 succ 相遇时，它们构成一个可约式。iszero 也是如此。

## 9.3.2 解答：假设，为了矛盾，项 x x 确实有一个类型 T。那么，根据反演引理，左子项 (x) 必须具有类型 T1 → T2，右子项（也是 x）必须具有类型 T1。使用反演引理的各种情况，我们发现 x:T1 → T2 和 x:T1 必须都来自 Γ 中的假设。由于 Γ 中 x 只能有一个绑定，这意味着 T1 → T2 = T1。但这意味着 size(T1) 严格大于 size(T1 → T2)，这是不可能的，因此我们得到了矛盾。

注意，如果允许类型无限大，那么我们可以构造方程 T1 → T2 = T1 的一个解。我们将在第 20 章中详细讨论这一点。

## 9.3.3 解答：假设 Γ ⊢ t : S 且 Γ ⊢ t : T。我们通过对 Γ ⊢ t : T 的推导进行归纳，证明 S = T。

### 情况 T-VAR:
t = x
且 x:T 在 Γ 中

根据反演引理（9.3.1）的情况 (1)，任何 Γ ⊢ t : S 的推导的最后规则也必须是 T-VAR，且 S = T。

### 情况 T-ABS:
t = λ y:T2. t1
T = T2 → T1
Γ, y:T2 ⊢ t1 : T1

根据反演引理的情况 (2)，任何 Γ ⊢ t : S 的推导的最后规则也必须是 T-ABS，且该推导必须有一个子推导，其结论为 Γ, y:T2 ⊢ t1 : S1，其中 S = T2 → S1。根据归纳假设（针对结论为 Γ, y:T2 ⊢ t1 : T1 的子推导），我们得到 S1 = T1，从而立即得出 S = T。

### 情况 T-APP, T-TRUE, T-FALSE, T-IF:
类似。

## 9.3.9 解答：通过对 Γ ⊢ t : T 的推导进行归纳。在归纳的每一步中，我们假设所需属性对所有子推导都成立（即，如果 Γ ⊢ s : S 且 s → s'，那么 Γ ⊢ s' : S，只要 Γ ⊢ s : S 是由当前推导的一个子推导证明的），并对推导中使用的最后规则进行情况分析。

### 情况 T-VAR:
t = x
x:T 在 Γ 中

不可能发生（没有以变量为左侧的求值规则）。

### 情况 T-ABS:
t = λ x:T1. t2

不可能发生。

### 情况 T-APP: t = t1 t2

⊢ t1 → t1' : T11 → T12  
⊢ t2 : T11  
T = T12

查看图 9-1 中左侧为应用的求值规则，我们发现 t → t' 可以通过三条规则推导：E-APP1、E-APP2 和 E-APPABS。我们分别考虑每种情况。

### 子情况 E-APP1: t1 → t1' t' = t1' t2

根据 T-App 情况的假设，我们有一个原始类型推导的子推导，其结论为 ⊢ t1 : T11 → T12。我们可以对该子推导应用归纳假设，得到 ⊢ t1' : T11 → T12。将此与 T-App 情况假设中的事实（即 ⊢ t2 : T11）结合，我们可以应用规则 T-APP 来得出 ⊢ t' : T。

### 子情况 E-APP2: t1 = v1（即 t1 是一个值）t2 → t2' t' = v1 t2'

类似。

### 子情况 E-APPABS: t1 = λ x:T11. t12 t2 = v2 t' = [x → v2]t12

使用反演引理，我们可以分解 ⊢ λ x:T11. t12 的类型推导，得到 ⊢ x:T11 ⊢ t12 : T12。根据此以及替换引理（9.3.8），我们得到 ⊢ t' : T12。

布尔常量和条件表达式的情况与 8.3.3 中相同。

## 9.3.10 解答：项 (λ x:Bool. λ y:Bool. y) (true true) 类型不正确，但归约为 (λ y:Bool. y)，该项类型正确。

## 11.2.1 解答：t1 = (λ x:Unit.x) unit t1+1 = (λ f:Unit→Unit. f(f(unit))) (λ x:Unit.t1)

## 11.3.2 解答:

```
⊢ t2 : T2
---------------- (T-WILDCARD)
⊢ _ : T1 . t2 : T2

(_ : T1 . t12) v2 → t12 (E-WILDCARD)
```

证明这些规则是从缩写推导出来的，过程与定理 11.3.1 完全相同。





### 11.4.1 解答

第一部分很简单；如果我们使用规则 t as T = (Λx:T. x) t x 对赋予进行去语法糖处理，那么可以直接从抽象和应用的规则推导出赋予的类型规则和求值规则。如果我们将赋予的求值规则改为急切版本，那么我们需要一个更精细的去语法糖处理，它会推迟对 t 的求值，直到赋予被丢弃之后。例如，我们可以使用这个：

```
t as T def = (Λx:Unit→T. x unit) (Λy:Unit. t) where y is fresh.
```

当然，这里选择 Unit 并非关键：任何类型都可以。这里的微妙之处在于，这种去语法糖处理虽然直觉上是正确的，但并不能给我们定理 11.3.1 所要求的精确性质。原因是，去语法糖后的赋予需要两步求值才能消失，而高层规则 E-Ascribe 只需一步。然而，这不应该让我们感到惊讶：我们可以将这种去语法糖处理视为一种简单的编译形式，并观察到，几乎每个高层构造的编译形式在目标语言中都需要多步求值，才能对应源语言中的每一次原子归约。因此，我们应该做的是削弱 11.3.1 的要求，只要求每个高层求值步骤都能被某个低层步骤序列所匹配：

```
if t —> t', then e* —>* e*.
```

最后一个微妙之处在于，另一个方向——即，去语法糖项的归约总是可以“映射回”原项的归约这一事实——需要小心地精确表述，因为去语法糖赋予的消除需要两步，第一步之后，低层项既不对应于带有高层赋予的原项的去语法糖，也不对应于消除赋予后的项的去语法糖。不过，事实是，去语法糖项的第一次归约总是可以通过再走一步来“完成”，以达到另一个高层项的去语法糖。形式上，如果 e(t) —>* s，那么 s —>* e(t')，其中 t —> t'。

### 11.5.1 解答

你需要添加如下内容：

```
let rec eval1 ctx t = match t with
  ...
  | TmLet(i, x, v1, t2) when isval ctx v1 ->
      tmSubstTop v1 t2
  | TmLet(i, x, t1, t2) ->
      let t1' = eval1 ctx t1 in
      TmLet(i, x, t1', t2)
  ...
```

### 模式类型规则

|- x : T => x:T (P-VAR)
对于每个 i |- p_i : T_i => Delta_i
|- {l_i=p_i}^{i in 1..n} : {k_j:T_j}^{j in 1..m} => Delta_1, ..., Delta_n (P-RCD)

### 新的类型规则

Gamma |- t1 : T1 |- p : T1 => Delta | Gamma, Delta |- t2 : T2
Gamma |- let p=t1 in t2 : T2 (T-LET)
Gamma |- t : T

### 图 A-1：带类型的记录模式

```
let rec typeof ctx t =
  match t with
  ...
  | TmAbs(i, x, t1, t2) ->
      let tyT1 = typeof ctx t1 in
      let ctx' = addbinding ctx x (VarBind(tyT1)) in
      (typeof ctx' t2)
```

### 11.5.2 解答

这个定义效果不太好。一方面，它改变了求值顺序：规则 E-LET 和 E-LT 指定了按值求值顺序，其中 let x=t1 in t2 中的 t1 必须先归约为一个值，然后才允许将其替换为 x 并开始处理 t2。另一方面，尽管这种翻译保留了类型规则 T-LET 的有效性——这直接来自代换引理（9.3.8）——但项的类型错误属性并未保留。例如，类型错误的项

let x = unit(unit) in unit

被翻译为类型正确的项 unit：因为 x 在主体 unit 中没有出现，类型错误的子项 unit(unit) 就直接消失了。

### 11.8.2 解答

向记录模式添加类型的一个提议总结在图 A-1 中。泛化 let 构造的类型规则 T-LET 引用了一个单独的“模式类型”关系（从算法角度看），它将模式和值作为输入，如果成功，则返回一个为模式中的变量提供适当绑定的上下文。T-LET 在类型检查主体 t2 期间将此上下文添加到当前上下文 Gamma 中。（我们始终假设，记录模式中不同字段绑定的变量集是不相交的。）

请注意，如果我们愿意，可以稍微改进记录模式类型规则，允许模式提及的字段少于它将匹配的值实际提供的字段：

{t_i}^{i \in I, n} \subseteq {k_j}^{j \in I, m}
\forall i \in I, n, \exists j \in I, m. t_i = k_j \text{ and } \vdash p_i : T_j \Rightarrow \Delta_i
\vdash \{r_i = p_i\}^{i \in I, n} \in \{k_j : T_j\}^{j \in I, m} \Rightarrow \Delta_1, ..., \Delta_n (P-RCD')

如果我们采用此规则，就可以消除记录投影形式作为原始构造，因为它现在可以被视为语法糖：

t . l \stackrel{\text{def}}{=} \text{let } \{l=x\} = t \text{ in } x

对扩展系统的保存性证明与简单类型 lambda 演算几乎相同。我们唯一需要的扩展是一个连接模式类型关系与运行时匹配操作的引理。如果 \(\sigma\) 是一个代换，\(\Delta\) 是一个与 \(\sigma\) 具有相同定义域的上下文，那么 \(\Gamma \vdash \sigma = \Delta\) 意味着，对于每个 \(x \in \text{dom}(\Delta)\)，我们有 \(\Gamma \vdash \sigma(x) : \Delta(x)\)。

引理：如果 \(\Gamma \vdash t : T\) 且 \(\vdash p : T \Rightarrow \Delta\)，那么 \(\text{match}(p, t) = \sigma\)，且 \(\Gamma \vdash \sigma = \Delta\)。

我们引入的额外记法要求对标准代换引理（9.3.8）进行轻微推广：

引理：\(\Gamma, \Delta \vdash t : T\) 且 \(\Gamma \vdash \sigma = \Delta\)，那么 \(\Gamma \vdash \sigma t : T\)。

T-LET 规则的保存性论证现在遵循与之前相同的模式，为 T-LET 情况使用这些引理。

### 11.9.1 解答

Bool \stackrel{\text{def}}{=} Unit+Unit
true \stackrel{\text{def}}{=} inl unit
false \stackrel{\text{def}}{=} inr unit
if t0 then t1 else t2 \stackrel{\text{def}}{=} case t0 of inl x1 => t1 | inr x2 => t2 where x1 and x2 are fresh.

### 11.11.1 解答

```
equal =
fix
(Aeq:Nat->Nat->Bool.
\m:Nat. \n:Nat.
if iszero m then iszero n
else if iszero n then false
else eq (pred m) (pred n));
> equal : Nat -> Nat -> Bool
```

### 11.11.2 解答

```
plus = fix (\p:Nat->Nat->Nat.
          \m:Nat. \n:Nat.
          if iszero m then n else succ (p (pred m) n));
```

```
> plus : Nat -> Nat -> Nat
```

```
times = fix (\t:Nat->Nat->Nat.
          \m:Nat. \n:Nat.
          if iszero m then 0 else plus n (t (pred m) n));
```

```
> times : Nat -> Nat -> Nat
```

```
factorial = fix (\f:Nat->Nat.
          \m:Nat.
          if iszero m then 1 else times m (f (pred m)));
```

```
> factorial : Nat -> Nat
```

```
factorial 5;
```

```
> 120 : Nat
```

```
letrec plus : Nat-->Nat-->Nat =
\m:Nat. \n:Nat.
if iszero m then n else succ (plus (pred m) n) in
```

```
letrec times : Nat-->Nat-->Nat =
\m:Nat. \n:Nat.
if iszero m then 0 else plus n (times (pred m) n) in
```

```
letrec factorial : Nat-->Nat =
\m:Nat. if iszero m then 1 else times m (factorial (pred m)) in
```

```
factorial 5;
```

```
> 120 : Nat
```

### 11.12.1 解答

惊喜！实际上，进展定理不成立。例如，表达式 head[T] nil[T] 是卡住的——没有求值规则适用于它，但它不是一个值。在一个完整的编程语言中，这种情况将通过使 head[T] nil[T] 抛出异常而不是卡住来处理：我们将在第 14 章讨论异常。

### 11.12.2 解答

并非全部：如果我们擦除 nil 上的注解，那么我们就会丢失类型唯一性定理。从操作上讲，当类型检查器看到 nil 时，它知道必须为其分配类型 List T（某个 T），但不知道在没有某种猜测的情况下如何选择 T。当然，更复杂的类型算法（如 OCaml 编译器使用的算法）确实会进行这种猜测。我们将在第 22 章回到这一点。

### 12.1.1 解答

在应用的情况下。假设我们正在尝试证明 t1 t2 是归一化的。我们知道根据归纳假设，t1 和 t2 都是归一化的；设 v1 和 v2 为它们的范式。根据类型关系的反演引理（9.3.1），我们知道 v1 具有类型 T11→T12（某些 T11 和 T12）。因此，根据范式引理（9.3.4），v1 必须具有形式 λx:T11. t12。但是将 t1 t2 归约为 (λx:T11. t12) v2 并不能给我们一个范式，因为 E-APPARBS 规则现在适用，产生 [x → v2]t12，所以为了完成证明，我们必须论证该项是可归一化的。但在这里我们卡住了，因为该项通常可能比原始项 t1 t2 更大（因为代换可以生成与 t12 中 x 出现次数一样多的 v2 副本）。

### 12.1.7 解答

定义 12.1.2 扩展了两个额外子句：

- RBool(t) 当且仅当 t 停机。
- RT1×T2(t) 当且仅当 t 停机，RT1(t . 1)，且 RT2(t . 2)。

引理 12.1.4 的证明扩展了一个额外的情况：

- 假设 T = T1 × T2（某些 T1 和 T2）。对于“仅当”方向（⇒），我们假设 R(t) 并必须证明 R(t′)，其中 t → t′。我们知道 RT1(t . 1) 和 RT2(t . 2) 来自 RT1×T2 的定义。但是求值规则 E-PROJ1 和 E-PROJ2 告诉我们 t . 1 → t′ . 1 和 t . 2 → t′ . 2，因此，根据归纳假设，RT1(t′ . 1) 和 RT2(t′ . 2)。由此，RT1×T2 的定义得出 RT1×T2(t′)。“如果”方向类似。

最后，我们需要在引理 12.1.5 的证明中添加一些情况（每个新类型规则一种）：

```
Case T-If: t = if t1 then t2 else t3 Γ ⊢ t1 : Bool Γ ⊢ t2 : T Γ ⊢ t3 : T Γ ⊢ t : T where Γ = x1 : T1, ..., xn : Tn
```

设 σ = [x1 → v1] ... [xn → vn]。根据归纳假设，我们有 RBool(σt1)、RT(σt2) 和 RT(σt3)。根据引理 12.1.3，σt1、σt2 和 σt3 都是归一化的；设 v1、v2 和 v3 为它们的值。引理 12.1.4 给出 RBool(v1)、RT(v2) 和 RT(v3)。另外，σt 本身显然是归一化的。

我们现在继续对 T 进行归纳。

- 如果 T = A 或 T = Bool，那么 RT(σt) 立即从 σt 是归一化的事实得出。






- 若 T = T1 -> T2，则我们必须对 R_{T1} 中任意 s 证明 R_{T2} (o_T s)。所以假设 s ∈ R_{T1}。然后，根据 if 表达式的求值规则，我们看到 o_T s ->* v2 s 或 o_T s ->* v3 s，这取决于 v1 是真还是假。但我们知道，根据 R_{T1 -> T2} 的定义以及 R_{T1 -> T2} v2 和 R_{T1 -> T2} v3 这一事实，R_{T1} (v2 s) 和 R_{T1} (v3 s) 成立。根据 Lemma 12.1.4，R_{T1 -> T2} (o_T s)，正如所要求的那样。

情况 T-TRUE：t = true，T = Bool。立即成立。

情况 T-FALSE：t = false，T = Bool。立即成立。

情况 T-PAIR：t = {t1, t2} |- t1 : T1 |- t2 : T2，T = T1 × T2

根据归纳假设，对于 i = 1, 2，R_{T1} (o_T t_i) 成立。令 v_i 为每个 o_T t_i 的范式。注意，根据 Lemma 12.1.4，R_{T1} (v_i) 成立。

第一和第二投影的求值规则告诉我们 {o_{T1}, o_{T2}} .i ->* v_i，由此根据 Lemma 12.1.4 得到 R_{T1} ({o_{T1}, o_{T2}} .i)。R_{T1 x T2} 的定义得出 R_{T1 x T2} ({o_{T1}, o_{T2}})，即 R_{T1 x T2} (o_T {t1, t2})。

情况 T-PROJ：t = t0 .1 |- t0 : T1 × T2，T = T1。这直接从 R_{T1 x T2} 的定义得出。

### 13.1.1 解答：

![](img/98337557cb307c5c7d8819675d41a501_536_0.png)

### 13.1.2 解答：

解答：现在，除了传递给 update 的索引之外，对 Lookup 的任何其他索引调用都不会发散。关键在于，我们需要确保在用新函数覆盖之前先查找 a 中存储的值。否则，当我们进行查找时，会找到新函数而不是原始函数。

### 13.1.3 解答：

解答：假设语言提供一个原语 free，它以引用单元作为参数并释放其存储，以便（比如说）下一次引用单元分配将获得同一块内存。那么程序

```
let r = ref 0 in
let s = r in
free r;
let t = ref true in
t := false;
succ (!s)
```

将求值为卡住项 succ false。请注意，别名在这里对构建问题起着关键作用，因为它阻止我们通过简单地使 free r 非法（如果变量 r 在表达式的其余部分中是自由的）来检测无效的释放。

这种示例在像 C 这样具有手动内存管理的语言中很容易模拟（我们的 ref 构造函数对应于 C 的 malloc，我们的 free 对应于 C 的 free 的简化版本）。

### 13.3.1 解答：垃圾回收的一个简单说明可能如下。

- 1. 通过取位置集 L 为有限集来建模内存的有限性。

- 2. 按如下方式定义存储中位置的可达性。用 locations(t) 表示 t 中提到的位置集合。如果说一个位置 l' 从存储 μ 中的位置 l 一步可达，如果 l' ∈ locations(μ(l))。如果说 l 从 l 可达，如果存在一个从 l 开始并以 l' 结束的有限位置序列，其中每个位置都从前一个位置一步可达。最后，定义从存储 μ 中的项 t 可达的位置集合，记为 reachable(t, μ)，即在 μ 中从 locations(t) 可达的位置。

- 3. 将垃圾回收的动作建模为由以下规则定义的关系 t | μ ->_gc t | μ'：

```
μ' = μ restricted to reachable(t, μ) (E-GC)
t | μ ->_gc t | μ'
```

（也就是说，μ' 的域就是 reachable(t, μ)，并且它在该域中每个位置上的值与 μ 相同）。

- 4. 将求值序列定义为普通求值步骤与垃圾回收交错的序列：->* = (-> | ->_gc)*。请注意，我们不想只是将 GC 规则添加到普通单步求值关系中：重要的是，我们只在“最外层”执行垃圾回收，在那里我们可以看到正在求值的整个项。例如，如果我们允许在应用的左侧求值“内部”执行垃圾回收，我们可能会错误地重新使用实际上在应用右侧中提到的位置，因为通过查看左侧我们无法看到它们仍然可访问。

- 5. 通过证明这些对求值定义的改进不影响最终结果（除了引入内存耗尽的可能性）来证明其合理性：

  - (a) 如果 t | μ -->_gc* t' | μ'，那么 t | μ -->* t' | μ''，对于某个 μ''，使得 μ'' 的域比 μ' 大，并且两者在都定义的地方一致。

  - (b) 如果 t | μ -->* t' | μ'，那么要么

    - i. t | μ -->_gc* t | μ''，对于某个 μ''，使得 μ'' 的域比 μ' 小，并且与 μ' 在 μ' 定义的地方一致，或者

    - ii. t | μ 的求值内存耗尽——即，达到状态 t''' | μ'''，其中求值 t''' 的下一步需要分配一个新位置，但没有可用位置，因为 reachable(t''', μ''') = L。

这种对垃圾回收的简单处理忽略了实际存储的几个方面，例如存储不同种类的值通常需要不同数量的内存，以及一些更高级的语言特性，例如终结器（在运行时系统即将垃圾回收它们所附加的数据结构时将被执行的代码片段）和弱指针（不被计为对数据结构“真实引用”的指针，因此即使弱指针仍然存在，该结构也可能被垃圾回收）。在操作语义中，垃圾回收的更复杂处理可以参见 Morrisett et al. (1995)。

### 13.4.1 解答：

```
let r1 = ref (λx:Nat.0) in
let r2 = ref (λx:Nat.(!r1)x) in
(r1 := (λx:Nat.(!r2)x);
r2);
```

### 13.5.2 解答：设 μ 为只有一个位置 l 的存储

```
μ = (l ↦ λx:Unit. (!l)(x)),
```

和 Γ 为空上下文。那么 μ 相对于以下两种存储类型都良好类型化：

```
Σ1 = l:Unit->Unit
Σ2 = l:Unit->(Unit->Unit).
```

### 13.5.8 解答：在这个系统中存在良好类型化但不是强归一化的项。练习 13.1.2 给出了一个。这里是另一个：

```
t1 = \r:Ref (Unit -> Unit).
  (r := (\x:Unit. (!r)x);
   (!r) unit);
t2 = ref (\x:Unit. x);
```

将 t1 应用于 t2 得到一个（良好类型化的）发散项。更一般地，我们可以使用以下步骤利用引用来定义任意递归函数。（这种技术实际上用于某些函数式语言的实现。）

- 1. 分配一个 ref 单元并用适当类型的哑函数初始化它：

```
fact_ref = ref (\n:Nat.0);
fact_ref : Ref (Nat->Nat)
```

- 2. 定义我们感兴趣的函数的主体，使用引用单元的内容进行递归调用：

```
fact_body =
  \n:Nat. if iszero n then 1 else times n ((!fact_ref)(pred n));
fact_body : Nat -> Nat
```

- 3. 通过将实际主体存储到引用单元中来“回填”：

```
fact_ref := fact_body;
```

- 4. 提取引用单元的内容并按需使用：

```
fact = !fact_ref;
fact 5;
120 : Nat
```

### 14.1.1 解答：为 error 标注其预期类型将破坏类型保持属性。例如，良好类型化的项

```
(\x:Nat.x) (\y:Bool.5) (error as Bool)
```

将在一步中求值为类型不正确的项：

```
(\x:Nat.x) (error as Bool)
```

由于求值规则将错误从发生点向上传播到程序的顶层，我们可以将其视为具有不同的类型。T-ERROR 规则的灵活性允许我们这样做。

### 14.3.1 解答：Standard ML 的定义（Milner, Tofte, Harper, and MacQueen, 1997; Milner and Tofte, 1991b）形式化了 exn 类型。相关处理可见 Harper and Stone (2000)。

### 14.3.2 解答：参见 Leroy and Pessaux (2000)。

### 14.3.3 解答：参见 Harper et al. (1993)。

### 15.2.1 解答：

```
{x:Nat, y:Nat, z:Nat} S-RCD-PERM {y:Nat, x:Nat, z:Nat} S-RCD-WIDTH
<: {y:Nat, x:Nat, z:Nat} <: {y:Nat} S-TRANS
{x:Nat, y:Nat, z:Nat} <: {y:Nat}
```

### 15.2.2 解答：有很多其他具有相同结论的推导。这里是一个：

```
:: S-RCD-WIDTH S-REFL
Rxx <: Rxx Nat <: Nat S-ARROW
|- f : Rx -> Nat Rx -> Nat <: Rxy -> Nat T-SUB
|- f : Rxy -> Nat :: T-APP
|- f xy : Nat
```

还有一个：

```
:: S-RCD-WIDTH S-REFL
:: T-RCD Rxy <: Rxx Rxx <: Rxx S-TRANS
|- xy : Rxy Rxy <: Rx T-SUB
|- f : Rx -> Nat |- xy : Rx T-APP
|- f xy : Nat
```

事实上，正如第二个示例所暗示的，在这个演算中，对于*任何*可推导的语句，实际上都有*无数个*类型推导。

### 15.2.3 解答：

1. 我数了六个：{a:Top, b:Top}、{b:Top, a:Top}、{a:Top}、{b:Top}、{} 和 Top。





- 2. 例如，令

```
S0 = {}
S1 = {a: Top}
S2 = {a: Top, b: Top}
S3 = {a: Top, b: Top, c: Top}
etc.
```

- 3. 例如，令 T0 = S0 -> Top, T1 = S1 -> Top, T2 = S2 -> Top，等等。

### 15.2.4 解答：
(1) 不。如果存在，它必须是箭头类型或记录类型（显然它不可能是 Top）。但是记录类型不会是任何箭头类型的子类型，反之亦然。（2）再次回答不。如果存在这样的箭头类型 T1 -> T2，其定义域类型 T1 必须是每个其他类型 S1 的子类型；但我们刚才已经看到这是不可能的。

### 15.2.5 解答：
如果我们希望保留现有的求值语义，添加这条规则就不是个好主意。新规则将允许我们推导出，例如，Nat x Bool <: Nat，这意味着卡住项 (succ (5, true)) 将被良好类型化，违反进展定理。该规则在"强制语义"（coercion semantics，参见 §15.6）中是安全的，但即便如此，它在子类型检查方面也会带来一些算法上的困难。

### 15.3.1 解答：
通过向子类型关系中添加虚假对，我们可以同时破坏保存性和进展性。例如，添加公理 {x: {}} <: {x: Top -> Top} 允许我们推导出 Gamma |- t : Top，其中 t = ({x={}}).x {}。但是 t -> {}，这是不可类型化的——违反了保存性。或者，如果我们添加公理 { } <: Top -> Top，那么项 {} 是可类型化的，但这个项是卡住的且不是一个值——违反了进展性。

另一方面，从子类型关系中移除对实际上是无害的。在进展性属性的陈述中，类型关系仅在前提中被提及，因此限制子类型关系（进而限制类型关系）只会使进展性更容易成立。在保存性属性的情况下，我们可能会担心移除传递性规则（特别是）会引起麻烦。之所以不会，直观上讲，是因为它在系统中的作用实际上是非本质的，也就是说，子sumption 规则 T-Sub 可以用来恢复传递性。

例如，而不是

```
...   ...
...   ...
-------
Γ |- t : S   S <: U   U <: T
----------------------- S-TRANS
S <: T
Γ |- t : T   T-SUB
```

我们总是可以写：

```
...   ...
...   ...
-------
Γ |- t : S   S <: U
------------------- T-SUB
Γ |- t : U   U <: T
------------------- T-SUB
Γ |- t : T
```

### 15.3.2 解答：

- 1. 对子类型推导进行归纳。通过检查图 15-1 和 15-3 中的子类型规则，可以清楚地看出，S <: T1 -> T2 推导中的最后一条规则必须是 S-REFL、S-TRANS 或 S-ARROW。如果最后一条规则是 S-REFL，那么结果立即成立（因为在这种情况下 S = T1 -> T2，我们可以通过自反性推导出 T1 <: T1 和 T2 <: T2）。如果最后一条规则是 S-TRANS，那么我们有结论为 S <: U 和 U <: T1 -> T2 的子推导，其中 U 为某个类型。将归纳假设应用于第二个子推导，我们看到 U 具有 U1 -> U2 的形式，且 T1 <: U1 且 U2 <: T2。现在，既然我们知道 U 是箭头类型，我们可以将归纳假设应用于第一个子推导，得到 S = S1 -> S2，且 U1 <: S1 且 S2 <: U2。最后，我们可以使用 S-TRANS 两次来重新组装我们已确立的事实，得到 T1 <: S1（来自 T1 <: U1 和 U1 <: S1）以及 S2 <: T2（来自 S2 <: U2 和 U2 <: T2）。如果最后一条规则是 S-ARROW，那么 S 具有所需的形式，直接子推导正是我们需要关于 S 各部分的事实。

- 2. 对子类型推导进行归纳。同样，检查子类型规则表明，S <: {T1 : T11..tn} 推导中的最后一条规则必须是 S-REFL、S-TRANS、S-RCDWIDTH、S-RCDDEPTH 或 S-RCDPERM。S-REFL 的情况是平凡的。S-RCDWIDTH、S-RCDDEPTH 和 S-RCDPERM 的情况都立即成立。如果最后一条规则是 S-TRANS，那么我们有结论为 S <: U 和 U <: {T1 : T11..tn} 的子推导，其中 U 为某个类型。将归纳假设应用于第二个子推导，我们看到 U 具有 {u_a : U_a}^{j \in J_L} 的形式，且 \{1_i\}^{i \in I_M} \subseteq \{u_a\}^{j \in J_L}，并且对每个 1_i = u_a 有 U_a <: T_i。现在，既然我们知道 U 是记录类型，我们可以将归纳假设应用于第一个子推导，得到 S = \{k_j : S_j\}^{j \in J_M}，且 \{u_a\}^{j \in J_M} \subseteq \{k_j\}^{j \in J_M}，并且对每个 u_a = k_j 有 S_j <: U_a。重新组装这些事实，我们通过集合包含的传递性得到 \{1_i\}^{i \in I_M} \subseteq \{k_j\}^{j \in J_M}，并且通过 S-TRANS 对每个 1_i = k_j 得到 S_j <: T_i，因为 T 中的每个标签也必须在 U 中（即，1_i 必须等于某个 a 的 u_a），然后我们知道 S_j <: U_a 和 U_a <: T_i。（这里元变量名称的尴尬情况是不可避免的：罗马字符 simply 不够用。）

### 15.3.6 解答：
两部分都通过对类型推导进行归纳来进行。我们仅对第一部分展示论证。

通过检查类型规则，可以清楚地看出，\vdash v : T_1 \to T_2 推导中的最后一条规则必须是 T-ABS 或 T-Sub。如果是 T-ABS，那么所需结果直接来自规则的前提。因此，假设最后一条规则是 T-Sub。

从 T-Sub 的前提中，我们有 \vdash v : S 和 S <: T_1 \to T_2。根据反演引理（15.3.2），我们知道 S 具有 S_1 \to S_2 的形式。结果现在从归纳假设得出。

### 16.1.2 解答：
第 (1) 部分是对 S 结构的直接归纳。

对于第 (2) 部分，我们首先注意到，根据第 (1) 部分，如果存在 S <: T 的任何推导，那么就存在一个不含自反性的推导。我们现在通过对 S <: T 的不含自反性推导的大小进行归纳来进行论证。请注意，我们是根据推导的大小而不是其结构进行归纳，这与过去所做的不同。这是必要的，因为在箭头和记录情况下，我们将归纳假设应用于新构造的推导，这些推导并未作为原推导的子推导出现。

如果推导中的最后一条规则不是 S-TRANS，那么结果直接由归纳假设得出（即，根据归纳假设，该最后规则的所有子推导都可以替换为不涉及传递性的推导；由于最后规则本身也不是传递性，整个推导现在不含传递性）。因此，假设最后一条规则是 S-TRANS——即，我们有结论为 S <: U 和 U <: T 的子推导，其中 U 为某个类型。我们根据这两个子推导中最后一条规则的组合进行分情况讨论。

- 情况 ANY/S-TOP：T = Top

如果右侧推导以 S-TOP 结束，那么结果立即成立，因为无论 S 是什么，S <: Top 都可以从 S-TOP 推导出来。

- 情况 S-TOP/ANY：U = Top

如果左侧子推导以 S-TOP 结束，我们首先注意到，根据归纳假设，我们可以假设右侧子推导不含传递性。现在，检查子类型规则，我们看到该子推导中的最后一条规则必须是 S-Top（我们已经消除了自反性，所有其他规则都要求 U 要么是箭头要么是记录）。结果随后由 S-Top 得出。

```
Case S-ARROW/S-ARROW: S = S1 -> S2   U = U1 -> U2   T = T1 -> T2
U1 <: S1   S2 <: U2
T1 <: U1   U2 <: T2
```

使用 S-TRANS，我们可以从给定的子推导构造 T1 <: S1 和 S2 <: T2 的推导。此外，这些新推导严格小于原始推导，因此可以应用归纳假设来获得 T1 <: S1 和 S2 <: T2 的不含传递性推导。将这些与 S-ARROW 结合，我们得到 S1 -> S2 <: T1 -> T2 的不含传递性推导。

情况 S-RCD/S-RCD：类似。

其他情况：
其他组合（S-ARROW/S-RCD 和 S-RCD/S-ARROW）是不可能的，因为它们对 U 的形式施加了不兼容的约束。

### 16.1.3 解答：
如果我们添加 Bool1，那么引理 16.1.2 的第一部分需要稍作修改。它现在应该读作："对于每个类型 S，S <: S 都可以推导出来，除了类型 Bool1 外不使用 S-REFL。"或者，我们可以将规则 Bool1 <: Bool1 添加到子类型定义中，然后表明 S-REFL 可以从扩展系统中删除。

### 16.2.5 解答：
对声明性类型推导进行归纳。根据推导中的最后一条规则进行分情况讨论。

```
Case T-VAR: t = x   Gamma(x) = T
Immediate, by TA-VAR.
```

```
Case T-ABS: t = Ax:T1.t2   Gamma, x:T1 |- t2 : S2, for some S2 <: T2. By TA-ABS, Gamma |- t : T1 -> S2. By S-ARROW, T1 -> S2 <: T1 -> T2, as required.
```

情况 T-APP：t = t1 t2   Gamma |- t1 : T11 -> T12   Gamma |- t2 : T11   T = T12
根据归纳假设，存在某些 S1 <: T11 -> T12 使得 Gamma |- t1 : S1，以及存在某些 S2 <: T11 使得 Gamma |- t2 : S2。根据子类型关系的反演引理（15.3.2），S1 必须具有 S11 -> S12 的形式，其中存在某些 S11 和 S12 使得 T11 <: S11 且 S12 <: T12。根据传递性，S2 <: S11。根据算法性的完备性



subtyping, \(\vdash S_2 \lll S_{11}\). Now, by TA-APP, \(\Gamma \vdash t_1 t_2 : S_{12}\), which finishes this case (since we already have \(S_{12} \lll T_{12}\)).

Case T-RCD: \(t = \{l_i=t_i\}^{i \in 1..n} \quad \Gamma \vdash t_i : T_i \text{ 对每个 } i\)
\(T = \{l_i:T_i\}^{i \in 1..n}\)

直接成立。

Case T-PROJ: \(t = t_1 . l_j \quad \Gamma \vdash t_1 : \{l_i:T_i\}^{i \in 1..n} \quad T = T_j\)

与应用情形类似。

Case T-SUB: \(t : S \quad S \lll T\)

根据归纳假设和子类型的传递性。

## 16.2.6 解答：术语 \(\lambda x:\{a:\text{Nat}\}.x\) 在声明式规则下同时具有类型 \(\{a:\text{Nat}\} \to \{a:\text{Nat}\}\) 和 \(\{a:\text{Nat}\} \to \text{Top}\)。但如果没有 S-Arrow，这些类型是不兼容的（并且不存在位于两者之下的类型）。

## 16.3.2 解答：我们首先给出一对互递归的算法，我们声明（并将在下文证明），它们分别计算一对类型 S 和 T 的连接 J 和交会 M。第二个算法也可能失败，表明 S 和 T 没有交会。

```
S \lor T =
    Bool                    if S = T = Bool
    M_1 \lll J_2             if S = S_1 \to S_2
    S_1 \land T_1 = M_1      T = T_1 \to T_2
    \{j_i:J_i\}^{i \in 1..n} if S = \{k_j:S_j\}^{j \in 1..m}
    T = \{l_i:T_i\}^{i \in 1..n} if S = \{k_j:S_j\}^{j \in 1..m}
    \{j_i:J_i\}^{i \in 1..n} = \{k_j:S_j\}^{j \in 1..m} \cap \{l_i:T_i\}^{i \in 1..n}
    Top                     otherwise
```

```
S \land T =
    S                       if T = Top
    T                       if S = Top
    Bool                    if S = T = Bool
    J_1 \lll M_2             if S = S_1 \to S_2
    S_1 \lor T_1 = J_1       S \land T_2 = M_2
    \{m_i:M_i\}^{i \in 1..n} if S = \{k_j:S_j\}^{j \in 1..m}
    T = \{l_i:T_i\}^{i \in 1..n}
    \{m_i:M_i\}^{i \in 1..n} = \{k_j:S_j\}^{j \in 1..m} \cup \{l_i:T_i\}^{i \in 1..n}
    S_j \land T = M_j        for each m_j = k_j occurs only in S
    M_j = S_j               if m_j = k_j occurs only in S
    M_i = T_i               if m_i = l_i occurs only in T
    fail                    otherwise
```

在第一个算法的箭头情形中，对第二个算法的调用可能导致失败；在这种情况下，第一个算法会落入最后一种情形，结果为 Top。例如 Bool \(\sqcup \top = \top = \top = \text{Top}\)。

很容易验证 \(\vee\) 和 \(\wedge\) 是全函数（即，永不发散）；只需注意在递归调用中 S 和 T 的总大小始终会减小。此外，当输入被下界限定时，\(\wedge\) 算法永远不会失败：

## A.10 引理：如果 L <: S 且 L <: T，则存在某个 M 使得 S = T = M。

证明：对 S 的大小（或等价地，T 的大小）进行归纳，并对 S 和 T 的形状进行情形分析。如果 S 或 T 中有一个是 Top，则定义中的前两种情形之一适用，结果分别为 T 或 S。S 和 T 形状不同的情形不可能发生，因为子类型关系的反演引理（15.3.2）会对 L 的形状提出不一致的要求；例如，如果 S 是箭头类型，那么 L 也必须是箭头类型，但如果 T 是记录类型，那么 L 也是记录类型。因此，还剩下三种情形。如果 S 和 T 都是 Bool，则定义中的第三种情形适用，我们便完成了。假设相反，S = S1 -> S2 且 T = T1 -> T2。\(\vee\) 算法的全性告诉我们，第一个递归调用返回某个类型 J1。此外，根据反演引理，L 必须具有 L1 -> L2 的形式，且 L2 <: S2 且 L2 <: T2。也就是说，L2 是 S2 和 T2 的一个共同下界，因此归纳假设适用，并告诉我们 S2 \(\wedge\) L2 不会失败，而是返回一个类型 M2。所以 S \(\wedge\) T = J1 -> M2。最后，假设 S = \{k_j : S_j\}_{j \in 1..m} 且 T = \{l_i : T_i\}_{i \in 1..n}。根据反演引理，L 必须是一个记录类型，其标签包含 S 和 T 中出现的所有标签。此外，对于 S 和 T 中都有的每个标签，反演引理告诉我们 L 中对应的字段是 S 和 T 中字段的共同子类型。这保证了对共同标签进行的 \(\wedge\) 算法递归调用都会成功。

现在让我们验证这些定义是否计算了连接和交会。论证分为两部分：命题 A.11 表明计算出的交会是 S 和 T 的下界，连接是上界；命题 A.12 表明计算出的交会大于 S 和 T 的每个共同下界，连接小于每个共同上界。

## A.11 命题：

- 1. 如果 S \(\vee\) T = J，则 S <: J 且 T <: J。

1. 严格来说，引理 15.3.2 未处理 Bool。针对 Bool 的附加情形只是说明 Bool 的唯一子类型是 Bool 本身。

## A.12 命题：

- 1. 假设 S \(\vee\) T = J，且对于某个 U，S <: U 且 T <: U。则 J <: U。

- 2. 假设 S \(\wedge\) T = M，且对于某个 L，L <: S 且 L <: T。则 L <: M。

证明：两部分一起证明，对 S 和 T 的大小进行归纳（实际上，对几乎任何东西进行归纳都可以）。给定 S 和 T，我们依次考虑这两部分。

对于部分 (1)，按 U 的形式进行情形分析。如果 U 是 Top，则我们完成了，因为无论 J 是什么，J <: Top 都成立。如果 U = Bool，则反演引理（15.3.2）告诉我们 S 和 T 也必须是 Bool，所以 J = Bool，我们便完成了。其他情形更有趣。

如果 U = U1 -U2，则根据反演引理，S = S1 -S2 且 T = T1 -T2，并且 U1 <: S1、U1 <: T1、S2 <: U2、T2 <: U2。根据归纳假设，S1 和 T1 的交会 M1 位于 U1 之上，而 S2 和 T2 的连接 J2 位于 U2 之下。根据 S-Arrow，M1 -> J2 <: U1 -> U2。

如果 U 是记录类型，则根据反演引理，S 和 T 也是记录类型。此外，S 和 T 的标签是 U 标签的超集，U 中每个字段的类型都是 S 和 T 中对应字段的超类型。因此，S 和 T 的连接将至少包含 U 的标签，并且（根据归纳假设）连接的字段将是 U 中对应字段的子类型。根据 S-Rcd，J <: U。

对于部分 (2)，我们同样对 S 和 T 的形式进行情形分析。如果其中一个是 Top，则交会是另一个，结果立即成立。S 和 T 形状不同（非 Top）的情形不可能发生，如我们在 A.10 的证明中所见。如果两者都是 Bool，则结果同样立即成立。剩下的情形（S 和 T 都是箭头类型或都是记录类型）更有趣。

如果 S = S1 -S2 且 T = T1 -T2，则根据反演引理，我们必须有 L = L1 -L2，并且 S1 <: L1、T1 <: L1、L2 <: S2、L2 <: T2。根据归纳假设，S1 和 T1 的连接 J1 位于 L1 之下，而 S2 和 T2 的交会 M2 位于 L2 之上。根据 S-Arrow，L1 -> L2 <: J1 -> M2。

如果 S 和 T 是记录类型，则根据反演引理，L 也是记录类型。此外，L 必须包含 S 和 T 的所有标签（也许还有更多），并且对应字段必须处于子类型关系中。现在，对于 S 和 T 的交会 M 中的每个标签 m_i，有三种可能性。如果 m_i 在 S 和 T 中都出现，则它在 M 中的类型是它在 S 和 T 中类型的交会，而 L 中对应的类型根据归纳假设是 M 中类型的子类型。另一方面，如果 m_i 只在 S 中出现，则 M 中对应的类型与 S 中相同，而我们已经知道 L 中的类型更小。m_i 只在 T 中出现的情形类似。□

## 16.3.3 解答：此术语的最小类型是 Top——即 Bool 和 {} 的连接。

然而，此术语可类型化这一事实可能应被视为我们语言的一个弱点，因为很难想象程序员真正打算编写这个表达式——毕竟，无法对 Top 类型的值执行任何操作，因此从一开始就没有计算它的意义！应对这一弱点有两种可能的回应。一种是直接从系统中移除 Top，并使 ∨ 成为部分运算。另一种是保留 Top，但使类型检查器在每次遇到其最小类型为 Top 的术语时生成警告。

## 16.3.4 解答：处理 Ref 类型很简单。我们只需在交会和连接算法中添加一条子句：

```
S ∨ T = { ... ... Ref(T₁) ... if S = Ref(S₁), T = Ref(T₁), S₁ <: T₁, and T₁ <: S₁ ... ... }
```

```
S ∧ T = { ... ... Ref(T₁) ... if S = Ref(S₁), T = Ref(T₁), S₁ <: T₁, and T₁ <: S₁ ... ... }
```

然而，当我们使用 Source 和 Sink 构造器对 Ref 进行细化时，我们会遇到一个重大困难：子类型关系不再具有连接（或交会）！例如，类型 Ref{a:Nat;b:Bool} 和 Ref{a:Nat} 既是 Source{a:Nat} 的子类型，也是 Sink{a:Nat;b:Bool} 的子类型，但这些类型没有共同的下界。

有多种方法来解决这一困难。也许最简单的是向系统中添加 Source 或 Sink 之一，但不要两者都加。对于许多应用领域，这将足够。例如，对于 §18.12 中类的细化实现，我们只需要 Source。另一方面，在具有通道类型（§15.5）的并发语言中，我们可能更倾向于只有 Sink，因为这将使我们能够定义一个服务器进程并仅传递


"发送能力" 在其访问通道上（接收能力仅由服务器进程本身需要）。

仅使用 Source 类型时，join 算法在按以下方式细化后仍然完整（我们还需要上面的 Ref 子句；类似的子句也会添加到 meet 算法中）：

```
S v T = {
... Source(J1) if S = Ref(S1) T = Ref(T1)
      S1 v T1 = J1
... Source(J) if S = Source(S1) T = Source(T1)
      S1 v T1 = J1
... Source(J) if S = Ref(S1) T = Source(T1)
      S1 v T1 = J1
... Source(J1) if S = Source(S1) T = Ref(T1)
      S1 v T1 = J1
... ...
}
```

另一个解决方案（由 Hennessy 和 Riely，1998 年提出）是细化 Ref 类型构造子，使其不再接受一个参数，而是接受两个参数：Ref S T 的元素是可以用于存储类型 S 元素并检索类型 T 元素的引用单元。新的 Ref 在其第一个参数上是逆变的，在第二个参数上是协变的。现在 Sink S 可以定义为 Ref S Top 的缩写，Source T 可以定义为 Ref Bot T。

## 16.4.1 解决方案：是：

```
Γ |- t1 : T1 T1 = Bot
Γ |- t2 : T2 Γ |- t3 : T3 T2 v T3 = T
-------------------------------------- (TA-If)
Γ |- if t1 then t2 else t3 : T
```

替代规则

```
Γ |- t1 : T1 T1 = Bot
Γ |- t2 : T2 Γ |- t3 : T3
-------------------------------------- (TA-If)
Γ |- if t1 then t2 else t3 : Bot
```

很有吸引力，而且是安全的（因为 Bot 是空的，t1 的求值永远不会产生常规结果，但该规则会为某些声明性类型规则无法为其分配类型的项分配类型；选择它将破坏定理 16.2.4。

## 17.3.1 解决方案：该解决方案只需将练习 16.3.2 中的算法抄写下来。

```
let rec join tyS tyT =
match (tyS,tyT) with
(TyArr(tyS1,tyS2),TyArr(tyT1,tyT2)) ->
(try TyArr(meet tyS1 tyT1, join tyS2 tyT2)
with Not_found -> TyTop)
| (TyBool,TyBool) ->
TyBool
| (TyRecord(fs), TyRecord(ft)) ->
let labelsS = List.map (fun (li,_) -> li) fs in
let labelsT = List.map (fun (li,_) -> li) ft in
let commonLabels =
List.find_all (fun l -> List.mem l labelsT) labelsS in
let commonFields =
List.map (fun li ->
let tyS = List.assoc li fs in
let tyT = List.assoc li ft in
(li, join tyS tyT))
commonFields in
TyRecord(commonFields)
| _ ->
TyTop

and meet tyS tyT =
match (tyS,tyT) with
(TyArr(tyS1,tyS2),TyArr(tyT1,tyT2)) ->
TyArr(join tyS1 tyT1, meet tyS2 tyT2)
| (TyBool,TyBool) ->
TyBool
| (TyRecord(fs), TyRecord(ft)) ->
let labelsS = List.map (fun (li,_) -> li) fs in
let labelsT = List.map (fun (li,_) -> li) ft in
let allLabels =
List.append
labelsS
(List.find_all
(fun l -> not (List.mem l labelsS)) labelsT) in
let all =
List.map (fun li ->
if List.mem li allLabels then
let tyS = List.assoc li fs in
let tyT = List.assoc li ft in
(li, meet tyS tyT)
else if List.mem li labelsS then
(li, List.assoc li fs)
else
(li, List.assoc li ft))
allLabels in
TyRecord(allFields)
| _ -> raise Not_found

let rec typeof ctx t =
match t with
...
| TmTrue(fi) ->
TyBool
| TmFalse(fi) ->
TyBool
| TmIf(fi,t1,t2,t3) ->
if subtype (typeof ctx t1) TyBool then
join (typeof ctx t2) (typeof ctx t3)
else error fi "guard of conditional not a boolean"
```

## 17.3.2 解决方案：参见 rcssubot 实现。

## 18.6.1 解决方案：

```
DecCounter = {get:Unit->Nat, inc:Unit->Unit, reset:Unit->Unit,
dec:Unit->Unit};

decCounterClass =
\r:CounterRep.
let super = resetCounterClass r in
{get = super.get,
inc = super.inc,
reset = super.reset,
dec = \_:Unit. r.x:=pred(!r.x))};
```

## 18.7.1 解决方案：

```
BackupCounter2 = {get:Unit->Nat, inc:Unit->Unit,
reset:Unit->Unit, backup: Unit->Unit,
reset2:Unit->Unit, backup2: Unit->Unit};

BackupCounterRep2 = {x: Ref Nat, b: Ref Nat, b2: Ref Nat};

backupCounterClass2 =
\r:BackupCounterRep2.
let super = backupCounterClass r in
{get = super.get, inc = super.inc,
reset = super.reset, backup = super.backup,
reset2 = \_:Unit. r.x:=!(r.b2),
backup2 = \_:Unit. r.b2:=(!r.x)};
```

## 18.11.1. 解决方案：

```
instrCounterClass =
\r:InstrCounterRep.
\self: Unit -> InstrCounter.
\_ : Unit.
let super = setCounterClass r self unit in
{get = \_ : Unit. (r.a:=succ((!r.a)); super.get unit),
set = \i:Nat. (r.a:=succ((!r.a)); super.set i),
inc = super.inc,
accesses = \_ : Unit. !(r.a)};
```

```
ResetInstrCounter = {get:Unit -> Nat, set:Nat -> Unit,
inc:Unit -> Unit, accesses:Unit -> Nat,
reset:Unit -> Unit};
```

```
resetInstrCounterClass =
\r:InstrCounterRep.
\self: Unit -> ResetInstrCounter.
\_ : Unit.
let super = instrCounterClass r self unit in
{get = super.get,
set = super.set,
inc = super.inc,
accesses = super.accesses,
reset = \_ : Unit. r.x:=0);
```

```
BackupInstrCounter = {get:Unit -> Nat, set:Nat -> Unit,
inc:Unit -> Unit, accesses:Unit -> Nat,
backup:Unit -> Unit, reset:Unit -> Unit};
```

```
BackupInstrCounterRep = {x: Ref Nat; a: Ref Nat, b: Ref Nat};
```

```
backupInstrCounterClass =
\r:BackupInstrCounterRep.
\self: Unit -> BackupInstrCounter.
\_ : Unit.
let super = resetInstrCounterClass r self unit in
{get = super.get,
set = super.set,
inc = super.inc,
accesses = super.accesses,
reset = \_ : Unit. r.x:=!(r.b),
backup = \_ : Unit. r.b:=!(r.x));
```

```
newBackupInstrCounter =
  \_:Unit. let r = {x=ref 1, a=ref 0, b=ref 0} in
  fix (backupInstrCounterClass r) unit;
```

## 18.13.1 解决方案：测试标识的一种方法是使用引用单元。我们通过一个类型为 Ref Nat 的实例变量 id 扩展了对象的内部表示。

```
IdCounterRep = {x: Ref Nat, id: Ref (Ref Nat)};
```

以及一个仅返回 id 字段的 id 方法：

```
IdCounter = {get:Unit->Nat, inc:Unit->Unit, id:Unit->(Ref Nat)};
idCounterClass =
  \r:IdCounterRep.
    {get = \_:Unit. !(r.x),
     inc = \_:Unit. r.x:=succ(!(r.x)),
     id = \_:Unit. !(r.id)};
```

现在，sameObject 函数接受两个带有 id 方法的对象，并检查 id 方法返回的引用是否相同。

```
sameObject =
  \a:(id:Unit->(Ref Nat)). \b:(id:Unit->(Ref Nat)).
    ((b.id unit) := 1;
     (a.id unit) := 0;
     iszero (!(b.id unit)));
```

这里的技巧是使用别名来测试两个引用单元是否相同：我们确保第二个非零，向第一个赋零，并测试第二个以查看它是否变为零。

## 19.4.1 解决方案：由于每个类声明都必须包含一个 extends 子句，且这些子句不允许是循环的，因此每个类的 extends 子句链最终必须以 Object 结束。

## 19.4.2 解决方案：一个明显的改进是将三个强制转换的类型规则合并为一个

```
Γ ⊢ t₀ : D
---------------- (T-CAST)
Γ ⊢ (C)t₀ : C
```

并放弃"愚蠢转换"的概念。另一个是省略构造函数，因为它们反正什么也不做。

## 19.4.6 解决方案：

- 1. FJ 中接口的表述是常规工作。

- 2. 假设我们声明以下接口：

```
interface A {}
interface B {}
interface C extends A,B {}
interface D extends A,B {}
```

那么 C 和 D 都有 A 和 B 作为共同上界，但没有最小上界。

- 3. 而不是针对条件表达式的标准算法规则，

\(\frac{\Gamma \vdash t_1 : \mathsf{boolean} \quad \Gamma \vdash t_2 : \mathsf{E}_2 \quad \Gamma \vdash t_3 : \mathsf{E}_3}{\Gamma \vdash \mathsf{if}\ t_1\ \mathsf{?}\ t_2\ \mathsf{:}\ t_3 : \mathsf{E}_2 \vee \mathsf{E}_3}\)

Java 使用以下受限规则：

| 规则 | 结论 |
| :--- | :--- |
| \(\frac{\Gamma \vdash t_1 : \mathsf{boolean} \quad \Gamma \vdash t_2 : \mathsf{E}_3 \quad \Gamma \vdash t_3 : \mathsf{E}_3}{\Gamma \vdash \mathsf{if}\ t_1\ \mathsf{?}\ t_2\ \mathsf{:}\ t_3 : \mathsf{E}_3}\) | |
| \(\frac{\Gamma \vdash t_1 : \mathsf{boolean} \quad \Gamma \vdash t_2 : \mathsf{E}_2 \quad \Gamma \vdash t_3 : \mathsf{E}_3}{\Gamma \vdash \mathsf{if}\ t_1\ \mathsf{?}\ t_2\ \mathsf{:}\ t_3 : \mathsf{E}_2 \lll \mathsf{E}_3}\) | |
| \(\frac{\Gamma \vdash t_1 : \mathsf{boolean} \quad \Gamma \vdash t_2 : \mathsf{E}_2 \quad \Gamma \vdash t_3 : \mathsf{E}_3}{\Gamma \vdash \mathsf{if}\ t_1\ \mathsf{?}\ t_2\ \mathsf{:}\ t_3 : \mathsf{E}_2}\) | |

这些直观上是合理的，但它们与 FJ 中使用的小步操作语义风格交互不佳——类型保存属性实际上是错误的！（很容易构造一个示例来证明这一点。）

## 19.4.7 解决方案：令人惊讶的是，处理 super 比处理 self 更难，因为我们需要某种方式来记住“当前执行的方法体”来自哪个类。至少有两种方法可以做到这一点：

- 1. 用一些指示来注释术语，以指明应在哪里查找 super 引用。

- 2. 添加一个预处理步骤，在其中重写整个类表，将对 super 的引用转换为对 this 的引用，并带有“修饰”名称以指示它们来自哪个类。

## 19.5.1 解决方案：在给出主证明之前，我们先开发一些所需的引理。一如既往，关键的一个（A.14）涉及类型和替换。

## A.13 引理：如果 \(mtype(m, D) = \overline{C} \to C_0\)，则对于所有 \(C \lll D\)，\(mtype(m, C) = \overline{C} \to C_0\)。

证明：对 \(C \lll D\) 的推导进行简单归纳。注意，无论 m 是否在 \(CT(C)\) 中定义，\(mtype(m, C)\) 应与 \(mtype(m, E)\) 相同，其中 \(CT(C) = \mathsf{class}\ C\ \mathsf{extends}\ E\ \{\dots\}\)。




## A.14 引理 [项替换保持类型]: 如果 \(\Gamma, \overline{\mathsf{x}} : \overline{\mathsf{B}} \vdash \mathsf{t} : \mathsf{D}\) 且 \(\Gamma \vdash \overline{\mathsf{s}} : \overline{\mathsf{A}}\)，其中 \(\overline{\mathsf{A}} <: \overline{\mathsf{B}}\)，则对于某个 \(\mathsf{C} <: \mathsf{D}\)，有 \(\Gamma \vdash [\overline{\mathsf{x}} \mapsto \overline{\mathsf{s}}]\mathsf{t} : \mathsf{C}\)。

证明。对 \(\Gamma, \overline{\mathsf{x}} : \overline{\mathsf{B}} \vdash \mathsf{t} : \mathsf{D}\) 的推导进行归纳。直觉与带子类型的 lambda 演算完全相同；当然，细节略有不同。最有趣的情况是最后两个。

情况 T-VAR: \(\mathsf{t} = \mathsf{x} \quad \mathsf{x} : \mathsf{D} \in \Gamma\) 如果 \(\mathsf{x} \notin \overline{\mathsf{x}}\)，则结果自明，因为 \([\overline{\mathsf{x}} \mapsto \overline{\mathsf{s}}]\mathsf{x} = \mathsf{x}\)。另一方面，如果 \(\mathsf{x} = \mathsf{x}_i\) 且 \(\mathsf{D} = \mathsf{B}_i\)，那么，由于 \([\overline{\mathsf{x}} \mapsto \overline{\mathsf{s}}]\mathsf{x} = \mathsf{s}_i\)，取 \(\mathsf{C} = \mathsf{A}_i\) 即可完成此情况。

情况 T-FIELD: \(\mathsf{t} = \mathsf{t}_0 . \mathsf{f}_i \quad \Gamma, \overline{\mathsf{x}} : \overline{\mathsf{B}} \vdash \mathsf{t}_0 : \mathsf{D}_0 \quad \text{fields}(\mathsf{D}_0) = \overline{\mathsf{C}} \overline{\mathsf{f}} \quad \mathsf{D} = \mathsf{C}_i\) 根据归纳假设，存在某个 \(\mathsf{C}_0\) 使得 \(\Gamma \vdash [\overline{\mathsf{x}} \mapsto \overline{\mathsf{s}}]\mathsf{t}_0 : \mathsf{C}_0\) 且 \(\mathsf{C}_0 <: \mathsf{D}_0\)。很容易检查 \(\text{fields}(\mathsf{C}_0) = (\text{fields}(\mathsf{D}_0), \overline{\mathsf{B}})\overline{\mathsf{g}}\) 对某些 \(\overline{\mathsf{B}} \overline{\mathsf{g}}\) 成立。因此，根据 T-FIELD，\(\Gamma \vdash ([\overline{\mathsf{x}} \mapsto \overline{\mathsf{s}}]\mathsf{t}_0) . \mathsf{f}_i : \mathsf{C}_i\)。

情况 T-INVK: \(\mathsf{t} = \mathsf{t}_0 . \mathsf{m}(\overline{\mathsf{t}}) \quad \Gamma, \overline{\mathsf{x}} : \overline{\mathsf{B}} \vdash \mathsf{t}_0 : \mathsf{D}_0 \quad \text{mtype}(\mathsf{m}, \mathsf{D}_0) = \overline{\mathsf{E}} \to \mathsf{D} \quad \Gamma, \overline{\mathsf{x}} : \overline{\mathsf{B}} \vdash \overline{\mathsf{t}} : \overline{\mathsf{C}} \quad \overline{\mathsf{C}} <: \overline{\mathsf{E}}\) 根据归纳假设，存在某些 \(\mathsf{C}_0\) 和 \(\overline{\mathsf{C}}\) 使得：

\(\Gamma \vdash [\overline{\mathsf{x}} \mapsto \overline{\mathsf{s}}]\mathsf{t}_0 : \mathsf{C}_0 \quad \mathsf{C}_0 <: \mathsf{D}_0 \quad \Gamma \vdash [\overline{\mathsf{x}} \mapsto \overline{\mathsf{s}}]\overline{\mathsf{t}} : \overline{\mathsf{C}} \quad \overline{\mathsf{C}} <: \overline{\mathsf{B}}\).

根据引理 A.13，\(\text{mtype}(\mathsf{m}, \mathsf{C}_0) = \overline{\mathsf{E}} \to \mathsf{D}\)。而且，根据 <: 的传递性，\(\overline{\mathsf{C}} <: \overline{\mathsf{B}}\)。因此，根据 T-INVK，\(\Gamma \vdash [\overline{\mathsf{x}} \mapsto \overline{\mathsf{s}}]\mathsf{t}_0 . \mathsf{m}([\overline{\mathsf{x}} \mapsto \overline{\mathsf{s}}]\overline{\mathsf{t}}) : \mathsf{D}\)。

情况 T-NEW: \(\mathsf{t} = \text{new D}(\overline{\mathsf{C}}) \quad \text{fields}(\mathsf{D}) = \overline{\mathsf{B}} \overline{\mathsf{f}} \quad \Gamma, \overline{\mathsf{x}} : \overline{\mathsf{B}} \vdash \overline{\mathsf{t}} : \overline{\mathsf{C}} \quad \overline{\mathsf{C}} <: \overline{\mathsf{B}}\) 根据归纳假设，\(\Gamma \vdash [\overline{\mathsf{x}} \mapsto \overline{\mathsf{s}}]\overline{\mathsf{t}} : \overline{\mathsf{E}}\) 对某些 \(\overline{\mathsf{E}}\) 与 \(\overline{\mathsf{E}} <: \overline{\mathsf{C}}\) 成立。根据 <: 的传递性，我们有 \(\overline{\mathsf{E}} <: \overline{\mathsf{B}}\)。因此，根据 T-NEW，\(\Gamma \vdash \text{new D}([\overline{\mathsf{x}} \mapsto \overline{\mathsf{s}}]\overline{\mathsf{t}}) : \mathsf{D}\)。

情况 T-UCAST: \(\mathsf{t} = (\mathsf{D})\mathsf{t}_0 \quad \Gamma, \overline{\mathsf{x}} : \overline{\mathsf{B}} \vdash \mathsf{t}_0 : \mathsf{C} \quad \mathsf{C} <: \mathsf{D}\) 根据归纳假设，存在某个 \(\mathsf{E}\) 使得 \(\Gamma \vdash [\overline{\mathsf{x}} \mapsto \overline{\mathsf{s}}]\mathsf{t}_0 : \mathsf{E}\) 且 \(\mathsf{E} <: \mathsf{C}\)。根据 <: 的传递性，我们有 \(\mathsf{E} <: \mathsf{D}\)，从而根据 T-UCAST 得到 \(\Gamma \vdash (\mathsf{D})([\overline{\mathsf{x}} \mapsto \overline{\mathsf{s}}]\mathsf{t}_0) : \mathsf{D}\)。

情况 T-DCAST: \(\mathsf{t} = (\mathsf{D})\mathsf{t}_0 \quad \Gamma, \overline{\mathsf{x}} : \overline{\mathsf{B}} \vdash \mathsf{t}_0 : \mathsf{C} \quad \mathsf{D} <: \mathsf{C} \quad \mathsf{D} \neq \mathsf{C}\) 根据归纳假设，存在某个 \(\mathsf{E}\) 使得 \(\Gamma \vdash [\overline{\mathsf{x}} \mapsto \overline{\mathsf{s}}]\mathsf{t}_0 : \mathsf{E}\) 且 \(\mathsf{E} <: \mathsf{C}\)。如果 \(\mathsf{C} <: \mathsf{D}\) 或 \(\mathsf{D} <: \mathsf{E}\)，则分别根据 T-UCAST 或 T-DCAST 得到 \(\Gamma \vdash (\mathsf{D})([\overline{\mathsf{x}} \mapsto \overline{\mathsf{s}}]\mathsf{t}_0) : \mathsf{D}\)。另一方面，如果 \(\mathsf{D} \not<: \mathsf{E}\) 和 \(\mathsf{E} \not<: \mathsf{D}\) 都成立，则根据 T-SCAST 得到 \(\Gamma \vdash (\mathsf{D})([\overline{\mathsf{x}} \mapsto \overline{\mathsf{s}}]\mathsf{t}_0) : \mathsf{D}\)（伴有一个愚蠢的警告）。

情况 T-SCAST: \(\mathsf{t} = (\mathsf{D})\mathsf{t}_0 \quad \Gamma, \overline{\mathsf{x}} : \overline{\mathsf{B}} \vdash \mathsf{t}_0 : \mathsf{C} \quad \mathsf{D} <: \mathsf{C} \quad \mathsf{C} <: \mathsf{D}\) 根据归纳假设，存在某个 \(\mathsf{E}\) 使得 \(\Gamma \vdash [\overline{\mathsf{x}} \mapsto \overline{\mathsf{s}}]\mathsf{t}_0 : \mathsf{E}\) 且 \(\mathsf{E} <: \mathsf{C}\)。这意味着 \(\mathsf{E} \not<: \mathsf{D}\)。（要理解这一点，注意 FJ 中每个类只有一个超类。因此，如果 \(\mathsf{E} <: \mathsf{C}\) 和 \(\mathsf{E} <: \mathsf{D}\) 都成立，那么要么 \(\mathsf{C} <: \mathsf{D}\)，要么 \(\mathsf{D} <: \mathsf{C}\)。）所以，根据 T-SCAST，\(\Gamma \vdash (\mathsf{D})([\overline{\mathsf{x}} \mapsto \overline{\mathsf{s}}]\mathsf{t}_0) : \mathsf{D}\)（伴有一个愚蠢的警告）。

## A.15 引理 [弱化]: 如果 \(\Gamma \vdash t : C\)，则 \(\Gamma, x : \mathsf{D} \vdash t : C\)。

证明：直接归纳。

## A.16 引理: 如果 \(\text{mtype}(m, C_0) = \overline{\mathsf{D}} \to \mathsf{D}\)，且 \(\text{mbody}(m, C_0) = (\overline{\mathbf{x}} \ \mathbf{t})\)，则对于某些 \(D_0\) 和某些 \(C <: D\)，我们有 \(C_0 <: D_0\) 且 \(\mathbf{x} : \overline{\mathbf{T}}, \mathbf{this} : \mathsf{D}_0 \vdash \mathbf{t} : C\)。

证明：对 \(\text{mbody}(m, C_0)\) 的推导进行归纳。基本情况（其中 \(m\) 在 \(C_0\) 中定义）很容易，因为 \(m\) 在 \(CT(C_0)\) 中定义，且类表的良构性意味着我们必须通过 T-METHOD 推导出 \(\overline{\mathbf{x}} : \overline{\mathbf{T}}, \mathbf{this} : C_0 \vdash \mathbf{t} : C\)。归纳步骤也很简单。

我们现在准备好给出类型安全定理的证明了。

定理 19.5.1 的证明：对 \(\mathbf{t} \to \mathbf{t}'\) 的推导进行归纳，并对最后一条规则进行情况分析。注意在倒数第二个子情况 T-DCAST 中是如何生成愚蠢警告的。

情况 E-PROJNEW: \(\mathbf{t} = \text{new } C_0(\overline{\mathbf{v}}).f_i \quad \mathbf{t}' = \mathbf{v}_i \quad \text{fields}(C_0) = \overline{\mathsf{D}} \ \overline{\mathbf{f}}\)

从 \(\mathbf{t}\) 的形式来看，\(\Gamma \vdash \mathbf{t} : C\) 推导中的最后一条规则必须是 T-FIELD，其前提为 \(\Gamma \vdash \text{new } C_0(\overline{\mathbf{v}}) : D_0\)（某些 \(D_0\)），且 \(C = D_i\)。同样，\(\Gamma \vdash \text{new } C_0(\overline{\mathbf{v}}) : D_0\) 推导中的最后一条规则必须是 T-NEW，其前提为 \(\Gamma \vdash \overline{\mathbf{v}} : \overline{\mathbf{C}}\) 和 \(\overline{\mathbf{C}} <: \overline{\mathsf{D}}\)，且 \(D_0 = C_0\)。特别是，\(\Gamma \vdash \mathbf{v}_i : C_i\)，由于 \(C_i <: D_i\)，这完成了此情况。

情况 E-INVKNEW: \(\mathbf{t} = (\text{new } C_0(\overline{\mathbf{v}})).m(\overline{\mathbf{t}}) \quad \mathbf{t}' = [\overline{\mathbf{v}}/\overline{\mathbf{x}}, \text{new } C_0(\overline{\mathbf{v}})/\mathbf{this}] \mathbf{t}_0 \quad \text{mbody}(m, C_0) = (\overline{\mathbf{x}}, \mathbf{t}_0)\)

\(\Gamma \vdash \mathbf{t} : C\) 推导中的最后规则必须是 T-INVK 和 T-NEW，其前提为

```
\(\Gamma \vdash \text{new } C_0(\overline{\mathbf{v}}) : C_0 \quad \Gamma \vdash \overline{\mathbf{v}} : \overline{\mathbf{C}} \quad \overline{\mathbf{C}} <: \overline{\mathbf{D}} \quad \text{mtype}(m, C_0) = \overline{\mathbf{D}} \to C\)。
```

根据引理 A.16，对于某些 \(D_0\) 和 \(B\)，我们有 \(\overline{\mathbf{x}} : \overline{\mathbf{T}}, \mathbf{this} : \mathsf{D}_0 \vdash \mathbf{t}_0 : B\)，且 \(C_0 <: D_0\) 与 \(B <: C\)。根据引理 A.15，\(\Gamma, \overline{\mathbf{x}} : \overline{\mathbf{T}}, \mathbf{this} : \mathsf{D}_0 \vdash \mathbf{t}_0 : B\)。然后，根据引理 A.14，\(\Gamma \vdash [\overline{\mathbf{v}}/\overline{\mathbf{x}}, \text{new } C_0(\overline{\mathbf{v}})/\mathbf{this}] \mathbf{t}_0 : E\) 对某些 \(E <: B\) 成立。根据 <: 的传递性，我们得到 \(E <: C\)。取 \(C' = E\) 完成此情况。

情况 E-CASTNEW: \(\mathbf{t} = (\mathsf{D}) (\text{new } C_0(\overline{\mathbf{v}})) \quad C_0 <: \mathsf{D} \quad \mathbf{t}' = \text{new } C_0(\overline{\mathbf{v}})\)

\(\Gamma \vdash (\mathsf{D}) (\text{new } C_0(\overline{\mathbf{v}})) : C\) 的证明必须以 T-UCAST 结束，因为以 T-SCAST 或 T-DCAST 结束将与假设 \(C_0 <: \mathsf{D}\) 矛盾。T-UCAST 的前提给出了 \(\Gamma \vdash \text{new } C_0(\overline{\mathbf{v}}) : C_0\) 和 \(\mathsf{D} = C\)，从而完成此情况。

一致性规则的情况很简单。我们只展示其中一个：



### Case T-CAST: t = (D)t0, t' = (D)t'0, t0 → t'0
根据最后使用的类型规则，共有三种子情况。

### Subcase T-UCAST: Γ ⊢ t0 : C0, C0 <: D, D = C
根据归纳假设，Γ ⊢ t0 : C'0，其中 C'0 <: C0。由于 <: 的传递性，C'0 <: C。因此，根据 T-UCAST，Γ ⊢ (C)t0 : C（没有额外的愚蠢警告）。

### Subcase T-DCAST: Γ ⊢ t0 : C0, D <: C0, D = C
根据归纳假设，Γ ⊢ t0 : C'0，其中 C'0 <: C0。如果 C'0 <: C 或 C <: C'0，则根据 T-UCAST 或 T-DCAST，Γ ⊢ (C)t0 : C（没有任何额外的愚蠢警告）。另一方面，如果 C'0 <: C 和 C <: C'0 同时成立，则根据 T-SCAST，Γ ⊢ (C)t0 : C 并伴有愚蠢警告。

### Subcase T-SCAST: Γ ⊢ t0 : C0, D <: C0, D = C
根据归纳假设，Γ ⊢ t0 : C'0，其中 C'0 <: C0。此时，C'0 <: C 和 C <: C'0 也都成立。因此，Γ ⊢ (C)t0 : C 并伴有愚蠢警告。□

## 20.1.1 SOLUTION:

```
Tree = μX. <leaf:Unit, node:{Nat,X,X}>;
leaf = <leaf=unit> as Tree;
▶ leaf : Tree
node = An:Nat. λt1:Tree. λt2:Tree. <node={n,t1,t2}> as Tree;
▶ node : Nat → Tree → Tree → Tree
isleaf = λl:Tree. case l of <leaf=u> => true | <node=p> => false;
▶ isleaf : Tree → Bool
label = λl:Tree. case l of <leaf=u> => 0 | <node=p> => p.1;
▶ label : Tree → Nat
left = λl:Tree. case l of <leaf=u> => leaf | <node=p> => p.2;
▶ left : Tree → Tree
right = λl:Tree. case l of <leaf=u> => leaf | <node=p> => p.3;
▶ right : Tree → Tree
append = fix (λf:NatList->NatList->NatList.
Λl1:NatList. Λl2:NatList.
if isnil l1 then l2 else
cons (hd l1) (f (tl l1) l2));
```

## 20.1.2 SOLUTION:

```
fib = fix (Λf: Nat->Nat->Stream. Λm:Nat. Λn:Nat. Λ_:Unit.
{n, f n (plus m n)} 0 1;
```

```
> fib : Stream
```

## 20.1.3 SOLUTION:

```
Counter = μC. {get:Nat, inc:Unit->C, dec:Unit->C,
reset:Unit->C, backup:Unit->C};
c = let create =
fix (Λcr: {x:Nat,b:Nat}->Counter. Λs: {x:Nat,b:Nat}.
{get = s.x,
inc = Λ_:Unit. cr {x=succ(s.x), b=s.b},
dec = Λ_:Unit. cr {x=pred(s.x), b=s.b},
backup = Λ_:Unit. cr {x=s.x,b=s.x},
reset = Λ_:Unit. cr {x=s.x,b=s.b} })
in create {x=0,b=0};
```

```
> c : Counter
```

## 20.1.4 SOLUTION:

```
D = μX. <nat:Nat, bool:Bool, fn:X->X>;
lam = λf:D->D. <fn=> as D;
ap = λf:D. λa:D.
 case f of
 <nat=> => diverge₀ unit
 | <bool=> => diverge₀ unit
 | <fn=> => f a;
ifd = λb:D. λt:D. λe:D.
 case b of
 <nat=> => diverge₀ unit
 | <bool=> => (if b then t else e)
 | <fn=> => diverge₀ unit;
tru = <bool=true> as D;
fls = <bool=false> as D;
ifd fls one zero;
▸ <nat=0> as D : D
ifd fls one fls;
▸ <bool=false> as D : D
```

那些对我们能在此系统中对类型不当的术语进行编码这一事实感到担忧的读者应当注意，我们所做的是构建一种数据结构，用于在带递归类型的简单类型 lambda 演算的元语言中表示未类型化术语的对象语言。我们能做到这一点并不比以下事实更令人惊讶：在本书实现章节中一直使用的事实，即我们可以将各种类型化和未类型化 lambda 演算的术语表示为 ML 中的数据结构。

## 20.1.5 SOLUTION:

```
lam = λf:D->D. <fn=> as D;
ap = λf:D. λa:D. case f of
 <nat=> => diverge₀ unit
 | <fn=> => f a
 | <rcd=> => diverge₀ unit;
rcd = λfields:Nat->D. <rcd=fields> as D;
prj = λf:D. λn:Nat. case f of
 <nat=> => diverge₀ unit
 | <fn=> => diverge₀ unit
 | <rcd=r> => r n;
myrcd = rcd (λn:Nat.
 if iszero n then zero
 else if iszero (pred n) then one
 else diverge₀ unit);
```

## 20.2.1 SOLUTION: 以下是一些以等递归形式呈现的更有趣的示例：

```
Hungry = μA. Nat -> A;
f = fix (λf: Nat->Hungry. λn:Nat. fold [Hungry] f);
ff = fold [Hungry] f;
ff1 = (unfold [Hungry] ff) 0;
ff2 = (unfold [Hungry] ff1) 2;
```

```
fixr = 
λf:T->T.
(λx:(μA.A->T). f ((unfold [μA.A->T] x) x))
(fold [μA.A->T] (λx:(μA.A->T). f ((unfold [μA.A->T] x) x)));
```

```
D = μX. X->X;
lam = λf:D->D. fold [D] f;
ap = λf:D. λa:D. (unfold [D] f) a;
```

```
Counter = μC. {get:Nat, inc:Unit->C};
c = let create = fix (λcr: {x:Nat}->Counter. λs: {x:Nat}.
fold [Counter]
{get = s.x,
inc = λ_:Unit. cr {x = succ(s.x)}})
in create {x=0};
c1 = (unfold [Counter] c).inc unit;
(unfold [Counter] c1).get;
```

## 21.1.7 SOLUTION:

| E2(Ø) = {a} | E2({a,b}) = {a,c} |
| E2({a}) = {a} | E2({a,c}) = {a,b} |
| E2({b}) = {a} | E2({b,c}) = {a,b} |
| E2({c}) = {a,b} | E2({a,b,c}) = {a,b,c} |

E2-闭集为 {a} 和 {a,b,c}。E2-一致集为 Ø、{a} 和 {a,b,c}。E2 的最小不动点是 {a}。最大不动点是 {a,b,c}。

## 21.1.9 SOLUTION: 要证明自然数上的普通归纳原理，我们按如下步骤进行。定义生成函数 F ∈ P(N) → P(N) 为

```
F(X) = {0} ∪ {i + 1 | i ∈ X}.
```

现在，假设我们有一个谓词（即一组数字）P，使得 P(0) 成立，且 P(i) 蕴含 P(i+1)。那么，从 F 的定义可以很容易看出，\( X \subseteq P \) 蕴含 \( F(X) \subseteq P \)，即 \( P \) 是 \( F \)-闭的。根据归纳原理，\( \mu F \subseteq P \)。但 \( \mu F \) 是自然数的全集（事实上，这可以被视为自然数集的 *定义*），因此对于所有 \( n \in \mathbb{N} \)，\( P(n) \) 都成立。

对于字典序归纳，定义 \( F \in P(\mathbb{N} \times \mathbb{N}) \to P(\mathbb{N} \times \mathbb{N}) \) 为

\( F(X) = \{ (m, n) \mid \forall (m', n') < (m, n), (m', n') \in X \} \)。

现在，假设我们有一个谓词（即一组数对）\( P \)，使得只要对于所有 \( (m', n') < (m, n) \) 都有 \( P(m', n') \)，我们也就有 \( P(m, n) \)。与之前一样，从 \( F \) 的定义可以很容易看出，\( X \subseteq P \) 蕴含 \( F(X) \subseteq P \)，即 \( P \) 是 \( F \)-闭的。根据归纳原理，\( \mu F \subseteq P \)。为了结束证明，我们必须检查 \( \mu F \) 确实是所有数对的集合（这是论证中唯一微妙的地方）。这可以分两步论证。首先，我们指出 \( \mathbb{N} \times \mathbb{N} \) 是 \( F \)-闭的（这直接从 \( F \) 的定义得出）。其次，我们表明 \( \mathbb{N} \times \mathbb{N} \) 的任何真子集都不是 \( F \)-闭的——即，\( \mathbb{N} \times \mathbb{N} \) 是最小的 \( F \)-闭集。要看到这一点，假设存在一个更小的 \( F \)-闭集 \( Y \)，并令 \( (m, n) \) 为不属于 \( Y \) 的 *最小* 数对；根据 \( F \) 的定义，我们看到 \( F(Y) \not\subseteq Y \)，即 \( Y \) 不是闭的——这产生了矛盾。

## 21.2.2 SOLUTION: 定义一棵 *树* 为偏函数 \( T \in \{1, 2\}^* \to \{-, \times, \text{Top}\} \)，满足以下约束：

- \( T(ε) \) 已定义；
- 如果 \( T(\pi, \sigma) \) 已定义，则 \( T(\pi) \) 已定义。

请注意，树节点中符号 \(\to, \times, \text{Top}\) 的出现完全不受约束，例如，带有 Top 的节点可以有非平凡的子节点，等等。与 21.2 节一样，我们将符号 \(\to, \times\) 和 Top 重载为树上的运算符。

所有树的集合被视为宇宙 \( \mathcal{U} \)。生成函数 \( F \) 基于类型的熟悉文法：

\( F(X) = \{ \text{Top} \} \)
\( \quad \cup \{ T_1 \times T_2 \mid T_1, T_2 \in X \} \)
\( \quad \cup \{ T_1 \to T_2 \mid T_1, T_2 \in X \} \)。

从 \( \mathcal{T} \) 和 \( \mathcal{U} \) 的定义可以看出 \( \mathcal{T} \subseteq \mathcal{U} \)，因此比较感兴趣的方程中的集合 \( \mathcal{T} = \nu F \) 和 \( \mathcal{T}_f = \mu F \) 是有意义的。剩下的就是检查这些方程是否成立。

\( T \in \nu F \) 由共归纳原理得出，前提是 \( \mathcal{T} \) 是 \( F \)-一致的。为了得到 \( \nu F \subseteq \mathcal{T} \)，我们需要对任何 \( T \in \nu F \) 检查定义 21.2.1 中的最后两个条件。这可以通过对 \( \pi \) 的长度进行归纳来完成。





\(\mu F \in \mathcal{T}_f\) 由归纳原理得出，因为 \(\mathcal{T}_f\) 是 \(F\)-闭的。要得到 \(\mathcal{T}_f \subseteq \mu F\)，我们通过对 \(T\) 的大小进行归纳论证，\(T \in \mathcal{T}_f\) 蕴含 \(T \in \mu F\)。（\(T \in \mathcal{T}_f\) 的大小可以定义为最长序列 \(\pi \in \{1, 2\}^*\) 的长度，使得 \(T(\pi)\) 有定义。）

### 21.3.3 解：
对 \((\text{Top}, \text{Top} \times \text{Top})\) 不在 \(\nu S\) 中。要看出这一点，只需从 \(S\) 的定义中观察到，该对不在任何 \(X\) 的 \(S(X)\) 中。因此，不存在包含该对的 \(S\)-一致集合，特别是 \(\nu S\)（它是 \(S\)-一致的）不包含它。

### 21.3.4 解：
要举出一对由 \(\nu S\) 相关但不由 \(\mu S\) 相关的树类型的例子，我们可以取任意无限类型 \(T\) 的对 \((T, T)\)。考虑对的集合 \(R = \{(T(\pi), T(\pi)) \mid \pi \in \{1, 2\}^*\}\)。检查 \(S\) 的定义很容易得到 \(R \subseteq S(R)\)，应用共归纳原理得到 \(R \subseteq \nu S\)。那么 \((T, T) \in \nu S\)，因为 \((T, T) \in R\)。另一方面，\((T, T) \notin \mu S\)，因为 \(\mu S\) 只相关有限类型——这可以通过取 \(R'\) 为所有有限类型对的集合，并由归纳原理得到 \(\mu S \subseteq R'\) 来建立。

不存在由 \(\nu S_f\) 相关但不由 \(\mu S_f\) 相关的有限类型对 \((S, T)\)，因为两个不动点重合。这源于这样一个事实：对于任何 \(S, T \in \mathcal{T}_f\)，\((S, T) \in \nu S_f\) 蕴含 \((S, T) \in \mu S\)。由于 \(T\) 是有限树，后述语句反过来可以通过对 \(T\) 归纳得到。需要考虑 \(T\) 为 \(\text{Top}\)、\(T_1 \times T_2\)、\(T_1 \to T_2\) 的情况，检查 \(S_f\) 的定义，并使用等式 \(S_f(\nu S_f) = \nu S_f\) 和 \(S_f(\mu S_f) = \mu S_f\)。

### 21.3.8 解：
首先定义树类型上的恒等关系：\(I = \{(T, T) \mid T \in \mathcal{T}\}\)。如果我们能证明 \(I\) 是 \(S\)-一致的，那么共归纳原理将告诉我们 \(I \subseteq \nu S\)——也就是说，\(\nu S\) 是自反的。要证明 \(I\) 的 \(S\)-一致性，考虑元素 \((T, T) \in I\)，并按 \(T\) 的形式分情况讨论。首先，假设 \(T = \text{Top}\)。那么 \((T, T) = (\text{Top}, \text{Top})\)，按定义在 \(S(I)\) 中。接下来，假设 \(T = T_1 \times T_2\)。那么，由于 \((T_1, T_1), (T_2, T_2) \in I\)，\(S\) 的定义给出 \((T_1 \times T_2, T_1 \times T_2) \in S(I)\)。对于 \(T = T_1 \to T_2\) 亦然。

### 21.4.2 解：
根据共归纳原理，只需证明 \(U \times U\) 是 \(F^{TR}\)-一致的，即 \(U \times U \in F^{TR}(U \times U)\)。假设 \((x, y) \in U \times U\)。任取 \(z \in U\)。那么 \((x, z), (z, y) \in U \times U\)，因此，根据 \(F^{TR}\) 的定义，也有 \((x, y) \in F^{TR}(U \times U)\)。

### 21.5.2 解：
要检查每个可逆性，我们只需检查 \(S_f\) 和 \(S\) 的定义，并确保每个集合 \(G_{(S,T)}\) 最多包含一个元素。

在 \(S_f\) 和 \(S\) 的定义中，每个子句都明确指定了可支持元素的形式及其支持集的内容，因此写下 \(support_{s_i}\) 和 \(support_{t_i}\) 很容易。（与定义 21.8.4 中 \(S_m\) 的支持函数相比）

### 21.5.4 解：
$$ \frac{i}{h} \frac{a}{a} \frac{b}{c} \frac{c}{d} \frac{d}{e} \frac{e}{b} \frac{f}{c} \frac{g}{f} \frac{g}{g} \frac{-}{g} $$

### 21.5.6 解：
不，\(x \in \nu F \setminus \mu F\) 不一定会导致支持图中的循环：它也可能导致无限链。例如，考虑由 \(F(X) = \{0\} \cup \{n \mid n+1 \in X\}\) 定义的 \(F \in \mathcal{P}(\mathbb{N}) \to \mathcal{P}(\mathbb{N})\)。那么 \(\mu F = \{0\}\) 且 \(\nu F = \mathbb{N}\)。此外，对于任何 \(y \in \nu F \setminus \mu F\)，即任何 \(n > 0\)，\(support(n) = \{n+1\}\)，生成一个无限链。

### 21.5.13 解：
首先，考虑部分正确性。每一部分的证明都通过对算法运行的递归结构进行归纳：

- 1. 从 lfp 的定义可以很容易地看出，lfp(X) 可以返回 true 的情况有两种。如果 lfp(X) = true 因为 \(X = \emptyset\)，则显然 \(X \in \mu F\)。另一方面，如果 lfp(X) = true 因为 lfp(support(X)) = true，那么，根据归纳假设，\(support(X) \subseteq \mu F\)，由 Lemma 21.5.8 得出 \(X \in \mu F\)。
- 2. 如果 lfp(X) = false 因为 \(support(X) \uparrow\)，那么根据 Lemma 21.5.8，\(X \notin \mu F\)。否则，lfp(X) = false 因为 lfp(support(X)) = false，并且，根据归纳假设，\(support(X) \not\subseteq \mu F\)。根据 Lemma 21.5.8，\(X \notin \mu F\)。

接下来，我们希望表征那些 lfp 在所有有限输入上都保证终止的生成函数 \(F\)。为此，引入一些新术语会有所帮助。给定一个有限状态生成函数 \(F \in \mathcal{P}(\mathcal{U}) \to \mathcal{P}(\mathcal{U})\)，部分函数 \(\mathit{height}_F \in \mathcal{U} \to \mathbb{N}\)（或简称 \(\mathit{height}\)）是满足以下条件的最小部分函数：^2

$$ \mathit{height}(x) = \begin{cases} 0 & \text{if } support(x) = \emptyset \\ 0 & \text{if } support(x) \uparrow \\ 1 + \max\{\mathit{height}(y) \mid y \in support(x)\} & \text{if } support(x) \neq \emptyset \end{cases} $$

（注意，如果 \(x\) 本身参与可达循环或依赖于循环中的某个元素，则 \(\mathit{height}(x)\) 未定义。）如果 \(\mathit{height}_F\) 是全函数，则称生成函数 \(F\) 为有限高度。很容易检查，如果 \(y \in support(x)\) 且 \(\mathit{height}(x)\) 和 \(\mathit{height}(y)\) 都有定义，则 \(\mathit{height}(y) < \mathit{height}(x)\)。

2. 请注意，这种表述高度定义的方式可以轻松地改写为表示部分函数的关系上的单调函数的最小不动点。

现在，如果 \(F\) 是有限状态且有限高度，那么 lfp(X) 对任何有限输入集 \(X \subseteq \mathcal{U}\) 都会终止。要看出这一点，请注意，由于 \(F\) 是有限状态，从原始调用 lfp(X) 派生的每个递归调用 lfp(Y)，集合 \(Y\) 都是有限的。由于 \(F\) 是有限高度，\(h(Y) = \max\{\mathit{height}(y) \mid y \in Y\}\) 有定义。由于 \(h(Y)\) 随每次递归调用而减小且始终非负，它作为 lfp 的终止度量。

### 21.8.5 解：
\(S_d\) 的定义与 \(S_m\) 相同，只是最后一个子句不包含条件 \(T \neq \mu X.T_1\) 和 \(T \neq \text{Top}\)。要看出 \(S_d\) 不可逆，请注意集合 \(G(\mu X.\mu Y.\text{Top})\) 包含两个生成集，\(\{(\text{Top}, \mu Y.\text{Top})\}\) 和 \(\{(\mu X.\text{Top}, \text{Top})\}\)。（将此集合的内容与函数 \(S_m\) 进行比较。）

由于 \(S_d\) 和 \(S_m\) 的所有子句都相同，除了最后一个，且 \(S_m\) 的最后一个子句是 \(S_d\) 最后一个子句的限制，因此包含关系 \(\nu_{S_m} \subseteq \nu_{S_d}\) 显而易见。另一个包含关系 \(\nu_{S_d} \subseteq \nu_{S_m}\) 可以使用共归纳原理结合以下引理来证明，该引理建立了 \(\nu_{S_d}\) 是 \(S_m\)-一致的。

### A.17 引理：
对于任何两个 \(\mu\)-类型 \(S, T\)，如果 \((S, T) \in \nu_{S_d}\)，则 \((S, T) \in \nu_{S_m}(\nu_{S_d})\)。

证明草图：通过对 \((n, k)\) 进行字典序归纳，其中 \(k = \mu\text{-height}(S)\) 且 \(n = \mu\text{-height}(T)\)。这种归纳验证了非正式的想法：任何 \((S, T) \in \nu_{S_d}\) 的推导都可以转换为同一事实的另一个推导，该推导也恰好是 \((S, T) \in \nu_{S_m}\) 的推导。左 \(\mu\)-折叠规则中的限制规定，转换后的推导具有这样的性质：每个 \(\mu\)-折叠规则应用序列都以一系列左 \(\mu\)-折叠开始，然后是一系列右 \(\mu\)-折叠。

### 21.9.2 解：
```
T ⊢ T       S ⊢ T1       S ⊢ T2
---------   ------------   ------------
S ⊢ T1 × T2 S ⊢ T1 × T2  S ⊢ T1 × T2

S ⊢ T1      S ⊢ T2       S ⊢ [X ↦ μX.T]T
---------   ------------   -------------
S ⊢ T1 → T2 S ⊢ T1 → T2  S ⊢ μX.T
```

（顺便提一下，生成函数 \(TD\) 与本章中考虑过的生成函数不同：它不可逆。例如，\(B \in A \times B \times C\) 由两个集合 \(\{B \in A \times B\}\) 和 \(\{B \in B \times C\}\) 支持，其中任何一个都不是另一个的子集。）

### 21.9.7 解：
\(BU\) 的所有规则都与练习 21.9.2 解答中给出的 \(TD\) 的规则相同，除了以 \(\mu\) 绑定符开头的类型的规则：

```
S ≤ T
-----
[X ↦ μX.T]S ≤ μX.T
```





## 21.11.1 解答：

有很多。一个平凡的例子是 \(\mu X.T\) 和 \([X \mapsto \mu X.T]T\)，适用于几乎任何 T。一个更有趣的例子是 \(\mu X. \text{Nat} \times (\text{Nat} \times X)\) 和 \(\mu X. \text{Nat} \times X\)。

## 22.3.9 解答：

以下是主要的算法约束生成规则：

\(\frac{\Gamma(X) = T}{\Gamma \vdash_F X : T \mid \{\}} \quad \text{(CT-VAR)}\)

\(\frac{\Gamma, X:T_1 \vdash_F t_2 : T_2 \mid C \quad X \notin dom(\Gamma)}{\Gamma \vdash_F \lambda X:T_1.t_2 : T_1 \to T_2 \mid C} \quad \text{(CT-ABS)}\)

\(\frac{\Gamma \vdash_F t_1 : T_1 \mid C_1 \quad \Gamma \vdash_F t_2 : T_2 \mid C_2 \quad F'' = X, F'''}{\Gamma \vdash_F t_1 t_2 : X \mid F'' \cup C_1 \cup C_2 \cup \{T_1 = T_2 \to X\}} \quad \text{(CT-APP)}\)

其余规则类似。原始规则与算法表述的等价性可表述如下：

- 1. （健全性）如果 \(\Gamma \vdash_F t : T \mid C\) 且 \(\Gamma\) 和 \(t\) 中提到的变量不出现在 \(F\) 中，则 \(\Gamma \vdash t : T \mid F \cup C\)。

- 2. （完备性）如果 \(\Gamma \vdash t : T \mid_X C\)，则存在 \(X\) 中名称的某个排列 \(F\)，使得 \(\Gamma \vdash_F t : T \mid \emptyset C\)。

两部分都通过对推导的简单归纳证明。对于第 1 部分中的应用情况，以下引理有用：

如果 \(\Gamma\) 和 \(t\) 中提到的类型变量不出现在 \(F\) 中，且 \(\Gamma \vdash_F t : T \mid C\)，则 \(T\) 和 \(C\) 中提到的类型变量不出现在 \(F \mid F'\) 中。

对于第 2 部分中的对应情况，使用了以下引理：

如果 \(\Gamma \vdash_F t : T \mid_F C\)，则 \(\Gamma \vdash_{F.G} t : T \mid_{F.G} C\)，其中 \(G\) 是任何新鲜变量名序列。

## 22.3.10 解答：

将约束集表示为类型对的列表，约束生成算法是 22.3.9 解答中给出的推理规则的直接转录。

```
let rec recon ctx nextuvar t = match t with
  TmVar(fi, i, _) ->
    let tyT = getTypeFromContext fi ctx i in
    (tyT, nextuvar, [])
  | TmAbs(fi, x, tyT1, t2) ->
    let ctx' = addingbind ctx x (VarBind(tyT1)) in
    let (tyT2,nextuvar2,constr2) = recon ctx' nextuvar t2 in
    (TyArr(tyT1, tyT2), nextuvar2, constr2)
  | TmApp(fi, t1, t2) ->
    let (tyT1, nextuvar1, constr1) = recon ctx nextuvar t1 in
    let (tyT2, nextuvar2, constr2) = recon ctx nextuvar1 t2 in
    let NextUVar(tyX, nextuvar') = nextuvar2 in
    let newconstr = [(tyT1, TyArr(tyT2, TyId(tyX)))] in
    ((TyId(tyX)), nextuvar',
     List.concat [newconstr; constr1; constr2])
  | TmZero(fi) ->
    (TyBool, nextuvar, [])
  | TmSucc(fi, t1) ->
    let (tyT1, nextuvar1, constr1) = recon ctx nextuvar t1 in
    (TyNat, nextuvar1, (tyT1, TyNat) :: constr1)
  | TmPred(fi, t1) ->
    let (tyT1, nextuvar1, constr1) = recon ctx nextuvar t1 in
    (TyNat, nextuvar1, (tyT1, TyNat) :: constr1)
  | TmIsZero(fi, t1) ->
    let (tyT1, nextuvar1, constr1) = recon ctx nextuvar t1 in
    (TyBool, nextuvar1, (tyT1, TyNat) :: constr1)
  | TmTrue(fi) ->
    (TyBool, nextuvar, [])
  | TmFalse(fi) ->
    (TyBool, nextuvar, [])
  | TmIf(fi, t1, t2, t3) ->
    let (tyT1, nextuvar1, constr1) = recon ctx nextuvar t1 in
    let (tyT2, nextuvar2, constr2) = recon ctx nextuvar1 t2 in
    let (tyT3, nextuvar3, constr3) = recon ctx nextuvar2 t3 in
    let newconstr = [(tyT1, TyBool); (tyT2, tyT3)] in
    (tyT3, nextuvar3,
     List.concat [newconstr; constr1; constr2; constr3])
```

## 22.3.11 解答：

fix 表达式的约束生成规则可以直接从图 11-12 中的类型规则 T-Fix 推导出来。

```
Γ ⊢ t₁ : T₁ → X₁   X not mentioned in X₁, F, or t₁   (CT-Fix)
Γ ⊢ fix t₁ : X ⊔ X₁
```

该规则重构 t₁ 的类型（将其称为 T₁），确保 T₁ 对于某个新鲜 X 具有 X → X 的形式，并将 X 作为 fix t₁ 的类型。

letrec 表达式的约束生成规则反过来可以从该规则，连同 letrec 作为派生形式的定义中推导出来。

## 22.4.3 解答：

- {X = Nat, Y = X → X}   [X ~ Nat, Y ~ Nat → Nat]
- {Nat = Nat → X}        [X ~ Nat, Y ~ Nat]
- {X → Y = Y → Z, Z = U → W} [X ~ U → W, Y ~ U → W, Z ~ U → W]
- {Nat = Nat → Y}        不可统一
- {Y = Nat → Y}          不可统一
- {}                     []

## 22.4.6 解答：

本练习所需的主要数据结构是替换的表示。有许多替代方案；一个简单的方案是复用练习 22.3.10 中的 constr 数据类型：替换只是一个约束集，其所有左侧都是统一变量。如果我们定义一个函数 substitnty 来执行将类型替换为单个类型变量

```
let substitnty tX ty tYS =
  let rec f tYS = match tYS with
  | TyArr(tyS1,tyS2) -> TyArr(f tyS1, f tyS2)
  | TyNat -> TyNat
  | TyBool -> TyBool
  | TyId(s) -> if s=tX then ty else TyId(s)
in f tYS
```

那么将整个替换应用于类型可以定义如下：

```
let applysubst constr tY =
  List.fold_left
  (fun tyS (TyId(tx),tyC2) -> substitnty tx tyC2 tyS)
  tY (List.rev constr)
```

统一函数还需要能够将替换应用于某个约束集中的所有类型：

```
let subsinconstr tX ty tConstr =
  List.map
  (fun(tyS1,tyS2) ->
   (substitnty tX ty tyS1, substitnty tX ty tyS2))
  tConstr
```

同样重要的是“发生检查”，用于检测循环依赖：

```
let occursin tX tyT =
  let rec o ty = match ty with
  | TyArr(tyT1,tyT2) -> o tyT1 || o tyT2
  | TyNat -> false
  | TyBool -> false
  | TyId(s) -> (s=tX)
in o tyT
```

统一函数现在是图 22-2 中给出的伪代码的直接转录。通常，它将文件位置和字符串作为额外参数，以便在统一失败时用于打印错误消息。

```
let unify fi ctx msg constr =
  let rec u constr = match constr with
  [] -> []
  | (tYS,TyId(txYS)) :: rest ->
      if tYS = TyId(txYS) then u rest
      else if occursin txYS tYS then
          error (msg ^ "': circular constraints")
      else
          List.append (u (subsinconstr txYS tYS rest))
          [(TyId(txYS),tYS)]
  | (TyId(txYS),tYT) :: rest ->
      if tYT = TyId(txYS) then u rest
      else if occursin txYS tYT then
          error (msg ^ "': circular constraints")
      else
          List.append (u (subsinconstr txYS tYT rest))
          [(TyId(txYS),tYT)]
  | (TyNat,TyNat) :: rest -> u rest
  | (TyBool,TyBool) :: rest -> u rest
  | (TyArr(tyS1,tyS2),TyArr(tyT1,tyT2)) :: rest ->
      u ((tyS1,tyT1) :: (tyS2,tyT2) :: rest)
  | (tYS,tYT) :: rest ->
      error fi "Unsolvable constraints"
in
    u constr
```

这个教学版本的统一器并不努力打印有用的错误消息。在实践中，“解释”类型错误可能是为具有类型重建的语言构建生产编译器中最困难的部分之一。参见 Wand (1986)。

## 22.5.6 解答：

将类型重建算法扩展以处理记录并非简单，尽管可以做到。主要困难在于不清楚应该为记录投影生成什么约束。一种天真的初步尝试是

\(\frac{\Gamma \vdash t : T |_X C}{\Gamma \vdash t.l : X |_{X \cup \{X\}} C \cup \{T = \{l:X\}\}}\)

但这并不令人满意，因为该规则实际上说，字段 `l` 只能从包含 *仅* 字段 `l` 且没有其他字段的记录中投影。

Wand (1987) 提出了一种优雅的解决方案，并由 Wand (1988, 1989b)、Remy (1989, 1990 等人) 进一步发展。我们引入一种新的变量，称为 *行变量*，其范围不是类型，而是字段标签及其关联类型的“行”。使用行变量，字段投影的约束生成规则可以写成

\(\frac{\Gamma \vdash t_0 : T |_X C}{\Gamma \vdash t_0.l_1 : X |_{X \cup \{X, \sigma, \rho\}} C \cup \{T = \{\rho\}, \rho = \underline{1}; X \bowtie \sigma\}} \quad \text{(CT-PROJ)}\)





其中 \(\sigma\) 和 \(\rho\) 是行变量，运算符 \(\oplus\) 合并两行（假设它们的字段不相交）。也就是说，项 t.l 具有类型 X，如果 t 具有带有字段 \(\rho\) 的记录类型，其中 \(\rho\) 包含字段 l:X 和其他一些字段 \(\sigma\)。

此改进算法生成的约束比原始重构算法中类型之间带有统一变量的简单方程组更复杂，因为新的约束集还涉及结合和交换运算符 \(\oplus\)。需要一种简单的等式统一形式来找到此类约束集的解。

## 23.4.3 解答

```
append = \Lambda X. (fix (\lambda app:(List X) -> (List X) -> (List X).
\lambda l1:List X. \lambda l2:List X.
if isnil [X] l1 then l2
else cons [X] (head [X] l1)
(app [tail [X] l1] l2))));
```

- append : \(\forall\)X. List X -> List X -> List X

```
reverse =
\Lambda X.
(fix (\lambda rev:(List X) -> (List X).
\lambda l:(List X).
if isnil [X] l
then nil [X]
else append [X] (rev (tail [X] l))
(cons [X] (head [X] l) (nil [X]))));
```

- reverse : \(\forall\)X. List X -> List X

## 23.4.5 解答

```
and = \lambda b:(CBool). \lambda c:CBool.
\Lambda X. \lambda t:X. \lambda f:X. b [X] (c [X] t f) f;
```

## 23.4.6 解答

```
iszero = \lambda n:CNat. n [Bool] (\lambda b:Bool. false) true;
```

## 23.4.8 解答

```
pairNat = \lambda n1:CNat. \lambda n2:CNat.
\Lambda X. \lambda f:CNat->CNat->X. f n1 n2;
fstNat = \lambda p:PairNat. p [CNat] (\lambda n1:CNat. \lambda n2:CNat. n1);
sndNat = \lambda p:PairNat. p [CNat] (\lambda n1:CNat. \lambda n2:CNat. n2);
```

## 23.4.9 解答

```
zz = pairNat c0 c0,
f = \lambda p:PairNat. pairNat (sndNat p) (cplus c1 (sndNat p));
prd = \lambda m:CNat. fstNat (m [PairNat] f zz);
```

## 23.4.10 解答

```
vpred = \n:CNat. \X. \Xs:X->X.
\z:X.
(n [(X->X)->X]
(\lambda p:(X->X)->X. \q:(X->X). q (p s))
(\x:X->X. z))
(\x:X. x);
```

- vpred : CNat -> CNat

我要感谢 Michael Levin 让我意识到这个示例。

## 23.4.11 解答

```
head = \X. \default:X. \l:List X.
l [X] (\hd:X. \tl:X. hd) default;
```

## 23.4.12 解答

插入函数是此练习中最棘手的部分。此解法通过将给定列表 l 应用于一个构建两个新列表的函数来工作，一个与原列表相同，另一个包含 e。对于 l 中的每个元素 hd（从右到左处理），该函数接收 hd 以及为 hd 右侧元素已经构建的列表对。新的列表对是通过比较 e 与 hd 构建的：如果 e 较小或相等，则它属于第二个结果列表的开头；因此，我们通过将 e 添加到传入的第一个列表（即尚未包含 e 的列表）的前面来构建第二个结果列表。另一方面，如果 e 大于 hd，则它属于第二个列表的中间某处，我们通过简单地将 hd 追加到传入的已经构建的第二个列表来构建一个新的第二个列表。

```
insert =
\X. \leq:X->X->Bool. \l:List X. \e:X.
let res =
l [Pair (List X) (List X)]
(\hd:X. \acc: Pair (List X) (List X).
let rest = fst [List X] [List X] acc in
let newrest = cons [X] hd rest in
let restwithe = snd [List X] [List X] acc in
let newrestwithe =
if leq e hd
then cons [X] e (cons [X] hd rest)
else cons [X] hd restwithe in
pair [List X] [List X] newrest newrestwithe
in (pair [List X] [List X] (nil [X]) (cons [X] e (nil [X])))
in snd [List X] [List X] res;
```

- insert : \(\forall\)X. (X->X->Bool) -> List X -> List X

接下来，我们需要一个用于数字的比较函数。由于我们使用原始数字，需要使用 fix 来编写它。（我们也可以完全避免使用 fix，这里使用 CNat 而不是 Nat。）

```
leqnat =
fix (\f:Nat->Nat->Bool. \m:Nat. \n:Nat.
if iszero m then true
else if iszero n then false
else f (pred m) (pred n));
```

- leqnat : Nat -> Nat -> Bool

最后，我们通过将列表中的每个元素依次插入到一个新列表中来构建排序函数：

```
sort = \X. \leq:X->X->Bool. \l:List X.
l [List X]
(\hd:X. \rest:List X. insert [X] leq rest hd)
(nil [X]);
```

- sort : \(\forall\)X. (X->X->Bool) -> List X -> List X

为了测试 sort 是否正确，我们构建一个无序列表，

```
l = cons [Nat] 9
(cons [Nat] 2 (cons [Nat] 6 (cons [Nat] 4 (nil [Nat]))));
```

对其进行排序，

```
l = sort [Nat] leqnat l;
```

并读出内容：

```
nth =
\X. \default:X.
fix (\f:(List X) -> Nat -> X. \l:List X. \n:Nat.
if iszero n
then head [X] default l
else f (tail [X] l) (pred n));
```

- nth : \(\forall\)X. X -> List X -> Nat -> X
nth [Nat] 0 1 0;
> 2 : Nat
nth [Nat] 0 1 1;
> 4 : Nat
nth [Nat] 0 1 2;
> 6 : Nat
nth [Nat] 0 1 3;
> 9 : Nat
nth [Nat] 0 1 4;
> 0 : Nat

证明一个类型正确的排序算法可以在 System F 中实现，是 Reynolds (1985) 的一项杰出成就。他的算法与这里提出的略有不同。

## 23.5.1 解答

证明的结构与 9.3.9 几乎完全相同（参见第 107 页）。对于类型应用规则 E-TAPP TABS，我们需要一个额外的替换引理，与引理 9.3.8 相平行（参见第 106 页）。

如果 \(\Gamma, X, \Delta \vdash t : T\)，则 \(\Gamma, [X \rightarrow S]\Delta \vdash [X \rightarrow S]t : [X \rightarrow S]T\)。

此处需要额外的上下文 \(\Delta\) 才能获得足够强的归纳假设；如果省略它，T-Abs 情况将失败。

## 23.5.2 解答

同样，此证明的结构与 \(\lambda\rightarrow\) 的进展证明（定理 9.3.5）非常相似。规范形式引理（9.3.4）扩展了一个额外的情况

如果 v 是类型 \(\forall X. T12\) 的值，则 v = \(\lambda X. t12\)。

这在主证明的类型应用情况中被使用。

## 23.6.3 解答

所有部分都是相对直接的归纳和/或计算论证，除了最后一部分，需要更多洞察力来了解如何将各部分拼凑起来并得出矛盾。Paweł Urzyczyn 提出了此论证的结构。

- (1) 对 t 进行直接归纳，使用类型化的反演引理。

- (2) 我们通过对外部类型抽象和应用的数量进行归纳，证明：

如果 t 具有形式 \(\lambda Z. (r [\overline{B}])\)，其中 \(\overline{Y}\)、\(\overline{B}\) 和 r（r 不一定是暴露的），并且 erase(t) = m 且 \(\Gamma \vdash t : T\)，则存在某个形式为 s = \(\lambda X. (u [\overline{A}])\) 的类型 s（其中 erase(s) = m 且 \(\Gamma \vdash s : T\)，并且 u 是暴露的）。

在基础情况中，没有外部类型抽象或应用——即，r 本身是暴露的，我们已完成。

在归纳情况下，r 的外部构造子要么是类型抽象，要么是类型应用。如果它是类型应用，例如 r_1 [\(\overline{R}\)]，我们将 R 添加到序列 \(\overline{B}\) 并应用归纳假设。如果它是类型抽象，例如 \(\lambda Z. r_1\)，则有两种子情况需要考虑：

- (a) 如果应用序列 \(\overline{B}\) 为空，则我们可以将 Z 添加到抽象序列 \(\overline{Y}\) 并应用归纳假设。

- (b) 如果 \(\overline{B}\) 非空，则我们可以将 t 写为

```
t = \lambda Z. ((\lambda Z. r_1) [B_0] [\overline{B_0}])
```

其中 \(\overline{B} = B_0 \overline{B}\)。但此项包含一个 R-BETA2 可约式；约简此可约式后得到项

```
t' = \lambda Z. ([B_0 \rightarrow Z] r_1) [\overline{B}]
```

其中 [\(B_0 \rightarrow Z\)] r_1 包含比 r 严格更少的外部类型抽象和应用。此外，主归约定理告诉我们 t' 与 t 具有相同的类型。通过应用归纳假设，所需结果随即得出。

- (3) 直接从反演引理得出。

- (4) 从部分 (1)、(3) 和 (2) [两次] 进行直接计算。

- (5) 直接从部分 (2) 和反演引理得出。

- (6) 对 T_1 的大小进行归纳。在基础情况中，当 T_1 是变量时，该变量必须来自 X_1 X_2，因为否则我们将有

```
[X_1 X_2 \rightarrow \overline{A}](\forall Y. T_1) = \forall Y. W = \forall Z. (\forall Y. W) \omega ([X_1 \rightarrow \overline{B}] T_2),
```

这不可能成立（左侧没有箭头，右侧至少有一个）。其他情况直接从归纳假设得出。





(7) 假设，为了矛盾，omega 是可类型化的。那么，根据部分 (1) 和 (3)，存在某个外露项 o = s u，其中

```
erase(s) = \lambda x. x x      erase(u) = \lambda y. y y
\Gamma |- s : U -> V          \Gamma |- u : U.
```

根据部分 (2)，存在项 s' = \lambda \overline{R}. (s_0 [\overline{E}]) 和 u' = \lambda \overline{V}. (u_0 [\overline{F}])，其中 s_0 和 u_0 是外露的，且

```
erase(s_0) = \lambda x. x x      erase(u_0) = \lambda y. y y
\Gamma |- s' : U -> V          \Gamma |- u' : U.
```

由于 s' 具有箭头类型，\overline{R} 必须为空。类似地，由于 s_0 和 u_0 是外露的，它们都必须以抽象开头，因此 \overline{E} 和 \overline{F} 也为空，于是有

```
o' = s' u'
= s_0 (\lambda \overline{V}. u_0)
= (\lambda x: T_x. w) (\lambda \overline{V}. \lambda y: T_y. v),
```

其中 erase(w) = x x 且 erase(v) = y y。根据反演引理，U = T_x 且

```
\Gamma, x : T_x |- w : W       \Gamma, \overline{V}, y : T_y |- v : P.
```

将部分 (4) 应用于其中第一个，要么

- (a) T_x = \forall \overline{X}. X_i，或

- (b) T_x = \forall \overline{X_i}. \overline{T_1 -> T_2} 且，对于某些 \overline{A} 和 \overline{B}，

```
[\overline{X} \overline{X_2} -> A] T_1 = [\overline{X_1} -> B] (\forall \overline{Z}. T_1 -> T_2).
```

根据部分 (5)，T_x 必须具有第二种形式，因此，根据部分 (6)，T_1 的最左叶是 X_i \overline{X_i} X_2。

现在，将部分 (4) 应用于类型判断 \Gamma, \overline{V}, y : T_y |- v : P，要么

- (a) T_y = \forall \overline{Y}. Y_i，或

- (b) T_y = \forall \overline{Y_i}. \overline{S_1 -> S_2} 且，对于某些 \overline{C} 和 \overline{D}，

```
[\overline{Y_1} \overline{Y_2} -> C] S_1 = [\overline{Y_1} -> D] (\forall \overline{Z'}. S_1 -> S_2).
```

在前一种情况下，我们立即有 T_y 的最左叶是 Y_1 \in \overline{Y}。在后一种情况下，我们可以用 (6) 看出，同样，T_y 的最左叶是 Y_1 \in \overline{Y} \overline{Y}_2。

但是，从 o' 的形状和反演引理，我们有

```
\nabla \overline{V}. T_y - V = T_X
= \nabla \overline{X_1} \overline{X_2} . T_1 - T_2,
```

因此，特别是，T_y = T_1。换句话说，T_1 的最左叶与 T_y 的相同。总之，我们有 T_X = \nabla \overline{X_1} \overline{X_2} . (\nabla \overline{V} . S) - T_2，且 leftmost-leaf(S) = X_1 \in \overline{X} \overline{X}_2 和 leftmost-leaf(S) = Y_1 \in \overline{Y} \overline{Y}。由于变量 \overline{X_1} \overline{X_2} 和 \nabla 在不同位置绑定，我们已经得出矛盾：我们最初假设 omega 可类型化必定是错误的。

## 23.7.1 解答：

```
let r = \lambda X. ref (\lambda x: X. x) in
(r[Nat] := (\lambda x:Nat. succ x);
(! (r[Bool]))) true;
```

## 24.1.1 解答：包 p6 提供一个常量 a 和一个函数 f，但这些组件的类型允许的唯一操作是将 f 应用若干次然后丢弃结果。包 p7 允许我们使用 f 创建类型 X 的值，但我们无法对这些值做任何操作。在 p8 中，两个组件都可以使用，但现在没有任何隐藏内容——我们完全可以舍弃存在性包装。

## 24.2.1 解答：

```
stackADT =
{*List Nat,
 {new = nil Nat,
 push = \lambda n:Nat. \lambda s:List Nat. cons [Nat] n s,
 top = \lambda s:List Nat. head [Nat] s,
 pop = \lambda s:List Nat. tail [Nat] s,
 isempty = isnil [Nat]}
 as \exists Stack, {new: Stack, push: Nat -> Stack -> Stack, top: Stack -> Nat,
 pop: Stack -> Stack, isempty: Stack -> Bool}};
```

```
> stackADT : ∃Stack,
 {new:Stack,push:Nat -> Stack -> Stack,top:Stack -> Nat,
 pop:Stack -> Stack,isempty:Stack -> Bool}
```

```
let {Stack,stack} = stackADT in
stack.top (stack.push 5 (stack.push 3 stack.new));
```

- > 5 : Nat

## 24.2.2 解答：

```
counterADT =
{*Ref Nat,
{new = _\:Unit.ref 1,
get = \r:Ref Nat. !r,
inc = \r:Ref Nat. r := succ(!r)}
as {∃Counter,
{new = Unit->Counter, get: Counter->Nat, inc: Counter->Unit}}
```

```
> counterADT : {∃Counter,
{new = Unit->Counter, get:Counter->Nat,
inc:Counter->Unit}}
```

## 24.2.3 解答：

```
FlipFlop = {∃X, {state:X, methods: {read: X->Bool, toggle: X->X,
reset: X->X}}};
f = {*Counter,
{state = zeroCounter,
methods = {read = \s:Counter. iseven (sendget s),
toggle = \s:Counter. sendinc s,
reset = \s:Counter. zeroCounter}}}
as FlipFlop;
> f : FlipFlop
```

## 24.2.4 解答：

```
c = {*Ref Nat,
{state = ref 5,
methods = {get = \x:Ref Nat. !x,
inc = \x:Ref Nat. (x := succ(!x); x)}}}
as Counter;
```

## 24.2.5 解答：这种类型将允许我们实现带有并集方法的集合对象，但会阻止我们使用它们。要调用此类对象的并集方法，我们需要传递两个具有完全相同表示类型 X 的值。但这些值不能来自两个不同的集合对象，因为要获得两个状态，我们需要打开两个对象，这将绑定两个不同的类型变量；第二个集合的状态无法传递给第一个的并集操作。（这不仅仅是类型检查器的固执：很容易看出，将一个集合的具体表示传递给另一个集合的并集操作是不健全的，因为第二个集合的表示通常可能与第一个截然不同。）因此，NatSet 类型的这个版本只允许我们对一个集合与其自身取并集！

## 24.3.2 解答：至少，我们需要证明存在性的类型和计算规则被翻译保留——也就是说，如果我们写 [[—]] 为执行所有这些翻译的函数，那么 Γ ⊢ t : T 蕴含 [[Γ]] ⊢ [[t]] : [[T]]，且 t → t′ 蕴含 [[t]] → [[t′]]。这些性质易于检查。我们还可能希望逆命题也成立——即，带有存在性的语言中的类型错误项总是被翻译为类型错误项，卡住项总是被翻译为卡住项；遗憾的是，这些性质不成立：例如，翻译将类型错误（且卡住）的项 {*Nat, 0} as {∃X.X}[Bool] 映射为一个类型正确（且未卡住）的项。

## 24.3.3 解答：我不知道有任何地方写出了这一点。似乎这是可能的，但转换不会是局部语法糖——它需要一次性应用于整个程序。

## 25.2.1 解答：类型 T 在截止值 c 以上的 d-位移，写作 !c^d (T)，定义如下：

```
!c^d (k)   =   { k       if k < c
                { k + d     if k ≥ c
!c^d (T1 → T2) = !c^d (T1) → !c^d (T2)
!c^d (∀X.T1)   =   ∀X. !c+1^d (T1)
!c^d ({*, T1}) = {*, !c+1^d (T1)}
```

写 !0^d (T) 为类型 T 中所有变量的 d-位移，即 !d (T)。

## 25.4.1 解答：它为类型变量 X 腾出空间。将 v12 替换到 t2 中的结果应该在形如 Γ, X 的上下文中良好定界，而原始 v12 是相对于仅 Γ 定义的。

## 26.2.3 解答：需要完整 Fc 规则的一个地方是 Abadi, Cardelli, 和 Viswanathan (1996) 的对象编码，也在 Abadi 和 Cardelli (1996) 中描述。

## 26.3.4 解答：

```
spluszz = \n:SZero. \m:SZero.
          \X. \X <: X. \X <: X. \X <: S-. \z:Z.
          n [X] [S] [z] [m [X] [S] [Z] s z);
splusn = \n:SPos. \m:SNat.
         \X. \X <: X. \X <: X. \X <: S-. \z:Z.
         n [X] [S] [z] [m [X] [S] [Z] s z);
splusn : SPos → SNat → SPos
```

## 26.3.5 解答：

```
SBool = ∀X. ∀T<:X. ∀F<:X. T→F→X;
STrue = ∀X. ∀T<:X. ∀F<:X. T→F→T;
SFalse = ∀X. ∀T<:X. ∀F<:X. T→F→F;
tru = ∀X. ∀T<:X. ∀F<:X. ∀t:T. ∀f:F. t;

> tru : STrue

fls = ∀X. ∀T<:X. ∀F<:X. ∀t:T. ∀f:F. f;

> fls : SFalse

nofft = \b:SFalse. ∀X. ∀T<:X. ∀F<:X. ∀t:T. ∀f:F. b[X][F][T] f t;

> nofft : SFalse → STrue

nofft = \b:STrue. ∀X. ∀T<:X. ∀F<:X. ∀t:T. ∀f:F. b[X][F][T] f t;

> nofft : STrue → SFalse
```

## 26.4.3 解答：在部分 (1) 和 (2) 的抽象与类型抽象情况中，以及 (3) 和 (4) 的量词情况中。

## 26.4.5 解答：部分 (1) 对子类型推导进行归纳。所有情况要么是直接的（S-REFL, S-TOP），要么是归纳假设的直接应用（S-TRANS, S-ARROW, S-ALL），除了 S-TVAR，它更有趣。假设推导 Γ ⊢<: Δ ⊢ S <: T 的最终规则是 S-TVAR 的一个实例，即 S 是某个变量 Y，T 是上下文中 Y 的上界。有两种可能性需要考虑。如果 X 和 Y 是不同的变量，那么假设 Y<:T 也可以在上下文 Γ, X<:P, Δ 中找到，结果直接成立。另一方面，如果 X = Y，那么 T = Q；为了完成论证，我们需要证明 Γ, X<:P, Δ ⊢ X <: Q。根据 S-TVAR，我们有 Γ, X<:P, Δ ⊢ X <: P。此外，根据假设，Γ ⊢ P <: Q，因此根据弱化（Lemma 26.4.2），Γ, X<:P, Δ ⊢ P <: Q。将这两个新推导与 S-TRANS 粘贴在一起，得到所需结果。部分 (2) 是对类型推导的常规归纳，使用部分 (1) 处理类型应用情况中的子类型前提。

## 26.4.11 解答：所有证明都是通过对子类型推导的直接归纳。我们只展示第一个，通过对推导中最终规则的情况分析进行。S-REFL 和 S-TOP 的情况是直接的。S-TVAR 不可能发生（S-TVAR 结论的左边只能是变量，不能是箭头）；同样，S-ALL 不可能发生。如果最终规则是 S-ARROW 的一个实例，子推导就是所需结果。最后，



假设最后一条规则是 S-TRANS 的一个实例——即，我们有 Γ ⊢ S₁ ≺ S₂ ≺ U 和 Γ ⊢ U ≺ T，其中 U 为某个类型。根据归纳假设，要么 U 是 Top（在这种情况下，根据练习的第 (4) 部分，T 也是 Top，我们就完成了），要么 U 具有 U1 -> U2 的形式，且 Γ ⊢ U₁ ≺ S₁ 和 Γ ⊢ S₂ ≺ U₂。在后一种情况下，我们再次对原始 S-TRANS 的第二个子推导应用归纳假设，得知要么 T = Top（我们就完成了），要么 T 具有 T1 -> T2 的形式，且 Γ ⊢ T₁ ≺ U₁ 和 Γ ⊢ U₂ ≺ T₂。两次使用传递性告诉我们 Γ ⊢ T₁ ≺ S₁ 和 Γ ⊢ S₂ ≺ T₂，所需结果随之由 S-ARROW 得出。

## 26.5.1 解：

```
Γ ⊢ S₁ ≺ T₁   Γ, X ≺ S₁ ⊢ S₂ ≺ T₂
----------------------------------- (S-SOME)
Γ ⊢ {*X ≺ S₁, S₂} ≺ {*X ≺ T₁, T₂}
```

## 26.5.2 解：没有子类型，只有四个：

- `{*Nat, {a=5,b=7}} as {*X, {a:Nat,b:Nat}};`
- `{*Nat, {a=5,b=7}} as {*X, {a:X,b:Nat}};`
- `{*Nat, {a=5,b=7}} as {*X, {a:Nat,b:X}};`
- `{*Nat, {a=5,b=7}} as {*X, {a:X,b:X}};`

有子类型和有界量化时，则有更多——例如：

- `{*Nat, {a=5,b=7}} as {*X, {a:Nat}};`
- `{*Nat, {a=5,b=7}} as {*X, {b:X}};`
- `{*Nat, {a=5,b=7}} as {*X, {a:Top,b:X}};`
- `{*Nat, {a=5,b=7}} as {*X, Top};`
- `{*Nat, {a=5,b=7}} as {*X<:Nat, {a:X,b:X}};`
- `{*Nat, {a=5,b=7}} as {*X<:Nat, {a:Top,b:X}};`

## 26.5.3 解：实现这一点的一种方法是将重置计数器 ADT 嵌套在计数器 ADT 内部：

```
counterADT =
  {*Nat,
   {new = 1, get = λi:Nat. i, inc = λi:Nat. succ(i),
    rcADT =
      {*Nat,
       {new = 1, get = λi:Nat. i, inc = λi:Nat. succ(i),
        reset = λi:Nat. 1}}
       as {*ResetCounter<:Nat,
           {new = ResetCounter, get = ResetCounter -> Nat,
            inc: ResetCounter -> ResetCounter,
            reset: ResetCounter -> ResetCounter}}}
   as {*Counter,
       {new: Counter, get: Counter -> Nat, inc: Counter -> Counter,
        rcADT: {*ResetCounter<:Counter,
                {new: ResetCounter, get: ResetCounter -> Nat,
                 inc: ResetCounter -> ResetCounter,
                 reset: ResetCounter -> ResetCounter}}}}
```

- counterADT : {*Counter,
  {new: Counter, get: Counter -> Nat, inc: Counter -> Counter,
   rcADT: {*ResetCounter <: Counter,
           {new: ResetCounter, get: ResetCounter -> Nat,
            inc: ResetCounter -> ResetCounter,
            reset: ResetCounter -> ResetCounter}}}

打开这些包后，其余程序被检查的上下文将包含形式为 Counter<:Top, counter:{...}, ResetCounter<:Counter, resetCounter:{...} 的类型变量绑定：

```
let {Counter, counter} = counterADT in
let {ResetCounter, resetCounter} = counter.rcADT in
counter.get
(counter.inc
(resetCounter.reset (resetCounter.inc resetCounter.new)));
```

- 2 : Nat

## 26.5.4 解：我们只需要将 §24.3 中的编码在明显的位置添加上界即可。在类型层面，我们得到：

```
{*X<:S,T} def = ∀Y. (∀X<:S. T→Y) → Y.
```

项层面的变化直接由此得出。

## 27.1 解：一种方法如下：

```
setCounterClass =
\M<:SetCounter. \R<:Counter.Rep.
\self: Ref (R->M).
\r: R.
{get = \_ :Unit. !(r.x),
set = \x:Nat. r.x := (!self r).set (succ((!self r).get unit));
inc = \_ :Unit. (!self r).set (succ((!self r).get unit))};
```

- setCounterClass : ∀M<:SetCounter.
  ∀R<:CounterRep.
  (Ref (R->M)) → R → SetCounter

```
instrCounterClass =
\M<:InstrCounter.
\R<:InstrCounterRep.
\self: Ref (R->M).
\r: R.
let super = setCounterClass [M] [R] self in
{get = (super r).get,
set = \i:Nat. (r.a := succ((!r.a)); (super r).set i),
inc = (super r).inc,
accesses = \_ :Unit. ! (r.a)};
```

- instrCounterClass : ∀M<:InstrCounter.
  ∀R<:InstrCounterRep.
  (Ref (R->M)) -> R -> InstrCounter

```
newInstrCounter =
let m = ref (\r:InstrCounterRep. error as InstrCounter) in
let m' =
instrCounterClass [InstrCounter] [InstrCounterRep] m in
(m : m';
\_ : m'; let r = {x=ref 1, a=ref 0} in m' r);
```

- newInstrCounter : Unit -> InstrCounter

## 28.2.3 解：在 T-TABS 情况下，我们添加 S-REFL 的平凡使用来为 S-ALL 提供额外前提。在 T-TApp 情况下，子类型反演引理（针对完整 F<:）告诉我们 N1 = ∀X<:N11. N2，且 Γ ⊢ T11 <: N11 以及 Γ, X<:T11 ⊢ N2 <: T12。利用传递性，我们看到 Γ ⊢ T2 <: T11，这证明使用 TA-TApp 以获得 Γ ⊢ t1 [T2] : [X -> T2]N12 是合理的。我们像以前一样，使用代换下的保持性（引理 26.4.8）来获得 Γ ⊢ [X -> T2]N12 <: [X -> T2]T12 = T。

## 28.5.1 解：定理 28.3.5（特别是 S-ALL 的情况）对于完整 F<: 不成立。

## 28.5.6 解：首先，请注意，有界量化词和无界量化词不应混用：应有一个用于比较两个有界量化词的子类型规则和另一个用于比较两个无界量化词的规则，但不应有用于比较有界量化词与无界量化词的规则。否则我们就回到了原点！对于第 (1) 和 (2) 部分，详情请参见 Katayar 和 Sankar (1992)。对于第 (3) 部分，答案是否定的：向受限系统中添加具有宽度子类型的记录类型会使其再次变得不可判定。问题在于，空记录类型是一种（记录类型中的）最大类型，并且可以使用 Ghelli 示例的修改版本在子类型检查器中引起发散。如果 T = ∀X<:{}.{a: ∀Y<:X. ¬Y}，那么输入 X₀<:{a:{T}} ↦ X₀ <:{a: ∀X₁<:X₀. ¬X₁} 将导致子类型检查器发散。

Martin Hofmann 帮助我解出了这个示例。Katayar 和 Sankar (1992) 也做出了同样的观察。

## 28.6.3 解：

- 1. 我数出 9 个共同子类型：
  - ∀X<:Y→Z. Y→Z   ∀X<:Y→Z. Top→Z'   ∀X<:Y→Z. X
  - ∀X<:Y→Top. Y→Z'   ∀X<:Y→Top. Top→Z'   ∀X<:Y→Top. X
  - ∀X<:Top. Y→Z'   ∀X<:Top. Top→Z'   ∀X<:Top. X

- 2. ∀X<:Y→Z. Y→Z' 和 ∀X<:Y→Z. X 都是 S 和 T 的下界，但这两个类型没有既是 S 和 T 的子类型的共同超类型。

- 3. 考虑 S→Top 和 T→Top。（或 ∀X<:Y→Z. Y→Z' 和 ∀X<:Y→Z. X）

## 28.7.1 解：

函数 R_Xf 和 L_Xf 分别将类型映射为其最小的 X-无超类型和最大的 X-无子类型，定义在图 A-2 中。（为了避免混乱，我们省略了下标 X 和 I。）这两个定义有不同的附加条件，因为每当出现 L 时，我们都要检查它是否已定义（写作 L(T) ≠ fail），而 R 总是已定义，这要归功于 Top 类型的存在。这些定义的正确性在 Ghelli 和 Pierce (1998) 中得到证明。

## 28.7.2 解：

展示完全有界存在类型不可判定性（归功于 Ghelli 和 Pierce，1998）的一种简单方法是，给出一个从完全 F_c 中的子类型问题到仅含存在类型的系统中的子类型问题的翻译 [—]，使得 Γ ⊢ S <: T 在 F_c 中可证当且仅当 [Γ ⊢ S <: T] 在含存在类型的系统中可证。这种编码可以在类型上定义为

```
[[X]] = X
[[∀X<:T₁. T₂]] = ¬{∃X<:T₁. ¬[[T₂]]}
[[Top]] = Top
[[T₁ → T₂]] = [[T₁]] → ¬[[T₂]]
```

其中 ¬S = ∀X<:S.X。我们将其扩展到上下文，[[X₁<:T₁, ..., Xₙ<:Tₙ]] = X₁<:[[T₁]], ..., Xₙ<:[[Tₙ]]，以及子类型语句，[[Γ ⊢ S <: T]] = [[Γ]] ⊢ [[S]] <: [[T]]。

## 29.1.1 解：

解：∀X.X→X 是一个适当类型，其元素如 ΛX.Λx:X.x。这些项是多态函数，当用类型 T 实例化时，会产生一个从 T 到 T 的函数。相比之下，ΛX.X→X 是一个类型算子——一个函数

| R(∀Y<:S.T) = | { ∀Y<:S. R(T) 若 X ∉ FV(S); Top 若 X ∈ FV(S) } | L(∀Y<:S.T) = | { ∀Y<:S. L(T) 若 L(T) ≠ fail 且 X ∉ FV(S); 否则 fail } |
| --- | --- | --- | --- |
| R({∃Y<:S.T}) = | { {∃Y<:S. R(T)} 若 X ∉ FV(S); Top 若 X ∈ FV(S) } | L({∃Y<:S.T}) = | { {∃Y<:S. L(T)} 若 L(T) ≠ fail 且 X ∉ FV(S); 否则 fail } |
| R(S→T) = | { L(S) → R(T) 若 L(S) ≠ fail; Top 若 L(S) = fail } | L(S→T) = | { fail 若 L(T) = fail } |
| R(X) = | T 其中 X<:T ∈ Γ | L(X) = | fail |
| R(Y) = | Y 当 Y ≠ X | L(Y) = | Y 当 Y ≠ X |
| R(Top) = | Top | L(Top) = | Top |

图 A-2：给定类型的最小 X-无超类型和最大 X-无子类型

当应用于类型 T 时，它产生从 T 到 T 的函数的适当类型 T→T。

换句话说，∀X.X→X 是一种类型，其元素是从类型到项的项级函数；实例化其中一个（通过将其应用于一个类型，写作 τ [T]）会产生箭头类型 T→T 的一个元素。另一方面，λX.X→X 本身是一个函数（从类型到类型）；用类型 T 实例化它（写作 (λX.X→X) T）会产生类型 T→T 本身，而不是其元素之一。

例如，如果 fn 的类型为 ∀X.X→X 且 op = λX.X→X，那么 fn [T] : T→T = op T。

## 29.1.2 解：Nat = Nat 是一个（适当的）函数类型，而不是类型层面的函数。

## 30.3 解：引理 30.3.1 用于 T-ABS、T-TAPP 和 T-EQ 情况。引理 30.3.2 用于 T-VAR 情况。

## 30.3.8 解：通过对给定推导的总大小进行归纳，并对两者的最终规则进行情况分析。如果其中一个推导以 QR-REFL 结束，那么另一个推导就是所需结果。如果其中一个推导以 QR-ABS、QR-ARROW 或 QR-ALL 结束，那么根据规则的形式，两个推导都必须以相同的规则结束，结果随之通过直接的



使用归纳假设。如果两个推导都以 QR-APP 结尾，那么结果同样通过直接使用归纳假设得出。剩余的情况更有趣。

如果两个推导都以 QR-APPABs 结尾，那么我们有

```
S = (X :: K11, S12) S2   T = [X -> T2]T12   U = [X -> U2]U12,
```

其中

```
S12 ≡ T12   S2 ≡ T2   S12 ≡ U12   S2 ≡ U2.
```

根据归纳假设，存在 V12 和 V2，使得

```
T12 ≡ V12   T2 ≡ V2   U12 ≡ V12   U2 ≡ V2.
```

应用两次引理 30.3.7，我们得到 [X -> T2]T12 ≡ [X -> V2]V12 和 [X -> U2]U12 ≡ [X -> V2]V12 —也就是说，T ≡ V 且 U ≡ V。

最后，假设一个推导（例如第一个）以 QR-APP 结尾，另一个以 QR-APPABs 结尾。在这种情况下，我们有

```
S = (X :: K11, S12) S2   T = (X :: K11, T12) T2   U = [X -> U2]U12,
```

其中同样 S12 ≡ T12，S2 ≡ T2，S12 ≡ U12，且 S2 ≡ U2。同样，根据归纳假设，存在 V12 和 V2，使得 T12 ≡ V12，T2 ≡ V2，U12 ≡ V12，且 U2 ≡ V2。将规则 QR-APPABs 应用于前两个，并将引理 30.3.7 应用于后两个，我们得到 T ≡ V 和 U ≡ V。

30.3.10 解答：我们首先观察到，可以重组任何从 S 到 T 的推导，使得对称性和传递性都不在对称规则实例的子推导中使用——也就是说，我们可以通过一系列步骤从 S 到达 T，这些步骤用 QR-TRANS 粘合在一起，其中每个步骤由单步归约组成，可选地后跟单个对称性实例。这个序列可以如下可视化。

![](img/98337557cb307c5c7d8819675d41a501_584_0.png)

（从右向左的箭头是以对称性结尾的归约，而从左向右的箭头是未对称化的归约）。我们现在反复使用引理 30.3.8，在这个图片底部添加小菱形，直到到达 S 和 T 的共同归约式。

![](img/98337557cb307c5c7d8819675d41a501_585_0.png)

同样的论证也可以用标准的归纳形式呈现，而不诉诸图片，但这可能只会让它更难理解，而不会更有说服力。

- 30.3.17 解答：如果添加第一个奇怪的规则，进展性质将失败；保存性质倒是没问题。如果添加第二个规则，进展性质和保存性质都将失败。

- 30.3.20 解答：将你的解答与 fomega 检查器的源代码进行比较。

- 30.5.1 解答：不再使用类型族 FloatList n，现在我们有参数化类型族 List T n，带有以下操作：

```
nil : ∀X. FloatList X 0
cons : ∀X. Inl:Nat. X → FloatList X (succ n)
hd : ∀X. Inl:Nat. List X (succ n) → X
tl : ∀X. Inl:Nat. List X (succ n) → List X n
```

- 31.2.1 解答：

| Γ ⊢ A | << | Id B | 是 |
| Γ ⊢ Id A | << | B | 是 |
| Γ ⊢ λX.X | << | λX.Top | 是 |
| Γ ⊢ λX. ∀Y<:X. Y | << | λX. ∀Y<:Top. Y | 否 |
| Γ ⊢ λX. ∀Y<:X. Y | << | λX. ∀Y<:X. X | 是 |
| Γ ⊢ F B | << | B | 是 |
| Γ ⊢ B | << & F B | 否 |
| Γ ⊢ F B | << & F F B | 是 |
| Γ ⊢ ∀F<:(λY.Top→Y). F A | << & ∀F<:(λY.Top→Y). Top→B | 是 |
| Γ ⊢ ∀F<:(λY.Top→Y). F A | << & ∀F<:(λY.Top→Y). F B | 否 |
| Γ ⊢ Top[*→*] | << & Top[*→*→*] | 否 |

32.5.1 解答：关键观察是 Object M 是一个存在类型：Object 是算子的缩写

```
ΛM=*→*. {∃X, {state:X, methods:M X}}
```

当我们将其应用于 M 时，我们得到一个可约式，它归约为存在类型

```
{∃X, {state:X, methods:M X}}.
```

请注意，此变换不涉及任何替换——因此也不涉及信息丢失。

32.7.2 解答：最小类型性质对于我们定义的演算来说失败。考虑项

```
{#x={a=5,b=7}}.
```

它可以同时被赋予类型 {#x:{a:Nat}} 和 {#x:{a:Nat,b:Nat}}，但这些类型不可比较。一个合理的修复方法是在记录项中的每个不变字段上显式标注其预期类型。这实际上将程序员在上述两种类型之间进行选择的责任交给了程序员。

32.5.2 解答：

```
sendget =
ΛM:<:CounterM. Λo:Object M.
let {X, b} = o in b.methods.get(b.state);
```

```
sendreset =
ΛM:<:ResetCounterM. Λo:Object M.
let {X, b} = o in
{*X,
{state = b.methods.reset(b.state),
methods = b.methods}} as Object M;
```

32.9.1 解答：

```
MyCounterM =
ΛR. {get: R→Nat, set:R→Nat→R, inc:R→R, accesses:R→Nat,
backup:R→R, reset:R→R};
```

```
MyCounterR = {#x:Nat,#count:Nat,#old:Nat};
```

```
myCounterClass =
ΛR:<:MyCounterR.
\self: Unit → MyCounterM R.
\_:Unit.
let super = instrCounterClass [R] self unit in
{get = super.get,
 set = super.set,
 inc = super.inc,
 accesses = super.accesses,
 reset = \s:R. s.x=s.old,
 backup = \s:R. s.old=s.x}
as MyCounterM R;

mc = {*MyCounterR,
      {state = {#x=0,#count=0,#old=0},
       methods = fix (myCounterClass [MyCounterR]) unit}
      as Object MyCounterM};

sendget [MyCounterM]
(sendreset [MyCounterM] (sendinc [MyCounterM] mc));
```

> "我亲爱的沃森，自己试着分析一下吧，"他带着一丝不耐烦说。"你知道我的方法。运用它们，比较结果会很有启发。"
> —A. Conan Doyle, 《四签名》(1890)

> 如何表达得无懈可击可以留给读者作为练习。我在此采用数学家惯用的一个技巧，以避免枯燥的阐述片段。
> —W. v. O. Quine (1987)

## B 记号惯例

### B.1 元变量名

| 文本中 | ML 代码中 | 用途 |
|---|---|---|
| p, q, r, s, t, u | s, t | 术语 |
| X, y, z | x, y | 项变量 |
| v, w | v, w | 值 |
| nv | nv | 数值 |
| l, j, k | l | 记录/变体字段标签 |
| \(\mu\) | store | 存储 |
| M, N, P, Q, S, T, U, V | tys, tyT | 类型 |
| A, B, C | tyA, tyB | 基类型 |
| \(\Sigma\) | | 存储类型 |
| X, Y, Z | tyX, tyY | 类型变量 |
| K, L | kk, kL | 种类 |
| \(\sigma\) | | 替换 |
| \(\Gamma, \Delta\) | ctx | 上下文 |
| f | | 任意语句 |
| \(\mathcal{D}\) | | 类型推导 |
| C | fi | 子类型推导 |
| i, j, k, l | | 文件位置信息<br>数字下标 |

### B.2 规则命名惯例

| 前缀 | 用途 |
|---|---|
| B- | 大步求值 |
| CT- | 约束类型 |
| E- | 求值 |
| K- | 种类推导 |
| M- | 匹配 |
| P- | 模式类型 |
| Q- | 类型等价 |
| OR- | 类型并行归约 |
| S- | 子类型 |
| SA- | 算法子类型 |
| T- | 类型 |
| TA- | 算法类型 |
| XA- | 暴露 |

### B.3 命名和下标惯例

全书在选择元变量名、数字下标和素数时，遵循以下原则：

- 1. 在语法定义中，裸元变量 `t` 用于所有术语，`T` 用于类型，`v` 用于值，等等。

- 2. 在类型规则中，主项（正在计算其类型的项）始终称为 `t`，其子项命名为 `t1`、`t2` 等。（偶尔——例如，在归约规则中——我们需要为子项的子项命名；对于这些，我们使用 `t11`、`t12` 等。）

- 3. 在求值规则中，正在被归约的整个项称为 `t`，它归约到的项称为 `t'`。

- 4. 项 `t` 的类型称为 `T`。（同样，子项 `t1` 的类型是 `T1`，等等。）

- 5. 在陈述和证明定理时使用相同的惯例，只是有时将 `t` 替换为 `s`（将 `T` 替换为 `S` 或 `R` 等），以避免定义和定理之间的名称冲突。

存在少数情况无法同时满足所有这些规则。在这种情况下，优先考虑较早的规则。（例如，在图 11-1 的规则 T-PROJ 中，规则 4 被放宽：子项 `t1` 的类型是 `T1 × T2`。）在极少数情况下，这些规则被完全忽略（例如，图 11-7 中的记录投影规则 T-PROJ），因为遵循它们会产生不可接受的丑陋或不可读的结果。

## 参考文献

Abadi, Martin. 安全协议中的基于类型的保密性. 《ACM 期刊》, 46(5): 749-786, 1999年9月. 概要发表于《计算机软件理论方面》(TACS), 日本仙台, 1997: Springer LNCS 第 1281 卷.

Abadi, Martin, Anindya Banerjee, Nevin Heintze, and Jon G. Riecke. 依赖的核心演算. 在《编程语言原理ACM symposium》(POPL), 德克萨斯州圣安东尼奥, 第 147-160 页, 1999.

Abadi, Martin and Luca Cardelli. 关于子类型和匹配. 在《面向对象编程欧洲会议》(ECOOP), 第 145-167 页, 1995.

Abadi, Martin and Luca Cardelli. 对象理论. Springer-Verlag, 1996.

Abadi, Martin, Luca Cardelli, and Pierre-Louis Curien. 正式参数多态. 《理论计算机科学》, 121(1-2):9-58, 1993年12月6日. 概要发表于《编程语言原理ACM symposium》(POPL), 南卡罗来纳州查尔斯顿, 1993.

Abadi, Martin, Luca Cardelli, Pierre-Louis Curien, and Jean-Jacques Lévy. 显式替换. 《函数式编程期刊》, 1(4):375-416, 1991a. 概要发表于《编程语言原理ACM symposium》(POPL), 加利福尼亚州旧金山, 1990.

Abadi, Martin, Luca Cardelli, Benjamin Pierce, and Gordon Plotkin. 静态类型语言中的动态类型. 《ACM 程序设计语言与系统事务》, 13(2):237-268, 1991年4月. 概要发表于《编程语言原理ACM symposium》(POPL), 德克萨斯州奥斯汀, 1989.

Abadi, Martin, Luca Cardelli, Benjamin Pierce, and Didier Rémy. 多态语言中的动态类型. 《函数式编程期刊》, 5(1):111-130, 1995年1月. 概要发表于《ACM SIGPLAN ML 及其应用研讨会》, 1992年6月.

Abadi, Martin, Luca Cardelli, and Ramesh Viswanathan. 对象和对象类型的诠释. 在《编程语言原理ACM symposium》(POPL), 佛罗里达州圣彼得堡海滩, 第 396-409 页, 1996.




Abadi, Martin and Marcelo P. Fiore. 递归类型的句法考量. 在《第 11 届 IEEE 计算机科学逻辑年会论文集》中，LICS '96，第 242–252 页. IEEE 计算机学会出版社，洛斯阿拉米托斯，加利福尼亚州，1996 年 7 月.

Aho, Alfred V. and Gerald Sussman. 计算机程序的构造和解释. MIT 出版社，纽约，1985 年. 第二版，1996 年.

Abramsky, Samson, Radha Jagadeesan, and Pasquale Malacaria. PCF 的完全抽象性. 信息与计算，163(2):409–470，2000 年 12 月.

Aczel, Peter. 归纳定义导论. 在 Jon Barwise（编），《数理逻辑手册》中，数学逻辑与数学基础研究丛书第 90 卷，第 739–782 页. 北荷兰出版社，1977 年.

Aczel, Peter. 非良基集合. 斯坦福语言与信息研究中心，1988 年. CSLI 讲义第 14 号.

Agesen, Ole, Stephen N. Freund, and John C. Mitchell. 向 Java 语言添加类型参数化. 在《面向对象编程：系统、语言与应用 ACM 研讨会 (OOPSLA)》中，第 49–65 页，亚特兰大，佐治亚州，1997 年 10 月.

Aho, Alfred V., Ravi Sethi, and Jeffrey D. Ullman. 编译器：原理、技术与工具. 艾迪生-韦斯利出版社，美国马萨诸塞州雷丁市，1986 年.

Aiken, Alexander and Edward L. Wimmers. 类型包含约束与类型推断. 在《函数式编程语言与计算机体系结构 ACM 研讨会 (FPCA)》中，第 31–41 页，1993 年.

Amadio, Roberto M. and Luca Cardelli. 递归类型的子类型化. ACM 编程语言与系统事务，15(4):575–631，1993 年. 摘要发表于《编程语言原理 ACM 研讨会 (POPL)》，奥兰多，佛罗里达州，第 104–118 页，另发表于 DEC/Compaq 系统研究中心研究报告第 62 号，1990 年 8 月.

Appel, Andrew W. ML 中的现代编译器实现. 剑桥大学出版社，1998 年.

Appel, Andrew W. and Marcelo J. R. Gonçalves. 哈希共享垃圾回收. 技术报告 CS-TR-412-93，普林斯顿大学计算机科学系，1993 年.

Arbib, Michael and Ernest Manes. 箭、结构与函子：范畴命令. 学术出版社，1975 年.

Ariola, Zena M., Matthias Felleisen, John Maraist, Martin Odersky, and Philip Wadler. 按需调用 lambda 演算. 在《编程语言原理 ACM 研讨会 (POPL)》中，旧金山，加利福尼亚州，第 233–246 页，1995 年 1 月.

Arnold, Ken and James Gosling. Java 编程语言. 艾迪生-韦斯利出版社，1996 年.

Arnold, Ken, Ann Wollrath, Bryan O'Sullivan, Robert Scheifler, and Jim Waldo. Jini 规范. 艾迪生-韦斯利出版社，美国马萨诸塞州雷丁市，1999 年.

Asperti, Andrea and Giuseppe Longo. 范畴、类型与结构：面向计算机科学家的范畴论导论. MIT 出版社，1991 年.

Aspinall, David. 单子类型的子类型化. 在《计算机科学逻辑 (CSL)》中，卡齐米日，波兰，第 1–15 页. 施普林格-维拉格出版社，1994 年.

Aspinall, David and Adriana Compagnoni. 依赖类型的子类型化. 信息与计算，266(1-2):273-309，2001 年 9 月. 初版发表于《计算机科学逻辑 IEEE 研讨会 (LICS)》，1996 年.

Astesiano, Egidio. 归纳语义与操作语义. 在 E. J. Neuhold 和 M. Paul（编），《编程概念形式描述》中，IFIP 现状报告，第 51–136 页. 施普林格-维拉格出版社，1991 年.

Augustsson, Lennart. Lazy ML 编译器. 在《Lisp 与函数式编程 ACM 研讨会 (LFP)》中，奥斯汀，德克萨斯州，第 218–227 页，1984 年 8 月.

Augustsson, Lennart. Cayenne — 一种具有依赖类型的语言. 在《国际函数式编程会议 (ICFP)》中，巴尔的摩，马里兰州，美国，第 239–250 页，1998 年.

Baader, Franz and Tobias Nipkow. 项重写与一切. 剑桥大学出版社，1998 年.

Baader, Franz and Jörg Siekmann. 统一理论. 在 D. M. Gabbay, C. J. Hogger, and J. A. Robinson（编），《人工智能与逻辑编程逻辑手册》中，第 2 卷，演绎方法论，第 41–125 页. 牛津大学出版社，牛津，英国，1994 年.

Backus, John. 编程能否摆脱冯·诺依曼风格？一种函数式风格及其程序代数. ACM 通讯，21(8):613-641，1978 年 8 月. 转载于《数据流与规约架构精选重印》，S. S. Thakkar 编，IEEE，1987 年，第 215–243 页，以及《ACM 图灵奖讲座：前二十年》，ACM 出版社，1987 年，第 63–130 页.

Backus, John. Fortran I、II 和 III 的历史. 在 Wexelblat（编），《编程语言史》中，第 25–45 页. 学术出版社，1981 年.

Bainbridge, E. Stewart, Peter J. Freyd, Andre Scedrov, and Philip J. Scott. 函子多态性. 理论计算机科学，70(1):35-64，1990 年. 勘误发表于 TCS 71(3)，431.

Baldan, Paolo, Giorgio Ghelli, and Alessandra Raffaetà. F-界定量化的基本理论. 信息与计算，153(1):127-237，1999 年.

Barendregt, Henk P. Lambda 演算. 北荷兰出版社，修订版，1984 年.

Barendregt, Henk P. 函数式编程与 lambda 演算. 在 Jan van Leeuwen（编），《理论计算机科学手册》中，B 卷，第 7 章，第 321–364 页. Elsevier / MIT 出版社，1990 年.

Barendregt, Henk P. 广义类型系统导论. 函数式编程杂志，1(2):125-154，1991 年.

Barendregt, Henk P. 带类型的 lambda 演算. 在 Abramsky, Gabbay, and Maibaum（编），《计算机科学逻辑手册》中，第 II 卷. 牛津大学出版社，1992 年.

Barras, Bruno, Samuel Boutin, Cristina Cornes, Judicael Courant, Jean-Christophe Filliatre, Eduardo Gimenez, Hugo Herbelin, Gerard Huet, Cesar Munoz, Chetan Murthy, Catherine Parent, Christine Paulin-Mohring, Amokrane Saibi, and Benjamin Werner. Coq 证明助手参考手册：版本 6.1. 技术报告 RT-0203，Inria（法国国家信息学与自动化研究所），法国，1997 年.

Barwise, Jon and Lawrence Moss. 恶性圆圈：关于非良基现象的数学. 剑桥大学出版社，1996 年.

Berardi, Stefano. 关于 Coquand-Huet 构造演算及 Barendregt 立方体中其他系统的数学分析. 技术报告，卡内基梅隆大学计算机科学系，以及都灵大学数学系，1988 年.

Berger, Ulrich. 从归一化证明中提取程序. 在 Marc Bezem 和 Jan Friso Groote（编），《类型化 lambda 演算与应用》中，计算机科学讲义第 664 卷，第 91–106 页，乌得勒支，荷兰，1993 年 3 月. 施普林格-维拉格出版社.

Berger, Ulrich and Helmut Schwichtenberg. 类型化 λ-演算中求值泛函的逆. 在 Gilles Kahn（编），《计算机科学逻辑 IEEE 研讨会 (LICS)》中，第 203–211 页，阿姆斯特丹，荷兰，1991 年 7 月. IEEE 计算机学会出版社.

Birtwistle, Graham M., Ole-Johan Dahl, Bjorn Myhrhaug, and Kristen Nygaard. Simula 入门. Studentlitteratur（瑞典隆德），Bratt Institut fuer neues Lernen（戈赫，联邦德国），Chartwell-Bratt Ltd（肯特，英格兰），1979 年.

Bobrow, Daniel G., Linda G. DeMichiel, Richard P. Gabriel, Sonya E. Keene, Gregor Kiczales, and David A. Moon. Common Lisp 对象系统规范 X3J13 文档 88-002R. SIGPLAN 通讯，23，1988 年.

Boehm, Hans-J. 部分多态类型推断是不可判定的. 在《第 26 届计算机科学基础年会》中，第 339–345 页. IEEE，1985 年 10 月.

Boehm, Hans-J. 存在类型抽象时的类型推断. 在《编程语言设计与实现 ACM SIGPLAN 会议 (PLDI)》中，波特兰，俄勒冈州，第 192–206 页，1989 年 6 月.

Böhm, Corrado and Alessandro Berarducci. 项代数上类型化 Λ-程序的自动综合. 理论计算机科学，39(2-3):135-154，1985 年 8 月.

Bono, Viviana and Kathleen Fisher. 带对象扩展的命令式一阶演算. 在《面向对象编程欧洲会议 (ECOOP)》中，1998 年.

Bono, Viviana, Amit J. Patel, and Vitaly Shmatikov. 类与混入的核心演算. 在《面向对象编程欧洲会议 (ECOOP)》中，计算机科学讲义第 1628 卷，第 43–66 页. 施普林格-维拉格出版社，1999 年 6 月.

Bono, Viviana, Amit J. Patel, Vitaly Shmatikov, and John C. Mitchell. 类与对象的核心演算. 在《第十五届编程语义数学基础会议》中，1999 年 4 月.

Bracha, Gilad, Martin Odersky, David Stoutamire, and Philip Wadler. 为了过去而保障未来：向 Java 编程语言添加泛型. 在 Craig Chambers（编），《面向对象编程：系统、语言与应用 ACM 研讨会 (OOPSLA)》中，ACM SIGPLAN 通讯第 33 卷第 10 期，第 183–200 页，温哥华，不列颠哥伦比亚省，1998 年 10 月.

Braithwaite, Richard B. 数学基础：弗兰克·P·拉姆齐文集. Routledge and Kegan Paul，伦敦，1931 年.

Brandt, Michael and Fritz Henglein. 递归类型相等与子类型化的共归纳公理化. 在 Roger Hindley（编），《第三届类型化 lambda 演算与应用国际会议论文集 (TLCA)》中，南锡，法国，1997 年 4 月 2–4 日，计算机科学讲义 (LNCS) 第 1210 卷，第 63–81 页. 施普林格-维拉格出版社，1997 年 4 月. 全文发表于《Fundamenta Informaticae》，第 33 卷，第 309–338 页，1998 年.

Breazu-Tannen, Val, Thierry Coquand, Carl Gunter, and Andre Scedrov. 继承作为隐式强制转换. 信息与计算，93:172-221，1991 年. 另收于 Carl A. Gunter 和 John C. Mitchell（编），《面向对象编程的理论方面：类型、语义与语言设计》（MIT 出版社，1994 年）中.

Bruce, Kim B. 面向对象语言中继承的两个语义定义的等价性. 在《编程语义数学基础会议论文集》中，匹兹堡，宾夕法尼亚州，1991 年 3 月.

Bruce, Kim B. 典范面向对象编程语言：设计、静态类型与语义. 函数式编程杂志，4(2)，1994 年 4 月. 摘要发表于《编程语言原理 ACM 研讨会 (POPL)》，查尔斯顿，南卡罗来纳州，标题为《静态类型面向对象编程语言中的安全类型检查》.

Bruce, Kim B. 面向对象语言基础：类型与语义. MIT 出版社，2002 年.

Bruce, Kim B., Luca Cardelli, Giuseppe Castagna, 霍普金斯对象小组（Jonathan Eifrig, Scott Smith, Valery Trifonov, Gary T. Leavens, and Benjamin Pierce）. 关于二元方法. 对象系统理论与实践，1(3):221-242，1996 年.

Bruce, Kim B., Luca Cardelli, and Benjamin C. Pierce. 对象编码比较. 信息与计算，155(1/2):108-133，1999 年 11 月. 《计算机软件理论方面 (TACS 1997)》论文专刊. 早期版本作为受邀讲座发表于《第三届面向对象语言基础国际研讨会 (FOOL 3)》，1996 年 7 月.




- 金·B. 布鲁斯和 朱塞佩·隆戈。记录、继承与有界量化的简约模型。信息与计算，87:196-240，1990。另收于 卡尔·A. 甘特和 约翰·C. 米切尔 编，面向对象编程的理论方面：类型、语义与语言设计（麻省理工学院出版社，1994）。早期版本见 IEEE 计算机科学逻辑研讨会论文集，1988。

- 金·B. 布鲁斯和 约翰·米切尔。子类型、递归类型与高阶多态的 PER 模型。载于 编程语言原理 ACM 研讨会 (POPL)，阿尔伯克基，新墨西哥，1992 年 1 月。

- 金·B. 布鲁斯、利夫·彼得森和 阿德里安·菲埃赫。子类型并非面向对象语言的良好 "匹配"。载于 面向对象编程欧洲会议 (ECOOP)，计算机科学讲义 第 1241 卷，第 104-127 页。施普林格-维尔格，1997。

- 彼得·布尼曼和 本杰明·皮尔斯。半结构化数据的联合类型。载于 互联网编程语言。施普林格-维尔格，1998 年 9 月。国际数据库编程语言研讨会论文集。LNCS 1868。

- 罗德·伯斯塔尔和 巴特勒·兰普森。抽象数据类型与模块的内核语言。载于 G. Kahn、D. MacQueen 和 G. Plotkin 编，数据类型语义，计算机科学讲义 第 173 卷，第 1-50 页。施普林格-维尔格，1984。

- 罗德·M. 伯斯塔尔。通过结构归纳法证明程序属性。计算机杂志，12(1):41-48，1969。

- 彼得·坎宁、威廉·库克、沃尔特·希尔和 沃尔特·奥尔索夫。强类型面向对象编程的接口。载于 面向对象编程：系统、语言与应用 ACM 研讨会 (OOPSLA)，第 457-467 页，1989a。

- 彼得·坎宁、威廉·库克、沃尔特·希尔、沃尔特·奥尔索夫和 约翰·米切尔。面向对象编程的 F-有界量化。载于 函数式编程语言与计算机体系结构 ACM 研讨会 (FPCA)，第 273-280 页，1989 年 9 月。

- 彼得·坎宁、沃尔特·希尔和 沃尔特·奥尔索夫。面向对象编程的内核语言。技术报告 STL-88-21，惠普实验室，1988。

- 卢卡·卡德利。多重继承的语义。载于 G. Kahn、D. MacQueen 和 G. Plotkin 编，数据类型语义，计算机科学讲义 第 173 卷，第 51-67 页。施普林格-维尔格，1984。全文见 信息与计算，76(2/3):138-164，1988。

- 卢卡·卡德利。Amber。载于 Guy Cousineau、Pierre-Louis Curien 和 Bernard Robinet 编，组合子与函数式编程语言，第 21-47 页。施普林格-维尔格，1986。计算机科学讲义 第 242 号。

- 卢卡·卡德利。基本多态类型检查。计算机程序设计科学，8(2):147-172，1987 年 4 月。早期版本见 多态通讯，1985 年 1 月。

- 卢卡·卡德利。结构子类型与幂类型概念。载于 编程语言原理 ACM 研讨会 (POPL)，圣地亚哥，加利福尼亚，第 70-79 页，1988 年 1 月。

- 卢卡·卡德利。依赖类型与子类型的类型检查。载于 M. Boscari、L. Carlucci Aiello 和 G. Levi 编，逻辑与函数式编程基础，研讨会论文集，特伦托，意大利，（1986 年 12 月），计算机科学讲义 第 306 卷，第 45-57 页。施普林格-维尔格，1988b。

- 卢卡·卡德利。关于 \( F_{<:} \) 的笔记。未发表手稿，1990 年 10 月。

- 卢卡·卡德利。类型化编程。载于 E. J. Neuhold 和 M. Paul 编，编程概念形式描述。施普林格-维尔格，1991。早期版本见 DEC/Compaq 系统研究中心研究报告 #45，1989 年 2 月。

- 卢卡·卡德利。纯子类型演算中的可扩展记录。研究报告 81，DEC/Compaq 系统研究中心，1992 年 1 月。另收于 卡尔·A. 甘特和 约翰·C. 米切尔 编，面向对象编程的理论方面：类型、语义与语言设计（麻省理工学院出版社，1994）。

- 卢卡·卡德利。\( F_{<:} \) 的一个实现。研究报告 97，DEC/Compaq 系统研究中心，1993 年 2 月。

- 卢卡·卡德利。类型系统。载于 艾伦·B. 塔克 编，计算机科学与工程手册。CRC Press，1996。

- 卢卡·卡德利、詹姆斯·多诺休、露西尔·格拉斯曼、米克·乔丹、比尔·卡尔索和 格雷格·尼尔森。Modula-3 报告（修订版）。研究报告 52，DEC/Compaq 系统研究中心，1989 年 11 月。

- 卢卡·卡德利和 泽维尔·勒罗伊。抽象类型与点记法。载于 IFIP TC 2 编程概念与方法工作会议论文集。北荷兰，1990。另见 DEC/Compaq SRC 技术报告 56。

- 卢卡·卡德利和 朱塞佩·隆戈。Quest 的语义基础。函数式编程杂志，1(4):417-458，1991 年 10 月。摘要见 LISP 与函数式编程 ACM 会议，1990 年 6 月。另可获 DEC/Compaq SRC 研究报告 55，1990 年 2 月。

- 卢卡·卡德利、西蒙妮·马蒂尼、约翰·C. 米切尔和 安德烈·斯切德罗夫。带子类型的 System F 扩展。信息与计算，109(1-2):4-56，1994。摘要见 TACS '91（日本仙台，第 750-770 页）。

- 卢卡·卡德利和 约翰·米切尔。记录上的运算。计算机科学中的数学结构，1:3-48，1991。另收于 卡尔·A. 甘特和 约翰·C. 米切尔 编，面向对象编程的理论方面：类型、语义与语言设计（麻省理工学院出版社，1994）；亦可获 DEC/Compaq 系统研究中心研究报告 #48，1989 年 8 月，并见于 MPPS '89 论文集，Springer LNCS 第 442 卷。

- 卢卡·卡德利和 彼得·韦格纳。论类型、数据抽象与多态的理解。计算机调查，17(4):471-522，1985 年 12 月。

- 菲利切·卡尔多内。递归类型与有界量化的关系语义。载于 第十六届自动机、语言与编程国际研讨会论文集，计算机科学讲义 第 372 卷，第 164–178 页，斯特雷萨，意大利，1989 年 7 月。施普林格-维尔格。

- 菲利切·卡尔多内和 马里奥·科波。带递归类型的类型推断：语法与语义。信息与计算，92(1):48–80，1991。

- 罗伯特·卡特赖特和 盖伊·L. 斯蒂尔 Jr.。Java 编程语言的运行时类型兼容泛型。载于 Craig Chambers 编，面向对象编程：系统、语言与应用 ACM 研讨会，温哥华，不列颠哥伦比亚，SIGPLAN Notices 33(10)，第 201–215 页。ACM，1998 年 10 月。

- 朱塞佩·卡斯塔尼亚。面向对象编程：统一基础。施普林格-维尔格，1997。

- 朱塞佩·卡斯塔尼亚、乔治奥·格埃利和 朱塞佩·隆戈。带子类型的重载函数演算。信息与计算，117(1):115–135，1995 年 2 月 15 日。初版见 LISP 与函数式编程，1992 年 7 月，第 182–192 页，以及 LIENS-92-4 研究报告，巴黎高等师范学校，巴黎。

- 克雷格·钱伯斯。Cecil 中的面向对象多方法。载于 面向对象编程欧洲会议 (ECOOP)，第 33–56 页，1992。

- 克雷格·钱伯斯。Cecil 语言：规范与原理。技术报告，华盛顿大学，1993 年 3 月。

- 克雷格·钱伯斯和 加里·利文斯。多方法的类型检查与模块。载于 面向对象编程：系统、语言与应用 ACM 研讨会，1994 年 10 月。SIGPLAN Notices 29(10)。

- 刚·陈和 朱塞佩·隆戈。参数类型与依赖类型的子类型。载于 Kamareddine 等编，类型理论与项重写，1996 年 9 月。受邀讲座。

- 贾瓦哈尔·奇里马尔、卡尔·A. 甘特和 乔恩·G. 里克。引用计数作为线性逻辑的计算诠释。函数式编程杂志，6(2): 195–244，1996 年 3 月。

- 阿隆佐·丘奇。初等数论中一个不可解的问题。美国数学杂志，58:354–363，1936。

- 阿隆佐·丘奇。简单类型理论的一个公式化。符号逻辑杂志，5:56–68，1940。

- 阿隆佐·丘奇。Lambda 转换演算。普林斯顿大学出版社，1941。

- 多米尼克·克莱芒、乔埃尔·德斯佩鲁、蒂埃里·德斯佩鲁和 吉勒斯·卡恩。一个简单的应用语言：Mini-ML。载于 LISP 与函数式编程 ACM 会议，第 13–27 页，1986。





- Clinger, William, Daniel P. Friedman, and Mitchell Wand. 高层语义代数方案. 在 John Reynolds 和 Maurice Nivat 编辑, 语义学的代数方法, 第 237-250 页. 剑桥大学出版社, 1985.

- Colazzo, Dario and Giorgio Ghelli. Kernel Fun 中递归类型的子类型. 在 第 14 届计算机科学逻辑研讨会 (LICS'99), 第 137-146 页. 电气和电子工程师学会, 1999 年 7 月.

- Compagnoni, Adriana and Healfdene Goguen. 通过逻辑关系判定高阶子类型的可判定性. 1997 年 12 月 (a). 手稿, 可于以下地址获取 ftp://www.dcs.ed.ac.uk/home/heg/hosdec.ps.gz.

- Compagnoni, Adriana and Healfdene Goguen. 高阶子类型的类型化操作语义. 技术报告 ECS-LFCS-97-361, 爱丁堡大学, 1997 年 7 月 (b).

- Compagnoni, Adriana B. 带交叉类型的高阶子类型可判定性. 在 计算机科学逻辑, 1994 年 9 月. 波兰卡日米日. 春秋社计算机科学讲义 933, 1995 年 6 月. 爱丁堡大学亦可获取. 爱丁堡大学 LFCS 技术报告 ECS-LFCS-94-281, 标题为 "F^\omega 中的子类型是可判定的".

- Compagnoni, Adriana B. and Benjamin C. Pierce. 交叉类型与多重继承. 计算机科学中的数学结构, 6(5):469-501, 1996 年 10 月. 初版作为爱丁堡大学技术报告 ECS-LFCS-93-275 和奈梅亨天主教大学计算机科学技术报告 93-18 可获取, 1993 年 8 月, 标题为 "通过交叉类型实现多重继承".

- Constable, Robert L. 计算机科学、哲学与逻辑中的类型. 在 Samuel R. Buss 编辑, 证明理论手册, 逻辑与数学基础研究丛书第 137 卷, 第 683-786 页. 艾尔维尔, 1998.

- Constable et al., Robert L. 使用 NuPRL 证明开发系统实现数学. Prentice-Hall, 新泽西州恩格尔伍德克利夫斯, 1986.

- Cook, William. 面向对象编程与抽象数据类型. 在 J. W. de Bakker 等人编辑, 面向对象语言基础, 计算机科学讲义第 489 卷, 第 151-178 页. 春秋社, 1991.

- Cook, William and Jens Palsberg. 继承的指称语义及其正确性. 在 面向对象编程：系统、语言与应用 ACM 研讨会 (OOPSLA), 第 433-444 页, 1989.

- Cook, William R. 继承的指称语义. 博士论文, 布朗大学, 1989.

- Cook, William R, Walter L Hill, and Peter S. Canning. 继承不等于子类型. 在 编程语言原理 ACM 研讨会 (POPL), 美国加利福尼亚州旧金山, 第 125-135 页, 1990 年 1 月. 另见 Carl A. Gunter 和 John C. Mitchell 编辑, 面向对象编程的理论方面：类型、语义与语言设计 (麻省理工学院出版社, 1994).

- Coppo, Mario and Mariangiola Dezani-Ciancaglini. λ-项的新类型赋值. Archiv Math. Logik, 19:139-156, 1978.

- Coppo, Mario, Mariangiola Dezani-Ciancaglini, and Patrick Sallé. λ-演算内某些语义相等性的函数特征. 在 Hermann A. Maurer 编辑, *自动机、语言与编程第 6 届研讨会论文集*, *计算机科学讲义* 第 71 卷, 第 133–146 页, 奥地利格拉茨, 1979 年 7 月. 春秋社.

- Coquand, Thierry. *构造理论*. 博士论文, 巴黎第七大学, 1985 年 1 月.

- Coquand, Thierry and Gérard Huet. 构造演算. *信息与计算*, 76(2/3):95–120, 1988 年 2 月/3 月.

- Courcelle, Bruno. 无限树的基本性质. *理论计算机科学*, 25:95–169, 1983.

- Cousineau, Guy and Michel Mauny. *函数式编程方法*. 剑桥大学出版社, 1998.

- Crary, Karl. 单子类的健全完备消元. 技术报告 CMU-CS-00-104, 卡内基梅隆大学计算机科学学院, 2000 年 1 月.

- Crary, Karl, Robert Harper, and Derek Dreyer. 高阶模块的类型系统. 在 *编程语言原理 ACM 研讨会 (POPL)*, 美国俄勒冈州波特兰, 2002.

- Crary, Karl, Robert Harper, and Sidd Puri. 什么是递归模块？ 在 *编程语言设计与实现 ACM SIGPLAN 会议 (PLDI)*, 第 50–63 页, 1999 年 5 月.

- Crary, Karl, Stephanie Weirich, and J. Gregory Morrisett. 类型擦除语义中的内向多态. 在 *函数式编程国际会议 (ICFP)*, 美国马里兰州巴尔的摩, 第 301–312 页, 1998.

- Crole, Roy. *类型范畴*. 剑桥大学出版社, 1994.

- Curien, Pierre-Louis and Giorgio Ghelli. 子类型 + 外延性：\(F_\omega\) 中 \(\beta\eta\)-归约的合流性. 在 T. Ito 和 A. R. Meyer 编辑, *计算机软件理论方面 (仙台，日本)*, 计算机科学讲义第 526 卷, 第 731–749 页. 春秋社, 1991 年 9 月.

- Curien, Pierre-Louis and Giorgio Ghelli. 子类型化的一致性：\(F_\leq\) 中的最小类型化与类型检查. *计算机科学中的数学结构*, 2:55–91, 1992. 另见 Carl A. Gunter 和 John C. Mitchell 编辑, *面向对象编程的理论方面：类型、语义与语言设计* (麻省理工学院出版社, 1994).

- Curry, Haskell B. and Robert Feys. *组合逻辑*, 第 1 卷. 北荷兰出版社, 1958. 第二版, 1968.

- Damas, Luis and Robin Milner. 函数式程序的主类型方案. 在 *编程语言原理 ACM 研讨会 (POPL)*, 美国新墨西哥州阿尔伯克基, 第 207–212 页, 1982.

- Danvy, Olivier. 类型导向的部分求值. 在 John Hatcliff, Torben Æ. Mogensen, 和 Peter Thiemann 编辑, 部分求值 - 实践与理论；1998 年 DIKU 夏季学校论文集, 计算机科学讲义第 1706 卷, 第 367–411 页, 丹麦哥本哈根, 1998 年 7 月. 春秋社.

- Davey, Brian A. and Hilary A. Priestley. 格与序论导论. 剑桥大学出版社, 1990.

- Davies, Rowan. Standard ML 的细化类型检查器. 在 代数方法与软件技术国际会议, 计算机科学讲义第 1349 卷. 春秋社, 1997.

- Davies, Rowan and Frank Pfenning. 分阶段计算的模态分析. 在 编程语言原理 ACM 研讨会 (POPL), 美国佛罗里达州圣彼得堡海滩, 第 258–270 页, 1996.

- de Bruijn, Nicolas G. 带无名虚元的 λ-演算记法：一种用于自动公式操作并应用于 Church-Rosser 定理的工具. Indag. Math., 34(5):381–392, 1972.

- de Bruijn, Nicolas G. AUTOMATH 项目综述. 在 J. P. Seldin 和 J. R. Hindley 编辑, 献给 H. B. Curry：组合逻辑、λ-演算与形式主义论文集, 第 589–606 页. 学术出版社, 1980.

- De Millo, Richard A., Richard J. Lipton, and Alan J. Perlis. 定理与程序证明的社会过程. ACM 通讯, 22(5):271–280, 1979 年 5 月. 早期版本曾发表于 编程语言原理 ACM 研讨会 (POPL), 美国加利福尼亚州洛杉矶, 1977 年, 第 206–214 页.

- Detlefs, David L., K. Rustan M. Leino, Greg Nelson, and James B. Saxe. 扩展静态检查. 技术报告 159, 康柏系统研究中心 (SRC), 1998. 另见 http://research.compaq.com/SRC/esc/overview.html.

- Donahue, James and Alan Demers. 数据类型即值. ACM 编程语言与系统事务, 7(3):426–445, 1985 年 7 月.

- Dowek, Gilles, Thérèse Hardin, Claude Kirchner, and Frank Pfenning. 通过显式替换进行统一：高阶模式的情况. 在 M. Maher 编辑, 逻辑编程联合国际会议与研讨会论文集, 第 259–273 页, 德国波恩, 1996 年 9 月. 麻省理工学院出版社.

- Drossopoulou, Sophia, Susan Eisenbach, and Sarfraz Khurshid. Java 类型系统是健全的吗？ 对象系统的理论与实践, 7(1):3–24, 1999. 摘要见 面向对象编程欧洲会议 (ECOOP), 1997.

- Duggan, Dominic and Adriana Compagnoni. 对象类型构造子的子类型. 在 面向对象语言基础研讨会 (FOOL), 非正式论文集, 1999 年 1 月.

- Dybvig, R. Kent. Scheme 编程语言. Prentice-Hall, Inc., 新泽西州恩格尔伍德克利夫斯, 第二版, 1996. 电子版可于以下地址获取 http://www.scheme.com/tspl2d/.




## 参考文献

Eidorff, Peter, Fritz Henglein, Christian Mossin, Henning Niss, Morten Heine B. Sørensen, and Mads Tofte. AnnoDomini in practice: 千年虫问题的类型论方法. 在 Jean-Yves Girard (编), 类型 Lambda 演算与应用研讨会论文集 (TLCA), 计算机科学讲义丛书第 1581 卷, 第 6–13 页, 意大利拉奎拉, 1999 年 4 月. Springer-Verlag.

Eifrig, Jonathan, Scott Smith, and Valery Trifonov. 递归受限类型的类型推断及其在 OOP 中的应用. 在 1995 年编程语义学数学基础会议论文集中, 理论计算机科学电子笔记第 1 卷. Elsevier, 1995.

Feinberg, Neal, Sonya E. Keene, Robert O. Mathews, and P. Tucker Wington. Dylan 编程书. 艾迪生-威斯利长曼, 马萨诸塞州雷丁, 1997.

Felleisen, Matthias and Daniel P. Friedman. 少量 Java, 少数模式. 麻省理工出版社, 马萨诸塞州剑桥, 1998.

Felt, Amy, Elsa Gunter, John Hannan, Dale Miller, Gopalan Nadathur, and Andre Scedrov. Lambda Prolog: 一种扩展的逻辑编程语言. 在 E. Lusk, R. Overbeek (编), 第 9 届自动推理国际会议论文集中, LNCS 第 310 卷, 第 754–755 页, 柏林, 1988 年 5 月. Springer.

Filinski, Andrzej. 类型导向部分求值的语义描述. 在 Gopalan Nadathur (编), 声明式编程原理与实践国际会议论文集中, 计算机科学讲义丛书第 1702 卷, 第 378–395 页, 法国巴黎, 1999 年 9 月. Springer-Verlag. 扩展版本可作为技术报告 BRICS RS-99-17 获得.

Filinski, Andrzej. 计算 Lambda 演算的求值归一化. 在 Samson Abramsky (编), 类型 Lambda 演算与应用, 第 5 届国际会议, TLCA 2001, 计算机科学讲义丛书第 2044 卷, 第 151–165 页, 波兰克拉科夫, 2001 年 5 月. Springer-Verlag.

Fisher, Kathleen. 类 = 对象 + 数据抽象. 在 Kim Bruce 和 Giuseppe Longo (编), 面向对象语言基础研讨会 (FOOL, 非正式论文集) 中, 1996 年 7 月. 特邀报告. 另可作为斯坦福大学技术报告 STAN-CS-TN-96-31 获得.

Fisher, Kathleen. 面向对象编程语言的类型系统. 博士论文, 斯坦福大学, 1996b. STAN-CS-TR-98-1602.

Fisher, Kathleen, Furio Honsell, and John C. Mitchell. 对象与方法专用化的 Lambda 演算. 北欧计算机期刊 (原 BIT), 1:3–37, 1994. 摘要刊于 IEEE 计算机科学逻辑研讨会论文集, 1993, 26–38.

Fisher, Kathleen and John Mitchell. 面向对象语言类型系统的发展. 面向对象系统理论与实践, 1(3):189–220, 1996.

Fisher, Kathleen and John C. Mitchell. 关于类、对象与数据抽象之间的关系. 面向对象系统理论与实践, 4(1):3–25, 1998.

Fisher, Kathleen and John H. Reppy. Moby 的类机制设计. 在 程序设计语言设计与实现 SIGPLAN 会议 (PLDI) 中, 第 37–49 页, 1999.

Flanagan, Cormac and Matthias Felleisen. 组合式集合分析. ACM SIGPLAN 通讯, 32(5):235-248, 1997 年 5 月.

Flatt, Matthew and Matthias Felleisen. 单元: 面向高阶语言的酷模块. 在 ACM SIGPLAN 程序设计语言设计与实现会议 (PLDI) 中, 加拿大蒙特利尔, 第 236-248 页, 1998.

Flatt, Matthew, Shriram Krishnamurthi, and Matthias Felleisen. 类与混合. 在 ACM 编程语言原理研讨会 (POPL) 中, 加利福尼亚州圣地亚哥, 1998 年 1 月.

Flatt, Matthew, Shriram Krishnamurthi, and Matthias Felleisen. 程序员的类与混合归约语义. 技术报告 TR97-293, 赖斯大学计算机科学系, 1998 年 2 月. 1999 年 6 月更正.

Freeman, Tim and Frank Pfenning. ML 的细化类型. 在 ACM SIGPLAN 程序设计语言设计与实现会议 (PLDI) 中, 安大略省多伦多, 1991 年 6 月.

Frege, Gottlob. 概念文字: 纯思想的算术仿制公式语言. 哈莱: L. Nebert, 1879. 有多种译本可供参考.

Friedman, Daniel P. and Matthias Felleisen. Schemer 之小. 麻省理工出版社, 1996.

Friedman, Daniel P., Mitchell Wand, and Christopher T. Haynes. 编程语言精要. 麕格劳-希尔图书公司, 纽约, 纽约, 第二版, 2001.

Friedman, Harvey. 函数之间的相等性. 在 Rohit Parikh (编), 逻辑 Colloquium, 数学讲义丛书第 453 卷, 第 22-37 页, 柏林, 1975. Springer-Verlag.

Gallier, Jean. 关于 Girard 的 "Candidats de reductibilité". 在 Piergiorgio Odifreddi (编), 逻辑与计算机科学中, APIC 数据处理研究第 31 卷, 第 123-203 页. Academic Press, 1990.

Gallier, Jean. 构造逻辑: 第一部分: 证明系统与类型化 $\lambda$-演算教程. 理论计算机科学, 110(2):249-339, 1993 年 3 月.

Gandy, Robin O. 简单类型论. 在 Logic Colloquium '76 中, 数学逻辑与基础研究第 87 卷, 第 173-181 页. North Holland, 1976.

Gapeyev, Vladimir, Michael Levin, and Benjamin Pierce. 递归子类型揭秘. 在 函数式编程国际会议 (ICFP) 中, 加拿大蒙特利尔, 2000. 即将发表于 函数式编程期刊.

Garrigue, Jacques and Hassan Aït-Kaci. 类型化多态标签选择 Lambda 演算. 在 ACM 编程语言原理研讨会 (POPL) 中, 俄勒冈州波特兰, 第 35-47 页, 1994.

Garrigue, Jacques and Didier Rémy. 扩展 ML 的半显式多态性. 在 Martin Abadi 和 Takayasu Ito (编), 计算机软件理论方面国际研讨会 (TACS) 中, 日本仙台, 第 20-46 页. Springer-Verlag, 1997 年 9 月.

Ghelli, Giorgio. 关于整合包含与参数多态性的最小类型系统的证明理论研究. 博士论文, 比萨大学, 1990 年 3 月. 技术报告 TD-6/90, 比萨大学信息学系.

Ghelli, Giorgio. 递归类型并非 F<: 的保守扩展. 在 M. Bezen 和 J.F. Groote (编), 类型 Lambda 演算与应用 (TLCA) 中, 荷兰乌得勒支, 计算机科学讲义丛书第 664 卷, 第 146–162 页, 柏林, 1993 年 3 月. Springer-Verlag.

Ghelli, Giorgio. F<: 类型检查的发散性. 理论计算机科学, 139 (1,2):131–162, 1995.

Ghelli, Giorgio. 系统 F-bounded 的终止性: 一个完整的证明. 信息与计算, 139(1):39–56, 1997.

Ghelli, Giorgio and Benjamin Pierce. 有界存在类型与最小类型化. 理论计算机科学, 193:75–96, 1998.

Gifford, David, Pierre Jouvelot, John Lucassen, and Mark Sheldon. FX-87 参考手册. 技术报告 MIT/LCS/TR-407, 麻省理工学院计算机科学实验室, 1987 年 9 月.

Girard, Jean-Yves. 高阶算术的函数解释与割消除. 国家博士论文, 巴黎第七大学, 1972. 摘要刊于 第二届斯堪的纳维亚逻辑研讨会论文集 (J.E. Fenstad 编), North-Holland, 1971 (第 63–92 页).

Girard, Jean-Yves. 线性逻辑. 理论计算机科学, 50:1–102, 1987.

Girard, Jean-Yves, Yves Lafont, and Paul Taylor. 证明与类型, 剑桥理论计算机科学丛书第 7 卷. 剑桥大学出版社, 1989.

Glew, Neal. 命名层次类型的类型分派. 在 函数式编程国际会议 (ICFP) 中, 法国巴黎, 第 172–182 页, 1999.

Gordon, Andrew. 共归纳与函数式编程教程. 在 函数式编程, 格拉斯哥 1994 中, 第 78–95 页. Springer 计算机研讨会丛书, 1995.

Gordon, Michael J. 向 ML 添加 eval. 手稿, 约 1980 年.

Gordon, Michael J., Robin Milner, and Christopher P. Wadsworth. 爱丁堡 LCF. Springer-Verlag LNCS 78, 1979.

Goto, Eiichi. 扩展 Lisp 中的单复制与关联算法. 技术报告 TR 74-03, 东京大学, 1974 年 5 月.

Goubault-Larrecq, Jean and Ian Mackie. 证明理论与自动推理 (应用逻辑丛书, 第 6 卷). Kluwer, 1997.

Grattan-Guinness, Ivor. 数学根源的探索, 1870–1940: 从康托尔经罗素到哥德尔的逻辑、集合论与数学基础. 普林斯顿大学出版社, 2001.

Gries, David (编). 编程方法学. Springer-Verlag, 纽约, 1978.




甘特，卡尔·A. *程序设计语言语义：结构与技术*. MIT出版社, 1992.

甘特，卡尔·A. 和 约翰·C. 米切尔. *面向对象编程的理论方面：类型、语义与语言设计*. MIT出版社, 1994.

霍尔，科德莉娅·V., 凯文·哈蒙德, 西蒙·L. 佩顿·琼斯, 和 菲利普·L. 沃德勒. Haskell中的类型类. *ACM 程序设计语言与系统事务*, 18 (2):109-138, 1996年3月.

哈尔莫斯，保罗·R. *朴素集合论*. 施普林格, 纽约, 1987.

哈珀，罗伯特. 多态引用的简化说明. *信息处理快报*, 51(4):201-206, 1994年8月. 另见 (Harper, 1996).

哈珀，罗伯特. 关于“多态引用的简化说明”的注释 [Inform. Process. Lett. 51 (1994), no. 4, 201-206; MR 95f:68142]. *信息处理快报*, 57(1):15-16, 1996年1月. 参见 (Harper, 1994).

哈珀，罗伯特, 布鲁斯·杜巴, 和 大卫·麦克奎因. ML中的一等续体. *函数式编程期刊*, 3(4), 1993年10月. 简短版本刊载于 POPL '91。

哈珀，罗伯特, 弗里奥·洪塞尔, 和 戈登·普洛特金. 定义逻辑的框架. *ACM期刊*, 40(1):143-184, 1992. 摘要刊载于 LICS'87。

哈珀，罗伯特 和 马克·利利布里奇. 具有共享的高阶模块的类型论方法. 在 *ACM 程序设计语言原理研讨会 (POPL), 俄勒冈州波特兰* 中, 页码 123-137, 1994年1月.

哈珀，罗伯特, 约翰·C. 米切尔, 和 欧亨尼奥·莫吉. 高阶模块与阶段区别. 在 *ACM 程序设计语言原理研讨会 (POPL), 加利福尼亚州旧金山* 中, 页码 341-354, 1990年1月.

哈珀，罗伯特 和 格雷格·莫里塞特. 使用内省类型分析编译多态. 在 *ACM 程序设计语言原理研讨会 (POPL), 加利福尼亚州旧金山* 中, 页码 130-141, 1995.

哈珀，罗伯特 和 本杰明·皮尔斯. 基于对称串联的记录演算. 在 *ACM 程序设计语言原理研讨会 (POPL), 佛罗里达州奥兰多* 中, 页码 131-142, 1991年1月. 扩展版本可作为卡内基梅隆技术报告 CMU-CS-90-157 获得.

哈珀，罗伯特 和 克里斯托弗·斯通. Standard ML的类型论诠释. 在 Gordon Plotkin、Colin Stirling 和 Mads Tofte (编), *证明、语言与交互：献给罗宾·米尔纳的论文集* 中. MIT出版社, 2000.

长谷川，龙. 多态的外延坍缩项模型的参数化及其范畴性质. 在 Takayasu Ito 和 Albert Meyer (编), *计算机软件理论方面 (TACS), 日本仙台* 中, 1991.

林，进. 用于程序提取的单例、并集与交集类型. 在 T. Ito 和 A. R. Meyer (编), *计算机软件理论方面 (日本仙台)* 中, 计算机科学讲义 第526卷, 页码 701-730. 施普林格-维拉格, 1991年9月. 全文刊载于 *信息与计算*, 109(1/2):174-210, 1994.

亨格莱恩，弗里茨. 带多态递归的类型推断. *ACM 程序设计语言与系统事务*, 15(2):253-289, 1993.

亨格莱恩，弗里茨. 动态类型：语法与证明理论. *计算机程序设计科学*, 22(3):197-230, 1994年6月. 第四届欧洲编程研讨会 (雷恩, 1992) 精选论文.

亨格莱恩，弗里茨 和 哈里·G. 迈尔森. 高阶类型化lambda演算类型推断的复杂性. 在 ACM 程序设计语言原理研讨会 (POPL), 佛罗里达州奥兰多 中, 页码 119-130, 1991年1月.

亨尼西，马修. 程序设计语言语义：使用运行语义的基础介绍. 约翰·威利父子公司, 1990. 目前绝版；可从 http://www-cogs.susx.ac.uk/users/matthewh/semnotes.ps.gz 获得.

亨尼西，马修 和 詹姆斯·赖利. 移动代理系统中的资源访问控制. 在 Uwe Nestmann 和 Benjamin C. Pierce (编), HLCL '98: 高级并发语言 (法国尼斯, 1998年9月12日) 中, ENTCS 第16.3卷, 页码 3-17. 艾尔塞维尔科学出版社, 1998. 全文可作为 Sussex University CogSci Report 2/98 获得，地点 Brighton.

欣德利，J. 罗杰. 组合逻辑中对象的主类型方案. *美国数学学会汇刊*, 146:29-60, 1969.

欣德利，J. 罗杰. 带交集的类型：导论. *计算形式化方面*, 4:470-486, 1992.

欣德利，J. 罗杰. 基本简单类型理论, 理论计算机科学剑桥丛书 第42卷. 剑桥大学出版社, 剑桥, 1997.

欣德利，J. 罗杰 和 乔纳森·P. 塞尔登. 组合子与$\lambda$-演算导论, 伦敦数学学会学生教材 第1卷. 剑桥大学出版社, 1986.

黄，美, 约翰·米切尔, 和 拉梅什·维斯瓦纳坦. Standard ML-NJ 弱多态与命令式结构. 在 第八届年度IEEE计算机科学逻辑研讨会论文集 中, 页码 15-25. IEEE计算机学会出版社, 1993.

霍达斯，J. S. Lolli: 带线性上下文管理的$\lambda$Prolog扩展. 在 D. Miller (编), $\lambda$Prolog编程语言研讨会 中, 页码 159-168, 宾夕法尼亚州费城, 1992年8月.

霍夫曼，马丁. 依赖类型的语法与语义. 在 *计算的语义与逻辑* 中. 剑桥大学出版社, 1997.

霍夫曼，马丁 和 本杰明·皮尔斯. 正子类型. 在 ACM 程序设计语言原理研讨会 (POPL), 加利福尼亚州旧金山 中, 页码 186-197, 1995年1月. 全文刊载于 *信息与计算*, 第126卷, 第1期, 1996年4月. 同时可作为爱丁堡大学技术报告 ECS-LFCS-94-303 获得，1994年9月.

霍夫曼，马丁 和 本杰明·皮尔斯. 对象的统一类型论框架. *函数式编程期刊*, 5(4):593-635, 1995年10月b. 早期版本曾刊载于 1994年计算机科学理论方面研讨会 (页码 251-262)，并以标题 "对象与子类型的抽象视角 (初步报告)" 刊载于爱丁堡大学 LFCS 技术报告 ECS-LFCS-92-226, 1992.

霍克，J.G. 理解Russell - 初步尝试. 在 *数据类型语义国际研讨会论文集, 索菲亚安提波利斯 (法国), Springer LNCS 173* 中, 页码 69-85. 施普林格-维拉格, 1984.

霍普克罗夫特，约翰·E. 和 杰弗里·D. 乌尔曼. *自动机理论、语言与计算导论*. 艾迪生-韦斯利, 1979.

细谷，春男 和 本杰明·皮尔斯. 正则表达式模式匹配. 在 *ACM 程序设计语言原理研讨会 (POPL), 英国伦敦* 中, 2001.

细谷，春男 和 本杰明·C. 皮尔斯. 局部类型推断有多好? 技术报告 MS-CIS-99-17, 宾夕法尼亚大学, 1999年6月.

细谷，春男 和 本杰明·C. 皮尔斯. XDuce: 一种类型化的XML处理语言 (初步报告). 在 *网络与数据库国际研讨会 (WebDB)* 中, 2000年5月.

细谷，春男, Jérôme Vouillon, 和 本杰明·C. 皮尔斯. XML的正则表达式类型. *ACM 程序设计语言与系统事务 (TOPLAS)*, 2001. 即将发表; 简短版本刊载于 ICFP 2000。

霍华德，威廉·A. 有限类型的可遗传大泛函. 在 Anne Sjerp Troelstra (编), *直觉算术与分析的元数学研究*, 数学讲义 第344卷, 页码 454-461. 施普林格-维拉格, 柏林, 1973. 附录.

霍华德，威廉·A. 公式即类型的构造观念. 在 J. P. 塞尔登 和 J. R. 欣德利 (编), *献给 H. B. Curry：组合逻辑、Lambda演算与形式主义论文集* 中, 页码 479-490. 学术出版社, 纽约, 1980. 1969年文章的重印.

道格拉斯·豪. *构造性类型理论实现中的推理自动化*. 博士论文, 康奈尔大学, 1988.

保罗·哈达克, S. 佩顿·琼斯, P. 沃德勒, B. 布特尔, J. 费尔贝恩, J. 法塞尔, M. M. 古兹曼, K. 哈蒙德, J. 休斯, T. 约翰松, D. 奇伯茨, R. 尼希尔, W. 帕坦, 和 J. 彼得森. Haskell编程语言报告, 版本 1.2. *SIGPLAN通讯*, 27(5), 1992年5月.




## 参考文献

- Huet, Gérard. 类型化\(\lambda\)-演算的统一算法. *理论计算机科学*, 1:27-57, 1975.

- Huet, Gérard. *在1, 2, ..., \(\omega\)阶语言中求解方程*. 巴黎第7大学（法国）国家博士论文, 1976.

- Huet, Gérard, 编. *函数式编程的逻辑基础*. 德克萨斯大学奥斯汀分校编程年鉴系列. Addison-Wesley, 1990.

- Hyland, J. Martin E. and C.-H. Luke Ong. 论PCF的全抽象性：I、II和III. *信息与计算*, 163(2):285-408, 2000年12月.

- Igarashi, Atsushi, Benjamin Pierce, and Philip Wadler. 轻量级Java：面向Java和GJ的最小核心演算. 在 *面向对象编程：系统、语言与应用(ACM OOPSLA)研讨会*, 1999年10月. 全文将刊登于 *ACM编程语言与系统事务(TOPLAS)*, 2001.

- Igarashi, Atsushi and Benjamin C. Pierce. 关于内部类. 在 *面向对象编程欧洲会议(ECOOP)*, 2000. 也在第七届面向对象语言基础国际研讨会(FOOL)非正式论文集中. 将刊登于 *信息与计算*.

- Igarashi, Atsushi, Benjamin C. Pierce, and Philip Wadler. 原始类型配方. 在 *面向对象语言基础研讨会(FOOL)*, 2001.

- Ishtiaq, Samin and Peter O'Hearn. BI作为可变数据结构断言语言. 在 *编程语言原理ACM研讨会(POPL)*, 伦敦, 英国, 2001.

- Jacobs, Bart. *范畴逻辑与类型论*. 数理逻辑与数学基础研究丛书第141卷. North Holland, Elsevier, 1999.

- Jagannathan, Suresh and Andrew Wright. 用于避免运行时检查的有效流分析. 在 *第二届国际静态分析研讨会论文集*, *计算机科学讲义*第983卷, 第207-224页. Springer-Verlag, 1995.

- Jay, C. Barry and Milian Sekanina. 数组程序形状检查. 在 *计算：Australasian理论研讨会（论文集）*, *澳大利亚计算机科学通讯*第19卷, 第113-121页, 1997.

- Jim, Trevor. 秩-2类型系统与递归定义. 技术报告 MIT/LCS/TM-531, 麻省理工学院计算机科学实验室, 1995年11月.

- Jim, Trevor. 什么是主类型，它们有什么用？. 在 *ACM, 编, 编程语言原理ACM研讨会(POPL)*, 佛罗里达州圣彼得堡海滩, 第42-53页, 1996.

- Jim, Trevor and Jens Palsberg. 带子类型的递归类型系统中的类型推断. 手稿, 1999.

- Jones, Mark P. ML类型化、显式多态与限定类型, 1994a.

- Jones, Mark P. *限定类型：理论与实践*. 剑桥大学出版社, 1994b.

- Jones, Richard and Rafael D. Lins. *垃圾回收：自动动态内存管理算法*. Wiley, 1996.

- Jouvelot, Pierre and David Gifford. 类型与效果的代数重构. 在 *编程语言原理ACM研讨会(POPL)*, 佛罗里达州奥兰多, 第303-310页, 1991年1月.

- Jutting, L.S. van Benthem, James McKinna, and Robert Pollack. 纯类型系统的检查算法. 在 Henk Barendregt 和 Tobias Nipkow, 编, *证明与程序类型国际研讨会论文集*, 第19-61页, 荷兰奈梅亨, 1994年5月. Springer-Verlag LNCS 806.

- Kaes, Stefan. 多态编程语言中的参数化重载. 在 H. Ganzinger, 编, *欧洲编程研讨会论文集*, *计算机科学讲义*第300卷, 第131-144页. Springer-Verlag, 1988.

- Kahn, Gilles. 自然语义. 在 *计算机科学理论方面研讨会(STACS)论文集*, *计算机科学讲义*第247卷, 第22-39页. Springer-Verlag, 1987.

- Kamin, Samuel N. Smalltalk-80中的继承：一种指称定义. 在 *编程语言原理ACM研讨会(POPL)*, 加利福尼亚州圣地亚哥, 第80-87页, 1988年1月.

- Kamin, Samuel N. and Uday S. Reddy. 面向对象语言的两个语义模型. 在 Carl A. Gunter 和 John C. Mitchell, 编, *面向对象编程的理论方面：类型、语义与语言设计*, 第464-495页. MIT出版社, 1994.

- Katiyar, Dinesh, David Luckham, and John Mitchell. 原型语言的类型系统. 在 *编程语言原理ACM研讨会(POPL)*, 俄勒冈州波特兰, 第138-150页, 1994年1月.

- Katiyar, Dinesh and Sriram Sankar. 完全界定量化是可判定的. 在 *ACM SIGPLAN ML及其应用研讨会论文集*, 1992年6月.

- Kelsey, Richard, William Clinger, and Jonathan Rees. Scheme算法语言修订版5报告. *高阶与符号计算*, 11(1):7-105, 1998. 也刊载于 ACM SIGPLAN Notices 33(9), 1998年9月.

- Kennedy, Andrew. 维度类型. 在 Donald Sannella, 编, *编程语言与系统——ESOP'94，第5届欧洲编程研讨会*, *计算机科学讲义*第788卷, 第348-362页, 英国爱丁堡, 1994年4月11-13日. Springer.

- Kernighan, Brian W. and Dennis M. Ritchie. *C程序设计语言*. Prentice Hall, Englewood Cliffs, 第二版, 1988.

- Kfoury, Assaf J., Harry Mairson, Franklyn Turbak, and Joe B. Wells. 有限秩交叉类型系统中类型化与表达能力的关系. 在 函数式编程国际会议(ICFP), 法国巴黎, ACM Sigplan Notices第34(9)卷, 第90–101页, 纽约, 1999年9月27–29日. ACM出版社.

- Kfoury, Assaf J. and Jerzy Tiuryn. 多态\(\lambda\)-演算有限秩片段中的类型重构. 在 第五届IEEE计算机科学逻辑年度研讨会, 第2–11页, 宾夕法尼亚州费城, 1990年6月. 全文刊载于 信息与计算, 98(2), 228–257, 1992.

- Kfoury, Assaf J., Jerzy Tiuryn, and Pawel Urzyczyn. ML类型化是DEXPTIME-完全的. 在 第15届代数与编程树colloquium论文集, 第206–220页. Springer LNCS 431, 1990.

- Kfoury, Assaf J., Jerzy Tiuryn, and Pawel Urzyczyn. 存在多态递归时的类型重构. ACM编程语言与系统事务, 15(2):290–311, 1993年4月.

- Kfoury, Assaf J., Jerzy Tiuryn, and Pawel Urzyczyn. 半统一问题的不可判定性. 信息与计算, 102(1):83–101, 1993年1月. 摘要刊载于 STOC 1990.

- Kfoury, Assaf J., Jerzy Tiuryn, and Pawel Urzyczyn. ML类型化分析. ACM期刊, 41(2):368–398, 1994年3月.

- Kfoury, Assaf J. and Joe B. Wells. 有限秩交叉类型的主性与可判定类型推断. 在 ACM编程语言原理研讨会(POPL), 德克萨斯州圣安东尼奥, 第161–174页, 纽约, 1999年1月. ACM.

- Kiczales, Gregor, Jim des Rivières, and Daniel G. Bobrow. 元对象协议的艺术. MIT出版社, 马萨诸塞州剑桥, 1991.

- Kirchner, Claude and Jean-Pierre Jouannaud. 抽象代数中的方程求解：统一的基于规则的综述. 研究报告 561, 巴黎南大学, 法国奥塞, 1990年4月.

- Klop, Jan W. 组合约简系统. 数学中心丛书 127. 阿姆斯特丹数学中心, 1980.

- Kobayashi, Naoki, Benjamin C. Pierce, and David N. Turner. 线性与π演算. 在 ACM编程语言原理研讨会(POPL), 佛罗里达州圣彼得堡海滩, 1996. 全文刊载于 *ACM编程语言与系统事务*, 21(5), 第914–947页, 1999年9月.

- Kozen, Dexter, Jens Palsberg, and Michael I. Schwartzbach. 高效递归子类型. 在 ACM编程语言原理研讨会(POPL), 南卡罗来纳州查尔斯顿, 第419–428页, 1993.

- Laan, Twen Disma Laurens. 逻辑与数学中类型论的演变. 博士论文, 埃因霍温理工大学, 1997.

- Landin, Peter J. 表达式的机械求值. 计算机期刊, 6: 308–320, 1964年1月.



Landin, Peter J. ALGOL 60 与 Church 的 lambda 记法的对应关系：第一部分和第二部分。计算机协会通讯，8(2,3):89-101, 158-165，1965年2月和3月。

Landin, Peter J. 接下来的700种编程语言。计算机协会通讯，9(3):157-166，1966年3月。

Lassez, Jean-Louis 和 Gordon Plotkin，编。计算逻辑：献给 Alan Robinson 的论文集。MIT出版社，1991。

Laufer, Konstantin. 多态类型推断与抽象数据类型。博士论文，纽约大学，1992。

Laufer, Konstantin 和 Martin Odersky. 多态类型推断与抽象数据类型。ACM 程序设计语言与系统事务 (TOPLAS)，16(5):1411-1430，1994年9月。摘要载于 Phoenix 声明式编程研讨会与工作坊，1991年11月。

League, Christopher, Zhong Shao, 和 Valery Trifonov. 在类型中间语言中表示 Java 类。载于国际函数式编程会议 (ICFP)，法国巴黎，1999年9月。

League, Christopher, Valery Trifonov, 和 Zhong Shao. Featherweight Java 的类型保持编译。载于面向对象语言基础 (FOOL'8)，伦敦，2001年1月。

Lee, Oukseh 和 Kwangkeun Yi. 关于业界公认的 let-多态类型推断算法的证明。ACM 程序设计语言与系统事务，20(4):707-723，1998年7月。

Leivant, Daniel. 多态类型推断。载于第10届年度 ACM 编程语言原理研讨会论文集。ACM，1983。

Lemmon, E. John, Carew A. Meredith, David Meredith, Arthur N. Prior, 和 Ivo Thomas. 纯严格蕴含演算，1957。胶印版，1957；发表于 Davis, Hockney, 和 Wilson 编，哲学逻辑，D. Reidel 公司，荷兰，1969，第 215-250 页。

Leroy, Xavier. 显式类型、模块与分离编译。载于 ACM 编程语言原理研讨会 (POPL)，俄勒冈州波特兰，第 109-122 页，1994年1月。

Leroy, Xavier. Objective Caml 系统：文档与用户手册，2000。与 Damien Doligez, Jacques Garrigue, Didier Rémy, 和 Jérôme Vouillon 合著。可从 http://caml.inria.fr 获取。

Leroy, Xavier 和 Michel Mauny. ML 中的动态性。载于 John Hughes 编，ACM 函数式编程语言与计算机体系结构研讨会 (FPCA) 1991，计算机科学讲义第 523 卷，第 406-426 页。Springer-Verlag，1991。

Leroy, Xavier 和 François Pessaux. 基于类型的未捕获异常分析。ACM 程序设计语言与系统事务，22(2):340-377，2000年3月。摘要载于 ACM 编程语言原理研讨会 (POPL)，德克萨斯州圣安东尼奥，1999。

Leroy, Xavier 和 François Rouaix. 类型化小程序的安全属性。载于 ACM 编程语言原理研讨会 (POPL)，加利福尼亚州圣地亚哥，第 391-403 页，1998年1月。

Leroy, Xavier 和 Pierre Weis. 多态类型推断与赋值。载于 ACM 编程语言原理研讨会 (POPL)，佛罗里达州奥兰多，第 291-302 页，1991。

Lescanne, Pierre 和 Jocelyn Rouyer-Degli. 带 de Bruijn 层级的显式替换。载于 J. Hsiang 编，第6届重写技术与应用会议 (RTA) 论文集，德国凯撒斯劳滕，第 914 卷，第 294-308 页，1995。

Levin, Michael Y. 和 Benjamin C. Pierce. Tinkertype：一种用于玩转形式系统的语言。函数式编程杂志，2001。即将发表。初版作为受邀演讲发表于逻辑框架与元语言工作坊 (LFM)，2000年6月。

Lillibridge, Mark. 半透明求和：高阶模块系统的基础。博士论文，卡内基梅隆大学计算机科学学院，宾夕法尼亚州匹兹堡，1997年5月。

Liskov, Barbara, Russell Atkinson, Toby Bloom, Elliott Moss, J. Craig Schaffert, Robert Scheifler, 和 Alan Snyder. CLU 参考手册。Springer-Verlag，1981。

Liskov, Barbara, Alan Snyder, Russell Atkinson, 和 J. Craig Schaffert. CLU 中的抽象机制。计算机协会通讯，20(8):564-576，1977年8月。另载于 S. Zdonik 和 D. Maier 编，面向对象数据库系统选集。

Luo, Zhaohui. 计算与推理：面向计算机科学的类型理论。计算机科学国际专著系列第 11 卷。牛津大学出版社，1994。

Luo, Zhaohui 和 Robert Pollack. LEGO 证明开发系统：用户手册。技术报告 ECS-LFCS-92-211，爱丁堡大学，1992年5月。

Ma, QingMing. 参数化即子类型。载于 ACM 编程语言原理研讨会 (POPL)，新墨西哥州阿尔伯克基，1992年1月。

Mackie, Ian, Lilac：一种基于线性逻辑的函数式编程语言。函数式编程杂志，4(4):395-433，1994年10月。

MacQueen, David. 使用依赖类型表达模块结构。载于 ACM 编程语言原理研讨会 (POPL)，佛罗里达州圣彼特斯堡海滩，第 277-286 页，1986年1月。

MacQueen, David, Gordon Plotkin, 和 Ravi Sethi. 递归多态类型的理想模型。信息与控制，71:95-130，1986。

MacQueen, David B. 使用依赖类型表达模块结构。载于 ACM 编程语言原理研讨会 (POPL)，佛罗里达州圣彼特斯堡海滩，1986。

Magnusson, Lena 和 Bengt Nordström. ALF 证明编辑器及其证明引擎。载于 Henk Barendregt 和 Tobias Nipkow 编，证明与程序的类型，第 213–237 页。Springer-Verlag LNCS 806，1994。

Mairson, Harry G. 判定 ML 类型可推导性是确定性指数时间完全问题。载于 ACM 编程语言原理研讨会 (POPL)，加利福尼亚州旧金山，第 382–401 页。ACM出版社，纽约，1990。

Martin-Löf, Per. 直觉主义类型论：前定义。载于 H. E. Rose 和 J. C. Shepherdson 编，逻辑 Colloquium ’73，第 73–118 页。North-Holland，阿姆斯特丹，1973。

Martin-Löf, Per. 构造数学与计算机编程。载于逻辑、方法论与科学哲学，VI。North Holland，阿姆斯特丹，1982。

Martin-Löf, Per. 直觉主义类型论。Bibliopolis，1984。

Martini, Simone. 有界量词具有区间模型。载于 ACM Lisp 与函数式编程会议论文集，第 174–183 页，犹他州斯诺伯德，1988年7月。ACM。

McCarthy, John. LISP 的历史。载于 R. L. Wexelblat 编，编程语言史，第 173–197 页。Academic Press，纽约，1981。

McCarthy, John, S. R. Russell, D. Edwards, 等。LISP 程序员手册。麻省理工学院人工智能实验室，马萨诸塞州剑桥，1959年11月。手写草稿 + 机器打字。

McKinna, James 和 Robert Pollack. 纯类型系统的形式化。载于 M. Bezem 和 J. F. Groote 编，类型 lambda 演算与应用国际会议论文集，第 289–305 页。Springer-Verlag LNCS 664，1993年3月。

Meertens, Lambert. B 中的增量多态类型检查。载于 ACM 编程语言原理研讨会 (POPL)，德克萨斯州奥斯汀，1983。

Milner, Robin. 编程中的类型多态性理论。计算机与系统科学杂志，17:348–375，1978年8月。

Milner, Robin. 通信系统演算，计算机科学讲义第 92 卷。Springer-Verlag，1980。

Milner, Robin. 通信与并发。Prentice Hall，1989。

Milner, Robin. 多元 π-演算：教程。技术报告 ECS-LFCS-91-180，爱丁堡大学计算机科学系计算机科学基础实验室，英国，1991年10月。发表于逻辑与规范代数国际暑期学校论文集，Marktoberdorf，1991年8月。再版于 F. L. Bauer, W. Brauer, 和 H. Schwichtenberg 编，逻辑与规范代数，Springer-Verlag，1993。

Milner, Robin. 通信与移动系统：π-演算。剑桥大学出版社，1999。

Milner, Robin, Joachim Parrow, 和 David Walker. 移动进程演算（第一部分和第二部分）。信息与计算，100:1–77，1992。




Milner, Robin 和 Mads Tofte. 关系语义中的共归纳. 理论计算机科学, 87:209-220, 1991a.

Milner, Robin 和 Mads Tofte. Standard ML 评注. MIT 出版社, 剑桥, 马萨诸塞州, 1991b.

Milner, Robin, Mads Tofte, 和 Robert Harper. Standard ML 的定义. MIT 出版社, 1990.

Milner, Robin, Mads Tofte, Robert Harper, 和 David MacQueen. Standard ML 的定义（修订版）. MIT 出版社, 1997.

Mitchell, John C. 强制转换与类型推断（摘要）. 在 ACM 编程语言原理研讨会 (POPL), 盐湖城, 犹他州, 第 175-185 页, 1 月 1984a.

Mitchell, John C. 类型推断与类型包含. 在 数据类型语义国际研讨会论文集. 索菲亚-安提波利斯 (法国), 第 257-278 页, 柏林, 6 月 1984b. Springer LNCS 173. 全文刊载于 信息与计算, 第 76 卷, 第 2/3 期, 1988, 第 211-249 页. 载于 逻辑函数式编程基础, G. Huet 编, Addison-Wesley (1990) 153-194.

Mitchell, John C. 表示独立性与数据抽象（初步版本）. 在 ACM 编程语言原理研讨会 (POPL), 圣彼得堡海滩, 佛罗里达州, 第 263-276 页, 1986.

Mitchell, John C. 面向方法专门化与继承的类型化基础. 在 ACM 编程语言原理研讨会 (POPL), 旧金山, 加利福尼亚州, 第 109-124 页, 1 月 1990a. 另载于 Carl A. Gunter 和 John C. Mitchell 编, 面向对象编程的理论方面: 类型, 语义, 与语言设计 (MIT 出版社, 1994).

Mitchell, John C. 编程语言的类型系统. 在 J. van Leeuwen 编, 理论计算机科学手册, 卷 B, 第 365-458 页. 北荷兰出版社, 阿姆斯特丹, 1990b.

Mitchell, John C. 编程语言基础. MIT 出版社, 剑桥, 马萨诸塞州, 1996.

Mitchell, John C. 和 Robert Harper. ML 的精髓. 在 ACM 编程语言原理研讨会 (POPL), 圣地亚哥, 加利福尼亚州, 1988 年 1 月. 全文刊载于 ACM 编程语言与系统事务, 第 15 卷, 第 2 期, 1993, 第 211-252 页, 标题为 "关于 Standard ML 的类型结构".

Mitchell, John C. 和 Albert R. Meyer. 二阶逻辑关系（扩展摘要）. 在 Rohit Parikh 编, 程序逻辑, 计算机科学讲义丛书第 193 卷, 第 225-236 页, 柏林, 1985. Springer-Verlag.

Mitchell, John C. 和 Gordon D. Plotkin. 抽象类型具有存在类型. ACM 编程语言与系统事务, 10(3):470-502, 1988. 摘要刊载于 ACM 编程语言原理研讨会 (POPL), 新奥尔良, 路易斯安那州, 1985.

Morris, James H. 编程语言的 Lambda 演算模型. 技术报告 MIT-LCS//MIT/LCS/TR-57, 麻省理工学院, 计算机科学实验室, 1968 年 12 月.

Morrisett, Greg, Matthias Felleisen, 和 Robert Harper. 内存管理的抽象模型. 在 第七届函数式编程语言与计算机体系结构国际会议 (FPCA'95) 论文集, 第 66–77 页, 拉霍亚, 加利福尼亚州, 1995 年 6 月 25–28 日. ACM SIGPLAN/SIGARCH 和 IFIP WG2.8, ACM 出版社.

Morrisett, Greg, David Walker, Karl Crary, 和 Neal Glew. 从 System F 到类型汇编语言. 在 ACM 编程语言原理研讨会 (POPL), 圣地亚哥, 加利福尼亚州, 第 85–97 页, 1998 年 1 月.

Muggridge, Warwick B., John Hamer, 和 John G. Hosking. 静态类型编程语言中的多方法. 在 Pierre America 编, ECOOP '91: 面向对象编程欧洲会议, 计算机科学讲义丛书第 512 卷, 第 307–324 页. Springer-Verlag, 1991.

Mycroft, Alan. ML 中的动态类型. 手稿, 1983.

Mycroft, Alan. 多态类型方案与递归定义. 在 M. Paul 和 B. Robinet 编, 国际编程研讨会论文集, LNCS 第 167 卷, 第 217–228 页, 图卢兹, 法国, 1984 年 4 月. Springer.

Myers, Andrew C., Joseph A. Bank, 和 Barbara Liskov. Java 的参数化类型. 在 ACM 编程语言原理研讨会 (POPL), 巴黎, 法国, 第 132–145 页, 1997 年 1 月.

Nadathur, Gopalan 和 Dale Miller. λProlog 概览. 在 Robert A. Kowalski 和 Kenneth A. Bowen 编, 逻辑编程: 第五届国际会议与研讨会论文集, 第 1 卷, 第 810–827 页, MIT 出版社, 剑桥, 马萨诸塞州, 1988 年 8 月.

Naur, Peter 等. 算法语言 Algol 60 修订报告. ACM 通讯, 6:1–17, 1963 年 1 月.

Necula, George C. 携带证明的代码. 在 ACM 编程语言原理研讨会 (POPL), 巴黎, 法国, 第 106–119 页, 1997 年 1 月 15–17 日.

Necula, George C. 和 Peter Lee. 无运行时检查的安全内核扩展. 在 第 2 届操作系统设计与实现研讨会 (OSDI '96), 1996 年 10 月 28–31 日, 西雅图, 华盛顿州, 第 229–243 页, 伯克利, 加利福尼亚州, 美国, 1996 年 10 月. USENIX 出版社.

Necula, George C. 和 Peter Lee. 使用携带证明的代码的安全不可信代理. 在 G. Vigna 编, 移动代理与安全, 计算机科学讲义丛书第 1419 卷, 第 61–91 页. Springer-Verlag, 1998.

Nelson, Greg, 编. 使用 Modula-3 的系统编程. Prentice-Hall, 1991.

Nipkow, Tobias 和 David von Oheimb. Java_light 是类型安全的——绝对安全. 在 ACM 编程语言原理研讨会 (POPL), 圣地亚哥, 加利福尼亚州, 第 161–170 页, 1998 年 1 月.

O'Callahan, Robert 和 Daniel Jackson. Lackwit: 基于类型推断的程序理解工具. 在 1997 年国际软件工程会议论文集, 第 338-348 页. ACM 出版社, 1997.

Odersky, Martin. 功能网. 在 欧洲编程研讨会 (ESOP) 论文集, 第 1-25 页. Springer-Verlag, 2000. 计算机科学讲义丛书 1782.

Odersky, Martin 和 Konstantin Läufer. 发挥类型注解的作用. 在 ACM 编程语言原理研讨会 (POPL), 圣彼得堡海滩, 佛罗里达州, 第 54-67 页, 圣彼得堡, 佛罗里达州, 1996 年 1 月 21-24 日. ACM 出版社.

Odersky, Martin, Martin Sulzmann, 和 Martin Wehr. 带约束类型的类型推断. 面向对象系统理论与实践, 5(1):35-55, 1999. 摘要刊载于 面向对象语言基础研讨会 (FOOL), 非正式论文集, 1997.

Odersky, Martin 和 Philip Wadler. 将 Pizza 翻译为 Java: 理论向实践的转化. 在 ACM 编程语言原理研讨会 (POPL), 巴黎, 法国, 第 146-159 页, 1997 年 1 月.

Odersky, Martin 和 Christoph Zenger. 嵌套类型. 在 面向对象语言基础研讨会 (FOOL 8), 2001 年 1 月.

Odersky, Martin, Christoph Zenger, 和 Matthias Zenger. 着色局部类型推断. ACM SIGPLAN 通讯, 36(3):41-53, 2001 年 3 月.

O'Hearn, Peter W., Makoto Takeyama, A. John Power, 和 Robert D. Tennent. 重访干扰的语法控制. 在 MFPS XI, 程序语义数学基础会议, 理论计算机科学电子笔记第 1 卷. Elsevier, 1995 年 3 月.

O'Toole, James W. 和 David K. Gifford. 带一等多态值的类型重构. 在 ACM SIGPLAN 编程语言设计与实现会议 (PLDI), 波特兰, 俄勒冈州, 第 207-217 页, 1989 年 6 月.

Palsberg, Jens 和 Christina Pavlopoulou. 从多变体流信息到交集与并类型. 在 ACM 编程语言原理研讨会 (POPL), 圣地亚哥, 加利福尼亚州, 第 197-208 页, 1998.

Palsberg, Jens 和 Michael I. Schwartzbach. 面向对象类型系统. Wiley, 1994.

Park, David. 无穷序列上的并发与自动机. 在 P. Deussen 编, 第 5 届 GI 理论计算机科学会议论文集, 计算机科学讲义丛书第 104 卷, 第 167-183 页. Springer-Verlag, 柏林, 1981.

Paulin-Mohring, Christine. 从构造演算证明中提取 \( F_\omega \) 的程序. 在 ACM 编程语言原理研讨会 (POPL), 奥斯汀, 德克萨斯州, 第 89-104 页, 1989 年 1 月.

Paulson, Laurence C. 面向程序员的 ML. 剑桥大学出版社, 纽约, 纽约, 第二版, 1996.





奈杰尔·佩里. *实用函数式编程语言的实现*. 博士论文, 帝国学院, 1990.

西蒙·L·佩顿·琼斯 和 大卫·R·莱斯特. *函数式语言的实现*. 普伦蒂斯·霍尔, 1992.

弗兰克·彭宁. 部分多态类型推导与高阶一致性. 在 *ACM Lisp 与函数式编程研讨会 (LFP)，犹他州斯诺伯德*, 第 153–163 页, 1988 年 7 月. 另可作为 Ergo Report 88-048 获得, 卡内基梅隆大学计算机科学学院, 匹兹堡.

弗兰克·彭宁. ELF：用于逻辑定义和验证元编程的语言. 在 *第四届计算机科学逻辑年会*, 第 313–322 页, 加利福尼亚州太平洋格罗夫, 1989 年 6 月. IEEE 计算机学会出版社.

弗兰克·彭宁. 关于部分多态类型重构不可判定性. *信息学基础*, 19(1,2):185–199, 1993a. 初步版本可作为技术报告 CMU-CS-92-105 获得, 卡内基梅隆大学计算机科学学院, 1992 年 1 月.

弗兰克·彭宁. 逻辑框架的细化类型. 在 赫尔曼·格伊弗斯 (编), *证明与程序类型研讨会非正式论文集*, 第 285–299 页, 荷兰奈梅亨, 1993 年 5 月.

弗兰克·彭宁. Elf：演绎系统的元语言. 在 A·邦迪 (编), *第 12 届自动推理国际会议论文集*, 第 811–815 页, 法国南锡, 1994 年 6 月. Springer-Verlag LNAI 814.

弗兰克·彭宁. 逻辑框架的实践. 在 海伦·基希纳 (编), *代数与编程树研讨会论文集*, 第 119–134 页, 瑞典林雪平, 1996 年 4 月. Springer-Verlag LNCS 1059. 受邀报告.

弗兰克·彭宁. 逻辑框架. 在 艾伦·罗宾逊 和 安德烈·沃龙科夫 (编), *自动推理手册*. 艾尔维尔, 1999.

弗兰克·彭宁. *计算与推理*. 剑桥大学出版社, 2001.

弗兰克·彭宁 和 彼得·李. 多态 \(\lambda\)-演算中的元循环性. *理论计算机科学*, 89(1):137–159, 1991 年 10 月 21 日. 摘要见 *TAPSOFT '89，软件开发理论与实践国际联合会议论文集，西班牙巴塞罗那*, 第 345–359 页, Springer-Verlag LNCS 352, 1989 年 3 月.

本杰明·C·皮尔斯. *计算机科学家范畴论基础*. MIT 出版社, 1991a.

本杰明·C·皮尔斯. *带交集类型和有界多态性的编程*. 博士论文, 卡内基梅隆大学, 1991 年 12 月. 可作为计算机科学学院技术报告 CMU-CS-91-205 获得.

本杰明·C·皮尔斯. 有界量化是不可判定的. *信息与计算*, 112(1):131–165, 1994 年 7 月. 另见 卡尔·A·冈特 和 约翰·C·米切尔 (编), *面向对象编程的理论方面：类型、语义与语言设计* (MIT 出版社, 1994). 摘要见 *ACM 编程语言原理研讨会 (POPL)，新墨西哥州阿尔伯克基*.

本杰明·C·皮尔斯. 面向对象编程更简单的类型论基础. 手稿 (电子流传), 1996 年 3 月.

本杰明·C·皮尔斯. 带底元的有界量化. 技术报告 492, 印第安纳大学计算机科学系, 1979a.

本杰明·C·皮尔斯. 交集类型与有界多态性. 计算机科学中的数学结构, 7(2):129-193, 1997 年 4 月. 摘要见 类型 \(\lambda\)-演算与应用, 1993 年 3 月, 第 346-360 页.

本杰明·C·皮尔斯 和 戴维·桑乔尔吉. 移动进程的类型化与子类型化. 在 计算机科学逻辑, 1993. 全文见 计算机科学中的数学结构, 第 6 卷, 第 5 期, 1996.

本杰明·C·皮尔斯 和 马丁·斯蒂芬. 高阶子类型化. 在 IFIP 编程概念、方法与演算工作会议 (PROCOMET), 1994. 全文见 理论计算机科学, 第 176 卷, 第 1-2 期, 第 235-282 页, 1997 (更正见 TCS 第 184 卷 (1997), 第 247 页).

本杰明·C·皮尔斯 和 大卫·N·特纳. 通过部分抽象类型实现静态类型友好函数. 技术报告 ECS-LFCS-93-256, 爱丁堡大学, LFCS, 1993 年 4 月. 另可作为 INRIA-Rocquencourt 研究报告 No. 1899 获得.

本杰明·C·皮尔斯 和 大卫·N·特纳. 面向对象编程的简单类型论基础. 函数式编程杂志, 4(2):207-247, 1994 年 4 月. 摘要见 ACM 编程语言原理研讨会 (POPL), 南卡罗来纳州查尔斯顿, 1993.

本杰明·C·皮尔斯 和 大卫·N·特纳. 带有界量化的局部类型参数合成. 技术报告 495, 印第安纳大学计算机科学系, 1997 年 1 月.

本杰明·C·皮尔斯 和 大卫·N·特纳. 局部类型推导. 在 ACM 编程语言原理研讨会 (POPL), 加利福尼亚州圣地亚哥, 1998. 全文见 ACM 编程语言与系统汇刊 (TOPLAS), 22(1), 2000 年 1 月, 第 1-44 页.

本杰明·C·皮尔斯 和 大卫·N·特纳. Pict：基于 \(\pi\)-演算的编程语言. 在 戈登·普洛特金, 科林·斯特林, 和 马兹·托夫特 (编), 证明、语言与交互：献给罗宾·米尔纳的论文集, 第 455-494 页. MIT 出版社, 2000.

安德鲁·M·皮特. 多态性是集合论的，建设性地. 在 皮特, 波涅, 和 赖德哈德 (编), 范畴论与计算机科学, 爱丁堡, 第 12-39 页. Springer-Verlag, 1987. LNCS 第 283 卷.

安德鲁·M·皮特. 非平凡幂类型不能是多态类型的子类型. 在 第四届计算机科学逻辑年会, 加利福尼亚州太平洋格罗夫, 第 6-13 页. IEEE, 1989 年 6 月.

安德鲁·M·皮特. 参数多态性与运算等价. 计算机科学中的数学结构, 10:321-359, 2000.

马里努斯·J·普拉斯梅耶. CLEAN：基于项图重写的编程环境. 理论计算机科学, 194(1–2), 1998 年 3 月.

戈登·普洛特金. 按名调用、按值调用与 \(\lambda\)-演算. 理论计算机科学, 1:125–159, 1975.

戈登·普洛特金 和 马丁·阿巴迪. 参数多态性逻辑. 在 M·贝泽姆 和 J·F·格鲁特 (编), 类型 \(\lambda\)-演算与应用 (TLCA), 荷兰乌特勒支, 计算机科学讲义丛书第 664 卷, 第 361–375 页. Springer-Verlag, 1993 年 3 月.

戈登·普洛特金, 马丁·阿巴迪, 和 卢卡·卡黛利. 子类型化与参数化. 在 第九届 IEEE 计算机科学逻辑研讨会论文集, 第 310–319 页, 1994.

戈登·D·普洛特金. Lambda 可定义性与逻辑关系. 备忘录 SAI-RM-4, 爱丁堡大学, 苏格兰爱丁堡, 1973 年 10 月.

戈登·D·普洛特金. 将 LCF 视为编程语言. 理论计算机科学, 5:223–255, 1977.

戈登·D·普洛特金. 全类型层次中的 Lambda 可定义性. 在 乔纳森·P·塞尔丁 和 J·罗杰·欣德利 (编), 献给 H·B·柯里：组合逻辑、Lambda 演算与形式主义论文集, 第 363–373 页. Academic Press, 伦敦, 1980.

戈登·D·普洛特金. 运算语义的结构化方法. 技术报告 DAIMI FN-19, 奥胡斯大学计算机科学系, 丹麦奥胡斯, 1981.

埃里克·波尔. 宽度子类型化与多态记录更新. 手稿, 1996 年 6 月.

罗伯特·波拉克. 隐式语法. 第一届逻辑框架研讨会非正式论文集, 安蒂布, 1990 年 5 月.

罗伯特·波拉克. LEGO 理论：扩展构造演算的证明检查器. 博士论文, 爱丁堡大学, 1994.

弗朗索瓦·波蒂耶. 简化子类型约束. 在 函数式编程国际会议 (ICFP), 荷兰阿姆斯特丹, 1997.

加雷尔·波廷格. 强归一化 \(\lambda\)-项的类型赋值. 在 献给 H·B·柯里：组合逻辑、Lambda 演算与形式主义论文集, 第 561–577 页. Academic Press, 纽约, 1980.

威拉德·V·奎因. 本质论：一本断断续续的哲学词典. 哈佛大学出版社, 马萨诸塞州剑桥, 1987.

弗兰克·P·拉姆齐. 数学的基础. 伦敦数学学会会刊, 第 2 系列, 25(5):338–384, 1925. 载于 (Braithwaite, 1931).

阿尔内·兰塔. 类型论语法. 克拉伦登出版社, 牛津, 1995.

克里斯·里德. 函数式编程导论. 国际计算机科学丛书. Addison-Wesley, 英国沃金厄姆, 1989.




乌代·S. 雷迪. 对象作为闭包：面向对象语言的抽象语义. 载于 *ACM Lisp 和函数式编程研讨会 (LFP)，犹他州斯诺伯德*, 页 289–297, 犹他州斯诺伯德, 1988 年 7 月.

RELAX. 文档描述与处理语言——XML（RELAX）常规语言描述——第 1 部分：RELAX 核心. 技术报告 DTR 22250-1, ISO/IEC, 2000 年 10 月.

迪迪埃·雷米. ML 的自然扩展中记录和变体的类型检查. 载于 *ACM 编程语言原理研讨会 (POPL)，德克萨斯州奥斯汀*, 页 242–249, 1989 年 1 月. 扩展版本载于 卡尔·A. 冈特和 约翰·C. 米切尔 (编), *面向对象编程的理论方面：类型、语义与语言设计* (MIT 出版社, 1994).

迪迪埃·雷米. *丛林代数：函数式语言中记录对象多态类型化的应用*. 博士论文, 巴黎第七大学, 1990.

迪迪埃·雷米. 带分类等理论的 ML 类型系统扩展. 研究报告 1766, 法国国家信息学与自动化研究院, 法国罗克昂库尔，BP 105，78153 勒谢奈塞德克斯, 1992a.

迪迪埃·雷米. Objective ML. 载于 *ACM Lisp 和函数式编程研讨会 (LFP)*, 页 66–75, 1992b.

迪迪埃·雷米. 记录连接的无代价类型化. 载于 *ACM 编程语言原理研讨会 (POPL)，新墨西哥州阿尔伯克基*, 1992 年 1 月. 另载于 卡尔·A. 冈特和 约翰·C. 米切尔 (编), *面向对象编程的理论方面：类型、语义与语言设计* (MIT 出版社, 1994).

迪迪埃·雷米. 使用 ML-ART 编程对象：带抽象和记录类型的 ML 扩展. 载于 正美·萩谷和 约翰·C. 米切尔 (编), *计算机软件理论方面国际研讨会 (TACS)*, 页 321–346, 日本仙台, 1994 年 4 月. Springer-Verlag.

迪迪埃·雷米. *从记录到对象*. 研究生指导资格论文, 巴黎第七大学, 1998. 除引言章节外为英文；包含 (雷米, 1989) 和 (雷米, 1992b).

迪迪埃·雷米和 杰罗姆·维永. Objective ML：ML 的有效面向对象扩展. *对象系统理论与实践*, 4(1):27–50, 1998. 摘要载于 *ACM 编程语言原理研讨会 (POPL)，法国巴黎*, 1997.

约翰·雷诺兹. 类型结构的三种方法. 载于 *软件开发的数学基础*. Springer-Verlag, 1985. 计算机科学讲义第 185 号.

约翰·C. 雷诺兹. 类型结构理论初探. 载于 *编程研讨会论文集*, 页 408–425, 纽约, 1974. Springer-Verlag LNCS 19.

约翰·C. 雷诺兹. 用户定义类型和过程数据结构作为数据抽象的互补方法. 载于 斯蒂芬·A. ��曼 (编), *1975 年算法语言新方向*, 页 157–168, 法国罗克昂库尔, 1975. IFIP 2.1 工作组（Algol）, INRIA. 转载于 (Gries, 1978, 页 309–317) 和 (Gunter 和 Mitchell, 1994, 页 13–23).

约翰·C. 雷诺兹. 干扰的句法控制. 载于 ACM 编程语言原理研讨会 (POPL)，亚利桑那州图森, 页 39–46, 1978. 转载于 O’Hearn 和 罗伯特·天南特, ALGOL 类语言, 第 1 卷, 页 273–286, Birkhäuser, 1997.

约翰·C. 雷诺兹. 使用范畴论设计隐式转换和泛型算子. 载于 N. D. 琼斯 (编), *语义驱动编译器生成奥胡斯研讨会论文集*, 计算机科学讲义第 94 号. Springer-Verlag, 1980 年 1 月. 另载于 卡尔·A. 冈特和 约翰·C. 米切尔 (编), *面向对象编程的理论方面：类型、语义与语言设计* (MIT 出版社, 1994).

约翰·C. 雷诺兹. 编程技艺. Prentice-Hall International, 伦敦, 1981.

约翰·C. 雷诺兹. 类型、抽象和参数多态. 载于 R. E. A. 梅森 (编), *信息处理 83*, 页 513–523, 阿姆斯特丹, 1983. Elsevier Science Publishers B. V. (North-Holland).

约翰·C. 雷诺兹. 多态并非集合论的. 载于 G. 康恩、D. B. 麦奎因和 G. D. 普洛特金 (编), *数据类型的语义*, 计算机科学讲义第 173 卷, 页 145–156, 柏林, 1984. Springer-Verlag.

约翰·C. 雷诺兹. 编程语言 Forsythe 的初步设计. 技术报告 CMU-CS-88-159, 卡内基梅隆大学, 1988 年 6 月. 转载于 O’Hearn 和 罗伯特·天南特, ALGOL 类语言, 第 1 卷, 页 173–233, Birkhäuser, 1997.

约翰·C. 雷诺兹. 干扰的句法控制，第 2 部分. 报告 CMU-CS-89-130, 卡内基梅隆大学, 1989 年 4 月.

约翰·C. 雷诺兹. 第二部分导论，多态 lambda 演算. 载于 热拉尔·于埃 (编), *函数式编程的逻辑基础*, 页 77–86. Addison-Wesley, 马萨诸塞州雷丁, 1990.

约翰·C. 雷诺兹. 带交叉类型语言的一致性. 载于 T. 伊藤和 A. R. 迈耶 (编), *计算机软件理论方面 (日本仙台)*, 计算机科学讲义第 526 号, 页 675–700. Springer-Verlag, 1991 年 9 月.

约翰·C. 雷诺兹. 归一化与函子范畴. 载于 奥利维尔·丹维和 彼得·迪比耶 (编), *1998 年 APPSEM 基于求值的归一化研讨会初步论文集, NBE ’98*, (瑞典查尔默斯, 1998 年 5 月 8–9 日), BRICS 笔记系列第 NS-98-1 号, 奥胡斯大学计算机科学系, 1998 年 5 月.

约翰·C. 雷诺兹. 编程语言理论. 剑桥大学出版社, 1998b.

约翰·C. 雷诺兹和 戈登·普洛特金. 关于多态类型 lambda 演算中可表达函子. *信息与计算*, 105(1):1–29, 1993. 摘要见 (于埃, 1990).

埃德蒙·罗宾逊和 罗伯特·天南特. 有界量化与记录更新问题. 发送至 Types 电子邮件列表, 1988 年 10 月.

J. 艾伦·罗宾逊. 计算逻辑：统一计算. *机器智能*, 6:63–72, 1971.

伯特兰·罗素. 致弗雷格的信, 1902. 转载（英文）于 J. van 海伊诺尔特 (编), *从弗雷格到哥德尔：1879–1931 年数理逻辑源书*; 哈佛大学出版社, 马萨诸塞州剑桥, 1967; 页 124–125.

贾斯汀·克雷格·沙夫特. CLU 的正式定义. 硕士论文, MIT, 1978 年 1 月. MIT/LCS/TR-193.

罗伯特·威廉·谢伊夫勒. CLU 的指称语义. 硕士论文, MIT, 1978 年 5 月. MIT/LCS/TR-201.

大卫·A. 施密特. *指称语义：语言开发的方法论*. Allyn and Bacon, 1986.

大卫·A. 施密特. *类型化编程语言的结构*. MIT 出版社, 1994.

莫西·申奥芬克尔. 数理逻辑的基石. *数学年刊*, 92:305–316, 1924. 译成英文并重新出版为《数理逻辑的基石》，收录于 (van Heijenoort, 1967, 第 355–366 页).

迈克尔·L. 斯科特. *编程语言语用学*. Morgan Kaufmann, 1999.

保拉·塞维里和 埃里克·波尔. 带定义的纯类型系统. 载于 *计算机科学逻辑基础论文集 (LFCS)*, 页 316–328. Springer-Verlag, 1994. LNCS 第 813 卷.

安德鲁·沙利特. *Dylan 参考手册：新面向对象动态语言的权威指南*. Addison-Wesley, 马萨诸塞州雷丁, 1997.

马克·希尔兹. *动态文档的静态类型*. 博士论文, 俄勒冈研究生院计算机科学系, 2001 年 2 月.

哈罗德·西蒙斯. *推导与计算：认真对待 Curry-Howard 对应关系*. 剑桥理论计算机科学丛书第 51 号. 剑桥大学出版社, 2000.

弗雷德里克·史密斯、大卫·沃克和 格雷格·莫里塞特. 别名类型. 载于 格特·斯莫尔卡 (编), *第九届欧洲编程研讨会*, 计算机科学讲义第 1782 卷, 页 366–381. Springer-Verlag, 2000 年 4 月.

简·史密斯、本特·诺德斯特伦和 肯特·彼得松. *Martin-Löf 类型理论编程导论*. 牛津大学出版社, 1990.

马文·所罗门. 带参数的类型定义. 载于 *ACM 编程语言原理研讨会 (POPL)，亚利桑那州图森*, 页 31–38, 1978 年 1 月 23–25 日.



索马鲁加，乔瓦尼。《构造性类型理论的历史与哲学》，综合文库第290卷。库尔韦尔学术出版社，2000年。

索莫吉，佐尔坦，弗格斯·亨德森，和托马斯·康威。Mercury 执行算法：一种高效的纯声明式逻辑编程语言。逻辑编程杂志，29(1–3):17–64，1996年10月–11月。

索伦森，莫腾·海涅和帕维尔·乌日钦。《库里-霍华德同构讲义》。技术报告 98/14（= TOPPS 笔记 D-368），DIKU，哥本哈根，1998年。

斯塔特曼，理查德。完备性、不变性与 \(\lambda\)-可定义性。符号逻辑杂志，47(1):17–26，1982年。

斯塔特曼，理查德。函数间的相等性，再探。载于《哈维·弗里德曼关于数学基础的研究》，第331–338页。北荷兰出版社，阿姆斯特丹，1985a年。

斯塔特曼，理查德。逻辑关系与类型化 \(\lambda\)-演算。信息与控制，65(2–3):85–97，1985年5月–6月。

斯蒂芬，马丁。偏化高阶子类型。博士论文，埃尔朗根-纽伦堡大学，1998年。

斯通，克里斯托弗·A.和罗伯特·哈珀。带单元种的语言中类型等价性的判定。载于《ACM 编程语言原理研讨会（POPL）论文集》，波士顿，马萨诸塞州，第214–227页，2000年1月19–21日。

斯特雷奇，克里斯托弗。编程语言中的基本概念。讲义，国际计算机编程暑期学校，哥本哈根，1967年8月。转载于《高阶与符号计算》，13(1/2)，第1–49页，2000年。

斯特劳斯特鲁普，比雅尼。《C++ 程序设计语言》。艾迪生-韦斯利长曼出版社，马萨诸塞州雷丁市，第三版，1997年。

斯图德，托马斯。羽量级 Java 的构造性基础。载于 R. 凯勒、P. 施罗德-海斯特和 R. 施特克（编），《计算机科学中的证明理论》。斯普林格出版社，2001年。计算机科学讲义丛书，第2183卷。

住井，英二郎和本杰明·C. 皮尔斯。加密的逻辑关系。载于《计算机安全基础研讨会论文集》，2001年6月。

苏斯曼，杰拉尔德·杰伊和盖伊·L. 斯蒂尔 Jr. Scheme：扩展 lambda 演算的解释器。MIT AI 备忘录 349，麻省理工学院，1975年12月。转载，附前言，于《高阶与符号计算》，11(4)，第405–439页，1998年。

西姆，唐。Java 类型健全性的证明。技术报告 427，剑桥大学计算机实验室，1997年6月。

泰特，威廉·W. 有限类型函数的内涵解释 I。符号逻辑杂志，32(2):198–212，1967年6月。

泰特，威廉·W. 种类理论的可实现性解释。载于 R. 帕里赫（编），《逻辑 Colloquium》，数学讲义丛书第453卷，第240–251页，波士顿，1975年。斯普林格出版社。

塔尔潘，让-皮埃尔和皮埃尔·茹韦洛。类型与效应纪律。载于《IEEE 计算机科学逻辑研讨会论文集》，第162–173页，1992年。

塔迪蒂，大卫，格雷格·莫里塞特，佩里·成，克里斯托弗·斯通，罗伯特·哈珀和彼得·李。TIL：一种面向类型的 ML 优化编译器。载于《ACM SIGPLAN 编程语言设计与实现会议（PLDI）论文集》，费城，宾夕法尼亚州，第181–192页，1996年5月21–24日。

塔斯基，阿尔弗雷德。格理论不动点定理及其应用。太平洋数学杂志，5:285–309，1955年。

特纳特，罗伯特·D. 《编程语言原理》。普伦蒂斯霍尔，1981年。

特尔劳，J. GSTTs 的更深入证明理论分析。手稿，尼梅亨大学，荷兰，1989年。

塔特，萨蒂什·R. 准静态类型（初步报告）。载于《ACM 编程语言原理研讨会（POPL）论文集》，旧金山，加利福尼亚州，第367–381页，1990年。

汤普森，西蒙。《类型理论与函数式编程》。艾迪生-韦斯利，1991年。

汤普森，西蒙。《Haskell：函数式编程的技艺》。艾迪生-韦斯利，1999年。

蒂律恩，耶日。类型推断问题：一项综述。载于 B. 罗万（编），《1990年计算机科学数学基础》，班斯卡比斯特里察，捷克斯洛伐克，计算机科学讲义丛书第452卷，第105–120页。斯普林格出版社，纽约，1990年。

托夫特和比尔凯达。区域推断算法。ACM 编程语言与系统期刊，20，1998年。

托夫特，马兹。多态引用的类型推断。信息与计算，89(1)，1990年11月。

托夫特，马兹和让-皮埃尔·塔尔潘。使用区域栈实现按值调用 lambda 演算。载于《ACM 编程语言原理研讨会（POPL）论文集》，波特兰，俄勒冈州，1994年1月。

托夫特，马兹和让-皮埃尔·塔尔潘。基于区域的内存管理。信息与计算，132(2):109–176，1997年2月1日。

特里福诺夫，瓦列里和斯科特·史密斯。受限类型的子类型化。载于《第三届国际静态分析研讨会论文集》，LNCS 第1145卷，第349–365页。斯普林格出版社，1996年9月。

特纳，大卫·N.，菲利普·瓦德勒和克里斯蒂安·莫辛。从前，有一种类型。载于《ACM 函数式编程语言与计算机体系结构研讨会（FPCA）论文集》，圣地亚哥，加利福尼亚州，1995年。

特纳，雷蒙德。《函数式语言的构造性基础》。麦格劳-希尔，1991年。

乌尔曼，杰弗里·D. 《ML 编程要素》。普伦蒂斯霍尔，ML97 版，1997年。

乌ンガ，大卫和兰德尔·B. 史密斯。Self：简单性的力量。载于《ACM 面向对象编程：系统、语言与应用研讨会（OOPSLA）论文集》，第227–241页，1987年。

美国国防部。《Ada 编程语言参考手册》。GPO 008-000-00354-8，1980年。

范·本特姆，约翰。《行动中的语言：范畴、Lambda 与动态逻辑》。MIT 出版社，1995年。

范·本特姆，约翰·F. A. K. 和爱丽丝·特·默伦（编）。《逻辑与语言手册》。MIT 出版社，1997年。

范·海伊诺特，扬（编）。《从弗雷格到哥德尔》。哈佛大学出版社，马萨诸塞州剑桥市，1967年。

范·维恩加登，阿德里安，B. J. 迈尤，J. E. L. 佩克，C. H. A. 科斯特，M. 辛茨奥夫，C. H. 林赛，L. G. L. T. 梅滕斯，和 R. G. 皮斯克。《算法语言 ALGOL 68 修订报告》。信息学期刊，5(1):3–236，1975年。

武伊永，杰罗姆。《带对象的 ML 语言扩展的设计与实现》。博士论文，巴黎第七大学，2000年10月。

武伊永，杰罗姆。结合子类型化与二元方法：一种带视图的对象演算。载于《ACM 编程语言原理研讨会（POPL）论文集》，伦敦，英国，2001年。

瓦德勒，菲利普。免费定理！载于《函数式编程语言与计算机体系结构》，第347–359页。ACM 出版社，1989年9月。伦敦帝国学院。

瓦德勒，菲利普。线性类型可以改变世界。载于《TC 2 编程概念与方法工作会议（预印本）》，第546–566页，1990年。

瓦德勒，菲利普。线性逻辑有什么用？载于《ACM 部分求值与基于语义的程序操作研讨会论文集》，第255–273页，1991年。

瓦德勒，菲利普。新语言，旧逻辑。Dr. Dobbs 杂志，2000年12月。

瓦德勒，菲利普。吉拉尔-雷诺兹同构。载于小林直和本杰明·皮尔斯（编），《计算机软件理论方面（TACS）》，仙台，日本，计算机科学讲义丛书。斯普林格出版社，2001年。

瓦德勒，菲利普和斯蒂芬·布洛特。如何使临时多态性不那么临时。载于《ACM 编程语言原理研讨会（POPL）论文集》，奥斯汀，德克萨斯州，第60–76页，1989年。

华兹沃思，克里斯托弗·P. lambda 演算的语义与语用。博士论文，牛津大学编程研究组，1971年。

旺德，米切尔。查找类型错误的来源。第13届 ACM SIGACT-SIGPLAN 编程语言原理研讨会（POPL），第38–43页，1986年。

旺德，米切尔。简单对象的完整类型推断。载于《IEEE 计算机科学逻辑研讨会论文集》，伊萨卡，纽约州，1987年6月。

旺德，米切尔。更正：简单对象的完整类型推断。载于《IEEE 计算机科学逻辑研讨会论文集》，1988年。

旺德，米切尔。带实例变量和继承的对象的类型推断。技术报告 NU-CCS-89-2，东北大学计算机科学学院，1989年2月。另载于 Carl A. 甘特和 John C. 米切尔（编），《面向对象编程的理论方面：类型、语义与语言设计》（MIT 出版社，1994年）。

旺德，米切尔。记录连接与多重继承的类型推断。载于《第四届年度 IEEE 计算机科学逻辑研讨会》，第92–97页，太平洋格罗夫，加利福尼亚州，1989年6月。

韦斯，皮埃尔，玛丽-维吉尼亚·阿蓬特，阿兰·拉维尔，米歇尔·莫尼和阿斯卡德·苏亚雷斯。《CAML 参考手册》，2.6 版。技术报告，形式项目，INRIA-ENS，1989年。

韦尔斯，乔·B. 二阶 \(\lambda\)-演算中的类型化与类型检查是等价且不可判定的。载于《第九届年度 IEEE 计算机科学逻辑研讨会（LICS）论文集》，第176–185页，1994年。

怀特海，阿尔弗雷德·诺斯和伯特兰·罗素。《数学原理》。剑桥大学出版社，剑桥，1910年。三卷（1910；1912；1913）。

维克莱恩，菲利普，彼得·李，弗兰克·彭宁和罗温·戴维斯。模态类型作为运行时代码生成的分期规范。ACM 计算机调查，30(3es)，1998年9月。文章 8。

威勒，克里斯托夫。《C# 介绍》。SAMS 出版社，2000年。

温斯克尔，格林。《编程语言形式语义：导论》。MIT 出版社，1993年。

韦尔特，尼克劳斯。编程语言 Pascal。信息学期刊，1(1):35–63，1971年。

赖特，安德鲁·K. 基于效应推断的引用类型化。载于 Bernd 克里格-布吕克纳（编），《ESOP '92，第四届欧洲编程研讨会》，雷恩，法国，计算机科学讲义丛书第582卷，第473–491页。斯普林格出版社，纽约，1992年。

赖特，安德鲁·K. 简单的命令式多态性。Lisp 与符号计算，8(4):343–355，1995年。

赖特，安德鲁·K. 和马蒂亚斯·费莱森。类型健全性的句法方法。信息与计算，115(1):38–94，1994年11月15日。

西，红卫和罗伯特·哈珀。一种依赖类型汇编语言。载于《国际函数式编程会议（ICFP）论文集》，佛罗伦萨，意大利，2001年。

西，红卫和弗兰克·彭宁。通过依赖类型消除数组边界检查。载于《ACM SIGPLAN 编程语言设计与实现会议（PLDI）论文集》，蒙特利尔，加拿大，第249–257页，1998年。




- 西, 洪伟 和 弗兰克·彭宁. 实用编程中的依赖类型. 在 ACM 编程语言原理研讨会 (POPL), 圣安东尼奥, 德克萨斯, ACM SIGPLAN Notices, 第 214–227 页, 1999.

- XML 1998. 可扩展标记语言 (XML™), 1998 年 2 月. XML 1.0, W3C 推荐标准, http://www.w3.org/XML/.

- XS 2000. XML Schema 第 0 部分: 入门, W3C 工作草案. http://www.w3.org/TR/xmlschema-0/, 2000.

- 叶利克, 凯西, 路易吉·塞门扎托, 杰夫·派克, 卡尔顿·宫本, 本·利特利, 阿尔温·克里希纳穆尔蒂, 保罗·希尔芬格, 苏珊·格雷厄姆, 大卫·盖, 菲尔·科莱拉, 和 亚历克斯·艾肯. Titanium: 一种高性能 Java 方言. 并发: 实践与经验, 10(11–13):825–836, 1998 年 9 月. 特刊: Java 用于高性能网络计算.

- 茨文嫩堡, 扬. 带子类型的纯类型系统. 在 J.-Y. 吉拉尔, 编辑, 类型化 Lambda 演算与应用 (TLCA), 第 381–396 页. Springer-Verlag, 1999. 计算机科学讲义, 第 1581 卷.

## Index

- ∈ 类型成员的替代记法, 92
- ⇒ 箭头种类, 441
- Π 大步求值, 42
- Π 依赖函数类型, 463
- ⋮ 推导, 203
- ↓ 发散, 16
- dom(Γ) Γ 的定义域, 101
- ★ "快速检查" 练习, xviii
- ★★ 简单练习, xviii
- ★★★ 中等练习, xviii
- ★★★★ 具有挑战性的练习, xviii
- → 无解答练习, xviii
- ↛ 函数类型, 100
- :: 种成员, 449
- →* 多步求值, 39
- → 一步求值, 36
- ∥ 类型的并行归约, 454
- L 记录标签, 129
- R+ R 的传递闭包, 17
- R* 自反传递闭包, 17
- ▶ 系统示例输出, 25
- \ 集合差, 15
- ↓{} 移位, 79
- σ ∘ γ 替换合成, 318
- < 子类型, 181
- ≡ 终止, 16
- ≡ 类型等价, 447, 453
- : 类型成员, 92
- _ 通配符绑定器, 46, 121
- α-转换, 71
- 缩写, *另见* 派生形式
- 阿贝尔, 409
- 抽象数据类型, 11, 226, 368-372
  - 参数化的, 450-451
  - 部分抽象的, 406
  - 与对象相比, 374-377
- 抽象机器, 32
  - 带存储, 160
- 抽象语法, 25, 53
  - 树, 53
- 抽象
  - 完全, 143
  - 函数式, 52
  - 类型抽象与归属, 123
- 抽象原则, 339
- 抽象, 保护用户定义的, 3, 5, 368-377
- 活动记录, 174
- 临时多态, 340
- ADT, *参见* 抽象数据类型
- Algol-60, 11
- Algol-68, 11
- 算法 W (Damas 和 Milner), 337
- 算法子类型, 209-213, 417-436
- 算法类型, 213-218
- 别名, 155-157
  - 编译器对...的分析, 170
- 引用分配, 154
- 示例实现, 381-387
- α-转换, 71
- 递归子类型的 Amadio-Cardelli 算法, 309-311
- Amber, 311
  - 规则, 311, 312
- AnnoDomini, 9
- 注释
  - 与类型的唯一性, 135, 141
  - 作为数据类型构造子的注释, 355
  - 隐式, 330-331
- 反对称关系, 16
- 类型系统的应用, 8-9
- 算术实现, 23-49
- 算术表达式
  - 带类型的, 91-98
  - 未类型化的, 23-44
- 数组
  - 边界检查, 7
  - 子类型, 198-199
- 箭头类型, 99-100
- 归属, 121-123, 193, 另见 强制转换
  - 与子类型, 193-196
- 类型化汇编语言, 11
- 对引用的赋值, 153, 154
- 运算符结合性, 53
- 原子类型, 参见 基本类型
- Automath, 11
- 自动存储管理, 参见 垃圾回收
- 公理, 27
- 公理语义, 33
- β-归约, 56
- Barendregt 约定, 75
- Barendregt 立方体, 465
- 基本类型, 117-118
  - 与子类型, 200
- 行为等价, 64
- β-归约, 56
- 大步操作语义, 32, 43
- 二元方法, 375-377
- 抽象数据上的二元操作, 375-377
  - 强 vs. 弱, 375
- 二元关系, 15
- 绑定器, 55
- 绑定 (OCaml 绑定的数据类型), 85, 113-115
- 双模拟, 284
- BNF (巴科斯-诺尔范式), 24
- 布尔值, 23-44, 另见 Church 编码
- Bot 类型, 191-193
  - 算法问题, 220
  - 带界量化, 436
  - bot 实现, 220
- 递归类型的自底向上子表达式, 304
- 绑定变量, 55, 69-72
- 界限 meet, 219
- 界量化, 11, 389-409
  - 与交叉类型, 400, 409
  - 存在类型, 406-408, 435-436
  - 高阶, 467-473
  - Join 与 Meet, 432-435
  - 对象编码, 411-416
  - 类型检查算法, 417-436
  - 不可判定性, 427-431
  - 与 Bot 类型, 436
- 界限类型算子, 467, 473
- 边界检查, 参见 数组
- 装箱值, 201
- 装箱 vs. 未装箱参数传递, 341
- C, 6, 45
- C*, 7, 另见 Java
- C++, 6, 226, 另见 Java
- c0, c1, c2, 等等 (Church 数字), 60
- 构造演算, 11, 465
- 调用栈与异常处理, 173-174
- 按名求值, 57
- 按需求值, 57
- 按值求值, 57
- 按值 Y 组合子, 65
- call/cc, 参见 续体
- 候选, 归约性, 150
- 规范形式引理, 96, 105, 190, 405, 458
- 避免变量捕获的替换, 70
- 笛卡尔积类型, 126-127
- 强制转换, 193-196, 247-264, 357, 另见
  - 归属
  - 与抽象, 194
  - 与反射, 196
  - 作为多态的替代, 195-196
  - 实现, 196
- 范畴语法, 9
- 范畴论, 12
- CCS, 34
- Cell, 226, 340
- cell, 参见 引用
- 链, 18
- 通道类型, 200
  - 与子类型, 200
- 章节依赖, xv
- Church 编码
  - 布尔值, 58-59
  - 在 System F 中, 347-353
  - 数字, 60-63
  - 对, 60, 396-400
  - 记录, 396-400
  - 子类型, 396-400
- Church-Rosser 性质, 455
- Church 风格展示, 111
- 类, 227, 231
  - 粒度, 231
- 分类, 类型系统作为形式主义, 2
- Clean, 338
- CLOS, 226, 340
- 闭集, 282
- 闭项, 55
- 闭包, 17
  - 性质, 289
- CLU, 11, 408
- 关系的陪域, 16
- 子类型的强制语义, 200-206, 224
- 连贯性, 204-206
- 共归纳, 281-313
  - 定义, 282-284
- 集合类, 195-196
- 着色局部类型推断, 355
- 组合子, 55
- 组合子逻辑, 76
- 完全归纳, 19
- 完全界量化, 431
- 完备性, 212
- 替换的合成, 318
- 组合性, 2
- 集合的理解式记法, 15
- 计算规则, 35, 72
- 计算效应, 153
- 具体规则, 27
- 具体语法, 53
- 汇合, 参见 Church-Rosser 性质
- 合同规则, 35, 72
- 类型分析的保守性, 2, 92, 99-100
- 一致集, 282
- 约束类型, 337
- 基于约束的类型规则, 321-326
- 建构逻辑, 108
- 建构类型论, 2, 11
- 构造子, 参见 类型算子
- 上下文, 76-78
  - ML 实现, 83-85, 113-115
  - 命名, 77
  - 类型化, 101
- 续体, 178, 377
- 收缩性, 300
- 逆变
  - 类型中的位置, 185
  - 类型算子, 473
- 构造正确性, 464
- 可数集, 15
- μ-类型的子表达式计数, 304-309
- 课程大纲, xvii
- 协变
  - 类型中的位置, 185
  - 类型算子, 473
- 立方体, Barendregt, 465
- Curry-Howard 对应, 2, 108-109, 341, 429
- Curry 风格展示, 111
- 柯里化, 58, 73
  - 类型算子的柯里化, 440
- 剪切消去, 109
- Damas-Milner 多态, 331
- 悬垂引用, 158
- 数据库, 9, 142, 207
- 数据类型, 355, 另见 抽象数据类型
  - 作为类型注释的构造子, 355
  - 参数化的, 444-445
  - 递归的, 277-278
  - 与变体类型相比, 140-142
- de Bruijn
  - 索引, 75-81, 83-88, 381-387
  - 层, 81
  - 发音, 76
  - 项, 76
- 可判定性, 另见 F_omega 的不可判定性, 459-460
  - 内核 F_omega 子类型的可判定性, 423
- 声明式子类型和类型关系, 210
- 递减链, 18
- 定义性, 16
- 类型的定义等价, 441, 447
- 定义
  - 形式化, 441
  - 编程语言的定义, 7
- 委托, 227, 264
- 直示语义, 33
- 章节间的依赖, xv
- 依赖
  - 函数类型, 463
  - 种, 445
  - 类型, 7, 11, 462-466, 473
- 项的深度, 29
- 深度子类型, 183
- 解引用, 154
- 可推导语句, 36
- 推导
  - 求值, 36
  - 归纳, 37
  - 子类型, 183-187
  - 树, 36, 102
  - 类型化, 94
- 派生形式, 51, 53, 119-121
- 语法糖去除, 121
- 一步求值的确定性, 37
- 维度性质, 455, 494
- 钻石分析, 4
- 不交并, 142
- 发散组合子, 65
- 发散, 145
- 文档, 类型作为文档, 5, 121
- 关系的定义域, 16
- 定义域理论, 33
- 向下转型, 参见 强制转换
- Dylan, 226
- 动态类型, 142
- 动态分派, 226
- 动态类型测试, 参见 强制转换
- 动态类型化, 2
- 爱丁堡逻辑框架, 参见 LF
- 效应, 11, 153
- 效率, 类型系统与, 8
- 详细化, 120
- 消去规则, 108
- 封装, 226
- 编码, 参见 对象编码
- 枚举类型, 138
- 环境, 88
  - 类型, 101
- 等递归类型, 280, 281
- 等递归实现, 281-313
- 等递归类型, 275, 281-313
- 等价, 参见 类型等价
- 等价, 行为, 64
- 等价关系, 17
- 擦除, 109-110, 354-358
- 错误, 运行时, 42
- 错误检测, 使用类型进行, 4-5
- 求值, 34-43, 72-73
  - 上下文, 261, 262
  - 的确定性, 37




- 惰性, 57
- ML 实现, 47-49, 87
- 多步, 39
- 归一化（by）, 152
- 无名项, 80-81
- 策略, 35
- 严格与非严格, 57
- 类型导向的部分, 152
- 无类型lambda演算, 55-58
- 与归约（术语）, 34
- 异常, 171-178
  - 处理程序, 171, 174
  - 在 Java 和 ML 中, 174
  - 类型化中的子类型化与多态, 192
- 练习，难度评级, xviii
- 存在对象，参见 对象，存在
- 存在类型, 11, 363-379
  - 与模块, 364
  - 有界, 406-408
- 存在统一项, 320
- 展开, 98, 108
- 显式替换, 76, 88
- 显式类型语言, 101
- ML 类型重构的指数行为, 334
- 类型暴露, 417-418
- 表达式与项（术语）, 24
- 扩展构造演算, 11
- 扩展静态检查, 3
- 可扩展记录，参见 行变量
- 可扩展变体类型, 177
- 简单类型lambda演算的扩展, 117-146
- 外部语言, 53, 120
- F，参见 System F
- F_omega，参见 System F_omega
- F_2^-, 参见 System F_2^-
- F_<:, 参见 System F_<:
- F-有界量化, 393, 408
- F-闭集, 282
- F-一致集, 282
- F_1, F_2, F_3, 等等, 461

- 阶乘, 52
- 失败, 16
- 失败与未定义, 16
- 失败（项，类型）, 462
- 羽量Java, 247-264
- 字段，参见 实例变量；记录
- 终结器, 515
- 查找类型错误, 545
- 有限树类型, 285
- 有限状态生成函数, 294
- 一等公民多态, 340
- 定点, 142-145
  - 组合子, 65
  - 生成函数的定点, 282
  - 定理（Knaster-Tarski）, 283
  - 使用递归类型的定点类型化, 273
- FJ，参见 羽量Java
- 扁平数据结构, 341
- Float 类型, 117
- fold 函数, 63
- fonsub 实现, 467-473
- 轻量形式方法, 1
- Forsythe, 11, 199
- Fortran, 8, 11
- System F 的片段, 358-359
- System F_omega 的片段, 461
- 自由变量, 55, 69
- 新鲜变量, 120
- 完全抽象, 143
- 完全 beta-归约, 56
- 完全 F_omega, 391
- 完全 equirec 实现, 267-280
- 完全 error 实现, 171-178
- 完全 fonsub 实现, 389-409, 467-473
- 完全 fsub 实现, 389-409, 417-436
- 完全 fsubrec 实现, 411-416
- 完全 isorec 实现, 275-278
- 完全 omega 实现, 439-466
- 完全 poly 实现, 339-379
- 完全 recon 实现, 317-338
- 完全 ref 实现, 153-170, 225-245
- 完全 simple 实现, 99-111, 117-146
- 完全 sub 实现, 181-208
- 完全无类型实现, 51-73
- 完全 update 实现, 475-489
- <fun>, 118
- 函数类型, 99-100
- 主要是函数式语言, 153
- 函数, 16
  - 高阶, 58
  - 多参数, 58
  - 作用于类型，参见 类型算子
- Funnel, 409
- FX, 11
- 垃圾回收, 45, 158-165, 514-515
  - 无标签, 341
- 一般递归, 142-145
- 生成函数, 282
- 生成集, 290
- 生成引理，参见 反演引理
- 生成器，作为类, 229
- 泛型, 341
- gif 算法, 292, 295-298
- GJ, 195, 248, 409
- 语法, 24
- 图归约, 57
- 生成函数的最大定点, 283
- 最大下界，参见 连接与交会
- 贪婪类型推断, 355
- hash consing, 222
- Haskell, 6, 45
- 堆, 153
- 隐藏表示类型, 364
- 高阶有界量词, 468
- 高阶函数, 58
- 高阶多态, 449-466
- 类型系统的历史, 10
- 急切函数, 270
- 混合对象模型, 377
- 对象标识, 245

- 恒等函数, 55
- 命令式对象，参见 对象，命令式
- 实现
  - allSome, 381-387
  - arith, 23-49
  - bot, 220
  - equirec, 281-313
  - fonsub, 467-473
  - full equirec, 267-280
  - full error, 171-178
  - full fonsub, 389-409, 417-436
  - full fsubrec, 411-416
  - full isoRec, 275-278
  - full omega, 439-466
  - full poly, 339-379
  - full recon, 317-338
  - full ref, 153-170, 225-245
  - full simple, 99-111, 117-146
  - full sub, 181-208
  - full untyped, 51-73
  - full update, 475-489
  - join 练习, 223
  - joinsub, 218-220
  - pure fsub, 417-436
  - rcdsub, 181-224
  - recon, 317-338
  - recombase, 330
  - simple bool, 113-116
  - tyarith, 91-98
  - untyped, 83-88
- 隐式类型标注, 330-331
- 隐式类型语言, 101
- 非循环多态, 340, 360-361
- 不纯语言特性, 153
- 归纳, 19
  - 字典序, 19
  - 逻辑关系证明技术, 150
  - 数学基础, 282-284
  - 对推导的归纳, 37
  - 对自然数的归纳, 19
  - 对项的归纳, 29-32
- 归纳定义, 23-29
- 推断，参见 类型重构
- 推理规则, 26
- 数学基础, 283
- 无限类型, 284-286
- 继承, 227
  - 被覆盖, 245
- 向和类型的注入, 133
- 推理规则的实例, 36
- 实例变量, 228, 230, 233-234
- instanceof, 341
- 多态函数的实例化, 317-320, 342
- 内涵多态, 340
- 接口, 226
- 接口类型, 479
- 接口（在 Java 中）, 261
- 接口，语法控制, 170
- 中间语言, 161
- 类型化的中间语言, 11
- 内部语言, 53, 120
- 互联网，参见 Web
- 交叉类型, 11, 206-207, 359, 489
  - 与有界量化, 400, 409
  - 与范式, 206
- 引入规则, 108
- 不变式, 33
- 反演引理
  - 子类型化, 188
  - 类型化, 94, 104, 188, 457
- 等递归类型, 275, 280
  - 子类型化, 311-312
- Java, 6, 8-10, 45, 119, 137, 154, 174, 177, 178, 193, 195, 196, 198-199, 226, 232, 247-264, 341, 444
  - Java 中的异常处理, 174
  - 参数多态, 195
  - 反射, 196
- JINI, 9
- join 练习实现, 223
- 连接与交会, 17
  - 计算算法, 218-220
  - 在 System F<: 中, 432-435
- joinsub 实现, 218-220
- 判断, 36
- KEA, 226
- 核心 F<:, 391
- 种类化, 439-447, 459
- 种类
  - 依赖, 445
  - 幂, 445
  - 行, 445
  - 单子, 445
- Knaster-Tarski 定点定理, 283
- lambda演算，参见 lambda演算
- lambda，参见 简单类型lambda演算
- lambda_o，参见 System lambda_o
- lambda_i，参见 简单类型lambda演算
  - 带子类型化
- 标签, 129
- lambda 立方体, 465
- lambda演算, 226, 340
- 类型化的 lambda 演算, 2
- lambda演算, 51, 52
  - 扩展, 63-68
  - 简单类型，参见 简单类型lambda演算
  - 演算
  - 无类型，参见 无类型lambda演算
- lambda项, 53
- 语言定义，已定义, 7
- 语言设计与类型系统, 9-10
- 纯语言特性, 153
- 晚期绑定，参见 对象，开放递归
- 隐式类型系统, 2
- 惰性求值, 57
- 生成函数的最小定点, 283
- 最小上界，参见 连接与交会
- 应用的左结合性, 54
- let 绑定, 124-125
- let 多态, 131-336, 340
  - 指数行为, 334
- de Bruijn 层级, 81
- 词法分析, 53
- 字典序归纳, 19
- 字典序, 19
- LF, 11, 465
- *lfp* 算法, 294
- 轻量形式方法, 1
- 线性逻辑与类型系统, 11, 109
- 链接, 367
- 列表, 146
  - Church 编码, 350-353, 500
  - 使用递归类型定义, 267-270
  - 针对列表的多态函数, 345-347
  - 子类型化, 197
- 局部类型推断, 355
- 位置, 159
- 逻辑
  - 与类型系统, 108
  - 起源, 11
  - 逻辑中的类型系统, 2
- 逻辑框架, 465
- 逻辑关系, 149
- μ，*参见* 最小定点
- 递归类型的 μ 记法, 299-304
- 封送, 252, 341
- Martin-Löf 类型论，*参见* 构造类型理论
- *match* 函数, 131
- 模式匹配, 130-131
- 对象类型上的匹配关系, 480
- 数学的形式化, 11
- 项的含义, 32-34
- 交会，*参见* 连接与交会
- 对（共）归纳定义集的成员检查, 290-298
- Mercury, 338
- 消息, 226
- 元数学, 24
- 元语言, 24
- 元理论, 24
- 元变量, 24
- 命名约定, 565
- 方法, 226, 228
  - 调用, 226
  - 多-，*参见* 多方法
  - 覆盖, 233, 264
- Milner-Mycroft 演算, 338
- 最小类型, 218, 418-420
- 最小类型化
  - 定理, 419
- mini-ML, 337
- ML, 6, 8, 9, 11, 174, 177
  - ML 中的异常处理, 174
  - 历史, 336-338
  - 模块系统, 379
  - 参数数据类型, 445
  - 多态, 331-336
- ML 实现
  - 求值, 87
  - 简单类型lambda演算, 113-116
  - 子类型化, 221-224
  - System F, 381-387
  - 无类型算术表达式, 45-49
  - 无类型lambda演算, 83-88
- ML 风格多态, 340
- 模态逻辑, 109
- 模型检查, 1, 284
- Modula-3, 7
- 模块化, 3
- 模块系统, 364, 379, 465
- 单子, 153
- 运行时监控, 1
- 单调函数, 282
- 单态类型, 359
- 最一般统一元, 327
- 主要是函数式语言, 153
- 多参数函数, 58
- 多方法, 226, 340
- 多重继承, 489
- 对象类型的多重表示, 226
- 多步求值, 39
- 互递归函数, 144
  - 类型, 253


- v，参见最大正则点

- 无名形式，参见 de Bruijn 索引

- 命名上下文，77

- 元变量和规则的命名约定，565-566

- 缩小引理，401, 425

- 国家科学基金会，xx

- 自然演绎，26

- 自然语义学，32, 34, 43

- 自然数归纳，19

- 嵌套归纳，19

- NextGen，196

- 名义类型系统，251-254, 312

- 规范式，38
  - 与交叉类型，206
  - 唯一性，39

- 正则序，56

- 归一化，149-152
  - 基于求值，152
  - 强归一化，152

- 归一化定理，39, 152, 353

- 数值，40

- NatPRL，11

- 对象演算，11, 51, 184, 248, 251

- 对象语言，24

- Objective Caml，参见 OCaml，xvii

- 对象，228, 368
  - 作为递归记录，272
  - 有界量化与，411-416
  - 编码与原始对象，202-263
  - 存在对象，372-377, 475-489
  - 混合对象模型，377
  - 标识，245
  - 命令式对象，157, 225-245, 411-416
  - 接口类型，479
  - Java 风格，247-264
  - 对象类型上的匹配关系，480
  - 面向对象编程，定义，225-227
  - 开放递归，227, 235-244
  - 纯函数式，372-377, 475-489
  - 与抽象数据类型，374-377

- OCaml，xvii, 7, 45, 208, 231, 489

- OCaml 实现，参见 MI 实现

- 出现检查，327, 338

- omega，65

- 开放递归，参见 对象，开放递归

- 操作语义，32，另见 求值
  - 大步，43
  - 小步，42

- 运算符结合性，53

- 运算符优先级，53

- 选项类型，137-138

- 序，良基，18

- 有序集，基本定义，16-18

- 普通归纳，19

- 覆盖，340
  - 有限的，206

- 方法定义的覆盖，233

- P(S) S 的幂集，15

- 包，存在，364

- 对，126-127
  - Church 编码，参见 Church 编码，对

- 并行归约，454

- 参数化的
  - 缩写，439
  - 数据类型，142, 444
  - 多态，319, 340

- 参数化性，359-360

- 括号与抽象语法，25, 52

- 语法分析，53

- 部分求值，109

- 部分函数，16

- 偏序，17

- 部分抽象类型，406

- Pascal，11

- 模式匹配，130-131

- PCF，143

- Pebble，465

- Penn 翻译，204

- Perl，6

- 排列，18

- 排列引理，106

- 记录子类型的排列规则，184

- 性能问题，201-202

- π-演算，51

- Pitt，200, 356, 409

- Pizza，195

- 指针，154，参见 引用
  - 算术，159

- 类型运算符的逐点子类型，468

- 极性，473

- Poly|，195

- 多态的
  - 列表的函数，345-347
  - 恒等函数，342
  - 递归，338
  - 更新，482-485

- 多态，331
  - 临时的，340
  - 数据抽象，368-377
  - 存在的，参见 存在类型
  - 存在类型，363-379
  - ML 风格的指数行为，334
  - F-有界，393, 408
  - 高阶，449-466
  - 非循环定义性与循环定义性，360-361
  - 内蕴的，340
  - ML 风格，331-336
  - 参数化的，339-361
  - 参数化性，359-360
  - 循环定义性的，360
  - 前缀的，359
  - 2 阶，359
  - 与引用的安全性问题，335-336
  - 分层的，360
  - 子类型，参见 子类型
  - 通用的，参见 通用类型
  - 多态的种类，340-341

- 多态类型，359

- 可移植性，类型与，7

- 正子类型，489

- Postscript，6

- 幂类型，445, 472

- 运算符优先级，53

- Church 数字的前驱，62

- 谓词，15

- 循环定义性多态，360-361

- 前缀多态，359

- 预序，17

- 关系对谓词的保持，16

- 类型归约下形状的保持，456

- 求值过程中的类型保持，95-98, 107, 168, 173, 189, 261, 353, 404, 457

- 类型替换下的类型保持，318

- 主的
  - 类型，317, 329-330
  - 类型定理，329
  - 类型推导，337
  - 主统一元，327

- 主解，329

- 安全替换原则，182

- 积类型，126-127

- 编程语言
  - Abel，409
  - Algol-60，11
  - Algol-68，11
  - Amber，311
  - C，6, 45
  - C#，7
  - C++，6, 226
  - Cecil，226, 340
  - Clean，338
  - CLOS，226, 340
  - CLU，11, 408
  - Dylan，226
  - Featherweight Java，247-264
  - Forsythe，11, 199
  - Fortran，8, 11
  - Funnel，409
  - FX，11
  - GJ，195, 248, 409
  - Haskell，6, 45
  - Java，6, 8-10, 45, 119, 137, 154, 174, 177, 178, 193, 195, 196, 198-199, 226, 232, 247-264, 341, 444
  - KEA，226
  - Mercury，338
  - ML，6, 8, 9, 11, 174, 177，另见 OCaml, Standard ML
  - Modula-3，7
  - NextGen，196
  - Objective Caml，参见 OCaml
  - OCaml，xvii, 7, 208, 231, 489
  - Pascal，11
  - Pebble，465
  - Perl，6
  - Pict，200, 356, 409
  - Pizza，195
  - Poly!，195
  - Postscript，6
  - Quest，11, 409
  - Scheme，2, 6, 8, 45
  - Simula，11, 207
  - Smalltalk，226
  - Standard ML，xvii, 7, 45
  - Titanium，8
  - XML，9, 207, 313

- 进展定理，38, 95-98, 105, 169, 173, 190, 262, 353, 405, 458

- 投影（来自对、元组、记录），126-131

- 提升，418

- 证明，定义，20

- 携带证明的代码，9

- 证明论，2

- 适当类型，442

- 命题即类型，109

- 纯 \(\lambda_-\), 102

- 纯 lambda 演算，51

- 纯语言特性，153

- 纯类型系统，xiv, 2, 444, 466

- purefsub 实现，417-436

- 限定类型，338

- 量化，参见 多态

- Quest，11, 409

- 分层类型论，2

- 关系的值域，16

- 2 阶多态，359

- 原始类型，248

- rcdsub 实现，181-224

- 可达，294

- recon 实现，317-338

- reconbase 实现，330

- 重构，参见 类型重构

- 记录种类，445

- 记录，129-131
  - Cardelli-Mitchell 演算，207
  - Church 编码，396-400
  - 连接，207
  - 行变量，208, 337

- 递归，65-66, 142-145
  - 不动点组合子，65
  - 多态的，338

- 递归类型，253, 267-280
  - Amadio-Cardelli 算法，309-311
  - 与子类型，279
  - 等递归 vs. 同构递归，275
  - 历史，279-280
  - 在 ML 中，277-278
  - 在名义系统中，253
  - 元理论，281-313
  - \(\mu\) 记号，299-304
  - 子类型，281-290, 298-313
  - 类型重构，313, 338

- 来自递归类型的递归值，273

- 可归约式，36

- 归约函数，63

- 归约性候选项，150

- 归约 vs. 求值（术语），34

- 引用，153-170
  - 分配，154
  - 与子类型，199-200
  - 赋值，154
  - 解引用，154
  - 子类型，198
  - 类型安全性问题，158
  - 与多态的类型安全性问题，335-336

- 细化类型，207

- 反射，196, 252
  - 与类型转换，196

- 自反闭包，17

- 自反关系，16

- 子类型的自反性，182

- 区域推断，8

- 正则树，298-299

- 关系，15
  - 逻辑的，参见 逻辑关系

- removename，78

- 表示独立性，371

- 由 Church 数字表示的数字，67

- 表示类型（对象的），230

- restorenames，78

- 行种类，445

- 行变量，11, 208, 337, 489

- 规则
  - 计算，35, 72
  - 合取，35, 72
  - 命名约定，565
  - 模式，27

- 规则，推理，27

- 规则模式，27

- 规则
  - B-IFALSE, 43
  - B-IFTRUE, 43
  - B-ISEROSUCC, 43
  - B-ISZEROZERO, 43
  - B-PREDSUCC, 43
  - B-PREDZERO, 43
  - B-SUCC, 43
  - B-VALUE, 43
  - CT-Abs, 322, 542
  - CT-AbsInf, 330
  - CT-App, 322, 542
  - CT-False, 322
  - CT-Fix, 543
  - CT-If, 322
  - CT-IsZero, 322
  - CT-LetPoly, 332
  - CT-Pred, 322
  - CT-Proj, 545
  - CT-Succ, 322
  - CT-True, 322
  - CT-Var, 322, 542
  - CT-Zero, 322
  - E-Abs, 502
  - E-App1, 72, 103, 160, 166, 186, 343, 392, 446, 450, 470, 502, 503
  - E-App2, 72, 103, 160, 166, 186, 343, 392, 446, 450, 470, 502
  - E-AppAbs, 72, 81, 103, 160, 166, 186, 342, 343, 392, 446, 450, 470, 502, 503
  - E-AppErr1, 172
  - E-AppErr2, 172
  - E-AppRaise1, 175
  - E-AppRaise2, 175
  - E-Ascribe, 122, 194
  - E-Ascribe1, 122
  - E-AscribeEager, 123
  - E-Assign, 161, 166
  - E-Assign1, 161, 166
  - E-Assign2, 161, 166
  - E-Case, 132, 136
  - E-CaseInr, 132, 135
  - E-CaseVariant, 136
  - E-Cast, 258
  - E-CastNew, 258
  - E-Cons1, 147
  - E-Cons2, 147
  - E-Deref, 161, 166
  - E-DerefLoc, 161, 166
  - E-Downcast, 195
  - E-Field, 258
  - E-Fix, 144
  - E-FixBeta, 144
  - E-Fld, 276
  - E-Funny1, 40
  - E-Funny2, 40
  - E-GC, 514
  - E-Head, 147





- E-HEADCONS, 147
- E-IF, 34
- E-IF-WRONG, 42
- E-IFALSE, 34
- E-IFTRUE, 34
- E-INL, 132, 135
- E-INR, 132, 135
- E-NVK-ARG, 258
- E-NVK-RECV, 258
- E-NVKNEW, 258
- E-SNIL, 147
- E-SNILCONS, 147
- E-SNILNIL, 147
- E-ISZERO, 41
- E-ISZERO-WRONG, 42
- E-ISZEROSUCC, 41
- E-ISZEROZERO, 41
- E-LET, 124, 131, 335
- E-LETV, 124, 131, 332
- E-NEW-ARG, 258
- E-PACK, 366, 452
- E-PAIR1, 126
- E-PAIR2, 126
- E-PAIRBETA1, 126
- E-PAIRBETA2, 126
- E-PRED, 41
- E-PRED-WRONG, 42
- E-PREDSUCC, 41, 48
- E-PREDZERO, 41
- E-PROJ, 128, 129, 187
- E-PROJ1, 126
- E-PROJ2, 126
- E-PROJNEW, 258
- E-PROJRCD, 129, 187, 201, 484
- E-PROJTUPLE, 128
- E-RAISE, 175
- E-RAISERAISE, 175
- E-RCD, 129, 187, 484
- E-REF, 162, 166
- E-REFV, 162, 166
- E-SEQ, 120
- E-SEQNEXT, 120
- E-SUCC, 41
- E-SUCC-WRONG, 42
- E-TAIL, 147
- E-TAILCONS, 147
- E-TAPP, 343, 392, 450, 470
- E-TAPPTABS, 342, 343, 385, 392, 450, 470
- E-TRY, 174, 175
- E-TRYERROR, 174
- E-TRYRAISE, 175
- E-TRYV, 174, 175
- E-TUPLE, 128
- E-TYPEOFST1, 195
- E-TYPEOFTEST2, 195
- E-UNFLD, 276
- E-UNFLDFLD, 276
- E-UNPACK, 366
- E-UNPACKPACK, 366, 367, 452
- E-UPDATEV, 484
- E-VARIANT, 136
- E-WILDCARD, 507
- K-ABS, 446, 450, 470
- K-ALL, 450, 470
- K-APP, 446, 450, 470
- K-ARROW, 446, 450, 470
- K-SOME, 452
- K-TOP, 470
- K-TVAR, 446, 450, 470
- M-RCD, 131
- M-VAR, 131
- P-RCD, 509
- P-RCD', 509
- P-VAR, 509
- Q-ABS, 446, 451, 471
- Q-ALL, 451, 471
- Q-APP, 446, 451, 471
- Q-APPS, 441, 446, 451, 471
- Q-ARROW, 446, 451, 471
- Q-REF, 446, 451, 471
- Q-SOME, 452
- Q-SYM, 446, 451, 471
- Q-TRANS, 446, 451, 471
- QR-ABS, 454
- QR-ALL, 454
- QR-APP, 454
- QR-APPS, 454
- QR-Arrow, 454
- QR-Refl, 454
- S-Abs, 468, 471
- S-All, 392, 394, 395, 427, 471
- S-Amber, 311
- S-App, 468, 471
- S-Array, 198
- S-ArrayJava, 198
- S-Arrow, 184, 186, 211, 392, 471
- S-Assumption, 311
- S-Bot, 192
- S-Eq, 468, 471
- S-Inter1, 206
- S-Inter2, 206
- S-Inter3, 206
- S-Inter4, 206
- S-List, 197
- S-ProdDepth, 187
- S-ProdWidth, 187
- S-Rcd, 211
- S-RcdDepth, 183, 187, 484
- S-RcdPerm, 184, 187
- S-RcdVariance, 484
- S-RcdWidth, 183, 187, 484
- S-Ref, 198
- S-RefL, 182, 211, 392
- S-RefSink, 199
- S-RefSource, 199
- S-Sink, 199
- S-Some, 406, 476, 556
- S-Source, 199
- S-Top, 185, 186, 211, 392, 471
- S-Trans, 183, 186, 209, 211, 392, 471
- S-TVar, 392, 394, 471
- S-VariantDepth, 197
- S-VariantPerm, 197
- S-VariantWidth, 197
- SA-All, 422, 424
- SA-Arrow, 212, 422, 424
- SA-Bot, 220
- SA-Rcd, 212
- SA-Refl-TVar, 422, 424
- SA-Top, 212, 422, 424
- SA-Trans-TVAR, 422, 424
- T-Abs, 101, 103, 167, 186, 343, 392, 447, 451, 471
- T-App, 102, 103, 167, 181, 186, 343, 392, 447, 451, 471
- T-Ascribe, 122, 194
- T-Assign, 159, 165, 167, 199
- T-Case, 132, 136
- T-Cast, 530
- T-Cons, 147
- T-DCast, 259
- T-DefErf, 159, 165, 167, 199
- T-Downcast, 194
- T-Eq, 441, 447, 451
- T-Error, 172
- T-Exn, 175
- T-False, 93
- T-Field, 259
- T-Fix, 144
- T-Fld, 276
- T-Head, 147
- T-If, 93, 102, 218
- T-Inl, 132, 135
- T-Inr, 132, 135
- T-Invk, 259
- T-IsNil, 147
- T-IsZero, 93
- T-Let, 124, 332, 509
- T-LetPoly, 332, 333
- T-Loc, 164, 167
- T-New, 259
- T-Nil, 147
- T-Pack, 365, 366, 406, 452
- T-Pair, 126
- T-Pred, 93
- T-Proj, 128, 129, 187, 484
- T-Proj1, 126
- T-Proj2, 126
- T-Rcd, 129, 187, 484
- T-Ref, 159, 165, 167
- T-Scast, 259
- T-Seq, 120
- T-Sub, 182, 186, 209, 392, 471
- T-Succ, 93
- T-TABS, 342, 343, 392, 395, 451, 471
- T-TAIL, 147
- T-TAP, 342, 343, 392, 395, 451, 471
- T-TRUE, 93
- T-TRY, 174, 175
- T-TUPLE, 128
- T-TYPETEST, 195
- T-UCAST, 259
- T-UNFLD, 276
- T-UNIT, 119, 167
- T-UNPACK, 366, 406, 435, 452
- T-UPDATE, 484
- T-VAR, 101, 103, 167, 186, 259, 343, 392, 447, 451, 471
- T-VARIANT, 136, 197
- T-WILDCARD, 507
- T-ZERO, 93
- TA-ABS, 217, 419
- TA-APP, 217, 419
- TA-APPBOT, 220
- TA-IE, 220, 526
- TA-PROJ, 217
- TA-PROJBOT, 220
- TA-RCD, 217
- TA-TABS, 419
- TA-TAPP, 419
- TA-UNPACK, 436
- TA-VAR, 217, 419
- XA-OTHER, 418
- XA-PROMOTE, 418
- 运行时代码生成, 109
- 运行时错误, 42
- 捕获 vs. 未捕获, 7
- 运行时监控, 1
- 安全性, 3, 6-8, 95-98
  - 引用的问题, 158
  - 引用与多态的问题, 335-336
- 代换对约束集的满足, 321
- 饱和集, 150
- Scheme, 2, 6, 8, 45
- 单元, 368
- 作用域, 55
- 类型变量的作用域, 393-394
- 二阶λ演算, 341, 461
- 安全性，类型系统与, 9
- self, 227, 234-244, 486-488
- 语义学
  - 替代风格, 32-34
  - 公理化, 33
  - 表示式, 33
  - 操作式, 32
- 半一元化, 338
- 半结构化数据库, 207
- 序列，基本记法, 18
- 排序记法, 119-121
  - 与引用, 155
- 集合，基本运算, 15
- 共享, 445, 465
- 移位（无名项）, 78-80
  - ML 实现, 85-87
- 副作用, 153
- 简单类型论, 2
- 简单类型, 100
- simplebool 实现, 113-116
- 简单类型λ演算, 2, 11, 99-111
  - 扩展, 117-146
  - ML 实现, 113-116
  - 纯, 102
  - 带类型算子, 445
- Simula, 11, 207
- 单字段变体, 138-140
- 单子类, 441, 445, 465
- 项的大小, 29
- 小步操作语义, 32, 42
- Smalltalk, 226
- 可靠性，参见 安全性
- 可靠性与完备性, 212
  - 算法子类型化的, 423
  - 约束类型化的, 325
- Source 和 Stk 构造子, 199
- 伪子化, 253
- Standard ML, xvii, 7, 45
- 语句, 36
- 静态距离, 76
- 静态 vs. 动态类型化, 2
- 存储, 153
- 存储类型化, 162-165
- 分层多态, 360
- 流, 270-271
- 严格 vs. 非严格求值, 57
- String 类型, 117
- 强二元运算, 376
- 强归一化, 152, 353
- 结构化操作语义, 32, 34
- 结构展开, 489
- 结构化 vs. 名义类型系统, 251-254
- 卡住项, 41
- 愚蠢的强制转换, 259-260
- 子类, 227, 232
- μ-类型的子表达式, 304-309
- 主体扩展, 98, 108
- 主体归约，参见 保存性
- 下标约定, 566
- 子类型化的子集语义, 182, 201-202
- 代换, 69-72, 75-81, 83-88
  - 避免变量捕获, 70
  - ML 实现, 85-87
  - 类型代换, 317
- 代换引理, 106, 168, 189, 453
- 类型上的代换, 342
  - ML 实现, 382
- 子化, 181-182
  - 子化的推迟, 214
- Church 数字的减法, 62
- 子类型多态，参见 子类型化
- 子类型化, 181-224，另参见 界定量化
  - Top 和 Bot 类型, 191-193
  - 算法, 209-213, 417-436
  - 算法式，在名义系统中, 253
  - 与归属, 193-196
  - 与基础类型, 200
  - 与通道类型, 200
  - 与对象, 227
  - 与引用, 199-200
  - 与类型重构, 338, 355
  - 与变体类型, 196-197
  - 数组, 198-199
  - 强制语义, 200-206
  - 深度, 183
  - 高阶, 11, 467-473
  - 交叉类型, 206-207
  - 同构递归类型, 311-312
  - System F<: 中的连接与交汇, 432-435
  - 列表, 197
  - ML 实现, 221-224
  - 对象, 229-230
  - 正, 489
  - 幂类型, 472
  - 记录置换, 184
  - 递归类型, 279, 281-290, 298-313
  - 引用, 198
  - 自反性, 182
  - 子集语义, 182, 201-202
  - 子类型关系, 182-187
  - 传递性, 183
  - 类型算子, 467-473
  - System F<: 的不可判定性, 427-431
  - 并类型, 206-207
  - 与其他多态形式的对比, 341
  - 宽度, 183
- 和类型, 132-135
- super, 234
- 超类型, 182
- 支持, 290
- 表面语法, 53
- 课程大纲, xvii
- 对称关系, 16
- 语法干扰控制, 170
- 语法糖, 121
- stax, 26-29, 52-55, 69
  - ML 实现, 46-47, 383-385
- 语法导向性, 209
- System F, 11, 339-361
  - 片段, 358-359
  - 历史, 341
  - ML 实现, 381-387
- System F_omega, 449-466
  - 与高阶逻辑, 109
  - 片段, 461
- System F_2, 467-473
- System F_omega, 389-409
  - 内核与全变体, 391
- System lambda_omega, 445-447
- T，参见 项
- 标记，类型-, 2
- 无标记垃圾回收, 341
- 原子值的带标记表示, 201
- 标记
  - 通过标记创建新类型, 133
- 尾递归, 296
- TAL, 11
- Tarski-Knaster 定点定理, 283
- 终止度量, 39
- 术语，归约 vs. 求值, 34
- 项, 24, 26
  - 与表达式 (术语), 24
  - 闭项, 55
  - 深度, 29
  - 归纳, 29-32
  - (无名形式) 的归纳定义, 77
  - ML 实现, 46, 83-85
  - 无名形式，参见 de Bruijn 索引
  - 大小, 29
  - 卡住, 41
- 定理证明，类型在, 9, 464
- this，参见 self
- thunk, 239
- TinkerType, xx
- Titanium, 8
- Top 类型, 185, 191-193
- 递归类型的自顶向下子表达式, 304
- Top[K], 468
- 全函数, 16
- 全序, 17
- 传递闭包, 17, 289
- 传递关系, 16
- 传递性与树归纳, 288-290
- 子类型化的传递性, 183
- 半透明类型, 11
- 捕获 vs. 未捕获错误, 7
- 树, 538
  - 抽象语法, 25
  - 推导, 36
  - 正规, 298-299
  - 类型, 285
- treeof, 300
- 元组, 126-129
- 二计数机, 430
- tyarith 实现, 91-98
- 类型化性, 93, 109-110, 354-357
- 类型抽象, 342
- 类型标注, 3, 10, 111
- 类型应用, 342
- 类型类, 337, 338
- 类型构造子，参见 类型算子
- 类型析构子, 489
- 类型环境, 101
- 类型等价, 447, 453-456
- 类型擦除, 110, 354
- 类型错误, 3
  - 查找, 545
- 类型暴露, 417-418
- 类型推断，参见 类型重构
- 类型名, 251
- 类型算子, 100, 439-447
  - 有界, 473
  - 协变和逆变, 473
  - 定义等价, 441
  - 在名义系统中, 254
  - 对其的量化, 449-466
  - 子类型化, 467-473
- 类型重构, 317-338, 354-357
  - 着色局部类型推断, 355
  - 贪心, 355
  - 历史, 336-338
  - 局部类型推断, 355
  - 递归类型, 313, 338
  - 子类型化, 338, 355
- 类型安全，参见 安全性





- 类型方案, 359
- 类型替换, 317
- ML 实现, 382
- 类型系统
  - 和效率, 8
  - 和可移植性, 7
  - 和安全性, 9
  - 和定理证明器, 9, 464
  - 应用, 8-9
  - 作为形式化方法, 1
  - 范畴论与, 12
  - 定义, 1-4
  - 历史, 10
  - 在数学和逻辑中, 2
  - 语言设计与, 9-10
  - 在计算机科学中的作用, 1-4
- 类型标签, 2, 196, 252
- 类型理论，参见类型系统
  - 构造性, 2
- 类型变量, 319-320
- 类型赋值系统, 101
- 类型导向的部分求值, 152
- 类型擦除语义, 357
- 类型传递语义, 357
- typecase, 341
- 类型算术表达式, 91-98
- 类型汇编语言, 11
- 类型中间语言, 11
- 类型λ演算, 2
- 类型, 92
- 类型上下文, 101
- 类型推导, 94
  - 去语法糖, 125
  - 在其上定义的语义, 111, 200-206
- 类型关系, 92-95, 100-103
  - 算法, 213-218
  - ML 实现, 113-116
  - 属性, 104-108
- 不可判定性
  - System F 全类型重构的不可判定性, 354
  - System F 部分类型重构的不可判定性, 354
  - System F<: 子类型化的不可判定性, 427-431
- 未定义性 vs. 失败, 16
- 统一, 321, 326-329
- 联合类型, 142, 206-207
  - 不相交的, 142
- 范式的唯一性, 39
- 类型的唯一性, 94, 104, 511
  - 和标注, 135, 141
  - 和和类型, 134-135
- 单元类型, 118-119
- 单元值, 118-119
- 单元 (在 Scheme 中), 368
- 通用域, 273
- 全集, 282
- 通用类型, 339-361
- 不安全声明, 7
- 未类型化实现, 83-88
- 未类型化算术表达式, 23-44
- 未类型化λ演算, 11, 51-73
  - 使用递归类型的表示, 273-275
- 向上转型，参见类型转换
- 多态更新, 482-485
- 值, 34, 57
  - 数值, 40
- 值限制, 336, 358
- 变量捕获, 70
- 变量
  - 绑定的, 55, 69-72
  - 自由的, 55
- 变体类型, 132-142
  - 和子类型化, 196-197
  - 可扩展的, 177
  - 单字段的, 138-140
  - 与数据类型的对比, 140-142
- 弱二元运算, 375
- 弱头规约, 460
- 弱指针, 515
- 弱类型变量, 336
- 弱化引理, 106
- Web 资源, xx
- 格式良好的上下文, 459
- 良基的
  - 序, 18
  - 集, 18
- 类型正确的项, 93
- 宽度子类型化, 183
- 通配符绑定, 119-121
- 见证类型, 364
- 错误, 42, 73
- XML, 9, 207, 313
- Y 组合子, 65
- 千年虫问题, 9
- Z 组合子, 65

