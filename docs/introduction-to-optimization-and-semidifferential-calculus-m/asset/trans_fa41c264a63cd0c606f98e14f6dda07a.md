

得到

\( U^* = \left\{ -A^\top \lambda + B^\top \xi - B^\top \zeta : \lambda \in \mathbb{R}_+^m \text{ and } \xi, \zeta \in \mathbb{R}_+^k \right\} . \)

但是

\( \left\{ \xi - \zeta : \xi, \zeta \in \mathbb{R}_+^k \right\} = \mathbb{R}^k \)

最后

\( U^* = \left\{ -A^\top \lambda + B^\top \mu : \lambda \in \mathbb{R}_+^m, \text{ and } \mu \in \mathbb{R}^k \right\} . \)

## 7.3 线性规划问题

设 \( n \ge 1, m \ge 1 \)，和 \( k \ge 1 \) 为三个整数，设 \( q, a_1, a_2, \dots, a_m, b_1, b_2, \dots, b_k \) 为 \( \mathbb{R}^n \) 中的向量，并设 \( \alpha_1, \alpha_2, \dots, \alpha_m, \beta_1, \beta_2, \dots, \beta_k \) 为标量。作为最后两节所发展材料的直接应用，考虑以下 *线性规划*（LP）问题：

\( \inf_{x \in U} f(x), \quad f(x) \stackrel{\text{def}}{=} q \cdot x, \quad U \stackrel{\text{def}}{=} \left\{ x \in \mathbb{R}^n : \begin{array}{l} a_i \cdot x \le \alpha_i, 1 \le i \le m \\ b_j \cdot x = \beta_j, 1 \le j \le k \end{array} \right\} , \quad (7.21) \)

其中 \( U \) 由仿射函数上的有限个等式或不等式约束指定。若 \( U \neq \varnothing \)，则问题为 *可行*；若 \( U = \varnothing \)，则问题为 *不可行*。

目标函数 \( f \) 在 \( \mathbb{R}^n \) 上是凸的。集合 \( U \) 是闭集且为凸集。因此，定理 3.2 的必要充分条件 (3.4) 得出

\( \exists x \in U \text{ such that } q \cdot (y - x) \ge 0 \text{ for all } y \in U . \quad (7.22) \)

在此情况下，它等价于

\( \exists x \in U \text{ such that } q \cdot h \ge 0 \text{ for all } h \in T_U(x) \text{ or } q \in T_U(x)^* . \)

对于仿射约束，锥 \( T_U(x) \) 已由定理 7.1 的 (7.3) 刻画：对每个 \( x \in U \),

\( T_U(x) = \left\{ h \in \mathbb{R}^n : \begin{array}{l} a_i \cdot h \le 0, i \in I(x) \\ b_j \cdot h = 0, 1 \le j \le k \end{array} \right\} , \quad (7.23) \)

where

\( I(x) \stackrel{\text{def}}{=} \{ i : 1 \le i \le m \text{ and } a_i \cdot x = \alpha_i \} \quad (7.24) \)

是 *活跃约束* 的索引集合。

9 From L. D. BERKOWITZ [1]: "For a brief account of the origin and early days of linear programming by a pioneer in the field, see G. B. DANTZIG [4]."

10 Some authors use the terminology *consistent* (see, for instance, L. D. BERKOVITZ [1, p. 180]).

### 定理 7.4. 设 U 和 q 如 (7.21) 所指定。

(i) 问题 (7.21) 在 U 上存在极小点的必要充分条件是

\(\exists x \in U \text{ such that } q \in T_U(x)^*,\)

\(T_U(x)^* = \left\{ - \sum_{i \in I(x)} \lambda_i a_i - \sum_{j=1}^k \mu_j b_j : \begin{array}{l} \lambda_i \ge 0, i \in I(x) \\ \mu_j \in \mathbb{R}, 1 \le j \le k \end{array} \right\}\)

\(= \left\{ - \sum_{i=1}^m \lambda_i a_i - \sum_{j=1}^k \mu_j b_j : \begin{array}{l} \lambda_i \ge 0, \lambda_i(a_i \cdot x - \alpha_i) = 0 \\ a_i \cdot x - \alpha_i \le 0, 1 \le i \le m \\ \mu_j \in \mathbb{R}, 1 \le j \le k \end{array} \right\}.\)

(ii) 必要充分条件 (7.25) 等价于存在 \(x \in \mathbb{R}^n\)、\(\lambda = (\lambda_1, \dots, \lambda_m) \in \mathbb{R}^m\) 和 \(\mu = (\mu_1, \dots, \mu_k) \in \mathbb{R}^k\)，使得

\(\lambda_i \ge 0, \quad a_i \cdot x - \alpha_i \le 0, \quad \lambda_i (a_i \cdot x - \alpha_i) = 0, \quad 1 \le i \le m,\)

\(b_j \cdot x = \beta_j, \quad 1 \le j \le k,\)

\(q + \sum_{i=1}^m \lambda_i a_i + \sum_{j=1}^k \mu_j b_j = 0.\)

Proof. (i) 根据第 3.3 节定理 3.4、定理 6.3(ii) 的对偶条件、定理 7.1 中 \(T_U(x)\) 的刻画以及定理 7.3 的公式 (7.17)。\(T_U(x)^*\) 的第二个表达式是通过对 \(i \notin I(x)\) 取 \(\lambda_i = 0\) 得到的，即当 \(a_i \cdot x - \alpha_i < 0\) 时。这样，条件 \(i \in I(x)\) 可以替换为对所有 \(i, 1 \le i \le m\) 的 \(\lambda_i (a_i \cdot x - \alpha_i) = 0\)。

