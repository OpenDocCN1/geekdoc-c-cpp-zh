

![](img/95878dcde648d53d16168218a2f181c3_239_0.png)

### 定义 11.2.4
NFA $\mathcal{A} = (\Sigma, Q, \mathbb{I}, \mathbb{F}_A, \delta_N)$ 是 **具有前瞻长度 k 的确定性**，前提是对于 $Q$ 中任意两个不同的状态 $q$ 和 $q'$，要么 $q, q' \in \mathbb{I}$，要么 $q, q' \in \delta_N(p, a)$（对 $Q$ 中的某个 $p$），$q$ 和 $q'$ 都不是 k-歧义的。

换句话说，任何可能导致冲突非确定性情况的两个状态都不应是 k-歧义的。

### 示例 11.2.1
图 11.4 所示的自动机不是具有前瞻长度 1 的确定性自动机，因为 b $\in$ SUCC2(q1) 且 b $\in$ SUCC2(q3)，其中 q1, q3 $\in$ Q。但它是具有前瞻长度 2 的确定性自动机。我们可以计算 SUCC2 集合：SUCC2(q1) = {aa, bb}，SUCC2(q2) = {aa}，SUCC2(q3) = {ba}，SUCC2(q4) = {aa, ab}，SUCC2(q5) = {aa}。两种歧义情况分别出现在 q1 与 q3 之间，以及 q2 与 q5 之间。

### 定义 11.2.5
$\mathcal{A}$ 是 **k-可逆的**，当且仅当 $\mathcal{A}$ 是确定性的且 $\mathcal{A}^T$ 是具有前瞻长度 k 的确定性自动机。

也可以使用前驱集合给出另一种定义，从而无需使用逆转自动机：

