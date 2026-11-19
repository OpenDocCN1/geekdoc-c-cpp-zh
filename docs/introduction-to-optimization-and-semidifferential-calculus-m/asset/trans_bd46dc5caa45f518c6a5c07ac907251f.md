

扩展实值目标函数隐含地具有有效域的想法归功于 R. T. Rockafellar$^3$ 和 J. J. Moreau$^4$。为了考虑可能在某些点上等于 $+\infty$ 或 $-\infty$ 的函数 $f : \mathbb{R}^n \to \overline{\mathbb{R}} = \mathbb{R} \cup \{ \pm \infty \}$，必须扩展 $\inf f(U)$ 和 $\sup f(U)$ 的定义。

## 定义 3.1.

令 $f : \mathbb{R}^n \to \overline{\mathbb{R}}$ 且 $U \subset \mathbb{R}^n$。

- (i) 将 $f$ 的有效域关联起来

\(\text{dom } f \stackrel{\text{def}}{=} \left\{ x \in \mathbb{R}^n : -\infty < f(x) < +\infty \right\}. \quad (3.1)\)

它也将简单地称为 $f$ 的*域*。

- (ii) $f$ 相对于 $U$ 的下确界定义如下：

\(\inf f(U) \stackrel{\text{def}}{=} \begin{cases} +\infty, & \text{if } U = \varnothing, \\ \inf f(U), & \text{if } U \neq \varnothing \text{ and } f(U) \subset \mathbb{R}, \\ +\infty, & \text{if } U \neq \varnothing \text{ and } \forall x \in U, f(x) = +\infty, \\ -\infty, & \text{if } \exists x \in U \text{ such that } f(x) = -\infty. \end{cases}\)

我们还将使用记号 $\inf_{x \in U} f(x)$。

$f$ 相对于 $U$ 的上确界定义如下：

\(\sup f(U) \stackrel{\text{def}}{=} \begin{cases} -\infty, & \text{if } U = \varnothing, \\ \sup f(U), & \text{if } U \neq \varnothing \text{ and } f(U) \subset \mathbb{R}, \\ -\infty, & \text{if } U \neq \varnothing \text{ and } \forall x \in U, f(x) = -\infty, \\ +\infty, & \text{if } \exists x \in U \text{ such that } f(x) = +\infty. \end{cases}\)

我们还将使用记号 $\sup_{x \in U} f(x)$。

下确界和上确界构成了 $f$ 在 $U$ 上的*极值*集合。

- (iii) 当存在 $a \in U$ 使得 $f(a) = \inf f(U)$ 时，称 $f$ 在 $U$ 的某点达到其*最小值*，并记作：

\(\min f(U) \text{ or } \min_{x \in U} f(x).\)

$f$ 在 $U$ 中的所有极小点集合记为

\(\text{argmin } f(U) \stackrel{\text{def}}{=} \{a \in U : f(a) = \inf f(U)\}.\) (3.2)

当存在 $b \in U$ 使得 $f(b) = \sup f(U)$ 时，称 $f$ 在 $U$ 的某点达到其*最大值*，并记作

\(\max f(U) \text{ or } \max_{x \in U} f(x).\)

$f$ 在 $U$ 中的所有极大点集合记为

\(\text{argmax } f(U) \stackrel{\text{def}}{=} \{b \in U : f(b) = \sup f(U)\}.\) (3.3)

有了上述扩展，$\sup f(U)$ 仍可被替换为 $-\inf(-f(U))$，反之亦然，如下一个定理所示。

## 定理 3.1. 设 $f : \mathbb{R}^n \to \mathbb{R} \cup \{\pm \infty\}$ 且 $U \subseteq \mathbb{R}^n$。

\(\sup f(U) = -\inf(-f(U)) \text{ and } \text{argmax } f(U) = \text{argmin}(-f(U)).\) (3.4)

证明。若 $U = \varnothing$，则 $f(U) = \varnothing$。按惯例，$\sup f(U) = -\infty$ 且 $\inf(-f)(U) = +\infty$。故 $\sup f(U) = -\infty = -\inf(-f(U))$。

现在假设 $U \neq \varnothing$。首先排除平凡情况。若存在 $x \in U$ 使得 $f(x) = +\infty$，则 $\sup f(U) = +\infty$，$-f(x) = -\infty$，且 $\inf -f(U) = -\infty$。第二种情况是对所有 $x \in U$ 均有 $f(x) = -\infty$，这意味着 $\sup f(U) = -\infty$，且对所有 $x \in U$，$-f(x) = +\infty$ 且 $\inf -f(U) = +\infty$。