(ii) 由部分 (i) 得出。

将向量族 \(\{a_i\}\) 和 \(\{b_j\}\) 与线性映射关联起来将很方便：

\(x \mapsto Ax \stackrel{\text{def}}{=} \sum_{i=1}^m (a_i \cdot x) e_i^m : \mathbb{R}^n \to \mathbb{R}^m, x \mapsto Bx \stackrel{\text{def}}{=} \sum_{j=1}^k (b_j \cdot x) e_j^k : \mathbb{R}^n \to \mathbb{R}^k\)

\(\Rightarrow A^T \lambda = \sum_{i=1}^m \lambda_i a_i \text{ 且 } B^T \mu = \sum_{j=1}^k \mu_j b_j\)

并且，与 \(\{a_i\}\) 和 \(\{b_j\}\) 一起，向量

\(\alpha = (\alpha_1, \dots, \alpha_m) \in \mathbb{R}^m \text{ 和 } \beta = (\beta_1, \dots, \beta_k) \in \mathbb{R}^k.\)

参数向量 \((\lambda, \mu)\) 自然地从对偶锥 \(T_U(x)\) 的刻画中产生。它们证明是与约束集 \(U\) 相关的拉格朗日乘数。因此，用 \(T_U(x)\) 表示的抽象必要充分条件变成了用约束函数表示的显式条件。

一般来说，对于任意函数 \( f : \mathbb{R}^n \to \mathbb{R} \cup \{+\infty\} \)，引入函数 \( L : \mathbb{R}^n \times \mathbb{R}_+^m \times \mathbb{R}^k \to \mathbb{R} 是自然的，定义为

\( L(x, \lambda, \mu) \stackrel{\text{def}}{=} f(x) + (Ax - \alpha) \cdot \lambda + (Bx - \beta) \cdot \mu. \quad (7.31) \)

函数 \( L \) 称为问题的 *拉格朗日函数*。可以轻易验证

\(\sup_{(\lambda, \mu) \in \mathbb{R}_+^m \times \mathbb{R}^k} L(x, \lambda, \mu) = \begin{cases} f(x), & \text{if } x \in U \\ +\infty, & \text{if } x \notin U \end{cases} \quad (7.32)\)
\(\Rightarrow v_+ \stackrel{\text{def}}{=} \inf_{x \in \mathbb{R}^n} \sup_{(\lambda, \mu) \in \mathbb{R}_+^m \times \mathbb{R}^k} L(x, \lambda, \mu) = \inf_{x \in U} f(x). \quad (7.33)\)

通过增加变量的数量，我们现在有一个从 \(\mathbb{R}^n\) 到 \(\mathbb{R} \cup \{+\infty\}\) 的新函数 (7.32)，定义域为 \( U \)，在整个 \(\mathbb{R}^n\) 上而非 \( U \) 上求最小值。这个函数正是第 2 章中引入的函数 \( f_U = f + I_U \)，其中 \( I_U \) 是 \( U \) 的指示函数：

\( f(x) + I_U(x) = \sup_{(\lambda, \mu) \in \mathbb{R}_+^m \times \mathbb{R}^k} L(x, \lambda, \mu) \)
\( = f(x) + \sup_{(\lambda, \mu) \in \mathbb{R}_+^m \times \mathbb{R}^k} [(Ax - \alpha) \cdot \lambda + (Bx - \beta) \cdot \mu]. \)

很容易验证

\( I_U(x) = \sup_{(\lambda, \mu) \in \mathbb{R}_+^m \times \mathbb{R}^k} [(Ax - \alpha) \cdot \lambda + (Bx - \beta) \cdot \mu]. \quad (7.34) \)

在博弈论术语中，*inf sup* 是博弈的 *上值*，相关问题是上问题，而

\(\sup_{(\lambda, \mu) \in \mathbb{R}_+^m \times \mathbb{R}^k} \inf_{x \in \mathbb{R}^n} L(x, \lambda, \mu) \quad (7.35)\)

是博弈的 *下值*，相关问题是 *下问题*。这种术语源于这样一个事实：我们总是有不等式

\( v_- \stackrel{\text{def}}{=} \sup_{(\lambda, \mu) \in \mathbb{R}_+^m \times \mathbb{R}^k} \inf_{x \in \mathbb{R}^n} L(x, \lambda, \mu) \le v_+ \stackrel{\text{def}}{=} \inf_{x \in \mathbb{R}^n} \sup_{(\lambda, \mu) \in \mathbb{R}_+^m \times \mathbb{R}^k} L(x, \lambda, \mu). \quad (7.36) \)

极小点的存在直接与拉格朗日函数的 *鞍点* 概念相关：存在 \((\hat{x}, \hat{\lambda}, \hat{\mu}) \in \mathbb{R}^n \times \mathbb{R}_+^m \times \mathbb{R}^k\)，使得

\(\forall x \in \mathbb{R}^n, \forall (\lambda, \mu) \in \mathbb{R}_+^m \times \mathbb{R}^k, \quad L(\hat{x}, \lambda, \mu) \le L(\hat{x}, \hat{\lambda}, \hat{\mu}) \le L(x, \hat{\lambda}, \hat{\mu}). \quad (7.37) \)

博弈论的一般框架将在第 7.4 节中介绍，以及其与第 7.5 节中 Fenchel 原问题和对偶问题的联系。我们将看到，上问题与 Fenchel 原问题重合，下问题与 Fenchel 对偶问题重合。

