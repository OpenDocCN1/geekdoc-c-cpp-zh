
是 Lipschitz 的，且 Lip($f$) $\leq 1$。显然，当 $0<s<r$ 时，$\{s \leq s\} = B(K,s)$，当 $s \geq r$ 时，$\{s \leq s\} = \mathbb{R}^n$。由余面积定理（定理 5.7.3），

$$P(r):= \int_0^r \mathbf{P}[B(K,s)] ds = \int_{B(K,r)} |Df(x)| dx \leq |B(K,r)|.$$

因此，对 $\mathcal{L}^1$ 几乎所有的 $0<s<r$，有 $\mathbf{P}[B(K,s)] < \infty$；由于 $r$ 是任意的且 $|B(K,r)| < \infty$，命题的第一个结论成立。若没有更多需要证明的内容，我们假设 $\mathcal{M}^t(K) < \infty$。这意味着 $\lim_{r \to 0} P(r)r^{t+1-n} = 0$。给定 $\varepsilon > 0$，取 $\delta > 0$ 使得

$$\frac{|B(K,s)|}{s^{n-1}} \leq \mathcal{M}^t(K) + \varepsilon \quad \text{for all } 0<s<\delta.$$

分部积分，我们得到

$$
\begin{aligned}
\int_0^r \frac{\mathbf{P}[B(K,s)]}{s^{n-1-t}} ds &= P(r)r^{t+1-n} - (t+1-n)\int_0^r P(s)s^{t-n} ds \\
&\leq r\frac{|B(K,r)|}{r^{n-t}} + (n-1-t)\int_0^r \frac{|B(K,s)|}{s^{n-t}} ds \\
&\leq r(n-t)[\mathcal{M}^t(K) + \varepsilon] \quad \text{for each } 0<r<\delta.
\end{aligned}
$$

因此

$$
\begin{aligned}
\liminf_{r \to 0} \frac{\mathbf{P}[B(K,r)]}{r^{n-1-t}} &\leq \liminf_{r \to 0} \frac{1}{r} \int_0^r \frac{\mathbf{P}[B(K,s)]}{s^{n-1-t}} ds \\
&\leq (n-t)[\mathcal{M}^t(K) + \varepsilon]
\end{aligned}
$$

并且由 $\varepsilon$ 的任意性，命题成立。

设 $A \in \mathbf{BV}(\mathbb{R}^n)$。对于紧集 $K \subseteq \mathbb{R}^n$ 和 $t \geq 0$，相对于 $\partial A$ 的 $K$ 的 $t$ 维上 Minkowski 内容是扩展实数

$$\mathcal{M}^t(K, \partial A):= \limsup_{r \to 0} \frac{\mathcal{H}^{n-1}[B(K,r) \cap \partial A]}{r^{n-1-t}}.$$

由于 $\mathcal{H}^{n-1}(\partial A) < \infty$，显然当 $t \geq n-1$ 时，

$$\mathcal{M}^t(K, \partial A) = \mathcal{H}^t(K \cap \partial A).$$

下面的例 8.1.7 表明，一般情况下 $\mathcal{M}^t(K, \partial A)$ 与 $\mathcal{H}^t(K \cap \partial A)$ 和 $\mathcal{M}^t(K \cap \partial A)$ 都不同，即使 $K \subset \partial A$ 也是如此。通过引入注 8.1.1 中提到的归一化常数，也不能消除这种差异。

## **命题 8.1.6.** 若 $A \in \mathbf{BV}(\mathbb{R}^n)$，则以下结论成立

1. 对 $\mathcal{H}^{n-1}$ 几乎所有的 $x \in \mathbb{R}^n - \partial A$，有 $\mathcal{M}^0(\{x\}, \partial A) = 0$，
2. 对每个 $x \in \partial A$，有 $\mathcal{M}^0(\{x\}, \partial A) > 0$，
3. 对每个 $x \in \partial^* A$，有 $\mathcal{M}^0(\{x\}, \partial A) = a(n-1)$。

