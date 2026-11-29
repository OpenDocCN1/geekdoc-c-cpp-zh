

## 1.5 建议

每章都包含一个“建议”（Advice）小节，其中列出一组与该章内容相关的具体建议。这类建议只是粗略的经验法则，而非不可更改的定律。一条建议只应在合理的地方采用。智慧、经验、常识和良好的品味都是无可替代的。

我发现“绝不要这样做”这类规则没什么帮助。因此，大多数建议都以“该做什么”的建议形式表述。否定性建议往往不会表述成绝对的禁令，而且我会尽量给出替代方案。据我所知，C++ 的每一个主要特性我都见过被很好地使用。这些“建议”小节不包含解释。相反，每条建议都附有指向本书相应小节的引用。

首先，这里给出几条源自设计、学习以及 C++ 历史等小节的宏观建议：

-   [1] 在代码中直接表示思想（概念），例如用函数、类或枚举来表示；§1.2。
-   [2] 力求你的代码既优雅又高效；§1.2。
-   [3] 不要过度抽象；§1.2。
-   [4] 把设计重点放在提供优雅而高效的抽象上，这些抽象可以以库的形式呈现；§1.2。
-   [5] 在代码中直接表示思想之间的关系，例如通过参数化或类层次结构；§1.2.1。
-   [6] 在代码中把相互独立的思想分别表示，例如避免类之间的相互依赖；§1.2.1。
-   [7] C++ 不只是面向对象；§1.2.1。
-   [8] C++ 不只是用于泛型编程；§1.2.1。
-   [9] 优先选择可以静态检查的方案；§1.2.1。
-   [10] 让资源显式化（把它们表示为类对象）；§1.2.1、§1.4.2.1。
-   [11] 用简单的方式表达简单的思想；§1.2.1。
-   [12] 使用库，尤其是标准库，而不是试图从零开始构建一切；§1.2.1。
-   [13] 采用类型丰富的编程风格；§1.2.2。
-   [14] 底层代码不一定高效；不要因担心性能问题而回避类、模板和标准库组件；§1.2.4、§1.3.3。
-   [15] 如果数据存在不变式，就把它封装起来；§1.3.2。
-   [16] C++ 不只是加了几个扩展的 C；§1.3.3。

总的来说：写出一个好程序需要智慧、品味和耐心。你不可能第一次就写对。动手试验吧！

## 1.6 参考文献

-   [Austern,2003] Matt Austern 等：解开平衡二叉查找树的平衡与搜索之谜。Software – Practice & Experience。第 33 卷第 13 期。2003 年 11 月。
-   [Barron,1963] D. W. Barron 等：CPL 的主要特性。The Computer Journal。6 (2): 134。(1963)。comjnl.oxfordjournals.org/content/6/2/134.full.pdf+html。
-   [Barton,1994] J. J. Barton 和 L. R. Nackman：科学与工程计算中的 C++：高级技术与示例导论。Addison-Wesley，马萨诸塞州雷丁，1994。ISBN 0-201-53393-6。
-   [Berg,1995] William Berg、Marshall Cline 和 Mike Girou：从 OS/400 面向对象项目中汲取的教训。CACM。第 38 卷第 10 期。1995 年 10 月。
-   [Boehm,2008] Hans-J. Boehm 和 Sarita V. Adve：C++ 并发内存模型的基础。ACM PLDI’08。
-   [Boost] Boost 库集合。www.boost.org。
-   [Budge,1992] Kent Budge、J. S. Perry 和 A. C. Robinson：使用 C++ 进行高性能科学计算。Proc. USENIX C++ Conference。俄勒冈州波特兰。1992 年 8 月。
-   [C,1990] X3 Secretariat：标准——C 语言。X3111/90-013。ISO 标准 ISO/IEC 9899-1990。Computer and Business Equipment Manufacturers Association。华盛顿特区。
-   [C,1999] ISO/IEC 9899。标准——C 语言。X3111/90-013-1999。
-   [C,2011] ISO/IEC 9899。标准——C 语言。X3111/90-013-2011。
-   [C++,1998] ISO/IEC JTC1/SC22/WG21：国际标准——C++ 语言。ISO/IEC 14882:1998。
-   [C++Math,2010] 国际标准——支持数学特殊函数的 C++ 库扩展。ISO/IEC 29124:2010。
-   [C++,2011] ISO/IEC JTC1/SC22/WG21：国际标准——C++ 语言。ISO/IEC 14882:2011。
-   [Campbell,1987] Roy Campbell 等：一种多处理器操作系统的设计。Proc. USENIX C++ Conference。新墨西哥州圣菲。1987 年 11 月。
-   [Coplien,1995] James O. Coplien：奇异递归模板模式。The C++ Report。1995 年 2 月。
-   [Cox,2007] Russ Cox：正则表达式匹配可以既简单又快速。2007 年 1 月。swtch.com/~rsc/regexp/regexp1.html。
-   [Czarnecki,2000] K. Czarnecki 和 U. Eisenecker。生成式编程：方法、工具与应用。Addison-Wesley。马萨诸塞州雷丁。2000。ISBN 0-201-30977-7。
-   [Dahl,1970] O.-J. Dahl、B. Myrhaug 和 K. Nygaard：SIMULA 公共基语言。Norwegian Computing Center S-22。挪威奥斯陆。1970。
-   [Dahl,1972] O.-J. Dahl 和 C. A. R. Hoare：结构化编程中的分层程序构造。Academic Press。纽约。1972。
-   [Dean,2004] J. Dean 和 S. Ghemawat：MapReduce：大型集群上的简化数据处理。OSDI’04：第六届操作系统设计与实现研讨会。2004。
-   [Dechev,2010] D. Dechev、P. Pirkelbauer 和 B. Stroustrup：理解并有效防止基于描述符的无锁设计中的 ABA 问题。第 13 届 IEEE 计算机学会 ISORC 2010 研讨会。2010 年 5 月。
-   [DosReis,2006] Gabriel Dos Reis 和 Bjarne Stroustrup：C++ 概念的规范说明。POPL’06。2006 年 1 月。
-   [DosReis,2010] Gabriel Dos Reis 和 Bjarne Stroustrup：面向系统编程语言的通用常量表达式。SAC-2010。第 25 届 ACM 应用计算研讨会。2010 年 3 月。
-   [DosReis,2011] Gabriel Dos Reis 和 Bjarne Stroustrup：C++ 的一种有原则的、完整的、高效的表示。Journal of Mathematics in Computer Science。第 5 卷第 3 期。2011。
-   [Ellis,1989] Margaret A. Ellis 和 Bjarne Stroustrup：带注释的 C++ 参考手册。Addison-Wesley。马萨诸塞州雷丁。1990。ISBN 0-201-51459-1。
-   [Freeman,1992] Len Freeman 和 Chris Phillips：并行数值算法。Prentice Hall。新泽西州恩格尔伍德克利夫斯。1992。ISBN 0-13-651597-5。
-   [Friedl,1997] Jeffrey E. F. Friedl：精通正则表达式。O’Reilly Media。加利福尼亚州塞巴斯蒂波尔。1997。ISBN 978-1565922570。

