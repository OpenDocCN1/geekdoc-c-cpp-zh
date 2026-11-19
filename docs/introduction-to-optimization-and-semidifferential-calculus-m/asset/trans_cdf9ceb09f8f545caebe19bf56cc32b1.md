

## 记号 4.1

在以下内容中，为方便起见，我们将通过引入如下记号来全局处理 $k$ 个等式约束：

$$x \mapsto g_{m+1}(x) \stackrel{\text{def}}{=} (q_1(x), ..., q_k(x)) = \sum_{j=1}^k q_j(x)e_j^k : \mathbb{R}^n \to \mathbb{R}^k$$

$$\lambda_{m+1} \stackrel{\text{def}}{=} (\mu_1, ..., \mu_k) = \sum_{j=1}^k \mu_j e_j^k \in \mathbb{R}^k.$$

以下恒等式将用于使表达式更紧凑，并简化引理和定理的证明。

按定义，利用上述记号，内积给出

$$\lambda_{m+1} \cdot g_{m+1}(x) = \sum_{j=1}^k \mu_j q_j(x)$$

并且，对所有方向 $h \in \mathbb{R}^n$，

$$\lambda_{m+1} \cdot (Dg_{m+1}(x)h) = \sum_{j=1}^k \mu_j \nabla q_j(x) \cdot h \Rightarrow Dg_{m+1}(x)^\top \lambda_{m+1} = \sum_{j=1}^k \mu_j \nabla q_j(x).$$

我们还具有等价关系，

$$Dg_{m+1}(x)h = 0 \iff \nabla q_j(x) \cdot h = 0, \forall j, 1 \le j \le k. \quad (4.6)$$

## 引理 4.1。

设 $m \ge 1, n \ge 1, \text{且 } k \ge 1$ 为三个整数，$g_i : \mathbb{R}^n \to \mathbb{R}, 1 \le i \le m, g_{m+1} = (q_1, ..., q_k) : \mathbb{R}^n \to \mathbb{R}^k,$

$$U \stackrel{\text{def}}{=} \{x \in \mathbb{R}^n : g_i(x) \le 0, 1 \le i \le m, \text{and } g_{m+1}(x) = 0\} \quad (4.7)$$

作为约束集，且 $x_0 \in U$。假设 $g_1, ..., g_m$ 在 $x_0$ 处可 Fréchet 微分，且 $q_1, ..., q_k$ 在 $x_0$ 的一个邻域上属于 $C^1$ 类。定义锥

$$C^0 \stackrel{\text{def}}{=} \{h \in \mathbb{R}^n : \forall i \in I(x_0), \nabla g_i(x_0) \cdot h < 0, Dg_{m+1}(x_0)h = 0\}, \quad (4.8)$$

其中 $I(x_0)$ 是活跃约束 $\{g_i\}$ 的索引集合 (3.2)。

- (i) 则

$$T_U(x_0) \subset \{h \in \mathbb{R}^n : \forall i \in I(x_0), \nabla g_i(x_0) \cdot h \le 0, Dg_{m+1}(x_0)h = 0\}. \quad (4.9)$$

- (ii) 若 $x_0$ 是 $g_{m+1}$ 的正则点，且 $C^0 \neq \emptyset$ 或 $I(x_0) = \emptyset$ 之一成立，则

$$\overline{C^0} = T_U(x_0) = \{h \in \mathbb{R}^n : \forall i \in I(x_0), \nabla g_i(x_0) \cdot h \le 0, Dg_{m+1}(x_0)h = 0\}. \quad (4.10)$$

- (iii) 若 $x_0$ 是 $g_{m+1}$ 的奇点，或若 $C^0 = \emptyset$ 且 $I(x_0) \neq \emptyset$，则存在 \(\{\lambda_i\}_{i \in I(x_0)}, \lambda_i \ge 0\) 和 \(\{\mu_j\}_{j=1...k}, \mu_j \in \mathbb{R}\)，且不全为零，使得