**证明。** 由于 $\partial_x A = \partial_x(\mathbb{R}^n - A)$ 且
$$\mathcal{M}^{\varepsilon,0}\big(\{x\}, \partial_x A\big) = \limsup_{r \to 0} \frac{\mathcal{H}^{n-1}\big[B(x,r) \cap \partial_x A\big]}{r^{n-1}},$$
可见 $\mathcal{M}^{\varepsilon,0}\big(\{x\}, \partial_x A\big) = 0$ 当且仅当 $x \in \text{int}_* A \cup \text{int}_*(\mathbb{R}^n - A)$。由命题 7.3.1，集合 $\text{int}_* A$、$\text{int}_*(\mathbb{R}^n - A)$ 和 $\mathbb{R}^n - \overline{\partial}_x A$ 相差一个 $\mathcal{H}^{n-1}$ 可忽略集。这就证明了结论 (1)。由定理 6.5.2，结论 (2) 和 (3) 分别来自引理 5.9.14 和推论 6.4.4，(3)。$\square$

**例 8.1.7.** 假设 $n = 2$。对 $k = 1, 2, \dots$，令
$$A_k := \{x \in \mathbb{R}^2 : \ (k + \varepsilon_k)^{-2} \le |x| \le k^{-2}\}$$
其中 $0 < \varepsilon_k < 1$ 且 $\lim \varepsilon_k = \varepsilon$。则 $A = \bigcup_{k=1}^\infty A_k$ 是 $\mathbb{R}^2$ 中的 BV 集，经过一些计算可得 $\Theta(A, 0) = \varepsilon$。因此
$$\mathcal{M}^{\varepsilon, t}\big(\{0\} \cap \partial_x A\big) = \mathcal{H}^{\varepsilon, t}\big(\{0\} \cap \partial_x A\big) = \begin{cases} 1 & \text{if } 0 < \varepsilon < 1 \text{ and } t = 0, \\ 0 & \text{otherwise.} \end{cases}$$
另一方面，对任意 $\varepsilon$ 值，我们计算得
$$\mathcal{M}^{\varepsilon, t}\big(\{0\}, \partial_x A\big) = \begin{cases} \infty & \text{if } 0 \le t < 1/2, \\ 4\pi & \text{if } t = 1/2, \\ 0 & \text{if } t > 1/2. \end{cases}$$

## 8.2. 受控向量场

我们考虑无界向量场 $v$，其在无穷远处的增长由到紧集 $K \subset \mathbb{R}^n$ 的距离的适当幂控制。控制幂由 $\mathcal{M}^{\varepsilon, t}(K)$ 确定。本质上，我们从以下事实中提取：当 $t > -n$ 时，函数 $x \mapsto |x|^t$ 在 $\mathbb{R}^n$ 中局部可积；参见例 8.2.9。

设 $A \subset E \subset \mathbb{R}^n$。给定 $f,g : E \to \mathbb{R}_+$，我们将
$$\lim_{x \to A} \frac{f(x)}{g(x)} < \infty \quad \text{and} \quad \lim_{x \to A} \frac{f(x)}{g(x)} = 0 \quad \text{as} \quad \text{dist}(x, A) \to 0,$$
分别简写为
$$f(x) = O(1)g(x) \quad \text{and} \quad f(x) = o(1)g(x) \quad \text{as} \quad x \to A.$$
这是一种常见记号，将简化我们的表述。

设 $E \subset \mathbb{R}^n$。若存在 $x$ 的邻域 $U$，使得
$$\sup \big\{|\phi(y)| : y \in E \cap U \big\} < \infty,$$
则称映射 $\phi : E \to \mathbb{R}^m$ 在 $x \in \text{cl } E$ 处有界。

所有使 $\phi$ 无界的 $x \in \text{cl } E$ 的集合记为 $E_{\infty}$。

显然 $E_{\infty}$ 是闭集。有界或局部有界的映射 $\phi : E \to \mathbb{R}^m$ 在每个 $x \in E$ 处有界，但不一定在 $x \in \text{cl } E$ 处有界。

