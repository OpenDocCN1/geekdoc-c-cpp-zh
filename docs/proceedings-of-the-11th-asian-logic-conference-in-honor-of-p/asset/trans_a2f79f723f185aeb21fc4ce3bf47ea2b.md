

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

## 2.3. 可证的 \(\Sigma^0_2\)-函数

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

## 3. EA 中可证的 \(\Delta^0_2\)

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

