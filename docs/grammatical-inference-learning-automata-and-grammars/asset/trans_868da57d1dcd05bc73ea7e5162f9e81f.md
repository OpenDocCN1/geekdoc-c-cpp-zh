

## 8.2 Exercises

## 8.2 练习

- 8.1 Propose a learning algorithm that identifies in the limit from text a specific class, but that does not admit characteristic samples. Hint: consider a learner that is order-dependent, i.e. that will be influenced by the order in which it sees the examples.

- 8.1 提出一个学习算法，该算法能从文本中在极限下识别特定类，但不接受特征样本。提示：考虑一个依赖顺序的学习者，即其受其看到示例的顺序影响。

- 8.2 The following version of a definition of infinite elasticity (to be compared with Definition 8.1.6, page 176) was proposed in the literature:

- 8.2 文献中提出了以下无限弹性定义版本（与定义 8.1.6，第 176 页相比较）：

**Definition 8.2.1 (Infinite elasticity 2)** A class of languages L has **infinite elasticity** if there exists an infinite ascending chain of languages \( L_0 \subset L_1 \subset \cdots \subset L_n \subset \dots \)

**定义 8.2.1（无限弹性 2）** 语言类 L 具有 **无限弹性**，如果存在语言的无限上升链 \( L_0 \subset L_1 \subset \cdots \subset L_n \subset \dots \)

A class would again have finite elasticity if it did not have infinite elasticity. Let us call this form of finite elasticity **_restricted finite elasticity_**. Find a class that has restricted finite elasticity but that cannot be identified in the limit from text. Hint: one may want to use as a starting point the set of the ‘all but one’ languages \(\mathcal{ABO}(\Sigma)\) introduced in Example 8.1.2, page 179.

如果一个类没有无限弹性，则它又将具有有限弹性。我们称这种有限弹性形式为 **_受限有限弹性_**。找出一个具有受限有限弹性但不能从文本中在极限下识别的类。提示：可以将第 179 页示例 8.1.2 中引入的“除一个外的所有”语言集合 \(\mathcal{ABO}(\Sigma)\) 作为起点。

- 8.3 Prove that as soon as a class of languages is non-trivial, there is no universal characteristic set, i.e. one from which any identifying algorithm will identify each language **as soon as** the corresponding set has been presented.

- 8.3 证明，只要语言类是非平凡的，就不存在通用特征集，即任何识别算法在相应集合呈现 **后立即** 就能识别每种语言的集合。

- 8.4 Find a class that admits accumulation points but not limit points.

- 8.4 找出一个接受累积点但不接受极限点的类。

- 8.5 Let \(\mathcal{BCC}(\Sigma)\) be the class \( L_n = \{ w \in \Sigma^* : |w| \leq n \} \). Find an algorithm that identifies \(\mathcal{BCC}(\Sigma)\) in the limit from text.

- 8.5 设 \(\mathcal{BCC}(\Sigma)\) 为类 \( L_n = \{ w \in \Sigma^* : |w| \leq n \} \)。找出一个从文本中在极限下识别 \(\mathcal{BCC}(\Sigma)\) 的算法。

- 8.6 Prove that the algorithm from Exercise 8.5 works in polynomial update time.

- 8.6 证明练习 8.5 中的算法在多项式更新时间内工作。

- 8.7 Prove that the algorithm from Exercise 8.5 does not admit a polynomial characteristic sample.

- 8.7 证明练习 8.5 中的算法不接受多项式特征样本。

- 8.8 Prove that the algorithm from Exercise 8.5 makes an exponential number of implicit prediction errors, and also an exponential number of mind changes.

- 8.8 证明练习 8.5 中的算法会犯下指数数量的隐式预测错误，并且也会发生指数数量的改变主意。

- 8.9 Prove that \(\mathcal{BACL}(\Sigma)\) and \(\mathcal{GB}(\Sigma)\) (see page 65) are both identifiable in the limit from text.