最后一种情况是 $U \neq \varnothing$ 且 $f : \mathbb{R}^n \to \mathbb{R} \cup \{-\infty\}$，且存在 $x \in U$ 使得 $f(x) > -\infty$。因此 $\sup f(U) > -\infty$。

(i) 假设 $b^0 = \sup f(U) \in \mathbb{R}$。根据第 1 章定义 4.1，$b^0$ 是一个上界，即对所有 $x \in U$ 有 $f(x) \le b^0$，且 $f(U)$ 的所有上界 $M$ 均满足 $b^0 \le M$。因此对所有 $x \in U$ 有 $-f(x) \ge -b^0$，且 $-b^0$ 是 $-f(U) = \{-f(x) : x \in U\}$ 的一个下界。设 $m$ 为 $-f(U)$ 的一个下界。则 $-m$ 是 $f(U)$ 的一个上界，且由于 $b^0$ 是最小上界，故 $b^0 \le -m$。因此 $-b^0 \ge m$，且 $-b^0$ 是 $-f(U)$ 的最大下界。这得出 $\inf -f(U) = -b^0 = -\sup f(U)$ 以及 $\inf -f(U) = b^0 = \sup f(U)$。

(ii) 根据第 1 章备注 4.1 的惯例，情况 $b^0 = \sup f(U) = +\infty$ 对应于 $f(U)$ 无上界。因此，存在序列 $(x_n) \subset U$ 使得 $f(x_n) \to +\infty$。这意味着 $-f(x_n) \to -\infty$，因此集合 $-f(U)$ 无下界。按惯例，$\inf -f(U) = -\infty$ 且 $\sup f(U) = +\infty = -\inf -f(U)$。

引入取值为 $\pm \infty$ 的目标函数，使得可以通过引入新函数将 $f$ 相对于 $U$ 的下确界替换为对整个 $\mathbb{R}^n$ 的下确界：

\( x \mapsto f_U(x) \stackrel{\text{def}}{=} \begin{cases} f(x), & \text{if } x \in U \\ +\infty, & \text{if } x \in \mathbb{R}^n \setminus U \end{cases} : \mathbb{R}^n \to \mathbb{R} \cup \{\pm \infty\}.\) (3.5)

## 定理 3.2. 设 $U, \varnothing \neq U \subset \mathbb{R}^n$ 且 $f : \mathbb{R}^n \to \mathbb{R} \cup \{\pm \infty\}$。则 $\inf f(U) = \inf f_U(U) = \inf f_U(\mathbb{R}^n)$ 且 $\operatorname{argmin} f(U) = U \cap \operatorname{argmin} f_U(\mathbb{R}^n)$。

若此外 $\inf f(U) < +\infty$，则 $\operatorname{argmin} f(U) = \operatorname{argmin} f_U(\mathbb{R}^n)$。

证明。按定义，对所有 $x \in \mathbb{R}^n$ 有 $f(x) \le f_U(x)$，且 $\inf f(U) = \inf f_U(U) \ge \inf f_U(\mathbb{R}^n)$。

若 $\inf f_U(\mathbb{R}^n) = +\infty$，则平等显然成立。若 $m \stackrel{\text{def}}{=} \inf f_U(\mathbb{R}^n) \in \mathbb{R}$，则对所有 $n \in \mathbb{N}$，存在 $x_n \in \mathbb{R}^n$ 使得 $m + \frac{1}{n} > f_U(x_n) \ge m$。

由于 $f_U(x_n)$ 有限，故 $x_n \in U$ 且 $f_U(x_n) = f(x_n)$。因此 $\inf f(U) \ge m > f(x_n) - \frac{1}{n} \ge \inf f(U) - \frac{1}{n}$。

令 $n \to \infty$，得等式。

由于 $\inf f(U) = \inf f_U(U) = \inf f_U(\mathbb{R}^n)$ 且 $U \subset \mathbb{R}^n$，故 $\operatorname{argmin} f(U) = \operatorname{argmin} f_U(U) \subset \operatorname{argmin} f_U(\mathbb{R}^n)$。若此外 $\inf f(U) < +\infty$，则按 $f_U$ 的定义，$\operatorname{argmin} f_U(\mathbb{R}^n) \subset \operatorname{argmin} f_U(U) = \operatorname{argmin} f(U)$。

## 备注 3.1. 对于上确界，通过考虑函数 $f^U(x) \stackrel{\text{def}}{=} \begin{cases} f(x), & \text{if } x \in U \\ -\infty, & \text{if } x \in \mathbb{R}^n \setminus U \end{cases} = -(-f)_U(x)$ 将 $f$ 扩展为 $-\infty$。