**定义 8.2.1.** 设 $E \subset \mathbb{R}^n$。若映射 $\phi : E \to \mathbb{R}^m$ 在 $E - E_{\infty}$ 上的限制是可容许的，并且存在数 $0 \leq t_j < n - 1$ 以及不相交的非空紧集 $K_j$，使得 $E_{\infty} = \bigcup_j K_j$，且对每个 $j \in \mathbb{N}$ 满足以下条件，则称 $\phi$ 是受控的：

1. $\mathcal{M}^{t_j}(K_j) < \infty$；
2. 若 $\mathcal{M}^{t_j}(K_j) = 0$，则
   $$|\phi(x)| = O(1) \text{dist}(x, K_j)^{t_j+1-n} \quad \text{as } x \to K_j;$$
3. 若 $\mathcal{M}^{t_j}(K_j) > 0$，则
   $$|\phi(x)| = o(1) \text{dist}(x, K_j)^{t_j+1-n} \quad \text{as } x \to K_j.$$

**注 8.2.2.** 在定义 8.2.1 中，每个 $K_j$ 称为 $\phi$ 的奇异集，$t_j$ 称为 $K_j$ 的大小。注意，奇异集 $K$ 的大小并不由 $K$ 单独确定。$K$ 的上 Minkowski 维数
$$\dim_M K := \inf\{s \geq 0 : \mathcal{M}^s(K) < \infty\},$$
是 $K$ 的大小的最优候选，但只有在 $\mathcal{M}^{\dim_M K}(K) < \infty$ 时才能使用；参见 [46, 第 4.8、5.3 和 5.5 节]。

设 $\phi : E \to \mathbb{R}^m$ 是受控映射。由命题 8.1.2，$\mathcal{H}^{n-1}(E_{\infty}) = 0$，因此由注 2.3.3，只要 $E$ 是 $\mathcal{H}^{n-1}$ 可测的，$\phi$ 就是 $\mathcal{H}^{n-1}$ 可测的。此外，限制 $\phi | (E - E_{\infty})$ 在几乎所有 $x \in E - E_{\infty}$ 处是 Lipschitz 的。由于 $E_{\infty}$ 是闭的可忽略集，映射 $\phi$ 在几乎所有 $x \in E$ 处是 Lipschitz 的，因此由定理 7.2.3 和推论 4.4.4，在几乎所有 $x \in E$ 处相对可微。显然，$\phi$ 是可容许的当且仅当 $E \cap E_{\infty} = \emptyset$，等价地，当且仅当 $\phi$ 是局部有界的。

**命题 8.2.3.** 设 $E \subset \mathbb{R}^n$，并设 $\phi : E \to \mathbb{R}^m$ 是受控映射。$\phi$ 的所有奇异集族 $\{K_j\}$ 是局部有限的。特别地，只要 $E$ 有界，$\{K_j\}$ 就是有限的。

证明。由定义 8.2.1 的 (2) 和 (3)，每个奇异集 $K_j$ 都有一个邻域 $U$，使得 $\phi$ 在每个 $x \in \text{cl } E \cap (U - K_j)$ 处有界。因此只要 $i \neq j$，就有 $U \cap K_i = \emptyset$。取 $x \in \text{cl } E$ 和 $B = B(x,r)$。对每个与 $B$ 相交的 $K_j$，选取 $x_j \in K_j \cap B$。由于 $\{x_j : K_j \cap B \neq \emptyset\}$ 是紧集 $B$ 的离散子集，所以它是有限的。$\square$

**引理 8.2.4.** 设 $A \subset \mathbb{R}^n$ 是 $\mathcal{H}^{n-1}$ 可测集，并设 $K$ 是受控映射 $\phi : A \to \mathbb{R}^m$ 的奇异集。存在 $\mathbb{R}_+$ 中的序列 $\{r_i\}$，使得 $\lim r_i = 0$ 且
$$\lim_{i\to\infty} \int_{\partial B(K,r_i) \cap A} |\phi| \, d\mathcal{H}^{n-1} = 0.$$

