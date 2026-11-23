

$L_i$ 是待学习语言 $R$ 的超集（如果查询语言允许超集查询）。学习者提出有限个查询，然后需要猜测输入语言的正确索引。Angluin [3] 开始了从查询中研究正则语言可学习性的工作。她表明，所有正则语言的类可以使用成员查询和等价查询在多项式时间内学习，其中，在学习 $R$ 时，时间界取决于 $d_{fa}(R)$ 和观察到的最大反例。Jain, Martin 和 Stephan [12] 的以下结果将解释性学习、查询学习和鲁棒性联系起来。

### 定理 5.2

对于自动族 \(\mathcal{L} = \{L_i : i \in I\}\)，以下条件等价。

- (a) 对于每个 \(i \in I\)，存在一个界 \(b\)，使得对于所有 \(j \in I\) 且 \(L_j \subset L_i\)，存在 \(k \in I\) 使得 \(k \le |I|\)、\(L_j \subseteq L_k\) 和 \(L_i \le L_k\)。
- (b) \(\mathcal{L}\) 的每个平移都是可解释学习的。
- (c) \(\mathcal{L}\) 的每个平移都可以使用超集查询和成员查询来学习。
- (d) \(\mathcal{L}\) 可以使用超集查询来学习。

注意，在条件 (d) 中，无论是仅使用超集查询学习 \(\mathcal{L}\)，还是使用超集查询学习 \(\mathcal{L}\) 的每个平移，都无关紧要。其原因是平移不会改变自动族的包含结构。这一结果表明，查询学习的鲁棒概念也存在联系。

Jain, Luo, Semukhin 和 Stephan [10] 研究了关于可数族可学习性可以得出什么结论的问题。为此，他们使用 \(\omega\)-自动族，其中集合的索引是 \(\omega\)-词，并且一个非确定性 Büchi 自动机检查有限词 \(x\) 是否属于由 \(\omega\)-词定义的语言。同样，这里 Büchi 自动机的输入是输入词和作为语言索引的 \(\omega\)-词的卷积。由于存在不可数个索引，学习者在有限时间后不再能给出正确的索引；因此，该模型被调整为验证游戏。因此，学习者并行读取由语言中的所有词和一个 \(\omega\)-索引组成的文本；输出是一系列 Büchi 自动机，它收敛到一个固定的自动机。然后，该自动机必须当且仅当给定的 \(\omega\)-索引是所观察语言的索引时才接受它。同样，在这个设置中，可学习性等价于 Angluin 的 tell-tale 条件 [1]。然而，为了使此结果成立，学习者必须有权选择索引；否则，该标准更严格。此外，其他一些标准也被转移到这个模型中，并且表明如果要求犹豫学习，其中学习者在极限上在有限个 Büchi 自动机之间振荡，并且每个自动机当且仅当给定的 \(\omega\)-索引是待学语言的索引时才接受它，则可以不调整索引。

## References

