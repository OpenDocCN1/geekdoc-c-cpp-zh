

![](img/95878dcde648d53d16168218a2f181c3_127_0.png)

![](img/95878dcde648d53d16168218a2f181c3_127_1.png)

- 5.8 Consider the PFA from Figure 5.12. Eliminate the $\lambda$-transitions from it and obtain an equivalent $\lambda$-free PFA.
- 5.9 Let $S = \{a3, aba(1), bb(2), baab(4), bbb(1)\}$ and call $\mathcal{A}$ the PFA from Figure 5.12. Compute $\mathbf{L}_1(\mathcal{D}_\mathcal{A}, \mathcal{D}_\mathcal{S})$ and $\mathbf{L}_2(\mathcal{D}_\mathcal{A}, \mathcal{D}_\mathcal{S})$.
- 5.10 Prove that $\mathbf{L}_1(\mathcal{D}_\mathcal{A}, \mathcal{D}_\mathcal{S})$ can be computed, given any sample $S$ and any PFA $\mathcal{A}$.
- 5.11 Build a PFA $\mathcal{A}_n$ and a string $x_n$ for which the VITERBI score of $x$ is less than any non-null polynomial fraction of $Pr_\mathcal{A}(x)$.
- 5.12 Write a randomised algorithm which, given a PFA $\mathcal{A}$ and a value $\alpha > 0$ tells us whether there exists a string $w$ whose probability is at least $\alpha$.

## 5.7 本章结论与进一步阅读

### 5.7.1 参考文献背景

关于概率有限自动机的主要参考文献是 Azaria Paz 的著作 (Paz, 1971)；Enrique Vidal 等人的两篇文章从工程角度介绍了这些自动机 (Vidal et al., 2005a, 2005b)。此处所介绍的一些结果的扩展证明，如命题 5.2.1（第 95 页），可以在那里找到。我们在此选择仅使用“概率自动机”这一术语，而许多作者有时对完全相同的对象使用“随机自动机”。这可能会造成混淆，如果有人想查阅关于该主题的不同论文，必须牢记这一点。

在其他概率有限状态机中，我们可以找到隐马尔可夫模型 (HMMs) (Jelinek, 1998, Rabiner, 1989)、概率正规语法 (Carrasco & Oncina, 1994b)、马尔可夫链 (Saul & Pereira, 1997)、n-grams (Jelinek, 1998, Ney, Martin & Wessel, 1997)、概率后缀树 (Ron, Singer & Tishby, 1994)、确定性概率自动机 (Carrasco & Oncina, 1994b) 和加权自动机 (Mohri, 1997)。这些是一些用于对可能具有无限基数的字符串集合、序列、单词、短语，以及术语和树上的分布进行建模的语法对象名称。Pierre Dupont 等人在 (Dupont, Denis & Esposito, 2005) 中证明了 HMM 和 PFA 之间的联系，(Vidal et al., 2005a, 2005b) 中有一种替代证明。

解析算法现在已广为人知；FORWARD 算法由 Leonard Baum 等人描述 (Baum et al., 1970)。VITERBI 算法以 Andrew Viterbi 命名 (Viterbi, 1967)。

与解析相关的另一个问题是计算 PFA 中共享给定前缀、后缀或子串的所有字符串的概率 (Fred, 2000)。

更复杂的问题是寻找由 PFA 定义的分布中最可能的字符串。在一般情况下，该问题是不可处理的 (Casacuberta & de la Higuera, 2000)，有些相关问题是不可判定的 (Blondel & Canterini, 2003)，但在确定性情况下，可以使用动态规划编写多项式算法（参见练习 5.3）。出人意料的是，随机算法可以非常出色地解决这个问题，且误差很小。

Omri Guttman 的博士论文 (Guttman, 2006) 中提出了几个其他有趣的问题，例如，试图用正规分布来近似未知分布是否合理。他证明，对于固定的有限状态数 n，最多具有 n 个状态的最佳 PFA 可能非常糟糕。

在 5.2.4 节中，我们考虑消除 $\lambda$-转换的问题；当组合分布时，$\lambda$-PFA 作为自然对象出现。$\lambda$-PFA 引入了特定问题，特别是在考虑标记为 $\lambda$ 的转换序列时。一些作者提供了替代解析算法来处理 $\lambda$-PFA (Pico & Casacuberta, 2001)。在这种情况下，解析所需时间不再是待解析字符串大小的线性，而是该字符串大小乘以 PFA 状态数。在 (Mohri, Pereira & Riley, 2000) 中，Mehryar Mohri 提议先运行 Floyd-Warshall 算法来计算边对之间的 $\lambda$-转换距离，然后再删除这些边。我们在此给出的算法可以在 (Hanneforth & de la Higuera, 2009) 中找到。Thomas Hanneforth 指出 (Hanneforth, 2008)，在处理自动获得的 $\mathcal{A}$ 时，一旦消除了 $\lambda$-转换，就需要进行修剪，因为有些状态可能不再可达。

