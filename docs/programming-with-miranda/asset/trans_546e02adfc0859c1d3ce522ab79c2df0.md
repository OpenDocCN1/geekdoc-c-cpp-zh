

## 参考书目

### 注释参考书目

### Miranda

Turner D. *Miranda：一种具有多态类型的非严格函数式语言*

Turner D. *Miranda 概览*

这些是描述 Miranda 系统的首批论文，由其创建者编写。

Research Software Limited, *Miranda 在线参考手册* 在线文档，随所有 Miranda 实现提供；其中还包含附加功能和内置库函数的详细信息。

Holyer I. *使用 Miranda 进行函数式编程* 介绍了 Miranda 的概览以及一些理论和实现问题。

Bird R. & Wadler P. *函数式编程导论* 这本书使用与 Miranda 类似的记法。其重点在于数学示例和函数的代数操作。它适合从面向数学的初学者到更高级程序员的各种能力水平。

### 函数式编程的历史与未来

Backus J. *编程能否摆脱冯·诺依曼风格* 一篇开创性的论文，讨论了将编程语言建立在 Turing 计算模型之上的问题；随后概述了一种称为 FP 的函数式语言。

Landin P. *接下来的 700 种编程语言* 除了标题出色之外，这篇论文还因强调语言的书面表示与其含义之间的关系而重要。所提出的语言 ISWIM（*如果你看到你的意思*）处理表达式而非过程式语句。因此，它很可能与 LISP 一同孕育了现代函数式编程语言。

Hudak P. *函数式编程语言的构思、演进与应用*。这本优秀的参考书名副其实！

### 函数式编程概论

Burge W. *递归编程技术*。可能是第一本讨论函数式编程风格的书籍，至今仍然相关。它还包含几个非常有用的解析和排序算法，展示了函数式编程风格。

Darlington J., Henderson P. & Turner D. *函数式编程及其应用*。包含从理论背景到实际应用的多篇有趣文章。

Eisenbach S.（编）《函数式编程、语言、工具与架构》。一本介绍性文章集，涵盖其他函数式编程语言（HOPE 和 FP）、实践、理论和实现。第 4 章特别值得关注，因为它表明函数式编程风格可以与过程式语言一起很好地使用。

Field A. & Harrison P. *函数式编程*。一本中级到高级的书籍，使用 Hope 作为基础函数式语言。它采用现代方法，涵盖了从函数式编程入门到实现技术的广泛内容。

Glaser H., Hankin C. & Till D. *函数式编程原理*。该领域最早的通用教科书之一；它还对 lambda 演算及一些相关主题作了温和的介绍。第一章给出了一个与语言无关的函数程序开发示例。

Henson M. *函数式语言要素*。一本通用教材，涉及程序转换。

MacLennan B. *函数式编程理论与实践*。本书通过使用数学记法而非特定函数式编程语言来介绍函数式语言的实践与理论。讨论了性能和实现问题。

Myers C., Clack C. & Poon E. *使用 Standard ML 进行编程*。Standard ML 是一种严格的函数式编程语言，与 Miranda 的惰性求值形成对比。本书作为本教材的配套卷，对任何希望学习严格函数式编程风格的人都应该有用。

Reade C. *函数式编程要素*。一本相对高级的教科书，使用类似于 SML 的语言。其目的是全面介绍函数式编程；第 4 章和第 6 章给出了一些函数式软件的扩展示例。本书还介绍了更多理论问题，包括：指称语义、类型系统、lambda 演算和组合子以及实现考虑的讨论。

### 函数式语言的实现

Diller A. 《编译函数式语言》一本高级书籍，概述了函数式语言编译器中使用的广泛技术。使用 LispKit LISP 作为基础语言。

Henderson P. 《函数式编程：应用与实现》最早涉及函数式编程的书籍之一。它包含一些基于纯函数式 LISP 子集（称为 LispKit）的高阶函数编程示例。本书讨论了如何将 LispKit 与 LISP 隔离。由于 LISP 在人工智能领域仍被广泛使用，因此在 LISP 中使用良好的函数式编程风格是值得鼓励的。

Peyton Jones S. 《函数式编程语言的实现》除了涉及函数式编程语言的实现之外，本书还概述了 lambda 演算以及理解实现所需的其他一些理论问题。

Peyton Jones S. & Lester D. 《实现函数式语言》一本非常好的实用书籍，展示了使用 Miranda 作为目标语言的不同实现方法。

### 函数式编程与形式化方法

Barendregt H. 《Lambda 演算：其语法与语义》

Michaelson G. 《通过 Lambda 演算进行函数式编程》

Revesz G. 《Lambda 演算、组合子与函数式编程》Lambda 演算是一种小而重要的数学语言，是理解函数式编程语言及编程语言理论中许多理论问题的基础。这些书中的第一本是 Lambda 演算的标准参考书；它更多是出于数学兴趣，而非计算机科学家必读。第二本是温和的指南，而第三本则采用更严谨的方法，导出函数式编程实现的技术。

Thompson S. 《类型理论与函数式编程》构造性类型理论是一个涵盖逻辑和函数式编程的形式系统。它可以作为一种独立的编程语言，作为开发函数式程序和推理其正确性的工具。

## 参考文献

Aho A., Hopcroft J. & Ullman J. (1974), 《计算机算法的设计与分析》, Addison-Wesley.

Backus J. (1978), 《编程能否摆脱冯·诺依曼风格?》, ACM 通讯, 第 21 卷第 8 期, 第 613-641 页.

Barendregt H. (1984), 《Lambda 演算：其语法与语义》, North Holland.

Bird R. & Wadler P. (1988), 《函数式编程导论》, Prentice Hall.

Brooks F. (1975), 《人月神话》, Addison-Wesley.

Burge W. (1975), 《递归编程技术》, Addison-Wesley.

Darlington J., Henderson P. & Turner D. (1982), 《函数式编程及其应用》, Cambridge University Press.

Diller A. (1988), 《编译函数式语言》, Wiley.

Eisenbach S.（编）, (1987) 《函数式编程、语言、工具与架构》, Ellis-Horwood.

Field A. & Harrison P. (1988), 《函数式编程》, Addison-Wesley.

Glaser H., Hankin C. & Till D. (1984), 《函数式编程原理》, Prentice Hall.

Gordon M. (1979), 《编程语言的指称描述》, Springer.

Henderson P. (1980), 《函数式编程：应用与实现》, Prentice Hall.

Henson M. (1987), 《函数式语言要素》, Blackwell Scientific Publications.

Holyer I. (1991), 《使用 Miranda 进行编程》, Pitman.

Hudak P. (1989), 《函数式编程语言的构思、演进与应用》, ACM 计算机调查, 第 21 卷第 3 期, 第 359-411 页.

Hughes J. (1984), 《为什么函数式编程很重要》, 第 16 号报告, 编程方法学组, 哥德堡大学和查尔默斯理工大学.

Kelley P. (1989), 《面向松耦合多处理器的函数式编程》, Pitman.

Kernighan B. & Pike R. (1984), 《UNIX 编程环境》, Prentice Hall.

Landin P. (1966), 《接下来的 700 种编程语言》, ACM 通讯, 第 9 卷第 3 期, 第 157-164 页.

MacLennan B. (1990), 《函数式编程理论与实践》, Addison Wesley.

Michaelson G. (1989), 《通过 Lambda 演算进行函数式编程》, Addison-Wesley.

Minsky, M. (1967), 《计算：有限与无限机器》, Prentice Hall.

Myers C., Clack C. & Poon E. (1993), 《使用 Standard ML 进行编程》, Prentice Hall.