\[\sum_{i \in I(x_0)} \lambda_i \nabla g_i(x_0) + \sum_{j=1}^k \mu_j \nabla q_j(x_0) = 0. \tag{4.11}\]

一般来说，

\[C^0 \supset T_U(x_0) \subset \{ h \in \mathbb{R}^n : \forall i \in I(x_0), \nabla g_i(x_0) \cdot h \le 0, Dg_{m+1}(x_0)h = 0 \} .\]

## 注释 4.1。

从第 (i) 部分的证明中不难看出，

\[\{ h \in \mathbb{R}^n : \forall j \in I(x_0), d_H g_j(x_0; h) < 0, Dg_{m+1}(x_0)h = 0 \} \subset T_U(x_0)\]
\[T_U(x_0) \subset \{ h \in \mathbb{R}^n : \forall j \in I(x_0), d_H g_j(x_0; h) \le 0, Dg_{m+1}(x_0)h = 0 \}\]

在较弱的假设下，即 $g_j$ 仅在 $x_0$ 处 Hadamard 半可微分。然而，这似乎不足以证明第 (ii) 和 (iii) 部分。

### 证明。

首先我们证明 \(T_U(x_0) = T_V(x_0)\)，其中

\[V \stackrel{\text{def}}{=} \{ x \in \mathbb{R}^n : g_{m+1}(x) = g_{m+1}(x_0) \text{ and } \forall i \in I(x_0), g_i(x) \le g_i(x_0) \} ,\]

并且我们用 \(T_V(x_0)\) 代替 \(T_U(x_0)\) 来证明该引理。确实，对所有 \(i \notin I(x_0)\)，有 \(g_i(x_0) < 0\)。由于 $g_i$ 在 $x_0$ 处可 Fréchet 微分，它们在 $x_0$ 处连续，且存在半径 \(r > 0\) 的球 \(B_r(x_0)\) 使得

\[B_r(x_0) \subset \{ x \in \mathbb{R}^n : g_i(x) < 0, 1 \le i \le m, i \notin I(x_0) \} .\]

从 \(U\) 到 \(V\)，我们只保留活跃约束。我们首先证明 \(U \cap B_r(x_0) = V \cap B_r(x_0)\)，继而 \(T_U(x_0) = T_V(x_0)\)。确实，按定义，\(U \subset V\)，故 \(U \cap B_r(x_0) \subset V \cap B_r(x_0)\) 且 \(T_U(x_0) \subset T_V(x_0)\)。反之，对 \(x \in V \cap B_r(x_0)\)，对所有 \(j \in I(x_0)\) 有 \(g_j(x) \le g_j(x_0) = 0\)，且对所有 \(j \notin I(x_0)\)，因 \(x \in B_r(x_0)\) 有 \(g_j(x) < 0\)。因此，\(x\) 属于 \(U\)，更何況属于 \(U \cap B_r(x_0)\)。按定义，对 \(h \in T_V(x_0)\)，

\[\exists \{t_n > 0\}, t_n \searrow 0, \text{ such that } \forall n, \exists x_n \in V, \lim_{n \to \infty} \frac{x_n - x_0}{t_n} = h .\]

由于 \(x_n \to x_0\)，存在 \(N\) 使得对所有 \(n > N\) 有 \(x_n \in B_r(x_0)\)，故 \(x_n \in B_r(x_0) \cap V = B_r(x_0) \cap U \subset U\)。因此，始终按定义，\(h \in T_U(x_0)\) 且 \(T_V(x_0) \subset T_U(x_0)\)。所以我们可以用 \(T_V(x_0)\) 代替 \(T_U(x_0)\) 来证明该引理。

