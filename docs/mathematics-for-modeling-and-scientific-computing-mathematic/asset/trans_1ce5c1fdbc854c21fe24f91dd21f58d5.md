

我们可以在此应用皮卡–林德勒夫定理，函数 $f$ 定义如下

$$
f : (t, y) \in \mathbb{R} \times (\mathbb{R}^D)^n \longmapsto \left( \begin{array}{ c c c c c }
0 & \mathrm{I} & 0 & \dots & 0 \\
\vdots & \ddots & \ddots & \ddots & \vdots \\
\vdots &  & \ddots & \ddots & 0 \\
0 & \dots & 0 & \mathrm{I} & 0 \\
0 & \dots & \dots & 0 & 0
\end{array} \right) \left( \begin{array}{ c }
0 \\
\vdots \\
y \\
\vdots \\
0 \\
\Phi(t, y)
\end{array} \right).
$$

## 1.1.5. 反函数定理与隐函数定理

让我们借助一些分析工具来结束对微积分的回顾，这些工具在研究数值方案的行为时将证明是有用的，数值方案使我们能够找到 [1.1] 中方程解的近似解。

### 定理 1.8（反函数定理）

设 \(\Omega \subset \mathbb{R}^D\) 为开集，\(f : \Omega \to \mathbb{R}^D\) 为 \(C^1\) 类函数。设 \(\bar{x} \in \Omega\)，使得雅可比矩阵 \(\nabla f(\bar{x}) \in \mathcal{M}_D(\mathbb{R})\) 可逆。则存在 \(\bar{x}\) 的一个开邻域 \(\mathscr{V} \subset \mathbb{R}^D\) 和 \(f(\bar{x})\) 的一个开邻域 \(\mathscr{W} \subset \mathbb{R}^D\)，使得

- \(f|_{\mathscr{V}}\) 是 \(\mathscr{V}\) 到 \(\mathscr{W}\) 的双射；
- 逆映射 \(x \mapsto f^{-1}(x)\) 在 \(\mathscr{W}\) 上连续；
- \(f^{-1}\) 实际上是 \(\mathscr{W}\) 上的 \(C^1\) 类函数，且 \(\nabla(f^{-1})(f(x)) = [\nabla f(x)]^{-1}\)。

### 证明

回顾一下，对于 \(f : x = (x_1, ..., x_D) \in \mathbb{R}^D \mapsto f(x) = (f_1(x), ..., f_D(x))\)，\(f\) 在点 \(x\) 处的雅可比矩阵，记作 \(\nabla f(x) \in \mathcal{M}_D(\mathbb{R})\)，定义为

$$
\nabla f(x) = \left( \begin{array}{ c c c c }
\partial_{x_1} f_1(x) & \partial_{x_2} f_1(x) & \dots & \partial_{x_D} f_1(x) \\
\partial_{x_1} f_2(x) & \partial_{x_2} f_2(x) & \dots & \partial_{x_D} f_2(x) \\
\vdots & \vdots & \dots & \vdots \\
\partial_{x_1} f_D(x) & \partial_{x_2} f_D(x) & \dots & \partial_{x_D} f_D(x)
\end{array} \right).
$$

该矩阵将 \(f\) 在点 \(x\) 处的导数识别为 \(\mathbb{R}^D\) 上的线性映射，因为

$$
f(x + h) = f(x) + \nabla f(x)h + |h|\epsilon(h), \text{ where } \lim_{|h| \to 0} \epsilon(h) = 0.
$$