- 8.9 证明 \(\mathcal{BACL}(\Sigma)\) 和 \(\mathcal{GB}(\Sigma)（参见第 65 页）都可以从文本中在极限下识别。

- 8.10 Prove that \(\mathcal{BACL}(\Sigma)\) cannot be identified by a polynomial number of mind changes, nor of implicit prediction errors.

- 8.10 证明 \(\mathcal{BACL}(\Sigma)\) 不能通过多项式数量的改变主意，也不能通过隐式预测错误来识别。

## 8.3 Conclusions of the chapter and further reading

## 8.3 本章结论与进一步阅读

### 8.3.1 Bibliographical background

### 8.3.1 文献背景

The approach followed here has concentrated on the algorithmic (and complexity-related) aspects of learning from text. The alternative approach, closer to the computability issues, uses the notation TXT\\EX for the class of language families that are identifiable in the limit from text.

这里所遵循的方法集中于从文本学习的算法（及其相关复杂性）方面。替代方法更接近可计算性问题，使用符号 TXT\\EX 表示从文本中在极限下可识别的语言族类。

Identification from text (Section 8.1) was introduced in E. Mark Gold’s seminal paper (Gold, 1967). A lot of work in the field has been done by researchers in the field of inductive inference, and more specifically in that of algorithmic learning theory. There have been a lot of variants. We have chosen here to present things through the questions of complexity theory.

从文本识别（第 8.1 节）由 E. Mark Gold 的开创性论文（Gold, 1967）引入。该领域的大量工作由归纳推理领域的研究人员完成，更具体地说是算法学习理论领域。存在许多变体。我们在此选择通过复杂性理论的问题来呈现事物。

The general picture of identification in the limit from text we have given here is chiefly based on Christophe Costa Florêncio's PhD (Costa Florêncio, 2003) and on Satoshi Kobayashi's ideas as expressed in (Kobayashi, 2003). Other sources for this brief presentation are Takashi Yokomori's analysis (Yokomori, 2004), and Dana Angluin and Carl Smith's survey (Angluin & Smith, 1983). Theorem 8.1.6 (page 178) is usually attributed to Keith Wright (Wright, 1989) who also introduced the definition of infinite elasticity, later corrected by Tatsuya Motoki et al. (Motoki, Shinohara & Wright, 1991). Theorem 8.1.7 (page 178) is by Shyam Kapur (Kapur, 1991).

我们在此给出的从文本中在极限下识别的总体图景主要基于 Christophe Costa Florêncio 的博士论文（Costa Florêncio, 2003）以及 Satoshi Kobayashi 在 (Kobayashi, 2003) 中表达的观点。本简要介绍的其他来源包括 Takashi Yokomori 的分析（Yokomori, 2004）以及 Dana Angluin 和 Carl Smith 的综述（Angluin & Smith, 1983）。定理 8.1.6（第 178 页）通常归功于 Keith Wright（Wright, 1989），他还引入了无限弹性的定义，该定义后来由 Tatsuya Motoki 等人（Motoki, Shinohara & Wright, 1991）修正。定理 8.1.7（第 178 页）由 Shyam Kapur（Kapur, 1991）提出。

Henning Fernau generalised a number of such results by introducing the elegant notion of function distinguishability (Fernau, 2000, 2002): if the language admits a (special sort of) function to sort out the cases of non-determinism, then learning from text is easier.

Henning Fernau 通过引入函数可区分性的优雅概念（Fernau, 2000, 2002）推广了许多此类结果：如果语言承认一种（特殊的）函数来区分非确定性情况，那么从文本学习就会更容易。

The results on characteristic sets are to be compared with Dana Angluin's definition of tell-tale sets (Angluin, 1980) or Lenore and Manuel Blum's definition of locking sequences (Blum & Blum, 1975). The flavour here is more that of grammatical inference, along the lines of (de la Higuera, 1997).

特征集的结果应与 Dana Angluin 的 tell-tale 集定义（Angluin, 1980）或 Lenore 和 Manuel Blum 的 locking sequence 定义（Blum & Blum, 1975）进行比较。这里的风格更偏向语法推理，沿着 (de la Higuera, 1997) 的思路。

Theorem 8.1.10 is by Dana Angluin, who introduced the tell-tale sets (page 179), even if her definition also takes into account computability aspects (Angluin, 1980).

定理 8.1.10 由 Dana Angluin 提出，她引入了 tell-tale 集（第 179 页），尽管她的定义也考虑了可计算性方面（Angluin, 1980）。

Section 8.1.5 describes work on polynomial identification from text: actually too little has been studied in this setting, two notable exceptions being papers by Takashi Yokomori (Yokomori, 2003, 2005).

第 8.1.5 节描述了从文本进行多项式识别的工作：实际上，在这种环境下研究得太少了，两个显著的例外是 Takashi Yokomori 的论文（Yokomori, 2003, 2005）。

### 8.3.2 Some alternative lines of research

### 8.3.2 替代研究方向

The inductive inference community has obtained a variety of results in the setting of identification from text. The classes of grammars under scrutiny are sometimes more artificial, but one can find ideas concerning how to do one-shot learning (the learner has to say 'halt' when it knows it has learned), or how to refute (the learner has to declare, when necessary, that no concept in the class is going to be acceptable) (Angluin & Smith, 1983, Jain et al., 1999, Osherson et al., 1997).

归纳推理社区在从文本识别的环境下获得了各种结果。受审查的语法类有时更加人为，但可以找到关于如何进行一次性学习（学习者在知道自己已学会时必须说 'halt'），或如何反驳（学习者在必要时必须声明，类中没有概念将是可接受的）的想法（Angluin & Smith, 1983, Jain et al., 1999, Osherson et al., 1997）。

A particular issue arises when probabilities are introduced. One can either draw a distribution over the presentations or over the examples themselves. Typically, the definition of identification in the limit will include the addendum 'with probability one'. We will explore some of these ideas in Chapter 10. Other lines of research have been followed in (Zeugmann, 2006) and in the inductive inference papers.

引入概率时会出现一个特殊问题。可以对呈现或示例本身绘制分布。通常，极限下识别的定义将包括附加条件 'with probability one'。我们将在第 10 章中探讨其中一些想法。其他研究方向已在 (Zeugmann, 2006) 和归纳推理论文中进行。

### 8.3.3 Open problems and possible new lines of research

### 8.3.3 开放问题与可能的新研究方向

Identification in the limit and the polynomial variants may be of use when trying to study complexity for online and incremental problems. The key question of being able to study complexity issues in problems that do not fit the traditional model ('here is the data, this is the decision or optimisation problem you have to solve, solve it') may be able to receive at least a partial answer through more effort on the question of polynomial identification in the limit. Indeed, there is a mixture of short-term goals (do as well as you can with the data available at that point) and long-term goals.

极限下识别及其多项式变体在尝试研究在线和增量问题的复杂性时可能有用。能够研究不符合传统模型（“这里是数据，这是你必须解决的决策或优化问题，解决它”）的问题中的复杂性问题的关键问题，可能能够通过在极限下多项式识别问题上付出更多努力来至少得到部分答案。确实，存在短期目标（利用当时可用的数据尽可能做好）和长期目标的混合。

## 9

## 9

## Active learning

## 主动学习

> No one can tell you how to do it. The technique must be learned the way I did it, by failures.
>
> John Steinbeck, Travels with Charlie

> 没有人能告诉你如何做。技术必须像我一样，通过失败来学习。
>
> John Steinbeck, 《与查理同行》

> Similarly, a responsive informant could answer questions involving non-terminals, or instead of responding 'No' could give the closest valid string.
>
> Jim Horning (Horning, 1969)

> 同样，一个反应灵敏的信息提供者可以回答涉及非终结符的问题，或者不回答 'No'，而是给出最接近的有效字符串。
>
> Jim Horning (Horning, 1969)

There are several situations where the learning algorithm can actively interact with its environment. Instead of using given data, the algorithm may be able to perform tests, create new strings, and find out how far he may be from the solution. The mathematical setting to do this is called active learning, where queries are made to an Oracle.

存在多种情况，学习算法可以主动与其环境交互。算法不使用给定数据，而是可能能够执行测试、创建新字符串，并找出自己距离解决方案有多远。这种数学环境称为主动学习，其中向 Oracle 发出查询。

In this chapter we cover positive and negative aspects of this important paradigm in grammatical inference, but also in machine learning, with again a special focus on the case of learning deterministic finite automata.

本章将涵盖语法推理以及机器学习中这一重要范式的积极和消极方面，再次特别关注学习确定性有限自动机的情况。

### 9.1 About learning with queries

### 9.1 关于带查询的学习

In Section 7.5 we introduced the model of learning from queries (or active learning) in order to produce negative results (which could then also apply to situations where we have less control over the examples) and also to find new inference algorithms in a more helpful but credible learning setting.

在第 7.5 节中，我们介绍了带查询学习（或主动学习）模型，以产生负面结果（这些结果也可应用于我们对示例控制较少的情况），并旨在在更有帮助但可信的学习环境中找到新的推理算法。

#### 9.1.1 Why learn with queries?

#### 9.1.1 为什么要进行带查询的学习？

Active learning is a paradigm first introduced with theoretical motivations but that for a number of reasons can today be considered also as a pragmatic approach.

主动学习是一种最初出于理论动机而引入的范式，但出于多种原因，今天也可以将其视为一种务实的方法。

Some of the theoretical reasons for introducing the model are:

引入该模型的一些理论原因是：

- • To propose a model sufficiently general to cover most cases, not only situations where precise questions are asked to the environment (like 'does this string belong?') but also where asking for

- • 提出一个足够通用的模型以覆盖大多数情况，不仅涵盖向环境提出精确问题的情况（例如“这个字符串是否属于？”），还涵盖请求