证明。设 $0 \leq t \leq n-1$ 为 $K$ 的大小。由命题 8.1.5，存在递减序列 $\{r_i\}$，使得
$$
\begin{gathered} 
\lim r_i = 0 \quad \text{and} \quad \lim \frac{\mathbf{P}[B(K,r_i)]}{r_i^{n-1-t}} \leq n\mathbf{M}^{t}(K). 
\end{gathered} 
$$
取 $\varepsilon > 0$，并令 $\delta(x) = \text{dist}(x, K)$，其中 $x \in \mathbb{R}^n$。若 $\mathbf{M}^{t}(K) = 0$，则存在 $a > 0$ 和 $j_a \in \mathbb{N}$，使得
$$
\begin{gathered} 
|\phi(x)| \leq a \delta(x)^{t+1-n} \quad \text{and} \quad \mathbf{P}[B(K,r_i)] \lesssim \frac{\varepsilon}{a} r_i^{n-1-t} 
\end{gathered} 
$$
只要 $x \in A$、$0 < \delta(x) \leq r_{j_a}$ 且 $i \geq j_a$。因此对每个 $i \geq j_a$，
$$
\begin{gathered} 
\int_{\partial_{A,B(K,r_i)} \cap A} |\phi| \, d\mathcal{H}^{n-1} \leq a \int_{\partial_{A,B(K,r_i)}} \delta(x)^{t+1-n} d\mathcal{H}^{n-1}(x) 
\\
= a r_i^{t+1-n} \mathbf{P}[B(K,r_i)] \leq \varepsilon.
\end{gathered} 
$$
若 $\mathbf{M}^{t}(K) > 0$，选取 $b \geq n\mathbf{M}^{t}(K)$，并找整数 $j_b \in \mathbb{N}$，使得
$$
\begin{gathered} 
|\phi(x)| \leq \frac{\varepsilon}{b} \delta(x)^{t+1-n} \quad \text{and} \quad \mathbf{P}[B(K,r_i)] \leq b r_i^{n-1-t}
\end{gathered} 
$$
只要 $x \in A$、$0 < \delta(x) \leq r_{j_b}$ 且 $i \geq j_b$。像之前一样计算，
$$
\int_{\partial_{A,B(K,r_i)} \cap \partial_A} |\phi| \, d\mathcal{H}^{n-1} \leq \varepsilon
$$
对每个 $i \geq j_b$ 成立。由 $\varepsilon$ 的任意性，引理成立。$\quad \square$

一个*控制函数*是递减函数 $\beta: \mathbb{R}_+ \to \mathbb{R}_+$，使得
$$
\int_0^1 \beta(s) \, ds < \infty.
$$
控制函数不必有界，但当 $r \to 0$ 时 $\beta(r) = o(|r|^{-1})$。事实上，由于 $\beta$ 递减，$r \beta(r) \leq \int_0^r \beta(s) \, ds \to 0$，当 $r \to 0$ 时。

## 定义 8.2.5. 设 $A \in \mathbf{BV}[\mathbb{R}^n]$。若受控映射 $\phi: \text{cL}_A \to \mathbb{R}^m$ 的奇异集 $K_j$ 的大小为 $t_j$，且对 $j = 1, 2, \dots$ 满足以下附加条件，则称其为**完全受控**：

i) $\mathbf{M}^{t_j}(K_j, \partial A) < \infty$；

ii) 存在控制函数 $\beta_j$，使得对 $\psi := \phi \upharpoonright \partial A$，
$$
|\psi(x)| = O(1) \beta_j [\text{dist}(x,K_j)] \text{dist}(x,K_j)^{t_j+2-n} \quad \text{as } x \to K_j.
$$

## 引理 8.2.6. 设 $A \in \mathbf{BV}[\mathbb{R}^n]$，并设 $K$ 是完全受控映射 $\phi: \text{cL}_A \to \mathbb{R}^m$ 的奇异集。存在 $\mathbb{R}_+$ 中的序列 $\{r_i\}$，使得
$$
\begin{gathered} 
\lim r_i = 0 \quad \text{and} 
\\
\lim \int_{\partial_{A, A \setminus B(K,r_i)}} |\phi| \, d\mathcal{H}^{n-1} = 0.
\end{gathered} 
$$