即使这意味着将 \( f \) 替换为映射 \( x \mapsto [\nabla f(\bar{x})]^{-1}(f(\bar{x} + x) - f(\bar{x})) \)，我们也可以假设 \( \bar{x} = 0 \)、\( f(0) = 0 \) 且 \( \nabla f(0) = \mathbb{I} \)。由于 \( f \) 是开集 \( \Omega \) 上的 \( C^1 \) 类函数，存在 \( r > 0 \)，使得球 \( B(0,r) \) 包含于 \( \Omega \) 中，且对每个 \( x \in B(0,r) \)，有 \( \|\nabla f(x) - \nabla f(0)\| = \|\nabla f(x) - \mathbb{I}\| \le 1/2 \)，其中 \( \|A\| = \sup \{|Az|, x \in \mathbb{R}^D, |x| = 1\} \) 表示矩阵 \( A \) 的范数。对 \( x \in B(0,r) \)，我们可以写出 \( \nabla f(x) = \mathbb{I} - u(x) \)，其中 \( \|u(x)\| \le 1/2 \)，因此 \( \nabla f(x) \) 可逆，且 \( [\nabla f(x)]^{-1} = \sum_{n=0}^\infty u(x)^n \)，该级数一致收敛。我们还注意到，对每个 \( x \in B(0,r) \)，

\(\left\| [\nabla f(x)]^{-1} \right\|^{-1} \le \sum_{n=0}^\infty \|u(x)\|^n \le \sum_{n=0}^\infty \frac{1}{2^n} = 2.\)

反函数定理的经典证明依赖于班赫不动点定理：我们将通过不动点论证来证明 \( f \) 的局部双射性。我们选取 \( B(0,r/2) \) 中的一点 \( y \)，并引入映射

\(\Phi : x \mapsto y + x - f(x).\)

该映射在 \( B(0,r) \) 上是 \( C^1 \) 的，且对每个 \( x \in B(0,r) \) 满足 \( \|\nabla \Phi(x)\| = \|\mathbb{I} - \nabla f(x)\| \le 1/2 \)。在 \( B(0,r) \) 上，一方面有，

\(|\Phi(x_1) - \Phi(x_2)| \le \frac{1}{2}|x_1 - x_2|,\)

另一方面有，

\(|\Phi(x)| = |y + x - f(x)| \le |y| + |x - f(x)| = |y| + |\Phi(0) - \Phi(x)| \le |y| + \frac{|x|}{2} \le r/2 + r/2 = r.\)

因此，\( \Phi \) 是 \( B(0,r) \) 在 \( B(0,r) \) 上的收缩映射。它有一个唯一的不动点，记作 \( x_* \)。有 \( \Phi(x_*) = x_* = y + x_* - f(x_*) \)，故 \( f(x_*) = y \)。我们记 \( f \) 下 \( B(0,r/2) \) 的原像与 \( B(0,r) \) 的交集，即集合 \(\{x \in \Omega, f(x) \in B(0,r/2)\}\)，为 \( \mathcal{Y} \)。由于 \( f(0) = 0 \) 且 \( f \) 连续，\( \mathcal{Y} \) 是包含 0 的开集，这表明映射 \( f \) 是 \( \mathcal{Y} \) 到 \( \mathcal{W} = B(0,r/2) \) 的双射。我们定义 \( \Psi : x \mapsto x - f(x) \)。对所有 \( x_1, x_2 \in B(0,r) \)，有

\(|x_1 - x_2| = |\Psi(x_1) + f(x_1) - \Psi(x_2) - f(x_2)| \le |\Psi(x_1) - \Psi(x_2)| + |f(x_1) - f(x_2)| \le \frac{|x_1 - x_2|}{2} + |f(x_1) - f(x_2)|,\)

因为 \( \Psi \) 对应于之前研究过的 \( y=0 \) 时的函数 \( \Phi \)。由此可得 \( |x_1 - x_2| \le 2|f(x_1) - f(x_2)|\)，进而 \( |f^{-1}(x_1) - f^{-1}(x_2)| \le 2|x_1 - x_2|\)，这证明了 \( f^{-1} \) 连续。我们现在确定 \( f^{-1} \) 的导数。设 \( x \in \mathcal{Y} \) 且 \( y = f(x) \in \mathcal{W} \)。设 \( z \in \mathbb{R}^D \)，使得 \( y+z \in \mathcal{W} \)。我们定义 \( h = f^{-1}(y+z) - f^{-1}(y) = f^{-1}(f(x)+z) - x \)，这意味着 \( f(x+h) = f(x)+z \)。注意 \( |h| \le 2|z| \)。有

