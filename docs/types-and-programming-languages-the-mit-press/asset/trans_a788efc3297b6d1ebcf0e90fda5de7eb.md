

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