### 定义 11.2.6
$\mathcal{A}$ 是 k-可逆的，当且仅当 $\mathcal{A}$ 是确定性的且
$$\forall q, q' \in \mathbb{F}_A, q \neq q' \to \text{PRED}_k(q) \cap \text{PRED}_k(q') = \emptyset,$$
$$\delta(q, a) = \delta(q', a), q \neq q' \to \text{PRED}_k(q) \cap \text{PRED}_k(q') = \emptyset.$$

### 示例 11.2.2
图 11.5 展示了一个 3-可逆自动机的情况。请注意，它不是 2-可逆的，因为 PRED2(q1) $\cap$ PRED2(q3) = {aa}，且 q2 和 q5 都是终止状态。另一方面，我们可以计算 PRED3 集合：PRED3(q1) = PRED3(q3) = $\emptyset$，PRED3(q2) = {aaa}，PRED3(q4) = {aab, abb, bab, bbb}，PRED3(q5) = {aaa, baa}。歧义情况分别出现在 q2 与 q5 之间（因为它们都是终止状态），以及在对 (q1, q2)（因为 $\delta(q1, a) = \delta(q2, a)$）和 (q4, q5)（因为 $\delta(q4, b) = \delta(q5, b)$）之间。对每个歧义对进行测试，发现前驱集的交集为空。

导致 DFA 不是 k-可逆的原因是违反了其中一条规则。

![](img/95878dcde648d53d16168218a2f181c3_240_0.png)

图 11.5. 一个 3-可逆的 DFA。

![](img/95878dcde648d53d16168218a2f181c3_240_1.png)

图 11.6. 禁止的模式，其中 |u| = k。
(a) 2 个终止状态。
(b) 2 个是某个状态的后继的状态。

### 定义 11.2.7
两个状态 q, q' 违反 k-可逆性条件，当且仅当

- 它们违反确定性条件：\(\exists q'' \in Q : q, q' \in \delta(q'', a)\)，
- 或它们违反前瞻条件：
  - \(q, q' \in F_A \land \exists u \in \Sigma^{k*} : u$ 是 q 和 q' 的 k-前驱，
  - \(\exists u \in \Sigma^k, \delta(q, a) = \delta(q', a)\) 且 u 是 q 和 q' 的 k-前驱。

我们将称这样的两个状态为违规者。

其思想是，通过长度为 k 的前瞻，能够决定下一个状态应该是什么。禁止的情况如图 11.6(a) 和 11.6(b) 所示。因此，对于每个 k 值，都存在可以由 k-可逆自动机识别的语言。

### 定义 11.2.8

\(k - \mathcal{REV}_\mathcal{G}(\Sigma)$ 是字母表 \(\Sigma$ 上所有 k-可逆自动机的类。
\(k - \mathcal{REV}_\mathcal{C}(\Sigma) = \{L(A) : A \in k - \mathcal{REV}_\mathcal{G}(\Sigma)\}\)。

应当注意，类似于 k-可测语言的情况，\(k - \mathcal{REV}_\mathcal{C}(\Sigma)$ 存在一个层次结构，并且也存在不是 k-可逆的语言（对于任何 k 值）。

## 提议 11.2.1（k-可逆语言的性质）

给定任何字母表 \(\Sigma$，

- \( k - \mathcal{REV}_{\mathcal{L}}(\Sigma) \subseteq (k+1) - \mathcal{REV}_{\mathcal{L}}(\Sigma) \)。
- 存在一个在 \(\Sigma$ 上的语言 \( L \)，使得 \(\forall k \in \mathbb{N}, L \notin k - \mathcal{REV}_{\mathcal{L}}(\Sigma)\)。

证明 首先，很明显，使用长度为 \( k + 1$ 的前瞻将允许我们识别至少与使用长度为 \( k$ 的前瞻所能识别的相同的语言。

现在，不失一般性，假设 \( a \in \Sigma$。可以验证有限语言 \(\{a^k, a^{k+1}\}\) 属于 \( k+1 - \mathcal{REV}_{\mathcal{L}}(\Sigma) \)，但 \(\{a^k, a^{k+1}\} \notin k - \mathcal{REV}_{\mathcal{L}}(\Sigma)\)。

最后，给定任何整数 \( k$，\(\{a^n : n \mod 3 \neq 0\} \notin k - \mathcal{REV}_{\mathcal{L}}(\Sigma)\)。

## 11.2.2 学习 k-可逆自动机

从文本学习 k-可逆自动机的一种方法是，以与样本完全对应的 PTA 作为起点，然后合并违反条件的状态。我们现在提出的算法的关键思想是，合并执行的顺序无关紧要！因此，该算法的工作方式就是简单地合并不符合 k-可逆性条件的状态。实际上，访问 PTA 状态的更好顺序是：广度优先顺序。算法 \( A_{k-\mathcal{REV}} \) (11.4) 跟踪违规对并将其合并，直到不再存在这样的对。在每个时刻，算法首先解决非确定性违规。合并算法（MERGE，算法 11.3）将在第 12.2.2 节中更详细地研究。

请注意，在 DFA 上测试 k-可逆性条件包括更新每个状态的 k-前驱集合。还请注意，每对状态只需检查一次。

### 算法 11.3: MERGE.

```
Input: an NFA : \(\mathcal{A} = (\Sigma, Q, \{q_i\}, \mathbb{F}_A, \delta_N), q_1, q_2 \in Q\), with \( q_2 \neq q_1 \)
Output: NFA : \(\mathcal{A} = \langle \Sigma, Q, \{q_i\}, \mathbb{F}_A, \delta_N \rangle\) in which \( q_1 \) and \( q_2 \) have been merged into \( q_1 \)
for \( q \in Q \) do
    for \( a \in \Sigma \) do
        if \( q_2 \in \delta_N(q, a) \) then \( \delta_N(q, a) \leftarrow \delta_N(q, a) \cup \{q_1\} \);
        if \( q \in \delta_N(q_2, a) \) then \( \delta_N(q_1, a) \leftarrow \delta_N(q_1, a) \cup \{q\} \)
    end
end
if \( q_2 \in \mathbb{I} \) then \( \mathbb{I} \leftarrow \mathbb{I} \cup \{q_1\} \);
if \( q_2 \in \mathbb{F}_A \) then \( \mathbb{F}_A \leftarrow \mathbb{F}_A \cup \{q_1\} \);
\( Q \leftarrow Q \setminus \{q_2\} \);
return \(\mathcal{A}\)
```

### 算法 11.4: $\mathsf{A}_{\mathsf{k}-\mathcal{REV}}$: $k$-reversible automata learning.

```
Input: $k \in \mathbb{N}$, $S$ a sample of a $k$-reversible language $L$
Output: $\mathcal{A}$, a $k$-reversible automaton recognising $S$
\(\mathcal{A} \leftarrow \text{PTA}(S)\);
repeat
  changed \(\leftarrow\) false;
  if \(\exists q, q', p \in Q, q \neq q', \exists a \in \Sigma . (q, q') \subset \delta_N(p, a)\) then
    \(\mathcal{A} \leftarrow \text{MERGE}(\mathcal{A}, q, q')\);
    changed \(\leftarrow\) true
  end
  if not(changed) and \(\exists q, q' \in F_A : \text{PRED}_k(q) \cap \text{PRED}_k(q') \neq \emptyset\) then
    \(\mathcal{A} \leftarrow \text{MERGE}(\mathcal{A}, q, q')\) ;
    changed \(\leftarrow\) true
  end
  if not(changed) and \(\exists q, q' \in Q, q \neq q', \exists a \in \Sigma : \delta_N(q, a) \cap \delta_N(q', a) \neq \emptyset \wedge \text{PRED}_k(q) \cap \text{PRED}_k(q') \neq \emptyset\) then
    \(\mathcal{A} \leftarrow \text{MERGE}(\mathcal{A}, q, q')\) ;
    changed \(\leftarrow\) true
  end
until not(changed) ;
return \(\mathcal{A}\)
```

![](img/95878dcde648d53d16168218a2f181c3_242_0.png)

图 11.7. 开始运行。

## 11.2.3 算法 $\mathsf{A}_{\mathsf{k}-\mathcal{REV}}$ 的运行示例

令 \(S = \{a, aa, abba, abbabba\}\) 且 \(k = 2$。我们首先构建前缀树接受器（图 11.7）。

然后我们可以注意到，对 \((q_{abba}, q_{abbabba})$ 是违规的：确实，这两个状态都是终止状态，并且都有 \(ba$ 作为共同前驱。因此，算法合并这两个状态，得到图 11.8 所示的自动机。

状态 \(q_{abb}\) 和 \(q_{abbabba}$ 是违规的（图 11.8）；算法将它们合并，得到图 11.9 所示的自动机。