我们仅给出了关于概率无上下文文法的一些非常基础的结果（5.3 节）。解析算法 INSIDE 和 OUTSIDE 由 Kemal Lari 和 Steve Young 引入，并在多个地方（存在非平凡差异）可以找到 (Casacuberta, 1994, Lari & Young, 1990)。

几位研究人员曾研究过分布之间的距离（5.4 节）。最初的重要结果由 Rafael Carrasco 等人发现 (Calera-Rubio & Carrasco, 1998, Carrasco, 1997)。在 HMM 的背景下，并以生物信息学应用为目的，Rune Lyngsø 等人给出了不可处理性结果 (Lyngsø & Pedersen, 2001, Lyngsø, Pedersen & Nielsen, 1999)。其他结果来自 Michael Kearns 等人 (Kearns et al., 1994)。关于自动机之间距离的属性已在多个地方发表。Thomas Cover 和 Jay Thomas 的书 (Cover & Thomas, 1991) 是这方面的好地方。

Vijay Balasubramanian 给出了 PFA 等价性的第一个算法 (Balasubramanian, 1993)。然后 Corina Cortes 等人 (Cortes, Mohri & Rastogi, 2006) 注意到，能够在多项式时间内计算 L2 距离可确保等价性也是可测试的。

此处介绍的用于计算距离的算法最初出现在 Rafael Carrasco 等人发起的工作中 (Calera-Rubio & Carrasco, 1998, Carrasco, 1997)，用于 KL-散度（字符串语言和树语言）以及树之间的 L2；Thierry Murgue (Murgue & de la Higuera, 2004) 用于字符串之间的 L2。Rune Lyngsø 等人 (Lyngsø & Pedersen, 2001, Lyngsø, Pedersen & Nielsen, 1999) 引入了共发概率，这一思想也用于核中。Corina Cortes 等人 (Cortes, Mohri & Rastogi, 2006) 证明计算 L1 距离是不可处理的；对于每个 n 为奇数的 Lm 也是如此。同一作者在特殊情况下改进了 (Carrasco, 1997) 的复杂度，并为距离计算提供了进一步结果。

与距离相关的实际问题对应于语音识别的主题。在语言建模 (Goodman, 2001) 或统计聚类 (Brown et al., 1992, Kneser & Ney, 1993) 等应用中，引入了困惑度。

### 5.7.2 一些替代研究路线

如果比较样本，当使用大词汇表和长字符串时，共发概率可能为零。一个替代想法是不仅比较整个字符串，还要比较它们的所有前缀 (Murgue & de la Higuera, 2004)：

### 定义 5.7.1（前缀共发概率）

A 和 B 的前缀共发概率为

```
coempr(A, B) = \sum_{w \in \Sigma^*} (P_{\mathcal{A}}(w \Sigma^*) \cdot P_{\mathcal{B}}(w \Sigma^*)) .
```

### 定义 5.7.2（两个模型之间的 L2 前缀距离）

L2 范数的前缀距离，记为 L2pref，定义为：

```
L_{2pref}(A, B) = \sqrt{\sum_{w \in \Sigma^*} (P_{\mathcal{A}}(w \Sigma^*) - P_{\mathcal{B}}(w \Sigma^*))^2}
```

可以使用以下公式轻松计算：

```
$L_{2pref}(A, B) = \sqrt{\text{coempr}(A, A) + \text{coempr}(B, B) - 2\text{coempr}(A, B)}$
```

### 定理 5.7.1 L2pref 是 $\Sigma^*$ 上的度量。

证明 这些证明在 (Murgue & de la Higuera, 2004) 中有所发展。

### 5.7.3 开放问题与可能的新研究路线

概率接受器在 (Fu, 1982) 中定义，但在句法模式识别或（概率）形式语言理论中很少被考虑。

还应该研究近似问题会发生什么。设 D1 和 D2 为两个分布类，$\epsilon > 0$ 且 $d$ 为一个距离。那么，当给定 D1 中的任何分布 D 时，若存在 $D' \in \mathcal{D}_2$ 使得 $d(D, D') < \epsilon$，则称 D1 用 d 对 D2 进行 $\epsilon$-近似。问题是：正规分布能否由确定性正规分布近似？$\epsilon$ 取什么值？沿着这些思路，应该考虑由最多某个固定大小的自动机表示的分布。

按照 (Guttman, 2006) 的精神分析分布可以或不可以如何近似，肯定能帮助我们更好地理解学习它们的困难。