- 1. Dana Angluin. 从正数据中对形式语言进行归纳推理. 信息与控制 45:117–135, 1980.
- 2. Dana Angluin. 查找一组字符串中共有的模式. 计算机与系统科学杂志, 21:46–62, 1980.
- 3. Dana Angluin. 从查询和反例中学习正则集. 信息与计算, 75:87–106, 1987.
- 4. Achim Blumensath. 自动结构. 毕业论文, 阿赫恩工业大学, 1999.
- 5. Achim Blumensath and Erich Grädel. 自动结构. 第15届 IEEE 计算机科学逻辑年会 (LICS), 页 51–62, IEEE 计算机学会, 2000.
- 6. Mark Fulk. 归纳推理中的鲁棒分离. 第31届计算机科学基础年会 (FOCS) 论文集, 页 405–410, 圣路易斯, 密苏里州, 1990.
- 7. E. Mark Gold. 极限中的语言识别. 信息与控制 10:447–474, 1967.
- 8. Bernard R. Hodgson. 由有限自动机判定的理论. 博士论文, 蒙特利尔大学, 1976.
- 9. Bernard R. Hodgson. 由有限自动机判定性. 魁北克数学科学年鉴, 7(1):39–57, 1983.
- 10. Sanjay Jain, Qinglong Luo, Pavel Semukhin and Frank Stephan. 不可数自动类与学习. 算法学习理论, 第二十届国际会议, ALT 2009, 葡萄牙波尔图, 2009年10月3-5日. 论文集. Springer LNAI 5809:293–307, 2009. 新加坡国立大学计算机学院技术报告 TRB1/09, 2009.
- 11. Sanjay Jain, Qinglong Luo and Frank Stephan. 自动类的可学习性. 语言与自动机理论与应用, 第四届国际会议, LATA 2010, 德国特里尔, 2010年5月24-28日. 论文集. Springer LNAI 6031:321-332, 2010.
- 12. Sanjay Jain, Eric Martin and Frank Stephan. 自动语言类的鲁棒学习. 手稿, 2010.
- 13. Sanjay Jain, Yuh Shin Ong and Frank Stephan. 正则模式、正则语言和上下文无关语言. 信息处理字母 110:1114–1119, 2010.
- 14. Sanjay Jain, Daniel N. Osherson, James S. Royer and Arun Sharma. 会学习的系统. MIT Press, 第2版, 1999.
- 15. Sanjay Jain and Frank Stephan. 鲁棒学习导论. 可计算性与模型. 东西方视角. S. Barry Cooper 和 Sergei S. Goncharov 编. Kluwer Academic / Plenum Publishers, 大学数学系列, 页 215–247, 2003.
- 16. Bakhadyr Khoussainov and Mia Minnes. 自动结构三讲. 逻辑年会 2007 论文集. 逻辑讲义, 35:132–176, 2010.
- 17. Bakhadyr Khoussainov and Anil Nerode. 结构的自动表示. 逻辑与计算复杂性, (国际研讨会 LCC 1994). Springer LNCS 960:367–392, 1995.
- 18. Steffen Lange and Rolf Wiehagen. 任意模式语言的多项式时间推理. 新一代计算, 8:361–370, 1991.
- 19. Steffen Lange and Thomas Zeugmann. 依赖于假设空间的语言学习. 第六届计算学习理论年会 (COLT) 论文集, 页 127–136. ACM Press, 1993.
- 20. Ming Li and Paul Vitányi. Kolmogorov 复杂度及其应用导论. 第三版, Springer, 2008.
- 21. Yuh Shin Ong. 自动结构与学习. 最终年项目, 新加坡国立大学计算机学院, 2010.
- 22. Daniel Osherson, Michael Stob and Scott Weinstein. 会学习的系统，面向认知和计算机科学家的学习理论导论. Bradford — MIT Press, 麻省剑桥, 1986.
- 23. Daniel Reidenbach. 自由单幺中态态的歧义及其对模式语言算法性质的影响. Logos Verlag, 柏林, 2006.
- 24. Daniel Reidenbach. 一类不可学的 E-模式语言. 理论计算机科学, 350:91–102, 2006.
- 25. Sasha Rubin. 自动结构. 博士论文, 奥克兰大学, 2004.
- 26. Sasha Rubin. 表示结构的自动机：有限字符串情况综述. 符号逻辑通报, 14:169–209, 2008.
- 27. Takeshi Shinohara. 扩展正则模式语言的多项式时间推理. RIMS 软件科学与工程研讨会, 日本京都. 论文集. Springer LNCS 147:115–127, 1982.
- 28. Wai Yean Tan. 自动结构. 荣誉年论文, 新加坡国立大学数学系, 2008.
- 29. Thomas Zeugmann. 关于 Bârzdiş’ 猜想. 类比与归纳推理国际研讨会 (AII’86) 论文集, Springer LNCS 265:220–227, 1986.

## 可卡普 CEA 集与拉姆西定理

Asher M. Kach
康涅狄格大学数学系
Storrs, CT 06269-3009
kach@math.uconn.edu

Manuel Lerman
康涅狄格大学数学系
Storrs, CT 06269-3009
lerman@math.uconn.edu

Reed Solomon
康涅狄格大学数学系
Storrs, CT 06269-3009
solomon@math.uconn.edu

我们开始寻找可用于在逆数学意义上将拉姆西定理对偶数对与其稳定版本分离的度理论属性。本文介绍了 c-卡普性的概念，并表明当与 2-CEA 性结合时，该属性不能用于获得这样的分离。

2000 数学主题分类。主要：03C57；次要：03D45, 06A06.

### 1. 引言

令 N 表示自然数。固定 X ⊂ N，并令 [X]^2 = {Y ⊂ X : |Y| = 2}。[N]^2 的一个 2-着色 C 是从 [N]^2 到 {0, 1} 的函数；若对于每个 x ∈ N 都存在 y ∈ N 和 c ∈ {0, 1}，使得对于所有 z > y 都有 C(x, z) = c，则称该着色是稳定的。若 C 在 [H]^2 上是常数，则称集合 H ⊂ N 是 C 的齐次集。拉姆西定理对偶数对，RT^2_2，指出 [N]^2 的每个 2-着色都有一个无限齐次集，而稳定拉姆西定理对偶数对，SRT^2_2，是针对 [N]^2 的稳定 2-着色的类似陈述。关于处理拉姆西定理的逆数学结果的优秀总结可见 [7]。