对于下确界，有两种平凡情况：(i) 存在 $x \in U$ 使得 $f(x) = -\infty$，这导致 $\inf f_U(\mathbb{R}^n) = \inf f(U) = -\infty$ 且 $x \in \operatorname{argmin} f(U)$；(ii) 对所有 $x \in U$ 有 $f(x) = +\infty$，这导致 $\inf f_U(\mathbb{R}^n) = \inf f(U) = +\infty$ 且 $\operatorname{argmin} f(U) = U$。

为了排除下确界的情况 (i) 和 (ii)，我们引入了下确界的正则函数概念，这是凸函数正则函数概念的自然推广（参见 R. T. Rockafellar [1]）。$f$ 的上确界的正则函数的对偶概念是通过考虑 $-f$ 的下确界的正则函数得到的。

## 定义 3.2. 设 $f : \mathbb{R}^n \to \mathbb{R} \cup \{\pm \infty\}$。

- (i) 称 $f$ 为下确界正则，如果
  - (a) 对所有 $x \in \mathbb{R}^n$，$f(x) > -\infty$ 且
  - (b) 存在 $x \in \mathbb{R}^n$ 使得 $f(x) < +\infty$。

这等价于 $f : \mathbb{R}^n \to \mathbb{R} \cup \{+\infty\}$ 且 $\text{dom } f \neq \emptyset$。

- (ii) 称 $f$ 为上确界正则，如果
  - (a) 对所有 $x \in \mathbb{R}^n$，$f(x) < +\infty$ 且
  - (b) 存在 $x \in \mathbb{R}^n$ 使得 $f(x) > -\infty$。

这等价于 $f : \mathbb{R}^n \to \mathbb{R} \cup \{-\infty\}$ 且 $\text{dom } f \neq \emptyset$。

当不会引起混淆时，我们将简单地说该函数是正则的。

另一种平凡情况发生在 $\text{dom } f$ 是单点集时；即函数 $f$ 仅在一点处取有限值。

## 4 下半连续与上半连续

为了考虑不连续函数的下确界，我们通过将连续性分解为两个较弱的概念来削弱连续性的概念。

回顾，实值函数 $f : \mathbb{R}^n \to \mathbb{R}$ 在 $a \in \mathbb{R}^n$ 处连续，当且仅当

\( \forall \epsilon > 0, \exists \delta > 0 \text{ such that } \forall x \in B_\delta(a), |f(x) - f(a)| < \epsilon. \) (4.1)

半径为 $\delta > 0$ 的开球 $B_\delta(a)$ 是 $a$ 的一个邻域。令 $V(a) = B_\delta(a)$，对 $f$ 的条件产生以下两个条件：

\( \forall x \in V(a), -\epsilon < f(x) - f(a) \Rightarrow f(a) - \epsilon < f(x) \)
\( \forall x \in V(a), f(x) - f(a) < \epsilon \Rightarrow f(x) < f(a) + \epsilon. \) (4.2)

第一个条件表示 $f(a)$ 低于 $x \to a$ 时 $f(x)$ 的所有极限点，而第二个条件表示 $f(a)$ 高于它们，从而得到连续性分解为下半连续性和上半连续性。

## 定义 4.1。

- (i) $f : \mathbb{R}^n \to \mathbb{R} \cup \{+\infty\}$ 在 $a \in \mathbb{R}^n$ 处下半连续，当且仅当

  \( \forall h < f(a), \exists \text{ a neighborhood } V(a) \text{ of } a \text{ such that } \forall x \in V(a), h < f(x). \) (4.3)

  若 $f$ 在 $U \subset \mathbb{R}^n$ 的每一点处均下半连续，则称 $f$ 在 $U$ 上下半连续。按惯例，恒等于 $-\infty$ 的函数是下半连续的。

- (ii) $f : \mathbb{R}^n \to \mathbb{R} \cup \{-\infty\}$ 在 $a \in \mathbb{R}^n$ 处上半连续，当且仅当

  \( \forall k > f(a), \exists \text{ a neighborhood } V(a) \text{ of } a \text{ such that } \forall x \in V(a), k > f(x). \) (4.4)

  若 $f$ 在 $U \subset \mathbb{R}^n$ 的每一点处均上半连续，则称 $f$ 在 $U$ 上上半连续。按惯例，恒等于 $+\infty$ 的函数是上半连续的。

简而言之，我们将用 lsc 表示下半连续，用 usc 表示上半连续。

