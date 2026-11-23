
现在假设 \( R_t \) 在某个阶段 \( t \) 处于对角化状态。然后将某个满足 \( \varphi^t(x) = 0 \) 的 \( x \) 放入 \( C^{t+1} \)，因此我们再次看到 \( \varphi_e \neq C \)。

标准的许可论证表明，对于所有 \( x \)，对于最小的阶段 \( s \) 使得 \( A^s \upharpoonright x = A \upharpoonright x \)，\( x \in C^{s+1} \) 当且仅当 \( x \in C \)。因此 \( C \le_T A \)。

我们现在描述如何使用 \( B \) 甲机来计算 \( C \)。一致地，我们可以有效地找到唯一的 \( j \) 使得 \( x \in S_j \)。固定 \( x \) 和唯一的 \( j \) 使得 \( x \in S_j \)。如果对于任意 \( m \) 都有 \( R_t \neq R_{A,B,t,D,m} \)，则 \( x \notin C \)。因此，不失一般性，我们可以假设 \( x \in S_i \)，即 \( j = i \)。使用 \( B \) 甲机找到最小的 2-正确阶段 \( t \) 使得 \( [t^\alpha(\beta^t)] \ge i+1 \)。根据我们的假设以及存在无穷多个 2-正确阶段的事实，这样的阶段必然存在。

我们声称 \( x \in C \) 当且仅当 \( x \in C_{t+1} \)。因为假设 \( x \in C \)。那么 \( x \) 在某个阶段 \( s \) 被放入 \( C \)，在该阶段 \( x \) 对于 \( i \) 是 \( A \)-允许的。如果 \( s \le t \)，则 \( x \in C_{t+1} \)，如所要求。假设 \( t < s \) 并推导出矛盾。由于 \( R_t \) 保持在等待状态直到 \( x \) 被放入 \( C \)，并且由于 \( t \) 是 \( i \)-配置的，\( t \in P_i^s \)。我们表明最终 \( \beta^t \) 被选为 \( R_t \) 的指定甲机。要理解原因，设 \( s' \ge s \) 为 \( R_t \) 选取指定甲机的第一个阶段，并设 \( \beta^r \)（对于某些 \( r \in P_i^{s'} = P_i^s \)）为被选定的指定甲机。（由于 \( t \) 对于无穷多个阶段 \( s' \) 是 \( (2,s') \)-正确的，并且由于 \( t \in P_i^s \)，必然存在这样的阶段。）

我们声称 \( t \le r \)。为求矛盾，假设 \( r < t \)。那么 \( r < t < s' \) 并且 \( r \) 是 \( (2,s') \)-正确的。根据引理 8，如果 \( r \) 不是 \( (2,t) \)-正确的，则 \( t \) 不是 \( (2,t) \)-正确的，然后 \( t \) 不是 2-正确的。因此，\( r \) 必须是 \( (2,t) \)-正确的，并且由于 \( \beta^r \le \beta^t \le B_1 \oplus B_2 \)，\( r \) 是 2-正确的。这与 \( t \) 的最小性性质矛盾。

