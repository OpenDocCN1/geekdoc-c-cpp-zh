

假设 \( f \) 在 \( \mathscr{C} \) 上于 \( \bar{x} \in \mathscr{C} \) 处有局部极值，且族 \( (\nabla g_1(\bar{x}), \dots, \nabla g_Q(\bar{x})) \) 在 \( \mathbb{R}^D \) 中线性无关（特别是，\( Q \le D \））。则存在实数 \( \lambda_1, \dots, \lambda_Q \)，称为 *拉格朗日乘数*，使得

\[ \nabla f(\bar{x}) - \sum_{k=1}^Q \lambda_k \nabla g_k(\bar{x}) = 0. \]

证明. 关于 \( g_i \) 的假设可以重新表述为：具有 \( D \) 列和 \( Q \) 行的矩阵

\[ \begin{pmatrix} \partial_{x_1} g_1(\bar{x}) & \partial_{x_2} g_1(\bar{x}) & \dots & \partial_{x_D} g_1(\bar{x}) \\ \partial_{x_1} g_2(\bar{x}) & \partial_{x_2} g_2(\bar{x}) & \dots & \partial_{x_D} g_2(\bar{x}) \\ \vdots & \vdots & & \vdots \\ \partial_{x_1} g_Q(\bar{x}) & \partial_{x_2} g_Q(\bar{x}) & \dots & \partial_{x_D} g_Q(\bar{x}) \end{pmatrix} \]

秩为 \( Q \)。因此我们可以提取一个可逆的 \( Q \times Q \) 子矩阵。令 \( P = D - Q \ge 0 \)。尽管这可能涉及重新编号变量，我们可以假设

\[ \Gamma = \begin{pmatrix} \partial_{x_{P+1}} g_1(\bar{x}) & \partial_{x_{P+2}} g_1(\bar{x}) & \dots & \partial_{x_{P+Q}} g_1(\bar{x}) \\ \partial_{x_{P+1}} g_2(\bar{x}) & \partial_{x_{P+2}} g_2(\bar{x}) & \dots & \partial_{x_{P+Q}} g_2(\bar{x}) \\ \vdots & \vdots & & \vdots \\ \partial_{x_{P+1}} g_Q(\bar{x}) & \partial_{x_{P+2}} g_Q(\bar{x}) & \dots & \partial_{x_{P+Q}} g_Q(\bar{x}) \end{pmatrix} \]

可逆，并且我们将 \( x \in \mathbb{R}^D \) 分解为 \( (\bar{x}, y) \in \mathbb{R}^P \times \mathbb{R}^Q \) 的形式。对函数应用定理 1.4 得到

\[ G : (\bar{x}, y) \in \mathbb{R}^P \times \mathbb{R}^Q \longmapsto (g_1(\bar{x}, y), \dots, g_Q(\bar{x}, y)) \in \mathbb{R}^Q, \]

存在 \( \mathbb{R}^P \) 的开集 \( \mathscr{W} \)，包含 \( \hat{x} \)，以及一个映射

\[ \varphi : \hat{x} \in \mathscr{W} \longmapsto \varphi(\hat{x}) = (\varphi_1(\hat{x}), \dots, \varphi_Q(\hat{x})) \in \mathbb{R}^Q \]

使得 \( g_1(\hat{x}, y) = \dots = g_Q(\hat{x}, y) = 0 \)，其中 \( \hat{x} \in \mathscr{W} \)，当且仅当 \( y = \varphi(\hat{x}) \)。此外，我们有 \( y = \varphi(\hat{x}) \)。定理 1.4 适用，因为矩阵 \( \Gamma \) 对应于 \( (\bar{x}, y) \mapsto (g_1(\bar{x}, y), \dots, g_Q(\bar{x}, y)) \) 关于变量 \( y \in \mathbb{R}^Q \) 的偏导数矩阵。我们定义如下函数：\( H : \hat{x} \in \mathscr{W} \longmapsto f(\hat{x}, \varphi(\hat{x})) \in \mathbb{R} \)。由于 \( (x, \varphi(x)) \in \mathscr{C} \)，根据假设，函数 \( H \)（在开集 \( \mathscr{W} \) 上为 \( C^1 \)）在 \( \hat{x} \) 处有极值。由此可得

\[ \nabla_{\hat{x}} H(\hat{x}) = 0 = \nabla_{\hat{x}} f(\hat{x}, \hat{y}) + \Phi(\hat{x}) \nabla_y f(\hat{x}, \hat{y}), \]

其中 \(\Phi\) 是由以下定义的矩阵值函数\(^4\)

\[ \hat{x} \longmapsto \Phi(\hat{x}) = \begin{pmatrix} \partial_{x_1} \varphi_1(\hat{x}) & \partial_{x_2} \varphi_1(\hat{x}) & \dots & \partial_{x_P} \varphi_1(\hat{x}) \\ \partial_{x_1} \varphi_2(\hat{x}) & \partial_{x_2} \varphi_2(\hat{x}) & \dots & \partial_{x_P} \varphi_2(\hat{x}) \\ \vdots & \vdots & & \vdots \\ \partial_{x_1} \varphi_Q(\hat{x}) & \partial_{x_2} \varphi_Q(\hat{x}) & \dots & \partial_{x_P} \varphi_Q(\hat{x}) \end{pmatrix}. \]

现在，对于所有 \( k \in \{1, \dots, Q\} \) 和 \( \hat{x} \in \mathscr{W} \)，我们有 \( g_k(\hat{x}, \varphi(\hat{x})) = 0 \)，因此关于 \( \hat{x} \) 的导数满足

\[ \nabla_{\hat{x}} [g_k(\hat{x}, \varphi(\hat{x}))] = 0 = (\nabla g_k)(\hat{x}, \varphi(\hat{x})) + \Phi(\hat{x})^\mathsf{T} (\nabla_y g_k)(\hat{x}, \varphi(\hat{x})). \]

我们可以推断，具有 \( Q+1 \) 行和 \( D \) 列的矩阵

\[ \begin{pmatrix} \partial_{x_1} f(\bar{x}) & \partial_{x_2} f(\bar{x}) & \dots & \partial_{x_P} f(\bar{x}) & \partial_{y_1} f(\bar{x}) & \dots & \partial_{y_Q} f(\bar{x}) \\ \partial_{x_1} g_1(\bar{x}) & \partial_{x_2} g_1(\bar{x}) & \dots & \partial_{x_P} g_1(\bar{x}) & \partial_{y_1} g_1(\bar{x}) & \dots & \partial_{y_Q} g_1(\bar{x}) \\ \vdots & \vdots & & \vdots & \vdots & & \vdots \\ \partial_{x_1} g_Q(\bar{x}) & \partial_{x_2} g_Q(\bar{x}) & \dots & \partial_{x_P} g_Q(\bar{x}) & \partial_{y_1} g_Q(\bar{x}) & \dots & \partial_{y_Q} g_Q(\bar{x}) \end{pmatrix} \]

秩至多为 \( Q \)，因为这些关系表明前 \( P \) 列可表示为最后 \( Q \) 列的线性组合。我们得出\(^5\)，该矩阵的 \( Q+1 \) 行在 \( \mathbb{R}^D \) 中构成一个线性相关族。因此，存在 \( (\mu_0, \mu_1, \dots, \mu_Q) \in \mathbb{R}^{Q+1} \setminus \{0\} \)，使得 \( \mu_0 \nabla f(\bar{x}) + \sum_{k=1}^Q \mu_k \nabla g_k(\bar{x}) = 0 \)。由于 \( (\nabla g_1(\bar{x}), \dots, \nabla g_Q(\bar{x})) \) 在 \( \mathbb{R}^D \) 中线性无关，我们必然有 \( \mu_0 \neq 0 \)。最后，令 \( \lambda_k = -\frac{\mu_k}{\mu_0} \) 以得到所需结果。

## 1.2. 常微分方程数值模拟、欧拉格式、收敛性、一致性和稳定性概念

### 1.2.1. 引言

在开始之前，回顾 [1.1] 的数值模拟所涉及的问题很有价值。尽管定理 1.1 保证了解的存在性和唯一性，并且我们对解有一些定性信息以及一些估计，但大多数时候，将时间 \( t \) 与 [1.1] 的解 \( y \) 联系起来的公式在此时尚未知晓。主要问题在于找到一组可以由计算机高效执行的操作，从而产生解的 *近似*。这种近似程序本质上是 *离散* 的，数值分析精确地涉及解的离散描述与连续描述之间关系的研究。更具体地说，为求简单，假设 \( t_{\text{init}} = 0 \)，我们寻求在固定时间区间 \( [0, T] \) 上逼近 [1.1] 的解 \( t \mapsto y(t) \)。我们在该区间 \( [0, T] \) 上引入一个划分：

\[ 0 = t_0 < t_1 < \dots < t_N = T \]

对于给定的整数 \( N \neq 0 \)。对于 \( n \in \{1, \dots, N\} \)，我们可以写

\[ \Delta t_n = t_n - t_{n-1}, \]

和

\[ \Delta t = \max \{ \Delta t_n, n \in \{1, \dots, N\} \} > 0. \]

接下来，我们将讨论限制在均匀划分的情况，其中

\[ \Delta t = t_n - t_{n-1} > 0 \quad \text{for all } n \in \{1, \dots, N\}. \]

这个看似显而易见的评论是根本性的，最终时间 \( T \)、间隔 \( \Delta t \) 以及构成划分的区间数 \( N \) 通过以下关系相关

\[ N \times \Delta t = T. \]

在以下内容中，我们写 \( N = N_{\Delta t} \) 以明确表示这种依赖关系。给定状态空间中的初始值 \( y_0 = y_{\text{init}} \in \mathbb{R}^D \)，数值格式定义了显式可计算的状态 \( y_1, \dots, y_{N_{\Delta t}} \)，这些状态应该是解在离散点 \( y(t_1), \dots, y(t_{N_{\Delta t}}) \) 处的近似值。因此，有必要区分 \( y(t_n) \)，即函数 \( t \to y(t) \) 在时间 \( t = t_n \) 处的值，它是 [1.1] 的解，与 \( y_n \)，即为逼近解而构造的序列的第 \( n^{\text{th}} \) 迭代项。

近似的构建基于方程的积分形式

\[ y(t_{n+1}) = y(t_n) + \int_{t_n}^{t_{n+1}} f(s, y(s)) \, ds, \]

该式对 \( n \in \{0, \dots, N-1\} \) 成立，并且事实上用于证明定理 1.1。其思想是使用数值积分公式，其中一些方面在附录 2 中回顾。最简单的方法是“左矩形法则”。我们由此得到递推公式

\[ y_{n+1} = y_n + \Delta t \, f(t_n, y_n). \quad [1.11] \]

这被称为显式欧拉法。如果已知初始值 \( y_0 = y(t_0) = y_{\text{init}} \)，则该公式有效地定义了元素 \( y_1, \dots, y_{N_{\Delta t}} \)。如果现在有必要确定其与 [1.1] 的解的关系，并知道它是否确实提供了 \( y(t_1), \dots, y(T) \) 的近似值。也可以基于右矩形法则假设一种构造，它给出

\[ y_{n+1} = y_n + \Delta t \, f(t_{n+1}, y_{n+1}). \quad [1.12] \]

这被称为隐式欧拉法。然而，这种方法有一个困难：公式不允许我们仅通过知道前一次迭代 \( y_n \) 就直接计算 \( y_{n+1} \)。为了确定 \( y_{n+1} \)，有必要求解一个方程。更具体地说，\( y_{n+1} \) 是映射

\[ z \mapsto \Phi(z) = z - y_n - \Delta t \, f(t_{n+1}, z). \]

的零点。

因此，为了获得 \( y_{n+1} \) 的数值，有必要对映射 \( z \mapsto \Phi(z) \) 进行根查找方法（实际上，在这种情况下，我们只会使用 \( y_{n+1} \) 的近似值，即 [1.12] 的解）。尽管如此，我们将看到，尽管其复杂性无疑更大，但方法 [1.12] 在某些情况下相对于方法 [1.11] 也具有优势。

这些方法的一个变体是预测子-校正子方法，由以下关系定义：给定 \( y_n \)，我们可以写

\[ y^* = y_n + \frac{\Delta t}{2} f(t_n, y_n), \]

\[ y_{n+1} = y_n + \Delta t f(t_n + \Delta t/2, y^*) = y_n + \Delta t f\left(t_n + \Delta t/2, y_n + \frac{\Delta t}{2} f(t_n, y_n)\right).