- (i) 当 \(I(x_0) = \emptyset\) 时，\(V = \{ x \in \mathbb{R}^n : g_{m+1}(x) = g_{m+1}(x_0) \}\)，由引理 2.1 可知 \(T_V(x_0) \subset \text{Ker } Dg_{m+1}(x_0)\)，另一方面，(4.9) 的右边等于 \(\text{Ker } Dg_{m+1}(x_0)\)。对 \(I(x_0) \neq \emptyset\) 且 \(h \in T_V(x_0)\)，

\[\exists \{t_n > 0\}, t_n \searrow 0, \text{ such that } \forall n, \exists x_n \in V, \lim_{n \to \infty} \frac{x_n - x_0}{t_n} = h .\]

按 \(V\) 的定义，

\[\forall i \in I(x_0), g_i(x_n) - g_i(x_0) \le 0\]

和

\(\nabla g_i(x_0) \cdot h = \frac{g_i(x_n) - g_i(x_0)}{t_n} - \left[ \frac{g_i(x_n) - g_i(x_0)}{t_n} - \nabla g_i(x_0) \cdot h \right]\)
\(\le - \left[ - \frac{g_i\left(x_0 + t_n \frac{x_n - x_0}{t_n}\right) - g_i(x_0)}{t_n} - \nabla g_i(x_0) \cdot h \right].\)

由于 $g_i$ 在 $x_0$ 处可 Fréchet (Hadamard) 微分，且 \((x_n - x_0)/t_n \to h\)，右边趋于零，且

\(\forall i \in I(x_0), \quad \nabla g_i(x_0) \cdot h \le 0.\)

现在，在某个阶之后，$x_n$ 属于邻域 \(V\) 且

\(g_{m+1}(x_n) = g_{m+1}(x_0) = 0.\)

但是函数 $q_j$ 在 $x_0$ 的一个邻域上属于 $C^1$ 类。由第 3 章定理 3.8，存在 \(\sigma_j \in ]0, 1[\) 使得

\(0 = q_j(x_n) - q_j(x_0) = \nabla q_j(x_0 + \sigma_j(x_n - x_0)) \cdot (x_n - x_0).\)

两边除以 \(t_n > 0\) 并取极限，

\(0 = \nabla q_j(x_0) \cdot h \Rightarrow Dg_{m+1}(x_0)h = 0.\)

这确立了包含关系 (4.9)。

- (ii) 对 \(I(x_0) = \varnothing\)，由于 $x_0$ 是 $g_{m+1}$ 的正则点，由引理 2.2 可知 \(T_V(x_0) = \text{Ker } Dg_{m+1}(x_0)\)，另一方面，(4.10) 的右边等于 \(\text{Ker } Dg_{m+1}(x_0)\)。这在本情形下证明了 (4.10)。

对 \(I(x_0) \neq \varnothing\) 且 \(C^0 \neq \varnothing\)，我们首先证明 \(C^0 \subset T_V(x_0)\)。对 \(h \in C^0\)，

\(\forall i \in I(x_0), \nabla g_i(x_0) \cdot h < 0, \text{and } Dg_{m+1}(x_0)h = 0\)

(故 \(h \neq 0\))。由于函数 $q_j$ 在 $x_0$ 的一个邻域上属于 $C^1$ 类，且 $x_0$ 是 $g_{m+1}$ 的正则点，由定理 2.1 可知

