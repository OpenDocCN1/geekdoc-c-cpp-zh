# 第11届亚洲逻辑会议论文集：纪念张志达教授60华诞：新加坡国立大学，新加坡，2009年6月22-27日














## 前言

第 11 届亚洲逻辑会议于 2009 年 6 月 22 日至 27 日在新加坡国立大学举行。亚洲逻辑会议是数理逻辑领域的重要国际会议。从 1981 年到 2008 年，这些会议每三年举办一次，并在亚太地区国家之间轮流举办。2008 年，符号逻辑协会的东亚委员会和大洋洲委员会决定将三年周期缩短为两年。委员会还选择了 2009 年新加坡会议作为新周期的开端，以纪念崇治达教授 60 岁华诞。崇治达教授是亚洲逻辑会议系列的创始人之一，也是在亚洲建立数理逻辑的核心人物。

主要资金由新加坡国立大学科学学院、数学科学研究所和教务长办公室；符号逻辑协会；以及世界科学出版公司提供。

会议议程包括由 Klaus Ambos-Spies、Toshiyasu Arai、Bekur Baizhanov、John T. Baldwin、Rodney Downey、Ilijas Farah、Renling Jin、Iskander Sh. Kalimullin、Peter Koellner、Manuel Lerman、Menachem Magidor、Michael Rathjen、Gerald E. Sacks、Stephen G. Simpson、Theodore A. Slaman、Frank Stephan、W. Hugh Woodin 作的 17 场一小时主旨报告；以及两个并行会议中的 32 场投稿报告（每场 30 分钟）。

共有来自以下国家和地区的 85 名注册参会者：加拿大、中国、德国、印度、以色列、日本、哈萨克斯坦、新西兰、波兰、俄罗斯、韩国、西班牙、台湾、英国、美国和新加坡。

参会者受邀向本卷投稿。所有提交的论文均经过全面评审。

我们谨感谢所有协助评审提交论文的人士。

编辑
Toshiyasu Arai, Qi Feng, Byunghan Kim, Guohua Wu 和 Yue Yang

## 组织委员会

### 方案委员会

- Rodney Downey – 新西兰维多利亚大学惠灵顿分校
- Qi Feng (Chair) – 新加坡国立大学，新加坡和中国科学院，中国
- Byunghan Kim – 延世大学，韩国
- Theodore A. Slaman – 美国加州大学伯克利分校
- Akito Tsuboi – 日本筑波大学
- W. Hugh Woodin – 美国加州大学伯克利分校
- Yue Yang – 新加坡国立大学，新加坡

### 当地组织委员会

- Qi Feng – 新加坡国立大学，新加坡和中国科学院，中国
- Frank Stephan – 新加坡国立大学，新加坡
- Guohua Wu – 南洋理工大学，新加坡
- Yue Yang (Chair) – 新加坡国立大学，新加坡

## 可证明的 $\Delta^0_2$ 和弱下降链*

Toshiyasu Arai

千叶大学研究生院
日本千叶市稻生区弥生町 1-33, 263-8522
tosarai@faculty.chiba-u.ac.jp

在本短文中，我们证明，算术片段 $I\Sigma_n$ 中的一个集合可证明地是 $\Delta^0_2$ 集，当且仅当它在 Ershov 层次结构中属于 $\alpha$-r.e. 集的类 $D_{<\alpha}$ 的 $I\Sigma_n$-可证明集，其中 $\alpha < \varepsilon_0\omega_{n+1}$，且 $<\varepsilon_0$ 表示标准 $\varepsilon_0$-序。

在附录中，证明了由 Beklemishev 和 Visser 提出的限度存在规则 ($LimR$) 在推理规则嵌套应用次数增加时会变得更强。

### 1. 引言

在本文中，我们将谓词 $A$ 与其特征函数识别

$$A(x_1, ..., x_n) = \begin{cases} 0 \text{ if } A(x_1, ..., x_n) \\ 1 \text{ otherwise} \end{cases}$$

自然数 $c$ 与集合 $\{n \in \mathbb{N} : n < c\}$ 识别。

以下由 Shoenfield 提出的极限引理是可计算性理论中的经典结果。

**定理 1（极限引理）** 自然数集 $A$ 是 $\Delta^0_2$ *当且仅当* 存在一个二元（原始）递归谓词 $f : \omega \times \omega \to 2 = \{0, 1\}$，使得
\(\forall c [\lim_{w \to \infty} f(c, w) = A(c)]\)。

此外，该定理在 $B\Sigma^0_2 \subseteq I\Sigma^0_1$ 中可一致证明，参见 [4]，第 89-91 页。我们称谓词 $f$ 为 $A \in \Delta^0_2$ 的 *见证谓词*。

本文探讨了一个问题：在假设集合 $A$ 在形式（可靠）理论 T 中 *可证明地* 是 $\Delta^0_2$ 的情况下，我们能对谓词 $f$ 的收敛速度说些什么？

这是一个关于层次结构的问题。\(\Delta^0_2$ 集的类在 Ershov 层次结构中被分类，[3]。F. Stephan、Y. Yang 和 L. Yu 最近的一篇文章 [11] 是对该层次结构的可读贡献，我们将其作为标准文献参考。

Ershov 层次结构的第 \(\alpha$ 级记为 \(D_\alpha$，其中 \(\alpha$ 为可建序数的记法，\(D_\alpha$ 中的集合称为 \(\alpha$-r.e. 集。

众所周知，在由可建序数索引的层次结构问题中，\(D_\alpha$ 高度依赖于 \(\alpha$ 的记法，即，\(\alpha$ 的序数类型并不决定集合 \(D_\alpha$。出于这种依赖关系，让我们固定一个类型为 \(\alpha$ 的标准初等递归良序 \(<_\alpha$。我不想在这里讨论什么是“标准序”或“自然良序”。我们假设 EA=I\(\Delta^0_0\)+exp（初等递归算术）证明了关于序 \(<_\alpha$ 的一些代数事实。对于 \(\alpha = \epsilon_0$ 的情况，关于 \(<_{\epsilon_0}$ 所需的内容可以在例如 [10] 中找到。

在以下内容中，当不太可能引起混淆时，我们将省略 \(<_\alpha$ 中的下标 \(\alpha$。

### 定义 2 (Stephan-Yang-Yu [11])

设 \(K \in dom(<)\)，即序 < 的定义域。

自然数集 \(A$ 是相对于 < 的 \(K$-r.e. 集，当且仅当存在一个二元递归谓词 \(f$ 和一个递归函数 \(h : \omega \times \omega \to K = \{ \beta \in dom(<) : \beta < K \}$，使得

- 1. (弱下降) \(K > h(c, w) \ge h(c, w + 1)\) (1)
- 2. (下降) \(f(c, w) \neq f(c, w + 1) \to h(c, w) > h(c, w + 1)\) (2)
- 3. \(\forall c [\lim_{w \to \infty} f(c, w) = A(c)]\) (3)

粗略地说，一个集合是 \(K$-r.e. 集，如果其见证谓词的收敛性源于这样一个事实：在 \(K$ 中的弱递减函数最终必须保持不变。

现在假设我们对形式（可靠）理论 T 有证明论分析，例如，沿着标准良序 < 的跨诱导的消割。那么，结果表明，\(A$ 在 T 中可证明地是 $\Delta^0_2$ 集，当且仅当 T 证明 \(A \in D_K$ 相对于 < 对于某个 \(K \in dom(<)$ 这一事实。





虽然本文将注意力限制在一阶算术片段 T = \(I\Sigma^0_n\) 作为具体示例，其中序 < 表示类型 \(\epsilon_0\) 的标准良序，但很容易看出，我们的证明也适用于更强的理论，例如二阶算术 \(\Pi^1_1\)-CA0 和集合论片段。

在第 2 节中，证明对于每个 \(n \ge 1\)，一个集合在片段 \(I\Sigma_n\) 中可证为 \(\Delta^0_2\) 当且仅当它在类 \(D_\alpha\) 中对某个 \(\alpha <_{\epsilon_0} \omega_{1+n}\) 是 \(I\Sigma_n\)-可证的（定理 4）。

此外，任何可证的 \(\Sigma^0_2\)-函数都有一个 Skolem 函数 \(F(c) = \lim_{m \to \infty} c(F,m)\)，作为某个 \(f\) 的极限，其收敛性由序数的弱下降链保证（定理 9）。而且，2-一致性 RFN\(_{\Pi^0_2}(I\Sigma^0_n)\) 被证明在原始递归算术 PRA 上等价于：每个原始递归的序数弱下降链 \(< \omega_{1+n}\) 都有极限（定理 10）。

在第 3 节中，证明一个集合在初等递归算术 EA 中可证为 \(\Delta^0_2\) 当且仅当它在有限层的类 \(D_n\) 中是 EA-可证的（定理 11）。我们的证明似乎是赫布兰德定理的一个巧妙应用。

附录 A 包含赫布兰德定理的另一个应用。我们在 EA 上考虑 [2] 中的推理规则 \((LimR)\)，它在假设该序列几乎对所有 \(n\) 都弱递减的情况下，得出初等递归序列 \(\{h(n)\}_n\) 收敛的结论。注意 \((LimR)\) 是一个推理规则，而不是公理（句子）。

另一方面，令 \(LS_1^{(-k)}\) 表示 [5] 中的模式，即任何非空的 \(\Sigma^0_1\) k-ary 谓词都有最小元组，该元组在 \(\mathbb{N}^k\) 上的字典序中最小。

证明 \(LS_1^{(-k)}\) 等价于 \((LimR)\) 的 k-嵌套应用。在 [5] 的推论 2.11 中，证明了 \(\{LS_1^{(-k)}\}_k\) 构成一个严格层次，即 \(LS_1^{(-k+1)} \vdash Con(LS_1^{(-k)})\)。因此我们得出结论：\((LimR)\) 的 (k+1)-嵌套应用证明了 \((LimR)\) 的 k-嵌套应用的一致性。

### 2. 在 \(I\Sigma^0_n\) 中可证的 \(\Delta^0_2\)

令 LEA [EA] 表示较低初等递归算术 [初等递归算术]，它是一阶理论，在具有每个较低初等递归函数 [每个初等递归函数] 的代码（算法）的函数常量的语言中，分别。关于这些次递归函数类，参见 [8] 和 [9]。

归纳模式限制在语言的无量词公式中。理论 LEA、EA 的公理是纯全称的。

令 \( I\Sigma_n^0 \) 表示算术片段，它是 LEA 语言中的一阶理论，且归纳模式限制在 \( \Sigma_n^0 \) 公式中。这里 \( \Sigma_0^0 \) 公式是无量词公式。\( I\Sigma_0^0 \) 是 LEA 的另一个名称。

令 \( <_{\varepsilon_0} \) 表示标准的 \( \varepsilon_0 \)-序。我们假设 EA 证明了关于序 \( <_{\varepsilon_0} \) 的一些代数事实。关于 \( <_{\varepsilon_0} \) 我们需要的内容可以在例如 [10] 中找到。

在以下内容中，当不太可能引起混淆时，我们省略 \( <_{\varepsilon_0} \) 中的下标 \( \varepsilon_0 \)。

对于公式类 \( \Phi \) 和序数 \( \alpha \)，令 \( TI(\Phi, \alpha) \) 表示应用于公式 \( \varphi \in \Phi \) 的直到 \( \alpha \) 的超限归纳模式：

```
\(\forall \beta [\forall \gamma < \beta \varphi(\gamma) \rightarrow \varphi(\beta)] \rightarrow \forall \beta < \alpha \varphi(\beta).\)
```

Let

```
\(\omega_0 := 1, \omega_{1+n} := \omega^{\omega_n}.\)
```

以下是关于算术片段中受限超限归纳模式可证性的民间结果。

**定理 3** (参见，例如，[10]) 对于每个 \( n \ge 0 \)，\( I\Sigma_n^0 \vdash TI(\Pi_1^0, \alpha) \) 当且仅当 \( \alpha < \omega_{1+n} \)。

以下定理 4 表明，对于正整数 \( n \)，一个集合在 \( I\Sigma_n^0 \) 中可证为 \( \Delta_2^0 \) 当且仅当它在 Ershov 层次中类 \( D_\alpha \) 的 \( \alpha \)-r.e. 集合中对某个 \( \alpha <_{\varepsilon_0} \omega_{1+n} \) 是 \( I\Sigma_n^0 \)-可证的。而且，(弱下降) 和 (降低) 在 EA 中可证。

**定理 4** 对于正整数 \( n \)，以下对无量词 \( A, B \) 和自由变量 \( c \) 等价。

- 1. \( I\Sigma_n^0 \) 证明

```
\(\forall x \exists y A(x, y, c) \leftrightarrow \exists z \exists y \forall u B(z, u, c)\) (4)
```

- 2. 存在一个二元初等递归谓词 \( f \)、一个序数 \( K < \omega_{1+n} \) 和一个初等递归函数 \( h : \omega \times \omega \rightarrow K \)，使得

  - (a) (弱下降)

```
\(\text{EA} \vdash K > h(c, w) \ge h(c, w + 1)\)
```

  - (b) (降低)

```
\(\text{EA} \vdash f(c, w) \neq f(c, w + 1) \rightarrow h(c, w) > h(c, w + 1)\)
```

  - (c)

```
\(\text{EA} \vdash \lim_{w \to \infty} f(c, w) = 0 \rightarrow \exists z \forall y B(u, z, c)\)
\(\text{EA} \vdash \lim_{w \to \infty} f(c, w) = 1 \rightarrow \exists x \forall y \neg A(x, y, c)\)
\(I\Sigma^0_n \vdash \exists z \forall y B(u, z, c) \rightarrow \forall z \exists y A(x, y, c)\)
```

  - 其中序 < 表示标准的 \(\epsilon_0\)-序 \(<_{\epsilon_0}\)。

首先注意，根据定理 3，在 \(I\Sigma^0_n\) 中对每个小于 \(\omega_{1+n}\) 的序数都有 \(\Sigma^0_1\)-最小化。因此 \(\exists \alpha < \epsilon_0 K[\alpha = \min_{<\epsilon_0} \{ \beta : \exists w [\beta = h(c, w)]\}]\)。选取一个 \(w\) 使得最小的 \(\alpha = h(c, w)\)。假设 EA（更不用说 \(I\Sigma^0_n\)）证明了 (弱下降) 和 (降低)，则有 \(I\Sigma^0_n \vdash \forall u \geq w [f(c, u) = f(c, w)]\)。

因此在 \(I\Sigma^0_n\) 中证明了对谓词 \(f\) 的收敛。此外 \(I\Sigma^0_n \vdash \forall z \exists y A(x, y, c) \leftrightarrow \lim_{w \to \infty} f(c, w) = 0\)。

逆命题由以下归约定理 5 得出。该定理表明，如果 \(\Sigma^0_2\)-公式的析取 \(\exists x \forall y \neg A(x, y, c) \lor \exists z \forall y B(u, z, c)\) 在 \(I\Sigma^0_n\) 中可证，那么可以构造一个初等递归谓词 \(f\)，其极限告诉我们哪个析取式为真。\(f\) 的收敛性由序数 \(< \omega_{1+n}\) 中的下降函数 \(h\) 保证。而且这些都在 EA 中可证。

假设 \(f(\cdot)\) 的收敛性（在 \(I\Sigma^0_n\) 中可证），这是 \(\Sigma^0_2\) 集到 \(\Delta^0_2\) 集的经典归约性质的可证版本。关键在于 \(\Delta^0_2\) 集 \(\{ c : \lim_{w \to \infty} f(c, w) = 0 \}\) 位于 Ershov 层次的层级 \(D_{<\omega_{1+n}}\) 中，在 \(I\Sigma^0_n\) 中得到证明。

### 定理 5 (归约性质)

令 \(n \geq 1\)。

假设对于无量词 \(A, B\)，\(I\Sigma^0_n \vdash \exists x \forall y \neg A(x, y, c) \lor \exists z \forall y B(u, z, c)\)。那么存在一个初等递归谓词 \(f\)、一个序数 \(K < \omega_{1+n}\) 和一个初等递归函数 \(h\)，使得

- 1. (弱下降)

```
\(\text{EA} \vdash K > h(c, w) \geq h(c, w + 1)\)
```

- 2. (降低)

```
\(\text{EA} \vdash f(c, w) \neq f(c, w + 1) \rightarrow h(c, w) > h(c, w + 1)\)
```

- 3. (归约)

```
\(\text{EA} \vdash \lim_{w \to \infty} f(c, w) = 0 \rightarrow \exists x \forall y B(z, x, u, c)\)
\(\text{EA} \vdash \lim_{w \to \infty} f(c, w) = 1 \rightarrow \exists x \forall y \neg A(x, y, c)\)
```

在以下内容中，给定 \(\exists x \forall y \neg A(x, y, c) \lor \exists x \forall y B(z, x, u, c)\) 的 \(I\Sigma^0_n\)-证明，让我们构造一个谓词 \(f\)、一个序数 \(K < \omega_{1+n}\) 和一个函数 \(h\)，使其满足 (弱下降)、(降低) 和 (归约)。

令 \(p(x, y, c)\) 表示谓词

\(A((x)_0, (y)_0, c) \rightarrow B((x)_1, (y)_1, c)\)

的特征函数。

其中 \((x)_i\) (\(i = 0, 1\)) 表示配对函数的投影。

那么

\(\exists x \forall y [p(x, y, c) = 0]\)

在 \(I\Sigma^0_n\) 中可证。

### 2.1. 无限推导

在以下内容中，让我们考虑一侧 sequent 演算中的（有限或无限）推导。给定 \(I\Sigma^0_n\) 中 \(\exists x \forall y [p(x, y, c) = 0]\) 的有限推导，首先部分消去切断推理，以得到同一公式的推导，其中任何切断公式都是 \(\Sigma^0_n\)。

接下来将推导嵌入到句子

\(\exists x \forall y [p(x, y, \bar{c}) = 0]\)

的无限推导中，带有第 \(c\) 个数字 \(\bar{c}\)。然后消去切断推理，以得到同一 sequent 的无切断推导 \(P_c\)。通常 \(P_c\) 的深度被一个序数 \(K < \omega_{1+n}\) 一致地界定，即 \(vd(P_c) < K\)。

在推导 \(P_c\) 中，初始 sequent 为

(Int) \(\Gamma, E\)

用于真方程 \(E\)。方程 \(E\) 被称为初始 sequent 的主公式。

在以下内容中，我们将闭项 \(t\) 与其值 \(n = \text{val}(t)\) 的数字 \(\bar{n}\) 识别。

注意，LEA 中闭项的值和方程的真值是初等递归可计算的。初始 sequent 被视为具有空前提（上 sequent）和空侧公式列表的推理规则。





The inference rules are \((\exists), (\forall)\), and the repetition rule \((Rep)\). These are standard ones.

$$
\frac{\Gamma, B(\bar{n})}{\Gamma, \exists x B(x)} (\exists) ; \dots \frac{\Gamma, B(\bar{n})}{\Gamma, \forall x B(x)} \cdots (n \in \omega) (\forall) ; \frac{\Gamma}{\Gamma} (Rep)
$$

where \(\exists x B(x)\) in the \((\exists)\) and \(\forall x B(x)\) in the \((\forall)\) are the *main formula* of the inference, and \(B(\bar{n})\) are side formulas of the inferences. The inference \((Rep)\) has no main nor side formulas.

Our infinitary derivations are equipped with additional information as in [6].

### Definition 6

An *infinitary derivation* is a sextuple

$$
D = (T, Seq, Rule, Mfml, Sfml, ord)
$$

which enjoys the following conditions. The naked tree of \(D\) is denoted \(T = T(D)\).

- 1. \(T \subseteq {}^{<\omega}\omega\) is a tree with its root \(\emptyset\) such that \(a * \langle n \rangle \in T \& m < n \Rightarrow a * \langle n \rangle \in T\).
- 2. \(Seq(a)\) for \(a \in T\) denotes the sequent situated at the node \(a\). If \(Seq(a)\) is a sequent \(\Gamma\), then it is denoted \(a : \Gamma\).
- 3. \(Rule(a)\) for \(a \in T\) denotes the name of the inference rule with its lower sequent \(Seq(a)\).
- 4. \(Mfml(a)\) for \(a \in T\) denotes the *main formula* of the inference rule \(Rule(a)\). When \(Rule(a) = (Rep)\), then \(Mfml(a) = \emptyset\).
- 5. \(Sfml(a * \langle n \rangle)\) for \(a * \langle n \rangle \in T\) denotes the *side formula* of the inference rule \(Rule(a)\), which is in the \(n\)-th upper sequent, i.e., \(Sfml(a * \langle n \rangle) \in Seq(a * \langle n \rangle)\). When \(Rule(a) = (Rep), (Int)\), then \(Sfml(a * \langle n \rangle) = \emptyset\).
- 6. \(ord(a)\) for \(a \in T\) denotes the ordinal \(<_{\epsilon_0} K\) attached to \(a\).
- 7. The sextuple \((T, Seq, Rule, Mfml, Sfml, ord)\) has to be locally correct with respect to inference rules of the infinitary calculus and for being well founded tree \(T\).

In a derivation each inference rule except \((Int)\) receives the following nodes:

$$
\frac{a * \langle 0 \rangle : \Gamma, B(\bar{n})}{a : \Gamma, \exists x B(x)} (\exists) ; \dots \frac{a * \langle n \rangle : \Gamma, B(\bar{n})}{a : \Gamma, \forall x B(x)} \cdots (n \in \omega) (\forall) ; \frac{a * \langle 0 \rangle : \Gamma}{a : \Gamma} (Rep)
$$

The ordinals \(ord_c(a)\) in the inference \((\forall)\)

$$
\frac{\cdots \quad a * (n) : \Gamma, B(\bar{n}) \quad \cdots (n \in \omega)}{a : \Gamma, \forall x B(x)} (\forall)
$$

enjoys

$$
ord_c(a) > ord_c(a * (n)) = ord_c(a * (m)) \tag{5}
$$

for any \(n, m\).

As in [6] we see that the function \(c \mapsto P_c\) is elementary recursive. We denote \(P_c = (T_c, Seq_c, Rule_c, Mfml_c, Sfml_c, ord_c)\).

### 2.2. Searching witnesses of \(\Sigma^0_2\) in derivations

Let us define a tracing function \(\sigma(c, t) \in T_c = T(P_c)\).

The function \(\{\sigma(c, w)\}_w\) indicates the trail in the proof tree \(T_c\) in which we go through in searching a witness \(x_a\) of \(\exists x \forall y[p(x, y, \bar{c}) = 0]\), and verifying \(\forall y[p(x_a, y, \bar{c}) = 0]\).

- 1. \(\sigma(c, 0) = \emptyset\)(root).

In what follows let \(a = \sigma(c, w)\).

- 2. Until \(Seq_c(a)\) is an upper sequent of an \((\forall)\), go to the leftmost branch:

$$
\sigma(c, w + 1) = a * \langle 0 \rangle.
$$

For example

$$
\frac{a * \langle 0 \rangle : \Gamma, \exists x \forall y[p(x, y, \bar{c}) = 0], \forall y[p(x_a, y, \bar{c}) = 0]}{a : \Gamma, \exists x \forall y[p(x, y, \bar{c}) = 0]} (\exists)
$$

- 3. The case when \(Rule_c(b) = (\forall)\) with \(a = b * \langle n \rangle\). Namely \(Seq_c(a)\) is the \(n\)-th upper sequent of an \((\forall)\).

$$
\frac{\cdots \quad a : \Gamma, p(x_a, y_a, \bar{c}) = 0 \quad \cdots}{\Gamma, \forall y[p(x_a, y, \bar{c}) = 0]} (\forall)
$$

\(x_a, y_a\) are closed terms.

- (a) If \(p(x_a, y_a, \bar{c}) = 0\) is a TRUE equation, \(\sigma(c, w + 1) = a \oplus 1\), the next right to the \(a\):

$$
\frac{\sigma(c, w) : \Gamma, p(x_a, y_a, \bar{c}) = 0 \quad \sigma(c, w + 1) : \Gamma, p(x_a, y_a + 1, \bar{c}) = 0}{\Gamma, \forall y[p(x_a, y, \bar{c}) = 0]} (\forall)
$$

where for an \(a = (a_0, \dots, a_{n-2}, a_{n-1}) \in {}^{<\omega}\omega\)

$$
a \oplus 1 = (a_0, \dots, a_{n-2}, a_{n-1} + 1)
$$

if \(lh(a) = n > 0\). \(\emptyset \oplus 1\) is defined to be \(\emptyset\).

- (b) Otherwise \(\sigma(c, w + 1) = a * \langle 0 \rangle\), i.e., go to the leftmost branch from \(a\).

$$
\frac{\sigma(c, w + 1) : \Delta \quad \cdots \quad \sigma(c, w) : \Gamma, p(x_a, y_a, \bar{c}) = 0 \quad \cdots}{\Gamma, \forall y[p(x_a, y, \bar{c}) = 0]} (\forall)
$$

It is easy to see that the function \((c, w) \mapsto \sigma(c, w)\) is elementary recursive since \(\max(\{(\sigma(c, w))_i ; i < lh(\sigma(c, w))\} \cup \{lh(\sigma(c, w))\}) \le w\).

Once \(\sigma(c, w)\) is on an \((\forall)\), the tracing function goes through the upper sequents as long as the equations \(p(x_a, y_a, \bar{c}) = 0\) is TRUE.

It is intuitively clear that after a finite number of steps, the sequence \(\{\sigma(c, w)\}_w\) goes through the upper sequents of an \((\forall)\).

$$
\frac{\sigma(c, w_0) : \Gamma, p(x_a, 0, \bar{c}) = 0 \quad \cdots \quad \sigma(c, w_0 + y) : \Gamma, p(x_a, y, \bar{c}) = 0 \quad \cdots \quad (\forall)}{\Gamma, \forall y[p(x_a, y, \bar{c}) = 0]}
$$

since \(\forall y[p(x_a, y, \bar{c}) = 0]\) is true for an \(x_a\). We will know at the limit fact, i.e., for \(x = (x_a)_0\) and \(z = (x_a)_1\)

$$
\exists y A(\bar{x}, y, \bar{c}) \to \forall u B(\bar{z}, u, \bar{c})
$$

is true.

Now let us define an elementary recursive predicate \(f\) as follows.

- 1. \(f(c, 0) = 1\).
- 2. Alternate values \(f(c, w + 1) = 1 - f(c, w)\) if \(Seq_\forall(\sigma(c, w + 1))\) is an upper sequent of an inference other than \((\forall)\).
- 3. Suppose \(Seq_\forall(\sigma(c, w + 1))\) is the \(n\)-th upper sequent of an \((\forall)\), and \(\sigma(c, w + 1) = b * \langle n \rangle\).

$$
\frac{\cdots \quad b * \langle n \rangle : \Gamma, A(x_b, \langle \bar{n}, 0 \rangle, \bar{c}) \to B(z_b, \langle \bar{n}, 1 \rangle, \bar{c}) \quad \cdots}{b : \Gamma, \forall y, u[A(x_b, y, \bar{c}) \to B(z_b, u, \bar{c})]} (\forall)
$$

\(f(c, w + 1) = 0\) iff \(A(x_b, n, \langle n \rangle_0, \bar{c}) \to B(z_b, \langle n \rangle_1, \bar{c})\) is true, and the following condition holds:

$$
\exists k \le n [A(x_b, \langle \bar{k}, 0 \rangle, \bar{c})]
$$

Namely

$$
f(c, w + 1) = 0 \Leftrightarrow [A(x_b, (n)_0, \bar{c}) \rightarrow B(z_b, (n)_1, \bar{c})] \& \exists k \le n [A(x_b, (\bar{k})_0, \bar{c})]
$$

Suppose \(\sigma(c, w)\) is on an \((\forall)\). Until a witness \(k\) such that \(A(x_b, (\bar{k})_0, \bar{c})\) is found, \(f(c, w) = 1 (w < k)\). After a witness \(k\) has been found, \(f(c, w) = 0 (w \ge k)\) as long as \(A(x_b, (\bar{n})_0, \bar{c}) \rightarrow B(z_b, (\bar{n})_1, \bar{c})\) is true.

Therefore if the tracing function \(\sigma(c, w)\) goes through the upper sequents of the \((\forall)\), then either \(\lim_{w \to \infty} f(c, w) = 1\) and \(\forall y \neg A(x_b, y, \bar{c})\), or \(\lim_{w \to \infty} f(c, w) = 0\) and \(\forall u B(z_b, u, \bar{c})\).

### Proposition 7

- 1. Suppose that \(b * (n) = \sigma(c, w + 1)\) and \(Seq_b(b * (n))\) is the \(n\)-th upper sequent of an inference \((\forall)\). Then \(\{f(c, u) : \sigma(c, u) = b * (m), m \le n\}\) changes the values at most twice. Moreover if \(f(c, u) = 0\) and \(f(c, v) = 1\) for some \(u < v \le w + 1\), then \(v = w + 1\) and \(\sigma(c, v + 1) = \sigma(c, v) * (0)\), i.e., \(Seq_b(\sigma(c, v))\) is the last upper sequent of the inference \((\forall)\) in the tracing function \(\sigma\).
- 2. (Reduction)

$$
\text{EA} \vdash \lim_{w \to \infty} f(c, w) = 0 \rightarrow \exists z \forall u B(z, u, c)
$$

$$
\text{EA} \vdash \lim_{w \to \infty} f(c, w) = 1 \rightarrow \exists z \forall y \neg A(x, y, c)
$$

Proof. Recall that an inference rule \((\forall)\) in \(P_c\) is of the form:

$$
\frac{\dots \quad b * (n) : \Gamma, p(x_{b*(n)}, \bar{n}, \bar{c}) = 0 \quad \dots}{b : \Gamma, \forall y [p(x_b, y, \bar{c}) = 0]} (\forall)
$$

where

$$
p(x_{b*(n)}, \bar{n}, \bar{c}) = 0 + [A((x)_{b*(n)_0}, (\bar{n})_0, \bar{c}) \rightarrow B((x)_{b*(n)_1}, (\bar{n})_1, \bar{c})]
$$

Let \(u\) be such that \(\sigma(c, u) = b * (m)\) with an \(m \le n\). Then by the definition of the tracing function \(\sigma\), we have for \(m < n p(x_{b*(m)}, \bar{m}, \bar{c}) = 0\), i.e.,

$$
A((x_{b*(m)})_0, (\bar{m})_0, \bar{c}) \rightarrow B((x_{b*(m)})_1, (\bar{m})_1, \bar{c}).
$$

Suppose there exists a \(u \le w + 1\) such that \(f(c, u) = 0\), and let \(u\) denote the minimal such one.

Then for any \(v\) with \(u \le v < w + 1\), we have \(f(c, v) = 0\). Therefore if \(f(c, v) = 1\) for a \(v > u\), it must be the case \(v = w + 1\). This means that for



取 \( k \le n - 1 \) 使得 \( (k)_0 = (n)_0 \)

\( A((x_b)_0, (k)_0, c) \wedge \neg B((x_b)_1, (n)_1, c). \)

故 \( p(x_b, n, c) \neq 0 \)，且 \( \sigma(c, v+1) = \sigma(c, v) * (0). \)

接下来定义 \( h \) 如下。

1. \( h(c, 0) = 3 \cdot ord_c(\emptyset). \)

在下文中，令 \( a = \sigma(c, w+1) \)，并设 \( Seq_c(a) \) 为推理 \( Rule_c(b) \) 的一个上位 sequent，其中 \( a = b * \langle n \rangle \).

2. \( Rule_c(b) \) 为除 \( (\forall) \) 以外的推理规则的情况。

\( h(c, w+1) := 3 \cdot ord_c(\sigma(c, w+1)). \)

根据命题 7.1，我们知道 \( f(c, u) \) 在 \( (\forall) \) 的上位 sequent 中最多改变两次值。

3. \( n=0 \) 且 \( Rule_c(b) = (\forall) \) 的情况。

\( h(c, w+1) := 3 \cdot ord_c(\sigma(c, w+1)) + 2. \)

4. \( n > 0 \) 且 \( Rule_c(b) = (\forall) \) 的情况。

\( \frac{\dots b * \langle n \rangle : \Gamma, A(x_b, (\bar{n})_0, \bar{c}) \rightarrow B(z_b, (\bar{n})_1, \bar{c}) \dots}{b : \Gamma, \forall y, u[A(x_b, y, \bar{c}) \rightarrow B(z_b, u, \bar{c})]} (\forall) \)

由 (5) 得

\( ord_c(\sigma(c, w)) = ord_c(\sigma(c, w+1)). \)

(a) \( f(c, w+1) = f(c, w) \) 的情况。

\( h(c, w+1) := h(c, w). \)

其中 \( \sigma(c, w+1) = \sigma(c, w) \oplus 1. \)

(b) \( f(c, w) = 1 \& f(c, w+1) = 0 \) 的情况。

则 \( \sigma(c, w+1) = \sigma(c, w) \oplus 1 \) 且 \( n = \min\{k : A(x_b, (\bar{k})_0, \bar{c})\}. \)

令

\( h(c, w+1) := 3 \cdot ord_c(\sigma(c, w+1)) + 1. \)

(c) \( f(c, w) = 0 \& f(c, w+1) = 1 \) 的情况。

这意味着 \( A(x_b, (\bar{n})_0, \bar{c}) \rightarrow B(z_b, (\bar{n})_1, \bar{c}) \) 为假，且 \( \sigma(c, w+2) = \sigma(c, w+1) * (0). \)

\( h(c, w+1) := 3 \cdot ord_c(\sigma(c, w+1)). \)

显然 \( h \) 是初等递归的。

### 命题 8

(弱下降) EA \(\vdash 3K > h(c, w) \ge h(c, w+1)\)

(降低) EA \(\vdash f(c, w) \neq f(c, w+1) \to h(c, w) > h(c, w+1)\)

### 证明.

(弱下降) 显而易见。

考虑 \(\sigma(c, w+1) = a\) 且 \(Seq_c(a)\) 为推理 \(Rule_c(b) = (\forall)\) 的一个上位 sequent，其中 \(a = b * \langle n \rangle\) 的情况。)

若 \(n=0\)，则

\(h(c, w+1) = 3 \cdot ord_c(\sigma(c, w+1)) + 2 < 3 \cdot ord_c(\sigma(c, w)) \le h(c, w)\)

因为 \(Seq_c(\sigma(c, w))\) 是 \(Seq_c(a)\) 的下位 sequent，其中 \(b = \sigma(c, w)\)。

假设 \(n > 0\)。利用命题 7.1 可知 \(h(c, w+1) \in \{3 \cdot ord_c(\sigma(c, w+1)) + i : i < 3\}\)。

此外，若 \(\sigma(c, w+2) = \sigma(c, w+1) * \langle 0 \rangle\)，则

\(h(c, w+1) \ge 3 \cdot ord_c(\sigma(c, w+1)) > 3 \cdot ord_c(\sigma(c, w+1)) + 2 \ge h(c, w+2)\).

这完成了定理 5 和 4 的证明。

### 2.3. 可证的 \(\Sigma^0_2\)-函数

若对无量词 \(B\)，\(\exists z \forall u B(z, u, c)\) 可证，则我们可以找到一个见证 \(z = \lim_{w \to \infty} f(c, w)\)，作为某个 \(f\) 的极限，其收敛性由序数的弱下降链保证。

### 定理 9

假设对无量词 \(B\)，\(I\Sigma^0_n \vdash \exists z \forall u B(z, u, c)\)。则存在初等递归函数 \(f, h\) 和一个序数 \(K < \omega_{1+n}\)，使得

- 1. (弱下降) EA \(\vdash K > h(c, w) \ge h(c, w+1)\)
- 2. (降低) EA \(\vdash f(c, w) \neq f(c, w+1) \to h(c, w) > h(c, w+1)\)
- 3. EA \(\vdash \lim_{w \to \infty} f(c, w) = z \to \forall u B(z, u, c)\)

### 证明.

如同在定理 5 的证明中，让我们定义一个追踪函数 \(\sigma\)。\(\sigma(c,w)\) 沿最左分支直到一个 (\(\forall\))。\(\sigma(c,w)\) 经过 (\(\forall\)) 的上位 sequent，只要侧公式 \(B(z_a, \bar{n}, \bar{c})\) 为真。若发现一个为假的侧公式 \(B(z_a, \bar{n}, \bar{c})\)，则丢弃 \(z_a\) 并沿最左分支继续。

现在 \(h\) 由 \(h(c,w) := ord_c(\sigma(c,w))\) 定义。\(f\) 显然地定义。若 \(Seq(\sigma(c,w))\) 是带有侧公式 \(B(z_a, \bar{n}, \bar{c})\) 的 (\(\forall\)) 的上位 sequent，则 \(f(c,w) = z_a\)。否则 \(f(c,w)\) 任意，例如 \(f(c,w) = 0\)。

众所周知，1-一致性 RFN\(_{IG}(\text{I}\Sigma_n^0)\) 在原始递归算术 PRA 上等价于：不存在小于 \(\omega_{1+n}\) 的原始递归序数下降链。

### 定理 10 (另见 [1] 以获取算术 2-一致性的另一种形式。)

2-一致性 RFN\(_{IG}(\text{I}\Sigma_n^0)\) 在 PRA 上等价于：每个小于 \(\omega_{1+n}\) 的原始递归弱下降序数链都有极限，或者等价地：对于任何小于 \(\omega_{1+n}\) 的原始递归序数序列 \(\{h(c,w)\}_w\)，最小序数 \(\min_{<_{z_0}}\{h(c,w) : w \in \omega\}\) 存在。

### 证明.

在 PRA 上，RFN\(_{IG}(\text{I}\Sigma_n^0)\) 蕴含最小序数 \(\min_{<_{z_0}}\{h(c,w) < \omega_{1+n} : w \in \omega\}\) 的存在，因为 \(\alpha = \min_{<_{z_0}}\{\beta : \exists w[\beta = h(c,w)]\}\) 是一个 \(\Sigma_2^0\)-公式。

反之，定义 \(f(c,w) < 2\) 如下：

- 1. \(c\) 不是一个 \(\Sigma_2^0\)-句子的 \(\text{I}\Sigma_n^0\)-证明的哥德数：则对任意 \(w\)，\(f(c,w) = 0\)。
- 2. \(c\) 是一个 \(\Sigma_2^0\)-句子 \(\exists z \forall u B_c(z,u)\) 的 \(\text{I}\Sigma_n^0\)-证明的哥德数：\(f(c,w)\) 如定理 9 中所定义，用于 \(\exists z \forall u B_c(z,u)\) 的无割无穷推导 \(P_c\)。注意 \(f\) 不是初等的，因为它涉及谓词逻辑的割消去。

还令 \(h(c,w) := ord_c(\sigma(c,w))\)。则

- 1. (弱下降) PRA \(\vdash \omega_{1+n} > h(c,w) \ge h(c,w+1)\)
- 2. (降低) PRA \(\vdash f(c,w) \neq f(c,w+1) \to h(c, w) > h(c, w+1)\)
- 3. PRA \(\vdash \lim_{w \to \infty} f(c, w) = 0 \to \text{Prov}_{I\Sigma_n^0}(c, [\exists z \forall y u B_c(z, u)]) \to \exists z \forall y u B_c(z, u)\)

因此

PRA \(\vdash \forall c [\exists w \forall u \ge w \{h(c, u) = h(c, w)\} \to \exists \ell \{ \lim_{w \to \infty} f(c, w) = \ell \}]\)

且

PRA \(\vdash \forall c \exists \ell [\lim_{w \to \infty} f(c, w) = \ell \to \text{RFN}_{I\Sigma_n^0}(I\Sigma_n^0)]\).

### 3. EA 中可证的 \(\Delta^0_2\)

在本节中，我们考虑 EA 中可证的 \(\Delta^0_2\)-集。

下面的定理 11 表明，一个集在 EA 中可证为 \(\Delta^0_2\) 当且仅当它在 EA 中可证地属于埃尔肖夫层次中某个有限层的类 \(D_n\)。有限层 \(\{D_n : n < \omega\}\) 被称为差（或布尔）层次，根据 H. Putnam 的一个结果（[7] 中的定理 2），一个集在 EA 中可证为 \(\Delta^0_2\) 当且仅当它在 EA 中可证地等价于 \(\Sigma^0_1\)-公式的布尔组合。这回答了 L. Beklemishev 的一个问题。

### 定理 11.

对于无量词 A、B 和自由变量 c，以下等价。

- 1. EA 证明
  \(\forall x \exists y A(x, y, c) \leftrightarrow \exists z \forall u B(z, u, c)\) (4)
- 2. 存在一个二元初等递归谓词 $f\)、一个自然数 \(K < \omega\) 和一个初等递归函数 \(h : \omega \times \omega \to K\)，使得
  - (a) (弱下降)
  - EA \(\vdash K > h(c, w) \ge h(c, w + 1)\)
  - (b) (降低)
  - EA \(\vdash f(c, w) \neq f(c, w + 1) \to h(c, w) > h(c, w + 1)\)
  - (c) (归约)
  - EA \(\vdash \lim_{w \to \infty} f(c, w) = 0 \to \exists z \forall u B(z, u, c)\)
  - EA \(\vdash \lim_{w \to \infty} f(c, w) = 1 \to \exists z \forall y \neg A(x, y, c)\)
  - EA \(\vdash \exists z \forall u B(z, u, c) \to \forall x \exists y A(x, y, c)\)
  - 对于 \(\omega\) 上的通常序 $<$。

### 证明.

假设 EA 对自然数 \(K\) 证明了 (弱下降) 和 (降低)。则 EA 也证明了 \(f\) 的收敛性：

$$ \text{EA} \vdash \exists l \lim_{w \to \infty} f(c, w) = \ell, $$

(归约) 蕴含

$$ \text{EA} \vdash \forall x \exists y A(x, y, c) \leftrightarrow \lim_{w \to \infty} f(c, w) = 0. $$

反之，假设 EA 证明 (4)。那么 \(\exists \forall\)-公式

$$ \exists x \exists z \forall y \forall z [A(x, y, c) \to B(z, u, c)]. $$

根据赫布兰德定理，存在变量列表 \(\{a_i, b_i : i \le r\}\) 和项列表 \(\{t_i, s_i : i \le r\}\)，使得

$$ \{A(t_i, a_i, c) \to B(s_i, b_i, c) : i \le r\} \quad (6) $$

在 EA 中可证，且出现在 \(t_i, s_i\) 中的变量除了参数 \(c\) 之外，都在 \(a_j, b_j\) (\(j < i\)) 中。

为简化起见，考虑 \(r = 1\) 的情况。则有

$$ \text{EA} \vdash \neg A(t_0, a_0, c) \lor B(s_0, b_0, c) \lor \neg A(t_1(a_0, b_0), a_1, c) \lor B(s_1(a_0, b_0), b_1, c) \quad (7) $$

令 \(f\) 表示初等递归谓词

$$ f(c, w) := \begin{cases} 0 & [t_0 \le w \land \exists y \le w A(t_0, y, c)] \land \{s_0 \le w \land \forall u \le w B(s_0, u, c)\} \lor \\ & [\exists a_0, b_0 \le w A(t_0, a_0, c) \land \neg B(s_0, b_0, c) \land \\ & \exists a_1 \le w A(t_1(a_0, b_0), a_1, c) \land \forall b_1 \le w B(s_1(a_0, b_0), b_1, c)\} \\ 1 & \text{otherwise} \end{cases} $$

对于数

$$ K := 1 + 2r + 2(= 5 \text{ if } r = 1), $$

令 \(h : \omega \times \omega \to K\) 表示初等递归函数

$$ h(c, 0) = K - 1 $$

且

$$ h(c, w + 1) := \begin{cases} h(c, w) & \text{if } f(c, w + 1) = f(c, w) \\ h(c, w) - 1 & \text{if } f(c, w + 1) \neq f(c, w) \end{cases} $$

### 引理 12

EA 证明了 (弱下降)、(降低) 和 (归约) 的事实。





证明。在 EA 中论证。(弱下降) 显而易见。

假设

$$ \lim_{w \to u} f(c, w) = \ell $$

对某个 \(\ell = 0, 1\)。

由 (4) 可知，要么 \(\exists z \forall u B(z, u, c)\)，要么 \(\exists x \forall y \neg A(x, y, c)\)。首先考虑 \(\exists z \forall u B(z, u, c)\) 的情况。则 \(\forall z \exists y \neg A(x, y, c)\)。故由 (7) 可知，要么 \(\forall b_0 B(s_0, b_0, c)\)，要么 \(\forall b_1 B(s_1(a_0, b_0), b_1, c)\)，其中 \(a_0, b_0\) 满足 \(A(t_0, a_0, c) \wedge \neg B(s_0, b_0, c)\)。

若 \(\forall b_0 B(s_0, b_0, c)\)，则对任意 \(w \ge \max\{t_0, s_0, y_0\}\) 有 \(f(c, w) = 0\)，其中 \(y_0 = \mu y . A(t_0, y, c)\)。故 \(\ell = 0\)。而且，当 \(w < \max\{t_0, s_0, y_0\}\) 时 \(f(c, w) = 1\)。

接下来假设 \(\forall b_1 B(s_1(a_0, b_0), b_1, c)\)，其中 \(a_0, b_0\) 为使 \(A(t_0, a_0, c) \wedge \neg B(s_0, b_0, c)\) 成立的最小值。令 \(a_1\) 表示使 \(A(t_1(a_0, b_0), a_1, c)\) 成立的最小 \(a_1\)。则对任意 \(w \ge \max\{a_0, b_0, a_1\}\) 有 \(f(c, w) = 0\)，故 \(\ell = 0\)。

现在考虑 \(w < \max\{a_0, b_0, a_1\}\)。则 \(f(c, w) = 0\) 当且仅当 \(\max\{t_0, s_0, a_0\} \le w < b_0\)。因此 \(\lambda w . f(c, w)\) 最多改变三次其值（当 \(\max\{t_0, s_0, a_0\} < b_0 < a_1\) 时）。

接下来考虑 \(\exists y \forall x \neg A(x, y, c)\) 的情况。则 \(\forall z \exists u \neg B(z, u, c)\)。若 \(\forall a_0 \neg A(t_0, a_0, c)\)，则对任意 \(w\) 有 \(f(c, w) = 1\)；若 \(\forall a_1 \neg A(t_1(a_0, b_0), a_1, c)\)，其中 \(a_0, b_0, b_1\) 为使 \(A(t_0, a_0, c) \wedge \neg B(s_0, b_0, c)\) 且 \(\neg B(s_1(a_0, b_0), b_1, c)\) 成立的最小值，则对任意 \(w \ge \max\{b_0, b_1\}\) 有 \(f(c, w) = 1\)。故 \(\ell = 1\)。

最后假设 \(\forall a_1 \neg A(t_1(a_0, b_0), a_1, c)\)，并考虑 \(w < \max\{b_0, b_1\}\)。则 \(f(c, w) = 0\) 当且仅当 \(\max\{t_0, s_0, a_0\} \le w < b_0\)。因此，在这种情况下 \(\lambda w . f(c, w)\) 最多改变两次其值。

在任何情况下，(reduction) 已被证明，且对任意 \(c\)，\(\lambda w . f(c, w)\) 最多改变 \(1 + 2r = 3\) 次（当 \(r = 1\) 时），即，

$$ \forall (w_0 < w_1 < \cdots < w_{1+2r}) \exists i \le 1 + 2r [f(c, w_i) = f(c, w_i + 1)]. $$

故 (lowering) 得证。

利用 H. Putnam 的结果（[7] 中的定理 2）和引理 12 得出

### 定理 13 假设 EA 证明

$$ \forall x \exists y A(x, y, c) \leftrightarrow \exists z \forall u B(z, u, c) $$

对无量词 \(A, B\) 成立。

则在 EA 中，\(\exists z \forall u B(z, u, c)\) 等价于 \(\Sigma^0_1\)-公式的布尔组合。

证明。（参见 [7]）。令 \(r\) 如 (6) 中所示。定义 \(\Sigma^0_1\) 公式 \(Y_k(c) (k \le 1+2r)\) 和 \(N_k(c)\) 为

\( Y_k(c) : \Leftrightarrow \exists w (w_0 < w_1 < \dots < w_{k-1}) \forall i < k [f(c, w_i) \neq f(c, w_i + 1) \wedge f(c, w_{k-1}) = 0] \)
\( N_k(c) : \Leftrightarrow \exists w (w_0 < w_1 < \dots < w_{k-1}) \forall i < k [f(c, w_i) \neq f(c, w_i + 1) \wedge f(c, w_{k-1}) = 1] \)

对 \(k > 0\)，且 \(Y_0(c) : \Leftrightarrow f(c, 0) = 0, N_0(c) : \Leftrightarrow f(c, 0) = 1\)。还令 \(N_{2r+2}(c) : \Leftrightarrow 0 = 1\)。

则 EA 证明

\( \exists z \forall u B(z, u, c) \leftrightarrow \bigvee \{ Y_k(c) \wedge \neg N_{k+1}(c) : k \le 1 + 2r \} \)。

如同定理 9、10 中所示，我们得到以下定理。

### 定理 14 假设 EA \( \vdash \exists z \forall u B(z, u, c) \) 对无量词 \(B\) 成立。则存在初等递归函数 \(f, h\) 和自然数 \(K < \omega\) 使得

- (弱下降) EA \( \vdash K > h(c, w) \ge h(c, w + 1) \)
- (降低) EA \( \vdash f(c, w) \neq f(c, w + 1) \rightarrow h(c, w) > h(c, w + 1) \)
- EA \( \vdash \lim_{w \to \infty} f(c, w) = z \rightarrow \forall u B(z, u, c) \)

### 定理 15 2-一致性 RFN\(_{\Pi_2^0}\)(EA) 在 PRA 中等价于：每个自然数 < \omega 的原始递归弱下降链都有极限，或者等价于：对于任何自然数 < \omega 的原始递归序列 \( \{h(c, w)\}_w \)，最小数 \( \min_w \{h(c, w) < w : w \in \omega \} \) 存在。

### 注记。

显然，定理 11、13 和 14 对 EA 的任何纯全称扩展都成立，例如 EA+CON(EA)、PRA。

### A. 嵌套极限存在规则

附录中的每个片段都是初等递归算术 EA 的扩展。

在 [2] 中，Beklemishev 和 Visser 给出了 \(I\Sigma^0_1\) 的 \(\Sigma^0_2\)-后果的优雅公理化，用于极限存在原则的推理规则 \((LimR)\)：

\(\frac{\exists m \forall n \ge m h(n+1) \le h(n)}{\exists m \forall n \ge m h(n) = h(m)} (LimR)\)

而且，未嵌套的 \((LimR)\) 应用被证明等价于 \(I\Pi_1\)（在 EA 上）。

这让我们想起 [5] 中另一种 \(I\Sigma^0_0\) 的 \(\Sigma^0_2\)-后果的公理化。即 \(I\Sigma^0_1\) 是 \(L\Sigma^{1}_{(-\infty)} = \bigcup_k L\Sigma^{(-k)}_1\) 的 \(\Sigma^0_1\) 保守扩展，其中 \(L\Sigma^{(k)}_1\) 表示模式

\(\exists x_1 \dots \exists x_k \theta(x_1, \dots, x_k) \rightarrow\)
\(\exists x_1 \dots \exists x_k \wedge_{i=1}^k [\exists \vec{y} \theta(x_1, \dots, x_i, \vec{y}) \wedge \forall z < x_i \forall \vec{y} \neg \theta(x_1, \dots, x_{i-1}, z, \vec{y})]\)

对无参数的 \(\theta \in \Sigma^0_0\)。

例如 \(L\Sigma^{(-1)}_1 = \text{EA}\) 且 \(L\Sigma^{(-1)}_1 = L\Sigma^{(-1)}_1 = \Pi\Pi_1\)。

在本附录中，我们表明 \(L\Sigma^{(k)}_1\) 等价于 \((LimR)\) 的 \(k\)-层嵌套应用。具体来说，令 \((LimR)^{(k)} \vdash\) 表示在 \((LimR)\) 的 \(k\)-层嵌套应用中的可导性：\((LimR)^{(0)} \vdash\) 无非是 EA \(\vdash\)，且如果 \((LimR)^{(k)} \vdash \exists m \forall n \ge m h(n+1) \le h(n)\)，则 \((LimR)^{(k+1)} \vdash \exists m \forall n \ge m h(n) = h(m)\)。

### 定理 16 \((LimR)^{(k)} \vdash \varphi \Leftrightarrow L\Sigma^{(k)}_1 \vdash \varphi\) 对任意 \(\varphi\) 成立。

这通过对 \(k\) 进行归纳来证明。证明是通过对 [2] 中证明的轻微修改得到的。

首先考虑

\((LimR)^{(k)} \vdash L\Sigma^{(-k)}_1\)。

令 \(<^{(k)}\) (\(k \ge 1\)) 表示自然数 \(k\)-元组上的字典序。同时，\((x_1, \dots, x_k)\) 表示 \(k\)-元组的初等递归双射编码及其逆 \((n)_i\) (\(1 \le i \le k\))。在以下内容中，上标 \((k)\) 被省略。

那么 \(L\Sigma^{(-k)}_1\) 表示：如果存在满足 \(\varphi(x) \equiv \theta((x)_1, \dots, (x)_k)\) 的 \(x\)，则存在关于 \(<^{(k)}\) 的这样最小的 \(x\)。

我们可以假设 EA 证明

\(\exists i [\forall j \neq i (x_j = y_j) \wedge x_i < y_i] \to \langle x_1, \dots, x_k \rangle < \langle y_1, \dots, y_k \rangle\) (8)

现在给定一个无参数的 \(\Delta^0_1\)-公式 \(\varphi(x_1, \dots, x_k, x_{k+1})\)，我们想要证明 \(LS_1^{(k)}\) 且 \(\theta \equiv \exists x_{k+1} \varphi\)。

如同 [2] 中一样，一些初等函数 \(g_1, g, h, h'\) 依次定义如下。

\(g_1(n) = \begin{cases} n & \text{若 } \forall y \le n \neg \varphi((y)_1, \dots, (y)_k, (y)_{k+1}) \\ \langle (y)_1, \dots, (y)_k \rangle \text{ 否则，其中 } y = \mu y \le n \varphi((y)_1, \dots, (y)_k, (y)_{k+1}) \end{cases}\)

\(g(n) = \begin{cases} \langle (n)_1, \dots, (n)_k \rangle & \text{若 } \exists u \le (n)_{k+1} \varphi((n)_1, \dots, (n)_k, u) \\ g_1(n) & \text{否则} \end{cases}\)

\(h(0) = g(0)\) 且

\(h(n+1) = \begin{cases} g(n+1) & \text{若 } \forall m, k \le n (k \neq m \to g(k) \neq g(m)) \\ g(n+1) & \text{若 } \exists m \le n (g(n+1) = g(m)) \text{ 且 } g(n+1) <^{(k)} h(n) \\ h(n) & \text{否则} \end{cases}\)

观察到 \(h(n) \le \max\{g(m) : m \le n\}\)，故 \(h\) 是初等的。

\(h'(x) = \begin{cases} h(x) & \text{若 } \exists m \le x \varphi((n)_1, \dots, (n)_k, (n)_{k+1}) \\ 0 & \text{否则} \end{cases}\)

则 EA 证明 \(h'\) 最终关于 \(<^{(k)}\) 单调递减：\(\exists m \forall n \ge m h'(n+1) <^{(k)} h'(n)\)。因此 \(h'_1(n) = (h'(n))_1\) 最终单调递减。故在 (LimR^{(1)}) 中有 \(\exists y_1 [y_1 = \lim_{x \to \infty} h'_1(x)]\)。

这反过来意味着 \(\langle (h'(n))_2, \dots, (h'(n))_k \rangle\) 最终关于 \(<^{(k-1)}\) 单调递减。因此 \(h'_2(n) = (h'(n))_2\) 在 (LimR^{(1)}) 中可证明地最终单调递减。故在 (LimR^{(2)}) 中有 \(\exists y_2 [y_2 = \lim_{x \to \infty} h'_2(x)]\)，依此类推。因此在 (LimR^{(k)}) 中有 \(\exists y [y = \lim_{x \to \infty} h'(x)]\)。

现在假设 \(\exists x_1 \dots \exists x_{k+1} \theta(x_1, \dots, x_k, x_{k+1})\)，我们如同 [2] 中一样看到 \(y = \lim_{x \to \infty} h'(x) = \lim_{x \to \infty} h(x)\)，且极限 \(y\) 是关于字典序 \(<^{(k)}\) 的 \(\{(x_1, \dots, x_k) : \exists x_{k+1} \theta(x_1, \dots, x_k, x_{k+1})\}\) 的最小值，如所期望。

接下来假设由归纳假设得

\(LS_1^{(k)} \vdash \exists m \forall n \ge m h(n+1) \le h(n)\)。

我们需要证明

\(LS_1^{(k+1)} \vdash \exists m \forall n \ge m h(n) = h(m)\)。





为简化起见，考虑 k = 1 的情况，并假设 EA 证明了

```
{ ∃x1φ1(x1) → ∃x1[φ1(x1) ∧ ∀z < x1 ¬φ1(z)] } ∧
{ ∃x2φ2(x2) → ∃x2[φ2(x2) ∧ ∀z < x2 ¬φ2(z)] }
→ ∃m ∀n ≥ m h(n + 1) ≤ h(n)
```

令 φi(xi) ≡ ∃θiθi(xi, y)。

根据赫布兰德定理，存在一系列项 m0(a1, a2, b1, b2), m1(x0, a1, a2, b1, b2), m2(x0, x1, a1, a2, b1, b2), ..., mk(x0, ..., xk-1, a1, a2, b1, b2)，使得以下析取式在 EA 中可证：

```
{ ∃x1φ1(x1) ∧ ¬θ1(a1, b1) ∨ ∃z < a1 φ1(z) } ∨
{ ∃x2φ2(x2) ∧ ¬θ2(a2, b2) ∨ ∃z < a2 φ2(z) } ∨
(x0 ≥ m0(a1, a2, b1, b2) → h(x0) ≥ h(x0 + 1)) ∨
(x1 ≥ m1(x0, a1, a2, b1, b2) → h(x1) ≥ h(x1 + 1)) ∨
...
(xk ≥ mk(x0, ..., xk-1, a1, a2, b1, b2) → h(xk) ≥ h(xk + 1))
```

首先假设 ∃x1φ1(x1) ∧ ∃x2φ2(x2)，并选取一个最小的 a = (a1, a2)，使得 φ1(a1) ∧ φ2(a2) 且 ∀b < a¬[(φ1(b1)) ∧ φ2(b2)]。然后从 (8) 我们看到对于 i = 1, 2，∀z < a1¬φ1(z)。

现在令

```
y0 = μy1[∃b1, b2 ∃x0 ≥ m0(a1, a2, b1, b2){θ1(a1, b1) ∧ θ2(a2, b2) ∧ h(x0) = y0}]
```

根据 LEΣ1^(2)。

如果对于某些 b1, b2 且 θ1(a1, b1) ∧ θ2(a2, b2)，∀x0 ≥ m0(a1, a2, b1, b2)(h(x0) ≥ h(x0 + 1))，则 y0 = limx→∞ h(x)。

否则令

```
y1 = μy1[∃b1, b2 ∃x0 ≥ m0(a1, a2, b1, b2) ∃x1 ≥ m1(x0, a1, a2, b1, b2)
(θ1(a1, b1) ∧ θ2(a2, b2) ∧ h(x0) < h(x0 + 1) ∧ h(x1) = y1)]
```

如果对于某些 b1, b2 且 θ1(a1, b1) ∧ θ2(a2, b2)，以及一个 x0 ≥ m0(a1, a2, b1, b2)，∀x1 ≥ m1(x0, a1, a2, b1, b2)(h(x1) ≥ h(x1 + 1))，则 y1 = limx→∞ h(x)，以此类推。

如果 ¬∃x1φ1(x1)，则在 (9) 中用 0 替换 a1, b1。

## 参考文献

- [1] T. Arai 和 G. Mints，逻辑证明的扩展范式定理，Theor. Comp. Sci. 232 (2000), 121-132.

- [2] L. D. Beklemishev 和 A. Visser，初等算术中的极限存在原理及理论的 $\Sigma^0_1$-后果，Ann. Pure Appl. Logic 136(2005), 66-74.

- [3] Y. I. Ershov，某集合层次 II，Algebra i Logika 7(1968), 15-47.

- [4] P. Hájek 和 P. Pudlák，一阶算术的元数学，Springer, 1993.

- [5] R. Kaye, J. Paris 和 C. Dimitracopoulos，无参数归纳模式，Jour. Symb. Logic 53(1988), 1082-1097.

- [6] G.E. Mints，超限推导的有限研究，载于：证明理论选集 (Bibliopolis, Napoli, 1992) 17-72.

- [7] H. Putnam，试误谓词及对 Mostowski 问题的解，Jour. Symb. Logic 30(1965), 51-57.

- [8] H. E. Rose，次递归：函数与层次。Oxford Logic Guides 9, Oxford University Press 1984.

- [9] Th. Skolem，可枚举集上若干定理的证明。Notre Dame J. of Formal Logic 3, 65-74 (1962).

- [10] R. Sommer，皮亚诺算术中的超限归纳，Ann. Pure Appl. Logic 76 (1995), 231-289.

- [11] F. Stephan, Y. Yang 和 L. Yu，图灵度与 Ershov 层次，载于：T. Arai, J. Brendle, C. T. Chong, R. Downey, Q. Feng, H. Kikyo 和 H. Ono (编)，第 10 届亚洲逻辑会议论文集，2009，World Scientific, Singapore, pp. 300-321.

## AMALGAMATION, ABSOLUTENESS, AND CATEGORICITY

John T. Baldwin*
芝加哥伊利诺伊大学

我们描述了 \( L_{\omega_1, \omega} \) 中关于分类性的主要结果，并将其置于抽象初等类更一般工作的背景下。特别是，我们说明了高维 amalgamation 的作用，并勾勒出 ZFC 弱扩展在证明中的作用。我们阐述了将问题转化为研究一阶理论原子模型的方法。我们提供了 \( L_{\omega_1, \omega} \) 完备句子 amalgamation 失败的一个简单例子。我们证明了 \( L_{\omega_1, \omega} \) 模型理论中各种概念绝对性的一些基本结果，并在此背景下公开了 \( \aleph_1 \)-分类性绝对性的问题。基于此分析，我们证明了定理：可数模型的类，其自同构群承认完备左不变度量，是 \( \Pi^1_1 \) 但不是 \( \Sigma^1_1 \)。

无穷逻辑的研究始于 20 世纪 20 年代。我们在此主要关注 Shelah 在该领域使用稳定性理论方法的工作（始于 [She75]）。在前四个部分中，我们将这项工作置于抽象初等类（aec）的更广泛背景下，但不在此发展该学科。所讨论的主要结果，即 Shelah 对 \( L_{\omega_1, \omega} \) 的分类性转移定理，明确使用了 GCH 的弱形式。这引发了关于无穷模型论中基本概念绝对性的问题。第 5-7 节及由 David Marker 撰写的附录描述了可满足性、完备性、\( \omega \)-稳定性和卓越性等基本概念的复杂性，因此也描述了它们的绝对性。¹ 我们提出了由 Laskowski 以这种尖锐方式提出的 \( \aleph_1 \)-分类性绝对性问题。并且，从不可扩展模型的模型论刻画中，我们推导出摘要中关于自同构群复杂性的定理。此处第 1-4 节报告的大部分结果归功于 Shelah；对 [Bal09] 的众多引用旨在提供统一的阐述。我不知道第 5 节的结果在任何地方发表过。这些技术是标准的。我们的主要目标是为这些材料提供参考；但原子类与 \( L_{\omega_1, \omega} \) 句子之间各种概念复杂性的区别似乎是一个新的观察。第 6 节的结果是新的但简单的。

*本文是新加坡所作报告的综合，以及后来的演讲，包括 2009 年的 Mittag-Leffler 研究所和 2010 年的 CRM Barcelona。它反映了我在 Mittag-Leffler 逗留期间与集合论者的讨论，以及与巴塞罗那 Infinity 项目成员的讨论。作者谨感谢 John Templeton 基金会通过项目 #11532 "Myriad Aspects of Infinity" 提供的支持，该项目于 2009-2011 年在西班牙 Bellaterra 的 Centre de Recerca Matemàtica 举办。Baldwin 部分得到 NSF-DMS0600841 的支持。¹David Marker 部分得到国家科学基金会拨款 DMS-0653484 的支持。

### 1. 宇宙是宽阔的还是深邃的

Shelah 做出了如下粗略猜想：令 \(K\) 成为一个合理的模型类。

要么对于某个 \(\lambda\)，存在基数为 \(\lambda\) 的许多模型，要么存在任意大基数的模型。

我们的比喻需要一些解释。“宇宙”也许应该是“每个宇宙”；宇宙是指特定类中的所有模型。此外，我们采用“或”的包含意义。当然，存在既宽阔又深邃的类（例如稠密线性序）。也许，将 narrow 理解为每个基数中只有少数模型，这句格言更好地表述为：狭窄的宇宙是深邃的。事实证明，这个问题很大程度上取决于“reasonable”的选择。它似乎也对集合论公理的选择敏感。为了给出猜想的精确表述，我们需要指定“many”和“reasonable class”的概念。一般来说，“many”应表示 \(2^\lambda\)；但在已证明的重要案例中，它略小一些。

如常见情况，该领域存在一些简化假设，专家们已将其内化，但对其他逻辑学家来说却掩盖了问题。我们试图解释其中一些简化，并勾勒一些主要结果。

一些历史背景将有助于澄清问题。20 世纪 60 年代，大量模型论研究集中在一阶逻辑和无穷逻辑的一般性质上。许多结果似乎严重依赖于 ZFC 的扩展。例如，Keisler 证明两个结构初等等价当且仅当它们具有同构超幂，以及 Chang 证明两个基数转移，都需要 GCH。一般来说，即使是饱和模型的存在也依赖于 GCH。Shelah 从 Keisler 的定理中去除了集合论假设。但是，各种两个基数转移版本被证明需要 GCH，甚至大基数假设。参见 [CK73]。

稳定性理论的发明从根本上重塑了模型论学科。例如，对于稳定性层次中的各种类，在 ZFC 中确切地表征在哪些基数中存在饱和模型是简单直接的。对于表现最好的理论，答案是：所有基数。此外，对于可数稳定理论，Shelah 和 Lachlan 独立地表明两个基数转移 be-



在 ZFC 中，任意两个基数之间的关系成立。此外，一阶稳定性理论的基本概念是绝对的。

对于一阶逻辑，我们的指导问题是平凡的。如果一个理论有无穷模型，那么它就有任意大的模型。对于不满足向上 Löwenheim-Skolem 定理的逻辑中的理论，这个问题是有趣的。抽象初等类（Abstract Elementary Class，AEC）的概念为分析此类类提供了一个通用框架。但如我们在下一节所示，在这种情况下猜想是平凡错误的。在 ZFC 中找到没有高于 $\aleph_1$ 的模型但却是 $\aleph_1$-分类的 AEC 的例子（示例 2.1）并不太困难 [She90a, Bal09]。并且在 $L_{\omega_1, \omega}(Q)$ 中，通过 Martin 公理，存在 $\aleph_1$-分类句子且没有基数大于 $2^{\aleph_0}$ 的模型是一致的。但这些句子在 $2^{\aleph_0}$ 中有许多模型。在本说明中，我们描述了如何针对 $L_{\omega_1, \omega}$ 在目标问题上取得重大进展。它们使用 ZFC 的扩展，但相当温和；下面的缩写指的是“弱连续统假设”和“非常弱连续统假设”：

WGCH：基数指数是一个递增函数。
VWGCH：基数指数在 $\aleph_\omega$ 以下是一个递增函数。
这留给我们两个更精确的问题。

- 1. $L_{\omega_1, \omega}$ 的猜想证明（参见第 4 节）是否真的需要 VWGCH？
- 2. 对于 AEC，猜想是否“最终为真”？

核心数学的大部分研究要么研究基数至多为连续统的特定结构的性质，要么提出完全与基数无关的断言。例如，如果群中的每个元素都有阶二，那么该群是阿贝尔群。模型理论，尤其是无穷模型理论，允许研究与基数相关的“结构性质”，例如：模型的存在性、稳定性谱、模型的数量以及分解的存在性。通常，这些性质可以与全局条件相关联，例如存在一个“好的”依赖性概念。

### 2. 抽象初等类

我们首先讨论抽象初等类的概念。示例表明，对于我们的目标问题来说，这个类过于宽泛，不够“合理”。但在这个一般设置中可以证明一些积极结果；这种普遍性通过避免依赖偶然的句法特征，更清晰地暴露了论证所需的内容。

抽象初等类 $(K, \prec_K)$ 是固定语言 $\tau$ 的结构集合，满足以下条件，其中 $A \prec_K B$ 特别意味着 $A$ 是 $B$ 的子结构，

- 1. 如果 $A, B, C \in K$，$A \prec_K C$，$B \prec_K C$ 且 $A \subseteq B$，则 $A \prec_K B$；
- 2. 在 $\prec_K$-嵌入下的直极限封闭；
- 3. 向下 Löwenheim-Skolem。如果 $A \subset B$ 且 $B \in K$，则存在 $A'$ 使得 $A \subseteq A' \prec_K B$ 且 $|A'| \le |A| + LS(K)$。

不变量 LS(K) 是该类的一个关键性质。良序类满足其他公理（以及端扩展），但不是 AEC。

两个简单的例子是：一阶类和 $L_{\omega_1, \omega}$-类；$L(Q)$ 类的 Löwenheim-Skolem 数为 $\aleph_1$。对于第二种情况，必须小心 $\prec_K$ 的定义——作为 $L(Q)$-初等子模型是不够的（链的并集可以使 $(Qx)\phi(x)$ 变为真，即使它在链上是假的）。

AEC 的概念已被 Kirby 用范畴论重新诠释：“抽象初等范畴” [Kir08]，以及 Lieberman：“作为可及范畴的 AEC” [Lie]。

很容易看出，仅 AEC 对一般猜想来说是一个太弱的条件。

示例 2.1 以初始段作为 $\prec_K$ 的基数类型至多为 $\aleph_1$ 的良序类是一个具有 $\aleph_1$ 个可数模型的 AEC。它是 $\aleph_1$-分类的，并满足 amalgamation 和 joint embedding，但不是 $\omega$-Galois 稳定的 [Kue08]。而且实际上不存在基数为 $\aleph_2$ 的模型。因此，这个宇宙既不宽也不深。

让我们澄清在这种情况下 amalgamation 属性的具体含义。这里的箭头表示抽象初等类中的态射；要求某些映射为包含的各种加强是众所周知的。

定义 2.2 类 $K$ 满足 amalgamation 属性，如果对于任何 $A, M, N \in K$ 的情况：

![](img/0e6b25c8c4acc56dcba39ab52af8f5e2_33_0.png)

存在一个 \(N_1 \in K\) 使得

![](img/0e6b25c8c4acc56dcba39ab52af8f5e2_33_1.png)

注意，我们要求基结构 \(A\) 在 \(K\) 中；这有时被称为“模型 amalgamation”。要求对任意子结构 \(A\) 进行 amalgamation 是一个更强的条件，对于 Zilber 的伪指数域 [Zil04] 等重要自然例子会失败。在齐次模型理论中有大量工作，其中假设了更强的齐次性条件。

Amalgamation 的存在性对 AEC 以及任何无穷逻辑的研究来说都是一个绝对根本的问题。在一阶逻辑中，很容易证明对于完备理论，amalgamation 总是对以 \(\prec\) 为初等扩展的模型成立。如果 \(T\) 允许消去量词，那么它对模型的任意子集也成立。以下是 $L_{\omega_1, \omega}$ 的一个完备句子失败的基本示例。

**示例 2.3** 设 \(T\) 为带有二元关系符号 \(\{E_i : i < \omega\}\) 的一阶理论，它断言 \(E_i\) 是具有二元分割的无限多个逐级细化的等价关系。

使用 \(L_{\omega_1, \omega}\)，给定等价关系的交集 \(E_\infty\) 等价关系是可定义的。添加两个一元谓词（蓝色和红色）以及无穷公理

- 1. 每个 \(E_\infty\)-类包含无限多个元素。
- 2. 一个 \(E_\infty\)-类中的每个元素是红色的，或者每个元素是蓝色的。
- 3. 蓝色和红色将 \(E_\infty$-类划分为路径自然线性序的稠密和非稠密子集。

现在很容易检查这些公理是 $\aleph_0$-分类的但失败 amalgamation（因为一条新路径可能是红色或蓝色）。

我们在本文中引入抽象初等类的概念，以便陈述一个完全一般的结果，该结果可以在 [She09a] 的 I.3.8 或 [She83b, Bal09] 中找到。

### 定理 2.4 (WGCH) 假设 $\lambda \ge LS(K)$ 且 $K$ 是 $\lambda$-分类的。如果 amalgamation 在 $\lambda$ 处失败，那么 $K$ 中有 $2^{\lambda^+}$ 个基数为 $\lambda^+$ 的模型。

与抽象初等类研究中许多依赖额外模型论假设集合的其他结果不同，这个结果是关于 _所有_ AEC 的。此外，该命题的变体在所阐述的主要结果证明中反复出现。该论证使用弱钻石，主要是组合性的；它直接从 AEC 的定义出发。该结果在 $MA + \neg CH$ 下失败。[She87, She09a] 中给出了一个例子，[Bal09] 中给出了一个更简单的例子。它是一个 AEC（甚至由 $L(Q)$ 中的理论给出），在 $\aleph_0$ 处失败 amalgamation，但在强制扩展中变为 $\aleph_1$-分类。但是否存在这样的 $L_{\omega_1, \omega}$ 例子仍然是一个开放问题。简单的例子 ([BK909]) 表明分类性是定理 2.4 的必要条件。这对主要证明的结构有根本性影响。因此，我们必须转向完备句子并在 $\aleph_0$ 处获得分类性。Shelah 在 [She09a] 中通过框架的方法的一种策略是通过限制到 AEC 的子类（例如 $\lambda$-饱和模型）来规避分类性困难。

Amalgamation 在 AEC 研究中起着根本作用。由 Shelah [She99] 开创，并由 Grossberg、VanDieren 和 Lessmann 在一系列论文（例如 [GV06]）中高度发展的一条研究路线，假设存在任意大的模型、joint embedding 和 amalgamation；在强模型论假设下，结果在 ZFC 中得到证明。这项工作的详细情况及其对已发表论文的完整参考文献出现在 [Bal09] 的第二部分。在本文中，我们专注于 $L_{\omega_1, \omega}$ 的早期工作，由于逻辑是固定的，这更具体一些。但在另一种意义上，它更一般。与其假设 amalgamation，不如说表明 amalgamation 的失败会创造宽度。对于窄类，既证明了 amalgamation 也证明了大模型的存在性；这使得集合论困难显现出来。Hyttinen 和 Kesala 关于 finitary AEC（例如 [HK07]）的工作继续了假设任意大模型和 amalgamation 的方案。但是，更强的模型论假设导致了几何稳定性理论的发展。[She09a] 探讨了 AEC 研究的几个进一步方向。该书的导论概述了该领域并解释了 Shelah 的观点。[She09a] 中阐述的框架方法为从一个或多个连续不可数基数的分类性构建更大模型的问题提供了一种方法；他试图避免在 $L_{\omega_1, \omega}$ 中从 $\aleph_0$ 和 $\aleph_1$ 开始简化工作的紧致性痕迹。在其他论文中，Shelah（例如 [She01]）在假设大基数公理下考虑了最终分类性的一般问题。





### 3. 从 $L_{\omega_1, \omega}$ 到一阶逻辑

我们首先将问题从无穷逻辑转化为对一阶理论特定模型子类的研究。这样就避免了为 $L_{\omega_1, \omega}$ 的每个片段开发每个句法概念（例如类型）的新符号的干扰。更微妙的是，出于技术原因，我们需要限制在 $L_{\omega_1, \omega}$ 的完整句子上。（这种对完整句子的限制在一阶情况下是自动的，但其合法性在无穷逻辑中仅在某些情况下得到证明。）

### 定义 3.1
对于 $L_{\omega_1, \omega}$ 的一个片段 $\Delta$，如果对于每个 $\Delta$-句子 $\phi$，$T \vdash \phi$ 或 $T \vdash \neg \phi$，则称 $\Delta$-理论 $T$ 为 $\Delta$-完备。当 $\Delta = L_{\omega_1, \omega}$ 时，我们可以直接写完备。

### 定义 3.2
- 1. 一阶理论的一个模型 M 称为原子模型，如果 M 中的每个有限序列在空集上实现一个主类型——即由单个公式生成的类型。
- 2. 原子类是一个 aec，由完备一阶理论 T 的原子模型组成，以初等子模型作为强子模型的概念。M 是 T 的一个大饱和模型；它通常不是原子模型。集合 $A \subset M$ 称为原子集，如果 A 中的每个有限序列在空集上实现一个主类型——即由单个公式生成的类型。

在 $L_{\omega_1, \omega}$ 中研究范畴性（至少在 $\aleph_1$ 及以上）可以转化为对一阶理论原子模型的研究。这并非平凡。该论证始于20世纪60年代初的一个基本结果。

### 定理 3.3 (Chang/Lopez-Escobar)
设 $\phi$ 是可计数语言 $\tau$ 中 $L_{\omega_1, \omega}$ 的一个句子。那么存在扩展 $\tau$ 的可计数语言 $\tau'$、一个一阶 $\tau'$-理论 $T$ 和一个可计数的 $\tau'$-类型集合 $\Gamma$，使得归约是从省略 $\Gamma$ 的 $T$ 的模型到 $\phi$ 的模型的双射。

证明是直接的。例如，对于任何形式为 $\wedge_{i<\omega} \phi_i$ 的公式 $\psi$，向语言中添加一个新的谓词符号 $R_\psi(x)$。理论 $T$ 将包含 $\phi$ 的每个子公式 $\psi$ 的句子：

$$
(\forall x)[R_\psi(x) \rightarrow \phi_i(x)]
$$

对于 $i < \omega$，并省略类型 $p = \{\neg R_\psi(x)\} \cup \{\phi_i : i < \omega\}$。在 $\theta$ 的归纳定义的其他步骤中也有类似的要求。

因此，我们限制于省略类型族 $\Gamma$ 的理论的模型，但这些模型可能实现一些非主类型。Shelah 观察到，如果 $T$ 只有可计数多个类型，那么对语言的类似扩展会给出一个 $T'$，使得所需的解释通过省略 *所有* 非主类型来获得。

也就是说，研究对象是 $T'$ 的原子模型。这一进一步的约简在技术上很重要。特别是，它蕴含 $\omega$-范畴性。

但是，为什么我们可以假设与 $\theta$ 相关的 $T$ 在空集上只有可计数多个类型？我们需要一些定义来给出解释。

### 定义 3.4
固定一个句子 $\phi \in L_{\omega_1, \omega}$，并令 $\Delta$ 为包含 $\phi$ 的 $L_{\omega_1, \omega}$ 的一个可计数片段。

- 1. 一个 $\tau$-结构 $M$ 称为 $\Delta$-小，如果 $M$ 只实现可计数多个 $\Delta$-类型（在空集上）。
- 2. 一个 $L_{\omega_1, \omega}$-句子 $\phi$ 称为 $\Delta$-小，如果存在空集上的一组可计数的完备 $\Delta$-类型 $X$，并且每个模型实现 $X$ 的某个子集。

'small' 意味着 $\Delta = L_{\omega_1, \omega}$

很容易看出，如果 $M$ 是小的，那么 $M$ 满足一个完备句子。如果 $\phi$ 是小的，那么 Scott 对可计数模型的论证可以推广，存在一个完备句子 $\psi_\phi$，使得：$\phi \land \psi_\phi$ 有一个可计数模型。因此 $\psi_\phi$ 蕴含 $\phi$。但 $\psi_\phi$ 通常不是唯一的。例如，$\phi$ 可能只是代数闭域的公理。$\psi_\phi$ 的两种选择是素域的 Scott 句子和超越度为 $\aleph_0$ 的模型的 Scott 句子。只有第二个有一个不可计数模型。

如果 $\phi$ 是 $\aleph_1$-范畴性的，我们可以对 $\psi_\phi$ 做出适当的选择。选择中有两个要素。

### 定理 3.5 (Shelah)
如果 $\phi$ 有一个不可计数模型 $M$，该模型对每个可计数 $\Delta$ 都是 $\Delta$-小的，且 $\phi$ 是 $\aleph_1$-范畴性的，那么 $\phi$ 被一个具有基数 $\aleph_1$ 模型的完备句子 $\psi$ 蕴含。

该结果最早出现在 [She83a]。[Bal09] 中复述了该结果；在 [Bal07] 中，我们改编了该论证，以给出 Makkai（通过可接受集合论获得）的一个结果的模型论证明，即 Vaught 猜想的一个反例不是 $\aleph_1$-范畴性的。Shelah 论证的关键是诉诸 $L_{\omega_1, \omega}$ 中良序不可定义性。

第二步是要求对于每个可计数片段 $\Delta$，空集上只有可计数多个 $\Delta$-类型。如果 $\phi$ 有任意大的模型，使用 Ehrenfeucht-Mostowski 模型这很容易。但如果不是，唯一已知的论证来自 $\aleph_1$ 中的少数模型，并依赖于 Keisler [Kei71] 的一个微妙论证（另见 [Bal09] 的附录 C。）

### 定理 3.6 (Keisler)
如果 $\phi$ 有少于 $2^{\aleph_1}$ 个基数为 $\aleph_1$ 的模型，那么 $\phi$ 的每个模型对每个可计数 $\Delta$ 都是 $\Delta$-小的。

现在定理 3.5 和 3.6 立即得出。

### 定理 3.7 [Shelah]
如果 $\phi$ 有少于 $2^{\aleph_0}$ 个基数为 $\aleph_1$ 的模型，那么存在一个完备句子 $\psi$，使得 $\psi$ 蕴含 $\phi$ 且 $\psi$ 有一个不可计数模型。特别是，如果 $\phi$ 是 $\aleph_1$-范畴性的，那么存在 $\aleph_1$ 中模型的 Scott 句子，即 $\aleph_1$ 中的模型是小的。因此，一个原子类 $K$ 与 $\phi$ 相关联。

很容易构造一个句子 $\phi$，使得没有任何完成具有不可计数模型，即没有任何不可计数模型是小的。令 $\tau$ 包含 $n < \omega$ 的二元关系 $E_n$。令 $\phi$ 断言 $E_n$ 是具有二元分裂的精细等价关系。并且不存在两个不同的点对于所有 $n$ 都是 $E_n$ 等价。并添加一个可计数常数集合 $A$，这些常数实现一组稠密的路径。现在，每个不可计数模型在 $A$ 上实现不可计数多个不同的类型。

我们有以下问题，如果 $\kappa > \aleph_1$ 则该问题尚未解决。

### 问题 3.8
如果 $\phi$ 是 $\kappa$-范畴性的，那么 $\kappa$ 中的模型必须是小的吗？

因此，为了技术工作，我们将考虑一阶理论的原子模型类。我们的类型记法将是通常的一阶记法——但我们必须定义一个受限的 Stone 空间。

### 定义 3.9
设 $A$ 为一个原子集；$S_{at}(A)$ 是 $p \in S(A)$ 的集合，使得如果 $\alpha \in \mathbb{M}$ 实现 $p$，则 $A\alpha$ 是原子的。

这里 $\mathbb{M}$ 是环境理论 $T$ 的怪兽模型；在有趣的情况下它不是原子的。并且，与某个基数集合中范畴性句子相关的原子类的怪兽模型的存在是一个主要项目。（这源自卓越性。在定理 4.3 之后，我们看到在 V=GCH 下，直到 $\aleph_\omega$ 的范畴性是充分的。）

### 定义 3.10
如果对于 $K$ 中每个基数为 $\lambda$ 的模型 $M$（因此必然是原子的），$|S_{at}(M)| = \lambda$，则称 $K$ 为 $\lambda$-稳定。

坚持 $M$ 必须是一个模型是至关重要的。伪指数域、阿贝尔簇的覆盖以及 Marcus 和 Julia Knight 的基本示例等有趣的例子都是 $\omega$-稳定的，但具有可计数集合 $A$ 且 $|S_{at}(A)| > \aleph_0$。

与一阶情况相比，稍微困难一些，可以得到：



### 定理 3.11
对于原子模型的一个类 $K$，$\omega$-稳定意味着对于所有 $\kappa$ 都是 $\kappa$-稳定。

模型理论的一个基本结果是莫利证明：一个 $\aleph_1$-范畴的一阶理论是 $\omega$-稳定的。这个论证以多种方式依赖于紧致性定理。关键思想是在基数为 $\aleph_1$ 的良序上构造一个 Ehrenfeucht-Mostowski 模型。这样的模型在任何可数子模型上只实现可数多个类型。但是，该模型的存在依赖于 Ehrenfeucht-Mostowski 定理证明中的紧致性论证。此外，这仅与 $\omega$-稳定性矛盾，因为融合允许从一个在 $\aleph_0$ 中具有不可数多个类型的模型 $M_0$ 构造出一个 $M_0$ 的初等扩展 $M_1$，其基数为 $\aleph_1$ 并实现所有这些类型。而且，一阶情况下的融合再次是紧致性的结果。在 $L_{\omega_1, \omega}$ 中，Keisler 和 Shelah 的工作规避了紧致性的使用——但代价是集合论假设。

### 定理 3.12 (Keisler-Shelah)
设 $K$ 为可数一阶理论的原子模型类。如果 $K$ 是 $\aleph_1$-范畴的且 $2^{\aleph_0} < 2^{\aleph_1}$，则 $K$ 是 $\omega$-稳定的。

该证明直接使用 WCH，并通过“唯一完全一般结果”使用弱菱形。也就是说，从 $\omega$-稳定性的融合失败中得到一个基数为 $\aleph_1$ 的模型，它对可数模型 $M$ 的 $S_{at}(M)$ 实现了不可数多个类型。对 $M$ 的元素命名会产生一个在空集上具有不可数多个类型的理论。因此，根据定理 3.6，新理论在 $\aleph_1$ 中有 $2^{\aleph_1}$ 个模型，（由于 $2^{\aleph_0} < 2^{\aleph_1}$）原始理论也是如此。CH 是必要的吗？

### 示例 3.13
存在 [She, Bal09] 的例子，即一个 AEC $K$，甚至有一个由 $L_{\omega_1, \omega}(Q)$ 的一个句子给出的例子，使得 $MA + \neg CH$ 蕴含 $K$ 是 $\aleph_1$-范畴的，但 $K$

- a) 不是 $\omega$-稳定的
- b) 即使对于可数模型也不满足融合性质。

Laskowski（未发表）表明 Shelah 为 $L_{\omega_1, \omega}$ 提出的例子 [She87, She90a] 失败。是否存在这样的 $L_{\omega_1, \omega}$-例子的问题是回答下一个问题的一个具体策略。

### 问题 3.14
$L_{\omega_1, \omega}$ 的一个句子在 $\aleph_1$ 中的范畴性是否是绝对的（相对于合适的强制）？

这里，合适的意思是，例如，自然地要求保基数。尽管如我们在第 5 节中所述，许多其他 $L_{\omega_1, \omega}$ 模型理论的基本概念是绝对的，但这一结果已经抵御了多次尝试。

### 4. $L_{\omega_1, \omega}$ 的猜想

使用分割概念，可以为 $\omega$-稳定原子类 [She83a, She83b, Bal09] 定义一个良好的独立性理论（定义 5.6）。这允许制定卓越性的关键概念并证明莫利定理的一个版本。我们不会讨论细节，但会概述论证的一些方面。这些结果是非平凡的，但 [Bal09] 中整个情况的阐述少于 100 页。

独立模型系统的概念很难掌握，尽管它在模型理论的许多领域中发挥着越来越重要的作用。与其重复符号繁重的定义（参见 [She83b, Bal09, Les05] 或各种一阶稳定性教材），不如我给出一个简单的例子。设 X 是代数闭域中 n 个代数独立元素的集合。对于每个 $Y \subseteq X$，设 $M_Y$ 为 Y 的代数闭包。$M_Y$ 构成一个由 $2^n - 1$ 个模型组成的独立系统。这正是 Zilber 准最小卓越性理论中需要的概念。对于 Shelah 更一般的方法，该概念是使用前一段中的独立性概念公理化的。在例子中，显然存在独立系统并集上的素模型。在各种更复杂的代数例子中（例如 [BZ00]），这样的素模型的存在是非平凡的。在这里，我们讨论如何从模型论假设中找到一个。

### 定义 4.1
设 K 为一个原子类。如果 K 是 $\omega$-稳定的且以下任意等价条件成立，则 K 是卓越的。对于任何并集为 C 的可数模型有限独立系统：

- 1. $S_{at}(C)$ 是可数的。
- 2. 在 C 上存在唯一的初等模型。
- 3. 孤立类型在 $S_{at}(C)$ 中稠密。

关键点是这是一个“n维融合”的条件。初等模型是在 C 上选择素模型的一种特别强有力的方式。因此，条件 ii) 指定了 n 个独立模型的一种强融合的存在。这个定义强调了当前情况与一阶逻辑的对比；条件 i) 不从 $\omega$-稳定性得出。符号细节见 [Bal09]。

请注意，卓越性是可数模型上的一个条件。它对所有基数的模型有以下后果。这种扩展的关键在于证明：\(\aleph_n\) 中的 n 维融合蕴含 \(\aleph_{n+1}\) 中的 n-1 维融合。因此，所有 \(\aleph_n\) 的融合蕴含低于 \(\aleph_\omega$ 的所有 n 的融合，然后通过一个简短的论证蕴含所有基数的融合。

### 定理 4.2 (Shelah (ZFC))
如果一个原子类 \(K\) 是卓越的且具有一个不可数模型，则

- 1. \(K$ 具有任意大基数的模型；
- 2. 一个不可数幂上的范畴性蕴含所有不可数幂上的范畴性\(^6\)。

该结果在 ZFC 中，但获得卓越性使用了集合论的扩展。回顾，WGCH 意味着断言：对于 \(n < \omega\)，\(2^{\aleph_n} < 2^{\aleph_{n+1}}\)。以下是定理 4.6 的直接推论。

### 定理 4.3 (Shelah (WGCH))
一个在每个 \(n < \omega$ 的 \(\aleph_n$ 中都是范畴的原子类 \(K\) 是卓越的。

我们在定义 3.9 之后评论过，为与某个幂上范畴的句子相关的原子类构造怪兽模型的困难。当然，在适当基数中，这样的怪兽模型直接来自融合性质。但是，即使假设直到 \(\aleph_\omega$ 的范畴性，我们也需要使用 VWGCH 来获得卓越性，然后推导融合性质，最后得到一个怪兽模型。

定理 4.3 中低于 \(\aleph_\omega$ 的范畴性要求是必不可少的。Baldwin-Kolesnikov [BK09]（改进 [HS90]）表明：

### 定理 4.4
对于每个 \(2 \le k < \omega$，存在一个 \(L_{\omega_1, \omega}\)-句子 \(\phi_k$，使得：

- 1. \(\phi_k$ 在每个基数中都有一个原子模型。
- 2. 如果 \(\mu \le \aleph_{k-2}$，则 \(\phi_k$ 在 \(\mu$ 中是范畴的；
- 3. \(\phi_k$ 在任何 \(\mu > \aleph_{k-2}$ 中都不是范畴的；
- 4. \(\phi_k$ 具有（不相交的）融合性质；

请注意，当然 \(\phi_k$ 都不是卓越的。对“宽”与“深”隐喻有一个进一步的细化。有多宽？

### 定义 4.5
我们说

- 1. \(K$ 在幂 \(\lambda$ 中有少量模型，如果 \(I(K, \lambda) < 2^\lambda\)。
- 2. \(K$ 在幂 \(\aleph_n$ 中有非常少量的模型，如果 \(I(K, \aleph_n) \le 2^{\aleph_{n-1}}\)。

\(^6\)与某些作者不同，我们说 \(K$ 在基数 \(\kappa$ 中是范畴的，如果在基数 \(\kappa$ 中有 *恰好* 一个模型。

在 GCH 下它们是等价的。Shelah 在 [She83b] 的最后几页（另见 [Shel0x]）论证，在 \(\neg 0^\sharp$ 下它们也是等价的。但一般来说，我们有一个定理和一个猜想 [She83a, She83b]，它们仅在“very”这个词上有所不同。

### 定理 4.6 (Shelah)
（对于 \(n < \omega$，\(2^{\aleph_n} < 2^{\aleph_{n+1}}\)）一个至少具有一个不可数模型且在每个 \(n < \omega$ 的 \(\aleph_n$ 中具有非常少量模型的原子类 $K$ 是卓越的。

### 猜想 4.7 (Shelah)
（对于 \(n < \omega$，\(2^{\aleph_n} < 2^{\aleph_{n+1}}\)）一个至少具有一个不可数模型且在每个 \(n < \omega$ 的 \(\aleph_n$ 中具有少量模型的原子类 $K$ 是卓越的。

定理 4.6 的证明大量使用了原子类的技术。但是，定理 4.2.2 中范畴性谱的计算可以通过一个计算 [She83a, She83b] 提升到 $L_{\omega_1, \omega}$ 的任意句子，该计算作为 [Bal09] 的定理 25.19 报告。

### 5. 原子类性质的绝对性

如在引言中所述，一阶稳定性理论的一个重要属性是，基本概念：稳定性、$\omega$-稳定性、 superstable、$\aleph_1$-范畴性可以以非常强的方式被视为绝对的。我们为 $L_{\omega_1, \omega}$ 勾勒了类似结果的证明，除了未解的 $\aleph_1$-范畴性。本节和附录将一些民间结果与众所周知的方法联系起来，这些方法系统地应用于讨论 $L_{\omega_1, \omega}$ 的情况。我们感谢 Alf Dolich、Paul Larson、Chris Laskowski 和 Dave Marker 的讨论，以澄清这些问题。最近在印刷品中讨论模型论绝对性问题的少数地方之一是 [She09b]。早期的报道包括 [Sac72, Bar75]。

例如，一阶理论 $T$ 是不稳定的，当且仅当存在一个公式 $\phi(x, y)$，使得对于每个 $n$

```
$T \vDash (\exists x_1, \dots x_n \exists y_1, \dots y_n) \wedge_{i<j} \phi(\mathbf{x}_i, \mathbf{y}_j) \wedge \wedge_{i \ge j} \neg \phi(\mathbf{x}_i, \mathbf{y}_j)$
```

这是一个算术陈述，因此根据绝对性的基本性质 [Kun80, Jee87] 是绝对的。在一阶逻辑中，$\omega$-稳定性是 $\Pi^1_1$；不存在一致的树 $\{\phi_n^{(\iota)}(x_\sigma, \mathbf{a}_\sigma \models n) : \sigma \in 2^{<\omega}, i < \omega\}$。通过更大量地使用有效的



描述性集合论，由大卫·马尔克提出，原子类情况亦同。

要证明无穷逻辑中各种概念的绝对性，我们需要鞋恩菲尔德绝对性引理的全部力度。在本节中，我们使用原子类，定义 3.2。我们注意到 Shelah 的观察，定理 3.7 表明 $L_{\omega_1, \omega}$ 中的每个 $\aleph_1$-范畴句子确定这样一个类。在本节中，我们首先证明原子类各种属性的绝对性。在最后一个定理中，我们表明 $L_{\omega_1, \omega}$ 中句子的属性保持绝对，尽管在某些情况下它们更复杂。附录（由 David Marker 撰写）将 $L_{\omega_1, \omega}$ 中的公式精确定义为 $\omega^{<\omega}$ 的子集，以便我们可以应用描述性集合论技术。它对定理 3.3 中的变换进行了有效分析。附录为论文其余部分固定了一些符号，并澄清了一些基本概念的复杂性；例如，$L_{\omega_1, \omega}$ 中完备句子的集合是完备的 $\Pi^1_1$。

### 定理 5.1（鞋恩菲尔德绝对性引理）
如果

- 1. $V \subset V'$ 是具有相同序数的 ZF 模型，且
- 2. $\phi$ 是自然数集上的浅色 $\Pi^1_2$ 谓词

则对于任何 $A \subset N$，$V \models \phi(A)$ 当且仅当 $V' \models \phi(A)$。

注意，这平凡地给出了 $\Sigma^1_2$-谓词的相同绝对性结果。

### 引理 5.2（原子模型）

- 1. “T 有一个原子模型”是 T 的算术性质。
- 2. “M 是 T 的原子模型”是 M 和 T 的算术性质。
- 3. 对于任何语言 $\tau$，可数原子 $\tau$-结构的类 M 是 Borel 类。

证明。第一个条件由以下给出：对于每个公式 $\phi(\mathbf{x})$，存在一个与 T 一致的 $\psi(\mathbf{x})$，使得 $\psi(\mathbf{x}) \to \phi(\mathbf{x})$，并且对于每个 $\chi(\mathbf{x})$，$\psi(\mathbf{x}) \to \chi(\mathbf{x})$ 或 $\psi(\mathbf{x}) \to \neg\chi(\mathbf{x})$。令 $\theta(M, T)$ 成为断言 T 是 M 的理论的实数 M, T 的算术谓词。现在，第三个条件是 M 的一个 $\Delta^1_1$-谓词，由以下给出：存在（对所有）T 使得 $\theta(M, T)$，并且对于每个 $\mathbf{a} \in M$，存在一个 T-原子 $\psi(\mathbf{x})$ 使得 $M \models \psi(\mathbf{a})$。[52]

本论文早期版本具有较弱的刻画；例如，$\omega$-稳定性的 $\Sigma^1_3$ 刻画和卓越性的 $\Pi^1_2$ 刻画。Marker 指出应用 Harrison 的定理，事实 5.4.ii，将结果改进为 $\Pi^1_1$。

### 定义 5.3
如果 $x \in \Delta^1_1$，则 $x \in \omega^\omega$ 是高算术的。如果 $x \in \Delta^1_1(y)$，则说 $x$ 在 $y$ 中是高算术的，记作 $x \le_{hyp} y$。

### 事实 5.4
- 1. 谓词 \(\{(x, y) : x \le_{hyp} y\}\) 是 \(\Pi^1_1\)。
- 2. 如果 \(K \subset \omega^\omega\) 是 \(\Sigma^1_1\)，那么对于任何 \(y\)，\(K\) 包含一个在 $y$ 中不是高算术的元素，当且仅当 \(K\) 包含一个完美集。

陈述 1) 的非相对化版本是 [Sae90] 中的 II.1.4.ii；相对化版本是 [Mar] 中的 7.15。同样，陈述 2) 的非相对化版本是 [Sae90] 中的 III.6.2；在这种情况下，相对化是常规的。

在下一个定理中，原子集 \(A\) 必须被视为 \(\omega^\omega\) 的一个元素。至少有两种思考方式：1) 一对 \((M, A)$，其中 \(M$ 是 \(T$ 的可数原子模型，\(A$ 是 \(M$ 的一个子集（自动是原子的）；或 2) 作为一对 \((A, \Phi)$，其中 \(\Phi$ 是 \(A$ 作为怪兽模型 \(\mathbb{M}$ 的原子子集的图式。

### 引理 5.5（Marker）
设 \(K\) 为一个原子类（定义 3.2），具有一个可数完备一阶理论 \(T\)。

- 1. 设 \(A\) 为一个可数原子集。\(p\) 和 \(A\) 的谓词“\(p\) 在 \(S_{at}(A)\) 中”是算术的。
- 2. “\(S_{at}(A)\) 是可数的”是 \(A\) 的一个 \(\Pi^1_1\)-谓词。

证明。i) 首先注意，“q(x) 是 \(T\) 中关于 \(\emptyset\) 的主类型”是算术性质。现在，\(p\) 在 \(S_{at}(A)\) 中当且仅当对于 \(A\) 中的所有 \(a\)，\(p \vdash a\) 是一个主类型。因此这也是算术的。ii) 由 i)，使得“\(p\) 在 \(S_{at}(A)\) 中”的 \(p\) 的集合在 \(A\) 中是算术的（更不用说是 \(\Sigma^1_1\)）的。由于 \(\Sigma^1_1\)-集合满足连续统假设，“\(S_{at}(A)\) 是可数的”形式化为：\((\forall p)[p \in S_{at}(A) \to (p \le_{hyp} A)]\)，

这是 \(\Pi^1_1\)。

为了证明卓越性的绝对性，我们需要对独立性概念有更多细节。我们将使用定义 4.1 的条目 i)。该定义中的模型独立家族 [She83b, Bal09] 由 n 的严格少于 n 个元素的子集索引；我们用 P^-(n) 表示这个偏序。我们将表明模型的独立性是算术性质。

### 定义 5.6
- 1. \(A\) 上的完备类型 \(p\) 在 \(B \subset A\) 上分裂，如果存在 \(A\) 中的 \(b, c\)，它们在 \(B\) 上实现相同的类型，以及一个公式 \(\phi(x, y)\)，使得 \(\phi(x, b) \in p\) 而 \(\phi(x, c) \notin p\)。
- 2. 设 \(ABC\) 为原子。我们写 \(A \perp B\) 并说 \(A\) 在 \(B\) 上关于 \(C\) 是自由的或独立的，如果对于 \(A\) 中的任何有限序列 \(a\)，\(\operatorname{tp}(a/B)\) 不在 \(C\) 的某个有限子集上分裂。

### 引理 5.7
设 \(T\) 为一个完备可数一阶理论。\(T\) 的原子模型类具有下列性质：

- 1. \(\omega\)-稳定
- 2. 卓越

这些性质各由集合论的一个 \(\Pi^1_1\)-公式给出，因此是绝对的。

证明。1) \(T\) 的原子模型类是 \(\omega\)-稳定的，当且仅当对于每个原子模型 \(M\)，‘\(Sat(M)\) 是可数的’。根据引理 5.5，这个性质是 \(\Pi^1_1\)。

2) \(T\) 的原子模型类是卓越的，当且仅当对于任何构成独立系统的可数原子模型有限集 \(\{A_s : s \in \mathcal{P}^-(n)\}\)，其中 \(A = \bigcup \{A_s : s \in \mathcal{P}^-(n)\}\)，\(Sat(A)\) 是可数的。这里我们对模型的有限序列有全称量词（使用配对函数，这相当于对单个实数进行量词）。图式独立的规定要求重复使用陈述 \(A \perp_C B\)，其中 \(A, B, C\) 是独立系统中模型的有限并集。这需要对 \(A_s\) 中的有限序列进行量词；因此，它是算术的。陈述 ‘\(Sat(A)\) 是可数的’ 根据引理 5.5 又是 \(\Pi^1_1\)，我们完成证明。

### 引理 5.8
原子类 \(K\) 具有任意大模型的性质是绝对的。事实上，它是 \(\Sigma^1_1\)。

证明。设 \(K\) 为语言 \(\tau\) 中一阶理论 \(T\) 的原子模型类。\(K\) 具有任意大模型，当且仅当存在 \(\bar{T}, \bar{\tau}, M\) 和 \(C\)，使得 \(\bar{T}\) 是在语言 \(\bar{\tau}\) 中 \(T\) 的 Skolemization，且 \(M\) 是 \(\bar{T}\) 的一个可数模型，使得 \(M \models \tau\) 是原子的，且 \(M\) 包含一个无限集 \(C\) 的 \(\bar{\tau}\)-不可分辨元。这个公式是 \(\Sigma^1_1\)。

最后，遵循 Lessmann [Les05, Bal09]，我们证明一阶 \(\aleph_1\)-范畴的绝对 'Baldwin-Lachlan'-刻画有自然翻译到 \(L_{\omega_1, \omega}\) 情况；得到的原子类性质是绝对的，并且在 ZFC 中它蕴含 \(\aleph_1\)-范畴性。但我们不明白如何在不使用连续统假设的情况下从 \(\aleph_1\)-范畴性推导出它。我们需要一些定义。更具体地说，我们谈论 Vaughtian 三元组而不是 Vaughtian 对子。

### 定义 5.9
公式 \(\phi(x, c)\)，其中 \(c \in M \in K\)，称为大的，如果对于任何 \(M' \supseteq A\) 且 \(M' \in K\)，存在一个 \(N'\) 使得 \(M' \prec_K N'\) 并且在 \(N' - M'\) 中有 \(\phi(x, c)\) 的一个实现。

这个定义对 \(M, M', N'\) 的基数没有要求，因此它是说 \(\phi(x, c)\) 拥有的解的数量与 \(K\) 中最大模型的大小一样多。这个条件等价于可数模型上的一个条件。[Bal09] 中引理 25.2 的翻译给出：

### 引理 5.10
设 \(A \subseteq M\) 且 \(\phi(x, c)\) 在 \(A\) 上。以下等价。

- 1. 存在一个 \(N\) 使得 \(M \prec N\) 且 \(c \in N - M\) 满足 \(\phi(x, c)\);
- 2. \(\phi(x, c)\) 是大的。

这个评论的意义在于它使得‘\(\phi(x, c)\) 是大的’成为一个 \(\Sigma^1_1\) 谓词。

### 定义 5.11
- 1. 一个三元组 \((M, N, \phi)\)，其中 \(M \prec N \in K\) 且 \(M \neq N\)，\(\phi\) 在 \(M\) 上定义，\(\phi\) 大，且 \(\phi(M) = \phi(N)\)，称为 Vaughtian 三元组。
- 2. 我们说 \(K\) 接受 \((\kappa, \lambda)\)，由 \(\phi\) 见证，如果存在一个 \(N \in K\) 模型，使得 \(|N| = \kappa\) 且 \(|\phi(N)| = \lambda\) 并且 \(\phi\) 大。

现在我们有部分刻画。

### 引理 5.12
设 \(K\) 为一个原子模型类。如果 \(K\) 是 \(\omega\)-稳定的且没有 Vaughtian 三元组，则 \(K\) 是 \(\aleph_1\)-范畴的。该陈述的假设是 \(\Pi^1_1\)。

证明。该条件的充分性通过追踪 [Bal09] 中的结果得出：\(\omega\)-稳定性给出了准最小公式 \(\phi\) 的存在。注意从 [Bal09] 中定理 24.1 的证明可知，\(\omega\)-稳定性足以表明存在关于基数为 \(\aleph_1\) 的独立子集上的素模型。（卓越性的要点是，需要更高维的拼合才能将此结果扩展到更大的集合。）所以如果 \(|M| = \aleph_1\)，存在一个 \(N \prec_K M\)，它是关于 \(\phi(M)\) 的基上素的。如 [Bal09] 第 2 章所指出，这决定了 \(N\) 直到同构（同样不使用卓越性，因为我们在 \(\aleph_1\) 中）。所以我们完成了，除非 \(N \cong M\)。但 Löwenheim-Skolem 给出了一个可数 Vaughtian 三元组，与假设相悖。

由于下面的第二个条件在 \(2^{\aleph_0} < 2^{\aleph_1}\) 时为真，并且我们已经表明该条件的结论是绝对的，我们有：

### 推论 5.13
\(\aleph_1\)-范畴性对原子类是绝对的，当且仅当在 ZFC 中 \(\aleph_1\)-范畴性蕴含可数拼合和 \(\omega\)-稳定性。





**后果 5.14** 设 $K$ 为原子模型的一个类。$K$ 的 $\aleph_1$-分类性在满足以下任一条件的集合论模型之间是绝对的。

- 1. $K$ 有任意大的成员且 $K$ 在 $\aleph_0$ 处有合并性，或
- 2. $2^{\aleph_0} < 2^{\aleph_1}$。

**Proof.** 每个假设都蕴含引理 5.12 中的刻画。$\square_{5.15}$

注意，条件 1) 的假设是绝对的。似乎不太可能 $\aleph_1$-分类性蕴含 $K$ 中存在任意大的模型；但尚未构造出任何反例。连续统假设的使用在当前证明 $\aleph_1$-分类性蕴含合并性和 $\omega$-稳定性中是核心的。对于一般 AEC，示例 3.13 表明 ZFC 不蕴含断言 A)：$\aleph_1$-分类性蕴含在 $\aleph_0$ 处的合并性和 $\omega$-稳定性。但 [FK0x] 已表明（采用标准强迫法），对于每个在 $\aleph_0$ 处不满足合并性的 AEC $K$，存在一个集合论模型，使得在该模型中 $2^{\aleph_0} = 2^{\aleph_1}$，$K$ 继续在 $\aleph_0$ 处不满足合并性，且 $K$ 在 $\aleph_1$ 处有 $2^{\aleph_1}$ 个模型。因此断言 A) 不蕴含 CH。

**后果 5.15** 设 $K$ 为原子模型的一个类。在所有基数上的分类性在满足 VWGCH 的集合论模型之间是绝对的。

**Proof.** 在 VWGCH 下，所有幂上的分类性等价于 $\Pi^1_1$ 条件：卓越性且没有两个基数的模型。$\square_{5.15}$

**定理 5.16** $L_{\omega_1, \omega}$ 的一个完备句子是 $\omega$-稳定、卓越或没有两个基数模型的每个性质都是 $\Sigma^1_2$。

**Proof.** 设 $Q(T)$ 表示上述任一条件，作为词汇 $\tau^*$ 上的一阶理论 $T$ 的性质。现在写出词汇 $\tau$ 中完备句子 $\phi$ 的以下性质。

- 1. $\phi$ 是一个完备句子。
- 2. 存在一个 $\tau^* \supseteq \tau$ 和 $\tau^*$ 理论 $T$，满足以下条件。
  - (a) $T$ 是一个具有原子模型的完备理论。
  - (b) $T$ 的任何原子模型归约到 $\tau$ 满足 $\phi$。
  - (c) 存在 $\phi$ 的一个模型 \( M \) 且存在 \( M \) 到 $T$ 的原子模型的扩展。
  - (d) \( Q(T) \)。

**Proof.** 我们知道条件 1) 是 \( \Pi^1_1 \)。条件 2) 是一个存在性函数量词，后跟最坏为 \( \Pi^1_1 \) 的条件。

因此，就我们所知，$L_{\omega_1, \omega}$ 句子上的条件比原子类上的条件更复杂，且应用 Harrison 引理\(^8\) 是获得 $L_{\omega_1, \omega}$ 句子上这些条件绝对性所必需的。

### 6. 复杂性

我们证明以下主张。该成果是在 CRM Barcelona 与 Martin Koerwien 和 Sy Friedman 的交谈中发展起来的，并从与 Dave Marker 的进一步讨论中受益。

**主张 6.1** 可计数模型的类，其自同构群承认一个完备左不变度量，是 \( \Pi^1_1 \) 但不是 \( \Sigma^1_1 \)。

我们的证明基于 Gao [Gao96] 和 Deissler [Dei77] 的已知结果，使用命题逻辑。

**定义 6.2** 如果一个可计数模型没有真子的 \( L_{\omega_1, \omega} \)-初等子模型，则称其为最小的（等价地，不可扩展的）。

我们在引理 5.2 中表明原子结构的类是 Borel 的。以下主张是一个简单的来回构造。

**主张 6.3** 如果 \( M \) 是原子的，则 \( \tau \)-初等子模型与 \( L_{\omega_1, \omega}(\tau) \)-初等子模型相同。

主张 6.3 表明原子模型是最小的当且仅当它在第一阶逻辑中是最小的。注意，第一阶最小模型的类显然是 \( \Pi^1_1 \)。现在，如果最小模型的类是 Borel 的，则将推出最小原子模型（等于第一阶最小素模型）的类也是 Borel 的。但 Deissler [Dei77] 的推论 2.6 断言对于第一阶理论：

**引理 6.4 (Deissler)** 存在一个可计数关系词汇 \( \tau \)，使得 \( \tau \) 的最小素模型的类不是 \( \Sigma^1_1 \)。

8. Grossberg 指出，通过适当修改 \(\omega\)-稳定原子类的秩，该结果可以给出一个直接的模型论证明。这有点棘手，因为该秩仅在某些原子集上定义。

Gao [Gao96] 用其自同构群上的度量刻画了不可扩展模型。

### 引理 6.5 (Gao). 以下条件等价：

- 1. Aut(M) 承认一个兼容的左不变完备度量。
- 2. 不存在从 M 到其自身的非满射 \( L_{\omega_1, \omega} \)-初等嵌入。

因此我们可以转移到自同构群的刻画并证明主张 6.1。

Gao 指出，Malicki [Mal10] 最近证明了一个相关结果：带有完备左不变度量的波兰群的类是 \(\Pi^1_1\) 但不是 \(\Sigma^1_1\)。我们现在分析两个结果之间的联系，并表明所研究的性质是 Borel 等价的。这一观察是与 Christian Rosendal 共同做出的。

回顾，$S_\infty$ 是 $N^N$ 的一个 Borel 子空间。$\mathbb{S}(G(S_\infty))$ 表示 $S_\infty$ 的闭子群的集合。它包含在 $\mathbb{F}$ 中，$\mathbb{F}$ 是 $S_\infty$ 的闭子集的超空间。$\mathbb{F}$ 是一个带有由

\{F \in \mathbb{F} : F \cap U \neq \emptyset\}

生成的 Effros-Borel 结构的标准 Borel 空间，其中 $U \subset S_\infty$ 为某个开集。[Mal10] 的命题 1 意味着，带有此拓扑时，$\mathbb{S}(G(S_\infty))$ 是一个标准 Borel 空间。

### 主张 6.6. 将 M 映射到 AutM 的映射 A，将可计数原子模型的标准 Borel 空间映射到 $\mathbb{S}(G(S_\infty))$ 中，是 Borel 的。

**Proof.** 我们需要表明，对于任何基本开集 $X \in \mathbb{S}(G(S_\infty))$，$A^{-1}(X)$ 是 $\mathcal{A}$ 的一个 Borel 子集。也就是说，对于固定的开集 $U$，如果 $X$ 是满足 $F \cap U \neq \emptyset$ 的 $F$ 的集合，则 $X$ 的原像在原子模型空间中是 Borel 的。

假设 $U$ 是所有将 $a$ 映射到 $b$ 的排列，其中 $a, b \in N^n$。现在，存在一个 $g \in aut(M)$ 将 $a$ 映射到 $b$，当且仅当 $a$ 和 $b$ 在 $M$ 中实现同一类型，当且仅当它们在空集上满足相同的公式，这是一个 Borel 条件。我们已经证明了这一点。

### 推论 6.7 带有完备左不变度量的波兰群的类是 \(\Pi^1_1\) 但不是 \(\Sigma^1_1\)。

反之，我们希望将 CLI 群归约到最小原子模型的类。归约是一个从在 $N$ 上作用的群 $G$ 到在 $N$ 上具有 $aut(M) = G$ 的结构 $M$ 的映射 $B$。这可以通过将 $G$ 映射到具有宇宙 $N$ 的结构来轻松完成，该结构为 $G$ 在 $N^n$ 上的每个轨道设有一个谓词。Deissler 也使用一个具有无穷多个 n 元谓词的词汇，对于每个 n，因此词汇实际上对于归约的两个方向是相同的。

### 7. 结论

一阶理论的谱问题推动了许多技术发展，最终产生了重要的代数后果。Zilber 的程序 [Zil06, Zil04] 暗示了将无穷逻辑应用于代数问题的类似可能性。但基础发展要困难得多且不够先进。卓越性概念提供了一个有用的背景。其他概念正在以抽象初等类和度量抽象初等类的名义下被开发。但虽然一阶稳定性理论是在 ZFC 中发展的，\(L_{\omega_1, \omega}\) 的模型论当前发展使用集合论的一个（相当弱的）扩展：VWGCH。这既引发了模型论问题也引发了集合论问题。“一个完全一般结果”，即定理 2.4 的证明，是一个基本的组合论证，不使用复杂的模型论引理。当前证明使用 \(2^\lambda < 2^{\lambda^+}\)。这个假设可以去除吗？像一阶逻辑一样，\(L_{\omega_1, \omega}\) 的满足性、\(\omega\)-稳定性和卓越性等基本定义是绝对的。而且，实际上它们描述的复杂性通常可以计算。但是，虽然 \(\aleph_1\)-分类性在一阶情况下（通过模型论论证）被视为绝对的，但对于 \(L_{\omega_1, \omega}\) 这一问题仍然悬而未决。

我们还研究了 \(L_{\omega_1, \omega}\)-句子及其相关原子类的各种性质的复杂性。引理 8.7 表明，从句子到有限图 \((T, \Gamma)\) 的翻译的图是算术的。在定理 5.16 中，我们避免了从完备句子到一阶理论的原子模型的翻译的精确计算。附录中的工具应该允许对这一复杂性进行仔细计算。注意，虽然例如我们表明 \(\omega\)-稳定性作为原子类的性质是 \(\Pi^1_1\)，但我们只表明它作为 \(L_{\omega_1, \omega}\)-句子的性质是 \(\Sigma^1_1\)。

### 8. 附录：\(L_{\omega_1, \omega}\) 的基本可定义性概念 by David Marker

固定一个词汇 \(\tau\)，并让 \(\mathbb{X}_\tau\) 成为带有宇宙 \(\omega\) 的可计数 \(\tau\)-结构的波兰空间。我们的第一个目标是描述 \(L_{\omega_1, \omega}(\tau)\)-公式的代码集合。这类似于描述集论中 Borel 代码的构造。

### 定义 8.1

- 1. 一个标记树是一个非空树 \(T \subseteq \omega^{<\omega}\)，带有定义域为 \(T\) 的函数 \(l\) 和 \(v\)，使得对于任何 \(\sigma \in T\)，以下之一成立：



- \(\sigma\) 是 \(T\) 的终端节点，则 \(l(\sigma) = \psi\)，其中 \(\psi\) 是一个原子 \(\tau\)-公式，且 \(v(\sigma)\) 是 \(\psi\) 中的自由变量集；
- \(l(\sigma) = \neg\)，\(\sigma^0\) 是 \(\sigma\) 在 \(T\) 中的唯一后继节点，且 \(v(\sigma) = v(\sigma^0)\)；
- \(l(\sigma) = \exists v_i\)，\(\sigma^0\) 是 \(\sigma\) 在 \(T\) 中的唯一后继节点，且 \(v(\sigma) = v(\sigma^0) \setminus \{i\}\)；
- \(l(\sigma) = \wedge\) 且 \(v(\sigma) = \bigcup_{\sigma^i \in T} v(\sigma^i)\) 是有限集。

2. 一个公式 \(\phi\) 是一个良基标号树 \((T, l, v)\)。一个句子是满足 \(v(\emptyset) = \emptyset\) 的公式。

### 提议 8.2
标号树的集合是算术的。公式的集合是完全-\(\Pi^1_1\)，句子的集合也是如此。

现在很容易看出：

### 提议 8.3
存在 \(R(x, y) \in \Pi^1_1\) 和 \(S(x, y) \in \Sigma^1_1\)，使得如果 \(\phi\) 是一个句子且 \(M \in X_\tau\)，则

\(M \models \phi \iff R(M, \phi) \iff S(M, \phi).\)

特别是，\(\{ (M, \phi) : \phi \text{ 是一个句子且 } M \models \phi \}\) 是 \(\Pi^1_1\)，但对于任何固定的 \(\phi\)，\(\text{Mod}(\phi) = \{ M \in X_\tau : M \models \phi \}\) 是 Borel 集，确实是 \(\Delta^1_1(\phi)\)。

证明。我们定义一个谓词“\(f\) 是 \(M\) 中标号树 \((T, l, v)\) 的真值定义”如下。

\(f\) 的定义域是形如 \((\sigma, \mu)\) 的对的集合，其中 \(\sigma \in T\)，\(\mu : v(\sigma) \to M\) 是节点 \(\sigma\) 处自由变量的一个赋值，且 \(f(\sigma, \mu) \in \{0, 1\}\)。

- 如果 \(l(\sigma) = \psi\) 是一个原子公式，那么当且仅当在使用 \(\mu\) 赋值自由变量时 \(\psi\) 在 \(M\) 中为真，则 \(f(\sigma, \mu) = 1\)。
- 如果 \(l(\sigma) = \neg\)，那么当且仅当 \(f(\sigma^0, \mu) = 0\) 时，\(f(\sigma, \mu) = 1\)。
- 如果 \(l(\sigma) = \exists v_i\)，则有两种情况。如果 \(v_i \in v(\sigma^0)\)，那么当且仅当存在 \(a \in M\) 使得 \(f(\sigma^0, \mu^a) = 1\) 时，\(f(\sigma, \mu) = 1\)，其中 \(\mu^a \supset \mu\) 是满足 \(\mu^a(v_i) = a\) 的赋值。否则，\(f(\sigma, \mu) = f(\sigma^0, \mu)\)。
- 如果 \(l(\sigma) = \wedge\)，那么当且仅当对于所有使得 \(\sigma^i \in T\) 的 \(i\)，都有 \(f(\sigma^i, \mu)[v(\sigma^i)] = 1\) 时，\(f(\sigma, \mu) = 1\)。

这个谓词是算术的。如果 \(\phi\) 是一个句子，那么 \(\phi\) 在 \(M\) 中存在唯一的真值定义 \(f\)。令

\(R(x, y) \Leftrightarrow x \in X_\tau \text{ 且 } y \text{ 是标号树且 } f(\emptyset, \emptyset) = 1 \text{ 对 } x \text{ 中 } y \text{ 的所有真值定义 } f\)

及

\(S(x, y) \Leftrightarrow y \text{ 是标号树且存在 } x \text{ 中 } y \text{ 的一个真值定义 } f \text{ 使得 } f(\emptyset, \emptyset) = 1.\)

### 记号 8.4
如果一组实数的性质由一个 \(\Pi^1_1\) 公式和一个 \(\Sigma^1_1\) 公式的合取定义，则我们称该性质为 \(\Pi^1_1 \wedge \Sigma^1_1\)。

### 提议 8.5
\(\{\phi : \phi \text{ 是一个可满足句子}\}\) 是 \(\Pi^1_1 \wedge \Sigma^1_1\)，但既不是 \(\Pi^1_1\) 也不是 \(\Sigma^1_1\)。

证明。“\(\phi\) 是一个句子”是 \(\Pi^1_1\)；“存在 \(\phi\) 的一个模型”等价于 \(\exists s S(x, \phi)\)，即 \(\Sigma^1_1\)。

可满足句子的集合不是 \(\Sigma^1_1\)，因为否则底层树的集合将是树的一个 \(\Sigma^1_1\) 集合，并且它们的高度将有一个可数界（例如 [MW85] 中的定理 3.12）。

我们通过构造非良序线性序到可满足句子的归约，来证明可满足句子的集合不是 \(\Pi^1_1\)。

令 \(\tau = \{U, V, <, s, f, 0, c_n : n \in \omega\}\)

对 \(\omega\) 上的每个线性序 \(<\)，我们写下一个 \(L_{\omega_1, \omega}\) 句子 \(\phi_<\)，断言：

- 宇宙是 \(U\) 和 \(V\) 的不交并；
- \(U = \{c_0, c_1, \dots\}\) 且它们互不相同；
- \(<\) 是 \(U\) 上的一个线性序；
- \(c_n < c_m\)，如果 \(n < m\)；
- \(s\) 是 \(V\) 上的一个后继函数，且 \(V = \{0, s(0), s(s(0)), \dots\}\)；
- \(f : V \to U\) 且对所有 \(n\) 都有 \(f(s(n)) < f(n)\)。

如果 \(<\) 不是良序，且 \(n_0 > n_1 > \dots\) 是一个无限下降链，那么通过定义 \(f(n) = c_n\) 我们得到 \(\phi_<\) 的一个模型。另一方面，如果 \(<\) 是良序，我们找不到 \(\phi_<\) 的任何模型。

因此 \(< \mapsto \phi_<\) 是将非良序线性序归约到 \(\{\phi : \phi \text{ 是可满足的}\}\)，如果可满足性是 \(\Pi^1_1\)，则这是不可能的。

我们现在将昌（Chang）的观察（引理 3.3）有效化：对于 \(L_{\omega_1, \omega}\) 中的每个句子 \(\phi\)，我们可以找到一个在词汇 \(\tau^*\) 中的一阶理论 \(T^*\) 和一个偏 \(\tau^*\)-类型的可数集合 \(\Gamma\)，使得 \(\phi\) 的模型正好是 \(T^*\) 的那些省略 \(\Gamma\) 中所有类型的模型的 \(\tau\)-约化。

### 定义 8.6
对标号树 \((T, l, v)\) 的一个 Chang-赋值是一对定义域为 \(T\) 的函数 \(S, \gamma\)，使得 \(S(\sigma)\) 是在词汇 \(\tau_\sigma = \tau \cup \{R_\tau : \tau \sqsupseteq \sigma\}\) 中的一组句子，其中 \(\tau\) 和 \(\sigma\) 在 \(T\) 中，\(R_\tau\) 是 \(|\nu(\tau)|\) 个变量的一个关系符号，且 \(\gamma(\sigma)\) 是定义域为 \(\omega\) 的一个函数，使得每个 \(\gamma(\sigma)(n)\) 都是一个偏 \(\tau_\sigma\)-类型。我们还要求：

- 如果 \(l(\sigma) = \psi\) 是原子的，\(S(\sigma) = \{\forall \overline{v}(\sigma)(R_\sigma(\overline{v}) \leftrightarrow \psi)\}\)，且每个 \(\gamma(\sigma)(i) = \{v_1 \neq v_1\}\)；
- 如果 \(l(\sigma) = \bot\)，则 \(S(\sigma) = S(\sigma^0) \cup \{ \forall \bar{v}(\sigma) R_\sigma \leftrightarrow \neg R_{\sigma^0} \}\) 且 \(\gamma(\sigma) = \gamma(\sigma^0)\)。
- 如果 \(l(\sigma) = \exists v_i\)，则 \(S(\sigma) = S(\sigma^0) \cup \{ \forall \bar{v}(\sigma) R_\sigma \leftrightarrow \exists v_i R_{\sigma \cdot v_i} \}\) 且 \(\gamma(\sigma) = \gamma(\sigma^0)\)。
- 如果 \(l(\sigma) = \wedge\)，则 \(S(\sigma) = \bigcup_{\sigma^i \in T} S(\sigma^i) \cup \{ \forall \bar{v}(\sigma) (R_\sigma \leftrightarrow R_{\sigma^i} : \sigma^i \in T) \}\)。令 \(\mu : \omega \times \omega \to \omega\) 为一个配对函数。令 \(\gamma(\sigma)(0) = \{ R_\sigma, \neg R_{\sigma^i} : \sigma^i \in T \}\) 且 \(\gamma(\sigma)(\mu(i, n) + 1) = \begin{cases} \gamma(\sigma^i)(n) & \text{if } \sigma^i \in T \\ \{ v_1 \neq v_1 \} & \text{otherwise.} \end{cases}\) 换句话说，\(\gamma(\sigma)\) 列出了 \(\sigma\) 的所有后继所列出的类型以及额外的类型 \(\{ R_\sigma, \neg R_{\sigma^i} : \sigma^i \in T \}\)。

### 引理 8.7
谓词“\((S, \gamma)\) 是标号树 \((T, l, v)\) 的一个 Chang-赋值”是算术的。如果 \(\phi\) 是一个句子，那么 \(\phi\) 存在唯一的 Chang-赋值。

为了简化记号，我们将 \((T, \Gamma)\) 称为 Chang-赋值，其中 \(T\) 是理论 \(S(\emptyset)\)，\(\Gamma\) 是类型集合 \(\gamma(\emptyset)(0), \gamma(\emptyset)(1), \dots\)。

下面的注释在 [GS86] 中是隐含的。

### 引理 8.8
\(L_{\omega_1, \omega}\) 中句子 \(\phi\) 具有任意大模型的性质是绝对的。事实上它是 \(\Pi^1_1 \cap \Sigma^1_1\)，但既不是 \(\Pi^1_1\) 也不是 \(\Sigma^1_1\)。

证明。一个 \(\tau\)-句子 \(\phi\) 具有任意大模型当且仅当存在一个 Chang-赋值 \((T, \Gamma)\)，\(\tau \supseteq T\) 且 \(T^* \supseteq T\) 是一个斯科伦化的 \(\tau^*\)-理论，使得存在 \(T^*\) 的一个模型，它省略 \(\Gamma\) 中的所有类型并包含一个无限的 \(\tau^*\)-不可辨识集。一旦我们限制在 \(\Pi^1_1\) 句子集合上，这个条件就是 \(\Sigma^1_1\)。

对于任何句子 \(\phi\)，令 \(\phi^*\) 为断言我们有两种排的句子，第一种是 \(\phi\) 的一个模型，第二种是一个无结构的无限集。那么 \(\phi\) 可满足当且仅当 \(\phi^*\) 具有任意大模型。因此 \(\phi \to \phi^*\) 是将可满足句子归约到具有任意大模型的句子。根据提议 8.5，具有任意大模型的句子集合既不是 \(\Sigma^1_1\) 也不是 \(\Pi^1_1\)。

回顾，一个 \(L_{\omega_1, \omega}\)-句子是完备的当且仅当它可满足且任意两个可数模型同构。这很容易看出是 \(\Pi_2\)。借鉴 Nadel 的一些结果，我们实际上证明：



### 定理 8.9 {$\phi : \phi$ 是一个完备句子} 是 $\Pi_1$-完备。

该论证需要一些准备。我们首先回顾通常的 Karp-Scott 来回分析。

### 定义 8.10 如果 $M$ 和 $N$ 是 $\tau$-结构，我们通过归纳定义 $\sim_\alpha$ 如下：

当且仅当对于所有原子 $\tau$-公式 $\phi$，$M \models \phi(a)$ 当且仅当 $N \models \phi(b)$ 时，($M, a$) $\sim_0$ ($N, b$)。

对于所有序数 $\alpha$，如果对于所有 $c \in M$ 存在 $d \in N$ 使得 ($M, a, c$) $\sim_\alpha$ ($N, b, d$) 且对于所有 $d \in N$ 存在 $c \in M$ 使得 ($M, a, c$) $\sim_\alpha$ ($N, b, d$)，则 ($M, a$) $\sim_{\alpha+1}$ ($N, b$)。

对于所有极限序数 $\beta$，($M, a$) $\sim_\beta$ ($N, b$) 当且仅当对于所有 $\alpha < \beta$，($M, a$) $\sim_\alpha$ ($N, b$)。

一个经典事实是，($M, a$) $\sim_\alpha$ ($N, b$) 当且仅当对于所有量化阶数至多为 $\alpha$ 的公式 $\phi$，$M \models \phi(a) \leftrightarrow N \models \phi(b)$。

我们说 $\phi$ 的 Scott 阶为 $\alpha$，如果 $\alpha$ 是最小的序数，使得如果 $M, N \models \phi$ 且 ($M, a$) $\sim_\alpha$ ($N, b$)，则对于所有序数 $\beta$，($M, a$) $\sim_\beta$ ($N, b$)。

我们需要分析 $\sim_\alpha$ 的复杂性。

### 定义 8.11 设 WO*（伪良序类）为所有定义域为 $\omega$ 的线性序 $R$ 的集合，使得：

- i) 0 是 R-最小元；
- ii) 如果 n 不是 R-最大元，则存在 y 使得 xRy 且不存在 z 使得 xRz 且 zRx，我们称 y 为 x 的 R-后继并写作 y = s_R(x)。如果 n $\neq$ 0 不是 R-后继，我们称它是 R-极限。

注意，WO*、$s_R(n) = m$ 以及 'n 是 R-极限' 都是算术的。

### 定义 8.12 我们说 z 是 M 和 N 的 R-分析，如果

- i) $z \subseteq \omega \times \bigcup_{n \in \omega} (\omega^n \times \omega^n)$；
- ii) (0, a, b) $\in z$ 当且仅当对于所有无量词公式 $\phi$，$M \models \phi(a) \leftrightarrow N \models \phi(b)$；
- iii) 如果 (n, a, b) $\in z$ 且 mRn，则 (m, a, b) $\in z$；
- iv) ($s_R(n)$, a, b) $\in z$ 当且仅当对于所有 $c \in \omega$ 存在 $d \in \omega$ 使得 (n, a $\frown$ c, b $\frown$ d) $\in z$ 且对于所有 $d \in \omega$ 存在 $c \in \omega$ 使得 (n, a $\frown$ c, b $\frown$ d) $\in z$；
- v) 如果 n 是 R-极限，则 (n, a, b) $\in z$ 当且仅当对于所有 mRn，(m, a, b) $\in z$。

注：

- {(z, R, M, N) : 'z 是 R-分析'} 是算术的。

- 假设 $R$ 是序数类型为 $\alpha$ 的良序。设 $\beta(n) < \alpha$ 为 $\{m : m R n\}$ 的序数类型。如果 $z$ 是 $M, N$ 的 $R$-分析，则

$(n, a, b) \in z$ 当且仅当 $(M, a) \sim_{\beta(n)} (N, b)$。

特别是，$M, N$ 存在唯一的 $R$-分析。

我们需要 Mark Nadel 的两个结果。

### 定理 8.13 (Nadel)
a) 如果 $\phi$ 是完备的，则存在 $M \models \phi$ 使得 $M \le_{\text{hyp}} \phi$。b) 如果 $\phi$ 是完备的，则 $\phi$ 的 Scott 阶至多为 $\text{qr}(\phi) + \omega$，其中 $\text{qr}(\phi)$ 是 $\phi$ 的量化阶。

a) 是 [Nad74b] 的定理 2，而 b) 是 [Nad74a] 的定理 5.1。为完整起见，我们概述证明。

a) 向 $\tau$ 添加新常数 $c_1, c_2, \dots$。设 $F$ 为一个可数片段，使得 $\phi \in F$，我们可以选择 $F$ 在 $\phi$ 中是算术的。设 $S = \{s : s \text{ 是仅使用有限多 } c_i \text{ 的 } F\text{-句子的有限集合，使得 } \phi \models \exists \forall \bigwedge_{\psi \in s} \psi(\bar{v})\}$。$S$ 是一致性性质。由于 $\phi$ 是完备的，

$\phi \models \theta \Leftrightarrow \forall M (M \models \phi \Rightarrow M \models \theta) \Leftrightarrow \exists M (M \models \phi \wedge M \models \theta).$

由此可知 $S$ 是 $\Delta_1^1(\phi, F)$，因此 $S \le_{\text{hyp}} \phi$。利用一致性性质 $S$，可以轻易构造 $M \models \phi$ 使得 $M \le_{\text{hyp}} \phi$。

b) 设 $F$ 如上。由于 $\phi$ 是完备的，只有可数多个 $F$-类型。根据 $L_{\omega_1, \omega}$ 的省略类型定理，存在 $\phi$ 的一个模型，其中每个元素都满足一个 $F$-完备公式。由于 $\phi$ 是完备的，这在唯一的可数模型 $M$ 中成立。

通常的论证表明，我们可以在 $M$ 中使用 $F$-类型进行来回构造。因此，如果 $a, b \in M$ 且 $(M, a) \equiv_F (M, b)$，则存在 $M$ 的一个自同构将 $a$ 映射到 $b$。如果我们选取 $\alpha$ 使得 $F$ 中的每个 $\psi$ 的量化阶低于 $\alpha$ 且 $(M, a) \sim_\alpha (M, b)$，则对于所有 $\beta$，$(M, a) \sim_\beta (M, b)$。因此，$\phi$ 的 Scott 阶至多为 $\alpha$。

如果 $F$ 是包含 $\phi$ 的最小片段，则 $F$ 中的每个公式的 Scott 阶低于 $\text{qr}(\phi) + \omega$，因此这是 Scott 阶的一个上界。$\square_{8.13}$

### 定理 8.9 的证明。

首先注意，如果 $\alpha$ 是 $\phi$ 的模型的 Scott 阶的一个上界，那么 $\phi$ 的任意两个可数模型 $M$ 和 $N$ 同构，当且仅当我们可以使用 $\sim_\alpha$ 进行来回构造。因此，根据 Nadel 的定理，一个句子 $\phi$ 是完备的，当且仅当

- i) $(\exists M) M \le_{\text{hyp}} \phi \land M \models \phi$ 且
- ii) 存在在 $\phi$ 中递归的 $\alpha$，使得对于所有 $M, N \models \phi$，如果 $a \in M, b \in N$ 且 $(M, a) \sim_\alpha (N, b)$，则对于所有 $c \in M$ 存在 $d \in N$ 使得 $(M, a, c) \sim_\alpha (N, b, d)$。

i) 很容易看出是 $\Pi^1_1$，使用事实 5.4。

ii) 等价于 $\forall M, N \models \phi (\exists R.\exists z) z \le_{hyp} \phi, R \in WO^*$ 且 $z$ 是 $M$ 和 $N$ 的 $R$-分析，并且存在一个 $n$ 使得如果 $a, c \in M, b \in N$ 且 $(n, a, b) \in z$，则存在 $d \in N$ 使得 $(n, a, c, b, d) \in z$。这也是 $\Pi^1_1$，再次使用事实 5.4。

最后，对于 $\omega$ 的每个线性序 $\prec$，我们将分配一个 $L_{\omega_1, \omega}$ 句子 $\phi_\prec$，使得 $\prec$ 是良序当且仅当 $\phi_\prec$ 是完备的。这将表明 $\{\phi : \phi \text{ 是完备的}\}$ 是 $\Pi^1_1$-完备的。

词汇表 $\tau$ 是 $(P_n : n \in \omega)$，其中 $P_n$ 是一元谓词。

- 我们说每个元素都在某个 $P_n$ 中。
- 我们说每个 $P_n$ 是无限的，并且如果 $n \prec m$，则 $P_n \subset P_m$ 且 $P_m \setminus P_n$ 是无限的。
- 此外，如果 $\forall m < n \exists k m < k < n$，则我们还说 $P_n \setminus \bigcup_{m<n} P_m$ 是无限的。

如果 $\prec$ 是良序，那么 $\phi_\prec$ 是 $\aleph_0$-范畴的，因为对于每个 $n$，我们只是在每个 $P_n \setminus \bigcup_{m<n} P_m$ 中放置 $\aleph_0$ 个元素。

另一方面，如果 $n_0 \prec n_1 \prec \dots$ 是一个无限下降链，令 $X = \{m : m \prec n_i \text{ 对所有 } i\}$。我们可以在 \(\bigcap_{i=0}^{\infty} P_{n_i} \setminus \bigcup_{m \in X} P_m,\) 中放置任意数量的元素，因此 $\phi_\prec$ 不是完备的。

## 参考文献

- [Bal07] J.T. Baldwin. 沃顿猜想，不可数模型重要吗？Notre Dame Journal of Formal Logic，第 1–14 页，2007。
- [Bal09] John T. Baldwin. 范畴性。University Lecture Notes 第 51 卷。美国数学学会，2009。www.math.uic.edu/~jbaldwin。
- [Bar75] J. Barwise，编辑。可容纳集合与结构。数理逻辑透视。Springer-Verlag，1975。
- [BK09] John T. Baldwin 和 Alexei Kolesnikov。范畴性、嵌合与驯性。以色列数学杂志，170，2009。另见 www.math.uic.edu/~jbaldwin。
- [BKS09] J.T. Baldwin, A. Kolesnikov, 和 S. Shelah。嵌合谱。符号逻辑杂志，74:914–928，2009。
- [BZ00] M. Bays 和 B.I. Zilber。任意特征代数闭域乘群的覆盖。预印本：arXiv math.AC/0401301，200??。
- [CK73] C.C. Chang 和 H. J. Keisler。模型理论。North-Holland，1973。第 3 版，1990。





[Dei77] Rainer Diessler. 最小模型。*符号逻辑杂志*，42:254–260，1977.

[FK0x] Sy-David Friedman 和 Martin Koerwien. 关于aecs中范畴性的绝对性。预印本，200x.

[Gao09] Su Gao. 关于可数结构自同构群。*符号逻辑杂志*，63:891–896，1996.

[GS86] R. Grossberg 和 Saharon Shelah. 关于具有序性质的无穷理论非同构模型数量的研究（A部分）。*符号逻辑杂志*，51:302–322，1986.

[GV06] R. Grossberg 和 M. VanDieren. 驯抽象初等类中来自一个后继基数的范畴性。*数理逻辑杂志*，6:181–201，2006.

[HK07] T. Hyttinen 和 M. Kesälä. 简单有限AEC中的迭稳性。*基础数学*，195(3):221–268，2007.

[Hod93] W. Hodges. *模型理论*. 剑桥大学出版社，1993.

[HS90] Bradd Hart 和 Saharon Shelah. 关于一阶理论 $T$ 在 $P$ 上的范畴性或 $\phi \in \mathbb{L}_{\omega_1\omega}$ 的范畴性可以在 $\aleph_k$ 处停止而对 $\aleph_0, \cdots, \aleph_{k-1}$ 成立。*以色列数学杂志*，70:219–235，1990.

[Jec87] T. Jech. *多重强迫*，*数学剑桥专题*第88卷。剑桥大学出版社，1987.

[Kei71] H.J. Keisler. *无穷逻辑模型理论*. 北荷兰，1971.

[Kir08] Jonathan Kirby. 抽象初等范畴。`http://arxiv.org/abs/1006.0894v1`，2008.

[Kue08] D. W. Kueker. 抽象初等类与无穷逻辑。*纯粹与应用逻辑年鉴*，页274–286，2008.

[Kun80] K. Kunen. *集合论：独立性证明导论*. 北荷兰，1980.

[Les05] Olivier Lessmann. 优秀类导论。载于Yi Zhang（编），《逻辑及其应用》，当代数学，页231–261。美国数学学会，2005.

[Lie] M. Lieberman. 可及范畴与aecs的比较。预印本：`www.math.lsa.umich.edu/~liebermm/vita.html`.

[Mal10] M. Mallickis. 关于承认完备左不变度量的波兰群。*符号逻辑杂志*，2010。即将发表：“符号逻辑杂志”.

[Mar] D. Marker. 描述集合论。2002年讲义；`http://www.math.uic.edu/~marker/math512/dst.pdf`.

[MW85] R. Mansfield 和 G. Weitkamp. *描述集合论的递归方面*. 牛津大学出版社，1985.

[Nad74a] Mark Nadel. 关于可接受集的更多 Löwenheim-Skolem 结果。*以色列数学杂志*，18:53–64，1974.

[Nad74b] Mark Nadel. Scott 句子与可接受集。*数学逻辑年刊*，7:267–294，1974.

[Sac72] G. Sacks. 饱和模型理论。Benjamin，马萨诸塞州Reading，1972.

[Sac90] G. Sacks. 高阶递归理论。Springer-Verlag，柏林海德堡，1990.

[She] Saharon Shelah. $\aleph_1$附近的抽象初等类。sb:88r修订自《非初等类分类II，抽象初等类》；见Shelah档案馆。

[She75] S. Shelah. $L_{\omega_1\omega}(Q)$中在 $\aleph_1$ 处范畴性的句子。*以色列数学杂志*，20:127–148，1975。论文48.

[She83a] S. Shelah. 非初等类分类理论。I. $\psi \in L_{\omega_1\omega}$ 的不可数模型数量（A部分）。*以色列数学杂志*，46:3:212–240，1983。论文87a.

[She83b] S. Shelah. 非初等类分类理论。I. $\psi \in L_{\omega_1\omega}$ 的不可数模型数量（B部分）。*以色列数学杂志*，46:3:241–271，1983。论文87b.

[She87] Saharon Shelah. 非初等类分类II，抽象初等类。载于J.T. Baldwin（编），《分类理论》（芝加哥，伊利诺伊州，1985年），页419–497。Springer，柏林，1987。第88页：美国-以色列分类理论会议论文集，芝加哥，1985年12月；《数学讲义》第1292卷。

[She99] S. Shelah. 具有嵌合性的抽象类的范畴性。*纯粹与应用逻辑年鉴*，98:261–294，1999。论文394。出版后修订请咨询Shelah。

[She01] Saharon Shelah. 当 $\kappa$ 为可测基数时，$L_{\kappa\omega}$ 中理论的范畴性，II部分。*数学基础*，170:165–196，2001.

[She09a] S. Shelah. 抽象初等类分类理论。逻辑研究。College Publications www.collegepublications.co.uk，2009。将论文88；600，705，734与引言E53合订。

[She09b] S. Shelah. 没有选择公理的模型理论？范畴性。*符号逻辑杂志*，74:361–401，2009.

[She0x] S. Shelah. 使用WGCH实例的 $\lambda^{++}$ 中的非结构。论文838，200x.

[Zil04] B.I. Zilber. 特征0代数闭域上的伪指数。*纯粹与应用逻辑年鉴*，132:67–95，2004.

[Zil06] B.I. Zilber. 特征0代数闭域乘法群的覆盖。*伦敦数学学会杂志*，页41–58，2006.

## K-平凡集绝非连续随机

George Barmpalias  
阿姆斯特丹大学逻辑、语言与计算研究所，  
荷兰阿姆斯特丹1090 GE邮政信箱94242号  
barmpalias@gmail.com  
http://www.barmpalias.net  

Noam Greenberg  
维多利亚大学数学、统计与运筹学学院，  
新西兰惠灵顿  
greenberg@msor.vuw.ac.nz  

Antonio Montalbán  
芝加哥大学数学系，  
美国伊利诺伊州芝加哥南大学大道5734号，60637  
antonio@math.uchicago.edu  

Theodore A. Slaman  
加州大学伯克利分校数学系，  
美国加利福尼亚州伯克利94720-3840  
slaman@math.berkeley.edu  

### 1. 引言

在[RS07, RS08]中，Reimann和Slaman提出了问题：“对于哪些无限二进制序列X，存在连续概率测度\(\mu\)，使得X相对于\(\mu\)是有效随机的？”。他们定义了NCR\(_1\)集合，即不存在这样的测度的二进制序列的集合（下面给出正式定义），并表明，例如，NCR\(_1\)是可数的，事实上NCR\(_1\)中的每个序列都是高算术的。在本文中，我们通过证明NCR\(_1\)包含所有图灵可归约到一个不完备的递归可枚举集合的集合，对NCR\(_1\)的理解作出了贡献。特别是，NCR\(_1\)包含所有K-平凡集。

### 1.1. 相对于连续测度的随机性

我们首先回顾精确表述该问题所需的基本定义。

### 记号 1.1.

- 对于\(\sigma \in 2^{<\omega}\)，\([\sigma]\)是\(2^\omega\)的基本开放子集，由所有扩展\(\sigma\)的\(X\)组成。类似地，对于\(2^{<\omega}\)的子集\(W\)，令\([W]\)为由基本开放集\([\sigma]\)（其中\(\sigma \in W\)）的并集给出的开放集。

- 对于\(U \subseteq 2^\omega\)，\(\lambda(U)\)表示\(U\)在一致分布下的测度。因此，\(\lambda([\sigma])\)为\(1/2^\ell\)，其中\(\ell\)是\(\sigma\)的长度。

定义1.2. 概率测度\(\mu\)在\(2^\omega\)上的一个表示\(m\)为每个\(\sigma \in 2^{<\omega}\)提供一组有理端点的区间序列，每个区间包含\(\mu([\sigma])\)，且长度单调收敛到0。

定义1.3. 假设\(Z \in 2^\omega\)。相对于Z的测试，或Z-测试，是在Z中递归可枚举的集合\(W \subseteq \omega \times 2^{<\omega}\)。对于\(X \in 2^\omega\)，X通过测试W当且仅当存在一个n，使得\(X \notin [W_n]\)。

定义1.4. 假设m表示\(2^\omega\)上的测度\(\mu\)，且W是一个m-测试。

- W对于\(\mu\)是正确的，当且仅当对所有n，\(\mu([W_n]) \le 2^{-n}\)。
- W对于\(\mu\)是Solovay-正确的，当且仅当\(\sum_{n<\omega} \mu([W_n]) < \infty\)。

定义1.5. \(X \in 2^\omega\)相对于\(\mu\)的一个表示m是1-随机的，当且仅当X通过每个对于\(\mu\)正确的m-测试。当m被理解时，我们说X相对于\(\mu\)是1-随机的。

根据Solovay的论证，参见[Nie09]，X相对于\(\mu\)的一个表示m是1-随机的，当且仅当对于每个对于\(\mu\)是Solovay-正确的m-测试，存在无穷多个n，使得\(X \notin [W_n]\)。

定义1.6. \(X \in \text{NCR}_1\)当且仅当不存在连续测度\(\mu\)的一个表示m，使得X相对于\(\mu\)的表示m是1-随机的。




在 [RS08] 中，Riemann 和 Slaman 表明，如果 \(X\) 不是高算术的，那么存在一个连续测度 \(\mu\)，使得 \(X\) 相对于 \(\mu\) 是 1-随机的。反之，Kjos-Hanssen 和 Montalbán（参见 [Mon05]）表明，如果 \(X\) 是可计数 \(\Pi^0_1\) 类的一个元素，那么不存在这样的连续测度使得 \(X\) 是 1-随机的。由于可计数 \(\Pi^0_1\) 类元素的 Turing 度在高算术集的 Turing 度中是 cofinal 的，NCR\(_1\) 中所表示的度所包含的 Turing 度中的最小理想，恰好是高算术集的 Turing 度。

在 [RStc] 中，Riemann 和 Slaman 提出了寻找 NCR\(_1\) 的自然 \(\Pi^0_1\)-范数，并理解其与将高算术集 \(X\) 映射到 \(X\) 首次被构造的序数的自然范数之间联系的问题。截至本文撰写时，该问题总体上仍然悬而未决，但在 [RStc] 中对于 \(X \in \Delta^0_2\) 已经解决。

假设 \(X \in \Delta^0_2\) 且对于所有 \(n\)，\(X(n) = \lim_{t \to \infty} X_t(n)\)，其中 \(X_t(n)\) 是 \(n\) 和 \(t\) 的可计算函数。令 \(g_X\) 成为该近似的收敛函数，即对于所有 \(n\)，\(g_X(n)\) 是最小的 \(s\)，使得对于所有 \(t \ge s\) 和所有 \(m \le n\)，\(X_t(m) = X(m)\)。令 \(f_X\) 成为通过迭代应用 \(g_X\) 得到的函数：\(f_X(0) = g_X(0)\) 且 \(f_X(n+1) = g_X(f_X(n))\)。

对于连续测度 \(\mu\) 的一个表示 \(m\)，粒度函数 \(s_m\) 将 \(n \in \omega\) 映射到由 \(m\) 表示的 \(\mu\) 中找到的最小 \(t\)，使得对于所有长度为 \(t\) 的 \(\sigma\)，\(\mu([\sigma]) < 1/2^n\)。注意，\(s_m\) 由 \(2^\omega\) 的紧致性而定义良好。

**Theorem 1.7** (Riemann 和 Slaman [RStc])。设 \(X\) 为一个 \(\Delta^0_2\) 集，并令 \(f_X\) 为如上定义的函数。如果 \(X\) 相对于 \(\mu\) 的表示 \(m\) 是 1-随机的，那么 \(\mu\) 的粒度函数 \(s_m\) 最终被 \(f_X\) 所界定。

在 Theorem 1.7 的证明中，\(s_m\) 最终界定 \(f_X\) 的可能性被排除，因为这将意味着 \(X\) 在 \(m\) 中是递归的，这与 \(X\) 是 1-随机的矛盾。既不函数界定另一个函数的可能性，通过为 \(\mu\) 直接构造一个 Martin-Löf 测试（使用 \(g\) 和 \(X\) 的递归近似，而 \(X\) 将无法通过该测试）来排除，这又与 \(X\) 是 1-随机的矛盾。

由此可见，对于 \(\Delta^0_2\) 集 \(X\)，存在一个相对于其 \(X\) 是 1-随机的连续测度，当且仅当存在一个连续测度，其粒度最终被 \(f_X\) 界定。后一个条件是算术的，再次通过紧致性论证。

### 1.2. K-triviality

K-triviality 是序列的一个性质，刻画了它们远离随机性的另一个方面。我们简要回顾这一概念及其周围的结果。完整的处理见 Nies [Nie09]。

对于 \(\sigma \in 2^{<\omega}\)，令 \(K(\sigma)\) 表示 \(\sigma\) 的前缀自由 Kolmogorov 复杂度。直观地，给定一个通用可计算 \(U\)，其定义域是 \(2^{<\omega}\) 中的反链，\(K(\sigma)\) 是最短的 \(\tau\) 的长度，使得 \(U(\tau) = \sigma\)。类似地，对于 \(X \in 2^\omega\)，令 \(K^X(\sigma)\) 表示 \(\sigma\) 相对于 \(X\) 的前缀自由 Kolmogorov 复杂度。即，\(K^X\) 由相对于 \(X\) 可计算的函数中通用的函数决定。

**Definition 1.8.** 一个序列 \(X \in 2^\omega\) 是 _K_-平凡，当且仅当存在一个常数 \(k\)，使得对于每个 \(\ell\)，\(K(X \upharpoonright \ell) \le K(0^\ell) + k\)，其中 \(0^\ell\) 是长度为 \(\ell\) 的 0 序列。

根据 Chaitin 和 Solovay 的早期结果以及 Nies 和其他人的后续结果，存在多种等价于 _K_-平凡的表述，以及 _K_-平凡集的多种性质。例如，_X_ 是 _K_-平凡，当且仅当对于每个序列 _R_，_R_ 相对于 \(\lambda\) 是 1-随机的，当且仅当 _R_ 相对于 _X_ 的 \(\lambda\) 是 1-随机的。

在下一节中，我们将应用以下内容。

**Theorem 1.9** (Nies [Nie09]，加强了 Chaitin [Cha76])。_如果 X 是 K-平凡的，那么存在一个递归可枚举且 K-平凡的集，它计算 X。_

以下引理源自 Nies 和其他人的工作 [Nie09]。

该性质的一些版本已被 Kučera 广泛使用，例如在 [Kuc85] 中。

**Lemma 1.10.** _假设 X 是 K-平凡，且_ \(\{U_e^X : e \in \omega\}\) _是一组一致的_ \(\Sigma^{0,X}_1\) _集族。那么，存在一个可计算函数 g 和一个_ \(\Sigma^0_1\) _集 V，其测度小于 1，使得对于每个 e，如果对于每个 oracle Z，_ \(\lambda(U_e^X) < 2^{-g(e)}\) _，那么_ \(U_e^X \subseteq V\)_。_

**Proof.** 令 \(((E_t^e))_{e \in \mathbb{N}}\) 为所有 oracle Martin-Löf 测试的一致序列。通用 oracle Martin-Löf 测试 \((T_i)\) 的标准构造（例如见 [Nie09]）给出一个递归函数 _f_，使得对于所有 \(e, i \in \mathbb{N}\)，\(\forall Z \subseteq \omega (E^Z_{f(e)} \subseteq T_i^Z)\)。令 \(T := T_2\) 且对于所有 \(e \in \mathbb{N}\)，\(f(e) := f(2,e)\)，这样对于所有 \(Y \in 2^\omega\)，\(\mu(T^X) \le 2^{-2}\) 且对于所有 \(e \in \mathbb{N}\)，\(E^X_{f(e)} \subseteq T\)。在 [KH07] 中，已表明 _X_ 是 _K_-平凡，当且仅当对于通用 oracle Martin-Löf 测试的某个成员 _T_，存在一个 \(\Sigma^0_1\) 类 _V_，使得 \(T^X \subseteq V\) 且 \(\mu(V) < 1\)。

现在，给定 oracle $\Sigma^0_1$ 类的一致枚举 $(U_e)$，我们有关于 $T$ 的以下性质：

存在一个递归函数 $g$ 使得对于每个 $e$，要么 $\exists Z \subseteq \omega (\mu(U_e^Z) \ge 2^{-g(e)-1})$，要么 $\forall Z \subseteq \omega (U_e^Z \subseteq T^Z)$。

要理解为什么这是正确的，请注意每个 $U_e$ 都可以有效地映射到 oracle Martin-Löf 测试 $(M_i)$，其中 $M_i^g = U_e^g[s_i]$，且 $s_i$ 是使得 $\mu(U_e^{Z_i}[s_i]) < 2^{-i-1}$ 的最大阶段（可能为无穷大）。在 $e$ 中有效地，我们可以得到 $(M_i)$ 的一个索引 $n$。由此可见，如果对于所有 $Z$，$\mu(U_e^Z) < 2^{-f(n)-1}$，那么 $U_e^X = M_{f(n)}^X = E_{f(n)}^{n,X} \subseteq T^X \subseteq V$。因此，$g(e) = f(n) + 1$ 即为所需。$\square$

### 1.3. Our results

直观地，$X \in \text{NCR}_1$ 断言 $X$ 相对于任何连续测度都不是有效随机的，而 $X$ 是 $K$-平凡断言相对于 $X$ 不会改变相对于均匀分布的随机性评估。在下一节中，我们将这两个概念联系起来。

Theorem 1.11. 每个 $K$-平凡集都属于 NCR$_1$。

一个递归可枚举（r.e.）集 $W$ 称为 *不完备*，如果它不计算停机问题 $\emptyset'$。

Theorem 1.12. 如果 $W$ 是一个不完备的 r.e. 集且 $X \le_T W$，那么 $X \in \text{NCR}_1$。

如上文所述，Theorem 1.12 蕴含 Theorem 1.11，因为每个 $K$-平凡集都可从一个 r.e. $K$-平凡集计算得出，且每个 $K$-平凡集都是不完备的。然而，我们相信 Theorem 1.11 直接证明中的技术具有独立的兴趣。

### 2. K-trivial sets and NCR$_1$

在本节中，我们证明 Theorem 1.11。

设 $Y$ 是 $K$-平凡的，并设 \(\mu\) 是带有表示 \(m\) 的连续测度；我们想要表明 \(Y\) 不是 \(\mu\)-随机的。假设为了矛盾，\(Y\) 是 \(\mu\)-随机的。根据 Theorem 1.9，设 \(X\) 是一个递归可枚举的 \(K\)-平凡序列，它计算 \(Y\)。令 \(f\) 为如上定义的迭代收敛函数，用于通过近似 \(X\) 对 \(Y\) 的计算而得到的 \(Y\) 的可计算近似。由于 \(X\) 是递归可枚举的，\(X\) 可以计算其自身枚举的收敛函数，因此 \(f\) 可从 \(X\) 计算得出。

令 \(s_m\) 为由 \(m\) 表示的 \(\mu\) 的粒度函数。根据 Theorem 1.7，\(f\) 最终支配 \(s_m\)。通过更改 \(f\) 的有限个值，我们可以假设 \(f\) 在所有地方都支配 \(s_m\)。因此，对于每个 \(n\)，
\(\mu([Y \upharpoonright f(n)]) \le 2^{-n}.\)

此外，我们可以假设 \(f\) 可以作为可计算函数 \(f(n, s)\) 的极限得到，使得对于所有 \(s\)，\(f(n - 1, s) \le f(n, s) \le f(n, s + 1)\)。

我们将构建一个 m-test \(\{S_i : i \in \omega\}\)，它对于 \(\mu\) 是 Solovay-correct 的，且 \(Y\) 不能通过它，从而得出结论 \(Y\) 不是 \(\mu\)-随机的。也就是说，我们计划构建 \(\{S_i : i \in \omega\}\) 作为一组一致的 \(\Sigma^0_1\)-m 集序列，使得 \(\sum_{i \in \omega} \mu(S_i)\) 有界，并且存在许多除有限个外的 \(i\) 使得 \(Y \in [S_i]\)。我们的构建将不是一致的。

\(X\) 的 K-triviality 以 Lemma 1.10 的形式被利用。设 \(V\) 和 \(g\) 由 Lemma 1.10 给出，其中 \(\{U^X_e : e \in \omega\}\) 是所有 \(\Sigma^0_1 X\) 集的列表。我们将在构建过程中构建一个 oracle \(\Sigma^0_1\) 类 \(\tilde{U}\)。我们使用递归定理来预先假设我们知道一个索引 \(e\)，使得 \(U = U_e\)。在构建过程中，我们将确保对于每个 oracle \(Z\)，\(\lambda(U^Z_e) < 2^{-g(e)}\)。Lemma 1.10 然后蕴含 \(U^X \subseteq V\)。设 \(a\) 表示 \(g(e)\)。由于 \(V\) 的测度小于 1，我们可以假设 \(a\) 足够大，使得 \(\lambda(V) + 2^{-a} < 1\)。

我们使用 \(X\) 作为可枚举集的近似，将 \(Y\) 的初始段的近似枚举到集合 \(S_i\) 中；我们依赖于 \(X\) 的 \(K\)-triviality 来保持 \(S_i\) 的总 \(\mu\)-测度有界。

对于每个 \(n > a\)，我们有一个要求 \(R_n\)，其任务是将 \(Y \upharpoonright f(n)\) 枚举到 \(S_n\) 中。令 \(y_{n,s} = Y_s \upharpoonright f(n, s)\) 为 \(Y \upharpoonright f(n)\) 在阶段 \(s\) 的近似。令 \(x_{n,s}\) 为计算 \(y_{n,s}\) 和 \(f(n, s)\) 所需的 \(X_s\) 的初始段。因此，如果 \(y_{n,s+1} \neq y_{n,s}\)，那是因为 \(x_{n,s+1} \neq x_{n,s}\)。在这种情况下，\(x_{n,s+1}\) 不仅与 \(x_{n,s}\) 不同，而且不可比。在阶段 \(s\)，\(R_n\) 想要将 \(y_{n,s}\) 枚举到 \(S_n\) 中，但在此之前，它将利用 \(U^X \subseteq V\) 这一事实进行确认。由于我们受限于保持 \(\lambda(U^X)\) 小于或等于 \(2^{-a}\)，我们将限制 \(R_n\) 最多将 \(2^{-n}\) 的测度枚举到 \(U^X\) 中。我们需要在将字符串枚举到 \(S_n\) 之前有一点安全保障，是因为我们必须确保 \(\sum_i \mu(S_i)\) 有界。为此，我们只有在看到等价的测度进入 \(V\) 时，才会将测度枚举到 \(S_n\) 中。

- 要求 \(R_n\) 的操作：
  - (1) 在 \(R_n\) 被初始化后的第一次，\(R_n\) 选择 \(2^\omega\) 的一个 clopen 子集 \(\sigma_n\)，其 \(m\)-测度小于 \(2^{-n}\)，并且与 \(V_s\) 和 \(U^X_s\) 不相交。



注意，由于 $V$ 和 $U^X_s$ 的度小于 $\lambda(V) + 2^{-a} < 1$，我们总能找到这样的开闭集。此外，我们可以选择 $\sigma_n$ 使其不同于其他要求 $R_i$（$i > a$）所选择的 $\sigma_i$。我们注意到，如果 $R_n$ 被初始化，$\sigma_n$ 的值可能会变化。

- (2) 要确认 $x_{n,s}$，要求 $R_n$ 将 $\sigma_n$ 枚举到 $U^{n,s}$ 中。除非 $X_s$ 在 $x_{n,s}$ 之下发生变化，否则不允许 $R_n$ 将任何其他内容枚举到 $U^X_s$ 中。这样，$R_n$ 始终只对 $U^X_s$ 中枚举的最多 $2^{-n}$ 度负责。

- (3) 然后，我们等待直到一个阶段 $t > s$，使得
  - (a) 要么 $x_{n,s} \not\subseteq x_{n,t}$（作为字符串），
  - (b) 或者 $\sigma_n \subseteq V_t$。

观察，如果 $x_{n,s}$ 实际上是 $X$ 的一个初始段，那么我们将有 $\sigma_n \subseteq U^X \subseteq V$。因此，我们最终会找到这样的阶段 $t$。

- 在情况 3(a) 中，我们重新开始处理 $R_n$。注意，在这种情况下，$\sigma_n$ 已经从 $U^X_t$ 中移出，因此在阶段 $t$ 时，$R_n$ 对 $U^X_t$ 内部不负责任何度。
- 在情况 3(b) 中，如果 $\mu([y_{n,t}]) < 2^{-n}$，则将 $y_{n,t}$ 枚举到 $S_n$ 中。（回顾，在枚举 $S_n$ 时，我们允许将 $\mu$ 的表示作为神谕使用。）

由于我们仅在 $\sigma_n$ 被枚举到 $V$ 时才枚举 $\mu$-度小于 $2^{-n}$ 的 $y_{n,t}$，因此有

\(\sum_i \mu(S_i) \le \lambda(V) < 1.\)

不难验证 $\lambda(U^X) \le \sum_{i=n+1}^\infty 2^{-n} = 2^{-n}$，因此我们实际上有 $U^X \subseteq V$。还要注意，一旦 $x_{n,s}$ 是 $X$ 的一个初始段，我们最终会将 $\sigma_n$ 枚举到 $V$ 中，并将 $Y$ 的一个初始段枚举到 $S_n$ 中。

这完成了定理 1.11 的证明。

### 3. 不完全 r.e. 度和 NCR$_1$

我们转向定理 1.12 的证明。设 $W$ 是一个不完全 r.e. 集，且 $X \le_T W$。

$W$ 是递归可枚举的且 $X \le_T W$ 这一事实意味着存在一个递归逼近 $X = \lim_t X_t$，使得模函数 $g_X$ 在 $W$ 中是递归的，因此 $f_X \le_T W$。

假设，为了矛盾，$X$ 相对于连续度量 $\mu$ 的表示 $m$ 是 1-随机的。根据定理 1.7，通过在有限多个输入上更改 $f_X$，我们得到一个函数 $f \le_T W$，它界定了粒度函数 $s_m$。令 $h(n) = X | f(n)$。所以 $h \le_T W$，且对所有 $n$，$\mu(\{h(\langle n\rangle)\}) < 2^{-n}$。

设 $J$ 为一个通用部分递归函数。对于 $n \in \mathbb{N}$，若 $n \in \text{dom } J$ 且 $J(n)$ 是满足 $\mu(J(n)) < 2^{-n}$ 的二进制字符串，则令 $U_n = \{J(n)\}$；否则，$U_n$ 为空。那么测试 $U$ 在 $m$ 中是递归可枚举的，且对 $\mu$ 正确。由于 $X$ 必须通过 $U$，我们看到对于所有 $n \in \text{dom } J$，$h(n) \neq J(n)$。

函数 $h$ 是对角非递归的。根据 Jockusch [Joc89]，$h$ 计算一个无固定点函数。这与 Arslanov 的完备性准则 [Ars81] 矛盾，该准则指出不完全 r.e. 集不能计算无固定点函数。

这完成了定理 1.12 的证明。

哪些 $\Delta^0_2$ 集属于 NCR$_1$ 的问题仍然悬而未决。

## References

- [Ars81] 马拉特·阿斯拉诺夫。关于定点定理的一些推广。《苏联数学》，25:1-10, 1981。译自 Izvestiya Vysshikh Uchebnykh Zavedenii Matematika。
- [Cha76] 格雷戈里·J·蔡坦。递归无穷串的信息论特征。《理论计算机科学》，2(1):45-48, 1976。
- [Joc89] 卡尔·G·乔库斯（小）。无固定点函数的度。载于《逻辑、方法论与科学哲学》，VIII（莫斯科，1987），Stud. Logic Found. Math. 第 126 卷，第 191-201 页。北荷兰出版社，阿姆斯特丹，1989。
- [KH07] 比约恩·约斯-汉森。对随机实数低且正度量支配。《美国数学会会刊》，135(11):3703-3709（电子版），2007。
- [Kuc85] 安托宁·库切拉。度量、$\Pi^0_1$-类与 PA 的完全扩展。载于《递归理论周（奥伯沃尔芬哈赫，1984）》，*Lecture Notes in Math.* 第 1141 卷，第 245-259 页。施普林格出版社，柏林，1985。
- [Mon05] 安东尼奥·蒙塔尔班。超越算术。康奈尔大学博士论文，2005。
- [Nie09] 安德烈·尼斯。《可计算性与随机性》，《牛津逻辑指南》第 51 卷。牛津大学出版社，牛津，2009。
- [RS07] 扬·赖曼和西奥多·A·斯拉曼。概率度量与有效随机性。预印本，2007。
- [RS08] 扬·赖曼和西奥多·A·斯拉曼。度量及其随机实数。预印本，2008。
- [RSte] 扬·赖曼和西奥多·A·斯拉曼。从不连续随机序列的结构。准备中，无日期。

## 极限单调函数及其应用

Rodney G. Downey
数学、统计与运筹学系
惠灵顿维多利亚大学，P.O. Box 600
惠灵顿 6140，新西兰
rod.downey@ecs.vuw.ac.nz

Asher M. Kach
数学系
康涅狄格大学 – 斯托尔斯分校
美国康涅狄格州斯托尔斯分校礼堂路 196 号，06269
asher.kach@uconn.edu

Daniel Turetsky
数学、统计与运筹学系
惠灵顿维多利亚大学，P.O. Box 600
惠灵顿 6140，新西兰
dan.turetsky@msor.vuw.ac.nz

我们概述了关于极限单调函数和集合的已知结果，并讨论了它们在有效代数和可计算模型论中的应用。此外，我们刻画了 *完全极限单调* 的可计算枚举度，表明在 $\mathbf{Q}$ 上支持严格递增的 $\mathbf{0}'$-极限单调集并不捕捉具有可计算强 $\tau$-表示的集合，并研究了集合的极限单调谱。

**关键词和短语：** 极限单调函数。

### 1. Introduction

可计算性理论早期用于证明数学中各种过程在算法上不可解的应用往往是将停机问题粗糙地编码到相关数学结构中。

第一和第二作者的研究得到了新西兰马斯登基金的支持，后者通过博士后奖学金。第三作者的研究得到了 VIGRE 奖学金和威斯康星大学研究生院的研究助理金的支持。

一个经典例子是 Novikov-Boone 对有限表示群中字问题不可判定性的证明（参见 [3]、[4]、[5]、[6]、[7] 和 [26]）。在那个证明中，一个有限表示群是围绕给定的图灵机四元组描述构建的，类似于有限表示半群中字问题不可判定性的证明（参见 [28]），然后利用代数使机器的动作在群中得到忠实表示。正如 Post 所指出的（参见 [27]），在许多情况下，只需将停机问题作为一个集合来编码就足够了，例如哥德尔不完备性定理的证明。

可计算模型论，后来还有逆数学，指向了更复杂的编码。在可计算模型论中，传统上我们假设给定一个结构，其元素由整数编码，其开放图是可计算的。特别是，一个可计算线性序简单地是 \((A : \le)\)，其中宇宙 \(A \subseteq \omega\) 是可计算的，序关系 \(\le\) 是 \(A \times A\) 上的可计算关系。序是寻找除停机问题外的编码的自然场所，因为在低层次将集合编码进去相当困难，因为用一个量词可定义的内容很少。更复杂编码的最早应用之一归功于 Feiner（参见 [12]），他展示了如何通过有限最大块集将一个 \(\Sigma^0_3\) 集编码到可计算线性序中，即一组有限的点集，全部相邻，使得左右端点都是极限点。Feiner 定理的经典应用之一是构造一个 \(0'\)-可计算线性序，它在经典意义上与任何可计算序不同构，通过以相对化形式应用此结果，并注意到存在集合 \(S\)，它们是 $\Sigma^0_3$-可计算但不是 $\Sigma^0_3$-可计算的。

后来，Lerman 研究了此类编码，其中有限最大块由序类型 $\zeta$ 分隔。

**定义 1.1.** 集合 $S = \{n_0 < n_1 < n_2 < ...\}$ 的强 $\zeta$-表示是线性序

\[
\zeta + n_0 + \zeta + n_1 + \zeta + n_2 + \dots
\]

集合 $S = \{n_0 < n_1 < n_2 < ...\}$ 的弱 $\zeta$-表示是线性序

\[
\zeta + n_{f(0)} + \zeta + n_{f(1)} + \zeta + n_{f(2)} + \dots
\]

其中 $f$ 为某个（全定义的）满射函数。




定理 1.2 (Lerman [25])。集合 $S$ 具有可计算的强 $\zeta$-表示当且仅当 $S$ 是 $\Delta^0_3$。集合 $S$ 具有可计算的弱 $\zeta$-表示当且仅当 $S$ 是 $\Sigma^0_3$。

将高层集合编码为某些代数对象的代数不变量的技术有许多应用。这些应用包括（阿贝尔）群论、环论、逻辑、格论等。此处我们将读者引向 [2] 以获取此类示例。

从 Khisamiev 的工作开始（参见 [21]），当人们意识到 *不仅集合的算术复杂性很重要，而且集合的形成方式也很重要* 时，更微妙的考量进入了此类编码中。Khisamiev 的直觉是可计算性关注动态枚举，这一事实对可计算结构中的对象有影响。Khisamiev 的例子是在阿贝尔 $p$-群中，我们稍后将看他的例子，但我们关注的性质最好通过询问哪些等价结构是可计算的来说明。请注意，如果我们有一个可计算的等价关系 $\equiv$，那么 $[x]_\equiv$，即 $x$ 的等价类，具有以下重要属性：*它只会变大！* 也就是说，在 $x$ 进入关系的宇宙的阶段，我们可能会发现 $[x]_\equiv$ 有 $n$ 个元素。在后续阶段，该类只能增加元素。这种现象由极限单调性捕获。

**定义 1.3。** 一个函数 $F$ 是 *极限单调的* 如果存在一个可计算的近似函数 $f(\cdot, \cdot)$，使得对于所有 $x$，

- (i) $F(x) = \lim_s f(x, s)$。
- (ii) 对于所有 $s$，$f(x, s) \leq f(x, s + 1)$。

一个集合 $S$ 是 *极限单调的* 如果它是某个极限单调函数的值域。

证明以下结论的论证非常简单。

**定理 1.4** (Calvert, Cenzer, Harizanov, 和 Morozov [8])。一个具有无穷多个类的等价结构 $\mathcal{E}$ 是可计算的，当且仅当存在一个极限单调函数 $F$（值域为 $\omega \cup \{\infty\}$），使得在 $\mathcal{E}$ 中对于每个 $\kappa \in \omega \cup \{\infty\}$，恰好有 $|\{x : F(x) = \kappa\}|$ 个大小为 $\kappa$ 的类。

我们将定理 1.4 的证明留给读者。定理 1.4 可以重新表述为：可计算等价结构的可计算同构类型由极限单调函数指定。

事实证明，文献中有许多关于极限单调性的应用，我们将在本文中探讨其中一些。这些应用包括线性序、树、$p$-群、\(\aleph_1\)-范畴结构的可计算谱以及素模型周围的一般可计算模型理论中的许多问题。这些应用中的许多要求该概念以相对化形式应用，我们将探讨这一点，并证明关于此类集合的一些一般定理。

由于极限单调集合与应用之间的联系，我们将尝试理解在给定度以下何时可以找到非极限单调集合。因此我们引入以下概念。

**定义 1.5。** 一个度 \(\mathbf{a}\) 是 *完全极限单调的* 如果每个集合 \(B \le_T \mathbf{a}\) 是极限单调集合。

我们证明以下结果。

**定理 1.6。** 一个可枚举度 \(\mathbf{a}\) 是 *完全极限单调的* 当且仅当 \(\mathbf{a}$ 不是高度的。

因此，例如，如果一个非高度的可枚举度 \(\mathbf{a}$ 可以计算一个集合，那么存在一个可计算的等价结构，其类的大小恰好是那些大小。

此外，我们将探讨极限单调性似乎不够，但某些变体足够的情况，例如 \(\eta$-表示。在这里，我们将展示对于强 \(\eta$-表示的问题，Kach 和 Turetsky（参见 [20]）引入的极限单调性变体是不够的。

**定理 1.7** (Turetsky)。存在一个集合 $S$ 具有可计算的强 $\eta$-表示，但在 $\mathbb{Q}$ 上不是支持严格递增的 $\mathbf{0}'$-极限单调的。

在最后一节中，我们引入了一个新概念，我们称之为集合的 *极限单调谱*。这里的想法是，我们希望将极限单调性与不可解度之间的关系在更抽象的环境中重新表述。这导致了以下定义。

**定义 1.8。** 如果 $S \subseteq \omega$ 是任何非空集合，定义 $S$ 的 *极限单调谱*（记为 LMSpec($S$)）为集合

\(\text{LMSpec}(S) := \{ \mathbf{a} : S \text{ is }\mathbf{a}\text{-limitwise monotonic} \}.\)

除了重新表述现有结果外，我们还展示如果 $\mathbf{a} < \mathbf{b}$，那么存在一个集合 $S$ 使得 $\mathbf{a} \notin \text{LMSpec}(S)$ 且 $\mathbf{b} \in \text{LMSpec}(S)$。虽然我们不进一步发展这个主题，但我们相信这可能有更广泛的应用。

### 2. 极限单调函数与集合

为了理解极限单调集合的第一步，自然地确定它们在算术层次结构中的位置。同样重要的是认识到，成为极限单调集合不是度不变的。

**定理 2.1** (民间定理)。

- (i) 如果 A 是极限单调集合，那么 A 是 \(\Sigma^0_2\)。
- (ii) 如果 A 是 \(\Sigma^0_2\)，那么 A \(\oplus \omega$ 是极限单调集合。

_证明._ (i) 设 f 是见证 A 是极限单调集合的可计算近似函数。那么 $n \in A$ 当且仅当 \((\exists x)(\exists s)(\forall t \ge s)[f(x,t) = n]\)。

(ii) 设 A 是 \(\Sigma^0_2$，即 $n \in A$ 当且仅当 \((\exists s)(\forall t)[R(n, s, t)]\)。为方便起见，我们假设 \((\forall n)[\neg R(n, 0, 0)]\)。那么

```
\(f(n, s, t) = \left\{ \begin{array}{ll} 2n & \text{if } (\forall t' < t) [R(n, s, t')], \\ 2n + 1 & \text{otherwise,} \end{array} \right.\)
```

见证 A \(\oplus \omega$ 是极限单调集合。\(\square\)

后者基本上是 Lerman 的想法（参见 [25]）。如那里隐含地指出，此结果推广到任何非免疫的 \(\Sigma^0_2$ 集合来代替 \(\omega$。确实，不难证明任何包含无限极限单调集合的 \(\Sigma^0_2$ 集合本身也是极限单调集合。

可能会诱人地猜测每个 \(\Sigma^0_2$ 集合都是极限单调集合，但这并不正确。虽然每个可枚举集合显然是极限单调的，但并非每个 d.c.e. 集合都是极限单调集合。回顾，如果存在可枚举集合 B 和 C 使得 A = B - C，则集合 A 是 d.c.e.。

**定理 2.2** (Khoussainov, Nies, 和 Shore [23])。存在一个 \(\Delta^0_2$ 集合 A，实际上是一个 d.c.e. 集合 A，它不是极限单调集合。

_证明_ (草图)。我们构造一个满足以下要求的 d.c.e. 集合 A：

- \(\mathcal{R}_e$ : 函数 \(\varphi_e(\cdot, \cdot)$ 不见证 A 是极限单调集合。

为了满足 \(\mathcal{R}_0$，我们选取一个见证 \(n_0$ 并将 \(n_0$ 放入 A。然后我们等待某些 x 和阶段 \(t_0 > n_0$ 使得 \(\varphi_0(x, t_0) = n_0$。在这样的阶段 \(t_0$，我们移除 A 中当前介于 \(n_0$ 和 \(t_0$ 之间的所有元素，并只允许大于 \(t_0$ 的元素 n 进入 A。我们维持这个 \(\mathcal{R}_0$ 限制，直到找到一个阶段 \(t_1 > t_0$ 和数字 \(n_1 > n_0$ 使得 \(\varphi_0(x, t_1) = n_1$ 且 \(n_1$ 在 A 中。在这样的阶段 \(t_1$，我们将 \(n_0 + 1$ 放入 A。然后我们重复这个过程，将介于 \(n_1$ 和 \(t_0$ 之间的所有元素移出 A，释放之前的 A 限制，并只允许小于 \(t_0$ 或大于 \(t_1$ 的元素 n 进入 A。

如果对于每个 i 我们找到一个阶段 \(t_i$ 和数字 \(n_i$，那么 \(\varphi_0(x, s)$ 的值趋于无穷，满足 \(\mathcal{R}_0$。较低优先级的策略 \(\mathcal{R}_e$ 可以在这个 \(\mathcal{R}_0$ 限制 "后面" 进行。如果相反地存在一个 i 使得 \(t_i$ 和 \(n_i$ 从未找到，那么 \(\lim_s \varphi_0(x, s) \neq A$，满足 \(\mathcal{R}_0$。较低优先级的策略可以在这个有限限制 "上方" 进行。

策略的交互是直接的，每个策略猜测较高优先级的策略是有限结果还是无限结果。

因此，极限单调性不是度不变的，因为定理 2.2 中的集合 A 不是极限单调的，但根据定理 2.1，\(A \oplus 0'$ 是极限单调的。

在极限单调集合的定义中，我们没有对元素在 F 的值域中出现的次数施加限制。人们可能会认为这样的限制会给出一个更强的概念，但事实证明并非如此。

**定理 2.3** (Harris [14])。如果 F 是具有无限值域的极限单调函数，那么存在一个单射极限单调函数 G 使得 range(F) = range(G)。

证明。修正 F 的一个极限单调近似 f，我们为 G 定义一个极限单调近似 g。确实，我们定义

```
g(m,s) = {
  0 if m >= s,
  f(n,t) otherwise, where (n,t) is least with t >= s so that
  f(n,t) != g(x,s) for all x < m and f(n,t) >= g(m,s - 1).
}
```

由于 g 显然是可计算的（注意 {n,t} 必须存在，因为 range(F) 是无限的）且非递减，只需论证对于所有 m，G(m) = lim_s g(m,s) 存在，G 是单射的，且 range(F) = range(G)。

归纳法确定对于所有 m，极限 G(m) 存在。确实，如果 G(0), ..., G(m-1) 都存在，则在达到这些极限之后固定一个阶段。那么



要么对所有 \(s\) 都有 \(g(m,s) < \max\{G(0),\dots,G(m-1)\}\)（在这种情况下 \(G(m)\) 存在），要么存在一个 \(s_0 \in \omega\) 使得 \(g(m,s_0) > \max\{G(0),\dots,G(m-1)\}\)。在后一种情况下，定义 \(g(m,s)\) 时使用的 \(n\) 的值只能有限次变化，由此可知 \(G(m)\) 会执行。

\(G\) 的单射性源于 \(g\) 在每个阶段都是单射的，即如果 \(m \neq m'\)，则 \(g(m,s) \neq g(m',s)\)。

最后，我们论证 \(\text{range}(F) = \text{range}(G)\)。由于 \(\text{range}(G) \subseteq \text{range}(F)\) 显而易见，我们通过对 \(n\) 进行归纳来证明对于所有 \(n \in \omega\) 都有 \(F(n) \in \text{range}(G)\)。如果 \(F(0),\dots,F(n-1) \in \text{range}(G)\)，则固定一个阶段 \(s_0\)，使得对于所有 \(s \ge s_0\) 和 \(k \le n\) 都有 \(F(k) = f(k,s)\)，并且对于所有 \(s \ge s_0\) 以及见证 \(F(0),\dots,F(n-1) \in \text{range}(G)\) 的 \(m\) 都有 \(g(m,s) = F(k)\)。那么在阶段 \(s_0\)（前提是 \(s_0 > n\)），要么存在某个 \(x < s_0\) 使得 \(g(x,s_0) = f(m,s_0)\)，要么 \(g(s_0,s_0)\) 将被定义为 \(F(n) = f(n,s_0)\)。在前一种情况下，要么 \(G(x) = F(n)\)，要么存在某个 \(y < x\) 使得 \(G(y) = F(n)\)；在后一种情况下，要么 \(G(s_0) = F(n)\)，要么存在某个 \(y < s_0\) 使得 \(G(y) = F(n)\)。因此 \(F(n) \in \text{range}(G)\)。

由于其在应用中的用途，自然会想知道哪些度计算出一个不是极限单调集的集合。这促使我们提出完全极限单调度的概念（回顾定义 1.5）。

### 定理 2.4. 一个可枚举度 \(a\) 是完全极限单调的当且仅当 \(a\) 不是高的。

**证明（<=）。** 我们证明如果 \(a\) 是高的，那么它计算出一个不是极限单调集的集合。固定一个可枚举集合 \(A \in a\) 及其枚举 \(\{A_s\}_{s \in \omega}\)，由于 \(a\) 是高的，存在一个 \(A\)-可计算函数 \(f^A\)，它相对于所有可计算函数的类是主导的。用 \(g\) 表示 \(f^A\) 的使用量，因此 \(g(n)\) 是计算 \(f^A(n)\) 的使用量。我们构建一个集合 \(S \le_T A\)（我们通过 \(S = f^A\) 来见证这一点），通过对所有候选近似函数 \(\{\varphi_i\}_{i \in \omega}\) 进行对角化，使得 \(S\) 不是一个极限单调集。我们引入显而易见的要求。

\(\mathcal{R}_t :\) 函数 \(\Phi_t\) 不见证 \(S\) 是一个极限单调集。

满足 \(\mathcal{R}_t\) 的策略与定理 2.2 中的类似，只不过这里我们需要一个 \(A\)-许可来移除放入 \(S\) 中的见证 \(n_0\)。由于这个 \(A\)-许可可能永远不会出现，因此需要选择另一个见证 \(n_1\) 并重新启动此过程。我们构建一个可计算函数 \(h\)，每当需要这个许可时就扩展它。\(f^A\) 是主导的这一事实将保证最终某个见证会获得一个 \(A\)-许可，否则 \(f^A\) 将不会主导 \(h\)。

### \(\mathcal{R}_i\) 的策略：

- (1) 令 \(k := 0\)。
- (2) 令 \(s_k\) 为使用 \(k\) 的值被赋予的阶段。
- (3) 选择一个整数 \(n_k\)，并通过定义 \(\Gamma^{A[g(n_k)]}(s_k)[n_k] := 1\) 将 \(n_k\) 放入 \(B\)。
- (4) 等待一个列 \(x_k\)，使得 \(\varphi_i(x_k, s) = n_k\)。
- (5) 对于 \(n \le n_k\)，如果 \(h(n)\) 尚未定义，则定义 \(h(n) := f^A(n_k)\)。
- (6) 等待 \(A_s \mid (g(n_k)[s_k]) \neq A_{s_k} \mid (g(n_k)[s_k])\)。在等待期间，递增 \(k\) 并返回步骤 2。
- (7) 如果看到一个 \(A\)-许可，则通过定义 \(\Gamma^{A_s[\ell][g(n_\ell)](n_\ell)} := 0\) 移除所有 \(\ell \ge k\) 的 \(n_\ell\) 从 \(B\) 中，并取消所有 \(\ell > k\) 的 \(n_\ell\) 的所有工作。
- (8) 对于所有 \(\ell \ge k\)，保持 \(n_k\) 不在 \(B\) 中，并等待 \(\varphi_i(x_k, s)\) 增加到当前在 \(B\) 中的某个 \(m\)。
- (9) 以 \(m\) 代替 \(n_k\)、以 \(s\) 代替 \(s_k\) 返回步骤 5。

当然，如果策略在步骤 4 中花费有限多个阶段处理某个 \(n_k\)，那么 \(\mathcal{R}_i\) 得到满足，因为 \(n_k \in S\) 且 \(n_k \notin \text{range}(\Phi_i)\)。如果策略在步骤 8 中花费共尾多个阶段处理某个 \(n_k\)，那么 \(\Phi_i(x_k) \notin S\)。如果策略对某个 \(k\) 无限多次返回步骤 5，那么 \(\mathcal{R}_i\) 得到满足，因为 \(\Phi_i(x_k)\) 未定义（具有无限极限）。然而，必定是其中一种情况，因为如果我们对所有 \(k\) 在步骤 6 中等待共尾多个阶段，那么 \(h\) 不被 \(f^A\) 主导，这产生了矛盾。

与之前一样，策略之间的交互是直接的，每个策略都在猜测更高优先级的策略是有限结果还是无限结果。由于存在（无限多个）在任何神谕上都为空的函式，因此得到的集合 \(B\) 是非空的（确实是无限的）。

**证明（\(\Leftarrow\)）。** 固定一个非高的可枚举度 \(\mathbf{a}\) 和一个可枚举集合 \(A \in \mathbf{a}\) 及其近似 \(\{A_s\}_{s \in \omega}\)，我们证明每个无限集合 \(B \le_T A\)（例如 \(B = \Psi^A\)）都是一个极限单调集。我们通过用 \(A\) 的近似运行 \(\Psi^A\) 来近似 \(B\)。令 \(B_s\) 表示我们在阶段 \(s\) 的近似，即令 \(B_s = \Psi^A[s]\)。我们递归地枚举 \(B_s\) 的一个子集如下：

```
$b_0^* = \min B_s$
$b_{n+1}^* = \min\{b \in B_s \mid (\forall t \le s)[b > b_n^*]\}$.
```

在继续之前，我们论证对于所有 \(n\)，\(\lim_n b_n^*\) 存在。

### 主张 2.4.1. 对于每个 \(n\)，序列 \(\{b_n^*\}_{t \in \omega}\) 收敛到一个有限极限。

证明。显然，我们有 \(\min B = \lim_n b_n^*\)。假设 \(\lim_n b_n^*\) 存在，我们证明 \(\lim_n b_{n+1}^*\) 存在。由于按假设 \(\lim_n b_n^*\) 存在，集合 \(\{b_n^*\}_{s \in \omega}\) 是有限的，因此我们可以令 \(b \in B\) 为大于所有这些值的最小元。令 \(s_0\) 为一个阶段，到该阶段 \(B\) 在 \(b\) 上已收敛且 \(b_n^*\) 已收敛。那么对于任何阶段 \(s > s_0\)，我们有 \(b_{n+1}^* = b\)。

有了这个，我们定义一个全函数 \(f = \Gamma^A\)。利用 \(f\) 作为全可计算函数类的主导函数失败的一个见证，我们证明 \(B\) 是一个极限单调集。作为准备，让 \(\{\varphi_i\}_{i \in \omega}\) 成为所有部分可计算函数的一个有效列表，并具有这样的性质：\(\varphi_{i,s}(n)\downarrow\) 暗示对于所有 \(m < n\) 都有 \(\varphi_{i,m}(n)\downarrow\)。

最初，对于所有 \(n\)，我们定义 \(\Gamma^{A_0}(n) = 0\)，使用量为 \(\psi(b_0^*)\)。在阶段 \(s + 1\)，如果 \(\Gamma^{A_s}(n)\) 未定义，我们通过 \(\Gamma^{A_s}(n) = \max\{\varphi_{i,s}(n) : i < n \text{ and } \varphi_{i,s}(n)\downarrow\} + 1\) 来定义它，使用量为 \(\psi(b_n^*)\)。

根据主张 2.4.1 的结果，可知 \(\psi(b_n^*)\) 收敛。因此 \(f\) 是一个全 \(A\)-可计算函数。由于 \(f\) 是非高的，我们可以固定一个索引 \(k\)，使得 \(\varphi_k\) 是一个 \(f\) 不主导的全可计算函数。由此，如前所述，我们构建一个 \(B\) 的极限单调近似 \(h\)。

**构造：** 在阶段 \(s = 0\)，我们对所有 \(x\) 定义 \(h(x, 0) = 0\)。在阶段 \(s + 1\)，如果自阶段 \(s\) 以来 \(\varphi_k\) 在任何新值上都未收敛，我们对所有 \(x\) 定义 \(h(x, s + 1) = h(x, s)\)。如果在阶段 \(s\) 某个 \(n \le s\) 上 \(\varphi_k(n)\) 新收敛，那么对于每个 \(b \in B_x\) 且 \(b \le b_n^*\)，我们选择一个先前未使用的 \(x\) 并定义 \(h(x, s + 1) = b\)。对于每个 \(h(x, s) \notin B_x\) 的 \(x\)，我们定义 \(h(x, s + 1) = b_m^*\)，其中 \(m \le n\) 是使得 \(b_m^* > h(x, s)\) 的最小 \(m\)。对于所有其他 \(x \le s\)，我们定义 \(h(x, s + 1) = h(x, s)\)。

**验证：** 我们验证 \(h\) 是 \(B\) 的一个极限单调近似。按构造，函数 \(h\) 是全且可计算的。定义 \(H(x) = \lim_s h(x, s)\)。我们验证 \(H(x)\) 存在，并且 \(H\) 见证 \(B\) 是一个极限单调集。

**主张 2.4.2.** 函数 \(H\) 是全的。

证明。固定一个整数 \(x\)，我们可以假设存在一个阶段 \(s_0\) 使得 \(h(x, s_0) > 0\)（否则 \(H(x) = 0\)）。令 \(n\) 为一个整数，使得 \(\varphi_k(n)\) 在阶段 \(s_0\) 之前未收敛，且 \(\varphi_k(n) \ge f(n)\)。令 \(s_1 > s_0\) 为 \(\varphi_k(n)\) 收敛的阶段。那么 \(b_n^{s_1}\) 必然在阶段 \(s_1\) 之前已收敛。根据我们假设 \(\varphi_k(n)\) 在任何 \(m > n\) 的 \(\varphi_k(m)\) 之前收敛，我们有 \(h(x, s_1) \le b_n^{s_1}\)。因此 \(H(x) \le b_n^{s_1}\)。

### 主张 2.4.3. 函数 \(H\) 枚举 \(B\)。

证明。对于任何 \(b \in B\)，选择一个阶段 \(s_0\) 使得 \(B_s\) 在 \(b\) 上已收敛，并选择一个 \(n\) 使得 \(b_n^{s_0} > b\)。当 \(\varphi_k\) 在任何 \(m > n\) 上收敛时，将创建一个 \(x\) 使得 \(h(x, s) = b\)，并且在以后的 \(s\) 中这永远不会改变。因此 \(H(x) = b\)。

对于任何 \(c \notin B\)，选择一个阶段 \(s_0\) 使得 \(B_s\) 在 \(c\) 上已收敛，并选择一个 \(n\) 使得 \(b_n^{s_0} > c\)。当 \(\varphi_k\) 在任何 \(m > n\) 上收敛时，任何 \(h(x, s) = c\) 的 \(x\) 都会改变其值。因此，不存在任何 \(x\) 使得 \(H(x) = c\)。

这完成了证明。

定理 2.4 中关于 \(\mathbf{a}\) 是可枚举的的假设是非常必要的，如下面的结果所示。

### 定理 2.5 (Hirschfeldt, R. Miller, and Podzorov [15]). 存在一个低的 \(\Delta_2^0\) 集合 \(A\)，它不是一个极限单调集。

**证明（草图）。** 除了定理 2.2 的 \(\mathcal{R}_e\) 要求外，我们还满足标准的低度要求：

```
$\mathcal{N}_e : \exists^\infty s [\Psi_e^A(e)[s] \downarrow] \implies \Psi_e^A(e) \downarrow .$
```

为了允许在定理 2.2 的 \(\mathcal{R}_e\) 要求存在的情况下满足 \(\mathcal{N}_e\)，我们利用 \(A\) 是 \(\Delta_2^0\) 的事实。更具体地说，我们允许 \(j < e\) 的 \(\mathcal{R}_j\) 损害 \(\mathcal{N}_e\)。这看起来似乎有问题，因为 \(\mathcal{R}_j\) 的动作可能是无限的。然而，情况并非如此。

例如，考虑一个单个更高优先级的 \(\mathcal{R}_j\) 要求。如果我们处于一个阶段，看到某个计算 \(\Psi_e^A(e)[s] \downarrow\) 且使用量 \(\psi_e^A(e)[s]\) 小于当前用于 \(\mathcal{R}_j\) 的数字 \(n_i\)，那么 \(\mathcal{N}_e\) 可以声明对 \(A \upharpoonright \psi_e^A(e)[s]\) 的控制并毫无顾忌地保存该计算。另一方面，可能 \(\mathcal{R}_j\) 正在指向低于使用量 \(\psi_e^A(e)[s]\) 的某个 \(n_i\)。在这种情况下，\(\mathcal{N}_e\) 将做的是声明控制并以优先级 \(e\) 限制 \(A\) 的这部分。当然，\(\mathcal{R}_j\) 以后可以损害这一点，但当它这样做时，它必须移动到一个新的 \(n_{i+1}\)，并且这个值会很大。可能会发生在某个阶段 \(s' > s\)，\(\mathcal{N}_e\) 再次尝试保存某个新计算 \(\Psi_e^A(e)[s'] \downarrow\)，并且这个新计算可能被 \(\mathcal{R}_j\) 损害。





again. 但一旦我们选取另一个 \(n_{i+2}\)，我们注意到 \(\mathcal{R}_j\) 只关心大于 \(n_{i+1} > \psi^c_v(e)[s]\) 的数。由于不对 \(\mathcal{R}_j\) 造成损伤，我们可以恢复阶段 \(A \mid (\psi^c_v(e)[s])[s] = A \mid \psi^c_v(e)[s]\)，然后进行该计算 \(\Psi^A(e)[s] = \Psi^A(e)[s]\)，且未来不会再受到 \(\mathcal{R}_j\) 的损伤。

通过这种方式，利用有限损伤论证，我们可以满足所有 \(\mathcal{N}_c\)。\(\square\)

本节的最终结果是关于 \(\Pi^0_1\) 树的基定理。其证明不具启发性，因此我们省略它。

**定理 2.6** (J. Miller [20]). 如果 \(P \subseteq 2^\omega\) 是一个包含非空集合的 \(\Pi^0_1\) 类，那么 \(P\) 包含一个限度单调集。

例如，存在既是 1-随机又是 DNR\(_2\) 的限度单调集。

### 3. 限度单调函数与集合的应用

虽然等价结构看起来是限度单调集应用于有效代数中最简单的应用，但从历史上看，限度单调函数是由 Khisamiev 引入的，作为刻画长度为 \(\omega\) 的可计算约化阿贝尔 \(p\)-群的一种手段（参见 [21]）。在那里，这些函数被称为 \(s\)-函数。

**定理 3.1** (Khisamiev [21]). 长度为 \(\omega\) 的约化阿贝尔 \(p\)-群 \(\mathcal{G}\) 是可计算的，当且仅当存在一个限度单调函数 \(F\)，使得 \(u_n(\mathcal{G}) = |\{x : F(x) = n\}|\)。

虽然定理 3.1 的证明比定理 1.4 更为复杂，但其思想基本相同。群 \(\mathcal{G}[s]\) 中元素 \(x\) 的高度可从可计算表示中计算得出，且随着 \(s\) 增加，该高度只能增加。反之，从限度单调函数 \(F\) 的可计算逼近 \(f\) 构建 \(\mathcal{G}\) 是容易的。

在 Khisamiev 的工作之后，有效代数中（特别是在线性序的语境下）发现了其他应用。最简单的（无限）序是 \(\omega\) 的表示。在这些序上的最简单关系将是一元关系。这始于 Downey、Khoussainov、J. Miller 和 Yu（参见 [11]）（该预印本长期流传），接着是 Hirschfeldt、R. Miller 和 Podzorov（参见 [15]），最后是 Knoll（参见 [24]）。

**定义 3.2** (Hirschfeldt, R. Miller, and Podzorov [15]). 如果存在一个带有额外一元谓词的线性序语言中 \((\omega; <, A)\) 的可计算副本，则称集合 \(A\) 是序可计算的。

**观察 3.3** (Kach and Turetsky [20]). 每个序可计算集都是限度单调集。

该观察的证明是直接的。当我们看到某个元素 n 被声明在表示 A 的 \(\langle \omega; < A \rangle\) 的可计算副本中的集合里时，n 只能向更大的元素移动并有一个极限。由于每个可枚举集都是限度单调的，以下结果表明序可计算性是比限度单调性更为精细的概念。

**定理 3.4** (Downey, Khoussainov, J. Miller, and Yu [11]). 每个高 c.e. 度都包含一个不是序可计算的 c.e. 集。

我们给出的（非相对化的）限度单调性的最后应用在于可计算模型论。Baldwin 和 Lachlan 表明，对于一个不可数分类但不是可数分类的理论 T，可数模型形成一个长度为 \(\omega + 1\) 的初等链。一个有趣的研究方向是确定，对于固定集合 \(S \subseteq \omega + 1\)，是否存在一个理论 T，使得其可计算模型（将模型与其在初等链中的位置对应）恰好是 S 中的那些。Khoussainov、Nies 和 Shore 通过限度单调集实现了子集 \((\omega + 1) - \{0\}\)。Hirschfeldt、Khoussainov 和 Semukhin 通过限度单调集的一个变体实现了集合 \(\{\omega\}\)。

**定理 3.5** (Khoussainov, Nies, and Shore [23]). 存在一个不可数分类但不是可数分类的理论 T，其中除了素模型外的每个模型都是可计算的（实现集合 \((\omega + 1) - \{0\}\)）。

**证明** (草图). 所需的理论 T 在无限多个二元谓词 \(\{P_i\}_{i \in \omega}\) 的语言中。对于每个 \(n \in \omega\)，一个 n-超方体是 \(2^n\) 个元素的集合，与宇宙为 \(\{x_\tau\}_{\tau \in 2^n}\) 的结构同构，满足 \(P_i(x_\tau, x_{\tau'})\) 当且仅当 \(x_\tau(i) \neq x_{\tau'}(i)\) 且对所有 \(j < i\) 有 \(x_\tau(j) = x_{\tau'}(j)\)。一个 \(\omega\)-超方体是所有 \(n \in \omega\) 的 n-超方体链的并。

从仅由有限 n-超方体组成的可计算结构中，可以从下方逼近给定元素所属的 n-超方体的最大整数 n。因此，如果由每个 \(n \in S\) 恰好一个 n-超方体组成的结构是可计算的，则集合 \(S \subseteq \omega\) 是限度单调集。

反之，给定一个整数 n 的从下方逼近，可以一致地构造一个 n-超方体的可计算表示。因此，如果 S 是限度单调集，则由每个 \(n \in S\) 恰好一个 n-超方体组成的结构是可计算的。

因此，只需固定一个不是限度单调集的 \(\Sigma^0_2\) 集合 \(S\)。令 \(T\) 为包含每个 \(n \in S\) 恰好一个 \(n\)-超方体的模型的理论。任何包含 \(\omega\)-超方体的非素模型都是可计算的，因为任何错误构造的 \(n\)-超方体都可以生长为一个固定的 \(\omega\)-超方体。另一方面，素模型不能是可计算的，因为 \(S\) 被选为不是限度单调的。

**定义 3.6.** (Hirschfeldt, Khoussainov, and Semukhin [17]) 设 \(S \subseteq \omega\) 为无限集合。一个 \(S\)-限度单调函数是一个函数 \(F : \omega \to [\omega]^{<\omega} \cup \{\infty\}\)，使得存在一个可计算函数 \(f : \omega \times \omega \to [\omega]^{<\omega} \cup \{\infty\}\)，对所有 \(n\) 满足：

- (i) \(F(n) = \lim_s f(n, s)\).
- (ii) 对所有 \(s\)，如果 \(f(n, s+1) \neq \infty\)，则 \(f(n, s) \subseteq f(n, s+1)\)。
- (iii) 对所有 \(s\)，如果 \(f(n, s) = \infty\)，则 \(f(n, s+1) = \infty\)。
- (iv) 对所有 \(s\)，如果 \(f(n, s) \neq \infty\) 且 \(f(n, s+1) = \infty\)，则 \(f(n, s) \subset S\)。

有限集合的集合 \(\{A_i\}_{i \in \omega}\) 是 \(S\)-限度单调的，如果存在某个 \(S\)-限度单调函数 \(F\)，使得 \(\{A_i\}_{i \in \omega} = \{F(n) : F(n) \neq \infty\}\)。

**引理 3.7** (Hirschfeldt, Khoussainov, and Semukhin [17]). 存在一个无限可枚举集合 \(S\) 和一致可枚举集合 \(\{A_i\}_{i \in \omega}\)，使得

- (i) 每个 \(A_i\) 要么是有限的，要么就是 \(S\)。
- (ii) 如果 \(x \in S\)，则对于几乎所有 \(i\)，\(x \in A_i\)。
- (iii) 如果 \(x \notin S\)，则对于几乎所有 \(i\)，\(x \notin A_i\)。
- (iv) 如果 \(A_i\) 是有限的，则存在 \(k \in A_i\) 使得对 \(j \neq i\) 有 \(k \notin A_j\)。
- (v) 集合 \(\{A_i : |A_i| < \aleph_0\}\) 不是 \(S\)-限度单调的。

**定理 3.8** (Hirschfeldt, Khoussainov, and Semukhin [17]). 存在一个不可数分类但不是可数分类的理论 \(T\)，其中只有饱和模型是可计算的（实现集合 \(\{\omega\}\)）。

证明（草图）. 所需的理论 \(T\) 在无限多个二元谓词 \(\{P_i\}_{i \in \omega}\) 的语言中。对于每个 \(n \in \omega\)，一个 \((n, n)\)-超方体是两个元素的结构，使得 \(P_i(x, y)\) 当且仅当 \(i = n\) 且 \(x \neq y\)。如果 \(n_1, \dots, n_k, n_{k+1}\) 互不相同，则一个 \((n_1, \dots, n_k, n_{k+1})\)-超方体是两个不相交的 \((n_1, \dots, n_k)\)-超方体（通过归纳定义）的并，并附加关系 \(P_{n_{k+1}}(x, y)\) 当 \(y = \pi(x)\)，其中 \(\pi\) 是两个 \((n_1, \dots, n_k)\)-超方体之间的某个固定双射。

固定一个集合 \(S\) 和集合序列 \(\{A_i\}_{i \in \omega}\)，如引理 3.7 所示。以类似于定理 3.5 的方式，令 \(T\) 为包含一个 \(A_i\)- 的模型的理论。





对于每个 \( i \in \omega \) 且 \( |A_i| < \aleph_0 \) 的立方体。由于集合 \( A_i \) 是一致可枚举的，可以直接看出 \( T \) 的饱和模型是可计算的。另外，由于 \( \{A_i : |A_i| < \aleph_0 \} \) 不是 \( S \)-极限单调的，因此 \( T \) 的任何非饱和模型都不可计算。

### 4. 相对化极限单调性

在有效代数和可计算模型理论中，极限单调性的许多其他应用都需要将该概念相对化。在许多这类情况下，定理 2.2 的相对化版本很有用。

### 定义 4.1. 如果存在一个 a-可计算的逼近函数 \( f(\cdot, \cdot) \)，使得对所有 \( x \)，函数 \( F \) 是 a-极限单调的：

- (i) \( F(x) = \lim_s f(x, s) \).
- (ii) 对所有 \( s \)，\( f(x, s) \le f(x, s+1) \)。

集合 \( S \) 是 a-极限单调集，当且仅当它是某个 a-极限单调函数的值域。

### 推论 4.2. 存在一个 \( \Delta^0_3 \) 集合 \( A \)，它不是 \( \mathbf{0}' \)-极限单调的。

也许 \( \mathbf{0}' \)-极限单调性最直接的应用在于线性序。与 \( \zeta \)-表示（参见定义 1.1）的精神相同，我们可以通过将序类型 \( \zeta \) 替换为序类型 \( \eta \) 来定义无限集合 \( S \) 的 *强* \( \eta \)-表示和 *弱* \( \eta \)-表示。可以轻易看出，若 \( \eta \)-表示是可计算的，则最大块大小的集合是一个 \( \mathbf{0}' \)-极限单调集，因为 \( \mathbf{0}' \) 可以判定一对点是否构成邻接关系。部分回答了 Downey 的问题（参见 [10]），Harris 建立了以下结论。

### 定理 4.3 (Harris [14]). 集合 \( S \) 有一个可计算的弱 \( \eta \)-表示，当且仅当 \( S \) 是 \( \mathbf{0}' \)-极限单调的。

我们将概述定理 4.3 的证明。我们首先从 Harris 和 Kach 独立证明的一个结果开始。

### 命题 4.4 (Harris [14] 和 Kach [18]). 函数 \( F \) 是 \( \mathbf{0}' \)-极限单调的，当且仅当存在一个可计算函数 \( g(\cdot, \cdot) \)，使得 \( F(n) = \liminf_s g(n, s) \)。

Kach 定义集合 \( A \) 为 *极限下确界集*，如果存在命题 4.4 中的可计算函数 \( g \)，使得 \( A \) 是 \( \liminf_s g(\cdot, s) \) 的值域。于是命题 4.4 可以重新表述为：集合 \( A \) 是极限下确界集，当且仅当 \( A \) 是 \( \mathbf{0}' \)-极限单调集。

命题 4.4 的证明。设 $f$ 见证 $F$ 是 $\mathbf{0}'$-极限单调的。根据极限引理，存在一个可计算函数 $h$，使得对所有 $n$ 和 $s$，$f(n,s) = \lim_t h(n,s,t)$。固定 $n$，其思想是将 $h(n,0,t), h(n,1,t), \dots, h(n,t,t)$ 视为 $F(n)$ 的逼近。我们定义 $g(n,t)$ 为 $j < i$ 时 $h(n,j,t)$ 的最大值，其中 $i$ 取最大值使得 $h(n,i,t) = h(n,i,t-1)$。可以验证，$g$ 确实是 $F$ 的一个极限下确界逼近，并具有性质 $F(n) = G(n) := \liminf_t g(n,t)$。$\square$

对于逆向方向，设 $g$ 见证 $F(n) = \liminf_s g(n,s)$。通过定义 $f(n,s) = \min\{g(n,t) : t \ge s\}$ 得到一个逼近函数，可以轻易验证它是 $F$ 的一个 $\mathbf{0}'$-极限单调逼近，并具有性质 $F(n) = \lim_s f(n,s)$，其中 $F(n) := \liminf_t g(n,t)$。$\square$

定理 4.3 的证明。通过命题 4.4，我们可以固定一个函数 $g$ 来见证 $S$ 是极限下确界的。然后，对每个 $n$，我们将分阶段构建一个大小为 $\liminf_s g(n,s)$ 的块，并在块之间放置稠密序。阶段 $s+1$ 的操作取决于 $g(n,s)$ 和 $g(n,s+1)$ 的相对大小：如果 $g(n,s+1) > g(n,s)$，我们可以在当前 $g(n,s)$ 块的外部添加点，使其大小为 $g(n,s+1)$；如果 $g(n,s+1) < g(n,s)$，我们可以移除外部点并将其并入相邻的序类型为 $\eta$ 的区间。无论相对大小如何，我们都致力于使端点成为极限点，且相邻块之间的序类型为 $\eta$。$\square$

更仔细地分析证明，可以轻易看出所创建的最大块按 $F$ 给出的相同顺序出现（因此具有相同的重数）。利用定理 2.3，Harris 从而能够刻画具有可计算唯一 \( \eta \)-表示的集合 \( S \)，即任何弱 \( \eta \)-表示，其中定义 1.1 中的函数 \( f \)（用序类型 \( \eta \) 替换序类型 \( \zeta \)）是单射的。

### 推论 4.5 (Harris [14]). 集合 \( S \) 有一个可计算的唯一 \( \eta \)-表示，当且仅当 \( S \) 是 \( \mathbf{0}' \)-极限单调的。

\( \mathbf{0}' \)-极限单调性在线性序中的另一个应用涉及洗牌和。回顾，集合 \( S \) 的洗牌和是通过取有理数并将每个元素替换为大小为 \( S \) 中某个成员的块而得到的线性序，使得表示 \( S \) 中成员的块稠密地出现。

### 定理 4.6 (Kach [18]). 集合 \( S \) 的洗牌和是可计算的，当且仅当 \( S \) 是 \( \mathbf{0}' \)-极限单调的。

证明（草图）。再次通过命题 4.4，固定一个函数 \( g \)，使得 \( S \) 是 \( \liminf_s g(\cdot, s) \) 的值域。这次，我们在每个阶段稠密地构建大小为 \( g(n, s) \) 的块。同样，我们根据 \( g(n, s) \) 是增加还是减少来增加或缩减块的大小。唯一的复杂之处在于，被移除的点不能像在定理 4.3 中那样轻易地被并入。相反，新块将根据优先级排名回收这些被拒绝的点。

理解哪些洗牌和是可计算的部分兴趣源于 Hirschfeldt 在可计算模型理论中的一个早期结果，该结果回答了 Rosenstein 的问题（参见 [30]）。

### 定理 4.7 (Hirschfeldt [16]). 存在线性序语言中的一个完备理论 \( T \)，它有一个素模型和一个可计算模型，但没有可计算的素模型。

证明。根据推论 4.2，固定一个集合 \( S \subseteq \Sigma^0_2 \)，它不是 \( \mathbf{0}' \)-极限单调的。设 \( T \) 为集合 \( S \) 的洗牌和的理论。那么 \( S \) 的洗牌和是素模型；然而它不可计算，因为 \( S \) 不是 \( \mathbf{0}' \)-极限单调的。另一方面，\( S \) 与 \( \zeta \) 的洗牌和是可计算的，并且是 \( T \) 的一个模型。

\( \mathbf{0}' \)-极限单调性在线性序中的最早应用似乎涉及线性序的初始段（即凸初始集）的同构类型。线性序的初始段可能极其复杂，例如，Harrison 序 \( \omega_1^{CK}(1 + \eta) \) 的序类型为 \( \omega_1^{CK} \) 的初始段便是例证。此处感兴趣的是，可计算序的初始段的经典同构类型可以有多复杂，以至于仍能保证有一个可计算的表示。例如，Rosenstein 询问可计算线性序的每个 \( \Pi^0_2 \) 初始段是否同构于一个可计算线性序（参见 [30]）。Rosenstein 已经证明，利用指数集（如 Feiner 定理，参见 [12]），这不能加强到 \( \Pi^0_3 \)。从另一个方向，Raw 表明可计算线性序的每个 \( \Sigma^0_2 \) 初始段同构于一个可计算线性序（参见 [29]）。Ambos-Spies、Cooper 和 Lempp 将其改进为：可计算线性序的每个 \( \Sigma^0_2 \) 初始段都有一个可计算副本（参见 [1]）。Coles、Downey 和 Khoussainov 填补了这一空白，回答了 Rosenstein 的问题，他们展示了一个带有 \( \Pi^0_2 \) 初始段且该初始段不同构于任何可计算线性序的可计算线性序。该初始段是一个 \( \eta \)-类线性序，即将有理数的每个元素替换为一个有限块的结果。

### 定理 4.8 (Coles, Downey, and Khoussainov [9]). 集合 \( S \subseteq \omega \) 是 \( \Sigma^0_3 \)，当且仅当存在一个形式为 \( \mathcal{L} = A + \mathcal{B} \) 的可计算线性序 \( \mathcal{L} \)，其中 \( A \) 是一个 \( \eta \)-类线性序，其最大块的大小恰好是 \( S \) 中的那些数，且 \( \mathcal{B} \cong \omega^* \)。

定理 4.8 的证明需要一个相当非平凡的 \( \Pi^0_2 \) 优先级论证（详情见 [9]）。但是，在定理 4.8 的基础上，我们可以推导出以下结论。

### 定理 4.9 (Coles, Downey 和 Khoussainov [9]). 存在一个带有 \( \Pi^0_2 \) 初始段且该初始段不同构于任何可计算线性序的可计算线性序。

证明。根据推论 4.2，存在一个 \( \Sigma^0_3 \) 集合 \( S \)，它不是 \( \mathbf{0}' \)-极限单调集。根据定理 4.8，存在一个可计算线性序 \( \mathcal{L} = A + \mathcal{B} \)。那么 \( \mathcal{A} \) 不可计算（作为同构类型），因为 \( S \) 不是 \( \mathbf{0}' \)-极限单调的。然而，集合 \( A \) 是 \( \Pi^0_2 \)，它是具有右侧无限多点的点的集合。

在线性序语境下的最后一个应用涉及子集的复杂性而非区间的复杂性。Kach 和 J. Miller 利用极限单调函数对每个程度 \( \mathbf{0}^{(n)} \)（\( n \in \omega \)）的相对化，证明了以下结果。

### 定理 4.10 (Kach 和 J. Miller [19]). 存在一个可计算的非良序的内在可计算良序线性序，即存在一个可计算的非良序线性序，使得没有可计算的表示具有序类型 \( \omega^* \) 的可计算子集。

尽管定理 4.10 的证明相当复杂，但主要思想是 \( \mathbf{0}^{(2n+1)} \) 可以以单调的方式逼近形式为 \( \cdots + \omega^n \cdot F(n) + \cdots + \omega^2 \cdot F(2) + \omega \cdot F(1) + F(0) \) 的线性序中 \( F(n) \) 的值。

尽管所有讨论过的相对化极限单调函数的应用都在线性序的语境下，Khisamiev 首先在约化阿贝尔 p-群的语境下相对化了极限单调函数。

### 定理 4.11 (Khisamiev [22]). 长度小于 \( \omega^\omega \)（例如长度至多 \( \omega \cdot N \)）的约化阿贝尔 p-群 \( \mathcal{G} \) 是可计算的，当且仅当存在函数 \( F_0, F_1, \dots, F_{N-1} \)，使得 \( F_i \) 是 \( \mathbf{0}^{(2i)} \)-极限单调的且 \( u_{\omega \cdot i + n}(\mathcal{G}) = |\{x : F_i(x) = n\}| \)。

证明（草图）。如果 \( \mathcal{G} \) 的长度小于 \( \omega^2 \)，（非一致地）固定元素 \( g_1, g_2, \dots, g_N \)，其中 \( g_i \) 的高度为 \( \omega \cdot i \)。神谕 \( \mathbf{0}^{(2i)} \) 是强大的



足以近似 \(q_i\) 下方元素的高度，从而得到一个极限单调逼近函数。引用定理 2.1 之后的评论，（一致性虽非必要）可知存在这样一组函数 \(F_i\)。

### 5. 超越极限单调性

与序可计集的情况类似，（相对化的）极限单调性有时无法完全捕捉某些代数现象。Kach 和 Turetsky 在研究一个追溯至 Rosenstein（参见 [30]）和 Downey（参见 [10]）的旧问题时，最近给出了这样一个示例。将强 \(\eta\)-表示的概念推广，\(S\) 的一个 *递增* \(\eta\)-*表示* 是一个形如 \(\eta + \eta_0 + \eta + \eta_1 + \dots\) 的线性序 \(\mathcal{L}\)，其中 \(\eta_i\) 按递增顺序枚举 \(S\)（可能有重复）。不难证明，并非所有 \(\mathcal{O}'\)-极限单调集 \(S\) 都有递增 \(\eta\)-表示，因为这样的 \(S\) 需要是 \(\Delta^0_3\)。

为分析哪些 \(\mathcal{O}'\)-极限单调集 \(S\) 具有强或递增 \(\eta\)-表示，我们引入一类新的集合。

### 定义 5.1 (Kach 和 Turetsky [20])。

若函数 \(F : \mathbb{Q} \to \omega\) 满足：当 \(q_1 < q_2\) 时 \(F(q_1) \le F(q_2)\)，且 \(F(q_1) > F(q_2) > 0\)，\(F\) 的值域无界，且 \(F\) 的支持集的序类型为 \(\omega\)，则称 \(F\) 是 support（严格）递增的。

若函数 \(F : \mathbb{Q} \to \omega\) 在 \(\mathbb{Q}\) 上是 support（严格）递增极限单调的，当且仅当它是 support（严格）递增的，并且存在一个可计算逼近函数 \(f : \mathbb{Q} \times \omega \to \omega\)，使得 \(F(q) = \lim_s f(q, s)\) 且 \(f(q, s) \le f(q, s+1)\)。

这里的直觉是，大多数 \(F(q)\) 都会是零，但一旦在某个阶段（当 \(f(q,s) > 0\) 时）看到 \(F(q) > 0\)，我们就“知道”它与所有满足 \(F(q') > 0\) 的 \(q'\) 的关系。

### 定理 5.2 (Kach 和 Turetsky [20])。

集合 \(S\) 具有可计算递增 \(\eta\)-表示（任何大小 \(n > 1\) 的块只有有限多个）当且仅当 \(S\) 在 \(\mathbb{Q}\) 上是 support 递增 \(\mathcal{O}'\)-极限单调的。

### 证明（*草图*）。

正向方向很明显，因为给定一个 \(\mathcal{O}'\)-神谕，我们就知道块（单调地）以及如何对它们排序。当然，在构造过程中，我们可能会认为在 \(q_1\) 和 \(q_2\) 附近有（不同的）块。在后续阶段，我们可能会看到这些块合并，导致 \(F\) 有一个正的“额外”列。这可以通过让 \(h(q_1, s)\) 和 \(h(q_2, s)\) 对所有后续 \(s\) 都反映合并后的大小来轻松解决。

反向方向，构造过程如定理 4.3 所示。唯一的区别是，每当我们看到某个新的 \( q \) 满足 \( F(q) > 0 \)（即，我们看到 \( f(q,s) > 0 \)），我们就在线性序的适当位置创建一个新的有限块。

若将定义域改为 Q 具有应用价值，将有助于刻画具有可计算强 \(\eta\)-表示的集合，这将是件好事。Frolov 和 Zubkov（参见 [13]）以及 Kach 和 Turetsky（参见 [20]）已经证明，存在一个在 Q 上是 support 递增 \(0'\)-极限单调但不具有可计算强 \(\eta\)-表示的集合。我们通过证明在 Q 上是 support 严格递增 \(0'\)-极限单调并非具有可计算强 \(\eta\)-表示的必要条件，来结束本节。

### 定理 5.3 (Turetsky)。

存在一个集合 \(S\)，它具有可计算强 \(\eta\)-表示，但在 Q 上不是 support 严格递增 \(0'\)-极限单调的。

**证明。** 令 \( \{f_i(x,s)\}_{i \in \omega} \) 成为 Q 上候选全态 \(0'\)-可计算单调逼近的一个枚举。根据极限引理，令 \( \{\hat{f}_i(x,s,t)\}_{i \in \omega} \) 成为对 \( f_i \) 的可计算逼近的一个枚举，使得 \( \hat{f}_i(x,s) = \lim_t \hat{f}_i(x,s,t) \)。注意，由于 \( f_i \) 是全态的，极限 \( \lim_t \hat{f}_i(x,s,t) \) 总是会收敛。

我们构造一个强 \(\eta\)-表示的可计算展示，并令 \(S\) 为所表示的集合。我们满足以下要求：

- \(\mathcal{R}_t\): 集合 \(S\) 不是 \(F_i\) 的值域。

确保 \(\mathcal{R}_t\) 的策略依赖于这样一个事实：support 严格递增极限单调函数无法处理强 \(\eta\)-表示中两个块的合并。这一事实被用来迫使某一列趋于无穷。

### \(\mathcal{R}_t\) 的策略：

令 \( <_Q \) 成为 Q 上的自然序。

- (1) 选取一个较大的数 \(n_0\)，在 L 的适当位置创建大小分别为 \(n_0-1\) 和 \(n_0\) 的块 \(B_0\) 和 \(B\)。限制其他策略更改这些块。
- (2) 等待一对（最小的）\((x, u_0)\) 出现，使得 \(\hat{f}_t(x, u_0, t) = n_0\)。
- (3) 等待一对（最小的）\((x_0, s_0)\) 出现，使得 \(\hat{f}_t(x_0, s_0, t) = n_0 - 1\) 且 \(x_0 <_Q x\)。
- (4) 将 \(B_0\) 和 \(B\) 以及任何现有的更大块合并为一个大小为 \(m_0\) 的单一块，并释放对此块的任何限制。限制任何大小介于 \(n_0 - 1\) 和 \(m_0\) 之间的块形成。
- (5) 等待一个 \(s'_0 > s_0\)，使得 \(\tilde{f}_i(x_0, s'_0, t) = m'_0\) 对某些 \(m'_0 \ge m_0\) 成立。如果存在多个这样的 \(s'_0\)，选择最小的一个。
- (6) 释放在第 4 步中创建的限制。
- (7) 等待一个 \(u_1 > u_0\)，使得 \(\tilde{f}_i(x, u_1, t) = n_1\) 对某些 \(n_1 > m_0\) 成立，且 \(n_1\) 是 L 中某个块的大小。
- (8) 创建一个大小为 \(n_1 - 1\) 的块 \(B_1\)，并限制其他策略更改此块或前一步中找到的块。用 \(n_1\) 代替 \(n_0\) 返回第 3 步。

请注意，我们在第 4 步和第 8 步中的操作可以撤销——我们可以恢复对 \(B_0\) 和 \(B\) 之间区间的反嵌套以分离块，并且可以反嵌套块 \(B_1\) 以将其销毁。确实，这种能力是必不可少的，因为有时我们需要将构造回滚到较早的点。如果在某个选定的对上，\(\tilde{f}_i\) 改变了其值，我们返回到选择它的步骤，撤销期间所做的所有工作。

因此，如果在某个阶段 \(t\)，\(\tilde{f}_i(x, u_0, t) \neq n_0\)，我们将构造回滚到第 2 步。如果在某个阶段 \(t\)，\(\tilde{f}_i(x_j, s_j, t) \neq n_j - 1\)，我们将构造回滚到第 \(j\) 循环的第 3 步。如果在某个阶段 \(t\)，\(\tilde{f}_i(x_j, s'_j, t) \neq m'_j\)，我们将构造回滚到第 \(j\) 循环的第 5 步，并重新建立适当的限制。如果在某个阶段 \(t\)，\(\tilde{f}_i(x_j, u_j, t) \neq n_j\)（对于 \(j > 0\)），我们将构造回滚到第 \(j\) 循环的第 7 步。

### \(\mathcal{R}_i\) 的结果：该策略有几种可能的结果：

- 2：该策略无限次地处于第 2 步，无论是因为它永远等待在此步，还是因为它无限次地被回滚到此步。在任一情况下，\(n_0\) 不出现在 \(F_i\) 的值域中，但出现在 L 作为块大小，因此 \(F_i\) 不枚举 \(S\)。
- (3, j)：该策略无限次地处于第 \(j\) 循环的第 3 步，无论是因为它永远等待在此步，还是因为它无限次地被回滚到此步。此外，结果 2、\((3, j')\)、\((5, j')\) 或 \((7, j')\) 中任何带有 \(j' < j\) 的都不适用。在这种情况下，\(n_j - 1\) 不出现在 \(F_i\) 的值域中，但出现在 L 作为块大小，因此 \(F_i\) 不枚举 \(S\)。
- (5, j)：该策略无限次地处于第 \(j\) 循环的第 5 步，无论是因为它永远等待在此步，还是因为它无限次地被回滚到此步。此外，结果 2、带有 \(j' \le j\) 的 \((3, j')\)，或带有 \(j' < j\) 的 \((5, j')\) 或 \((7, j')\) 中任何都不适用。在这种情况下，如果 \(F_i(x)\) 收敛，则 \(F_i(x_j)\) 在 \(n_j - 1\) 和 \(m_j\) 之间。然而，\(S\) 在 \(n_j - 1\) 和 \(m_j\) 之间没有元素，因此 \(F_i\) 不枚举 \(S\)。





⟨7, j⟩: 该策略在第 j 次循环中无限次地处于第 7 步，要么是因为它永远等待在此步，要么是因为它无限次地被回滚到此步。此外，结果 2、⟨3, j'⟩ 或 ⟨5, j'⟩（其中 j' ≤ j），或 ⟨7, j'⟩（其中 j' < j）均不适用。那么如果 F_i(x) 收敛，它收敛到不在 S 中的值。因此 F_i(x) 不枚举 S。该策略在每个循环的每个步骤上只花费有限个阶段。由于对所有 j 都有 F_i(x) ≥ n_j，且 n_j < m_j < n_{j+1}，F_i(x) 发散。

### 树

我们按如下顺序排列策略的结果：

∞ > ... > (7, 1) > (5, 1) > (3, 1) > (7, 0) > (5, 0) > (3, 0) > 2

与无限损伤论证通常一样，策略的真实结果是其结果的下极限。

我们以通常的方式将策略安排在一棵树上。当策略 τ 被回滚时，我们也会回滚 τ 直接下方的任何策略 ρ 所完成的工作。

如果策略 ρ 位于策略 τ 的某个有限结果之下，则策略 ρ 选择一个较大的 n_0 并使用比 τ 使用的值更大的值进行工作。ρ 可能会被 τ 的后续合并步骤损伤。然而，如果我们返回到 ρ，这意味着我们已将 τ 回滚到合并之前，从而治愈了对 ρ 的损伤。

如果策略 ρ 位于策略 τ 的无限结果之下，则策略 ρ 等待 τ 的约束移动到足够靠后的区间，以便 ρ 有足够的空间在约束之下使用值进行工作。它选择其 n_0 小于 τ 的约束，但大于 ρ 初始化时存在的其块的当前大小。当 ρ 希望执行合并时，它等待直到 τ 达到第 6 步。然后它按描述执行合并，包括合并 τ 先前使用的较大块。如果在某个后续时点 τ 被回滚，策略 ρ 也会随之回滚。

如果 ρ 位于 τ 的无限结果之下，则 τ 可能会违反 ρ 的约束（如果 τ 的 n_j 是 ρ 的 m_k）。在这种情况下，ρ 等待直到 τ 执行合并，然后将 m_k 重新分配给这个新块的值（因此 ρ 的 m_k 是 τ 的 m_j）。除非发生回滚，τ 永远不会再次违反此约束。

以这种方式，策略尊重树中直接位于其上方的策略所施加的约束。策略不关注任何其他策略的约束。

验证：使用临时结果的下极限归纳定义真路径。

### 声明 5.3.1。

如果 \(\tau\) 沿真路径，且 \(\tau\) 在阶段 \(t\) 活跃并在阶段 \(t\) 有一个约束，则该约束当前未被 τ 直接下方的某个 \(\rho\) 违反。

证明。如果 \(\rho\) 位于 \(\tau\) 的某个有限结果之下，它创建的块大小大于 \(\tau\) 约束的大小。如果 \(\rho\) 位于 \(\tau\) 的无限结果之下，它尊重 \(\tau\) 的约束，如上文所述。

### 声明 5.3.2。

如果 \(\tau\) 沿真路径，且 \(\tau\) 在阶段 \(t\) 活跃并在阶段 \(t\) 有一个约束，则该约束当前未被真路径外的某个 \(\rho\) 违反。

证明。请注意，约束在最初施加的阶段未被违反。

假设 \(\rho\) 不直接位于 \(\tau\) 下方，因为该情况已在上文处理。

如果真路径在它与 \(\rho\) 首次不同的地方遵循一个有限结果，且 \(\rho\) 位于真路径左侧，则 \(\rho\) 在施加约束的阶段与当前阶段之间的任何活动都已被回滚。

如果真路径在它与 \(\rho\) 首次不同的地方遵循一个有限结果，且 \(\rho\) 位于真路径右侧，则 \(\rho\) 不能在施加约束的阶段与当前阶段之间采取行动（因为为了行动，\(\tau\) 必须被回滚，从而移除约束）。

如果真路径在它与 \(\rho\) 首次不同的地方遵循一个无限结果，则令 \(\sigma\) 为 \(\tau\) 和 \(\rho\) 的交汇点。那么 \(\rho\) 在 \(\sigma\) 的约束之上创建了块，而 \(\tau\) 在 \(\sigma\) 的约束之下施加其约束。

### 声明 5.3.3。

如果 \(\tau\) 沿真路径，且 \(\tau\) 施加一个约束，则会出现一个阶段 \(t\)，此时要么 \(\tau\) 会被回滚到施加此约束之前，要么 \(\tau\) 会释放此约束且此释放永远不会被回滚，要么该约束在阶段 \(t\) 后永远不会被违反。

证明。假设该约束既未被 \(\tau\) 回滚也未被 \(\tau\) 解决。那么 \(\tau\) 将等待直到其上方的 \(\sigma\) 停止违反该约束。策略 \(\sigma\) 只有在 \(\tau\) 扩展 \(\sigma\) 的无限结果时才能违反 \(\tau\) 的约束，并且如果 \(\sigma\) 有无限最终结果，它只能被回滚到任何给定步骤有限次。因此，最终，\(\sigma\) 将永远不会再次违反 \(\tau\) 的约束。由于没有其他策略能够违反 \(\tau\) 的约束，该约束将永远不会再次被违反。

### 声明 5.3.4。

对于在 \(\mathcal{L}\) 中创建的任何块，其大小的下极限是有限的。

证明。令 $B$ 为某策略 \(\tau\) 创建的某个块。假设 \(\rho\) 是另一个策略。令 \(\sigma\) 为 \(\rho\) 与 \(\tau\) 的交汇点。为了使 \(\rho\) 影响 \(B\)，要么 \(\rho\) 是 \(\sigma\)，要么 \(\rho\) 位于 \(\sigma\) 的无限结果之下，并且要么 \(\tau\) 是 \(\sigma\)，要么 \(\tau\) 位于 \(\sigma\) 的无限结果之下。但是，根据我们关于位于无限结果之下的策略如何行为的构造，\(\rho\) 必须在 \(B\) 创建之前被初始化。

因此，只有有限个 \(\rho\) 可以影响 \(B\)。此外，除非发生回滚，否则每个策略只会影响给定块有限次。因此，要么这些策略之一被无限次回滚，在这种情况下 \(B\) 不断返回到给定的有限大小，要么 \(B\) 的大小稳定下来。

### 声明 5.3.5。

在 \(\mathcal{L}\) 中存在任意大小的块。

证明。令 \(\tau\) 为沿真路径并在阶段 \(t\) 被初始化的策略，使得此初始化永远不会被回滚。在初始化期间，\(\tau\) 创建一个大块。由于 \(\tau\) 的初始化永远不会被回滚，此块永远不会被销毁。它可能会增长为更大的块，但根据上文，会产生某个大块。因此 \(\mathcal{L}\) 有任意大小的块。

### 声明 5.3.6。

沿真路径的每个策略都满足其要求。

证明。直接由构造得出。

这完成了证明。

### 6. 极限单调谱

与极限单调相关的所有有效代数结果似乎都可相对化，结构的度谱

$\text{DegSpec}(S) := \{a : S \text{ is a-computable}\}$

与集合的极限单调谱之间存在联系。

### 定义 6.1。

如果 $S \subseteq \omega$ 是任意非空集合，定义 $S$ 的极限单调谱（记作 \(\text{LMSpec}(S)\)）为集合

$\text{LMSpec}(S) := \{a : S \text{ is a-limitwise monotonic}\}.$

用这种语言，我们可以重新解释前几节中的一些材料。由于每个 \(\Sigma^0_2\) 度都有一个极限单调集，我们有以下结论。

### **命题 6.2** (民间定理)。

如果 \(\mathbf{a}\) 是 \(\Sigma^0_2\)，那么存在 \(S \in \mathbf{a}\) 使得 \(0 \in \text{LMSpec}(S)\)。

### **定理 6.3** (Khoussainov, Nies, and Shore [23])。

存在一个 \(\Delta^0_2\) 集合 \(S\)，实际上是一个 d.c.e. 集合 \(S\)，使得 \(0 \notin \text{LMSpec}(S)\)。

### **推论 6.4** (Hirschfeldt, R. Miller, and Podzorov [15])。

存在一个低 \(\Delta^0_2\) 集合 \(S\) 使得 \(0 \notin \text{LMSpec}(S)\)。

我们还展示了一些新结果。

### **命题 6.5**。

存在一个集合 \(S\) 和一个度的最小对 \(\mathbf{a}\) 和 \(\mathbf{b}\)，使得 \(\mathbf{a}, \mathbf{b} \in \text{LMSpec}(S)\) 且 \(0 \notin \text{LMSpec}(S)\)。

证明。只需固定一个高度的最小对 \(\mathbf{a}\) 和 \(\mathbf{b}\)。那么根据定理 2.1（相对化），\(\mathbf{a}, \mathbf{b} \in \text{LMSpec}(\emptyset'' \oplus \omega)\)，因为 \(\emptyset'' \in \Sigma^0_2\) 且 \(\Sigma^0_2(\mathbf{a}) = \Sigma^0_3 = \Sigma^0_2(\mathbf{b})\)。另一方面，必须有 \(0 \notin \text{LMSpec}(\emptyset'' \oplus \omega)\)，因为 \(\emptyset'' \oplus \omega \notin \Sigma^0_2\)。

### **命题 6.6** (Zubkov)。

存在集合 \(S\) 和 \(T\)，使得 \(0 \in \text{LMSpec}(S), \text{LMSpec}(T)\) 且 \(0 \notin \text{LMSpec}(S \cap T)\)。

证明。根据定理 2.2，固定一个 \(\Sigma^0_2\) 但不是极限单调的集合 \(S\)。那么 \(S \oplus \omega \oplus \emptyset\) 和 \(S \oplus \emptyset \oplus \omega\) 是极限单调的，但它们的交集不是。

### **命题 6.7**。

包含关系 \(\text{LMSpec}(T) \subseteq \text{LMSpec}(S)\) 不能从 \(S \le_T T\) 推出。

证明。根据定理 2.2，存在一个 \(\Delta^0_2\) 集合，它不是 \(\mathbf{0}\)-极限单调集，但 \(\emptyset'\) 是 \(\mathbf{0}\)-极限单调集。

### **定理 6.8**。

如果 \(\mathbf{a}\) 和 \(\mathbf{b}\) 满足 \(\mathbf{a} < \mathbf{b}\)，那么存在一个集合 \(S\) 使得 \(\mathbf{b} \in \text{LMSpec}(S)\) 且 \(\mathbf{a} \notin \text{LMSpec}(S)\)。

证明。我们首先注意到，可以将注意力限制在 \(\mathbf{b} \in \Delta^0_2(\mathbf{a})\) 的情况。因为如果 \(\mathbf{b} \notin \Delta^0_2(\mathbf{a})\)，那么（取 \(B \in \mathbf{b}\)）集合 \(B\) 或 \(\overline{B}\) 中的一个就足够了。原因是两者显然都是 \(\mathbf{b}\)-极限单调的。如果两者都是 \(\mathbf{a}\)-极限单调的，那么根据定理 2.1（相对化），两者都是 \(\Sigma^0_2(\mathbf{a})\)。由于两者互为补集，这意味着两者都是 \(\Delta^0_2(\mathbf{a})\)，这与假设相矛盾。

固定一个全态 \(B\)-可计算函数 \(g\)，它不被任何全态 \(A\)-可计算函数支配。我们构建 \(F\)，一个 \(B\)-可计算的极限单调



函数，使得 \(\text{range}(F)\) 不是任何 A-可计算的 limitwise 单调函数 \(\Phi_e^A\) 的值域。我们相对于 B 描述该构造。

我们满足以下要求：

\(\mathcal{R}_e : \text{range}(F) \neq \text{range}(\Phi_e^A)\)

单独满足单个要求的策略是直接的。

- (1) 选择一个整数 \(z\) 并定义 \(f(e, s) := z\)。对于 \(y > e\)，保持 \(F(y) \neq z\)。
- (2) 等待某个列 \(n\) 的 \(\varphi_e^A(n, s) = z\)。在等待期间，继续为当前阶段 \(s\) 定义 \(f(e, s) := z\)。
- (3) 如果 \(\varphi_e^A(n, g(z)) > z\)，则转到步骤 7。
- (4) 否则，定义 \(f(e, s) := z + 1\)。
- (5) 等待 \(\varphi_e^A(n, s) > z\)。在等待期间，继续定义 \(f(e, s) := z + 1\)。
- (6) 对于 \(y > e\)，保持 \(F(y) \neq z + 1\)。释放 \(z\) 限制，并用 \(z + 1\) 替换 \(z\) 返回步骤 3。
- (7) 等待某些 \(w > e\) 和 \(s > g(z)\) 的 \(\varphi_e^A(n, s) = f(w, s)\)。在等待期间，继续定义 \(f(e, s) := z\)。
- (8) 用 \(w\) 替换 \(e\) 作为 \(f\) 的列，并用 \(f(w, s)\) 替换 \(z\) 返回步骤 3。

当然，如果策略在步骤 2 中花费除有限多个阶段外的所有阶段，则 \(\mathcal{R}_e\) 得到满足，因为 \(z \in \text{range}(F)\) 且 \(z \notin \text{range}(\Phi_e^A)\)。如果策略在步骤 5 中花费除有限多个阶段外的所有阶段，则 \(\Phi_e^A(n) \notin \text{range}(F)\)。如果策略在步骤 7 中花费除有限多个阶段外的所有阶段，则 \(\Phi_e^A(n) \notin \text{range}(F)\)。如果策略无限多次到达步骤 8，则 \(\Phi_e^A(n)\) 是无限的。如果策略无限多次到达步骤 6，则 \(\Phi_e^A(n)\) 是无限的，且 A-可计算函数 \(z \mapsto (\mu s)[\varphi_e^A(n, s) > z]\) 支配 \(g\)，这与假设相悖。

与定理 2.2 类似，策略在树上可以毫无困难地组合。较低优先级的策略猜测较高优先级策略的结果是有限的（即 \(\Phi_e(n)\) 是有限的）还是无限的（即 \(\Phi_e(n)\) 是无限的）\(\square\)

### 7. 未解问题

我们以若干（在许多其他地方也被提出的）仍然未解的问题作为结尾。

### 问题 7.1. 对于哪些集合 \(S\)，\(S\) 的强 \(\eta\)-表示是可计算的？

### 问题 7.2. 哪些约化阿贝尔 p-群是可计算的？特别是，是否存在长度为 \(\omega^2\) 的约化阿贝尔 p-群 \(\mathcal{G}\)，使得不存在 \(0^{(2m)}\)-可计算的逼近函数 \(f(i, x, s)\) 且 \(\iota_{\omega+1+F(i,z)}(\mathcal{G}) > 0\)？

### 问题 7.3. 关于可能的 limitwise 单调谱还能说些什么？

## 参考文献

- [1] Klaus Ambos-Spies, S. Barry Cooper, 和 Steffen Lempp. 递归线性序的初始段. Order, 14(2):101–105, 1997/98.
- [2] C. J. Ash 和 J. Knight. 可计算结构与高算术层级，Studies in Logic and the Foundations of Mathematics 第 144 卷. North-Holland Publishing Co., Amsterdam, 2000.
- [3] William W. Boone. 群论中某些简单的不可解问题. I. Nederl. Akad. Wetensch. Proc. Ser. A., 57:231–237, 1954.
- [4] William W. Boone. 群论中某些简单的不可解问题. II. Nederl. Akad. Wetensch. Proc. Ser. A., 57:492–497, 1954.
- [5] William W. Boone. 群论中某些简单的不可解问题. III. Nederl. Akad. Wetensch. Proc. Ser. A., 58:252–256, 1955.
- [6] William W. Boone. 群论中某些简单的不可解问题. IV. Nederl. Akad. Wetensch. Proc. Ser. A., 17:571–577, 1955.
- [7] William W. Boone. 群论中某些简单的不可解问题. V, VI. Nederl. Akad. Wetensch. Proc. Ser. A., 19:22–27, 227–232, 1957.
- [8] Wesley Calvert, Douglas Cenzer, Valentina Harizanov, 和 Andrei Morozov. 等价结构的有效范畴性. Ann. Pure Appl. Logic, 141(1–2):61–78, 2006.
- [9] Richard J. Coles, Rod Downey, 和 Bakhadyr Khoussainov. 可计算线性序的初始段. Order, 14(2):107–124, 1997/98.
- [10] R. G. Downey. 可计算性理论与线性序. 在《递归数学手册》第 2 卷，Studies in Logic and the Foundations of Mathematics 第 139 卷，第 823–976 页. North-Holland, Amsterdam, 1998.
- [11] Rod Downey, Bakhadyr Khoussainov, Joseph S. Miller, 和 Liang Yu. \(\langle \omega, \le \rangle\) 上一元关系的度谱. 在《逻辑、方法论与科学哲学，第十三届国际会议论文集》，第 36–65 页. King’s College Publications.
- [12] L. Feiner. 强齐次性猜想. J. Symbolic Logic, 35:375–377, 1970.
- [13] Andrej N. Frolov 和 Maxim V. Zubkov. 递增 \(\eta\)-可表示的度. Math. Log. Q., 55(6):633–636, 2009.
- [14] Kenneth Harris. 集合和度的 \(\eta\)-表示. J. Symbolic Logic, 73(4):1097–1121, 2008.
- [15] Denis Hirschfeldt, Russell Miller, 和 Sergei Podzorov. 可计算序集合. Notre Dame J. Formal Logic, 48(3):317–347 (electronic), 2007.
- [16] Denis R. Hirschfeldt. 可计算线性序理论的素模型. Proc. Amer. Math. Soc., 129(10):3079–3083 (electronic), 2001.
- [17] Denis R. Hirschfeldt, Bakhadyr Khoussainov, 和 Pavel Semukhin. 一个不可数范畴的理论，其唯一可计算可表示的模型是饱和的. Notre Dame J. Formal Logic, 47(1):63–71 (electronic), 2006.
- [18] Asher M. Kach. 序数的可计算 shuffle 和. Archive for Mathematical Logic, 47(3):211–219, 2008.
- [19] Asher M. Kach 和 Joseph S. Miller. 可计算线性序的嵌入. 准备中.
- [20] Asher M. Kach 和 Daniel Turetsky. 可计算定义域上的 limitwise 单调函数、集合和度. J. Symbolic Logic, 75(1):131–154, 2010.
- [21] N. G. Khisamiev. 阿贝尔群的算术层级. Sibirsk. Mat. Zh., 29(6):144–159, 1988.
- [22] N. G. Khisamiev. 构造阿贝尔群. 在《递归数学手册》第 2 卷，Stud. Logic Found. Math. 第 139 卷，第 1177–1231 页. North-Holland, Amsterdam, 1998.
- [23] Bakhadyr Khoussainov, Andre Nies, 和 Richard A. Shore. 少模型理论的可计算模型. Notre Dame J. Formal Logic, 38(2):165–178, 1997.
- [24] Carolyn Knoll. \((\omega, \le)\) 和 \((\zeta, \le)\) 上一元关系的度谱. 数学硕士论文，滑铁卢大学, http://hdl.handle.net/10012/4544, 2009.
- [25] Manuel Lerman. 递归线性序. 在《逻辑年 1979–80（康涅狄格大学数学逻辑研讨会和会议论文集）》，Lecture Notes in Math. 第 859 卷，第 132–142 页. Springer, Berlin, 1981.
- [26] P. S. Novikov. Ob algoritmičeskoi nerašrešimosti problemy toždestva slov v teorii grupp. Trudy Mat. Inst. im. Steklova, no. 44. Izdat. Akad. Nauk SSSR, Moscow, 1955.
- [27] Emil L. Post. 正整数的递归可枚举集及其判定问题. Bull. Amer. Math. Soc., 50:284–316, 1944.
- [28] Emil L. Post. Thue 问题的递归不可解性. J. Symbolic Logic, 12:1–11, 1947.
- [29] Matthew James S. Raw. 递归线性序自同构性的复杂度. 数学博士论文，威斯康星大学麦迪逊分校, 1995.
- [30] Joseph G. Rosenstein. 线性序，Pure and Applied Mathematics 第 98 卷. Academic Press Inc. [Harcourt Brace Jovanovich Publishers], New York, 1982.
- [31] Maxim Zukov. 关于 \(\eta\)-可表示的集合. 在《现实世界中的计算与逻辑》，第 364–366 页. 2007.

## 麦基-博雷尔结构的二分法

Ilijas Farah
Department of Mathematics and Statistics
York University, 4700 Keele Street, North York, Ontario, Canada, M3J 1P3
Matematicki Institut, Kneza Mihaila 34, 11000 Beograd, Serbia
http://www.math.yorku.ca/~ifarah
ifarah@mathstat.yorku.ca

我们证明，可分 C*-代数的纯态等价要么是平滑的，要么它连续归约 [0,1]E2，因此不能由可计数结构分类。后者由 Kerr-Li-Pichot 独立证明，使用了不同的方法。我们还对 Dixmier 的一个 1967 年问题提出了一些评论。

1991 数学主题分类：03E15, 46L30, 22D25.
关键词和短语：Boel 等价关系，麦基 Boel 结构.

如果 E 和 F 分别是波兰空间 X 和 Y 上的 Boel 等价关系，则我们说 E 是 Boel 可归约到 F 的（符号为 E <=_B F），如果存在一个 Boel-可测映射 f : X -> Y，使得对于 X 中的所有 x 和 y，xEy 当且仅当 f(x)Ff(y)。一个 Boel 等价关系 E 是平滑的，如果它可以 Boel 归约到某个波兰空间上的等价关系。回顾，E0 是定义在 2^N 上的等价关系，xE0y 当且仅当对于除有限多个 n 以外的所有 n，x(n) = y(n)。Glimm-Effros 二分法（[8]）指出，一个 Boel 等价关系 E 要么是平滑的，要么 E0 <=_B E。

抽象分类理论的主题之一是测量来自数学的分类问题的相对复杂性（参见，例如，[12]）。可以利用关系 <=_B 和基于 N 的自然波兰结构空间，以自然方式形式化“由可计数结构有效分类”的概念。在 [10] 中，Hjorth 引入了 turbu- 的概念。

本简报中报道的工作是在 2008 年 7 月我访问 IHES 期间完成的，并于 2008 年 7 月在亨利·庞加莱研究所的集合论迷你会议上发表。





与轨道等价关系的相关性，并证明由湍流作用给出的轨道等价关系不能被可数结构有效分类。

人们提出了这样的观点：应该存在一个不大的 Borel 等价关系集合 $B$，这些等价关系不能被可数结构分类，使得对于每个不能被可数结构分类的 Borel 等价关系 $E$，都存在 $F \in B$ 使得 $F \le_B E$。这一观点在 [11] 中提出，并在 [4] 中以修订形式提出。在本说明中，我们证明了对应于 C*-代数谱的一类 Borel 等价关系的二分法，方法是表明标准湍流轨道等价关系之一 $[0, 1]^{\mathbb{N}}/\ell_2$ 可以 Borel 归约到每个非光滑谱。

### 状态

C*-代数理论中所有未定义的概念及更多细节可见 [2] 或 [5]。考虑一个可分 C*-代数 $A$。回顾，泛函 $\phi$ 在 $A$ 上被称为 _正_ 的，如果它将 $A$ 中的每个正算子映射为正实数。一个正泛函如果范数 $\le 1$，则称为 _态_。态构成一个紧凸集，该集的极点称为 _纯态_。$A$ 上的纯态空间，记为 $\mathbb{P}(A)$，配备弱*拓扑，是一个波兰空间（[14, 4.3.2]）。

如果 C*-代数 $A$ 具有乘法单位元，则称为 _单元的_。否则，我们定义 $A$ 的 _单元化_ $\tilde{A}$，即规范单元 C*-代数，它将 $A$ 作为极大理想，且商 $\tilde{A}/A$ 同构于 C（参见 [5, Lemma 2.3]）。如果 $u$ 是 $A$（或 $\tilde{A}$）中的幺正算子，则

$(Ad u)a = uau^*$

定义了 $A$ 的一个内自同构。

两个纯态 $\phi$ 和 $\psi$ 等价，记作 $\phi \sim_A \psi$，如果存在 $A$（或 $\tilde{A}$）中的幺正算子 $u$，使得 $\phi = \psi \circ Ad u$。

**定理 1.** 假设 $A$ 是一个可分 C*-代数。那么 $\sim_A$ 要么是光滑的，要么存在一个连续映射
\(\Phi: [0, 1]^{\mathbb{N}} \to \tilde{A}\)
使得 $\alpha - \beta \in \ell_2$ 当且仅当 $\Phi(\alpha) \sim_A \Phi(\beta)$。

**推论 2.** 假设 $A$ 是一个可分 C*-代数。那么要么 $\sim_A$ 是光滑的，要么它不能被可数结构分类。

**证明.** 根据 [10]，只需证明如果 $\sim_A$ 不是光滑的，则一个湍流轨道等价关系可以 Borel 归约到 $\sim_A$。等价关系 $[0, 1]^N / \ell_2$ 众所周知是湍流的（例如，[11]），结论由定理 1 得出。

该结果在 [13, Theorem 2.8] 中通过直接证明湍流性被独立证明。如 [13, §3] 所指出，它蕴含了 Hjorth 关于离散群不可约表示的类似结果，以及其对局部紧群的加强。

### 1. 定理 1 的证明

回顾，CAR（正则反对易关系）代数（也称为费米子代数，或 $M_{2^\infty}$）定义为无限张量积

$M_{2^\infty} = \bigotimes_{n \in \mathbb{N}} M_2(\mathbb{C})$

其中 $M_2(\mathbb{C})$ 是 $2 \times 2$ 矩阵代数。或者，可以将 $M_{2^\infty}$ 视为 $n \in \mathbb{N}$ 时 $2^n \times 2^n$ 矩阵代数 $M_{2^n}(\mathbb{C})$ 的直极限。

以下 Glimm-Effros 二分法的类比是 [6] 的直接结果。值得注意的是，[8] 证明中的关键组合工具来自 Glimm。

**命题 3.** 如果 $A$ 是一个可分 C*-代数，则以下恰好有一项成立。

- (1) $\sim_A$ 是光滑的。
- (2) $\sim_{M_{2^\infty}} \le_B \sim_A$。

我们将证明 $\sim_{M_{2^\infty}}$ 在 Hjorth 的意义上是湍流的。

**引理 4.** 如果 $\xi$ 和 $\eta$ 是 $H$ 中的单位向量，则

$\inf\{||I - u|| : u \text{ unitary in } B(H) \text{ and } \langle u\xi | \eta \rangle = 1\} = \sqrt{2(1 - |\langle \xi | \eta \rangle|)}. \quad (*)$

**证明.** 令 $t = \langle \xi | \eta \rangle$。令 $\xi' = \frac{1}{\|proj_{\mathbb{C}\xi}\xi\|} proj_{\mathbb{C}\eta} \xi$。那么 (*) 左边的平方大于或等于

$||\xi - \xi'||^2 = ||\xi||^2 + ||\xi'||^2 - \frac{2}{\langle \xi | \eta \rangle} (\xi | \xi(\xi|\eta)) = 2 - 2|t|$.

对于 $\le$，令 $\zeta$ 为与 $\xi$ 正交的单位向量，使得

$\eta = t\xi + \sqrt{1-t^2}\zeta$

并令 \( u \) 为在 $\xi$ 和 $\zeta$ 的张成上由 \(\begin{pmatrix} t & -\sqrt{1-t^2} \\ \sqrt{1-t^2} & t \end{pmatrix}\) 给出，在其正交补上为恒等算子的幺正算子。那么 \( u\xi = \eta \)，直接计算得出 \(||I - u||^2 = 2 - 2t\)，如所要求。

如果 \(\xi$ 是希尔伯特空间中的单位向量，则由 \(\omega_\xi$ 表示向量态 \(a \mapsto \langle a\xi | \xi \rangle\)。如果 \(\xi_i$ 是 \(H_i$ 中的单位向量，对于 \(1 \le i \le m\)，则 \(\xi = \otimes_{i=1}^m \xi_i$ 是 \(H = \otimes_{i=1}^m H_i$ 中的单位向量，且 \(\omega_\xi$ 是 \(B(H)$ 上的向量态。

**引理 5.** 如果 \(H_i$ 是希尔伯特空间，且 \(\xi_i, \eta_i$ 是 \(H_i$ 中的单位向量，对于 \(1 \le i \le m\)，则

\(\text{inf} \{||I - u|| : u \text{ unitary and } \omega_{\otimes_{i=1}^m \xi_i} = \omega_{\otimes_{i=1}^m \eta_i} \circ \text{Ad } u\} = 2\sqrt{2(1 - \prod_{i=1}^m |\langle \xi_i | \eta_i \rangle|)}.\)

**证明.** \(m=1$ 的情况由引理 4 以及当 \(|\alpha|=1$ 时 \(\omega_\xi = \omega_{\alpha\xi}$ 这一事实得出。由于 \((\otimes_{i=1}^m \xi_i | \otimes_{i=1}^m \eta_i) = \prod_{i=1}^m \langle \xi_i | \eta_i \rangle$，一般情况是引理 4 的直接结果。

**定理 6.** _存在一个连续映射_ \(\Phi : (-\frac{\pi}{2}, \frac{\pi}{2})^\mathbb{N} \to \mathbb{P}(M_{2^\infty})\) _使得对于定义域中的所有_ \(\vec{\alpha}\) _和_ \(\vec{\beta}\) _，我们有_

\(\sum_n (\alpha_n - \beta_n)^2 < \infty \Leftrightarrow \Phi(\tilde{\alpha}) \sim_{M_{2^\infty}} \Phi(\tilde{\beta}).\)

**证明.** 考虑 \(M_2(\mathbb{C})$ 在 \(\mathbb{C}^2$ 上的标准表示。那么 \(M_2(\mathbb{C})$ 的纯态形式为 \(\omega_{(\cos \alpha, \sin \alpha)}$，其中 \(\alpha \in (-\frac{\pi}{2}, \frac{\pi}{2})\)。

令 \(\Phi(\tilde{\alpha}) = \otimes_{i=1}^\infty \omega_{(\cos \alpha_i, \sin \alpha_i)}$。该映射是连续的：如果 \(\alpha \in M_{2^\infty}$ 且 \(\epsilon > 0$，固定 \(m$ 和 \(\alpha' \in M_{2^m}$ 使得 \(||\alpha - \alpha'|| < \epsilon/2\)。那么 \(\Phi(\tilde{\alpha})(\alpha')$ 仅取决于 \(j \le m$ 时的 \(\alpha_j$，且以连续方式取决。

回顾，对于 \(0 < t_j < 1$，我们有 \(\prod_{j=1}^\infty t_j > 0$ 当且仅当 \(\sum_{j=1}^\infty (1 - t_j) < \infty$。因此，

\(\sum_{n=1}^\infty (\alpha_n - \beta_n)^2 < \infty \Leftrightarrow \sum_{n=1}^\infty \sin^2 \left( \frac{\alpha_n - \beta_n}{2} \right) < \infty \Leftrightarrow \prod_{n=1}^\infty \cos(\alpha_n - \beta_n) > 0.\)

假设 \(\prod_{n=1}^\infty \cos(\alpha_n - \beta_n) > 0$。在 \(M_{2^\infty} = \otimes_{n=1}^\infty M_2$ 的第 \(n$ 个 \(M_2$ 副本中，选取幺正算子 \(u_n$ 使得

\(||1 - u_n|| < \sqrt{2(1 - |\cos(\alpha_n - \beta_n)|)}\)

且 \(u_n(\cos \alpha_n, \sin \alpha_n) = (\cos \beta_n, \sin \beta_n)$。注意

\(((\cos \alpha_n, \sin \alpha_n)|(\cos \beta_n, \sin \beta_n)) = \cos(\alpha_n - \beta_n)$。

令 \(v_n = \otimes_{j=1}^n u_j$。那么 \(n \in \mathbb{N}$ 时的 \(v_n$ 构成一个柯西序列，因为 \(v_m - v_{m+n} = v_m(1 - \otimes_{j=m+1}^n u_j)$，因此

\(\|v_m - v_n\| < \sqrt{2(1 - \prod_{j=m}^\infty \cos(\alpha_j - \beta_j))}$。

令 \(v \in M_{2^\infty}$ 为该柯西序列的极限。由于对于每个 \(m$ 和 \(a \in M_{2^n}$，对于任何 \(n \ge m$ 我们都有 \(\Phi(\bar{\alpha})(a) = \Phi(\bar{\beta})(v_na v_n^*)$，因此 \(\Phi(\bar{\alpha}) = \Phi(\bar{\beta}) \circ \text{Ad } v$。

现在假设 \(\Phi(\bar{\alpha}) \sim_{M_{2^\infty}} \Phi(\bar{\beta})$，并且为了求得矛盾，假设 \(\prod_{n=1}^\infty \cos(\alpha_n - \beta_n) = 0$。存在 \(m$ 和幺正算子 \(u \in M_{2^m}$ 使得

\(\|\Phi(\bar{\alpha}) - \Phi(\bar{\beta}) \circ \text{Ad } u\| < \frac{1}{2}$。

（例如，见 [6]）。然而，我们可以找到足够大的 \(n > m$，使得对于 \(\xi_n = \otimes_{j=m}^\infty (\cos \alpha_j, \sin \alpha_j)$ 和 \(\eta_n = \otimes_{j=m}^\infty (\cos \beta_j, \sin \beta_j)$，量

\((\xi_n|\eta_n) = \prod_{j=m}^n \cos(\alpha_j - \beta_j)$

可以尽可能接近零。那么 \(\|\omega_{\xi_n} - \omega_{\eta_n}\|$ 可以尽可能接近 2，因为 \(a_n = \text{proj}_{\xi_n} - \text{proj}_{\eta_n}$ 的范数接近 1，而 \(\omega_{\xi_n}(a_n)$ 接近 1，同时 \(\omega_{\eta_n}(a_n)$ 接近 -1。\(\square\)

**定理 1 的证明.** 假设 \(\sim_A$ 不是光滑的。结论由 Glimm 的命题 3 和定理 6 得出。\(\square\)

### 2. 结语

我们注意到，对应于 C*-代数谱的等价关系类在另一种意义上是受限的。以下命题可能已为人所知（参见 [9, Corollary 1.3]）。

**命题 7.** 如果 \(A$ 是一个可分 \(C^*\)-代数，那么 \(\mathbb{P}(A)$ 上的关系 \(\phi \sim_A \psi$ 是 \(F_\sigma$。

**证明.** 如果需要，通过将 \(A$ 替换为其单元化，我们可以假设 \(A$ 是单元的。在 \(A$ 的幺正群中固定一个可数稠密集 \(\mathcal{U}$，并在 \(A_{\le 1}$ 中固定一个可数稠密集 \(\mathcal{D}$。我们声称

\(\phi \sim_A \psi \Leftrightarrow (\exists u \in \mathcal{U})(\forall a \in \mathcal{D})|\phi(a) - \psi(uau^*)| < 1\).





假设 \(\phi \sim_A \psi\) 并固定 \(v\) 使得 \(\phi = \psi \circ \text{Ad } v\)。如果 \(u \in \mathcal{U}\) 满足 \(\|v - u\| < 1/2\)，则

\(|\psi(u^* - vau^*)| = |\psi((u - v)au^* - va(u^* - v^*))| < 1\)

对所有 \(a \in A_{\le 1}\) 成立。

现在假设 \(u \in \mathcal{U}\) 满足对所有 \(a \in \mathcal{D}\) 都有 \(|\phi(a) - \psi(uau^*)| < 1\)。则 \(\|\phi - \psi \circ \text{Ad } u\| < 2\)，且根据 [7] 有 \(\phi \sim_A \phi\)。

对于希尔伯特空间 \(H\)，令 \(\mathcal{B}(H)\) 表示其有界线性算子组成的代数。设 \(\pi_1 : A \to \mathcal{B}(H_1)\) 和 \(\pi_2 : A \to \mathcal{B}(H_2)\) 是 \(A\) 的表示。若存在希尔伯特空间同构 \(u: H_1 \to H_2\) 使得下图交换，则我们称 \(\pi_1\) 和 \(\pi_2\) 是 *(酉)等价* 并记作 \(\pi_1 \sim \pi_2\)：

![](img/0e6b25c8c4acc56dcba39ab52af8f5e2_98_0.png)

\(\text{Ad } u(a) = uau^*\)

交换。

\(A\) 在某个希尔伯特空间 \(H\) 上的表示称为 *不可约* 的，如果 \(H\) 中没有非平凡的闭子空间在 \(A\) 的像下不变。\(A\) 的谱，记作 \(\hat{A}\)，是 \(A\) 的所有不可约表示的等价类组成的空间。GNS 构造将 \(A\) 的每个态 \(\phi\) 关联到一个表示 \(\pi_\phi\)（参见，例如，[5, Theorem 3.9]）。此外，\(\phi\) 是纯态当且仅当 \(\pi_\phi\) 是不可约的（[5, Theorem 3.12]），且对于纯态 \(\phi_1\) 和 \(\phi_2\)，\(\phi_1\) 和 \(\phi_2\) 等价当且仅当 \(\pi_{\phi_1}\) 和 \(\pi_{\phi_2}\) 等价（[5, Proposition 3.20]）。

固定一个可分 C*-代数 \(A\)。令 \(\text{Irr}(A, H_n)\) 表示 \(A\) 在维数为 \(n\) 的希尔伯特空间 \(H_n\) 上的不可约表示空间，其中 \(n \in \mathbb{N} \cup \{\aleph_0\}\)。每个 \(\text{Irr}(A, H_n)\) 都是一个波兰空间，其拓扑为使得所有函数 \(\text{Irr}(A, H_n) \ni \pi \mapsto (\pi(a)|\xi\eta) \in \mathbb{C}\)（其中 \(a \in A\)，\(\xi, \eta \in H_n\)）连续的最弱拓扑。换句话说，一个网 \(\pi_\lambda\) 收敛到 \(\pi\) 当且仅当对所有 \(a \in A\) 都有 \(\pi_\lambda(a)\) 收敛到 \(\pi(a)\)。由于 \(A\) 是可分的，\(A\) 的每个不可约表示的值域都在一个可分希尔伯特空间中，因此 \(\hat{A}\) 可以被视为 \(n \in \mathbb{N} \cup \{\aleph_0\}\) 的 \(\text{Irr}(A, H_n)\) 直和的商空间。因此 \(\hat{A}\) 继承自一个波兰空间的博雷尔结构（称为 *Mackey 博雷尔结构*）。对于 *I 型 C*-代数（也称为 GCR 或 postliminal），该空间是一个标准博雷尔空间。（所有这些概念在 [1, §4] 中有解释。）

由于纯态与不可约表示对应，我们可以将 A 的 Mackey 博雷尔结构与 \(\tilde{A}\) 中集合的一个 \(\sigma\)-代数识别起来。很容易验证，这个 \(\sigma\)-代数恰好由那些在 \(\mathbb{P}(A)\) 中的原像是 \(\mathbb{P}(A)\) 的博雷尔子集的集合组成。

Glimm 证明（[6], [14], §6.8），一个 C*-代数 A 的 Mackey 博雷尔结构是光滑的（即，同构于一个标准博雷尔空间）当且仅当 A 是 I 型 C*-代数。命题 3 是此结果的推论。

问题 8（Dixmier, 1967）。当一个简单可分 C*-代数的谱上的 Mackey 博雷尔结构不是标准的时，它是否总是相同的？

G. Elliott 推广了 Glimm 的结果，并证明简单 AF 代数的 Mackey 博雷尔结构是同构的（[3]）。（一个 C*-代数是 AF（近似有限）代数，如果它是有限维代数的直极限。）Elliott 结果的一个重述是：对于任意两个简单可分 AF 代数 A 和 B，存在一个博雷尔同构 \(F: \mathbb{P}(A) \to \mathbb{P}(B)\)，使得 \(\phi \prec_A \psi\) 当且仅当 \(F(\phi) \prec_B F(\psi)\)（参见 [3, §6]）。此外，定理 2 蕴含：如果 A 是简单可分 AF 代数，B 是非 I 型简单可分代数，则 \(\sim_A \le_B \sim_B\)。

根据这个定义，商结构 Borel(\(\mathbb{P}(A)\))/\(\sim_A\) 同构于 A 的 Mackey 博雷尔结构。注意，\(\sim_A\) 是光滑的当且仅当 A 的 Mackey 博雷尔结构是光滑的。

注意，可分 C*-代数 A 和 B 的 Mackey 博雷尔结构同构，当且仅当存在一个博雷尔同构 \(f: \tilde{X} \to \tilde{X}\)，使得 \(\pi_1 \sim_A \pi_2\) 当且仅当 \(f(\pi_1) \sim_B f(\pi_2)\)。因此，问题 8 在精神上与博雷尔等价关系理论颇为接近。

N. Christopher Phillips 受其与 Masamichi Takesaki 讨论的启发，提出了关于简单可分 C*-代数的 Mackey 博雷尔结构的更一般性问题。有两类（相关）问题：能否做出任何合理的事情，以及从逻辑角度看，这个问题有多糟糕？

问题 9。当从核 C*-代数到精确 C*-代数，再到甚至非精确的 C*-代数时，简单可分 C*-代数的 Mackey 博雷尔结构的复杂性是否会增加？

核和精确 C*-代数的定义参见，例如，[2]。

问题 10。假设 $A$ 和 $B$ 是 C*-代数，且 \(\sim_A\) 可博雷尔归约到 \(\sim_B\)。这一事实关于 \(A\) 和 \(B\) 之间的关系意味着什么？

## References

- [1] W. Arveson, *C*-代数邀请*, Springer-Verlag, New York, 1976, Graduate Texts in Mathematics, No. 39.
- [2] B. Blackadar, *算子代数*, Encyclopaedia of Mathematical Sciences, vol. 122, Springer-Verlag, Berlin, 2006, Theory of C*-algebras and von Neumann algebras, Operator Algebras and Non-commutative Geometry, III.
- [3] G. A. Elliott, *可分近似有限维 C*-代数谱上的 Mackey 博雷尔结构*, Trans. Amer. Math. Soc. **233** (1977), 59-68.
- [4] I. Farah, *扰动作用的基问题 II: c0-等价*, Proceedings of the London Mathematical Society **82** (2001), 1-30.
- [5] I. Farah and E. Wofsey, *集合论与算子代数*, Proceedings of the Appalachian set theory workshop. http://www.math.cmu.edu/~eschimme/Appalachian/Index.html (E. Schimmerling et al., eds.), 即将发表.
- [6] J. G. Glimm, *某类算子代数*, Trans. Amer. Math. Soc. **95** (1960), 318-340.
- [7] J. G. Glimm and R. V. Kadison, *C*-代数中的酉算子*, Pacific J. Math. **10** (1960), 547-556.
- [8] L. A. Harrington, A.S. Kechris, and A. Louveau, *博雷尔等价关系的 Glimm-Effros 二分法*, Journal of the American Mathematical Society **4** (1990), 903-927.
- [9] G. Hjorth, *非光滑无穷维群表示*, 预印本，可于 http://www.math.ucla.edu/~greg/ 查阅，1997.
- [10] *轨道等价关系与分类*, Mathematical Surveys and Monographs, vol. 75, American Mathematical Society, 2000.
- [11] G. Hjorth and A.S. Kechris, *博雷尔等价关系的新二分法*, The Bulletin of Symbolic Logic **3** (1997), 329-346.
- [12] G. Hjorth and A.S. Kechris, *博雷尔归约理论的最新进展*, Fundam. Math. **170** (2001), 21-52.
- [13] D. Kerr, H. Li, and M. Pichot, *扰动、表示与保痕作用*, Proc. London Math. Soc. (即将发表).
- [14] Gert K. Pedersen, *C*-代数及其自同构群*, London Mathematical Society Monographs, vol. 14, Academic Press Inc. [Harcourt Brace Jovanovich Publishers], London, 1979.

## 自动族

Sanjay Jain*, Yuh Shin Ong† and Shi Pu‡
School of Computing, National University of Singapore
Block COM1, 13 Computing Drive, Singapore 117417
* sanjay@comp.nus.edu.sg, †yushin@gmail.com and ‡pushi@nus.edu.sg

Frank Stephan
Department of Mathematics, National University of Singapore
Block S17, 10 Lower Kent Ridge Road, Singapore 119076
fstephan@comp.nus.edu.sg

本文总结了关于自动族的先前工作。然后，它研究了自动族成员的一个自然大小度量：族中成员语言的大小定义为其最小索引的长度。该度量满足与 Kolmogorov 复杂度相似的各种性质：特别是，语言的大小仅在常数意义下取决于底层自动族。这组大小度量被扩展到所有正则集上的一个度量。该扩展由识别该语言的最小确定有限自动机的某个运行中访问的状态的最大数量给出。此外，还给出了关于何时一类语言是自动族的子类的刻画。

Sanjay Jain 和 Frank Stephan 部分获得 NUS 资助编号 R252-000-308-112 和 R146-000-114-112 的支持。

### 1. 引言

自动族是一致正则的集族，主要用于归纳推理（学习理论）中，作为表示具有可判定一阶理论的假设空间的一种方式。对于这类空间，可以判定它们是否在极限下可解释地可学习，并拥有生成此类学习者的有效过程。此外，它们还被用于研究各种其他可学习性概念。自动族与自动图和自动结构密切相关。所有这些概念都基于有限自动机的概念。本工作正式化了相对于自动类的语言大小概念。它还将此大小与语言大小的各种度量联系起来，这些度量源自



源自其最小确定有限自动机。此外，给出了自动族相关属性及应用的概述。

该领域的基本概念是有限自动机。非正式地说，有限自动机可以被视为一种从左到右读取单词并具有恒定大小内存的算法；当它到达单词的右端时，算法会说“接受”或“拒绝”。这种非正式描述允许编写表示有限自动机的算法效果相当好；另一方面，当有人想要证明有限自动机的属性时，最好将其写为一组有限状态，并附带状态转换表、起始状态和一组终止状态。然后，自动机从左到右读取要检查的单词的符号，并且每次都根据一个转换表更改其状态，该转换表是形式为（旧状态，当前符号，新状态）的三元组集合。理想情况下，对于每个旧状态和当前符号，表中都有一个唯一的三元组；具有此属性的自动机称为“确定性有限自动机”（dfa），每个有限自动机都可以转换为这种形式的等价自动机，该自动机接受与原始自动机相同的语言。现在，为了研究自动结构，关键的推广是允许自动机同时跟踪多个输入，前提是这些输入的读取是同步的。非正式地说，该算法由一个循环组成。在循环的每次迭代中，算法首先从每个尚未耗尽的输入中读取一个符号，然后相应地更新其内部内存；内存被限制为恒定大小。在这里，算法知道输入何时耗尽和何时未耗尽，因此可以考虑这一信息。当每个输入都耗尽时，算法会说“接受”或“拒绝”。所有输入以相同速度读取这一事实很重要，否则模型将变得过于强大，并且此类模型理论中的某些不可判定性问题将出现。从数学上讲，也可以将其映射回单个输入的情况，该输入由输入的卷积形成。两个输入 x 和 y 的卷积 conv(x, y) 将由来自 x 和 y 的对应符号的对组成的符号构成；如果其中一个输入单词比另一个短，则通过足够多次地追加特殊符号 ◦ 将其带到相同长度；符号 ◦ 不包含在用于 x 和 y 的任何输入字母表中。可以以类似方式在两个以上的参数上定义 conv。下一个算法是一个示例，用于决定两个字符串 x 和 y 的字典序；该算法使用 Σ 上的底层序列 <：

- (1) 如果输入 x 已耗尽，则接受并终止。
- (2) 如果输入 y 已耗尽，则拒绝并终止。
- (3) 读取输入 x 的当前符号 a 和输入 y 的当前符号 b。
- (4) 如果 a < b，则接受并终止。
- (5) 如果 b < a，则拒绝并终止。
- (6) 转到 (1)。

请注意，如果两个单词相等，该算法也接受；因此它接受 x <=lex y 并拒绝 y <lex x。此外，该算法在可能时会做出早期决定。因此，在比较 25880 与 2593 时，算法在读取 25880 的 258 和 2593 的 259 后就会做出决定。为了更容易地表述算法，允许这种早期决定，尽管从形式上讲，算法必须扫描完整的输入。

除了像字典序这样的自动关系外，还可以定义自动函数，其中自动机识别函数 f 的方式如下：它读取 x 和 y 的卷积，当且仅当 x 在 f 的定义域中且 y = f(x) 时接受。自动族是具有以下属性的结构：有一个定义域 D 和一个索引定义域 I，它们都是正则集，加上 I x D 上的一个自动关系，定义一个族 {L_i : i \in I}，使得 x \in L_i 当且仅当底层关系包含 (i,x)。这样的族定义了 D 的子集类，当且仅当两个族包含相同的语言时，它们才具有相同的范围。在许多情况下，拥有一一索引也很方便，即对于不同的 i,j \in I，L_i != L_j。然而，在本工作中，此属性不是强制性的。自动结构早期的一个重要结果 [8, 9, 17] 是，每当使用其他自动关系或函数的一阶可定义关系或函数时，它本身也是自动的。此外，自动结构的一阶理论是可判定的。这两个结果使该领域在模型检查及类似应用中具有一定重要性，并且在构建归纳推理中的学习者时也经常使用这两个结果。自动族的下一个示例说明了该概念。

### 示例 1.1：令 \Sigma = {0, 1, 2} 且 D = \Sigma*。

所有 L_i = \Sigma^{|i|} 的族，其中 i \in {0}*，是一个自动族。识别该族的自动机当且仅当 i 和 x 具有相同长度时接受 conv(i,x)。

所有 \( L_i = \{x \in D : x \text{ extends } i\} \) 的族，其中 \( i \in \Sigma^* \)，是一个自动族；其中一个自动成员是 \( L_{001} = \{001, 0010, 0011, 0012, 00100, 00101, \dots, 00122, 001000, 001001, \dots\} \)。识别该族的自动机当且仅当 \( i \) 的每个符号在 \( x \) 中出现在相同位置时接受 \( conv(i, x) \)。

所有 \( i, j \in \Sigma^* \) 且 \( i <_{lex} j \) 的族 \( L_{conv(i,j)} = \{x : i <_{lex} x <_{lex} j\} \) 也是自动的；请注意，在某些特殊情况下，例如 \( j = i0 \)，语言 \( L_{conv(i,j)} \) 为空。识别该族的自动机主要检查 \( x \) 是否位于两个边界 \( i \) 和 \( j \) 之间，这两个边界在索引 \( conv(i, j) \) 中被编码。

所有 \( L_{i3a3b} \) 的族，其中 \( i3a3b \in I = \Sigma^* \cdot \{3\} \cdot \Sigma \cdot \{3\} \cdot \Sigma \) 且 \( L_{i3a3b} = \{ixaybz : x, y, z \in \Sigma^*\} \)，是自动的。例如，\( L_{0012231} \) 由正则表达式 \( 0012 \cdot (0 + 1 + 2)^* \cdot 2 \cdot (0 + 1 + 2)^* \cdot 1 \cdot (0 + 1 + 2)^* \) 给出。识别该自动族的自动机在输入 \( conv(i3a3b, u) \) 中到达相应位置时必须记住 \( a \) 和 \( b \) 的值，因为 \( a \) 和 \( b \) 可能在 \( u \) 中比在 \( i3a3b \) 中晚得多出现。这是可能的，因为有限自动机可以记住恒定量的信息。

### 示例 1.2：使用某个正则定义域 \( D \)，还可以对带有加法、关系 \( < \) 和识别斐波那契数的谓词 \( Fib \) 的自然数进行编码 [28]。

如果现在 \( \phi(x, i, j, k) \) 是一个使用 \( +, <, Fib \) 和自然数定义的具有四个输入的一阶公式，那么所有 \( L_{conv(i,j,k)} = \{x \in D : \phi(x, i, j, k) \text{ 为真}\} \) 的族是一个自动族，其中索引定义域是 \( D \) 中三个元素的所有卷积的集合。这样的公式 \( \phi \) 的一个示例是 \( \phi(x, i, j, k) \Leftrightarrow \exists y \exists z [i < x + y < j \wedge x + y = x + z + z + z + 2 \wedge Fib(x + y + y + k)] \)。

请注意，上述示例更符合自动结构的传统风格，其中编码的所有方面都可以自由选择以满足规范。自动族通常更固定一些；这里人们希望为给定的正则语言类找到一个自动索引；也就是说，虽然索引被视为“选择”，但类中的语言和定义域 \( D \) 更被视为“给定”。下一节的结果将建立关于索引的各种事实，表明索引并非完全自由，但其中一些方面由自动族必须表示的类决定。有关自动结构的更多信息，请参见 [4, 5, 8, 9, 16, 17, 25, 26, 28]。






### 2. 语族中语言的大小

有了自动族的概念，人们可以利用其索引来为给定族内的语言大小引入一个度量。

### 定义 2.1:
给定一个自动族 $\mathcal{L}$ 和一种语言 $R \in \mathcal{L}$，令 $d_L(R) = \min\{|i| : i \in I \land L_i = R\}$ 为 $R$ 的大小。

下一个结果表明，大小仅依赖于所选自动族的一个加法常数；因此，扩展底层族或仅更改其索引对族内语言的大小影响不大。

### 命题 2.2:
设 $\mathcal{L} = \{L_i : i \in I\}$ 和 $\mathcal{H} = \{H_j : j \in J\}$ 为两个自动族。那么存在一个常数 $c$，使得对所有 $R \in \mathcal{L} \cap \mathcal{H}$，$d_L(R)$ 和 $d_H(R)$ 相差至多 $c$。

证明: 基本思想是考虑集合

$$O = \{conv(i, j) : i \in I \text{ and } j \in J \text{ and } L_i = H_j \text{ and } i, j \text{ are the length-lexicographically least indices of their respective sets}\}.$$

注意，当 $conv(i, j), conv(i', j') \in O$ 时，$(i = i' \land j = j') \Rightarrow (i = i' \land j = j')$。长度-字典序 $<_u$ 是自动的。因此，$O$ 可从自动关系中一阶定义：

$$conv(i, j) \in O \Leftrightarrow i \in I \land j \in J \land \forall x \in L_i \Leftrightarrow x \in H_j \land \forall i' \in I [(\forall y \in D [y \in L_{i'} \Leftrightarrow y \in L_i]) \Rightarrow i \le_U i'] \land \forall j' \in J [(\forall y \in D [y \in H_{j'} \Leftrightarrow y \in H_j]) \Rightarrow j \le_U j'].$$

根据这一事实，并引用 Khoussainov 和 Nerode [17] 的结果，可知集合 $O$ 是正则的。

现在使用以下版本的抽取引理：如果 $R$ 是正则语言，则存在一个常数 $c$，使得对于所有 $uvw \in R$ 且 $|v| > c$，也存在某个字符串 $t$（由从 $v$ 中取出的至多 $c$ 个符号组成）使得 $utw \in R$。

将此版本的抽取引理应用于 $O$。设 $c$ 为相应的常数。对于任意 $conv(i, j) \in O$，取 $u$ 为 $conv(i, j)$ 长度为 $\min\{|i|, |j|\}$ 的前缀，$v$ 为长度为 $\max\{|i|, |j|\} - \min\{|i|, |j|\}$ 的后缀，$w$ 为空字符串。假设 $|v| > c$，并令 $t$ 由从 $v$ 中取出的至多 $c$ 个字符组成，如上述抽取引理所述。现在 $ut \in O$。有两种情况。如果 $|j| > |i| + c$，则存在一个更短的 $j' \in J$，使得 $conv(i, j') = ut$ 且 $conv(i, j') \in O$；否则 $|i| > |j| + c$，且存在一个更短的 $i' \in I$，使得 $conv(i', j) = ut$ 且 $conv(i', j) \in O$。因此，在任一情况下，除了 $conv(i, j)$ 之外，还存在另一对，即 $conv(i', j)$ 或 $conv(i, j')$，属于 $O$；这一对在 $conv(i, j)$ 的一个坐标上相同但不在两个坐标上都相同，这与 $O$ 的选取相矛盾。因此，不可能出现 $|i| > c$。于是，$i$ 和 $j$ 的长度相差至多常数 $c$。

此结果与 Kolmogorov 复杂度领域 [20] 中的相应结果有几分相似：一个对象的 Kolmogorov 复杂度仅依赖于底层通用机器的一个常数。主要区别在于，此处的度量 $d_L$ 仅定义于正则语言的一个子族 $\mathcal{L}$ 而非全部正则语言；这引发了一些问题，在下文中将探讨在多大程度上可以克服这些问题。在下一节进行此探讨之前，首先指出与 Kolmogorov 复杂度的一个类比：布尔运算以及集合在函数下的像，本质上具有输入集的复杂度。

### 注释 2.3:
给定一个自动族 $\mathcal{L} = \{L_i : i \in I\}$ 和一个自动谓词 $\Phi$，它将 $n$ 个输入 $L_{i_1}, L_{i_2}, \dots, L_{i_n}$ 映射到一个新集合 $\Phi(L_{i_1}, L_{i_2}, \dots, L_{i_n})$。那么存在一个新的自动族 $\mathcal{H}$，使得对于每个 $i_1, i_2, \dots, i_n$，都有 $\Phi(L_{i_1}, L_{i_2}, \dots, L_{i_n})$ 包含于 $\mathcal{H}$ 且 $d_L(\Phi(L_{i_1}, L_{i_2}, \dots, L_{i_n})) \le c + \max\{d_L(L_{i_1}), d_L(L_{i_2}), \dots, d_L(L_{i_n})\}$，其中 $c$ 是仅依赖于 $\mathcal{L}$、$\mathcal{H}$ 和 $\Phi$ 的常数。此类算子 $\Phi$ 的例子包括布尔运算，如并、交和补，以及在自动函数 $f$ 下形成值域：$\Phi(L) = \{f(x) : x \in L\}$。

### 3. 通用复杂度量

在下文中，设 $A_R$ 为接受 $R$ 的最小确定有限自动机；$A_R$ 必须是完备的，即对于每个状态 $p$ 和每个符号 $a \in \Sigma$，都有且仅有一个状态 $q$，使得 $A_R$ 在输入 $a$ 下从 $p$ 转移到 $q$。设 $d_{fa}(R)$ 表示 $A_R$ 的状态数，$d_{run}(R)$ 表示最大的 $n$，使得对于某个输入单词 $x$，$A_R$ 在 $x$ 上经过 $n$ 个不同的状态。注意 $d_{run}(R) \le d_{fa}(R)$。下一个结果建立了反向方向的不等式。这一不等式表明，对于每个 $n$，只有有限多个 $R$ 满足 $d_{run}(R) = n$。因此，$d_{run}$ 满足衡量语言大小的某些最低要求。

### 命题 3.1:
设 $R \subseteq \Sigma^*$ 为正则语言。如果 $\Sigma$ 至少有两个成员，则

$$d_{fa}(R) \le \frac{|\Sigma|^{d_{run}(R)} - 1}{|\Sigma| - 1};$$

否则 $d_{fa}(R) = d_{run}(R)$。

证明: 回顾 $A_R$ 是识别 $R$ 的最小确定有限自动机。可以考虑 $A_R$ 的所有运行构成的有限树 $T$，其中没有状态被访问两次。这棵树 $T$ 的高度至多为 $d_{run}(R) - 1$。此外，$A_R$ 的每个状态都出现在树 $T$ 中，因为它可以通过无重复运行到达。当 $\Sigma$ 恰有一个元素时，$T$ 有 $d_{run}(R)$ 个成员且 $d_{fa}(R) = d_{run}(R)$。当 $\Sigma$ 至少有两个成员时，公式

$$d_{fa}(R) \le |T| \le |\Sigma|^0 + |\Sigma|^1 + \dots + |\Sigma|^{d_{run}(R)-1} = \frac{|\Sigma|^{d_{run}(R)} - 1}{|\Sigma| - 1}$$

给出了 $T$ 成员数量的上界，从而也给出了 $d_{fa}(R)$ 的值的上界。

### 注释 3.2:
在字母表 $\Sigma$ 至少有两个符号的情况下，指数上界看起来很大，但差距无法缩小得多。

这一事实及后续结果的证明使用了导数的记号：$L[x] = \{y : xy \in L\}$ 称为 $L$ 在 $x$ 处的 *导数*。注意 $d_{fa}(L)$ 与 $L$ 的不同导数的数量一致。

该指数上界由示例家族 $L_0, L_1, L_2, \dots$ 证实，其中 $L_n = \{xx : x \in \Sigma^n\}$。此时 $d_{run}(L_n) = 2n + 2$，而 $d_{fa}(L_n) \ge |\Sigma|^n$，因为对于每个 $x \in \Sigma^n$，导数 $L_n[x] = \{x\}$ 编码了 $x$。

基于自动族的大小与这两个度量之间存在以下联系。

### 定理 3.3:
对于每个自动族 $\mathcal{L}$，存在一个常数 $c$，使得对所有 $R \in \mathcal{L}$，都有 $d_{fa}(R) \le d_L(R) \cdot c + 1$。

证明: 设 $\Sigma$ 为满足所有 $R \in \mathcal{L}$ 的 $\mathcal{L} \subseteq \Sigma^*$ 的字母表，并设 $A$ 为识别自动类的自动机。也就是说，存在一个正则索引集 $I$，使得 $\mathcal{L} = \{L_i : i \in I\}$，以及一个确定有限自动机 $A$，它当且仅当 $i \in I$ 且 $x \in L_i$ 时接受 $conv(i, x)$。设 $c$ 为 $A$ 的状态数。设 $n$ 为某个 $L_i$ 的索引 $i$ 的长度。现在构造一个自动机 $Comb(A, i)$，它识别语言 $L_i$ 且最多有 $n \cdot c + 1$ 个状态。$Comb(A, i)$ 的构造如下。

- $Comb(A, i)$ 的字母表为 $\Sigma$。
- 对于 $m < n$ 令 $X_m = \Sigma^m$，对于 $m = n$ 令 $X_m = \bigcup_{k \ge n} \Sigma^k$。
- $Comb(A, i)$ 的状态集合是集合 $Q_0, Q_1, \dots, Q_n$ 的并集，其中 $Q_m$ 由所有对 $(q, m)$ 组成，$q$ 是 $A$ 的一个状态，使得对于某个 $x \in X_m$，$A$ 在读取 $conv(i, x)$ 的前 $|x|$ 个符号后处于状态 $q$。
- 对于 $m < n$，如果存在一个长度为 $m+1$ 的单词 $x \in X_{m+1}$，使得 $A$ 在读取 $conv(i, x)$ 的前 $m$ 个符号后处于状态 $q$，在读取前 $m+1$ 个符号后处于状态 $p$，且 $x$ 的最后一个符号为 $a$，则从 $(q, m)$ 到 $(p, m+1)$ 在符号 $a$ 上存在转移。此外，如果存在一个单词 $x \in X_n$，使得 $A$ 在读取 $conv(i, x)$ 后处于状态 $q$，在读取 $conv(i, xa)$ 后处于状态 $p$，则从 $(q, n)$ 到 $(p, n)$ 在符号 $a$ 上存在转移。不存在其他转移。
- 注意 $Q_0$ 仅包含 $(s, 0)$，其中 $s$ 是 $A$ 的起始符号；$(s, 0)$ 则是自动机 $Comb(A, i)$ 的起始状态。
- $Comb(A, i)$ 的接受状态是所有形式为 $(p, m)$ 的状态，使得存在 $x \in X_m \cap L_i$，且 $Comb(A, i)$ 在输入 $x$ 上从状态 $(s, 0)$ 转移到状态 $(p, m)$。

注意 $|Q_0| = 1$ 且一般来说 $|Q_m| \le c$。因此 $Comb(A, i)$ 最多有 $n \cdot c + 1$ 个状态。此外，可以证明 $Comb(A, i)$ 在输入 $x$ 上从状态 $(s, 0)$ 转移到状态 $(q, m)$ 当且仅当 $x \in X_m$ 且 $A$ 在读取 $conv(i, x)$ 的前 $|x|$ 个符号后从起始状态 $s$ 转移到状态 $q$。现在假设 $x, y$ 使得 $Comb(A, i)$ 在处理 $x, y$ 后处于相同的状态 $(q, m)$。显然 $x, y \in X_m$。如果 $m < n$，则在分别读取 $conv(i, x)$ 和 $conv(i, y)$ 的前 $m$ 个符号后，$A$ 处于相同的状态。因此 $A$ 接受 $conv(i, x)$ 当且仅当 $A$ 接受 $conv(i, y)$；故 $x \in L_i$ 当且仅当 $y \in L_i$。此外，如果 $m = n$，则在读取 $conv(i, x)$ 和 $conv(i, y)$ 后，$A$ 处于相同的状态 $q$。同样，$x \in L_i$ 当且仅当 $y \in L_i$。由此可知，$H_{q,m} = \{z \in \Sigma^* : Comb(A, i)$，在输入 $x$ 上，从状态 $(s, 0)$ 转移到状态 $(q, m)\}$ 要么是 $L_i$ 的子集，要么与 $L_i$ 不相交。因此，根据 $Comb(A, i)$ 的定义，自动机 $Comb(A, i)$ 接受 $H_{q,m}$ 的成员当且仅当 $H_{q,m} \subseteq L_i$，并拒绝 $H_{q,m}$ 的成员当且仅当 $H_{q,m} \cap L_i = \emptyset$。由此可知 $Comb(A, i)$ 识别语言 $L_i$。$L_i$ 的最小自动机的状态数不超过 $Comb(A, i)$ 的状态数。所以 $d_{fa}(L_i) \le |i| \cdot c + 1$，从而定理得证。

### 注释 3.4:
上述定理中的乘法常数 $c$ 确实是需要的：如果 $\mathcal{L}$ 是由至多 $c$ 个字符串组成的所有有限语言的类，



那么，每个接受语言 \( L_n = \{0^i1^n0^d : d < c\} \) 的自动机都需要至少 \( c \cdot n \) 个状态，以便记忆 0 的数量，然后计算 1 的数量，再将 1 块之后的 0 的数量与记忆的值进行比较。此外，可以轻松验证——除了一个加法常数之外——\( d_{\mathcal{L}}(L_n) = n \)。

下一个结果是本文的主要贡献。它表明 \( d_{run} \) 是一个在至少一个方面符合预期的度量：对于任何自动类 \( \mathcal{L} \)，度量 \( d_C \) 和 \( d_{run} \) 在 \( \mathcal{L} \) 上至多相差一个常数。

### 定理 3.5：对于每个自动族 \( \mathcal{L} \)，存在一个常数 \( c' \)，使得对于所有 \( R \in \mathcal{L} \)，值 \( d_{run}(R) \) 和 \( d_C(R) \) 相互之间最多相差 \( c' \)。

### 证明：设 \( \mathcal{L} \) 为给定的自动族，设 \( c \) 为识别该族的最小自动机 \( A \) 的状态数。设 \( R \in \mathcal{L} \)。

现在证明 \( d_{run}(R) \le d_C(R) + c \)。对于每个索引 \( i \in I \)，按定理 3.3 中描述的方式构造自动机 \( Comb(A, i) \)。在任何运行中，该自动机最多经过 \( |i| + c \) 个状态；具体来说，对于每个 \( m < |i| \)，最多经过 \( Q_m \) 中的一个状态，并最多经过 \( Q_{|i|} \) 中的 \( c \) 个状态。在输入 \( x \) 上，最小自动机 \( A_R \) 经过的状态数最多与 \( Comb(A, i) \) 一样多。因此，得到的界也是 \( d_{run}(R) \) 的一个界。

现在证明 \( d_C(R) \) 被 \( d_{run}(R) \) 加上一个与 \( R \) 无关的常数所界定。对于 \( i \in I \)，令 \( L_i[x] = \{y : xy \in L_i\} \) 为语言 \( L_i \) 的一个导数。现在，如果 \( |x| \ge |i| \)，则可以构造以下接受导数 \( L_i[x] \) 的自动机 \( B \)：

- \( B \) 的状态集等于 \( A \) 的状态集；
- \( B \) 的起始状态是 \( A \) 在读取 \( conv(i, x) \) 的前 \( |x| \) 个符号后所处的状态；
- \( B \) 从 \( p \) 到 \( q \) 在符号 \( a \) 上的状态转移当且仅当 \( A \) 在单符号字 \( conv(i, a) \) 上从 \( p \) 到 \( q \)；
- \( B \) 和 \( A \) 的接受状态相同。

因此，语言 \( L_i[x] \) 由仅含 \( c \) 个状态的自动机识别。令 \( B_q \) 为起始状态为 \( q \) 的自动机 \( B \)。现在令 \( n \) 为最小的正自然数，使得对于每个 \( x \in \{0, 1\}^n \)，\( L_i[x] \) 由某个自动机 \( B_q \) 识别。注意，\( q \) 的选择仅取决于 \( A \) 在读取 \( conv(i, x) \) 的前 \( |x| \) 个符号后所处的状态。不失一般性，某些 \( B_q \) 接受空字符串，而某些则不接受。

现在令 \( t : \{1, 2, \dots, c\} \to \{1, 2, \dots, c\} \) 编码一个满足以下条件的有限函数：

- 如果存在 \( x \in \Sigma^n \) 且 \( A \) 在处理 \( conv(i, x) \) 的前 \( n \) 个符号后处于状态 \( b \)，则 \( B_{t(i)} \) 识别 \( L_i[x] \)；
- 如果存在 \( y \in \Sigma^* \) 且 \( |y| < n \)，使得 \( A \) 在处理 \( conv(i, y) \) 的前 \( n \) 个符号后处于状态 \( b \)，则 \( B_{t(i)} \) 接受空字符串当且仅当 \( y \in L_i \)。

注意，如果存在 \( x, y \in \Sigma^* \) 且 \( |x| = n \wedge |y| < n \)，并且 \( A \) 在分别处理 \( conv(i, x) \) 和 \( conv(i, y) \) 的前 \( n \) 个符号后处于相同的状态，那么 \( x \in L_i \) 当且仅当 \( y \in L_i \) 当且仅当空字符串在 \( L_i[x] \) 中。因此，上述条件互不矛盾，映射 \( t \) 存在。

使用 \( n \) 和 \( t \)，可以用一个索引 \( j \) 对 \( L_i \) 进行编码，其中 \( j \) 是 \( t \) 与 \( i \) 的前 \( n \) 个符号的卷积。注意，存在一个自动函数 \( f \)，使得 \( f(i) = j \)，如上所述；原因是 \( n \) 和 \( t \) 可以使用一阶公式从 \( i \) 和 \( \mathcal{L} \) 的索引中定义。令 \( J = \{f(i) : i \in I\} \) 和 \( H_{f(i)} = L_i \)；集合 \( J \) 是正则的，族 \( \{H_j : j \in J\} \) 是自动的。

现在令 \( i \in I \) 和 \( j = f(i) \)。根据泵引理，\( L_i \) 中每个长度为 \( d_{run}(L_i) \) 的单词都形式为 \( uvw \)，使得 \( L_i[uv^{|i|}w] = L_i[uvw] \)。因此，\( L_i[uvw] \) 由某个自动机 \( B_q \) 识别，故 \( |j| \le d_{run}(L_i) \)。于是，对于所有 \( R \in \mathcal{L} \)，都有 \( d_{run}(R) \ge d_{\mathcal{H}}(R) \)。由于 \( d_{\mathcal{C}}(R) \) 和 \( d_{\mathcal{H}}(R) \) 最多相差一个常数（命题 2.2），可得 \( d_{\mathcal{C}}(R) \le d_{run}(R) + c'' \)，其中 \( c'' \) 为某个常数。

根据上述分析，\( d_{run}(R) \) 与 \( d_{\mathcal{C}}(R) \) 仅相差一个与 \( R \) 无关的常数。

### 推论 3.6：对于每个自动族 \( \mathcal{L} \)，存在一个常数 \( c \)，使得对于所有 \( R \in \mathcal{L} \)，都有 \( d_{\mathcal{C}}(R) \le d_{ufa}(R) + c \)。

以下结果表明——当限制于自动族时——族中成员之间的布尔运算和像的大小不会比相应的组件大得多。这种情况与柯尔莫哥罗夫复杂度的情况类似。

### 定理 3.7：对于定义域 \( D \) 上的每个自动族 \( \mathcal{L} \) 和定义域 \( D \) 上的每个自动函数 \( f \)，存在一个常数 \( c \)，使得对于所有 \( L, H \in \mathcal{L} \)，都有

- \( d_{run}(L \cup H) \le \max\{d_{run}(L), d_{run}(H)\} + c \),
- \( d_{run}(L \cap H) \le \max\{d_{run}(L), d_{run}(H)\} + c \),
- \( d_{run}(D-L) \le d_{run}(L) + c \) 且
- \( d_{run}(\{f(x) : x \in L\}) \le d_{run}(L) + c \)。

然而，如果不限制于自动族，此列表中的第一、第二和第四个条件不成立。

### 证明：此结果的主要部分源自命题 2.2、注 2.3 和定理 3.5。因此，证明的其余部分是表明这些联系一般不成立，第三个条件除外，该条件仅通过在 D 内交换接受和拒绝来获得。

令 \( n \in \{1, 2, 3, ...\} \)。对于前两个条件，考虑语言 \( (\Sigma^n)^* \) 和 \( (\Sigma^{n+1})^* \)。虽然 \( d_{run}((\Sigma^n)^*) = n \) 且 \( d_{run}((\Sigma^{n+1})^*) = n + 1 \)，但 \( d_{run}((\Sigma^n)^* \cup (\Sigma^{n+1})^*) = n(n+1) \) 且 \( d_{run}((\Sigma^n)^* \cap (\Sigma^{n+1})^*) = n(n+1) + 1 \)。对于第四个条件，假设 \( \Sigma = \{0, 1, 2\} \) 并考虑自动函数 \( f \)，该函数在每个这些数字的第二次出现时交换 1 和 2。因此 \( f(001001001001) = 001002001002 \) 且 \( f(121212121212121) = 111111112222222 \)。令 \( L = (0^n1)^* \)。那么 \( \{f(x) : x \in L\} = (0^n10^n2)^* + (0^n10^n2)^* \cdot 0^n1 \)。虽然 \( d_{run}(L) = n + 2 \)，但 \( d_{run}(\{f(x) : x \in L\}) = 2n + 3 \)。

### 注 3.8：除了 \( d_{run} \)，还可以考虑以下度量：\( d_{df}(R) \) 是最大的数 \( n \)，使得存在一个输入 \( x \in \Sigma^* \)，对于该输入，\( R \) 的最小自动机 \( A_R \) 正好经过 \( n \) 个状态且不重复任何状态。

注意，对于每个正则语言 \( R \)，都有 \( d_{df}(R) \le d_{run}(R) \le d_{dfa}(R) \)，且命题 3.1 的证明直接给出

$$d_{dfa}(R) \le \frac{|\Sigma|^{d_f(R)} - 1}{|\Sigma| - 1}$$

适用于 \( \Sigma \) 至少有两个元素的情况。此外，定理 3.5 也适用于用 \( d_{df} \) 替换 \( d_{run} \) 的情况。

尽管这两个度量有许多类似的结果，但 \( d_{run} \) 和 \( d_{df} \) 并不相同。考虑语言 \( R = \{0^n, 1^n\}^* \)，其中 \( n \ge 2 \)。最小自动机 \( A_R \) 有由 \( 0^m \)（\( m < n \)）、\( 1^m \)（\( m < n \)）到达的状态，加上一个永不离开的拒绝状态；由于初始状态在此列表中被重复计算，总共有 \( 2n \) 个状态，且 \( d_{dfa}(R) = 2n \)。在单词 \( 0^n1^n01 \) 上访问了所有状态，因此 \( d_{run}(R) = 2n \)。然而 \( d_{df}(R) = n + 1 \)，且这个最大值在输入 \( 0^{n-1} \) 上取得。





### 4. 自动族的刻画

本节的核心问题是：正则语言的类 $\mathcal{L}$ 何时是某个自动族的子类。答案是：类中的每种语言都必须能由特定形式的自动机表示。

### Theorem 4.1:
类 $\mathcal{L}$ 是自动族的子类，当且仅当存在常数 $c$，使得每个 $R \in \mathcal{L}$ 都由一个确定有限自动机接受，该自动机的状态可以划分为集合 $Q_0, Q_1, Q_2, \dots, Q_n$，满足以下条件：每个集合 $Q_m$ 最多有 $c$ 个状态；$Q_0$ 仅由起始状态组成；如果存在从状态 $p$ 到状态 $q$ 的转移，则存在 $r, r'$ 使得 $p \in Q_r, q \in Q_{r'}$ 且 $r' = \min\{r + 1, n\}$。

### Proof:
给定带有识别该类的自动机 $A$ 的自动类 $\mathcal{L}$，可以对每个 $i \in I$ 构造自动机 $\text{Comb}(A, i)$ 以按定理 3.3 识别 $L_i$；可以清楚地看出该自动机属于上述形式。

对于逆向方向，考虑类 $\mathcal{H}$，即所有由给定固定常数 $c$ 的上述形式自动机接受的语言的类。$\mathcal{H}$ 的索引 $j$ 由分别对 $Q_0, Q_1, \dots, Q_n$ 进行编码的符号组成。对于每个 $Q_m$，编码 $Q_m$ 中哪些状态（编号为 $1, 2, \dots, c$）是接受状态，以及基于来自 $\Sigma$ 的各种输入，从 $Q_m$ 到 $Q_{\min(m+1,n)}$ 有哪些转移。不失一般性，状态 $1$ 来自 $Q_0$ 是起始状态，无需编码。现在 $J = \Gamma^*$，其中

```
\(\Gamma = \{\text{reject}, \text{accept}\}^c \times \{1, 2, \dots, c\} \times (\{1,2,\dots,c\} \times \Sigma),\)
```

也就是说，$\Gamma$ 中的每个符号对 $Q_m$ 中的 $c$ 个状态的接受情况以及到 $Q_{\min(m+1,n)}$ 的转移表进行编码。不失一般性，空串仅对空语言进行编码。此约定允许避免对索引 $j$ 进行域检查。

由于有限自动机等同于以常数内存从左到右处理单词的算法，该算法现在比自动机的情况给出得更加明确。它分阶段运行，并记忆可以用常数个比特存储的信息；注意这些比特的数量取决于 $c$ 的值，而不取决于 $n$ 的值。为便于阅读，这些信息记忆在变量中，这些变量在前两个步骤中初始化。算法在步骤 (2) 和 (4) 中读取符号，除非已到达相应输入（$j$ 和 $x$）的末尾，在这种情况下最后一个值不会被覆盖。如果 $j$ 为空，则算法拒绝所有 $x$。

- (1) 变量：status $\in \{\text{reject}, \text{accept}\}$；state $\in \{1, 2, \dots, c\}$；$a \in \Sigma$（当前要处理的输入符号）；$b$（当前 $Q_m$ 的表）。令 state = 1，并令 $b$ 为一个编码，使得 1 是拒绝状态且所有转移都从 1 到 1。
- (2) 如果有 $j$ 的编码符号要读取，则读取 $b$，否则保持 $b$ 不变。
- (3) 如果根据 $b$ 当前的 state 值是接受状态，则令 state = accept，否则令 state = reject。
- (4) 如果有输入单词的符号要读取，则读取 $a$，否则根据 status 接受/拒绝并终止。
- (5) 从 $b$ 解码 state 的新值，取决于 $a$ 和当前的 state 值。
- (6) 转到 (2)。

验证留给读者，因为它虽然直接但冗长。注意 $\mathcal{L}$ 是自动的，当且仅当集合 $\{j \in J : H_j \in \mathcal{L}\}$ 是正则的。$\square$

定理 4.1 的刻画可以推广到更一般的形式。回顾 $R[x]$ 是集合 $\{y \in \Sigma^* : xy \in R\}$。

### Theorem 4.2:
类 $\mathcal{L}$ 是自动族的子类，当且仅当存在常数 $c$，使得 $R \in \mathcal{L}$ 当且仅当存在 $n$ 使得：

- 对每个 $m$，存在最多 $c$ 个不同的导数 $R[x]$，其中 $x \in \Sigma^m$；
- 存在最多 $c$ 个不同的导数 $R[x]$，其中 $x \in \Sigma^* \wedge |x| \ge n$。

此结果对一元字母表的情况有一个有趣的推论。

### Corollary 4.3:
如果 $\Sigma = \{0\}$，则 $\mathcal{L}$ 包含于某个自动族，当且仅当存在正则语言的有限类 $\mathcal{F}$，使得 $\mathcal{L}$ 中的每种语言都等于 $H \cup (0^m \cdot L)$，其中 $m$ 某个值，$L \in \mathcal{F}$ 某个值，$H \subseteq \{0^\ell : \ell \le m\}$ 某个值。

在学习理论中，一个重要且研究广泛的家族是模式语言 [2, 18, 27]。这里模式是由常量和变量组成的字符串，模式生成的语言是所有通过将变量替换为字符串而得到的单词的集合。如果替换变量的字符串允许为空，则这些语言称为 "可擦除模式语言"；如果替换变量的字符串不允许为空，则这些语言称为 "不可擦除模式语言"。模式语言的可学习性已被广泛研究，虽然对于不可擦除模式语言的类存在一个解释式学习者 [2]，但在可擦除模式语言的情况下不存在这样的学习者 [24]。特别是，"正则模式语言"类非常重要，人们可能会问它的自动对应物是什么。这里 Shinohara [27] 定义，如果模式包含每个变量最多一次，则该模式称为正则模式。所以如果 $\Sigma = \{0, 1, 2\}$ 且模式是 $i = 0112x1x21y12z$，则该模式生成的语言由正则表达式 $01121 \cdot (0 + 1 + 2)^* \cdot 121 \cdot (0 + 1 + 2)^* \cdot 112 \cdot (0 + 1 + 2)^*$ 给出；在不可擦除的情况下，必须将 "$(0 + 1 + 2)^*$" 替换为 "$(0 + 1 + 2) \cdot (0 + 1 + 2)^*$"，因为每个变量至少代表一个字母。

### Theorem 4.4:
设 $\mathcal{L}$ 为由正则模式生成的可擦除模式语言的类。类 $\mathcal{L}$ 包含于某个自动族，当且仅当存在常数 $c$，使得在该家族中每种语言的每个模式中，第一个变量出现后最多有 $c$ 个常量。

### Proof:
在 $\Sigma$ 只有一个元素（例如 0）的情况下，变量和常量可交换，该类中的每种模式语言都由一个常量在前、变量在后的模式生成。可以不失一般性地假设最多有一个变量。因此，在一元字母表上，所有可擦除正则模式语言的类包含于由模式 $\{x, 0x, 00x, 000x, \dots\} \cup \{\epsilon, 0, 000, \dots\}$ 中的某一个生成的语言的自动族中。所以假设 $\Sigma$ 至少有两个元素的情况。

给定常数 $c$，首先证明存在一个自动族，包含所有第一个变量出现后最多有 $c$ 个常量的可擦除正则模式语言。注意，只有有限多个以变量开头且包含最多 $c$ 个常量的正则模式；原因是，如果变量可以取空词且不重复，则重复变量 $xy$ 的效果与单个变量相同。现在令 $\Gamma$ 为所有这些模式的集合，并假设 $\Gamma$ 被编码使其与 $\Sigma$ 不交。选择 $\Sigma^*$ 作为索引。如果 $L_g$ 是由 $g \in \Gamma$ 生成的语言，则将此定义扩展为 $L_{ig} = i \cdot L_g$，其中 $i \in \Sigma^*$。所有 $L_{ig}$ 的家族是自动的，因为识别 $\{\text{conv}(ig, x) : x \in L_{ig}\}$ 的有限自动机接受 $\text{conv}(ig, x)$ 当且仅当存在某个 $y$ 使得 $x = iy$ 且 $y \in L_g$；注意后者可以被检查，因为只有有限多个形式为 $L_g$（$g \in \Gamma$）的语言——因此，可以组合相应的有限自动机来得到一个用于检查 $y \in L_g$ 是否成立的自动机。





对于逆方向，假设给定了一个擦除正规模式语言的自动族 \(\{L_i : i \in I\}\)。如定理 3.5 证明所示，存在一个常数 \(c\)，使得对于每个 \(i \in I\)，最多有 \(c\) 个不同的派生语言 \(L_i[x]\)，其中 \(|x| \ge |i|\)。现在假设 \(i \in I\) 是由形式 \(ux_0 a_1 x_1 \dots a_n x_n\) 的模式生成的语言的索引，其中 \(u \in \Sigma^*\)，\(a_1, \dots, a_n \in \Sigma\)，\(x_0\) 是一个变量，而 \(x_1, \dots, x_n\) 要么是变量，要么是空字符串。此外，令 \(b \in \Sigma - \{a_1, \dots, a_n\}\)。现在选择 \(k\) 大于 \(i\) 的长度。那么存在 \(n\) 个不同的派生语言 \(L_i[ub^k a_1 \dots a_m]\)，对应于最短单词 \(a_{m+1} \dots a_n\)，其中 \(m \in \{1, 2, \dots, n\}\)。因此，由于 \(|ub^k| \ge |i|\)，不等式 \(n \le c\) 成立，因此模式在变量 \(x_0\) 出现后最多有 \(c\) 个常数。

通过使用基本相同的证明，可以得到非擦除模式语言的此结果的对应版本。由于此处变量的长度至少为 1，模式 \(x\) 和 \(yz\) 不生成相同的语言；因此还需要限制变量的数量。

### 4.5 推论
设 \(\mathcal{L}\) 为非擦除模式语言的一个类，每个语言均由正规模式生成。类 \(\mathcal{L}\) 包含于某个自动族中，当且仅当存在常数 \(c\)，使得 \(\mathcal{L}\) 中的每个语言都可以由一个模式生成，该模式在第一个变量块之后最多有 \(c\) 个变量和常数。也就是说，如果模式在某个变量 \(x\) 之后包含一个常数，那么在上述 \(x\) 之后最多有 \(c\) 个变量和常数。

此结果的直接应用如下：由模式 \(\{x, 0x, 00x, 000x, 0000x, 00000x, \dots\}\) 生成的语言族是自动的，而由模式 \(\{x0, x0x_1, x0x_1x_2, x0x_1x_2x_3, \dots\}\) 生成的语言族，在 \(|\Sigma| \ge 2\) 的情况下，不是自动的。

请注意，每个正规模式都生成正规语言 [27]。Reidenbach [23] 讨论了逆方向，并表明某些非擦除模式生成正规语言，尽管模式本身不是正规的；他还指出，在非擦除情况下，一种语言要么仅由正规模式生成，要么仅由非正规模式生成。Jain、Ong 和 Stephan [13] 表明，对于擦除模式语言和字母表大小不超过 3 的情况，逆方向也失效。

### 4.6 注释
Reidenbach [23] 提供了非擦除模式语言的示例，这些语言是正规的，但不是由正规模式生成的。一个示例由模式 \(yxzx\) 给出，它生成正规语言
\(\cup_{a,b,c \in \Sigma} ab\Sigma^* ac\Sigma^*\)，且对于大小为 2 或更大的字母表，不能由正规模式生成。

Jain、Ong 和 Stephan [13] 考虑了擦除模式语言的相应问题。如果 \(\Sigma\) 至少有四个符号，那么每个正规的擦除模式语言都由一个没有变量重复的模式生成。然而，对于大小为 1、2 和 3 的字母表，也存在正规集的擦除模式语言，但需要变量重复才能生成。对于 \(\Sigma = \{0, 1\}\)，模式 \(x_1 1 x_2 1 x_2 x_2 x_4 x_2 x_5 1 x_6 x_7 x_7\) 生成语言 \((0 + 1)^* \cdot 1 \cdot (0 + 1)^* \cdot 1 \cdot (0 + 1)^* \cdot 1 \cdot 0 \cdot (00)^* \cdot 1\)，该语言不由任何正规模式生成。

### 5. 自动族在学习理论中的应用

自动族是索引族 [1, 19] 的特例，索引族是归纳推理中广泛研究的主题。这里，索引族 \(\{L_i : i \in I\}\) 是一致递归的，也就是说，域 \(D\)、可接受索引集合 \(I\) 以及映射 \(i, x \mapsto L_i(x)\) 均可由图灵机识别。因此，自动族只是将图灵机替换为可能具有多个输入的有限自动机时所获得的限制。Gold [7] 形式化了学习的概念，并引入了以下的 *解释性学习* 概念：一个族 \(\{L_i : i \in I\}\) 是解释性可学习的，当且仅当存在一个递归学习者，它从文本 \(T\) 中读取关于要学习的语言 \(R\) 的越来越多的数据，并输出一系列索引 \(e_0, e_1, e_2 \dots\)，该序列在句法上收敛到某个索引 \(i \in I\)，使得 \(R = L_i\)。这里，文本是包含要学习集合的每个成员但不包含任何非成员的无限单词序列；文本中的单词可以以任意和对抗的顺序出现，并允许重复。有兴趣的读者可以在归纳推理的标准教科书 [14, 22] 中找到更多关于学习理论的背景信息。Angluin [1] 给出了索引族可学习性的一个准则，该准则——在自动族的情况下——可以简化为以下准则 [11]。

### 5.1 定理
自动族 \(\mathcal{L} = \{L_i : i \in I\}\) 是解释性可学习的，当且仅当存在常数 \(c\)，使得对于所有 \(i, j \in I\)，只要 \(\{x \in L_i : |x| \le d_c(L_i) + c\} \subseteq L_j \subseteq L_i\)，就有 \(L_i = L_j\)。

换句话说，可以构建一个学习者，在学习 \(R\) 时，总是猜测最小的 \(i\)，使得 \(L_i\) 中所有短于 \(|i| + c\) 的数据都已被观察到，但没有 \(L_i\) 之外的数据。

基于这一观察，Jain、Luo 和 Stephan [11] 提出了自动学习者的概念，其能力弱于递归学习者。

自动学习者有一个长期内存，用于存储关于观察到的数据的所有相关信息；这个长期内存是一个字符串，就像任何输入单词一样，尽管它可能在更大的字母表上。然后，学习者由一个更新函数给出
F: (旧长期内存, 当前数据项) \(\mapsto\) (新长期内存, 新假设)。

从其长期内存的初始值开始，学习者在每一轮中读取一个当前数据，并根据 \(F\) 更新其内存和假设。更新函数 \(F\) 必须是自动的。Jain、Luo 和 Stephan [11] 表明，并非每个可学习的自动类都可以由自动学习者学习。确实，即使是像 \(L_i = \Sigma^* - \{i\}\) 给出的相当简单的类（其中 \(D = I = \Sigma^*\)）也只有在字母表只包含一个符号时才是可学习的；在至少有两个符号的字母表的情况下，这个类不再能由自动学习者学习，因为自动学习者无法记住关于观察到的数据的足够信息。考虑的特殊情况包括：长期内存不能比迄今观察到的最长数据更长的情况；长期内存是最后猜测的假设（迭代学习）；以及长期内存由先前观察到的最多 \(c\) 个数据项组成（有界示例内存）；自动学习者学习的能力在很大程度上取决于所施加的此类限制的性质。Ong [21] 研究了模式语言自动族及相关类的可学习性。

Jain、Martin 和 Stephan [12] 考虑了鲁棒学习 [6, 15, 29] 的设置，并询问自动族 \(\mathcal{L}\) 的每个翻译是否可学习，其中翻译由一阶可定义算子给出，该算子保持所有语言之间的包含关系以及类中语言之间的非包含关系。一个示例是 \(\Phi(L) = \{x : \exists y \in L [y \neq x]\}\)，而底层类 \(\mathcal{C}\) 包含 \(\emptyset\)、每个单例 \(\{x\}\) 和全集 \(D\)。很容易看出 \(\mathcal{L}\) 是可学习的。然而，给定的 \(\mathcal{L}\) 的翻译不可学习，因为学习者在看到有限多个数据项后必须收敛到 \(\Phi(D)\)，然后输入语言可能是 \(\Phi(\{y\}) = D - \{y\}\)，其中 \(y\) 是输入中尚未观察到的某个元素。对于以下类型的问题给出了一般性表征：“在给定准则下，哪些类的所有翻译都是可学习的？”除了归纳推理的标准准则外，该文档还研究了查询学习。在这里，学习者可以在给定的查询语言中向教师提问；例如，学习者可以询问语言是否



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





本文的动机在于尝试在逆向数学的意义上将 \(\text{RT}^2_2\) 与 \(\text{SRT}^2_2\) 分离。通常，人们试图通过构造一个度理想 \(\mathbf{I}\) 来实现这种分离，使得每个在 \(\mathbf{I}\) 中具有度的 \([\mathbb{N}]^2\) 的稳定 2-着色在 \(\mathbf{I}\) 中都有齐次集，但存在一个（非稳定的）\([\mathbb{N}]^2\) 的 2-着色，其度在 \(\mathbf{I}\) 中，却没有在 \(\mathbf{I}\) 中的齐次集。通常，\(\mathbf{I}\) 定义在对相对化封闭的度集合中，例如 low\(_n\) 度。（注意，虽然 low\(_n\) 度向下封闭且对相对化封闭，但它们不封闭于 join，因此不构成理想。）例如，从 \(\text{WKL}_0\) 的分离通常利用这样一个事实来获得：存在一个包含在 low 度中的理想 \(\mathbf{I}\)，使得其二阶部分为 \(\{X \mid \text{deg}(X) \in \mathbf{I}\}\) 的 \(\omega\)-模型是 \(\text{WKL}_0\) 的模型。这样的理想足以表明 \(\text{WKL}_0\) 不能证明 \(\text{RT}^2_2\) 或 \(\text{SRT}^2_2\) 中的任意一个。（根据 Hirst 的结果，这种分离也可以通过考虑非-\(\omega\)-模型中的归纳层次来获得。）

尚不清楚 low 度或 low2 度中的此类理想是否可以用于分离 \(\text{SRT}^2_2\) 和 \(\text{RT}^2_2\)。关于 low2 度，Cholak, Jockusch 和 Slaman [3] 证明了每个可计算的 \(\text{RT}^2_2\) 实例（因此也包括每个可计算的 \(\text{SRT}^2_2\) 实例）都有一个 low2 解。关于 low 度，虽然每个可计算的 \(\text{SRT}^2_2\) 实例都必须有一个 \(\Delta^0_2\) 解（与可计算的 \(\text{RT}^2_2\) 实例不同），Downey, Hirschfeldt, Lempp 和 Solomon [6] 构造了一个没有 low 解的可计算的 \(\text{SRT}^2_2\) 实例。（Downey 和 Hirschfeldt 最近宣布，他们可以通过将 low 替换为 low2 来改进该结果。）

本文旨在开始寻找一种度的小性质，该性质可以与 low2-ness 结合以构建分离理想。关于 *小性质*，我们指的是一种 *对逆向数学低* 的性质：如果没有度 \(\ge \mathbf{0}'\) 具有该性质，则该度属于此类型。我们考虑的度的性质是 *c-能力*：如果 \(\mathbf{b} \neq \mathbf{0}\) 且存在一个非零 c.e. 度 **a** 和一个 CEA 度 **d**，使得 \(\mathbf{b} \le \mathbf{d}\) 且 **a** 和 **d** 构成最小对，即唯一同时低于 **a** 和 **d** 的度是 **0**，则称度 **b** 为 *c-能力的*。（关于 REA 集合和度的定义，参见 [8]，它们已被重命名为 CEA。）我们将表明，如果要求分离度也是 2-CEA，则 c-能力不能用于实现这种分离。

在逆向数学的背景下考虑 lowness 性质时，我们指的是度 \(\mathbf{0}'\) 不具有的性质。如果 \(\mathbf{0}'\) 不在通过有限次相对化生成的集合中，那将更加理想。对于每个 \(n\)，low\(_n\) 度是具有此类性质的度集合的示例。在寻找其他可能考虑的性质时，我们通过类比被引导去考察 c-cappable 度。Ambos-Spies, Jockusch, Shore 和 Soare [1] 表明，c-cappable c.e. 度（即 cappable c.e. 度）在 c.e. 度中形成一个真理想，因此在刚才提到的意义上是 low 的。由于 CEA 度是在算术度中找到的最接近 c.e. 度位于 0' 下方的方式的类比，我们希望该类比可以扩展，表明 c-cappable 度在算术度中形成一个不包含 0' 的理想。（注意，0' 不是 c-cappable 的。）此外，我们希望在 c-cappability 的有限次相对化下，同样的情况也成立。后者希望被 Ambos-Spies, Lempp 和 Lerman [2] 的结果反驳，该结果指出，一个有限格可以嵌入到 c.e. 度中并保持最小元 0 和最大元 1，当且仅当它可以分为两部分：第一部分向下封闭，包含格中 cappable 元素生成的理想，并有一个与格的最大元不同的最大元 a；第二部分向上封闭并包含一个最小元 b。图 1 展示了具有此属性的一个有限格，其中 \( a \lor b = 1 \)，并表明 0' 位于相对于某个 c-cappable 度的 c-cappable 元素生成的理想中。

![](img/0e6b25c8c4acc56dcba39ab52af8f5e2_123_0.png)

Fig. 1. 格示例

我们还注意到，Ding 和 Qian [4] 表明存在一个非零 c.e. 度 a 和一个非零 d.c.e. 度 b，它们的交会为 0，连接为 0'。由于 Lachlan 已表明每个 d-c.e. 度都是 2-CEA，因此可知由 c-cappable 度生成的理想包含 0'。

c-cappability 对相对化的封闭失败以及 0' 位于由 c-cappable 度生成的理想这一事实，仍然并不排除构建一个不包含 0' 的 c-cappable 度理想的可能性；例如，这样的理想存在于 low\(_2\) 度中。因此，询问每个可计算的稳定双着色是否具有 c-cappable 度的齐次集仍然有意义。我们的定理 10 表明，不幸的是，如果还要求分离集的度可从 2-CEA 度计算得出，则情况并非如此。

我们的记号基本遵循 [9]。我们将计算的 *使用* 定义为计算中使用的神谕成员或非成员的最大数，并令 \(B \downarrow u\) 表示长度为 \(u+1\) 的字符串 \(\sigma \in \{0,1\}^{<\omega}\)，使得 \(\sigma \subset B\)。（对于字符串的包含被解释为扩展，集合与其特征函数相同。）

### 2. \(SRT^2_2\) 和 c-cappability

当我们着手进行本文所介绍的研究时，我们曾希望至少能证明每个双的稳定 2-着色都有一个 c-cappable 2-CEA 齐次集。本节的主定理表明情况并非如此。我们的证明依赖于 n-CEA 集合枚举的性质，特别是 \(n=2\) 的情况。我们的分析是对 c.e. 情况中所发生情况的推广，因此我们首先回顾它。

为了简化本节中的定义，假设所有枚举的集合都是无限的会很方便。因此，我们不枚举标准集合 \(W_e\)（可能相对于某个神谕），而是枚举集合 \(W_e \oplus N\)。我们通过规定对于所有 \(s\)，\(2s+1\) 在阶段 \(s+1\) 进入 \(W_e \oplus N\)（在相对于神谕进行枚举的情况下没有神谕信息）来修改 \(W_e\) 的通常枚举过程。因此，我们获得了这样的性质：在每个阶段，至少有一个数字（可能更多）被枚举，而无需担心有限集合的非一致性问题。由于我们只关心度的性质，这种约定是允许的。我们还保留了标准性质，即在阶段 0 不枚举任何数字。

在整个本节中，我们使用 \(\subseteq\) 表示集合之间的子集关系，使用 \(\subset\) 表示字符串之间的初始片段关系。在适当时，我们将集合视为由其特征函数给出的无限字符串。以下定义中的下标 1 表示我们正在处理 1-CEA（即 c.e.）集合。下标在此点不起作用，但以后在我们扩展到 n-CEA 层次结构时将变得相关。

**定义 1.** 修正一个 c.e. 集合 \(B_1\) 及其枚举 \(\{B_i^s : s \in \mathbb{N}\}\)，遵循上述约定。（以下定义依赖于此枚举，但在记号中我们抑制了这种依赖，将枚举视为固定。）如果 \(t=0\) 或 \(\min\{B_1^t - B_1^{t-1}\} < \min\{B_1 - B_1^t\}\)，则阶段 \(t\) 是 \(B_1\) 的一个 1-非缺陷阶段。类似地，对于阶段 \(s\)，如果 \(t=0\) 或 \(\min\{B_1^t - B_1^{t-1}\} < \min\{B_1^s - B_1^t\}\)，则我们说 \(t < s\) 是 \(B_1\) 的一个 \(\langle 1, s \rangle\)-非缺陷阶段。

我们使用非缺陷阶段来修改对 \(B_1\) 的近似，如下所示。

**定义 2.** 对 \(B_1\) 的 1-非缺陷近似 \(\{\beta_1^s : s \in \mathbb{N}\}\) 定义如下。对于 \(s=0\)，设 \(\beta_1^0 = \emptyset\)。对于 \(s>0\)，令 \(\beta_1^s\) 满足 \(\beta_1^s \subseteq B_1^s\) 且长度为 \(\min\{\beta_1^s - B_1^{s-1}\}\)。\(\beta_1^s\) 被称为阶段 \(s\) 上 \(B_1\) 的 1-非缺陷神谕。如果 \(\beta_1^t \le B_1\)，则我们说 \(t\) 是 1-correct 的；如果 \(t < s\) 且 \(\beta_1^t \le \beta_1^s\)，则我们说 \(t\) 是 \(\langle 1, s \rangle\)-correct 的。

请注意，非缺陷近似确实是一个 \(\Delta_2^0\) 近似，因为当 \(\beta_1^t\) 的长度缩小时，近似会暂时移除属于 \(B_1\) 的数字。对于任何具有上述近似的 c.e. 集合 \(B_1\)，以下事实都是这些定义的直接结果。

**引理 1.** 如果 \(0 = s_0 < s_1 < \cdots\) 是 \(B_1\) 的 1-非缺陷阶段，则 \(\beta_1^{s_0} \supseteq \beta_1^{s_1} \supseteq \cdots\)。此外，对于任何固定的 \(s\)，如果 \(0 = s_0 < s_1 < \cdots < s_k\) 是 \(B_1\) 的 \(\langle 1, s \rangle\)-非缺陷阶段，则 \(s_k < s\) 且 \(\beta_1^{s_0} \supseteq \beta_1^{s_1} \supseteq \cdots \supseteq \beta_1^{s_k} \supseteq \beta_1^s\)。

**引理 2.** 阶段 \(t\) 是 \(B_1\) 的 1-非缺陷阶段，当且仅当 \(t\) 是 1-correct。对于 \(t < s\)，\(t\) 是 \(B_1\) 的 \(\langle 1, s \rangle\)-非缺陷阶段，当且仅当 \(t\) 是 \(\langle 1, s \rangle\)-correct。

**引理 3.** 对于任何 \(t < s\)，如果 \(t\) 不是 \(\langle 1, s \rangle\)-correct，那么对于任何 \(r \ge s\)，\(t\) 都不是 \(\langle 1, r \rangle\)-correct，且 \(t\) 不是 1-correct。

我们将此概念推广到 2-CEA 集合，然后扩展到 CEA 层次结构。我们将 2-CEA 情况单独分离出来，因为它提供了整体图景，并且我们将需要层次结构 2-CEA 层级的一个特殊性质来证明本节的主定理。

考虑一个相对于 c.e. 集合 \(B_1\) 是 c.e. 的集合 \(B_2\)。按惯例，我们假设 \(B_2\) 具有 \(B_2 = W_e^{B_1} \oplus \mathbb{N}\) 的形式（对于某个 \(e\)），并且从 \(B_1\) 枚举 \(B_2\) 具有这样的性质：\(2s+1\) 在阶段 \(s+1\) 被枚举到 \(B_2\) 中，且不使用任何神谕信息。我们通过 \(B_2^0 = \emptyset\) 以及对于 \(s > 0\)，\(B_2^s\) 是数字的集合来修正 \(B_2\) 的一个可计算近似



使用 1-非缺陷神谕 \(\beta_1^s\) 枚举。注意，该近似具有以下性质：对于所有 \(s\)，\(B_2^{s+1} - B_2^s \neq \emptyset\)。

### 定义 3. 设 \(B_2\) 相对于 c.e. 集 \(B_1\) 是 c.e. 的，并具有上述可计算近似 \(B_2^s\)。设 \(0 = s_0 < s_1 < \cdots\) 为 \(B_1\) 的 1-非缺陷阶段序列，若 \(t=0\) 或存在某个 \(i>0\) 使得 \(t=s_i\) 且 \(\min\{B_2^{s_i} - B_2^{s_i-1}\} < \min\{B_2 - B_2^{s_i}\}\)，则称 \(t\) 为 \(B_2\) 的 2-非缺陷阶段。对于 \(t<s\)，设 \(0=s_0 < s_1 < \cdots s_k\) 为 \((1,s)\)-非缺陷阶段，并注意 \(s_k < s\)，若 \(t=0\) 或存在某个 \(0<i \le k\) 使得 \(t=s_i\) 且 \(\min\{B_2^{s_i} - B_2^{s_i-1}\} < \min\{B_2^s - B_2^{s_i}\}\)，则称 \(t\) 为 \(B_2\) 的 \((2,s)\)-非缺陷阶段。

根据引理 1，若 \(s_0 < s_1 < \cdots\) 为 \(B_1\) 的 1-非缺陷阶段，则 \(B_2^{s_0} \subseteq B_2^{s_1} \subseteq \cdots\)。此外，若 \(s\) 固定且 \(s_0 < s_1 < \cdots < s_k\) 为 \(B_1\) 的 \((1,s)\)-非缺陷阶段，则 \(B_2^{s_0} \subseteq B_2^{s_1} \subseteq \cdots \subseteq B_2^{s_k}\)。我们现在可以定义 \(B_2\) 的 2-非缺陷近似。

### 定义 4. 设 \(B_2\) 相对于 c.e. 集 \(B_1\) 是 c.e. 的，并具有上述近似。\(B_2\) 的 2-非缺陷近似 \(\{\beta_2^s \mid s \in \mathbb{N}\}\) 定义如下。当 \(s=0\) 时，\(\beta_2^0 = \emptyset\)。当 \(s>0\) 时，令 \(t_2^s < s\) 表示最大的 \((2,s)\)-非缺陷阶段。（根据上述说明，\(B_2^{t_2^s} \subseteq B_2^s\)。）令 \(\beta_2^s \subseteq B_2^s\)，其长度为 \(\min\{B_2^s - B_2^{t_2^s}\}\)。

由于我们的真正目标是处理 2-CEA 集，设 \(B_1\) 为 c.e. 集，并设 \(B_2\) 相对于 \(B_1\) 是 c.e. 的，采用上述固定近似和术语。考虑 2-CEA 集 \(B = B_1 \oplus B_2\)。稍微滥用术语，我们定义 \(B\) 的 2-非缺陷近似为 \(\{\beta^s \mid s \in \mathbb{N}\}\)，其中 \(\beta^0 = \emptyset\)，且当 \(s>0\) 时 \(\beta^s = \beta_1^t \oplus \beta_2^s\)。（由于 \(\beta_1^t\) 和 \(\beta_2^s\) 不一定具有相同长度，我们引入形式符号 \(\lambda\)，意图是 \(\beta_2^s(k) = \lambda\) 表示 \(\beta_2^s\) 对 \(k\) 是否在近似集中不做任何承诺。我们使用 \(\lambda\) 符号扩展较短的字符串，使它们长度相同。在比较可能包含 \(\lambda\) 的字符串 \(\alpha\) 和 \(\delta\) 时，若对所有 \(k < |\alpha|\)，当 \(\alpha(k) \neq \lambda\) 时有 \(k < |\delta|\) 且 \(\alpha(k) = \delta(k)\)，则写作 \(\alpha \preceq \delta\)。）

### 定义 5. 设 \(B = B_1 \oplus B_2\) 如上。若 \(t\) 是 \(B_2\) 的 2-非缺陷阶段（因此也是 \(B_1\) 的 1-非缺陷阶段），则称 \(t\) 为 \(B\) 的 2-非缺陷阶段。对于固定的 \(s\)，若 \(t < s\) 是 \(B_2\) 的 \((2,s)\)-非缺陷阶段（因此也是 \(B_1\) 的 \((1,s)\)-非缺陷阶段），则称 \(t < s\) 为 \(B\) 的 \((2,s)\)-非缺陷阶段。若 \(\beta^t \preceq B\)，则称 \(t\) 是 2-正确的。对于任何固定的 \(s\)，若 \(\beta^t \preceq \beta^s\)，则称 \(t < s\) 是 \((2,s)\)-正确的。

从这些定义出发，很容易验证上述 2-CEA 集 \(B = B_1 \oplus B_2\) 对引理 1 和 2 的类似结果。

### 引理 4. 若 \(0 = s_0 < s_1 < \cdots\) 为 \(B_1 \oplus B_2\) 的 2-非缺陷阶段，则 \(\beta^{s_0} \supseteq \beta^{s_1} \supseteq \cdots\)。此外，对于任何固定的 \(s\)，若 \(0 = s_0 < s_1 < \cdots s_k\) 为 \(B_1 \oplus B_2\) 的 \((2,s)\)-非缺陷阶段，则 \(s_k < s\) 且 \(\beta^{s_0} \supseteq \beta^{s_1} \supseteq \cdots \supseteq \beta^{s_k} \supseteq \beta^s\)。

### 引理 5. 阶段 \(t\) 是 \(B_1 \oplus B_2\) 的 2-非缺陷阶段，当且仅当 \(t\) 是 2-正确的。对于 \(t < s\)，\(t\) 是 \(B_1 \oplus B_2\) 的 \((2,s)\)-非缺陷阶段，当且仅当 \(t\) 是 \((2,s)\)-正确的。

引理 3 的类似结果在 2-CEA 集 \(B_1 \oplus B_2\) 的情况下不成立。很容易验证，若 \(s\) 是 2-正确的，则存在无穷多个阶段 \(t > s\)，使得 \(s\) 在 \(t\) 处是 \((2,t)\)-正确的，但一般来说，若 \(s\) 是 2-正确的，则 \(s\) 在所有阶段 \(t > s\) 处都是 \((2,t)\)-正确的这一命题并不成立。然而，我们可以获得一些对证明至关重要的额外正确性信息。

### 引理 6. 若 \(r\) 不是 2-正确的，则只有有限多个阶段 \(s > r\) 使得 \(r\) 是 \((2,s)\)-正确的。

### 证明. 若 \(r\) 因 \(\beta_1^r \not\subseteq B_1\) 而不是 2-正确的，则结论立即成立。假设 \(\beta_1^r \subseteq B_1\)，因此 \(B_2^r \subseteq B_2\)。必有 \(\beta_2^r \not\subseteq B_2\)，故存在数 \(n < |\beta_2^r|\) 使得 \(n \in B_2\) 且 \(\beta_2^r(n) = 0\)。固定最小的这样的 \(n\)，并固定一个阶段 \(t > r\)，使得 \(\beta_1^t \subseteq B_1\) 且 \(\beta^t\) 包含将 \(n\) 枚举进 \(B_2\) 的使用量。对所有 \(s \ge t\)，\(\beta^s \not\supseteq \beta^t\)，故结论成立。

### 引理 7. 设 \(r' < r < s\).

- (1) 若 \(r'\) 是 \((2,r)\)-正确的且 \(r\) 是 \((2,s)\)-正确的，则 \(r'\) 是 \((2,s)\)-正确的。
- (2) 若 \(r\) 是 \((2,s)\)-正确的且 \(r'\) 不是 \((2,s)\)-正确的，则 \(r'\) 不是 \((2,r)\)-正确的。

### 证明. 要证明第一个陈述，注意根据假设，\(\beta^{r'} \subseteq \beta^r\) 且 \(\beta^r \subseteq \beta^s\)。因此，\(\beta^{r'} \subseteq \beta^s\)，如所要求。第二个陈述立即从第一个陈述得出。

### 引理 8. 设 \(r' < r < s\)。若 \(r'\) 是 \((2,s)\)-正确的但不是 \((2,r)\)-正确的，则对于任何 \(t \ge s\)，\(r\) 都不是 \((2,t)\)-正确的（因此也不是 2-正确的）。

### 证明. 首先考虑 B1 层面的情况。由于 \(r'\) 是 \((2,s)\)-正确的，因此也是 \((1,s)\)-正确的，故 \(\beta_1^{r'} \subseteq \beta_1^s\)。根据引理 3，\(\beta_1^r \subseteq \beta_1^s\)。因此，为了使 \(\beta^{r'} \not\supseteq \beta^r\)，必须有 \(\beta_2^{r'} \not\supseteq \beta_2^r\)。

由于 \(\beta_1^{r'} \preceq \beta_1^r\)，可得 \(B_2^{r'} \subseteq B_2^r\)。因此，为了使 \(B_2^{r'} \npreceq \beta_2^r\)，必须有一个数 \(n < |\beta_2^r|\) 在带有神谕 \(\beta_1^r\) 的情况下进入 \(B_2^r\)。然而，由于 \(\beta_2^{r'} \preceq \beta_2^r\)，为了使 \(n\) 在阶段 \(r\) 和 \(s\) 之间对 \(B_2\) 的近似产生影响，必须有 \(n \notin B_2^r\)，且一个小于 \(|\beta_1^r|\) 的数必须在阶段 \(r\) 和 \(s\) 之间进入 \(B_1\)。因此，\(\beta_1^t \npreceq \beta_1^s\)，根据引理 3，对于任何 \(t \ge s\)，\(\beta^r\) 甚至都不是 \((1,t)\)-正确的。

使用非缺陷神谕的这种近似方法可以通过归纳法延续到 \(n\)-CEA 层次结构中。给定 \(n\)-CEA 集 \(B = B_1 \oplus \cdots \oplus B_n\) 的非缺陷近似 \(\{\beta^s \mid s \in \mathbb{N}\}\) 以及一个相对于 \(B\) 是 c.e. 的集 \(B_{n+1}\)（按惯例形式为 \(W_n^B \oplus \mathbb{N}\)），我们固定 \(B_{n+1}\) 的一个枚举，使得 \(B_{n+1}^s\) 由使用神谕 \(\beta^s\) 枚举的元素组成（并按惯例规定 \(2s+1\) 在阶段 \(s+1\) 无神谕信息地进入 \(B_{n+1}\)）。我们通过如上稀疏化 \(n\)-非缺陷阶段来定义 \(n+1\)-非缺陷阶段，并通过如上稀疏化 \((n,s)\)-非缺陷阶段来定义 \((n+1,s)\)-非缺陷阶段。\(n+1\)-非缺陷近似 \(\{\beta_{n+1}^s \mid s \in \mathbb{N}\}\)（当 \(s>0\) 时）定义如下：令 \(r_{n+1}^s\) 为最大的 \((n+1,s)\)-非缺陷阶段，并设定 \(\beta_{n+1}^s \le B_{n+1}^{r_{n+1}^s}\)，其长度为 \(\min\{B_{n+1}^{r_{n+1}^s} - B_{n+1}^{r_{n+1}^s}\} + 1\)。引理 4 和 5 的类似结果通过归纳对所有 \(n\) 成立，但引理 6 和 8 的类似结果在 \(n \ge 3\) 时不成立。

我们还注意到以下内容。

### 注释 9. 很容易证明且众所周知，对于给定程度中可计算的稳定双着色，寻找其无限齐次集等价于在该程度中寻找给定 \(\Delta_2^0\) 集或其补集的无限子集。

### 定理 10. 存在一个可计算的稳定双着色，其不存在可从 c-可压缩 2-CEA 集计算得到的齐次集。

### 证明. 根据注释 9，只需证明存在一个 \(\Delta_2^0\) 集 \(D\)，使得 \(D\) 及其补集 \(\overline{D}\) 都没有可从 c-可压缩 2-CEA 度计算得到的子集。设 \(\{\varphi_e : e \in \mathbb{N}\}\) 为所有可计算部分函数的有效枚举。只需对所有 c.e. 集 \(A\)、2-CEA 集 \(B = B_1 \oplus B_2\) 及可计算部分泛函 \(\Gamma\)（A 和 B 分别带有固定枚举 \(\{A^s : s \in \mathbb{N}\}\) 和 \(\{\beta_i^t : i \in \{1, 2\} \& s \in \mathbb{N}\}\)）满足以下要求：

\(R_{A,B,\Gamma,D} : (\lvert \Gamma(B) \rvert = \infty \ \& \ \Gamma(B) \subset D \ \& \ A \text{ 非可计算}) \Rightarrow \exists C (C \le_T A \ \& \ C \le_T B \ \& \forall e (C \neq \varphi_e));\)



$$R_{A,B,\Gamma,D} : (|\Gamma(B)| = \infty \ \& \ \Gamma(B) \subset \overline{D} \ \& \ A \text{ non-computable}) \Rightarrow \exists C(C \le_T A \ \& \ C \le_T B \ \& \ \forall e(C \neq \varphi_e)).$$

令 $C_{A,B,\Gamma,D}$ 和 $C_{A,B,\Gamma,\overline{D}}$ 为构造以满足这些要求的集合。我们将每个要求细分为无穷多个子要求，每个 $e$ 对应一个：

$$R_{A,B,\Gamma,D,e} : (|\Gamma(B)| = \infty \ \& \ \Gamma(B) \subset D \ \& \ A \text{ non-computable}) \Rightarrow (C_{A,B,\Gamma,D} \le_T A \ \& \ C_{A,B,\Gamma,D} \le_T B \ \& \ C_{A,B,\Gamma,D} \neq \varphi_e);$$

$$R_{A,B,\Gamma,\overline{D},e} : ((|\Gamma(B)| = \infty \ \& \ \Gamma(B) \subset \overline{D} \ \& \ A \text{ non-computable}) \Rightarrow (C_{A,B,\Gamma,\overline{D}} \le_T A \ \& \ C_{A,B,\Gamma,\overline{D}} \le_T B \ \& \ C_{A,B,\Gamma,\overline{D}} \neq \varphi_e).$$

我们对所有子要求固定一个有效序 $\{R_i : i \in \mathbb{N}\}$，并将这些称为要求。如果 $i < j$，则称 $R_i$ 的优先级高于 $R_j$。我们还对 $\mathbb{N}$ 固定一个可计算分区 $\{S_i : i \in \mathbb{N}\}$，其中每个 $S_i$ 都是无限的。

要求将处于两种状态之一：*等待状态* 或 *对角化状态*。在构造的每个阶段 $s$ 中，我们将有一个 $\{j : j \le s\}$ 的子集 $P_s^i$，并且要求可能有指定的神谕和指定的破坏者。为满足要求而采取的行动将用 *配置* 和 *许可* 来定义。固定一个要求 $R_i = R_{A,B,\Gamma,D,e}$。（此后为该要求所做的一切适用于要求 $R_{A,B,\Gamma,\overline{D},e}$，并通过交换 $D$ 和 $\overline{D}$ 得到。）对于固定的 $i$，我们说 $t$ 在阶段 $s$ 时是 *i-配置的*，如果 $t < s$ 且 $|\Gamma^t(\beta^t) \cap [t, \infty)| \ge i+1$。我们说 $x \in S_i$ 在阶段 $s$ 时对 $i$ 是 *A-许可的*，如果 $\varphi_s^A(x) \downarrow = 0$ 且 $\min\{A^s - A^{t-1}\} \le x$。注意，如果 $t$ 在阶段 $r < s$ 时是 $i$-配置的，那么 $t$ 在阶段 $s$ 时也是 $i$-配置的。

满足 $R_i$ 的想法如下。在某个 $x \in S_i 第一次对 $i$ 是 $A$-许可的阶段，我们将 $x$ 放入 $C^{s+1} = C_{A,B,\Gamma,D}^{s+1}$ 中。如果不存在这样的 $s$，那么要么 $A$ 是可计算的，要么 $\{x \in S_i : \varphi_e(x) \downarrow = 0\}$ 是有限的；在后一种情况下，要么 $\varphi_e$ 不是全函数，要么我们会有一个 $x \in S_i$ 使得 $\varphi_e(x) \downarrow \neq 0 = C(x)$。所以假设这样的 $x$ 存在。通过标准的许可论证，$C \le_T A$。证明 $C \le_T B$ 的论证稍微复杂一些，并假设 $\Gamma(B)$ 是 $D$ 的无限子集。我们首先论证不存在 $t < s$ 使得 $\beta^t$ 正确且 $t$ 在阶段 $s$ 时是 $i$-配置的，否则我们稍后会将 $\beta^t$ 的指定破坏者放入 $\overline{D}$，从而迫使 $\Gamma(B) \not\subseteq D$。但如果 $\Gamma(B)$ 是 $D$ 的无限子集，那么必然存在一个阶段 $t$，使得 $\beta^t$ 正确且 $t$ 在阶段 $t$ 时是 $i$-配置的。根据前一句，我们必须有 $t \ge s$。但 $t$ 可以从 $B$ 可计算地找到，因此通过为 $R_i$ 采取行动而放入 $C$ 的 $S_i$ 中的任何数都必须在 $C'$ 中。这提供了从 $B$ 神谕计算 $C$ 的方法。

### 构造

在阶段 $s-1$ 为某个要求定义的每个参数，在阶段 $s$ 时都有相同的值，除非该参数在阶段 $s-1$ 期间被重新定义。

阶段 0：对于所有 $i$，$R_i$ 处于等待状态，$D_0 = \emptyset$，且 $P_i^0 = \emptyset$。

阶段 $s > 0$：我们对 $(i : i \le s)$ 进行子归纳。固定 $i$。我们遵循下面适用的第一个案例。

- 案例 1：$R_i$ 处于等待状态，且在阶段 $s$ 时某个 $x \in S_i$ 是 $A$-许可的。固定最小的这样的 $x$，并将 $x$ 放入 $C_{A,B,\Gamma,D}$ 中。如果 $s$ 是 $i$-配置的，则设置 $P_i^{s+1} = P_i^s \cup \{s\}$。$R_i$ 在所有阶段 $> s$ 时被置于对角化状态。

- 案例 2：$R_i$ 处于对角化状态，并在阶段 $s-1$ 时有某个 $y$ 作为其指定破坏者，并且存在一个 $j < i$ 在阶段 $s$ 时也有 $y$ 作为其指定破坏者。固定 $t$，使得 $\beta^t$ 是阶段 $s$ 时 $R_i$ 的指定神谕。固定最小的 $z \in T(\beta^t) \cap [i, \infty)$，使得 $z$ 在阶段 $s$ 时不是任何 $k < i$ 的指定破坏者；$z$ 成为阶段 $s$ 时 $R_i$ 的指定破坏者。（我们稍后将证明这样的 $z$ 存在。）我们规定 $z \in D_{t+1}$ 当且仅当 $y \in D_t$。$R_i$ 在阶段 $s$ 时保持对角化状态，并带有相同的指定神谕。如果遵循案例 3 的条件适用，我们现在遵循案例 3，否则完成子归纳的步骤 $i$。

- 案例 3：$R_i$ 在阶段 $s-1$ 时处于对角化状态，并且存在一个 $r \in P_i$ 使得 $\beta^r$ 是 $(2, s)$-正确的。对于最小的这样的 $r$，$\beta^r$ 成为 $R_i$ 的指定神谕，并且我们设置 $P_i^{s+1} = P_i^s \cap [0, r)$。固定最小的 $z \in T(\beta^r) \cap [i, \infty)$，使得 $z$ 在阶段 $s$ 时不是任何 $k < i$ 的指定破坏者。（我们稍后将证明这样的 $z$ 存在。）如果 $R_i$ 是形式为 $R_{A,B,\Gamma,D,e}$ 的要求，则将 $z$ 放入 $D_{t+1}$；如果 $R_i$ 是形式为 $R_{A,B,\Gamma,\overline{D},e}$ 的要求，则将 $z$ 放入 $\overline{D}_{t+1}$。$R_i$ 在阶段 $s$ 时保持对角化状态。

- 案例 4：否则。如果 $R_i$ 在阶段 $s-1$ 结束时处于等待状态，且 $s$ 是 $i$-配置的，则我们设置 $P_i^{s+1} = P_i^s \cup \{s\}$。在所有情况下，$R_i$ 保留其在阶段 $s-1$ 时的状态，其他内容不变。

这完成了构造。注意，每个要求在给定阶段最多有一个指定破坏者，并且如果 $t$ 是 $i$-配置的，那么 $|I^t(\beta^t) \cap [i, \infty)| \ge i + 1$。因此，构造在需要时总能找到一个新的指定破坏者。此外，只有 $j < i$ 的 $R_j$ 才能导致 $R_i$ 的配置的指定破坏者发生变化，并且任何这样的 $R_j$ 只能在有限多个阶段这样做。因此，$R_i$ 的每个配置都有一个最终指定破坏者。这些最终指定破坏者在某个 $x$ 对 $i$ 是 $A$-许可之前，不会从 $D$ 移动到 $\overline{D}$，如果这样的许可在阶段 $s$ 发生，那么这样的移动只能由 $t < s$ 引起，并且每个这样的 $t$ 都会导致一个指定破坏者移动，我们最多这样做一次。因此，$D$ 是 $\Delta_2^0$。

我们注意到，对于给定的要求 $R_i$，案例 1 最多被遵循一次，并且一旦在阶段 $s$ 被遵循，序列 $(P_i^t : t \ge s)$ 就是非递增的，因此有极限。因此，案例 3 对于 $R_i$ 只能被有限次遵循。案例 2 对于 $R_i$ 只在某些 $j < i$ 的 $R_j$ 遵循案例 3 时才被遵循。通过归纳可知，案例 4 将在除有限多个阶段外的所有阶段对 $R_i$ 被遵循。

我们现在证明对于所有 $i$，$R_i$ 都被满足，并且这种满足性对同一主要求 $R$ 的所有子要求是一致的。同样，我们只考虑 $R_i = R_{A,B,\Gamma,D,e}$ 的情况；对于 $R_i = R_{A,B,\Gamma,\overline{D},e}$ 的情况，通过交换 $D$ 和 $\overline{D}$ 得到对称的证明。固定 $i$。我们可以假设 $|I^t(\beta)| = \infty$、$\Gamma(\beta) \subseteq D$ 且 $A$ 不是可计算的，否则 $R_i$ 的满足性是显而易见的。在此假设下，我们证明 $C_{A,B,\Gamma,D} \le_T A, B$ 且对于所有 $m$，$C_{A,B,\Gamma,D} \neq \varphi_m$。

我们首先证明 $C = C_{A,B,\Gamma,D} \neq \varphi_e$；我们可以假设 $\varphi_e$ 是全函数，否则无需证明。我们还固定一个阶段 $s$，使得所有 $j < i$ 的 $R_j$ 在所有阶段 $t \ge s$ 时都遵循构造的案例 4。由此可知，对于这样的 $R_j$ 的每个配置 $\beta^t$，在阶段 $t \ge \max\{r_i, s\}$ 时有指定破坏者，当且仅当它在阶段 $\max\{r_i, s\}$ 时有一个，并且在阶段 $\max\{r_i, s\}$ 时的任何指定破坏者在所有后续阶段都保持为指定破坏者。由于 $|\Gamma(\beta)| = \infty$，根据引理 5，存在无限多个 2-正确的阶段 $t$，并且在这些阶段中除有限个外，都有 $|I^t(\beta^t) \cap [i, \infty)| \ge i + 1$。

首先假设 $R_i$ 在所有阶段都处于等待状态。由于如果 $i \neq j$ 则 $S_i \cap S_j = \emptyset$，我们看到 $S_i$ 中的任何数在任何阶段都不会被放入 $C$。因此，如果存在一个 $x \in S_i$ 使得 $\varphi_e(x) \neq 0$，那么我们会有一个 $x$ 使得 $\varphi_e(x) \neq 0 = C(x)$，所以 $\varphi_e \neq C$。否则，存在任意大的 $x \in S_i$ 使得 $\varphi_e(x) = 0$，由于 $A$ 不是可计算的，必然存在一个阶段 $t$，使得某个 $x$ 对 $i$ 是 $A$-许可的，因此我们会在阶段 $t$ 将 $R_i$ 置于对角化状态，这与我们的假设相矛盾。因此，这种情况不可能发生。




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




与某个神谕相关。我们考虑相对化命题演算（RPC），即带有指向给定神谕的查询符号的布尔公式系统。如果 \( F \) 是 RPC 的一个公式，使得 \( F \) 中查询符号的出现次数恰好为 \( r \)，其中 \( r \) 是正整数，则 \( F \) 称为 \( r \)-查询公式。此外，如果 \( F \) 是相对于给定神谕 \( X \) 的重言式，则 \( F \) 称为相对于 \( X \) 的 \( r \)-查询重言式。对于正整数 \( r \)，如果每个相对于 \( D \) 的 \( r \)-查询重言式都由 \( D \) 的有限部分 \( S \) 强制，且 \( S \) 的大小（其定义域的基数）是 \( F \) 长度的多项式，则神谕 \( D \) 称为 \( r \)-Dowd 神谕。在我们之前的论文 [1] 中，我们表明每个 Schnorr 随机神谕对于每个正整数 \( r \) 都是 \( r \)-Dowd，并且表明对于每个正整数 \( r \) 来说，是 \( r \)-Dowd 的性质通过某一类 \( p \)-时间有界真值表归约而保持。

本文旨在证明以下定理。

### 定理 5.1（主定理）
(1) 存在一个原始递归神谕 \( D \)，使得对于每个正整数 \( r \)，\( D \) 是 \( r \)-Dowd。 (2) 每个 Turing 度都包含一个神谕 \( D \)，使得对于每个正整数 \( r \)，\( D \) 是 \( r \)-Dowd。

主定理扩展了我们之前的以下结果。

### 命题 1.1. [2, Theorem 2, 3]
(1) 存在一个原始递归神谕 \( D \)，使得 \( D \) 是 1-Dowd。 (2) 每个 Turing 度都包含一个神谕 \( D \)，使得 \( D \) 是 1-Dowd。

最小强制条件的唯一性在命题 1.1 的证明中起着重要作用。更准确地说，以下结论成立。

### 命题 1.2. (Dowd, [3, Lemma 9])
如果某个 1-查询公式 \( F \) 是相对于某个神谕 \( X \) 的重言式，则存在一个强制条件 \( S_F \)，使得对于每个神谕 \( A \)，\( F \) 是相对于 \( A \) 的重言式的充要条件是“\( A \) 是 \( S_F \) 的扩展”。在 Dowd 的术语中，\( F \) 指定 \( S_F \)。

利用指定强制条件的唯一性进行计数论证，我们得到以下概率下界。假设 \( p \) 是一个固定多项式，\( n \) 是正整数，且 \( S \) 是定义域为 \( \{0, 1\}^n \) 的强制条件；更准确地说，该定义域是 \( \{0, 1\}^n \) 的某种编码。此外，假设 \( S \) 相对于 \( p \) 是 1-Dowd。在本节中，我们用短语“\( S \) 是阶段 \( n \) 的幸存者”来表示上述假设。现在，我们随机选择一个强制条件 \( S' \)，使得 \( S' \) 的定义域为 \( \{0, 1\}^{n+1} \)，且 \( S' \) 扩展 \( S \)，其中我们将每个 \( u \in \{0, 1\}^n \) 与 \( 0u \in \{0, 1\}^{n+1} \) 识别。然后，在某些假设下，\( S' \) 相对于 \( p \) 是 1-Dowd 的概率至少为 \( 1 - 1/2^{n+2} \)。（参见 [2,3]。）

因此，我们得到一个无限二叉树 \( T \)，使得高度为 \( n \) 的每个节点 \( S \) 都是阶段 \( n \) 的幸存者，且 \( S \) 的两个子节点是以下集合中按长度-字典序排列的第一个和第二个元素：\( \{S' : S' \text{ 是阶段 } n+1 \text{ 的幸存者且 } S' \text{ 是 } S \text{ 的扩展}\} \)。因此，每个 Turing 度都由此树的一条无限分支编码。特别是，与 Turing 度 0 对应的 \( T \) 的无限分支是一个原始递归 1-Dowd 神谕。命题 1.1 证明的详情请参阅 [2]。

总之，在 1-查询的情况下，基于命题 1.2 的计数论证可知，如果强制条件 \( S \) 是阶段 \( n \) 的幸存者，则 \( S \) 至少有两个（实际上，许多）“子节点”是阶段 \( n+1 \) 的幸存者。利用这一性质，我们得到一个节点为幸存者的二叉树，且该树的“最小”无限分支是一个原始递归 1-Dowd 神谕。

然而，在 \( r \ge 2 \) 的情况下，命题 1.2 的对应结果不成立。一个非正式的反例如下：设 \( n \) 为正整数，考虑一个 2-查询公式 \( F \)，它断言对于给定神谕 \( X \)，\( X \) 在字符串 000 处的值与其在 001 处的值不同。那么存在两个强制 \( F \) 的最小强制条件：一个在 000,001 处分别取值 0, 1，另一个在 000,001 处分别取值 1, 0：

由于我们没有命题 1.2 的对应结果，上述关于“幸存者”的论证不成立。我们只有命题 1.2 的一个较弱版本。假设 \( r \ge 2 \)。对于每个神谕 \( A \)，我们定义相对于 \( A \) 的 \( r \)-查询重言式的某个子集。我们称它们为相对于 \( A \) 的良好 \( r \)-查询重言式。然后我们得到命题 1.2 的修订版本：如果 \( F \) 是相对于某个神谕 \( X \) 的良好 \( r \)-查询重言式，且 \( T \) 是 \( X \) 的某个特殊类型的有限部分，则存在一个唯一的最小强制条件 \( S_T \)，使得 \( S_T \) 与 \( T \) 的并集强制 \( F \)。（参见 [4,5]。）

在第 3 节中，我们回顾良好 \( r \)-查询重言式的概念。

在本文中，我们研究一种性质“强意义下的幸存者”。我们表明，如果强制条件 \( S \) 是阶段 \( n \) 上的强意义下的幸存者，则 \( S \) 有一个扩展是阶段 \( n+1 \) 上的强意义下的幸存者。利用这一性质，我们表明对于每个整数 \( r \ge 2 \)，存在一个原始递归 \( r \)-Dowd 神谕（第 4 节）。通过类似的论证，我们证明了主定理（第 5 节）。

非正式地说，“S 是强意义下的幸存者”的概念定义如下。我们固定一个多项式 \( p \) 和一个数论函数 \( f \)，使得对于每个正整数 \( n \)，\( f(n) \) 远大于 \( n \)。假设 \( S \) 是定义域为（\( \{0, 1\}^n \) 的某个编码）的强制条件。陈述“S 是强意义下的幸存者”表示以下 (1) 和 (2) 成立。

- (1) \( S \) 相对于 \( p \) 是 \( r \)-Dowd。
- (2) 我们随机选择一个具有属性 (2a) 的强制条件 \( T \)。那么 \( T \) 具有属性 (2b) 的条件概率足够高。
  - 2a \( T \) 是定义域为 \( \{0, 1\}^n \) 的强制条件，且 \( T \) 扩展 \( S \)。
  - 2b 对于每个满足 \( n + 1 \le i \le f(n) \) 的 \( i \)，\( T \) 限制到 \( \{0, 1\}^i \)（其定义域）相对于 \( p \) 是 \( r \)-Dowd。

![](img/0e6b25c8c4acc56dcba39ab52af8f5e2_138_0.png)

主定理是对 [2] 中问题 4 的肯定性解答。

在本引言部分的结尾，我们提出一个开放问题。在 [1] 中，我们表明如果神谕 \( X \) 是 Schnorr 随机的，那么对于每个正整数 \( r \)，\( X \) 是 \( r \)-Dowd。下面的问题 1 询问上述情况是否对 Lutz 的资源有界随机性（代替 Schnorr 随机性）也成立。

> Question 1. Is there a primitive recursive function \( t(n) \) of the following property? “For every oracle \( X \), if \( X \) is \( t(n) \)-random in the sense of Lutz then for every positive integer \( r \), \( X \) is \( r \)-Dowd。”

已知在 Lutz 的意义下存在一个原始递归 \( t(n) \)-随机集合。[12, p.199] 因此，对问题 1 的肯定回答将是主定理的另一种证明。问题 1 是由 K. Ambos-Spies 在私人交流中提出的。关于 Lutz 的资源有界随机性，参见 [7,8]。

### 2. 符号

### 2.1. 字符串和集合

我们令 \( \{0, 1\}^* \) 表示所有有限二进制字符串的集合。对于每个自然数 \( n \)，我们令 \( \{0, 1\}^n \) 表示长度为 \( n \) 的所有二进制字符串的集合。我们用 \( \lambda \) 表示空字符串。对于每个自然数 \( n \)，我们令 \( z(n) \) 表示长度-字典序中第 \( (n+1) \) 个字符串。例如，\( z(0) = \lambda \)，\( z(1) = 0 \)，\( z(2) = 1 \)，\( z(3) = 00 \)，\( z(4) = 01 \)。对于每个字符串 \( u \)，我们用 \( |u| \) 表示其长度。对于集合 \( A \)，我们用 \( |A| \) 表示 \( A \) 的基数。我们相信对符号“|”的这种滥用不会让读者困惑。\( \{0, 1\}^* \) 的子集称为神谕。

对于函数 \( f \)，我们用 dom \( f \) 表示其定义域。对于 dom \( f \) 的子集 \( A \)，我们用 \( f \mid A \) 表示 \( f \) 限制到 \( A \)，即其定义域为 \( A \)，且对于每个 \( x \in A \)，\( (f \mid A)(x) = f(x) \)。当我们将此记法应用于 \( f \) 是神谕 \( X \) 的情况时，我们将 \( X \) 视为其特征函数。

假设 \( f \) 是一个函数，\( n \) 是自然数，且 \( \{z(k) : k < n\} \) 是 dom \( f \) 的子集。那么我们用 \( f \mid z(n) \) 表示 \( f \mid \{z(k) : k < n\} \)。

### 2.2. 概率

所有神谕的集合称为 *Cantor 空间*。我们将 Cantor 空间视为带有标准 Lebesgue 测度的概率空间。换句话说，对于神谕 \( X \) 和自然数 \( n \)，有 \( \text{Prob}[X(n) = 0] = \text{Prob}[X(n) = 1] = 1/2 \)，其中 Prob 表示概率。对于事件 \( E_1 \) 和 \( E_2 \)，我们用 \( \text{Prob}[E_1 \mid E_2] \) 表示在 \( E_2 \) 发生的情况下 \( E_1 \) 的条件概率。

### 2.3. Dowd 类型通用神谕

本小节是 [1] 中同名小节的摘要。如果一个函数的定义域是 \( \{0, 1\}^* \) 的有限子集且其值域是 \( \{0, 1\} \) 的子集，则该函数称为 *强制条件*。通过向通常的命题演算添加一组查询符号 \( \{\xi^1, \xi^2, \xi^3, \cdots\} \)，我们得到 *相对化命题演算* [3]。对于每个 \( n \)，符号 \( \mathcal{E}^n \) 是一个 \( n \) 元连接词。我们对 \( \mathcal{E}^n \) 的解释如下。对于神谕 \( A \) 和每个正整数 \( n \)，我们定义一个 \( n \) 元函数 \( A^n \)，使得对于每个 \( j < 2^n \)，

\( A^n(\text{the } (j+1)\text{st } n\text{-bit string}) = A(\text{the } (j+1)\text{st string}) \).





因此，例如，
A^3(000) = A(\lambda), A^3(010) = A(0), A^3(011) = A(00),
A^3(100) = A(01), A^3(101) = A(10), A^3(110) = A(11), A^3(111) = A(000).

那么，以下关系成立。

A^{n+1}(0, x_1, \cdots, x_n) = A^n(x_1, \cdots, x_n)

对于给定的神谕 A，我们将 \(\xi^n\) 解释为 A^n。

如果 S 是一个强制条件，且 F 是相对于每个 S 的扩展 X 的神谕的重言式，则我们说 S 强制 F。假设 r 是正整数。相对化命题演算的一个公式被称为 r-查询公式，如果它具有以下形式。

[[q_0^{(1)} \leftrightarrow \xi^n(q_1^{(1)}, \cdots, q_n^{(1)})] \wedge \cdots \wedge [q_0^{(r)} \leftrightarrow \xi^n(q_1^{(r)}, \cdots, q_n^{(r)})]] \Rightarrow H,

其中每个 q_j^{(i)} 都是命题变量，H 是无查询公式。H 可能包含每个 q_j^{(i)} 的出现，也可能包含其他命题变量的出现。

对于相对化公式 F，我们令 \(\ell(F)\) 表示 F 的长度，即命题变量、常数（0 和 1）、逻辑连接词、查询符号（\(\xi^n\)）、标点符号和括号的总出现次数。

如果存在一个多项式 p 具有以下性质，则神谕 D 被称为 r-Dowd 神谕：对于每个相对于 D 是重言式的 r-查询公式 F，存在一个强制条件 S，使得 S 是 D 的子函数，S 的定义域的基数最多为 p(\(\ell(F)\))，并且 S 强制 F。

有关 Dow 类型泛化性的更正式处理，请参见 [1-3,6]。

### 3. 先前结果回顾

在 3.1 小节中，我们引用了 [1, 第 3 节] 中的一些定义和结果。在 3.2 小节中，我们对先前结果进行了说明。

### 3.1. 我们先前论文的回顾

我们从定义“良好 r-查询公式”开始。

### 定义 3.1. [4,5]

- (1) 假设 n 是正整数，且每个 \(\alpha_1, \cdots, \alpha_n\) 要么是命题变量，要么是常数（0 或 1）。那么，公式

$\xi^n(\alpha_1, \cdots, \alpha_n)$

被称为查询。

- (2) 两个查询 $\xi^n(\alpha_1, \cdots, \alpha_n)$ 和 $\xi^n(\beta_1, \cdots, \beta_n)$ 如果存在 $i \in \{1, \cdots, n\}$ 使得 $\alpha_i$ 和 $\beta_i$ 均为常数且 $\alpha_i \neq \beta_i$，则称为 *不相交*。注意，如果它们不相交，则以下字符串集合不相交。$\{x_1 \cdots x_n \in \{0, 1\}^n : \forall i (\alpha_i \text{ is a constant} \to x_i = \alpha_i)\}$，和 $\{x_1 \cdots x_n \in \{0, 1\}^n : \forall i (\beta_i \text{ is a constant} \to x_i = \beta_i)\}$。

- (3) 假设 $r \ge 2$。相对化公式 $F$ 如果形式为 $[ (q_0^{(1)} \Leftrightarrow \xi^n(\cdots)) \wedge \cdots \wedge (q_0^{(r)} \Leftrightarrow \xi^n(\cdots)) ] \Rightarrow H$，其中每个 $q_0^{(1)}, \cdots, q_0^{(r)}$ 是命题变量，$H$ 是无查询公式，每个 $\xi^n(\cdots)$ 是查询，且查询两两不相交，则称为 *良好 r-查询公式*。

**示例 3.1.** 令 $F_1$ 为以下公式。$[ (q_0^{(1)} \Leftrightarrow \xi^3(0, 0, q_3^{(1)})) \wedge (q_0^{(2)} \Leftrightarrow \xi^3(0, 1, q_3^{(2)})) \wedge (q_0^{(3)} \Leftrightarrow \xi^3(1, 0, q_3^{(3)})) ] \Rightarrow [(q_0^{(1)} \vee q_0^{(2)}) \wedge q_0^{(3)}]$。此外，令 $F_2$ 为以下公式。$[ (q_0^{(1)} \Leftrightarrow \xi^3(0, 0, q_3^{(1)})) \wedge (q_0^{(2)} \Leftrightarrow \xi^3(0, 1, q_3^{(2)})) \wedge (q_0^{(3)} \Leftrightarrow \xi^3(q_3^{(1)}, 1, q_3^{(3)})) ] \Rightarrow [(q_0^{(1)} \vee q_0^{(2)}) \wedge q_0^{(3)}]$。那么，$F_1$ 是良好 3-查询公式。另一方面，$F_2$ 不是良好 3-查询公式，因为第二个查询和第三个查询不相交。

接下来，我们定义“部分强制”的概念。

### 定义 3.2.

假设 $n$ 是正整数且 $X$ 是强制条件。

- (1) 在 2.3 小节中，对于每个神谕 $A$，我们定义 $n$ 元函数 $A^n$。同样地，我们定义一个 $n$ 元布尔（部分）函数 $X^n$。即，对于每个 $j < 2^n$ 使得 $z(j) \in \text{dom}X$，$X^n(\text{the } (j+1)\text{st } n\text{-bit string}) = X(\text{the } (j+1)\text{st string})$。

- (2) 对于每个长度为 \( n \) 的字符串 \( u \)，令 \( u = u_1 \cdots u_n$，我们定义元符号 \( *_{u,1}, \cdots, *_{u,n} \) 如下。对于每个 \( j = 1, \cdots, n \),

\( *_{u,j} \) 表示 \(\begin{cases} \text{(empty expression)}, & \text{if } u_j = 1, \\ \text{- (negation symbol)}, & \text{otherwise.} \end{cases}\)

此外，如果 \( u \in \text{dom } X^n \)，我们定义一个元符号 \( *_u \) 如下。

\( *_u \) 表示 \(\begin{cases} \text{(empty expression)}, & \text{if } X^n(u) = 1, \\ \text{- (negation symbol)}, & \text{otherwise.} \end{cases}\)

- (3) 假设 \( q \) 是命题变量，\( \xi^n(\alpha_1, \cdots, \alpha_n) \) 是按定义 3.1 (1) 意义下的查询。令 \( A \) 为所有字符串 \( u \) 的集合，使得 \( |u| = n$ 且公式 \( *_{u,1} \alpha_1 \wedge \cdots \wedge *_{u,n} \alpha_n \) 可满足。假设 \( A \subseteq \text{dom } X^n \)。那么，我们令元符号

\( [q \Leftrightarrow \xi^n(\alpha_1, \cdots, \alpha_n)]^X \)

表示所有形式为

\( (*_{u,1} \alpha_1 \wedge \cdots \wedge *_{u,n} \alpha_n) \Rightarrow *_u \ q, \)

的合取，其中 \( u \in A \)。

- (4) 假设 \( r \ge 2$ 是自然数且 \( F \) 是形式为

\( [(q_0^{(1)} \Leftrightarrow \xi^n(\alpha_1^{(1)}, \cdots, \alpha_n^{(1)})) \wedge (q_0^{(2)} \Leftrightarrow \xi^n(\alpha_1^{(2)}, \cdots, \alpha_n^{(2)})) \wedge \cdots \wedge (q_0^{(r)} \Leftrightarrow \xi^n(\alpha_1^{(r)}, \cdots, \alpha_n^{(r)}))] \Rightarrow H. \)

的良好 \( r \)-查询公式。

此外，假设 \( S \) 是强制条件且 \( X^n$ 的定义域包含从第二个查询开始的 \( F$ 的所有查询相关字符串。那么，句子“\( S \) 相对于 \( X^n \) 部分强制 \( F \)”表示 \( S \) 强制以下 1-查询公式：

\( [(q_0^{(1)} \Leftrightarrow \xi^n(\alpha_1^{(1)}, \cdots, \alpha_n^{(1)})) \wedge [q_0^{(2)} \Leftrightarrow \xi^n(\alpha_1^{(2)}, \cdots, \alpha_n^{(2)})]^X \wedge \cdots \wedge [q_0^{(r)} \Leftrightarrow \xi^n(\alpha_1^{(r)}, \cdots, \alpha_n^{(r)})]^X] \Rightarrow H. \)

注意，以下每个谓词 \( \Psi_1(F) \) 和 \( \Psi_2(S, F, X) \) 都是原始递归的。

\( \Psi_1(F) \equiv \) “\( F \) 是良好 \( r \)-查询公式”，

\( \Psi_2(S, F, X) \equiv \) “\( S \) 相对于 \( X \) 部分强制 \( F \)”。

备注：有关定义 3.1 和定义 3.2 的更正式处理，请参见 [4, §4.2]，其中“良好 \( r \)-查询公式”被称为“解纠缠 \( r \)-查询公式”，且技术术语“部分强制”未明确使用。在 [2] 中，符号 rDO1 代替 rGEN1 使用。这些名称的动机分别是“r-Dowd 神谕”和“Dowd 意义下的 r-泛型神谕”。

### 定义 3.3.

[4, 第 38-39 页] 假设 r >= 2。

- (1) 假设 F 是至少包含一个查询符号出现的相对化公式。那么，F 的维数表示使得查询符号 ξ^n 在 F 中至少出现一次的最大自然数 n。维数记为 dimF。

- (2) 对于每个正整数 n，我们令 Func(n) 表示从 {z(0), z(1), ..., z(2^n - 1)} 到 {0, 1} 的所有函数的集合。

- (3) 对于每个正整数 r, k, c, n，我们令 rGEN1(k, c, n) 表示所有函数 S ∈ Func(n) 的集合，具有以下性质：对于每个 r-查询公式 F，使得
  - ℓ(F) >= c, dimF = n, F 是良好的，且
  - F 是相对于 S 的重言式，
  存在一个函数 S'，使得
  - S' 是 S 的子函数，|domS'| <= ℓ(F)^k，且
  - S' 相对于 S 部分强制 F，
  其中 ℓ(F) 是 F 的长度（参见 2.3 小节）。

- (4) 对于每个正整数 r, k, c，我们令 rGEN1(k, c) 表示所有神谕 X 的集合，使得
  - ∀n >= 1, X | z(2^n) ∈ rGEN1(k, c, n)，
  其中符号 | 表示函数对其定义域给定子集的限制（参见 2.1 小节）。

- (5) 我们定义 rGEN1 如下，其中并集遍及所有正整数 k 和 c。
  - rGEN1 = ⋃_{k,c>=1} rGEN1(k, c)。

### 引理 3.1.

[4, 第 41 页] 假设 r, k, c 和 n 是正整数。假设 r >= 2，且 k, c 足够大。令 N 表示 2^n。那么，以下成立。

```
|Func(n) - rGEN1(k, c, n)| <= 2^{N-(n+2)} (1)
```

### 引理 3.2.

[4, 定理 4.5] 对于每个 r >= 2，所有 r-Dowd 神谕的集合等于 rGEN1。





### 3.2. 对我们前一篇论文的评论

关于定义 3.1 的评论：[1, p.331] 中的“nice r-query formula”概念与 [4] 中的“disentangled r-query formula”概念并不完全等价。前者是后者的必要条件。根据这一差异，[1] 中定义的类 rGEN1(k,c) 不等于 [4] 中定义的 rGEN1(k,c)。前者是后者的子类。然而，[4, pp.39–44] 中命题 4.1–4.4 的所有证明在 [1] 的设置下也成立。在本文中，我们采用 [1] 中的“nice r-query formula”概念。

关于定义 3.3 的评论：[1] 中 Func(n) 的定义有一个拼写错误。本文中的定义是正确的。

关于引理 3.1 的评论：我们可以用更明确的表述替换短语“k,c are large enough”。令 c1 为相对化命题演算中既不是变量也不是查询符号的符号总数。也就是说，c1 是常数（0 和 1）、逻辑符号（⇒ 等）和括号的数量。c1 的精确值取决于我们对相对化命题演算的语法约定。那么，引理 3.1 对短语“k >= 3 and c >= c1”成立，以替代“k,c are large enough”。这通过仔细阅读 [4, p.41] 得到证明。然而，在本文中，我们没有明确使用此结果。

对前一结果的其他评论如下。

命题 3.1。假设 r,k,c,n 是自然数，且 r >= 2、k >= 1 且 c >= 2^n。并且，假设 S 是一个强制条件，其定义域为 {z(0),z(1),...,z(2^n - 1)}。那么，S ∈ rGEN1(k,c,n)。

证明。假设 F 是维度为 n 的 nice r-query formula，且 ℓ(F) >= c，并且 F 关于 F 是重言式。那么，S 强制 F，因此 S 有一个子函数 S'，它关于 S 部分强制 F。并且，S' 的定义域的基数小于 2^n <= c <= c^k <= ℓ(F)^k。因此，S 属于 rGEN1(k,c,n)。

### 4. r 固定的情况

在本节中，我们研究公式中查询符号数量 r 固定的情况。我们希望本节能帮助读者理解下一节。本节的目的是展示以下引理。

引理 4.1。设 r >= 2 为自然数。那么，存在一个原始递归神谕 D，使得 D 是 r-Dowd。

在本节中，对于每个自然数 n，令

$$f(n) = 2^n + n + 1.$$

以下是在我们证明引理 4.1 中的一个“one-step lemma”。

**引理 4.2。** 固定正整数 c 和 k，使得对于每个正整数 r ≥ 2 和 n，引理 3.1 的等式 (1) 成立。

设 r ≥ 2 为自然数。对于强制条件 S 和正整数 n，我们令 R(S, n) 表示以下要求。

$$R(S, n) : 'S \in rGEN_1(k, c, n) \text{ and } Prob[E_1^n | E_2^{S,n}] \ge \frac{1}{2}(1 + \frac{1}{2^{n+1}})',$$

其中事件 $E_1^n$ 和 $E_2^{S,n}$ 定义如下。我们随机选择一个强制条件 $T : \{z(0), z(1), \cdots, z(2^{f(n)} - 1)\} \to \{0, 1\}$。那么，

$$E_1^n : 'n + 1 \le \forall i \le f(n) T | \{z(2^i)\} \in rGEN_1(k, c, i)',$$

$$E_2^{S,n} : 'T \text{ extends } S'.'$$

假设 n 是正整数，S 是一个强制条件，其定义域为 $\{z(0), z(1), \cdots, z(2^n - 1)\}$，并且假设 R(S, n) 成立。

那么，存在一个强制条件 S'，使得 S' 扩展 S，S' 的定义域为 $\{z(0), z(1), \cdots, z(2^{n+1} - 1)\}$，并且 R(S', n+1) 得到满足。

**证明。** 令 $E_3^{n+1}$ 为关于随机选择的强制条件 $T : \{z(0), z(1), \cdots, z(2^{(n+1)} - 1)\} \to \{0, 1\}$ 的以下事件。

$$E_3^{n+1} : 'f(n) + 1 \le \forall i \le f(n+1) T | \{z(2^i)\} \in rGEN_1(k, c, i)'.'$$

注意，$E_2^{S,n+1}$ 表示 'T extends S' 的事件。那么，以下成立，其中我们将事件与事件发生的所有强制条件 T 的集合相等同。

$$\begin{aligned} \text{Prob}[E_2^{S,n+1}] \times \text{Prob}[E_3^{n+1} | E_2^{S,n+1}] \\ = \text{Prob}[E_3^{n+1} \cap E_2^{S,n+1}] \\ \ge \text{Prob}[E_2^{S,n+1} - \bigcup_{i=f(n)+1}^{f(n+1)} \{T : T | \{z(2^i)\} \notin rGEN_1(k, c, i)\} ] \\ \ge \text{Prob}[E_2^{S,n+1}] - \sum_{i=f(n)+1}^{f(n+1)} \text{Prob}[T | \{z(2^i)\} \notin rGEN_1(k, c, i)]. \end{aligned}$$

因此，根据引理 3.1，以下成立。

$$\text{Prob}[E_2^{S,n+1}] \times \text{Prob}[E_3^{n+1}|E_2^{S,n+1}] \ge \text{Prob}[E_2^{S,n+1}] - \sum_{i=f(n)+1}^{f(n+1)} \frac{1}{2^{i+2}}.$$

现在，令 \( N \) 表示 \( 2^n \)。根据上述不等式，有

$$\frac{1}{2^N} \times \text{Prob}[E_3^{n+1}|E_2^{S,n+1}] > \frac{1}{2^N} - \frac{1}{2^{f(n)+3}} \times \frac{1}{1-\frac{1}{2}} = \frac{1}{2^N} - \frac{1}{2^{f(n)+2}}.$$

注意 \( f(n) + 2 = N + n + 3$。因此，以下成立。

$$\text{Prob}[E_3^{n+1}|E_2^{S,n+1}] > 1 - \frac{1}{2^{n+3}}. \quad (2)$$

现在，令 \( E_4^{n+1}, E_5^{n+1} \) 表示关于随机选择的强制条件 \( T : \{z(0), z(1), \cdots, z(2^{f(n+1)} - 1)\} \to \{0, 1\} \) 的以下事件。

$$E_4^{n+1} : \text{``}n+1 \le \forall i \le f(n+1) \ T \mid z(2^i) \in r\text{GEN}_1(k, c, i)\text{''},$$

$$E_5^{n+1} : \text{``}n+1 \le \forall i \le f(n) \ T \mid z(2^i) \in r\text{GEN}_1(k, c, i)\text{''}.$$

我们回顾 \( E_1^n, E_3^{n+1}, E_4^{n+1}, E_5^{n+1} \) 和 \( E_1^{n+1} \) 定义之间的差异。在表 1 中，\( T \) 的维度表示整数 \( d$，使得随机选择的强制条件 \( T \) 的定义域形式为 \(\{z(0), z(1), \cdots, z(2^d - 1)\}\)。

Table 1. 事件定义之间的差异

| Event | dimension of \( T \) | range of \( i \) |
| :--- | :--- | :--- |
| \( E_1^n \) | \( f(n) \) | \( n+1, \cdots, f(n) \) |
| \( E_3^{n+1} \) | \( f(n+1) \) | \( f(n)+1, \cdots, f(n+1) \) |
| \( E_3^{n+1} \) | \( f(n+1) \) | \( n+1, \cdots, f(n+1) \) |
| \( E_4^{n+1} \) | \( f(n+1) \) | \( n+1, \cdots, f(n) \) |
| \( E_5^{n+1} \) | \( f(n+1) \) | \( n+1, \cdots, f(n+1) \) |
| \( E_1^{n+1} \) | \( f(n+1) \) | \( n+2, \cdots, f(n+1) \) |

在证明的其余部分中，\( E_3, E_4 \) 和 \( E_5 \) 的上标固定为 \( n+1$。因此，我们省略写出它们。

由于 \( E_4 = E_3 \cap E_5$ 成立，以下成立。

$$1 - \text{Prob}[E_4] = \text{Prob}[\text{not}E_4] = \text{Prob}[(\text{not}E_3) \cup (\text{not}E_5)]$$

$$\le (1 - \text{Prob}[E_3]) + (1 - \text{Prob}[E_5]).$$

因此，有 $\text{Prob}[E_4] \ge -1 + \text{Prob}[E_3] + \text{Prob}[E_5]$。同样地，可以证明

$\text{Prob}[E_4|E_2^{S,n+1}] \ge -1 + \text{Prob}[E_3|E_2^{S,n+1}] + \text{Prob}[E_5|E_2^{S,n+1}]. \quad (3)$

注意，$E_5$ 与 $E_1^n$ 的唯一区别在于随机选择的强制条件 $T$ 的定义域：前者为 $\{(z(0), z(1), \cdots, z(2^n(n+1)-1)\}$，后者为 $\{z(0), z(1), \cdots, z(2^n-1)\}$。$E_2^{S,n+1}$ 与 $E_2^{S,n}$ 之间的差异也是如此。因此，有

$\text{Prob}[E_5|E_2^{S,n+1}] = \text{Prob}[E_1^n|E_2^{S,n}].$

根据我们假设 $R(S, n)$ 得到满足，我们得到以下。

$\text{Prob}[E_5|E_2^{S,n+1}] \ge \frac{1}{2}(1 + \frac{1}{2^{n+1}}). \quad (4)$

结合 (2)、(3) 和 (4)，有

$\text{Prob}[E_4|E_2^{S,n+1}] > -\frac{1}{2^{n+3}} + \frac{1}{2}(1 + \frac{1}{2^{n+1}}) = \frac{1}{2}(1 + \frac{1}{2^{n+2}}). \quad (5)$

因此，存在一个强制条件 $S'$，使得 $S'$ 扩展 $S$，$S'$ 的定义域为 $\{z(0), z(1), \cdots, z(2^{n+1}-1)\}$，并且

$\text{Prob}[E_4|E_2^{S',n+1}] \ge \frac{1}{2}(1 + \frac{1}{2^{n+2}}). \quad (6)$

现在，提醒 $E_1^{n+1}$ 表示以下事件。

$E_1^{n+1} : "n+2 \le \forall i \le f(n+1) T \mid z(2^i) \in rGEN_1(k, c, i)",$

因此，根据 (6)，有 $S' \in rGEN_1(k, c, n+1)$，并且

$\text{Prob}[E_1^{n+1}|E_2^{S',n+1}] \ge \frac{1}{2}(1 + \frac{1}{2^{n+2}}).$

换句话说，$R(S', n+1)$ 成立。因此，我们已证明该引理。$\square$

**引理 4.1 的证明。** 固定正整数 $c$ 和 $k$，使得 $c \ge 2^{f(2)}$ ($= 2^7 = 128$) 且对于每个正整数 $r \ge 2$ 和 $n$，引理 3.1 的等式 (1) 成立。

我们定义一个强制条件的原始递归序列 $\{S_n\}_{n \ge 1}$，使得对于每个 $n$，以下 (i)-(iii) 成立。

- (i) $S_n$ 的定义域为 $\{z(0), z(1), \cdots, z(2^n-1)\}$。
- (ii) 如果 $n \ge 2$，则 $S_n$ 扩展 $S_{n-1}$。
- (iii) 要求 $R(S_n, n)$ 得到满足，其中 $R$ 是引理 4.2 中引入的要求。





构造如下。

令 \( S_1 : \{z(0), z(1)\} \to \{0\} \). (i) 和 (ii) 成立。由于 \( c \ge 2^{f(3)} \)，根据提议 3.1，(iii) 成立。

作为归纳步骤，假设对于所有 \( k < n \) 已构造 \( S_k \)。根据引理 4.2，存在满足 (i)–(iii) 的强制条件 \( S_n \)。选择关于长度-字典序的最小这样的 \( S_n \)。

令 \( D \) 为 \(\{S_n\}_{n \ge 1}\) 的并集。那么 \( D \) 是一个原始递归的 \( r \)-Dowd 神谕。

### 5. 主定理的证明

在本节中，我们证明主定理。该证明比引理 4.1 的证明更复杂，但证明的基本思想与引理 4.1 相似。在本节中，对于每个自然数 \( n \)，令

\[ f(n) = 2^n + n + 1, \quad g(n) = \frac{(n+1)^2}{n2^{n+1}}. \]

**提议 5.1.** 对于每个正整数 \( n \)，以下成立，其中 \( N \) 表示 \( 2^n \).

- **(1)**  
  \[ g(n) - \frac{n}{2^{n+2}} > \frac{(n+1)^2}{n(n+2)} g(n+1) = \frac{(n+1)(n+2)}{n2^{n+2}} > 0. \]

- **(2)** 如果 \( n \ge 3 \) 则  
  \[ \frac{1}{2^N} < \frac{1}{2(n+1)^2} \left(g(n) - \frac{n}{2^{n+2}}\right). \]

**证明.** (1) 这很容易验证。

**(2)** 令 \( h(x) \) 为以下函数，其中 \( X \) 表示 \( 2^x \).

\[ h(x) = \frac{(x+2)2^{X-x-3}}{x(x+1)}. \]

然后，很容易验证 \( h(3) > 1 \) 且对于每个 \( x \ge 3 \)，导数 \( h'(x) \) 为正。因此对于每个 \( n \ge 3 \)，有 \( h(n) > 1 \)。因此，(2) 中的不等式成立。

以下是在我们证明主定理中的一个"一步引理"。

**引理 5.1.** 修正正整数 \( k \) 和 \( p \)，使得引理 3.1 的方程 (1) 对于每个正整数 \( r, c, n \) 成立，其中 \( r \ge 2 \) 且 \( c \ge 2^p \). 回顾方程 (1) 如下，其中 \( N \) 表示 \( 2^n \).

\[ \left| \text{Func}(n) - r\text{GEN}_1(k, c, n) \right| \le 2^{2^{-(n+2)}}. \]

对于一个强制条件 \( S \) 和一个正整数 \( n \)，我们令 \( R'(S, n) \) 表示以下要求。

\[ R'(S, n) : S \in r\text{GEN}_1(k, 2^{f(r)}, n) \text{ (for each } r \text{ such that } \rho \le r \le n) \text{ and } \text{Prob}[E_1^n \mid E_2^{S,n}] \ge \frac{1}{2}(1+g(n)), \]

其中事件 \( E_1^n \) 和 \( E_2^{S,n} \) 定义如下。我们随机选择一个强制条件 \( T : \{z(0), z(1), \cdots, z(2^{f(n)-1})\} \to \{0, 1\} \). 然后，

\[ E_1^n : p \le \forall r \le n, n+1 \le \forall i \le f(n), \quad T \mid z(2^i) \in r\text{GEN}_1(k, 2^{f(r)}, i), \]
\[ E_2^{S,n} : T \text{ extends } S. \]

假设 \( n \ge 3 \) 是一个整数，\( S \) 是一个域为 \( z(0), z(1), \cdots, z(2^n - 1) \) 的强制条件，并且假设 \( R'(S, n) \) 成立。

那么，存在两个强制条件 \( S'_j (j=1, 2) \)，使得 \( S'_1 \neq S'_2 \)，并且对于每个 \( j \)，\( S'_j \) 扩展 \( S \)，\( S'_j \) 的域为 \( \{z(0), z(1), \cdots, z(2^{n+1}-1)\} \) 并且 \( R'(S'_j, n+1) \) 得到满足。

**证明.** 我们建议读者在阅读当前证明之前先查阅引理 4.2 的证明。

令 \( E_2^{n+1} \) 为以下事件（关于随机选择的强制条件 \( T : \{z(0), z(1), \cdots, z(2^{f(n+1)-1})\} \to \{0, 1\} \)).

\[ E_2^{n+1} : p \le \forall r \le n+1, f(n) + 1 \le \forall i \le f(n+1), \quad T \mid z(2^i) \in r\text{GEN}_1(k, 2^{f(r)}, i). \]

在以下内容中，我们省略 \( E_3 \) 的上标。

\[ \text{Prob}[E_2^{S,n+1}] \times \text{Prob}[E_3 \mid E_2^{S,n+1}] \ge \text{Prob}\left[E_2^{S,n+1} - \bigcup_{r=2}^{n+1} \bigcup_{i=f(n)+1}^{f(n+1)} \{T : T \mid z(2^i) \notin r\text{GEN}_1(k, 2^{f(r)}, i)\}\right] \ge \text{Prob}[E_2^{S,n+1}] - \sum_{r=2}^{n+1} \sum_{i=f(n)+1}^{f(n+1)} \text{Prob}[T \mid z(2^i) \notin r\text{GEN}_1(k, 2^{f(r)}, i)]. \]

因此，根据引理 3.1，以下成立。

\[ \text{Prob}[E_2^{S,n+1}] \times \text{Prob}[E_3 \mid E_2^{S,n+1}] \ge \text{Prob}[E_2^{S,n+1}] - n \times \sum_{i=f(n)+1}^{f(n+1)} \frac{1}{2^{i+2}}. \]

因此，以下成立。

\[ \text{Prob}[E_3 \mid E_2^{S,n+1}] > 1 - \frac{n}{2^{n+3}}. \tag{7} \]

现在，令 \( E_4^{n+1} \) 和 \( E_5^{n+1} \) 表示以下事件（关于随机选择的强制条件 \( T : \{z(0), z(1), \cdots, z(2^{n+1}-1)\} \to \{0, 1\} \)).

\[ E_4^{n+1} : \rho \le r \le n+1, n+1 \le i \le f(n+1), \quad T \mid z(2^i) \in r\text{GEN}_1(k, 2^{f(r)}, i), \]
\[ E_5^{n+1} : \rho \le r \le n+1, n+1 \le i \le f(n), \quad T \mid z(2^i) \in r\text{GEN}_1(k, 2^{f(r)}, i). \]

我们省略 \( E_4 \) 和 \( E_5 \) 的上标。

Claim 1 在 \( r = n + 1 \) 的情况下，以下成立。对于每个 \( i \) 使得 \( n + 1 \le i \le f(n+1) \) 以及对于每个域为 \( \{z(0), z(1), \cdots, z(2^i - 1)\} \) 的强制条件 \( T' \)，有 \( T' \in r\text{GEN}_1(k, 2^{f(i)}, i) \).

索赔 1 的证明：假设 \( r = n + 1 \) 且 \( T' \) 如上所述。对于每个 \( i \) 使得 \( n + 1 \le i \le f(n+1) \)，有 \( 2^{f(i)} \ge 2^{f(n+1)} \ge 2^r \). 因此，根据提议 3.1，有 \( T' \in r\text{GEN}_1(k, 2^{f(i)}, i) \). 证毕（索赔 1）

根据索赔 1，\( E_3, E_4 \) 和 \( E_5 \) 定义中 \( r \) 的范围可以替换为 "\(\rho \le r \le n\)".

与引理 4.2 的证明中同样的方式，可以证明

\[ \text{Prob}[E_4 \mid E_2^{S,n+1}] \ge -1 + \text{Prob}[E_5 \mid E_2^{S,n+1}] + \text{Prob}[E_5 \mid E_2^{S,n+1}]. \tag{8} \]

根据索赔 1，可以证明 \( E_5 \) 和 \( E_5^n \) 之间唯一的区别是随机选择的强制条件 \( T \) 的域：在前者中是 \( \{z(0), z(1), \cdots, z(2^{f(n+1)-1})\} \)，在后者中是 \( \{z(0), z(1), \cdots, z(2^{f(n)-1})\} \). \( E_2^{S,n+1} \) 和 \( E_2^{S,n} \) 之间的区别也是如此。因此，以下成立。

\[ \text{Prob}[E_5 \mid E_2^{S,n+1}] = \text{Prob}[E_5^n \mid E_2^{S,n}]. \]

因此，根据我们假设 \( R' \) 得到满足，我们得到以下。

\[ \text{Prob}[E_5 \mid E_2^{S,n+1}] \ge \frac{1}{2}(1 + g(n)). \tag{9} \]

结合 (7), (8) 和 (9)，有

\[ \text{Prob}[E_4 \mid E_2^{S,n+1}] > \frac{n}{2^{n+3}} + \frac{1}{2}(1 + g(n)) = \frac{1}{2}\left(1 + g(n) - \frac{n}{2^{n+2}}\right). \tag{10} \]

现在，为了矛盾，假设最多存在一个强制条件 \( S' \)，使得 \( S' \) 扩展 \( S \)，\( S' \) 的域为 \( \{z(0), z(1), \cdots, z(2^{n+1} - 1)\} \) 并且

\[ \text{Prob}[E_4 \mid E_2^{S',n+1}] \ge \frac{1}{2}(1 + g(n + 1)). \tag{11} \]

**索赔 2.** 在上述假设下，以下成立，其中 \( N \) 表示 \( 2^n \).

\[ \text{Prob}[E_4 \mid E_2^{S,n+1}] < \frac{1}{2^n} + \frac{1}{2}(1 + g(n + 1)). \]

**索赔 2 的证明：** 如果没有 \( S' \) 满足 (11)，则上述不等式显而易见。否则，根据我们的假设，只有一个 \( S' \) 满足 (11)。然后，对于给定的扩展 \( S \) 的强制条件，我们考虑两种情况。一种情况是给定条件就是 \( S' \)，另一种情况是其他。通过对上述两种情况的条件概率之和进行考察，我们得到上述不等式。证毕（索赔 2）

根据索赔 2 和提议 5.1 (1)，以下成立。

\[ \text{Prob}[E_4 \mid E_2^{S,n+1}] < \frac{1}{2^n} + \frac{1}{2}\left[1 + \left(g(n) - \frac{n}{2^{n+2}}\right)\left(\frac{n(n+2)}{(n+1)^2}\right)\right]. \tag{12} \]

根据 (10) 和 (12)，以下成立。

\[ \frac{1}{2^n} > \frac{1}{2}\left(1 + g(n) - \frac{n}{2^{n+2}}\right) - \frac{1}{2}\left[1 + \left(g(n) - \frac{n}{2^{n+2}}\right)\left(\frac{n(n+2)}{(n+1)^2}\right)\right] = \frac{1}{2}\left(g(n) - \frac{n}{2^{n+2}}\right)\left(\frac{1}{(n+1)^2}\right). \]

根据提议 5.1 (2)，这是一个矛盾。因此，存在至少两个互不相同的强制条件 \( S'_j \) (\( j = 1, 2 \))，使得对于每个 \( j \)，\( S'_j \) 扩展 \( S \)，\( S'_j \) 的域为 \( \{z(0), z(1), \cdots, z(2^{n+1} - 1)\} \) 并且

\[ \text{Prob}[E_4 \mid E_2^{S'_j,n+1}] \ge \frac{1}{2}(1 + g(n + 1)). \]

因此，对于每个 \( j = 1, 2 \)，有

\[ \rho \le \forall r \le n + 1 \quad S'_j \in r\text{GEN}_1(k, 2^{f(r)}, n + 1) \]

并且有

\[ \text{Prob}[E_1^{n+1} \mid E_2^{S'_j,n+1}] \ge \frac{1}{2}(1 + g(n + 1)). \]





因此，对于每个 \( j = 1, 2 \)，要求 \( R'(S'_j, n + 1) \) 得到满足。由此我们已证明了引理 5.1。

### 定理 5.1. (*主定理*)

(1) 存在一个原始递归神谕 \( D \)，使得对于每个正整数 \( r \)，\( D \) 是 \( r \)-Dowd。 (2) 每个图灵度包含一个神谕 \( D \)，使得对于每个正整数 \( r \)，\( D \) 是 \( r \)-Dowd。

**证明。** 借助引理 5.1，(1) 的证明方式与引理 4.1 的证明类似。然后，主定理的 (2) 通过构造一棵二叉树来证明，其方式与引言部分中命题 1.1 (2) 的证明相同。

### 致谢

作者谨感谢 K. Ambos-Spies 对我们在第 11 届亚洲逻辑会议上的演讲提出的意见。

## 参考文献

- 1. Suzuki, T. 和 Kumabe, M.: 弱随机性、泛性与布尔决策树。*第 10 届亚洲逻辑会议论文集* (神户大学，神户，日本，2008 年 9 月 1–6 日)，World Scientific，第 322–344 页 (2010)。
- 2. Suzuki, T.: Dowd 类型泛神谕的图灵度。*Inf. Comput.*，**176**，第 66–87 页 (2002)。
- 3. Dowd, M.: 泛神谕、统一机器与编码。*Inf. Comput.*，**96**，第 65–76 页 (1992)。
- 4. Suzuki, T.: *带查询符号的布尔公式的计算复杂度*。筑波大学数学研究所博士论文，筑波市，日本 (1999)。`http://www.ac.aone-net.jp/~bellp/toshio.suzuki_phd.pdf`
- 5. Suzuki, T.: 强迫复杂度：强迫条件的最小大小。*Notre Dame J. Formal Logic*，**42**，第 117–120 页 (2001)。
- 6. Kumabe, M., Suzuki, T. 和 Yamazaki, T.: 线性范式的真值表是否将单查询重言式归约为随机神谕？*Arch. Math. Logic*，**47**，第 159–180 页 (2008)。
- 7. Lutz, J. H.: 复杂度类中的范畴与度量。*SIAM J. Comput.*，**19**，第 1100–1131 页 (1990)。
- 8. Lutz, J. H.: 几乎处处高非均匀复杂度。*J. Comput. System Sci.*，**44**，第 220–258 页 (1992)。
- 9. Martin-Löf, P.: 随机序列的定义。*Information and Control*，**9**，第 602–619 页 (1966)。
- 10. Schorr, C. P.: Zufälligkeit und Wahrscheinlichkeit。收录于：《数学讲义》218，Springer，纽约，1971。
- 11. Downey, R., Hirschfeldt, D. R., Nies, A. 和 Terwijn, S. A.: 随机性的校准。*Bull. Symb. Log.*，12，第 411–491 页 (2006)。
- 12. Ambos-Spies, K., Terwijn, S. A. 和 Zheng, X.: 资源有界随机性与弱完全问题。*Theoret. Comput. Sci.*，172，第 195–207 页 (1997)。

## 长句模型 I

Gerald E. Sacks
哈佛大学
sacks@math.harvard.edu

献给 Gert Müller 教授（追悼）
和
献给 Chi Tat Chong 教授六十华诞

令 \(\mathcal{L}\) 为可数一阶语言。令 \(A\) 为使得 \(\mathcal{L} \in A\) 且 \(A\) 的基数为 \(\omega\) 的 \(\Sigma_1\) 可容集。令 \(T \subseteq \mathcal{L}_{\omega_1 \omega}\) 为使得 \(< A, T >\) 是 \(\Sigma_1\) 可容的句子集。\(T\) 是 **一致的** 当且仅当无法通过在 \(A\) 中的演绎从 \(T\) 推导出矛盾。\(T\) 是 **完备的** 当且仅当对于每个句子 \(\mathcal{F} \in \mathcal{L}_{\omega_1 \omega}\)，要么 \(\mathcal{F} \in T\)，要么 \((\neg \mathcal{F}) \in T\)。\(T\) 的一个 \(\omega\)-类型 \(p\) 是一致且完备的、算符为 \(\le n\) 的公式集，使得 \(< A, p >\) 是 \(\Sigma_1\) 可容的。\(ST\) 是 \(T\) 的所有类型的集合。

称 \(T\) 是 **退化的** 当且仅当 \(T\) 有一个可数的、\(\omega\)-齐次模型，该模型实现 \(ST\) 中的每个类型。

**类型完备性**的一个典型例子是：如果 \(\exists y \bar{p}(\bar{x}, y) \in p(\bar{x}) \in ST\)，则存在一个 \(q(\bar{x}, y) \in ST\)，使得 \(p(\bar{x}) \subseteq q(\bar{x}, y)\) 且 \(\bar{p}(\bar{x}, y) \in q(\bar{x}, y)\)。

\(T\) 是 **类型可容的** 当且仅当对于每个连贯类型对 \(\bar{p}\)，\(< A, \bar{p} >\) 是 \(\Sigma_1\) 可容的。

**场稳定性**（第 6 节）蕴含类型完备性和类型可容性。

**主要结果**：如果 \(T\) 是一致的、完备的、类型完备的、类型可容的且非退化的，则 \(T\) 有一个大小为 \(\aleph_1\) 的模型。

### 目录

- 1. 引言 148
- 2. \(\Sigma_1\) 子结构 152
- 3. 类似于 \(\omega\)-饱和 152
- 4. 主要结果的证明 154
- 5. MR 和 MR+ 的扩展 156

我谨感谢 Douglas Cenzer 教授和佛罗里达大学数学系，在 2006-2007 年逻辑特殊年份的模型理论周期间，给予我就本论文相关问题发表演讲的机会。

- 5.1. 模型的数量 156
- 5.2. 原子理论 156
- 5.3. \(\mathcal{L}_{\omega_1, \omega}\) 156
- 6. 稳定性、类型完备性和类型可容性 157
- 参考文献 157

### 1. 引言

本文独立成篇$^1$，同时也作为其续篇 [5] 中论证的入门，续篇中研究了更长的句子、更大的模型以及更复杂的可数近似。下文 **主要结果** 的证明受到 Barwise [1] 及其学生关于可容集及其在模型理论中的应用 [4] 的工作的启发。Jensen 对 $L$ 中间隙-2 假设 [2] 的证明在本文中起幕后作用，但在其续篇 [5] 中则登台亮相。

令 \(\mathcal{L}\) 为可数一阶语言。回顾，\(\mathcal{L}_{\infty, \omega}\) 是一阶逻辑的扩展，允许公式的任意合取和析取，限制是一个公式只能包含有限多个自由变量。另一方面，一个公式可以提及任意多个个体常项。

回顾，集合 \(A\) 是 \(\mathbf{\Sigma_1}\) **可容的** 当且仅当 \(A\) 是传递的，关于配对和单元并集封闭，并满足 \(\Delta_0\) 分离和 \(\Delta_0\) 收集（或界定）；\(\Sigma_1\) 可容性蕴含 \(\Sigma_1\) 分离和 \(\Sigma_1\) 收集。

**从现在起假设** \(A\) 是一个使得 \(\mathcal{L} \in A\) 且 \(A\) 的基数为 \(\omega_1\) 的 \(\Sigma_1\) 可容集。

(注意：\(A\) 的不可数性并不蕴含 \(\omega_1 \in A\)。) 对于任意 \(Z \subseteq A\)，定义

```
$A[Z] = \cup \{ L(\alpha, tc(\{a\}); Z) \mid a \in A \},$ (1.1)
```

其中 \(\alpha\) 是不在 \(A\) 中的最小序数，而 \(L(\alpha, tc(\{a\}); Z)\) 是通过对小于 \(\alpha\) 的序数进行一阶可定义性迭代得到的结果，其中 \(x \in Z\) 作为附加的 \(\Delta_0\) 公式，并以 \(tc(\{a\})\) 作为起始集（\(tc\) 是传递闭包）。结构 \(< A[Z], Z >\) 被称为 \(\mathbf{\Sigma_1}\) **可容的** 当且仅当 \(A[Z]\) 是 \(\Sigma_1\) 可容的，且 \(x \in Z\) 作为附加的 \(\Delta_0\) 公式。定义 \(\mathcal{L}_{A, \omega}\) 为 \(\mathcal{L}_{\infty, \omega}\) 对 \(A\) 中标准代码的公式的限制。

假设 \(T \subseteq \mathcal{L}_{A, \omega}\) 是一个句子集，使得 \(< A[T], T >\) 是 \(\Sigma_1\) 可容的。

**定义 1。** 假设 \(Z \subseteq A\)；\(Z\) 是 *可容的* 当且仅当对于每个 \(b \in A\)，\((Z \cap b) \in A\)。

**注释 2。** 回顾 \(A[Z] = A\) 当且仅当 \(Z\) 是可容的。

假设 \(T\) 是可容的。因此 \(< A, T >\) 是 \(\Sigma_1\) 可容的。

**定义 3。** \(T\) 是 **一致的** 当且仅当无法通过属于 \(A\) 的演绎，使用 \(\mathcal{L}_{\omega, \omega}\) 的公理和规则从 \(T\) 推导出矛盾。（\(\mathcal{L}_{\omega, \omega}\) 的公理和规则主要通过添加一个无穷合取规则来扩展一阶逻辑：如果对于每个 \(i \in I\)，\(\mathcal{F}_i\) 可推导，则 \(\wedge (\mathcal{F}_i \mid i \in I)\) 可推导。）作为一条规则，在以下所有内容中，集合 \(Z \subseteq \mathcal{L}_{A, \omega}\) 被称为 **一致的** 当且仅当 \(< A, Z >\) 是 \(\Sigma_1\) 可容的（这蕴含 \(Z\) 是可容的），并且从 \(Z\) 在 \(A\) 中的任何演绎都不产生矛盾。（另外，\(Z\) 中出现的自由变量集是有限的。）

**注释 4。** 令 \(Z \subseteq \mathcal{L}_{A, \omega}\) 如 **定义 3** 所示。根据 Barwise，\(Z\) 在最强的语法意义下是一致的：在 \(V\)（所有集合的类）中，从 \(Z\) 使用 \(\mathcal{L}_{\omega, \omega}\) 的公理和规则的任何演绎都不产生矛盾。（回顾 Barwise 完备性适用于任何大小的 \(\Sigma_1\) 可容结构。）

**定义 5。** \(T\) 是 **完备的** 当且仅当对于每个句子 \(\mathcal{F} \in \mathcal{L}_{A, \omega}\)，要么 \(\mathcal{F} \in T\)，要么 \((\neg \mathcal{F}) \in T\)。

**定义 6。** 令 \(\overline{x}\) 表示 \(n\) 个不同自由变量的序列 \(x_1, ... x_n\)。如果一个公式中出现的不同自由变量的数量是 \(n\)，则称该公式是算符为 \(n\) 的。\(T\) 的一个 \(n\)-类型 \(p(\overline{x})\) 是一组公式，其自由变量出现在 \(\overline{x}\) 中，并满足：
(i) \( p(\overline{x}) \subseteq \mathcal{L}_{A, \omega} \) 且 \( p(\overline{x}) \) 是可容的；
(ii) 对于每个算符为 \(\le n\) 的 \(\mathcal{G}(\overline{x}) \in \mathcal{L}_{A, \omega}\)，要么 \(\mathcal{G}(\overline{x}) \in p(\overline{x})\)，要么 \((\neg \mathcal{G}(\overline{x})) \in p(\overline{x})\)；
(iii) 结构 \( < A, p(\overline{x}) > \) 是 \(\Sigma_1\) 可容的；
(iv) \( T \subseteq p(\overline{x}) \) 且 \( p(\overline{x}) \) 是一致的。

**定义 7。** \(ST\) 是 \(T\) 的所有 \(n\)-类型（对所有 \(n > 0\)）的集合。

**命题 8。** 假设 \(\vee \{ \mathcal{G}_i(\overline{x}) \mid i \in I \} \in p(\overline{x})\)。则存在某个 \(i_0 \in I\)，使得 \(\mathcal{G}_{i_0}(\overline{x}) \in p(\overline{x})\)。





### 证明。
假设不然。那么对于所有 \(i \in I\)，\((\neg \mathcal{G}_i(\overline{x})) \in p(\overline{x})\)。根据定义 6 的子句 (iii)，

\(\wedge \{ \neg \mathcal{G}_i(\overline{x}) \mid i \in I \}\) (1.2)

可由 \(p(\overline{x})\) 通过 \(A\) 中的推导推出。但那么 \(p(\overline{x})\) 是不一致的。\(\blacksquare\)

一个 \(\overline{x}\) 表示为一个公式集合 \(p(\overline{x})\)，其自由变量属于 \(\overline{x}\)。\(\overline{x}\) 的选择很重要。

对于 \(\overline{x}\) 的子序列 \(\overline{v}\) (\(\overline{v} \subseteq \overline{x}\))，定义

\(p(\overline{v}) = \{ \mathcal{F}(\overline{v}) \mid \mathcal{F}(\overline{x}) \in p(\overline{x}) \}.\) (1.3)

### 定义 9。
假设 \(p_1(\overline{x^1}), p_2(\overline{x^2}) \in ST\)。令 \(\overline{v} = (\overline{x^1} \cap \overline{x^2})\) 为 \(\overline{x^1}\) 和 \(\overline{x^2}\) 共有的变量序列。称对 \(p_1(\overline{x^1}), p_2(\overline{x^2})\) 为 **连贯** 当且仅当 \(p_1(\overline{v}) = p_2(\overline{v})\)。

### 定义 10。
\(T\) 是 **类型可容** 当且仅当对于 \(ST\) 中每个连贯类型对 \(\overline{p}\)，\(\langle A, \overline{p} \rangle\) 是 \(\Sigma_1\) 可容的。

类型可容性在主结果证明中构造模型 \(\mathcal{B}_{\alpha_i}\) 期间进行类型合并时是必需的。在某些情况下可以舍弃，参见小节 5.2 和 5.3。

### 命题 11。
假设 \(T\) 是可容的、一致的、完备的和类型可容的。如果 \(p_1(\overline{x^1}), p_2(\overline{x^2})\) 是一对连贯类型，那么 \(p_1(\overline{x^1}) \cup p_2(\overline{x^2})\) 是一致的。

### 证明。
假设不然。那么存在从 \(\mathcal{F}_1(\overline{x^1}) \wedge \mathcal{F}_2(\overline{x^2})\) 在 \(A\) 中推出矛盾的推导，其中某些 \(\mathcal{F}_i(\overline{x^i}) \in p_i(\overline{x^i})\) (\(i=1,2\))。令 \(\overline{v}\) 为 \(\overline{x^1} \cap \overline{x^2}\)，\(\overline{u^i}\) 为 \(\overline{x^i} - \overline{v}\)。那么

\(\exists \overline{u^1} \mathcal{F}_1(\overline{u^1}, \overline{v}) \wedge \exists \overline{u^2} \mathcal{F}_2(\overline{u^2}, \overline{v})\) (1.4)

导出矛盾。但是 \(p_1\) 和 \(p_2\) 的连贯性意味着公式 (1.4) 属于 \(p_1(\overline{x^1})\)。\(\blacksquare\)

### 记号 12。
令 \(\overline{x^1} \cup \overline{x^2}\) 表示一个不同自由变量的序列，其中每个变量都出现在 \(\overline{x^1}\) 或 \(\overline{x^2}\) 中。

### 定义 13。
\(T\) 是 **类型完备** 当且仅当：

假设 \(p_1(\overline{x^1}), p_2(\overline{x^2}) \in ST\) 且

\(\{ \exists \overline{y} \mathcal{G}(\overline{x^1} \cup \overline{x^2}, y) \} \cup p_1(\overline{x^1}) \cup p_2(\overline{x^2})\) (1.5)

是一致的。那么存在 \(r(x^1 \cup x^2, y) \in ST\) 使得 \(\mathcal{G}(x^1 \cup x^2, y) \in r(x^1 \cup x^2, y)\) 且

\(p_1(x^1), p_2(x^2) \subseteq r(x^1 \cup x^2, y).\) (1.6)

包含在 \(\mathcal{L}_{\omega_1, \omega}\) 可数片段中的每个一致完备理论都是类型完备的。在不可数情况下，类型完备理论具有与原子理论相似的优势，参见小节 5.2。

### 命题 14。
假设 \(T\) 是可容的、一致的、完备的、类型可容的和类型完备的。如果 \(p_1(x^1) \cup p_2(x^2)\) 是一致的，那么存在 \(r(x^1 \cup x^2) \in ST\) 使得 \(p_1(x^1), p_2(x^2) \subseteq r(x^1 \cup x^2)\)。

### 证明。
类型完备的一个实例，其中

\([(x^1 \cup x^2 = x^1 \cup x^2)] \wedge (y = y)\) (1.7)

作为 \(\mathcal{G}(x^1 \cup x^2, y)\)。\(\blacksquare\)

### 定义 15。
\(T\) 是 **退化** 当且仅当 \(T\) 有一个可数的 \(\omega\)-齐次模型，该模型实现 \(ST\) 中的每个类型。

### 主结果 (MR)。
如果 \(T\) 是可容的、一致的、完备的、类型完备的、类型可容的，且不是退化的，那么 \(T\) 有一个基数为 \(\omega_1\) 的模型 \(\mathcal{B}\)。

### MR+。
此外：如果 \(X \subseteq ST\) 且 \(card(X) = \omega_1\)，那么 \(\mathcal{B}\) 可以被构造为实现 \(X\) 中的所有类型。

下面给出的 MR 证明，在小节 5.2 中做微小调整后，当 \(T\) 是原子理论时会产生一个原子模型；在这种情况下，可容性、类型完备性和类型可容性的假设可以被舍弃。

令 \(\mathcal{B}_{\omega_1}\) 为主结果中声称存在的模型。结构 \(\mathcal{B}_{\omega_1}\) 是一种 Henkin 风格模型，它是可数部分 Henkin 模型链 \(\mathcal{B}_\gamma\) (\(\gamma < \omega_1\)) 的极限。\(\mathcal{B}_\gamma\) 被称为“部分”，因为它是在可能缺乏子公式性质的可数公式集上进行的长度为 \(\omega\) 的 Henkin 类型构造 \(C_\gamma\) 的结果。构造 \(C_\gamma\) 构建了 \(T_\gamma\) 的一个部分模型，\(T_\gamma\) 是 \(T\) 与可数 \(\Sigma_1\) 壳 \(H_\gamma\) 的交集。理论 \(T_\gamma\) 可能有一个不可数长度的句子 \(\mathcal{G}\)；因此 \(\mathcal{G}\) 将被 \(C_\gamma\) 声明为真，但如果 \(\mathcal{G}\) 有一个不在 \(H_\gamma\) 中的存在性子句，那么该子句将不会被 \(C_\gamma\) 分配一个存在性见证。另一方面，\(\mathcal{B}_\gamma\) 的每个 n 元组 Henkin 常量被分配给 \(T\) 的某个 n 类型。壳 \(H_\gamma\) 确保 \(T_\gamma\) 是 \(T\) 的一个良好近似，随着 \(\gamma\) 增加，该近似会变得更好。\(\mathcal{B}_\gamma\) 在 \(\mathcal{B}_{\gamma+1}\) 中的可嵌入性源于 \(\mathcal{B}_{\gamma+1}\) 类似于 \(\omega\)-饱和性的一个属性。

### 2. \(\Sigma_1\) 子结构

令 \(H\) 为宇宙 \(V\) 的一个 \(\Sigma_1\) 子结构 (\(H \preceq_1 V\))，使得 \(H\) 的基数为 \(\omega_1\)，\(A \subseteq H\)，且 \(A, T, ST \in H\)。定义

\(ST_H = ST \cap H.\) (2.1)

### 命题 16。
如果 \(ST_H\) 是可数的，那么 \(ST_H = ST\)。

### 证明。
假设 \(ST\) 是不可数的。在 \(H\) 中存在 \(A\) 到 \(ST\) 的一个双射。但是由于 \(A \subseteq H\)，\(ST_H\) 是不可数的。因此 \(ST\) 是可数的。在 \(H\) 中存在 \(\omega\) 到 \(ST\) 的一个满射，所以 \(ST \subseteq H\)。

### 命题 17。
存在可数结构链 \(H_\gamma\) (\(\gamma < \omega_1\)) 使得

\(A, T \in H_0, \quad (2.2)\)
\(H_\gamma \preceq_1 H_{\gamma+1} \quad (\gamma < \omega_1), \quad (2.3)\)
\(H_\lambda = \cup \{ H_\gamma \mid \gamma < \lambda \} \quad (\text{极限 } \lambda < \omega_1), \quad (2.4)\)
\(H = \cup \{ H_\gamma \mid \gamma < \omega_1 \}. \quad (2.5)\)

### 3. 类似于 \(\omega\)-饱和性

对于 \(\gamma < \omega_1\)，定义

\(\mathcal{L}_{\gamma, \omega} = \mathcal{L}_{A, \omega} \cap H_\gamma, \quad (3.1)\)
\(T_\gamma = T \cap H_\gamma, \quad (3.2)\)
\(ST_\gamma = ST_H \cap H_\gamma. \quad (3.3)\)

那么 \(\mathcal{L}_{A, \omega}\) 是 \(\cup \{ \mathcal{L}_{\gamma, \omega} \mid \gamma < \omega_1 \}\)，\(T\) 是 \(\cup \{ T_\gamma \mid \gamma < \omega_1 \}\)，且 \(ST_H\) 是 \(\cup \{ ST_\gamma \mid \gamma < \omega_1 \}\)。

修正 \(\gamma < \omega_1\)。从直观角度看，结构 \(\mathcal{B}_\gamma\) 是构建一个可数 \(\omega\)-齐次结构的结果，该结构实现 \(ST_\gamma\) 中的所有类型且不实现其他类型。注意 \(ST_\gamma \subseteq ST\)。

### \(\mathcal{B}_\gamma\) 的构造。
修正 \(s < \omega\)。在构造的第 \(s\) 阶段之前，已经发展出一组不同的个体常数序列 \(\overline{c^{\gamma s}}\)，即 \(c_1^{\gamma s}, \dots, c_s^{\gamma s}\)（\(\overline{c^{\gamma 0}}\) 为空）。一个类型 \(r_{\gamma s}(\overline{x^{\gamma s}}) \in ST_\gamma\) 被分配给 \(\overline{c^{\gamma s}}\)；因此 \(\overline{x^{\gamma s}}\) 表示 \(x_1^{\gamma}, \dots, x_s^{\gamma}\)，且构造在第 \(s\) 阶段之前的结果是句子集合 \(r_{\gamma, s}(\overline{c^{\gamma, s}})\)（\(r_{\gamma, 0}\) 为 \(T\)）。假设 \(\overline{v}\) 是 \(\overline{x^{\gamma, s}}\) 的一个子序列，\(\overline{d}\) 是 \(\overline{c^{\gamma, s}}\) 的一个子序列，它实现 \(r_{\gamma, s}(\overline{v})\)；即 \(r_{\gamma, s}(\overline{d}) \subseteq r_{\gamma, s}(\overline{c^{\gamma, s}})\)。令 \(y\) 为不出现在 \(\overline{x^{\gamma, s}}\) 中的一个变量。

### 情况 I（存在性见证）。
假设 \(\mathcal{G}(\overline{v}, y) \in \mathcal{L}_{\gamma, \omega}\) 且

\(\exists y \mathcal{G}(\overline{d}, y) \in r_{\gamma, s}(\overline{d}).\) (3.4)

那么 \(\{\exists y \mathcal{G}(\overline{v}, y)\} \cup r_{\gamma, s}(\overline{v})\) 是一致的。根据 \(T\) 的类型完备性，存在 \(r(\overline{v}, y) \in ST\) 使得

\(\mathcal{G}(\overline{v}, y) \in r(\overline{v}, y) \text{ 且 } r_{\gamma, s}(\overline{v}) \subseteq r(\overline{v}, y).\) (3.5)

根据命题 11 和 14，存在 \(r'(\overline{x^{\gamma, s}}, y) \in ST\) 使得 \(r_{\gamma, s}(\overline{x^{\gamma, s}}), r(\overline{v}, y) \subseteq r'(\overline{x^{\gamma, s}}, y)\)。并且 \(r'(\overline{x^{\gamma, s}}, y)\) 可以取自 \(ST_\gamma\)，因为 \(H_\gamma \triangleleft H \triangleleft_1 V\)。

令 \(e\) 为一个不出现在 \(\overline{c^{\gamma, s}}\)、\(\mathcal{L}\) 或任何 \(\delta < \gamma\) 的 \(\mathcal{B}_\delta\) 中的个体常数。定义：

\(c_{s+1}^\gamma = e;\) (3.6)

\(\overline{c^{\gamma, s+1}}\) 是序列 \(\overline{c^{\gamma, s}}, c_{s+1}^\gamma;\) (3.7)

\(r_{\gamma, s+1}(\overline{x^{\gamma, s+1}}) = r'(\overline{x^{\gamma, s}}, y).\) (3.8)

构造在第 \(s\) 阶段结束时的结果是句子集合 \(r_{\gamma, s+1}(\overline{c^{\gamma, s+1}})\)。并且 \(\mathcal{G}(\overline{d}, c_{s+1}^\gamma) \in r_{\gamma, s+1}(\overline{c^{\gamma, s+1}})\)。

### 情况 2（齐次性和普遍性）。
假设 \(q(\overline{v}, y) \in ST_\gamma\) 且 \(r_{\gamma, s}(\overline{v}) \subseteq q(\overline{v}, y)\)。如同情况 1 那样，\(T\) 的类型完备性蕴含存在 \(r'(\overline{x^{\gamma, s}}, y) \in ST\) 使得

\(r_{\gamma, s}(\overline{x^{\gamma, s}}), q(\overline{v}, y) \subseteq r'(\overline{x^{\gamma, s}}, y).\) (3.9)

令 \(e\) 和 \(r_{\gamma, s+1}(\overline{x^{\gamma, s+1}})\) 如同情况 1 中那样。那么 \(\overline{d}_e\) 实现 \(q(\overline{v}, y)\)，且构造在第 \(s\) 阶段结束时的结果是 \(r_{\gamma, s+1}(\overline{c^{\gamma, s}}, e)\)。

### 定义

\(\mathcal{B}_\gamma = \bigcup \{r_{\gamma, s}(\overline{c^{\gamma, s}}) \mid s < \omega\}\) (3.10)

\(c^\gamma\) 是 \(c_1^\gamma, c_2^\gamma, c_3^\gamma, \dots (s < \omega).\) (3.11)

\(\mathcal{B}_\gamma\) 的宇宙是 \(c^\gamma\)。令 \(\overline{d}\) 表示 \(\mathcal{B}_\gamma\) 的一个 \(n\) 元组 (\(n \ge 0\))。

### 命题 18。
(i) \(\mathcal{B}_\gamma\) 是形式为 \(\mathcal{F}(\overline{d})\) 的句子集合，其中 \(\mathcal{F}(\overline{x})\) 是 \(\mathcal{L}_{\gamma, \omega}\) 的一个公式，\(\overline{d}\) 是 \(c^\gamma\) 的一个子序列。这种形式的每个句子或其否定都属于 \(\mathcal{B}_\gamma\)。





- (ii) Each $\overline{d}$ has been assigned a type $p(\overline{x}) \in ST_\gamma$, and $B_\gamma$ is the union of all such $p(\overline{x})$'s.
- (iii) Suppose $\exists \overline{y}(\overline{x}, \overline{y}) \in \mathcal{L}_{\gamma, \omega}$ and $\exists \overline{y}(\overline{d}, \overline{y}) \in B_\gamma$; then $\theta(\overline{d}, c^\gamma) \in B_\gamma$ for some $s$.
- (iv) Suppose $p(\overline{x})$ has been assigned to $\overline{d}$ and $p(\overline{x}) \subseteq q(\overline{x}, \overline{y}) \in ST_\gamma$; then $q(\overline{x}, \overline{y})$ has been assigned to $\overline{d}, e$ for some $e \in c^\gamma$ ($p(\overline{x})$ can be null).

**Remark 19.** In the light of Proposition 18 it is reasonable to say: $B_\gamma$ is a $\omega$-homogeneous model of $T_\gamma$ that realizes all the types in $ST_\gamma$; keep in mind that $ST_\gamma \subseteq ST$.

### 4. Proof of the Main Result

An injective, type preserving map

$m_{\gamma, \gamma+1} : c^\gamma \to c^{\gamma+1}$ (4.1)

is defined by recursion on $s < \omega$ . Prior to stage $s$ of the recursion, a sequence

$\overline{b^{\gamma+1, s}} = b_1^{\gamma+1}, \dots, b_q^{\gamma+1}$ (4.2)

was developed so that $r_{\gamma, s}(\overline{b^{\gamma+1, s}}) \subseteq B_{\gamma+1}$. ($\overline{b^{\gamma+1, 0}}$ is null.) By Proposition 18(iv),

$r_{\gamma, s+1}(\overline{b^{\gamma+1, s}}, e) \in B_{\gamma+1}$ (4.3)

for some $e \in c^{\gamma+1}$. Define $m_{\gamma, \gamma+1}(c_{q+1}^{\gamma+1}) = e = b_{q+1}^{\gamma+1}$.

The map $m_{\gamma, \gamma+1} : B_\gamma \to B_{\gamma+1}$ is defined by

$m_{\gamma, \gamma+1}(\mathcal{F}(\overline{d})) = \mathcal{F}(m_{\gamma, \gamma+1}(\overline{d})).$ (4.4)

Thus the type assigned to $\overline{d}$ in $B_\gamma$ equals the type assigned to $m_{\gamma, \gamma+1}(\overline{d})$ in $B_{\gamma+1}$.

A direct system, $\{B_\gamma, m_{\gamma, \delta} \mid \gamma < \delta < \omega\}$ is defined by recursion on $\omega$.

Define $m_{\gamma, \delta+1} = m_{\delta, \delta+1} m_{\gamma, \delta}$. If $\lambda$ is a countable limit, then let $B'_\lambda, m'_{\gamma, \lambda}$ ($\gamma < \lambda$) be the direct limit of $\{B_\gamma, m_{\gamma, \delta} \mid \gamma < \delta < \lambda\}$. Recall the terminology suggested in Remark 19. By Proposition 18, both $B'_\lambda$ and $B_\lambda$ are $\omega$-homogeneous and realize the same set of types, $ST_\lambda$. A back-and-forth argument produces an isomorphism

$i_\lambda : B'_\lambda \to B_\lambda.$ (4.5)

Define $m_{\gamma, \lambda} = i_\lambda m'_{\gamma, \lambda}$.

**Definition 20.** $\mathcal{B}_{\omega_1}$ is the direct limit of $\{B_\gamma, m_{\gamma, \delta} \mid \gamma < \delta < \lambda < \omega_1\}$.

**Lemma 21.** (i) $\mathcal{B}_{\omega_1}$ is finitarily consistent; i.e. no deduction from $\mathcal{B}_{\omega_1}$ of finite length yields a contradiction. (ii) If a disjunction belongs to $\mathcal{B}_{\omega_1}$, then some term of the disjunction belongs to $\mathcal{B}_{\omega_1}$. (iii) $\mathcal{B}_{\omega_1}$ has existential witnesses. (iv) (completeness) Suppose $\mathcal{F}(\bar{x})$ belongs to $\mathcal{L}_{\omega, \omega}$ and $\bar{d}$ is a sequence of individual constants of $\mathcal{B}_{\omega_1}$, constants of the form $m_{\gamma, \omega_1}(c)$; then $\mathcal{F}(\bar{d})$, or its negation, belongs to $\mathcal{B}_{\omega_1}$. (v) Let $\mathcal{B}_{\omega_1}$ ambiguously denote the Henkin-style model defined by the sentences of $\mathcal{B}_{\omega_1}$. Then $\mathcal{B}_{\omega_1}$ is $\omega$-homogeneous and the set of types realized in $\mathcal{B}_{\omega_1}$ is $ST_H$. (vi) $\mathcal{B}_{\omega_1}$ has cardinality $\omega_1$.

**Proof.** Assertions (i)-(iv) follow from Proposition 18. A Henkin-style model is determined by $\mathcal{B}_{\omega_1}$ as in first order logic thanks to (i)-(iv). Suppose $\mathcal{B}_{\omega_1}$ is countable. Hence $\mathcal{B}_{\omega_1} = \mathcal{B}_{\gamma_0}$ for some countable $\gamma_0$. Then $ST_H$ is countable by Lemma 21(iii), hence $ST_H = ST$ by Proposition 16, and so $T$ is degenerate. $\blacksquare$

**MR+.** In addition: if $X \subseteq ST$ and $card(X) = \omega_1$, then $\mathcal{B}$ can be made to realize all the types in $X$.

**Proof.** A slight modification of Sections 2 and 3. Let $H^X$ be a $\Sigma_1$ substructure of $V$ such that $card(H^X) = \omega_1; X, A \subseteq H^X$; and $X, A, T, ST \in H^X$. Define

$$ST_H^X = (ST \cap H^X).$$ (4.6)

There exists a chain $H_\gamma^X (\gamma < \omega_1)$ of countable structures such that

$$X, A, T \in H_0^X,$$ (4.7)
$$H_\gamma^X \preceq_1 H_{\gamma+1}^X,$$ (4.8)
$$H_\lambda^X = \cup \{H_\gamma^X \mid \gamma < \lambda\} (limit \lambda),$$ (4.9)
$$H^X = \cup \{H_\gamma^X \mid \gamma < \omega_1\}.$$ (4.10)

Define $ST_\gamma^X = ST_H^X \cap H_\gamma^X (\gamma < \omega_1)$. Then $ST_H^X = \cup \{ST_\gamma^X \mid \gamma < \omega_1\}$. Now proceed as in Section 3. The set of types realized in $\mathcal{B}_\gamma$ will be $ST_\gamma^X$. $\blacksquare$

### 5. Extensions of MR and MR+

### 5.1. The number of models

Corollary 22. Assume \( T \) is amenable, consistent, complete, type-complete, type-admissible, and not degenerate. If \(\text{card}(ST) > \omega_1\), then the number of models of \( T \) of cardinality \(\omega_1\) is at least \(\text{card}(ST)\).

Proof. Let \(\{P_\gamma \mid \gamma < \text{card}(ST)\}\) be an enumeration of \( ST \). Let \( C^\gamma \) be a model of \( T \) of cardinality \(\omega_1\) that realizes \( P_\gamma \). Then the number \( \mu \) of models of \( T \) (up to isomorphism) in the sequence \(\{C^\gamma \mid \gamma < \text{card}(ST)\}\) is at least \(\text{card}(ST)\); otherwise \(\text{card}(ST) \le \mu \times \omega_1 < \text{card}(ST)\).

### 5.2. Atomic theories

In this subsection, as in the Introduction, \( \mathcal{L} \) is a countable first order language, \( A \) is a \( \Sigma_1 \) admissible set of cardinality \( \omega_1 \), \( T \subseteq \mathcal{L}_{A, \omega} \), and \( < A, T > \) is \( \Sigma_1 \) admissible; \( T \) is said to be atomic if for each consistent formula \( \mathcal{F}(\bar{x}) \), there is an atom \( \mathcal{G}(\bar{x}) \) of \( T \) such that \( T \vdash [\mathcal{G}(\bar{x}) \rightarrow \mathcal{F}(\bar{x})] \).

Corollary 23. Assume \( T \) is consistent, complete and atomic. Suppose \( T \) does not have a countable atomic model. Then \( T \) has an atomic model of cardinality \( \omega_1 \).

Proof. A small modification of Sections 2, 3 and 4. Define \( aT \) to be the set of atoms of \( T \). (There are no repetitions in \( aT \); each atom of \( T \) has just one formula representing it in \( aT \).) Replace \( ST \) by \( aT \) in the definition of \( H \) in Section 2. Define \( H_\gamma \) as in Section 2. Let \( aT_\gamma = aT \cap H_\gamma \). Then \( aT = \cup \{aT_\gamma \mid \gamma < \omega_1\} \). Now proceed as in Section 3. In both cases of the construction of \( \mathcal{B}_\gamma \), the type \( r' \) is an atom. As in Remark 19, it is reasonable to say \( \mathcal{B}_\gamma \) is \( \omega \)-homogeneous and the set of types realized in \( \mathcal{B}_\gamma \) is \( aT_\gamma \). If \( \mathcal{B}_{\omega_1} \) were countable, then \( T \) would have a countable atomic model.

### 5.3. \( \mathcal{L}_{\omega_1, \omega} \)

Let \( HC \) be the set of hereditarily countable sets. Let \( \mathcal{L} \) be countable and \( \in \in HC \). Then \( \mathcal{L}_{\omega_1, \omega} \) is \( L_{HC, \omega} \). For any \( Z \subseteq HC \): \( Z \) is amenable and \( < HC, Z > \) is \( \Sigma_1 \) admissible.

Corollary 24. Assume the Continuum Hypothesis. If \( T \subseteq \mathcal{L}_{\omega_1, \omega} \) is consistent, complete, type-complete and not degenerate, then \( T \) has a model of cardinality \( \omega_1 \).

### 6. Stability, Type-Completeness and Type-Admissibility

This section outlines some of the points made in [5]. Suppose $\mathcal{L}$ is a countable first order language, $A$ is a $\Sigma_1$ admissible set, and $T \subseteq \mathcal{L}_{A,\omega}$ is a set of sentences such that $< A, T >$ is $\Sigma_1$ admissible and $T$ is consistent and complete as in Section 1. Note that no assumption is made about the cardinality of $A$.

Does $T$ have a model? A seemingly simpler question is: Does $T$ have any types? The latter can be answered with the help of a suitable notion of stability. Call $T$ **mildly stable** if $ST'$, the set of types of $T'$, is countable whenever $T'$ is a countable subtheory of $T$.

A sketch of a proof that $ST \neq \emptyset$. There exists a countable $H \prec_1 V$ such that $T, ST \in H$. Then

$T_H = T \cap H$

is countable. So $S(T_H)$ is countable by mild stability of $T$. Let

$m : H \longrightarrow m[H]$

be the Mostowski collapse. Thus $m[T_H] = m(T)$ and $S(T_H)$ is $\{m^{-1}[p] \mid p \in S(m(T))\}$. Hence $S(m(T))$ is countable. And so

$S(m(T)) \in m[H]$

by arguments in effective descriptive set theory (similar to showing every countable $\Delta_1^1$ set of hyperarithmetic reals is a member of $L(\omega_1^{CK})$). Then $S(m(T)) \neq \emptyset$ because $m(T)$ is countable. Choose $p \in S(m(T))$. Then $m^{-1}(p) \in ST$.

**Lemma 25.** If $T$ is mildly stable, then $T$ is type-complete.

Mild stability also helps to resolve the question of type-admissibility. Let $A^+$ be the least $\Sigma_1$ admissible set with $A$ as a member. Call $A$ **strongly admissible** if $< A, Z \cap A >$ is $\Sigma_1$ admissible for all $Z \in A^+$.

**Lemma 26.** If $T$ is mildly stable, $A$ is strongly admissible and $T \in A^+$, then $T$ is type-admissible.

## References

- [1] Barwise, J., *Admissible Sets and Structures. An Approach to Definability Theory*, Perspectives in Mathematical Logic. Springer-Verlag, Berlin 1975.
- [2] Devlin, K. J., *Aspects of Constructibility*, Lecture Notes in Mathematics. Springer-Verlag, Berlin 1973.





- [3] Knight, Julia F., *素模型与原子模型*, Jour. Symb. Logic 43 (1978), no. 3, 385-393.
- [4] Nadel, M., $\mathcal{L}_{\omega_1 \omega}$ *与可接受片段*, In: *模型逻辑学*, Edited by J. Barwise & S. Feferman, Perspectives in Mathematical Logic. Springer-Verlag, Berlin 1985, 271-316.
- [5] Sacks, G. E., *长句模型 II*, 即将发表.

## 普遍自由模态逻辑

Syryha Chin-mu Yang
Department of Philosophy
National Taiwan University, 1, Sec. 4, Roosevelt Road
Taipei 10617, Taiwan
cmyang@ntu.edu.tw

本文的主要任务是提出一种普遍自由模态逻辑，即以普遍自由逻辑为基础系统的量化S5模态系统。我提出，要以可能世界语义学中具有S5模型的正规量化模态系统的公理，来对形而上学的模态概念（通常指必然性和可能性）进行启发性表征，需要两个形而上学预设：

- (i) 可能根本不存在任何事物；
- (ii) 存在依存对象，且对象可能存在于不同的可能世界中。¹

1 我在此并不打算对必然性和可能性的形而上学概念进行概念分析。我也不会提出某一标准或一些标准，来分类什么算作必然真理（或可能真理）。我的目标是将塔斯基关于语义真理概念（就一阶逻辑而言）的表征应用于某个正规量化模态系统，以便基于为构建的模态系统所设想的适当可能世界语义学，对真模态句子（即包含模态算子的句子）进行分类，从而表征模态真理。我希望这种启发性方法能对必然性和可能性的形而上学概念有所启发。

鉴于第一个预设，在构建适当的可能世界语义学时，值得注意的是，所考察的可能世界框架应当包含空域的可能世界。而在所设想的语义学中明确表达第二个预设的一个更直接的方式是，规定所使用的语言必须包含一组作为常量的名称，以及内含式de re构式。上述考虑表明，所期望的模态系统应当将某种版本的普遍自由逻辑作为其基础系统。然而，如果我们坚持基于塔斯基客体语义学的可能世界语义学，那么在所考察的本体论中接受空域的可能世界和依存对象，将会导致某些臭名昭著的语义弊端，即：名称作为刚性指称词（例如“\(\Box Fa\)”）和/或de re构式（例如 \(\forall x \Box Fx\)）的模态句子的不可理解性。因为一旦名称被解释为刚性指称词，其中一些名称在某些可能世界中可能没有指称对象；可以说，在那些世界中它们是空名称。因此，我们将无法确定在‘\(a\)’是空名称的世界中‘\(Fa\)’的真值，更不用说‘\(\Box Fa\)’的真值了。de re构式也会出现类似问题。需要在量化模态系统中对包含de re构式的句子的合法性和可理解性进行统一处理。

我将首先界定一些关于可接受的形而上学模态概念的预设，以说明：如果要在适当的可能世界语义学基础上构建所期望的量化模态系统，而该系统的结构由这些预设所诱导，那么所使用的语言将不可避免地包含名称作为刚性指称词的句子以及内含式de re构式的句子。显然，坚持塔斯基客体语义学，关于名称作为刚性指称词的模态句子可理解性的问题，其根源在于所谓的由接受依存对象名称所导致的真值缺口。我提出，可以通过提出一个构造规则来克服这一问题，该规则规定：除了“\(x = a\)”这种情境外，公式中不得出现名称，其中\(a\)表示可作为刚性指称词使用的名称可出现的位置。我进一步认为，所谓的内含式de re构式不可理解性，与接受依存对象的名称作为刚性指称词具有相同的起源。因此，出于同样的推理，为了保障内含式de re构式的合法性和可理解性，所需要的仅是为模态算子提出一个构造规则，该规则规定：除了“\(y = x\)”这种情境外，自由变量\(x\)不得出现在模态算子的作用域内，其中\(y\)受某个\(y\)-约束的全称/存在量词约束。在所提名称构造规则的支持下，我提出了一种普遍自由逻辑系统\(IQ\)，其中包含作为刚性指称词的名称。此外，将\(IQ\)作为所需的基础系统，可以构建一个带有所提模态算子构造规则的所期望的量化模态系统\(IQS5\)。这两个额外的构造规则不仅将使所期望模态系统中的de re构式合法化，而且还将保证每个句子在每个可能世界中都有确定的真值。最后，我将采用一项最近的提议，其中名称可以被视为恒常量词，并借助于名称的适当句法规则，名称的刚性可以被表述。通过对所提构造规则进行适当修改，可以构建一个名称作为恒常量词的所期望的量化模态系统。

### 1. 朴素形而上学模态概念与de re构式的若干预设

众所周知，一个模态系统可以从给定的逻辑系统（如命题演算）获得，方法是向语言中添加一些模态算子及其构造规则以生成模态公式/句子，然后用模态公式/句子作为公理以及针对给定模态算子的推理规则来补充基础系统。典型的模态算子是原始符号'□'；'□'的常规构造规则是：如果φ是一个公式，那么'□φ'也是一个公式。自20世纪20年代以来，大量模态系统都是以这种方式构建的。然而，人们对模态算子作用域内包含名称的句子以及内含式de re构式句子的可理解性存在疑虑，这使得大多数逻辑学家和哲学家不愿接受那些会接受依存对象的量化模态系统。²

2 在逻辑术语中，普遍认为形式为'∀xφ(x)'的模态表达式（其中∀xφ(x)是不含名称的非模态公式）被视为de dicto公式/句子，而形式为'∀x□φ(x)'的模态表达式被视为（内含式）de re公式/句子。但是，形式为'□φ(a)'的模态表达式（其中出现某个名称a但没有自由变量）究竟是de dicto句子还是de re句子，仍有争议。依我看，如果我们打算采用所使用的一阶语言的客体语义学，那么将'□φ(a)'视为de re句子似乎更具吸引力。因此，我将使用更一般的短语'de re构式'来指代内含式de re公式/句子以及模态算子作用域内包含名称的公式/句子。

目前，对模态算子最流行的语义处理或许是广泛接受的克里普克可能世界语义学，它假设一组可能世界W，然后主张(S1) □φ在世界w中为真当且仅当φ在每个可能世界w*中为真。（有时，会假设可能世界之间存在某种可达性关系。）诚然，基础一阶系统的语言可能包含一类作为刚性指称词的名称，其含义是：在给定诠释下，当一个对象被指派给一个名称为



其语义值，该名称在每个可能世界中都将始终采用同一个对象作为其语义值。现在，当或然对象被纳入可能世界的论域时，一个名称，比如说 \(a\)，在某些可能世界中可能成为空名称，在这些世界中 \(a\) 的所谓语义值不存在。在这种情况下，若遵循底层系统的塔斯基对象语义学，我们将无法确定在这样的世界中形式为 \(\varphi(a)\) 的句子的真值，而对 \(\Box \varphi(a)\) 的可理解解释将变得有问题。

鑒于名称作为刚性指称词的模态句子似乎难以理解，不带名称地表述量化模态系统是一种自然倾向。尽管如此，关于量入 \(de \ re\) 构式的可理解性的一个更离奇的问题，已经威胁到接受或然对象于所需可能世界论域的量化模态系统的合法性。因为此类句子，比如说 \(\forall x \Box \varphi(x)\)，的真值条件要求：在实际世界中被指派为 \(x\) 的语义值的任何对象，必须在每个可能世界中满足谓词 \(\varphi(x)\)。同样，我们无法确定 \(\varphi(x)\) 是否在 \(x\) 的语义值不存在的世界中得到满足，更不用说，关于模态谓词 \(\Box \varphi(x)\) 得到满足的讨论将变得有问题。一个可能的解决方案是摒弃所有带有量入 \(de \ re\) 构式的模态句子，或者将它们归约为其他可理解的公式，比如说 \(de \ dicto\) 公式。

当然，我们可以构建一个不带名称作为刚性指称词和量入 \(de \ re\) 构式的某个量化模态系统。但是，尚不清楚如何为已建立的模态系统构建一个适当的语义学，以便上述形而上学预设能在被解释的语言中明确展示。本文的主要关切是论证：接受空名称和量入 \(de \ re\) 构式所引起的语义问题可以在句法层面上得到处理。我展示了如何做到这一点，然后构建一个具有适当可能世界语义学的模态系统。

让我们从形而上学模态概念的一些天真预设开始：³

³本文的主要关切在于对 \(de \ re\) 构式的令人满意的处理，因此我不会就各种模态系统中哪一个是形而上学模态理论最具吸引力的系统这一问题进行深入讨论。我也不会陷入关于这些预设是否正确的争论。我心中仅仅是想展示构建一个量化模态系统的可能性，使得在预期解释下的模态定理可以完全符合一种可接受的形而上学模态概念，这种概念在一定

- (M1) 必然性和可能性是模态，可以归属于事物；
- (M2) 存在或然对象；
- (M3) 关于不存在者，除了他们不存在这一事实之外，无可言说；
- (M4) 一切都存在，但也可能什么都不存在。

让我们进一步假设，不再赘述，命题模态系统 S5 的可能世界框架（不带可达关系，或假定等价关系），即 S5-模型，是形而上学模态理论最具吸引力的模型。现在，为了捕捉我们期望的形而上学预设，期望的量化模态系统所需的可能世界将满足以下条件：

- (P1) 在不同的可能世界之间存在跨世界同一关系，因为这将允许我们将某一可能性或必然性归属于给定的、指定的或不确定的对象。
- (P2) 某些对象可能在某些世界中存在，但在其他世界中可能不存在。
- (P3) 一个可能世界关于不存在者不展示任何内容，除了他们不存在这一事实。
- (P4) 存在一个可能世界，其中什么都不存在，即，包含空论域的可能世界被包括在内。

为求简洁，让我们称具有上述属性的一类可能世界为罗素框架（可能世界框架）。鑒于 (P1)，我认为，表达给定指定对象在可能世界之间的跨世界同一关系的一种天真而直观的方法，以便能够明确地表述对某一特定对象的可能性或必然性的归属，是诉诸使用中的名称的刚性。使用“刚性指称词”表示：一旦一个名称在某个世界（通常是实际世界）中具有一个固定解释的对象，它就会在所有其他世界中将同一个对象作为其所谓的语义值。相应地，使用中的语言将包含一类原始符号 a, b, c, ...（作为名称）。并且结合 (P2)、(P3) 和 (P4)，当一个名称的所谓语义值在一个世界中不存在时，该名称在该世界中就成为一个空名称。现在，为了使量化模态系统接受空名称和空论域，底层系统在性质上必须是一个普遍自由逻辑系统，即一个自由逻辑系统，同时也是一个包容逻辑系统。如果底层系统句子的真值条件要以塔斯基的满足概念来表征，我们将不可避免地遇到由使用可能为空名称的名称作为刚性指称词所引起的臭名昭著的真值缺口问题。预设 (M3) 和 (P3) 表明，在经典对象语义学中，包含空名称的句子可能没有令人满意的解释；标准可能世界语义学的崩溃将随之立即发生。因为，鉴于句子 \(\varphi(a)\) 在某些可能世界中可能没有真值，我们如何能确定模态句子 \(\square \varphi(a)\) 的真值呢？

类似地，只要我们希望将某一可能性或必然性归属于未指定的/不确定的对象，就需要量入 \(de \ re\) 构式。在量化的塔斯基对象解释和标准克里普克可能世界语义学下，形式为 "\(\exists x \square \varphi(x)\)" 的 \(de \ re\) 句子的真值条件要求：在实际世界中存在一个对象，作为 \(x\) 的语义值，该对象在每个世界中都满足谓词 \(\varphi(x)\)。更具体地说，当一个模态算子处于关于某个变量 \(x\) 的 \(x\)-约束量词的范围内，并且一旦一个个体在实际世界中被指派为 \(x\) 的语义值，那么该变量就会成为一个刚性指称词。因为，在给定模态算子范围内的同一变量的出现，将在相关可能世界中采用同一个对象作为其语义值。\(^4\) 模态算子范围内变量的所谓刚性，使得基于罗素框架的预期语义学下，量入 \(de \ re\) 构式似乎难以理解。许多哲学家已建议将此类公式从模态系统中驱逐出去。但是，量入 \(de \ re\) 构式可替代吗？直觉上，鉴于模态算子范围内变量的刚性，量入 \(de \ re\) 句子可以用来表述相关世界中同一未指定对象所发生的一切。我们可以找到

\(^4\)Bostock ((1988), p.347) 恰当地指出：“单一解释将把绑定到同一量词的变量的每一次出现都视为指称同一个对象。因此，如果变量的某些相关出现位于嵌入模态算子的范围内，那么该变量的特定解释将把它视为在嵌入算子所引入的所有进一步世界中指称同一个对象。”





若没有在 de re 构式中进行内含量化，未指定/不确定对象的跨世界同一性就无法在一阶语言中表述。也就是说，出现在 de re 语境中的变量的刚性使我们能够谈论同一个对象，尽管是不确定地谈论，而无需使用名称。没有任何 de dicto 构式能实现这一功能。在向不确定对象归属形而上模态时，在 de re 构式中进行内含量化是不可或缺的。例如，普通模态陈述

(1) 一切实际上是 F 的东西，必然是 G。

将不存在恰当的 de dicto 表述。

但是，诚然，如果考虑到 (M2) 和 (M4)，进而 (P2) 和 (P4)，谈论包含在 de re 构式中进行内含量化的模态句子（例如 ∃x □φ(x)）将变得不可理解。因为接受或然对象意味着，被赋予为某个变量 x 语义值的给定对象可能在某些世界（比如 w1）中不存在，以至于我们无法确定 φ(x) 是否在 w1 中得到满足。相应地，∀x □φ(x) 的真值确定将相当棘手。问题的核心在于：在 de re 构式中进行内含量化真的不可理解吗？如果不是，我们还能对它们做什么呢？对于那些将 (M1)-(M4) 作为可接受的形而上模态概念预设的人来说，使 de re 构式可理解首先仍然是一项哲学工作。

### 2. de re 构式的句法处理

在过去几十年中，已提出过若干对含空名称句子进行令人满意的语义处理的尝试，例如诉诸三值语义学、内/外域语义学、基于超估算概念的自由语义学，或基于虚假原则的自由语义学。有人试图采用量化的替代诠释，而非塔斯基的对象语义学。然而，它们看起来都不太有希望。我这里无意逐一论述它们各自的优劣。相反，我将提出一种关于以刚性指称词形式出现的名称的句子的合法性和可理解性的句法处理，随后将展示如何将这种处理扩展到包含在 de re 构式中进行内含量化的句子，在所期望的量化模态系统中。

在句法层面处理由使用空名称引起的真值缺口的尝试绝非新鲜事。事实上，这种方法源于罗素-奎因对名称的摒弃，根据这一观点，人们总可以在逻辑理论中不使用名称，而不会丧失预期理论的本体论承诺。奎因（(1951), vi）声称，这“是一种简化理论并有助于澄清本体论考量的方式”。然而，没有名称的逻辑理论可能缺乏针对特定对象的名称刚性所需的指称机制，而该机制将使我们能够在每个可能世界中指称同一个特定对象。当然，我们可以，如奎因所建议的，通过引入一个谓词，比如说‘与苏格拉底同一’或‘苏格拉底化’，来指定或选取一个唯一对象，普通话语中某个名称（如‘苏格拉底’）本应指称该对象，然后以这样的方式规定其外延，使得所讨论的谓词仅对正在考察的那个对象为真。然而，这种对名称的替代不仅显得冗余，而且显得笨拙。当考虑模态句子时，情况会变得更糟。值得注意的是，期望的跨世界同一性关系可以借助名称的刚性被明确表达。这使我们能够谈论同一个特定对象的可能性或必然性。这是用谓词替代名称所无法提供的功能，无论这种替代看起来多么合适。

人们可能会发现，并非所有关于某个世界而包含空名称的句子在该世界中都不能具有确定的真值。考虑到 (M3) 和 (P3)，如果我们采用名称刚性的修正强义，即名称在每个可能世界中都采纳同一个对象作为其语义值，那么所有存在断言，即使涉及名称，在每个可能世界中都有确定的真值，因为每个可能世界都有一个固定域。牢记这一点，一些自由逻辑学者建议，为了确保含名称句子（比如 \(Fa\)）的合法性，所需要做的只是添加相关的存在断言，比如说 ‘\(\exists x = x\)’ 或 ‘\(E!a\)’（读作‘a 存在’）。借助这种形式的句子，我们可以通过对 \(\forall x Fx\) 应用实例化，并结合额外前提 ‘\(\exists x = x\)’ 或 ‘\(E!a\)’，合法地推导出 \(Fa\)。

不可争辩的是，含名称的句子在所有相关存在断言都为真的世界中会有确定的真值。但是，当这些存在断言中的任何一个为假时，臭名昭著的真值缺口就会再次抬头。因为，鉴于 ‘\(\exists x = x\)’ 在世界 \(w\) 中为假，\(Fa\) 在 \(w\) 中的真值再次变得有问题。这表明，添加额外的存在断言不足以确保每个含名称的句子在每个世界中都有真值。需要一种更有前景、更有效的方法。

虽然引入额外的存在断言不能从自由逻辑系统中消除所有无真值的句子，但这种方法确实为寻找更有效的方式来处理由接受空名称引起的真值缺口问题指明了方向。牢记所有存在断言及其同类句子，尽管包含名称，但在每个世界中仍有确定的真值，正如 (P3) 所暗示的那样，我们可以保留所使用语言中的名称，但将其出现严格限制在这种类型的语境中。更具体地说，名称只能出现在存在断言中。为了简洁起见，让我们假设所使用的语言只包含一种表达存在断言的表达式，即形式为 '$x = \tau$' 的公式，其中 $\tau$ 是一个项，$x$ 是一个已经被 x-约束的全称/存在量化词所约束的变量，除此之外别无他物。5 显然，任何形式为 $\forall xx = a$ 或 $\exists xx = a$ 的句子，无论名称 $a$ 的指称对象是否存在，在每个世界中都有确定的真值。因此，为了确保不出现由接受空名称引起的真值缺口，所需要做的只是为名称提出一条构成规则，该规则规定名称 $a$ 只能专门出现在 '$x = a$' 的语境中。有了这一限制，由使用名称作为刚性指称词引起的真值缺口将自动消失。此外，在带有这一构成规则的所期望的量化模态系统中，所有形式为 $\square \varphi(a_1, ..., a_n)$ 的 de re 句子在每个世界中都将有确定的真值。

就所期望的量化模态系统而言，我们仍需处理在 de re 中进行内含量化的可理解性问题。在过去几十年中，已提出过若干尝试。正如 Kit Fine 和 David Kaplan 所建议的，一个简单的解决方案是将每个 de re 构式归约为逻辑等价的 de dicto 对应句。然而，没有有效的方法可以将每个 de re 句子改写为 de dicto 句子，也不能将每个 de re 句子归约为 de dicto 句子。（参见 Hughes 和 Cresswell (1984)，第 68 页。）确实，可以向模态系统引入额外公理，以将一些 de re 句子归约或翻译为 de dicto 句子，例如著名的巴坎公式及其

5 请注意，自然语言大体上可能包含多种表达存在断言的短语。例如，在英语中，我们有 'exist'、'lives' 等等动词，以及 'existent'、'non-existent'、'identical with' 等形容词，而许多自由逻辑学者倾向于向所使用的语言中添加一个逻辑常量 'E!'，以形成形式为 'E!\(\alpha\)' 的句子，对于任何项 \(\alpha\)，读作 '\(\alpha\) 存在'。人们观察到，在带有同一符号 '=' 的语言中，这样的常量是多余的，因为在量化的对象诠释下，存在断言 'E!\(\alpha\)' 可以语境地用 '\(\exists xx = \alpha\)' 来定义。




逆命题，即，

(BF) \(\forall x \Box \varphi(x) \rightarrow \Box \forall x \varphi(x)\)

(CBF) \(\Box \forall x \varphi(x) \rightarrow \forall x \Box \varphi(x)\)

然而，为(BF)提供适当语义学所需的本体论假设，与我们关于形而上学模态的天真观念并不完全一致，因为后者要求一切事物在每个世界中都存在。也就是说，所有世界都有完全相同的域。但这将与我们的预设(M2)和(M4)相矛盾。此外，在句法上，*客体内*结构绝非仅仅是某些*言说内*对应物的伪形式的重新表述；它们抗拒被归约为相应的*言说内*对应物。有趣的是，某些量入的*客体内*句子可以在罗素框架上得到全面解释，例如，

(2) \(\forall x \Box [ (\exists y y=x \vee \neg \exists y y=x) ]\).

但是，为什么对于量入的*客体内*句子来说，一般来说，一个可理解的解释似乎无法实现？奎因正确地指出，一般来说，*客体内*句子的不可理解性根植于对象满足性的不适用性。尽管如此，不适用性并不在于替换的失败，正如奎因强烈主张的那样。相反，它源于对或然对象的接受。如前所述，要使形式为'\(\exists x \Box Fx\)'的量入的*客体内*句子为真，实际世界中应存在一个对象，使得同一个对象在每个世界中都满足给定模态算子范围内的给定谓词。由于罗素框架接受或然对象，分配给变量x作为其语义值（关于实际世界）的对象（在实际世界中）可能在某些其他世界中不存在，因此在这样一个不同的世界中，我们无法确定该对象是否会满足模态算子范围内的相关谓词，而该模态算子又位于某个x约束量词的范围内。因此，量入的*客体内*句子不可理解的根源，恰恰与使用空名称所导致的真值间隙的根源完全相同。也就是说，将对象满足性应用于量入的*客体内*结构的困难，恰恰与将对象满足性概念应用于带有空名称的句子的不可理解性完全相同。因此，引导我们在句法层面上为使用空名称所导致的真值间隙找到根本解决办法的基本思想，同样适用于处理量入的*客体内*结构的问题。更具体地说，正如我们将名称a的使用限制于上下文'x = a'可以避免使用空名称导致的真值间隙的出现一样，我们可以为模态算子提出一个构成规则，规定除了上下文'y = x'之外，模态算子范围内不得有变量x的自由出现。有了这一限制，所使用的语言将包含某些可以在罗素框架上得到可理解解释的量入的*客体内*结构。

总而言之，为了保证对象满足性概念在量化模态系统中适用于*客体内*结构，我们需要：一条关于名称使用的构成规则，规定名称a只能出现在上下文'y = a'中；以及第二条构成规则，规定除了上下文'y = x'之外，模态算子范围内不得出现自由变量x，其中y是模态算子范围内某个不同变量的约束出现。有了这两条构成规则，所使用的语言可以包含作为刚性指称词的名称和量入的*客体内*结构，但每个句子都可以在底层系统的Tarskian对象语义学以及所希望的量化模态系统的标准Kripke可能世界语义学上得到可理解的解释。因此，量化模态系统中*客体内*结构的合法性和可理解性这两个持久性问题可以以非常相似的方式得到解决。在下文中，我将通过构建一个所希望的量化模态系统来证明这些处理在形式上是充分的。但首先，需要介绍所需的底层系统。

### 3. 底层系统IQ：带有刚性指称词的普遍自由逻辑系统

我们现在准备好介绍所需的底层系统，这一系统在性质上是普遍自由逻辑，称为系统IQ。

### (A) 语言

IQ的语言具有一个字母表，包括以下类别的原始符号：名称字母a, b, c, ...，变量x, y, z, ...，谓词字母F, G, H, P, ...，同一性符号'≡'，逻辑算子¬, →, ∀，以及辅助符号'(', ')'。所有名称和变量都是项；我们使用希腊小写字母τ, τ1, τ2, ...作为项的一般符号。（其他常用的逻辑算子∧, ∨和∃可以以通常的方式引入。）

原子公式。IQ的原子公式是由以下构成规则给出的形式的字符串：

- (i) 对于任何变量x，任何项τ，'x = τ'是一个原子公式；
- (ii) 对于除'='以外的任何n位谓词P，以及任何变量x1, ..., xn，'Px1 ... xn'是一个原子公式。

### 公式

IQ的公式定义如下：

- (iii) 一个原子公式是一个公式；
- (iv) 如果\(\phi\)和\(\psi\)是公式，那么\(\phi, (\phi \to \psi)\)和\(\forall x\phi\)也是公式。
- (v) 一个符号序列只有在可以通过有限次应用(i)-(iv)来证明时，才算作一个公式。

构成规则(i)和(ii)共同规定，名称\(a\)只能出现在上下文\(x = a\)中。为了使所希望的模态系统更加自然，我假设底层系统专门处理*合理公式*，即既不包含空虚量词也不包含多重量词约束的公式类型。\(^6\)

### (B) 基本语义学

我们打算建立的语义学将基于可能世界的罗素框架的S5模型，该模型满足要求(P1)–(P4)。假设一个可能世界的罗素框架。更具体地说，一个罗素框架是一个复合体\(\langle W, \mathcal{D}, \mathcal{I} \rangle\)，其中W是世界的非空集合，\(\mathcal{D}\)是一个函数，为W中的每个世界\(w\)分配一个集合\(D_w\)，\(\mathcal{I}\)是一个函数，为W中的每个世界w分配一个解释函数\(I_w\)。更精确地说，世界w的语义结构可以理解为一个有序对\(\langle D_w, I_w \rangle\)，其中\(D_w\)作为w的所需域，是存在于w中的对象的集合，而\(I_w\)是在世界w中所使用语言的拟议解释。\(^7\) 特别是，\(I_w\)将从所有可能世界中存在的所有对象的类（即\(\bigcup_{w \in W} D_w\)）中为每个名称\(a_i\)分配一个唯一对象，比如说\(a_i\)，作为其在w中的语义值（即其指称），并为每个n位谓词字母分配一个在\(D_w\)上的n元关系。\(^8\) 为了通过名称的刚性来表达所需的跨世界同一性，我们规定(RN) \(I_w(a) = I_u(a)\)，对于每个名称a，以及W中的每个w和u。请注意，\(I_w(a)\)可能不在域\(D_w\)中，因为一旦给定世界中的某个对象，比如说a，在该世界中被分配给名称a作为其语义值，那么该对象将在所有其他世界中作为其语义值。

6 此处使用的“合理公式”一词是由David Bostock在1993年三学期于牛津大学关于演绎逻辑要素的讲座中提出的。

由于接受或然对象并且包含空域的世界，罗素世界的域不需要满足以下任何条件：(a) 罗素框架中每一对世界w和u的\(D_w = D_u\)；(b) 罗素框架中任何世界w的\(D_w \neq \emptyset\)。

8 为了简单起见，这里我排除了为名称a分配一个纯粹的仅可能对象（即不存在于任何可能世界中的对象）的可能性。我也不坚持认为只有实际事物（即存在于实际世界中的对象）才能有名称。



对于每个非空世界 w，Iw 将为每个 n 位谓词分配 Dw 中对象的 n 元组集合。给定在名称和谓词字母上建立的 Iw，一个世界（具有非空域）中不含空名称的句子的真值可以由标准塔斯基客体语义处理完全确定（例如 Chang and Keisler (1991)）。包含某些空名称的句子的真值确定在我们提出的语义中不会造成问题，因为空名称 ai 只能出现在 'x = ai' 的上下文中，其中变量 x 在某个量词的范围内。现在，鉴于 ai 的拟议语义值 ai 在所调查的世界 w 中不存在，'x = ai' 在 w 中在任何使用的变量赋值下都将为假。这将消除由使用空名称引起的真值间隙的威胁。

剩下的就是展示如何确定空域可能世界（称为 w0）中句子的真值。回顾预设（M3）——除了不存在之外，非存在者不会发生任何事情，一个空域可能世界除了没有任何东西存在之外，不会显示任何关于任何事物的信息。由此可知，在 w0 中没有非平凡的谓词字母解释可用。我们所能做的最好就是将空集作为每个谓词字母在 w0 中的语义值进行平凡赋值。当每个谓词字母都被赋予空集作为其外延时，询问给定的名称解释或任何变量赋值是否会在 w0 中满足某个公式（例如 'Fx'）将毫无意义。然而，就确定 w0 中句子的真值而言，有一个广泛接受的惯例可用。即，以存在量词开头的句子在 w0 中将被视为不为真，因为没有什么可以说能满足给定存在量词范围内紧随其后的公式。相比之下，通过量词的互定性，以全称量词开头的句子在 w0 中将为真。

### (C) 公理图式和推理规则

IQ 的完备公理集由以下公理图式表征：

- (A1) ∀xφ，其中 φ 为 CPC-重言式公式。
- (A2) ∀x(∀x(φ → ψ) → (∀xφ → ∀xψ))，如果 x 在 φ 和 ψ 中都自由出现。
- (A3) ∀x(∀x(φ → ψ) → (φ → ∀xψ))，如果 x 在 ψ 中自由出现但在 φ 中不自由出现。
- (A4) ∀x¬¬∀y = x，其中 y 与 x 不同。
- (A5) \(\forall \mathbf{x} (y = \tau \to (\varphi \to \varphi(y/\tau)))\)，其中 \(\tau\) 是一个项，\(\varphi(y/\tau)\) 是由 \(\varphi\) 通过用 \(\tau\) 替换 \(y\)（如果在语法上合法，在 \(\varphi\) 的零个或多个位置）得到的。

IQ 所需的唯一推理规则是熟悉的 (MP)：

- (MP) 从 \(\varphi\) 和 \((\varphi \to \psi)\)，可以推导出 \(\psi\)。

表达式 \(\forall \mathbf{x} \varphi'\) 将代表 \(\varphi\) 的闭包；而 CPC-重言式公式是指形式与经典命题演算中的重言式完全相同的公式。公式的推导、从一组假设出发的公式推导以及定理的概念将以通常的方式定义。

这完成了普遍自由逻辑 IQ 的形式化。可靠性定理，即 IQ 的每个合理句子若为定理，则在罗素框架上有效，可以轻松证明。因为有一个简单的例程可以检查 (A1)-(A5) 的所有实例在每个世界中都成立；并且正如 Quine 在《数理逻辑》第一版中所示（另见 Halperin (1953)），(MP) 在没有定理是开放公式的一阶系统中保持有效性。此外，采用 Halperin 的思想和方法（Halperin (1953)），可以证明 IQ 的完备性。9

9 我已经进行了 IQ 的完整语义和完备性的正式证明，包含所有细节，结果证明出乎意料地冗长。

IQ 与其他已确立的自由逻辑系统之间存在一些有趣的联系，例如 van Fraassen 的 IF (1966)、Meyer 和 Lambert 的 FQ (1968) 以及 Leblanc 的 LQ (1968)。van Fraassen 的 IF 是通过在 Quine 的 IML (Quine, (1954)) 中添加两个通常的恒等公理而得到的。如果我们从所使用的语言中排除名称，那么 IQ 实质上是 IF 的子系统。Meyer 和 Lambert 的 FQ 除了我们的 (A1)-(A3) 和 (MP) 之外，还包括另外三个公理图式，即 (Gen)、(FQ1) 和 \(\forall x E!x'\)（它断言一切事物都存在，因此实质上等同于我们的 (A4））。有趣的是，FQ 是一个没有恒等的系统，并且它采用了 Halperin-Quinean 语义处理空域中空量词的情况，即在给定句子前加上任何空量词所得到的句子的真值将保持与原句相同。Leblanc 建议，如果我们向 FQ 添加恒等谓词，并采用 Mostowski (1951) 对空域中空量词的语义处理，那么我们就可以得到一种普遍自由逻辑 LQ，在他看来，这应该被视为“迄今为止提出的最令人满意的自由逻辑（不含个体常项）”。更具体地说，LQ 除了我们的 (A1)、(A4) 和 (A5) 之外，还包含以下三个公理图式：

- (ML2*) ∀x(∀x(φ → ψ) → (∀xφ → ∀xψ))，其中 x 在 ψ 中自由出现，
- (ML3*) ∀x(∀x(φ ↔ ψ))，如果 x 不在 φ 中出现，
- (A8) x = x，

以及两个推理规则 (MP) 和 (Gen)。(ML2*) 实质上对应于我们的 (A2)，区别在于即使 φ 中没有 x 的自由出现，它也接受 ∀x∀x；而 (ML3*) 和 (Gen) 只要只考虑合理名称就是多余的。与此同时，(A8) 的闭包，即 ∀xx = x，在 IQ 中可推导。因此，IQ 与 LQ 有着非常密切的亲缘关系。尽管如此，IQ 与 LQ 存在一个相当显著的区别：它将名称视为刚性指称词。特别是，当 IQ 作为所希望的量化模态系统的底层系统时，将名称用作或然对象的刚性指称词将使我们能够合法地讨论将可能性/必然性归因于指定对象，而不必受到形式为 □φ(α1,..., αn) 的 de re 句子看似难以理解的解释的约束。在接受名称并考虑到罗素框架构建的本体论含义的情况下，系统 IQ 比其他现有的普遍自由逻辑系统更令人满意和自然。

### 4. 带有刚性指称词的量化模态系统：一种自然模态系统 IQS5

将 IQ 作为所需的底层系统，并在拟议的 de re 构造量化处理的帮助下，我们可以进一步形式化一种量化模态系统 IQS5。

### (A) 语言

所使用的语言是 IQ 语言的扩展，通过在其字母表中添加模态算子 '□' 以及针对 '□' 的额外形成规则：

- (□) 如果 φ 是一个公式，且除了 '= x' 的上下文外，其中没有变量的自由出现，那么 '□φ' 是一个公式。

通常的可能性模态算子 '◇' 可以引入所使用的语言，拟议的 '□' 形成规则也适用于模态算子 '◇'。模态算子的范围概念将以通常的方式定义。

### (B) 语义

IQS5 的语义将基于可能世界的罗素框架的 S5-模型建立，并将继承底层系统 IQ 的基础语义。因此，我们需要一些针对 '□' 的适当语义规则。考虑两种情况。

情况 1 φ 是一个句子。那么我们将为 '□φ' 有一个简单的语义规则：

> (□s)：当 φ 本身是一个句子时，对于任何世界 w，w ⊨ □φ 当且仅当对于每个世界 w*，w* ⊨ φ。

情况 2 φ 是一个带有 x1, ..., xn 中变量自由出现的开放公式。

当模态算子位于关于变量 x 的 x-约束量词的范围内，且其中一些自由出现位于给定模态算子的范围内时，一旦在给定世界中将某个个体赋予 x 作为其语义值，该变量就会成为刚性指称词，因为给定模态算子范围内同一变量的出现将在所有相关可能世界中采用同一个对象作为其语义值。现在，考虑公式 '□Fx'，其中 F 为一元谓词字母。在讨论世界 w 中某个赋值 ζ 下 '□Fx' 的满足性时，要求一旦 ζ 在 w 中将某个对象（例如 a(x)）赋予 x 作为其在 w 中的语义值，模态算子范围内 x 的每个自由出现都将在每个相关可能世界 w* 中采用 a(x) 作为其拟议语义值，无论 a(x) 是否存在于 w* 中。为简化起见，我将使用符号 '[a(x1), ..., a(xn)]' 来表示对变量 x1, ..., xn 的赋值，这些变量在所调查的公式中有一些自由出现。这足以表明，当 φ 是带有 x1, ..., xn 中变量自由出现的开放公式时，要断言公式 '□φ' 在世界 w 中由赋值 [a(x1), ..., a(xn)] 下的某个 n 元组满足，就要求每个变量 xi（1 ≤ i ≤ n）在每个相关可能世界 w* 中都采用 a(xi) 作为其语义值。更一般地，我们有以下语义规则：

> (□f)：当 φ 是带有 x1, ..., xn 中变量自由出现的开放公式时，对于任何世界 w，w ⊨ □φ[a(x1), ..., a(xn)] 当且仅当对于每个非空世界 w*，w* ⊨ φ[a(x1), ..., a(xn)]，其中 [a(x1), ..., a(xn)] 代表一个指定的赋值，该赋值在 w 及每个相关可能世界 w* 中分别将 a(x1), ..., a(xn) 赋予 x1, ..., xn 作为其语义值。10

10 当我们考虑在世界（例如 w）中某个给定赋值下带有自由变量出现的给定模态公式（例如 □φ(x1, ..., xn)）的满足性时（即 w ⊨ □φ[a(x1), ..., a(xn)]），我们可以假设 a(x1), ..., a(xn) 是存在于 w 中的对象，但其中一些可能不存在于某些相关可能世界 u 中。但请注意，在谈论

句子“φ在w中为真”的刻画，以及有效性概念的刻画，将以通常的方式定义。

根据所提议的语义规则，带有关于对象的构式中的量化入句可以得到合法解释。例如，假设φ是一个非模态开放公式，其中xi有自由出现，且在x1, ..., xi-1, xi+1, ..., xn中有一些约束变量。那么显然，w0 |= ∀xi □ φ，按照我们关于在空域可能世界中带有全称量词前缀的句子的真值约定。并且对于每个非空世界w，

- (t) w |= ∀xi □ φ 当且仅当 w |= □ φ[a(x1), ..., a(xi-1), a(xi), a(xi+1), ..., a(xn)]，对于Dw中每个对象a(xi)，作为w中每个赋值下xi的语义值，并且 w |= □ φ[a(x1), ..., a(xi-1), a(xi), a(xi+1), ..., a(xn)]，对于Dw中某个指定的a(xi)，作为w中某个特定赋值下xi的值，当且仅当 w' |= φ[a(x1), ..., a(xi-1), a(xi), a(xi+1), ..., a(xn)]，其中[a(x1), ..., a(xi-1), a(xi), a(xi+1), ..., a(xn)]代表一些或所有相关赋值，在这些赋值中a(x1), ..., a(xi-1), a(xi), a(xi+1), ..., a(xn)分别被提议为x1, ..., xi-1, xi, xi+1, ..., xn的语义值。（这里‘a(xi) in w’和‘a(xi) in w’表示xi将在两个不同的世界w和w’中被赋予相同的语义值。）

结合将名称作为刚性指称词使用的构成规则，我们可以得到一个模态系统，其中所有关于对象的句子在任何Russell世界中都有确定的真值。这完成了系统IQS5的语义。

### (C) 公理图式和推理规则

鉴于Russell框架的构建（其预设了命题模态逻辑S5的S5模型的构建），系统IQS5包括以下公理图式：

- (A1) IQ的每个定理都是一个公理；
- (A2) S5-同语式公式的闭包是一个公理。

推理规则是肯定前件（MP）、必然化（Nec）和概化（Gen）。

- (MP) 从\((\varphi \to \psi)\)和\(\varphi\)中，\(\psi\)得出。
- (Nec) 如果\(\varphi\)是定理，那么\(\square \varphi\)也是。
- (Gen) 如果\(\varphi(a)\)是定理，其中\(a\)是一个名称，那么\(\forall x \varphi(x)\)也是定理，其中\(\varphi\)中所有出现的\(a\)都被替换为\(x\)的自由出现。

这需要进一步解释。显然，通过将IQ作为其基础系统，IQS5保留了IQ中的所有公理图式和推理规则。并且Russell框架的构建预设了命题模态系统S5的S5模型，该系统除了包含经典命题演算的所有同语式和(Nec)——模态算子“\(\square\)”的推理规则外，还包含以下三个特征公理图式：

- (K) \(\square(\varphi \to \psi) \to (\square \varphi \to \square \psi)\)。
- (T) \(\square \varphi \to \varphi\)。
- (E) \(\Diamond \varphi \to \square \Diamond \varphi\)。

因此，将(K)、(T)和(E)作为所需的公理图式是自然而然的。显然，通过在IQ语言的句子与命题模态系统S5的模态定理中的命题字母之间应用某个指定的替换方案，得到的模态句子在Russell框架上仍然有效。模仿CPC-同语式公式的定义，我们可以这样获得的模态句子称为S5-同语式句子，然后我们可以声称：

- (A6*) S5-同语式句子是一个定理。

值得注意的是，(A6*)的所有实例都是关于言说的句子。但直觉上，一些包含关于对象的构式的量化入的模态句子也可以作为定理，因为它们在Russell框架上似乎有效，例如

```
(3) \(\forall x(\Box \exists y y = x \to \Box \exists y y = x)\).
```

鉴于(A6*)，获得像(3)这样的关于对象的定理的最直观方法是扩展(A6*)，以便我们可以将合适的替换方案应用于开放公式，然后以这种方式得到的模态公式的闭包可以被视为定理。也就是说，提出以下公理图式：

- (A6) 一个S5-同语式公式的闭包是一个定理，

其中，S5-同语式公式是通过将使用语言中的公理一致地替换为S5模态定理中的每个命题字母而得到的。显然，(A6*)仅仅是(A6)的一个特例。尽管如此，(A6)不足以生成所有看似有效的模态句子，例如

- (4) \(\forall x \square y(y = x \rightarrow (Fy \vee \neg Fy))\)。

获得此类定理的一个有吸引力的方法是采用著名的Barcan公式的逆命题，\(\square \forall x \varphi(x) \rightarrow \forall x \square \varphi(x)\)，作为公理图式。在我们的语言中，这可以重述为：

- (CBF*) \(\square \forall x \varphi(x) \rightarrow \forall x \square \varphi(x)\)，通过将\(y\)替换为所有出现的\(x\)。

由于\(\forall x(Fx \vee \neg Fx)\)和\(\square \forall x(Fx \vee \neg Fx)\)是定理，通过应用(MP)，从(CBF*)的一个实例中，(4)得出。因此，将(CBF*)作为所需的公理图式很有诱惑力。然而，这种方法是多余的。它表明，要通过应用(CBF*)获得一个关于对象的量化入定理，必须展示一个形式为\(\square \forall x \varphi(x)'\)的定理，而这反过来又要求\(\forall x \varphi(x)'\)已经是一个定理。换句话说，要保证实际世界中的每个事物都具有某种必然属性，就必须确保每个世界中的每个事物都具有该属性。更直接的方法是直接从以下内容获得像(4)这样的关于对象的定理：

- (5) \(\square \forall y(y = a \rightarrow (Fy \vee \neg Fy))\)，

通过应用(Gen)。因为在经典逻辑中，获得形式为\(\forall x \varphi(x)\)的定理的一个简单方法是将(Gen)——概化规则——应用于\(\varphi(a)'\)，前提是\(a\)是一个开放解释的名称字母。这表明保留(Gen)就足够了。这完成了我们对模态系统IQS5的讨论。IQ和命题模态系统S5的可靠性足以表明，在Russell框架上建立的可能世界语义中，IQS5的所有公理图式实例都是有效的，且推理规则显然保持有效性。系统IQS5的完备性更为复杂，我将不进行正式证明。由于IQS5包含将名称作为或然对象的刚性指称词以及关于对象的构式中的量化入的定理，并且由于假设的Russell框架满足预设(M1) - (M4)，该系统可以被视迄今为止提出的最令人满意的形而上模态自然理论。

### 5. 常量量词名称的模态系统

也许，提出所提议的构成规则以将名称的使用限制在句法层面的'= a'语境中，无非是将表达式'= a'伪装成谓语“与名为a的某物相同”，或类似的东西。此外，名称的刚性永远无法明确表述；名称应被视为刚性指称词这一事实仅仅源于某些*临时*语义约定。没有这样的语义约定，就无法确保我们可以用'$\Box \varphi(a)$'来谈论每个可能世界中名称a所指称的同一个对象。那么，$\Box \varphi(a)$的真理就无法表述对该特定对象的某种必然性的归属。作为回应，在我看来，我们所能做的最好的就是诉诸如下形式的句子：

(6) $\forall x(x = a \rightarrow \Box \forall y(y = x \rightarrow \varphi(y)))$，

或类似的句子。但显然，我们无法排除这样的可能性：形式为$\Box \varphi(a)$的句子中的名称a可能不会在每个世界中都取相同的对象作为其语义值。

我最近提出了一种关于名称意义的新弗雷格式解释，根据该解释，名称可以被视为一种特殊的量词，即常量量词。11 我曾论证，名称的主要用法是与谓语相关联；名称不会单独出现。当一个名称（例如a）与不同的谓语（例如F和G）相关联以形成句子Fa和Ga时，在单一解释下Fa和Ga的真理表明这两个谓语是关于同一个对象的谓语，即a的语义值。这意味着将名称a与不同的谓语相关联可以理解为：使用同一个名称就是对不同的谓语进行量化，使它们成为同一个对象的谓语。我称这种对谓语的量化为*常量量化*，其含义是：一旦一个唯一对象与一个作为量词的名称相关联，那么绑定到该名称的任何变量都将始终取相同的对象作为其语义值。我还进一步提出了在一阶语言中用作量词的名称的构成规则：如果$\varphi(x)$是一个公式，那么$a_x \Box \varphi(x)$也是一个公式。有了用作量词的名称的这一构成规则，名称的刚性就可以明确表达。因为*关于对象的*句子$a_x \Box \varphi(x)$的真理将要求：在某个特定解释下被指定为a的语义值的对象，在每个世界中都满足谓语$\varphi(x)$。这反过来要求在

在每个世界中，被指定为 \( \varphi(x) \) 中所有自由出现的 \( x \) 的语义值的对象，恰恰就是被指定为 \( a \) 的语义值的那个对象，因为所有 \( x \) 的出现都绑定到量词 \( a \)。（这里，\( a \) 可以被视为本质上是 \( \varphi(x) \) 中的一个 \( x \)-绑定量词。）可以看出，这正是所要求的名称刚性。为了在非模态语境中加强名称的刚性，我们可以进一步添加一个公理：

- (f) \( a_x \sqcup \varphi(x) \leftrightarrow \square a_x \varphi(x) \)。

更正式地说，为了构建一个以名称作为恒常量词的量化模态系统，所使用的语言将与语言 \( IQS5 \) 具有相同的字母表，只不过名称将被用作量词，且所有项均为变量。原子公式，以及 \( \neg \)、\( \rightarrow \)、\( \forall \) 和 \( \square \) 的构成规则将以常规方式定义，并施加所提议的限制：在模态算子的作用域内变量的自由出现：

- (NQ1) 任何变量 \( x \) 的自由出现均不得出现在模态算子的作用域内，除非是 \( y = x \) 或 \( x = y \) 的情形，其中 \( y \) 被绑定到给定模态算子作用域内的某个 \( y \)-绑定全称/存在量词。

\( IQ \) 语言中名称的使用构成规则可以按如下方式修改，以符合我们的提议：名称字母被用作恒常量词：

- (NQ2) 如果 \( \varphi(x) \) 是一个公式，那么对于任何恒常量词 \( a_x \)，\( a_x \varphi(x) \) 是一个公式，前提是 \( x \) 的自由出现仅出现在 \( \varphi(x) \) 的 \( y = x \) 或 \( x = y \) 语境中，其中 \( y \) 被绑定到某个 \( y \)-绑定全称/存在量词。

恒常量词的语义处理与常规完全相同：在指定诠释下，一个唯一对象可以与作为恒常量词使用的名称 \( a \) 相关联，其程度在于：每当一个变量绑定到该名称时，其所有出现都将获得同一个对象作为其语义值。其他语义处理将保持不变，公理图式也将相同。

最后一点。通过如此表述的将名称作为量词，如果 _论对_ 构式旨在表达对对象的模态归属，那么将名称出现在某些模态算子作用域内的公式/句子视为 _论对_ 构式将更为自然。特别是，形式为 \( a_x \square \varphi(x) \) 的公式/句子表明其本质上是一种量入 _论对_ 构式。出人意料的是，任何偏好为形式为 \( \square a_x \varphi(x) \) 的句子持有 _论语_ 读法的人可能会发现，借助 (†)，每个所谓的形式为 \(\square_a \varphi(x)\) 的论语句子都可以归约为一个 *论对* re 的句子，即 \(a_x \square \varphi(x)\)。<sup>12</sup>

## References

- [1] Bostock, D., ‘必然真理与先验真理’，*心智*，第 97 卷（1988 年），343-79 页。
- [2] Chang, C.C., 和 Keisler, H. J., *模型论*，第 3 版，阿姆斯特丹：北荷兰出版社，1990。
- [3] Halperin, T., ‘量化理论与空个体域’，*符号逻辑杂志*，第 18 卷（1953 年），197-200 页。
- [4] Hughes, G. E., 和 Cresswell, M. J., *模态逻辑伴侣*，伦敦：梅休恩出版社，1984。
- [5] Leblanc, H., ‘论 Meyer 和 Lambert 的量化演算 FQ’，*符号逻辑杂志*，第 33 卷（1968 年），275-80 页。
- [6] Meyer, R. K., 和 Lambert, K., ‘普遍自由逻辑与标准量化理论’，*符号逻辑杂志*，第 33 卷（1968 年），8-26 页。
- [7] Mostowski, A., ‘论一阶纯函数演算中的证明规则’，*符号逻辑杂志*，第 16 卷（1951 年），107-11 页。
- [8] Quine, W. V., *数理逻辑*，修订版，马萨诸塞州剑桥：哈佛大学出版社，1951。
- [9] ———, ‘量化与空域’，*符号逻辑杂志*，第 19 卷（1954 年），177-9 页。
- [10] Van Fraassen, B., ‘自由逻辑的完备性’，*数学逻辑及数学基础杂志*，第 12 卷（1966 年），219-34 页。
- [11] Yang, Sryaya C. M., ‘专有名词作为量词：新弗雷格关于名称涵义的论述’，*欧美评论* 37（2007 年）：183-225。

<sup>12</sup>本文部分研究得到台湾国家科学委员会（编号 NSC96-2411-H-002-027-MY3）的资助。作者谨向一位匿名评审表示深切感谢，其评论和建议有助于完善本文的一些表述，并澄清若干概念分析，以阐明本文所提的若干实质性观点。

## 作者索引

- Arai, T., 1
- Baldwin, J., 22
- Barmpalias, G., 51
- Downey, R., 59
- Farah, J., 86
- Greenberg, N., 51
- Jain, S., 94
- Kach, A., 59, 114
- Kumabe, M., 128
- Lerman, M., 114
- Montalbán, A., 51
- Ong, Y., 94
- Pu, Sh., 94
- Sacks, G., 147
- Slaman, T., 51
- Solomon, R., 114
- Stephan, F., 94
- Suzuki, T., 128
- Turetsky, D., 59
- Yang, S., 159