\(|f^{-1}(y+z) - f^{-1}(y) - [\nabla f(x)]^{-1}z| = |h - [\nabla f(x)]^{-1}(f(x+h) - f(x))|\)  
\(= |-[\nabla f(x)]^{-1}(f(x+h) - f(x) - \nabla f(x)h)|\)  
\(\le 2|f(x+h) - f(x) - \nabla f(x)h|\)  
\(\le 2|h| \epsilon(h) \quad \text{where } \lim_{|h|\to 0} \epsilon(h) = 0.\)

我们将余项重写为 \( z \) 增量的函数，令 \( \eta(z) = \epsilon(f^{-1}(y+z) - f^{-1}(y)) = \epsilon(h) \)。由于 \( f^{-1} \) 的连续性，仍有 \( \lim_{|z|\to 0} \eta(z) = 0 \)。该不等式变为

\(|f^{-1}(y+z) - f^{-1}(y) - [\nabla f(x)]^{-1}z| \le 4|z||\eta(z)|,\)

这证明了 \( \nabla f^{-1}(y) = [\nabla f(x)]^{-1} = [\nabla f(f^{-1}(y))]^{-1} \)。（在 \( D=1 \) 维情况下，公式 \( (f^{-1})'(y) = \frac{1}{f'(f^{-1}(y))} \) 很容易识别。）

### 注