\(\exists \beta > 0, \exists x : ]-\beta, \beta[ \to \mathbb{R}^n, x(0) = x_0, x'(0) = h,\)
\(g_{m+1}(x(t)) = g_{m+1}(x_0) + tDg_{m+1}(x_0)h = 0,\)

其中 $x$ 属于 $C^1$ 类。要证明当 $t$ 趋于零时 $x(t) \in V$，还需证明当 $t$ 趋于零时，对所有 $i \in I(x_0)$ 有 $g_i(x(t)) \le g_i(x_0)$。由于 $h \in C^0$，

\(\alpha \stackrel{\text{def}}{=} \max_{i \in I(x_0)} \nabla g_i(x) \cdot h < 0.\)

考虑商式

\(\frac{g_i(x(t)) - g_i(x_0)}{t} = \nabla g_i(x_0) \cdot h + \left[ \frac{g_i(x(t)) - g_i(x_0)}{t} - \nabla g_i(x_0) \cdot h \right]\)

\(\le \max_{i \in I(x_0)} \nabla g_i(x_0) \cdot h + \max_{i \in I(x_0)} \left| \frac{g_i(x(t)) - g_i(x_0)}{t} - \nabla g_i(x_0) \cdot h \right|.\)

由于 $g_i$ 在 $x_0$ 处可 Fréchet (Hadamard) 微分，且 $(x(t) - x_0)/t \to h$，存在 $\beta_1, 0 < \beta_1 \le \beta$ 使得
\[\forall t, 0 < t < \beta_1, \max_{i \in I(x_0)} \left| \frac{g_i(x_0 + \frac{x(t)-x_0}{t}) - g_i(x_0)}{t} - \nabla g_i(x_0) \cdot h \right| < -\frac{\alpha}{2}.\]

按 $\alpha$ 的定义，对所有 $t, 0 < t < \beta_1$，
\[\forall i \in I(x_0), \frac{g_i(x(t)) - g_i(x_0)}{t} < \alpha - \frac{\alpha}{2} = \frac{\alpha}{2} < 0\]

并且，由于 $t > 0$，对所有 $i \in I(x_0)$ 有 $g_i(x(t)) - g_i(x_0) < 0$，且 \(h \in T_V(x_0)\)。这证明了 \(C^0 \subset T_V(x_0)\)。

现在对每个 \(i \in I(x_0)\)，定义
\[C_i^0 \stackrel{\text{def}}{=} \{ h \in \mathbb{R}^n : \nabla g_i(x_0) \cdot h < 0 \text{ and } Dg_{m+1}(x_0)h = 0 \} = \{ h \in \text{Ker } Dg_{m+1}(x_0) : \nabla g_i(x_0) \cdot h < 0 \}.\]

由于假设 \(C^0 \neq \varnothing\)，则
\[\exists h^* \in \mathbb{R}^n \text{ such that } \forall i \in I(x_0), \nabla g_i(x_0) \cdot h^* < 0 \text{ and } Dg_{m+1}(x_0)h^* = 0.\]

由于对每个 \(i \in I(x_0)\)，\(C_i^0 \neq \varnothing\)，我们得到 \(\nabla g_i(x_0) \neq 0\) 且
\[\overline{C_i^0} = \{ h \in \mathbb{R}^n : \nabla g_i(x_0) \cdot h \le 0 \text{ and } Dg_{m+1}(x_0)h = 0 \}.\]

我们现在证明
\[\bigcap_{i \in I(x_0)} \overline{C_i^0} \subset \bigcap_{i \in I(x_0)} C_i^0 = \overline{C^0}.\]

对所有 \(h \in \cap_{i \in I(x_0)} \overline{C_i^0}\)，按定义，
\[\forall i \in I(x_0), \nabla g_i(x_0) \cdot h \le 0 \text{ and } Dg_{m+1}(x_0)h = 0.\]

对每个 \(n \ge 1\)，定义
\[h_n \stackrel{\text{def}}{=} h + \frac{1}{n}h^* \to h\]

这给出
\[\begin{aligned}
Dg_{m+1}(x_0)h_n &= Dg_{m+1}(x_0)h + \frac{1}{n}Dg_{m+1}(x_0)h^* = 0 \\
\nabla g_i(x_0) \cdot h_n &= \nabla g_i(x_0) \cdot h + \frac{1}{n}\nabla g_i(x_0) \cdot h^* < \nabla g_i(x_0) \cdot h \le 0 \\
\Rightarrow h_n \in \bigcap_{i \in I(x_0)} C_i^0 &\Rightarrow h_n \to h \in \bigcap_{i \in I(x_0)} \overline{C_i^0}.
\end{aligned}\]