如果 \( r = t \)，则我们已经表明 \( \beta^t \) 最终被选为 \( R_t \) 的指定甲机。如果 \( t < r \)，则 \( r \) 不可能是 2-正确的。（如果 \( r \) 是 2-正确的，则 \( \beta^s \le \beta^t \le \beta^s \)。然而，如果 \( t \) 是 \( (2,s') \)-正确的，则我们本会在阶段 \( s' \) 将 \( \beta^t \) 选为指定甲机。）因此，必须存在一个更晚的阶段 \( s'' \) 和一个索引 \( r' < r \) 使得 \( r' \in P_i^{s''} = P_i^{s'} \cap [0,r) \) 且 \( r' \) 是 \( (2,s'') \)-正确的。如上所述，\( t \le r' \)。由于 \( r' \) 在阶段 \( s' \) 未被选中，\( r' \) 不是 \( (2,s') \)-正确的，因此根据引理 7（因为 \( r' < r < s' \)），\( r' \) 也不是 \( (2,r) \)-正确的。我们现在可以将引理 8 应用于阶段 \( r' < r < s' \) 来得出结论：对于任何 \( p \ge s' \)，\( r \) 都不是 \( (2,p) \)-正确的。（因此，定义 \( P_i^{s''} = P_i^s \cap [0,r) \) 是安全的。）如果 \( t = r' \)，则我们已经表明 \( \beta^t \) 最终被选为指定甲机。如果 \( t < r'' \)，则我们重复此论证，定义一系列新的指定甲机，直到 \( \beta^t \) 被选中。

一旦 \(\beta^i\) 被选为指定甲机，它将永远保持为指定甲机（根据引理 8 和前一段给出的论证）。我们已经表明 \(\beta^i\) 对于 \(i\) 有一个最终的指定破坏器 \(y\)。根据构造，\(y \in \overline{D}\) 但（由于 \(\beta^i\) 是 2-正确的）\(\Gamma(B; y) = \Gamma(\beta^i) = i\)。因此，\(\Gamma(B; y) \not\subseteq C\)，这与我们的假设相悖。我们得出结论：\(x \in C\) 当且仅当 \(x \in C^{t+1}\)，所以 \(C \le_T B\)。

定理 10 的证明不能推广到 3-CEA 情况。3-CEA 情况的问题在于，我们可能有若干个两两不兼容的 \(B\) 近似，每个近似在无穷多个阶段看起来都是正确的；这阻止我们将 \(D\) 变成一个 \(\Delta^0_2\) 集合。我们尚未考察非稳定情况。因此，我们以一些问题作为结尾。

### 问题 1. 对于哪些整数 \(n\)（如果有的话），每个可计算的稳定 2-着色的 \(\omega^2\) 都具有一个 c-可封的 n-CEA 齐次集这一说法是正确的？

我们有一个关于非稳定情况的类似问题。

### 问题 2. 对于哪些整数 \(n\)（如果有的话），每个可计算的 2-着色的 \(\omega^3\) 都具有一个 c-可封的 n-CEA 齐次集这一说法是正确的？

## 参考文献

- [1] Ambos-Spies, K., Jockusch, C. G. Jr., Shore, R. A., 和 Soare, R. I., 可递归枚举度的代数分解以及若干度类与立即简单度的重合, Trans. Amer. Math. Soc. **281** (1984), 109-128.
- [2] Ambos-Spies, K., Lempp, S., and Lerman, M., *保存 0 和 1 的 r.e. 度的格嵌入*, J. London Math. Soc. (2) **49** (1994), 1-15.
- [3] Cholak, Peter A., Jockusch, Carl G., and Slaman, Theodore A., 关于双的拉姆齐定理的强度, J. Symbolic Logic **66** (2001), 1-55.
- [4] Ding, D. 和 Qian L., 保存 0 和 \(I\) 的 d-r.e. 度的格嵌入, In: Proceedings of the Sixth Asian Logic Conference (Chong, Feng, Ding, Huang and Yasugi eds.), World Scientific Press, Singapore, 1998, pp. 67-81.
- [5] Downey, R., \(D\)-r.e. *度和非菱形定理*, Bull. London Math. Soc. **21** (1989), 43-50.
- [6] Downey, R., Hirschfeldt, D., Lempp, S. 和 Solomon, D. R., 一个不包含无限低集及其补集的 \(\Delta^0_2\) 集合, J. Symbolic Logic **66**(3) (2001), 1371-1381.
- [7] Hirschfeldt, Denis R., Jockusch, Jr., Carl G., Kjos-Hanssen, Bjørn; Lempp, Steffen, and Slaman, Theodore A., *与双的拉姆齐定理相关的一些组合原理的强度*, In: Computational Prospects of Infinity. Part II: Presented Talks, World Scientific Press, Singapore, 2008, pp. 143-161.
- [8] Jockusch, Jr., Carl G., and Shore, Richard A., 伪跳算子 I: r.e. 情况, Trans. Amer. Math. Soc. 275 (1983), 599-610.
- [9] Soare, Robert I., 可递归枚举集合与度, Perspectives In Mathematical Logic, Springer-Verlag, Berlin-Heidelberg-New York, 1987.

## 可计算 Dowd 类型通用甲机

Masahiro Kumabe
日本放送大学文理学部,
千叶市美浜区若叶 2-11, 邮编 261-8586, 日本
kumabe@ouj.ac.jp

Toshio Suzuki*
东京都市大学数学与信息科学系,
东京八王子市南大泽, 邮编 192-0397, 日本
toshio-suzuki@tmu.ac.jp

在 [1] (ALC 10 论文集) 中，我们研究了甲机 X 的以下性质 (*)。(*) “对于每个正整数 r，X 在 Dowd (1992, Inf. Comput.) 的意义下是 r-通用的”（即，对于每个 r，相对于 X 的 r-查询重言式的强制复杂度由多项式界定；该性质不同于算术强制的 r-通用性）。在 [1] 中，我们表明如果 X 是 Schnorr 随机的，则 X 具有性质 (*)，并且性质 (*) 通过某种 p-界定真值表归约得到保存。在本文中，我们证明以下结果：(1) 真值表归约保存具有性质 (*) 的 X；(2) 每个 Turing 度包含一个具有性质 (*) 的甲机 X。结果 (1) 和 (2) 是 [2] (Suzuki, 2002, Inf. Comput.) 关于 Dowd 意义下 1-通用性的结果的扩展。(2) 是对 [2] 中问题 4 的肯定解答。

数学主题分类: 68Q15, 03D15.

关键词: Dowd 类型通用甲机, 可计算性, 有效随机性.

### 1. 引言

Dowd 类型通用甲机的概念是 Cohen 类型通用甲机的一种资源界定版本。在 Dowd 类型通用性的定义中，我们界定与给定稠密集相关的强制条件的大小，另一方面，我们不界定开稠密集的时间复杂度，

*通信作者。本作品部分得到日本学术振兴会 (JSPS) KAKENHI (B) 19340019 和 (C) 22540146 的资助。