可以通过假设 \( f \) 仅可微，且对所有 \( x \in \Omega \) 的 \( \nabla f(x) \) 可逆（不考虑其导数的连续性）来放松正则性假设。在 \( C^1 \) 情况下，班赫不动点定理直接保证了对于固定的 \( y \)，方程 \( f(z) = y \) 的解 \( z \) 存在且唯一。\( x \mapsto \nabla f(x) \) 的连续性是构造合适收缩映射的关键。事实上，\( f \) 的满射性并非问题。确实，假设 \( f(0) = 0 \) 且 \( \nabla f(0) = I \)。那么，根据可微性的定义，\( f(x) - x = f(x) - f(0) - \nabla f(0)x = \epsilon(x)x \)，其中 \( \lim_{|x|\to 0} \epsilon(x) = 0 \)。因此，存在 \( r > 0 \)，使得对每个 \( |x| \le r \)，有 \( |\epsilon(x)| \le 1/2 \)，进而 \( |f(x) - x| \le r/2 \)。由此可知，对每个 \( |y| \le r/2 \)，函数 \( \Phi : x \mapsto y + x - f(x) \) 满足对每个 \( x \in B(0, r) \) 的 \( |\Phi(x)| \le |y| + |x - f(x)| \le r \)。因此，\( \Phi \) 是一个将球 \( B(0, r) \) 映射到自身的连续函数。根据布劳威尔定理（见附录 4，定理 A4.1），\( \Phi \) 在 \( B(0, r) \) 中有一个不动点 \( x_* \)，即 \( f(x) = y \) 的解。证明 \( f \) 也是单射的是更微妙的一点。在 \( D=1 \) 维情况下，结论可由罗尔定理的简单应用得出。我们引入可微函数 \( \psi : x \mapsto \psi(x) = f(x) - y \)。若 \( \psi(x_1) = \psi(x_2) = 0 \)，则存在 \( u \in ]x_1, x_2[ \)，使得 \( \psi \) 在 \( u \) 处取极大值且 \( \psi'(u) = 0 = 2(f(u) - y)f'(u) \)，这与 \( f' \) 不消失的假设矛盾。该方法可推广到任意维度 [SAI 02]。

### 推论 1.4（隐函数定理）

设 \(\Omega\) 是 \(\mathbb{R}^P \times \mathbb{R}^Q\) 的一个开集。设 \(f : (x, y) \in \Omega \mapsto f(x, y) \in \mathbb{R}^Q\) 是一个 \(C^1\) 函数。令 \(J(x, y)\) 表示 \(f\) 关于变量 \(y \in \mathbb{R}^Q\) 在 \((x, y) \in \Omega\) 处的偏导数矩阵（分量为 \(\partial_{y_j} f_i(x, y)\)，其中 \(i, j \in \{1, ..., Q\}\)）。若 \(J(\bar{x}, \bar{y})\) 可逆，则存在

- 一个开集 \(\mathscr{W} \subset \mathbb{R}^P\) 包含 \(\bar{x}\)，一个开集 \(\mathscr{V} \subset \mathbb{R}^Q\) 包含 \(f(\bar{x}, \bar{y})\)，一个开集 \(\mathscr{W} \subset \Omega \subset \mathbb{R}^P \times \mathbb{R}^Q\) 包含 \((\bar{x}, \bar{y})\)，
- 以及一个 \(C^1\) 类映射 \(\varphi : \mathscr{W} \times \mathscr{V} \to \mathbb{R}^Q\)，

使得对每个 \(x \in \mathscr{W}\)、\(z \in \mathscr{V}\)，\(\varphi(x, z)\) 是方程 \(f(x, y) = z\) 的唯一解 \(y\)，其中 \((x, y) \in \mathscr{W}\)。特别是，对所有 \(x \in \mathscr{W}\)、\(z \in \mathscr{V}\)，有 \(f(x, \varphi(x, z)) = z\)。

### 证明

我们将反函数定理应用于由以下定义的映射

\[
\Phi : \mathscr{W} \times \mathscr{V} \longrightarrow \mathbb{R}^P \times \mathbb{R}^Q
\]
\[
(x, y) \longmapsto (x, f(x, y)).
\]

该映射确实是 \(C^1\) 类的，其导数（即 \(\mathbb{R}^P \times \mathbb{R}^Q\) 到自身的连续线性映射）与以下矩阵相关

\[
\nabla \Phi(x, y) = \begin{pmatrix} \mathbb{I} & 0 \\ J(\bar{x}, y) & J(x, y) \end{pmatrix}
\]

其中 \(\mathbb{I}\) 是 \(\mathbb{R}^P\) 中的单位矩阵，\(J(\bar{x}, y)\) 表示 \(f\) 关于变量 \(x \in \mathbb{R}^P\) 在 \((x, y) \in \Omega\) 处的偏导数矩阵，该矩阵有 \(Q\) 行 \(P\) 列。该矩阵在 \((\bar{x}, \bar{y})\) 处可逆，其逆可表示为以下形式。

\[
\binom{h}{k} \longmapsto \binom{h}{J(\bar{x}, \bar{y})^{-1}(h - \bar{J}(\bar{x}, \bar{y})k)}.
\]

反函数定理保证存在一个包含 \((\bar{x}, \bar{y})\) 的开集 \(\mathscr{W}\) 以及一个包含 \((\bar{x}, f(\bar{x}, \bar{y}))\) 的开集 \(\mathscr{W}\)，使得 \(\Phi\) 是 \(\mathscr{W}\) 到 \(\mathscr{W}\) 的 \(C^1\) 类微分同胚。由于 \(\Phi(x, y)\) 的第一个分量仅为 \(x\)，逆映射形式为 \(\Phi^{-1}(x, z) = (x, \varphi(x, z))\)。

### 推论 1.5（约束优化，拉格朗日乘数法）

设 \(\Omega\) 是 \(\mathbb{R}^P\) 的一个开集。设 \(f\) 和 \(g_1, ..., g_Q\) 是定义在 \(\Omega\) 上且取值于 \(\mathbb{R}\) 的 \(C^1\) 函数。我们定义集合

\[
\mathscr{C} = \{x \in \Omega, g_1(x) = ... = g_Q(x) = 0\}.
\]

